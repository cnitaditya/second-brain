So far our attention has been focused on vector spaces, the interesting part of linear algebra is the subject of linear maps.

> [!definition]
> A linear map from $V$ to $W$ is a function $T:V\to W$ with the following properties.
> - *Additivity:* For all $u,v\in V$, we have $$T(u+v)=Tu+Tv\,.$$
> - *Homogeneity:* For all $\lambda \in \mathbf{F}$ and all $v\in V$, we have $$T(\lambda v)=\lambda (Tv)\,.$$

Note that for linear maps we often use the notation $Tv$ as well as the usual function notation $T(v)$. Also some mathematicians use the phrase *linear transformation*, which means the same as linear map.

> [!definition] Notation
> - The set of all linear maps from $V$ to $W$ is denoted by $\mathcal L(V,W)$.
> - The set of all linear maps from $V$ to $V$ is denoted by $\mathcal L(V)$.

Note that with the regular definition of addition and scalar multiplication of functions $\mathcal L(V,W)$ is forms a vector space. Namely, $\mathcal L(V,W)$ is a subspace of $\mathbf{F}^\mathbf{F}$. Now we turn to some examples of linear maps.

> [!example]+
> 
> **zero**
> In addition to its other uses we let the symbol $0$ denote the linear map that makes every element of some vector space to the additive identity of another (or possibly the same) vector space. To be specific, $0\in \mathcal L(V,W)$ is defined by $$0v=0\,.$$ The $0$ on the *LHS* is the zero function, whereas the $0$ on the *RHS* is the additive identity of $W$.
> 
> ---
> 
> **identity operator**
> The *identity operator*, denoted by $I$, is the linear map on some vector space that takes each element to itself. To be specific, $I\in\mathcal L(V)$ is defined by $$Iv=v\,.$$
>  
> ---
> 
> **differentiation**
> Define $D\in\mathcal L(\mathcal P(\mathbf{R}))$ by $$Dp=p'\,.$$ The assertion that this function is a linear map is another way of stating a basic result about differentiation: $(f+g)'=f'+g'$ and $(\lambda f)'=\lambda f'$.
> 
> ---
> 
> **integration**
> Define $T\in \mathcal L(\mathcal P(\mathbf{R}),\mathbf{R})$ by $$Tp=\int_{0}^1 p\,.$$ The assertion that this a linear map once again follows from basic results of integration.
> 
> ---
> 
> **multiplication by $x^{2}$**
> Define $T\in\mathcal L(\mathcal P(\mathbf{R}))$ by $$(Tp)(x)=x^2p(x)$$ for each $c\in \mathbf{R}$.
> 
> ---
> 
> **backward shift**
> 
> Recall that $\mathbf{F}^\infty$ denotes the vector space of all sequences of elements of $\mathbf{F}$. Define a linear map $T\in\mathcal L(\mathbf{F}^\infty)$ by $$T(x_{1},\,x_{2},\,x_{3},\,\dots)=(x_{2},\,x_{3},\,\dots)\,.$$
> 
> ---
> 
> **from $\mathbf{R}^3$ to $\mathbf{R}^2$**
> Define a linear map $T \in \mathcal L(\mathbf{R}^3,\mathbf{R}^2)$ by $$T(x,y,z)=(2x-y+3z,\,7x+5y-6z)\,.$$
> 
> ---
> 
> **from $\mathbf{F}^n$ to $\mathbf{F}^m$**
> To generalise the previous example, let $m$ and $n$ be positive integers, let $A_{j,k}\in \mathbf{F}$ for each $j=1,\,\dots,\,m$ and $k=1,\,\dots,\,n$, and define a linear map $T \in \mathcal L(\mathbf{F}^n,\mathbf{F}^m)$ by $$T(x_{1},\,\dots,\,x_{n})=(A_{1,1}x_{1}+\dots+A_{1,n}x_{n},\,\dots,\,A_{m,1}x_{1}+\dots+A_{m,n}x_{n})\,.$$ We will later show that every linear map from $\mathbf{F}^n$ to $\mathbf{F}^m$ is of this form.
> 
> ---
> 
> **composition**
> Fix a polynomial $q\in\mathcal P(\mathbf{R})$. Define $T\in\mathcal L(\mathcal P(\mathbf{R}))$ by $$(Tp)(x)=p(q(x))\,.$$

The next result is the *linear map lemma*. 
- The existence part means that we can always find a linear map that takes on whatever values we wish on the vectors in a basis. 
- The uniqueness part tells us that a linear map is completely determined by the actions it performs on a basis.

> [!theorem] Linear Map Lemma
> Suppose $v_{1},\,\dots,\,v_{n}$ is a basis of $V$ and $w_{1},\,\dots,\,w_{n}\in W$. Then there exists a unique linear map $T:V\to W$ such that $$Tv_{k}=w_{k}$$ for each $k=1,\,\dots,\,n$.

> [!proof]+
> Let $v_{1},\,\dots,\,v_{n}$ be a basis of $V$ and $w_{1},\,\dots,\,w_{n}\in W$. Consider the linear map $T:V\to W$ defined by $$T(c_{1}v_{1}+\dots+c_{n}v_{n})=c_{1}w_{1}+\dots+c_{n}w_{n}$$ where $c_{1},\,\dots,\,c_{n}$ are arbitrary elements of $\mathbf{F}$. Since the list $v_{1},\,\dots,\,v_{n}$ is a basis of $V$, $T$ is indeed a function from $V$ to $W$.
> 
> For each $k$, taking $c_{k}=1$ and other $c$'s equal to zero shows that $Tv_{k}=w_{k}$, as desired. Now we demonstrate the linearity of $T$.
> 
> Let $u,v\in V$. We can then rewrite $u$ and $v$ in our basis, namely, $u=a_{1}v_{1}+\dots+a_{n}v_{n}$ and $v=b_{1}v_{1}+\dots+b_{n}v_{n}$. Subsequently, $$T(u+v)=T\Bigr((a_{1}+b_{1})v_{1}+\dots+(a_{n}+b_{n})v_{n}\Bigr)=Tu+Tv$$ shows the additivity of $T$.
> 
> Now let $\lambda \in \mathbf{F}$. Consequently, $\lambda v=\lambda(b_{1}v_{1}+\dots+b_{n}v_{n})$. Then, $$T(\lambda v)=T(\lambda b_{1}v_{1}+\dots+\lambda b_{n}v_{n})=\lambda (Tv)$$ demonstrates the homogeneity of $T$. This shows that $T$ is a linear map.
> 
> To prove uniqueness, suppose there was another linear map $S\in\mathcal L(V,W)$ such that $Sv_{k}=w_{k}$ for each $k=1,\,\dots,\,n$. Then since any vector $v\in V$ has a unique representation in the basis $v_{1},\,\dots,\,v_{n}$, $$S(v)=T(v)\,.$$ Hence, $S=T$. QED.

