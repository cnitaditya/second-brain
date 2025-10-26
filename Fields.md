> [!definition]
> A *field* is a set $F$ with two operations, called *addition* and *multiplication*, which satisfy the following field axioms.

> [!important] Addition Axioms
> - If $x \in F$ and $y \in F$, then their sum $x + y$ is in $F$.
> - Addition is *commutative*: $x + y = y + x$ for all $x, y \in F$.
> - Addition is *associative*: $(x + y) + z = x + (y + z)$ for all $x, y, z \in F$.
> - $F$ contains an element $0$ such that $0 + x = x$ for every $x \in F$.
> - To every $x \in F$ corresponds an element $-x \in F$ such that $x + (-x) = 0$.

> [!important] Multiplication Axioms
> - If $x \in F$ and $y \in F$, then their product $xy$ is in $F$.  
> - Multiplication is *commutative*: $xy = yx$ for all $x, y \in F$.
> - Multiplication is *associative*: $(xy)z = x(yz)$ for all $x, y, z \in F$.
> - $F$ contains an element $1 \ne 0$ such that $1x = x$ for every $x \in F$.
> - If $x \in F$ and $x \ne 0$, then there exists an element $1/x \in F$ such that $x  (1/x) = 1$.

> [!important] The Distributive Axiom
> For all $x,y,z\in F$, we have $$x(y+z)=xy+xz\,.$$

Notice that the field axioms clearly hold in $\mathbf{Q}$, if addition and multiplication have their customary meaning. Thus $\mathbf{Q}$ is a *field*! We will soon see that $\mathbf{R}$ and $\mathbf{C}$ are also fields, hence it is worthwhile to note some familiar properties to avoid repetition. 

## Common Properties

For all the below properties let $F$ be a field and $x,y,z\in F$.

> [!theorem] Implications of addition axioms
> 1. If $x+y = x+z$ then $y = z$.
> 2. If $x+y = x$ then $y = 0$.
> 3. If $x+y = 0$ then $y = -x$.
> 4. $-(-x) = x$.

> [!proof]+
> Suppose $x+y=x+z$. Then we can add $(-x)$ to both sides yielding $0+y=0+z$, namely, $y=z$ as desired. QED.
> 
> ---
> Suppose $x+y=x$. Then we can add $(-x)$ to both sides yielding $0+y=0$, namely, $y=0$ as desired. QED.
> 
> ---
> 
> Suppose $x+y=0$. Then we can add $(-x)$ to both sides yielding $0+y=(-x)$, namely, $y=-x$ as desired. QED.
> ---
> Consider the expression $x+(-x)=0$. By the previous result, we see that $x=-(-x)$. QED.

> [!theorem] Implications of multiplication axioms
> 5. If $x \ne 0$ and $xy = xz$, then $y = z$.
> 6. If $x \ne 0$ and $xy = x$, then $y = 1$.
> 7. If $x \ne 0$ and $xy = 1$, then $y = 1/x$.
> 8. If $x \ne 0$, then $1/(1/x) = x$.

> [!proof]+
> Suppose $x\neq 0$ and $xy=xz$. Then we can multiply by $1/x$, yielding $y=z$. QED.
> 
> ---
> Suppose $x\neq 0$ and $xy=x$. Then we can multiply by $1/x$, yielding $y=1$. QED.
> 
> ---
> 
> Suppose $x\neq 0$ and $xy=1$. Then we can multiply by $1/x$, yielding $y=1/x$. QED.
> 
> ---
> 
> Suppose $x\neq 0$. Then $x(1/x)=1$, so $1/(1/x)=1$. QED.

> [!theorem]
> 9. $0x = 0$.
> 10. If $x \ne 0$ and $y \ne 0$, then $xy \ne 0$.
> 11. $(-x)y = -(xy) = x(-y)$.
> 12. $(-x)(-y) = xy$.

> [!proof]+
> By distributivity, $0x = (0 + 0)x = 0x + 0x$. Subtract $0x$ from both sides to get $0 = 0x$. QED.
>
> ---
>
> Suppose $x \ne 0$ and $y \ne 0$ and $xy = 0$. Then multiply both sides by $1/x$ to get $y = 0$, contradiction. So $xy \ne 0$. QED.
> 
> ---
> 
> Note that $(-x)y + xy = (-x + x)y = 0y = 0$, so $(-x)y = -(xy)$. Similarly, $x(-y) = -(xy)$. QED.
> 
> ---
> 
> Since $(-x)(-y) = -(-(xy)) = xy$, using the previous result. QED.

> [!theorem]
> In every field $F$, for any $a \in F$, $a\cdot{0}=0$.

> [!proof]+
> Let $F$ be a field and $a \in F$. Then, we have $a \cdot 0=a \cdot(0+0)=a \cdot 0+a \cdot 0$. But since $a \cdot 0 + a \cdot 0= a \cdot 0$,  $a \cdot 0$ must equal zero. QED.

> [!theorem]
> For any field $F$, $0$ is unique.
> 

> [!proof]+
> Let $F$ be a field. Suppose there were two additive identities $0$ and $0'$. Then, since $0+0' =0$ and $0'+0=0'$, we have $0=0'$. QED.


