*Thermal physics* deals with a large number of particles, anything big enough to see with our eyes. In this range, we can't possibly track each particle's motion, instead we assume the particles move randomly and use probability to predict macroscopic behaviour.

Some properties of bulk matter don't depend on the microscopic details of atomic physics; such results and the principles that generalize them form the *thermodynamics*.

But to understand matter in more detail, we must extrapolate the quantum behaviour of atoms, using the laws of statistics, to make the connection between one atom and $10^{23}$. This underlying explanation of thermodynamics, comprises the subject of *statistical mechanics*. Essentially, it predicts macroscopic behaviour by extrapolating microscopic behaviour.

## Energy in Thermal Physics
To start with thermodynamics, we need to familiarise ourselves with the notion of *temperature*. Temperature, however, is fundamentally intertwined with energy which makes it hard to conceptualise and define precisely. Therefore, for the time being, we will construct and use a simple *operational definition* for temperature ([[Temperature (Operational)]])!

> ***Temperature*** is what you measure with a thermometer.

One of the most fundamental properties of temperature is that two objects in thermal contact, after a long time, will be at the same temperature. In other words, they will be in *thermal equilibrium*.

The theory we learn has to be tested and applied onto real matter. The simplest candidate we can analyse is the famous [[Ideal Gas]] which comes paired with the simple relation $PV=nRT\,$. It is with this substance that we find a surprising relationship between temperature and translational kinetic energy.
$$
\overline{K}_{\text{trans}}=\frac{1}{2}m(\overline{v^2_{x}+v^2_{y}+v^2_{z}})=\frac{3}{2}kT
$$
> *Remark:* This link between temperature and energy for ideal gases is actually a special case of a much more general result called the [[Equipartition Theorem]]!

*Energy* is a very confusing and abstract quantity, we do know, however, that it's conserved. So if we ended up with more energy than we started, it must've come from somewhere! In thermodynamics, the two fundamental modes of energy transfer are [[Heat and Work]].

> ***Heat*** is defined as any spontaneous flow of energy from one object to another, caused by a difference in temperature between the two objects.

> ***Work***, in thermodynamics, is defined as any other transfer of energy into or out of the system. 

It is also at this point in our journey where we introduce the *first law of thermodynamics*, which is just a statement on the conservation of energy!

> ***First Law of Thermodynamics:*** $\Delta U=Q+W$

To quantify how much *heat* we put into a system, it is useful to define the [[Heat Capacity]] and [[Latent Heat]] of an object. These empirical parameters help quantify how much energy went into our systems as heat!

On the other hand, to quantify how much *work* is done on our system, we must be more specific because there are many varieties. In thermodynamics, the most important type is [[Compression Work]]. For now, it is important to introduce two idealised ways of compressing a gas: [[Isothermal Compression]] and [[Adiabatic Compression]].

We have already introduced some modes through which energy can be *transferred*, however, it is *absolutely essential* to clearly understand the difference between *internal energy* and *modes of energy transfer*!

To do so, let's consider the below $PV$ diagram, we can take either the red or blue path to get from $A\to B$. It is kind of abstract to work with just a $PV$ diagram so I find it helpful to picture a piston being compressed from state $A\to B$. If you compare the work done in each case, the values are clearly different, the same happens for $Q$!

![[35832.jpg]]

$W$ and $Q$ are both *path dependent variables*. However, no matter how energy was transferred into and out of the system, the system started from the same initial state and ended up in the same final state. In other words, the energy inside the system in the beginning and at the end is *equal*.

This means that $\Delta U$ *must* be the same for both paths, regardless of how much work or heat was exchanged along the way. Since $\Delta U$ depends only on the initial and final states, and not the path taken, it is called a *state variable*. Another extremely useful and important *state variable* is [[Enthalpy]]. Both $U$ and $H$ are part of the *four thermodynamic potentials* and carry the same physical information, however, depending on the process one might serve as an easier energy bookkeeper!

## The Second Law
The previous section hammered home the different types of energy transfers that usually take place in thermodynamics systems. It also, *hopefully*, emphasised the difference between the thermodynamic potentials and transferred energy. In this section we aim to answer the following question:

> Why does energy spontaneously flow from hotter objects to cooler objects?

It is also at this point where we *heavily* rely on the math department, specifically, we need some [[Combinatorics]], [[Probability]], and [[Statistics]]! 

Why? As mentioned in the beginning, thermal physics deals with a *very large* number of particles, to *deterministically* define the macroscopic behaviour of matter, we would need complete information: each particle’s _momentum_, _position_, and all the forces acting between them at every moment in time. This is an insane ask, and in fact, [[Quantum Mechanics]] says an impossible one! So naturally, we are forced to sacrifice *determinism* and instead use the laws of statistics!

To begin answering our question, we need to arm ourselves with a few fundamental definitions, namely, *microstates*, *macrostates*, and [[Multiplicity]]. For the following definitions, let $S$ denote a sample space that represents the set of all possible *microscopic states* a system could be in.

> ***Definition:*** A microstate $w\in S$ is a *complete* specification of the microscopic state of the system.

> ***Definition:*** A macrostate $A \subseteq S$ is the set of all microstates that correspond to the same macroscopic observables.

> ***Definition:*** The multiplicity of a macrostate $A \subseteq S$, denoted by $\Omega(A)$, is simply the number of microstates that are contained within $A$, that is, $|A|$.

Now we want to find the probability of the system being in a certain macrostate, but to do so, we require a critical assumption.

> ***Fundamental Assumption of Statistical Mechanics:*** In an isolated system in equilibrium, all accessible microstates are equally probable.

This simplifying assumption reduces computing probabilities to just counting. Namely, the probability of a macrostate $A$ is simply given by $P(A)=\frac{\Omega(A)}{|S|}$.

Flipping a coin is likely the simplest system one could encounter, but it belongs to a broader class of models known as [[Two-State Systems]], systems where each component can exist in one of two possible states. This category includes not only coin flips, but also physical systems like magnetic spins (up/down), or particles with discrete energy levels.

A particularly important physical realization of this idea are [[Einstein Solids]], where each atom in a solid is modelled as a *quantum harmonic oscillator* that can distribute discrete units of energy between two or more modes. However, examining a single Einstein solid in isolation tells us little beyond the multiplicity of a given configuration. 

The real insight comes when we allow *two weakly coupled Einstein solids to interact* ([[Interacting Systems]]) because energy can now be exchanged between them, and we can begin to study how equilibrium emerges *statistically*.

![[Pasted image 20250521214001.png]]

The probabilities of different macrostates are not evenly distributed, some are *far more* likely than others. If I had to bet my savings on which macrostate the system would be found in, I would naturally choose the one with the highest multiplicity, since it corresponds to the greatest number of microstates, and thus the highest probability. As it turns out, the multiplicity function increases sharply with energy redistribution in a particular way.

- [x] [[Large Systems]]
- [ ] [[Multiplicity of an Ideal Gas]]
- [x] [[Entropy]]

## Interactions and Implications
- [x] [[Temperature]]
- [x] [[Predicting Heat Capacities]]
- [x] [[Measuring Entropies]]
- [ ] [[Paramagnetism]]
- [x] [[Mechanical Equilibrium and Pressure]] 
- [ ] [[Diffusive Equilibrium and Chemical Potential]]

## Engines and Refrigerators
- [x] [[Heat Engines]] 
- [x] [[The Carnot Cycle]] 
- [ ] [[Real Heat Engines]]
	- [ ] [[Steam Engines]]
	- [ ] [[Internal Combustion Engines]]
- [x] [[Refrigerators]]
- [ ] [[Real Refrigerators]]

