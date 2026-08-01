# Autonomous Networks in Telecom: Global Real-World Use Cases

**Purpose:** Persuasion brief for operators across Core, RAN, SOC/NOC, Transport/IP, Planning, Fault Management, and related departments.  
**Sources:** TM Forum, operator press rooms, vendor case studies (Huawei, Ericsson, Nokia, Capgemini, Google Cloud, Red Hat), and public ANLAV validations.  
**Note on maturity:** Almost no operator is fully autonomous end-to-end. Leading firms have **Level 3–4 autonomy in specific high-value scenarios**, with group roadmaps to Level 4 by ~2028–2030.

---

## 1. What “Autonomous Network” means (non-technical)

Think of a traditional telecom network like a city managed only by humans watching dashboards and fixing problems after citizens complain.

An **Autonomous Network (AN)** is like giving that city a smart control system that can:

1. **Sense** what is happening (alarms, traffic, customer experience)
2. **Analyze** root causes across radio, core, transport, IP, cloud
3. **Decide** what to do (reroute, reset, resize, save energy, open a ticket)
4. **Act** automatically within human-defined policies
5. **Learn** from results and improve next time

Industry goal (TM Forum): **Zero-X operations**
- **Zero wait** — services activate immediately
- **Zero touch** — minimal manual work
- **Zero trouble** — problems fixed before customers notice

### TM Forum autonomy levels (simple car analogy)

| Level | Name (practical) | Who decides? | Reality today |
|------|-------------------|--------------|---------------|
| L0 | Fully manual | Humans do everything | Legacy ops |
| L1 | Assisted | Tools help humans | Basic scripts/dashboards |
| L2 | Partial autonomy | Rules automate some tasks | Common today |
| L3 | Conditional autonomy | System acts, humans supervise | Many leaders here |
| **L4** | **High autonomy** | **System predicts & acts with little human help** | **Live in selected scenarios** |
| L5 | Full autonomy | System sets its own goals | Future / rare |

**Key point for persuasion:** Autonomy is measured **per scenario** (e.g., “RAN fault management”), not as one score for the whole company.

Primary TM Forum links:
- https://www.tmforum.org/missions/autonomous-networks
- https://www.tmforum.org/oda/solutions/anl-solution-packs
- https://inform.tmforum.org/research-and-analysis/reports/an-level-4-industry-blueprint-high-value-scenarios-11-24
- PDF blueprint: https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf

Industry signal (TM Forum 2026 survey): **81% of operators aim for Level 4+ by 2030**; ~100 ANLAV certificates issued since mid-2025.

---

## 2. Departments and exact applications (what to sell internally)

| Department | What it is | Autonomous applications | Business value |
|-----------|------------|-------------------------|----------------|
| **RAN** (Radio Access Network) | Cell towers / radio sites that connect phones | Fault detection & self-healing; cell outage compensation; energy saving; quality optimization; parameter auto-tuning | Fewer outages, lower electricity, better mobile experience |
| **Core** | “Brain” of the mobile network (routing, sessions, authentication, 5G Core) | Fault management; stability monitoring; automated design/build; in-service software upgrade; capacity auto-creation | Faster recovery, safer changes, shorter build time |
| **Transport / Optical** | Highways between sites (fiber, DWDM, microwave) | Path optimization; congestion prediction; digital twin planning; link fault prediction | Better SLA, fewer truck rolls |
| **IP / Fixed / Broadband** | Internet routing & home/business fiber | Self-healing IP; latency/capacity auto-adjust; private-line assurance; HBB complaint handling | Better CX, less churn |
| **NOC** (Network Operations Center) | 24/7 operations room | Alarm correlation; root-cause analysis; auto-remediation; AI copilots; “dark NOC” / lights-out ops | Lower OPEX, less night staffing |
| **SOC** (Service/Security Operations — in AN context often “Service Operations Center”) | Customer-experience and/or security ops | Proactive QoE assurance; complaint prediction; customer-impact correlation; closed-loop remediation; security anomaly response | Fewer complaints, faster MTTR, protected high-value customers |
| **Planning & Architecture** | Design future network capacity & topology | AI CAPEX planning; fiber capacity creation; transport planning; digital twin what-if simulation | Smarter investment, fewer design errors |
| **Change / Lifecycle** | Upgrades, config changes, new sites | Config audit; drift detection; automated change validation; base-station integration agents | Fewer human errors, faster rollout |
| **Energy / Sustainability** | Power & carbon for sites/DCs | RAN energy agents; predictive idle-mode; device power optimization | 3–20% energy savings reported in cases |
| **Field Engineering** | Technicians at sites | AI guidance, precise dispatch, remote self-heal first | One site visit instead of many |

