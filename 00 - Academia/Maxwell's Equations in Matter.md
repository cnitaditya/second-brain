We have learned, from the static case, that a [[Polarisation]] $\mathbf{P}$ produces a bound charge density
$$
\rho_{b}=-\nabla \cdot \mathbf{P}\,.
$$
Likewise, a [[Magnetisation]] $\mathbf{M}$ generates a bound current
$$
\mathbf{J}_{b}=\mathbf{\nabla \times M}\,.
$$
There's just one new feature to consider in the *non*-static case: Any change in polarisation involves a flow of bound charge (call it $\mathbf{J}_{p}$), which must be included in the total current. For suppose we examine a tiny chunk of polarised material, it introduces a charge density $\sigma_{b}=P$ at one end and the $-\sigma_{b}$ at the other.

![[Pasted image 20250422123942.png]]

If $P$ now increases, the charge on each increases accordingly, giving a net current
$$
dI=\frac{ \partial \sigma_{b} }{ \partial t }da_\perp=\frac{ \partial P }{ \partial t }da_\perp\,.
$$
The current density is therefore
$$
\mathbf{J}_{p}=\frac{ \partial \mathbf{P} }{ \partial t } 
$$
This *polarisation current* has nothing to with the bound current $\mathbf{J}_{b}$! $\mathbf{J}_{b}$ is associated with the *magnetisation* of the material involving the spin and orbital motion of the electrons, whereas $\mathbf{J}_{p}$ is the result of the linear motion of charge when the electric polarisation changes.

Intuitively, if $\mathbf{P}$ points to the right and is increasing, then each plus charge moves to the right and each minus charge moves to the left; the cumulative effect is the polarisation current $\mathbf{J}_{p}$.

However, we ought to check that the *polarisation current* is consistent with the continuity equation:
$$
\nabla \cdot \mathbf{J}_{b}=\frac{ \partial  }{ \partial t } \,(\nabla \cdot \mathbf{P})=-\frac{ \partial \rho_{b} }{ \partial t }\,.
$$
Hence, the continuity equation remains satisfied! In view of all this, the total charge density is now:
$$
\rho=\rho_{f}+\rho_{b}=\rho_{f}-\nabla \cdot \mathbf{P}\,,
$$
likewise, the total current density is now:
$$
\mathbf{J}=\mathbf{J}_{f}+\mathbf{J}_{b}+\mathbf{J}_{p}=\mathbf{J}_{f}+\nabla \times \mathbf{M}+\frac{ \partial \mathbf{P} }{ \partial t } \,.
$$
[[Gauss's Law]] can now be written as:
$$
\nabla \cdot \mathbf{E}=\frac{\rho_{f}-\nabla \cdot \mathbf{P}}{\epsilon_{0}}\,,
$$
or
$$
\nabla \cdot \mathbf{D}=\rho_{f}\,.
$$
Additionally, the corrected [[Ampere's Law]] becomes:
$$
\nabla \times \mathbf{B}=\mu_{0}\left(\mathbf{J}_{f}+\nabla \times \mathbf{M}+\frac{ \partial \mathbf{P} }{ \partial t } \right)+\mu_{0}\epsilon_{0}\frac{ \partial \mathbf{E} }{ \partial t } 
$$
or
$$
\nabla \times \mathbf{H}=\mathbf{J}_{f}+\frac{ \partial \mathbf{D} }{ \partial t }  
$$
In view of these changes, [[Maxwell's Equations]] in matter take the form:
$$
\begin{cases}
\nabla \cdot \mathbf{D}=\rho_{f}\\
\mathbf{\nabla \times E}=-\frac{ \partial \mathbf{B} }{ \partial t }\\
\mathbf{\nabla \cdot B}=0\\
\nabla \times \mathbf{H}=\mathbf{J}_{f}+\frac{ \partial \mathbf{D} }{ \partial t }
\end{cases}
$$