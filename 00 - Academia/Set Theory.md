For concreteness, let's define $\Omega$ as our universe, that is, the collection of all possible objects! Then, we define a set as a collection of objects (inside $\Omega$) defined by a statement that characterizes its elements
$$
A = \{x : p(x)\}
$$
To make these objects more interesting we want to ask if one set is entirely contained in another. Namely, we want to ask if one set is a *subset* of another. In quantifiers, it can be defined defined as follows

> *Definition:* Let $A$ and $B$ be sets. We say $A\subseteq B$ if $\forall x\in A, x\in B$.

Consequently, we say that $A\not \subseteq B$ when $\exists x\in A \text{ s.t. } x\not\in B$. In words, we need to find an element that is contained inside $A$ but not inside $B$!

> *Remark:* Let $A$ be a set. We always have, $\emptyset\subseteq A$!

A rigorous definition of equality between sets can now be formulated through subsets. For two sets to be equal, we want every element in one set to be contained in the other, that is, we want both sets to be subsets of one another!

> *Definition:* Let $A$ and $B$ be sets. We say $A=B$ if $(A\subseteq B)\land( B\subseteq A)$.

So in proofs regarding the equality of two sets, we have two steps: the "forward containment" $\boxed{\subseteq}$ and the "reverse containment" $\boxed{\supseteq}$ !

Having thought of what can be asked of a set, we now turn to operations we can perform on sets. The two main operations are the *union* and *intersection* of sets. 

> *Definition:* Let $A$ and $B$ be sets. We say $A \cup B =\{x\in\Omega:x\in A\lor x\in B\}$.

> *Definition:* Let $A$ and $B$ be sets. We say $A \cap B =\{x\in\Omega:x\in A\land x\in B\}$.

Some properties of sets that we can take for granted:
- $A\cap B\subseteq A\subseteq A\cup B$
- $(X\subseteq A)\land(X\subseteq B)\implies X\subseteq A\cap B$
- $(A\subseteq X)\land(B\subseteq X)\implies A\cup B\subseteq X$

Some other interesting operations on sets are the *complement* and *difference* of sets!

> *Definition:* Let $A$ be a set of the universe $\Omega$. We denote the complement of $A$ as $\bar{A}=\{x\in \Omega:x\not\in A\}$.

> *Definition:* Let $A$ and $B$ be sets. We denote the difference $A\setminus B=\{x\in A: x\not\in B\}$

Although it may feel like a stupid question now, for a given set, we also want to define the set of all its possible subsets. This collection of all subsets is given the name of a *power set*!

> *Definition:* Let $X$ be a set. $\mathcal P(X)=\{Y:Y\subseteq X\}$

