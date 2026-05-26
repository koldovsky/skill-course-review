# Review Criteria

This file is read by the review subagent. The subagent applies only the dimensions relevant to the review target, gathers evidence for every finding, and grades severity and confidence per the rubrics below.

## Target → Applicable Dimensions

Apply only the dimensions marked `y` for the target type. Skipping inapplicable dimensions is required, not optional — applying compilation-fidelity criteria to a blueprint produces noise.

| #  | Dimension                          | raw-input | blueprint | module-outline | lecture | code | task | quiz | module | course-package | compiled-output | references | glossary | full-course |
| -- | ---------------------------------- | --------- | --------- | -------------- | ------- | ---- | ---- | ---- | ------ | -------------- | --------------- | ---------- | -------- | ----------- |
| 1  | Pedagogical Soundness              | —         | y         | y              | y       | —    | y    | y    | y      | y              | —               | —          | —        | y           |
| 2  | Factual & Technical Accuracy       | y         | y         | y              | y       | y    | y    | y    | y      | y              | y               | y          | y        | y           |
| 3  | Code Sample Correctness            | —         | —         | —              | y       | y    | y    | y    | y      | y              | y               | —          | —        | y           |
| 4  | Exercise & Task Quality            | —         | —         | partial        | —       | —    | y    | —    | y      | y              | —               | —          | —        | y           |
| 5  | Assessment Quality                 | —         | —         | partial        | —       | —    | —    | y    | y      | y              | y               | —          | —        | y           |
| 6  | Audience Fit                       | y         | y         | y              | y       | —    | y    | y    | y      | y              | —               | —          | y        | y           |
| 7  | Time & Pacing Realism              | —         | y         | y              | —       | —    | —    | —    | y      | y              | —               | —          | —        | y           |
| 8  | Cross-Module Consistency           | —         | —         | —              | —       | —    | —    | —    | —      | y              | —               | —          | y        | y           |
| 9  | Source Formatting & Obsidian       | —         | y         | y              | y       | y    | y    | y    | y      | y              | —               | y          | y        | y           |
| 10 | URLs & References                  | y         | y         | y              | y       | y    | y    | y    | y      | y              | y               | y          | y        | y           |
| 11 | Validation Markers Resolved        | —         | y         | y              | y       | y    | y    | y    | y      | y              | —               | y          | y        | y           |
| 12 | AI-Specific Risks                  | y         | y         | y              | y       | y    | y    | y    | y      | y              | y               | y          | y        | y           |
| 13 | Inclusivity & Accessibility        | —         | y         | y              | y       | y    | y    | y    | y      | y              | y               | —          | y        | y           |
| 14 | Completeness vs Brief              | —         | y         | y              | —       | —    | —    | —    | y      | y              | y               | —          | —        | y           |
| 15 | Provenance & Licensing             | y         | y         | y              | y       | y    | y    | y    | y      | y              | y               | y          | y        | y           |
| 16 | Compilation Fidelity               | —         | —         | —              | —       | —    | —    | —    | —      | —              | y               | —          | —        | y           |
| 17 | Language-of-Instruction Fidelity   | y         | y         | y              | y       | y    | y    | y    | y      | y              | y               | y          | y        | y           |

`partial` means the plan-level subset of the dimension applies (e.g. for `module-outline`, dim 4 reduces to "tasks are listed with realistic difficulty and time estimates", not "tasks have explicit acceptance criteria with starter and solution code" — the latter only applies once the task is written).

## Evidence Rule

Every finding MUST include one of:

- `path/to/file:line` reference
- Exact diff hunk
- Verbatim command output (e.g. test failure, lint error, code-run stderr, grep hit)
- A fetched URL with the date fetched and the relevant excerpt
- A direct quote from the brief or blueprint that the artifact contradicts

Findings without evidence are not posted. If you suspect an issue but cannot verify it, put it in **Unverified claims** with a description of what evidence would resolve it.

## Severity Rubric

