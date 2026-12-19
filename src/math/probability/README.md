(module-probability)=

# Probability

Probability tools shared across the estimation modules: discrete distributions
and Bayes' rule, moments and their estimates, and the multivariate Gaussian
(sampling, densities, Mahalanobis distance, and transforms).

**Status:** not started ·
[source](https://github.com/rkeatin3/sketchbook/tree/main/src/math/probability)

## Why it matters

_What problem this solves, and where it shows up in a real system._

## Prerequisites

_Linear algebra background._

## Plan

See {doc}`docs/plan`: decisions so far, the topics in order, and how to validate
them.

## Articles

```{toctree}
---
maxdepth: 1
---
docs/plan
docs/discrete_distribution
docs/bayes_rule
docs/expectation
docs/random_vector_moments
docs/correlation
docs/multivariate_gaussian
docs/sampling
docs/affine_transform
docs/gaussian_mle
docs/mahalanobis_distance
docs/marginal_conditional
docs/gaussian_product
docs/monte_carlo_propagation
docs/streaming_moments
```

{ref}`streaming-moments` is deferred.

Background in {doc}`/docs/concepts/index`: {ref}`cholesky-factorization`,
{ref}`eigendecomposition`, {ref}`matrix-calculus`,
{ref}`chi-squared-distribution`, {ref}`characteristic-function`.

## Related modules

- {doc}`Filtering </src/estimation/filtering/README>`
- {doc}`Multi-Object Tracking </src/robotics/tracking/README>`

## References

_Key texts for this module, cited from `docs/references.bib`._
