# C4 · Visões Complementares — Deployment & Dynamic

### Visões Operacionais e Comportamentais
Além dos 4 níveis estáticos (C1–C4), o C4 Model prevê duas visões oficiais indispensáveis para validação com times de **Cloud, Infraestrutura, Segurança e SRE**:

1. **Deployment View (Infraestrutura):** mostra onde cada container roda em produção na **Microsoft Azure (XP Offshore)** — isolado em VNet privada, utilizando *Private Endpoints* para SQL Server e Service Bus, *Managed Identity* + *Key Vault* (zero senhas fixas em código) e telemetria no **Dynatrace** — e como o ambiente local (`docker-compose.yml`) espelha exatamente a mesma topologia.
2. **Dynamic View (Fluxos em Tempo de Execução):** demonstra, passo a passo numerado, como os containers colaboram nos **6 fluxos críticos** da solução:
   * **Fluxo A:** Abertura Manual (`+ Novo Caso`) & Alerta Individual Externo + Deduplicação + CQRS Nível 2
   * **Fluxo B:** Importação em Lote (CSV/XLSX) + Blob Storage + Service Bus (`IntakeWorker`)
   * **Fluxo C:** Canal Leve XP Flows (ADR-07)
   * **Fluxo D:** Segurança, Data Masking (SAR/COAF), Trava `403` e Auditoria de Leitura Crítica
   * **Fluxo E:** Máquina de 9 Estados da Pendência & Regras de SLA (`#E`, `#G`, `#I`)
   * **Fluxo F:** Aprovação com Segregação de Funções (`SoD`) & Enforcement nos Custodiantes US

---

## 1. Deployment View — Ambiente de Produção (Azure / XP Cloud)

Em produção, apenas o **Azure Front Door / Static Web Apps** recebe tráfego do browser corporativo (autenticado via **Entra ID / VPN**). Os containers `Compliance.Bff`, `Compliance.Api` e `Compliance.Workers` executam em rede privada (**AKS / App Service**) acessando SQL Server, Blob Storage e Service Bus exclusivamente por **Private Link** e **Managed Identity**.

