If we want an approximate for the [[Magnetic Vector Potential]] of a localised current distribution, we perform a multipole expansion! As we found in [[Multipole Expansion (Electric Potential)]], 
$$
\frac{1}{d}=\frac{1}{r}\sum_{n=0}^\infty \left( \frac{r'}{r} \right)^n P_{n}\cos\alpha\,.
$$
Where $\alpha$ is the angle between $\mathbf{r}$ and $\mathbf{r'}$. Accordingly, the vector potential of a loop can be written
$$
\mathbf{A}(\mathbf{r})=\frac{\mu_{0}I}{4\pi} \left[\frac{1}{r} \int d\mathbf{l}' + \frac{1}{r^2} \int r'\cos \alpha\,d\mathbf{l}' +\frac{1}{r^3} \int (r')^2 \left( \frac{3}{2} \cos^2\alpha -\frac{1}{2} \right)\,d\mathbf{l}' +\dots\right]\,.
$$
> *Remark:* $\oint d\mathbf{l'}=0$ because there are no magnetic monopoles in nature!

In the absence of a monopole contribution, the dipole term is *usually* the dominant term! So we seek to simplify the dipole contribution, using the dot product, namely, 
$$
\mathbf{A}_{\text{dip}}(\mathbf{r})=\frac{\mu_{0}I}{4\pi r^2}\oint r'\cos\alpha \,d\mathbf{l}'=\frac{\mu_{0}I}{4\pi r^2}\oint (\mathbf{r'\cdot\hat{r}}) \,d\mathbf{l}'\,.
$$
But, we know
$$
\oint(\mathbf{\hat{r}}\cdot \mathbf{r'})\,d\mathbf{l}'=-\mathbf{\hat{r}}\times \int d\mathbf{a}'\,.
$$
Then,
$$
\mathbf{A}_{\text{dip}}(\mathbf{r})=\frac{\mu_{0}}{4\pi r^2} \frac{\mathbf{m}\times \mathbf{\hat{r}}}{r^2}\,,
$$
where $\mathbf{m}$ is the magnetic dipole moment given by
$$
\mathbf{m}=I\int d\mathbf{a}
$$
