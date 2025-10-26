[[Faraday's Law]] generalised the electrostatic rule $\mathbf{\nabla \times E}=0$ to the time-dependent regime. The divergence of $\mathbf{E}$ is still given by [[Gauss's Law]] ($\mathbf{\nabla \cdot E}=\frac{\rho}{\epsilon_{0}}$).

If $\mathbf{E}$ is a *pure* Faraday field, meaning that it is exclusively due to a changing $\mathbf{B}$, then
$$
\mathbf{\nabla \cdot E}=0
$$
$$
\mathbf{\nabla \times E}=-\frac{ \partial \mathbf{B} }{ \partial t } 
$$
However, this is *mathematically* identical to magnetostatics!
$$
\mathbf{\nabla \cdot B}=0
$$
$$
\mathbf{\nabla \times B}=\mu_{0}\mathbf{J} 
$$
Hence, Faraday-induced electric fields are determined by $- \frac{ \partial \mathbf{B} }{ \partial t }$ in exactly the same way magnetostatic fields are determined by $\mu_{0}\mathbf{J}$. The analogue to the [[Biot-Savart Law]] is:

$$
\mathbf{E}=-\frac{1}{4\pi}\frac{ \partial  }{ \partial t }\int \frac{\mathbf{B}\times \mathbf{\hat{d}}}{d^2}d\tau' \,,
$$
and, if symmetry permits, we can use all the tricks associated to [[Ampere's Law]] in integral form:
$$
\oint\mathbf{E}\cdot d\mathbf{l}=-\frac{d\Phi}{dt}\,.
$$

> *Note:* Magnetostatics holds for only time-independent currents, but there is no such restriction on $\frac{ \partial \mathbf{B} }{ \partial t }$!

