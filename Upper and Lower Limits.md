If $x_{n}\to L$, then according to our definition, numbers $\alpha$ and $\beta$ on either side of $L$, that is, $\alpha<L<\beta$ have the property where
$$
\alpha<x_{n}<\beta\,,
$$
for sufficiently large $n$. In many applications only *half* this information is used.

> [!example]
> Let $\{x_{n}\}$ be a positive, real valued sequence such that $\sqrt[n]{ x_{n} }\to L$ where $<L<1$.
> 
> Then, for any $L<\beta<1$, we know that $\sqrt[n]{x_{n}}<\beta$ for sufficiently large $n$. Consequently, we see that $0<x_{n}<\beta^n$ shows that $x_{n}\to 0$. 

The example suggests that the definition of the limit might be weakened to handle situations where less is needed. This way we have a tool discuss the limiting behaviour of a sequences that may not converge.

> [!definition]
> A *limit superior* of a sequence $\{x_{n}\}$, denoted as $$\limsup_{n\to\infty}x_{n}\,,$$ is defined the be the infimum of all numbers $\beta$ with the following property:
> - There is an integer $N$ such that for all $n\geq N$, we have $x_{n}<\beta$.

> [!definition]
> A *limit inferior* of a sequence $\{x_{n}\}$, denoted as $$\liminf_{n\to\infty}x_{n}\,,$$ is defined the be the supremum of all numbers $\alpha$ with the following property:
> - There is an integer $N$ such that for all $n\geq N$, we have $\alpha<x_{n}$.

Intuitively, think of $\limsup$ as the *eventual supremum* and, symmetrically, $\liminf$ as the *eventual infimum*.

However, we should establish that the upper limit is indeed greater than or equal to the lower limit since our language suggests.

> [!theorem]
> Let $\{ x_{n} \}$ be a real valued sequence. Then, $$\liminf_{n\to \infty}x_{n}\leq\limsup_{n\to\infty}x_{n}\,.$$

> [!proof]
> If $\liminf x_{n}=-\infty$ or $\limsup x_{n}=+\infty$, then we have nothing to prove.
> 
> Define $$A=\{ \alpha \in \mathbb{R} : \exists N\in \mathbb{N}:\forall n\geq N,  \alpha<x_{n}\},$$ $$B=\{ \beta \in \mathbb{R} : \exists N\in \mathbb{N}:\forall n\geq N,  x_{n}<\beta \}.$$
> Note that $A$ defines the set of all eventual lower bounds, and $B$ defines the set of all eventual upper bounds. This way, $\liminf x_{n}=\sup A$ and $\limsup x_{n}=\inf B$. So, we need to show that $\sup A \leq \inf B$.
> 
> Let $\alpha \in A$ and $\beta \in B$.
> - There exists $N_{\alpha}\in \mathbb{N}$ such that $n\geq N_{\alpha}$ implies $\alpha<x_{n}$.
> - There exists $N_{\beta}\in \mathbb{N}$ such that $n\geq N_{\beta}$ implies $x_{n}<\beta$.
> 
> Then, for $n\geq \max\{N_{\alpha},N_{\beta}\}$, we have $\alpha<\beta$. But since every element of $A$ is less than every element of $B$ for sufficiently large $n$, we know $\sup A\leq\inf B$. QED.


> [!theorem]
> $$\limsup_{n\to \infty}x_{n}=\lim_{ n \to \infty } \sup\{ x_{k} : k\geq n \}\,,$$ $$\liminf_{n\to \infty}x_{n}=\lim_{ n \to \infty } \inf\{ x_{k} : k\geq n \}\,.$$

> [!important] Notation
> - $s_{n}=\sup\{ x_{k} : k\geq n \}$ denotes the supremum of each smaller and smaller tail.
> - $i_{n}=\inf\{ x_{k} : k\geq n \}$ denotes the infimum of each smaller and smaller tail.

With this notation, we have
$$
\limsup_{n\to \infty} x_{n}=\lim_{ n \to \infty } s_{n}\,,
$$
$$
\liminf_{n\to \infty} x_{n}=\lim_{ n \to \infty } i_{n}\,.
$$
Now, we prove some useful facts about the sequences $s_{n}$ and $i_{n}$.

> [!theorem]
> $\{ s_{n} \}$ is monotonically decreasing and $\{ i_{n} \}$ is monotonically increasing.
> 

> [!proof]+
> Since $\{ x_{k}:k\geq n \}\supseteq\{ x_{k}:k\geq n+1 \}$, we know that $$s_{n}=\sup\{ x_{k}:k\geq n \}\geq \sup\{ x_{k}:k\geq n+1 \} = s_{n+1}\,.$$ Continuing inductively shows that $\{ s_{n} \}$ is indeed monotonically decreasing. Symmetrically, the sequence $\{ i_{n} \}$ is monotonically increasing.


> [!definition]
> Let $\{ s_{n} \}$ be a sequence of real number. Let $E$ be the set of all subsequential limits $x \in R \cup \{ \pm \infty\}$. Then, $$\limsup_{n\to\infty} s_{n}=s^*=\sup E\,,$$ $$\liminf_{n\to\infty} s_{n}=s_*=\inf E\,,$$ are called the upper and lower limits of $\{ s_{n} \}$.


> [!theorem]
> Let $\{ s_{n} \}$
