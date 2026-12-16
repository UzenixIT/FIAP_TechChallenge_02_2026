# C4 · Nível 3 — Components (Componentes por Container)

### Como o Código é Organizado por Dentro
Neste nível fazemos zoom dentro dos **4 containers de aplicação** (`Compliance.Api`, `Compliance.Bff`, `Compliance.Workers` e `Portal Web`), evidenciando como aplicamos **DDD Clássico em 6 projetos** ([ADR-02](../04_adrs.md)), **CQRS**, **SOLID** e padrões **GoF** sem over-engineering.

* **Camada de Domínio 100% pura (`Compliance.Domain`):** não referencia EF Core, Dapper, camada HTTP/Web nem Azure SDK — toda regra de negócio crítica pode ser testada em memória.
* **Controladores finos + Dispatcher (`IDispatcher`):** nenhum controller acessa repositório ou `DbContext`; todos delegam para `ICommandHandler` (escrita) ou `IQueryHandler` (leitura).
* **Máquina de 9 estados extensível (GoF Strategy / SOLID OCP):** cada ação (`accept`, `submit-validation`, `validate`, `return`, `wait-third-party`, `resume`) vive em sua própria classe `IPendingActionStrategy`, eliminando `switch/case` rígidos.

---

## 3.1 Container `Compliance.Api` (+ Application, Domain & Infrastructure)

A `Compliance.Api` concentra toda a lógica transacional e de consulta do núcleo de Compliance. Requisições vindas do BFF ou de fontes externas passam primeiro pelo tratamento global de exceções de domínio (`DomainExceptionMiddleware`) e resolução do ator (`HttpActorResolver`), seguem pelo `ServiceProviderDispatcher` e se dividem em **3 caminhos claros**: escrita ACID via EF Core (`UnitOfWork`), leitura rápida via Dapper (`[read].*`) e ingestão de arquivos/lotes via Blob Storage + Parser CSV/XLSX.

```mermaid
flowchart TB
    BFF_IN["Compliance.Bff"]
    EXT_IN["Fontes de Alertas"]

    subgraph API_BOUNDARY["Compliance.Api (DDD + CQRS)"]
        direction TB
        subgraph WEB["1 · HTTP"]
            MW["Middleware & ActorResolver\nErros e perfil do usuário"]
            CTRLS["Controllers REST (5)\nCases · Pending · Intake · Catalog · Audit"]
        end

        subgraph APP["2 · Application (CQRS)"]
            DISP["IDispatcher\nRoteamento desacoplado"]
            CMD_CORE["Command Handlers\nCasos · Pendências · 6 Strategies"]
            QRY["Query Handlers\n8 consultas de leitura"]
            CMD_INT["Intake Handlers\nAlertas e lotes CSV/XLSX"]
        end

        subgraph DOM["3 · Domain (Puro)"]
            AGG["Compliance.Domain\n34 entidades · Regras e invariantes"]
        end

        subgraph INFRA["4 · Infrastructure"]
            UOW["UnitOfWork & EF Core\nEscrita ACID + Outbox"]
            DAPPER["Dapper Read Stores\nLeitura [read].* e Auditoria"]
            BLOB_IO["Blob & Parser\nArquivos CSV / XLSX"]
        end
    end

    SQL_OUT[("SQL Server")]
    BLOB_OUT[("Azure Blob Storage")]

    BFF_IN & EXT_IN --> MW --> CTRLS --> DISP
    DISP --> CMD_CORE & QRY & CMD_INT
    CMD_CORE --> AGG --> UOW
    QRY --> DAPPER
    CMD_INT --> BLOB_IO & UOW

    UOW -- "Escrita" --> SQL_OUT
    DAPPER -- "Leitura" --> SQL_OUT
    BLOB_IO -- "Arquivos" --> BLOB_OUT

    classDef ext fill:#6B7280,stroke:#4B5563,color:#FFFFFF
    classDef store fill:#2B6CB0,stroke:#1A365D,color:#FFFFFF,font-weight:bold
    classDef dom fill:#1168BD,stroke:#0B4884,color:#FFFFFF,font-weight:bold
    classDef comp fill:#85BBF0,stroke:#3C7FC0,color:#0B2545

    class BFF_IN,EXT_IN ext
    class SQL_OUT,BLOB_OUT store
    class AGG dom
    class MW,CTRLS,DISP,CMD_CORE,QRY,CMD_INT,UOW,DAPPER,BLOB_IO comp
```

