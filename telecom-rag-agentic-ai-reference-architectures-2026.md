# Telecom RAG & Agentic AI: Reference Architectures, Tooling and Published Results

**Research date: July 2026.** Every figure below is attributed. Items I could not independently corroborate are marked **[unverified]** or **[single-source]**. Vendor self-reported numbers are labelled as such.

---

## Executive summary — the eight things that changed the answer

1. **A telecom-tuned 8.3B model now beats every frontier model on telecom benchmarks.** AT&T's `OTel-LLM-8.3B-QnA` tops the GSMA Open Telco leaderboard at **0.8598 average** across 7 benchmarks vs `gemini-3.1-pro-preview` at 0.7555 and `gpt-5` at 0.7188. It is **Apache 2.0** open weights. Domain post-training, not scale, is the dominant lever.
2. **The GSMA Open Telco AI (OTel) initiative is now the de facto industry reference stack** — 30+ open models (270M–32B), telecom-specific embedding models (22M–8B) and rerankers (0.6B–8B), a public 7-benchmark leaderboard, and a shared multi-contributor corpus. This did not exist in 2024.
3. **Ingestion structure, not retrieval cleverness, is the biggest single accuracy lever on standards documents.** SEM-RAG's layout-aware compiler (tables → condition graphs, formulas → operator graphs) reaches **94.1% on TeleQnA** vs 81.2% for standard GraphRAG and 45.5% for naive RAG, and cuts row/column binding errors from 22.1% to 2.8%.
4. **Small chunks win on 3GPP.** Telco-RAG measured an *inverse* relationship between chunk size and accuracy — 125 tokens beat 500 tokens by 2.9% at equal context length. This is the opposite of general-domain RAG folklore.
5. **A 3GPP-series router is worth more than a bigger embedding model.** Telco-RAG's 2-stream NN router hits **80.6% top-3** series prediction vs GPT-4o's 70.8%, while cutting RAM 45%.
6. **Agentic + multimodal is the current published SOTA for real 3GPP engineer questions.** TelcoAI reaches **0.87 recall / 0.92 faithfulness**, a +38% recall lift over naive RAG, with the ablation showing every stage contributes.
7. **Document parsing is now won by sub-1.5B specialist VLMs, not frontier models.** On OmniDocBench v1.6, MinerU2.5-Pro (1.2B) scores 95.75 vs Gemini 3 Pro 92.91 and Qwen3-VL-235B 89.78. Good news for air-gapped deployment.
8. **Tables remain the unsolved problem.** Even the leaderboard-topping OTel model scores only **0.618 on TeleTables** while scoring 0.912 on TeleQnA. Every model's worst benchmark is the table one.

---

## 1. Published telecom-specific LLM/RAG systems and benchmarks

### 1.1 Benchmarks

