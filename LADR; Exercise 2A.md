> [!question] Exercise 1
> Find a list of four distinct vectors in $\mathbf{F}^3$ whose span equals $$\{ (x,y,z)\in \mathbf{F}^3 :x+y+z=0\}\,.$$

> [!proof] Answer
> Consider the four vectors: $(1,-1,0),\,(0,0,0),\,(2,1,-3),\,(-1,0,1)$. I want to show $$\{ (x,y,z)\in \mathbf{F}^3 :x+y+z=0\}=\text{span}\left((1,-1,0),\,(0,0,0),\,(2,1,-3),\,(-1,0,1)\right)\,.$$
> 
> - $\boxed{\subseteq}$ Let $v\in \{ (x,y,z)\in \mathbf{F}^3 :x+y+z=0\}$. Then there exists $x,y,z\in \mathbf{F}$ such that $x+y+z=0$. I want to show there exists $a_{1},\,\dots,\,a_{4}\in \mathbf{F}$ such that $$a_{1}(1,-1,0)+a_{2}(0,0,0)+a_{3}(2,1,-3)+a_{4}(-1,0,1)=(x,y,z)\,.$$ I pick $a_{1}=-y,\,a_{2}=a_{3}=0,a_{4}=z$. Consequently, $$-y(1,-1,0)+z(-1,0,1)=(-y-z,y,z)=(x,y,z)\,.$$
> - $\boxed{\supseteq}$ Clear. QED.

> [!question] Exercise 2
> Prove or give a counter example: If $v_{1},\,v_{2},\,v_{3},\,v_{4}$ spans $V$, then the list $$v_{1}-v_{2},\,v_{2}-v_{3},\,v_{3}-v_{4},\,v_{4}$$ also spans $V$.

> [!proof] Answer
> Let $v_{1},\,v_{2},\,v_{3},\,v_{4}$ span $V$. Consequently, for any $v\in V$, we know there exists $a_{1},\,\dots,\,a_{4}\in \mathbf{F}$  such that $$v=a_{1}v_{1}+a_{2}v_{2}+a_{3}v_{3}+a_{4}v_{4}\,.$$ I want to show there also exists a set of scalars $b_{1},\,\dots,\,b_{4}$ such that $$v=b_{1}(v_{1}-v_{2})+b_{2}(v_{2}-v_{3})+b_{3}(v_{3}-v_{4})+b_{4}v_{4}\,.$$ I choose $b_{1}=a_{1},\,b_{2}=a_{2}+b_{1},\,b_{3}=a_{3}+b_{2},\,b_{4}=a_{4}+b_{3}$. This makes the above equality hold. QED.

> [!question] Exercise 3
> Suppose $v_{1},\,\dots,\,v_{m}$ is a list of vectors in $V$. For $k\in \{ 1,\,\dots,\,m \}$, let $$w_{k}=v_{1}+\dots+v_{k}\,.$$ Show that $\text{span }(v_{1},\,\dots,\,v_{m})=\text{span }(w_{1},\,\dots,\,w_{m})$.

> [!proof] Answer
> Let $v_{1},\,\dots,\,v_{m}$ be a list of vectors in $V$ and for $k\in \{ 1,\,\dots,\,m \}$, let $$w_{k}=v_{1}+\dots+v_{k}\,.$$ I want to show $\text{span }(v_{1},\,\dots,\,v_{m})=\text{span }(w_{1},\,\dots,\,w_{m})$.
> 
> $\boxed{\subseteq}$ Let $v \in \text{span }(v_{1},\,\dots,\,v_{m})$. Then there exists scalars $a_{1},\,\dots,\,a_{m}\in \mathbf{F}$ such that $v=a_{1}v_{1}+\dots+a_{m}v_{m}$. I want to find a set of scalars $b_{1},\,\dots,\,b_{m}\in \mathbf{F}$ such that $v=b_{1}w_{1}+\dots+b_{m}w_{m}$. We can choose $b_{l}=a_{l}-a_{l+1}$ for $l\in \{ 1,\,\dots,\,m-1 \}$ and then $b_{m}=a_{m}$. This way the linear combination $v=b_{1}w_{1}+\dots+b_{m}w_{m}=a_{1}v_{1}+\dots+a_{m}v_{m}$.
> 
> $\boxed{\supseteq}$ Let $w\in\text{span }(w_{1},\,\dots,\,w_{m})$. Since $w_{1},\,\dots,\,w_{m}$ are each linear combinations of $v_{1},\,\dots,\,v_{m}$, so is $w$. QED. 

