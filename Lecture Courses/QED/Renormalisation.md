Renormalisation is the process that relates the fields (which are not physical and non-measurable quantities) to physical measurable parameters. Consider the QED Lagrangian
$$\mathcal{L}=\bar{\psi}(i\not\! \partial -m)\psi-\frac{1}{4}F_{\mu \nu}F^{\mu \nu}-\frac{1}{2\xi}(\partial_{\mu}A^{\mu})^{2}-e\bar{\psi}\not\!A \psi = \mathcal{L}(A^{\mu}_{B},\psi_{B},m_{B},e_{B},\xi_{B})\tag{1.1}$$
expressed in terms of the bare fields and parameters. Since UV divergent diagrams are associated with a term in this Lagrangian, we are able to define the renormalised fields and parameters as
$$\psi_{B}=\sqrt{ Z_{2} }\psi_{R}, \qquad m_{B}=Z_{m}m_{R}, \qquad \xi_{B}=Z_{\xi}\xi_{R} \\ A_{B}^{\mu}=\sqrt{ Z_{3} }A_{R}^{\mu} , \qquad e_{B}=\frac{Z_{1}}{Z_{2}\sqrt{ Z_{3} }}e_{R}\tag{1.2}$$
where the renormalisation factors $Z_{i}$ absorb all UV divergences. This leaves the freedom to choose the finite part of the $Z_{i}$, which are fixed using a renormalisation scheme that relates the finite part to a limited number of measurements. From this all measurements can be predicted.

Rewrite the Lagrangian
$$\mathcal{L}=Z_{2}\bar{\psi}_{R}(i \not\!\partial-Z_{m}m_{R})\psi_{R}-\frac{1}{3}Z_{3}F_{\mu \nu}^{R}F^{\mu \nu}_{R}-\frac{Z_{3}}{Z_{\xi}} \frac{1}{2\xi_{R}}(\partial_{\mu}A^{\mu}_{R})^{2}-Z_{1}e_{R}\bar{\psi}_{R}\not\!A_{R}\psi_{R}\tag{1.3}.$$
This form will lead to a different form of Feynman rules, so it is convenient to separate the renormalisation factors,
$$\mathcal{L}=\bar{\psi}_{R}(i \not\!\partial-m_{R})\psi_{R}-\frac{1}{3}F_{\mu \nu}^{R}F^{\mu \nu}_{R}- \frac{1}{2\xi_{R}}(\partial_{\mu}A^{\mu}_{R})^{2}-e_{R}\bar{\psi}_{R}\not\!A_{R}\psi_{R}\tag{1.4}+\bar{\psi}_{R}(\delta_{2}i\not\!\partial-\delta_{m}m_{R})\psi_{R}-\frac{1}{4}\delta_{3}F_{\mu \nu}^{R}F^{\mu \nu}_{R}-\delta_{\xi} \frac{1}{2\xi_{R}}(\partial_{\mu}A^{\mu}_{R})^2-\delta_{1}e_{R}\bar{\psi}_{R}\not\!A_{R}\psi_{R}.$$
The bare Lagrangian has been recovered in the first part with the renormalised fields and parameters, which lead to the standard form of QED Feynman rules. The second part contains the counter-terms, given by
$$\delta_{2}=Z_{2}-1,\qquad \delta_{3}=Z_{3}-1,\qquad \delta_{1}= Z_{1}-1 \\ \delta_{m}=Z_{2}Z_{m}-1,\qquad \delta_{\xi}=\frac{Z_{3}}{Z_{\xi}}-1\tag{1.5}.$$
For example, $Z_{2}$ has the form
$$Z_{2}=1+\alpha\left( \frac{1}{\epsilon}C + \text{finite} \right),\tag{1.6}$$
which contains a $\frac{1}{\epsilon}$ pole couple with a power of $\alpha$. Hence $\delta_{2}\sim \mathcal{O}(\alpha)$. The other normalisation factors have similar forms, so all terms in the second part of the renormalised Lagrangian are of linear order in $\alpha$.

The new Feynman rules associated with these extra terms will then always induce higher powers of the coupling constant. In the limit of vanishing fermion masses they have the form
![[Pasted image 20261130170122.png|441]]

Hence they become relevant for $\mathcal{O}(\alpha)$ corrections. Consider the photon propagator at $\mathcal{O}(\alpha)$ for example. The above Lagrangian gives two contributions,
![[Pasted image 20261130170243.png|460]]

where the signs all align correctly for the $\frac{1}{\epsilon}$ poles to  cancel.

For the perturbative expansion to be valid, the  $\mathcal{O}(\alpha)$ terms should be small, but instead they are infinite. This stems from the idea that the theory is valid at all energy scales, which is not the case, so we should split the momentum integral to
$$\int_{0}^{\infty}dk\to \underbrace{\int_{0}^{\Lambda}dk}_{\text{QED valid}}+\underbrace{\int_{\Lambda}^{\infty}dk}_{\text{QED not valid}}\tag{1.7}.$$
All that needs to be done now is to fix $\delta_{1},\delta_{2},\delta_{3},\delta_{m}$ and $\delta_{\xi}$.