**Goal**: Find the points where a function $f(x, y)$ achieves a local or global maximum or minimum.

1. **Find Critical Points**:
   - Compute the [[Gradient]]
   - Solve $\nabla f = 0$ to find critical points
2. **Classify Critical Points**:
   - Use the second derivative test: $D = f_{xx} f_{yy} - (f_{xy})^2$
     - If $D > 0$ and $f_{xx} > 0$, local minimum
     - If $D > 0$ and $f_{xx} < 0$, local maximum
     - If $D < 0$, saddle point
     - If $D = 0$, inconclusive
3. **Check Boundary**:
    - Either parameterize the boundary to convert it into a single-variable calculus problem, or use [[Lagrange Multipliers]] if parameterization is not straightforward
4. **Global Extremes**:
   - Compare values of $f(x, y)$ at critical points and boundaries
