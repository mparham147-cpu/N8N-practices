# 07 — Department Rollout Map

## 1. Principle

**Depth before breadth:** perfect Core-assisted operations before cloning the pattern.

```mermaid
flowchart LR
  C[Core L1 Q&A] --> N[NOC Assist]
  C --> S[SOC Assist]
  N --> X[RAN / Transport / IMS]
  S --> X
  X --> CL[Supervised Closed Loops]
```

## 2. Phase-by-department capability matrix

| Capability | Core Wave1 | NOC | SOC | RAN/Tr/IMS | Later |
|------------|------------|-----|-----|------------|-------|
| Standards Q&A | ● | ● | ● | ● | ● |
| Vendor docs Q&A | ● | ● | ○ | ● | ● |
| Expert notes | ◐ | ● | ◐ | ◐ | ● |
| Alarm triage assist | ○ | ● | ◐ | ● | ● |
| Security threat Q&A | ◐ limited | ○ | ● | ○ | ● |
| Wiki/KPI private | ○ | ◐ | ◐ | ● | ● |
| Agentic RCA | ○ | ◐ | ◐ | ○ | ● |
| Supervised act | ○ | ○ | ○ | ○ | ● |

● full ◐ partial ○ not yet

## 3. Per-department onboarding steps (template)

1. Name sponsor + champion + stewards  
2. Run P02-style discovery (if not done)  
3. Define top 30 questions  
4. Map ACL groups  
5. Ingest Must-have corpus  
6. Shadow mode (answers not relied on)  
7. Measured pilot  
8. Production declaration  
9. Feed gaps to Corpus Council  

## 4. Core-first success stories to capture

Document 5–10 real Core tasks improved (faster design check, clearer alarm meaning, onboarding new engineers). These become the political capital for NOC/SOC expansion.

## 5. Organizational change notes

- Position ANSP as **copilot**, not autopilot, until AN Level evidence says otherwise  
- Reward stewards for corpus quality  
- Include ANSP in new-hire Core training  
- Never bypass change management for network actions  
