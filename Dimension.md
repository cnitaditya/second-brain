We are tempted to define the *dimension* of a vector space as the length of a basis. However, a finite-dimensional [[Vector Space]] in general has many different [[Bases]], and our attempted definition makes sense only if all bases in a given vector space have the same length. Fortunately, that turns out to be the case, as we now show.

> [!theorem]
> Any two bases of a finite-dimensional vector space have the same length.

> [!proof]
> Let $V$ be a finite-dimensional vector space. Suppose $a_{1},\,\dots,\,a_{m}$ and $b_{1},\,\dots,\,b_{n}$ are two bases of $V$. Since, by definition, they are both linearly independent and span $V$, their lengths cannot exceed one another. Hence, $m=n$. QED.

Now that we know bases of a finite-dimensional vector spaces have equal length, we can formally define the dimension of such spaces.

> [!definition]
> The *dimension* of a finite-dimensional vector space is the length of any basis of the vector space. We denote the dimension of a vector space $V$ by $\text{dim }V$.

> [!example]
> - $\text{dim } \mathbf{F}^n=n$ because the standard basis of $\mathbf{F}^n$ has length $n$.
> - $\text{dim }\mathcal P_{m}(\mathbf{F})=m+1$ because the standard basis $1,\,z,\,\dots,\,z^m$ of $\mathcal P_{m}(\mathbf{F})$ has length $m+1$.
> - If $U=\{ (x,x,y)\in \mathbf{F}^3 : x,y\in \mathbf{F} \}$, then $\text{dim }U=2$ because $(1,\,1,\,0),\,(0,\,0,\,1)$ is a basis of $U$.

Since subspace of a finite-dimensional vector space is finite-dimensional, it also has a dimension. The next result gives the expected inequality about the dimension of a subspace.

> [!theorem]
> If $V$ is finite-dimensional and $U$ is a subspace of $V$, then $\text{dim } U \leq  \text{dim } V$.

> [!proof]
> Let $U$ be a subspace of a finite dimensional vector space $V$. We know there exists a bases $u_{1},\,\dots,\,u_{n}$ and $v_{1},\,\dots,\,v_{n}$. But since $u_{1},\,\dots,\,u_{n}$ is a linearly independent list in $V$, it can be no longer than the spanning list $v_{1},\,\dots,\,v_{n}$. Hence $\text{dim }U\leq \text{dim }V$. QED.

The next two results show that if the list in question has the right length, then we only need to check that it satisfies one of the two required properties. First we prove that every linearly independent list of the right length is a basis.

> [!theorem]
> Suppose $V$ is finite-dimensional. Then every linearly independent list in $V$ that also has length equal to $\text{dim }V$ is a basis.

> [!proof]
> Let $V$ have dimension $m$. Let $v_{1},\,\dots,\,v_{m}$ be a linearly independent list in $V$. We can extend this linearly independent list to also span $V$, however, in this case the extension is the trivial one.
> 
> Suppose, for the sake of contradiction, there was an addition to the list, then we would have a basis of length more than $\text{dim } V$. QED.
> 

Now we prove that any spanning list that has length equal to the dimension is a basis.

> [!theorem]
> Suppose $V$ is finite-dimensional. Then every spanning list of vectors in $V$ of length $\text{dim }V$ is a basis of $V$.

> [!proof]
> Let $V$ have dimension $m$. Let $v_{1},\,\dots,\,v_{m}$ be a spanning list in $V$. Then, we can reduce this list to a basis. However, the reduction in this case would be the trivial one; namely, one where the list does not change.
> 
> Suppose, for the sake of contradiction, we were to remove a vector from the list, then we would have a basis of length less than $m$. QED.


The next result is a useful consequence of the former theorem.

> [!theorem]
> Suppose that $V$ is finite-dimensional and $U$ is a subspace of $V$ such that $\text{dim }U=\text{dim }V$. Then $U=V$.

> [!proof]
> Suppose that $V$ is finite-dimensional and $U$ is a subspace of $V$ such that $\text{dim }U=\text{dim }V$. Let $u_{1},\,\dots,\,u_{n}$ be a basis of $U$. But since $u_{1},\,\dots,\,u_{n}$ is a linearly independent list of the right length in $V$, $u_{1},\,\dots,\,u_{n}$ is also a basis of $V$. Hence, $V=\text{span }(u_{1},\,\dots,\,u_{n})=U$. QED.
> 

> [!theorem]
> If $U$ and $W$ are subspaces of a finite-dimensional vector space $V$, then $$\text{dim }(U+W)=\text{dim }U+\text{dim }W-\text{dim }(U\cap W)\,.$$

> [!proof]
> Let $U$ and $W$ be subspaces of a finite-dimensional vector space $V$. Since subspaces of $V$ are finite-dimensional, we can construct a basis for each necessary subspace. So let
> 
> - $v_{1},\,\dots,\,v_{l}$ be a basis of $U\cap W$,
> - $v_{1},\,\dots,\,v_{l},\,u_{1},\,\dots,\,u_{n}$ be a basis of $U$,
> - $v_{1},\,\dots,\,v_{l},\,w_{1},\,\dots,\,w_{m}$ be a basis of $W$.
>   
> Consequently, $\operatorname{dim} U=l+n$, $\operatorname{dim} W=l+m$, and $\operatorname{dim} (U\cap W)=l$. To prove the theorem, it suffices to show $$B:=v_{1},\,\dots,\,v_{l},\,u_{1},\,\dots,\,u_{n},\,w_{1},\,\dots,\,w_{m}$$ is a basis of $U+W$. To be a basis, $B$ must span $U+W$ and be linearly independent.
> 
> Let $v\in U+W$. Subsequently, there exists $u\in U$ and $w\in W$ such that $v=u+w$. And since $u\in\operatorname{span}\, (v_{1},\,\dots,\,v_{l},\,u_{1},\,\dots,\,u_{n})$ and $w\in\operatorname{span}\, (v_{1},\,\dots,\,v_{l},\,w_{1},\,\dots,\,w_{m})$, we know $v\in\operatorname{span}\,B$. Therefore, $B$ spans $U+W$.
> 
> Let $a_{1},\,\dots,\,a_{l},\,b_{1},\,\dots,\,b_{n},\,c_{1},\,\dots,\,c_{m}\in \mathbf{F}$ such that $$a_{1}v_{1}+\dots+a_{l}v_{l}+b_{1}u_{1}+\dots+b_{n}u_{n}+c_{1}w_{1}+\dots c_{m}w_{m}=0\,.$$ We can rearrange the above equation to read $$-(c_{1}w_{1}+\dots +c_{m}w_{m}) =b_{1}u_{1}+\dots+b_{n}u_{n}+a_{1}v_{1}+\dots+a_{l}v_{l}\,,$$ where the left hand side is some vector in $U$. But it is evidently also in $W$, hence $(c_{1}w_{1}+\dots+c_{m}w_{m})\in U\cap W$. This means there exists scalars $d_{1},\,\dots,\,d_{l}\in \mathbf{F}$ such that $$c_{1}w_{1}+\dots +c_{m}w_{m}=d_{1}v_{1}+\dots+d_{l}v_{l}\,.$$ But $v_{1},\,\dots,\,v_{l},\,w_{1},\,\dots,\,w_{m}$ is linearly independent so the latter equation implies all $c$'s and $d$'s are zero. Subsequently, the former equation implies all $a$'s and $b$'s are also zero. So $B$ is linearly independent and therefore a basis of $U+W$. QED.





