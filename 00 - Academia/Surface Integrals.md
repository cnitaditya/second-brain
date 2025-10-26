Similarly to line integrals instead of parameterizing lines and curves, we are now [[Parametrizing Surfaces]] in $\mathbb R^3$ using vector valued functions of 2 variables!
$$\vec r (u,v)=\langle x(u,v),\,y(u,v),\,z(u,v)\rangle$$
$$(u,v)\in D$$
Similar to the derivation, of the surface area of a function using [[Double Integrals]], the surface integral of a function can be found to be:$$\iint_Sf(x,y,z)\,ds=\int_{v=c}^{d}\int_{u=a}^{b}f (\vec r(u,v))\,\sqrt{{\frac{\partial r}{\partial u}}^2+{\frac{\partial r}{\partial v}}^2+1} \,du\,dv$$Surface integral of a vector field:
$$\iint_{S} \vec{F}\cdot\vec{N}\,ds=\int_{v=c}^{d}\int_{u=a}^{b} \vec{F}(\vec r(u,v))\cdot(\vec{r}_u \times\vec{r}_v)\,du\,dv$$
