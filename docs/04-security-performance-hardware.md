# 04 — Security, Performance & Hardware (Program View)

This consolidates cross-cutting requirements. Detailed execution lives in **P07**, **P09**, **P10**.

## 1. Security architecture requirements

### 1.1 Trust zones

| Zone | Contents |
|------|----------|
| Edge | WAF, API gateway, bot protection |
| App | UI, orchestrator (no direct DB internet) |
| Data | Vector/sparse indices, catalog, object store |
| Model | GPU inference cluster |
| Mgmt | Admin, CI/CD, monitoring |
| Optional Airgap | Fully offline LLM + corpora for Restricted |

### 1.2 Controls checklist

- [ ] MFA SSO for all human users  
- [ ] Secrets in vault; never in prompts by default  
- [ ] Encryption in transit (TLS1.2+) and at rest  
- [ ] Malware scanning on uploads  
- [ ] DLP for IMSI/MSISDN/auth vectors/keys  
- [ ] Pre-retrieval ACL  
- [ ] Prompt-injection defenses + continuous red team  
- [ ] SBOM + image signing  
- [ ] Immutable audit logs → SIEM  
- [ ] Backup/restore tested for indices + objects  
- [ ] Vendor NDA compliance for indexed manuals  

### 1.3 Telecom threat grounding (answer content)

ANSP security knowledge should cover at least:

- Signaling interconnect abuse (SS7, Diameter, GTP)  
- 5G SBA API / token / rogue NF risks  
- IMS/SIP fraud patterns  
- Insider and supply-chain risks on automation tooling  
- Defensive controls: signaling firewalls, SEPP, Zero Trust DCN, least privilege on NRF/UDM  

Policy: **defense and detection guidance**, not exploit tooling.

## 2. Performance requirements

| Area | Requirement |
|------|-------------|
| Interactive Q&A | Track p50/p95; GPU queue fairness |
| Retrieval | Hybrid search under load; cache frequent embeddings |
| Ingest | Backpressure; priority lane for Critical docs |
| Multi-tenancy | Noisy-neighbor isolation per dept later |
| Context window | Budget citations; prefer reranked top-n over stuffing |

### Degradation modes

1. If LLM saturated → queue + “degraded: retrieval-only snippets”  
2. If vector DB lagging → serve last-known-good index replica  
3. If faithfulness gate fails twice → return “insufficient grounded evidence”

## 3. Hardware & capacity planning inputs

Collect during P05/P10:

- Concurrent Core users (peak)  
- Avg tokens in/out  
- Corpus size (pages) and growth/month  
- Ingest batch sizes  
- Retention periods  
- HA requirements (active-active vs active-standby)

### Rough corpus sizing heuristic

| Corpus | Storage originals | Vectors (rule of thumb) |
|--------|-------------------|-------------------------|
| 10k PDF pages | tens of GB | low hundreds of GB indices depending on chunking/dim |
| Multi-dept + wikis | 100s GB–TB | scale horizontally |

Re-measure empirically; heuristics only for budgeting.

## 4. Environment recommendations

- Prefer **on-prem / private cloud** for operator trust  
- Separate prod from eval workloads  
- Dedicated GPU for interactive vs batch summarization when NOC/SOC join  
- Network policies: model zone cannot initiate connections to NE management planes  

## 5. Compliance touchpoints

| Topic | Action |
|-------|--------|
| Subscriber privacy | Exclude CDR/raw identifiers early |
| Vendor copyright | Indexing under license; access limited to entitled staff |
| Regulatory | Lawful intercept docs Restricted |
| AI governance | Align with TM Forum AIOps lifecycle practices |
