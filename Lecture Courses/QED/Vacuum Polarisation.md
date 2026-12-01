At tree level the photon propagator is
$$D_{\mu \nu}^{0}(\xi_{B})=-\frac{i}{p^2} \left( g_{\mu \nu}+(\xi-1) \frac{p_{\mu}p_{\nu}}{p^2} \right).\tag{4.1}$$
In full analogy with the [fermion propagator][Fermion Self-Energy], we can write it including the higher-order corrections as
$$D_{\mu \nu}(\xi_{B}) = D_{\mu \nu}^{0}(\xi_{B})+D^{0}_{\mu \rho}(\xi_{B})(-i\Pi ^{\rho\sigma})D^{0}_{\sigma \nu}(\xi_{B})+\dots \tag{4.2},$$
where $\Pi ^{\mu \nu}$ is the sum of all 1PI corrections. To calculate its correction we need to calculate the vacuum polarisation or photon self energy, given at $\mathcal{O}(\alpha)$ by 

![[Pasted image 20261201130001.png|429]]

Translating into a mathematical expression using the QED Feynman rules, we get
$$-i\Pi ^{\mu \nu}(p)=(-1)\int \frac{d^Dk}{(2\pi)^D} \frac{\mathrm{Tr}[i(\not\!k+m)(-ie\gamma^{\nu})i(\not\!k+\not\!p+m)(-ie\gamma^{\mu})]}{[k^2-m^2][(k+p)^2-m^2]}=-\bar{e}^2\mu^{4-D} \int \frac{d^Dk}{(2\pi)^{D}} \frac{\mathrm{Tr}[(\not\!k+m)\gamma^{\nu}(\not\!k+\not\!p+m)\gamma^{\mu}]}{[k^2-m^2][(k+p)^2-m^2]}.\tag{4.3}$$
As before we introduce Feynman parameters to combine the propagators, then shift the integration variable to $k'=k+xp$
$$-i\Pi ^{\mu \nu}(p)=-\bar{e}^2\mu^{4-D}\int_{0}^{1}dx \int \frac{d^Dk'}{(2\pi)^{D}} \frac{\mathrm{Tr}[(\not\!k'-x\not\!p+m)\gamma^{\nu}(\not\!k'+(1-x)\not\!p+m)\gamma^{\mu}]}{[k'^2-(m^2-x(1-x)p^2)]^2}\tag{4.4}.$$
The trace can be evaluated to
$$-i\Pi ^{\mu \nu}(p)=-\bar{e}^{2}\mu^{4-D}\int_{0}^{1}dx \int \frac{d^Dk}{(2\pi)^D} \frac{{8k^{\mu}k^{\nu}-8x(1-x)(p^{\mu}p^{\nu}-p^2g^{\mu \nu})-4g^{\mu \nu}[k^2-(m^2+x(1-x)p^2)]}}{[k^2-(m^2-x(1-x)p^2)]^2}.\tag{4.5}$$
At this point, the following identity is very handy to simply the above expression,
$$0=\int \frac{d^Dk}{(2\pi)^{D}}\left[ \frac{8k^{\mu }k^{\nu}}{[k^2-(m^2-x(1-x)p^2)]^2}-\frac{4g^{\mu \nu}}{[k^2-(m^2-x(1-x)p^2)]} \right]\tag{4.6}.$$
It follows from observation that symmetric second rank tensor integrals vanish unless $\mu=\nu$. Thus it must be proportional to $g^{\mu \nu}$ and the numerator $k^{\mu}k^{\nu}$ can be replaced with $\frac{1}{D}g^{\mu \nu}k^2$. With this result the first and last terms of $(4.5)$ cancel reducing the number of integration momenta in the numerator, and therefore the degree of divergence, by two. The $D$-dimensional integral over the second term in the numerator as the only survivor can now be solved,
$$-i\Pi ^{\mu \nu}(p)=8\bar{e}^2\mu^{4-D}(p^{\mu}p^{\nu}-p^2g^{\mu \nu}) \frac{i}{(4\pi)^{D/2}} \Gamma\left( 2-\frac{D}{2} \right)\int_{0}^{1}dx\,x(1-x)[m^2-x(1-x)p^2]^{D/2-2}.\tag{4.7}$$
Next taking the limit as $\epsilon\to 0$ gives
$$-i\Pi^{\mu \nu}(p)=\frac{8i\bar{e}^2}{(4\pi)^{2}}(p^{\mu}p^{\nu}-p^{2}g^{\mu \nu})\left( \frac{1}{\epsilon}-\gamma_{E} \right)\int_{0}^{1}dx \,x (1-x) \left( 1-\epsilon \log \frac{{m^2-x(1-x)p^2}}{4\pi \mu^2} \right).\tag{4.8}$$
As before we are only interested in the coefficient of the $\frac{1}{\epsilon}$ pole and, therefore, only have to do the $x$ integral over the first term, which gives $\frac{1}{6}$. This gives the final result
$$\Pi ^{\mu \nu}(p)=\frac{\bar{\alpha}}{3\pi}(p^2g^{\mu \nu}-p^{\mu}p^{\nu}) \frac{1}{\epsilon}+\text{finite}.\tag{4.9}$$
$\Pi ^{\mu \nu}$ is transverse and has, thus, exactly the correct structure required by gauge invariance, $p_{\mu}\Pi ^{\mu \nu}=p_{\nu}\Pi ^{\mu \nu}=0$.