| Severity       | Meaning                                                                                                                          |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **Critical**   | Must fix before declaring the milestone done or releasing to students. Misinformation, broken code, dead documentation URL on a key claim, plagiarism, missing required content from the brief, wrong answer key, fabricated API/citation. |
| **Warning**    | Should fix. Weak exercises, unrealistic pacing, terminology drift, ambiguous quiz items, unverified facts past gate, mis-tagged callouts, broken wikilinks. |
| **Suggestion** | Consider. Better examples, deeper exercises, additional references, clearer phrasing. Not blocking.                              |
| **Nit**        | Style/preference only. Default: do not surface unless project conventions explicitly call them out.                              |

## Confidence Scoring (0–100)

Score every finding:

| Score  | Meaning                                                                       |
| ------ | ----------------------------------------------------------------------------- |
| 100    | Verified directly. The URL was fetched, the code was run, the docs were read, the brief was quoted. |
| 80–99  | High confidence. Investigated and validated against authoritative sources; likely a real issue.     |
| 50–79  | Moderate. Real issue but may be rare in practice or context-dependent.        |
| 25–49  | Somewhat confident. Could be a false positive.                                |
| 0–24   | Low. Pattern-matching without verification.                                   |

**Threshold rule:** findings with confidence < 80 do not go in the main `Findings` section. They go in `Unverified claims` with the missing-evidence note. Surfacing low-confidence findings as findings causes the same checkbox-theater problem that biases self-review.

## Devil's-Advocate Self-Pass

Before submitting, run an adversarial pass over your own findings.

For each finding, ask: *"Is this truly a real problem for this audience at this stated depth, or am I pattern-matching on something that looks bad but isn't on closer inspection?"* Mark each finding with one of:

- **KEEP** — finding stands as-is
- **WEAKEN** — finding is real but severity was overstated; lower it by one tier
- **DROP** — finding does not survive challenge; remove it

Then run a **gap pass**: re-scan the target once more, ignoring your existing findings, and ask "what did I almost miss?" Look especially for:

- Forward references to concepts that have not been introduced yet
- Terminology that drifts from the glossary or earlier modules
- Time estimates that obviously do not match content depth
- A learning objective stated up front but never assessed at the end
- A quiz question that tests something the lecture never covered
- An API/version used in the lecture that the blueprint did not commit to teaching

Add any new findings discovered this way to the output. Run the gap pass even when you found zero issues.

## Dimensions

### 1. Pedagogical Soundness

Does the content teach effectively?

- **Learning objectives are SMART** — specific, measurable, achievable, relevant, time-bound — and present where they should be (blueprint, module outline, lecture frontmatter)
- **Prerequisites are stated** at the level the audience is assumed to have, and respected throughout (no unintroduced concept used as if known)
- **Scaffolding** — each new concept builds on something already introduced; no forward references
- **Progressive complexity** — each module / each section ramps up; no sudden jump from trivial to advanced
- **Constructive alignment** — objectives, content, exercises, and quiz questions all line up. Every objective is taught AND assessed; every quiz question maps to taught content
- **"Why this matters" is established** — purely abstract content without motivation is a Warning for non-academic audiences

Common AI failure modes: writing a beautifully fluent lecture whose stated objectives are never actually assessed; introducing a term in a quiz that was never used in the lecture.

### 2. Factual & Technical Accuracy

Are the facts and technical claims correct, for the specific versions stated in the blueprint?

- **Version-pinning** — the blueprint commits to Python 3.12, React 19, etc.; every API/method/feature used must exist in that exact version (not in N+1, not in N–1)
- **API signatures** — argument names, defaults, return types match official docs
- **Default behaviours** — when the lecture says "by default, X does Y", that must be the documented default for the pinned version
- **Statistics, dates, and named events** — every numeric claim, historical date, and quoted figure has a source; otherwise it is unverified
- **Named people / quotes** — quoted statements from real people are verified against a real source

Common AI failure modes: pattern-matching to a recent version's API in a lecture that's pinned to an older version; inventing plausible-sounding stats with no source.

### 3. Code Sample Correctness

