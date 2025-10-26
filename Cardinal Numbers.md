> [!danger] Continuum Hypothesis
> Is there a cardinal number $|A|$ $\aleph_{0}< |A|< \mathscr c$?
> - This is undecidable in ZFC!

However, we do know that there is a cardinal number bigger than the reals.

> [!theorem]
> For any set $X$, $|\mathcal P(x)| >|X|$.

> [!proof]+
> Let $X$ be a set. If $X=\emptyset$, then the theorem clearly holds. So suppose $X$ is not empty.
> 
> Consider $f:X \to\mathcal P(x)$ defined by $x\mapsto \{ x \}$. Hence, there is an injection. Namely, $X\leq|\mathcal P(X)|$.
> 
> Now consider any arbitrary $g:X\to\mathcal P(X)$. Thanks to ZFC, we can define $S=\{ x \in X : x \not\in g(x)\}$. I want to show $S \neq f(X)$.
> 
> Suppose, for contradiction, there is some $x \in X$ such that $S=f(X)$.
> 
> - Could $x \in S=f(x)$? No, $x \not\in f(X)$ by definition of $S$!
> - Could $x \not\in S=f(x)$? No, then $x \in S$ by definition of $S$!
> 
> Thus, it must be that $S \in\mathcal P(X)\setminus f(X)$. QED.

So there is an infinite chain of cardinal numbers!

> [!theorem] Schroder-Bernstein Therorem
> Let $A$ and $B$ be sets. If $|A| \leq |B|$ and $|A| \geq |B|$, then $|A| = |B|$.

This theorem is not easy, because these are not numbers we are used to dealing with. We don't know a lot about cardinal numbers, so we can not treat them as real numbers.

> [!proof]

![[Pasted image 20250912124738.png]]

> [!theorem] Squeeze Theorem
> If $A_{0}\supseteq A_{1} \supseteq A_{2}$ and $A_{0}\sim A_{2}$, then, $A_{0}\sim A_{1}\sim A_{2}$.

> [!proof]
> Let $A_{0}\supseteq A_{1} \supseteq A_{2}$ and $A_{0}\sim A_{2}$.
> 
> If it were not strict containment, then the equality would hold trivially. So, suppose the containment is strict. 
> 
> Let $f: A_{0}\to A_{2}$ be bijective.
> 
> Use $f:$


