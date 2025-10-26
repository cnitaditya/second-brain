The problem at hand is to solve the *time-independent Schrödinger equation* with the potential $V(x)=\frac{1}{2} m\omega^2x^{2}$.
$$
-\frac{\hbar^{2}}{2m} \frac{d^{2}\psi}{dx^{2}}+\frac{1}{2}m\omega^{2}x^{2}\psi=E\psi
$$
We can either solve this using the *power series method* or some *diabolically clever algebra* involving commutators; the latter clearly being more interesting.
## Algebraic Method
We first rewrite the problem in a more suggestive manner.
$$
\frac{1}{2m}\left[ {\hat{p}}^{2} +(m\omega x)^{2} \right]\psi=E\psi 
$$
The basic idea is to factor the *Hamiltonian*, kind of like $u^{2}+v^{2}=(iu+v)(-iu+v)$. But since operators, in general, do not commute, this proves to be a challenge. Nevertheless, we can still try.
$$
\hat{a}_{\pm}\equiv \frac{1}{\sqrt{ 2\hbar m\omega }} (\pm i\hat{p}+m\omega x)
$$
> [!note]
> You can neglect the constants, they are just there for aesthetic reasons, the main idea is to factorise our operator.

$$
\begin{align}
\hat{a}_{-}\hat{a}_{+}& =\frac{1}{2\hbar m\omega}\left(\hat{p}^{2}+(m\omega x)^{2}-im\omega(x\hat{p}-\hat{p}x)\right) \\ \\
& = \frac{1}{2\hbar m\omega}\left(\hat{p}^{2}+(m\omega x)^{2}\right)-\frac{i}{2\hbar}[x,\hat{p}] \\
\end{align}
$$
Notice that we get an extra term involving $[x,\hat{p}]=i\hbar$, which is the *canonical commutation relation*. This is exactly what we have to account for when factoring operators! So our problem now simplifies to
$$
\hat{H}=\hbar\omega\left( \hat{a}_{-}\hat{a}_{+}+\frac{1}{2} \right)\,.
$$
Symmetrically, we could have also found $\hat{H}=\hbar\omega(\hat{a}_{+}\hat{a}_{-}-1/2)$. Now that we have completed the factorisation, we introduce a magical claim.

> [!theorem]
> If $\psi$ satisfies the harmonic oscillator Schrödinger equation with energy $E$, then $\hat{a}_{+}\psi$ also does but with energy $E+\hbar\omega$.

> [!proof]+
> $$\begin{align}\hat{H}(\hat{a}_{+}\psi)& = \hbar\omega(\hat{a}_{+}\hat{a}_{-}+1/2)\hat{a}_{+}\psi \\& = \hbar\omega(\hat{a}_{+}\hat{a}_{-}-1/2+1)\hat{a}_{+}\psi \\& = (\hat{H}+\hbar\omega)\hat{a}_{+}\psi  =(E+\hbar\omega)\hat{a}_{+}\psi\end{align}$$

This amazing result allows us to generate all solutions, given a starting point. The following cat summarises the result perfectly.

![[Pasted image 20251001215008.png]]
But notice that our cat must start from a lowest rung. That is, the ground state. For if we were to continue applying $\hat{a}_{-}$ again and again, we would eventually get negative energy! Therefore, to establish our lowest rung we solve $\hat{a}_{-}\psi_{0}(x)=0$. Tedious algebra and normalisation yields the sought after ground state:
$$
\psi_{0}(x)=\left( \frac{m\omega}{\pi \hbar} \right)^{1/4}e^{-\frac{m\omega}{2\hbar}x^{2}},\,\quad
E_{0}=\frac{1}{2}\hbar\omega\,.
$$
And with the ground state established, we can easily iterate through all states:
$$
\psi_{n}(x)=A_{n}(\hat{a}_{+})^n\psi_{0}(x)\,,\quad E_{n}=\left( n+\frac{1}{2} \right) \hbar\omega\,.
$$
> [!question]
> It is interesting to note how we cleverly bypassed solving differential equations altogether. In particular, we have not explicitly specified boundary conditions at any point in time. So where might they embedded?

