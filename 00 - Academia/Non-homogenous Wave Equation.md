$$
\begin{cases}
u_{tt}=c^2u_{xx}+s(x,t) \\
u(0,t)=0,\quad u(L,t)=0 \\
u(x,0)=f(x), \quad u_{t}=g(x)
\end{cases}
$$

To solve this, we first look for a particular solution $v(x,t)$ of the *PDE* and boundary conditions. Consequently, the general solution will be of the form $u(x,t)=v(x,t)+w(x,t)$, where $w(x,t)$ is the general solution to the homogenous equation!

The initial conditions of our homogenous solution then have to satisfy
$$
\begin{cases}
w(x,0)=f(x)-v(x,0) \\
w_{t}(x,0)=g(x)-v_{t}(x,0)
\end{cases}
$$

# Steady State
If the source term is independent of time, then we can look for $v(x,t)=v(x)$. The *PDE* become