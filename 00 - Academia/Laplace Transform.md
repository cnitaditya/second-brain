The Laplace transform of $f(t)$ denoted by $\mathcal{L}\{f(t)\}$ is:
$$
\mathcal{L}\{f(t)\}=F(s)=\int_{0}^{\infty}e^{-st}f(t)dt
$$
If $f(t)$ is [[Piecewise Continuous]] and of [[Exponential Order]] for a certain constant $c$, only then is the transform defined for all $s>c$. Simply, $f(t)$ should grow slower than $e^{st}$ for the improper integral to converge!

The transform has the following two properties:
1. $\mathcal{L}\{a\,f(t)+b\,g(t)\}=a\,\mathcal{L}\{f(t)\}+b\,\mathcal{L}\{g(t)\}$ 
2. $\mathcal L\{f(t)*g(t)\}=\mathcal L\{f(t)\}\,\mathcal L\{g(t)\}$

> *Note:* For some common Laplace transforms see the [[Laplace Transform Table]]!