# 01 — Comprehensive ANSP Architecture

## 1. Architectural goals

Build a **telecom-grade RAG + Knowledge Graph + (later) Agent** platform that:

1. Grounds answers in operator-approved corpora (standards, vendor, then private)
2. Respects department and sensitivity boundaries (ABAC/RBAC)
3. Scales from Core Q&A to multi-domain Autonomous Network assistance
4. Exposes TM Forum–aligned **Knowledge & Intelligence** capabilities (IG1251 *K* reference point)
5. Is operable on-prem / private cloud with no mandatory public LLM egress

## 2. Reference architecture (logical)

```mermaid
flowchart TB
  subgraph Users["Consumers"]
    U1[Core Engineers]
    U2[NOC / SOC]
    U3[Planning / Security]
    U4[Doc Stewards]
  end

  subgraph Access["Access & Trust"]
    IAM[IAM / SSO / MFA]
    GW[API Gateway + WAF]
    POL[Policy Engine RBAC/ABAC]
    AUD[Audit & SIEM Sink]
  end

  subgraph Apps["Experience Layer"]
    UI[ANSP Chat / Workbench]
    UP[Upload Portal]
    ADM[Admin Console]
    BOT[Teams/Slack/NOC Bot later]
  end

  subgraph Orch["Orchestration"]
    QE[Query Understanding<br/>acronym expand, intent, dept router]
    RAG[Hybrid RAG Pipeline]
    AG[Agent Runtime later<br/>Planner / Tools / Verifier]
    EVAL[Online Eval & Feedback]
  end

  subgraph Know["Knowledge Plane"]
    DOC[Document Store + Versions]
    VEC[Vector Index]
    BM[Sparse/BM25 Index]
    KG[Telecom Knowledge Graph]
    META[Catalog / Lineage / ACL tags]
  end

  subgraph Ingest["Ingestion Plane"]
    PIPE[Parsers PDF/XML/HTML/DOCX/CSV]
    CHK[Chunk + Section Hierarchy]
    EMB[Embed + Index Jobs]
    CLS[Classifier Sensitivity]
  end

  subgraph Ops["Ops Data Plane later"]
    ALM[Alarm/Event Bus]
    KPI[KPI / PM Stores]
    LOG[Syslog / Trace / SOC]
    CMDB[NE Inventory / Topology]
  end

  subgraph Model["Model Serving"]
    LLM[LLM Inference on-prem]
    RER[Reranker]
    NLI[Faithfulness / NLI Gate]
    SLM[Small Models for routing/NER]
  end

  Users --> IAM --> GW --> Apps
  Apps --> POL --> Orch
  Orch --> Know
  Orch --> Model
  UP --> Ingest --> Know
  Ops -.->|Wave 2+| Orch
  Orch --> AUD
  EVAL --> AUD
```

## 3. Mapping to TM Forum AN / ODA

| ANSP layer | TM Forum concept |
|------------|------------------|
| Experience (UI/Bot) | Engagement / ODA experience components |
| Orchestration + Agents | Intelligence / closed-loop control (gradual) |
| Knowledge Plane | **Knowledge & Intelligence platform** (IG1251 *K*) |
| Ops Data Plane | Resource / Service Domain telemetry |
| Policy + Audit | Governance, AIOps lifecycle controls |
| Per-department scopes | **Autonomous Domains** (start: Core domain) |

Start with **one Autonomous Domain (Core)** and one intelligence capability (assisted Q&A). Expand domains horizontally; deepen autonomy vertically.

## 4. RAG pipeline (Core pilot — detailed)

```mermaid
sequenceDiagram
  participant U as User
  participant Q as Query Understanding
  participant R as Hybrid Retriever
  participant RR as Reranker
  participant L as LLM
  participant V as Verifier
  participant A as Audit

  U->>Q: Question + dept context
  Q->>Q: Expand acronyms (AMF, SMF, UDM…)
  Q->>Q: Classify intent (spec / vendor / procedure)
  Q->>R: Multi-query / HyDE optional
  R->>R: Dense + BM25 + ACL filter
  R->>RR: Top-k candidates
  RR->>L: Top-n chunks + citations required
  L->>V: Draft answer
  V->>V: NLI / groundedness check
  alt Fail gate
    V->>L: Regenerate with stricter context
  end
  V->>U: Answer + sources + confidence
  V->>A: Full trace
```

