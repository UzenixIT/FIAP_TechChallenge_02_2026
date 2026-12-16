# C4 · Nível 1 — System Context (Contexto do Sistema)

Este diagrama posiciona o **Compliance Task Manager** como uma unidade única dentro do ecossistema da **XP Offshore / US**, destacando todas as personas que interagem com a plataforma e todos os sistemas externos (upstream e downstream).

---

## Diagrama de Contexto (C1)

```mermaid
flowchart TB
    %% Perfis de Usuários
    P_COMP["Analista de Compliance\n(Compliance Offshore US)\nInvestiga casos, valida checklists,\nimporta lotes e gerencia SAR/COAF"]
    P_EXEC["Executor Operacional\n(Operations · Sales · Daily Bankers)\nTrata pendências atribuídas\ne envia evidências para validação"]
    P_SUP["Supervisor / Auditor\n(Liderança & Auditoria)\nAprova medidas com SoD\ne acompanha SLAs e auditoria"]

    %% Sistema em foco
    SYS["Compliance Task Manager\n(Plataforma XP Offshore · SEC / FINRA / FinCEN / LGPD)\nCasos, deduplicação, 9 estados, SLA BR/US,\nsigilo SAR/COAF, SoD e auditoria imutável"]

    %% Sistemas Externos
    EXT_AAD["Azure AD (Entra ID)\nLogin corporativo SSO e perfis"]
    EXT_DYN["Dynatrace\nMonitoramento, logs e alertas"]
    EXT_INTAKE["Fontes de Alertas\n(LexisNexis · Transacional · Wires · BR)\nEnviam alertas de risco e compliance"]
    EXT_XPF["XP Flows (ADR-07)\nCanal leve de exibição ao analista\ne retorno do status da tratativa"]
    EXT_CUST["Custodiantes US\n(Apex · Pershing · Interactive Brokers)\nExecutam bloqueios e encerramentos"]
    EXT_BI["Databricks & Power BI\nFechamento mensal e KPIs regulatórios"]

    %% Relacionamentos
    P_COMP -- "Gerencia casos, valida e importa lotes" --> SYS
    P_EXEC -- "Executa pendências (SAR/COAF ocultos)" --> SYS
    P_SUP -- "Aprova medidas (SoD) e audita" --> SYS

    EXT_INTAKE -- "Alertas (API / Fila)" --> SYS
    SYS -- "Autenticação SSO" --> EXT_AAD
    SYS -- "Envia contexto da tarefa" --> EXT_XPF
    EXT_XPF -- "Devolve status da ação" --> SYS
    SYS -- "Ordens aprovadas (SoD)" --> EXT_CUST
    SYS -- "Dados para BI" --> EXT_BI
    SYS -. "Telemetria" .-> EXT_DYN

    %% Estilização C4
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
| **Executor Operacional** | `Operations`, `Sales`, `DailyBankers` | Aceitar pendências da sua fila/grupo, anexar evidências, aguardar terceiros (`#G`), submeter para validação | **Data Masking** de SAR/COAF no BFF; bloqueio `403 Forbidden` em `/audit`, `/work/validation` e `/intake/batches` |
| **Supervisor / Auditor** | `Supervisor` / Compliance Officer | Aprovar ordens de enforcement com **Segregação de Funções (SoD)** (`UserIdApprove != UserIdRequest`) e acompanhar SLAs | Não pode aprovar ordens solicitadas por si mesmo (trava de Domínio + `CK_EnforcementOrders_SoD` no SQL) |

---

## Catálogo de Sistemas Externos

| Sistema Externo | Direção | Papel na Arquitetura | Referência |
| :--- | :---: | :--- | :--- |
| **Azure AD (Entra ID)** | Saída / SSO | Identidade corporativa, emissão de JWT e mapeamento de grupos RBAC | [ADR-06](../04_adrs.md) |
| **Fontes de Alertas** (LexisNexis, Transacional, Wires, Compliance BR) | Entrada | Ingestão padronizada de alertas via HTTP (`POST /internal/intake/alerts`) ou tópico `intake-events` | [IntakeController.cs](../../../src/Compliance.Api/Controllers/IntakeController.cs) |
| **XP Flows** | Bidirecional | **ADR-07:** atua estritamente como canal leve para exibir informações do caso ao analista e devolver o status da ação. 100% da lógica de negócio permanece no Compliance Task Manager | [ADR-07](../04_adrs.md) |
| **Custodiantes US** (Apex, Pershing, IB) | Saída | Execução de medidas restritivas/encerramento após aprovação com SoD (Apex via API; Pershing e IB via fluxo assistido) | [EnforcementOrder.cs](../../../src/Compliance.Domain/Enforcement/Entities/EnforcementOrder.cs) |
| **Databricks & Power BI** | Saída | Consumo de dados consolidados (camada Bronze) para fechamento mensal e até 10 KPIs regulatórios | [05_contratos_e_topologia.md](../05_contratos_e_topologia.md) |
| **Dynatrace** | Saída (Passiva) | APM, traces distribuídos e alertas operacionais de Workers/APIs | — |

---

**Próximo nível:** [C2 — Containers (02_c2_containers.md)](./02_c2_containers.md)
