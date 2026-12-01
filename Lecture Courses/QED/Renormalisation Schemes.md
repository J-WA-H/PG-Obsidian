Renormalisation schemes are arbitrarily defined, there is a limited number of commonly adopted ones:
- $\text{MS}$ - minimal subtraction - $\text{finite = 0}$
- $\overline{\text{MS}}$ - modified $\text{MS}$ - $\frac{1}{\varepsilon}$ always accompanied by $\log(4\pi e^{ -\gamma_{E} })$, replace $\frac{1}{\varepsilon}\to \frac{1}{\bar{\varepsilon}}=\frac{1}{\varepsilon}+\log(4\pi e^{ -\gamma_{E} })$, set remaining $\text{finite}=0$.

Thus, the renormalisation factors in the $\overline{\text{MS}}$ renormalisation scheme reads
$$Z_{2}=1-\frac{\bar{\alpha}}{4\pi} \frac{1}{\bar{\epsilon}},\qquad Z_{m}=1-\frac{3\bar{\alpha}}{4\pi} \frac{1}{\bar{\epsilon}}\tag{3.1}.$$
With this definition we can now write the full fermion propagator in the $\overline{\text{MS}}$ renormalisation scheme,
$$\frac{1}{\not\!p-m_{B}-\Sigma(p)}=\frac{Z_{2}^{-1}}{\not\!p-Z_{m}m_{R}-\Sigma(p)}=\frac{{1+\frac{\bar{\alpha}}{4\pi} \frac{1}{\bar{\epsilon}}}}{\not\!p-\left( 1-\frac{3\bar{\alpha}}{4\pi} \frac{1}{\bar{\epsilon}} \right)m_{R}-\frac{\bar{\alpha}}{4\pi} \frac{1}{\bar{\epsilon}}(-\not\!p+4m_{B})-\text{finite}} = \frac{{1+\frac{\bar{\alpha}}{4\pi} \frac{1}{\bar{\epsilon}}}}{\not\!p\left( 1-\frac{3\bar{\alpha}}{4\pi} \frac{1}{\bar{\epsilon}} \right)-\left( 1+\frac{\bar{\alpha}}{4\pi} \frac{1}{\bar{\epsilon}} \right)m_{R}-\text{finite}} \\ = \frac{1}{\not\!p-m_{R}-\text{fintite}}.\tag{3.2}$$
This renormalised propagator is free of $\frac{1}{\epsilon}$-poles, however we recognise that the pole of the propagator and its residue are shifted by the value of the finite contributions. The finite term is defined by
$$\text{finite}=\frac{\bar{\alpha}}{4\pi}2\int_{0}^{1}dx[(1-x)\not\!p-2m]\log\left( \frac{{xm^2-x(1-x)p^2}}{4\pi \mu^2} \right)\tag{3.3}.$$
This result is dependent on the arbitrary scale $\mu$. Since the mass is defined as the pole of the propagator, we have $m_{R}^{\overline{\text{MS}}}=m_{R}^{\overline{MS}}(\mu)$, or the running mass, in the $\overline{\text{MS}}$ scheme.

The fact that the mass of a fermion depends on the arbitrary scale $\mu$ is not ideal when the fermion is a stable, asymptotic state whose mass can be definitively measured. We hence want a renormalisation scheme that does not have this issue. Consider the [renormalised Lagrangian](Renormalisation)
$$\mathcal{L}=-\frac{1}{4}F_{\mu \nu}^{R}F_{R}^{\mu \nu}+\bar{\psi}_{R}(i\not\!\partial-m_{R})\psi_{R}+e_{R}Q\bar{\psi}_{R}\not\!A_{R}\psi_{R}-\frac{1}{4}(Z_{3}-1)F_{\mu \nu}^{R}F^{\mu \nu}_{R}+\bar{\psi}_{R}[i(Z_{2}-1)\not\!\partial-(Z_{2}Z_{m}-1)m_{R}]\psi_{R}+e_{R}Q(Z_{1}-1)\bar{\psi}_{R}\not\!A_{R}\psi_{R}\tag{3.4}$$
which gives rise to the counter-tern Feynman rules
![[Pasted image 20261201114045.png|443]]

With this, we can now recompute the fermion propagator
$$S_{f}^{-1}(p)=\not\!p-m_{R}-\bar{\Sigma}(p)\tag{3.5}$$
with $\bar{\Sigma}(p)=\Sigma(p)-\Sigma_{c.t.}(p)$. As a renormalisation condition we now demand that the pole of this fermion propagator is the physical fermion mass $m_{R}$,
$$\left.\left[ \not\!p-m_{R}-{\bar{\Sigma}}(p) \right]\right|_{\not\!\,p=m_{R}}=0\tag{3.6}.$$
Therefore $\not\!p=m_{R}$ is to be understood as acting on a fermion wave function. As a result,
$$\left.\bar{\Sigma}(p)\right|_{\not\!\,p=m_{R}}=0\tag{3.7}.$$
Similarly requiring that the residue of the propagator remains at unity on its mass shell gives
$$\left. \frac{d\bar{\Sigma}(p)}{d\not\!p} \right|_{\not\!\,p=m_{R}}=0\tag{3.8}.$$
The above conditions fix the propagator pole to be the physical fermion mass and normalise the fermion field-strength normalisation to 1. From these two conditions we can determine the renormalisation constants
$$Z_{2}-1=\left. \frac{d\bar{\Sigma}(p)}{d\not\!p} \right|_{\not\!\,p=m_{R}}\qquad \text{and} \qquad Z_{2}Z_{m}-1=\left. -\frac{\bar{\Sigma}(p)}{m_{R}} \right|_{\not\!\,p=m_{R}}.\tag{3.9}$$
These definitions have an important side-effect: diagrams with loop insertions in external legs, e.g.
![[Pasted image 20261201115012.png|288]]

are proportional to $\bar{\Sigma}(\not\!p=m)$ and thus vanish in the on-shell renormalisation scheme.


