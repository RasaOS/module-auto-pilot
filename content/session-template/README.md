---
id: {{AP_ID}}
slug: {{RUN_SLUG}}
target: "{{TARGET}}"
status: chartered
turn_budget: {{TURN_BUDGET}}
turns_spent: 0
outcome: —
opened: {{TODAY}}
updated: {{TODAY}}
---

# {{AP_ID}} — {{RUN_SLUG}}

## Charter

**Target session:** {{TARGET}}
**Objective:** {{OBJECTIVE}}

**Success criteria** (checkable; the run concludes `objective-met` only when
every box is evidenced in the transcript):

{{SUCCESS_CRITERIA}}

**Turn budget:** {{TURN_BUDGET}} exchanges — a hard ceiling. Extension is a
user decision, recorded below as a dated amendment.

**Pre-authorized actions:** none. (Anything irreversible or outward-facing
that the piloted session proposes → escalate, per
`.claude/auto-pilot-rules.md` §5. List explicit, specific pre-authorizations
here if the user grants them at charter time.)

**Transport:** (how this run exchanges messages with the target session —
kernel session API / agent bridge / manual relay. State it plainly.)

## Amendments

*None. (Only the user amends a charter; each amendment is dated and quotes
the user's grant.)*

## Files

| File | What it is |
|---|---|
| `transcript.md` | Every prompt + reply, verbatim, append-only. |
| `progress.md` | Per-turn assessment ledger, append-only. |
| `outcome.md` | The terminal report + staged handoff (written at conclusion). |
