> [!question] Question 1
> Prove or disprove: For each $n \in \mathbb{N}$, $n^2-n+41$ is prime.

> [!proof]+ Answer
> For $n=41$, we have $n^2-n+41=41^2$, which is not prime because it is a square. Therefore, the statement is false. QED.

> [!question] Question 2
> If $A$, $B$, and $C$ are sets, prove that
> - $A\cap(B \cup C)=(A\cap B)\cup(A\cap C)$
> - $C\setminus(A\cup B)=(C\setminus A)\cap(C\setminus B)$
> - $C\setminus(A\cap B)=(C\setminus A)\cup(C\setminus B)$

> [!proof]+ Answer
> Let $A$, $B$, and $C$ be sets.
> 
> - $\boxed{\subseteq}$ Let $x \in A\cap(B \cup C)$. Then, we know $x \in A$. But we can have $x \in B$ or $x \in C$.
> 	- If $x \in B$, then $x \in A \cap B$.
> 	- If $x \in C$, then $x \in A \cap C$.
> - $\boxed{\subseteq}$ Let $x \in (A\cap B)\cup(A\cap C)$. In any case, we know $x \in B \cup C$ and $x \in A$. Namely, $x \in A\cap(B \cup C)$.
> 
> Hence, $A\cap(B \cup C)=(A\cap B)\cup(A\cap C)$, as desired. QED.
> 
> ---
> 
> Let $A$, $B$, and $C$ be sets.
> 
> - $\boxed{\subseteq}$ Let $x \in C\setminus(A\cap B)$. Then $x \in C$ and $x \in(A\cup B)^c$. That is, $x \in A^c$ and $x \in B^c$. Hence, by definition, $x \in (C\setminus A)\cap (C\setminus B)$.
> - $\boxed{\subseteq}$ Let $x \in (C\setminus A)\cap(C\setminus B)$. Then we know, $x \in C$ and $x \in A^c$ and $x \in B^c$. So, $x \in (A^c \cap B^c)$. Hence, $x \in C\setminus(A\cup B)$.
> 
> Therefore, $C\setminus(A\cup B)=(C\setminus A)\cap(C\setminus B)$, as desired. QED.
> 
> ---
> 
> Let $A$, $B$, and $C$ be sets.
> 
> - $\boxed{\subseteq}$ Let $x \in C\setminus(A\cap B)$. Then $x \in C$ and $x \in(A\cap B)^c$. That is, $x \in (A^c\cup B^c)$. Hence, by definition, $x \in (C\setminus A)\cup (C\setminus B)$.
> - $\boxed{\subseteq}$ Let $x \in (C\setminus A)\cup (C\setminus B)$.
> 	- If $x \in C \setminus A$, then $x \in C$ and $x \in A^c$. Clearly, $x \in(A\cap B)^c$. So, $x \in C\setminus(A\cap B)$
> 	- If $x \in C \setminus B$, then $x \in C$ and $x \in B^c$. Clearly, $x \in(A\cap B)^c$. So, $x \in C\setminus(A\cap B)$.
> 
> Therefore, $C\setminus(A\cap B)=(C\setminus A)\cup (C\setminus B)$, as desired. QED.

> [!question] Question 3
> Let $f : A \to B$. Let $C, C_{1}, C_{2}$ be subsets of $A$, and let $D$ be a subset of $B$. Prove:
> - If $f$ is one-to-one, then $f(C_{1}\cap C_{2}) = f(C_{1})\cap f(C_{2})$.
> - If $f$ is 1-1, then $f^{-1}(f(C)) = C$.
> - If $f$ is onto, then $f(f^{-1}(D)) = D$.

