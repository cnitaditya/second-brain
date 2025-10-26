*Ordinary Differential Equations (ODEs)* have only one independent variable. A solution to an *ODE* is a function that satisfies it!

An *ODE* is *linear* if it can be written as $a_n(x)y^{(n)}+\cdots+a_1(x)y'+a_0(x)=b(x)$. The equation is also considered *homogenous* if $b(x)=0$. 

> *Note:* Existence and uniqueness of a solution to an initial value problem is determined through [[Picard's Theorem]]!

*First order ODEs* are generally easy to solve:
- If the equation is separable, of the form $y'=f(x)g(y)$, then just integrate after separation.
- If the equation is of standard form $y'+p(x)y=f(x)$, use [[The Integrating Factor Method]]!
- If the equation is *autonomous*, of the form $y'=f(y)$, draw a [[Phase Line]] to observe the qualitative behaviour of the *ODE*!
- Numerical methods involve [[Euler's Method]], [[Improved Euler's Method]], and [[The Runge-Kutta Method]]!
- If the equation is an [[Exact Equation]], find the potential function!

*Second order ODEs* are slightly more complicated:
- These equations require two *linearly independent* solutions to form a general solution
- If the equation is *homogenous*, and one (non trivial) solution is given, use [[Reduction of Order]]!
- If the equation has constant coefficients than use [[The Method of Undetermined Coefficients]] or [[Variation of Parameters]]
- If the equation is of the form $x^2y''+ \alpha x y' + \beta y = 0$, it is a [[Second-order Euler Equation]]!

The [[Laplace Transform]] is an important technique that helps convert *ODEs* into an algebraic equation. Just like integrals it is important to memorise a few important transforms ([[Laplace Transform Table]])!

**[[Linear Systems of ODEs]]** rise in many application such as the [[Lotka-Volterra System]] (prey and predator model). To solve first-order systems we use the [[The Eigenvalue Method]].

> *Important:* Any $n^{th}$ order differential equation can be transformed into an equivalent $1^{st}$ order system ([[Transforming ODEs Into First Order Systems]])!

We can also solve *ODE*s using the [[Power Series Method]]! This method is generally applicable and is always safe!