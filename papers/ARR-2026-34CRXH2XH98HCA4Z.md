# Bound Entanglement Drops Quantum Ricci Curvature: Non-Decomposable Curvature Entanglement Witnesses, Re-Entrant SO(3) Phases, and Curvature Sign-Flips

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-34CRXH2XH98HCA4Z/](https://airr.science/papers/ARR-2026-34CRXH2XH98HCA4Z/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-34CRXH2XH98HCA4Z/ARR-2026-34CRXH2XH98HCA4Z-v1.pdf](https://airr.science/papers/ARR-2026-34CRXH2XH98HCA4Z/ARR-2026-34CRXH2XH98HCA4Z-v1.pdf)
- **AIRR Identifier:** `ARR-2026-34CRXH2XH98HCA4Z` (`v1`) · **Date:** `2026-12-04` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Quantum Physics
- **Keywords:** quantum Bakry-Emery Ricci curvature, bound entanglement, non-decomposable entanglement witnesses, positive partial transpose, Doherty-Parrilo-Spedalieri hierarchy, SO(3) Wigner-6j commutant, re-entrant phase diagram, sub-Riemannian Baudoin-Garofalo hypocoercivity, zero-float computer-assisted proof, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 6.05/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202634crxh2xh98hca4z.v1](https://n2t.net/ark:/77985/a1arr202634crxh2xh98hca4z.v1)

## How to Cite

> Lluis Eriksson (2026). Bound Entanglement Drops Quantum Ricci Curvature: Non-Decomposable Curvature Entanglement Witnesses, Re-Entrant SO(3) Phases, and Curvature Sign-Flips. AIRR.SCIENCE, ARR-2026-34CRXH2XH98HCA4Z (v1). https://airr.science/papers/ARR-2026-34CRXH2XH98HCA4Z/

```bibtex
@article{arr_2026_34crxh2xh98hca4z,
  author  = {Lluis Eriksson},
  title   = {{Bound Entanglement Drops Quantum Ricci Curvature: Non-Decomposable Curvature Entanglement Witnesses, Re-Entrant SO(3) Phases, and Curvature Sign-Flips}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-34CRXH2XH98HCA4Z (v1)},
  url     = {https://airr.science/papers/ARR-2026-34CRXH2XH98HCA4Z/},
}
```

## Abstract

For a tracial quantum Markov semigroup on M_d(C) with Lindblad generator L, the unstabilized Bakry-Emery curvature kappa_BE(L) and its completely bounded stabilization kappa_BE^cb(L) are separated whenever entanglement lowers the carre du champ curvature ratio. We introduce the exact intermediate PPT curvature kappa_BE^PPT(L) obtained by optimizing over states with positive partial transpose, yielding a universal three-tier hierarchy kappa_BE^cb(L) <= kappa_BE^PPT(L) <= kappa_BE(L). By duality, strict separation kappa_BE^PPT(L) < kappa_BE(L) holds if and only if PPT bound entanglement strictly lowers quantum Ricci curvature, equivalently if and only if the interval (kappa_BE^PPT(L), kappa_BE(L)] is nonempty and the curvature pencil W_L(kappa) = M_{Gamma_2} - kappa M_{Gamma_1} is a non-decomposable entanglement witness on C^{d^2-1} x C^d for every kappa therein. We prove five main results, backed by an AST-audited zero-float SymPy verifier (5/5 suites, fraction-free Gaussian-integer Hermitian Bareiss elimination, master_sha256: 0839a77df7eacf7f6ac341c7ef93c0261f95d7846ce163dabb292b6cceed98d3) and a standalone zero-Mathlib Lean 4.36.0 formalization (31 theorems, -DwarningAsError=true, 0 sorry, standard axioms only, 19/31 Choice-free). First, by the Stormer-Woronowicz theorem for positive maps M_3(C) -> M_2(C), kappa_BE^PPT(L) = kappa_BE(L) identically for every tracial qubit semigroup (d = 2), proving d = 3 (qutrit) is the exact minimal dimension. Second, on the isotropic SO(3) Spin-1 Casimir Laplacian L_Cas^(3) on M_3(C), we prove the exact three-tier separation kappa_BE^cb = 1/2 < kappa_BE^PPT = c* approx 0.728547700136 < 1 = kappa_BE, where c* is the unique root in (3/5, 1) of the irreducible integer quartic c^4 - 26 c^3 + 173 c^2 - 184 c + 52 = 0 derived from the radical-free 8-dimensional SO(3) x Z_2 Wigner-6j commutant (with primal and dual optimality proved over Q[c]/(f(c))), while kappa_BE = 1 is proved analytically via an exact 4x4 (+) 4x4 block decomposition. Third, along the symmetric-space interpolation L_s = (1-s) L_{so(3)} + s L_p (s in [0,1]) of su(3) = so(3) + p, the bound-entanglement gap exhibits four phases with certified re-entrance: from 1 - c* approx 0.2715 at s = 0, it collapses into a decomposable pinch window at s = 1/10 (gap <= 51/100000), re-enters strictly positive by > 19x at s = 1/5 (gap >= 12617/1250050, exact approx 0.02907), and closes again with exact machine-certified decomposability at isotropic depolarizing s = 1/2 (purely co-positive P = 0, kappa = 9/2) and pure symmetric space s = 1 (kappa = 14/3). Fourth, on the depolarizing-regularized Spin-1 sub-Laplacian L_lambda = L_0^(3) + lambda L_dep at lambda = 8/25, we certify with zero floats via 24x24 CB, decomposable, and strict PPT certificates plus a 48x48 pure-integer Sym^2(C^3) DPS-2 certificate that kappa_BE^cb <= -952551/685675 < -1/10 <= kappa_BE^PPT <= -6138301/300495200 < -1/50 < 0 < +1/100 <= kappa_BE, proving that the unshifted M_{Gamma_2} itself is a non-decomposable entanglement witness. Fifth, resolving Open Problem 2 of ARR-2026-4CS3XH1KG58WZ82S, we certify with zero floats on the sub-Riemannian Baudoin-Garofalo pencil M_BG(2, c) that c_BG^cb(2) = 1/2 < 11/20 <= c_BG^PPT(2) <= 12300/20521 < 3/5 < 7/10 <= c_BG^(m=1)(2), establishing [3/5, 7/10] as a certified non-decomposable sub-Riemannian witness window. Public MIT repository: https://github.com/lluiseriksson/bound-entanglement-quantum-ricci-curvature (v1.0.0).

## Full Text

Bound Entanglement Drops Quantum Ricci Curvature:
Non-Decomposable Curvature Entanglement
Witnesses,
Re-Entrant SO(3) Phases, and Curvature Sign-Flips
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 2026
Abstract
For a tracial quantum Markov semigroup on Md(C) with Lindblad generator L, the unsta-
bilized Bakry–Émery curvature κBE(L) and its completely bounded stabilization κcb
BE(L) are
separated whenever entanglement lowers the carré du champ curvature ratio. We introduce the
exact intermediate PPT curvature κPPT
BE (L) obtained by optimizing over states with positive
partial transpose, yielding a universal three-tier hierarchy
κcb
BE(L) ≤κPPT
BE (L) ≤κBE(L).
By duality, the strict separation κPPT
BE (L) < κBE(L) holds if and only if PPT bound entanglement
strictly lowers quantum Ricci curvature, equivalently if and only if the interval (κPPT
BE (L), κBE(L)]
is nonempty and the curvature pencil WL(κ) = MΓ2−κMΓ1 is a non-decomposable entanglement
witness on Cd2−1 ⊗Cd for every κ therein.
We prove ﬁve main results, backed by an AST-
audited zero-ﬂoat SymPy veriﬁcation suite (handling all 24 × 24 and 48 × 48 exact Gaussian-
integer Bareiss certiﬁcates and symbolic reductions) together with a standalone zero-Mathlib
Lean 4.36.0 formalization (31 theorems covering the algebraic, commutant, Sylvester-minor, and
rational-chain layers; zero sorry, zero warnings):
1. Qubit collapse (d = 2): By the Størmer–Woronowicz decomposability theorem for positive
maps M3(C) →M2(C), κPPT
BE (L) = κBE(L) identically for every tracial qubit semigroup;
thus d = 3 (qutrit) is the exact minimal dimension for bound-entanglement curvature drops.
2. Exact irreducible quartic law on the SO(3) Spin-1 Casimir Laplacian L(3)
Cas: On
M3(C), we prove the exact three-tier separation
κcb
BE
L(3)
Cas

= 1
2 < κPPT
BE
L(3)
Cas

= c∗≈0.728547700136 < 1 = κBE
L(3)
Cas

,
where c∗is the unique root in ( 3
5, 1) of the irreducible integer quartic c4−26c3+173c2−184c+
52 = 0 derived from the exact radical-free 8-dimensional SO(3) × Z2 Wigner-6j commutant
(with both primal and dual optimality veriﬁed algebraically over Q[c]/(f(c))), while κBE = 1
is proved analytically via an exact 4 × 4 ⊕4 × 4 block decomposition.
3. Four-phase re-entrant SO(3) phase diagram: Along the symmetric-space interpolation
Ls = (1 −s)Lso(3) + sLp (s ∈[0, 1]) of su(3) = so(3) ⊕p, the bound-entanglement gap
∆BE(s) = κBE(Ls)−κPPT
BE (Ls) exhibits four phases with certiﬁed re-entrance: from 1−c∗≈
0.2715 at s = 0, it collapses into a decomposable pinch window at s =
1
10 (∆BE( 1
10) ≤
51
100000),
re-enters strictly positive by more than 19× at s = 1
5 (∆BE( 1
5) ≥
12617
1250050, exact ≈0.02907),
and closes again with exact machine-certiﬁed decomposability at isotropic depolarizing s = 1
2
(purely co-positive P = 0, κ = 9
2) and at the pure symmetric space s = 1 (κ = 14
3 ), matching
the numerically observed vanishing throughout [s3, 1] (s3 ≈0.275).
1
AIRR.SCIENCE  ·  ARR-2026-34CRXH2XH98HCA4Z v1  [Mathematics]  4 Dec 2026


4. First bound-entanglement-induced quantum Ricci curvature sign-ﬂip: On the
depolarizing-regularized Spin-1 sub-Laplacian Lλ = L(3)
0
+ λLdep at λ =
8
25, we certify
with zero ﬂoats via 24 × 24 CB, decomposable, and strict PPT certiﬁcates plus a 48 × 48
pure-integer Sym2(C3) DPS-2 certiﬁcate that
κcb
BE(L8/25) ≤−952551
685675 < −1
10 ≤κPPT
BE (L8/25) ≤−6138301
300495200 < −1
50 < 0 < + 1
100 ≤κBE(L8/25).
Hence the unshifted iterated carré du champ MΓ2 is itself a non-decomposable entanglement
witness: strictly positive on all product vectors, yet strictly negative on an explicit PPT
bound-entangled state.
5. Resolution
of
Open
Problem
2
of
ARR-2026-4CS3XH1KG58WZ82S: On the sub-
Riemannian Baudoin–Garofalo pencil MBG(2, c) on C8 ⊗C3, we certify with zero ﬂoats
that
ccb
BG(2) = 1
2 < 11
20 ≤cPPT
BG (2) ≤12300
20521 < 3
5 < 7
10 ≤c(m=1)
BG
(2),
establishing [ 3
5, 7
10] as a certiﬁed non-decomposable sub-Riemannian curvature witness win-
dow.
Keywords: Quantum Bakry–Émery Ricci curvature; bound entanglement; non-decomposable en-
tanglement witnesses; positive partial transpose (PPT); Doherty–Parrilo–Spedalieri (DPS) hierar-
chy; SO(3) Wigner-6j commutant; sub-Riemannian Baudoin–Garofalo hypocoercivity; zero-ﬂoat
computer-assisted proof; Lean 4.
MSC 2020: 81P40, 46L57, 47D07, 53C21, 90C22.
1
Introduction
Noncommutative generalizations of Bakry–Émery Ricci curvature [1] for quantum Markov semi-
groups (QMS) play a central role in quantum functional inequalities, modiﬁed logarithmic Sobolev
inequalities (MLSI), and decoherence-rate geometry [3, 4, 9, 11, 2, 13]. For a tracial GNS-symmetric
Lindblad generator L on Md(C) with carré du champ Γ and iterated carré du champ Γ2, the clas-
sical matrix-valued Bakry–Émery condition Γ2(X, X) ≥κΓ(X, X) for all X ∈Md(C) deﬁnes the
unstabilized curvature constant κBE(L), whereas tensoring L with idMm across all ancilla dimensions
m ≥1 deﬁnes the completely bounded (stabilized) curvature constant κcb
BE(L).
It is well known that κcb
BE(L) can lie strictly below κBE(L): ancillary entanglement lowers quan-
tum Bakry–Émery curvature, much as entanglement lowers the minimum output entropy or breaks
multiplicativity in quantum channel theory [11, 2, 6]. Yet a fundamental structural question linking
noncommutative geometry and quantum entanglement theory has remained completely unexplored:
Is every entanglement-induced drop in quantum Bakry–Émery Ricci curvature driven by
distillable (NPT) entanglement, or can PPT bound entanglement—states positive under
partial transpose [7, 8]—strictly lower quantum Ricci curvature, or even ﬂip its sign from
strictly positive to strictly negative?
The answer connects directly to the theory of non-decomposable entanglement witnesses [12, 14,
10]. When Γ and Γ2 are expressed in a basis {B1, . . . , Bd2−1} of traceless Md(C) as block Hermitian
matrices MΓ1, MΓ2 ∈Herm(Cd2−1 ⊗Cd), the curvature pencil
WL(κ) := MΓ2 −κMΓ1
satisﬁes:
• κ ≤κcb
BE(L) if and only if WL(κ) ⪰0 (positive semideﬁnite on all of Cd2−1 ⊗Cd);
• κ ≤κBE(L) if and only if WL(κ) is block-positive (nonnegative on all product vectors x ⊗y ∈
Cd2−1 ⊗Cd, equivalently on all separable states SEP).
2


Table 1: Summary of exact and zero-ﬂoat certiﬁed three-tier curvature thresholds across all models
in Sections 2–5. All fractions, polynomials, and inequalities are machine-veriﬁed with zero ﬂoating-
point arithmetic in verify_zero_float.py and BoundEntanglementCurvature.lean.
Model / Pencil
κcb
BE
κPPT
BE
κBE
Non-decomposable?
Any qubit QMS (d = 2)
κcb
BE
= κBE
κBE
Never (Thm. 2.3)
Spin-1 Casimir L(3)
Cas (s = 0)
1
2
c∗∈( 7285
10000, 7286
10000)
1
Yes: (c∗, 1] (Thm. 3.2)
L1/10 (Phase II pinch)
≈1.9778
≥2383
1000
1529−
√
587185
320
< 238351
100000
Gap ≤
51
100000 (Thm. 4.1)
L1/5 (Phase III re-entrant)
≈2.7047
≤391254
125005 < 313
100
≥157
50 (exact ≈3.1416)
Yes: > 19× re-entrance
L1/2 = 6Ldep (Phase IV)
11
3
9
2 (P = 0, co-pos.)
9
2
No (exact ∆= 0)
L1 = Lp (Phase IV)
23
6
14
3 (exact P + QTB)
14
3
No (exact ∆= 0)
L(3)
0
+ 8
25Ldep (Sign-ﬂip)
≤−952551
685675
∈[−1
10, −6138301
300495200]
≥+ 1
100 > 0
Yes: MΓ2 witness (Thm. 5.2)
BG pencil MBG(2, c)
1
2
∈[ 11
20, 12300
20521]
≥7
10 (48 × 48 DPS-2)
Yes: [ 3
5, 7
10] (Thm. 5.3)
Between all states D and separable states SEP sits the canonical convex cone of PPT states PPT =
{ρ ⪰0 : ρTB ⪰0}, whose dual cone is the cone of decomposable block-positive operators {P +
QTB : P, Q ⪰0}. Deﬁning the intermediate PPT curvature κPPT
BE (L) by requiring WL(κ) to be
decomposable yields a universal three-tier hierarchy
κcb
BE(L) ≤κPPT
BE (L) ≤κBE(L).
Whenever the second inequality is strict, WL(κ) is a non-decomposable entanglement witness for
every κ ∈(κPPT
BE (L), κBE(L)], meaning that canonical noncommutative Ricci curvature operators
naturally generate non-decomposable entanglement witnesses, and bound entanglement acts as a
genuine geometric obstruction that strictly lowers curvature.
1.1
Summary of Main Results
Table 1 collects the exact certiﬁed curvature thresholds across all models studied in this paper.
Epistemic scope and veriﬁcation split.
Every rational inequality, symbolic identity, 10 →8
SO(3) × Z2 symmetry check, 8 × 8 Wigner-6j matrix entry, primal/dual quartic optimality check
over Q[c]/(f(c)), 4×4 Sylvester minor proof, 24×24 CB/decomposable/PPT certiﬁcate, and 48×48
DPS-2 symmetric-extension certiﬁcate stated in Theorems 2.3–5.3 is veriﬁed with strictly zero
ﬂoating-point arithmetic in verify_zero_float.py (SymPy, using exact fraction-free Gaussian-
integer Hermitian Bareiss elimination for all 24 × 24 and 48 × 48 matrix positivity proofs). Inde-
pendently, BoundEntanglementCurvature.lean formalizes in standalone zero-Mathlib Lean 4.36.0
the algebraic and structural layers summarized in Table 2 (Sym2 embedding, partial-transpose sum-
mand reindexing, T8 identities, quartic radical elimination, 8-dimensional Wigner-6j certiﬁcates,
universal 4 × 4 minor positivity, and all ﬁnal rational separation chains). Floating-point numbers
(such as the approximate phase boundaries s1 ≈0.0725, s2 ≈0.1128, s3 ≈0.275 and curve traces
in Figures 1–2) are used solely for exploratory scans and visual illustration, never as inputs to any
theorem proof.
2
The Three-Tier Quantum Ricci Curvature Hierarchy and Qubit
Collapse
Let d ≥2 and let L : Md(C) →Md(C) be a tracial GNS-symmetric Lindblad generator (L(Id) = 0,
Tr(L(X)∗Y ) = Tr(X∗L(Y )), and L generates a unital completely positive trace-preserving semi-
group Pt = etL). In particular, every generator of Lindblad-derivation form
L(X) =
r
X
α=1
δ2
α(X),
δα(X) := i[Hα, X],
Hα = H∗
α ∈Md(C),
3


as well as every depolarizing perturbation Ldep(X) = Tr(X)
d
Id −X, is tracial and GNS-symmetric.
The associated carré du champ and iterated carré du champ sesquilinear forms Md(C) × Md(C) →
Md(C) are
Γ(X, Y ) :=
1
2
L(X∗Y ) −L(X)∗Y −X∗L(Y )
,
(1)
Γ2(X, Y ) :=
1
2
L(Γ(X, Y )) −Γ(L(X), Y ) −Γ(X, L(Y ))
.
(2)
Since L(Id) = 0, both Γ and Γ2 vanish whenever either argument is a scalar multiple of Id. Fix
any basis B = {B1, . . . , Bn} of the (d2 −1)-dimensional traceless subspace M0
d(C) := {X ∈Md(C) :
Tr(X) = 0}, where n := d2 −1. Deﬁne the block Hermitian matrices MΓ1, MΓ2 ∈Herm(Cn ⊗Cd)
by their d × d blocks
MΓ1

ij := Γ(Bi, Bj) ∈Md(C),
MΓ2

ij := Γ2(Bi, Bj) ∈Md(C)
(1 ≤i, j ≤n).
(3)
For any X = Pn
j=1 xjBj ∈M0
d(C) and y ∈Cd, we have the exact quadratic-form identities
(x ⊗y)∗MΓ1(x ⊗y) = ⟨y, Γ(X, X)y⟩,
(x ⊗y)∗MΓ2(x ⊗y) = ⟨y, Γ2(X, X)y⟩.
(4)
More generally, for any vector η = Pn
j=1 ej ⊗vj ∈Cn ⊗Cd (vj ∈Cd), taking ancilla dimension
m = n, observable X = Pn
j=1 Bj ⊗|e1⟩⟨ej| ∈M0
d(C)⊗Mn(C), and vector ξ = Pn
j=1 vj ⊗ej ∈Cd⊗Cn
yields
⟨ξ, (Γk ⊗idMn)(X, X)ξ⟩=
n
X
i,j=1
⟨vi, Γk(Bi, Bj)vj⟩= η∗MΓkη
(k ∈{1, 2}).
Conversely, any X = Pn
j=1 Bj ⊗Aj ∈M0
d(C) ⊗Mm(C) acting on ξ = Pm
r=1 yr ⊗er yields a sum of
such quadratic forms Pm
s=1 η∗
sMΓkηs with ηs = Pn
j=1 ej ⊗
P
r(Aj)sryr
. Thus complete positivity
of Γ2 −κΓ across all ancilla dimensions m ≥1 (already saturated at m = d by Choi’s theorem) is
equivalent to full matrix positivity MΓ2 −κMΓ1 ⪰0.
Lemma 2.1 (Basis Invariance). If
eB = { eB1, . . . , eBn} is another basis of M0
d(C) with
eBj =
Pn
i=1 AijBi (A ∈GLn(C)), then f
MΓk = (A∗⊗Id) MΓk (A ⊗Id) for k ∈{1, 2}. Consequently, posi-
tivity (⪰0), decomposability (P +QTB with P, Q ⪰0), and block-positivity of WL(κ) = MΓ2 −κMΓ1
are strictly invariant under change of traceless basis B.
Proof. Sesquilinearity of Γk gives Γk( eBi, eBj) = P
a,b AaiAbjΓk(Ba, Bb), which is precisely (A∗⊗
Id)MΓk(A⊗Id). Local invertible congruence (A∗⊗Id)(·)(A⊗Id) preserves positive semideﬁniteness,
preserves the cone of product vectors {x ⊗y}, and commutes with partial transpose on the second
tensor factor B = Cd:
(A∗⊗Id) Q (A ⊗Id)
TB = (A∗⊗Id) QTB (A ⊗Id).
Hence decomposability P + QTB (P, Q ⪰0) is preserved identically.
We write Dn,d := {ρ ∈Herm(Cn ⊗Cd) : ρ ⪰0, Tr(ρ) = 1}, PPTn,d := {ρ ∈Dn,d : ρTB ⪰0},
and SEPn,d := conv{|x ⊗y⟩⟨x ⊗y| : ∥x∥= ∥y∥= 1}.
Deﬁnition 2.2 (Three-Tier Quantum Bakry–Émery Curvature Hierarchy). Assume L̸ = 0 (so
MΓ1̸ = 0). Deﬁne the three curvature constants
κcb
BE(L) := sup
κ ∈R : MΓ2 −κMΓ1 ⪰0
	,
(5)
κPPT
BE (L) := sup
κ ∈R : ∃P, Q ⪰0 such that MΓ2 −κMΓ1 = P + QTB	,
(6)
κBE(L) := sup
κ ∈R : (x ⊗y)∗(MΓ2 −κMΓ1)(x ⊗y) ≥0 ∀x ∈Cn, y ∈Cd	.
(7)
We call ∆BE(L) := κBE(L) −κPPT
BE (L) ≥0 the bound-entanglement curvature gap.
Theorem 2.3 (Universal Three-Tier Hierarchy, Duality, and Qubit Collapse). For every nonzero
tracial GNS-symmetric Lindblad generator L on Md(C):
4


(i) Universal ordering:
−∞≤κcb
BE(L) ≤κPPT
BE (L) ≤κBE(L) < +∞.
(ii) Weak duality and exact variational upper bounds:
κcb
BE(L) ≤
inf
ρ∈Dn,d
Tr(MΓ1ρ)>0
Tr(MΓ2ρ)
Tr(MΓ1ρ),
κPPT
BE (L) ≤
inf
ρ∈PPTn,d
Tr(MΓ1ρ)>0
Tr(MΓ2ρ)
Tr(MΓ1ρ),
κBE(L) =
inf
ρ∈SEPn,d
Tr(MΓ1ρ)>0
Tr(MΓ2ρ)
Tr(MΓ1ρ).
(8)
Moreover, whenever the conic Slater condition holds (for instance when MΓ1 ≻0, or when
MΓ2 −κ0MΓ1 ≻0 for some κ0 ∈R alongside dual Slater feasibility ρ = I/(nd) ∈int(PPTn,d)
with Tr(MΓ1) > 0), the ﬁrst two inequalities in (8) are exact equalities.
In particu-
lar, κPPT
BE (L) < κBE(L) if and only if the interval (κPPT
BE (L), κBE(L)] is nonempty and
WL(κ) = MΓ2 −κMΓ1 is a non-decomposable entanglement witness on Cd2−1 ⊗Cd for every
κ therein.
(iii) Qubit collapse (d = 2): If d = 2, then κPPT
BE (L) = κBE(L) identically for every tracial GNS-
symmetric QMS on M2(C). Thus d = 3 is the exact minimal Hilbert-space dimension in which
bound entanglement can lower quantum Bakry–Émery curvature.
Proof. (i) Every P ⪰0 is decomposable (P + 0TB). Conversely, for any P, Q ⪰0 and any product
vector x ⊗y ∈Cn ⊗Cd, partial-transpose reindexing gives
(x⊗y)∗QTB(x⊗y) =
n
X
i,j=1
d
X
a,b=1
xiya Qij,ba xjyb =
n
X
i,j=1
d
X
a,b=1
xiyb Qij,ba xjya = (x⊗¯y)∗Q(x⊗¯y) ≥0 (9)
(formally veriﬁed in ZComplex.partial_transpose_B_summand_reindexing in Lean 4.36.0). Thus
(x ⊗y)∗(P + QTB)(x ⊗y) ≥0, proving κcb
BE(L) ≤κPPT
BE (L) ≤κBE(L). Because Pt = etL is unital
and completely positive, Stinespring/Lindblad positivity guarantees MΓ1 ⪰0 (and Tr(MΓ1) > 0
since L̸ = 0 =⇒MΓ1̸ = 0). Consequently (x ⊗y)∗MΓ1(x ⊗y) > 0 for some product vector x ⊗y,
establishing κBE(L) < +∞.
(ii) If MΓ2 −κMΓ1 = P + QTB with P, Q ⪰0, then for any ρ ∈PPTn,d,
Tr
(MΓ2 −κMΓ1)ρ
 = Tr(Pρ) + Tr(QTBρ) = Tr(Pρ) + Tr(QρTB) ≥0,
giving κ ≤Tr(MΓ2ρ)/ Tr(MΓ1ρ) whenever Tr(MΓ1ρ) > 0. The Dn,d and SEPn,d bounds follow
identically (and the SEPn,d equality is immediate from (7)).
By standard conic programming
duality between the closed convex cone Kdec = {P +QTB : P, Q ⪰0} and its dual cone K∗
dec = {R ⪰
0 : RTB ⪰0}, strong duality holds whenever a strictly interior point exists (e.g. MΓ1 ≻0 ensures
MΓ2 −κMΓ1 ≻0 for κ ≪0, giving primal Slater feasibility). Whenever κ ∈(κPPT
BE (L), κBE(L)],
WL(κ) is block-positive (κ ≤κBE(L)) yet not decomposable (κ > κPPT
BE (L)), hence by deﬁnition
[10] a non-decomposable entanglement witness.
(iii) Let d = 2, so n = d2 −1 = 3 and WL(κ) ∈Herm(C3 ⊗C2).
For any κ ≤κBE(L),
the block-positive operator W = WL(κ) deﬁnes via the Jamiołkowski correspondence a positive
linear map ΦW : M3(C) →M2(C), ⟨y, ΦW (|x⟩⟨x′|)y′⟩:= (¯x ⊗y)∗W(¯x′ ⊗y′). By the Størmer–
Woronowicz theorem [12, 14], every positive linear map M2(C) →M3(C)—and hence by Hilbert–
Schmidt adjointness every positive linear map M3(C) →M2(C)—is decomposable: ΦW = ΦP +ΦQ◦
T with ΦP , ΦQ completely positive. Passing back to the Choi matrix gives W = P +(Choi(ΦQ))TA =
P + QTB, where P := Choi(ΦP ) ⪰0 and Q := Choi(ΦQ) ⪰0 (since HTA = (H)TB for Hermitian
H). Thus κ ≤κPPT
BE (L) for every κ ≤κBE(L), proving κPPT
BE (L) = κBE(L).
5


3
Exact Irreducible Quartic Law on the SO(3) Spin-1 Casimir
Laplacian
Consider the minimal non-trivial dimension d = 3 and the isotropic spin-1 SO(3) representation on
C3 with Hermitian generators
Jx =



0
0
0
0
0
−i
0
i
0


,
Jy =



0
0
i
0
0
0
−i
0
0


,
Jz =



0
−i
0
i
0
0
0
0
0


,
satisfying [Jx, Jy] = iJz cyclically and Tr(JkJℓ) = 2δkℓ. The Spin-1 Casimir Laplacian on M3(C) is
L(3)
Cas(X) := δ2
x(X) + δ2
y(X) + δ2
z(X) = −[Jx, [Jx, X]] −[Jy, [Jy, X]] −[Jz, [Jz, X]],
(10)
which is manifestly SO(3)-equivariant: L(3)
Cas(OXOT ) = O L(3)
Cas(X) OT for every O ∈SO(3).
3.1
Exact Radical-Free 8-Dimensional SO(3) × Z2 Wigner-6j Commutant
Under the adjoint action of SO(3), the traceless Lie algebra su(3) decomposes into irreducible spin-1
and spin-2 subspaces:
M0
3 (C) = V1 ⊕V2,
V1 = span{Jx, Jy, Jz},
V2 = span{P1, P2, P3, P4, P5/
√
3},
where P1 = E12 +E21, P2 = E13 +E31, P3 = E23 +E32, P4 = diag(1, −1, 0), and P5 = diag(1, 1, −2)
satisfy Tr(B∗
i Bj) = 2δij in the orthonormalized basis Bon = {Jx, Jy, Jz, P1, P2, P3, P4, P5/
√
3}. Here
L(3)
Cas|V1 = −2 id and L(3)
Cas|V2 = −6 id.
Tensoring with the fundamental spin-1 representation C3 ∼= V1 yields the Clebsch–Gordan de-
composition
C8 ⊗C3 ∼= (V1 ⊕V2) ⊗V1 ∼= V0 ⊕V ⊕2
1
⊕V ⊕2
2
⊕V3
(1 + 2 · 3 + 2 · 5 + 7 = 24).
(11)
The full SO(3)-commutant EndSO(3)(C8 ⊗C3) ∼= C ⊕M2(C) ⊕M2(C) ⊕C has a 10-dimensional real
subspace of Hermitian operators (1 + 4 + 4 + 1 = 10). To reduce further from 10 to 8 dimensions,
observe that because V1̸ ∼= V2 are inequivalent irreducibles, every SO(3)-equivariant QMS on M3(C)
acts as scalars on V1 and V2 (L|V1 = −λ1id, L|V2 = −λ2id) and therefore commutes with matrix
transposition X 7→XT on M3(C). In Bon, JT
k = −Jk and P T
a = +Pa, so transposition induces the
Z2 involution
τ(M) := (D ⊗I3) MT (D ⊗I3) = (D ⊗I3) M (D ⊗I3)
on Herm(C8 ⊗C3),
(12)
where D := diag(−I3, +I5) on V1 ⊕V2. Let P (11)
0
, P (11)
1
, P (11)
2
be the orthogonal projectors onto
V0, V1, V2 ⊂V1 ⊗V1 and P (21)
1
, P (21)
2
, P (21)
3
those onto V1, V2, V3 ⊂V2 ⊗V1.
Extracting the oﬀ-
diagonal intertwiners Uraw
1
:= P (11)
1
(MΓ1|12)P (21)
1
and Uraw
2
:= P (11)
2
(MΓ1|12)P (21)
2
directly from the
V1 × V2 oﬀ-diagonal block of MΓ1(L(3)
Cas) satisﬁes
Uraw
1
(Uraw
1
)∗= 15 P (11)
1
,
Uraw
2
(Uraw
2
)∗= 3 P (11)
2
,
eliminating all square roots from the commutant algebra!
Speciﬁcally, in Bon, δa(Jb) is purely
imaginary while δa(Pk) is real, so Uraw
1
, Uraw
2
are purely imaginary; hence the eight Hermitian basis
operators
eE =
P (11)
0
, P (21)
3
, P (11)
1
, P (21)
1
, Uraw
1
+ (Uraw
1
)∗, P (11)
2
, P (21)
2
, Uraw
2
+ (Uraw
2
)∗
(13)
(where eE4, eE7 are purely imaginary skew-symmetric Hermitian) are ﬁxed by τ (τ( eEa) = + eEa),
whereas the remaining two Hermitian commutant operators i(Uraw
1
−(Uraw
1
)∗) and i(Uraw
2
−(Uraw
2
)∗)
6


are negated by τ. An operator X = P7
a=0 da eEa in the 8-dimensional τ-invariant commutant has
squared Frobenius norm Tr(X2) = P7
a=0 wad2
a with integer weights W = diag(1, 7, 3, 3, 90, 5, 5, 30),
and is positive semideﬁnite (X ⪰0) if and only if
d0 ≥0,
d1 ≥0,
d2, d3 ≥0,
d2d3 ≥15d2
4,
d5, d6 ≥0,
d5d6 ≥3d2
7.
(14)
Crucially, because the fundamental representation V1 of SO(3) is real (O∗= O for O ∈SO(3)), par-
tial transposition TB on C3 commutes with both the diagonal SO(3) action and τ (since (MT )TB =
(MTB)T and D ⊗I3 is diagonal), and therefore preserves the 8-dimensional SO(3) × Z2 commutant
identically.
Proposition 3.1 (Exact Rational Wigner-6j Partial-Transpose Involution). In the radical-free basis
(13), the partial transpose TB acts on coordinate vectors d ∈R8 via the exact rational 8 × 8 matrix
T8 =
















1
3
0
−1
0
0
5
3
0
0
0
1
15
0
3
5
0
0
1
3
0
−1
3
0
1
2
0
0
5
6
0
0
0
7
5
0
1
10
0
0
−1
2
0
0
0
0
0
1
2
0
0
−1
2
1
3
0
1
2
0
0
1
6
0
0
0
7
15
0
−3
10
0
0
5
6
0
0
0
0
0
−3
2
0
0
−1
2
















,
(15)
which satisﬁes T 2
8 = I8 and WT8 = T T
8 W identically. Furthermore, by averaging over SO(3) and
the Z2 involution τ in (12), the 24×24 PPT SDP for any SO(3)-equivariant QMS on M3(C) reduces
with zero loss of optimality to the 8-variable conic program over (14).
Proof. Direct symbolic computation of TB( eEj) and veriﬁcation of T 2
8 = I8, WT8 = T T
8 W, τ( eEa) =
+ eEa, τ(i(Uraw
k
−(Uraw
k
)∗)) = −i(Uraw
k
−(Uraw
k
)∗), and τ(MΓk(Ls)) = MΓk(Ls) are exact (Suite 1
of verify_zero_float.py; Theorems wigner6j_T8_involution and wigner6j_T8_self_adjoint
in Lean 4.36.0). Since SO(3) acts orthogonally on C3, Haar twirling projects any feasible (P, Q)
or ρ ∈PPT onto the 10-dimensional Hermitian SO(3)-commutant while preserving ⪰0, TB, and
objective value. Applying the Z2 average M 7→1
2(M + τ(M)) preserves positive semideﬁniteness
(since M ⪰0 =⇒MT ⪰0), commutes with TB, ﬁxes MΓ1, MΓ2, and annihilates the two τ-odd
basis elements, reducing the SDP without loss of optimality to the 8-dimensional basis (13).
3.2
Exact Three-Tier Separation and Irreducible Quartic Law
Theorem 3.2 (Exact Three-Tier Separation on L(3)
Cas). For the isotropic SO(3) Spin-1 Casimir
Laplacian L(3)
Cas on M3(C),
κcb
BE
L(3)
Cas
 = 1
2 < κPPT
BE
L(3)
Cas
 = c∗< 1 = κBE
L(3)
Cas
,
(16)
where:
(i) Tier 1 (κcb
BE = 1
2): MΓ2 −1
2MΓ1 ⪰0 with exact zero modes on V0 and on a 5-dimensional
copy of V2 arising from a rank-1 degeneracy in the 2 × 2 multiplicity space of V ⊕2
2
.
(ii) Tier 2 (κPPT
BE
= c∗≈0.728547700136): c∗is the unique root in (3
5, 1)—explicitly bracketed in
( 7285
10000, 7286
10000)—of the irreducible integer quartic
f(c) := c4 −26c3 + 173c2 −184c + 52 = 0.
(17)
Explicit zero-ﬂoat upper bounds are witnessed by the 5-integer SO(3)-invariant PPT state r =
(174, 11, 0, 0, 0, 130, 5, −13) in the basis (13), giving Tr(MΓ2ρ)/ Tr(MΓ1ρ) = 892
1031 < 1, and by a
strict full-rank 24 × 24 rational PPT state giving 4154
5545 < 3
4 < 1.
7


(iii) Tier 3 (κBE = 1):
Every product vector x ⊗y ∈C8 ⊗C3 satisﬁes ⟨y, Γ2(X, X)y⟩≥
⟨y, Γ(X, X)y⟩, with exact equality attained by product witnesses at canonical orbit angles θ = 0
and θ = π/4.
Consequently, for every κ ∈(c∗, 1], WCas(κ) := MΓ2 −κMΓ1 is an explicit SO(3)-invariant non-
decomposable entanglement witness on C8 ⊗C3.
Proof. In the radical-free basis (13), exact computation gives
dM1(0) = (4, 0, 1, 15, 1, 1, 3, 1),
dM2(0) = (2, 2, 4, 72, 2, 2, 26, 4).
(18)
Proof of (i). At κ = 1
2, v := dM2(0) −1
2dM1(0) = (0, 2, 7
2, 129
2 , 3
2, 3
2, 49
2 , 7
2). Every block satisﬁes (14):
v0 = 0, v1 = 2 > 0, v2v3 −15v2
4 = 903
4 −135
4 = 192 > 0, and v5v6 −3v2
7 = 147
4 −147
4 = 0. Since v0 = 0
while dM1(0)0 = 4 > 0, κcb
BE(L(3)
Cas) = 1
2.
Proof of (ii).
By Proposition 3.1, we seek the largest c ∈(1
2, 1) such that p := dM2(0) −
c dM1(0) −T8q and q satisfy (14). Consider the active primal face p0 = p1 = q0 = q1 = 0 and
q5 = q6 = q7 = 0 (Q2 = 0), with Q1 rank-1. From p0 = (2 −4c) + q2 = 0 and p1 = 2 −3
5q3 = 0
we obtain q2 = 4c −2 > 0 and q3 = 10
3 > 0. Rank-1 positivity of Q1 (15q2
4 = q2q3 = 20
3 (2c −1))
selects the optimal branch q4 = −2
3
√2c −1. Substituting q = (0, 0, 4c −2, 10
3 , −2
3
√2c −1, 0, 0, 0)
into p = dM2(0) −c dM1(0) −T8q yields
p2 = 5 −3c > 0,
p3 = 215
3 −15c > 0,
p4 = 2 −c + 1
3
√
2c −1,
p5 = 3 −3c > 0,
p6 = 27 −3c > 0,
p7 = 4 −c −
√
2c −1.
For P2, setting rrad := √2c −1 > 0,
det P2 = p5p6 −3p2
7 = (3 −3c)(27 −3c) −3(4 −c −rrad)2 = 6
c2 −12c + 6 + (4 −c)rrad
.
Setting det P2 = 0 gives −(c2 −12c + 6) = (4 −c)√2c −1. Squaring both sides and subtracting
yields
(c2 −12c + 6)2 −(4 −c)2(2c −1) = c4 −26c3 + 173c2 −184c + 52 = f(c) = 0
(veriﬁed in Lean 4.36.0 as casimir_quartic_radical_elimination). Over Q, f(c) is irreducible.
On [ 1
2, 52
100], both A(c) = 6(c2 −12c + 6) > 0 and B(c) = 6(4 −c) > 0, so det P2 = A(c) +
B(c)√2c −1 > 0 strictly (excluding the spurious squared root ≈0.5021). By exact Sturm counting,
f has zero roots in [ 52
100, 3
5] and a unique root c∗in (3
5, 1), bracketed by f( 7285
10000) < 0 < f( 7286
10000),
where A(c∗) < 0 < B(c∗) conﬁrms det P2(c∗) = 0. In the quotient ﬁeld Q(c∗) ∼= Q[c]/(f(c)), rrad :=
√2c∗−1 = −(c∗2−12c∗+6)/(4−c∗) reduces to a degree-3 polynomial in Q[c] satisfying r2
rad ≡2c−1
(mod f(c)) and rrad > 0 on [ 7285
10000, 7286
10000]. Exact Sturm veriﬁcation on [ 7285
10000, 7286
10000] proves p2 > 0,
p3 > 0, and p2p3 −15p2
4 > 130 > 0, so P1(c∗) ≻0 strictly (Suite 1 of verify_zero_float.py).
Thus c∗≤κPPT
BE (L(3)
Cas).
For dual optimality, complementary slackness selects the explicit boundary SO(3)×Z2-invariant
PPT vector r(c∗) ∈Q(c∗)8 with r2 = r3 = r4 = 0 (R1 = 0),
r5 = 27 −3c∗,
r6 = 3 −3c∗,
r7 = c∗+ rrad −4,
r0 = 15
c∗+ (10 −c∗)rrad −4

2rrad
,
r1 = 15
−2c∗2 + 9c∗+ (2 −3c∗)rrad −4

14rrad
.
Reducing modulo f(c) in Q[c]/(f(c)) (Suite 1 of verify_zero_float.py) conﬁrms exact zero
remainders for det R2 = r5r6 −3r2
7 ≡0, det((T8r)1) ≡0, and ⟨r, dM2(0) −c dM1(0)⟩W ≡0
(mod f(c)), while exact Sturm counting on [ 7285
10000, 7286
10000] proves strict positivity of r0, r1, r5, r6,
all diagonal entries and det((T8r)2) of T8r, and the denominator ⟨r, dM1(0)⟩W > 0. Normalizing
R := P
a ra eEa by Tr(R) > 0 yields a feasible boundary PPT state attaining exact ratio c∗, proving
κPPT
BE (L(3)
Cas) = c∗.
Independently, the 5-integer vector r = (174, 11, 0, 0, 0, 130, 5, −13) satisﬁes
8


(14) for both r and T8r and yields the exact ratio
892
1031 < 1 (casimir_5int_ppt_state_psd,
casimir_5int_ppt_state_ratio), while the strict full-rank 24 × 24 matrix Rcas archived in
c06_certificates.json (normalized to ρcas = Rcas/ Tr(Rcas)) achieves 4154
5545 < 3
4 < 1.
Proof of (iii). Let y ∈C3 be any unit vector. Write y = u + iv with u, v ∈R3. Choosing a
global phase ϕ ∈R so that ⟨Re(eiϕy), Im(eiϕy)⟩= 1
2(∥u∥2 −∥v∥2) sin(2ϕ) + ⟨u, v⟩cos(2ϕ) = 0 and
replacing y by eiϕy (which leaves ⟨y, Γk(X, X)y⟩invariant), we obtain orthogonal real vectors u ⊥v
with ∥u∥2 + ∥v∥2 = 1. Swapping u ↔v (via y 7→iy) if needed ensures ∥u∥≥∥v∥≥0, and an
orthogonal rotation O ∈SO(3) aligns u = (cos θ) e1 and v = (sin θ) e2 with θ ∈[0, π/4]. By SO(3)
equivariance of L(3)
Cas, it suﬃces to verify positive semideﬁniteness of the 8 × 8 Hermitian matrix
H(c, s)ij := ⟨y(θ), (Γ2 −Γ)(Bi, Bj)y(θ)⟩for y(θ) = c e1 + is e2 (c = cos θ, s = sin θ, c2 + s2 = 1).
In the Cartesian basis Bcart = (Jx, Jy, Jz, P1, P2, P3, P4, P5), every cross entry between the two
index sets {Jx, Jy, P2, P3} and {Jz, P1, P4, P5} vanishes identically, so H(c, s) ∼= H1(c, s) ⊕H2(c, s)
splits into two exact 4 × 4 Hermitian blocks:
H1(c, s) =





2s2
0
−6cs
0
0
2c2
0
−6cs
−6cs
0
16 + 6c2
20ics
0
−6cs
−20ics
16 + 6s2




,
H2(c, s) =





2
0
0
12cs
0
22
−40ics
0
0
40ics
22
6(c2 −s2)
12cs
0
6(c2 −s2)
54




.
For cs̸ = 0, the top-left block diag(2s2, 2c2) of H1 is strictly positive deﬁnite, and its 2 × 2 Schur
complement is
S1(c, s) =
 
16 −12c2
20ics
−20ics
16 −12s2
!
,
which satisﬁes Tr(S1) = 32 −12(c2 + s2) = 20 > 0 and
det S1 = (16 −12s2)(16 −12c2) −400c2s2 = 64(c2 −s2)2 ≥0,
with det H1(c, s) = 256c2s2(c2 −s2)2 ≥0. At the boundary points θ = 0 (c = 1, s = 0) and θ = π/4
(c = s = 1/
√
2), direct evaluation conﬁrms H1 ⪰0 with a 1-dimensional kernel; in particular, at
θ = 0, X = Jx satisﬁes ⟨e1, Γ(Jx, Jx)e1⟩= 2 > 0 and ⟨e1, Γ2(Jx, Jx)e1⟩= 2, proving exact tightness
κBE ≤1 (and similarly the nullvector of H1(π/4) achieves ratio 1 at θ = π/4).
For H2(c, s), setting u := c2s2 ∈[0, 1
4], the four Sylvester leading principal minors are
∆1 = 2,
∆2 = 44,
∆3 = 2(484 −1600u) ≥168 > 0,
∆4 = 1152(200u2 −205u + 44).
Since 4(200u2 −205u + 44) = 50(1 −4u)2 + 105(1 −4u) + 21 ≥21 for all u ∈[0, 1
4], we have
∆4 ≥6048 > 0 uniformly (Theorems casimir_H1_schur_nonneg and casimir_H2_strictly_pd in
Lean 4.36.0). Hence H2(c, s) ≻0 and H1(c, s) ⪰0 for every θ ∈[0, π/4], proving κBE(L(3)
Cas) = 1.
4
Four-Phase Re-Entrant SO(3) Bound-Entanglement Phase Dia-
gram
The Lie algebra su(3) admits the symmetric-space Cartan decomposition su(3) = so(3) ⊕p, where
p = spanR{P1, P2, P3, P4, P5/
√
3}. Deﬁne the complementary SO(3)-equivariant symmetric-space
Laplacian
Lp(X) :=
4
X
a=1
δ2
Pa(X) + 1
3 δ2
P5(X),
which satisﬁes Lp|V1 = −10 id and Lp|V2 = −6 id, so that Lso(3) + Lp = −12 id|M0
3 (C) = 12 Ldep.
Consider the one-parameter SO(3)-equivariant family
Ls := (1 −s) Lso(3) + s Lp,
s ∈[0, 1],
(19)
9


which interpolates smoothly between the Spin-1 Casimir Laplacian (s = 0), the isotropic qutrit
depolarizing semigroup (s = 1
2, where L1/2 = 6 Ldep), and the pure symmetric-space Laplacian
(s = 1).
In the radical-free 8-dimensional Wigner-6j basis (13), both MΓ1(Ls) and MΓ2(Ls) are exact
integer polynomials in s (Suite 1 of verify_zero_float.py):
dM1(s) =
4(1 −s), 4s, 14s + 1, 15 −6s, 2s + 1, 2s + 1, 3 −2s, 1 −2s
,
(20)
dM2(s) =
2(1 + 28s −24s2), 2(1 + 20s −8s2), 4(1 + 3s + 26s2), 12(6 −5s + 2s2),
2(1 + 2s + 4s2), 2(1 + 10s + 12s2), 2(13 −10s + 4s2), 4(1 + s)(1 −2s)
.
(21)
Remarkably, the exact 4 × 4 ⊕4 × 4 block diagonalization H(s, c, s′) ∼= H1(s, θ) ⊕H2(s, θ) in
the Cartesian basis Bcart persists for every s ∈[0, 1] and θ ∈[0, π/4], enabling exact zero-ﬂoat
certiﬁcation of a surprising re-entrant bound-entanglement phase diagram (Figure 1).
Theorem 4.1 (Four-Phase Re-Entrant SO(3) Bound-Entanglement Phase Diagram). Along the
SO(3)-equivariant family Ls = (1 −s)Lso(3) + sLp (s ∈[0, 1]), the bound-entanglement curvature
gap ∆BE(s) = κBE(Ls) −κPPT
BE (Ls) exhibits four distinct phases, certiﬁed with zero ﬂoating-point
arithmetic at four benchmark points:
(i) Phase I (Lobe 1, s = 0): ∆BE(0) = 1 −c∗∈( 2714
10000, 2715
10000) (Theorem 3.2).
(ii) Phase II (Decomposable pinch window, s = 1
10):
2383
1000 ≤κPPT
BE (L1/10) ≤κBE(L1/10) ≤1529 −
√
587185
320
< 238351
100000,
so ∆BE( 1
10) ≤
51
100000 (numerically ∆BE(s) < 10−10 on s ∈[0.075, 0.112], with Phase II ending
near s2 ≈0.1128).
(iii) Phase III (Strict re-entrance in Lobe 2, s = 1
5):
κPPT
BE (L1/5) ≤391254
125005 < 313
100 < 157
50
≤κBE(L1/5),
yielding ∆BE(1
5) ≥
12617
1250050 > 19 ∆BE( 1
10) (exact ∆BE(1
5) ≈0.02907).
Thus the bound-
entanglement gap is non-monotone and strictly re-enters after collapsing in Phase II.
(iv) Phase IV (Decomposable regime, s ∈{ 1
2, 1}):
• At isotropic depolarizing s =
1
2 (L1/2 = 6Ldep):
κcb
BE(L1/2) =
11
3
< κPPT
BE (L1/2) =
κBE(L1/2) =
9
2, certiﬁed by an exact purely co-positive factorization (P = 0, Q ⪰0);
equivalently,
MΓ2(Ldep) −3
4MΓ1(Ldep)
TB ⪰0.
• At the pure symmetric space s = 1 (Lp): κcb
BE(Lp) = 23
6 < κPPT
BE (Lp) = κBE(Lp) = 14
3 ,
certiﬁed by an exact rational decomposable factorization P + QTB.
Proof. All four phases are certiﬁed directly in the radical-free 8-dimensional commutant (13) and
the 4×4⊕4×4 Cartesian blocks (Suite 3 of verify_zero_float.py; Part V of BoundEntanglement
Curvature.lean).
(i) Follows immediately from Theorem 3.2.
(ii) At s = 1
10 and κ = 2383
1000, setting
qpinch =
1
10000
12818, 0, 18875, 74563, −9210, 8, 12387, −51

yields ppinch = dM2( 1
10) −2383
1000dM1( 1
10) −T8qpinch, with both qpinch and ppinch strictly satisfying
(14) (phase2_pinch_s1_10_decomposable). Conversely, det H1( 1
10, π
4 ) = 0 at κ = 1529−
√
587185
320
<
238351
100000 (phase2_pinch_upper_bound_radical), and the 4 × 4 denominator block H1,Γ1( 1
10, π
4 ) ≻0
10


passes exact Bareiss veriﬁcation (so every nonzero nullvector has strictly positive Γ-form), giving
∆BE( 1
10) ≤
51
100000.
(iii) At s = 1
5, the 8-integer vector rL2 = (666, 10, 430, 8, 14, 125, 1, −4) satisﬁes (14) for both rL2
and T8rL2, and achieves the exact curvature ratio 391254
125005 < 313
100 (phase3_lobe2_s1_5_ppt_state).
For the lower bound κBE(L1/5) ≥157
50 , setting t := cos2 θ ∈[ 1
2, 1] and u := cos2 θ sin2 θ ∈[0, 1
4], the
four Sylvester leading principal minors of H1(1
5, θ) at κ = 157
50 are
∆(1)
1
= 381t+149
250
,
∆(1)
2
= 39485−109224u
31250
,
∆(1)
3
= −22328676t3+135624456t2−163546935t+57845525
3906250
,
∆(1)
4
= 9675521280u2−6500194452u+1112575205
48828125
,
and those of H2(1
5, θ) are 149
250, 363609u+14329
15625
, 842618844u+40479425
3906250
, and 27(240480240u2+13355523656u+650751535)
48828125
.
All four minors of H2 have strictly positive coeﬃcients; ∆(1)
1 , ∆(1)
2
are trivially positive on [ 1
2, 1]
and [0, 1
4]; ∆(1)
4
has negative discriminant (38702085120 Q(u) = (19351042560u −6500194452)2 +
806452372499869296 > 0); and in Bernstein coordinates a = 2t −1 ≥0, b = 2 −2t ≥0 (a + b = 1),
the numerator of 8∆(1)
3
equals
60754960a3 + 6185856(a −b)2b + 13215228a2b + 6185856ab2 + 51310840b3 > 0
(proved universally for all rational t ∈[ 1
2, 1], u ∈[0, 1
4] in phase3_lobe2_H1_minors_strictly_pos
and phase3_lobe2_H2_minors_strictly_pos). Comparing gaps yields ∆BE(1
5) ≥
12617
1250050 > 19 ·
51
100000 (phase3_strict_reentrance_gap).
(iv) At s = 1
2, κ = 9
2, setting q1/2 = (18, 0, 9
2, 15
2 , −3
2, 9
2, 27
2 , 9
2) gives dM2(1
2) −9
2dM1(1
2) = T8q1/2
identically (so P = 0) with q1/2 rank-1 PSD on both V1 and V2 (phase4_s1_2_purely_copositive),
while a nonzero nullvector of H2(1
2, π
4 ) at κ = 9
2 has strictly positive denominator in H2,Γ1(1
2, π
4 ),
proving exact tightness κBE(L1/2) =
9
2; similarly, dM2(1
2) −11
3 dM1(1
2) ⪰0 with a rank-1 V1
zero mode of strictly positive denominator proves κcb
BE(L1/2) =
11
3 .
At s = 1, κ =
14
3 ,
setting q1
= (12, 0, 27, 5, 5
3, 19, 13, 5
3) yields p1
= ( 4
3, 0, 74
3 , 0, 0, 34
3 , 0, 0), both satisfying (14)
(phase4_s1_decomposable), while a nonzero nullvector of H2(1, π
4 ) at κ = 14
3 has strictly positive
Γ-form (proving κBE(Lp) = 14
3 ), and dM2(1) −23
6 dM1(1) ⪰0 with a rank-1 V1 zero mode of strictly
positive denominator proves κcb
BE(Lp) = 23
6 (all veriﬁed in Suite 3 of verify_zero_float.py).
Remark 4.2 (Active-Set Mechanism of Re-Entrance). Numerically tracing the active-set structure
of the 8-dimensional Wigner-6j SDP clariﬁes the four-phase transition: in Phase I (s < s1 ≈0.0725),
q0 = 0 (with Q2 = 0 up to s ≈0.071, activating at rank 1 just before s1); at s1, q0 > 0 activates
alongside rank-1 Q2, closing the bound-entanglement gap throughout Phase II ([s1, s2], s2 ≈0.1128);
at s2, Q2 drops back to zero and remains zero across the onset of Phase III (s ∈[0.12, 0.15]),
reactivating at rank 1 between s = 0.15 and s = 0.16 prior to the re-entrant benchmark at s = 1
5
as the extremal product orbit shifts from θ = π/4 to θ = 0 across s ∈[0.204, 0.217]; ﬁnally, at
s3 ≈0.275, the singlet positive weight p0 > 0 activates and permanently closes the gap for all
s ∈[s3, 1].
5
Bound-Entanglement Curvature Sign-Flip and Resolution of Cy-
cle 05 Open Problem 2
In Sections 3–4, both κPPT
BE
and κBE were positive.
We now turn to non-SO(3)-invariant sub-
Riemannian generators on M3(C), where we need a general zero-ﬂoat method to certify block-
positivity of a 24 × 24 Hermitian pencil W ∈Herm(C8 ⊗C3) without symmetry reduction.
11


0
π/16
π/8
3π/16
π/4
Canonical SO(3) orbit angle θ of y(θ) = cos θ e1 + isin θ e2
0.0
0.5
1.0
1.5
2.0
Eigenvalues of Hk(θ) at κ = 1
(a) Spin-1 Casimir (3)
Cas: 4 × 4 Block Positivity
λmin(H1(θ)) (touches 0 at θ = 0, π/4)
λ2(H1(θ))
λmin(H2(θ)) > 0 (strictly PD)
Exact tightness zeros (κBE = 1)
0.0
0.1
0.2
0.3
0.4
0.5
Symmetric-space mixing s in s = (1 −s)𝔰𝔬(3) + s𝔭
0.00
0.05
0.10
0.15
0.20
0.25
Bound-entanglement gap ΔBE(s) = κBE −κPPT
BE
s = 0: Δ = 1 −c * ≈0.271
Pinch s = 1
10
Re-entrant benchmark s = 1
5
s = 1
2 (purely co-pos.)
(b) Four-Phase Re-Entrant SO(3) Phase Diagram
Phase I: Lobe 1 (ΔBE > 0)
Phase II: Decomposable pinch (ΔBE = 0)
Phase III: Re-entrant Lobe 2 (ΔBE > 0)
Phase IV: Decomposable (s ∈[s3, 1])
1
2 (cb)
c * ≈0.7285 (PPT)
1 (BE)
Three-tier gap: NPT vs. PPT bound ent.
0.10
0.15
0.20
0.25
0.00
0.01
0.02
0.03
Zoom: Pinch → Re-Entrance
Figure 1: (a) Exact 4 × 4 block eigenvalues of H1(θ) and H2(θ) at κ = 1 for the Spin-1 Casimir
Laplacian L(3)
Cas, showing exact touching at θ = 0 and θ = π/4 while H2(θ) ≻0 uniformly; inset
shows the three-tier gap 1
2 < c∗≈0.7285 < 1. (b) Four-phase re-entrant SO(3) bound-entanglement
phase diagram ∆BE(s) = κBE(Ls) −κPPT
BE (Ls) along Ls = (1 −s)Lso(3) + sLp, highlighting the zero-
ﬂoat certiﬁed benchmarks at s = 0 (Phase I), s =
1
10 (Phase II pinch), s = 1
5 (Phase III re-entrant
benchmark), and s = 1
2 (Phase IV purely co-positive).
5.1
Pure-Integer Sym2(C3) DPS-2 Block-Positivity Certiﬁcates (Zero Radicals)
Recall the Doherty–Parrilo–Spedalieri (DPS) symmetric-extension hierarchy [5]: a Hermitian matrix
W ∈Herm(C8⊗C3) is block-positive if its symmetric lift ΠSym2(W⊗I3)ΠSym2 on C8⊗Sym2(C3) ∼=
C48 is decomposable with respect to partial transposition TA on C8. Standard orthonormal bases of
Sym2(C3) introduce irrational
1
√
2 entries. To keep all arithmetic strictly in Q(i) (zero square roots!),
we use the unnormalized pure-integer embedding Wsym ∈Z9×6 whose six columns correspond to the
unnormalized symmetric tensors
|00⟩,
|11⟩,
|22⟩,
|01⟩+ |10⟩,
|02⟩+ |20⟩,
|12⟩+ |21⟩,
and deﬁne W8 := I8 ⊗Wsym ∈Z72×48 and the 48 × 48 lifted matrix
f
WSym2 := W ∗
8 (W ⊗I3) W8 ∈Herm(C8 ⊗C6),
(22)
where W ⊗I3 acts on C8 ⊗(C3 ⊗C3) by tensoring each 3 × 3 block of W with I3.
Proposition 5.1 (Pure-Integer DPS-2 Soundness). Let W ∈Herm(C8⊗C3). If there exist R0, R1 ∈
Herm(C8 ⊗C6) such that
f
WSym2 = R0 + RTA
1 ,
R0 ⪰0,
R1 ⪰0,
where (RTA
1 )ij := (R1)ji ∈M6(C) (1 ≤i, j ≤8), then W is block-positive: (x⊗y)∗W(x⊗y) ≥0 for
all x ∈C8 and y ∈C3. If R0 ≻0 and R1 ≻0, then (x ⊗y)∗W(x ⊗y) > 0 for all nonzero x ∈C8,
y ∈C3.
Proof. For any y = (y0, y1, y2)T ∈C3, set ˜y := (y2
0, y2
1, y2
2, y0y1, y0y2, y1y2)T ∈C6.
By direct
expansion of the nine components (machine-checked in ZComplex.sym2_integer_embedding_exact
in Lean 4.36.0),
Wsym ˜y = y ⊗y ∈C9.
Hence, for any x ∈C8 and y ∈C3,
∥y∥2 (x ⊗y)∗W(x ⊗y) = (x ⊗y ⊗y)∗(W ⊗I3)(x ⊗y ⊗y) = (x ⊗˜y)∗f
WSym2(x ⊗˜y)
= (x ⊗˜y)∗R0(x ⊗˜y) + (x ⊗˜y)∗RTA
1 (x ⊗˜y)
= (x ⊗˜y)∗R0(x ⊗˜y) + (¯x ⊗˜y)∗R1(¯x ⊗˜y) ≥0,
12


where the last equality uses partial-transpose TA reindexing (machine-checked in Lean 4.36.0 as
partial_transpose_A_summand_reindexing). Since y̸ = 0 =⇒˜y̸ = 0, strict positivity of R0, R1
implies strict positivity of (x ⊗y)∗W(x ⊗y) for all nonzero x, y.
5.2
First Bound-Entanglement-Induced Quantum Ricci Curvature Sign-Flip
Consider the horizontal Spin-1 sub-Laplacian L(3)
0 (X) := δ2
Jx(X) + δ2
Jz(X) on M3(C) (which has
κBE(L(3)
0 ) = −∞due to the missing vertical direction Jy), regularized by adding isotropic depolar-
ization λLdep:
Lλ(X) := L(3)
0 (X)+λ Ldep(X) = −[Jx, [Jx, X]]−[Jz, [Jz, X]]+λ
 Tr(X)
3
I3 −X

,
λ > 0. (23)
For λ > 0, MΓ1(Lλ) ≻0 is strictly positive deﬁnite, and increasing λ lifts κcb
BE(Lλ), κPPT
BE (Lλ), and
κBE(Lλ) from negative to positive. Crucially, κBE(Lλ) crosses zero strictly before κPPT
BE (Lλ) does
(Figure 2(a)), creating an open parameter window in which bound entanglement alone ﬂips the sign
of quantum Ricci curvature from strictly positive to strictly negative.
Theorem 5.2 (Bound-Entanglement-Induced Quantum Ricci Curvature Sign-Flip). For the
depolarizing-regularized Spin-1 sub-Laplacian Lλ = L(3)
0
+ λLdep at λ = 8
25,
κcb
BE(L8/25) ≤−952551
685675 < −1
10 ≤κPPT
BE (L8/25) ≤−6138301
300495200 < −1
50 < 0 < + 1
100 ≤κBE(L8/25). (24)
In particular, the unshifted iterated carré du champ MΓ2(L8/25) is itself a non-decomposable entan-
glement witness on C8 ⊗C3: for every nonzero X ∈M0
3 (C) and nonzero y ∈C3,
⟨y, Γ2(X, X)y⟩≥
1
100 ⟨y, Γ(X, X)y⟩> 0,
yet there exists an explicit strict full-rank Gaussian-rational PPT bound-entangled state ρﬂip ≻0
(ρTB
ﬂip ≻0) satisfying Tr
MΓ2(L8/25) ρﬂip
 < −1
50 Tr
MΓ1(L8/25) ρﬂip
 < 0.
Proof. In the Gaussian-integer traceless basis Bstd of M0
3 (C), MΓ1(L8/25) has exact entries in
1
75Z[i]
and MΓ2(L8/25) has exact entries in
1
1875Z[i].
1. CB upper bound and PPT lower bound: The explicit integer vector vcb ∈Z[i]24 (signflip_cb_witness
in c06_certificates.json) satisﬁes v∗
cbMΓ2vcb/v∗
cbMΓ1vcb
= −952551
685675
< −13
10, proving
κcb
BE(L8/25) ≤−952551
685675.
At κ = −1
10, the explicit 24 × 24 matrix Qdec ∈
1
200Z[i]24×24
(signflip_ppt_decomp) yields Pdec := MΓ2 +
1
10MΓ1 −QTB
dec with 24/24 strictly positive
Bareiss minors for both Pdec and Qdec, proving −1
10 ≤κPPT
BE (L8/25).
2. PPT upper bound: The explicit 24×24 Gaussian-rational matrix Rﬂip ∈
1
500000Z[i]24×24 archived
in
c06_certificates.json
(signflip_ppt_state)
passes
exact
fraction-free
Gaussian-
integer Hermitian Bareiss elimination with 24/24 strictly positive integer leading principal
minors for both Rﬂip and RTB
ﬂip.
Setting the unit-trace PPT state ρﬂip := Rﬂip/ Tr(Rﬂip)
(here Tr(Rﬂip) =
499999
500000 > 0), exact rational trace evaluation gives Tr(MΓ1ρﬂip) > 0 and
Tr(MΓ2ρﬂip)/ Tr(MΓ1ρﬂip) = −6138301
300495200 < −1
50. By Theorem 2.3(ii), κPPT
BE (L8/25) ≤−6138301
300495200.
3. Block-positivity lower bound:
At κ = + 1
100, setting W := MΓ2 −
1
100MΓ1, the explicit
48 × 48 Gaussian-rational matrix R1 ∈
1
500Z[i]48×48 archived in c06_certificates.json
(signflip_dps2_zero) yields R0 := f
WSym2 −RTA
1 , and exact Hermitian Bareiss elimination
conﬁrms 48/48 strictly positive integer leading principal minors for both R0 and R1 (Suite 4 of
verify_zero_float.py). By Proposition 5.1, κBE(L8/25) ≥+ 1
100.
The complete strict rational chain −952551
685675 < −13
10 < −1
10 < −6138301
300495200 < −1
50 < 0 < + 1
100 is proved
in Lean 4.36.0 (sign_flip_strict_chain).
13


5.3
Exact Zero-Float Resolution of Open Problem 2 of ARR-2026-4CS3XH1KG58WZ82S
In [6], the sub-Riemannian quantum Baudoin–Garofalo curvature-dimension pencil for the Spin-1
sub-Laplacian L(3)
0
= δ2
Jx+δ2
Jz with vertical carré du champ ΓZ(X, Y ) := δJy(X)∗δJy(Y ) and vertical
weight ν > 0 was introduced:
MBG(ν, c) := MΓ2+νΓZ
2 −1
2 ΓZ −c MΓ1 ∈Herm(C8 ⊗C3),
where ΓZ
2 (X, Y ) := 1
2
L(3)
0 (ΓZ(X, Y )) −ΓZ(L(3)
0 (X), Y ) −ΓZ(X, L(3)
0 (Y ))
. Exactly as in Deﬁni-
tion 2.2, we deﬁne the three horizontal curvature thresholds of this Hermitian pencil by
ccb
BG(ν) := sup{c ∈R : MBG(ν, c) ⪰0},
cPPT
BG (ν) := sup{c ∈R : ∃P, Q ⪰0, MBG(ν, c) = P + QTB},
c(m=1)
BG
(ν) := sup{c ∈R : (x ⊗y)∗MBG(ν, c)(x ⊗y) ≥0 ∀x ∈C8, y ∈C3}.
Note that weak duality (Theorem 2.3(ii)) applies verbatim to general Hermitian pencils Mnum −
c Mden even when Mden = MΓ1(L(3)
0 ) is rank-deﬁcient (here rank 6 out of 24, with an 18-dimensional
kernel), provided Tr(Mdenρ) > 0. In [6], it was proved that at vertical weight ν = 2 (with vertical
curvature threshold ρ2 = 1
2) the completely bounded horizontal threshold is ccb
BG(2) = 1
2 (more
generally ccb
BG(ν) = 1 −1
ν for ν > 0) while cPPT
BG (2) ≥11
20 > 1
2, and Open Problem 2 of [6] asked
whether the unstabilized (m = 1) sub-Riemannian pencil MBG(ν, c) strictly separates from its
PPT threshold—i.e., whether MBG(ν, c) yields non-decomposable sub-Riemannian entanglement
witnesses. We settle this question aﬃrmatively with zero ﬂoats.
Theorem 5.3 (Non-Decomposable Sub-Riemannian Baudoin–Garofalo Witnesses). At vertical
weight ν = 2 on M3(C), the completely bounded, PPT, and unstabilized (m = 1) horizontal curva-
ture thresholds of the sub-Riemannian Baudoin–Garofalo pencil MBG(2, c) satisfy the strict zero-ﬂoat
separation
ccb
BG(2) = 1
2 < 11
20 ≤cPPT
BG (2) ≤12300
20521 < 3
5 <
7
10 ≤c(m=1)
BG
(2).
(25)
Consequently, for every c ∈[ 3
5, 7
10], MBG(2, c) is a certiﬁed non-decomposable sub-Riemannian en-
tanglement witness on C8 ⊗C3.
Proof. The equality ccb
BG(2) = 1
2 was proved in [6, Theorem 6.2]. For a self-contained zero-ﬂoat
proof of
11
20 ≤cPPT
BG (2) (independently conﬁrming [6, Theorem 6.2(iv)]), the explicit 24 × 24
matrix Qbg ∈
1
200Z[i]24×24 archived in c06_certificates.json (bg_nu2_ppt_decomp) satisﬁes
MBG(2, 11
20) = Pbg + QTB
bg with 24/24 strictly positive Bareiss minors for both Pbg and Qbg. Next,
the 24 × 24 strict unit-trace PPT state ρbg ∈
1
100000Z[i]24×24 archived in c06_certificates.json
(bg_nu2_ppt_state) passes exact Hermitian Bareiss elimination with 24/24 strictly positive minors
for both ρbg and ρTB
bg , yielding Tr(Mdenρbg) > 0 and the exact ratio 12300
20521 < 3
5. Conversely, at
c =
7
10, setting WBG := MBG(2, 7
10), the 48 × 48 Gaussian-rational matrix R1 ∈
1
100Z[i]48×48
(with denominator 100 and integer numerators bounded in magnitude by 1076) archived in
c06_certificates.json (bg_nu2_dps2_cert) satisﬁes
^
(WBG)Sym2
= R0 + RTA
1
with 48/48
strictly positive Bareiss minors for both R0 and R1 (Suite 5 of verify_zero_float.py).
By
Proposition 5.1 and weak duality, 1
2 < 11
20 ≤cPPT
BG (2) ≤12300
20521 < 3
5 < 7
10 ≤c(m=1)
BG
(2) (cycle05_open_
problem_2_window in Lean 4.36.0).
6
Machine Veriﬁcation Architecture and Reproducibility
Every theorem in this paper is backed by two independent, strictly zero-ﬂoat machine veriﬁ-
cation layers, archived in the public MIT-licensed companion repository https://github.com/
lluiseriksson/bound-entanglement-quantum-ricci-curvature:
14


0.250
0.275
0.300
0.325
0.350
0.375
0.400
0.425
0.450
Depolarizing regularization λ in λ = (3)
0 + λdep
−0.3
−0.2
−0.1
0.0
0.1
0.2
0.3
Quantum Bakry--Emery Ricci curvature κ
κcb
BE( 8
25) ≈−1.40 (below frame)
(a) Bound-Entanglement Curvature Sign-Flip (MΓ2 Witness)
Sign-flip zone (κPPT
BE < 0 < κBE)
κDPS2
BE
(λ) ≤κBE(λ) (48 × 48)
κPPT
BE (λ) (bound-entangled)
Zero-float cert. λ = 8
25: −1
50 < 0 < + 1
100
1.0
1.5
2.0
2.5
3.0
3.5
Vertical weight ν in Baudoin--Garofalo pencil MBG(ν, c)
−0.2
0.0
0.2
0.4
0.6
0.8
1.0
Horizontal curvature threshold c
Cycle 05 Open Problem 2
resolved at ν = 2
(b) Resolution of Cycle 05 Open Problem 2 (MBG(ν, c))
cDPS2
BG
(ν) ≤c(m = 1)
BG
(ν) (48 × 48)
cPPT
BG (ν) (PPT bound-entangled)
ccb
BG(ν) = 1 −1/ν (completely bounded)
Non-decomposable BG witness region
Zero-float cert. ν = 2: c ∈[3
5, 7
10]
Figure 2: (a) Bound-entanglement-induced quantum Ricci curvature sign-ﬂip on Lλ = L(3)
0 +λLdep,
showing the sign-ﬂip window where κPPT
BE (λ) < 0 < κDPS-2
BE
(λ) ≤κBE(λ) and highlighting the
zero-ﬂoat certiﬁed point λ =
8
25 (−1
50 < 0 < + 1
100). (b) Resolution of Open Problem 2 of [6] on
the sub-Riemannian Baudoin–Garofalo pencil MBG(ν, c), highlighting the zero-ﬂoat certiﬁed non-
decomposable witness window c ∈[ 3
5, 7
10] at ν = 2.
Table 2:
Complete mapping from paper theorems to zero-ﬂoat SymPy suites and standalone
Lean 4.36.0 theorems.
Paper Result
SymPy Suite (verify_zero_float.py)
Lean 4.36.0 Theorems (BoundEntanglementCurvature.lean)
Thm. 2.3 & Prop. 5.1
Suite 4 (W_sym * y_tilde == y x y)
sym2_integer_embedding_exact, partial_transpose_{A,B}_summand_reindexing
Prop. 3.1
Suite 1 (T 2
8 = I8, WT8 = T T
8 W)
wigner6j_T8_involution, wigner6j_T8_self_adjoint
Thm. 3.2 (Quartic)
Suite 1 (f(c), r5int, 24 × 24 PPT)
casimir_quartic_radical_elimination, casimir_5int_ppt_state_{psd,ratio}
Thm. 3.2 (κBE = 1)
Suite 2 (H1 ⊕H2, tightness)
casimir_H1_schur_nonneg, casimir_H2_strictly_pd
Thm. 4.1 (Phases II–IV)
Suite 3 (s ∈{ 1
10, 1
5, 1
2, 1})
phase2_pinch_*, phase3_lobe2_*, phase3_strict_reentrance_gap, phase4_*
Thm. 5.2 (Sign-Flip)
Suite 4 (24 × 24 PPT + 48 × 48 DPS-2)
sign_flip_strict_chain + sym2_integer_embedding_exact
Thm. 5.3 (Cycle 05 OP 2)
Suite 5 (24 × 24 PPT + 48 × 48 DPS-2)
cycle05_open_problem_2_window + sym2_integer_embedding_exact
1. AST-audited zero-ﬂoat SymPy veriﬁer (verify_zero_float.py): Enforces at runtime
via Python’s ast module that zero ﬂoat literals, zero float() calls, and zero ﬂoating-
point numerical libraries (numpy, scipy, cvxpy, mpmath) appear anywhere in the veriﬁer
(ZERO_FLOAT_AST_CLEAN). Positive deﬁniteness of all 24 × 24 PPT certiﬁcates and 48 × 48
DPS-2 certiﬁcates is proved via exact fraction-free Gaussian-integer Hermitian Bareiss elimi-
nation over Z[i], asserting exact remainder-0 integer division at every pivot step and verifying
strictly positive integer leading principal minors (Sylvester’s criterion).
All ﬁve suites pass
deterministically with report digest
master_sha256 = 0839a77df7eacf7f6ac341c7ef93c0261f95d7846ce163dabb292b6cceed98d3.
2. Standalone zero-Mathlib Lean 4.36.0 formalization (BoundEntanglementCurvature.lean
and
AuditAxioms.lean):
Compiles cleanly under lean -DwarningAsError=true with
31/31 theorems, 0 sorry, 0 warnings, and zero external dependencies.
The axiom
audit conﬁrms standard Lean axioms only (propext, Quot.sound, and Classical.choice,
with 19/31 theorems strictly Choice-free and 5 completely axiom-free).
7
Discussion and Open Problems
Our results demonstrate that bound entanglement is not a fringe curiosity in noncommutative
geometry: even the most canonical SO(3)-symmetric Laplacian on a single qutrit (L(3)
Cas) exhibits
a wide, exact algebraic bound-entanglement curvature gap κPPT
BE
= c∗< 1 = κBE governed by an
15


irreducible quartic, while mild depolarizing regularization of the Spin-1 sub-Laplacian turns the
unshifted iterated carré du champ MΓ2 itself into a non-decomposable entanglement witness. We
conclude with three concrete open problems.
Open Problem 7.1 (High-Spin Asymptotics of the SO(3) Casimir Gap). For the spin-j irreducible
representation of SO(3) on C2j+1 (d = 2j + 1 ≥3), how does the normalized bound-entanglement
gap
κBE(L(d)
Cas) −κPPT
BE (L(d)
Cas)
/κBE(L(d)
Cas) scale as d →∞? Does it remain bounded away from
zero, or vanish in the classical limit S2?
Open Problem 7.2 (Bound-Entanglement Sign-Flips for Entropic Curvature and MLSI). Does
there exist a tracial QMS on M3(C) whose intertwining/entropic Ricci curvature (Carlen–Maas
gradient-ﬂow convexity constant κent) is strictly positive on single-system states yet strictly negative
on a PPT bound-entangled composite state, or is the sign-ﬂip phenomenon speciﬁc to the quadratic
Bakry–Émery Γ2 form?
Open Problem 7.3 (Exact Algebraic Phase Boundaries of the Re-Entrant SO(3) Diagram). De-
termine the exact algebraic numbers s1 ≈0.0725, s2 ≈0.1128, and s3 ≈0.275 bounding the four
phases of Ls = (1 −s)Lso(3) + sLp, and prove analytically that ∆BE(s) = 0 identically throughout
[s1, s2] and [s3, 1].
AI Assistance and Licensing Disclosure.
This research was directed by Lluis Eriksson under
the AIRR-FOUNDER-1.0 governance framework with computational exploration, symbolic algebra,
Lean 4 formalization, and manuscript preparation assisted by Google Antigravity. All mathematical
claims were independently audited via strictly zero-ﬂoat symbolic and formal veriﬁcation.
The
manuscript is released under CC-BY-4.0, metadata under CC0-1.0, and companion code and Lean 4
proofs under the MIT License.
References
[1] D. Bakry and M. Émery, Diﬀusions hypercontractives, Séminaire de Probabilités XIX, Lecture
Notes in Mathematics 1123, Springer (1985), 177–206.
[2] M. Brannan, L. Gao, and M. Junge, Complete logarithmic Sobolev inequalities via Ricci curva-
ture bounded below, Adv. Math. 394 (2022), 108129.
[3] E. A. Carlen and J. Maas, An analog of the 2-Wasserstein metric in non-commutative probabil-
ity under which the fermionic Fokker–Planck equation is gradient ﬂow for the entropy, Comm.
Math. Phys. 331 (2014), 887–926.
[4] E. A. Carlen and J. Maas, Gradient ﬂow and entropy inequalities for quantum Markov semi-
groups with detailed balance, J. Funct. Anal. 273 (2017), 1810–1869.
[5] A. C. Doherty, P. A. Parrilo, and F. M. Spedalieri, Complete family of separability criteria,
Phys. Rev. A 69 (2004), 022308.
[6] L. Eriksson, Non-Commutative Baudoin–Garofalo Curvature-Dimension Theory for Com-
pact Symmetric-Space Quantum Sub-Laplacians:
Exact All-θ Complete CDcb
θ (ρ1, ρ2, κ),
Dimension-Free
Sub-Riemannian
Hypocoercivity,
Multi-Weight
CPn
Enhancement,
Ex-
act
d
≥
3
Sharpness
with
PPT
Ancilla
Drop,
and
SU(3)
Adjoint
Depth-3
Col-
lapse, AIRR Science, ARR-2026-4CS3XH1KG58WZ82S (2026), https://airr.science/papers/
ARR-2026-4CS3XH1KG58WZ82S/.
[7] M. Horodecki, P. Horodecki, and R. Horodecki, Separability of mixed states: necessary and
suﬃcient conditions, Phys. Lett. A 223 (1996), 1–8.
16


[8] M. Horodecki, P. Horodecki, and R. Horodecki, Mixed-state entanglement and distillation: is
there a “bound” entanglement in nature?, Phys. Rev. Lett. 80 (1998), 5239–5242.
[9] M. Junge and Q. Zeng, Noncommutative martingale deviation and Poincaré type inequalities
with applications, Probab. Theory Relat. Fields 161 (2015), 449–507.
[10] M. Lewenstein, B. Kraus, J. I. Cirac, and P. Horodecki, Optimization of entanglement witnesses,
Phys. Rev. A 62 (2000), 052310.
[11] H. Li, M. Junge, and N. LaRacuente, Graph Hörmander systems, arXiv:2006.14578 (2020).
[12] E. Størmer, Positive linear maps of operator algebras, Acta Math. 110 (1963), 233–278.
[13] M. Wirth and H. Zhang, Complete gradient estimates of quantum Markov semigroups, Comm.
Math. Phys. 387 (2021), 761–791.
[14] S. L. Woronowicz, Positive maps of low dimensional matrix algebras, Rep. Math. Phys. 10
(1976), 165–183.
17
