# TPRM Phase 1 — Policy, Inventory and Tiering

**Scenario:** Simulated 80-user FinTech. All suppliers, names and findings are fictional.
**Purpose:** The policy, supplier inventory and tiering model for the simulated FinSecure Analytics supplier estate.
**Framework anchors:** ISO/IEC 27001:2022 Annex A 5.19–5.23; NIST CSF 2.0 GV.SC; UK GDPR Article 28 where a supplier is a processor.

> Decisions settled by Adedapo, 13 December 2026: (1) risk appetite kept strict — no Critical supplier approved with unresolved customer-data or privileged-access findings; (2) reassessment Critical annually, High every 18 months for proportionality; (3) recruitment supplier swapped for a staff training platform, drawing on regulated-environment training-record and audit-evidence experience.

## 1. Policy outline

### Purpose
To make sure suppliers who access company data, systems or critical services are assessed in proportion to the risk they introduce, approved by an accountable owner, monitored while in use, and exited cleanly.

### Scope
Applies to any third party that stores, processes or can access company or customer data, connects to company systems, or provides a service the business depends on. Low-risk purchases with no data or system access still appear in the inventory, but receive a light-touch review.

### Roles
- **Business owner:** Owns the supplier relationship and the residual risk. Cannot delegate acceptance of risk above appetite.
- **GRC analyst:** Runs tiering and assessment, reviews evidence, records findings, tracks remediation and reports metrics.
- **IT / Security:** Confirms technical access, integrations and control requirements.
- **Data Protection:** Confirms controller/processor roles, Article 28 terms, data location, sub-processors and retention.
- **Procurement / Finance:** Confirms contract status, renewal dates and exit terms.

### Lifecycle
1. **Intake:** Business owner records the service, data, access and business need before contract signature or system access.
2. **Tiering:** GRC scores the supplier using the model below and records the justification.
3. **Assessment:** Depth follows tier — full questionnaire and evidence review for Critical/High, short questionnaire for Medium, basic checks for Low.
4. **Approval:** Approve, approve with conditions, or escalate. Conditions become tracked remediation actions with owners and dates.
5. **Monitoring:** Evidence expiry, incidents, material changes and overdue actions are tracked; reassessment is triggered early by a breach, new data type, new integration or change of sub-processor.
6. **Exit:** Access is revoked, data is returned or deleted with confirmation, and the inventory is closed.

### Risk appetite and escalation
- No Critical supplier is approved with an unresolved finding that exposes customer data or privileged access without MFA.
- Residual risk above appetite is escalated to the business owner and senior management, with the impact, options and deadline stated plainly.
- Exceptions are time-boxed (maximum 6 months), recorded with an owner and expiry date, and reported until closed.

### Reassessment frequency
| Tier | Reassessment | Also reassess when |
|---|---|---|
| Critical | Annually | Incident, material change, evidence expiry |
| High | Every 18 months | Incident, new data or integration |
| Medium | Every 2 years | New personal data or system access |
| Low | Light-touch check at renewal | Scope changes |

## 2. Tiering model

Score each criterion 1 (low) to 3 (high). Record a one-line justification per supplier — the reasoning matters more than the arithmetic.

| Criterion | 1 | 2 | 3 |
|---|---|---|---|
| Data sensitivity / volume | No personal data | Limited personal data | Sensitive or large-volume personal/financial data |
| System access | None | Standard user access / integration | Privileged/admin access |
| Operational dependency | Easily replaced | Some disruption if unavailable | Business stops or degrades severely |
| Regulatory impact | Minimal | GDPR or contractual exposure | PCI DSS / financial regulation / major breach impact |
| Internet exposure / integration | None | Internet-facing service | Deep integration or production data flows |

**Thresholds:** Critical 13–15 · High 10–12 · Medium 7–9 · Low 5–6

## 3. Supplier inventory (simulated)

| ID | Fictional supplier | Service | Data | Access | Scores (data/access/dependency/regulatory/exposure) | Total | Tier | Justification |
|---|---|---|---|---|---|---:|---|---|
| SUP-01 | NorthCloud Hosting | Production cloud hosting | Customer + company data | Production infrastructure | 3/3/3/2/3 | 14 | Critical | Hosts production; outage or breach affects the whole service |
| SUP-02 | PayLedger Services | Payroll | Staff personal + bank details | Processor portal | 3/2/3/3/2 | 13 | Critical | Sensitive HR/financial data; payroll cannot be missed |
| SUP-03 | ClientBase CRM | Customer records | Customer personal data | SaaS integration | 3/2/2/2/3 | 12 | High | Large personal-data set, internet-facing |
| SUP-04 | SwiftDesk IT | Managed IT support | Company data | Privileged admin | 2/3/3/2/3 | 13 | Critical | Admin access across systems is the key risk |
| SUP-05 | ClearPay Processing | Card payments | Payment data | Payment integration | 3/2/3/3/3 | 14 | Critical | PCI DSS scope and revenue dependency |
| SUP-06 | MailShield Security | Email filtering | Email content/metadata | Mail-flow integration | 3/2/2/2/3 | 12 | High | Sees communications; failure affects email flow |
| SUP-07 | LearnGate Training | Mandatory staff training platform | Staff personal data + training/completion records | SaaS, HR data feed | 2/2/2/2/2 | 10 | High | Training records are audit evidence in a regulated business; inaccurate completion data creates compliance risk |
| SUP-08 | OfficeMart Supplies | Stationery | None | None | 1/1/1/1/1 | 5 | Low | No data or system access; light-touch only |

**Estate summary:** 8 suppliers — 4 Critical, 3 High, 0 Medium, 1 Low. That spread is useful for the portfolio: it lets later phases show a strong supplier, a conditional approval, an escalation, and a proportionate light-touch review.

## 4. Next steps (Phase 2)

1. Build the assessment questionnaire (full and short versions) mapped to Annex A 5.19–5.23.
2. Worked assessments for four suppliers showing different outcomes: NorthCloud Hosting (strong), SwiftDesk IT (conditional — privileged access), ClientBase CRM (escalation), OfficeMart Supplies (light-touch).
3. Evidence register with expiry tracking and remediation actions.

*Simulated project. All suppliers, names and findings are fictional.*
