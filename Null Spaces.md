> [!definition]
> For $T \in \mathcal L(V,W)$, the *null space* of $T$, denoted by $\text{null }T$, is the subset of $V$ consisting of those vectors that $T$ maps to $0$: $$\text{null }T=\{ v \in V : Tv=0 \}\,.$$

> [!example]
> -  If $T$ is the zero map from $V$ to $W$, then $\text{null }T=V$.
> - Suppose $\phi \in \mathcal L(\mathbf{C}^3,\mathbf{C})$ is defined by $\phi(z_{1},z_{2},z_{3})=z_{1}+2z_{2}+3z_{3}$. Then $\text{null }\phi=\{ (z_{1},z_{2},z_{3}) \in \mathbf{C}^3 : z_{1}+2z_{2}+3z_{3}=0\}$.
> - Suppose $D \in \mathcal L (\mathcal P(\mathbf{R}))$ is the differentiation map defined by $Dp=p'$. Subsequently, the null space of $D$ equals the set of constant functions.
> - Suppose that $T\in \mathcal L (\mathcal P(\mathbf{R}))$ is the multiplication by $x^2$ map defined by $(Tp)(x)=x^2p(x)$. The only polynomial $p$ such that $x^2p(x)=0$ for all $x \in \mathbf{R}$ is the $0$ polynomial. Thus $\text{null }T=\{ 0 \}$.
> - Suppose $T \in \mathcal L (\mathbf{F}^\infty)$ is the backward shift defined by $T(x_{1},x_{2},x_{3},\dots)=(x_{2},x_{3},\dots)$. Then, $\text{null } T=\{ (a,0,0,\dots):a \in \mathbf{F} \}$.

The next result shows that the null space of each linear map is a subspace of the domain.

> [!theorem]
> Suppose $T\in\mathcal L(V,W)$. Then $\text{null }T$ is a subspace of $V$.

> [!proof]+
> Let $T \in\mathcal L(V,W)$.
> - *Closed under addition:* Let $a,b \in \text{null }T$. Since $T$ is linear, we know $T(a)+T(b)=0$ implies $T(a+b)=0$. Therefore, $a+b \in \text{null }T$.
> - *Closed under scalar multiplication:* Let $a \in \text{null }T$ and $\lambda \in \mathbf{F}$. Since $T$ is linear, $\lambda (Ta)=T(\lambda a)=0$. Thus $\lambda a \in \text{null }T$.
> - *Additive identity:* Since $T$ is linear, $T(0)=0$; thus $0 \in \text{null }T$.
> 
> Therefore, $\text{null }T$ is a subspace of $V$. QED.

As we will soon see, for a linear map the notion of injectivity is closely connected the null space.

> [!definition]
> A function $T:V\to W$ is called injective if $Tu=Tv$ implies $u=v$.

The next result says that we can check whether a linear map is injective by checking whether $0$ is the only vector that gets mapped to $0$. As a simple application of this result, we see that of the linear maps in the examples, only multiplication by $x^{2}$ is injective (except that the zero map is injective is the special case when $V=\{ 0 \}$).

> [!theorem]
> Let $T\in\mathcal L(V,W)$. Then $T$ is injective if and only if $\text{null T}= \{ 0 \}$. 

> [!proof]+
> Let $T \in \mathcal L (V,W)$.
> - $\boxed{\implies}$ Suppose $T$ is injective.
> 	- $\boxed{\supseteq}$ All linear maps take $0$ to $0$, hence $0 \in \text{null }T$.
> 	- $\boxed{\subseteq}$  Let $v \in \text{null }T$. Consequently, $T(v)=T(0)=0$ and, by injectivity, $v=0$.
> - $\boxed{\impliedby}$ Suppose $\text{null }T=\{ 0 \}$. Let $u,v \in V$ such that $Tu=Tv$. Consequently, $Tu-Tv=T(u-v)=0$. Namely, $u-v=0$. Thus $u=v$, as desired. QED.
