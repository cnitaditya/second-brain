> [!definition]
> A set $X$, whose elements we shall call *points*, is called a metric space if with any two points $p,q\in X$ there is associated a real number $d(p,q)$, called the *distance* from $p$ to $q$, such that
> - $d(p,q)>0$ if $p\neq q$ and $d(p,q)=0$ if $p=q$;
> - $d(p,q)=d(q,p)$;
> - $d(p,q)\leq d(p,r)+d(r,p)$, for any $r\in X$.
> 
> Any function with these three properties is called the a *distance function* or a *metric*.

From an analyst's perspective, the most important examples of metric spaces are the Euclidean spaces $\mathbb{R}^k$, especially $\mathbb{R}^1$ (the real line) and $\mathbb{R}\times \mathbb{R}$ (the complex plane). In $\mathbb{R}^k$, the metric is defined by taking the norm of the difference
$$
d(\mathbf{x},\mathbf{y})=|\mathbf{x}-\mathbf{y}|\,.
$$
It is clear that this function satisfies the three requirements of a metric.

> [!important] Remark
> Note that if $X$ is a metric space, then any subset $Y\subset X$ is also a metric space with the same distance function. For if the metric holds for any $p,q,r\in X$, then it must hold if we restrict $p,q,r$ to lie in $Y$.

We now construct some important and handy objects of metric spaces. 

> [!definition]
> Let $X$ be a metric space. All points and sets below are understood to be elements and subsets of $X$.
> - A *neighbourhood* of $p$ is a set $N_{r}(p)$ consisting of all $q$ such that $d(p,q)<r$, for some $r>0$. The number $r$ is called the radius of $N_{r}(p)$.
> - A point $p$ is a *limit point* of the set $E$ if *every* neighbourhood of $p$ contains a point $q\neq p$ such that $q\in E$
> - If $p\in E$ and $p$ is not a limit point, then $p$ is called an *isolated point* of $E$.
> - $E$ is *closed* if every limit point of $E$ is a point of $E$.
> - A point $p$ is an *interior* point of $E$ if there is a neighbourhood $N$ of $p$ such that $N \subset E$.
> - $E$ is *open* if every point $E$ is an interior point of $E$.
> - The *complement* of $E$ (denoted by $E^c$) is the set of all points $p \in X$ such that $p \not\in E$.
> - $E$ is *perfect* if $E$ is closed and if every point of $E$ is a limit point of $E$.
> - $E$ is *bounded* if there is a real number $M$ and $q \in X$such that $d(p,q)<M$, for any $p\in E$.
> - $E$ is *dense* in $X$ if every point of $X$ is a limit point of $E$, or a point of $E$ (or both).

Let us note that in $\mathbb{R}$ neighbourhoods are segments, whereas in $\mathbb{R}^2$ they are interiors of circles.

> [!theorem]
> Every neighbourhood is an open set.

> [!proof]+
> Let $X$ be a metric space. Consider $p \in X$ and $r>0$. I want to show $N_{r}(p)$ is an open set. Namely, I want to show that for any $q \in N_{r}(p)$, $q$ is an interior point. So let $q \in N_{r}(p)$
> 
> By definition, $d(p,q)<r$. Then, there must be a positive real number $h$ such that $h<r$ and $d(p,q)=r-h$.
> 
> Now, let $s \in N_{h}(q)$. Namely, $d(s,q)<h$. I want to show $d(s,p)<r$. But we know $d(p,s)\leq d(p,q)+d(q,s)<r-h+h= r$. Hence, $s \in N_{h}(q)$.
> 

> [!theorem]
> If $p$ is a limit point of a set $E$, then every neighbourhood of $p$ contains infinitely many point of $E$.

