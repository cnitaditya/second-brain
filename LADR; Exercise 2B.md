> [!question] Exercise 1
> Find all vector spaces with exactly one basis.

> [!question] Exercise 2
> Verify all the following assertions:
> - The list $(1, 0, \dots, 0),\, (0, 1, 0, \dots, 0),\, \dots,\, (0, \dots, 0, 1)$ is a basis of $\mathbf{F}^n$ and is called the standard basis.
> - The list $(1,\,2),\,(3,\,5)$ is a basis of $\mathbf{F}^{2}$.
> - The list $(1,2,-4),\,(7,-5,6)$ is linearly independent in $\mathbf{F}^3$ but is not a basis of $\mathbf{F}^3$ because it does not span it.
> - The list $(1,2),\,(3,5),\,(4,13)$ is not a basis of $\mathbf{F}^2$.
> - The list $(1,1,0),\,(0,0,1)$ is a basis of $\{ (x,\,x,\,y)\in \mathbf{F}^3 : x,y\in \mathbf{F} \}$.
> - The list $(1,-1,0),\,(1,0,-1)$ is a basis of $\{ (x,\,x,\,y)\in \mathbf{F}^3 : x+y+z=0 \}$.

> [!answer]
> 
> Clear.
> 
> ---
> 
> Since the two vectors are not scalar multiples of one another, we know the list is linearly independent. Now let $(x,y)\in \mathbf{F}^2$, I want to show that $(x,y)$ is in the span of the list. Namely, there exists $c_{1},\,c_{2}\in \mathbf{F}$ such that $$c_{1}(1,2)+c_{2}(3,5)=(x,y)\,.$$ Accordingly, we can pick $c_{1}=3y-5x$ and $c_{2}=2x-y$. Subsequently, we arrive at the desired result. QED.
> 
> ---
> 
> The list is clearly linearly independent because they are not scalar multiples of one another. And since the standard basis has three vectors, any other basis must also be a list of three. QED.
> 
> ---
> 
> Since the length of a linearly independent list must be less than or equal to that of a spanning one, $(1,2),\,(3,5),\,(4,13)$ is not linearly independent. QED.
> 
> ---
> 
> The two vectors are evidently linearly independent, hence it suffices to show they span the space. Let $(x,x,y)\in \{ (x,\,x,\,y)\in \mathbf{F}^3 : x,y\in \mathbf{F} \}$. Consequently, I can pick the scalars $x,y\in \mathbf{F}$ such that $$x(1,1,0)+y(0,0,1)=(x,x,y)\,.$$ Thus showing that the two vectors span the space. QED.
> 
> ---
> 
> Let $(x,y,z)\in \{ (x,\,x,\,y)\in \mathbf{F}^3 : x+y+z=0 \}$. Since I can pick $c_{1}=-y$ and $c_{2}=-z$ such that $(x,y,z)=c_{1}(1,-1,0)+c_{2}(1,0,-1)$, we see that the list spans the space. And because it is linearly independent, it forms a basis. QED.


> [!question] Exercise 3
> Let $U$ be the subspace of $\mathbf{R}^5$ defined by $$U=\{ (3x,x,7y,y,z) \in \mathbf{R}^5 : x,y,z\in \mathbf{R}\}\,.$$
> 1. Find a basis of $U$.
> 2. Extend the basis to a basis in $\mathbf{R}^5$.
> 3. Find a subspace $W$ of $\mathbf{R}^5$ such that $\mathbf{R}^5=U\oplus W$.

