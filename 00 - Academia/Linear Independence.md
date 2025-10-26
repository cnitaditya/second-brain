> ***Exercises:*** [[LADR; Exercise 2A]]

Suppose $v_{1},\,\dots,\,v_{m}\in V$ and $v\in \text{span }(v_{1},\,\dots,\,v_{m})$. By the definition of [[Span]], there exists $a_{1},\,\dots,\,a_{m}\in \mathbf{F}$ such that $$v=a_{1}v_{1}+\dots+a_{m}v_{m}\,.$$
> [!question]
> *Is this representation unique?*

Suppose $c_{1},\,\dots,\,c_{m}$ is another set of scalars such that $v=c_{1}v_{1}+\dots+c_{m}v_{m}$. Consequently, subtracting the last two equations, we have
$$
0=(a_{1}-c_{1})v_{1}+\dots+(a_{m}-c_{m})v_{m}\,.
$$
Thus we have written $0$ as a linear combination of $(v_{1},\,\dots,\,v_{m})$. If the only way to do this is by using $0$ for all the scalars in the *linear combination* ([[Linear Combinations]]), then each $a_{k}-c_{k}=0$. Therefore, the choice of scalars is *always unique*.

> [!definition]
> A list of vectors $v_{1},\,\dots,\,v_{m}$ in $V$ is called *linearly independent* if the only choice of $a_{1},\,\dots,\,a_{m}\in \mathbf{F}$ that makes $$a_{1}v_{1}+\dots+a_{m}v_{m}=0$$ is $a_{1}=\dots=a_{m}=0$. The empty list $(\,)$ is also defined to be *linearly independent*.

In the context of proofs, I find the above definition wordy and hard to work with. Instead, I simply like to show $$a_{1}v_{1}+\dots+a_{m}v_{m}=0\implies a_{1}=\dots=a_{m}=0\,.$$

> [!example]
> - To see that the list $(1,0,0,0),\,(0,1,0,0),\,(0,0,1,0)$ is linearly independent in $\mathbf{F}^4$, suppose $a_{1}\,,a_{2}\,,a_{3}\in \mathbf{F}$ and $$a_{1}(1,0,0,0)+a_{2}(0,1,0,0)+a_{3}(0,0,1,0)=(0,0,0,0)\,.$$ Thus, $(a_{1},a_{2},a_{3},0)=(0,0,0,0)$. Namely, $a_{1}=a_{2}=a_{3}=0$.
> - Suppose $m$ is a non negative integer. To see that the list $1,\,z,\,\dots,\,z^m$ is linearly independent in $\mathcal P(\mathbf{F})$, suppose $a_{0},\,a_{1},\,\dots,\,a_{m}\in \mathbf{F}$ and $$a_{0}+a_{1}z+\dots+a_{m}z^m=0\,.$$ A result of  [[Polynomials]] guarantees that $a_{0}=a_{1}=\dots=a_{m}=0$, which means our list is linearly independent.
> - A list of length one in a [[Vector Space]] is linearly independent if and only if the vector in the list is *not* $0$.
> - A list of length two in a vector space is linearly independent if and only if neither of the vectors is a scalar multiple of one another.

It can be shown that any sub-list of a linearly independent list is also linearly independent.

> [!definition]
> A list of vectors $v_{1},\,\dots,\,v_{m}$ in $V$ is called *linearly dependent* if it is not linearly independent. 

> [!theorem]
> If some vector in a list can be written as a linear combination of the other vectors, then the list is linearly dependent.

> [!proof]+
> Suppose we have a list of vectors $v_{1},\,\dots,\,v_{m-1},\,v_{m}$ in $V$ such that some vector in that list can be written as a linear combination of the others. Without loss of generality, suppose that it is $v_{m}$. Consequently, there exists $a_{1},\dots,a_{m-1}\in \mathbf{F}$ such that $$a_{1}v_{1}+\dots+a_{m-1}v_{m-1}=v_{m}\,.$$ Then, we have $$a_{1}v_{1}+\dots+a_{m-1}v_{m-1}-v_{m}=0\,.$$ Namely, there exists $a_{1},\,\dots,\,a_{m}\in \mathbf{F}$ not all zero such that $a_{1}v_{1}+\dots+a_{m}v_{m}=0$. Hence, the list is linearly dependent. QED.

The next lemma is a terrific tool. It states that given a linearly dependent list of vectors, one of the vectors is in the span of the previous ones. Furthermore, we can throw out that vector without changing the span of the original list.

> [!theorem] Linear Dependence Lemma
> Suppose $v_{1},\,\dots,\,v_{m}$ is a linearly dependent list in $V$. Then there exists $k\in \{ 1,\,\dots,\,m \}$ such that $$v_{k}\in \text{span }(v_{1},\,\dots,\,v_{k-1})\,.$$ Furthermore, if $k$ satisfies the condition above and the $k^\text{th}$ term is removed from $v_{1},\,\dots,\,v_{m}$, then the span of the remaining list is unchanged.

