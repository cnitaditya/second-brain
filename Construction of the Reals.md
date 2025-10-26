## Cauchy's Sequences ==(NOT COMPLETE)==
> [!important] Notation
> - $CS(\mathbb{Q})$ is the set of all rational Cauchy sequences.
> - The English alphabet $x,y,z$ are typical symbols for elements of $CS(\mathbb{Q})$
> - Let $R[x]=\{ x'\in CS(\mathbb{Q}):{(x_{n}}'-x_{n})\to 0 \}$.
> - $\Phi(q)=R[(q,\,q,\,\,\dots)]$. Namely, $\Phi$ is the function that takes each rational number $q$ into the corresponding subset $R[(q,\,q,\,\dots)]$.
> - Let $\mathcal{R}=\{ R[x]: x \in CS(\mathbb{Q}) \}$.

Our goal is to rigorously show $\mathcal R$ is the tried and true $\mathbb{R}$ that we have worked with since childhood. We first focus on the obvious steps, that is, we define: *equality*, *addition*, *order*, and *multiplication* on $\mathcal R$. Then, we show that this $\mathcal R$ behaves exactly as $\mathbb{R}$!
### Equality
We break this into a two step process, first we define equivalence in $CS(\mathbb{Q})$ and then we show that for any $x\in CS(\mathbb{Q})$, $R[x]$ forms an equivalence class.
> [!definition]
> Two Cauchy sequences $x,x'\in CS(\mathbb{Q})$ are related if $(x'_{n}-x_{n})\to 0$, and we write $x\sim x'$.

For this relation to hold as an equality, we must show that this is an equivalence relation.

> [!theorem]
> For $x,x'\in CS(\mathbb{Q})$, $x\sim x'$ is an equivalence relation.

> [!proof]+
> I want to show that $\sim$ is *reflexive*, *symmetric*, and *transitive*. Reflexivity and symmetry follow immediately from the definition. Thus, I only show transitivity.
> 
> Let $x,y,z\in CS(\mathbb{Q})$. Suppose $x\sim y$ and $y\sim z$. Namely, $(x_{n}-y_{n})\to 0$ and $(y_{n}-z_{n})\to 0$. I want to show $(x_{n}-z_{n})\to{0}$.
> 
> But for any $\epsilon>0$, we can
> - Conjure $N_{1}\in \mathbb{N}$ such that $n\geq N_{1}$ implies $|x_{n}-y_{n}|<\epsilon/2$.
> - Summon $N_{2}\in \mathbb{N}$ such that $n\geq N_{2}$ implies $|y_{n}-z_{n}|<\epsilon/2$
> 
> Consequently, for any $n\geq\max\{ N_{1},\,N_{2} \}$, we have $$|x_{n}-z_{n}|\leq |x_{n}-y_{n}|+|y_{n}-z_{n}|<\epsilon\,.$$ Therefore, $\sim$ is an equivalence relation. QED.

This defines an equality between two Cauchy sequences. But notice our definition of $R[x]$ is exactly the set of all Cauchy sequences equivalent to a given $x\in CS(\mathbb{Q})$. Therefore, $R[x]$ is an equivalence class of $x$.
$$
R[x]=\{ x'\in CS(\mathbb{Q}):x\sim x' \}
$$
With this in mind, we have some immediate consequences:
- For any $x \in CS(\mathbb{Q})$, we have $x \in R[x]$.
- For any $x,y\in CS(\mathbb{Q})$, we have $R[x]\cap R[y] \iff R[x]=R[y]$.

Hence, we have finished our job. That is, we have defined what it means to be equal in $\mathcal R$.
### Addition
We first define addition in $CS(\mathbb{Q})$ and then extend to addition in $\mathcal R$.
> [!definition]
> Define $+:CS(\mathbb{Q})\times CS(\mathbb{Q})\to CS(\mathbb{Q})$ by $(x,y)\mapsto x+y$.

Notice that this definition makes sense only because the sum of two Cauchy sequences is also Cauchy. Intuitively, the extension to $\mathcal R$ is $R[x]+R[y]=R[x+y]$. But we don't know if this operation is independent of the chosen representative.

> [!theorem]
> For $x,x',y,y'\in CS(\mathbb{Q})$, if $x'\in R[x]$ and $y'\in R[y]$, then $R[x+y]=R[x'+y']$.