> [!answer]
> 
> Let $U$ be defined as above. Consider the list $(3,1,0,0,0),\,(0,0,7,1,0),\,(0,0,0,0,1)\in U$. Let $a_{1},\,a_{2},\,a_{3}\in \mathbf{R}$ such that $$(3a_{1},\,a_{1},\,7a_{2},\,a_{2},\,a_{3})=(0,\,0,\,0,\,0,\,0)\,.$$ Evidently, $a_{1}=a_{2}=a_{3}=0$, hence the list is linearly independent. Since the list also spans $U$, it qualifies as a basis of $U$. QED.
> 
> ---
> 
> If we append the vectors $(1,0,0,0,0)$ and $(0,0,1,0,0)$ to the end of our basis, we can see that is linearly independent in $\mathbf{R}^5$. For if we consider the set of scalars $a_{1},\,\dots,\,a_{5}\in \mathbf{R}^5$ that satisfy $$(3a_{1}+a_{4},\,a_{1},\,7a_{2}+a_{5},\,a_{2},\,a_{5})=(0,\,0,\,0,\,0,\,0)\,,$$ it must be that $a_{1}=\dots=a_{5}=0$. And since this is a linearly independent list of dimension $\text{dim }\mathbf{R}^5$, it forms a basis of $\mathbf{R}^5$. QED.
> 
> ---
> 
> Let $W=\{ (x,0,y,0,0) \in \mathbf{R}^5 : x,y\in \mathbf{R}\}$. I want to show $\mathbf{R}^5=U\oplus W$. To do so, I first show that the sum is direct and then prove the equality between the spaces.
> 
> To show the sum is direct, it suffices to demonstrate $U\cap W=\{ 0 \}$.
> - $\boxed{\subseteq}$ Let $v\in U\cap W$. Accordingly, there exists scalars $x,y,z,a,b \in \mathbf{R}$ such that $v=(3x,\,x,\,7y,\,y,\,z)=(a,0,b,0,0)$, which implies that $v=0$.
> - $\boxed{\supseteq}$ Clear.
>   
> Since the sum is direct, I now want to show $\mathbf{R}^5=U\oplus W$.
> - $\boxed{\subseteq}$ Let $v\in \mathbf{R}^5$. By definition, there exists scalars $a_{1},\,\dots,\,a_{5}\in \mathbf{R}$ such that $v=(a_{1},\,\dots,\,a_{5})$. I want to find vectors $u\in U$ and $w\in W$ such that $u+w=v$. So consider $u=(3a_{2},\,a_{2},\,7a_{4},\,a_{4},\,a_{5})\in U$ and $w=(a_{1}-3a_{2},\,0,\,a_{3}-7a_{4},\,0,\,0)\in W$. Then $u+w=v$, as desired.
> - $\boxed{\supseteq}$ Sum of any number of subspaces is another subspace. Clear.
>   
> Hence, the $\mathbf{R}^5=U\oplus W$. QED.

> [!question] Exercise 4
> Let $U$ be the subspace of $\mathbf{C}^5$ defined by $$U=\{ (x,6x,-2y-3z,y,z) \in \mathbf{C}^5 : x,y,z\in \mathbf{C}\}\,.$$
> 1. Find a basis of $U$.
> 2. Extend the basis to a basis in $\mathbf{C}^5$.
> 3. Find a subspace $W$ of $\mathbf{C}^5$ such that $\mathbf{C}^5=U\oplus W$.

> [!answer]
> 
> Let $U$ be defined as above. Consider the list $(1,6,0,0,0),\,(0,0,-2,1,0),\,(0,0,-3,0,1)\in U$. Let $a_{1},\,a_{2},\,a_{3}\in \mathbf{C}$ such that $$(a_{1},\,6a_{1},\,-2a_{2}-3a_{3},\,a_{2},\,a_{3})=(0,\,0,\,0,\,0,\,0)\,.$$ Evidently, $a_{1}=a_{2}=a_{3}=0$, hence the list is linearly independent. Since the list also spans $U$, it qualifies as a basis of $U$. QED.
> 
> ---
> 
> If we append the vectors $(0,1,0,0,0)$ and $(0,0,1,0,0)$ to our basis, we can see that it is linearly independent in $\mathbf{C}^5$. For if we consider the set of scalars $a_{1},\,\dots,\,a_{5}\in \mathbf{C}^5$ that satisfy $$(a_{1},\,6a_{1}+a_{4},\,-2a_{2}-3a_{3}+a_{5},\,a_{2},\,a_{3})=(0,\,0,\,0,\,0,\,0)\,,$$ it must be that $a_{1}=\dots=a_{5}=0$. And since this is a linearly independent list of dimension $\text{dim }\mathbf{C}^5$, it forms a basis of $\mathbf{C}^5$. QED.
> 
> ---
> 
> Let $W=\{ (0,x,y,0,0) \in \mathbf{C}^5 : x,y\in \mathbf{C}\}$. I want to show $\mathbf{C}^5=U\oplus W$. To do so, I first show that the sum is direct and then prove the equality between the spaces.
> 
> To show the sum is direct, it suffices to demonstrate $U\cap W=\{ 0 \}$.
> - $\boxed{\subseteq}$ Let $v\in U\cap W$. Accordingly, there exists scalars $x,y,z,a,b \in \mathbf{R}$ such that $v=(x,\,6x,\,-2y-3z,\,y,\,z)=(0,a,b,0,0)$, which implies that $v=0$.
> - $\boxed{\supseteq}$ Clear.
>   
> Since the sum is direct, I now want to show $\mathbf{C}^5=U\oplus W$.
> - $\boxed{\subseteq}$ Let $v\in \mathbf{C}^5$. By definition, there exists scalars $a_{1},\,\dots,\,a_{5}\in \mathbf{C}$ such that $v=(a_{1},\,\dots,\,a_{5})$. I want to find vectors $u\in U$ and $w\in W$ such that $u+w=v$. So consider $u=(a_{1},\,6a_{1},\,-2a_{4}-3a_{5},\,a_{4},\,a_{5})\in U$ and $w=(0,\,a_{2}-6a_{1},\,a_{3}+2a_{4}+3a_{5},\,0,\,0)\in W$. Then $u+w=v$, as desired.
> - $\boxed{\supseteq}$ Sum of any number of subspaces is another subspace. Clear.
>   
> Hence, the $\mathbf{C}^5=U\oplus W$. QED.

