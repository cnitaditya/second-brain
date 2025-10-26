A *uniform distribution* is a continuous probability distribution in which all outcomes in a given interval are *equally likely*.

Let $X$ be a continuous [[Random Variable]]. We say $X$ is *uniformly* distributed on the interval $[a,b]$,
$$
X\sim U(a,b)\,,
$$
if the probability of $X$ falling in any subinterval of $[a,b]$ is proportional to the length of that subinterval.

The uniform distribution has the following [[Probability Density Function]] (*PDF*), [[Cumulative Distribution Function]] (*CDF*), [[Mean]], and [[Variance]].
$$
f(x)=
\begin{cases}
\frac{1}{b-a}, & \text{if } a\leq x\leq b \\
0, & \text{otherwise}
\end{cases}
$$
$$
F(x)=
\begin{cases}
0, & \text{if } x<a \\
\frac{x-a}{b-a}, & \text{if } a\leq x\leq b \\
1, & \text{if } x>b
\end{cases}
$$
$$
\mu=\frac{a+b}{2}\,,\quad \sigma^2=\frac{(b-a)^2}{12}
$$