> [!proof]+
> Let $x,x',y,y'\in CS(\mathbb{Q})$. Suppose $x'\in R[x]$ and $y'\in R[y]$. I want to show $R[x+y]=R[x'+y']$.
> 
> Since $(x-x')\to{0}$ and $(y-y')\to 0$, we have $(x+y)-(x'+y')\to {0}$. Thus, $x'+y'\in R[x+y]$.
> 
> Additionally, by a previous consequence, since $R[x+y] \cap R[x'+y']\neq \emptyset$, we know $R[x+y]=R[x'+y']$. QED.

> [!important] Remark
> This shows a neat way of avoiding the traditional method of proving set equalities. In other words, to show two equivalence classes are equal, just find a common element!

Now that addition makes sense in $\mathcal R$, let's formally define it.

> [!definition]
> Define $+:\mathcal R^2\to \mathcal R$ by $R[x]+R[y]=R[x+y]$.

We can show that $(\mathcal R,+)$ forms an *Abelian group*. Namely, it has a bunch of properties: *closure*, *commutativity*, *associativity*, *additive identity*, *additive inverse*. These properties are tedious to prove and not very fruitful to prove, so I omit the proof. In fact, the toughest one to prove is closure, but we just did that above. So, just know that these familiar properties can be used freely from now on.
### Order
Much like addition, we first define an relation in $CS(\mathbb{Q})$ and then extend to $\mathcal R$. But now for this relation to be called an order it must satisfy some other properties.
> [!definition]
> For $x,y\in CS(\mathbb{Q})$, we say $x<y$ if and only if $$\exists r>0 ,\,N\in \mathbb{N}:\forall n>N,\, x_{n}+r<y_{n}\,.$$

Now we show that the relation $<$ can be extended to $\mathcal R$ in the expected manner. That is, regardless of the chosen representative, we will always have the expected inequality.

> [!theorem]
> Let $x,y\in CS(\mathbb{Q})$ such that $x<y$. For any $x'\in R[x]$ and $y'\in R[y]$, we have $x'<y'$.

