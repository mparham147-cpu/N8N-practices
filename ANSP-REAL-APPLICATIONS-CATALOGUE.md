# ANSP Real Applications Catalogue — Telecom Autonomous Networks

**Purpose.** One place that answers: *What real AN applications exist, according to the resources you sent (IG1218A, IG1553) and the ANSP programme proposed for your operator — with year, status, automation level, department, future path, and open problems.*

**Date of synthesis:** August 2026  
**ANSP meaning here:** Autonomous Network Service Provider — your Core-first RAG → assisted ops → supervised closed-loop programme (not TM Forum’s “AN Strategic Planning” product name).

**Primary sources used**

| Source | Role |
|---|---|
| TM Forum **IG1218A** *Autonomous Networks Case Studies* v1.0.0 (28 May 2021) — *your upload* | Canonical AN application catalogue A1–A6 / B1–B7 / C1–C5 |
| TM Forum **IG1553** *Practical Use Cases for Autonomous Computing Networks* v1.0.0 (28 May 2026, Alpha) — *your upload* | Cloud-native / multi-agent / energy / twin practice cases |
| ANSP programme blueprint (15 projects P01–P15) | What *you* should build, in which wave |
| TM Forum ANLAV tables + operator primaries (2024–2026) | Live production / validated evidence after IG1218A |

**How to read each application card**

| Field | Meaning |
|---|---|
| **Year** | First documented year of the case / pilot / production claim in the cited source (not “when the technology was invented”) |
| **Status** | `Catalogue/spec` · `Catalyst/PoC` · `Pilot` · `Production (operator-claimed)` · `ANLAV-validated` · `ANSP proposed` |
| **AN level** | TM Forum L0–L5 *for that scenario* (IAADE). Scenario L4 ≠ whole-company L4 |
| **Department** | Where it lands inside a telecom company / network domain |
| **ANSP map** | Which of your proposed projects (P01–P15) this application feeds |

---

## 0. Autonomy levels (shared vocabulary)

| Level | Short name | Who decides? | Typical reality in 2026 |
|---|---|---|---|
| **L0** | Manual | Human does everything | Legacy NOC pockets |
| **L1** | Assisted | Tools help; human decides | Industry floor for many domains |
| **L2** | Partial | System executes selected scripts; human still decides | Common for alarm correlation / energy scripts |
| **L3** | Conditional | System analyses & proposes; human approves | Most fault-management ANLAV scores land here (≈3.2–3.9) |
| **L4** | High | System decides & acts inside scenario bounds; human sets intent / exceptions | Proven mainly in energy, some IP fault, some assurance |
| **L5** | Full | System owns intent too, all scenarios | **Not achieved industry-wide**; aspirational |

Industry baseline (honest): average maturity still ≈ **L1.5–L2**; ~**81%** of operators aim for L4+ by **2030**; ~**100 ANLAV certificates** issued since mid-2025 for *named scenarios*, not whole networks.

---

## 1. Master map — resources you sent ↔ ANSP proposal ↔ department

| App family | From your resources | Live modern examples | Telecom department / network part | ANSP wave |
|---|---|---|---|---|
| Core intelligent O&M / RCA | IG1218A **B6**; IG1553 **2.4, 2.7, 2.8** | Telefónica Vivo 5GC; stc/AIS core ANLAV; DOCOMO agentic 5GC | **Core Network O&M** (5GC/EPC) | Wave 1 knowledge → Wave 3 agents (**P05, P11, P14**) |
| Fault analysis / NOC | IG1218A **A3, B2, B7**; IG1553 **2.1, 2.4, 2.8** | China Mobile A2A-T / Dark NOC; MTN; DT RAN Guardian; Vodafone Türkiye ANLAV | **NOC / Fault Management** (RAN, IP, Transport, Core) | **P04, P11, P14** |
| Site / cloud energy | IG1218A **A5, B3**; IG1553 **2.2** | TDC NET / Zain / AIS / Rakuten RAN energy L4; CM Henan cloud energy | **RAN Energy / DC Facilities / Core cloud** | Later closed loop (**P10, P14, P15**) |
| Wireless optim / SON | IG1218A **A4, B1** | China Telecom Guangdong RAN opt ANLAV 3.9; O-RAN rApp trials | **RAN Engineering / Optimization** | After Core pilot (**P11→P14**) |
| Change / deployment | IG1218A **A1, C3**; modern twins | Telefónica planning L4; China Telecom IP change twin; Verizon config loops | **Planning / Change / Lifecycle** | **P04 + P14** with CAB |
| HBB / complaint / home | IG1218A **B4, B5** | AIS / NBN / Telkomsel assurance L4; Telecom Argentina Wi-Fi | **CX / Fixed Access / Service Ops** | Wave 2+ |
| Vertical / slice / private line | IG1218A **C1–C5** | Nokia+AWS slicing (du, Orange); China Telecom customized 5G | **B2B / Vertical / Slice Ops** | Later waves |
| Agent governance / inference | IG1553 **2.5, 2.6** | Multi-cloud admission/policy/audit patterns | **Platform / AI Ops / Security governance** | **P09, P10, P15** |
| Knowledge copilot (your differentiator) | Proposed in ANSP blueprint | Industry still thin on cited Core RAG | **Core → NOC → SOC knowledge plane** | **P01–P08 first** |

---

## 2. Applications from IG1218A (your 2021 resource)

