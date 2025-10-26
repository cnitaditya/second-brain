One of the most important results in [[Complex Analysis]] is the extension of the *fundamental theorem of calculus* to [[Contour Integrals]].

> ***Theorem:*** Suppose that the function $f(z)$ is continuous in a domain $\Omega$ and has an antiderivative $F(z)\in H(\Omega)$. Then for any contour $\Gamma$ lying in $\Omega$, with an initial point $z_{I}$ and terminating point $z_{T}$, we have $\int_{\Gamma}f(z)\,dz=F(z_{T})-F(z_{I})$.

***Proof.***  I construct a function $f(z)$ continuous on an open domain $\Omega \subseteq \mathbb C$ and has an antiderivative $F(z)$ holomorphic on $\Omega$. Suppose a directed contour $\Gamma$ in $\Omega$ joins $z_{I}$ to $z_{T}$. Let $z=z(t),\,t\in[a,b]$ be a suitable parametrization for $\Gamma$. Additionally, let $\{\tau_{k}\}_{0}^n$ denote the values of $t$ corresponding to the endpoints of the smooth components of $\Gamma$. I want to show that $\int_{\Gamma}f(z)\,dz=F(z_{T})-F(z_{I})$. I first study $\int_{\Gamma}f(z)\,dz$:
$$
\int_{\Gamma}f(z)\,dz=\sum_{i=1}^n \int _{\tau_{i-1}}^{\tau_{i}} f(z(t))z'(t)\,dt
$$
However, we know $\frac{d}{dt}F(z(t))=f(z(t))z'(t)$. Consequently,
$$
\int_{\Gamma}f(z)\,dz=\sum_{i=1}^n \int _{\tau_{i-1}}^{\tau_{i}} \left[\frac{d}{dt} F(z(t))\right]\,dt=\sum_{i=1}^n \left[F(z(t))\right]^{\tau_{i}}_{\tau_{i-1}}
$$
But this sum telescopes, leaving:
$$
\int_{\Gamma}f(z)\,dz=F(z_{T})-F(z_{I})
$$

> ***Corollary:*** Suppose that the function $f(z)$ is continuous in a domain $\Omega$ and has an antiderivative $F(z)\in H(\Omega)$. Then for any closed contour $\Gamma$ lying in $\Omega$, we have $\int_{\Gamma}f(z)\,dz=0$