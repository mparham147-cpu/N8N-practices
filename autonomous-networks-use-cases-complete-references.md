# Autonomous Networks Use Cases — Complete References for Every Claim and Application

**Purpose.** Companion to the prior Autonomous Networks use-case briefs. Every application and quantified claim below carries a **complete bibliographic reference** (organization, document ID/title, version, date, section/page where available, and URL when public).

**Primary document considered in this revision**

| Field | Value |
|---|---|
| **Document** | TM Forum **IG1218A** — *Autonomous Networks Case Studies* |
| **Version** | **1.0.0** |
| **Team Approved Date** | **28 May 2021** |
| **Release Status** | Production (TM Forum Approved; Production status noted 26 Jul 2021) |
| **IPR Mode** | RAND |
| **Source file used** | `IG1218A_Autonomous_Networks_Case_Studies_v1.0.0_4a63.pdf` (user-provided) |
| **Parent / related** | IG1218 *Autonomous Networks Business Requirements and Architecture* v1.1.0, October 2020 (cited in IG1218A §4 Ref. [1]) |
| **Contributors named in IG1218A §5.2** | China Mobile, China Unicom, China Telecom, Huawei, Orange, NTT, BT, Ericsson, Nokia, Futurewei, CAICT, and others |

**How to read the reference tags**

- **[IG1218A §x.y / Case N / p.Z]** = claim is taken from that case study in IG1218A.
- **[PRIOR]** = claim from the prior use-case briefs (global / operator-adoption), with its own primary source listed in the same row.
- **[Vendor-claimed]** / **[Operator press]** / **[Catalyst]** / **[ANLAV]** = provenance class.
- **[Secondary]** = not a primary operator/standards publication; treat carefully.

---

## 1. What IG1218A adds to the previous answer

The previous briefs already covered modern operator deployments, ANLAV certificates, and department use cases. **IG1218A is the TM Forum *foundational case-study catalogue*** that:

1. Splits AN applications into two business purposes:
   - **Operations efficiency improvement** (IG1218A §2)
   - **Business revenue enablement** (IG1218A §3)
2. For each scenario, defines **what the loop does** and the **L1–L5 autonomy characteristics**.
3. Feeds later requirements work (IG1218 framework, AN levels methodology, later L4 high-value scenario packs).

**Mapping rule used below:** each IG1218A application is listed first with its *complete IG1218A reference*, then linked to the equivalent modern application / operator evidence used in the prior answer, each with its own complete source.

---

## 2. Complete application catalogue from IG1218A (every case)

### 2.1 Wireless network operations automation — IG1218A §2.1 (pp. 8–13)

#### App A1 — Base Station Deployment
| Item | Detail |
|---|---|
| **Application** | Full site lifecycle after survey: planning/design, site design, config data prep, installation, commissioning, acceptance |
| **AN levels in source** | L1 tool-assisted (config/acceptance still manual) → L2 auto hardware detect/config → L3 E2E radio self-planning, self-config, self-acceptance without dialing test |
| **Complete reference** | TM Forum, **IG1218A** *Autonomous Networks Case Studies*, v1.0.0, Team Approved 28 May 2021, **§2.1 Case 1 “Base Station Deployment”**, pp. 8–9 |
| **Bridge to prior answer** | Department: Change / Lifecycle / Planning; modern equivalents: Telefónica Fractal capacity creation; DOCOMO agentic 5GC design/build |

#### App A2 — Network Performance Monitoring
| Item | Detail |
|---|---|
| **Application** | Precise planning of sites/resources; forecast high-traffic and temporary traffic; recommend planning and estimate gain |
| **AN levels** | L1 anomaly discovery by tools → L2 3D quality presentation + self-generated planning → L3 E2E closed-loop monitoring & planning |
| **Complete reference** | TM Forum, **IG1218A**, v1.0.0, 28 May 2021, **§2.1 Case 2 “Network Performance Monitoring”**, pp. 9–10 |
| **Bridge to prior answer** | Planning & Architecture digital twin / MDT-driven planning; China Mobile Fujian twin evidence in TM Forum AN Journey Guide (Nov 2024 PDF) |

#### App A3 — Fault Analysis and Handling
| Item | Detail |
|---|---|
| **Application** | Alarm monitoring → correlation/RCA → remote or site healing; at L4 proactive prediction/rectification |
| **AN levels** | L1 manual thresholds/correlation → L2 auto correlation/RCA → L3 closed-loop ticket + self-healing → L4 proactive troubleshooting from trend analysis |
| **Complete reference** | TM Forum, **IG1218A**, v1.0.0, 28 May 2021, **§2.1 Case 3 “Fault Analysis and Handling”**, pp. 10–11 |
| **Bridge to prior answer** | NOC / RAN / Core fault management; modern evidence: China Mobile A2A-T Catalyst **C26.0.995**; ANLAV GB1523A/B/D/E scenario certificates |

#### App A4 — Network Performance Improvement (optimization)
| Item | Detail |
|---|---|
| **Application** | Monitor/evaluate → RCA of performance problems → optimization decision → implement → post-evaluate |
| **AN levels** | L2 auto suggestions (no drive test for coverage) → L3 closed-loop auto identify/config/evaluate → L4 scenario-aware predictive real-time adjustment |
| **Complete reference** | TM Forum, **IG1218A**, v1.0.0, 28 May 2021, **§2.1 Case 4 “Network Performance Improvement”**, pp. 10–11 |
| **Bridge to prior answer** | RAN quality optimization / CCO / MRO / MLB; modern ANLAV wireless quality scenarios; 3GPP **TS 28.313** SON for 5G |

