---
title: Snappt income verification failing for fixed-income and unlisted-payroll applicants
type: problem
category: vendors/snappt
status: open
severity: high
systems: [snappt]
tags: [tenant-screening, income-verification, vendor-escalation, fair-housing]
projects: []
created: 2026-07-29
updated: 2026-07-29
---

## Symptom

Prospective tenants cannot complete income verification in [[snappt]]. Reported by [[montie]],
area manager over multiple [[carbon]] properties, via IT ticket on 2026-07-29.

Three distinct failure modes are conflated in the report:

1. **Fixed income (Social Security / VA)** — applicants cannot find where to upload benefit
   letters. Per Snappt, the Supplemental Income upload only appears *after* completing a primary
   verification path (bank connection or bank statement upload) and clicking Continue.
2. **Payroll provider not listed / documents will not upload or link** — the substantive failure.
   No error text captured.
3. **Section 8 vouchers and housing assistance award letters** — Snappt cannot process these at
   all. Not a defect; a product limitation.

## Context

- Montie contacted Snappt support directly on 2026-07-26; they responded 2026-07-29 with generic
  guidance (links to a download-instructions video and a tips-and-tricks guide, both DocSend).
- The reply addressed modes 1 and 3 and did not engage mode 2.
- **Key data point:** a Carbon employee applying as a tenant failed to complete submission while
  [[april]], an ACM, walked him through it in person, in the office. Two people, one of them
  trained staff, could not make it work. This substantially weakens the applicant-error
  explanation that vendor support defaults to.
- Montie has been walking applicants through the documented steps without success.
- Ticket states Montie is the best contact; the report reaching IT is second-hand.

## Investigation

Not yet started. Nothing has been captured that would let Snappt trace a session: no error text,
no timestamps, no applicant identifiers, no device/browser details.

**This is why support replied with boilerplate.** A generic report gets a generic reply. The
first task is producing a real dataset, not re-escalating the same anecdote.

## Root cause

_Unknown._ Leading hypothesis, not yet confirmed:

Snappt's own reply says applicants "can also leverage Connected Payroll or Bank Linking **if your
property has this enabled** which we highly recommend!" This reads as support hinting these
features are **not enabled** on Carbon's properties.

If Bank Linking is off, a fixed-income applicant's only primary path is uploading a clean
bank-statement PDF. Applicants whose banks do not produce a compliant direct-download PDF are
then structurally unable to proceed — which would present exactly as "it just doesn't work,"
across multiple people, independent of who is helping them.

That would reframe the problem from *user training* to *tenant misconfiguration*, and it may be
a same-day fix. **Verify per-property feature configuration in the Snappt admin console before
anything else.**

Competing hypotheses not yet ruled out: aggregator institution coverage gaps (Snappt's bank
linking likely runs on a third-party aggregator — provider unconfirmed), browser/device-specific
upload failure, or file-validation rejection presented without a clear error.

## Fix

Not resolved. Recommended sequence as of 2026-07-29:

1. **Audit Snappt property config** — confirm which properties have Connected Payroll and Bank
   Linking enabled. Highest-value, lowest-cost step.
2. **Instrument the failures** — give Montie a one-row-per-failure intake form capturing:
   date/time + timezone, property, applicant ID, income type, the step that broke, **exact error
   text screenshotted**, device + browser, employer and payroll provider, bank name. Five to ten
   rows converts anecdote into pattern.
3. **Talk to Montie directly** — the ticket is second-hand and she is named as the best contact.
4. **Publish an interim manual-review fallback** so leasing is unblocked and, critically,
   *consistent* across sites (see Prevention).
5. **Escalate commercially, not through the support queue** — via CSM or account manager, with
   the dataset, leading with the April/employee case. Ask for: root cause from Snappt's own
   session logs; per-property feature confirmation and how to enable what is off; their supported
   payroll-provider and bank-institution coverage lists; and a written policy for document types
   they cannot process.
6. **Establish vendor ownership** — locate the contract, SLA, renewal date, CSM, and admin console
   owner. None are currently known.

Modes 1 and 3 will not be "fixed" — they are permanent product behavior. Do not promise Montie
otherwise. What can be promised is a fallback that stops her improvising.

## Prevention

**A documented, uniformly applied manual-review path** for any application Snappt cannot process
is both the operational fix and the risk control.

Snappt's current guidance to on-site staff is to "check with your manager for the best backup
plan," which means every property is improvising a different process. That inconsistency is the
real exposure:

Fixed-income and voucher applicants skew elderly, disabled, and low-income. A screening tool that
cannot process their documentation — with no consistent written fallback — produces slower or
worse outcomes for those applicants than for salaried ones. A growing number of states and
municipalities prohibit source-of-income discrimination outright, and the disparate-impact
argument does not require intent.

Carbon's property jurisdictions are _unknown_ and determine actual exposure. This warrants a
legal/compliance review, not just an IT fix. Flagged, not assessed — no legal opinion given here.

## Open questions

- Which properties have Connected Payroll and Bank Linking enabled?
- Who is Carbon's Snappt CSM, and who owns the contract and admin console?
- What jurisdictions do Carbon's properties operate in?
- What share of Carbon's applicant pool is fixed-income or voucher-assisted? This sizes the
  problem and determines how hard to push Snappt.
- Is there an existing written fallback policy anywhere, or has it always been improvised?

## Related

[[snappt]] · [[snappt-income-verification-flow]] · [[carbon]] · [[montie]] · [[april]] ·
[[kaio-magalhaes]]
