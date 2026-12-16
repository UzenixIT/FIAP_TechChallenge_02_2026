# 00 · Visão Macro da Arquitetura (End-to-End)

Visão de ponta a ponta da plataforma **Compliance Task Manager (XP Offshore / US)** mostrando o fluxo completo: **Usuários & Fontes → Web → BFF → API → SQL / Blob / Service Bus → Workers → Sistemas Externos**.

---

## Diagrama Macro (Web → BFF → API → Dados/Blob/Bus → Workers → Externos)

```mermaid
flowchart LR
    subgraph ENTRY["1 · Entrada"]
        USR["Usuários Work Hub\nCompliance · Operations\nSales · Daily Bankers · Supervisor"]
        SRC["Fontes de Alertas\nLexisNexis · Transacional\nWires · Compliance BR"]
    end

    subgraph WEB["2 · Web"]
        SPA["Portal Web\nCompliance Work Hub\n(React · TypeScript · Soma DS)"]
    end

    subgraph BFF_G["3 · BFF"]
        BFF["Compliance.Bff\n(.NET · Sem acesso ao banco)\nData Masking SAR/COAF\nTrava 403 em rotas restritas"]
    end

    subgraph API_G["4 · API Core"]
        API["Compliance.Api\n(.NET · DDD + CQRS)\nDeduplicação · 9 Estados\nSLA · SoD · Outbox ACID"]
    end

    subgraph INFRA["5 · Dados, Blob & Bus"]
        SQL[("SQL Server\n6 Schemas · 34 Tabelas\nWrite ACID + Read [read].*")]
        BLOB[("Azure Blob Storage\nPlanilhas CSV/XLSX\ne Evidências / PDFs")]
        BUS[("Azure Service Bus\ndomain-events\nintake-events\ncritical-access-audit")]
    end

    subgraph WRK_G["6 · Workers"]
        WRK["Compliance.Workers\n(.NET · 7 Serviços)\nOutboxRelay · IntakeWorker\nCqrsProjection · XpFlowsSync\nCriticalAudit · SLA · Enforcement"]
    end

    subgraph EXT["7 · Sistemas Externos"]
        AAD["Azure AD (Entra ID)\nLogin SSO e Perfis"]
        XPF["XP Flows (ADR-07)\nCanal leve de exibição\ne retorno de status"]
        CUST["Custodiantes US\nApex (API)\nPershing · IB"]
        BI["Databricks & Power BI\nFechamento Mensal\nAté 10 KPIs"]
        DYN["Dynatrace\nMonitoramento e Traces"]
    end

    %% Fluxo principal esquerda -> direita
    USR --> SPA
    SPA -- "/api/bff/*" --> BFF
    BFF -- "HTTP + Perfil" --> API
    SRC -- "Alertas HTTP" --> API

    API -- "EF Core + Dapper" --> SQL
    API -- "Upload Lotes" --> BLOB

    SQL -- "Outbox Polling" --> WRK
    BLOB -- "Download Lotes" --> WRK
    BUS <-- "Pub / Sub" --> WRK
    WRK -- "MERGE [read].*" --> SQL

    SPA -. "SSO" .-> AAD
    WRK -- "Despacho" --> XPF
    XPF -. "Callback Status" .-> API
    WRK -- "Ordens SoD" --> CUST
    WRK -. "Dados BI" .-> BI
    WRK -. "Telemetria" .-> DYN

    %% Estilização C4 amigável
    classDef person fill:#08427B,stroke:#052E56,color:#FFFFFF,font-weight:bold
    classDef app fill:#438DD5,stroke:#2E6295,color:#FFFFFF,font-weight:bold
    classDef core fill:#1168BD,stroke:#0B4884,color:#FFFFFF,font-weight:bold
    classDef store fill:#2B6CB0,stroke:#1A365D,color:#FFFFFF,font-weight:bold
    classDef ext fill:#6B7280,stroke:#4B5563,color:#FFFFFF

    class USR person
    class SPA,BFF,WRK app
    class API core
    class SQL,BLOB,BUS store
    class SRC,AAD,XPF,CUST,BI,DYN ext
```

---

## Resumo do Fluxo em 7 Etapas

| Etapa | Bloco | Papel no Sistema |
| :---: | :--- | :--- |
| **1** | **Entrada** | Analistas operam pelo portal e fontes externas (LexisNexis, Transacional, Wires, Compliance BR) enviam alertas. |
| **2** | **Web (`React`)** | Interface única (*Compliance Work Hub*) com Casos, Pendências, Validação, Importação de Lotes CSV/XLSX, SLA e Auditoria. |
| **3** | **BFF (`Compliance.Bff`)** | Borda de segurança: resolve identidade, oculta dados sigilosos (**SAR/COAF**) de perfis não-Compliance e aplica trava `403`. **Não acessa SQL nem Blob.** |
| **4** | **API (`Compliance.Api`)** | Núcleo de domínio: executa deduplicação, máquina de 9 estados, validações privativas (`#E`/`#I`), SoD e grava **Estado + Auditoria + Outbox** na mesma transação ACID. |
| **5** | **SQL / Blob / Bus** | **SQL Server** guarda as **34 tabelas** (escrita + leitura CQRS `[read].*`); **Blob Storage** guarda arquivos CSV/XLSX e evidências; **Service Bus** distribui eventos assíncronos. |
| **6** | **Workers (`Compliance.Workers`)** | Publica o Outbox no Bus, processa lotes CSV/XLSX (`IntakeWorker`), atualiza projeções de leitura (`CqrsProjectionWorker`) e integra com canais externos. |
| **7** | **Externos** | **Azure AD** (SSO), **XP Flows** (canal leve de ação — ADR-07), **Custodiantes US** (Apex/Pershing/IB), **Databricks/Power BI** (KPIs) e **Dynatrace** (APM). |