> [!proof]+ Answer
> Let $A$ and $B$ be sets and $f : A \to B$. Also let $C_{1}, C_{2}$ be subsets of $A$. Suppose $f$ is one-to-one. I want to show $f(C_{1} \cap C_{2})=f(C_{1}) \cap f(C_{2})$.
> 
> If $C_{1}$ or $C_{2}$ were empty, the equality would always hold. So suppose they are both not empty.
> 
> - $\boxed{\subseteq}$ Let $y \in f(C_{1} \cap C_{2})$. Then, there exists a unique $x \in (C_{1}\cap C_{2})$ such that $y=f(x)$. We know, $x \in C_{1}$ and $x \in C_{2}$. But this means that $f(x) \in f(C_{1})$ and $f(x) \in f(C_{2})$. That is, $y \in f(C_{1})\cap f(C_{2})$.
> - $\boxed{\supseteq}$ Let $y \in f(C_{1}) \cap f(C_{2})$. Consequently, there exists $x_{1}\in C_{1}$ such that $y=f(x_{1})$ and there exists $x_{2}\in C_{2}$ such that $y=f(x_{2})$. But since $f$ is injective, we know $x_{1}=x_{2}$, call them both $x$ now. Therefore, $x \in C_{1} \cap C_{2}$ and $f(x)\in f(C_{1}\cap C_{2})$. That is, $y \in f(C_{1}\cap C_{2})$.
> 
> This means that $f(C_{1} \cap C_{2})=f(C_{1}) \cap f(C_{2})$, as desired. QED.
> 
> ---
> 
> Let $A$ and $B$ be sets and $f : A \to B$. Also let $C \subseteq A$. Suppose $f$ is one-to-one. I want to show $f^{-1}(f(C))=C$.
> 
> If $C=\emptyset$, then the equality holds. So suppose $C$ is not empty.
> 
> - $\boxed{\subseteq}$ Let $x \in f^{-1}(f(C))$. Then there exists a $y \in f(C)$ such that $f(x)=y$. Since, $y \in f(C)$ we know there exists $x'\in C$ such that $y=f(x')$. But because $f$ is injective, it must be that $x=x'$. Hence, $x \in C$.
> - $\boxed{\supseteq}$ Let $x \in C$. Consequently, $f(x)\in f(C)$. By the definition of pre-image, we know $x \in f^{-1}(f(C))$.
> 
> Hence, $f^{-1}(f(C))=C$, as desired. QED.
> 
> ---
> 
> Let $A$ and $B$ be sets and $f : A \to B$. Also let $D \subseteq B$. Suppose $f$ is onto. I want to show $f(f^{-1}(D))=D$.
> 
> If $D=\emptyset$, then the equality holds. So suppose $D$ is not empty.
> 
> - $\boxed{\subseteq}$ Let $y \in f(f^{-1}(D))$. Then there has to exist $x \in f^{-1}(D)$ such that $f(x)=y$. Since $x \in f^{-1}(D)$, we know $f(x)\in D$. That is, $y \in D$.
> - $\boxed{\subseteq}$ Let $y \in D$. Since $f$ is onto, there exists $x \in f^{-1}(D)$ such that $f(x)=y$. By definition, $f(x)\in f(f^{-1}(D))$, so $y \in f(f^{-1}(D))$.
> 
> Hence $f(f^{-1}(D))=D$, as desired. QED.

> [!question] Question 5
> Prove that there is no $(a,b) \in \mathbf{Z}\times \mathbf{Z}$ for which $a^{2}=4b+3$.

> [!proof]+ Answer
> We first show that the square of any integer is always $0$ or $1$ under mod $4$. Let $n \in \mathbf{Z}$.
> - If $n$ is even, then we write $n=2k$ for some $k \in \mathbf{Z}$. Consequently, $n^{2}=4k^{2}\equiv 0\,(\text{mod } 4)$.
> - If $n$ is odd, then we write $n=2k+1$ for some $k \in \mathbf{Z}$. Consequently, $n^{2}=4k^{2}+4k+1\equiv 1\,(\text{mod } 4)$.
> 
> So $n^2$ is always $0$ or $1$ under mod $4$.
> 
> Now let $(a,b)\in \mathbf{Z}\times \mathbf{Z}$. Consequently, $a^2\equiv 0 \,(\text{mod }4)$ or $a^2\equiv 1 \,(\text{mod }4)$. But $4b+3\equiv 3 \,(\text{mod }4)$, so $a^{2}\neq 4b+3$. QED.

> [!question] Question 5
> Prove that there is no $(a,b) \in \mathbf{Z}\times \mathbf{Z}$ for which $a^{2}=4b+3$.

