> ***Definition:*** A *contour* $\Gamma$ is either a single point $z_{0}$ or a finite sequences of directed smooth curves $\{\gamma\}_{1}^n$ such that the terminal point of $\gamma_{k}$ coincides with the initial point of $\gamma_{k+1}$ for $k=1,2,\dots,n-1$.

A *smooth parameterised curve* is a function $\alpha : [a,b] \to \mathbb C$ such that:
- $\alpha$ is differentiable with continuous derivatives (no kinks)
- $\alpha '(t)\not = 0$ for all $t\in [a,b]$

Some common parametrizations of smooth curves:
- A line segment from $z_{1}$ to $z_{2}$ has the parameterization $z(t)=z_{1}+t(z_{2}-z_{1})$, where $0\leq t\leq 1$.

- A circle of radius $r$ centred at $z_{0}$ has the parametrisation $z(t)=z_{0}+e^{it}$, where $0\leq t\leq 2\pi$. If the circle has a clockwise orientation, $z(t)=z_{0}+e^{-it}$.

> *Note:* By suitably restricting the limits on $t$, we could generate any semi circle or arc.

- The graph of any continuously differentiable function $y=f(x)$ has the parametrization $z(t)=x+if(x)$, and the set limits.

> *Remark:* In general, if $z=z(t)$, $a\leq t\leq b$, is an admissible parametrization consistent with one of the orderings, then $z(-t)$, $-b\leq t\leq -a$, always corresponds to the opposite ordering.

> *Note:* The length of a smooth curve $\gamma$ parametrised by $z(t)=x(t)+i\,y(t)$, is given by $\mathscr l(\gamma)=\int_{a}^b\sqrt{ \left( \frac{dx}{dt} \right)^2+\left(\frac{dy}{dt}\right)^2 }dt$.



