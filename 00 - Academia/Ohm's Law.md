To make a current flow, you have to push the charges. How fast they move in response to a given push, depends on the nature of the material. For most substances, the current density $\mathbf{J}$ is proportional to the force per unit charge $\mathbf{f}$:

$$
\mathbf{J}=\sigma \mathbf{f}
$$
The proportionality constant $\sigma$ (not surface charge density) is an empirical constant that varies from one material to another, it is called the *conductivity* of the medium. However, most handbooks list the reciprocal of $\sigma$, called the *resistivity*: $\rho=\frac{1}\sigma$ (not volume charge density).

> *Remark:* The resistivity of insulators is astronomically larger than conductors! In fact, for most purposes, metals can be regarded as perfect conductors, with $\sigma=\infty$, and insulators we can pretend $\sigma=0$!

In principle, the force driving the charges could be anything, for our purposes, it is electromagnetic!
$$
\mathbf{J}= \sigma(\mathbf{E}+\mathbf{v\times B})
$$
However, ordinarily, the velocity of the charges is sufficiently small enough to neglect to magnetic contribution.
$$\boxed{\mathbf{J}= \sigma\mathbf{E}}$$
> *Remark:* This seems to contradict the fact that $\mathbf{E}=0$ inside a conductor! However, that is electrostatics, this is not!

In fact this can be taken one step further, the total current flowing from one electrode to the other is proportional to the difference between them:

$$
\boxed{V=IR}
$$
This is the more familiar version of Ohm's law. The constant of proportionality $R$ is called the resistance; it's a function of the geometry of the arrangement and the conductivity of the medium between the electrodes.

The new relationship between $\mathbf{J}$ and $\mathbf{E}$ yields an important consequence,
$$
\frac{1}{\sigma}\nabla \cdot \mathbf{J}=\nabla \cdot \mathbf{E}=0
$$
for *steady* currents and *uniform* conductivity. This implies that the charge density inside is also zero, namely, the charges must reside on the surface! It also follows that Laplace's equation is satisfied within a homogenous ohmic material carrying a steady current.