```mermaid
flowchart LR
    subgraph ACCESS["Acesso"]
        USER["Usuários\nBrowser · VPN"]
        AAD["Azure AD\nLogin SSO"]
    end

    subgraph AZURE["Microsoft Azure (XP Offshore)"]
        subgraph EDGE_NODE["Borda"]
            FRONT["Front Door / SWA\nMicrofrontend Work Hub"]
        end

        subgraph COMPUTE["AKS / App Service (VNet)"]
            POD_BFF["Compliance.Bff\nMasking e 403"]
            POD_API["Compliance.Api\nDomínio e CQRS"]
            POD_WRK["Compliance.Workers\n7 serviços"]
        end

        subgraph DATA_PAAS["PaaS (Private Link)"]
            SQL_AZ[("Azure SQL\n34 Tabelas")]
            BLOB_AZ[("Blob Storage\nArquivos")]
            SB_AZ[("Service Bus\nEventos + DLQ")]
        end

        subgraph OBS_BI["Segurança, Obs. & BI"]
            KV["Key Vault\nSegredos"]
            DYN["Dynatrace\nAPM e alertas"]
            DBX["Databricks -> BI\nKPIs mensais"]
        end
    end

    USER --> FRONT
    AAD -. "SSO" .-> FRONT
    FRONT --> POD_BFF --> POD_API
    POD_API --> SQL_AZ & BLOB_AZ
    POD_WRK --> SQL_AZ & BLOB_AZ & SB_AZ
    POD_WRK -. "Segredos" .-> KV
    POD_WRK -. "Logs" .-> DYN
    POD_WRK -. "BI" .-> DBX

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

## 2. Dynamic View — Fluxo A: Abertura Manual (`+ Novo Caso`) & Alerta Externo + Deduplicação + CQRS Nível 2

Este fluxo mostra os dois caminhos de entrada unitária: **abertura manual pelo analista** no Portal Web (`+ Novo Caso`) e **alerta individual de sistemas externos** (LexisNexis, Transacional, Wires, Compliance BR). Ambos convergem para o mesmo `CreateCaseCommand`, passando pela mesma regra de **deduplicação** (`ClientId::TaxId::CaseType`), gravação ACID de **Estado + Auditoria + Outbox** e atualização automática da fila de leitura (`[read].CaseQueueProjections`).

```mermaid
sequenceDiagram
    autonumber
    actor Comp as Analista Compliance
    participant SPA as Portal Web (+ Novo Caso)
    participant BFF as Compliance.Bff
    participant EXT as Fonte Externa (LexisNexis / BR / Wires)
    participant API as Compliance.Api (CreateCaseCommand)
    participant SQL as SQL Server (Write + Read)
    participant RELAY as OutboxRelayWorker
    participant SB as Service Bus (domain-events)
    participant PROJ as CqrsProjectionWorker

    alt Entrada Manual pelo Portal
        Comp->>SPA: Preenche modal "+ Novo Caso" e envia
        SPA->>BFF: POST /api/bff/cases (JSON)
        BFF->>API: POST /internal/cases + headers X-Actor-*
    else Alerta Individual de Sistema Externo
        EXT->>API: POST /internal/intake/alerts (IncomingAlertDto)
    end

    API->>SQL: FindOpenByClientAndType(ClientId, CaseType)

    alt Não existe caso em aberto
        API->>SQL: ACID: CaseMaster.Open() -> INSERT Cases + 1ª Occurrence + AuditLog + Outbox (CaseCreated)
        API-->>BFF: 201 Created (WasDeduplicated = false)
        BFF-->>SPA: 201 Created (ou 202 Accepted p/ Fonte Externa)
    else Já existe caso em aberto
        API->>SQL: ACID: AppendOccurrence() -> INSERT Occurrence + AuditLog + Outbox (OccurrenceAppended)
        API-->>BFF: 201 Created (WasDeduplicated = true)
        BFF-->>SPA: 201 Created (ou 202 Accepted p/ Fonte Externa)
    end

    RELAY->>SQL: Polling outbox.OutboxMessages (1s)
    RELAY->>SB: Publica evento em topic "domain-events"
    SB->>PROJ: Entrega na subscription "cqrs-projection-worker"
    PROJ->>SQL: MERGE [read].[CaseQueueProjections] e [read].[Case360Projections]
```

---

## 3. Dynamic View — Fluxo B: Importação em Lote (CSV/XLSX) + Blob + Service Bus (`IntakeWorker`)

Este fluxo ilustra como o sistema absorve planilhas com centenas ou milhares de alertas **sem travar o portal**, garantindo atomicidade via **Outbox**, processamento assíncrono no **Service Bus**, **deduplicação linha a linha** (evitando casos repetidos mesmo dentro da mesma planilha) e atualização automática da fila de leitura (`[read].CaseQueueProjections`).

```mermaid
sequenceDiagram
    autonumber
    actor Comp as Analista Compliance
    participant SPA as Portal Web (MFE · BatchImportModal)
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

## 4. Dynamic View — Fluxo C: Canal Leve XP Flows (ADR-07)

Este fluxo demonstra na prática o [ADR-07](../04_adrs.md): o **Compliance Task Manager** envia ao **XP Flows** apenas o contexto necessário para o analista tomar a ação; quando o XP Flows devolve o status via callback, toda regra de validação, auditoria e encerramento continua sendo decidida e persistida exclusivamente dentro do nosso domínio.

