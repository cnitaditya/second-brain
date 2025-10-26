An *exponential distribution* is a continuous probability distribution that models the time between events in a process where events occur *continuously and independently* at a constant average rate.

Let $X$ be a continuous [[Random Variable]]. We say $X$ is *exponentially* distributed with rate parameter $\lambda > 0$,
$$
X \sim \text{Exp}(\lambda)\,,
$$
if the probability that the event occurs in a small time interval is proportional to the length of that interval, and does not depend on how much time has already passed.

The exponential distribution has the following [[Probability Density Function]] (*PDF*), [[Cumulative Distribution Function]] (*CDF*), [[Mean]], and [[Variance]].
$$
f(x) =
\begin{cases}
\lambda e^{-\lambda x}, & \text{if } x \geq 0 \\
0, & \text{otherwise}
\end{cases}
$$
$$
F(x) =
\begin{cases}
0, & \text{if } x < 0 \\
1 - e^{-\lambda x}, & \text{if } x \geq 0
\end{cases}
$$
$$
\mu = \frac{1}{\lambda}\,, \quad \sigma^2 = \frac{1}{\lambda^2}
$$