**Source:** TM Forum, IG1218A *Autonomous Networks Case Studies*, v1.0.0, Team Approved **28 May 2021**, Production.  
Contributors named in IG1218A include China Mobile, China Unicom, China Telecom, Huawei, Orange, NTT, BT, Ericsson, Nokia, and others.  
These cases are **industry catalogue applications** (many from 2020 Catalysts). Treat quantified figures as **case-study claims**, not global guarantees.

### 2.1 Operations efficiency — wireless & site lifecycle

#### A1 — Base station deployment
| Field | Detail |
|---|---|
| **What it does** | After survey: planning/design → config prep → install → commission → acceptance |
| **Year (source)** | Documented **2021** (cases rooted in ~2020 Catalyst practice) |
| **Status** | Catalogue / early production patterns in large Asian CSPs; modern equivalents in Telefónica capacity/planning L4 (2025–26) |
| **AN levels in source** | L1 tool-assisted → L2 auto hardware detect/config → L3 E2E self-plan/self-config/self-accept |
| **Department** | **RAN Planning / Site Lifecycle / Change** |
| **Example / detail** | Removes dialing-test dependency at L3; config data preparation becomes system-owned |
| **Future** | Twin-based acceptance; multi-vendor zero-touch site bring-up; feed 6G densification planning |
| **Open problems** | Multi-vendor acceptance criteria diverge; brownfield site data quality; safety of auto-acceptance without drive test |
| **ANSP map** | P01/P04 inventories → later Planning wave; not Wave-1 Core |

#### A2 — Network performance monitoring & planning assist
| Field | Detail |
|---|---|
| **What it does** | Forecast high-traffic / temporary demand; recommend planning actions; estimate gain |
| **Year** | 2021 catalogue |
| **Status** | Catalogue → production twins (e.g. China Mobile Fujian twin results in TM Forum L4 Journey materials, 2024) |
| **AN levels** | L1 anomaly tools → L2 3D quality + self-generated planning → L3 closed-loop monitoring & planning |
| **Department** | **Network Planning / Architecture** |
| **Future** | Continuous MDT/digital-twin planning loops; event-guarantee automation |
| **Open problems** | Forecast vs live inventory mismatch; temporary-event data ownership across marketing vs network |
| **ANSP map** | Later Planning dept expansion after P04 topology |

#### A3 — Fault analysis and handling
| Field | Detail |
|---|---|
| **What it does** | Alarm monitor → correlation/RCA → remote or site heal; at higher levels, predict & prevent |
| **Year** | 2021 catalogue; live ANLAV fault scenarios **2025–2026** |
| **Status** | **Production widely**; ANLAV typically **L3.x** (no published RAN-fault **4.0** yet) |
| **AN levels** | L1 manual thresholds → L2 auto RCA → L3 closed-loop ticket + self-heal → L4 proactive from trends |
| **Department** | **NOC** (cross-domain: RAN / Transport / IP / Core) |
| **Modern examples** | China Mobile A2A-T (hours→minutes; >90% alarm auto-diagnosis); Vodafone Türkiye transport fault ANLAV **3.6** (Jun 2026); Zain Kuwait RAN fault **3.9** |
| **Future** | Multi-agent 1+N RCA (see IG1553 §2.4); Decision handover to L4 with twin+rollback |
| **Open problems** | **Decision trust** blocks L4; cross-domain correlation; false-positive remediations; multi-vendor alarm semantics |
| **ANSP map** | **P11 NOC assist → P14 supervised agents** (Core first) |

#### A4 — Network performance improvement (optimization)
| Field | Detail |
|---|---|
| **What it does** | Monitor → RCA of QoS problems → optimize → implement → post-evaluate (CCO/MRO/MLB-class) |
| **Year** | 2021; continuous SON practice since 4G; 5G SON in 3GPP TS 28.313 |
| **Status** | Production SON + emerging ANLAV “RAN Network Optimization” (China Telecom Guangdong **3.9**, Nov 2025) |
| **AN levels** | L2 suggestions → L3 closed-loop identify/config/evaluate → L4 scenario-aware predictive adjust |
| **Department** | **RAN Optimization / Engineering** |
| **Future** | O-RAN rApp/xApp closed loops; Ericsson–Nokia R1 rApp cooperation (Mar 2026) toward L4+ |
| **Open problems** | Multi-vendor RIC maturity gap; conflicting energy vs experience loops; explainability of parameter changes |
| **ANSP map** | After Core/NOC waves |

#### A5 — Site power saving (“Zero Bit, Zero Watt”)
| Field | Detail |
|---|---|
| **What it does** | Traffic-aware carrier/channel/symbol sleep; power tracks load |
| **Year** | Claimed OPEX context in IG1218A **2021**; production L4 energy from **2024** (TDC NET+Ericsson) onward |
| **Status** | **Strongest L4 evidence class** — multiple ANLAV **4.0** (AIS, Zain Kuwait, Rakuten; TDC NET first) |
| **AN levels** | L2 tool-aided → L3 closed loop with KPI feedback → L4 real-time strategy from traffic prediction |
| **Department** | **RAN O&M / Sustainability / Energy** |
| **Key claim in IG1218A** | Site power **>20% of network OPEX** (p. 11) |
| **Modern examples** | AIS **38,321 MWh/year**; China Unicom energy on **98%** of sites; Verizon **>$200m** energy savings (operator-claimed) |
| **Future** | Intent policies co-optimising energy + CX; grid/renewable aware scheduling |
| **Open problems** | CX regression risk if sleep too aggressive; third-party space-time data quality; KEI dispute (kWh vs NPS) |
| **ANSP map** | High-value later scenario for RAN wave; KEIs in **P15** |