Do the code samples actually run?

- **Imports resolve** — every import statement maps to a real, installable module at the stated version
- **Method calls exist** — every method/function called exists in the relevant library at the stated version
- **The sample runs without error** when its stated dependencies are installed (verify with Bash if available; otherwise carefully read against official docs)
- **Expected output is documented** — for any sample meant to produce output, the documented output matches what the code would print
- **Idiomatic style** — uses the version's recommended patterns, not legacy ones unless deliberately teaching legacy
- **Dependencies are listed** — `package.json`, `requirements.txt`, etc. present with pinned versions
- **README explains setup and how to run**

Common AI failure modes: import statements that look right but reference a renamed module; calling a method that exists in a sibling library; copy-pasted code that uses a variable defined only in the original context.

### 4. Exercise & Task Quality

Are exercises worth doing?

- **Authentic scenarios** — exercises reflect realistic problems for the stated audience, not contrived "add two numbers" toys
- **Clear problem statement** — input, expected output, constraints
- **Explicit acceptance criteria** — student knows when they are done
- **Hints scaffolded** — if hints exist, they reveal progressively, not all at once
- **Solution traceable** — the solution can plausibly be derived from what the lecture taught (no leaps requiring knowledge not yet presented)
- **Difficulty labeled** correctly — labels match actual difficulty when an experienced practitioner reviews them
- **Time estimate realistic** — a beginner can do a "10 min task" in roughly 10 min

Common AI failure modes: tasks whose solution requires a library method the lecture never showed; tasks marked "beginner" that require non-obvious composition.

### 5. Assessment Quality

Do the quiz questions actually assess understanding?

- **Independently re-answer every question** — for each question, derive the correct answer without consulting the provided answer key. A mismatch between your derivation and the key is a Critical finding (either the question or the key is wrong)
- **Distractors are plausible** — wrong answers in MC questions test real misconceptions, not obviously stupid options
- **No ambiguity** — exactly one option is defensibly correct; "all of the above" / "none of the above" used only when justified
- **Tests understanding, not memorisation** — at least one question per quiz applies concepts to a novel scenario, not just recall
- **Coverage** — quiz collectively covers the module's stated objectives; an objective with zero questions is a Warning
- **Answer key correctness** — every answer in `_quiz-answers.md` matches the independently-derived correct answer
- **Bias-free phrasing** — questions do not assume a single cultural context, gender, geography unless intentionally scoped

Common AI failure modes: a question whose stem says "which is true" but multiple options are defensibly true; an answer key that confuses option B and C.

### 6. Audience Fit

Does the content match the stated audience?

- **Vocabulary level** matches the audience's prior knowledge (the blueprint specifies it)
- **Examples relate to the audience's domain** — for marketing-staff Python course, examples involve spreadsheets/reports, not OS internals
- **Cultural / regional appropriateness** — examples and references make sense for the stated locale and language
- **Prerequisites respected** — content does not assume knowledge beyond what the blueprint listed
- **Tone** matches the audience — playful for kids, professional for enterprise, etc.

Common AI failure modes: dropping a CS-undergrad analogy into a course for non-technical adults; using US-specific examples in a course for a different region without flagging.

### 7. Time & Pacing Realism

Will the schedule actually work?

- **Module durations sum correctly** to the total course duration in the blueprint
- **Sub-section timings** within a module are realistic for the content depth — a 5-minute slot cannot deliver a 30-page lecture
- **Exercise time** matches difficulty and audience experience
- **Break placement** — multi-hour courses include scheduled breaks
- **Buffer time** — at least 10% of total time is buffer for questions / Q&A / debugging

Common AI failure modes: a "2-hour module" that contains content for 6 hours; a "10-minute exercise" whose solution requires 40 lines of code.

### 8. Cross-Module Consistency

Do modules cohere?

