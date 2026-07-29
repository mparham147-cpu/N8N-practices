# P07 — Security & Attack-Knowledge Grounding

## Purpose

Ensure ANSP itself is secure **and** that it can correctly answer/security-coach using a curated corpus of telecom attacks and defenses (signaling, 5GC SBA, fraud, insider risks), aligned with sources such as ENISA interconnect security, GSMA MoTIF, MITRE ATT&CK (where applicable), and the operator’s attack document pack.

> If the operator’s attack catalogue PDF/DOC is provided later, map each entry into the threat knowledge base below and tag mitigations to NEs from P04.

## Objectives

1. Threat-model the ANSP platform (OWASP LLM Top 10 + telco specifics).  
2. Ingest curated attack/defense knowledge with strict sensitivity.  
3. Define answer policies (no actionable exploit details to unauthorized roles).  
4. Integrate audit → SIEM.

## Platform threats to prevent (non-exhaustive)

| Threat | Controls |
|--------|----------|
| Prompt injection / jailbreak | Input filters, system prompts, tool allowlists |
| Data exfiltration via chat | ACL pre-retrieval, DLP patterns (IMSI, MSISDN, keys) |
| Poisoned documents | Steward dual-control, malware scan, canary docs |
| Model/API abuse | Rate limits, anomaly detection on query volume |
| Supply chain | Signed images, SBOM, private registries |
| Insider misuse | Break-glass, session recording for privileged roles |
| Insecure plugin/tools | No unconstrained code exec; read-only tools first |

## Telecom attack knowledge domains (corpus)

| Domain | Examples |
|--------|----------|
| SS7 / MAP / CAP | Location tracking, intercept, DoS via signaling |
| Diameter | AIR/ULR/CLR abuse, auth vector leakage |
| GTP-C/U | Session hijack, spoofing, fraud |
| SIP / IMS | Toll fraud, spoofing |
| 5G SBA | Token abuse, rogue NF registration, NEF exposure |
| Roaming / SEPP | Interconnect bypass |
| RAN / gnB | Later wave |
| Cloud-native Core | API abuse, misconfig, lateral movement |
| Fraud | IR21/IR.21 related, subscription fraud patterns |

Answers for SOC vs Core may differ in depth; **exploit PoC generation is out of scope** — system provides defensive guidance, detection ideas, and standards references.

## Deliverables

1. ANSP threat model + residual risk register  
2. Curated security corpus + ACL (`SOC`, `Security`, limited `Core`)  
3. Policy pack for generator (refuse unsafe detail tiers)  
4. SIEM integration design  

## Acceptance criteria

- [ ] Security sign-off for Core MVP go-live  
- [ ] DLP redaction tests pass on synthetic PII  
- [ ] Attack Q&A eval set reviewed by SOC lead  
- [ ] Dual-control enforced for Restricted security docs  

## Dependencies

P05 platform; P04 NE mapping for “affected NF” tags; feeds P08 & P12.