#### App A5 — Site Power Saving (“Zero Bit, Zero Watt”)
| Item | Detail |
|---|---|
| **Claim in IG1218A** | Site power consumption cost **>20% of network OPEX**; idle-hour waste when power does not track traffic |
| **AN levels** | L2 tool-aided → L3 power-saving closed loop with KPI feedback → L4 real-time strategy from traffic prediction (+ third-party space-time platforms) |
| **Complete reference** | TM Forum, **IG1218A**, v1.0.0, 28 May 2021, **§2.1 Case 5 “Site Power Saving”**, pp. 11–12 (OPEX claim on p. 11) |
| **Bridge to prior answer** | RAN energy-efficiency optimization — the most validated L4 scenario in later ANLAV rounds (Ericsson+TDC NET first L4; Zain Kuwait, Rakuten, AIS, etc.) |

#### App A6 — Wireless Broadband Service Provisioning (WTTx)
| Item | Detail |
|---|---|
| **Application** | Rapid WTTx launch, accurate post-launch evaluation, network development planning |
| **AN levels** | L1 blind launch → L2 coverage/capacity check tools → L3 BOSS-integrated one-step launch + CPE install + fault self-diagnosis → L4 multi-service auto-balancing + value-area planning |
| **Complete reference** | TM Forum, **IG1218A**, v1.0.0, 28 May 2021, **§2.1 Case 6 “Wireless Broadband Service Provisioning”**, pp. 12–13 |
| **Bridge to prior answer** | Fixed/wireless service provisioning and complaint/assurance loops in HBB |

---

### 2.2 Network operations assurance & optimization — IG1218A §2.2 (pp. 13–23)

> Section preface states these cases were implemented in TM Forum Catalysts: **AI Empowered 5G Intelligent Operations** [2] and **AI for AN: Accelerating digital transformation in 5G era** [3] (IG1218A §2.2, p. 13; §4 Refs).

#### App B1 — Autonomous Networks supporting 5G Wireless Optimization
| Item | Detail |
|---|---|
| **Application** | AI selection of radio feature parameter patterns (e.g. Massive MIMO) under multi-vendor area-based NG-RAN; multi-vendor OSS sets requirements/policies; RAN Domain Manager optimizes locally |
| **AN levels** | L1 assist execution/awareness → L2 rule-based issue ID → L3 human-specified policy action selection → L4 dynamic policy/requirement update from service assurance intent → L5 full-scenario autonomy |
| **Complete reference** | TM Forum, **IG1218A**, v1.0.0, 28 May 2021, **§2.2 Case 1**, pp. 13–14; catalyst pedigree **§4 Ref. [2]/[3]** |
| **Bridge to prior answer** | Network quality optimization (wireless); O-RAN rApp/xApp traffic steering & energy; Telefónica / Orange / DT RIC programmes |

#### App B2 — AI-based 4G/5G intelligent assurance management
| Item | Detail |
|---|---|
| **Quantified claims in IG1218A** | Average **>500,000 transmission alarms/day** in a province; auto-analysis of **500,000 alarms/day**; **tickets decrease by 35%** when dispatched on incidents instead of alarms |
| **AN levels** | L1 manual monitor/RCA → L2 rule auto-monitor + mixed RCA → L3 predict + auto RCA/solution, manual recover → L4 intent→rules + auto recovery |
| **Complete reference** | TM Forum, **IG1218A**, v1.0.0, 28 May 2021, **§2.2 Case 2**, pp. 14–15 |
| **Bridge to prior answer** | NOC alarm correlation / incident-based ticketing; MTN “one fault, one ticket”; China Mobile >90% alarm auto-diagnosis (Catalyst C26.0.995) |

#### App B3 — Intelligent energy O&M of Data center
| Item | Detail |
|---|---|
| **Application** | Digitize “dumb” DC devices via image/voice recognition; abnormal audio feature detection; automatic inspection replacing 6–12 onsite inspections/day |
| **AN levels** | L1 tool-assisted → L2 auto fault recovery → L3 predict health → L4 auto RCA/solution/decision → L5 full autonomy |
| **Complete reference** | TM Forum, **IG1218A**, v1.0.0, 28 May 2021, **§2.2 Case 3**, pp. 15–16 |
| **Bridge to prior answer** | HKT central-office energy autonomy (L4 claim; 21M kWh saved 2023) — modern evidence in prior brief §5.13 / §6.8 |

#### App B4 — Intelligent maintenance to reduce complaints for HBB
| Item | Detail |
|---|---|
| **Quantified claims in IG1218A** | CSP with **~2 million users** handles **~15,000 complaints/month**; **~70%** faults need onsite handling; loops: proactive prediction, massive-fault interception, intelligent diagnosis |
| **AN levels** | L1–L5 event-process automation rates from low → 100% |
| **Complete reference** | TM Forum, **IG1218A**, v1.0.0, 28 May 2021, **§2.2 Case 4**, pp. 16–17 |
| **Bridge to prior answer** | HBB complaint handling high-value scenario (IG1401 / ANL packs); China Telecom network LLM complaint WO completion +10%; Telecom Argentina Wi-Fi self-opt complaint reductions |

