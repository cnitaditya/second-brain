$$
W=\int_{\mathbf{a}}^\mathbf{b}{\mathbf{F} \cdot d\mathbf{l}}=-Q\int_{\mathbf{a}}^\mathbf{b}{\mathbf{E} \cdot d\mathbf{l}}=Q[V(\mathbf{b})-V(\mathbf{a})]
$$

> [!note]
> **Note:** If the sign bothers you, think about lifting a brick: gravity exerts a force $mg$ *downward*, but *you* exert a force *upward*, so you are doing work against the field!

The electrostatic force is conservative because $\mathbf{E}$ is conservative ([[Conservative Vector Fields]]). This means that these [[Work Integrals]] are path independent!

If the reference point is at infinity then the work done simplifies to $W=QV(\mathbf{r})$. In this case $W$ represents the work required to create the system!

This raises the question: *What is the work required to assemble a collection of point charges?* Bringing in the first charge requires no work because you are not working against anything. The second charge has to work against the field of the first, and the third against the field of both. Therefore, assembling a collection of $n$ charges simplifies to:
$$
W=\frac{1}{4\pi\epsilon_{0}}\sum_{i=1}^n\sum_{j>i}^{n}{\frac{q_{i}q_{j}}{d_{ij}}}
$$
Notice no double counting happens because of the $j>i$ restriction! A nicer expression is obtained from double counting and dividing the entire expression by two!
$$
W=\frac{1}{8\pi\epsilon_{0}}\sum_{i=1}^n\sum_{j\not=i}^{n}{\frac{q_{i}q_{j}}{d_{ij}}}
=\frac{1}{2}\sum_{i=1}^nq_{i}V(\mathbf{r}_{i})
$$
> [!remark]
> **Remark:** Because electrostatic energy is *quadratic* in the fields, it does not obey the superposition principle unlike [[Electric Potential]]!

Much like in the discrete setting, continuous charge distributions have energy equivalent to:
$$
W=\frac{1}{2} \int \rho V\,d\tau=\frac{\epsilon_{0}}{2} \int_{\text{all space}} E^2 \, d\tau
$$
> [!note]
> **Note:** The integral equation accounts for the energy required to make the point charges as well. So, in any discrete setting resort to the summation formula!