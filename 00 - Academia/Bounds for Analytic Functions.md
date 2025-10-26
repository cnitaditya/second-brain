From studying [[Contour Integrals]], we know that if $f$ is continuous on the contour $\Gamma$ and if $\vert f(z)\vert\leq M$ for all $z$ on $\Gamma$, then $|\int_{\Gamma}f(z)dz|\leq M\mathscr l(\Gamma)$. If this is judiciously applied to [[Cauchy's Integral Formula]], then we obtain *Cauchy estimates* for the derivatives of an analytic function.

> [!theorem]
> **Theorem:** Let $f$ be analytic inside and on a circle $c_{R}$ of radius $R$ centred about $z_{0}$. If $|f(z)|\leq M$ for all $z$ on $c_{R}$, then the derivatives of $f$ at $z_{0}$ satisfy $|f^{(n)}(z_{0})|\leq \frac{n!M}{R^n}$

> [!proof]
> **Proof:** We construct a complex valued function $f(z)$ such that it is analytic inside and on a circle $c_{R}$ of radius $R$ centred about $z_{0}$. Suppose $|f(z)|\leq M$ for all $z$ on $c_{R}$. Consequently, $$f^{(n)}(z_{0})=\frac{n!}{2\pi i}\int_{c_{R}} \frac{f(\zeta)}{(\zeta-z_{0})^{n+1}}d\zeta\,.$$ For $\zeta$ on $c_{R}$, the integrand is bounded by $\frac{M}{R^{n+1}}$ and the length of $c_{R}$ is $2\pi R$. Thus, we have $$|f^{(n)}(z_{0})|\leq\frac{n!M}{R^n}\,.$$
