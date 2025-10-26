> [!definition]
> A set $S$ is *countable* if there exists some bijection between $S$ and the naturals.

We will now state some countable sets and show why each of them is countable.

> [!example] Examples
> $$\mathbf{N}$$
> > [!proof]+
> > Consider identity map $\phi:\mathbf{N}\to \mathbf{N}$ defined by $\phi(n)=n$. This maps is clearly bijective; hence, $\mathbf{N}$ is countable. QED.
> 
> ---
> 
> $$\mathbf{N}\cup \{ 0 \}$$
> > [!proof]+
> > Let $\phi:\mathbf{N}\to \mathbf{N}\cup \{ 0 \}$ be defined by $\phi(n)=n-1$. This function is bijective; hence, $\mathbf{N}\cup \{ 0 \}$ is countable. QED.
> 
> ---
> 
> $$\mathbf{Z}$$
> > [!proof]+
> > Let $\phi:\mathbf{N}\to \mathbf{Z}$ be defined by $$\phi(n)=\begin{cases}-\frac{n}{2} & \text{if }n\text{ even}\,, \\\frac{n-1}{2} & \text{if }n\text{ odd}\,. \\\end{cases}$$ I want to show $\phi$ is bijective. We first show the map is surjective. So let $y \in \mathbf{Z}$.
> > - If $y<0$, then we can pick $x=-2y$. This way $x \in \mathbf{N}$ and $x$ is even; hence, $\phi(x)=y$.
> > - If $y=0$, then we can pick $x=1$. Then, $\phi(x)=y$.
> > - If $y>0$, then we can pick $x=2y+1$. This way $x \in \mathbf{N}$ and $x$ is odd; hence, $\phi(x)=y$.
> > 
> > Therefore, $\phi$ is surjective. To show injectivity, let $a,b\in \mathbf{N}$ such that $f(a)=f(b)$. Since $f(a)=f(b)$, $a$ and $b$ must have the same parity.
> > - If $a$ and $b$ are even, then $-\frac{a}{2}=-\frac{b}{2}\implies a=b$.
> > - If $a$ and $b$ are odd, then $\frac{a-1}{2}=\frac{b-1}{2}\implies a=b$.
> > 
> > Therefore, $\phi$ is bijective and $\mathbf{Z}$ is countable. QED.

The next theorem shows that, roughly speaking, countable sets represent the "smallest" infinity: No uncountable set can be a subset of a countable set.

> [!theorem]
> Every infinite subset of a countable set $A$ is countable.

> [!proof]+
> Let $A$ be a countable set. Let $E \subseteq A$ such that $E$ is infinite. Arrange $A$ as a sequence of distinct elements denoted by $\{ x_{n} \}$.
> 
> Let $n_{1}$ be the smallest positive integer such that $x_{n_{1}}\in E$. Now, for $k=2,\,3,\,\dots$, we define $n_{k}$ to be the smallest integer greater than $n_{k-1}$ such that $x_{n_{k}}\in E$. 
> 
> Now for $k=1,\,2,\,\dots$, we can construct $f: J \to E$ defined by $f(k)=x_{n_{k}}$. Since this function is bijective, we know $E \sim J$; namely, $E$ is countable. QED.

We can also show that $\mathbf{N}\times \mathbf{N} \sim \mathbf{N}$ by finding a one to one correspondence. We start with a picture: 
$$
\begin{matrix}
(1,1) & (1,2) & (1,3) & \dots \\
(2,1) & (2,2) & (2,3) & \dots \\
(3,1) & (3,2) & (3,3) & \dots  \\
\vdots & \vdots & \vdots & \ddots & 
\end{matrix}
$$
Noticing that the sum of a diagonal element is always a fixed integer, we can construct a function $\phi: \mathbf{N}\times \mathbf{N}\to \mathbf{N}$ defined by ==TO BE CONTINUED...==

> [!theorem] Proving Countability
> Let $A$ be a set. Either one of the following implies that $A$ is at most countable:
> - There exists a countable set $X$ and an injective mapping $f:A\to X$
> - There exists a countable set $X$ and a surjective  mapping $g:X\to A$

> [!proof]+
> Let $A$ be a set. Suppose there exists a countable set $X$ and an injective map $f:A\to X$. Note $f(A)\subseteq X$ is at most countable. So we can define a bijective function $g:A\to f(A)$ by $g(a)=f(a)$. Therefore, $A$ is countable. QED.
> 
> ---
> 
> Let $A$ be a set. Suppose there exists a countable set $X$ and a surjective map $g:X\to A$. Enumerate $X=\{ x_{1},\,x_{2},\,\dots \}$. For each $a$, let $f(a)=\min \{ n\in \mathbb{N}:g(x_{n}=a) \}$. This defines a bijection $f:f(A)\to f(A)$between $X$ and $A$, so $A$ is countable.

The countability of $\mathbb{N} \times \mathbb{N}$ has many useful consequences.

> [!theorem]
> If $A$ and $B$ are countable sets, then $A\times B$ is countable.

> [!proof]+
> Let $A$ and $B$ be countable sets. Then enumerate $A=\{ a_{1},\,a_{2},\,\dots \}$ and $B=\{ b_{1},\,b_{2},\,\dots \}$. Define $\phi: \mathbb{N}\times \mathbb{N} \to A\times B$ by $\phi(m,n)=(a_{m},b_{n})$. Since $\phi$ is a surjective map from a countable set $\mathbb{N}\times \mathbb{N}$, $A\times B$ is also countable. QED.

This theorem shows that $\mathbb{Z}\times \mathbb{N}$ and by extension $\mathbf{Q}$ are all countable! But some sets are really too big, that is, uncountable. 

> [!definition]
> A set $Y$ is *uncountable* is it is infinite and not countable.

Now we come to a twisted version of a very popular proof.

> [!theorem]
> The real interval $[0,1)$ is *uncountable*.

> [!proof]
> It suffices to show that any $f: \mathbb{N}\to[0,1)$ is not onto. To do this, pick any arbitrary $f:\mathbb{N}\to[0,1)$ and use decimal notation to define numbers $x^k_{j} \in \{ 0,\,\dots,\,9 \}$ by reading the decimal representations of the function values as follows: $$\begin{align}f(1) & = 0.x_{1}^1x_{2}^1x_{3}^1\dots \\f(2) & = 0.x_{1}^2x_{2}^2x_{3}^2\dots \\f(3) & = 0.x_{1}^3x_{2}^3x_{3}^3\dots \\& \,\,\,\vdots\end{align}$$ For uniqueness, we always choose representations that do not end with an infinite string of $9$'s. Then define $y \in \mathbf{R}$ via $y=0.y_{1}y_{2}y_{3}\dots$ such that $$y_{k}=\begin{cases} 5, &\text{if }x_{k}^k=5, \\7, & \text{otherwise}.\end{cases}$$ Consequently, the mismatch guarantees $y$ is not hit. QED.

From this, it follows that $\mathbf{R}$ is uncountable. 