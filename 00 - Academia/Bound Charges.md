Suppose we have a piece of polarised material, namely, an object with a bunch of microscopic dipoles lined up. Also assume, we know the [[Polarisation]] $\mathbf{P}$ (the dipole moment per unit volume). What is the [[Electric Field]] produced by this object?

Since we know the field of an individual dipole, we can chop our material into infinitesimal dipoles and integrate to get the total! But since it is easier to work with [[Electric Potential]], hence, we start from the potential of a single dipole with dipole moment $\mathbf{p}$.
$$
V(\mathbf{r})=\frac{1}{4\pi \epsilon_{0}}  \frac{\mathbf{p}\cdot \mathbf{\hat{d}}}{d^2}
$$
In the context of dielectrics, we have the relation $\mathbf{p}=\mathbf{P(\mathbf{r'})}\,d\tau'$ in each tiny volume element $d\tau'$. Consequently, the total potential is
$$
V(\mathbf{r})=\frac{1}{4\pi \epsilon_{0}} \int_{\mathcal V} \frac{\mathbf{P(r')}\cdot \mathbf{\hat{d}}}{d^2} \, d\tau'


$$
In principle, this is the total potential. But through a little algebraic manipulation we will obtain a much cleaner result. First, we need to remind ourselves that $\frac{\mathbf{\hat{d}}}{d^2}=\nabla\left( \frac{1}{d} \right)$. Consequently,
$$
V(\mathbf{r})=\frac{1}{4\pi \epsilon_{0}} \int_{\mathcal V} \mathbf{P(r')}\cdot \nabla\left( \frac{1}{d} \right) \, d\tau'
$$
Now, using the product rule $\nabla \cdot (f\mathbf{A})=f(\nabla \cdot \mathbf{A})+\mathbf{A}\cdot(\nabla f)$, we rewrite the integral as follows
$$
V(\mathbf{r})=\frac{1}{4\pi \epsilon_{0}} \int_{\mathcal V} 

\nabla \cdot\left(\frac{\mathbf{P(r')}}{d} \right) \, d\tau'
-
\frac{1}{4\pi \epsilon_{0}} \int_{\mathcal V} 
\frac{1}{d} \Big(\nabla \cdot\mathbf{P(r)}\Big)
\, d\tau'
$$
From here, we invoke the [[Divergence Theorem]] and obtain
$$
V(\mathbf{r})=\frac{1}{4\pi \epsilon_{0}} \int_{\mathcal S} 

\frac{\mathbf{P(r')}}{d} \cdot d\mathbf{a}'
-
\frac{1}{4\pi \epsilon_{0}} \int_{\mathcal V} 
\frac{1}{d} \Big(\nabla \cdot\mathbf{P(r)}\Big)
\, d\tau'
$$
The first term looks like the potential of a surface charge, so we invent a bound surface charge density $\sigma_{B}\equiv\mathbf{P(r')}\cdot \mathbf{\hat{n}}$; similarly, the second term looks like the potential of a volume charge, so we invent a bound volume charge density $\rho_{B}\equiv-\nabla \cdot\mathbf{P}$. 

> *Remark:* In the case of bound surface charges, $\mathbf{\hat{n}}$ always has to point outward with respect to the dielectric!

> *Note:* The above invention feels very abstract, making you question the physical meaning of bound charges. Although, it may feel this way, the above bounded charges are exactly as the names suggest: $\sigma_{B}$ are the bound surface charges and $\rho_{B}$ are the bound volume charges (see [[Physical Interpretation of Bound Charges]])

With these definitions, we have the following final result
$$
V(\mathbf{r})=\frac{1}{4\pi \epsilon_{0}} \int_{\mathcal S} 

\frac{\sigma_{B}}{d}\, da'
+
\frac{1}{4\pi \epsilon_{0}} \int_{\mathcal V} 
\frac{\rho_{B}}{d}
\, d\tau'\,.
$$
