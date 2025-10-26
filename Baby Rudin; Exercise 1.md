> [!question] Exercise 1
> If $r$ is rational $(r\neq {0})$ and $x$ is irrational, prove that $r+x$ and $rx$ are irrational.

> [!proof]+ Answer
> Let $r\in \mathbf{Q}$ such that $r\neq {0}$. Additionally, let $x$ be irrational. Since $r\in \mathbf{Q}$, we know there exists $a,b\in \mathbf{Z}$, both not zero, such that $r=a/b$. I want to show $r+x$ and $rx$ are irrational.
> 
> - Suppose, for contradiction, that $r+x \in \mathbf{Q}$. Subsequently, there exists $p,q\in \mathbf{Z}$, $q\neq {0}$, such that $r+x=p/q$. Consequently, $$x=\frac{p}{q}-\frac{a}{b}=\frac{pb-aq}{qb}\implies x \in \mathbf{Q}\,.$$ Hence, $r+x \not\in \mathbf{Q}$ and is therefore irrational.
> - Suppose, for contradiction, that $rx \in \mathbf{Q}$. Subsequently, there exists $p,q\in \mathbf{Z}$, $q\neq {0}$, such that $rx=p/q$. Consequently, $$x=\frac{pb}{qa}\implies x \in \mathbf{Q}\,.$$ Hence, $rx \not\in \mathbf{Q}$ and is therefore irrational. QED.

> [!question] Exercise 2
> Prove that there is no rational number whose square is twelve.

> [!proof]+ Answer
> Suppose, for contradiction, there was a rational $r$ such that its square was twelve. Then, write $r=a/b$ with $a,b\in \mathbf{Z}$, where $b\neq 0$ and $\text{gcd }(a,b)=1$. Then $a^2=2(6b^2)$ implies that $a^2$ is even and $a^2=3(4b^2)$ implies that $a^2$ is divisible by $3$.
> 
> Since $a^2$ is even, so is $a$. So, we can write $a=2c$ for some $c\in \mathbf{Z}$. Subsequently, $c^2=3b^2$, which implies that $c$ is divisible by $3$. Hence, we write $c=3d$ for some $d\in \mathbf{Z}$. But now, $3d^2=b^2$, so, $b$ is divisible by $3$. Hence, both $a$ and $b$ are divisible by $3$. QED.

> [!question] Exercise 3
> Prove proposition $1.15$

> [!proof]+ Answer
> - Suppose $x\neq 0$ and $xy=xz$. Then we can multiply by $1/x$, yielding $y=z$. QED.
> - Suppose $x\neq 0$ and $xy=x$. Then we can multiply by $1/x$, yielding $y=1$. QED. 
> - Suppose $x\neq 0$ and $xy=1$. Then we can multiply by $1/x$, yielding $y=1/x$. QED.
> - Suppose $x\neq 0$. Then $x(1/x)=1$, so $1/(1/x)=1$. QED.

> [!question] Exercise 4
> Let $E$ be a nonempty subset of an ordered set; suppose $\alpha$ is a lower bound of $E$ and $\beta$ is an upper bound of $E$. Prove that $\alpha\leq\beta$.

> [!proof]+ Answer
> Let $E$ be a nonempty subset of an ordered set. Additionally, let $\alpha$ be a lower bound of $E$ and $\beta$ an upper bound of $E$. Suppose $s \in E$. Then, we have $\alpha\leq s$ and $s\leq\beta$. Hence, $\alpha\leq\beta$. QED.

> [!question] Exercise 5
> Let $A$ be a nonempty set of real numbers which is bounded below. Let $-A$ be the set of numbers $-x$ such that $x \in A$. Prove that $$\text{inf }A=-\text{sup }(-A)\,.$$

> [!proof]+ Answer
> Let $A$ be a nonempty set of real numbers which is bounded below. Let $-A=\{ -x:x \in A \}$. Since $A$ is bounded below and non empty, we can take the infimum of $A$, namely, $\text{inf }A$.
> 
> - For any $x \in A$, we have $\text{inf }A\leq x$.
> 
> Let $y \in -A$. Then, there exists $x \in A$ such that $y=-x$. Consequently, $-x\leq- \text{inf }A$; so, $-\text{inf }A$ is an upper bound of $-A$.
> 
> - For any $\gamma > \text{inf A}$, $\gamma$ is not a lower bound of $A$.
> 
> Let $\beta \in \mathbf{R}$ such that $\beta< -\text{inf }A$. I want to show $\beta$ is not an upper bound of $-A$. But since $-\beta>\text{inf }A$, we know that $-\beta$ is not a lower bound of $A$.  So, there exists $x \in A$ such that $x<-\beta$. But now $-x \in -A$ and $-x>\beta$, so $\beta$ is not an upper bound of $-A$.
> 
> Therefore, $-\text{inf }A=\text{sup }(-A)$, as desired. QED.

> [!question] Exercise 6
> Fix  $b>1$.
> 1. If $m,n,p,q$ are integers, $n>0$, $q>0$, and $r=m/n=p/q$, prove that $$(b^m)^{1/n}=(b^p)^{1/q}\,.$$ Hence, it makes sense to define $b^r=(b^m)^{1/n}$.
> 2. 

> [!proof]+ Answer
> Fix $b>1$.
> 
> 