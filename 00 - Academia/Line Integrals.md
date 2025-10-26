To find $\iint_{c}f\,ds$, we first need to parameterise c:
$$
\vec r(t)=\langle x(t), \, y(t) \rangle
$$
Once $c$ is parameterised we can then derive an expression for $ds$ with our parameterisation:
$$
\vec r(t+\Delta t)-\vec r(t)= \frac{\vec r(t+\Delta t)-\vec r(t)}{\Delta t} \, \Delta t
$$
$$
\lim_{\Delta t \to0}\frac{\vec r(t+\Delta t)-\vec r(t)}{\Delta t} \, \Delta t = \vec r\,'(t) \, dt
$$
$$
|\vec r\,'(t)|\,dt=ds
$$
Plugging this into the original equation, we can now compute the setup line integral:
$$
\iint_{t=a}^{b}{f(\vec r(t))\,|\vec r\,'(t)|\,dt}
$$
> *Remark:* These just become [[Double Integrals]]!