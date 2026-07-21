# Problem Framing & Neural Network Architecture Design

# **1. Problem Definition and Framing**

Thuso Bank is suffering losses attributable to defaults on personal
loans and wants to reduce those losses by predicting, at application
stage, which applicants are likely to default. The problem can therefore
be framed as a binary classification task, given a set of historical
loan applicants the model must assign each case a default probability p
∈ \[0, 1\], where p \> threshold triggers a decline or an elevated
interest rate. The primary objective is not simply to reject risk, but
to extend credit fairly and responsibly, a dual obligation reinforced by
the National Credit Act 34 of 2005, which prohibits both reckless
lending and discriminatory credit decisions. South Africa's uneven
income distribution and high household indebtedness across provinces
adds more complexity to the problem (Banking Association South Africa,
n.d.). A model that learns to penalise applicants from lower-income
provinces may be statistically defensible but legally untenable under
the NCA. Given that key features such as employment type, income, and
missed payment history interact in nonlinear ways that a linear model
cannot capture (for example, the effect of missed payments on default
risk is likely to differ substantially across employment types and
income bands), a Neural Network is the suitable model for the problem.
Shi et al. (2022) demonstrate that neural networks are well suited to
this type of binary credit classification task and consistently
outperform traditional logistic regression benchmarks. Solving this
problem means producing a model that can be explained and validated, not
merely one that scores well on held-out data. The four-week timeline
makes scoping conservative from the outset: the model should function as
a decision-support tool informing credit adjudication, with human
oversight retained.

# **2. Data Preparation**

Data preparation is typically the most time-intensive phase of any
machine learning project; for Thuso Bank, where the four-week deadline
leaves no room to revisit this phase, getting it right first time is
critical. Table 1 summarises the available features and their
preprocessing

*Table 1: Feature inventory and preprocessing requirements*

+-----------+------------+-------------------+------------------------+
| **        | **Type**   | **Source System** | **Preprocessing        |
| Feature** |            |                   | Action**               |
+===========+============+===================+========================+
| Monthly   | Numerical  | Core banking      | Z-score                |
| income    | (c         |                   | standardisation,       |
|           | ontinuous) |                   | median imputation      |
+-----------+------------+-------------------+------------------------+
| E         | Ca         | Application       | One-hot encoding       |
| mployment | tegorical\ | system            |                        |
| status    | (nominal)  |                   |                        |
+-----------+------------+-------------------+------------------------+
| Age       | Numerical  | Core banking      | Z-score                |
|           | (c         |                   | standardisation        |
|           | ontinuous) |                   |                        |
+-----------+------------+-------------------+------------------------+
| Loan      | Numerical  | Core banking      | Standardise            |
| amount    | (c         |                   |                        |
|           | ontinuous) |                   |                        |
+-----------+------------+-------------------+------------------------+
| Loan term | Numeric    | Core banking      | Standardise            |
| (months)  |            |                   |                        |
|           | (ordinal)  |                   |                        |
+-----------+------------+-------------------+------------------------+
| Credit    | Numerical  | Credit bureau     | Standardise, median    |
| bureau    | (c         | feed              | imputation             |
| score     | ontinuous) |                   |                        |
+-----------+------------+-------------------+------------------------+
| Missed    | Numeric    | Core banking      | Standardise            |
| payment   | (discrete) |                   |                        |
| count     |            |                   |                        |
+-----------+------------+-------------------+------------------------+
| Other     | Binary     | CRM / core        | Binary encode          |
| products  |            | banking           |                        |
+-----------+------------+-------------------+------------------------+
| Province  | C          | Application       | One-hot encoding (9    |
|           | ategorical | system            | categories)            |
|           | (nominal)  |                   |                        |
+-----------+------------+-------------------+------------------------+

Records are spread across multiple systems and will need to be
consolidated using applicant identifiers before any modelling begins.
Missing credit bureau scores are median imputed, with a binary flag
added since absence may itself signal credit exclusion. Employment
status and province are one-hot encoded to avoid spurious ordinal
rankings (Timbers et al., 2024), and all continuous features are z-score
standardised so that income does not dominate gradient updates by scale
alone (López, 2025). All data handling must comply with POPIA (Act 4 of
2013). The dataset will be split 70/15/15, the validation set is large
enough to tune hyperparameters reliably given the multi-year lending
history, and the test set remains untouched until final evaluation.

# **3. Model Architecture**

After one-hot encoding, province alone adds 8 dummy variables, and
employment status adds n−1 more, where n depends on how many distinct
employment categories appear in the historical data, the input dimension
is likely to sit somewhere between 23 and 30, though exploratory
analysis will confirm this. Dense layers are the natural choice here
since the data has no spatial or sequential structure that would justify
a more specialised architecture. The two hidden layers follow a pyramid
structure with 64 neurons in the first layer and 32 in the second, where
the wider first layer has room to detect complex interactions between
income, employment, and payment history, and the narrower second layer
compresses those patterns before the output; going deeper than this
would be difficult to tune properly in four weeks (Géron, 2022). A
dropout rate of 0.3 after each hidden layer keeps overfitting in check
by randomly switching off 30% of neurons during training (Géron, 2022).
The output is a single sigmoid neuron producing a probability *p* ∈ \[0,
1\], which connects directly into the threshold-based decision mechanism
outlined in section one. The overall design is deliberately
conservative, since a simpler model is easier to validate quickly given
the timeline, and sets the training phase up for a cleaner first run.

