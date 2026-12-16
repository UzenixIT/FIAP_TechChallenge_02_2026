# C4 · Nível 2 — Containers

Este diagrama abre a caixa do **Compliance Task Manager** e mostra todas as unidades executáveis (Web SPA, BFF, API, Workers) e de armazenamento/mensageria (SQL Server, Blob Storage, Service Bus), bem como os protocolos e limites de segurança entre elas.

---

## Diagrama de Containers (C2)

```mermaid
flowchart TB
    %% Atores e origens no topo
    U["Usuários do Work Hub\n(Compliance · Operations · Sales · Daily Bankers · Supervisor)"]
    EXT_IN["Fontes de Alertas\n(LexisNexis · Transacional · Wires · BR)"]
    EXT_AAD["Azure AD (Entra ID)\nLogin SSO e perfis"]

    subgraph BOUNDARY["Compliance Task Manager"]
        direction TB
        subgraph EDGE["Experiência & Borda"]
            SPA["Portal Web · Compliance Work Hub\n(React · TypeScript · Soma DS)\nCasos, Pendências, Validação, Lotes e Auditoria"]
            BFF["Compliance.Bff (.NET)\nBorda de segurança: Data Masking (SAR/COAF)\ne trava 403 · Sem acesso ao banco"]
        end

        subgraph CORE["Núcleo & Processamento"]
            API["Compliance.Api (.NET · DDD + CQRS)\nRegras de domínio, deduplicação, 9 estados,\nauditoria ACID, Outbox e leitura rápida"]
            WRK["Compliance.Workers (.NET)\nOutbox, Lotes CSV/XLSX, Projeções CQRS,\nXP Flows, Auditoria Crítica, SLA e Enforcement"]
        end

        subgraph DATA["Dados, Storage & Mensageria"]
            SQL[("SQL Server\n(6 Schemas · 34 Tabelas)\nEscrita ACID + Projeções [read].*")]
            BLOB[("Azure Blob Storage\nLotes CSV/XLSX e evidências")]
            SB[("Azure Service Bus\ndomain-events · intake-events · auditoria")]
        end
    end

    subgraph DOWN["Integrações de Saída"]
        EXT_XPF["XP Flows (ADR-07)\nCanal leve de exibição e retorno"]
        EXT_CUST["Custodiantes US\n(Apex · Pershing · IB)"]
        EXT_BI["Databricks & Power BI\nFechamento mensal e KPIs"]
    end

    %% Fluxos limpos de cima para baixo
    U --> SPA
    SPA -. "SSO" .-> EXT_AAD
    SPA -- "/api/bff/*" --> BFF
    BFF -- "HTTP + perfil" --> API
    EXT_IN -- "Alertas HTTP" --> API

    API -- "EF Core + Dapper" --> SQL
    API -- "Upload lotes" --> BLOB

    WRK -- "Outbox & MERGE [read].*" --> SQL
    WRK -- "Download lotes" --> BLOB
    WRK <-- "Pub / Sub" --> SB

    WRK -- "Despacho" --> EXT_XPF
    WRK -- "Ordens SoD" --> EXT_CUST
    WRK -. "Dados BI" .-> EXT_BI

    %% Estilização C4
    classDef person fill:#08427B,stroke:#052E56,color:#FFFFFF,font-weight:bold
    classDef container fill:#438DD5,stroke:#2E6295,color:#FFFFFF,font-weight:bold
    classDef datastore fill:#2B6CB0,stroke:#1A365D,color:#FFFFFF,font-weight:bold
    classDef external fill:#6B7280,stroke:#4B5563,color:#FFFFFF

    class U person
    class SPA,BFF,API,WRK container
    class SQL,BLOB,SB datastore
    class EXT_IN,EXT_AAD,EXT_XPF,EXT_CUST,EXT_BI external
```

---

## Catálogo de Containers e Responsabilidades

| Container | Tecnologia | Responsabilidade Principal | Regra Arquitetural Chave |
| :--- | :--- | :--- | :--- |
| **Compliance Work Hub** | React, TypeScript, Vite | Interface do usuário para Gestão de Casos, Meu Trabalho, Grupo, Validação, Lotes CSV/XLSX, SLA, Permissões e Auditoria | Comunica-se **exclusivamente** com o `Compliance.Bff` (`/api/bff/*`) |
| **Compliance.Bff** | .NET Web API | Borda de segurança: resolve contexto de usuário, mascara `HasSar`/`HasCoafSecrecy` para não-Compliance e aplica trava `403` em rotas restritas | **Zero acesso direto ao SQL Server ou Blob Storage** (ADR-02); chama `Compliance.Api` via `ComplianceApiClient` |
| **Compliance.Api** | .NET Web API (DDD + CQRS) | Execução de comandos (EF Core + `UnitOfWork` ACID) e consultas (Dapper sobre `[read].*` e tabelas transacionais) | Controladores finos injetando apenas `IDispatcher`; domínio 100% puro |
| **Compliance.Workers** | .NET Worker Service | Processamento assíncrono: Outbox Relay, Intake (Service Bus + CSV/XLSX), Projeções CQRS Nível 2, XP Flows Sync, Auditoria Crítica, SLA e Enforcement | Isolamento de carga pesada e garantia de entrega eventual via Outbox + Service Bus |
| **SQL Server** | SQL Server (6 Schemas · 34 Tabelas) | Fonte da verdade transacional (`cases`, `risk`, `enforcement`, `audit`, `outbox`) + projeções desnormalizadas (`[read]`) | Convenção ubíqua 1:1 com o domínio: tabelas no plural, PK `{Singular}Id`, FKs `{Entidade}Id{Ação}` (ADR-09) |
| **Azure Blob Storage** | Azure Storage (Azurite em Dev) | Armazenamento de arquivos binários (planilhas CSV/XLSX de lotes no container `intake-batches` e evidências/PDFs) | Binários nunca são gravados em colunas `VARBINARY` no SQL Server (ADR-08) |
| **Azure Service Bus** | Azure Service Bus (Emulator em Dev) | Backbone de mensageria pub/sub com Dead-Letter Queue (`domain-events`, `intake-events`, `critical-access-audit`) | Desacopla escrita transacional das projeções CQRS e integrações externas |

---

**Anterior:** [C1 — Context (01_c1_context.md)](./01_c1_context.md) · **Próximo nível:** [C3 — Components (03_c3_components.md)](./03_c3_components.md)
