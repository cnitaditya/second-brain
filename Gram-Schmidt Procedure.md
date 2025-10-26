The goal is to come up with a procedure for converting any *basis* into an *orthonormal basis*. The basic idea can be seen by a simple example. Consider the two dimensional space of arrows in a plane. Let us take two nonparallel vectors, which qualify as a basis. To get an orthonormal basis out of these, we do the following:

- Rescale the first by its own length, so it becomes a unit vector. This will be the first basis vector.
- Subtract from the second the vector its projection along the first, leaving behind the part perpendicular to the first.
- Rescale the left over piece by its own length. We know have the second unit basis vector that is orthogonal to the first.

Now we generalise this procedure in Dirac notation. Let $\ket{I},\ket{II},\dots$ be a linearly independent basis. The first vector of the orthonormal basis will be
$$
\ket{1}=\frac{\ket{I}}{\lvert I \rvert }  \,.
$$
As for the second vector in the basis, consider 
$$
\ket{2}=\frac{\ket{II} -\ket{1} \braket{ 1 | II }}{\lvert \ket{II} -\ket{1} \braket{ 1 | II } \rvert }\,.
$$
The third vector in the basis will be
$$
\ket{3}=\frac{{\ket{III}-\ket{1}\,\braket{ 1 | III } -\ket{2}\,\braket{ 2 | III } }}{\lvert {\ket{III}-\ket{1}\,\braket{ 1 | III } -\ket{2}\,\braket{ 2 | III } } \rvert } \,.
$$
There is nothing new with the generation of the rest of the basis. It follows the same procedure.

