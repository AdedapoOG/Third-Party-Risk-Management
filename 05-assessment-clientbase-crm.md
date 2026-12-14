# TPRM Worked Assessment 3 — ClientBase CRM (Draft for Adedapo's review)

**Supplier:** SUP-03 ClientBase CRM — customer records SaaS
**Tier:** High (12/15: data 3, access 2, dependency 2, regulatory 2, exposure 3)
**Scenario:** Simulated 80-user FinTech. All suppliers, evidence and findings are fictional.
**Questionnaire:** Phase 2 core + relevant extended sections (High depth), Sections A and D in full — customer personal data is the risk
**Recommendation:** **Escalate — do not approve as-is.** No contract signature and no customer-data migration until the business owner and senior management have decided between the options below. Residual risk sits above appetite, and GRC cannot accept it on the business's behalf.

## Why this supplier is High — and why it still escalates

ClientBase would hold our customer records: names, contact details, account history and support interactions for the whole client base, in an internet-facing SaaS integrated with our other systems. It is High rather than Critical because it holds data rather than privileged access, and the business could operate for a time without it. But tier sets assessment depth, not the outcome. The technical security is broadly adequate; what fails is the data-governance contract around the data — retention, secondary use, sub-processors, breach notification and international transfer. Those are not findings we can condition away after signature, because once the customer database is migrated, our leverage to change the terms is gone. That is why this assessment escalates instead of approving with conditions.

## Findings by section

### A. Core — Not met (one of the two deciding sections)
- Service scope is defined, but the data scope is not bounded: the draft order form describes "customer data" without categories, volumes or purposes, so there is no agreed limit on what we may upload or what ClientBase may do with it (A1 — *Partially met*).
- **Data is hosted outside the UK/EEA** (primary hosting in the United States, backups in a second US region), with support access from additional countries named only in a help-centre article, not the contract. The DPA still references EU standard contractual clauses without the UK addendum/IDTA, and no transfer risk assessment has been provided (A2 — *Not met*).
- **Sub-processors can change without notice.** The list lives on a public web page that ClientBase may update at any time; there is no advance-notification commitment and no right to object. The current list already includes analytics and AI-feature providers we had not been told about (A3 — *Not met*).
- A named security contact exists, but the incident route is a support ticket queue with business-hours response; no out-of-hours escalation is committed (A4 — *Partially met*).
- **Breach notification is slow and undefined.** The DPA says "without undue delay" with no hours attached; the questionnaire answer says notification is "typically within 72 hours of confirmation", and "confirmation" is not defined. Our own 72-hour ICO clock runs from when *we* become aware — a supplier that tells us at hour 72 has consumed the whole clock before we start (A5 — *Not met*).
- **Exit and deletion are unclear.** Data export is offered in CSV, but deletion after exit happens "in due course" with no timescale, no written deletion confirmation, and no commitment covering backups or sub-processors (A6 — *Not met*).

### B. Governance and assurance — Partially met
- ISO/IEC 27001 certified by an accredited body, but the scope statement covers product development and corporate IT; whether the hosted CRM service and its US data centres are inside the boundary is ambiguous, and ClientBase has not clarified it (B1 — *Partially met* — the NorthCloud scope check, failed by vagueness rather than absence).
- SOC 2 Type II report current, Security criteria, with exceptions noted around access reviews; shared under NDA (B2 — Met, exceptions recorded).
- No Cyber Essentials — recorded as a gap, proportionate for a non-UK SaaS provider with ISO 27001/SOC 2, not a blocker on its own (B3 — *Not met*, accepted as recorded gap).
- Penetration test attestation letter supplied (date only); scope, severity of open findings and remediation status refused as "confidential" (B4 — *Partially met*).
- Security policies owned and reviewed within the last year (B5 — Met).

