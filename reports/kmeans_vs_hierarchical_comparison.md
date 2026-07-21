# Comparing Hierarchical Clustering and K-Means Segmentations

a.  **Comparison: HC vs. K-Means**

Both methods converge on the same underlying story: four segments of
near-identical size (Ward\'s HC: 588/581/578/1,253; K-Means:
588/623/581/1,208), and both dominated by primary channel rather than
customer behaviour. Behavioural features, average balance, transaction
count, app logins, products held, show minimal variation across clusters
in both profile tables, and both produce nearly identical PCA-explained
variance (31.6% for HC, 31.5% for K-Means), since both methods operate
on the same encoded, standardised feature space.

This agreement is not independent validation of a genuine customer
typology. Both algorithms were fit on the same one-hot encoded,
standardised features, and the channel-dominance pattern is consistent
with a known interaction between low-positive-rate binary columns and
feature standardisation: imbalanced dummy variables receive small
standard deviations, inflating their standardised distance relative to
continuous behavioural features. Two algorithms with different
optimisation objectives, MacQueen\'s (1967) iterative centroid
reassignment versus Ward\'s (1963) variance-minimising agglomeration,
reaching the same conclusion is normally strong evidence of real
structure. Here, it is evidence of a shared preprocessing artefact
rather than independent confirmation, since both methods inherited the
identical distortion at the input stage rather than discovering it
separately.

b.  **Dendrogram insight K-Means cannot provide**

Customer 1781, average balance R89,448.42, the dataset maximum, was
isolated as an unmergeable singleton by single, average, and weighted
linkage independently. This is structural information K-Means cannot
produce. MacQueen\'s (1967) algorithm assigns every point to its nearest
of exactly K centroids by construction; there is no mechanism for a
point to be flagged as not belonging to any cluster, only for it to be
forced into whichever centroid is least distant. An extreme outlier is
therefore silently absorbed, with no signal in K-Means\'s output that
anything unusual occurred.

This matters directly for the director\'s original question, how
segments relate to each other. A dendrogram does not only group
customers; an unmerged singleton is itself information about structure,
evidence that this customer is genuinely unlike anyone else in the base,
not merely on the edge of an existing group. K-Means\'s fixed-K,
forced-assignment design cannot surface this distinction; it can only
report which of four groups the customer happened to land in.

c.  **Recommendation**

A combination of both methods is recommended: K-Means for operational
deployment, hierarchical clustering as a periodic diagnostic layer.
Section (a)\'s near-parity in segment structure rules out recommending
one method as more accurate than the other. Section (b)\'s finding is
categorical rather than incremental, K-Means cannot flag non-membership
at all, so hierarchical clustering\'s outlier-detection capability
cannot be treated as a minor addition to K-Means; it serves a distinct
business need.

K-Means offers a fixed segment count, low computational cost, and
straightforward consumption by a campaign tool on a recurring basis,
suited to routine targeting. Hierarchical clustering should be re-run
periodically, or when the customer base changes materially, to catch
outliers like customer 1781 before automated targeting absorbs them, and
to verify segment stability, supported by Ward\'s convergent internal
diagnostics (Ward, 1963). Both methods\' shared channel-dominance
limitation should be disclosed to the marketing team regardless of which
is deployed operationally.

**References**

MacQueen, J. (1967) \'Some methods for classification and analysis of
multivariate observations\', Proceedings of the Fifth Berkeley Symposium
on Mathematical Statistics and Probability, 1, pp. 281--297.

Ward, J.H. (1963) \'Hierarchical grouping to optimize an objective
function\', Journal of the American Statistical Association, 58(301),
pp. 236--244.
