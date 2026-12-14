# TPRM Evidence Register — Draft

**Scenario:** Simulated 80-user FinTech. All suppliers, evidence and findings are fictional.
**Purpose:** The single tracker a TPRM analyst works from day to day — what evidence was relied on, what it actually covers, when it expires, which conditions are still open, and who owns chasing them.
**Status:** Draft prepared for Adedapo's review. Nothing published. Dates marked *[diarise]* are placeholders to be set from the document itself, not invented.

## How to read this register

- **Scope checked** means the evidence was verified against the service actually being bought — not just collected.
- **Expiry / review** is the date the evidence stops being usable, or the trigger that forces a re-check sooner.
- **Open conditions** are tracked here until closure evidence arrives. An approval with conditions is only defensible while the conditions are visibly tracked.
- Reassessment rhythm (Phase 1 decision): **Critical annually, High every 18 months**, earlier on incident, material change or evidence expiry.

## Register

| ID | Supplier (tier) | Evidence / condition | Scope check | Status | Expiry / review | Owner | Next action |
|---|---|---|---|---|---|---|---|
| EV-01 | NorthCloud (Critical) | ISO/IEC 27001 certificate | Scope statement explicitly covers hosting service + both UK regions | Current | Certificate expiry *[diarise]* | GRC analyst | Request renewal certificate 60 days before expiry |
| EV-02 | NorthCloud (Critical) | SOC 2 Type II report (12-month period, no Security exceptions) + bridge letter | Report period ended ~2 months ago; bridge letter covers gap to next report | Current, time-bound | Bridge letter expiry *[diarise — expires before next report]* | GRC analyst | Diarise next Type II on issue; chase before bridge letter lapses |
| EV-03 | NorthCloud (Critical) | Cyber Essentials Plus | Hosting boundary in scope | Current | Certificate expiry *[diarise]* | GRC analyst | Renewal check 60 days before expiry |
| EV-04 | NorthCloud (Critical) | Penetration test (within 12 months, production platform in scope) — **one medium finding in remediation** | Production platform in scope; no high findings open | **Open condition 1** | Supplier's stated completion date *[diarise]* | GRC analyst | Obtain closure evidence by stated date; escalate to business owner if it slips |
| EV-05 | SwiftDesk (Critical) | ISO/IEC 27001 certificate | Scope covers managed IT services | Current | Certificate expiry *[diarise]* | GRC analyst | Renewal check 60 days before expiry |
| EV-06 | SwiftDesk (Critical) | Cyber Essentials Plus | Support operation in boundary | Current | Certificate expiry *[diarise]* | GRC analyst | Renewal check 60 days before expiry |
| EV-07 | SwiftDesk (Critical) | Penetration test (within 12 months, remote-access platform in scope) | No high findings open | Current | Test date + 12 months *[diarise]* | GRC analyst | Request next test summary before anniversary |
| EV-08 | SwiftDesk (Critical) | **Pre-condition:** named individual accounts only — shared "support admin" retired for our environment | Account list for our tenant | **Open — blocks privileged access** | Before go-live | SwiftDesk service lead, verified by IT/Security | Evidence: account list |
| EV-09 | SwiftDesk (Critical) | **Pre-condition:** MFA on all privileged pathways, incl. direct server admin + backup console | Configuration export/screenshot, not policy alone | **Open — appetite-rule item, blocks privileged access** | Before go-live | SwiftDesk service lead, verified by GRC analyst | Evidence: MFA configuration |
| EV-10 | SwiftDesk (Critical) | **Pre-condition:** privileged session logging forwarded to our SIEM, retained 12 months | Sample log showing engineer, target system, actions | **Open — blocks privileged access** | Before go-live | IT/Security with SwiftDesk | Evidence: sample session log |
| EV-11 | SwiftDesk (Critical) | **Pre-condition:** time-limited (just-in-time) elevation, or dated plan within 90 days of go-live + weekly access reviews interim | Plan or configuration | **Open** | Go-live, or 90-day plan date *[diarise]* | SwiftDesk service lead | Time-boxed exception max 6 months if needed, business-owner approved |
| EV-12 | SwiftDesk (Critical) | **Pre-condition:** leaver deprovisioning same working day + notification within one working day | Written into contract, not email promise | **Open — blocks privileged access** | Before go-live | Procurement/Finance with GRC analyst | Evidence: amended SLA clause |
| EV-13 | SwiftDesk (Critical) | 90-day post-go-live check | Access-review output, sample session logs, leaver-notification records | Scheduled on go-live | Go-live + 90 days *[diarise]* | GRC analyst | Confirm conditions operate as evidenced |
| EV-14 | ClientBase (High) | ISO/IEC 27001 certificate — scope ambiguous for hosted CRM / US data centres | **Scope clarification outstanding** | **Open — escalation item** | On supplier response | GRC analyst | Chase written scope clarification |
| EV-15 | ClientBase (High) | SOC 2 Type II report (Security criteria, exceptions around access reviews) | Shared under NDA; exceptions recorded | Current | Report period end *[diarise]* | GRC analyst | Diarise renewal; re-check access-review exceptions |
| EV-16 | ClientBase (High) | Penetration test attestation letter (date only) | Scope / open findings refused as "confidential" | Partial — recorded gap | Attestation date + 12 months *[diarise]* | GRC analyst | Re-request summary at reassessment |
| EV-17 | ClientBase (High) | DPA version assessed + sub-processor list as at assessment date | Baseline for detecting unnotified change | Recorded | Review monthly if exception route taken | GRC analyst | Compare against live sub-processor page |
| EV-18 | ClientBase (High) | Escalation decision record | Owner and date named; options priced (renegotiate / alternative / time-boxed exception max 6 months) | **Open — awaiting business decision** | Decision date *[diarise]* | Business owner | Record decision; if exception, set expiry + compensating controls |
| EV-19 | OfficeMart (Low) | No evidence entries — by design | No data, no access, replaceable within a day | Closed | Light-touch check at renewal | GRC analyst | Re-tier only if scope changes (printing, staff data, IT/confidential waste disposal) |

## What this register demonstrates

1. **Evidence is scope-checked, not filed.** EV-01 passed because the certificate covers the service and regions being bought; EV-14 stays open because ClientBase's does not clearly do so. Same document type, opposite treatment — the register shows why.
2. **Expiry is tracked before it lapses.** The NorthCloud bridge letter (EV-02) expires before the next SOC 2 report; diarising it now is the difference between continuous assurance and discovering a gap at audit.
3. **Conditions have owners and teeth.** SwiftDesk's pre-conditions (EV-08 to EV-12) block privileged access until evidenced — they are sequenced before the risk exists, not promises tracked after it.
4. **Proportionality is recorded, not assumed.** OfficeMart (EV-19) has no entries, with the justification written down. An empty row with reasoning is a control; a missing row is an oversight.
5. **Escalation stays visible.** ClientBase (EV-18) sits in the register until a named business owner decides — it cannot quietly become approval by inertia.

*Simulated project. All suppliers, names, evidence and findings are fictional. Draft prepared for Adedapo's review — wording and judgements to be made his own before it joins the portfolio.*