### TM Forum high-value scenarios (standard industry checklist)

From TM Forum AN L4 solution packs:
1. Service assurance (4G/5G individual services, home broadband, enterprise private line)
2. Complaint handling (mobile + home broadband)
3. Network planning & design (fixed access, IP, etc.)
4. Fault management (**RAN / Core / Transport / IP**)
5. Network quality optimization (IP, wireless)
6. Energy-efficiency optimization (RAN)
7. Change management (wireless / core)

Links:
- https://www.tmforum.org/oda/solutions/anl-solution-packs
- https://www.tmforum.org/resources/introductory-guide/ig1401-tm-forum-an-journey-guide-level-4-industry-blueprint-high-value-scenarios-v6-0-0/

---

## 3. Operators using AN now or with published plans

Status legend:
- **LIVE** = commercial / production use case reported
- **VALIDATED** = TM Forum ANLAV certificate publicly mentioned
- **PILOT / PoC** = catalyst, trial, or limited production
- **ROADMAP** = published target (often L4 by 2028–2030)

### A. Asia-Pacific (most advanced commercial scale)

#### 1) China Mobile — China — **LIVE + VALIDATED + industry benchmark**
- **What:** Group-wide Autonomous Networks program (“lights-out / Dark NOC”), multi-agent O&M (A2A-T), digital twins, L4 cases in multiple domains.
- **Applications:** Cross-domain fault handling; RAN energy; IP fault mgmt; service assurance; network optimization; night-shift automation.
- **Reported results:**
  - O&M efficiency +10–20%; service opening −30–50%; energy −3–5% (earlier Huawei/TMF case)
  - Later A2A-T results: fault handling hours→minutes; dispatch −22.4%; recovery −16.45%; night staffing −36%; >90% alarm auto-diagnosis; >¥20M annual OPEX savings claimed in catalyst materials
- **Partners:** Huawei, AsiaInfo, OpenAN / Linux Foundation ecosystem
- **Links:**
  - https://www.tmforum.org/wp-content/uploads/2021/09/AutonomousOps_China-Mobile-and-Huawei-case-study.pdf
  - https://www.tmforum.org/catalysts/projects/C26.0.995
  - https://www.tmforum.org/news-insight/newsroom/autonomous-networks-leadership-forum-spotlights-level-4-shift

#### 2) China Telecom — China — **LIVE + VALIDATED**
- **What:** Cloud–network integration AN; own LLM in maintenance; L3.6 overall cloud-network ops claimed; L4 best-practice guidebook at TM Forum.
- **Applications:** Cloud-network O&M; fault resolution with LLM (+30% efficiency claimed); private-line / vertical autonomous ops; digital twin for major events; metro cloud (vBRAS).
- **Links:**
  - https://www.tmforum.org/resources/guidebook/ig1218k-china-telecom-best-practices-for-level-4-autonomous-cloud-network-om-v1-0-0/
  - https://www.tmforum.org/catalysts/projects/C23.0.576/atlas-telco-autonomous-operations-for-verticals-phase-ii

#### 3) China Unicom — China — **LIVE + VALIDATED**
- **What:** All-optical private line automation; RAN/Core fault management validations.
- **Applications:** Enterprise optical private line CX; RAN fault mgmt; Core fault mgmt.
- **Links:**
  - TM Forum L4 blueprint (China Unicom private-line chapter): https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf
  - https://www.tmforum.org/news-insight/newsroom/tm-forum-accelerates-industry-momentum-toward-autonomous-networks

