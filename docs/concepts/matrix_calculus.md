(matrix-calculus)=

# Matrix calculus

Derivatives of scalar functions with respect to vectors and matrices. They are
what setting a gradient to zero means when the unknowns are a mean vector and a
covariance matrix, as in {ref}`gaussian-mle`.

## Intuition

## Prerequisites

- Multivariable calculus: partial derivatives and the gradient
- Linear algebra: the trace, the determinant, and the inverse

## Derivation

_To prove:_

- What the derivative of a scalar with respect to a vector or matrix means, and
  the two layout conventions (numerator and denominator). Which one this wiki
  uses, and how to spot the other in a reference.
- The gradient of a linear form $a^\top x$ and a quadratic form $x^\top A x$,
  for symmetric and nonsymmetric $A$.
- The derivative of $\operatorname{tr}(AX)$ with respect to $X$.
- The derivative of $\log \det X$ with respect to $X$.
- The derivative of $X^{-1}$, from differentiating $X X^{-1} = I$.
- The trace trick: rewriting a scalar quadratic form as a trace so that it can
  be differentiated with respect to a matrix.

## Numerical considerations

## Examples

## Exercises

## See also

- {ref}`gaussian-mle`: the main use, differentiating the log-likelihood with
  respect to $\mu$ and $\Sigma$
- {ref}`multivariate-gaussian`: the log-density being differentiated

## References

- {cite:t}`murphy2022`, §7.8: matrix calculus, with the layout convention it
  uses.
- {cite:t}`petersen2012`, §2: derivatives of traces, determinants, and inverses,
  for checking results.
- {cite:t}`bishop2006`, Appendix C: the identities used in the book's
  maximum-likelihood derivations.
