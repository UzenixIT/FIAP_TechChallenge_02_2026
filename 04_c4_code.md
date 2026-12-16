# C4 · Nível 4 — Code (Agregados Críticos & Padrões)

No C4 Model, o **Nível 4 (Code)** é reservado apenas às partes mais críticas do sistema onde invariantes de negócio e segurança exigem precisão de classe/método. Abaixo estão os dois diagramas centrais do *Compliance Task Manager*:

1. **Agregados de Domínio (`Compliance.Domain`)** — 100% puros (zero EF/Dapper/HTTP) seguindo a convenção ubíqua 1:1 com o SQL Server (`{Singular}Id` e `{Entidade}Id{Ação}`).
2. **Orquestração CQRS + GoF Strategy (`Compliance.Application`)** — como comandos são despachados e como a máquina de 9 estados evita `switch` rígidos (SOLID OCP).

---

## 4.1 Diagrama de Classes — Agregados Críticos do Domínio

```mermaid
classDiagram
    class AggregateRoot {
        <<abstract>>
        +IReadOnlyCollection~IDomainEvent~ DomainEvents
        #Raise(IDomainEvent evt)
        +ClearDomainEvents()
    }

    class CaseMaster {
        +Guid CaseId
        +string CaseNumber
        +string ClientId
        +string ClientName
        +string TaxId
        +string CaseType
        +string Severity
        +string Status
        +string UserIdCreate
        +string UserIdAssigned
        +Guid GroupIdAssigned
        +bool HasSar
        +bool HasCoafSecrecy
        +bool HasBrUsDivergence
        +string XpFlowsExternalId
        +string XpFlowsLastStatus
        +Open(...) CaseMaster
        +AppendOccurrence(source, alertId, payload) Occurrence
        +DispatchToXpFlows(target, summary) string
        +ApplyXpFlowsStatusReturn(status, comment)
        +Close(outcome, justification, isCompliance)
    }

    class Occurrence {
        +Guid OccurrenceId
        +Guid CaseId
        +string SourceSystem
        +string ExternalAlertId
        +string DeduplicationKey
        +string PayloadJson
        +string Status
        +DateTime ReceivedAtUtc
        +Create(caseId, source, dedupKey, alertId, payload) Occurrence
    }

    class DeduplicationKey {
        <<value object>>
        +string Value
        +Create(clientId, taxId, caseType) DeduplicationKey
    }

    class PendingItem {
        +Guid PendingItemId
        +string PendingNumber
        +Guid CaseId
        +Guid PendingTypeId
        +Guid PendingItemIdPrerequisite
        +PendingState State
        +int CycleNumber
        +Guid GroupIdAssigned
        +string UserIdAssigned
        +DateTime SlaDueAtUtc
        +SlaStatus SlaStatus
        +bool IsSlaSuspended
        +Create(...) PendingItem
        +Accept(slaDays)
        +SubmitForValidation()
        +ValidateAndConclude(isCompliance)
        +ReturnForCorrection(isCompliance, reason, comment, slaDays)
        +WaitForThirdParty()
        +ResumeFromThirdParty()
    }

    class PendingChecklistItem {
        +Guid PendingChecklistId
        +Guid PendingItemId
        +string Label
        +string Status
        +string FileName
        +bool ComplianceApproved
        +Create(pendingItemId, label) PendingChecklistItem
    }

    class BatchImport {
        +Guid BatchImportId
        +string FileName
        +string BlobUri
        +string Status
        +int TotalRows
        +int CreatedCasesCount
        +int DeduplicatedCount
        +int ErrorRowsCount
        +string UserIdUpload
        +Create(fileName, blobUri, userIdUpload) BatchImport
        +MarkProcessing()
        +MarkCompleted(total, created, dedup, errors)
        +MarkFailed()
    }

    class EnforcementOrder {
        +Guid EnforcementOrderId
        +Guid CaseId
        +string ClientId
        +Custodian Custodian
        +EnforcementAction ActionType
        +EnforcementStatus Status
        +string UserIdRequest
        +string UserIdApprove
        +bool IrreversibilityConfirmed
        +Request(...) EnforcementOrder
        +Approve(userIdApprove, confirmIrreversibility)
    }

    AggregateRoot <|-- CaseMaster
    AggregateRoot <|-- PendingItem
    AggregateRoot <|-- EnforcementOrder
    CaseMaster "1" *-- "1..*" Occurrence : agrupa por DeduplicationKey
    CaseMaster ..> DeduplicationKey : calcula
    CaseMaster "1" o-- "0..*" PendingItem : origina pendencias
    PendingItem "1" *-- "0..*" PendingChecklistItem : exige evidencias
    CaseMaster "1" o-- "0..*" EnforcementOrder : medidas SoD
    BatchImport ..> CaseMaster : dispara via CreateCaseCommand
```

