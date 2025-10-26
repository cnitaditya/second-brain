A *heat engine* is any device that absorbs heat and converts *part* of that energy into work. Only *part* of the energy absorbed as heat can be converted to work because [[Entropy]] is created as heat flows in. To get rid of the entropy, every heat engine must dump the waste heat into its environment. Consequently, the work produced by the engine is the difference between the heat absorbed and expelled.
$$
\boxed{W=Q_{h}-{Q_{c}}}
$$
![[Pasted image 20250606112441.png]]

We can model engines using the above simplified diagram. The heat absorbed by the engine comes from the hot reservoir and the waste is dumped into the cold reservoir. The temperature of these reservoirs, $T_{h}$ and $T_{c}\,$, are assumed to be fixed. We will use the symbols $Q_{h}$ and $Q_{c}$ to represent the heat absorbed and expelled in some given time period.

The work $W$ produced by a heat engine comes at the cost of the heat absorbed $Q_{h}\,$, so we define the *efficiency* of the engine as
$$
\boxed{e \equiv \frac{W}{Q_{h}}\,.}
$$
Given the reservoir temperatures, $T_{h}$ and $T_{c}\,$, what is the *maximum possible efficiency* of a heat engine? To answer this question, it is convenient to cast efficiency solely in terms of the heat absorbed and expelled. Namely,
$$
e=\frac{W}{Q_{h}}= \frac{Q_{h}-Q_{c}}{Q_{h}}=1- \frac{Q_{c}}{Q_{h}}\,.
$$
At this point, we can invoke the *second-law of thermodynamics*. Namely, the total entropy of the engine plus its surroundings must either increase or stay the same. That is, the entropy expelled to the cold reservoir must be greater than or equal to the entropy extracted from the hot reservoir,
$$
\Delta S_{c}\geq\Delta S_{h}\iff \frac{T_{h}}{T_{c}}\geq \frac{Q_{h}}{Q_{c}}\,.
$$
Therefore, the efficiency of an engine is bounded above, namely,
$$
\boxed{e\leq 1-\frac{T_{h}}{T_{c}}\,.}
$$
> *Remark:* The famous theoretical engine that does achieve the maximum possible efficiency uses [[The Carnot Cycle]].