---

## 3.2 Container `Compliance.Bff` (Borda de Segurança)

O `Compliance.Bff` existe para proteger a fronteira da aplicação web sem duplicar lógica de negócio. Em toda requisição, o `UserContextResolver` identifica o perfil/grupo do usuário (bloqueando rotas restritas com `403`), os controllers encaminham a chamada à `Compliance.Api` pelo `ComplianceApiClient` e o `CaseDataMaskingService` sanitiza campos sigilosos (**SAR / COAF**) antes de devolver o JSON ao navegador.

```mermaid
flowchart LR
    SPA_IN["Portal Web (MFE)"]

    subgraph BFF_BOUNDARY["Compliance.Bff (Zero acesso ao banco)"]
        direction LR
        CTRLS["Controllers BFF (5)\nRotas /api/bff/*"]
        UCR["UserContextResolver\nPerfil e trava 403"]
        HTTP["ComplianceApiClient\nCliente HTTP"]
        MASK["CaseDataMaskingService\nMasking SAR/COAF na resposta"]
    end

    API_OUT["Compliance.Api"]

    SPA_IN --> CTRLS
    CTRLS --> UCR
    CTRLS --> HTTP --> API_OUT
    CTRLS -. "Sanitiza resposta" .-> MASK

    classDef ext fill:#438DD5,stroke:#2E6295,color:#FFFFFF,font-weight:bold
    classDef comp fill:#85BBF0,stroke:#3C7FC0,color:#0B2545

    class SPA_IN,API_OUT ext
    class UCR,CTRLS,MASK,HTTP comp
```

---

## 3.3 Container `Compliance.Workers` (Processamento Assíncrono)

O `Compliance.Workers` executa **7 serviços em segundo plano** desacoplados via **Azure Service Bus**. O `OutboxRelayWorker` garante que nenhum evento gravado na transação ACID se perca; o `IntakeWorker` consome `intake-events` para processar planilhas CSV/XLSX do Blob Storage e alertas individuais com deduplicação (enviando payloads inválidos para *Dead-Letter*); o `CqrsProjectionWorker` mantém `[read].*` sempre sincronizado via `MERGE` idempotente; e os demais workers cuidam de **XP Flows (ADR-07)**, **Auditoria Crítica**, **SLA** e **Enforcement**.

```mermaid
flowchart LR
    subgraph PUB["1 · Publicação Outbox"]
        W_OUTBOX["OutboxRelayWorker\nPolling 1s no Outbox"]
    end

    subgraph BUS_G["2 · Gatilhos & Mensageria"]
        SQL_OUTBOX[("SQL Server\n(Outbox)")]
        SB_BUS[("Azure Service Bus\nTópicos, fila e DLQ")]
        TIMER["Timer Agendado\nCalendário BR/US"]
    end

    subgraph CONSUMERS["3 · Workers Consumidores"]
        W_INTAKE["IntakeWorker\nLotes CSV/XLSX e alertas"]
        W_PROJ["CqrsProjectionWorker\nAtualiza [read].*"]
        W_SLA["SlaEngineWorker (F2)\nRecalcula prazos BR/US"]
        W_AUD["CriticalAuditWorker\nAudita acessos SAR/COAF"]
        W_XPF["XpFlowsSyncWorker\nCanal XP Flows"]
        W_ENF["EnforcementWorker (F2)\nOrdens aprovadas (SoD)"]
    end

    subgraph DEST["4 · Armazenamento & Destinos"]
        BLOB_DEST[("Blob Storage\nLotes CSV/XLSX")]
        SQL_DEST[("SQL Server\nCasos & [read].*")]
        XPF_EXT["XP Flows\nCanal leve (ADR-07)"]
        CUST_EXT["Custodiantes US\nApex · Pershing · IB"]
    end

    W_OUTBOX -- "Lê pendentes (1s)" --> SQL_OUTBOX
    W_OUTBOX -- "Publica eventos" --> SB_BUS

    SB_BUS -- "intake-events" --> W_INTAKE
    W_INTAKE -- "Download" --> BLOB_DEST
    W_INTAKE -- "Casos / Lotes" --> SQL_DEST

    SB_BUS -- "domain-events" --> W_PROJ -- "MERGE [read].*" --> SQL_DEST
    TIMER -. "Dispara" .-> W_SLA -. "SlaStatus" .-> SQL_DEST

    SB_BUS -- "critical-access-audit" --> W_AUD
    SB_BUS -- "domain-events" --> W_XPF -- "Despacho" --> XPF_EXT
    SB_BUS -. "domain-events" .-> W_ENF -. "Ordens SoD" .-> CUST_EXT

    classDef store fill:#2B6CB0,stroke:#1A365D,color:#FFFFFF,font-weight:bold
    classDef ext fill:#6B7280,stroke:#4B5563,color:#FFFFFF
    classDef comp fill:#85BBF0,stroke:#3C7FC0,color:#0B2545

    class SQL_OUTBOX,BLOB_DEST,SB_BUS,SQL_DEST store
    class TIMER,XPF_EXT,CUST_EXT ext
    class W_OUTBOX,W_INTAKE,W_PROJ,W_SLA,W_AUD,W_XPF,W_ENF comp
```

