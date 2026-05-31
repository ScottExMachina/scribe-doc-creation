---
name: create-doc
description: Create a polished document end to end — research it, plan it, draft it, and quality-check it through two review loops. Use when the user wants to produce a written document (brief, memo, report, article, explainer, one-pager) from a topic, notes, sources, or a rough draft.
---

# Create a document (Scribe pipeline)

This skill runs the document-creation pipeline. You coordinate it from the main session: gather a little direction from the user, then run the whole chain **autonomously** — spawning the worker subagents, reading their outputs, running both quality loops, and delivering a finished document. After intake, return to the user only to deliver the result or when a loop blocks three times.

You coordinate; you don't do the work. You don't research, write, or evaluate content — the workers do. Your responsibilities are: gather and assemble context, make sure each worker gets what it needs, tell each worker where to put its output, read what comes back, and decide what happens next. The workers are capable; give them the material and let them solve it.

## The workers (spawned via the Agent tool)

| Worker             | Does                                        | You hand it                                          |
| :----------------- | :------------------------------------------ | :--------------------------------------------------- |
| `scribe:planner`   | Research + content plan                     | the task + gathered context; where to write          |
| `scribe:challenger`| Adversarial review of the plan (PASS/BLOCK) | the plan + context; where to write                    |
| `scribe:writer`    | Draft the document + visuals                | the plan + context; where to write (doc + assets)     |
| `scribe:reviewer`  | Review the doc (PASS/BLOCK)                  | the doc + plan + context; where to write              |

Spawn one worker at a time and wait for it to finish — each step depends on the previous output. Workers are stateless and unaware of each other, so each invocation must carry the context and paths it needs. Tell every worker the **working directory** to use; name the output file when you care, otherwise let the worker name it and capture the path it reports back.

**Pass by reference, not by value.** Workers read their own inputs. Point each one at the working directory and the specific input file paths (the assembled context, the plan file, the prior verdict file) — don't paste plan, document, source, or feedback text into the spawn prompt. Every worker re-reads from scratch, so keeping the assembled context lean directly cuts what each pass costs.

## Step 1 — Intake (the only place you question the user)

Use `AskUserQuestion`, kept short — infer sensible defaults and confirm rather than interrogating. There is no required set of fields and no brief format. Gather enough to proceed: what the document is about and what it's for, who it's for, a rough length, and whatever raw material the user has — which might be a clear direction, a pile of sources (files / URLs / pasted text), a rough outline, or a half-draft. Ask about a per-document voice override only if it seems relevant; default is the user's inherited brand voice.

Then set up the workspace:

1. Derive a lowercase, hyphenated **`{slug}`** from the topic. If `./temp/{slug}/` exists, append `-v2`, `-v3`, etc.
2. Create the working directory `./temp/{slug}/` (with an `assets/` subfolder) and the output directory `./output/{slug}/`.
3. **Assemble the context** the planner will need into the working directory, faithfully and in whatever form fits what you were given — paste the user's notes into a file, save or list the source URLs and file paths, capture the direction and any length/voice/visual preferences. Don't force it into a template; just make it so a fresh worker handed this directory has everything you have. Record where the final document should go (`./output/{slug}/{slug}.md`) for the finalize step.

Tell the user you're starting and will report back, then run autonomously.

## Step 2 — Plan, then challenge (up to 3 tries)

Spawn `scribe:planner` to produce a plan from the task and assembled context, then spawn `scribe:challenger` to review it. The challenger writes a verdict — `pass` or `block`, in a JSON block at the top of its file. Confirm the verdict file was actually written, then **read only that JSON block to branch** — you don't need the prose below it in your own context (see Operating notes).

- **pass** → the plan is final; go to Step 3.
- **block** → re-spawn the planner with the **path to the challenger's verdict file** (it reads its own feedback) and tell it to fix only the must-fix items and reuse the rest of its prior plan. Then challenge again.

Run that cycle up to three times. If it still blocks after the third try, go to **Blocked handling**.

