<div align="center">

![Victor Lanzaro, Product Engineer](https://capsule-render.vercel.app/api?type=waving&color=0:0B0F14,45:C2410C,100:F59E0B&height=210&section=header&text=Victor%20Lanzaro&fontSize=48&fontColor=FFF7ED&fontAlignY=36&desc=Product%20Engineer&descAlignY=57&descSize=20&animation=fadeIn)

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=3200&pause=900&color=FDBA74&center=true&vCenter=true&width=760&lines=Do+problema+ao+produto%2C+no+ar.;Agentes%2C+RAG+e+avalia%C3%A7%C3%A3o+com+humano+no+circuito.;Produtos+de+IA+que+um+time+realmente+usa.)](https://victorlanzaro.pages.dev/)

[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-victorlanzaro.pages.dev-C2410C?style=for-the-badge&logo=cloudflarepages&logoColor=white)](https://victorlanzaro.pages.dev/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Victor%20Lanzaro-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/victorhugolanzaro/)

<sub>Product Engineer · Brasília, Brasil (UTC−3) · remoto</sub>

</div>

## Sobre

Sou **Product Engineer**. Construo produtos com IA do problema até a produção, e meço se eles mudaram alguma coisa.

Começo onde o trabalho quebra: processos, pessoas e passagens de bastão. Mapeio o fluxo, construo o produto, coloco revisão e aprovação humana onde o erro custa caro e entrego algo que um time usa no dia a dia.

Hoje sou **AI Ops Engineer na Loft**. Antes passei por Central IT, Toric e Cidadania4u, sempre entre produto, operações e engenharia.

<div align="center">

| **10+** | **−25%** | **−23%** | **98%** | **−40%** |
| :---: | :---: | :---: | :---: | :---: |
| produtos sob o padrão de qualidade de entrega que criei | no tempo de ativação de 5.000+ clientes | de churn com discovery guiado por NPS e CSAT | de CSAT mantido enquanto o churn caía | de retrabalho no suporte |

`Problema` &nbsp;→&nbsp; `Mapa` &nbsp;→&nbsp; `Build` &nbsp;→&nbsp; `Review` &nbsp;→&nbsp; `Live`

**[→ Veja o portfólio completo, com a demo do time de agentes](https://victorlanzaro.pages.dev/)**

</div>

## O que eu faço

| Frente | O que entrego | Onde já fiz |
| --- | --- | --- |
| **Produtos internos com IA** | Ferramentas que colegas usam de verdade, do mapeamento ao deploy. | Na Loft, uma ferramenta para colegas publicarem no Google Cloud os apps que criam com IA. |
| **Agentes com humano no circuito** | Workflows agênticos com checkpoints de revisão e aprovação, documentados e monitorados. | Loft, com negócio, produto, dados e engenharia; Mirante Sabiá, meu projeto aberto. |
| **Mapeamento de processos para produto** | Visão de ponta a ponta do AS-IS e do TO-BE, que vira PRD e backlog. | Na Loft, uma plataforma que mapeia um departamento inteiro e gera o PRD. |
| **Qualidade de entrega** | Definition of Ready e Done, BDD, critérios de aceite, quality gates e SLAs. | Na Central IT, o Delivery Quality Model, padrão de governança em 10+ produtos. |
| **RAG e avaliação** | Respostas com citação, abstenção sem evidência e métricas como Recall@3 e MRR@3. | Edital Claro. |
| **Operações e dados** | Redesenho de fluxos, KPIs, SLAs e dashboards executivos. | Na Cidadania4u, −35% no tempo de execução e −40% no tempo de resposta no Zendesk. Na Toric, BPMN, SIPOC e dashboards em Power BI. |

## Projeto principal

### [Mirante Sabiá](https://github.com/victorlanzaro-product/mirante-sabia)

**App desktop local para coordenar um squad de agentes de IA, com você no controle.** O Maestro planeja, o Dev implementa, o Reviewer revisa e **o humano decide o que entra**.

- **Event Log como fonte de verdade:** cada evento fica persistido em SQLite e pode ser reproduzido. A ADE e o escritório em pixel-art só exibem esse log.
- **Gate humano:** os pedidos de aprovação ficam numa fila, e o app nunca aprova nem executa uma ação no lugar do operador.
- **Multi-provider:** Codex CLI e Claude Code, com escolha de provider e modelo por agente, sem troca silenciosa quando algo falha.
- **Governança:** segredos ficam fora do log, as evidências passam por redação e a auditoria é exportável.

`Electron` · `TypeScript` · `React` · `SQLite` · `Codex CLI` · `Claude Code` · `Vitest`

## Outros projetos

| Projeto | O que faz | Stack |
| --- | --- | --- |
| **[Edital Claro](https://github.com/victorlanzaro-product/edital-claro)** | CLI que responde perguntas sobre editais com trechos exatos e citações, e se abstém quando falta evidência. | `Python` `RAG` `BM25` `Evals` |
| **[Operational AI Diagnostic](https://github.com/victorlanzaro-product/operational-ai-diagnostic)** | Transforma transcrições de entrevistas em diagnóstico operacional, separando fato, inferência e recomendação. | `Claude Code` `Skills` `AI Ops` |
| **[BPMN Camunda](https://github.com/victorlanzaro-product/bpmn-camunda)** | Skill do Claude Code que gera BPMN 2.0 a partir de foto ou entrevista e valida contra o schema da OMG. | `Python` `BPMN 2.0` `XSD` |
| **[GitHub Searcher Agent](https://github.com/victorlanzaro-product/github-searcher-agent)** | Busca repositórios, filtra baixo sinal, ranqueia com score de cinco sinais e gera shortlist com LLM. | `Python` `GitHub API` `Claude API` |
| **[Motion Lab](https://github.com/victorlanzaro-product/motion-lab)** | Reconhecimento de gestos local (webcam, pose, features, gestos) sem armazenar vídeo. | `OpenCV` `MediaPipe` `FastAPI` |

## Como eu trabalho

```yaml
princípios:
  problema_antes_da_tecnologia: "começar por contexto, decisão e critério de aceite"
  evidência_antes_da_promessa: "medir, citar a fonte e se abster quando não houver evidência"
  humano_no_circuito: "aprovação humana onde o erro custa caro"
  entregar_em_produção: "um produto só conta quando alguém usa"
```

## Stack

| Área | Ferramentas |
| --- | --- |
| **IA e agentes** | Claude Code, Codex CLI, MCP, agentes, workflows agênticos, prompt design |
| **Retrieval e avaliação** | RAG, BM25, embeddings locais, Recall@3, MRR@3, testes de citação e abstenção |
| **Aplicações** | Python, FastAPI, React, TypeScript, Electron, Streamlit |
| **Cloud e qualidade** | GCP, Terraform, GitHub Actions, pytest, Vitest, Ruff, BDD |
| **Dados** | SQL, Power BI, Tableau, visualização de dados |
| **Produto e processos** | PRDs, Definition of Ready/Done, Dual-Track Agile, BPMN 2.0, SIPOC |

<div align="center">

![Tecnologias](https://skillicons.dev/icons?i=python,fastapi,react,ts,electron,gcp,terraform,docker,githubactions&theme=dark)

</div>

## Vamos conversar

Estou aberto a conversas sobre product engineering e produtos de IA, em formato remoto.

<div align="center">

[![Portfólio](https://img.shields.io/badge/Visite%20o%20portf%C3%B3lio-C2410C?style=for-the-badge&logo=cloudflarepages&logoColor=white)](https://victorlanzaro.pages.dev/)
[![LinkedIn](https://img.shields.io/badge/Conecte--se%20no%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/victorhugolanzaro/)

<br /><br />

<i>Do problema ao produto, no ar.</i>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:0B0F14,45:C2410C,100:F59E0B&height=110&section=footer)

</div>