```mermaid
sequenceDiagram
    autonumber
    actor Comp as Analista Compliance
    participant SPA as Portal Web (MFE)
    participant BFF as Compliance.Bff
    participant API as Compliance.Api
    participant SQL as SQL Server
    participant WRK as OutboxRelay + XpFlowsSyncWorker
    participant XPF as XP Flows (Canal Leve)

    Comp->>SPA: Clica "Despachar para XP Flows" no caso
    SPA->>BFF: POST /api/bff/cases/{id}/xpflows/dispatch
    BFF->>API: POST /internal/cases/{id}/xpflows/dispatch
    API->>SQL: ACID: CaseMaster.DispatchToXpFlows + AuditLog + Outbox (XpFlowsTaskDispatched)
    API-->>BFF: 200 OK (xpFlowsTaskId)
    BFF-->>SPA: 200 OK (xpFlowsTaskId)
    WRK->>XPF: Envia payload leve (contexto de exibição ao analista)

    Note over XPF: Analista visualiza contexto no XP Flows e seleciona status da ação
    XPF->>API: Callback POST /internal/cases/{id}/xpflows/callback (returnedStatus)
    API->>SQL: ACID: CaseMaster.ApplyXpFlowsStatusReturn + AuditLog + Outbox (XpFlowsStatusReturned)
    Note over API,SQL: 100% da decisão de estado, SLA, validação e encerramento permanece no Compliance Task Manager
```

---

## 5. Dynamic View — Fluxo D: Segurança, Data Masking (SAR/COAF), Trava `403` e Auditoria Crítica

Este fluxo mostra como o **BFF** protege dados regulatórios sigilosos na borda ([ADR-06](../04_adrs.md), [ADR-08](../04_adrs.md)): usuários fora do perfil `Compliance` recebem a lista de casos com flags `SAR`/`COAF` mascarados e tomam `403 Forbidden` em rotas restritas (`/audit`, `/work/validation`, `/intake/batches`). Já quando um analista de `Compliance` abre um caso sigiloso, a API grava `CriticalDataAccessed` e enfileira na fila dedicada `critical-access-audit`.

```mermaid
sequenceDiagram
    autonumber
    actor User as Usuário (Azure AD)
    participant BFF as Compliance.Bff
    participant API as Compliance.Api
    participant SQL as SQL Server (audit + outbox)
    participant SB as Service Bus (critical-access-audit)
    participant AUDW as CriticalAuditWorker

    alt Perfil != Compliance (Operations, Sales, Supervisor)
        User->>BFF: GET /api/bff/cases
        BFF->>API: GET /internal/cases
        API-->>BFF: Lista completa
        BFF->>BFF: CaseDataMaskingService oculta HasSar e HasCoafSecrecy
        BFF-->>User: 200 OK (dados sigilosos mascarados)

        User->>BFF: GET /api/bff/audit (ou /work/validation ou /intake/batches)
        BFF-->>User: 403 Forbidden (bloqueado na borda)
    else Perfil == Compliance
        User->>BFF: GET /api/bff/cases/{id} (caso com SAR/COAF)
        BFF->>API: GET /internal/cases/{id}
        API->>SQL: Grava CriticalDataAccessed em audit.AuditLogs + outbox
        SQL-->>SB: OutboxRelay publica na fila critical-access-audit
        SB->>AUDW: Processa trilha de acesso crítico
        API-->>BFF: 200 OK (detalhe completo com flags SAR/COAF)
        BFF-->>User: 200 OK
    end
```

---

## 6. Dynamic View — Fluxo E: Máquina de 9 Estados da Pendência & Regras de SLA (`#E`, `#G`, `#I`)

Este diagrama detalha todas as transições válidas da entidade `PendingItem` (implementadas com **GoF Strategy** em `IPendingActionStrategy`), evidenciando suspensão de SLA quando depende de terceiros ou pré-requisito (`#G`) e a trava privativa de validação/conclusão exclusiva do Compliance (`#E` / `#I`).

