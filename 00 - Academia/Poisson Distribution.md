The *Poisson distribution* is a discrete distribution that expresses the probability of a given number of *independent events* occurring in a fixed interval of time/space if those events occur with a known constant rate.

*Poisson process:*
- The number of occurrences of an event on non-overlapping intervals are independent.
- The number of occurrences of the event in an interval is proportional to the size of the interval.
- The probability of an event within a certain interval does not change over different intervals.
- Events cannot occur simultaneously.

Let the random variable $X$ be the number of occurrences in a given interval. Suppose it follows a Poisson distribution with $\lambda>0$.
$$
X\sim \text{Poi}(\lambda)
$$
$$
P(X=x)= \frac{\lambda^xe^{-\lambda}}{x!}
$$
$$
\mu=\lambda
$$
$$
\sigma^2=\lambda
$$
