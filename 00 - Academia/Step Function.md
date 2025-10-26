A function that is "OFF" before $t=a$ and "ON" after $t=a$. It can be used to easily express piecewise or discontinuous functions.
$$
u(t-a)=
\begin{cases}
0 & t < a\\
1 & t \geq a
\end{cases}
$$
The [[Laplace Transform]] of the step function can be derived as follows:
$$
\int_{0}^{\infty}u(t-a)e^{-st}dt=
\int_{a}^{\infty}e^{-st}dt=
\left[\frac{e^{-st}}{-s}\right]^{\infty}_{a}=\frac{e^{-as}}{s}
$$