```mermaid
flowchart TB
    START(("Início"))

    BLQ(["2 · Bloqueada\nSLA suspenso (#G)"])
    NOVA(["1 · Nova\nAguardando aceite"])
    AND(["3 · Em Andamento\nSLA correndo"])
    TERC(["4 · Aguardando Terceiro\nSLA suspenso (#G)"])
    VAL(["5 · Enviada p/ Validação\nFila exclusiva Compliance"])
    DEV(["6 · Devolvida\nMotivo + Ciclo + 1"])
    REENV(["7 · Reenviada\nCorrigida pelo executor"])
    CONC(["8 · Concluída\nPrivativo Compliance (#E/#I)"])
    CANC(["9 · Cancelada\nAceite Compliance"])

    START -- "Com pré-requisito" --> BLQ -- "Pré-requisito OK" --> NOVA
    START -- "Criação direta" --> NOVA

    NOVA -- "Aceitar (inicia SLA)" --> AND
    NOVA -. "Cancelar" .-> CANC

    AND <-->|"Aguardar / Retomar (#G)"| TERC
    AND -- "Submeter checklist" --> VAL
    AND -. "Cancelar" .-> CANC

    VAL -- "Compliance valida (#E/#I)" --> CONC
    VAL -- "Compliance devolve" --> DEV

    DEV -- "Corrige e reenvia" --> REENV -- "Retoma tratativa" --> AND
    DEV -. "Retoma direto" .-> AND

    classDef start fill:#0F172A,stroke:#0F172A,color:#FFFFFF,font-weight:bold
    classDef active fill:#1168BD,stroke:#0B4884,color:#FFFFFF,font-weight:bold
    classDef newst fill:#438DD5,stroke:#2E6295,color:#FFFFFF,font-weight:bold
    classDef paused fill:#D97706,stroke:#B45309,color:#FFFFFF,font-weight:bold
    classDef review fill:#6D28D9,stroke:#5B21B6,color:#FFFFFF,font-weight:bold
    classDef rework fill:#DC2626,stroke:#B91C1C,color:#FFFFFF,font-weight:bold
    classDef done fill:#15803D,stroke:#166534,color:#FFFFFF,font-weight:bold
    classDef cancel fill:#6B7280,stroke:#4B5563,color:#FFFFFF,font-weight:bold

    class START start
    class NOVA newst
    class AND active
    class BLQ,TERC paused
    class VAL review
    class DEV,REENV rework
    class CONC done
    class CANC cancel
```

---

## 7. Dynamic View — Fluxo F: Aprovação com Segregação de Funções (`SoD`) & Enforcement nos Custodiantes US

Este fluxo garante conformidade estrita em medidas de alto impacto (bloqueio ou encerramento de conta): o sistema valida **duplamente** — no domínio (`EnforcementOrder.Approve`) e na constraint física do banco (`CK_EnforcementOrders_SoD`) — que o aprovador é diferente do solicitante (`UserIdApprove != UserIdRequest`), exigindo confirmação explícita de irreversibilidade antes de despachar ao custodiante (**Apex** via API ou **Pershing / IB** em fluxo assistido).

```mermaid
sequenceDiagram
    autonumber
    actor Req as Solicitante (Compliance)
    actor App as Aprovador (UserIdApprove != UserIdRequest)
    participant API as Compliance.Api
    participant SQL as SQL Server (enforcement + audit + outbox)
    participant SB as Service Bus
    participant EnfW as EnforcementWorker
    participant Cust as Custodiante US (Apex / Pershing / IB)

    Req->>API: Solicita Bloqueio / Encerramento (validado por CustodianCapabilities)
    API->>SQL: INSERT EnforcementOrders (AguardandoAprovacao, UserIdRequest) + Audit

    App->>API: Aprova Ordem (com confirmação de irreversibilidade se Encerramento)
    API->>API: EnforcementOrder.Approve() valida UserIdApprove != UserIdRequest
    API->>SQL: UPDATE Status = Aprovada (constraint CK_EnforcementOrders_SoD) + Audit + Outbox

    SQL-->>SB: OutboxRelay publica evento em domain-events
    SB->>EnfW: Entrega na subscription enforcement-worker
    EnfW->>Cust: Executa ordem (Apex API ou fila assistida Pershing/IB)
    Cust-->>EnfW: Confirmação de execução (CustodianReference)
    EnfW->>SQL: UPDATE Status = Confirmada + AuditLog + atualiza caso/pendência
```

---

**Anterior:** [C4 — Code (04_c4_code.md)](./04_c4_code.md) · **Voltar ao índice:** [README.md](./README.md)