#### 4) AIS — Thailand — **LIVE + VALIDATED (highest early RAN ratings)**
- **What:** Huawei IntelligentRAN + AUTIN; ANL ~3.2 in RAN fault management (among first certified); L4 target for high-value scenarios by 2025.
- **Applications:** RAN fault prediction/management; cell outage detection & compensation (CODC) nationwide (~60,000 cells); radio energy-saving agent; FME assistant; complaint & cross-domain fault agents (planned/rolling out).
- **Links:**
  - https://www.mobileworldlive.com/huawei-empowers-ais-thailand-to-achieve-tm-forum-certification-for-industrys-highest-level-of-autonomous-networks/
  - https://www.huawei.com/en/media-center/transform/20/08-ais-thailand
  - https://www.telecomrevieweurope.com/articles/exclusive-interviews/from-intelligence-to-autonomy-huawei-and-ais-discuss-the-next-evolution-of-autonomous-networks/
  - https://www.mobileworldlive.com/ais-sets-blueprint-for-autonomous-network-level-4/

#### 5) Indosat Ooredoo Hutchison (IOH) — Indonesia — **LIVE + VALIDATED**
- **What:** TM Forum Catalyst “Make AN Level 4 Real” with Huawei, China Mobile, Vodafone Turkey, Telenor.
- **Applications:** Cross-domain fault management; private-line QA; RAN energy optimization.
- **Results:** ~40% alarms/incidents resolved without humans; NOC efficiency +20%; MTTR −15%; ~USD 2M annual ops savings cited.
- **Links:**
  - https://inform.tmforum.org/research-and-analysis/proofs-of-concept/level-4-autonomy-starts-with-showing-the-value

#### 6) Telkomsel — Indonesia — **LIVE / DESIGNED (AN L3.5 architecture) + VALIDATED**
- **Applications:** CPRI optical link fault prediction/prevention; AN L3.5 architecture design published in TM Forum blueprint.
- **Link:** https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf

#### 7) SoftBank — Japan — **LIVE / VERIFICATION + VALIDATED**
- **Applications:** Multi-AI-agent platform for base-station integration ops; Autonomous Thinking Distributed Core Routing (AI route selection; latency 41.9→27.4 ms in verification); Large Telecom Model (sovereign GenAI).
- **Links:**
  - https://www.softbank.jp/en/corp/news/press/sbkk/2026/20260312_02/
  - https://www.softbank.jp/en/corp/news/press/sbkk/2026/20260311_01/
  - https://www.softbank.jp/en/corp/technology/research/topics/221/

#### 8) NTT DOCOMO — Japan — **LIVE**
- **Applications:**
  - Nokia MantaRay AutoPilot for intent-based RAN optimization (targets AN L4); cycle as fast as ~15 minutes
  - NEC/AWS Agentic AI automated 5G Core design & construction (~80% shorter construction time claimed)
- **Links:**
  - https://www.docomo.ne.jp/english/info/media_center/pr/2026/0622_00.html
  - https://www.docomo.ne.jp/english/info/media_center/pr/2026/0302_00.html

#### 9) Rakuten Mobile — Japan — **VALIDATED**
- Listed among ANLAV recipients (DTW Ignite 2026 cohort).
- https://www.tmforum.org/news-insight/newsroom/autonomous-networks-leadership-forum-spotlights-level-4-shift

#### 10) LG Uplus — South Korea — **VALIDATED**
- Scenarios cited: Core Network Stability; Core Fault Management; RAN Fault Management (partial).
- https://www.linkedin.com/posts/tm-forum_time-for-a-quarterly-update-last-quarter-activity-7413882006083641344-GgKn

#### 11) Chunghwa Telecom — Taiwan — **VALIDATED**
- ANLAV cohort 2026.
- https://www.tmforum.org/news-insight/newsroom/autonomous-networks-leadership-forum-spotlights-level-4-shift

#### 12) True Corporation — Thailand — **VALIDATED**
- RAN Energy Efficiency Optimization; Service Assurance.
- Same LinkedIn/TM Forum quarterly update as above.

#### 13) Globe Telecom — Philippines — **VALIDATED / ASSESSED**
- Participated in AN assessments and ANLAV awards.
- https://www.tmforum.org/news-insight/newsroom/tm-forum-accelerates-industry-momentum-toward-autonomous-networks

#### 14) Digital Nasional Berhad (DNB) — Malaysia — **VALIDATED**
- Service Assurance (individual services).
- https://www.tmforum.org/news-insight/newsroom/tm-forum-accelerates-industry-momentum-toward-autonomous-networks

