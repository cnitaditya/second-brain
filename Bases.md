> [!definition]
> A *basis* of $V$ is a list of vectors in $V$ that is linearly independent and spans $V$

If a list of vectors is linearly independent ([[Linear Independence]]), then every vector in its [[Span]] has a unique representation. If it also spans $V$, then every vector in the [[Vector Space]] can be written as a unique linear combination ([[Linear Combinations]]).

> [!theorem]
> A list $v_{1},\,\dots,\,v_{n}$ of vectors in $V$ is a basis of $V$ if and only if every $v\in V$ can be written uniquely in the form $$v=a_{1}v_{1}+\dots+a_{n}v_{n}\,,$$ where $a_{1},\,\dots,\,a_{n}\in \mathbf{F}$.

> [!proof]+
> Let $v_{1},\,\dots,\,v_{n}$ be a list of vectors in $V$ and $v\in V$.
> 
> $\boxed{\implies}$ Suppose $v_{1},\,\dots,\,v_{n}$ is a *basis*. We know there exists a set of scalars $a_{1},\,\dots,\,a_{n}\in \mathbf{F}$ such that $v=a_{1}v_{1}+\dots+a_{n}v_{n}$. Now suppose there was another set of scalars $c_{1},\,\dots,\,c_{n}\in \mathbf{F}$ that satisfies $v=c_{1}v_{1}+\dots+c_{n}v_{n}$. Consequently, $$0=(a_{1}-c_{1})v_{1}+\dots+(a_{n}-c_{n})v_{n}\,.$$ But since our basis is linearly independent, we have $a_{1}=c_{1},\,\dots,\,a_{n}=c_{k}$.
> 
> $\boxed{\impliedby}$ Suppose every $v$ can be written uniquely in the form $$v=a_{1}v_{1}+\dots+a_{n}v_{n}\,,$$ where $a_{1},\,\dots,\,a_{n}\in \mathbf{F}$ . This implies that the list spans $V$. Additionally, since $0\in V$, we know it can also be written uniquely in the above form with $a_{1}=\dots=a_{n}=0$. Therefore, the list is linearly independent. Hence, our list $v_{1},\,\dots,\,v_{n}$ forms a *basis*. QED.

Below are some examples of what lists do and don't classify as a basis.

> [!example]
> - The list $(1, 0, \dots, 0),\, (0, 1, 0, \dots, 0),\, \dots,\, (0, \dots, 0, 1)$ is a basis of $\mathbf{F}^n$ and is called the standard basis.
> - The list $(1,\,2),\,(3,\,5)$ is a basis of $\mathbf{F}^{2}$.
> - The list $(1,2,-4),\,(7,-5,6)$ is linearly independent in $\mathbf{F}^3$ but is not a basis of $\mathbf{F}^3$ because it does not span it.
> - The list $(1,2),\,(3,5),\,(4,13)$ is not a basis of $\mathbf{F}^2$.
> - The list $(1,1,0),\,(0,0,1)$ is a basis of $\{ (x,\,x,\,y)\in \mathbf{F}^3 : x,y\in \mathbf{F} \}$.
> - The list $(1,-1,0),\,(1,0,-1)$ is a basis of $\{ (x,\,x,\,y)\in \mathbf{F}^3 : x+y+z=0 \}$.

So now that we know *what a basis is*, we shall now see when we can construct and work with them. Since all finite dimensional vector spaces have spanning lists, if we can construct a basis from that list, every finite dimensional space would also carry a basis. The next theorem allows us to *reduce* any spanning list to form a *basis*.

> [!theorem]
> Every *spanning list* contains a *basis*.

> [!proof]+
> Suppose $v_{1},\,\dots,\,v_{n}$ spans $V$. We want to construct a basis from these vectors. Let $B$ be the above spanning list.
> 
> ***Step 1:*** If $v_{1}=0$, then delete $v_{1}$ from $B$. If $v\neq 0$, then leave $B$ unchanged.
> 
> ***Step $k$:*** If $v_{k}\in \text{span }(v_{1},\,\dots,\,v_{k-1})$, then remove $v_{k}$ from $B$.  If $v_{k}\not\in \text{span }(v_{1},\,\dots,\,v_{k-1})$, then leave $B$ unchanged.
> 
> Once done, $B$ becomes a linearly independent list that still spans $V$. QED.

