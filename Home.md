Welcome to the TridiagonalMatrixSolver wiki!

In numerical linear algebra, the tridiagonal matrix algorithm, also known as the Thomas algorithm (named after Llewellyn Thomas), is a simplified form of Gaussian elimination that can be used to solve tridiagonal systems of equations. A tridiagonal system for n unknowns may be written as

![](http://upload.wikimedia.org/math/f/a/8/fa8a518330d0e8da1a0890bb2e587043.png)
For such systems, the solution can be obtained in O(n) operations instead of O(n^3) required by Gaussian elimination. A first sweep eliminates the a_i's, and then an (abbreviated) backward substitution produces the solution. Examples of such matrices commonly arise from the discretization of 1D Poisson equation (e.g., the 1D diffusion problem) and natural cubic spline interpolation; similar systems of matrices arise in tight binding physics or nearest neighbor effects models.


![](http://upload.wikimedia.org/math/0/a/c/0ac16f47bd5b3a0de9ffecf5d2ea60ac.png)