#### 15) HKT — Hong Kong — **CASE STUDY (energy/sustainability)**
- Network evolution for sustainability in TM Forum L4 blueprint.
- https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf

#### 16) nbn — Australia — **VALIDATED**
- NBNCo Ltd listed in ANLAV awards 2026.
- https://www.tmforum.org/news-insight/newsroom/autonomous-networks-leadership-forum-spotlights-level-4-shift

#### 17) Telstra — Australia — **PILOT / LIVE DEMO + ROADMAP**
- AI self-healing telco cloud with Red Hat, Dell, Cisco: detect outage and shift apps to healthy infrastructure in minutes.
- https://www.telstra.com.au/exchange/telstra-advanced-autonomous-networks-ambition-through-breakthrou
- https://www.redhat.com/en/blog/zero-touch-future-enabling-telstras-path-fully-autonomous-self-healing-network

---

### B. Europe

#### 18) Telefónica Group (Spain / O2 Germany / Vivo Brazil) — **LIVE (12× L4 use cases) + ROADMAP L4 by 2030**
- Program: **Autonomous Network Journey (ANJ)** since 2021.
- Target: average autonomy **3.75 by 2028**, **Level 4 by 2030** (Spain, Brazil, Germany).
- **12 operational Level 4 use cases (end-2025):**
  1. Vivo AI autonomous network capacity creation (Fractal)
  2. O2 Germany transport digital twin (NetOptimizer)
  3. Telefónica Spain IP weakness autonomous detect/resolve
  4. Vivo virtualized 5G Core autonomous detect/resolve
  5. Telefónica Spain Smart CAPEX fiber planning
  6. O2 Germany intelligent transmission planning
  7. Telefónica Spain NetCheck error-free IP software changes
  8. Telefónica Spain NetCheck intelligent IP configuration
  9. Vivo Fractal II client fiber capacity creation
  10. O2 Germany ops analytics / ticketing / diagnostics virtual assistant
  11. O2 Germany 5G Core in-service software upgrade
  12. O2 Germany multi-domain 4G/5G customer-level correlation (impact, anomalies, root cause)
- Domains measured: Fixed Access, Mobile Access, Transport, IP, Core, Telco Cloud × Planning/Testing/Deployment/Operations.
- **Links:**
  - https://www.telefonica.com/en/communication-room/press-room/telefonica-accelerates-transformation-autonomous-networks-reaches-12-level-4-cases/

#### 19) MasOrange (Orange Spain JV) — **LIVE commercial L4 IP network (Europe first claim)**
- Huawei collaboration; deployed in Alicante & Valencia (May 2025), national rollout planned.
- Applications: predictive self-healing IP; auto latency/speed/capacity adjustment; Network Digital Twin + SRv6; CX protection before customer impact.
- Claims TM Forum validation of high-value use cases.
- **Links:**
  - https://blog.masorange.es/masorange/masorange-primer-operador-en-europa-en-desplegar-una-red-comercial-a-gran-escala-autonoma-de-nivel-4-asistida-por-inteligencia-artificial/
  - https://masorange.es/wp-content/uploads/2025/05/2025.05.07_Red-Autonoma-de-nivel-4.pdf
  - https://blog.huawei.com/en/post/2025/11/12/level-4-autonomous-networks-resilience-optimization-agility-live-operator-deployments

#### 20) Orange Group — **LIVE / TRANSFORMING + MULTI-COUNTRY ASSESSMENT**
- AI copilots/agents for O&M; multi-country AN evaluations (TM Forum pilot).
- https://blog.huawei.com/en/post/2025/11/12/level-4-autonomous-networks-resilience-optimization-agility-live-operator-deployments
- https://inform.tmforum.org/research-and-analysis/reports/leveling-up-achieving-level-3-autonomous-networks-and-beyond