#### A6 — Wireless broadband (WTTx) provisioning
| Field | Detail |
|---|---|
| **What it does** | Rapid WTTx launch, post-launch evaluation, CPE install assist, fault self-diagnosis |
| **Year** | 2021 catalogue |
| **Status** | Catalogue / regional production in FWA-heavy markets |
| **AN levels** | L1 blind launch → L3 BOSS one-step + CPE + self-diagnosis → L4 multi-service balancing |
| **Department** | **Fixed Wireless / Service Fulfillment / CX** |
| **Future** | Converge with HBB assurance loops (B4/B5) |
| **Open problems** | Coverage truth vs marketing promise; CPE multi-vendor diagnostics |
| **ANSP map** | Later CX wave |

### 2.2 Operations assurance (Catalyst-rooted cases)

#### B1 — 5G wireless optimization (multi-vendor)
| Field | Detail |
|---|---|
| **What it does** | AI selection of radio feature patterns (e.g. Massive MIMO) under multi-vendor NG-RAN; OSS sets policy; domain manager optimises locally |
| **Year** | Catalyst pedigree **2020**; IG1218A **2021** |
| **Status** | Catalyst → selective production / RIC trials |
| **AN levels** | L1–L5 described; industry practice mostly L2–L3 |
| **Department** | **RAN Domain Manager / OSS Optimization** |
| **Open problems** | Multi-vendor feature parity; policy conflict across vendors |
| **ANSP map** | RAN wave after Core |

#### B2 — 4G/5G intelligent assurance
| Field | Detail |
|---|---|
| **What it does** | Incident-based ticketing instead of raw alarm flood; auto-analysis at provincial scale |
| **Year** | 2021 |
| **Status** | Production pattern in large CSPs |
| **Quantified (IG1218A)** | **>500,000** transmission alarms/day in a province; tickets **−35%** when dispatched on incidents |
| **AN levels** | L1→L4 (intent→rules + auto recovery at L4) |
| **Department** | **NOC / Service Assurance** |
| **Open problems** | Incident clustering quality; over-suppression hiding real faults |
| **ANSP map** | **P11** |

#### B3 — Data-center intelligent energy O&M
| Field | Detail |
|---|---|
| **What it does** | Digitize “dumb” DC devices (image/voice); abnormal audio; automatic inspection replacing 6–12 onsite checks/day |
| **Year** | 2021; modern CO energy (e.g. HKT **21M kWh** saved in **2023**) |
| **Status** | Production in facilities-led programmes |
| **AN levels** | L1→L5 described |
| **Department** | **DC / Central Office Facilities / Energy** |
| **Open problems** | OT/IT security boundary; false alarms from sensors |
| **ANSP map** | Facilities track parallel to Core RAG |

#### B4 — HBB complaint reduction
| Field | Detail |
|---|---|
| **What it does** | Proactive prediction, massive-fault interception, intelligent diagnosis for home broadband |
| **Year** | 2021 |
| **Status** | Production high-value scenario (ANL packs IG1503/1504) |
| **Quantified (IG1218A)** | ~**2M** users → ~**15k** complaints/month; ~**70%** needed onsite |
| **Department** | **CX / Fixed Access / Field Ops** |
| **Open problems** | Home LAN vs access demarcation; truck-roll politics |
| **ANSP map** | Wave 2+ CX |

#### B5 — Intelligent home network management
| Field | Detail |
|---|---|
| **What it does** | Make home network visible; link experience↔KPIs; remote recovery before subscriber perceives fault |
| **Year** | 2021; BBF TR-369 USP ongoing |
| **Status** | Production (e.g. Telecom Argentina Wi-Fi self-opt complaint reductions) |
| **Department** | **Home / CPE Ops / CX** |
| **Open problems** | CPE vendor diversity; privacy of in-home telemetry |
| **ANSP map** | Later CX |

#### B6 — 5G Core Network intelligent O&M  ★ ANSP Core spine
| Field | Detail |
|---|---|
| **What it does** | Log analysis, KPI anomaly, NFV cross-layer diagnosis for 5GC |
| **Year** | Documented **2021** (Huawei 5GC intelligent O&M solution context in IG1218A) |
| **Status** | Catalogue + modern Core ANLAV / agentic programmes (stc Core fault **3.6** Nov 2025; AIS Core stability **3.6**; Telefónica Vivo L4 virtualised 5GC detection/resolution claims 2026) |
| **Quantified (IG1218A)** | Exception ID accuracy **85%**; risk analysis **15 min** early; fault rate **−5%**; **30%** of CN faults tied to config changes caught early; typical diagnosis **≤15 min**; RCA time **−30%**; major-interruption **MTTR −35%** |
| **AN levels** | L1 assisted → L2 static-rule → L3 dynamic analysis → L4 intent closed-loop (limited self-heal) → L5 full predict/prevent |
| **Department** | **Core Network O&M / 5GC Engineering / NOC-Core** |
| **Future (ANSP)** | Your Wave 1 builds the **cited knowledge layer** engineers need; Wave 3 adds supervised multi-agent RCA (IG1553 1+N pattern) |
| **Open problems** | SBA mesh RCA across AMF/SMF/UPF/UDM; config-change attribution; no silent writes to NRF/UDM; vendor log dialect fragmentation |
| **ANSP map** | **P01–P08 Core RAG → P11 → P14** (highest priority) |

