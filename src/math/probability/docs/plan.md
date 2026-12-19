(probability-plan)=

# Probability plan

The plan for the probability module: the foundations that ROB 530 starts with,
then the Gaussian work in tracking phase 0 (see {ref}`tracking-roadmap`). It
lists topics, decisions made so far, and questions to work through. The
derivations and the code are left to be worked out.

## Goal

A fixed-dimension multivariate Gaussian type that the simulator, the Kalman
filters, gating, and the evaluation metrics can all share, built on a small set
of foundations: discrete distributions for the histogram filter, expectation,
and the moments of random vectors. Each topic below gets an article and its own
tests. Where a topic can be checked in code, it is, so that little ends up as
pure concept pages.

## Decisions so far

- **A class with methods** (e.g. `Gaussian::Sample`). Which operations end up as
  members and which as free functions is decided as the work goes.
- **Covariance form first.** The information form may come later behind a
  strategy, so the public interface shouldn't assume how the parameters are
  stored.
- **Covariances are symmetric positive semidefinite.** Singular (rank-deficient)
  covariances are valid, so every operation either works for them or handles the
  rank deficiency explicitly. Each article's Implementation section records
  which.
- **Validate the invariant.** Check it on construction, and again after every
  operation that produces a new covariance.
- **No caching** of factorizations for now.
- **Fixed dimensions**, known at compile time.
- **Header-only**, since the class is templated on its dimension.
- **The caller owns the RNG.** `Sample` takes a generator by reference,
  constrained by `std::uniform_random_bit_generator`.

## API

What `Gaussian<N>` offers or will offer, and the work chunk each belongs to.
Whether the planned operations are members or free functions is still open (see
Open questions). Signatures are sketches. "Implemented" means the code and its
tests exist; the derivation behind it may still be to write.

| Operation | Purpose | Chunk | Status |
| -- | -- | -- | -- |
| Constructor | Validates $\Sigma$; throws if invalid | 4 | Implemented |
| `Mean()`, `Covariance()` | Accessors | — | Implemented |
| `Fit(samples)` | Sample mean and covariance | 3, 7 | Implemented |
| `Sample(rng)` | One draw | 5 | Implemented |
| `SampleN(rng, n)` | $n$ draws, factoring $\Sigma$ once | 5 | Implemented |
| `Pdf(x)` | Density | 4 | Implemented |
| `std::formatter` | `std::format` and test output | — | Implemented |
| `LogPdf(x)` | Log-density, stable in high dimensions | 4 | Planned |
| `SquaredMahalanobis(x)` | Gating, NEES/NIS, ellipses | 8 | Planned |
| `Transform(F, b)` | Affine map; returns `Gaussian<M>` for an $M \times N$ matrix $F$ | 6 | Planned |
| `Marginal<Offset, K>()` | Marginal of $K$ consecutive components; returns `Gaussian<K>` | 9 | Planned |
| `Condition<Offset, K>(y)` | Conditional given observed components $y$; returns `Gaussian<N - K>` | 9 | Planned |
| `Product(other)` | Product of two densities over the same variable, renormalized (fusion) | 10 | Planned |

## Articles

Articles with code sit in this module's `docs/`. Pure math goes in the wiki's
`docs/concepts/`. Each article's References section says where to start reading
for that topic.

Proofs use the `{prf:theorem}` and `{prf:proof}` directives. Prove by default:
the proofs are also practice. Cite only results whose proofs need machinery
beyond this module, such as measure theory. Each article's Derivation section
lists its results under "To prove".

