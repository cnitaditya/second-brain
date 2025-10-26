Consider a fluid flowing at a constant rate $c$ along a horizontal pipe of fixed cross section in the positive $x$ direction. If $u(x,t)$ is its concentration in grams per centimetre at a time $t$, then the change in concentration can be described as:
$$
u_{t}+cu_{x}=0
$$
This *PDE* illustrates the rate of change $u_{t}$ of concentration is proportional to the gradient $u_{x}$.

***Derivation.*** The amount of pollutant in the interval $[0,b]$ at the time $t$ is $M=\int_{0}^b u(x,t)\,dx\,$, in grams, say. At a later time $t+h\,$, the same molecules of pollutant have moved to the right by $ch$ centimetres. Consequently,
$$
M=\int_{0}^bu(x,t)\,dx=\int_{ch}^{b+ch}u(x,t+h)
$$
Differentiating with respect to $b$, we obtain
$$
u(b,t)=u(b+ch,t+h)
$$
Differentiation with respect to $h$ and setting $h=0$, we get
$$
0=cu_{x}(b,t)+u_{t}(b,t)
$$


