In $\mathbb R^2$, the determinant tells you the factor by which a [[Linear Transformations]] changes any area! The determinant of a transformation will be 0, if the transformation squishes all of $\mathbb R^n$ down to a smaller dimension. Negative determinants can be thought of as reversing the orientation of space, however, the absolute value of the determinant still tells you the area scaling factor.

Let $A$ be a square matrix.
- If a multiple of one row of $A$ is added to another row to produce a matrix $B$, then $|B|=|A|$.
- If two rows of $A$ are interchanged to produce $B$, then $|B|=-|A|$
- If one row of $A$ is multiplied by $k$ to produce $B$, then $|B|=k\cdot|A|$ 

You can find determinants using methods like [[Cofactor Expansion]]. The determinant of a [[Triangular Matrix]], is the product of the entries on the main diagonal. Using this and the [[#Properties of Determinants]], we can find the Row Echelon Form of a matrix without using the third elementary row operation and then multiply the elements on the main diagonal!