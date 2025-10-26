In 1831 Michael Faraday reported on a series of experiments, including three that (with some violence to history) can be characterised as follows:
1. He pulled a loop of wire to the right through a magnetic field. A current flowed in the loop.
2. He moved the magnet to the left, holding the loop still. A current flowed in the loop.
3. With both the loop and the magnet at rest, he changed the strength of the field. A current flowed in the loop.

The first experiment, is a straightforward case of [[Motional emf]]; we know the emf and the force that sourced it! 

In the second experiment, it is not surprising that the exact same emf arises; but what about the force? If the loop moves, it's a magnetic force, but if the loop is stationary, the force cannot be magnetic since stationary charges experience no magnetic force! 

Intuition leads us to believe that what matters is the relative motion. Indeed, in the light of special relativity it has to be so!

However, Faraday knew nothing of relativity, so in classical electrodynamics, this simple reciprocity is a remarkable coincidence. So, who is responsible? What sort of field exerts a force on charges at rest? *Electric fields*! But there wasn't one in sight! Faraday then had an ingenious inspiration:
$$
\boxed{\text{A changing magnetic field induces an electric field.}}
$$
Faraday carried forward his hypothesis that $\mathbf{f}_{s}=\mathbf{E}$; namely,
$$
\varepsilon=\oint \mathbf{E}\cdot d\mathbf{l}=-\frac{d\Phi}{dt}\,.
$$
Then, $\mathbf{E}$ is related $\mathbf{B}$ by the equation
$$
\boxed{\oint \mathbf{E} \cdot d\mathbf{l}= - \int \frac{ \partial \mathbf{B} }{ \partial t }  \cdot d \mathbf{a}}
$$
$$
\boxed{\nabla \times \mathbf{E}=-\frac{ \partial \mathbf{B} }{ \partial t } }
$$
These equations are known as *Faraday's Law*!

> *Note:* Faraday's law reduces to $\nabla \times \mathbf{E}=0$ in the static case, as it should!

In the third experiment, the magnetic field changes for entirely, different reasons, but according to Faraday's law an electric field will again be induced, giving rise to an emf!

In the first experiment, the Lorentz force was responsible for the emf, in the second and third, it was an electrostatic force!