#### App B5 — Intelligent home network management (bandwidth experience commitments)
| Item | Detail |
|---|---|
| **Application** | Make home network visible; link experience↔indicators; remote troubleshooting; auto-config recovery before subscriber perceives fault |
| **AN levels** | L1 tool topo/status → L2 continuous monitor + auto recovery execution → L3 auto perception/issue ID → L4 auto RCA/solution/decision/execution → L5 all-scenario |
| **Complete reference** | TM Forum, **IG1218A**, v1.0.0, 28 May 2021, **§2.2 Case 5**, pp. 17–19 |
| **Bridge to prior answer** | Home Wi-Fi self-optimisation (BBF TR-369); Telecom Argentina TAMBO numbers in prior brief §6.6 |

#### App B6 — 5G Core Network Intelligent O&M
| Item | Detail |
|---|---|
| **Contributor context** | Huawei 5GC intelligent O&M solution described (log analysis, KPI anomaly, NFV cross-layer diagnosis) |
| **Quantified claims in IG1218A** | Exception identification accuracy **85%**; risk analysis **15 minutes in advance**, fault rate **−5%**; identify **30%** of CN service faults/exceptions from NE config changes early; typical faults diagnosed **within 15 minutes**; root-cause locate time **−30%**; major-interruption **MTTR −35%** |
| **AN levels** | L1 assisted → L2 static-rule execution automation → L3 dynamic analysis automation → L4 intent-driven closed-loop decision automation (limited self-heal) → L5 full predict/prevent/rectify |
| **Complete reference** | TM Forum, **IG1218A**, v1.0.0, 28 May 2021, **§2.2 Case 6**, pp. 19–21 (benefits list pp. 20–21) |
| **Bridge to prior answer** | Core fault management (ANLAV GB1523B: stc, AIS); Telefónica Vivo L4 virtualised 5GC detection/resolution; Verizon agentic RCA |

#### App B7 — Intelligent batch 5G base station out-of-service detection and isolation
| Item | Detail |
|---|---|
| **Application** | Multi-vendor cross-domain alarm correlation; expert-experience auto diagnosis; batch OOS deep analysis (wireless/IP/fiber/microwave/power) |
| **Quantified claims in IG1218A (carrier in China project)** | AN level score **1.5 → 2.8** (per IG1218 methodology [1]); **MTTR −10% to −20%**; invalid work orders **>20%↓**; front-office troubleshooting efficiency **+80%**, back-office **+25%** |
| **AN levels** | L1 assisted → L2 static-rule correlation/ticket → L3 self-learning fault model + policy decision → L4 intent/experience closed-loop under human emergency oversight → L5 full multi-domain lifecycle |
| **Complete reference** | TM Forum, **IG1218A**, v1.0.0, 28 May 2021, **§2.2 Case 7**, pp. 21–23 |
| **Bridge to prior answer** | Cell outage detection/compensation; AIS minute-level outage detection; T-Mobile Winter Storm Fern antenna adjustments |

---

### 2.3 Business revenue enablement — IG1218A §3 (pp. 23–32)

#### App C1 — Autonomous Networks Hyperloops for Smart-X industries
| Item | Detail |
|---|---|
| **Application** | E2E BO/SO/RO closed loops across Device (AD1), Edge/access (AD2), Cloud (AD3) for Smart City, Entertainment, Manufacturing, Healthcare, Agriculture, Smart Education |
| **Loops** | Business, Service, Resource, and User+assurance closed loops (self-ordering / fulfilling / serving / healing / assuring) |
| **AN level mapping** | L2 Self-X in one step → L3 Self-X across one/multiple full lifecycles → L4 all Self-X in one/multiple full lifecycles → L5 all Self-X in full lifecycle of all loops |
| **Complete reference** | TM Forum, **IG1218A**, v1.0.0, 28 May 2021, **§3.1**, pp. 23–26; Catalyst whitepaper pedigree **§4 Ref. [4] “Autonomous Networks Hyperloops, 2020”** |
| **Bridge to prior answer** | Intent-based vertical / B2B enablement; TM Forum intent APIs (TMF921); 3GPP TS 28.312 intent-driven management |

#### App C2 — 5G slicing for Smart Power Grid
| Item | Detail |
|---|---|
| **Application** | Slice resource evaluation, agile slice deployment, SLA closed-loop assurance for power distribution automation, LV info collection, distributed supply |
| **AN levels** | L1 manual intent→SLA → L2 auto execute adjustments → L3 auto design from SLA → L4 auto intent conversion/design/decide/deploy/verify → L5 all-scenario |
| **Complete reference** | TM Forum, **IG1218A**, v1.0.0, 28 May 2021, **§3.2 Case 1**, pp. 26–27 |
| **Bridge to prior answer** | Automated network slice lifecycle (3GPP TS 28.530/531/541/554); Nokia+AWS agentic slicing with du & Orange |

#### App C3 — Intelligent service fulfillment for DC networks in verticals
| Item | Detail |
|---|---|
| **Application** | Intent-model design, pre-event simulation, auto configuration, post-event verification for finance/gov/CSP/transport/energy DCNs |
| **AN levels** | L1 fully manual → L2 mixed auto design/config → L3 build-in intent + online sim → L4 customized intent + auto decision/config/verify → L5 all-scenario |
| **Complete reference** | TM Forum, **IG1218A**, v1.0.0, 28 May 2021, **§3.2 Case 2**, pp. 27–28 |
| **Bridge to prior answer** | Intent-based transport/IP provisioning; GitOps/Nephio; China Unicom Hebei optical private-line automation |

