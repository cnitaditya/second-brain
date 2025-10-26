> ***The Basic Principle of Counting:*** Suppose that two experiments are to be performed. If experiment $1$ can result in any one of $m$ possible outcomes and if for each outcome of experiment $1$ there are $n$ possible outcomes of the experiment $2$, then together there are $mn$ possible outcomes of the two experiments.

***Proof.*** The basic principle may be proved by enumerating all the possible outcomes of the two experiments as follows:
$$
\begin{matrix}
(1,1) & (1,2) & \dots & (1,n) \\
(2,1) & (2,2) & \dots & (2,n) \\
\vdots \\
(m,1) & (m,2) & \dots & (m,n)
\end{matrix}
$$
where we say the outcome is $(i,j)$ if experiment $1$ results in the $i^{\text{th}}$ possible outcome and experiment $2$ results in the $j^{\text{th}}$ possible outcome. Hence, the set of all possible outcomes consists of $m$ rows, each row containing $n$ elements, which proves the result. $\quad\blacksquare$

When there are more than two experiments to be performed, the basic principle can be generalized as follows.

> ***The Generalized Basic Principle of Counting:*** If $N$ experiments are to be performed such that the $i^\text{th}$ experiment has $n_{i}$ possible outcomes, then the total number of possible combined outcomes across all $N$ experiments is
>$$\prod_{i=1}^Nn_{i}$$