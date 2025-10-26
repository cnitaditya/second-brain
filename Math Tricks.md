## Bounding tricks
> [!theorem] Triangle Inequality
> For any $\mathbf{x},\mathbf{y}\in \mathbf{R}^k$, we have $|\mathbf{x}+\mathbf{y}|\leq |\mathbf{x}|+|\mathbf{y}|$.

This is used very commonly for finding upper bounds, for example, it considerably simplifies epsilon-delta convergence proofs because it can help bypass casework!

When dealing with the convergence of polynomial sequences, we often want to find upper bounds of some polynomial. The following theorem, shows a very quick and loose upper bound.

> [!theorem]
> For any polynomial sequence $P(n)$ of degree $k$, we have $$|P(n)|\leq \left( \sum_{i=1}^{N} |a_{i}| \right)n^k\,.$$

> [!proof]
> Let $P(n)$ be of degree $k$. Then, $$|P(n)| = n^k \left| a_{k}+\frac{a_{k-1}}{n}+\dots+\frac{a_{0}}{n^k} \right| \leq \left( \sum_{i=0}^{k} |a_{k}| \right)  n^k\,.$$

---

> [!theorem] Reverse Triangle Inequality
> For any $\mathbf{x},\mathbf{y}\in \mathbf{R}^k$, we have $|\mathbf{x}+\mathbf{y}| \geq ||\mathbf{x}|-|\mathbf{y}||$.

Similarly to the triangle inequality, this yields a lower bound. Once again, very useful in epsilon-delta proofs!

---

> [!theorem] Schwartz Inequality
> For any $\mathbf{x},\mathbf{y}\in \mathbf{R}^k$, we have $|\mathbf{x}\cdot\mathbf{y}| \leq |\mathbf{x}||\mathbf{y}|$.


---

The below example illustrates how you can bound a special series where the last term is the smallest of all.
$$\frac{1}{n+1}+\dots+\frac{1}{n+p}\geq \frac{p}{n+p}$$
## other tricks
- If you see square roots, multiply and divide by the conjugate.
- if you see numerator and denominator having the same degree, do partial fraction decomp.

