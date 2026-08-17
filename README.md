# Codex Report Doctor

[中文说明](README.zh-CN.md)

A reusable ChatGPT Skill for turning technically competent but poorly narrated data-analysis output into a clear, defensible research report.

It is designed for a recurring failure pattern: code and statistics can be correct while the report still reads like an execution log—method names, diagnostics, and numbers piled up without a visible research argument.

## What it fixes

- Methods appear before the reason they are needed.
- Robustness checks are listed without the alternative explanation they target.
- Convergence is treated as proof that assumptions hold.
- The best clustering solution is overinterpreted as psychological “types.”
- Regularization is justified with a multicollinearity story that was never diagnosed.
- Sensitivity results are attributed to one covariate even though the sample/range changed too.
- Figures and tables are inserted but not used in the argument.
- Cross-sectional age patterns are narrated as within-person development.
- Statistically stable but substantively small effects are oversold.
- Precise technical labels are guessed from prose instead of verified from code.

## Core writing rule

The unit of a good analysis report is a **research decision**, not a statistical procedure.

Use this chain:

> question or risk → why this analysis → what was done → what happened → what interpretation survives

Technical complexity stays backstage unless it changes a decision or conclusion boundary.

## Typical uses

- Rewrite a Codex-generated analysis report.
- Review a statistics assignment, paper Results section, thesis chapter, or internal analysis memo.
- Explain an unfamiliar method in plain language before rewriting the report.
- Compress a long report without deleting the decisions that make it defensible.
- Audit whether robustness checks actually support the claims attached to them.
- Verify that figures and tables have a clear argumentative role.

## Repository layout

```text
codex-report-doctor/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── report-principles.md
│   ├── failure-modes.md
│   ├── examples.md
│   └── review-checklist.md
├── README.md
├── README.zh-CN.md
└── LICENSE
```

The core behavior is in `SKILL.md`. Detailed failure patterns, before/after examples, and the final audit checklist are loaded only when needed.

## Design philosophy

This Skill does not try to make every report sound polished in the same way. It tries to make the **reasoning legible**.

A strong report should make clear:

1. why an analysis was needed;
2. what specific threat or alternative explanation it addresses;
3. what the result changes in the researcher’s judgment;
4. what stronger interpretation the evidence still does not support.

Null, unstable, or assumption-failing results are not writing problems. They are often the most informative decisions in the report.

## License

MIT
