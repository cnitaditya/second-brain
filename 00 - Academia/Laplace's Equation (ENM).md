$$
\frac{ \partial^2 V }{ \partial x^2 }+\frac{ \partial^2 V }{ \partial y^2 }+\frac{ \partial^2 V }{ \partial z^2 }=0
$$
> *Note:* This formula is so fundamental electrostatics that some say electrostatics is the study of Laplace's equation!

The solutions to this equation are [[Harmonic Functions]]! To understand the intuition behind this equation we begin with the one dimensional and two dimensional analogue.

In one dimension, the equation reduces to $\frac{d^2V}{dx^2}=0$. The general solution is $V=mx+b$. This is an [[Ordinary Differential Equations]] with two undetermined coefficients. There are two important features of this result:
- $V(x)$ is the *average* of $V(x+a)$ and $V(x-a)$; it tells you to assign to the point $x$ the average of the values to the left and to the right of $x$
- Laplace's equation tolerates *no local maxima* or *minima*; extreme values occur at the end points

In two dimensions, the equation reduces to $\frac{d^2V}{dx^2}+\frac{d^2V}{dy^2}=0$ and it is now a [[Partial Differential Equation]]. The two important features still hold:
- $V(x,y)$ is the *average* of the those values around the point
- $V(x,y)$ has no local maxima or minima; all extreme occur at the boundaries

> *2D-Visualisation:* Take a cardboard box, cut a wavy line around the sides, and remove the top. Then stretch a thin rubber membrane over the cardboard box so that it fits like a drum head. Now, if you lay out coordinates $(x,y)$ on the bottom of the box, the height $V(x,y)$ of the sheet above the point $(x,y)$ satisfies Laplace's equation.



