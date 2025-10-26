Let $\Omega=\{z\in \mathbb{C} :|z-w|=R\}$ and construct a holomorphic function $f\in H(\Omega)$. Let $r<R$. By [[Cauchy's Integral Formula]], we have

$$
f(w)=\frac{1}{2\pi i}\oint_{|z-w|=r}{\frac{f(z)}{z-w}}dz
$$
The contour can be parametrised as $\alpha(t)=w+e^{it}$, where $t\in[0,2\pi]$.
$$f(w)=\frac{1}{2\pi}\int_{0}^{2\pi}f(w+re^{it})\,dt$$
> This result states that the value of any holomorphic function is just the average of its value around it!






