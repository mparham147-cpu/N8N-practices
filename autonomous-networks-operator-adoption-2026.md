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
