A method to solve [[Homogenous Systems of ODEs]]!
## Distinct & Real Eigenvalues
$$
\vec x\,'= P\, \vec x
$$
$$
\vec x\,'= e^{\lambda t} \, \vec v
$$
In particular, if we find $n$ distinct real eigen values, we can fully solve the system! However, we need to think about complex eigenvalues, and multiple eigen values.


> *Remark:* Suppose $Q \in R[x]$ (real polynomial), and $a+ib \in \mathbb C$ is a root of $Q$, then $a-ib$ (the conjugate) is also a root of $Q$.

By extension if $P$ is a real matrix and $\lambda=a+ib$ is an eigenvalue, then you know that $\bar \lambda=a-ib$ is also an eigenvalue. So if $\vec v_{n}$ is an eigenvector associated with $\lambda$, then:
$$
\vec x_1 = \text{Re} \begin{bmatrix} \vec v_1 & e^{\lambda t}\end{bmatrix} 
$$
$$
\vec x_2 = \text{Im} \begin{bmatrix} \vec v_1 & e^{\lambda t}\end{bmatrix}
$$
are linearly independent solutions.
## Multiple Eigenvalues


## Algorithm
1. Write the system in the form $\vec x\,'= P\, \vec x$
2. Find the eigenvalues of $P$ by $|P-\lambda \, \text{Id}|$   
3. Find the eigenvector of each of the associated eigenvalues

