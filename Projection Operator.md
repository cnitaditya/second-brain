Let us first get acquainted with *projection operators*. Consider the [[Expansion of Vectors in an Orthonormal Basis]], let's say for an arbitrary ket $\ket{V}$:
$$
\ket{V} =\sum_{i}\ket{i}\braket{ i | V }  \,.
$$
In terms of the object $\ket{i} \bra{i}$ (a [[Linear Operator]] which, by definition, acts on $\ket{V}$ to give $\ket{i}\braket{ i | V }$), we may write the above equation as
$$
\ket{V}=\left( \sum_{i}\ket{i} \bra{i}  \right) \ket{V}\,.
$$
Since the above equation is true for all $\ket{V}$, the object in the brackets must be identified with the [[Identity Operator]]
$$
I=\sum_{i=1}^{n} \ket{i} \bra{i} =\sum_{i=1}^{n} \mathbb P_{i}
$$
The object $\mathbb P_{i}$ is called the *projection operator* for the ket $\ket{i}$. The above equation is called the *completeness relation*, it expresses the identity as a sum of projection operators.

Consider $\mathbb{P}_{i}\ket{V}=\ket{i} \braket{ i | V }=\ket{i}\,v_{i}$. Clearly, $\mathbb{P}_{i}$ is linear. Notice that whatever $\ket{V}$ is, $\mathbb{P}_{i}\ket{V}$ is a multiple of $\ket{i}$ with a coefficient ($v_{i}$) which is the component of $\ket{V}$ along $\ket{i}$. The completeness relation says that the sum of all projections will be the vector itself. Projection on the bras act the same way:
$$
\bra{V}\mathbb{P}_{i}=\braket{ V | i } \bra{i}={v_{i}}^*\bra{i} \,.
$$
Projection operators corresponding to the basis vectors obey:
$$
\mathbb{P}_{i}\mathbb{P}_{j}=\ket{i} \braket{ i | j } \bra{i} =\delta_{ij}\mathbb{P}_{j}\,.
$$
This equation tells us two things:
1. Once $\mathbb{P}_{j}$ projects $\ket{V}$ on $\ket{j}$, further applications of $\mathbb{P}_{j}$ makes no difference;
2. The subsequent application of $\mathbb{P}_{j\neq i}$ will result in zero, since we are working with an *orthonormal basis*.

Let us now turn to the matrix elements of $\mathbb{P}_{i}$ ([[Matrix Elements of Linear Operators]]). We know $\ket{i}$ corresponds to a column vector with a one in the $i^\text{th}$ row and $\bra{i}$ corresponds to a column vector with a one in the $i^\text{th}$ column. Thus, $\ket{i} \bra{i}$ should be an $n\times n$ matrix with a one in the $i^\text{th}$ row and column.
$$
|i\rangle \langle i| \leftrightarrow
\begin{bmatrix}
0 & \cdots & 0 & \cdots & 0 \\
\vdots & & \vdots & & \vdots \\
0 & \cdots & 1 & \cdots & 0 \\
\vdots & & \vdots & & \vdots \\
0 & \cdots & 0 & \cdots & 0
\end{bmatrix}
$$
> [!remark]
> The [[Inner Product]] $\braket{ V | V' }$ represents a bra and ket that have found each other, while $\ket{V} \bra{V'}$ is sometimes called an *outer product*, has the two objects looking the other way for a bra or a ket to dot with.

The more direct approach to matrix elements gives 
$$
\left( \mathbb{P}_{i} \right)_{kl}=\braket{ k | i } \braket{ i | l }=\delta_{ki}\delta_{il}\,,
$$
which is identical to the matrix. Notice that this result agrees with the *completion relation*!

