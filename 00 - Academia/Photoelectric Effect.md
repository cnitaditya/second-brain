> ***Photoelectric Effect:*** When a metal surface is illuminated with light, electrons can be emitted from the surface.

This phenomenon was discovered by Heinrich Hertz in $1887$ during his research into electromagnetic radiation. Below is a sample experimental arrangement for observing the photoelectric effect.

![[Pasted image 20250524164614.png]]

Light falling on a metal surface (the emitter) can release electrons, which travel to the collector. The experiment must be done in an evacuated tube, so that the electrons do not lose energy in collisions with air molecules. Among the experiment's measurable quantities are the *rate of electron emission* and the *maximum kinetic energy* of the photoelectrons.

> *Remark:* The electrons can be emitted with many different kinetic energies, depending on how tightly bound they are to the metal; however, this experiment concerns the least tightly bound electron, that is, the maximum kinetic energy.

The *rate of electron emission* can be measured as an electric current $i$ read by an ammeter. The *maximum kinetic energy* of the electrons can be measured by applying a negative potential to the collector that is just enough to repel the most energetic electrons.

So, if the potential difference between the emitter and the collector is $\Delta V$ (a negative quantity), the electron would gain a potential energy of $\Delta U=q\,\Delta V=-e\,\Delta V$ (a positive quantity) and would lose the same amount of kinetic energy. Thus, electrons leaving the emitter with a kinetic energy smaller than $\Delta U$ are pushed back toward the emitter.

When the magnitude of the potential difference is increased, at some point even the most energetic electrons do not have enough kinetic energy to reach the collector. This potential, is called the stopping potential $V_{s}$, that is, the potential at which the ammeter current drops to $0$. At this point the maximum kinetic energy $K_{\text{max}}$ of the electrons as they leave the emitter is equal to the kinetic energy lost by the electrons in "climbing" the potential:
$$
\boxed{K_{\text{max}}=e\,V_{s}}
$$
In the classical picture, the surface of the metal is illuminated by an electromagnetic wave of intensity $I$. The surface absorbs energy from the wave until the energy exceeds the binding energy of the electron, at which point the electron is released. The minimum quantity of energy needed to remove an electron is called the *work function* $\phi$ of the material.

## The Classical Theory of the Photoelectric Effect
What does the classical wave theory predict about the properties of the photoelectrons?

> ***The maximum kinetic energy of the electrons should be proportional to the intensity of the radiation.*** 

As the brightness of the light is source is increased more energy is delivered to the surface and the electrons should be released with greater kinetic energies. Equivalently, increasing the intensity of the light source increases the electric field and thereby the force on each electron.

> ***The photoelectric effect should occur for light of any frequency or wavelength.***

According to wave theory, as long as the light is intense enough to release electrons, the photoelectric effect should occur no matter what frequency or wavelength.

> ***The first electrons should be emitted in a time interval of the order of seconds after the radiation begins to strike the surface.***

In the wave theory, the energy of the wave is uniformly distributed over the wavefront. So, if the electron absorbs energy directly from the wave, the energy delivered to the photon is determined by how much radiation energy is incident on the surface area in which the electron is confined. Assuming this area is about the size of an atom, a rough calculation leads to an estimate emission time lag of $0.10 \, \mathrm{s}$.

## Experimental Results
The experimental characteristics of the photoelectric effect were well known by the year $1902$. How do the predictions of the classical theory compare with the experimental results?

> ***For a fixed frequency, the maximum kinetic energy of the photoelectrons is independent of the intensity of the light source.***

Doubling the intensity of the light leaves the stopping potential unchanged, indicating no change in $K_{\text{max}}$. It instead increases the current $i$ read by the ammeter, which means more electrons are being pushed out. Namely, $K_{\text{max}}$ remains the same, but the total number of electrons that get ejected increase.

![[Pasted image 20250524190827.png]]

> ***The photoelectric does not occur at all if the frequency is below a certain value.***

This value, which is characteristic of the kind of metal surface used in the experiment is labelled the cut-off frequency $f_{c}$. Above $f_{c}$, any light source, no matter how strong will cause the emission of photoelectrons. Below $f_{c}$, no light source, no matter how strong, will cause the emission of photoelectrons.

> ***The first photoelectrons are emitted within a nanosecond after the light source is turned on.***

The wave theory predicts a measurable time delay, so this result also disagrees with the wave theory.

These three experimental results suggest the complete failure of the wave theory to account for the photoelectric effect!

## The Quantum Theory of the Photoelectric Effect
A successful theory of the photoelectric effect was developed in $1905$ by Albert Einstein. Five years earlier, in $1900$, the German physicist Max Plank had developed a theory to explain the wavelength distribution of light emitted by hot, glowing objects. Based partly on Planck's ideas, Einstein proposed that the energy of electromagnetic radiation is concentrated in *quanta*. The energy of a photon associated with an electromagnetic wave of frequency $f$ is
$$
\boxed{E=hf=\frac{hc}{\lambda}\,.}
$$
We often speak of photons as if they were particles, and as concentrated bundles of energy they have particle-like properties. Like electromagnetic waves, photons travel at the speed of light so they must obey the relativistic relationship $E=pc$. Combining the two results, we obtain
$$
\boxed{p=\frac{h}{\lambda}\,.}
$$
Because a photon travels at the speed of light, it must have zero mass. Otherwise its energy and momentum would be infinite. Similarly, a photon's rest energy must also be zero.

In Einstein's interpretation, the ejection is because of an encounter with a *single* photon. The entire energy of a photon is delivered instantaneously to a *single photoelectron*. Therefore, if $hf>\phi$, then a photoelectron is emitted. This explanation thus accounts for two of the failures of the wave theory: the existence of $f_{c}$ and the lack of any measurable time delay.

If the photon instantaneously imparts its energy to a electron, then the photoelectron's kinetic energy is
$$
\boxed{K_{\text{max}}=hf-\phi\,.}
$$
The intensity of the light source does not appear in this expression, thus this quantum theory of lights aligns well with the photoelectric effect. A photon that supplies an energy equal to $\phi$ corresponds to the light at the cut-off frequency and cut-off wavelength, so
$$
\boxed{f_{c}=\frac{c}{\lambda_{c}}=\frac{\phi}{h}\,.}
$$