#### B7 — Batch 5G site OOS detect & isolate
| Field | Detail |
|---|---|
| **What it does** | Multi-vendor cross-domain alarm correlation; batch out-of-service deep analysis (wireless/IP/fiber/microwave/power) |
| **Year** | China carrier project reported in IG1218A **2021** |
| **Status** | Production project example |
| **Quantified** | AN score **1.5 → 2.8**; MTTR **−10–20%**; invalid WOs **>20%↓**; front-office efficiency **+80%** |
| **Department** | **RAN NOC / Cross-domain Fault** |
| **Open problems** | Power vs transport vs radio root-cause disambiguation; batch OOS during storms (T-Mobile Fern-style) |
| **ANSP map** | P11/P14 RAN wave |

### 2.3 Business revenue enablement

#### C1 — AN Hyperloops for Smart-X
| Field | Detail |
|---|---|
| **What it does** | E2E Business/Service/Resource closed loops across Device–Edge–Cloud for Smart City, Manufacturing, Healthcare, etc. |
| **Year** | Catalyst **2020**; IG1218A **2021** |
| **Status** | Architectural / Catalyst; partial production in vertical 5G |
| **AN levels** | L2–L5 Self-X progression across loops |
| **Department** | **B2B / Vertical Solutions / Service Design** |
| **Open problems** | Cross-loop goal conflicts; BSS–OSS intent handoff (TMF921 / 3GPP TS 28.312 still maturing in ops) |
| **ANSP map** | Post Wave-2 vertical |

#### C2 — 5G slicing for Smart Power Grid
| Field | Detail |
|---|---|
| **What it does** | Slice resource evaluation, agile deploy, SLA closed-loop for power automation / LV collection |
| **Year** | 2021 case; modern agentic slicing demos **2025–26** (Nokia+AWS with du & Orange) |
| **Status** | Pilot / early commercial pockets |
| **Department** | **Slice Ops / Enterprise / Vertical** |
| **Open problems** | E2E SLA across RAN+Transport+Core; charging/assurance linkage |
| **ANSP map** | Later enterprise wave |

#### C3 — Intelligent DC network service fulfillment
| Field | Detail |
|---|---|
| **What it does** | Intent → pre-event simulation → auto config → post-verify for finance/gov/CSP DCNs |
| **Year** | 2021 |
| **Status** | Selective production (intent-based IP/optical automation) |
| **Department** | **IP/DCN Engineering / Enterprise Provisioning** |
| **Open problems** | Multi-vendor intent translation; sim fidelity |
| **ANSP map** | Planning/Change later |

#### C4 — Private-line intelligent maintenance
| Field | Detail |
|---|---|
| **What it does** | SLA visualization, auto ticket, prediction, cross-domain closed loop for enterprise private lines |
| **Year** | China project in IG1218A **2021** |
| **Status** | Production project example |
| **Quantified** | AN **1.0→2.3**; MTTR/complaints/SLA violation **−10%**; L4 incident automation up to **90%** (source claim) |
| **Department** | **Enterprise Assurance / B2B NOC** |
| **Open problems** | Customer demarcation; claim that **57%** of private-line complaints are from interruption (scope-specific) |
| **ANSP map** | Enterprise wave |

#### C5 — China Telecom 5G customized network O&M
| Field | Detail |
|---|---|
| **What it does** | Platform with five capability centers + three intelligent engines for government/enterprise 5G |
| **Year** | Reported in IG1218A **2021** — deployed in **7** provinces for **7** customers |
| **Status** | **Named production** (China Telecom) |
| **Quantified** | Prediction accuracy **93.8%** (+30.4 pp vs rules); park **238** devices / **839.4 GB/day**; pilot community power **>20%↓**, **5M kWh/year**, **>US$1M** electricity save |
| **Department** | **Vertical 5G O&M / Enterprise** |
| **Future** | Template for private-5G ANSP expansion after public Core |
| **Open problems** | Transferability outside China Telecom stack; model drift per industry vertical |
| **ANSP map** | Later B2B |

---

## 3. Applications from IG1553 (your 2026 ACN resource)

**Source:** TM Forum IG1553 *Practical Use Cases for Autonomous Computing Networks*, v1.0.0, Team Approved **28 May 2026**, Maturity **Alpha / Pre-production**.  
These are **computing-network** practice cases (GPU clusters, cloud-native 5GC pools, multi-agent RCA, inference governance). Outcomes below are **as stated by contributors in the Alpha guide**.

### 3.1 China Unicom Shanghai — Digital twin + O&M agents (IG1553 §2.1)
| Field | Detail |
|---|---|
| **Application** | Full-lifecycle ops for ten-thousand-GPU-scale intelligent computing cluster: observability, topology, alarm governance, automated diagnosis/remediation |
| **Year** | Practice case published **2026** (operations mature enough for Alpha metrics) |
| **Status** | **Production practice** (contributor-stated); sub-volume IG1553A in draft |
| **Architecture** | Infra → Data Collection → Intelligent Engine (**Neo4j digital twin** + O&M agents with **Qwen3.5-27B**) → Business apps |
| **Baseline pain** | Topology blind spots; **>2,000** redundant alarms/day; avg resolution **120 min** |
| **Outcomes stated** | Redundant alarms **>90%↓**; MTTR **2h → <10 min**; **100%** link transparency; SLA **99.99%**; O&M labor **−60%** |
| **AN level (inferred)** | Strong L3 / approaching L4 on deterministic remediations; human still for high-risk (typical ACN pattern) |
| **Department** | **Intelligent Computing Ops / Cloud Network O&M / Platform NOC** |
| **Future** | Sub-volume IG1553A detail; twin as mandatory pre-action gate |
| **Open problems** | Twin freshness vs live fabric; LLM hallucination on remediation; GPU cluster ≠ classic RAN blast-radius models |
| **ANSP map** | **P04 topology + P11 + P14** reference pattern |

