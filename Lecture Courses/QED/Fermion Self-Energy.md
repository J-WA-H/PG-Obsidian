Now examine the effect of higher order corrections on basic objects of QED. Consider the fermion propagator at leading order
$$S_{f}^{0}(p)= \frac{i(\not\!p+m)}{p^2-m^2}\tag{2.1}.$$
Including higher order corrections it is the sum of the terms

![[Pasted image 20261130171050.png|781]]

In order to organise this series define one-particle irreducible graphs (1PI). These are graphs that cannot be separated into two graphs by cutting just one line. For example above only the fourth and the fifth are 1PI.

Let $-i\Sigma(p)$ be the sum of all 1PI graphs, then we can reexpress
$$S_{f}(p)=S_{f}^{0}(p)+S_{f}^{0}(p)(-i\Sigma)S_{f}^{0}(p)+S_{f}^{0}(p)(-i\Sigma)S_{f}^{0}(p)(-i\Sigma)S_{f}^{0}(p)+\dots=S_{f}^{0}(p)\left[ \sum_{n=0}^{\infty}(-i\Sigma S_{f}^{0}(p))^{n} \right].\tag{2.2}$$
This is a Dyson series, a geometric series for operators. It diverges asymptotically and can be resummed for sufficiently small $\alpha$ using
$$\sum_{n=0}^{\infty}x^{n}=\frac{1}{1-x},\tag{2.3}$$
so
$$S_{f}(p)=\frac{S_{f}^{0}(p)}{1+i\Sigma S_{f}^{0}(p)}\tag{2.4}$$
or
$$S_{f}^{-1}(p)=(S_{f}^{0}(p))^{-1}(1+i\Sigma S_{f}^{0}(p))=(S_{f}^{0}(p))^{-1}+i\Sigma=-i(\not\!p-m-\Sigma).\tag{2.5}$$
This made use of $\not\!()p+m)/(p^2-m^2)=1/(\not\!p-m)$.

To calculate $S_{f}(p)$ to $\mathcal{O}(\alpha)$, the first order at which $\Sigma$ is non-trivial, it is useful to look at the following diagram

![[Pasted image 20261130172246.png|217]]

