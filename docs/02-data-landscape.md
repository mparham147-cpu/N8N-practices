# 02 — Data Landscape: What Must Be Identified

Early phases intentionally spend effort on **discovery**, because the operator does not yet have a complete map of standards in use, internal document types, or even which wikis/logs exist.

## 1. Data classes (complete inventory target)

### A. Public / semi-public knowledge (Wave 1 — manual upload)

| Class | Examples | Typical formats |
|-------|----------|-----------------|
| SDO standards | 3GPP TS/TR, ETSI EN/TS, IEEE, ITU-T, GSMA PRD, TM Forum IG/GB/TMF APIs | PDF, ZIP, HTML |
| Regulatory | National regulator docs, lawful intercept guidelines (careful ACL) | PDF |
| Vendor manuals | Huawei/Ericsson/Nokia/Cisco product docs, alarm dictionaries, feature guides | PDF, HTML, CHM, XML |
| Training materials | Vendor academy PDFs, lab guides | PDF, PPTX |

**Upload model:** designated stewards upload via portal; malware scan; metadata mandatory; dual control approval for production index.

### B. Internal structured & semi-structured (Wave 2 discovery → ingest)

| Class | Examples | Formats |
|-------|----------|---------|
| Design docs | HLD/LLD, topology, IP plans, signaling matrices | DOCX, PDF, Visio, draw.io |
| Procedures | MOP, SOP, change windows, rollback plans | DOCX, PDF, Confluence |
| Wiki / knowledge base | Confluence, SharePoint, Notion, internal MediaWiki | HTML, API export |
| Config samples | Backup configs, templates (sanitize secrets) | TXT, XML, JSON, YANG |
| Tickets / RCA | ITSM incidents, postmortems | DB / API / CSV |
| Inventory | NE list, software loads, licenses | CMDB DB, Excel |
| Diagrams | Core call flows, site layouts | Visio, PNG+text OCR |

### C. Operational telemetry (Wave 2–3; never raw dump into LLM context without controls)

| Class | Examples | Formats |
|-------|----------|---------|
| Fault Management | Alarms, clears, correlators | SNMP, Kafka, XML, DB |
| Performance Management | KPIs/KQIs (attach success, latency, drop) | CSV, Parquet, TSDB |
| Logs | NE syslogs, probe logs, application logs | syslog, JSON |
| Traces / PCAP summaries | Signaling traces (Diameter/GTP/HTTP2) | PCAP metadata, text |
| SOC | SIEM alerts, threat intel, IR playbooks | DB, STIX, PDF |
| CDR / billing extracts | Usually **out of scope early** (PII-heavy) | — |

### D. Tacit / oral knowledge (Project P03)

| Class | Examples |
|-------|----------|
| Expert interviews | “How we really troubleshoot UPF drops” |
| Tribal rules | Vendor quirks, known false alarms |
| Historical incidents | Major outages narratives |

Capture as **reviewed expert notes** with owner, date, confidence, and linked NEs — not as unvetted chat logs.

## 2. Departments to map (data ownership matrix)

For each department, P01/P02 must record: contact persons, systems of record, doc locations, sensitivity, and priority for ANSP.

| Department | Typical questions for ANSP | Priority |
|------------|----------------------------|----------|
| **Core Network** | 5GC/EPC NF behavior, interfaces, vendor alarms | **P0 — first** |
| **NOC** | Alarm meaning, triage, escalation, MOP | P1 |
| **SOC / Security** | Signaling attacks, IR, hardening | P1–P2 |
| **RAN / Access** | gNB/eNB, Xn/X2, RF KPIs | P2 |
| **Transport / IP** | Backhaul, MPLS, sync | P2 |
| **IMS / Voice** | VoLTE/VoNR, SBC, SIP | P2 |
| **Planning & Design** | Dimensioning, topology change | P2 |
| **Optimization** | KPI analysis narratives | P2 |
| **OSS/BSS / IT** | Inventory, ticketing, identity | P1 (platform) |
| **Compliance / Legal** | Retention, NDA on vendor docs | ongoing |

