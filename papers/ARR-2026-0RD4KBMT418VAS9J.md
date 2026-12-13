# Universal 2x2 Determinant Multiplicativity and Adjugate-Cofactor Identities, Arbitrary-Graph Cut-Edge Bounds, and Dyadic-Placement Subdivision in Lean 4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0RD4KBMT418VAS9J/](https://airr.science/papers/ARR-2026-0RD4KBMT418VAS9J/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0RD4KBMT418VAS9J/ARR-2026-0RD4KBMT418VAS9J-v2.pdf](https://airr.science/papers/ARR-2026-0RD4KBMT418VAS9J/ARR-2026-0RD4KBMT418VAS9J-v2.pdf)
- **AIRR Identifier:** `ARR-2026-0RD4KBMT418VAS9J` (`v2`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Computer and information sciences
- **Keywords:** Valiant algebraic hierarchy, VP vs VNP, VBP vs VF, graph state sums, grid isoperimetry, algebraic branching programs, dyadic scale placement, weighted centroid graph minors
- **AIRR-RATING-1.4 Screening:** 3.07/10 (3★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24648121](https://doi.org/10.5281/zenodo.24648121) · **ARK:** [ark:/77985/a1arr20260rd4kbmt418vas9j.v2](https://n2t.net/ark:/77985/a1arr20260rd4kbmt418vas9j.v2)

## How to Cite

> Lluis Eriksson (2026). Universal 2x2 Determinant Multiplicativity and Adjugate-Cofactor Identities, Arbitrary-Graph Cut-Edge Bounds, and Dyadic-Placement Subdivision in Lean 4. AIRR.SCIENCE, ARR-2026-0RD4KBMT418VAS9J (v2). https://airr.science/papers/ARR-2026-0RD4KBMT418VAS9J/ https://doi.org/10.5281/zenodo.24648121

```bibtex
@article{arr_2026_0rd4kbmt418vas9j,
  author  = {Lluis Eriksson},
  title   = {{Universal 2x2 Determinant Multiplicativity and Adjugate-Cofactor Identities, Arbitrary-Graph Cut-Edge Bounds, and Dyadic-Placement Subdivision in Lean 4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0RD4KBMT418VAS9J (v2)},
  url     = {https://airr.science/papers/ARR-2026-0RD4KBMT418VAS9J/},
  doi     = {10.5281/zenodo.24648121},
}
```

## Abstract

Upgrades ARR-2026-0RD4KBMT418VAS9J v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/ValiantHierarchyCore.lean, 5/5 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an AST-clean (0/0/0) stdlib-only exact-Z/Q Python verifier (src/verify_valiant_v2.py, 4/4 pytest -W error).

## Full Text

Universal 2 × 2 Determinant Multiplicativity and
Adjugate-Cofactor Identities, Arbitrary-Graph Cut-Edge Bounds,
and Dyadic-Placement Subdivision in Lean 4
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
2026-12-05
AIRR.SCIENCE
ARR-2026-0RD4KBMT418VAS9J v2 [Computer and information sciences] 2026-12-
Abstract
Version 2 upgrades ARR-2026-0RD4KBMT418VAS9J v1 to a standalone, zero-import, univer-
sally quantified Lean 4.36.0 mechanization (lean/ValiantHierarchyCore.lean, 5/5 audited
public theorems: 4 core theorems + 1 finite-sum monotonicity lemma, 0 sorry, 0 warnings
under -DwarningAsError=true, 0 custom axioms) paired with an AST-clean (0/0/0) stdlib-
only exact-Z Python verifier (src/verify_valiant_v2.py, 4/4 pytest -W error). Accom-
panying foundational algebraic-complexity primitives related to Valiant’s algebraic hierarchy
[2, 1], we prove universally in Lean 4: (1) exact 2 × 2 integer determinant multiplicativity
det(MN) = det(M) det(N); (2) the 2 × 2 adjugate-cofactor identity M adj(M) = det(M)I2;
(3) an arbitrary-n finite-graph cut-edge bound proving total directed cut edges never exceed
total vertex degree sum; and (4) exact dyadic-placement grid subdivision at arbitrary scale
k ∈N.
1
Introduction and Formal-vs-Computational Scope
Determinant multiplicativity, cofactor-adjugate identities, graph cut inequalities, and dyadic in-
terval decompositions are core finite-dimensional algebraic and combinatorial primitives in alge-
braic complexity [2, 1].
Remark 1.1 (Scope Calibration). Every universal theorem in Section 2 is machine-checked
directly in standalone Lean 4.36.0 (lean/ ValiantHierarchyCore. lean , 5/5 audited public theo-
rems). Lean proves exact 2 × 2 determinant/adjugate laws, arbitrary-graph cut-edge bounds, and
dyadic subdivision universally; asymptotic algebraic-complexity class separations (such as VP vs.
VNP) are cited only as motivating literature context [2, 1] and are not proved here. Concrete
exact-Z matrix checks, all 64 vertex cuts of K6, and dyadic scales k ∈[0, 7] are verified in
src/ verify_ valiant_ v2. py .
2
Universally Quantified Lean 4 Theorems
Inside namespace ValiantHierarchyCore, we define 2 × 2 integer matrices Mat2 with det2, mul2,
adj2, arbitrary-dimension finite sums sumNat, and graph cut indicators cutInd, adjInd.
Theorem 2.1 (Universal 2×2 Determinant Multiplicativity and Adjugate Identity). Formalized
as det2_ mul and mul2_ adj2_ eq_ det2_ id : for all M, N ∈Z2×2,
det(MN) = det(M) det(N),
M adj(M) = det(M) I2.
1


Theorem 2.2 (Universal Arbitrary-Graph Cut-Edge Upper Bound). Formalized as cut_ edges_
le_ total_ deg (via sumNat_ le ): for every n ∈N, any graph adjacency predicate Adj : Fin n →
Fin n →Bool, and any vertex cut S : Fin n →Bool, the total number of directed edges crossing
S is bounded above by the total sum of vertex degrees.
Theorem 2.3 (Universal Dyadic-Placement Subdivision). Formalized as dyadic_ placement_
subdivision : for every scale k ∈N and cell index j < 2k, the two child indices 2j and 2j + 1 are
distinct and strictly bounded by 2k+1.
3
Exact-Z Verification and Reproducibility
All
5
public
Lean
theorems
compile
under
lean -DwarningAsError=true
on
lean/
ValiantHierarchyCore.lean
with
zero
warnings
and
zero
custom
axioms
(audited
in
data/lean_axioms_audit.txt).
Table 1 summarizes the companion stdlib-only exact-Z suite
(src/verify_valiant_v2.py, tests/test_valiant_v2.py, AST 0/0/0, 4/4 pytest -W error).
Table 1: Summary of exact-Z verification checks for ARR-2026-0RD4KBMT418VAS9J v2.
Verification Component
Exact Result
Artifact
2 × 2 determinant & ad-
jugate
25 matrix-pair product checks + 5 adjugate
identities
Thm. 2.1 + Python
Complete graph K6 cuts
All 64 vertex cuts verified ≤30 directed edges
Thm. 2.2 + Python
Dyadic subdivisions
All 255 cells across scales k ∈[0, 7] split cleanly
Thm. 2.3 + Python
References
[1] Peter Bürgisser. Completeness and Reduction in Algebraic Complexity Theory. Springer, 2000.
[2] Leslie G. Valiant. Completeness classes in algebra. In Proceedings of the 11th Annual ACM
Symposium on Theory of Computing (STOC), pages 249–261, 1979.
2
