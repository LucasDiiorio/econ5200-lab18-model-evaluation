# econ5200-lab18-model-evaluation
Model Evaluation: A Metric That Chose Itself

Objective

I investigated how the choice of evaluation metric, sampling uncertainty, and decision costs affect the ranking of classification models.

Methodology

Evaluated logistic regression, random forest, and gradient boosting on a shared test set of 3,000 observations using accuracy, ROC AUC, average precision, and minimum expected cost.

Constructed bootstrap confidence intervals to measure uncertainty in model performance.

Used decision curve analysis to compare net benefit at different classification thresholds.

Applied a threshold of 1/11 to reflect a 10:1 cost ratio between false negatives and false positives.

Implemented a paired bootstrap function to estimate confidence intervals for performance differences between models.

Developed a reusable module that reports model comparisons with paired confidence intervals.

Key Findings

I found that model rankings depended on the evaluation metric. Gradient boosting achieved the highest accuracy (0.8920) and average precision (0.7188), while random forest achieved the highest ROC AUC (0.8980). Logistic regression achieved the lowest minimum expected cost (0.4347).

The random forest's individual ROC AUC confidence interval ranged from 0.8837 to 0.9120. However, its paired ROC AUC advantage over gradient boosting was 0.0077, with a confidence interval of 0.0019 to 0.0136, supporting its superior ranking performance.

At the cost-based threshold, logistic regression achieved a net benefit of 0.1339 compared with 0.0954 for treating everyone. These results demonstrate why I should select evaluation metrics before examining model performance, account for sampling uncertainty, and consider decision costs when comparing models.
