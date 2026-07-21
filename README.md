# Thuso Bank Analytics: Credit Risk & Customer Segmentation

A multi-phase data science case study for a fictional retail bank, "Thuso Bank," covering
supervised default-risk prediction, unsupervised customer segmentation, and the integration
of the two into a single business recommendation — including where they honestly *don't*
combine the way you'd expect.

Built by **Gopolang Mmutlwane**.

## The business problem

Thuso Bank needs two things: (1) a way to predict which loan applicants are likely to
default, and (2) a way to segment its existing customer base for targeted marketing. Both
have to hold up to scrutiny — South Africa's National Credit Act (NCA) requires lenders to
justify credit decisions, and POPIA restricts fully-automated decisions with legal or
significant effects on a person.

This repo works through both problems end to end, starting from **broken, deliberately
buggy production code** (the realistic starting point for this kind of project) and rebuilding
each pipeline into something defensible.

## What's inside

| Notebook | What it does |
|---|---|
| [`01_neural_net_debug_and_fix.ipynb`](notebooks/01_neural_net_debug_and_fix.ipynb) | Diagnoses and fixes a broken default-prediction network — identifier leakage, ordinal encoding of nominal categories, wrong loss/output activation, no regularisation, no class-imbalance handling, test-set leakage. Full defect log included. |
| [`02_model_evaluation_shap.ipynb`](notebooks/02_model_evaluation_shap.ipynb) | Evaluates the corrected model with confusion matrix, ROC/PR curves, and SHAP for per-applicant explainability (needed for NCA-compliant adverse-decision explanations). |
| [`03_kmeans_debug_and_fix.ipynb`](notebooks/03_kmeans_debug_and_fix.ipynb) | Diagnoses and fixes an unstable K-Means segmentation script — identifier used as a feature, missing values dropped instead of imputed, a categorical field silently discarded, single-run random initialisation. |
| [`04_kmeans_segmentation_pipeline.ipynb`](notebooks/04_kmeans_segmentation_pipeline.ipynb) | Builds a defensible K-Means segmentation: K chosen by elbow + silhouette evidence, stability-checked across seeds, segments profiled and named. |
| [`05_hierarchical_clustering.ipynb`](notebooks/05_hierarchical_clustering.ipynb) | Builds a hierarchical clustering segmentation (Ward's linkage) as an independent check on the K-Means result. |
| [`06_linkage_method_comparison.ipynb`](notebooks/06_linkage_method_comparison.ipynb) | Compares four linkage methods (Ward's, average, complete, weighted) on size balance and silhouette score, identifies and verifies an outlier customer, and justifies the final choice of linkage and K. |
| [`07_segmentation_risk_integration.ipynb`](notebooks/07_segmentation_risk_integration.ipynb) | Combines both segmentations with simulated default-risk scores to test whether customer segment predicts risk. |

`reports/` holds the accompanying write-ups — defect logs, a K-Means vs. Hierarchical
Clustering comparison, and an executive recommendation covering the regulatory implications.
`reports/design-rationale/` holds the upfront design thinking: why a neural network over
clustering for default prediction, the proposed architecture, and the library choices behind
the whole pipeline (pandas vs. Polars, scikit-learn vs. TensorFlow/Keras, SHAP vs. LIME).
`artefacts/` holds the key plots referenced below.

## Key results

**Default prediction (neural network).** Corrected model, evaluated on a held-out test set
never touched during training or tuning:
- ROC-AUC: 0.774
- Default-class recall: 0.61 · precision: 0.25 · F1: 0.36
- Average precision: 0.302 (vs. a random baseline of 0.107 given the ~11% default rate)

Accuracy alone was ruled out as a headline metric — a model predicting "repay" for every
applicant would score ~89% while catching zero defaulters. SHAP was used for per-applicant
explainability, directly addressing the NCA's requirement that lenders be able to justify a
credit decline.

**Customer segmentation.** K-Means (K=4, silhouette 0.350) and Hierarchical Clustering with
Ward's linkage (K=4, silhouette 0.234, chosen over average/complete/weighted linkage on
size-balance and silhouette evidence) converge on largely the same segmentation. Hierarchical
Clustering additionally flagged a genuine outlier customer that K-Means could not isolate.

![Hierarchical clustering dendrogram](artefacts/hc_dendrogram.png)
![Linkage method comparison — Ward's](artefacts/linkage_comparison_wards.png)

**Segmentation × risk integration — a negative result, reported honestly.** Neither
segmentation differentiates default risk in any meaningful way: within-segment variance in
predicted default probability is **36–55x larger** than the variance between segment
averages. The segments are driven almost entirely by banking channel (branch/ATM/app/online),
not by financial behaviour or risk.

![Default risk by segment — near-total overlap](artefacts/segment_risk_boxplots.png)

**Recommendation:** treat segmentation and risk scoring as two independent decision axes —
segment drives *how* a customer is reached, the risk score independently drives *whether*
they receive proactive outreach. Two regulatory risks were flagged and mitigated in the
executive report: channel-based segments could act as an unintentional proxy for protected
characteristics (age, geography, income), and the automated risk score falls under POPIA
Section 71, meaning any consequential decision based on it requires human review.

Full reasoning: [`reports/executive_recommendation.md`](reports/executive_recommendation.md)

## Tech stack

Python · TensorFlow/Keras · scikit-learn · pandas · SHAP · SciPy (hierarchical clustering) ·
matplotlib/seaborn

## Running it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```

Notebooks `01` → `02` share saved artefacts (model + test set) and should be run in order.
Notebook `07` is self-contained and regenerates its own data and pipelines internally.

## Notes on the data

All datasets are **synthetic**, generated programmatically inside each notebook to mimic
realistic South African retail-banking data (mixed types, missing values, class imbalance,
provincial and employment-type categories). No real customer data was used at any point.
