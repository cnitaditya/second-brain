> [!question] Exercise 15
> Suppose there exists a linear map on $V$ whose null space and range are both finite-dimensional. Prove that $V$ is finite-dimensional.

> [!proof]+ Answer
> Let $T \in \mathcal L(V)$ such that $u_{1},\,\dots,\,u_{n}$ is basis for $\text{null }T$ and $v_{1},\,\dots,\,v_{m}$ is a basis for $\text{range }T$. By definition, there exists $w_{k}\in V$ such that $T(w_{k})=v_{k}$, for $k \in \{ 1,\,\dots,\,m \}$.
> 
> I want to show that there is a list of vectors that spans $V$. I will show that the list $u_{1},\,\dots,\,u_{n},\,w_{1},\,\dots,\,w_{m}$ does exactly that. Let $v \in V$. Then, we know $Tv \in \text{range }T$. So we can write $$ \begin{align*} Tv & = a_{1}v_{1}+\dots+a_{m}v_{m} \\ & = a_{1}Tw_{1}+\dots+a_{m}Tw_{m} \\ & =T(a_{1}w_{1}+\dots+a_{m}w_{m})\,, \end{align*}$$ for some $a_{1},\,\dots,\,a_{m} \in \mathbf{F}$. But since $T(v-a_{1}w_{1}-\dots-a_{m}w_{m})=0$, we know $v-a_{1}w_{1}-\dots-a_{m}w_{m} \in \text{null }T$. So we write, $$v-a_{1}w_{1}-\dots-a_{m}w_{m}=b_{1}u_{1}+\dots+b_{n}u_{n}\,,$$ for some $b_{1},\,\dots,\,b_{n} \in \mathbf{F}$. Hence, $v=a_{1}w_{1}+\dots+a_{m}w_{m}+b_{1}u_{1}+\dots+b_{n}u_{n}$. So, $v \in \text{span }(w_{1},\,\dots,\,w_{m},\,u_{1},\,\dots,\,u_{n})$. Therefore, $V$ is finite-dimensional. QED.


