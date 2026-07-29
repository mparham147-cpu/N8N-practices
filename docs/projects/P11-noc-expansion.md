# P11 — NOC Expansion: Alerts & Triage Assistance

## Purpose

Extend ANSP from Core engineering Q&A into **NOC triage**: alarm meaning, likely causes, MOP suggestions, escalation guidance — still human-decided.

## Preconditions

- Wave-1 gates passed (P08)  
- P09 ACL live  
- Alarm catalogs + NOC MOPs identified in P02  

## Use cases

1. “Alarm X on UPF — meaning and first checks?”  
2. “Correlate these two alarms using vendor docs + our MOP.”  
3. “Draft escalation summary for Tier-2.”  
4. Read-only fetch of recent alarm text (optional integration).

## Data added

- Vendor alarm dictionaries  
- NOC SOP/MOP  
- Selected expert notes from P03  
- Optionally: sanitized alarm history summaries (not raw endless streams)

## Deliverables

1. NOC UI profile / bot integration design  
2. NOC golden eval set  
3. Operating procedure for NOC use  
4. Feedback loop into corpus gaps  

## Acceptance criteria

- [ ] NOC champion sign-off on 20 shadowed live incidents  
- [ ] No automatic network changes  
- [ ] Measurable assist benefit (time-to-triage qualitative/quantitative)  

## Risks

Hallucinated MOPs — require citation + “verify on EMS” banner; high-severity alarms force human checklist.
