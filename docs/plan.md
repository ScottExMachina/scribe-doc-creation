# Orchestrated Document-Creation Pipeline (Claude Code Plugin)

## Context

Scott wants a repeatable, high-quality document-generation pipeline driven by a set of specialized agents working in sequence with two quality-control loops: **Orchestrator → Planner ⇄ Challenger → Writer ⇄ Reviewer → final doc**.

The goal is to turn a topic plus some sources into a finished, humanized markdown document (with linked diagrams/visuals) that has been argument-checked and style-checked before it lands. The work is packaged as a **Claude Code plugin** named `scribe`, run locally via `--plugin-dir` (no marketplace).

This design maps onto Anthropic's documented agent patterns: **prompt chaining** (Planner → Writer) with two **evaluator-optimizer loops** (Planner ⇄ Challenger, Writer ⇄ Reviewer) and gates between phases.

## The one rule that shapes the orchestrator

In Claude Code, a subagent cannot spawn other subagents, and only the main session has `AskUserQuestion`. So orchestration — spawning the workers and questioning the user — has to happen in the main session, not inside a worker.

The orchestrator is therefore a **skill** (`scribe/skills/create-doc/SKILL.md`), invoked as `/scribe:create-doc`. Its instructions run in your main session, which can spawn the worker subagents and ask you questions. It gathers a little direction, then runs the entire chain autonomously — spawning the workers, reading their outputs, running both loops, and returning to you only to deliver the result or when a loop blocks three times.

(An agent run as the main session via `claude --agent` would also work, but a skill is simpler to invoke — a slash command in your normal session, no relaunch — and can trigger from natural language.)

## Design principles

These emerged while building and are the spine of the implementation:

- **Single-use, encapsulated workers.** Each worker acts only on what it's given. It does not know about the other agents, the orchestrator, or the user. Worker prompts contain **no references to each other or to a caller** — they describe the worker's own role, what it might receive, what to produce, and where to write (or a default if unspecified). The orchestrator alone knows the cast and wires them together.
- **Flexible inputs, no fixed brief.** There is no brief schema. The orchestrator assembles whatever the user provided — a direction, a pile of sources, a rough outline, a half-draft — into the working directory, and the capable workers adapt. We describe what a worker *might* get, never a rigid format it must expect.
- **Orchestrator owns paths; workers fall back to sensible defaults.** The orchestrator tells each worker the working directory and names files when it cares; otherwise a worker picks a clear name and states the path it used.
- **One thin convention drives the loops.** The two evaluators begin their output with a self-describing JSON verdict block (`pass`/`block` plus must-fix issues). It's legible without a schema; the orchestrator branches on `verdict`. See [evaluation-and-loops.md](evaluation-and-loops.md).
- **Inherit the environment; hardcode nothing.** Custom subagents load the user's memory hierarchy and registered skills. Brand voice, knowledge bases, humanization, and preferences come from whatever the running user has configured. The plugin ships generic prompts that defer to that context, so it works for any user — not just Scott's.
- **Visuals: generic capability, inherited taste.** The pipeline asks the writer to *render* the visuals the plan calls for — in whatever form fits (diagram-as-code like Mermaid, a markdown table, or a real rendered image via whatever skill the environment provides), never as prose. Markdown tables and Mermaid are always-available baselines; `{{NEEDS-ASSET}}` is the fallback when nothing can render. Format taste (preferred tools, palette) is inherited from the user's environment, not hardcoded — the plugin names no specific renderer. The planner emits a visual list; the writer accounts for every entry (inline / linked / placeholder); the reviewer reconciles that list against the document and the assets directory so nothing is orphaned or silently dropped. Format conversion to `.docx`/`.pdf`/`.pptx` stays a downstream add.

## Architecture

