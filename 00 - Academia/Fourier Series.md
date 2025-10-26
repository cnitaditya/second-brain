$$
f(x)=a_{0}+\sum_{n=1}^\infty a_{n}\cos(nx)+\sum_{n=1}^\infty b_{n}\sin(nx)
$$
Our goal is to represent the function $f(x)$ as a sum of sines and cosines; namely, we want these sinusoids constructively and destructively interfering so that they morph into the desired function!

The key to finding the coefficients $a_{n}$ and $b_{n}$ will be *orthogonality*.
$$
\int_{-\pi}^\pi \cos(nx)\cos(kx)\,dx=\begin{cases}
0\quad\text{if }k\neq n \\
\pi\quad\text{if }k=n\neq 0 \\
2\pi\quad\text{if }k= n=0 \\
\end{cases}
$$
$$
\int_{-\pi}^\pi \sin(nx)\sin(kx)\,dx=\begin{cases}
0\quad\text{if }k\neq n \\
\pi\quad\text{if }k=n\neq 0 \\
0\quad\text{if }k= n=0 \\
\end{cases}
$$
$$
\int_{-\pi}^\pi \sin(nx)\cos(kx)\,dx=0
$$
Thus, to find the cosine coefficients $a_{n}$, I am to multiply both sides of the equation by $\cos(kx)$ and integrate from $-\pi \to \pi$. Likewise, for the sine coefficients $b_{n}$, I am to multiply by $\sin(kx)$ and integrate!
$$
\int_{-\pi}^\pi f(x)\cos(kx)\,dx=\sum_{n=0}^\infty \int_{-\pi}^\pi a_{n}\cos(nx)\cos(kx)\,dx
$$
> *Note:* I have swapped the summation and integral, this is trivially true for finite sums, however, for infinite sums this may not be the case!