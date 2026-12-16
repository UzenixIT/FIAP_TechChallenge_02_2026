# Modelo de Dados Completo — Todas as 34 Tabelas (6 Schemas)

O banco **`ComplianceTaskManager`** (SQL Server) concentra **100% das 34 tabelas** organizadas em **6 schemas isolados**, seguindo rigorosamente a convenção de **Linguagem Ubíqua 1:1 Banco ↔ Domínio ([ADR-09](../04_adrs.md))**:

* **Tabelas sempre no plural** (`Cases`, `Occurrences`, `PendingItems`, `Users`, `AuditLogs`, `BatchImports`, etc.).
* **Chave primária `{Singular}Id`** (`CaseId`, `OccurrenceId`, `PendingItemId`, `UserId`, `AuditLogId`, `BatchImportId`, etc.).
* **FKs de atores/papéis `{Entidade}Id{Ação}`** (`UserIdCreate`, `UserIdAssigned`, `UserIdRequest`, `UserIdApprove`, `UserIdUpload`, `UserIdActor`, `GroupIdAssigned`, `PendingItemIdPrerequisite`).

Para manter os diagramas sempre limpos e legíveis, as **34 tabelas** estão divididas em **3 diagramas ER completos** (`12 + 11 + 11 = 34 tabelas`), com **100% dos nomes de tabelas e colunas validados diretamente contra os scripts SQL em `database/02_tables/`**.

---

## 1. Core de Casos, Pendências & Acessos (`cases` — 12 tabelas)

```mermaid
erDiagram
    CASES ||--o{ OCCURRENCES : "agrupa (deduplicacao)"
    CASES ||--o{ PENDING_ITEMS : "gera trabalho"
    PENDING_TYPES ||--o{ PENDING_ITEMS : "parametriza SLA"
    PENDING_ITEMS ||--o{ PENDING_ITEMS : "pre-requisito"
    PENDING_ITEMS ||--o{ PENDING_CHECKLISTS : "evidencias"
    PENDING_ITEMS ||--o{ PENDING_TRANSITIONS : "historico 9 estados"
    PENDING_ITEMS ||--o{ SLA_EXTENSION_REQUESTS : "prorrogacoes"
    RETURN_REASONS ||--o{ PENDING_ITEMS : "ultimo motivo"
    RETURN_REASONS ||--o{ PENDING_TRANSITIONS : "motivo devolucao"

    GROUPS ||--o{ CASES : "grupo responsavel"
    GROUPS ||--o{ PENDING_ITEMS : "grupo executor"
    GROUPS ||--o{ GROUP_PERMISSIONS : "matriz permissoes"
    PENDING_TYPES ||--o{ GROUP_PERMISSIONS : "escopo por tipo"
    GROUPS ||--o{ USER_GROUPS : "membros"
    USERS ||--o{ USER_GROUPS : "pertence"

    CASES {
        uniqueidentifier CaseId PK
        nvarchar CaseNumber UK
        nvarchar ClientId
        nvarchar TaxId
        nvarchar CaseType
        nvarchar Status
        nvarchar UserIdCreate
        nvarchar UserIdAssigned
        uniqueidentifier GroupIdAssigned FK
        bit HasSar
        bit HasCoafSecrecy
        bit HasBrUsDivergence
    }
    OCCURRENCES {
        uniqueidentifier OccurrenceId PK
        uniqueidentifier CaseId FK
        nvarchar SourceSystem
        nvarchar ExternalAlertId
        nvarchar DeduplicationKey
    }
    PENDING_ITEMS {
        uniqueidentifier PendingItemId PK
        nvarchar PendingNumber UK
        uniqueidentifier CaseId FK
        uniqueidentifier PendingTypeId FK
        uniqueidentifier PendingItemIdPrerequisite FK
        nvarchar State
        int CycleNumber
        uniqueidentifier GroupIdAssigned FK
        nvarchar UserIdAssigned
        nvarchar SlaStatus
        bit IsSlaSuspended
        uniqueidentifier ReturnReasonId FK
    }
    PENDING_CHECKLISTS {
        uniqueidentifier PendingChecklistId PK
        uniqueidentifier PendingItemId FK
        nvarchar Label
        nvarchar Status
        nvarchar BlobUri
        nvarchar FileName
        bit ComplianceApproved
    }
    PENDING_TYPES {
        uniqueidentifier PendingTypeId PK
        nvarchar Code UK
        nvarchar Name
        int DefaultSlaBusinessDays
        bit RequiresComplianceValidation
        bit RequiresApproval
    }
    RETURN_REASONS {
        uniqueidentifier ReturnReasonId PK
        nvarchar Code UK
        nvarchar Description
    }
    PENDING_TRANSITIONS {
        uniqueidentifier PendingTransitionId PK
        uniqueidentifier PendingItemId FK
        nvarchar FromState
        nvarchar ToState
        nvarchar Action
        uniqueidentifier ReturnReasonId FK
        nvarchar UserIdActor
    }
    SLA_EXTENSION_REQUESTS {
        uniqueidentifier SlaExtensionRequestId PK
        uniqueidentifier PendingItemId FK
        int AdditionalBusinessDays
        nvarchar Status
        nvarchar UserIdRequest
        nvarchar UserIdApprove
    }
    GROUPS {
        uniqueidentifier GroupId PK
        nvarchar Code UK
        nvarchar Name
        nvarchar AzureAdGroupId
        bit IsComplianceGroup
    }
    GROUP_PERMISSIONS {
        uniqueidentifier GroupPermissionId PK
        uniqueidentifier GroupId FK
        uniqueidentifier PendingTypeId FK
        bit CanView
        bit CanCreate
        bit CanValidateOrReturn
        bit CanConclude
    }
    USERS {
        uniqueidentifier UserId PK
        nvarchar ExternalUserId UK
        nvarchar DisplayName
        nvarchar Email
        nvarchar Role
        bit IsApprover
    }
    USER_GROUPS {
        uniqueidentifier UserId PK,FK
        uniqueidentifier GroupId PK,FK
    }
```

