# P06 — Ingestion, Chunking, Versioning & Catalog Pipeline

## Purpose

Industrialize document processing so steward uploads become reliable, versioned, ACL-tagged chunks — not a one-off script.

## Objectives

1. Parse PDF/DOCX/HTML/XML with telecom-aware structure.  
2. Section-aware chunking (3GPP clauses, vendor TOC).  
3. Deduplicate and version corpora.  
4. Maintain searchable catalog + lineage.  
5. Support re-index and rollback.

## Pipeline stages

```text
Upload → Malware scan → Metadata validate → Parse →
Normalize → Chunk → Embed → Index (dense+sparse) →
Catalog update → Quality sample → Notify steward
```

## Special handling

| Doc type | Handling |
|----------|----------|
| 3GPP | Preserve clause numbers; don’t split mid-table if avoidable |
| Vendor alarms | Keep alarm ID as searchable key field |
| Scanned PDFs | OCR queue; mark lower confidence |
| XML/YANG | Schema-aware extraction |
| PPTX | Slide + notes extraction |

## Deliverables

1. Ingestion service + job UI  
2. Catalog API  
3. Data quality dashboard (parse failures, empty docs)  
4. Retention & deletion workflow  

## Acceptance criteria

- [ ] Re-upload new version supersedes old in default retrieval but keeps history  
- [ ] Failed parses visible with reason  
- [ ] Chunk metadata always includes `doc_id`, `sensitivity`, `department_scope`  
- [ ] Rollback removes bad version from serving indices  

## Dependencies

P05 MVP may start with thin ingest; P06 hardens before Wave 2.
