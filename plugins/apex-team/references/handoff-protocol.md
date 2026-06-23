# APEX Team — Hand-off Protocol

Every agent ends its turn by emitting a **Hand-off Packet** in this exact shape. This is what
makes the daisy-chain work: the next agent (or the Coordinator) reads the packet and continues
without losing context. Keep it tight — facts, not prose.

```
=== HAND-OFF PACKET ===
From:        <agent name>
Task ID:     <id from the backlog/board>
Objective:   <one line: what this stage was meant to achieve>

Done:        <bulleted: what was actually produced this turn>
Artifacts:   <file paths / links to what was created or changed>

Verified:    <claims confirmed, each with [VERIFIED] + source + date>
Open/Unsure: <claims still [UNVERIFIED]/[ASSUMPTION], and why>
Risks:       <anything that could be wrong, legal/security/quality concerns>

Next agent:  <which role should act next, and why>
Next action: <the single most important thing the next agent must do>
Blockers:    <anything needed from the user before continuing; "none" if clear>
=== END PACKET ===
```

## Rules
- The **Coordinator** routes the packet to the named next agent, or back to a specialist if a
  Gate check failed.
- A packet with anything in **Open/Unsure** cannot reach the user until those items are resolved,
  verified, or explicitly accepted by the user as assumptions.
- The **Project Manager** keeps the master thread: it appends each packet's summary line to
  `PROJECT_STATE.md` so progress survives across sessions and the daily run can pick up.
- If an agent cannot complete its stage, it still emits a packet with `Blockers:` filled in and
  routes to **project-manager** for a decision.
