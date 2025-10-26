For us to use this method, our *PDE* must be linear with respect to the solution $u(x,t)$.

## Heat Equation
**Dirichlet Boundary Conditions:** $u(0,t)=0$ and $u(L,t)=0$. This essentially describes an insulated rod clamped between ice.

The system of equations is given by:

BC: $u(0,t)=0$ and $u(L,t)=0$
IC: $u(x,t)=0$

We assume that $u(x,t)=X(x)T(t)$. Thus $u_{t}=X(x)\dot{T}(t)$ and $u_{xx}=\ddot{{X}}(x){T}(t)$. 
> *Note:* We can assume this form when the *PDE* is linear and separable. But the separable condition is a bit ambiguous!

Consequently:

$$
\frac{\dot{T}(t)}{\alpha^2T(t)}=\frac{\ddot{{X}}(x)}{X(x)}=\lambda
$$

Thus, the time part of the equation solves:

$$
T(t)=ce^{\lambda\alpha^2t}
$$
From here we find the boundary conditions, produce a neat implication:

$$
u(0,t)=X(0)T(t)=0\implies X(0)=0
$$
$$
u(L,t)=X(L)T(t)=0\implies X(L)=0
$$

Space part:

$$
\ddot{{X}}(x)=\lambda X(x)
$$

**Eigen value problem:**

$\lambda>0$:
$$
X(x)=Ae^{-\mu x}+Be^{\mu x}
$$
plugging in the BC we get $A=-B=0$


$\lambda=0$:
$$
X(x)=Ax+B
$$
plugging in the BC we get $A=-B=0$
