# P10 — Performance, Hardware Sizing & Observability

## Purpose

Ensure ANSP meets latency, throughput, availability, and cost constraints as usage grows from Core pilot to multi-department.

## Objectives

1. Define SLOs/SLIs.  
2. Size CPU/GPU/RAM/storage/network.  
3. Load test retrieval + generation.  
4. Full observability (metrics, logs, traces) without leaking prompt secrets to unauthorized systems.

## Target SLOs (starting point — adjust in measurement)

| SLI | SLO |
|-----|-----|
| Availability | 99.5% Core hours (tighten later) |
| p95 end-to-end latency | ≤ 5–8 s for standard Q&A |
| Error rate | ≤ 1% |
| Ingest job success | ≥ 98% |
| Index freshness (approved doc) | ≤ 1 hour to searchable |

## Hardware reference profiles

### Profile A — Core pilot (approx.)

| Component | Guidance |
|-----------|----------|
| LLM inference | 1× high-memory GPU (e.g., 48–80GB class) for 7B–14B quantized, or CPU-only for smaller models with higher latency |
| Embedding / rerank | 1× GPU or strong CPU pool |
| Vector DB + BM25 | 3-node CPU cluster, NVMe |
| App / API | 3× 8 vCPU / 32GB |
| Object storage | Multi-TB, versioned, encrypted |
| Staging | 50–70% of prod |

### Profile B — Multi-dept + agents

- Separate inference pools for interactive vs batch summarization  
- Horizontal retrieval scaling  
- Optional dedicated graph DB nodes  
- Hot/warm storage tiers for logs-derived corpora  

Exact BOM requires P08 latency measurements on candidate models.

## Observability

- Golden signals: latency, traffic, errors, saturation (GPU mem, queue depth)  
- Quality signals: faithfulness sample rate, citation miss rate  
- Security signals: blocked DLP hits, ACL denials, anomalous query spikes  

## Deliverables

1. Capacity plan + BOM  
2. Load test report  
3. Dashboards + alert runbooks  
4. Cost model per 1k queries  

## Acceptance criteria

- [ ] SLOs met under projected Core load × 2  
- [ ] Failure injection tested (GPU down, DB failover)  
- [ ] No raw prompts with PII in unrestricted log sinks  
