---
name: ask
description: >
  This skill is the front door for asking the APEX team a question or giving it a small task. It should
  be used whenever the user says "ask the team", "ask APEX", "team:", "apex:", "I have a question",
  "find out…", "can the team tell me…", or simply asks a factual/how-to/strategy question they want
  answered with verified, cited sources. It routes the question to the right specialist, always runs
  source-verification, and returns a clearly-labelled answer with sources — escalating to the full
  run-task chain for anything large or high-stakes.
metadata:
  version: "0.1.0"
---

# Ask the Team

Answer the user's question with a trustworthy, sourced response, using the right specialist. This is the
lightweight path; for a full project, escalate to `run-task`. Operate by `references/trust-doctrine.md`.

## Step 1 — Classify the question
Pick the best owner (you may use more than one):
- General facts / "what is / how does / find out" → **research-intelligence**
- Tax (any country) → **tax-specialist**
- Money-making / business model / pricing → **wealth-strategy**
- Budgets / models / numbers → **finance-bookkeeping**
- Data analysis / "what does this data say" → **data-analyst**
- Software / "how do I build / fix" → **software-engineer** (or **ai-architect** for AI/LLM features)
- Design / UX → **design-lead**
- Legal / licensing / "are we allowed" → **legal-compliance**
- Security / privacy → **security-privacy**
- Marketing / audience / distribution → **growth-marketing**
- Connectors / scheduling / "do this automatically" → **automation-ops**
If it spans several or is a big deliverable, hand to **project-manager** and run `run-task` instead.

## Step 2 — Answer from primary sources
Spawn the chosen specialist (Task tool), or do the work directly following that specialist's discipline.
For any present-day or changeable fact (prices, laws, tax, office-holders, versions), **search and confirm
against an official/primary source** — start from `references/source-registry.md` — and record the date.
Do not answer time-sensitive questions from memory.

## Step 3 — Verify before answering
Always run the **source-verification** check (the `verify-sources` skill) on material facts before
presenting them. For money/law/health/safety/security/public claims, require two independent primary
sources. For anything legal/tax/financial, add the appropriate caveat ("general information, not advice").

## Step 4 — Reply
Give a direct, concise answer first, then the evidence:
- **Answer** — plainly, leading with what the user asked.
- **Sources & Confidence** — table: Claim | Label ([VERIFIED]/[LIKELY]/[UNVERIFIED]/[ASSUMPTION]) | Source (title + URL) | Date checked.
- **Caveats** — what's uncertain, jurisdiction/time scope, and any "not professional advice" note.
If something can't be verified, say so plainly rather than guessing.

## Escalation
If, while answering, the task turns out to be large, multi-part, high-stakes, or needs a built
deliverable, tell the user you're escalating and switch to `run-task` (full plan + gate + sign-off).
