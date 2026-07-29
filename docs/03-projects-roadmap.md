# 03 — Projects Roadmap (15 Projects)

Ambiguous and time-consuming discovery work is split out. Engineering platforms start only after inventories exist for Core.

```mermaid
gantt
  title ANSP Program Waves
  dateFormat  YYYY-MM-DD
  axisFormat  %b
  section Wave1
  P01 Standards Vendor Dept Map     :a1, 2026-08-01, 45d
  P02 Internal Data Discovery Train :a2, after a1, 40d
  P03 Expert Knowledge Capture      :a3, after a1, 35d
  P04 NE Topology Inventory         :a4, after a1, 30d
  P05 Core RAG MVP Platform         :a5, after a1, 55d
  P06 Ingestion Catalog Pipeline    :a6, after a5, 40d
  P07 Security Threat Grounding     :a7, after a5, 35d
  P08 Assessment Baseline Gates     :a8, after a6, 30d
  section Wave2
  P09 IAM Classification Hardening  :b1, after a8, 35d
  P10 Perf Hardware Observability   :b2, after a8, 35d
  P11 NOC Expansion Alerts          :b3, after b1, 45d
  P12 SOC Expansion                 :b4, after b1, 45d
  P13 Private Corpuses Wikis KPI    :b5, after b3, 50d
  section Wave3
  P14 Agentic RCA Closed Loop Prep  :c1, after b5, 60d
  P15 Continuous AN Evolution Gov   :c2, after c1, 90d
```

Durations are **order-of-magnitude relative sequencing**, not calendar commitments. Adjust after P01 sizing.

## Project index

| ID | Name | Wave | Primary output |
|----|------|------|----------------|
| **P01** | Public standards & vendor corpus inventory + department mapping | 1 | Master catalog + Core upload backlog |
| **P02** | Internal documents/logs discovery + personnel training workshops | 1 | Internal data register + trained stewards |
| **P03** | Expert oral knowledge capture (design, monitoring, ops) | 1 | Reviewed expert knowledge packs |
| **P04** | Network elements & topology identification | 1 | NE catalog + interface map |
| **P05** | Core department RAG MVP (secure Q&A) | 1 | Working Core assistant on public/vendor docs |
| **P06** | Ingestion, chunking, versioning & catalog pipeline | 1 | Production-grade ingest for steward uploads |
| **P07** | Security & attack-knowledge grounding | 1 | Threat corpus + secure answer policies |
| **P08** | Assessment framework & Core quality gates | 1 | Eval harness + go/no-go criteria |
| **P09** | Identity, RBAC/ABAC, data classification | 2 | Multi-dept ready access control |
| **P10** | Performance, hardware sizing & observability | 2 | SLO-backed capacity plan |
| **P11** | NOC expansion — alerts & triage assistance | 2 | NOC use cases live |
| **P12** | SOC expansion — security operations assistance | 2 | SOC use cases live |
| **P13** | Enterprise private data — wikis, KPIs, scenarios, logs | 2 | Controlled private corpora |
| **P14** | Agentic RCA & supervised closed-loop preparation | 3 | Agents with human approval |
| **P15** | Continuous evolution, multi-dept AN progression & governance | 3 | Operating model + AN level roadmap |

Detailed charters: [docs/projects/](projects/).

## Dependency graph

```mermaid
flowchart TB
  P01 --> P02
  P01 --> P03
  P01 --> P04
  P01 --> P05
  P05 --> P06
  P05 --> P07
  P06 --> P08
  P07 --> P08
  P04 --> P08
  P08 --> P09
  P08 --> P10
  P09 --> P11
  P09 --> P12
  P10 --> P11
  P11 --> P13
  P12 --> P13
  P13 --> P14
  P14 --> P15
  P02 --> P13
  P03 --> P13
```

## Program RACI (summary)

| Role | Responsibility |
|------|----------------|
| Program Sponsor (CTO/Network VP) | Funding, AN level targets |
| Core Domain Owner | First production acceptance |
| Document Stewards | Uploads, metadata quality |
| Security / SOC | Threat model, ACL, audit |
| Platform Engineering | RAG/infra |
| QA / Assessment Lead | Gates per IG1252 + RAG metrics |
| Dept Champions (NOC, …) | Expansion acceptance |

## Exit criteria between waves

**Wave 1 → 2:** Core users adopt; faithfulness/citation SLOs met; security review passed; P01–P04 inventories complete enough for next depts.  
**Wave 2 → 3:** ≥2 departments live; private data ACL proven; no critical leakage incidents; KEIs trending positive.  
**Wave 3 ongoing:** Supervised agents only on approved use cases; AN level reassessment per IG1252 cadence.
