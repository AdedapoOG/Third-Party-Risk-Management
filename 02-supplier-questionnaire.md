# TPRM Phase 2 — Supplier Security Questionnaire (Draft v1)

**Scenario:** Simulated 80-user FinTech. All suppliers, names and findings are fictional.
**Builds on:** Phase 1 policy, inventory and tiering (settled 13 December 2026).
**Framework anchors:** ISO/IEC 27001:2022 Annex A 5.19–5.23, 5.31, 5.34, 8.13, 8.15, 8.16; NIST CSF 2.0 GV.SC; UK GDPR Article 28 where the supplier is a processor.

## How to use it

Assessment depth follows tier — proportionality is the point:

| Tier | Questionnaire | Evidence |
|---|---|---|
| Critical | Core + all extended sections | Certificates/reports reviewed in full; expiry tracked |
| High | Core + relevant extended sections | Certificates/reports reviewed; expiry tracked |
| Medium | Core only | Certificate or attestation checked |
| Low | Short form (Section A only) | Basic checks; no certificate expected |

Every answer is scored the same way, so assessments stay comparable:

- **Met** — control in place and evidenced.
- **Partially met** — control exists but evidence is incomplete, out of scope or out of date.
- **Not met** — no control, or the supplier cannot evidence it.
- **N/A** — genuinely not applicable, with the reason recorded. N/A without a reason scores as Not met.

Phase 1 risk appetite still governs the outcome: no Critical supplier is approved with an unresolved finding exposing customer data or privileged access without MFA.

## Section A — Core (all suppliers)

| # | Question | Why it is asked | Acceptable evidence |
|---|---|---|---|
| A1 | What service will you provide, and what company or customer data will you store, process or access? | Fixes scope before controls are judged | Contract / statement of work; data-flow summary |
| A2 | Where is data hosted and processed, including backups and support access? | Data location drives UK GDPR and transfer risk | Hosting regions named; transfer mechanism if outside UK/EEA |
| A3 | Do you use sub-processors or subcontractors for this service? List them and what each does. | Undisclosed sub-processors are a classic blind spot | Current sub-processor list with change-notification commitment |
| A4 | Who is your named security contact, and how do we reach them in an incident? | Escalation must work at 2am, not just on paper | Named role + contact route in contract |
| A5 | How and how quickly will you notify us of a security incident or personal-data breach affecting our data? | Our own 72-hour ICO clock depends on their speed | Contract clause: notification without undue delay, target hours stated |
| A6 | On exit, how is our data returned and then deleted, and how is deletion confirmed? | Exit is where data quietly lingers | Exit clause; deletion confirmation process and timescale |

## Section B — Governance and assurance (Critical/High)

| # | Question | Why it is asked | Acceptable evidence |
|---|---|---|---|
| B1 | Do you hold ISO/IEC 27001 certification? What is the exact scope, certifying body and expiry? | A certificate whose scope excludes the service bought proves nothing | Certificate copy; scope statement covering this service; accredited body |
| B2 | Do you have a SOC 2 Type II report? What period, criteria and exceptions? | Type I shows design only; exceptions show what actually failed | Report summary under NDA; bridge letter if period has ended |
| B3 | Do you hold Cyber Essentials / Plus, and is this service inside that boundary? | Baseline technical hygiene for UK suppliers | Certificate with scope and date |
| B4 | When was your last independent penetration test, what was in scope, and are any high findings still open? | Tests that exclude the production service are decoration | Executive summary only — date, scope, open-finding severity and remediation status |
| B5 | Who approves your security policies, and when were they last reviewed? | Unreviewed policies signal a paper ISMS | Policy list with owner and review dates |

## Section C — Access control and identity (Critical/High; mandatory where privileged access exists)

| # | Question | Why it is asked | Acceptable evidence |
|---|---|---|---|
| C1 | Is MFA enforced for all staff access to systems holding our data, and for all administrative access without exception? | Phase 1 appetite: privileged access without MFA blocks Critical approval | MFA policy + configuration evidence; exceptions listed |
| C2 | How is privileged/admin access granted, time-limited, logged and reviewed? | Standing admin access is the highest-value target | PAM process; access-review cadence and last review date |
| C3 | How quickly is access removed when your staff leave or change role? | Leaver lag is a recurring breach cause | Joiner/mover/leaver process with removal timescale |
| C4 | Do you support SSO/SAML and enforce our access policies for our users? | Keeps identity control with us, not the supplier | SSO support statement; SCIM/provisioning if available |
| C5 | How are service accounts and API keys managed, rotated and monitored? | Forgotten keys outlive the people who created them | Key-management process; rotation cadence |

