> [!question] Exercise 1
> Prove that $-(-v) = v$ for every $v \in V$.

> [!proof] Answer
> Let $v\in V$. We know $-v=(-1)v$. Hence, $(-1)(-1)v=v$, as desired. QED.

> [!question] Exercise 2
> Suppose $a\in \mathbf{F}$, $v\in V$, and $av=0$. Prove that $a=0$ or $v=0$.

> [!proof] Answer
> Let $a\in \mathbf{F}$ and $v \in V$ such that $av= 0$.
> - If $a=0$, we are done.
> - If $a\neq 0$, then $a$ has a multiplicative inverse $a^{-1}\in \mathbf{F}$. Hence, $a^{-1}\cdot(av)=a\cdot0\implies v=0$.
> 
> Therefore, either $a=0$ or $v=0$. QED.

> [!question] Exercise 3
> Suppose $v, w \in V$. Explain why there exists a unique $x \in V$ such that $v + 3x = w$.

> [!proof] Answer
> Let $v,w\in V$. I pick $x=\frac{w-v}{3}$. Consequently, $v+3x=w$, showing existence. Suppose there was another $x' \in V$ such that $v+3x'=w$. Accordingly, $v+3x'=v+3x \implies x'=x$, showing uniqueness. QED.

> [!question] Exercise 4
> Show that the empty set is *not* a vector space. The empty set fails to satisfy only one of the requirements listed in the definition of a vector space. Which one?

> [!proof] Answer
> Suppose, for the sake of contradiction, the empty set was a vector space. This would imply the existence of an additive identity inside the empty set; but the empty set is empty! QED.

> [!question] Exercise 5
> Show that in the definition of a vector space, the additive inverse condition can be replaced with the condition that $0v = 0$ for all $v\in V$.

> [!proof] Answer
> Let $v \in V$. I want to show $$\exists w\in V \text{ s.t. } v+w=0\iff 0v=0\,.$$
> $\boxed{\implies}$ Suppose there exists $w \in V$ such that $v+w=0$. We know $0v=(0+0)v=0v+0v$. Adding the additive inverse to both sides gives $0v=0$.
> 
> $\boxed{\impliedby}$ Suppose $0v=0$. We can pick $w=(-1)v$. Then, we have $v+(-1)v=(1-1)v=0v=0$, as desired. QED.

> [!question] Exercise 6  
> Let $\infty$ and $-\infty$ denote two distinct objects, neither of which is in $\mathbb{R}$. Define an addition and scalar multiplication on $\mathbb{R} \cup \{\infty, -\infty\}$ as you could guess from the notation. Specifically, the sum and product of two real numbers is as usual, and for $t \in \mathbb{R}$ define: 
> $$t\infty = \begin{cases} -\infty & \text{if } t < 0 \\ 0 & \text{if } t = 0 \\ \infty & \text{if } t > 0 \end{cases}$$  
> $$t(-\infty) = \begin{cases} \infty & \text{if } t < 0 \\ 0 & \text{if } t = 0 \\ -\infty & \text{if } t > 0 \end{cases}$$  
> $$t + \infty = \infty + t = \infty + \infty = \infty$$  
> $$t + (-\infty) = (-\infty) + t = (-\infty) + (-\infty) = -\infty$$  
> $$\infty + (-\infty) = (-\infty) + \infty = 0$$  
> With these operations of addition and scalar multiplication, is $\mathbb{R} \cup \{\infty, -\infty\}$ a vector space over $\mathbb{R}$? Explain.

> [!proof] Answer
> No, because addition is not associative, namely, $$(\infty+\infty)+(-\infty)\neq \infty+(\infty+(-\infty))\,.$$ QED.

> [!question] Exercise 7  
> Suppose $S$ is a nonempty set. Let $V^S$ denote the set of functions from $S$ to $V$. Define a natural addition and scalar multiplication on $V^S$, and show that $V^S$ is a vector space with these definitions.

> [!proof] Answer
> Let $S$ a non empty set. For $t\in \mathbf{F}$, and $f,g\in V^S$, we define *addition* and *scalar multiplication* as follows: $$\begin{align*} f+g : S &\to V \\ x &\mapsto f(x)+g(x) \end{align*}$$ $$\begin{align*} \lambda f : S &\to V \\ x &\mapsto \lambda f(x) \end{align*}$$ Since elements of $V$ have *associativity*, *commutativity*, and *distributive properties*, so do elements of $V^S$. We can pick the *additive identity* and *inverse* as follows: $$\begin{align*} 0 : S &\to V \\ x &\mapsto 0 \end{align*}$$ $$\begin{align*} -f : S &\to V \\ x &\mapsto -f(x) \end{align*}$$ Hence, $V^S$ is a vector space over $\mathbf{F}$. QED.


> [!question] Exercise 8  
> Suppose $V$ is a real vector space.  
> - The *complexification* of $V$, denoted by $V_{\mathbb{C}}$, equals $V \times V$. An element of $V_{\mathbb{C}}$ is an ordered pair $(u, v)$, where $u, v \in V$, but we write this as $u + iv$.  
> - Addition on $V_{\mathbb{C}}$ is defined by  $$ (u_1 + iv_1) + (u_2 + iv_2) = (u_1 + u_2) + i(v_1 + v_2) $$  for all $u_1, v_1, u_2, v_2 \in V$.  
> - Complex scalar multiplication on $V_{\mathbb{C}}$ is defined by  $$ (a + bi)(u + iv) = (au - bv) + i(av + bu) $$  for all $a, b \in \mathbb{R}$ and all $u, v \in V$. 
> 
> Prove that with the definitions of addition and scalar multiplication as above, $V_{\mathbb{C}}$ is a complex vector space.

> [!proof] Answer
> Let $V_{\mathbb{C}}$ be defined as above. Let $(u_{1},v_{1}),(u_{2},v_{2})\in V_{\mathbb{C}}$. It can be shown that *associativity*, *commutativity*, and *distributive properties* hold with the above definitions. The additive identity is $(0,0)\in V_{\mathbb{C}}$ and the additive inverse of any $(u,v)\in V_{\mathbb{C}}$ is $(-u,-v)$. Hence, $V_{\mathbb{C}}$ is a vector space. QED.