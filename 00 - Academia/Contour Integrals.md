> ***Definition:*** For any positive integer $n$, we define a *partition* $\mathcal P_{n}$ of $\gamma$ to be a finite number of points $z_{0},z_{1},\dots,z_{n}$ on $\gamma$ such that $z_{k-1}$ precedes $z_{k}$ for $k=1,2,\dots,n$.

Partitions essentially discretise a directed smooth curve. The fineness of this subdivision is measured by the *mesh*. 

> ***Definition:*** The *mesh* of a partition, denoted by $\mu(\mathcal P_{n})$, is the largest arc length of a consecutive pair of points $(z_{k-1},z_{k})$, where $k=1,2,\dots,n$.

Let us construct a complex valued function $f$ continuous on the directed smooth curve $\gamma$ and let $c_{1},c_{2},\dots,c_{n}$ be points on $\gamma$ such that $c_{1}$ lies on the arc from $z_{0}$ to $z_{1}$, $c_{2}$ lies on the arc from $z_{0}$ to $z_{1}$, etc. Consequently, the sum $S(\mathcal P_{n})$ defined by
$$
S(\mathcal P_{n})=\sum_{k=1}^n {f(c_{k})}(z_{k}-z_{k-1})
$$
is called a *Riemann sum*.

> ***Definition:*** Let $f$ be a complex-valued function defined on the directed smooth curve $\gamma$. We say that $f$ is integrable along $\gamma$ if there exists $L \in \mathbb C$ such that $\lim_{ n \to \infty }{\mu(\mathcal P_{n})}=0\implies \lim_{ n \to \infty }S(\mathcal P_{n})=L$

Namely, the constant $L$ is called the *integral of $f$ along $\gamma$*, and we write
$$
L=\int_{\gamma}f(z)dz
$$
> *Remark:* Because the previous definition is analogous to the real case, all the familiar real properties carry over; namely, the integral of a sum is the sum of both the individual integrals, etc.

> ***Theorem:*** If $f$ is continuous on the directed smooth curve $\gamma$, then $f$ is integrable along $\gamma$.

When $\gamma$ is any directed smooth curve along which $f$ is continuous, we can obtain a formula for the integral using an admissible parametrization $z=z(t)$, $t\in[a,b]$, for $\gamma$. Noticing the fact that $z_{k}=z(t_{k})$, we can build the Riemann sum for $f$ along $\gamma$. From there we can generalise the following theorem:

> ***Theorem:*** Let $f$ be a function continuous on the directed smooth curve $\gamma$. Then, if $z=z(t)$, $t\in[a,b]$ is any admissible parametrisation for $\gamma$, then $\int _{\gamma}f(z)dz=\int_{a}^b {f(z(t))z'(t)dt}$

Many times in theory and practice instead of evaluating an integral, we simply require a good upper bound on its magnitude. Suppose that a function $f$ is continuous on the directed smooth curve $\gamma$ and that $f(z)$ is bounded by the constant $M \in \mathbb R$ on $\gamma$; namely, $|f(z)|\leq M$. Then, we can use the triangle inequality to state the following:
$$
|\sum_{k=1}^n {f(c_{k})\Delta z_{k}}|\leq\sum_{k=1}^n {|f(c_{k})||\Delta z_{k}|}\leq M \sum_{k=1}^n {|\Delta z_{k}|}
$$
But since $\sum_{k=1}^n {|\Delta z_{k}|}\leq\mathscr l(\gamma)$, we have
$$
|\sum_{k=1}^n {f(c_{k})\Delta z_{k}}|\leq M \mathscr l(\gamma)
$$
Since the above inequality is valid for all Riemann sums of $f(z)$, we can generalise the following theorem by taking the limit as $\mu(\mathcal P_{n})\to 0$

> ***Theorem:*** If $f$ is continuous on the contour $\Gamma$ and if $\vert f(z)\vert\leq M$ for all $z$ on $\Gamma$, then $|\int_{\Gamma}f(z)dz|\leq M\mathscr l(\Gamma)$.

> *Remark:* We normally find $M$ using the triangle inequality $|z_{1}+z_{2}+\dots+z_{n}|\leq|z_{1}|+|z_{2}|+\dots+|z_{n}|$ and the reverse triangle inequality $|z_1+z_2|\geq||z_{1}|−|z_{2}||$