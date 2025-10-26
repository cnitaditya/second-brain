We will define a vector space to be a set $V$ with an *addition* and a *scalar multiplication* on $V$ as follows:

> [!definition]
> *Addition* and *scalar multiplication* on $V$ must be defined in accordance to the following two rules:
> - An *addition* on a set $V$ is a function that assigns an element $u+v\in V$ to each pair of elements $u,v\in V$.
> - A *scalar multiplication* on $V$ is a function that assigns an element $\lambda v\in V$ to each $\lambda\in \mathbf{F}$ and $u\in V$.

> [!definition]
> A *vector space* is a set $V$ along with an addition on $V$ and scalar multiplication on $V$ such that the following properties hold:
> - *Commutativity*: For all $u,v\in V$, $$u+v=v+u\,.$$
> - *Associativity*: For all $u,v,w\in V$, $a,b\in \mathbf{F}$, $$(u+v)+w=u+(v+w)\quad\text{and}\quad (ab)v=a(bv)\,.$$
> - *Additive identity*: There exists $0\in V$ such that for all $v\in V$, $$v+0=v$$
> - *Additive inverse*: For all $v\in V$, there exists $w\in V$ such that $$v+w=0\,.$$
> - *Multiplicative identity*: For all $v\in V$, $$1v=v\,.$$
> - *Distributive properties*: For all $u,v\in V$, $a,b\in \mathbf{F}$, $$a(u+v)=au+av\quad\text{and}\quad(a+b)v=av+bv\,.$$

Elements of a vector space are called *vectors* or *points*. Since scalar multiplication in a vector space depends on $\mathbf{F}$, to be precise, we say that $V$ is a vector space over $\mathbf{F}$.

If the field consists of all real numbers, we have a *real vector space* if they are complex, we have a *complex vector space*. The vectors themselves are neither complex or real; the adjective applies only to the scalars.

Our next example of a vector space involves a set of functions.

> [!definition]
> $\mathbf{F}^S$ denotes the set of functions from $S$ to $\mathbf{F}$.
> - For $f,g\in \mathbf{F}^S$, the sum $f+g\in \mathbf{F}^S$ is the function defined by $$(f+g)(x)=f(x)+g(x)$$ for all $x\in S$.
> - For $\lambda\in \mathbf{F}$ and $f\in \mathbf{F}^S$, the product $\lambda f\in \mathbf{F}^S$ is the function defined by $$(\lambda f)(x)=\lambda f(x)$$ for all $x\in S$.

> [!example] 
> - If $S$ is a non empty set, then $\mathbf{F}^S$ (with the operations of addition and scalar multiplication as defined above) is a vector space over $\mathbf{F}$.
> - The additive identity of $\mathbf{F}^S$ is the function $0:S\to \mathbf{F}$ defined by $0(x)=0$ for all $x \in S$.
> - For $f\in \mathbf{F}^S$, the additive inverse of $f$ is the function $-f:S\to \mathbf{F}$ defined by $(-f)(x)=-f(x)$ for all $x \in S$.
