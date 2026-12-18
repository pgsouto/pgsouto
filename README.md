# Pedro Guilherme Aragão dos Santos

**Analista de Dados Júnior | Engenharia de Dados | Python • SQL • Cloud • Power BI**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-pedrogasantos-0F3D4C?style=flat-square&labelColor=1F2937)](https://linkedin.com/in/pedrogasantos)
[![E-mail](https://img.shields.io/badge/E--mail-contato-0F3D4C?style=flat-square&labelColor=1F2937)](mailto:pedroguilherme.pessoal@gmail.com)
![Localização](https://img.shields.io/badge/Fortaleza-CE-0F3D4C?style=flat-square&labelColor=1F2937)

## Sobre mim

Analista de Dados Júnior na Spetacollare e concluinte de Ciência da Computação na UNIFOR. Construo pipelines que levam dados da origem até a decisão: ingestão, tratamento, modelagem e conciliação com números oficiais. Meu principal projeto, o **Glow Analytics**, está em produção. Antes de atuar com dados, trabalhei com desenvolvimento de software, e levo essa base de versionamento e implantação em produção para os pipelines.

## Projeto em destaque: Glow Analytics

**Plataforma SaaS de Dados & Inteligência Operacional, em produção**

| 99,99% | +1.100 | Multi-tenant |
|:---:|:---:|:---:|
| de aderência aos relatórios oficiais | testes automatizados (Pytest) | com criptografia |

```text
AvecLake (AWS Athena)  →  ETL (PyAthena + Celery/Redis)  →  PostgreSQL (item_facts)  →  Análises gerenciais
```

- **Ingestão:** pipelines ETL com carga completa e incremental, upsert idempotente, advisory locks e workers assíncronos agendados com Celery Beat.
- **Qualidade e auditoria:** tratamento de itens excluídos e relançados, re-fechamentos e fusos horários (UTC), além da conciliação de pagamentos.
- **Modelagem analítica:** camada fato unificada (`item_facts`) e queries otimizadas no PostgreSQL.
- **Análises entregues:** DRE gerencial, fluxo de caixa vs. competência, segmentação RFM e margem/perdas.

**Stack:** Python · FastAPI · PostgreSQL · AWS Athena · Celery · Redis · Docker

## Experiência

**Analista de Dados Júnior · Spetacollare** | Dez/2025 – Atual
- Análises estatísticas, fechamentos financeiros mensais e relatórios gerenciais (~70 profissionais).
- Conciliação financeira e regras de comissão progressiva em SQL e Python (Pandas).
- Painéis executivos e operacionais em Power BI.

**Estagiário de Desenvolvimento · TeclaT** | 2023 e 2024–2025
- Sistemas internos e automações com IA em Python (Django), React, React Native, PostgreSQL e Docker.
- Versionamento com Git e esteiras de implantação em produção.

**Estagiário de Desenvolvimento & IA · ConjoSa** | 2024
- Aplicação de Visão Computacional em Python e aplicações web com React e APIs.

## Stack técnica

| Área | Tecnologias |
|:---|:---|
| **Linguagens** | ![Python](https://img.shields.io/badge/Python-0F3D4C?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-0F3D4C?style=flat-square) |
| **Bibliotecas Python** | ![Pandas](https://img.shields.io/badge/Pandas-1F2937?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-1F2937?style=flat-square&logo=numpy&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-1F2937?style=flat-square) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-1F2937?style=flat-square&logo=sqlalchemy&logoColor=white) ![PyAthena](https://img.shields.io/badge/PyAthena-1F2937?style=flat-square) |
| **Bancos & consulta** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0F3D4C?style=flat-square&logo=postgresql&logoColor=white) ![AWS Athena](https://img.shields.io/badge/AWS_Athena-0F3D4C?style=flat-square) ![DuckDB](https://img.shields.io/badge/DuckDB-0F3D4C?style=flat-square&logo=duckdb&logoColor=white) |
| **Engenharia de dados** | ![ETL/ELT](https://img.shields.io/badge/ETL%2FELT-1F2937?style=flat-square) ![Modelagem](https://img.shields.io/badge/Modelagem_Relacional_e_Dimensional-1F2937?style=flat-square) ![Celery](https://img.shields.io/badge/Celery-1F2937?style=flat-square&logo=celery&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-1F2937?style=flat-square&logo=redis&logoColor=white) |
| **Backend & infra** | ![FastAPI](https://img.shields.io/badge/FastAPI-0F3D4C?style=flat-square&logo=fastapi&logoColor=white) ![Django](https://img.shields.io/badge/Django-0F3D4C?style=flat-square&logo=django&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-0F3D4C?style=flat-square&logo=docker&logoColor=white) ![Git/GitHub](https://img.shields.io/badge/Git%2FGitHub-0F3D4C?style=flat-square&logo=git&logoColor=white) ![Linux (WSL)](https://img.shields.io/badge/Linux_(WSL)-0F3D4C?style=flat-square&logo=linux&logoColor=white) ![Pytest](https://img.shields.io/badge/Pytest-0F3D4C?style=flat-square&logo=pytest&logoColor=white) |
| **BI & web** | ![Power BI](https://img.shields.io/badge/Power_BI-374151?style=flat-square) ![React](https://img.shields.io/badge/React-374151?style=flat-square&logo=react&logoColor=white) ![React Native](https://img.shields.io/badge/React_Native-374151?style=flat-square&logo=react&logoColor=white) |

## Formação & Certificações

- **Bacharelado em Ciência da Computação**, Universidade de Fortaleza (UNIFOR) · último semestre, previsão 2027.1
- **Mathematics for Machine Learning** (Linear Algebra, Multivariate Calculus e PCA), Imperial College London / Coursera
- **SQL para Engenharia de Dados** (modelagem analítica, DuckDB e pipelines ETL)
- **Idiomas:** Português (nativo) e Inglês (avançado)
