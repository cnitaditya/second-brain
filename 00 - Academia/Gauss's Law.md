$$
\boxed{\oint\mathbf E \cdot d \mathbf a = \frac{Q_{\text {enc}}}{\epsilon_0} \iff \nabla \cdot\mathbf E= \frac {\rho}{\epsilon_0}}
$$
Gauss's law states that electric flux through any *gaussian surface* is proportional to the total charge enclosed by that surface.

> *Note:* When symmetry permits, Gauss's law is ***by far*** the quickest and easiest way of computing electric fields!

The law was actually first formulated by Joseph-Louis Lagrange in 1773, followed by Carl Friedrich Gauss in 1835!

# Derivation
***Proof.*** In the case of a point charge $q$ at the origin, the flux of $\mathbf E$ through a spherical surface of radius $R$ is:
$$
\oint\mathbf E \cdot d \mathbf a 
= \frac{1}{4\pi\epsilon_0} \iint \frac q {R^{2}}\,\mathbf {\hat{r}}\cdot R^2 \sin \theta \text \,d\theta \,\text d\phi \,\mathbf {\hat{r}}
= \frac{q}{\epsilon_0}\,.
$$
Notice that the radius of the sphere cancels out, for while the surface area goes up as $r^2$, the field goes down as $\frac{1}{r^2}$, so the product is constant.

> *Remark:* This makes good sense because the same number of field lines pass through any sphere centred at the origin! If it is enclosed, all the field lines pierce through, if it is not enclosed all field lines that do enter will also exit!

Because the result is independent of the radius of the sphere, we can now use the superposition principle!
$$\sum_{i=1}^{n}\oint\mathbf E_{i} \cdot d \mathbf a =\sum_{i=1}^{n}\frac{q_i}{\epsilon_0} 
\implies \oint\mathbf E \cdot d \mathbf a = \frac{Q_{\text {enc}}}{\epsilon_0}\,.
$$
And that is, is in fact, for any closed surface! The differential form derivation just uses the [[Divergence Theorem]] and the fact that $Q_{\text{enc}}=\int_{\mathcal V}\rho \, \text d  \tau$.
$$
\int_{\mathcal V} (\nabla \cdot\mathbf E) \, \text d \tau = \int_{\mathcal V} \frac{\rho}{\epsilon_0}\, \text d \tau \implies \nabla \cdot\mathbf E = \frac{\rho}{\epsilon_0}\quad\blacksquare
$$

# Gauss's Law $\iff$ Coulomb's Law 
We have just proven that the [[Electric Field]] (which is just an extension of [[Coulomb's Law]]) implies *Gauss's Law*! However, we can take it one step further and show that *Gauss's Law* implies *Coulomb's Law*!

***Proof.*** Suppose a point charge $q$ lies at the centre of a spherical gaussian surface of radius $R$. Due to polar and azimuthal symmetry, we know that the electric field must be radial and uniform over the sphere. Consequently, the flux, as given by Gauss's law, is
$$
\oint \mathbf{E}\cdot d\mathbf{a}=4\pi R^2|\mathbf{E}|=\frac{q}{\epsilon_{0}}\,.
$$
Which means the electric field of a point charge is
$$
\mathbf{E}=\frac{q}{4\pi\epsilon_{0}} \frac{1}{r^2}\,\mathbf{\hat{r}}\,.
$$
Once again, applying the superposition principle (as in [[Electric Field]]), we obtain
$$
\mathbf E (\mathbf r)=\frac{1}{4 \pi \epsilon_0} \int_V \frac{\rho (\mathbf r')}{|\mathbf d|^2}\hat{\mathbf d}\,d\tau'\quad\blacksquare
$$