#### 21) Vodafone Group — **LIVE maturity + ROADMAP L4**
- Germany: **AN Level 3.4** in **cross-domain Fault & Incident Management** (Capgemini / TM Forum method).
- Turkey: Catalyst participant for L4 use cases.
- Group: white paper with Google Cloud + TM Forum on self-optimising autonomous networks.
- **Links:**
  - https://www.capgemini.com/news/client-stories/making-autonomous-networks-real-vodafones-journey-to-self-healing-networks/
  - https://www.vodafone.com/news/newsroom/technology/vodafone-google-cloud-tm-forum-unveil-framework-for-self-optimising-autonomous-networks
  - https://inform.tmforum.org/research-and-analysis/proofs-of-concept/level-4-autonomy-starts-with-showing-the-value

#### 22) Deutsche Telekom — Germany — **LIVE / PRODUCTION PATH**
- **RAN Guardian Agent** (agentic AI for RAN quality).
- **MINDR** (Multi-Agentic Intelligent Network Diagnostics & Remediation) with Google Cloud Gemini — cross-domain diagnostics & remediation toward self-healing.
- https://www.telekom.com/en/media/media-information/archive/mindr-ai-agents-in-the-network-1102724

#### 23) Telenor — **PILOT / CATALYST + LEADERSHIP FORUM**
- Participant in Make AN L4 Real Catalyst; speaker at AN Leadership Forum.
- https://inform.tmforum.org/research-and-analysis/proofs-of-concept/level-4-autonomy-starts-with-showing-the-value

#### 24) TDC Net — Denmark — **VALIDATED (earlier cohort)**
- Mentioned among early ANLAV cohort with Indosat/Telkomsel.
- https://www.tmforum.org/news-insight/newsroom/tm-forum-accelerates-industry-momentum-toward-autonomous-networks

#### 25) Elisa — Finland — **ASSESSED**
- Participated in TM Forum AN fault-management evaluations.
- https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf

---

### C. Middle East & Africa

#### 26) e& (Etisalat) — UAE / International — **ROADMAP L4 by 2030 + BLUEPRINT**
- MoU with Huawei, Ericsson, Nokia, Intel; TM Forum-backed.
- 2026 white paper with TM Forum: path to L4/L5 across RAN, Core, Transport, IP, Fixed.
- https://www.eand.com/en/news/28-oct-24-eand-international-huawei-ericsson-nokia-intel-collabo.html
- https://www.tmforum.org/news-insight/newsroom/e-and-tm-forum-announce-strategic-blueprint-for-autonomous-networks-in-the-ai-era

#### 27) stc — Saudi Arabia — **LIVE CASE + VALIDATED**
- Digital-twin cloud-network topology visualization/analysis (TM Forum blueprint).
- ANLAV recipient; Nokia AI MantaRay Autopilot used for high-traffic events (industry reporting).
- https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf
- https://www.tmforum.org/news-insight/newsroom/tm-forum-accelerates-industry-momentum-toward-autonomous-networks

#### 28) MTN Group / MTN South Africa — **LIVE + MoU for L4 + VALIDATED**
- Huawei Xinghe Intelligent ADN: traffic suppression analysis, path optimization, predictive ops under power-outage conditions.
- Group MoU with Huawei targeting AN L4 / agentic networks.
- ANLAV: IP Network Quality Optimization.
- https://blog.huawei.com/en/post/2025/11/12/level-4-autonomous-networks-resilience-optimization-agility-live-operator-deployments
- https://www.mobileeurope.co.uk/mtn-group-signs-mou-with-huawei-to-achieve-l4-autonomous-networks/

#### 29) Ooredoo Kuwait — **VALIDATED**
- https://www.tmforum.org/news-insight/newsroom/tm-forum-accelerates-industry-momentum-toward-autonomous-networks

#### 30) Zain Kuwait — **VALIDATED**
- https://www.tmforum.org/news-insight/newsroom/autonomous-networks-leadership-forum-spotlights-level-4-shift

---

### D. Americas

#### 31) Verizon — USA — **LIVE automation + ROADMAP L4 in critical core segments**
- >70 million autonomous config changes (closed-loop scripts) previously reported; now piloting agent hierarchy (detect→specialize→remediate in <2 minutes claimed).
- GenAI (Anthropic Claude) for engineering/ops; multi-vendor AI orchestration on production platforms; O-RAN path.
- https://www.verizon.com/about/news/verizon-architecting-network-autonomy
- https://www.verizon.com/business/resources/whitepapers/verizon-for-future-ai-powered-networks.pdf

