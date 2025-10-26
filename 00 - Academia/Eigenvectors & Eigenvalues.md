An **eigenvector** of an $n \times n$ matrix $A$ is a nonzero vector $\vec x$ such that $A\,\vec x=\lambda\vec x$. A scalar $\lambda$ is called an **eigenvalue** of $A$ if there is a nontrivial solution $\vec x$ of $A\vec x=\lambda \vec x$; such an $\vec x$ is called an *eigenvector corresponding to $\lambda$*. 

The eigenvectors of a linear transformation matrix $A$ are special vectors that remain on their own span after transformation ([[Linear Transformations]]). Each eigenvector has associated with it an eigenvalue which is just the factor by which they are stretched or squished.

Mathematically, we can describe this as:
$$A\,\vec v=\lambda \, \vec v$$
$$(A-\lambda I)\,\vec v=\vec 0$$
Which essentially just says what vectors, after a transformation, remain on their span! Also we know that the only way to transform a non-zero vector to $\vec 0$, is when the transformation squishes space into a lower dimension, in other words, the determinant of the matrix is 0 ([[Determinants]]). Thus, we can find the eigenvalues using the following:
$$\det {(A-\lambda I)} =0$$
> A useful example is to think about some 3D rotation. If we can find an eigenvector for the matrix that defines that transformation, we essentially find an axis of rotation! The corresponding eigenvalue would have to be 1, since rotations never stretch or squish anything.
