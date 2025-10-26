For the purpose of this section, let $S$ denote a sample space which represents the set of all possible *microscopic states* a system could be in.

As we introduce these definitions, let's keep a simple example in mind, say flipping two coins. In this case, the sample space is $S=\{HH,\,HT,\,TT,\,TH\}$.

> [!definition]
> **Definition:** A microstate $w\in S$ is a *complete* specification of the microscopic state of the system.

In the case of flipping two coins, a microstate would be any element of the sample space, for example $HH$ or $HT$.

> [!definition]
> **Definition:** A macrostate $A \subseteq S$ is the set of all microstates that correspond to the same macroscopic observables.

In our example, one macrostate could be all states that correspond to $1$ heads; namely, $M=\{HT,\,TH\}\,$. Notice that a macrostate is inherently more ambiguous than that of a microstate and there are many ways in which we can define our macrostates.

But to have well defined and meaningful macrostates, we must ensure that our description can partition our sample space into disjoint sets that when joined together once again form the sample space, like a jigsaw puzzle!

> [!remark]
> **Remark:** Rather than viewing macrostates as vague descriptions, we can more precisely define them as a family of indexed subsets $\{M_{i}\}$ that partition the sample space $S$. Each macrostate $M_i\subseteq S$ groups together all microstates that share a common macroscopic property (e.g., number of heads). This ensures that the collection ${M_{0},M_{1},\dots,M_n}$ is disjoint and exhaustive, satisfying $\bigcup_i M_i = S$.

> [!definition]
> **Definition:** The multiplicity of a macrostate $A \subseteq S$, denoted by $\Omega(A)$, is simply the number of microstates that are contained within $A$, that is, $|A|$.

Using the previously defined macrostate $M$, its multiplicity is: $\Omega(M)=2$. In words, there are two ways in which we can obtain $1$ heads. 