# Before / After Examples

## 1. Assumption failure should change the story

**Weak**

> Ordered logistic models converged for all items. Multinomial logistic models were also fitted and produced similar results, showing robustness.

**Better**

> Because the six-level items are ordinal, we first checked whether an ordered-logit treatment was adequate. The proportional-odds assumption failed for several items, so convergence alone was not enough to defend that model. We therefore refit the item patterns with multinomial logistic models, which relax that assumption. The substantive directions remained consistent, suggesting that the main result is not driven by treating the response scale as continuous.

Why it is better: the model switch follows from a failed assumption, and the robustness claim is tied to a specific threat.

## 2. Clustering should not manufacture psychological types

**Weak**

> The three-cluster solution had the highest silhouette coefficient, revealing three distinct personality-age types.

**Better**

> The three-cluster solution had the best separation among the candidate solutions, but the partition reproduced only moderately under participant resampling and changed substantially across plausible age ranges. We therefore treat clustering as an auxiliary description rather than evidence for three discrete personality types.

Why it is better: the most attractive exploratory result is rejected when stability is insufficient.

## 3. Do not attribute a sensitivity difference to a factor that was not isolated

**Weak**

> The item-level increment fell in the education-adjusted analysis, indicating that education explains part of the effect.

**Better**

> The smaller increment in the education analysis cannot by itself be attributed to education because that analysis also used a narrower age range and an education-complete subsample. We therefore repeated the comparison in the same participants with and without education. The attenuation was very small and depended on how education was encoded, so education may explain only a limited and encoding-sensitive part of the increment.

Why it is better: it separates a sample-change effect from a covariate effect.

## 4. Regularization needs an honest rationale

**Weak**

> Ridge regression was used to solve severe multicollinearity among the item features.

**Better**

> The feature audit did not indicate severe multicollinearity, so collinearity is not the main reason for using Ridge. We retain Ridge because the richer representation contains more correlated predictors and therefore needs a common regularized framework to stabilize estimation and control model flexibility. The conclusion is based on held-out performance rather than individual coefficients.

Why it is better: the rationale follows the diagnostics instead of inventing a problem for the method to solve.

## 5. Technical names come after intuitive meaning

**Weak**

> Pairwise age-density-weighted Euclidean distances were computed on standardized centered trajectories.

**Better**

> To compare two items, we ask how far apart their standardized predicted scores are at each age, giving more weight to ages with more observations and then summarizing those differences into one distance. In the implementation this is an age-density-weighted Euclidean distance; smaller values mean more similar age patterns.

Why it is better: a reader can understand the operation before seeing the metric name.

## 6. A figure needs a job

**Weak**

> Figure 5 shows the model results.

**Better**

> The upper panel of Figure 5 compares the overall held-out error of the alternative representations; the lower panel isolates the incremental reduction in error after adding item configurations. The latter is the direct test of whether item-level information survives beyond the broad domain scores.

Why it is better: the prose tells the reader what visual comparison answers the research question.
