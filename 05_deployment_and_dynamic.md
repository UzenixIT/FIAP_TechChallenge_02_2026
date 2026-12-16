# C4 · Visões Complementares — Deployment & Dynamic

Além dos 4 níveis estáticos (C1–C4), o C4 Model define duas visões complementares essenciais para engenharia e operação:

1. **Deployment View:** mapeamento físico dos containers em infraestrutura (Dev Local Docker × Produção Azure / XP).
2. **Dynamic View:** fluxos numerados passo a passo atravessando os containers reais do sistema.

---

## 1. Deployment View — Ambiente de Produção (Azure / XP Cloud)

```mermaid
flowchart TB
    USER["Analista / Executor\n(Browser Corporativo · VPN / Entra ID)"]

    subgraph AZURE["Microsoft Azure (Ambiente XP Offshore)"]
        subgraph EDGE_NODE["Borda & Identidade"]
            FRONT["Azure Front Door / Static Web Apps\nPortal Web · Compliance Work Hub"]
            AAD["Azure AD (Entra ID)\nLogin SSO e grupos de acesso"]
            KV["Azure Key Vault\nSegredos e certificados"]
        end

        subgraph COMPUTE["AKS / App Service (Rede Privada)"]
            POD_BFF["Compliance.Bff (.NET)\nData Masking + Trava 403"]
            POD_API["Compliance.Api (.NET)\nDDD + CQRS + Outbox"]
            POD_WRK["Compliance.Workers (.NET)\n7 serviços assíncronos"]
        end

        subgraph DATA_PAAS["Dados & Mensageria (Private Endpoints)"]
            SQL_AZ[("Azure SQL Database / MI\n6 Schemas · 34 Tabelas · TDE")]
            BLOB_AZ[("Azure Storage (Blob)\nLotes e evidências")]
            SB_AZ[("Azure Service Bus Premium\nTópicos, fila crítica e DLQ")]
        end

        subgraph OBS_BI["Observabilidade & BI"]
            DYN["Dynatrace\nAPM, traces e alertas"]
            DBX["Databricks -> Power BI\nFechamento mensal e KPIs"]
        end
    end

    USER -- "HTTPS" --> FRONT
    FRONT -. "Login SSO" .-> AAD
    FRONT -- "/api/bff/*" --> POD_BFF
    POD_BFF -- "HTTP Interno" --> POD_API
    POD_API -- "Private Link" --> SQL_AZ
    POD_API -- "Managed Identity" --> BLOB_AZ
    POD_WRK -- "Private Link" --> SQL_AZ
    POD_WRK -- "Managed Identity" --> BLOB_AZ
    POD_WRK -- "Private Link" --> SB_AZ
    POD_BFF & POD_API & POD_WRK -. "Segredos" .-> KV
    POD_BFF & POD_API & POD_WRK -. "Telemetria" .-> DYN
    POD_WRK -. "Dados BI" .-> DBX

    classDef person fill:#08427B,stroke:#052E56,color:#FFFFFF,font-weight:bold
    classDef node fill:#438DD5,stroke:#2E6295,color:#FFFFFF,font-weight:bold
    classDef paas fill:#2B6CB0,stroke:#1A365D,color:#FFFFFF,font-weight:bold
    classDef aux fill:#6B7280,stroke:#4B5563,color:#FFFFFF

    class USER person
    class FRONT,POD_BFF,POD_API,POD_WRK node
    class SQL_AZ,BLOB_AZ,SB_AZ paas
    class AAD,KV,DYN,DBX aux
```

### Equivalência Dev Local (`docker-compose.yml`) × Produção (Azure / XP)

| Recurso | Dev Local (este repositório) | Produção (Azure / XP) |
| :--- | :--- | :--- |
| **SQL Server** | Container `compliance-sqlserver` (`localhost:1433`) | Azure SQL Database / SQL Managed Instance (Private Endpoint) |
| **Blob Storage** | Container `compliance-azurite` (`localhost:10000`) | Azure Storage Account (Blob com Managed Identity) |
| **Mensageria** | Container `compliance-servicebus` (`localhost:5672` / `:5300`) | Azure Service Bus Premium (Private Endpoint + DLQ monitorada) |
| **Identidade** | Header `X-Mock-Role` em `UserContextResolver` | Azure AD (Entra ID) JWT Bearer + Claims de Grupo |
| **Aplicações** | `dotnet run` (`:5000`, `:5100`, Workers) + Vite (`:5173`) | AKS / Azure App Service + Front Door / Static Web Apps |

