Let's now consider a system of *two*  [[Einstein Solids]] $A$ and $B$ that can share energy back and forth. For simplicity, we'll assume that the two solids are weakly coupled so that the exchange of energy between them is much slower than the exchange of energy among atoms within each solid. Then, the individual energies of the solids, $U_{A}$ and $U_{B}$, will change only slowly; over sufficiently short time scales they are essentially fixed.

We will use the word macrostate to refer to the state of the combined system, as specified by the constrained values of $U_{A}$ and $U_{B}$. For any such macrostate we can compute the [[Multiplicity]]; however, on longer time scales the values of $U_{A}$ and $U_{B}$ will change, so we'll also talk about the total multiplicity for all allowed values of $U_{A}$ and $U_{B}$.

Starting with a very small system, in which each of the solids contains only three harmonic oscillators and they contain a total of six units of energy:
$$
N_{A}=N_{B}=3\,;\quad q_{\text{total}}=q_{A}+q_{B}=6\,.
$$
There are seven possible macrostates for $A$: $q_{A}=0,\dots,6$. Likewise, there are seven more corresponding macrostates for $B$: $q_{B}=6,\dots,0.$ We can then compute the multiplicities of each macrostate. Consequently, $\Omega_{\text{total}}=\Omega_{A}\Omega_{B}$.

![[Pasted image 20250521214001.png]]

> ***Fundamental Assumption of Statistical Mechanics:*** In an isolated system in thermal equilibrium, all accessible microstates are equally probable.

This histogram paired with this fundamental assumption shows that the  Einstein solid $A$ will tend to gain more energy if it started with $0$ and lose energy if it started with $6$. Once again, this is entirely probabilistic, it is only because some macrostates are more probable than others.

> The spontaneous flow of heat *stops* when a system is at, or very near, its *most likely macrostate*.

Notice that this is not a fundamental law, rather, it is a *strong statement* about probabilities. To make the statement stronger we should consider systems with not just a few hundred particles, but more like $10^{23}$. Unfortunately, even a computer can not calculate such enormous multiplicities. However, we can make some nice approximations to tackle this problem analytically.