## 3. Network elements (NE) identification — Core-first checklist

ANSP must maintain an NE catalog (feeds Knowledge Graph + retrieval filters).

### 5G Core (SBA) — examples

| NE / NF | Stands for | Role (short) |
|---------|------------|--------------|
| **AMF** | Access and Mobility Management Function | Registration, mobility, reachability |
| **SMF** | Session Management Function | PDU sessions, UPF selection |
| **UPF** | User Plane Function | Packet forwarding, QoS enforcement |
| **UDM** | Unified Data Management | Subscription data |
| **UDR** | Unified Data Repository | Data storage for UDM/PCF… |
| **AUSF** | Authentication Server Function | Authentication |
| **PCF** | Policy Control Function | Policy / QoS rules |
| **NRF** | Network Repository Function | NF discovery |
| **NSSF** | Network Slice Selection Function | Slice selection |
| **NEF** | Network Exposure Function | Controlled exposure to apps |
| **CHF** | Charging Function | Charging |
| **SCP** | Service Communication Proxy | SBA message routing |
| **SEPP** | Security Edge Protection Proxy | Roaming security |

### 4G EPC — examples

| NE | Stands for |
|----|------------|
| **MME** | Mobility Management Entity |
| **SGW** | Serving Gateway |
| **PGW** | Packet Data Network Gateway |
| **HSS** | Home Subscriber Server |
| **PCRF** | Policy and Charging Rules Function |
| **DRA** | Diameter Routing Agent |

### Shared / interconnect

| NE | Role |
|----|------|
| **STP / SS7 stack** | Legacy signaling |
| **DEA** | Diameter Edge Agent |
| **Firewall / Signaling FW** | SS7/Diameter/GTP filtering |
| **EMS/NMS** | Element/Network Management |
| **MANO / NFVO / VNFM** | Virtualization orchestration |

P04 produces the operator-specific list (vendors, versions, site roles, management IPs classification — not secrets in RAG).

## 4. Document type taxonomy (for P02 workshops)

Ask each team to classify holdings into:

1. Standard / regulation  
2. Vendor product documentation  
3. Internal design  
4. Procedure / MOP / SOP  
5. Wiki article  
6. Training  
7. Ticket / RCA archive  
8. Config / template  
9. Alarm catalog  
10. KPI definition dictionary  
11. Security playbook  
12. Contract / NDA-bound (special handling)  
13. Other (capture explicitly — often finds “shadow” SharePoint sites)

Formats to expect: **PDF, DOCX, PPTX, XLSX, HTML, XML, JSON, YAML, YANG, CSV, syslog, PCAP, Visio, images, DB tables, Confluence spaces, email exports (discourage), chat exports (high noise).**

## 5. Data problems to resolve explicitly in projects

| Problem | Handled in |
|---------|------------|
| Unknown which standards each dept actually uses | P01 |
| Unknown internal repositories & owners | P02 |
| Expert knowledge not written down | P03 |
| Incomplete / inconsistent NE inventory | P04 |
| Vendor NDA / copyright limits on indexing | P01, P05, legal |
| Secret leakage in configs/logs | P09, P11–P13 |
| Conflicting doc versions | P06 versioning |
| Multilingual corpora | P06 / eval |
| Stale wikis | P13 freshness SLAs |
| Log volume too large for naive RAG | P11–P13 summarization & retrieval design |

## 6. Minimum viable Core corpus (suggested starter set)

- 3GPP: TS 23.501, 23.502, 23.503, 24.501, 29.5xx SBA, 33.501 security  
- ETSI / related architecture notes as used by Core  
- TM Forum IG1218, IG1251, IG1252 (process alignment — not only network specs)  
- Active Core vendor: alarm reference + product description for deployed NFs  
- Operator Core HLD (if cleared) — else wait for Wave 2  

Exact list is an **output of P01**, not assumed here.
