*Statistics* involves the design of studies, data collection, data analysis, and data interpretation. To begin tackling such tasks, we introduce some fundamental terminology:

- *Population:* all subjects of interest in a particular study
- *Sample:* subset of the population
- *Parameter:* a descriptive measure of a population
- *Statistic:* a descriptive measure of a sample
- *Census:* collecting data for the entire population
- *Sample survey:* collecting data for a sample

When studying populations or samples we have the choice to study any variable of interest. Each variable can either be:
- *Categorical:* if each observation belongs to one of a set of categories
- *Quantitative:* if observations on it take numerical values that represent different magnitudes of the variable

Additionally, quantitative variables can either be *discrete* or *continuous*.

There are two branches of statistics: *descriptive statistics* and *inferential statistics*. The former refers to methods for summarizing data, whilst the latter refers to methods of making predictions about a population based on data obtained from a sample.

## Descriptive Statistics
*Categorical data* can be represented by *frequency tables*, *pie charts*, and *bar graphs*. On the other hand, *quantitative variables* can be displayed through *dot plots*, *stem and leaf plots*, and *histograms*.

The *histogram* is a very important one. Specifically, it is a visual representation of the *distribution* of quantitative data. Histogram give a rough sense of the density of the underlying distribution of the data.

Once we have gathered and summarised the data, we then have to characterise such distributions, both *quantitatively* and *qualitatively*.

There are many ways in which we could qualitatively describe a distribution, here are some widely used qualitative descriptors:

> ***Qualitative Descriptors:*** *unimodal*; *bimodal*; *multimodal*; *symmetric*; *symmetric*; *left skewed*; *right skewed*.


To quantitatively define distributions, we speak, more or less, of two measures: *centre* and *variability*.

The two big *measures of centre* are the [[Mean]] and [[Median]]. When the data is nearly symmetric the mean and median are the same. In a skewed distribution, the mean is farther out in the long tail.

On the other hand, the two big *measures of variability* are the *range* and [[Variance]]. The *standard deviation* is defined as the square root of variance, and it can be interpreted as the average distance away from the mean.

To dive into this quantitative description of distributions, we need many concepts from [[Probability]] and [[Set Theory]].

To start mixing mathematical rigour into our quantitative description, we require some preliminary definitions.

The most fundamental definition, is that of a [[Random Variable]]:

> [!definition]
> **Definition:** Let $S$ be a sample space, and $w\in S$ an arbitrary outcome. A *random variable* $X$ is a function that assigns a value $x \in \mathbb{R}$ to each outcome $w \in S$. That is,
> $$X:S\to \mathbb{R}\,,\quad w\mapsto X(w)\,.$$

For every random variable, we can define a [[Cumulative Distribution Function]] (*CDF*) that captures the *cumulative probability* up to a point. Using the *CDF*, we can define a a [[Probability Mass Function]] for *discrete random variables*, and a [[Probability Density Function]] for *continuous random variables*.

Now that we know what characterises a probability mass/density function, we now need to figure out what the functions are. Most random variables can be approximated to follow a particular *probability distribution*, each with its own set of functions and properties. Below are some common *probability distributions*:

