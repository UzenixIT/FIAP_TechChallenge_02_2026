# Documentação de Arquitetura — C4 Model

**Sistema:** Compliance Task Manager (XP Offshore / US)  
**Padrão:** [C4 Model (Simon Brown)](https://c4model.com/) — Níveis C1, C2, C3, C4 + Deployment & Dynamic  
**Reguladores:** SEC · FINRA · FinCEN/BSA · LGPD  
**Código-fonte de referência:** `c:\Projects\taskmanager\src` e `c:\Projects\taskmanager\frontend`

---

## Mapa de Navegação (Zoom Progressivo)

| Nível | Documento | Público-alvo | O que responde |
| :---: | --- | --- | --- |
| **Macro** | [00_visao_macro.md](./00_visao_macro.md) | Todos (abertura da reunião) | Fluxo ponta a ponta em uma única visão: `Web → BFF → API → SQL / Blob / Service Bus → Workers → Externos`. |
| **C1** | [01_c1_context.md](./01_c1_context.md) | Negócio, Compliance, Gestão & Engenharia | Quem usa o sistema e com quais sistemas externos ele se integra? |
| **C2** | [02_c2_containers.md](./02_c2_containers.md) | Arquitetos, Tech Leads & Infra/Sec | Quais aplicações, workers, bancos, storage e mensageria compõem o sistema e como se comunicam? |
| **C3** | [03_c3_components.md](./03_c3_components.md) | Engenheiros Backend, Frontend & QA | Quais módulos internos (Controllers, Handlers, Strategies, Stores, Workers, Telas) vivem em cada container? |
| **C4** | [04_c4_code.md](./04_c4_code.md) | Desenvolvedores & Code Reviewers | Como os agregados críticos do domínio (`CaseMaster`, `PendingItem`, `BatchImport`, `EnforcementOrder`) e padrões GoF/CQRS estão modelados em código? |
| **Dados** | [06_modelo_dados_34_tabelas.md](./06_modelo_dados_34_tabelas.md) | Arquitetos de Dados, DBAs & Engenharia | Todas as **34 tabelas** em **6 schemas** (`cases`, `risk`, `enforcement`, `audit`, `outbox`, `read`) em 3 diagramas ER completos. |
| **Supp.** | [05_deployment_and_dynamic.md](./05_deployment_and_dynamic.md) | SRE, DevOps, Cloud & Arquitetos | Onde os containers rodam (Dev Docker × Produção Azure/XP) e qual a sequência numerada dos fluxos críticos? |
| **Draw.io** | [compliance_task_manager_c4.drawio](./compliance_task_manager_c4.drawio) | Todos (apresentação visual / exportação PNG/PDF) | Arquivo Draw.io multi-abas com **7 abas**: `0 · Visão Macro`, `C1 · Context`, `C2 · Containers`, `C3 · API & BFF`, `C3 · Workers & Bus`, `Dados · 34 Tabelas` e `Deployment (Azure · XP)`. |
| **HTML** | [documentacao_c4.html](./documentacao_c4.html) | Todos (duplo clique no Chrome/Edge · Exportar PDF) | Portal único autocontido em HTML com todas as 7 seções, diagramas com Zoom/Tela Cheia, 25 referências clicáveis (ADRs e código) e botão **Imprimir / Salvar PDF**. |

---

## Legenda Visual Padrão C4

Todos os diagramas (Mermaid e Draw.io) nesta pasta seguem a paleta cromática oficial do C4 Model:

| Cor | Elemento C4 | Significado |
| :---: | --- | --- |
| Azul escuro (`#08427B`) | **Person** | Persona / perfil de usuário humano (ex.: Analista de Compliance, Operations, Sales, Daily Bankers, Supervisor) |
| Azul médio (`#1168BD`) | **Software System** | O sistema sob análise (*Compliance Task Manager*) |
| Cinza (`#6B7280`) | **External System** | Sistema externo à fronteira do projeto (ex.: Azure AD, LexisNexis, XP Flows, Custodiantes, Databricks) |
| Azul vivo (`#438DD5`) | **Container** | Unidade executável ou de armazenamento independente (SPA, API, BFF, Workers, SQL Server, Blob, Service Bus) |
| Azul claro (`#85BBF0`) | **Component** | Agrupamento lógico de classes/módulos dentro de um Container (Controllers, Handlers, Strategies, Repositories) |

---

## Como abrir os diagramas Draw.io

1. **No VS Code:** instale a extensão *Draw.io Integration* (`hediet.vscode-drawio`) e abra diretamente [compliance_task_manager_c4.drawio](./compliance_task_manager_c4.drawio) — navegue pelas **5 abas inferiores**.
2. **No navegador / app desktop:** abra em [app.diagrams.net](https://app.diagrams.net) ou Draw.io Desktop e exporte qualquer aba em PNG/SVG/PDF para slides da reunião.