#### 32) T-Mobile USA — **VALIDATED + CATALYST CHAMPION**
- ANLAV recipient; champion in Agentic NOC Catalyst (RAN–transport fault correlation).
- https://www.tmforum.org/news-insight/newsroom/autonomous-networks-leadership-forum-spotlights-level-4-shift
- https://www.tmforum.org/catalysts/projects/C26.0.924/agentic-noc-ainative-operations-for-the-autonomous-telco

#### 33) AT&T — USA — **STRATEGIC / INDUSTRY DISCUSSION**
- Participates in Ericsson autonomous-network executive forums; AI-native traffic/architecture positioning (public commentary/events).
- https://www.ericsson.com/en/ai/autonomous-networks

#### 34) Telefónica Brasil (Vivo) — **LIVE L4 use cases** (see Telefónica)
#### 35) Entel Peru — **VALIDATED**
- https://www.tmforum.org/news-insight/newsroom/autonomous-networks-leadership-forum-spotlights-level-4-shift

#### 36) Antel Uruguay / Telecom Argentina — **ASSESSED**
- TM Forum 2024 pilot assessment participants.
- https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf

---

## 4. Application matrix for persuasion (by department)

Use this table in executive decks: “Peers already automate this.”

| Application | Example operators | Domain |
|------------|-------------------|--------|
| Cross-domain fault self-healing | China Mobile, IOH, Vodafone DE/TR, Telefónica O2 DE, DT MINDR | RAN+IP+Core+Transport |
| RAN fault management / cell outage compensation | AIS, LG Uplus, China Unicom, IOH | RAN |
| Core fault / stability / in-service upgrade | Telefónica Vivo & O2 DE, SoftBank, DOCOMO, LG Uplus, AIS | Core |
| IP autonomous quality / self-heal | MasOrange, MTN, Telefónica Spain, China Telecom | IP |
| Transport digital twin / planning | O2 Germany NetOptimizer, stc, MTN | Transport |
| Energy saving | China Mobile, AIS, True, HKT, IOH catalyst | RAN / sites |
| Complaint handling / CX SOC | AIS, China Unicom private line, TM Forum SOC catalysts | SOC / CX |
| Planning / CAPEX / architecture design | Telefónica Spain Smart CAPEX, O2 DE transmission planning, DOCOMO 5GC AI design | Planning |
| Change / config / software safety | Telefónica NetCheck, Verizon agents, SoftBank site integration | Change mgmt |
| NOC efficiency / dark NOC | China Mobile, IOH, Vodafone, Agentic NOC catalyst (T-Mobile etc.) | NOC |
| Telco cloud self-healing | Telstra (+Red Hat/Dell/Cisco), Telefónica Vivo 5GC | Cloud |
| Security + service closed loop | Emerging via SOC/NOC integration & Cisco/TM Forum frameworks | SOC / SecOps |

---

## 5. Major technology providers (who operators buy from)

| Provider | Role in AN | Notable operator links | Link |
|---------|------------|------------------------|------|
| **Huawei** | ADN / Xinghe / IntelligentRAN / AUTIN / AgenticCore / Network Digital Map | China Mobile, AIS, MasOrange, MTN, IOH, many Asian ANLAV | https://blog.huawei.com/en/post/2025/11/12/level-4-autonomous-networks-resilience-optimization-agility-live-operator-deployments |
| **Ericsson** | Autonomous domains, intent, Intelligent Automation Platform | AT&T/Airtel/Swisscom/Telstra forums; e& MoU | https://www.ericsson.com/en/ai/autonomous-networks |
| **Nokia** | MantaRay SON / AutoPilot | DOCOMO, stc (events) | https://www.docomo.ne.jp/english/info/media_center/pr/2026/0622_00.html |
| **ZTE** | AI RAN / L4 energy & autonomy claims | ANLAV supporting supplier | TM Forum ANLAV news |
| **Cisco** | AN for SPs white paper; L3→L4 use cases (NOC-less, healing agents, config audit) | Industry reference architecture | https://www.cisco.com/c/en/us/solutions/collateral/networking/auton-ntwk-sp-wp.html |
| **Google Cloud** | Autonomous Network Operations framework; Gemini agents | Vodafone, Deutsche Telekom MINDR | https://www.telekom.com/en/media/media-information/archive/mindr-ai-agents-in-the-network-1102724 |
| **Capgemini** | AN maturity assessment & L4 roadmap | Vodafone | https://www.capgemini.com/solutions/autonomous-networks/ |
| **Red Hat / Dell / Cisco (stack)** | OpenShift AI + Ansible self-healing | Telstra | https://www.redhat.com/en/blog/zero-touch-future-enabling-telstras-path-fully-autonomous-self-healing-network |
| **IBM / Makman** | ANLAV supporting assessors/suppliers | Multiple CSPs | TM Forum ANLAV announcements |
| **NEC / AWS** | Agentic AI 5GC design/build | DOCOMO | https://www.docomo.ne.jp/english/info/media_center/pr/2026/0302_00.html |