> [!proof]+
> Let $r>0$ and consider the neighbourhood $N_{r}(p)$. Since $p$ is a limit point of $E$, procure $q_{1}\in N_{r}(p)$ such that $q_{1}\in E$.
> 
> Now, let $n\in \mathbb{N}$ such that $n\geq 2$ and note that $$0<\frac{d(p,q_{1})}{n}< \frac{r}{n}<r\,.$$ Consequently, if we consider the neighbourhoods $N_{d(p,q_{1})/n}(p)$, we can obtain $q_{n}\in X$ such that $q_{n}\in E$, for each $n\geq {2}$. We can obtain such $q_{n}$ because $p$ is a limit point of $E$.
> 
> Notably, we have $q_{n}\neq q_{m}$ for $m\neq n$ because if $m>n$, then $$d(p,q_{n})= \frac{d(p,q_{1})}{n}<\frac{d(p,q_{1})}{m}=d(p,q_{m})\,.$$
> 
> However, because for any $n \in N$, we have $$d(p,q_{n})< \frac{d(p,q_{1})}{n}<r\,,$$ we know that $q_{n} \in N_{r}(p)$. Therefore, $\{ q_{1},\,q_{2},\,\dots \}\subset N_{r}(p)$. Namely, $N_{r}(p)$ contains infinitely many points of $E$. QED.

The contrapositive of this statement would be that if a neighbourhood of $p$ contains only finitely many points of $E$, then $p$ is not a limit point. So, if you want to show that $p$ is not a limit point, find a neighbourhood with finitely many points of $E$!

A corollary of this would be that a finite point set has no limit points.

> [!example]
> |                    Set                     | Closed | Open | Perfect | Bounded |
| :----------------------------------------: | :----: | :--: | :-----: | :-----: |
|  $\{ \vert z\vert <1:z\in \mathbb{C} \}$   |   No   | Yes  |   No    |    Yes     |
| $\{ \vert z\vert \leq1:z\in \mathbb{C} \}$ |  Yes   |  No  |   Yes      |     Yes    |
|           A nonempty finite set            |  Yes   |  No  |   No   |    Yes    |
|                $\mathbb{Z}$                |  Yes   |  No  |    No     |   No    |
|      $\{ 1 / n : n \in \mathbb{N} \}$      |   No   |  No  |   No    |    Yes    |
|                $\mathbb{C}$                |  Yes   | Yes  |   Yes   |   No    |
|                  $(a,b)$                   |   No   |   -   |   No    |   Yes   |
> Note that a segment $(a,b)$ is open if we regard it as a subset of $\mathbb{R}$ but not open if we regard it as a subset of $\mathbb{R}^2$.

Next we prove the intuitive result that relates two complementary sets.

> [!theorem]
> A set $E$ is open if and only if its complement is closed.

> [!proof]+
> $\boxed{\implies}$ Let $E$ be a open set.
>  Let $p$ be a limit point of $E^c$. I want to show $p \in E^c$, that is, $p \not\in E$. It suffices to show that $p$ is not an interior point of $E$.
>  
>  So let $N$ be an arbitrary neighbourhood of $p$. Since $p$ is a limit point of $E^c$, there must be some $q\neq p$ such that $q\in N$ and $q \in E^c$. But since $q \not\in  E$, we know that $N \not\subset E$. Hence, $p$ is not an interior point of $E$.
>  
>  $\boxed \impliedby$ Suppose $E^c$ is a closed set. 
>  I want to show that $E$ is open. So, let $p \in E$. I want to deduce that $p$ is an interior point of $E$.
>  
>  Since $E^c$ is closed we know that it contains all its limit points. In particular, $p$ is not a limit point of $E^c$. Namely, there is a neighbourhood $N$ of $p$ such that for all $q \in N$, we have $q \not\in E^c$. Put differently, for all $q \in N$, we have $q \in E$. And since $N \subset E$, we know $p$ is an interior point of $E$. QED.

A corollary would be that a set $F$ is closed if and only if its complement is open. The next theorem establishes some well known facts and demonstrates clean use of the previous theorem.

> [!theorem]
> - For any collection $\{ G_{\alpha} \}$ of open sets, $\bigcup_{\alpha}G_{\alpha}$ is open.
> - For any collection $\{ F_{\alpha} \}$ of closed sets, $\bigcap_{\alpha}F_{\alpha}$ is closed.
> - For any *finite* collection $G_{1},\,\dots,\,G_{n}$ of open sets $\bigcap_{n}G_{n}$ is open.
> - For any *finite* collection $F_{1},\,\dots,\,F_{n}$ of closed sets $\bigcup_{n}F_{n}$ is open.