### 3.2 China Mobile Henan — Network-cloud green energy scheduling (IG1553 §2.2)
| Field | Detail |
|---|---|
| **Application** | Intent engine + AI energy scheduling for 5G core cloud resource pools (frequency scaling, VM defrag, server power on/off) |
| **Year** | Deployed **2025** on Zhengzhou node (stated); published **2026** |
| **Status** | **Production** on **6** resource pools |
| **Outcomes stated** | **512** servers intelligently powered off; CPU hibernation on **1,260** servers; **>1.5M kWh** / **>1.1M RMB** saved; single-DC saving **>20%**; labor **−80%**; nationwide potential **>30M kWh/year** |
| **AN level (inferred)** | L3–L4 energy closed loop on cloud pools (IAADE with intent policies) |
| **Department** | **Core Cloud / NFVI / Energy / Sustainability** |
| **Future** | Nationwide replication; link to RAN energy KEIs |
| **Open problems** | SLA risk if power-off too aggressive; multi-vendor NFVI; capacity headroom for sudden traffic |
| **ANSP map** | **P10 + P14 energy loop** on Core cloud after gates |

### 3.3 BUPT — Vehicular AI inference orchestration (IG1553 §2.3)
| Field | Detail |
|---|---|
| **Application** | Vehicle–RSU–Edge collaborative inference via deep reinforcement learning |
| **Year** | Published **2026** (simulation results) |
| **Status** | **Research / simulation** — not CSP production |
| **Outcomes** | Task processing cost **−33.6% to −60.8%** vs five benchmarks |
| **Department** | **Edge / Vertical (Automotive) / MEC** |
| **Future** | Field trials with operators; 6G ISAC-era relevance |
| **Open problems** | Sim-to-real gap; safety certification for vehicle loops |
| **ANSP map** | **Not Wave 1–2**; later vertical |

### 3.4 Operator & ZTE — E2E 5G cloud-network multi-agent fault handling (IG1553 §2.4) ★ P14 template
| Field | Detail |
|---|---|
| **Application** | **1+N** multi-agent E2E fault handling: Alert Denoising, Log/KPI, Digital Twin, KG RCA, Remediation, Verification |
| **Year** | Pilot metrics published **2026** |
| **Status** | **Pilot / early production** (operator & ZTE); sub-volume IG1553D draft |
| **Baseline** | TB-level alarms/logs/KPIs/day; manual troubleshooting avg **6.8 h/fault** |
| **Targets / outcomes stated** | Event trigger **<10 s**; denoising **>80%** / **<30 s**; topology correlation **<60 s**; complex localization **>95%**; misjudgment **−40%**; avg handling **−1.1 h**; deterministic scripted faults **~30 min → ≤90 s** |
| **AN level** | L2–L3 now for complex faults; L4 only where scripts+twin+verify are deterministic |
| **Department** | **Core Cloud NOC / Cross-domain Fault / AIOps** |
| **Future** | Scale to hyperscale pattern in §2.8; A2A agent protocols |
| **Open problems** | Agent coordination failures; remediation verification; tool-API blast radius; human gate design for high risk |
| **ANSP map** | **Primary reference architecture for P14** |

### 3.5 Trusted multi-cloud agent orchestration & inference governance (IG1553 §2.5)
| Field | Detail |
|---|---|
| **Application** | Admission, policy, inference routing, audit across on-prem / sovereign / private / public cloud |
| **Year** | Published **2026** |
| **Status** | Practice pattern / architecture (qualitative outcomes) |
| **Process** | Intent → Awareness → Analysis → **Decision/Approval (human for high risk)** → Execution → Validation |
| **Department** | **Platform Governance / Security / AI Platform / Compliance** |
| **Future** | Mandatory for any ANSP agent that can call tools; aligns with ETSI GR ZSM 020 & IPOE (Identity, Policy, Observability, Evidence) |
| **Open problems** | Federated trust across clouds; policy conflict; audit completeness vs latency |
| **ANSP map** | **P09 + P15** non-negotiable for agents |

### 3.6 China Unicom Beijing — Smart Middle Platform AIC / inference optimization (IG1553 §2.6)
| Field | Detail |
|---|---|
| **Application** | Inference platform for **100+** AI scenarios: vLLM/SGLang, FP8/AWQ/GPTQ, P/D decoupling, GPU pooling |
| **Year** | Published **2026** |
| **Status** | **Production platform** (contributor-stated) |
| **Outcomes** | Throughput **>3×**; compute save **15–20%**; SLA **100%**; O&M labor **>50%↓** |
| **Department** | **AI Platform / Model Serving / Cloud Ops** |
| **Future** | Shared inference fabric for ANSP RAG + agents |
| **Open problems** | Multi-tenant isolation; model version rollback; cost attribution per scenario |
| **ANSP map** | **P10** model serving |

### 3.7 China Unicom — Multi-agent RCA for internal application cloud (IG1553 §2.7)
| Field | Detail |
|---|---|
| **Application** | Cloud-native multi-agent detect → RCA → remediation assist (OpenTelemetry, VictoriaMetrics, Kafka/Flink, A2A, DeepSeek-V3, MCP tools) |
| **Year** | Published **2026** |
| **Status** | Production practice / advanced pilot; IG1553C draft |
| **Outcomes** | MTTR **−85%** to minutes; availability **99.99%**; complaints **−80%**; projected labor RMB **60–100k** + tooling **100–150k**/year |
| **Department** | **Internal IT Cloud / AppOps** (pattern transferable to telecom cloud) |
| **Open problems** | MCP tool safety; agent prompt injection; observability cost |
| **ANSP map** | **P14** observability-first pattern |

