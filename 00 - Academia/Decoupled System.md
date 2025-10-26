A decoupled system can be defined as $\vec x'=P \, \vec x$, where $P$ is a diagonal matrix: 
$$
\begin{bmatrix}
x_1'\\
x_2'\\
\vdots\\
x_n'\\
\end{bmatrix} =
\begin{bmatrix} \lambda_1 & 0 & \cdots & 0 \\ 0 & \lambda_2 & \cdots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \cdots & \lambda_n \\ \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \\ \vdots \\ x_n \\ \end{bmatrix}
$$
This system can be thought of as different animals in a zoo (that do not interact with one another). The solution to this system can be written as:
$$
\vec x (t)=
\begin{bmatrix}
e^{\lambda_1 t} & 0 & \cdots & 0 \\
0 & e^{\lambda_2 t} & \cdots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & e^{\lambda_n t} \\
\end{bmatrix}
\begin{bmatrix}
x_1 (0)\\
x_2 (0)\\
\vdots \\
x_n (0)\\
\end{bmatrix}
$$
This simply states that if $P$ was *diagonal* then the solution is the matrix exponential $e^{Pt}$.