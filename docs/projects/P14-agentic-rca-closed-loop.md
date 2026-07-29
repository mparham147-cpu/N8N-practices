# P14 — Agentic RCA & Supervised Closed-Loop Preparation

## Purpose

Move from pure RAG Q&A toward **multi-step agents** that investigate incidents (RCA) and prepare supervised actions — aligning with TM Forum AN Level 2–3 aspirations inside selected domains.

## Preconditions

Strong RAG faithfulness; CMDB (P04); NOC data paths (P11); policy engine (P09); change-management agreement.

## Agent pattern

```text
Planner → Retrieve standards/vendor/MOP → Query read-only tools
(alarms, inventory, KPI summaries) → Hypotheses → Verifier →
Human approval → (optional) Create change ticket / suggest config
```

## Allowed tools (initial)

| Tool | Mode |
|------|------|
| Corpus retrieval | Read |
| CMDB lookup | Read |
| Alarm query | Read |
| KPI summary query | Read |
| Ticket draft | Write to ITSM only |
| NE config push | **Blocked** until explicit Phase B |

## Phase B (optional later)

Supervised actuators via EMS/orchestrator with dual control, dry-run, and rollback plans — only for narrowly scoped playbooks.

## Deliverables

1. Agent runtime + tool SDK  
2. 3–5 RCA playbooks (e.g., PDU session setup failure)  
3. Human approval UX  
4. Safety evaluation (tool misuse tests)  

## Acceptance criteria

- [ ] RCA explanations cite evidence chain  
- [ ] Zero unauthorized tool calls in chaos tests  
- [ ] Change Advisory Board approves any Phase B scope  

## TM Forum link

Demonstrates Intelligence closed-loop building blocks toward domain autonomy (IG1251 / IG1230), measured via IG1252 tasks.
