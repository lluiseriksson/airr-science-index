# Self-Contained Uniform All-N (N >= 11) Infinite-Volume Mass Gaps, Reflection Positivity, and Gibbs Uniqueness on Four-Dimensional D4 SU(N) Heat-Kernel Yang-Mills Below C0 = 3

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5TJCG3TPCX8D7S03/](https://airr.science/papers/ARR-2026-5TJCG3TPCX8D7S03/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5TJCG3TPCX8D7S03/ARR-2026-5TJCG3TPCX8D7S03-v2.pdf](https://airr.science/papers/ARR-2026-5TJCG3TPCX8D7S03/ARR-2026-5TJCG3TPCX8D7S03-v2.pdf)
- **AIRR Identifier:** `ARR-2026-5TJCG3TPCX8D7S03` (`v2`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** lattice Yang-Mills, mass gap, SU(N) heat-kernel action, Dobrushin-Shlosman uniqueness, random matrix moments, Witten-Schrodinger spectral gap
- **AIRR-RATING-1.4 Screening:** 5.78/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265tjcg3tpcx8d7s03.v2](https://n2t.net/ark:/77985/a1arr20265tjcg3tpcx8d7s03.v2)

## How to Cite

> Lluis Eriksson (2026). Self-Contained Uniform All-N (N >= 11) Infinite-Volume Mass Gaps, Reflection Positivity, and Gibbs Uniqueness on Four-Dimensional D4 SU(N) Heat-Kernel Yang-Mills Below C0 = 3. AIRR.SCIENCE, ARR-2026-5TJCG3TPCX8D7S03 (v2). https://airr.science/papers/ARR-2026-5TJCG3TPCX8D7S03/

```bibtex
@article{arr_2026_5tjcg3tpcx8d7s03,
  author  = {Lluis Eriksson},
  title   = {{Self-Contained Uniform All-N (N >= 11) Infinite-Volume Mass Gaps, Reflection Positivity, and Gibbs Uniqueness on Four-Dimensional D4 SU(N) Heat-Kernel Yang-Mills Below C0 = 3}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5TJCG3TPCX8D7S03 (v2)},
  url     = {https://airr.science/papers/ARR-2026-5TJCG3TPCX8D7S03/},
}
```

## Abstract

Upgrades ARR-2026-5TJCG3TPCX8D7S03 v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/AllND4HeatKernelV2.lean, 56/56 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_all_n_d4_hk_v2.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-5TJCG3TPCX8D7S03 v2 · arr:version:0fe2914e-85cf-4cc6-957f-432b3f6bcb6a

Self-Contained Uniform All-N (∀ N ≥ 11) Infinite-Volume
Mass Gaps, Reflection Positivity, and Gibbs Uniqueness
on Four-Dimensional D4 SU(N ) Heat-Kernel Yang–Mills
Below C0 = 3
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

18 December 2026

Abstract
We establish a completely self-contained hierarchy of uniform all-N (∀ N ≥ N0 ≥ 11) zero-seed
infinite-volume Gibbs uniqueness, reflection positivity, and Osterwalder–Schrader (OS) mass-gap
theorems for four-dimensional SU(N ) Menotti–Onofri heat-kernel lattice Yang–Mills theory on
the body-centered hypercubic (D4 ) lattice at fixed unit spacing a = 1, pushing the uniform
’t Hooft threshold τ (N ) = N t = ln N + C0 strictly below C0 = 3 simultaneously for every N ≥ 11
2677
(C0 = 2987
1000 = 2.987) and strictly below C0 = 2.70 for every N ≥ 100 (C0 = 1000 = 2.677).
In this Version 2 scientific-integrity revision, we resolve unconditionally every material objection,
potential error, and self-containedness gap identified in Version 1 with zero reliance on unrefereed
preprints. Specifically: (i) we prove from first principles the D4 rainbow Color-0 decimation,
the exact disjoint tiling of E12 (D4 ) by 16-link vertex stars {Wv16 (v) : v ∈ D4even }, the (2, 1)-star
Haar-invariant cancellation f21 = min(2, 1 + 6cs ), block-Glauber link-level intertwining with
surface-area-free geodesic boundary sensitivity, disintegration lifting to the full infinite-volume
D4 gauge Gibbs measure on E0 ∪ E12 , site-plane reflection positivity across Π0 = {x0 = 0} and
Π1 = {x0 = 1} (with zero crossing links or triangles), the exact identity Θ1 ◦ T2 = Θ0 yielding
0 ≤ T2 = e−2HOS ≤ I, and the rigorous OS transfer-matrix mass gap mOS (N ) ≥ − 12 ln αWv16
(using the exact Wv16 temporal midpoint hop ∆m0 ≤ 2); (ii) we fix the Witten–Laplacian
3-block spectral gap by dropping 14 |∇HS H1 |2 ≥ 0 pointwise before restricting to 1⊥ via Courant–
−1/2 −H1 /2
Fischer max-min on the true ground state ψ0 = Z1
e
, proving exact P≥3 V1 P1 ≡ 0, ZN
center-parity vanishing δ11 = δ22 = 0 (∀ N ≥ 6), and the complete multiplicity-1 Peter–Weyl
derivation and entrywise monotonicity of B23 (N ) (N ≥ 7); (iii) we prove termwise Weyl-product
bijection for subtracting A0 + B1 , complete mixed-tensor Casimir ordering C2 (m)/N ≥ x3 (N )
across all 7 boundary generators, exact q < N0 gating, sharp C4,4 (N ) = 3 (N ≥ 5) with Gross
1/4
L4 → Lq hypercontractivity (∥f ∥Lq ≤ q−1
∥f ∥L2 on H1,R , slashing higher fundamental
3 3
moments by 2.28× and breaking C0 < 3 at N ≥ 11), and global monotonicity in both N ≥ N0
and t ≥ (ln N + C0 )/N across every intermediate quantity; and (iv) we expand every Appendix A
telescoping and spectator channel explicitly term-by-term.
All 8 tight infinite-family frontiers (N0 ∈ {11, 12, 13, 15, 20, 30, 50, 100}, tight at 10−3 ), 10
universal SU(N ) invariants, 5 ablation stages (tight at 10−4 plus fixed-C0 = 3.440 comparison),
D4 combinatorics, and monotonicity checks are certified by a pure Python standard-library
256-bit outward-rounded dyadic rational interval verifier (AST_AUDIT = (0, 0, 0)), validated by
73/73 adversarial pytest -W error checks, and backed by 56 publicly audited pure Init-only
Lean 4.36.0 theorems (0 imports, 0 sorryAx, 0 Classical.choice, 0 Lean.ofReduceBool; exact
trust boundary in Table 4).

Contents
1 Introduction, Main Theorem, and Version 2 Revision Notice

1

2


2 Four-Dimensional D4 Geometry, Decimation, Reflection Positivity, and Wv16 Contraction
2.1 D4 rainbow coloring, Color-0 decimation, and exact disjoint Wv16 tiling . . . . . . .
2.2 Exact (2, 1)-star Haar cancellation and link-level block-Glauber intertwining . . . . .
2.3 Full infinite-volume Gibbs uniqueness, D4 site-plane reflection positivity, and OS mass
gap . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

4
4
5
8

3 Homogeneous-Degree Moments, Termwise Weyl Bounds, Casimir Ordering, and
Gross L4 → Lq Hypercontractivity
9
3.1 Exact SU(N ) = U(N ) moments, sharp C4,4 (N ) = 3, and Gross L4 → Lq hypercontractivity . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
9
3.2 Termwise Weyl-product bijection (PE #3), mixed-tensor Casimir ordering (PE #4),
and convex exterior-power tail . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 11
4 Courant–Fischer 3-Block Witten–Laplacian Gap, Parseval Gradients, and Tilts 13
4.1 Airtight Courant–Fischer 3-block Witten–Laplacian spectral gap (MO #2) . . . . . 13
4.2 Parseval remainder gradient, conditioned Jensen floor Zbg , and one-sided Hrem tilt . 16
5 Global Uniformity and Monotonicity for All N ≥ N0 and t ≥ (ln N +C0 )/N (MO #4) 18
6 Certified 256-Bit Zero-Float Results, Ablation Study, and Lean 4.36.0 Verification 19
6.1 Standalone pure-Init Lean 4.36.0 verification and explicit trust boundary . . . . . . 20
A Complete Closed-Form Expansion of All Telescoping and Spectator Channels
A.1 Degree-2-split remainder norms B0,rem (q), KLq , ∆Lq , and s-shift gradient norms
B1,rem,√N (q) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
dual , and ∇δ dual . . . . . . . . . . . . . . . . . . . . . . .
A.2 Dual-operator norms δFdual , δrem
rem
A.3 Exact degree-2 and degree-3 telescoping of √
a 7-staple product . . . . . . . . . . . . .
A.4 Closed-form bounds for N Z1F,L2 , Z1rem,∞ , N Z1rem,∇ , and Z1rem,L2 . . . . . . . . .
√
√
A.5 Complete 6-triangle spectator expansions for N 3/2 y1F,L2 , N y1rem,L2 , N ybg,∞ , and
√
N sddiff . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

1

21
21
23
23
24
26

Introduction, Main Theorem, and Version 2 Revision Notice

A foundational benchmark in constructive four-dimensional non-Abelian lattice gauge theory [15,
11, 13, 10] at fixed unit lattice spacing a = 1 is to exhibit explicit, uniform-in-N strong-coupling
domains in which the infinite-volume SU(N ) Gibbs state is unique, Osterwalder–Schrader (OS)
reflection positive, and possesses a strictly positive physical transfer-matrix mass gap simultaneously
for every rank N ≥ N0 . On the four-dimensional body-centered hypercubic (D4 ) root lattice [3], the
reflection-positive Menotti–Onofri heat-kernel lattice action [10] assigns to each triangular plaquette
t with holonomy Wt ∈ SU(N ) the strictly positive class function
Kt (Wt ) :=

X

dR e−tC2 (R) χR (Wt ) = 1 + δF (Wt ) + δrem (Wt ),

(1)

\)
R∈SU(N

where dR = dim R, C2 (R) is the quadratic Casimir under the Hilbert–Schmidt (HS) in2
ner product ⟨X, Y ⟩HS = Tr(X † Y ) on su(N ) (so C2 (F ) = N N−1 and RicSU(N ) = N2 gHS ),
P
−tC2 (R) χ (W ). In the logaδF (W ) := 2N e−tC2 (F ) Re Tr(W ), and δrem (W ) :=
R
R∈{1,F,
/
F̄ } dR e
rithmic ’t Hooft strong-coupling parametrization
t=

τ (N )
ln N + C0
=
,
N
N

γ(N ) :=

1
1
=
,
2N t
2(ln N + C0 )

(2)

0
the fundamental weight N e−tC2 (F ) = eδ0 −C0 (δ0 := ln NN+C
) remains O(1) uniformly as N → ∞,
2
while every higher irrep of degree k ≥ 2 carries a uniform O(e−kC0 ) suppression.

2


Theorem 1.1 (Self-Contained Uniform All-N Mass-Gap Hierarchy on 4D D4 SU(N ) Heat-Kernel).
Consider the four-dimensional D4 SU(N ) Menotti–Onofri heat-kernel lattice Yang–Mills theory (1)
at fixed unit lattice spacing a = 1. For each of the eight threshold pairs (N0 , C0 ) in Table 2—and in
particular:
2987
∀ N ≥ 11 : C0 =
= 2.987 < 3
(αWv16 (N ) ≤ 0.968442 < 1, mOS (N ) ≥ 0.016033),
1000
2967
∀ N ≥ 12 : C0 =
= 2.967
(αWv16 (N ) ≤ 0.995909 < 1, mOS (N ) ≥ 0.002050),
1000
571
∀ N ≥ 15 : C0 =
= 2.855
(αWv16 (N ) ≤ 0.955814 < 1, mOS (N ) ≥ 0.022596),
200
139
= 2.780
(αWv16 (N ) ≤ 0.979387 < 1, mOS (N ) ≥ 0.010414),
∀ N ≥ 20 : C0 =
50
1351
∀ N ≥ 50 : C0 =
= 2.702
(αWv16 (N ) ≤ 0.923961 < 1, mOS (N ) ≥ 0.039543),
500
2677
∀ N ≥ 100 : C0 =
= 2.677 < 2.70 (αWv16 (N ) ≤ 0.995166 < 1, mOS (N ) ≥ 0.002423),
1000
and for every integer N ≥ N0 and every heat-kernel time t ≥ (ln N + C0 )/N (equivalently every
’t Hooft coupling γ ∈ (0, 2(ln N1+C0 ) ]):
(a) The 16-link vertex-star block-Glauber contraction factor satisfies αWv16 (N, t) ≤ αWv16 (N0 , t0 ) < 1
uniformly across all N ≥ N0 and t ≥ (ln N + C0 )/N .
(b) The full infinite-volume D4 gauge Gibbs measure µN,t
∞ on all links E(D4 ) = E0 ∪E12 is unique, D4 symmetry invariant, and site-plane reflection positive across Π0 = {x0 = 0} and Π1 = {x0 = 1}.
(c) Connected correlations of arbitrary local Lipschitz observables F, G on E(D4 ) decay exponentially
in temporal separation τ , and the positive self-adjoint Osterwalder–Schrader transfer matrix
T2 = e−2HOS (0 ≤ T2 ≤ I) on HOS has a strictly positive physical mass gap
1
≥ − ln αWv16 (N, t) ≥ mOS (N0 , t0 ) > 0.
(3)
2
Remark 1.2 (Fixed Unit Lattice Spacing Scope). Every bound in Theorem 1.1 holds strictly at
fixed unit lattice spacing a = 1 in the strong-coupling heat-kernel regime t ≥ (ln N + C0 )/N , where
γ(N ) ≤ 2(ln N1+C0 ) → 0 logarithmically as N → ∞. No weak-coupling expansion or continuum scaling
limit (a → 0, γ → ∞) toward the Millennium Yang–Mills problem [8] is claimed.
mOS (N, t) := inf σ HOS Ω⊥


Version 2 Scientific-Integrity Revision Notice
This Version 2 supersedes Version 1 (arr:version:7e77ff4a-fa00-4e19-a658-08321cd065d0) and
resolves unconditionally all four material objections, all five potential errors, and all five structural
weaknesses identified in independent audit:
1. 100% Self-Contained Proofs (MO #1): Zero unrefereed preprints are cited anywhere. Every
analytic and combinatorial ingredient—D4 Color-0 decimation, disjoint Wv16 tiling, (2, 1)-star
Haar cancellation f21 = min(2, 1 + 6cs ), Conditioned-Jensen Zbg , one-sided Hrem Jensen + Taylor–
Bennett tilt, termwise Weyl-product bound, exact B23 (N ) matrix, and center-parity vanishing—is
proved completely inside Sections 2–5 and Appendix A.
2. Airtight Courant–Fischer Witten–Laplacian 3-Block Gap (MO #2): Version 1 omitted
the justification for dropping |∇HS H1 |2 and using a block-tridiagonal 3-block operator on 1⊥ .
Section 4 provides the exact 2-line Courant–Fischer max-min derivation on the true ground
−1/2
state ψ0 = Z1 e−H1 /2 , dropping 14 |∇HS H1 |2 ≥ 0 pointwise before restricting to 1⊥ , proving
P≥3 V1 P1 ≡ 0, δ11 = δ22 = 0 (N ≥ 6), and deriving β12 (N ) and B23 (N ) from scratch (with the
3-block Schur Rayleigh quotient formalized in Lean 4, T39–T40).
3. Self-Contained D4 Reflection Positivity, Full Gibbs Uniqueness, and OS Mass Gap
(MO #3): Section 2 proves site-plane reflection positivity across Π0 , Π1 , Θ1 ◦ T2 = Θ0 =⇒
0 ≤ T2 ≤ I, link-level block-Glauber intertwining over the disjoint tiling {Wv16 (v) : v ∈ D4even },
disintegration lifting from µ12,∞ to the full D4 measure µ∞ on E0 ∪E12 , and mOS (N ) ≥ − 12 ln αWv16
from the exact midpoint jump ∆m0 ≤ 2.
3


4. Global Monotonicity Proof in N ≥ N0 and t ≥ (ln N + C0 )/N (MO #4): Section 5 proves
monotonicity across every intermediate node in the certification DAG.
5. Resolution of All Five Potential Errors and Five Weaknesses (PE #1–#4, Helium/Hydrogen PE #1, WK #1–#5): We explicitly gate the q < N0 exact-moment branch
(Theorem 3.1), derive the sharp Gross L4 → Lq bound on H1,R and ∇a Tr U (replacing v1’s loose
31/2 with exact 31/4 and breaking C0 < 3 already at N ≥ 11!), prove termwise Weyl-product
bijection for subtracting A0 + B1 (Proposition 3.2), prove complete mixed-tensor Casimir ordering
C2 (m)/N ≥ x3 (N ) across all 7 boundary generators (Proposition 3.3, Lean T14–T20), require
2τq (N0 )x3 (N0 ) ≥ 1 explicitly (verified ≥ 16.37 everywhere), tighten all 8 Table 2 frontiers to
10−3 and all 5 Table 3 ablation stages to 10−4 (plus fixed C0 = 3.440 comparison), expand all
Appendix A shorthands explicitly, upgrade the certifier to pure-stdlib 256-bit dyadic rational
intervals (AST_AUDIT = (0, 0, 0)), expand Lean 4 from 5 to 56 audited theorems with an explicit
trust boundary (Table 4), and verify 73/73 adversarial pytest -W error checks.

2

Four-Dimensional D4 Geometry, Decimation, Reflection Positivity, and Wv16 Contraction

2.1

D4 rainbow coloring, Color-0 decimation, and exact disjoint Wv16 tiling

Let D4 := {x = (x0 , x1 , x2 , x3 ) ∈ Z4 : x0 + x1 + x2 + x3 ≡ 0 (mod 2)} be the four-dimensional root
lattice [3]. Its 24 nearest-neighbor root vectors ΦD4 = {±eµ ± eν : 0 ≤ µ < ν ≤ 3} (∥r∥22 = 2)
partition into 12 positive directions grouped into three mutually orthogonal 4-direction color classes:
C0 := {(1, 1, 0, 0), (1, −1, 0, 0), (0, 0, 1, 1), (0, 0, 1, −1)},
C1 := {(1, 0, 1, 0), (1, 0, −1, 0), (0, 1, 0, 1), (0, 1, 0, −1)},
C2 := {(1, 0, 0, 1), (1, 0, 0, −1), (0, 1, 1, 0), (0, 1, −1, 0)}.
Accordingly, the link set E(D4 ) partitions disjointly into Color-0 links E0 (D4 ) and Color-(1, 2) links
E12 (D4 ) := E1 (D4 ) ∪ E2 (D4 ).
Lemma 2.1 (Rainbow Triangles, Wv16 Combinatorics, Disjoint Tiling, and Midpoint Jump). On
the infinite 4D D4 lattice:
(a) Rainbow triangles and conditional independence of E0 : Every triangular plaquette
t = (u, v, w) (∥u − v∥22 = ∥v − w∥22 = ∥w − u∥22 = 2) contains exactly one link of each color
{0, 1, 2}. In particular, no two Color-0 links share a triangular plaquette, and every link lies in
exactly 8 triangular plaquettes.
(b) Exact Wv16 (v0 ) vertex-star incidence: For any vertex v0 ∈ D4 , let Wv16 (v0 ) ⊂ E12 (D4 )
denote the 16 Color-(1, 2) links incident to v0 . Exactly 40 Color-0 stars touch Wv16 (v0 ):
• 8 stars of type (8, 0) (centered on the 8 Color-0 edges incident to v0 ): each contains 8 links
of Wv16 (v0 ) (one per staple) and 8 external links (one per staple).
• 32 stars of type (2, 1) (centered on Color-0 edges (v1 , v2 ) forming a triangle (v0 , v1 , v2 )): each
contains one full staple {a, b} ⊂ Wv16 (v0 ) and 7 wholly external staples (14 external links).
Every link a ∈ Wv16 (v0 ) belongs to 4 (8, 0) stars and 4 (2, 1) stars (giving 4 internal same-staple,
28 internal diff-staple, 4 external same-staple, and 28 + 56 = 84 external diff-staple incidences).
Every (2, 1)-paired (a, b) ⊂ Wv16 (v0 ) shares exactly 3 (8, 0) stars.
(c) Infinite-volume disjoint Wv16 tiling: Setting D4even := {x ∈ D4 : x0 + x1 ≡ 0 (mod 2)}, the
collection T16 := {Wv16 (v) : v ∈ D4even } is an exact disjoint partition of E12 (D4 ).
(d) Exact temporal midpoint separation: For any link e = {u, w} ∈ E12 (D4 ), define m0 (e) :=
1
1
′
2 (u0 + w0 ) ∈ 2 Z. Any two links sharing a Color-0 star satisfy |m0 (e) − m0 (e )| ≤ 1, and any
a ∈ Wv16 (v0 ) and external neighbor y ∈ ∂star Wv16 (v0 ) satisfy |m0 (y) − m0 (a)| ≤ 2.
Proof. (a) Two roots r1 , r2 ∈ ΦD4 form a triangle iff r1 − r2 ∈ ΦD4 , i.e. ⟨r1 , r2 ⟩ = 1. Any two roots in
the same color class ±Cc have inner product in {0, ±2}, never 1; hence no triangle can contain two
edges of the same color, forcing every triangle to have colors {0, 1, 2}. Fixing r1 = (1, 1, 0, 0) ∈ C0 ,
4


the roots r2 with ⟨r1 , r2 ⟩ = 1 are (1, 0, ±1, 0), (1, 0, 0, ±1), (0, 1, ±1, 0), (0, 1, 0, ±1) (8 triangles per
link). (b) At v0 = 0, the 8 Color-0 edges (0, r0 ) (r0 ∈ ±C0 ) each have 8 apices w with w ∈ ±(C1 ∪ C2 ),
putting (0, w) ∈ Wv16 (0) and (r0 , w) ∈
/ Wv16 (0) (type (8, 0)). For any a = (0, r1 ) (r1 ∈ ±(C1 ∪ C2 )),
the 8 triangles containing a have 4 Color-0 edges at 0 (in (8, 0) stars) and 4 Color-0 edges (r1 , r2 )
opposite 0, forming 16 · 4/2 = 32 stars of type (2, 1) with internal staple {(0, r1 ), (0, r2 )}. For any such
pair r1 , r2 with r2 − r1 ∈ ±C0 (say r1 = (1, 0, 1, 0), r2 = (0, 1, 1, 0)), the Color-0 roots r0 ∈ ±C0 having
⟨r0 , r1 ⟩ = ⟨r0 , r2 ⟩ = 1 are (1, 1, 0, 0), (0, 0, 1, 1), and (0, 0, 1, −1): exactly 3 (8, 0) stars (also verified
exhaustively in verify_d4_wv16_combinatorics() and Lean T45). (c) Every root r ∈ ±(C1 ∪ C2 )
has r0 + r1 ∈ {−1, +1} ≡ 1 (mod 2) (Lean T47). Hence every link e = {u, w} ∈ E12 (D4 ) has
exactly one endpoint in D4even and one in D4 \ D4even , so e ∈ Wv16 (v) for a unique v ∈ D4even . (d)
Every root has |r0 | ≤ 1. On a timelike Color-0 edge e0 = (0, 0, 0, 0) → (1, 1, 0, 0), all 8 apices
have w0 ∈ {0, 1}, so all 16 star links have 2m0 ∈ {0, 1, 2} (span ≤ 1); on a spatial Color-0 edge
(0, 0, 0, 0) → (0, 0, 1, 1), all 8 apices have w0 ∈ {−1, 0, 1}, so all 16 star links have 2m0 ∈ {−1, 0, 1}
(span ≤ 1). For a ∈ Wv16 (v0 ), |m0 (a) − v0,0 | ≤ 12 , so any star-neighbor y of a′ ∈ Wv16 (v0 ) satisfies
|m0 (y) − m0 (a)| ≤ |m0 (y) − m0 (a′ )| + |m0 (a′ ) − m0 (a)| ≤ 1 + 1 = 2 (attained on D4 , verified in
cert_04).
Integrating out the conditionally independent Color-0 links E0 (D4 ) produces the exact marginal
Gibbs specification γ12 on E12 (D4 ) with Color-0 star potentials
Ze0 (UE12 ) :=

8
Y

Z

SU(N ) a=1

Kt (Ue0 Sa ) dUe0 ,

He0 (UE12 ) := − ln Ze0 (UE12 ),

(4)

where S1 , . . . , S8 are the 8 two-link Color-(1, 2) staples of star e0 . On any finite union of tiles
S
Λ = v∈Λeven Wv16 (v) ⊂ E12 (D4 ) with boundary configuration ξ on Λc , the finite-volume decimated
P
measure is dµξΛ (UΛ ) ∝ exp(− s∩Λ̸=∅ Hs (UΛ , ξ)) dUΛ , and the single-link conditional law at link i ∈ Λ
P
is dµi (Ui | U−i ) ∝ exp(−Hi (Ui , U−i )) dUi with Hi := s∋i Hs .

2.2

Exact (2, 1)-star Haar cancellation and link-level block-Glauber intertwining

Theorem 2.2 (Exact (2, 1)-Star Haar Cancellation and Wv16 Block-Glauber Contraction). Assume
(1)
every single-link conditional measure µi (· | U−i ) satisfies the HS Poincaré inequality with gap λ1 > 0
and uniform directional-derivative bounds
sup

SDµi (X (y) Hs ) ≤

q

sup

SDµi (X

q

∥X∥HS =1

∥X∥HS =1

(y)

Hs ) ≤

(1)

(same-staple y ̸= i or y = i),

(1)

(diff-staple),

λ1 cs
λ1 cd

(5)

with αint := 4cs + 28cd < 1. Set
f21 := min(2, 1 + 6cs ),

αWv16 :=

4cs + 28cd + 28f21 cd
.
1 − (4cs + 28cd )

(6)

Then on any finite tile union E = V ∈TΛ V ⊂ E12 (D4 ) (TΛ ⊂ T16 ) and any boundary configuration ξ:
(a) Block Poincaré gap and exact block sensitivity matrix: For every tile V = Wv16 (v) ∈ TΛ ,
(1)
blk
the conditional measure µV satisfies λHS
1 (µV ) ≥ λ1 := (1 − αint )λ1 > 0. Moreover, there exist
(V )
explicit nonnegative link weights Ky,r (y ∈
/ V , r ∈ V , vanishing unless y ∈ ∂star V ) such that for
∞
E
every smooth F ∈ C (SU(N ) ) with coordinate HS Lipschitz vector Lj (F ) := ∥∇HS
j F ∥∞ and
PV F := EµV [F | UV c ],
F

Lj (PV F ) = 0

(j ∈ V ),

Ly (PV F ) ≤ Ly (F ) +

X

(V )
Ky,r
Lr (F )

r∈V

with uniform column sum

(V )
y ∈V
/ Ky,r ≤ αWv16 for every r ∈ V .

P

5

(y ∈
/ V ),

(7)


(b) Continuous-time block-Glauber semigroup decay: Let Psblk := esLblk be the reversible
P
block-Glauber semigroup with Lblk := V ∈TΛ (PV − I), and define the link-level nonnegative
(V (r))

matrix My,r := Ky,r
(y ∈ E \ V (r), where V (r) ∈ TΛ is the unique tile containing r; My,r = 0
P
for y ∈ V (r)). Then ∥M ∥1→1 = maxr∈E y∈E My,r ≤ αWv16 , and entrywise on E,
L(Psblk F ) ≤ es(M −I) L(F )

∀ s ≥ 0.

(8)

(c) Surface-area-free boundary sensitivity and exponential covariance decay: Whenever
αWv16 < 1:
• For any two boundary configurations ξ, ξ ′ on ∂E and any local Lipschitz F supported on
P
A ⊂ E with ∥F ∥Lip := j∈A Lj (F ),
′
µξE (F ) − µξE (F )

√
π N ∥F ∥Lip dblk (A,∂E)
≤
αWv16
,
1 − αWv16

(9)

where dblk (A, B) is the shortest hop distance in the Wv16 -tile adjacency graph.
• For any two local Lipschitz F, G supported on A, B ⊂ E with temporal midpoint separation
τ := mini∈A,j∈B |m0 (j) − m0 (i)|,
Covµξ (F, G) ≤
E

∥F ∥Lip ∥G∥Lip max(0, ⌈(τ −1)/2⌉)
αWv16
.
λblk
1 (1 − αWv16 )

(10)

Proof. Step 1 (Internal single-link resolvent on V = Wv16 ). On V , let C = (Ci,j )i,j∈V be the
symmetric internal Dobrushin matrix (Cii = 0, Cij = cs + 3cd for (2, 1)-paired links, Cij =
# shared (8, 0) stars · cd otherwise), whose every row and column sum equals αint = 4cs + 28cd < 1
(Lemma 2.1(b)). For any smooth f on SU(N )V and i ̸= j ∈ V , differentiating Pi f = Eµi [f ]
along a unit tangent Xj gives Xj (Pi f ) = Eµi [Xj f ] − Covµi (f,
√ Xj Hi ). Taking Xj aligned with the
HS
Ui -independent vector Covµi (f, ∇j Hi ) ∈ su(N ) avoids any N 2 − 1 dimension loss:
∥∇HS
j (Pi f )∥∞ ≤ Lj (f ) + Ci,j Li (f )

(j ̸= i),

∥∇HS
i (Pi f )∥∞ = 0.
P

Hence the single-link continuous-time Glauber semigroup Qt := et i∈V (Pi −I) on µV obeys
P
n P
⊤
L(Qt f ) ≤ et(C −I) L(f ) entrywise (by the convergent Poisson series Qt = e−|V |t n≥0 tn! ( i∈V Pi )n
P
d
in C 1 (SU(N )V )). Integrating − dt
VarµV (Qt f ) = 2 i∈V EµV [Varµi (Qt f )] using Schur’s test
(1)

d
blk
∥C∥2→2 ≤ αint gives λHS
1 (µV ) ≥ (1 − αint )λ1 = λ1 . Likewise, integrating − dt CovµV (Qt f, h) =
P
V
i∈V EµV [Covµi (Qt f, h)] yields for any smooth f, h on SU(N ) the exact resolvent bound

CovµV (f, h) ≤

X
 ∥∇HS

SDµ (h)
i h∥∞
(I − C ⊤ )−1 L(f ) i sup q i
≤
(I − C ⊤ )−1 L(f ) i
.
(1)
(1)
U−i
λ1
i∈V
i∈V
λ1
X

(11)

(V )

Step 2 (Exact (2, 1)-star Haar cancellation and weights Ky,r ). Fix y ∈
/ V and unit Xy ∈ su(N )
P
HS
aligned with CovµV (F, ∇y HV ), so Ly (PV F ) ≤ Ly (F ) + s∋y, s∩V ̸=∅ | CovµV (F, Xy Hs )|.
(s)

• If s is an (8, 0) star, applying (11) directly to h = Xy Hs gives | CovµV (F, Xy Hs )| ≤ r∈V Ky,r Lr (F )
P
(s)
(s)
(s)
with Ky,r := i∈s∩V [(I − C ⊤ )−1 ]i,r σy,i , where σy,i = cs for the unique same-staple link i ∈ s ∩ V
and cd for the 7 diff-staple links.
• If s is a (2, 1) star with internal staple {a, b} ⊂ V , g(Ua , Ub ) := Xy Hs depends on UV exclusively
through the staple product W := Ua−1 Ub (orienting a, b outward from v0 ). Direct application
P
(s,1)
(s,1)
2cd
of (11) gives branch 1: Ky,r := cd ([(I − C ⊤ )−1 ]a,r + [(I − C ⊤ )−1 ]b,r ) with r∈V Ky,r = 1−α
.
int
For branch 2, fix an ordering (p, q) ∈ {(a, b), (b, a)} and apply the law of total covariance:
CovµV (F, g) = EµV [Covµp (F, g)] + CovµV (Pp F, Pp g). The first term is at most cd Lp (F ). For
the second term, L(Pp F ) ≤ L(F ) − (I − C ⊤ )(Lp (F )ep ) entrywise, so ((I − C ⊤ )−1 L(Pp F ))i ≤
((I − C ⊤ )−1 L(F ))i for every i ∈ V \ {p}. Now bound ∥∇HS
i (Pp g)∥∞ for i ∈ V \ {p}:
P

6


(i)

(i)
s′ ∋p,i Xv Hs′ ),
(1)
(1)
(1)
whence ∥∇HS
i (Pp g)∥∞ ≤ λ1 cd Cp,i , summing over i ̸= p, q to λ1 cd (αint − Cp,q ) = λ1 cd (3cs +

– For i ∈ V \ {p, q}, g(Up−1 Uq ) is independent of Ui , so Xv (Pp g) = − Covµp (g,

P

25cd ).
– For i = q, perform the Haar-invariant change of variables W = Up−1 Uq (Up = Uq W −1 , dUp = dW )
inside (Pp g)(U−p ):
R

(Pp g)(U−p ) =

SU(N ) g(W ) exp −Hs (W ) −

−1 , U ) dW
−p
s′ ∋p, s′ ̸=s Hs′ (Uq W

R
.
P
−1
′
exp
−H
(W
)
−
H
(U
W
,
U
)
s
q
−p dW
s′ ∋p, s′ ̸=s s
SU(N )


P

Under left-translation Uq 7→ euv Uq at fixed W , both g(W ) and Hs (W ) are identically invariant
while Up = Uq W −1 7→ euv Up shifts by the identical unit tangent v! Thus star s cancels
identically:


Xv(q) (Pp g) = − Covµp g,

Xv(q) Hs′ +

X
s′ ∋p,q, s′ ̸=s


X

Xv(p) Hs′ .

s′ ∋p, s′ ̸=s

By Lemmaq
2.1(b), there are exactly 3 stars s′ ∋ p, q (s′ =
̸ s, all (8, 0) stars, each contributing
(1)

diff-staple λ1 cd ) and 7 stars s′ ∋ p (s′ ̸= s). Differentiating Up 7→ euv Up acts by lefttranslation on the p-staple Sa of s′ , whereas differentiating the partner link of s′ acts by
right-translation (related by Ad(Sa )-conjugation, which is HS-isometric on su(N )); because
every certified single-star gradient estimate in Proposition 4.4 and Appendix A depends only
(p)
on ∥v∥HS = 1, Haar invariance, and the bi-invariant HS norm, both X
qv Hs′ and the samestaple partner derivative obey the exact same certified upper bound

(1)

λ1 cs in (5)! Hence

(1)

∥∇HS
q (Pp g)∥∞ ≤ λ1 cd (7cs + 3cd ).
(s,2)

Symmetrizing over (p, q) ∈ {(a, b), (b, a)} defines Ky,r ≥ 0 with exact row sum
X

(s,2)
Ky,r
= cd +

r∈V

=

cd (3cs + 25cd ) + cd (7cs + 3cd )
1 − (4cs + 28cd )

(1 − 4cs − 28cd ) + (3cs + 25cd ) + (7cs + 3cd )
1 + 6cs
cd =
cd
1 − αint
1 − αint

(exact 28cd cancellation verified in Lean T46!). Choosing branch 1 or 2 according to f21 =
P
(V )
(s)
min(2, 1 + 6cs ) and setting Ky,r := s∋y, s∩V ̸=∅ Ky,r gives (7). Because the hyperoctahedral
stabilizer of v0 preserving Color 0 acts transitively on the 16 links r ∈ V and preserves the
P
(V )
(V )
symmetric construction of Ky,r , every column sum y∈V
/ Ky,r is independent of r ∈ V , hence
equals its average over r ∈ V :
X

(V )
Ky,r
=

y ∈V
/

=

1 X X (V )
1 8 · 8(cs + 7cd ) + 32 · 14 f21 cd
Ky,r′ =
·
16 y∈V
16
1 − αint
/ r′ ∈V
4cs + 28cd + 28f21 cd
= αWv16 .
1 − (4cs + 28cd )

Step 3 (Block-Glauber semigroup, boundary sensitivity, and covariance decay). Summing (7) over
P
the disjoint partition TΛ of E gives L( V ∈TΛ PV F ) ≤ ((|TΛ |−1)I +M )L(F ) entrywise; expanding the
P
n P
C 1 -convergent Poisson series Psblk = e−|TΛ |s n≥0 sn! ( V ∈TΛ PV )n proves (8). For (10), integrating
P
d
blk
− ds
Covµξ (Psblk F, G) = V ∈TΛ Eµξ [CovµV (Psblk F, G)] via Cauchy–Schwarz and λHS
1 (µV ) ≥ λ1
E

E

blk
HS
(using E[∥∇HS
P blk F ∥2 ] ≤
r∈V Lr (Ps F ) and E[∥∇V G∥2 ] ≤
R ∞ s(M −I) V sP∞
ds = k=0 M k , gives
0 e

P

Covµξ (F, G) ≤
E

1

X  X

λblk
1
V ∈T

Λ

Lj (G)

j∈B∩V

V ∩B̸=∅

≤

∥F ∥Lip ∥G∥Lip kmin
αWv16 ,
λblk
1 (1 − αWv16 )
7

XX
r∈V i∈A

P

j∈B∩V Lj (G)),

Li (F )

∞
X
k=kmin

(M k )r,i

together with


where for any j ∈ B ∩ V and r ∈ V = Wv16 (v), |m0 (r) − m0 (j)| ≤ 1, so (M k )r,i = 0 whenever
2k < |m0 (r) − m0 (i)| (Lemma 2.1(d)), forcing 2k ≥ τ − 1, i.e. kmin ≥ max(0, ⌈(τ − 1)/2⌉), proving (10). For (9), connect ξ, ξ ′ on ∂E by a componentwise HS geodesic ξ(u) (u ∈ [0, 1]) of speed
√
ξ(u)
|ξ˙bR(u)|HS ≤ diamHS (SU(N )) ≤ π N . Differentiating µE (F ) along unit Xb gives Xb µξE (F ) =
∞P
blk
− 0
V ∈TΛ Eµξ [CovµV (Ps F, Xb HV )] ds. Applying Step 2 and (8) yields
E

X

sup

b∈∂E ∥Xb ∥HS =1

|Xb µξE (F )| ≤

X

Li (F )

i∈A

≤

X X

(V (r))
Kb,r

∞
X


r∈E b∈∂E

(M k )r,i

k=dblk (A,∂E)−1

∥F ∥Lip
d (A,∂E)
α blk
.
1 − αWv16 Wv16

Integrating u ∈ [0, 1] proves (9) with zero boundary-volume factor!

2.3

Full infinite-volume Gibbs uniqueness, D4 site-plane reflection positivity, and
OS mass gap

Theorem 2.3 (Full D4 Gibbs Uniqueness, Site-Plane Reflection Positivity, and OS Mass Gap).
Suppose αWv16 (N, t) < 1 holds in Theorem 2.2. Then:
(a) Uniqueness of the full D4 gauge Gibbs measure on E0 ∪ E12 : There is a unique infinitevolume DLR Gibbs measure µ∞ of the full 4D D4 heat-kernel action (1) on SU(N )E(D4 ) , obtained
as the weak limit of finite-volume measures independently of boundary conditions and invariant
under all lattice symmetries of D4 .
(b) Site-plane reflection positivity and positive transfer matrix T2 = e−2HOS : Define the two
site-plane reflections Θ0 (x0 , x) := (−x0 , x) (across Π0 = {x0 = 0}) and Θ1 (x0 , x) := (2 − x0 , x)
(across Π1 = {x0 = 1}), and the pure time translation T2 (x0 , x) := (x0 + 2, x). All three maps
preserve D4 , and µ∞ is reflection positive for both Θ0 and Θ1 :
Eµ∞ F (Θ0 U ) F (U ) ≥ 0


(∀ F ∈ A≥0 ),

Eµ∞ G(Θ1 U ) G(U ) ≥ 0


(∀ G ∈ A≥1 ),

where A≥k is the algebra of bounded measurable functions depending only on links in {x0 ≥ k}.
On the OS Hilbert space HOS := A≥0 /N with ⟨[F ], [G]⟩OS := Eµ∞ [F (Θ0 U )G(U )], T2 induces a
bounded, self-adjoint, positive contraction 0 ≤ T2 ≤ I with vacuum Ω = [1], defining the physical
Hamiltonian HOS := − 12 ln T2 ≥ 0.
(c) Osterwalder–Schrader mass gap: For every ψ ∈ HOS ⊖ CΩ, ⟨ψ, T2 ψ⟩OS ≤ αWv16 ∥ψ∥2OS ,
proving

1
mOS (N, t) := inf σ HOS Ω⊥ ≥ − ln αWv16 (N, t) > 0.
(12)
2
Proof. (a) By Theorem 2.2(c) eq. (9), along any exhausting sequence of finite tile unions En ↑ E12 (D4 ),
the conditional expectations µξEn (F ) converge uniformly in ξ to a unique limit µ12,∞ (F ) for all local
Lipschitz (hence all continuous) F on SU(N )E12 (D4 ) . Thus µ12,∞ is the unique DLR Gibbs measure
for the decimated specification γ12 . Now let µ be any DLR Gibbs measure of the full action (1) on
E(D4 ) = E0 ∪ E12 . Because no two Color-0 links share a triangular plaquette (Lemma 2.1(a)), the
DLR equation for finite subsets of E0 uniquely fixes the regular conditional law of UE0 given UE12 as
the infinite product measure
µ(dUE0 | UE12 ) =

O

a=1 Kt (Ue0 Sa (UE12 )) dUe0

Q8

Ze0 (UE12 )

e0 ∈E0 (D4 )

.

(13)

Integrating out UE0 shows that the marginal µ|E12 satisfies the DLR equations for γ12 , forcing
µ|E12 = µ12,∞ . Disintegrating µ(dUE0 , dUE12 ) = µ(dUE0 | UE12 ) µ12,∞ (dUE12 ) proves µ is unique! By
uniqueness, µ∞ inherits all D4 lattice symmetries.
P
P
P
P
(b) Because (−x0 ) + 3i=1 xi ≡ (2 − x0 ) + 3i=1 xi ≡ (x0 + 2) + 3i=1 xi ≡ 3µ=0 xµ (mod 2),
the maps Θ0 , Θ1 , T2 all preserve D4 and nearest-neighbor roots. Crucially, every D4 root satisfies
8


|r0 | ≤ 1, so no link and no triangular plaquette of D4 ever crosses Π0 = {x0 = 0}: every triangle lies
wholly in Λ+ = {x0 ≥ 0} or wholly in Λ− = {x0 ≤ 0} (with those inside Π0 fixed by Θ0 ). On any
Θ0 -symmetric finite volume Λ = Λ− ∪ Λ+ with free boundary conditions, the full Boltzmann weight
factorizes exactly as
Y
t⊂Λ

Kt (Wt ) =

Y

Kt (Wt )

t⊂Π0


Kt (Wt )

Y


t⊂Λ+ \Π0


Kt (Wt ) .

Y
t⊂Λ− \Π0

Define (θ0 U )(x,y) := U(Θ0 x,Θ0 y) (which fixes every link in Π0 and swaps E(Λ+ \ Π0 ) ↔ E(Λ− \ Π0 )).
For every triangle t = (x, y, z) ⊂ Λ+ \ Π0 , WΘ0 t (U ) = Wt (θ0 U ) identically, and Kt is real-valued and
strictly positive. For any F ∈ A≥0 supported in Λ+ , integrating out U+ and U− = θ0 U+ conditionally
on UΠ0 gives
2

Z

F (θ0 U ) F (U )

Y

Kt (Wt ) dU =

Z Y

Kt (Wt )

 Z

F (UΠ0 , U+ )

t⊂Π0

t⊂Λ

Kt (Wt ) dU+ dUΠ0 ≥ 0.

Y
t⊂Λ+ \Π0

Taking the unique weak limit Λ ↑ D4 establishes Θ0 -reflection positivity for µ∞ ; the identical
argument across Π1 = {x0 = 1} establishes Θ1 -reflection positivity. Now check T2 on HOS :
• Symmetry: Since T2−1 ◦ Θ0 = Θ0 ◦ T2 and µ∞ is T2 -invariant, ⟨[F ], T2 [G]⟩OS = E[θ0 F T2 G] =
E[T2−1 θ0 F G] = E[θ0 (T2 F ) G] = ⟨T2 [F ], [G]⟩OS .
• Positivity (T2 ≥ 0): By the exact identity Θ1 (T2 (x)) = (2 − (x0 + 2), x) = (−x0 , x) = Θ0 (x)
(Lean T48), for every F ∈ A≥0 , the shifted observable G := T2 F lies in A≥2 ⊂ A≥1 and satisfies
θ0 F = θ1 G, whence
⟨[F ], T2 [F ]⟩OS = Eµ∞ (θ0 F ) (T2 F ) = Eµ∞ (θ1 G) G ≥ 0!


• Contraction (T2 ≤ I): Repeated Cauchy–Schwarz in HOS [11, 13] yields
−k

k

−k

−k

−k

∥T2 [F ]∥OS ≤ ∥[F ]∥1−2
∥T22 [F ]∥2OS ≤ ∥[F ]∥1−2
∥F ∥2∞ −−−→ ∥[F ]∥OS .
OS
OS
k→∞

Hence T2 extends uniquely to a positive self-adjoint contraction 0 ≤ T2 ≤ I on HOS with T2 Ω = Ω.
(c) Let F ∈ A≥0 be any smooth local observable on E(D4 ) with finite temporal diameter R0
and ⟨Ω, [F ]⟩OS = Eµ∞ [F ] = 0. Define its Color-0 conditional expectation Fe (UE12 ) := Eµ∞ [F | UE12 ]
via (13), which is a smooth local Lipschitz function on E12 (D4 ) supported on a finite link set
Ae ⊂ {m0 (e) ∈ [− 21 , R0 + 12 ]}. For all k > R0 + 2, the Color-0 links in supp(θ0 F ) and supp(T2k F )
are disjoint, so by conditional independence (13) and Theorem 2.2(c) eq. (10) (passing to the limit
En ↑ E12 (D4 )),
g
k
⟨[F ], T2k [F ]⟩OS = Covµ∞ (θ0 F, T2k F ) = Covµ12,∞ θg
0 F , T2 F


(2k−R −3)/2

≤ C ′ (F ) αWv16 0

k
= C ′′ (F ) αW
.
v16

By the spectral theorem for 0 ≤ T2 ≤ I, letting dν[F ] (λ) be the spectral measure of [F ] on [0, 1],
sup supp(dν[F ] ) = lim

k→∞

Z 1
0

λk dν[F ] (λ)

1/k

1/k

= lim ⟨[F ], T2k [F ]⟩OS ≤ αWv16 .
k→∞

Because smooth local centered observables in A≥0 are dense in HOS ⊖ CΩ, σ(T2 |Ω⊥ ) ⊂ [0, αWv16 ],
proving (12).

3

Homogeneous-Degree Moments, Termwise Weyl Bounds, Casimir
Ordering, and Gross L4 → Lq Hypercontractivity

3.1

Exact SU(N ) = U(N ) moments, sharp C4,4 (N ) = 3, and Gross L4 → Lq hypercontractivity

Theorem 3.1 (Homogeneous-Degree Moments, Sharp C4,4 (N ) = 3, and Gross L4 → Lq Bounds).
Let dU denote normalized Haar measure on SU(N ) with HS inner product ⟨X, Y ⟩HS = Tr(X † Y ) and
Laplacian −∆HS (Ric = N2 gHS , ρLS ≥ N2 [1, 2]).
9


(a) Exact SU(N ) = U(N ) homogeneous-degree no-collision identity: For every homogeneous
symmetric polynomial P ∈ Λm of degree m ≥ 1 and every N ≥ 2,
Z

|P (U )| dU =
2

SU(N )

Z
U(N )

|P (U )|2 dU =

X

|cλ |2 ≤

X

|cλ |2 .

(14)

λ⊢m

λ⊢m, ℓ(λ)≤N

In particular, for every k ≥ 1 and every N ≥ 2 (with no k ≤ N restriction):
Z
SU(N )

Z

| Tr U |2k dU ≤ k!,

SU(N )

| Tr(U 2 )|2k dU ≤ 2k k!.

(15)

(b) Exact degree-2 character Lq bounds: For all N ≥ 4, ∥χadj ∥L4 = 91/4 ; for all N ≥ 6,
∥χadj ∥L6 = 2651/6 ; for every integer q ≥ 2 and N ≥ 2, ∥χadj ∥Lq ≤ (q!)1/q + 1; and for every
even q = 2k ≥ 4 and N ≥ 2,
max ∥χSym2 ∥L2k , ∥χΛ2 ∥L2k


≤


1
((2k)!)1/(2k) + (2k k!)1/(2k) ,
2

(16)

with odd q ≥ 3 handled by log-convex Lyapunov interpolation between q − 1 and q + 1.
(c) Explicit q < N0 guard on fundamental moments (resolving PE #1): For every N ≥ N0
and even q = 2k:
/ odd-vanishing regime (2k < N0 ): E[(2 Re Tr U )2k ] = (2k)!/k! [5], and all
• Exact Gaussian
R Q2j−1
δ (U Sa ) dU = 0 vanish identically by ZN center invariance, yielding
odd moments
Pka=1 2kF
2k
∥1 + δF ∥L2k = j=0 2j ∥δF ∥2j
.
L2j
• Universal fallback regime (2k ≥ N0 ): The exact Gaussian and odd-moment binomial
formulas
√
are switched off; instead, ∥1+δF ∥L2k ≤ 1+∥δF ∥L2k and (15) gives ∥δF ∥L2k ≤ 2 (k!)1/(2k) B0,F
uniformly for all k ≥ 1 and all N ≥ 2.
(d) Sharp C4,4 (N ) = 3 and Gross L4 → Lq hypercontractivity (resolving PE #2): For every
N ≥ 5 and every real fundamental function f (U ) = 2 Re Tr(U A) ∈ H1,R with ∥f ∥L2 = 1,
∥f ∥L4 (SU(N )) ≤ 31/4 ,

∥f ∥Lq (SU(N )) ≤

q − 1 1/4
3
3

(∀ q > 4).

(17)

Moreover, for every unit X ∈ su(N ) (∥X∥HS = 1), every N ≥ 2, and every q ≥ 2,
√

N ∥∇X Tr U ∥L4 ≤ 31/4 ,

√

N ∥∇X Tr U ∥L2q ≤

2q − 1 1/4
3 ,
3

(18)

whence by the Leibniz rule |∇X χadj | ≤ 2| Tr U | |∇X Tr U | and Cauchy–Schwarz,
√

N ∥∇X χadj ∥Lq ≤ 2 (q!)1/(2q)

2q − 1 1/4
3 .
3

(19)

Proof. (a) Expand P = λ⊢m, ℓ(λ)≤N cλ sλ in Schur polynomials. Two U(N )-irreps Vλ , Vµ of the same
degree m restrict to isomorphic SU(N )-irreps iff λi − µi = c (1 ≤ i ≤ N ) for some c ∈ Z, forcing
cN = |λ| − |µ| = 0 =⇒ c = 0 (Lean T01–T02). Thus all Schur terms remain pairwise orthogonal
P
on SU(N ), proving (14). Setting P = (Tr U )k gives λ⊢k (f λ )2 = k! [12], while P = (Tr U 2 )k gives
⟨pk2 , pk2 ⟩Λ = z(2k ) = 2k k! [9], proving (15).
(b) Write χadj = | Tr U |2 − 1. By (14), E[| Tr U |2j ] = j! for j ≤ N , so E[χ4adj ] =
P4
4
4−j j! = !4 = 9 (N ≥ 4) and E[χ6 ] = !6 = 265 (N ≥ 6, Lean T03–T04). Minkowski
j=0 j (−1)
adj
1/q
q
+ (15) give ∥χadj ∥L ≤ (q!) + 1, and χSym2 /Λ2 = 21 ((Tr U )2 ± Tr(U 2 )) gives (16).
Q
(c) Under U 7→ e2πi/N U , every monomial in m
a=1 δF (U Sa ) with m odd and m < N acquires
phase e2πir/N with r odd, |r| ≤ m < N , hence r ̸≡ 0 (mod N ) and its√integral vanishes; for 2k ≥ N0
the branch is switched off and |2 Re Tr U | ≤ 2| Tr U | gives ∥δF ∥L2k ≤ 2(k!)1/(2k) B0,F .
P
√
√
(d) For f (U ) = 2 Re Tr(U A) with ∥A∥2HS = N2 and singular values x1 , . . . , xN ( xi = N2 ),
for all N ≥ 5 only (2, 2)-balanced monomials survive Haar integration (4 < N ). By the exact
P

10


second-Weingarten formula [14, 4] (using Wg(12 ) = N 21−1 , Wg(2) = − N (N12 −1) ) and Cauchy–Schwarz
P 2
P
xi ≥ N1 ( xi )2 = N4 ,

∥f ∥4L4 =

N
N2
1 X
12
−
x2
N2 − 1 4
N i=1 i

!

12
N2 1
≤
−
N2 − 1 4
4

!

=3

√
(formalized in Lean T23–T24, sharp at A = IN / 2), proving ∥f ∥L4 ≤ 31/4 . Because −∆HS f = C2 (F )f
2
with C2 (F ) = N N−1 and ρLS (SU(N )) ≥ N2 , Gross hypercontractivity [6, 2] (∥es∆HS f ∥Lq ≤ ∥f ∥Lp
q−1
whenever e2ρLS s = eN s ≥ p−1
) applied at p = 4, s = N1 ln q−1
3 yields
∥f ∥Lq = e

sC2 (F )

∥e

s∆HS


f ∥Lq ≤

q−1
3

1−1/N 2

∥f ∥L4 ≤

q − 1 1/4
3 ,
3

proving (17). For (18), g(U ) := ∇X Tr U = Tr(U X) is also an exact eigenfunctionR−∆HS g = C2 (F )g
(since left-invariant ∇X commutes with bi-invariant ∆HS ). By 2-Weingarten,
| Tr(U X)|4 dU =
√
2
(∥X∥4HS − N1 ∥X 2 ∥2HS ) ≤ N 22−1 ≤ N32 for all N ≥ 2 (Lean T25), so N ∥g∥L4 ≤ 31/4 . Since
N 2 −1
the heat semigroup es∆HS has positive kernel, |es∆HS g|√≤ es∆HS |g|, so Gross hypercontractivity
1−1/N 2 31/4 ≤ 2q−1 31/4 ,
from p = 4 to 2q applies to complex-valued g and gives N ∥g∥L2q ≤ ( 2q−1
3 )
3
proving (18)–(19).

3.2

Termwise Weyl-product bijection (PE #3), mixed-tensor Casimir ordering
(PE #4), and convex exterior-power tail

\) is uniquely labeled by its Dynkin vector m = (m1 , . . . , mN −1 ) ∈ ZN −1 , with
Every irrep R ∈ SU(N
≥0
HS quadratic Casimir
C2 (m) =

N
−1
X

Gij mi mj +

i,j=1

N
−1
X

j(N − j)mj ,

Gij :=

j=1

min(i, j)(N − max(i, j))
> 0.
N

(20)

−1
Let S≤2 := {0, e1 , eN −1 , 2e1 , 2eN −1 , e1 + eN −1 , e2 , eN −2 } ⊂ ZN
≥0 denote the 8 irreps of degree ≤ 2

({1, F, F̄ , Sym2 , Sym2 , adj, Λ2 , Λ2 }), which are pairwise distinct for all N ≥ 5 (Lean T08).
Proposition 3.2 (Termwise Weyl-Product Injection and Zero-Subtraction Identity—Resolution of
r
PE #3). Let N ≥ 5, τ > 0, and Ur ∈ (0, 1) (1 ≤ r ≤ ⌊N/2⌋) satisfy d2Λr e−2τ C2 (Λ )/N ≤ Ur . Then:

Q
P
m
j
−1
N −1 N
−1
j
(a) For every individual irrep m ∈ ZN
and C2 (m) ≥ N
j=1
j=1 mj C2 (Λ ), hence
≥0 , dm ≤
j
term-by-term
d2m e−2τ C2 (m)/N ≤ Φ(m) :=

NY
−1

m

(21)

QN −1

−1 ≤ Q⌊N/2⌋ (1 −
r=1

j
Umin(j,N
−j) .

j=1
−1
(b) Summing Φ(m) over m ∈ ZN
≥0 gives

P

−1 Φ(m) =
m∈ZN
≥0

j=1 (1 − Umin(j,N −j) )

Ur )−2 , while summing over the 8 distinct multi-indices m ∈ S≤2 yields the exact identity
X

Φ(m) = (1 + 2U1 + 3U12 ) + 2U2 =: A0 + B1 .

(22)

m∈S≤2
4U 3

3U 2

(c) Consequently, with A1 := (1−U11 )2 , B2 := (1−U22 )2 , and 1 + E≥3 ≥
S≤2 obeys the strictly nonnegative zero-subtraction bound

Q⌊N/2⌋
r=3

(1 − Ur )−2 , removing

⌊N/2⌋

X
m∈S
/ ≤2

d2m e−2τ C2 (m)/N ≤

Y

(1 − Ur )−2 − (A0 + B1 )

r=1

≤ A1 + (2U1 + 3U12 + A1 )B1 + (A0 + A1 )B2
+ (A0 + A1 )(1 + B1 + B2 )E≥3 .
11

(23)


⊗m

j
−1
Proof. (a) The highest-weight vector vm = N
generates an irreducible submodule Vm ,→
j=1 vωj

NN −1 j N ⊗mj
QN −1 N mj
, giving dm ≤ j=1 j
. In (20), every Gij > 0 and every mj ∈ Z≥0 obeys
j=1 (Λ C )
PN −1
P −1
j
2
mj ≥ mj , so dropping i ̸= j terms gives C2 (m) ≥ N
j=1 C2 (Λ )mj
j=1 (Gjj + j(N − j))mj =

N

+1)
(since Gjj + j(N − j) = j(N −j)(N
= C2 (Λj )), proving (21). (b) Expanding the geometric series
N
QN −1
P
−1 =
j=1 (1 − Umin(j,N −j) )
m∈ZN −1 Φ(m) puts all irreps m in exact bijection with the monomials
≥0

Φ(m) (for even N , multiplying by (1 − UN/2 )−1 ≥ 1 only adds nonnegative terms). Evaluating
Φ(m) on the 8 distinct elements of S≤2 gives 1 + U1 + U1 + U12 + U12 + U12 + U2 + U2 = A0 + B1 .
P
(c) Subtracting (22) termwise from m∈ZN −1 Φ(m), using (1 − U1 )−2 ≤ A0 + A1 (Lean T06) and
≥0

(1 − U2 )−2 ≤ 1 + B1 + B2 (Lean T07), and expanding (A0 + A1 )(1 + B1 + B2 )(1 + E≥3 ) − (A0 + B1 )
(exact identity in Lean T05) proves (23).
Proposition 3.3 (Complete Mixed-Tensor Casimir Ordering Outside S≤2 —Resolution of PE #4).
For every N ≥ 6:
+1)
(a) Every m ∈
/ {0, e1 , eN −1 } satisfies C2 (m)/N ≥ x2 (N ) := 2(N −2)(N
= 2(1 − N1 − N22 ).
N2
−1
(b) Every m ∈ ZN
≥0 \ S≤2 —including all mixed-tensor representations—satisfies
3(N − 3)(N + 1)
2
3
C2 (m)
≥ x3 (N ) :=
=3 1−
− 2
2
N
N
N
N


> 1.

(24)

Proof. Because every coefficient in (20) is strictly positive, C2 (m) is strictly increasing in every
coordinate mj ∈ Z≥0 . For (a), any m ∈
/ {0, e1 , eN −1 } dominates ej (2 ≤ j ≤ N − 2), 2e1 , 2eN −1 , or
e1 + eN −1 , whose minimum Casimir/N is C2 (Λ2 )/N = x2 (N ) (Lean T11–T13). For (b), any m ∈
/ S≤2
j(N −j)(N +1)
≥ x3 (N ),
either has some mj ≥ 1 with 3 ≤ j ≤ N − 3 (dominating ej with C2 (ej )/N =
N2
Lean T14), or is supported on {1, 2, N − 2, N − 1} with (a, b) := (m1 + mN −1 , m2 + mN −2 ) ∈
/
{(0, 0), (1, 0), (2, 0), (0, 1)}. Thus m dominates (up to conjugation) one of the six minimal boundary
vectors:
2
+3)
−1
• a ≥ 3: 3e1 ( 3(N −1)(N
, Lean T15) or mixed tensor 2e1 + eN −1 ( 3N +2N
, Lean T16);
N2
N2
2

−1
• a ≥ 1, b ≥ 1: e1 + e2 ( 3(NN 2−3) , Lean T17) or mixed tensor e2 + eN −1 ( 3N −2N
, Lean T18);
N2
4(N −1)
4(N −2)(N +2)
, Lean T19) or mixed tensor e2 + eN −2 ( N , Lean T20).
• b ≥ 2: 2e2 (
N2
Every one of the 7 boundary cases dominates x3 (N ) > 1 (Lean T44) for all N ≥ 6.
2

Theorem 3.4 (Monotone r = 2, . . . , 5 Splitting and Convex Binary-Entropy Tail on [6/N, 1/2]). Let
N ≥ N0 ≥ 11 and C > 0, with τ (N ) = ln N + C.
2
r
(a) For each r ∈ {2, 3, 4, 5}, Ur (N ; C) := Nr e−2τ (N )C2 (Λ )/N satisfies
1
Ur (N ; C) ≤
exp
(r!)2

2r(r − 1) 2r2
+ 2
N0
N0

!

r(r − 1)
r2
ln N0 − 2C r −
− 2
N0
N0

!!

,

(25)

which is strictly decreasing in N ≥ N0 and in C > 0.
(b) For 6 ≤ r ≤ ⌊N/2⌋ (empty for N = 11; present for N ≥ N6 := max(N0 , 12)), set x = r/N ∈
−τ C2 (Λr )/N ≤
r
[6/N, 1/2] and fN (x) := −(1 − x) ln N − ln x − 1−x
x ln(1 − x) − C(1 − x). Then dΛ e
′′ (x) > 0 on (0, 1/2], and h(x) := f
erfN (x) , fN
6/x (x) satisfies
′

h (x) ≥ 1 − ln

4
3

 

+C >

2
+C > 0
3

∀ x ∈ (0, 1/2].

(26)

Thus fN (x) ≤ M6 (N6 ; C) := max(fN6 (6/N6 ), fN6 (1/2)) uniformly for all N ≥ N6 , and whenever
M6 < 0 and e12M6 < 1,
⌊N/2⌋

Y

(1 − Ur )−2 ≤ 1 + Ep6 ,

Ep6 := L6 eL6 ,

r=6

12

L6 :=

2e12M6
.
(1 − e2M6 )(1 − e12M6 )

(27)


2

Proof. (a) Combine Nr ≤ N r /r! with the exact identity C2 (Λr )/N = r − r(r−1)
− Nr 2 (Lean T09),
N
which is strictly increasing in N ≥ r + 1 (Lean T22), while lnNN and lnNN
2 decrease for N ≥ 3. (b) Since
r
N
N
H
(x)
r
2
(H2 (x) = −x ln x−(1−x) ln(1−x)) and C2 (Λ )/N > r(1−x), dΛr e−τ C2 (Λ )/N ≤ erfN (x) .
r ≤e
′′ (x) = ϕ(x)/x3 with ϕ(x) = −2 ln(1 − x) − x ; since ϕ(0) = 0 and
Differentiating twice gives fN
1−x
1−2x
ϕ′ (x) = (1−x)
>
0
on
(0,
1/2),
f
is
strictly
convex
on
(0,
1/2]
and
attains
its maximum at an
N
2


endpoint {6/N, 1/2}. Now fN (1/2) = − 12 ln N +2 ln 2− 12 C decreases in N , while h′ (x) = ln(6/x)−1+
ln(1−x)+x
4
+C ≥ ln 12−1+(2−4 ln 2)+C = 1−ln(4/3)+C > 23 +C (since e1/3 > 25
18 > 3 , Lean T21), so
x2
fN (6/N ) = h(6/N ) decreases in N ≥ N6 . Finally ln
and eL6 − 1 ≤ L6 eL6 .

Q⌊N/2⌋
r=6

(1 − Ur )−2 ≤ 2

P∞

m=1

P∞

r=6 e

2mrM6 ≤ L
6

4

Courant–Fischer 3-Block Witten–Laplacian Gap, Parseval Gradients, and Tilts

4.1

Airtight Courant–Fischer 3-block Witten–Laplacian spectral gap (MO #2)

For any single-link conditional law dµi (U ) ∝ e−Hi (U ) dU with
Hi (U ) = H1 (U ) + Hrem (U ),

H1 (U ) := −

8
X

xF,s (U ) = 2 Re Tr(U C),

Hrem (U ) :=

s=1

8
X
s=1

hrem,s (U ),
(28)

let dν1 (U ) = Z1−1 e−H1 (U ) dU be the pure fundamental-mode
measure, where ∥H1 ∥∞ ≤ 8xF ,
q
√
xF
4 2
N
√
√4 xF . We first prove
∥H1 ∥L2 ≤ N xF (via ∥xF,s ∥L2 ≤ 2N ), and ∥C∥HS =
2 ∥H1 ∥L2 ≤
N
the two representation-theoretic lemmas needed for the 3-block operator completely from scratch.

\) have dimensions
Lemma 4.1 (Multiplicity-1 Peter–Weyl Multiplication Norm). Let R1 , R2 ∈ SU(N
†
F
2
d1 , d2 , let ϕM (U ) := Tr(M ρ (U )) (M ∈ MN (C)), and let VR := span{ρR
ab } ⊂ L (SU(N )). If
mult(R1 ⊂ F ⊗ R2 ) = 0, then ⟨u1 , ϕM u2 ⟩ = 0 for all ur ∈ VRr . If mult(R1 ⊂ F ⊗ R2 ) = 1, then
s

⟨u1 , ϕM u2 ⟩L2 (SU(N )) ≤

min(d1 , d2 )
∥M ∥HS ∥u1 ∥2 ∥u2 ∥2 .
max(d1 , d2 )

(29)

√
Proof. Write ur (U ) = dr Tr(A†r ρRr (U )) with ∥Ar ∥HS = ∥ur ∥2 (r = 1, 2). If mult(R1 ⊂ F ⊗ R2 ) = 0,
Peter–Weyl orthogonality gives ⟨u1 , ϕM u2 ⟩ = 0. If the multiplicity is 1, let Wp: Cd1 ,→ F ⊗ Cd2 be an
isometric intertwiner (W † W = Id1 ). By Schur orthogonality, ⟨u1 , ϕM u2 ⟩ = d2 /d1 Tr(A1 W † (M † ⊗
p
p
A†2 )W ), whose modulus is bounded by d2 /d1 ∥A1 ∥HS ∥M † ⊗ A†2 ∥HS = d2 /d1 ∥M ∥HS ∥u1 ∥2 ∥u2 ∥2 .
Applying
Frobenius reciprocity (mult(R2 ⊂ F̄ ⊗ R1 ) = 1) to ⟨u1 , ϕM u2 ⟩ gives the symmetric factor
p
d1 /d2 ; taking the minimum yields (29).
Theorem 4.2 (Airtight Courant–Fischer 3-Block Witten–Laplacian Spectral Gap for All N ≥ 7).
Let N ≥ N0 ≥ 11, V1 (U ) := − 12 ∆HS H1 (U ) = 12 λfree
1 H1 (U ) = 2 Re Tr(U CV ) with ∥CV ∥HS =
√
N 2 −1
⊥
2N ∥C∥HS ≤ 2 N xF and ∥V1 ∥∞ ≤ 4N xF . Consider the orthogonal decomposition 1 = H1 ⊕
H2 ⊕ H≥3 in L2 (SU(N ), R), where H1 = (VF ⊕ VF̄ )R , H2 = (Vadj ⊕ VSym2 ⊕ VSym2 ⊕ VΛ2 ⊕ VΛ2 )R ,
L
and H≥3 = ( m∈S
/ ≤2 Vm )R . Then:
(a) Pointwise elimination of |∇HS H1 |2 and Courant–Fischer max-min: The unitary ground−1/2
state map Φ(f ) := Z1 e−H1 /2 f conjugates −Lν1 on L2 (ν1 ) to the real self-adjoint Witten–
Schrödinger operator LH1 = −∆HS + 14 |∇HS H1 |2 + V1 on L2 (dU ) with ground state ψ0 =
−1/2

Z1 e−H1 /2 (eigenvalue 0) and second eigenvalue λ1 (ν1 ). Dropping 14 |∇HS H1 |2 ≥ 0 pointwise
before restricting to 1⊥ yields unconditionally
λ1 (ν1 ) ≥

inf

ψ∈L2 (SU(N ),R)
ψ⊥1, ∥ψ∥2 =1

13

ψ, (−∆HS + V1 )ψ .

(30)


(b) Exact block-tridiagonal structure of −∆HS + V1 on 1⊥ : Because V1 ∈ H1,R is pure degree 1:
• P≥3 V1 P1 ≡ 0 identically for all N ≥ 2 (zero direct H1 ↔ H≥3 coupling);
• P1 V1 P1 ≡ 0 (δ11 = 0) for all N ≥ 4 and P2 V1 P2 ≡ 0 (δ22 = 0) for all N ≥ 6 by ZN center
parity (Lean T29–T30).
(c) Exact off-diagonal norms β12 (N ) and Perron–Frobenius B23 (N ): For every N ≥ N0 ≥
11,
s
∥P2 V1 P1 ∥op
β12 (N )
2
2
≤
:=
xF ,
4+ 2
N
N
N0
N0 − 1
(31)
s
∥P≥3 V1 P2 ∥op
β23 (N )
λmax (B23 (N0 ))
≤
:= 2
xF ,
N
N
N0
where B23 (N ) > 0 is the 3 × 3 symmetric matrix with entries (33) below, each strictly decreasing
in N ≥ 7.
(d) 3-block Schur spectral gap and Holley–Stroock Hrem perturbation: Writing a1 := 1−N0−2 ,
x2 := 2(1 − N0−1 − 2N0−2 ), a3 := x3 (N0 ) − 4xF > a1 , and a2,eff := x2 − (β23 /N )2 /(a3 − a1 ) > 0,
q

(a2,eff − a1 )2 + 4(β12 /N )2
λpure
λ1 (ν1 )
≥
:=
,
N
N
2
λ1 (µi )
λpure
≥ cgap := e− osc(Hrem )
.
N
N
a1 + a2,eff −

(32)

−1/2

Proof. (a) Let ψ0 = Z1 e−H1 /2 and ψ1 be orthonormal real eigenfunctions of real self-adjoint LH1
with eigenvalues 0 and λ1 (ν1 ). Because dim span{ψ0 , ψ1 } = 2, there exists a unit real combination
ψ = c0 ψ0 + c1 ψ1 (c20 + c21 = 1) with ⟨ψ, 1⟩ = 0. Since 14 |∇HS H1 |2 ≥ 0 pointwise everywhere on SU(N ),
⟨ψ, (−∆HS + V1 )ψ⟩ ≤ ⟨ψ, LH1 ψ⟩ = 0 · c20 + λ1 (ν1 )c21 ≤ λ1 (ν1 ).
Taking the infimum over all real unit ψ ⊥ 1 proves (30) unconditionally!
(b) Every function in H1 is linear in (U, U † ), and V1 = Tr(U CV ) + Tr(U † CV† ) is also linear in
(U, U † ). Hence V1 ψ1 is a degree-2 polynomial in (U, U † ), lying wholly in F ⊗2 ⊕(F ⊗ F̄ )⊕ F̄ ⊗2 = 1⊕H2 ;
therefore P≥3 V1 P1 ≡ 0 identically! Under U 7→ e2πi/N U , H1 has ZN N -ality ±1, while H2 has N alities {0, ±2} (mod N ). Multiplying H1 by V1 gives N -alities {0, ±2}, disjoint from {±1} (mod N )
for N ≥ 4 (Lean T29), so P1 V1 P1 ≡ 0. Multiplying H2 by V1 gives N -alities {±1, ±3}, disjoint from
{0, ±2} (mod N ) for all N ≥ 6 (differences lie in {1, 2, 3, 4, 5}, Lean T30), so P2 V1 P2 ≡ 0.
(c) Exact derivation of β√12 (N ) via skew-Hermitian 2-Weingarten cancellation: Write any real unit
vector f ∈ H1,R as f (U ) = N (Tr(U A) + Tr(U † A† )) with ∥A∥2HS = 12 , and set R := ∥CV ∥2HS ∥A∥2HS =
√
1
2
N (W + W̄ ), W := Tr(U CV ) Tr(U A))
2 ∥CV ∥HS . Decompose√V1 f = Y1 + Y2 into degree ±2 (Y1 :=
†
†
and degree 0 (Y2 := N (Z + Z̄), Z := Tr(U CV ) Tr(U A )). For every N ≥ 5, center symmetry
U 7→ e2πi/N U satisfies e4πi/N ̸= 1 and e8πi/N ̸= 1, whence Y1 ⊥ Y2 , P0 Y1 = 0, P1 Y2 = 0, and
E[W 2 ] = 0, so ∥P2 (V1 f )∥22 = 2N E[|W |2 ] + Var(Y2 ). Decompose M := CV A† = H + K into Hermitian
H = H † and skew-Hermitian K = −K † , and set h := (Tr H)2 , k := | Tr K|2 , t := ∥H∥2HS , u := ∥K∥2HS .
Using |Z|2 = |W |2 , E[Z] = N1 Tr M , and the exact SU(N ) second-Weingarten weights Wg(12 ) = N 21−1
and Wg(2) = − N (N12 −1) [14, 4]:
R + h + k ∥CV† A∥2HS + t + u
−
,
2N E[|W | ] = 2N
N2 − 1
N (N 2 − 1)
"

#

2

"

Var(Y2 ) = 2N

R
h+k
N2 + 1
+
+
(h − k)
N 2 − 1 N 2 (N 2 − 1) N 2 (N 2 − 1)

∥CV† A∥2HS + t + u + 2(t − u)
−
.
N (N 2 − 1)
#

14


Summing the two lines, both skew-Hermitian coefficients cancel identically for every N ≥ 3:
1
−

+

1

N2 + 1

=0

(coefficient of k),

1
2
1
−
+
=0
N (N 2 − 1) N (N 2 − 1) N (N 2 − 1)

(coefficient of u).

N2 − 1

N 2 (N 2 − 1)

−

N 2 (N 2 − 1)

2∥C † A∥2

HS
Dropping − N (NV 2 −1)
≤ 0 and applying N × N Cauchy–Schwarz h = (Tr H)2 ≤ N ∥H∥2HS = N t (so
2

4h
2N +2−4
2
† 2
− N (N4t2 −1) ≤ − N 2 (N
2 −1) ) and h ≤ | Tr(CV A )| ≤ R, the h-coefficient telescopes via N 2 (N 2 −1) = N 2
(Lean T31), yielding

2
2
2
2(2N 2 − 1)
1
4+ 2
∥CV ∥2HS .
+
R
=
∥CV ∥2HS =
2
2
2
N −1 N
N (N − 1)
N
N −1
q
√
∥P V1 P1 ∥op
Substituting ∥CV ∥HS ≤ 2 N xF and taking square roots gives 2 N
≤ N2 4 + N 22−1 xF ≤
∥P2 (V1 f )∥22 ≤ 2N


β12 (N0 )
N0 .

Exact derivation of B23 (N ) via multiplicity-1 Peter–Weyl norms: Write any real unit vector
u ∈ H2 orthogonally as u = u0 + (uS + ūS ) + (uL + ūL ) with u0 ∈ Vadj real (∥u0 ∥2 = x0 ), uS ∈ VSym2
√
√
(∥uS ∥2 = x1 / 2), uL ∈ VΛ2 (∥uL ∥2 = x2 / 2), so x20 + x21 + x22 = 1. Multiplying by V1 = ϕC † + ϕC †
V

V

2dadj 2dadj
dS
dS
dS
dL
dL
dL
+
, (B23 )11 =
+
+
, (B23 )22 =
+
+
,
d21
d111
d21 dH
dS3
d111 dH
dL3
√
p
p
2dadj dS
2dadj dL
dS dL
(B23 )01 =
,
,
(B23 )02 =
,
(B23 )12 =
d21
d111
dH

(33)

(∥CV† ∥HS = ∥CV ∥HS ) maps H2 into H≥3 solely through five degree-3 conjugate pairs (all 10 irreps
pairwise distinct for every N ≥ 7, since Λ3 ∼
̸ Λ3 once N ≥ 7):
=
N (N +2)(N −1)
• R21 = 2e1 + eN −1 and R21 (d21 =
), reached with multiplicity 1 from F ⊗ adj and
2
2
F̄ ⊗ Sym ;
+1)
), reached with multiplicity 1 from F ⊗ adj and
• R111 = e2 + eN −1 and R111 (d111 = N (N −2)(N
2
2
F̄ ⊗ Λ ;
2
• RH = e1 + e2 and RH (dH = N (N3 −1) ), reached with multiplicity 1 from F ⊗ Sym2 and F ⊗ Λ2 ;
+2)
• RS3 = 3e1 = Sym3 and Sym3 (dS3 = N (N +1)(N
), reached with multiplicity 1 solely from
6
2
F ⊗ Sym ;
−2)
• RL3 = e3 = Λ3 and Λ3 (dL3 = N (N −1)(N
), reached with multiplicity 1 solely from F ⊗ Λ2 .
6
Applying Lemma 4.1 to each channel and summing the five orthogonal conjugate pairs (real-valuedness
doubles each holomorphic projection norm squared) yields ∥P≥3 (V1 u)∥22 ≤ ∥CV ∥2HS x⊤ B23 (N )x, where
B23 (N ) is the strictly positive symmetric 3 × 3 matrix (dimensions verified at N = 11 in Lean T32):
(B23 )00 =

with dadj = N 2 − 1, dS = N (N2+1) , dL = N (N2−1) . Every one of the six entries of B23 (N ) is strictly
decreasing in N for all N ≥ 7 (formally proven in Lean T33–T38). By the Perron–Frobenius
theorem for positive symmetric matrices, 0 < B23 (N ) ≤ B23 (N0 ) entrywise implies λmax (B23 (N )) ≤
λmax (B23 (N0 )) for all N ≥ N0 (with λmax (B23 (N0 )) bracketed rigorously via Sylvester leading
principal minors of µI − B23 (N0 ), e.g. λmax (B23 (11)) < 0.961498, Lean T43). Substituting ∥CV ∥HS ≤
√
p
∥P V P ∥
2 N xF gives ≥3 N1 2 op ≤ 2 λmax (B23 (N0 ))/N0 xF .
(d) Let ψ = ψ1 + ψ2 + ψ3 ∈ 1⊥ with ∥ψj ∥2 = yj (y12 + y22 + y32 = 1). Using −∆HS ≥ N a1 on
H1 , −∆HS ≥ N x2 (N0 ) on H2 (Proposition 3.3(a)), −∆HS + V1 ≥ N (x3 (N0 ) − 4xF ) = N a3 on H≥3
(Proposition 3.3(b) and ∥V1 ∥∞ ≤ 4N xF ), together with part (b) (P≥3 V1 P1 = P1 V1 P1 = P2 V1 P2 = 0)
and part (c),
⟨ψ, (−∆HS + V1 )ψ⟩
β12
β23
≥ a1 y12 + x2 y22 + a3 y32 − 2
y1 y2 − 2
y2 y3 .
N
N
N
When a3 > a1 , completing the square on y3 (exact algebraic identity in Lean T40) bounds (a3 −
/N )2 2
a1 )y32 − 2(β23 /N )y2 y3 ≥ − (βa23
y2 , reducing the form to the 2 × 2 quadratic form a1 (y12 + y32 ) +
3 −a1
15


a2,eff y22 − 2(β12 /N )y1 y2 , whose exact minimum over y12 + y22 + y32 = 1 is λpure /N (Lean T39, since
a1 ≥ λpure /N ). The Holley–Stroock perturbation principle [7] for dµi ∝ e−Hrem dν1 then multiplies
the Poincaré gap by e− osc(Hrem ) , proving (32).
Remark 4.3 (Role of 3-block β23 vs. Holley–Stroock on Hrem ). The 2-block bound (H1 ⊕ H≥2 ) uses
(2blk)
(2blk)
a2
= x2 −4xF , which degrades rapidly as xF grows toward 0.34 at N0 = 100 (λpure /N → 0.6247).
By contrast, our 3-block operator puts the pointwise penalty −4xF solely on H≥3 (where x3 (N0 ) → 3),
keeping a3 −a1 ≈ 2−4xF strictly separated from 0 and driving λpure /N → 0.9997 at N0 = 100 (+60%
gain). We also tested absorbing Hrem directly into the Witten–Laplacian potential − 12 ∆HS Hrem
instead of applying Holley–Stroock e− osc(Hrem ) ; near the tight frontier, the high-Casimir derivatives
of Hrem exceed λpure /N , so Holley–Stroock remains the sharper certified bound on Hrem (and is the
main reason cgap reaches 0.0071 at N0 = 100).

4.2

Parseval remainder gradient, conditioned Jensen floor Zbg , and one-sided
Hrem tilt

Proposition 4.4 (Exact Parseval L2 (Haar) Remainder Gradient with Explicit Guard 2τq x3 ≥ 1). Let
N ≥ N0 ≥ 11, q ≥ 2, Cq := C0 − ln(q − 1) (with C2 := C0 ), τq (N ) := ln N + Cq , and tq := τq (N )/N .
Suppose τq (N0 ) > 0 and the explicit monotone-decay guard
2 τq (N0 ) x3 (N0 ) ≥ 1

(34)

holds. Then for every unit X ∈ su(N ) (∥X∥HS = 1) and every irrep R ∈
/ {1, F, F̄ },
√
N ∥dπR (X)∥op e−tq C2 (R) ≤ M1,rem (q; N0 , C0 )


1

:= max 2e( 2 −x2 (N0 )) ln N0 −x2 (N0 )Cq ,

q


x3 (N0 ) e(1−x3 (N0 )) ln N0 −x3 (N0 )Cq .
(35)
′
1
1
q
Consequently, for any G ∈ L (SU(N )) ( q + q′ = 1), the remainder-gradient convolution h(U ) :=
R
†
SU(N ) (∇X δrem )(V U )G(V ) dV satisfies
√

(36)
∥ N h∥L2 (SU(N )) ≤ min B1,rem,√N (q), M1,rem (q; N0 , C0 ) ∥G∥Lq′ (SU(N )) .
(Note: if the guard (34) were ever violated, the degree-≥ 3 supremum over x ≥ x3 would occur at x∗ =
(2τq )−1 with value N (2τq )−1/2 e−1/2 ; our certifier strictly enforces (34) and certifies 2τ8 (N0 )x3 (N0 ) ≥
16.37 ≫ 1 across all frontiers in Table 2.)
Proof. For every degree-2 irrep R ∈ {adj, Sym2 , Sym2 , Λ2 , Λ2 }, R is a subrepresentation of F ⊗ F̄ or
F ⊗ F , hence ∥dπR (X)∥op ≤ 2∥X∥op ≤ 2∥X∥HS = 2. Since C2 (R)/N ≥ x2 (N ) ≥ x2 (N0 ) > 21 ,
√
√
1
N ∥dπR (X)∥op e−tq C2 (R) ≤ 2 N e−(ln N +Cq )x2 (N0 ) = 2e( 2 −x2 (N0 )) ln N −x2 (N0 )Cq ,
which decreases in N ≥ N0 . For any R ∈
/ S≤2 , Proposition 3.3(b) gives x := C2 (R)/N ≥ x3 (N ) ≥
P
2
x3 (N0 ) > 1 (Lean T44). Because
(−dπ
R (Ta ) ) = C2 (R)I in any HS-orthonormal basis {Ta } of
√
p a
su(N ), we have ∥dπR (X)∥op ≤ C2 (R) = N x, hence
√
√
√
N ∥dπR (X)∥op e−tq C2 (R) ≤ N x e−τq (N )x = x e(1−x) ln N −xCq .
1−2τ x
d √
Under (34), dx
( x e−τq x ) = 2√xq e−τq x ≤ 0 for all x ≥ x3 (N0 ), so the supremum over x ≥
x3 (N0 ) is attained at x = x3 (N0 ), and since 1 − x3 (N0 ) < 0, the resulting bound decreases in
b
N ≥ N0 , proving (35). For (36), the R-th Peter–Weyl matrix Fourier coefficient of h is h(R)
=
−tC
(R)
b
e 2 dπR (X)G(R)
(R ∈
/ {1, F, F̄ }). By Parseval’s identity on SU(N ),
√
X
2
b
∥ N h∥2L2 =
dR N e−2tC2 (R) ∥dπR (X)G(R)∥
HS
R∈{1,F,
/
F̄ }

≤ M1,rem (q)2

X
R∈{1,F,
/
F̄ }

16

2
b
dR e−2(t−tq )C2 (R) ∥G(R)∥
HS .


Since t − tq = ln(q−1)
and ρLS (SU(N )) ≥ N2 [2], Gross–Nelson hypercontractivity e−(t−tq )(−∆HS ) :
N
′
2
Lq → L2 (e2ρLS (t−tq ) ≥ q − 1 = q2−1
′ −1 ) bounds the second sum by ∥G∥ q ′ , while Hölder’s inequality
L
directly yields B1,rem,√N (q)∥G∥Lq′ ; taking the minimum gives (36).
2 +
Proposition 4.5 (Self-Contained Conditioned Jensen Floor Zbg,min ). Let V2 := ∥∆∥2L2 ≤ B0,F
a−1−ln
a
B0,rem (2)2 , and fix any cutoff a ∈ (0, 1). Set ca := (1−a)2 > 0,

V2
∥∆∥Lq
µ(a) := min
,
min
2
(1 − a) q∈{4,5,6,8,10} 1 − a


q !

(37)

,

and suppose µG := 1 − 7µ(a) > 0. Define the linear-tail penalty
Lpen (a) := min

q

!

6µ(a)

p

V2 ,

min

(6µ(a))

(p−1)/p

p∈{4,5,6,8,10}

∥∆∥Lp .

Then uniformly over all seven background staples S1 , . . . , S7 ∈ SU(N ),
7
Y

ca V2 + Lpen (a)
Zbg (S1 , . . . , S7 ) :=
Kt (V Sr ) dV ≥ µG exp −7
.
µG
SU(N ) r=1
Z


(38)

Proof. Define the good event G := {V ∈ SU(N ) : Kt (V Sr ) ≥ a for all 1 ≤ r ≤ 7}. For each r,
{Kt (V Sr ) < a} = {∆(V Sr ) < −(1 − a)} has Haar probability P(Er ) ≤ µ(a) by Markov’s inequality
applied to |∆|q (q ∈ {2, 4, 5, 6, 8, 10}); by a union bound, P(G) ≥ 1 − 7µ(a) = µG > 0. On G,
every ∆r := ∆(V Sr ) ≥ −(1 − a) obeys the elementary concave bound ln(1 + u) ≥ u − ca u2 for all
u ≥ −(1 − a) (since g(u) := u−ln(1+u)
is strictly decreasing on (−1, ∞), attaining its supremum ca at
u2
u = −(1 − a)). Applying Jensen’s inequality to the conditioned Haar measure 1G dV /P(G) gives
7
1 X
Zbg ≥ P(G) exp
(∆r − ca ∆2r ) dV
P(G) r=1 G

Z

For each r,

R

2
2
G ∆r dV ≤ ∥∆∥L2 = V2 . Moreover, since

−

Z
G

∆r dV =

Z
Gc

∆r dV =

Z
Er

∆r dV +

R

!

.

SU(N ) ∆r dV = 0 and ∆r < 0 on Er , we have

Z
Gc \Er

∆r dV ≤

Z
Gc \Er

|∆r | dV.

c
Now P(Gc \ Er ) ≤
j̸=r P(Ej ) ≤ 6µ(a), so Hölder’s inequality yields − G ∆r dV ≤ P(G \
Er )(p−1)/p ∥∆∥Lp ≤ Lpen (a) for every p ∈ {2, 4, 5, 6, 8, 10}. Summing over r = 1, . . . , 7 and dividing
by P(G) ≥ µG proves (38). Maximizing the right-hand side over a ∈ {0.10, 0.15, 0.20, 0.25, 0.30, 0.40}
yields our certified Zbg,min .

R

P

Proposition 4.6 (Self-Contained One-Sided Hrem Jensen and Taylor–Bennett Tilt). Let dµi (U ) =
Zµ−1
e−H1 (U )−Hrem (U ) dU and dν1 (U ) = Z1−1 e−H1 (U ) dU be as in (28), with ∥H1 ∥∞ ≤ b := 8xF ,
i
∥H1 ∥L2 ≤ h1,2 := 8xF,L2 , ∥xrem,s ∥∞ ≤ xrem , and xtot := xF + xrem < 1. Set
ψ2 (b) :=

eb − 1 − b
,
b2

T1 (ν1 ) := 1 + 3 ψ2 (b) h21,2 ,

c2 (xtot ) :=

−xtot − ln(1 − xtot )
.
x2tot

Then:
(a) Taylor–Bennett moment tilt on ν1 : For every f ∈ H1,R ,
∥f ∥2L2 (ν1 ) ≤ T1 (ν1 ) ∥f ∥2L2 (SU(N )) .

(39)

(b) One-sided
With Hrem,max := 8xrem and E−Hrem := 8 xrem +
p Hrem Jensen bound:

2
c2 (xtot )( T1 (ν1 ) xF,L2 + xrem ) ,
dµi
(U ) ≤ eHrem,J ,
U ∈SU(N ) dν1
sup

Hrem,J := min osc(Hrem ), Hrem,max + E−Hrem .


17

(40)


(c) Tilt factors for L2 (µi ) gradients: For every f ∈ H1,R and every g ∈ L2 (SU(N )),
∥f ∥L2 (µi ) ≤ tiltg1 ∥f ∥L2 (SU(N )) ,
where tiltrem := exp

b+Hrem,J 
and tiltg1 := min
2

∥g∥L2 (µi ) ≤ tiltrem ∥g∥L2 (SU(N )) ,
q

(41)

eHrem,J T1 (ν1 ), tiltrem .


Proof. (a) By Jensen’s inequality and H1 dU = 0, Z1 = e−H1 dU ≥ 1. For every u ∈ [−b, b],
Taylor’s theorem gives eu ≤ 1 + u + ψ2 (b)u2 , hence e−H1 ≤ 1 − H1 + ψ2 (b)H12 . Now forR any f ∈ H1,R ,
f 2 has ZN N -alities {0, ±2}, whereas H1 ∈ H1,R has N -alities {±1}; for all N ≥ 4, H1 f 2 dU = 0
identically! By Cauchy–Schwarz and the exact L4 constant C4,4 (N ) = 3 on H1,R (Theorem 3.1(d)),
R

∥f ∥2L2 (ν1 ) ≤

Z

R

(1 + ψ2 (b)H12 )f 2 dU ≤ ∥f ∥22 + ψ2 (b)∥H1 ∥2L4 ∥f ∥2L4 ≤ (1 + 3ψ2 (b)h21,2 )∥f ∥22 ,

proving (39).
(b) For each staple s ∈ {1, . . . , 8}, let ys := xF,s + xrem,s ∈ [−xtot , xtot ]. Since hrem,s :=
− ln(1 + ys ) + xF,s = (ys − ln(1 + ys )) − xrem,s and 0 ≤ u − ln(1 + u) ≤ c2 (xtot )u2 for |u| ≤ xtot , we
have pointwise
−xrem ≤ hrem,s (U ) ≤ xrem + c2 (xtot )ys (U )2 .
Hence −Hrem (U ) ≤ 8xrem = Hrem,max (since Hrem =
Minkowski’s inequality gives
Eν1 [Hrem ] ≤

8 
X

s=1 hrem,s ),

P8

xrem + c2 (xtot ) ∥xF,s ∥L2 (ν1 ) + xrem

2 

and taking Eν1 [Hrem ] via

≤ E−Hrem

s=1

(using (39) on xF,s ∈ H1,R ). By Jensen’s inequality, e−Hrem dν1 ≥ e−Eν1 [Hrem ] ≥ e−E−Hrem , so
dµi
Re−Hrem (U ) ≤ eHrem,max +E−Hrem ; combining with the trivial oscillation bound eosc(Hrem )
dν1 (U ) =
e−Hrem dν
R

1

proves (40).
(c) For f ∈ H1,R , ∥f ∥2L2 (µi ) ≤ eHrem,J ∥f ∥2L2 (ν1 ) ≤ eHrem,J T1 (ν1 )∥f ∥22 , while for any g ∈ L2 (SU(N )),
dµi dν1
Hrem,J +b , proving (41).
i
Z1 ≥ 1 and e−H1 ≤ eb give dµ
dU = dν1 dU ≤ e

5

Global Uniformity and Monotonicity for All N ≥ N0 and t ≥
(ln N + C0 )/N (MO #4)

A subtle pitfall in large-N certified bounds is that checking a finite grid of N values does not prove
the theorem for all N ≥ N0 , nor does checking t = (ln N + C0 )/N alone prove it for all larger t
(smaller coupling γ = 1/(2N t)). We resolve MO #4 completely by establishing monotonicity at every
single node of the directed acyclic graph (DAG) leading from (N, C) to αWv16 (N, C):
Theorem 5.1 (Complete DAG Monotonicity in N ≥ N0 and C ≥ C0 ). Fix N0 ≥ 11 and C0 > 0
hi
such that our certificate verifies αW
(N0 , C0 ) < 1 with 2τ8 (N0 , C0 )x3 (N0 ) ≥ 1. Let N ≥ N0 and
v16
t ≥ (ln N + C0 )/N , so C := N t − ln N ≥ C0 . Then every intermediate bound in the certificate chain
satisfies:
1−2(ln N +C)
+C
0
(1) Fundamental parameters: δ0 (N, C) = ln N
satisfies ∂δ
< 0 whenever
∂N =
N2
N3
2(ln N0 + C0 ) > 1 (automatic
for all N0 ≥ 11, C0 > 0), while η0 (N, C) = exp(δ0 (N, C) − C)
√ =

1
exp lnNN
2η0
2 − C(1 − N 2 ) strictly decreases in both N ≥ N0 and C ≥ C0 ; hence B0,F (N, C) =
√
and B1,F (N, C) = 2η0 are strictly decreasing in both N ≥ N0 and C ≥ C0 .
e−2C , and wΛ2 (N, C) =
(2) Degree-2 exact L2 weights: wadj (C) = e−2C , wSym2 (N, C) = 1+1/N
2

1
2
4
1
2
2 exp ( N + N 2 ) ln N − 2C(1 − N − N 2 ) are strictly decreasing in N ≥ N0 and C ≥ C0 (since
1 − N1 − N22 > 0 increases in N ≥ 3 while lnNN and lnNN
2 decrease). Likewise c2,Sym2 (N )/N =
1
−2
−1/2
2(1 + N ) and (1 − N )
strictly decrease in N ≥ N0 .

18


(3) All degree-2 and fundamental Lq factors: The universal constants of Theorem 3.1 (∥χadj ∥Lq ,
1/4 , 2q−1 31/4 , (2k)!1/(2k) /k!1/(2k) ) are strictly independent of N and C;
∥χSym2 ,Λ2 ∥Lq , 31/4 , q−1
3 3
3
the odd-moment guard q < N0 remains valid for every N ≥ N0 since q < N0 ≤ N .
(4) Exterior-power factors Ur (r = 1, . . . , 5) and convex tail Ep6 : By Theorem 3.4, U1 , . . . , U5
2
and M6 (N ; C) (hence Ep6 ) are strictly decreasing in both N ≥ N0 and C ≥ C0 . Because B0,deg≥3
in (23) is a polynomial with strictly nonnegative coefficients in (U1 , A1 , B1 , B2 , E≥3 ) (Lean T05),
every B0,rem (q), KLq , ∆Lq , and B1,rem,√N (q) is nonincreasing in N ≥ N0 and C ≥ C0 .
(5) Conditioned Jensen floor Zbg,min : In Proposition 4.5, for each fixed cutoff a, µ(a) and Lpen (a)
are nonincreasing in (V2 , ∆Lq ), hence nonincreasing in (N, C); therefore µG = 1 − 7µ(a) and the
right-hand side of (38) are nondecreasing in√(N, C).
(6) Effective star bounds N Z1F,L2 , Z1rem,∞ , N Z1rem,∇ , xF , xrem : Every telescoping and Hölderinterpolated term in Appendix A is a positive sum of products of nonincreasing factors divided by
Zbg,min (nondecreasing), hence strictly nonincreasing in (N, C). Consequently dlo = 1 − xF − xrem
is nondecreasing in (N, C).
(7) 3-block Witten–Laplacian spectral gap cgap : As N increases, a1 (N ) = 1 − N −2 , x2 (N ),
x3 (N ), and a3 (N )−a1 (N ) all strictly increase (Lean T22, T41); meanwhile β12 (N )/N , every entry
of B23 (N ) > 0 (Lean T33–T38), λmax (B23 (N ))/N , and β23 (N )/N strictly decrease! Therefore
a2,eff increases and λpure /N increases in (N, C). Since osc(Hrem ) = 8(−xtot −ln(1−xtot )+2xrem )
decreases in (xF , xrem ), cgap = e− osc(Hrem ) λpure /N is strictly nondecreasing in (N, C).
(8) Tilts, Parseval remainder gradient, and final contraction αWv16 : In Proposition 4.6, ψ2 (b),
T1 (ν1 ), c2 (xtot ), E−Hrem , Hrem,J , tiltg1 , and tiltrem are all nonincreasing in (N, C) (note h1,2 =
8
N (N xF,L2 ) decreases even faster due to the explicit 1/N ). In Proposition 4.4, 2τq (N )x3 (N ) ≥
2τq (N0 )x3 (N0 ) ≥ 1 persists for all N ≥ N0 and C ≥ C0 , and M1,rem (q;√N, C) is strictly decreasing
√
√
√
N
√sddiff
in (N, C). Hence N sdsame and N sddiff are nonincreasing, cs = NN√sdcsame
and
c
=
d
N cgap
gap
are strictly decreasing in (N, C) (with an additional explicit 1/N factor!), and finally αint , f21 ,
and αWv16 (N, C) are strictly decreasing in both N ≥ N0 and C ≥ C0 , while mOS (N, C) ≥
− 12 ln αWv16 (N, C) is strictly increasing!
Proof. Every monotonicity assertion in items (1)–(8) is an immediate consequence of elementary
calculus and the referenced propositions and Lean theorems: specifically, for any positive rational
functions
√ fi ↓, gj ↑ with positive denominators, sums and products of fi decrease, fi /gj decreases,
(b−a)2 +4β 2
is strictly increasing in a, b and strictly decreasing in β ≥ 0 (its partial derivatives
2
1
b−a
u
√
≤ 0), and 1−v
) > 0 and √ −2β2
is strictly increasing in u > 0 and
2 (1 ±
(b−a)2 +4β 2
(b−a) +4β 2

a+b−

are

v ∈ (0, 1). Evaluating the entire DAG once at (N0 , C0 ) with outward-rounded 256-bit rational interval
arithmetic therefore certifies every (N, t) with N ≥ N0 and t ≥ (ln N + C0 )/N simultaneously!

6

Certified 256-Bit Zero-Float Results, Ablation Study, and
Lean 4.36.0 Verification

Our standalone, zero-dependency, zero-float Python certifier src/verify_all_n_d4_hk_v2.py implements 256-bit outward-rounded rational interval arithmetic (QIV, denominator 2256 ) using strictly
Python standard-library modules (fractions, math.isqrt, json, hashlib, ast), verified by its
built-in AST gate AST_AUDIT = (0, 0, 0) (0 float literals, 0 ast.Div nodes, 0 float() calls). Executed
on OVH Limburgo in 11.85 s, it generates all four JSON certificates in data/certificates/ together
with data/verification_report.json, and passes 73/73 adversarial tests under pytest -W error.
Tables 1–3 transcribe all certified numbers verbatim from data/verification_report.json.
Figures 1–3 visualize the sharpened all-N frontier, the smooth 5-stage ablation ladder plus 3-block
spectral-gap rescue, and the certified global monotonicity in N ∈ [11, 200] and C0 ∈ [2.987, 3.440].

19


1/4

Table 1: Certified universal all-SU(N ) moment, sharp C4,4 Gross hypercontractivity, convex binaryentropy tail, Perron–Frobenius B23 , and degree-2 split invariants (10/10 rows, verbatim from
cert_01_universal_invariants.json).
# Scope

Invariant

Exact Expression

256-bit Enclosure

1 All SU(N ), N ≥2

∥ Tr U ∥L10 (k=5)

(5!)1/10 = 1201/10

[1.614054, 1.614055]

Structural Role

Exact SU(N )= U(N )
hom. deg. moment
(23 ·3!)1/6 = 481/6
[1.906368, 1.906369]
Exact SU(N )= U(N )
2 All SU(N ), N ≥2
∥ Tr(U 2 )∥L6 (k=3)
power-sum z(2k )
(!6)1/6 = 2651/6
[2.534395, 2.534396]
Exact subfactorial
3 All SU(N ), N ≥6
∥χadj ∥L6
(!4=9, !6=265); zero shift
(7201/6 + 481/6 )/2
[2.450081, 2.450082]
Removes Sym2 , Λ2 from
4 All SU(N ), N ≥2
∥χSym2 ,Λ2 ∥L6
C0 − ln(q−1)
5 All SU(N ), N ≥5
supH1,R ∥f ∥L4 /∥f ∥L2
31/4
[1.316074, 1.316075]
Sharp 2-Weingarten
C4,4 (N )=3 fourth root
6 All SU(N ), N ≥5
Gross L4 →L6 on H1,R (5/3) · 31/4
[2.193456, 2.193457]
2.28× sharper than
L2 →L6 factor q−1=5
7 All N ≥12
inf (0,1/2] h′ (x) − C
1 − ln(4/3)
[0.712317, 0.712318]
Strict monotonicity of
fN (6/N ) (Lean T21)
8 N ≥12, C0 =2.987
Convex tail max M6 (12) − ln212 + 2 ln 2 − 2987
[−1.349659,
−1.349658]
Exact
bin. ent. endpoint;
2000
e12M6 < 10−7
9 All N ≥11
λmax (B23 (11))
Sylvester 3×3 PF bracket [0.961497, 0.961498]
Monotone PF ceiling for
β23 /N (Lean T43)
full /B split
Deg-2 split gain at q=4 [1.3115, 1.3116]
Zero-sub. deg ≥3 cuts
10 N ≥11, q=4, C0 =2.987 B0,rem
0,rem
B0,rem (4) by >1.31×

Table 2: Certified all-N strong-coupling Wv16 contraction frontiers on 4D D4 (8/8 families, tight
to 0.001 in C0 , verbatim from cert_02_allN_frontiers.json). Here ∆C0 := C0 − C0base measures
improvement relative to the legacy 2-block/r ≤ 3 baseline envelope C0base = 3.440 (N0 ≤ 15, matching
Table 3 Part A S0 within 0.0104), 3.060 (N0 ∈ {20, 30}), and 2.960 (N0 ∈ {50, 100}) used in
src/verify_all_n_d4_hk_v2.py. Every family breaks C0 < 3, N ≥ 100 breaks C0 < 2.70, and all
satisfy 2τ8 (N0 )x3 (N0 ) ≥ 16.37 ≫ 1.
(2blk)

# Family
1
2
3
4
5
6
7
8

6.1

All N ≥11
All N ≥12
All N ≥13
All N ≥15
All N ≥20
All N ≥30
All N ≥50
All N ≥100

C0 (exact)
2987/1000
2967/1000
73/25
571/200
139/50
2733/1000
1351/500
2677/1000

C0

∆C0

2.987 −0.453
2.967 −0.473
2.920 −0.520
2.855 −0.585
2.780 −0.280
2.733 −0.327
2.702 −0.258
2.677 −0.283

(3blk)

λpure
N

λpure
N

0.9830
0.9848
0.9842
0.9820
0.9695
0.9096
0.7910
0.6247

0.9887 0.1946 1.1900 0.968442 0.016033
0.9903 0.1730 1.2106 0.995909 0.002050
0.9913 0.1661 1.1989 0.980724 0.009732
0.9929 0.1503 1.1795 0.955814 0.022596
0.9954 0.1070 1.1958 0.979387 0.010414
0.9976 0.0595 1.1659 0.949455 0.025933
0.9990 0.0258 1.1345 0.923961 0.039543
0.9997 0.0071 1.1674 0.995166 0.002423

clo
gap

αhi
1-link

αhi
Wv16

mlo
OS

γmax (N0 )
0.092852
0.091711
0.091158
0.089878
0.086569
0.081510
0.075596
0.068660

Standalone pure-Init Lean 4.36.0 verification and explicit trust boundary

The companion Lean 4.36.0 file lean/AllND4HeatKernelV2.lean (zero imports beyond Init,
compiled under lean -DwarningAsError=true with exit code 0 and 0 warnings) formally
proves 56 publicly audited theorems (T01–T56), every single one verified via #print axioms
in data/lean_axioms_audit.txt: 0 sorryAx, 0 Classical.choice, 0 Lean.ofReduceBool (20
strictly zero-axiom theorems, 35 depending solely on [propext], and 1 depending on [propext,
Quot.sound]). Table 4 states the exact formalization boundary transparently, and Table 5 records
the verbatim SHA-256 digests of all certified data artifacts.
Remark 6.1 (Candid Scope: Fixed Unit Lattice Spacing a = 1 Strong-Coupling Regime). All
results in this paper hold at fixed unit lattice spacing a = 1 in the strong-coupling scaling window
1
1
t ≥ (ln N +C0 )/N , i.e. γ = 2N
t ≤ 2(ln N +C0 ) = O(1/ ln N ) (e.g. γ ≤ 0.092852 at N = 11, γ ≤ 0.068660
at N = 100). In particular, this is a rigorous lattice strong-coupling uniqueness and OS mass-gap
theorem for all N ≥ 11 simultaneously, and does not resolve the continuum-limit (a → 0, γ → ∞) Clay
Yang–Mills existence and mass-gap problem, nor does it yet cross the large-N Gross–Witten–Wadia
/ D4 first-order phase transition near C0 ∼ O(1) with γ = O(1). What it does establish, with zero
20


Table 3: Part A: Tight 5-stage ablation ladder at N0 = 11 (every C0∗ tight to 0.0001, plus appleshi
to-apples αW
at fixed C0 = 3.440). Part B: Full intermediate diagnostic profile across 6 frontier
v16
families (verbatim from cert_03_ablation_and_diagnostics.json).
Part A: 5-Stage Ablation Ladder at N0 = 11 (tight to 10−4 in C0∗ , plus fixed-C0 = 3.440)

1
2
3
4
5

λpure
N

C0∗

# Stage

lo
Zbg

xhi
F

∗
xhi
rem αWv16 (C0 ) αWv16 (3.440)

S0: Baseline (r≤3, 2-blk, L2 →Lq )

3.4296 0.9836 0.9734 0.1304 0.0631
S1: +r=4, 5 Convex Tail +tel3
3.0793 0.9771 0.9348 0.1505 0.0575
S2: +Deg-2 Split + Parseval L2
3.0126 0.9582 0.9345 0.1760 0.0590
S3: +Sharp 31/4 + Gross L4 →Lq
2.9867 0.9830 0.9277 0.1332 0.0878
S4: +PF B23 3-Block Witten–Lapl. 2.9866 0.9887 0.9276 0.1333 0.0879

Gain

—

0.998391
0.995549
0.996757
0.993907
0.996379

0.520932
0.007232
0.004578
0.003578
0.003578

1.00×
72.0×
113.8×
145.6×
145.6×

—
—
—
—
—

chi
d

hi
f21

Part B: Full Intermediate Diagnostic Profile Across Frontier Families
# Family (C0 )
6 All N ≥11 (2.987)
7 All N ≥12 (2.967)
8 All N ≥15 (2.855)
9 All N ≥20 (2.780)
10 All N ≥50 (2.702)
11 All N ≥100 (2.677)

lo
Zbg

xhi
F

hi
hi
xhi
rem Hrem,J osc

tilthi
g1

chi
s

0.9277
0.9268
0.9087
0.8945
0.8761
0.8677

0.1328
0.1394
0.1760
0.2138
0.2912
0.3386

0.0874 1.4405 1.6252
0.0930 1.5366 1.7443
0.0954 1.5792 1.8881
0.1065 1.7702 2.2296
0.1559 2.6420 3.6563
0.1947 3.3636 4.9430

2.0655
2.1665
2.2148
2.4361
3.7549
5.3796

0.02496
0.02549
0.02493
0.02578
0.02966
0.03668

0.00885 1.1498
0.00899 1.1530
0.00876 1.1496
0.00884 1.1547
0.00802 1.1780
0.00781 1.2201

unrefereed dependencies and 256-bit zero-float + Lean 4.36.0 machine verification, is the sharpest
uniform all-N strong-coupling threshold on 4D D4 (C0 = 2.987 < 3 for all N ≥ 11, C0 = 2.677 < 2.70
for all N ≥ 100), where the 3-block Perron–Frobenius Witten–Laplacian operator eliminates the
2-block large-N spectral-gap collapse.

A

Complete Closed-Form Expansion of All Telescoping and Spectator Channels

To eliminate every shorthand and guarantee 1:1 traceability between the paper and src/
verify_all_n_d4_hk_v2.py, we write out every degree-2-split remainder norm, s-shift gradient bound, telescoping expansion, dual-operator norm, and 6-triangle spectator channel in closed
form.

A.1

Degree-2-split remainder norms B0,rem (q), KLq , ∆Lq , and s-shift gradient norms
B1,rem,√N (q)

0 −2C0
Let wadj := e−2C0 , wSym2 := 1+1/N
e
, and wΛ2 := 12 exp ( N20 + N42 ) ln N0 − 2C0 (1 − N10 − N22 )
2
0


0

denote the uniform-in-N degree-2 L2 -weight upper bounds, with Casimir ceilings c2,adj /N = 2,
c2,Sym2 /N ≤ 2(1 + N10 ), c2,Λ2 /N ≤ 2, and dimension factor ι0 := (1 − N0−2 )−1/2 (since dim SU(N ) =
P
N 2 − 1, every direction X ∈ su(N ) with ∥X∥HS = 1 satisfies ∥∇X f ∥2L2 = N 21−1 a ∥∇Ta f ∥2L2 for any
(R)
class function f , giving N ∥∇X χR ∥2L2 = NNC22−1
= ι20 C2N(R) !).
• Degree-2-split B0,rem (q), KLq , and ∆Lq (q ∈ {2, . . . , 12}): With Cq := C0 −ln(q −1) (C2 := C0 ),
let B0,full (q) and B0,deg≥3 (q) be the square roots of the factorized remainder and zero-subtraction
degree-≥ 3 bounds (23) evaluated at Cq . At q = 2, orthogonality of the 5 degree-2 irreps and H≥3
2
2
2
2 and
gives B0,deg2,L
+ 2wΛ
2 := wadj + 2w
2
Sym2


B0,rem (2) := min B0,full (2),

q


2
2 .
B0,deg2,L
2 + B0,deg≥3 (2)

For q ≥ 3, the triangle inequality and Theorem 3.1(b) avoid shifting the 5 degree-2 irreps by

21


Certified 't Hooft threshold C0 in τ(N) = ln N + C0

Uniform All-N (∀ N ≥ N0) Mass-Gap Frontier on 4D D4 SU(N) Heat-Kernel Yang--Mills
Sub-3.00 certified regime (C0 < 3)
C0 = 3.000 benchmark

3.4

C0 = 2.700 benchmark
Prior baseline (r ≤ 3, 2-block)
Version 1 (C0 = 3.013 at N ≥ 11)
This work v2 (Thm. 1.1: 2.987 → 2.677)

3.2

N ≥ 11 : C0 = 2.987 < 3

3.0

2.8

N ≥ 100 : C0 = 2.677 < 2.70

2.6
11 12 13

15

20

4 × 101

30

50

6 × 101

100

Minimum rank N0 (uniform mass gap proved simultaneously for all N ≥ N0)

Figure 1: Left: Certified uniform-all-N contraction frontier C0 (N0 ) across all eight threshold families
(N0 = 11, 12, 13, 15, 20, 30, 50, 100), breaking C0 < 3 at N ≥ 11 (2.987) and C0 < 2.70 at N ≥ 100
hi
hi
(2.677). Right: Certified Wv16 contraction αW
< 1 versus single-link α1-link
> 1 across all 8 families.
v16
− ln(q − 1):
B0,deg2 (q) := wadj ∥χadj ∥Lq + 2(wSym2 + wΛ2 )∥χSym2 ,Λ2 ∥Lq ,
B0,rem (q) := min B0,full (q), B0,deg2 (q) + B0,deg≥3 (q) ,


q

1 + 2U1 (Cq ) + B0,full (q)2 , ∥1 + δF ∥Lq + B0,rem (q) ,

q

2U1 (Cq ) + B0,full (q)2 , ∥δF ∥Lq + B0,rem (q) ,

KLq := min
∆Lq := min


with ∥1 + δF ∥Lq gated by q < N0 (Theorem 3.1(c)).
• s-shift gradient bound and degree-2-split B1,rem,√N (q) (q ∈ {2, . . . , 8}): Because
√
supu≥0 u e−su = (2se)−1/2 for every s > 0, multiplying every mode R in the shifted L2 Parseval
ι2

(R) −2sC2 (R)/N
0
sum by NNC22−1
e
≤ 2se
bounds the Lq -gradient norms via an auxiliary s-shift optimized
2 9 7 3 19 27
over the finite rational grid s ∈ { 25
, 50 , 20 , 5 , 20 , 20 }:

ι0
B1,deg≥3,√N (q) := min √
B0,deg≥3 (Cq − s),
s
2se

ι0
B1,full,√N (q) := min √
B0,full (Cq − s).
s
2se
c

c

c

2,adj
2,Sym
2
2
2
2 2,Λ
√
At q = 2, setting B1,deg2,
:= ι20 wadj
+ 2wΛ
2 N
N + 2wSym2
N
N ,L2


B1,rem,√N (2) := min B1,full,√N (2),

q

2

2


gives


2
√
B1,deg2,
+ B1,deg≥3,√N (2)2 .
N ,L2

For q ∈ {3, . . . , 8}, hypercontractivity on each degree-2 eigenfunction and (19) on χadj give
q

hyp
gR
(q) := ι0 c2,R /N (q − 1)c2,R /N (R ∈ {adj, Sym2 , Λ2 }),

2q − 1 1/4 
hyp
gadj (q) := min gadj
(q), 2(q!)1/(2q)
3
,
3


hyp
B1,rem,√N (q) := min B1,full,√N (q), wadj gadj (q) + 2wSym2 gSym
2 (q)


hyp
√
+ 2wΛ2 gΛ
2 (q) + B1,deg≥3, N (q) .

22


(b) Witten--Laplacian 3-Block vs.\ 2-Block Gap
100

C0 = 3.000

1.0

3.4

10−1

3.3

3.2

3.0793

3.1

10−2
3.0126
2.9867

3.0

2.9866

αWv16 (C0 = 3.440) (log scale)

αWv16 at fixed C0 = 3.440

3.4296

Pure spectral gap floor λpure/N

Tight frontier C0* (N ≥ 11) (αWv16 ∈ (0.993, 0.999))

(a) 5-Stage Ablation Ladder at N0 = 11
3.5

0.9

0.8

0.7
3-block PF B23(N0) Witten--Laplacian ( ≥ 0.9887)
2-block Witten--Laplacian (drops to 0.6247)

10−3

2.9
S0
Base

S1
+r4,5
+tel3

S2
+Deg2
+Pars.

S3
+31/4
+Gross

3-block spectral-gap gain (+60% at N0 = 100)

0.6
1112

S4
+PF B23
3-blk

15

20

30

50

100

Minimum rank N0 (at Table 2 frontier C0* (N0))

Figure 2: Left: Tight 5-stage ablation ladder at N0 = 11 (every stage tight to 10−4 in C0∗ , delivering
a 145.6× reduction in αWv16 at fixed C0 = 3.440). Right: 3-block Perron–Frobenius B23 spectral-gap
rescue versus 2-block collapse across N0 ∈ [11, 100] (+60% gain at N0 = 100).
Fractional q ∈ [2, 12] values of B0,rem , KLq , ∆Lq , B1,rem,√N are evaluated via exact log-convex
Lyapunov interpolation between consecutive integer nodes.

A.2

dual
dual
Dual-operator norms δFdual , δrem
, and ∇δrem
′

For any link U ∈ SU(N ) and function G ∈ Lq (SU(N )) ( 1q + q1′ = 1, q ≥ 2), the convolution operators
against the fundamental mode δF , remainder δrem , and remainder gradient ∇X δrem (∥X∥HS = 1)
satisfy:
N ∥δFdual ∥Lq := η0 κF (q),

N ∥δF ∗ G∥L2 ≤ N ∥δFdual ∥Lq ∥G∥Lq′ ,

dual q
∥δrem
∥L := min B0,rem (q), e−τq (N0 )x2 (N0 ) ,
(43)

dual q
∥δrem ∗ G∥L2 ≤ ∥δrem
∥L ∥G∥Lq′ ,

√

N ∥(∇X δrem ) ∗ G∥L2 ≤

√

(42)


√

dual q
N ∥∇δrem
∥L ∥G∥Lq′ ,

dual q
N ∥∇δrem
∥L := min B1,rem,√N (q), M1,rem (q) ,
(44)


q−1 1/4
where κF (2) = 1, κF (q) = min(q−1, 3(1−θ)/4 ) for q ∈ (2, 4] with θ = 1/q−1/4
for
1/4 , and κF (q) = 3 3

q > 4 (Theorem 3.1(d)). Formula (42) holds because χF ∗χF = N −1 χF puts the factor N −1 e−tC2 (F ) =
′
N −1 η0 on VF ⊕VF̄ , so ∥N (δF ∗G)∥2 = η0 ∥P1 G∥2 ≤ η0 supf ∈H1,R ,∥f ∥2 =1 ∥f ∥Lq ∥G∥Lq′ by Lq –Lq duality!
′
Formula (43) follows identically by Parseval + Gross hypercontractivity e−(t−tq )(−∆HS ) : Lq → L2 ,
since e−tq C2 (R) ≤ e−τq x2 for all R ∈
/ {1, F, F̄ }; and (44) is Proposition 4.4.

A.3

Exact degree-2 and degree-3 telescoping of a 7-staple product

For any 7 background heat kernels Kr := Kt (V Sr ) = 1 + ∆r (∆r = δF,r + δrem,r , r = 1, . . . , 7), exact
telescoping identities hold pointwise:
7
Y

(1 + ∆r ) − 1 =

7
X

r=1

r=1

7
Y

7
X

(1 + ∆r ) − 1 =

r=1

r=1

∆r +
∆r +

7 k−1
X
X

7
Y

∆j ∆k

k=2 j=1

m=k+1

X

7
X

∆i ∆j +

1≤i<j≤7

Km
X

k=3 1≤i<j<k

(tel2 ),
∆i ∆j ∆k

(45)
7
Y

Km

(tel3 ).

(46)

m=k+1

Observe that the combinatorial counts in (45)–(46) are: 7 single terms, 72 = 21 pairs, k − 1 terms

at index k ∈ {2, . . . , 7} in tel2 (with mK = 7 − k spectator Km factors), and k−1
terms at index
2
k ∈ {3, . . . , 7} in tel3 (with mK = 7 − k spectator Km factors).


23


(a) Strict Monotonicity in N ≥ 11 (C0 = 2.987)

10−1
3
αWv16 (N) (hi, log)

10−2

10

OS mass gap mOS(N) (lo)

2

−3

1

10−4

1.0

0

0.8

10−1

0.6

αWv16 (C0) (hi, log)
Single-link gap cgap = λ1(μ)/N (lo)

0.4
10−2
0.2

0
11

15

20

30

50

100

Single-link spectral gap floor cgap

4

Block contraction αWv16 (log scale)

10

OS mass gap mOS(N) ≥ − 12 ln α

Block contraction αWv16 (log scale)

10

(b) Strict Monotonicity in C0 ≥ 2.987 (∀ N ≥ 11)

0

0.0

200

3.0

Rank N at fixed C0 = 2987/1000 = 2.987

3.1

3.2

3.3

3.4

't Hooft parameter C0 at fixed N0 = 11 (∀ N ≥ 11)

Figure 3: Left: Certified global monotonicity in N ∈ [11, 200] at fixed C0 = 2.987 (αWv16 plunges
from 0.9684 to 0.000105; mOS climbs from 0.0160 to 4.585). Right: Certified coupling monotonicity
in C0 ∈ [2.987, 3.440] at N0 = 11 (αWv16 drops 270× and mOS climbs to 2.817).

A.4

Closed-form bounds for N Z1F,L2 , Z1rem,∞ ,

√
N Z1rem,∇ , and Z1rem,L2

For N Z1F,L2 := supS1 ,...,S7 N ∥ δF (V U † ) 7r=1 Kt (V Sr ) dV ∥L2 (dU ) :
• Leading
1-staple term: Because δF ⊥ 1 and δF ⊥ δrem , the single-staple integral
√ reduces to
R
δF (V U † )δF (V Sr ) dV , whose√L2 (dU ) norm times N is bounded by η0 ∥δF ∥L2 = 2η02 ; summing
7 staples gives leadN Z1F := 7 2η02 .
K
• tel2 bound: Inserting (45) and applying (42) + Hölder ( p10 + p21 + m
pK ≤ 1) yields
R

Q

7
X
√
(tel )
(k − 1)
N Z1F,L2 2 = 7 2η02 +
k=2


inf

1
+ p2 + 7−k
≤1
p0
pK
1


7−k
N ∥δFdual ∥Lp0 ∥∆∥2Lp1 ∥K∥L
pK .

• tel3 bound (explicit TF,R , TR,R ): In the 21 quadratic
pairs ∆i ∆j = δF,i δF,j + δF,i δrem,j + δrem,i δF,j +
R
δrem,i δrem,j , the triple-fundamental integral δF (V U † )δF,i δF,j dV = 0 vanishes identically for all
N ≥ 4 by ZN odd-moment vanishing (Theorem 3.1(c))! The remaining 21 × 2 = 42 mixed (F, R)
terms and 21 double-remainder (R, R) terms are bounded explicitly by
TF,R :=
TR,R :=


inf

1
+ q1 + q1 ≤1
q0
R
F

inf

1
+ q2 ≤1
q0
R


N ∥δFdual ∥Lq0 ∥δF ∥LqF B0,rem (qR ) ,


N ∥δFdual ∥Lq0 B0,rem (qR )2 ,

(47)
(48)

giving
7
X
√ 2
(tel3 )
N Z1F,L2 = 7 2η0 + 42 TF,R + 21 TR,R +
k=3

k−1
2

!

inf


1
+ p3 + 7−k
≤1
p0
pK
1


7−k
N ∥δFdual ∥Lp0 ∥∆∥3Lp1 ∥K∥L
pK ,

√
(tel )
(tel )
and N Z1F,L2 := min(N Z1F,L2 2 , N Z1F,L3 2 ). Then xF := 2(N Z1F,L2 )/Zbg,min (since ∥f ∥∞ ≤
√
√ p
√
2N
∥f
∥
on
H
,
as
|
Tr(U
A)|
≤
N
∥A∥
gives
|2
Re
Tr(U
A)|
≤
2
N N/2∥f ∥2 =
2
1,R
HS
√
2N ∥f ∥2 !) and N xF,L2 := (N Z1F,L2 )/Zbg,min .
√
For Z1rem,∞ (using B0 = B0,rem and r1 = 7B0,rem (2)2 ) and N Z1rem,∇ (using B0 = B1,rem,√N
and r1 = 7B1,rem,√N (2)B0,rem (2)), applying (45)–(46) gives min(tel2 (B0 , r1 ), tel3 (B0 , r1 )), where the

24


Table 4: Exact Lean 4.36.0 Trust Boundary (lean/AllND4HeatKernelV2.lean, 56 theorems, 0
sorryAx, 0 Classical.choice, 0 Lean.ofReduceBool).
Layer

Theorems

Axioms

Method

What Is Formally Verified vs.
Paper/Python

∅ / [propext]

Pure Init

B. Casimir & Convexity

T09–T22, T44 ∅ / [propext]

Pure Init

C. Weingarten & Gross

T23–T28

∅ / [propext]

Pure Init

D. 3-Blk Spectral Gap

T29–T43

∅, [propext], Quot.sound Pure Init

E. D4 Geometry & OS

T45–T49

∅ / [propext]

Pure Init

F. Certified Endpoints

T50–T56

∅ (zero axioms)

Pure Init

Homog. deg. non-collision,
!4=9, !6=265, zero-sub. identity,
8 distinct irreps
All 7 mixed-tensor Casimir floors
≥ x3 > 1, e1/3 > 25
> 43 , Λr
18
monotonicity
Sharp C4,4 (N )=3, ∇ Tr U L4
bound, Gross L4 →Lq dominance
(q=6, 8, 10)
ZN parity (δ11 =δ22 =0), β12
identity, all 6 B23 entries ↓
(N ≥7), Schur reduction,
Sylvester N =11
Wv16 incidence conservation,
(2, 1) cancellation, even tiling,
Θ1 (T2 (x))=Θ0 (x), L=4 partition
Exact rational inequalities
αhi
Wv16 < 1 and strict
monotonicity across Tables 2–3

Analytic bridge

—

Classical math

PDF + QIV Peter–Weyl, Gross LSI,
Holley–Stroock, reflection
positivity, Dobrushin–Shlosman,
256-bit QIV
(AST_AUDIT= (0, 0, 0))

A. Exact moments & Weyl T01–T08

Table 5: Verbatim SHA-256 certificate manifest (data/certificates/MANIFEST.json; manifest
digest a8f6e6e3043fa6e94fd3aefe6374eab8aea98b581ad2af24060b6addcc675fe8).
Artifact Path

SHA-256 Digest

data/certificates/cert_01_universal_invariants.json
data/certificates/cert_02_allN_frontiers.json
data/certificates/cert_03_ablation_and_diagnostics.json
data/certificates/cert_04_d4_combinatorics_and_monotonicity.json
data/verification_report.json

5ae31e9f9f6f1d5866f986dfdf63537b797ebd49d4c809b772906ebb38c1a6a6
0d2edb9bce2ed1cafa263c8f0771b7586f1bf1a078bde4194ebf9ab802794980
1bfdb988625885bf87b2bf4d1bcc544f87c674ae9df346b2aa04c2ae6c299012
7472fc50ce71c2efd528f17b2bdf99907d59f5f2a7194f3397c22ecf3c2cd38e
5a4c462bc144d3fb826b5a0c925b6d5d4a39137a4f86ccc79dd6c8c9403b97c7

three explicit quadratic channels (RF,F , RF,R , RR,R ) of tel3 (B0 , r1 ) are
RF,F (B0 ) :=
RF,R (B0 ) :=
RR,R (B0 ) :=


inf

1
+ q2 ≤1
p0
F


B0 (p0 ) ∥δF ∥2LqF ,


inf

1
+ q1 + q1 ≤1
p0
R
F


inf

1
+ q2 ≤1
p0
R

(49)


B0 (p0 ) ∥δF ∥LqF B0,rem (qR ) ,

(50)


(51)

B0 (p0 ) B0,rem (qR )2 ,

yielding
tel2 (B0 , r1 ) = r1 +

7
X

(k − 1)

k=2

inf


1
+ p2 + 7−k
≤1
p0
pK
1


B0 (p0 ) ∥∆∥2Lp1 ∥K∥7−k
LpK ,

tel3 (B0 , r1 ) = r1 + 21 RF,F (B0 ) + 42 RF,R (B0 ) + 21 RR,R (B0 )
+

7
X
k=3

k−1
2

!

inf

1
+ p3 + 7−k
≤1
p0
pK
1


B0 (p0 ) ∥∆∥3Lp1 ∥K∥7−k
LpK .

√
dual ∥ p of (44) in tel gives
Replacing B1,rem,√N (p0 ) by the sharper Parseval dual N ∥∇δrem
2
L 0
√
dual ∥ p of (43) in tel gives Z
N Z1rem,∇,L2 , and replacing B0,rem (p0 ) by ∥δrem
.
Finally,
2
2
L 0
1rem,L

25


xrem := Z1rem,∞ /Zbg,min , dlo := 1 − xF − xrem , and the same-staple covariance gradient satisfies
√

A.5

tiltg1 ·

N sdsame :=

√
N Z1F,L2
√
+
tilt
·
N Z1rem,∇,L2
rem
N0
Zbg,min dlo

Complete
6-triangle spectator expansions for N 3/2 y1F,L2 ,
√
and N sddiff

(52)

.

√

N y1rem,L2 ,

√

N ybg,∞ ,

For two distinct staples s ̸= s′ sharing a Color-0 bond e0 , differentiating xF,s , xrem,s , Zbg with respect
to a link Uj in staple s′ leaves
√ 6 spectator
√ triangles K1 , . . . , K6 (Km = 1 + ∆m )Qalongside the
differentiated kernel ∇Ks′ (∥ N ∇K∥Lq ≤ N ∥∇δF ∥Lq + B1,rem,√N (q)). Expanding 6m=1 (1 + ∆m )
P
Q
P
P
by degree-1 telescoping 1 + 6k=1 ∆k 6m=k+1 Km or degree-2 telescoping 1 + 6k=1 ∆k + 6k=2 (k −
Q
1)∆j ∆k 6m=k+1 Km :
√
R
• Fundamental channel N 3/2 y1F,L2 : Leading 0-spectator term δF (V U † )( N ∇Ks′ )(V Ss′ ) dV van√
ishes on ∇δrem and contributes leady1F := 2η02 . In degree-2 telescoping, the 6 single-spectator integrals splitR as ∇Ks′ ∆k = (∇δF )δF + (∇δF )δrem + (∇δrem )δF + (∇δrem )δrem ; the triple-fundamental
integral δF (∇δF )δF dV = 0 vanishes identically for all N ≥ 4 by ZN odd-moment parity
(Theorem 3.1(c))! The three surviving single-spectator channels are
bdF R :=
bdRF :=
bdRR :=

√

inf


N ∥δFdual ∥Lp0 B0,rem (p1 )

inf


N ∥δFdual ∥Lp0 B1,rem,√N (p1 ) ∥δF ∥Lp2 ,

inf


N ∥δFdual ∥Lp0 B1,rem,√N (p1 ) B0,rem (p2 ) ,

1
+ p1 + p1 ≤1
p0
1
2

1
+ p1 + p1 ≤1
p0
1
2

1
+ p1 + p1 ≤1
p0
1
2


N ∥∇δF ∥Lp2 ,


(53)
(54)


(55)

giving
(tel )

N 3/2 y1F,L1 2 =
(tel )

N 3/2 y1F,L2 2 =

√
√
+

2η02 +

6
X
1

1


inf

6−k

1

k=1 p0 + p1 + p2 + pK ≤1


√
6−k
N ∥δFdual ∥Lp0 ∥ N ∇K∥Lp1 ∥∆∥Lp2 ∥K∥L
pK ,

2η02 + 6(bdF R + bdRF + bdRR )
6
X

(k − 1)

k=2


inf

1
+ p1 + p2 + 6−k
≤1
p0
pK
1
2

(tel )


√
6−k
N ∥δFdual ∥Lp0 ∥ N ∇K∥Lp1 ∥∆∥2Lp2 ∥K∥L
pK ,

(tel )

and N 3/2 y1F,L2 := min(N 3/2 y1F,L1 2 , N 3/2 y1F,L2 2 ).
√
• Remainder channel N y1rem,L2 :
√
dual
N y1rem,L2 := ∥δrem
∥L2 B1,rem,√N (2)
+

6
X
1


inf

1

6−k

1

k=1 p0 + p1 + p2 + pK ≤1


√
dual p
∥δrem
∥L 0 ∥ N ∇K∥Lp1 ∥∆∥Lp2 ∥K∥6−k
.
p
K
L

√
R
• Background denominator derivative N ybg,∞ : Because ∇Ks′ (V Ss′ ) dV = 0 by Haar invariance,
the 0-spectator term vanishes identically and
√

N ybg,∞ :=

6
X
1

inf

1

 √

6−k

k=1 p1 + p2 + pK ≤1

• Assembled different-staple covariance gradient

√


6−k
∥ N ∇K∥Lp1 ∥∆∥Lp2 ∥K∥L
pK .

N sddiff : Applying the quotient rule to ∇Uj ln 1 +

26


Z1F +Z1rem 
yields
Zbg

√

!
√

N 3/2 y1F,L2
N ybg,∞ N Z1F,L2
1
tiltg1
+
N sddiff :=
2
dlo
N0 Zbg,min
N0
Zbg,min
!
√
√
N y1rem,L2
N ybg,∞
+ tiltrem
+
Z1rem,L2 .
2
Zbg,min
Zbg,min

(56)

√
Dividing (52) and (56) by N0 cgap yields cs and cd , which enter Theorem 2.2 to complete the entire
self-contained certificate chain.

References
[1] D. Bakry and M. Émery. Diffusions hypercontractives. In Séminaire de Probabilités XIX 1983/84,
volume 1123 of Lecture Notes in Mathematics, pages 177–206. Springer, Berlin, 1985.
[2] D. Bakry, I. Gentil, and M. Ledoux. Analysis and Geometry of Markov Diffusion Operators,
volume 348 of Grundlehren der mathematischen Wissenschaften. Springer, Cham, 2014.
[3] W. Celmaster. Gauge theories on the body-centered hypercubic lattice. Physical Review D,
26(10):2955–2962, 1982.
[4] B. Collins. Moments and cumulants of polynomial random variables on unitary groups, the
Itzykson–Zuber integral, and free probability. International Mathematics Research Notices,
2003(17):953–982, 2003.
[5] P. Diaconis and M. Shahshahani. On the eigenvalues of random matrices. Journal of Applied
Probability, 31A:49–62, 1994.
[6] L. Gross. Logarithmic Sobolev inequalities. American Journal of Mathematics, 97(4):1061–1083,
1975.
[7] R. Holley and D. Stroock. Logarithmic Sobolev inequalities and stochastic Ising models. Journal
of Statistical Physics, 46:1159–1194, 1987.
[8] A. Jaffe and E. Witten. Quantum Yang–Mills theory. In The Millennium Prize Problems, pages
129–152. Clay Mathematics Institute and American Mathematical Society, Providence, RI, 2006.
[9] I. G. Macdonald. Symmetric Functions and Hall Polynomials. Oxford University Press, Oxford,
2nd edition, 1995.
[10] P. Menotti and E. Onofri. The action of SU(N ) lattice gauge theory in terms of the heat kernel
on the group manifold. Nuclear Physics B, 190(2):288–300, 1981.
[11] K. Osterwalder and E. Seiler. Gauge field theories on a lattice. Annals of Physics, 110(2):440–471,
1978.
[12] E. M. Rains. Increasing subsequences and the classical groups. Electronic Journal of Combinatorics, 5:R12, 1998.
[13] E. Seiler. Gauge Theories as a Problem of Constructive Quantum Field Theory and Statistical
Mechanics, volume 159 of Lecture Notes in Physics. Springer, Berlin, 1982.
[14] D. Weingarten. Asymptotic behavior of group integrals in the limit of infinite rank. Journal of
Mathematical Physics, 19(5):999–1001, 1978.
[15] K. G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.

27
