# Autonomous Networks in Telecom: Who Is Actually Running Them, In Which Department, and What It Delivered

**Purpose of this document.** It is a sourced, operator-by-operator evidence base you can put in front of a CTO, a CTIO, a head of Core, a head of RAN, a head of Transport, a NOC/SOC director or a CFO to answer the only three questions that matter to them:

1. *Is anybody real actually doing this, or is it a slide?*
2. *In my department specifically — design, architecture, dynamic change, troubleshooting, fault management, energy, security — what exactly did they automate?*
3. *What did it measurably deliver, and who verified it?*

**Research date: August 2026.** Every claim carries a link. Numbers are labelled as **operator-reported**, **vendor-claimed**, or **independently validated**. Where a source is a trade blog or secondary reporting rather than a primary document, it is marked **[secondary]**. Where I could not confirm a widely repeated claim, it is in the "Not verified" section at the end rather than in the tables.

**The single most persuasive artefact in this document** is [§2, the TM Forum ANLAV validation table](#2-the-independent-scoreboard-tm-forums-anlav-validation-table) — the list of named operators whose autonomy claims have been independently audited by a neutral industry body, with the domain, the scenario, the score and the date. When an operator says "nobody has really done this," that table is the answer.

---

## Contents

- [1. The framework every operator is measured against](#1-the-framework-every-operator-is-measured-against)
- [2. The independent scoreboard: TM Forum's ANLAV validation table](#2-the-independent-scoreboard-tm-forums-anlav-validation-table)
- [3. Certificate rounds: exactly who has been awarded what, and when](#3-certificate-rounds-exactly-who-has-been-awarded-what-and-when)
- [4. Where the industry actually is (the honest baseline)](#4-where-the-industry-actually-is-the-honest-baseline)
- [5. Operator case files](#5-operator-case-files)
- [6. Use-case catalogue by department](#6-use-case-catalogue-by-department)
- [7. Vendor platforms and their named operator deployments](#7-vendor-platforms-and-their-named-operator-deployments)
- [8. Standards, specifications and open source you can cite](#8-standards-specifications-and-open-source-you-can-cite)
- [9. The business case: numbers you can quote](#9-the-business-case-numbers-you-can-quote)
- [10. Objections you will hear, and how leading operators answered them](#10-objections-you-will-hear-and-how-leading-operators-answered-them)
- [11. A concrete adoption plan](#11-a-concrete-adoption-plan)
- [12. Not verified / treat with caution](#12-not-verified--treat-with-caution)
- [13. Link index](#13-link-index)

---

## 1. The framework every operator is measured against

Almost every credible autonomous-network claim in the industry is expressed in **TM Forum Autonomous Network Levels (AN Levels), L0 to L5**. If you are trying to persuade an operator, use this vocabulary — it is the one their peers, their vendors and their board deck already use.

### 1.1 The levels and the cognitive handover

TM Forum scores five cognitive activities, abbreviated **IAADE**: **I**ntent/experience, **A**wareness, **A**nalysis, **D**ecision, **E**xecution. A level is set by which actor performs each activity — person (P) or system (S).

| Level | Awareness | Analysis | Decision | Intent | Execution | Applicability |
|---|---|---|---|---|---|---|
| **L0** Manual O&M | P | P | P | P | P | — |
| **L1** Assisted O&M | P/S | P | P | P | P/S | Select tasks |
| **L2** Partial autonomy | P/S | P/S | P | P | S | Select scenarios |
| **L3** Conditional autonomy | S | P/S | P/S | P | S | Select scenarios |
| **L4** High autonomy | S | S | S | P/S | S | Select scenarios |
| **L5** Full autonomy | S | S | S | S | S | All scenarios |

Source: TM Forum methodology as summarised in [MapYourTech's analysis of Level 4 barriers](https://mapyourtech.com/challenges-in-achieving-tm-forum-level-4-and-above-autonomous-networks/) **[secondary]**, consistent with the [TM Forum Autonomous Networks Mission page](https://www.tmforum.org/missions/autonomous-networks) and [IG1252 Autonomous Network Levels Evaluation Methodology v1.2.0](https://www.tmforum.org/topics/an-resources/).

**The four points that matter most in an operator conversation:**

1. **A level is scored per scenario, not per network.** A scenario is *one operation flow on one network domain* — for example "fault management on the RAN," "quality optimisation on the IP network," "energy-efficiency optimisation on the RAN." An operator can legitimately be L4 in RAN energy and L1 in customer care at the same time. Anybody claiming "we are a Level 4 network" is either misusing the term or describing one scenario.
2. **L3 → L4 is the automation-to-autonomy boundary.** At L3 the machine analyses and proposes but a human approves. At L4 the machine decides and acts; the human supplies intent and handles exceptions. TM Forum states the L4 target for fault management explicitly: **end-to-end automation of NOC operations in high-value scenarios, and at most one engineer site visit** ([AN Level 4 Industry Blueprint, Nov 2024](https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf)).
3. **The score is gated by the weakest dimension.** A scenario with L4-grade Awareness, Analysis and Execution still certifies L3 if a human retains the Decision. In practice **Decision is almost always the lagging dimension, and the blocker is trust, not capability** — nobody wants an unreviewed change on a revenue-bearing cluster. That is an organisational decision, not an algorithmic one, and it is exactly the conversation you need to have with each department head.
4. **The scenario portfolio is finite and published.** TM Forum identified **55 scenarios initially, since expanded by another 20–30, of which 22 are designated high-value** — IP-domain fault management, transport fault management, RAN energy efficiency, complaint handling and so on ([George Glass, CTO TM Forum, interviewed by RCR Wireless, 19 May 2026](https://www.rcrwireless.com/20260519/carriers/road-to-level-4-point-solutions-wall-to-wall-autonomy-tm-forum)). You are not inventing a roadmap; you are picking from a peer-reviewed menu.

### 1.2 The measurement machinery: ANLET, ANLAV, KEIs

| Instrument | What it is |
|---|---|
| **ANLET** — AN Level Evaluation Tool | The self-assessment instrument. A series of spreadsheet questionnaires, one per scenario, published as the **GB1059 / GB15xx** document series. Weighted task-by-task scoring. |
| **ANLAV** — AN Level Assessment Validation | TM Forum's **independent audit** that the operator applied ANLET correctly and that the evidence substantiates the score. This is the "rubber stamp" — the thing that makes a claim citable. Launched at DTW Ignite, June 2025. |
| **KEI / KBI / KCI** | Key Effectiveness / Business / Capability Indicators — the value-measurement layer, defined in **IG1256 Autonomous Network Effectiveness Indicators v3.2.0** (approved 29 May 2026). |
| **AN Levels Skill Path** | Professional certification for evaluators. Only certified evaluators may submit for ANLAV. |

Important caveat that you should state honestly rather than have thrown at you: TM Forum itself notes that **"the validation does not certify that the network actually performs at the level claimed, which would require more detailed investigation and testing"** ([AN Resources](https://www.tmforum.org/topics/an-resources/)). ANLAV validates the rigour of the assessment, not the network's runtime behaviour.

### 1.3 The published ANLAV scenario catalogue

This is effectively the industry's agreed list of "things worth automating first," and it maps cleanly onto operator departments. Prices are TM Forum's introductory list prices, useful because they tell you which scenarios the Forum considers most complex.

| Code | Scenario | Department it lands in | List price |
|---|---|---|---|
| GB1503A | Service Assurance — Individual Services | Service Operations Center | $5,695 |
| GB1503B | Home Broadband Service Assurance | Fixed access / SOC | $4,960 |
| GB1504A | Individual Services Complaint Handling | Customer care ↔ NOC | $5,695 |
| GB1504B | Home Broadband Complaint Handling | Customer care ↔ fixed access | $5,695 |
| GB1505A | Individual Service Fault Management | Service Operations Center | $4,960 |
| GB1521E | IP Network Planning | Planning / design / architecture | $4,960 |
| GB1523A | **RAN Fault Management** | RAN O&M | $7,760 |
| GB1523B | **Core Network Fault Management** | Core O&M | $7,760 |
| GB1523D | **Transport Network Fault Management** | Transport O&M | $7,760 |
| GB1523E | **IP Network Fault Management** | IP O&M | $7,760 |
| GB1524A | **Wireless Network Change Management** | RAN change / MOP execution | $7,760 |
| GB1524B | **Core Network Change Management** | Core change / MOP execution | $5,695 |
| GB1525E | IP Network Quality Optimization | IP engineering | $5,695 |
| GB1526A | RAN Energy Efficiency Optimization | RAN / sustainability | $5,695 |

Source: [TM Forum AN solution packs](https://www.tmforum.org/oda/solutions/anl-solution-packs).

Matching **solution packs** (IG15xx series) exist for most of these — they contain the scenario description, L4 objectives, effectiveness metrics, reference architecture and interaction processes, so a department head does not start from a blank page:

- **IG1503A/B/D** — service assurance for individual services, home broadband, and enterprise private line
- **IG1504A** — individual service complaint handling
- **IG1521C** — fixed access network planning and design
- **IG1523A/B/D/E** — fault management for wireless / core / transport / IP
- **IG1525E** — IP network quality optimisation
- **IG1526A** — wireless energy efficiency optimisation

---

## 2. The independent scoreboard: TM Forum's ANLAV validation table

This is the complete list of AN Level validations that operators have agreed to publish, taken directly from the [TM Forum AN Resources page](https://www.tmforum.org/topics/an-resources/) (retrieved 1 August 2026). TM Forum notes that many more operators have been assessed but chose not to publish.

| Operator | Country / region | Scenario (department) | **AN Level** | Tool version | Validated |
|---|---|---|---|---|---|
| **Vodafone Türkiye** | Türkiye | RAN Fault Management | **3.4** | GB1523A v3.0.0 | Jun 2026 |
| **Vodafone Türkiye** | Türkiye | IP Network Fault Management | **3.4** | GB1523E v2.0.0 | Jun 2026 |
| **Vodafone Türkiye** | Türkiye | Transport Network Fault Management | **3.6** | GB1523D v2.0.0 | Jun 2026 |
| **Zain Kuwait** | Kuwait | RAN Fault Management | **3.9** | GB1523A v3.0.0 | Jun 2026 |
| **Zain Kuwait** | Kuwait | RAN Energy Efficiency Optimization | **4.0** | GB1526A v1.1.0 | Jun 2026 |
| **NBN Co** | Australia | Service Assurance — Individual Services | **4.0** | GB1503A v2.0.0 | Jun 2026 |
| **Chunghwa Telecom** | Taiwan | RAN Fault Management | **3.7** | GB1059A v2.0.0 | Mar 2026 |
| **Chunghwa Telecom** | Taiwan | IP Network Quality Optimization | **3.7** | GB1059C v1.1.0 | Mar 2026 |
| **Rakuten Mobile** | Japan | RAN Energy Efficiency Optimization *(partial)* | **4.0** | GB1059H v1.0.0 alpha | Feb 2026 |
| **Telkomsel** (PT Telekomunikasi Selular) | Indonesia | Service Assurance — Individual Services | **4.0** | GB1059K v1.0.0 alpha | Feb 2026 |
| **AIS** (Advanced Info Service) | Thailand | RAN Energy Efficiency Optimization | **4.0** | GB1059H v1.0.0 alpha | Jan 2026 |
| **Entel Perú** | Peru | RAN Energy Efficiency Optimization *(partial)* | **3.4** | GB1059H v1.0.0 alpha | Jan 2026 |
| **AIS** | Thailand | Service Assurance — Individual Services | **4.0** | GB1059K v1.0.0 alpha | Dec 2025 |
| **Ooredoo Kuwait** | Kuwait | RAN Fault Management | **3.5** | GB1059A v2.0.0 | Nov 2025 |
| **Ooredoo Kuwait** | Kuwait | RAN Energy Efficiency Optimization | **3.6** | GB1059H v1.0.0 alpha | Nov 2025 |
| **China Telecom** | Guangdong, China | RAN Network Optimization | **3.9** | GB1059L v1.0.0 alpha | Nov 2025 |
| **China Telecom** | Guangdong, China | IP Network Fault Management | **4.0** | GB1059D v1.1.0 | Nov 2025 |
| **Globe Telecom** | Philippines | RAN Fault Management | **3.2** | GB1059A v2.1.0 | Nov 2025 |
| **AIS** | Thailand | Core Network Stability | **3.6** | GB1059B v2.1.0 | Nov 2025 |
| **stc** (Saudi Telecom Company) | Saudi Arabia | Core Network Fault Management | **3.6** | GB1059B v2.1.0 | Nov 2025 |

Notes carried from the source: validations marked *(partial)* used a subset of the sub-scenarios in the tool; tools marked "alpha" may change materially before general availability.

**How to read this table when persuading someone:**

- **RAN energy efficiency is the easiest genuine L4 win.** Four operators on four continents (Zain Kuwait, Rakuten Japan, AIS Thailand, Entel Peru) went for it, and three cleared 4.0. It is deterministic, measurable in kWh, low blast-radius, and the business case writes itself.
- **Fault management is where the volume is, and it lands at 3.2–3.9.** Nobody has published a 4.0 for RAN fault management yet. This is the honest state of the art, and it is a *better* argument than overclaiming: it says "your peers are at 3.5 and closing, and the gap is a governance decision about who approves a change."
- **Service assurance for individual services has three 4.0s** (NBN Co, Telkomsel, AIS) — a fixed-line wholesaler and two mobile operators. This is the Service Operations Center scenario.
- **The geographic spread kills the "this is a China-only thing" objection.** Türkiye, Kuwait, Australia, Taiwan, Japan, Indonesia, Thailand, Peru, China, Philippines, Saudi Arabia.

### 2.1 Which organisations have certified assessors

Useful when an operator asks "who could actually run this for us." TM Forum publishes the count of ANLAV Skill Path certified professionals per company (top 20, [AN Resources](https://www.tmforum.org/topics/an-resources/)):

| Rank | Organisation | Certified individuals |
|---|---|---|
| 1 | Cyient | 48 |
| 2 | Ericsson | 39 |
| 3 | Huawei | 26 |
| 4 | LG Uplus | 24 |
| 5 | Vodafone Group | 24 |
| 6 | Viettel Group | 23 |
| 7 | Persistent Systems | 26 |
| 8 | Cisco Systems | 21 |
| 9 | Verizon Communications | 18 |
| 10 | SoftBank Corp | 15 |
| 11 | China Telecom | 15 |
| 12 | ZTE | 15 |
| 13 | IBM | 14 |
| 14 | Itochu Techno Solutions | 13 |
| 15 | Nokia | 10 |
| 16 | China Unicom | 11 |
| 17 | Rakuten Mobile | 9 |
| 18 | Digitata Networks | 9 |
| 19 | SK Telecom | 10 |
| 20 | EITC (du) | 10 |

Note that **Vodafone Group, LG Uplus, Viettel, Verizon, SoftBank, China Telecom, China Unicom, Rakuten and SK Telecom have built in-house assessor capability** — that is a stronger signal of intent than a press release, because it is headcount.

---

## 3. Certificate rounds: exactly who has been awarded what, and when

ANLAV certificates are awarded in batches at TM Forum events. **Roughly 100 certificates have been awarded since the programme launched in June 2025.**

### Round 1 — DTW Ignite, Copenhagen, June 2025 (programme launch)

ANLAV went generally available, piloted by **China Mobile, China Telecom, AIS, Indosat Ooredoo Hutchison (IOH), TDC NET and Telkomsel**. At that point **30+ CSPs had completed the AN Level Evaluation**. The same event ran **25 Catalyst projects focused on autonomous networks**, three Innovation Hub demonstrations of real-world Level 4 use cases, the Autonomous Network Summit, and a Google-sponsored AN Level 4 Hackathon **featuring teams from Jio, Telefónica and Telenor**. Source: [TM Forum via Fierce Network](https://www.fierce-network.com/newswire/tm-forum-launches-first-industry-validation-autonomous-network-progress).

### Round 2 — Innovate Asia, November 2025

**35 new ANLAV certificates to 21 operator networks.** Recipients, verbatim: **AIS; China Mobile (Anhui, Fujian, Guangdong, Henan); China Telecom (Anhui, Guangdong, Guizhou, Hubei, Jiangsu, Shanghai, Zhejiang); China Unicom; DNB Malaysia; Globe Telecom; LG Uplus; MTN South Africa; Ooredoo Kuwait; stc; SoftBank; True.** Supporting suppliers: **Ericsson, Huawei, IBM, ZTE**. This brought the running total to 48 certificates. Source: [TM Forum newsroom](https://www.tmforum.org/news-insight/newsroom/tm-forum-accelerates-industry-momentum-toward-autonomous-networks).

### Round 3 — DTW Ignite, Copenhagen, 25 June 2026

**40 new ANLAV certificates to 17 CSPs.** Recipients, verbatim: **AIS; China Mobile Communications Corporation; China Telecommunications Corporation; Chunghwa Telecom; Entel Perú S.A.; Indosat Ooredoo Hutchison; LG Uplus; MasOrange; NBN Co; PT Telekomunikasi Selular (Telkomsel); Rakuten Mobile; SoftBank Corp; Telefónica Brasil S.A.; T-Mobile USA; Vodafone Türkiye; Zain Kuwait.** Supporting suppliers: **Ericsson, Huawei, IBM, Makman Technology Consulting, ZTE**. Source: [TM Forum newsroom, 25 June 2026](https://www.tmforum.org/news-insight/newsroom/autonomous-networks-leadership-forum-spotlights-level-4-shift).

**The cumulative named list of operators with at least one ANLAV certificate** (across all rounds — use this as your "who is doing it" slide):

AIS (Thailand) · Chunghwa Telecom (Taiwan) · China Mobile — Anhui, Fujian, Guangdong, Henan (China) · China Telecom — Anhui, Guangdong, Guizhou, Hubei, Jiangsu, Shanghai, Zhejiang (China) · China Unicom (China) · DNB (Malaysia) · Entel Perú (Peru) · Globe Telecom (Philippines) · Indosat Ooredoo Hutchison (Indonesia) · LG Uplus (South Korea) · MasOrange (Spain) · MTN South Africa · NBN Co (Australia) · Ooredoo Kuwait · Rakuten Mobile (Japan) · SoftBank (Japan) · stc (Saudi Arabia) · TDC NET (Denmark) · Telefónica Brasil · Telkomsel (Indonesia) · T-Mobile USA · True (Thailand) · Vodafone Türkiye · Zain Kuwait

That is **24+ operator groups across 19 countries and five continents.**

### 3.1 The Autonomous Networks Manifesto — the softer commitment signal

Separate from certification, TM Forum runs an **[Autonomous Networks Manifesto](https://www.tmforum.org/autonomous-networks-manifesto/)** that companies sign to commit to the mission. As of mid-2026 the page shows **95 signatory organisations**. TM Forum names **China Mobile, China Telecom, MTN Group, Orange, Telefónica, Vodafone, Microsoft and Accenture** among them ([AN Mission page](https://www.tmforum.org/missions/autonomous-networks)).

A practical caveat: the roster is rendered as a logo wall rather than as text, so the count is verifiable but a transcribed name list is not. If you need the full roster for a slide, screenshot the live page rather than trusting a transcription.

The level framework itself originates in TM Forum's May 2019 whitepaper, **["Autonomous Networks: Empowering Digital Transformation for the Telecoms Industry"](https://www.tmforum.org/wp-content/uploads/2019/05/22553-Autonomous-Networks-whitepaper.pdf)**, which is where the six-level scale was first published. Cite **IG1218** for the current normative definitions; cite the 2019 whitepaper only for provenance.

---

## 4. Where the industry actually is (the honest baseline)

Be honest about this. Overclaiming is the fastest way to lose a technical audience, and the honest picture is still a strong argument because it says *the window to be a leader is open right now*.

### 4.1 The averages

| Measure | Value | Source |
|---|---|---|
| Industry average AN level, all scenarios | **≈1.5 – 2.1** | [George Glass, CTO TM Forum, RCR Wireless, May 2026](https://www.rcrwireless.com/20260519/carriers/road-to-level-4-point-solutions-wall-to-wall-autonomy-tm-forum) |
| Operators at L4 overall | **≈4%** | TM Forum regional benchmark 2025–26, via [MapYourTech](https://mapyourtech.com/challenges-in-achieving-tm-forum-level-4-and-above-autonomous-networks/) **[secondary]** |
| Operators at L3 overall | **17%** | as above |
| Operators at L2 overall | **31%** | as above |
| Operators still at L0–L1 | **48%** (remainder/unspecified) | as above |
| Accenture's read: telcos still at L0/L1 | **79%** | via [MapYourTech](https://mapyourtech.com/challenges-in-achieving-tm-forum-level-4-and-above-autonomous-networks/) **[secondary]**; the pessimistic counterpoint is also noted by [Fierce Network](https://www.fierce-network.com/cloud/telcos-hit-level-4-autonomous-network-milestone-says-tm-forum) |

Both readings are true simultaneously because they measure different objects: **a validated L4 is one scenario; a maturity survey scores the whole network.**

### 4.2 The trajectory (this is the persuasion data)

From TM Forum's **"Scaling to AN Level 4 to unlock network value"** report, launched 16 June 2026, based on a survey of **80 operators worldwide / 125 individuals**:

| Finding | Value |
|---|---|
| Operators who will **increase** AN investment this year | **75%** |
| Operators expecting to reach **L4 or above by 2027** | **20%** |
| Operators targeting **L4 or above by 2030** | **81%** |

Sources: [TM Forum newsroom, 25 June 2026](https://www.tmforum.org/news-insight/newsroom/autonomous-networks-leadership-forum-spotlights-level-4-shift); [report landing page](https://inform.tmforum.org/research-and-analysis/reports/scaling-to-an-level-4-to-unlock-network-value); [Light Reading coverage](https://www.lightreading.com/network-platforms/autonomy-in-action-achieving-l4-networks-at-scale).

**The framing shift you should adopt:** TM Forum's 2026 message is explicitly that AN has moved *"from a cost-efficiency agenda to a commercial growth strategy — as operators look to monetize network quality, resilience and customer experience."* If your CFO has already heard the cost-saving pitch and was unmoved, lead with assured-outcome services and differentiated SLAs instead.

### 4.3 Where operators are actually applying generative AI

From the same TM Forum benchmark survey — useful for arguing which department to start with:

| Application area | Share of operators |
|---|---|
| Network **maintenance** | 81% |
| Network **optimisation** | 72% |
| Network **operations** | 53% |
| Network **planning** | 50% |
| **Energy saving** | 44% |
| Network **deployment** | 44% |
| Intelligent training | 31% |

### 4.4 What operators say is hard

From the same survey ([TM Forum Inform](https://inform.tmforum.org/features-and-opinion/how-telcos-worldwide-are-implementing-an)):

- **Cross-domain integration complexity is the #1 obstacle** — driven by the volume of legacy equipment across all domains.
- **44%** rated "lack of a clear end-to-end architecture or path to L4" as *very* challenging (another 44% "somewhat").
- Lower-rated but real: lack of AI/AN skills (36% very challenging), immature key technologies (33%), lack of scaled AN use cases (32%).

---

## 5. Operator case files

Ordered roughly by depth of published evidence. Each entry gives the programme, the domains touched, the specific applications, and the measured results with attribution.

### 5.1 China Mobile — the reference implementation

The largest and best-documented autonomous-network programme in the world. 31 provincial operating companies, ~1 billion mobile customers and 309 million wireline broadband customers as of June 2024 ([TM Forum AN Level 4 Industry Blueprint](https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf)). TM Forum's CTO names it as the global leader outright.

**Strategy: the "lights-out factory."** China Mobile was the first CSP to set an L4 goal at large scale in a production network. It re-mapped its full O&M panorama into **more than 100 end-to-end scenarios**, built a three-tier value-evaluation system, ranked them, and used a "pilot first, then promote" rollout. Its five measures are: value-driven scenario selection → concept and process optimisation → automation of the production pipeline → AI+ innovation (large and small models plus O&M agents) → data governance.

**Published results:**

| Period | Result | Attribution |
|---|---|---|
| 2023 | Overall **AN L3.2**; **80% reduction in major network faults**; **+20% sites maintained per person**; **3,200 person-years** of labour saved; **4 billion kWh** electricity saved; contributed to **70 AN technical standards and 15 whitepapers**; launched a **13.9-billion-parameter telecom LLM** | Operator-reported via [TM Forum AN Journey Guide, Nov 2024](https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf) |
| 2026 | AN upgraded to **L4 across 21 high-value scenarios** (service provisioning, complaint handling, fault management); **31 core workflows restructured**; **45% of manual and sequential tasks streamlined**; **efficiency in key operations +70%**; **6,000 person-years saved annually**; **>8 billion kWh/year** electricity reduction | Li Huidi, EVP, keynote "AN L4 Powering the IQ Era", reported by [Capacity](https://capacityglobal.com/news/china-mobile-evp-li-huidi-an-l4-powering-the-iq-era/) |
| 2026 | **JIUTIAN Network Large Model** driving a three-phase cross-domain closed loop (service assurance → fault repair → network restoration). Provincial pilots **serving 110 million users**; live-network verified **MTTR −25%**, **>100 person-years** annual labour saved | Operator-reported, [Capacity](https://capacityglobal.com/news/china-mobile-evp-li-huidi-an-l4-powering-the-iq-era/) |

**Per-province results — these are the numbers that persuade a sceptical head of operations:**

- **Guangdong: IP-domain MTTR reduced 50%.** **Xinjiang: core-network MTTR reduced 87%, and complaint handling reduced 65%.** Guangdong has ~300 million subscribers, Xinjiang ~330 million. Source: George Glass, CTO of TM Forum, [RCR Wireless, 19 May 2026](https://www.rcrwireless.com/20260519/carriers/road-to-level-4-point-solutions-wall-to-wall-autonomy-tm-forum). Coming from the neutral standards body rather than the operator or the vendor, this is unusually strong attribution.
- **Guangdong + Zhejiang "Dark NOC" (with Huawei):** end-to-end Autonomous Network Operation Center using a telecom foundation model, with role-based Copilots and scenario-based Agents. **30% improvement in maintenance efficiency and 30% reduction in average MTTR.** Commercially deployed across fault management and complaint handling, covering mobile bearer, wireless, core and home broadband. Won TM Forum's **2025 Excellence Award for Autonomous Networks**. Source: [Huawei, 18 June 2025](https://www.huawei.com/en/news/2025/6/DTW-dark-noc-award) (vendor-claimed, but award-corroborated).
- **Zhejiang (with Huawei ICNMaster):** complaint-handling efficiency **+64%**, monitoring and troubleshooting efficiency **+87%** ([Huawei ADN page](https://carrier.huawei.com/en/adn), vendor-claimed).
- **Fujian (with ZTE), digital-twin-based intelligent network optimisation:** labour cost **−25%**, vehicle/equipment cost **−29%**, field dispatch work orders **−34%**, network-optimisation cycle **−70%**. At 25 major traffic intersections covering 30,000 users, average speed rose **12 Mbps → 18 Mbps** and complaints per 10,000 users fell **5 → 2**. Across 15 large sporting events/concerts, monitoring-and-locating delay fell **60 minutes → 10 minutes** and guarantee cost fell **1,200 → 300 person-hours**, with zero user complaints. Source: [TM Forum AN Journey Guide](https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf).
- **Shaanxi, fixed–mobile dual-domain "intelligence brain":** unified QoE-KQI-KPI poor-experience detection, complaint prediction from service tracks, indoor coverage black-spot discovery, PON alarm deep diagnosis. Average service-perception optimisation time fell **one week → two days (≈90% efficiency gain)**; indoor vertical positioning accuracy reached **92%**. Source: same guide.

**Multi-agent phase (2026).** The **A2A-T** Catalyst — the industry's first telecom-grade multi-agent interaction protocol, aligned to TMF IG1251E — won *Outstanding Catalyst, Attendees' Choice* at DTW Ignite 2026. After **one year of commercial operation**: cross-domain fault handling **hours → minutes**, dispatch volume **−22.4%**, scheduling efficiency **+91%**, recovery time **−16.45%**, night-shift staffing **−36%** (equivalent to **>120 digital employees**), **>90% alarm auto-diagnosis**, **>90% fault-localisation accuracy**, **MTTR −25%**, and **annual OPEX savings exceeding CNY 20 million**. Source: [TM Forum Catalyst C26.0.995](https://www.tmforum.org/catalysts/projects/C26.0.995).

**Open source.** China Mobile co-founded the **OpenAN** project with Huawei under LF Networking, donating the initial Registry Center, Orchestration Center and A2A-T SDK ([Huawei, 30 June 2026](https://www.huawei.com/en/news/2026/6/openan-project)).

**Independent validation.** ANLAV certificates for **Anhui, Fujian, Guangdong and Henan** (Nov 2025) and for China Mobile Communications Corporation (Jun 2026).

**Honest caveat to volunteer before someone else does:** TM Forum's CTO notes China Mobile "has only covered eight or 10 scenarios; it's not about to run out of work." Even the leader is not L4 end-to-end.

### 5.2 China Telecom — the ROE argument

China Telecom is the operator that made the **financial** case most explicitly, which makes it the best case file for a CFO conversation.

- **Method:** it decomposed **return on equity** using DuPont analysis, derived three business-value directions (lean cost management; cloud-network quality improvement and revenue generation; efficient asset operation), broke those into six requirements and **16 indicators** — including smart electricity meter collection coverage, automatic fault identification rate, service-provisioning time, service-inspection automation rate and automatic complaint-handling rate.
- **Result: ROE rose from 6.41% (2022) to 6.93% (2023)**, alongside **savings of over 1 billion kWh of electricity annually**. Overall AN level **L3+** in 2023, with a target of **L4 in 40% of high-value scenarios**. Source: [TM Forum AN Journey Guide](https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf).

**Network LLM in maintenance (all 31 provinces).** Applied to network status awareness, emergency support, knowledge retrieval, fault classification and disposal, on-site comprehensive maintenance, work-order quality audit, wireless network optimisation and IP traffic prediction. **Average accuracy >80%**; results returned **within 10 seconds**; cross-layer fault locating improved to **minute level**; fault-neutralisation efficiency **+20%**; on-site installation/maintenance time **−50%**; automatic completion rate of complaint work orders **+10%**.

**IP network change simulation (this one is for your architecture and change-management teams).** More than **70% of major IP network failures are caused by manual configuration errors**. China Telecom built a digital-twin-based online simulation with control-plane and data-plane verification (CPV/DPV), supporting **20+ mainstream routing protocols** across multi-vendor devices, that assesses proposed changes before execution. Pilot in a prefecture-level metropolitan area network and a mobile carrier network: **accuracy of preventing network-change risk improved by more than 80% in advance**, with an **expected avoidance of over $140 million per year** if applied nationwide.

**Independent validation.** ANLAV: **IP Network Fault Management — Level 4.0** and **RAN Network Optimization — 3.9**, both Guangdong, Nov 2025. Provinces certified across rounds: Anhui, Guangdong, Guizhou, Hubei, Jiangsu, Shanghai, Zhejiang.

### 5.3 China Unicom — B2B private lines and energy at scale

- **Assessment scope:** ANL evaluations across **5 networks in 8 provinces**, focused on high-value scenarios using GenAI.
- **Complaint handling:** **1.5 million customer-complaint diagnoses per month** with an **80% one-time problem-resolution rate**.
- **Energy:** intelligent energy-saving systems cover **98% of base stations**, saving **over 40 million kWh per month**.
- **Capability platform:** an open platform aggregating **2,800 capabilities**, invoked **over 38 billion times per month**.
- **All-optical B2B private lines (Hebei):** deployed at scale over **900+ nodes across 12 cities** — the largest provincial government/enterprise private network in the group. Nationally it integrated **84 sets of vendor controllers and CPE control systems (Huawei, ZTE, FiberHome) across 31 provinces, managing more than 100,000 network elements**, with plug-and-play CPE and end-to-end automatic configuration. This is the strongest published multi-vendor orchestration reference in the industry.
- **Guangdong Unicom (with Huawei):** 21 local networks merged into one end-to-end network in the Greater Bay Area, **latency reduced from 10 ms to 6 ms** ([Huawei ADN](https://carrier.huawei.com/en/adn), vendor-claimed).

Sources: [TM Forum AN Journey Guide](https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf); ANLAV certificate Nov 2025.

### 5.4 Telefónica — the best European roadmap to copy

Telefónica's **Autonomous Network Journey (ANJ)**, launched in 2021, is the most transparent operator programme in Europe, and the only one that publishes a named list of Level 4 use cases.

**The 12 fully operational Level 4 use cases at end-2025** ([Telefónica press release, 18 February 2026](https://www.telefonica.com/en/communication-room/press-room/telefonica-accelerates-transformation-autonomous-networks-reaches-12-level-4-cases/); [PDF](https://www.telefonica.com/en/wp-content/uploads/sites/5/2026/02/pr_telefonica_autonomous_networks-.pdf)):

| # | Level 4 use case | OpCo | Department it belongs to |
|---|---|---|---|
| 1 | Autonomous creation of network capacity (**Fractal**, AI) | Vivo Brazil | Planning / capacity |
| 2 | **Digital twin for the transport network (NetOptimizer)** | O2 Germany | Transport engineering |
| 3 | Autonomous detection and resolution of weaknesses in the **IP network** | Telefónica España | IP operations |
| 4 | Autonomous detection and resolution on the **virtualised 5G Core** | Vivo Brazil | Core operations |
| 5 | Intelligent planning for customer **fibre** deployment (**Smart CAPEX**) | Telefónica España | Fixed access planning / capex |
| 6 | Intelligent planning for the **transmission network** | O2 Germany | Transport planning |
| 7 | **NetCheck** for error-free **software changes** on the IP network | Telefónica España | Change management |
| 8 | **NetCheck** for intelligent **configuration** of the IP network | Telefónica España | Configuration management |
| 9 | Autonomous creation of client **fibre capacity** (**Fractal II**) | Vivo Brazil | Fixed access capacity |
| 10 | **Operations analytics, ticketing and diagnostics** automation virtual assistant | O2 Germany | NOC / service desk |
| 11 | **In-service software upgrade of the 5G Core** | O2 Germany | Core change management |
| 12 | Intelligent **multi-domain correlation at customer level** for proactive detection of impact, anomalies and root cause in 4G/5G | O2 Germany | Service Operations Center |

Note how these map onto exactly the departments you want to persuade: planning, transport, IP, core, fixed access, change management, NOC and cross-domain assurance. This is the single best "you can do this in *your* department" slide available.

**Targets:** average autonomy level **3.75 by 2028** and **Level 4 by 2030** across Spain, Brazil and Germany, announced at the November 2025 Capital Markets Day. **Independent validation:** ANLAV certificate for **Telefónica Brasil**, June 2026.

**Reported results for specific loops** (from [tecknexus](https://tecknexus.com/telefonica-level-4-network-automation-achievements-with-ai-digital-twin/) **[secondary]**, so treat with a little caution): **70% reduction in flapping-related service impact** with manual work removed; **80% faster analyses** for planning/operations/optimisation; **40% drop in capacity issues**; **>90% reduction in sites experiencing high load with widespread customer impact**; **5% latency improvement** from virtual optimisation before rollout. O2 Telefónica's NetOptimizer reached **TM Forum Level 4 autonomy for configuration tasks in the IP and microwave domains**.

TM Forum's CTO adds a useful reality check: Telefónica's dozen L4 cases are "a series of silo projects scattered across its different operating companies" — the next discipline is stringing them together.

### 5.5 Orange — breadth across affiliates, and the governance model

Orange is the other European leader named by TM Forum. It contributed **IG1218G "Orange Practice on Autonomous Networks"** to the Forum ([published 22 December 2023](https://www.tmforum.org/resources/how-to-guide/orange-practice-on-autonomous-networks-v1-0-0-ig1218g/)).

**Live scenarios by affiliate:**

| Affiliate | Domain | Scenario | Status |
|---|---|---|---|
| **Orange Romania** | RAN | RAN fault management | High autonomy |
| **Orange Romania** | Core / service | 5G service assurance | High autonomy |
| **Orange Slovakia** | RAN | RAN energy management | High autonomy |
| **MasOrange (Spain)** | IP | IP network optimisation | **TM Forum-certified Level 4** |
| **Orange France** | RAN | Performance, capacity, provisioning | In progress |

Source: Orange interview with TM Forum, ["Orange on Autonomous Networks: AI Automation, Level 4 Results and What Comes Next"](https://www.youtube.com/watch?v=yXgKJrwZ-Mo). MasOrange also received an ANLAV certificate in June 2026.

**Orange's governance model is the most transferable part.** Philippe Ensarguet, VP cloud and software engineering, describes a deliberate maturity ladder — **assistive AI → supervised agentic AI → bounded autonomy → cross-domain orchestration** — and a "business value first" selection method: Orange runs a **high-value-scenario methodology with 20 scenarios**, and starts from "what could create the most business value at the borders of our affiliates," not from what is technically feasible. Orange applies agentic AI across **5G security operations, telco cloud operations, RAN energy optimisation, lifecycle management and incident management**. His success metric is deliberately not agent count or token spend: *"how many incidents we resolve faster... how customers experience got fewer [issues]... how operations teams are spending less time coordinating manually."* Source: [RCR Wireless, 14 July 2026](https://www.rcrwireless.com/20260714/carriers/agentic-ai-orange-says).

Orange is also a member of the **OpenAN** open-source project ([SDxCentral](https://www.sdxcentral.com/news/huawei-autonomous-networks-framework-canonized-for-telco-agent-proliferation/)) and a signatory of the TM Forum Autonomous Networks Mission manifesto.

### 5.6 Deutsche Telekom — production agentic AI in the RAN

DT is the clearest European example of **agentic AI already running in production**, as opposed to a roadmap.

- **RAN Guardian Agent** — built with Google Gemini models, **already live in production in Germany**. It monitors network behaviour during high-impact events and traffic surges, detects emerging performance issues and **autonomously initiates corrective actions**.
- **MINDR (Multi-Agentic Intelligent Network Diagnostics & Remediation)** — announced with Google Cloud for MWC 2026. A collaborative multi-agent system on Google Gemini/Vertex AI using Google's **Autonomous Network Operations framework**, intended to use the **A2A protocol** for agent coordination. It extends RAN Guardian from single-domain optimisation to **end-to-end, service-level diagnostics and controlled remediation across domains**, with explainable AI-driven actions. Designed, tested and verified by DT, with **first production releases planned for later in 2026**.

Sources: [Deutsche Telekom media release](https://www.telekom.com/en/media/media-information/archive/mindr-ai-agents-in-the-network-1102724); [DT MWC 2026 MINDR factsheet](https://mwc.telekom.com/downloads/DT_MWC2026_Factsheet_MINDR.pdf); [Google Cloud, autonomous networks at MWC 2026](https://cloud.google.com/blog/topics/telecommunications/autonomous-networks-at-mwc-2026).

### 5.7 Vodafone — validated fault management and an autonomous SOC

- **Vodafone Türkiye** holds three ANLAV validations, all in fault management and all in June 2026: **RAN fault management 3.4, IP network fault management 3.4, transport network fault management 3.6**. This is the most complete published *cross-domain* fault-management assessment by any single operator, and therefore the best template if your pitch is "start with fault management everywhere."
- **Vodafone Group has 24 ANLAV-certified assessors** — joint-fourth in the industry — which is a serious in-house capability commitment.
- Vodafone is a signatory of the [TM Forum Autonomous Networks Mission manifesto](https://www.tmforum.org/missions/autonomous-networks).
- **Vodafone Oman's Zero-Touch SOC** (cyber security, not network operations) integrates detection, investigation, containment and recovery into a fully automated AI/ML workflow. Reported: **incident resolution from about one hour to under ten minutes**, an operation that **required eight analysts now run effectively by three**, and **more than 8,000 analyst hours returned annually**. Source: [Telecom Review Middle East](https://www.telecomreview.com/articles/telecom-operators/26173-vodafone-oman-building-the-next-generation-of-cyber-defense/) — operator-sourced trade article, so **[secondary]**.

### 5.8 AIS Thailand — the "Cognitive Techco," and the best mid-size template

AIS is the most decorated non-Chinese operator in this space and the most useful template for an operator that is not the size of China Mobile. It holds **three ANLAV validations including two at 4.0**, and acts as **Autonomous Networks coach for the Singtel Group**.

| Scenario | Level | Date |
|---|---|---|
| RAN Energy Efficiency Optimization | **4.0** | Jan 2026 |
| Service Assurance — Individual Services | **4.0** | Dec 2025 |
| Core Network Stability | **3.6** | Nov 2025 |

**Architecture.** A "1+2+N" service layer (converged data platform + AI/LLM engine + N operational centres) over a resource layer AIS calls **MCAID** — Manager, Controller, Analyzer, AI inference/LLM, and Digital twin — per domain, with multi-vendor EMS/NMS integration underneath.

**Applications and results** ([TM Forum AN Journey Guide](https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf)):

- **Geo-temporal CX digital twin.** Probe data (time, location, device, behaviour, control and user plane) fused with MR, performance, alarm and configuration data. Outputs each customer problem with "4W" (who, when, where, what) and correctness/completeness scores, feeding both the call centre and the MyAIS app **and** the optimisation engine.
- **Burst-traffic handling.** Detects traffic bursts from crowd gathering (sports events, traffic jams) **in minutes** and balances load to neighbouring cells by adjusting antenna parameters — **+10% edge user experience**.
- **Minute-level cell outage detection and compensation** — **90% reduction in traffic loss** in extreme scenarios.
- **Overall: CX +10%, traffic loss −90% in extreme scenarios, network efficiency +20%**, and **>20% improvement** in fault-identification/root-cause and complaint-prediction efficiency.
- **RAN CPRI risk prevention** — AIS developed it and shared it with Telkomsel through the Singtel Group AN-coach mechanism, which significantly shortened Telkomsel's design and implementation time.
- With Huawei, AIS built a solution for **cell outage during extreme weather / power-supply faults at base stations** ([Huawei ADN](https://carrier.huawei.com/en/adn)).

AIS is also a member of **OpenAN** ([SDxCentral](https://www.sdxcentral.com/news/huawei-autonomous-networks-framework-canonized-for-telco-agent-proliferation/)).

### 5.9 MTN Group — Africa's IP + optical case

MTN implements AN under its **Ambition 2025 / PACE** strategy, and published **AN Blueprint 2.0** in 2023 establishing group-wide ANL standards and a use-case library. For transport it uses its own **CASSI** framework (converged and congestion-free, always-on, scalable, simplified, intelligent).

**The problem, stated in the operator's own numbers:** across MTN OpCos in twelve months, **more than 4,000 faults and over 3,000 fibre cuts**, with **one day to demarcate a fault and another three days to fix it**.

**The solution — SuperConnect IP+Optical, deployed in MTN South Africa** with Huawei, Cisco and Nokia under a hierarchical controller:

- **Self-monitoring:** automatic cross-layer link discovery between IP routers and optical terminals via LLDP and traffic-pattern comparison, giving 100% accurate cross-layer link data on one map. **More than 12,000 IP RAN sites and over 200 optical transport sites** visualised on real GIS topology; **more than 150 cross-layer links** automatically created and monitored.
- **Self-diagnosis — "one fault, one ticket":** alarm compression correlates IP and optical alarms, automatically identifying optical-layer SLA degradation, fibre cuts and port failures. **Fault demarcation time reduced from one day to five minutes.**
- **Self-optimising:** end-to-end cross-layer protection recommendation, shared-risk link group identification, avoidance of unnecessary protection switching and network flapping.

Source: [TM Forum AN Journey Guide](https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf). **MTN South Africa received an ANLAV certificate in November 2025.** MTN and Huawei won the *Automation Solution Award* at FutureNet MENA 2025 ([Huawei](https://carrier.huawei.com/en/adn)). MTN Group is a signatory of the TM Forum AN Mission manifesto.

### 5.10 stc (Saudi Arabia) — core network and change-management autonomy

stc set a goal of **ANL 4 in some scenarios in 2025** and holds an ANLAV validation for **Core Network Fault Management at 3.6** (Nov 2025). Its 2024–25 focus was automatic network change and AIOps ([TM Forum AN Journey Guide](https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf)):

- **Digital-twin-based cloud-network topology visualisation.** A five-layer twin (services, networks, network elements, cloudOS, hardware), dynamically refreshed, with health modelling across four dimensions (resource, communication, specification, service). Result: **consolidated from 5+ portals to 1**, and **fault-demarcation time cut from 2 hours to 15 minutes**.
- **Pipeline-based network change and deployment automation.** Automatic execution via a unified pipeline **removing 80% of manual breakpoints**, with **200+ test cases deployed in minutes**, covering both telco cloud and core network.
- **Intelligent signalling-storm simulation and emergency assistance** — modelling misconfigurations, software bugs and mass simultaneous device attach in the twin before they hit production.
- Planned for 2025: foundation models for alarm analysis, an intelligent copilot, and a complaint-handling expert.

### 5.11 Telkomsel (Indonesia) — predictive fronthaul, and a Level 4 service-assurance validation

- **ANLAV: Service Assurance — Individual Services, Level 4.0** (Feb 2026). Telkomsel was also one of the six original ANLAV pilot operators.
- **Architecture:** an **AN Level 3.5** design introducing a *Resource Engine* for single-domain autonomy plus service-level cross-domain collaboration, built on a built-in AI engine and standard southbound interfaces (PMS, YANG) with a northbound domain API to OSS.
- **CPRI fronthaul optical-link fault prediction.** Fronthaul link tickets are estimated at **~70% of total fault tickets**. Telkomsel collects wavelength, fibre length, transmission mode, temperature and inventory configuration over a rolling **15-day** window, reconstructs the fronthaul topology and predicts faults. **Accuracy above 80%**, with risk handling folded into routine troubleshooting — the rise in predicted-risk tickets essentially matches the decline in actual fault tickets. This is the cleanest published example of **shifting from reactive out-of-service fault management to proactive risk management**.
- **Massive-event self-assurance** was recognised at DTW 2023-Ignite and **deployed across 37 sites in Indonesia**.

Source: [TM Forum AN Journey Guide](https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf).

### 5.12 Chunghwa Telecom (Taiwan)

Working on closed-loop automation for specific scenarios **since 2019**. Achieved **L3** in ANL assessments for fixed and mobile broadband services, and developed an **automated fixed-broadband service rate-upgrade mechanism benefiting 1.16 million users**. ANLAV validations March 2026: **RAN Fault Management 3.7** and **IP Network Quality Optimization 3.7**. Sources: [TM Forum AN Journey Guide](https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf); [AN Resources](https://www.tmforum.org/topics/an-resources/).

### 5.13 HKT (Hong Kong) — an L4 loop in the central office, for energy

A useful case because the autonomous loop is in **facilities**, not the network elements — an easy first win that no RAN or core team has to approve.

IoT sensors feed a digital-twin/AI platform that controls computer-room air handlers against hot-aisle temperature, alongside solar panels, lithium storage, hot/cold aisle containment, free cooling, equipment re-classification to run at higher temperatures, and 10G-PON modernisation. HKT states this green network **can achieve AN Level 4 because it operates independently once the hardware and twin connections are established**. Energy-management solutions are installed in **more than 30 local central-office buildings**, and in **2023 HKT saved 21 million kWh** of electricity, against a target of cutting total energy consumption by 20% versus a 2018 baseline. Source: [TM Forum AN Journey Guide](https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf).

### 5.14 Telecom Argentina — home Wi-Fi, and the ANTO operating model

Two things to steal here.

**The operating model.** Telecom Argentina created an **Autonomous Network Transformation Office (ANTO)** running an Agile, MVP-based method: *Discovery* (domain owners pitch high-impact use cases, effort and benefit assessed, prioritised list produced) → *Design* (processes, infrastructure, operating logic, improvement KPIs, and an explicit **target level of autonomy** agreed with every domain in the closed loop) → *Development*. Committing to a **target autonomy level per use case at design time** is the practice most operators skip.

**The use case.** Home Wi-Fi complaint reduction, driven by a Wi-Fi Experience Index, executed through Telecom Argentina's **TAMBO** automation platform and **HaaS** platform with Google BigQuery: (1) non-optimal Wi-Fi channel detection and automatic channel change, (2) preventive CPE reboot on CPU/memory thresholds, (3) detection of unwanted factory resets with automatic SSID/password restore from backup. Results, measured as complaint calls where the action was applied versus not: **−9.7% (channel optimisation), −7.9% (preventive restart), −7.0% (Wi-Fi restoration)**.

Source: [TM Forum AN Journey Guide](https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf).

### 5.15 Singtel Group — how a group drives AN across OpCos

The most useful governance case for any multi-country group (and for a national operator with multiple regional divisions). Singtel's OpCos and associates include **Optus (Australia), Bharti Airtel (India/Africa), Globe Telecom (Philippines) and AIS (Thailand)**, and it also sits inside the **Bridge Alliance** (35 member operators, 1bn+ customers).

The mechanism: the **group defines the four AN Framework elements** (AN Map/process selection, ANL definitions, KEI framework, target architecture) and appoints an **AN coach** — AIS, the group's leader in incident management — who moderates each OpCo's ANL self-scores to keep them comparable, benchmarks the group, and shares reference designs. A lead OpCo pilots, then the others copy. The concrete proof: AIS's RAN CPRI risk-prevention use case was picked up by Telkomsel, which **significantly shortened its solution design and implementation time**.

Source: [TM Forum AN Journey Guide](https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf).

### 5.16 Verizon — the most aggressive Western agentic programme

- **Target:** Level 4 across all domains and use cases "in the near future," currently moving beyond L2/L3 conditional autonomy.
- **Already in production:** closed-loop automation executed **more than 70 million network configuration changes autonomously in 2025**.
- **Agentic layer:** a live hierarchy of permanent AI agents running 24/7 on the infrastructure. A master agent detects a localised anomaly and spins up specialised sub-agents to isolate the exact domain and element. **What took engineering teams hours is identified and resolved in under two minutes.** In prototype cycles on real customer-impacting issues, diagnosis that previously took **five to eight hours dropped to about 90 seconds**. The **radio component is targeted for production by end-2026**, transport and core to follow.
- **Scale of enablement:** Anthropic's Claude Code deployed to **33,000 technology-team employees**.
- **Architecture position:** Verizon states it is already **running multi-vendor AI orchestration applications simultaneously across live production platforms**, and calls O-RAN and ecosystem interoperability "non-negotiable."
- **Governance quote worth reusing verbatim** (CTO Yago Tenorio): *"Humans are the owner of the agents, setting the guardrails, scopes and framework, and most importantly, the human is the source of training the agents with skills... Autonomous network takes the human out of the execution loop."*
- Verizon has **18 ANLAV-certified assessors**.

Sources: [Verizon, "Architecting network autonomy"](https://www.verizon.com/about/news/verizon-architecting-network-autonomy); [Light Reading](https://www.lightreading.com/network-automation/verizon-unleashes-ai-agents-in-the-network-but-keeps-humans-in-the-loop); [Fierce Network](https://www.fierce-network.com/cloud/verizon-we-are-pushing-hard-toward-level-4-autonomy-critical-segments); [RCR Tech analyst piece](https://rcrtech.com/analyst-angle/verizon-cognitive-automation/).

### 5.17 T-Mobile US

- **Received an ANLAV certificate at DTW Ignite, June 2026** — the first US operator on the public list.
- **Stated vision (CTO John Saw):** *"Our vision is to build what we call an intent-based network, and part of building an intent-based network is turning the network into essentially a giant agentic AI platform where all the AI agents and every network element work together, collaboratively and adaptively, to optimize network performance."*
- **Already running:** an AI-based self-organising network. During a January 2026 winter storm T-Mobile made **on the order of 30,000 antenna adjustments** purely to keep customers connected, and used AI to **adaptively power down cell sites** according to battery constraints.

Source: [Fierce Network, MWC 2026](https://www.fierce-network.com/wireless/mwc-t-mobile-cto-talks-big-autonomous-network-ambitions).

### 5.18 Comcast and AT&T

- **Comcast:** EVP and Chief Network Officer Elad Nafshi described **200 edge compute centres capable of self-healing 77% of network events**, and AI chipsets close enough to the home to **pinpoint outside-plant faults with 99.2% precision**, with an Nvidia partnership to extend the edge platform. Source: [IEEE ComSoc Technology Blog, Network X Americas, 29 May 2026](https://techblog.comsoc.org/2026/05/29/network-x-americas-att-and-comcast-reveal-huge-ai-network-impacts-on-their-operations/) **[secondary]**.
- **AT&T:** network CTO Yigal Elbaz described using proprietary foundation models to handle the volume of daily network changes and re-prioritising uplink capacity for AI-heavy traffic. AT&T is also the anchor account for Ericsson's Intelligent Automation Platform in its Open RAN programme. Same **[secondary]** source.

### 5.19 TDC NET (Denmark) — the first independently validated Level 4

Worth naming because it is the earliest clean data point. Ericsson's **Predictive Cell Energy Management** at TDC NET, **in production since May 2024**, automates radio-access energy-efficiency optimisation by reading per-site traffic profiles and trading energy savings against measured customer experience. It took **the first validated Level 4 result under ANLAV, with full marks**. TDC NET was also one of the six ANLAV pilot operators. Sources: [MapYourTech analysis](https://mapyourtech.com/challenges-in-achieving-tm-forum-level-4-and-above-autonomous-networks/) **[secondary]**; [TM Forum via Fierce](https://www.fierce-network.com/newswire/tm-forum-launches-first-industry-validation-autonomous-network-progress).

### 5.20 e& UAE — the published L4/L5 blueprint

e& UAE and TM Forum jointly released **"The Path to Full Autonomy: e& UAE's Strategic Blueprint for Network Transformation in the AI Era"** on 19 June 2026. Its "Autonomous Network DNA" has five pillars: **cross-domain intelligence; AI-native and vendor-agnostic operations; agentic and open-source enablement; end-to-end closed-loop automation; customer-centric AI**. Four business outcomes: **O&M efficiency, customer experience, energy consumption, service delivery speed**. Target: **progressive evolution to Level 4 by 2030, with the foundation for Level 5 self-evolving networks**. Source: [TM Forum newsroom](https://www.tmforum.org/news-insight/newsroom/e-and-tm-forum-announce-strategic-blueprint-for-autonomous-networks-in-the-ai-era). Sister operator **du (EITC)** has 10 ANLAV-certified assessors and is one of the first two operators exploring Nokia/AWS agentic network slicing.

### 5.21 Gulf operators: Zain Kuwait and Ooredoo Kuwait

Two directly comparable mid-size operators in the same market, both validated — an unusually clean benchmark to show a similar-sized operator.

| | Zain Kuwait | Ooredoo Kuwait |
|---|---|---|
| RAN Fault Management | **3.9** (Jun 2026) | **3.5** (Nov 2025) |
| RAN Energy Efficiency Optimization | **4.0** (Jun 2026) | **3.6** (Nov 2025) |

Source: [TM Forum AN Resources](https://www.tmforum.org/topics/an-resources/).

### 5.22 Others with published positions

| Operator | Position | Source |
|---|---|---|
| **Reliance Jio** | ANLAV certifications in progress, per TM Forum's CTO. Its ODA/Open API programme (52 Open APIs, 5G core across 110+ data centres and 100 edge sites) delivered **−30% response time to network issues, −30% opex, −15% implementation cost**; won TM Forum's 2025 Excellence Award for ODA implementation | [RCR Wireless](https://www.rcrwireless.com/20260519/carriers/road-to-level-4-point-solutions-wall-to-wall-autonomy-tm-forum); [TelecomTalk](https://telecomtalk.info/jio-achieves-30percent-cost-reduction-oda-implementation/1001417/) |
| **Telstra**, **Telenor** | Spoke at the DTW Ignite 2026 AN Leadership Forum on industry-scale AN deployment; Jio, Telefónica and Telenor fielded teams in the AN Level 4 Hackathon | [TM Forum](https://www.tmforum.org/news-insight/newsroom/autonomous-networks-leadership-forum-spotlights-level-4-shift) |
| **NBN Co** (Australia) | ANLAV **Service Assurance — Individual Services 4.0**, Jun 2026 | [AN Resources](https://www.tmforum.org/topics/an-resources/) |
| **Globe Telecom** (Philippines) | ANLAV **RAN Fault Management 3.2**, Nov 2025 | as above |
| **Entel Perú** | ANLAV **RAN Energy Efficiency 3.4 (partial)**, Jan 2026 — the first Latin American entry | as above |
| **Rakuten Mobile** (Japan) | ANLAV **RAN Energy Efficiency 4.0 (partial)**, Feb 2026; 9 certified assessors | as above |
| **SoftBank** (Japan) | ANLAV certificates Nov 2025 and Jun 2026; 15 certified assessors; anchor operator for Nvidia AI-RAN | as above; [Huawei/industry coverage] |
| **LG Uplus** (South Korea) | ANLAV certificates Nov 2025 and Jun 2026; **24 certified assessors**. With Huawei's 5G ITA solution: automatic neighbour planning and optimisation raising **coverage-optimisation efficiency fivefold**, and beam adaptation to population/traffic improving **poor-QoE user experience by 10%** | [AN Resources](https://www.tmforum.org/topics/an-resources/); [Huawei ADN](https://carrier.huawei.com/en/adn) |
| **DNB** (Malaysia), **True** (Thailand), **Indosat Ooredoo Hutchison** (Indonesia), **China Unicom** | ANLAV certificates, Nov 2025 / Jun 2026 rounds | [TM Forum](https://www.tmforum.org/news-insight/newsroom/tm-forum-accelerates-industry-momentum-toward-autonomous-networks) |
| **One NZ** | Trialling Google Cloud autonomous network agents that manage **voice core and OSS**, moving beyond monitoring to active execution — independently rerouting traffic or resetting network settings to restore call quality on detection of a drop | [Google Cloud](https://cloud.google.com/blog/topics/telecommunications/autonomous-networks-at-mwc-2026) |
| **du (UAE)** and **Orange** | First two operators exploring Nokia + AWS **agentic AI-powered intent-based 5G-Advanced network slicing** in live networks | [Nokia](https://www.nokia.com/newsroom/nokia-and-aws-showcase-industry-first-agentic-ai-powered-network-slicing-with-du-and-orange/) |
| **MasOrange** (Spain) | Pilot with Google Cloud and NetAI on **GraphML-based AIOps**; separately holds TM Forum-certified L4 for IP network optimisation | [Google Cloud](https://cloud.google.com/blog/topics/telecommunications/autonomous-networks-at-mwc-2026) |
| **Telecom Malaysia** | Co-participant with China Mobile, China Telecom and China Unicom in the **autonomous computing force network** Catalyst (intent-driven scheduling of compute + network resources), a 2024 Outstanding Catalyst award winner | [TM Forum AN Journey Guide](https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf) |
| **Viettel** | 23 ANLAV-certified assessors — third-highest of any operator, with no published validation yet | [AN Resources](https://www.tmforum.org/topics/an-resources/) |
| **SK Telecom** | 10 ANLAV-certified assessors | as above |
| **Turkcell**, **Türk Telekom** | Named repeatedly in RAN automation/SON vendor references; no public ANLAV validation found | see §12 |


The remaining case files below are the second wave of deep dives — operators whose programmes are documented in enough detail to be worth copying, and which supply the specific numbers used in §9.

### 5.23 NTT DOCOMO — the cleanest risk-partitioning logic published

DOCOMO put a **commercial agentic AI system for network maintenance** into service on **4 February 2026** (announced 25 February), analysing traffic and alarm data in real time from **more than 1 million network devices** from base stations to core, across a base of more than 91 million subscribers.

- **>50% reduction in response time for complex network failures** that previously required manual multi-engineer analysis.
- A separate workstream achieved **~80% reduction in 5G core design and deployment time** through agentic automation; DOCOMO became the first APAC telco with a commercial 5G core on a hybrid AWS/on-prem NFV environment.
- Built on Amazon Bedrock AgentCore with a **graph-modelled network digital twin** in Amazon Neptune, where the agentic system **dynamically selects graph algorithms** for root-cause analysis.
- Hard operational constraint disclosed: teams must detect an incident, identify the faulty element and restore service **within one hour**.

**The design principle worth stealing:** DOCOMO sequenced by *failure type*, not by domain. Failures with established procedures stay on deterministic, preconfigured automation; **agents were built specifically for complex failures without predefined solutions.** That is the cleanest published answer to "where do we put the AI and where do we leave the scripts."

Sources: [DOCOMO press release, 25 Feb 2026](https://www.docomo.ne.jp/english/info/media_center/pr/2026/0225_01.html); [AWS, 2 Mar 2026](https://press.aboutamazon.com/aws/2026/3/ntt-docomo-launches-commercial-5g-core-network-on-aws); technical detail in the [AWS Database Blog](https://aws.amazon.com/blogs/database/beyond-correlation-finding-root-causes-using-a-network-digital-twin-graph-and-agentic-ai/).

### 5.24 AT&T — the strongest truck-roll number in the public domain

AT&T's **End-to-End Incident Management (EEIM)** platform, described by Chief Data & AI Officer Andy Markus:

- **3.1 million unnecessary field dispatches prevented** in a year.
- **More than 12 million hours of customer downtime reduced** in a year.
- **30+ AI models** forecasting configuration issues, weather events and system failures, over **10 petabytes** of network logs, alarms, dispatch tickets and outage details that had to be reorganised first. GenAI added Q1 2022; AI agents added Q1 2025.
- **100,000 employees** have access to AT&T's generative AI tools, consuming **>27 billion tokens/day**. The **Atlas** technician app recommends repair plans in the field.
- Scale context: 145m wireless and 16m broadband customers, where a 20-minute outage triggers bill credits.

Source: [Business Insider Africa, July 2026](https://africa.businessinsider.com/news/atandt-built-an-ai-system-to-prevent-network-outages-it-reduced-customer-downtime-by/mccs858). AT&T is also a champion of two 2026 Catalysts (Robotic dog; MODaaS) and the anchor Open RAN customer for Ericsson's EIAP.

### 5.25 Deutsche Telekom — the best published example of blast-radius discipline

Extending §5.6 with the operational numbers, which are unusually specific:

- **RAN Guardian** has been live in production in Germany since **November 2025**. In its first month (Christmas markets) it **autonomously triggered more than 100 remediation actions**, cutting time to manage major network events **from hours to about one minute — a >95% improvement**. **237,000 events were identified for 2026.**
- **February 2026 Carnival:** roughly **130 events/parades** each expected to draw over 10,000 participants, served by **611 mobile sites**, all pre-checked and most monitored live. **Only 5 sites** experienced peak loads and were autonomously adjusted.
- Multi-agent design: one agent scans public sources to identify upcoming events, estimates scale and location and self-verifies; another executes measures (reallocating resources, adjusting configuration) and **documents all actions and outcomes**.
- Now scaling to the **Czech Republic and Croatia**.

**The 611-sites / 5-interventions figure is the single best published demonstration of blast-radius-limited autonomous action** — the answer to "what if it goes rogue and touches everything." Source: [Deutsche Telekom](https://www.telekom.com/en/media/media-information/archive/ai-agents-for-mobile-network-1099054) and [the MINDR release](https://www.telekom.com/en/media/media-information/archive/mindr-ai-agents-in-the-network-1102724).

### 5.26 DNB Malaysia — the world-first Level 4 validation in service assurance

Announced **17 October 2025**: DNB and Ericsson secured **TM Forum's world-first ANLAV validation of full Level 4 in Service Assurance** (individual service, throughput management). Ericsson's AI-powered **Intent-Based Operations** had been deployed in DNB's multi-operator core network since late 2023. The system uses GenAI to discover and resolve issues automatically and **leverages digital twins to test resolutions before applying them to the live network**.

DNB's own framing ties it to unit economics: "we've built a highly efficient network that delivers world-class 5G connectivity **at one of the lowest costs globally**." DNB also reports **network MTTR cut 54%**.

MTN Consulting's Arun Menon on why DNB got there first: "DNB **leapfrogged legacy operators by building autonomy into its 5G infrastructure from the start, rather than retrofitting**." Sources: [TelecomTV](https://www.telecomtv.com/content/network-automation/dnb-and-ericsson-secure-tm-forum-s-world-first-validation-of-level-4-autonomy-for-5g-service-assurance-54093/); [Light Reading](https://www.lightreading.com/network-automation/dnb-secures-level-4-automation-validation-for-5g-network); [Fierce Network](https://www.fierce-network.com/wireless/ai-driven-intent-based-automation-works-malaysia-dnbs-live-5g-network); MTTR figure via [TM Forum](https://inform.tmforum.org/features-and-opinion/how-telcos-worldwide-are-implementing-an).

### 5.27 Indosat Ooredoo Hutchison — the clearest attributed dollar value and capex case

IOH is the best mid-size template with a published P&L, from its TM Forum Catalyst ("Make ANL4 real," led by Huawei with IOH, Vodafone Türkiye, China Mobile and Telenor), reported by Luthfi Auzan, VP Head of Operations Transformation & Analytics:

- **~40% of alarms and incidents resolved without human intervention** in the live network, especially RAN and IP-RAN
- **20% improvement in NOC efficiency**; **15% MTTR reduction**
- **~US$2 million annual savings** from operational excellence
- **≥US$0.5 million retained revenue** from churn prevented by higher availability
- Separately: **33% reduction in network trouble ticketing** and **10% customer complaint reduction** via AI-based fault propagation

On capex, CEO Vikram Sinha reports capex **down 22% to IDR 9,900bn (~US$0.58bn)** while upgrading the network, with **98% capacity-planning accuracy** using AI and **~US$10 million capex saved** through AI-driven capacity planning. **This is the clearest published capex-deferral evidence in the industry.** IOH's Digital Intelligence Operations Center consolidates **110 AI use cases across 53,000+ sites**.

IOH's stated method is worth quoting to a sceptical department head: *"Use cases need to be built from the bottom up,"* always anchored on reducing negative customer impact.

Sources: [TM Forum Catalyst C25.5.862](https://www.tmforum.org/catalysts/projects/C25.5.862/make-anl4-real); [TM Forum Inform](https://inform.tmforum.org/research-and-analysis/proofs-of-concept/level-4-autonomy-starts-with-showing-the-value); [Fierce Network](https://www.fierce-network.com/wireless/indosat-using-ai-overhaul-its-operations-heres-how); benchmark figures via [TM Forum](https://inform.tmforum.org/features-and-opinion/how-telcos-worldwide-are-implementing-an). IOH also holds an ANLAV certificate and was an original ANLAV pilot operator.

### 5.28 Vodafone Group — CIAS and Field Technician Assist

Two Vodafone programmes with clean numbers, complementing the Türkiye validations in §5.7.

**Cognitive Intelligence & Automation System (CIAS)** — the Global NOC platform covering RAN, core and transmission, formulated in **2019**, migrated to Google Cloud with Celfocus:

- **90% improvement in mean time to detect** incidents
- **60 "incident journeys"** automated; **>50% automation in diagnosis and troubleshooting**
- Hundreds of network data sources, two petabytes of data
- Andy Norton: automation *"helped us break the connection"* between growing network complexity and ever-greater operational resource — **"CIAS has been a major factor in stopping a huge payroll explosion."**
- **Over 50 people in the operations team were retrained and upskilled** in data science, data engineering and agile development, and now influence the ongoing evolution of CIAS. Vodafone created a role that did not previously exist: **Head of Digital & Zero Touch Operations**.
- The migration itself was run safety-first: staggered market rollout, constant testing, deliberately elongated timeframes — and was *"silent and invisible"* to NOC teams.

**Field Technician Assist** (with Celfocus on Google Cloud, deployed October 2025 across European markets) — presents technicians with the **three best solutions** for an incident, which they evaluate and feed back on:

- **Repeated field visits reduced 18% at proof of concept → 28% at MVP → targeting 35%**
- **~10 minutes less engineer time per incident**

**That PoC → MVP → target progression is the most useful single data point in this document for setting a realistic business-case trajectory.** Sources: [TelcoTitans on CIAS](https://www.telcotitans.com/vodafonewatch/vodafone-global-noc-goes-cloud-native-readying-for-genai/8171.article); [TelcoTitans on Field Technician Assist](https://www.telcotitans.com/vodafonewatch/case-study-vodafone-seeing-tangible-ai-success-in-the-field/9584.article); [Celfocus case study](https://www.celfocus.com/case-studies/vodafone-transforming-field-services-to-boost-customer-trust).

Vodafone also pivoted structurally in 2021–22, forming the **Vodafone Europe One Tech Team** to run OSS simplification and modernisation alongside process standardisation and a true multi-market NOC model, explicitly to reduce integration points.

### 5.29 BT Group — the cost baseline that justifies the whole programme

BT has published its *problem statement* in more detail than any other operator, and its outcomes not at all. Reza Rahnama, MD Mobile Networks, at AWS re:Invent 2025:

- **Network operating costs reach up to one-fifth (≈20%) of revenue** for major operators, largely because much of the operation is manual. **This is the single most reusable number in this document for opening a CFO conversation.**
- **12,000 events per day**; **11,000 network changes per week** — "while they are successful in most cases, we want to reduce the risk of those changes"
- **4,000 KPIs monitored per tower** across **20,000 macro sites**; ~30 million provisioned mobile subscribers
- Architecture: a **Data-Driven Operations unified data layer**, Amazon Bedrock AgentCore, SageMaker for multivariate anomaly detection, Amazon Neptune for network topology graphs
- First three use cases are deliberately **diagnostic, not actuating**: multivariate anomaly detection, root cause analysis, service impact analysis
- Governance model: *"Each use case begins with agent recommendations reviewed by human operators before execution. As confidence builds through validated outcomes, the automation boundary gradually expands."*
- On people: *"we need a new skill set that includes software engineering teams and AI engineering teams operating mobile networks."*

BT's five-year AWS agreement (20 August 2025) is **explicitly aligned to TM Forum's ODA** and commits to enterprise-grade security for UK critical national infrastructure. Sources: [TelcoTitans](https://www.telcotitans.com/btwatch/bt-seeks-to-bring-self-healing-network-vision-to-life-with-a-little-help-from-aws/9974.article); [AWS/BT](https://press.aboutamazon.com/aws/2025/8/bt-group-extends-agreement-with-aws-to-deliver-smarter-faster-more-reliable-services-for-customers); [Appledore](https://appledoreresearch.com/report/bt-autonomous-networks-and-aws/). BT also champions the **Agentic I2O** and **Enterprise digital twin for ODA** Catalysts.

### 5.30 Cirion Technologies — a wholesale/transport operator's route to L4

A useful case if your audience is transport or wholesale rather than mobile. Cirion (Latin America's former Lumen business, Miami-based) moved **Grokstream's Grok AIOps from pilot to production in six months** across **105,000 km of terrestrial and subsea fibre in seven countries**:

- **90–92% alarm compression** — a NOC that once triaged 100 alerts focuses on about eight
- CTIO **Paul Choiseul** rates Cirion at **TM Forum Level 3 today, targeting Level 4** and a self-healing network
- The platform correlates telemetry from subsea cables and Metro Ethernet elements simultaneously, learning the "fingerprints" of failure modes from historical alarm data

Sources: [Fierce Network](https://www.fierce-network.com/broadband/cirion-turns-agentic-ai-optimize-its-latin-america-network); [Grokstream, 19 May 2026](https://www.grokstream.com/grokstream-selected-by-cirion).

### 5.31 Additional operator results reported through TM Forum

From TM Forum's 2025 benchmark whitepaper and CEO keynote at Innovate Asia 2025, [published 15 April 2026](https://inform.tmforum.org/features-and-opinion/how-telcos-worldwide-are-implementing-an):

| Operator | Result |
|---|---|
| **DNB (Malaysia)** | Network **MTTR cut 54%** |
| **Telstra** | **30% faster time to market** and **20% opex reduction** in 5G network slicing |
| **Telkomsel** (east Indonesia AI predictive network ops trial) | Wireless traffic loss **−12.6%**, MTTR **+6%**, customer experience index **+14.7%** |
| **Indosat Ooredoo Hutchison** | **33% reduction** in network trouble ticketing; **10%** customer complaint reduction |
| **Jazz (Pakistan)** | **40% reduction in dropped calls**; **55% of voice service incidents resolved automatically** via closed-loop zero-touch VoWiFi and VoLTE provisioning |

TM Forum's own summary of what L4 delivers in network operations centres: **more than 30% reduction in back-office O&M manpower** and **30% average MTTR reduction** for faults and customer complaints.

### 5.32 AIS Thailand — the hard energy numbers

Supplementing §5.8, because these are sustainability-disclosure grade rather than press-release grade. AIS's **AI-Enabled Network Energy Efficiency Program** deploys AI to manage base-station energy nationwide, analysing traffic load and user behaviour by location and time for automated dynamic adjustment:

- **38,321 MWh/year electricity saved**
- **19,157 tCO2e/year greenhouse gas reduction**

Alongside: renewable generation 60,106 MWh/year (30,047 tCO2e/year avoided), data-centre equipment management 876 MWh/year, group total **53,688 tCO2e reduced**, alternative energy at **13,482 sites**. **This is the best hard-kWh figure in the industry attributable to an AI energy-optimisation programme**, and it sits in a sustainability report rather than a press release. Source: [AIS Sustainability — Climate Actions](https://sustainability.ais.co.th/en/sustainability-priorities/act-on-climate/climate-actions).

AIS has also established a **Data and Artificial Intelligence Governance Policy** aligned to ethical principles and recognised technology standards — useful precedent if your compliance function asks what governance looks like. Its stated driver is worth quoting to any operator worried about headcount: *"Without increasing the size of the team, deploying autonomous systems was the only option for managing the complexity of the new 5G core"* (Boonchoung Tansuthepverawongse, Head of Network Data and OSS Management Unit, [TM Forum Inform](https://inform.tmforum.org/features-and-opinion/ai-native-networks-and-autonomous-cores-how-telecoms-is-re-architecting-the-network-for-the-ai-era)).

### 5.33 Orange — how the value is actually tracked

Supplementing §5.5 with the financial governance, which is the most transferable part of Orange's programme:

- **More than €300 million of value from data and AI generated in 2025** — defined as revenue uplift plus opex and capex gross savings — against a target of the same magnitude.
- Target of **€600 million per year by 2028**.
- **300+ AI use cases** identified; **AI training for all employees**.
- Value **"is tracked against a group-wide dashboard with country-level accountability."**
- Steve Jarrett, Chief Data & AI Officer: *"We are saving many tens of millions of euros thanks to AI in network CAPEX planning, but we're also using AI to transform how our NOC and field services operate."*
- Named leadership structure: Group CTO Laurent Leboucher, Chief Data & AI Officer Steve Jarrett, and a dedicated **AI for Networks VP (Olivier Simon)** — a role that exists solely for this.
- Olivier Simon on the data foundation: *"network performance is accessible to marketing employees as an automated data model, and customer complaint data can be referenced by network engineers. We refer to this as a **'data democracy'** of multi-domain data sharing."*

Note the honest caveat: the €300m is **all** data and AI value, not autonomous networks specifically. Sources: [Orange results presentation](https://mastermedia.dam-broadcast.com/pm_12751_454_454158-t4ajl82jj9.pdf); [Light Reading](https://www.lightreading.com/ai-machine-learning/orange-ceo-hails-ai-efficiencies-but-stresses-it-shouldn-t-replace-humans); [TM Forum](https://inform.tmforum.org/features-and-opinion/how-telcos-worldwide-are-implementing-an).

**Orange is also the industry's most useful cautionary tale.** At its February 2023 Capital Market Day, CTIO Michaël Trabbia committed publicly: *"Our ambition is to move from level one or two currently depending on the country to **level four by 2025**."* Alongside it: full recovery of a core mobile network in under an hour versus at least a week; network anomaly detection in three minutes instead of five hours; network power consumption down up to 20% ([TM Forum, Feb 2023](https://inform.tmforum.org/features-and-opinion/orange-sets-ambitious-autonomous-network-operation-goals)). **That target was missed** — TM Forum's 2026 assessment puts the industry at 1.5–2.1 with Orange among the European leaders but not at L4. Use this when someone proposes a two-year L4 target for a brownfield estate.

### 5.34 T-Mobile US — Winter Storm Fern, the resilience argument

Extending §5.17 with the detail, because this is the best available evidence for framing autonomy as a **resilience and regulatory** argument rather than a cost one. During Winter Storm Fern, 23–27 January 2026, which affected 30+ states and left over a million people without power:

- **~30,000 automated antenna adjustments in three days** by AI-based SON — tilt, coverage pattern, traffic redirection to neighbouring sites, re-optimising **every 15 minutes**
- Sites kept running for **>250,000 additional minutes** through AI-managed battery conservation and powering down spectrum layers
- **68% of impacted customers reconnected within 1 hour; 98% within 8 hours**
- ~10% of sites down in the affected geography, but only ~1% of customers impacted

John Saw, CTO: *"Many of them got their T-Mobile service back before they even got power back. That's the power of autonomous network, and we're doing more and more of that."*

Sources: [T-Mobile / BusinessWire, 4 May 2026](https://www.businesswire.com/news/home/20260504272270/en/Every-Second-Counts-T-Mobile-Advances-a-Stronger-Smarter-More-Resilient-Network-for-Americans); [Fierce Network](https://www.fierce-network.com/wireless/mwc-t-mobile-cto-talks-big-autonomous-network-ambitions).

---

## 6. Use-case catalogue by department

This is the section to hand to individual department heads. Each use case is described as a **closed loop** — what is sensed, what is decided, what is acted — because that is the only honest way to distinguish a scheduled script from autonomy. Each row names a real operator with a source.

Two framings worth adopting before you start:

- **The loop, not the model.** ETSI's [GS ZSM 009-1 *Closed-Loop Automation; Part 1: Enablers*](https://www.etsi.org/deliver/etsi_gs/ZSM/001_099/00901/01.01.01_60/gs_ZSM00901v010101p.pdf) (V1.1.1, June 2021) defines the closed loop and, in **clause 8.1, Closed Loop Governance** — how a human steers, suspends or overrides an autonomous loop via policies, rules and intents — and in **clause 8.2, Closed Loop Coordination**, including delegation and escalation between loops. **This is the most under-cited document in the field.** Most programmes stall on governance, not analytics, so put clause 8 in front of a programme team before any analytics material. Its companion [GS ZSM 009-2 *Solutions for automation of E2E service and network management use cases*](https://www.etsi.org/deliver/etsi_gs/ZSM/001_099/00902/01.01.01_60/gs_ZSM00902v010101p.pdf) (V1.1.1, June 2022) works those enablers into concrete scenario solutions, with clause 5.4 covering closed-loop governance scenarios specifically.
- **Conflicting loops are a real failure mode.** At L4 several loops run at once and can pull against each other (an energy loop and an experience loop on the same cluster). ZSM answers with a goal hierarchy — a superior loop delegates non-conflicting goals downward, a subordinate escalates upward when it cannot meet a goal. Note that TM Forum ran a whole Catalyst on this in 2026, ["Conflict management in intent-based networks — Phase II"](https://www.tmforum.org/catalysts/projects/C26.0.930), championed by **Axiata, Etisalat UAE, LG Uplus, Rogers, stc, T-Mobile USA, Telenor, Telstra and Vodafone Germany** — which tells you how seriously nine operators take the problem.

### 6.1 RAN / radio

| Use case | Closed loop | Enabling standard | Named operator evidence |
|---|---|---|---|
| **Automatic Neighbour Relation (ANR)** | Sense UE reports of unlisted PCIs → decide whether a relation is warranted → write the NRT entry and set up X2/Xn | 3GPP SON from Rel-8; consolidated for 5G in [TS 28.313 *SON for 5G networks*](https://www.etsi.org/deliver/etsi_TS/128300_128399/128313/19.02.00_60/ts_128313v190200p.pdf) | Universal. Use it as the "you already do L2 autonomy" opener, not as a differentiator |
| **PCI / RACH root-sequence conflict resolution** | Sense collision/confusion from UE reports + topology → decide reuse-distance-compliant assignment → reconfigure cells | TS 28.313 PCI configuration function | Standard C-SON at tier-1 operators |
| **Mobility Robustness Optimisation** | Sense too-early / too-late / wrong-cell handover failures and RLF reports → decide per-adjacency CIO, hysteresis and TTT → push mobility parameters | TS 28.313 MRO | Widely deployed |
| **Load balancing / traffic steering** | Sense PRB utilisation, active users, per-carrier load → decide offload targets across carriers, layers and RATs → adjust handover offsets, reselection priorities, or issue a RIC policy | TS 28.313 MLB; **O-RAN A1** (Non-RT RIC → Near-RT RIC) and **E2** | The most commonly cited rApp/xApp in operator RIC programmes. Deutsche Telekom's multi-vendor work is documented in its [O-RAN Town whitepaper](https://www.telekom.com/resource/blob/1026848/c75d63ea6a638d02cf56bcb3ebe33c0c/dl-230220-o-ran-en-data.pdf), which usefully publishes integration difficulties rather than only successes |
| **RAN energy saving (carrier / cell shutdown)** | Sense per-cell traffic, time-of-day pattern, coverage-layer availability → decide which capacity carriers can sleep without breaching a coverage/QoE guardrail → shut down and auto-wake on load | 3GPP TS 28.310 energy-efficiency management; O-RAN energy-saving rApp | **The most validated L4 scenario in the industry.** ANLAV 4.0: **Zain Kuwait, Rakuten Mobile (partial), AIS**. ANLAV 3.6: **Ooredoo Kuwait**. ANLAV 3.4 partial: **Entel Perú**. **Ericsson + TDC NET** Predictive Cell Energy Management, in production since May 2024, was the **first validated Level 4 result, with full marks**. **Orange Slovakia** runs RAN energy management at high autonomy. **China Unicom** covers **98% of base stations**, saving **>40 million kWh/month** |
| **Symbol / channel / MIMO-layer micro sleep** | Sense sub-frame scheduler occupancy → decide which symbols, RF channels or MIMO branches can be muted → deactivate sub-second at the scheduler/PA | Vendor-implemented on 3GPP Rel-16/17 lean-carrier design points | Additive to, but much smaller than, carrier shutdown |
| **Zero drive test / MDT-based coverage optimisation** | Sense UE-reported geolocated RSRP/RSRQ/SINR → decide tilt/azimuth/power changes that improve coverage without raising interference → apply via remote electrical tilt | 3GPP MDT (TS 37.320); CCO in TS 28.313 | The credible benefit is operational — replacing recurring drive-test campaigns with continuous UE-sourced data. **China Mobile Fujian's** digital-twin loop cut field dispatch work orders **34%** and vehicle/equipment cost **29%** |
| **Cell outage detection and compensation, self-healing** | Sense sudden KPI collapse or *silence* from a cell that is not alarmed as down → decide genuine outage vs. traffic anomaly → raise neighbour tilt/power to fill the hole and raise a ticket | TS 28.313 self-healing; ETSI ZSM closed loop | **AIS** achieves minute-level outage detection and compensation, cutting **traffic loss 90% in extreme scenarios**. **AIS + Huawei** built a specific loop for cell outage from base-station power faults in extreme weather. **T-Mobile US** made **~30,000 antenna adjustments** during a January 2026 winter storm. The highest-value target is the **sleeping cell** — up, alarm-free, carrying no traffic, invisible to conventional fault management |
| **Burst-traffic and major-event assurance** | Sense minute-scale traffic bursts from crowd gathering → decide load redistribution → adjust antenna parameters on burst and neighbour cells | Vendor + digital twin | **AIS**: detection in minutes, **+10% edge user experience**. **China Mobile Fujian**: 15 large events, monitoring/locating delay **60 → 10 minutes**, guarantee cost **1,200 → 300 person-hours**, zero complaints. **Telkomsel's** massive-event self-assurance deployed across **37 sites** |
| **RAN fault management** | Sense alarms, PM counters and topology → decide correlated root cause → execute remediation or dispatch one ticket | ANLAV scenario GB1523A; 3GPP TS 28.100 task list | ANLAV validated: **Zain Kuwait 3.9, Chunghwa Telecom 3.7, Ooredoo Kuwait 3.5, Vodafone Türkiye 3.4, Globe Telecom 3.2**. **Orange Romania** at high autonomy. Nobody has published a 4.0 yet |
| **AI/ML for the air interface** (CSI feedback, beam management, positioning) | Sense raw channel/beam measurements → decide via neural encoder/decoder or beam prediction from a sparse sweep → reduced-overhead CSI report or beam selection | 3GPP **Rel-18** AI/ML for the NR air interface (CSI compression, beam management, positioning), model life-cycle management in **Rel-19**, further work targeted for **Rel-20** | Standards-track and lab-stage. **The gating problem is two-sided model management** — the encoder is in the UE and the decoder in the gNB, across vendors. That is a specification and commercial problem, not an ML one. **LG Uplus + Huawei** report a shipping adjacent case: automatic neighbour planning raising coverage-optimisation efficiency **fivefold** and beam adaptation to population/traffic improving poor-QoE user experience **10%** |

**Honest read on RIC:** the gap between operators *named in RIC announcements* and operators with an rApp making unattended production changes is very wide. The defensible statement is that multi-vendor RIC is in field trials and early commercial pockets, with traffic steering and energy saving leading. The **Ericsson–Nokia mutual rApp ecosystem agreement of 1 March 2026** — Ericsson joining Nokia's SMO Marketplace and Nokia joining Ericsson's rApp Ecosystem, centred on the O-RAN **R1** interface and explicitly aimed at "Level 4 and beyond" — is the strongest signal yet that the multi-vendor problem is being taken seriously ([Ericsson](https://www.ericsson.com/en/press-releases/2026/3/ericsson-and-nokia-strengthen-cooperation-to-accelerate-towards-autonomous-networks); [Nokia](https://www.nokia.com/newsroom/nokia-and-ericsson-strengthen-cooperation-to-accelerate-towards-autonomous-networks/)).

### 6.2 Core network (5GC, IMS, EPC, packet core)

| Use case | Closed loop | Enabling standard | Named operator evidence |
|---|---|---|---|
| **NWDAF-based analytics loops** | Sense NF/OAM/UE data via the collection framework → decide an analytics output per Analytics ID → consumer NF (PCF, SMF, AMF, NSSF) changes policy, session or selection behaviour | [3GPP TS 23.288](https://www.etsi.org/deliver/etsi_TS/123200_123299/123288/19.05.00_60/ts_123288v190500p.pdf); service API and Analytics ID list in TS 29.520 | Heavily specified, lightly deployed. Realistic near-term wins are `NF_LOAD` (driving scaling) and `LOAD_LEVEL_INFORMATION` / `NETWORK_PERFORMANCE` (driving admission and policy). `ABNORMAL_BEHAVIOUR` underpins misbehaving-UE detection; `QOS_SUSTAINABILITY` makes predictive QoS for automotive feasible. Other IDs: `SERVICE_EXPERIENCE`, `UE_MOBILITY`, `UE_COMMUNICATION`, `USER_DATA_CONGESTION`, `DN_PERFORMANCE`, `DISPERSION`, `SM_CONGESTION` |
| **Core fault management** | Sense CNF, cloud and service-layer health → decide fault demarcation across five layers → execute remediation | ANLAV GB1523B | ANLAV validated: **stc 3.6** (Core Network Fault Management), **AIS 3.6** (Core Network Stability). **Telefónica Vivo Brazil** runs autonomous detection and resolution on its **virtualised 5G Core** at **Level 4** |
| **Core network change management** | Sense requested change + target state → decide the pipeline, pre-checks and rollback → execute with verification gates | ANLAV GB1524B | **stc**: unified pipeline **removing 80% of manual breakpoints**, **200+ test cases deployed in minutes**, across both telco cloud and core. **O2 Germany**: **in-service software upgrade of the 5G core** at **Level 4** |
| **Automated network slice lifecycle** | Sense slice SLA counters against the slice profile → decide scale, re-place or re-admit → modify the NSI/NSSI via the provisioning MnS | 3GPP TS 28.541 (slice NRM), TS 28.531 (provisioning), TS 28.554 (slice KPIs) | Provisioning-time collapse from weeks to minutes is well attested. Autonomous *assurance* is much less mature than autonomous *provisioning*. **du (UAE)** and **Orange** are the first two operators exploring **Nokia + AWS agentic AI-powered intent-based 5G-Advanced slicing** in live networks: the agents monitor KPIs, infer real-world context from events, timetables, incidents, traffic, maps and weather, and automatically adjust RAN policies to meet SLAs, running in chatbot, on-demand, scheduled and fully autonomous modes ([Nokia](https://www.nokia.com/newsroom/nokia-and-aws-showcase-industry-first-agentic-ai-powered-network-slicing-with-du-and-orange/)) |
| **CNF auto-scaling and self-healing** | Sense pod/NF resource and application KPIs → decide scale, reschedule or restart per policy → Kubernetes reconciliation | Kubernetes operators; ETSI NFV MANO; 3GPP TS 28.526/28.531 | Universal in cloud-native cores and no longer differentiating. This is the one autonomous loop that has become boring — which is the goal state for all the others |
| **GitOps / declarative telco cloud** | Sense drift between declared intent in Git and observed cluster state → decide a reconciliation plan → apply across many clusters and edge sites | **Linux Foundation Nephio** (Kubernetes Resource Model + package specialisation for per-site config) | Early, mostly edge/RAN-cloud. Value is managing thousands of edge clusters with per-site variation |
| **Canary / progressive rollout** | Sense golden-signal KPIs on the canary cohort → decide promote or roll back against error budgets → shift traffic share or revert | Service mesh + progressive delivery; governance per ZSM 009-2 | Rollback in seconds rather than a change window; makes frequent core releases survivable |
| **Signalling storm detection and mitigation** | Sense per-NF, per-procedure signalling rates, registration and PDU-session churn → decide genuine event (mass reattach) vs. attack vs. misbehaving device fleet → rate-limit, back off by cause, or isolate | 3GPP NF overload control; NWDAF `ABNORMAL_BEHAVIOUR`; SCP/SEPP policy | **stc** is building **digital-twin-based signalling-storm simulation** so the response can be validated before it is needed. Note the dominant real-world trigger is device-fleet firmware behaviour and post-outage reattach avalanches, not attacks |
| **VoLTE / VoNR quality loops** | Sense per-call MOS estimates, SIP failure codes, RTP jitter/loss correlated across IMS and RAN → decide the causal domain (radio / transport / IMS / interconnect) → adjust codec policy, bearer QoS, or route around a failing peer | IMS KPIs; 3GPP TS 32.xxx PM; NWDAF `SERVICE_EXPERIENCE` | Typically L3 today. Voice is where automated RCA has the clearest business case, because a voice fault is immediately customer- and regulator-visible |
| **Intent-based core provisioning** | Sense declared intent + current NRM state → decide a configuration delta, pre-validated against constraints → apply, then verify the intent is met and report fulfilment | **3GPP TS 28.312** intent-driven management; **TM Forum TMF921** Intent Management API | The under-appreciated half of intent is **fulfilment reporting** — the system must be able to say "I cannot meet this intent, and here is the conflicting constraint." That capability is what makes delegation safe |
| **Multi-agent packet-core operations** | Multiple specialised agents coordinate diagnosis and action across the packet core | TM Forum Catalyst | ["Multi-agent intelligence for packet core operations"](https://www.tmforum.org/catalysts/projects/C26.0.996), a 2026 award winner, championed by **Jio Platforms, TELUS, Telia and Vodafone UK**, with Nokia and BMC participating |

### 6.3 Transport / IP / optical

| Use case | Closed loop | Enabling standard | Named operator evidence |
|---|---|---|---|
| **Intent-based transport provisioning** | Sense service request as endpoints + SLA → decide a compliant multi-layer path → configure devices and return the service | **IETF ACTN** (RFC 8453); PCEP; RFC 8345 topology YANG; MEF LSO | Circuit delivery intervals drop from weeks to hours or minutes — one of the best-evidenced ROI cases in all of network automation. **China Unicom Hebei**: all-optical B2B private lines over **900+ nodes in 12 cities**, plug-and-play CPE, with **84 vendor controller/CPE systems integrated across 31 provinces and 100,000+ network elements** managed |
| **IP network fault management** | Sense multi-layer alarms → decide correlated root cause and demarcation → one ticket, automatic remediation | ANLAV GB1523E | **China Telecom Guangdong: Level 4.0** — the only published 4.0 for IP fault management. **Vodafone Türkiye 3.4**. **Telefónica España** runs autonomous detection and resolution of IP network weaknesses at **Level 4** |
| **Transport network fault management** | As above, across the optical/microwave layer | ANLAV GB1523D | **Vodafone Türkiye 3.6**. **MTN South Africa**: cross-layer IP+optical alarm compression, one fault → one ticket, **demarcation time from one day to five minutes**, across **12,000+ IP RAN sites and 200+ optical sites** |
| **IP network quality optimisation** | Sense multi-dimensional KPI correlation → decide optimisation → apply | ANLAV GB1525E | **Chunghwa Telecom 3.7**. **MasOrange (Spain)** holds a **TM Forum-certified Level 4** for IP network optimisation |
| **Automatic path computation and restoration** | Sense link/node failure or degradation → decide a recomputed path meeting SLA and diversity constraints → signal it | Stateful PCE/PCEP; SR-TE policy; GMPLS | Universal in modern backbones. The automation gain over classic protection is **capacity efficiency** — restoration shares spare capacity instead of dedicating 1:1 protection |
| **Optical margin optimisation** | Sense per-channel OSNR, pre-FEC BER, Q-factor over time → decide how much engineered design margin is genuinely unused → raise modulation order or baud rate on live channels | Coherent optics with soft-decision FEC; **OpenConfig** and **OpenROADM** models; gNMI streaming telemetry | Recovers a substantial fraction of design margin as usable capacity on already-deployed fibre — **capex deferral rather than opex saving** |
| **Fibre degradation prediction** | Sense slow trends in optical power, BER and state-of-polarisation transients, plus OTDR → decide ageing splice vs. contamination vs. mechanical disturbance vs. imminent dig-in → raise a proactive work order | Distributed fibre sensing / SOP monitoring; ML on optical telemetry | SOP-based detection of mechanical disturbance — a digger near the route — is the most striking capability here. **MTN** context: **3,000+ fibre cuts in twelve months** across its OpCos |
| **Capacity auto-augment** | Sense utilisation trend against a growth model → decide the date a link breaches threshold → auto-generate the augment order, or light a pre-deployed channel | Traffic forecasting + inventory/orchestration integration | **Telefónica Vivo (Fractal)** autonomously creates network capacity at **Level 4**; **Fractal II** does the same for client fibre capacity |
| **Segment Routing / SRv6 automation** | Sense topology and TE state via BGP-LS and telemetry → decide an SR policy satisfying a latency or diversity intent → program the head-end, no per-hop state | SR-MPLS and SRv6 (RFC 8402, RFC 8986); BGP-LS; PCEP | The automation benefit is architectural: source routing removes per-hop signalling state, making programmatic path control tractable in a way RSVP-TE never was |
| **Network digital twin for change simulation** | Sense full topology, config and state snapshot → decide by simulating the change and verifying invariants (no blackhole, no policy violation, no capacity breach under single failure) → authorise or block the real change | Network verification / IBN platforms; emulation of real NOS images | **China Telecom's** is the flagship: **>70% of major IP failures are caused by manual configuration errors**; its CPV/DPV twin covering **20+ routing protocols** across multi-vendor devices improved **risk-prevention accuracy by more than 80% in advance** and is expected to **avoid more than $140 million per year** nationwide. **O2 Germany's NetOptimizer** transport digital twin is one of the 12 Telefónica L4 cases. **stc** runs a five-layer cloud-network twin |

### 6.4 Service Operations Center / NOC

This is where claims are loudest and citation hygiene is worst. The rows below are restricted to cases with a named operator.

| Use case | Closed loop | Named operator evidence |
|---|---|---|
| **Alarm correlation and noise reduction** | Sense the raw multi-domain event stream → decide grouping by topology, time and causality into one incident → present one actionable incident, suppress symptomatic alarms | **China Mobile's A2A-T** achieves **>90% alarm auto-diagnosis and >90% fault-localisation accuracy**. **MTN South Africa's** fault-compression algorithm produces **one fault, one ticket** across IP and optical. Be careful with headline reduction percentages: an 80–95% event-volume reduction says as much about how noisy the input was as about the algorithm |
| **Automated root cause analysis** | Sense the correlated incident + topology + recent change history → decide a ranked list of probable causes → attach the diagnosis and route it | **Verizon**: master agent detects a localised anomaly and spins up specialised sub-agents to isolate the exact domain and element; resolution **in under two minutes**, and prototype diagnosis on real customer-impacting issues fell from **5–8 hours to ~90 seconds**. **O2 Germany**: intelligent multi-domain correlation at customer level for proactive impact, anomaly and root-cause detection in 4G/5G at **Level 4**. The single largest accuracy gain in RCA comes not from better ML but from **feeding the change-management record into the correlation engine** |
| **Cross-domain fault handling** | Sense PM/FM/CM across domains with spatiotemporal correlation and knowledge graphs → decide via a Supervisor Agent with global awareness → execute, with strategy validated in a digital-twin sandbox | **China Mobile A2A-T**: handling time **hours → minutes**, dispatch volume **−22.4%**, scheduling efficiency **+91%**, recovery time **−16.45%**, **MTTR −25%** ([Catalyst C26.0.995](https://www.tmforum.org/catalysts/projects/C26.0.995)) |
| **Ticket auto-classification and auto-resolution** | Sense ticket text + attached telemetry → decide category, priority and applicable runbook → execute the runbook and close, or route | **China Telecom's** network LLM raised the **automatic completion rate of complaint work orders by 10%** and cut **on-site installation/maintenance time 50%**. Note the general pattern: classification accuracy is routinely high, but genuine unattended closure is confined to well-understood repetitive fault types |
| **LLM / agentic copilots for NOC engineers** | Sense the engineer's natural-language question with retrieval over telemetry, topology, runbooks and past incidents → decide a synthesised diagnosis or procedure → present, or in agentic variants propose or execute a bounded action | **China Telecom's** network LLM is live in **all 31 provinces** at **>80% average accuracy**, answering in **under 10 seconds**, usable from a mobile phone, cutting cross-layer fault locating to **minute level** and raising fault-neutralisation efficiency **20%**. **Huawei/China Mobile Dark NOC** deploys role-based Copilots and scenario-based Agents. **O2 Germany's** operations analytics/ticketing/diagnostics virtual assistant is at **Level 4**. Across the industry, **write access is the line almost nobody has crossed** — most copilots are read-only |
| **Customer complaint ↔ network fault correlation** | Sense care contacts, app speed tests and geolocated signals → decide clusters and match to an element or degradation → open a network incident from customer signal and proactively notify | **China Unicom**: **1.5 million complaint diagnoses per month at 80% one-time resolution**. **China Mobile Xinjiang**: complaint handling **−65%**. **AIS**: complaint handling time reduced from weeks to days via geo-temporal CX digital twins. **China Mobile Shaanxi**: complaint prediction from single-user service tracks. **Huawei ICNMaster at China Mobile Zhejiang**: complaint-handling efficiency **+64%**. The strategic value is *inverting the workflow* — for indoor coverage and CPE issues the network learns about faults from customers faster than from its own alarms |
| **Change management automation and MOP generation/execution** | Sense the requested change and target state → decide the MOP including pre-checks, rollback and validation → execute with verification gates | **stc**: pipeline automation removing **80% of manual breakpoints**. **Telefónica España NetCheck** for error-free software changes and intelligent configuration, both at **Level 4**. This is the highest-value NOC automation because it attacks change-induced outages at the source, and it pairs naturally with digital-twin verification |
| **Agentic NOC (whole-NOC autonomy)** | Multiple agents run the NOC end to end | TM Forum Catalyst ["Agentic NOC: AI-native operations for the autonomous telco"](https://www.tmforum.org/catalysts/projects/C26.0.924) — champions **T-Mobile USA, Telefónica, Digital Nasional Berhad, Axian Telecom and TurkNet** |
| **Night-shift elimination** | The measurable organisational outcome of the above | **China Mobile**: night-shift staffing **−36%**, equivalent to **>120 digital employees**, **>CNY 20 million annual OPEX savings**. This is the "Dark NOC" concept made concrete |

### 6.5 Security Operations Center (cyber)

Often overlooked in autonomous-network conversations, but it contains the industry's **most genuinely autonomous** loops — and the ones with the cleanest P&L.

| Use case | Closed loop | Enabling standard | Named operator evidence |
|---|---|---|---|
| **SOAR-based triage and response** | Sense SIEM alerts → decide via enrichment, correlation, scoring and playbook match → execute containment or escalate | SOAR; MITRE ATT&CK detection mapping | Universal in tier-1 telecom SOCs. **Vodafone's Cyber Security Operations Centre** built **33 automated workflows on n8n since August 2024**, reporting **5,000 person-days saved** and **£2.2 million in costs avoided**, and extended monitoring retention from 90 days to 13 months for UK Telecom Security Act compliance ([Napplied Research](https://nappliedai.substack.com/p/ai-transforming-in-vodafone-group) **[secondary]**) |
| **Zero-touch / agentic SOC** | Sense alert + all reachable context → decide via an LLM agent that runs the investigation a tier-1 analyst would → close as false positive with evidence, or escalate a written case file | LLM agents with scoped tool access | **Vodafone Oman's Zero-Touch SOC**: incidents contained in **under 10 minutes instead of an hour**, an operation needing **eight analysts now run by three**, **8,000+ analyst hours returned annually** ([Telecom Review ME](https://www.telecomreview.com/articles/telecom-operators/26173-vodafone-oman-building-the-next-generation-of-cyber-defense/) **[secondary]**). **Orange** applies agentic AI to **5G security operations** among five named domains ([RCR Wireless](https://www.rcrwireless.com/20260714/carriers/agentic-ai-orange-says)). The failure mode to watch is **confident closure of a true positive**, which costs far more than the labour saved |
| **Signalling-plane attack detection (SS7 / Diameter / GTP)** | Sense interconnect signalling — SS7 MAP operations, Diameter commands, GTP-C messages → decide against category-1/2/3 attack taxonomies including velocity checks that catch impossible subscriber movement → block or challenge at the signalling firewall | **GSMA FS.11** (SS7), **FS.19** (Diameter), **FS.20** (GTP-C); 3GPP SEPP/PRINS for 5G | **The most genuinely autonomous security loop in telecom.** Category-1 SS7 messages have no legitimate cross-border use, so automatic blocking is safe by construction and near-universally applied. Regulator-driven in many markets |
| **5G interconnect security** | Sense N32 inter-PLMN traffic → decide validation and protection policy → enforce at the SEPP | 3GPP SEPP, N32-c/N32-f, PRINS | Structurally better than SS7/Diameter because security was designed in rather than retrofitted |
| **Fraud detection and auto-blocking** | Sense CDR/usage patterns, IRSF indicators, SIM-swap and Wangiri signals → decide a fraud score → auto-bar destinations, throttle or suspend | ML on usage data; GSMA fraud guidance | Universal, and one of the **oldest production ML applications in telecom**. It is the one AI use case with an unambiguous P&L line — use it as the internal precedent that "we already let a machine act without asking us" |
| **DDoS auto-detection and mitigation** | Sense NetFlow/IPFIX anomaly at the edge → decide attack vector and mitigation → divert to scrubbing or push BGP FlowSpec / RTBH | BGP FlowSpec (RFC 8955), RTBH, scrubbing centres | In commercial service at essentially all large IP transit networks. When comparing vendors, **read the SLA rather than the marketing** — advertised mitigation speeds typically measure detection-to-mitigation-start under ideal conditions, not full attack suppression |
| **Governing agents that act on production** | Sense every agent action → decide against identity, delegated authority and policy → allow, block, and retain evidence | TM Forum **IPOE model** — Identity, Policy, Observability, Evidence | The **"Zero-trust agents for Autonomous Networks"** Catalyst (C26.0.933) won **Best Moonshot Catalyst, Trustworthy AI & Data, at DTW Ignite 2026**. Champions: **Orange, Telefónica, Telstra and Vodafone Group**; participants Solo.io, Minsait, Iquall Networks and Optare Solutions. It tests governed autonomy against **impostor agents, prompt injection, lateral movement and scope creep**, and reports cutting time to put components into production **from weeks to hours** ([Solo.io](https://www.solo.io/blog/zero-trust-agents-for-autonomous-networks-winning-best-moonshot-catalyst-at-dtw-ignite-2026); [TM Forum awards](https://www.tmforum.org/catalysts/awards/DTW%20Ignite%202026-2026)) |
| **Cyber-aware ontology for AIOps** | Fuse the security and operations data models so one twin serves both | TM Forum Catalyst | ["Cyber twin: Cyber-aware ontology for AIOps"](https://www.tmforum.org/catalysts/awards/DTW%20Ignite%202026-2026), a 2026 winner championed by **Telia and Vodafone Germany**, with Capgemini and Trend Micro |

### 6.6 Fixed access and field operations

| Use case | Closed loop | Enabling standard | Named operator evidence |
|---|---|---|---|
| **Home Wi-Fi self-optimisation** | Sense per-device RSSI, airtime, interference, channel occupancy, mesh topology → decide optimal channel, band, mesh backhaul and band-steering → reconfigure the gateway and steer clients, continuously, from the cloud | **BBF TR-369 (USP)**, TR-181; Wi-Fi EasyMesh; BBF TR-398 test methodology | **The largest deployed autonomous loop in telecom by subscriber count.** **Telecom Argentina** publishes the cleanest numbers: complaint calls **−9.7%** (channel optimisation), **−7.9%** (preventive CPE restart on CPU/memory thresholds), **−7.0%** (automatic SSID/password restore after an unwanted factory reset), executed through its TAMBO automation platform, HaaS platform and BigQuery |
| **FTTH / PON self-diagnosis and ONT fault prediction** | Sense ONT optical Rx/Tx power, PON alarms, dying-gasp and error counters per ONT → decide fibre-plant degradation vs. ONT ageing vs. customer-side unplugging → proactively swap the ONT or repair the plant before the customer notices | ITU-T PON OMCI counters; TR-369 telemetry | Predictive ONT replacement converts an emergency truck roll into a scheduled one. **China Mobile Shaanxi** runs deep PON alarm diagnosis with secondary root-cause analysis driving hardware replacement. **Chunghwa Telecom** automated fixed-broadband rate upgrades for **1.16 million users** |
| **Fronthaul optical link fault prediction** | Sense wavelength, fibre length, transmission mode, temperature and inventory over a rolling 15-day window → decide risk of imminent failure from a per-scenario model → raise a preventive ticket | Vendor + ML on CPRI telemetry | **Telkomsel**: **>80% prediction accuracy**, against fronthaul tickets estimated at **~70% of all fault tickets**. **AIS** originated the use case and transferred it to Telkomsel through the Singtel AN-coach mechanism |
| **Autonomous dispatch avoidance** | Sense remote diagnostics from CPE/ONT/line telemetry the moment a fault is reported → decide remotely fixable vs. premises issue vs. genuine truck roll → auto-remediate remotely, or dispatch with the right skills and parts | TR-069 / TR-369; line-test systems | Truck rolls dominate fixed-operations cost, so **dispatch avoidance and right-first-time are the two metrics that matter financially**. **China Mobile** targets a **5–10% reduction in frontline dispatch tickets**; **China Mobile Fujian** achieved **−34%** |
| **Drone and robot inspection** | Sense automated aerial imagery and LiDAR of towers, antennas and plant → decide via computer vision (corrosion, mount deviation, as-built vs. design) → generate maintenance orders and correct inventory | UAV survey + CV; digital-twin ingestion | Two benefits: eliminating climbs (the safety benefit is what actually drives adoption) and correcting inventory drift. TM Forum's **["Robotic dog: AI at the edge"](https://www.tmforum.org/catalysts/awards/DTW%20Ignite%202026-2026)** Catalyst, a 2026 Business Gamechanger winner, is championed by **AT&T, China Telecom and Omantel** |

### 6.7 Planning, design and architecture

The department most often left out of autonomy programmes, and the one where Telefónica has gone furthest.

| Use case | Closed loop | Named operator evidence |
|---|---|---|
| **Autonomous capacity creation** | Sense demand and utilisation trend → decide the capacity increment → execute the build/turn-up order | **Telefónica Vivo Brazil "Fractal"** — autonomous creation of network capacity, **Level 4**; **"Fractal II"** for client fibre capacity, **Level 4** |
| **Intelligent fibre / access planning** | Sense demand, geospatial and cost data → decide where to build for best return → emit the plan | **Telefónica España "Smart CAPEX"** — intelligent planning for customer fibre deployment, **Level 4**. TM Forum solution pack **IG1521C** covers fixed-access planning and design |
| **Transmission and IP network planning** | Sense topology, traffic matrix and forecast → decide the augment/build plan → feed the deployment pipeline | **O2 Germany** — intelligent planning for the transmission network, **Level 4**. ANLAV scenario **GB1521E** covers IP network planning |
| **Digital twin for architecture what-if** | Sense a high-fidelity model of topology, config, traffic matrix and failure modes → decide by simulating the change under normal and failure conditions → approve, reject or re-scope | **O2 Germany NetOptimizer** (transport twin, L4). **China Telecom** IP twin. **stc** five-layer cloud-network twin. **China Mobile Fujian** RAN twin with quantitative pre-evaluation of coverage, capacity and interference. The value is in decisions **not** taken — architectures rejected before capital was committed, which is real but almost never quantified publicly |
| **Automated design/architecture validation** | Sense the proposed design against architectural standards → decide conformance automatically → block non-conformant designs at the gate | Emerging. It prevents the accumulation of one-off designs that makes later automation impossible, so it is an enabler for every other loop here |
| **MDT-driven planning-model recalibration** | Sense long-window aggregated UE measurements → decide where real coverage and demand diverge from the propagation model → correct the planning model, then re-plan | Closing the loop from *measurement* back to the *planning model* is the highest-value and least-implemented step: most operators use MDT for optimisation but never feed it back into the models that generate new designs |
| **Multi-agent CapEx optimisation** | Agents jointly optimise where capital is spent | TM Forum ["E2E multi-agent smart network CapEx — Phase III"](https://www.tmforum.org/catalysts/awards/DTW%20Ignite%202026-2026), a 2026 winner championed by **MTN South Africa, Mauritius Telecom and Telefónica** |

Note the strategic point for a planning department: **China Mobile deliberately skipped planning automation for 5G because its network was already built, and is applying it to 6G instead.** If you are still building or densifying, planning automation is worth more to you than it was to the industry leader.

### 6.8 Energy and sustainability beyond the RAN

| Use case | Closed loop | Named operator evidence |
|---|---|---|
| **Central-office / data-centre energy autonomy** | Sense IoT temperature and power sensors feeding a digital twin → decide the optimal cooling and power schedule with AI → control CRAH units and power systems | **HKT**: deployed in **30+ central-office buildings**, **21 million kWh saved in 2023**, and HKT states the loop **reaches AN Level 4** because it runs independently once the twin connections are established |
| **Distributed energy storage as a revenue stream** | Sense grid frequency and balancing-market signals plus per-site battery state of charge and mandated backup reserve → decide how much capacity can be sold into frequency regulation while preserving backup autonomy → charge/discharge within seconds | **Elisa (Finland)** is the reference case, documented in its [Distributed Energy Storage whitepaper](https://static.elisa.com/v2/image/2tqybbhjs47b/48MA2s6Uzm5iVqfLJSqrPo/DES_Whitepaper_30112023.pdf). **This is the most economically elegant loop in the whole catalogue**: it turns backup batteries sitting idle from a cost centre into a revenue stream while improving grid stability, with no loss of network resilience |
| **Energy saving as a resilience mechanism** | Sense available grid/battery energy against traffic demand during a power event → decide which capacity to shed → graduated shutdown to extend coverage on battery | **Vodafone Türkiye's BESTT trial** reached **up to 10% energy saving** from software and hardware power-saving techniques plus **a further 20%** from next-generation radios, with a radio antenna dropping to **10 W in maximum energy-saving mode** (about an LED bulb) and returning to full capacity in **~30 seconds**, or under 5 seconds in fast-response mode — service continuing on low and mid-band while 3.5 GHz massive MIMO is reactivated. Vodafone frames it explicitly as resilience: base stations run **longer on backup power during grid outages** ([Vodafone](https://www.vodafone.com/news/newsroom/technology/vodafone-trial-of-energy-saving-5g-technology-dials-up-resilience); [TelecomTV](https://www.telecomtv.com/content/green-network/vodafone-takes-the-bestt-route-to-a-green-ran-55867/)). **T-Mobile US** used AI to adaptively power down cell sites according to battery constraints during Winter Storm Fern, keeping sites running for **>250,000 additional minutes**. This reframing matters: the same loop that saves opex in normal operation extends survivability during grid failure, which is increasingly a regulatory requirement in Europe |
| **Group-level energy accounting** | Aggregate savings across all loops | **China Mobile: >8 billion kWh/year** reduction target, up from 4 billion kWh saved in 2023. **China Telecom: >1 billion kWh** annually. **China Unicom: >40 million kWh monthly** |

### 6.9 A note on scale: the two numbers that decide everything

Two structural findings run through every domain above and are worth stating to any department head:

1. **Inventory accuracy caps your autonomy level, not your algorithm.** Every loop degrades to guesswork if the topology and as-built records it reasons over are wrong. Operators that built a unified data layer and cleaned inventory first are the ones whose loops cleared L3. Where inventory is wrong, autonomy caps at L2 regardless of the AI on top. This is why the unglamorous drone-inspection and inventory-reconciliation work is worth more than its framing suggests.
2. **Observability of the underlay caps it too.** A device you can only poll by SNMP every few minutes and reconfigure by CLI cannot participate in a closed loop. Awareness needs streaming telemetry (gNMI on change or sub-second sample) and execution needs model-driven write access over NETCONF/RESTCONF against a YANG model — converging on **OpenConfig** and **OpenROADM**. Leading operators handle this by running two parallel threads: the network modernises on its own multi-year schedule, while the autonomy programme automates high-value scenarios on whatever subset of the estate is *already* observable, and **deliberately excludes** the parts too legacy to instrument. The underlay does not stop the programme; it bounds which scenarios are eligible for it.


---

## 7. Vendor platforms and their named operator deployments

A structural warning to carry into every vendor conversation: **almost all quantified results in this field are vendor-generated.** Even in TM Forum validations, the operator supplies the data and TM Forum validates the *level classification*, not each efficiency percentage. Assume a systematic optimistic bias in every number a vendor quotes, and ask for four things before comparing any two claims: **denominator, scope, baseline, duration.**

The most useful filter is: *which vendors show up as supporting suppliers on independently validated results?* Across the three ANLAV rounds, that list is short and specific: **Ericsson, Huawei, IBM, ZTE**, and (June 2026) **Makman Technology Consulting**.

### 7.1 Huawei — Autonomous Driving Network (ADN)

The deepest product stack and the widest named-operator footprint, weighted toward China, MEA and Southeast Asia. Portfolio: **iMaster NCE** (cross-domain/transport/IP), **iMaster MAE** (RAN), **iMaster NCE-T / NCE-FAN / NCE-IP**, **NetMaster** and the **Network Digital Map** ("One Map, One Brain"), **ICNMaster** for core, **NetEco**, and a **Telecom Foundation Model** underpinning role-based Copilots and scenario-based Agents.

| Operator | Domain | Application | Reported result |
|---|---|---|---|
| **China Mobile (Guangdong + Zhejiang)** | Cross-domain NOC | End-to-end Autonomous Network Operation Center — the **"Dark NOC"** — for fault handling and complaint resolution across mobile bearer, wireless, core and home broadband | **+30% maintenance efficiency, −30% average MTTR**; **TM Forum 2025 Excellence Award for Autonomous Networks** ([Huawei](https://www.huawei.com/en/news/2025/6/DTW-dark-noc-award)) |
| **China Mobile Zhejiang** | Core | **ICNMaster** with CompSpirit (complaint handling agent) and AssurSpirit (alarm diagnosis agent) | Complaint-handling efficiency **+64%**, monitoring and troubleshooting efficiency **+87%** ([Huawei ADN](https://carrier.huawei.com/en/adn)) |
| **China Mobile Guangdong** | IP transport | **NetMaster** digital O&M experts with intent understanding and fault self-diagnosis | Qualitative; Guangdong separately holds an ANLAV certificate |
| **LG Uplus** | RAN | Huawei **5G ITA** — automatic neighbour planning and optimisation, beam adaptation to population and traffic | Coverage-optimisation efficiency **×5**; poor-QoE user experience **+10%** ([Huawei ADN](https://carrier.huawei.com/en/adn)) |
| **China Unicom Guangdong** | IP / B2B | 21 local networks merged into one E2E Greater Bay Area network | Latency **10 ms → 6 ms** ([Huawei ADN](https://carrier.huawei.com/en/adn)) |
| **AIS Thailand** | RAN | Cell outage from base-station power faults in extreme weather; real-time resource optimisation. Also the joint **RAN Intelligence Pioneers Program** to accelerate AN L4 evolution | Network AI Award, FutureNet Asia 2025; Customer Experience Award, FutureNet Asia 2024 ([Huawei ADN](https://carrier.huawei.com/en/adn)) |
| **MTN** | IP + optical | SuperConnect hierarchical controller (with Cisco and Nokia) | **Automation Solution Award, FutureNet MENA 2025** |
| Home broadband (generic) | Fixed access | **All-Optical Access ADN**: CEI experience labels, **AssurSpirit** replacing manual site visits, **CompSpirit + FMEMate** for fault locating | Churn **−20%**, OPEX **−30%** — **vendor-claimed, no named operator** ([Huawei ADN](https://carrier.huawei.com/en/adn)) |

**Strategic moves worth knowing:** Huawei launched **A2A-T (Agent-to-Agent for Telecom)** at MWC Barcelona 2026 and, with China Mobile, co-founded the **OpenAN** open-source project under LF Networking on 30 June 2026, donating the Registry Center, Orchestration Center and A2A-T SDK. OpenAN's other named members include **Orange, ZTE and AIS**; commercial verification is expected in 2027 ([Huawei](https://www.huawei.com/en/news/2026/6/openan-project); [SDxCentral](https://www.sdxcentral.com/news/huawei-autonomous-networks-framework-canonized-for-telco-agent-proliferation/)). Huawei also stated in 2024 that PoCs were in progress with **Vodafone, Singtel and MTN** ([TelecomTV](https://www.telecomtv.com/content/network-automation/l4-autonomous-networks-approach-first-commercial-deployments-52769/)).

### 7.2 Ericsson

Portfolio: **Ericsson Intelligent Automation Platform (EIAP)** — SMO / Non-RT RIC with an open **rApp Ecosystem** — plus Ericsson Network Manager, Cognitive Software and the Ericsson Operations Engine managed-services model.

- **TDC NET (Denmark)** — **Predictive Cell Energy Management**, in production since **May 2024**, took the **first independently validated Level 4 result under ANLAV, with full marks.** It reads per-site traffic profiles and trades energy savings against measured customer experience. This is Ericsson's single most valuable reference because it is third-party assessed rather than self-reported.
- **AT&T** — the anchor Open RAN account, with EIAP as the SMO/automation layer.
- Ericsson has **39 ANLAV-certified assessors**, second only to Cyient, and appears as a supporting supplier in both the November 2025 and June 2026 certificate rounds.
- At DTW Ignite 2026 Ericsson demonstrated **wall-to-wall fault management** and **dynamic 5G slice management** — turning bandwidth up and down mid-session by adding and removing slices in real time, which TM Forum's CTO noted Ericsson had said at the start of the year was not possible ([RCR Wireless](https://www.rcrwireless.com/20260519/carriers/road-to-level-4-point-solutions-wall-to-wall-autonomy-tm-forum)).

### 7.3 Nokia

Portfolio: **MantaRay SMO / MantaRay NM**, **Nokia AVA**, **Deepfield** for IP analytics and DDoS, and an SMO Marketplace.

- **du (UAE) and Orange** are the first two operators exploring **Nokia + AWS agentic AI-powered intent-based 5G-Advanced network slicing in a live 5G network** — Nokia 5G AirScale, MantaRay SMO and agentic AI modules integrated with **Amazon Bedrock**. The agents ingest open internet data (events, timetables, incidents, traffic, maps, weather) and adjust RAN policies to meet SLAs, running in chatbot, on-demand, scheduled and autonomous modes ([Nokia](https://www.nokia.com/newsroom/nokia-and-aws-showcase-industry-first-agentic-ai-powered-network-slicing-with-du-and-orange/)).
- Nokia is a participant in the 2026 **["Multi-agent intelligence for packet core operations"](https://www.tmforum.org/catalysts/projects/C26.0.996)** Catalyst with **Jio, TELUS, Telia and Vodafone UK**, and in **["Autonomy accelerated"](https://www.tmforum.org/catalysts/awards/DTW%20Ignite%202026-2026)** with **Deutsche Telekom, du, Etisalat UAE, MTN South Africa, Telenor, Türk Telekom and VNPT**.
- Nokia has **10 ANLAV-certified assessors**.

### 7.4 The Ericsson–Nokia rApp interoperability agreement (1 March 2026)

Worth its own heading because it removes a standard objection. The two largest Western RAN vendors agreed to **cross-list their automation applications**: Ericsson joins Nokia's SMO Marketplace, Nokia joins Ericsson's rApp Ecosystem, both centred on the O-RAN **R1** interface, explicitly aimed at helping CSPs "achieve and surpass Level 4 autonomy." Both will make rApps available on both platforms, across purpose-built RAN, cloud RAN and Open RAN. Sources: [Ericsson](https://www.ericsson.com/en/press-releases/2026/3/ericsson-and-nokia-strengthen-cooperation-to-accelerate-towards-autonomous-networks); [Nokia](https://www.nokia.com/newsroom/nokia-and-ericsson-strengthen-cooperation-to-accelerate-towards-autonomous-networks/); [SDxCentral](https://www.sdxcentral.com/news/mwc-brings-nokia-and-ericsson-closer-on-autonomous-networks/).

**Use this when someone says "we are multi-vendor, so autonomy is not realistic for us."** Multi-vendor is exactly the problem the industry is now organised around solving: R1 rApp portability from Ericsson and Nokia, A2A-T and OpenAN from Huawei and China Mobile, and TM Forum's vendor-agnostic solution packs, whose stated purpose is that "the instruction is the same whether you're trying to correct an IP router from Ericsson or Huawei."

### 7.5 ZTE

**uSmartNet / uSmartInsight**, the "Digital Nervous System" architecture, and a family of network AI agents. ZTE publishes an annual [Autonomous Networks White Paper (2026 edition, PDF)](https://www.zte.com.cn/content/dam/zte-site/res-www-zte-com-cn/mediares/zte/service/ZTE%20Autonomous%20Networks%20White%20Paper%202026%20(EN).pdf) that maps deployments to specific TM Forum scenario definitions — methodologically better than most vendor marketing, though the evidence class is uniformly vendor-claimed.

Named, corroborated deployments: **China Mobile Fujian** (digital-twin intelligent network optimisation — labour cost −25%, field work orders −34%, optimisation cycle −70%) and **China Mobile Shaanxi** (dual-domain fixed-mobile intelligence brain, including an AI model for video-jamming demarcation and indoor positioning to 92% accuracy), both documented in the [TM Forum AN Journey Guide](https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf). ZTE has **15 ANLAV-certified assessors** and is a supporting supplier in both certificate rounds.

### 7.6 Google Cloud

Google's **Autonomous Network Operations framework** is the most visible hyperscaler position, and unusually it has named operator deployments rather than architectures:

- **Deutsche Telekom** — RAN Guardian (live in production, Germany) and MINDR (first production releases planned later in 2026).
- **One NZ** — trialling autonomous network agents managing **voice core and OSS**, moving beyond monitoring to active execution: independently rerouting traffic or resetting network settings to restore call quality the moment a drop is detected.
- **MasOrange** — pilot with **NetAI** delivering GraphML-based AIOps.
- **Nokia "Network as Code"** — partnership turning complex technical code into agents that understand everyday language, so a telco can ask the network to prioritise resources for emergency response or remote healthcare without manual engineering.
- **FutureConnections** — a *data steward agent* that automates data governance to keep digital twins accurate. This is a more important product than it sounds, given that inventory accuracy is the binding constraint on autonomy.

Source: [Google Cloud, autonomous networks at MWC 2026](https://cloud.google.com/blog/topics/telecommunications/autonomous-networks-at-mwc-2026). Google also sponsored the **AN Level 4 Hackathon** at DTW Ignite 2025 with teams from **Jio, Telefónica and Telenor**.

### 7.7 Nvidia and AI-RAN

Nvidia is not an autonomous-networks vendor in the TM Forum sense — it sells the compute substrate and increasingly the agent frameworks. Its strategic significance is that **AI-RAN changes the economics**: if GPUs are already deployed for RAN processing, the marginal cost of running inference-based automation collapses. Named engagements: **T-Mobile US** (AI-RAN Innovation Center with Ericsson and Nokia), **SoftBank** (the most technically advanced AI-RAN work, running RAN and AI inference concurrently on shared GPU infrastructure), **Indosat Ooredoo Hutchison**, **Telenor**, and **Comcast** (edge platform).

### 7.8 Specialists worth naming

| Vendor | What it does | Named operator |
|---|---|---|
| **Grokstream** | Grok cognitive AIOps — predictive, causal, generative and agentic | **Cirion Technologies** — in production across 105,000 km of fibre in 7 Latin American countries, **90–92% alarm compression**, moving from TM Forum L3 to L4 ([Fierce Network](https://www.fierce-network.com/broadband/cirion-turns-agentic-ai-optimize-its-latin-america-network); [Grokstream, 19 May 2026](https://www.grokstream.com/grokstream-selected-by-cirion)) |
| **Solo.io** (with Minsait, Iquall Networks, Optare Solutions) | Zero-trust runtime for agents — kagent, agentgateway, agentregistry, Istio ambient mesh | **Telefónica, Orange, Vodafone, Telstra** — governance stack running across live environments operated by Telefónica, Orange and Iquall, exercising real cross-organisation traffic; reported cutting time-to-production for components **from weeks to hours** ([Solo.io](https://www.solo.io/blog/zero-trust-agents-for-autonomous-networks-winning-best-moonshot-catalyst-at-dtw-ignite-2026)) |
| **Cyient** | Assessment and engineering services | **48 ANLAV-certified assessors — more than any other organisation, vendor or operator** |
| **IBM** | AN assessment and delivery | Supporting supplier in both ANLAV rounds; 14 certified assessors |
| **Makman Technology Consulting** | AN assessment | Supporting supplier, June 2026 round |
| **Cisco, Persistent Systems, Itochu Techno Solutions, Digitata Networks** | Assessment capability | 21, 26, 13 and 9 certified assessors respectively |
| **Tech Mahindra, Infosys, Accenture, Capgemini, AsiaInfo, Whale Cloud, UltraPower, Amdocs, Netcracker, ServiceNow, Tupl, Elisa Polystar** | Catalyst participants and delivery partners | See the Catalyst table in §7.9 for exact pairings |

### 7.9 The 2026 Catalyst portfolio — who is building what, with whom

TM Forum Catalysts are where operators prototype together before committing. The DTW Ignite 2026 round had **a record 59 teams**. Below are the autonomy-relevant projects with their operator participants — this is the most complete public map of *which operator is working on which application right now*, including many with no ANLAV certificate yet. Source: [TM Forum DTW Ignite 2026 Catalyst awards](https://www.tmforum.org/catalysts/awards/DTW%20Ignite%202026-2026).

| Catalyst | Application | Operator participants |
|---|---|---|
| **Agent fabric: A2A-T runtime — Phase III** (C26.0.910) — *winner* | Multi-agent runtime across operators | AIS, Almadar Aljadid, China Mobile, China Unicom, **Deutsche Telekom**, Etisalat UAE, Indosat Ooredoo Hutchison, LG Uplus, MTN South Africa, Ooredoo Group, **Orange**, **Telefónica**, **Telecom Italia**, **Telenor**, **Vodafone UK**, Zain Group, Zain Kuwait — **17 operators, the widest operator coalition in the programme** |
| **A2A-T: Accelerating AN L4 toward multi-agent collaboration** (C26.0.995) — *winner, Attendees' Choice* | Cross-domain autonomous fault handling, Dark NOC | AIS, CAICT, China Mobile, Ooredoo Kuwait, XLSmart, stc |
| **Zero-trust agents for Autonomous Networks** (C26.0.933) — *winner, Trustworthy AI* | Governing agents that act on production | Orange, Telefónica, Telstra, Vodafone Group |
| **Conflict management in intent-based networks — Phase II** (C26.0.930) — *winner, Attendees' Choice* | Resolving conflicting closed loops | Axiata, Etisalat UAE, LG Uplus, Rogers, stc, T-Mobile USA, Telenor, Telstra, Vodafone Germany |
| **Agentic NOC: AI-native operations for the autonomous telco** (C26.0.924) | Whole-NOC autonomy | T-Mobile USA, Telefónica, Digital Nasional Berhad, Axian Telecom, TurkNet |
| **Multi-agent intelligence for packet core operations** (C26.0.996) — *winner* | Core network multi-agent ops | Jio Platforms, TELUS, Telia, Vodafone UK |
| **Business-aware GNN-healing networks** (C26.0.965) — *winner* | Graph-neural-network self-healing tied to business impact | Telefónica, Verizon, Vodafone Group |
| **E2E multi-agent smart network CapEx — Phase III** (C26.0.908) — *winner* | Autonomous capital allocation | MTN South Africa, Mauritius Telecom, Telefónica |
| **AI accelerated: network optimization to intelligent maintenance** (C26.0.991) — *winner* | Optimisation → maintenance pipeline | China Mobile, China Unicom, Mauritius Telecom, XLSmart, **Vodacom** |
| **Building trust in ANL4** (C26.0.972) | Trust and assurance for L4 | AIS, Indosat Ooredoo Hutchison, MTN South Africa, Omantel, Ooredoo Group, stc, Smart Communications, **Vodafone Türkiye** |
| **Autonomy accelerated: connected intelligence for reliable agentic operations — Phase III** (C26.0.938) | Reliable agentic operations | Deutsche Telekom, du, Etisalat UAE, MTN South Africa, Telenor, Türk Telekom, **VNPT** |
| **Agentic I2O — intent to outcome** (C26.0.944) — *winner* | Intent-to-outcome chain | **BT Group**, PLDT, Smart Communications, Telstra |
| **Cyber twin: cyber-aware ontology for AIOps** (C26.0.963) — *winner* | Security + operations shared ontology | Telia, Vodafone Germany |
| **Agentic AI for customer-centric O&M — Phase II** (C26.0.975) | Customer-driven O&M | AIS, China Mobile, China Unicom, **Econet Wireless Zimbabwe**, **Grameenphone**, Omantel, Telkomsel, XLSmart, stc |
| **AI-native at scale: elevating network optimization to CX** (C26.0.979) | Optimisation tied to CX | AIS, China Telecom, Telkomsel |
| **Agentic network resilience and lead-to-quote using AI-driven digital twin** (C26.0.916) | Resilience + quoting via twin | **Bell Canada**, du, **Entel Chile**, **Entel Perú**, **SaskTel**, Vodacom |
| **AI decision accelerator** (C26.0.978) | Decision automation | China Mobile, China Telecom, Globe Telecom, Ooredoo Group, Telkomsel |
| **Essential framework for telecom agentic AI** (C26.0.941) | Agentic AI framework | Deutsche Telekom, Globe Telecom, **SK Telecom**, Telefónica Germany |
| **6G INTENSE: intent-driven operations for distributed edge** (C26.0.936) | Intent at the edge, 6G | **OTE (Greece)**, **Orange Romania** |
| **Robotic dog: AI at the edge** (C26.0.942) — *winner, Business Gamechanger* | Autonomous physical inspection | AT&T, China Telecom, Omantel |
| **MODaaS: accelerating agent velocity** (C26.0.993) | Agent delivery pipeline | AT&T, Globe Telecom, MTN South Africa, Omantel, Telstra, True |
| **Boosting NPS beyond network KPIs with agentic AI** (C26.0.935) | NPS-driven agentic ops | Axian Telecom, **Elisa**, Etisalat UAE, Mauritius Telecom, Telefónica |
| **Enterprise digital twin for ODA — Phase II** (C26.0.957) | Enterprise-wide twin | Axian Telecom, **Bouygues Telecom**, BT Group, Deutsche Telekom, Telkomsel, Vodafone Group |
| **Wholesale broadband as a service — Phase III** (C26.0.988) | Wholesale assurance automation | **Altice Labs**, BT Group, **CityFibre**, **Deutsche Glasfaser**, **Lyse Tele**, Vodafone Group |
| **Game X — Phase II** (C26.0.952) — *winner* | (autonomy-adjacent) | Colt, stc, Telefónica, Türk Telekom, Verizon |
| **The butler did it: turning telco infrastructure into AI services** (C26.0.966) — *winner* | Monetising infrastructure as AI services | **One NZ**, **Personal (Argentina)**, Vodafone Group |
| **Inter-operator composability for emergency response: OmniBOSS — Phase III** (C26.0.954) — *winner* | Cross-operator emergency automation | **Mauritius Telecom**, **Safaricom**, **Sri Lanka Telecom** |
| **AI-powered end-to-end solution for customer experience — Phase II** (C26.0.964) | CX automation | **Batelco**, du, Indosat Ooredoo Hutchison, Mauritius Telecom, MTN South Africa, **NTT Group**, stc, **TPG Telecom** |
| **AI-driven network monetization** (C26.0.977) | Monetising network intelligence | AIS, China Mobile, Indosat Ooredoo Hutchison, Ooredoo Group |
| **AI for vehicle: open telecom AI infrastructure — Phase II** (C26.0.976) | Automotive-grade network AI | AIS, China Mobile, MTN South Africa, XLSmart |
| **NPS enables best network and customer experience** (C26.0.974) | NPS-linked optimisation | China Mobile, Safaricom, Telkomsel |
| **Infraverse 2.0 — Phase II** (C26.0.919) | Infrastructure digital twin | Mauritius Telecom, Verizon, Vodafone Germany |

TM Forum also named its most engaged Catalyst participants for 2026: **Catalyst Innovation Visionary — Telkomsel and Huawei; Catalyst Innovation Voyager — China Mobile, Telefónica, AsiaInfo and Infosys** ([TM Forum](https://www.tmforum.org/news-insight/newsroom/dtw-ignite-2026-celebrates-catalyst-awards)).

---

## 8. Standards, specifications and open source you can cite

Autonomous networks are unusually well-specified for something this new. Roughly **100+ AN standardisation projects** are running across the industry, coordinated through TM Forum's **Multi-SDO (MSDO)** initiative to remove overlaps and fill gaps. Use this section when an architecture board asks "what are we actually conforming to?"

### 8.1 TM Forum — the domain-agnostic layer

| Document | Title | Version / date |
|---|---|---|
| **IG1218** | Autonomous Networks Business Requirements and Framework | v3.0.0, 3 May 2024 |
| **IG1218F** | Autonomous Networks Framework | v2.0.0, 14 Mar 2025 |
| **IG1218B / E / G** | CSP practice guides — **China Mobile**, **AIS**, **Orange** | IG1218G published 22 Dec 2023 |
| **IG1230** | Autonomous Networks Technical Architecture | v1.1.1, 9 Dec 2022 |
| **IG1251** | Autonomous Networks Reference Architecture | v1.0.1, 11 Jul 2022 |
| **IG1251A / IG1251E** | Reference architecture realisations; agent interaction (IG1251E underpins A2A-T) | — |
| **IG1252** | **Autonomous Network Levels Evaluation Methodology** | v1.2.0, 16 Jun 2023 |
| **GB1059 / GB15xx** | **AN Level Evaluation Tool (ANLET)** questionnaires, per scenario | GB1059 v1.1.0, 21 Jan 2026 |
| **IG1256** | Autonomous Network Effectiveness Indicators (KEI/KBI/KCI) | v3.2.0, 29 May 2026 |
| **IG1253** | Intent in Autonomous Networks | — |
| **TMF921** | **Intent Management API** | — |
| **IG1339** | Autonomous Networks **L4 High Value Scenarios** | v2.4.0, 20 Jan 2026 |
| **IG1345** | Embracing Generative AI in Telecom: Amplifying AN Evolution | v1.1.0, 10 Jan 2025 |
| **IG1369** | GenAI Use Cases | — |
| **IG1401A / IG1401B** | AN Journey Guide — best practices for high-value scenarios; innovation in AN | v6.0.0, 31 Oct 2024 |
| **IG1500 series** (IG1503A/B/D, IG1504A, IG1521C, IG1523A/B/D/E, IG1525E, IG1526A) | **AN L4 solution packages** per scenario | Several at Beta |

All accessible from the [TM Forum AN Resources page](https://www.tmforum.org/topics/an-resources/) and the [AN solution packs page](https://www.tmforum.org/oda/solutions/anl-solution-packs). Underneath sits the **Open Digital Architecture (ODA)** — cloud-native, data-centric, microservice-based over the 60+ TM Forum Open API suite, real-time at every layer, secure by design.

### 8.2 3GPP — the mobile technology-specific layer

**The single most important fact in this section for a sceptical network-engineering audience: the autonomy-level concept is no longer a forum's opinion, it is normative 3GPP specification.** If someone dismisses TM Forum as "just a forum," the answer is TS 28.100.

| Spec | Scope | Version / date |
|---|---|---|
| **TS 28.100** | **Levels of autonomous network** — the 3GPP counterpart to the TM Forum level framework. TM Forum used it to build its fault-management task list and weightings | **V19.0.0, Oct 2025** |
| **[TR 28.909](https://www.etsi.org/deliver/etsi_tr/128900_128999/128909/18.00.00_60/tr_128909v180000p.pdf)** | Study on evaluation of autonomous network levels | V18.0.0 |
| **[TS 28.312](https://www.etsi.org/deliver/etsi_ts/128300_128399/128312/)** | **Intent-driven management services** for mobile networks | **V19.5.0, Apr 2026** |
| **TR 28.914** | Study on intent-driven management service | — |
| **[TS 28.104](https://www.etsi.org/deliver/etsi_ts/128100_128199/128104/)** | Management Data Analytics (MDA / MDAS / MDAF) | **V19.3.0, Oct 2025** |
| **[TS 28.105](https://www.etsi.org/deliver/etsi_ts/128100_128199/128105/)** | AI/ML management | **V19.5.0, Apr 2026** |
| **[TS 28.313](https://www.etsi.org/deliver/etsi_ts/128300_128399/128313/)** | **Self-Organizing Networks for 5G** — self-configuration, self-healing, self-optimisation; ANR, PCI, MRO, MLB, CCO | **V19.2.0, Jan 2026** |
| **TS 28.310** | Energy efficiency of 5G | — |
| **[TS 28.535](https://www.etsi.org/deliver/etsi_ts/128500_128599/128535/)** / **[28.536](https://www.etsi.org/deliver/etsi_ts/128500_128599/128536/)** | Management services for **communication service assurance** (closed-loop SLS): requirements; stage 2/3 | **V19.0.0, Oct 2025** / **V19.2.0, Nov 2025** |
| **[TS 28.530](https://www.etsi.org/deliver/etsi_ts/128500_128599/128530/)** / **[28.531](https://www.etsi.org/deliver/etsi_ts/128500_128599/128531/)** / **[28.541](https://www.etsi.org/deliver/etsi_ts/128500_128599/128541/)** / **28.554** | Network slicing: concepts and requirements; provisioning; 5G NRM; slice KPIs | **V19.0.0 Jan 2026** / **V19.2.0 Nov 2025** / **V19.7.0 Apr 2026** / — |
| **TS 28.533** | Management and orchestration architecture framework | — |
| **TS 28.526** | NF management | — |
| **TR 28.915** | Study on **network digital twin** management | — |
| **[TS 23.288](https://www.etsi.org/deliver/etsi_ts/123200_123299/123288/)** | **NWDAF** — network data analytics; Analytics IDs defined across clauses 6.3–6.23 (with TS 29.520 for the service API) | Rel-19 |
| **[TR 37.817](https://www.3gpp.org/ftp/Specs/archive/37_series/37.817/)** | **AI/ML for NG-RAN** — the functional framework (data collection, model training, model inference, actor) and the three founding use cases: **network energy saving, load balancing, mobility optimisation** | V17.0.0 (final) |
| **TS 37.320** | Minimisation of Drive Tests (MDT) | — |
| **Rel-18 / 19 / 20** | AI/ML for the NR air interface (CSI feedback, beam management, positioning); model life-cycle management in Rel-19. SA5 has an approved **6G management and orchestration study (`FS_6G_OAM`)** in Rel-20 — **automation and autonomy are being specified as 6G foundations, not retrofitted**, so the data-collection and closed-loop decisions you take now determine your 6G readiness | — |

### 8.3 ETSI

| Spec | Scope |
|---|---|
| **GS ZSM 002** | Zero-touch network and Service Management **reference architecture** |
| **GS ZSM 003** | End-to-end network slicing |
| **GS ZSM 008** | Cross-domain E2E service lifecycle management |
| **[GS ZSM 009-1](https://www.etsi.org/deliver/etsi_gs/ZSM/001_099/00901/01.01.01_60/gs_ZSM00901v010101p.pdf)** V1.1.1, Jun 2021 | **Closed-Loop Automation; Part 1: Enablers.** Contains **clause 8.1 Closed Loop Governance** and **clause 8.2 Closed Loop Coordination** (delegation, escalation). **Read this one first** |
| **[GS ZSM 009-2](https://www.etsi.org/deliver/etsi_gs/ZSM/001_099/00902/01.01.01_60/gs_ZSM00902v010101p.pdf)** V1.1.1, Jun 2022 | Part 2: Solutions for automation of E2E service and network management use cases. Clause 5.3 closed-loop coordination, **clause 5.4 closed-loop governance scenarios** |
| **GR ZSM 009-3** V1.1.1, Aug 2023 | Part 3: Advanced topics — learning and cognitive capabilities, multi-vendor and multi-domain closed loops |
| **GS ZSM 012** V1.1.1, Dec 2022 | Enablers for AI-based network and service automation |
| **GS ZSM 014** V1.1.1, Mar 2024 | ZSM security aspects |
| **GS ZSM 016** V1.1.1, Oct 2024 | **Intent-driven closed loops** |
| **GS ZSM 018** V1.1.1, Dec 2024 | **Network digital twin** for enhanced ZSM |
| **GR ZSM 017** V1.1.1, Jan 2026 | Closed-loop automation **security** aspects |
| **GR ZSM 019** V1.1.1, Jan 2026 | ZSM framework for Network as a Service |
| **[GR ZSM 020](https://www.etsi.org/deliver/etsi_gr/ZSM/001_099/020/01.01.01_60/gr_zsm020v010101p.pdf)** V1.1.1, Jan 2026 | **Study on the Utilization of Agents in Autonomous Networks.** If agentic AI is part of your pitch, this is the document to put in front of a risk committee — a standards body treating LLM-based agents in network operations as an engineering problem with guardrails, scope limits and accountability boundaries |
| **[GS ENI 005](https://www.etsi.org/deliver/etsi_gs/ENI/001_099/005/04.01.01_60/gs_ENI005v040101p.pdf)** V4.1.1, Jan 2026 | ENI system architecture — the cognitive, context-aware policy layer |
| **[EN 304 223](https://www.etsi.org/deliver/etsi_en/304200_304299/304223/02.01.01_60/en_304223v020101p.pdf)** V2.1.1, Dec 2025 | **Securing AI: baseline cyber security requirements for AI models and systems.** Note this is an **EN — a European Norm**, with formal standing in the European standardisation system, not a group specification. When leadership asks "what about the risk," this is the answer |
| **F5G 004 / 006 / 024 / 027** | F5G network architecture and E2E management; F5G-A |
| **F5G 019** | **F5G autonomous network level definition** (fixed/optical) |
| **ENI 035** | **IP domain AN level definition** |
| **NFV-IFA 050** | Intent management service interface and information model |

### 8.4 ITU-T, IETF, O-RAN, GSMA, CCSA

- **ITU-T Study Group 13** — matters in regulated markets that give ITU-T Recommendations procurement weight: **[Y.3061 *Autonomous networks: architecture framework*](https://www.itu.int/rec/T-REC-Y.3061-202312-I/en)** (approved 14 Dec 2023, the principal AN architecture Recommendation and the durable output of the Focus Group on Autonomous Networks); **[Y.3062 *Trustworthiness evaluation for IMT-2020 and beyond with autonomous network functions*](https://www.itu.int/rec/T-REC-Y.3062-202502-I/en)** (14 Feb 2025); **[Y.3064 *Autonomous networks: knowledge management*](https://www.itu.int/rec/T-REC-Y.3064-202512-I)** (14 Dec 2025); plus Y.3172, the 2019 ML architecture framework.
- **IETF**: **RFC 9315** Intent-Based Networking; **RFC 8969** service and network management automation framework; **RFC 8453** ACTN; **RFC 8309** service model; **RFC 8299 / 8466** L3VPN and L2VPN service models; **RFC 8632** alarm YANG model; **RFC 8402 / 8986** Segment Routing and SRv6; **RFC 8955** BGP FlowSpec; plus the digital-twin-network concepts and reference architecture work.
- **O-RAN Alliance**: **SMO** is the outer framework; the **Non-RT RIC** sits within it hosting **rApps** on timescales **≥1 second**, and the **Near-RT RIC** hosts **xApps** between **10 ms and 1 second**. **A1** carries policy and enrichment from Non-RT RIC to Near-RT RIC; **E2** carries control and telemetry to the O-CU/O-DU; **O1** carries FCAPS from SMO to O-RAN nodes; **O2** carries cloud-resource management to the O-Cloud; **R1** is the rApp-to-SMO interface — **the one to watch, because it is what Ericsson and Nokia converged on for rApp portability.** Two specifications worth naming: **O-RAN.WG2.AIML v01.03** (the AI/ML workflow — data collection, training, validation, deployment to inference host, monitoring, retraining) and **O-RAN.WG1.NESUC-R003 v02.00** (the Network Energy Saving use case, the highest-value single O-RAN reference for a CFO argument). Release waves: [71 documents released since November 2025](https://www.o-ran.org/blog/71-new-or-updated-o-ran-technical-documents-released-since-november-2025) and [59 more since March 2026](https://www.o-ran.org/blog/59-new-or-updated-o-ran-technical-documents-released-since-march-2026), the latter moving SMO toward a service-based architecture with intent-driven management, aligning with TMF921 and TS 28.312 rather than diverging from them.
- **GSMA**: **FS.11** (SS7 interconnect security), **FS.19** (Diameter), **FS.20** (GTP-C) — the basis for autonomous signalling-attack blocking; plus the GSMA/operator **Open Telco LLM** work on telecom foundation models.
- **CCSA**: aligns its AN level definitions to the same scale; a major contributor alongside CAICT.
- **Linux Foundation**: **OpenAN** (autonomous networks, A2A-T runtime), **Nephio** (Kubernetes-native intent for telco workloads), ONAP, Anuket, OpenSlice, CAMARA. Two current papers worth reading: LF Networking's **["Architecting Autonomy," February 2026](https://lfnetworking.org/wp-content/uploads/sites/7/2026/02/lfn_agentic_ai_2026.pdf)** — the open-source counterpart to ETSI GR ZSM 020, notable for treating **Model Context Protocol (MCP)** as the vendor-neutral agent interface layer — and the **[Sylva AI whitepaper, April 2026](https://sylvaproject.org/wp-content/uploads/sites/33/2026/04/sylva_wp_ai_sylva_project_ecosystem042226.pdf)** on sharing a cloud-native substrate between AI/ML and telco workloads.
- **Data-plane modelling**: **OpenConfig** and **OpenROADM** over **NETCONF / RESTCONF / gNMI** — the practical prerequisite for any closed loop that has to write to a device.


---

## 9. The business case: numbers you can quote

### 9.1 The five anchors for a ten-minute CFO conversation

| Claim | Figure | Source |
|---|---|---|
| The cost base you are attacking | **Network operating costs reach up to ~20% of revenue** for major operators, largely because much of the operation is manual | BT Group's Reza Rahnama at AWS re:Invent 2025, via [TelcoTitans](https://www.telcotitans.com/btwatch/bt-seeks-to-bring-self-healing-network-vision-to-life-with-a-little-help-from-aws/9974.article) |
| Network opex reduction from AI-driven operations | **15–30%** | [McKinsey, *Issue Brief: AI-driven telecom networks*, 27 Feb 2026](https://www.mckinsey.com.br/industries/technology-media-and-telecommunications/our-insights/issue-brief-ai-driven-telecom-networks) |
| Annual value for an average CSP (US$15.6bn revenue) | **~US$794m ≈ 5% of revenue**, of which **~30% is only unlockable at Levels 4–5** | [STL Partners for Nokia, 2024](https://www.nokia.com/asset/i/214230/) |
| Payback and return | **ROI 1.7×–3.4×, payback 1.5–2.9 years**, on an average **US$87m** five-year investment for **US$150–300m** opex savings | [Capgemini Research Institute](https://www.capgemini.com/insights/research-library/autonomous-networks/) |
| What the neutral body actually observes | **30% MTTR improvement, 15% fewer tickets** — "we're not talking about two percent or five percent" | George Glass, CTO TM Forum, [RCR Wireless, May 2026](https://www.rcrwireless.com/20260519/carriers/road-to-level-4-point-solutions-wall-to-wall-autonomy-tm-forum) |

**Be deliberate about the gap between the last two rows.** Analyst modelling says 15–30% opex; the industry body's observed reality is 30% MTTR and 15% fewer tickets. Build the case on the lower band and treat the analyst top end as upside. Commentary on the McKinsey brief notes that the workflow redesign needed to realise those numbers is an **18–24 month** exercise *after* deployment, so a business case promising 30% in year one will miss budget.

### 9.2 Analyst detail worth having in the appendix

**McKinsey** (27 Feb 2026) — the most CFO-usable set available:

| Category | Figure |
|---|---|
| Greenfield rollout capex | **−10–20%** |
| Upgrade capex | **−15–35%** |
| Annual capex reallocated away from low-ROI interventions | **20–30%** |
| Total network opex | **−15–30%** |
| Troubleshooting tickets | **−30–70%** |
| Network operations centre costs | **−55–80%** |
| Mean time to repair | **−30–40%** |

Mechanism for the capex numbers: ML models and digital twins simulate thousands of rollout and upgrade scenarios before capital is deployed, estimating impacts on customer experience, traffic evolution, churn, ARPU and competitive moves. McKinsey's conclusion: *"Operators that industrialize AI end-to-end can materially outperform peers on ROIC, EBITDA resilience, and long-term strategic optionality."*

**Capgemini Research Institute** — the best-structured single investment case (survey of 435 telco professionals, 113 large CSPs, plus 22 senior executive interviews):

- **Already realised** over two years: **20% improvement in operational efficiency**, **18% reduction in network opex**, **71% of operators reduced energy consumption** (expecting 30% GHG reduction over five years)
- **Projected**: **US$87m** average five-year investment → **US$150–300m** opex savings → **ROI 1.7×–3.4×**, **payback 2.9 years (conservative) to 1.5 years (optimistic)**
- **Maturity**: **84% of operators at L1/L2**; **61% aim for L3 or higher by 2028**; only **16%** expect L4 and **1%** L5 within five years
- **Organisation**: only **17%** have a comprehensive AN transformation strategy with defined goals and timelines; **51%** have a roadmap covering only the next one to two years; only **15%** have appointed a dedicated autonomous-networks leader (a further 31% are recruiting one)

Virgin Media O2's Paul Kells, quoted in the same report: *"We have a three-year and a five-year network-transformation plan to have an intelligent network that's intent-based, using AI/ML. The design aims to minimize build and run cost per bit to mitigate traffic growth and rise in input costs, in particular labor and energy. We aim to reach Level 4 in five years."*

**STL Partners for Nokia** (September 2024) — modelled across 44 processes for an average converged operator:

- **US$300m/year capex savings + US$350m/year opex savings + US$144m/year revenue uplift = ~US$794m/year ≈ 5% of revenue**
- **Revenue uplift is 18% of the total benefit** — do not present this as a pure cost play
- **~30% of the total benefit is only unlockable at Levels 4 and 5.** This single sentence is the justification for not stopping at L3
- STL's own caveat: the numbers are "potentially underestimated because [the model] does not fully capture the upside opportunities in terms of new service development and downside risks of stalling at Level 3," and "some numbers have been iterated based on industry conversations"

**Appledore Research**:
- Agentic AI spending in telecom **US$92m (2025) → US$6.2bn (2030)**, ~60% concentrated in service management and customer care
- By 2030, agentic AI projected to unlock **up to US$60bn in operational cost savings** globally, on an investment thesis of allocating just **0.4% of current operating expenses** (top-100 operators: US$1.75tn revenue, US$1.38tn opex in 2024)
- Network Automation Software market **US$7.1bn (2026) → US$11.7bn (2030)**
- Named early adopters achieving "significant, measurable outcomes": **BT Group, NTT DOCOMO and Orange**

**Omdia** transport-network study (November 2025, 80 respondents, with Ciena and Cisco):
- **70% of operators are at Level 2 or earlier** in transport; **23%** at Level 3; fully manual just 9%
- In three years: **56% expect L3+**, **26% expect L4**
- **47% already use some AI in production** for specific tasks, but only **15%** are scaling across multiple use cases
- Expected benefits, by share selecting: reduced human error **48%**, faster troubleshooting **48%**, opex savings **40%**, capex reduction only **16%**, faster onboarding only **6%**
- **Leading concern about agentic AI: accuracy and reliability of output (45%)**

**Heavy Reading / Omdia AIOps survey**: **>74% plan to deploy AI agents across multiple network operations processes within two years**, but reactive/proactive assurance and open-loop automation lead (**42–45% within one year**) while closed-loop automation, planning and orchestration lag (**33–36% within one year**). Their conclusion: *"Operators are likely to deploy low risk use cases to prove trust before agentic systems... evolve to support end-to-end automated tasks."*

**GSMA Intelligence, Global Mobile Trends 2026**:
- *"More than two thirds of operators have still not progressed past Level 2 autonomy."* **2030 remains the target for Level 4.**
- Where operators say agentic AI would be most valuable: automated customer complaint resolution **57%**, autonomous fault resolution **54%**, customer experience prediction **52%**, predictive network health scoring **48%**, end-to-end incident management **46%**, cross-layer root cause analysis **44%**, dynamic SLA enforcement **32%**
- GSMA's own 2026 framing: *"Network autonomy is an imperative in 2026. Opex reduction efforts must move beyond incremental automation. **Most network automation efforts have been siloed, so opex reductions have not achieved desired levels.** Operators need to shift to cross-domain efforts that will deliver real outcomes. Business as usual is no longer an option."*

**Nvidia State of AI in Telecommunications 2026** (vendor-commissioned, so discount accordingly, but the direction is striking): **89% of telcos plan to boost AI spending in 2026** (up from 65%); **the top AI use case for ROI is autonomous networks at 50%**, ahead of customer service (41%); **88% report being between Levels 1–3**; **77%** expect AI-native networks before 6G.

**TM Forum's own AN priority data** ([regional guide, June 2025](https://info.tmforum.org/rs/021-WLD-815/images/TM_Forum_-_A_regional_guide_to_autonomous_networks_progress.pdf)): **62% rank Mobile RAN as a high priority** for AN implementation, consistent across regions; **fault management is the primary process priority in every region**; **23% are on a roadmap to Level 4**; reducing O&M cost is the top-rated driver everywhere.

### 9.3 The operator-reported results table

The numbers you should actually put on a slide, because each has a named operator behind it. Ordered by how directly they map to a budget line.

| Operator | Result | Domain |
|---|---|---|
| **Verizon** | **85% of network issues resolved autonomously**; **>$200m energy savings**; **70m+ autonomous config changes in 2025**; diagnosis **5–8 hours → ~90 seconds** | Cross-domain |
| **AT&T** | **3.1m unnecessary field dispatches prevented** and **>12m hours of customer downtime avoided** in a year | Field ops / assurance |
| **China Mobile** | **80% reduction in major network faults**; **6,000 person-years/year** saved; **>8bn kWh/year**; Guangdong IP MTTR **−50%**, Xinjiang core MTTR **−87%**, Xinjiang complaint handling **−65%** | Cross-domain |
| **China Telecom** | ROE **6.41% → 6.93%**; **>1bn kWh/year**; IP change-risk prevention accuracy **+80%**, expected to avoid **>$140m/year**; **>900 "digital employees"**; fault handling **+30%** | Core, IP, NOC |
| **China Unicom** | **1.5m complaint diagnoses/month at 80% one-time resolution**; energy saving on **98% of base stations**, **>40m kWh/month** | Care, energy |
| **NTT DOCOMO** | **>50% reduction in response time** for complex failures; **~80% reduction in 5G core design and deployment time** | Core, NOC |
| **Comcast** | **~77% of network events self-healed** across ~200 edge compute centres; outside-plant faults located to **99.2% precision** | Access, edge |
| **Cirion** | **90–92% alarm compression** across 105,000 km of fibre in 7 countries | Transport / NOC |
| **T-Mobile US** | **~30,000 automated antenna adjustments in 3 days**; **68% of impacted customers reconnected within 1 hour, 98% within 8 hours** | RAN, resilience |
| **Deutsche Telekom** | Event management **hours → ~1 minute (>95%)**; **>100 autonomous remediations** in month one; Carnival: 611 sites monitored, **only 5 adjusted** | RAN |
| **MTN South Africa** | Fault demarcation **one day → five minutes** across 12,000+ IP RAN and 200+ optical sites | IP + optical |
| **stc** | Fault demarcation **2 hours → 15 minutes**; **5+ portals → 1**; **80% of manual change breakpoints removed** | Core, change mgmt |
| **DNB Malaysia** | Network **MTTR −54%**; world-first validated **L4** in service assurance | Core / assurance |
| **Indosat Ooredoo Hutchison** | **~40% of alarms resolved without humans**; NOC efficiency **+20%**; MTTR **−15%**; **~$2m/year savings** + **$0.5m retained revenue**; capex **−22%** with **~$10m capex saved** via AI planning | Cross-domain |
| **Vodafone** | MTTD **−90%**; **>50% of diagnosis and troubleshooting automated**; repeat field visits **−28% (targeting 35%)**; **~10 min less engineer time per incident** | NOC, field ops |
| **Vodafone Oman** | Security incidents contained **1 hour → under 10 minutes**; **8 analysts → 3**; **8,000+ analyst hours/year returned** | Security ops |
| **AIS** | **38,321 MWh/year** and **19,157 tCO2e/year** saved; CX **+10%**; traffic loss **−90%** in extreme scenarios; efficiency **+20%** | RAN, energy, CX |
| **Telkomsel** | Fronthaul fault prediction **>80% accurate** against **~70% of all fault tickets**; traffic loss **−12.6%**; CX index **+14.7%** | Fronthaul, RAN |
| **Telefónica** | **12 fully operational L4 use cases**; flapping impact **−70%**; analyses **80% faster**; capacity issues **−40%**; high-load sites with widespread impact **−90%** | Planning, IP, core, transport |
| **Orange** | **>€300m of data-and-AI value in 2025**, targeting **€600m/year by 2028** | Group-wide |
| **Telstra** | **30% faster time to market** and **20% opex reduction** in 5G network slicing | Slicing |
| **Jazz (Pakistan)** | **40% reduction in dropped calls**; **55% of voice incidents resolved automatically** | Voice / core |
| **China Mobile Fujian** | Labour cost **−25%**, field work orders **−34%**, optimisation cycle **−70%**; event guarantee **1,200 → 300 person-hours** | RAN optimisation |
| **HKT** | **21m kWh saved in 2023** across 30+ central offices | Facilities energy |
| **Telecom Argentina** | Wi-Fi complaint calls **−9.7% / −7.9% / −7.0%** across three sub-use-cases | Home broadband |
| **Chunghwa Telecom** | Automated fixed-broadband rate upgrades benefiting **1.16m users** | Fixed access |
| **Jio Platforms** | **−30% response time** to network issues, **−30% opex**, **−15% implementation cost** from ODA/Open API adoption | OSS / cross-domain |

### 9.4 Vendor-claimed aggregates — usable, but label them

- **Ericsson Operations Engine** portfolio averages (no named operator): network unavailability **−18%**, customer complaints **−32%**, truck rolls per node **−47%**, energy **−3–8%**, MTTR **−42%**, **100% SLA compliance for premium slices**; ~80% of operational tasks have some automation embedded, across 61 countries and 82 operating companies ([Ericsson](https://www.ericsson.com/en/managed-services)).
- **Nokia Autonomous Networks Agent Library** (23 June 2026): **60–80% productivity gains** from automating troubleshooting, RCA and event triage ([Nokia](https://www.nokia.com/newsroom/nokia-advances-autonomous-networks-portfolio-with-upgraded-agentic-ai-capabilities-dtw26-a/)).
- **Nokia + Google Cloud**: operators "will be able to slash network problem-solving times by **50% to 80%**" — forward-looking.
- **Huawei AUTINOps** (MWC 2026): **>20 AI agents**; core-network AN L4 can reduce **MTTR to under 15 minutes in certain scenarios** ([Huawei](https://www.huawei.com/en/news/2026/3/mwc-ai-solution)).
- **Anonymised Tier-1 EMEA operator** in the STL/Nokia report: *"We've seen a 75% reduction in total incidents in 10 years and have had zero A-severity incidents in 8 years."* Striking, but unattributable — do not put it on a slide as a benchmark.

---

## 10. Objections you will hear, and how leading operators answered them

### 10.1 What operators themselves say is hard

From TM Forum's benchmark survey, 125 individuals at 80 companies ([15 April 2026](https://inform.tmforum.org/features-and-opinion/how-telcos-worldwide-are-implementing-an)):

| Barrier | Very challenging | Somewhat challenging |
|---|---|---|
| **Cross-domain integration complexity** | **60%** | 35% |
| Lack of budget / competing capex priorities | **>50%** | — |
| Legacy software processes not suited to AI experimentation | **>50%** | — |
| No clear end-to-end architecture or path to L4 | **44%** | 44% |
| Lack of AI/AN skills | 36% | — |
| Key technologies lacking maturity | 33% | — |
| Lack of scaled AN use cases | 32% | — |

| Data barrier | Very challenging | Somewhat challenging |
|---|---|---|
| **Data quality** | **61%** | — |
| Data residing in separate silos | 45% | 45% |
| Data security | 33% | — |
| Regulation | 33% | — |
| Lack of a data strategy supporting AN | 33% | — |

**Skills is not the binding constraint. Architecture and data are.** That reframing alone usually changes the shape of the conversation with a CTO.

### 10.2 Objection by objection

**"If we bolt agents onto our OSS we get autonomy."**
No. TM Forum's CTO, verbatim: *"If you leave your legacy and just start putting agents on top, you will not get to level four. You will automate your existing practices. **You'll get faster horses, but you won't get tractors.** A lot of our members are like, 'I've got a little money, and so I'll train my horses'"* ([RCR Wireless, 20 May 2026](https://www.rcrwireless.com/20260520/carriers/universal-blueprint-snowflake-telcos-ai-revolution)). The corollary: **China Mobile restructured 31 core workflows and eliminated 45% of manual and sequential tasks before claiming L4.** Budget the workflow redesign, not just the tooling.

**"We can't let a machine change our production network."**
Nobody is asking you to, all at once. Four documented mechanisms, each with a named operator behind it:

1. **Bounded micro-models per domain.** TM Forum's approach is not one model for the whole network but *"bounded micro-models, each responsible for a defined domain... I can be sure that the AI that's functioning here is safe. **It's not trying to control the world, it's just controlling this little bit here.**"*
2. **Digital-twin validation before live action.** *"Before any AI-derived reconfiguration reaches a live network, it is tested against a virtual replica. I'm not doing something for the first time... I'm doing something that actually is a tried and tested pattern."* This is not theoretical: **DNB's TM Forum-validated Level 4 system uses digital twins to test resolutions before applying them.** Omdia reaches the same conclusion for transport.
3. **A widening automation boundary.** BT: *"Each use case begins with agent recommendations reviewed by human operators before execution. **As confidence builds through validated outcomes, the automation boundary gradually expands**."* Verizon sequences the same way — radio into production end-2026, transport and core to follow, human-supervised throughout.
4. **Blast-radius limits, demonstrated.** Deutsche Telekom's Carnival deployment: **611 sites monitored, 5 adjusted.**

Sources: [TelcoForge on George Glass](https://telcoforge.com/news/networks/tm-forum-cto-ai-poses-challenge-to-autonomous-networks/); [ZenML on BT/AWS](https://www.zenml.io/llmops-database/autonomous-network-operations-using-agentic-ai); [Deutsche Telekom](https://www.telekom.com/en/media/media-information/archive/mindr-ai-agents-in-the-network-1102724).

**"Everything has to be an agent now?"**
No, and saying so builds credibility. Glass again: *"At the moment, it's almost like '**The answer's an agent! What was your question?**' If I'm trying to make a decision that's got two outcomes, A or B, agentic is not needed. **I don't need to pay for tokens to make that.** A rules-based decision or a data-driven decision is perfectly valid."* The division of labour he recommends: **generative AI** translates intent into service parameters, **predictive ML** does pattern recognition and anomaly detection, **agentic AI** makes and executes decisions **within very specific bounds**. NTT DOCOMO implements exactly this: deterministic automation for failures with established procedures, agents only for complex failures without predefined solutions.

**"We're multi-vendor, so this won't work for us."**
Three counters. **Verizon** states it is *"already running multi-vendor AI orchestration applications simultaneously across live production platforms"* and calls open standards *"non-negotiable."* **China Mobile** runs autonomous fault management on **both Huawei and ZTE kit** in Guangdong and Xinjiang. And the industry is organising around the problem: the **Ericsson–Nokia R1 rApp cross-listing** (March 2026), **OpenAN/A2A-T** from Huawei and China Mobile, and TM Forum's abstraction work — *"whether you're trying to correct an IP router from Ericsson or Huawei; the instruction is the same."*

**"Our data isn't good enough."**
Correct, and that is the project. Data quality is the top-rated data barrier at **61% "very challenging."** Every leader dealt with it first: **AT&T reorganised 10 petabytes** of logs, alarms, dispatch tickets and outage details before the platform predicted reliably. **BT built a Data-Driven Operations unified data layer** before any agent. **Orange built a "data democracy"** where marketing can read network performance and network engineers can read complaint data. **Verizon, BT and DOCOMO all built a topology graph**, and Verizon's CTO explains why it is a *safety* mechanism, not just a data asset: the graph tells an agent that *"if I do X in element one, then A, B, C are going to get affected."* Sequence the data spine before the algorithm; the alternative is capping at L2 regardless of the AI on top.

**"This is about cutting jobs."**
The published record supports an **avoided-cost** framing far better than a headcount-reduction one. Vodafone: automation *"helped us break the connection"* between growing complexity and ever-greater operational resource — *"CIAS has been a major factor in **stopping a huge payroll explosion**"* — and **over 50 operations staff were retrained** into data science, data engineering and agile development. AIS's driver was explicitly *"without increasing the size of the team."* Orange's CEO Christel Heydemann: at this stage the technology is *"really far from replacing humans,"* and she thinks *"it will never actually replace humans, or it should not replace humans."* Verizon's CTO reframes the role: *"Humans are the owner of the agents, setting the guardrails, scopes and framework, and most importantly, the human is the source of training the agents with skills."*

**If you operate in a unionised environment**, there is now a contractual template. The **2026 CWA–AT&T agreement** includes a letter of understanding confirming that **AI is covered by Article 26 "Technological Change"** when it impacts bargaining-unit employees, commits the parties to **meet twice a year** on AI impacts, sets a **30-calendar-day advance notice** requirement for planned major technological changes, and creates a **joint committee on technological change** ([CWA 2026 TA Summary](https://cwa4900.org/wp-content/uploads/2026/02/2026-TA-Summary.pdf)).

**"Nobody has actually reached Level 4, so why bother?"**
Correct, and the honest version is stronger than the hype. **The industry average is 1.5–2.1. Only ~4% of operators are at L4 overall. Orange publicly committed to L4 by 2025 and missed.** But: **~100 ANLAV certificates** have been awarded to **24+ operator groups in 19 countries** for specific scenarios; **20% of operators expect L4 or above by 2027 and 81% by 2030**; and **75% are increasing investment this year.** The argument is not "everyone has arrived." It is "the scoring system, the scenario menu, the solution packs and the validation service all now exist, your peers are being certified, and the operators who started with a unified data layer are the ones clearing Level 3."

**"The savings numbers look too good."**
They probably are, for year one. Say so first. The gap between analyst modelling (15–30% opex) and TM Forum's observed reality (30% MTTR, 15% fewer tickets) is real, and the redesign lag is 18–24 months. GSMA Intelligence is blunt about 2025: *"**High-profile agentic disappointment.** In many instances, the value they delivered was questionable, failing to match industry hype."* GSMA also notes that *"the automation of many network management functions is mature, so **AI is not always a necessity**."* Quoting the sceptics yourself is what makes the rest of the pitch credible.

---

## 11. A concrete adoption plan

Synthesised from what operators actually did, not from a vendor methodology. Every step maps to a documented precedent.

**Step 0 — Fix the unit of measurement before anything else.** Adopt the TM Forum scenario as your unit: *one operation flow on one network domain*. Stop talking about "our autonomy level." Unitel Mongolia's CTO puts the principle plainly: *"We believe if we cannot measure we cannot improve."* e& UAE went further and **aligned to TM Forum's effectiveness measurement framework before contracting any technology.**

**Step 1 — Run the assessment, per department.** Use **ANLET (GB1059 / GB15xx)** questionnaires for each candidate scenario to establish a baseline per department. This is cheap, it is standardised, and it converts an argument into a number. More than 30 operators have run it. Get people through the **AN Levels Skill Path** so you can do this in-house — note that Vodafone Group has 24 certified assessors, LG Uplus 24, Viettel 23, Verizon 18.

**Step 2 — Pick scenarios by value *and* by where you are in the build cycle.** Choose from TM Forum's **22 high-value scenarios**. The consensus first picks, in order of published evidence:

1. **RAN energy efficiency optimisation** — deterministic, meterable in kWh, low blast radius, and the only scenario with multiple validated 4.0 results (Zain Kuwait, Rakuten, AIS; Ericsson/TDC NET took the first-ever validated L4 here).
2. **Fault management**, starting in the domain with the most tickets. 62% of operators rank RAN highest; fault management is the top process priority in every region.
3. **Complaint handling / service assurance for individual services** — three operators hold 4.0 (NBN Co, Telkomsel, AIS).

Then apply George Glass's lifecycle test: **China Mobile skipped planning automation because its 5G network was already built, and is saving it for 6G. If you are still building or densifying, planning automation is worth more to you than it was to the industry leader.** Telefónica's 12 L4 cases skew heavily towards **planning and change management**, proving that "safe" high-value scenarios exist outside assurance.

**Step 3 — Build the data spine and the topology graph before the models.** This is the step everyone skips and everyone regrets. AT&T reorganised 10 PB first. BT built a unified data layer first. Orange built a "data democracy." Verizon, BT and DOCOMO all built topology graphs, because the graph is what lets an agent reason about consequence. **Where inventory is wrong, autonomy caps at L2 no matter what you buy.** Run two parallel threads: modernise the underlay to streaming telemetry (gNMI) and model-driven write access (NETCONF/RESTCONF over OpenConfig/OpenROADM) on its own multi-year schedule, while the autonomy programme works on whatever subset is *already* observable — and **deliberately exclude the parts too legacy to instrument.**

**Step 4 — Instrument, then hand over the Decision step last.** The gating dimension is almost always **Decision**, and the blocker is trust rather than capability. Follow BT's pattern: **agent recommendations reviewed by humans → automation boundary widens as validated outcomes accumulate.** Follow DOCOMO's partition: deterministic automation for known failure modes, agents only for the novel ones. Follow Verizon's sequencing: one domain into production at a time.

**Step 5 — Build the safety apparatus as a deliverable, not an afterthought.** Digital-twin validation before any change reaches production; explicit rollback; blast-radius caps; full action-and-outcome logging for audit; explainability as a named requirement. Read **ETSI GS ZSM 009-1 clause 8** (closed-loop governance and coordination) before you read anything about analytics, and if agents are in scope, **GR ZSM 020** on the utilisation of agents in autonomous networks and **EN 304 223** on baseline cyber security for AI models and systems. If you are deploying agents with tool access, adopt the **IPOE model — Identity, Policy, Observability, Evidence** — from the Zero-Trust Agents Catalyst championed by Orange, Telefónica, Telstra and Vodafone: only approved agents enter production, every action is bounded by delegated authority and policy, runtime behaviour is visible across agent/tool/model interactions, and every critical decision retains end-to-end evidence.

**Step 6 — Plan for conflicting loops now, not later.** At L4 several loops run at once and an energy loop and an experience loop will pull against each other. ETSI ZSM's answer is a **goal hierarchy** — a superior loop delegates non-conflicting goals downward, a subordinate escalates when it cannot meet one. Nine operators are working on this together in a Catalyst; do not invent your own.

**Step 7 — Change the organisation deliberately.** The role changes are documented, not speculative: Vodafone created a **Head of Digital & Zero Touch Operations** and retrained 50+ operations staff; Orange created an **AI for Networks VP**; IOH created a **VP Head of Operations Transformation & Analytics**; BT says plainly it needs *"software engineering teams and AI engineering teams operating mobile networks."* Telecom Argentina's **Autonomous Network Transformation Office (ANTO)** is the best-documented governance vehicle, with a three-stage Agile method — Discovery, Design, Development — where **a target autonomy level is agreed per use case at design time**, with every domain in the closed loop present. That single practice is the one most operators skip.

**Step 8 — Validate externally, then replicate.** Submit for **ANLAV** on your first completed scenario. The scenario packs cost **$4,960–$7,760** — trivial against the programme, and it converts an internal claim into an industry-recognised one you can put in a board pack and a vendor contract. Then copy the blueprint to the next scenario. Singtel's group model shows how to industrialise the copying: the group defines the four framework elements, an **AN coach** (AIS) moderates every OpCo's scores so they are comparable, a lead OpCo pilots, the rest replicate. AIS's CPRI risk-prevention use case travelled to Telkomsel this way and **significantly shortened Telkomsel's design and implementation time**.

**Step 9 — Write autonomy into procurement.** Concrete asks, each backed by precedent in this document:
- Require **ANLAV validation of a named scenario in a named domain** as an acceptance criterion — not "autonomy," and not a vendor self-assessment.
- Contract on **SLA-compliance percentages**, following the documented 70%→100% precedent, rather than on automation volume. Verizon's own CTO distinguishes 70 million programmatic loops from autonomy; paying for loop volume buys the wrong thing.
- Require **digital-twin pre-validation and rollback** as delivered capability, citing DNB.
- Require **per-use-case autonomy levels with a documented widening procedure**, citing BT.
- Require **full action-and-outcome logging** and **explainability** as named deliverables, citing RAN Guardian and MINDR.
- Require **open interfaces and multi-vendor operation**; "not possible" is not an acceptable answer given Verizon and China Mobile.
- Plan a **transfer-of-ownership milestone** from integrator to your own team, as Vodafone did with Celfocus.
- Give the union **30 days' notice and a standing biannual forum** if you are in a represented environment, per the CWA–AT&T template.

**Step 10 — Join the pre-competitive work rather than reinventing it.** The **TM Forum Autonomous Networks project** and its Catalysts, the **"L4 is ON"** initiative (TM Forum, Huawei, Telefónica, Orange and others, March 2025), **OpenAN** under LF Networking, and the ANLAV skill path. GSMA's summary of the pattern that works is two lines long and worth repeating to a steering committee: *"**A use-case driven approach to autonomous networks is needed — start small, scale smart.**"* and *"**Going it alone is not an option.**"*

---

## 12. Not verified / treat with caution

Stated explicitly so that nothing in the tables above is quietly load-bearing on a weak source.

1. **Contradiction on China Mobile's labour saving.** China Mobile's own executives say **6,000 person-years annually**; TM Forum's write-up of its CEO's Innovate Asia keynote reports **"6,000 hours of employee work per year"** — three orders of magnitude apart. The operator's own figure is more likely correct. Do not present either as settled.
2. **T-Mobile Winter Storm Fern recovery timing.** CTO John Saw cites **68% within one hour**; a network SVP is quoted as **90% within three hours**. Both agree on 98% within eight hours. Not necessarily inconsistent, but they are used interchangeably in coverage.
3. **Some Telefónica per-loop percentages** (70% flapping reduction, 80% faster analyses, 40% fewer capacity issues, >90% reduction in high-load sites, 5% latency improvement) come from [tecknexus](https://tecknexus.com/telefonica-level-4-network-automation-achievements-with-ai-digital-twin/), a secondary source. Telefónica's own 18 February 2026 press release lists the 12 L4 use cases with **no percentage benefit figures at all**.
4. **AIS's "80–90% traffic-loss reduction in extreme scenarios."** The 90% figure appears in the TM Forum AN Journey Guide; an 80% variant appears in Mobile World Live **partner content**, which is operator/vendor-supplied marketing rather than independent reporting.
5. **Vodafone Oman's Zero-Touch SOC numbers and Vodafone's CSOC n8n figures** come from a trade article and a Substack analysis respectively — plausible and specific, but not primary operator disclosures.
6. **AT&T's "~700,000 AI-driven network changes per day"** and AT&T's explicit "Level 4" target circulate widely in trade coverage but I could not confirm a dated primary AT&T source. The EEIM figures in §5.24 are better attributed and should be used instead.
7. **Comcast's Janus platform outcomes and its agentic fibre-cut rerouting trial** are reported in conference coverage rather than a dated Comcast permalink. The 200 edge centres / 77% self-healing figure is the better-attributed one.
8. **Claro Colombia's "~30% of resolution workflows automated"** was reportedly visible only on a TM Forum staging URL. Treat as provisional.
9. **"Huawei claims L4 ADN deployments with 130+ operators."** Vendor-claimed aggregate with no scenario scoping; not usable as evidence of 130 autonomous networks.
10. **Market-sizing figures** for "the autonomous networks market" from Mordor, Grand View, Fortune Business Insights, Technavio and MarketsandMarkets are **deliberately excluded**. Their totals for the same market and year differ by multiples with no reconcilable methodology, and they will not survive CFO scrutiny.
11. **Truck-roll and energy percentages attributed to Telefónica and TELUS in third-party market reports** could not be traced to operator disclosures. The only TELUS AI energy figure I could verify from TELUS itself is **~12% electricity reduction in a small data-centre pilot** with the Vector Institute.
12. **Operators with no public autonomy position found**, despite searching: WOM Chile, Oi, Antel, Altice USA (note: **Altice Labs of Portugal is a different company** and does publish AN work — do not conflate them), Millicom/Tigo, Movistar Chile, Telcel, and the Iranian operators (MCI/Hamrahe Aval, Irancell, Rightel, TCI). Absence of a published position is not evidence of absence of a programme.
13. **Orange Pikeo.** Frequently cited as Orange's fully autonomous cloud-native experimental network, and it does appear in Orange's own narrative as the innovation vehicle that preceded the Network Integration Factory, but I did not land a primary Orange page for it in this pass.
14. **Energy-saving percentages generally are the most abused metric in this field.** Published figures differ in denominator (radio unit power only, whole site including cooling, or whole network), scope (a few sleeping cells at 3am vs. a fleet average), baseline (against an un-optimised network vs. one already running basic sleep features) and duration (a one-week trial vs. an annualised production figure). A "30%" and a "6%" claim may describe the same technology. Always ask for denominator, scope, baseline and duration.
15. **Alarm-reduction percentages have the same structural problem.** An 80–95% reduction says as much about how noisy the input stream was as about the algorithm. Operators with the worst fault management report the most impressive reductions.

---

## 13. Link index

**TM Forum — the core references**
- [Autonomous Networks Mission](https://www.tmforum.org/missions/autonomous-networks)
- [AN Resources — levels, the ANLAV validation table, and the standards library](https://www.tmforum.org/topics/an-resources/)
- [AN solution packs — the scenario catalogue, ANLET/ANLAV and prices](https://www.tmforum.org/oda/solutions/anl-solution-packs)
- [AN Level 4 Industry Blueprint / AN Journey Guide, Nov 2024 (PDF, full text)](https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf)
- [A regional guide to autonomous networks progress, June 2025 (PDF)](https://info.tmforum.org/rs/021-WLD-815/images/TM_Forum_-_A_regional_guide_to_autonomous_networks_progress.pdf)
- [Scaling to AN Level 4 to unlock network value, 16 June 2026](https://inform.tmforum.org/research-and-analysis/reports/scaling-to-an-level-4-to-unlock-network-value)
- [Assessing CSPs' progress towards Level 4 autonomous networks, 18 March 2026](https://inform.tmforum.org/research-and-analysis/reports/assessing-csps-progress-towards-level-4-autonomous-networks)
- [How telcos worldwide are implementing AN — the benchmark survey, 15 April 2026](https://inform.tmforum.org/features-and-opinion/how-telcos-worldwide-are-implementing-an)
- [AN Leadership Forum spotlights Level 4 shift, 25 June 2026 — the DTW Ignite 2026 certificate list](https://www.tmforum.org/news-insight/newsroom/autonomous-networks-leadership-forum-spotlights-level-4-shift)
- [TM Forum accelerates industry momentum — the Innovate Asia 2025 certificate list](https://www.tmforum.org/news-insight/newsroom/tm-forum-accelerates-industry-momentum-toward-autonomous-networks)
- [ANLAV launch and the three initiatives, June 2025](https://www.fierce-network.com/newswire/tm-forum-launches-first-industry-validation-autonomous-network-progress)
- [DTW Ignite 2026 Catalyst awards — the full portfolio with operator champions](https://www.tmforum.org/catalysts/awards/DTW%20Ignite%202026-2026)
- [DTW Ignite 2026 Catalyst awards newsroom summary](https://www.tmforum.org/news-insight/newsroom/dtw-ignite-2026-celebrates-catalyst-awards)
- [Catalyst C26.0.995 — A2A-T, China Mobile's Dark NOC results](https://www.tmforum.org/catalysts/projects/C26.0.995)
- [Catalyst C25.5.862 — "Make ANL4 real," the IOH business case](https://www.tmforum.org/catalysts/projects/C25.5.862/make-anl4-real)
- [e& UAE and TM Forum strategic blueprint, 19 June 2026](https://www.tmforum.org/news-insight/newsroom/e-and-tm-forum-announce-strategic-blueprint-for-autonomous-networks-in-the-ai-era)
- [IG1218G — Orange Practice on Autonomous Networks](https://www.tmforum.org/resources/how-to-guide/orange-practice-on-autonomous-networks-v1-0-0-ig1218g/)
- [AI-native networks and autonomous cores](https://inform.tmforum.org/features-and-opinion/ai-native-networks-and-autonomous-cores-how-telecoms-is-re-architecting-the-network-for-the-ai-era)
- [Level 4 autonomy starts with showing the value](https://inform.tmforum.org/research-and-analysis/proofs-of-concept/level-4-autonomy-starts-with-showing-the-value)

**Operators**
- [Telefónica — 12 Level 4 use cases, 18 Feb 2026](https://www.telefonica.com/en/communication-room/press-room/telefonica-accelerates-transformation-autonomous-networks-reaches-12-level-4-cases/) · [PDF](https://www.telefonica.com/en/wp-content/uploads/sites/5/2026/02/pr_telefonica_autonomous_networks-.pdf) · [Mobile Europe](https://www.mobileeurope.co.uk/telefonica-reaches-level-4-an-in-12-use-cases-across-brazil-germany-spain/) · [Computer Weekly](https://www.computerweekly.com/news/366639294/Telefonica-accelerates-its-transformation-to-autonomous-networks) · [DTW Ignite 2026 project set](https://www.telefonica.com/en/communication-room/press-room/telefonica-strengthens-leadership-autonomous-networks-dtw-ignite-2026-receives-global-recognition-tm-forum/) · [NOA blog](https://www.telefonica.com/en/communication-room/blog/driving-network-incident-resolution-ai-agents-llms/)
- [Deutsche Telekom — MINDR](https://www.telekom.com/en/media/media-information/archive/mindr-ai-agents-in-the-network-1102724) · [RAN Guardian detail](https://www.telekom.com/en/media/media-information/archive/ai-agents-for-mobile-network-1099054) · [MWC 2026 MINDR factsheet (PDF)](https://mwc.telekom.com/downloads/DT_MWC2026_Factsheet_MINDR.pdf) · [O-RAN Town whitepaper (PDF)](https://www.telekom.com/resource/blob/1026848/c75d63ea6a638d02cf56bcb3ebe33c0c/dl-230220-o-ran-en-data.pdf)
- [Verizon — Architecting network autonomy](https://www.verizon.com/about/news/verizon-architecting-network-autonomy) · [Light Reading](https://www.lightreading.com/network-automation/verizon-unleashes-ai-agents-in-the-network-but-keeps-humans-in-the-loop) · [Fierce Network](https://www.fierce-network.com/cloud/verizon-we-are-pushing-hard-toward-level-4-autonomy-critical-segments) · [Fierce on the 85% claim](https://www.fierce-network.com/wireless/verizon-surprises-55k-phone-net-adds-q1) · [DCD](https://www.datacenterdynamics.com/en/news/verizon-turnaround-gathers-momentum-as-ceo-reiterates-companys-ai-vision/) · [RCR analyst piece](https://rcrtech.com/analyst-angle/verizon-cognitive-automation/)
- [T-Mobile US — Winter Storm Fern, 4 May 2026](https://www.businesswire.com/news/home/20260504272270/en/Every-Second-Counts-T-Mobile-Advances-a-Stronger-Smarter-More-Resilient-Network-for-Americans) · [Fierce at MWC 2026](https://www.fierce-network.com/wireless/mwc-t-mobile-cto-talks-big-autonomous-network-ambitions)
- [NTT DOCOMO — commercial agentic AI, 25 Feb 2026](https://www.docomo.ne.jp/english/info/media_center/pr/2026/0225_01.html) · [AWS, 2 Mar 2026](https://press.aboutamazon.com/aws/2026/3/ntt-docomo-launches-commercial-5g-core-network-on-aws) · [AWS Database Blog on the twin graph](https://aws.amazon.com/blogs/database/beyond-correlation-finding-root-causes-using-a-network-digital-twin-graph-and-agentic-ai/)
- [AT&T — EEIM outcomes](https://africa.businessinsider.com/news/atandt-built-an-ai-system-to-prevent-network-outages-it-reduced-customer-downtime-by/mccs858)
- [BT Group + AWS, 20 Aug 2025](https://press.aboutamazon.com/aws/2025/8/bt-group-extends-agreement-with-aws-to-deliver-smarter-faster-more-reliable-services-for-customers) · [TelcoTitans on re:Invent 2025](https://www.telcotitans.com/btwatch/bt-seeks-to-bring-self-healing-network-vision-to-life-with-a-little-help-from-aws/9974.article) · [Appledore on BT](https://appledoreresearch.com/report/bt-autonomous-networks-and-aws/)
- [Vodafone CIAS](https://www.telcotitans.com/vodafonewatch/vodafone-global-noc-goes-cloud-native-readying-for-genai/8171.article) · [Field Technician Assist](https://www.telcotitans.com/vodafonewatch/case-study-vodafone-seeing-tangible-ai-success-in-the-field/9584.article) · [Celfocus case study](https://www.celfocus.com/case-studies/vodafone-transforming-field-services-to-boost-customer-trust) · [Vodafone Oman Zero-Touch SOC](https://www.telecomreview.com/articles/telecom-operators/26173-vodafone-oman-building-the-next-generation-of-cyber-defense/) · [Vodafone energy-saving trial](https://www.vodafone.com/news/newsroom/technology/vodafone-trial-of-energy-saving-5g-technology-dials-up-resilience)
- [Orange — agentic AI maturity path](https://www.rcrwireless.com/20260714/carriers/agentic-ai-orange-says) · [Orange on AN, Level 4 results (video)](https://www.youtube.com/watch?v=yXgKJrwZ-Mo) · [Orange results presentation (PDF)](https://mastermedia.dam-broadcast.com/pm_12751_454_454158-t4ajl82jj9.pdf) · [Orange L4-by-2025 commitment, Feb 2023](https://inform.tmforum.org/features-and-opinion/orange-sets-ambitious-autonomous-network-operation-goals) · [Orange L4 plans](https://inform.tmforum.org/features-and-opinion/orange-pursues-greater-service-agility-with-l4-autonomous-network-plans) · [country-specific approach](https://inform.tmforum.org/features-and-opinion/orange-takes-country-specific-approach-to-network-autonomy)
- [China Mobile — Li Huidi keynote, AN L4 powering the IQ era](https://capacityglobal.com/news/china-mobile-evp-li-huidi-an-l4-powering-the-iq-era/)
- [Indosat Ooredoo Hutchison — AI overhaul and capex](https://www.fierce-network.com/wireless/indosat-using-ai-overhaul-its-operations-heres-how)
- [AIS — Climate Actions, the energy numbers](https://sustainability.ais.co.th/en/sustainability-priorities/act-on-climate/climate-actions)
- [DNB Malaysia + Ericsson — world-first L4 validation](https://www.telecomtv.com/content/network-automation/dnb-and-ericsson-secure-tm-forum-s-world-first-validation-of-level-4-autonomy-for-5g-service-assurance-54093/) · [Light Reading](https://www.lightreading.com/network-automation/dnb-secures-level-4-automation-validation-for-5g-network) · [Fierce Network](https://www.fierce-network.com/wireless/ai-driven-intent-based-automation-works-malaysia-dnbs-live-5g-network)
- [Cirion + Grokstream](https://www.fierce-network.com/broadband/cirion-turns-agentic-ai-optimize-its-latin-america-network) · [Grokstream release, 19 May 2026](https://www.grokstream.com/grokstream-selected-by-cirion)
- [Comcast and AT&T at Network X Americas, May 2026](https://techblog.comsoc.org/2026/05/29/network-x-americas-att-and-comcast-reveal-huge-ai-network-impacts-on-their-operations/)
- [Jio — ODA implementation results](https://telecomtalk.info/jio-achieves-30percent-cost-reduction-oda-implementation/1001417/)

**Vendors and platforms**
- [Huawei Autonomous Driving Network (ADN)](https://carrier.huawei.com/en/adn) · [Dark NOC award with China Mobile](https://www.huawei.com/en/news/2025/6/DTW-dark-noc-award) · [OpenAN project launch, 30 June 2026](https://www.huawei.com/en/news/2026/6/openan-project) · [AUTINOps at MWC 2026](https://www.huawei.com/en/news/2026/3/mwc-ai-solution)
- [Ericsson–Nokia autonomous networks collaboration, 1 Mar 2026](https://www.ericsson.com/en/press-releases/2026/3/ericsson-and-nokia-strengthen-cooperation-to-accelerate-towards-autonomous-networks) · [Nokia's version](https://www.nokia.com/newsroom/nokia-and-ericsson-strengthen-cooperation-to-accelerate-towards-autonomous-networks/) · [SDxCentral](https://www.sdxcentral.com/news/mwc-brings-nokia-and-ericsson-closer-on-autonomous-networks/)
- [Ericsson Managed Services / Operations Engine](https://www.ericsson.com/en/managed-services) · [AI and intent-based operations](https://www.ericsson.com/en/managed-services/ai-intent-based-operations)
- [Nokia + AWS agentic AI network slicing with du and Orange](https://www.nokia.com/newsroom/nokia-and-aws-showcase-industry-first-agentic-ai-powered-network-slicing-with-du-and-orange/) · [Nokia Autonomous Networks agent library, 23 June 2026](https://www.nokia.com/newsroom/nokia-advances-autonomous-networks-portfolio-with-upgraded-agentic-ai-capabilities-dtw26-a/)
- [Google Cloud — autonomous networks at MWC 2026](https://cloud.google.com/blog/topics/telecommunications/autonomous-networks-at-mwc-2026)
- [ZTE Autonomous Networks White Paper 2026 (PDF)](https://www.zte.com.cn/content/dam/zte-site/res-www-zte-com-cn/mediares/zte/service/ZTE%20Autonomous%20Networks%20White%20Paper%202026%20(EN).pdf)
- [Solo.io — Zero-Trust Agents for Autonomous Networks](https://www.solo.io/blog/zero-trust-agents-for-autonomous-networks-winning-best-moonshot-catalyst-at-dtw-ignite-2026)
- [Huawei on OpenAN via SDxCentral](https://www.sdxcentral.com/news/huawei-autonomous-networks-framework-canonized-for-telco-agent-proliferation/)
- [TelecomTV — L4 approaches first commercial deployments](https://www.telecomtv.com/content/network-automation/l4-autonomous-networks-approach-first-commercial-deployments-52769/)

**Analysts and industry bodies**
- [McKinsey — Issue Brief: AI-driven telecom networks, 27 Feb 2026](https://www.mckinsey.com.br/industries/technology-media-and-telecommunications/our-insights/issue-brief-ai-driven-telecom-networks)
- [Capgemini Research Institute — Networks with intelligence](https://www.capgemini.com/insights/research-library/autonomous-networks/) · [full report PDF](https://www.capgemini.com/wp-content/uploads/2025/09/CRI_Autonomous-Network_Final.pdf) · [Capgemini + TELUS, Feb 2026](https://www.capgemini.com/news/press-releases/capgemini-and-telus-to-accelerate-towards-autonomous-telecommunications-networks/)
- [STL Partners — Achieving next-level network autonomy](https://stlpartners.com/research/achieving-next-level-network-autonomy/) · [full PDF via Nokia](https://www.nokia.com/asset/i/214230/)
- [Appledore — Agentic AI: Advancing Autonomous Networks](https://appledoreresearch.com/report/agentic-ai-advancing-autonomous-networks/) · [Network Automation Software forecast 2026–2030](https://appledoreresearch.com/report/network-automation-software-nas-market-forecast-2026-2030/)
- [Omdia / Cisco — Automation and AI for transport networks (PDF)](https://www.cisco.com/c/dam/en/us/products/collateral/service-provider/omdia-automation-and-ai-for-transport-networks-white-paper.pdf) · [Light Reading on the agentic findings](https://www.lightreading.com/ai-machine-learning/omdia-survey-results-the-rise-of-agentic-ai-in-transport-networks)
- [Heavy Reading / Omdia AIOps survey via Light Reading](https://www.lightreading.com/ai-machine-learning/trust-ai-agents-and-chasing-the-autonomous-network-dream)
- [Dell'Oro — Level 4 Autonomous RAN: from vision to early reality](https://www.delloro.com/level-4-autonomous-ran-from-vision-to-early-reality/)
- [GSMA Intelligence — Global Mobile Trends 2026](https://www.gsmaintelligence.com/research/global-mobile-trends-2026)
- [Nvidia — State of AI in Telecommunications 2026](https://blogs.nvidia.com/blog/ai-in-telco-survey-2026/)
- [Analysys Mason — the case for NOC–SOC convergence](https://www.analysysmason.com/research/content/short-reports/noc-soc-convergence/) · [why it is becoming a strategic priority](https://www.analysysmason.com/research/content/articles/noc-soc-convergence-strategy/)
- [RCR Wireless — The road to Level 4, part 1](https://www.rcrwireless.com/20260519/carriers/road-to-level-4-point-solutions-wall-to-wall-autonomy-tm-forum) · [part 2](https://www.rcrwireless.com/20260520/carriers/universal-blueprint-snowflake-telcos-ai-revolution)
- [Light Reading — Autonomy in action: achieving L4 networks at scale](https://www.lightreading.com/network-platforms/autonomy-in-action-achieving-l4-networks-at-scale)
- [Fierce Network — telcos hit the Level 4 milestone](https://www.fierce-network.com/cloud/telcos-hit-level-4-autonomous-network-milestone-says-tm-forum)
- [MapYourTech — Challenges in achieving TM Forum Level 4 and above](https://mapyourtech.com/challenges-in-achieving-tm-forum-level-4-and-above-autonomous-networks/)
- [TelcoForge — TM Forum CTO on AI and autonomous networks](https://telcoforge.com/news/networks/tm-forum-cto-ai-poses-challenge-to-autonomous-networks/)

**Standards**
- [TM Forum Autonomous Networks Manifesto](https://www.tmforum.org/autonomous-networks-manifesto/) · [the original 2019 AN whitepaper that defined L0–L5 (PDF)](https://www.tmforum.org/wp-content/uploads/2019/05/22553-Autonomous-Networks-whitepaper.pdf)
- [ETSI GS ZSM 009-1 — Closed-Loop Automation, Part 1: Enablers (PDF)](https://www.etsi.org/deliver/etsi_gs/ZSM/001_099/00901/01.01.01_60/gs_ZSM00901v010101p.pdf) — governance is clause 8.1, coordination clause 8.2
- [ETSI GS ZSM 009-2 — Part 2: Solutions for automation of E2E service and network management use cases (PDF)](https://www.etsi.org/deliver/etsi_gs/ZSM/001_099/00902/01.01.01_60/gs_ZSM00902v010101p.pdf)
- [ETSI GR ZSM 020 — Study on the Utilization of Agents in Autonomous Networks (PDF)](https://www.etsi.org/deliver/etsi_gr/ZSM/001_099/020/01.01.01_60/gr_zsm020v010101p.pdf)
- [ETSI GS ZSM 016 — Intent-driven closed loops (PDF)](https://www.etsi.org/deliver/etsi_gs/ZSM/001_099/016/01.01.01_60/gs_ZSM016v010101p.pdf) · [GS ZSM 018 — Network digital twin (PDF)](https://www.etsi.org/deliver/etsi_gs/ZSM/001_099/018/01.01.01_60/gs_ZSM018v010101p.pdf) · [GS ZSM 012 — AI enablers (PDF)](https://www.etsi.org/deliver/etsi_gs/ZSM/001_099/012/01.01.01_60/gs_ZSM012v010101p.pdf) · [GS ZSM 014 — security (PDF)](https://www.etsi.org/deliver/etsi_gs/ZSM/001_099/014/01.01.01_60/gs_ZSM014v010101p.pdf)
- [ETSI EN 304 223 — Securing AI: baseline cyber security requirements for AI models and systems (PDF)](https://www.etsi.org/deliver/etsi_en/304200_304299/304223/02.01.01_60/en_304223v020101p.pdf)
- [ETSI GS ENI 005 — ENI system architecture (PDF)](https://www.etsi.org/deliver/etsi_gs/ENI/001_099/005/04.01.01_60/gs_ENI005v040101p.pdf)
- 3GPP version directories: [TS 28.312 intent](https://www.etsi.org/deliver/etsi_ts/128300_128399/128312/) · [TS 28.313 SON](https://www.etsi.org/deliver/etsi_ts/128300_128399/128313/) · [TS 28.104 MDA](https://www.etsi.org/deliver/etsi_ts/128100_128199/128104/) · [TS 28.105 AI/ML mgmt](https://www.etsi.org/deliver/etsi_ts/128100_128199/128105/) · [TS 28.535](https://www.etsi.org/deliver/etsi_ts/128500_128599/128535/) · [TS 28.536](https://www.etsi.org/deliver/etsi_ts/128500_128599/128536/) · [TS 28.530](https://www.etsi.org/deliver/etsi_ts/128500_128599/128530/) · [TS 28.531](https://www.etsi.org/deliver/etsi_ts/128500_128599/128531/) · [TS 28.541](https://www.etsi.org/deliver/etsi_ts/128500_128599/128541/) · [TS 23.288 NWDAF](https://www.etsi.org/deliver/etsi_ts/123200_123299/123288/)
- [3GPP TR 28.909 — study on evaluation of AN levels (PDF)](https://www.etsi.org/deliver/etsi_tr/128900_128999/128909/18.00.00_60/tr_128909v180000p.pdf) · [TR 37.817 — AI/ML for NG-RAN, archive](https://www.3gpp.org/ftp/Specs/archive/37_series/37.817/)
- [3GPP TS 28.313 — SON for 5G, direct PDF](https://www.etsi.org/deliver/etsi_TS/128300_128399/128313/19.02.00_60/ts_128313v190200p.pdf) · [TS 23.288 — NWDAF, direct PDF](https://www.etsi.org/deliver/etsi_TS/123200_123299/123288/19.05.00_60/ts_123288v190500p.pdf)
- ITU-T: [Y.3061 AN architecture framework](https://www.itu.int/rec/T-REC-Y.3061-202312-I/en) · [Y.3062 trustworthiness evaluation](https://www.itu.int/rec/T-REC-Y.3062-202502-I/en) · [Y.3064 knowledge management](https://www.itu.int/rec/T-REC-Y.3064-202512-I)
- O-RAN release waves: [Nov 2025 → Mar 2026](https://www.o-ran.org/blog/71-new-or-updated-o-ran-technical-documents-released-since-november-2025) · [Mar 2026 → Jun 2026](https://www.o-ran.org/blog/59-new-or-updated-o-ran-technical-documents-released-since-march-2026)
- [LF Networking — Architecting Autonomy: agentic AI in networking, Feb 2026 (PDF)](https://lfnetworking.org/wp-content/uploads/sites/7/2026/02/lfn_agentic_ai_2026.pdf) · [Sylva AI whitepaper, Apr 2026 (PDF)](https://sylvaproject.org/wp-content/uploads/sites/33/2026/04/sylva_wp_ai_sylva_project_ecosystem042226.pdf)

**Labour**
- [CWA–AT&T 2026 Tentative Agreement summary (PDF)](https://cwa4900.org/wp-content/uploads/2026/02/2026-TA-Summary.pdf)

---

*Compiled August 2026. The ANLAV validation table in §2 was read directly from the TM Forum AN Resources page on 1 August 2026 and is the authoritative list as of that date; TM Forum updates it as new validations are published, so re-check it before presenting.*