```
doc-creation/                        ← repo root (doubles as a marketplace)
├── .claude-plugin/
│   └── marketplace.json             ← marketplace manifest (lists the scribe plugin, source ./scribe)
├── scribe/                          ← the plugin (point --plugin-dir here)
│   ├── .claude-plugin/
│   │   └── plugin.json              ← manifest (name: scribe)
│   ├── skills/
│   │   └── create-doc/SKILL.md      ← orchestrator (run as /scribe:create-doc)
│   └── agents/
│       ├── planner.md               ← Opus  — research + content plan
│       ├── challenger.md            ← Sonnet — adversarial review of the plan
│       ├── writer.md                ← Sonnet — draft the document + visuals
│       └── reviewer.md              ← Sonnet — check doc vs. plan, voice, AI-tells
├── docs/                            ← design notes (outside the plugin)
│   ├── plan.md                      ← this document
│   └── evaluation-and-loops.md      ← the verdict header + loop rule
└── README.md                        ← outside the plugin
```

The repo root holds `.claude-plugin/marketplace.json`, a marketplace manifest that lists the `scribe` plugin (source `./scribe`). So the plugin can be installed as a managed, always-on plugin (`claude plugin marketplace add` then `claude plugin install scribe@scribe-marketplace`) or still loaded directly with `--plugin-dir` for local development. `docs/` and `README.md` live at the repo root, outside the `scribe/` plugin directory, so they aren't shipped or loaded as part of the plugin.

Runtime working files (created per run, not part of the plugin):

```
./temp/{slug}/               ← working files (one file per pass; names are illustrative)
   (assembled context)       ← whatever was gathered at intake
   {slug}-plan-*.md          ← planner output
   {slug}-feedback-*.md      ← challenger output (starts with a JSON verdict block)
   {slug}-doc-*.md           ← writer output
   {slug}-review-*.md        ← reviewer output (starts with a JSON verdict block)
   scribe-after-action.md    ← troubleshooting report written when the run concludes
   assets/                   ← diagrams/visuals
./output/{slug}/
   {slug}.md                 ← final approved document
   assets/                   ← final visuals, linked from the doc
```

## Models

Planner = Opus, Challenger = Sonnet, Writer = Sonnet, Reviewer = Sonnet. The planner does open-ended research and argument construction, where Opus earns its cost; the challenger is a rubric-driven evaluator of an already-structured plan, which Sonnet handles well at a fraction of the cost (and it runs up to 3× per loop). Orchestration is the create-doc skill, which runs in your session on whatever model that session uses (it can't pin its own model — the one tradeoff of a skill over a main-session agent).

## Operating model & concurrency

- You invoke the skill in a session, and that session runs the pipeline. You can run other Claude Code sessions in the same folder at the same time — Claude Code allows concurrent sessions, each with its own context.
- No collisions by design: the pipeline only writes under `./temp/{slug}/` and `./output/{slug}/` (namespaced per document). For hard isolation you could launch in a git worktree, but it isn't needed.
- For near hands-off runs, start the session in a permissive mode (`acceptEdits` or auto) so worker spawns and writes don't prompt; it still pauses for intake questions and a 3-strike block.

## Verification

- **Per-agent:** hand a worker a small context and explicit paths via `@agent-scribe:planner` (etc.) and confirm each output matches its role, and that an evaluator's file starts with a self-describing JSON verdict.
- **Loops:** give the planner a deliberately weak topic; confirm the challenger blocks, the plan is revised, and a clean pass ends the loop. Confirm the 3-strike path asks the user.
- **Full run:** `claude --plugin-dir /Users/scott/doc-creation/scribe`, then `/scribe:create-doc` on a small real topic; confirm `plan → feedback → doc → review` appear in `tmp/` and a finished doc with working visual links lands in `./output/{slug}/`.
- **Spawn check:** confirm the skill (running in your main session) can actually spawn the four workers — spawning works from the main session, not from inside a subagent.

## Open / deferred (not in MVP)

- Rendering to `.docx`/`.pdf`/`.pptx` (output stays markdown; convert downstream).
- Bundling a renderer in the plugin (kept environment-inherited by design — visuals render with whatever skills the running environment provides).
- Optional `SubagentStop` handoff hooks for status messaging (the orchestrator reports inline).
