*Linear algebra* is the study of *linear maps* on *finite-dimensional vector spaces*. Our goal is to understand, deeply, every term in that sentence.

>***Text:*** [[Linear Algebra Done Right, 4th ed., by Sheldon Axler]] 
## Vector Spaces

> ***Quick Links:*** [[Complex Numbers]]; [[Lists]]; [[Vector Space]]; [[Subspace]]; [[Sums of Subspaces]]; [[Direct Sums]].

In linear algebra, better theorems and more insight emerge if [[Complex Numbers]] are investigated along with real numbers. From now on let $\mathbf{F}$ denote either $\mathbf{R}$ or $\mathbf{C}$. Thus if we prove a theorem involving $\mathbf{F}$ we know it holds for both the real and complex number systems.

To advance to higher dimensions, we need to discuss the concept of [[Lists]]. To obtain the higher dimensional analogues of $\mathbf{R}^2$ and $\mathbf{R}^3$, we will simply replace $\mathbf{R}$ with $\mathbf{F}$ and replace $2$ or $3$ with an *arbitrary positive integer*.

> [!definition] Definition
> Let $n$ be a positive integer. $\mathbf{F}^n$ is the set of all lists of length $n$ of elements of $\mathbf{F}$: $$\mathbf{F}^n=\{ (x_{1},\,\dots,x_{n}): x_{i}\in \mathbf{F}\text{ for } i=1,\,\dots,\,n \}\,.$$ For $(x_{1},\,\dots,x_{n})\in \mathbf{F}^n$ and $k\in \{ 1,\,\dots,\,n \}$, we say that $x_{k}$ is the $k^\text{th}$ coordinate of $(x_{1},\,\dots,x_{n})$.

*Addition* and *scalar multiplication* in $\mathbf{F}^n$ is defined in an intuitive and expected manner.

> [!definition]
> *Addition* in $\mathbf{F}^n$ is defined by adding corresponding coordinates: $$(x_{1},\,\dots,x_{n})+(y_{1},\,\dots,y_{n})=(x_{1}+y_{1},\,\dots,x_{n}+y_{n})\,.$$

It immediately follows that addition is *commutative*. Namely, If $x,y\in \mathbf{F}^n$, then $x+y=y+x$. Notice that we just used $x$ to denote an element of $\mathbf{F}^n$, this often makes for much cleaner proofs; in general, work with just $x$ rather than explicit coordinates $(x_{1},\,\dots,\,x_{n})$. It can also be shown that the unique *additive inverse* of any $x\in \mathbf{F}^n$ is $-x$.

At this moment, we will ditch the association of a point to a list. From now on, we can also think of elements of $\mathbf{F}^n$ as vectors which carry a *magnitude* and some sort of *direction*. We may casually refer to elements of $\mathbf{F}^n$ as either *points* or *vectors*, but remember that these are just aids to our understanding, not substitutes for the actual mathematics.

> [!definition]
> The product of a scalar $\lambda\in \mathbf{F}$ and a vector in $(x_{1},\,\dots,x_{n})\in \mathbf{F}^n$ is computed by multiplying each coordinate of the vector by $\lambda$: $$\lambda(x_{1},\,\dots,x_{n})=(\lambda x_{1},\,\dots,\lambda x_{n})\,.$$

Now, we can construct the notion of a [[Vector Space]], motivated by the properties addition and scalar multiplication in $\mathbf{F}^n$.

> [!definition]
> *Addition* and *scalar multiplication* on a set $V$ must be defined in accordance to the following two rules:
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

Usually the choice of $\mathbf{F}$ is either clear from context or irrelevant. With the previously defined operations of addition and scalar multiplication, it can be shown that $\mathbf{F}^n$ is a *vector space*. For the rest of our study, let $V$ denote a vector space over $\mathbf{F}$.

By constructing the idea of a [[Subspace]], we can greatly expand our examples of vector spaces.

> [!definition]
> A subset $U$ of $V$ is called a *subspace* of $V$ if $U$ is also a [[Vector Space]] with the same additive identity, addition, and scalar multiplication as on $V$.

When dealing with with vector spaces, we are only concerned with *subspaces*, as opposed to arbitrary subsets. However, we can think of subspaces as being analogous to arbitrary subsets. The only reason we went through the hassle of a constructing a new definition is because we need to preserve *closure*, otherwise, we can't use our *linear algebra*! We can further press this analogy, constructing [[Sums of Subspaces]] (*analogous to unions*) and [[Direct Sums]] (*analogous to unions of disjoint sets*).
## Finite-Dimensional Vector Spaces