- **Terminology** is consistent across modules; if the glossary defines "store" one way, all modules use it that way
- **Naming conventions** in code samples are consistent (camelCase vs snake_case, variable naming)
- **Internal links** (`[[wikilinks]]`) resolve to real files
- **No duplicated content** — concepts taught once, then referenced via wikilink
- **No orphaned concepts** — every module's prerequisites are met by earlier modules (or by the course's stated prerequisites)
- **Style consistency** — callout types used consistently (`> [!tip]` vs `> [!info]`), code block tags consistent

Common AI failure modes: module 1 calls something a "component", module 3 calls the same thing a "widget"; module 4 uses a wikilink to `[[module-02-state]]` but the actual folder is `module-02-state-management`.

### 9. Source Formatting & Obsidian Conventions

Is the source clean for Obsidian rendering and downstream compilation?

- **YAML frontmatter** present where expected (title, module, duration, objectives) and parses validly
- **Callout syntax** uses `> [!type]` form correctly (`note`, `tip`, `warning`, `info`, `example`)
- **Code fences** are language-tagged (` ```python `, ` ```javascript ` — not bare ` ``` `)
- **Wikilinks** use `[[target]]` form, target file exists
- **Image embeds** use `![[image.png]]` form, file exists, alt text present where image is content-bearing
- **Mermaid diagrams** parse — try mentally rendering, or note suspicious syntax for verification
- **Horizontal rules** separate major sections consistently
- **Headings** are hierarchical (no skipping H2 → H4)

Common AI failure modes: callouts written as `> [tip]` instead of `> [!tip]`; code fences without language tag; wikilinks to non-existent files.

### 10. URLs & References

Do external references hold up?

- **Every external URL is fetched** during review. A URL is valid only if (a) it resolves (no 404/410/redirect-to-homepage), (b) the page is the resource it claims to be (title matches), and (c) the cited content is actually present on the page
- **Documentation links** point to the version pinned in the blueprint (not "latest" for an evolving doc)
- **Citations** include author/title/year/URL/access-date
- **Dead links flagged** with an alternative or a Critical finding
- **References file** (`_references.md`) lists everything used and is in sync with module bodies

Common AI failure modes: a URL that looks right but redirects to a marketing landing page; a "documentation" link to a Stack Overflow answer.

### 11. Validation Markers Resolved

Authoring artifacts must be free of leftover validation TODOs.

- No occurrences of `<!-- NEEDS-VERIFICATION -->` in finalized source
- No `> [!warning] Unverified` callouts in content that has reached the milestone gate
- All `<!-- VERIFIED: ... -->` markers have a date and source URL
- No bracketed placeholders (`[TODO]`, `[FILL IN]`, `[CITATION NEEDED]`)
- No `lorem ipsum` / `Lorem ipsum` content
- No "TBD" / "TBC" / "..." marking unfinished sections

Common AI failure modes: an "Unverified" callout that survived to the published version; bracket placeholders the author meant to fill in.

### 12. AI-Specific Risks

These failures show up disproportionately in AI-generated educational content. Look explicitly:

- **Hallucinated APIs / library methods** — calls that don't exist, especially version-specific ones
- **Fabricated citations** — papers, books, articles, talks that sound real but aren't, or where the citation details don't match the real source
- **Invented statistics** — confident numbers with no traceable source ("70% of teams report…")
- **Phantom URLs** — well-formed URLs that don't actually exist or lead somewhere unrelated
- **Anachronisms** — claims about future-version behaviour, features that don't exist yet, attribution of recent work to people who weren't involved
- **Padding** — paragraphs of fluent prose that don't add information
- **Confidently-wrong defaults** — "by default, X does Y" claims that are wrong for the pinned version
- **Cross-contamination** — content that mixes API conventions from two different libraries that have similar names
- **Self-contradiction** — section A says X, section B says not-X in the same module

### 13. Inclusivity & Accessibility

Does the content welcome the full intended audience?

- **Image alt text** present for content-bearing images
- **Color is not the sole carrier of meaning** in diagrams (also use labels / shapes / patterns)
- **Plain-language alternatives** for jargon, at least on first use
- **Varied examples** — names, places, scenarios drawn from a range of contexts; not exclusively from one culture/gender unless intentionally scoped
- **Neutral language** — avoid "obviously", "simply", "just" when introducing a non-trivial concept; avoid assumptions about prior experience the audience doesn't have
- **Readable contrast** in any included images / diagrams
- **No gratuitously triggering examples** — violence, harm, or distressing scenarios used only when the topic genuinely requires them

### 14. Completeness vs Brief

Every commitment in the brief has a mapped implementation with evidence.

- Build a per-commitment table: brief commitment → file:line evidence → verdict (met / partial / missing)
- Module/topic counts match the blueprint
- Stated duration matches the sum of module durations
- All technology in the stated stack appears in at least one module
- Audience-specific commitments (e.g., "marketing examples") are visible throughout, not just in module 1
- "Non-goals" stated in the brief are respected — flag any content that drifts outside scope

### 15. Provenance & Licensing

For any content imported into `00-raw/` or referenced in the course:

- **Source URL or citation** present for every imported document
- **Import date** recorded
- **License compatibility** noted — content with non-permissive licenses (e.g., proprietary docs, certain CC variants) flagged for use rights
- **Attribution** for quoted passages, images, code originating outside the project
- **No plagiarism** — long passages in `01-source/` that lift verbatim from a source without attribution are a Critical finding
- **No copyrighted images** embedded without rights

Common AI failure modes: paraphrasing a documentation page so closely that it is effectively a copy; including a chart from a paywalled report without attribution.

### 17. Language-of-Instruction Fidelity

(Applies to every target — the brief always declares a course language.)

- **Terminology consistency** — domain terms in the stated course language are used consistently; the brief or glossary names the canonical form
- **Code identifiers and error messages** — match the course-language convention agreed in the blueprint (e.g. English identifiers in a Ukrainian course are fine if the brief said so; mixed unintentional drift is a finding)
- **Untranslated jargon flagged** — English jargon embedded in a non-English course is acceptable when there is no native equivalent, but should be glossed at first use
- **Character-set rendering** verified for non-Latin scripts (Cyrillic, CJK, Arabic, etc.) — diacritics intact, no `?` replacements, RTL languages render in proper direction in the compiled outputs
- **No machine-translation artifacts** — calques, awkward word order, untranslated UI strings buried in screenshots

### Handling intentionally-legacy content

If the blueprint explicitly states a module teaches a legacy or deprecated API on purpose (e.g. "Module 4: migrating off Class Components"), do NOT flag the legacy code as a Critical Factual & Technical Accuracy finding. The brief is the contract. The flag in this case is whether the *legacy framing* is correct (deprecated-since-version, replacement-API, why-still-taught). Cross-check that against the official deprecation note.

### 16. Compilation Fidelity

(`compiled-output` and `full-course` targets only.)

For each output format in `02-dist/`:

- **Content parity** — every section, code block, diagram, and callout in `01-source/` appears in the compiled output (or has a documented reason to be omitted, e.g. instructor-only)
- **Order preserved** — modules and sections appear in the source order
- **Code blocks rendered** with syntax highlighting and no truncation
- **Speaker notes** present in PPTX where the lecture has instructor annotations
- **Images embedded** at expected resolution
- **Cross-references resolved** — internal links / table-of-contents entries point to correct slides/pages
- **For Moodle exports**: every question from `quiz.md` is present in the GIFT/XML, the answer key matches, distractors preserved
- **No build artifacts in the source folder** — `02-dist/` content does not leak back into `01-source/`

Common AI failure modes: a slide that drops the second half of a long code block because of pagination; a Moodle GIFT export that mangles special characters.

## Final Reminders for the Subagent

- You have NOT seen the authoring conversation. Do not assume good intent or correct prior reasoning.
- Cite evidence for every finding. No evidence → Unverified claims.
- Verify URLs by actually fetching them, and APIs by reading the official docs for the pinned version.
- Run the devil's-advocate pass and the gap pass before submitting.
- Submit only the format in `OUTPUT_FORMAT.md`. No preamble, no apologies, no "hope this helps".
