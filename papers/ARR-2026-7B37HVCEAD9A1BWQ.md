# Recoverability Geometry: Exact CPTP Petz Channels, Quadratic Tracking, Markov Collapse, and Non-Circular Blind Embeddings

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7B37HVCEAD9A1BWQ/](https://airr.science/papers/ARR-2026-7B37HVCEAD9A1BWQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7B37HVCEAD9A1BWQ/ARR-2026-7B37HVCEAD9A1BWQ-v2.pdf](https://airr.science/papers/ARR-2026-7B37HVCEAD9A1BWQ/ARR-2026-7B37HVCEAD9A1BWQ-v2.pdf)
- **AIRR Identifier:** `ARR-2026-7B37HVCEAD9A1BWQ` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** recoverability geometry, Petz recovery channel, quantum Markov chains, conditional mutual information, multidimensional scaling, transverse-field Ising model, zero-float verification, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.05/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267b37hvcead9a1bwq.v2](https://n2t.net/ark:/77985/a1arr20267b37hvcead9a1bwq.v2)

## How to Cite

> Lluis Eriksson (2026). Recoverability Geometry: Exact CPTP Petz Channels, Quadratic Tracking, Markov Collapse, and Non-Circular Blind Embeddings. AIRR.SCIENCE, ARR-2026-7B37HVCEAD9A1BWQ (v2). https://airr.science/papers/ARR-2026-7B37HVCEAD9A1BWQ/

```bibtex
@article{arr_2026_7b37hvcead9a1bwq,
  author  = {Lluis Eriksson},
  title   = {{Recoverability Geometry: Exact CPTP Petz Channels, Quadratic Tracking, Markov Collapse, and Non-Circular Blind Embeddings}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7B37HVCEAD9A1BWQ (v2)},
  url     = {https://airr.science/papers/ARR-2026-7B37HVCEAD9A1BWQ/},
}
```

## Abstract

We present a fully self-contained analytical, formally assisted (Lean 4.36.0), and computationally verified framework for extracting effective geometry from quantum Markov recoverability data, resolving all structural, statistical, and methodological defects of Version 1 (ARR-2026-7B37HVCEAD9A1BWQ v1). First, we replace v1's nonlinear, non-CPTP post-normalized delta-regularized ansatz with the exact-support completely positive trace-preserving (CPTP) Petz recovery channel R^Petz_{B->BC}, establish the exact trace deficit and non-proportionality condition for convex-linearity failure of rho_B + delta I_B regularization, and prove an exact three-point non-monotonicity obstruction (R^2 = 3(a-b)^2 / (4(a^2-ab+b^2)) < 3/4 for y_3 < y_4 < y_2) showing why v1's Figure 1 could never match v1's Table (R^2 = 0.8325). Second, we prove a Circularity No-Go Theorem for separating-width threshold distances d_rec^(eps)(i->j) = min{w >= w_sep(i,j): E_rec(w) <= eps}: on any zero-correlation product state, d_rec^(eps)(i->j) = w_sep(i,j) = |i-j|-1 identically, recovering 1D chain order (R^2 = 0.9993) with max Delta_ijk = 1 (440/1320 ordered violations) from hardcoded lattice input alone. We resolve both circularity and traced-environment inversion (proved on an exact 4-qubit witness wit4 where E_rec^non-sep(0:3|{1}) = 0 < E_rec^sep(0:2|{1}) ~ 1.104e-3) via the lattice-agnostic pairwise log-recoverability dissimilarity D_pair(i,j) = -ln E_rec(i,j; empty) in the weak-correlation regime (max E_rec < 1), which passes the product-state null test (D_pair = +inf) yet reconstructs both a 1D L=12 TFIM chain (g=2.0: exact 12/12 order, Procrustes R^2 = 0.9988, 22/22=100% NN recall, 0/1320 triangle violations) and an open 2D 3x4 TFIM lattice (g=4.0: Procrustes R^2 = 0.9993, 34/34=100% NN recall, 0/1320 triangle violations) from quantum state data alone. Third, we prove the Quadratic Pinsker-Uhlmann Tracking Law E_rec(A,C;empty) >= (1/4) C_conn(A,C)^2 => xi_rec^pair = xi_corr/2 for fixed local dimensions and uniformly full-rank marginals, accompanied by exact L=64 Jordan-Wigner Majorana buffered-CMI benchmarks (w=2..12: xi_CMI/xi_ZZ in [0.501, 0.534] for g in [1.25, 4.0], vs. power-law dominance R^2_pow = 0.9969 > R^2_exp = 0.9637 at g=1.0). Conversely, we refute any universal lower bound xi_rec >= c xi_corr by proving Exact Markov Collapse (xi_rec = 0 while xi_corr = 1/ln(coth beta) -> inf) on 1D classical Ising chains alongside the pure GHZ sector floor E_rec = ln 2, and resolve v1's g=0.5 Table-vs.-Figure 1 anomaly via an exact SVD-fidelity L=14 placement and h-sweep audit. Eighteen Mathlib-free Lean 4.36.0 declarations (0 sorryAx), an AST-audited zero-float verifier (ZERO_FLOAT_AST_CLEAN, 24/24 red-team), and pytest (4/4) certify all algebraic, transfer-matrix, finite-state, and rational-interval bounds.

## Full Text

AIRR.SCIENCE · ARR-2026-7B37HVCEAD9A1BWQ v2 [Quantum Physics] 6 Dec 2026

Recoverability Geometry: Exact CPTP Petz Channels,
Quadratic Tracking, Markov Collapse, and Non-Circular
Blind Embeddings
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026

(ARR-2026-7B37HVCEAD9A1BWQ, Version 2)
Abstract

We present a fully self-contained analytical, formally assisted (Lean 4.36.0), and computationally
verified framework for extracting effective geometry from quantum Markov recoverability data, resolving all structural, statistical, and methodological defects of Version 1 (ARR-2026-7B37HVCEAD9A1BWQ v1).
First, we replace v1’s nonlinear, non-CPTP post-normalized δ-regularized ansatz with the exactsupport completely positive trace-preserving (CPTP) Petz recovery channel RPetz
B→BC , establish the
exact trace deficit and non-proportionality condition for convex-linearity failure of ρB + δIB regu2
3
larization, and prove an exact three-point non-monotonicity obstruction (R2 = 4(a3(a−b)
2 −ab+b2 ) < 4 for
2
y3 < y4 < y2 ) showing why v1’s Figure 1 could never match v1’s Table (R = 0.8325). Second, we
(ε)
prove a Circularity No-Go Theorem for separating-width threshold distances drec (i → j) = min{w ≥
(ε)
wsep (i, j) : Erec (w) ≤ ε}: on any zero-correlation product state, drec (i → j) = wsep (i, j) = |i − j| − 1
identically, recovering 1D chain order (R2 = 0.9993) with max ∆ijk = 1 (440/1320 ordered violations)
from hardcoded lattice input alone. We resolve both circularity and traced-environment inversion
non-sep
sep
(proved on an exact 4-qubit witness wit4 where Erec
(0:3|{1}) = 0 < Erec
(0:2|{1}) ≈ 1.104 ×
−3
10 ) via the lattice-agnostic pairwise log-recoverability metric Dpair (i, j) = − ln Erec (i, j; ∅) in the
weak-correlation regime (maxi̸=j Erec < 1), which passes the product-state null test (Dpair = +∞)
yet reconstructs both a 1D L = 12 transverse-field Ising chain (g = 2.0: exact 12/12 order, Procrustes R2 = 0.9988, 22/22 = 100% nearest-neighbor recall, 0/1320 triangle violations) and an open
2D 3 × 4 TFIM lattice (g = 4.0: Procrustes R2 = 0.9993, 34/34 = 100% nearest-neighbor recall,
0/1320 triangle violations) from quantum state data alone. Third, we prove the Quadratic Pinsker–
Uhlmann Tracking Law Erec (A, C; ∅) ≥ 14 Cconn (A, C)2 =⇒ ξrec = ξcorr /2 for fixed local dimensions
and uniformly full-rank marginals, accompanied by exact L = 64 Jordan–Wigner Majorana bufferedCMI benchmarks over strictly monotone windows (w ∈ {2, . . . , 12}: ξCMI /ξZZ ∈ [0.501, 0.534] for
2
2
g ∈ [1.25, 4.0], vs. power-law dominance Rpow
= 0.9969 > Rexp
= 0.9637 at criticality g = 1.0). Conversely, we refute any universal lower bound ξrec ≥ c ξcorr by proving Exact Markov Collapse (ξrec = 0
while ξcorr = 1/ ln(coth β) → ∞) on 1D classical Ising chains alongside the pure GHZ sector floor
Erec = ln 2, and we resolve v1’s g = 0.5 Table-vs.-Figure 1 anomaly via an exact SVD-fidelity L = 14
placement and symmetry-breaking h-sweep audit (left-anchored monotone ξ = 1.0672, R2 = 0.8138
vs. centered cat-state revival ξ = 1.5257, R2 = 0.6474 < 3/4). Eighteen Mathlib-free Lean 4.36.0 declarations (0 sorryAx), an AST-audited zero-float verifier (ZERO_FLOAT_AST_CLEAN, 24/24 red-team
checks), and pytest (4/4) certify all algebraic, transfer-matrix, finite-state, and rational-interval
bounds.

1

Introduction and Transparent Audit of Version 1

Extracting spatial geometry from quantum-information structure is a recurring theme in entanglement
area laws and minimal surfaces [10], tensor networks [11], holographic error correction [12], and
approximate quantum Markov chains [3, 4, 5, 6]. Rather than starting from entanglement entropy
alone, recoverability geometry asks what operational distance-like functionals arise from the fidelity of
reconstructing a tripartite state ρABC via a local recovery channel RB→BC acting only on a buffer B
while preserving correlations with a reference subsystem A, i.e., (idA ⊗ RB→BC )(ρAB ) ≈ ρABC [1, 2, 3].
1


Transparent audit of Version 1. Version 1 of this record (ARR-2026-7B37HVCEAD9A1BWQ v1,
imported from a 5-page revision note) outlined this operational program and surfaced a genuine
traced-environment pitfall, but suffered from five material defects that Version 2 resolves completely:
1. Non-self-contained definitions and missing protocol: Version 1 omitted the Petz recovery formula,
(ε)
the three collaring-rule axioms, drec , max-symmetrization, floor-censoring and fit-window rules,
∆ijk , ξcorr , exact block placements, and protocol steps 1–7 via “as in v1” pointers, and omitted
reference system A when describing recovery in Section 1. Sections 2 and 6 supply every definition,
axiom, formula, and protocol step in full.
2. Non-CPTP δ-regularization and Figure 1 vs. Table contradiction: Version 1 used ρB,δ = ρB + δIB
with post-application trace normalization (nonlinear and non-CPTP) and exhibited an Erec (4) >
Erec (3) upturn at g = 0.5 in Figure 1 that mathematically contradicts its Table’s R2 = 0.8325.
Theorem 2.3 replaces the map with the exact-support CPTP Petz channel, quantifies the δ-defect,
proves R2 < 3/4 for any non-monotone 3-point curve y3 < y4 < y2 , and Section 5.2 traces the
exact discrepancy to left-anchored (ξ = 1.0672, R2 = 0.8138) vs. centered (ξ = 1.5257, R2 = 0.6474,
cat-state revival at weak h = 10−3 ) placement.
3. Circularity of the separating-width MDS demonstration: Restricting 1D profiles to w ≥ wsep (i, j) =
(ε)
|i − j| − 1 hardcodes lattice separation into drec . Theorem 2.4 proves that even a zero-correlation
2
product state recovers 1D chain order (R = 0.9993) with max ∆ijk = 1, and Section 5.3 replaces
it with a genuinely blind pairwise recoverability metric Dpair (i, j) = − ln Erec (i, j; ∅) that passes
the product-state null test and reconstructs both 1D (L = 12) and 2D (3 × 4) lattices with 100%
nearest-neighbor recall and zero triangle violations.
4. Unproved Conjecture 4.1 and invalid 3-point empirical support: Version 1 proved no theorems,
used 3-point fits (w ∈ {2, 3, 4}) incapable of distinguishing exponential from algebraic decay,
and quoted both its own flagged unstable g = 0.5 row and the gapless critical point g = 1.0 as
confirmation of gapped-phase tracking. Theorems 3.1–3.2 establish the exact zero-buffer quadratic
tracking law ξrec = ξcorr /2 alongside an exact classical-Ising refutation (ξrec = 0, ξcorr → ∞) of
any universal lower bound, backed by 9-to-11-point strictly monotone L = 64 Jordan–Wigner
Majorana benchmarks (w = 2, . . . , 12).
5. Uncited references and absent formal/code verification: Every reference in the bibliography is cited
in text, including approximate quantum Markov chain and Markov-length literature [4, 5, 6, 8, 9,
14, 7], and all algebraic, transfer-matrix, finite-state, and rational-interval claims are backed by
standalone Lean 4.36.0 proofs, an AST-audited zero-float verifier, and reproducible Python scripts.
Scope and non-claims. All results apply to finite-dimensional quantum spin and fermionic systems
on finite graphs/lattices. We claim no unique emergent continuum manifold, no quantum-gravity
duality, and no thermodynamic-limit universality beyond the proved finite-size and exactly solvable
free-fermion/transfer-matrix theorems stated below.

2

Self-Contained Framework, CPTP Recovery, and No-Go Theorems

Definition 2.1 (Tripartite states, exact-support CPTP Petz channel, and recoverability error). Let
HABC = HA ⊗ HB ⊗ HC be a finite-dimensional Hilbert space, ρABC a density operator with marginals
ρAB = TrC ρABC , ρBC = TrA ρABC , ρB = TrAC ρABC , and ΠB the orthogonal projector onto supp(ρB ).
+
+
Let ρ+
B denote the Moore–Penrose pseudoinverse of ρB (ρB ρB = ρB ρB = ΠB ), and fix any reference
density operator τBC on HBC (canonically τBC = ρBC ). The exact-support Petz recovery channel
RPetz
B→BC : B(HB ) → B(HBC ) is
1/2

+1/2

RPetz
B→BC (XB ) := ρBC (ρB

+1/2

XB ρB

 1/2

) ⊗ IC ρBC + Tr (IB − ΠB )XB τBC .

2


(1)


With σABC := (idA ⊗ RPetz
B→BC )(ρAB ), the squared Uhlmann fidelity [2] and Petz recoverability error
(in nats) are
Fsq (ρ, σ) :=

 q√
√ √ 2
√ 2
ρ σ 1 = Tr
ρσ ρ ,

CPTP
Erec
(A:C|B) := − ln Fsq (ρABC , σABC ) ≥ 0.
(2)
The conditional mutual information (CMI) is I(A:C|B) := S(ρAB ) + S(ρBC ) − S(ρB ) − S(ρABC ) with
S(ρ) = − Tr(ρ ln ρ). For B = ∅ (HB = C), RPetz
∅→C (1) = ρC , giving σAC = ρA ⊗ ρC and the pairwise
zero-buffer recoverability error Erec (A, C; ∅) := − ln Fsq (ρAC , ρA ⊗ ρC ).

Definition 2.2 (Collaring rules, threshold/blind distances, symmetrization, and diagnostics). Let
G = (V, E) be a finite graph with graph distance dG , and let C = {R1 , . . . , Rm } be disjoint nonempty
coarse regions Ri ⊂ V . A collaring rule assigns to each ordered pair of distinct regions (A, C) (A =
̸ C)
and width w ∈ N a buffer subset BA,C (w) ⊆ V obeying three axioms:
(1) Disjointness: BA,C (w) ∩ (A ∪ C) = ∅;
(2) Nestedness: BA,C (w) ⊆ BA,C (w′ ) for all w ≤ w′ ;
(3) Separation: there exists a minimal separating width wsep (A, C) ∈ N such that for all w ≥
wsep (A, C), every path in G from A to C intersects BA,C (w).
(ε)

(ε)

For a threshold ε > 0, we set drec (Ri → Ri ) = dpers (Ri → Ri ) = 0, and for A =
̸ C define the
separating-width threshold distance, its persistent variant, and max-symmetrization by
d(ε)
rec (A → C) := min w ≥ wsep (A, C) : Erec (A:C|BA,C (w)) ≤ ε ,

(3)

′
′
d(ε)
pers (A → C) := min w ≥ wsep (A, C) : ∀w ≥ w, Erec (A:C|BA,C (w )) ≤ ε ,

(4)


max
:= max d(Ri → Rj ), d(Rj → Ri ) ,
Dij

(5)

with censoring cap wmax whenever the set is empty. By contrast, in the weak-correlation regime where
maxi̸=j Erec (Ri , Rj ; ∅) < 1, the lattice-agnostic (blind) pairwise log-recoverability dissimilarity uses no
graph structure or collaring rule:



0,

i = j,
Dpair (i, j) := − ln Erec (Ri , Rj ; ∅), i ̸= j, 0 < Erec (Ri , Rj ; ∅) < 1,


+∞,
i ̸= j, Erec (Ri , Rj ; ∅) = 0.

(6)

(Outside the weak-correlation regime, e.g., on a maximally entangled Bell pair where Fsq = 1/4 and
Erec = ln 4 > 1, − ln Erec < 0 loses non-negativity; one must either restrict to maxi̸=j Erec < 1 or
substitute the nonnegative shift ln(1 + 1/Erec ).) Given any finite symmetric dissimilarity matrix
D = (Dij )m
i,j=1 , we evaluate:
• Triangle-violation scores: ∆ijk := Dik − Dij − Djk over all m(m − 1)(m − 2) ordered triples of
distinct indices (i, j, k), with metricity holding iff maxi,j,k ∆ijk ≤ 0;
• Classical MDS embedding [14]: double-centered Gram matrix B = − 12 HD◦2 H with H = Im −
1/2
1
⊤
(and affinity kernel Kij = e−αDij
m 11 , taking the top d positive eigenpairs X = Vd Λd

diffusion maps [13]);

for

• Semilog fit-window and censoring policy: retain the maximal strictly decreasing prefix above
2
ηfloor = 10−14 ; require at least npts ≥ 4 points and Rexp
≥ 0.95 before quoting an exponential scale
2
2 ).
ξrec = −1/slope (reporting power-law Rpow alongside Rexp
Theorem 2.3 (Exact-support CPTP Petz channel vs. non-CPTP δ-regularization and 3-point R2 < 3/4
obstruction).
(a) Exact CPTP and Markov characterization: The map RPetz
B→BC in (1) is completely positive and
trace-preserving (CPTP) for every state ρBC , satisfies RPetz
B→BC (ρB ) = ρBC , and obeys (idA ⊗
Petz
RB→BC )(ρAB ) = ρABC iff I(A:C|B) = 0.
3


(b) Non-CPTP trace deficit and nonlinearity of v1’s δ-regularization: For any δ > 0, let Rδ (XB ) :=
 1/2
1/2
ρBC (ρB + δIB )−1/2 XB (ρB + δIB )−1/2 ⊗ IC ρBC . Then Rδ is CP but strictly trace-decreasing on
every nonzero state (positive semidefinite operator):
1 − Tr (idA ⊗ Rδ )(ρAB ) =


dB
X
λj δ

λ +δ
j=1 j

> 0,

(7)

where {λj } are the eigenvalues of ρB . Post-normalizing Φδ (X) := Rδ (X)/ Tr[Rδ (X)] always
fails scalar homogeneity on B(HB ) (Φδ (2X) = Φδ (X) ̸= 2Φδ (X)), and fails convex-linearity
on density operators D(HB ) whenever ρB has two distinct positive eigenvalues λ1 ̸= λ2 > 0
whose normalized images Φδ (|e1 ⟩⟨e1 |) ̸= Φδ (|e2 ⟩⟨e2 |) differ (automatic when ρBC is faithful, while
ruling out rank-1 pure ρBC = |ψ⟩⟨ψ| where Φδ collapses to a constant replacement channel). For
ρB = diag(999/1000, 1/1000) and δ = 1/1000, Python Suite A certifies trace defect 1499/106 and
midpoint nonlinearity gap 499/2998 (with integer mode-deficit helpers in Lean 4.36.0).
(c) Exact 3-point non-monotonicity obstruction: Let (x2 , x3 , x4 ) = (2, 3, 4) and yi = ln Ei satisfy
y3 < y4 < y2 (an upturn E4 > E3 below E2 ). Setting a = y2 − y3 > 0 and b = y4 − y3 > 0 with
a > b (u = a/b > 1), the ordinary least-squares coefficient of determination is identically
R2 =

3(a − b)2
3(u − 1)2
3
=
< ,
2
2
2
4(a − ab + b )
4(u − u + 1)
4

(8)

3ab
with strict gap 34 − R2 = 4(a2 −ab+b
2 ) > 0 (Lean 4.36.0: nonmonotone_three_point_r2_lt_three_
fourths).

Proof. (a) Complete positivity is immediate because both summands in (1) are Kraus-conjugation /
measure-and-prepare CP maps. Using TrC [ρBC ] = ρB gives
 +1/2

TrBC RPetz (XB ) = TrB ρB


+1/2

XB ρB

TrC (ρBC ) + Tr[(IB − ΠB )XB ] Tr(τBC )


= TrB [ΠB XB ] + TrB [(IB − ΠB )XB ] = Tr(XB ).
1/2

Since ker(ρB ) ⊆ ker(ρAB ) in the B-factor, (IB − ΠB ) annihilates ρAB , so RPetz (ρB ) = ρBC (ΠB ⊗
1/2
IC )ρBC = ρBC . Exact recovery iff I(A:C|B) = 0 is Petz’s sufficiency theorem [1].
λ2

j
(b) Taking the trace over A and C gives Tr[(idA ⊗ Rδ )(ρAB )] = TrB [(ρB + δIB )−1 ρ2B ] = j λj +δ
.
P
P
Subtracting from j λj = 1 yields (7), strictly positive because δ > 0 and j λj = 1 implies at least
one λj > 0. On two eigenstates |e1 ⟩⟨e1 |, |e2 ⟩⟨e2 | of ρB with λ1 =
̸ λ2 > 0 and distinct normalized
images ωk = Φδ (|ek ⟩⟨ek |), the trace weights tk = Tr[Rδ (|ek ⟩⟨ek |)] = λk /(λk + δ) are unequal, so
1
2
Φδ ( 12 |e1 ⟩⟨e1 | + 12 |e2 ⟩⟨e2 |) = t1t+t
ω1 + t1t+t
ω2 ̸= 21 (ω1 + ω2 ), breaking convex-linearity.
2
2
P
P
(c) Shift y by −y3 to obtain (a, 0, b) with mean ȳ = (a + b)/3, (xi − x̄)2 = 2, (xi − x̄)yi =
3(a−b)2
b − a, and SST = 23 (a2 − ab + b2 ). Hence SSR = (a − b)2 /2 and R2 = SSR
SST = 4(a2 −ab+b2 ) . Since
4(a2 − ab + b2 ) − 4(a − b)2 = 4ab > 0, we have R2 < 3/4.

P

Theorem 2.4 (Circularity no-go for separating-width distances, max-symmetrization, and exact MDS
centering).
(a) Product-state circularity no-go: On a 1D chain {0, . . . , L − 1} with single-site regions Ri = {i}
N
and wsep (i, j) = |i − j| − 1 (i ̸= j), any zero-correlation product state ρ = L−1
v=0 ρv satisfies
(ε)
CPTP
Erec (i:j|B) = 0 for every buffer B. Consequently, for every threshold ε ≥ 0, drec (i → j) =
(ε)
dpers (i → j) = wsep (i, j) = |i − j| − 1 identically, yielding exact 1D chain order and exact
collinear triangle violation ∆ijk = wsep (i, k) − wsep (i, j) − wsep (j, k) = 1 for every i < j < k (and

k < j < i, giving 2 L3 ordered violations; Lean 4.36.0: wSep_collinear_triangle_defect_one).
By contrast, blind Dpair (i, j) in (6) yields Dpair (i, j) = +∞ for all i ̸= j, passing the product-state
null test.
4


max = max(d , d ) is symmet(b) Max-symmetrization: For any nonnegative dissimilarity d, Dij
ij ji
ric, nonnegative, and preserves the triangle inequality whenever d satisfies it (Lean 4.36.0:
maxSym_triangle_preservation).
d
(c) Exact 1D and 2D Classical MDS Gram recovery: For any finite configuration {xi }m
i=1 ⊂ R (d ∈
{1, 2}) with Euclidean distances Dij = ∥xi −xj ∥2 , double centering satisfies Bij = − 12 (HD◦2 H)ij =
(xi −x̄)·(xj −x̄) identically (proved universally over Z with cleared denominators 2m2 in Lean 4.36.0:
mds_centering_exact_gram_1d, mds_centering_exact_gram_2d).

Proof. (a) On ρ = v ρv , ρABC = ρA ⊗ ρB ⊗ ρC , so (idA ⊗ RPetz
B→BC )(ρAB ) = ρABC and Erec (w) =
0 ≤ ε for all w ≥ wsep (i, j); the minimum is attained at w = wsep (i, j) = |i − j| − 1, giving
(k − i − 1) − (j − i − 1) − (k − j − 1) = 1 for i < j < k (and by symmetry for k < j < i). Meanwhile
ρij = ρi ⊗ ρj implies Erec (i, j; ∅) = 0 and Dpair (i, j) = +∞. (b) If dik ≤ dij + djk everywhere,
max + D max and d
max
max
max ≤ D max + D max . (c)
then dik ≤ Dij
ki ≤ dkj + dji ≤ Djk + Dij , hence Dik
ij
jk
jk
2
2
2
Expanding Dij = ∥xi ∥ − 2xi · xj + ∥xj ∥ and applying H1 = 0 annihilates the rank-1 terms, leaving
Bij = (xi − x̄) · (xj − x̄).
N

Theorem 2.5 (Traced-environment decorrelation inversion below wsep ). Violating Axiom (3) (separation) of Definition 2.2 by fixing a non-separating buffer B and tracing out intervening sites Eint
between B and C can strictly invert distance monotonicity. Specifically, on the strictly positive 4-qubit
diagonal state wit4 on s = (s0 , s1 , s2 , s3 ) ∈ {−1, +1}4 with exact weights
P (s0 , s1 , s2 , s3 ) =

16 + 4(s0 s1 + s1 s2 + s2 s3 ) + 2 s0 s2
,
256

(9)

fixing A = {0} and B = {1} yields exact Markov recovery for the farther, non-separating target
C = {3} (Eint = {2} traced out) yet strictly positive error for the closer, separating target C = {2}:
CPTP
CPTP
Erec
(0:3|{1}) = I(0:3|{1}) = 0 < Erec
(0:2|{1}) ∈ [0.001103928331, 0.001103928332].

(10)

Proof. Summing (9) over s2 ∈ {−1, +1} cancels 4s1 s2 , 2s0 s2 , and 4s2 s3 , leaving P (s0 , s1 , s3 ) =
1
1
8 (1 + 4 s0 s1 ), which is independent of s3 ; hence P (s0 , s1 , s3 )P (s1 ) = P (s0 , s1 )P (s1 , s3 ) identically and
CPTP (0:3|{1}) = 0. Summing over s retains the direct 2s s coupling: P (s , s , s ) =
I(0:3|{1}) = Erec
3
0 2
0 1 2
1
1
1
1
1
1
1
(1
+
+
+
),
with
marginals
P
(s
,
s
)
=
(1
+
),
P
(s
,
s
)
=
(1
+ 14 s1 s2 ),
s
s
s
s
s
s
s
s
0
1
1
2
0
1
1
2
0
2
0
1
8
4
4
8
4
4
4
1
1
1
1
1
and P (s1 ) = 2 . Because P (s0 , s1 )P (s1 , s2 )/P (s1 ) = 8 (1 + 4 s0 s1 + 4 s1 s2 + 16 s0 s2 ) ̸= P (s0 , s1 , s2 )
(1/16 ̸= 1/8 on s0 s2 ), Petz recovery is strictly imperfect, with exact rational bounds certified in
Lean 4.36.0 (cert_wit4_traced_env_inversion) and Python Suite B (I(0:2|{1}) ∈ [0.002211614014,
CPTP (0:2|{1})).
0.002211614015] ≥ Erec

3

Quadratic Tracking Law and Refutation of Unqualified Conjecture
4.1

Version 1’s Conjecture 4.1 posited that in gapped phases of local Hamiltonians, ξrec is finite and of the
same order as ξcorr . We resolve this question sharply by proving both the exact zero-buffer quadratic
tracking law (ξrec = ξcorr /2) and an exact classical-Ising collapse (ξrec = 0, ξcorr → ∞) refuting any
universal lower bound ξrec ≥ c ξcorr .
Theorem 3.1 (Zero-buffer quadratic Pinsker–Uhlmann tracking law ξrec = ξcorr /2). Let ρAC be any
bipartite state with connected correlation norm Cconn (A, C) := sup∥OA ∥,∥OC ∥≤1 | Tr[ρAC (OA ⊗ OC )] −
Tr(ρA OA ) Tr(ρC OC )|.
(a) Unconditional quadratic lower bound: For every state ρAC ,
Erec (A, C; ∅) = − ln Fsq (ρAC , ρA ⊗ ρC ) ≥ 1 − Fsq (ρAC , ρA ⊗ ρC )
1
1
≥ ∥ρAC − ρA ⊗ ρC ∥21 ≥ Cconn (A, C)2 .
4
4
5

(11)


(b) Exact sharpness and perturbative Bures scaling: On the two-qubit correlated
family ρAC (ε) =
√
1
1
2 ), so
1
−
ε
(I
+
ε
Z
⊗
Z)
(0
<
ε
<
1),
C
(ε)
=
ε
and
F
(ρ
,
ρ
⊗
ρ
)
=
(1
+
conn
sq
AC
A
C
4
2
√
1 + 1 − ε2
ε2 3ε4
Erec (ε) = − ln
=
+
+ O(ε6 ),
(12)
2
4
32
attaining the prefactor 14 asymptotically as ε → 0+ (certified in Suite D for ε ∈ {1/4, 1/8, 1/16,
1/32}). More generally, for regions A, C of fixed local dimensions dA , dC separated by distance
r whose product marginal obeys a uniform spectral floor λmin (ρA ⊗ ρC ) ≥ λ0 > 0 as r → ∞ and
whose connected correlations decay as Cconn (r) ≍ r−α e−r/ξcorr → 0, setting δρ = ρAC − ρA ⊗ ρC
gives ∥δρ∥2 ≤ dA dC Cconn (r) and the second-order Bures expansion
Erec (A, C; ∅) =


1 X |⟨j|δρ|k⟩|2
+ O ∥δρ∥32 = Θ Cconn (r)2 ,
2 j,k λj + λk

which implies the exact zero-buffer asymptotic tracking law
pair
ξrec
=

ξcorr
.
2

(13)

Note that (13) governs the zero-buffer pairwise error Erec (A, C; ∅) (used in our blind embedCPTP (A:C|B(w)) and I(A:C|B(w)), exact
dings, Section 5.3). For buffered tripartite recovery Erec
Markov states can collapse to ξrec = 0 (Theorem 3.2(a)), whereas in non-Markovian gapped
Gaussian/Majorana chains (Section 5.1) the quadratic expansion of the covariance entropy in the
off-diagonal block ΓAC ∼ e−w/ξcorr yields the same factor-of-two scale ξCMI = 1/(2 ln g).
Proof. (a) Using − ln x ≥ 1 − x for x ∈ (0, 1] and Fuchs–van de Graaf 1 −

q

Fsq (ρ, σ) ≤ 12 ∥ρ −

q

σ∥1 ≤ 1 − Fsq (ρ, σ) [7] yields − ln Fsq ≥ 1 − Fsq ≥ 14 ∥ρAC − ρA ⊗ ρC ∥21 . By trace-norm duality,
∥δρ∥1 = sup∥O∥≤1 | Tr(δρ O)| ≥ sup∥OA ∥,∥OC ∥≤1 | Tr[δρ(OA ⊗ OC )]| = Cconn (A, C), giving (11).
√
p
, 1−ε
, 1−ε
, 1+ε
(b) The eigenvalues of ρAC (ε) are ( 1+ε
), commuting with 14 I4 , so Fsq = 12 ( 1 + ε +
4
4
4
4
√
√
3 4
ε + O(ε6 ). For general dA , dC with
1 − ε) and Fsq = 12 (1 + 1 − ε2 ), whose series gives 14 ε2 + 32
uniform λmin ≥ λ0 > 0, each product matrix element satisfies |⟨a, c|δρ|a′ , c′ ⟩| = | Tr[δρ(|a′ ⟩⟨a| ⊗
P
|c′ ⟩⟨c|)]| ≤ Cconn (A, C) because ∥|a′ ⟩⟨a|∥ = ∥|c′ ⟩⟨c|∥ = 1, hence ∥δρ∥22 = a,a′ ,c,c′ |⟨a, c|δρ|a′ , c′ ⟩|2 ≤
|⟨j|δρ|k⟩|2
3
λj +λk + O(∥δρ∥2 ) therefore
2
2
2
3
pair =
≤ Erec (A, C; ∅) ≤ (dA4λdC0 ) Cconn
satisfies 14 Cconn
+ O(Cconn
), so − 1r ln Erec (r) → 2/ξcorr , i.e., ξrec

(dA dC )2 Cconn (A, C)2 . The Bures expansion − ln Fsq (σ + δρ, σ) = 12

P

j,k

ξcorr /2.

Theorem 3.2 (Exact Markov collapse and pure GHZ sector floor: refuting unqualified Conjecture 4.1).
(a) Exact Markov collapse (ξrec = 0 with ξcorr → ∞): On the L-site 1D classical Ising Gibbs chain ρβ ∝
P
r
−r/ξcorr with ξ
exp(β L−2
corr (β) = 1/ ln(coth β) → ∞
i=0 Zi Zi+1 ) (β > 0), ⟨Z0 Zr ⟩c = (tanh β) = e
as β → ∞. Yet for every separating buffer B of width w ≥ 1, transfer-matrix marginalization
forces P (sA , sB , sC )P (sB ) = P (sA , sB )P (sB , sC ) (mechanized on the 4-site chain for arbitrary
bond weights wsame , wdiff ∈ Z in Lean 4.36.0: ising4_chain_markov_marginalization), so
CPTP
I(A:C|B) = Erec
(A:C|B) = 0

(∀w ≥ 1),

(14)

giving ξrec = 0 and ξrec /ξcorr = 0 identically (Suite C: e2β = 9, tanh β = 4/5, ξcorr ∈ [4.4814201177, 4.4814201178
This refutes any universal lower bound ξrec ≥ c ξcorr (c > 0).
(b) Pure GHZ macroscopic sector floor vs. traced-environment decoherence: On a pure 3-party GHZ
state |GHZ⟩ = √12 (|0A 0B 0C ⟩ + |1A 1B 1C ⟩) (environment E = ∅), the marginals ρAB , ρBC , ρB are
1
classical diagonal mixtures, so σABC = (idA ⊗ RPetz
B→BC )(ρAB ) = 2 (|000⟩⟨000| + |111⟩⟨111|), yielding
exact Fsq = 21 and exact non-decaying floor
CPTP
Erec
(A:C|B) = I(A:C|B) = ln 2 ∈ [0.693147180559, 0.693147180560] nats

6

(15)


for arbitrary buffer size |B| (3-qubit 8×8 matrix partial traces, Petz recovery, and 4Fsq = 2 certified
in Lean 4.36.0: cert_ghz_8x8_petz_fidelity_half; ln 2 interval in Suite C). Conversely, tracing
out any nonempty environment E of a pure L-qubit GHZ state decoheres ρABC into the classical
mixture 12 |000⟩⟨000| + 12 |111⟩⟨111| with I(A:C|B) = 0. In finite-L ferromagnetic TFIM (g < 1,
tiny h), shrinking |E| as w increases progressively revives this cat-state coherence, producing a
finite-size non-monotonic upturn (Section 5.2).
Proof. (a) Write P (sA , sB , sC ) = Z −1 WL (sA , sB )WR (sB , sC ) where WL absorbs all bonds in A ∪ B
and WR absorbs all bonds across B–C and inside C. Marginalizing sA and sC yields P (sAB ) =
Z −1 WL SR (sB ), P (sBC ) = Z −1 SL (sB )WR , and P (sB ) = Z −1 SL (sB )SR (sB ), so P (sABC )P (sB ) =
P (sAB )P (sBC ) and RPetz (ρAB ) = ρABC . (b) Direct partial traces give ρAB = ρBC = 12 (|00⟩⟨00| +
|11⟩⟨11|) and ρB = 12 I2 , so 2ρBC is an orthogonal projector and σABC = 12 (|000⟩⟨000| + |111⟩⟨111|),
whence Fsq (|GHZ⟩⟨GHZ|, σABC ) = ⟨GHZ|σABC |GHZ⟩ = 12 and − ln(1/2) = ln 2.

4

Formal Lean 4.36.0 and Zero-Float Verification Ledger

To keep formalization boundaries completely transparent, Table 1 separates exactly what is mechanized in standalone Mathlib-free Lean 4.36.0 (-DwarningAsError=true, 0 sorryAx, audited via
AuditAxioms.lean) from what is certified in pure-stdlib outward-rounded 88-bit Fraction interval arithmetic (verify_recoverability_geometry_v2.py, ZERO_FLOAT_AST_CLEAN, 24/24 red-team
mutations, master SHA-256 2a6e060b...4d85c) and double-precision SVD exact diagonalization /
Majorana covariance benchmarks (ed_recoverability_geometry_v2.py). Table 2 summarizes all
rational interval enclosures from Suites A–D.
Table 1: Verification ledger for ARR-2026-7B37HVCEAD9A1BWQ v2. Every Lean 4.36.0 declaration
compiles Mathlib-free under -DwarningAsError=true with zero sorryAx; verbatim #print axioms
output is reported alongside exact scope.
Result / Component

Layer & Exact Scope

Declarations / Suites

Verbatim Axioms / Status

Thm. 2.3(c): R2 < 3/4
Thm. 2.4(a): wsep no-go
Thm. 2.4(b): Dmax
Thm. 2.4(c): MDS Gram
Thm. 3.2(a): 4-site Ising
Thm. 2.3(b): helpers
Thm. 2.5: wit4 (16 states)
Thm. 3.2(b): GHZ 8 × 8
√
Real intervals, ln, ·, Φδ
TFIM SVD ED & L=64 Majorana

Lean 4.36.0 universal Z (3 thms)
Lean 4.36.0 universal N/Z (4 thms)
Lean 4.36.0 universal Z (3 thms)
Lean 4.36.0 universal 1D/2D Z (2 thms)
Lean 4.36.0 universal Z × Bool4 (1 thm)
Lean 4.36.0 Z/List helpers (2 thms)⋆
Lean 4.36.0 finite decide (2 certs)
Lean 4.36.0 finite decide (1 cert)

nonmonotone_r2_gap_identity/denom_pos, _r2_lt_three_fourths
wSep_diag/symm/strict_order/collinear_triangle_defect_one
maxSym_symm/nonneg/triangle_preservation
mds_centering_exact_gram_1d/2d
ising4_chain_markov_marginalization
delta_regularization_mode_deficit, sumInt_strict_lt_of_pointwise
cert_wit4_valid_distribution, cert_wit4_traced_env_inversion
cert_ghz_8x8_petz_fidelity_half

[propext, Quot.sound]
[propext] / [propext, Quot.sound]
[] / [propext, Quot.sound]
[propext, Quot.sound]
[propext]
[propext, Quot.sound] / [propext, Classical.choice, Quot.sound]
[] / [propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]

Python pure Fraction (88-bit)
IEEE-754 SciPy / NumPy

Suites A–E (24/24 red-team)
Benchmarks 1–3, pytest 4/4

ZERO_FLOAT_AST_CLEAN
ED vs. Majorana diff 8.87 × 10−14

⋆

Lean proves integer mode-deficit λ < λ + δ and list-sum monotonicity; rational trace defect 1499/106 and nonlinearity gap 499/2998 are certified in Python Suite A.

Table 2: Zero-float outward-rounded rational interval certificates from verify_recoverability_
geometry_v2.py (source SHA-256 6f429861...3391e, master SHA-256 2a6e060b...4d85c).
Suite

Certified Quantity

Exact Fraction / Outward Interval

Suite A
Suite A
Suite B
Suite B
Suite C
Suite C
Suite D
Suite D

Max R2 over 36 non-monotone pairs; v1 Fig. 1 upper bound
δ = 10−3 trace defect & post-norm nonlinearity gap
wit4 non-sep (0, 1, 3) vs. sep (0, 1, 2)
wit4 separating CMI I(0:2|{1})
1D Ising (e2β = 9, tanh β = 4/5): ξcorr vs. Markov error
Pure 3-qubit GHZ floor Fsq = 1/2, Erec = ln 2
Pinsker ratio Erec (ε)/(ε2 /4) (ε = 1/4, 1/8, 1/16, 1/32)
Product-state wsep max ∆ijk ; exact 1D/2D MDS Gram

2
48/73 < 3/4; RFig1
≤ 0.63645168 < 0.8325
1499/106 > 0; 499/2998 > 0 (CPTP trace = 1)
Erec (0:3|{1}) = 0 < Erec (0:2|{1}) ∈ [0.001103928331, 0.001103928332]
[0.002211614014, 0.002211614015] ≥ Erec (0:2|{1})
ξcorr ∈ [4.4814201177, 4.4814201178]; Markov err = 0 (w = 1, 2)
[0.693147180559, 0.693147180560] nats
1.024286, 1.005911, 1.001468, 1.000366 → 1+
max ∆ijk = 1; Bij = (xi − x̄) · (xj − x̄) exact

5

Multi-Model Benchmarks: Majorana Scaling, g = 0.5 Audit, and
Blind 1D/2D Embeddings

We consider the ferromagnetic open transverse-field Ising model (TFIM) on a graph G = (V, E) with
fixed coupling J = 1:
H(g, h) = −

X

Zu Zv − g

X
u∈V

(u,v)∈E

7

Xu − h

X
u∈V

Zu .

(16)


5.1

Benchmark 1: Large-Scale L = 64 Jordan–Wigner Majorana Tracking (w =
2, . . . , 12)

At h = 0 on the open 1D chain of length L = 64, H(g, 0) maps via Jordan–Wigner transformation
(Xj = −iaj bj , Zj Zj+1 = +iaj+1 bj ) to a free-fermion Majorana Hamiltonian with L × L coupling
matrix Bj,j = g, Bj+1,j = −1, whose SVD B = U diag(εk )V ⊤ yields the exact ground-state covariance
Γ2j,2k+1 = −(U V ⊤ )j,k . For any contiguous block R, the spin-chain reduced entropy equals the Gaussian
Majorana entropy of R, cross-checked against full 214 spin exact diagonalization at L = 14, g = 2.0
to maximum absolute discrepancy 8.87 × 10−14 nats. Because JRSWW twirled recovery obeys
twirl (A:C|B) ≤ I(A:C|B) [4] and Gaussian CMI expands quadratically in the off-diagonal covariance
Erec
block ΓAC ∼ e−w/ξcorr , evaluating I(A:C|B(w)) on centered contiguous blocks |A| = |C| = 4 across
strictly monotone uncensored prefixes of w ∈ {2, . . . , 12} alongside exact Toeplitz determinants
⟨Z20 Z20+r ⟩ (r ∈ {2, . . . , 14}) decisively separates critical algebraic decay from gapped exponential
tracking.
Table 3: Exact L = 64 Jordan–Wigner Majorana benchmark (|A| = |C| = 4, centered, maximal strictly
monotone prefix of w ∈ {2, . . . , 12} above ηfloor = 10−14 ). In the gapped disordered phase (g > 1),
2
2
exponential decay decisively beats power-law decay (Rexp
≥ 0.9981, Rpow
≤ 0.9603) with ξCMI /ξZZ ∈
2
2
[0.5006, 0.5335]. At criticality (g = 1.0), power-law decay dominates (Rpow
= 0.9969 > Rexp
= 0.9637).
g

Regime

npts

ξCMI

2
Rexp

2
Rpow

ηpow

ξZZ

ξCMI /ξZZ

1
Bulk 2 ln
g

1.00
1.25
1.50
2.00
3.00
4.00

Critical (gapless)
Gapped disordered
Gapped disordered
Gapped disordered
Gapped disordered
Gapped disordered

11
11
11
11
11
9

5.0765†
1.8517
1.1180
0.6822
0.4434
0.3436

0.9637
0.9981
0.9995
0.9999
0.9996
0.9995

0.9969
0.9603
0.9517
0.9471
0.9477
0.9464

1.164
3.078
5.072
8.290
12.761
14.460

19.8765†
3.4706
2.1132
1.3113
0.8555
0.6864

0.2554†
0.5335
0.5290
0.5202
0.5183
0.5006

∞
2.2407
1.2332
0.7213
0.4551
0.3607

†

At the gapless critical point g = 1.0, exponential fit scales are finite-size artifacts and are flagged by the stability policy.

As shown in Table 3 and Figure 1(a)–(b), two sharp physical regimes separate cleanly once multipoint strictly monotone windows replace v1’s 3-point fits: (i) at criticality g = 1.0, I(A:C|B(w))
2
2
follows a power law w−1.164 (Rpow
= 0.9969 vs. Rexp
= 0.9637), confirming that quoting g = 1.0 to
support gapped-phase Conjecture 4.1 in v1 was invalid; and (ii) across the gapped disordered phase
2
g ∈ {1.25, 1.50, 2.00, 3.00, 4.00}, exponential decay dominates (Rexp
= 0.9981–0.9999), ξCMI tracks the
exact bulk prediction 1/(2 ln g) closely, and ξCMI /ξZZ converges smoothly to 0.5006 at g = 4.00.

5.2

Benchmark 2: Exact SVD-Fidelity L = 14 ED Audit of v1’s g = 0.5 Anomaly
and δ-Sensitivity

Using sparse Lanczos ground states of (16) on L = 14, we evaluate the exact-support CPTP Petz error
CPTP (w) via the numerically stable singular-value formulation F (ρ, σ) = ∥√ρ√σ∥2 in (2) (avoiding
Erec
1
√sq √
square-root amplification of O(10−16 ) null-mode eigenvalues in ρσ ρ on high-dimensional low-rank
RDMs, and preserving |1 − Tr(σABC )| ≤ 3.4 × 10−10 , max 3.38 × 10−10 across all Benchmark 2 runs,
and ≤ 1.2 × 10−11 on the v1 placement audit), alongside exact CMI I(A:C|B(w)) and v1’s non-CPTP
δ-regularized diagnostic across δ ∈ {10−14 , 10−12 , 10−10 , 10−8 }.
Table 4 and Figure 1(c)–(d) resolve the forensic contradiction in v1 cleanly:
• Placement conflict explains Figure 1 vs. Table: On L = 14, g = 0.5, h = 10−3 , |A| = 3, |C| = 4,
CPTP =
the left-anchored placement (A = {0, 1, 2}) decays monotonically over w ∈ {2, 3, 4} with ξrec
2
1.0672 and R = 0.8138 (matching v1’s monotone Table regime), whereas the centered placement
(A = {2, 3, 4} → {1, 2, 3}, C = {7, 8, 9, 10} → {8, 9, 10, 11}) rises from w = 3 (2.305 × 10−6 ) to
CPTP = 1.5257 and R2 = 0.6474 < 3/4 (reproducing v1’s Figure 1
w = 4 (2.766 × 10−6 ), giving ξrec
upturn and Theorem 2.3(c)).
• Physical mechanism (GHZ cat-state revival vs. δ-defect): The w = 3 → 4 upturn occurs even
at exact δ = 0 CPTP Petz and in exact CMI (8.336 × 10−6 → 9.318 × 10−6 ). As shown by the
8


(b) Quadratic Tracking Law ξCMI ≈ ξZZ/2

10

Fitted ξZZ (L = 64)

3.5

10−2

Length scale [lattice sites]

Exact Majorana CMI I(A : C|B(w)) [nats]

(a) Exact L = 64 Majorana CMI: Exponential vs. Critical

−4

10−6
2
g = 1.00 (crit., Rpow
= 0.997)

10−8

2
g = 1.25 (Rexp
= 0.998)
2
g = 1.50 (Rexp
= 0.999)

10−10

2
g = 2.00 (Rexp
= 1.000)
2
g = 3.00 (Rexp
= 1.000)

10−12

Fitted ξCMI (L = 64)
Bulk law 1/(2ln g)

3.0
2.5
Observed ξCMI/ξZZ:
g = 1.25: 0.534 g = 2.00: 0.520
g = 1.50: 0.529 g = 3.00: 0.518
g = 4.00: 0.501 (theory 0.500)

2.0
1.5
1.0
0.5

2
g = 4.00 (Rexp
= 0.999)

10−14
2

4

6

8

10

12

1.5

(c) g = 0.5 Cat-State Revival vs. Symmetry Breaking
Petz recoverability error Erec(w) [nats]

Exact CMI I(A : C|B(w)) [nats]

−4

10−6
h = 0 (GHZ cat revival)
h = 10−4

10−8

h = 10−3 (v1 field)
h = 10−2 (4-dec. decay)
h = 5 × 10−2 (6-dec.)

10−10
1

2

3

4

5

2.5

3.0

3.5

4.0

(d) Resolution of v1 Fig. 1 vs. Table Placement Conflict

10−2

10

2.0

Transverse field g (gapped disordered phase g > 1)

Separating collar width w (|A| = |C| = 4, L = 64)

4 × 10−5
3 × 10

−5

2 × 10

−5

Collar width w (L = 14, centered |A| = |C| = 2, g = 0.5)

Left-anchored δ = 10−12
Centered CPTP (w = 3 → 4 upturn)
Centered δ = 10−12

10−5
6 × 10−6
4 × 10−6
3 × 10−6
2 × 10−6

10−6

6

Left-anchored CPTP (monotone)

Upturn forces R 2 < 3/4
(Thm. 2.3(c), Lean-proved)

2

3

4

Collar width w (L = 14, g = 0.5, h = 10−3, |A| = 3, |C| = 4)

Figure 1: Multi-point tracking and resolution of v1’s g = 0.5 anomaly. (a) Exact L = 64 Majorana CMI
I(A:C|B(w)) over strictly monotone uncensored widths (w = 2..12; w = 2..10 at g = 4.00), separating
2
critical power-law decay (g = 1.00, Rpow
= 0.997) from gapped exponential decay (g ≥ 1.25). (b) Fitted
ξCMI and ξZZ vs. bulk quadratic law 1/(2 ln g), showing ξCMI /ξZZ ∈ [0.501, 0.534]. (c) L = 14 TFIM
h-sweep at g = 0.5 (|A| = |C| = 2, centered): for h ≤ 10−3 , shrinking |E| revives GHZ cat-state
coherence at w = 5, 6; h = 10−2 decays over ≈ 4 decades, while h = 5 × 10−2 restores clean 6-decade
monotonic CMI decay. (d) Exact SVD-fidelity resolution of v1’s Figure 1 vs. Table conflict (L =
14, g = 0.5, h = 10−3 , |A| = 3, |C| = 4): left-anchored placement is monotone (ξ = 1.0672, R2 = 0.8138)
whereas centered placement rises at w = 3 → 4 (ξ = 1.5257, R2 = 0.6474 < 3/4, Theorem 2.3(c)).
6-point h-sweep in Figure 1(c), at g = 0.5 the tunneling gap is tiny (∆(h = 0) = 9.16 × 10−5 ),
so when |E| = L − |A| − |C| − w shrinks from 6 down to 3–4 sites, the two ferromagnetic sectors
lose orthogonality on E and revive GHZ coherence (Theorem 3.2(b)). Raising h to 10−2 yields
2
4-decade decay (Rexp
= 0.9068), and raising h to 5 × 10−2 (∆ = 1.326) eliminates the revival
CPTP (2.74×10−4 → 3.65×10−11 ,
completely, giving clean 6-to-7-decade monotonic decay in both Erec
2
−4
−10
2
Rexp = 0.9861) and CMI (4.50×10 → 1.12×10 , RCMI = 0.9930). Meanwhile, v1’s non-CPTP
δ-regularization incurs a growing trace defect up to 1.59 × 10−7 at δ = 10−8 (scaling linearly with
rank(ρB ) δ, Theorem 2.3(b)).

5.3

Benchmark 3: Non-Circular Blind 1D and 2D Geometry Reconstruction

To eliminate the circularity proved in Theorem 2.4(a), we supply classical MDS only with the blind
pairwise log-recoverability matrix Dpair (i, j) = − ln Erec (i, j; ∅) of (6) computed directly from two-site
and single-site reduced density matrices—using zero lattice coordinates, zero graph edges, and zero
wsep constraints. We test three gapped weak-correlation systems (maxi̸=j Erec ≤ 0.034 < 1) alongside
the product-state null test, the v1 wsep circular baseline, and the traced-environment inversion audit:
(i) 1D open TFIM (L = 12, g = 2.0, all 12 sites), (ii) 2D open 3 × 4 rectangular TFIM lattice (N = 12
qubits, g = 4.0, above gc2D ≈ 3.044), and (iii) the same 2D 3 × 4 lattice at g = 5.0.
Table 5 and Figure 2 confirm genuinely non-circular emergent geometry in both 1D and 2D:
• Exact 2D 3 × 4 grid recovery without lattice input: Because Erec (i, j; ∅) ≍ c e−2dG (i,j)/ξcorr (Theo9


Table 4: Exact SVD-fidelity L = 14 TFIM ED audit (J = 1). Top: resolution of v1’s
g = 0.5, h = 10−3 , |A| = 3, |C| = 4 Table vs. Figure 1 contradiction via explicit block placement.
Bottom: 6-point centered |A| = |C| = 2, w ∈ {1, . . . , 6} audit across the g = 0.5 h-sweep and
g ∈ {1.0, 1.5, 2.0, 3.0}, showing exact maxima of the δ = 10−8 non-CPTP trace defect over all w from
results/recoverability_geometry_ed.json.
Configuration (L = 14)

CPTP (w = 2, 3, 4 or w = 1 → 6)
Erec

CPTP
ξrec

v1 g=0.5, h=10−3 left-anch.

v1 g=0.5, h=10−3 centered
g=0.5, h=0 (cat revival)
g=0.5, h=10−3 (v1 field)
g=0.5, h=10−2 (4-dec.)
g=0.5, h=5 × 10−2 (pol.)
g=1.0, h=0 (critical)
g=1.5, h=0 (gapped)
g=2.0, h=0 (gapped)
g=3.0, h=0 (gapped)
†

2
Rexp

ξCMI

Max δ-defect (10−8 )

Stability

2.30e−5, 4.14e−6, 3.53e−6
1.03e−5, 2.31e−6, 2.77e−6

1.0672†

1.5257†

0.8138
0.6474

1.0645†

1.5436†

7.08 × 10−8

7.00 × 10−8

Flagged (3-pt)
Upturn (R2 <3/4)

1.50e−2 → 9.04e−5 → 1.17e−3
3.55e−4 → 1.89e−7 → 7.60e−7
3.35e−4 → 7.47e−9 (w = 1..6)
2.74e−4 → 3.65e−11 (w = 1..6)
2.99e−2 → 4.08e−3 (w = 1..6)
2.64e−2 → 9.16e−5 (w = 1..6)
1.65e−2 → 3.36e−6 (w = 1..6)
7.59e−3 → 2.79e−8 (w = 1..6)

1.7859†
0.8313†
0.4684†
0.3180
2.8291†
0.9127
0.5999
0.4041

0.3297
0.6283
0.9068
0.9861
0.7791
0.9863
0.9952
0.9979

1.8586†
0.9486†
0.5196†
0.3282
3.1841†
0.9984
0.6435
0.4252

1.10 × 10−7
7.36 × 10−8
6.64 × 10−8
5.79 × 10−8
1.59 × 10−7
1.24 × 10−7
1.00 × 10−7
6.85 × 10−8

Flagged (revival)
Flagged (revival)
Flagged (R2 <0.95)
2
Valid (6 pts, RCMI
=0.993)
2 =0.945)
Power-law (Rpow
2
Valid (6 pts, RCMI
=0.997)
2
Valid (6 pts, RCMI
=0.999)
2
Valid (6 pts, RCMI
=1.000)

2
Flagged by stability policy (npts < 4, Rexp
< 0.95, or non-monotonic revival); reported solely as negative diagnostic.

Table 5: Non-circular blind geometry reconstruction from Dpair (i, j) = − ln Erec (i, j; ∅) (zero lattice input) vs. product-state null test and v1’s circular wsep baseline (all computed directly in
results/recoverability_geometry_ed.json). Nearest-neighbor (NN) recall checks whether the
deg(i) smallest off-diagonal entries in row i recover the exact lattice neighbors of site i.
System / Protocol

Input Lattice Info

1D TFIM (L=12, g=2.0), blind Dpair
2D 3 × 4 TFIM (g=4.0), blind Dpair
2D 3 × 4 TFIM (g=5.0), blind Dpair
Product state |+ · · · +⟩, blind Dpair

None (blind)
None (blind)
None (blind)
None (blind)

Product state, v1 w ≥ wsep rule

Hardcoded wsep

†

Procrustes R2

Pearson r

NN Recall

∆ijk > 0

max ∆ijk

0.9988
0.9996
22/22 (100%)
0/1320
−1.6881
0.9993
0.9872
34/34 (100%)
0/1320
−2.0567
0.9988
0.9814
34/34 (100%)
0/1320
−1.7731
Dpair (i, j) = +∞ ∀i ̸= j (passes null test: rejects geometry)
0.9993†

1.0000†

22/22†

440/1320

+1.0000

Spurious circular reconstruction from hardcoded wsep (i, j) = |i − j| − 1 on a zero-correlation product state (Theorem 2.4(a)).

2
dG (i, j) − ln c satisfies the strict
rem 3.1) with positive additive offset − ln c > 0, Dpair (i, j) ≈ ξcorr
triangle inequality everywhere (max ∆ijk = −2.0567 < 0, zero violations across all 1320 ordered
triples), recovers all 34/34 directed edges of the 3 × 4 grid via row-wise nearest neighbors, and
embeds onto the true 2D lattice with Procrustes R2 = 0.9993 (and 0.9988 at g = 5.0).

• Exact 1D chain recovery and product-state null test: On L = 12, g = 2.0, blind Dpair recovers
the exact 12-site chain ordering with Procrustes R2 = 0.9988, Pearson r = 0.9996, 22/22 nearestneighbor recall, and zero triangle violations, while cleanly rejecting any zero-correlation product
state (Dpair = +∞, unlike v1’s circular wsep rule which yields R2 = 0.9993 and 440/1320 ordered
violations on a product state).
• Quantitative traced-environment inversion: Fixing A = {0}, B = {1} (w = 1) and moving
CPTP plunges monotonically from
C = {j} across j = 2, . . . , 11 on L = 12, g = 2.0 (Figure 2(c)), Erec
−2
1.416 × 10 at the sole separating site j = 2 down to 1.446 × 10−3 (j = 3), 2.477 × 10−4 (j = 4),
5.258 × 10−5 (j = 5), 3.059 × 10−8 (j = 10), and 1.012 × 10−8 (j = 11)—illustrating Theorem 2.5
in a full many-body ground state.

6

Self-Contained Seven-Step Reconstruction Protocol and Discussion

We conclude by stating the complete, self-contained seven-step operational protocol promised in the
title, incorporating every mathematical safeguard proved in Sections 2–5:
1. State and coarse-region specification: Specify the finite-dimensional target state ρ (with exact
Hamiltonian parameters, boundary conditions, and any symmetry-breaking field h) and disjoint
coarse subsystems C = {R1 , . . . , Rm }.
10


(a) Blind 2D 3 × 4 MDS (g = 4.0)
R 2 = 0.9993, NN recall = 100%

Aligned coordinate y

11

10

1.5
4

1.0

5

6

7

0.5

0.0

1

0

2

True 3 × 4 grid

0.0

0.5

1.0

1.5

3

Blind MDS

2.0

2.5

Aligned coordinate x

Non-separating
(w = 1 < wsep)
inverted decay

10−2

Product-state null test:
• Blind Dpair = +∞ (REJECTS)
• v1 w ≥ wsep: false line
(max Δijk = 1, circular)

10

10

8

6

4

2

−3

10−4 Sep.
10−5
10−6
10−7

Exact lattice xi = i
2

Blind Dpair (R = 0.9988)

0
3.0

(c) Traced-Environment Inversion (L = 12)

Error / CMI [nats]

9

Aligned blind 1D MDS coordinate

8

2.0

(b) Blind 1D MDS (g = 2.0) & Null Test

0

2

4

6

8

True site index i (L = 12)

10

I(0 : j | {1})
CPTP
Erec
(0 : j | {1})

10−8
2

4

6

8

10

Target site j (A = {0}, B = {1}, C = {j})

Figure 2: Non-circular blind geometry reconstruction and traced-environment inversion. (a) Blind
2D classical MDS of the open 3 × 4 TFIM lattice (N = 12, g = 4.0) from Dpair (i, j) = − ln Erec (i, j; ∅)
alone: Procrustes R2 = 0.9993, 34/34 = 100% nearest-neighbor recall, and 0/1320 triangle violations.
(b) Blind 1D MDS of L = 12 TFIM (g = 2.0, exact 12/12 order, R2 = 0.9988) contrasted with
the product-state null test. (c) Traced-environment inversion on L = 12, g = 2.0 with fixed A =
CPTP drops monotonically (1.416 × 10−2 at j = 2
{0}, B = {1}, C = {j}: for non-separating j ≥ 3, Erec
−5
−8
to 5.258 × 10 at j = 5, 3.059 × 10 at j = 10, and 1.012 × 10−8 at j = 11).
2. Product-state null test, connectedness, and blind pairwise matrix: For every i ̸= j, compute
Erec (Ri , Rj ; ∅) = − ln Fsq (ρRi Rj , ρRi ⊗ρRj ) via (1) and SVD fidelity (2). If maxi̸=j Erec (Ri , Rj ; ∅) ≤
ηfloor (10−14 ), halt and report an uncorrelated/product state rather than fabricating geometry. Verify maxi̸=j Erec < 1 so Dpair (i, j) = − ln Erec (Ri , Rj ; ∅) stays nonnegative (or substitute ln(1 + 1/Erec ) when strongly correlated), and partition into connected components with
Erec > ηfloor whenever disconnected pairs (Dpair = +∞) occur.
3. Exact-support CPTP collar profiles (for scale extraction): When a reference graph and collaring
rule (A, C, w) 7→ BA,C (w) (A =
̸ C) satisfying Axioms (1)–(3) of Definition 2.2 are given, evaluate
CPTP (A:C|B
Erec
(w))
via
(1)
(never post-normalized δ-regularization) and CMI I(A:C|BA,C (w)),
A,C
strictly restricted to separating widths w ≥ wsep (A, C) and fixed |A|, |C| with declared block
placement.
4. Censoring, stability, and functional-form discrimination: Retain the maximal strictly decreasing
2
prefix above ηfloor = 10−14 . Require at least npts ≥ 4 points and Rexp
≥ 0.95 before quoting ξrec ;
2
2
always report Rpow alongside Rexp and audit sensitivity to symmetry-breaking fields h in ordered
phases.
max =
5. Symmetrization and metric diagnostics: Symmetrize any directed dissimilarity via Dij
max(dij , dji ) (Theorem 2.4(b)), compute all m(m − 1)(m − 2) ordered triangle defects ∆ijk =
Dik − Dij − Djk , and flag any positive violations (max ∆ijk > 0).

6. Embedding and topology recovery: On each finite connected component of Dpair , apply classical
MDS (B = − 21 HD◦2 H, Theorem 2.4(c)) or diffusion maps (Kij = e−αDij ) directly to blind Dpair
(never to a hardcoded wsep -bounded threshold distance without subtracting wsep ). Quantify
fidelity via Procrustes R2 , Pearson distance correlation, and row-wise nearest-neighbor graph
recall.
7. Cross-scale and Markov-collapse audit: Compare extracted ξrec against ξcorr from connected
pair ≈ ξ
two-point functions: expect ξrec
corr /2 for zero-buffer errors (Theorem 3.1) and ξCMI ≈ ξcorr /2
in gapped Gaussian chains (Table 3), algebraic decay at criticality, ξrec = 0 in exact Markov chains
(Theorem 3.2(a)), and persistent ln 2 floors in unbroken pure cat-state sectors (Theorem 3.2(b)).
Limitations and reproducibility. The blind pairwise metric Dpair (i, j) relies on nonvanishing
local two-point correlations and therefore cannot resolve geometry in strictly zero-correlation prod11


uct states or topologically ordered fixed points with vanishing local two-point functions (such as
the pure toric code, where multi-region Wilson-loop or CMI diagnostics are needed). Extending
blind recoverability geometry beyond our N = 12 (3 × 4) 2D exact diagonalization via tensornetwork contraction and testing Lieb–Robinson dynamical variants [8, 9] remain open directions. All
Lean 4.36.0 sources (RecoverabilityGeometryV2.lean, AuditAxioms.lean), the zero-float verifier
(verify_recoverability_geometry_v2.py), the exact SVD ED and L = 64 Majorana script (ed_
recoverability_geometry_v2.py), figure generator, pytest suite, and JSON digests are archived under the MIT license at the public repository github.com/lluiseriksson/recoverability-geometrymarkov-v2.

References
[1] D. Petz, “Sufficient subalgebras and the relative entropy of states of a von Neumann algebra,” Commun.
Math. Phys. 105, 123–131 (1986).
[2] A. Uhlmann, “The ‘transition probability’ in the state space of a ∗-algebra,” Rep. Math. Phys. 9, 273–279
(1976).
[3] O. Fawzi and R. Renner, “Quantum conditional mutual information and approximate Markov chains,”
Commun. Math. Phys. 340, 575–611 (2015).
[4] M. Junge, R. Renner, D. Sutter, M. M. Wilde, and A. Winter, “Universal recovery maps and approximate
sufficiency of quantum relative entropy,” Ann. Henri Poincaré 19, 2955–2978 (2018).
[5] K. Kato and F. G. S. L. Brandão, “Quantum approximate Markov chains are thermal,” Commun. Math.
Phys. 370, 117–149 (2019).
[6] S. Sang, Y. Zou, and T. H. Hsieh, “Mixed-state quantum phases: Renormalization and quantum error
correction,” Phys. Rev. X 14, 031044 (2024).
[7] C. A. Fuchs and J. van de Graaf, “Cryptographic distinguishability measures for quantum-mechanical
states,” IEEE Trans. Inf. Theory 45, 1216–1227 (1999).
[8] E. H. Lieb and D. W. Robinson, “The finite group velocity of quantum spin systems,” Commun. Math.
Phys. 28, 251–257 (1972).
[9] M. B. Hastings and T. Koma, “Spectral gap and exponential decay of correlations,” Commun. Math. Phys.
265, 781–804 (2006).
[10] S. Ryu and T. Takayanagi, “Holographic derivation of entanglement entropy from the anti–de Sitter
space/conformal field theory correspondence,” Phys. Rev. Lett. 96, 181602 (2006).
[11] B. Swingle, “Entanglement renormalization and holography,” Phys. Rev. D 86, 065007 (2012).
[12] F. Pastawski, B. Yoshida, D. Harlow, and J. Preskill, “Holographic quantum error-correcting codes: Toy
models for the bulk/boundary correspondence,” JHEP 06, 149 (2015).
[13] R. R. Coifman and S. Lafon, “Diffusion maps,” Appl. Comput. Harmon. Anal. 21, 5–30 (2006).
[14] I. Borg and P. J. F. Groenen, Modern Multidimensional Scaling: Theory and Applications, 2nd ed. (Springer,
2005).

12
