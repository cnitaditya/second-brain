> [!definition]
> A function $p:\mathbf{F}\to \mathbf{F}$ is called a *polynomial* with coefficients in $\mathbf{F}$ if there exist $a_{0},\,\dots,\,a_{m}\in \mathbf{F}$ such that $$p(z)=a_{0}+a_{1}z+\dots+a_{m}z^m$$ for all $z\in \mathbf{F}$. $\mathcal P(\mathbf{F})$ is the set of all polynomials with coefficients in $\mathbf{F}$.
> 

Now, we aim to define the degree of a polynomial. So, we follow our intuition and define it as follows.

> [!definition]
> Let $p \in\mathcal P(\mathbf{F})$ be a *polynomial*.
> - $p$ is said to have degree $m$ if there exists scalars $a_{0},\,\dots,\,a_{m}\in \mathbf{F}$ with $a_{m}\neq 0$ such that for every $z \in \mathbf{F}$, we have $$p(z)=a_{0}+a_{1}z+\dots_+a_{m}z^{m}\,.$$
> - The polynomial that is identically $0$ is said to have degree $-\infty$.
> - The degree of a polynomial $p$ is denoted by $\text{deg }p$.

However, we can't yet be sure that a polynomial has a unique degree. For what if there were two representations for one polynomial, then we would have multiple degrees. In other words, a polynomial could have more than one degree if the representation of $p$ were not unique for each $z\in \mathbf{F}$. Our first task is to show that this cannot happen, to do so we need to study the zeros of a polynomial.
## Zeros of Polynomials
The solutions to the equation $p(z)=0$ play a crucial role in the study of a polynomial $p \in \mathcal P (\mathbf{F})$. Thus these solutions have a special name.

> [!definition]
> A number $\lambda \in \mathbf{F}$ is called a *zero* (or *root*) of a polynomial $p \in \mathcal P (\mathbf{F})$ if $$p(\lambda)=0\,.$$

The next result is the key tool we will use to show that the degree of a polynomial is *unique*.

> [!theorem]
> Suppose $m$ is a positive integer and $p \in\mathcal P(\mathbf{F})$ is polynomial of degree $m$. Suppose $\lambda \in \mathbf{F}$. Then $p(\lambda)=0$ if and only if there exists a polynomial $q\in\mathcal P(\mathbf{F})$ of degree $m-1$ such that $$p(z)=(z-\lambda)q(z)$$ for all $z\in \mathbf{F}$.

> [!error]+ intuition? or wait for this to come in a dream?
> In the below proof, I don't have the slightest bit of intuition for $$z^k-\lambda^k=(z-\lambda)\sum_{j=1}^{k}{\lambda^{j-1}z^{k-j}}\,.$$ I see after expansion that this works. But how does one come up with that.

> [!proof]+
> Let $m$ be a positive integer and $p \in\mathcal P(\mathbf{F})$ be a polynomial of degree $m$. Also, let $\lambda \in \mathbf{F}$. Consequently, there exists $a_{0},\,\dots,\,a_{m}\in \mathbf{F}$ with $a_{m}\neq 0$ such that $p(z)=a_{0}+a_{1}z+\dots+a_{m}z^{m}=0$ for all $z\in \mathbf{F}$. 
> 
> $\boxed{\implies}$ Suppose $p(\lambda)=0$.  Let $z\in \mathbf{F}$, then we can say $$\begin{align*}p(z) & = p(z)-p(\lambda) \\ & =a_{1}(z-\lambda)+\dots+a_{m}(z^m-\lambda^m)\end{align*}$$ for all $z \in \mathbf{F}$. We can also write that for any $k \in \{ 1,\,\dots,\,m \}$, we have $$z^k-\lambda^k=(z-\lambda)\sum_{j=1}^{k}{\lambda^{j-1}z^{k-j}}\,.$$ Hence, we can factor out $(z-\lambda)$ from every term and see that $p$ equals $z-\lambda$ times some polynomial of degree $m-1$, as desired.
> 
> $\boxed{\impliedby}$ Suppose there exists a polynomial $q(z)\in\mathcal P(\mathbf{F})$ of degree $m-1$ such that $p(z)=(z-\lambda)q(z)$ for every $z \in \mathbf{F}$. Plugging in $\lambda$ shows $p(\lambda)=0$. QED.

Now we can prove that polynomials do not have *too many zeros*.

> [!theorem]
> Suppose $m$ is a positive integer and $p \in \mathcal P(\mathbf{F})$ is a polynomial of degree $m$. Then $p$ has at most $m$ zeros in $\mathbf{F}$.

> [!proof]+
> We will use induction.
> 
> *Base step:* Take $m=1$ and let $p \in\mathcal P(\mathbf{F})$ such that $\text{deg }p=m$. Then, $p$ is of the form $p(z)=a_{0}+a_{1}z$. Therefore, $p(z)=0$ only when $z=-a_{0}/a_{1}$.
> 
> *Inductive step:* Suppose the desired result holds for a positive integer $m$, I want to show it also holds for $m+1$. So let $p \in\mathcal P(\mathbf{F})$ such that $\text{deg }p=m+1$. It can either have a zero or not.
> - Suppose $p$ does not have a zero in $\mathbf{F}$. Then, the desired result holds.
> - Suppose $p$ has a zero $\lambda \in\mathbf{F}$. Then, there exists a polynomial $q \in\mathcal P(\mathbf{F})$ of degree $m$ such that $p(z)=(z-\lambda)q(z)$ for any $z \in \mathbf{F}$. So, $p$ has at most $\lambda$ and all the zeros of $q$. Thus, $p$ has at most $m+1$ zeros in $\mathbf{F}$, as desired. QED.

