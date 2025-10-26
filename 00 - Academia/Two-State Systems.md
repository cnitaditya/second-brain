The general principle of counting guarantees that flipping a coin 3 times yields $8$ possible permutations. Each of these outcomes is called a *microstate*. In general, to specify the microstate of a system we must specify the state of each individual particle.

If we specify the state more generally, as in how many heads or tails there are, we call it a *macrostate*. This is familiar to us as combinations, where the order of the outcome does not matter.

Of course if you know the microstate, you know the macrostate; but the reverse is not true. The number of microstates corresponding to a given macrostate is called the *multiplicity* of that macrostate.

Consequently, the *probability* of a given macrostate can be written
$$
P(n\text{ heads})=\frac{\Omega(n)}{\Omega(\text{all})}\,.
$$
From [[Combinatorics]], we can state the number of ways to choose $n$ objects from $N$ ($N$ choose $n$) is:
$$
\Omega(N,n)={N\choose n}=\frac{N!}{n!\,(N-n)!}\,.
$$
### The Two State Paramagnet
All materials respond in some way to an external magnetic field. A paramagnet is a material in which the constituent particles act like tiny compass needles that tend to align *parallel* to any externally applied magnetic field.

Each particle has associated with it its own dipole moment. For any such microscopic dipole, quantum mechanics allows it to either point *parallel* or *antiparallel* to the external field. We then have a *two-state paramagnet*.

Let's define $N_\uparrow$ to be the number of elementary dipoles that point up, and $N_{\downarrow}$ to be those that point down. The total number of dipoles is then $N=N_{\uparrow}+N_{\downarrow}\,$, and we'll consider this number to be fixed. This system has one macrostate for each possible value of $N_{\uparrow}\,$, from $0$ to $N$. The multiplicity of a given macrostate is given by
$$
\Omega(N_{\uparrow})={N \choose N_{\uparrow}}=\frac{N!}{N_{\uparrow\,}!\,(N-N_{\uparrow\,}!)}=\frac{N!}{N_{\uparrow\,}!\,N_{\downarrow\,}!}\,.
$$
The total energy of the system (neglecting interactions *between* dipoles) is determined by the total numbers of up and down dipoles, so specifying which macrostate this system is in is the same as specifying its total energy.