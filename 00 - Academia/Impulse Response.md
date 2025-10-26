When under $0$ initial conditions, the *impulse response* is defined as the Laplace inverse of the [[Transfer Function]]. However, under some initial conditions, set the forcing function to the [[Dirac Delta 'Function']], take the [[Laplace Transform]], and solve for the output $Y(s)$. Once you have the output, take the Laplace inverse and that is your impulse response!

One nice feature of the impulse response is that it can help solve *general* initial value problems, the solution is given as:
$$y_k + h*g$$Where $y_k$ is the complimentary solution.