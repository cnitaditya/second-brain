Electrodynamics before Maxwell looked like the following:
$$
\begin{cases}
\mathbf{\nabla \cdot E}=\frac{\rho}{\epsilon_{0}}\\
\mathbf{\nabla \times E}=-\frac{ \partial \mathbf{B} }{ \partial t }\\
\mathbf{\nabla \cdot B}=0\\
\mathbf{\nabla \times B}=\mu_{0}\mathbf{J}
\end{cases}
$$
These equations represent the state of electromagnetic theory in the mid-nineteenth century, when Maxwell began his work. Now, it happens that there is a fatal inconsistency in these formulas. It has to with the old rule that the divergence of a curl is $0$.
$$
\mathbf{\nabla} \cdot{(\nabla \times \mathbf{B})}=\mu_{0}\,(\mathbf{\nabla \cdot J})
$$
The left hand side is $0$, but for *non-steady* currents, $\mathbf{\nabla \cdot J}\neq0$. Therefore, beyond magnetostatics, this set of equations does not describe the physics! In particular, [[Ampere's Law]] fails for non-stead currents!

> *Remark:* We had no right to *expect* Ampere's law to hold for non steady currents, after all, it was derived from the [[Biot-Savart Law]]!

What Maxwell did was fix this inconsistency, he forced the other side to zero through the *continuity equation*!

$$
\mathbf{\nabla \cdot J}=-\frac{ \partial \rho }{ \partial t }=\nabla \cdot\left(-\epsilon_{0}\frac{ \partial \mathbf{E} }{ \partial t }  \right)
$$
If we were to combine the $\epsilon_{0} (\partial \mathbf{E} /{ \partial t })$ with $\mathbf{J}$, in Ampere's law, it kill of the extra divergence! Namely,
$$
\boxed{\mathbf{\nabla \times B}=\mu_{0}\mathbf{J}+\mu_{0}\epsilon_{0}\frac{ \partial \mathbf{E} }{ \partial t }\,.}
$$
> *Remark:* Maxwell himself had other reasons for wanting to add this quantity to Ampere's Law. To him, the rescue of the continuity equation was a happy dividend rather than a primary motive. Maxwell's original argument was based on a now-discredited model of the ether.

Apart from curing the defect in Ampere's law, Maxwell's term had a certain theoretical convenience and aesthetic consistency: Just as a changing magnetic field induces an electric field,
$$
\boxed{\textbf{A changing electric field induces a magnetic field.}}
$$
Maxwell labelled his extra term the *displacement current:*
$$
\mathbf{J}_{d}=\epsilon_{0}\frac{ \partial \mathbf{E} }{ \partial t }\,. 
$$
> *Remark:* It is a misleading name since it has nothing to do with current, except that it adds to $\mathbf{J}$ in Ampere's law.

So finally, Maxwell's equation take the correct form:

$$
\begin{cases}
\mathbf{\nabla \cdot E}=\frac{\rho}{\epsilon_{0}}\\
\mathbf{\nabla \times E}=-\frac{ \partial \mathbf{B} }{ \partial t }\\
\mathbf{\nabla \cdot B}=0\\
\mathbf{\nabla \times B}=\mu_{0}\mathbf{J}+\mu_{0}\epsilon_{0}\frac{ \partial \mathbf{E} }{ \partial t }
\end{cases}
$$