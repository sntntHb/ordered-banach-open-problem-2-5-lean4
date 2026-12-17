# Negative Resolution of Open Problem 2.5 (`op:oc-norm`) in Ordered Banach Spaces

[![Verify Lean 4](https://github.com/sntntHb/ordered-banach-open-problem-2-5-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/ordered-banach-open-problem-2-5-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25311548.svg)](https://doi.org/10.5281/zenodo.25311548)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234979-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4979)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Problem Statement

From Jochen Glück, *"Increasing sequences in ordered Banach spaces – New theorems and open problems"*, J. Math. Anal. Appl. **551**(2) (2025), 129694 (`arXiv:2409.19768`, DOI: `10.1016/j.jmaa.2025.129694`), **Open Problem 2.5** (`\label{op:oc-norm}`):

> Let $X$ be an ordered Banach space and assume that every increasing net in $X$ that has a supremum $`x \in X`$ is norm convergent to $x$. Does it follow that $X$ satisfies the equivalent assertions of Theorem 2.1 (i.e., the Levi property)?

We also resolve Glück's companion question in Section 2 (immediately following Lemma 2.8), which asks whether there exists an ordered Banach space $X$ with a **normal cone** containing an increasing net that has a minimal upper bound but no smallest upper bound (supremum).

**Answer to Open Problem 2.5:** **No.**
**Answer to the companion normal-cone question:** **Yes** (the same space provides an explicit counterexample).

## Counterexample Construction

Let $c$ denote the real Banach space of convergent real sequences with the supremum norm, and define the closed hyperplane

$$X := \Big\{ (a, b, x) \in \mathbb{R} \times \mathbb{R} \times c \;\Big|\; \lim_{k \to \infty} x_k = a + b \Big\}$$

endowed with the supremum norm $`\|(a, b, x)\| = \max(|a|, |b|, \sup_{k \ge 0} |x_k|)`$ and the coordinatewise positive cone

$$X_+ := \Big\{ (a, b, x) \in X \;\Big|\; a \ge 0,\; b \ge 0,\; x_k \ge 0 \ \forall k \ge 0 \Big\}.$$

1. **Ordered Banach space with normal, generating cone:** $X$ is a closed subspace of $`\ell^\infty`$ (via indexing $`(a, b, x_0, x_1, \dots)`$), and $`X_+`$ is closed, pointed, **normal** with constant $C = 1$, and **generating** with order unit $`e = (\tfrac{1}{2}, \tfrac{1}{2}, 1, 1, \dots)`$.
2. **Every increasing net with a supremum converges in norm:** Let $`(a^{(j)}, b^{(j)}, x^{(j)})_{j \in J}`$ be an increasing net in $X$ with supremum $`h = (\alpha, \beta, y) \in X`$.
   - Setting $`s_a = \sup_j a^{(j)} \le \alpha`$, the vector $`u = (s_a, \beta + (\alpha - s_a), y)`$ lies in $X$ and dominates the net, so $`h \le u`$ yields $`\alpha = s_a`$. Symmetrically, $`\beta = s_b := \sup_j b^{(j)}`$.
   - For each $`k \ge 0`$, setting $`s_k = \sup_j x^{(j)}_k \le y_k`$ and modifying only the $k$-th tail entry of $h$ to $`s_k`$ preserves the limit $`\alpha + \beta`$ and dominates the net, so $`y_k = s_k`$.
   - Given $`\varepsilon > 0`$, choose $`j_a \in J`$ so that $`\alpha - a^{(j_a)} < \varepsilon / 8`$ and $`\beta - b^{(j_a)} < \varepsilon / 8`$; then the tail limits differ by less than $`\varepsilon / 4`$. Choosing $K$ so that both $`y_k`$ and $`x^{(j_a)}_k`$ are within $`\varepsilon / 4`$ of their respective limits for $`k \ge K`$, and using directedness of $J$ to bring the finitely many coordinates $k < K$ within $`\varepsilon / 2`$, yields $`\|h - (a^{(j)}, b^{(j)}, x^{(j)})\| \le \tfrac{3}{4}\varepsilon < \varepsilon`$ for all sufficiently large $`j \in J`$.
3. **Failure of the Levi property and distinct minimal upper bounds:** The increasing order-bounded sequence $`y^{(n)} = (0, 0, \underbrace{1, \dots, 1}_{n}, 0, 0, \dots) \in [0, e]`$ satisfies $`\|y^{(n+1)} - y^{(n)}\| = 1`$ for every $n$, so it does not converge in norm. Moreover, $`u_1 = (1, 0, 1, 1, \dots)`$ and $`u_2 = (0, 1, 1, 1, \dots)`$ are distinct minimal upper bounds of $`(y^{(n)})`$ in $X$, so $`(y^{(n)})`$ has no supremum in $X$.

## Files

- `OpenProblem25.lean` — Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) formalization constructing $`\mathbb{Q}`$, $`\mathbb{R}`$, `OrderedBanachSpace`, $`\ell^\infty`$, `DirectedSet`, `SplitLimit`, and proving:
  - `OrderedBanachOpenProblem25.open_problem_2_5_counterexample`
  - `OrderedBanachOpenProblem25.normal_cone_minimal_upper_bound_without_supremum`
- `lean-toolchain` — `leanprover/lean4:v4.36.0`
- `verify_all.py` — Portable standard-library-only verification script (rational algebra checks, hygiene checks, Lean 4 compilation and axiom audit).
- `REPORT.md` — Technical report.

## Verification

```bash
python verify_all.py
```

Or compile directly with Lean `v4.36.0`:

```bash
lean OpenProblem25.lean
```
