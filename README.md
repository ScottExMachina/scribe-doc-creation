# Scribe

An orchestrated document-creation pipeline for Claude Code. A single skill (`/scribe:create-doc`) turns a topic and some sources into a researched, argument-checked, humanized markdown document — running two quality-control loops on its own and only coming back to you to deliver the result (or if it gets stuck).

```
/scribe:create-doc  (runs in your session)
   │  asks a few intake questions, assembles context
   ▼
Planner ⇄ Challenger      (research + outline, adversarially checked; up to 3 passes)
   ▼
Writer ⇄ Reviewer         (draft + visuals, checked vs. plan & voice; up to 3 passes)
   ▼
Final document → ./output/{slug}/{slug}.md
```

## How it's built

- **The orchestrator is a skill (`/scribe:create-doc`) that runs in your session.** The main session can spawn subagents and ask you questions — a worker subagent can't — so the skill is what drives the chain. After intake it runs autonomously.
- **The four workers are encapsulated subagents.** Each acts only on what the orchestrator hands it — context plus where to write. They don't know about each other or about you, and they adapt to whatever input they get (no fixed brief format).
- **One thin convention drives the loops.** The two evaluators begin their output with a self-describing JSON verdict block (`pass`/`block` plus the must-fix issues); the orchestrator reads it and loops the producer up to 3 times, then asks you what to do if it still blocks.
- **It inherits your setup; it hardcodes nothing.** Brand voice, knowledge bases, humanization, and working preferences come from whatever the running user has configured. Drop the plugin into anyone's environment and it adapts.

Orchestration is the **`/scribe:create-doc` skill**, which runs in your session and drives four worker subagents:

| Agent       | Model  | Role                                                      |
| :---------- | :----- | :-------------------------------------------------------- |
| planner     | Opus   | Research + content plan (outline, arguments, sources)    |
| challenger  | Sonnet | Adversarial review of the plan                           |
| writer      | Sonnet | Draft the document + visuals, in your voice, humanized and original |
| reviewer    | Sonnet | Check the doc against plan, voice, AI-tells, and originality         |

## Layout

```
doc-creation/
├── scribe/                          ← the plugin
│   ├── .claude-plugin/plugin.json
│   ├── skills/create-doc/SKILL.md   ← the orchestrator (run as /scribe:create-doc)
│   └── agents/                      ← the 4 worker subagents
├── docs/                            ← design notes (not part of the plugin)
└── README.md
```

The plugin is the `scribe/` directory. `docs/` and this README sit outside it, so they're never shipped or loaded as part of the plugin.

## Use

Load the plugin for the session, from whatever directory you want the document to land in:

```bash
claude --plugin-dir /Users/scott/doc-creation/scribe
```

Then run the skill — or just ask for a document and it triggers on its own:

```
/scribe:create-doc
```

`--plugin-dir` loads the plugin straight from the folder for that session — no install step and nothing copied to a cache, so edits to the plugin take effect on the next launch. Outputs go to the session's working directory (see below).

The skill asks a few questions, assembles context, and runs the pipeline to completion. To make it hands-off, start in a permissive mode (e.g. `acceptEdits`) so worker spawns and writes don't prompt; it still pauses for the intake questions and a 3-strike block.

Validate the plugin manifest any time:

```bash
claude plugin validate ./scribe --strict
```

## Install via the marketplace

This repo doubles as a Claude Code marketplace — `.claude-plugin/marketplace.json` at the root lists the `scribe` plugin (source `./scribe`). Installing it this way makes Scribe always-on across sessions, with no `--plugin-dir` flag.

From a local clone (run from the repo root):

```bash
claude plugin marketplace add .
claude plugin install scribe@scribe-marketplace
```

Or straight from GitHub:

```bash
claude plugin marketplace add ScottExMachina/scribe-doc-creation
claude plugin install scribe@scribe-marketplace
```

`--plugin-dir` (above) stays the quickest path for local development — edits take effect on the next launch with nothing installed or cached. The marketplace is for running Scribe as a managed, always-on plugin.

Validate the marketplace manifest any time:

```bash
claude plugin validate . --strict
```

## Where files go

```
./temp/{slug}/               ← working files (one file per pass; names are illustrative)
   (assembled context)       ← whatever was gathered at intake: notes, sources, direction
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

## Design and contracts

- [docs/plan.md](docs/plan.md) — the design rationale and architecture.
- [docs/evaluation-and-loops.md](docs/evaluation-and-loops.md) — the verdict header the evaluators emit and the loop rule the orchestrator follows.

## Testing it

- **Per-agent:** hand the planner a small context and explicit paths via `@agent-scribe:planner`; feed the plan to `@agent-scribe:challenger`; and so on. Confirm each output matches its role (and that an evaluator's file starts with a self-describing JSON verdict).
- **Loops:** give the planner a deliberately weak topic and confirm the challenger blocks it, the plan is revised, and a clean pass ends the loop.
- **Full run:** `claude --plugin-dir /Users/scott/doc-creation/scribe`, then `/scribe:create-doc` on a small real topic; confirm the chain produces `plan → feedback → doc → review` in `tmp/` and a finished doc with working visual links in `./output/{slug}/`.

## Not included yet

- Rendering to `.docx`/`.pdf`/`.pptx` (output stays markdown; convert downstream).
- A bundled renderer — visuals render with whatever diagramming/image skills your environment provides (the writer renders in whatever form fits: diagram-as-code, tables, or rendered images, never prose), so capability tracks your setup rather than shipping with the plugin.
- Status-message hooks (the orchestrator reports inline instead).
