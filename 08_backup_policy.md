# Backup Policy — Nova Digital Bank
**Version** 1.0 | **Owner** Head of IT | **Review** Annual | **Ref** ISO 27001 A.8.13, A.5.30; PCI DSS Req 9.4, 12.10

## 1. Objectives
Protect against data loss, ransomware and disaster. Meet RPO/RTO below.

| System | RPO | RTO | Backup Type |
|---|---|---|---|
| Core Banking (A-01) | 5 min | 2 hours | Continuous replication + daily full |
| Customer DB (A-04) | 15 min | 2 hours | Log shipping + daily full |
| Payment Switch (A-06) | 5 min | 1 hour | Replication + daily full |
| Mobile/Internet Banking (A-02/03) | 1 hour | 4 hours | Daily incremental, weekly full |
| Other systems | 24 hours | 24 hours | Daily |

## 2. Requirements
- **3-2-1-1 rule:** 3 copies, 2 media, 1 offsite (DR site), 1 immutable/offline.
- Backups encrypted with AES-256; keys held in HSM and separate from backup storage.
- Retention: daily 35 days, monthly 12 months, yearly 7 years.
- Access to backup systems limited to the backup admin role with MFA.
- Backup job failures alerted to SOC and fixed within 24 hours.

## 3. Testing
Monthly restore test (sample); quarterly full-system restore; annual DR failover drill. Results saved as audit evidence.