Hence, every finite-dimensional vector space guarantees the existence of a basis. Our next result is in some sense a dual to the above result. The above result made a spanning list linearly independent by *removing* vectors from it whereas the next one will make any linearly independent list a spanning one by *adjoining* vectors.

> [!theorem]
> Every linearly independent list of vectors in a finite-dimensional vector space can be extended to a basis of the vector space.

> [!proof]+
> Suppose $v_{1},\,\dots,\,v_{n}$ is a linearly independent list of vectors in $V$. Our goal is to adjoin vectors until it spans $V$ while remaining linearly independent. Let $B$ denote our linearly independent list.
> 
> ***Step 1:*** If $\text{span }(B) = V$, then we are done. If $\text{span }(B)\neq V$, then append a vector $w_{1}\in V$ such that $w_{1}\not\in \text{span }(B)$.
> 
> ***Step $k$:*** If $\text{span }(B) = V$, then we are done. If $\text{span }(B)\neq V$, then append a vector $w_{k}\in V$ such that $w_{k}\not\in \text{span }(B)$.
> 
> Since the length of a linearly independent list cannot exceed that of a spanning one, we know this process must terminate and form a basis of $V$. QED.

As an application of the result above, we now show that every subspace of a finite-dimensional vector space can be paired with another subspace to form a direct sum of the whole space.

> [!theorem]
> Suppose $V$ is finite-dimensional and $U$ is a subspace of $V$. Then there is a subspace $W$ of $V$ such that $V=U \oplus W$.

> [!proof]+
> Let $U$ a subspace of a finite-dimensional vector space $V$. Since $U$ is a finite-dimensional vector space, there must exist some basis $u_{1},\,\dots,\,u_{m}$. But this is just a linearly independent list in $V$ that can be made a basis by appending a list of vectors $w_{1},\,\dots,\,w_{k}$. Let $W=\text{span }(w_{1},\,\dots,\,w_{k})$. By construction, $w_{1},\,\dots,\,w_{k}$ is a basis of $W$. I want to show $V=U \oplus W$.
> 
> To show the sum is direct, it suffices to show $U\cap W=\{ 0 \}$.
> - $\boxed{\subseteq}$ Let $v\in U\cap W$.  Then there exists a set of scalars $a_{1},\,\dots,\,a_{m},b_{1},\,\dots,\,b_{k}\in \mathbf{F}$ such that $$v=a_{1}u_{1}+\dots+a_{m}u_{m}=b_{1}w_{1}+\dots+b_{k}w_{k}\,.$$ But since $v\in V$, we know $$0=a_{1}u_{1}+\dots+a_{m}u_{m}-b_{1}w_{1}-\dots-b_{k}w_{k}$$ implies $a_{1}=\dots=a_{m}=b_{1}=\dots=b_{k}=0$. Hence $v=0$.
> - $\boxed{\supseteq}$ Clear.
> 
> Now we show $V=U\oplus W$.
> - $\boxed{\subseteq}$ Let $v\in V$. Since $u_{1},\,\dots,\,u_{m},w_{1},\,\dots,\,w_{k}$ is a basis of $V$, we know there exists a set of scalars $a_{1},\,\dots,\,a_{m},b_{1},\,\dots,\,b_{k}\in \mathbf{F}$ such that $$v=a_{1}u_{1}+\dots+a_{m}u_{m}+b_{1}w_{1}+\dots+b_{k}w_{k}\,.$$ $v$ Thus $v$ can be written as a sum of two vectors $u\in U$ and $w\in W$. Hence, $v\in U\oplus W$.
> - $\boxed{\supseteq}$ Clear. QED.

