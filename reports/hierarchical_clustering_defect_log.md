# Hierarchical Clustering: Defect Log

  -----------------------------------------------------------------------------------------------------------------------
  **\#**   **Defect**        **Line(s) in buggy script**                 **Why it\'s a problem for  **Fix**
                                                                         marketing segmentation**   
  -------- ----------------- ------------------------------------------- -------------------------- ---------------------
  1        Rows with missing customers = customers.dropna()              Removes 90 customers       Median imputation on
           avg_balance                                                   outright if these are not  avg_balance,
           dropped instead                                               missing at random (e.g.    retaining all 3,000
           of imputed                                                    new customers without a    customers
                                                                         full statement cycle), a   
                                                                         real subgroup gets         
                                                                         silently excluded from the 
                                                                         segmentation the marketing 
                                                                         team relies on             

  2        Nominal field     LabelEncoder import +                       Imposes a false numeric    One-hot encoding via
           label-encoded as  le.fit_transform(\...)                      distance between unordered pd.get_dummies(),
           ordinal integer                                               categories                 drop_first=True
                                                                         (branch/atm/app/online),   
                                                                         distorting linkage from    
                                                                         the first merge onward     

  3        Identifier column X = customers.values                        customer_id has no         Explicit feature_cols
           included as a                                                 behavioural meaning it     list excluding
           clustering                                                    reflects signup order, not customer_id
           feature                                                       customer activity. A       
                                                                         \"cluster\" built partly   
                                                                         on ID proximity is not     
                                                                         actionable for a marketing 
                                                                         campaign; it\'s noise      
                                                                         dressed up as a segment    

  4        No                Absent entirely from buggy script           Features on different      StandardScaler fit on
           standardisation                                               scales are not equally     X_raw, producing
           before distance                                               weighted large-magnitude   X_scaled
           computation                                                   features dominate distance 
                                                                         regardless of actual       
                                                                         relevance                  

  5        Single linkage    Z = linkage(X, method=\"single\",           Single linkage merges on   Switched to Ward\'s
           used, causing     metric=\"euclidean\")                       nearest-point proximity,   linkage, replacing
           chaining                                                      letting a thin bridge of   the chaining
                                                                         points chain an entire     mechanism with
                                                                         dense region into one      variance-minimising
                                                                         giant cluster this         merges. Cophenetic
                                                                         produced the 2909-vs-1     correlation of 0.569
                                                                         split, one \"everyone\"    confirms chaining is
                                                                         segment and one outlier,   resolved, though
                                                                         not usable segmentation    distance-structure
                                                                         output for a marketing     preservation is
                                                                         campaign                   moderate this
                                                                                                    tradeoff is
                                                                                                    investigated further
                                                                                                    against average and
                                                                                                    complete linkage in
                                                                                                    Q2

  6        Dendrogram        fig, ax = plt.subplots(figsize=(6, 3)) /    At p=5, one leaf swallowed Enlarged figure
           illegible         dendrogram(Z, truncate_mode=\"lastp\", p=5, 2,906 of 3,000 customers   (14×6), p=40 chosen
           undersized        ax=ax)                                      this wasn\'t just          empirically by
           figure,                                                       unlabelled, it was single  comparing rendered
           over-aggressive                                               linkage\'s chaining        output at 20/30/40/50
           truncation (p=5),                                             pathology (Defect 5) being for leaf legibility
           no axis labels                                                visually papered over      and top-level branch
                                                                         rather than exposed.       visibility, rotated
                                                                         Combined with a tiny       leaf labels, labelled
                                                                         figure and no axis labels, axes, leaf-count sum
                                                                         the director had no way to verified against
                                                                         see group relationships or 3,000.
                                                                         interpret distance,        color_threshold=0 set
                                                                         defeating the entire       explicitly to
                                                                         reason for choosing        suppress SciPy\'s
                                                                         hierarchical clustering    default
                                                                         over K-Means               0.7×max(distance)
                                                                                                    colour partition,
                                                                                                    which would otherwise
                                                                                                    visually imply a
                                                                                                    4-cluster decision
                                                                                                    before any diagnostic
                                                                                                    evidence supports it.
                                                                                                    Colour-by-cluster
                                                                                                    reinstated once K is
                                                                                                    chosen

  7        Meaningless       plt.scatter(customers\[\"customer_id\"\],   customer_id reflects       Replaced with a PCA
           visualisation     customers\[\"avg_balance\"\],               signup/generation order,   projection of the
           axes customer_id  c=customers\[\"hc_segment\"\],              not customer behaviour the full standardised
           (arbitrary        cmap=\"tab10\", s=8)                        same defect as including   feature space, where
           identifier)                                                   it as a clustering feature spatial proximity
           plotted against                                               (row 3), now surfacing at  reflects genuine
           avg_balance                                                   the visualisation layer.   multi-dimensional
                                                                         The x-axis carries no      similarity. PC1 =
                                                                         relational information, so 15.8%, PC2 = 15.7%,
                                                                         any apparent structure in  combined = 31.6%
                                                                         the plot is meaningless    explained variance
                                                                         for interpreting how       reported explicitly a
                                                                         segments relate, defeating modest combined
                                                                         the director\'s original   figure (matching the
                                                                         request                    K-Means baseline\'s
                                                                                                    own 31.5%), so the 2D
                                                                                                    view is read as
                                                                                                    illustrative of
                                                                                                    relative positioning,
                                                                                                    not a complete
                                                                                                    picture of cluster
                                                                                                    separation. K=4 used
                                                                                                    in the final version
                                                                                                    is diagnostically
                                                                                                    justified, not a
                                                                                                    placeholder

  8        Cluster count     labels = fcluster(Z, t=2,                   Asserting a cut with no    K=4 chosen from two
           fixed at an       criterion=\"maxclust") comment reads        supporting evidence meant  convergent,
           arbitrary t=2     \"marketing said \'a few groups\'\"         the resulting segmentation independent
           with no                                                       couldn\'t be defended if   diagnostics:
           justification                                                 the director asked why 2   dendrogram gap
                                                                         groups and not 3, 4, or 6  inspection (the 67→37
                                                                         the number was chosen      gap, \~2.5--10x
                                                                         before any diagnostic      larger than any other
                                                                         existed to check it        gap in the tree) and
                                                                         against. Compounded by     a silhouette sweep
                                                                         chaining (defect 5), the   across K=2--10 (peak
                                                                         actual output was one      at K=4, 0.234, within
                                                                         dominant cluster and one   a close {3,4,5}
                                                                         outlier, not a usable      plateau, sharp
                                                                         segmentation               sustained drop from
                                                                                                    K=6 onward).
                                                                                                    Cross-validated
                                                                                                    against the K-Means
                                                                                                    baseline\'s
                                                                                                    independent
                                                                                                    silhouette peak at
                                                                                                    K=4 (\~0.243),
                                                                                                    supporting that this
                                                                                                    K reflects genuine
                                                                                                    data structure rather
                                                                                                    than an artefact of
                                                                                                    either algorithm
  -----------------------------------------------------------------------------------------------------------------------
