Consider the emission of a real photon ($k^2=0$) off a final state fermion $(p^2=m^2)$,

![[Pasted image 20261201140819.png|399]]

The term related to this external leg takes the form
$$\bar{u}(p)\gamma^{\mu} \frac{{\not\!p+\not\!k +m}}{(p+k)^2-m^2}\dots = \bar{u}(p)\gamma^{\mu} \frac{{\not\!p+\not\!k+m}}{2k\cdot p}\dots \tag{5.1}$$
This expression is clearly divergent as $k\cdot p\to 0$. To study this, it is convenient to choose the frame with
$$p^{\mu}=(E,0,0,p_{z})\\ k^\mu = (E_{\gamma},E_{\gamma}\sin \theta,0,E_{\gamma}\cos \theta) \\ k\cdot p = E_{\gamma}(E-p_{z}\cos \theta).\tag{5.2}$$
Here there are two situations where $k\cdot p$ can become zero:
1. Soft divergence - $E_{\gamma}\to 0$, this leads to $\frac{1}{\epsilon}$ poles
2. Collinear divergence - If the fermion is massless, then $E=p_z$ and its velocity $\beta= \frac{|\vec{p}|}{E}=1$, thus $k\cdot p =E_{\gamma}E(1-\beta \cos \theta)\to 0$ as $\theta\to 0$, also leading to $\frac{1}{\epsilon}$ poles. If $m\neq 0$ then this finite fermion mass screens the collinear divergence as its velocity $\beta<1$.

Both limits can overlap, as $E_{\gamma}\to 0$ also implies $k\cdot p\to 0$, irrespective of the angle $\theta$. This leads to quadratic poles in the soft-collinear limit $\sim \frac{1}{\epsilon^2}$. Infrared singularities are also present in one-loop amplitudes. E.g. consider the QED vertex at one loop for massless fermions $p_{1}^2=p_{2}^2=m^2=0$,
![[Pasted image 20261201150554.png|366]]

Here $\Lambda^\mu(p_{1},p_{2})$ is the sum of all 1PI corrections to the QED vertex. It is given by
$$\Lambda^{\mu}(p_{1},p_{2})=-2ie^2\int_{0}^{1}dx \int_{0}^{1-x}dy \int \frac{d^Dk}{(2\pi)^{D}} \frac{\gamma^{\nu}(\not\!k-(1-x)\not\!p_{1}-y\not\!p_{2})\gamma^{\mu}(\not\!k+x\not\!p_{1}+(1-x)\not\!p_{2})\gamma^{\nu}}{[k^2-(-2xyp_{1}\cdot p_{2})]^3}\tag{5.3}.$$
Thus $m(x,y)=-2xyp_{1}p_{2}$. Computing this gives
$$\Lambda^{\mu}(p_{1},p_{2})|_{\mathcal{O}(k^2)}=-\frac{ie^2(D-2)^2}{2}\gamma^{\mu}\int_{0}^{1}dx \int_{0}^{1-x}dy[-2xyp_{1}\cdot p_{2}]^{D/2-2} \frac{i\Gamma\left( 2-\frac{D}{2} \right)}{(4\pi)^{D/2}}.\tag{5.4}$$
Evaluating the integrals over the Feynman parameters gives
$$\Lambda^{\mu}(p_{1},p_{2})|_{\mathcal{O}(k^2)}=e^2 \frac{(D-2)^2\Gamma\left( 2-\frac{D}{2} \right)\Gamma\left( \frac{D}{2}-1 \right)^2}{2(4\pi)^{D/2}\Gamma(D-1)}[-2p_{1}\cdot p_{2}]^{D/2-2}\gamma^{\mu}\tag{5.5}.$$
We now take the limit $\epsilon\to 0$
$$\Lambda^{\mu}(p_{1},p_{2})|_{\mathcal{O}(k^{2})}=\frac{\bar{e}^{2}}{(4\pi)^{2}} \frac{1}{\epsilon}\left[ -\frac{2p_{1}\cdot p_{2}}{4\pi m\mu^{2}} \right]^{-\epsilon}\gamma^{\mu}+\mathcal{O}(\epsilon)\tag{5.6}=\frac{\bar{\alpha}}{4\pi}\left[ \frac{1}{\epsilon}-\log \frac{{-2p_{1}\cdot p_{2}}}{4\pi \mu^{2}} \right].$$
This contains the UV $\frac{1}{\epsilon}$ pole. Now consider the remaining numerator which is proportional to $\gamma^{\nu}(-(1-x)\not\!p_{1}-y\not\!p_{2})\gamma^{\mu}(x\!p_{1}-(1-Y)\not\!p_{2})$-0, We can ignore terms symmetric to $k^{\mu}$ as they vanish due to symmetry. The numerator can be further simplified by using $\gamma^{\nu}\gamma^{\alpha}\gamma^{\beta}\gamma^{\gamma}\gamma_{\nu}=(2-D)\gamma^{\gamma}\gamma^{\beta}\gamma^{\alpha}+(4-D)\gamma^{\alpha}\gamma^{\beta}$ giving
$$\not\!p_{1}\gamma^{\mu}\not\!p_{2}=\underbrace{ 2p_{2}^{\mu}\not\!p_{1} }_{ =0 (EOM) }-\not\!p_{1}\not\!p_{2}\gamma^{\mu}=-2p_{1}\cdot p_{2}\gamma^{\mu}+ \underbrace{ \not\!p_{2}\not\!p_{2}\gamma^{\mu} }_{ =0 }=-2p_{1}\cdot p_{2}\gamma^{\mu}\tag{5.7}$$
where the equations of motion for massless fermions has been used $\not\!p_{1}u(p_{1})=0=\bar{v}(p_{2})\not\!p_{2}$. The contribution to the vertex function is then
$$\Lambda^{\mu}(p_{1},p_{2})|_{\mathcal{O}(k^0)}=-2ie^2\gamma^{\mu}\int_{0}^{1}dx \int_{0}^{1-x}dy \int \frac{d^{D}k}{(2\pi)^{D}} \frac{{-2(p_{1}\cdot p_{2})[(D-4)(1-x)(1-y)+(D-2)xy]}}{[k^2-2xyp_{1}\cdot p_{2}]^3}\\=-e^2 \frac{\Gamma\left( \frac{D}{2}-3 \right)}{(4\pi)^{D/2}} (-2p_{1}\cdot p_{2})^{D/2-2}\gamma^{\mu}\int_{0}^{1}dx \int ^{1-x}_{0}dy [(D-4)(1-x)(1-y)+(D-2)xy][xy]^{D/2-3}.\tag{5.8}$$
The integral over $x$ and $y$ has no further dependence on the external momenta $p_{1}$ and $p_{2}$ and integrates to $\left[ -\frac{2}{\epsilon}+\mathcal{O}(\epsilon^{0}) \right]$ in the limit $\epsilon\to 0$. The vertex function becomes
$$\Lambda^{\mu}(p_{1},p_{2})|_{\mathcal{O}(k^{0})}=-\frac{\bar{\alpha}}{4\pi}\left( -\frac{2p_{1}\cdot p_{2}}{4\pi \mu^{2}} \right)^{\epsilon}\gamma^{\mu}\left[ -\frac{2}{\epsilon^{2}}+\mathcal{O}(\epsilon^{-1}) \right]\tag{5.9}.$$
Looking at the renormalised Lagrangian, there are no more degrees of freedom to exploit to remove IR divergences. Since IR divergences appear both in virtual loop corrections and real emission, the sum of the two can be finite.

