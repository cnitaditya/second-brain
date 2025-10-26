> [!definition]
> Suppose $m$ and $n$ are positive integers. An $m$-by-$n$ *matrix* $A$ is a rectangular array of elements of $\mathbf{F}$ with $m$ rows and $n$ columns: $$A = \begin{pmatrix} A_{1,1} & \dots & A_{1,n} \\ \vdots  & \ddots  & \vdots \\ A_{m,1} & \dots & A_{m,n} \end{pmatrix}\,.$$ The notation $A_{j,k}$ denotes the entry in row $j$ and column $k$ of $A$.

> [!example]
> Suppose $A=\begin{pmatrix}1 & 2 \\ 3  & 5\end{pmatrix}$. Then, $A_{2,2}=5$ and $A_{1,2}=2$. When dealing with matrices, the first index refers to the row and the second to the column.

The *linear map lemma* ([[Linear Maps]]) implies that for $T \in\mathcal L(V,W)$, if $v_{1},\,\dots,\,v_{n}$ is a basis of $V$, then specifying the values of $Tv_{1},\,\dots,\,Tv_{n}$ uniquely defines the mapping. The *matrix of a linear map* provides an efficient way of recording the values of the $Tv_{k}$'s in terms of a basis in $W$.

> [!definition]
> Suppose $T \in\mathcal L(V,W)$ and $v_{1},\,\dots,\,v_{n}$ is a basis of $V$ and $w_{1},\,\dots,\,w_{m}$ is a basis of $W$. The matrix of $T$ with respect to these [[Bases]] is the $m$-by-$n$ matrix $\mathcal M(T)$ whose entries $A_{j,k}$ are defined by $$Tv_{k}=A_{1,k}w_{1}+\dots+A_{m,k}w_{m}\,.$$ If the bases are not clear from context, then the notation $\mathcal M(T(v_{1},\,\dots,\,v_{n}),(w_{1},\,\dots,\,w_{m}))$ is used.

The matrix $\mathcal M(T)$ of a linear map $T \in\mathcal L (V,W)$ depends on the basis $v_{1},\,\dots,\,v_{n}$ of $V$ and the basis $w_{1},\,\dots,\,w_{m}$ of $W$, as well as on $T$. However, the bases should be clear from the context, and thus they are often not included in the notion.

To remember how $\mathcal M(T)$ is constructed from $T$, you may think of the $k^\text{th}$ column as the expansion of  $Tv_{k}$ in $w_{1},\,\dots,\,w_{m}$. Another helpful technique is to write across the top of the matrix the basis vectors $v_{1},\,\dots,\,v_{n}$ for the domain and along the left the basis vectors $w_{1},\,\dots,\,w_{m}$ for the codomain.

> [!example]
> Suppose $T \in \mathcal L(\mathbf{F}^2,\mathbf{F}^3)$ is defined by $$T(x,y)=(x+3y,2x+5y,7x+9y)\,.$$ To construct $\mathcal M(T)$, we need only to find the transformed basis. That is, $T(1,0)=(1,2,7)$ and $T(0,1)=(3,5,9)$. So the matrix $\mathcal M(T)$ can be constructed with respect to the standard basis as $$\mathcal M(T)=\begin{pmatrix} 1 & 3 \\ 2 & 5 \\ 7 & 9 \end{pmatrix}\,.$$
> 
> ---
> 
> Suppose $D \in \mathcal L(\mathcal P_{3}(\mathbf{R}),\mathcal P_{2}(\mathbf{R}))$ is the differentiation map defined by $Dp=p'$. Then, we look at each of the basis vectors $1,\,x,\,x^2,\,x^3$ under $T$. $$\mathcal M(D)= \begin{pmatrix} 0 & 1 & 0 & 0\\ 0 & 0 & 2 & 0\\ 0 & 0 & 0 & 3\\ \end{pmatrix}\,.$$
> 

## Addition and Scalar Multiplication of Matrices

> [!question]
> Is the matrix of the sum of two linear maps equal to the sum of their matrices? 

Right now this question does not make sense because we have not defined the sum of matrices. Fortunately, the natural definition of summing matrices has the right properties.

> [!definition]
> The *sum of two matrices of the same size* is the matrix obtained by adding corresponding entries in the matrices.

In the next result, the assumption is that the same bases are used for all three linear maps $S+T$, $S$, and $T$.

> [!theorem]
> Suppose $S,T \in\mathcal L(V,W)$. Then $\mathcal M(S+T)=\mathcal M(S)+\mathcal M(T)$.

> [!proof]+
> Suppose $S,T \in\mathcal L(V,W)$. Let $v_{1},\,\dots,\,v_{n}$ be a basis of $V$ and $w_{1},\,\dots,\,w_{m}$ a basis of $W$. Suppose $S$ takes each basis vector $v_{k}$ of $V$ to $Sv_{k}=\sum_{i=1}^{m} A_{i,k}w_{i}$ and $T$ takes each one to $Tv_{k}=\sum_{i=1}^{m} B_{i,k}w_{i}$. Then, we have $(S+T)v_{k}=\sum_{j=1}^{m} (A_{j,k}+B_{j,k})w_{j}$. Hence, $$\mathcal M(S+T)= \begin{pmatrix} A_{1,1}+B_{1,1} & \dots & A_{1,n}+B_{1,n} \\ \vdots  &   & \vdots \\ A_{m,1}+B_{m,1} & \dots & A_{m,n}+B_{m,n} \end{pmatrix}=\mathcal M(S)+\mathcal M(T)\,,$$ as desired. QED.

As we continue forward, the next question should not be surprising.

> [!question]
> Is the matrix of a scalar times a linear map equal to the scalar times the matrix of the linear map?

Fortunately, the natural definition again has the right properties.

