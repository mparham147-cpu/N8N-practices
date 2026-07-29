# ANSP Complete Solution Summary

One-page orientation. Details live in linked docs.

## Vision

Build an operator-internal **Autonomous Network Service Provider** capability: a secure, citation-based RAG assistant that starts with **Core + public standards/vendor manuals**, then absorbs internal knowledge and expands to NOC, SOC, and other departments, progressing along **TM Forum AN Levels** toward supervised closed loops.

## Why discovery projects come first

You do not yet have a complete list of standards-in-use, internal repositories, or even all document types. Projects **P01–P04** exist specifically to remove that ambiguity before scaling technology.

## 15 projects (max)

| # | Project | Intent |
|---|---------|--------|
| 1 | Standards & vendor inventory + dept mapping | Know what public docs exist and who owns them |
| 2 | Internal data discovery + training workshops | Know private data types/formats; train staff |
| 3 | Expert oral knowledge capture | Capture tacit design/monitoring know-how |
| 4 | NE & topology identification | Ground answers in real network inventory |
| 5 | Core RAG MVP | First usable secure Q&A |
| 6 | Ingestion & catalog pipeline | Industrialize uploads/versioning |
| 7 | Security & attack grounding | Harden platform + defensive threat knowledge |
| 8 | Assessment & quality gates | RAG metrics + IG1252 baseline |
| 9 | IAM / RBAC / classification | Enable safe multi-dept private data |
| 10 | Performance, hardware, observability | SLO-backed scale-out |
| 11 | NOC expansion | Alarm/triage assistance |
| 12 | SOC expansion | Security operations assistance |
| 13 | Private enterprise corpora | Wikis, KPIs, scenarios, log-derived knowledge |
| 14 | Agentic RCA / supervised loop prep | Toward AN L2–L3 |
| 15 | Continuous evolution & governance | Forever program, multi-dept AN progression |

## Architecture in one paragraph

Users authenticate through enterprise IAM into a workbench; queries are acronym-expanded and intent-routed; a **hybrid retriever** (dense + BM25 + later KG) fetches ACL-filtered chunks from a versioned catalog of standards/vendor/internal knowledge; an on-prem LLM drafts a **cited** answer; a faithfulness gate checks grounding; audits go to SIEM. Later, agents add read-only OSS tools and human-approved actions. This realizes the TM Forum **Knowledge & Intelligence** building block for an Autonomous Domain starting at Core.

## Standards spine

TM Forum IG1218, IG1251, IG1252, IG1230, IG1256, ODA, AIOps — plus ETSI ENI, 3GPP (including TR 28.909 AN level studies), GSMA security (e.g., MoTIF), ENISA interconnect security guidance.

## Manual upload rule

Standards and vendor documents enter via **steward upload portal** with malware scan, metadata, and approval — matching your early-phase constraint.

## Missing attachments

TM Forum packs, attack catalogue, and prior “projects” proposal were not in-repo when this blueprint was written. Drop them under `incoming/` and map into P01/P07/P08 inventories.

## Read next

1. [00-executive-overview.md](00-executive-overview.md)  
2. [01-architecture.md](01-architecture.md)  
3. [02-data-landscape.md](02-data-landscape.md)  
4. [03-projects-roadmap.md](03-projects-roadmap.md)  
5. Project charters in [projects/](projects/)  
