# Non-Graphicality and Classification of Rota--Baxter Operators on Perfect Evolution Algebras

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue)](https://lean-lang.org/) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) [![unsolved-science PR #5017](https://img.shields.io/badge/unsolved--science-PR%20%235017-brightgreen.svg)](https://github.com/Okidoki9903/unsolved-science/pull/5017) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25542768.svg)](https://doi.org/10.5281/zenodo.25542768)

This package formally resolves **Question 39 Part 1** (`q:rb`) of:

> I. Kaygorodov, C. Martín González, and A. Viruel, *"Evolution algebras: a survey of results and a list of open problems"*, `arXiv:2610.22248` (October 2026).

Question 39 Part 1 asks to *"classify Rota--Baxter operators of arbitrary weight on perfect evolution algebras in terms of the graph and describe the variety of such operators."*

## Main Results

All theorems are formalized from first principles in standalone pure Lean 4 (`leanprover/lean4:v4.36.0`, `Init`-only, zero external imports, standard axioms only) in `EvolutionRotaBaxter.lean`:

1. **Exact Spectral Characterization of Rank-1 Weight-0 Operators (`rank1_weight0_iff`, `rank1_weight0_square_zero`):**
   Over any field $`K`$ with $`\operatorname{char} K \neq 2`$, a rank-1 linear map $`R(x) = \phi(x) v`$ ($`v \neq 0`$, $`\phi \neq 0`$) on an arbitrary $`n`$-dimensional perfect evolution algebra $`A`$ is a Rota--Baxter operator of weight $`0`$ if and only if $`v^2 = c v`$ for some $`c \in K^\times`$ and $`\phi(v \cdot x) = \frac{c}{2} \phi(x)`$ for all $`x \in A`$ (i.e., after rescaling $`v`$ to an idempotent, $`\phi`$ is a left eigenvector of $`L_v`$ with eigenvalue $`1/2`$). Every such operator automatically satisfies $`R^2 = 0`$ and generates a 1-dimensional line in $`\mathrm{RB}_0(A)`$.

2. **Complete Classification for the 1-Parameter Family of Symmetric $`K_2^\circ`$ Perfect Evolution Algebras (`symEvo_weight0_classification_line`, `symEvo_weight0_classification_trivial`, `symEvo_nonzero_weight_size2`, `symEvo_nonzero_weight_size8`):**
   For every $`a, b \in K`$ with $`a, b, a+b, a-b \neq 0`$ ($`\operatorname{char} K \neq 2`$) and $`\gamma = (a - b)(a + b)^{-1} \notin \{0, 1, -1\}`$:
   - At weight $`\lambda = 0`$: $`\mathrm{RB}_0(A(a, b))`$ is the exact 1-dimensional affine line $`\mathbb{A}^1_K`$ if $`2\gamma = 1`$ (equivalently $`a = 3b`$), and $`\{0\}`$ otherwise.
   - At arbitrary nonzero weight $`\lambda \neq 0`$: $`\mathrm{RB}_\lambda(A(a, b)) = \{0, -\lambda I\}`$ (exact cardinality $`2`$, even over algebraically closed fields) when $`2\gamma = 1`$, and consists of exactly $`8`$ pairwise distinct operators whenever $`2\gamma - 1 = c^2`$ with $`c \in K^\times`$.

3. **Complete Negative Resolution of Graphical Classification for All Weights (`non_graphicality_all_weights`):**
   Over every field $`K`$ with $`\operatorname{char} K \notin \{2, 3, 5\}`$, the two 2-dimensional perfect (in fact absolutely simple) evolution algebras $`A_1 = A(3, 1)`$ ($`\det = 8`$) and $`A_2 = A(3, -2)`$ ($`\det = 5`$) share the **exact same complete directed graph** $`K_2^\circ`$, yet:
   - for $`\lambda = 0`$: $`\mathrm{RB}_0(A_1) \cong \mathbb{A}^1_K`$ (dimension $`1`$), whereas $`\mathrm{RB}_0(A_2) = \{0\}`$ (dimension $`0`$, cardinality $`1`$);
   - for every $`\lambda \neq 0`$: $`|\mathrm{RB}_\lambda(A_1)| = 2`$, whereas $`|\mathrm{RB}_\lambda(A_2)| = 8`$.

   Thus, unlike automorphisms and derivations of perfect evolution algebras, the variety $`\mathrm{RB}_\lambda(A)`$ is **not** determined by the directed graph $`\Gamma(A)`$ for any weight $`\lambda \in K`$.

4. **All-Dimension Lifting (`non_graphicality_weight0_all_dim`):**
   For every dimension $`n \ge 2`$ and every field $`K`$ with $`\operatorname{char} K \notin \{2, 3, 5\}`$, the $`n`$-dimensional perfect evolution algebras $`A_1 \oplus K^{n-2}`$ and $`A_2 \oplus K^{n-2}`$ have identical directed graphs, yet $`\mathrm{RB}_0(A_1 \oplus K^{n-2})`$ contains a 1-dimensional line of nonzero operators while $`\mathrm{RB}_0(A_2 \oplus K^{n-2}) = \{0\}`$.

5. **Sharp Weight-0 Rigidity for Permutation-Graph Perfect Evolution Algebras (`perm_graph_weight0_rigidity`, `diag_weight0_rigidity`, `char3_twoCycle_nonzero_rb0`):**
   For every $`n`$-dimensional perfect evolution algebra with $`e_i^2 = c_i e_{\sigma(i)}`$ ($`c_i \neq 0`$, $`\sigma \in S_n`$), if $`2^L \neq 1`$ in $`K`$ for every cycle length $`L`$ of $`\sigma`$ (in particular in characteristic $`0`$ or $`2`$, and for all diagonal algebras $`K^n`$ in every characteristic), then $`\mathrm{RB}_0(A) = \{0\}`$. This condition is sharp: over $`\mathbb{F}_3`$ (where $`2^2 = 1`$), the 2-cycle $`e_0^2 = e_1, e_1^2 = e_0`$ has the nonzero weight-0 Rota--Baxter operator $`\operatorname{diag}(1, 2)`$.

## Verification

Run the standalone Python 3 verification script (standard library only, also invokes Lean 4):

```bash
python verify_all.py
```

Expected final line: `ALL CHECKS PASSED`.

## Files

- `EvolutionRotaBaxter.lean`: Complete standalone pure Lean 4 formalization (`v4.36.0`, `Init`-only).
- `lean-toolchain`: Toolchain pin (`leanprover/lean4:v4.36.0`).
- `verify_all.py`: Independent exact rational / finite-field verification, hygiene audit, and Lean 4 build/axiom check.
- `REPORT.md`: Detailed technical report of theorems, proofs, and verification summary.

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25542768](https://doi.org/10.5281/zenodo.25542768)
- **Concept DOI (all versions):** [10.5281/zenodo.25542767](https://doi.org/10.5281/zenodo.25542767)
- **Zenodo Record:** https://zenodo.org/record/25542768
