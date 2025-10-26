When dealing with with vector spaces ([[Vector Space]]), we are only concerned with *subspaces* ([[Subspace]]), as opposed to arbitrary subsets. The union of subspaces, is rarely a subspace, which is why we define a *sum*.

> [!definition]
> Suppose $V_{1},\,\dots,\,V_{m}$ are subspaces of $V$. The *sum* of $V_{1},\,\dots,\,V_{m}$, denoted by $V_{1}+\dots+V_{m}$, is the set of all possible sums of elements of $V_{1},\,\dots,\,V_{m}$. More precisely, $$V_{1}+\dots+V_{m}=\{ v_{1}+\dots+v_{m} : v_{1}\in V_{1},\,\dots,\,v_{m}\in V\}\,.$$

The next result states that the sum of subspaces is a subspace, and is in fact the smallest subspace containing all the summands.

> [!theorem]
> Suppose $V_{1},\,\dots,\,V_{m}$ are subspaces of $V$. Then $V_{1}+\dots+V_{m}$ is the smallest subspace of $V$ containing $V_{1},\,\dots,\,V_{m}$.

> [!proof]+
> Let $V_{1},\,\dots,\,V_{m}$ be subspaces of $V$. Since $0\in V_{1},\,\dots,\,0\in V_{m}$, then clearly $0\in V_{1}+\dots+V_{m}$. Hence, the *additive identity is preserved*.
> 
> Let $x,y\in V_{1}+\dots+V_{m}$. By definition, there exists $x_{1}\in V_{1},\,\dots,\,x_{m}\in V_{m}$ and $y_{1}\in V_{1},\,\dots,\,y_{m}\in V_{m}$ such that $x=x_{1}+\dots+x_{m}$ and $y=y_{1}+\dots+y_{m}$. Consequently, $x+y=(x_{1}+y_{1})+\dots+(x_{m}+y_{m})\in V_{1}+\dots+V_{m}$ because $(x_{1}+y_{1})\in V_{1},\,\dots,\,(x_{m}+y_{m})\in V_{m}$. Hence, the sum is *closed under addition*.
> 
> Let $\lambda\in \mathbf{F}$. Consequently, $\lambda x = \lambda x_{1}+\dots+\lambda x_{m}\in V_{1}+\dots+V_{m}$ because $\lambda x_{1}\in V_{1},\,\dots,\,\lambda x_{m}\in V_{m}$. Hence, the sum is *closed under scalar multiplication*. Therefore, $V_{1}+\dots+V_{m}$ is a subspace of $V$.
> 
> Clearly, $V_{1},\,\dots,\,V_{m}$ are contained in $V_{1}+\dots+V_{m}$. Conversely, any subspace that contains $V_{1},\,\dots,\,V_{m}$ must also contain $V_{1}+\dots+V_{m}$ because of closure. So $V_{1}+\dots+V_{m}$ is the smallest possible subspace containing $V_{1},\,\dots,\,V_{m}$.

Note however, that the representation of a vector need not be unique. To ensure that our vector remain uniquely represented in this sum, we need to enforce further conditions, constructing a [[Direct Sums]].

