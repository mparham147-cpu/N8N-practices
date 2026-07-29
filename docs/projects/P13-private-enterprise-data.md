# P13 — Enterprise Private Data: Wikis, KPIs, Scenarios, Logs

## Purpose

Controlled onboarding of organization-private knowledge that was discovered in P02/P03 — wikis, scenario libraries, KPI dictionaries, selected log-derived knowledge — without destroying quality or security.

## Why this is a separate project

Private data is heterogeneous, ACL-sensitive, high-volume, and often dirty. Treating it as “just upload more PDFs” fails. This project phases subtypes.

## Sub-phases (divide ambiguous work)

| Sub | Focus | Notes |
|-----|-------|-------|
| **P13a** | Wiki / Confluence / SharePoint sync | ACL mirroring mandatory |
| **P13b** | KPI/KQI dictionary & threshold docs | Definitions before raw TSDB |
| **P13c** | Scenario & RCA libraries | Curated; best ROI |
| **P13d** | Log-derived knowledge | Templates via Drain3-like parsing; summaries not raw firehose |
| **P13e** | Design docs & topology packs | Link to P04 IDs |

## Controls

- Secrets scanning before index  
- PII minimization  
- Freshness SLAs (wiki staleness warnings)  
- Department partitioning  

## Deliverables

1. Connectors + sync runbooks per subtype  
2. Private corpus quality report  
3. Updated golden sets including private questions  
4. “Unknown data” residual register (continuous discovery)

## Acceptance criteria

- [ ] ACL parity tests vs source systems  
- [ ] Measurable quality on private questions without regressing public-doc quality  
- [ ] Explicit exclusion list still enforced (raw CDR, auth vectors, etc.)  