### 3.8 China Mobile — Hyperscale cloud-native network E2E fault handling (IG1553 §2.8)
| Field | Detail |
|---|---|
| **Application** | Nationwide network-cloud intelligent fault platform: feature graphs, hierarchical remediation, recovery verification, twin visualization |
| **Year** | Coverage across **16** provincial branches — mature by publication **2026** |
| **Status** | **Production at scale**; IG1553B draft |
| **Coverage** | **90** typical fault scenarios |
| **Outcomes** | **>2,000** faults auto-resolved; auto closed-loop rate **>50%**; predict **>15 min** early; **>400** hidden risks |
| **Department** | **National Core Cloud NOC / Network Cloud O&M** |
| **Future** | Raise closed-loop rate; unify with RAN/IP fault agents |
| **Open problems** | Remaining **~50%** still need humans; scenario coverage beyond the 90; cross-province model drift |
| **ANSP map** | Scale target for Core cloud after P14 gates |

### 3.9 Preview — China Mobile file-storage scheduling (IG1553 §2.9)
| Field | Detail |
|---|---|
| **Status** | **Planned for IG1553 v1.1.0** — not detailed in v1.0.0 |
| **Department** | Computing-network storage ops |
| **ANSP map** | Watch only |

---

## 4. Modern production applications (2024–2026) that prove the catalogue is real

These are **not** in IG1218A/IG1553 text, but they are the live evidence pack used in the ANSP proposal. Metrics are **operator-claimed** unless marked **ANLAV-validated**.

