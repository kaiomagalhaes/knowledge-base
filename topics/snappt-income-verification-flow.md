---
title: Snappt income verification flow
type: topic
category: vendors/snappt
tags: [tenant-screening, income-verification, applicant-experience]
projects: []
created: 2026-07-29
updated: 2026-07-29
---

## Summary

How an applicant proves income in [[snappt]], and where the flow constrains what
[[carbon]] leasing staff can accept. Documented because the ordering is non-obvious and is
actively causing failures — see [[2026-07-29-snappt-income-verification-failures]].

## Details

### Primary vs. supplemental income

Snappt separates income into two tiers, and **the tiers are sequential, not parallel**:

1. **Primary income verification** — the applicant must complete one of these first:
   - Connecting a bank account (Bank Linking)
   - Uploading a bank statement
   - Connected Payroll
   - Uploading payroll documents
2. **Supplemental income** — only after completing a primary path *and clicking Continue* does
   the platform reveal the upload option for award or benefit letters.

This ordering is the trap for fixed-income applicants. Someone whose entire income is Social
Security has no payroll to submit, so they arrive looking for the benefit-letter upload — which
is invisible until they have already satisfied a primary path.

### What counts as supplemental income

**Supported:** Social Security benefit letters, VA benefit letters.

**Not supported:** Section 8 vouchers, housing assistance award letters, and other government
assistance documentation. Snappt cannot process these at all and directs them to manual review
by the leasing team.

### Document requirements

Uploaded documents must be:

- Downloaded **directly from the source** (the payroll or bank provider)
- Not password protected

Rejected: scans, screenshots, image files.

### Per-property features

Connected Payroll and Bank Linking are **opt-in per property**, not universally available. Snappt
recommends enabling them. Whether they are enabled across Carbon's portfolio is _unknown_ as of
2026-07-29 and is the leading hypothesis for the current failures.

The underlying bank-linking aggregator is _unknown_ — worth confirming, since institution
coverage gaps would explain failures that look like user error.

## Gotchas

- **The supplemental upload is hidden until a primary path completes.** Fixed-income applicants
  will not find it on their own, and walking them through it verbally still fails often enough
  that Montie's experience suggests something beyond discovery is wrong.
- **A fixed-income applicant with no usable bank PDF has no path at all** if Bank Linking is
  disabled for their property. This is a structural dead end, not a training problem.
- **"Payroll provider not listed" has no in-platform remedy** beyond manual document upload,
  which then has to survive the direct-download and no-password validation.
- **Snappt's own fallback advice is unstructured** — "check with your manager for the best backup
  plan" — which pushes each property into improvising its own process. See the prevention section
  of [[2026-07-29-snappt-income-verification-failures]] for why that inconsistency matters beyond
  operations.

## Related

[[snappt]] · [[2026-07-29-snappt-income-verification-failures]] · [[carbon]]

---
_Source: Snappt support's written reply to [[montie]], dated 2026-07-29, as quoted in the IT
ticket. Not verified against the Snappt admin console or product documentation._
