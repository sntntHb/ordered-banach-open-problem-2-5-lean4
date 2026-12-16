# Technical Report: Negative Resolution of Open Problem 2.5 (FORM-20522 Part 2)

## Target Problem

- **Source:** Jochen Glück, *Increasing sequences in ordered Banach spaces – New theorems and open problems*, J. Math. Anal. Appl. **551**(2) (2025), 129694 (`arXiv:2409.19768`, DOI: `10.1016/j.jmaa.2025.129694`).
- **Specific Open Problem:** Open Problem 2.5 (`op:oc-norm`) — strictly disjoint from Open Problem 3.2 (PR #4977) and Section 6 weakly convergent nets (PR #2368).
  - **Open Problem 2.5:** Let $X$ be an ordered Banach space and assume that every increasing net in $X$ that has a supremum $`x \in X`$ is norm convergent to $x$. Does it follow that $X$ satisfies the equivalent assertions of Theorem 2.1 (i.e., the Levi property)?
  - **Companion Question (Section 2, following Lemma 2.8):** Does there exist an ordered Banach space with a normal cone containing an increasing net that has a minimal upper bound but no smallest upper bound (supremum)?
- **Resolution Status:** `SOLVED_COMPLETE` (Open Problem 2.5 resolved negatively via an explicit counterexample; companion normal-cone question resolved affirmatively by the same space).

## Mathematical Proof Summary

Define the closed subspace $`X \subseteq \ell^\infty`$ (`SplitLimit`) consisting of bounded sequences $`(a, b, x_0, x_1, \dots)`$ satisfying the closed linear constraint

$$\lim_{k \to \infty} x_k = a + b,$$

with the $`\ell^\infty`$ supremum norm and the coordinatewise positive cone $`X_+ = \{(a, b, x) \in X : a \ge 0,\; b \ge 0,\; \forall k,\; x_k \ge 0\}`$.

1. **Banach space and cone properties (`SplitLimit.space`, `isNormalCone`, `isGeneratingCone`):**
   - Completeness follows from completeness of $`\ell^\infty`$ together with an $`\varepsilon / 4`$ four-term triangle inequality preserving $`\lim_{k \to \infty} x_k = a + b`$.
   - $`X_+`$ is norm-closed, pointed, normal with constant $C = 1$, and generating via the order unit $`e = (\tfrac{1}{2}, \tfrac{1}{2}, 1, 1, \dots)`$: every $`x \in X`$ decomposes as $`x = (2\|x\|e + x) - 2\|x\|e`$ with both summands in $`X_+`$.
2. **Every increasing net with a supremum converges in norm (`SplitLimit.everyIncreasingNetWithSupConverges`):**
   - For any directed set $J$ (universe-polymorphic in `v`) and any increasing net $`f : J \to X`$ with supremum $`h = (\alpha, \beta, y) \in X`$:
     - Perturbing $`(\alpha, \beta) \mapsto (s_a, \beta + (\alpha - s_a))`$ preserves the tail limit $`\alpha + \beta`$ and yields an upper bound of $f$, forcing $`\alpha = s_a := \sup_j a^{(j)}`$ (`sup_coord_near_0`). Symmetrically, $`\beta = s_b := \sup_j b^{(j)}`$ (`sup_coord_near_1`).
     - Perturbing a single tail coordinate $`y_k \mapsto s_k := \sup_j x^{(j)}_k`$ preserves the tail limit $`\alpha + \beta`$ and yields an upper bound of $f$, forcing $`y_k = s_k`$ (`sup_coord_near_tail`).
     - Given $`\varepsilon > 0`$, choose $`j_a \in J`$ with $`\alpha - a^{(j_a)} < \varepsilon / 8`$ and $`\beta - b^{(j_a)} < \varepsilon / 8`$, so $`(\alpha + \beta) - (a^{(j_a)} + b^{(j_a)}) < \varepsilon / 4`$. Pick $`K \in \mathbb{N}`$ so that for all $`k \ge K`$, $`|y_k - (\alpha + \beta)| < \varepsilon / 4`$ and $`|x^{(j_a)}_k - (a^{(j_a)} + b^{(j_a)})| < \varepsilon / 4`$. By directedness over $k < K$ (`directed_fin_bound`), pick $`j^* \succeq j_a`$ with $`y_k - x^{(j^*)}_k < \varepsilon / 2`$ for all $k < K$. Then for all $`j \succeq j^*`$ and every coordinate $`n \in \mathbb{N}`$, $`|f(j)_n - h_n| \le \tfrac{3}{4}\varepsilon`$, hence $`\|f(j) - h\| \le \tfrac{3}{4}\varepsilon < \varepsilon`$.
3. **Failure of the Levi property (`not_hasLeviProperty`, `not_hasLeviPropertyAbove`):**
   - The increasing sequence $`y^{(n)} = (0, 0, \mathbf{1}_{< n})`$ lies in $[0, e]$ and satisfies $`\|y^{(n+1)} - y^{(n)}\| = 1`$ for all $n$, hence is not Cauchy and not norm convergent.
4. **Distinct minimal upper bounds without supremum (`minUB1_isMinimal`, `minUB2_isMinimal`, `seqCounter_no_supremum`):**
   - Both $`u_1 = (1, 0, 1, 1, \dots)`$ and $`u_2 = (0, 1, 1, 1, \dots)`$ are minimal upper bounds of $`(y^{(n)})`$ in $X$, with $`u_1 \ne u_2`$. Hence $`(y^{(n)})`$ has no supremum in $X$, despite $`X_+`$ being normal and generating.

## Formalization & Verification

- **File:** `OpenProblem25.lean` (3,962 lines, standalone pure Lean 4 `v4.36.0`, `Init`-only, zero external imports).
- **Self-contained foundation:** Complete first-principles constructions of $`\mathbb{Q}`$, $`\mathbb{R}`$ (Cauchy completion, Archimedean property, Cauchy completeness, `Real.exists_sSup`), `OrderedBanachSpace`, `LInf`, `DirectedSet`, and `SplitLimit`.
- **Main theorems and `#print axioms` output:**
  - `OrderedBanachOpenProblem25.open_problem_2_5_counterexample`: `[propext, Classical.choice, Quot.sound]`
  - `OrderedBanachOpenProblem25.normal_cone_minimal_upper_bound_without_supremum`: `[propext, Classical.choice, Quot.sound]`
- **Compile time:** ~4.1s on Lean `v4.36.0` (zero errors, zero warnings).
- **Independent Python verification:** `verify_all.py` (stdlib-only) passes all rational algebra checks, file hygiene checks, Lean 4 compilation, and axiom verification.
