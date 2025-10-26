## Surface Charge
Our study of [[Conductors]] so far has shown that [[Induced Charges]] reside on the surface! It turns out we are able to compute the surface charge density directly from the [[Electric Field]] or [[Electric Potential]]!
$$
\boxed{\mathbf{E}_{\text{out}}=\frac{\sigma}{\epsilon_{0}}\,\mathbf{\hat{n}}}
$$
$$
\boxed{\sigma=-\epsilon_{0}\frac{ \partial V }{ \partial n}}
$$
***Proof.*** The [[Electrostatic Boundary Conditions (Vacuum)]], require $E^\perp_{\text{out}}-\cancel {E^\perp_{\text{in}}}=\frac{\sigma}{\epsilon_{0}}$ and $E^\parallel_{\text{out}}=E^\parallel_{\text{in}}=0$. Combining the results, we obtain
$$
\mathbf{E}_{\text{out}}=\frac{\sigma}{\epsilon_{0}}\,\mathbf{\hat{n}}\,,
$$
or, in terms of potential
$$
\sigma=-\epsilon_{0}\frac{ \partial V }{ \partial n}\quad\blacksquare
$$

---
## Force on a Conductor
In the presence of an electric field, a surface charge will experience; the force per unit area $\mathbf{f}$ is $\sigma\mathbf{E}$. However, $\mathbf{E}$ is discontinuous at the boundary! Turns out, we use the average!

$$
\boxed{\mathbf{f}=\frac{\sigma}{2}(\mathbf{E}_{\text{above}}+\mathbf{E}_{\text{below}})}
$$
***Proof.*** We want to compute the force per unit area on a small patch as shown below. The force exerted on the patch is due solely to $\mathbf{E}_{\text{ext}}$, the patch itself can't exert a force on itself!

![[Pasted image 20250504175137.png]]

Our computed electric field is the total electric field, namely, $\mathbf{E}_{\text{total}}=\mathbf{E}_{\text{patch}}+\mathbf{E}_{\text{ext}}$. Using [[Gauss's Law]], we observe that $\mathbf{E}_{\text{patch}}$ mimics the electric field of an infinite plane! 

Thus, it follows, that
$$
\mathbf{E}_{\text{above}}= \mathbf{E}_{\text{ext}}+\frac{\sigma}{2\epsilon_{0}} \,\mathbf{\hat{n}} \,,
$$
$$
\mathbf{E}_{\text{above}}= \mathbf{E}_{\text{ext}}-\frac{\sigma}{2\epsilon_{0}} \,\mathbf{\hat{n}}\,,
$$
and hence
$$
\mathbf{E}_{\text{other}}=\frac{1}{2}(\mathbf{E}_{\text{above}}+\mathbf{E}_{\text{below}})\,.
$$
So, the force per unit area is
$$
\mathbf{f}=\frac{\sigma}{2}(\mathbf{E}_{\text{above}}+\mathbf{E}_{\text{below}})\quad\blacksquare
$$
> *Remark:* This argument applies to any surface charge! 