---

## 2. Contexto BR↔US, SAR, Comunicações, Lotes & Documentos (`cases` — 11 tabelas)

```mermaid
erDiagram
    CUSTOMERS ||--o{ CASES : "possui casos (ClientId)"
    CASES ||--o{ BR_ALERTS : "alertas BR"
    CASES ||--o{ BR_US_DIVERGENCES : "divergencias BR-US"
    BR_ALERTS ||--o{ BR_US_DIVERGENCES : "origina"
    CASES ||--o{ SAR_RECORDS : "registros SAR"
    CASES ||--o{ COMMUNICATIONS : "envios"
    COMMUNICATION_TEMPLATES ||--o{ COMMUNICATIONS : "template neutro COAF"
    CASES ||--o{ NOTIFICATIONS : "avisos internos"
    CASES ||--o{ XP_FLOWS_DISPATCHES : "despachos XP Flows"
    CASES ||--o{ CASE_DOCUMENTS : "documentos Blob"
    CASES ||--o{ MONTHLY_FOLLOW_UP_RUNS : "follow-up mensal"
    BATCH_IMPORTS ||--o{ OCCURRENCES : "origina alertas em lote"

    CUSTOMERS {
        uniqueidentifier CustomerId PK
        nvarchar ClientId UK
        nvarchar FullName
        nvarchar TaxId
        nvarchar RiskRating
        decimal DeclaredNetWorthUsd
    }
    BR_ALERTS {
        uniqueidentifier BrAlertId PK
        uniqueidentifier CaseId FK
        nvarchar ExternalBrAlertId
        nvarchar AlertCategory
        bit HasCoafSecrecy
        nvarchar OutcomeDecision
        nvarchar UserIdAcknowledge
        nvarchar UserIdDecide
    }
    BR_US_DIVERGENCES {
        uniqueidentifier BrUsDivergenceId PK
        uniqueidentifier CaseId FK
        uniqueidentifier BrAlertId FK
        nvarchar BrMeasure
        nvarchar UsDecision
        nvarchar UserIdAuthor
    }
    COMMUNICATION_TEMPLATES {
        uniqueidentifier CommunicationTemplateId PK
        nvarchar Code UK
        nvarchar Name
        bit IsNeutralSecrecyTemplate
    }
    COMMUNICATIONS {
        uniqueidentifier CommunicationId PK
        uniqueidentifier CaseId FK
        uniqueidentifier CommunicationTemplateId FK
        nvarchar Channel
        nvarchar RecipientType
        nvarchar RecipientAddress
        nvarchar UserIdSend
    }
    SAR_RECORDS {
        uniqueidentifier SarRecordId PK
        uniqueidentifier CaseId FK
        nvarchar SarReferenceNumber
        nvarchar Status
        nvarchar Origin
        nvarchar UserIdResponsible
    }
    NOTIFICATIONS {
        uniqueidentifier NotificationId PK
        nvarchar UserIdRecipient
        uniqueidentifier CaseId
        uniqueidentifier PendingItemId
        nvarchar TriggerType
        nvarchar Title
        bit IsRead
    }
    XP_FLOWS_DISPATCHES {
        uniqueidentifier XpFlowsDispatchId PK
        uniqueidentifier CaseId FK
        uniqueidentifier PendingItemId FK
        nvarchar XpFlowsTaskId
        nvarchar ReturnedStatus
        nvarchar UserIdDispatch
    }
    CASE_DOCUMENTS {
        uniqueidentifier CaseDocumentId PK
        uniqueidentifier CaseId FK
        nvarchar DocumentType
        nvarchar SourceRepository
        nvarchar FileName
        nvarchar BlobUri
        nvarchar UserIdUpload
    }
    BATCH_IMPORTS {
        uniqueidentifier BatchImportId PK
        nvarchar FileName
        nvarchar BlobUri
        nvarchar Status
        int TotalRows
        int CreatedCasesCount
        int DeduplicatedCount
        int ErrorRowsCount
        nvarchar UserIdUpload
    }
    MONTHLY_FOLLOW_UP_RUNS {
        uniqueidentifier MonthlyFollowUpRunId PK
        uniqueidentifier CaseId FK
        char ReferenceMonth
        nvarchar ResultStatus
        nvarchar UserIdExecute
    }
```