#### App C4 — Intelligent Maintenance for Private Line Services (vertical enterprises)
| Item | Detail |
|---|---|
| **Quantified claims in IG1218A (China project example)** | AN level **1.0 → 2.3**; **MTTR −10%**; customer complaints **−10%**; SLA violation rate **−10%**; claim that **57%** of private-line complaints are from network interruption |
| **AN levels** | L1 single-domain assisted → L2 SLA visualization + auto ticket → L3 dynamic RCA/SIA + prediction → L4 cross-domain closed-loop, **incident automation rate up to 90%** → L5 full multi-domain lifecycle |
| **Complete reference** | TM Forum, **IG1218A**, v1.0.0, 28 May 2021, **§3.2 Case 3**, pp. 28–30 |
| **Bridge to prior answer** | Enterprise private-line assurance (ANL high-value scenario); China Unicom B2B private lines |

#### App C5 — Intelligent & Automated O&M of 5G Customized Network Services (China Telecom)
| Item | Detail |
|---|---|
| **Named operator in IG1218A** | **China Telecom** — platform with five capability centers + three intelligent engines; deployed in **7 provinces/municipalities** for **7 government/enterprise customers** |
| **Quantified claims in IG1218A** | Performance prediction model accuracy **93.8%** (**+30.4 pp** vs artificial rules); enterprise park example **238 device connections**, **839.4 GB/day**; pilot community average daily power **>20%↓**, annual power saving **5 million kWh**, electricity cost save **>US$1 million** |
| **AN levels** | L1 expert strategies → L2 auto execute common strategies → L3 auto RCA + strategy → L4 intent-driven closed-loop → L5 auto-update models/strategies |
| **Complete reference** | TM Forum, **IG1218A**, v1.0.0, 28 May 2021, **§3.2 Case 4**, pp. 30–32 (China Telecom named p. 30; metrics p. 31–32) |
| **Bridge to prior answer** | China Telecom case file in prior operator brief §5.2; vertical/private 5G assurance |

---

## 3. IG1218A internal bibliography (complete, as printed)

From **IG1218A §4 References**, p. 32:

1. TM Forum, **IG1218** *Autonomous Networks Business Requirements and Architecture*, **v1.1.0**, **October 2020**.
2. TM Forum Catalyst project, **AI Empowered 5G Intelligent Operations**, **2020**.
3. TM Forum Catalyst project, **AI for AN: Accelerating digital transformation in 5G era**, **2020**.
4. TM Forum Catalyst project, **Autonomous Networks Hyperloops**, **2020**.

---

## 4. Crosswalk: IG1218A apps → prior-answer department applications → complete modern references

| # | IG1218A application | Prior-answer department / use case | Complete modern reference(s) for the live claim |
|---|---|---|---|
| 1 | A1 Base station deployment | Change / Lifecycle; Planning | Telefónica “12 Level 4 use cases,” 18 Feb 2026, press room + PDF: https://www.telefonica.com/en/communication-room/press-room/telefonica-accelerates-transformation-autonomous-networks-reaches-12-level-4-cases/ · https://www.telefonica.com/en/wp-content/uploads/sites/5/2026/02/pr_telefonica_autonomous_networks-.pdf |
| 2 | A2 Performance monitoring / planning | Planning digital twin | TM Forum AN Level 4 Industry Blueprint / AN Journey Guide, Nov 2024 (public PDF mirror): https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf — China Mobile Fujian twin results therein |
| 3 | A3 / B2 / B7 Fault analysis & batch OOS | NOC RCA; RAN fault mgmt | TM Forum Catalyst **C26.0.995** A2A-T: https://www.tmforum.org/catalysts/projects/C26.0.995 · ANLAV scenario packs: https://www.tmforum.org/oda/solutions/anl-solution-packs |
| 4 | A4 / B1 Wireless optimization | RAN quality / SON / RIC | 3GPP **TS 28.313** *Self-Organizing Networks (SON) for 5G networks*, V19.2.0 (ETSI PDF): https://www.etsi.org/deliver/etsi_TS/128300_128399/128313/19.02.00_60/ts_128313v190200p.pdf · DT O-RAN Town whitepaper: https://www.telekom.com/resource/blob/1026848/c75d63ea6a638d02cf56bcb3ebe33c0c/dl-230220-o-ran-en-data.pdf |
| 5 | A5 Site power saving | RAN energy saving | Ericsson–TDC NET first validated L4 energy case (via TM Forum ANLAV programme announcements); Vodafone BESTT trial: https://www.vodafone.com/news/newsroom/technology/vodafone-trial-of-energy-saving-5g-technology-dials-up-resilience · AIS energy: https://sustainability.ais.co.th/en/sustainability-priorities/act-on-climate/climate-actions · 3GPP **TS 28.310** energy efficiency management |
| 6 | B3 DC energy O&M | CO / DC energy autonomy | HKT case as cited in prior brief / TM Forum regional & journey materials; Elisa DES whitepaper: https://static.elisa.com/v2/image/2tqybbhjs47b/48MA2s6Uzm5iVqfLJSqrPo/DES_Whitepaper_30112023.pdf |
| 7 | B4 / B5 HBB + home network | Fixed access / CX SOC | Telecom Argentina Wi-Fi self-opt (prior brief §6.6, operator-reported via TMF materials); BBF **TR-369 (USP)** |
| 8 | B6 5GC intelligent O&M | Core fault / change | stc / AIS ANLAV core scenarios (TM Forum AN Resources validation table): https://www.tmforum.org/topics/an-resources/ · Telefónica Vivo L4 5GC: Telefónica 18 Feb 2026 PR above · Verizon autonomy: https://www.verizon.com/about/news/verizon-architecting-network-autonomy |
| 9 | C1 Hyperloops Smart-X | Intent / vertical enablement | IG1218A §3.1 + Catalyst AN Hyperloops 2020; modern intent: **TMF921** Intent Management API; 3GPP **TS 28.312** intent-driven management services (ETSI directory): https://www.etsi.org/deliver/etsi_ts/128300_128399/128312/ · ETSI **GS ZSM 009-1** Closed-Loop Automation Part 1: https://www.etsi.org/deliver/etsi_gs/ZSM/001_099/00901/01.01.01_60/gs_ZSM00901v010101p.pdf |
| 10 | C2 Smart Grid slicing | Slice lifecycle | Nokia + AWS agentic slicing with du & Orange: https://www.nokia.com/newsroom/nokia-and-aws-showcase-industry-first-agentic-ai-powered-network-slicing-with-du-and-orange/ · 3GPP TS 28.530/28.531/28.541/28.554 |
| 11 | C3 DCN fulfillment | Intent-based IP/DC provisioning | China Unicom optical/B2B automation (Huawei ADN named deployments): https://carrier.huawei.com/en/adn · IETF ACTN RFC 8453 |
| 12 | C4 Private line maintenance | Enterprise private-line assurance | China Unicom / China Telecom private-line results in prior brief; IG1218A §3.2 Case 3 quantified baseline |
| 13 | C5 China Telecom 5G customized network | Vertical 5G O&M | **Primary:** IG1218A §3.2 Case 4 (China Telecom named). Later programme narrative: China Telecom case file in prior operator brief §5.2 |

