# C4 · Nível 3 — Components (Componentes por Container)

Este documento aplica zoom dentro de cada um dos **4 containers de aplicação** do *Compliance Task Manager*, mapeando os componentes reais existentes no código-fonte.

---

## 3.1 Container `Compliance.Api` (+ Application, Domain & Infrastructure)

```mermaid
flowchart TB
    BFF_IN["Compliance.Bff"]
    EXT_IN["Fontes de Alertas"]

    subgraph API_BOUNDARY["Compliance.Api (.NET · DDD + CQRS)"]
        direction TB
        subgraph WEB["1 · Camada HTTP (API)"]
            MW["DomainExceptionMiddleware & HttpActorResolver\nTratamento de erros de domínio e identificação do usuário"]
            CTRLS["Controllers REST (5)\nCases · PendingItems · Intake · Catalog · Audit"]
        end

        subgraph APP["2 · Camada Application (CQRS)"]
            DISP["ServiceProviderDispatcher (IDispatcher)\nRoteamento desacoplado de Commands e Queries"]
            CMD_CORE["Command Handlers (Casos & Pendências)\nDeduplicação · Encerramento · XP Flows · 6 Strategies de Estado"]
            QRY["Query Handlers (8 Consultas)\nFila · Detalhe (+Auditoria Crítica) · Trabalho · SLA · Auditoria"]
            CMD_INT["Intake Handlers\nAlertas assíncronos e importação em lote CSV/XLSX"]
        end

        subgraph DOM["3 · Camada Domain (100% Puro)"]
            AGG["Agregados, Entidades & Value Objects (34 tabelas)\nCaseMaster · Occurrence · DeduplicationKey\nPendingItem · BatchImport · EnforcementOrder (SoD)"]
        end

        subgraph INFRA["4 · Camada Infrastructure (Persistência & IO)"]
            UOW["UnitOfWork + Repositórios EF Core\nCommit ACID único: Estado + Auditoria + Outbox"]
            DAPPER["Dapper Read Stores\nLeitura rápida em [read].* e audit.AuditLogs"]
            BLOB_IO["AzureBlobStorageService & SpreadsheetParser\nUpload/Download e leitura de .csv e .xlsx"]
        end
    end

    SQL_OUT[("SQL Server\n(Write ACID + Read [read].*)")]
    BLOB_OUT[("Azure Blob Storage\n(Lotes e Evidências)")]

    %% Fluxo vertical ordenado (sem cruzamentos)
    BFF_IN & EXT_IN --> MW --> CTRLS --> DISP

    DISP --> CMD_CORE
    DISP --> QRY
    DISP --> CMD_INT

    CMD_CORE --> AGG --> UOW
    QRY --> DAPPER
    CMD_INT --> BLOB_IO
    CMD_INT --> UOW

    UOW -- "Escrita ACID (EF Core)" --> SQL_OUT
    DAPPER -- "Leitura (Dapper)" --> SQL_OUT
    BLOB_IO -- "Upload / Download" --> BLOB_OUT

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

```mermaid
flowchart LR
    SPA_IN["Portal Web (React)"]

    subgraph BFF_BOUNDARY["Compliance.Bff (.NET · Zero acesso ao banco)"]
        direction LR
        UCR["UserContextResolver\nResolve perfil e aplica trava 403"]
        CTRLS["Controllers BFF (5)\nCases · WorkHub · Intake · Catalog · Audit"]
        MASK["CaseDataMaskingService\nOculta SAR/COAF para não-Compliance"]
        HTTP["ComplianceApiClient\nEncaminha JSON e uploads à API"]
    end

    API_OUT["Compliance.Api"]

    SPA_IN -- "/api/bff/*" --> UCR --> CTRLS --> MASK --> HTTP -- "HTTP REST" --> API_OUT

    classDef ext fill:#438DD5,stroke:#2E6295,color:#FFFFFF,font-weight:bold
    classDef comp fill:#85BBF0,stroke:#3C7FC0,color:#0B2545

    class SPA_IN,API_OUT ext
    class UCR,CTRLS,MASK,HTTP comp
```

---

## 3.3 Container `Compliance.Workers` (Processamento Assíncrono)

```mermaid
flowchart LR
    subgraph INFRA_L["Dados & Mensageria"]
        SQL_DB[("SQL Server")]
        BLOB_DB[("Azure Blob Storage")]
        SB_BUS[("Azure Service Bus")]
    end

    subgraph WRK_BOUNDARY["Compliance.Workers (.NET · 7 Workers)"]
        direction TB
        W_OUTBOX["OutboxRelayWorker\nLê Outbox e publica no Service Bus"]
        W_INTAKE["IntakeWorker\nProcessa lotes CSV/XLSX e alertas"]
        W_PROJ["CqrsProjectionWorker\nAtualiza projeções [read].* em tempo real"]
        W_AUD["CriticalAuditWorker\nRegistra acessos a dados SAR/COAF"]
        W_SLA["SlaEngineWorker (Fase 2)\nRecalcula prazos úteis BR/US"]
        W_XPF["XpFlowsSyncWorker\nSincroniza tarefas com o XP Flows"]
        W_ENF["EnforcementWorker (Fase 2)\nExecuta ordens aprovadas com SoD"]
    end

    subgraph EXT_R["Saídas Externas"]
        XPF_EXT["XP Flows (ADR-07)"]
        CUST_EXT["Custodiantes US"]
    end

    SQL_DB -- "Outbox pendente" --> W_OUTBOX --> SB_BUS
    SB_BUS -- "intake-events" --> W_INTAKE
    BLOB_DB -- "Baixa CSV/XLSX" --> W_INTAKE
    W_INTAKE -- "Cria / deduplica casos" --> SQL_DB

    SB_BUS -- "domain-events" --> W_PROJ -- "MERGE [read].*" --> SQL_DB
    SB_BUS -- "critical-access-audit" --> W_AUD
    W_SLA -. "Atualiza SLAs" .-> SQL_DB

    SB_BUS -- "domain-events" --> W_XPF -- "Despacho leve" --> XPF_EXT
    W_ENF -. "Ordens SoD" .-> CUST_EXT

    classDef store fill:#2B6CB0,stroke:#1A365D,color:#FFFFFF,font-weight:bold
    classDef ext fill:#6B7280,stroke:#4B5563,color:#FFFFFF
    classDef comp fill:#85BBF0,stroke:#3C7FC0,color:#0B2545

    class SQL_DB,BLOB_DB,SB_BUS store
    class XPF_EXT,CUST_EXT ext
    class W_OUTBOX,W_INTAKE,W_PROJ,W_XPF,W_AUD,W_SLA,W_ENF comp
