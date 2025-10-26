## Quantum Mechanics
The [[Inner Product]] is a number we are trying to generate from two kets $\ket{V}$ and $\ket{W}$, which are both represented by column vectors in some basis. 

Our trick for producing a number out of two columns has been to associate a unique row vector with one column (its transpose conjugate) and form its matrix product with the other column vector.

This has the feature that the answer depends on which of the two vectors we are going to convert to the row, the two choices ($\braket{ V | W }$ and $\braket{ W | V }$) leading to answers related by complex conjugation.

Column vectors are concrete manifestations of an abstract vector $\ket{V}$ in a basis. We can also work backward and associate with each row vector an abstract object $\bra{W}$, called *bra-W*.

So, associated with every ket $\ket{V}$ is a column vector. The ket's *adjoint* is a row vector, and associated to this row vector is an abstract *bra* $\bra{V}$. Thus there are two vector spaces, the space of kets and a *dual* space of bras.

Inner products are really defined only between bras and kets, and hence from elements of two distinct but related vector spaces. There is a basis of vectors $\ket{i}$ and a similar basis $\bra{i}$ for expanding bras. The basis ket $\ket{i}$ is represented in the basis we are using by a column vector with all zeros except for a $1$ in the $i^\text{th}$ row, while the basis bra $\bra{i}$ is a row vector with all zeros except for $1$ in the $i^\text{th}$ column.