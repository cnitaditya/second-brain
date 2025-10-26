An **exact differential equation** can be written in the form:
$$
M(x, y)dx + N(x, y)dy = 0
$$
A differential equation is **exact** if the following condition is satisfied:
$$
\frac{\partial M}{\partial y} = \frac{\partial N}{\partial x}
$$
If the equation is exact, it implies the existence of a **potential function** $f(x, y)$, that solves the differential equation! So to solve an exact equation just find the potential function!

> *Note:* If the equation is not exact sometimes multiplying the function by an integrating factor ([[The Integrating Factor Method]])could make it exact! The integrating factor is $\text{exp}({\int\frac{M_y-N_x}{N}\text dx})$ if the integrand is only dependent on $x$ and $\text{exp}(\int\frac{N_x-M_y}{M}\text dy)$ if the integrand is only dependent on $y$.