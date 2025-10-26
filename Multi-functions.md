> [!definition]
> Any subset $G$ of $X \times Y$ defines a *multifunction* or *set-valued mapping* from $X$ to $Y$. We can write $G: X \rightrightarrows Y$, define $G(x)=\{ y\in Y : (x,y)\in G \}$ for each $x \in X$ and $G^{-1}(y)=\{ x \in X:(x,y)\in G \}$ for each $y \in Y$.

> [!definition]
> The domain of a multifunction is defined as  $$\text{dom }(G)=\{ x \in X: G(x)\neq \phi \}\,.$$

Writing $y=x^2$ triggers healthy reflexes in calculus veterans. But there is no function yet, this can be thought of a subset of $\mathbf{R}^2$. We can instead define this same subset with $G=\{ (t,t^2):t\in \mathbf{R} \}$. 

This defines a famous single valued function $G:\mathbf{R}\to \mathbf{R}$, namely, $G(x)=x^2$. This function is not invertible, yet our set-valued notation still applies, and it produces
$$
G^{-1}(y)=
\begin{cases}
\emptyset, & \text{if }x<0\,, \\
\{ -\sqrt{ x },\sqrt{ x } \}, & \text{if }x\geq 0\,.
\end{cases}
$$
> [!example]
> We can also draw out a solid cone in $3\mathrm{D}$ with $$G=\{ (r,x_{1},x_{2})\in \mathbf{R}^3 :r\geq {0},\,{x_{1}}^2+{x_{2}}^2 \leq r^2 \}\,.$$ In this scenario, we have $$G(r)=\begin{cases}\emptyset\,,  & \text{if }r<0\,, \\\{ (0,0) \}\,, & \text{if }r=0\,,  \\\{ (x_{1},x_{2)}: {x_{1}}^2+{x_{2}}^2 \leq r^2\}\,, &\text{if }r>0\,.\end{cases}$$
> 

## Extending to Functions

> [!definition]
> A *set-valued* mapping $G:X\rightrightarrows Y$ is a *function* when the set $G(x)$ contains exactly one point for each in $x \in X$.
> 
> In such situations, we write $G:X \to Y$ and typically write $G(x)=y$ instead of $G(x)=\{ y \}$.