---

## 3. Risco, Enforcement (SoD), Auditoria, Outbox & Projeções CQRS (`risk`, `enforcement`, `audit`, `outbox`, `read` — 11 tabelas)

```mermaid
erDiagram
    CASES ||--o{ RISK_QUALIFICATIONS : "qualifica procedencia"
    CUSTOMERS ||--o{ CLIENT_RISK_HISTORIES : "reescore em cascata"
    CUSTOMERS ||--o{ ACCOUNT_BALANCES : "saldo por custodiante"
    CASES ||--o{ FULL_ONBOARDING_REQUESTS : "full onboarding"

    CASES ||--o{ ENFORCEMENT_ORDERS : "medidas SoD"
    CUSTODIAN_CAPABILITIES ||--o{ ENFORCEMENT_ORDERS : "regras custodiante"

    CASES ||--o{ AUDIT_LOGS : "trilha append-only"
    CASES ||--o{ OUTBOX_MESSAGES : "eventos ACID"

    CASES ||--|| CASE_QUEUE_PROJECTIONS : "projecao fila"
    CASES ||--|| CASE_360_PROJECTIONS : "projecao 360"
    DASHBOARD_METRICS ||--o{ CASE_QUEUE_PROJECTIONS : "agrega KPIs"

    RISK_QUALIFICATIONS {
        uniqueidentifier RiskQualificationId PK
        uniqueidentifier CaseId
        nvarchar ClientId
        nvarchar SourceType
        nvarchar Classification
        nvarchar UserIdClassify
    }
    CLIENT_RISK_HISTORIES {
        uniqueidentifier ClientRiskHistoryId PK
        nvarchar ClientId
        uniqueidentifier CaseId
        nvarchar PreviousRating
        nvarchar NewRating
        int CascadedAccountsCount
        nvarchar UserIdChange
    }
    ACCOUNT_BALANCES {
        uniqueidentifier AccountBalanceId PK
        nvarchar ClientId
        nvarchar Custodian
        nvarchar AccountNumber
        decimal BalanceUsd
        datetime2 SnapshotAtUtc
    }
    FULL_ONBOARDING_REQUESTS {
        uniqueidentifier FullOnboardingRequestId PK
        uniqueidentifier CaseId
        nvarchar ClientId
        nvarchar TriggerReason
        nvarchar Status
        nvarchar UserIdRequest
    }
    ENFORCEMENT_ORDERS {
        uniqueidentifier EnforcementOrderId PK
        uniqueidentifier CaseId
        nvarchar ClientId
        nvarchar Custodian
        nvarchar ActionType
        nvarchar Status
        nvarchar UserIdRequest
        nvarchar UserIdApprove
        bit IrreversibilityConfirmed
    }
    CUSTODIAN_CAPABILITIES {
        uniqueidentifier CustodianCapabilityId PK
        nvarchar Custodian
        nvarchar ActionType
        nvarchar ExecutionMode
        bit RequiresApprovalSoD
        bit IsIrreversible
    }
    AUDIT_LOGS {
        bigint AuditLogId PK
        uniqueidentifier EventId
        uniqueidentifier CaseId
        nvarchar EntityType
        nvarchar ActionType
        nvarchar UserIdActor
        datetime2 TimestampUtc
    }
    OUTBOX_MESSAGES {
        uniqueidentifier OutboxMessageId PK
        nvarchar EventType
        nvarchar DestinationTopic
        nvarchar PayloadJson
        datetime2 ProcessedOnUtc
    }
    CASE_QUEUE_PROJECTIONS {
        uniqueidentifier CaseId PK
        nvarchar CaseNumber
        nvarchar ClientName
        nvarchar Status
        nvarchar SlaLabel
        int OccurrenceCount
        int OpenPendingCount
    }
    CASE_360_PROJECTIONS {
        uniqueidentifier CaseId PK
        nvarchar ClientId
        decimal TotalCustodianBalanceUsd
        decimal DeclaredNetWorthUsd
        decimal DivergencePercent
        nvarchar CurrentRiskRating
    }
    DASHBOARD_METRICS {
        uniqueidentifier DashboardMetricId PK
        char ReferenceMonth
        nvarchar MetricName
        nvarchar DimensionKey
        decimal MetricValue
    }
```

