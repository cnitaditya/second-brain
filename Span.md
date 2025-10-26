> ***Exercises:*** [[LADR; Exercise 2A]]

> [!definition]
> The set of all [[Linear Combinations]] of a list of vectors $v_{1},\,\dots,\,v_{m}$ in $V$ is called the *span* of $v_{1},\,\dots,\,v_{m}$, denoted by $\text{span }(v_{1},\,\dots,\,v_{m})$. That is, $$\text{span }(v_{1},\,\dots,\,v_{m})=\{ a_{1}v_{1}+\dots+a_{m}v_{m} : a_{1},\,\dots,\,a_{m}\in \mathbf{F}\}\,.$$ The span of the empty list $(\,)$ is defined to be $\{ 0 \}$.

Some mathematicians use the term *linear span*, which means the same as span.

> [!theorem]
> The span of a list of vectors in $V$ is the smallest [[Subspace]] of $V$ containing all vectors in the list.

> [!proof]+
> Let $v_{1},\,\dots,\,v_{m}\in V$. I first want show that $\text{span }(v_{1},\,\dots,\,v_{m})$ is a subspace of $V$.
> 
> Clearly, the additive identity $0\in \text{span }(v_{1},\,\dots,\,v_{m})$ because we can take $a_{1}=0,\,\dots,\,a_{m}=0$. Also, the space is closed because all linear combinations of the vectors in the list are in the span. Hence, $\text{span }(v_{1},\,\dots,\,v_{m})$ is a subspace of $V$.
> 
> To show it is the smallest subspace containing $v_{1},\,\dots,\,v_{m}$ we need to show that $v_{1},\,\dots,\,v_{m}\in \text{span }(v_{1},\,\dots,\,v_{m})$ and that any subspace of $V$ containing $v_{1},\,\dots,\,v_{m}$ also must contain $\text{span } (v_{1},\,\dots,\,v_{m})$.
> 
> 
> - Clearly, $v_{1},\,\dots,\,v_{m}\in \text{span }(v_{1},\,\dots,\,v_{m})$.
> - Let $V'$ be a subspace of $V$ such that $v_{1},\,\dots,\,v_{m}\in V'$. Consequently, because the subspace requires closure, it must also, by definition, contain all linear combinations of $v_{1},\,\dots,\,v_{m}$. Therefore, $\text{span }(v_{1},\,\dots,\,v_{m}) \subseteq V'$.
> 
> QED.

> [!definition]
> If $\text{span }(v_{1},\,\dots,\,v_{m})$ equals $V$. We say that the list $v_{1},\,\dots,\,v_{m}$ *spans* $V$.

Now we can make one of the key definitions in *linear algebra*.

> [!definition]
> A [[Vector Space]] is called *finite-dimensional* if some list of vectors in it *spans* the space.

