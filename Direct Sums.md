> [!definition]
> Suppose $V_{1},\,\dots,\,V_{m}$ are subspaces of $V$.
> - The sum $V_{1}+\dots+V_{m}$ is called a *direct sum* if each element of $V_{1}+\dots+V_{m}$ can be written in only one way as a sum $v_{1}+\dots+v_{k}$, where each $v_{k}\in V_{k}$.
> - If $V_{1}+\dots+V_{m}$ is a direct sum, then we write $V_{1}\oplus\dots \oplus V_{m}$.

The definition of direct sums requires every vector in the sum have a unique representation as an appropriate sum. The next result shows that we only need to consider whether $0$ can be uniquely represented.

> [!theorem]
> Suppose $V_{1},\,\dots,\,V_{m}$ are subspaces of $V$. Then $V_{1}+\dots+V_{m}$ is a direct sum if and only if the only way to write $0$ as a sum $v_{1}+\dots+v_{m}$ is by taking each $v_{k}\in V_{k}$ equal to $0$.

> [!proof]+
> Let $V_{1},\,\dots,\,V_{m}$ are subspaces of $V$.
> 
> $\boxed{\implies}$ Suppose $V_{1}+\dots+V_{m}$ is a direct sum. Consequently, by definition of the direct sum $0$ can only be written in one way. That way is $0+\dots+0$.
> 
> $\boxed{\impliedby}$ Suppose the only way to write $0\in V_{1}+\dots+V_{m}$ as a sum $v_{1}+\dots+v_{m}$ is by taking each $v_{k}\in V_{k}$ equal to $0$. Let $(a_{1}+\dots+a_{m}),\, (b_{1}+\dots+b_{m})\in V_{1}+\dots V_{m}$. Suppose $(a_{1}+\dots+a_{m}) = (b_{1}+\dots+b_{m})$. I want to show that $a_{1}=b_{1},\,\dots,\,a_{m}=b_{m}$.
> 
> Consequently, $(a_{1}+\dots+a_{m}) - (b_{1}+\dots+b_{m}) = (a_{1}-b_{1})+\dots+(a_{m}-b_{m}) = 0$. This implies that $(a_{1}-b_{1})=0,\,\dots,\, (a_{m}-b_{m})=0$ because of our hypothesis. Hence, we obtain the desired result $$a_{1}=b_{1},\,\dots,\,a_{m}=b_{m}\,.$$

Notice that now we need *only* to prove that $0$ has a unique representation, in order for a sum to qualify as a direct sum! However, in the case of two subspaces, we can cast this condition into an even easier "litmus test."

> [!theorem]
> Suppose $U$ and $W$ are subspaces of $V$. Then, $$U+W \text{ is a direct sum } \iff U \cap W=\{ 0 \}\,.$$

> [!proof]+
> Let $U$ and $W$ subspaces of $V$.
> 
> $\boxed{\implies}$ Suppose $U+W$ is a direct sum. I want to show $U\cap W=\{ 0 \}$.
> - $\boxed{\subseteq}$ Let $v\in U\cap W$. Suppose for the sake of contradiction, $v\not=0$, then we could write $v=u$ for some $u\in U$ *and* $v=w$ for some $w\in W$. This means that $v=u+0\in U\oplus W$ *and* $v=0+w\in U\oplus W$, which is a contradiction.
> 
> - $\boxed{\supseteq}$ Let $v=0$. By definition, every subspace of $V$ must contain $v$. Hence, $0\in U$ and $0\in W$. Namely, $0\in U\cap W$.
> 
> $\boxed{\impliedby}$ Suppose $U\cap W=\{ 0 \}$. I want to show $U+W$ is a direct sum. Let $u\in U$ and $w\in W$ such that $u+w=0$. For such a pair to exist, it is required that $u,w\in U\cap W$. Hence, $u=0$ and $w=0$ which, by the previous theorem, shows that $U+W$ is a direct sum.






