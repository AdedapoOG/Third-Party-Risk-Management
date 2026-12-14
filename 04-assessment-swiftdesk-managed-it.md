# TPRM Worked Assessment 2 — SwiftDesk IT (Draft for Adedapo's review)

**Supplier:** SUP-04 SwiftDesk IT — managed IT support
**Tier:** Critical (13/15: data 2, access 3, dependency 3, regulatory 2, exposure 3)
**Scenario:** Simulated 80-user FinTech. All suppliers, evidence and findings are fictional.
**Questionnaire:** Phase 2 core + all extended sections (Critical depth), Section C mandatory — privileged access exists
**Recommendation:** **Approve with conditions** — and the conditions are *pre-conditions*: no privileged access goes live until they are met and evidenced. As assessed today, SwiftDesk engages the Phase 1 appetite rule directly.

## Why this supplier is Critical

SwiftDesk's data score is only moderate — company data, not the customer database. What makes it Critical is access: its engineers would hold privileged admin rights across our systems to run day-to-day IT support. A compromised or misused SwiftDesk admin account is, in effect, a compromised account of ours, with the reach to reach customer data whether or not that was the intention. That is why Section C, not the certificate wall, decides this assessment.

## Findings by section

### A. Core — Met, one Partially met
- Service scope defined: helpdesk, endpoint management, identity administration and infrastructure support, with systems in scope listed (A1).
- Support delivered from the UK; remote-access tooling hosted in the UK/EEA and named in the contract (A2).
- Two sub-processors disclosed (remote-management platform, ticketing system) with change notification (A3).
- Named security contact and out-of-hours escalation route in the contract (A4).
- Breach notification committed at **48 hours** from confirmation — inside our 72-hour ICO clock, but with less room to act than NorthCloud's 24 (A5 — *Partially met*; tighten at renewal).
- Exit: access revoked on termination, company data returned and deletion confirmed in writing (A6).

### B. Governance and assurance — Partially met
- ISO/IEC 27001 certified by an accredited body, scope covering managed IT services (B1). Scope checked against the service we would buy — passed.
- No SOC 2 report (B2 — *Not met*, recorded as a gap rather than a blocker: for a UK managed-service provider of this size, ISO 27001 plus Cyber Essentials Plus is a proportionate assurance base, provided Section C is fixed).
- Cyber Essentials Plus current, support operation in boundary (B3).
- Independent penetration test within the last 12 months covering the remote-access platform; no high findings open (B4).
- Security policies owned; access-control policy last reviewed 14 months ago (B5 — *Partially met*, and it shows in Section C).

### C. Access control and identity — Not met (the deciding section)
- **MFA is enforced for SwiftDesk staff email and VPN, but not for all privileged access.** Two legacy admin pathways — direct server administration and the backup console — still accept password-only sign-in for a small group of senior engineers (C1 — *Not met*). This is the Phase 1 appetite line for a Critical supplier: privileged access without MFA. It blocks approval as-is.
- **Shared admin accounts in routine use.** Engineers sign in to client environments with a shared "support admin" account per client rather than named individual accounts, so actions cannot be attributed to a person (C2 — *Not met*).
- **Privileged access is standing, not time-limited.** Admin rights are granted on assignment to the account and removed on reassignment; there is no just-in-time elevation or session expiry (C2 — *Not met*).
- **No privileged session logging to a SIEM.** The remote-management platform records session start/stop, but commands and changes inside sessions are not logged or forwarded anywhere we could review after an incident (C2/E2 — *Not met*).
- **Leaver deprovisioning SLA is weak.** Access removal for SwiftDesk leavers is "within 5 working days", with no same-day commitment and no notification to us when an engineer with access to our systems leaves (C3 — *Partially met* at best; five days of standing privileged access for a departed employee is not acceptable at Critical tier).
- SSO/SAML supported for our users of the ticketing portal (C4 — Met, but this protects the least sensitive pathway).
- Service accounts used by the remote-management tooling are inventoried, but rotation is annual and unmonitored (C5 — *Partially met*).

### D. Data protection — Met
- Processor where it handles company personal data (staff accounts, mailbox administration); Article 28 terms agreed in principle (D1).
- TLS 1.2+ in transit, encryption at rest on the ticketing and remote-management platforms (D2).
- Retention defined for tickets and session metadata; automated deletion in place (D3).
- Data-subject rights support committed within 5 working days (D4).
- No secondary use of company data, stated contractually (D5).

