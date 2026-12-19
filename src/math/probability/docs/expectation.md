(expectation)=
# Expectation and variance

The expected value of a scalar random variable, the expected value of a
function of one, and the variance. Conditioning gives the laws of total
expectation and total variance. {ref}`random-vector-moments` extends all of
this to vectors and matrices.

## Intuition

## Prerequisites

- {ref}`discrete-distribution`: joint, marginal, and conditional
  distributions
- Densities of continuous random variables

## Derivation

_To prove:_

- Linearity of expectation, from the definition, for discrete and for
  continuous random variables, without assuming independence.
- The expectation of $g(X)$ from the distribution of $X$ alone, without first
  finding the distribution of $g(X)$.
- The two forms of the variance, and how the variance changes under
  $X \mapsto aX + b$.
- $E[XY] = E[X]\,E[Y]$ for independent $X$ and $Y$, and the variance of a sum
  of independent random variables.
- The law of total expectation, $E[E[X \mid Y]] = E[X]$.
- The law of total variance, splitting $\operatorname{Var}(X)$ into a part
  explained by $Y$ and a part that isn't.

## Numerical considerations

## Implementation

Questions to settle:

- Expectations over the discrete distribution type from
  {ref}`discrete-distribution`: a member, or a free function taking the
  distribution and $g$?
- How would a test check the laws of total expectation and variance on a
  small joint table?

## Examples

## Exercises

## See also

- {ref}`random-vector-moments`: the same rules for vectors and matrices
- {ref}`correlation`: covariance between two scalars, normalized
- {ref}`gaussian-marginal-conditional`: conditional and marginal variance for
  a joint Gaussian
- {ref}`monte-carlo-propagation`: estimating an expectation with samples

## References

- {cite:t}`blitzstein2019`, Ch. 4: expectation, indicator random variables,
  the expectation of a function of a random variable, and variance. Ch. 9:
  conditional expectation and the laws of total expectation and variance.
- {cite:t}`murphy2022`, Ch. 2: a brief review of the same results.
