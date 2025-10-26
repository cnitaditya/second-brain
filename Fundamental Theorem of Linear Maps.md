The next result connects [[Null Spaces]] and ranges ([[Range]]); it is so important that it gets a dramatic name.

> [!theorem] The Fundamental Theorem of Linear Maps
> Suppose $V$ is finite-dimensional and $T \in \mathcal L(V,W)$. Then $\text{range }T$ is finite-dimensional and $$\text{dim }V=\text{dim null }T+\text{dim range }T\,.$$

> [!proof]+
> Let $V$ be a finite-dimensional vector space and $T \in\mathcal L(V,W)$. 
> 
> Suppose $u_{1},\,\dots,\,u_{m}$ is a basis of $\text{null }T$. This basis is linearly independent in $V$ and can be extended to a basis of $V$: $$u_{1},\,\dots,\,u_{m},\,v_{1},\,\dots,\,v_{n}\,.$$ To complete the proof we need to show that $\text{range }T$ is finite-dimensional and $\text{dim range }T=n$. We do so by showing $Tv_{1},\,\dots,\,Tv_{n}$ is a basis of $\text{range }T$.
> 
> Let $w \in \text{range }T$. Then there exists $v \in V$ such that $Tv=w$. But, we can write $$v=a_{1}u_{1}+\dots+a_{m}u_{m}+b_{1}v_{1}+\dots+b_{n}v_{n}\,,$$ with $a_{1},\,\dots,\,a_{m},\,b_{1},\,\dots,\,b_{n}\in \mathbf{F}$. Applying $T$, we see that $$w=Tv=\cancel {a_{1}Tu_{1}}+\dots+\cancel {a_{m}Tu_{m}}+b_{1}Tv_{1}+\dots+b_{n}Tv_{n}\,.$$ Thus, $Tv_{1},\,\dots,\,Tv_{n}$ spans $\text{range }T$.
> 
> Now I show that $Tv_{1},\,\dots,\,Tv_{n}$ is linearly independent in $W$. Let $c_{1},\,\dots,\,c_{n} \in \mathbf{F}$ such that $$c_{1}Tv_{1}+\dots+c_{n}Tv_{n}=0\,.$$ But $T(c_{1}v_{1}+\dots+c_{n}v_{n})=0$ implies $c_{1}v_{1}+\dots+c_{n}v_{n} \in \text{null }T$. This means there exist $d_{1},\,\dots,\,d_{m} \in \mathbf{F}$ such that $$c_{1}v_{1}+\dots+c_{n}v_{n}=d_{1}u_{1}+\dots+d_{m}u_{m}\,.$$ But because $u_{1},\,\dots,\,u_{m},\,v_{1},\,\dots,\,v_{n}$ is a basis of $V$, we know that $$c_{1}v_{1}+\dots+c_{n}v_{n}-d_{1}u_{1}-\dots-d_{m}u_{m}=0$$ implies $c_{1}=\dots=c_{n}=d_{1}=\dots=d_{m}=0$. Hence $Tv_{1},\,\dots,\,Tv_{n}$ forms a basis of $\text{range }T$. QED.

Now we can show that no linear map from a finite-dimension vector space to a "smaller" vector space can be injective, where "smaller" is measured by dimension.

> [!theorem]
> Suppose $V$ and $W$ are finite-dimensional vector spaces such that $\text{dim }V>\text{dim }W$. Then, no linear map from $V$ to $W$ is injective.

> [!proof]+
> Let $V$ and $W$ be finite dimensional vector spaces such that $\text{dim }V>\text{dim }W$. Then, $$\begin{align*} \text{dim null }T & = \text{dim }V- \text{ dim range }T \\ & \geq \text{dim }V-\text{dim }W \\ & > 0\,. \end{align*}$$ Thus $T$ can not be injective. QED.

On the other side, we can now show that no linear map to a higher dimensional space can be surjective.

> [!theorem]
> Suppose $V$ and $W$ are finite dimensional vector spaces such that $\text{dim }V<\text{dim }W$. Then, no linear map from $V$ to $W$ is surjective.

> [!proof]+
> Suppose $V$ and $W$ are finite dimensional vector spaces such that $\text{dim }V<\text{dim }W$. Then, $$\begin{align*} \text{dim range }T & = \text{dim }V-\text{dim null }T \\ & \leq \text{dim }V \\ & < \text{dim }W\,. \end{align*}$$ Hence, no linear map from $V$ to $W$ can be surjective. QED.

The previous to theorems will help answer questions about linear systems in terms of linear maps. We first ask whether a homogenous system of linear equations has a nonzero solution.

Fix positive integers $m$ and $n$, and let $A_{j,k}\in \mathbf{F}$ for $j=1,\,\dots,\,m$ and $k=1,\,\dots,\,n$. Now we consider a homogenous system of linear equations:
$$
\begin{align}
\sum_{k=1}^{n} A_{1,k}x_{k}=0\\
\vdots \\
\sum_{k=1}^{n} A_{m,k}x_{k}=0
\end{align}
$$
We want to see if any nonzero solutions exist. To do so, we reframe the question in terms of linear maps. Define $T: \mathbf{F}^n \to \mathbf{F}^m$ by
$$
T(x_{1},\,\dots,\,x_{n})=\left( \sum_{k=1}^{n} A_{1,k}x_{k},\,\dots,\,\sum_{k=1}^{n} A_{m,k}x_{k} \right)\,.
$$
The equation $T(x_{1},\,\dots,\,x_{n})=0$ is the same as the homogenous system of linear equations we had earlier. Thus we want to know if $\text{null }T$ is strictly bigger than $\{ 0 \}$, which is equivalent to $T$ not being injective! The next result rephrases the penultimate theorem in a language we are more familiar with.

> [!theorem]
> A homogenous system of linear equations with more variables than equations has nonzero solutions.

> [!proof]+
> Use the notation and result from the discussion above. $T$ is a linear map from $\mathbf{F}^n$ to $\mathbf{F}^m$, and we have a homogenous system with $m$ equations and $n$ variables. If $m<n$, then $T$ is not injective; therefore, nonzero solutions exist. QED.

Now we consider the question of whether an inhomogeneous system of linear equation has no solutions for some choice of constants.

Fix positive integers $m$ and $n$, and let $A_{j,k}\in \mathbf{F}$ for $j=1,\,\dots,\,m$ and $k=1,\,\dots,\,n$. Now we consider this arbitrary system of linear equations:
$$
\begin{align}
\sum_{k=1}^{n} A_{1,k}x_{k}=c_{1}\\
\vdots \\
\sum_{k=1}^{n} A_{m,k}x_{k}=c_{m}
\end{align}
$$
The question here is whether there is some choice of constants $c_{1},\,\dots,\,c_{n}\in \mathbf{F}$ such that no solution exists to the system above. Let's define $T: \mathbf{F}^n \to \mathbf{F}^m$ as in the homogenous case. The equation $T(x_{1},\,\dots,\,x_{n})=(c_{1},\,\dots,\,c_{m})$ is the same as the above system.

So, we want to find $(c_{1},\,\dots,\,c_{m})\in \mathbf{F}^m$ that is not in the range of $T$. Hence, for there to be no solutions, we want to see that $T$ is not surjective.

> [!theorem]
> An inhomogeneous system of linear equations with more equations than variables has no solution for *some* choice of constants.

> [!proof]+
> Use the notation and result from the above discussion. If $m>n$, then $T$ is not surjective; hence, there exists a choice of constants with no solution. QED.