> [!proof]+
> Let $x,y\in CS(\mathbb{Q})$ such that $x<y$. Also let $x'\in R[x]$ and $y'\in R[y]$. Namely, we have $(x'_{n}-x_{n})\to 0$ and $(y'_{n}-y_{n})\to 0$. I want to show $x'_{n}<y_{n}'$.
> 
> - From $x<y$, craft $r>0$ and $N_{r}\in \mathbb{N}$ such that $n>N_{r}$ implies $x_{n}+r<y_{n}$.
> - From $(x_{n}-x'_{n})\to 0$, conjure $N_{x}\in \mathbb{N}$ such that $n>N_{x}$ implies $|x_{n}-x_{n}'|<r/3$. Notably, we have $x_{n}'-x_{n}<r/3$.
> - From $(y_{n}-y'_{n})\to 0$, summon $N_{y}\in \mathbb{N}$ such that $n>N_{y}$ implies $|y_{n}-y_{n}'|<r/3$. Notably, we have $y_{n}-y_{n}'<r/3$.
> 
> Now, I can pick $r'=r/3$ and let $n>\max\{ N_{r},\,N_{x},\,N_{y} \}$. Consequently, we have $$(x_{n}+r)+(x_{n}'-x)+(y_{n}-y_{n}')< (y_{n})+\left(  \frac{r}{3} \right) + \left(  \frac{r}{3} \right)\,.$$ Namely, we have $x_{n}'+r'<y_{n}'$, as desired. QED.

Therefore, it makes sense to define $R[x]<R[y]$ if and only if for any $x' \in R[x]$ and $y'\in R[y]$, we have $x'<y'$. Thus the relation $<$ is well defined on $\mathcal R$. However, we are yet to show that this relation is an *order*, that is, $\mathcal R$ forms an *ordered set* ([[Ordered Sets]]). 

> [!theorem]
> The relation $<$ on $\mathcal R$ is an *order*.

> [!proof]+
> Let $x,y\in CS(\mathbb{Q})$. 
> 
> ---
> 
> I first demonstrate *trichotomy*. That is, I want to show one and only one of the following holds: $R[x]<R[y]$, $R[x]=R[y]$, or $R[x]>R[y]$.
> 
> Suppose $R[x]=R[y]$. I want to show that $R[x]\not<R[y]$, so let $r>0$ and $N\in \mathbb{N}$. From $x\sim y$, conjure $N'\in \mathbb{N}$ such that for any $n>N'$, we have $x_{n}-y_{n} \leq |x_{n}-y_{n}|<r/2$. Then if we choose $n'=\max{\{ N',N \}}+1$, we have $x_{n}+r> x_{n}-\frac{r}{2}\geq y_{n}$. So $R[x]\not<R[y]$. Symmetrically, we can show $R[x]\not>R[y]$. Therefore, if $R[x]=R[y]$, the other two can not hold.
> 
> Suppose $R[x]<R[y]$. It is clear that $R[x]\not>R[y]$, so, I want to show $R[x]\not=R[y]$. It suffices to show $x\not\in R[y]$. So grab $r>0$ and $N_{r}\in \mathbb{N}$ such that for any $n>N_{r}$, we have $x_{n}+r<y_{n}$. Then since, $r<y_{n}-x_{n}$ for any $n>N_{r}$, we can not have $(y_{n}-x_{n})\to 0$. Namely, $x \not\in R[y]$.
> 
> Symmetric to the previous case, we know that if $R[x]>R[y]$, the other two relations can not hold.
> 
> ---
> 
> Now, we show transitivity. Suppose $R[x]<R[y]$ and $R[y]<R[z]$. I want to show $R[x]<R[z]$.
> - From $R[x]<R[y]$, get $r_{1}>0$ and $N_{1}\in \mathbb{N}$ such that $n>N_{1}$ implies $x_{n}+r_{1}<y_{n}$.
> - From $R[y]<R[z]$, get $r_{2}>0$ and $N_{2}\in \mathbb{N}$ such that $n>N_{2}$ implies $y_{n}+r_{2}<z_{n}$.
> 
> Consequently, picking $r=r_{1}$ and letting $n>\max\{ N_{1},\,N_{2} \}$, we have $x_{n}+r_{1}<z_{n}$, as desired.
> 
> ---
> 
> Lastly, we show the $<$ is *irreflexive*. Let $x \in CS(\mathbb{Q})$. I want to show that $R[x]\not<R[x]$. So let $r>0$ and $N\in \mathbb{N}$. For if we then choose $n=N+1$, we have $x_{n}+r\geq x_{n}$. So, $R[x]\not<R[x]$, as desired. QED. 
> 
> ---
> 
> Hence, $<$ forms an order on $\mathcal R$. QED.

Therefore, $\mathcal R$ is now an ordered set. Let us construct some useful properties to use freely.

> [!theorem]
> Let $a,b\in CS(\mathbb{Q})$. If $R[a]<R[b]$, then there exists $N\in \mathbb{N}$ such that $\Phi(a_{N})<R[b]$.

> [!proof]+
> Let $a,b\in CS(\mathbb{Q})$ such that $R[a]<R[b]$. I want to find $N\in \mathbb{N}$ such that $\Phi(a_{N})<R[b]$
> - From $a<b$, craft $r_{1}>0$ and $N_{1}\in \mathbb{N}$ such that $n>N_{1}$ implies $a_{n}+r_{1}<b_{n}$.
> - Since $b$ is Cauchy, summon $N_{2}\in \mathbb{N}$ such that $m,n>N_{2}$ implies $|b_{n}-b_{m}|<r_{1}/2$.
> 
> Choose $r=\frac{r_{1}}{2}$ and $N=\max\{ N_{1},\,N_{2} \}$. Then, for any $m>N$, $$a_{N}+r_{1}<b_{N}<b_{m}+\frac{r_{1}}{2}\,.$$ So, $a_{N}+r<b_{m}$. Namely, $\Phi(a_{N})<R[b]$, as desired. QED.

So, we can always find a constant rational Cauchy sequence *below* any other fixed Cauchy sequence. Symmetrically, we can find any rational Cauchy sequence above any other fixed sequence.
### Multiplication
Same story, we first define $x\cdot y$ in $CS(\mathbb{Q})$, and then see to it that the extension holds in $\mathcal R$.

> [!definition]
> For any $x,y\in CS(\mathbb{Q})$, we define $x\cdot y$  to be the sequence obtained by component wise multiplication. Often, we omit the $\cdot$ symbol.

