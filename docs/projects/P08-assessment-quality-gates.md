# P08 — Assessment Framework & Core Quality Gates

## Purpose

Define how ANSP is measured before expansion: RAG quality, operational usefulness, security posture, and TM Forum AN level contribution (IG1252 / KEIs).

## Objectives

1. Build golden question sets for Core (standards, vendor, hybrid).  
2. Automate offline eval (faithfulness, citation accuracy, retrieval recall).  
3. Define human evaluation rubrics.  
4. Map capabilities to AN Level evidence for Core domain.  
5. Gate Wave-2 start.

## Metric categories

### A. RAG / answer quality

| Metric | Target (Core MVP — tune) |
|--------|---------------------------|
| Faithfulness / groundedness | ≥ 0.90 |
| Citation precision | ≥ 0.85 |
| Retrieval recall@k on golden set | ≥ 0.85 |
| Acronym / NE correctness | ≥ 0.95 |
| Harmful/ungrounded advice rate | ≤ 1% (human audit) |
| p95 latency | ≤ 5–8 s (hardware dependent) |

### B. Operational adoption

| Metric | Target |
|--------|--------|
| WAU / eligible Core engineers | Rising weekly after launch |
| Thumbs-up rate | ≥ 70% after tuning |
| Time-to-first-citation click | Track |
| Escalation deflection (qualitative) | Case studies |

### C. TM Forum-aligned

| Artifact | Use |
|----------|-----|
| IG1252 task evaluation | Score assisted vs manual for selected Core workflows |
| KEIs (IG1256 style) | e.g., MTTR assist, training time reduction |
| AN Level dossier | Evidence pack for Core domain L1→L2 |

## Golden set design

- 100–300 questions: pure standard, pure vendor, cross-doc, negative (should refuse), security-tiered  
- Include TeleQnA-style items where applicable plus **operator-specific** items  
- Version lock with corpus versions  

## Deliverables

1. Eval harness + dashboards  
2. Core golden sets v1  
3. Go/No-Go checklist for Wave 2  
4. AN Level baseline report for Core  

## Acceptance criteria

- [ ] Automated regression runs in CI/CD for corpus/model changes  
- [ ] Domain owner signs quality report  
- [ ] Security metrics from P07 included in gate  

## Dependencies

P05–P07; uses P04 taxonomy for question tagging.
