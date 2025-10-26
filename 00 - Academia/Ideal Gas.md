$$
\boxed{PV=nRT=NkT}
$$
Many of the properties of a low-density gas can be summarized in the famous ***ideal gas law***. The constant $R$ in the ideal gas law has the empirical value (in SI units)
$$
R=8.31\,\mathrm{\frac{J}{mol\cdot K}}\,.
$$
A ***mole*** of molecules is Avogadro's number of them,
$$
N_{A}=6.02\times 10^{23}\,.
$$
This is another "unit" that's more useful in chemistry than in physics. More often we will want to simply discuss the number of *molecules*, denoted by $N$:
$$
N=n\times N_{A}\,.
$$
If you plug $N/N_{A}$ for $n$ in the ideal gas law, then group together $R/N_{A}$ and call it a new constant $k$, you get
$$
PV=NkT\,.
$$
This is the form of the ideal gas law that we'll usually use. The constant $k$ is called ***Boltzmann's constant***, and is tiny when expressed in SI units:
$$
k=\frac{R}{N_{A}}=1.381 \times 10^{-23}\, \mathrm{\frac{J}{K}}\,.
$$
## Microscopic Model of an Ideal Gas
It was claimed that thermal equilibrium arises through the exchange of energy; *but how, exactly, is temperature related to energy?* The answer to this question is not simple in general, but it is simple for an ideal gas.

![[Pasted image 20250511201620.png]]

Imagine a cylinder containing just *one* gas molecule, as shown above. At the moment, the molecule has a velocity vector $\mathbf{v}$, with a horizontal component $v_{x}$. All collisions in this model will be assumed to be elastic and the piston's surface assumed to be smooth.

I want to know how the *temperature* of a gas is related to the *kinetic energy* of the molecules it contains. To do so, we will relate the pressure of the simplified gas molecule to the kinetic energy, and then invoke the ideal gas law to relate pressure to temperature.

So, what is the pressure of exerted on the piston by the molecule?
$$
\overline{P}=\frac{\overline{F}_{x\text{, on piston}}}{A}=-\frac{\overline{F}_{x\text{, on molecule}}}{A}=- \frac{m\overline{ \left(\frac{\Delta v_{x}}{\Delta t}\right) }}{A}\,.
$$
However, we want to isolate only the accelerations caused by the piston, not those caused by the wall on the opposite side. The best way to accomplish this is to take $\Delta t$ to be the exactly the time it takes for the molecule to undergo one round-trip from the left to the right and back again:
$$
\Delta t=\frac{2L}{v_{x}}\,.
$$
During this time interval, the molecule undergoes exactly one collision with the piston. In this elastic collision the piston remains stationary, so the [[Conservation of Linear Momentum]] guarantees:
$$
\Delta v_{x}=(-v_{x})-(v_{x})=-2v_{x}\,.
$$
Putting these expressions into our equation for the average pressure yields:
$$
\overline{P}=-\frac{m}{A}\frac{-2v_{x}}{(2L/v_{x})}=\frac{mv_{x}^2}{V}\,.
$$
> *Remark:* It's interesting to reason about why there are *two* factors of $v_{x}$. The first one came from $\Delta v_{x}$: If the molecule moves faster, each collision is more violent and exerts more pressure. The other one came from $\Delta t$: If the molecule moves faster, collision occur more frequently!

Now imagine that the cylinder contains $N$ identical molecules, with random positions and directions of motion. Also, pretend they don't interact with one another. Consequently, the average pressure is now given by a sum of terms:
$$
\overline{P}=\frac{mv_{1x}^2}{V}+\frac{mv_{2x}^2}{V}+\frac{mv_{3x}^2}{V}+\dots\,.
$$
If the number of molecule is large, the collisions will be so frequent that the pressure is essentially continuous, and we can forget the overbar on $P$. On the other hand, the sum of $v^2_{x}$ for all $N$ molecules is just $N\bar{v^2_{x}}$. Consequently, we can invoke the ideal gas law by substituting $PV=NkT$
$$
kT=m\overline{v^2_{x}}\quad\text{or}\quad \overline{\frac{1}{2}mv^2_{x}}=\frac{1}{2}kT\,.
$$
Since the same equation holds for $y$ and $z$, the average translational kinetic energy is then:
$$
\boxed{\overline{K}_{\text{trans}}=\frac{1}{2}m(\overline{v^2_{x}+v^2_{y}+v^2_{z}})=\frac{3}{2}kT\,.}
$$
> ***Conclusion:*** The average translational kinetic energy of a gas is given by a simple constant times the temperature.

> *Remark:* This result gives us a nice interpretation of the Boltzmann's constant, $k$ is essentially a *conversion factor* between temperature and molecular energy!

Since molecular energies are tiny, the Joule is an inconvenient unit for them. Instead, we often use the *electron-volt*, which is the kinetic energy of an electron that has been accelerated through a voltage difference of one Volt: $1\,\mathrm{eV}=1.6\times10^{-19}\,\mathrm{J}$. Consequently, Boltzmann's constant is $k=8.62 \times 10^{-5}\,\mathrm{\frac{eV}{K}}$. 

If you want to know the average speed of the molecules in a gas, you can *almost* get it:
$$
\overline{v^2}=\frac{3kT}{m}\,,
$$
however, solving this equation gets you $v_{\text{rms}}$ not $\overline{v}$! But, as we will show later on $v_{\text{rms}}$ is a fine estimate of the average speed.
$$
\boxed{v_{\text{rms}}\equiv \sqrt{ \overline {v^2} }=\sqrt{ \frac{3kT}{m} }}
$$
Giving all the simplifying assumptions made, *when does the linear proportionality between temperature and average translational kinetic energy break down?* It seems to break down if molecules exert forces on one another, if the collision are inelastic, or if the ideal gas law itself fails! 

Brief interactions between molecules won't change their average velocity. So, the only serious problem is when the gas becomes dense compared to the volume of its container. Remarkably, in this case, the ideal gas law breaks down in such a way as to precisely preserve the established relationship!