So far we have seen that matter has both particulate and wave nature. That is, a localised object and a spread out disturbance. 

In quantum mechanics, we want to use de Broglie waves to describe particles. In particular, the wave's amplitude will tell us something about the particle's location.

To extract information from the de Broglie wavelength, we model the particle as a *localised disturbance*. Namely, a *wave packet*. The wave packet is not a new concept, in fact, classical waves can also be represented as wave packets. 

The key process of building a wave packet involves *adding together waves of different wavelength*. We represent our waves as $A\,\cos kx$, where $k=2\pi/\lambda$ is the wave number and $A$ is the amplitude. Summing different waves results in constructive and destructive interference at some locations, however, the patterns repeat endlessly from $-\infty$ to $+\infty$, so any finite combination of waves can not represent a localised disturbance.

![[Pasted image 20250607222909.png]]

Although the pattern repeats, the regions of large amplitudes do show how adding more waves of a greater range of wavelengths helps restrict the size of the wave packet.

> *Remark:* This is consistent with the inverse relationship between $\Delta x$ and $\Delta \lambda$; the more we try and confine the wave the less we know of its wavelength.

A plane wave is a wave such that the physical quantities of the wave remains constant over any plane perpendicular to the direction of the wave travel. A simple plane wave solution has the form
$$
\psi(x,t)=Ae^{i(kx-\omega t)}
$$

By superposing a bunch of plane waves, we can construct our wave packet. We can think of this process as *modulating* the shape of our wave packet. To construct a wave packet with finite width, we must make the amplitude a function of $x$ that falls to $0$ and $x \to \pm \infty$. To do so, we not that Schrodinger's equation permits any *linear combination* of plane waves. Therefore, the most general solution takes the form:
$$
\psi(x,t)=\frac{1}{\sqrt{ 2\pi }} \int_{-\infty}^{+\infty} {\phi(k) e^{i(kx-\omega t)}\,dk}\,.
$$
> *Remark:* The $1/\sqrt{ 2\pi }$ factor is necessary for normalisation, however, we 
## Motion of a Wave Packet
For any individual wave, the wave speed is $v=f\lambda$, in terms of the wave number,
$$
\boxed{v_{p}=\frac{\omega}{k}}
$$
This quantity is sometimes called the *phase velocity* and represents the speed of one particular phase or component of the wave packet in a non dispersive medium.

> *Remark:* In a dispersive medium, the angular frequency $\omega$ is a function of the wavenumber $k$!

The *group velocity* represents the speed of the envelope. In other words, it represents the speed of the modulating function.
$$
\boxed{v_{g}=\frac{d\omega}{dk}}
$$
Note that the group velocity and the phase velocity are not necessarily equal, the following animation emphasises this statement.






## Uncertainty Relationships
Such waves, however, have uncertainty relationships associated with them. Suppose we measured the length of a localised disturbance, $\Delta x$, and say that $\Delta x \approx\lambda$.

![[Pasted image 20250607115940.png]]

Our measurement of $\lambda$ is subject to a small uncertainty, which can be modelled as a fraction of the actual wavelength, $\Delta \lambda \sim\epsilon\lambda$. Consequently, the wavelength uncertainty is 
$$
\boxed{\Delta x\,\Delta \lambda \sim \epsilon\lambda^2\,.}
$$
Making a larger wave packet doesn't help. Suppose we measure $\Delta x\approx N\lambda$ and our measurement still carries a small uncertainty $\epsilon\lambda$ thus the uncertainty in one wavelength becomes $\Delta\lambda\sim \epsilon\lambda/N$. Consequently, the uncertainty in the wavelength is
$$
\Delta x\,\Delta\lambda\sim\epsilon\lambda^2\,.
$$
We can also try a different approach by measuring the *period* rather than the wavelength. Suppose we have a timing device that measures the period of a wave.

![[Pasted image 20250607123239.png]]

Our stopwatch measures time $\Delta t$ for the period $T$, that is, $\Delta t\approx T$. The uncertainty of the period can be represented as a fraction of the actual period, $\Delta T\sim\epsilon T$. Consequently, the period's uncertainty is $\Delta t\Delta T$, namely,
$$
\boxed{\Delta t\,\Delta T\sim\epsilon T^2\,.}
$$
It will turn out to be more useful if we cast the above relationship in terms of the wave packet's *frequency*. Given that the period $T$ and frequency $f$ are related by $f=1/T$, the following differential relationship between the two holds
$$
df=-\frac{1}{T^2}\,dT\,.
$$
Then, we can convert the infinitesimal differentials to finite intervals, and ignore the minus sign because we are interested in only the uncertainty's magnitude, namely,
$$
\Delta f=\frac{1}{T^2}\,\Delta T\,.
$$
Hence, the uncertainty in the frequency measurement is
$$
\boxed{\Delta t\,\Delta f\sim \epsilon\,.}
$$