> [!question] Exercise 4
> - Show that a list of length one is linearly independent if and only if the vector is not $0$.
> - Show that a list of length two is linearly independent if and only if the vectors are not scalar multiples one another.

> [!proof] Answer
>  $\boxed{\implies}$ Suppose a list of length one is linearly independent. Also suppose, for the sake of contradiction, that the vector is not $0$. Consequently, the list would be linearly dependent.
>  
> $\boxed{\impliedby}$ Clear. QED.
> 
> ---
> 
> $\boxed{\implies}$ Let $v_{1},v_{2}\in V$. Suppose $v_{1},\,v_{2}$ is linearly independent in $V$. Also suppose, for the sake of contradiction, that the vectors are scalar multiples of one another.  Namely, $a_{1}v_{1}=v_{2}$. Then, clearly this list is linearly dependent because $a_{1}v_{1}-v_{2}=0$.
> 
> $\boxed{\impliedby}$ The proof is symmetric. QED.

> [!question] Exercise 5
> Find a number $t$ such that $(3,1,4),\,(2,-3,5),\,(5,9,t)$ is linearly dependent.

> [!proof] Answer
>  I pick $t=2$. Consequently, $3(3,1,4)-2(2,-3,5)=(5,9,2)$. Hence, the list is linearly dependent. QED.

> [!question] Exercise 6
> Show that the list $(2,3,1),\,(1,-1,2),\,(7,3,c)$ is linearly dependent in $\mathbf{F}^3$ if and only if $c=8$.

> [!proof] Answer
>  $\boxed{\implies}$ We can see that $(2,3,1)$ is not a scalar multiple of $(1,-1,2)$. Hence, for linear dependence we want to find $c$ such that $(7,3,c)$ can be written as a linear combination of the other two vectors. $$x\begin{bmatrix}2\\3\\1\end{bmatrix}+y\begin{bmatrix}1\\-1\\2\end{bmatrix}=\begin{bmatrix}7\\3\\ c \end{bmatrix}$$ By solving the system of linear equations we can see $c=8$.
>  
>  $\boxed{\impliedby}$ $2(2,3,1)+3(1,-1,2)=(7,3,8)$. Hence, the list is linearly dependent. QED.

> [!question] Exercise 9
> Prove or give a counter example: If $v_{1},v_{2},\,v_{3},\,\dots,\,v_{m}$ is a linearly independent list of vectors in $V$, then $$5v_{1}-4v_{2},\,v_{2},\,v_{3},\,\dots,\,v_{m}$$ is linearly independent.

> [!proof] Answer
>  Suppose $v_{1},v_{2},\,v_{3},\,\dots,\,v_{m}$ is a linearly independent list of vectors in $V$. Consequently, the only scalars $a_{1},\,\dots,\,a_{m}\in \mathbf{F}$ that satisfy $$a_{1}v_{1}+\dots+a_{m}v_{m}=0\,,$$ is $a_{1}=\dots a_{m}=0$.
>  
>  To show that $5v_{1}-4v_{2},\,v_{2},\,v_{3},\,\dots,\,v_{m}$ is linearly independent, I want to find $b_{1},\,\dots,\,b_{m}\in \mathbf{F}$ such that the only solution to $$b_{1}(5v_{1}-4v_{2})+b_{2}v_{2}+b_{3}v_{3}+\dots+b_{m}v_{m}=0,$$ $$5b_{1}v_{1}+(b_{2}-4b_{1})v_{2}+b_{3}v_{3}+\dots+b_{m}v_{m}=0,$$ is the trivial solution. This is clear because the only way this is true, is if $b_{1}=\dots=b_{m}=0$. QED.

