How many different ordered arrangements of the letters $a$, $b$, and $c$ are possible? By direct enumeration we see that there are $6$: namely, $abc$, $acb$, $bac$, $bca$, $cab$, and $cba$. Each arrangement is known as a *permutation*. Thus there are $6$ possible permutations of a set of $3$ objects. 

This result could also have been easily obtained from the basic principle! The first object in the permutation can be any of the $3$, the second object can be any of $2$ remaining, and the third object in the permutation is then chosen from the remaining $1$. Thus, there are $6$ possible permutations!

Suppose now that we have $n$ objects. It follows that there are $n!$ permutations we can write them in.

> *Example:* Mr. Jones has $10$ books that he is going to put on his bookshelf. Of these, $4$ are mathematics books, $3$ are chemistry books, $2$ are history books, and $1$ is a language book. Jones wants to arrange his books so that all the books dealing with the same subject are together on the shelf. How many different arrangements are possible?
> 
> *Solution:* Since there are $4$ ways to arrange his math books, $3$ for chemistry, $2$ for history, and $1$ for language. That would constitute $4!\,3!\,2!\,1!$. However, there are also $4$ ways in which the subjects could be ordered, therefore, the answer is $4!\,4!\,3!\,2!\,1!$.

It is more interesting, however, when in the set of $n$ objects there are objects that are indistinguishable from one another.

> *Example:* How many different letter arrangements can be formed using the letters $P\,E\,P\,P\,E\,R\,$?
> 
> *Solution:* First note that there are $6!$ permutations of the letters $P_{1}\,E_{1}\,P_{2}\,P_{3}\,E_{2}\,R\,$ when the $3$ $P$'s and the $2$ $E$'s are distinguished from one another. However, consider any on these permutations, for instance, $P_{1}\,P_{2}\,E_{1}\,P_{3}\,E_{2}\,R\,$. If we now permute the $P$'s among themselves and the $E$'s among themselves, then the resultant arrangement would be of the form $P\,P\,E\,P\,E\,R\,$! That is, all $3!\,2!$ permutations are of the form $P\,E\,P\,P\,E\,R\,$. Hence, there are $\frac{6!}{3!\,2!}$ possible letter arrangements!

Notice that the above problem uses the fact that there are only a finite amount ways you can permute the orderings of $\{P_{1}\,,P_{2}\,,P_{3}\}$ and $\{E_{1}\,,E_{2}\}$ for each given permutation. This means that we will get $3!\,2!$ duplicate contributions for each unique contribution.

In general, the same reasoning shows that there are
$$
\frac{n!}{n_{1}!\,n_{2}!\,\dots n_{r}!}
$$
*different* permutations of $n$ objects, of which $n_{1}$ are alike, $n_{2}$ are alike, $\dots$, $n_{r}$ are alike.