---

## 5. Complete references for key claims in the *previous* use-case answers

Below, each major claim from the prior briefs is restated with a **full source line**. (Where a claim was only in a link library without a figure, the URL is the reference.)

### 5.1 Industry / framework claims

| Claim | Complete reference |
|---|---|
| AN levels L0–L5 as industry measurement model | TM Forum Autonomous Networks whitepaper (origin of L0–L5), May 2019 PDF: https://www.tmforum.org/wp-content/uploads/2019/05/22553-Autonomous-Networks-whitepaper.pdf · Methodology: **IG1252** *Autonomous Network Levels Evaluation Methodology* (see TM Forum AN Resources) |
| Zero wait / zero touch / zero trouble (“Zero-X”) | TM Forum AN Mission: https://www.tmforum.org/missions/autonomous-networks · Also stated in IG1218A §3.1, p. 23 |
| **81% of operators aim for Level 4+ by 2030**; ~100 ANLAV certificates since mid-2025 | TM Forum newsroom, AN Leadership Forum / DTW Ignite 2026: https://www.tmforum.org/news-insight/newsroom/autonomous-networks-leadership-forum-spotlights-level-4-shift |
| High-value L4 scenarios checklist (assurance, complaint, planning, fault, quality, energy, change) | TM Forum **IG1401** Journey Guide / L4 blueprint: https://www.tmforum.org/resources/introductory-guide/ig1401-tm-forum-an-journey-guide-level-4-industry-blueprint-high-value-scenarios-v6-0-0/ · Public PDF: https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf · Solution packs: https://www.tmforum.org/oda/solutions/anl-solution-packs |
| Closed-loop governance / coordination (human steer, suspend, override; delegation/escalation) | ETSI **GS ZSM 009-1** V1.1.1, June 2021, clauses **8.1** and **8.2**: https://www.etsi.org/deliver/etsi_gs/ZSM/001_099/00901/01.01.01_60/gs_ZSM00901v010101p.pdf · Companion **GS ZSM 009-2** V1.1.1, June 2022: https://www.etsi.org/deliver/etsi_gs/ZSM/001_099/00902/01.01.01_60/gs_ZSM00902v010101p.pdf |
| 3GPP normative autonomy levels | 3GPP **TS 28.100** *Levels of autonomous network*, V19.0.0, Oct 2025 (cited in prior brief §8.2); study **TR 28.909** V18.0.0 PDF: https://www.etsi.org/deliver/etsi_tr/128900_128999/128909/18.00.00_60/tr_128909v180000p.pdf |
| ITU-T AN architecture | ITU-T **Y.3061** *Autonomous networks: architecture framework*, approved 14 Dec 2023: https://www.itu.int/rec/T-REC-Y.3061-202312-I/en |

### 5.2 Quantified benefit claims (prior §6 / §9)

| Claim | Complete reference | Provenance |
|---|---|---|
| O&M cost reduction potential **up to 55%**; CX uplift **up to 71%**; energy **up to 21%** | TM Forum Autonomous Networks Mission page: https://www.tmforum.org/missions/autonomous-networks | Forum research headline — **potential**, not a single CSP measured result |
| Network opex **15–30%** reduction from AI-driven ops | McKinsey, *Issue Brief: AI-driven telecom networks*, 27 Feb 2026: https://www.mckinsey.com.br/industries/technology-media-and-telecommunications/our-insights/issue-brief-ai-driven-telecom-networks | Analyst |
| ~**US$794m ≈ 5% of revenue** value for average CSP; ~30% only at L4–L5 | STL Partners for Nokia, 2024 PDF via Nokia asset: https://www.nokia.com/asset/i/214230/ · STL page: https://stlpartners.com/research/achieving-next-level-network-autonomy/ | Analyst / vendor-sponsored |
| ROI **1.7×–3.4×**, payback **1.5–2.9 years** | Capgemini Research Institute *Networks with intelligence / Autonomous Networks*: https://www.capgemini.com/insights/research-library/autonomous-networks/ · PDF: https://www.capgemini.com/wp-content/uploads/2025/09/CRI_Autonomous-Network_Final.pdf | Analyst |
| Neutral body observation: **~30% MTTR**, **~15% fewer tickets** | George Glass (CTO, TM Forum), RCR Wireless, 19 May 2026: https://www.rcrwireless.com/20260519/carriers/road-to-level-4-point-solutions-wall-to-wall-autonomy-tm-forum | Standards-body commentary |
| Network operating costs **up to ~20% of revenue** | BT Group Reza Rahnama at AWS re:Invent 2025, via TelcoTitans: https://www.telcotitans.com/btwatch/bt-seeks-to-bring-self-healing-network-vision-to-life-with-a-little-help-from-aws/9974.article | **[Secondary report of operator remark]** |
| Site power **>20% of network OPEX** | **IG1218A §2.1 Case 5**, p. 11 | Standards case study |

