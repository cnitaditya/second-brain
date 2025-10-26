The *adjoint operation* is simply performing a *transpose conjugate*.
## The Adjoint of Bras and Kets
We have seen that we may pass from the column representing a ket to the row representing the corresponding bra by the adjoint operation. But what bra corresponds to $a\ket{V}$? We can easily see that
$$
a\ket{V} \rightarrow 
\begin{bmatrix}
av_{1} \\
\vdots \\
av_{n}
\end{bmatrix} \rightarrow
\begin{bmatrix}
a^*{v_{1}}^* & \dots & a^*{v_{n}}^* 
\end{bmatrix}\rightarrow
\bra{V} a^*\,.
$$
It is customary to write $a\ket{V}$ as $\ket{aV}$ and the corresponding bra as $\bra{aV}$. What we have found is that $\bra{aV}=\bra{V}a^*$. Since the relation between bras and kets is linear, we can say that if we have a linear equation among kets, we also have corresponding relation between bras. Namely,
$$
a\ket{V} =b\ket{W} +c\ket{Z} +\dots\implies \bra{V} a^*=\bra{W} b^*+\bra{Z} c^*+\dots\,.
$$
The two equations are said to be *adjoints of each other*. 

To take the adjoint of a linear equation relating kets (bras), replace every ket (bra) by its bra (ket) and complex conjugate all coefficients.
## The Adjoint of an Operator
This close relationship is not unfamiliar to us, previously we had discussed how the [[Adjoint Operation]] can convert a $\ket{V}$, into its corresponding bra $\bra{V}$.

In the same way, given a ket $\Omega \ket{V}=\ket{\Omega V}$, the corresponding bra is $\bra{\Omega V}=\bra{V}\Omega ^{\dagger}$. In words: 

*If $\Omega$ turns a ket $\ket{V}$ into $\ket{V'}$, then $\Omega ^{\dagger}$ turns the bra $\bra{V}$ into $\bra{V'}$.*

The relation between $\Omega$ and $\Omega ^{\dagger}$, called the *adjoint* of $\Omega$ or "omega dagger," is best seen in a basis:
$$
(\Omega^{\dagger})_{ij}=\bra{i}\Omega ^{\dagger}\ket{j}=\braket{ \Omega i | j }=\braket{ j | \Omega i }^*= \bra{j} \Omega \ket{i}^* \implies \Omega^{\dagger}_{ij}=\Omega^*_{ji}\,.
$$
Hence, the matrix representing $\Omega ^{\dagger}$ is the *transpose conjugate* of the matrix representing $\Omega$.

> [!theorem]
> $(\Omega \Lambda)^{\dagger}=\Lambda ^{\dagger}\Omega ^{\dagger}$

> [!proof]+
> Let $\Omega$ and $\Lambda$ linear operators and $\bra{V}$ a bra. Firstly, we consider $$\bra{(\Omega\Lambda)V}=\bra{V}(\Omega\Lambda)^{\dagger}\,.$$ Next, we consider $$ \bra{\Omega(\Lambda V)}=\bra{\Lambda V} \Omega ^{\dagger}=\bra{V} \Lambda ^{\dagger}\Omega ^{\dagger}\,.$$ Hence, we see that $(\Omega \Lambda)^{\dagger}=\Lambda ^{\dagger}\Omega ^{\dagger}$, as desired.

Just so that we are comfortable with the adjoint operation, the following result should make sense. Consider the equation below consisting of kets:
$$
\alpha_{1}\ket{V_{1}}=\alpha_{2}\ket{V_{2}}+\alpha_{3}\ket{V_{3}}\braket{ V_{4} | V_{5} } +\alpha_{4}\Omega\Lambda \ket{V_{6}} \,.
$$
Taking the *adjoint* of the above equation, yields
$$
\bra{V_{1}} \alpha_{1}^*=\bra{V_{2}} \alpha_{2}^*+\braket{ V_{5} | V_{4} }\bra {V_{3}}\alpha_{3}^* + \bra{V_{6}}\Lambda ^{\dagger}\Omega ^{\dagger}\alpha_{4}^*\,.
$$
Now, we can formulate the final rule for taking the adjoint of the most general equation we will ever encounter (in *quantum mechanics*):

> [!tip] The Adjoint Rule
> When a product of operators, bras, kets, and explicit numerical coefficients is encountered, reverse the order of all factors and make the substitutions $\Omega\leftrightarrow\Omega ^{\dagger}$, $\ket{\,}\leftrightarrow\bra{\,}$, and $\alpha\leftrightarrow \alpha^*$.
