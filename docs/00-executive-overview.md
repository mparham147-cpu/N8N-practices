# 00 — Executive Overview: ANSP for a Mobile Operator

## 1. Problem statement

A large mobile operator’s knowledge is fragmented across:

- Public standards (3GPP, ETSI, IEEE, ITU, GSMA, TM Forum)
- Vendor documentation (Huawei, Ericsson, Nokia, Cisco, ZTE, …)
- Internal designs, MOPs, runbooks, wiki pages, tickets, alarms, KPI stores, SOC logs
- Tacit expertise held only by senior engineers

Departments (Core, NOC, SOC, RAN, Transport, IP, Planning, Optimization, Security, BSS/OSS, …) need a **shared, trustworthy, gradually autonomous** assistant that answers questions, explains procedures, supports RCA, and later drives closed-loop actions — without leaking private data or hallucinating critical guidance.

**ANSP (Autonomous Network Service Provider)** here means: an operator-internal platform that progressively becomes the intelligent service layer for network & security operations, aligned with TM Forum Autonomous Networks (AN).

## 2. Target outcomes

| Horizon | Outcome |
|---------|---------|
| Early (Core pilot) | Cited Q&A over public standards + vendor docs for Core engineers |
| Mid | Multi-department RAG with private docs, logs summaries, expert knowledge; strong RBAC |
| Late | Intent-aware agents, RCA, recommended MOPs, supervised closed loops toward AN Level 3–4 |

## 3. Alignment with TM Forum Autonomous Networks

| Asset | Role for ANSP |
|-------|----------------|
| **IG1218** | Business requirements, user stories, capability framework |
| **IG1251** | Reference architecture: Autonomous Domains, Knowledge & Intelligence (K) reference point |
| **IG1230** | Technical architecture / key technologies for AN |
| **IG1252** | AN Level evaluation methodology (L0–L5) |
| **IG1256** | Key Effectiveness Indicators (KEIs) — business effect of autonomy |
| **GB1059 / ANLET** | Practical evaluation tooling |
| **ODA + AIOps** | Componentization, AI lifecycle governance |
| **IG1251A** | Domain realizations (apply per Core / RAN / Transport …) |

### AN Levels (simplified) — where ANSP sits

| Level | Meaning | ANSP contribution |
|-------|---------|-------------------|
| **L0** | Manual | Baseline today |
| **L1** | Assisted | System suggests; humans decide (Core RAG Q&A) |
| **L2** | Partial automation | Scripted / rule assists + RAG-guided MOPs |
| **L3** | Conditional autonomy in a **domain** | Core (later NOC) closed loops with human oversight |
| **L4** | High autonomy cross-domain | Multi-domain agents + intent |
| **L5** | Full autonomy | Long-term vision; not early scope |

**Strategy:** deliver L1 strongly in Core → prove quality → extend data & departments → introduce supervised L2/L3 loops only where KEIs justify it.

## 4. Delivery strategy (three waves)

```mermaid
flowchart LR
  W1[Wave 1: Discover & Core Pilot] --> W2[Wave 2: Private Data & Multi-Dept]
  W2 --> W3[Wave 3: Agents & Closed Loops]
```

1. **Wave 1 — Discover & Core Pilot (Projects P01–P08)**  
   Inventory standards/vendors/departments; discover internal data types; capture expert knowledge; identify NEs; stand up secure Core RAG; security grounding; assessment baselines.

2. **Wave 2 — Private Data & Multi-Department (P09–P13)**  
   Classification/RBAC; performance & hardware hardening; NOC then SOC expansion; ingest wikis/KPIs/logs/scenarios.

3. **Wave 3 — Autonomy Expansion (P14–P15)**  
   Agentic RCA / intent / supervised actions; continuous AN level progression & governance.

Ambiguous or long-running discovery work is **split into dedicated projects** (P01–P04) so engineering does not start “ingestion” before the operator knows what exists.

## 5. Non-negotiables

- Manual upload path for standards/vendor docs by **designated document stewards**
- Every answer must carry **citations** (doc id, section, version)
- Private data never leaves approved trust zones; optional **air-gapped** deployment
- No closed-loop write actions without explicit policy, change control, and human approval in early levels
- Assessment gates must pass before departmental expansion

## 6. Success definition (early phase)

Core department users can ask operational/design questions such as:

- “What does 3GPP say about AMF–SMF session setup failures?”
- “Huawei UDM alarm XYZ — meaning and recommended checks?”
- “Difference between N7 and N11 in our Core design context?”

…and receive **faithful, cited** answers with measurable retrieval quality, acceptable latency, and full audit logs — before any private log ingestion.
