*Far* away from a localised charge distribution, the potential approximates to that of a point charge. But when the $Q$ is $0$, we look for a better  approximation than $0$! 

> *Note:* The potential of a point charges fall as $\frac{1}{r}$, dipoles fall as $\frac{1}{r^2}$, quadrupoles fall as $\frac{1}{r^3}$, and so on.

![[Pasted image 20250314100111.png]]

Using the Cosine law, we can rewrite the separation distance $d^2=r^2+(r')^2-2rr'\cos\alpha$; where $\alpha$ is the angle between $\mathbf{r}$ and $\mathbf{r'}$. Then using binomial expansion:
$$
{d}={r\left( 1+\left( \frac{r'}{r} \right)^2-2\left(\frac{r'}{r}\right)\cos\alpha \right)^{1/2}}
$$
$$
\frac{1}{d}=\frac{1}{r}\left( 1-\frac{1}{2}\epsilon+\frac{3}{8}\epsilon^2 -\frac{5}{16}\epsilon^3+\dots\right)
$$
Where $\epsilon=\left( \frac{r'}{r} \right)\left(\frac{r'}{r}-2\cos\alpha\right)$. Therefore, we conclude that the potential a large distance away is:
$$
V(\mathbf{r})=\frac{1}{4\pi\epsilon_{0}} \left[\frac{1}{r} \int \rho(\mathbf{r}')\,d\tau' + \frac{1}{r^2} \int r'\cos \alpha\,\rho(\mathbf{r}')\,d\tau' +\frac{1}{r^3} \int (r')^2 \left( \frac{3}{2} \cos^2\alpha -\frac{1}{2} \right)\rho(\mathbf{r}')\,d\tau' +\dots\right]
$$

> *Note:* If you are interested in the potential along the $z'$ axis (or if you orient your $\mathbf{r}'$ coordinates such that the $z'$ axis lies along $\mathbf{r}$), then $\alpha$ is the usual polar angle $\theta'$!

This is the *multipole expansion* of $V$ in powers of $\frac{1}{r}$. The first term is the monopole contribution, the second is the dipole, the third is the quadrupole, and so on. The equation is exact, but it is *useful* primarily as an approximation scheme.

Ordinarily the multipole expansion is dominated by the monopole term. However, if the total charge is $0$, then the monopole vanishes. The dominant term is then the dipole term, unless it vanishes too!

We usually represent the dipole term in the potential in a neater way using what is called the dipole moment!
$$
V_{\text{dip}}(\mathbf{r})=\frac{1}{4\pi\epsilon_{0}} \frac{\mathbf{p}\cdot \mathbf{\hat{r}}}{r^2}
$$
Where $\mathbf{p}=\int \mathbf{r}'\,\rho(\mathbf{r'})\,d\tau'$ is called the dipole moment. For a collection of point charges $\mathbf{p}=\sum_{i=1}^n q_{i}\mathbf{r}_{i}'$.

> *Remark:* If the total charge is $0$, then the dipole moment is independent of the choice of the origin!
