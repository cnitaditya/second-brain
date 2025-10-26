Work is defined as the energy transferred to or from an object via the application of force along a displacement. Mathematically, it can be interpreted as:
$$
\iint\limits_{C} \vec F \cdot \hat T \,ds
$$
The dot product of $\vec F \cdot \hat T$ handles the "alignment part" of work and the $ds$ is the infinitesimal change in arclength in our curve. From [[Line Integrals]] we know that $ds=|\vec r\,'(t)|\,dt$, so all we need to is plug in $\hat T=\frac{\vec r\,'(t)}{|\vec r\,'(t)|}$, the unit tangent vector of our parameterisation:
$$
\iint\limits_{C} \vec F \cdot \vec r(t)\,dt
$$