> [!question] Exercise 5
> Suppose $V$ is finite-dimensional and $U$ and $W$ are subspaces of $V$ such that $V=U+W$. Prove that there exists a basis of $V$ consisting of vectors in $U\cup W$.

> [!answer]
> Let $V$ be finite-dimensional and $U$ and $W$ be subspaces of $V$ such that $V=U+W$. 
> 
> Since $U$ and $W$ are finite-dimensional, we can construct a basis $u_{1},\,\dots,\,u_{m}$ of $U$ and $w_{1},\,\dots,\,w_{n}$ of $W$. Let us also note that for any $v\in V$ there exists $u\in U$ and $w\in W$ such that $v=u+w$.
> 
> But this implies that the list $u_{1},\,\dots,\,u_{m},\,w_{1}\,\dots,\,w_{n}$, consisting of vectors in $U\cup W$, spans $V$. And since any spanning list contains a basis, we are done. QED.

> [!question] Exercise 7
> Suppose $v_1,\,\dots,\,v_{4}$ is a basis of $V$. Prove that $v_{1}+v_{2},\,v_{2}+v_{3},\,v_{3}+v_{4},\,v_{4}$ is also a basis of $V$.

> [!answer]
> Let $v_1,\,\dots,\,v_{4}$ be a basis of $V$ and let $v\in V$. Then there exists $a_{1},\,\dots,\,a_{4}\in \mathbf{F}$ such that $$v=a_{1}v_{1}+\dots+a_{4}v_{4}\,.$$ I want to show that there exists a *unique* set of scalars $b_{1},\,\dots,\,b_{4}\in \mathbf{F}$ such that $$v=b_{1}(v_{1}+v_{2})+b_{2}(v_{2}+v_{3})+b_{3}(v_{3}+v_{4})+b_{4}v_{4}\,.$$ To show existence we select $b_{1}=a_{1},\,b_{2}=a_{2}-b_{1},\,b_{3}=a_{3}-b_{2},\,b_{4}=a_{4}-b_{3}$, for then the above equality holds. 
> 
> For uniqueness, suppose there was another set of scalars $c_{1},\,\dots,\,c_{4}\in \mathbf{F}$ such that $v=c_{1}(v_{1}+v_{2})+c_{2}(v_{2}+v_{3})+c_{3}(v_{3}+v_{4})+c_{4}v_{4}$. Then, by linear independence, we would have $$\begin{cases}c_{1}=b_{1} \\ \cancel c_{1}+c_{2}=\cancel b_{1}+b_{2} \\ \cancel c_{2}+c_{3}=\cancel b_{2}+b_{3} \\ \cancel c_{3}+c_{4}=\cancel b_{3}+b_{4} \end{cases}$$ as desired. QED.