> [!question] Exercise 10
> Prove or give a counterexample: If $v_{1},\,\dots,\,v_{m}$ is a linearly independent list of vectors in $V$ and $\lambda \in \mathbf{F}$ with $\lambda\neq {0}$, then $\lambda v_{1},\,\dots,\,\lambda v_{m}$ is linearly independent.

> [!proof] Answer
>  Let $v_{1},\,\dots,\,v_{m}$ be a linearly independent list in $V$ and $\lambda \in \mathbf{F}$ such that $\lambda\neq 0$. Then the only set of scalars $a_{1},\,\dots,\,a_{m}\in \mathbf{F}$ that satisfy $$a_{1}v_{1}+\dots+a_{m}v_{m}=0\,,$$ is $a_{1}=\dots a_{m}=0$. We now consider the linear combination with scalars $b_{1},\,\dots,\,b_{m}\in \mathbf{F}$ that satisfy $$b_{1}\lambda v_{1}+\dots+b_{m}\lambda v_{m}=0\,.$$ Dividing through by $\lambda$, we can see that $b_{1}=a_{1},\,\dots,\,b_{m}=a_{m}$; hence $\lambda v_{1},\,\dots,\,\lambda v_{m}$ is linearly independent in $V$. QED.

> [!question] Exercise 11
> Prove or give a counterexample: If $v_{1},\,\dots,\,v_{m}$ and $w_{1},\,\dots,\,w_{m}$ are linearly independent lists in $V$, then the list $v_{1}+w_{1},\,\dots,\,v_{m}+w_{m}$ is linearly independent.

> [!proof] Answer
>  $(1,0),\,(0,1)$ and $(0,1),\,(1,0)$ are both linearly independent in $\mathbf{F}^2$ but their sum is not. QED.

> [!question] Exercise 12  
> Suppose $v_1,\,\dots,\,v_m$ is a linearly independent list in $V$ and $w \in V$. Prove that if the list $v_1 + w,\,\dots,\,v_m + w$ is linearly dependent, then $w \in \operatorname{span}(v_1,\,\dots,\,v_m)$.

> [!proof] Answer
>  Let $v_{1},\,\dots,\,v_{m}$ be a linearly independent list in $V$ and $w\in V$. Suppose the list $v_{1}+w,\,\dots,\,v_{m}+w$ is linearly dependent. Then there exists a set of scalars $a_{1},\,\dots,\,a_{m}\in \mathbf{F}$, not all zero, such that $$a_{1}(v_{1}+w)+\dots+a_{m}(v_{m}+w)=0\,.$$ Consequently, $$a_{1}v_{1}+\dots+a_{m}v_{m}=-(a_{1}+\dots+a_{m})w\,,$$
>  
>  If $-(a_{1}+\dots+a_{m}) = 0$, then we would have $a_{1}v_{1}+\dots+a_{m}v_{m}=0$, which would imply $a_{1}=\dots=a_{m}=0$. Hence, we have a contradiction.
>  
>  If $-(a_{1}+\dots+a_{m})\neq 0$, then we can divide it out and show that $w\in\operatorname{span}(v_{1},\,\dots,\,v_{m})$. QED.

> [!question] Exercise 13  
> Suppose $v_1,\, \dots,\, v_m$ is a linearly independent list in $V$ and $w \in V$. Show that  $$v_1,\, \dots,\, v_m,\, w \text{ is linearly independent} \iff w \notin\operatorname{span}(v_1,\, \dots,\, v_m).$$

