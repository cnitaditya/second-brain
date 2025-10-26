## Quantum Mechanics
An operator $\Omega$ is an instruction for transforming any given vector $\ket{V}$, into another, $\ket{V'}$. The action of the operator is represented as follows:
$$
\Omega \ket{V} =\ket{V'}\,. 
$$
Operators can also act on bras:
$$
\bra{W}\Omega=\bra{W'} 
$$

For the purpose of quantum mechanics, we will restrict ourselves to linear operators that do not take us out of the vector space we are in. Linear operators obey the following rules:

- $\Omega\alpha \ket{V}=\alpha\Omega \ket{V}$
- $\Omega \{ \alpha \ket{V}+\beta \ket{W} \}=\alpha\,\Omega \ket{V}+\beta\,\Omega \ket{W}$
- $\bra{V}\alpha\Omega=\bra{V}\Omega\alpha$
- $\{ \bra{V} \alpha +\bra{W}\beta\}\Omega=\alpha\bra{V}\Omega+\beta \ket{W}\Omega$

> [!axiom]
> **DO NOT UNDERSTAND CONVENTION / DIRAC NOTATION:** Specifically, sometimes we are swapping the side the scalar is on in the bras. it gets confusing because $\bra{aV}=a^*\bra{V}$.
> 

One neat property of linear operators is that an action on a sum of vectors is the sum of the actions on each vector. Hence, once an action on the basis vectors are known, an action on *any* vector in the space is determined!

In general, for a basis $\ket{1},\dots,\,\ket{n}$ in $\mathbb V^n$, an operation on any vector $\ket{V}\in\mathbb V^n$ is given by 
$$
\Omega \ket{V}=\sum_{i}v_{i}\,\Omega \ket{i}=\sum_{i}v_{i}\,\ket{i'}\,.
$$
The product of two operators stands for the instructional sequence, namely, $\Lambda\Omega \ket{V}=\Lambda(\Omega|V)$. In general, the order of the operation in a product is very important. We call
$$
[\Omega,\Lambda]\equiv\Omega\Lambda-\Lambda\Omega
$$
the *commutator* of $\Omega$ and $\Lambda$; when this is not zero, the two operators do not commute. Two useful identities involving commutators are
$$
[\Omega,\,\Lambda\theta]=\Lambda[\Omega,\,\theta]+[\Omega,\Lambda]\theta
$$
$$
[\Lambda\Omega,\,\theta]=\Lambda[\Omega,\theta]+[\Lambda,\,\theta]\Omega
$$
> [!note]
> **Note:** Apart from the emphasis on ordering, these rules resemble the chain rule in calculus for the derivative of a product!

The inverse of $\Omega$, denoted $\Omega^{-1}$, satisfies $\Omega\Omega^{-1}=\Omega^{-1}\Omega=I$. However, not every operator has one! Another important feature is that the inverse of a product is the product of the inverses.

To work with *linear operators*, we use decompose its "action" by representing them through a *matrix* ([[Matrix Elements of Linear Operators]]). 