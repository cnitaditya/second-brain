In most introductory physics courses, when studying the motion of projectiles, air resistance is ignored. In many problems this is an excellent approximation; in others, not so much. The goal of this section is to quantify its importance and hopefully see when we should or shouldn't account for it.

Let us begin by surveying some basic properties of the resistive force. The most obvious fact about air resistance is that it is proportional to the speed, $v$, of the object concerned. Additionally, in many cases, it opposes the direction of motion. The situation is summed up by the below equation.
$$
\mathbf{f}=-f(v)\,\hat{\mathbf{v}}
$$
The function $f(v)$ that gives the magnitude of the air resistance varies with $v$ in a complicated way, especially as the object's speed approaches the speed of sound. However, at lower speeds it is often a good approximation to write
$$
f(v)=bv+cv^2=f_{\text{lin}} +f_{\text{quad}}\,.
$$
The [[Linear Drag]] term, $f_{\text{lin}}$, arises from the viscous drag of the medium and is generally proportional to the *viscosity* of the medium and the linear size of the projectile.

The [[Quadratic Drag]] term, $f_{\text{quad}}$, arises from the projectile's having to accelerate the mass of air with which it is continually colliding. It is proportional to the density of the medium and the cross sectional area of the projectile.

For a spherical projectile, the coefficients $b$ and $c$ have the form $$b=\beta D\quad\text{and}\quad c=\gamma D^2$$ where $D$ denotes the diameter of the sphere and the coefficients $\beta$ and $\gamma$ depend on the nature of the medium. For a spherical projectile in $\mathrm{STP}$, they have the approximate values $$\beta=1.6\times 10^{-4}\,\mathrm{\frac{N\,s}{m^2}}\,,$$ $$\gamma=0.25\,\mathrm{\frac{N\,s^2}{m^4}}\,.$$
It often happens that we can neglect one of the terms compared to the other and this simplifies the task of solving Newton's second law ([[Newton's Laws of Motion]]). To do so, we compare the sizes of the two terms.
$$
\frac{f_{\text{quad}}}{f_{\text{lin}}}
$$
> [!example]
> - A baseball of diameter $D=7\,\mathrm{cm}$ traveling at $v=5\,\mathrm{m/s}$ has $$\frac{f_{\text{quad}}}{f_{\text{lin}}}= \frac{\gamma}{\beta}Dv\approx 600\,.$$ Notice that if the ball was bigger or travelled faster, the ratio would grow. Hence, we can safely neglect the linear term and say $\mathbf{f}=-cv^2\,\hat{\mathbf{v}}$.
> - For a drop of rain $(D=1\,\mathrm{mm}, \,v=0.6\,\mathrm{m/s})$, the numbers give $$\frac{f_{\text{quad}}}{f_{\text{lin}}} \approx 1\,.$$ So for this raindrop the two terms are comparable and neither can be neglected. 