| Article | Covers |
| -- | -- |
| {ref}`discrete-distribution` | Axioms, joint, marginal, and conditional tables, independence; the belief type of the histogram filter |
| {ref}`bayes-rule` | Total probability, Bayes' rule, the evidence as a normalizer, sequential updates |
| {ref}`expectation` | Expectation, variance, and the laws of total expectation and variance, for scalars |
| {ref}`random-vector-moments` | Expectation of vectors and matrices, the covariance identity, which matrices are covariances, and sample estimates (`Fit`); not Gaussian-specific |
| {ref}`correlation` | The correlation coefficient and matrix; uncorrelated vs. independent |
| {ref}`multivariate-gaussian` | Definition, parameterizations, rank-deficient cases, evaluating the log-pdf, and how the class represents and validates $\Sigma$ |
| {ref}`gaussian-sampling` | The factorization, choosing $A$, RNG design, validation |
| {ref}`gaussian-affine-transform` | Moments and closure; sums of independent Gaussians as a special case |
| {ref}`gaussian-mle` | Maximum-likelihood mean and covariance; why `Fit` is the best Gaussian fit |
| {ref}`mahalanobis-distance` | Definition, its distribution, and its uses: gating, NEES/NIS, ellipses |
| {ref}`gaussian-marginal-conditional` | The partitioned results, and the link to the Kalman update |
| {ref}`gaussian-product` | Products of densities, the information form, and fusion |
| {ref}`monte-carlo-propagation` | Pushing samples through $g(x)$; the polar "banana" |
| {ref}`streaming-moments` | Welford's update and merging summaries of separate data sets (deferred) |
| {ref}`cholesky-factorization` | Existence, the algorithm, stability (concept; Eigen computes it) |
| {ref}`eigendecomposition` | The spectral theorem, definiteness, and the shape of the contours (concept, brief) |
| {ref}`matrix-calculus` | Derivatives with respect to vectors and matrices, for the MLE (concept) |
| {ref}`chi-squared-distribution` | Needed by the Mahalanobis article (concept) |
| {ref}`characteristic-function` | One route to the closure proofs; optional if the definition of a Gaussian vector makes them easy (concept) |

## Course alignment

ROB 530 ({cite:t}`ghaffari2022`) homework 1 and lecture note 1 cover the
foundations and parts of the Gaussian chunks. Each problem is listed in an
article's Exercises, linked rather than copied.

| ROB 530 | Article |
| -- | -- |
| HW 1 §1.A: linearity of expectation | {ref}`random-vector-moments` |
| HW 1 §1.B: valid covariances | {ref}`random-vector-moments` |
| HW 1 §1.C: combining sample statistics | {ref}`streaming-moments` (deferred) |
| HW 1 §1.D(a): complements of independent events | {ref}`discrete-distribution` |
| HW 1 §1.D(b), §6: affine maps of Gaussians | {ref}`gaussian-affine-transform` |
| HW 1 §2.A, §3: Bayes' rule | {ref}`bayes-rule` |
| HW 1 §2.B, §2.C: the Bayes filter, circular world (code) | {ref}`bayes-filter` |
| HW 1 §4: conditional vs. marginal variance | {ref}`gaussian-marginal-conditional` |
| HW 1 §5: Cholesky by hand | {ref}`multivariate-gaussian`, {ref}`cholesky-factorization` |
| Note 1, Problem 1: uncorrelated but dependent | {ref}`correlation` |
| Note 1, Problem 2: uncorrelated Gaussians are independent | {ref}`multivariate-gaussian` |
| Note 1, Problem 3: the information form | {ref}`gaussian-product` |
| Note 1, Example 2 and §5: marginals, conditionals, confidence ellipses (code) | {ref}`gaussian-marginal-conditional`, {ref}`mahalanobis-distance` |

## Work chunks

Each chunk is one branch and one PR, sized to a day or two of work. A chunk is
done when its articles' derivations are written, its code and tests pass, its
exercises are worked, and `PROGRESS.md` is updated. Within a chunk, the API and
code can come before the derivation. Chunks are listed in the suggested order.

| # | Chunk | Articles | Code | Exercises |
| -- | -- | -- | -- | -- |
| 1 | Distributions and Bayes' rule | {ref}`discrete-distribution`, {ref}`bayes-rule` | A distribution type: marginalize, condition, Bayes update | HW 1 §1.D(a), §2.A, §3 |
| 2 | The Bayes filter | {ref}`bayes-filter` | Histogram filter in `filtering`; the circular world in `examples/` | HW 1 §2.B, §2.C |
| 3 | Expectation and moments | {ref}`expectation`, {ref}`random-vector-moments`, {ref}`correlation`, {ref}`eigendecomposition` | Expectations over the distribution type; `Fit` (implemented); a correlation matrix; the $X$, $X^2$ test | HW 1 §1.A, §1.B; note 1, Problem 1 |
| 4 | The Gaussian density | {ref}`multivariate-gaussian`, {ref}`cholesky-factorization` | The covariance check the constructor calls; `Pdf` (implemented); `LogPdf` | HW 1 §5; note 1, Problem 2 |
| 5 | Sampling | {ref}`gaussian-sampling` | `Sample`, `SampleN` (implemented); the round-trip tolerance | — |
| 6 | Affine transforms | {ref}`gaussian-affine-transform` | `Transform` | HW 1 §1.D(b), §6 |
| 7 | Maximum likelihood | {ref}`gaussian-mle`, {ref}`matrix-calculus` | `Fit` (implemented) | — |
| 8 | Mahalanobis distance | {ref}`mahalanobis-distance`, {ref}`chi-squared-distribution` | `SquaredMahalanobis`; a confidence-ellipse example | Note 1, §5 |
| 9 | Marginals and conditionals | {ref}`gaussian-marginal-conditional` | `Marginal`, `Condition` | HW 1 §4; note 1, Example 2 |
| 10 | Products of Gaussians | {ref}`gaussian-product` | `Product` | Note 1, Problem 3 |
| 11 | Monte Carlo propagation | {ref}`monte-carlo-propagation` | The banana example | — |