### C. Access control and identity — Partially met
- MFA enforced for ClientBase staff access to production systems (C1 — Met). No privileged access into our environment is involved, so the Phase 1 appetite line is not engaged here.
- Supplier support access to our tenant is possible for troubleshooting; it is logged, but our approval is not required per session and we cannot review the logs ourselves (C2 — *Partially met*).
- Leaver access removal within one working day (C3 — Met).
- SSO/SAML and SCIM provisioning are available only on the enterprise tier, which is not the tier quoted; on the quoted tier our users would hold separate ClientBase passwords outside our identity policies (C4 — *Partially met*, and a cost decision disguised as a security one).
- API keys can be scoped and rotated; rotation is manual and unmonitored (C5 — *Partially met*).

### D. Data protection — Not met (the other deciding section)
- **Article 28 terms are incomplete** (see the gap list below). ClientBase will sign its standard DPA only; amendments are refused below enterprise tier (D1 — *Not met*).
- TLS 1.2+ in transit, encryption at rest, managed keys with rotation (D2 — Met). The cryptography is not the problem; the contract is.
- **Retention is effectively indefinite.** Customer records are kept for the life of the contract plus an undefined period for "service improvement and legal purposes"; deleted records persist in backups and analytics stores with no stated purge cycle, and retention is not configurable by us (D3 — *Not met*). Indefinite retention is unpriced breach exposure: every record we no longer need is a record we can still lose.
- Data-subject rights support is committed within 30 days (D4 — *Partially met* at best). Our deadline to answer a DSAR or erasure request is one month from receipt; a supplier that takes 30 days to respond leaves us no time to review, redact and reply. Erasure also cannot be propagated to sub-processors or backups on request.
- **Secondary use is not excluded.** The terms permit use of customer data in "aggregated and anonymised" form for analytics and product improvement, and the AI-assist features are trained on customer content unless we opt out — an opt-out that, again, sits on the enterprise tier. The questionnaire answer to D5 was "we do not sell your data", which does not answer the question asked (D5 — *Not met*). A processor that decides its own purposes for our customers' data is acting as a controller for that use, with the accountability landing on us for having sent the data there.

### E. Operations — Partially met
- Patching SLAs by severity stated; no recent compliance figures supplied (E1 — *Partially met*).
- Security logging exists; retention is 30 days and logs are not available to us, which limits our ability to investigate an incident involving our data (E2 — *Partially met*).
- Backups taken and encrypted; last restore test date not provided (E3 — *Partially met*).
- RTO/RPO stated in the SLA; DR exercise evidence not shared (E4 — *Partially met*).
- Own critical suppliers reviewed, but as A3 shows, changes are not notified to customers — fourth-party oversight exists for ClientBase's benefit, not ours (E5 — *Partially met*).

### F. People — Met
- Pre-employment screening for staff with production access (F1); mandatory annual security training with completion tracking (F2); confidentiality obligations survive leaving (F3). As with SwiftDesk, people controls are not the problem.

## UK GDPR Article 28 gaps (for Data Protection to confirm)

1. **Subject matter, duration, nature, purpose and data categories** not specified in the DPA (Article 28(3) opening requirements) — A1/D1.
2. **Documented-instructions-only processing** contradicted by the secondary-use and AI-training terms (28(3)(a)) — D5.
3. **Confidentiality commitments** present for staff, unclear for sub-processors (28(3)(b)).
4. **Security measures annex** generic ("industry-standard measures") rather than the specific measures evidenced in Sections C–E (28(3)(c), Article 32).
5. **Sub-processor authorisation**: no prior specific or general written authorisation mechanism, no advance notice of changes, no objection right, and flow-down of equivalent obligations not demonstrated (28(2), 28(3)(d), 28(4)) — A3.
6. **Assistance with data-subject rights** committed at 30 days, too slow for our one-month deadline, with no erasure propagation (28(3)(e)) — D4.
7. **Assistance with breach notification, security and DPIAs** undermined by the undefined notification commitment (28(3)(f), Articles 32–36) — A5.
8. **Return or deletion at end of services** with no timescale or confirmation (28(3)(g)) — A6/D3.
9. **Audit and information rights** limited to receiving reports once a year; no right to obtain the information needed to demonstrate compliance on the points above (28(3)(h)) — B4/E2.
10. **International transfer mechanism** unclear for US hosting and non-UK/EEA support access: EU clauses without the UK addendum/IDTA, no transfer risk assessment (Chapter V) — A2.

