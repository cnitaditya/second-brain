Since arbitrary subsets of the sequence's range ([[Sequences]]), don't hold much meaning, we must define the analogue of subset; that is, a *subsequence*.
> [!definition]
> Given a sequence $\{ p_{n} \}$, consider a sequence $\{ n_{k} \}$ of positive integers such that $n_{1}<n_{2}<\dots$. Then the sequence $\{ p_{n_{i}} \}$ is called a subsequence of $\{  p_{n} \}$. If $\{ p_{n_{i}} \}$ converges, its limit is called a subsequential limit of $\{ p_{n} \}$.

The next theorem should make sense.

> [!theorem]
> $\{ p_{n} \}$ converges to $p$ if and only if every subsequence of $\{ p_{n} \}$ converges to $p$.

> [!proof]+
> $\boxed{\implies}$ Suppose $\{ p_{n} \}$ converges to $p$. Let $\{ p_{n_{i}} \}$ be an arbitrary subsequence and let $\varepsilon>0$. Get $N\in \mathbb{N}$ such that $n\geq N$ implies $|p_{n}-p|<\varepsilon$. Since $n_{1}<n_{2}<n_{3}<\dots$, we know that there must be $i\in \mathbb{N}$ such that $n_{i}\geq N$. Consequently, for any $n_{i}\geq N$, we have $|p_{n_{i}}-p|<\varepsilon$, as desired. QED.
> 
> $\boxed{\impliedby}$ Suppose every subsequence of $\{ p_{n} \}$ converges to $p$. But $\{ p_{n} \}$ is a subsequence itself, so, we are done. QED.

This offers a quick divergence test for a sequence. That is, to show a sequence $\{ p_{n} \}$ diverges, it suffices to find one subsequence that diverges.

> [!theorem]
> The subsequential limits of a sequence $\{ p_{n} \}$ in a metric space $X$ form a closed subset of $X$.

> [!proof]
> Let $E^*$ denote the set of all subsequential limits of $\{ p_{n} \}$. Also, let $q$ be a limit point of $E^*$. I want to show $p \in S$. Namely, we want to show there is a subsequence that converges to $p$.
> 
> Note that for every neighbourhood $N$ of $p$, we have some $q \in N$ such that $q\neq p$ and $q \in S$. 

