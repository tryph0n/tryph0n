# Samy Saad

**Back-end Python/Django and DevOps developer**

## In short

For 5 years at Emencia (09/2020 – 06/2025), I designed web applications for research and R&D teams (Constellium, Iconeus, Institut Pasteur, CNRS), from data all the way to HPC cluster computing, and took them to production.

Today I build open-source projects on two subjects: the control of what AI agents do, and reproducible open-data pipelines.

## Current projects

| Project | What it is | Where to look first |
|---|---|---|
| [django-reststroke](https://github.com/tryph0n/django-reststroke) | Human-in-the-loop approval for the tool calls of AI agents, in Django: an MCP gateway holds the tool keys, a rule or a person accepts or refuses each call, an append-only audit log keeps every decision. Alpha, on [PyPI](https://pypi.org/project/django-reststroke/). | [Docs](https://django-reststroke.readthedocs.io/), [ADR-004](https://github.com/tryph0n/django-reststroke/blob/main/doc/adr/004-gate-interface.md) (the interface of the gateway and the options left out) |
| [hybrid-tracker](https://github.com/tryph0n/hybrid-tracker) | Daily data pipeline, two versioned public datasets and a dashboard on drone incidents, sabotage and other hybrid operations in Europe since 2022, as open sources record them. Python, DuckDB, Streamlit, GitHub Actions. | [Dashboard](https://hybrid-tracker.onrender.com), [high-level design](https://hybrid-tracker.readthedocs.io/en/latest/high-level-design.html), [decision records](https://github.com/tryph0n/hybrid-tracker/tree/main/docs/decisions) |
| [public-money-fr](https://github.com/tryph0n/public-money-fr) | Reproducible pipeline for open data on the French State budget: sources declared in YAML, files pinned by SHA-256, Parquet tables checked with pandera, datasets published to Hugging Face. In progress: one table built today. | [Docs](https://public-money-fr.readthedocs.io/en/latest/), [methods](https://public-money-fr.readthedocs.io/en/latest/methods.html) |

<!-- [AUTHOR TO CONFIRM] Uncomment this section only if it is true, and correct it first.
A reviewer will ask the question: the three repositories are a few weeks old and their history is dense.

## How I work on these projects

Since 2025 I design and refine an agent workflow: an orchestrator (Claude Opus) calls builder, verifier and corrector agents, and scripts run part of the checks. This workflow wrote the code, the tests and the documents of the three projects above. I set the goal and the requirements of each project, and the required checks of each repository (lint, strict typing, tests, docs build) gate every change.
-->

## What I do

- **Back-end**: Python, Django, Django REST Framework, FastAPI; data modeling, REST APIs, role-based access control, async tasks; PostgreSQL
- **Data**: ETL/ELT pipelines with Pandas, DuckDB and SQL, schema validation, data migrations between platforms
- **DevOps**: Docker, GitHub Actions and GitLab CI/CD, Kubernetes, Helm, migration of legacy Django projects from Ansible-managed servers to Kubernetes
- **Quality**: pytest, strict typing, code review, decision records, technical documentation
- **Team**: code audits, mentoring a client's lead developer, training teams on Kubernetes

## Earlier projects

| Project | What it shows |
|---|---|
| [mldrone](https://github.com/tryph0n/mldrone) | Drone classification from radio signals (PyTorch). Evaluation with a file-level split, to avoid any data leakage between segments. |
| [fitconnect-oltp-olap-k8s](https://github.com/tryph0n/fitconnect-oltp-olap-k8s) | PostgreSQL to ClickHouse pipeline on Kubernetes: a first snapshot with dlt, then change data capture from the replication slot. Learning project from a training course. |

## Contact

[LinkedIn](https://www.linkedin.com/in/samysaad)
