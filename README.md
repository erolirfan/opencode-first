# opencode-first

A [Claude Code](https://claude.com/claude-code) skill that routes implementation work-orders to **GLM-5.2** via the [OpenCode CLI](https://opencode.ai) lanes — Claude specs, orchestrates, reviews, verifies. GLM-5.2 types.

> Claude thinks and verifies. GLM-5.2 types.

A port of [@boringmarketer](https://github.com/boringmarketer)'s [kimi-first](https://github.com/boringmarketer/kimi-first) (which is itself a port of [@steipete](https://github.com/steipete)'s [codex-first](https://github.com/steipete/agent-scripts)), retargeted from the Kimi Code CLI (`k3`) to the OpenCode CLI (`opencode`) running GLM-5.2.

## The idea

Division of labor. **Claude** is the orchestrator: it understands the request, decides the plan, writes a tight work-order, dispatches it as a "lane," then reviews the diff and verifies the result. **GLM-5.2** (under OpenCode) is the typist: it implements the work-order as written.

This shines when the work is mostly *mechanical implementation* — boilerplate, stubbing modules, repetitive migrations, drafting a feature whose shape is already clear. Claude keeps the brain work; GLM-5.2 gets the keyboard. Because each work-order is its own OpenCode session, independent ones run in parallel.

## Prerequisites

- [Claude Code](https://claude.com/claude-code)
- The [OpenCode CLI](https://opencode.ai) installed and `opencode` on your `$PATH`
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

Then set your model once (see the top of the skill):

```bash
GLM_MODEL="zai-coding-plan/glm-5.2"   # or zai/glm-5.2
```

## Usage

In Claude Code, describe the work. The skill engages for implementation-heavy tasks: Claude writes a self-contained work-order and dispatches it as a lane.

```bash
# Dispatch a fresh work-order as a new lane
opencode run --auto -m "$GLM_MODEL" --title "<lane-name>" "<work-order>"

# Continue that lane (hand it a reviewer note, ask it to iterate)
opencode run --auto -m "$GLM_MODEL" --session "<lane-id>" "<follow-up>"

# Continue the most recent lane
opencode run --auto -m "$GLM_MODEL" -c "<follow-up>"

# See your lanes
opencode session list
```

Run independent lanes concurrently (`&` or a tool batch) to parallelize the typing; Claude reviews each diff as it lands.

See [`skills/opencode-first/SKILL.md`](skills/opencode-first/SKILL.md) for the full division of labor, lane model, and rules.

## How it works

1. **Claude plans** and breaks the work into independent, self-contained work-orders.
2. **Claude dispatches** each work-order as an OpenCode lane targeting GLM-5.2 — `opencode run --auto -m "$GLM_MODEL"`.
3. **GLM-5.2 implements** the work-order and returns a diff.
4. **Claude reviews** the diff and **verifies** it (reads the changes, runs tests/build).
5. **Claude iterates** by resuming the lane with `--session` until the work is right.

Claude never types the implementation. GLM-5.2 never decides the plan.

## Credits

Built by [Irfan Erol](https://github.com/erolirfan).

Heritage: a port of [@boringmarketer](https://github.com/boringmarketer)'s [kimi-first](https://github.com/boringmarketer/kimi-first), itself a port of [@steipete](https://github.com/steipete)'s [codex-first](https://github.com/steipete/agent-scripts). The orchestrator/typist split comes from that lineage.

## License

[MIT](LICENSE)