> [!proof] Answer
>  Let $v_1,\, \dots,\, v_m$ be a linearly independent list in $V$ and $w \in V$.
>  
>  $\boxed{\implies}$ Suppose $v_1,\, \dots,\, v_m,\, w$ is linearly independent in $V$. Also suppose, for the sake of contradiction, that $w \in\operatorname{span}(v_1, \,\dots,\, v_m)$. Then $v_1,\, \dots,\, v_m,\, w$ would be linearly dependent. Hence, $w \notin\operatorname{span}(v_1, \dots, v_m)$.
>  
>  $\boxed{\impliedby}$ Suppose $w \not\in \operatorname{span}(v_{1},\,\dots,\,v_{m})$. Accordingly, for all $a_{1},\,\dots,\,a_{m}\in \mathbf{F}$, we have $$w\neq a_{1}v_{1}+\dots+a_{m}v_{m}\,.$$ I want to show $v_{1},\,\dots,\,v_{m},\,w$ is linearly independent in $V$. Consequently, we consider the choice of scalars $b_{1},\,\dots,\,b_{m},\,c\in \mathbf{F}$ that makes $$b_{1}v_{1}+\dots+b_{m}v_{m}+cw=0\,.$$ But we know $w$ can not be written as a linear combination of $v_{1},\,\dots,\,v_{m}$; thus $c$ must be zero. Additionally, because $v_{1},\,\dots,\,v_{m}$ is linearly independent, we must have $b_{1}=\dots=b_{m}=0$. So $v_{1},\,\dots,\,v_{m},\,w$ is linearly independent in $V$. QED.

> [!question] Exercise 14  
> Suppose $v_1,\, \dots,\, v_m$ is a list of vectors in $V$. For $k \in \{1,\, \dots,\, m\}$, let  $$w_k = v_1 + \cdots + v_k\,.$$  Show that the list $v_1,\, \dots,\, v_m$ is linearly independent if and only if the list $w_1,\, \dots,\, w_m$ is linearly independent.

> [!proof] Answer
> Let $v_1,\, \dots,\, v_m$ be a list of vectors in $V$. For $k \in \{1,\, \dots,\, m\}$, let  $w_k = v_1 + \cdots + v_k\,.$
>  
> $\boxed{\implies}$ Suppose $v_{1},\,\dots,\,v_{m}$ is linearly independent in $V$. Consider the set of scalars $b_{1},\,\dots,\,b_{m}\in \mathbf{F}$ that satisfy $$b_{1}w_{1}+\dots+b_{m}w_{m}=0\,.$$ Consequently, $$b_{1}v_{1}+\dots+b_{m}(v_{1}+\dots+v_{m})=0\,,$$ $$(b_{1}+\dots+b_{m})v_{1}+\dots+b_{m}v_{m}=0\,.$$ Since $v_{1},\,\dots,\,v_{m}$ is linearly independent, we have $b_{1}+\dots+b_{m}=\dots=b_{m}=0$. Accordingly, $b_{1}=\dots=b_{m}=0$ which implies $w_{1},\,\dots,\,w_{m}$ is linearly independent in $V$.
>  
> $\boxed{\impliedby}$ Suppose $w_{1},\,\dots,\,w_{m}$ is linearly independent in $V$. Then we know the only set of scalars $a_{1},\,\dots,\,a_{m}\in \mathbf{F}$ that satisfy $b_{1}w_{1}+\dots+b_{m}w_{m}=0$ are all zero. Namely, $$b_{1}v_{1}+\dots+b_{m}(v_{1}+\dots+v_{m})=0\,,$$ $$(b_{1}+\dots+b_{m})v_{1}+\dots+b_{m}v_{m}=0\,.$$ This means that $v_{1},\,\dots,\,v_{m}$ is linearly independent in $V$. QED.

> [!question] Exercise 15 
> Explain why there does not exist a list of six polynomials that is linearly independent in $\mathcal P_{4}(\mathbf{F})$.

> [!proof] Answer
> Let $p_{1},\,\dots,\,p_{6}$ be a list of polynomials in $\mathcal P_{4}(\mathbf{F})$. Let $\alpha_{1},\,\dots,\,\alpha_{6}\in \mathbf{F}$ such that $\alpha_{1}p_{1}+\dots+\alpha_{6}p_{6}=0$. Since each $p \in \mathcal P_{4}(\mathbf{F})$, we can rewrite the above equation in the below form:
> $$\alpha_{1}(a_{0}+a_{1}z+\dots+a_{4}z^4)+\dots+\alpha_{6}(f_{0}+f_{1}z+\dots+f_{4}z^4)=0\,,$$ 

