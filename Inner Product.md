## Quantum Mechanics
We want to invent a generalisation called the *inner product* or *scalar product* between any two vectors $\ket{V}$ and $\ket{W}$. We denote it by the symbol $\braket{ V | W }$. It is once again a number (generally complex) dependent on two vectors. We demand it obey the following axioms.

> [!axiom]
> An *inner product* on a complex vector space must obey
> - *Skew-symmetry*: $\braket{ V | W }=\braket{ V | W }^*$
> - *Positive semi-definiteness*: $\braket{ V | V }\geq 0$ and $\braket{ V | V }=0 \iff \ket{V}=\ket{0}$
> - *Linearity*: $\bra{V}\,(a\ket{W}+b\,\ket{Z})=\braket{ V | aW +bZ}=a\braket{V|W}+b\braket{V|Z}$

> [!definition]
> A vector space with an inner product is called an *inner product space*.

Notice that we have not yet given an explicit rule for actually evaluating the inner product, rather we demand that any rule we come up with must have these properties.

The first property ensures that $\braket{ V | V }$ is real. The second ensures that $\braket{ V | V }$ is *positive semidefinite*, vanishing only if the vector itself does. The third expresses the *linearity* of the inner product.

What if the first factor in the product is a linear superposition,  $\braket{ aW+bZ | V }$? This product expresses the *antilinearity* of the inner product.
$$
\braket{ aW+bZ | V }= \braket{ V | aW+bZ }^*=a^*\braket{ V | W }^*+b^*\braket{ V | Z }^*=a^*\braket{ W | V }+b^*\braket{ Z | V }
$$
> [!definition]
> We say that two vectors are orthogonal if their inner product vanishes.

> [!definition]
> We will refer to $\sqrt{ \braket{ V | V } }=\lvert V \rvert$ as the *norm* of a vector. A *normalised vector* has unit norm.

> [!definition]
> A set of basis vectors all of unit norm, which are pairwise orthogonal are called an *orthonormal basis*.

We are now ready to obtain a concrete formula for the inner product in terms of the components of any two given vectors. By following the axioms obeyed by the inner product, we obtain
$$
\braket{ V | W } =\sum_{i}\sum_j {v_{i}}^*w_{j} \braket{ i | j } \,.
$$
> [!theorem] Gram-Schmidt Theorem
> Given a basis we can form linear combinations of the basis vectors to obtain an *orthonormal basis*.

Postponing the proof for a moment, let us assume the [[Gram-Schmidt Procedure]] has been performed and we have an *orthonormal basis*. Then,
$$
\braket{ i | j } =\delta_{ij}\,.
$$
This means our double sum for the inner product collapses to a single one because of the Kronecker delta!
$$
\braket{ V | W } =\sum_{i}{v_{i}}^*w_{i}   
$$
And this is the form we will use from now on. This simplification is only because of the orthonormal basis used; and the *Gram-Schmidt theorem* allows us to do so given any basis!

We can now come to appreciate the *skew-property* enforced on the inner product. With the above formula, we can see that
$$
\braket{ V | V } =\sum_{i}{\lvert v_{i} \rvert}^2 \geq 0\,,
$$
thus it is sensible to refer to $\braket{ V | V }$ as the length or norm squared. 



