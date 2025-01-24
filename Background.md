## Lattices and Sphere Packings

Let $`B=\{b_1, b_2, \ldots, b_k\}`$ be a set of $`k`$ linearly independent vectors in $`\mathbb{R}^n`$. The set of integer linear combinations of vectors in $B$ is called a _lattice_ with basis $B$, denoted by $`\Lambda(B)`$. 

It is well known that every lattice contains a vector of shortest length. We write $\lambda_1(\Lambda)$ to denote the length of the shortest vector,
```math
\lambda_1(\Lambda) = \min_{z\in\Lambda\setminus\{0\}}\| z\|.
```
This fact allows us to define a _sphere packing_ on $\Lambda$. At each vector in lattice $\Lambda$, place a sphere of radius $`\frac{1}{2}\lambda_1(\Lambda)`$ so that the spheres are all equal in size and do not overlap.


## Minkowski's Bound
Fix a prime $p$ and let $\mathfrak{U}(p)$ be the set of vectors  
```math
\mathfrak{U}(p) := \left\{\begin{bmatrix}1 \\ a_2 \\ a_3 \\ \vdots \\ a_n \end{bmatrix} \quad:\quad a_i\in \mathbb{Z},\, 0\leq a_i < p \right\}.
```