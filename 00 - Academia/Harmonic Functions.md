$$
\nabla^2 \phi =0 
$$
> [!definition]
> **Definition:** A real valued function $\phi(x,y)$ is said to be *harmonic* in a domain $D$ if all its second-order partial derivatives exist and are continuous in $D$ and if, at each point in $D$, $\phi$ satisfies Laplace's equation.

The sources of these harmonic functions are the real and imaginary parts of analytic functions. 

> [!theorem]
> **Theorem:** If $f(z)= u(x,y)+iv(x,y)$ is analytic (holomorphic) in a domain $D$, then each of the functions $u(x,y)$ and $v(x,y)$ is harmonic.

> [!proof]
> **Proof:** Let $f(z)=u(x,y)+iv(x,y)$ such that it is analytic. Consequently, by the symmetry of mixed partial derivatives, it follows $\frac{ \partial  }{ \partial x }\frac{ \partial u }{ \partial y }=\frac{ \partial  }{ \partial y }\frac{ \partial u }{ \partial x }$. Additionally, since the Cauchy-Riemann equations are satisfied $\frac{ \partial^{2} v}{ \partial x ^{2}}=-\frac{ \partial^{2}v }{ \partial y^{2} }$.

If we are given a harmonic function $u(x,y)$, we can find a another harmonic function $v(x,y)$ such that $u+iv$ is analytic; such a function $v$ is called the *harmonic conjugate*.

> [!remark]
> **Remark:** The level curves of harmonic functions and their harmonic conjugates intersect at right angles because the dot product of the gradient of each part are zero.


