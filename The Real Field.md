We now state the *existence theorem* which is the core of this chapter.

> [!theorem] The Existence Theorem
> *There exists an ordered field $\mathbf{R}$ which has the least-upper-bound property. Moreover, $\mathbf{R}$ contains $\mathbf{Q}$ as a subfield.*

The second statement means that $\mathbf{Q}\subset \mathbf{R}$ and that the operations of addition and multiplication in $\mathbf{R}$, when applied to members of $\mathbf{Q}$, coincide with the usual operations on rational numbers; also, the positive rational numbers are positive elements of $\mathbf{R}$.

> [!important] Remark
> The proof of the above theorem is rather long and tedious, it actually constructs $\mathbf{R}$ from $\mathbf{Q}$ ([[Construction of the Reals]]).

> [!theorem] The Archimedean Property
> If $x \in \mathbf{R}$, $y \in \mathbf{R}$, and $x>0$, then there exists a positive integer $n$ such that $nx>y$.

> [!proof]+
> Let $x \in \mathbf{R}$, $y \in \mathbf{R}$, and $x>0$ and define $A=\{ nx:n\in \mathbb{Z}^+ \}$. Suppose the property were not true. Then, $y$ would be an upper bound of $A$. Since $A$ is non empty and now bounded above, $A$ has a least upper bound in $\mathbf{R}$. Put $\alpha:=\text{sup }A$.
> 
> Since $0<x$, $\alpha-x<\alpha$. So, $\alpha-x$ is not an upper bound of $A$. Hence, there exists $m \in \mathbb{Z}^+$ such that $\alpha-x<mx$. But then $\alpha<(m+1)x$, which is impossible since $\alpha$ is an upper bound of $A$. QED.

> [!theorem] Q is dense in R

