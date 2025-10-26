A power series (in powers of $x-x_0$) is an infinite series of the form: $$\sum^{\infty}_{n=0} a_n(x-x_0)^n$$

Where $x$ is the variable; $a_n$ are the coefficients of the series and $x_0$ is the centre. For a Taylor approximation, we need the function to be continuous and differentiable. Some common power series are listed below:

|$$f(x)$$|   $$\sum^{\infty}_{n=0} a_n(x-x_0)^n$$  |
| ---------- | --------------------------------------- |
| $$e^x$$     | $$\sum^{\infty}_{n=0} \frac{x^n}{n!}$$ |
| $$\cos x$$  | $$\sum^{\infty}_{n=0} (-1)^n \frac{x^{2n}}{(2n)!}$$ |
| $$\sin x$$  | $$\sum^{\infty}_{n=0} (-1)^n \frac{x^{2n+1}}{(2n+1)!}$$ |


A power series is said to **converge** for a given $x$ if the following limit as $n\to \infty$ exists. There are 3 basic cases for convergence:
1. The power series converges only for $x_0=x$
2. The power series converges for all $x$
3. The power series converges for all $|{x-x_0}|<R$

---

To find the radius of convergence $R$ we could use the *ratio test*.
$$
\lim_{n\to\infty} \text{abs}\left(\frac{c_{n+1}}{c_n}\right)=L
$$
1. If $L<1$ then it converges!
2. If $L>1$ then it diverges!
3. If $L=1$, the test is inconclusive!