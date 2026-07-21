# Hierarchical Clustering Pipeline: Linkage Comparison, Cluster Selection & Segment Profiling

1.  **Introduction**

This report presents a hierarchical clustering segmentation of Thuso
Bank\'s personal-loan customer base, building on the corrected
preparation pipeline from Q1. Three linkage methods were compared, one
was selected on converging evidence, a cluster count was chosen
defensibly, and the resulting segments were profiled and named.

2.  **Linkage Method Comparison**

Ward\'s, average, and complete linkage were compared on the identical
standardised feature matrix, with metric=\"euclidean\" held constant,
isolating linkage method as the only variable and satisfying Ward\'s
mathematical requirement for Euclidean distance.

**Table 1: Cophenetic correlation coefficients**

  -----------------------------------------------------------------------
  **Method**            **Cophenetic correlation**
  --------------------- -------------------------------------------------
  Ward\'s               0.569

  Average               0.629

  Complete              0.417
  -----------------------------------------------------------------------

Cophenetic correlation alone favours average linkage, but it measures
only whether merge height tracks true pairwise distance, not whether the
resulting partition is usable. Figures 1--3 show the three dendrograms.
Average linkage\'s tree (Figure 2) shows a compressed merge-height scale
(0 to 7.2, versus Ward\'s 0 to 82) and several singleton leaves absorbed
late into the tree, the visual signature of chaining.

![](media/image1.png){width="4.5in" height="1.9288057742782152in"}

Figure 1: Ward's linkage dendrogram

![](media/image2.png){width="4.5in" height="1.9288057742782152in"}

Figure 2: Average linkage dendrogram

![](media/image3.png){width="4.5in" height="1.9288057742782152in"}

Figure 3: Complete linkage dendrogram

**Table 2: Silhouette and size-balance evidence, best K per method
(flags: dominant cluster above 70%; minimum segment below 30)**

  ---------------------------------------------------------------------------------
  **Method**   **Best   **Silhouette**   **Dominant %** **Min.          **Flags**
               K**                                      segment**       
  ------------ -------- ---------------- -------------- --------------- -----------
  Ward\'s      4        0.234            41.8           578             None

  Average      3        0.275            99.7           1               Both

  Complete     3        0.069            47.3           278             None
  ---------------------------------------------------------------------------------

Average\'s high silhouette is inflated by outlier structure: 99.7% of
customers sit in one cluster, with the remainder split into clusters of
7 and 1. Complete linkage clears both size-balance thresholds, like
Ward\'s, but its silhouette (0.069 at best) remains an order of
magnitude below Ward\'s (0.234), indicating poor cluster separation
despite balanced sizes.

Selected method: Ward\'s linkage, the only method combining
threshold-clearing size balance with a silhouette score free of known
distortion.

3.  **Cluster Count Selection**

The largest gap in Ward\'s dendrogram sits between merge heights 67 and
37, roughly 2.5 to 10 times larger than any other gap, corresponding to
four clusters. Below this point the merges (37 to 29) are too close
together for gap inspection alone to discriminate between K=3, K=4, and
K=5.

**Table 3: Silhouette scores, Ward\'s linkage**

  -----------------------------------------------------------------------
  **K**           **Silhouette**
  --------------- -------------------------------------------------------
  3               0.225

  4               0.234

  5               0.224
  -----------------------------------------------------------------------

Silhouette peaks at K=4, resolving the ambiguity gap inspection left
open. Complete linkage also clears both size-balance thresholds at K=4,
but its silhouette (0.059) remains an order of magnitude below Ward\'s
(0.234), the same distinguishing evidence used to select Ward\'s in
Section 2. This confirms K=4 is independently supported here, not
assumed from a prior analysis.

**Selected cluster count: K=4.**

4.  **Cluster Profiles and Segment Names**

**Table 4: Cluster profile, original units**

  -----------------------------------------------------------------------------------
  **Segment**   **Avg.       **Monthly   **App      **Products   **Tenure     **n**
                balance      txns**      logins**   held**       (months)**   
                (R)**                                                         
  ------------- ------------ ----------- ---------- ------------ ------------ -------
  1             17,860.1     14.2        22.4       3.0          126.4        588

  2             18,498.0     14.1        21.8       3.1          116.3        581

  3             15,196.6     14.2        21.9       3.0          126.5        578

  4             18,244.9     14.2        22.2       3.1          118.8        1,253
  -----------------------------------------------------------------------------------

Each segment maps almost exactly to one primary channel, with
behavioural features near-flat across segments (average balance varies
by only \~18%). Segments 1 through 3 are perfectly pure on their
respective channel; Segment 4 is the only impure segment, with a \~4%
online-channel minority. Names reflect channel usage accordingly:

-   Segment 1 (n=588): ATM-Primary Customers

-   Segment 2 (n=581): Branch-Primary Customers

-   Segment 3 (n=578): Online-Primary Customers

-   Segment 4 (n=1,253): App-Primary Customers, disproportionately
    large, with a \~4% online-channel minority

Limitation: This channel-dominant pattern is consistent with a known
interaction between one-hot encoding and standardisation:
low-positive-rate binary columns receive small standard deviations,
inflating their standardised distance relative to continuous behavioural
features. This is a preprocessing artefact rather than a discovered
typology, and should be disclosed alongside the segmentation. The
identical pattern in the K-Means baseline is not independent
confirmation, since both methods share the same encoded feature set.

![](media/image4.png){width="4.5in" height="3.3784995625546808in"}

Figure 4: PCA projection of final segmentation, Ward\'s linkage, K=4

Figure 4 shows four largely separated clusters (31.6% combined explained
variance), with one exception: a pocket of App-Primary points overlaps
the Online-Primary cluster, consistent with Segment 4\'s \~4% online
minority.

5.  **Stability Check**

Average and complete linkage were disqualified on the evidence in
Section 2. Weighted linkage was tested as a fourth candidate; it trips
the minimum-segment threshold at every K (3 to 5), driven by a single
customer (index 1781, balance R89,448.42, the dataset maximum) forming
an unmerged singleton at every cut level. This same customer
independently forms average linkage\'s singleton cluster at K=3,
confirmed directly from cluster labels. No defensible second linkage
method was identified; Ward\'s stability rests on convergence of its own
internal diagnostics rather than agreement from a second method.

6.  **Conclusion**

Ward\'s linkage with K=4 is selected on converging diagnostic evidence,
with no viable alternative producing a comparably supported
segmentation. The result is usable for marketing purposes but materially
limited by channel dominance rather than behavioural differentiation, a
preprocessing artefact that should be disclosed alongside the
segmentation. Customer 1781 should be excluded from automated segment
assignment and handled separately.