| Benchmark | Size / composition | Source corpus | Notes |
|---|---|---|---|
| **TeleQnA** ([arXiv 2310.15051](https://arxiv.org/abs/2310.15051), IEEE Network 2025; [GitHub](https://github.com/netop-team/TeleQnA)) | 10,000 MCQs: Lexicon 500, Research overview 2,000, Research publications 4,500, Standards overview 1,000, **Standards specifications 2,000** | ~25,000 pages / ~6M words of 3GPP, IEEE, ITU standards + research papers | The reference telecom knowledge benchmark. Automated generation + human validation |
| **TeleTables** ([HF](https://huggingface.co/datasets/netop/TeleTables), [arXiv 2601.04202](https://arxiv.org/html/2601.04202v1)) | 500 human-verified MCQs over **371 tables** (2,220 extracted) from 13 3GPP specs; ~50% "difficult" (multi-step/arithmetic) | 3GPP 23.xx/36.xx/38.xx series | Tables served in HTML/JSON/MD/image. Isolates the tabular-reasoning failure mode |
| **ORAN-Bench-13K** ([arXiv 2407.06245](https://arxiv.org/abs/2407.06245), [GitHub](https://github.com/prnshv/ORAN-Bench-13K)) | **13,952 MCQs**: 1,139 easy / 9,570 intermediate / 3,243 difficult | 116 O-RAN spec docs, 2.53M words, avg 21,778 words/doc | Acronym-dense. Generated via 3-stage LLM pipeline (Gemini 1.5) |
| **TSpec-LLM** ([arXiv 2406.01768](https://arxiv.org/abs/2406.01768), [HF](https://huggingface.co/datasets/rasoul-nikbakht/TSpec-LLM)) | **30,137 documents, 535M words**, Rel-8 → Rel-19 (1999–2023), Markdown + DOCX, organised by release | All 3GPP specifications | Primarily a *corpus* for RAG/fine-tuning, plus a small evaluation questionnaire |
| **SPEC5G** ([arXiv 2301.09201](https://arxiv.org/abs/2301.09201), AACL 2023; [GitHub](https://github.com/SysNetS/SPEC5G)) | **3,547,587 sentences / 134M words** from 13,094 spec docs + 13 websites; sub-datasets 5GSC (security classification) and 5GSum (summarization) | 3GPP 5G protocol specs | Security-property extraction and protocol summarization, not QA |
| **Tele-Eval** ([HF](https://huggingface.co/datasets/AliMaatouk/Tele-Eval)) | **750,000 open-ended QA pairs** with source references | Generated from Tele-Data via Mixtral-8x7B-Instruct + regex/LLM filtering | First large-scale *open-ended* telecom QA set; references make it RAG-friendly |
| **TeleMath / TeleLogs / srsRANBench / 3GPP_TSG / SixG_Bench** | Part of GSMA `ot-lite` suite | Telecom math, 5G log root-cause analysis, srsRAN software stack, spec classification, 6G | See §1.4 |

### 1.2 Telecom-adapted models

| System | What it is | Data | Architecture / method | Reported results |
|---|---|---|---|---|
| **TelecomGPT** ([arXiv 2407.09424](https://arxiv.org/html/2407.09424v1), IEEE TMLCN 2025) | First telecom-specific LLM adaptation *pipeline* (TII + Khalifa University) | Curated pre-train + instruction + preference datasets ("Open Telecom") | 3 stages: continual pre-training → instruction tuning → alignment tuning | Beats GPT-4, Llama-3, Mistral **significantly on Telecom Math Modeling**; *comparable* (not better) on TeleQnA, 3GPP TDoc classification, code tasks. Introduced Telecom Math Modeling / Open QnA / Code Tasks benchmarks |
| **Tele-LLMs** ([arXiv 2409.05314](https://arxiv.org/abs/2409.05314), Yale; [GitHub](https://github.com/Ali-maatouk/Tele-LLMs)) | First open series of telecom LLMs, 1B–8B | **Tele-Data**: ~2.5B tokens from arXiv, 3GPP standards, Wikipedia, Common Crawl; LLM-filtered, regex-cleaned, equations unified to LaTeX | Continual pre-training (studied division-of-expertise vs unified; unified won via transfer learning) | TinyLlama-1.1B-Tele, Phi-1.5-Tele, Gemma-2B-Tele, Llama-3-8B-Tele (+ `-it`). Outperform general counterparts "by several percentage points" on Tele-Eval **without catastrophic forgetting** on commonsense/reasoning |
| **NetLLM** ([SIGCOMM 2024](https://doi.org/10.1145/3651890.3672268), [GitHub](https://github.com/duowuyms/NetLLM)) | LLM adaptation for *networking control*, not QA | Task-specific (viewport traces, ABR, cluster scheduling) | (1) **Multimodal encoder** — modality-specific encoders (ViT, 1D-CNN, GNN) + trainable linear projectors + LayerNorm into token space; (2) **networking head** for direct valid-answer generation; (3) **DD-LRNA** data-driven low-rank adaptation | −19.7% average MAE on viewport prediction vs prompt-learning baselines; outperforms SOTA task-specific DNNs on all 3 tasks |
| **OTel model family** (GSMA / AT&T, [open-telco.ai/models](https://www.open-telco.ai/models/)) | 30+ telecom post-trained models, **Apache 2.0** | ~1.1M raw samples: Yale 681,172 (arXiv/3GPP/Wikipedia/CC), GSMA 158,006 (PRDs, Discover), NetoAI 100,751 (IETF RFCs), Khalifa 62,000 (whitepapers), Leeds 58,565 + UT Dallas 42,000 (O-RAN WGs 1,2,4–10) | Full-parameter post-training on many bases: Gemma 3, Qwen3, OLMo 3, gpt-oss, LFM2, Mistral 3, EssentialAI RNJ-1 | **#1 on GSMA leaderboard** (see §1.4). `OTel-LLM-12B-IT` 83.3% LLM-as-judge correctness (+5.0 pp over gemma-3-12b-it); `OTel-LLM-8.3B-IT` 79.6% (+7.1 pp). `OTel-LLM-8.3B-Classification`: **99% on TeleLogs** 5G RCA. 18M+ downloads in under 5 months (AT&T/GSMA claim) |

### 1.3 Telecom RAG systems — architectures and numbers

This is the most directly reusable body of work. Presented chronologically.

#### Telco-RAG (Bornea et al., GLOBECOM 2024 — [arXiv 2404.15939](https://arxiv.org/html/2404.15939v3), [GitHub](https://github.com/netop-team/Telco-RAG))

Dual-stage pipeline against 3GPP. **Query enhancement stage:** (1) glossary augmentation, (2) NN router selects candidate 3GPP series, (3) preliminary retrieval, (4) candidate-answer generation to refine the query. **Retrieval stage:** NN router → second retrieval with the enriched query → generation.

Component-level measured gains:

| Component | Mechanism | Measured gain |
|---|---|---|
| **Chunk size** | 125 tokens instead of 500, at equal context length | **+2.9%** (accuracy is *inversely* related to chunk size — 125 > 250 > 500) |
| **Embedding model** | `text-embedding-3-large` @ 1024 dims (Matryoshka) vs `ada-002` | **+2.29%** |
| **Indexing** | FAISS `IndexFlatIP` (exact, inner product). `IndexHNSW` "considerably inferior" | `IndexFlatIP` > `IndexFlatL2` in 80% of runs |
| **Context length** | 1,500–2,500 tokens; degradation past 1,500 fixed by **repeating the query before *and* after the context** | Monotonic gain to ~2,000 tokens once query is duplicated |
| **Glossary enhancement** | 3GPP TR 21.905 "Vocabulary for 3GPP Specifications" → abbreviation dict + term/definition dict; injected into both the embedded query and the final prompt | Lexicon accuracy 80.2% (no ctx) → 84.8% (plain RAG) → **>90%** (+6.0% over plain RAG) |
| **Candidate answers** | LLM generates plausible answers from round-1 context; appended to query for round-2 retrieval | **+2.06%** (3-large), **+3.56%** (ada-002) |
| **Prompt formatting** | Conversational restructuring vs TeleQnA's raw JSON | **+4.6%** |
| **NN router** | 2 input streams: 1024-d query embedding → 256-d; **18-d vector of inner products between query embedding and each of the 18 3GPP series-summary embeddings** → softmax → 256-d; combined via trainable scalars α, β | See table below; **RAM 2.3 GB → 1.25 GB (−45%)** |

NN router top-*k* accuracy at predicting the correct 3GPP series (Telco-oRAG, Table III — extended version):

| Method | k=1 | k=2 | k=3 | k=5 | k=10 |
|---|---|---|---|---|---|
| **NN Router** | **51.3%** | **71.2%** | **80.6%** | **88.3%** | **97.0%** |
| NN Router (α=0, no raw query vector) | 50.3% | 69.8% | 78.4% | 86.3% | 95.6% |
| NN Router (β=0, no alignment vector) | 29.6% | 50.6% | 63.1% | 76.6% | 95.0% |
| GPT-4o | 30.4% | 56.2% | 70.8% | 85.6% | 89.7% |
| GPT-3.5 | 19.9% | 27.6% | 36.6% | 50.3% | 78.2% |
| k-NN | 15.3% | 24.3% | 29.8% | 42.3% | 57.0% |

The β=0 ablation is the important one: **the series-summary alignment signal carries most of the routing power**, not the raw query embedding. That is a cheap, reproducible design cue.

End-to-end (1,840 3GPP-related TeleQnA MCQs, GPT-3.5 generator): **+6.6% over benchmark RAG, +14.45% over no RAG.**

#### Telco-oRAG (2025 — [arXiv 2505.11856](https://arxiv.org/abs/2505.11856))

Adds a **hybrid retriever** (3GPP corpus + live web search with LLM-based iterative validation/filtering) and **dual-round retrieval** (round 2 uses query ∪ candidate answers).

| Task | GPT-3.5 | GPT-4 | GPT-3.5 + web | Telco-RAG | **Telco-oRAG** |
|---|---|---|---|---|---|
| 3GPP Standard **Specifications** | 53.6% | 63.4% | 65.6% | 75.4% | **76.2%** |
| 3GPP Standard **Overview** | 55.7% | 68.2% | 70.3% | 78.9% | **83.9%** |
| Lexicon | 80.2% (no ctx) | — | 84.8% (plain RAG) | — | **90.8%** |

> **Caveat:** the paper's narrative section swaps these two baseline figures ("+30.3% in Standard Overview (from 53.6% to 83.9%) and +20.5% in the Standard Specification (from 55.7% to 76.2%)") relative to its own results section. The 76.2% / 83.9% system figures are consistent throughout; the GPT-3.5 baselines are 53.6%/55.7% in one order or the other. **[internal inconsistency in source]**

Generalisation across generators (GPT-3.5, Llama-3-8B, Llama-3-70B, Mistral-7B, Qwen-72B): average **+19.7%** on Specifications and **+22.3%** on Overview. Headline claims: up to **+17.6%** on 3GPP questions, **+10.6%** on lexicon, **−45% memory**, and "enables open-source LLMs to reach GPT-4-level accuracy."

Chunk-size finding differs slightly from Telco-RAG: best config was **250 tokens** + `text-embedding-3-large` + 2 rounds = **79.6%**; 250 beat 500 across both embedding models. Dual-round gains: +2.5% (250-token) and +3.4% (500-token).

#### Chat3GPP (ICC Workshops 2025 — [arXiv 2501.13954](https://arxiv.org/html/2501.13954), [GitHub](https://github.com/huangl22/Chat3GPP))

The cleanest fully-open hybrid pipeline, and notable because **it requires no fine-tuning**:

- **Hierarchical chunking** — split at subheadings; **each chunk carries its full title path** (this is essentially free contextual retrieval for structured specs); recursive split at ~1,250 characters to respect token limits.
- **Elasticsearch** as the single store: inverted index for BM25 pre-ranking + HNSW for dense.
- **Reciprocal Rank Fusion** to merge BM25 and dense candidate lists.
- **BGE-M3 reranking** stage.

#### TelcoAI (ACL Findings IJCNLP 2025 — [aclanthology 2025.findings-ijcnlp.80](https://aclanthology.org/2025.findings-ijcnlp.80/), [arXiv 2601.16984](https://arxiv.org/pdf/2601.16984))

Agentic + multi-modal. Currently the strongest published result on *realistic expert questions* (as opposed to MCQ benchmarks).

Pipeline:
- **Ingestion from `.docx`** (not PDF — a pragmatic choice, since 3GPP ships Word).
- **Metadata extraction** per chunk: Release (`R16`), Series (`23`), Spec number (`23548i30`), Version (`V18.3.0`) — stored alongside the vector for filtered retrieval.
- **Section-aware recursive chunking**: `c_i = f_chunk(d, h_i, h_i+1, s_max, o)`, recursing until a section fits `s_max` or the deepest subsection is reached; each chunk mapped to `H(c_i) = (level, position_in_parent)`.
- **Image & table tagging**: LLM (Claude 3.5 Sonnet v2) generates a natural-language description of each figure/table, embedded inline into the chunk behind a marker `[IMG_XXX]`.
- **Query reformulation & planning**: ≤3 standalone core sub-queries + ≤5 planned follow-ups, each retaining spec references and release info.
- **Query metadata extraction** + abbreviation expansion → metadata-filtered retrieval.
- **Multi-modal fusion** at generation: retrieved chunks ordered by relevance, referenced images re-attached to the prompt.

Config: Claude 3.5 Sonnet v2, Amazon Titan Text Embeddings v2 (1024-d), top-5 chunks, 512-token chunks, 20% overlap, BM25 via Elasticsearch, temp 0.7. Evaluated with **RAGChecker** using Llama 3.3 70B as claim extractor and checker.

Results — Recall (R) and Claim Recall (CR):

| Method (best generator) | Human-QA R | Human-QA CR | Synthetic-QA R | Synthetic-QA CR |
|---|---|---|---|---|
| Base model (Claude 3.5 Sonnet v2, no retrieval) | 0.42 | — | 0.45 | — |
| Naive RAG | 0.65 | 0.57 | 0.57 | 0.57 |
| Telco-RAG | 0.68 | 0.62 | 0.65 | 0.62 |
| Chat3GPP | 0.75 | 0.73 | 0.73 | 0.72 |
| **TelcoAI** | **0.87** | **0.83** | **0.85** | **0.87** |

Headline: **87% recall, 83% claim recall, 92% faithfulness**, +16% recall / +13.7% claim recall over the best baseline.

**The ablation is the single most useful table in the telecom RAG literature** — cumulative, on Human-QA:

| Stage | Component added | R | CR |
|---|---|---|---|
| — | Baseline (Naive RAG) | 0.63 | 0.60 |
| Indexing | **Section-based chunking** | 0.72 | 0.73 |
| Pre-retrieval | Query expansion | 0.74 | 0.77 |
| Retrieval | Hierarchical retrieval | 0.75 | 0.78 |
| Retrieval | **Hybrid retrieval** | 0.78 | 0.79 |
| Post-retrieval | Reranking | 0.79 | 0.80 |
| Post-retrieval | Filtering | 0.82 | 0.81 |
| Generation | **Multi-modal fusion** | **0.87** (+38.1%) | **0.83** (+38.3%) |

Read that ordering carefully: structural chunking alone delivers +14.3% recall (the largest single jump), and multi-modal fusion delivers the second largest (+5 points). Reranking contributes only +1 point *in this configuration*. Robust across generators: Claude 3.5 Sonnet v2 0.87, Claude 3 Opus 0.85, Llama 3.3 70B 0.84, Mistral Large 2 0.83 — so the architecture, not the model, is doing the work.

#### SEM-RAG (2026 — [arXiv 2605.08997](https://arxiv.org/html/2605.08997v1))

The current published accuracy leader, and the strongest argument that **ingestion structure dominates**.

Two design choices:
1. **Layout-aware compiler → typed graph primitives.** Every non-empty table cell becomes a value node with incoming edges from its **row-header chain, column-header chain, and footnote/applicability predicates**; merged cells and spanning headers are resolved into explicit header paths; units, release tags, clause numbers attached as attributes. Every formula becomes an **operator graph** (preserving precedence and operands) tied to nearby symbol definitions. Clause IDs and page coordinates retained for provenance.
2. **Structural Entropy Minimization (SEM)** compresses the graph into a hierarchy **without LLM-based bottom-up community summarization**. LLM calls are deferred until the hierarchy is fixed, then applied only to a small number of top-level communities.

Plus a Jensen-Shannon alignment layer and lightweight MLP query router (factoid / relational / global retrieval modes).

End-to-end with GPT-5.2, matched 5-item evidence budget:

| Architecture | TeleQnA | ORAN-Bench | MRR@10 | F1 |
|---|---|---|---|---|
| Naive RAG | 45.5% | 42.1% | 0.38 | 0.44 |
| RAPTOR | 74.2% | 68.5% | 0.67 | 0.70 |
| LightRAG | 76.8% | 75.6% | 0.69 | 0.74 |
| Standard GraphRAG | 81.2% | 78.4% | 0.72 | 0.79 |
| **SEM-RAG** | **94.1%** | **93.8%** | **0.89** | **0.92** |

Multi-hop depth (typed transitions: paragraph→term, term→table-cell, symbol→definition):

| Architecture | 1-hop | 2-hop | 3-hop |
|---|---|---|---|
| Naive RAG | 68.2 | 34.1 | 12.5 |
| RAPTOR | 76.5 | 48.2 | 22.4 |
| LightRAG | 80.1 | 62.5 | 45.3 |
| Standard GraphRAG | 82.5 | 71.4 | 58.7 |
| **SEM-RAG** | **96.2** | **92.5** | **87.1** |

Diagnostics that matter operationally:
- **Formula-heavy subset:** LightRAG 51.2%, GraphRAG 58.7%, **SEM-RAG 91.5%**.
- **Row/column logic error rate:** GraphRAG 22.1% → **SEM-RAG 2.8%**. GraphRAG mathematical inconsistency rate 28.5%.
- **Indexing cost at 1M entities:** Standard GraphRAG 110M tokens / ~78 hours; **SEM-RAG 0.35M tokens / <1 hour.** For a corpus that churns every quarterly 3GPP plenary, this is the difference between a maintainable index and an unmaintainable one.

#### KG2QA (ICASSP 2026 — [GitHub](https://github.com/luozhongze/KG2QA/))

KG-augmented RAG over **ITU-T** recommendations (rather than 3GPP): 6,587 QA pairs; fine-tuned Qwen2.5-7B-Instruct lifted BLEU-4 **18.86 → 66.90**; knowledge graph of **13,906 entities / 13,524 relations** via LLM-assisted triple extraction on a custom ontology; KG-enhanced pipeline improved DeepSeek-V3-judged scores by **+2.26% average** across five dimensions. Note the asymmetry: fine-tuning gave a huge BLEU gain, the KG gave a modest quality gain.

Also cited in the literature but not independently verified here: **Telco-DPR** (Saraiva et al. 2024, dense passage retrieval dataset for 3GPP) **[unverified]**, **3GPP-Everything** and **DeepSpecs** (spec-evolution / cross-reference resolution) **[unverified — surfaced in search synthesis only]**.

### 1.4 GSMA Open Telco leaderboard — the current scoreboard

Pulled directly from [`GSMA/leaderboard`](https://huggingface.co/datasets/GSMA/leaderboard) (85 models with complete rows; README references 98). Scores 0–1.

| Rank | Model | Provider | Avg | TeleQnA | TeleTables | ORANBench | srsRANBench | TeleMath | TeleLogs | 3GPP |
|---|---|---|---|---|---|---|---|---|---|---|
| **1** | **OTel-LLM-8.3B-QnA** | **AT&T** | **0.860** | **0.912** | **0.618** | **0.941** | **0.897** | **0.874** | **0.963** | **0.814** |
| 2 | gemini-3.1-pro-preview | Google | 0.756 | 0.852 | 0.480 | 0.860 | 0.847 | 0.730 | 0.820 | 0.700 |
| 3 | gemini-3-pro-preview | Google | 0.747 | 0.829 | 0.450 | — | — | 0.780 | — | 0.660 |
| 4 | LTM | SoftBank | 0.736 | 0.819 | 0.447 | — | — | 0.815 | — | 0.684 |
| 5 | claude-opus-4.6 | Anthropic | 0.733 | 0.844 | 0.430 | — | — | 0.750 | — | 0.660 |
| 6 | gpt-5 | OpenAI | 0.719 | 0.838 | 0.370 | 0.860 | 0.813 | 0.790 | 0.780 | 0.580 |
| 9 | kimi-k2.5 | Moonshot | 0.694 | 0.836 | 0.420 | — | — | 0.760 | — | 0.570 |
| **22** | **qwen3-235b-a22b-2507** | Qwen | **0.636** | 0.797 | 0.370 | 0.793 | 0.793 | 0.640 | 0.610 | 0.450 |
| 34 | llama-4-maverick | Meta | 0.596 | 0.802 | 0.340 | 0.700 | 0.820 | 0.660 | 0.350 | 0.500 |
| 35 | deepseek-v3-0324 | DeepSeek | 0.593 | 0.816 | 0.280 | 0.793 | 0.800 | 0.570 | 0.400 | 0.490 |
| 36 | gpt-oss-120b | OpenAI | 0.583 | 0.799 | 0.300 | 0.800 | 0.840 | 0.570 | 0.450 | 0.320 |
| 38 | llama-v3p3-70b-instruct | Meta | 0.547 | 0.773 | 0.290 | 0.760 | 0.853 | 0.450 | 0.180 | 0.520 |
| 40 | command-a | Cohere | 0.535 | 0.775 | 0.290 | 0.820 | 0.780 | 0.410 | 0.280 | 0.390 |
| 45 | gemma3-27b | Google | 0.504 | 0.713 | 0.333 | 0.716 | 0.806 | 0.407 | 0.160 | 0.396 |
| 51 | qwen3-32b | Qwen | 0.468 | 0.784 | 0.340 | 0.747 | 0.793 | 0.270 | **0.000** | 0.340 |

Five conclusions I'd act on:

1. **An 8.3B domain model beats a frontier model by 10 points.** For an on-prem operator programme, this is the headline: you do not need a trillion-parameter model, you need domain post-training. Note AT&T's own caveat that aggregate scores hide subdomain variation — they report O-RAN retrieval as comparatively strong while academic-paper and GSMA PRD examples "need further curation."
2. **TeleTables is everyone's worst benchmark.** Best score on the entire board is 0.618 (OTel) and 0.480 (Gemini 3.1 Pro); most open models sit at 0.28–0.37. Since 3GPP answers frequently *are* table cells, this is the highest-value gap in the field — and exactly what SEM-RAG's table compiler targets.
3. **`three_gpp` (spec classification) separates models sharply** — 0.814 (OTel) down to 0.32–0.52 for strong open models. Metadata/series routing is genuinely hard, which independently validates Telco-RAG's NN router.
4. **TeleLogs (root-cause analysis) is where open models collapse.** qwen3-32b scores **0.000**; llama-70b 0.18; gemma3-27b 0.16. Meanwhile OTel-LLM-8.3B-Classification, fine-tuned for this task, reaches **99%**. For network-operations agents, a small task-specific classifier beats a large generalist by a wide margin.
5. **Best open-weight generalist is `qwen3-235b-a22b-2507` at 0.636**, i.e. ~0.22 behind the domain-tuned 8.3B. Fine-tuning a mid-size open model on telecom data is dramatically more cost-effective than serving a frontier-scale open model.

**TeleResilienceBench** ([arXiv 2605.09929](https://arxiv.org/html/2605.09929v1)) adds a robustness lens: mean Correct Flip Rate (answer flips from correct to incorrect under perturbation), averaged over 8 models — srsRANBench 32.2%, ORANBench 31.9%, SixG_Bench 30.3%, TeleQnA 28.1%, TeleTables 17.1%, TeleLogs 12.6%, 3GPP_TSG 8.6%. A ~28% flip rate on TeleQnA means benchmark accuracy substantially overstates deployable reliability.

### 1.5 Production agentic network operations (2026)

| Deployment | Operator / vendor | Architecture | Status |
|---|---|---|---|
| **RAN Guardian** | Deutsche Telekom + Google Cloud | Single-domain (RAN) agent on Gemini; monitors behaviour during high-impact events and traffic surges, autonomously initiates corrective actions | **Live in production in Germany** |
| **MINDR** (Multi-Agentic Intelligent Network Diagnostics & Remediation) | Deutsche Telekom + Google Cloud | Multi-agent, central orchestrator + specialised agents (data collection, contextual analysis, cross-domain correlation, decision support) across **RAN + transport + core**; collaborative RC-hypothesis validation to cut false positives; built on Google Cloud Autonomous Network Operations + Gemini on Vertex AI; **intends to use A2A** for agent coordination | Designed, tested, verified; first production releases planned 2026 ([DT release](https://www.telekom.com/en/media/media-information/archive/mindr-ai-agents-in-the-network-1102724)) |
| **Cisco AgenticOps** | Cisco | Cross-domain telemetry; **tools exposed via controller-level MCP servers** rather than agents driving devices directly — creating a constrained, observable, rollback-able execution plane. AI Packet Analyzer trained on >1M packet captures | Emerging production per [FirstPassLab summary](https://firstpasslab.com/blog/2026-04-15-rise-of-agentic-ai-when-networks-manage-themselves/) **[secondary source]** |

The consistent governance pattern across all of these: **agents autonomously do triage, evidence gathering, correlation, RCA and bounded optimisation (RF/QoS tuning); route-policy changes, security segmentation and multi-domain remediation stay behind human approval gates** until rollback and intent validation are proven. GSMA's own finding that only **16% of telecom generative-AI deployments touch network operations** is the gap this whole category is chasing.

---

## 2. RAG architecture patterns for dense technical standards

Each pattern below, with when it earns its keep on telecom specs. The recurring properties of 3GPP/ETSI documents that drive these choices: **dense tables with conditional footnotes, formulas, extreme acronym density, heavy cross-referencing between specs, and version deltas across releases.**

### 2.1 Retrieval-layer patterns

| Pattern | What it does | Published effect | Use for telecom standards? |
|---|---|---|---|
| **Hybrid retrieval (BM25/sparse + dense)** | Runs lexical and semantic retrieval in parallel and merges | Anthropic: hybrid alone cut failures ~25% over dense-only; adding context on top made it 49%. TelcoAI ablation: +3 points recall (0.75 → 0.78) | **Mandatory.** Spec IDs (`TS 23.501`), clause numbers, IE names, parameter names (`nrofDownlinkSlots`) and acronyms are *exact strings*. Dense embeddings systematically lose them. This is the single least optional pattern in the list |
| **Reciprocal Rank Fusion (RRF)** | Rank-based merge: `score = Σ 1/(k + rank_i)`, no score normalisation needed | Used in Chat3GPP; standard in Elasticsearch/OpenSearch/Weaviate/Qdrant | **Default fusion choice.** Score-based fusion requires calibrating BM25 scores against cosine similarity — RRF sidesteps it. Start here, only tune weights if you have labelled data |
| **Cross-encoder reranking** | Jointly encodes (query, candidate) for true relevance; runs last on a short list | Anthropic: 49% → **67%** failure reduction, reranking top-150 → top-20. TelcoAI: +1 point (0.78 → 0.79) | **Yes, but calibrate expectations.** Anthropic saw a large lift; TelcoAI saw a small one. The gain depends on how noisy your candidate pool is. Retrieve deep (100–150), rerank to 10–20 |
| **Late interaction / ColBERT-v2** | Token-level multi-vector matching; per-token embeddings stored | ColBERTv2 is the canonical late-interaction model (MIT licence) | **Situationally.** Excellent for long spec clauses where a single pooled vector washes out the one relevant sentence. Cost: 10–100× index size. Consider `jina-colbert-v2` (89 languages) if storage allows; otherwise prefer hybrid + cross-encoder |
| **Multi-hop retrieval** | Iteratively retrieves using intermediate findings | SEM-RAG 3-hop: 87.1% vs GraphRAG 58.7%, naive RAG 12.5% | **Essential for cross-reference resolution.** "What does TS 38.331 say about the parameter defined in TS 38.213 clause 7?" is a 2–3 hop question, and every non-graph method falls off a cliff past 1 hop |
| **GraphRAG / KG-augmented** | Builds an entity/relation graph, retrieves subgraphs | Standard GraphRAG: TeleQnA 81.2% vs naive 45.5%. But **110M indexing tokens / 78h at 1M entities** | **Yes — but not vanilla GraphRAG.** The LLM-summarization indexing cost is prohibitive for a corpus that changes each plenary. Use SEM-RAG-style entropy-based hierarchy construction, or LightRAG (76.8%) as a cheaper middle ground |

### 2.2 Chunking and indexing patterns

| Pattern | What it does | Published effect | Use for telecom standards? |
|---|---|---|---|
| **Hierarchical / parent-document chunking** | Retrieve small precise child chunks, feed the larger parent to the LLM | TelcoAI: section-based chunking was **the largest single ablation gain** (0.63 → 0.72 R, +14.3%) | **Highest-priority change you can make.** 3GPP documents are rigorously hierarchical (`5.2.3.1`). Chunk on that tree; never split at a fixed token count blindly |
| **Small chunks** | 125–250 tokens rather than 500+ | Telco-RAG: 125 beat 500 by **+2.9%** at equal context. Telco-oRAG: 250 best, beat 500 across embedding models | **Yes, and this inverts general-domain advice.** Spec text is information-dense with little redundancy, so a 500-token chunk dilutes the embedding. Pair with the NN router or metadata filtering to control the resulting index-size blowup |
| **Contextual retrieval** (Anthropic) | Prepend an LLM-generated, chunk-specific context blurb before embedding *and* BM25 indexing | 5.7% → 3.7% failure (−35%) alone; −49% with contextual BM25; −67% with reranking. One-time cost ~**$1 per million document tokens** with prompt caching; **zero query-time latency** ([Anthropic](https://www.anthropic.com/engineering/contextual-retrieval)) | **Yes — and for specs there's a near-free version.** Chat3GPP's trick of prepending the **full section title path** captures most of the benefit deterministically, with no LLM cost and no hallucination risk. Use LLM-generated context only for chunks where the title path is insufficient (e.g. orphaned table continuations) |
| **Semantic chunking** | Split at embedding-similarity troughs | No telecom-specific numbers found | **Low priority.** Specs already carry explicit, reliable structural boundaries. Semantic chunking is for documents that *lack* structure — it solves a problem 3GPP doesn't have |
| **Table & figure extraction** | Parse tables to structured form; caption/describe figures | TelcoAI multi-modal fusion: **+5 points recall** (0.82 → 0.87), the second-largest ablation gain. SEM-RAG: row/col errors 22.1% → 2.8% | **Critical, and the field's biggest open gap** (cf. TeleTables ceiling of 0.618). Two viable strategies: (a) LLM-generated natural-language descriptions inlined into chunks (TelcoAI), (b) compile tables into typed graphs preserving header/predicate bindings (SEM-RAG). (b) is stronger; (a) is far easier |
| **Formula handling** | Preserve mathematical structure | SEM-RAG operator graphs: formula-heavy accuracy **91.5% vs 51.2–58.7%** for text-first baselines | **Yes for RAN/PHY specs** (link budgets, power control, MCS tables). Tele-LLMs' approach of **unifying all equations to LaTeX during cleaning** is the minimum viable step; operator graphs are the advanced step |

### 2.3 Query and control-flow patterns

| Pattern | What it does | Published effect | Use for telecom standards? |
|---|---|---|---|
| **Glossary / acronym augmentation** | Expand abbreviations and inject definitions into query + prompt | Telco-RAG: lexicon 84.8% → **>90%** (+6.0%). Telco-oRAG: 90.8% | **Yes, highest ROI-per-line-of-code in the entire list.** Source: 3GPP TR 21.905. Trivially extendable with operator-internal and vendor glossaries |
| **Query decomposition / planning** | Break a complex question into sub-queries | TelcoAI: ≤3 sub-queries + ≤5 follow-ups; query expansion +2 points R, +4 points CR | **Yes.** Real engineer questions span releases, specs and sections. Critically, TelcoAI makes each sub-query **standalone**, retaining spec references and release info |
| **HyDE** (Hypothetical Document Embeddings) | Generate a hypothetical answer, embed *that* | Telco-RAG's "candidate answers" is HyDE in spirit: **+2.06% to +3.56%** | **Yes.** Cheap, and it works because spec prose and user questions live in very different embedding neighbourhoods |
| **RAG-Fusion** | Multi-query generation + RRF merge | "Broader coverage vs single query"; low complexity | **Yes for ambiguous queries.** Low cost, low risk |
| **Metadata-filtered retrieval** | Filter by Release / Series / Spec / Version before ANN search | TelcoAI extracts all four from both documents and queries | **Mandatory for version deltas.** Without release filtering, a system will happily answer a Rel-18 question with Rel-15 text — the single most dangerous failure mode in this domain |
| **Neural routing** | Predict the relevant spec series to restrict the search space | Telco-RAG NN router: 80.6% top-3, beats GPT-4o's 70.8%; **−45% RAM** | **Yes.** Cheap MLP, big win. The series-summary alignment stream matters more than the query embedding (β=0 ablation) |
| **Self-RAG** | Model emits reflection tokens deciding when to retrieve and grading its own output | ICLR 2024 oral. Only **2% of correct predictions came from outside retrieved passages vs 15–20%** for Alpaca/Llama2 baselines | **Yes in spirit — grounding discipline is exactly what you want here.** Requires reflection-token fine-tuning, so more practical as a prompt-level "cite or abstain" pattern |
| **Corrective RAG (CRAG)** | Lightweight retrieval evaluator (fine-tuned T5-large) grades documents → Correct / Incorrect / Ambiguous → falls back to web search; decompose-then-recompose filtering | Reported: PopQA +19.0% accuracy, PubHealth +36.6%, Biography +14.9% FactScore, ARC-Challenge +8.1% **[figures from a secondary summary of [arXiv 2401.15884](https://arxiv.org/html/2401.15884); the paper itself states "significant improvement across 4 datasets"]** | **Yes, with the web-search leg replaced.** In an air-gapped operator network there is no web fallback — substitute escalation to a broader corpus, a different index, or an explicit "insufficient evidence, consult specialist" abstention. The abstention path is the valuable part |
| **Agentic RAG** | Planner + tool-using loop over multiple retrievers/APIs | TelcoAI (agentic) is the SOTA on realistic queries; MINDR/RAN Guardian in production | **Yes for the target architecture.** Note the cost: latency and token spend rise sharply. Gate the expensive loops behind a complexity classifier |
| **RAPTOR** | Recursive clustering + abstractive summary tree | QuALITY 62.4% vs DPR 60.4% / BM25 57.3%; +20% absolute with GPT-4. On TeleQnA: 74.2% (below GraphRAG's 81.2%, well below SEM-RAG) | **Moderate.** Good for "summarise the whole feature" questions, weaker than graph methods for precise parameter lookup |

### 2.4 Recommended composite for 3GPP/ETSI

Ordered by measured impact per unit of effort:

1. **Structure-first ingestion** — parse to a hierarchy, never split a table, prepend full section title paths, extract Release/Series/Spec/Version metadata. *(+14% recall, TelcoAI)*
2. **Glossary augmentation** from TR 21.905 + internal glossaries. *(+6% lexicon, Telco-RAG)*
3. **Hybrid BM25 + dense with RRF**, 125–250 token chunks, exact or high-recall ANN. *(+3%, TelcoAI; chunk sizing +2.9%, Telco-RAG)*
4. **Metadata filtering + neural series routing.** *(−45% RAM, better precision)*
5. **Cross-encoder reranking**, retrieve 100–150 → rerank to 10–20. *(up to −67% failures when the pool is noisy)*
6. **Query decomposition + HyDE/candidate answers.** *(+2–4%)*
7. **Table/formula structural handling** — descriptions first, typed graphs when the table-heavy question rate justifies it. *(+5% recall; formula accuracy 51% → 92%)*
8. **Agentic multi-hop loop** with grounded citation and explicit abstention. *(3-hop 58.7% → 87.1%)*

---

## 3. Document ingestion & parsing for complex technical documents

### 3.1 OmniDocBench v1.6 (full) leaderboard

Composite metric: `Overall = ((1 − TextEdit) × 100 + TableTEDS + FormulaCDM) / 3`. Source: [OmniDocBench](https://github.com/opendatalab/OmniDocBench) README, retrieved July 2026.

| Model | Type | Size | **Overall ↑** | Text Edit ↓ | Formula CDM ↑ | Table TEDS ↑ | TEDS-S ↑ | Read Order ↓ |
|---|---|---|---|---|---|---|---|---|
| **MinerU2.5-Pro** | Specialized VLM | 1.2B | **95.75** | 0.036 | 97.45 | 93.42 | 95.92 | 0.120 |
| GLM-OCR | Specialized VLM | 0.9B | 95.22 | 0.044 | 97.18 | 92.83 | 95.39 | 0.133 |
| PaddleOCR-VL-1.5 | Specialized VLM | 0.9B | 94.93 | 0.038 | 96.89 | 91.67 | 94.37 | 0.130 |
| PaddleOCR-VL | Specialized VLM | 0.9B | 94.18 | 0.040 | 95.91 | 90.65 | 93.74 | 0.135 |
| Youtu-Parsing | Specialized VLM | 2.5B | 93.74 | 0.044 | 93.63 | 92.02 | 95.00 | 0.116 |
| Ovis2.6-30B-A3B | General VLM | 30B | 93.70 | 0.035 | 95.17 | 89.44 | 92.40 | 0.135 |
| MinerU-2.5 | Specialized VLM | 1.2B | 93.04 | 0.045 | 95.77 | 87.88 | 91.47 | 0.130 |
| **Gemini 3 Pro** | General VLM | — | 92.91 | 0.064 | 95.99 | 89.15 | 92.96 | 0.165 |
| dots.ocr | Specialized VLM | 3B | 90.77 | 0.048 | 89.95 | 87.18 | 90.58 | 0.138 |
| DeepSeek-OCR 2 | Specialized VLM | 3B | 90.25 | 0.050 | 91.84 | 83.89 | 87.75 | 0.144 |
| HunyuanOCR | Specialized VLM | 1B | 89.95 | 0.088 | 87.68 | 91.01 | 93.23 | 0.171 |
| **Qwen3-VL-235B** | General VLM | 235B | 89.78 | 0.063 | 92.55 | 83.07 | 86.75 | 0.166 |
| GPT-5.2 | General VLM | — | 86.59 | 0.114 | 88.21 | 82.95 | 87.93 | 0.193 |
| **MinerU-Pipeline** | **Pipeline (CPU-capable)** | — | 86.47 | 0.055 | 83.07 | 81.88 | 88.68 | 0.153 |
| olmOCR | Specialized VLM | 7B | 85.74 | 0.139 | 88.10 | 83.00 | 87.17 | 0.216 |
| Mistral OCR | Specialized VLM | — | 85.66 | 0.097 | 89.91 | 76.78 | 80.93 | 0.171 |
| Kimi K2.5 | General VLM | 1T | 84.53 | 0.107 | 83.50 | 80.76 | 84.00 | 0.211 |
| **Marker** | **Pipeline** | — | 78.44 | 0.157 | 85.24 | 65.77 | 73.24 | 0.243 |

**PaddleOCR-VL-1.6** claims **96.33** overall, i.e. #1 ([arXiv 2606.03264](https://arxiv.org/pdf/2606.03264)) — **vendor self-reported**, not yet in the OpenDataLab table. It also reports 93.19 on Real5-OmniBench (physically captured scans/warp/skew).

Two structural observations: **specialist 0.9–1.2B models beat 235B–1T general VLMs by 5–6 points**, which is excellent news for on-prem GPU budgets; and **Marker's Table TEDS of 65.77 is far behind** — its documented weakest area.

> **Benchmark caveat:** LlamaIndex argues OmniDocBench is [approaching saturation](https://www.llamaindex.ai/blog/omnidocbench-is-saturated-what-s-next-for-ocr-benchmarks) — 1,355–1,651 pages across 9 document types, over-weighted toward academic papers, with continuous edit-distance metrics that punish harmless punctuation/spacing differences against a single fixed ground truth. Treat the top ~8 models as statistically indistinguishable and **benchmark on your own 3GPP/vendor-manual sample**.

### 3.2 Tool-by-tool comparison

| Tool | Licence | Architecture | On-prem / air-gap | Formats | Speed | Best for |
|---|---|---|---|---|---|---|
| **Docling** (IBM → Linux Foundation, early 2026) | **MIT** (code); model licences separate | Multi-stage inspectable pipeline (RT-DETR layout + **TableFormer**) *plus* optional VLM path (**Granite-Docling-258M**, Apache-2.0) | **Excellent** — explicit "local execution for sensitive data and air-gapped environments"; pre-download artifacts with `docling-tools` | Widest: PDF, DOCX, PPTX, **XLSX**, HTML, EPUB, images, **EML/MSG**, LaTeX, WAV/MP3 (ASR) | ~0.21 s/page cited (L4 GPU, older versions) | **Default choice for a telecom programme.** MIT, CPU-capable, `DoclingDocument` lossless structure, `HybridChunker` respects tables/headings, native LangChain/LlamaIndex/Haystack integrations. Absent from public leaderboards — benchmark it yourself |
| **MinerU** (OpenDataLab) | Broadly permissive **with extra conditions** — legal review needed | Two backends: `pipeline` (CPU-capable) and `vlm` (MinerU2.5, 1.2B) | Good; VLM path needs ≥8 GB GPU, ~20 GB model download | PDF, images | VLM ~2.1 pages/s (A100-80G), ~4.5 pages/s (H200); pipeline faster on CPU | **Highest accuracy**, best tables/formulas, **109 languages** and clearly the best CJK. The accuracy pick if the licence clears |
| **Marker** (Datalab) | **GPL-3.0 code + RAIL-M weights with a revenue threshold (~$2M)** | Surya model suite (Surya OCR 2 ≈650M VLM); optional `--use_llm` refinement pass | Good technically | PDF, images | **~122 pages/s on H100 batched** (~0.18 s/page effective) | **Highest batch throughput.** But the licence eliminates it for most operators before accuracy matters. Weakest on old/degraded scans (low-50s on olmOCR-Bench old-scans) |
| **Unstructured.io** | Apache-2.0 core; commercial API/platform | Strategy-based (`hi_res`, `fast`, `ocr_only`) | Open-source core self-hostable | 64+ file types | Slower in `hi_res` | Broad format coverage, mature connectors. Evaluated at v0.16.23 in OmniDocBench v1.0; inconsistent on merged-cell tables |
| **LlamaParse** (LlamaIndex) | **Commercial SaaS** | Managed multi-modal parsing | ❌ **Cloud-only — disqualifying for air-gapped** | Broad | — | Strong quality, but not deployable in a sovereign operator environment |
| **Azure Document Intelligence** | **Commercial cloud** | Prebuilt + custom models | ❌ Cloud (limited container options) | Broad, strong forms/tables | — | Only if the operator already has a compliant Azure landing zone |
| **PaddleOCR / PP-StructureV3 / PaddleOCR-VL** | Apache-2.0 | PP-StructureV3 pipeline; PaddleOCR-VL 0.9B VLM | **Excellent** — fully local | PDF, images | — | PaddleOCR-VL-1.5/1.6 are top-3 on OmniDocBench at 0.9B. PP-StructureV3 scores 86.73 composite. Very strong Apache-2.0 + small-model + air-gap combination |
| **Surya** (standalone) | GPL-3.0 / RAIL-M (same as Marker) | OCR, layout, reading order, table rec | Good | Images, PDF | Fast | Use directly if you want components rather than Marker's full conversion |
| **Nougat** (Meta) | CC-BY-NC-4.0 (**non-commercial**) | Academic-document transformer → Markdown/LaTeX | Local | PDF (academic) | Slow | **Largely superseded.** Non-commercial licence rules it out anyway |
| **Table Transformer / TATR** (Microsoft) | MIT | DETR-based table detection + structure recognition | Excellent | Images | Fast | Useful as a *component* to bolt onto a custom pipeline; not a full document converter |

### 3.3 Non-PDF sources in a telecom estate

The 3GPP-focused literature under-serves these, so this is architectural guidance rather than benchmarked results:

- **3GPP specifications** — ship as `.doc`/`.docx`. **Parse the DOCX, not a PDF rendering.** TelcoAI does exactly this, and TSpec-LLM distributes Markdown+DOCX. You get the heading tree, table structure and cross-reference fields for free. Converting to PDF and OCR-ing it back is a self-inflicted wound.
- **Vendor product manuals (Huawei/Ericsson/Nokia)** — often huge PDFs, sometimes CHM/HTML help bundles. Docling (format breadth) or MinerU (accuracy) for PDFs; treat HTML bundles as HTML, preserving the nav tree as your hierarchy.
- **Visio / CAD network diagrams** — `.vsdx` is a zipped OOXML package: extract shape text and connector relationships programmatically to build a **graph**, and only fall back to VLM captioning for rendered images. Don't OCR a diagram you can parse.
- **Excel KPI sheets** — Docling handles XLSX natively. For numeric KPI data, prefer **text-to-SQL over a real table** rather than embedding spreadsheet rows: RAG over numbers is a well-known failure mode.
- **XML/CSV/DB exports** (CM/PM data, MOs, alarm logs) — do not vectorise. Expose as **MCP tools over the source system** so the agent queries live data with filters and aggregations.

The general principle, and the one every ablation in §1.3 supports: **the parser matters less than whether you preserve its structure downstream.** Exporting to Markdown and running a fixed 512-token splitter throws away the exact hierarchy that produced the biggest measured gains.

---

## 4. Vector database & search infrastructure for on-prem / air-gapped operators

### 4.1 Comparison

| System | Licence | Scale ceiling (practical) | Hybrid search | Multi-tenancy | RBAC / row-level | HA | Air-gap | Operational maturity |
|---|---|---|---|---|---|---|---|---|
| **Milvus** | Apache-2.0 (CNCF graduated) | **Billions → 10B+**; distributed query/index/data nodes scale independently; DiskANN + IVF + HNSW + GPU (CAGRA) | Yes (dense + sparse) | Collection- and partition-level; documented multi-tenancy guide | **Mature RBAC** — users → roles → privileges/privilege-groups, scoped per collection/DB | K8s-native operator, replicas | ✅ Fully self-hostable | Highest OSS adoption (~42k+ stars). **Genuinely complex** — you are operating a distributed system. Overkill under ~10M vectors |
| **Qdrant** | Apache-2.0 | ~50M–100M+ per cluster comfortably | Yes (dense + sparse, native fusion) | Payload-based partitioning or tiered sharding | **JWT claims** with collection-level access + expiry + read/write scoping; 5 documented role patterns | Distributed mode; replication | ✅ Excellent | Rust; **fastest on filter-heavy workloads** (community benchmarks: p99 ~12 ms at 10M vs Weaviate ~16 ms, Milvus ~18 ms **[community-benchmark, verify yourself]**). Simplest ops of the dedicated engines |
| **Weaviate** | BSD-3-Clause | Billions claimed; commonly ~50M sweet spot | **Best-in-class native hybrid** (vector + BM25 + filters in one query) | **First-class, purpose-built tenant isolation** | Built-in RBAC — custom roles, collection/tenant/data/cluster-metadata permissions | Replication, sharding | ✅ Excellent | Most ergonomic hybrid search; strong multi-tenancy. Smaller ops community than Milvus |
| **Vespa** | Apache-2.0 | **Billions**, with in-engine multi-stage ranking | Yes — arguably the most expressive (custom ML ranking expressions, in-engine reranking) | Yes | Yes | Production-hardened (Yahoo lineage) | ✅ | **Most capable ranking engine; hardest to operate.** Choose only with Vespa expertise on staff |
| **Elasticsearch / OpenSearch** | Elastic (ELv2/AGPL) / **OpenSearch Apache-2.0** | Hundreds of millions | **Native and excellent** — BM25 is its home turf; `dense_vector` HNSW; built-in RRF | Index/alias per tenant | **Document-level & field-level security** (native ES; OpenSearch security plugin) | Battle-tested | ✅ | **The pragmatic operator choice.** Chat3GPP and TelcoAI both use Elasticsearch. Operators usually already run ELK for logs, so the skills, HA runbooks and audit tooling already exist. Higher vector latency than dedicated engines |
| **pgvector / PostgreSQL** | PostgreSQL licence | **<50M–100M** (with `pgvectorscale`) | Via `tsvector` full-text + vector | Schema/RLS per tenant | **Native row-level security** — the strongest fine-grained authorization model here | Standard PG replication/Patroni | ✅ Excellent | **Most mature ops story, by a wide margin.** If the vector count fits, this is the lowest-risk choice: your DBAs already know it, backup/DR is solved, and RLS gives real per-row entitlements |
| **LanceDB** | Apache-2.0 | Millions; embedded/serverless, object-store native | Yes | App-level | App-level | N/A (embedded) | ✅ | Edge, local-first, data-science workflows. Not a multi-user server |
| **Vald** | Apache-2.0 | Billions (K8s-native, NGT-based) | Limited | K8s-level | K8s-level | K8s-native | ✅ | Niche; small community. **Hard to justify over Milvus [assessment, not benchmarked]** |

### 4.2 Recommendation for a telecom operator

- **Default: OpenSearch (or Elasticsearch) + pgvector.** OpenSearch gives you Apache-2.0 licensing, best-in-class BM25 for spec IDs and acronyms, native RRF, document-level security, and — crucially — it is probably already deployed and already has HA runbooks, audit logging and an on-call rota. Both published open telecom RAG systems (Chat3GPP, TelcoAI) chose Elasticsearch. Use PostgreSQL/pgvector alongside it for structured metadata, entitlements and row-level security.
- **If the vector count exceeds ~100M or you need GPU-accelerated indexing: Milvus.** Budget genuine platform-engineering capacity for it.
- **If per-user document entitlements are the hard requirement (very common in operators — vendor contracts, security specs, confidential CRs): PostgreSQL RLS as the authorization source of truth**, with the vector index enforcing a pre-filter derived from it. Do not rely on post-filtering search results for access control.
- **Avoid managed-only services** (Pinecone, Zilliz Cloud) — architecturally disqualified for air-gapped operation.

---

## 5. Embedding and reranking models for on-prem

### 5.1 Embedding models

MTEB has restructured into **English v2** and **Multilingual (MMTEB)** boards, which are **not directly comparable** — a persistent source of misleading comparisons. Figures below note their board.

| Model | Params | Dims | Max ctx | Licence | Score | Persian? | Notes |
|---|---|---|---|---|---|---|---|
| **KaLM-Embedding-Gemma3-12B** (Tencent) | 11.76B | 3840 | — | Tencent KaLM community licence | **72.32 MMTEB** (#1) | Likely (Gemma 3 base) **[unverified]** | Ceiling model. Non-standard licence — legal review required |
| **Qwen3-Embedding-8B** (Alibaba) | 8B | 4096 (flexible 32–4096) | 32K | **Apache-2.0** | **70.58 MMTEB** | Good (Qwen3: 100+ langs) | **The premium practical open choice.** Retrieval 70.9, STS 81.1 |
| **Qwen3-Embedding-4B** | 4B | 2560 | 32K | Apache-2.0 | 69.45 MMTEB | Good | Best quality/cost balance in the family |
| **Qwen3-Embedding-0.6B** | 0.6B | 1024 | 32K | Apache-2.0 | 64.34 MMTEB | Good | **107 pts/B — best efficiency.** Excellent high-volume baseline |
| **BGE-M3** (BAAI) | 568M | 1024 | 8K | **MIT** | 59.56 MMTEB / ~63 legacy | **Strong — see §5.3** | **Uniquely useful: dense + sparse + multi-vector from one model**, 100+ languages. Used as reranker in Chat3GPP |
| **multilingual-e5-large** | 560M | 1024 | 512 | MIT | 63.22 | **Strong** (58.44 FaMTEB avg) | 112.9 pts/B. Short context is the limitation |
| **jina-embeddings-v3** | 572M | up to 1024 | 8K | CC-BY-NC-4.0 (**non-commercial**) | 62.37 | **Best measured on Persian (59.28 FaMTEB)** | Licence blocks commercial on-prem use; API needed |
| **Llama-Embed-Nemotron-8B** (NVIDIA) | 8B | — | — | NVIDIA open | Reported multilingual MMTEB leader **[single-source]** | Likely strong | Worth evaluating for multilingual on-prem |
| **gte-Qwen3-8B** | 8B | — | 32K | Apache-2.0 | ~68.1 | Good | Solid alternative |
| **Nomic Embed v2** | 137M | 768 | 8K | Apache-2.0 | ~61.4 | Moderate | Very compact |
| **OTel-Embedding** family (GSMA) | 22M / 33M / 34M / 109M / 300M / 335M / 568M / 0.6B / 4B / **8B** | varies | varies | Apache-2.0 (OTel release) | Not on MTEB | 568M variant is **XLM-RoBERTa**-based → best multilingual candidate | **Telecom-domain fine-tuned.** No public MTEB numbers, but domain-tuned embeddings historically beat generic ones on in-domain retrieval. **Benchmark these first** for a telecom programme |

### 5.2 Rerankers

| Model | Params | BEIR nDCG@10 | MIRACL | Licence | Notes |
|---|---|---|---|---|---|
| **jina-reranker-v3** | 0.6B | **61.94** (SOTA among open) | 66.50 (18 langs) | **CC-BY-NC-4.0** | Novel "last but not late" **listwise** interaction — causal attention across query + all candidates in one 131k window, up to 64 docs. HotpotQA 78.56 (multi-hop), FEVER 93.95. **Non-commercial licence blocks on-prem commercial use** |
| **Qwen3-Reranker-4B** | 4B | 61.16 | 67.52 | **Apache-2.0** | **Best commercially-usable open reranker at this quality level** |
| **Qwen3-Reranker-8B / 0.6B** | 8B / 0.6B | — / 56.28 | — / 57.70 | Apache-2.0 | 100+ languages, VL variants. Causal-LM scoring is costlier than a cross-encoder |
| **mxbai-rerank-large-v2** | 1.5B | 61.44 | 57.94 | **Apache-2.0** | Strong BEIR, weaker multilingual. Good latency/quality trade |
| **mxbai-rerank-base-v2** | 0.5B | 58.40 | 55.32 | Apache-2.0 | Latency-sensitive deployments |
| **bge-reranker-v2-m3** | 0.6B | 56.51 (one source reports 51.8) | **69.32 — best multilingual here** | **Apache-2.0** | **The default self-hosted baseline.** Best MIRACL of any model in this table. Used in Chat3GPP. Weak on code (35.97) |
| **ColBERT-v2** | 110M | — | — | **MIT** | Canonical late interaction. `jina-colbert-v2` covers 89 languages (check its licence) |
| **OTel-Reranker** (0.6B / 4B / 8B) | — | Not published | — | Apache-2.0 | Qwen3-based, **telecom fine-tuned**. Benchmark against bge-reranker-v2-m3 on your own gold set |
| Cohere Rerank 4 Pro / Voyage rerank-2.5 / Zerank 2 | — | — | 100+ langs | **Proprietary, API-only** | ❌ Not deployable air-gapped |

### 5.3 Persian (Farsi) + English — specific findings

**FaMTEB** ([ACL Findings EMNLP 2025](https://aclanthology.org/2025.findings-emnlp.614/), [arXiv 2502.11571](https://arxiv.org/abs/2502.11571)) is the authoritative Persian embedding benchmark: 63 datasets, 7 tasks (classification, clustering, pair classification, reranking, retrieval, **summary retrieval**, STS), including the first chatbot/RAG evaluation datasets in MTEB.

| Model | Size (M) | **Avg** | Class. | Cluster. | PairClass. | **Rerank** | **Retrieval** | STS | SumRet. |
|---|---|---|---|---|---|---|---|---|---|
| **Jina-embeddings-v3** | 572 | **59.28** | 62.97 | 59.15 | 83.71 | 61.26 | **43.51** | **78.65** | **65.50** |
| multilingual-e5-large | 560 | 58.44 | 61.70 | 57.19 | 84.04 | **74.34** | 42.98 | 75.38 | 56.61 |
| GTE-multilingual-base | 305 | 57.14 | 58.60 | 57.28 | 84.57 | 69.72 | 41.22 | 75.75 | 60.88 |
| multilingual-e5-base | 278 | 57.03 | 59.97 | 56.52 | 84.04 | 72.07 | 41.20 | 74.45 | 54.58 |
| **BGE-m3** | 567 | ~59.1 | 61.74 | 57.73 | 85.21 | **74.56 (best)** | 43.38 | 76.35 | 61.07 |
| Tooka-SBERT (Persian-specific) | 353 | 52.74 | 61.29 | 56.45 | **87.04** | 58.29 | 27.86 | 76.41 | 59.06 |
| LaBSE | 471 | 48.47 | 62.02 | 56.56 | 78.88 | 55.74 | 21.20 | 73.06 | 47.51 |
| TookaBERT-Base | 123 | 41.17 | **65.54 (best)** | 55.72 | 70.69 | 44.18 | 10.51 | 61.89 | 8.29 |

**Actionable conclusions for a Persian + English telecom deployment:**

1. **BGE-M3 is the best commercially-licensable choice.** It has the **highest Persian reranking score (74.56)**, Persian retrieval essentially tied with Jina (43.38 vs 43.51), an **MIT licence**, and it uniquely provides dense + sparse + multi-vector from a single model — which means one model can drive your entire hybrid retrieval leg. The FaMTEB authors explicitly identify it as "a tailored model for the information retrieval task."
2. **Jina-v3 has the best Persian average but is CC-BY-NC-4.0.** Non-commercial. Do not build an operator platform on it.
3. **Persian-specific models (Tooka-SBERT, TookaBERT, ParsBERT) win on classification/clustering but are poor at retrieval** (Tooka-SBERT 27.86, TookaBERT 10.51 vs BGE-M3's 43.38). Use them for auxiliary classification tasks, not as your retriever.
4. **Qwen3-Embedding is not in FaMTEB.** Given Qwen3.5's claimed **201 languages** and Qwen3's 100+, it is a strong candidate — but **you must benchmark it on FaMTEB yourself before committing**. Do not assume MMTEB rank transfers to Persian.
5. **Absolute Persian retrieval scores are low (~43 nDCG) for every model.** Persian retrieval is genuinely harder than English. Plan for a heavier reranking stage, and consider **query translation to English** for retrieval against English 3GPP specs, keeping Persian only for the user-facing generation layer. Persian is morphologically rich and agglutinative — normalization (ZWNJ handling, Arabic vs Persian ye/kaf) is a real preprocessing requirement.
6. **Recommended stack:** BGE-M3 (dense + sparse) → `bge-reranker-v2-m3` (best-in-class Persian reranking, Apache-2.0) → generation. Evaluate `OTel-Embedding-568M` (XLM-RoBERTa base, telecom-tuned) as the multilingual telecom-specific challenger, and Qwen3-Embedding-4B/8B as the quality ceiling.

---

## 6. Open-weight LLMs for on-prem telecom (mid-2026)

### 6.1 Frontier open weights

| Model | Total / active params | Context | Licence | Available | Notes |
|---|---|---|---|---|---|
| **Kimi K3** (Moonshot) | **2.8T** MoE / 104B active (16 of 896 experts) | 1M | Modified MIT | Weights **from 2026-07-27** | Largest open model. Kimi Delta Attention (**6.3× faster decode at 1M ctx**), Stable LatentMoE, Attention Residuals; ~2.5× scaling-efficiency gain over K2. Native text+image+video. AA Intelligence Index ~57. GPQA Diamond 93.5% (best open). **GSMA leaderboard: kimi-k2.5 = 0.694** ([arXiv 2607.24653](https://arxiv.org/abs/2607.24653v1)) |
| **DeepSeek V4 Pro** | **1.6T** MoE / **49B active** (384 routed + 1 shared) | 1M (384K max output) | **MIT** | ✅ Now | Cost leader (~$0.04/task at list rates). `V4 Flash` = 284B/13B active for cheaper workloads |
| **GLM-5.2** (Zhipu) | **744B** MoE / ~40B active | 1M (131K output) | **MIT** | ✅ Now | Smallest and fastest of the three (~168 t/s); High/Max reasoning modes. Best efficiency of the trillion-class tier |
| **Qwen3.5-397B-A17B** | 397B / **17B active** (512 experts, 10 routed + 1 shared) | **262,144 native**, → ~1.01M via YaRN | **Apache-2.0** | ✅ Now | 3:1 hybrid attention (3× Gated DeltaNet linear + 1× Gated Attention), multimodal RoPE, Qwen3-VL vision tower, MTP. **201 languages** |
| **MiniMax M3** | — | — | Open weight | ✅ | Reported #1 open-weight on BenchLM's BenchAlign v5 at 68.8 **[single-source, methodology-specific]** |

### 6.2 Realistically deployable sizes (this is what matters for an operator)

| Model | Params | Context | Licence | Approx VRAM @ 4-bit | Multilingual / Persian | Notes |
|---|---|---|---|---|---|---|
| **Qwen3.5-122B-A10B** | 122B MoE / 10B active | 262K → 1M | Apache-2.0 | **~70 GB** | 201 langs | Best quality-per-VRAM in the family. Fits 1× H200 (141 GB) at 4-bit with KV headroom |
| **Qwen3.5-35B-A3B** | 35B MoE / 3B active | 262K → 1M | Apache-2.0 | **~22 GB** | 201 langs | 256 experts (8 routed + 1 shared). Extremely fast decode for its quality. **Strong default for RAG generation** |
| **Qwen3.5-27B** (dense) | 27B | 262K | Apache-2.0 | **~17 GB** | 201 langs | Dense is simpler to serve and quantize than MoE |
| **Qwen3.5-9B / 4B / 2B / 0.8B** | — | 262K | Apache-2.0 | ~6.5 / 5.5 / — / — GB | 201 langs | Edge/NOC-workstation tier |
| **Gemma 4 31B** | 31B | 256K | Gemma terms | ~20 GB | **Gemma family is the measured Persian leader (§6.3)** | LiveCodeBench 80 **[single-source]** |
| **gpt-oss-120b** (OpenAI) | 120B MoE | — | Apache-2.0 | ~65 GB | Moderate | **GSMA 0.583**; TeleTables 0.30 |
| **Mistral Small 4** | 24B | 256K | **Apache-2.0** | ~15 GB | Moderate Persian | Single-GPU friendly; European sovereignty story |
| **Llama 3.3 70B** | 70B | 128K | Llama community | ~40 GB | Weak Persian in benchmarks | **GSMA 0.547**; TeleLogs 0.18. Best ecosystem/tooling breadth |
| **Command A** (Cohere) | 111B | 256K | CC-BY-NC (research) | ~60 GB | Multilingual | **RAG-optimized with native grounded-citation output.** GSMA 0.535, and notably **ORANBench 0.82** — above several larger models. **Licence blocks commercial on-prem** |
| **AdaptKey-Nemotron-30b** (GSMA) | 30B | — | Nemotron/LoRA terms | ~19 GB | — | **LoRA fine-tune of NVIDIA Nemotron-3-Nano-30B on 1.3M+ telecom examples** — 3GPP, IETF, network traces, anomaly detection, NF configuration, network slicing. Purpose-built for this exact use case |
| **OTel-LLM-8.3B / 12B / 14B / 20B / 24B / 27B / 32B** | 0.27B–32B | base-dependent | **Apache-2.0** | 5–20 GB | 568M embedding variant is XLM-R | **The recommended starting point.** 8.3B-QnA is #1 on GSMA; 8.3B-Classification hits 99% on TeleLogs; Safety variants are abstention-tuned (directly useful for hallucination control); 20B-Reasoning for multi-hop |

### 6.3 Capability notes

**Long context.** Kimi K3, DeepSeek V4 Pro, GLM-5.2 all ship 1M. Qwen3.5 is 262,144 native, extensible via YaRN — and Qwen explicitly advises keeping **≥128K context to preserve thinking capability**. Practical caution: long context is a *KV-cache* cost, not a free feature (see §8), and repeating the query before and after the context measurably helped in Telco-RAG once context exceeded 1,500 tokens.

**Tool calling.** DeepSeek and GLM are considered most mature for production agentic pipelines **[secondary-source assessment]**. Kimi K3 supports `tool_choice: required`, dynamic tool loading via system messages, strict JSON Schema output, and partial-prefix continuation.

**Persian.** The evidence here is more specific than the marketing:
- **Gemma-2-27B is the measured open-weight Persian leader.** Best few-shot average (0.61) and best zero-shot (0.42) across Persian NLI, reading comprehension, sentiment, NER, and QA; statistically significant at p<0.01 ([arXiv 2510.12807](https://arxiv.org/html/2510.12807v1)). On TARAZ (LREC 2026), Gemma-2-27B reaches **EM 70.6% on BLEnD**, approaching closed-source levels; DeepSeek V3 is the strongest open-weight on PerCul-SAQ and ISN-SAQ.
- Per-task detail: gemma2 leads FarsTail 0.77, ConjNLI 0.63, reading comprehension 0.80, PersianQA 0.67, Persian-SQuAD 0.58. Llama 3.1 is notably weak (ConjNLI 0.12, PersianQA 0.33); Qwen2.5 mid-pack but strong on reasoning/math.
- **Persian fine-tunes lag base multilingual models on knowledge/culture tasks** (TARAZ) but win on generation: `gemma-3-4b-persian` leads Sentiment 77.3%, QA 41.0 EM, MT 23.3 BLEU.
- **Caveat:** the strongest Persian evidence is for Gemma **2** and Qwen **2.5** generation models. Gemma 4 / Qwen3.5 Persian performance is **[unverified]** — but Qwen3.5's jump to 201 languages and Gemma's consistent Persian strength make `Gemma 4 31B` and `Qwen3.5-27B/35B-A3B` the two models to benchmark first. Track the **MIZAN** Persian leaderboard **[referenced but not verified here]**.

**Recommended model portfolio for an operator:**

| Role | Model | Rationale |
|---|---|---|
| Primary RAG generator | `OTel-LLM-27B-IT` or `OTel-LLM-32B-IT` (Apache-2.0) | Telecom post-trained; #1-family on GSMA |
| Persian-facing generator | `Gemma 4 31B` or `Qwen3.5-27B` | Best measured Persian lineage |
| Grounding / abstention | `OTel-LLM-8.3B-Safety` / `12B-Safety` | Abstention-tuned — directly targets hallucination |
| Log RCA / classification | `OTel-LLM-8.3B-Classification` | 99% TeleLogs vs 0.0–0.18 for generalists |
| Multi-hop reasoning | `OTel-LLM-20B-Reasoning` or `Qwen3.5-122B-A10B` | Reasoning traces for cross-spec questions |
| Network-ops agent | `AdaptKey-Nemotron-30b` | Trained on network traces, anomaly detection, NF config |
| Quality ceiling / offline eval judge | `DeepSeek V4 Pro` or `GLM-5.2` (both MIT) | Self-hostable judge — keeps LLM-as-judge inside the air gap |

---

## 7. Serving and orchestration stack

### 7.1 Inference engines

Benchmarks below: H100 80GB, Llama 3.3 70B FP8, unique (non-shared-prefix) prompts, from [cloudai.pt](https://cloudai.pt/vllm-vs-tensorrt-llm-vs-sglang-h100-benchmarks-2026/) / [spheron](https://www.spheron.network/blog/vllm-vs-tensorrt-llm-vs-sglang-benchmarks/) **[third-party benchmarks — reproduce on your own hardware]**.

| Concurrency | vLLM | TensorRT-LLM | SGLang |
|---|---|---|---|
| 1 request | 120 tok/s | 130 tok/s (+8%) | 125 tok/s |
| 10 | 650 | 710 | 680 |
| 50 | 1,850 | **2,100 (+13%)** | 1,920 |
| 100 | 2,400 | **2,780 (+16%)** | 2,460 |
| TTFT p50 @10 req | 120 ms | 105 ms | 112 ms |
| **Cold start** | **~62 s** | **~28 min** (compiled) / 60–90 s (PyTorch backend) | **~58 s** |

| Engine | Strengths | Weaknesses | Choose when |
|---|---|---|---|
| **vLLM** | Broadest model + hardware coverage (incl. ROCm), zero compilation, PagedAttention, chunked prefill, automatic prefix caching (APC), speculative decoding (EAGLE/Medusa/n-gram), widest quantization support | Python scheduler overhead; some benchmarks put peak throughput ~29% below SGLang on dedicated clusters | **The default.** Start here. Turn on `--enable-prefix-caching` and `--enable-chunked-prefill` (15–20% TTFT reduction on long context) |
| **SGLang** | **RadixAttention** — automatic radix-tree prefix KV caching; LMSYS reports **up to 6.4× throughput on shared-prefix workloads**. Zero-overhead C++ scheduler, EAGLE3 speculation, **prefill/decode disaggregation** (most production-proven), scheduler-level structured output, MLA-optimized DeepSeek kernels | Narrower model coverage than vLLM | **Strongly indicated for telecom RAG.** RAG traffic is prefix-heavy by construction: a fixed system prompt, a glossary block, a stable few-shot preamble. Rule of thumb from the benchmarks: **above ~60% shared-prefix traffic, pick SGLang**; below it, vLLM + APC closes most of the gap |
| **TensorRT-LLM** | Highest peak throughput on NVIDIA (13–25%); NVIDIA reports 5× faster TTFT with KV early reuse; 20–40% lower per-token latency at batch 1 | **28-min engine compile** per model/config; NVIDIA-only lock-in; heaviest ops | Stable model, NVIDIA-only fleet, and profiled evidence that the gain justifies the compile tax. The v1.0+ PyTorch backend removes the compile step at some throughput cost |
| **llama.cpp** | CPU/GGUF, tiny footprint, runs anywhere | Low throughput | Edge/NOC-workstation, laptop demos, CPU-only sites |
| **Ollama** | Trivial developer UX | **200–800 tok/s — 3–10× below vLLM**; limited long context | Developer laptops and PoCs **only**. Not a production serving layer |
| **NVIDIA NIM** | Prebuilt optimized containers, enterprise support, on-prem deployable | NVIDIA licensing; model catalogue constrained | Operators wanting a vendor-supported path with an existing NVIDIA relationship |
| **Ray Serve** | Multi-model composition, autoscaling, fractional GPUs, heterogeneous pipelines | Adds a distributed-systems layer | The **orchestration tier above** vLLM/SGLang when serving LLM + embedder + reranker + parser as one autoscaled application. Very good fit for a multi-component RAG platform |

### 7.2 Orchestration frameworks

Overhead measured on an identical agentic RAG workflow (GPT-4.1-mini, BGE-small, Qdrant, Tavily) by [AIMultiple](https://aimultiple.com/rag-frameworks):

| Framework | Overhead | Tokens | Strengths | Use for |
|---|---|---|---|---|
| **LangGraph** | ~14 ms | ~2.03k | Graph/cyclic control flow; **checkpointer persists state to SQLite/Postgres/Redis, resumes after human approval, time-travel debugging**; most mature multi-agent + HITL | **Agent orchestration.** The checkpointer directly solves the "pause for human approval before touching the network" requirement that every production telecom agent has |
| **LlamaIndex** (Workflows 1.0, Feb 2026) | ~6 ms | ~1.60k | 70+ loaders, multi-tier indexes, **smoothest GraphRAG implementation in the ecosystem**, multi-query routing, native MCP | **The retrieval layer.** Best-in-class ingestion and indexing primitives |
| **Haystack 2.x** (2.10, Apr 2026 added `AgenticLoop`) | ~5.9 ms | **~1.57k (lowest)** | Typed `@component` contracts with explicit I/O, **OpenTelemetry-native**, per-step instrumentation, built-in eval, K8s-native, single deployable artifact | **Regulated/audited environments.** If you need traceability and audit logs and want each component independently mockable and testable, this is the disciplined choice |
| **DSPy 2.6** | **~3.53 ms (lowest)** | ~2.03k | Signature-first programs; **MIPRO-v2 compiler auto-optimizes prompts against your metric**; model-portable | **Once you have a gold set.** Instead of hand-tuning the glossary prompt, the query-decomposition prompt and the reranking threshold, compile them. Steep mental-model shift |
| **semantic-router** | — | — | Fast embedding-based intent/query routing without an LLM call | **Directly applicable.** Route "spec lookup" vs "KPI query" vs "log RCA" vs "config change" to different pipelines. Cheaper and lower-latency than LLM-based routing — and conceptually the same trick as Telco-RAG's NN router |

**Consensus production pattern:** *LlamaIndex for retrieval + LangGraph for orchestration + RAGAS/DeepEval in CI + Phoenix or Langfuse for tracing.* Use Haystack instead if audit discipline outweighs ecosystem breadth — which for a regulated operator it plausibly does.

### 7.3 Agent protocols

| Protocol | Version (Jul 2026) | Governance | Purpose | Telecom relevance |
|---|---|---|---|---|
| **MCP** | **`2026-07-28`** (5th spec release) | Linux Foundation | Agent ↔ tools/data | **Stateless core** — moved from bidirectional stateful to request/response, so servers deploy on serverless/edge and are cacheable and routable. **Auth hardened to production OAuth 2.0/OIDC** (Entra, Okta) — no workarounds. **Versioned extensions framework** (MCP Apps for interactive UI, Tasks for long-running work). **12-month deprecation policy.** >400M monthly SDK downloads (4× YoY). **Cisco's controller-level MCP server pattern is the reference design for telecom: wrap approved controller APIs as MCP tools rather than giving agents raw CLI access** ([spec](https://blog.modelcontextprotocol.io/posts/2026-07-28/)) |
| **A2A** | **v1.0** | Linux Foundation (LF AI & Data); absorbed IBM's ACP in Aug 2025 | Agent ↔ agent, cross-org / cross-framework | **150+ organizations**, integrated across Google/Microsoft/AWS, production deployments across multiple industries. v1.0 added multi-protocol support, **enterprise multi-tenancy**, **Signed Agent Cards for cryptographic identity**, and web-aligned architecture for standard security/load-balancing patterns. LangGraph and CrewAI agents interoperate without sharing internal memory. **DT's MINDR intends to use A2A for agent coordination** ([LF announcement](https://www.linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year)) |

The two are complementary, not competing: **MCP for tool access, A2A for agent coordination.** Both JSON-RPC, both Linux Foundation.

---

## 8. GPU hardware sizing for on-prem RAG

### 8.1 The correct mental model

**Decode is memory-bandwidth-bound, not FLOPs-bound.** The cleanest demonstration: H100 SXM and H200 have *identical* compute silicon (1,979 BF16 TFLOPS with sparsity), yet H200's 141 GB @ 4.8 TB/s serves far more concurrent traffic than H100's 80 GB @ 3.35 TB/s. **Size the KV cache first; buy bandwidth, not TFLOPs.**

| GPU | HBM | Bandwidth | Notes |
|---|---|---|---|
| A100 80GB | 80 GB | 2.0 TB/s | INT8/FP16 only, no FP8 |
| H100 SXM | 80 GB | 3.35 TB/s | FP8 |
| **H200** | **141 GB** | **4.8 TB/s** | Often the cost-per-token winner for 70B-class: fits FP16 70B without model parallelism. ~1.4–1.9× H100 inference throughput at ~20% rate premium |
| **B200** | **192 GB** | **8.0 TB/s** | Native FP4. ~2.4–3× fewer GPUs than H100 for equal inference throughput |
| GB200 / GB300 (Blackwell Ultra) | 288 GB | 8 TB/s | Rack-scale NVL72 |
| AMD MI355X | **288 GB** | ~8 TB/s | CDNA 4; ROCm 7 |
| AMD MI400/MI455X | 432 GB HBM4 | ~19.6 TB/s | **H2 2026 ship; cloud availability possibly Q1 2027** |
| Intel Gaudi 3 | 128 GB | 3.7 TB/s | Priced 40–50% below equivalent NVIDIA instances |

### 8.2 The sizing procedure

1. **Weight memory** = params × bytes/param (FP8/INT8 ≈ 1 byte; 4-bit ≈ 0.5 byte + overhead).
2. **Usable VRAM** = capacity × `gpu_memory_utilization` (vLLM default 0.9). Target **70–80% steady state** in production for long-prompt and speculative-draft headroom.
3. **Per-request KV cache** = `2 × num_layers × num_kv_heads × head_dim × bytes × context_length`.
4. **Max concurrency per GPU** = (usable VRAM − weights) ÷ per-request KV. Then discount for your latency SLO.
5. **Replica count** = peak demand tok/s ÷ *measured* sustained tok/s per replica at your batch size and context. Add ~30% headroom.

**Worked example (from [dreaming.press](https://dreaming.press/posts/llm-serving-capacity-planning.html)):** Llama-70B-class on 1× H200. Weights at FP8 = 70 GB. Usable = 0.9 × 141 = 127 GB. KV budget = 57 GB. Per-request KV at 8K context = 2.68 GB → **~21 concurrent requests per GPU.** At 128K context, a *single* request holds ~42.9 GB — over half the card.

That last number is the most important sizing fact in this section: **an unbounded context window is a denial-of-service vector against your own cluster.** Cap context by policy (16K–32K is ample for document Q&A) — this is a precondition of any credible sizing, not a tuning detail.

### 8.3 Sizing for 200 concurrent RAG users

**Assumptions** (state yours explicitly; these are illustrative):
- 200 named concurrent users → **~20–40 simultaneously *active* generations** (interactive Q&A has long think/read gaps; a 10–20% concurrency factor is typical).
- RAG prompt: ~4K–8K tokens retrieved context + query.
- Output: ~500 tokens.
- SLO: TTFT < 2 s, ≥20–30 tok/s per user (above reading speed).

**Reference anchors** (all **[third-party, verify on your hardware]**): 1× H100 running Llama 3.1 8B in vLLM peaks ~**12,500 tok/s aggregate**, sub-80 ms TTFT at low concurrency, ITL 11–21 ms. 1× H200 on a 70B at FP8 reaches **>3,800 tok/s/GPU**. 8× H100 in MLPerf delivered 24,525 tok/s total (~3,066/GPU). B200 sustains ~3,500 tok/s/GPU at interactive settings.

| Tier | Generation model | Serving config | Rationale |
|---|---|---|---|
| **Entry** | `OTel-LLM-8.3B` / `Qwen3.5-9B` FP8 | **2× H100 80GB** (1 active + 1 for embedder/reranker/parser + failover) | 8B at FP8 = ~8 GB weights, leaving ~64 GB for KV → hundreds of concurrent 8K-context slots. A 12,500 tok/s aggregate ceiling comfortably covers 40 active × 30 tok/s = 1,200 tok/s |
| **Recommended** | `OTel-LLM-32B` or `Qwen3.5-35B-A3B` FP8 | **2× H200** for the LLM (TP=2) + **1× L40S/A100** for embedder + reranker + parser | 35B-A3B activates only 3B/token → very high decode throughput. Two H200s give 282 GB, ~250 GB usable, ~215 GB KV budget at FP8 → ample for 40 active users at 8K–16K |
| **High-capacity** | `Qwen3.5-122B-A10B` FP8 | **4× H200** (TP=4) + 1–2× L40S for the retrieval tier | ~122 GB weights FP8 across 4 cards; large KV budget supports 32K context at 40+ active users |
| **Batch / ingestion** | MinerU2.5 VLM + embedding backfill | **1–2× L40S or A100 80GB**, scheduled off-peak | MinerU2.5 at ~2.1 pages/s on A100 → ~180k pages/day/GPU. Sizing the *initial* corpus ingest usually dominates the steady-state need |

**Practical guidance:**
- **Separate the tiers.** Give embedder, reranker and document parser their own GPU(s). Contending with the LLM for HBM is the most common self-inflicted capacity failure.
- **Measure p95/p99, never the mean.** A configuration with a good mean and an ugly tail generates exactly the support tickets that become case studies.
- **Headline throughput at batch 64 does not predict production at batch 3 with bursty arrivals.** Benchmark your own arrival pattern.
- **SGLang + RadixAttention is disproportionately valuable here** because every RAG request shares the system prompt and glossary preamble.
- **Reserve 20–40% of VRAM above weights.** Putting 70 GB of weights on an 80 GB card yields a concurrency of 1–2.

### 8.4 Quantization trade-offs

| Format | Bits | Hardware | Accuracy | When |
|---|---|---|---|---|
| **BF16/FP16** | 16 | All | Reference | Evaluation baseline only |
| **FP8 (E4M3)** | 8 | Hopper+, MI300+ | **Near-lossless** — the consensus "gold standard" | **Default for production serving.** 2× memory saving with negligible quality loss |
| **MXFP8 / MXINT8** | 8 | Blackwell, MI355+ | Near-lossless; MXINT8 *beats* MXFP8 on all 12 models tested ([arXiv 2510.25602](https://arxiv.org/html/2510.25602v1)) | Where hardware supports it |
| **NVFP4** | 4 | **Blackwell only** | Best 4-bit accuracy — **96.6% top recovery**; 16-element blocks + E4M3 scales + two-level micro-block scaling | Best 4-bit choice on Blackwell. 2×+ throughput over dequant-overhead INT4 |
| **MXFP4** | 4 | Blackwell **and AMD Instinct** | **92.3% top recovery — a >4-point gap below NVFP4.** MR-GPTQ calibration closes much of it (RTN 89.47 → MR-GPTQ 93.31) | **The only 4-bit format portable across NVIDIA and AMD.** Use MR-GPTQ, not RTN |
| **AWQ (INT4)** | 4 | Any (Marlin kernel) | Activation-aware; generally beats plain GPTQ on perplexity and MMLU/HumanEval | **Best INT4 on pre-Blackwell (Hopper/Ampere).** `--quantization awq` in vLLM |
| **GPTQ (INT4)** | 4 | Any | Second-order/inverse-Hessian weight updates | Broadest ecosystem support and **LoRA adapter compatibility in vLLM** — matters if you serve multiple telecom fine-tunes off one base |
| **NVINT4 + Hadamard rotation** | 4 | Blackwell | **97.12% recovery with MR-GPTQ — beats NVFP4** | Research-forward; note that rotation *helps* INT4 but slightly *hurts* NVFP4 (small group sizes already mitigate outliers) |

**Guidance:** serve at **FP8** unless memory forces you lower. If you must go 4-bit, use **NVFP4 on Blackwell**, **MXFP4 + MR-GPTQ if you need AMD portability**, **AWQ on Hopper/Ampere**. **Re-run your telecom gold set after quantizing** — quantization damage is not uniform, and MCQ accuracy can hold while citation accuracy and abstention behaviour degrade.

### 8.5 Alternatives to NVIDIA

- **AMD MI355X (CDNA 4, shipping):** 288 GB HBM — better memory economics than B200's 192 GB for large MoE models. **ROCm 7 is the inflection point**: PyTorch, vLLM, SGLang, llm-d, FlashInfer and AMD Quark all supported; Llama, Mistral, Qwen, DeepSeek confirmed working. MLPerf: MI355X reached near-parity with B200 on Llama 2 70B LoRA (10.18 vs 9.85 min). **Real option for 70B–400B inference if you have engineering depth and no custom CUDA kernels.** Note AT&T trained OTel 2.0 on AMD hardware — an existence proof in this exact domain.
- **AMD MI400/MI450 (Helios):** H2 2026 first deployments (OpenAI, Meta, Oracle commitments); cloud availability possibly Q1 2027. **No AMD-published $/M-token figure as of mid-2026 — treat MI400 TCO as forward-looking.** ~85% of B200 training performance at an estimated 25–30% lower price.
- **Intel Gaudi 3:** available, 40–50% cheaper instances, viable for dedicated inference if you can absorb a less mature stack. **Gaudi 4 roadmap unconfirmed and Intel's datacenter AI trajectory is under strategic review** — a real roadmap risk for a multi-year operator programme.
- **Stay on NVIDIA if** you depend on custom CUDA kernels, TensorRT-LLM, NIM, or 1,000+ GPU distributed training.

---

## 9. RAG evaluation: frameworks, metrics and gold sets

### 9.1 Frameworks

| Framework | Licence | Core metrics | Production monitoring | CI/CD | Best for |
|---|---|---|---|---|---|
| **RAGAS** | Apache-2.0 | Faithfulness, answer relevancy, context precision, context recall — **most are reference-free** | No (eval library only) | Custom scripts | **Fastest path to RAG-specific numbers.** Its key property: metrics **separate retrieval failures (context precision/recall) from generation failures (faithfulness)** — exactly the diagnostic split you need |
| **DeepEval** | Apache-2.0 | **50+ metrics** across RAG, agents, multi-turn, **MCP**, safety, image; G-Eval; splits retriever (contextual relevancy/precision/recall) from generator (answer relevancy, faithfulness) | Limited | **Yes — pytest plugin** | **The CI regression gate.** "Pytest for LLMs." Assert on metrics like unit tests |
| **TruLens** | Apache-2.0 | **RAG Triad**: context relevance, groundedness, answer relevance; OpenTelemetry feedback functions | **Yes** (dashboard) | Limited | Production monitoring with step-level diagnosis |
| **Arize Phoenix** | Open source | Hallucination, embedding drift, span-level evals | **Yes** | Yes (OpenTelemetry) | **Vendor-neutral OTel-native tracing + eval.** Runs locally or self-hosted — **air-gap friendly** |
| **Langfuse** | Open source | Tracing, online evals, prompt management | Yes | Yes | Self-hostable production tracing alternative to LangSmith |
| **LangSmith** | **Hosted/proprietary** | Custom evaluators, run tracking, dataset regression | Yes | Yes | ❌ Hosted — problematic for air-gapped operators |
| **promptfoo** | Open source | Declarative multi-model comparison, **red-teaming** | No | Yes | Model/prompt selection and adversarial testing |
| **ARES** | Open source | Automated RAG eval with synthetic training + PPI confidence intervals | No | — | Academic; **statistically-grounded confidence intervals** — genuinely useful when you must report uncertainty **[not independently verified in this research]** |
| **RAGChecker** | Open source | Claim-level recall/precision | No | — | **Used by TelcoAI** with Llama 3.3 70B as claim extractor and checker. Claim-level granularity is well suited to spec answers |

### 9.2 Metrics and thresholds

| Metric | Definition | Measures | 2026 practitioner-consensus threshold |
|---|---|---|---|
| **Context precision** | Fraction of retrieved chunks actually relevant; rewards relevant chunks ranked early | Retrieval noise | **≥ 0.70** (lowest, because a reranker can clean up residual noise) |
| **Context recall** | Whether retrieved context contains everything needed | Retrieval gaps | **≥ 0.80** (a starved retriever is an immediate user-visible failure) |
| **Faithfulness / groundedness** | Every claim in the answer supported by retrieved context; RAGAS decomposes into atomic claims and verifies each | Hallucination | **≥ 0.75–0.85** (pushing to 0.95 with a generic judge usually penalizes legitimate paraphrase rather than catching real hallucination) |
| **Answer relevancy** | Does the answer address the question | Evasiveness | **≥ 0.80** |
| **Citation accuracy** | Do cited spec/clause references actually support the claim | Traceability | **Domain-specific; for telecom this should be near-mandatory at ≥0.95.** An answer citing the wrong clause is worse than no answer |
| **Hallucination rate** | Unsupported claims / total claims | Safety | Track as the inverse of faithfulness; alert on drift |
| **Claim recall** | Ground-truth claims present in the response | Retriever effectiveness at claim level | TelcoAI reports 0.83; use as the retrieval-quality proxy |

Thresholds from [particula.tech](https://particula.tech/blog/deepeval-vs-ragas-vs-trulens-rag-evaluation-stack). Treat them as starting gates to be re-calibrated on your own corpus, not as universal truths.

### 9.3 Telecom-specific metrics you should add

The generic set is insufficient for standards QA. Add:

1. **Release/version correctness** — does the answer cite the release the user asked about? A Rel-15 answer to a Rel-18 question is a *silent* failure that faithfulness scores as perfect. This is the highest-severity domain-specific failure mode and no off-the-shelf metric catches it.
2. **Table-cell binding accuracy** — for table-derived answers, is the row/column/footnote binding correct? SEM-RAG's 22.1% → 2.8% error reduction was measured on exactly this. Given TeleTables' 0.618 ceiling, assume this is your weakest axis until proven otherwise.
3. **Abstention rate and abstention correctness** — how often does the system decline, and is it right to? OTel ships explicit `-Safety` abstention-tuned variants precisely because this matters operationally.
4. **Robustness / Correct Flip Rate** — TeleResilienceBench's methodology. A ~28% CFR on TeleQnA means benchmark accuracy materially overstates deployable reliability. Perturb your gold questions and measure flips.
5. **Multi-hop depth accuracy** — stratify your gold set by 1/2/3-hop as SEM-RAG does. Aggregate accuracy hides the cliff (GraphRAG: 82.5% → 58.7% from 1 to 3 hops).

### 9.4 Building the gold set

1. **Stratify deliberately.** Mirror the axes that actually differentiate systems: by question type (lexicon / definition / parameter lookup / table-cell / formula / procedure / cross-release delta), by hop depth (1/2/3), by source modality (prose / table / figure / formula), and by language (Persian / English / code-switched).
2. **Recruit real engineers, and capture their real questions.** TeleQnA's own most interesting result is that GPT-4 (74.91%) *outperformed* active telecom professionals (64.86%) — while both scored worst on Standards Specifications (64.78% vs 56.33%). Human expert performance is your realistic ceiling and your calibration anchor.
3. **Bootstrap with synthetic, validate with humans.** Every benchmark in §1.1 did this: TeleQnA (automated generation + human input at multiple stages), TeleTables (500 **human-verified** from 2,220 extracted tables), ORAN-Bench-13K (3-stage LLM pipeline), Tele-Eval (Mixtral generation + regex + LLM filtering). Budget for the human validation pass — it is what separates a usable gold set from a plausible-looking one.
4. **Record ground-truth provenance,** not just answers: the minimal supporting clause, table cell or formula span. This is what makes context recall, MRR@10 and citation accuracy computable, and it is what SEM-RAG and TelcoAI both required.
5. **Keep a held-out slice you never tune on.** ~10% is the OTel convention.
6. **Size guidance:** ~200–500 stratified, provenance-annotated questions is enough for a meaningful CI gate; 1,000+ for release decisions. Quality of annotation beats volume.

### 9.5 LLM-as-judge with human calibration

- **Judges correlate 85–95% with human evaluation** on general criteria — good, not sufficient.
- **The critical, documented blind spot: no LLM-judge framework can distinguish factually wrong context from correct context.** A RAG system can score **0.95 faithfulness and still produce a wrong business answer** if the retrieved content is stale or incorrect ([Atlan](https://atlan.com/know/llm-evaluation-frameworks-compared/)). For 3GPP this is acute: retrieving the *right-looking* clause from the *wrong release* scores as perfectly faithful. **Faithfulness measures grounding, not correctness — never present it as accuracy.**
- **Calibration protocol:** have 2–3 telecom experts independently label a 100–200 item slice; measure inter-annotator agreement first (if humans disagree, the metric is under-specified); then measure judge-vs-human agreement per *stratum* — judges degrade unevenly, typically worst on table and formula questions; re-calibrate whenever you change judge model, prompt, or corpus.
- **Use a self-hosted judge.** `DeepSeek V4 Pro` or `GLM-5.2` (both MIT) keep evaluation inside the air gap. KG2QA used DeepSeek-V3 as judge; TelcoAI used Llama 3.3 70B. Do not build an evaluation pipeline that requires shipping operator documents to an external API.
- **Never let the judge be the same model as the generator** — self-preference bias is well documented.
- **Anchor with a deterministic MCQ suite alongside the judge.** The GSMA `ot-lite` benchmarks give you objective, reproducible, comparable numbers with no judge variance. Run both: MCQ for regression detection, LLM-judge for open-ended quality.

---

## 10. Synthesised reference architecture

```
┌─ INGESTION (offline, GPU batch) ─────────────────────────────────────────┐
│ 3GPP .docx ──► native DOCX parse (heading tree, tables, cross-refs)      │
│ Vendor PDFs ──► Docling (MIT) │ MinerU2.5 (accuracy) │ PaddleOCR-VL      │
│ Visio .vsdx ──► OOXML shape+connector extraction ──► graph               │
│ XLSX KPIs ──► Docling ──► relational table (NOT vectorised)              │
│ XML/CSV/DB ──► left in place, exposed as MCP tools                       │
│                                                                          │
│   ▼ Section-aware hierarchical chunking, 125–250 tokens                  │
│   ▼ Full section title path prepended (free contextual retrieval)        │
│   ▼ Metadata: Release / Series / Spec / Version / clause / page coords   │
│   ▼ Tables ──► typed graph (row/col/predicate bindings) + NL description │
│   ▼ Formulas ──► LaTeX + operator graph                                  │
│   ▼ Figures ──► VLM description inlined behind [IMG_nnn] marker          │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
┌─ STORAGE (air-gapped) ────────────┴──────────────────────────────────────┐
│ OpenSearch: BM25 inverted index + dense HNSW + RRF + doc-level security  │
│ PostgreSQL: metadata, entitlements, row-level security, KPI tables       │
│ (Milvus only if >100M vectors)                                           │
│ Embeddings: BGE-M3 (dense+sparse, MIT, best Persian rerank lineage)      │
│             │ evaluate OTel-Embedding-568M (telecom, XLM-R)              │
│             │ evaluate Qwen3-Embedding-4B (quality ceiling)              │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
┌─ QUERY (online) ──────────────────┴──────────────────────────────────────┐
│ semantic-router ──► intent (spec lookup / KPI / log RCA / config)        │
│   ▼ Glossary augmentation (TR 21.905 + internal + vendor)                │
│   ▼ Query decomposition ──► ≤3 standalone sub-queries + ≤5 follow-ups    │
│   ▼ Metadata extraction (Release/Series/Spec) ──► hard pre-filter        │
│   ▼ NN series router (2-stream MLP; series-summary alignment dominant)   │
│   ▼ HyDE / candidate answers ──► enriched query embedding                │
│   ▼ Hybrid BM25 + dense ──► RRF ──► top-100..150                        │
│   ▼ bge-reranker-v2-m3 (Apache-2.0) ──► top-10..20                      │
│   ▼ Multi-hop traversal over the typed graph for cross-references        │
│   ▼ Multi-modal fusion: re-attach referenced figures/tables              │
│   ▼ Generate with query repeated before AND after context                │
│   ▼ Grounded citation (spec + clause + release) or explicit abstention   │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
┌─ SERVING ─────────────────────────┴──────────────────────────────────────┐
│ SGLang (RadixAttention — RAG is prefix-heavy) or vLLM + prefix caching   │
│ Ray Serve above it for multi-model composition and autoscaling           │
│ Generator: OTel-LLM-27B/32B (Apache-2.0, telecom) @ FP8                  │
│ Persian:   Gemma 4 31B or Qwen3.5-27B  │ Log RCA: OTel-8.3B-Classif.     │
│ Separate GPU(s) for embedder + reranker + parser                         │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
┌─ AGENTS ──────────────────────────┴──────────────────────────────────────┐
│ LangGraph (checkpointer ──► durable pause-for-human-approval)            │
│ Tools exposed ONLY via controller-level MCP servers (2026-07-28,         │
│   stateless core, OAuth 2.1/OIDC against operator IdP)                   │
│ A2A v1.0 with Signed Agent Cards for cross-domain agent coordination     │
│ Autonomous: triage, evidence gathering, correlation, RCA, RF/QoS tuning  │
│ Human-gated: route policy, segmentation, multi-domain remediation        │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
┌─ EVALUATION ──────────────────────┴──────────────────────────────────────┐
│ CI gate: DeepEval (pytest) + RAGAS  │ Tracing: Phoenix/Langfuse (OTel)   │
│ Objective anchor: GSMA ot-lite (TeleQnA, TeleTables, ORANBench, TeleLogs)│
│ Gold set: 200–500 stratified, provenance-annotated, expert-validated     │
│ Judge: self-hosted DeepSeek V4 Pro / GLM-5.2 (MIT) ≠ generator           │
│ Telecom metrics: release correctness, table-cell binding, abstention,    │
│                  citation accuracy, Correct Flip Rate, per-hop accuracy  │
└──────────────────────────────────────────────────────────────────────────┘
```

### Highest-confidence recommendations, ordered by measured impact

| # | Action | Evidence |
|---|---|---|
| 1 | **Parse 3GPP from DOCX and chunk on the section hierarchy; never split a table** | Largest single ablation gain: +14.3% recall (TelcoAI 0.63 → 0.72) |
| 2 | **Start from the OTel model family rather than a generic base** | An 8.3B telecom model beats Gemini 3.1 Pro by 10 points on the GSMA leaderboard |
| 3 | **Compile tables and formulas into structure rather than flattening to text** | TeleQnA 81.2% → 94.1%; formula-heavy 51–59% → 91.5%; row/col errors 22.1% → 2.8% |
| 4 | **Hybrid BM25 + dense with RRF — non-negotiable for spec IDs and acronyms** | +3 points recall (TelcoAI); −25% failures over dense-only (Anthropic) |
| 5 | **Glossary augmentation from TR 21.905** | +6.0% on lexicon; ~20 lines of code |
| 6 | **Chunk at 125–250 tokens, not 500** | +2.9% at equal context (Telco-RAG); confirmed independently by Telco-oRAG |
| 7 | **Hard-filter on Release/Version metadata** | Prevents the highest-severity silent failure; faithfulness metrics cannot detect it |
| 8 | **Neural series router before retrieval** | 80.6% top-3 (beats GPT-4o's 70.8%); −45% RAM |
| 9 | **BGE-M3 + bge-reranker-v2-m3 for Persian + English** | Best Persian rerank (74.56 FaMTEB) and retrieval (43.38) among commercially-licensable models |
| 10 | **FP8 serving on SGLang; cap context at 16–32K by policy** | FP8 near-lossless; RadixAttention up to 6.4× on shared prefixes; a single 128K request consumes 42.9 GB |
| 11 | **Expose network tools only through controller-level MCP servers; gate write actions behind LangGraph checkpoints** | Cisco's reference pattern; universal across DT MINDR and every documented production deployment |
| 12 | **Measure release correctness and table-cell binding, not just faithfulness** | A system can score 0.95 faithfulness and still be wrong; TeleTables ceiling is 0.618 |

---

## Source index

**Telecom benchmarks/models:** [TeleQnA](https://arxiv.org/abs/2310.15051) · [TeleQnA GitHub](https://github.com/netop-team/TeleQnA) · [TeleTables](https://arxiv.org/html/2601.04202v1) · [ORAN-Bench-13K](https://arxiv.org/abs/2407.06245) · [TSpec-LLM](https://arxiv.org/abs/2406.01768) · [SPEC5G](https://arxiv.org/abs/2301.09201) · [TelecomGPT](https://arxiv.org/html/2407.09424v1) · [Tele-LLMs](https://arxiv.org/abs/2409.05314) · [NetLLM](https://arxiv.org/html/2402.02338v3) · [TeleResilienceBench](https://arxiv.org/html/2605.09929v1)

**Telecom RAG:** [Telco-RAG](https://arxiv.org/html/2404.15939v3) · [Telco-RAG GitHub](https://github.com/netop-team/Telco-RAG) · [Telco-oRAG](https://arxiv.org/abs/2505.11856) · [Chat3GPP](https://arxiv.org/html/2501.13954) · [Chat3GPP GitHub](https://github.com/huangl22/Chat3GPP) · [TelcoAI](https://aclanthology.org/2025.findings-ijcnlp.80/) · [SEM-RAG](https://arxiv.org/html/2605.08997v1) · [KG2QA](https://github.com/luozhongze/KG2QA/)

**GSMA Open Telco:** [Models](https://www.open-telco.ai/models/) · [Leaderboard](https://huggingface.co/datasets/GSMA/leaderboard) · [OTel GitHub](https://github.com/farbodtavakkoli/OTel) · [OTel 2.0 / AMD](https://www.fierce-network.com/broadband/atts-ai-advice-stop-racing-stoplight-stoplight)

**RAG patterns:** [Anthropic Contextual Retrieval](https://www.anthropic.com/engineering/contextual-retrieval) · [CRAG](https://arxiv.org/html/2401.15884) · [Self-RAG](https://proceedings.iclr.cc/paper_files/paper/2024/file/25f7be9694d7b32d5cc670927b8091e1-Paper-Conference.pdf) · [Advanced RAG survey](https://atlan.com/know/advanced-rag-techniques/)

**Parsing:** [OmniDocBench](https://github.com/opendatalab/OmniDocBench) · [MinerU2.5-Pro](https://arxiv.org/html/2604.04771) · [PaddleOCR-VL-1.6](https://arxiv.org/pdf/2606.03264) · [Docling](https://github.com/docling-project/docling) · [Docling paper](https://arxiv.org/pdf/2501.17887) · [OmniDocBench saturation](https://www.llamaindex.ai/blog/omnidocbench-is-saturated-what-s-next-for-ocr-benchmarks)

**Embeddings/rerankers:** [FaMTEB](https://aclanthology.org/2025.findings-emnlp.614.pdf) · [MTEB](https://github.com/embeddings-benchmark/mteb/) · [MTEB 2026 leaderboard](https://www.codesota.com/benchmarks/mteb) · [jina-reranker-v3](https://arxiv.org/html/2509.25085v1)

**Models/serving/hardware:** [Qwen3.5](https://github.com/QwenLM/Qwen3.5/blob/main/README.md) · [Kimi K3](https://arxiv.org/abs/2607.24653v1) · [Trillion-scale MoE comparison](https://www.marktechpost.com/2026/07/18/kimi-k3-vs-deepseek-v4-pro-vs-glm-5-2-open-trillion-scale-moe-models-compared-on-benchmarks-license-and-serving-cost/) · [Persian LLM benchmark](https://arxiv.org/html/2510.12807v1) · [TARAZ](http://www.lrec-conf.org/proceedings/lrec2026/pdf/2026.lrec2026-1.411.pdf) · [Engine benchmarks](https://cloudai.pt/vllm-vs-tensorrt-llm-vs-sglang-h100-benchmarks-2026/) · [Capacity planning](https://dreaming.press/posts/llm-serving-capacity-planning.html) · [FP4 quantization](https://arxiv.org/pdf/2509.23202) · [INT vs FP](https://arxiv.org/html/2510.25602v1) · [MXFP PTQ](https://arxiv.org/pdf/2601.09555)

**Agents/eval:** [MCP 2026-07-28](https://blog.modelcontextprotocol.io/posts/2026-07-28/) · [A2A v1.0](https://www.linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year) · [DT MINDR](https://www.telekom.com/en/media/media-information/archive/mindr-ai-agents-in-the-network-1102724) · [Eval frameworks](https://atlan.com/know/llm-evaluation-frameworks-compared/) · [Eval thresholds](https://particula.tech/blog/deepeval-vs-ragas-vs-trulens-rag-evaluation-stack)