---

## 2. Dynamic View — Fluxo A: Importação em Lote (CSV/XLSX) + Deduplicação + CQRS Nível 2

```mermaid
sequenceDiagram
    autonumber
    actor Comp as Analista Compliance
    participant SPA as React SPA (BatchImportModal)
    participant BFF as Compliance.Bff
    participant API as Compliance.Api
    participant BLOB as Azure Blob (Azurite)
    participant SQL as SQL Server (Write + Read)
    participant RELAY as OutboxRelayWorker
    participant SB as Service Bus
    participant INTAKE as IntakeWorker
    participant PROJ as CqrsProjectionWorker

    Comp->>SPA: Seleciona arquivo .csv ou .xlsx e clica "Enviar Lote"
    SPA->>BFF: POST /api/bff/intake/batches (multipart/form-data)
    BFF->>BFF: Valida perfil == Compliance (senão 403)
    BFF->>API: POST /internal/intake/batches + headers X-Actor-*
    API->>BLOB: Upload para container "intake-batches"
    BLOB-->>API: BlobUri
    API->>SQL: Transação ACID: INSERT cases.BatchImports (Recebido) + audit.AuditLogs + outbox.OutboxMessages (topic: intake-events)
    API-->>BFF: 202 Accepted (BatchImportDto)
    BFF-->>SPA: 202 Accepted (exibe status "Recebido")

    RELAY->>SQL: Polling outbox.OutboxMessages (ProcessedOnUtc IS NULL)
    RELAY->>SB: Publica "BatchImportRequested" em topic "intake-events"
    SB->>INTAKE: Entrega mensagem na subscription "intake-worker"
    INTAKE->>SQL: Marca BatchImport = "Processando"
    INTAKE->>BLOB: Download do arquivo CSV/XLSX
    INTAKE->>INTAKE: SpreadsheetBatchFileParser extrai linhas

    loop Para cada linha do arquivo
        INTAKE->>SQL: CreateCaseCommand (FindOpenByClientAndType -> Open ou AppendOccurrence + Audit + Outbox topic: domain-events)
    end

    INTAKE->>SQL: Atualiza cases.BatchImports (Concluido, Total, Criados, Deduplicados, Erros)
    RELAY->>SB: Publica CaseCreated / OccurrenceAppended em topic "domain-events"
    SB->>PROJ: Entrega na subscription "cqrs-projection-worker"
    PROJ->>SQL: MERGE [read].[CaseQueueProjections] e [read].[Case360Projections]
```

---

## 3. Dynamic View — Fluxo B: Canal XP Flows (ADR-07) + Validação Privativa (`#E` / `#I`)

```mermaid
sequenceDiagram
    autonumber
    actor Comp as Analista Compliance
    participant SPA as React SPA
    participant BFF as Compliance.Bff
    participant API as Compliance.Api
    participant SQL as SQL Server
    participant WRK as OutboxRelay + XpFlowsSyncWorker
    participant XPF as XP Flows (Canal Leve)

    Comp->>SPA: Clica "Despachar para XP Flows" no caso
    SPA->>BFF: POST /api/bff/cases/{id}/xpflows/dispatch
    BFF->>API: POST /internal/cases/{id}/xpflows/dispatch
    API->>SQL: ACID: CaseMaster.DispatchToXpFlows + AuditLog + Outbox (XpFlowsTaskDispatched)
    API-->>SPA: 200 OK (xpFlowsTaskId)
    WRK->>XPF: Envia payload leve (contexto de exibição ao analista)

    Note over XPF: Analista visualiza contexto no XP Flows e seleciona status da ação
    XPF->>API: Callback POST /internal/cases/{id}/xpflows/callback (returnedStatus)
    API->>SQL: ACID: CaseMaster.ApplyXpFlowsStatusReturn + AuditLog + Outbox (XpFlowsStatusReturned)
    Note over API,SQL: 100% da decisão de estado, SLA, validação e encerramento permanece no Compliance Task Manager
```

---

**Anterior:** [C4 — Code (04_c4_code.md)](./04_c4_code.md) · **Voltar ao índice:** [README.md](./README.md)
