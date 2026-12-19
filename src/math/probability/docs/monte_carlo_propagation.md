(monte-carlo-propagation)=

# Monte Carlo propagation

Estimating the distribution of $g(x)$ for a nonlinear $g$ by pushing samples
through it and fitting a Gaussian to the result. The reference that
linearization and the unscented transform are tested against.

## Intuition

## Prerequisites

- {ref}`gaussian-sampling`
- {ref}`gaussian-affine-transform`

## Derivation

_To prove:_

- Why the fitted mean and covariance converge to the true moments of $g(x)$ as
  the sample count grows (cite the law of large numbers), and the moment
  conditions on $g(x)$ that this needs.
- How fast they converge, under the same conditions.
- What the fitted Gaussian captures about the distribution of $g(x)$, and what
  it doesn't.

## Numerical considerations

## Implementation

Questions to settle:

- How many samples does it take for the fitted mean and covariance to settle,
  and how would a test decide that?
- Polar to Cartesian (the "banana") is the running example. It becomes the
  reference that linearization and the unscented transform are tested against in
  phase 3, so what does it need to expose for that?

## Examples

## Exercises

## See also

- {ref}`gaussian-mle`: the fit applied to the propagated samples
- {ref}`streaming-moments`: fitting in one pass over the samples (deferred)
- {doc}`Filtering </src/estimation/filtering/README>`: the EKF and UKF
  approximate this same propagation

## References

- {cite:t}`sarkka2023`: Gaussian approximations of nonlinear transforms,
  including Monte Carlo, linearization, and the unscented transform.
- {cite:t}`barshalom2001`: the polar-to-Cartesian measurement conversion
  problem, which is the "banana" example.
