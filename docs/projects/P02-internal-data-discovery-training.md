# P02 — Internal Documents & Logs Discovery + Personnel Training

## Purpose

Discover **what internal data exists** (often unknown): document stores, log types, DBs, wikis, SharePoint sites, runbooks — and train personnel on what ANSP needs and how to provide it.

## Objectives

1. Produce an internal data register by department and system.  
2. Classify formats (PDF, XML, DB, wiki, …) and sensitivity.  
3. Run training workshops so staff understand scope, do’s/don’ts, and contribution process.  
4. Identify “shadow” repositories (unofficial drives, personal collections).  

## Scope

**In:** discovery workshops, system interviews, sample collection (metadata-first), training.  
**Out:** bulk ingestion of private data (P13); production RBAC implementation details (P09 uses outputs).

## Work breakdown

| Step | Activity |
|------|----------|
| 1 | Design workshop agenda + data taxonomy (see data landscape) |
| 2 | Per-department discovery sessions (2–4h) |
| 3 | System owner interviews (OSS FM/PM, SIEM, Confluence, …) |
| 4 | Format & volume estimation (order of magnitude) |
| 5 | Sensitivity labeling draft (Public/Internal/Confidential/Restricted) |
| 6 | Training: “What ANSP is / what to upload / what never to paste” |
| 7 | Nominate departmental data champions |

## Training curriculum (minimum)

1. ANSP vision and Core-first strategy  
2. Difference between public standards upload vs private data  
3. Metadata quality (version, NE tags)  
4. Secrets hygiene (no passwords, keys, IMSI dumps in uploads)  
5. How to request new corpus inclusions  
6. Feedback loop when answers are wrong  

## Deliverables

1. `internal_data_register.xlsx`  
2. Workshop attendance & materials  
3. Risk register for sensitive sources (CDR, subscriber dumps)  
4. Champion network list  
5. Prioritized Wave-2 ingestion candidates  

## Acceptance criteria

- [ ] Each priority department has a completed register entry  
- [ ] At least one training session delivered to Core + platform stakeholders  
- [ ] Explicit list of **forbidden** raw data types for early RAG  
- [ ] Wiki / DMS locations identified or marked “unknown — escalate”  

## Risks

| Risk | Mitigation |
|------|------------|
| Staff fear job loss / refuse sharing | Sponsor messaging: assistive tool, not replacement |
| Incomplete discovery | Revisit after P04 NE map reveals missing systems |
| Over-collection of PII | Security co-facilitate workshops |