*Table 2: Proposed network architecture*

  -------------------------------------------------------------------------
  **Layer**     **Type**    **Neurons**                    **Activation**
  ------------- ----------- ------------------------------ ----------------
  Input         Dense       \~23--30 (post-encoding)       None

  Hidden 1      Dense       64                             ReLU

  Dropout 1     Dropout     Rate = 0.3                     None

  Hidden 2      Dense       32                             ReLU

  Dropout 2     Dropout     Rate = 0.3                     None

  Output        Dense       1                              Sigmoid
  -------------------------------------------------------------------------

# **4. Training the Network**

Binary cross-entropy suits this problem well since the sigmoid output is
a probability and the loss needs to penalise confident wrong
predictions. The bigger concern is class imbalance: default rates in
South African retail lending are low enough that the network can predict
repayment for everyone and still look accurate (Chang et al., 2024);
SMOTE fixes this by generating synthetic default observations through
interpolation, applied inside the training fold only so nothing leaks
into validation (Chawla et al., 2002). Adam at 0.001 converges without
much tuning, which matters under a four-week deadline (Géron, 2022).
Early stopping watches validation loss, halts when it plateaus, and
restores the best weights for evaluation.

# **5. Evaluation**

A model predicting every applicant as non-default would still exceed 90%
accuracy if the default rate sits at 10%, which renders accuracy
uninformative in this context (Chang et al., 2024). AUC-ROC is the
headline metric because it measures how cleanly the model separates
defaulters from repayers across all possible thresholds without needing
one fixed in advance, making it stable under class imbalance consistent
with the imbalance addressed in the preceding section (Fawcett, 2006;
Chang et al., 2024). Recall matters because every missed default is bad
debt the bank absorbs, and precision matters because rejecting
creditworthy applicants costs the bank interest income and risks
breaching the NCA\'s fair lending obligation. These two error types
carry different price tags and finding the right threshold between them
is ultimately a business call, not a statistical one (Fawcett, 2006;
Republic of South Africa, 2005). If the gap between training and
validation loss is large even after dropout and early stopping, the
model has memorised rather than learned, and the architecture needs
revisiting before any results are communicated (Timbers et al., 2024).

# **6. Communication of Results**

Thuso Bank has two distinct audiences: credit officers who need an
actionable probability score to support individual lending decisions,
and senior management or regulators who need consolidated performance
summaries at a portfolio level. The harder problem is explainability,
since neural networks do not produce human-readable reasons for
individual decisions, yet the NCA requires lenders to justify credit
refusals to applicants (Banking Association South Africa, n.d.); SHAP
values can bridge this gap by decomposing each prediction into
per-feature contributions without replacing the model itself (López,
2025). Ultimately the model is a decision-support tool and human
oversight is retained, consistent with the responsible lending framing
established in section one.

**References**

Banking Association South Africa (n.d.) National Credit Act. Available
at:
https://banking.org.za/consumer-information/consumer-information-legislation/national-credit-act/
(Accessed: \[6 June 2026\]).

Chang, V., Xu, Q.A., Akinyemi, B.O., Olufemi, A.M. and Abdullatif, A.B.
(2024) \'Credit Risk Prediction Using Machine Learning and Deep
Learning: A Study on Credit Card Customers\', Risks, 12(11), p. 174.
Available at: https://www.mdpi.com/2227-9091/12/11/174 (Accessed: \[5
June 2026\]).

Chawla, N.V., Bowyer, K.W., Hall, L.O. and Kegelmeyer, W.P. (2002)
\'SMOTE: Synthetic Minority Over-sampling Technique\', Journal of
Artificial Intelligence Research, 16, pp. 321--357.

Fawcett, T. (2006) \'An introduction to ROC analysis\', Pattern
Recognition Letters, 27(8), pp. 861--874.

Géron, A. (2022) Hands-On Machine Learning with Scikit-Learn, Keras and
TensorFlow. 3rd edn. Sebastopol, CA: O\'Reilly Media.

López, D. (2025) The Big Book of Data Science (Part 1). Quarto.
Available at: https://thebigbookofdatascience.com (Accessed: \[6 June
2026\]).

Protection of Personal Information Act 4 of 2013 (South Africa).
Government Gazette No. 37067. Pretoria: Government Printer.

Republic of South Africa (2005) National Credit Act 34 of 2005.
Government Gazette No. 28619. Pretoria: Government Printer.

Shi, S., Tse, R., Luo, W., D\'Addona, S. and Pau, G. (2022) \'Machine
learning-driven credit risk: a systemic review\', Neural Computing and
Applications, 34, pp. 14327--14339.

Timbers, T., Campbell, T., Lee, M., Ostblom, J. and Heagy, L. (2024)
Data Science: A First Introduction with Python. Boca Raton, FL: CRC
Press. Available at: https://python.datasciencebook.ca (Accessed: \[5
June 2026\]).
