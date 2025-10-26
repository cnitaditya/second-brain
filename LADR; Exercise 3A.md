> [!question] Exercise 1
> Suppose $b,c\in \mathbf{R}$. Define $T:\mathbf{R}^3\to \mathbf{R}^2$ by $$T(x,\,y,\,z)=(2x-4y+3z+b,\,6x+cxyz)\,.$$ Show that $T$ is linear if and only $b=c=0$.

> [!proof]+ Answer
> Let $b,c\in \mathbf{R}$. Define $T:\mathbf{R}^3\to \mathbf{R}^2$ by $$T(x,\,y,\,z)=(2x-4y+3z+b,\,6x+cxyz)\,.$$
> 
> - $\boxed{\implies}$ Suppose $T$ is linear. Then additivity requires that $T(0)=(b,\,0)=(0,\,0)$ which implies $b=0$. On the other hand, homogeneity requires $\lambda T(x,y,z)=T(\lambda x,\lambda y,\lambda z)$, for any $\lambda \in \mathbf{R}$. But when $\lambda=2$, we have $$(4x-8y+6z,12x+2cxyz)=(4x-8y+6z,12x+8cxyz)\,.$$ Consequently, $c=0$. Hence, $b=c=0$.
> - $\boxed{\impliedby}$ Suppose $b=c=0$. Then additivity and homogeneity hold. QED.

