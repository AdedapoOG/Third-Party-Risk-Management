# Third-Party Risk Management — Simulated FinTech Portfolio

**By Adedapo Ogunwoolu** — cybersecurity professional with accounting and FinTech education and project evidence across GRC, identity and access, and security operations.

> **Simulated portfolio project.** FinSecure Analytics Ltd is a fictional UK FinTech (~80 staff) providing financial data analytics to SME clients. All suppliers, names, findings and evidence in this repository are fictional and created for portfolio purposes. Nothing here is real operating evidence or a claim of compliance or certification.

## What this project demonstrates

An end-to-end third-party risk management (TPRM) cycle proportionate to supplier risk: policy and risk appetite, supplier inventory and tiering, a tier-proportionate security questionnaire, four worked supplier assessments reaching four different outcomes, and an evidence register that tracks conditions, pre-conditions and expiries to closure.

Key decisions, made deliberately and documented in Phase 1:

- **Strict risk appetite** — no Critical supplier is approved with unresolved customer-data or privileged-access-without-MFA findings.
- **Proportionate reassessment** — Critical suppliers annually, High every 18 months.
- **Conditions vs escalation** — conditions when the supplier can fix it before risk starts; escalation when accepting the risk is a business decision.

## Structure

| Document | Contents |
|---|---|
| [01 — Policy, inventory and tiering](01-policy-inventory-and-tiering.md) | TPRM policy, roles, risk appetite, five-criterion tiering model (Critical 13–15, High 10–12, Medium 7–9, Low 5–6), eight-supplier inventory |
| [02 — Supplier questionnaire](02-supplier-questionnaire.md) | Tier-proportionate questionnaire with Met / Partially met / Not met / N/A scoring and evidence expectations |
| [03 — NorthCloud Hosting assessment](03-assessment-northcloud-hosting.md) | SUP-01, Critical 14/15 — **approve with two dated conditions** (pen-test finding closure, SOC 2 renewal before bridge letter expires) |
| [04 — SwiftDesk Managed IT assessment](04-assessment-swiftdesk-managed-it.md) | SUP-04, Critical 13/15 — **conditional approval**, five pre-conditions before any privileged access (named accounts, MFA everywhere, session logging to SIEM, time-limited elevation, same-day leaver SLA) |
| [05 — ClientBase CRM assessment](05-assessment-clientbase-crm.md) | SUP-03, High 12/15 — **escalate, do not approve as-is**: sound technical controls, but contractual/regulatory gaps (UK GDPR transfer mechanism, sub-processor notice, breach-notification wording, retention, AI secondary use, exit deletion) |
| [06 — OfficeMart Stationery assessment](06-assessment-officemart-stationery.md) | SUP-08, Low 5/15 — **light-touch approve** using Section A of the questionnaire only |
| [07 — Evidence register](07-evidence-register.md) | 19 tracked entries across conditions, pre-conditions and the open escalation, with owners and expiry discipline; OfficeMart's row deliberately empty |

## Frameworks

- **ISO/IEC 27001:2022 Annex A 5.19–5.23** — information security in supplier relationships, supplier agreements, ICT supply chain, monitoring/review, cloud services
- **NIST CSF 2.0 GV.SC** — cybersecurity supply chain risk management
- **UK GDPR Article 28** — processor terms, sub-processors, international transfers, breach notification, retention and deletion
- **Evidence reading** — SOC 2 Type I vs Type II (scope, period, bridge letters, exceptions, subservice organisations), ISO 27001 certificate scope, Cyber Essentials, penetration-test summaries

## Related project

This TPRM set sits alongside the [ISO/IEC 27001 ISMS implementation project](https://github.com/AdedapoOG/ISO27001-ISMS-Implementation) for the same simulated organisation.

## Author

**Adedapo Ogunwoolu** — GitHub: https://github.com/AdedapoOG · Website: https://adedapoogunwoolu.com/
