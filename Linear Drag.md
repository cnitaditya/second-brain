Let us consider a projectile for which the [[Quadratic Drag]] force is negligible, so that the force of [[Drag]] is given by
$$
\mathbf{f}=-bv\,\hat{\mathbf{v}}=-b\,\mathbf{v}\,.
$$
Applying [[Newton's Laws of Motion]], we see that the second law $\mathbf{F}=m\ddot{\mathbf{r}}$, reads 
$$
m \ddot{\mathbf{r}}=m\mathbf{g}-b \dot{\mathbf{r}}\,.
$$
An interesting feature of this form is that we can recast it in terms of just the velocity $\mathbf{v}$. Namely,
$$
m \dot{\mathbf{v}}=m\mathbf{g}-b \mathbf{v}\,.
$$
Turning our *second-order* differential equation into a *first-order* one! Perhaps the most important simplifying feature of linear drag is that the equation of motion separates into components easily.
$$
\begin{cases}
m \dot{v}_{x}=-bv_{x} \\
m \dot{v}_{y}=mg-bv_{y}
\end{cases}
$$
This happened only because the drag force was *linear* in $\mathbf{v}$. For if it were quadratic, then we would have a set of *coupled* differential equations. Because they are uncoupled, we can solve each equation separately and then put the two solutions together.

## Horizontal Motion with Linear Drag
$$
\dot{v}_{x}=-kv_{x}
$$
The above equation models the motion of an object travelling *horizontally* where the only force acting on it is produced by linear drag, where $k=b/m$. The general solution to the equation is
$$
v_{x}(t)=v_{x}(0)\,e^{-kt}\,.
$$