### 5.3 Operator application claims (selected complete citations)

| Operator / application claim | Complete reference |
|---|---|
| **China Mobile** early case O&M +10–20%, service opening −30–50%, energy −3–5% | TM Forum / Huawei case PDF: https://www.tmforum.org/wp-content/uploads/2021/09/AutonomousOps_China-Mobile-and-Huawei-case-study.pdf |
| **China Mobile** 2023: AN L3.2; major faults −80%; +20% sites/person; 3,200 person-years; 4bn kWh; 13.9B-param LLM | TM Forum AN Journey Guide / L4 blueprint PDF, Nov 2024: https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf |
| **China Mobile** 2026: L4 in 21 scenarios; +70% key ops efficiency; 6,000 person-years/year; >8bn kWh/year; JIUTIAN MTTR −25% | Capacity report of Li Huidi keynote: https://capacityglobal.com/news/china-mobile-evp-li-huidi-an-l4-powering-the-iq-era/ |
| **China Mobile** Guangdong IP MTTR −50%; Xinjiang core MTTR −87%, complaint handling −65% | George Glass / RCR Wireless, 19 May 2026 (link above) |
| **China Mobile + Huawei Dark NOC**: maintenance efficiency +30%, MTTR −30%; TMF 2025 Excellence Award | Huawei, 18 June 2025: https://www.huawei.com/en/news/2025/6/DTW-dark-noc-award |
| **China Mobile A2A-T**: hours→minutes; dispatch −22.4%; recovery −16.45%; night staffing −36%; >90% alarm auto-diagnosis; MTTR −25%; >CNY 20M OPEX | TM Forum Catalyst C26.0.995: https://www.tmforum.org/catalysts/projects/C26.0.995 |
| **China Telecom** 5G customized network prediction 93.8%, park 238 devices / 839.4 GB/day, >20% power↓, 5M kWh, >$1M | **IG1218A §3.2 Case 4**, pp. 30–32 |
| **Telefónica** 12× Level 4 use cases; L4 by 2030 roadmap | Telefónica PR 18 Feb 2026 + PDF (links in §4 table) |
| **MasOrange** commercial L4 IP network (Europe-first claim) | MasOrange blog: https://blog.masorange.es/masorange/masorange-primer-operador-en-europa-en-desplegar-una-red-comercial-a-gran-escala-autonoma-de-nivel-4-asistida-por-inteligencia-artificial/ |
| **Deutsche Telekom MINDR / RAN Guardian** | https://www.telekom.com/en/media/media-information/archive/mindr-ai-agents-in-the-network-1102724 · https://www.telekom.com/en/media/media-information/archive/ai-agents-for-mobile-network-1099054 · MWC 2026 factsheet PDF: https://mwc.telekom.com/downloads/DT_MWC2026_Factsheet_MINDR.pdf |
| **Verizon** architecting network autonomy / agentic programme | https://www.verizon.com/about/news/verizon-architecting-network-autonomy |
| **T-Mobile US** Winter Storm Fern resilience / antenna adjustments | BusinessWire 4 May 2026: https://www.businesswire.com/news/home/20260504272270/en/Every-Second-Counts-T-Mobile-Advances-a-Stronger-Smarter-More-Resilient-Network-for-Americans |
| **NTT DOCOMO** commercial agentic AI / 5GC on AWS | https://www.docomo.ne.jp/english/info/media_center/pr/2026/0225_01.html · AWS 2 Mar 2026: https://press.aboutamazon.com/aws/2026/3/ntt-docomo-launches-commercial-5g-core-network-on-aws · Nokia AutoPilot PR 22 Jun 2026: https://www.docomo.ne.jp/english/info/media_center/pr/2026/0622_00.html |
| **SoftBank** multi-agent verification (latency 41.9→27.4 ms claim in prior brief) | SoftBank PR 12 Mar 2026: https://www.softbank.jp/en/corp/news/press/sbkk/2026/20260312_02/ |
| **IOH** “Make AN L4 Real” ~40% auto-resolve, NOC +20%, MTTR −15%, ~$2M | TM Forum Inform PoC write-up: https://inform.tmforum.org/research-and-analysis/proofs-of-concept/level-4-autonomy-starts-with-showing-the-value · Catalyst C25.5.862: https://www.tmforum.org/catalysts/projects/C25.5.862/make-anl4-real |
| **DNB Malaysia + Ericsson** world-first L4 service-assurance validation | TelecomTV: https://www.telecomtv.com/content/network-automation/dnb-and-ericsson-secure-tm-forum-s-world-first-validation-of-level-4-autonomy-for-5g-service-assurance-54093/ |
| **e&** L4/L5 blueprint / MoU | https://www.eand.com/en/news/28-oct-24-eand-international-huawei-ericsson-nokia-intel-collabo.html · TM Forum 19 Jun 2026: https://www.tmforum.org/news-insight/newsroom/e-and-tm-forum-announce-strategic-blueprint-for-autonomous-networks-in-the-ai-era |
| **Vodafone** CIAS / Field Technician Assist / Oman Zero-Touch SOC / energy BESTT | TelcoTitans CIAS: https://www.telcotitans.com/vodafonewatch/vodafone-global-noc-goes-cloud-native-readying-for-genai/8171.article · Field: https://www.telcotitans.com/vodafonewatch/case-study-vodafone-seeing-tangible-ai-success-in-the-field/9584.article · Oman SOC **[secondary]**: https://www.telecomreview.com/articles/telecom-operators/26173-vodafone-oman-building-the-next-generation-of-cyber-defense/ · BESTT: https://www.vodafone.com/news/newsroom/technology/vodafone-trial-of-energy-saving-5g-technology-dials-up-resilience |
| **Orange** practice guide + agentic path | IG1218G Orange Practice: https://www.tmforum.org/resources/how-to-guide/orange-practice-on-autonomous-networks-v1-0-0-ig1218g/ · RCR 14 Jul 2026: https://www.rcrwireless.com/20260714/carriers/agentic-ai-orange-says |
| **Ericsson–Nokia** rApp cooperation for L4+, 1 Mar 2026 | https://www.ericsson.com/en/press-releases/2026/3/ericsson-and-nokia-strengthen-cooperation-to-accelerate-towards-autonomous-networks · https://www.nokia.com/newsroom/nokia-and-ericsson-strengthen-cooperation-to-accelerate-towards-autonomous-networks/ |
| **OpenAN** (China Mobile + Huawei under LF Networking), 30 Jun 2026 | https://www.huawei.com/en/news/2026/6/openan-project |

