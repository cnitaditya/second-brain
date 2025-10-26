Suppose we have a magnetised material with magnetisation $\mathbf{M}$. What field does this object produce? 

Well, the vector potential of a single dipole is $\mathbf{m}$ is given by
$$
\mathbf{A}(\mathbf{r})=\frac{\mu_{0}}{4\pi} \frac{\mathbf{m}\times \mathbf{\hat{d}}}{d^2}\,,
$$
and a magnetised object is just a collection of tiny magnetic dipoles that we can integrate over!
$$
\mathbf{A}(\mathbf{r})=\frac{\mu_{0}}{4\pi} \int\frac{\mathbf{M}\times \mathbf{\hat{d}}}{d^2}\,d\tau'
$$
But since $\frac{\mathbf{\hat{d}}}{d^2}=\nabla'\left( \frac{1}{d} \right)$, we can rewrite the vector potential as
$$
\mathbf{A}(\mathbf{r})=\frac{\mu_{0}}{4\pi} \int \left[\mathbf{M}\times\nabla'\left( \frac{1}{d} \right)\right]\,d\tau'\,.
$$
Through integration by parts and a handy product rule we can simplify our integral to
$$
\mathbf{A}(\mathbf{r})=\frac{\mu_{0}}{4\pi} \int \frac{1}{d}\left[\nabla'\times\mathbf{M(\mathbf{r'})}\right]\,d\tau'+\frac{\mu_{0}}{4\pi} \int \frac{1}{d}\left[\mathbf{M(\mathbf{r'})}\times d\mathbf{a'}\right]\,.
$$
The first term looks just like the potential of a volume current,
$$
\mathbf{J}_b=\nabla \times \mathbf{M}\,,
$$
while the second looks like the potential of a surface current,
$$
\mathbf{K}_{b}=\mathbf{M}\times \mathbf{\hat{n}}\,.
$$
This reduces the potential sourced by a magnetised sample to
$$
\boxed{
\mathbf{A}(\mathbf{r})=\frac{\mu_{0}}{4\pi} \int \frac{\mathbf{J}_{b}(\mathbf{r'})}{d}\,d\tau'+\frac{\mu_{0}}{4\pi} \int \frac{\mathbf{K}_{b}(\mathbf{r'})}{d}\,da'.}
$$


