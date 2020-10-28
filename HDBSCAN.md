reference : 

[1] good illustration with core concepts about HDBSCAN

https://towardsdatascience.com/understanding-hdbscan-and-density-based-clustering-121dbee1320e


A rough sketch of the HDBSCAN’s implementation goes as follows:

*  Compute the core distances per points
*     Use the mutual_reachability(a, b) as a distance metric for each a, b
*     Construct a minimum spanning tree
*     Prune the tree
*     Choose the clusters using “excess of mass”

**Compute the core distances per point**

This basically is the way we “estimate the underlying pdf”

**Minimum spanning tree using mutual reachability distance**

The mutual reachability distance is a summary at what level of 𝜆 two points together will connect. This is what we use as a new metric.

Building the minimum spanning tree is equivalent to single linkage clustering in 𝜆-space, which is equivalent to iterating through every possible level-set and keeping track of the clusters.
Prune the resulting tree

Briefly, since what we have is just an estimate PDF, we expect to have some variance. So even if the underlying distribution is very smooth, the estimated PDF can be very bumpy, and therefore result to a very complicated hierarchy tree.

We use the parameter min_cluster_size to smoothen the curves of the estimated distribution and as a result, simplifying the tree into the condensed_tree_

**Choose the clusters using “excess of mass”**

Using the condensed tree, we can estimate the persistence of each cluster and then calculate for the optimal clustering as discussed in the previous section.
