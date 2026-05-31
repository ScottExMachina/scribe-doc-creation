# Evaluation and loops

Scribe runs two evaluator-optimizer loops: Planner ⇄ Challenger, then Writer ⇄ Reviewer. This is the only shared convention the pipeline relies on. Everything else (what inputs a worker gets, how it structures its output, what it names its files) is flexible — the orchestrator assembles context and the workers adapt.

## The verdict header

The two evaluators begin their output file with a self-describing JSON block, then write their reasoning below it. The block is designed to be understandable on its own — clear keys, plain values — so neither the orchestrator nor a human needs a schema to read it:

```json
{
  "verdict": "pass | block",
  "summary": "one line: the single reason this passed or blocked",
  "must_fix": [
    { "where": "location", "problem": "what is wrong", "fix": "a concrete fix" }
  ],
  "polish": [
    { "where": "location", "note": "optional, non-blocking improvement" }
  ]
}
```

- `verdict` is **`block`** whenever `must_fix` is non-empty, otherwise **`pass`**.
- A **must-fix** problem is something wrong, unsupported, off-direction, broken, or clearly AI-sounding. Lesser improvements go in `polish` and do not block.

The orchestrator reads the JSON block at the top and branches on `verdict`. The prose below is for the producer to act on during a revision.

## The loop rule (orchestrator)

Each loop runs up to three times: the producer makes the artifact, the evaluator returns a verdict. On `pass`, the artifact is final and the pipeline moves on. On `block`, the evaluator's feedback goes back to the producer for a revision, which is then evaluated again. If it still blocks after the third try, the orchestrator stops and asks the user what to do (proceed as-is / pause for manual edits / abort) — it never silently ships a blocked artifact.
