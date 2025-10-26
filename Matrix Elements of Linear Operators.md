We are now accustomed to the idea of an abstract vector being represented in a basis by an $n$-tuple of numbers. We shall now see that in a similar manner a [[Linear Operator]] can be represented in a basis by a set of $n^2$ numbers, written as an $n\times n$ matrix.

Our starting point is the observation that the action of a linear operator is fully specified by its action on the basis vectors. 

Let $\ket{1},\dots,\,\ket{n}$ be a basis for the [[Vector Space]] $\mathbb V^n$. Let $\ket{i}$ denote any one of the basis vectors and $\Omega \ket{i}=\ket{i'}$ denote the transformed basis. Then any vector $\ket{V}\in \mathbb V^n$ undergoes the following change under $\Omega$:

$$
\Omega \ket{V}=\Omega \sum_{i}v_{i}\,\ket{i}=\sum_{i} v_{i}\,\ket{i'}\,.
$$
When we say $\ket{i'}$ is known, we mean its components in the original basis
$$
\braket{ j | i' } =\bra{j}\Omega \ket{i}\equiv \Omega_{ji}\,.
$$
Where $\Omega_{ji}$ is the $j^\text{th}$ component of the $i^\text{th}$ basis vector. The $n^2$ numbers, $\Omega_{ij}$, are the matrix elements of $\Omega$ in this basis.

If $\Omega \ket{V}=\ket{V'}$, then the components of the transformed ket are expressible in terms of the $\Omega_{ij}$ and the components of $\ket{V}$.
$$
{v_{i}}'=\braket{ i | V' }=\bra{i}\Omega \ket{V}=\bra{i}\Omega \left( \sum_{j} v_{j}\, \ket{j}  \right) =\sum_{j} v_{j}\,\bra{i}\Omega \ket{j}=\sum_{j}\Omega_{ij}\,v_{j}  
$$
The result is perfectly summarised by the following matrix relation.
$$
\begin{bmatrix}
v_1' \\
v_2' \\
\vdots \\
v_n'
\end{bmatrix}
=
\begin{bmatrix}
\langle 1 | \Omega | 1 \rangle & \langle 1 | \Omega | 2 \rangle & \cdots & \langle 1 | \Omega | n \rangle \\
\langle 2 | \Omega | 1 \rangle & \langle 2 | \Omega | 2 \rangle & \cdots & \langle 2 | \Omega | n \rangle \\
\vdots & \vdots & \ddots & \vdots \\
\langle n | \Omega | 1 \rangle & \langle n | \Omega | 2 \rangle & \cdots & \langle n | \Omega | n \rangle
\end{bmatrix}
\begin{bmatrix}
v_1 \\
v_2 \\
\vdots \\
v_n
\end{bmatrix}
$$
So given an operator $\Omega$, if we want any matrix element $\Omega_{ij}$, we compute $\Omega_{ij}=\bra{i}\Omega \ket{j}$! This way, in any given basis, the action of our operator on any vector is completely specified.

Above is how we quantitatively understand our operator for computations and proofs, however, to qualitatively understand it, we can look at it as a change of basis!

| Ket Perspective                                                                                                                                                   | Bra Perspective                                                                                                                                                     |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| *A linear operator can be thought of as an $n\times n$ matrix where the $j^\text{th}$ column represents the image of the $j^\text{th}$ basis ket under $\Omega$.* | *A linear operator can then be thought of as an $n\times n$ matrix where the $i^\text{th}$ row represents the image of the $i^\text{th}$ basis bra under $\Omega$.* |

> [!remark] Important Operators
> [[Identity Operator]]; [[Projection Operator]].

## Matrices Corresponding to Products of Operators
Consider next the matrices representing a product of operators:
$$
(\Omega\Lambda)_{ij}=\bra{i} \Omega\Lambda \ket{j} =\bra{i} \Omega I\Lambda \ket{j}\,.
$$
Now, we can use the *completeness relation*, to rewrite our result as follows:
$$
(\Omega\Lambda)_{ij}=\sum_{k} \bra{i} \Omega \ket{k}\bra{k} \Lambda \ket{j}=\sum_{k}\Omega_{ik}\Lambda_{kj}\,.
$$
Thus, *the matrix representing the product of operators is the product of the matrices representing the factors*.
## Hermitian, Anti-Hermitian, and Unitary Operators
> [!definition]
> An operator $\Omega$ is called *Hermitian* if $\Omega ^{\dagger}=\Omega$.

> [!definition]
> An operator $\Omega$ is *anti-Hermitian* if $\Omega ^{\dagger}=-\Omega$.

The adjoint is to an operator what the complex conjugate is to numbers. Hermitian and anti-Hermitian operators are like *pure real* and *pure imaginary parts*. 

Just as every number may be decomposed into real and imaginary parts, we can decompose every operator into its *Hermitian* and anti-Hermitian parts:
$$
\Omega= \frac{\Omega+\Omega ^{\dagger}}{2}+\frac{\Omega-\Omega ^{\dagger}}{2}\,.
$$
> [!definition]
> An operator $\Omega$ *unitary* if $UU^{\dagger}=I$.

This equation tells us that $U$ and $U^{\dagger}$ are *inverses* of one another. Following the analogy between operators and complex numbers, unitary operators are like complex numbers of *unit modulus*.

> [!theorem]
> Unitary operators preserve the inner product between the vectors they act on.

> [!proof]
> Let $U$ denote a unitary operator. Let $\ket{V_{1}'}=U\ket{V_{1}}$ and $\ket{V_{2}'}=U\ket{V_{2}}$. Then, $\braket{ V_{2}' | V_{1}'}= \braket{ U V_{2} | UV_{1}  }=\braket{ V_{2} |U^{\dagger}U| V_{1} }=\braket{ V_{2} | V_{1} }$.

Unitary operators are the generalisations of *rotation operators*, for just like rotation operators in three dimensions, unitary operators preserve the norm and inner products of vectors.