### Invariantes Protegidas em Código
* **Deduplicação (`CaseMaster` + `DeduplicationKey`):** chave determinística `ClientId::TaxId::CaseType` impede abertura de casos duplicados enquanto houver caso aberto; novas entradas viram linhas em `cases.Occurrences` ([CaseMaster.cs](../../../src/Compliance.Domain/Cases/Entities/CaseMaster.cs#L41-L93)).
* **Encerramento & Validação Privativos (`#E` / `#I`):** `CaseMaster.Close(...)` e `PendingItem.ValidateAndConclude(...)` rejeitam qualquer ator cujo `isCompliance == false` ([PendingItem.cs](../../../src/Compliance.Domain/Cases/Entities/PendingItem.cs#L95-L106)).
* **Segregação de Funções (`SoD`):** `EnforcementOrder.Approve(...)` bloqueia `userIdApprove == UserIdRequest` e exige confirmação explícita de irreversibilidade para `EnforcementAction.Encerramento` — espelhado pela constraint SQL `CK_EnforcementOrders_SoD` ([EnforcementOrder.cs](../../../src/Compliance.Domain/Enforcement/Entities/EnforcementOrder.cs#L40-L52)).

---

## 4.2 Diagrama de Classes — CQRS Dispatcher + GoF Strategy (Pendências)

```mermaid
classDiagram
    class PendingItemsController {
        -IDispatcher _dispatcher
        +ExecuteAction(id, request) IActionResult
    }

    class IDispatcher {
        <<interface>>
        +SendAsync~TResult~(ICommand~TResult~ command) Task~TResult~
        +SendAsync(ICommand command) Task
        +QueryAsync~TResult~(IQuery~TResult~ query) Task~TResult~
    }

    class TransitionPendingItemCommandHandler {
        -IPendingItemRepository _pendingRepo
        -ICatalogRepository _catalogRepo
        -IUnitOfWork _uow
        -IEnumerable~IPendingActionStrategy~ _strategies
        +HandleAsync(TransitionPendingItemCommand cmd) Task
    }

    class IPendingActionStrategy {
        <<interface>>
        +string ActionName
        +Execute(PendingItem item, PendingType type, PendingActionContext ctx)
    }

    class AcceptPendingActionStrategy {
        +ActionName = "accept"
    }
    class SubmitValidationActionStrategy {
        +ActionName = "submit-validation"
    }
    class ValidatePendingActionStrategy {
        +ActionName = "validate"
    }
    class ReturnPendingActionStrategy {
        +ActionName = "return"
    }
    class WaitThirdPartyActionStrategy {
        +ActionName = "wait-third-party"
    }
    class ResumePendingActionStrategy {
        +ActionName = "resume"
    }

    class IUnitOfWork {
        <<interface>>
        +RecordAuditAndOutbox(caseId, entityType, entityId, action, actor, before, after, topic)
        +SaveChangesAsync() Task
    }

    PendingItemsController --> IDispatcher
    IDispatcher ..> TransitionPendingItemCommandHandler : resolve via DI
    TransitionPendingItemCommandHandler --> IPendingActionStrategy : seleciona por ActionName
    TransitionPendingItemCommandHandler --> IUnitOfWork : grava Estado + Audit + Outbox ACID
    IPendingActionStrategy <|.. AcceptPendingActionStrategy
    IPendingActionStrategy <|.. SubmitValidationActionStrategy
    IPendingActionStrategy <|.. ValidatePendingActionStrategy
    IPendingActionStrategy <|.. ReturnPendingActionStrategy
    IPendingActionStrategy <|.. WaitThirdPartyActionStrategy
    IPendingActionStrategy <|.. ResumePendingActionStrategy
```

---

**Anterior:** [C3 — Components (03_c3_components.md)](./03_c3_components.md) · **Próximo:** [Deployment & Dynamic Views (05_deployment_and_dynamic.md)](./05_deployment_and_dynamic.md)
