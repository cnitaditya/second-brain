The aim of this section is to attack Laplace's equation directly using separation of variables. This method is applicable in circumstances where the potential or the charge density is specified on the boundaries of some region.

The basic strategy is very simple: *We look for solutions that are products of functions, each of which depends only on one of the coordinates*.
## Cartesian Coordinates
The first step is to assume a solution of the form $V(x,y,z)=X(x)Y(y)Z(z)$. Then plug our solution into the *PDE* and separate the variables, typically this is accomplished by dividing through by $V$. Doing so, we obtain $\frac{1}{X} \frac{d^2X}{dx}+\frac{1}{Y} \frac{d^2Y}{dy}+\frac{1}{Z} \frac{d^2Z}{dz}=0$.

Our *PDE* has now been separated so that we have $f(x)+g(y)+h(z)=0$! This implies that $f$, $g$, and $h$ must be constant and $C_{1}+C_{2}+C_{3}=0$. So we obtain the following relations
$$
\frac{1}{X} \frac{d^2X}{dx}=C_{1}
$$
$$
\frac{1}{Y} \frac{d^2Y}{dy}=C_{2}
$$
$$
\frac{1}{Z} \frac{d^2Z}{dz}=C_{3}
$$
> *Note:* A *PDE* has now been converted into a collection of *ODE*s. This drastically reduce the complexity of our problem, all we have left is to apply strategically guess solutions based on the boundary conditions specified in the problem at hand!

We now have an *eigenvalue problem* which is solved using some of our formulated boundary conditions! Typically, this will yield an infinite set of eigenfunctions each of which corresponding to a specific eigenvalue. Most likely, we will have one boundary condition left to evoke but it will usually be some function. To make our solution satisfy the *BC* we must use Fourier series; that is, choose coefficients such that the infinite sum of sines and/or cosines converges to the specified function!
## Spherical Coordinates
In spherical coordinates, Laplace's equation reads:
$$
\frac{1}{r^2}\frac{ \partial }{ \partial r }\left( r^2\frac{ \partial V }{ \partial r }  \right) +\frac{1}{r^2\sin\theta}\frac{ \partial  }{ \partial \theta }\left( \sin\theta \frac{ \partial V }{ \partial \theta }  \right) +\frac{1}{r^2\sin^2\theta}\left( \frac{ \partial^2 V }{ \partial \phi^2 }  \right)=0
$$
As evident, because of the cross term in the azimuthal component, I will not be able to separate variables. Therefore, we assume **azimuthal symmetry**, so that $V$ is independent of $\phi$.

$$
\frac{ \partial }{ \partial r }\left( r^2\frac{ \partial V }{ \partial r }  \right) +\frac{1}{\sin\theta}\frac{ \partial  }{ \partial \theta }\left( \sin\theta \frac{ \partial V }{ \partial \theta }  \right)=0
$$
As in cartesian coordinates, we look for solutions of the form $V(r,\theta)=R(r)\Theta(\theta)$. Substituting our solution into our equation yields
$$
\frac{1}{R} \frac{d}{dr}\left( r^2 \frac{dR}{dr} \right)=l(l+1)\implies R(r)=Ar^{l}+\frac{B}{r^{l+1}}
$$
$$
\frac{1}{\sin\theta}\frac{ \partial  }{ \partial \theta }\left( \sin\theta \frac{ \partial \Theta }{ \partial \theta }  \right)=-l(l+1)\implies\Theta(\theta)=P_{l}(\cos\theta)
$$
> *Note:* The reason $l(l+1)$ was chosen as the constant is because the solutions to the angular equation are then **Legendre polynomials** in the variable $\cos\theta$ which are both orthogonal and complete!

The general solution is then the linear combination of all the eigenfunctions!
$$
V(r,\theta)=\sum_{l=0}^\infty{\left(A_{l}r^{l}+\frac{B_{l}}{r^{l+1}}\right)P_{l}(\cos\theta)}
$$
To determine the coefficients that satisfy our *BC* we use the **orthogonality of Legendre polynomials**
$$
\int_{-1}^1 P_{l}(x)P_{l'}(x)dx=-\int_{\pi}^0{P_{l}(\cos \theta)P_{l'}(\cos\theta)\sin\theta \,d\theta}=\int_{0}^\pi{P_{l}(\cos \theta)P_{l'}(\cos\theta)\sin\theta \,d\theta}
$$
$$
\int_{0}^\pi{P_{l}(\cos \theta)P_{l'}(\cos\theta)\sin\theta \,d\theta}=
\begin{cases} 
0, \quad \text{if }l'\neq l \\
\frac{2}{2l+1}, \quad \text{if }l'= l
\end{cases}
$$
> *Note:* For this reason, when trying to find the undetermined coefficients, we multiply by $P_{l'}(\cos\theta)\sin\theta$ and integrate from $0 \to \pi$!

> *Remark:* In general these integrals are cumbersome to analytically evaluate, instead, we prefer to write the write hand side in terms of Legendre polynomials and see what coefficients survive!

