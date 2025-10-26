A partial differential equation (*PDE*) involves more than one independent variable. The _order_ of a PDE is the order of the highest partial derivative, similar to an *ODE*.

***Linear first order PDEs*** are generally easy to solve geometrically; the method works nicely for any *PDE* of the form $a(x,y)u_{x}+b(x,y)=0$. Some examples of such *PDE*s:
- [[Constant Coefficient Equation]]
- [[Variable Coefficient Equation]] 

***Boundary Conditions:*** An *initial condition*, much like in *ODE*s, specifies the physical state at a particular time $t_{0}$. However, unlike *ODE*s, in each physical problem there is a *domain* $D$ in which the *PDE* is valid. That is, the value of a dependent variable is specified at two *different* points; such conditions are called *boundary conditions*. The three typical *boundary conditions* are:
- [[Dirichlet Condition]]
- [[Neumann Condition]]
- [[Robin Condition]]

***Boundary Value Problems:*** A differential equation paired with suitable boundary conditions form a *two-point boundary value problem*.
$$
y''+p(x)y'+q(x)y=g(x)
$$
$$
y(\alpha)=y_{0}\quad y(\beta)=y_{1}
$$
To solve such problems we need to first find a function $y=y(x)$ that satisfies the differential equation in the interval $\alpha<x<\beta$ and then use the boundary conditions to determine the values of the arbitrary constants.

***Eigenvalue Problems:*** In separation of variables, we often encounter the problem of finding $2$ unknowns with $1$ equation. For example, consider $\phi''+\lambda \phi=0$, with some specified boundary conditions. Our task is to find the *eigenvalues* $\lambda$ (the values for which non trivial solutions occur) and *eigenfunctions* $\phi$ (the nontrivial solutions themselves) that satisfy the *PDE* and its *BC*s. This problem is given a special name: the *eigenvalue problem*!

> *Note:* The name *eigenvalues* and *eigenfunctions* stems from functional analysis, this is because we are dealing with operators not matrices. In linear algebra, we dealt with eigenvalues and their corresponding eigenvectors, this is **not** the case here!

More often than not, there will typically be an infinite set of *eigenvalues*, and along with them an infinite set of *eigenfunctions*. Since, we deal with linear and homogenous *PDE*s and *BC*s, we can leave our infinite sequence of solutions as an infinite sum with an undetermined coefficient $b_{n}$ corresponding to each eigenfunction $\phi_{n}$.
$$
\phi(x,t)=\sum_{n=1}^\infty {b_{n}\phi_{n}(x,t)}
$$
All that's left now is to choose the coefficients $b_{n}$ such that the *initial condition* is satisfied. Doing so, will yield a solution to the partial differential equation!

***Fourier Series:*** 
- [[Orthogonality of Sine & Cosine]]
- [[Finite Difference Method (PDE)]] 