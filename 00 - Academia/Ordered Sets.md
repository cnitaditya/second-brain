> [!definition]
> Let $S$ be a set. An *order* on $S$ is a relation, denoted by $<$, with the following two properties:
> - If $x\in S$ and $y\in S$, then one and only one of the following statements is true: 
> 	- $x<y$ 
> 	- $x=y$
> 	- $y<x$
> - If $x,\,y,\,z \in S$ where $x<y$ and $y<z$, then $x<z$.

> [!definition]
> An *ordered set* is a set $S$ in which an order is defined.

> [!definition]
> Suppose $S$ is an *ordered set*, and $E\subset S$. If there exists a $\beta\in S$ such that for all $x\in E$, $x\leq\beta$, we say that $E$ is *bounded above*, and call $\beta$ an *upper bound* of $E$.

> [!definition]
> Suppose $S$ is an ordered set, $E\subset S$, and $E$ is bounded above. Suppose there exists an $\alpha\in S$  with the following properties:
> 
> - $\alpha$ is an upper bound of $E$.
> - Let $\gamma\in S$. If $\gamma<\alpha$, then $\gamma$ is not an upper bound of $E$.
> 
> Then, $\alpha$ is called the *supremum* of $E$.

> [!definition]
> An ordered set $S$ is said to have the *least-upper-bound property* if the following is true:
> - If $E\subset S$, $E$ is not empty, and $E$ is *bounded above*, then $\text{sup }E$ exists in $S$.

We shall now show that there is a close relation between greatest lower bounds and least upper bounds, namely, that every ordered set with the *least-upper-bound property* also has the *greatest-lower-bound property*.

> [!theorem]
> Suppose $S$ is an ordered set with the *least-upper-bound property*, $B\subset S$, $B$ is not empty, and $B$ is *bounded below*. Let $L$ be the set of all lower bounds of $B$. Then, $$\alpha=\text{sup }L$$ exists in $S$, and $\alpha=\text{inf } B$. In particular, $\text{inf }B$ *exists* in $S$.

> [!proof]
> Let $S$ an *ordered set* with the *least-upper-bound property*. Let $B\subset S$, such that it is *not empty* and *bounded below*. Let $L$ be the set of all lower bounds of $B$.
> 
> Clearly, $L\subset S$ since, by definition, all lower bounds are in $S$. $L$ is also *not empty* because $B$ is bounded below. Additionally, by construction, for any $x\in B,\,\beta\in L$, we have $\beta\leq x$. Namely, $L$ is *bounded above*.
> 
> Therefore, by the *least-upper-bound property*, we are guaranteed that $\text{sup }L$ exists in $S$; call it $\alpha$. I now want to show that $\alpha=\text{inf }B$.
> 
> - Clearly, $\alpha$ is a lower bound of $B$ because $\alpha\in L$.
> - So let $\gamma\in S$ such that $\gamma>\alpha$, I want to show that $\gamma$ is *not* a lower bound of $B$. Since $\alpha=\text{sup }L$. $\gamma>\alpha$ implies that $\gamma\notin L$. Hence, $\gamma$ is not a lower bound of $B$.
> 
> Therefore, $\alpha=\text{inf }B$. QED.

I find the names "*least-upper-bound*" and "*greatest-lower-bound*" to be wordy but fitting. The main point is that you can safely take the supremum and/or infimum when dealing with ordered sets with these properties.


