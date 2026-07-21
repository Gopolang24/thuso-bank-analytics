# K-Means Segmentation: Conceptual Q&A

1.  **Supervised versus Unsupervised Learning and the Evaluation
    Problem**

In Part A, the model had something to aim for. Every customer in the
training data came with a known outcome they defaulted or they did not.
That made it possible to measure performance in concrete terms.
Precision, recall, and F1-score all compare predictions against real
answers (Géron, 2022).

Segmentation has no such anchor. Customers do not arrive pre-sorted into
groups, so there is no way to check whether the algorithm got it right.
The silhouette score gives some guidance; it measures how cleanly
separated the clusters are internally but a score of 0.35 does not
confirm that four meaningful groups genuinely exist in the data. It just
means K=4 worked better than the other values tried (Rousseeuw, 1987).
In supervised learning, a good result means accurate predictions. In
unsupervised learning, it means defensible structure, and that is a much
harder standard to pin down.

It is also worth noting that K-Means will always produce exactly K
clusters, even when no real groupings exist in the data (MacQueen,
1967). The algorithm simply divides whatever it is given. It will never
say the segmentation is artificial.

Two decisions in this analysis were made to guard against that. K was
chosen from evidence rather than assumption, K=4 returned the highest
silhouette score of 0.3548 across the full range tested. And when the
profile table showed that the clusters are separated mainly by channel
preference rather than any financial difference, that was reported as it
is rather than treated as a more meaningful finding than the numbers
support.

2.  **Risks of Using Segments for Differentiated Customer Treatment in
    the South African Context**

The first risk is proxy discrimination. Channel access in South Africa
is deeply unequal. Many customers in rural areas and townships use ATMs
simply because affordable data and smartphones are not a realistic
option for them. This means the ATM Dependents segment is likely to
reflect geography and income as much as genuine banking preference. If
Thuso Bank designs weaker retention offers for this group, it could end
up treating historically disadvantaged customers less favourably without
realising it. The Financial Services Board\'s Treating Customers Fairly
Roadmap is clear that institutions must serve all customer groups
equitably, and a segmentation that quietly reproduces inequality would
fall short of that standard (FSB, 2011).

The second risk is one of permanence. Segments tend to stick. A customer
labelled an Online Explorer will receive online-focused offers, which
means they are unlikely to ever discover products designed for other
segments. Their relationship with the bank then stays shaped by who they
were when the data was collected, not who they could become. In South
Africa, where millions of people are still building their first proper
banking relationship, locking customers into low-value segments based on
early behaviour could do real harm to their long-term financial
inclusion (Demirgüç-Kunt et al., 2022).

3.  **When Hierarchical Clustering Might Have Served Marketing Better
    Than K-Means**

With K-Means, you have to commit to a number of clusters before you have
looked at the data properly. The elbow plot and silhouette scores help,
but there is still a judgment call involved. Agglomerative hierarchical
clustering takes a different approach entirely. Rather than forcing
customers into a preset number of boxes, it builds up a tree diagram
called a dendrogram showing how similar customers gradually group
together. Once you have that picture in front of you, you can decide
where to draw the line based on what the data is actually telling you,
not what you assumed before you started (Géron, 2022).

For a bank like Thuso Bank, this would have come in handy if the team
thought some of their segments might be hiding smaller groups worth
targeting separately. Take the App Naturals for instance. That group
probably contains both younger customers who live on the app and older
customers who use it occasionally out of convenience. Their needs are
quite different, but K-Means puts them in the same bucket and moves on.
With hierarchical clustering, that split would show up in the tree, and
the team could choose to work at the four-segment level for broad
campaigns or zoom into something more granular when the budget allows.

The one real drawback is that it gets slow with large amounts of data,
since it has to calculate how similar every customer is to every other
one. For 3,000 customers that is fine, but it would not hold up as well
if the bank wanted to run this across its entire book.

**References**

Demirgüç-Kunt, A., Klapper, L., Singer, D. and Ansar, S. (2022) *The
Global Findex Database 2021: Financial Inclusion, Digital Payments and
Resilience in the Age of COVID-19*. Washington DC: World Bank. Available
at: <https://www.worldbank.org/en/publication/globalfindex> (Accessed:
25 June 2026).

Financial Services Board (2011) *Treating Customers Fairly: The
Roadmap*. Pretoria: Financial Services Board. Available at:
<https://www.fscamymoney.co.za/Treating%20Customers%20Fairly/TCFRoadmapFinal231Mar2011.pdf>
(Accessed: 25 June 2026).

Géron, A. (2022) *Hands-on Machine Learning with Scikit-Learn, Keras and
TensorFlow*. 3rd edn. Sebastopol: O\'Reilly Media.

MacQueen, J. (1967) \'Some methods for classification and analysis of
multivariate observations\', *Proceedings of the Fifth Berkeley
Symposium on Mathematical Statistics and Probability*, 1, pp. 281-297.

Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B.,
Grisel, O., Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V.,
Vanderplas, J., Passos, A., Cournapeau, D., Brucher, M., Perrot, M. and
Duchesnay, E. (2011) \'Scikit-learn: machine learning in Python\',
*Journal of Machine Learning Research*, 12, pp. 2825-2830. Available at:
<https://jmlr.org/papers/v12/pedregosa11a.html> (Accessed: 25 June
2026).

Rousseeuw, P.J. (1987) \'Silhouettes: a graphical aid to the
interpretation and validation of cluster analysis\', *Journal of
Computational and Applied Mathematics*, 20, pp. 53-65.
