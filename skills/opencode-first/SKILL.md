---
name: opencode-first
description: "Route implementation work-orders to GLM-5.2 lanes via the OpenCode CLI; Claude specs, orchestrates, reviews, verifies. Use when a task is mostly mechanical implementation, when you want to parallelize typing across independent pieces of work, or when you want a second model to draft code for Claude to review."
---

# opencode-first

> Claude thinks, plans, and verifies. GLM-5.2 types.

A division of labor: **Claude** specs the work, orchestrates the lanes, reviews the diffs, and verifies the result. **GLM-5.2** (running under the [OpenCode CLI](https://opencode.ai)) does the implementation.

Use this whenever a task is mostly *mechanical implementation* — writing boilerplate, stubbing out modules, migrating repetitive patterns, drafting a feature whose shape you already know. Claude writes a tight, self-contained work-order, hands it to a GLM-5.2 lane, and then reviews what comes back.

You dispatch lanes with the `opencode` CLI. Claude never types the implementation; GLM-5.2 never decides the plan.

---

## Configure once

Confirm the exact `provider/model` string on your machine with `opencode models | grep glm`, then set it here. Both endpoints below are known to exist; the **Coding Plan** one is the Anthropic-compatible endpoint.

```bash
# Pick ONE — defaults to the Anthropic-compatible Coding Plan endpoint.
#   • Z.AI Coding Plan:   opencode auth login  →  "Z.AI Coding Plan"   →  zai-coding-plan/glm-5.2
#   • Direct Z.AI API:    opencode auth login  →  "Z.AI"               →  zai/glm-5.2
GLM_MODEL="zai-coding-plan/glm-5.2"
```

Every command in this skill uses `"$GLM_MODEL"` rather than a hardcoded value. Change it in one place.

Prerequisites: `opencode` on `$PATH`, and the chosen provider authenticated (`opencode auth login`).

---

## The core move

Claude writes a **work-order** — a complete, self-contained instruction a coder could execute with no further context — then dispatches it as a lane.

```bash
opencode run --auto -m "$GLM_MODEL" --title "<lane-name>" "<work-order>"
```

- `run` — headless, non-interactive. Returns when the lane finishes.
- `--auto` — auto-approve OpenCode's permission prompts for this lane (there is **no** `--yolo`). The original session's `permission.deny` rules still apply. Use only for lanes whose effects you intend.
- `-m "$GLM_MODEL"` — force GLM-5.2 for this lane regardless of the global default.
- `--title "<lane-name>"` — human-readable label for the lane (shows up in `opencode session list`).
- `"<work-order>"` — the instruction, quoted. This is positional.

### A work-order is not a vibe

A good work-order names: the **goal**, the **files**, the **constraints**, and the **definition of done**. If Claude would need to ask a follow-up question to execute it, the work-order isn't done. Write it fully *before* dispatching. A lane with an ambiguous order wastes a round-trip.

---

## Lanes

Each `opencode run` starts a **new session** — call that a *lane*. OpenCode prints the session id; **capture it** (it's how you continue the lane). You can also find lanes later:

```bash
opencode session list          # see lanes (titles + ids) for this directory
```

### Continue a lane

To follow up on a lane in place — fix what it produced, ask it to iterate, hand it a reviewer note — resume that session:

```bash
opencode run --auto -m "$GLM_MODEL" --session "<lane-id>" "<follow-up>"
```

- `--session "<lane-id>"` — continue a *specific* lane (the usual case).
- `-c` / `--continue` — shorthand to continue the **most recent** lane. Use it when you know which one is newest.
- `--fork` — with `--session` or `--continue`, branch instead of mutating the original. Use it to explore an alternative without losing the lane's current state.

### Run lanes in parallel

Independent work-orders can run concurrently. Dispatch several `opencode run ... &` invocations in one tool batch (or background them), then collect their session ids and review each diff. Parallelism is the whole point: while GLM-5.2 types on three lanes at once, Claude is reviewing a fourth.

### Machine-parseable output (optional)

For lanes where Claude needs to read structured output (e.g. to extract the session id programmatically or inspect events), use JSON mode:

```bash
opencode run --auto -m "$GLM_MODEL" --format json "<work-order>"
```

---

## What Claude does vs. what GLM-5.2 does

| Claude (orchestrator)                       | GLM-5.2 (typist)                       |
| ------------------------------------------- | -------------------------------------- |
| Understands the request, decides the plan   | Implements the work-order as written   |
| Writes the work-order (goal/files/constraints/done) | Edits files, runs commands      |
| Breaks work into independent lanes          | Works one lane at a time               |
| Dispatches lanes, captures session ids      | Returns a diff / result                |
| **Reviews the diff before accepting**       | —                                      |
| **Verifies** (reads result, runs tests)     | —                                      |
| Feeds reviewer notes back into the lane     | Iterates on the follow-up              |

Claude keeps the brain work. GLM-5.2 gets the keyboard.

---

## Rules

1. **Write the work-order before you dispatch.** Complete and self-contained — goal, files, constraints, definition of done. No ambiguity for the lane to guess at.
2. **Read the diff before you accept.** Never report a lane as done without reviewing what it produced. A lane that exits 0 can still be wrong.
3. **Verify, don't trust.** Read the changed files; run the tests / build / typecheck yourself. The lane's job is to produce code; *correctness* is Claude's call.
4. **Keep the lanes independent.** Don't dispatch two lanes that touch the same files — they'll collide. Split work along file/module boundaries, or run them in sequence.
5. **Continue, don't restart.** If a lane's output needs iteration, resume it with `--session`. Starting a fresh lane throws away its context.
6. **Don't pretend.** If a lane failed, wasn't dispatched, or you haven't reviewed its output, say so. Don't claim work that GLM-5.2 never did.

---

## Cheatsheet

```bash
GLM_MODEL="zai-coding-plan/glm-5.2"   # or zai/glm-5.2 — set once

# New lane — dispatch a fresh work-order
opencode run --auto -m "$GLM_MODEL" --title "<lane-name>" "<work-order>"

# Continue a specific lane
opencode run --auto -m "$GLM_MODEL" --session "<lane-id>" "<follow-up>"

# Continue the most recent lane
opencode run --auto -m "$GLM_MODEL" -c "<follow-up>"

# Branch off a lane without mutating it
opencode run --auto -m "$GLM_MODEL" --session "<lane-id>" --fork "<experiment>"

# See your lanes
opencode session list

# Structured output (extract session id / inspect events)
opencode run --auto -m "$GLM_MODEL" --format json "<work-order>"
```

---

*opencode-first* — Claude specs, orchestrates, reviews, verifies. GLM-5.2 types.
