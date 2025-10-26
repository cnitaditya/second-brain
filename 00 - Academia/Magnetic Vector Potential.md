The divergence of $\mathbf{B}$ must vanish ([[Divergence & Curl of B]])! Consequently, there exists some *vector* potential $\mathbf{A}$ such that $\mathbf{B}=\mathbf{\nabla \times A}$.

This potential formulation must satisfy two constraints:
$$
\begin{cases}
\mathbf{\nabla \cdot B}=0 \\
\mathbf{\nabla \times B}=\mu_{0}\mathbf{J}\quad \text{(Ampere's Law)}
\end{cases}
$$
But from [[Vector Calculus]], we know that the divergence of a curl is always zero. Namely,
$$
\mathbf{\nabla}\cdot(\mathbf{\nabla \times A})=0\,.
$$
Now, [[Ampere's Law]] is to be satisfied. That is, we want to find $\mathbf{A}$ such that
$$
\mathbf{\nabla}\times(\mathbf{\nabla \times A})=\mu_{0}\mathbf{J}\,.
$$
Invoking a product rule, the condition can be simplified to
$$
\mathbf{\nabla}(\mathbf{\nabla \cdot A})-\mathbf{\nabla}^2\mathbf{A}=\mu_{0}\mathbf{J}\,.
$$
This can be simplified even further if we choose $\mathbf{A}$ such that it is divergent free! To prove this is always possible, suppose our original potential $\mathbf{A}_{0}$ is not divergence free. If we add to it the gradient of some function $\lambda$, then the curl of our new formulation remains the same!
$$
\mathbf{\nabla \times A}=\mathbf{\nabla \times A}_{0}+\cancel{\mathbf{\nabla}\times(\mathbf{\nabla}\lambda)}
$$
However, its divergence can be manipulated!
$$
\mathbf{\nabla \cdot A}=\mathbf{\nabla }\cdot \mathbf{A}_{0}+\nabla ^2\lambda
$$
So, to get zero divergence, we are tasked with solving
$$
\mathbf{\nabla}^2\lambda=-\mathbf{\nabla}\cdot \mathbf{A}_{0}\,,
$$
which is just Poisson's equation! Namely, if $\mathbf{\nabla}\cdot \mathbf{A}_{0}\to 0$ at infinity, then we can choose
$$
\lambda=\frac{1}{4\pi}\int \frac{\mathbf{\nabla}\cdot\mathbf{A}_{0}}{d}\,d\tau'
$$
> *Remark:* Just as with [[Electric Potential]], if $\mathbf{\nabla}\cdot \mathbf{A}_{0}\not\to 0$ at infinity, then we need to discover $\lambda$ using other creative means!

So to satisfy Ampere's law, our vector potential need only to satisfy
$$
\nabla^2 \mathbf{A}=\mu_{0}\mathbf{J}\,.
$$
However, this is nothing but *three* Poisson's equations, one for each cartesian component!
$$
\boxed{\mathbf{A}(\mathbf{r'})=\frac{\mu_{0}}{4\pi}\int \frac{\mathbf{J(r')}}{d}\,d\tau'}
$$
> *Caveat:* This assumes a compact current distribution!