> ***Thermal Radiation:*** The electromagnetic radiation emitted by all objects because of their temperature.

At room temperature the thermal radiation is mostly in the infrared region of the spectrum, where are eyes are not sensitive. As we heat objects to higher temperatures, they may emit visible light.

Experiments were designed to measure the intensity of the radiation emitted by the object (at a fixed temperature) as a function of wavelength. The below figure shows a typical set of experimental results when the object is at a temperature $T_{1}=1000\,\mathrm{K}$ and $T_{2}=1250$.

![[Pasted image 20250524195302.png]]

If we repeat the measurement for many different temperatures, we obtain systematic results for the radiation intensity that reveal two important characteristics:

> ***The total intensity over all wavelengths increases as temperature is increased.***

That is, the area under the curve increases with temperature. This is not surprising as we know that glowing object glows brighter when hotter. From careful measurement, we find that the total intensity increases with the fourth power of temperature.
$$
I=\sigma\, T^4
$$
The proportionality constant is $\sigma$, the *Stefan-Boltzmann constant*.

> The wavelength $\lambda_{\text{max}}$ at which the emitted intensity reaches its maximum decreases as temperature increases.

Thus, they are inversely proportional. Experimentally, the relationship is as follows:
$$
\lambda_{\text{max}}\,T=b=2.8978\times 10^{-3} \,\mathrm{m\, K}\,.
$$
This result is labelled *Wien's displacement law*, where the term displacement refers to the shift of the peak. This law is also consistent with our experience, heated objects start to glow red, then yellow, and then blue!

The theoretical analysis of thermal radiation from an arbitrary object is extremely complicated. To simplify our analysis, we consider a special type of object called a *blackbody*, which absorbs all incident radiation and reflects none. To simplify further, we consider a special type of black body: a small hole in a hollow metal box whose walls which are in thermal equilibrium at temperature $T$. *It is the hole, and not the box itself that is the blackbody*.

Therefore, incident radiation on the blackbody (the hole), gets lost in the box and has negligible chance of re-emerging; thus no reflections occur from the blackbody. The radiation that emerges from the whole is just a sample of the radiation inside the box, so understanding the nature of the internal radiation allows us to understand the radiation of that leaves the hole.

Let's consider the radiation inside the box. It has an energy density per unit wavelength interval $u(\lambda)$. That is, if we could look into the interior of the box and measure the energy density of electromagnetic radiation with wavelengths between $\lambda+d\lambda$ in a small volume element, the result would be $u(\lambda)\,d\lambda$.