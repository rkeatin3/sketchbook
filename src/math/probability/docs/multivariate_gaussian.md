(multivariate-gaussian)=
# Multivariate Gaussian

The multivariate normal distribution $\mathcal{N}(x;\, \mu, \Sigma)$: its
definition, the ways to parameterize it, how to evaluate its density
accurately, and how the `Gaussian` class represents it.

## Intuition

## Prerequisites

- {ref}`random-vector-moments`, including which matrices are covariances
- {ref}`cholesky-factorization`, for checking $\Sigma$ and evaluating the
  density
- {ref}`eigendecomposition`, for the shape of the density's contours

## Derivation

_To prove:_

- First, a choice: which of the standard definitions of a Gaussian random
  vector to start from, and what each makes easy or hard (closure under
  affine maps in {ref}`gaussian-affine-transform`, and singular $\Sigma$).
- The density integrates to 1: where the normalizing constant comes from.
- The parameters are the moments: the mean and covariance of
  $x \sim \mathcal{N}(\mu, \Sigma)$ are $\mu$ and $\Sigma$.
- Uncorrelated implies independent for *jointly* Gaussian variables. Then a
  counterexample: two variables that are each Gaussian and uncorrelated, but
  dependent.
- Why $\Sigma$ must be symmetric positive semidefinite, and what happens to the
  density when it's singular. Where does a Gaussian with singular $\Sigma$
  live, and how can it be described without a density?
- The log-density, and why evaluate it instead of the density.
- The log-determinant from a Cholesky factor of $\Sigma$.
- The quadratic form $(x - \mu)^\top \Sigma^{-1} (x - \mu)$ without forming
  $\Sigma^{-1}$.
- Positive definite if and only if a Cholesky factor with a positive diagonal
  exists, and then it's unique (from {ref}`cholesky-factorization`).

## Numerical considerations

## Implementation

Questions to settle, first for validating $\Sigma$:

- `Gaussian<N>` requires symmetric positive *semi*definite, so singular
  covariances are valid. Which test accepts those and rejects indefinite
  matrices, with which tolerances: an exact symmetry check or a relative one;
  Cholesky (`LLT`), `LDLT`, or the smallest eigenvalue?
- `Eigen::LLT` reads only the lower triangle. What does that mean for a
  nonsymmetric input?
- Every operation that produces a new covariance re-checks it. Where does
  that check live so it's hard to forget? A free function the constructor
  calls, so the filters can reuse it after an update?
- Report failures with an exception, an assert, or `std::expected`?

Then for the density:

- `Pdf` and `LogPdf` for a singular $\Sigma$: refuse, or evaluate on the
  subspace the distribution lives in?
- Which factorization serves both the log-determinant and the quadratic form,
  and still works when $\Sigma$ is only semidefinite?

## Examples

## Exercises

:::{exercise} Note 1, Problem 2
:label: multivariate-gaussian-ex-note1-p2
:nonumber:

ROB 530 [lecture note 1][note1], Problem 2: uncorrelated jointly Gaussian
vectors are independent.
:::

:::{exercise} HW 1 §5
:label: multivariate-gaussian-ex-hw1-5
:nonumber:

ROB 530 [Homework 1][hw1], §5: which matrices have a unique Cholesky
factor. Compute the ones that do by hand.
:::

:::{exercise} Coding
:label: multivariate-gaussian-ex-coding-validation
:nonumber:

The matrices from HW 1 §1.B and §5 as test cases for the covariance check,
plus a singular positive semidefinite matrix and one that is nonsymmetric by
$10^{-12}$.
:::

## See also

- {ref}`gaussian-affine-transform`: the operation everything else builds on
- {ref}`gaussian-sampling`: drawing samples
- {ref}`gaussian-mle`: fitting the parameters to samples
- {ref}`gaussian-product`: multiplying densities, and the information form
- {ref}`mahalanobis-distance`: the quadratic form in the density's exponent
- {ref}`gaussian-marginal-conditional`: splitting a joint Gaussian
- {ref}`random-vector-moments`: which matrices are covariances
- {ref}`correlation`: uncorrelated vs. independent outside the Gaussian case

## References

- {cite:t}`murphy2022`, §3.2: the definition, the density, and the shape of
  the contours. The main starting point.
- {cite:t}`barfoot2024`, Ch. 2: Gaussian densities in estimation notation.
- {cite:t}`bishop2006`, §2.3: the classic treatment, including the geometry
  of the eigendecomposition of $\Sigma$.
- {cite:t}`barshalom2001`, Ch. 1: the probability review behind the tracking
  chapters.
- {cite:t}`petersen2012`, §8: identities, for checking results.
- {cite:t}`trefethen1997`, Lecture 23: Cholesky as a test for positive
  definiteness.
- Eigen, [Linear algebra and decompositions](https://eigen.tuxfamily.org/dox/group__TutorialLinearAlgebra.html):
  `LLT`, `LDLT`, and `SelfAdjointEigenSolver`.

[note1]: https://github.com/UMich-CURLY-teaching/UMich-ROB-530-public/blob/main/lecture-notes/01_Probability.pdf
[hw1]: https://github.com/UMich-CURLY-teaching/UMich-ROB-530-public/blob/main/homework/homework-01/NA568_HW1_W22.pdf