|                        *Distribution*                        |                                                *PDF*/*PMF*                                                |                                                          *CDF*                                                          |        *Mean*         |       *Variance*        |
| :----------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------: | :-------------------: | :---------------------: |
|         [[Uniform Distribution]]<br>$$X\sim U(a,b)$$         |    $$f(x)=\begin{cases}\frac{1}{b-a}, & \text{if } a\leq x\leq b \\ 0, & \text{otherwise}\end{cases}$$    | $$F(x)=\begin{cases}0, & \text{if } x<a \\\frac{x-a}{b-a}, &\text{if } a\leq x\leq b \\1, & \text{if } x>b\end{cases}$$ |   $$\frac{a+b}{2}$$   | $$\frac{(b-a)^2}{12}$$  |
| [[Exponential Distribution]]<br>$$X\sim\text{Exp}(\lambda)$$ | $$f(x) =\begin{cases}\lambda e^{-\lambda x}, & \text{if } x \geq 0 \\ 0, & \text{otherwise} \end{cases}$$ |           $$F(x) =\begin{cases}0, & \text{if } x < 0\\ 1 - e^{-\lambda x}, & \text{if } x \geq 0\end{cases}$$           | $$\frac{1}{\lambda}$$ | $$\frac{1}{\lambda^2}$$ |
|     [[Normal Distribution]]<br>$$X\sim N(\mu,\sigma^2)$$     |                $$f(x) =\frac{1}{\sigma \sqrt{2\pi}}\, e^{-\frac{(x - \mu)^2}{2\sigma^2}}$$                |                                                        $$\sim$$                                                         |        $$\mu$$        |      $$\sigma^2$$       |
|    [[Bernoulli Distribution]]<br>$$X\sim \text{Ber}(p)$$     |               $$f(x)=\begin{cases}p, & \text{if } x=1 \\ 1-p, & \text{if } x=0\end{cases}$$               |                                                        $$\sim$$                                                         |         $$p$$         |       $$p(1-p)$$        |
|    [[Binomial Distribution]] $$X \sim \text{Bin}(n,\,p)$$    |                                  $$f(x)={n\choose x}\,p^x\,(1-p)^{n-x}$$                                  |                                                        $$\sim$$                                                         |        $$np$$         |       $$np(1-p)$$       |
|    [[Geometric Distribution]]<br>$$X\sim\text{Geo}(n,p)$$    |                                          $$f(x)=p\,(1-p)^{x-1}$$                                          |                                                   $$F(x)=1-(1-p)^x$$                                                    |    $$\frac{1}{p}$$    |   $$\frac{1-p}{p^2}$$   |
|  [[Poisson Distribution]]<br>$$X\sim \text{Poi}(\lambda)$$   |                                $$f(x)= \frac{\lambda^xe^{-\lambda}}{x!}$$                                 |                                                        $$\sim$$                                                         |      $$\lambda$$      |       $$\lambda$$       |
Often we are interested in *sampling distributions* of statistics, that is, distributions that describe the study to study variability of statistics. One important result pertaining to sampling distributions is the [[Central Limit Theorem]]! 

> [!theorem]
> **Theorem:** If $X_{1},\dots,X_{n}$ is a *random sample* from an arbitrary population/distribution with mean $\mu$ and variance $\sigma^2$. When $n$ is large, then $\bar{X}$ is$$\bar{X}=\frac{{X_{1}+\dots+X_{n}}}{n} \sim N\left( \mu,\, \frac{\sigma^2}{n} \right), \text{ approximately.}$$

The *central limit theorem* (*CLT*) essentially allows us to *approximate* arbitrary sampling distributions to be normal distributions; the simplest of all the distributions. 

> [!remark]
> **Remark:** In a similar manner, we can also approximate large discrete distributions to be normal under some circumstances ([[Normal Approximation to the Binomial Distribution]] & [[Normal Approximation to the Poisson Distribution]]).

## Inferential Statistics
So far we have been discussing *descriptive statistics*, we will now start the theory of *inferential statistics*. In other words, we will study methods of making predictions about a population based on statistics. This part of the subject involves two main techniques: *estimation* and *hypothesis testing*.

### Estimation
The objective of *estimation* is to determine the approximate value of a population parameter on the basis of a sample statistic. An *estimator* can take *two* forms:

- A *point estimator* draws inference about a population by estimating the value of an unknown parameter using a single value or point.
- An *interval estimator* draws inferences about a population by estimating the value of an unknown parameter using an interval.

A good estimator has a sampling distribution centred near the population parameter. The *bias* of an estimator is defined as
$$
\text{Bias}(\hat{\theta})=E[\hat{\theta}]-\theta\,.
$$
> [!remark]
> **Remark:** An *unbiased estimator* is centred at the population parameter, consequently has zero bias.

However, a good estimator is should not only be centred at the parameter, but also should have a smaller *standard error* (variance).

An interval estimator is always safer than a point estimator because it is likely to contain the population parameter. A *confidence interval* helps us quantify how confident we are that our interval is likely to contain the true mean ([[Confidence Interval for Population Mean]]).

### Hypothesis Testing
*Hypothesis testing* can be used to determine whether a statement about the value of a population parameter should or should not be rejected.

- *Null Hypothesis:* a tentative assumption about a population parameter.
- *Alternative Hypothesis:* the competing claim.

The alternative hypothesis is what the test is attempting to establish. There are three forms of *hypothesis tests* regarding population mean:
- $H_{0}:\mu\geq \mu_{0} \text{ vs } H_{1}:\mu < \mu_{0}$ is a *lower tail test*
- $H_{0}:\mu\leq \mu_{0} \text{ vs } H_{1}:\mu > \mu_{0}$ is an *upper tail test*
- $H_{0}:\mu = \mu_{0} \text{ vs } H_{1}:\mu \neq \mu_{0}$ is a *two-tailed test*

A *test procedure* requires both a *test statistic* and a *rejection region*.

A *test statistic* is a function of the data on which the decision is to be based. It is constructed assuming the null hypothesis is correct. There are generally two cases, one where we know $\sigma$ and the other when we don't.

|                      *Known* $\sigma$                      |                   *Unknown* $\sigma$                   |
| :--------------------------------------------------------: | :----------------------------------------------------: |
| $$Z=\frac{\bar{x}-\mu_{0}}{\sigma/\sqrt{ n }}\sim N(0,1)$$ | $$t=\frac{\bar{x}-\mu_{0}}{s/\sqrt{ n }}\sim t_{n-1}$$ |
A *rejection region* is the set of all test statistics for which $H_{0}$ will be rejected. This region can be constructed either using the [[p-value]] approach or the critical value approach. When we reject $H_{0}$, we say the results are *statistically significant*.

The *significance level* $\alpha$ is a predetermined number such that we reject $H_{0}$ if the $p$-value is less than or equal to that number.

> [!note]
> **Note:** In practice, the most common significance level is $\alpha=0.05$.

Steps of Hypothesis Testing:
1. Develop the null and alternative hypothesis.
2. Specify the significance level $\alpha$.
3. Collect the sample data and compute the test statistic.
4. Use any of the two approaches to arrive at a conclusion.

| $p$-value Approach                                  | Critical Value Approach                                                       |
| --------------------------------------------------- | ----------------------------------------------------------------------------- |
| Use the value of the test to compute the $p$-value. | Use the significance level to determine the critical value and rejection rule |
| Reject $H_{0}$ if $p$-value $\leq \alpha$.          | Use the test value and rejection rule to determine whether to reject $H_{0}$. |
| Arrive at conclusion.                               | Arrive at conclusion                                                          |

[[Analysis of Variance]] 

























