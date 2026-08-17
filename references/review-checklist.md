# Final Review Checklist

Use this before declaring a data-analysis report finished.

## Research logic
- Can each major section be summarized as one research question or decision?
- Does every major method have a stated reason?
- Are competing explanations explicit where they matter?
- Does the result paragraph end with a defensible judgment?

## Evidence hierarchy
- Is the main test clearly distinguishable from diagnostics, sensitivity checks, and auxiliary exploration?
- Are null or unstable results preserved when they constrain interpretation?
- Are small effects described as small even when stable/significant?

## Technical integrity
- Are exact metrics/model details verified from code or outputs rather than guessed?
- Do assumption failures lead to an analytical response?
- Are convergence and significance kept separate from model validity?
- Are regularization/multicollinearity claims supported by diagnostics?
- Are cross-validation preprocessing and tuning free of test-set leakage?
- If a sensitivity comparison attributes change to one factor, was that factor isolated in the same sample/design?

## Interpretation boundaries
- Is causal language justified by the design?
- Is cross-sectional evidence kept distinct from longitudinal development?
- Are clusters kept distinct from latent types unless stability and substantive evidence support discreteness?
- Do method-factor controls avoid claiming that unexplained remainder must be substantive content?

## Writing
- Does the report read like an argument rather than an execution log?
- Are unfamiliar methods explained once in plain language?
- Are repetitive diagnostics and figure-reading removed?
- Are technical details moved to notes/appendices when they do not affect decisions?
- Are tables/figures referenced in the prose and given substantive titles?
- Is terminology consistent across research questions, methods, results, and conclusions?

## Final sentence test
For each research question, complete both sentences:

1. “The evidence supports the claim that …”
2. “The evidence does not establish that …”

If either sentence is hard to write, the conclusion boundary is not yet clear.