> [!proof]+
> Let $v_{1},\,\dots,\,v_{m}$ a linearly dependent list in $V$. Then there exists $a_{1},\,\dots,\,a_{m}\in \mathbf{F}$, not all zero, such that $$a_{1}v_{1}+\dots+a_{m}v_{m}=0\,.$$ Let $k$ be the largest element of $\{ 1,\,\dots,\,m \}$ such that $a_{k}\neq 0$. Then, we can write the $k^\text{th}$ vector in that list, $v_{k}$, as $$v_{k}=-\frac{a_{1}}{a_{k}}v_{1}-\dots-\frac{a_{k-1}}{a_{k}}v_{k-1}\,.$$ Showing that $v_{k}\in \text{span }(v_{1},\,\dots,\,v_{k-1})$.
> 
> Now suppose $k$ is any element of $\{ 1,\,\dots,\,m \}$ such that $v_{k}\in \text{span }(v_{1},\,\dots,\,v_{k-1})$. Then there exists $b_{1},\,\dots,\,b_{k-1}\in \mathbf{F}$ such that $$v_{k}=b_{1}v_{1}+\dots+b_{k-1}v_{k-1}\,.$$ Suppose $u\in\text{span }(v_{1},\,\dots,\,v_{m})$. Then there exists $c_{1},\,\dots,\,c_{m}\in \mathbf{F}$ such that $$u=c_{1}v_{1}+\dots+c_{m}v_{m}\,.$$
> Clearly, $v_{k}\in \text{span }(v_{1},\,\dots,\,v_{m})$. I want to show that $u\in \text{span }(v_{1},\,\dots,\,v_{k-1})$. To show this, we can replace $v_{k}$ in the above equation by the $b_{1}v_{1}+\dots+b_{k-1}v_{k-1}$. QED.

Note that if $k=1$, then $v_{k}\in \text{span }(v_{1},\,\dots,\,v_{k-1})$ implies $v_{1}=0$, because $\text{span }(\,)=\{ 0 \}$. Now we turn to an example, namely, given a linearly dependent list, what is the smallest $k$ such that the linear dependence lemma holds.

> [!example]
> Consider the list  $$(1,2,3),\,(6,5,4),\,(15,16,17),\,(8,9,7)$$ 
> in $\mathbb{R}^3$. This list of length four is linearly dependent, as we will soon see. Thus the *Linear Dependence Lemma* implies that there exists $k \in {1, 2, 3, 4}$ such that the $k^\text{th}$ vector in this list is a linear combination of the previous vectors in the list. Let us see how to find the smallest value of $k$ that works.
> - Taking $k = 1$ in the Linear Dependence Lemma works if and only if the first vector in the list equals $0$. Because $(1, 2, 3) \neq 0$, we cannot take $k = 1$ for this list.
> - Taking $k = 2$ in the Linear Dependence Lemma works if and only if the second vector in the list is a scalar multiple of the first vector. It is not, so we cannot take $k=2$ for this list.
> - Taking $k = 3$ in the Linear Dependence Lemma works if and only if the third vector in the list is a linear combination of the first two vectors; turns out, it is.
>
>Thus, for the list in this example, taking $k = 3$ is the *smallest* value of $k$ that works in the Linear Dependence Lemma and we can remove it from the list without changing the span!

With the linear dependence lemma, we can now arrive at a key result.

> [!theorem]
> In a finite-dimension vector space, the length of every linearly independent list of vectors is less than or equal to the length of every spanning list of vectors.

> [!proof]+
> Suppose $u_{1},\,\dots,\,u_m$ is linearly independent in $V$ and $w_{1},\,\dots,\,w_{n}$ spans $V$. We want to show that $m\leq n$.
> 
> ***Step 1:*** Let $B$ denote the spanning list. Adjoining $u_{1}$ at the beginning of this list produces a linearly dependent list because $B$ spans $V$. Thus by the linear dependence lemma, one of the vectors can be removed without changing the span. Additionally, it has to be one of the $w$'s because $u_{1}\neq{0}$.
> 
> ***Step $k\in \{ 2,\,\dots m \}$:*** $u_{k}$ is always in the span of the modified $B$. And since $u_{1},\,\dots,\,u_{k}$ is linearly independent, we can use the linear dependence lemma to remove one of the $w$'s again and again.
> 
> After step $m$, we have added all the $u$'s and the process stops. At each step as we add a $u$ to $B$, the linear dependence lemma implies that there is some $w$ to remove. Thus $m\leq n$, as desired. QED.

Our intuition suggests that every [[Subspace]] of a finite dimensional vector space is also finite-dimensional, we now prove that this intuition is correct.

> [!theorem]
> Every subspace of a finite-dimensional subspace is finite-dimensional.

> [!proof]+
> Suppose $V$ is finite-dimensional and $U$ is a subspace of $V$. By definition, there exists a list of vectors that spans $V$.  We now need to construct a spanning list for $U$.
> 
> ***Step 1:*** If $U=\{ 0 \}$, then we are done. If not, then choose a non-zero vector $u_{1}\in U$.
> 
> ***Step $k$:*** If $U=\text{span }(u_{1},\,\dots,\,u_{k-1})$, then we are done. If $U\neq\text{span }(u_{1},\,\dots,\,u_{k-1})$, then choose a vector $u_{k}\in U$ such that $$u_{k}\not\in\text{span }(u_{1},\,\dots,\,u_{k-1})\,.$$
> Consequently, after each step, we have constructed a spanning list. Which, by the previous theorem, is guaranteed to be finite. QED.
> 





