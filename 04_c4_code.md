# C4 · Nível 4 — Code (Agregados Críticos & Padrões)

### Por que Documentar este Nível no Código?
No C4 Model, o **Nível 4 (Code)** é aplicado de forma seletiva apenas às partes de **maior risco regulatório ou complexidade arquitetural**, onde um erro de modelagem poderia gerar falha de auditoria, quebra de sigilo ou violação de segregação de funções.

Aqui documentamos dois pilares implementados em `Compliance.Domain` e `Compliance.Application`:
1. **Agregados de Domínio (`Compliance.Domain`):** entidades ricas com construtores privados, métodos de fábrica (`Open`, `Create`, `Request`) e métodos de transição que validam invariantes antes de qualquer escrita no banco — seguindo a convenção ubíqua 1:1 Banco ↔ C# (`{Singular}Id` e `{Entidade}Id{Ação}` — [ADR-09](../04_adrs.md)).
2. **Orquestração CQRS + GoF Strategy (`Compliance.Application`):** como comandos são despachados sem acoplar controllers a handlers e como a máquina de 9 estados de pendências permanece aberta para extensão e fechada para modificação (SOLID OCP).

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
* **Deduplicação (`CaseMaster` + `DeduplicationKey`):** chave determinística `ClientId::TaxId::CaseType` impede abertura de casos duplicados enquanto houver caso aberto; novas entradas viram linhas em `cases.Occurrences` (`CaseMaster.cs`).
* **Encerramento & Validação Privativos (`#E` / `#I`):** `CaseMaster.Close(...)` e `PendingItem.ValidateAndConclude(...)` rejeitam qualquer ator cujo `isCompliance == false` (`PendingItem.cs`).
* **Segregação de Funções (`SoD`):** `EnforcementOrder.Approve(...)` bloqueia `userIdApprove == UserIdRequest` e exige confirmação explícita de irreversibilidade para `EnforcementAction.Encerramento` — espelhado pela constraint SQL `CK_EnforcementOrders_SoD` (`EnforcementOrder.cs`).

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
