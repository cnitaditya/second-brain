## Introduction
The point of real analysis is to root our fundamental knowledge of calculus with mathematical rigour. But, even a mathematician draws a line somewhere. In analysis, that line is *set theory*.

> [!definition]
> A *set* is a collection of *objects*. 

We will define neither of these terms and instead rely on our naïve intuition. Next, we develop a fundamental object, the empty set.

> [!definition]
> The empty set $\emptyset$ has the defining property that for all objects $x$, $x \not\in \emptyset$.

You may think that sets "make sense". Indeed, they may feel like simple objects, however, they conceal some disastrous logical dangers. 

> [!question]
> What's so fancy about sets?

[[Russel's Paradox (1901)]] is one of the many paradoxes in set theory that logicians work tirelessly to resolve. The point is to be careful what you accept as true.

To be completely solid, we need some fundamental rules about what kinds of collections get to be called “sets”, and these rules should pre-emptively disqualify invalid constructions from even entering our discussions. Analysis will be based on the $9$-axiom setup named ZFC (Zermelo-Frankel-Choice).
## Cardinal Numbers

> ***Quick Links:*** *[[Hilbert's Hotel]]*; *[[Multi-functions]]*; *[[Countable]]*; *[[Cardinal Numbers]]*.

[[Hilbert's Hotel]] is a very famous example that shows the intricacies of the infinite. The phrase "always full with room for one more" forces us to adopt a new notion of size. Specifically, it becomes unintuitive to talk about the "number of elements" in an infinite set, so instead we ground the notion of size with a one-to-one correspondence; exactly like counting with fingers.

A one-to-one correspondence is clearly a *function*, but before we can define a function, we familiarise ourselves with [[Multi-functions]] (also known as *set-valued mappings* or *relations*). From there, we can easily extend to functions.

Being armed with functions and motivated by finger counting, we will now define [[Countable]] to mean a one-to-one correspondence with the naturals.

> [!tip] Notation
> For any positive integer $n$, let $J_{n}$ be the set of integers $1,\,\dots,\,n$; also, let $J$ be the set consisting of all positive integers. 

> [!definition]
> For any set $A$, we say:
> - $A$ is *finite* if $A \sim J_{n}$ for some $n$ ($\emptyset$ is finite).
> - $A$ is *infinite* if $A$ is not finite.
> - $A$ is *countable* if $A \sim J$.
> - $A$ is *uncountable* if $A$ is infinite and not countable.
> - $A$ is *at most countable* if $A$ is finite or countable.

Some mathematicians use countable synonymously with *enumerable* or *denumerable*.

> [!tip] Terminology
> We call sets that are finite *or* countable, *at most countable*.

For two finite sets $A$ and $B$, we evidently have $A\sim B$ if and only if $A$ and $B$ contain the same number of elements. However, when dealing with infinite sets, the notion of "same number of elements" becomes inadequate, whereas we can still trust the $1$-$1$ correspondence. 

> [!definition]
> A sequence is a function $f$ on $J$. If $f(n)=x_{n}$, for $n \in J$, we can denote the sequence $f$ by the symbol $\{ x_{n} \}$, or sometimes by $x_{1},\,x_{2},\,x_{3},\,\dots$. If $A$ is a set and if $x_{n}\in A$ for all $n \in J$, then we say $\{ x_{n} \}$ is a sequence in $A$.

Since every countable set is the range of some bijective function, we can think of every countable set as a sequence of distinct terms. Thinking of enumerating countable sets gives us more flexibility in our proofs, as you will see below.

> [!theorem]
> Every infinite subset of a countable set $A$ is countable.

> [!proof]+
> Let $A$ be a countable set. Let $E \subseteq A$ such that $E$ is infinite. Arrange $A$ as a sequence of distinct elements denoted by $\{ x_{n} \}$.
> 
> Let $n_{1}$ be the smallest positive integer such that $x_{n_{1}}\in E$. Now, for $k=2,\,3,\,\dots$, we define $n_{k}$ to be the smallest integer greater than $n_{k-1}$ such that $x_{n_{k}}\in E$. 
> 
> Now for $k=1,\,2,\,\dots$, we can construct $f: J \to E$ defined by $f(k)=x_{n_{k}}$. Since this function is bijective, we know $E \sim J$; namely, $E$ is countable. QED.

The above theorem shows that, roughly speaking, countable sets represent the "smallest" infinity: No uncountable set can be a subset of a countable set.
## Numerical Sequences & Series

> ***Quick Links:*** *[[Sequences]]*; *[[Binomial Theorem]]*; *[[Cauchy Sequences]]*; *[[Upper and Lower Limits]]*; *[[Series]]*

Continuity is a central idea to analysis, but before continuity, we must familiarise ourselves with convergent [[Sequences]].

> [!definition]
> A sequence $\{ p_{n} \}$ in a metric space $X$ is said to *converge* if there is a point $p\in X$ with the following property: For every $\epsilon>0$, there is an integer $N$ such that $n > N$ implies that $d(p_{n},p)<\epsilon$.
> 
> In this case we say $\{ p_{n} \}$ converges to $p$, or that $p$ is the limit of $\{ p_{n} \}$, and we write $p_{n}\to p$. If $\{ p_{n} \}$ does not converge, it is said to diverge.

Often, we are interested in [[Subsequences]] of a particular sequences. The next theorem serves as a useful divergence test for a given sequence.

> [!theorem]
> $\{ p_{n} \}$ converges to $p$ if and only if every subsequence of $\{ p_{n} \}$ converges to $p$.

Hence, to show a sequence diverges it suffices to find one divergent subsequence. Another useful category of sequences are [[Cauchy Sequences]].
## Basic Topology

To perform analysis, we require a notion of distance. The distance between any two real numbers $x$ and $y$ can be defined through the absolute value $|x-y|$. To generalise this notion of a metric, we can define [[Metric Spaces]].

> [!definition]
> A set $X$, whose elements we shall call *points*, is called a metric space if with any two points $p,q\in X$ there is associated a real number $d(p,q)$, called the *distance* from $p$ to $q$, such that
> - $d(p,q)>0$ if $p\neq q$ and $d(p,q)=0$ if $p=q$;
> - $d(p,q)=d(q,p)$;
> - $d(p,q)\leq d(p,r)+d(r,p)$, for any $r\in X$.

This generalisation holds for our beloved euclidean space $\mathbb{R}^k$. When working in $\mathbb{R}^k$, we sometimes require the notion of a $k$-cell.

> [!definition]
> The set of all points $\mathbf{x}\in \mathbb{R}^k$ that satisfy $a_{i}\leq x_{i}\leq b_{i}$ for each $i=1,\,\dots,\,k$, are said to live in a $k$-cell. If the inequalities are strict, then we say that the cell is closed.

Thus, a $1$-cell is a segment, a $2$-cell is a rectangle, etc. Sometimes, however, it may be useful to think an open or closed ball around a point.

> [!definition]
> If $\mathbf{x}\in \mathbb{R}^k$ and $r>0$, then the open (or closed) ball with centre $\mathbf{x}$ is the set of all points $\mathbf{y}\in \mathbb{R}^k$ such that $|\mathbf{x}-\mathbf{y}|<r$ (or $|\mathbf{x}-\mathbf{y}|\leq r$).

While the definition of a ball is intuitive, the definition of *convex* may not be.

> [!definition]
> We call a set $E\subset \mathbb{R}^k$ *convex* if $$\lambda \mathbf{x}+(1-\lambda)\mathbf{y}\in E,$$ whenever $\mathbf{x},\mathbf{y}\in E$, and $0<\lambda<1$.

A quick geometric check is if a line between any two points in a set can be connected without leaving the set. A non-example would be a donut because we have to leave the set to cross from one end to another. 

> [!example]
> One simple example of a convex set is a ball. Let $B$ be a ball with centre $\mathbf{x}$ and radius $r>0$. Then, for any $\mathbf{x},\mathbf{y}\in E$ and $0<\lambda<1$, we have $$|\lambda \mathbf{x}+(1-\lambda)\mathbf{y}-\mathbf{x}| = |(1-\lambda)(\mathbf{y}-\mathbf{x})|<(1-\lambda)r<r\,.$$ Hence, $B$ is convex. The same proof applies to closed balls. And it ca be verified that $k$-cells are also convex.

Below are some important elements and subsets of a metric space.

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

- [[Compact Sets]] 


## The Real and Complex Number Systems

> ***Quick Links:*** *[[Ordered Sets]]*; *[[Fields]]*; *[[Ordered Fields]]*; *[[Construction of the Reals]]*.

The main concepts of analysis must be based on an accurately defined number concept. We will avoid the axioms that govern the arithmetic of integers and assume familiarity with the rational numbers.

The *rational number system* is *inadequate* for many purposes, both as a field and as an ordered set.

> [!danger]
> There is no $p \in \mathbb Q$ such that $p^2=2$.

This leads to the introduction of so-called *irrational numbers* which are often written as infinite decimal expansions. But unless the irrational number $\sqrt{ 2 }$ has been clearly defined, we must ask what is it that the sequence tends to?

We now examine the situation a little more closely. Let $A$ be the set of all positive rationals $p$ such that $p^2<2$ and let $B$ consist of all positive rationals $p$ such that $p^2>2$. We can prove that $A$ *contains no largest number and $B$ contains no smallest*. This means that we can get arbitrarily close to $\sqrt{ 2 }$, but never reach it! This is the fundamental motivation behind constructing the *real numbers* ([[Construction of the Reals]])!

Our meticulously crafted construction of $\mathbb{R}$ gives us confidence in the *existence* of the $\sup$ and $\inf$ *as actual numbers*. These are robust alternatives to the more fragile notions of $\max$ and $\min$, and as such, are amazing tools in proofs.