> [!proof]+
> 
> Put $G=\bigcup_{\alpha}G_{\alpha}$ and let $x \in G$. Then, $x \in G_{\alpha}$ for some $\alpha$. But since $G_{\alpha}$ is open, we know that $x$ is an interior point of $G_{\alpha}$. Namely, there is a neighbourhood $N$ of $x$ such that $N\subset G_{\alpha}$. Then, $N \subset G_{\alpha}\subset G$ shows that $x$ is an interior point of $G$. Hence, $G$ is closed, as desired. QED.
> 
> ---
> 
> Note that $\left( \bigcap_{\alpha}F_{\alpha} \right)^c=\bigcup_{\alpha}F_{\alpha}^c$. Since each $F_{\alpha}^c$ is open, we know $\bigcup_{\alpha}F^c_{\alpha}$ is also open. Hence, its complement, $\bigcap_{\alpha}F_{\alpha}$, must be closed. QED.
> 
> ---
> 
> Put $G=\bigcap_{i=1}^nG_{i}$ and let $x \in G$. Then, $x \in G_{i}$ for all $i\in \{ 1,\,\dots,\,n \}$. This makes $x$ an interior point for every $G_{i}$. Namely, there are neighbourhoods $N_{r_{i}}$ of $x$ such that $N_{r_{i}} \subset G_{i}$ for each $i$. 
> 
> Construct a neighbourhood $N_{r}$ of $x$ where $$r=\min\{ r_{1},\,\dots,\,r_{n} \}\,.$$ Since $N \subset N_{r_{i}} \subset G_{i}$ for each $i \in \{ 1,\,\dots,\,n \}$, we know that $N \subset G$. Namely, $x$ is an interior point of $G$. Therefore, $G$ is open. QED.
> 
> ---
> 
> Note that $\left( \bigcup_{i=1}^n F_{i} \right)^c=\bigcap_{i=1}^n F^c_{i}$. Since each $F^c_{i}$ is open we know $\bigcap_{i=1}^n F^c_{i}$ is also open. Hence, its complement, $\bigcup_{i=1}^n F_{i}$, must be closed. QED.

Note that in the third and fourth parts of the previous result, the finiteness of the collections was essential. For if we consider the indexed segments
$$
G_{n}= \left( -\frac{1}{n}, \frac{1}{n} \right)\,,
$$
Then, each $G_{n}$ is an open segment of $\mathbb{R}$ yet the intersection is the finite point set $\{ 0 \}$ which is not open because $0$ is not an interior point.

Similarly, if we construct
$$
F_{n}=\left[ -r^{1/n} ,r^{1/n}\right]\,, 
$$
for some $0<r<1$, then each $F_{n}$ is closed, yet the union forms the open segment $(-1,1)$.

Therefore, the intersection of an infinite collection of open sets may not be open and the union of an infinite collection of closed sets may not be open.

> [!definition]
> Let $X$ be a metric space and $E\subset X$. If $E'$ denotes the set of all limit points of $E$, then we call $\bar{E}=E\cup E'$ the *closure* of $E$.

The reason we construct this notion is to guarantee our set is perfect. A geometric picture in $\mathbb{R}^2$ may be enlightening. Think of the open unit disk in $\mathbb{R}^2$. If we adjoin all limit points, that is, the boundary of the disk, then our set becomes closed. In particular, it becomes closed and contains all its limit points. Namely, it's *perfect*!

> [!theorem]
> If $X$ is a metric space and $E \subset X$, then
> - $\bar{E}$ is closed.
> - $E=\bar{E}$ if and only if $E$ is closed.
> - Any closed set $F\subset X$ that contains $E$ must also contain $\bar{E}$. Put differently, $\bar{E}$ is the smallest set that contains $E$.

