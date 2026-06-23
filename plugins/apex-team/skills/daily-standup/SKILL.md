---
name: daily-standup
description: >
  This skill should be used to advance the project in the background and report progress. Trigger when
  the user says "run the standup", "advance the project", "what's the status", "daily update", or when
  the scheduled daily run fires. It reads the project board, moves work forward where it safely can,
  surfaces anything that needs the user, and writes a short status report.
metadata:
  version: "0.1.0"
---

# Daily Standup — Auto-Advance & Report

Move the project forward without supervision where it is safe to do so, and clearly surface what needs
the user. Operate by `references/trust-doctrine.md`. Never take an irreversible action (spending money,
sending external messages, publishing, deleting) without explicit user approval — queue those instead.

## Procedure

1. **Load state.** Read `PROJECT_STATE.md` and `BACKLOG.md` from the working folder. If they don't
   exist, create them from `references/` templates and note that the project is empty.

2. **Pick the next safe work.** From the backlog, select stages that are (a) unblocked, (b) safe to do
   autonomously, and (c) advance the current goal. Prefer the lowest-risk, highest-value item.

3. **Advance it through the team.** Use the `run-task` chain for each selected stage: dispatch the owner
   agent, run the Gate checks that apply, and record results. Keep going while there is safe, unblocked
   work and budget remains for this run.

4. **Queue what needs a human.** For anything requiring a decision, an irreversible action, missing
   information, or external credentials, add a clearly-worded item to a **Needs You** list — do not guess.

5. **Update the board.** Append to `PROJECT_STATE.md`: date, what advanced, new status per stage, and any
   new blockers. Keep `BACKLOG.md` current (mark done, add discovered follow-ups).

6. **Write the report.** Save `reports/standup-YYYY-MM-DD.md` and summarise:
   - **Done since last run** — with links to artifacts and what was verified.
   - **In progress / next** — what the next run will pick up.
   - **Needs you** — decisions or inputs required, each phrased as one clear question.
   - **Risks / flags** — anything uncertain or that failed a Gate check.

## Rules
- Trustworthy progress over volume: it is better to advance two stages correctly and verified than five
  unverified.
- Everything produced still passes the Gate before it is treated as done.
- If nothing can be advanced safely, say so plainly and list exactly what's needed to unblock.
