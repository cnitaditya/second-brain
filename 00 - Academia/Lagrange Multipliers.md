Given a function $f(x, y)$ to optimize and a constraint $g(x, y) = 0$, the method of Lagrange multipliers can be used to find critical points on the boundary of a given domain.
1. **Set Gradients Equal**: Take the partial derivatives of $f$ and $g$, introduce a multiplier $\lambda$, and solve $\nabla f = \lambda \nabla g$
2. **Include the Constraint**: Add the equation $g(x, y) = 0$ to the system
3. **Solve System**: Solve the resulting equations for $x, y$, and $\lambda$
4. **Evaluate**: Plug the solutions into $f(x, y)$ to find the optimal values