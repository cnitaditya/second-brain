## Paraboloid
Example: Find a parametrization of the part of the paraboloid $y=4-x^2-z^2$, where $y\geq 0$

We can use the fact that our surface is a graph $y=f(x,z)$. We let $u=x, \, v=z$. So one parameterization could be:
$$\vec F(u,v)=\langle u, \, 4-u^2-v^2, \, v \rangle$$
Where $(u,v)\in\{u^2+v^2\leq 2\}$.

We can also use the fact that our surface is a surface of revolution about the y-axis. We could let $y=u$ and for each u we use $\theta$ to parameterize the corresponding circle. Where the radius of the circle depends on $u$. So another parametrization could be:

$$\vec F(u,v)=\langle \sqrt{4-u}\cos{\theta}, \, u, \, \sqrt{4-u}\sin{\theta} \rangle$$
Where $0 \leq \theta \leq 2\pi$,$0 \leq u \leq 4$.
## Ellipsoid
$$S=\left\{ \frac{x^2}{a^2}+\frac{y^2}{b^2}+\frac{z^2}{c^2}=1 \right\}$$
We can think of $S$ as a standard unit sphere by rescaled with the coefficients $a, \, b, \,c$. So we can use a 'scaled' spherical co-ordinates parameterization:
$$r(\theta,\phi)=\langle a\sin\phi\cos\theta, \, b\sin{\phi}\sin\theta, \, c\cos\phi \rangle$$
Where $0 \leq \theta \leq 2\pi$,$0 \leq \phi \leq 2\pi$.
## Torus
A Torus is a donut shaped object. First think in cylindrical co-ordinates and then extend it by revolving it around.
$$r(\theta,\phi)=
\langle 
(a\sin\alpha + A)\cos\theta, \, 
(a\sin\alpha + A)\sin\theta, \, 
a\cos\alpha
\rangle$$
Where $0 \leq \theta \leq 2\pi$,$0 \leq \phi \leq \pi$.