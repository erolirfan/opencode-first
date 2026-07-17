---
name: opencode-first
description: "Route implementation work-orders to GLM-5.2 lanes via the OpenCode CLI; Claude specs, orchestrates, reviews, verifies. Use when a task is mostly mechanical implementation, when you want to parallelize typing across independent pieces of work, or when you want a second model to draft code for Claude to review. Ships a `lane` wrapper that guarantees clean stdout/stderr, file output, a subagent-completion signal, and safe handling of messy input."
---

# opencode-first

> Claude thinks, plans, and verifies. GLM-5.2 types.

A division of labor: **Claude** specs the work, orchestrates the lanes, reviews the diffs, and verifies the result. **GLM-5.2** (running under the [OpenCode CLI](https://opencode.ai)) does the implementation.

You don't call `opencode run` directly. You call the **`lane`** wrapper this skill ships (`skills/opencode-first/bin/lane`). It turns `opencode run`'s raw behavior into four guarantees the orchestrator can rely on:

1. **Clean stream separation** — the model's reply goes to **stdout**; warnings, diagnostics, and the OpenCode banner go to **stderr**.
2. **Optional file output** — `--out FILE` writes the reply to a file (and nothing else to it).
3. **A completion signal (the "hook")** — every lane emits one JSON record (`lane.done` / `lane.error`) the orchestrator can wait on. There is no native callback in `opencode run`; the wrapper builds one from the JSON event stream.
4. **Encapsulated input** — the work-order travels via **stdin**, never a shell argument, so backticks, `$vars`, quotes, `;|&`, heredoc tokens, emoji, and newlines cannot break parsing. (This is what avoids the *exceeds complexity limits* failures.)

---

## Configure once

Confirm the exact `provider/model` string on your machine with `opencode models | grep glm`, then set it. The wrapper reads `$GLM_MODEL` as the default.

```bash
# Pick ONE — defaults to the Anthropic-compatible Coding Plan endpoint.
#   • Z.AI Coding Plan:   opencode auth login  →  "Z.AI Coding Plan"   →  zai-coding-plan/glm-5.2
#   • Direct Z.AI API:    opencode auth login  →  "Z.AI"               →  zai/glm-5.2
export GLM_MODEL="zai-coding-plan/glm-5.2"
```

Prerequisites: `opencode` **and** `jq` on `$PATH`, and the chosen provider authenticated (`opencode auth login`).

---

## The core move — dispatch a lane

Claude writes a **work-order** — a complete, self-contained instruction a coder could execute with no further context — then pipes it into a lane.

```bash
./skills/opencode-first/bin/lane --title "<lane-name>" < work-order.md
```

- **stdin** — the work-order. *Always feed it via stdin* (or `-- <text>`); never as a bare shell argument. Stdin bypasses shell quoting, which is how messy input stays safe (see *Encapsulation* below).
- `--title` — human label for the lane (shows up in `opencode session list`).
- **stdout** — the model's reply, followed by one JSON completion record on its own line.
- **stderr** — the OpenCode banner and any diagnostics.

A good work-order names the **goal**, the **files**, the **constraints**, and the **definition of done**. If Claude would need to ask a follow-up to execute it, it isn't finished — write it fully *before* dispatching.

---

## Streams, files, and the completion hook

This is the part that makes the wrapper worth using over raw `opencode run`.

### Stream separation

| Stream | Contents |
| ------ | -------- |
| **stdout** | The model's reply (text only), then the completion record. |
| **stderr** | The OpenCode banner (`> build · glm-5.2`), `lane:` diagnostics, errors. |

So `lane ... | head` gives you the reply; `lane ... 2>err.log` keeps the noise out of your pipe. On failure, stdout gets *only* the `lane.error` record — never a half-reply.

### Output to a file

```bash
lane --title "<lane-name>" --out reply.md < work-order.md
```

`reply.md` gets the model's reply and nothing else. In normal mode the reply is *also* printed to stdout (plus the record); use `--quiet` to suppress stdout's reply so only the record is printed.

### The completion hook (`--quiet`)

There's no native callback when an `opencode run` finishes. The wrapper synthesizes one: with `--quiet`, **stdout is exactly one JSON line** — the completion record. An orchestrator waits on that line to know the subagent is done.

```bash
# Quiet: stdout = ONLY the completion record. Reply goes to --out.
lane --title feat-auth --quiet --out auth.md < wo-auth.md
```

```json
{"type":"lane.done","status":"ok","session":"ses_...","model":"zai-coding-plan/glm-5.2","title":"feat-auth","exit":0,"tokens":8705,"cost":0,"out":"auth.md"}
```

On failure the record is `lane.error` and the exit code is non-zero:

```json
{"type":"lane.error","status":"error","session":"ses_...","model":"...","title":"feat-auth","exit":1,"tokens":null,"cost":null,"out":null}
```

**How the orchestrator uses it.** Dispatch lanes in the background, each writing its record to a marker file; poll the markers. When a marker appears, parse it with `jq`, read the `--out` file, review the diff. This is the "subagent shouts, orchestrator hears" pattern you asked for.

```bash
mkdir -p .lanes
# fan out independent work-orders in parallel
( lane --quiet --title feat-auth   --out .lanes/auth.md   < wo-auth.md   > .lanes/auth.record   2> .lanes/auth.err   ) &
( lane --quiet --title feat-models --out .lanes/models.md < wo-models.md > .lanes/models.record 2> .lanes/models.err  ) &
( lane --quiet --title feat-tests  --out .lanes/tests.md  < wo-tests.md  > .lanes/tests.record  2> .lanes/tests.err  ) &
wait
# each *.record is one JSON line; .type == "lane.done" means the subagent finished
for r in .lanes/*.record; do jq -r '"\(.title): \(.type) exit=\(.exit)"' "$r"; done
```

> Want a real push instead of poll? Add a one-line webhook fire to the end of each backgrounded lane:
> ```bash
> lane --quiet --out .lanes/x.md < wo.md > .lanes/x.record 2> .lanes/x.err \
>   && curl -sX POST "$HOOK_URL" -d @.lanes/x.record
> ```
> The record is already the payload.

---

## Encapsulation — why input goes through stdin

The work-order reaches `opencode run` as a **file on stdin**, never a quoted shell argument. That is the whole defense against the *exceeds complexity limits* breakage.

Why it matters: a positional argument like `"rename $x to y; echo done | tee log"` is re-parsed by the shell — `$x` expands, `;` chains, `|` pipes, backticks execute. Long work-orders with many metacharacters can hit argument-length / complexity limits or silently do the wrong thing. **Stdin never touches a shell parser.** The bytes go in, the bytes arrive intact.

This is verified to survive, byte-for-byte: backticks `` ` `` , `$((1+1))`, `"$VAR"`, single/double quotes, `; | &&`, `< << >>`, `[ ] { }`, `\n \t` backslashes, CJK `中文`, emoji `🚀`, tabs, and newlines.

**Rule of thumb:** pipe the work-order in. If you must inline a tiny one, use the `--` terminator: `lane --title t --quiet -- "say OK"`. Never `lane "some $tricky string"`.

If you have supporting material, attach it as a file rather than pasting it into the prompt:

```bash
lane --title feat-x --attach spec.pdf --attach seed.csv < work-order.md
```

---

## Lanes

Each `lane` dispatch starts a **new session** — call that a *lane*. The completion record carries its `session` id; **capture it** to continue the lane later. You can also list lanes:

```bash
opencode session list          # titles + ids for this directory
```

### Continue a lane

To iterate on a lane — fix what it produced, hand it a reviewer note — resume its session:

```bash
lane --session "<lane-id>" --out revised.md < follow-up.md     # continue a specific lane
lane --continue --out latest.md < follow-up.md                 # continue the most recent lane
lane --fork-from "<lane-id>" --out alt.md < experiment.md      # branch off without mutating
```

### Run lanes in parallel

Independent work-orders can run concurrently — see the fan-out block under *The completion hook*. Parallelism is the whole point: while GLM-5.2 types on three lanes, Claude reviews a fourth.

**Keep the lanes independent.** Don't dispatch two that touch the same files — they'll collide. Split along file/module boundaries, or run them in sequence.

---

## What Claude does vs. what GLM-5.2 does

| Claude (orchestrator)                       | GLM-5.2 (typist)                       |
| ------------------------------------------- | -------------------------------------- |
| Understands the request, decides the plan   | Implements the work-order as written   |
| Writes the work-order (goal/files/constraints/done) | Edits files, runs commands      |
| Breaks work into independent lanes          | Works one lane at a time               |
| Dispatches lanes via the `lane` wrapper     | Returns a diff / reply                 |
| **Waits on the `lane.done` record, reads the diff before accepting** | — |
| **Verifies** (reads result, runs tests)     | —                                      |
| Feeds reviewer notes back into the lane     | Iterates on the follow-up              |

Claude keeps the brain work. GLM-5.2 gets the keyboard.

---

## Rules

1. **Write the work-order before you dispatch.** Complete and self-contained — goal, files, constraints, definition of done.
2. **Feed the work-order via stdin.** Never as a bare shell argument — that's where messy input breaks. Use `-- <text>` only for tiny inlines.
3. **Wait on the completion record.** A lane is done when its `lane.done` record lands (or failed when `lane.error` lands with non-zero exit). Don't assume.
4. **Read the diff before you accept.** Never report a lane as done without reviewing what it produced. A lane that exits 0 can still be wrong.
5. **Verify, don't trust.** Read the changed files; run the tests / build / typecheck yourself. The lane produces code; *correctness* is Claude's call.
6. **Keep the lanes independent.** No two lanes touching the same files.
7. **Continue, don't restart.** If a lane's output needs iteration, resume it with `--session`. A fresh lane throws away its context.
8. **Don't pretend.** If a lane failed, wasn't dispatched, or you haven't reviewed its output, say so.

---

## Cheatsheet

```bash
export GLM_MODEL="zai-coding-plan/glm-5.2"     # set once; or zai/glm-5.2
LANE=./skills/opencode-first/bin/lane

# New lane — work-order on stdin
$LANE --title "<lane-name>" < work-order.md

# Reply to a file instead of stdout's body; quiet prints ONLY the record
$LANE --title "<lane-name>" --out reply.md --quiet < work-order.md

# Continue a specific lane
$LANE --session "<lane-id>" --out revised.md < follow-up.md

# Continue the most recent lane
$LANE --continue --out latest.md < follow-up.md

# Branch off a lane without mutating it
$LANE --fork-from "<lane-id>" --out alt.md < experiment.md

# Attach supporting files
$LANE --title "<lane-name>" --attach spec.pdf < work-order.md

# See your lanes
opencode session list

# Parallel fan-out + completion markers (the "subagent hook" pattern)
mkdir -p .lanes
for w in auth models tests; do
  ( $LANE --quiet --title "feat-$w" --out ".lanes/$w.md" < "wo-$w.md" \
      > ".lanes/$w.record" 2> ".lanes/$w.err" ) &
done
wait
for r in .lanes/*.record; do jq -r '"\(.title): \(.type) exit=\(.exit)"' "$r"; done
```

---

## `lane` reference

```
lane [--model M] [--title T] [--out FILE] [--quiet]
     [--continue | --session ID | --fork-from ID]
     [--attach FILE]... [--oc-arg ARG]... [-- <work-order>]
     [work-order on stdin]

  --model M        provider/model (default: $GLM_MODEL)
  --title T        human label for the lane
  --out FILE       write the model reply to FILE
  --quiet          stdout gets ONLY the completion record
  --continue       continue the most recent lane
  --session ID     continue a specific lane
  --fork-from ID   branch off a lane instead of mutating it
  --attach FILE    attach a file to the message (repeatable)
  --oc-arg ARG     forward an extra arg to `opencode run` (advanced)
```

Exit code: `0` on `lane.done`, non-zero on `lane.error`. Completion record fields: `type`, `status`, `session`, `model`, `title`, `exit`, `tokens`, `cost`, `out`.

---

*opencode-first* — Claude specs, orchestrates, reviews, verifies. GLM-5.2 types. The `lane` wrapper keeps the streams clean, the input safe, and tells you when each subagent is done.