Translating it using Feynman rules we get
$$-i\Sigma(p)=\int \frac{d^Dk}{(2\pi)^{D}} \frac{(-ie\gamma^{\mu})(-ig_{\mu \nu})i(\not\!p+\not\!k+m)(-ie\gamma^{\nu})}{k^2[(p+k)^{2}-m^2]}=-e^2\int \frac{d^Dk}{(2\pi)^D} \frac{\gamma^{\mu}(\not\!p+\not\!k+m)}{k^2[(p+k)^2-m^2]}.\tag{2.6}$$
With the help of the contraction identities for multiple $\gamma$-matrices in $D$ dimensions, this transforms into
$$-i\Sigma(p)=-e^2\int \frac{d^Dk}{(2\pi)^D} \frac{(2-D)[\not\!p+\not\!k]+Dm}{k^2[(p+k)^2-m^2]}\tag{2.7}.$$
We now first introduce Feynman parameters to combine both propagators and subsequently shift the integration variable to $k'=k+xp$ to symmetrise its structure, giving
$$i\Sigma(p)=e^2\int_{0}^{1}dx \int \frac{d^Dk'}{(2\pi)^D} \frac{(2-D)[\not\!k'+(1-x)\not\!p]+Dm}{[k'^2-(xm^2-x(1-x)p^2)]^2}.\tag{2.8}$$
Looking at the tensor integral we see that the term proportional to $k'$ must vanish because of the symmetry of the integrand. This removes one power of $k'$ from the numerator and thus reduces the degree of divergence of the integral. The vanishing of this term is responsible for the fermion self-energy to be less divergent than its superficial degree of divergence suggests. Performing the loop integral gives
$$-i\Sigma(p)=-e^2\int_{o}^{1}dx [(2-D)(1-x)\not\!p+Dm] \frac{i}{(4\pi)^{D/2}}\Gamma\left( 2-\frac{D}{2} \right)[xm^2-x(1-x)p^2]^{D/2-1}\tag{2.9}.$$
Next the coupling constant, which is dimensional in $D$ space-time, with its dimensionless relative ant introduce the mass parameter $\mu$, $e=\bar{e}\mu^{2\varepsilon}=\bar{e}(1+\varepsilon \log \mu^2)$,
$$-i\Sigma(p)=-\frac{i\bar{e}^2}{(4\pi)^{D/2}}\Gamma\left( 2-\frac{D}{2} \right)\int_{0}^{1}dx [(2-D)(1-x)\not\!p+Dm]\left[ \frac{xm^2-x(1-x)p^2}{\mu^2} \right]^{D/2-2}.\tag{2.10}$$
We can now take the limit $\varepsilon\to 0$ with $D=4-2\varepsilon$,
$$-i\Sigma(p)=-\frac{i\bar{e}^2}{16\pi^2}(1+\varepsilon \log 4\pi)\left( \frac{1}{\varepsilon}-\gamma_{E} \right)\int_{0}^{1}dx[(-2(1-x)\not\!p+4m)+\varepsilon(2(1-x)\not\!p-2m)]\left[ 1-\varepsilon \log \frac{xm^2-x(1-x)p^2}{\mu^2} \right] \\ =-\frac{i\bar{e}^2}{16\pi^2}\left[ \left( \frac{1}{\varepsilon}-\gamma_{E} \right)\int_{0}^{1}dx [-2(1-x)\not\!p+4m]+ \int_{0}^{1} dx [2(1-x)\not\!p-2m]-\int_{0}^{1}[-2(1-x)\not\!p+4m]\log \frac{{xm^2-x(1-p)^2}}{4\pi\mu^2}\right]. \tag{2.11}$$
All logarithms have dimensionless arguments. We can now isolate the terms containing the $\frac{1}{\varepsilon}$ singularity and solve its remaining integral to arrive at the final result,
$$\Sigma(p)=\frac{\bar{\alpha}}{4\pi}\left[ \frac{1}{\varepsilon}(-\not\!p+4m)+\text{finite} \right]\tag{2.12}.$$
We now have the coefficient of the pole and we can see that $\Sigma$ is a Dirac spinor.

Inserting this result into the fermion propagator $S_{f}$ and compare it against the fermion propagator extracted from the [renormalised Lagrangian](Renormalisation) gives
$$S_{f}^{-1}(p)=(S_{f}^{0}(p))^{-1}-\Sigma(p)=\not\!p-m_{R}+\Sigma(p)=\not\!p -m_{B}-\frac{\bar{\alpha}}{4\pi} \frac{1}{\varepsilon}(-\not\!p+4m_{B})+\text{finite} = Z_{2}^{-1}\not\!p-Z_{2}^{-1}\underbrace{Z_{m}^{-1}m_{B}}_{=m_{R}}.\tag{2.13}$$
From this we can determine $Z_{2}$ and $Z_{m}$. Expanded to $\mathcal{O}(\alpha)$ they read
$$Z_{2}^{-1}=1+\frac{\bar{\alpha}}{4\pi} \frac{1}{\varepsilon}+\text{finite}\qquad \to \qquad Z_{2}=1-\frac{\bar{\alpha}}{4\pi} \frac{1}{\varepsilon}+\text{finite}\tag{2.14}$$
and
$$Z_{2}^{-1}Z_{m}^{-1}=1+\frac{\bar{\alpha}}{\pi} \frac{1}{\varepsilon}+\text{finite} \qquad \to \qquad Z_{m}^{-1}=\left( 1-\frac{\bar{\alpha}}{4\pi} \frac{1}{\varepsilon} + \text{finite} \right)\left( 1+ \frac{\bar{\alpha}}{\pi} \frac{1}{\varepsilon} + \text{finite} \right)=1+ \frac{3\bar{\alpha}}{4\pi} \frac{1}{\varepsilon} + \text{finite} \\ \therefore Z_{m}=1-\frac{3\bar{\alpha}}{4\pi} \frac{1}{\varepsilon}+\text{finite}\tag{2.15}.$$
Thus all divergences of the bare propagator are absorbed in $Z_{2}$ and $Z_{m}$. Now the finite parts need to be fixed, which is done using renormalisation schemes.