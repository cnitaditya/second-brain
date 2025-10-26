> [!question] Question 1
> Derive the second order Legendre polynomial using orthogonality and express $\cos(\pi x)$ in that basis (only up to the second order term).

> [!proof]+ Answer
> ![[IMG_3332.jpg]]
> 
> ![[IMG_3333.jpg]]

> [!question] Question 3
> Consider the two states $\ket{\psi}=i\ket{\phi_{1}}+3i\ket{\phi_{2}}-\ket{\phi_{3}}$ and $\ket{\chi}=\ket{\phi_{1}}-i\ket{\phi_{2}}+5i\ket{\phi_{3}}$, where $\ket{\phi_{1}}$, $\ket{\phi_{2}}$, and $\ket{\phi_{3}}$ are orthonormal.
> 
> 2. Calculate $\braket{\psi|\psi}$, $\braket{ \chi | \chi }$, $\braket{ \psi | \chi }$, $\braket{ \chi | \psi }$, and infer $\braket{ \psi+\chi | \psi+\chi }$. Are the scalar products $\braket{ \psi | \chi }$ and $\braket{ \chi | \psi }$ equal?
> 3. Calculate $\ket{\psi} \bra{\chi}$ and $\ket{\chi} \bra{\psi}$. Are they equal? Calculate their traces and compare.
> 4. Find the Hermitian conjugates of $\ket{\psi}$, $\ket{\chi}$, $\ket{\psi} \bra{\chi}$, and $\ket{\chi} \bra{\psi}$.

> [!proof]+ Answer
> - $\braket{ \psi | \psi }=(-i)(i)+(-3i)(3i)+(-1)(-1)=11$
> - $\braket{ \chi | \chi }=(1)(1)+(i)(-i)+(-5i)(5i)=27$
> - $\braket{ \psi | \chi }=(-i)(1)+(-3i)(-i)+(-1)(5i)=-i-3-5i=-3-6i$
> - $\braket{ \chi | \psi }=(1)(i)+(i)(3i)+(-5i)(-1)=i-3+5i=-3+6i$
> - $\braket{ \psi+\chi | \psi+\chi }=\braket{ \psi | \psi } +\braket{ \chi | \psi }+\braket{ \psi | \chi }+\braket{ \chi | \chi }=32$
> 
> The scalar products $\braket{ \psi | \chi }$ and $\braket{ \chi | \psi }$ are not equal, they are related only through conjugation.
> 
> ---
> 
> - $$\ket{\psi} \bra{\chi} =\begin{bmatrix}i \\3i \\-1\end{bmatrix} \cdot\begin{bmatrix}1 & i & -5i\end{bmatrix} =\begin{bmatrix}i & -1 & 5 \\3i & -3 & 15 \\-1 & -i & 5i\end{bmatrix}$$
> - $$\ket{\chi} \bra{\psi} =\begin{bmatrix}1 \\-i \\5i\end{bmatrix} \cdot\begin{bmatrix}-i & -3i & -1\end{bmatrix} =\begin{bmatrix}-i & -3i & -1 \\-1 & -3 & i \\5 & 15 & -5i\end{bmatrix}$$
> 
> The two are not equal, instead, they are conjugate transposes of one another. In other words, they are the adjoint of one another.
> 
> - $\text{tr }(\ket{\chi}\bra{\psi})=-3-6i$
> - $\text{tr }(\ket{\psi}\bra{\chi})=-3+6i$
> 
> Comparing their traces, we find that they are related through complex conjugation.
> 
> ---
> 
> - $\ket{\psi}^{\dagger}=\bra{\psi}=-i\bra{\phi_{1}}-3i\bra{\phi_{2}}-\bra{\phi_{3}}$
> - $\ket{\chi}^{\dagger}=\bra{\chi}=\bra{\phi_{1}}+i\bra{\phi_{2}}- 5i\bra{\phi_{3}}$
> - $(\ket{\psi} \bra{\chi})^{\dagger}=\ket{\chi} \bra{\psi}$
> - $(\ket{\chi} \bra{\psi})=\ket{\psi} \bra{\chi}$

> [!question] Question 4  
> Consider two states $\ket{\psi_{1}}=\ket{\phi_{1}}+4i\ket{\phi_{2}}+5\ket{\phi_{3}}$ and $\ket{\psi_{2}}=b\ket{\phi_{1}}+4\ket{\phi_{2}}-3i\ket{\phi_{3}}$, where $\ket{\phi_{1}}$, $\ket{\phi_{2}}$, and $\ket{\phi_{3}}$ are orthonormal kets, and where $b$ is a constant.  
> Find the value of $b$ so that $\ket{\psi_{1}}$ and $\ket{\psi_{2}}$ are orthogonal.

> [!proof]+ Answer
> For $\ket{\psi_{1}}$ and $\ket{\psi_{2}}$ to be orthogonal, I need their inner product to vanish. That is, $\braket{ \psi_{1} | \psi_{2} }=0$. 
> 
> To take the inner product we first compute $\bra{\psi_{1}}$. By taking the adjoint of $\ket{\psi_{1}}$, we find $\bra{\psi_{1}}=\bra{\phi_{1}}-4i\bra{\phi_{2}}+5\bra{\phi_{3}}$.
> 
> Consequently, we take the inner product $\braket{ \psi_{1} | \psi_{2} }=b-31i$. Therefore, for the inner product to vanish, we must have $b=31i$.

