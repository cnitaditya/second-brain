We first begin with the definition of a cover. The definition is almost identical to that of a superset, but we just consider those supersets that are unions of a collection.

> [!definition]
> A collection of sets $\{ G_{\alpha} \}$ is called a *cover* of $E \subset X$, if $$E \subset\bigcup_{\alpha}G_{\alpha}\,.$$ If each $G_{\alpha}$ is open, then we say $\{ G_{\alpha} \}$ is an *open cover* of $E$.

> [!definition]
> A subset $K$ of a metric space $X$ is said to be *compact* if every open cover of $K$ contains a finite subcover of $K$.

- *Intuitive remark:* A set is compact if it can be guarded by a finite number of arbitrarily near-sighted policemen. 

> [!example] Examples
> - $\{ [0,1],\,[1,2],\,[2,3] \}$ is a *finite cover* of $(1,2)$.
> - $\{ (0,1),\,(1,2),\,(2,3) \}$ is an *finite open cover* of $(1,2)$.
> - $\{ (1-1/n,2+1/n) :n\in \mathbb{N}\}$ is an *infinite open cover* of $(1,2)$
> - $\{ A: A\supset E \}$ is a *cover* of $E$.
> - $\mathcal P(E)$ is a *cover* of $E$.

The idea of compactness is of great importance in analysis, especially in connection with continuity.

> [!theorem]
> Every finite set is compact.

> [!proof]+
> Let $E \subset X$ be finite. Then, we can enumerate the set $E=\{ e_{1},\,\dots,\,e_{n} \}$ for some $n \in \mathbb{N}$. Let $\{ G_{\alpha} \}$ be a subcover. Then, $$E \subset\bigcup_{\alpha}G_{\alpha}\,.$$ Then, we know for $i \in \{ 1,\,\dots,\,n \}$, $e_{i}\in G_{\alpha_{i}}$ for some index $\alpha_{i}$. Consequently, $E \subset \bigcup_{i=1}^n G_{\alpha_{i}}$, shows that $E$ is compact. QED.

In [[Metric Spaces]], we observed that the property of $E$ being open depends on the set in which $E$ is embedded in. Namely, If we have $E \subset Y \subset X$, then we can have $E$ open *relative* to $Y$ but $E$ not open *relative* to $X$. The same is true of the property of being closed. Compactness, however, behaves better as we shall now see.

> [!theorem]
> Suppose $K \subset Y \subset X$. Then $K$ is compact relative to $X$ if and only if $K$ is compact relative to $Y$.

> [!proof]+
> $\boxed{\implies}$ Suppose $K$ is compact relative to $X$.
> I want to show $K$ is compact relative to $Y$. So, let the collection $\{ V_{\alpha} \}$ be some cover of $K$ which is open in $Y$. Namely, we have $$K \subset \bigcup_{\alpha}V_{\alpha}\,.$$ But since each $V_{\alpha}$ is open relative to $Y$, we know there must be some corresponding $G_{\alpha}$ open relative to $X$ such that $V_{\alpha}=Y \cap G_{\alpha}$. Consequently, $$K\subset \bigcup_{\alpha} G_{\alpha}\,,$$ which means that there are finitely many indices $\alpha_{1},\,\dots,\,\alpha_{n}$ such that $K \subset G_{\alpha_{1}}\cup\dots\cup G_{\alpha_{n}}$. Since $K \subset Y$, we have $$K \subset V_{\alpha_{1}}\cup\dots\cup V_{\alpha_{n}}\,.$$
> 
> $\boxed{\impliedby}$ Suppose $K$ is compact in $Y$.
> I want to show $K$ is compact relative to $X$. Let the collection $\{ G_{\alpha} \}$ be some cover of $K$ which is open in $X$. Consequently, if we define $V_{\alpha}=Y \cap G_{\alpha}$, then we know $V_{\alpha}$ is open relative to $Y$. Then, we have $K \subset V_{\alpha_{1}}\cup\dots\cup V_{\alpha_{n}}$, for finitely many indices. And because $K \subset Y$, we have $K\subset G_{\alpha_{1}}\cup\dots \cup G_{\alpha_{n}}$. QED.

This theorem shows that compactness is a property intrinsic to the set. Put differently, it does not depend on where the set is embedded. 

Hence, in many situations, we are able to regard compact spaces as metric spaces in their own right, without paying attention to any embedding space. In particular, although it makes little sense to talk of *open* or *closed* spaces, it does make sense to talk of *compact* metric spaces.

> [!question]
> But what is so special about compact sets?

The next few theorems highlight the important properties of compact sets.

> [!theorem]
> Compact subsets of metric spaces are closed.

> [!proof]+
> Let $K \subset X$ be a compact set. We show that its complement is open, so let $p \not\in K$.
> 
> For each $q \in K$, construct neighbourhoods $W_{q}$ of $q$ with radius $d(p,q)/2$. Since $\{ W_{q} \}$ forms an open cover of $K$, we know there are finitely many $q_{1},\,\dots,\,q_{n} \in K$ such that $$K \subset W_{q_{1}}\cup \dots\cup W_{q_{n}}\,.$$ Then, once again for each $q \in K$, we can build neighbourhoods $V_{q}$ of $p$ with radius $d(p,q)/2$. Consequently, the set $V_{q_{1}}\cap\dots\cap V_{q_{n}}$ is a neighbourhood of $p$ that does not intersect with $K$. Hence, $p$ is an interior point of $K^c$. QED.

> [!theorem]
> Closed subsets of compact sets are compact.

> [!proof]+
> Let $F \subset K \subset X$ such that $F$ is closed relative to $X$ and $K$ is compact. I want to show $F$ is also compact, so let $\{ V_{\alpha} \}$ be an open cover of $F$.
> 
> Since $\Omega=\{ V_{\alpha} \} \cup F^c$ is an open cover of $K$, we know that there must be some finite subcover $\Phi$ of $\Omega$ which covers $K$, and hence $F$. If $F^c$ is still in $\Phi$, we may remove $F^c$ and still retain an open cover of $F$. Hence a finite subcollection of $\{ V_{\alpha} \}$ covers $F$. QED.

> [!theorem]
> If $F$ is closed and $K$ is compact, then $F \cap K$ is compact.

> [!proof]+
> Since $F$ and $K$ are both closed, we know that $F \cap K$ is closed. And since $F \cap K \subset K$, we know that $F \cap K$ is compact.

> [!theorem]
> If $\{ K_{n} \}$ is a sequence of nonempty compact sets such that the intersection of every finite subcollection of $\{ K_{\alpha} \}$ is nonempty, then $\bigcap K_{\alpha}$ is non empty.

> [!proof]
> Fix a member $K_{1}$ of $\{ K_{\alpha} \}$ and put $G_{\alpha}=K_{\alpha}^c$. Assume that no point of $K_{1}$ belongs to every $K_{\alpha}$.
> 
> Then, the sets $G_{\alpha}$ form an open cover of $K_{1}$. So there are finitely many $\alpha_{1},\,\dots,\,\alpha_n$ such that $K_{1}\subset G_{\alpha_{1}}\cup\dots\cup G_{\alpha_{n}}$. But this means that $$K_{1} \subset K_{\alpha_{1}}\cap\dots\cap K_{\alpha_{n}}\,.$$ Which contradicts our assumption. QED.




