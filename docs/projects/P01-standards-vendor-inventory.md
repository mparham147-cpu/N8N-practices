# P01 — Public Standards & Vendor Document Inventory + Department Mapping

## Purpose

Build the **first authoritative map** of which standards and vendor documents are used across the operator, which departments own them, and what must be uploaded for the Core pilot. This exists because today usage is incomplete/unknown.

## Objectives

1. Enumerate SDOs and document families in active use (3GPP, ETSI, IEEE, ITU-T, GSMA, TM Forum, IETF, …).
2. Enumerate vendor documentation sets tied to deployed products (Huawei, Ericsson, Nokia, Cisco, …).
3. Map each document family → departments → Core priority.
4. Produce a **Core upload backlog** for stewards (manual upload).
5. Record legal/NDA constraints per vendor pack.

## Scope

**In:** surveys, interviews with dept leads, existing library checks, license review, prioritization.  
**Out:** building the RAG engine (P05); internal private logs (P02/P13).

## Work breakdown

| Step | Activity | Output |
|------|----------|--------|
| 1 | Stakeholder list per department | RACI contacts |
| 2 | Questionnaire: standards used, releases, local mirrors | Survey results |
| 3 | Vendor matrix: product → doc portal → version → NDA | Vendor register |
| 4 | Gap analysis vs Core deployed NFs | Missing critical docs |
| 5 | Prioritize Core MVP corpus (Must/Should/Could) | Upload backlog |
| 6 | Define steward roles & naming conventions | Steward handbook |
| 7 | Kickoff upload campaign for Must-have set | First packages ready for P05/P06 |

## Questionnaire (minimum fields)

- Department / subunit  
- Technologies (5GC, EPC, IMS, Diameter, GTP, …)  
- Standards IDs used weekly (e.g., TS 23.501)  
- Vendor products + software releases  
- Where docs currently live (share drive, email, portal)  
- Language  
- Confidentiality / NDA  
- Subject-matter experts  

## Deliverables

1. `standards_inventory.xlsx` (or CMDB-equivalent)  
2. `vendor_docs_inventory.xlsx`  
3. `department_standards_matrix.md`  
4. `core_mvp_corpus_backlog.md`  
5. Legal checklist sign-off  

## Dependencies

None (program start). Feeds P02–P07.

## Risks

| Risk | Mitigation |
|------|------------|
| Depts under-report usage | Cross-check with NE software loads (P04) |
| Vendor portal access blocked | Central license seats for stewards |
| Wrong release indexed | Enforce version metadata in upload portal |

## Acceptance criteria

- [ ] ≥90% of Core NFs have an identified primary vendor doc set  
- [ ] Core Must-have corpus list approved by Core Domain Owner  
- [ ] Every Must-have item has steward + target upload date  
- [ ] Department map covers Core, NOC, SOC, RAN, Transport, Planning at minimum  

## Suggested team

Knowledge Manager, Core architect, Vendor managers, Legal/compliance liaison.
