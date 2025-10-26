A *normal distribution* is a continuous probability distribution characterized by two parameters: the *mean* $\mu$ and the *standard deviation* $\sigma$. Such distributions are *symmetric*, *single-peaked*, and *bell-shaped*.

Let $X$ be a *continuous* [[Random Variable]]. We say $X$ is *normally* distributed with [[Mean]] $\mu$ and [[Variance]] $\sigma^2$,
$$
X \sim N(\mu, \sigma^2)\,,
$$
if its behaviour is described by the following [[Probability Density Function]] (*PDF*):
$$f(x) =\frac{1}{\sigma \sqrt{2\pi}}\, e^{-\frac{(x - \mu)^2}{2\sigma^2}}$$
## Standard Normal Distribution
The *standard normal distribution* is a special case of the normal distribution where:
$$
\mu = 0, \quad \sigma = 1
$$
Standardizing any normal distribution allows us to use a single reference distribution for calculating probabilities, often done using standard normal tables.

This process is especially valuable because integrals involving the normal *PDF* (Gaussian integrals) can be complicated. Standardization lets us bypass direct integration by using tabulated values.

## Standardization and the $Z$-score
If $x$ is an observation from a normal distribution with mean $\mu$ and standard deviation $\sigma$, its *standardized value* is given by:
$$
z = \frac{x - \mu}{\sigma}
$$
This quantity is called the *$Z$-score*, and it represents the number of standard deviations $x$ lies from the mean.

> *Remark:* The normal distribution obeys the *68–95–99.7 Rule*, which says about $68\%$ of values lie within $\sigma$, $95\%$ lie within $2\sigma$, and $99.7\%$ lie within $3\sigma$. This gives a quick approximation of where most data values fall in a normal distribution!