Individually, several of these are common SaaS positions. Together, on the system that would hold the entire customer database, they mean we could not demonstrate accountability for our customers' data — which is the obligation Article 28 exists to support.

## Residual risk and recommendation

**Residual risk as assessed: High, and above appetite.** Not because ClientBase is likely to be breached tomorrow — its technical controls are broadly sound — but because the foreseeable harms are contractual and regulatory, and they are already present on day one: customer data retained indefinitely, usable for the supplier's own analytics and model training, movable to new sub-processors and countries without telling us, with breach notification that could arrive after our ICO deadline has effectively passed. None of that requires an attacker.

**Escalate to the business owner and senior management. Do not approve as-is.** Per Phase 1, the business owner owns the residual risk and cannot delegate acceptance of risk above appetite — so the decision, and the accountability for it, sits with them, with the impact and options stated plainly. No contract signature and no customer-data migration before that decision; a deadline should be set by the business owner, because "escalated" must not become a synonym for "parked".

**Options for the decision:**

1. **Contract remediation before signature (recommended).** Negotiate — which in practice means pricing the enterprise tier or a DPA addendum — to close, as a minimum: defined data categories and purposes; secondary use and AI training contractually excluded for our data; retention schedule with configurable deletion and purge from backups/sub-processors; breach notification within 24 hours of awareness (48 at the outside, defined); 30 days' advance sub-processor notice with an objection right; UK IDTA/addendum plus a transfer risk assessment, or UK/EEA hosting; deletion on exit within 30 days with written confirmation; DSAR/erasure assistance within 5 working days. Owner: Procurement/Finance with Data Protection and GRC analyst. If ClientBase will not move, that is itself the answer.
2. **Restrict the data shared.** Proceed only with a reduced dataset — for example pseudonymised records, no sensitive or financial fields, a limited pilot cohort — so the residual risk matches what the contract actually protects. Owner: business owner with IT/Security. This trades functionality for risk and should be recorded as a deliberate scope decision, not drift.
3. **Choose an alternative supplier** whose standard terms already meet the points above, and record ClientBase as assessed and not approved, so the work is not repeated next year. Owner: business owner with Procurement/Finance.

**If the business insists on proceeding as-is:** the only route Phase 1 allows is a **time-boxed exception, maximum 6 months**, recorded with a named owner (the business owner, not GRC) and an expiry date, reported until closed. Minimum compensating controls for any exception: no sensitive/financial data fields migrated; AI features disabled or opted out in writing; data minimisation and a local export retained so exit remains possible; monthly review of the sub-processor page and hosting locations (since ClientBase will not notify us, we watch it ourselves); a dated plan to reach option 1 or 3 before expiry. An exception that quietly renews is not an exception — it is approval by inertia, and it will be reported as such.

**Reassessment:** every 18 months (High) if approved in any form — but earlier, and in practice immediately, on any of these triggers: sub-processor or hosting-location change (detected by our own monitoring if unnotified), new data category or integration, AI-feature or terms-of-service change, security incident, evidence expiry (ISO 27001 scope clarification, SOC 2 renewal), or exception expiry. If not approved, record the decision and revisit only if ClientBase's terms materially change.
**Evidence register entries:** ISO 27001 certificate and scope clarification, SOC 2 report and exceptions, pen-test attestation date, DPA version assessed, sub-processor list as at assessment date, escalation decision record with owner and date.

## The judgement this assessment demonstrates

Escalation is not rejection, and it is not GRC saying no — it is GRC refusing to let a business decision be made by default. SwiftDesk showed conditions working where the supplier could fix the finding before the risk existed; ClientBase shows the opposite case, where the findings are the supplier's standard terms and the only leverage exists before signature and migration. Approving with conditions here would have produced a tidy record and an unchangeable contract. Escalating with priced options, a recommended route, and a time-boxed exception if the business still wants to proceed keeps the risk decision with the people who own it — which is what the Phase 1 policy was written to ensure.

*Simulated project. All suppliers, names, evidence and findings are fictional. Draft prepared for Adedapo's review — wording and judgements to be made his own before it joins the portfolio.*