```

---

## 3.4 Container `Compliance Work Hub SPA` (React + TypeScript)

```mermaid
flowchart TB
    subgraph FE_BOUNDARY["Portal Web · Compliance Work Hub (React · TypeScript)"]
        SHELL["App Shell (App.tsx)\nMenu lateral, seletor de perfil e barra de ações"]
        MODALS["Modais de Entrada\n+ Novo Caso · + Nova Pendência · Importar Lote CSV/XLSX"]
        PAGES["Telas do Portal (9 módulos)\nCasos · Customers · Meu Trabalho · Grupo · Validação\nAprovações (SoD) · SLA · Permissões · Auditoria"]
        CLIENT["bffClient.ts\nCliente HTTP tipado (JSON e Upload)"]
    end

    BFF_OUT["Compliance.Bff (/api/bff/*)"]

    SHELL --> MODALS & PAGES --> CLIENT -- "HTTPS" --> BFF_OUT

    classDef ext fill:#438DD5,stroke:#2E6295,color:#FFFFFF,font-weight:bold
    classDef comp fill:#85BBF0,stroke:#3C7FC0,color:#0B2545

    class BFF_OUT ext
    class SHELL,MODALS,PAGES,CLIENT comp
```

---

## Mapa Direto Componente → Código-Fonte

| Container | Componente | Arquivo no Repositório |
| :--- | :--- | :--- |
| `Compliance.Api` | `CasesController` / `PendingItemsController` / `IntakeController` | [CasesController.cs](../../../src/Compliance.Api/Controllers/CasesController.cs) · [PendingItemsController.cs](../../../src/Compliance.Api/Controllers/PendingItemsController.cs) · [IntakeController.cs](../../../src/Compliance.Api/Controllers/IntakeController.cs) |
| `Compliance.Application` | `ServiceProviderDispatcher` & `IPendingActionStrategy` | [Dispatcher.cs](../../../src/Compliance.Application/Common/Dispatcher.cs) · [PendingActionStrategies.cs](../../../src/Compliance.Application/PendingItems/Strategies/PendingActionStrategies.cs) |
| `Compliance.Application` | `CaseCommandHandlers` & `IntakeCommandHandlers` | [CaseCommandHandlers.cs](../../../src/Compliance.Application/Cases/Commands/CaseCommandHandlers.cs) · [IntakeCommandHandlers.cs](../../../src/Compliance.Application/Intake/Commands/IntakeCommandHandlers.cs) |
| `Compliance.Infrastructure` | `UnitOfWork`, `DapperReadStores`, `AzureBlobStorageService`, `SpreadsheetBatchFileParser` | [UnitOfWork.cs](../../../src/Compliance.Infrastructure/Persistence/UnitOfWork.cs) · [DapperReadStores.cs](../../../src/Compliance.Infrastructure/ReadModels/DapperReadStores.cs) · [AzureBlobStorageService.cs](../../../src/Compliance.Infrastructure/Storage/AzureBlobStorageService.cs) · [SpreadsheetBatchFileParser.cs](../../../src/Compliance.Infrastructure/Intake/SpreadsheetBatchFileParser.cs) |
| `Compliance.Bff` | `ComplianceApiClient`, `CaseDataMaskingService`, `IntakeBffController` | [ComplianceApiClient.cs](../../../src/Compliance.Bff/Clients/ComplianceApiClient.cs) · [CaseDataMaskingService.cs](../../../src/Compliance.Bff/Security/CaseDataMaskingService.cs) · [IntakeBffController.cs](../../../src/Compliance.Bff/Controllers/IntakeBffController.cs) |
| `Compliance.Workers` | `OutboxRelayWorker`, `IntakeWorker`, `CqrsProjectionWorker` | [OutboxRelayWorker.cs](../../../src/Compliance.Workers/Workers/OutboxRelayWorker.cs) · [IntakeWorker.cs](../../../src/Compliance.Workers/Workers/IntakeWorker.cs) · [CqrsProjectionWorker.cs](../../../src/Compliance.Workers/Workers/CqrsProjectionWorker.cs) |
| `Frontend` | `App.tsx`, `BatchImportModal.tsx`, `bffClient.ts` | [App.tsx](../../../frontend/src/app/App.tsx) · [BatchImportModal.tsx](../../../frontend/src/features/intake/BatchImportModal.tsx) · [bffClient.ts](../../../frontend/src/shared/api/bffClient.ts) |

---

**Anterior:** [C2 — Containers (02_c2_containers.md)](./02_c2_containers.md) · **Próximo nível:** [C4 — Code (04_c4_code.md)](./04_c4_code.md)
