# Pranit Deshpande

AI and software engineer in Dallas, Texas. I build AI systems that hold up in production: agents with evals,
guardrails and a person in the loop, and the backends, data pipelines and integrations they run on.

At work I'm the sole US engineer at Bachoco, a 4,500-employee food producer, where I run an LLM HR assistant for
every employee alongside the company's integrations, finance data pipelines and payroll systems.

**Portfolio:** [portfolio-pranit-deshpande.vercel.app](https://portfolio-pranit-deshpande.vercel.app)

## Featured

**[Price Compliance Agents](https://github.com/pranitdeshpande98/EDI-Complaince-Validator)**: a multi-agent system
that checks customer orders against our own prices, explains each difference with evidence, and leaves every
decision to a person.

| Result | |
| --- | --- |
| Root cause right on held-out cases | 97.8% at $0.015 a case |
| Numbers in explanations that match tool output | 100% |
| Attacks blocked (injection, forged tokens, cross-customer probes, hostile files) | 134 of 134 |
| Automated and browser tests in CI | 332 |

Python, LangGraph, FastAPI, PostgreSQL with row-level security, pgvector, Keycloak, Next.js, Playwright. Built on
synthetic data.

## Projects

| Project | What it is |
| --- | --- |
| [Roost](https://github.com/pranitdeshpande98/roost-hr-assistant) | Multilingual HR assistant for plant-floor kiosks. 102 eval cases in CI, 98% retrieval hit@5, every held-out prompt injection blocked. Deployed on AWS EC2. |
| [Fuse](https://github.com/pranitdeshpande98/fuse) | Personal AI agent on Telegram that reads Gmail and Calendar and drafts replies. Nothing is sent or changed until I approve it, and no action can run twice. Deployed on AWS EC2. |
| [Drug Interaction Checker](https://github.com/pranitdeshpande98/drug-interaction-checker) | Six agents across two custom MCP servers, with an LLM judge and human review that reject any claim without a source. |
| [Cancer NGS Pipeline](https://github.com/pranitdeshpande98/Cancer_NGS_Pipeline) | End-to-end genomics pipeline (alignment, GATK variant calling, ClinVar annotation) in Docker, with a Flask API, React dashboard and CI. |
| [Neuro Pipeline](https://github.com/pranitdeshpande98/Neuro-Pipeline) | EEG processing platform designed around Kubernetes Jobs and a status reconciler. In progress. |
| [Concurrent Bank Account Manager](https://github.com/pranitdeshpande98/Centralized-Multi-User-Concurrent-Bank-Account-Manager) | Multithreaded C++ TCP server: 1,800+ transactions a second at 100 clients, p95 near 1 ms. |

## How I work

- **Evals before prompts.** Test cases first, and every change is judged against them in CI.
- **The model explains, code decides.** Arithmetic, approvals and business rules run in plain code.
- **Attack it before anyone else does.** Prompt injection, forged sign-ins and other customers' data, tested in CI.
- **A person approves anything that matters.** Agents recommend; sending, paying and approving wait for a person.

## What I work with

- **Languages:** Python, TypeScript, SQL, C++, Java
- **AI and agents:** LangGraph, LangChain, MCP servers, RAG with pgvector, evals, guardrails, OpenAI and Claude APIs
- **Backend and data:** FastAPI, Django, PostgreSQL, SQL Server, dbt, Databricks, Airflow, SSIS
- **Web, cloud and delivery:** React, Next.js, Docker, AWS (EC2, ECS Fargate), GitHub Actions, OpenTelemetry, Keycloak

## Contact

- Email: pranitvijaydeshpande@gmail.com
- [LinkedIn](https://www.linkedin.com/in/pranitdeshpande-jan98) · [LeetCode](https://leetcode.com/pranit123)
