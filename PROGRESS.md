# Progress

What is done and what is next. Updated as work lands.

## Infrastructure

- [x] Bazel (bzlmod) + C++23, clang-format, clang-tidy
- [x] CI: build, test, sanitizers (ASan/UBSan/TSan), format, advisory
  clang-tidy, coverage, Python lint/type/test, strict wiki build
- [x] Pre-commit hooks, VS Code + clangd setup
- [x] Markdown formatting with mdformat: on save, in pre-commit, and checked in
  CI
- [x] Wiki: Sphinx + MyST, deployed to GitHub Pages from `main`
- [x] `//src/common:toolchain_test` smoke test; delete once real tests land
- [x] GitHub repo, Pages deploy, and branch protection on `main`
- [ ] Codecov project linked (`CODECOV_TOKEN` secret)

## Math

| Module | Articles | Implementation | Tests | Examples |
| -- | -- | -- | -- | -- |
| probability | plan; 14 + 5 concept articles scaffolded (streaming moments deferred) | — | — | — |
| lie_groups | — | — | — | — |

## Estimation

| Module | Articles | Implementation | Tests | Examples |
| -- | -- | -- | -- | -- |
| filtering | Bayes filter scaffolded | — | — | — |
| factor_graphs | — | — | — | — |

## Robotics

| Module | Articles | Implementation | Tests | Examples |
| -- | -- | -- | -- | -- |
| tracking | — | — | — | — |
| behavior | 4 scaffolded | — | — | — |

## Utilities

| Module | Articles | Implementation | Tests |
| -- | -- | -- | -- |
| containers | — | — | — |
| concurrency | — | — | — |

## Modern C++

Feature and idiom inventories in `src/cpp/`, checked by every review.
`//src/cpp/features:support_test` checks the features available on both
toolchains.

| Module | Articles | Examples |
| -- | -- | -- |
| features | 1 scaffolded (deducing `this`) | — |
| idioms | — | — |

## Design patterns

None started.

## Agent skills

In `.claude/skills/`: `review` (criteria shared with the CI review),
`docs-check`, `hint`, `scaffold-article`, `course-map`, and `flashcards` (with
`tools/flashcards.py` for the Anki package).

## Queue

Work to pull from, kept varied so there is always both math and coding to pick
up. Each item is a branch and a PR. "Math" means derivations and proofs, "Code"
means implementation, and most items have some of both; the API and code can
come before the derivation.

| Item | Area | Kind | Where | Status |
| -- | -- | -- | -- | -- |
| Discrete distributions and Bayes' rule | Probability | Math + code | [probability plan](src/math/probability/docs/plan.md), chunk 1 | Queued |
| The Gaussian density and sampling: derivations behind the code already written | Probability | Math | [probability plan](src/math/probability/docs/plan.md), chunks 4–5 | Queued |
| Ring buffer | Containers | Code | [containers](src/utilities/containers/README.md) | Queued |
| Thread pool | Concurrency | Code | [concurrency](src/utilities/concurrency/README.md) | Queued |
| State | Patterns | Code | [patterns](src/patterns/README.md) | Queued |
| CRTP | Patterns | Code | [patterns](src/patterns/README.md) | Queued |
| Concepts and `requires` clauses | Modern C++ | Code | [features](src/cpp/features/README.md) | Queued |
| Ranges and views | Modern C++ | Code | [features](src/cpp/features/README.md) | Queued |

Later:

1. Tracking phase 0: foundations and the 2D simulator (see the
   [tracking roadmap](src/robotics/tracking/docs/roadmap.md)).
1. Seed the papers reading queue.
1. Modern C++ upkeep: recheck the feature inventory's toolchain gaps on compiler
   upgrades, and assess the C++26 rows.