Consider
![[Pasted image 20261201161324.png|384]]

For loops, an additional $e^2$ is added, while for real corrections only one power of $e$ enters. The squared matrix element is then (to NLO)
$$|\mathcal{M}|^2 = |\mathcal{M}_{tree}|^{2}+2\mathrm{Re}(\mathcal{M}_{1-loop}\mathcal{M}^{*}_{tree})+|\mathcal{M}_{1-\text{photon em}}|^2+\dots \tag{5.10}$$
The tree level and one loop interfere as they share the same external states. This means both the virtual ($2\mathrm{Re}(\mathcal{M}_{1-\text{loop}}\mathcal{M}^{*}_{\text{tree}})$) and real ($|\mathcal{M}_{1-\text{photon em}}|^2$) are of relative $\mathcal{O}(\alpha)$ w.r.t the Born level process.

To investigate their sum, first use the representation of the $\delta$-function
$$\mathrm{Im}\left[ \lim_{ \epsilon \to 0 } \frac{1}{x+i\epsilon} \right]=-\pi\delta(x).\tag{5.11}$$
$$\mathrm{Im}\left[ \int \frac{d^4k}{(2\pi)^{4}} \frac{1}{k^2+i\epsilon} \right]=-\pi \int \frac{d^4k}{(2\pi)^3}\delta(k^2)=-\pi \int \frac{d^3k}{(2\pi)^{3}} \frac{dk^{0}}{2\pi}\delta((k^{0})^{2}-|\vec{k}|^2)=-\pi \int \frac{d^3k}{(2\pi)^3} \frac{1}{2\pi}\int \frac{dk^0}{2k^0}[\delta(k^{0}-|\vec{k}|)+\delta(k^{0}+|\vec{k}|)].\tag{5.12}$$
We can now use the symmetry in $k^{0}\to-k^{0}$ to combine both terms
$$\mathrm{Im}\left[ \int \frac{d^{4}k}{(2\pi)^{4}} \frac{1}{k^2+i\epsilon} \right]=-\pi \int \frac{d^3k}{(2\pi)^3} \frac{1}{2\pi} \int \frac{dk^{0}}{2k^{0}} 2\delta(k^{0}-|\vec{k}|).\tag{5.13}$$
We can now use the symmetry in $k^{0}\to-k^{0}$ to combine both terms
$$\mathrm{Im}\left[ \int \frac{d^{4}k}{(2\pi)^{4}} \frac{1}{k^{2}+i\epsilon} \right]=-\pi \int \frac{d^{3}k}{(2\pi)^{3}} \frac{1}{2\pi}\int \frac{dk^{0}}{2k^{0}}2\delta(k^{0}-|\vec{k}|)\tag{5.14}.$$
The $k^{0}$ integral can now be performed, giving
$$\mathrm{Im}\left[ \int \frac{d^4k}{(2\pi)^{4}} \frac{1}{k^2+i\epsilon} \right]=-\int \frac{d^3k}{(2\pi)^{3}2|\vec{k}|}.\tag{5.15}$$
This relates a loop integral over a photon propagator to a phase space integral over a real photon emission. The minus sign facilitates cancellation of the IR divergences such that the limit of $D\to 4$ can be taken safely.

