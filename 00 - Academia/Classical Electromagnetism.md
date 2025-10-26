Electromagnetic forces are abundant: the normal force, friction, and the chemical bonds between atoms are all examples of electromagnetic forces; needless to say Electricity & Magnetism (*ENM*) is important.

The language of these theories is [[Vector Calculus]]. In particular, fluency with [[Spherical Coordinates (ENM)]] & [[Cylindrical Coordinates (ENM)]] is required. The only poisonous snake that lurks in this area is vector addition; *always add vectors in cartesian*! We then perform calculus on them; often using the [[Fundamental Theorem of Line Integrals]], [[Divergence Theorem]], and [[Stoke's Theorem]].

## Electrostatics

> ***Quick Links:*** [[Coulomb's Law]]; [[Electric Field]]; [[Gauss's Law]]; [[Electric Flux]]; [[Electric Field Lines]]; [[Curl of E]]; [[Electric Potential]]; [[Poisson's Equation (ENM)]]; [[Laplace's Equation (ENM)]]; [[Electrostatic Boundary Conditions (Vacuum)]]; [[First Uniqueness Theorem (ENM)]]; [[Separation of Variables (ENM)]]; [[Method of Images (ENM)]]; [[Multipole Expansion (Electric Potential)]]; [[Electrostatic Work]]. 

*ENM* begins with *electrostatics*, where all source charges are stationary, though the test charges may move.

> [!remark]
> **Remark:** Electrostatics is actually the study of non-time-varying electric fields, however, it makes sense that such fields are created by stationary distributions!

The pillar of electrostatics is [[Coulomb's Law]]. It describes the force between two charged particles. From this pillar arises the notion of the [[Electric Field]].

> [!remark]
> **Remark:** Maxwell himself came to believe that electric and magnetic fields are stresses and strains in an invisible primordial jellylike "ether." But I simply think of it as an entity of influence filling space.

This is pretty much all of electrostatics, the rest of the study is just to make our lives easier by avoiding those nasty integrals!

In problems with much symmetry we leverage [[Gauss's Law]]! Essentially, the law relates [[Electric Flux]] and the charge enclosed inside an arbitrary *Gaussian Surface*.

> [!note]
> **Note:** The concept of flux is usually visualised as [[Electric Field Lines]] piercing a given surface!

Gauss's law established that $\nabla \cdot \mathbf{E}={\rho}/{\epsilon_{0}}$, this raises the question: 
$$
\mathbf{\nabla} \times \mathbf{E}=\,?
$$
After all, a vector field is characterised by both its divergence and its curl. Turns out that the [[Curl of E]] always vanishes in *electrostatics*. In other words, $\mathbf{E}$ is conservative! 

This startling result alludes to the notion of [[Electric Potential]], which is one of the most, if not the most, useful quantities in electrostatics. In practice, we don't directly control $\mathbf{E}$, instead we work with $V$! 

The elegant relation between the curl and divergence of $\mathbf{E}$ is formulated as [[Poisson's Equation (ENM)]]! In regions where $\rho(\mathbf{r})$ vanishes, Poisson's equation reduces to [[Laplace's Equation (ENM)]]. To solve such *PDE*s we use the [[Electrostatic Boundary Conditions (Vacuum)]] that characterise our understanding of electrostatic fields and potentials.

The primary task of electrostatics is to find the electric field of a stationary charge distribution. Mainly, we use Coulomb's law or find the potential of a localised charge distribution. Both of these integrals still remain nasty, and what's more is that sometimes we don't even know $\rho$!

For these reasons, we study Laplace's equation! Laplace's equation paired with the [[First Uniqueness Theorem (ENM)]] is a license to our imagination. It doesn't matter *how* we come to our solution; if it satisfies Laplace's equation, and is correct on the boundaries, then it's right! Additionally, since we are dealing with *PDE*s the appearance of [[Separation of Variables (ENM)]] is also warranted.

> [!remark]
> **Remark:** The [[Method of Images (ENM)]] is a creative exploitation of this license!

Even then, we are not able find analytic solutions sometimes, after all, there is only one unique solution! In such cases, we resort to [[Multipole Expansion (Electric Potential)]], a method used to approximate potentials of localised distributions at large distances!

Up until now we have dealt with source charges being still and found various ways to find the field in space. Now we want to reason about the energy it takes to build such configurations. Namely, how much potential energy is stored inside configurations. Thus, we introduce [[Electrostatic Work]]! One important result of *electrostatics* is that $\mathbf{E}$ is conservative because its curl is $0$; this means that [[Work Integrals]] are path independent!

## Electric Fields in Matter
*Most* everyday objects belong to one of two large classes: conductors or insulators.

[[Conductors]] are used everywhere, so it is of great use to analyse their electrostatic properties! In electrostatics, the charges inside conductors always distribute themselves in way such that $\mathbf{E}_{\text{in}}=0$, this phenomenon is called *electrical induction* ([[Induced Charges]]). Such induced charges reside on the surface and experience a force due to external fields ([[Surface Charge and Force on a Conductor]]).

> [!remark]
> **Remark:** [[Capacitors]] are crowned as the king of conductors and with the material thus far, we can gain valuable understanding as to what they are!

[[Dielectrics]], on the other hand, don't have as dramatic of a rearrangement as conductors, instead they get [[Induced Dipoles]]. However, some molecules have built-in, permanent dipole moments; namely, polar molecules. To understand the [[Alignment of Polar Molecules]], we study the torque the dipole moment experiences. The external electric field causes the dielectric to *stretch* or *rotate* as discussed in the previous sections; these two mechanisms produce basically the same result: *a lot of little dipoles pointing in the direction of the field*. The material is then said to be *polarised* ([[Polarisation]]).

*So, what is the field created by a polarised object?* To answer this we first need to arm ourselves with the concept of [[Bound Charges]], because if we know the charge distribution inside, all that's left is to compute the field created by that distribution!

Unfortunately however, in a typical problem, we usually do not know $\rho_{B}$! For this reason, [[Electric Displacement]] is a useful way around the pesky bound charges as it makes reference to only free charges. In particular, whenever requisite symmetry is present we can immediately calculate $\mathbf{D}$ using standard Gauss's Law methods! With this new quantity comes a new set of [[Electrostatic Boundary Conditions (Matter)]] that characterises the behaviour of $\mathbf{D}$.

Up until now we did not commit ourselves to the *causes* of $\mathbf{P}$, rather we studied its *effects*. This is mainly due to the complications discussed in previous sections. But there is one predictable class of dielectrics; [[Linear Dielectrics]]!

The main reason linear dielectrics are "predictable" is because the polarisation that is ensued inside the medium is proportional to the electric field. One major consequence is that $\rho_{b}=0$ inside a linear, homogenous, and undoped dielectric! Essentially, within such a dielectric, Laplace's equation is satisfied! Therefore, all the machinery and tools we have carries over to [[Boundary Value Problems (Linear Dielectrics)]].

It takes work to charge up a capacitor, but what about capacitors with dielectrics? [[Energy in Dielectric Systems]] have lots of caveats and technicalities so beware of them.

## Magnetostatics
Up to now we have confined ourselves to the simplest case *electrostatics*, now we consider the forces between charges in motion. A stationary charge produces only an electric field $\mathbf{E}$, whereas a moving charge also generates a magnetic field $\mathbf{B}$ as well!

This magnetic field generates a magnetic force $\mathbf{F}_{\text{mag}}=Q(\mathbf{v}\times \mathbf{B})$; this is known as the [[Lorentz Force Law]]. One implication of this law is that *magnetic forces do no work*!

> [!remark]
> **Remark:** Magnetic forces may alter the direction in which a particle moves, but they can not speed it up or slow it down.

Magnetism deals with the motion of charges, to describe this motion we use [[Currents]]. Simply put, it is defined as the charge per unit time passing a given point.

Steady currents produce magnetic fields that are constant in time; the theory of steady currents is called *magnetostatics*! A current is steady if $\mathbf{\nabla}\cdot \mathbf{J}=0$ and the magnetic field generated is given by the [[Biot-Savart Law]].

The Biot-Savart law produces an expression for the magnetic field, but it is beyond nasty because of the cross product! So, in search for some better methods, we seek to characterise $\mathbf{B}$ in different ways, starting with the [[Divergence & Curl of B]].

If you went through that nasty derivation, you should now believe that $\mathbf{\nabla \cdot B}=0$ and $\mathbf{\nabla \times B}=\mu_{0}\mathbf{J}$! The curl of $\mathbf{B}$ is given a special name, namely [[Ampere's Law]]. Why the special name? Because it yields an extraordinarily efficient way of calculating $\mathbf{B}$ given enough symmetry! Also, just as $\mathbf{\nabla \times E}=0$ permitted a electric scalar potential, $\mathbf{\nabla \cdot B}=0$ invites a [[Magnetic Vector Potential]]! At large distances, it suffices to form an approximation for the vector potential, to do so, a [[Multipole Expansion (Magnetic Vector Potential)]] is in order.

But since we are throwing around *PDE*s left, right, and centre, we should probably also figure out some [[Boundary Conditions (Magnetism)]].

## Magnetic Fields in Matter
If you examine a piece of magnetic material on an atomic scale you would find tiny currents produced by electrons orbiting and spinning about their axes.

When an electron spins about an axis, it can be represented as a tiny dipole moment. However, there is always a torque that aligns the moment with the external $\mathbf{B}$ field ([[Torque on Magnetic Dipoles]]). This torque that aligns a bunch electrons, producing a macroscopic effect; namely, *paramagnetism*!

However, electrons don't only spin, they also *revolve* around the nucleus. This orbital motion is what accounts for *diamagnetism* ([[Effect of a Magnetic Field on Atomic Orbits]]). But, *diamagnetism* is typically much weaker than paramagnetism, and is therefore observed mainly in atoms with even numbers of electrons.

Ordinarily, when a sample is placed in a field, there is a net alignment of these dipoles! This phenomenon is labelled *magnetic polarisation* and is characterised by [[Magnetisation]].

But now it is reasonable to ask: *What is the field produced by a magnetised object?* To understand this, much like in electrostatics, we must introduce the notion of [[Bound Currents]]! Namely, $\mathbf{J}_{b}(\mathbf{r}')$ and $\mathbf{K}_{b}(\mathbf{r'})$.

With these quantities we can then describe the total current density as $\mathbf{J}=\mathbf{J}+\mathbf{J}_{b}$ and apply Ampere's law! Through this process we discover the [[Auxiliary Field]]!

***TO DO:***
- [[Boundary Conditions (Magnetics)]]
- [[Magnetic Susceptibility and Permeability]]

## Electrodynamics
$$
\begin{align*}
\nabla \cdot \mathbf{E} & = \frac{\rho}{\epsilon_0} \\
\nabla \cdot \mathbf{B} & = 0 \\
\nabla \times \mathbf{E} & = -\frac{\partial \mathbf{B}}{\partial t} \\
\nabla \times \mathbf{B} & = \mu_0 \mathbf{J} + \mu_0 \epsilon_0 \frac{\partial \mathbf{E}}{\partial t}
\end{align*}
$$
Finally, we have formulated Maxwell's equations! Together, with the *Lorentz force law*,
$$
\mathbf{F}=q(\mathbf{E}+\mathbf{v\times B})\,,
$$
they summarise the entire theoretical content of *classical electrodynamics*. Even the continuity equation, which is the mathematical representation of conservation of charge, can be derived by taking the divergence of the curl of $\mathbf{B}$!

> [!remark]
> **Remark:** The symmetry of these equations beg for the existence of [[Magnetic Charge]], however, they simply do not exist; $\rho_{m}=0$ everywhere!

The above equations are complete and correct, however, when you are working with materials that are subject to electric and magnetic polarisation, there is a convenient way to write them, namely, [[Maxwell's Equations in Matter]]!

***TO DO:***
- [[Ohm's Law]]
- [[Electromotive Force]]
- [[Motional emf]]
- [[Faraday's Law]]
- [[The Induced Electric Field]]
- [[Maxwell's Equations]]