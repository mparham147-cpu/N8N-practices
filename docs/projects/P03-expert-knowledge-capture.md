# P03 — Expert Oral Knowledge Capture

## Purpose

Capture tacit expertise about network design, monitoring, troubleshooting, and operational judgment that never appears in standards or vendor PDFs.

## Objectives

1. Interview Core (then other) experts using structured protocols.  
2. Convert transcripts into **reviewed knowledge articles** with citations to related standards/NEs where possible.  
3. Tag confidence and owner; schedule refresh.

## Scope

**In:** interviews, facilitation, editorial review, indexing-ready notes.  
**Out:** automatic use of raw meeting recordings without review.

## Interview topic packs (Core examples)

- Registration / mobility failure patterns (AMF)  
- PDU session failures (SMF/UPF)  
- Subscriber data issues (UDM/UDR/HSS)  
- Diameter routing / DRA problems  
- Interworking 4G–5G  
- Vendor-specific alarm noise vs real incidents  
- Change risks and known brittle procedures  
- Monitoring blind spots  

## Method

1. 60–90 min interviews (2 experts when possible).  
2. Record with consent; restrict storage.  
3. Editor produces structured note: Symptoms → Checks → Likely causes → Escalation → References.  
4. Peer review by second expert.  
5. Publish as `source_type=expert_note` with sensitivity Internal+.

## Deliverables

1. Interview plan & consent templates  
2. N reviewed Core knowledge packs (target: 20–40 high-value)  
3. Acronym / “how we say it here” glossary additions  
4. Backlog of topics for NOC/SOC waves  

## Acceptance criteria

- [ ] Peer-reviewed packs covering top Core incident categories  
- [ ] Each pack linked to NE types and (if any) standard/vendor refs  
- [ ] No secrets/PII in published packs  

## Risks

| Risk | Mitigation |
|------|------------|
| Contradictory expert opinions | Record both; mark “disputed”; escalate to domain owner |
| Outdated tribal knowledge | 6-month review SLA |
