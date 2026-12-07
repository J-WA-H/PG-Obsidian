Angular ordering is a quantum effect stemming from the interference of radiation from different emitters. For parton showers they are accurate up to NLL, and the first contributions that are missed are colour suppressed by at least $1/N_{c}^2$.

It uses a modified angular variable that allows for the inclusion of mass effects in the parton shower easier instead of using the opening angle of emission. In this algorithm all outgoing particles have a minimal outgoing mass of order $1\text{ GeV}$ or below, which allows a smooth interface with the cluster hadronisation model. It also allows the shower to cover the transverse momentum range down to $0\text{ GeV}$ instead of using a cut-off.

1. Splitting Kernels: The splitting kernels for emissions off both initial and final state particles are given by the DGLAP kernels involving masses,
$$\hat{\mathcal{P}}_{qq}(z,p_{\perp}^{2})=C_{F}\left[ \frac{{1+z^2}}{1-z}-\frac{2z(1-z)m^2}{p_{\perp}^2+(1-z)^{2}m^2} \right]\tag{4.1} \\ \hat{\mathcal{P}}_{qg}(qg)(z,p_{\perp}^2)=T_{R}\left[ 1-2z(1-z) \frac{p_{\perp}^2}{p_{\perp}^2+m^2} \right].$$
and $\hat{\mathcal{P}}_{gg}$ for the $g\to gg$ splitting is the same form as [(3.7)](Deep%20Inelastic%20Scattering) .

2. Evolution and splitting parameters: The evolution parameter is given by a generalised flavour dependent angle, optimised for mapping out the singular structures in the respective splitting processes. For final-state emissions,
$$t=\frac{\vec{k}_{\perp}^2}{z^2(1-z)^2}-\frac{\mu_{ij}^2}{z(1-z)} +\frac{\mu_{i}^2}{z^2(1-z)}+\frac{\mu_{j}^{2}}{z(1-z)^2}\tag{4.2} \\ \to \begin{cases}
\frac{\vec{k}^2}{z^2(1-z)^2}+\frac{my^2}{z^2}+\frac{Q_{g,\text{min}}^2}{z(1-z)^2} & \text{for }q\to qg \\
\frac{{\vec{k}_{\perp}^2+\mu^2}}{z^2(1-z)^2} & \text{for } g\to q\bar{q} \\
\frac{{\vec{k}_{\perp}^2+Q_{g,\text{min}}^2}}{z^2(1-z)^2} & \text{for }g\to gg
\end{cases},$$
	while the argument in the running coupling is given by
$$\mu_{R}^2=z^2(1-z)^2t\tag{4.3}.$$
	The actual angular ordering condition in terms of $t$ and $\bar{t}$ for subsequent emissions $i$ and $i+1$ is given by
$$t_{i+1}<z^2_{i}t_{i} \qquad \text{and} \qquad \bar{t}_{i+1}<(1-z_{i})^2t_{i}\tag{4.4},$$
	where the splitting factors enter because of the rescaling of the momenta by them. $Q_{g,\text{min}}$ is the minimal virtual mass for gluons and light quarks at the end of the parton shower, and
$$\mu=\mathrm{min}\{ m.Q_{g,\text{min}} \}\tag{4.5}$$
	with $m$ being the quark mass. $z$ is the ratio of light-come momentum along the axis of the splitting parton before and after splitting. The light cone momenta is fixed by the splitter and spectator axes of motion. In initial state branchings, all partons are assumed massless and the evolution parameter is given by
$$t=\frac{{\vec{k}_{\perp}^{2}+zQ_{g,\text{min}}^{2}}}{(1-z)^{2}}\tag{4.6}$$
	with the scale in the strong coupling given by
$$\mu_{R}^{2}=(1-z)^{2}t.\tag{4.7}$$
3. Construction of kinematics: The 4-momentum of the particles are fixed only at the end of the parton shower evolution, and the kinematics of the intermediate partons is recovered recursively. In the final state case, this recursion is based on writing the momentum of particle $i$ as
$$q_{i}^{\mu}=\alpha_{i}p^{\mu}+\beta_{i}n^{\mu}+q_{\perp,i}^{\mu}\tag{4.8},$$
	where $p$ and $n$ are the two axes of the splitter and spectator directions, with $p^{2}=m^{2}$, $n^2=0$ and $n\cdot p_{\perp,i}=p\cdot q_{\perp,i}=0$, $z_{i}=\alpha_{i}/\alpha_{i-1}$ and 
$$\vec{p}_{\perp,i}=\vec{q}_{\perp,i}-z_{i}\vec{q}_{\perp,i-1}\tag{4.9}.$$
	This leads to the recursion relation
$$q_{i-1}^{2}=q_{i}^{2}+\frac{k_{i}^{2}}{1-z_{i}} +\frac{p_{\perp,i}^{2}}{z_{i}(1-z_{i})},\tag{4.9}$$
	which is applied until the full final-state kinematics is recovered. The same process is done for the initial state shower.

Angular ordered parton showers do not usually fill the full phase space available for emission, where these gaps appear in the hard, wide angled regime. These gaps are filled by supplementing the first emission with hard matrix element corrections. The parton shower fills the available phase space in such a way that the first emissions are the large angle soft ones at low transverse momentum, while the hard emissions appear later in the process - in contrast to other parton shower algorithms based on transverse momentum.