---

## 3.4 Container `Compliance Work Hub` (Microfrontend React + TypeScript)

O frontend é um **Microfrontend (MFE) em React + TypeScript** (sem SSR/Next.js — [ADR-01](../04_adrs.md)) projetado para rodar embarcado no shell do portal **Product Setup** (Design System Soma), com suporte a execução *standalone* local. As páginas do portal e os modais de entrada (`+ Novo Caso`, `+ Nova Pendência`, `↑ Importar Lote CSV/XLSX`) comunicam-se exclusivamente através do cliente tipado `bffClient.ts`, que injeta a identidade do usuário e trata automaticamente respostas `403`.

```mermaid
flowchart LR
    subgraph FE_BOUNDARY["Microfrontend · Product Setup"]
        SHELL["App Shell\nMenu e perfil"]
        MODALS["Modais de Entrada\nCaso · Pendência · Lote"]
        PAGES["Telas do Portal\nMódulos de trabalho"]
        CLIENT["bffClient.ts\nCliente HTTP"]
    end

    BFF_OUT["Compliance.Bff"]

    SHELL --> MODALS & PAGES --> CLIENT --> BFF_OUT

    classDef ext fill:#438DD5,stroke:#2E6295,color:#FFFFFF,font-weight:bold
    classDef comp fill:#85BBF0,stroke:#3C7FC0,color:#0B2545

    class BFF_OUT ext
    class SHELL,MODALS,PAGES,CLIENT comp
```

---

## Mapa Direto Componente → Código-Fonte

| Container | Componente | Arquivo no Repositório |
| :--- | :--- | :--- |
| `Compliance.Api` | `CasesController` / `PendingItemsController` / `IntakeController` | `CasesController.cs` · `PendingItemsController.cs` · `IntakeController.cs` |
| `Compliance.Application` | `ServiceProviderDispatcher` & `IPendingActionStrategy` | `Dispatcher.cs` · `PendingActionStrategies.cs` |
| `Compliance.Application` | `CaseCommandHandlers` & `IntakeCommandHandlers` | `CaseCommandHandlers.cs` · `IntakeCommandHandlers.cs` |
| `Compliance.Infrastructure` | `UnitOfWork`, `DapperReadStores`, `AzureBlobStorageService`, `SpreadsheetBatchFileParser` | `UnitOfWork.cs` · `DapperReadStores.cs` · `AzureBlobStorageService.cs` · `SpreadsheetBatchFileParser.cs` |
| `Compliance.Bff` | `ComplianceApiClient`, `CaseDataMaskingService`, `IntakeBffController` | `ComplianceApiClient.cs` · `CaseDataMaskingService.cs` · `IntakeBffController.cs` |
| `Compliance.Workers` | `OutboxRelayWorker`, `IntakeWorker`, `CqrsProjectionWorker` | `OutboxRelayWorker.cs` · `IntakeWorker.cs` · `CqrsProjectionWorker.cs` |
| `Frontend` | `App.tsx`, `BatchImportModal.tsx`, `bffClient.ts` | `App.tsx` · `BatchImportModal.tsx` · `bffClient.ts` |

---

**Anterior:** [C2 — Containers (02_c2_containers.md)](./02_c2_containers.md) · **Próximo nível:** [C4 — Code (04_c4_code.md)](./04_c4_code.md)
