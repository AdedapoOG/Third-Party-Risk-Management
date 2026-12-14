# TPRM Worked Assessment 1 — NorthCloud Hosting (Draft for Adedapo's review)

**Supplier:** SUP-01 NorthCloud Hosting — production cloud hosting
**Tier:** Critical (14/15: data 3, access 3, dependency 3, regulatory 2, exposure 3)
**Scenario:** Simulated 80-user FinTech. All suppliers, evidence and findings are fictional.
**Questionnaire:** Phase 2 core + all extended sections (Critical depth)
**Recommendation:** **Approve** — with two tracked conditions (below). No finding engages the Phase 1 appetite rule.

## Why this supplier is Critical

NorthCloud hosts the production service and the customer and company data on it. An outage stops the business; a breach is a customer-data breach. That combination — not the supplier's size — is what makes the assessment depth Critical, and why evidence scope matters more than evidence volume.

## Findings by section

### A. Core — Met
- Service and data scope defined in the statement of work; production data flows documented (A1).
- Hosting in UK regions, backups in a second UK region; support access from the UK and EEA only, named in the contract (A2).
- Three sub-processors listed with functions, with 30 days' change notification (A3).
- Named security contact and 24/7 incident route in the contract (A4).
- Breach notification committed at **24 hours** from confirmation — inside our 72-hour ICO clock with room to act (A5).
- Exit: data export in open formats, deletion within 30 days of exit, written deletion confirmation (A6).

### B. Governance and assurance — Met, one Partially met
- ISO/IEC 27001 certified by an accredited body; **scope statement explicitly covers the hosting service and both UK regions we would use** — the check that matters, passed (B1).
- SOC 2 Type II, 12-month period, no exceptions in Security criteria; report period ended two months ago and a **bridge letter covers the gap** to the next report (B2).
- Cyber Essentials Plus current, hosting boundary in scope (B3).
- Independent penetration test within the last 12 months, production platform in scope; no high findings open, **one medium finding in remediation** with a supplier-stated completion date (B4 — *Partially met* until closure evidence arrives).
- Security policies owned and reviewed within the last year (B5).

### C. Access control and identity — Met
- MFA enforced for all staff access to customer-data systems and for all administrative access, no standing exceptions (C1). This is the Phase 1 appetite line for a Critical supplier, and it is met with configuration evidence, not just policy.
- Privileged access is just-in-time, time-limited, session-logged and reviewed quarterly (C2).
- Leaver access removed within 4 working hours; mover changes reviewed by the receiving team (C3).
- SSO/SAML supported, so our users stay under our identity policies (C4).
- Service accounts inventoried; API keys rotated on a defined cadence and monitored for anomalous use (C5).

### D. Data protection — Met
- Processor for this service; Article 28 terms signed (D1).
- TLS 1.2+ in transit, encryption at rest, keys held in a managed KMS with rotation; customer-managed keys available (D2).
- Retention schedule defined for data, logs and backups, with automated deletion (D3).
- Data-subject rights support committed within 5 working days (D4).
- No secondary use of customer data, including model training, stated contractually (D5).

### E. Operations — Met
- Vulnerability patching SLAs by severity, with recent compliance figures supplied rather than asserted (E1).
- Centralised logging and alerting across the platform; log retention 12 months (E2).
- Backups encrypted, isolated from production credentials, **restore-tested within the last quarter** with result recorded (E3).
- RTO/RPO stated and DR exercised within the last year (E4).
- Own critical suppliers assessed on a tiered cycle — fourth-party oversight exists (E5).

### F. People — Met
- Pre-employment screening for staff with data access (F1); mandatory annual security training with completion tracking and overdue escalation (F2); confidentiality obligations survive leaving (F3).

## Residual risk and recommendation

**Residual risk: Medium.** Inherent risk is high because of what NorthCloud holds, not because of weaknesses found. Controls are evidenced, scope-checked and current; the two open items are time-bound evidence gaps, not control absences.

**Approve**, with conditions tracked as remediation actions:
1. **Pen-test medium finding** — obtain closure evidence by the supplier's stated date; owner: GRC analyst; escalate to business owner if the date slips.
2. **SOC 2 renewal** — diarise the next Type II report on issue; bridge letter expires before it, so evidence expiry goes in the register now, not when it lapses.

**Reassessment:** annually (Critical), or earlier on incident, region/sub-processor change, or evidence expiry.
**Evidence register entries:** ISO 27001 certificate expiry, Cyber Essentials Plus expiry, SOC 2 report + bridge letter expiry, pen-test date.

## The judgement this assessment demonstrates

A strong supplier still gets challenged on scope (does the certificate cover *our* service and regions?), currency (bridge letter, restore-test date) and closure (the one open finding). Approval with dated conditions — rather than a clean pass — is what makes the record defensible at audit.

*Simulated project. All suppliers, names, evidence and findings are fictional. Draft prepared for Adedapo's review — wording and judgements to be made his own before it joins the portfolio.*