Chunks 1–2 cover the start of ROB 530 and don't depend on the Gaussian work.
Chunk 9 is the one Homework 2 (Kalman filtering) leans on most.

## Validation

- The sample mean and covariance converge to $\mu$ and $\Sigma$. What rate
  should you expect, and how do you turn that into a test tolerance that doesn't
  flake?
- Squared Mahalanobis distances of samples follow the distribution from
  {ref}`mahalanobis-distance`: NEES in miniature.
- Affine transforms checked against transformed samples.
- Fixed seeds throughout.

## Figures

Sample clouds with covariance ellipses, and the banana (later compared against
linearization and the unscented transform). How to generate them is decided when
the first one is due.

## Reading

All of these are in `docs/references.bib` and cited from the articles'
References sections, with a pointer to the relevant part.

- Bar-Shalom, Li, Kirubarajan, *Estimation with Applications to Tracking and
  Navigation*, Ch. 1 (owned): its review of probability covers Gaussian random
  vectors, conditioning of jointly Gaussian vectors, and the chi-squared
  distribution, in the notation the later tracking chapters use.
- Murphy, *Probabilistic Machine Learning: An Introduction*, Ch. 3 (free
  online): the multivariate normal, linear Gaussian systems, marginals and
  conditionals. The main starting point.
- Barfoot, *State Estimation for Robotics*, 2nd ed., Ch. 2 (free PDF): a
  probability primer aimed at estimation, with joint, marginal, and conditional
  Gaussians via Schur complements, linear transforms, and Mahalanobis distance.
- Bishop, *Pattern Recognition and Machine Learning*, §2.3 and §11.1.1 (free
  PDF): the classic treatment of Gaussian properties, and sampling from standard
  distributions.
- Trefethen & Bau, *Numerical Linear Algebra*, Lecture 23: Cholesky
  factorization, why it exists for symmetric positive definite matrices, and why
  it's stable.
- Blitzstein & Hwang, *Introduction to Probability*, 2nd ed. (free to read
  online, not downloadable): moment-generating functions and the multivariate
  normal (§7.5). The gentlest route to proving closure under affine maps.
- Devroye, *Non-Uniform Random Variate Generation* (free): only if you write
  your own uniform-to-normal step (Box–Muller, the polar method).
- Petersen & Pedersen, *The Matrix Cookbook*, §8 (free): Gaussian identities,
  for checking rather than learning.
- Thrun, Burgard, Fox, *Probabilistic Robotics*, Ch. 2 (owned or library):
  Bayes' rule and the Bayes filter, the ROB 530 textbook.
- ROB 530 lecture note 1 (free): a compact review of the foundations and the
  Gaussian results, with the homework that the articles' Exercises cite.

For sampling: start with Murphy §3.2 or Barfoot §2.2 for the claims, then
Trefethen & Bau for the factorization. Bar-Shalom Ch. 1 is the natural companion
for the Mahalanobis, chi-squared, and conditioning articles.

## Deferred

- Streaming and merged moments ({ref}`streaming-moments`): `Fit` makes two
  passes over the samples until one-pass or merged estimates are needed
- Information form (and the strategy that selects it)
- Caching the factorization
- Dynamic dimensions
- Gaussian mixtures (IMM, GM-PHD)
- Linearization and the unscented transform (phase 3)
- Entropy and KL divergence (for mixture reduction, later)
- Principal component analysis (the eigendecomposition of $\Sigma$; ties into
  covariance ellipses)

## Open questions

- Member vs. free functions, especially for transforms and conditioning.
- The constructor's check doesn't match the decision yet: `Eigen::LLT` succeeds
  only for positive *definite* matrices, so it rejects singular covariances, and
  it reads only the lower triangle, so it never checks symmetry. Chunk 4
  ({ref}`multivariate-gaussian`) replaces it.
- How should validation failures be reported: an exception (current), an assert,
  or a factory returning `std::expected`? Also worked in
  {ref}`multivariate-gaussian`.