### Pipeline components

| Stage | Design choice | Why (telecom) |
|-------|---------------|---------------|
| Query understanding | Acronym dictionary + intent classifier | Dense jargon; same token differs by domain |
| Chunking | Section-aware (3GPP clause / vendor TOC) | Specs are hierarchical; naive chunking breaks meaning |
| Retrieval | Hybrid dense + sparse | Codes like `TS 23.501`, alarm IDs need exact match |
| Graph (mid phase) | Entities: NE, interface, alarm, procedure | Multi-hop “what connects to what” |
| Generation | Citation-forced prompts | Safety-critical ops |
| Verification | Faithfulness / NLI gate | Reduce hallucination before NOC use |
| Access filter | Pre-retrieval ACL on chunks | Private docs must never surface to wrong dept |

Industry patterns informing this design: hybrid telecom RAG (Telco-oRAG style routing), KG-RAG for 3GPP, on-prem explainable copilots with rerank + faithfulness gates.

## 5. Knowledge catalog model (metadata mandatory)

Every ingested object carries:

| Field | Example |
|-------|---------|
| `doc_id` | `3GPP-TS-23501-Rel18` |
| `source_type` | `standard` \| `vendor` \| `internal` \| `wiki` \| `log_derived` \| `expert_note` |
| `publisher` | `3GPP` / `Huawei` / `Internal-Core` |
| `version` / `effective_date` | Rel-18 / 2025-11 |
| `department_scope` | `CORE`, later `NOC`, `SOC`… |
| `sensitivity` | `Public` / `Internal` / `Confidential` / `Restricted` |
| `ne_types` | `AMF`, `SMF`, `UPF`, `UDM`… |
| `technology` | `5GC`, `EPC`, `IMS`, `Diameter`… |
| `language` | `en` / `fa` / … |
| `uploader` / `approver` | steward identities |
| `license_rights` | vendor NDA constraints |
| `retention_class` | legal hold / normal |

Without this catalog, multi-department expansion will fail security review.

## 6. Application surfaces

1. **Workbench UI** — chat, cite, feedback (thumbs + correction), saved playbooks  
2. **Upload Portal** — stewards only; virus scan; metadata form; approval workflow  
3. **Admin Console** — corpus health, eval dashboards, user roles, model versions  
4. **Integration APIs** — later: ticketing (ITSM), alarm browsers, CMDB lookup tools for agents  

## 7. Future agent architecture (Wave 3)

Only after RAG quality gates pass:

```text
Planner → Retriever → Spec Reasoner → Log/KPI Analyzer → Change Advisor → Human Approver → (optional) Actuator
```

Tools (examples): CMDB query, alarm fetch (read-only), MOP template fill, change ticket draft.  
**No direct NE configuration writes** until AN Level / change-management policy explicitly allows supervised actions.

## 8. Deployment topology (recommended)

| Environment | Purpose |
|-------------|---------|
| `dev` | Synthetic + public docs |
| `staging` | Production-like with anonymized samples |
| `prod-core` | Core users, public+approved vendor docs |
| `prod-restricted` (later) | Private logs/KPI with harder isolation |

Prefer **Kubernetes** (or operator private cloud), GPU nodes for inference, CPU for retrieval/index, object storage for originals, separate network segments for model serving vs. user ingress.

## 9. Integration with operator OSS/BSS (later)

| System | Integration mode | Wave |
|--------|------------------|------|
| Document DMS / SharePoint / Confluence | Connector + ACL sync | 2 |
| FM/PM (alarms, KPIs) | Read-only APIs / Kafka | 2–3 |
| CMDB / Inventory | NE graph feed | 1–2 |
| ITSM (ServiceNow/…) | Ticket draft / link answers | 2 |
| SIEM / SOC | Audit export; SOC corpus | 2 |
| Orchestrators (MANO, EMS) | Supervised actuators | 3 |

## 10. Architecture principles checklist

- [ ] Zero-trust between layers  
- [ ] Citations always on  
- [ ] ACL before retrieval, not only after generation  
- [ ] Versioned corpora; rollback of bad ingestions  
- [ ] Online + offline evaluation  
- [ ] Domain expansion without rewriting core pipeline (tenant/dept as first-class dimension)  
- [ ] Human-in-the-loop for any action beyond answering  
