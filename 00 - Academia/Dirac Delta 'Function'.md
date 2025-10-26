$$
\delta_{a,\epsilon}(t)=
\begin{cases}
0 & t < a \\
\frac{1}{\epsilon} & a \leq t \leq a+\epsilon)\\
0 & a+\epsilon < t
\end{cases}
$$
Notice, that if we plot this function, during the non zero interval, we get a rectangle with side lengths $\frac{1}{\epsilon}$ and $\epsilon$. Furthermore, since the function is $0$ everywhere else, we can define the integral from $0 \to \infty$ to be the product of the side lengths:
$$
\int_{0}^{\infty}\delta_{a,\epsilon}(t)dt=1
$$
When we take the ${\epsilon \to 0}$, notice the function behaves as follows:
$$
\delta_{a}(t)=
\begin{cases}
\infty & t = a\\
0 & t \neq a
\end{cases}
$$
$$
\int_{0}^{\infty}\delta_{a}(t)dt=1
$$
If this doesn't make sense, think of it as the area of the rectangle. As the width $\epsilon$ gets smaller, the height $\frac{1}{\epsilon}$ gets larger, and the area remains the same!

Now, we use the delta function as follows:
$$
\int_{0}^{\infty}\delta_{a,\epsilon}(t)g(t)dt=
\int_{a}^{a+\epsilon}\frac{1}{\epsilon}g(t)dt
$$
Using the [[Mean Value Theorem For Integrals]], we can then evaluate the integral to be $g(c)$, where $c\in[a,a+\epsilon]$. Now, as ${\epsilon \to 0}$, notice $c=a$ and the integral evaluates to:
$$
\int_{0}^{\infty}\delta_{a}(t)g(t)dt=g(a)
$$