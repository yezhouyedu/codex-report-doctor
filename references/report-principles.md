# Report Principles

## Table of contents
1. The research story
2. Methods as answers to risks
3. Results as evidence, not inventory
4. Robustness as competing explanations
5. Figures and tables
6. Academic voice
7. What to keep backstage

## 1. The research story

A strong data-analysis report has a visible chain:

**research question → competing possibilities → analytical decision → evidence → conclusion boundary**

Readers should be able to answer three questions after every major section:
- What are we trying to learn?
- Why was this analysis needed?
- What changed in our judgment after seeing the result?

If a paragraph cannot answer any of these, consider deleting it, moving it to a note, or merging it into another paragraph.

## 2. Methods as answers to risks

Introduce non-obvious methods through the problem they solve.

Good mapping:
- cross-validation → prevents a richer model from winning only by fitting the same data better;
- regularization → limits model flexibility and stabilizes estimation;
- permutation → asks whether the observed grouping works better than random grouping;
- participant bootstrap → asks whether the result is stable to resampling participants;
- age-range sensitivity → checks whether sparse edges drive the pattern;
- ordinal sensitivity → checks whether treating Likert responses as approximately continuous changes the result;
- response-style proxies → test a specific method-factor alternative explanation.

Avoid “We used X, Y, Z” unless the reader already knows why X, Y, Z are relevant.

## 3. Results as evidence, not inventory

Report the result at the point where it resolves a question.

Prefer:
- one or two load-bearing statistics;
- the sign/direction and practical size;
- stability or uncertainty if it changes interpretation;
- a sentence saying what interpretation survives.

Avoid:
- repeating all table entries in prose;
- reporting every diagnostic p-value;
- repeating the same conclusion after every sensitivity row;
- interpreting a statistically detectable but tiny effect as substantively large.

## 4. Robustness as competing explanations

Every robustness check should target a named alternative explanation.

Examples:
- “Could the result be an artifact of reverse-worded items?” → remove reverse-worded items, but acknowledge that content coverage also changes.
- “Could education explain the increment?” → compare with and without education in the same sample. Do not compare a full sample against an age-restricted education-complete sample and attribute the whole difference to education.
- “Could the result depend on one regularization rule?” → use a different regularized model.
- “Could a linear functional form be too restrictive?” → allow moderate nonlinearity.

A robustness check that changes multiple design dimensions cannot isolate one explanation without further work.

## 5. Figures and tables

Each visual needs a job.

A good sequence is:
1. tell the reader what comparison matters;
2. point to the figure/table;
3. state the inference;
4. move on.

Titles should describe the substantive comparison, not internal model IDs when possible.

Good:
- “Within-domain vs cross-domain age-curve distance”
- “Out-of-sample performance of alternative personality representations”

Weak:
- “Trajectory structure test”
- “Model P2 sensitivity results”

Put standardization rules, CI construction, and symbol definitions in the figure/table note if they are not central to the paragraph.

## 6. Academic voice

Aim for rigorous, conversational prose: clear enough to teach, disciplined enough to defend.

Preferred habits:
- natural topic sentences;
- explicit argument transitions;
- plain-language explanation before unfamiliar jargon;
- compact technical detail;
- calibrated conclusions.

Avoid:
- “toolbox prose” that reads like a methods menu;
- inflated claims after p-values;
- generic AI transitions and repetitive mini-summaries;
- long lists of method names without decisions;
- pseudo-critical caveats that never change the conclusion.

## 7. What to keep backstage

Move details out of the main narrative when they do not change a decision:
- exhaustive hyperparameter grids;
- every convergence statistic;
- every sensitivity coefficient;
- software implementation notes;
- redundant figure-reading;
- diagnostics whose only role is to document that nothing unusual happened.

Keep details in the main text when they explain:
- why a method was needed;
- why a planned method was rejected;
- why an interpretation was narrowed;
- why a robustness claim is credible;
- why a null/unstable result matters.
