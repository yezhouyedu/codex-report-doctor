# Failure Modes: Technically Strong Analysis, Weak Report

## Table of contents
1. Execution-log prose
2. Method-name justification
3. Checkbox diagnostics
4. Convergence-as-validity
5. Best-k becomes a “type”
6. Post-hoc rationale invention
7. Confounded sensitivity attribution
8. Overclaiming method-factor controls
9. Orphan figures and tables
10. Repetition across methods/results/summary
11. Over-reading cross-sectional patterns
12. Story laundering
13. Guessing unreported implementation

## 1. Execution-log prose

**Symptom:** The report follows the order in which code ran: clean data, fit model, print test, run bootstrap, cluster, sensitivity, next model.

**Why it fails:** Execution order is not research logic.

**Repair:** Reorder around the research question and the decision each analysis informs.

## 2. Method-name justification

**Symptom:** “We used Ridge, nested CV, bootstrap, Ward clustering, and multinomial logistic.”

**Why it fails:** Naming a method does not explain why it was needed.

**Repair:** State the risk first: richer model overfitting, sampling instability, random grouping, scale assumption, etc.

## 3. Checkbox diagnostics

**Symptom:** Normality, heteroskedasticity, VIF, Cook’s distance, and residual plots are listed because a report “should include assumptions.”

**Why it fails:** The reader cannot tell whether any diagnostic changed the analysis.

**Repair:** Report diagnostics when they justify a modification or bound a conclusion. Move routine no-problem checks to a compact audit paragraph or appendix.

## 4. Convergence-as-validity

**Symptom:** “All ordinal models converged, so the result is robust.”

**Why it fails:** Convergence says the optimizer found a solution, not that the model assumptions are adequate.

**Repair:** Test the relevant assumption. If it fails, use an assumption-relaxed sensitivity model and report whether the substantive conclusion changes.

## 5. Best-k becomes a “type”

**Symptom:** A clustering solution has the best silhouette, so the report announces discrete psychological types.

**Why it fails:** Any clustering algorithm can partition data; the best candidate among tested k values is not evidence that nature is categorical.

**Repair:** Check bootstrap/sample/specification stability. If unstable, keep clustering auxiliary and explicitly reject the type interpretation.

## 6. Post-hoc rationale invention

**Symptom:** The report says Ridge was chosen “because of severe multicollinearity” without a multicollinearity audit.

**Why it fails:** The rationale sounds statistically respectable but may not match the data.

**Repair:** Audit correlation, rank, condition number, VIF, or the relevant diagnostics. If severe collinearity is absent, justify Ridge through complexity control/stability instead.

## 7. Confounded sensitivity attribution

**Symptom:** A result gets smaller in an education-complete, narrower-age sample and the report says “education explains part of the effect.”

**Why it fails:** Age range, sample composition, missingness, and education all changed simultaneously.

**Repair:** Hold the sample fixed and compare the model with vs without education. If coding choices change the attenuation, say the conclusion is encoding-sensitive.

## 8. Overclaiming method-factor controls

**Symptom:** A few response-style proxies fail to remove an effect, so the report calls the remainder “true personality content.”

**Why it fails:** Crude proxies cannot exhaust acquiescence, wording, comprehension, item difficulty, DIF, or measurement error.

**Repair:** Say only that the tested proxies do not fully explain the effect. Preserve substantive-content vs measurement-method as competing explanations.

## 9. Orphan figures and tables

**Symptom:** A figure appears after a paragraph but the prose never tells the reader why it matters.

**Why it fails:** The visual becomes decoration.

**Repair:** Give each visual a question. Mention it in the paragraph where it supplies evidence. Use a substantive title.

## 10. Repetition across methods/results/summary

**Symptom:** The same robustness numbers appear in the methods, results, and model-assumption summary.

**Why it fails:** Length increases without strengthening the argument.

**Repair:** Explain the method once, evidence once, then summarize only the decision.

## 11. Over-reading cross-sectional patterns

**Symptom:** Cross-sectional age curves become claims that individuals “increase” or “decline with age.”

**Why it fails:** Age differences mix age, cohort, and selection.

**Repair:** Use “older participants scored higher/lower,” “age association,” or “age pattern.” Reserve within-person development for longitudinal evidence.

## 12. Story laundering

**Symptom:** A weak or null result leads to repeated model changes until a clean narrative appears.

**Why it fails:** The report rewards appearance over evidence.

**Repair:** Predefine the role of exploratory vs confirmatory analyses when possible. Keep unstable/null results when they change the interpretation.

## 13. Guessing unreported implementation

**Symptom:** The report says “weighted Euclidean distance,” “RMS distance,” or another precise metric when the prose only says “curve distance.”

**Why it fails:** A plausible label can still be wrong.

**Repair:** Inspect the code. Derive the exact formula if necessary. If code is unavailable, use an intuitive description without inventing the formal name.