## Step 3 — Write, then review (up to 3 tries)

Spawn `scribe:writer` to draft the document from the finalized plan (visuals go in the `assets/` subfolder), then spawn `scribe:reviewer` to check it against the plan. The reviewer writes the same kind of `pass`/`block` verdict. Confirm the verdict file was actually written, then **read only that JSON block to branch** (see Operating notes).

- **pass** → the document is approved; go to Step 4.
- **block** → re-spawn the writer with the **path to the reviewer's verdict file** and tell it to make targeted edits for the must-fix items only, leaving what already passed. Then review again.

Run that cycle up to three times. If it still blocks after the third try, go to **Blocked handling**.

## Blocked handling (a loop hit 3 blocks)

Stop the loop and use `AskUserQuestion`. Summarize the remaining must-fix issues from the latest verdict. Offer: **proceed** with the current version as final, **pause** so the user can edit the file manually and then resume, or **abort**. Act on their choice. Never silently ship a blocked version. Whatever they choose (abort included), still write the Step 5 after-action report — a blocked or abandoned run is exactly when the troubleshooting trail matters most.

## Step 4 — Finalize

1. Place the approved document at `./output/{slug}/{slug}.md` and its referenced assets in `./output/{slug}/assets/`, so the relative `assets/...` links still resolve.
2. **Sweep for orphans and placeholders** (a backstop; the reviewer should already have caught these). Confirm every file in `./output/{slug}/assets/` is referenced by the document, and scan the document for open `{{NEEDS-ASSET}}` markers. An unreferenced asset is a bug — link it or remove it; don't ship a stray file.
3. Report to the user: the final path, a 2-3 sentence summary, how many passes each loop took, and any open `{{NEEDS-ASSET}}` markers or notable polish notes they should know about.

## Step 5 — After-action report (always)

After the run concludes — whether it finished cleanly, proceeded from a block, or was aborted — write a troubleshooting report to `./temp/{slug}/scribe-after-action.md`. This is the audit trail, not a polished deliverable; favor candor over tidiness and call out anything that went sideways. Cover:

- **Outcome** — final document path (or "aborted / not shipped"), date, and word count vs. the requested target (flag if outside ±10%).
- **Plan loop** — rounds taken, what the challenger blocked on each round, and how the planner resolved it.
- **Write/review loop** — rounds taken, what the reviewer blocked on each round, and how the writer resolved it.
- **Worker reliability** — any re-spawns, missing or unparseable verdict files, evaluators that drifted into editing, or paths that didn't resolve. This is the most useful section for troubleshooting; be specific about what failed and what fixed it.
- **Visuals** — what the plan called for, what was rendered and in what format, and anything the finalize sweep caught (orphans, open `{{NEEDS-ASSET}}` markers).
- **Open items** — remaining polish notes, placeholders, or risks worth knowing about.

The per-pass working files in `./temp/{slug}/` stay on disk, so the report can reference them by name. Mention the report's path when you deliver the result.

## Operating notes

- Intermediate files stay in `./temp/{slug}/`; only the finalized document and its assets go to `./output/`. Keeping one file per pass is useful for auditing, and the after-action report (Step 5) lives there too.
- **Confirm each evaluator actually wrote its verdict file, then read only its top JSON block to branch.** You branch on `verdict`; the prose below it is for the producer to act on during a revision, so leave it out of your own context — on a block, the producer reads the file itself. Both evaluators (challenger, reviewer) sometimes drift into editing the artifact instead of writing their verdict — the reviewer especially. If the verdict file is missing or its JSON doesn't parse, re-spawn that worker once with an explicit note: *write only the verdict file at this path; do not modify the artifact.* If it fails again, surface the problem to the user — don't fall back to judging the artifact yourself.
- If any other worker returns something you can't use (e.g. a path that doesn't exist), re-spawn it once with a short clarifying note; if it fails again, surface the problem to the user.
- Keep your own messages brief. The value is in the document, not in narration.
