Armed with [[Bound Charges]], within [[Dielectrics]], the total charge density can be written as:
$$
\rho=\rho_{B}+\rho_{F}
$$
Applying the differential form of [[Gauss's Law]] ($\nabla \cdot \mathbf{E}=\frac{\rho}{\epsilon_{0}}$), we obtain
$$
\epsilon_{0}\nabla \cdot \mathbf{E}=\rho_{B}+\rho_{F}=-\nabla \cdot \mathbf{P}+\rho_{F} \implies \nabla \cdot {(\epsilon_{0} \mathbf{E}+\mathbf{P})} =\rho_{F}
$$
$$
\mathbf{D}\equiv\epsilon_{0} \mathbf{E}+\mathbf{P}
$$
Where $\mathbf{D}$ is known as the *electric displacement*. Note that $\nabla \cdot \mathbf{D}=\rho_{F}$ or equivalently in integral form $\oint \mathbf{D}\cdot d\mathbf{a}=Q_{\text{F}}$. This is a particularly useful way to express Gauss's Law in the context of dielectrics because *it makes reference to only free charges*, and free charges are the stuff we control!

> *Note:* When we dope a dielectric, a certain polarisation takes place through the mechanisms described in [[Induced Charges]] and [[Alignment of Polar Molecules]]. Therefore, in a typical problem, we know $\rho_{F}$ but not $\rho_{B}$!

> *Remark:* We cannot apply Gauss's Law precisely at the surface of a dielectric, because $\rho_{B}$ blows up, taking the divergence of $\mathbf{E}$ with it; but everywhere else the logic is sound, reminiscent of the regular Gauss's law as well. This is why the surface bound charge $\sigma_{B}$ were left out in this derivation.

Gauss's Law in this context looks deceptively similar to the one we are familiar with. Some might be tempted to conclude that $\mathbf{D}$ is "just like" $\mathbf{E}$. This seductive reasoning is unfortunately untrue as the parallel between $\mathbf{E}$ and $\mathbf{D}$ is a little more subtle.

A vector field is characterised by its divergence *and* curl. In electrostatics, the curl of $\mathbf{E}$ is $0$; for $\mathbf{D}$ to be "just like" $\mathbf{E}$, it also must have the same properties, right?

$$
\nabla \times \mathbf{D}=\epsilon_{0} (\nabla \times \mathbf{E})+(\nabla \times \mathbf{P})= \nabla \times \mathbf{P}
$$
*Oppa*! This means that the curl of $\mathbf{D}$ is not always $0$ because there is no general reason to assume that the curl of $\mathbf{P}$ is $0$! The only times where the curl of $\mathbf{P}$ is $0$ is when the entire space is filled with a homogenous linear dielectric or the problem exhibits some sort of spherical, cylindrical, or planar symmetry!