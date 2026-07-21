# Tooling & Library Choices

**1. Data Preparation**

Thuso Bank\'s data spans multiple internal systems, contains missing
values, and mixes numeric fields like income and credit scores with
categorical variables like employment type and province. Two libraries
that can handle this work are pandas and Polars. Polars is faster on
very large datasets, built on Apache Arrow for high-performance
processing (Polars Development Team, n.d.), but several years of
historical lending records are unlikely to reach the scale at which
Polars\' speed advantage becomes decisive. pandas is the better choice
for this case study: it integrates natively with scikit-learn for
pipeline consistency across later phases, provides well-documented
missing value methods like fillna() and isnull() that are directly
relevant given the incomplete bureau data (pandas Development Team,
n.d.), and carries a lower learning curve that matters most when the
team has only four weeks to deliver (McKinney, 2022). The cleaned
DataFrame produced here feeds directly into the model architecture
phase.

**2. Model Architecture**

With the cleaned DataFrame in hand, the focus shifts to defining the
network architecture. Two libraries make this possible: scikit-learn\'s
MLPClassifier and TensorFlow/Keras. TensorFlow/Keras is genuinely
powerful and handles complex custom architectures well, but it is built
for problems involving images, audio, and text where that complexity
earns its place. For a binary classification task on structured tabular
data like Thuso Bank\'s loan records, that level of complexity works
against the team since every layer, compiler, optimiser, and callback
needs to be configured manually before any training can begin.
scikit-learn\'s MLPClassifier is a much better fit here because it was
designed for exactly this kind of structured classification problem
(Pedregosa et al., 2011), slots neatly into the pandas pipeline already
in place, and comes with sensible defaults that mean the team can have a
working model running without spending days on configuration. The key
parameters are still configurable as needed, including the sigmoid
activation that suits the binary default/no-default probability output,
but the starting point is usable rather than blank (scikit-learn
Developers, n.d.). The architecture settled on here gets handed straight
to the training phase.

**3. Training the Network**

Once the architecture is in place, the model needs to actually learn
from the data. Two libraries can handle this: PyTorch and scikit-learn.
PyTorch is genuinely impressive when the problem calls for it. Full
control over training loops, gradient handling, and optimisation gives
researchers exactly the flexibility they need for complex deep learning
work. But this project is not that. Thuso Bank\'s loan records are
structured rows and columns of financial data, and a binary question
about whether someone will default does not need a hand-coded training
loop to answer it. scikit-learn\'s fit() method gets the job done in a
single call, keeps everything consistent with the architecture phase
that came before it, and leaves the team free to focus on the results
rather than the plumbing (Géron, 2022; scikit-learn Developers, n.d.).
Training done, the next question is whether the model actually performs
as needed.

**4. Evaluation**

With the model trained, the focus shifts to whether it actually works
for Thuso Bank\'s specific problem. This is where metric choice matters
more than it might seem. Loan defaults are rare, so a model that
predicts repayment for every applicant can still look highly accurate on
paper while catching zero actual defaulters. That makes accuracy
meaningless here and puts the emphasis squarely on metrics like AUC-ROC,
precision, recall, and F1 that are designed to handle exactly this kind
of imbalance. Two libraries offer this: scikit-learn\'s metrics module
and yellowbrick. yellowbrick produces genuinely useful visual
diagnostics and is worth knowing about for exploratory work, but it is a
visualisation wrapper that sits on top of scikit-learn rather than
replacing it. scikit-learn\'s metrics module provides
classification_report(), roc_auc_score(), and confusion_matrix()
directly, requires no additional dependency, and keeps the pipeline
consistent with every phase that came before it (scikit-learn
Developers, n.d.). The roc_auc_score() function is particularly relevant
here since AUC measures how well the model separates defaulters from
repayers across all thresholds, not just at a fixed cut-off
(scikit-learn Developers, n.d.). The evaluation results feed directly
into how findings are communicated to the bank.

**5. Communication of Results**

With evaluation complete, the findings need to be presented in a way
that actually lands with the people who matter. Two visualisation
libraries are relevant here, matplotlib and seaborn. matplotlib is the
foundation that most Python visualisation is built on, and it is capable
of producing almost anything given enough configuration (Hunter, 2007).
seaborn is built directly on top of it but produces cleaner, more
readable statistical charts with considerably less code, which matters
when the audience is bank stakeholders rather than data scientists
(Waskom, 2021). For presenting model performance to a credit committee,
seaborn gets to publication-ready faster. The most important choice in
this section is between SHAP and LIME for model explainability. LIME
explains individual predictions through local approximation, but its
explanations can shift between runs, which is a real problem in a
regulated lending environment where consistency matters. SHAP is
grounded in game theory and produces stable, theoretically sound feature
attributions that show exactly why a specific applicant was flagged as a
default risk (Lundberg and Lee, 2017). Under South Africa\'s National
Credit Act, lenders must be able to justify credit decisions to
applicants, and SHAP provides the kind of individual-level explanation
that makes that possible in practice (Republic of South Africa, 2005).
LIME acknowledges the same need but cannot match SHAP\'s reliability
(Ribeiro et al., 2016). Explainability is not a technical nicety here;
it is what responsible lending looks like in practice.

**References**

Géron, A. (2022). *Hands-On Machine Learning with Scikit-Learn, Keras,
and TensorFlow*. 3rd ed. Boston: O\'Reilly Media.

Hunter, J.D. (2007). Matplotlib: A 2D graphics environment. *Computing
in Science and Engineering*, 9(3), pp. 90--95.

Lundberg, S.M. and Lee, S.I. (2017). A unified approach to interpreting
model predictions. *Advances in Neural Information Processing Systems*,
30.

McKinney, W. (2022). *Python for Data Analysis: Data Wrangling with
Pandas, NumPy, and IPython*. 3rd ed. Boston: O\'Reilly Media.

pandas Development Team (n.d.). *Working with missing data*. Available
at:
<https://pandas.pydata.org/pandas-docs/stable/user_guide/missing_data.html>
\[Accessed 11 June 2026\].

Pedregosa, F., Varoquaux, G., Gramfort, A. et al. (2011). Scikit-learn:
Machine learning in Python. *Journal of Machine Learning Research*, 12,
pp. 2825--2830.

Polars Development Team (n.d.). *Polars documentation*. Available at:
<https://pola.rs> \[Accessed 17 June 2026\].

Republic of South Africa (2005). *National Credit Act 34 of 2005*.
Pretoria: Government Printer.

Ribeiro, M.T., Singh, S. and Guestrin, C. (2016). Why should I trust
you? Explaining the predictions of any classifier. *Proceedings of the
22nd ACM SIGKDD International Conference on Knowledge Discovery and Data
Mining*, pp. 1135--1144.

scikit-learn Developers (n.d.). *Metrics and scoring: quantifying the
quality of predictions*. Available at:
<https://scikit-learn.org/stable/modules/model_evaluation.html>
\[Accessed 11 June 2026\].

scikit-learn Developers (n.d.). *MLPClassifier*. Available at:
<https://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPClassifier.html>
\[Accessed 11 June 2026\].

scikit-learn Developers (n.d.). *Neural network models (supervised)*.
Available at:
<https://scikit-learn.org/stable/modules/neural_networks_supervised.html>
\[Accessed 11 June 2026\].

Waskom, M.J. (2021). Seaborn: Statistical data visualization. *Journal
of Open Source Software*, 6(60), p. 3021.
