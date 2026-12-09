Cluster formation does not allow for clusters to contain partons from colour-disconnected regions, or from different stages of the event. Colour reconnection reshuffles the cluster constituents to allow partons to form a cluster regardless of their origin. The properties of a cluster depend on the invariant cluster mass $M$, which is given by
$$M^{2}=(p_{1}+p_{2})^{2}\tag{2.1}$$
where $p_{1},p_{2}$ are the four-momenta of the cluster constituents. The subsequent fission and decay of the clusters depend on this invariant cluster mass $M$ which directly influences the multiplicity of the final state particles.

These primordial clusters have been formed using the leading colour approximation and would therefore hadronise completely independently in the cluster model. Two clusters with very close by constituents in phase space would hadronise independently, even though a more reasonable colour connection could be found by rearrangement of these clusters. There are a few algorithms that attempt to restore more meaningful colour connections and attempts to minimise a closeness measure between the cluster constituents over the permutation phase space of allowed rearrangements of these constituents into colour-singlet clusters. Four of these algorithms are
- plain colour reconnection
- statistical
- baryonic
- baryonic-mesonic

The closeness measure for the plain colour reconnection algorithm is
$$\lambda=\sum_{i=1}^{N_{cl}}M_{i}^{2}\tag{2.2}.$$
This involves reclustering the pairs of quarks/antiquarks to reduce their invariant mass, and hence their contribution to $\lambda$. Plain colour reconnection proceeds by choosing a reference quark at random from all cluster constituents, the cluster containing this quark is compared to all other clusters, each of which is considered for reclustering.

For each cluster, the sum of the invariant cluster masses of the original configuration, $M_{A}+M_{B}$, and of the masses of the possible new clusters, $M_{C}+M_{D}$, are calculated. The alternative cluster configuration that results in the lowest sum of cluster masses is accepted for reconnection, with probability $p_{reco}$. If the reconnection is accepted, the original clusters are replaced by the new clusters. This is iterated for each cluster in the list such that each cluster on the list has had the chance to be reconnected. This algorithm results in modified clusters with smaller invariant masses than the original configuration, and systematically replaces heavier clusters with lighter ones, resulting in a shift of the invariant cluster mass.

The other methods are outlined in [[Physics of Herwig.pdf]].