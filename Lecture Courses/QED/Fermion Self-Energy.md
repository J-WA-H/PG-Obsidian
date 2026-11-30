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