---

## 6. Quantified benefits you can cite (with caution)

| Source | Metric | Figure |
|--------|--------|--------|
| TM Forum research (mission page) | O&M cost reduction potential | up to **55%** |
| TM Forum | Customer satisfaction uplift potential | up to **71%** |
| TM Forum | Energy savings potential | up to **21%** |
| China Mobile (early case) | O&M efficiency / service opening / energy | +10–20% / −30–50% / −3–5% |
| China Mobile A2A-T catalyst | Night staffing / MTTR / auto-diagnosis | −36% / −25% MTTR / >90% diagnosis |
| IOH Indonesia catalyst | Auto-resolve / NOC / MTTR / savings | ~40% / +20% / −15% / ~$2M |
| Verizon | Closed-loop config changes | >70 million |
| SoftBank verification | Core route latency | 41.9 → 27.4 ms |
| DOCOMO | 5GC construction time | ~−80% |
| Agentic NOC catalyst targets | MTTR/MTTD / escalations / RAN energy | up to −60% / −40% / 15–20% |
| STL Partners via Vodafone materials | Potential upside per operator | ~$800M annually (industry estimate, not a guarantee) |

Always present these as **peer results / potential**, not promises for every market.

---

## 7. How to persuade each department (talking points)

### For CTO / Board
- Peers are not waiting: Telefónica has **12 live L4 cases**; MasOrange claims **commercial L4 IP in Europe**; China Mobile runs **Dark NOC** economics; **81% of CSPs target L4 by 2030**.
- AN is now a **revenue/experience story**, not only cost cutting (TM Forum Leadership Forum 2026).

### For RAN leadership
- AIS/Huawei cell outage compensation protects users during disasters.
- Energy agents cut site power without killing KPIs.
- DOCOMO/Nokia AutoPilot shows intent-based optimization in commercial networks.

### For Core leadership
- Vivo & O2 Germany already auto-detect/resolve and upgrade 5G Core in-service.
- SoftBank/DOCOMO show AI designing and routing core paths and builds.

### For NOC / SOC
- Closed-loop fault agents cut tickets and night shifts (China Mobile, IOH).
- Customer-aware SOC catalysts link alarms to QoE and churn risk.
- Deutsche Telekom MINDR extends from RAN agent to multi-domain remediation.

### For Planning / Architecture
- Digital twins (O2 Germany, stc, Huawei Network Digital Map) simulate before you spend CAPEX.
- Smart CAPEX (Telefónica Spain) and Fractal fiber capacity (Vivo) are live L4 planning cases.

### For Finance / Sustainability
- Documented energy and OPEX reductions; fewer truck rolls; fewer SLA penalties; less churn from proactive CX.

---

## 8. Practical adoption path (what leading operators do)

1. **Assess** current AN level with TM Forum ANLET questionnaires (per scenario).
2. **Validate** with ANLAV (independent credibility for boards/regulators).
3. Pick **2–3 high-value scenarios** first (usually: RAN/Core/IP fault management + energy + complaint handling).
4. Deploy **closed loops** inside one domain, then **cross-domain agents**.
5. Add **digital twin** for safe “what-if” before auto-execution.
6. Transform organization: NOC roles shift from button-pushing to policy/exception governance.
7. Scale using solution packs (IG150x / IG152x).

Start here:
- https://www.tmforum.org/missions/autonomous-networks
- https://www.tmforum.org/oda/solutions/anl-solution-packs

---

## 9. Master link library

