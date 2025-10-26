This process converts an $n^{th}$ order ODE into an equivalent system of $n$ first-order ODEs, which can be solved using standard methods for systems of first-order equations.

1. **Define Variables**: Set $x_1 = y, \, x_2 = y', \, \dots, \, x_n = y^{(n-1)}$
2. **Differentiate**: Compute $x_i' = x_{i+1}$, for each term and use the original ODE to express it in terms of $x_1, \, x_2,\, \dots, \, x_n$
3. **Form System**: Collect these as a system of first-order equations.