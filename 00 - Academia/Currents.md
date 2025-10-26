The current in a wire is the charge per unit time passing a given point. It is measured in coulombs-per-second, or amperes ($\mathrm{A}$).

![[Pasted image 20250329203735.png]]

A line charge $\lambda$ travelling down a wire at a speed $v$ constitutes a current $I=\lambda v$, because a segment of length $v\Delta t$ carrying charge $\lambda v\Delta t$, passes point $P$ in a time interval $\Delta t$. But current is actually a vector because the path of flow is dictated by the shape of the wire.

The magnetic force on a current carrying wire is:
$$
\mathbf{F}_{\text{mag}}=\int(\mathbf{v}\times \mathbf{B})dq=\int(\mathbf{I}\times \mathbf{B})dl
$$
$$
\boxed {\mathbf{F}_{\text{mag}}=\int I(d\mathbf{l}\times \mathbf{B})}
$$
> *Remark:* When thinking of line currents we don't need direction; it is tantamount to asking the velocity of a train, we already know the direction, all we need is the speed!

![[Pasted image 20250329210840.png]]

When charge flows over a surface, we describe it by the surface current density $\mathbf{K}$. Consider a "ribbon" of infinitesimal length width $dl_{\perp}$, running parallel to the flow. If the current in this ribbon is $d\mathbf{I}$, then
$$
\mathbf{K}=\frac{d\mathbf{I}}{dl_{\perp}}.
$$
So, $K$ is the current per unit width. In terms of (mobile) surface charge density the surface current density is
$$
\mathbf{K}=\sigma \mathbf{v}
$$
The magnetic force on the surface current is
$$
\boxed{\mathbf{F}_{\text{mag}}=\int(\mathbf{K}\times \mathbf{B})\,da}
$$

![[Pasted image 20250329212850.png]]

When the flow of of charge is distributed over a volume, we have a volume current density $\mathbf{J}$.

$$
\mathbf{J}\equiv \frac{d\mathbf{I}}{da_{\perp}}
$$
So $J$ is the current per unit area. If the (mobile) charge density is $\rho$ and the velocity is $\mathbf{v}$, then

$$
\mathbf{J}=\rho \mathbf{v},
$$
and the magnetic force on the volume current is
$$
\boxed{\mathbf{F}_{\text{mag}}=\int(\mathbf{J}\times \mathbf{B})\,d\tau}
$$

The total current crossing a surface $\mathcal S$ an be written as
$$I=\int_{\mathcal S}Jda_{\perp}=\int_{\mathcal S}\mathbf{J}\cdot d\mathbf{a}=\int_{\mathcal V}(\nabla \cdot \mathbf{J})\,d\tau.$$
But because $I=\frac{dq}{dt}$ and $q=\int_{\mathcal V}\rho\,d\tau$, we have
$$
\int_{\mathcal V}(\nabla \cdot \mathbf{J})\,d\tau=\int_{\mathcal V}\left(-\frac{ \partial \rho }{ \partial t }\right) \,d\tau
$$
$$
\boxed {\nabla \cdot \mathbf{J}=-\frac{ \partial \rho }{ \partial t }}
$$
> *Remark:* This is the precise mathematical statement of local charge conservation; it is called the continuity equation!