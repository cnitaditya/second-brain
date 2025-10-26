> [!definition]
> A *complex number* is an ordered pair $(a,b)$, where $a,b\in \mathbf{R}$, but we will write this is as $a+bi$.
> - The set of all complex numbers is denoted by $\mathbf{C}$.
> - *Addition* and *multiplication* are defined on $\mathbf{C}$ are defined by $$(a+bi)+(c+di)=(a+c)+(b+d)i\,,$$ $$(a+bi)(c+di)=(ac-bd)+(ad+bc)i\,.$$

Following from the above definition, one can verify that complex numbers have the following properties: *Commutativity*; *Associativity*; *Identities*; *Additive inverse*; *Multiplicative inverse*; *Distributive property*.

As such, it should not be surprising that these numbers form a field ([[Fields]])! Actually, the real field is a subfield of the complex field, because we can represent any $a \in \mathbf{R}$ by $(a+0i)\in \mathbf{C}$.

> [!definition]
> If $z$ is a complex number, its *absolute value* $|z|$ is the non-negative square root of $z\bar{z}$.

The mathematicians favourite tools: the *Triangle* and *Schwartz* inequalities can now be proven.

> [!theorem] Triangle Inequality
> Let $z$ and $w$ be complex. $$|z+w|\leq |z|+|w|\,.$$

> [!proof]+
> Let $z$ and $w$ be complex. 
> 
> $$\begin{align}|z+w|^{2}& = |z|^{2}+\overline z w+\overline w z+|w|^{2} \\& = |z|^{2}+2\mathrm{Re}(\overline z w)+|w|^{2} \\& \leq |z|^{2}+2|z||w|+|w|^{2} = (|z|+|w|)^{2} \\\end{align}$$
> 
> Then, taking the square root on both sides, we obtain the desired result. QED.

> [!theorem] Schwarz Inequality
> Let $z$ and $w$ be complex. $$|z+w|\leq |z|+|w|\,.$$