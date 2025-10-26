[[Coulomb's Law]] can be extended to describe the *electric field* produced by a distribution of charges. At the moment, we can define an electric as follows:

> [!definition]
> **Definition:** An *electric field* is the force per unit charge acting at a given point. Specifically, it is a vector function of position, denoted by $\mathbf{E}\,$.

In practice, one must be *careful* in the definition of the electric field.It is not necessarily the force that one would observe by fixing one unit of charge on a pith ball. The unit charge itself might be so large that its own field can influence the distribution we plan on measuring!

Instead, one must use a limiting process whereby the force to charge ratio is measured for smaller and smaller amounts of charge. These limiting values of magnitude and direction define the magnitude and direction of the electric field.

The electric field at a point due to a system of discrete point charges is given by:
$$
\frac{1}{4\pi \epsilon_0}\sum^{n}_{i=1}\frac{q_i}{(d_i)^2}\,\hat{\mathbf d_i}
$$

For a continuous charge distribution, instead of discrete charges $q_{i}$, we have tiny charges $dq=\rho(\mathbf{r}')\,d\tau'$ that we integrate over to obtain the electric field!
$$
\mathbf E (\mathbf r)=\frac{1}{4 \pi \epsilon_0} \int_V \frac{\rho (\mathbf r')}{|\mathbf d|^2}\hat{\mathbf d}\,d\tau'
$$
To set up a such an integral, draw the distribution with a specified coordinate system. Then, draw $\mathbf{r}$, $\mathbf{r'}$, $\mathbf{d}$ and compute their components *in cartesian*.

> [!remark]
> **Recall:** We add components in cartesian, spherical and polar systems are portable systems!