# opencode-first

A [Claude Code](https://claude.com/claude-code) skill that routes implementation work-orders to **GLM-5.2** via the [OpenCode CLI](https://opencode.ai) lanes — Claude specs, orchestrates, reviews, verifies. GLM-5.2 types.

> Claude thinks and verifies. GLM-5.2 types.

A port of [@boringmarketer](https://github.com/boringmarketer)'s [kimi-first](https://github.com/boringmarketer/kimi-first) (itself a port of [@steipete](https://github.com/steipete)'s [codex-first](https://github.com/steipete/agent-scripts)), retargeted from the Kimi Code CLI (`k3`) to the OpenCode CLI (`opencode`) running GLM-5.2 — plus a `lane` wrapper that makes the CLI safe to orchestrate.

## The idea

Division of labor. **Claude** is the orchestrator: it understands the request, decides the plan, writes a tight work-order, dispatches it as a "lane," then reviews the diff and verifies the result. **GLM-5.2** (under OpenCode) is the typist: it implements the work-order as written.

This shines when the work is mostly *mechanical implementation* — boilerplate, stubbing modules, repetitive migrations, drafting a feature whose shape is already clear. Claude keeps the brain work; GLM-5.2 gets the keyboard. Because each work-order is its own OpenCode session, independent ones can be fanned out across lanes (run sequentially — see below).

## Why a wrapper

Raw `opencode run` works, but orchestrating it reliably needs four things it doesn't give you out of the box. The first two are the real reasons the wrapper exists; the last two are convenience. The skill ships `skills/opencode-first/bin/lane` to provide them:

1. **Clean streams** — model reply on **stdout**; banner, warnings, diagnostics on **stderr**. (Raw `opencode run` interleaves them.)
2. **Input encapsulation** — the work-order travels via **stdin**, never a shell argument, so backticks, `$vars`, quotes, `;|&`, heredoc tokens, emoji, and newlines can't break parsing. This is what avoids the *exceeds complexity limits* failures on messy input.
3. **File output** — `--out FILE` writes the reply to a file (and nothing else to it).
4. **Completion record** — every lane emits one JSON record (`lane.done` / `lane.error`) on stdout carrying `session`, `exit`, `tokens`, and `cost`. In a sequential loop the loop itself drives sequencing; the record earns its keep as one-line structured metadata per lane.

## Prerequisites

- [Claude Code](https://claude.com/claude-code)
- The [OpenCode CLI](https://opencode.ai) installed and `opencode` on your `$PATH`
- `jq` on your `$PATH` (the `lane` wrapper uses it to parse the event stream)
- A Z.AI provider authenticated so OpenCode can reach GLM-5.2:

  ```bash
  opencode auth login
  # → "Z.AI Coding Plan"   (Anthropic-compatible endpoint → zai-coding-plan/glm-5.2)
  #   "Z.AI"               (direct Z.AI API            → zai/glm-5.2)
  ```

  Confirm the exact model string on your machine: `opencode models | grep glm`.

## Install

Copy the skill into Claude Code's skills directory:

```bash
git clone https://github.com/erolirfan/opencode-first
cp -r opencode-first/skills/opencode-first ~/.claude/skills/
```

Then set your model once:

```bash
export GLM_MODEL="zai-coding-plan/glm-5.2"   # or zai/glm-5.2
```

## Usage

In Claude Code, describe the work. The skill engages for implementation-heavy tasks: Claude writes a self-contained work-order and dispatches it as a lane via the wrapper.

```bash
LANE=~/.claude/skills/opencode-first/bin/lane

# Dispatch a fresh work-order as a new lane (work-order on stdin)
$LANE --title "<lane-name>" < work-order.md

# Reply to a file; --quiet prints ONLY the completion record on stdout
$LANE --title "<lane-name>" --out reply.md --quiet < work-order.md

# Continue a lane (hand it a reviewer note, ask it to iterate)
$LANE --session "<lane-id>" --out revised.md < follow-up.md

# See your lanes
opencode session list
```

Run independent lanes in sequence and wait on each lane's completion record — that's how Claude knows each subagent finished. (Run them **sequentially, not in parallel**: every lane writes to the same global SQLite DB at `~/.local/share/opencode/opencode.db`, and SQLite allows only one writer at a time — concurrent lanes fail with `database is locked`. A plain `for` loop, no `&`/`wait`.)

```bash
mkdir -p .lanes
for w in auth models tests; do
  $LANE --quiet --title "feat-$w" --out ".lanes/$w.md" < "wo-$w.md" \
      > ".lanes/$w.record" 2> ".lanes/$w.err"
done
for r in .lanes/*.record; do jq -r '"\(.title): \(.type) exit=\(.exit)"' "$r"; done
```

See [`skills/opencode-first/SKILL.md`](skills/opencode-first/SKILL.md) for the full division of labor, stream/record model, encapsulation notes, and rules.

## How it works

1. **Claude plans** and breaks the work into independent, self-contained work-orders.
2. **Claude dispatches** each work-order as a lane via the `lane` wrapper — work-order on stdin, targeting GLM-5.2.
3. **GLM-5.2 implements** the work-order. The wrapper streams the reply to stdout (or `--out`) and emits a `lane.done` / `lane.error` record.
4. **Claude reviews** the reply/diff and **verifies** it (reads the changes, runs tests/build).
5. **Claude iterates** by resuming the lane with `--session` until the work is right.

Claude never types the implementation. GLM-5.2 never decides the plan.

## Credits

Built by [Irfan Erol](https://github.com/erolirfan).

Heritage: a port of [@boringmarketer](https://github.com/boringmarketer)'s [kimi-first](https://github.com/boringmarketer/kimi-first), itself a port of [@steipete](https://github.com/steipete)'s [codex-first](https://github.com/steipete/agent-scripts). The orchestrator/typist split comes from that lineage.

## License

[MIT](LICENSE)
