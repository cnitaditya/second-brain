They initially used classical electromagnetic theory to explain why standing wave patterns can form inside a cavity

The, they used geometrical arguments to calculate the number of standing waves that can be formed inside a cavity for a given frequency range.

Lastly, they used equipartition theorem to find the average energy associated with each standing wave.



Why? temperature implies charged particles vibrating implies electromagnetic radiation.

consider a metal cube with side lengths $a$. the electric field is perpendicular to the electromagnetic radiation and is zero on the conductor (BC). this means these oscillations will have nodal points on the surface of the metal

First we deal with 1D cavity from $x=0$ to $x=a$. We can fit a bunch of waves in this case, we can fit $\frac{1}{2}\lambda$, $\lambda$, $\frac{3}{2}\lambda$, $\frac{5}{2}\lambda$, and so on. Namely, for any integer $n$, $\frac{n}{2}\lambda$ fits inside these boundary conditions. So, $a=\frac{n}{2}\lambda$.

there are an infinite set of standing waves in this case.

$$
a=n\left( \frac{\lambda}{2} \right)\quad\text{or}\quad n=\left( \frac{2a}{c} \right)f
$$


our objective is to calculate the total number of allowed standing waves for a given frequency interval. so we take a frequencies $\nu$ and $\nu+d\nu$ and evaluate the difference.

$$n=\left( \frac{2a}{c} \right)\nu$$
$$
n+dn=\left( \frac{2a}{c} \right)(\nu+d\nu)
$$
$$
dn=\left( \frac{2a}{c} \right)d\nu
$$
but if we look at the oscillation of the electric field, it could be oscillating in $y$ or $z$, it just needs to be perpendicular to $x$! Namely,

$$
dn=\left( \frac{4a}{c} \right)d\nu
$$
so there are this many possible waves in a given frequency interval!

so now we move to 3D. recall $k=2\pi/\lambda$ is the wave number

along the x, we have
$$
a=n_{x}\left( \frac{\lambda_{x}}{2} \right)\implies n_{x}=\frac{a}{\pi}\,k_{x}
$$
$$
dn_{x}=\left( \frac{4a}{c} \right)d\nu_{x}
$$
the same holds for $y$ and $z$. combining everything we obtain:
$$
{n_{x}}^2+{n_{y}}^2+{n_{z}}^2=\left( \frac{a}{\pi} \right)^2({k_{x}}^2+{k_{y}}^2+{k_{z}}^2)=\left( \frac{a}{\pi} \right)^2\,k^2
$$
$$
\sqrt{ {n_{x}}^2+{n_{y}}^2+{n_{z}}^2 }=\frac{2a}{c}\,\nu
$$
It is easy to think of this as a spherical shell associated to a particular frequency. so

$$
dr=\left( \frac{2a}{c} \right)d\nu
$$
$$
dV=4\pi r^2\,dr=32\pi\left( \frac{a}{c} \right)^3\,\nu^2\,d\nu
$$

