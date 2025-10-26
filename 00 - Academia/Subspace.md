> [!definition]
> A subset $U$ of $V$ is called a *subspace* of $V$ if $U$ is also a [[Vector Space]] with the same additive identity, addition, and scalar multiplication as on $V$.

The next result is the easiest way to check whether a a subset of a vector space is a subspace.

> [!theorem]
> A subset $U$ of $V$, is a subspace of $V$ if and only if $U$ satisfies the following three conditions:
> - *Additive identity*: $$0\in U$$
> - *Closed under addition*: $$u,w\in U\implies u+w\in U$$
> - *Closed under scalar multiplication*: $$a\in \mathbf{F},\,u\in U\implies au\in U$$

> [!proof]+
> $\boxed{\implies}$ If $U$ is a subspace of $V$, then by definition, the above properties are to hold.
> 
> $\boxed{\impliedby}$ Conversely, suppose $U$ is a subset of $V$ such that the above three properties hold. The first condition ensures the *additive identity* is preserved while the second and third ensure *closure*. Since addition and multiplication is defined the same way as on $V$, we can rest assured that the *associativity*, *commutativity*, and the *distributive properties* are preserved.
> 
> Thus, it remains to find an *additive inverse* for any element $u\in U$. So let $u\in U$. Because the subset is closed under addition, we know $-u\in U$. Hence, $U$ is a subspace of $V$.

Notice that *the role of a subspace in linear algebra is analogous to that of a subset in set theory*. The only reason we went through the hassle of a constructing a new definition is because we need to preserve *closure*, otherwise, we cant perform *linear algebra*! Actually, we can further press this analogy, constructing [[Sums of Subspaces]] (*analogous to unions*) and [[Direct Sums]] (*analogous to unions of disjoint sets*).
