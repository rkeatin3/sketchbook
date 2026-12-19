(eigendecomposition)=

# Eigendecomposition of symmetric matrices

Eigenvalues and eigenvectors, and the spectral theorem for symmetric matrices.
For a covariance matrix, they give the axes and widths of the density's
contours, and a test for positive semidefiniteness. Eigen computes them.

## Intuition

## Prerequisites

- Linear algebra: determinants, orthogonal matrices, and change of basis

## Derivation

_To prove:_

- The eigenvalues of a real symmetric matrix are real, and eigenvectors of
  distinct eigenvalues are orthogonal.
- The spectral theorem: a real symmetric matrix is diagonalized by an orthogonal
  matrix (cite the general case, or prove it by induction on the dimension).
- A symmetric matrix is positive semidefinite exactly when its eigenvalues are
  nonnegative, and positive definite exactly when they are positive.
- The determinant and trace in terms of the eigenvalues.

## Numerical considerations

## Examples

## Exercises

## See also

- {ref}`random-vector-moments`: eigenvalues as one of the equivalent tests for a
  valid covariance
- {ref}`mahalanobis-distance`: the level sets, and covariance ellipses
- {ref}`cholesky-factorization`: a cheaper factorization of the same matrices,
  which tests definiteness without the eigenvalues

## References

- {cite:t}`murphy2022`, §7.4: the eigenvalue decomposition, and its geometry for
  a covariance matrix.
- {cite:t}`trefethen1997`, Lecture 24: eigenvalue problems, and the spectral
  theorem for symmetric matrices.
- {cite:t}`bishop2006`, §2.3: the eigendecomposition of $\Sigma$ and the shape
  of a Gaussian.
- Eigen,
  [`SelfAdjointEigenSolver`](https://eigen.tuxfamily.org/dox/classEigen_1_1SelfAdjointEigenSolver.html).
