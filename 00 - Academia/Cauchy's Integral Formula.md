Given $f$ analytic inside and on the simple closed contour $\Gamma$, we know from [[Cauchy's Integral Theorem]] that the contour integral of $f(z)$ evaluates to $0$. However, when there is a singularity inside the contour, then there is no reason to expect that the integral is $0$.

> ***Theorem:*** Let $\Gamma$ be a simple closed positively oriented contour. If $f$ is analytic in some simply connected domain $\Omega$ containing $\Gamma$ and $z_{0}$, then $f(z_{0})=\frac{1}{2\pi i} \int_{\Gamma}\frac {f(z)}{z-z_{0}} dz$

The above theorem allows us to calculate integrals of the form $\int \frac{f(z)}{z-z_{0}}$ by simply evaluating $f$ at $z_{0}$. Namely, the behaviour of a function analytic in a region is completely determined by its behaviour on the boundary; which is a really surprising result!

Taking it one step further, if in *Cauchy's Integral Formula* we replace $z$ with $\zeta$ and $z_{0}$ with $z$, then we obtain
$$
f(z)=\frac{1}{2\pi i} \int_{\Gamma} \frac{f(\zeta)}{\zeta-z}d\zeta
$$
The advantage of this representation is that it suggests a formula for the derivative $f'(z)$.

> ***Theorem:*** If $f$ is analytic inside and on the simple closed positively oriented contour $\Gamma$ and if $z$ is any point inside $\Gamma$, then $f^{(k)}(z_{0})= \frac{k!}{2\pi i} \int_{\Gamma} \frac{f(z)}{(z-z_{0})^{k+1}}$

The above theorem can be used to compute closed contour integrals of the form $\int \frac{f(z)}{(z-z_{0})^{k+1}}$ by simply evaluating $f^{(k)}(z_{0})$! For purposes of application, it is convenient to write

$$
\frac{2\pi if^{(k-1)}(z_{0})}{(k-1)!}=  \int_{\Gamma} \frac{f(z)}{(z-z_{0})^{k}}
$$

In verifying the *Cauchy's integral formula*, we can also establish a more general theorem:

> ***Theorem:*** Let $g$ be continuous on the contour $\Gamma$, and for each $z$ not on $\Gamma$, we define $G(z):= \int_{\Gamma}\frac {g(\zeta)}{\zeta-z} d\zeta$. Then the function $G(z)$ is analytic at each point not on $\Gamma$, and its derivative is given by $G'(z)=\int_{\Gamma}\frac {g(\zeta)}{{(\zeta-z)}^2} d\zeta$.

> *Remark:* In the above theorem we have generalised in two directions; we have not assumed that $\Gamma$ is closed nor have we assumed that $g$ is analytic!

> ***Theorem:*** If $f$ is analytic in a domain $\Omega$, then all its derivatives exist and are also analytic in $\Omega$.

> ***Corollary:*** If $f=u+iv$ is analytic in a domain $\Omega$, then all partial derivatives of $u$ and $v$ exist and are continuous in $\Omega$