| Application | Operator(s) | Year / status | AN level | Department | Headline result | Primary reference |
|---|---|---|---|---|---|---|
| RAN energy efficiency | TDC NET+Ericsson; AIS; Zain Kuwait; Rakuten | Prod since **2024**; ANLAV **2025–26** | **L4.0** (validated) | RAN Energy | First L4 energy validation; AIS **38,321 MWh/yr** | [TM Forum AN Resources](https://www.tmforum.org/topics/an-resources/); [Fierce/TMF launch](https://www.fierce-network.com/newswire/tm-forum-launches-first-industry-validation-autonomous-network-progress) |
| IP fault / self-heal | China Telecom Guangdong; MasOrange | ANLAV **Nov 2025**; EU commercial claim **2025–26** | **L4.0** (CT); MasOrange L4 claim | IP / Transport NOC | CT IP fault L4 validated | AN Resources; [MasOrange](https://blog.masorange.es/) |
| Service assurance (individual) | NBN Co; Telkomsel; AIS | ANLAV **Dec 2025 – Jun 2026** | **L4.0** | Service Ops / CX | Three independent L4s | AN Resources |
| RAN / Transport / IP fault | Vodafone Türkiye; Zain; Chunghwa; Globe; Ooredoo | ANLAV **2025–26** | **L3.2–L3.9** | NOC Fault | No published RAN-fault **4.0** yet | AN Resources |
| Core fault / stability | stc; AIS | ANLAV **Nov 2025** | **L3.6** | Core O&M | Closest peer scores for your Core ANSP | AN Resources |
| Multi-domain L4 portfolio | Telefónica (12 cases) | Press **18 Feb 2026** | Scenario **L4** (claimed) | Planning, IP, Core, Change, SOC | 12 live L4 use cases; target avg 3.75 by 2028 | [Telefónica PR](https://www.telefonica.com/en/communication-room/press-room/telefonica-accelerates-transformation-autonomous-networks-reaches-12-level-4-cases/) |
| Multi-agent NOC (MINDR) | Deutsche Telekom + Google | Designed/tested; prod releases planned **2026** | Assist → supervised | RAN+Transport+Core NOC | Event mgmt hours→~1 min (RAN Guardian lineage) | [DT MINDR](https://www.telekom.com/en/media/media-information/archive/mindr-ai-agents-in-the-network-1102724) |
| Agentic 5GC design/build & maintenance | NTT DOCOMO | Commercial announcements **2026** | Assist / selective auto | Core Engineering | Complex failure response **>50%** faster; design/deploy **~−80%** | [DOCOMO](https://www.docomo.ne.jp/english/info/media_center/pr/2026/0225_01.html) |
| Closed-loop config / agent hierarchy | Verizon | Programme **2025–26** | Mixed L2–L4 claims | Cross-domain Ops | Diagnosis **5–8h → ~90s**; tens of millions auto config changes | [Verizon](https://www.verizon.com/about/news/verizon-architecting-network-autonomy) |
| Dark NOC / A2A-T multi-agent fault | China Mobile (+Huawei) | Award **2025**; Catalyst C26.0.995 | L3→L4 scenarios | NOC | Night staffing **−36%**; MTTR **−25%**; >90% alarm auto-diagnosis | [Catalyst C26.0.995](https://www.tmforum.org/catalysts/projects/C26.0.995) |
| IP change digital twin | China Telecom | Journey materials **2024–25** | L3–L4 change safety | IP Change / Architecture | **>70%** major IP failures from manual config; risk-prevention accuracy **+80%** | TMF Journey / Glass interviews |
| Fronthaul optical fault prediction | AIS → Telkomsel | Transferred via Singtel AN coach; live **2025–26** | L3 predictive | RAN Fronthaul / Fault | **>80%** accuracy; fronthaul ≈**70%** of fault tickets | Operator adoption brief §5 |
| Zero-touch SOC | Vodafone Oman | Reported **2025–26** | L2–L3 security loops | **SOC** | Containment **1h → <10 min**; analyst hours returned | Capgemini / operator reportage |
| Make AN L4 Real | Indosat Ooredoo Hutchison | Catalyst C25.5.862 / TMF Inform | Toward L4 | Cross-domain NOC | ~**40%** auto-resolve; MTTR **−15%**; ~**$2M**/yr | [TMF Inform](https://inform.tmforum.org/research-and-analysis/proofs-of-concept/level-4-autonomy-starts-with-showing-the-value) |

---

## 5. Applications *proposed for your ANSP* (what we designed for you)

These are not yet your production deployments — they are the **programme applications** mapped to real industry patterns above.

| ANSP application | Wave | Target AN level | Department | Industry anchor | Year to aim (programme) | Status |
|---|---|---|---|---|---|---|
| **Cited Core standards/vendor RAG copilot** | 1 (P05–P08) | **L1** (strong assist) | Core Engineering | Knowledge building block (IG1251 K); telecom RAG SOTA 2025–26 | Y1 | **Proposed / design-complete** |
| Expert knowledge + NE/topology spine | 1 (P03–P04) | L1 foundation for later L2+ | Core / Inventory | Every L3+ operator built topology first | Y1 | Proposed |
| Security & attack grounding (defensive) | 1 (P07) | L1 SOC assist | SOC / Security Architecture | GSMA FS.11/19/20; MoTIF | Y1 | Proposed (needs your attacks pack) |
| NOC alarm/triage assist | 2 (P11) | L1→L2 | NOC | IG1218A A3/B2; CM A2A-T | Y1–Y2 | Proposed |
| SOC investigation assist | 2 (P12) | L1 | SOC | Vodafone Oman pattern | Y2 | Proposed |
| Private corpora under ACL | 2 (P13) | L1 | All consuming depts | Orange “data democracy” lesson | Y2 | Proposed |
| Supervised multi-agent RCA (1+N) | 3 (P14) | **L2→L3** (L4 only on deterministic scripts) | Core Cloud NOC | **IG1553 §2.4** | Y2–Y3 | Proposed |
| Continuous AN governance + KEIs | 3 (P15) | Measurement of all scenarios | ANTO / Transformation | IG1252 / IG1256 / ANLAV | Ongoing | Proposed |
| Core-cloud energy loop | 3+ | L3→L4 | Core Cloud Energy | **IG1553 §2.2** | After P14 gates | Proposed optional |
| RAN energy / fault (dept expansion) | After Core | L3→L4 energy; L3 fault | RAN | ANLAV leaders | Y3+ | Proposed later |

**Non-negotiable ANSP rule (from the proposal):** no network-element write without policy, change control, twin/rollback where required, and human approval until Decision trust is earned scenario-by-scenario.

---

## 6. Future perspective (industry + your ANSP)

### 6.1 Industry trajectory (to ~2030)
1. **Scenario L4 becomes normal in energy, selected IP fault, and assurance** — already visible in ANLAV tables.  
2. **Fault management stays L3.x longer** because Decision handover is organisational, not algorithmic.  
3. **Multi-agent (1+N) + digital twin + MCP/A2A tool gates** become the default Core/cloud RCA architecture (IG1553 direction).  
4. **Cross-domain loops** replace siloed automation (GSMA 2026: siloed automation failed to deliver desired opex cuts).  
5. **Knowledge plane (RAG + telecom-tuned models)** becomes mandatory for agent grounding — your ANSP Wave 1 is aligned with where the industry is weak today (GSMA: only a minority of gen-AI deployments touch network ops).  
6. **L5 / whole-network autonomy** remains out of scope for planning horizons before 2030 for almost all brownfield CSPs.

### 6.2 Your ANSP future path
| Horizon | Focus | Autonomy |
|---|---|---|
| Near | Core cited RAG + inventories + golden-set quality | L1 |
| Mid | NOC/SOC assist + private data ACL + topology tools | L1–L2 |
| Far (gated) | 1+N supervised RCA; energy/fault closed loops with twin | L2–L3, selective L4 |
| Steady-state | ANLAV on 2–3 scenarios; replicate via playbook (P15) | Scenario portfolio, not “L4 company” |

---

## 7. Open problems (industry-wide and ANSP-specific)

### 7.1 Industry open problems
| # | Open problem | Why it matters | Evidence |
|---|---|---|---|
| 1 | **Decision trust / L3→L4 gap** | Machines can analyse; humans keep Decision | No published **RAN fault 4.0**; fault ANLAV cluster at 3.2–3.9 |
| 2 | **Data quality & inventory truth** | Autonomy caps ≈L2 if topology wrong | TMF survey: data quality **61%** “very challenging”; AT&T/BT/Verizon topology-first stories |
| 3 | **Cross-domain integration** | Real MTTR needs RAN+IP+Transport+Core | **60%** rate it very challenging |
| 4 | **Conflicting closed loops** | Energy vs CX vs capacity pull opposite ways | ETSI ZSM goal hierarchy still hard in ops |
| 5 | **Multi-vendor semantics** | Alarm/config dialects break agents | RIC multi-vendor gap; China Mobile dual-vendor fault is the exception, not the rule |
| 6 | **Agent safety & governance** | Tool-calling agents can cause outages | IG1553 §2.5; ETSI GR ZSM 020; GSMA “agentic disappointment” 2025 |
| 7 | **Digital twin fidelity** | Bad twin → confident wrong remediations | Twin is mandatory in L4 blueprints but expensive to keep live |
| 8 | **Metric honesty / KEI gaming** | Vendor slides ≠ ANLAV ≠ runtime proof | ANLAV validates *assessment rigor*, not continuous runtime behaviour |
| 9 | **Org / workflow redesign lag** | Tools without process change = “faster horses” | China Mobile restructured **31** workflows; McKinsey 18–24 month redesign lag |
| 10 | **Security of autonomy itself** | Compromised agent = scaled blast radius | Need IPOE, SEPP/signaling FW, no model→NE direct path |
| 11 | **Tables/specs grounding for LLM ops** | Telecom RAG still weak on tables/formulas | TeleTables / SEM-RAG literature; your Wave-1 risk |
| 12 | **IG1553 sub-volumes incomplete** | Several cases “to be initiated”; Alpha maturity | IG1553 §3 index |

### 7.2 Open problems for *your* ANSP programme
| # | Gap | Impact | Mitigation in proposal |
|---|---|---|---|
| 1 | Private TM Forum standards pack not yet in `incoming/` | P01 inventory incomplete | Use public IG1218/IG125x/IG1401 now; merge on receipt |
| 2 | “Document of attacks” not yet uploaded | P07 SOC corpus thin | Defensive public GSMA/3GPP set first |
| 3 | Prior AI “projects” proposal not reconciled | Risk of duplicate/conflicting roadmaps | Diff vs P01–P15 when uploaded |
| 4 | Brownfield Core multi-vendor log/MOP chaos | Caps RCA quality | P02 discovery + P03 expert notes before agents |
| 5 | Temptation to jump to agents before faithfulness gates | Ungrounded remediations | P08 blocks Wave 2/3 |
| 6 | No NE write policy culture yet | Political & safety risk | Explicit CAB + human gate until P14 Phase B |
| 7 | KEIs not chosen | Cannot prove value | Pick 3 now: Core assisted-MTTR, citation rate, steward SLA |

---

## 8. Department cheat-sheet (who owns which application)

| Department / network part | Priority applications | Best source IDs | Realistic 2026 level |
|---|---|---|---|
| **Core Network (5GC/EPC)** | Intelligent O&M, config-risk, cloud-pool energy, multi-agent RCA | IG1218A **B6**; IG1553 **2.2, 2.4, 2.8** | L1–L3 (assist→conditional); selective L4 detection |
| **NOC (cross-domain)** | Fault analysis, assurance, batch OOS, Dark NOC | **A3, B2, B7**; IG1553 **2.1, 2.4** | L2–L3.x |
| **RAN** | Energy, optimization, OOS, fronthaul predict | **A4, A5, B1, B7** | Energy **L4** possible; fault **L3.x** |
| **IP / Transport** | Fault, quality, change twin | ANLAV GB1523D/E; CT twin | Fault up to **L4** in leaders |
| **Planning / Change** | Site deployment, performance planning, intent fulfillment | **A1, A2, C3** | Telefónica-class L4 in planning pockets |
| **CX / Fixed / HBB** | Complaint, home network, assurance | **B4, B5**; GB1503/1504 | L3–L4 assurance in leaders |
| **Enterprise / Vertical** | Slicing, private line, customized 5G, Smart-X | **C1–C5** | Mostly L2–L3; pilots L4 |
| **SOC / Security** | Signaling autonomy, agent governance, investigation assist | IG1553 **2.5**; GSMA FS.*; ANSP P07/P12 | L1–L3 (category-1 signaling blocks are the true L4-ish safety loop) |
| **AI Platform / Cloud** | Inference optimization, twin+agents | IG1553 **2.1, 2.6** | Platform L3 ops |
| **ANSP Knowledge Plane (your build)** | Cited RAG, memory trilogy, ACL | Proposed P01–P08 | Start **L1** |

---

## 9. How to use this in a board / CTO conversation

1. **Start from your uploads:** IG1218A proves the *application menu* since 2021; IG1553 proves the *2026 agent/twin/cloud* shape.  
2. **Show ANLAV table:** peers are certified on named scenarios — energy L4 is real; fault L4 is not yet for RAN.  
3. **Position ANSP:** Wave 1 = knowledge & trust (what agents will stand on); Wave 3 = IG1553 §2.4-style supervised RCA — not “autopilot the network.”  
4. **Name open problems yourself** (§7) — credibility beats hype (Orange missed public L4-by-2025; GSMA noted agentic disappointment).  
5. **Pick 2–3 scenarios** for your company: recommend **Core O&M (B6)** + later **fault (A3)** + optional **core-cloud energy (IG1553 2.2)** / **RAN energy (A5)**.

---

## 10. Companion files

| File | Content |
|---|---|
| `ANSP-COMPLETE-FINAL-ANSWER.md` | Full programme (architecture, 15 projects, memory, security) |
| `autonomous-networks-use-cases-complete-references.md` | Claim-by-claim IG1218A bibliography |
| `ig1553-acn-use-cases-complete-references.md` | Claim-by-claim IG1553 bibliography |
| `autonomous-networks-operator-adoption-2026.md` | Deep operator case files + ANLAV scoreboard |
| `telecom-rag-agentic-ai-reference-architectures-2026.md` | Knowledge-layer SOTA for ANSP Wave 1 |

---

*Compiled August 2026 from your uploaded TM Forum IG1218A & IG1553 materials, the ANSP 15-project proposal, and publicly documented operator / ANLAV evidence. Re-check live TM Forum AN Resources before external presentation of scores.*
