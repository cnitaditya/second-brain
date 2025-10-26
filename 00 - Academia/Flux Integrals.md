**Flux** can be interpreted as the amount of fluid flowing *through* the surface per unit time. The word *through* indicates which of the two unit normal vectors to pick. For this reason, we often call the surface integral of a vector field a **flux integral**. Mathematically, it can be described as:
$$
\iint\limits_{S} \vec{F}\cdot\hat{N}\,dS=\iint\limits_{S} \vec{F}\cdot d\hat S
$$
However, from [[Surface Integrals]], we know that $dS=|\vec r(u,v)|\,du\,dv$, so we just need to plug in the unit normal vector $\hat N=\frac{\vec{r}_u \times\vec{r}_v}{|\vec{r}_u \times\vec{r}_v|}$, which gives the following expression:
$$
\int_{v=c}^{d}\int_{u=a}^{b} \vec{F}(\vec r(u,v))\cdot(\vec{r}_u \times\vec{r}_v)\,du\,dv
$$