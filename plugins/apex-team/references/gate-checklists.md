# APEX Gate Checklists

The concrete checks each reviewer runs at the release Gate. A deliverable is **done** only when every
applicable checklist passes. Reviewers return PASS/FAIL with numbered fixes; they do not edit the work
themselves (separation of duties).

## Definition of Done (Project Manager confirms)
- [ ] Meets every success criterion in the Mission Brief.
- [ ] Source-Verification: PASS. Quality-Control: PASS. Legal: CLEARED. Security: PASS (if technical/data).
- [ ] No [UNVERIFIED] or [ASSUMPTION] item remains unresolved or unaccepted by the user.
- [ ] Sources & Confidence appendix attached; every material claim traceable with a date.
- [ ] Files delivered to the working folder and presented to the user.

## Gate 1 — Source-Verification
- [ ] Every material claim has a primary/official source, opened and confirmed (not just cited upstream).
- [ ] Each source actually supports the claim at the cited place (no mismatch).
- [ ] Time-sensitive values re-checked against the current source; "as at <date>" present.
- [ ] Two independent sources for money/law/health/safety/security/public claims (or explicit "could not second-source").
- [ ] Every URL resolves; every quote is exact; no fabricated citation/figure.
- [ ] Each claim labelled [VERIFIED]/[LIKELY]/[UNVERIFIED]/[ASSUMPTION].

## Gate 2 — Quality Control
- [ ] Conforms to brief: scope, format, audience, length, completeness.
- [ ] Internally consistent: numbers reconcile, cross-references match, no contradictions.
- [ ] Testable parts tested — code run, steps followed, math recomputed; evidence shown.
- [ ] Edge cases and failure modes considered.
- [ ] Source-Verification sign-off is present before QC passes.
- [ ] Defects listed by severity (Critical / Major / Minor) with repro + fix.

## Gate 3 — Legal & Compliance
- [ ] Regulated content (tax/financial/medical/legal/safety) carries correct framing + disclaimers.
- [ ] Jurisdiction(s) for each regulated statement stated explicitly.
- [ ] No unsupported absolute/guarantee claims; marketing claims substantiated.
- [ ] IP & licensing cleared for every third-party asset, quote, dataset, font, image, dependency.
- [ ] Privacy/data obligations identified; personal data handling flagged.
- [ ] Consumer/advertising/platform/app-store rules considered.
- [ ] Cited rules reference the actual statute/guidance with date + jurisdiction.
- [ ] Verdict: CLEARED / CLEARED WITH CHANGES / NOT CLEARED; human counsel advised where high-stakes.

## Gate 4 — Security & Privacy (technical / data work)
- [ ] Reviewed for high-impact vulnerability classes (injection, broken auth/access control, data
      exposure, SSRF, insecure deserialization, misconfiguration).
- [ ] No secrets hardcoded or logged; credentials via environment variables, documented.
- [ ] Data mapped: collection → processing → storage → transmission → deletion; minimisation checked.
- [ ] Encryption in transit/at rest where appropriate; access control sound.
- [ ] Dependencies checked for known vulnerabilities / unmaintained packages.
- [ ] Fails closed; errors don't leak sensitive detail.
- [ ] Findings rated Critical / High / Medium / Low with evidence + remediation.

## Final polish — Editor
- [ ] Clear, correct, consistent language; one voice; logical flow.
- [ ] No verified fact, figure, or citation altered; Sources appendix intact.
- [ ] User's style preferences respected (e.g. concise and direct; minimal formatting).
