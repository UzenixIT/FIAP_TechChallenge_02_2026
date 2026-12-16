# C4 · Nível 2 — Containers

### Visão Arquitetural dos Containers
Neste nível abrimos a caixa do **Compliance Task Manager** para mostrar as unidades executáveis e de dados que compõem a plataforma, organizadas no fluxo ponta a ponta: **Entrada → Portal Web → BFF → API Core → SQL Server / Blob Storage / Service Bus → Workers → Sistemas Externos**.

A separação em 4 aplicações e 3 serviços de infraestrutura responde a decisões explícitas de segurança, desempenho e resiliência:
* **Por que existe um BFF (`Compliance.Bff`) separado da API?** Para atuar como **borda de segurança** dedicada à interface web: ele resolve a identidade do usuário (Azure AD), aplica **Data Masking** nos campos sigilosos (**SAR / COAF**) para perfis fora de Compliance e bloqueia com `403 Forbidden` rotas restritas (Auditoria, Validação e Importação em Lote). Por regra arquitetural ([ADR-08](../04_adrs.md)), o BFF **não acessa diretamente o SQL Server nem o Blob Storage**.
* **Por que a API (`Compliance.Api`) usa Transactional Outbox + CQRS em 2 Níveis?** Porque operações regulatórias exigem **consistência ACID** (estado + auditoria + evento Outbox salvos na mesma transação — [ADR-04](../04_adrs.md)), enquanto a **Fila de Casos** precisa responder em milissegundos sob pico de carga, lendo diretamente de projeções desnormalizadas `[read].*` via Dapper sem `JOINs` ([ADR-03](../04_adrs.md)).
* **Por que os Workers (`Compliance.Workers`), Blob Storage e Service Bus ficam desacoplados?** Para absorver cargas assíncronas pesadas (como upload e processamento linha a linha de planilhas CSV/XLSX no `IntakeWorker`), manter as projeções de leitura atualizadas (`CqrsProjectionWorker`) e conversar com sistemas externos (**XP Flows** e **Custodiantes US**) com retentativa e *Dead-Letter Queue*, sem travar a experiência do usuário ([ADR-05](../04_adrs.md), [ADR-07](../04_adrs.md)).

---

## Diagrama de Containers (C2)

```mermaid
flowchart LR
    subgraph ENTRY["Entrada & Identidade"]
        USR["Usuários Work Hub\n4 perfis (Azure AD)"]
        AAD["Azure AD\nLogin SSO"]
        SRC["Fontes de Alertas\nSistemas de origem"]
    end

    subgraph BOUNDARY["Compliance Task Manager"]
        direction LR
        SPA["Portal Web\nMicrofrontend React · Soma"]
        BFF["Compliance.Bff\nSegurança, Masking e 403"]

        subgraph SERVICES["Backend Core & Workers"]
            API["Compliance.Api\nDomínio, CQRS e Outbox"]
            WRK["Compliance.Workers\n7 serviços assíncronos"]
        end

        subgraph DATA["Dados, Blob & Bus"]
            SQL[("SQL Server\n6 Schemas · 34 Tabelas")]
            BLOB[("Azure Blob Storage\nLotes e evidências")]
            BUS[("Azure Service Bus\nEventos e filas")]
        end
    end

    subgraph EXT["Saídas Externas"]
        XPF["XP Flows\nCanal leve (ADR-07)"]
        CUST["Custodiantes US\nApex · Pershing · IB"]
        BI["Databricks & BI\nKPIs mensais"]
        DYN["Dynatrace\nAPM e logs"]
    end

    USR --> SPA
    AAD -. "SSO" .-> SPA
    SPA -- "/api/bff/*" --> BFF
    BFF -- "HTTP" --> API
    SRC -- "Alertas" --> API

    API -- "EF + Dapper" --> SQL
    API -- "Upload" --> BLOB

    WRK -- "Lê Outbox / MERGE [read].*" --> SQL
    WRK -- "Download" --> BLOB
    WRK <-->|"Pub / Sub"| BUS

    WRK <-->|"Despacho / Status"| XPF
    WRK -- "Ordens SoD" --> CUST
    WRK -. "BI" .-> BI
    WRK -. "Logs" .-> DYN

    classDef person fill:#08427B,stroke:#052E56,color:#FFFFFF,font-weight:bold
    classDef container fill:#438DD5,stroke:#2E6295,color:#FFFFFF,font-weight:bold
    classDef core fill:#1168BD,stroke:#0B4884,color:#FFFFFF,font-weight:bold
    classDef datastore fill:#2B6CB0,stroke:#1A365D,color:#FFFFFF,font-weight:bold
    classDef external fill:#6B7280,stroke:#4B5563,color:#FFFFFF

    class USR person
    class SPA,BFF,WRK container
    class API core
    class SQL,BLOB,BUS datastore
    class SRC,AAD,XPF,CUST,BI,DYN external
```

---

## Catálogo de Containers e Responsabilidades

| Container | Tecnologia | Responsabilidade Principal | Regra Arquitetural Chave |
| :--- | :--- | :--- | :--- |
| **Portal Web (Compliance Work Hub)** | Microfrontend React + TypeScript (Product Setup) | Interface do usuário para Gestão de Casos, Meu Trabalho, Grupo, Validação, Lotes CSV/XLSX, SLA, Permissões e Auditoria | Embarcado no shell do Product Setup ([ADR-01](../04_adrs.md)); comunica-se **exclusivamente** com o `Compliance.Bff` (`/api/bff/*`) |
| **Compliance.Bff** | Web API (BFF) | Borda de segurança: resolve contexto de usuário, mascara `HasSar`/`HasCoafSecrecy` para não-Compliance e aplica trava `403` em rotas restritas | **Zero acesso direto ao SQL Server ou Blob Storage** (ADR-08); chama `Compliance.Api` via `ComplianceApiClient` |
| **Compliance.Api** | Web API (DDD + CQRS) | Execução de comandos (EF Core + `UnitOfWork` ACID) e consultas (Dapper sobre `[read].*` e tabelas transacionais) | Controladores finos injetando apenas `IDispatcher`; domínio 100% puro |
| **Compliance.Workers** | Worker Service | Processamento assíncrono: Outbox Relay, Intake (Service Bus + CSV/XLSX), Projeções CQRS Nível 2, XP Flows Sync, Auditoria Crítica, SLA e Enforcement | Isolamento de carga pesada e garantia de entrega eventual via Outbox + Service Bus |
| **SQL Server** | SQL Server (6 Schemas · 34 Tabelas) | Fonte da verdade transacional (`cases`, `risk`, `enforcement`, `audit`, `outbox`) + projeções desnormalizadas (`[read]`) | Convenção ubíqua 1:1 com o domínio: tabelas no plural, PK `{Singular}Id`, FKs `{Entidade}Id{Ação}` (ADR-09) |
| **Azure Blob Storage** | Azure Storage (Azurite em Dev) | Armazenamento de arquivos binários (planilhas CSV/XLSX de lotes no container `intake-batches` e evidências/PDFs) | Binários nunca são gravados em colunas `VARBINARY` no SQL Server (ADR-05) |
| **Azure Service Bus** | Azure Service Bus (Emulator em Dev) | Backbone de mensageria pub/sub com Dead-Letter Queue (`domain-events`, `intake-events`, `critical-access-audit`) | Desacopla escrita transacional das projeções CQRS e integrações externas |

---

**Anterior:** [C1 — Context (01_c1_context.md)](./01_c1_context.md) · **Próximo nível:** [C3 — Components (03_c3_components.md)](./03_c3_components.md)