### 5.4 Standards cited as enablers for specific applications (complete)

| Application family | Complete standard reference |
|---|---|
| SON: ANR, PCI, MRO, MLB, CCO, self-healing | 3GPP **TS 28.313** V19.2.0 PDF (link above) |
| NWDAF analytics loops | 3GPP **TS 23.288** V19.5.0 PDF: https://www.etsi.org/deliver/etsi_TS/123200_123299/123288/19.05.00_60/ts_123288v190500p.pdf |
| Intent-driven management | 3GPP **TS 28.312**; TM Forum **TMF921** |
| AI/ML for NG-RAN (energy, load, mobility) | 3GPP **TR 37.817** archive: https://www.3gpp.org/ftp/Specs/archive/37_series/37.817/ |
| Closed-loop automation | ETSI **GS ZSM 009-1 / 009-2**; intent loops **GS ZSM 016**; digital twin **GS ZSM 018**; agents study **GR ZSM 020**: https://www.etsi.org/deliver/etsi_gr/ZSM/001_099/020/01.01.01_60/gr_zsm020v010101p.pdf |
| AI security baseline (EU Norm) | ETSI **EN 304 223** V2.1.1: https://www.etsi.org/deliver/etsi_en/304200_304299/304223/02.01.01_60/en_304223v020101p.pdf |
| Home network remote management | Broadband Forum **TR-369 (USP)** |
| Transport intent / path control | IETF **RFC 8453** ACTN; **RFC 8402 / 8986** SR/SRv6 |
| Signalling-plane security autonomy | GSMA **FS.11** (SS7), **FS.19** (Diameter), **FS.20** (GTP-C) |
| TM Forum AN practice guides (operator-specific) | **IG1218B** China Mobile; **IG1218E** AIS; **IG1218G** Orange (Orange URL above) |

---

## 6. Master bibliography (complete works cited)

### 6.1 TM Forum — primary series

