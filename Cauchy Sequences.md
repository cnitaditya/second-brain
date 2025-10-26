
> [!definition]
> A sequence $\{ p_{n} \}$ in a metric space $X$ is called *Cauchy* if for every $\epsilon>0$, there is some integer $N$ such that any $n,m\geq N$ implies  $d(x_{n},x_{m})<\epsilon$.

Below, we have an alternative perspective of viewing Cauchy sequences, which sometimes may be easier to manage.

> [!theorem]
> A sequence is Cauchy if and only if $$\forall \epsilon>0, \exists N\in \mathbb{N}:\forall n\geq N,p\in \mathbb{N}, d(x_{n},x_{n+p})<\epsilon\,.$$

> [!proof]+
> $\boxed{\implies}$ Let $\epsilon>0$. 
> - Summon $N\in \mathbb{N}$ such that $n,m\geq N$ implies $d(x_{n},x_{m})<\epsilon$. Let $n\geq N$ and $p\in \mathbb{N}$. 
> 
> Then $n+p\geq N$ and we have $d(x_{n}-x_{n+p})<\epsilon$, as desired.
> 
> $\boxed{\impliedby}$ Let $\epsilon>0$.
> - Conjure $N\in \mathbb{N}$ such that for any $n\geq N$ and $p\in \mathbb{N}$, we have $d(x_{n}-x_{n+p})<\epsilon$.
> 
> Let $n,m\geq N$. If $n=m$, we are done; so, without loss of generality, suppose $m>n$. Then we can find some $p\in \mathbb{N}$ such that $m=n+p$. Consequently, we have $d(x_{n}-x_{m}) = d(x_{n}-x_{n+p}) <\epsilon$, as desired. QED.

Next, we show that convergent sequences have to be Cauchy! This result gives us a quick and easy *divergence test*. Namely, if we want to show some sequence is divergent, is suffices to show it ain't Cauchy.

> [!theorem]
> Every convergent sequence in $\mathbb{R}$ is a cauchy sequence.

> [!proof]+
> Suppose $\{ x_{n} \}$ is a convergent sequence in $\mathbb{R}$. Suppose, the sequence has limit $\hat{x}$. I want to show $\{ x_{n} \}$ is also Cauchy. So, let $\epsilon>0$.
> - Craft $N\in \mathbb{N}$ such that $n\geq N$ implies $|x_{n}-\hat{x}|<\epsilon/2$.
> 
> Now if we let $n,m \geq N$, we have $$|x_{n}-x_{m}| = |(x_{n}-\hat{x})+(\hat{x}-x_{m})|\leq|x_{n}-\hat{x}|+|x_{m}-\hat{x}|<\epsilon\,.$$ Therefore, $\{ x_{n} \}$ is Cauchy, as desired. QED.

This elegant divergence test is beautifully captured by the below two examples.

> [!example]
> The real sequence $x_{n}=(-1)^n$ diverges. To see this, choose $\epsilon=2$ and let $N\in \mathbb{N}$. If we pick $n=N$ and $p=1$, we have $$|x_{n}-x_{n+1}|\geq \epsilon\,.$$
> 
> ---
> 
> The real sequence $s_{n}=1+\frac{1}{2}+\dots+\frac{1}{n}$ diverges. Choose $\epsilon=1/2$ and let $N\in \mathbb{N}$. Then if we choose $n=N$ and $m=2n$, we have $$x_{2n}-x_{n}=\frac{1}{n+1}+\dots+\frac{1}{n+n}\geq \frac{n}{n+n}\geq\epsilon\,.$$

We know that every convergent sequence is Cauchy. But, is the converse true?

> [!question]
> Is every Cauchy sequence convergent?

The answer to this question is subtle and tied to the *least-upper-bound property* of the reals. In fact, this is so fundamental to the real numbers that their construction can use Cauchy sequences ([[Construction of the Reals]]). So, instead of answering this question, we prove a weaker theorem.

> [!theorem]
> Every Cauchy sequence is bounded.

> [!proof]+
> Let $\{ x_{n} \}$ be a Cauchy sequence. I want to find $M>0$ such that $|x_{n}|<M$ for any $n\in \mathbb{N}$.
> - Invoke $N\in \mathbb{N}$ such that $n,m\geq N$ implies $|x_{n}-x_{m}|<1$.
> 
> For then we can pick $M=\max\{|x_{1}|,\,\dots,\,|x_{n}|, |x_{n}|+1 \}$. QED.

In our discussion of Cauchy sequences, as well as in other situations which will arise later in analysis, the following geometric concept will be useful.

> [!definition]
> Let $E$ be a nonempty subset of a metric space $X$, and let $S$ be the set of all real numbers of the form $d(p,q)$ where $p,q\in E$. We call $\sup S$ the diameter of $E$.

The diameter quantifies the largest distance between any two points in a set. The next theorem shows the relation between the diameter and Cauchy sequences.

> [!theorem]
> If $\{ p_{n} \}$ is a sequence in $X$ and $E_{N}=\{ p_{N},\,p_{N+1},\,\dots\}$, then $\{ p_{n} \}$ is Cauchy if and only if $$\lim_{ N \to \infty } \text{diam }E_{N}\,.$$

> [!proof]
> $\boxed{\implies}$ Suppose $\{ p_{n} \}$ is Cauchy.