## Section D — Data protection (any supplier touching personal data)

| # | Question | Why it is asked | Acceptable evidence |
|---|---|---|---|
| D1 | Are you a processor for this service, and will you sign Article 28 terms? | Legal basis for the whole relationship | DPA / Article 28 clauses in contract |
| D2 | Is data encrypted in transit and at rest? How are encryption keys managed? | Baseline confidentiality control | TLS version; at-rest encryption; key custody/rotation |
| D3 | How long do you retain our data, including logs and backups, and how is retention enforced? | Indefinite retention is unpriced breach exposure | Retention schedule; automated deletion where possible |
| D4 | How do you support data-subject rights requests (access, erasure) within our deadlines? | We cannot meet a DSAR deadline if the supplier is slow | Process + response timescale |
| D5 | Is our data used for any purpose beyond providing the service, including training models or analytics? | Secondary use must be explicit, never assumed | Contract restriction; plain yes/no answer |

## Section E — Operations: vulnerability, logging, resilience (Critical/High)

| # | Question | Why it is asked | Acceptable evidence |
|---|---|---|---|
| E1 | How do you identify and patch vulnerabilities, and what are your remediation timescales by severity? | Unpatched internet-facing flaws are the common entry point | Patch policy with SLAs; recent compliance figures |
| E2 | What security logging and monitoring covers the service, and how long are logs kept? | Without logs, incidents cannot be investigated | Logging scope; retention period; alerting process |
| E3 | How are backups taken, protected and restore-tested? When was the last successful restore test? | Untested backups are a hope, not a control | Backup schedule; restore-test date and result |
| E4 | What are your recovery time and recovery point objectives, and when was DR last exercised? | Sets honest expectations for outage impact | RTO/RPO figures; last exercise date |
| E5 | How do you vet and monitor your own critical suppliers? | Fourth-party risk is where oversight usually stops | Supplier-management process summary |

## Section F — People (High/Critical, and any supplier with staff access to our data)

| # | Question | Why it is asked | Acceptable evidence |
|---|---|---|---|
| F1 | What pre-employment screening applies to staff with access to our data? | Insider risk starts at hiring | Screening standard (e.g. BPSS-equivalent) |
| F2 | What security awareness training is mandatory, how often, and how is completion tracked? | Training records are audit evidence — completion data must be trustworthy | Training matrix; completion reporting; overdue escalation |
| F3 | Are confidentiality obligations in staff contracts, and do they survive leaving? | Legal backstop for data handling | Contract clause summary |

## Section G — Supplier-specific prompts for the four worked assessments

These turn the generic questionnaire into the Phase 2 worked examples. Each assessment records inherent risk, answers, evidence gaps, findings by severity, residual risk, and a recommendation (approve / approve with conditions / escalate).

1. **NorthCloud Hosting (Critical) — the strong supplier.** Expect full B–E evidence. Test: does the ISO 27001 scope actually cover the hosting service and regions we would use? Are sub-processors and support-access locations disclosed?
2. **SwiftDesk IT (Critical) — conditional approval.** Focus Section C. Test: is admin access MFA-enforced, time-limited and logged, or standing access held by named engineers? Any gap here engages the Phase 1 appetite rule directly.
3. **ClientBase CRM (High) — the escalation.** Focus Sections A and D. Test: retention, secondary use of customer data, sub-processor transparency and breach-notification speed. A vague answer on D5 or A5 is the finding.
4. **OfficeMart Supplies (Low) — proportionate light-touch.** Section A only. The point to demonstrate: no data and no access means a short review is the correct answer, recorded with the justification — not a missing assessment.

**LearnGate Training (High)** is held for a fifth assessment if wanted: Section F is where it lives or dies, because inaccurate training-completion records become false audit evidence in a regulated business.

## Red flags — challenge, do not just record

- Certificate expired, or scope excludes the service, site or region being bought.
- SOC 2 Type I presented as if it were Type II; exceptions section not shared.
- "We take security seriously" with no evidence behind any answer.
- No breach-notification commitment, or notification measured in weeks.
- Sub-processors refused or "available on request" with no change notification.
- MFA available but not enforced, especially for administrators.
- Data retained indefinitely, or deletion on exit unconfirmed.
- Answers that contradict the evidence supplied.

## Outcome and follow-through

Each assessment ends with: residual risk rating, recommendation, conditions as tracked remediation actions (owner + date), evidence expiry dates for the register, and the reassessment date set by tier (Critical annually, High every 18 months, earlier on incident or material change).

*Simulated project. All suppliers, names and findings are fictional. Draft prepared for Adedapo's review — wording and judgements to be made his own before it joins the portfolio.*