1. TM Forum. **IG1218A** *Autonomous Networks Case Studies*. Version **1.0.0**. Team Approved **28 May 2021**. Production / TM Forum Approved. IPR Mode: RAND. (Source PDF: `IG1218A_Autonomous_Networks_Case_Studies_v1.0.0_4a63.pdf`.)
2. TM Forum. **IG1218** *Autonomous Networks Business Requirements and Architecture*. Version **1.1.0**, October 2020. (Cited by IG1218A §4[1]; later editions exist — prior brief cites v3.0.0, 3 May 2024.)
3. TM Forum. **IG1218F** *Autonomous Networks Framework*. v2.0.0, 14 Mar 2025.
4. TM Forum. **IG1218G** *Orange Practice on Autonomous Networks*. https://www.tmforum.org/resources/how-to-guide/orange-practice-on-autonomous-networks-v1-0-0-ig1218g/
5. TM Forum. **IG1230** *Autonomous Networks Technical Architecture*. v1.1.1, 9 Dec 2022.
6. TM Forum. **IG1251 / IG1251A / IG1251E** *Autonomous Networks Reference Architecture* (+ realisations / agent interaction).
7. TM Forum. **IG1252** *Autonomous Network Levels Evaluation Methodology*. v1.2.0, 16 Jun 2023.
8. TM Forum. **IG1256** *Autonomous Network Effectiveness Indicators*. v3.2.0, 29 May 2026.
9. TM Forum. **IG1339** *Autonomous Networks L4 High Value Scenarios*. v2.4.0, 20 Jan 2026.
10. TM Forum. **IG1401** *AN Journey Guide — Level 4 Industry Blueprint / High-Value Scenarios*. v6.0.0, 31 Oct 2024. Resource page + public PDF mirror (links in §5.1).
11. TM Forum. **GB1059 / GB15xx** ANLET questionnaires; **IG150x / IG152x** L4 solution packages. https://www.tmforum.org/oda/solutions/anl-solution-packs
12. TM Forum. **TMF921** Intent Management API.
13. TM Forum Catalysts: *AI Empowered 5G Intelligent Operations* (2020); *AI for AN* (2020); *Autonomous Networks Hyperloops* (2020); **C26.0.995** A2A-T; **C25.5.862** Make ANL4 Real; **C26.0.924** Agentic NOC; DTW Ignite 2026 awards portfolio: https://www.tmforum.org/catalysts/awards/DTW%20Ignite%202026-2026
14. TM Forum. *Autonomous Networks* whitepaper (L0–L5), May 2019 PDF (link in §5.1).
15. TM Forum / Huawei. *Autonomous Ops — China Mobile and Huawei case study* PDF, Sep 2021: https://www.tmforum.org/wp-content/uploads/2021/09/AutonomousOps_China-Mobile-and-Huawei-case-study.pdf
16. TM Forum AN Resources (ANLAV table): https://www.tmforum.org/topics/an-resources/
17. TM Forum newsroom — Innovate Asia 2025 certificates: https://www.tmforum.org/news-insight/newsroom/tm-forum-accelerates-industry-momentum-toward-autonomous-networks
18. TM Forum newsroom — AN Leadership Forum / DTW Ignite 2026: https://www.tmforum.org/news-insight/newsroom/autonomous-networks-leadership-forum-spotlights-level-4-shift

### 6.2 3GPP / ETSI / ITU-T / IETF / others

19. 3GPP TS 28.100; TR 28.909; TS 28.312; TS 28.313; TS 28.104; TS 28.105; TS 28.310; TS 28.535/536; TS 28.530/531/541/554; TS 23.288; TR 37.817; TS 37.320 — ETSI deliverable directories linked in prior brief §8 / §13.
20. ETSI GS ZSM 002, 003, 008, 009-1, 009-2, 012, 014, 016, 018; GR ZSM 009-3, 017, 019, 020; GS ENI 005; EN 304 223 — links in §5.1 / prior brief §8.3.
21. ITU-T Y.3061, Y.3062, Y.3064 — links in §5.1 / prior brief §8.4.
22. IETF RFC 8453, 8402, 8986, 8955, 9315, 8969, 8309, 8299, 8466, 8632.
23. O-RAN Alliance SMO / Non-RT RIC / Near-RT RIC; A1, E2, O1, O2, R1; AIML and NESUC specs — release blogs linked in prior brief §8.4.
24. GSMA FS.11, FS.19, FS.20.
25. Broadband Forum TR-369 (USP), TR-181, TR-398.

### 6.3 Operator / vendor primaries used for live claims

26. Telefónica PR + PDF (18 Feb 2026) — §4 table.
27. Deutsche Telekom MINDR / RAN Guardian / O-RAN Town — §5.3.
28. Verizon — §5.3.
29. T-Mobile US BusinessWire (4 May 2026) — §5.3.
30. NTT DOCOMO / AWS / SoftBank PRs — §5.3.
31. Vodafone BESTT + field/CIAS reportage — §5.3.
32. MasOrange L4 IP blog — §5.3.
33. e& MoU + TM Forum blueprint news — §5.3.
34. Huawei ADN / Dark NOC / OpenAN — https://carrier.huawei.com/en/adn and §5.3 links.
35. Ericsson / Nokia joint AN cooperation PRs — §5.3.
36. Nokia + AWS slicing with du & Orange — §4 table.
37. Capgemini / McKinsey / STL Partners analyst reports — §5.2.

---

## 7. How to cite IG1218A correctly in slides / board packs

**Recommended citation (ISO-ish):**

> TM Forum, *IG1218A Autonomous Networks Case Studies*, Version 1.0.0, Team Approved 28 May 2021 (Production / TM Forum Approved), §*section*, Case *N*, p. *page*.

**Example:**

> Fault closed-loop L1–L4 characteristics: TM Forum IG1218A v1.0.0 (28 May 2021), §2.1 Case 3 “Fault Analysis and Handling,” pp. 10–11.

**For quantified IG1218A figures, always keep the scope words from the source** (“a province,” “a carrier in China,” “one project,” “pilot community”) — do not generalise them into global guarantees.

---

## 8. Relationship to the previous deliverables

| Prior deliverable | Role | This document’s addition |
|---|---|---|
| `autonomous-networks-global-use-cases.md` | Persuasion brief: who/where/what + link library | Every major claim now has a full bibliographic line; IG1218A apps inserted as the **canonical scenario taxonomy** |
| `autonomous-networks-operator-adoption-2026.md` | Deep operator files, ANLAV, department catalogue, standards | IG1218A was previously only referenced via the IG1218 *family*; this doc cites **IG1218A cases A1–C5 exhaustively** with pages |
| User-uploaded **IG1218A PDF** | Foundational case studies (2021) | Fully extracted into §2–§3 of this file |

---

*Compiled August 2026. IG1218A page numbers refer to the PDF’s printed “Page X of Y” footers in `IG1218A_Autonomous_Networks_Case_Studies_v1.0.0_4a63.pdf`. Modern operator metrics remain as attributed in the prior briefs; re-check live ANLAV tables and press rooms before external presentation.*
