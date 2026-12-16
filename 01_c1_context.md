# C4 · Nível 1 — System Context (Contexto do Sistema)

### Objetivo & Problema de Negócio
O **Compliance Task Manager** é a plataforma central da **XP Offshore / US** para orquestrar investigações, pendências operacionais, prazos regulatórios (SLA BR/US) e medidas restritivas de clientes offshore sob exigência da **SEC, FINRA, FinCEN/BSA e LGPD**.

O sistema resolve quatro dores críticas da operação atual:
* **Fragmentação e duplicidade de alertas:** alertas vindos de várias fontes (LexisNexis, monitoramento transacional, Wires/ACH, Compliance BR e planilhas em lote) passam por um **funil único de Intake com deduplicação automática**, evitando casos duplicados para o mesmo cliente e problema em aberto.
* **Governança de SLA e fluxo de trabalho:** substitui controles manuais por uma **máquina de 9 estados**, prazos úteis configuráveis por tipo de pendência e trava privativa para que apenas o Compliance valide ou encerre demandas (`#E` / `#I`).
* **Sigilo regulatório e segregação de funções (SoD):** protege dados sensíveis de **SAR / COAF** contra exposição a áreas não autorizadas e garante dupla validação (`UserIdApprove != UserIdRequest`) em medidas restritivas/encerramento de contas nos custodiantes US.
* **Rastreabilidade para auditoria:** toda mutação de estado e toda leitura de dado sigiloso gera trilha imutável (*append-only*), pronta para fiscalização regulatória e fechamento mensal no BI.

### Fronteira do Sistema (O que fica dentro × O que fica fora)
* **Dentro do Compliance Task Manager:** 100% da lógica de negócio de Compliance (casos, ocorrências, deduplicação, 9 estados, motor de SLA, checklist/evidências, qualificação de risco, aprovações SoD, sigilo SAR/COAF e auditoria imutável).
* **Fora do sistema (sistemas externos integrados):** autenticação corporativa (**Azure AD / Entra ID**), disparo de alertas de origem (**LexisNexis, Transacional, Wires, Compliance BR**), canal leve de exibição ao analista (**XP Flows — ADR-07**), execução final de bloqueio/encerramento nos **Custodiantes US** (**Apex, Pershing e Interactive Brokers**), BI corporativo (**Databricks / Power BI**) e observabilidade (**Dynatrace**).

---

## Diagrama de Contexto (C1)

```mermaid
flowchart TB
    P_COMP["Analista de Compliance\nInvestiga, valida e encerra casos"]
    P_EXEC["Executor Operacional\nTrata pendências atribuídas"]
    P_SUP["Supervisor / Auditor\nAprova SoD e audita SLAs"]

    SYS["Compliance Task Manager\nGestão de Casos, SLA, SoD e Auditoria"]

    EXT_INTAKE["Fontes de Alertas\nLexisNexis · Transacional · Wires · BR"]
    EXT_AAD["Azure AD (Entra ID)\nLogin SSO e perfis"]
    EXT_XPF["XP Flows (ADR-07)\nCanal leve de ação e retorno"]
    EXT_CUST["Custodiantes US\nApex · Pershing · IB"]
    EXT_BI["Databricks & Power BI\nFechamento mensal e KPIs"]
    EXT_DYN["Dynatrace\nMonitoramento e logs"]

    P_COMP -- "Casos, validação e lotes" --> SYS
    P_EXEC -- "Pendências e evidências" --> SYS
    P_SUP -- "Aprovações e auditoria" --> SYS
    EXT_INTAKE -- "Alertas" --> SYS

    SYS -- "SSO" --> EXT_AAD
    SYS <-->|"Despacho / Status"| EXT_XPF
    SYS -- "Ordens SoD" --> EXT_CUST
    SYS -. "Dados BI" .-> EXT_BI
    SYS -. "Telemetria" .-> EXT_DYN

    classDef person fill:#08427B,stroke:#052E56,color:#FFFFFF,font-weight:bold
    classDef system fill:#1168BD,stroke:#0B4884,color:#FFFFFF,font-weight:bold
    classDef external fill:#6B7280,stroke:#4B5563,color:#FFFFFF

    class P_COMP,P_EXEC,P_SUP person
    class SYS system
    class EXT_AAD,EXT_DYN,EXT_INTAKE,EXT_XPF,EXT_CUST,EXT_BI external
```

---

## Catálogo de Personas e Fronteiras de Acesso

| Persona | Perfil / Grupo | Capacidades Principais | Restrições de Segurança |
| :--- | :--- | :--- | :--- |
| **Analista de Compliance** | `Compliance` (`COMPLIANCE_OFFSHORE`) | Abrir/encerrar casos, importar lotes CSV/XLSX, validar ou devolver pendências, visualizar SAR/COAF, consultar Auditoria | Toda leitura de caso com SAR/COAF gera trilha `CriticalDataAccessed` |
| **Executor Operacional** | `Operations`, `Sales` | Aceitar pendências da sua fila/grupo, anexar evidências, aguardar terceiros (`#G`), submeter para validação | **Data Masking** de SAR/COAF no BFF; bloqueio `403 Forbidden` em `/audit`, `/work/validation` e `/intake/batches` |
| **Supervisor / Auditor** | `Supervisor` / Compliance Officer | Aprovar ordens de enforcement com **Segregação de Funções (SoD)** (`UserIdApprove != UserIdRequest`) e acompanhar SLAs | Não pode aprovar ordens solicitadas por si mesmo (trava de Domínio + `CK_EnforcementOrders_SoD` no SQL) |

---

## Catálogo de Sistemas Externos

| Sistema Externo | Direção | Papel na Arquitetura | Referência |
| :--- | :---: | :--- | :--- |
| **Azure AD (Entra ID)** | Saída / SSO | Identidade corporativa, emissão de JWT e mapeamento de grupos RBAC | [ADR-08](../04_adrs.md) |
| **Fontes de Alertas** (LexisNexis, Transacional, Wires, Compliance BR) | Entrada | Ingestão padronizada de alertas via HTTP (`POST /internal/intake/alerts`) ou tópico `intake-events` | `IntakeController.cs` |
| **XP Flows** | Bidirecional | **ADR-07:** atua estritamente como canal leve para exibir informações do caso ao analista e devolver o status da ação. 100% da lógica de negócio permanece no Compliance Task Manager | [ADR-07](../04_adrs.md) |
| **Custodiantes US** (Apex, Pershing, IB) | Saída | Execução de medidas restritivas/encerramento após aprovação com SoD (Apex via API; Pershing e IB via fluxo assistido) | `EnforcementOrder.cs` |
| **Databricks & Power BI** | Saída | Consumo de dados consolidados (camada Bronze) para fechamento mensal e até 10 KPIs regulatórios | [05_contratos_e_topologia.md](../05_contratos_e_topologia.md) |
| **Dynatrace** | Saída (Passiva) | APM, traces distribuídos e alertas operacionais de Workers/APIs | — |

---

**Próximo nível:** [C2 — Containers (02_c2_containers.md)](./02_c2_containers.md)
