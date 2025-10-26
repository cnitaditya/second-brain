![[Pasted image 20250420100027.png]]

*Question.* In a typical circuit, say, a battery hooked up to a light bulb, the current is the same all the way around the loop. How? Is the driving force not in the battery? Should the push on the charges far away from the source not be weaker?

*Answer.* If the current were not the same all the way around, charge would be accumulating somewhere and the electric field of this accumulation is in a direction as to even out the flow! For example, lets say that the current entering a bend is larger than the current leaving.

![[Pasted image 20250420100243.png]]

Evidently, the field *opposes* the current entering and *promotes* the current leaving the bend until these currents are equal; this equilibrium is reached so quickly that we can assume that the current is the same all around the circuit.

So, there are really two forces (per unit charge) involved in driving current around a circuit: *the source* $\mathbf{f}_{s}$ and an *electrostatic force* (which serves to communicate the source's influence to distant parts of the circuit).
$$
\mathbf{f}=\mathbf{f}_{s}+\mathbf{E}
$$
The physical agency responsible for $\mathbf{f}_{s}$ can be many different things: in a battery it's a chemical force; in a piezoelectric crystal, mechanical pressure is converted into an electrical impulse; in a thermocouple it's a temperature gradient that does the job. Whatever the *mechanism*, its net effect is determined by the line integral of $\mathbf{f}$ around the circuit.
$$
\boxed{\varepsilon\equiv \oint \mathbf{f}\cdot d\mathbf{l}=\oint \mathbf{f}_{s}\cdot d\mathbf{l}}
$$
> *Note:* Because $\oint \mathbf{E}\cdot d\mathbf{l}=0$ for electrostatics fields, it doesn't matter whether we use $\mathbf{f}$ or $\mathbf{f}_{s}$!

$\varepsilon$ is called the *electromotive force*, or *emf*, of the circuit!

> *Remark:* It's a lousy term since this is not a force at all, it's the *integral* of a force per unit charge. Some people prefer *electromotance*, but *emf* is the standard.

As established earlier, within an ideal source of emf, the charges are not accelerating, namely, the net force on each charge is zero! The potential difference between the terminals ($a$ and $b$) is therefore
$$
V=-\int_{a}^b \mathbf{E} \cdot d\mathbf{l}=\int_{a}^b \mathbf{f}_{s} \cdot d\mathbf{l}=\oint \mathbf{f}_{s}\cdot d \mathbf{l}=\varepsilon
$$
> *Note:* We can extend the integral to the entire loop because $\mathbf{f}_{s}=0$ outside the source.

In summary:
- The current is the same all the way around a loop because the electrostatic forces between the charges smooth out the flow
- There are two forces that drive current around a circuit: *the source* $\mathbf{f}_{s}$ and an *electrostatic force* $\mathbf{E}$
- Whatever the source, its net effect is determined by the integral around the loop