> ***Quick Links:*** [[Linear Combinations]]; [[Span]]; [[Linear Independence]]; [[Bases]]; [[Dimension]].

In the last chapter we learned about *vector spaces*. Linear algebra focuses not on arbitrary vector spaces, but on *finite-dimensional* ones. We begin this section by introducing [[Linear Combinations]] of list of vectors and their [[Span]].

> [!definition]
> A *linear combination* of a list $v_{1},\,\dots,\,v_{m}$ of vectors in $V$ is a vector of the form $$a_{1}v_{1}+\dots+a_{m}v_{m}\,,$$ where $a_{1},\,\dots,\,a_{m}\in \mathbf{F}$.

> [!definition]
> The set of all *linear combinations* of a list of vectors $v_{1},\,\dots,\,v_{m}$ in $V$ is called the [[Span]] of $v_{1},\,\dots,\,v_{m}$, denoted by $\text{span }(v_{1},\,\dots,\,v_{m})$. That is, $$\text{span }(v_{1},\,\dots,\,v_{m})=\{ a_{1}v_{1}+\dots+a_{m}v_{m} : a_{1},\,\dots,\,a_{m}\in \mathbf{F}\}\,.$$ The empty list $(\,)$ is defined to be $\{ 0 \}$.

> [!definition]
> A vector space is called *finite-dimensional* if some list of vectors in it *spans* the space.

This leads us to the crucial concept of [[Linear Independence]] and the *linear dependence lemma* which will become one of our most useful tools.

> [!definition]
> A list of vectors $v_{1},\,\dots,\,v_{m}$ in $V$ is called *linearly independent* if the only choice of $a_{1},\,\dots,\,a_{m}\in \mathbf{F}$ that makes $$a_{1}v_{1}+\dots+a_{m}v_{m}=0$$ is $a_{1}=\dots=a_{m}=0$. The empty list $(\,)$ is also defined to be *linearly independent*.

> [!theorem] Linear Dependence Lemma
> Suppose $v_{1},\,\dots,\,v_{m}$ is a linearly dependent list in $V$. Then there exists $k\in \{ 1,\,\dots,\,m \}$ such that $$v_{k}\in \text{span }(v_{1},\,\dots,\,v_{k-1})\,.$$ Furthermore, if $k$ satisfies the condition above and the $k^\text{th}$ term is removed from $v_{1},\,\dots,\,v_{m}$, then the span of the remaining list is unchanged.

If a list of vectors is linearly independent, then every vector in its span has a unique representation. If it also spans $V$, then every vector in the vector space can be written as a unique linear combination. This motivates the definition for [[Bases]].

> [!definition]
> A *basis* of $V$ is a list of vectors in $V$ that is linearly independent and spans $V$

We are tempted to define the [[Dimension]] of a vector space as the length of a basis. Fortunately, since any two bases of a finite-dimensional vector space have the same length, we do exactly that.

> [!definition]
> The *dimension* of a finite-dimensional vector space is the length of any basis of the vector space. We denote the dimension of a vector space $V$ by $\text{dim }V$.

## Linear Maps

> ***Quick Links:*** [[Linear Maps]]; [[Null Spaces]]; [[Range]]; [[Fundamental Theorem of Linear Maps]].

So far our attention has been focused on vector spaces, the interesting part of linear algebra is the subject to which we now turn, [[Linear Maps]].

> [!definition]
> A linear map from $V$ to $W$ is a function $T:V\to W$ with the following properties.
> - *Additivity:* For all $u,v\in V$, we have $$T(u+v)=Tu+Tv\,.$$
> - *Homogeneity:* For all $\lambda \in \mathbf{F}$ and all $v\in V$, we have $$T(\lambda v)=\lambda (Tv)\,.$$

The next result is the *linear map lemma*. 
- The existence part means that we can always find a linear map that takes on whatever values we wish on the vectors in a basis. 
- The uniqueness part tells us that a linear map is completely determined by the actions it performs on a basis.

> [!theorem] Linear Map Lemma
> Suppose $v_{1},\,\dots,\,v_{n}$ is a basis of $V$ and $w_{1},\,\dots,\,w_{n}\in W$. Then there exists a unique linear map $T:V\to W$ such that $$Tv_{k}=w_{k}$$ for each $k=1,\,\dots,\,n$.

