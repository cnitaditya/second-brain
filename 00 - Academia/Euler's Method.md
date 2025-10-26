This numerical method is essentially a tangent line approximation with course correction. Given a first order *ODE*, initial condition $y(x_0)=y_0$, and a step size $h$, the procedure is the following:

1. Starting from $(x_0,y_0)$, apply the formula $y_{i+1}=y_i+h\,f(x_i,y_i)$
2. Repeat the first step as many times as needed, incrementing $x$ (by the rule $x_{i+1}=x_i+h$) until needed!

The error depends on the chosen step size $h$.

> *Note:* Euler's method is called a first-order method because its global truncation error is majorated by a constant times the first power of $h$!