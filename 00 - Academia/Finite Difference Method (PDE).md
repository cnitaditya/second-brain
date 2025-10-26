The finite difference method is a common technique for finding approximate solutions to partial differential equations (*PDEs*). It involves solving a system of relations that connects the values of unknown functions at points that are sufficiently close to one another.

The first step is to discretise the derivatives of a function by finite differences. If we assume that a function can be differentiated many times, then we obtain the following result by applying Taylor’s formula:
$$
f(x + \Delta x) = f(x) + \Delta x f'(x) + \frac{\Delta x^2}{2!} f''(x) + \frac{\Delta x^3}{3!} f^{(3)}(x) + \dots
$$
We can now approximate the first and second order derivatives from this result; however, we have to truncate off some terms, that is our error. In practice, three basic types of finite differences are commonly considered: forward, backward, and central.

> ***Definition:*** The forward difference method approximates the first order derivative to be $\frac{f(x+\Delta x)-f(x)}{\Delta x}+\mathcal O(\Delta x)=f'(x)$. This approximation is said to be first order accurate.

> ***Definition:*** The backward difference method approximates the first order derivative to be $\frac{f(x)-f(x-\Delta x)}{\Delta x}+\mathcal O(\Delta x)=f'(x)$. This approximation is said to be first order accurate.

 > ***Definition:*** The central difference method approximates the second order derivative to be $\frac{f(x+\Delta x)-2f(x)+f(x-\Delta x)}{\Delta x^2}+\mathcal O(\Delta x^2)=f''(x)$. This approximation is said to be second order accurate.