> [!definition] Notation
> - The set of all linear maps from $V$ to $W$ is denoted by $\mathcal L(V,W)$.
> - The set of all linear maps from $V$ to $V$ is denoted by $\mathcal L(V)$.

- [[Null Spaces]]
- [[Range]]
- [[Fundamental Theorem of Linear Maps]]
- [[Matrices]] 
## Polynomials
This section contains material on [[Polynomials]] that we will use to investigate linear maps from a vector space to itself. In our brief overview we begin with algebraic properties of the [[Complex Numbers]]. Then we prove that a nonconstant polynomial cannot have more zeros than its degree. We also give a linear algebra proof of the familiar with a proof...
## Eigenvalues and Eigenvectors

We previously studied linear maps from one vector space to another, now we turn our attention to operators.

> [!definition]
> A linear map from a vector space to itself is called an *operator*.

Suppose  $T \in\mathcal L(V)$. If $m\geq 2$ and $V=V_{1}\oplus\dots \oplus V_{m}$, where each $V_{k}$ is a non zero subspace of $V$, then to understand the behaviour of $T$ we only need to understand the behaviour of each $T\vert_{V_{k}}$; here $T\vert_{V_{k}}$ denotes the restriction of $T$ to the smaller domain $V_{k}$. But we don't know if $T\vert_{V_{k}}$ is an operator on $V_{k}$. Therefore, we now give a name to subspaces of $V$ that get mapped into themselves by $T$.

> [!definition]
> Suppose $T \in\mathcal L(V)$. A subspace $U$ of $V$ is called *invariant* under $T$ if $Tu \in U$ for every $u \in U$.

Thus, $U$ is invariant under $T$ if $T|_{U}$ is an operator on $U$.

> [!example]
> Suppose that $D \in\mathcal L(\mathcal P(\mathbf{R}))$ is defined by $Dp=p'$. Then $\mathcal P_{4}(\mathbf{R})$ is a subspace which is invariant under $D$.
> 
> ---
> 
> If $T \in \mathcal L(V)$, then the following subspaces of $V$ are invariant under $T$.
> - $\{ 0 \}$ is invariant under $T$ because $T(0)=0$ and $0\in \{ 0 \}$.
> - $V$ is another subspace which is trivially invariant under $T$.
> - $\text{null }T$ is also invariant because for any $v \in \text{null }T$, $Tv=0$ and $0\in \text{null }T$.
> - Lastly, $\text{range }T$ is invariant since for any $v \in \text{range }T$, we always have $Tv \in \text{range }T$.

> [!question]
> Must an operator $T \in\mathcal L(V)$ have any invariant subspaces other than $\{ 0 \}$ and $V$?

Although the previous example noted that $\text{null }T$ and $\text{range }T$ are invariant, it could still be the case that $\text{null }T=\{ 0 \}$ and $\text{range }T=V$ (this happens when $T$ is invertible). We will later return to a deeper study of invariant spaces, but for now we confine our attention to simplest invariant subspaces.

For any nonzero $v \in V$, let $U$ equal the set of all scalar multiples of $v$:
$$
U = \{ \lambda v: \lambda \in \mathbf{F} \} = \text{span }(v)\,.
$$
Then $U$ is a one-dimensional subspace of $V$. If $U$ is invariant under an operator $T \in\mathcal L(V)$, then $Tv\in U$, and hence there is a scalar $\lambda \in \mathbf{F}$ such that $Tv=\lambda v$. Conversely, if $Tv=\lambda v$ for some $\lambda \in \mathbf F$, then $\text{span }(v)$ is a one-dimensional subspace of $V$ invariant under $T$.

The equation $Tv=\lambda v$, which we have just seen is intimately connected with one-dimensional invariant subspaces, is important enough that the scalars $\lambda$ and vectors $v$ satisfying it are given special names.

> [!definition]
> Suppose $T \in\mathcal L(V)$. A number $\lambda \in \mathbf{F}$ is called an *eigenvalue* of $T$ if there exists $v \in V$ such that $v\neq {0}$ and $Tv=\lambda v$.

## Determinants

> [!definition]
> The determinant is a function $\det: M_{n\times n}(\mathbf{F})\to F$ such that
> - If we swap two rows then $\det A$ gets multiplied by $-1$,
> - If we multiply a row by $a$, then $\det A$ gets multiplied by $a$,
> - If we add a non-zero scalar multiple row $i$ to row $j$, then $\det$ does not change,
> - $\det I_{n\times n}=1$.

To claim that this is a definition, we need to check that $\det$ is well-defined, meaning that it exists and it is unique.