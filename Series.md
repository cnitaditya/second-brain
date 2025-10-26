> [!definition]
> Given a sequence $\{ a_{n} \}$, we use the notation $$\sum_{n=p}^{q} a_{n}\quad(p\leq q)\,,$$ to denote the partial sum $a_{p}+a_{p+1}+\dots a_{q}$. With $\{ a_{n} \}$, we associate a sequence $\{ s_{n} \}$, where $$s_{n}=\sum_{k=1}^{n} a_{k}\,.$$ For $\{ s_{n} \}$ we also use the symbolic expression $a_{1}+a_{2}+\dots$ or, more concisely, $$\sum_{n=1}^{\infty} a_{n}\,.$$ The numbers $s_{n}$ are called the partial sums of the series. If $\{ s_{n} \}$ converges to a real number $s$, we say that the *series converges* and write $$\sum_{n=1}^{\infty} a_{n}=s\,.$$ The number $s$ is also called the sum of the series; but it should be clearly understood that $s$ is the *limit of a sequence of sums*.

We have two ways of proving a limit exists without knowing its value in advance.

> [!theorem] Cauchy's Convergence Criterion
> $\sum a_{n}$ converges if and only if for every $\varepsilon>0$ there is an an integer $N$ such that $$\left| \sum_{k=n}^{m} a_{k} \right|<\varepsilon\,,$$ whenever $m\geq n\geq N$.

The proof is omitted because being Cauchy is equivalent to being convergent. 

> [!theorem] Monotone Convergence Criterion
> If $a_{n}\geq 0$ for all $n$, then the series $\sum a_{n}$ converges if and only if the sequence of partial sums is bounded.

Since $s_{n+1}-s_{n}=a_{n}\geq {0}$, we now that the partial sums for a monotonically increasing sequence. Hence, the sum converges if and only if the partial sum are bounded.

These two theorems guarantee convergence yet they circumvent knowing the limit. For the next theorem, we show two proofs, one using the limit and one using the Cauchy criterion.

> [!theorem]
> If $\sum a_{n}$ converges, then $\lim_{ n \to \infty }a_{n}=0$.

> [!proof]+
> Suppose $\sum a_{n}$ converges to $L$. Then, let $\varepsilon>0$ and summon some integer $N$ such that $n-1 \geq N$ implies $|s_{n-1}-L|<\varepsilon/2$. Consequently, $$|a_{n}| = | s_{n} - s_{n-1} | \leq |s_{n-1}-L|+|L-s_{n}|<\varepsilon\,.$$ Hence, we know that $\{ a_{n} \}\to 0$. QED.
> 
> ---
> 
> Suppose $\sum a_{n}$ converges and let $\varepsilon>0$. Then, there is some integer $N$ such that $n\geq N$ and $p\geq 0$ implies $|a_{n}+\dots +a_{n+p}|<\varepsilon$. Since, we can take $p=0$, we obtain $|a_{n}|<\varepsilon$ for any $n\geq N$, as desired. QED.

The contrapositive of this statement gives us a divergence test. 

> [!theorem] Crude Test
> If $\lim_{ n \to \infty }a_{n}\neq 0$, then $\sum a_{n}$ does not converge.

We call it the *Crude Test*. The name is given because we constructed it in a makeshift way.

The next test yields information on convergence if we know its relation to some other series with known behaviour. For obvious reasons, it is called the *Comparison Test*.

> [!theorem] Comparison Test
> Suppose $0\leq|a_{n}|\leq b_{n}$. Then,
> - If $\sum b_{n}$, then $\sum |a_{n}|$ converges;
> - If $\sum|a_{n}|=+\infty$, then $\sum b_{n}=+\infty$.

> [!proof]+
> Suppose $\sum b_{n}$ converges to $L$. Let $\varepsilon>0$. Cauchy can then supply an integer $N$ such that $n\geq N$ and $p\geq {0}$ implies $|b_{n}+\dots+b_{n+p}|<\varepsilon$. Consequently, $||a_n|+\dots+|a_{n+p}||< |b_{n}+\dots+b_{n+p}|<\varepsilon\,,$ shows that $\sum |a_{n}|$ converges. QED
> 
> ---
> 
> The partial sums $s_{n}=\sum_{i=1}^{n}|a_{n}|$ form an unbounded sequence and the partial sums $t_{n}=\sum_{i=1}^{n}b_{n}$ are even bigger. Hence, $\sum b_{n}=+\infty$. QED.

Note that absolute convergence implies convergence because we always have $|a_{n}+\dots+a_{n+p}|\leq||a_{n}|+\dots|a_{n+p}||$. However, the converse is not true.

> [!theorem]
> For a fixed real number $r$, consider $S=\sum r^n$.
> - If $|r|<1$, $S$ converges to $\frac{1}{1-r}$
> - If $|r|\geq 1$, $S$ diverges.

> [!proof]
> Suppose $|r|<1$.
> If $|r|\geq{1}$, then $|r|^n\geq{1}$. Hence the sequence does not converge absolutely