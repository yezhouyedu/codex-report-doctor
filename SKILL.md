---
name: codex-report-doctor
description: Turn data-analysis writing into a clear, defensible research argument grounded in the available design, code, outputs, tables, and figures. Use for any drafting, rewriting, editing, reviewing, compressing, or restructuring of text about a data analysis—including research questions, methods, results, analytical discussion, conclusions, abstracts, figure/table captions, and responses to statistical feedback. Trigger even when the user only asks to write or polish a data-analysis section, not only when the draft is already dense or flawed. Also use to connect methods to questions, explain methods plainly, distinguish primary evidence from diagnostics or sensitivity analyses, remove generic AI prose, and correct overclaims about significance, model fit, clustering, causality, cross-sectional patterns, or robustness.
---

# Codex Report Doctor

## Core doctrine

Treat the **research decision**, not the statistical procedure, as the basic unit of writing.

For every important analysis, organize the logic as:

**question or risk → why the analysis is needed → what was done → what happened → what interpretation is retained or rejected**

Keep technical complexity backstage. Put only the details in the main text that help the reader understand a decision, evaluate its defensibility, or see a conclusion boundary.

## Workflow

1. Recover the research story before rewriting.
   - Identify the research question(s), main claim, competing explanations, primary evidence, sensitivity evidence, and conclusion limits.
   - If source files, code, tables, or outputs are available, ground the rewrite in them.
   - Never invent a technical implementation from vague prose. If the exact metric/model cannot be determined, say so and inspect the code or ask for it.

2. Build a compact evidence map.
   - For each research question, distinguish:
     - **main test**: directly answers the question;
     - **diagnostic/assumption check**: tests whether the primary model is usable;
     - **robustness/sensitivity check**: targets a named alternative explanation;
     - **auxiliary exploration**: potentially interesting but not required for the core claim.
   - Do not give all four categories equal narrative weight.

3. Rewrite around decisions, not execution order.
   - Lead with the reason for a method when that reason is not obvious.
   - Explain unfamiliar terms once in plain language, then use the concise technical name.
   - Report evidence once, near the conclusion it supports.
   - End important paragraphs with the judgment the evidence permits.

4. Stress-test the interpretation.
   - Ask what alternative explanation each robustness check actually rules out.
   - If a check changes multiple things at once (sample, age range, encoding, missingness, model), do not attribute the difference to one factor. Require a same-sample or otherwise isolated comparison before making that attribution.
   - Accept unstable, null, or assumption-failing results. Use them to narrow claims instead of searching for a prettier story.

5. Integrate figures and tables into the argument.
   - Give each figure/table one clear job.
   - Mention it in the adjacent prose and explain what comparison the reader should see.
   - Put implementation details in notes/captions when they would interrupt the argument.
   - Do not restate every visible value in prose.

6. Finish with an interpretation boundary.
   - State what the analysis supports.
   - State the strongest nearby claim it does **not** support.
   - Prefer calibrated language such as “small but reproducible,” “consistent with,” “does not appear to be explained by,” or “cannot distinguish between.”

## Writing modes

### Teaching mode
Use when the user says a method or statistic is confusing.

Explain in this order:
1. What problem the method solves.
2. An intuitive example.
3. What the key parameter/statistic means.
4. Why it is appropriate here.
5. Then provide a minimally revised replacement paragraph if the report needs one.

Do not begin with formulas unless the user asks for them.

### Rewrite mode
Use when the user provides a paragraph or section and wants better prose.

Preserve factual results, but reorganize the argument. Prefer cohesive paragraphs over checklist-like reporting.

### Audit mode
Use when the user asks whether a report is defensible, complete, or “AI-ish.”

Identify:
- unsupported interpretations;
- methods with no stated purpose;
- diagnostics reported as decoration;
- robustness checks that do not isolate the claimed threat;
- orphaned tables/figures;
- repeated results;
- technical details that belong in notes/appendices;
- missing decision boundaries.

### Compression mode
Use when the report is too long.

Delete or demote material that merely:
- repeats a figure/table;
- lists every diagnostic statistic;
- describes implementation without affecting a decision;
- restates the same robustness conclusion several times;
- introduces a method that never changes interpretation.

Preserve evidence that explains a changed decision, a failed assumption, a rejected interpretation, or a substantive boundary.

## Non-negotiable reasoning rules

- **Do not confuse model convergence with assumption validity.** If an assumption fails, say what changed in the analysis because of it.
- **Do not confuse best clustering solution with real types.** A best silhouette or chosen k is descriptive until stability and substantive interpretation are adequate.
- **Do not claim regularization was needed because of “severe multicollinearity” unless diagnostics actually show it.** Regularization can still be justified by complexity control and stable estimation.
- **Do not infer causality from statistical significance.** Match the claim to the design.
- **Do not turn cross-sectional age differences into within-person development.** Use age differences/associations unless longitudinal evidence exists.
- **Do not treat a richer model’s in-sample advantage as incremental information.** Prefer held-out or otherwise complexity-controlled comparisons when the richer representation has more degrees of freedom.
- **Do not attribute a sensitivity-result change to one covariate if the sample or analysis range changed at the same time.** Isolate the factor first.
- **Do not overinterpret method-factor checks.** Failure of a few proxies to explain an effect does not prove the remainder is substantive psychological content.
- **Do not guess technical details from prose.** Verify exact metrics, transformations, scoring, resampling, and preprocessing from code when the name matters.
- **Do not chase a tidy story.** A well-argued rejection of an attractive interpretation is often stronger evidence of judgment than another significant result.

## Style standard

Write rigorous but conversational academic prose.

- Start paragraphs with a natural thesis sentence when it helps orientation; do not mechanically label every paragraph.
- Prefer plain verbs and concrete questions over stacks of statistical nouns.
- Use one central thread per section.
- Explain “why” before a non-obvious “how.”
- Avoid method-name dumping.
- Avoid repeatedly using rhetorical constructions such as “不是……而是……”.
- Keep terminology precise but human-readable.
- Use “age difference/association/pattern” rather than “development/change” for cross-sectional data.
- When the absolute effect is small, say so even if it is stable.
- Null results and failed robustness claims are legitimate outcomes.

For detailed style guidance, read `references/report-principles.md`.
For recurring Codex/report failure modes, read `references/failure-modes.md`.
For before/after examples, read `references/examples.md`.
Before finalizing a full report, use `references/review-checklist.md`.

## Preferred paragraph pattern

Use this flexible pattern when it fits:

> **[Plain-language point.]** [Why this issue matters.] Therefore, [method, only with necessary implementation detail]. [Key result.] This means [interpretation retained], while [nearby stronger interpretation] is not supported.

Do not force this exact syntax into every paragraph. The goal is research logic, not a new template voice.
