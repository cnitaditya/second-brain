It has been established that a driving force $\mathbf{f}_{s}$ is necessary to maintain a current in a loop; the most common one, however, has not been discussed. Namely, the *generator*! Generators exploit motional emfs, which arise when you move a wire through a magnetic field.

![[Pasted image 20250420111628.png]]

The above image suggests a primitive model for a generator. In the shaded region there is a uniform magnetic field $\mathbf{B}$ pointing into the page, and the resistor $R$ represents whatever it is that we are trying to drive current through. If the entire loop is pulled to the right with speed $v$, then the charges in segment $ab$ experience a vertical magnetic force $qvB$.

Consequently, the force per unit charge is $vB$ which drives the charges clockwise. So, the emf is
$$
\varepsilon=\oint \mathbf{f}_{\text{mag}} \cdot d \mathbf{l}=vBh
$$
> *Note:* The horizontal segments $ad$ and $bc$ contribute nothing since the force is perpendicular to the wire.

*Question.* If we regard emf as the work done per unit charge, this seems to suggest that a magnetic force is doing work! But, magnetic forces do no work! So who is working?

*Answer.* The person pulling on the loop. With the current flowing, the free charges in segment $ab$ have a vertical velocity (call it $\mathbf{u}$) in addition to the horizontal velocity $\mathbf{v}$ they inherit from the motion of the loop. 

$\mathbf{v}$ produces the magnetic force that generates the emf, the force we have been dealing with up until now. However, when the charges start moving up, $\mathbf{u}$ also generates a magnetic force to the left! So the person has to counteract this by pulling $uB$ to the right 
$$
f_{\text{pull}}=uB
$$
![[Pasted image 20250420114945.png]]

So, this force is transmitted into the structure of the wire. Meanwhile, the particle is actually moving in the direction of the resultant velocity $\mathbf{w}$. So, the work done per unit charge is
$$
\int \mathbf{f}_{\text{pull}}\cdot d \mathbf{l}=uB \left( \frac{h}{\cos\theta} \right)\sin \theta=u\tan\theta Bh=vBh=\varepsilon\,.
$$
As it turns out the *work done per unit charge is actually equal to the emf*, though the integrals are taken along completely different paths, and two completely different forces are involved.

To calculate emf, you integrate around the loop at *one instant*, but to calculate work done you follow a charge in its journey around the loop! $\mathbf{f}_{\text{pull}}$ contributes nothing to emf because it is perpendicular the wire, whereas $\mathbf{f}_{\text{mag}}$ contributes nothing to work because it is perpendicular to the motion of the charge!

There is a particularly nice way of expressing the *emf* generated in a moving loop. Let $\Phi$ be the flux of $\mathbf{B}$ through the loop.
$$
\Phi\equiv\int \mathbf{B} \cdot d\mathbf{a}
$$
For our rectangular loop, $\Phi=Bhx$. Additionally, as the loop moves, the flux decreases, namely, $\frac{d\Phi}{dt}=Bh\frac{dx}{dt}=-Bhv$. But this is precisely the negative of the emf generated in the loop; this alludes to the *flux rule*!
$$
\boxed{\varepsilon=-\frac{d\Phi}{dt}}
$$
Apart from its simplicity, this rule can apply to nonrectangular loops moving in arbitrary directions through nonuniform magnetic fields!

![[Pasted image 20250420135504.png]]

*Proof.* The figure above shows a loop of wire at time $t$ and time $t+dt$. Suppose we compute the flux of $\mathbf{B}$ at time $t$ using the surface $\mathcal S$ and time $t+dt$ using the surface $\mathcal S$ plus the "ribbon" that connects the new position of the loop to the old one.

> *Remark:* This is possible because of [[Stoke's Theorem]], namely, $\iint_{\mathcal S} \mathbf{B} \cdot d\mathbf{a}=\oint_{\mathcal \partial\mathcal S}\mathbf{A}\cdot d\mathbf{l}$. In other words, since $\mathbf{B}=\nabla \times \mathbf{A}$ always, we can always deform the surface, as long as its boundary is the same, without changing the flux integral!

So, the change in flux, then, is
$$
d\Phi=\Phi(t+dt)-\Phi(t)=\Phi_{\text{ribbon}}=\iint_{\text{ribbon}} \mathbf{B}\cdot d \mathbf{a}\,.
$$
The point $P$ on the wire moves to point $P'$ in time $dt$. Let $\mathbf{v}$ be the velocity of the wire and $\mathbf{u}$ be the velocity of the charge down the wire. Consequently, $\mathbf{w}=\mathbf{v}+\mathbf{u}$ is the resultant velocity. So, the infinitesimal area element on the ribbon can be written as
$$
d\mathbf{a}=(\mathbf{v}\times d\mathbf{l})\,dt\,.
$$
Therefore,
$$
\frac{d\Phi}{dt}=\oint \mathbf{B}\cdot (\mathbf{v}\times d \mathbf{l})\,.
$$
> *Note:* By expressing $d\mathbf{a}$ in terms of $d\mathbf{l}$, we have converted the double integral into a single integral!

But, since $\mathbf{w}=\mathbf{v+\mathbf{u}}$ and $\mathbf{u}\parallel d\mathbf{l}$, we can just as well write
$$
\frac{d\Phi}{dt}=\oint \mathbf{B}\cdot (\mathbf{w}\times d \mathbf{l})\,.
$$
Using the scalar triple product, $\mathbf{B}\cdot (\mathbf{w}\times d \mathbf{l})=-(\mathbf{w}\times \mathbf{B})\cdot d \mathbf{l}$. In the integral, we have
$$
\frac{d\Phi}{dt}=-\oint (\mathbf{w}\times \mathbf{B})\cdot d \mathbf{l}=-\oint \mathbf{f}_{\text{mag}}\cdot d\mathbf{l}=-\varepsilon
$$
The sign consistency is governed by the right hand rule, if your fingers define the positive direction around the loop, then your thumb defines the positive direction of $d\mathbf{a}$. Should the emf come out negative, it means the current will flows opposite to the positive direction of the loop.