### Standards & frameworks
- TM Forum AN Mission: https://www.tmforum.org/missions/autonomous-networks
- AN L4 High-Value Scenarios (IG1401): https://www.tmforum.org/resources/introductory-guide/ig1401-tm-forum-an-journey-guide-level-4-industry-blueprint-high-value-scenarios-v6-0-0/
- Public PDF of blueprint: https://eantc.de/wp-content/uploads/2024/11/TMForum__Autonomous_networks_level_4_industry_blueprint_11_24__S01PLni.pdf
- AN solution packs / ANLAV: https://www.tmforum.org/oda/solutions/anl-solution-packs
- AN Leadership Forum news (certificates + 81% L4 by 2030): https://www.tmforum.org/news-insight/newsroom/autonomous-networks-leadership-forum-spotlights-level-4-shift
- Innovate Asia ANLAV list: https://www.tmforum.org/news-insight/newsroom/tm-forum-accelerates-industry-momentum-toward-autonomous-networks

### Operator primaries
- Telefónica 12 L4 cases: https://www.telefonica.com/en/communication-room/press-room/telefonica-accelerates-transformation-autonomous-networks-reaches-12-level-4-cases/
- Verizon L4 strategy: https://www.verizon.com/about/news/verizon-architecting-network-autonomy
- MasOrange L4 IP: https://blog.masorange.es/masorange/masorange-primer-operador-en-europa-en-desplegar-una-red-comercial-a-gran-escala-autonoma-de-nivel-4-asistida-por-inteligencia-artificial/
- SoftBank multi-agent: https://www.softbank.jp/en/corp/news/press/sbkk/2026/20260312_02/
- DOCOMO Nokia AutoPilot: https://www.docomo.ne.jp/english/info/media_center/pr/2026/0622_00.html
- Deutsche Telekom MINDR: https://www.telekom.com/en/media/media-information/archive/mindr-ai-agents-in-the-network-1102724
- e& L4 MoU: https://www.eand.com/en/news/28-oct-24-eand-international-huawei-ericsson-nokia-intel-collabo.html
- Telstra self-healing: https://www.telstra.com.au/exchange/telstra-advanced-autonomous-networks-ambition-through-breakthrou

### Catalysts / proofs
- Make AN L4 Real (IOH results): https://inform.tmforum.org/research-and-analysis/proofs-of-concept/level-4-autonomy-starts-with-showing-the-value
- A2A-T China Mobile: https://www.tmforum.org/catalysts/projects/C26.0.995
- Agentic NOC: https://www.tmforum.org/catalysts/projects/C26.0.924/agentic-noc-ainative-operations-for-the-autonomous-telco
- CX SOC over AN: https://www.tmforum.org/catalysts/projects/C25.0.806/cx-optimization-via-ai-driven-soc-over-autonomous-networks

### Vendor explainers
- Ericsson AN: https://www.ericsson.com/en/ai/autonomous-networks
- Cisco AN SP white paper: https://www.cisco.com/c/en/us/solutions/collateral/networking/auton-ntwk-sp-wp.html
- Capgemini Vodafone story: https://www.capgemini.com/news/client-stories/making-autonomous-networks-real-vodafones-journey-to-self-healing-networks/
- Huawei live deployments: https://blog.huawei.com/en/post/2025/11/12/level-4-autonomous-networks-resilience-optimization-agility-live-operator-deployments

---

## 10. Bottom line for operator stakeholders

Autonomous Networks are no longer a lab concept. **Dozens of operators worldwide** have either:
- commercial L3–L4 scenarios in production (China Mobile, Telefónica, MasOrange, AIS, IOH, DOCOMO, SoftBank, Verizon automation at scale, DT agents), or
- formal TM Forum–validated maturity certificates (nearly **100 ANLAV** awards across Asia, MEA, Europe, Americas), or
- board-level roadmaps to **Level 4 by 2030** (e&, Telefónica, many others).

The winning persuasion approach is **not** “buy full autonomy for everything.” It is:

> Start with the same high-value scenarios peers already run — **fault management (RAN/Core/IP), energy, complaint/CX SOC, planning digital twins** — measure with TM Forum AN levels, prove OPEX/CX gains, then expand to cross-domain closed loops.

That is exactly how the global leaders are doing it.