Example: consider the scattering of a massless fermion off a point source of infinite mass
![[Pasted image 20261201164427.png|419]]

First we need to consider what happens to an external fermion once it emits a real or virtual photon. Going back to the diagram at the top of the page and $(5.1)$, consider the case where the fermion propagator goes on-shell $(p+k)^2\to m^2$. Thus as $k\to 0$, this can be rewritten as
$$\bar{u}(p)\gamma^{\mu} \frac{{\not\!p+\not\!k+m}}{2k\cdot p}=\bar{u}(p) \frac{2p^{\mu}}{2k\cdot p}-\underbrace{ \bar{u}(p) \frac{{\not\!p-m}}{2k\cdot p} }_{ =0 \text{ w/ EOM} }\gamma^{\mu}=\bar{u}(p) \frac{p^{\mu}}{k\cdot p}\tag{5.16}.$$
Now the IR limits. For the one-loop correction,
$$\sim \int \frac{d^Dk}{(2\pi)^D}\bar{u}(p_{2})\gamma^{\nu} \frac{i(\not\!k+\not\!p_{2})}{(k+p_{2})^2}\gamma^{\mu} \frac{i(\not\!k+\not\!p_{1})}{(k+p_{1})^{2}}\gamma^{\rho}u(p_{1}) \frac{-ig_{\nu \rho}}{k^2}\tag{5.17} \stackrel{k\to 0}{=}i \int \frac{d^Dk}{(2\pi)^{D}}\bar{u}(p_{2}) \frac{p_{2}^{\nu}}{k\cdot p_{2}}\gamma^{\mu} \frac{p_{1\nu}}{k\cdot p_{1}}u(p_{1}) \frac{1}{k^{2}}\\=i\bar{u}(p_{2})\gamma^{\mu}u(p_{1})\int \frac{d^Dk}{(2\pi)^{D}} \frac{p_{1}\cdot p_{2}}{k^2(k\cdot p_{1})(k\cdot p_{2})}.$$
This leaves the real photon emissions, for which there are two,
![[Pasted image 20261201165457.png|211]]

For the top one:
$$\sim \bar{u}(p_{2}) \frac{ip_{2}^{\mu}}{k\cdot p_{2}}\gamma^{\mu}u(p_{1})\epsilon_{\mu}(k)=\bar{u}(p_{2})\gamma^{\mu}u(p_{1}) \frac{ip_{2}^{\mu}}{k\cdot p_{2}}\epsilon_{\mu}(k)\tag{5.18}$$
and for the bottom one
$$\sim \bar{u}(p_{2})\gamma^{\mu} \frac{ip_{1}^{\mu}}{k\cdot p_{1}} u(p_{1})\epsilon_{\mu}(k)=\bar{u}(p_{2})\gamma^{\mu}u(p_{1}) \frac{ip_{1}^{\mu}}{k \cdot p_{1}} \epsilon_{\mu}(k)\tag{5.19}.$$
In each case the matrix element factorises into the expression for the Born level, multiplied by a factor which contains the IR divergence. Summing over the external spin and polarisation states gives the total correction, recalling the relation between loop integrals and phase spaces
$$\mathrm{Tr}[\not\!p_{1}\gamma^{\mu}\not\!p_{2}\gamma^{\mu'}]\left\{  2\mathrm{Im}\left[ \int \frac{d^Dk}{(2\pi)^{D}} \frac{{p_{1}\cdot p_{2}}}{k^2(k\cdot p_{1})(k\cdot p_{2})} \right] +2\int \frac{d^{D-1}k}{(2\pi)^{D-1}2|\vec{k}|} \frac{{p_{1}\cdot p_{2}}}{(k\cdot p_{1})(k\cdot p_{2})} \right\}\\=\mathrm{Tr}[\not\!p_{1}\gamma^{\mu}\not\!p_{2}\gamma^{\mu'}]\left\{ -2\int \frac{d^{D-1}k}{(2\pi)^{D-1}2|\vec{k}|} \frac{{p_{1}\cdot p_{2}}}{(k\cdot p_{1})(k\cdot p_{2})} + 2\int \frac{d^{D-1}k}{(2\pi)^{D-1}2|\vec{k}|} \frac{{p_{1}\cdot p_{2}}}{(k\cdot p_{1})(k\cdot p_{2})} \right\}\tag{5.20}.$$
This leaves only IR finite terms.