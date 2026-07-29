# P09 — Identity, RBAC/ABAC & Data Classification

## Purpose

Make ANSP safe for multi-department and private corpora: every chunk and every query runs under enforceable policy.

## Objectives

1. Integrate enterprise IAM (SSO, MFA, groups).  
2. Implement RBAC + ABAC (department, sensitivity, need-to-know).  
3. Finalize classification labels and handling rules.  
4. Break-glass and privileged access monitoring.

## Policy model (example)

```text
Allow retrieve(chunk) if
  user.departments ∩ chunk.department_scope ≠ ∅
  AND user.clearance ≥ chunk.sensitivity
  AND license_ok(chunk, user)
```

Roles: `User`, `Steward`, `Approver`, `Admin`, `SecurityAuditor`, `EvalOperator`.

## Deliverables

1. Role catalog + AD/LDAP group mapping  
2. Classification standard (aligned with operator InfoSec)  
3. Policy engine tests  
4. Access review procedure (quarterly)  

## Acceptance criteria

- [ ] Negative tests: Core user cannot retrieve SOC Restricted chunks  
- [ ] Steward cannot publish to prod without Approver  
- [ ] All policy decisions audited  

## Dependencies

Required before P11–P13 private expansion.
