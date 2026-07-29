# P04 — Network Elements & Topology Identification

## Purpose

Create a complete, maintained catalog of network elements, versions, vendors, interfaces, and management domains — starting with Core — so retrieval, security scope, and later agents are grounded in **what is actually deployed**.

## Objectives

1. Inventory NEs/NFs (physical, VNFs, CNFs).  
2. Map interfaces (N1–Nxxx, S6a, S11, Gn/Gp, …) relevant to Core.  
3. Align with CMDB or establish ANSP inventory if CMDB gaps exist.  
4. Produce topology views suitable for Knowledge Graph seeding.

## Work breakdown

| Step | Activity |
|------|----------|
| 1 | Extract from CMDB / EMS / MANO |
| 2 | Validate with Core engineering (walkthrough) |
| 3 | Capture vendor + SW release + role (prod/lab) |
| 4 | Interface & signaling adjacency matrix |
| 5 | Management path classification (DCN) — no secrets in RAG |
| 6 | Define sync job CMDB → ANSP catalog |

## Deliverables

1. `ne_catalog` (IDs, type, vendor, version, site/pool, domain)  
2. `interface_map`  
3. Gap list vs CMDB  
4. Graph seed (NE)–[INTERFACE]–(NE)  

## Acceptance criteria

- [ ] 100% of production Core NFs in catalog with owner  
- [ ] Lab vs prod clearly separated  
- [ ] Interface map reviewed by Core architect  

## Dependencies

Feeds P05 filters, P07 threat mapping, P11–P14 tooling.
