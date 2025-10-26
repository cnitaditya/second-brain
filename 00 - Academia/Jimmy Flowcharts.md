## Integrals Over Curves
**Integrals of a function $\int_\limits{C}f \, \text d s$**
1. Integrate with parametrization $\int_{t=a}^{b}f(\mathbf r (t))\,|\mathbf r' (t)|\,dt$

**Work Integrals $\int_\limits{C}\mathbf F \, \text d \mathbf r$**
1. Is $\mathbf F$ conservative? If so, find $f$ with $\vec \nabla f = \mathbf F$ and apply fundamental theorem of line integrals. If you can't find the potential function, then use the path independence property (make up an easier path)!
2. Is $C$ a closed curve in the $xy$ plane and $\mathbf F=\langle P(x,y),Q(x,y) \rangle$. Apply Green's Theorem (make sure $\vec F$ is well defined on interior of $C$).
3. Is $C$ the boundary of a surface in $\mathbb R^3$? Stoke's Theorem might help if $\text{curl}(\mathbf F)$ is simple and or $S$ is simple.
4. Compute with parametrization $\int_{t=a}^{b}\mathbf F(\mathbf r (t))\cdot\mathbf r' (t)\, \text d t$

**Advanced Tricks:**
- $C$ is not closed, but we could add a curve to make it closed and apply step 2 or 3!
- $\mathbf F$ is not conservative, but it is "close", you try to write $\mathbf F = \mathbf F_1 + \mathbf F_2$

## Integrals Over Surfaces
**Integrals of a function $\int_\limits{S}f \, \text d S$**
1. Integrate with parametrization $\iint f(\mathbf r (u,v))\,|\mathbf r_u \times \mathbf r_v|\,\text du\,\text dv$

**Flux Integrals $\int_\limits{S}\mathbf F \, \text d \mathbf S$**
1. Is $\mathbf F = \text{curl}(\mathbf G)$? Apply Stoke's Theorem.
2. Is $S$ closed, $S=\partial E$? Apply Divergence Theorem, but make sure F is well defined throughout $E$ (if so, make a cavity)
3. Compute with parametrization $\iint \mathbf F(\mathbf r (u,v))\cdot \mathbf r_u \times \mathbf r_v|\,\text du\,\text dv$

**Advanced Tricks:**
- $S$ is not closed, but we could add a surface to make it closed and apply step 2!