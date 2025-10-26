We have seen that certain macrostates are much more probable than others. However, about $20\%$ of them were still fairly probable. The goal of this section is to show that for larger systems the number of reasonably probable macrostates are only tiny proportion of the overall amount.

> ***Small numbers*** are small numbers, like $6$, $23$, and $42$.

> ***Large numbers*** are much larger than small numbers, and are frequently made by exponentiating small numbers.

The most important large number in statistical mechanics is Avogadro's number, which is of order $10^{23}$. The most important property is that you can *add* small numbers to large numbers without changing it. The only exception would be if you plan to subtract by that same large number: $10^{23}+41-10^{23}=42$

> ***Very large numbers*** are even larger than large number, and can be made by exponentiating large numbers.

An example would be $10^{10^{23}}$. Such numbers have the amazing property that you can *multiply* them by large numbers without changing them. Again the only exception would be if you plan to divide by that very large number. 

The logarithm is a handy function that converts a very large number into an ordinary large number, which is much more familiar and can be manipulated. Then at the end you can exponentiate to get back the very large number.

### Stirling's Approximation
Suppose you flip $10000$ coins. What is the probability that you get $5000$ heads. This is a rather simple question.
$$
\frac{\Omega(5000)}{\Omega(\text{all})}=\frac{{10000\choose 5000}}{2^{10000}}=\text{undef.}
$$
Turns out my calculator couldn't handle this. For this reason we introduce a way to approximate the factorial; namely, [[Stirling's Approximation]]!
$$
\boxed{N!\approx N^Ne^{-n}\sqrt{ 2\pi N }}
$$
With this approximation we can work with our familiar exponent laws to simplify our final probability. When $N$ is large, then $N^N$ is very large and the factor $\sqrt{ 2\pi N }$ can be omitted. Consequently,
$$
\boxed{\ln N! \approx N\ln N-N}
$$
### Multiplicity of a Large Einstein Solid
Armed with Stirling's approximation, we can now estimate the multiplicity of an Einstein solid. Rather than working it out in complete generality we will consider the where $q\gg N$ (the "high-temperature" limit).

$$
\Omega(N,q)={q+N-1 \choose q}=\frac{(q+N-1)!}{q!\,(N-1)!}\approx \frac{(q+N)!}{q!\,N!}
$$
The approximation above approximations follow from the discussion of large and very large numbers. Next, we take the natural logarithm and apply Stirling's approximation:
$$
\ln(\Omega)\approx\ln\Big((q+N)!\Big)-\ln q! -\ln N!\,,
$$
$$
\ln(\Omega)\approx\Big[(q+N)\ln(q+N)-\cancel{(q+N)}\Big]-\Big[q\ln(q)-\cancel q\Big]-\Big[N\ln(N)- \cancel N\Big]\,,
$$
$$
\ln(\Omega)\approx(q+N)\ln(q+N)-q\ln(q)-N\ln(N)\,.
$$
Now, we use the fact that $q\gg N$, by applying $\ln(1+x)\approx x$ for $|x|\ll 1$.
$$
(q+N)\ln(q+N)=(q+N)\ln\left[ q\left( 1+\frac{N}{q} \right) \right]\approx(q+N)\left[\ln q+\frac{N}{q}\right]\,.
$$
Plugging this result into our approximation for $\ln(\Omega)$, we obtain
$$
\ln\Omega \approx N\ln \frac{q}{N}+N+\frac{N^2}{q}\,.
$$
We can also omit the last term since $q\gg N$. Exponentiating this result we an approximation for the multiplicity of $\Omega(N,q)$:
$$
\Omega(N,q)\approx \left( \frac{eq}{N} \right)^N\,.
$$
This expression shows that if you increase either $N$ or $q$ by just a little but, $\Omega$ will increase by a lot, due to the large exponent $N$.
### Sharpness of the Multiplicity Function
The question we set out to answer: For a system of *two* large, interacting Einstein solids, how skinny is the peak in the multiplicity function?

For simplicity, lets assume that each solid has $N$ oscillators and the total number of energy units is simply $q$. We will look at the high temperature limit of the system, thus $q\gg N$. Consequently, the multiplicity function of the combined system is:
$$
\Omega=\left(\frac{e}{N}\right)^{2N}(q_{A}q_{B})^N\,.
$$
If we graph the above expression as a function of $q_{A}$, it has a very sharp peak at $q_{A}=q/2$, where the energy is distributed equally between the solids. The height of this peak is a very large number:
$$
\Omega_{\text{max}}=\left(\frac{e}{N}\right)^{2N}\left( \frac{q}{2} \right)^{2N}\,.
$$
We want to know what the function looks like *near* this peak, so we set
$$
q_{A}=\frac{q}{2}+x,\quad q_{B}=\frac{q}{2}-x\,.
$$
Thus, we obtain
$$
\Omega=\left( \frac{e}{N} \right)^{2N}\left[ \left( \frac{q}{2} \right)^2-x^2 \right]^N\,.
$$
To simplify this expression, we take its logarithm and manipulate it, keeping in mind that $x\ll q$:
$$
N\ln\left[\left(\frac{q}{2}\right)^2 -x^2\right]\approx N\left[2\ln\left( \frac{q}{2} \right)-\left( \frac{2x}{q} \right)^2\right]\,.
$$
Thus, the multiplicity function is then:
$$
\Omega=\left( \frac{e}{N} \right)^{2N}e^{N\ln(q/2)^2}e^{-N(2x/q)^2}=\Omega_{\text{max}}\exp{\left[ -N\left( \frac{2x}{q} \right)^2 \right]}\,.
$$
A function of this form is called a *gaussian*; it has a peak at $x=0$ and a sharp fall-off on either side.

![[Pasted image 20250522160914.png]]

On the scale used in the figure, the width of the peak is about $1\,\mathrm{cm}$, the full scale of the graph would have to stretch $10^{10}\,\mathrm{cm}$, or $100,000\,\mathrm{km}$. This result tells us that, when two large Einstein solids are in thermal equilibrium with each other, any random fluctuations away from the most likely macrostate will be *utterly unreasonable*. To measure such fluctuations one would have to measure the energy to an accuracy of ten significant figures. The limit where a system becomes infinitely large, so that measurable fluctuations away from the most likely macrostate never occur, is called the *thermodynamic limit*.