When re-substituting this result into the expression for the propagator, only its pieces proportional to $g^{\mu \nu}$ survive. Thus, to one loop, we have
$$D_{\mu \nu}(\xi_{B})=-\frac{i}{p^2}\left( g_{\mu \nu}+(\xi_{B}-1) \frac{p_{\mu}p_{\nu}}{p^2} \right)-\frac{i}{p^2}g_{\mu \rho}(-i) \frac{\bar{\alpha}}{3\pi}p^2\left( g^{\rho \sigma}-\frac{p^{\rho}p^{\sigma}}{p^2} \right) \frac{1}{\epsilon} \frac{{-i}}{p^2}g_{\sigma \nu}+\text{finite} \\= \left( 1-\frac{\bar{\alpha}}{4\pi} \frac{1}{\epsilon} \right) \frac{{-i}}{p^2}\left[ g_{\mu \nu}+\left( \underbrace{\xi_{B}\left( 1+\frac{\bar{\alpha}}{3\pi} \frac{1}{\epsilon} \right)}_{=\xi_{R}}-1 \right) \frac{p_{\mu}p_{\nu}}{p^2} \right]+\text{finite}.\tag{4.10}$$
We have, through the definition of the renormalisation factors,
$$D_{\mu \nu,B}=Z_{3}D_{\mu \nu,R} \qquad \text{and} \qquad \xi_{B}=Z_{\xi}\xi_{R},\tag{4.11}$$
found the renormalisation factors
$$Z_{3}=1-\frac{\bar{\alpha}}{3\pi} \frac{1}{\epsilon}+\text{finite} \qquad \text{and} \qquad Z_{\xi}=1-\frac{\bar{\alpha}}{3\pi} \frac{1}{\epsilon} + \text{finite}.\tag{4.12}$$
Hence, the renormalised photon also has its on-shell pole at $p^2=0$ and no spurious mass terms appear through renormalisation.

Higher order corrections to the photon propagator do not change its structure. Introduce the scalar photon propagator correction $\Pi(q^2)$,
$$i\Pi ^{\mu \nu}(q^{2})=i(q^2g^{\mu \nu}-q^{\mu}q^{\nu})\Pi(q^{2}).\tag{4.13}$$
The renormalised propagator thus takes the form (in the Feynman gauge)
$$D_{\mu \nu,R}(q^{2})=-\frac{ig_{\mu \nu}}{q^2[Z_{3}-\Pi(q^2)]}\tag{4.14}.$$
In the on-shell renormalisation scheme we thus demand as a renormalisation condition as $q^2\to 0$ the propagator takes its leading-order form $-\frac{ig_{\mu \nu}}{q^2}$, hence $Z_{3}=1+\Pi(q^2)|_{q^2=0}$.
This condition fixes the finite pieces of the renormalisation constant $Z_{3}$. Thus
$$D_{\mu \nu,R}(q^2)=-\frac{ig_{\mu \nu}}{q^2[1-\bar{\Pi}(q^2)]}\tag{4.15}.$$
where $\bar{\Pi}(q^2)=\Pi(q^2)-\Pi(q^2)|_{q^2=0}$. Thus the renormalisation condition is
$$\bar{\Pi}(q^2)|_{q^2=0}=0.\tag{4,16}$$
