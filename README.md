# Negative Review Classification

[Русская версия](README_RU.md) · [Russian notebook](negative_review_classification_RU.ipynb) · [English notebook](negative_review_classification_EN.ipynb)

## Business objective

The project identifies negative reviews to prioritize manual follow-up. It compares engineered numeric and categorical features with learned token embeddings on a sample where negative reviews are uncommon. **PR-AUC** is the primary metric because it captures the precision–recall trade-off.

## Classification task

This is binary review classification, with low user ratings as the positive class. PR-AUC is the primary metric.

## Data and evaluation design

The observation unit is one review, and about **9%** of reviews are labeled negative. Both approaches use the same stratified **70/15/15** split. Scaling, encoding, and vocabulary are learned on training data. Model configuration and epoch are selected on validation. The text input is limited to **124 tokens**, the 95th percentile of training reviews. Longer reviews are clipped, and padded positions are masked in pooling.

## Experiments

1. **Feature-based MLP.** The baseline, deeper, and regularized variants use numeric and categorical features. The regularized model gives the best validation PR-AUC of **0.4223**. The deeper version shows no clear gain.
2. **Text embeddings.** Tokens have learned 32-dimensional embeddings. Masked mean pooling forms a single review vector before the dense classifier. The best validation epoch reaches **0.7491 PR-AUC**.
3. **Error comparison.** The saved analysis inspects false alarms and missed negative reviews. At the recorded threshold, the embedding model improves precision and recall together on test.

## Held-out results

An MLP with token embeddings and masked mean pooling increased **PR-AUC from 0.4004 to 0.6777** over the feature-based MLP.

| Metric | Feature-based MLP | Embedding MLP |
| --- | ---: | ---: |
| PR-AUC | 0.4004 | **0.6777** |
| ROC-AUC | 0.8205 | **0.9454** |
| Precision | 0.2555 | **0.5382** |
| Recall | 0.7205 | **0.8323** |
| F1 | 0.3772 | **0.6537** |

The table uses held-out scores from the final comparison in the corrected notebook.

The linked notebooks show saved results from the original run, including selected aggregate outputs.

![Comparison of test metrics across the two modeling approaches](results.png)

## Interpretation

Averaging embeddings discards word order, which can obscure negation or context in long reviews. A triage threshold depends on review capacity and the cost of a missed complaint. New review streams should be checked for changes in language and negative feedback prevalence. Source review records are excluded.

**Tools.** PyTorch, pandas, NumPy, and scikit-learn.

## Project materials

- [English notebook](negative_review_classification_EN.ipynb)
