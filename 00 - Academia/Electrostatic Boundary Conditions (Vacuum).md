$$
\begin{cases}
E^\perp_{\text{above}}-E^\perp_{\text{below}}=\frac{\sigma}{\epsilon_{0}}  \\
E^\parallel_{\text{above}}=E^\parallel_{\text{below}}
\end{cases}
\qquad
\begin{cases}
\frac{ \partial V_{\text{above}}   }{ \partial n }-\frac{ \partial V_{\text{below}}   }{ \partial n }=-\frac{\sigma}{\epsilon_{0}} \\
V_{\text{above}}=V_{\text{below}}
\end{cases}
$$
These *electrostatic boundary conditions* are what characterise the behaviour of an [[Electric Field]] and its corresponding [[Electric Potential]]! Indeed, they are not very handy when using [[Coulomb's Law]] or [[Gauss's Law]] (other than some intuition behind the discontinuities); however, when it comes to solving *PDE*s, namely, [[Poisson's Equation (ENM)]] or [[Laplace's Equation (ENM)]], it is no surprise that these boundary conditions are essential!

# Derivation
$$
\boxed{E^\perp_{\text{above}}-E^\perp_{\text{below}}=\frac{\sigma}{\epsilon_{0}}}
$$
***Proof.*** To understand the behaviour of $E_{\perp}$, we use [[Gauss's Law]]! So, suppose we draw a wafer-thin Gaussian pillbox, extending just barely over the edge in each direction.

![[Pasted image 20250315174711.png]]

From Gauss's law we can then derive by how much exactly the electric field jumps by.
$$
\oint \mathbf{E}\cdot d\mathbf{a}=AE_{\text{above}}^\perp- AE^\perp_{\text{below}}=\frac{\sigma  A}{\epsilon_{0}}
$$
$$
E_{\text{above}}^\perp- E^\perp_{\text{below}}=\frac{\sigma}{\epsilon_{0}}\quad\blacksquare
$$

---
$$
\boxed{E^\parallel_{\text{above}}=E^\parallel_{\text{below}}}
$$
***Proof.*** To understand the behaviour of $E_{\parallel}$, we can draw a tiny loop as follows, and compute the work integral ([[Work Integrals]]) around it. Since the work integral vanishes ([[Curl of E]] is $0$) we can then state:

![[Pasted image 20250315183920.png]]

$$
\oint_{C}\mathbf{E}\cdot d\mathbf{l}=lE^\parallel_{\text{above}}-lE^\parallel_{\text{below}}=0
$$
$$
\boxed{E^\parallel_{\text{above}}=E^\parallel_{\text{below}}}
$$
---
$$
\boxed{\frac{ \partial V_{\text{above}}   }{ \partial n }-\frac{ \partial V_{\text{below}}   }{ \partial n }=-\frac{\sigma}{\epsilon_{0}} }
$$
***Proof.*** As discussed above, we understand that the normal component of the electric field suffers a discontinuity whilst the tangential component remains conserved. Recast in terms of electric potential, the boundary condition is
$$
\mathbf{E}_{\text{above}}-\mathbf{E}_{\text{below}}=-(\nabla V_{\text{above}}-\nabla V_{\text{below}})=\frac{\sigma}{\epsilon_{0}}\mathbf{\hat{n}}\,.
$$
Or, more conveniently,
$$
\frac{ \partial V_{\text{above}}   }{ \partial n }-\frac{ \partial V_{\text{below}}   }{ \partial n }=-\frac{\sigma}{\epsilon_{0}}\quad\blacksquare
$$

---
$$
\boxed{V_{\text{above}}=V_{\text{below}}}
$$
***Proof.*** Suppose we integrate along a path that pierces the boundary of the surface. Consequently,
$$
V_{\text{above}}-V_{\text{below}}=-\int_{\mathbf{a}}^\mathbf{b}\mathbf{E}\cdot d\mathbf{l}\,.
$$
As the path length shrinks to zero, so too does the integral!
$$
V_{\text{above}}=V_{\text{below}}\quad\blacksquare
$$