> [!proof]+
> We show the complement $\bar{E}^c=E^c \cap E'^c$ is open. So, let $x \in \bar{E}^c$. I want to show that $x$ is an interior point of $\bar{E}^c$.
> 
> Since $x\not\in \bar{E}$, $x$ is neither a point of $E$ nor a limit point of $E$. So, there is some neighbourhood $N$ of $x$ that does not intersect $E$. Put differently, $N$ points only of $E^c$. Namely, $N \subset E^c$.
> 
> Also since $N$ contains no elements of $E$ it can't contain any of its limit points. In particular, $N \subset E'^c$. Namely, $N \subset \bar{E}^c$. QED.
> 
> ---
> 
> $\boxed{\implies}$ If $E=\bar{E}$, then $E$ is closed because $\bar{E}$ is closed.
> 
> $\boxed{\impliedby}$ Conversely, suppose $E$ is closed. Then $E\supset E'$ because it contains all its limit points. Consequently, $E \supset \bar{E}$. And it is clear that $E \subset E \cup E'=\bar{E}$. Hence, $E=\bar{E}$.
> 
> ---
> 
> Let $F\subset X$ such that $E \subset F$. I want to show $\bar{E} \subset F$. So let $x \in \bar{E}$. Then $x \in E$ or $x \in E'$. 
> - If $x \in E$, then $x \in F$ and we are done.
> - If $x \in E'$, then $x$ is a limit point of $E$. But this makes it a limit point of $F$, and since $F$ is closed, we know $x \in F$.
> 
> Hence, we have $\bar{E} \subset F$, as desired. QED.

> [!theorem]
> Let $E\subset \mathbb{R}$ be non empty and bounded above. If $y=\sup E$, then $y \in \bar{E}$.

> [!proof]+
> Note that $y-r$ is not an upper bound of $E$, for any $r>0$. So, we can find some $x \in E$ such that $y-r<x$. And since $y-x<r$, we always have $x \in N_{r}(y)$ for any $r>0$. Namely, $x \in E'$. Hence, we have $x \in \bar{E}$, as desired. QED.

Note that in the previous example we showed that the segment $(a,b)$ can be considered open if regarded as a subset of $\mathbb{R}$ whereas it is not in $\mathbb{R}^2$. In this case, we say that the segment $(a,b)$ is open relative to $\mathbb{R}$. The next theorem characterises when a set is open *relative to another*.

> [!theorem]
> Suppose $Y \subset X$. A subset $E$ of $Y$ is open relative to $Y$ if and only if $E=Y \cap G$ for some open subset $G$ of $X$.

> [!proof]+
> $\boxed \implies$ Suppose $E$ is open relative to $Y$. Then for every $p \in E$, there is a positive number $r_{p}>0$ such that if $q \in Y$ and $d(p,q)<r_{p}$, then $q \in E$. Let $V_{p}$ be the set of all $q \in X$ such that $d(p,q)<r_{p}$. Note that, by construction, $V_{p}$ is open relative to $X$. Consequently, if we let $$G=\bigcup_{p \in E}V_{p}\,,$$ then $G$ is open because it is the union of a collection of open sets.
> 
> We first show that $E \subset Y \cap G$. We already have that $E \subset Y$, so we need only to show that $E \subset G$. But since $d(p,p)=0$ for every $p$, we know that $p \in V_{p}$. Hence, $E \subset G \cap Y$.
> 
> Then let $q \in Y \cap G$. Then, $q \in V_{p}$ for some $p \in E$. But since $d(p,q)<r_{p}$ and $q \in Y$, we know $q \in E$. Hence, $E =Y \cap G$.
> 
> $\boxed{\impliedby}$ Suppose $E=Y \cap G$ for some $G$ open in $X$. Let $p \in E$ and $q \in Y$. I want to show there is some $r>0$ such that $d(p,q)<r$ implies $q \in E$. Since $p \in G$, we can find some $r_{p}>0$ such that $d(p,q)<r$ implies $q \in G$. But since $q \in G$ and $q \in Y$, we know $q  \in E$. QED.





