# P12 — SOC Expansion: Security Operations Assistance

## Purpose

Provide SOC / Security teams with grounded assistance on telecom threats, detection ideas, IR playbooks, and hardening — with stricter ACL than Core/NOC.

## Preconditions

P07 corpus + P09 policies; SOC workshop from P02.

## Use cases

1. Explain SS7/Diameter/GTP attack patterns and **defensive** controls.  
2. Map alerts to MoTIF / ATT&CK-like techniques where applicable.  
3. Retrieve IR playbooks and regulatory obligations.  
4. Assist writing incident timelines (human approves).

## Explicit non-goals

- Generating exploit PoCs or bypass instructions for unauthorized users  
- Autonomous blocking actions without SOC tooling & approval  

## Deliverables

1. SOC tenant/profile in ANSP  
2. Tiered response policy (Core vs SOC depth)  
3. SOC eval set + red-team prompts for jailbreaks  
4. SIEM deep-link patterns  

## Acceptance criteria

- [ ] Jailbreak/red-team test battery pass rate met  
- [ ] SOC lead accepts defensive quality  
- [ ] Restricted docs never retrieved by non-SOC roles  