### E. Operations — Partially met
- Patching SLAs by severity for managed endpoints, with compliance reporting offered (E1 — Met).
- Logging covers their own platform, but as noted in C2, privileged sessions into *our* environment are not logged in a form we can audit (E2 — *Not met* for the access that matters most).
- Backups of their service data taken and restore-tested within the last year (E3 — Met).
- RTO/RPO stated for the support service; DR exercised on paper (tabletop) within the last year (E4 — *Partially met*).
- Own critical suppliers reviewed annually (E5 — Met).

### F. People — Met
- Pre-employment screening for engineers with client access (F1); mandatory annual security training with completion tracking (F2); confidentiality obligations survive leaving (F3). People controls are not the problem here — access architecture is.

## Residual risk and recommendation

**Residual risk as assessed: High.** Not because SwiftDesk is careless across the board — governance, data protection and people controls are broadly sound — but because the specific risk that makes it Critical is currently uncontrolled: shared, standing, partially MFA-free privileged access with no session logging and a five-day leaver window. One phished senior-engineer password on a legacy pathway would give an attacker unattributable admin access to our systems, and we would have no session records to investigate with.

**Approve with conditions — as pre-conditions to privileged access going live.** The Phase 1 rule is that no Critical supplier is approved with an unresolved privileged-access-without-MFA finding. That does not have to mean rejection; it means the finding is resolved *before* the access exists, not promised away after it. Contract signature and non-privileged onboarding (helpdesk triage, ticketing) may proceed; privileged access may not, until each condition below is met and evidenced:

1. **Named accounts only** — shared "support admin" accounts retired for our environment; every engineer authenticates as an individual. Evidence: account list for our tenant. Owner: SwiftDesk service lead, verified by IT/Security. *Pre-condition.*
2. **MFA enforced on all privileged pathways**, including direct server administration and the backup console, with no standing exceptions. Evidence: configuration export/screenshot, not policy alone. Owner: SwiftDesk service lead, verified by GRC analyst. *Pre-condition — this is the appetite-rule item.*
3. **Privileged session logging forwarded to our SIEM** (or a log store we can query), retained 12 months. Evidence: sample session log showing engineer identity, target system and actions. Owner: IT/Security with SwiftDesk. *Pre-condition.*
4. **Time-limited elevation** — standing admin replaced by just-in-time elevation with session expiry, or a dated plan to reach it within 90 days of go-live with weekly access reviews in the interim. Owner: SwiftDesk service lead. *Pre-condition, or time-boxed exception (maximum 6 months per Phase 1) approved by the business owner.*
5. **Leaver deprovisioning SLA tightened** — same working day removal, with notification to us within one working day when an engineer with access to our systems leaves or changes role. Written into the contract, not an email promise. Owner: Procurement/Finance with GRC analyst. *Pre-condition.*

**Escalation:** if SwiftDesk cannot or will not meet conditions 1–3 and 5, the recommendation becomes **escalate** — residual risk sits above appetite, so acceptance would need the business owner and senior management with the impact stated plainly, or we select a different provider. What does not happen is quiet approval with the findings noted and forgotten.

**Residual risk if conditions are met: Medium.** Privileged third-party access remains inherently high-impact, but named, MFA-enforced, logged and promptly revoked access is a controlled risk rather than an open one.

**Reassessment:** annually (Critical), with a **90-day post-go-live check** that the conditions are operating as evidenced — access-review output, a sample of session logs, and leaver-notification records. Earlier reassessment on incident, change of remote-access tooling or sub-processor, or any condition slipping.
**Evidence register entries:** ISO 27001 certificate expiry, Cyber Essentials Plus expiry, pen-test date, condition evidence (account list, MFA configuration, sample session log, amended SLA clause) with review dates.

## The judgement this assessment demonstrates

Conditional approval is not a softer yes — used properly, it is a *sequenced* yes. The appetite rule did its job: it identified the one finding (privileged access without MFA) that could not be carried into live service, and the conditions convert it from a reason to reject a broadly capable supplier into dated, owned, evidenced work that must finish before the risk exists. The distinction between pre-conditions and post-approval promises is the whole point: promises made after access is granted have no leverage behind them.

*Simulated project. All suppliers, names, evidence and findings are fictional. Draft prepared for Adedapo's review — wording and judgements to be made his own before it joins the portfolio.*