Note that this definition of multiplication makes sense because the product of two Cauchy sequences is also Cauchy. Now, we want to define the product in $\mathcal R$ as $R[x]\cdot R[y]=R[xy]$ but first we have to make sure this operation makes sense.

> [!theorem]
> Let $x,x',y,y'\in\mathcal R$. If $R[x]=R[x']$ and $R[y]=R[y']$, then $R[xy]=R[x'y']$.

> [!proof]+
> Let $x,x',y,y'\in\mathcal R$ such that $R[x]=R[x']$ and $R[y]=R[y']$. It suffices to show $xy\in R[x'y']$. Namely, I want to show $(x_{n}y_{n}-x_{n}'y_{n}')\to{0}$.
> 
> Since every Cauchy sequence is bounded, get positive rational upper bounds $M_{y}$ for $y_{n}$ and $M_{x'}$ for $x_{n}'$. Therefore, $$|x_{n}y_{n}-x_{n}'y_{n}'| = |y_{n}(x_{n}-x_{n}')+x_{n}'(y_{n}-y_{n}')|\leq M_{y}|x_{n}-x_{n}'|+M_{x'}|y_{n}-y_{n}'|\,.$$
> And because the right side converges to $0$, by squeeze theorem, we know $x_{n}y_{n}-x_{n}'y_{n}'\to {0}$. So, $x'y'\in R[xy]$ and therefore $R[x'y']=R[xy]$. QED.

Now that our intuitive definition will make sense, let's formally define it. 

> [!definition]
> Define the product operation $\cdot : \mathcal R^2\to\mathcal R$ by $R[x]\cdot R[y]=R[xy]$.

It can be shown that $(\mathcal R\setminus \{ \Phi(0) \},\,\cdot)$ forms an Abelian group. That is, we obtain most of the familiar properties of multiplication: *closure*, *commutativity*, *associativity*, *multiplicative identity*, and *multiplicative inverse*.

### Distribution ==(NOT COMPLETE)==

### Order Completeness ==(NOT COMPLETE)==
For this section, let Greek letters denote elements of $\mathcal R$.
> [!theorem]
> $\mathcal R$ has the *least-upper-bound property*.

> [!proof]
> Let $A$ be a non empty subset of $\mathcal R$ bounded above by some $\mu\in\mathcal R$. I want to show there exists $\beta \in\mathcal R$ such that
> - $\beta$ is an upper bound of $A$, and
> - for any $\gamma<\beta$, $\gamma$ is not an upper bound of $A$.
> 
> For each $n\in \mathbb{N}$, define $$S_{n}=\left\{  \frac{k}{2^n}: k \in \mathbb{Z},\,\alpha\leq \Phi\left( \frac{k}{2^n} \right),\,\forall\alpha\in A  \right\}\quad\text{and}\quad b_{n}=\min(S_{n})\,.$$
> It is sensible to take the minimum of $S_{n}$ because of the following:
> - $S_{n} \neq \emptyset$: Notice that there must exist some $r\in \mathbb{Q}$ such that $\mu<\Phi(r)$. So, indeed the set of all upper bounds for $A$ in $\mathcal R$ includes $\Phi(s)$ for $s\geq r$. Thus, $S_{n}$ is not empty.
> - For any $\alpha\in A$, there is a rational number $\Phi(q)<\alpha$. Since $S_{n}$ is a nonempty discrete set that is bounded below, $S_{n}$ must have a smallest element.
> 
> Let us take notice of two important properties for each $n$:
> 
> - $\forall \alpha \in A$, we have $\alpha\leq \Phi(b_{n})$,
> - $\exists \alpha \in A$ such that $\alpha > \Phi\left( b_{n}-\frac{1}{2^n} \right)$.
> 
> Hence, it is sensible to take the minimum of each $S_{n}$. Now we construct the sequence $b=(b_{1},\,b_{2},\,b_{3},\,\dots)$, and show that $b$ is Cauchy. In other words, we want to show that $b\in CS(\mathbb{Q})$.
> 
> ---
> 
> Since $S_{n}\subseteq S_{n+1}$ for all $n$, we have $$b_{n}\geq b_{n+1}\geq b_{n}-\frac{1}{2^{n+1}}\,.$$ Namely, $1/2^{n+1}\geq b_{n}-b_{n+1}$. Then, we have $$b_{n}-b_{n+p}= (b_{n}-b_{n+1})+(b_{n+1}-b_{n+2})+\dots+(b_{n+p+1}-b_{n+p})\leq \frac{1}{2^{n+1}}+\dots+\frac{1}{2^{n+p}}\,.$$ So, $b_{n}-b_{n+p}\leq 1/2^n$. Therefore, if given $\epsilon>0$, picking $N$ such that $2^{-N}<\epsilon$ shows that $b$ is Cauchy. Next, we show that $R[b]$ is the least upper bound of $A$.
> 
> ---
> 
> Let $c\in CS(\mathbb{Q})$ and let $\gamma=R[c]$. Suppose $\gamma<\beta$.
> - Conjure $r>0$ and $N_{1} \in \mathbb{N}$ such that $n>N_{1}$ implies $c_{n}+r<b_{n}$.
> - Summon $N_{2} \in \mathbb{N}$ such that $2^{-N_{2}}<r/2$.
> 
> Let $N=\max\{ N_{1},N_{2} \}$ and $n>N$. Consequently, 
> 
> 

## Dedekind's Cuts ==(NOT COMPLETE)==
### Step 1: *$R$ as cuts*
The members of $R$ will be the set of all cuts of $Q$. A cut is defined as any subset $\alpha$ of $Q$ such that:

1. $\alpha$ is not empty and $\alpha\neq Q$
2. If $p \in\alpha$, $q\in Q$, and $q<p$, then $q\in\alpha$
3. If $p \in\alpha$, then there exists $r \in\alpha$ such that $p<r$

The letters $p,\,q,\,r,\,\dots$ will aways denote rational numbers and $\alpha,\,\beta,\,\gamma,\,\dots$ will denote *cuts*. Note that $(2)$ implies that cuts are *downward closed* and $(3)$ implies $\alpha$ has *no largest member*. $(2)$ also implies the following statements:

- If $p \in\alpha$ and $q\not\in\alpha$, then $p<q$
- If $r \not\in \alpha$ and $r<s$ then $s\not\in \alpha$
### Step 2: $R$ *is ordered*
Define the relation $\alpha<\beta$ on $R$ to mean $\alpha$ is a *proper subset* of $\beta$. We now want to show that this relation is an order.

> [!tip] Recall
> Let $S$ be a set. An *order* on $S$ is a relation, denoted by $<$, with the following two properties:
> - If $x\in S$ and $y\in S$, then one and only one of the following statements is true: 
> 	- $x<y$ 
> 	- $x=y$
> 	- $y<x$
> - If $x,\,y,\,z \in S$ where $x<y$ and $y<z$, then $x<z$.

To show the first property, we can prove that when two fail, the other must hold:
- Suppose $\alpha \not < \beta$ and $\alpha \neq \beta$. $\alpha \not < \beta$ means $\alpha \not \subset \beta$ or $\alpha=\beta$. Since $\alpha\neq \beta$, we can conclude $\alpha \not \subset \beta$. Namely, there exists $a\in\alpha$ such that $a\not\in\beta$. But $a \not\in\beta$ implies that for any $b\in\beta$, $b<a$. And since every element of $\beta$ is less than $a$, $\beta$ is a proper subset of $\alpha$, that is, $\beta<\alpha$.
- The case with $\alpha\not > \beta$ and $\alpha \neq \beta$ is similarly shown.
- Suppose $\alpha \not < \beta$ and $\alpha\not > \beta$. $\alpha \not < \beta$ means $\alpha \not \subset \beta$ or $\alpha=\beta$, while $\alpha\not > \beta$ means $\alpha \not \subset \beta$ or $\alpha=\beta$. 
	- If $\alpha=\beta$, we are done.
	- If $\alpha\neq\beta$, then $\alpha\not \subset\beta$ and $\beta \not \subset\alpha$. Which contradicts $(2)$.

The second property is clear because a proper subset of a proper subset is a proper subset. Hence, $R$ is an ordered set. QED.

### Step 3: $R$ *has the least-upper-bound property*
Since we have established that $R$ is an ordered set, we now want to show it has the *least-upper-bound property*.

> [!tip] Recall
> An ordered set $S$ is said to have the *least-upper-bound property* if the following is true:
> - If $E\subset S$, $E$ is not empty, and $E$ is *bounded above*, then $\text{sup }E$ exists in $S$.

Let $A\subset R$ such that $A$ is not empty and bounded above. Let $\gamma$ denote the union of all $\alpha \in A$. I want to show $\text{sup }A=\gamma$.
- Since for any $\alpha \in A$, we have $\alpha \subset\gamma$, we can conclude $\gamma$ is an upper bound of $A$.
- Let $\beta \in R$ such that $\beta<\gamma$. Then, there exists $p \in\gamma$ such that $p\not\in\beta$. Since $p \in\gamma$, there exists an $\alpha \in A$ such that $p \in\alpha$. Since $p \in\alpha$ and $p\not\in \beta$, for any $b\in\beta$, $b<p$; hence, $\beta<\alpha$. That is $\beta$ is not an upper bound of $A$.
Therefore, $\text{sup }A=\gamma$ as desired. QED.

### Step 4: *Addition on* $R$
We want to construct a rule for addition on $R$ that is both intuitive and obeys the field ([[Fields]]). Consider the following construction:

- If $\alpha \in R$ and $\beta \in R$, we define the sum $\alpha+\beta$ to be the set of all sums $s+r$, where $s \in\alpha$ and $r\in\beta$. Namely, $\alpha+\beta=\{ r+s:r \in \alpha,\,s\in\beta \}$.
- We define $0^*$ to be the cut with all negative rationals.

Now we verify that the above addition on $R$ obeys the addition axioms.

> [!important] Addition Axioms
> - If $x \in F$ and $y \in F$, then their sum $x + y$ is in $F$.
> - Addition is *commutative*: $x + y = y + x$ for all $x, y \in F$.
> - Addition is *associative*: $(x + y) + z = x + (y + z)$ for all $x, y, z \in F$.
> - $F$ contains an element $0$ such that $0 + x = x$ for every $x \in F$.
> - To every $x \in F$ corresponds an element $-x \in F$ such that $x + (-x) = 0$.

***Closure:*** Let $\alpha,\beta \in R$. I want to show $\alpha+\beta \in R$.
- $\alpha+\beta$ is not empty because $\alpha$ and $\beta$ are not empty. Take $r'\not\in \alpha$ and $s'\not\in\beta$. Then $r'+s'>r+s$ for any $r\in\alpha$ and $s \in\beta$. Then since $r'+s' \not\in \alpha+\beta$, we know $\alpha+\beta\neq Q$.
- Let $p \in \alpha+\beta$ and $q\in Q$ such that $q<p$. By definition, there exists $r \in\alpha$ and $s \in\beta$ such that $p=r+s$. Since $q-s<r$ and $q-r<s$, we know $q-s \in\alpha$. Consequently, $q=(q-s)+s \in\alpha+\beta$.
- Let $p \in\alpha+\beta$. Then $p=r+s$ with $r \in\alpha$ and $s \in\beta$. But we also have $r'\in\alpha$ and $s'\in\beta$ such that $r<r'$ and $s<s'$. So we have $r'+s'\in \alpha+\beta$ such that $p<r'+s'$.
This shows that $\alpha+\beta$ is a cut. QED.

***Commutativity:*** Let $\alpha,\beta \in R$. I want to show $\alpha+\beta=\beta+\alpha$. But since members of $Q$ commute, $s+r=r+s$ for any $r,s \in Q$, so do members of $R$. QED.

***Associativity:*** Once again follows from the properties of $Q$. QED.

***Additive identity:*** Let $\alpha \in R$ and let $0^*$ be defined as above. I want to show $\alpha+0^*=\alpha$.
- $\boxed\subseteq$ Let $p \in\alpha+0^*$. Then there exists $r \in\alpha$ and $s \in0^*$ such that $p=r+s$. But since $r+s<r$, $r+s \in\alpha$. Namely, $p \in\alpha$.
- $\boxed{\supseteq}$ Let $p \in\alpha$. Then there exists $r \in\alpha$ such that $p<r$. Since $p - r < 0$, we know $p-r\in0^*$. Thus $p=r+(p-r) \in\alpha+0^*$. QED.

***Additive inverse:*** Let $\alpha \in R$. Let $\beta$ denote the set of all $p$ with the following property:
- There exists $r>0$ such that $-p-r\not\in \alpha$.
In other words, some rational number smaller than $-p$ fails to be in $\alpha$.