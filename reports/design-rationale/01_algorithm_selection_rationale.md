# Algorithm Selection: Neural Networks vs K-Means vs Hierarchical Clustering

  ---------------------------------------------------------------------------------
                          **Neural          **K-Mean            **Hierarchical
                          Networks**        Clustering**        Clustering**
  ----------------------- ----------------- ------------------- -------------------
  **Data requirements  \  It requires       K- Mean Clustering  Also unsupervised
  (what data is needed to labelled data     classifies data     (no labels needed).
  train the algorithm,    when working on   through             It groups data in a
  what format does the    supervised        partitioning it     tree like diagram
  data have to come       leaning tasks     into K              called Dendrogram
  in?)**                  such as           clusters(groups),   based on
                          classification or no labels required  similarity. Works
                          regression. It    and that makes it   with numerical
                          performs          Unsupervised        data; distance or
                          mathematical      learning model. It  similarity metrics
                          computation       works with mean     must be chosen
                          across layers     values therefore    (e.g. Euclidean,
                          which implies     data must be        Manhattan, cosine).
                          that it works     numeric. Because it Unlike K-means, it
                          with numerical    works with mean     does not require k
                          values. If the    values (centroids), to be specified
                          datasets contain  it is sensitive to  upfront. It is
                          non-numerical     outliers, so        sensitive to scale
                          values, it should normalisation is    and outliers
                          be converted to   essential to ensure because distance
                          numerical using   that each variable  matrices are
                          necessary         contributes equally distorted when
                          techniques such   to how clusters are features are on
                          as one-hot        formed.             different scales.
                          encoding. The                         
                          quality of the                        
                          data has an                           
                          impact on the                         
                          model's                               
                          performance, and                      
                          therefore careful                     
                          data                                  
                          preprocessing                         
                          steps should be                       
                          taken.                                

  **Complexity  \         Highly Complex.   Relatively simple   Moderate
  (how easy/difficult is  Their             to implement but    complexity. It
  it to set up the        architecture      requires one to     produces a visual
  algorithm for different comprises         determine k upfront representation of
  domains)**              multiple stacked  and that is the     how clusters merge
                          layers, where     main challenge. It  called dendrogram,
                          greater depth     struggles with      which also aid
                          determines level  irregular shapes or interpretability.
                          of abstraction    varying cluster     With guidance of
                          the model can     densities, however  measures such as
                          capture. The      well on             the inconsistency
                          complexity begins well-separated,     coefficient, the
                          before training,  roughly spherical   analyst must decide
                          as practitioners  clusters.           where to cut the
                          must make domain                      tree to define
                          informed                              final clusters and
                          decisions                             that makes it
                          regarding                             difficult to
                          architecture.                         interpret.
                          Training occurs                       
                          through                               
                          backpropagation                       
                          which makes                           
                          neural networks                       
                          computationally                       
                          intensive and                         
                          difficult to                          
                          interpret.                            

  **Computing             Computationally   Lightweight         Hierarchical
  resources  \            intensive,        compared to neural  clustering is more
  (What kind of computing especially for    networks. Scales    computationally
  resources               deep networks.    reasonably well     expensive than
  are required for        GPUs are often    with data size,     K-Means, especially
  training/inference)**   used for training though performance  for large datasets
                          because they      degrades on very    time complexity is
                          require           high-dimensional    O(n²) and O(n^3^)
                          significant       data. Suitable for  in the worst case,
                          memory and        standard hardware   making it
                          processing power. in most practical   impractical for
                          Making            scenarios.          very large
                          predictions after                     datasets. Better
                          training is                           suited to
                          faster but still                      small-to-medium
                          resource                              datasets.
                          dependent. It                         
                          needs large                           
                          amount of memory                      
                          because model                         
                          weights and data                      
                          batch are kept in                     
                          memory                                
                          simultaneously.                       
                          Training can take                     
                          hours to days                         
                          depending on                          
                          dataset size and                      
                          architecture.                         

  **Applicable problem    It is used to     Customer            Hierarchical
  domains \               solve             segmentation,       clustering is well
  (what type of problem   classification,   market research,    suited to gene
  domains is this         regression, image anomaly detection,  expression
  algorithm most suited   recognition, NLP, document grouping.  analysis, document
  to?)**                  fraud detection,  Best suited to      grouping, customer
                          credit scoring    exploratory         profiling, and
                          problems. Best    analysis where you  exploratory data
                          suited to         want to discover    analysis. Useful
                          problems with     natural groupings   when you want to
                          large datasets    in unlabeled data   understand the
                          and complex       is not ideal for    hierarchical
                          non-linear        predicting a        structure of data
                          relationships.    specific output     rather than
                                            variable.           predicting labels.
                                                                It is particularly
                                                                valuable when the
                                                                number of clusters
                                                                is unknown upfront.
  ---------------------------------------------------------------------------------

**Final recommendation  **

Transaction classification is really just putting transactions into
buckets that already have names, groceries, rent, fraud, and so on. The
bucket names have to be decided before training starts, and the model
needs old transactions with the correct label already attached. Without
both, the model has nothing to learn from.

That knocks out K-Means and Hierarchical Clustering. Both spot patterns
and group similar things together, but they cannot tell you what those
groups mean in the real world. A person still has to look at the output
and decide what each group represents. The model picked up on structure,
but the label never came from it.

Neural Networks are the better fit. They train on labelled examples,
handle messy overlapping patterns well, and hold up at scale. The honest
pushback is that newer transaction types might not have much labelled
history yet, so clustering could help flag those early. That is a short
term gap though, not a dealbreaker. As those transactions accumulate and
get labelled, the model gets updated. Clustering helps in the discovery
phase, but for actual classification, Neural Networks are the right
call.
