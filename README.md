# ANSP — Autonomous Network Service Provider (Telecom)

Comprehensive solution blueprint for a **gradually expanding, RAG-based autonomous Q&A and operations assistant** for a large mobile operator.

The system starts with **public standards & vendor documents for the Core Network department**, then expands department by department (NOC, SOC, RAN, Transport, Planning, Security, …) toward a TM Forum–aligned **Autonomous Network** capability.

## What this repository contains

| Path | Content |
|------|---------|
| [docs/00-executive-overview.md](docs/00-executive-overview.md) | Vision, scope, phased maturity, AN levels |
| [docs/01-architecture.md](docs/01-architecture.md) | End-to-end RAG / Knowledge / Agent architecture |
| [docs/02-data-landscape.md](docs/02-data-landscape.md) | Data types, sources, formats, owners, network elements |
| [docs/03-projects-roadmap.md](docs/03-projects-roadmap.md) | **15 projects** from discovery to full ANSP |
| [docs/projects/](docs/projects/) | Detailed charter for each project (P01–P15) |
| [docs/04-security-performance-hardware.md](docs/04-security-performance-hardware.md) | Security threats, performance SLOs, hardware sizing |
| [docs/05-assessment-criteria.md](docs/05-assessment-criteria.md) | TM Forum IG1252 / KEI / RAG quality gates |
| [docs/06-glossary.md](docs/06-glossary.md) | Telecom & ANSP acronyms and terms |
| [docs/07-department-rollout.md](docs/07-department-rollout.md) | Core-first rollout map across operator departments |
| [diagrams/](diagrams/) | Architecture and roadmap Mermaid sources |

## Guiding principles

1. **Core first, public docs first** — ETSI, IEEE, 3GPP, ITU, GSMA, TM Forum + vendor manuals (Huawei, Ericsson, Nokia, Cisco, …) uploaded by authorized users.
2. **Discover before ingest** — many internal assets (wikis, runbooks, logs, KPIs) are unknown; dedicated discovery projects exist before technical ingestion.
3. **TM Forum AN progression** — grow autonomy from Level 1–2 (assisted Q&A) toward Level 3–4 (domain closed loops) using IG1218 / IG1251 / IG1252 / IG1230 / ODA / AIOps.
4. **Security & privacy by design** — RBAC, data classification, air-gapped options, attack-knowledge grounding, auditability.
5. **Assess continuously** — RAG faithfulness + operational KEIs/KPIs before expanding to the next department.

## Quick start (reading order)

1. Executive overview → Architecture → Data landscape  
2. Projects roadmap (P01–P15) → open individual project charters  
3. Security / performance / hardware → Assessment criteria → Glossary  

## Note on source documents

Referenced TM Forum packs, attack catalogues, and prior AI-assistant “projects” proposals were **not present in this repository** at blueprint creation time. This blueprint incorporates your stated requirements plus publicly documented TM Forum AN, ETSI ENI, 3GPP, GSMA MoTIF/ENISA signaling-security, and telecom RAG research patterns. When those files are uploaded, map them into **P01 / P07 / assessment baselines** and revise inventories accordingly.
