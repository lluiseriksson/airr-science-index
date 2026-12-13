# Universal Zero-Mathlib Lean 4 Certificates for Multi-Directional Tomography Switching, Polynomial Quotient Norms, Legendre Orthogonality, and Cyclotomic Factorization

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-79HZHAG1VW8AKTS6/](https://airr.science/papers/ARR-2026-79HZHAG1VW8AKTS6/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-79HZHAG1VW8AKTS6/ARR-2026-79HZHAG1VW8AKTS6-v2.pdf](https://airr.science/papers/ARR-2026-79HZHAG1VW8AKTS6/ARR-2026-79HZHAG1VW8AKTS6-v2.pdf)
- **AIRR Identifier:** `ARR-2026-79HZHAG1VW8AKTS6` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics
- **Keywords:** polynomial decompositions, discrete tomography, Hajdu-Tijdeman switching, Legendre polynomials, Sturm-Liouville orthogonality, moment uniqueness, cross-polytope slice integrals, cyclotomic polynomials, Lean 4, zero-float verification
- **AIRR-RATING-1.4 Screening:** 5.50/10 (6★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24648086](https://doi.org/10.5281/zenodo.24648086) · **ARK:** [ark:/77985/a1arr202679hzhag1vw8akts6.v2](https://n2t.net/ark:/77985/a1arr202679hzhag1vw8akts6.v2)

## How to Cite

> Lluis Eriksson (2026). Universal Zero-Mathlib Lean 4 Certificates for Multi-Directional Tomography Switching, Polynomial Quotient Norms, Legendre Orthogonality, and Cyclotomic Factorization. AIRR.SCIENCE, ARR-2026-79HZHAG1VW8AKTS6 (v2). https://airr.science/papers/ARR-2026-79HZHAG1VW8AKTS6/ https://doi.org/10.5281/zenodo.24648086

```bibtex
@article{arr_2026_79hzhag1vw8akts6,
  author  = {Lluis Eriksson},
  title   = {{Universal Zero-Mathlib Lean 4 Certificates for Multi-Directional Tomography Switching, Polynomial Quotient Norms, Legendre Orthogonality, and Cyclotomic Factorization}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-79HZHAG1VW8AKTS6 (v2)},
  url     = {https://airr.science/papers/ARR-2026-79HZHAG1VW8AKTS6/},
  doi     = {10.5281/zenodo.24648086},
}
```

## Abstract

We present a standalone, zero-Mathlib Lean 4.36.0 formalization (PolyDecompV2.lean, 4,930 lines, 20 universally quantified theorems compiled with -DwarningAsError=true, zero sorryAx, zero Lean.ofReduceBool; AuditAxioms.lean: 13 constructive [propext, Quot.sound] and 7 standard [propext, Classical.choice, Quot.sound]) paired with an AST-audited pure-integer Python verification harness (verify_polydecomp_v2.py, 8,173 AST nodes, 0 violations) and a six-suite adversarial red-team battery. Version 2 completely replaces the finite spot-checks and stubbed moment-vanishing proof of v1 with universal machine-checked proofs across four pillars: (1) universal arbitrary-k Hajdu-Tijdeman switching tensors S(V) over any commutative ring R, establishing directional X-ray annihilation, uncancelled formal switch-list length and L1 weight 2^k, exact determinant-projection factorization into prod_{v in V} (1 - t^{det(v,w)}), reconfiguration-chain invariance, and Z-linear independence for det(v,w) != 0; (2) universal polynomial ring laws, (1-x)^k-divisibility of arbitrary m-basic atoms, universal cube divisibility of the Proposition 3.7 witness F_{a,b,ab}(x) = (1-x)^3 Q_{a,b}(x) with coefficient non-negativity Q_{a,b} >= 0 and exact closed-form 2||Q_{a,b}||_1 = 2 Q_{a,b}(1) = ab(a-1)(b-1) for all a,b >= 2, plus arbitrary-degree base-t non-vanishing at the 2x-tighter threshold t >= B + 1; (3) a self-contained quotient construction of Q (QField), exact polynomial FTC and IBP on [-1,1], universal Bonnet recurrence, derivative identities, Sturm-Liouville ODE ((1-x^2) L'_n)' = -n(n+1) L_n, universal orthogonality and L^2 norm 2/(2n+1) for all i,j,n in N, genuine universal moment vanishing and L^2-definiteness on [-1,1] via Legendre basis expansion, Murphy=Bonnet agreement (n <= 5), and exact symmetries, constant marginal 2/k!, and diagonal Legendre expansions R_l^(k)(r,s) = sum_{j=0}^{k-1} c_{k,l,j} L_j(r) L_j(s) in Lean for the five reflection-inequivalent Keevash-Lim slice kernels (k <= 4); and (4) universal geometric-sum and prime-power cyclotomic identities, kernel-verified cyclotomic factorization x^m - 1 = prod_{d|m} Phi_d(x) for 1 <= m <= 24, universal cross-polytope volume recurrence n! V_n = 2^n, genuine symbolic bivariate iterated double integrals = 4/k!, and a concrete non-vacuity atlas. All 14 slice kernels for k in {2,3,4,5} are independently derived from Keevash-Lim's 4D symbolic integral in pure-integer Python and certified strictly diagonal in the Legendre basis, with explicit epistemic scope boundaries.

## Full Text

--- Page 1 ---
Universal Zero-Mathlib Lean 4 Certificates for
Multi-Directional Tomography Switching, Polynomial
Quotient Norms, Legendre Orthogonality, and
Cyclotomic Factorization
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 6, 2026
Version 2 (superseding ARR-2026-79HZHAG1VW8AKTS6 v1)
Abstract
We present a standalone, zero-Mathlib Lean 4.36.0 formalization (PolyDecompV2.lean,
4,930 lines, 20 universally quantified theorems) paired with an AST-audited pure-integer
Python verification harness (verify_polydecomp_v2.py, 8,173 AST nodes, zero floating-
point, true-division, non-constant exponentiation, or dynamic-execution operations) and a
six-suite adversarial red-team test battery. This v2 revision completely replaces the finite
spot-checks and stubbed moment-vanishing proof of v1 with universal machine-checked proofs
across four algebraic and analytic pillars motivated by discrete tomography reconfiguration
and Keevash–Lim’s polynomial decomposition framework: (1) universal arbitrary-k Hajdu–
Tijdeman switching tensors S(V ) over any commutative ring R, establishing exact directional
X-ray annihilation, uncancelled switch-list length and ℓ1 weight 2k, exact determinant-
projection factorization into Q
v∈V (1−tdet(v,w)), reconfiguration-chain invariance, and Z-linear
independence for det(v, w)̸ = 0; (2) universal polynomial ring laws, (1 −x)k-divisibility of
arbitrary m-basic atoms, universal cube divisibility of the Proposition 3.7 witness Fa,b,ab(x) =
(1 −x)3Qa,b(x) with coefficient non-negativity Qa,b ≥0 and exact closed-form quotient norm
2∥Qa,b∥1 = 2Qa,b(1) = ab(a −1)(b −1) for all a, b ≥2, plus arbitrary-degree base-t non-
vanishing at the 2×-tighter threshold t ≥B+1; (3) a self-contained quotient construction of Q
(QField), exact polynomial FTC and IBP on [−1, 1], universal Bonnet recurrence, derivative
identities, Sturm–Liouville ODE ((1 −x2)L′
n)′ = −n(n + 1)Ln, universal orthogonality
R 1
−1 LiLj = 0 (i̸ = j) and L2 norm 2/(2n + 1) for all i, j, n ∈N, a genuine universal moment-
vanishing and L2-definiteness theorem on [−1, 1] via Legendre basis expansion, exact Murphy–
Bonnet agreement (n ≤5), and exact symmetries, constant marginal
R 1
−1 R(k)
ℓ(r, s) ds = 2/k!,
and diagonal Legendre expansions R(k)
ℓ(r, s) = Pk−1
j=0 ck,ℓ,jLj(r)Lj(s) in Lean for the five
reflection-inequivalent Keevash–Lim slice kernels (k ≤4); and (4) universal geometric-
sum and prime-power cyclotomic identities, full kernel-verified factorization xm −1 =
Q
d|m Φd(x) for 1 ≤m ≤24, universal cross-polytope volume recurrence n! Vn = 2n, genuine
iterated bivariate double integrals
RR
R(k)
ℓ
= 4/k!, and a concrete non-vacuity atlas. Kernel
axiom auditing confirms 13 purely constructive theorems ([propext, Quot.sound]) and
7 standard theorems ([propext, Classical.choice, Quot.sound]), with zero sorryAx,
zero Lean.ofReduceBool, and zero warnings. All 14 slice kernels R(k)
ℓ
for k ∈{2, 3, 4, 5} are
further certified from Keevash–Lim’s 4D symbolic integral in pure integer arithmetic to be
strictly diagonal in the Legendre basis.
1
AIRR.SCIENCE  ·  ARR-2026-79HZHAG1VW8AKTS6 v2  [Mathematics]  6 Dec 2026


--- Page 2 ---
1
Introduction and Revision Summary
Exact polynomial decomposition and multi-directional discrete tomography share a common
algebraic core: switching configurations in Z2 whose directional X-rays vanish along a direction set
V project under linear determinant functionals to products of binomial factors Q
v∈V (1−xdet(v,w)),
while analytic bounds on decomposition complexity and cross-polytope slices hinge on exact
Legendre orthogonality, moment uniqueness on [−1, 1], cyclotomic sparsity, and quotient ℓ1-norm
amplification [1, 2, 3].
Version 1 of this record (ARR-2026-79HZHAG1VW8AKTS6 v1, companion to ARR-2026-
2FNF76TQBF8W0SRK) had three structural defects identified during peer review: (i) several
Lean theorems checked only isolated small integers rather than universal statements; (ii) the
moment-vanishing theorem was formalized only as a finite sum-of-squares stub rather than
an integral statement over polynomials; and (iii) the Python verification scripts depended on
fractions.Fraction without an AST audit enforcing strict integer-only arithmetic.
This v2 release resolves every defect from the ground up:
• Zero-Mathlib Universal Lean 4 Formalization: lean/PolyDecompV2.lean (4,930
lines) establishes 20 non-vacuous theorems over self-contained CommRing R, Poly R :=
List R, and quotient-constructed rational field QField, compiled under Lean 4.36.0 with
-DwarningAsError=true and audited 20/20 by lean/AuditAxioms.lean.
• Genuine Universal Legendre & Moment Theory: Rather than checking fixed degrees,
we prove the Bonnet recurrence, simultaneous derivative identities, Sturm–Liouville ODE,
full orthogonality
R 1
−1 LiLj = 0, L2 norm
R 1
−1 L2
n = 2/(2n + 1), Legendre basis expansion,
and universal moment vanishing for all n ∈N and all P ∈Q[x].
• Diagonal Legendre Spectrum of Keevash–Lim Slice Kernels: In Lean (thm16
and thm19), we formalize the five reflection-inequivalent explicit bivariate slice kernels for
k ∈{2, 3, 4}, proving exchange symmetry, parity, constant marginal
R 1
−1 R(k)
ℓ(r, s) ds = 2/k!,
genuine iterated double integral 4/k!, and exact diagonal Legendre expansions R(k)
ℓ(r, s) =
Pk−1
j=0 ck,ℓ,jLj(r)Lj(s); in parallel, our pure-integer symbolic 4D integrator derives all 14
kernels for k ∈{2, 3, 4, 5} directly from Keevash–Lim’s four-term integral T1 + T2 + T3 + T4
and certifies zero off-diagonal leakage.
• AST-Audited Pure-Integer Verification & 6-Suite Red-Team:
The script
verify_polydecomp_v2.py passes a static AST gate over 8,173 nodes (0 violations: ban-
ning floats, /, non-constant or negative **/pow, dynamic execution eval/exec/importlib,
and numeric libraries), while tests/test_redteam.py executes live Lean compilation,
exact axiom auditing, 9 synthetic AST forgery injections, bit-for-bit determinism, and
mathematical forgery rejections across all four pillars.
All artifacts are publicly archived under the MIT license at:
https://github.com/lluiseriksson/polynomial-decomposition-reconfig-certificate
s-v2.
2
Self-Contained Algebraic Foundations
To keep the trusted computing base minimal and avoid external library churn, the file
PolyDecompV2.lean defines its own algebraic hierarchy with zero imports beyond Lean 4’s core
prelude:
1. Commutative Rings (CommRing R): A typeclass with zero, one, add, neg, mul, and the
eight commutative-ring axioms, instantiated on both Int and QField.
2


--- Page 3 ---
2. Univariate Polynomials (Poly R := List R): Dense ascending-power lists [a0, a1, . . . , ad]
representing Pd
j=0 ajxj, equipped with Horner evaluation (polyEval), formal derivative
(polyDeriv), coefficient accessor (polyCoeff), coefficient-wise equality (polyEq), and over
Z, exact ℓ1 norm ∥P∥1 = P
j |aj| (polyL1).
3. Exact Rational Field (QField):
Defined as the quotient Quot QRat.eqv of raw
pairs (n, d) ∈Z × N>0 under cross-multiplication n1d2 = n2d1, with lifted operations
+, −, ·, (·)−1, ≤, decidable QRat.eqv, integral-domain cancellation (q_mul_left_cancel),
and nonnegative square order lemmas.
3
Pillar 1: Arbitrary-k Discrete Tomography and Switching
Algebra
Let Dir := Z×Z. A finite weighted grid over a commutative ring R is a list g ∈List(Z×Z×R). For
directions v = (v1, v2) and w = (w1, w2), define the determinant det(v, w) := v1w2 −v2w1 (det2)
and the line coordinate ℓv(x, y) := v2x −v1y (lineCoord), noting that ℓw(v1, v2) = det(v, w).
The directional X-ray of g along v on line c ∈Z is
πv(c; g) :=
X
(x,y,a)∈g
ℓv(x,y)=c
a ∈R.
For any finite list of directions V = [v1, . . . , vk], the k-directional Hajdu–Tijdeman switching
tensor S(V ) (kDirSwitch) is defined recursively by S([]) := [(0, 0, 1)] and
S(v :: V ′) := S(V ′) ++
−shiftv(S(V ′))
,
where shiftv translates (x, y, a) 7→(x + v1, y + v2, a) and negation flips a 7→−a. For a projection
direction w satisfying det(v, w) ≥0 for all v ∈V , the determinant projection polynomial
evaluated at t ∈R is Pw(g)(t) := P
(x,y,a)∈g a tℓw(x,y) (detProjEval).
Theorem 3.1 (Pillar 1: Universal k-Directional Switching, Projection Bridge, and Chain
Invariance). For every commutative ring R, every direction list V = [v1, . . . , vk], every w ∈Z2,
every initial grid A, and every finite chain C = [(p1, c1), . . . , (pT , cT )] of shifted scaled V -switches:
1. (thm01) For every v ∈V and c ∈Z, πv(c; S(V )) = 0.
2. (thm02) As an uncancelled formal switch list in List(Z × Z × R), |S(V )| = 2|V |; if V̸ = [],
P
(x,y,a)∈S(V ) a = 0; over Z, the formal list ℓ1 weight is ∥S(V )∥1 = 2|V |.
3. (thm03) If det(v, w) ≥0 for all v ∈V , then for every t ∈R,
Pw(S(V ))(t) =
Y
v∈V
1 −tdet(v,w).
4. (thm04) Applying C to A preserves πv(c; ·) for all v ∈V and c ∈Z, and over Z adds exact
formal switching weight (PT
r=1 |cr|) 2|V |.
5. (thm05) det(v, w) = −det(w, v), det(v, v) = 0, det(v + sw, w) = det(v, w) for all s ∈Z,
and det(v, w)̸ = 0 implies Z-linear independence: ∀a, b ∈Z, av1 + bw1 = 0 ∧av2 + bw2 =
0 =⇒a = b = 0 (in particular v̸ = (0, 0) and w̸ = (0, 0)).
Theorem 3.1 generalizes v1’s fixed 2- and 3-direction coordinate checks to arbitrary k ≥0
and arbitrary non-unimodular lattice vectors over any commutative ring R. Note that |S(V )| =
∥S(V )∥1 = 2|V | in (2) measures the uncancelled formal switch-list representation; when directions
in V are linearly dependent (for example V = [(1, 0), (0, 1), (1, 1)]), coincident lattice vertices at
(1, 1) cancel in Z2, reducing the coalesced lattice support and ℓ1 norm from 8 to 6, as reported
separately in verification_report.json.
3


--- Page 4 ---
4
Pillar 2: Polynomial Ring Laws, m-Basic Atoms, and Proposi-
tion 3.7 Witnesses
For shift a ∈N and exponent list ds = [d1, . . . , dk], define the m-basic atom Aa,ds(x) :=
xa Qk
i=1(1−xdi) (mBasicAtom) and its quotient Qa,ds(x) := xa Qk
i=1 Sdi(x) (mBasicQuot), where
Sd(x) := Pd−1
j=0 xj (geomSumPoly). For a, b, c ≥1, the Proposition 3.7 witness polynomial in Z[x]
is
Fa,b,c(x) := (1 −xa)(1 −xb) −(1 −x)(1 −xc).
When c = ab, define the convolution count ck(a, b) := |{0 ≤i < a : i ≤k and k −i < b}|
(convCoeff) and the explicit prefix-sum polynomial Qa,b(x) := Pab−2
n=0 qnxn (prop37QuotPoly)
with
qn :=
n
X
k=0
ck(a, b) −1k<ab
.
Theorem 4.1 (Pillar 2: Universal m-Basic Divisibility, Prop. 3.7 Quotient Norm, and Base-t
Non-Vanishing).
1. (thm06) Over any commutative ring R, Horner evaluation (polyEval) is a ring homo-
morphism, formal differentiation (polyDeriv) satisfies the exact Leibniz rule (PQ)′(x) =
P ′(x)Q(x) + P(x)Q′(x), and over Z, ∥P + Q∥1 ≤∥P∥1 + ∥Q∥1 and ∥PQ∥1 ≤∥P∥1∥Q∥1.
2. (thm07) For any a ∈N and ds = [d1, . . . , dk] over any CommRing R, Aa,ds(x) = (1 −
x)kQa,ds(x) for all x ∈R, Qa,ds(1) = Qk
i=1 di, and over Z, ∥Aa,ds∥1 ≤2k.
3. (thm08) For all a, b, c ≥1, Fa,b,c(1) = 0, F ′
a,b,c(1) = 0, F ′′
a,b,c(1) = 2(ab −c) (so F ′′
a,b,c(1) =
0 ⇐⇒c = ab), and for every x ∈Z,
Fa,b,ab(x) = (1 −x)3Qa,b(x).
4. (thm09) For all a, b ≥2, every coefficient of Qa,b is non-negative (qn ≥0), and
2 ∥Qa,b∥1 = 2 Qa,b(1) = ab(a −1)(b −1).
5. (thm10) For every polynomial P = [c0, . . . , cd−1, ℓ] ∈Z[x] of arbitrary degree d ≥0 with
leading coefficient ℓ̸ = 0, |ci| ≤B (0 ≤i < d), and any base t ≥B + 1, we have P(t)̸ = 0.
Moreover, 4m < 4m + 3, 2(4m + 3) = 8m + 6 (∀m ≥1), and 2k < 3k(k −1) (∀k ≥2).
Remark 4.2 (Unbounded Quotient Amplification and Tighter Base Threshold). In Theo-
rem 4.1(4), because every qn ≥0, ∥Qa,b∥1 = Qa,b(1) = 1
2ab(a −1)(b −1), while our pure-integer
verifier confirms ∥Fa,b,ab∥1 = 6 across all 81 pairs (a, b) ∈[2, 10]2, demonstrating exact quartic
norm amplification ∥Qa,b∥1/∥Fa,b,ab∥1 = ab(a −1)(b −1)/12 reaching 4050/6 = 675 at (10, 10)
(Figure 1(a)). In Theorem 4.1(5), the base bound t ≥B + 1 holds for arbitrary degree d and is
strictly 2× tighter than v1’s fixed-degree-3 bound t ≥2B + 2.
5
Pillar 3: Universal Legendre Theory, Moment Vanishing, and
Slice Kernels
For P = [a0, . . . , ad] ∈Q[x] (over QField), define the exact rational integral on [−1, 1] by
I(P) :=
Z 1
−1
P(x) dx :=
X
0≤k≤d
2|k
2
k + 1 ak ∈Q.
4


--- Page 5 ---
Define the Legendre polynomials Ln ∈Q[x] (legPoly) universally via Bonnet’s three-term
recurrence L0(x) = 1, L1(x) = x, and
(n + 2) Ln+2(x) = (2n + 3) x Ln+1(x) −(n + 1) Ln(x)
(n ≥0),
and independently define Murphy’s binomial form [4] (murphyLeg):
LMurphy
n
(x) := 2−n
n
X
i=0
 
n
i
!2
(x −1)i(x + 1)n−i.
Following Keevash–Lim [3, Sec. 1.4], for k ≥2 and 0 ≤ℓ≤k −1, the slice density Sn(u, y) :=
1
n!
Pn
j=1 j[xj]Ln · un−jyj−1 and the four-term symbolic integral R(k)
ℓ(r, s) = (T1 + T2 + T3 +
T4)


a=(r+s)/2, b=(r−s)/2 yield explicit bivariate rational slice kernels, whose first five reflection-
inequivalent representatives (modulo ℓ↔k −1 −ℓ, formalized directly as explicit bivariate
polynomials in Lean and derived symbolically from T1 + T2 + T3 + T4 in Python) are:
R(2)
0 (r, s) = 1
2 −1
2rs,
R(3)
0 (r, s) = 3
16 −1
16r2 −1
4rs −1
16s2 + 3
16r2s2,
R(3)
1 (r, s) = 1
8 + 1
8r2 + 1
8s2 −3
8r2s2,
R(4)
0 (r, s) = 5
96 −1
32(r2 + s2) −3
32rs + 1
32(r3s + rs3) + 3
32r2s2 −5
96r3s3,
R(4)
1 (r, s) = 1
32 + 1
32(r2 + s2) + 1
32rs −3
32(r3s + rs3) −3
32r2s2 + 5
32r3s3.
Theorem 5.1 (Pillar 3: FTC/IBP, Universal Legendre Orthogonality, Moment Vanishing, and
Slice Kernels).
1. (thm11) For all P, Q ∈Q[x], we have I(P ′) = P(1) −P(−1), I(P ′Q + PQ′) = P(1)Q(1) −
P(−1)Q(−1), and the weighted identity I
((1 −x2)P ′)′ Q
 = −I
(1 −x2)P ′Q′.
2. (thm12) For all n ∈N and x ∈Q, Ln satisfies Bonnet’s recurrence, Ln(1) = 1, Ln(−x) =
(−1)nLn(x), and Ln(−1) = (−1)n.
3. (thm13) For all n ∈N, in Q[x] (exact polyEq): L′
n+1 −xL′
n = (n + 1)Ln, xL′
n+1 −L′
n =
(n + 1)Ln+1, and the Sturm–Liouville ODE ((1 −x2)L′
n)′ = −n(n + 1)Ln.
4. (thm14) For all i, j, n ∈N, i̸ = j
=⇒
I(LiLj) = 0, and (2n + 1) I(L2
n) = 2, i.e.,
I(L2
n) =
2
2n+1.
5. (thm15) For every P ∈Q[x]: (a) if I(xkP) = 0 for all k < len(P), then every coefficient
of P vanishes and P(x) = 0 for all x ∈Q; (b) I(P 2) ≥0, with I(P 2) = 0
⇐⇒
∀k, coeff(P, k) = 0.
6. (thm16) For all 0 ≤n ≤5, polyEq holds between LMurphy
n
and Ln. For all r, s ∈Q and
each (k, ℓ) ∈{(2, 0), (3, 0), (3, 1), (4, 0), (4, 1)}, the explicit bivariate slice kernel satisfies
R(k)
ℓ(r, s) = R(k)
ℓ(s, r), R(k)
ℓ(−r, −s) = R(k)
ℓ(r, s), constant marginal
R 1
−1 R(k)
ℓ(r, s) ds = 2
k!,
and exact diagonal Legendre expansion R(k)
ℓ(r, s) = Pk−1
j=0 ck,ℓ,jLj(r)Lj(s) with the rational
coefficients of Table 1.
Proof Architecture of thm13–thm15 (Theorem 5.1(3)–(5)).
In thm13, simultaneous
induction on n differentiates Bonnet’s recurrence and substitutes xL′
n+1 −L′
n = (n + 1)Ln+1 to
obtain L′
n+2 −xL′
n+1 = (n + 2)Ln+1; eliminating L′
n yields (1 −x2)L′
n+1 = (n + 1)(Ln −xLn+1),
whose derivative immediately gives the Sturm–Liouville ODE. Combining the ODE with the
vanishing-boundary IBP of thm11 yields (i(i + 1) −j(j + 1))I(LiLj) = 0, proving universal
5


--- Page 6 ---
Table 1: Exact diagonal Legendre spectral expansion R(k)
ℓ(r, s) = Pk−1
j=0 ck,ℓ,jLj(r)Lj(s) verified
in pure integer arithmetic across all 14 pairs (k, ℓ) for k ∈{2, 3, 4, 5} (zero off-diagonal coefficients
ck,ℓ,i,j = 0 for all i̸ = j). Complementary symmetry ck,k−1−ℓ,j = (−1)jck,ℓ,j and ck,ℓ,0 = 1/k!
hold identically.
k
ℓ
Terms
Diagonal Legendre coefficients (ck,ℓ,0, . . . , ck,ℓ,k−1)
R 1
−1 R(k)
ℓ
ds
RR
R(k)
ℓ
2
0
2
(1/2, −1/2)
1
2
2
1
2
(1/2, 1/2)
1
2
3
0
5
(1/6, −1/4, 1/12)
1/3
2/3
3
1
4
(1/6, 0, −1/6)
1/3
2/3
3
2
5
(1/6, 1/4, 1/12)
1/3
2/3
4
0
8
(1/24, −3/40, 1/24, −1/120)
1/12
1/6
4
1
8
(1/24, −1/40, −1/24, 1/40)
1/12
1/6
4
2
8
(1/24, 1/40, −1/24, −1/40)
1/12
1/6
4
3
8
(1/24, 3/40, 1/24, 1/120)
1/12
1/6
5
0
13
(1/120, −1/60, 1/84, −1/240, 1/1680)
1/60
1/30
5
1
13
(1/120, −1/120, −1/168, 1/120, −1/420)
1/60
1/30
5
2
9
(1/120, 0, −1/84, 0, 1/280)
1/60
1/30
5
3
13
(1/120, 1/120, −1/168, −1/120, −1/420)
1/60
1/30
5
4
13
(1/120, 1/60, 1/84, 1/240, 1/1680)
1/60
1/30
orthogonality in thm14; pairing Bonnet at n and n + 1 gives (2n + 3)I(L2
n+1) = (2n + 1)I(L2
n),
yielding I(L2
n) = 2/(2n + 1). Finally, because the leading coefficient of Ln is non-zero, any
P ∈Q[x] of length m expands uniquely as P = Pm−1
j=0 cjLj (legPoly_basis_expansion),
whence I(P 2) = Pm−1
j=0
2
2j+1c2
j ≥0, giving genuine universal moment vanishing (thm15).
6
Pillar 4: Cyclotomic Factorization, Cross-Polytope Volumes,
and Non-Vacuity
For P ∈R[x] and m ≥1, let P(xm) denote polynomial composition (polyCompPow P m), let
Φm ∈Z[x] (1 ≤m ≤24, cycPolyZ) denote the m-th cyclotomic polynomial, and define the
cross-polytope ℓ1-ball volume sequence V0 = 1, Vn+1 =
2
n+1Vn (crossPolytopeVol).
Theorem 6.1 (Pillar 4: Cyclotomic Identities, Factorization m ≤24, Volumes, and Non-Vacuity).
1. (thm17) Over any commutative ring R, for all p ≥1, k ≥0, and x ∈R (where Sp = Φp
whenever p is prime): (1 −x)Sp(x) = 1 −xp and (1 −xpk)Sp(xpk) = 1 −xpk+1; moreover,
over Z, ∥Sp∥1 = ∥Sp(xpk)∥1 = p.
2. (thm18) Verified strictly inside the Lean kernel (zero native_decide): for every 1 ≤m ≤
24, Q
d|m Φd(x) = xm −1 as trimmed integer polynomials (hence identically at every x ∈Z),
deg Φm = φ(m), and ∥Φ12∥1 = 3, ∥Φ15∥1 = 7, ∥Φ20∥1 = 5, ∥Φ21∥1 = 9, ∥Φ24∥1 = 3.
3. (thm19) Sum-of-squares vanishing holds universally for finite lists over both Q and Z;
the recurrence satisfies n! Vn = 2n for all n ∈N; for every bivariate polynomial B ∈
Q[r][s] and r ∈Q, symbolic s-integration (polyInt11Bivar) evaluates identically to
I(B(r, ·)); and for all five explicit bivariate slice kernels sliceR*_bivar (agreeing with
sliceR*_s for all r ∈Q), the genuine iterated double integral I(polyInt11Bivar R(k)
ℓ) =
R 1
−1
R 1
−1 R(k)
ℓ(r, s) ds
 dr = 4/k!.
4. (thm20) Non-vacuity witness atlas:
for the non-unimodular 3-direction set V3
=
[(1, 0), (0, 1), (2, 1)] and projection w3 = (−1, 1) (det = 1, 1, 3), all X-rays vanish,
6


--- Page 7 ---
Figure 1: Exact certificates across all four pillars of ARR-2026-79HZHAG1VW8AKTS6 v2 generated
directly from verification_report.json (SHA-256: 4322902a2156008f...). (a) Proposi-
tion 3.7 unbounded norm amplification ∥Qa,b∥1/∥Fa,b,ab∥1 = ab(a−1)(b−1)/12 across a, b ∈[2, 10].
(b) Universal Legendre basis L0..L5 with exact L2 norms 2/(2n+1). (c) Purely diagonal Legendre
spectral coefficients ck,ℓ,j of Keevash–Lim slice kernels R(k)
ℓ
(k = 2..5). (d) Cyclotomic ℓ1-norm
sparsity ∥Φm∥1 vs. Euler totient φ(m) for 1 ≤m ≤30.
|S(V3)| = ∥S(V3)∥1 = 8, and Pw3(S(V3))(t) = (1 −t)(1 −t)(1 −t3) for all t ∈Z;
moreover ∥Q2,2∥1 = 2, ∥Q2,3∥1 = 6, ∥Q3,4∥1 = 36, ∥Q4,5∥1 = 120, ∥Q5,6∥1 = 300, and
I(L2
n) = 2/(2n + 1) for n = 0..5.
7
Verification Architecture, Axiom Audit, and Visual Certifi-
cates
Table 2 maps every theorem in this manuscript 1-to-1 to its Lean 4.36.0 identifier and au-
dited kernel axiom footprint from lean/AuditAxioms.lean. Thirteen theorems are purely
constructive ([propext, Quot.sound]) and seven use standard classical choice ([propext,
Classical.choice, Quot.sound]), with zero sorryAx, zero Lean.ofReduceBool, and zero
warnings under -DwarningAsError=true.
In parallel, verify_polydecomp_v2.py passes a self-auditing AST check over 8,173
nodes with 0 violations (strictly banning float, /, non-constant or negative **/pow,
eval/exec/importlib, and non-integer libraries), independently certifying 6 multi-directional
tomography sets (k ∈{2, 3, 4}, reporting both formal list length/ℓ1 and coalesced Z2 lat-
tice support/ℓ1), all 81 Prop. 3.7 witness pairs (a, b) ∈[2, 10]2, 24 base-t non-vanishing
instances at t = B + 1, Bonnet=Murphy and the 11 × 11 = 121 Gram matrix for L0..L10,
7


--- Page 8 ---
Table 2: Exact 1-to-1 correspondence between the 20 theorems in lean/PolyDecompV2.lean
and their audited Lean 4.36.0 kernel axiom footprints (lean/AuditAxioms.lean; 13 construc-
tive [P,Q] = [propext, Quot.sound], 7 standard [P,C,Q] = [propext, Classical.choice,
Quot.sound]; zero sorryAx, zero Lean.ofReduceBool).
#
Lean 4 Identifier (PolyDecompV2.*)
Scope / Mathematical Content
Axioms
01
thm01_kdir_switch_annihilates_all_projections
∀R, V, v ∈V, c : πv(c; S(V )) = 0
[P,Q]
02
thm02_kdir_switch_support_mass_and_l1
Formal list |S(V )| = ∥S(V )∥1 = 2|V |, net mass 0
[P,Q]
03
thm03_det_projection_maps_switch_to_poly_product
Pw(S(V ))(t) = Q
v∈V (1 −tdet(v,w))
[P,C,Q]
04
thm04_reconfiguration_chain_preserves_all_xrays
Finite chain X-ray invariance & weight
[P,Q]
05
thm05_det_shear_and_noncollinearity
Skew-symmetry, shear, Z-linear independence
[P,Q]
06
thm06_poly_ring_eval_deriv_and_l1
Eval hom, Leibniz rule, ℓ1 submult.
[P,Q]
07
thm07_m_basic_atom_divisibility_and_l1
A = (1 −x)kQ, Q(1) = Q di, ∥A∥1 ≤2k
[P,Q]
08
thm08_prop37_universal_witness_cube_divisibility
F ′′(1) = 2(ab −c), Fa,b,ab = (1 −x)3Qa,b
[P,Q]
09
thm09_universal_witness_quotient_positivity_and_l1_norm
Qa,b ≥0, 2∥Qa,b∥1 = ab(a −1)(b −1)
[P,C,Q]
10
thm10_universal_base_t_polynomial_nonvanishing
∀d, t ≥B + 1 ⇒P(t)̸ = 0; counts
[P,Q]
11
thm11_ftc_and_ibp_on_unit_interval
FTC, IBP, and (1 −x2)-weighted IBP on [−1, 1]
[P,Q]
12
thm12_legendre_universal_bonnet_eval_and_parity
Bonnet, Ln(1) = 1, Ln(−x) = (−1)nLn(x)
[P,Q]
13
thm13_legendre_universal_derivative_identities_and_ode
L′
n+1 −xL′
n = (n + 1)Ln, Sturm–Liouville ODE
[P,Q]
14
thm14_legendre_universal_orthogonality_and_l2_norm
I(LiLj) = 0 (i̸ = j), I(L2
n) = 2/(2n + 1)
[P,Q]
15
thm15_moment_vanishing_implies_zero_poly_universal
Universal moment vanishing & L2 definiteness
[P,C,Q]
16
thm16_murphy_matches_bonnet_and_slice_integrals
Murphy=Bonnet (n ≤5), R(k)
ℓ
diag./sym./marg.
[P,C,Q]
17
thm17_cyclotomic_universal_prime_and_prime_power_identities
(1 −xpk)Sp(xpk) = 1 −xpk+1, ℓ1 = p
[P,Q]
18
thm18_cyclotomic_full_factorization_1_to_24
xm −1 = Q
d|m Φd(x), deg = φ(m) (m ≤24)
[P,C,Q]
19
thm19_sum_of_squares_and_cross_polytope_slice_volumes
SoS (Q, Z), n!Vn = 2n, iterated
RR R(k)
ℓ
= 4/k!
[P,C,Q]
20
thm20_nonvacuity_concrete_tomography_and_witness_atlas
Non-unimodular V3, Prop. 3.7 & Ln atlas
[P,C,Q]
all 14 Keevash–Lim slice kernels R(k)
ℓ
for k ∈{2, 3, 4, 5} derived from T1 + T2 + T3 + T4
(Table 1), all 30 cyclotomic factorizations (m ≤30, all heights equal to 1), and cross-polytope
volumes n = 0..12 (deterministic report SHA-256:
4322902a2156008fc34b10011aa74a6e
4da0ad5a2831437417dc34cfa787515e). All six suites of tests/test_redteam.py pass in CI,
including live Lean compilation, 9 synthetic AST forgery rejections, bit-for-bit determinism, and
mathematical forgery rejections for every pillar.
8
Epistemic Scope Boundaries
Precision about scope is essential for credible formalization:
1. What is machine-proved: Every statement in Theorems 3.1–6.1 (Table 2) is verified
universally inside Lean 4.36.0’s kernel with zero Mathlib and zero admitted lemmas, and
cross-checked in pure integer arithmetic (Table 1 and Figure 1).
2. What lies outside our formal scope: We do not formalize the probabilistic random-
walk mixing, Fourier-analytic norm bounds, or full arbitrary-k existence/complexity
theorem of Keevash–Lim [3], nor general discrete-tomography reconfiguration completeness
for arbitrary non-unimodular lattice domains. In Lean, the five reflection-inequivalent
slice kernels in thm16 and thm19 are defined as explicit bivariate polynomials (whose
exact diagonal Legendre expansions, symmetries, constant marginals, and iterated double
integrals are kernel-proved), while their derivation from Keevash–Lim’s four-term symbolic
4D integral T1+T2+T3+T4 across all 14 pairs k ∈{2, 3, 4, 5} is certified by our AST-audited
pure-integer Python integrator; formalizing the 4D integral derivation and an arbitrary-k
symbolic diagonal proof inside Lean remains an explicit open target. Likewise, thm19
certifies n! Vn = 2n from the standard defining slice recurrence V0 = 1, Vn+1 =
2
n+1Vn
rather than Euclidean Lebesgue measure theory.
8


--- Page 9 ---
References
[1] L. Hajdu and R. Tijdeman, Algebraic aspects of discrete tomography, J. Reine Angew. Math.
534 (2001), 119–128.
[2] R. J. Gardner, Geometric Tomography, Cambridge University Press, Cambridge, 1995 (2nd
ed., 2006).
[3] P. Keevash and J. Lim, Polynomial decomposition and discrete tomography reconfiguration,
arXiv:2611.33120 (2026).
[4] R. Murphy, On the inverse method of definite integrals, with physical applications, Trans.
Cambridge Philos. Soc. 4 (1833), 353–408.
9
