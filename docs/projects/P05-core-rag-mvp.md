# P05 — Core Department RAG MVP (Secure Q&A)

## Purpose

Deliver the first production-usable **ANSP assistant for Core**, answering from steward-uploaded public standards and vendor documents only.

## Objectives

1. Deploy secure on-prem (or private cloud) RAG stack.  
2. Enable steward manual upload + Core user chat with citations.  
3. Integrate SSO and audit logging.  
4. Achieve baseline quality sufficient for daily Core engineering use.

## Functional scope (MVP)

| Feature | Included |
|---------|----------|
| Chat Q&A with citations | Yes |
| Manual upload portal | Yes (stewards) |
| Department = Core only | Yes |
| Private logs/KPI | No |
| Write actions to NEs | No |
| Multi-lingual UI | Optional |

## Technical MVP stack (reference — adjustable)

- API gateway + SSO (OIDC)  
- Orchestrator (e.g., LangGraph / custom)  
- Vector DB + BM25  
- Embedding + reranker models  
- On-prem LLM (sized in P10; start modest)  
- Object storage for originals  
- Observability (traces, prompt/response hashed logs)

## User stories

1. As a Core engineer, I ask a standards question and get a cited answer.  
2. As a steward, I upload a Huawei alarm guide with metadata and see it searchable after approval.  
3. As security, I export audit logs of who asked what.  
4. As a user, I flag a bad answer for evaluation.

## Deliverables

1. Deployed `prod-core` environment  
2. Ops runbook  
3. User guide for Core  
4. Seed corpus indexed from P01 Must-haves  

## Acceptance criteria

- [ ] SSO enforced; no anonymous access  
- [ ] Answers include document title, version, section when available  
- [ ] P08 smoke eval set passes minimum thresholds  
- [ ] Upload → approve → searchable path works end-to-end  
- [ ] No private internal docs in MVP index  

## Dependencies

P01 backlog; parallel with early P06; security review with P07.
