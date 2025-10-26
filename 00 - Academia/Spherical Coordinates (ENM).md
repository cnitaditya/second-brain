A point $p$ may sometimes conveniently be represented using **spherical** coordinates $(r,\theta,\phi)$; in physics, $r$ the magnitude of the position vector $\mathbf r$, $\theta$ is the *polar* angle, and $\phi$ is the *azimuthal* angle around from the $x$ axis.

> [!note]
> **Note:**  A mathematician swaps $\theta$ and $\phi$

Their relation to cartesian coordinates can be read as the following:
$$
\begin{cases}
x=r\sin \theta \cos \phi \\ y=r\sin \theta \sin \phi \\ z=r\cos \theta
\end{cases}
$$
Additionally, their relation to the cartesian unit vectors are the following:
$$
\begin{cases}
\hat {\mathbf r} = \sin \theta \cos \phi \,\hat {\mathbf x} + \sin \theta \sin \phi \, \,\hat {\mathbf y} + \cos \theta \,\hat {\mathbf z}\\ 
\hat {\mathbf \theta}= \cos \theta \cos \phi \,\hat {\mathbf x} + \cos \theta \sin \phi \, \,\hat {\mathbf y} - \sin \theta \,\hat {\mathbf z} \\
\hat {\mathbf \phi}=  -\sin \phi \,\hat{\mathbf x} + \cos \phi \,\hat{\mathbf y}\\
\end{cases}
$$
An infinitesimal direction in the $\hat{\mathbf r}$ direction is simply $dr$, in the $\hat{\mathbf \theta}$ direction $r\,d\theta$, in the $\hat{\mathbf \phi}$ direction $r\sin \theta \,d\phi$. Thus, the infinitesimal volume element is: 
$$dV=r^2 \sin \theta \, dr\,d\theta \, d\phi$$
