A communication system is to consist of $n$ identical antennas that are to be lined up in a linear order. The resulting system will be called *functional* as long as no two consecutive antennas are defective. If it turns out that exactly $m$ of the $n$ antennas are defective, what is the probability that the resulting system will be functional? In the special case where $n=4$ and $m=2$, we can represent the $6$ possible configurations as follows:
$$
\begin{matrix}
0 & 1 & 1 & 0 \\
0 & 1 & 0 & 1 \\
1 & 0 & 1 & 0 \\
0 & 0 & 1 & 1 \\
1 & 0 & 0 & 1 \\
1 & 1 & 0 & 0
\end{matrix}
$$
where $1$ represents *functional* and $0$ represents *defective*. It seems reasonable to take $1/2$ as the desired probability. In the case of general $n$ and $m$, we could compute the probability in a similar fashion. That is, count the number of functional configurations and then divide by the total number of configurations.

From the above we see that it would be useful to have an effective method for counting the number of ways that thing can occur. The mathematical theory of counting is formally known as *combinatorial analysis*.

- [[Basic Principle of Counting]]
- [[Permutations]]
- [[Combinations]]




