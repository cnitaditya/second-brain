Since the [[Curl of E]] is $0$, electrostatic fields are conservative! This means that there exists a potential function $V(\mathbf r)$ such that 
$$
\mathbf E = -\nabla V
$$
> *Note:* In physics everyone agrees that conservative fields are the negative gradients of their potential functions; much to the dismay of the mathematicians!

Because the line integral is independent of path, we can define a function:
$$
V(\mathbf r) = - \int_{\mathcal O}^{\mathbf r} \mathbf E \cdot d\mathbf l 
$$
Here $\mathcal O$ is some standard reference point; thus $V$ depends only on $\mathbf r$. Consequently, the potential difference between two points $\mathbf a$ and $\mathbf b$ is:
$$
V(\mathbf b)-V(\mathbf a) = - \int_{\mathcal O}^{\mathbf b} \mathbf E \cdot d\mathbf l - \int_{\mathbf a}^{ \mathcal O} \mathbf E \cdot d\mathbf l = - \int_{\mathbf{a}}^{\mathbf b} \mathbf E \cdot d\mathbf l 
$$

> *Note:* The reference point $\mathcal O$ is just used so that we can obtain a general formula for the potential function; in reality, the only thing that matters is what the potential is relative to some other location!

> *Remark:* A surface over which the potential is constant is called an *equipotential*

If we set the reference point at infinity, the potential of a *localised charge distribution* follows from superposition:
$$
V(\mathbf r)=\frac{1}{4 \pi \epsilon_0} \int_V \frac{\rho (\mathbf r')}{|\mathbf d|}\,d\tau'
$$
> *Remark:* The reference point of this distribution is infinity, so try not to use this method for distributions that go off to infinity! If you do, you have to make some sort of an adjustment to the integral!
