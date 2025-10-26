We are given the second-order linear homogeneous differential equation:$$y'' + p(x)y' + q(x)y = 0 \tag{1}$$If one solution $y_1(x)$ is known, a second solution can be assumed in the form:
$$y_2(x) = v(x)y_1(x) \tag{2}$$
Substitute $y_2(x)$ into equation $(1)$. Since $y_1(x)$ satisfies equation $(1)$, the term involving $v(x)y_1''(x)$ cancels. This simplifies to:
$$
[y_1(x)]v''(x) + \left[2y_1'(x) + p(x)y_1(x)\right]v'(x) = 0 \tag{3}
$$
Introduce a substitution $w = v'(x)$, so $v''(x) = w'(x)$. Substituting into equation $(3)$ gives:
$$
w'(x) + \frac{2y_1'(x) + p(x)y_1(x)}{y_1(x)}w(x) = 0
$$
This is a first-order linear differential equation for $w(x)$. Solve it using [[The Integrating Factor Method]], then integrate $w(x) = v'(x)$ to find $v(x)$. Finally, substitute $v(x)$ into $y_2(x) = v(x)y_1(x)$ to obtain the second solution.