Now let's see how each polynomial has a unique representation.

> [!theorem]
> A polynomial $p \in \mathcal P(\mathbf{F})$ is uniquely represented by a set of coefficients.

> [!proof]+
> Let $p \in \mathcal P (\mathbf{F})$. Let $m$ and $n$ be positive integers. Let $a_{0},\,\dots,\,a_{m},\,b_{0},\,\dots,\,b_{n}\in \mathbf{F}$ such that $$p(z)=a_{0}+a_{1}z+\dots+a_{m}z^m=b_{0}+b_{1}z+\dots+b_{n}z^n\,.$$ If $m\neq n$, then subtracting the two representations will result in a non-constant polynomial with infinitely many zeros. By the previous theorem, we know that this is a contradiction.
> 
> Now, we know $m$ must equal $n$. Knowing this, when we now subtract the two representations, we obtain that for all $z \in \mathbf{F}$ $$(a_{0}-b_{0})+(a_{1}-b_{1})z+\dots+(a_{m}-b_{m})z^m=0\,.$$ This means that $a_{0}=b_{0},\,\dots,\,a_{m}=b_{m}$. Thus the representation of a polynomial is unique. QED.

## Division Algorithm for Polynomials

If $p$ and $s$ are nonnegative integers, with $s\neq0$, then there exist nonnegative integers $q$ and $r$ such that $$p=sq+r$$
and $r<s$. This is just dividing $p$ by $s$, getting quotient $q$ and remainder $r$. Our next result gives an analogous result for polynomials. Thus the next result is called the division algorithm for polynomials.

> [!theorem]
> Suppose that $p,s \in \mathcal P(\mathbf{F})$, with $s\neq 0$. Then there exist unique polynomials $q,r \in \mathcal P (\mathbf{F})$ such that $$p=sq+r$$ and $\text{deg }r<\text{deg }s$.

> [!proof]
> Let $p,s \in \mathcal P(\mathbf{F})$, with $s\neq 0$. Also, let $\text{deg } p=n$ and $\text{deg s}=m$. If $n<m$, then take $q=0$ and $r=p$ to obtain the desired result. Thus we now consider $n\geq m$.
> 
> The list $1,\,z,\,\dots,\,z^{m-1},\,s,\,zs,\,\dots,\,z^{n-m}s$ is linearly independent in $\mathcal P_{n}(\mathbf{F})$ with its length equalling $\text{dim }\mathcal P_{n}(\mathbf{F})$ . Therefore, it forms a basis of $\mathcal P_{n}(\mathbf{F})$. Since $p \in \mathcal P_{n}(\mathbf{F})$, there exist unique constants $a_{0},\,a_{1},\,\dots,\,a_{m-1}\in \mathbf{F}$ and $b_{0},\,b_{1},\,\dots,\,b_{n-m}\in \mathbf{F}$ such that $$ \begin{align*} p & =\left( a_{0}+a_{1}z+\dots+a_{m-1}z^{m-1} \right) + \left( b_{0}s+b_{1}zs+\dots+b_{n-m}z^{n-m}s \right) \\ & = \left( a_{0}+a_{1}z+\dots+a_{m-1}z^{m-1} \right) + s\left( b_{0}+b_{1}z+\dots+b_{n-m}z^{n-m} \right)\,.\end{align*}$$ With $r=a_{0}+a_{1}z+\dots+a_{m-1}z^{m-1}$ and $q=b_{0}+b_{1}z+\dots+b_{n-m}z^{n-m}$, we see that $p=sq+r$ with $\text{deg }r< \text{deg }s$, as desired. 
> 
> The uniqueness of the representation is guaranteed by virtue of the use of our basis. QED.

> [!error]
> In the above proof, I don't know how we handle $n=m$, because our list does not remain linearly independent. 

## Factorisation of Polynomials over $\mathbf{C}$
So far we have been handling polynomials with complex and real coefficients simultaneously with $\mathbf{F}$. Now we will see the difference between the two cases. First we treat the complex case.

> [!theorem] The Fundamental Theorem of Algebra
> Every nonconstant polynomial with complex coefficients has a zero in $\mathbf{C}$.

> [!proof]
> De Moivre's theorem states that if $k$ is a positive integer and $\theta \in \mathbf{R}$, then $(\cos\theta+i \sin\theta)^k=\cos k\theta+i \sin k\theta$.
> 
> Suppose $w \in \mathbf{C}$ and $k$ is a positive integer. Using polar coordinates, we know that there exist $r\geq{0}$ and $\theta \in \mathbf{R}$ such that $$w=r(\cos\theta+i\sin\theta)=\left( r^{1/k}\left( \cos \frac{\theta}{k} +i \sin\frac{\theta}{k} \right) \right)^k \,.$$ Therefore, every complex number has a $k^\text{th}$ root, a fact we will soon use.
> 
> Suppose $p$ is a non constant polynomial with complex coefficients and highest-order nonzero term $c_{m}z^m$. Then $|p(z)|\to \infty$ as $|z|\to \infty$ (because $|p(z)|/|z^m|\to|c_{m}|$ as $|z|\to \infty$). Thus the continuous function $z \mapsto |p(z)|$ has a global minimum at some point $\zeta \in \mathbf{C}$. To show that $p(\zeta)=0$, suppose that $p(\zeta)\neq 0$.
> 
> Define a new polynomial $q$ by $$q(z)=\frac{p(z+\zeta)}{p(\zeta)}\,.$$

## Factorisation of Polynomials over $\mathbf{R}$




