> [!definition]
> For $T \in \mathcal L(V,W)$, the *range* of $T$ is the subset of $W$ consisting of those vectors that are equal to $Tv$ for some $v \in V$: $$\text{range }T=\{ Tv:v \in V \}\,.$$

> [!example]
> - If $T$ is the zero map from $V$ to $W$, meaning that $Tv=0$ for every $v \in V$, then $\text{range }T=\{ 0 \}$.
> - Suppose $T\in (\mathbf{R}^2,\mathbf{R}^3)$ is defined by $T(x,y)=(2x,5y,x+y)$. Then $$\text{range }T=\{ (2x,5y,x+y):x,y \in \mathbf{R} \}\,.$$

The next result shows that the range of each linear map is a subspace of the vector space into which it is being mapped.

> [!theorem]
> If $T \in\mathcal L(V,W)$, then $\text{range }T$ is a subspace of $W$.

> [!proof]+
> Suppose $T \in \mathcal L (V,W)$
> - *Closed under addition:* If $w_{1},w_{2} \in \text{range } T$, then there exist $v_{1},v_{2} \in V$ such that $Tv_{1}=w_{1}$ and $Tv_{2}=w_{2}$. Consequently, $T(v_{1}+v_{2})=Tv_{1}+Tv_{2}=w_{1}+w_{2}$ and, therefore, $w_{1}+w_{2} \in \text{range }T$.
> - *Closed under scalar multiplication:* If $w \in\text{range } T$ and $\lambda \in \mathbf{F}$, then there exists $v \in V$ such that $Tv=w$. Since $\lambda v \in V$ and $T(\lambda v)=\lambda(Tv)=\lambda w$, we see that $\lambda w \in \text{range }T$.
> - *Additive identity:* We know $0 \in V$ and $T(0)=0$. Thus $0 \in \text{range }T$, as desired.
> 
> Hence, $\text{range }T$ is a subspace of $W$. QED.

> [!definition]
> A function $T: V \to W$ is called surjective if $\text{range } T= W$.



