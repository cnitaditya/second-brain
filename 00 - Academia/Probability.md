## Axioms of Probability
> *Definition:* The ***sample space***, $S$, of an experiment is the set of all possible outcomes

> *Definition:* Any subset, $E$, of the sample space is known as an event.

One way of defining the probability of an event is in terms of its relative frequency. Such a definition usually goes as follows: We suppose that an experiment, whose sample space is $S$, is repeatedly performed under exactly the same conditions, we define $n(E)$ to be the number of times in the first $n$ repetitions of the experiment that the event $E$ occurs. Then $P(E)$, the probability of the event $E$, is defined by
$$
P(E)=\lim_{ n \to \infty } \frac{n(E)}{n}\,.
$$
This definition is certainly intuitive, however, it possesses a serious drawback: How do we know $n(E)/n$ will converge. Some take this as an axiom, but later find that this is a very complex assumption. For, although we might indeed hope that such a constant limiting frequency exists, it does not at all seem to be a priori evident that this need be the case. Instead, it would more reasonable to assume a set of simpler and more self-evident axioms.

In particular, we shall assume that for each event $E$ in the same space $S$ there exists a value $P(E)$, referred to as the probability of $E$.

Consider an experiment whose sample space is $S$. For each event $E$ of the sample space $S$ we assume that a number $P(E)$ is defined and satisfies the following three axioms.

> *Axiom 1:* $$ 0\leq P(E)\leq1$$

> *Axiom 2:* $$P(S)=1$$

> *Axiom 3:* For any sequence of mutually exclusive events $E_{1},\,E_{2},\,\dots$ $$P\left( \bigcup_{i=1}^\infty E_{i}\right)=\sum_{i=1}^\infty P(E_{i})$$

Some simple propositions regarding probabilities can immediately follow:

> *Proposition:* $P(E^c)=1-P(E)$
> 
> *Proof:* Let $E\subset S$. We know $E^c \cap E=\emptyset$ implies that an event and its compliment are mutually exclusive. Therefore, the third axiom implies that $P(E\cup E^c)=P(E)+P(E^c)$. Also, since $E \cup E^c=S$, we obtain the desired result $1=P(E)+P(E^c)\quad \blacksquare$

> *Proposition:* If $E\subset F$, then $P(E)\leq P(F)$
> 
> *Proof:* Let $E,\,F\subset S$. Suppose $E \subset F$. I want to show $0\leq P(F)-P(E)$. We know that $F=E \cup (E^c\cap F)$. Since $E$ and $E^c\cap F$ are mutually exclusive, it follows $P(F)=P(E)+P(E^c\cap F)$. Therefore, $P(F)-P(E)\geq 0 \quad \blacksquare$

> *Proposition:* $P(E \cup F)=P(E)+P(F)-P(E\cap F)$
> 
> *Proof:* Let $E,\,F\subset S$. We know that $E \cup F=(E\cap F^c)\cup F$. Since $E\cap F^c$ and $\,F$ are mutually exclusive, $P(E \cup F)=P(E\cap F^c)+P(F)$. But $(E\cap F)\cup(E\cap F^c)=E \implies P(E)=P(E\cap F)+P(E\cap F^c)$. Thus, $P(E\cap F^c)=P(E)-P(E\cap F)$ and hence $P(E\cup F)=P(E)+P(F)-P(E\cap F)\quad\blacksquare$



TO BE CONTINUED...

## Conditional Probabilities and Independence
Suppose that we toss two fair dice. Additionally, suppose that we rolled a $3$ on the first dice. What is the probability that the sum of the two dice equals $8\,$? That is, given that the first dice is a $3$, what is the probability of summing to $8$? This one is simple because only $(3,5)$ sums to $8$ and the rolls are independent; hence, the desired probability will be $1/6\,$!

If we let $E$ and $F$ denote, respectively, the even that the sum of the dice is $8$ and the event that the first die is a $3$, then the probability just obtained is called the *conditional probability* that $E$ occurs given that $F$ occurred and is denoted by
$$
P(E|F)
$$
If the event $F$ occurs, then in order for $E$ to occur it is necessary that the actual occurrence be a point in both $E$ and in $F$; that is, it must be in $E\cap F$. Since we know that $F$ has occurred, it follows that $F$ becomes our new reduced sample space; hence, the probability that the event $P(E|F)$ occurs will equal the probability of both the events occurring divided by the total probability of our reduced sample space

> *Definition:*  If $P(F)>0$, then $$P(E|F)=\frac{P(E \cap F)}{P(F)}$$

## Bayes' Formula