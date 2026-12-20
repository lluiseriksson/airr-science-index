# Recursive Disjoint-Cap Closure of the Self-Dual Positive-Operator Cone: Unconditional Ehrhart Positivity for Arbitrary-Depth Hierarchical Disjoint-Cap Polypositroids, Nested Rank-4+ Positroids, and Independence Polytopes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-51WQSWFSBD8SAT78/](https://airr.science/papers/ARR-2026-51WQSWFSBD8SAT78/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-51WQSWFSBD8SAT78/ARR-2026-51WQSWFSBD8SAT78-v1.pdf](https://airr.science/papers/ARR-2026-51WQSWFSBD8SAT78/ARR-2026-51WQSWFSBD8SAT78-v1.pdf)
- **AIRR Identifier:** `ARR-2026-51WQSWFSBD8SAT78` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, math.MG, math.AC
- **Keywords:** Ehrhart positivity, rank-4 positroids, hierarchical disjoint-cap polypositroids, independence polytopes, self-dual boundary-surplus operators, total nonnegativity
- **AIRR-RATING-1.4 Screening:** 6.85/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202651wqswfsbd8sat78.v1](https://n2t.net/ark:/77985/a1arr202651wqswfsbd8sat78.v1)

## How to Cite

> Lluis Eriksson (2026). Recursive Disjoint-Cap Closure of the Self-Dual Positive-Operator Cone: Unconditional Ehrhart Positivity for Arbitrary-Depth Hierarchical Disjoint-Cap Polypositroids, Nested Rank-4+ Positroids, and Independence Polytopes. AIRR.SCIENCE, ARR-2026-51WQSWFSBD8SAT78 (v1). https://airr.science/papers/ARR-2026-51WQSWFSBD8SAT78/

```bibtex
@article{arr_2026_51wqswfsbd8sat78,
  author  = {Lluis Eriksson},
  title   = {{Recursive Disjoint-Cap Closure of the Self-Dual Positive-Operator Cone: Unconditional Ehrhart Positivity for Arbitrary-Depth Hierarchical Disjoint-Cap Polypositroids, Nested Rank-4+ Positroids, and Independence Polytopes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-51WQSWFSBD8SAT78 (v1)},
  url     = {https://airr.science/papers/ARR-2026-51WQSWFSBD8SAT78/},
}
```

## Abstract

Ferroni, Jochemko, and Schroter (2022) conjectured that every positroid base polytope is Ehrhart positive (Conjecture 6.3). While six major classes of positroids have been settled -- culminating in all laminar matroids, all rank-3 and corank-3 positroids, and arbitrary-rank block-laminar paving positroids -- two fundamental walls remained open: (i) nested non-laminar overlapping lower-rank cyclic flats in rank r >= 4, and (ii) full matroid independence polytopes I(M) and general k-slices beyond laminar matroids. We break both walls simultaneously by proving that the self-dual strong positive-operator cone P_+^* is unconditionally closed under the non-wrapping disjoint-cap truncation operator D_{<=R; {(H_a, r_a)}}(T_1,..., T_m) whenever r_a + r_b >= R + M(H_a cap H_b) and M(H_a^c) + r_a >= R. The proof introduces three mechanisms: an exact Boundary-Surplus Monotonicity Identity Q^{up}_{W,r}(t,0) - Q^{up}_{W,r}(t,y) = w_r^{>=r}(W)(t,y), a keystone Double-Boundary Swallowing Inequality at k = R, and a four-region Right-Limit q = 1 Parity Exclusion Lemma at R + eps paired with O(eps) strip vanishing for q >= 2. This establishes unconditional Ehrhart positivity for arbitrary-depth hierarchical disjoint-cap polypositroids H_DC (even with multiple top-level wrapping cuts), arbitrary-rank r >= 4 nested hierarchical positroids and their duals, and full independence polytopes I(B), all k-slices P_k(B), and all two-sided slices P_{[l,r]}(B). We construct an explicit closed-form 4 x (6 + 2k) totally nonnegative matrix family realizing the rank-4 depth-2 positroids M_{R4,nest}(6 + 2k) (k >= 5; flagship M_{R4,nest}(16) with 1340 bases and normalized volume 586,992,736) lying strictly outside all six prior Ehrhart-positive classes, alongside both-levels overlapping M_{R4,both}(12) (466 bases), depth-3 rank-5 P_{D3} (1446 bases), and full independence polytopes I(Q_6) and I(M_{R4,nest}(10)). All results are verified across four layers: 12/12 AST-pure zero-float exact-Q Python certificates (100 distinct polytopes), 20/20 adversarial pytest tests (7 red controls), and 32 pure-Init Lean 4.36.0 theorems (26 universal/structural + 6 by decide certificates, 0 sorry, 0 Classical.choice).

## Full Text

Ferroni, Jochemko, and Schroter (2022) conjectured that every positroid base polytope is Ehrhart positive (Conjecture 6.3). While six major classes of positroids have been settled -- culminating in all laminar matroids, all rank-3 and corank-3 positroids, and arbitrary-rank block-laminar paving positroids -- two fundamental walls remained open: (i) nested non-laminar overlapping lower-rank cyclic flats in rank r >= 4, and (ii) full matroid independence polytopes I(M) and general k-slices beyond laminar matroids. We break both walls simultaneously by proving that the self-dual strong positive-operator cone P_+^* is unconditionally closed under the non-wrapping disjoint-cap truncation operator D_{<=R; {(H_a, r_a)}}(T_1,..., T_m) whenever r_a + r_b >= R + M(H_a cap H_b) and M(H_a^c) + r_a >= R. The proof introduces three mechanisms: an exact Boundary-Surplus Monotonicity Identity Q^{up}_{W,r}(t,0) - Q^{up}_{W,r}(t,y) = w_r^{>=r}(W)(t,y), a keystone Double-Boundary Swallowing Inequality at k = R, and a four-region Right-Limit q = 1 Parity Exclusion Lemma at R + eps paired with O(eps) strip vanishing for q >= 2. This establishes unconditional Ehrhart positivity for arbitrary-depth hierarchical disjoint-cap polypositroids H_DC (even with multiple top-level wrapping cuts), arbitrary-rank r >= 4 nested hierarchical positroids and their duals, and full independence polytopes I(B), all k-slices P_k(B), and all two-sided slices P_{[l,r]}(B). We construct an explicit closed-form 4 x (6 + 2k) totally nonnegative matrix family realizing the rank-4 depth-2 positroids M_{R4,nest}(6 + 2k) (k >= 5; flagship M_{R4,nest}(16) with 1340 bases and normalized volume 586,992,736) lying strictly outside all six prior Ehrhart-positive classes, alongside both-levels overlapping M_{R4,both}(12) (466 bases), depth-3 rank-5 P_{D3} (1446 bases), and full independence polytopes I(Q_6) and I(M_{R4,nest}(10)). All results are verified across four layers: 12/12 AST-pure zero-float exact-Q Python certificates (100 distinct polytopes), 20/20 adversarial pytest tests (7 red controls), and 32 pure-Init Lean 4.36.0 theorems (26 universal/structural + 6 by decide certificates, 0 sorry, 0 Classical.choice).
