# Architecture diagram sources

## End-to-end context

```mermaid
flowchart TB
  subgraph Wave1["Wave 1 — Core + Public Docs"]
    ST[Standards 3GPP ETSI IEEE TM Forum]
    VD[Vendor Docs Huawei Ericsson Nokia...]
    UP[Steward Upload Portal]
    RAG[Hybrid RAG + Citations]
    CORE[Core Engineers]
    ST --> UP
    VD --> UP
    UP --> RAG --> CORE
  end

  subgraph Wave2["Wave 2 — Private + Multi-Dept"]
    WIKI[Wikis / DMS]
    LOG[Logs / Alarms / KPI defs]
    NOC[NOC]
    SOC[SOC]
    ACL[RBAC ABAC]
    WIKI --> ACL
    LOG --> ACL
    ACL --> RAG
    RAG --> NOC
    RAG --> SOC
  end

  subgraph Wave3["Wave 3 — Autonomy"]
    AG[Agents RCA Intent]
    HITL[Human Approval]
    OSS[OSS Read Tools / ITSM]
    AG --> HITL
    HITL --> OSS
    RAG --> AG
  end
```

## Knowledge object lifecycle

```mermaid
stateDiagram-v2
  [*] --> Discovered: P01/P02
  Discovered --> Classified: sensitivity + owner
  Classified --> Uploaded: steward
  Uploaded --> Approved: approver
  Approved --> Indexed: P06
  Indexed --> Served: retrieval
  Served --> Reviewed: eval feedback
  Reviewed --> Indexed: improve chunking
  Reviewed --> Retired: stale/wrong
  Retired --> [*]
```
