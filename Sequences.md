> [!definition]
> Let $A$ be a nonempty set. A *sequence* is a function $f:\mathbb{N} \to A$.

When dealing with a sequence, we often want to see if it behaves in some predictable manner. One extremely subtle notion in analysis is that of *convergence*. That is, the idea of getting closer and closer to a particular value.

> [!definition]
> A sequence $\{ p_{n} \}$ in a metric space $X$ is said to *converge* if there is a point $p\in X$ with the following property: For every $\epsilon>0$, there is an integer $N$ such that $n > N$ implies that $d(p_{n},p)<\epsilon$.
> 
> In this case we say $\{ p_{n} \}$ converges to $p$, or that $p$ is the limit of $\{ p_{n} \}$, and we write $p_{n}\to p$. If $\{ p_{n} \}$ does not converge, it is said to *diverge*.

The number $\epsilon>0$ can be thought of as a positive tolerance for which $x_{n}\in(\hat{x}-\epsilon,\hat{x}+\epsilon)$ for all sufficiently large $n$. So you give me a tolerance, and I'll tell you after what $N$ all the $x_{n}$ are within that tolerance.

Now we take the first step in developing a theory of limits. This is to ensure that our definition has defined limit *unambiguously*. Is it possible that the definition allows for a sequence to converge to two different limits?

> [!theorem]
> Suppose that $p_{1}$ and $p_{2}$ are limits of some sequence $\{ p_{n} \}$. Then, $p_{1}=p_{2}$.

> [!proof]+
> Let $\{ p_{n} \}$ be a sequence and let $p_{1},p_{2}$ be limits. 
> 
> Let $\epsilon>0$ be given. Then, there exist integers $N_{1},N_{2}$ such that $$n>N_{1}\implies d(p_{n},p_{1})< \frac{\epsilon}{2}\,,$$ $$n>N_{2}\implies d(p_{n},p_{2})< \frac{\epsilon}{2}\,.$$
> 
> Hence, if $n>\max\{ N_{1},N_{2} \}$, we have $d(p_{1},p_{2}) \leq d(p_{1},p_{n})+d(p_{n},p_{2})<\epsilon$. So, we must have $p_{1}=p_{2}$. QED.

Below are some additional important properties of convergent sequences in metric spaces.

> [!theorem]
> Let $\{ p_{n} \}$ be a sequence in a metric space $X$.
> - $\{ p_{n} \}$ converges to $p \in X$ if and only if every neighbourhood of $p$ contains $p_{n}$ for all but finitely many $n$.
> - If $\{ p_{n} \}$ converges, then $\{ p_{n} \}$ is bounded.

> [!proof]+
> $\boxed \implies$ Suppose $p_{n} \to p$.
>  Let $V$ be a neighbourhood with an arbitrary radius $\epsilon>0$. Then, get an integer $N$ such that for any $n>N$, we have $d(p_{n},p)<\epsilon$. Therefore, $p_{n}\in V$.
> 
> $\boxed \impliedby$ Suppose every neighbourhood $V$ contains all but finitely many $p_{n}$. 
> Construct a neighbourhood $V$ of $p$ with radius $\epsilon>0$ such that for any $n>N$, $p_{n} \in V$. Then, by definition, for any $n>N$, $d(p_{n},p)<\epsilon$. QED.
> 
> ---
> 
> Suppose $\{ p_{n} \}\to p$. Get an integer $N$ such that $n>N$ implies $d(p_{n},p)<1$. Consider $M=\max\{ 1,\,d(p_{1},p),\,\dots,\,d(p_{n+1},\,p) \}$. Consequently,
> - If $m > N$, then $d(p_{m},p)<1\leq M$.
> - If $m=N$, then $d(p_{m},p)\leq M$.
> - If $m < N$, then $d(p_{m},p)\leq M$.
> 
> So $\{ p_{n} \}$ is *bounded*. QED.

For sequences in $\mathbf{R}^k$, we can study the relation between convergence and algebraic operations; namely, *the limit laws*. We first consider sequences of [[Complex Numbers]].

> [!theorem]
> Suppose $\{ s_{n} \}$ and $\{ t_{n} \}$ are complex sequences such that $s_{n}\to s$ and $t_{n}\to t$. Then
> 
> - $s_{n}+t_{n}\to s+t$;
> - $cs_n\to cs$;
> - $s_{n}t_{n}\to st$;
> - $1/s_{n}\to 1/s$, provided $s_{n}\neq0$ for all $n$ and $s\neq 0$.

> [!proof]+
> Let $\epsilon>0$ be arbitrary. Get integers $N_{s}$ and $N_{t}$ such that 
> - $n>N_{s}$ implies $|s_{n}-s|< \epsilon/2$,
> - $n>N_{t}$ implies $|t_{n}-t|< \epsilon/2$.
> 
> Then, for $n>\max \{ N_{s},N_{t} \}$, we have $|(s_{n}+t_{n})-(s+t)|\leq|s_{n}-s|+|t_{n}-t|< \epsilon$. QED.
> 
> ---
> 
> Let $\epsilon>0$ be arbitrary. The proof for $c=0$ is trivial, so consider $c\neq {0}$. Then, find an integer $N$ such that $n>N$ implies $|s_{n}-s|<\epsilon/|c|$. Consequently, $|cs_{n}-cs|<\epsilon$. QED. 
> 
> ---
> 
> Note the identity $s_{n}t_{n}-st= (s_{n}-s)(t_{n}-t)+s(t_{n}-t)+t(s_{n}-s)$. Let $\epsilon> 0$. Then find $N_{s}$ and $N_{t}$ such that $n>N_{s} \implies |s_{n}-s|<\sqrt{ \epsilon }$ and $n>N_{t} \implies |t_{n}-t|<\sqrt{ \epsilon }$. Then we can invent $N=\max\{N_{s},N_{t}\}$ because for all $n>N$, we have $|s_{n}-s||t_{n}-t|<\epsilon$.
> 
> Consequently, we can use the above limit laws to see that $s_{n}t_{n}\to st$. QED.
> 
> ---
> 
> Suppose $s_{n}\neq0$ for all $n$ and $s\neq 0$. Let $\epsilon>0$ be arbitrary. 
> - Get an integer $N_{1}$ such that $n\geq N_{1}\implies|s_{n}-s|< |s|^{2}\epsilon/2$. Namely, $|s_{n}-s|/|s|< |s|\epsilon/2$.
> - Get an integer $N_{2}$ such that $n\geq N_{2}\implies|s_{n}-s|< |s|/2$.
> 
> Note that when $n\geq N_{2}$, we have $|s| - |s_{n}|< |s-s_{n}|< |s|/2$. Then we have $|s_{n}| > |s|/2$. Namely, $1/|s_{n}|<2/|s|$.
> 
> Invent $N=\max\{N_{1},N_{2}\}$ and let $n\geq N$. Then, we have $$\left| \frac{1}{s_{n}} - \frac{1}{s}\right| = \frac{1}{|s_{n}|}\frac{|s-s_{n}|}{|s|}< \frac{2}{|s|} \frac{|s|\epsilon}{2}=\epsilon.$$ Thus we are done. QED.







