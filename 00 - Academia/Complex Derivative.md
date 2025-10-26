$$
f'(z_{0}) = \lim_{ \Delta z \to 0 }\frac{f(z_{0}+\Delta z)-f(z_{0})}{\Delta z} 
$$
The catch here is that the $\Delta z$ is a complex number, so it can approach zero in many different ways; but the difference quotient must tend to a *unique* limit independent of the route taken.

> [!note]
> **Note:** All the usual derivative properties like product rule, quotient rule, and chain rule hold!

A necessary condition for a function to be holomorphic is the that the [[Cauchy-Riemann Equations]] are satisfied; consequently, the derivative the function $f(z)=u(x,y)+i\,v(x,y)$ is:

$$
f'(z)=\frac{ \partial u }{ \partial x }+i\frac{ \partial v }{ \partial x }  
$$