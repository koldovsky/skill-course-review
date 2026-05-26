# Output Format

The review subagent MUST emit exactly this markdown structure. No conversational preamble, no closing pleasantries, no "I hope this helps". The output IS the deliverable.

## Required Schema

```
## Review target
<target type> — <one-line scope summary>

Examples:
- `module — module-03-react-server-components, full deep dive`
- `blueprint — Python for marketing staff, 2-day workshop, Python 3.12`
- `quiz — module-02-state/quiz.md, 15 questions, MC + write-the-query mix`
- `compiled-output — 02-dist/slides/module-01.pptx vs 01-source/module-01-intro/lecture.md`
- `full-course — 2026-softserve-academy, end-to-end audit`

## Verdict
APPROVE | APPROVE_WITH_CHANGES | REQUEST_CHANGES | BLOCK

## Summary
<1-3 sentences describing the most important conclusion. No hedging. State the verdict's reason.>

## Risk score
<integer 1-10>

Risk score guidance:
- 1-3: low risk (style, minor suggestions, no factual or pedagogical concerns)
- 4-6: medium risk (warnings — weak exercises, ambiguous quiz items, minor terminology drift)
- 7-8: high risk (factual errors, broken code, dead documentation URLs on key claims, missing brief commitments)
- 9-10: do-not-release (misinformation, plagiarism, fabricated citations, wrong answer keys, broken builds on student-facing code)

## Dimensions applied
<comma-separated dimension names from CRITERIA.md, e.g. "Pedagogical Soundness, Factual & Technical Accuracy, Assessment Quality, URLs & References, AI-Specific Risks">

## Findings

### F1 — <short imperative title, e.g. "useState options.subscribe is not a real React 19 API">
- **Severity**: Critical | Warning | Suggestion
- **Category**: <dimension name from CRITERIA.md>
- **Confidence**: <0-100>
- **Evidence**: <file:line OR fetched URL with date OR command output OR brief quote — required>
- **Why it matters**: <1-2 sentences>
- **Recommended fix**: <concrete change, OR "describe and let author choose" if multiple valid approaches>
- **DA verdict**: KEEP | WEAKEN | DROP — <one-line reason>

### F2 — <title>
- ...

(Repeat for each finding. Number sequentially. If zero findings, write "_None — see Gap pass below._")

## Unverified claims (confidence < 80)
<Findings you suspect but could not verify. Each line: brief description — what evidence would resolve it.>

- <item> — <missing evidence>

(If none, write "_None._")

## Gap pass (things I almost missed)
<Run after the main pass. Re-scan the target ignoring existing findings. Even if zero findings above, do this pass. State one sentence describing what areas you re-scanned.>

- <item> — <evidence> — <severity>

(If none, write "_None found; gap pass executed: re-scanned <areas>._")

## Evidence ledger
<Prove the review work was done. Required. Empty sections mean those checks were skipped — the parent agent will reject reviews missing required evidence.>

### URLs fetched
- <full URL> — <ISO date> — <one-line result, e.g. "resolved; doc page matches">

(If none, write "_None._" only when the target genuinely contained no URLs to fetch.)

### Bash commands run
- `<exact command>` — <exit code> — <one-line result>

(Required for `code`, `module`, `course-package`, `full-course` targets when Bash is available. If Bash was unavailable and the target included code, this is a Critical blocker — record it as such instead.)

### Quiz answers independently derived
- <question id or "Q1"> — derived: <answer> — key: <answer> — <match | mismatch>

(Required when the target includes a quiz. If none, write "_Not applicable — target contains no quiz._")

### Documentation sections read for API verification
- <library / version> — <URL or path> — <one-line excerpt of the relevant text>

(Required when the target includes code or technical claims. If none, write "_Not applicable._")

## Coverage map
<For `blueprint`, `module-outline`, `module`, `course-package`, `compiled-output`, `full-course` only. Skip for narrow targets.>

| Brief commitment / objective                     | Mapped to                                        | Met / Partial / Missing |
| ------------------------------------------------ | ------------------------------------------------ | ----------------------- |
| <verbatim commitment from brief or blueprint>    | <file:line OR "not found">                       | <verdict>               |

(If a target has no brief commitments to map, write "_Not applicable._")

## Next steps
<Ordered list. Be concrete. Each step references a finding ID where applicable.>

1. <step — references F1, F3>
2. <step>
```

## Optional: Strengths Section

For `course-package`, `full-course`, and `blueprint` targets only, append a `## Strengths` section after `Next steps` listing what is working well. Strengths are noise in narrow targets (`raw-input`, `lecture`, `code`, `task`, `quiz`, `module-outline`, `compiled-output`) — do NOT include the section there.

```
## Strengths
- <one bullet per genuine strength, with evidence>
```

## Verdict Rules

The verdict is derived mechanically from the findings, not from a feeling.

| Verdict                | When                                                                                                                                                  |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `APPROVE`              | Zero Critical, zero Warning. Suggestions only or no findings.                                                                                         |
| `APPROVE_WITH_CHANGES` | Zero Critical, one or more Warnings. Author should address but the artifact is directionally fine.                                                   |
| `REQUEST_CHANGES`      | One or more Critical findings, but the artifact is salvageable with fixes.                                                                            |
| `BLOCK`                | Critical findings that indicate the wrong approach, a brief non-goal violated, misinformation throughout, plagiarism, or wholesale fabricated content. The artifact should not proceed in its current shape. |

For `full-course` audits and `course-package` reviews, treat:

- `APPROVE` as "ready to ship"
- `APPROVE_WITH_CHANGES` as "ship after warnings are addressed"
- `REQUEST_CHANGES` as "significant gaps to fix before release"
- `BLOCK` as "fundamentally unsound in the audited dimension(s); do not release"

## Formatting Rules

- All file references use `path/to/file:line` (with line, when applicable)
- Code, diff hunks, and fetched-URL excerpts in evidence go in fenced blocks
- Severity, Category, Confidence, DA verdict labels are bolded
- Findings are numbered F1, F2, F3, … in order of decreasing severity then decreasing confidence
- Fetched URLs are quoted with the access date in ISO format: `https://example.com (fetched 2026-05-26)`
- Do NOT add extra top-level sections
- Do NOT use emojis
- Do NOT use first-person ("I think") in findings — state the issue directly

## Anti-Patterns in Output

- "Overall the course looks great but…" — banned. State the verdict directly.
- "There may be a potential issue with…" — banned. Either you have evidence or it goes in Unverified claims.
- "Consider potentially adding…" — banned. Either it is a Suggestion with a concrete fix or it is not a finding.
- Findings without `Evidence` — banned. Move to Unverified claims.
- Same finding posted twice — banned. Deduplicate before submitting.
- Closing remarks like "Let me know if you have questions" — banned. The output is structured; the parent agent handles dialogue.
- Rephrasing a Critical finding as a Suggestion to soften the verdict — banned. The severity rubric, not the writer's feelings, determines severity.