> [!question] Exercise 2
> Suppose $b,c\in \mathbf{R}$. Define $T:\mathcal{P}(\mathbf{R})\to \mathbf{R}^2$ by $$Tp=\left( 3p(4)+5p'(6)+bp(1)p(2),\,\int_{-1}^2 x^3p(x)\,dx+c\sin p(0) \right)\,.$$ Show that $T$ is linear if and only $b=c=0$.

> [!proof]+ Answer
> Let $b,c\in \mathbf{R}$ and define $T$ as above.
> 
> $\boxed{\implies}$ Suppose $T$ is linear. Then homogeneity requires $T(\lambda p)=\lambda(Tp)$, for any $\lambda \in \mathbf{R}$. Namely, $$T(2p)=\left( 6p(4)+10p'(6)+4bp(1)p(2),\,\int_{-1}^2 2x^3p(x)\,dx+c\sin 2p(0) \right)\,,$$ $$2(Tp)=\left( 6p(4)+10p'(6)+2bp(1)p(2),\,\int_{-1}^2 2x^3p(x)\,dx+2c\sin p(0) \right)\,.$$ Subsequently, homogeneity ensures $4bp(1)p(2)=2bp(1)p(2)$ and $2c\sin p(0)=c\sin 2p(0)$ which implies $b=c=0$.
> 
> $\boxed{\implies}$ The proof uses the linear properties of polynomials, differentiation, and integration to show that $T$ is linear. QED.

> [!question] Exercise 3
> Suppose that $T\in\mathcal L(\mathbf F^n,\mathbf{F}^m)$. Show that there exists scalars $A_{j,k}\in \mathbf{F}$ for $j=1,\,\dots,\,m$ and $k=1,\,\dots,\,n$ such that $$T(x_{1},\,\dots,\,x_{n})=(A_{1,1}x_{1}+\dots+A_{1,n}x_{n},\,\dots,\,A_{m,1}x_{1}+\dots+A_{m,n}x_{n})\,,$$ for any $(x_{1},\,\dots,\,x_{n})\in \mathbf{F}^n$

> [!proof]+ Answer
> Let $T\in\mathcal L(\mathbf F^n,\mathbf{F}^m)$. Let us first consider the standard basis of $\mathbf{F}^n$; namely, $e_{1},\,\dots,\,e_{n}$.
> 
> Suppose that, under $T$, the standard basis of $\mathbf{F}^n$ takes the following form: $T(e_{1})=(A_{1,1},\dots,A_{m,1}),\,\dots,\, T(e_{n})=(A_{1,n},\dots,A_{m,n})$. And because of the linear map lemma, we know that this basis mapping uniquely defines $T$. 
> 
> Now let $(x_{1},\,\dots,\,x_{n})\in \mathbf{F}^n$. In terms of the standard basis, we can write $(x_{1},\,\dots,\,x_{n})=x_{1}e_{1}+\dots+x_{n}e_{n}$, since $x_{1},\,\dots,\,x_{n}\in \mathbf{F}$. Hence $$T(x_{1},\,\dots,\,x_{n})=(A_{1,1}x_{1}+\dots+A_{1,n}x_{n},\,\dots,\,A_{m,1}x_{1}+\dots+A_{m,n}x_{n})\,,$$ as desired. QED.

> [!question] Exercise 4
> Suppose that $T\in\mathcal L(V,W)$ and $v_{1},\,\dots,\,v_{m}$ is a list of vectors in $V$ such that $Tv_{1},\,\dots,\,Tv_{m}$ is a linearly independent list in $W$. Prove that $v_{1},\,\dots,\,v_{m}$ is linearly independent.

> [!proof]+ Answer
> Let $T\in\mathcal L(V,W)$ and $v_{1},\,\dots,\,v_{m}$ a list of vectors in $V$ such that $Tv_{1},\,\dots,\,Tv_{m}$ is a linearly independent list in $W$. Now we consider the linear combination $a_{1}v_{1}+\dots+a_{m}v_{m}=0$ with an arbitrary set of scalars $a_{1},\,\dots,\,a_{m}\in \mathbf{F}$. Applying $T$ to both sides we see $$T(a_{1}v_{1})+\dots+T(a_{m}v_{m})=a_{1}(Tv_{1})+\dots+a_{m}(Tv_{m})=0\,.$$ But since $Tv_{1},\,\dots,\,Tv_{m}$ is linearly independent in $W$, $a_{1}=\dots=a_{m}=0$. QED.
> 

> [!question] Exercise 5
> Prove that $\mathcal L(V,W)$ is a vector space.

> [!proof]+ Answer
> Let addition and scalar multiplication on $\mathcal L(V,W)$ be defined in the standard manner. It can easily be shown that $\mathcal L(V,W)$ is closed, therefore what remains is the properties of the vector space.
> 
> - ***Commutativity:*** Let $S,T\in\mathcal L(V,W)$ and $v\in V$. We know $(S+T)(v)=Sv+Tv$, but because $W$ is a vector space $Sv+Tv=Tv+Sv=(T+S)(v)$. Hence, addition is commutative.
> - ***Associativity:*** Let $S,T,U\in\mathcal L(V,W)$ and $v\in V$. $\Bigr((S+T)+U\Bigr)(v)=Sv+Tv+Uv=\Bigr(S+(T+U)\Bigr)(v)$. And it is clear that for any $a,b\in \mathbf{F}$, $(ab)T=a(bT)$. Hence, addition and scalar multiplication is associative.
> - ***Additive identity:*** Since the zero map is in $\mathcal L(V,W)$, this property is satisfied.
> - ***Additive inverse:*** Let $T\in\mathcal L(V,W)$. Consequently, we can choose $-T\in\mathcal L(V,W)$ because then $T-T=0$, as desired.
> - ***Multiplicative identity:*** Clear.
> - ***Distributive properties:***
> 	- Let $S,T\in\mathcal L(V,W)$ and $a\in \mathbf{F}$. Also let $v\in V$. Since $a(S+T)(v)=aSv+aTv=(aS+aT)(v)$, we know that $a(S+T)=aS+aT$. 
> 	- Let $T\in\mathcal L(V,W)$ and $a,b\in \mathbf{F}$. Also let $v\in V$. Since $(a+b)T(v)=aT(v)+bT(v)=(aT+bT)(v)$, it must be that $(a+b)T=aT=bT$.
> 
> Therefore, $\mathcal L(V,W)$ is a vector space. QED.

> [!question] Exercise 6
> Prove that multiplication of linear maps has the associative, identity, and distributive properties.

> [!proof]+ Answer
> - ***Associativity:*** Let $T_{3}\in\mathcal L(U,V)$, $T_{2}\in\mathcal L(V,W)$, and $T_{1}\in\mathcal L(W,X)$. Also let $u\in U$. Consequently, $$\Bigr((T_{1}T_{2})T_{3}\Bigr)(u)=(T_{1}T_{2})(T_{3}u)=T_{1}(T_{2}T_{3}u)=T_{1}T_{2}T_{3}u\,.$$ And since $$\Bigr(T_{1}(T_{2}T_{3})\Bigr)(u)=T_{1}(T_{2}T_{3}u)=T_{1}T_{2}T_{3}u\,,$$ we know that $(T_{1}T_{2})T_{3}=T_{1}(T_{2}T_{3})$.
> - ***Identity:*** Let $T\in\mathcal L(V,W)$. Also let $v\in V$ and $w\in W$. Consequently, $$TI(v)=Tv,\quad IT(v)=Tv,\quad T(v)=Tv\,.$$ Hence $TI=IT=T$.
> - ***Distributive:***