> [!definition]
> The product of a scalar times a matrix is the matrix obtained by multiplying each entry in the matrix by the scalar.

> [!theorem]
> Suppose $\lambda \in \mathbf{F}$ and $T \in\mathcal L(V,W)$. Then $\mathcal M(\lambda T)=\lambda \mathcal M(T)$.

> [!proof]+
> Let $\lambda \in \mathbf{F}$ and $T \in\mathcal L(V,W)$. Also let $v_{1},\,\dots,\,v_{n}$ be a basis of $V$ and $w_{1},\,\dots,\,w_{m}$ a basis of $W$. Furthermore, suppose that for each $k\in \{ 1,\,\dots,\,n \}$, $Tv_{k}=\sum_{i=1}^{m}A_{i,k}w_{i}$.
> 
> By definition $\lambda T$ will take each basis vector to $\lambda Tv_{k}=\sum_{i=1}^{m}\lambda A_{i,k}w_{i}$. Therefore, $\mathcal M(\lambda T)=\lambda \mathcal M(T)$, as desired. QED.

Because addition and scalar multiplication have now been defined, it should make sense that a vector space is about to appear. First we introduce a bit of notation and then we find the dimension of this new space.

> [!definition] Notation
> For $m$ and $n$ positive integers, the set of all $m$-by-$n$ matrices with entries in $\mathbf{F}$ is denoted by $\mathbf{F}^{m,n}$.

> [!theorem]
> Suppose $m$ and $n$ are positive integers. With addition and scalar multiplication defined as above, $\mathbf{F}^{m,n}$ is a vector space of dimension $mn$.

> [!proof]
> Let $m$ and $n$ be positive integers. I will not do the tedious vector space proof. It is clear that the $m$-by-$n$ matrices that have $0$ in all entries except for a $1$ in one form a basis. There $mn$ such matrices. QED.

## Matrix Multiplication
Matrix multiplication is a lot less intuitive. This is because we design the operation such that $\mathcal M(ST)=\mathcal M(S)\mathcal M(T)$. 

Suppose $U$, $V$, and $W$ are finite-dimensional vector spaces with basis $v_{1},\,\dots,\,v_{n}$, $w_{1},\,\dots,\,w_{n}$, and $u_{1},\,\dots,\,u_{p}$, respectively. Let $T \in \mathcal L(U,V)$ and $S \in \mathcal L(V,W)$. As we know, the composition is a linear map $ST \in\mathcal L(U,W)$. Suppose $\mathcal M(S)=A$ and $\mathcal M(T)=B$.
$$
\begin{align*}
(ST)u_{k} & = S(Tu_{k}) \\
& = S\left( \sum_{r=1}^{n} B_{r,k}v_{r} \right) \\
& = \sum_{r=1}^{n} B_{r,k}Sv_{r} \\
& = \sum_{r=1}^{n} B_{r,k} \left( \sum_{j=1}^{m}A_{j,r}w_{j} \right) \\
& = \sum_{j=1}^{m} \left( \sum_{r=1}^{n} A_{j,r}B_{r,k} \right)w_{j} 
\end{align*}
$$
The above calculation shows that for the desired property to hold, $\mathcal M(ST)$ must be the $m$-by-$p$ matrix whose entry in row $j$, column $k$, equals
$$
\sum_{r=1}^{n} A_{j,r}B_{r,k}\,.
$$
> [!definition]
> Suppose $A$ is an $m$-by-$n$ matrix and $B$ is an $n$-by-$p$ matrix. Then $AB$ is defined to be the $m$-by-$p$ matrix whose entry in row $j$, column $k$, equals $$\sum_{r=1}^{n} A_{j,r}B_{r,k}\,.$$ Thus the entry $(AB)_{j,k}$ is computed by taking row $j$ of $A$ and column $k$ of $B$, multiplying together corresponding entries, and then summing.

Although matrix multiplication is taught in high school, this is the motivation behind the contrived process. Some properties of matrix multiplication is that it is distributive and associative; however, it is not commutative.

> [!important] Notation
> Suppose $A$ is an $m$-by-$n$ matrix.
> - If $1\leq j\leq m$, then $Aj,.$ denotes the $1$-by-$n$ matrix consisting of row $j$ of $A$.
> - If $1\leq k\leq n$, then $A.,n$ denotes the $1$-by-$m$ matrix consisting of column $k$ of $A$.

Thinking in terms of sums gets very messy and complicated, the next theorem shows that the entry in row $j$, column $k$ of $AB$ equals (row $j$ of $A$) times (column $k$ of $B$).

> [!theorem]
> Suppose $A$ is an $m$-by-$n$ matrix and $B$ is an $n$-by-$p$ matrix. Then $$(AB)_{j,k}=A_{j,.}B_{.,k}$$ if $1\leq j\leq m$ and $1\leq k\leq p$.

> [!proof]+
> Let $A$ be defined as above and suppose $1\leq j\leq m$ and $1\leq k\leq p$. Then, $$A_{j,.}B_{.,k} = \sum_{i=1}^{n} A_{j,i}B_{i,k}\,,$$ as desired. QED.

The next result gives yet another interpretation to matrix multiplication. Again, we now understand *why* multiplication is defined this way and now we aim to make it easier for us to actually perform it!

> [!theorem]
> Suppose $C$ is an $m$-by-$c$ matrix and $R$ is $c$-by-$n$ matrix.
> - If $k \in \{1,\,\dots,\, n\}$, then column $k$ of $CR$ is a linear combination of the columns of $C$, with the coefficients of this linear combination coming from column $k$ of $R$.

> [!proof]
> Suppose $C$ is an $m$-by-$c$ matrix and $R$ is $c$-by-$n$ matrix. Let $k \in \{ 1,\,\dots,\,n \}$. 