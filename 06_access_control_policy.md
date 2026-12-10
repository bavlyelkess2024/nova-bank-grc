# Access Control Policy — Nova Digital Bank
**Version** 1.0 | **Owner** CISO | **Approved by** Board Risk Committee | **Review** Annual | **Ref** ISO 27001 A.5.15-5.18, A.8.2-8.5; PCI DSS Req 7-8

## 1. Purpose & Scope
Ensure only authorized people and systems access information assets. Applies to all employees, contractors and third parties.

## 2. Principles
- Least privilege and need-to-know; segregation of duties (e.g. maker/checker on payments).
- Deny by default. Every account is unique and attributable; no shared accounts.

## 3. Requirements
1. **Joiner/Mover/Leaver:** access requested by manager, approved by asset owner, revoked within 24h of exit (immediately for high-risk exits).
2. **Authentication:** MFA for all remote, privileged and customer-facing access. Passwords min 14 characters, no reuse of last 12.
3. **Privileged access:** via PAM with session recording; admin accounts separate from daily accounts; approval and time-bound elevation.
4. **Access reviews:** quarterly for privileged and Restricted systems, semi-annually for others; results retained as audit evidence.
5. **Customer access:** step-up authentication for high-risk transactions; account lockout after 5 failed attempts.
6. **Logging:** all authentication and privileged actions logged and sent to SIEM.

## 4. Exceptions & Enforcement
Exceptions need CISO approval, max 90 days, tracked in the Remediation Tracker. Violations may lead to disciplinary action.
