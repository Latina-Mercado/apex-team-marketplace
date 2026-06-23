---
name: build-app
description: >
  This skill should be used to take a software or app idea from concept to a tested, reviewed build.
  Trigger when the user says "build me an app", "make a mobile app", "build a tool/script/automation",
  "create an AI image generation app", or describes software they want made. It runs requirements →
  architecture → design → build → test → security/legal review → delivery through the APEX team.
metadata:
  version: "0.1.0"
---

# Build App — Concept to Reviewed Build

Take a software idea to a working, tested, reviewed deliverable. Operate by `references/trust-doctrine.md`.
Treat all technical knowledge (APIs, SDKs, versions, pricing, store policies) as **stale until confirmed**
against current official documentation. Verify before you build on it.

## Pipeline

1. **Requirements (project-manager).** Capture the core job, must-have features (vs nice-to-have), target
   platform(s), constraints (budget, timeline, offline/online), and success criteria. Resolve scope-changing
   ambiguity with the user before building.

2. **Architecture & stack (software-engineer).** Choose platform approach (e.g. native vs cross-platform),
   key components, and any external services/APIs. **Verify each technical fact against current official
   docs** — SDK names, versions, API signatures, rate limits, and pricing — and record what was checked and
   when. For an AI image-generation app, confirm the current capabilities, licence terms, content rules, and
   costs of any model/API from its official source before committing to it.

3. **UX & design (design-lead).** Design the user flow first, then the screens. Apply a consistent visual
   system and meet accessibility basics. Keep any third-party assets' licences documented.

4. **Build (software-engineer).** Implement incrementally in real files. Keep secrets in environment
   variables, never in code. Produce run/setup instructions. Where a full mobile build can't run in this
   environment, deliver a working prototype or core module plus exact build/run steps and expected results.

5. **Test (quality-control).** Run it. Exercise the main flows and edge cases. Show what was run and the
   result. Defects come back numbered by severity.

6. **Security & privacy review (security-privacy).** Check vulnerabilities, secret handling, data flows,
   and dependencies. Map any personal data collected and how it's protected.

7. **Legal review (legal-compliance).** Check licences of every dependency and asset, the content/usage
   policy of any AI service used, app-store / platform policy requirements, privacy-policy obligations, and
   any user-facing claims. Flag where qualified counsel is advised.

8. **Deliver (editor → project-manager).** Polish docs, sign off, and hand over: the code/prototype, run
   instructions, a design note, the test results, the security/legal notes, and a Sources & Confidence
   appendix listing the technical facts verified and when.

## Rules
- No untested code presented as finished; show the run or give exact repro steps and expected output.
- No invented APIs, flags, endpoints, or pricing — confirm against the official source and date it.
- For anything that touches user data, security-privacy and legal-compliance are mandatory Gate checks.
- Surface cost and licensing implications early, not at the end.
