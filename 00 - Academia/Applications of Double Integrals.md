## Volume
The summation of infinitesimally small area elements $dA$, scaled by the value of a function $f(x,y)$ over a region $D$:
$$
\iint\limits_{D} f(x, y) \, dA
$$
## Surface Area
The [surface area derivation](https://math.libretexts.org/Bookshelves/Calculus/Calculus_3e_(Apex)/13%3A_Multiple_Integration/13.05%3A_Surface_Area) is slightly tricky. Essentially, it boils down to:
$$
\iint\limits_{D} f(x, y)\, \sqrt{1+{f_x}^2+{f_y}^2}\, dA
$$
## Average Values
The average value a function can be written as:
$$
\frac{1}{A}\iint\limits_{D} f(x, y)\, dA
$$
The weighted average value can be written as:
$$
\frac
{\iint_{D} f(x, y) \, w(x,y) \, dA}
{\iint_{D} w(x,y)\, dA}
$$
## Centre of Mass
One important example of a weighted average is the centre of mass:
$$
\bar x=\frac
{\iint_{D} x\,\rho(x, y)\, dA}
{\iint_{D} \rho(x,y)\, dA}
$$
$$
\bar y=\frac
{\iint_{D} y\,\rho(x, y)\, dA}
{\iint_{D} \rho(x,y)\, dA}
$$
## Centroid
If the mass density is constant then the centre of mass is also called the centroid, and is the geometric centre of $D$:
$$
\bar x=\frac
{\iint_{D} x\,\rho(x, y)\, dA}
{\iint_{D} \rho(x,y)\, dA}
$$
$$
\bar y=\frac
{\iint_{D} y\,\rho(x, y)\, dA}
{\iint_{D} \rho(x,y)\, dA}
$$
## Moment of Inertia
The moment of inertia of $R$ about the axis A:
$$
\iint\limits_{R} D(x,y)^2\rho(x, y) \, \text d x \, \text d y
$$