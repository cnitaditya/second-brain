The *sampling distribution* of a *statistic* is the probability distribution that specifies probabilities for the possible values a statistic can take. Sampling distributions essentially describe the variability that occurs from study to study using statistics to estimate population parameters.

If $X_{1},\dots,X_{n}$ is a *random sample* from a normal population with mean $\mu$ and variance $\sigma^2$, then,
$$
\bar{X}=\frac{{X_{1}+\dots+X_{n}}}{n} \sim N\left( \mu,\, \frac{\sigma^2}{n} \right)\,.
$$
This result is very useful as it allows us to use our machinery developed in [[Normal Distribution]] when dealing with *sampling distributions*. However, we often deal with *non-normal populations*, so this result itself is not that useful. This is where the, *Central Limit Theorem* (*CLT*) plays a key role. It allows us to approximate large populations with arbitrary distributions to have *normal sampling distributions*.

> ***Central Limit Theorem:*** If $X_{1},\dots,X_{n}$ is a *random sample* from an arbitrary population/distribution with mean $\mu$ and variance $\sigma^2$. When $n$ is large, then $\bar{X}$ is$$\bar{X}=\frac{{X_{1}+\dots+X_{n}}}{n} \sim N\left( \mu,\, \frac{\sigma^2}{n} \right), \text{ approximately.}$$