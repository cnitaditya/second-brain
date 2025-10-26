Constant pressure processes are very common in both nature and the laboratory. Keeping track of the compression and expansion work during such processes is cumbersome, it is for this reason we introduce a quantity called *enthalpy*.
$$
H \equiv U+PV
$$
To demonstrate the need for enthalpy, consider heating one mole of an ideal gas at a *constant pressure* (freely moving piston), from some arbitrary temperature to another. 

![[29664.jpg]]

Let's say we are tasked to compute the heat added into the system given the system's temperature and volume at both the initial and final stages.

Ordinarily, we would start with *the first law of thermodynamics*, $Q=\Delta U-W$. From here we would then compute both $\Delta U$ and $W$ separately, and then find $Q$.

Now let's consider the simpler task of finding $Q$ directly from the change in enthalpy $\Delta H$. For a constant pressure process, the change in enthalpy can be derived as follows:
$$
\Delta H=\Delta(U+PV)=\Delta U+P\Delta V=Q+W+P\Delta V=Q-\cancel{P\Delta V}+\cancel{P\Delta} V=Q \,.
$$
So, if we know the change in enthalpy, we automatically know $Q$! This greatly simplifies our calculations, *especially*, for more complex and difficult constant pressure processes!

We now understand the *need* for enthalpy, but we still don't know how to *find* enthalpy. In the case of $Q=\Delta U-W$, we could find $\Delta U$ using the [[Equipartition Theorem]] and the (quasistatic) [[Compression Work]] as $W=-P\Delta V$.

Although this is circular reasoning, the way we find enthalpy is simply by measuring how much heat was added in a quasistatic process at constant pressure. That is, the change in enthalpy per kelvin is the same as constant pressure heat capacity!
$$
C_{P}=\left( \frac{ \partial H }{ \partial T }  \right)_{P}
$$
Actually, enthalpy is not meant to *discover* new information, rather it *packages* existing information in a *path independent* manner. Since $H$ is made entirely of *state variables* and carries *no path dependence*, $H$ is also a state variable! In fact, $H$ is one of the *four thermodynamic potentials*! 




