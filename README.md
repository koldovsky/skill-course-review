# course-review

Independent, unbiased review for course-prep artifacts — blueprints, module outlines, lectures, code samples, exercises, quizzes, full modules, complete course packages, compiled deliverables, raw imported sources, or whole courses — via a clean-context subagent so the authoring agent's bias never leaks into the verdict.

Companion to [`course-prep`](../course-prep/). Adapted from [`skill-review-task`](https://github.com/koldovsky/skill-review-task) with education-specific dimensions.

## Why

The agent that wrote the lecture cannot reliably audit it. Same-context "please review what we just wrote" produces motivated-reasoning reviews: the model has already invested in the content and tends to defend it. This is the [checkbox theater](https://dev.to/wordcaster/checkbox-theater-how-i-stopped-trusting-my-ai-agent-to-run-the-checks-2gf1) problem applied to educational content — where the cost of an undetected error (a hallucinated API in a lecture handed to 200 students, a wrong answer key in a graded quiz) is much higher than in everyday code review.

This skill solves it by delegating the review to a **fresh subagent** via the Task tool. The subagent has no authoring history, no prior justifications, and no anchoring bias. The parent agent's only job is to identify the review target, gather a comprehensive neutral context package, and pass it through.

## What It Reviews

| Target              | Example trigger                                       |
| ------------------- | ----------------------------------------------------- |
| `raw-input`         | "vet this PDF before we use it"                       |
| `blueprint`         | "review the blueprint"                                |
| `module-outline`    | "review the outlines"                                 |
| `lecture`           | "fact-check this lecture"                             |
| `code`              | "do the demos run?"                                   |
| `task`              | "review this exercise"                                |
| `quiz`              | "review the quiz", "check the answer key"             |
| `module`            | "deep-dive on module 03"                              |
| `course-package`    | "cross-module review", "review Milestone 4"           |
| `compiled-output`   | "do the slides match the source?"                     |
| `references`        | "URL sweep", "vet `_references.md`"                   |
| `glossary`          | "review the glossary"                                 |
| `full-course`       | "end-to-end audit before handover"                    |

## How It Works

```mermaid
flowchart LR
    A[Identify target] --> B[Gather target-specific context]
    B --> C[Build neutral brief]
    C --> D[Launch Task subagent]
    D --> E[Subagent reads CRITERIA.md and OUTPUT_FORMAT.md]
    E --> F[Subagent investigates with read-only + web tools]
    F --> G[Devil's-advocate self-pass]
    G --> H[Return structured verdict]
    H --> I[Present verbatim alongside the artifact]
```

Key design choices:

- **16 review dimensions** tagged with applicable targets — `Spec Quality` doesn't fire on a `quiz`, `Compilation Fidelity` only fires on `compiled-output` / `full-course`.
- **Evidence rule**: every finding must cite `file:line`, a fetched URL with date, command output, or a brief quote. No evidence → goes to `Unverified claims`.
- **Confidence scoring (0–100)**: threshold ≥80 to surface as a finding; lower findings reported separately with a missing-evidence note.
- **Devil's-advocate self-pass**: the subagent challenges every finding (KEEP / WEAKEN / DROP) and runs a gap pass even when zero issues were found.
- **Mechanical verdict**: APPROVE / APPROVE_WITH_CHANGES / REQUEST_CHANGES / BLOCK derived from severity counts, not from a feeling.
- **URL and API verification is mandatory** — the highest-yield checks in educational content. The subagent has WebFetch/WebSearch and must use them.
- **Independent answer-key verification** — for `quiz` and `module` targets, the subagent re-derives every answer before consulting the provided key.

## Install

Once published, install with the `skills` CLI (same pattern as the companion course-prep skill):

```bash
npx skills add koldovsky/course-review
```

Or globally for Claude Code:

```bash
npx skills add koldovsky/course-review -g -a claude-code
```

### Sibling-of-course-prep layout

If you keep both skills in one project folder (the layout used in this repo), just put `course-review/` next to `course-prep/` — the parent skill resolves the path automatically using the lookup order documented in [SKILL.md "Path resolution"](./SKILL.md).

### Updating

```bash
npx skills update koldovsky/course-review
```

Or, when installed directly from git:

```bash
cd ~/.claude/skills/course-review && git pull
```

The skill triggers only when the user asks for a review or when `course-prep` invokes it as a milestone gate — its description is narrowly scoped to "review / validate / verify / audit" intents to avoid accidental activation.

## Usage

Plain English requests:

- "review the blueprint"
- "fact-check module 03"
- "do the slides match the source?"
- "audit this course end-to-end"
- "review the quiz answer key"
- "vet the imported transcripts in 00-raw"

The skill will identify the target, gather context, delegate to a fresh subagent, and present a structured verdict.

### Optional Modes

Modes are orthogonal to target type. State the mode in your request.

Mode dimensions are *intersected* with the target/dimension matrix in CRITERIA.md — listing a dimension does not force it onto a target that doesn't apply.

| Mode                       | Whitelisted dimensions                                                                                       |
| -------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `comprehensive` (default)  | All applicable dimensions                                                                                    |
| `accuracy-only`            | Factual & Technical Accuracy + URLs & References + AI-Specific Risks + Validation Markers Resolved           |
| `pedagogy-only`            | Pedagogical Soundness + Audience Fit + Time & Pacing Realism + Cross-Module Consistency                      |
| `code-only`                | Code Sample Correctness + URLs & References + AI-Specific Risks                                              |
| `quiz-only`                | Assessment Quality + Pedagogical Soundness + AI-Specific Risks (forces independent answer-key verification)   |
| `provenance-only`          | Provenance & Licensing + URLs & References + AI-Specific Risks (use after importing `raw-input`)              |
| `fidelity-only`            | Compilation Fidelity + Source Formatting & Obsidian (use for `compiled-output`)                              |
| `quick`                    | Skip the gap pass; only surface findings with confidence ≥ 90 — **do not use at the milestone gate**          |

Example: *"review the quiz for module 03 in quiz-only mode"*

## Integration with `course-prep`

`course-prep` declares `course-review` as the **mandatory gate** at each milestone. Before any artifact is presented for user approval, `course-prep` calls this skill with the matching target. Critical findings must be addressed before the milestone is marked done.

| course-prep Milestone   | course-review target           |
| ----------------------- | ------------------------------ |
| 1 — Blueprint           | `blueprint` (+ `raw-input`)    |
| 2 — Module outlines     | `module-outline` per module    |
| 3 — Source content      | `module` per module            |
| 4 — Cross-module review | `course-package`               |
| 5 — Output compilation  | `compiled-output` per format   |

## Files

| File                                  | Purpose                                                                                                            |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| [SKILL.md](./SKILL.md)                | Entry point — parent-agent workflow, target identification, per-target context playbook, subagent prompt template |
| [CRITERIA.md](./CRITERIA.md)          | 16 review dimensions, target applicability matrix, severity rubric, confidence scoring, devil's-advocate pass       |
| [OUTPUT_FORMAT.md](./OUTPUT_FORMAT.md) | Rigid markdown schema for subagent output                                                                          |

## Design References

- [koldovsky/skill-review-task](https://github.com/koldovsky/skill-review-task) — the generic code-review skill this is adapted from
- [Anthropic's code-review plugin](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/code-review/commands/code-review.md) — confidence-scoring rubric
- [Checkbox Theater](https://dev.to/wordcaster/checkbox-theater-how-i-stopped-trusting-my-ai-agent-to-run-the-checks-2gf1) — why same-context self-review fails
- [Constructive Alignment (Biggs)](https://www.johnbiggs.com.au/academic/constructive-alignment/) — the pedagogical principle behind dimension 1

## License

MIT
