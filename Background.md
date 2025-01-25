## Lattices and Sphere Packings

Let $`B=\{b_1, b_2, \ldots, b_k\}`$ be a set of $`k`$ linearly independent vectors in $`\mathbb{R}^n`$. The set of integer linear combinations of vectors in $B$ is called a _lattice_ with basis $B$, denoted by $`\Lambda(B)`$. 

It is well known that every lattice contains a vector of shortest length. We write $\lambda_1(\Lambda)$ to denote the length of the shortest vector,
```math
\lambda_1(\Lambda) = \min_{z\in\Lambda\setminus\{0\}}\| z\|.
```
This fact allows us to define a _sphere packing_ on $\Lambda$. At each vector in lattice $\Lambda$, place a sphere of radius $`\frac{1}{2}\lambda_1(\Lambda)`$ so that the spheres are of equal size and do not overlap. We write $\Delta(\Lambda)$ to denote the density of this packing.


## Minkowski's Bound
For dimension $n$, fix a prime $p$ and let $\mathfrak{U}(p)$ be the set of vectors  
```math
\mathfrak{U}(p) := \left\{\begin{bmatrix}1 \\ u_2 \\ u_3 \\ \vdots \\ u_n \end{bmatrix} \quad:\quad u_i\in \mathbb{Z},\, 0\leq u_i < p \right\}
```
and for a given vector $`\mathfrak{a}\in\mathfrak{U}(p)`$, define the lattice basis $`\mathfrak{B}(p, a)`$ given by
```math
\mathfrak{B}(p, a) := \begin{bmatrix}
& 0 & 0 & 0 & 0 \\
\vert & p & 0 & 0 & 0 \\
\mathfrak{a} & 0 & p & 0 & 0 \\
\vert & \vdots & \vdots & \ddots & \vdots \\
& 0 & 0 & 0 & p
\end{bmatrix}.
```
<br>

A classical theorem by Hermann Minkowski and Edmund Hlawka uses the set $\mathfrak{U}(p)$ to establish a lower bound for the density of lattice packings. No significant improvements over this bound are known to date.

---
**Theorem (Minkowski-Hlawka).** For sufficiently large $p$, there exists $`\mathfrak{a}\in\mathfrak{U}(p)`$ for which $`\mathfrak{B}(p, a)`$ satisfies 
```math
\Delta(\mathfrak{B}(p, a)) \geq \frac{2}{2^{n}}.
```
---

## Our Work

We begin with a simple observation: $`\mathfrak{U}(p)`$ resembles an $n-1$-dimensional hypercube and may thus have an underlying geometry. Our primary goal is to examine whether this geometry exhibits certain patterns irrespective of dimension. If so, we seek to compute "dense" lattices in high dimensions by leveraging observations made in lower dimensions.

Below, we plot the relative density of points inside $`\mathfrak{U}(p)`$ to illustrate the geometric nature of the set.

<br>

<p align="center">
<img src="https://github.com/user-attachments/assets/347bbe75-51d7-402b-9cea-fd1b3d001915" width="500">
</p>

<p align="center">
Sequential plot of $\mathfrak{U}(p)$ density in dimension $3$, with $p$ ranging from $2$ to $99$.
</p>

<br>

<p align="center">
<img src="https://github.com/user-attachments/assets/c0442d49-2039-4053-8c4e-0778507b9d12" width="500">
</p>

<p align="center">
$\mathfrak{U}(99)$ density in dimension $4$. Each frame is a "slice" of a 3-dimensional cube.
</p>