---

## Inventário Consolidado das 34 Tabelas por Schema

| Schema | Qtd | Tabelas (`PK`) | Finalidade |
| :--- | :---: | :--- | :--- |
| **`cases`** | **23** | `Cases` (`CaseId`), `Occurrences` (`OccurrenceId`), `PendingItems` (`PendingItemId`), `PendingChecklists` (`PendingChecklistId`), `PendingTypes` (`PendingTypeId`), `ReturnReasons` (`ReturnReasonId`), `PendingTransitions` (`PendingTransitionId`), `SlaExtensionRequests` (`SlaExtensionRequestId`), `Groups` (`GroupId`), `GroupPermissions` (`GroupPermissionId`), `Users` (`UserId`), `UserGroups` (`UserId, GroupId`), `Customers` (`CustomerId`), `BrAlerts` (`BrAlertId`), `BrUsDivergences` (`BrUsDivergenceId`), `CommunicationTemplates` (`CommunicationTemplateId`), `Communications` (`CommunicationId`), `SarRecords` (`SarRecordId`), `Notifications` (`NotificationId`), `XpFlowsDispatches` (`XpFlowsDispatchId`), `CaseDocuments` (`CaseDocumentId`), `BatchImports` (`BatchImportId`), `MonthlyFollowUpRuns` (`MonthlyFollowUpRunId`) | Núcleo transacional de casos, pendências, SLA, permissões, contexto BR↔US, SAR, lotes CSV/XLSX, documentos e canal XP Flows. |
| **`risk`** | **4** | `RiskQualifications` (`RiskQualificationId`), `ClientRiskHistories` (`ClientRiskHistoryId`), `AccountBalances` (`AccountBalanceId`), `FullOnboardingRequests` (`FullOnboardingRequestId`) | Procedência PEP/Mídia, histórico de reescore de risco, saldos em custodiantes e gatilhos de Full Onboarding. |
| **`enforcement`** | **2** | `EnforcementOrders` (`EnforcementOrderId`), `CustodianCapabilities` (`CustodianCapabilityId`) | Ordens de bloqueio/encerramento com trava física SoD (`UserIdApprove <> UserIdRequest`) e capacidades por custodiante (Apex/Pershing/IB). |
| **`audit`** | **1** | `AuditLogs` (`AuditLogId`) | Trilha imutável (*append-only*) de todas as ações e leituras críticas (`CriticalDataAccessed`). |
| **`outbox`** | **1** | `OutboxMessages` (`OutboxMessageId`) | Transactional Outbox garantindo entrega confiável de eventos para o Azure Service Bus. |
| **`read`** | **3** | `CaseQueueProjections` (`CaseId`), `Case360Projections` (`CaseId`), `DashboardMetrics` (`DashboardMetricId`) | Projeções físicas desnormalizadas (CQRS Nível 2) para leitura ultrarrápida sem `JOINs`. |
| **Total** | **34** | **100% das tabelas mapeadas em SQL e `Compliance.Domain`** | Cobertura integral do escopo MVP + Fase 2. |
