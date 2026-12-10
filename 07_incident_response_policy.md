# Incident Response Policy — Nova Digital Bank
**Version** 1.0 | **Owner** CISO | **Review** Annual | **Ref** ISO 27001 A.5.24-5.28; NIST CSF RS; PCI DSS Req 12.10

## 1. Roles
Incident Commander (CISO), SOC Analysts, IT Ops, Legal/DPO, Communications, Executive Sponsor (CEO/COO).

## 2. Severity
| Level | Definition | Response | Escalation |
|---|---|---|---|
| P1 Critical | Confirmed breach of Restricted data, core outage, active ransomware | 15 min | CEO + Board within 1h |
| P2 High | Suspected breach, major service degradation | 1 hour | CISO + COO |
| P3 Medium | Contained malware, policy violation | 4 hours | SOC Lead |
| P4 Low | Minor event, no impact | 1 business day | SOC |

## 3. Lifecycle
1. **Prepare:** playbooks (ransomware, phishing, DDoS, data leak), tooling, contact tree, annual tabletop exercise.
2. **Detect & Report:** SIEM alerts or staff report to soc@novabank.example; report within 1 hour of discovery.
3. **Triage & Contain:** classify, isolate affected systems, preserve evidence (chain of custody).
4. **Eradicate & Recover:** remove cause, restore from clean backups, validate before return to service.
5. **Notify:** regulator/central bank and affected customers per legal deadlines (target: regulator within 72 hours).
6. **Lessons learned:** post-incident review within 5 business days; actions go to the Remediation Tracker.

## 4. Records
All incidents logged with timeline, impact, root cause and actions; retained 7 years.
