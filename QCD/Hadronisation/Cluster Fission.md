The cluster model is based on the observation that because the cluster mass spectrum is both universal and peaked at low masses, the clusters can be regarded as highly excited hadron resonances and decayed. However a small fraction of clusters are too heavy for this to be a reasonable approach. These heavy clusters are therefore first split into lighter clusters before they decay. A cluster is split into two clusters if its mass $M$ is such that
$$M^{\mathbf{C 1_{pow}}}\geq \mathbf{C{1}_{max}^{C 1_{pow}}}+(m_{1}+m_{2})^{\mathbf{C 1_{pow}}}\tag{3.1},$$
where $\mathbf{C 1_{max}},\mathbf{C 1_{pow}}$ are parameters of the model, and $m_{1,2}$ are the masses of the constituent part of the cluster. 

For clusters that need to be split, a $q\bar{q}$ pair is selected to be popped from the vacuum. Only up, down and strange quarks are chosen with probabilities given by the parameters. Once a pair is selected the cluster is decayed into two new clusters with one of the original partons in each cluster. Unless one of the partons is a remnant of the incoming beam particle the mass distribution of the new clusters is given by
$$M_{1}=m_{1}+(M-m_{1}-m_{q})\mathcal{R}_{1}^{1/P}, \\ M_{2}=m_{2}+(M-m_{2}-m_{q})\mathcal{R}_{2}^{1/P}\tag{3.2},$$
where $m_{q}$ is the mass of the parton popped from the vacuum. $M_{1,2}$ are masses of the clusters formed by the splitting and $\mathcal{R}_{1,2}$ are uniformly distributed random numbers on the range $(0,1)$. The distribution of the masses of the clusters is controlled by the parameter $P$.

In addition to selecting the mass, the masses of the daughter clusters are required to satisfy either a static
$$M>M_{1}+M_{2},\qquad M_{1}>m_{q}+m_{1}, \qquad M_{2}>m_{q}+m_{2}\tag{3.3}$$
or a dynamical mass hierarchy criterion
$$M^2>M_{1}^{2}+M_{2}^{2},\qquad M_{1}^{2}>m_{q}^{2}+m_{1}^{2}+\delta_{th},\qquad M_{2}^{2}>m_{q}^{2}+m_{2}^{2}+\delta_{th}\tag{3.4}$$
where $\delta_{th}$ is the kinematic threshold shift parameter. The dynamic kinematic threshold scheme also incorporates a probability distribution function $P_{\text{cluster}}$ as a decision making device,
$$P_{\text{cluster}}=\left( 1+\left\lvert  \frac{{M-\delta}}{M_{th}}  \right\rvert ^{r}  \right)^{-1}\tag{3.5}, \qquad P_{\text{cluster}}>\mathcal{R},$$
to either accept or reject the cluster splitting through comparison against a randomly generated number $\mathcal{R}$ distributed uniformly on $(0,1)$. This function also has two new tunable parameters: $r$ as the probability power factor and $\delta$ as the probability shift. Here, $M_{th}$ is the mass threshold for the cluster, defined as the sum of the masses of the constituent quarks plus the mass of the spawned di-quark. 

For clusters that contain a remnant of the beam particle in hadronic collisions a soft distribution is used for the masses of the clusters produced in the splitting. The mass of the soft clusters is given by
$$M_{i}=m_{i}+m_{q}+x\tag{3.6}$$
where $x$ has been distributed between $0$ and $M-m_{1}-m_{2}-2m_{q}$ according to
$$\frac{dP}{dx^2}\propto \exp[-bx]\tag{3.7}$$
where $b=2/\text{soft cluster factor}$.