> [!proof]+ Answer
> Let $f: A\to B$ and $g: B\to C$. Suppose $f$ and $g$ are both injective. I want to show $g \circ f$ is also injective. So, let $x_{1},x_{2} \in A$ such that $(g\circ f)(x_{1})=(g\circ f)(x_{2})$. 
> 
> By definition, we can rewrite this equation as $g(f(x_{1}))=g(f(x_{2}))$. Because $g$ is injective, we know $f(x_{1})=f(x_{2})$. Similarly, evoking the injectivity of $f$, we have $x_{1}=x_{2}$. Therefore, $g\circ f$ is also injective. QED.
> 
> ---
> 
> Let $f: A\to B$ and $g: B\to C$. Suppose $g \circ f$ is injective. I want to show $f$ is also injective. So, let $x_{1},x_{2} \in A$ such that $f(x_{1})=f(x_{2})$.
> 
> Since $f(x_{1}),f(x_{2})\in B$, we can put them through $g$, namely, $g(f(x_{1}))=g(f(x_{2}))$. That is, $\left( g\circ f \right)(x_{1})=\left( g\circ f \right)(x_{2})$. And since $g\circ f$ is injective, we must have $x_{1}=x_{2}$, as desired. Therefore, $f$ is injective. QED.
> 
> ---
> Let $f: A\to B$ and $g: B\to C$. Suppose $g \circ f$ is injective and $f$ is surjective. I want to show that $g$ is injective. So, let $b_{1},b_{2} \in B$ such that $g(b_{1})=g(b_{2})$.
> 
> Since $f$ is onto, there exists $a_{1},a_{2}\in A$ such that $b_{1}=f(a_{1})$ and $b_{2}=f(a_{2})$. Also because $(g\circ f)(a_{1})=(g\circ f)(a_{2})$, we know $a_{1}=a_{2}$.
> 
> From the last proposition, we know that $f$ must also be injective. Thus, $a_{1}=a_{2}$ implies that $f(a_{1})=f(a_{2})$. That is, $b_{1}=b_{2}$. Hence, $g$ is also injective. QED.
> 
> ---
> 
> Consider $A=\{ a_{1},\,a_{2} \}$, $B=\{ b_{1},\,b_{2},\,b_{3} \}$, and $C=\{ c_{1},\,c_{2},\,c_{3} \}$.
> - Define $f:A\to B$ by $f(a_{i})=b_{i}$ for $i \in \{ 1,2 \}$.
> - Define $g:B\to C$ by $g(b_{j})=c_{j}$ for $j \in \{ 1,2 \}$ and $g(b_{3})=c_{2}$.
> 
> By construction, the composition $g \circ f:A\to C$ is defined by $g\circ f (a_{k})=c_{k}$ for $k \in \{ 1,2 \}$. This composition is injective yet $g$ is not injective because $b_{2}\neq b_{3}$ yet $f(b_{2})=f(b_{3})$.
  


> [!proof]+ Answer
> 
> Let $\alpha=\sqrt{ 2 }/2$ and $p/q$ be a rational in $(0,1)$.
> 
> Suppose, for contradiction, that $\alpha \in \left( \frac{p}{q}-\frac{1}{4q^{2}},\,\frac{p}{q}+\frac{1}{4q^{2}}  \right)$. This is equivalent to saying $$\left| \frac{\sqrt{ 2 }}{2}-\frac{p}{q}\right| < \frac{1}{4q^{2}}\,.$$ Taking the common denominator and multiplying by the conjugate, we find that $$|{q^2-2p^2}| < \frac{{\sqrt{ 2 }q+2p}}{4q}=\frac{1}{2} \left( \alpha+\frac{p}{q} \right)\,.$$ We can bound $| q^{2}-2p^{2}|$ from below by noticing $q^{2}-2p^{2}\in \mathbf{Q}$ and $q^{2}-2p^{2}\neq 0$. So, we must have $1\leq| q^{2}-2p^{2}|$. Consequently, $$1< \frac{1}{2}\left(\alpha+ \frac{p}{q} \right)\,.$$ Also, since $\alpha<1$ and $p/q<1$, we can say $$\alpha+\frac{p}{q} < 1+\frac{p}{q}<2\,.$$ But this implies $$\frac{1}{2}\left( \alpha + \frac{p}{q} \right) < 1\,.$$
> Hence, $\alpha \not\in \left( \frac{p}{q}-\frac{1}{4q^{2}},\,\frac{p}{q}+\frac{1}{4q^{2}}  \right)$. QED.



