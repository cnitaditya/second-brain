Just as the spontaneous exchange of energy between systems is governed by [[Temperature]], the spontaneous exchange of volume is governed by pressure.

Consider two systems, say gases, separated by a movable partition. The systems are free to exchange both energy and volume, but the total energy and volume are fixed. Consequently, the total [[Entropy]] is a function of two variables, $S(U_{A},V_{A})$. The second law of thermodynamics guarantees, that at equilibrium:
$$
\frac{ \partial S_{\text{total}} }{ \partial U_{A} }=0\quad\text{and}\quad \frac{ \partial S_{\text{total}} }{ \partial V_{A} }=0\,.
$$
Applying the multivariable chain rule, we can obtain the following relationship between entropy and volume:
$$
\frac{ \partial S_{\text{total}} }{ \partial V_{A} }=0\implies \frac{ \partial S_{A} }{ \partial V_{A}  }=\frac{ \partial S_{B} }{ \partial V_{B} }  \,.
$$
From experience, however, we know that when two systems are in mechanical equilibrium, their *pressures* must be equal. Therefore, pressure must be some function of the derivative ${ \partial S }/{ \partial V }$. To, figure out *what* function, we perform dimensional analysis. Entropy has units $\mathrm{J/K}$, so ${{ \partial S }/{ \partial V }}$ has units $\mathrm{Pa/K}$, hence we need to multiply by a temperature. Since we have already assumed that the system is in thermal equilibrium we can multiply by temperature.
$$
\boxed{P=T\left( \frac{ \partial S }{ \partial V }  \right)_{U,\,N}}
$$
> *Remark:* We should also think about whether we want ${{ \partial S }/{ \partial V }}$ to be large or small. Well, entropy wants to increase, so when ${{ \partial S }/{ \partial V }}$ is large, the system really wants to expand, and that's exactly what we mean by pressure!




