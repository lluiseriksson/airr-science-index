# Certified Quasinormal Mode Enclosures and Strong Cosmic Censorship in Charged and Rotating de Sitter Black Holes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-507SV0J4M29APTKE/](https://airr.science/papers/ARR-2026-507SV0J4M29APTKE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-507SV0J4M29APTKE/ARR-2026-507SV0J4M29APTKE-v1.pdf](https://airr.science/papers/ARR-2026-507SV0J4M29APTKE/ARR-2026-507SV0J4M29APTKE-v1.pdf)
- **AIRR Identifier:** `ARR-2026-507SV0J4M29APTKE` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Drew Garman
- **Subjects:** General relativity, Mathematical physics, Formal verification
- **Keywords:** quasinormal modes, Strong Cosmic Censorship, de Sitter black holes, Kerr-Newman-de Sitter, validated numerics, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.05/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026507sv0j4m29aptke.v1](https://n2t.net/ark:/77985/a1arr2026507sv0j4m29aptke.v1)

## How to Cite

> Drew Garman (2026). Certified Quasinormal Mode Enclosures and Strong Cosmic Censorship in Charged and Rotating de Sitter Black Holes. AIRR.SCIENCE, ARR-2026-507SV0J4M29APTKE (v1). https://airr.science/papers/ARR-2026-507SV0J4M29APTKE/

```bibtex
@article{arr_2026_507sv0j4m29aptke,
  author  = {Drew Garman},
  title   = {{Certified Quasinormal Mode Enclosures and Strong Cosmic Censorship in Charged and Rotating de Sitter Black Holes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-507SV0J4M29APTKE (v1)},
  url     = {https://airr.science/papers/ARR-2026-507SV0J4M29APTKE/},
}
```

## Abstract

We present a self-contained framework of certified spectral enclosures for linear quasinormal modes (QNMs) and Strong Cosmic Censorship (SCC) across charged and rotating four-dimensional de Sitter black holes: Reissner-Nordstr\"om-de Sitter (RNdS), Kerr-Newman-de Sitter (KNdS), and rotating Kerr-de Sitter (KdS). The verification obeys an explicit two-layer trust boundary: (i) all Frobenius and ordinary Taylor-chart shooting, Neumann-tail bounds, dual-number frequency derivatives, interior Cauchy-horizon Wronskians, and nested Rouche contour margins execute in zero-float, outward-rounded 2^-120 integer-dyadic arithmetic (python3 -I -S, AST-gated in the coupled studies), while (ii) five Lean 4.33.1 modules (55 public theorems, 550 LOC, 0 sorry, 0 native_decide, standard kernel axioms only) formally certify the Neumann-tail induction, quartic horizon factorizations, Kodama-Ishibashi root identities, 1/2 threshold equivalences, and interval-ordering inequalities. Five main results are established: (1) on a closed two-parameter RNdS rectangle, a certified l=1 neutral scalar mode bounds the exterior spectral gap ratio by _gap < 0.3321049 < 1/3 across 178 charts while the photon-sphere ratio exceeds 1/2; (2) on a closed KNdS parameter box, a transmitted axisymmetric scalar dipole crosses _1 = 1/2 uniquely and transversely at a_* in (453/2048, 455/2048), localized on a refined fiber to 14880698 < 2^26 a_* < 14880699; (3) at l=2 on near-extremal RNdS, coupled Kodama-Ishibashi axial gravito-electromagnetic modes (_+, _-) and the neutral scalar S satisfy the strict transmitted hierarchy 1/2 < _S < __+ < __- with __+ - _S >= 0.470483; (4) across three RNdS charge slices (r_- in \3/4, 13/16, 57/64\), 36 transmitted modes (primary brackets for l in \2,3,4\ plus an l=2 higher-damping window) exhibit an explicit Slice B SCC window _S < 1/2 < __+ < __-, an l=2 higher-window inversion __+ < _S < __-, strict three-slice ordering _A < _B < _C, and a 10^-5 cross-l proximity ladder; and (5) on slow-rotation near-Nariai KdS boxes, nested Rouche isolation certifies 16 coupled spin-weight modes (s in \0,1,2\, l in \1,2\, m=1) with uniform Zeeman split Re(_+ - _-) in [4194047, 4196609]/2^48, a strict real-frequency hierarchy, and an independent algebraic verification and verifier regression check of the printed sign erratum in Eq. (3.1) of Suzuki-Takasugi-Umetsu (1998) first noted by Motohashi and Noda (2021).

## Full Text

Certiﬁed Quasinormal Mode Enclosures and Strong Cosmic
Censorship
in Charged and Rotating de Sitter Black Holes
Drew Garman
BeaconLight Research, Phoenix, AZ
dru@drewgarman.dev
December 2026∗
Abstract
We present a self-contained framework of certiﬁed spectral enclosures for linear quasinor-
mal modes (QNMs) and Strong Cosmic Censorship (SCC) across charged and rotating four-
dimensional de Sitter black holes: Reissner–Nordström–de Sitter (RNdS), Kerr–Newman–de
Sitter (KNdS), and rotating Kerr–de Sitter (KdS). The veriﬁcation obeys an explicit two-layer
trust boundary: (i) all Frobenius and ordinary Taylor-chart shooting, Neumann-tail bounds,
dual-number frequency derivatives, interior Cauchy-horizon Wronskians, and nested Rouché con-
tour margins execute in zero-ﬂoat, outward-rounded 2−120 integer-dyadic arithmetic (python3
-I -S, AST-gated in the coupled studies), while (ii) ﬁve Lean 4.33.1 modules (55 public theo-
rems, 550 LOC, 0 sorry, 0 native_decide, standard kernel axioms only) formally certify the
Neumann-tail induction, quartic horizon factorizations, Kodama–Ishibashi root identities, β ≶
1/2 threshold equivalences, and interval-ordering inequalities. Five main results are established:
(1) on a closed two-parameter RNdS rectangle, a certiﬁed ℓ = 1 neutral scalar mode bounds the
exterior spectral gap ratio by βgap < 0.3321049 < 1/3 across 178 charts while the photon-sphere
ratio exceeds 1/2; (2) on a closed KNdS parameter box, a transmitted axisymmetric scalar
dipole crosses β1 = 1/2 uniquely and transversely at a∗ ∈ (453/2048, 455/2048), localized on a
reﬁned ﬁber to 14880698 < 226a∗ < 14880699; (3) at ℓ = 2 on near-extremal RNdS, coupled
Kodama–Ishibashi axial gravito-electromagnetic modes (Φ+, Φ−) and the neutral scalar S satisfy
the strict transmitted hierarchy 1/2 < βS < βΦ+ < βΦ− with βΦ+ − βS ≥ 0.470483; (4) across
three RNdS charge slices (r− ∈ {3/4, 13/16, 57/64}), 36 transmitted modes (primary brackets
for ℓ ∈ {2, 3, 4} plus an ℓ = 2 higher-damping window) exhibit an explicit Slice B SCC window
βS < 1/2 < βΦ+ < βΦ− , an ℓ = 2 higher-window inversion βΦ+ < βS < βΦ− , strict three-slice or-
dering βA < βB < βC , and a 10−5 cross-ℓ proximity ladder; and (5) on slow-rotation near-Nariai
KdS boxes, nested Rouché isolation certiﬁes 16 coupled spin-weight modes (s ∈ {0, ±1, ±2},
ℓ ∈ {1, 2}, m = ±1) with uniform Zeeman split Re(ω+ − ω−) ∈ [4194047, 4196609]/248, a
strict real-frequency hierarchy, and an independent algebraic veriﬁcation and veriﬁer regression
check of the printed sign erratum in Eq. (3.1) of Suzuki–Takasugi–Umetsu (1998) ﬁrst noted by
Motohashi and Noda (2021).
1 Introduction, Physical Context, and Trust Boundary
Penrose’s Strong Cosmic Censorship (SCC) conjecture [1] asserts that for generic asymptotically
ﬂat or cosmological initial data, the maximal Cauchy development of Einstein’s equations is inex-
tendible beyond its Cauchy horizon as a suitably regular spacetime. In Christodoulou’s modern H 1 loc
formulation [2], failure of extendibility as a weak solution with locally square-integrable Christoﬀel
1

symbols corresponds, for linear perturbation ﬁelds arising from smooth initial data on subextremal
de Sitter black holes, to blow-up of the local H 1 energy at the Cauchy horizon (for rough initial
data, inextendibility can already be restored at the linear level [4]). The geometric and PDE back-
drop separates distinct regularity problems: Dafermos and Luk [3] establish C0 stability of the Kerr
Cauchy horizon from suitable interior data; Hintz and Vasy [11] prove global nonlinear stability of
slowly rotating Kerr–de Sitter exteriors; and Luk and Oh [12] establish nonlinear C2 inextendibil-
ity in spherical symmetry for two-ended asymptotically ﬂat Einstein–Maxwell-scalar data (where
inverse-polynomial tails rather than exponential de Sitter decay govern the interior). For linear
waves from smooth initial data near cosmological Cauchy horizons [10], interior H 1 loc regularity is
governed by the dimensionless spectral gap ratio of the chosen linear sector,
βgap := αgap κ− , αgap := inf ω∈Q\{0} (− Im ω), (1)
where κ− is the Cauchy-horizon surface gravity and Q \ {0} denotes the nonzero quasinormal mode
(QNM) spectrum of that sector.
For an individual purely damped axisymmetric mode ϕ(t, r, θ) = e−stR(r)Y (θ) (ω = −is, s > 0)
with per-mode regularity ratio βω := − Im ω/κ− = s/κ−, put x := r − r− > 0 and introduce
outgoing regular coordinates uout := t − r∗ at the right future Cauchy horizon, where dr∗/dr =
Ξ(r2 + a2)/∆r (with Ξ = 1, a = 0 on RNdS) yields r∗ = −(2κ−)−1 log x + O(1). At ﬁxed uout,
the time factor contributes e−st = e−suout xs/(2κ−)(1 + O(x)). Pairing this with the two radial
Frobenius branches at r− (exponents −s/(2κ−) and +s/(2κ−)) produces a smooth full-ﬁeld branch
e−suout (1 + O(x)) and a singular full-ﬁeld branch e−suout xβω (1 + O(x)). Accordingly, we deﬁne the
interior Cauchy-horizon transmission Wronskian J (s) as the Wronskian determinant pairing the
event-horizon solution continued inward with the smooth inner-horizon Frobenius branch (exponent
−s/(2κ−), normalized with leading coeﬃcient 1). Whenever J (s) ⁄= 0, the mode carries a nonzero
transmission amplitude onto the singular branch xβω , whose transverse derivative scales as xβω −1
and satisﬁes
∫ δ
0 x2βω −2 dx = ∞ if and only if βω ≤ 1/2 (including logarithmic divergence at βω =
1/2). The same mode-level scaling applies to the axial master ﬁelds Φ± in Section 3, with weak
gravito-electromagnetic metric/Maxwell reconstruction governed by [6].
Numerical studies by Cardoso, Costa, Destounis, Hintz, and Jansen [5], Dias, Reall, and San-
tos [6, 7], Dias, Eperon, Reall, and Santos [8], and Davey, Dias, and Sola Gil [9] mapped out a
rich landscape of photon-sphere, de Sitter, and near-extremal QNM families across RNdS, KdS,
and KNdS spacetimes, revealing that for smooth initial data charged de Sitter black holes can
violate the H 1 loc linear scalar SCC threshold (βgap > 1/2) near extremality, whereas coupled gravito-
electromagnetic perturbations [6], charged scalars [7], and rotation [8, 9] shift the regularity hierar-
chy substantially. Because these transitions occur in near-extremal regimes where r+ − r− or rc − r+
is small and multiple Frobenius branches interact near βω = 1/2, ﬂoating-point shooting alone can-
not exclude spurious numerical roots, hidden Frobenius resonances (s/κj ∈ Z), or vanishing interior
transmission.
This paper consolidates ﬁve self-contained, exact-arithmetic spectral enclosures across RNdS,
KNdS, and KdS black holes (Studies 1–5 in Table 1) into a uniﬁed analytical and computational
treatment. Every master ODE, Frobenius recurrence, Neumann remainder estimate, angular and
radial Schur contraction, Rouché count, and algebraic identity is presented explicitly below.
Uniﬁed notation. Throughout the paper, horizon radii are strictly ordered as 0 < r− < r+ < rc
(inner Cauchy, event, and cosmological horizons), with fourth negative quartic root r4 = −(r− +
r+ + rc). The symbol a ≥ 0 denotes the Kerr or Kerr–Newman spin parameter exclusively (never a
horizon radius; shifted inner-horizon coordinates are denoted b). We write h := Λ/3 > 0, α := ha2,
2

and Ξ := 1 + α. Surface gravities are κj > 0 (j ∈ {−, +, c}). We reserve βgap := αgap/κ− for
the linear sector spectral gap ratio and βω := − Im ω/κ− (specialized to β1, βS , βΦ± for individual
purely damped modes ω = −is, s > 0) for modal regularity ratios. Exterior matching determinants
are denoted D(s) and interior Cauchy-horizon transmission Wronskians J (s). In rotating KdS
(Section 5), ϵ := (rc − r+)/2 > 0 parameterizes the near-Nariai separation and v := (Ξ/ϵ)[(1 +
a2)ω − am] denotes the scaled Nariai frequency.
Explicit two-layer trust boundary. To keep the veriﬁcation architecture completely trans-
parent to referees, we separate all machine-checked claims into two distinct layers summarized in
Table 1:
• Layer 1 (Zero-ﬂoat 2−120 dyadic ODE and spectral engine): Standalone Python 3
standard-library veriﬁers executed in isolated mode (python3 -I -S, with an AST self-gate
forbidding ﬂoat/complex literals, true division, and float/complex/sqrt references in
Study 3, and additionally forbidding negative exponents and numeric library imports in
Studies 4–5). They perform directed outward-rounded integer-dyadic interval arithmetic
on a 2−120 grid to certify Frobenius and ordinary Taylor-chart shooting, Neumann-tail
bounds, dual-number frequency derivatives, Cauchy-horizon Wronskians J , Temple and
Hellmann–Feynman angular bounds, and nested Schur/Rouché contour margins. Studies 2–5
also provide –alt replays (varying series order, box, or matching point) and –mutate
negative-control suites (see Table 7; Study 1 runs its default certiﬁcate without CLI ﬂags).
• Layer 2 (Lean 4.33.1 kernel): Five standalone Lean 4.33.1 modules totaling 55 public
theorems (550 LOC) compiled with 0 sorry, 0 native_decide, and standard axioms only
(propext, Classical.choice, Quot.sound). They formalize the abstract norm-recurrence
induction and omitted-tail sum (NeumannTail.lean), exact quartic horizon factorizations and
inner-slope cofactor positivity, Kodama–Ishibashi coupling-root identities, β ≶ 1/2 threshold
equivalences, limiting Nariai discriminant symmetry, and kernel-checked ordering, Zeeman-
split, and margin theorems on the transcribed integer enclosures.
Analytic continuation across ordinary points, the implicit function theorem, complex-analytic mon-
odromy, Rouché’s theorem, and membership of the physical modes in the transcribed integer en-
closures are paper-level or Layer 1 steps; they are not formalized inside Lean. Physically, every
theorem certiﬁes explicit modes in bounded parameter boxes and makes no claim regarding global
all-mode spectral gaps, generic initial-data excitation, or nonlinear stability.
2 Uniﬁed Exact-Dyadic Analytic Engine
All ﬁve studies rest on two rigorous analytic engines implemented in exact integer-dyadic arithmetic:
(A) Fuchsian Frobenius and ordinary Taylor-chart continuation with a geometric Neumann-tail
remainder bound (Studies 1–4), and (B) triangular-pivot weighted-ℓ1 Schur contraction with nested
inner/outer Rouché counting (Study 5).
2.1 Outward-Rounded 2−120 Dyadic Arithmetic and Dual Jets
Fix the dyadic precision P = 2120. Every real quantity is enclosed in an interval [nlo, nhi]/P
with exact Python arbitrary-precision integers nlo ≤ nhi. Addition and subtraction are exact.
Multiplication forms the four exact integer products of the endpoints and divides by P using ﬂoor
division for the lower endpoint and ceiling division for the upper endpoint. Division encloses the
3

Table 1: Overview of the ﬁve consolidated studies (Studies 1–5) and the explicit two-layer trust
boundary (Layer 1: zero-ﬂoat 2−120 dyadic python3 -I -S veriﬁer; Layer 2: Lean 4.33.1 kernel, 0
sorry, 0 native_decide).
Study /
Spacetime
Layer 1 (2−120 dyadic engine) Layer 2 (Lean 4.33.1 kernel) Lean Size Archive
1. RNdS scalar
ℓ = 1 (Sec. 3.2)
178 charts (N = 18), D(s)
sign change (existence),
βgap < 0.3321049 < 1/3,
photon sphere > 1/2
Neumann-tail budget,
abstract recurrence decay,
omitted-tail sum
(NeumannTail.lean)
3 thms
(95 LOC)
[21]
2. KNdS
β1 = 1/2 dipole
(Sec. 4)
Temple/HF angular bounds,
178 ext. + 70 int. charts,
unique a∗ (2−26), J ⁄= 0
Carter quartic factorization,
inner-slope cofactor
positivity, β ≶ 1/2 bridge,
slab margins
7 thms
(56 LOC)
[22]
3. RNdS ℓ = 2
spin-s (Sec. 3.3)
u = 1/r Frobenius charts,
S, Φ+, Φ− isolation, J ⁄= 0,
12/12 mutants
Horizon/d(u) factorizations,
KI Vieta/monotonicity,
strict margins
14 thms
(137 LOC)
[23]
4. RNdS
36-mode Φ±
(Sec. 3.4)
36 modes across 3 slices,
Slice B window,
higher-window inversion, 10−5
ladder, 26/26 mutants
Quartic/q± identities,
uncharged limit, 5
kernel-checked table
theorems
11 thms
(112 LOC)
[25]
5. KdS 16-mode
spin-s (Sec. 5)
Triangular-pivot Schur +
nested Rouché
(s ∈ {0, ±1, ±2}), STU check,
16/16 mutants
Limiting Nariai
discriminants and ±s
symmetry, Zeeman sign,
main/Alt ordering
20 thms
(150 LOC)
[24]
reciprocal of any interval bounded away from zero before multiplying. Rational inputs are rounded
outward once on entry.
To certify monotonicity of matching determinants (∂sD ⁄= 0) and transverse threshold crossings
(dF/da > 0) without ﬁnite diﬀerences, the engine propagates ﬁrst-order dual intervals (jets) x + ε ˙x
(ε2 = 0), where ˙x = 2−16∂x for a chosen directional derivative, equipped with the submultiplicative
norm ‖x + ε ˙x‖ := |x| + | ˙x|.
2.2 Fuchsian First-Order Reduction and Neumann-Tail Bound
Each radial equation in Sections 3 and 4 takes the polynomial ﬁrst-order form P (r) ∂rY = ~A(r)Y
(or its inverse-radius counterpart d(u) ∂uY = ~B(u)Y ) with tr ~A = 0. On a local chart r = c + ∆z
(z ∈ [0, 1]), rescaling the second component by 1/c yields P ∂z Y = A(z)Y .
• At a regular singular horizon c ∈ {r−, r+, rc} (where P (c) = 0, P ′(c) ⁄= 0), deﬁne H(z) :=
(P (c + ∆z)/z)/(∆P ′(c)) and B(z) := A(z)/(∆P ′(c)).
• At an ordinary point c (where P (c) ⁄= 0), deﬁne H(z) := P (c + ∆z)/P (c) and B(z) :=
zA(z)/P (c).
In both cases H(0) = 1 and the system reads zH(z) ∂z Y = B(z)Y . Expanding Y (z) = ze ∑ n≥0 vnzn
(with Frobenius exponent e = −s/(2κj ) and v0 = (1, eP ′(c)/c)T at a horizon, or e = 0 with both
standard basis vectors at an ordinary point) and letting k ≥ max(deg H, deg B) gives the exact
recurrence
(
(n + e)I − B0
)
vn =
min(k,n)∑
j=1
[
Bj − (n − j + e)Hj I
]
vn−j (n ≥ 1), (2)
4

where H(z) = ∑k j=0 Hj zj and B(z) = ∑k j=0 Bj zj .
Lemma 2.1 (Neumann-tail geometric remainder bound). Equip R2 (or its ﬁrst-order dual-jet
extension) with the ℓ∞ vector norm and induced operator norm ‖ · ‖. Deﬁne S := ∑k j=1 2j ‖Hj ‖ and
T := ∑k j=1 2j ‖Bj ‖. Suppose 1 ≤ k ≤ N , S < 1, N + 1 > ‖e‖ + ‖B0‖, and
(N + 1)(1 − S) ≥ ‖e‖(1 + S) + ‖B0‖ + T. (3)
With C := maxN −k<i≤N 2i‖vi‖, every coeﬃcient for n > N satisﬁes ‖vn‖ ≤ C2−n, the series∑
n≥0 vnzn converges analytically on |z| < 2, and the omitted tail at z = 1 obeys
‖‖‖‖‖ ∑ n>N vn ‖‖‖‖‖ ≤ C2−N . (4)
Proof. For any n > N , write (n + e)I − B0 = n
(
I − (B0 − eI)/n
)
. Since ‖B0 − eI‖ ≤ ‖B0‖ + ‖e‖ <
N + 1 ≤ n, the Neumann series yields ‖((n + e)I − B0)−1‖ ≤ (n − ‖e‖ − ‖B0‖)−1. Because 1 − S > 0
and n ≥ N + 1, inequality (3) implies (n + ‖e‖)S + T ≤ n − ‖e‖ − ‖B0‖. Proceed by strong induction
on n > N . For every 1 ≤ j ≤ k, the index n − j either lies in the seed window (N − k, N ] or satisﬁes
N < n − j < n, so ‖vn−j ‖ ≤ C2−(n−j). Since |n − j + e| ≤ n + ‖e‖, applying the triangle inequality
to (2) gives
‖vn‖ ≤ 1 n − ‖e‖ − ‖B0‖ k∑ j=1 ( ‖Bj ‖ + (n + ‖e‖)‖Hj ‖ ) C2−(n−j) = C2−n (n + ‖e‖)S + T n − ‖e‖ − ‖B0‖ ≤ C2−n.
Summing ∑ n>N C2−n = C2−N establishes (4) and uniform convergence on compact subsets of
|z| < 2, justifying evaluation at z = 1.
Remark 2.2 (Lean 4 interface boundary for Lemma 2.1). The abstract Banach-space induction
and tail summation of Lemma 2.1 are formalized in Lean 4.33.1 in NeumannTail.lean via three
theorems: chart_budget (proving 0 < n − E − B and (n + E)S + T ≤ n − E − B for n ≥ m
from the seed inequality at m), coefficient_decay (over any [NormedAddCommGroup V], taking
the norm recurrence D(n)‖vn‖ ≤ ∑k j=1 A(n, j)‖vn−j ‖ and weighted budget ∑k j=1 A(n, j)2j ≤ D(n)
as explicit hypotheses and proving ‖vn‖ ≤ C2−n for all n > N − k), and omitted_tail (under
[CompleteSpace V], proving summability and ‖ ∑ i≥0 vN +1+i‖ ≤ C2−N ). The matrix-inverse Neu-
mann estimate ‖((n + e)I − B0)−1‖ ≤ (n − ‖e‖ − ‖B0‖)−1 and the derivation of the norm recurrence
from the physical ODE coeﬃcients are paper-level steps. For ordinary charts written directly in
Studies 3 and 4 as
(
1 +
d1∑
j=1
˜dj tj
)
Y ′(t) = ( d2∑
j=0
˜Bj tj
)
Y (t),
the coeﬃcient recurrence mvm = ∑d2 j=0 ˜Bj vm−1−j − ∑d1 j=1(m − j) ˜dj vm−j has maximum lag
max(d1, d2 + 1); taking seed-window width ku := max(d1 + 1, d2 + 1) ≥ max(d1, d2 + 1) (so
N − ku < i ≤ N , matching ku = max(len(bl), len(dt)) in the Studies 3–4 veriﬁers), the
same induction with du = ∑d1 j=1 2j ‖ ˜dj ‖ < 1 and (N + 1)(1 − du) ≥ 2 ∑d2 j=0 2j ‖ ˜Bj ‖ bounds the
omitted tail at t = 1 by maxN −ku<i≤N ‖vi‖/2N −i (rounded upward on the 2−120 dyadic grid as
2−120 maxN −ku<i≤N ⌈2120‖vi‖/2N −i⌉).
5

Chart chaining and Wronskian invariance. Between adjacent charts centered at c and c + ∆,
the step |∆| is chosen as a dyadic fraction at most 1/12 (or 1/14, 1/16 in alternative replays) of
the distance to the nearest singular root. In the r-chart studies (Studies 1 and 2), the state vector
is Y = (R, P R′/c)T and the second component is multiplied by c/(c + ∆) at each chart boundary
to reset the reference radius. In a ﬁxed basis, tr ~A = 0 implies by Abel’s identity that the physical
Wronskian Wphys := P (R1R′ 2 − R2R′ 1) is strictly independent of the exterior matching radius r∗.
In the rescaled chart basis, D(s) := det(Y+, Yc) = Wphys/r∗; changing the matching radius from r∗
to r′ ∗ therefore multiplies D(s) by the strictly positive factor r∗/r′ ∗. Zeros and signs are invariant
under this rescaling, while numerical comparison across distinct matching points multiplies D(s)
by r∗ (equivalently, Studies 3 and 4 use the unscaled u = 1/r momentum W± = d(u) ∂uΦ±, where
D(s) = det(Y+, Yc) itself is strictly independent of the matching coordinate ξ∗ ∈ (0, 1)). Whenever
the indicial exponent diﬀerence s/κj is strictly enclosed away from Z, the Frobenius solutions
depend real-analytically on s and the metric parameters.
2.3 Triangular-Pivot Schur Contraction and Nested Rouché Isolation
For rotating KdS perturbations (Section 5), stripping the regular singular pole and horizon factors
produces polynomial chart operators Ly = Ay′′ + By′ + Cy on the weighted-ℓ1 Hardy algebra
Xρ = {y(x) = ∑ n≥0 cnxn : ‖y‖ρ := ∑ n≥0 |cn|ρn < ∞}, which is a Banach algebra under pointwise
multiplication (‖f g‖ρ ≤ ‖f ‖ρ‖g‖ρ). Because the nearest singularities of the chart coeﬃcients (zeros
of D(x) = 1 + αx2 and G(˜x)) lie at |x| ≳ 220, far outside the chosen Hardy radii ρang = 4 and
ρrad = 8, any solution analytic at both regular singular endpoints x = ±1 continues analytically
across the simply connected disk |x| < Rsing (Rsing > ρ) by standard Fuchsian monodromy and
hence belongs to Xρ; conversely, any y ∈ ker L ⊂ Xρ is analytic on |x| < ρ (containing [−1, 1]) and
therefore regular at both endpoints. Thus kerXρ L coincides exactly with the space of solutions
regular at both x = ±1.
Write L = Lb + Lp, where the base operator Lby = (1 − x2)y′′ + (β0 + γ0x)y′ + Cby is upper-
triangular in the monomial basis with only degree-lowering oﬀ-diagonal terms n(n − 1)xn−2 and
β0nxn−1, while Lp is a small parameter perturbation. Both the angular and radial problems ﬁt this
template with distinct base diagonals and pivots:
• Angular base operator (α = ξ = 0, λ = λ0): with p = |m + s|/2, q = |m − s|/2, M0 =
max(|m|, |s|), Jacobi pivot k = ℓ − M0 ∈ {0, 1}, β0 = βang = −2(p − q), γ0 = −2(p + q + 1),
and Cb = k(k + 2M0 + 1), the diagonal is dang n = −(n − k)(n + k + 2M0 + 1), with exact lower
bound dlow(n) := |n − k|(n + k + 2M0 + 1) for n ⁄= k.
• Radial base operator (α = ϵ = 0, v = v0c): with pivot k = 0, β0 = βrad = −2s, γ0 = −2+2iv0c,
and Cb = 0, the diagonal is drad n = −n(n + 1) + 2iv0cn. Because Im(v0c) = −1/2, we have
Re(drad n ) = −n2, yielding the uniform lower bound |drad n | ≥ n2 ≥ dlow(n) := n2 − f0 for
n ≥ 1, where f0 := |Fs,ℓ(v0c)| < 2−90 is the Nariai root residual retained as a conservative
denominator margin in the veriﬁer. Setting Cb = 0 places the entire zeroth-order radial
coeﬃcient Crad = Fs,ℓ(v) + cdev,1 + n2/G into Lp, matching the veriﬁer’s exact Hardy-norm
bound dc = ‖cdev,1‖ρ +‖n2‖ρ/(1−kG)+|Fs,ℓ(v)| (while Q(Fs,ℓ(v)·1) = 0 removes the constant
Fs,ℓ(v) from π0).
Let P project onto the pivot coordinate xk and Q = I − P . Setting T := diag(1/dn)n⁄=k and
R := (QLT − I)|QXρ , the induced ℓ1 ρ operator norm satisﬁes ‖R‖QXρ ≤ q := qb + qp, where for any
norm triple (cA, cB , cC ) we bound supn⁄=k[cAn(n − 1)/ρ2 + cB n/ρ + cC ]/dlow(n) column-by-column
6

exactly for n ≤ 64 and analytically for n ≥ 65 via the elementary tail bounds
( n(n − 1)
dlow(n) , n dlow(n) , 1 dlow(n) ) ≤



( 65
65−k , 1 65−k , 1 65(65−k) ) (angular),
( 1
1−f0 , 1 65(1−f0) , 1 652(1−f0) ) (radial).
When q < 1, I + R is invertible on QXρ with ‖(I + R)−1‖ ≤ (1 − q)−1. Normalizing ck = 1, the
kernel condition Ly = 0 is equivalent to the scalar Schur complement equation
sSchur := [Lxk]k − P LT (I + R)−1QLxk = 0. (5)
Crucially, because Lb only lowers polynomial degree, its O(1) entries on degrees n < k cannot feed
back into the pivot row k; only the high-degree tail z>k of z := (I + R)−1QLxk contributes through
Lb, with coupling constant
bφ := max
( |β0|(k + 1)
ρ dlow(k + 1) , (k + 2)(k + 1) ρ2 dlow(k + 2) ) . (6)
Because ‖xk‖ρ = ρk, normalize the defect vector and perturbation source by ρ−k: set ˜z := ρ−kz
(with high-degree projection ˜z>k := ρ−kz>k), bn := ρ−k‖QLbxk‖ρ = k(k−1)/ρ2 +|β0|k/ρ, and πk :=
ρ−k‖QLpxk‖ρ (bounded in the veriﬁer by dak(k−1)/ρ2 +dbk/ρ+πc, where πc bounds ‖Cp −Cp(0)‖ρ).
Splitting (I + R)−1QLxk = (I + R)−1QLpxk + (I + Rb)−1QLbxk − (I + R)−1Rp(I + Rb)−1QLbxk
eliminates the degree-< k base term from ˜z>k and yields ‖˜z>k‖ρ ≤ πk/(1−q) +qpbn/((1−q)(1−qb))
and ‖˜z‖ρ ≤ (bn + πk)/(1 − q). Since |[LbT z]k| ≤ bφρ−k‖z>k‖ρ = bφ‖˜z>k‖ρ and |[LpT z]k| =
ρ−k‖P LpT z‖ρ ≤ qpρ−k‖z‖ρ = qp‖˜z‖ρ, we obtain the sharp remainder bound |sSchur − [Lxk]k| ≤
εs := bφ‖˜z>k‖ρ + qp‖˜z‖ρ (whereas the naive bound qη/(1 − q) fails for k ≥ 1).
Lemma 2.3 (Nested inner/outer Rouché isolation). Suppose on a closed parameter box that
sang(λ, v) and srad(v, λ) are jointly holomorphic on an open neighborhood of the closed product
disk {|v − v0c| ≤ H} × {|λ − λ0| ≤ L}, and satisfy:
1. (Inner angular count) For every v with |v − v0c| ≤ H and every λ on the circle |λ − λ0| = L,
|sang(λ, v) − (λ − λ0)| < L.
2. (Outer radial count) Substituting any λ with |λ − λ0| ≤ L into the radial Schur complement,
for every v on the circle |v − v0c| = H, |srad(v, λ) − Fs,ℓ(v)| < min|v−v0c|=H |Fs,ℓ(v)|, where
Fs,ℓ(v) = v2 + iv − cs,ℓ has a unique simple zero v0(s, ℓ) inside |v − v0c| < H.
Then there exists a unique simple holomorphic angular branch λ(v) in |λ−λ0| < L for all |v −v0c| ≤
H, and a unique simple coupled resonance (λ(v∗), v∗) in the product disk.
Proof. In our application, the chart operators depend polynomially on (λ, v) and satisfy the strict
contraction q < 1 uniformly on the closed product disk, hence on an open neighborhood by Neu-
mann series, so sang and srad are jointly holomorphic there. For each ﬁxed v with |v − v0c| ≤ H,
λ ↦→ λ − λ0 has a unique simple zero at λ0 with modulus L on the boundary circle, so Rouché’s
theorem gives a unique simple zero λ(v) of sang(·, v) inside |λ−λ0| < L. Because ∂λsang(λ(v), v) ⁄= 0
and sang is jointly holomorphic, the holomorphic implicit function theorem ensures that v ↦→ λ(v)
is holomorphic on an open neighborhood of |v − v0c| ≤ H. Composing v ↦→ srad(v, λ(v)) there-
fore yields a holomorphic function on |v − v0c| ≤ H satisfying the second Rouché inequality on
|v − v0c| = H, hence possessing a unique simple zero v∗ inside the disk.
7

3 Static Charged de Sitter Black Holes (RNdS)
3.1 Background Geometry and Master Equations
Consider the static four-dimensional Reissner–Nordström–de Sitter metric
g = −f (r) dt2 + f (r)−1 dr2 + r2 dΩ2, f (r) = 1 − 2M r + Q2 r2 − hr2 = ∆(r) r2 , (7)
with h = Λ/3 > 0. For three simple positive horizons 0 < r− < r+ < rc, the absence of a cubic
term in ∆(r) = −hr4 +r2 −2M r +Q2 forces the fourth root to be r4 = −Σ, where Σ := r− +r+ +rc.
Writing P2 := r−r+ + r+rc + r−rc and P3 := r−r+rc, the exact factorization
∆(r) = −h(r − r−)(r − r+)(r − rc)(r + Σ) (8)
uniquely determines the physical parameters and surface gravities:
h = 1 Σ2 − P2 , M = h 2 (ΣP2 − P3), Q2 = hP3Σ, κj = |∆′(rj )| 2r2 j (j ∈ {−, +, c}). (9)
For purely damped perturbations with time dependence e−st (s > 0, ω = −is), the neutral
massless scalar ﬁeld □gϕ = 0 separates into
d
dr
(
∆(r) dϕ dr ) = ( ℓ(ℓ + 1) + s2r4 ∆(r) ) ϕ. (10)
For coupled linear gravitational and electromagnetic perturbations of angular degree ℓ ≥ 2, the axial
(and isospectral polar) sectors decouple via the Chandrasekhar–Mellor–Moss–Kodama–Ishibashi
transformation [14, 15, 16, 6] into two master ﬁelds Φ+, Φ− obeying
(
f (r) d dr )2 Φ± = ( s2 + V±(r) ) Φ±, V±(r) = f (r) r2 [ ℓ(ℓ + 1) − q± r + 4Q2 r2 ] , (11)
where µ2 := (ℓ − 1)(ℓ + 2) and q± are the two real roots of
PKI(q) := q2 − 6M q − 4µ2Q2 = 0, q± = 3M ∓
√
9M 2 + 4µ2Q2. (12)
Here Φ+ carries the smaller root q+ < 0 (reducing to the electromagnetic potential q = 0 as
Q → 0) and Φ− carries the larger root q− > 0 (reducing to the Regge–Wheeler gravitational
potential q = 6M as Q → 0). To avoid ﬂoating-point square roots, strict monotonicity of PKI(q)
on (−∞, 3M ] and [3M, ∞) isolates each root inside an exact dyadic bracket by opposite endpoint
signs. To eliminate the 1/r4 potential term, set u = 1/r and
d(u) := −u2f (1/u) = −Q2(u − uc)(u − u+)(u − u−)(u − u4), (13)
where uj = 1/rj and u4 = −1/Σ. Then f ∂r = d(u) ∂u and V±(1/u) = −d(u) g±(u) with g±(u) =
ℓ(ℓ + 1) − q±u + 4Q2u2, converting (11) into the exact polynomial Fuchsian system
d(u) ∂uΦ± = W±, d(u) ∂uW± =
(
s2 − d(u) g±(u) ) Φ±. (14)
8

3.2 Scalar ℓ = 1 Spectral Gap Bound and Photon-Sphere Comparison
Fixing length units by rc − r+ = 29 and parameterizing the shifted horizon radii by (r−, r+, rc) =
(b + d, 1 + d, 30 + d), we certify a ﬁnite-angular mode across a macroscopic two-parameter rectangle.
Theorem 3.1 (RNdS scalar ℓ = 1 spectral gap bound [21]). On the closed parameter rectangle
⏐⏐⏐⏐b − 17 20 ⏐⏐⏐⏐ ≤ 1 500 , |d| ≤ 1 500 , (r−, r+, rc) = (b + d, 1 + d, 30 + d),
every RNdS metric admits a purely damped ℓ = 1 neutral massless scalar QNM ω = −is satisfying
159
5000 < s < 67 2000 , βgap ≤ βω = s κ− < 3321049 107 < 1 3 .
At the central metric (b, d) = (17/20, 0), a mode lies in the width-10−13 bracket
323072840151 < 1013s < 323072840152.
Throughout the rectangle, the photon-sphere Lyapunov exponent λph obeys λph/(2κ−) > 1/2.
Proof outline and certiﬁed enclosures. With e = −s/(2κh) at h ∈ {r+, rc}, the veriﬁer checks 0 <
s/κ+ < 1 and 1 < s/κc < 2 uniformly over the rectangle and frequency bracket, preventing
Frobenius resonances. Partitioning x = r − d from x = 1 (119 charts) and x = 30 (59 charts) to the
matching radius r∗ = 8+d (178 charts total) at order N = 18 and applying Lemma 2.1 on the 2−120
grid yields opposite-sign enclosures for D(s) = det(Y+, Yc): on the full rectangle, D(159/5000) ∈
(89, 311) and D(67/2000) ∈ (−297, −114); at the central metric, 1012D(slo) ∈ [1246, 1247] and
1012D(shi) ∈ [−25067, −25065]. Continuity in s gives a QNM in the open bracket, and outward-
rounded interval division yields (67/2000)/κ− ≤ 3321049/107 < 1/3. For the photon sphere, the
larger root ρ of r2 − 3M r + 2Q2 = 0 is bracketed in (9/5, 39/20); from λ2 ph = f (ρ)(1 − 2Q2/ρ2)/ρ2,
the veriﬁer encloses 104λ2 ph ∈ [243, 556] and 104κ2 − ∈ [101, 112], proving λph/(2κ−) > 1/2.
3.3 Certiﬁed ℓ = 2 Spin-s Hierarchy
Normalizing r+ = 1 and taking the near-extremal box B2 := {(r−, rc) : |r− − 57/64| ≤ 2−24, |rc −
30| ≤ 2−24} (where κ− ≈ 0.068573), we compare the neutral scalar S and the coupled gravito-
electromagnetic branches Φ+, Φ− at ℓ = 2.
Theorem 3.2 (RNdS ℓ = 2 spin-s hierarchy [23]). For every (r−, rc) ∈ B2, each of the three ℓ = 2
radial systems S, Φ+, Φ− admits a unique simple purely damped QNM in its bracket in Table 2
(with ﬁxed-sign ∂sD ⁄= 0 and s/κj /∈ Z), has strictly nonzero interior Cauchy-horizon transmission
Wronskian J (s), and satisﬁes the strict hierarchy
1
2 < βS < βΦ+ < βΦ− , βΦ+ − βS ≥ 0.470483 > 2 5 , βΦ− − βΦ+ ≥ 9.5 × 10−4.
All three branches sit strictly above βω = 1/2 on B2 (admitting ﬁnite-energy extensions across
the Cauchy horizon for these individual modes by the axial gravito-electromagnetic reconstruction
criterion of [6]), with an O(10−3) charge-induced splitting between Φ+ and Φ−. Recomputing D at
two distinct matching points (ξ∗ = 1/2 and ξ∗ = 3/4) yields overlapping enclosures, and the –alt
replay (N = 24, divisor 16) reproduces all bounds.
9

Table 2: Certiﬁed ℓ = 2 RNdS purely damped mode enclosures over B2.
Mode Frequency bracket for s Certiﬁed β = s/κ− sgn(∂sD) Interior J
S (ℓ = 2) [67694, 67718] · 2−20 [0.941443, 0.941779] < 0 > 0.22
Φ+ (ℓ = 2) [101548, 101572] · 2−20 [1.412262, 1.412598] > 0 > 0.40
Φ− (ℓ = 2) [101641, 101665] · 2−20 [1.413555, 1.413892] > 0 > 0.015
3.4 Thirty-Six Transmitted Coupled Modes Across Three Charge Slices
Extending the u = 1/r Frobenius engine across three near-extremal charge slices with r+ = 1,
rc = 30, and
Slice A: x0 = 3 4 ( Q2 M 2 ≈ 0.980 ) , Slice B: x0 = 13 16 ( Q2 M 2 ≈ 0.990 ) ,
Slice C: x0 = 57 64 ( Q2 M 2 ≈ 0.998 ) ,
let B(x0) denote the closed box |r− − x0| ≤ 2−40, |rc − 30| ≤ 2−40. Because a local sign change
with ﬁxed-sign derivative on a 2−24 real bracket isolates a simple purely damped root there without
counting roots below the bracket or globally continuing branches, we label the certiﬁed modes by
their explicit frequency windows (primary brackets for ℓ ∈ {2, 3, 4} and a higher-damping ℓ = 2
window s ∈ (4.2, 4.36) κc), keeping physical family or radial-overtone assignments conjectural.
Theorem 3.3 (RNdS 36-mode Φ± and scalar landscape [25]). For every slice X ∈ {A, B, C}, every
(r−, rc) ∈ B(x0), and each of the 12 certiﬁed mode windows across the three ﬁelds {S, Φ+, Φ−} (the
primary brackets for ℓ ∈ {2, 3, 4} together with the higher-damping ℓ = 2 window, 36 modes in
total):
1. Isolation and transmission: On an explicit dyadic bracket of width 2−24, D(s) changes sign
strictly with ∂sD ⁄= 0, isolating a unique simple QNM in that bracket, and the interior Cauchy-
horizon Wronskian J (s) is strictly nonzero.
2. Primary-bracket hierarchy: For every slice and every ℓ ∈ {2, 3, 4}, the enclosures in Table 3
are strictly disjoint and satisfy βS (ℓ) < βΦ+ (ℓ) < βΦ− (ℓ).
3. Strong Cosmic Censorship β = 1/2 window: For the ℓ = 2 primary brackets: on Slice A,
βS < βΦ+ < βΦ− ≤ 439166/106 < 1/2; on Slice B,
βS ∈ [457487, 457488] 106 < 1 2 < 686232 106 ≤ βΦ+ < βΦ− ;
and on Slice C, 1/2 < 941615/106 ≤ βS < βΦ+ < βΦ− .
4. Higher-window inversion (ℓ = 2): In the window s ∈ (4.2, 4.36) κc, the scalar and Φ+ order
strictly inverts to βΦ+ < βS < βΦ− on all three slices (Table 4).
5. Three-slice ordering and 10−5 proximity ladder: For every labeled window, the enclosures on
the three disjoint charge slices satisfy βA < βB < βC (no derivative sign or continuation
between slices is claimed). On every slice and for ℓ ∈ {2, 3}, the enclosures of βS (ℓ + 1)
and βΦ+ (ℓ) lie within a combined total span strictly less than 10−5 (a quantitative proximity
relation; at the 10−6 display resolution, S(4) and Φ+(3) on Slice C share the same rounded
interval).
10

All 36 modes are re-certiﬁed by –alt on the tighter box radius 2−44 at order N = 22, divisor 14,
and shifted matching point ξ∗ = 5/8.
Table 3: Certiﬁed outward-rounded enclosures for 106βω = 106s/κ− of the 27 primary-bracket
modes (ℓ ∈ {2, 3, 4}) across RNdS Slices A, B, and C.
Slice ℓ 106βS 106βΦ+ 106βΦ−
A (r− = 3/4) 2 [292544, 292545] [438818, 438820] [439165, 439166]
A (r− = 3/4) 3 [438816, 438818] [585090, 585091] [585275, 585276]
A (r− = 3/4) 4 [585089, 585090] [731362, 731363] [731486, 731487]
B (r− = 13/16) 2 [457487, 457488] [686232, 686234] [686814, 686816]
B (r− = 13/16) 3 [686231, 686232] [914976, 914977] [915286, 915288]
B (r− = 13/16) 4 [914975, 914976] [1143719, 1143721] [1143927, 1143929]
C (r− = 57/64) 2 [941615, 941617] [1412424, 1412425] [1413725, 1413727]
C (r− = 57/64) 3 [1412423, 1412425] [1883231, 1883233] [1883927, 1883929]
C (r− = 57/64) 4 [1883231, 1883233] [2354039, 2354041] [2354506, 2354507]
Table 4: Certiﬁed outward-rounded enclosures for 106βω in the ℓ = 2 higher-damping window
(4.2–4.36 κc), showing the strict inversion βΦ+ < βS < βΦ− .
Slice 106βΦ+ 106βS 106βΦ−
A (r− = 3/4) [585282, 585283] [585370, 585371] [586199, 586201]
B (r− = 13/16) [915292, 915294] [915444, 915445] [916831, 916833]
C (r− = 57/64) [1883930, 1883932] [1884275, 1884277] [1887372, 1887374]
4 Charged Rotating de Sitter Black Holes (KNdS)
4.1 Geometry, Separated Equations, and Temple/Hellmann–Feynman Bounds
In Kerr–Newman–de Sitter spacetime (a > 0, Q > 0, Λ = 3h > 0), with ordered horizon radii
(r−, r+, rc) and elementary symmetric sums Σ = r− +r+ +rc, P2 = r−r+ +r+rc +r−rc, P3 = r−r+rc,
the Carter horizon quartic factorizes identically as
∆r(r) = (r2 + a2)(1 − hr2) − 2M r + Q2 = −h(r − r−)(r − r+)(r − rc)(r + Σ), (15)
which uniquely reconstructs the metric parameters and surface gravities:
h = (Σ2 − P2 + a2)−1, M = h(ΣP2 − P3) 2 , Q2 = hP3Σ − a2, κj = |∆′ r(rj )| 2Ξ(r2 j + a2) , (16)
with Ξ = 1 + α, α = ha2. At ﬁxed horizon radii, dQ2/da = −2a(1 + h2P3Σ) < 0, so increasing spin
trades oﬀ against charge along each slice.
Using the time coordinate of [9] with e−iωt (ω = −is), u = cos θ, and A := (Ξas)2, the
axisymmetric (m = 0) neutral massless scalar equation separates into the coupled Sturm–Liouville
11

and radial system
LsY = −∂u
[
(1 − u2)(1 + αu2)Y ′] − A 1 − u2
1 + αu2 Y = λY,
(∆rR′)′ =
[
λ + (Ξs)2(r2 + a2)2
∆r
]
R.
(17)
Restricting Ls to odd axisymmetric functions (Y (0) = 0) isolates a simple lowest eigenvalue λ1(s)
with second odd eigenvalue λ2 ≥ 12 − A by min–max comparison against the round sphere. For the
trial function proportional to u, the Rayleigh quotient µ satisﬁes 2 + 2 5 α − 2 5 A ≤ µ ≤ 2 + 2 5 α − 2A 5(1+α) ,
and the normalized residual at 2 has norm at most 2α + A. Temple’s inequality then certiﬁes
µ − (2α + A)2
12 − A − µ ≤ λ1(s) ≤ µ, (18)
while diﬀerentiating the quadratic form via Hellmann–Feynman yields the exact derivative bound
| ˙λ1| ≤ | ˙α|(λ1 + A) + | ˙A| + A| ˙α|, (19)
enclosing ∂sλ1 and ∂aλ1 without diﬀerentiating the trial-function estimate.
4.2 Unique Transverse β1 = 1/2 Dipole Crossing
Fix units by rc − r+ = 29 and deﬁne the closed coarse parameter box
⏐⏐⏐⏐b − 57 64 ⏐⏐⏐⏐ ≤ 2−20, |d| ≤ 2−20, 3 16 ≤ a ≤ 1 4 , (r−, r+, rc) = (b + d, 1 + d, 30 + d). (20)
Theorem 4.1 (Unique transverse KNdS β1 = 1/2 crossing [22]). Every metric in the closed coarse
box admits a unique simple purely damped neutral massless scalar QNM ω = −is in the lowest
odd axisymmetric sector (ℓ = 1, m = 0 continuation) with s ∈ [2109, 2122] · 2−16, depending real-
analytically on (b, d, a). For each (b, d) in the box, there exists a unique spin a∗(b, d) ∈ [3/16, 1/4]
at which β1 = s/κ− = 1/2; the threshold graph a∗(b, d) is real-analytic and satisﬁes
453
2048 < a∗(b, d) < 455 2048 .
Throughout the box, the interior Cauchy-horizon Wronskian satisﬁes 220J ∈ [−69106, −44521] < 0;
hence the mode fails to lie in H 1 loc at the right future Cauchy horizon for a ≤ a∗ and has ﬁnite local
H 1 energy there for a > a∗.
Theorem 4.2 (Fine 2−26 localization and secant bounds [22]). On the reﬁned horizon ﬁber |b −
57/64| ≤ 2−41, |d| ≤ 2−41, the unique crossing spin satisﬁes
14880698 < 226a∗(b, d) < 14880699.
For 232500 ≤ 220a ≤ 232522 and a ⁄= a∗, the secant slope (and limiting derivative ∂aβ1 on the
crossing graph) obeys
1
4 < β1 − 1/2 a − a∗ < 7 25 .
12

Proof outline and certiﬁed enclosures. Shooting on 178 exterior charts (119 from r+, 59 from rc to
r∗ = 8 + d) and 70 interior charts (35 per side between r− and r+) certiﬁes D(2109/216) ∈ [41, 55],
D(2122/216) ∈ [−48, −35], and ∂sD ∈ [−657415, −268330], giving existence, uniqueness, and an-
alyticity of s(b, d, a). Setting F (a) := D(κ−(a)/2, a), the veriﬁer certiﬁes dF/da > 0 on the
three central spin cells [27, 28]/128, [28, 29]/128, [29, 30]/128 (enclosed in [3943, 9510], [4737, 11049],
[5740, 12987]) and opposite signs 1024F (453/2048) ∈ [−5628, −2888] and 1024F (455/2048) ∈
[1983, 4737]. On the reﬁned ﬁber with s ∈ [33846, 33855] · 2−20, the veriﬁer encloses
∂sD ∈ [−456301, −440914], F ′ ∈ [7611, 7645], 236κ− ∈ [4436798725, 4436847819],
and 224J ∈ [−900052, −896939], together with endpoint values 224F (14880698/226) ∈ [−683, −294]
and 224F (14880699/226) ∈ [1224, 1613]. Applying the mean value theorem twice on the ﬁxed
horizon ﬁber—once in spin to F (a) − F (a∗) = F ′(ξ)(a − a∗) and once in frequency to
F (a) = D(κ−(a)/2, a) − D(s(a), a) = ∂sD(η, a)
(
κ−(a)/2 − s(a)
)
,
where both s(a) and κ−(a)/2 lie in the certiﬁed bracket [33846, 33855]·2−20—yields the exact secant
identity
β1(a) − 1/2
a − a∗
= F ′(ξ) −κ−(a) ∂sD(η, a) , (21)
from which outward-rounded interval division gives the secant enclosure (1/4, 7/25) and the slab
bounds in Table 5.
Table 5: Certiﬁed coarse (220β1) and ﬁne (232β1, note 231 = 2147483648) KNdS dipole slab enclo-
sures.
Spin slab Certiﬁed enclosure Consequence
Coarse a ∈ [24/128, 27/128] 220β1 ∈ [513926, 522948] Scalar gap ratio βgap ≤ 522948/220 < 1/2
Coarse a ∈ [30/128, 32/128] 220β1 ∈ [526216, 534208] Transmitted dipole ratio β1 ≥ 526216/220 > 1/2
Fine 220a ∈ [232500, 232505] 232β1 ∈ [2147471634, 2147477399] Strictly below 1/2 (< 231)
Fine 220a ∈ [232517, 232522] 232β1 ∈ [2147490079, 2147495851] Strictly above 1/2 (> 231)
5 Rotating Kerr–de Sitter Black Holes (KdS)
5.1 Coupled Teukolsky Equations and Veriﬁcation of the STU (1998) Eq. (3.1)
Sign Erratum
On a rotating Kerr–de Sitter black hole (Q = 0, a > 0, h = Λ/3 > 0) with Boyer–Lindquist
dependence e−iωt+imφ, let α = ha2, Ξ = 1 + α, ξ = aω, K = ω(r2 + a2) − am, and D(x) = 1 + αx2
(x = cos θ). Linearized perturbations of spin weight s ∈ {0, ±1, ±2} separate into the radial and
angular Teukolsky equations [13, 17]:
∆−s r d dr ( ∆s+1 r R′ s ) +
[
Ξ2K2 − isΞK∆′ r
∆r
+ 4isΞωr − 2hµsr2 + 2s(1 − α) − λ
]
Rs = 0, (22)
13

where µs = (s + 1)(2s + 1) for s ⁄= 0 and µ0 = 0 (minimally coupled scalar), coupled via λ =
λs,ℓ,m(ξ, α) to the ﬁve-regular-singular-point spin-weighted de Sitter spheroidal equation
d
dx
[
D(1 − x2)S′ s ] + { λ − s(1 − α) + Ξ2ξ2 α − 2ακx2
+ Ξ D
[
2s(αm − Ξξ)x − Ξ2ξ2
α + 2mΞξ + s2
]
− Ξ2m2
D(1 − x2) − Ξ(s2 + 2smx) 1 − x2 } Ss = 0, (23)
with κ = 1 for s ⁄= 0 and κ = 0 for s = 0.
Proposition 5.1 (Independent veriﬁcation of the STU Eq. (3.1) sign erratum [17, 18]). As ﬁrst
noted by Motohashi and Noda [18] (footnote 2), the term inside the Ξ/D bracket of Eq. (3.1) in [17]
printed as −2m(1 + α)ξ carries a sign error; the exact coeﬃcient is +2m(1 + α)ξ = +2mΞξ, as
written in (23).
Proof. The symbolic expansion of STU Eq. (2.7) and the Kerr limit α → 0 independently establish
the exact sign:
1. Direct expansion of the separated operator (Eq. (2.7) of [17]). In the separated θ-operator,
the azimuthal–frequency square enters as
− Ξ2
D(1 − x2)
[
m − ξ(1 − x2) ]2 = − Ξ2m2
D(1 − x2) + 2mΞ2ξ D − Ξ2ξ2(1 − x2) D .
Because of the overall minus sign, the cross term is + Ξ D (+2mΞξ), with a strictly positive sign.
2. Kerr limit α → 0 (Teukolsky [13], Eq. (4.10)). As α → 0, we have Ξ → 1, D(x) = 1+αx2 → 1,
and
Ξ2ξ2
α
(
1 − Ξ D ) = Ξ2ξ2(x2 − 1) D −→ ξ2x2 − ξ2, s2 − m2 + s2 + 2smx 1 − x2 = − (m + sx)2 1 − x2 .
Hence (23) reduces at α = 0 to
d
dx
[
(1 − x2)S′ s ] +
[
ξ2x2 − 2sξx + (λ − s − ξ2 + 2mξ) − (m + sx)2
1 − x2
]
Ss = 0.
Meanwhile, setting h = α = 0 in (22) gives radial separation constant λTeuk = λ − 2s. In
Teukolsky’s standard convention [13], λTeuk = Asℓm +ξ2 −2mξ, so Asℓm +s = λ−s−ξ2 +2mξ,
matching (23) identically. The printed sign −2m(1 + α)ξ would instead produce Asℓm + s =
λ − s − ξ2 − 2mξ, violating the Kerr Teukolsky separation identity by 4mξ.
As an automated regression check inside the veriﬁer, (23) passes exact three-point rational matching
against the separated operator for all s ∈ {−2, . . . , 2}, m = ±1 to within 2−90, whereas the printed
sign fails immediately under –mutate.
5.2 Near-Nariai 16-Mode Spin-s Hierarchy and Zeeman Split
Normalize the mean horizon radius (r+ + rc)/2 = 1, so r+ = 1 − ϵ and rc = 1 + ϵ (ϵ > 0). With
p = 1 − ϵ2, h = (1 − a2/p)/(4 − p + a2), and b0 = −a2/(hp), the horizon quartic is ∆r(r) =
h[ϵ2 − (r − 1)2](r2 + 2r + b0). Deﬁne the scaled Nariai frequency v := (Ξ/ϵ)[(1 + a2)ω − am], so
that ω = ma/(1 + a2) + tv with t = ϵ/(Ξ(1 + a2)). Relative to existing formal or ﬂoating-point
14

rotating-KdS frequency expansions [19], the boxes below provide rigorous uniform enclosures with
certiﬁed remainder bounds over closed (ϵ, a) rectangles:
BKdS :=
{
(ϵ, a) : 2−24 ≤ ϵ ≤ 2−24 + 2−37, 2−27 ≤ a ≤ 2−27 + 2−38
}
, (24)
and the alternate control box Balt := [3 · 2−26, 3 · 2−26 + 2−38] × [5 · 2−29, 5 · 2−29 + 2−39].
Radial and angular regular-singular gauges and horizon residues. Introduce the scaled
radial coordinate ˜x := (r − 1)/ϵ ∈ [−1, 1] (so ˜x = −1 is the event horizon r+ and ˜x = +1 is the
cosmological horizon rc), and write
g(˜x) := ∆r(1 + ϵ˜x) ϵ2 = (1 − ˜x2)G(˜x), G(˜x) = h(3 + 4ϵ˜x + ϵ2 ˜x2) − a2 p ,
and U (˜x) := (Ξ/ϵ)K(1 + ϵ˜x) = v + Ξω(2˜x + ϵ˜x2). We strip the regular singular factors by
Ss(x) = (1 − x)|m+s|/2(1 + x)|m−s|/2 yang(x),
Rs(˜x) = (1 + ˜x)−s exp
(∫ i˜x U (˜x)
(1 − ˜x2)G(˜x) d˜x
)
yrad(˜x),
(25)
so that the radial logarithmic derivative is d d˜x log(Rs/yrad) = − s 1+˜x + i˜xU (˜x) g(˜x) . Because g(˜x) ∼
2G(−1)(1 + ˜x) as ˜x → −1 and g(˜x) ∼ 2G(1)(1 − ˜x) as ˜x → +1, the gauge exhibits simple poles at
both horizons with exact residues:
• At the event horizon ˜x = −1 (r = r+): the residue is −s − iU (−1) 2G(−1) . Using ∆′ r(r+) = 2ϵG(−1),
K(r+) = ϵU (−1)/Ξ = (r2 + +a2)(ω−mΩ+), and dr∗/dr = Ξ(r2 +a2)/∆r ∼ (2κ+(r−r+))−1, we
have U (−1) 2G(−1) = ΞK(r+) ∆′r (r+) = ω−mΩ+ 2κ+ . Hence a regular factored solution yrad (⁄= 0 at ˜x = −1) gives
Rs ∼ (1 + ˜x)−s−i(ω−mΩ+)/(2κ+) ∝ ∆−s r e−i(ω−mΩ+)r∗ , imposing the standard future-ingoing
Teukolsky boundary condition at r+.
• At the cosmological horizon ˜x = +1 (r = rc): the residue in (1 − ˜x)−1 gives exponent
− iU (1) 2G(1) = − i(ω−mΩc) 2κc in (1 − ˜x). Since r∗ ∼ −(2κc)−1 log(1 − ˜x) near rc, a regular yrad gives
Rs ∼ (1 − ˜x)−i(ω−mΩc)/(2κc) ∝ e+i(ω−mΩc)r∗ , imposing the standard future-outgoing Teukolsky
boundary condition at rc.
Substituting (25) into (22) yields the transformed radial chart equation Arady′′ rad + Brady′ rad +
Cradyrad = 0 with exact coeﬃcients used in the Schur test:
Arad = (1 − ˜x2)G, Brad = −2(s + ˜x)G + 2i˜xU + (s + 1)(1 − ˜x2)G′,
Crad = (s + s2) [ G + (˜x − 1)G′] + i(˜xU )′ + 4isΞω(1 + ϵ˜x) − 2hµs(1 + ϵ˜x)2
+ 2s(1 − α) − λ + U 2 + is(˜x − 1)G′U G . (26)
The indicial exponent diﬀerences of (26) at ˜x = −1 and ˜x = +1 are s + iU (−1)/G(−1) and
−s+iU (1)/G(1), respectively; because the veriﬁer certiﬁes Re U (±1) > 0 and G(±1) > 0 uniformly
on the product disk, both diﬀerences have strictly nonzero imaginary part, excluding Frobenius
resonances. The remaining singularities (D = 0 and G = 0) lie at |x| ≳ 220, far outside the Hardy
radii ρang = 4, ρrad = 8. At α = ϵ = 0, G ≡ 1 and U ≡ v, so (26) collapses to Arad = 1 − ˜x2,
Brad = −2(s + ˜x) + 2iv ˜x, and Crad = Fs,ℓ(v) = v2 + iv − cs,ℓ, reproducing the Cardoso–Lemos
Nariai spectra [20] with cs,ℓ = ℓ(ℓ + 1) for s ∈ {0, ±1} and c±2,2 = 4 (limiting Nariai ±s symmetry),
Nariai roots v0(s, ℓ) = (√4cs,ℓ − 1 − i)/2, and angular eigenvalues λ0(s, ℓ) = ℓ(ℓ + 1) − s(s − 1).
15

Theorem 5.2 (KdS 16-mode spin-s hierarchy and Zeeman split [24]). For every (ϵ, a) ∈ BKdS and
each of the 16 modes (s, ℓ, m) with s ∈ {0, ±1, ±2}, ℓ ∈ {1, 2}, |s| ≤ ℓ, and m ∈ {+1, −1} (with
s = 0 minimally coupled):
1. Coupled isolation: Applying Lemma 2.3 with L = 2−42 (worst angular Rouché ratio ≈ 0.30)
and H = 2−17 (worst radial Rouché ratio ≈ 0.70 at s = ±2) certiﬁes a unique simple coupled
resonance (λs,ℓ,m, ωs,ℓ,m) inside |v − v0c(s, ℓ)| ≤ 2−17, |λ − λ0(s, ℓ)| ≤ 2−42 (with |v0c − v0| ≤
2−121).
2. Enclosures and uniform Zeeman splitting: Every mode satisﬁes the outward-rounded 2−48
enclosures of Table 6, with positive damping − Im ω ∈ [8388479, 8389761]/248 and uniform
rotational Zeeman split
Re
(
ω(m = +1) − ω(m = −1)
)
∈ [4194047, 4196609] 248 .
3. Strict real-frequency hierarchy: For both signs m ∈ {+1, −1},
Re ω(ℓ = 1, s ∈ {0, ±1}) < Re ω(ℓ = 2, s = ±2) < Re ω(ℓ = 2, s ∈ {0, ±1}).
Analogous disjoint hierarchy and Zeeman splitting hold on Balt (H = 2−16, L = 2−40, ρang = 3,
ρrad = 9).
Table 6: Certiﬁed 2−48 dyadic enclosures for all 16 coupled KdS modes on BKdS (values multiplied
by 248).
Mode sector m 248 Re ω 248(− Im ω)
ℓ = 1, s ∈ {0, ±1} +1 [24291194, 24295184] [8388479, 8389761]
ℓ = 1, s ∈ {0, ±1} −1 [20095866, 20099856] [8388479, 8389761]
ℓ = 2, s = ±2 +1 [34585963, 34591210] [8388479, 8389761]
ℓ = 2, s = ±2 −1 [30390635, 30395882] [8388479, 8389761]
ℓ = 2, s ∈ {0, ±1} +1 [42327374, 42333566] [8388479, 8389761]
ℓ = 2, s ∈ {0, ±1} −1 [38132046, 38138238] [8388479, 8389761]
6 Veriﬁcation Architecture, Negative Controls, and Scope Limits
All ﬁve veriﬁers and Lean 4.33.1 modules are openly archived in a single reproducible repository [25]
with permanent Zenodo DOIs for the individual companions [21, 22, 23, 24]. Table 7 records the
exact per-study CLI commands, supported ﬂags, and observed exit statuses. Every Python veriﬁer
executes in isolated standard-library mode (python3 -I -S) with zero ﬂoating-point operations.
Study 1 (pillars/03-scc-rnds-qnm/verify.py) does not parse command-line ﬂags and runs only
its default certiﬁcate (exiting 0). Studies 2–5 support –alt (same-code replays with altered series
order, chart divisor, matching point, or parameter box, exiting 0; note that a same-code replay
checks discretization stability rather than shared-equation bugs) and –mutate negative-control
suites (exiting 1 when every corrupted control is rejected: 9/9 negative controls in Study 2, 12/12 in
Study 3, 26/26 in Study 4, and 16/16 in Study 5, including AST ﬂoat/division probes in Studies 3–5
plus negative-exponent and numeric-import probes in Studies 4–5, swapped bracket signs, reversed
hierarchies, wrong pivots, conformal s = 0, and the printed STU Eq. (3.1) sign typo).
16

All ﬁve Lean 4.33.1 modules compile with -DwarningAsError=true, 0 sorry, and 0
native_decide, depending solely on standard kernel axioms. To keep the formal bound-
ary inspectable, we note three representative interfaces: (i) in Study 1, coefficient_decay
in NeumannTail.lean takes the norm recurrence and weighted budget as hypotheses over
a NormedAddCommGroup and proves the induction and omitted-tail sum; (ii) in Study 2,
inner_slope_pos in Challenge/Basic.lean proves positivity of the rational horizon-polynomial
slope cofactor h(r+ − r−)(rc − r−)(2r− + r+ + rc) > 0 over Rat (not a surface-gravity deriva-
tive); and (iii) in Study 5, Challenge.iso_pm proves the limiting Nariai constant symmetry
cNariai(s, ℓ) = cNariai(−s, ℓ) on Int -> Nat -> Nat (not ﬁnite-box ±s isospectrality). Membership
of the physical QNM frequencies in the transcribed integer enclosures is established by Layer 1.
Table 7: Per-study veriﬁcation commands, CLI ﬂags, and observed exit codes in the companion
repository [25].
Study Veriﬁer script (under python3 -I -S) Default –alt –mutate Lean 4.33.1 module
1 pillars/03-scc-rnds-qnm/verify.py exit 0 n/a n/a NeumannTail.lean
2 fusions/10-knds-scc-dipole-crossing/
verify_knds_scc.py
exit 0 exit 0 exit 1 Challenge/Basic.lean
3 fusions/13-rnds-spin-hierarchy/
verify_gr12_spin_qnm.py
exit 0 exit 0 exit 1 Challenge/Basic.lean
4 fusions/15-rnds-electromagnetic-gravitational-scc/
verify_gr15_rnds_phi.py
exit 0 exit 0 exit 1 Challenge/Basic.lean
5 fusions/14-kds-spin-hierarchy/
verify_gr14_kds_spin.py
exit 0 exit 0 exit 1 Challenge/Basic.lean
Scope boundaries. For complete clarity: (i) on RNdS and KNdS, certifying a single mode with
βω < 1/2 upper-bounds the exterior spectral gap ratio βgap for that linear sector, whereas certifying
modes with βω > 1/2 does not rule out lower-lying modes elsewhere in the complex plane (no global
spectral-gap lower bound or nonlinear SCC verdict is claimed); (ii) coupled gravito-electromagnetic
KNdS (a ⁄= 0, Q ⁄= 0) has no known exact separation and is not treated via any Dudley–Finley
approximation; (iii) on KdS, Theorem 5.2 treats the narrow slow-rotation near-Nariai boxes BKdS
and Balt for ℓ ≤ 2, m = ±1, minimally coupled s = 0, leaving equal-(ℓ, m) degeneracies among
s ∈ {0, ±1}, ﬁnite-box ±s isospectrality, and m = ±1 damping ordering unresolved inside the
certiﬁed disks.
Data and code availability. This manuscript is archived at
https://github.com/BeaconLight-Research/beaconlight-lean4-preprints-2027 under
path 2027-01-qnm-scc/ (commit 83fc8af8d93df772aee0929e43ec7c97ebaadecf). All ﬁve
zero-ﬂoat dyadic Python veriﬁers and Lean 4.33.1 modules listed in Table 7 are archived at
https://github.com/BeaconLight-Research/general-relativity-black-hole-
theorems [25], with individual Zenodo snapshots [21, 22, 23, 24].
References
[1] R. Penrose, Structure of space-time, in Battelle Rencontres, eds. C. M. DeWitt and
J. A. Wheeler, W. A. Benjamin, New York (1968), 121–235.
[2] D. Christodoulou, The Formation of Black Holes in General Relativity, EMS Monographs in
Mathematics, European Mathematical Society (2009).
17

[3] M. Dafermos and J. Luk, The interior of dynamical vacuum black holes I: The C0-stability of
the Kerr Cauchy horizon, Ann. of Math. (2) 202 (2025), no. 2, 309–630,
https://doi.org/10.4007/annals.2025.202.2.1, arXiv:1710.01722.
[4] M. Dafermos and Y. Shlapentokh-Rothman, Rough initial data and the strength of the
blue-shift instability on cosmological black holes with Λ > 0, Class. Quantum Grav. 35
(2018), 195010, arXiv:1805.08764.
[5] V. Cardoso, J. L. Costa, K. Destounis, P. Hintz, and A. Jansen, Quasinormal modes and
strong cosmic censorship, Phys. Rev. Lett. 120 (2018), 031103, arXiv:1711.10502.
[6] O. J. C. Dias, H. S. Reall, and J. E. Santos, Strong cosmic censorship: taking the rough with
the smooth, JHEP 10 (2018), 001, arXiv:1808.02895.
[7] O. J. C. Dias, H. S. Reall, and J. E. Santos, Strong cosmic censorship for charged de Sitter
black holes with a charged scalar ﬁeld, Class. Quantum Grav. 36 (2019), 045005,
arXiv:1808.04832.
[8] O. J. C. Dias, F. C. Eperon, H. S. Reall, and J. E. Santos, Strong cosmic censorship in de
Sitter space, Phys. Rev. D 97 (2018), 104060, arXiv:1801.09694.
[9] A. Davey, O. J. C. Dias, and D. Sola Gil, Strong cosmic censorship in Kerr–Newman–de
Sitter, arXiv:2404.03724 (2024).
[10] P. Hintz and A. Vasy, Analysis of linear waves near the Cauchy horizon of cosmological black
holes, J. Math. Phys. 58 (2017), 081509, arXiv:1512.08004.
[11] P. Hintz and A. Vasy, The global non-linear stability of the Kerr–de Sitter family of black
holes, Acta Math. 220 (2018), 1–206, arXiv:1606.04014.
[12] J. Luk and S.-J. Oh, Strong cosmic censorship in spherical symmetry for two-ended
asymptotically ﬂat initial data I: The interior of the black hole region, Ann. of Math. 190
(2019), 1–111, arXiv:1702.05715.
[13] S. A. Teukolsky, Perturbations of a rotating black hole. I. Fundamental equations for
gravitational, electromagnetic, and neutrino-ﬁeld perturbations, Astrophys. J. 185 (1973),
635–647.
[14] S. Chandrasekhar, The Mathematical Theory of Black Holes, Oxford University Press (1983),
Ch. 5.
[15] F. Mellor and I. Moss, Stability of black holes in de Sitter space, Phys. Rev. D 41 (1990),
403–409.
[16] H. Kodama and A. Ishibashi, Master equations for perturbations of generalized static black
holes with charge in higher dimensions, Prog. Theor. Phys. 111 (2004), 29–73,
arXiv:hep-th/0308128.
[17] H. Suzuki, E. Takasugi, and H. Umetsu, Perturbations of Kerr–de Sitter black holes and
Heun’s equations, Prog. Theor. Phys. 100 (1998), 491–505, arXiv:gr-qc/9805064.
[18] H. Motohashi and S. Noda, Exact solution for wave scattering from black holes: Formulation,
Prog. Theor. Exp. Phys. 2021 (2021), 083E03, https://doi.org/10.1093/ptep/ptab097.
18

[19] F. Novaes, C. Marinho, M. Lencsés, and M. Casals, Kerr–de Sitter quasinormal modes via
accessory parameter expansion, JHEP 05 (2019), 033, arXiv:1811.11912.
[20] V. Cardoso and J. P. S. Lemos, Quasinormal modes of the near extremal Schwarzschild–de
Sitter black hole, Phys. Rev. D 67 (2003), 084020, arXiv:gr-qc/0301078.
[21] D. Garman, A certiﬁed scalar quasinormal mode on a two-parameter family of
Reissner–Nordström–de Sitter exteriors, Zenodo (2026),
https://doi.org/10.5281/zenodo.24678343.
[22] D. Garman, Certiﬁed unique β = 1/2 crossing for a transmitted Kerr–Newman–de Sitter
scalar dipole, Zenodo (2026), https://doi.org/10.5281/zenodo.24683510.
[23] D. Garman, Purely damped spin-s modes of Reissner–Nordström–de Sitter black holes:
certiﬁed ordering of the scalar and gravito-electromagnetic ℓ = 2 branches, Zenodo (2026),
https://doi.org/10.5281/zenodo.24694512.
[24] D. Garman, Certiﬁed coupled spin-weight quasinormal mode hierarchy and Zeeman splitting
on rotating Kerr–de Sitter black holes, Zenodo (2026),
https://doi.org/10.5281/zenodo.24695236.
[25] D. Garman, Certiﬁed General Relativity: Exact-arithmetic veriﬁers, Lean 4.33.1
formalizations, and RNdS 36-mode coupled Φ± archive
(fusions/15-rnds-electromagnetic-gravitational-scc/), GitHub repository (2026),
https://github.com/BeaconLight-Research/general-relativity-black-hole-
theorems.
Version History
• v2.0 (December 2026∗): Reconciled six prose-to-code correspondences directly against the veriﬁed scripts:
explicit ρ−k normalization in the Schur bound (Sec. 2.3), radial base constant Cb = 0 with f0 denominator
margin, exact seed-window width ku in the ordinary-chart remark (Sec. 2.2), Study 3 versus Studies 4–5
AST-gate scope distinction, exact published Dafermos–Luk citation (Ann. of Math. 202, 2025), canonical
BeaconLight-Research URLs, and commit pin 83fc8af8d93df772aee0929e43ec7c97ebaadecf. All 5/5
standalone veriﬁers re-conﬁrmed passing.
• v1.0 (December 2026): Initial preprint release.
19
