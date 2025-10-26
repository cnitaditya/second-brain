*Refrigerators* are [[Heat Engines]] operated in reverse! The job of such a device is to keep the grub cool, to do this, we must extract heat from a cold reservoir, and dump it into a hot reservoir.

![[Pasted image 20250609121535.png]]

In the above diagram, the heat sucked out is $Q_{c}$, the energy supplied from the outlet is $W$, and the heat dumped is $Q_{h}$. The *first law of thermodynamics* guarantees that
$$
\boxed{Q_{h}=W+Q_{c}\,.}
$$
In refrigerators, the benefit is the extracted heat $Q_{c}$ and it comes at a cost of $W$. To avoid confusion with heat engines, we define the cost to benefit ratio as the *coefficient of performance*. Namely,
$$
\boxed{\text{COP} \equiv \frac{Q_{c}}{W}\,.}
$$
As we did for heat engines, we want to find an upper bound on this efficiency. To do so, we want to first write the $\text{COP}$ in terms of $Q_{c}$ and $Q_{h}$:
$$
\text{COP}=\frac{Q_{c}}{W}=\frac{Q_{c}}{Q_{h}-Q_{c}}=\frac{1}{Q_{h}/Q_{c}-1}
$$
From here, we can invoke the *second law of thermodynamics* to guarantee, that the [[Entropy]] created during the dumping must be greater than or equal to that created during extraction.
$$
\Delta S_{h}\geq\Delta S_{c} \implies \frac{Q_{h}}{Q_{c}}\geq \frac{T_{h}}{T_{c}}
$$
Since, we are trying to find an upper bound on $\text{COP}$, it suffices to find a lower bound on $Q_{h}/Q_{c}-1$. We did just that! Therefore, a refrigerator's efficiency is capped at
$$
\boxed{\text{COP}\leq \frac{1}{T_{h}/T_{c}-1}=\frac{T_{c}}{T_{h}-T_{c}}\,.}
$$
The *ideal refrigerator* achieves this theoretical maximum in a method similar (in fact, just in reverse) to [[The Carnot Cycle]]!
- When *extracting* heat from the cold reservoir, our working substance must be colder than $T_{c}$; *isothermal expansion*.
- Then, we need to increase to a temperature hotter than $T_{h}$; *adiabatic compression*.
- When *dumping* heat to the hot reservoir, our working substance must be hotter than $T_{h}$; *isothermal compression*.
- Lastly, we need to drop back to a temperature slightly lower than $T_{c}$; *adiabatic expansion*!

