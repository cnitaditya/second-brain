# Introduction to Quantum Mechanics

> ***Quick Links:*** [[Harmonic Oscillator]], [[Free Particle]], [[Bound & Scattering States]] 


> ***Quick Links:*** 

# Principles of Quantum Mechanics
## Mathematical Introduction

> ***Quick Links:*** [[Vector Space]]; [[Linear Independence]]; [[Inner Product]]; [[Dual Spaces]]; [[Expansion of Vectors in an Orthonormal Basis]]; [[Adjoint Operation]]; [[Gram-Schmidt Procedure]]; [[Subspace]]; [[Linear Operator]]; [[Matrix Elements of Linear Operators]]; [[Identity Operator]]; [[Projection Operator]].


The subject of [[Linear Algebra]] is foundational to *quantum mechanics*. It is through the abstract notion of a [[Vector Space]] with which we will quantify *quantum states*. We use *kets* to denote elements of this vector space. For the purposes of *quantum mechanics*, the field over which our vector space will be defined is either real or complex. 

To actually represent our vectors we need [[Bases]] which stems from the concept of [[Linear Independence]] and [[Span]]. This allows for a unique representation for each ket in a given basis.

In abstract linear algebra we also generalise the tried and true *dot product* to the [[Inner Product]] which is, strictly speaking, defined on a [[Dual Spaces]]. 

> [!axiom]
> An *inner product* on a complex vector space must obey
> - *Skew-symmetry*: $\braket{ V | W }=\braket{ V | W }^*$
> - *Positive semi-definiteness*: $\braket{ V | V }\geq 0$ and $\braket{ V | V }=0 \iff \ket{V}=\ket{0}$
> - *Linearity*: $\bra{V}\,(a\ket{W}+b\,\ket{Z})=\braket{ V | aW +bZ}=a\braket{V|W}+b\braket{V|Z}$

Through this *inner product*, we can express any ket as a linear combination of vectors in an orthonormal basis ([[Expansion of Vectors in an Orthonormal Basis]]). 

Since every *ket* has an associated *bra*, it is useful to know how to get from one to the other; the [[Adjoint Operation]] is what does this.

Sometimes, we are not given an orthonormal basis, instead, just a regular linearly independent one. This makes the use of the inner product vastly more tedious, hence, through the [[Gram-Schmidt Procedure]], we always want to form an orthonormal basis given a regular one!
- [[Subspace]] 
- [[Linear Operator]] 
- [[Matrix Elements of Linear Operators]] 
	- [[Identity Operator]]
	- [[Projection Operator]]
## Postulates of Quantum Mechanics

> [!danger] Postulate 1
> The state of the particle is represented by a vector $\ket{\psi(t)}$ in a Hilbert space.

> [!danger] Postulate 2
> The independent variables $x$ and $p$ of classical mechanics are represented by Hermitian operators $X$ and $P$ with the following matrix elements in the eigenbasis of $X$ $$\begin{align}\braket{x|X|x'}& =x\delta(x-x') \\ \braket{ x | P | x' }& =-i\hbar\delta'(x-x')\end{align}$$ The operators corresponding to dependent variables $\omega(x,p)$ are given Hermitian operators $\Omega(X,P)=\omega(x\to X, p\to P)$.

> [!danger] Postulate 3
> If the particle is in a state $\ket{\psi}$, measurement of the variable $\Omega$ will yield one of the eigenvalues $\omega$ with probability $P(\omega)\propto |\braket{ \omega | \psi }|^2$. The state of the system will change from $\ket{\psi}$ to $\ket{\omega}$ as a result of the measurement.

> [!danger] Postulate 4
> The state vector $\ket{\psi(t)}$ obeys the *Schrodinger equation* $$i\hbar \frac{d}{dt}\ket{\psi(t)}=H\ket{\psi(t)},$$ where $H(X,P)=\mathscr H(x\to X,p\to P)$ is the quantum Hamiltonian operator and $\mathscr H$ is the Hamiltonian for the corresponding classical problem.



