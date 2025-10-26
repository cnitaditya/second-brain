The free particle is what *should* have been the simplest case of all the potentials. That is, $V(x)=0$ everywhere. Classically, this would be motion at constant velocity, but in quantum mechanics, the problem is subtle. For this scenario, the *TISE* reads:
$$
-\frac{\hbar^{2}}{2m} \frac{d^{2}\psi}{dx^{2}}=E\psi\,.
$$
Or, equivalently, we can write
$$
\frac{d^{2}\psi}{dx^{2}}=-k^{2}\psi\,,
$$
where $k=\sqrt{ 2mE }/\hbar$. So, the solutions to this differential equation have general form:
$$
\psi(x)=Ae^{ikx}+Be^{ -ikx }\,.
$$
But unlike the infinite square well, there are no boundary conditions to restrict the possible values of $k$; so, the free particle can carry *any* (positive) energy.
$$
\Psi(x,t)=Ae^{ ik\left( x- \frac{\hbar k}{2m}t \right) }+Be^{ -ik\left( x- \frac{\hbar k}{2m}t \right)  }\,.
$$
But this just represents a wave of unchanging shape, travelling in a direction at some fixed speed $v$. In particular, we can let $k\in(-\infty,\infty)$ and rewrite our general solution as
$$
\Psi(x,t)=Ce^{ ik\left( x- \frac{\hbar k}{2m}t \right) }\,.
$$
So $k>0$ represents right travelling waves and $k<0$ represents left travelling waves. Consequently, these waves have wavelength $\lambda=2\pi/|k|$ and, according to de Broglie, carry momentum $p=\hbar k$.

The phase speed, that is, how fast each point on the wave moves, is
$$
v_{\text{quantum}}=\frac{\hbar|k|}{2m}=\sqrt{ \frac{E}{2m} }=\frac{v_{\text{classical}}}{2}\,.
$$
Apparently the quantum mechanical wave function travels at *half* the particle's speed it is supposed to represent! What's worse is that there is an even more serious problem to confront!

> [!danger]
> The wave function is not normalizable!

$$
\int_{-\infty}^{+\infty} \Psi_{k}^{*}\Psi_{k}=|A|^{2}\int_{-\infty}^{\infty}  1\, dx\,.
$$
Therefore, the separable solutions do not represent physically realisable states. A free particle cannot exist in a stationary state; or, to put it another way, *there is no such thing as a free particle with definite energy*. 

But we can circumvent this issue by making the constants some function $\phi(k)$, and instead of a *sum* over a discrete index (like $n$), we integrate over the *continuous* variable $k$.
$$
\Psi(x,t)=\frac{1}{\sqrt{ 2\pi }}\int_{-\infty}^{+\infty} \phi(k) e^{ ik\left( x- \frac{\hbar k}{2m}t \right) } \, dk 
$$
> [!important] Remark
> In hindsight, this entire discussion could have been avoided if when we noticed that $k$ was continuous because of the lack of boundary conditions. Because then the most general linear combination would have to run through a continuous basis, that is, an integral!

The factor $1/\sqrt{ 2\pi }$ is there for convenience. Notice the analogue to $c_{n}$ in the discrete setting, is $\frac{1}{\sqrt{ 2\pi }}\phi(k)dk$ in the continuous setting. Now, *this* wave function *can* be normalised. But it necessarily carries a *range* of $k$s and hence a continuum of energies and speeds.

In the generic quantum problem, we are given $\Psi(x,0)$ and are asked to find $\Psi(x,t)$. The only problem, now, is that of finding $\phi(k)$. That is, the expansion of $\Psi(x,0)$ in our eigenfunctions $e^{ ikx }$. 
$$
\Psi(x,0)=\frac{1}{\sqrt{ 2\pi }}\int_{-\infty}^{+\infty} \phi(k) e^{ ikx } \, dk 
$$
This is a classical problem in [[Fourier Analysis]]; and the answer is provided by *Plancherel's theorem*. But for a physicist, suffice it to say that we just take the Fourier transform.
$$
\phi(k)=\frac{1}{\sqrt{ 2\pi }} \int_{-\infty}^{+\infty} \Psi(x,0) e^{ -ikx }\, dx \,.
$$
But of course, there has to be some restriction on the allowable functions. The restriction is that the integral exists and is finite.

> [!example]
> Let's try and determine $\Psi(x,t)$ of a free particle, which is initially localized in the range $-a<x<a$, is released at time $t=0$: $$\Psi(x,t)=\begin{cases}A\,, & -a<x<a,\, \\0\,,  & \text{otherwise}\,.\end{cases}$$
> - As usual, we first normalise the wavefunction, yielding $A=1/\sqrt{ 2a }$.
> - Then, we calculate $\phi(k)$ using the Fourier transform: $$\phi(k)=\frac{1}{\sqrt{ \pi a }} \frac{\sin(ka)}{k}\,.$$
> 
> Hence, our final solution takes the form $$\Psi(x,t)=\frac{1}{\sqrt{ 2\pi }}\int_{-\infty}^{+\infty} \phi(k) e^{ i(kx- \frac{\hbar k^{2}}{2m})t } \, dk \,.$$

Now, we can return to the wrong speed paradox noted earlier. Technically, the problem evaporated when we discovered that $\Psi_{k}$ is not a physically realizable state. But, it is still interesting to figure understand the following question:

> [!question]
> How is information about the particle velocity contained in the wave function?

What corresponds to the particle velocity is not the *phase velocity* rather the *group velocity*. So, we should find 




