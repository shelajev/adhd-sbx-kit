# ADHD Docker Sandboxes Kit

A [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) [kit](https://docs.docker.com/ai/sandboxes/customize/kits/)
that installs the [**ADHD** skill](https://github.com/UditAkhourii/adhd) into your
sandbox so the agent can run **parallel divergent ideation**: spawn several isolated
reasoning branches under deliberately different cognitive frames (regulator, biology,
speedrunner, 10-year-old, $0-budget…), then run a separate critic pass that scores the
ideas, clusters them, prunes traps, and deepens the top survivors.

Use it for open-ended, high-stakes decisions where the first obvious answer is probably
wrong — architecture, API/SDK surface design, naming, strategy, and fuzzy bugs with no
known root cause. It deliberately does *not* fire for lookups, syntax, or anything with a
single canonical answer.

## What is ADHD, exactly? (agent vs. library vs. skill)

Good question — the upstream project ships in three shapes, and it helps to be precise:

| Shape | What it is | Needs an API key? |
|-------|------------|-------------------|
| **Skill** (`SKILL.md`) | A self-contained set of instructions that teach *your* agent the divergent→critic method. It drives the agent's **own** sub-agent / Task tool to fan out the branches. | **No** — it uses whatever model/agent runs the sandbox. |
| **CLI** (`adhd-agent`) | A standalone command (`adhd "..."`) that runs the whole orchestration itself against the Anthropic API. | Yes — `ANTHROPIC_API_KEY`. |
| **Library** (`adhd-agent`) | The same orchestration exposed as a TypeScript/JS `run()` function. | Yes — `ANTHROPIC_API_KEY`. |

**This kit installs the skill**, because the skill is the piece that is genuinely
agent-agnostic: it works with Claude Code, Codex, Gemini CLI, Cursor, and ~70 other
agents by using each one's own reasoning and sub-agent capabilities. No extra API key, no
model lock-in — you get ADHD on top of whatever agent (and whatever credentials) the
sandbox already runs. See [The CLI, if you want it](#the-cli-if-you-want-it) below for the
Anthropic-powered standalone path.

## Quick start

Run a sandbox with the kit attached (replace `.` with the workspace path you want, and
`claude` with whichever agent you use — `codex`, `gemini`, …):

```bash
sbx run --kit git+https://github.com/shelajev/adhd-sbx-kit.git claude .
```

That's it — no secrets to configure. Inside the sandbox the agent has the ADHD skill
installed globally. Try:

```
/adhd design a rate limiter that survives a leader election
```

or just ask the agent to *"run ADHD on <your problem>"*.

## Supported agents

The kit installs the skill for the agents most commonly shipped in Docker sandbox
templates — `claude-code`, `codex`, `gemini-cli`, `cursor`, `github-copilot`, and
`opencode` — using the [Vercel `skills` CLI](https://github.com/vercel-labs/skills)
(`npx skills add`), which knows the correct skills directory for each of ~70 agents.
Whichever of those agents your sandbox runs, the skill is already in place. If `npx` or
the npm registry isn't reachable, the kit falls back to fetching `SKILL.md` directly into
the standard `~/.claude`, `~/.codex`, and `~/.gemini` skill directories.

## Named sandbox

For a persistent sandbox you can re-attach to:

```bash
sbx create --name adhd-current \
  --kit git+https://github.com/shelajev/adhd-sbx-kit.git claude .

sbx run adhd-current
```

## How it works

`spec.yaml` declares a `mixin` kit that layers onto any agent:

**Install** (runs once at creation, as the agent user):

- `npx skills add UditAkhourii/adhd -g -y --copy -a claude-code codex gemini-cli cursor github-copilot opencode`
  — installs the skill globally for each common agent (`--copy` writes real files that
  survive restarts). Falls back to `curl`-ing `SKILL.md` into the standard skill dirs.

**Startup** (runs each boot, idempotent):

- Restores `SKILL.md` only if it has gone missing — cheap, no `npx`.

**Agent memory** (`agentContext`):

- Appends a short note to the running agent's memory file so it knows the skill exists and
  when to use it. Using `agentContext` (rather than hand-editing `CLAUDE.md`) keeps this
  agent-agnostic — the sandbox writes it to whatever memory file the active agent reads.

**Network policy** allows only npm (`registry.npmjs.org`) and GitHub
(`github.com`, `*.github.com`, `*.githubusercontent.com`) — enough to fetch the `skills`
CLI and the skill source, nothing else.

## The CLI, if you want it

If you'd rather run the standalone Anthropic-powered orchestrator inside the sandbox,
install it yourself and provide a key — this path is *not* enabled by the kit because it
requires an API key and pins you to Anthropic models, whereas the skill uses the agent you
already have:

```bash
npm install -g adhd-agent
export ANTHROPIC_API_KEY=...        # or wire it in as a sandbox secret
adhd "name this function" --frames 3 --ideas 8 --top 2
```

To supply the key without it ever entering the sandbox, store it as a secret on the host
and fork this kit to add an `ANTHROPIC_API_KEY` credential source + `proxyManaged` entry
(see the [kit docs](https://docs.docker.com/ai/sandboxes/customize/kits/) and the
`credentials`/`environment.proxyManaged` pattern used by other kits). Also add
`api.anthropic.com` to `network.allowedDomains`.

## Local clone

If you clone this repo, `run.sh` runs a named sandbox using the local kit path:

```bash
./run.sh adhd-current          # or any sandbox name
```

## Credits

The ADHD skill is by [Udit Akhouri](https://github.com/UditAkhourii/adhd) (MIT). This kit
just packages it for Docker Sandboxes.

## License

Apache 2.0. See [LICENSE](LICENSE).
