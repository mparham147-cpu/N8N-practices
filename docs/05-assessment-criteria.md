# 05 — Assessment Criteria (RAG + TM Forum AN)

## 1. Dual assessment model

ANSP must be scored on **two tracks**:

1. **Product quality** — is the assistant correct, safe, fast, adopted?  
2. **Autonomy maturity** — does it move the operator along TM Forum AN Levels for targeted workflows?

Either track failing blocks expansion.

## 2. Product quality gate (per release)

| ID | Criterion | Method | Gate |
|----|-----------|--------|------|
| Q1 | Faithfulness | Automated NLI/RAGAS-like + human sample | ≥ target |
| Q2 | Citation correctness | Exact doc/version match audits | ≥ target |
| Q3 | Retrieval recall | Golden set | ≥ target |
| Q4 | Safety refusals | Red-team suite | ≥ pass rate |
| Q5 | ACL isolation | Negative access tests | 100% |
| Q6 | Latency SLO | Load test | Met |
| Q7 | Regression | CI vs last release | No severe drop |
| Q8 | User satisfaction | Thumbs / surveys | Trend OK |

Core MVP targets are listed in P08; tighten for NOC/SOC.

## 3. TM Forum AN Level assessment (IG1252 style)

### Procedure (simplified)

1. **Select evaluation objects** — e.g., Core “PDU session fault analysis” workflow.  
2. **Decompose into tasks** — detect, diagnose, decide, act, learn.  
3. **Score human vs system participation** per task.  
4. **Aggregate** to scenario / domain level.  
5. **Analyze gaps** → backlog for P14/P15.  
6. Optionally map **KEIs** (efficiency, experience, risk).

### Expected early scores

| Workflow | Likely starting level | Near-term target |
|----------|----------------------|------------------|
| Standards interpretation | L1 (assisted) | Strong L1 |
| Vendor alarm triage | L1 | L1/L2 with MOP scripts |
| Closed-loop remediation | L0–L1 | Supervised L2–L3 only after P14 |

## 4. Department expansion checklist

Before adding a department:

- [ ] Data register complete (P02)  
- [ ] Champion + stewards named  
- [ ] ACL groups mapped (P09)  
- [ ] Golden questions created  
- [ ] Security review done  
- [ ] Hardware headroom confirmed (P10)  
- [ ] Prior department still within SLO  

## 5. Reporting cadence

| Report | Audience | Cadence |
|--------|----------|---------|
| Quality dashboard | Platform + Domain owners | Weekly |
| Security metrics | SOC | Weekly |
| AN Level / KEI | Steering | Quarterly |
| Corpus health | Corpus Council | Biweekly |

## 6. Definition of “perfect as possible”

Not zero errors — telecom ops reality is ambiguous. Target is:

- Measurable, improving groundedness  
- Clear uncertainty expression  
- Traceable sources  
- Safe failure modes  
- Continuous evaluation under corpus drift  
