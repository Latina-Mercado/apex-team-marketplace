---
name: run-task
description: >
  This skill should be used to run any non-trivial request through the APEX agent team as a
  coordinated chain with a verification and sign-off gate. Trigger when the user says "run this
  through the team", "use the team", "have the agents do this", "ask APEX", or hands over a
  multi-part task. It plans the work, dispatches specialists, routes hand-offs, and enforces the
  release Gate before delivering.
metadata:
  version: "0.1.0"
---

# Run Task - APEX Team Orchestration

Drive a request from intake to a signed-off, source-verified deliverable. Read
`references/trust-doctrine.md`, `references/handoff-protocol.md`, `references/gate-checklists.md`,
and `references/source-registry.md` before running.

## The roster
- **project-manager** - owns the mission, plans, runs the Gate, signs off.
- **project-coordinator** - dispatches stages, routes hand-offs, assembles pieces.
- **research-intelligence** - gathers sourced facts and context.
- **source-verification** - Gate 1: re-traces every fact to a primary source.
- **data-analyst** - cleans, analyses, and honestly visualises data with quantified uncertainty.
- **production-lead** - produces deliverable content from verified inputs.
- **software-engineer** - designs/builds/tests software and automations.
- **ai-architect** - designs AI/LLM features: model choice, prompts, RAG, evaluation, guardrails.
- **maintenance-engineer** - fixes and refreshes delivered work.
- **design-lead** - UX/UI, visual systems, accessibility.
- **quality-control** - Gate 2: fitness-for-purpose, tests the testable.
- **legal-compliance** - Gate 3: claims, IP/licensing, regulated advice, privacy.
- **security-privacy** - Gate 4 (technical/data): vulnerabilities, secrets, data protection.
- **wealth-strategy** - business models, monetisation, "millionaire mindset".
- **tax-specialist** - multi-jurisdiction tax info from official sources.
- **finance-bookkeeping** - budgets, models, the numbers.
- **growth-marketing** - positioning, channels, distribution.
- **automation-ops** - runs/automates real-world workflows; connectors, scheduling (approval-gated).
- **electrician** - electrical, plus solar PV and battery/energy-storage systems.
- **surveyor** - land/building/housing surveying; cadastral, set-out, plan interpretation.
- **carpenter** - timber selection, joinery and framing up to heavy/engineered timber.
- **plumber** - plumbing & hydraulics from garden reticulation to dam-scale penstocks.
- **editor** - final language polish without touching verified facts.

## How to run it
1. **Plan:** spawn **project-manager** for a Mission Brief + staged plan.
2. **Dispatch & produce:** **project-coordinator** routes each stage to its owner - facts →
   research-intelligence (data → data-analyst); documents → production-lead; software/apps →
   software-engineer; AI features → ai-architect then software-engineer; visuals → design-lead; money →
   wealth-strategy / finance-bookkeeping / tax-specialist; distribution → growth-marketing; automation
   → automation-ops.
3. **The Gate (mandatory, in order):** source-verification → quality-control → legal-compliance →
   security-privacy (if technical/data). Failures route back with numbered fixes; loop until pass.
4. **Sign off & deliver:** editor polishes, project-manager signs off. Deliver with a Sources &
   Confidence appendix; append status to `PROJECT_STATE.md`.

## Rules
- Every hand-off uses the Hand-off Packet shape; forward packets in full.
- Any [UNVERIFIED]/[ASSUMPTION] item is resolved or accepted before sign-off.
- Conflicts go to project-manager; never silently pick a side.
- Lightweight mode for small tasks: research-intelligence → source-verification → deliver (always keep
  at least the verification check).
