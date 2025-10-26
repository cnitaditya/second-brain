Let $X_{1},\dots,X_{n}$ *random samples* from a population with [[Mean]] $\mu$ and [[Variance]] $\sigma^2$. Consider either $n$ large or normal population. Then, by *CLT*
$$
\bar{X}\sim N\left( \mu,\, \frac{\sigma^2}{n} \right)\,.
$$
Since the variable follows a [[Normal Distribution]] and is *unbiased*, we can standardise and find the interval such that we are $(1-\alpha)100\%$ confident that the true mean lies inn the interval. That is, if we repeat the experiment $n$ times and calculated such a interval, about $(1-\alpha)100\%$ of those $n$ intervals would contain the true population mean. Namely,
$$
P \left(-Z_{\alpha/2}\leq\frac{\bar{X}-\mu}{\sigma/\sqrt{ n }}\leq Z_{\alpha/2}\right)=1-\alpha\,,
$$
> *Remark:* The reason why we use $Z_{\alpha/2}$ is because our distribution is symmetric!

$$
P\left(\bar{X}-Z_{\alpha/2} \,\frac{\sigma}{\sqrt{ n }} \leq \mu\leq\bar{X}+Z_{\alpha/2} \,\frac{\sigma}{\sqrt{ n }}\right)=1-\alpha\,.
$$
Hence, our $(1-\alpha)100\%$ *CI* for $\mu$ is
$$
\left[\bar{X}-Z_{\alpha/2} \,\frac{\sigma}{\sqrt{ n }},\bar{X}+Z_{\alpha/2} \,\frac{\sigma}{\sqrt{ n }}\right]
$$
> *Remark:* The quantity $Z_{\alpha/2} \,{\sigma}/{\sqrt{ n }}$ is called the ***margin of error***.

Sometimes, however, we do not know the population variance $\sigma^2$, thus we use the sample variance as an estimate. In such a scenario we are supposed to use a $t$-distribution with $n-1$ degrees of freedom instead of a normal distribution. Our confidence interval then becomes:
$$
\left[\bar{X}-t_{n-1,\,\alpha/2} \,\frac{s}{\sqrt{ n }},\bar{X}+t_{n-1,\,\alpha/2} \,\frac{s}{\sqrt{ n }}\right]
$$