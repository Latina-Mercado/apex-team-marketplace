---
name: verify-sources
description: >
  This skill should be used to fact-check and source-verify any claim, document, dataset, or answer
  before it is trusted or shared. Trigger when the user says "verify this", "check the sources",
  "is this actually true", "fact-check", "make sure these numbers are right", or before publishing
  anything factual. It re-traces each material claim to a primary/official source, labels confidence,
  and reports a pass/fail verdict with fixes.
metadata:
  version: "0.1.0"
---

# Verify Sources

Independently confirm that every material claim is backed by a primary or official source, current,
and exactly as stated. Operate by `references/trust-doctrine.md`. Assume each claim is wrong until a
primary source proves it right. The maker never marks their own work — verify with fresh eyes.

## Procedure

1. **Extract the claims.** List every material, checkable claim in the content: figures, dates, rates,
   quotes, statistics, rules, names, section numbers, URLs. Ignore opinion and clearly-labelled assumption.

2. **Find the primary source for each.** Go to the authoritative origin — the regulator, official
   statistics body, the vendor's current documentation, the legislation, the original filing. Do not
   accept a secondary source (blog, news, forum, AI summary, or memory) as proof; use it only as a
   pointer toward the primary one. If a page is client-rendered and a fetch returns an empty shell,
   read it with browser tools rather than guessing.

3. **Confirm exactly.** Open the source and check the specific value/quote/rule at the cited place.
   - The figure matches and is current (apply the **Recency Rule** for anything that changes).
   - The quote is word-for-word and in context.
   - The URL resolves and actually contains the claim.
   - For money/law/health/safety/security/public claims, require **two independent primary sources**
     or an explicit "could not second-source" note (**Two-Source Rule**).

4. **Label and verdict.** Assign each claim [VERIFIED] / [LIKELY] / [UNVERIFIED] / [ASSUMPTION] and a
   PASS or FAIL. A citation that doesn't support its claim, or a stale value for something that changes,
   is a FAIL.

5. **Report.**
   - **Verification table**: Claim | Verdict | Primary source confirmed (URL/section) | Date checked | Note.
   - **Failures**: numbered, each with what's wrong and exactly what's needed to fix it.
   - **Overall**: PASS / FAIL, and what must change to reach PASS.

## Rules
- Never invent or "reconstruct" a citation. "Not found" is the correct answer when a source can't be located.
- Record the **date checked** for every confirmed fact; time-sensitive facts are only as good as their date.
- For a heavier or adversarial pass, spawn the **source-verification** agent and, for legal/regulated
  content, the **legal-compliance** agent.
