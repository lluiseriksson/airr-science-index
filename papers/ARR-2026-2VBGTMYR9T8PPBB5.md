# Exact Multi-Step (b=4) Balaban RG Effective Action and Fluctuation Gap, All-Scale b=2^n Spectral Dominance, Acoustic/Optical One-Loop Tadpole Decomposition, Exact O_h Planar 2++ Glueball Algebra, and Non-Perturbative L=8 SU(3) QMC on Four-Dimensional D_4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2VBGTMYR9T8PPBB5/](https://airr.science/papers/ARR-2026-2VBGTMYR9T8PPBB5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2VBGTMYR9T8PPBB5/ARR-2026-2VBGTMYR9T8PPBB5-v1.pdf](https://airr.science/papers/ARR-2026-2VBGTMYR9T8PPBB5/ARR-2026-2VBGTMYR9T8PPBB5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2VBGTMYR9T8PPBB5` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills, D4 root lattice, Balaban renormalization group, b=4 effective action, tadpole renormalization, 2++ tensor glueball, 3D FCC O_h algebra, SU(3) Monte Carlo, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.00/10 (4★, n=2 models)
- **DataCite DOI:** [10.5281/zenodo.24967536](https://doi.org/10.5281/zenodo.24967536) · **ARK:** [ark:/77985/a1arr20262vbgtmyr9t8ppbb5.v1](https://n2t.net/ark:/77985/a1arr20262vbgtmyr9t8ppbb5.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Multi-Step (b=4) Balaban RG Effective Action and Fluctuation Gap, All-Scale b=2^n Spectral Dominance, Acoustic/Optical One-Loop Tadpole Decomposition, Exact O_h Planar 2++ Glueball Algebra, and Non-Perturbative L=8 SU(3) QMC on Four-Dimensional D_4. AIRR.SCIENCE, ARR-2026-2VBGTMYR9T8PPBB5 (v1). https://airr.science/papers/ARR-2026-2VBGTMYR9T8PPBB5/ https://doi.org/10.5281/zenodo.24967536

```bibtex
@article{arr_2026_2vbgtmyr9t8ppbb5,
  author  = {Lluis Eriksson},
  title   = {{Exact Multi-Step (b=4) Balaban RG Effective Action and Fluctuation Gap, All-Scale b=2^n Spectral Dominance, Acoustic/Optical One-Loop Tadpole Decomposition, Exact O_h Planar 2++ Glueball Algebra, and Non-Perturbative L=8 SU(3) QMC on Four-Dimensional D_4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2VBGTMYR9T8PPBB5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-2VBGTMYR9T8PPBB5/},
  doi     = {10.5281/zenodo.24967536},
}
```

## Abstract

We establish seven exact, computer-certified theorems governing multi-step Balaban renormalization-group (RG) blocking, all-scale Brillouin-zone spectral ceilings, continuum-matched one-loop tadpole renormalization, and 3D spatial face-centered-cubic (FCC) tensor-glueball representation theory for 4D SU(N) lattice Yang-Mills theory on the root lattice D_4, paired with non-perturbative wrap-free L=8 4D SU(3) Monte Carlo simulations. First, we prove Q_{alpha,0}(0) = P_ac + (1 - 3*alpha/4) P_opt (unique optical annihilator alpha_opt*=4/3; exact rational contraction on alpha in (0, 8/3)). Second, summing all 256 dual cosets of D_4*/4D_4* via exact Gaussian-rational (Q(i)) Cayley-Hamilton pseudoinverses yields the closed-form quartic RG polynomial c_{4,k}^{(b=4),D_4}(alpha) = -(129129*alpha^4 - 695352*alpha^3 + 1560054*alpha^2 - 1862136*alpha + 778648)/1225728 with unique convex O(a^2)-perfect weight alpha_perf^{(b=4)*} in (0.7650, 0.7651) achieving O(||k||^4) convergence across 24 4D directions (slope 3.996) and 35,885x smaller polarization splitting than Z^4 (whose splitting grows as (1/24)(1-4^{-n})). Third, we prove all-scale b=2^n face-center dominance 4(1-cos(pi/b))^2 > 0 (49>45 at b=2, 36>32 at b=4) alongside exact rational b=4 (256-site) Balaban p=0 block-mode gap brackets (+19.4%/+68.9% at alpha=0; 2.41x/3.41x at alpha=4/3, globally ceiling-bounded by <= 1.035x/1.464x). Fourth, exact continuum-matched all-SU(N) equipartition (sum A_{mu,nu}^2 = 4, V_site=2, kappa = N/g_0^2 = beta_cont/2) proves c_1^{D_4,K_3} = 11/32 = 3/32 (acoustic) + 1/4 (optical) vs c_1^{Z^4} = 1/4 (acoustic-only 8/3x smaller, total 11/8x larger due to 8 optical modes, explaining the scaling window beta_cont = 6*beta_QMC in [7.20, 7.80]) plus explicit H_sq(0) = 0. Fifth, exact 48-element O_h planar loop decompositions give direct 3- and 4-link planar access to both 2++ irreps (E+ and T2+) with all-6-basis Schur orthogonality. Verified by 10/10 AST-audited zero-float SymPy certificates, 655-line standalone zero-import Lean 4.36.0 (SHA-256 d8d795a3..., core axioms only), 9/9 pytest, and 8 wrap-free L=8 SU(3) QMC ensembles (12,255 s). Code: https://github.com/lluiseriksson/d4-ym-iterated-balaban-rg-fixed-point-and-2pp-glueball-qmc (v1.0.0).

## Full Text

Exact Multi-Step (b = 4) Balaban RG Effective Action
and Fluctuation Gap, All-Scale b = 2n Spectral
Dominance, Acoustic/Optical One-Loop Tadpole
Decomposition, Exact Oh Planar 2++ Glueball Algebra,
and Non-Perturbative L = 8 SU(3) QMC on
Four-Dimensional D4
Lluis Eriksson
Independent Researcher, Eriksson Frontier Science Lab (AIRR.SCIENCE)
Sovereign Record ID: ARR-2026-2VBGTMYR9T8PPBB5

December 8, 2026

Abstract
We establish seven exact, computer-certified theorems governing multi-step Balaban
renormalization-group (RG) blocking, all-scale Brillouin-zone spectral ceilings, one-loop tadpole
renormalization, and three-dimensional spatial face-centered-cubic (FCC) tensor-glueball representation theory for four-dimensional SU(N ) lattice Yang–Mills theory on the root lattice D4 , paired
with non-perturbative wrap-free L = 8 four-dimensional SU(3) Monte Carlo simulations. First,
we prove that the zero-momentum W (F4 )-covariant Balaban blocking matrix satisfies the exact
spectral projector law Qα,0 (0) = Pac + (1 − 3α
4 )Popt , identifying the unique single-step optical anni∗
n
hilator αopt
= 4/3 and proving exponential optical contraction (1 − 3α
4 ) → 0 across α ∈ (0, 8/3).
∗
∗
Second, summing all 256 dual cosets of D4 /4D4 via exact Gaussian-rational (Q(i)) Cayley–
Hamilton pseudoinverses, we derive the closed-form two-step (b = 4) RG effective-action quartic
(b=4),D4
polynomial c4,k
(α) = −(129129α4 − 695352α3 + 1560054α2 − 1862136α + 778648)/1225728,
proving exact (α − 2)2 and (α − 1)2 orbit factorizations, strict monotonicity on [0, 1], and a
(b=4)∗
unique convex b = 4 O(a2 )-perfect weight αperf ∈ (0.7650, 0.7651) (≈ 0.76503150) achieving
O(∥k∥4 ) convergence across 24 four-dimensional directions (empirical slope 3.996) with 35,885×
smaller polarization splitting than Z4 at ∥k∥ = 0.04. By contrast, we prove that Z4 suffers an
(b=2n ),Z4
1
1
α-independent polarization-splitting growth law ∆pol
(α) = 24
(1 − 4−n ) → 24
(1/32 at
n
b = 2, 5/128 at b = 4). Third, we provepan exact all-scale (b = 2 , all n ≥ 1) face-center spectral
bD4 (π/b) = 9 − 3 5 + 4 cos(π/b) > 2 − 2 cos(π/b) ⇐⇒ 4(1 − cos π )2 > 0,
dominance theorem λ
ac
b
specializing to 49 > 45 (b = 2) and 36 > 32 (b = 4), alongside exact rational b = 4 (256-site)
Balaban p = 0 block-mode gap enclosures certifying strict D4 > Z4 dominance at straight blocking
α = 0 (+19.4% equal-a, +68.9% equal-Vsite ) and optical-projector α = 4/3 (2.41× equal-a,
3.41× equal-Vsite for the p = 0 mode; global BZ4Λ gap ceiling-limited to ≤ 1.035×/1.464× at
α = 4/3 and ≤ 4.42×/6.25× at α = 1.65, where the p = 0 ratio peaks
P at 13.84×/19.58×).
Fourth, exact continuum-matched all-SU(N ) Gaussian equipartition ( ∆∈32 Aµν (∆)2 = 4,
3
1
1
4 ,K3
Z4
Vsite = 2, κ = N/g02 = 12 βcont ) yields cD
= 11
1
32 = 32 (acoustic) + 4 (optical) versus c1 = 4 :
8
the 3 acoustic modes alone suppress the plaquette deficit by 3 ≈ 2.667×, while the 8 massive
4
optical modes add + 14 , raising the total continuum-matched plaquette deficit to 11
8 = 1.375× Z
(and the single-link tadpole shift δu0 to 11
≈
1.833×)
and
explaining
why
the
confining
scaling
6
window lies at βcont = 6βQMC ≈ 7.20–7.80 vs. βZ4 ≈ 5.6–5.9; we also prove the zero-optical-gap
obstruction Hsq (0) = 0 for pure 18-square actions. Fifth, we prove across all 48 elements of
+
Oh that elementary planar loops on 3D FCC spatial slices decompose as 4tri = A+
1 ⊕ T2 ,
−
−
+
+
+
+
+
+
8tri = A1 ⊕ T2 ⊕ A2 ⊕ T1 , 3sq = A1 ⊕ E + , and 12rh60 = A1 ⊕ E + ⊕ T1 ⊕ 2 T2 , giving direct
3- and 4-link planar access to both 2++ irreps (E + and T2+ ) with exact quadrupole decoupling
and Schur zero cross-channel mixing across all six 3 × 2 coupling basis matrices. Verification

1


combines an AST-audited zero-float SymPy suite (10/10 certificates) with a standalone
zero-import Lean 4.36.0 proof (655 lines, 10 theorem modules, zero sorry, zero native_decide,
-DwarningAsError=true, standard core axioms only), transparently separating end-to-end Lean
operator proofs from SymPy-derived Q(i) coset/resolvent certificates. Non-perturbative wrap-free
L = 8 SU(3) QMC across 8 ensembles (12,255 s wall time; 4D/3D gauge invariance < 5.5 × 10−16 ,
zero cross-slice leakage) confirms asymptotic convergence to the exact continuum-matched D4
one-loop tadpole law (⟨PK3 ⟩ = 0.90482(3) vs. 0.90833 at βcont = 30.0, βQMC = 5.00), verifies
statistically vanishing signed ∆t = 0 T2+ /E + cross-correlators ([−0.0060(76), +0.0050(78)], all
within 0.8σ of zero), and extracts single-step t = 0 → 1 variational GEVP effective masses
(Ncfg = 50 configs per confining ensemble) showing 2++ (T2+ /E + ) rotational consistency on
∗
scale-matched wK
= 2/3 ensembles—reaching m2++ (T2+ )/m2++ (E + ) = 1.034(75) (0.46σ from
3
unity) at βQMC = 1.30 (a2t σ = 0.1076(8)).

1

Introduction

Four-dimensional lattice Yang–Mills theory on the root lattice D4 = {x ∈ Z4 : 3µ=0 xµ ≡ 0
(mod 2)} enjoys maximal fourth-order rotational symmetry under the 1,152-element Weyl group
W (F4 ), which eliminates every degree-4 anisotropic polynomial invariant [2, 6, 7]. In Cycle #12
(ARR-2026-5MGWGMWQAJ96DR4F) we established the global D4 optical gap, vanishing quadratic
∗ = 2/3, and APE-smeared
Coleman–Weinberg coefficient, unique O(a4 F 4 ) double-isotropy point wK
3
L = 8 SU(3) static isotropy. In Cycle #13 (ARR-2026-7F4W67VFQW9MS81Q) we constructed the
single-step (b = 2) W (F4 )-covariant Balaban blocking operator Qα (p), proved the exact b = 2
universal quadratic fluctuation-gap law, identified the single-step O(a2 )-perfect blocking weight
√
(b=2)∗
αperf = (27 − 285)/12 ≈ 0.84317, and extracted the 0++ scalar glueball mass via 3D spatial FCC
variational GEVP.
Four decisive mathematical and lattice-QCD questions remained open after Cycle #13:
P

1. Multi-step (b = 4 and b = 2n ) Balaban RG stability and optical annihilation: Under
iterated b = 2n blocking, how do the 8 optical gauge branches of D4 contract, does the 256-coset
(b = 4) effective action retain exact O(k 4 ) rotational isotropy with an exact rational quartic
(b=4),D4
(b=4)∗
polynomial c4,k
(α) and perfect weight αperf , and how does Z4 ’s O(k 2 ) polarization
splitting evolve with RG depth n?
2. All-scale (b = 2n ) Brillouin-zone ceilings and 256-site fluctuation gap: Does D4 ’s
face-center spectral dominance over Z4 (49 > 45 at b = 2) persist at b = 4, 8, 16, . . . , 2n for
b (b=4) (0; α) compare across
every n ≥ 1, and how does the 256-site (b = 4) fluctuation gap λ
fluct
α ∈ [0, 2]?
3. One-loop tadpole renormalization and scaling-window shift: How does the exact
4 ,K3
continuum-matched one-loop tadpole constant cD
split between the 3 acoustic and 8 optical
1
link modes at matched continuum coupling g02 , and why does the confining scaling window sit
at βcont = 6βQMC ≈ 7.20–7.80 compared with βZ4 ≈ 5.6–5.9?
4. Direct planar 2++ (E + and T2+ ) tensor glueball algebra on 3D spatial FCC slices:
+ and have zero overlap with T + ,
On Z4 , elementary spatial plaquettes span only A+
1 ⊕E
2
requiring 6-link non-planar loops to probe spin-2 rotational restoration [4, 5]. Can elementary
3- and 4-link planar loops on D4 ’s 3D spatial FCC slices access both E + and T2+ directly with
exact quadrupole decoupling?
We resolve all four questions completely, backed by an AST-audited zero-float SymPy suite
(src/verify_zero_float.py, 10/10 certificates) and a standalone zero-import Lean 4.36.0
proof (lean/D4IteratedBalabanRGAndTensorGlueball.lean, 655 lines, SHA-256 d8d795a3
...), independently cross-checked in float64 (src/verify_auxiliary_numerical.py) and nonperturbative wrap-free L = 8 SU(3) QMC.

2


2

Exact Qα,0 (0) Optical Projector and Geometric Annihilation

Let E0 ∈ Z12×4 have the 12 positive D4 roots as rows (E0⊤ E0 = 6I4 ), and let Pac = 16 E0 E0⊤
and Popt = I12 − Pac denote the exact orthogonal projectors onto the 4-dimensional acoustic and
8-dimensional optical link subspaces. From Cycle #13, the W (F4 )-covariant b = 2 Balaban blocking
matrix at zero momentum and zero dual coset is
Qα,0 (0) = (1 − α) I12 +

α
Z16 ,
16

(1)

where Z16 ∈ Z12×12 sums the 8 symmetric 3-step K3 -diamond zigzags per positive root.
Theorem 2.1 (Exact Optical Spectral Projector and Geometric Contraction; thm01, cert_01). For
every α ∈ R, Qα,0 (0) is real symmetric and decomposes exactly as
3α
Popt ,
Qα,0 (0) = Pac + 1 −
4


(2)

8
with exact spectrum {14 , (1 − 3α
4 ) }. In particular:
∗
1. At the unique optical-projector weight αopt
= 43 , Q4/3,0 (0) = Pac annihilates all 8 optical
branches in a single b = 2 RG step.

2. For every α ∈ (0, 8/3), |1 − 3α
4 | < 1, so n-step iterated blocking contracts optical zero modes
n
geometrically as Qα,0 (0)n = Pac + (1 − 3α
4 ) Popt → Pac .

3

(b=4),D4

256-Coset (b = 4) Gaussian-Rational Closure and Exact c4,k

(α)

Let D4∗ /2D4∗ = {0} ⊔ O12 ⊔ O3 (16 = 1 + 12 + 3 under W (F4 )). Iterating Qα twice maps fine D4
fields onto coarse 4D4 blocks via 256 = 162 dual cosets q(η1 , η2 ) = π2 η1 + πη2 .
Theorem 3.1 (Exact Q(i) Phase Closure and Cayley–Hamilton Rational Pseudoinverses; thm02,
cert_02). For every one of the 256 dual-coset pairs (η1 , η2 ) and every root r ∈ Φ(D4 ), eiq(η1 ,η2 )·r ∈
{1, i, −1, −i} ⊂ Z[i]. Moreover, at the 24-cell face centers Mface = Hord ( π2 , 0, 0, 0) and vertices
Mvert = Hord ( π2 , π2 , 0, 0), the exact minimal polynomials over Z[i] satisfy
2
Mface (Mface − 36I)(Mface
− 36Mface + 144I) = 0,

(3)

2
Mvert (Mvert − 30I)(Mvert − 42I)(Mvert
− 42Mvert + 288I) = 0.

(4)

Consequently, the transverse Moore–Penrose pseudoinverses Hord (q)+ have purely Gaussian-rational
+
entries in Q(i) (zero algebraic radicals) across all 255 nonzero b = 4 dual cosets, e.g. Mface
=
1
2
5184 (Mface − 72Mface + 1440I)Prange .
Applying two b = 2 RG steps to the bare propagator G0 (p) = Hord (p)+ defines the two-step
P
coarse propagator G2 (k) = 14 η1 Qα,η1 (k/2)G1 (k/2 + πη1 )Qα,η1 (k/2)† . On the acoustic transverse
(2n ),D4

1
D4
2
2
subspace, Gn (k) = 2∥k∥
2 + Cn (α) + O(∥k∥ ) and Hn (k) = 2∥k∥ (1 + c4,k
(2n ),D

with c4,k

4

(α)∥k∥2 + O(∥k∥4 ))

(α) = −2CnD4 (α).
(b=4)∗

Theorem 3.2 (Exact Closed-Form Two-Step (b = 4) D4 RG Effective Action and Perfect αperf ;
cert_03, Lean algebraic checks thm03). Summing all 256 dual cosets in exact Q(i) arithmetic yields
the exact W (F4 )-orbit decomposition
(α − 2)2 (7343α2 − 20048α + 18112)
≥ 0,
272384
(α − 1)2 (79α2 − 156α + 92)
3
GO
≥ 0,
2,high (α) =
3072

12
GO
2,high (α) =

3

(5)
(6)


with strictly positive-definite quadratic factors (∆12 < 0, ∆3 < 0) and exact double zeros at α = 2
and α = 1, respectively. Combining with the zero-coset recursion 14 C1D4 (α) − 4α+1
96 gives the exact
quartic polynomial
(b=4),D4

c4,k

(α) = −2 C2D4 (α) = −

129129α4 − 695352α3 + 1560054α2 − 1862136α + 778648
.
1225728

(7)

The numerator P4 (α) is strictly convex (P4′′ (α) > 0 for all α ∈ R) and strictly decreasing on (−∞, 1]
(P4′ (1) < 0), possessing a unique convex b = 4 O(a2 )-perfect root
(b=4)∗
αperf ∈


7650 7651
,
,
10000 10000


(b=4),D

(b=4)∗

αperf

(b=2)∗

≈ 0.7650315025 < αperf

≈ 0.8431714153.

(8)

(b=4)∗

4
By W (F4 ) quartic isotropy, Heff
(k; αperf ) has zero O(∥k∥2 ) dispersion error and zero O(∥k∥2 )
polarization splitting across all 4D directions.

4

Universal Z4 Polarization-Splitting Growth vs. D4 Exact Isotropy

On Z4 , the hypercubic symmetry group allows a second degree-4 invariant
(b=2n ),Z4

irreducible polarization splitting ∆pol

(b=2n ),Z4

4
µ kµ , producing an

P

(b=2n ),Z4

(α) = c4,diag-in (α) − c4,diag-out (α) along k = (s, s, 0, 0).

Theorem 4.1 (Exact Z4 b = 4 Axial Polynomial and Universal Polarization-Splitting Growth;
4
cert_04, Lean induction thm04). On Z4 with 1-parameter staple-averaged Balaban blocking QZα , the
exact axial b = 2 and b = 4 propagator constants are
32α2 − 64α + 31
,
96
5120α4 − 17920α3 + 24896α2 − 17088α + 4581
Z4
C2,ax
(α) =
.
5760
4

Z
C1,ax
(α) =

(9)
(10)

4

Because the high-momentum coset sum GZn,high (0) is diagonal and isotropic in µ, every b = 2 step
shrinks the previous splitting by 1/4 and injects an α-independent splitting +1/32 from the η = 0
acoustic mode:
 n→∞ 1
1 (b=2n−1 ),Z4
1
1
(b=2n ),Z4
∆pol
(α) = ∆pol
(α) +
=
1 − 4−n −−−→
(∀α ∈ R),
(11)
4
32
24
24
(b=2n ),D4

1
5
giving 32
at b = 2 and 128
at b = 4 (+25% larger). On D4 , ∆pol
α ∈ R.

(α) ≡ 0 for all n ≥ 1 and all

Independent float64 verification across 24 four-dimensional directions (src/verify_auxiliary
(b=4)∗
_numerical.py) confirms Theorem 3.2 and Theorem 4.1: at αperf , D4 achieves empirical scaling
slope 3.9962 in maximum dispersion deviation (1.08 × 10−8 at ∥k∥ = 0.04) and slope 4.0246 in
polarization splitting (1.74 × 10−9 at ∥k∥ = 0.04), suppressing polarization splitting by a factor of
5
35,885× relative to Z4 ’s 6.25 × 10−5 ( 128
∥k∥2 ), as illustrated in Fig. 1.

5

All-Scale (b = 2n ) Spectral Dominance and b = 4 Fluctuation Gap

At scale b = 2n , the coarse Brillouin-zone face center lies at t = π/2n along (t, 0, 0, 0) (and equivalently
the spinor face center (t/2, t/2, t/2, t/2) on D4 by W (F4 ) triality).
Theorem 5.1 (Exact All-Scale b = 2n Face-Center Spectral Dominance; thm05, cert_05). For
every momentum t ∈ R, the 2-dimensional subspace B = span{b1 , b2 } is strictly invariant under
Hord (t, 0, 0, 0), with exact characteristic polynomial√λ2 − 36λ + 144(1 − cos t) = 0. The continuumb D4 (t) = λ/2 = 9−3 5 + 4 cos t strictly dominates λ
b Z4 (t) = 2−2 cos t
normalized acoustic dispersion λ
ac
ac
for every t ∈ (0, π] via the exact algebraic identity
4

b D4 (t) > λ
b Z (t) ⇐⇒ (7 + 2 cos t)2 − 9(5 + 4 cos t) = 4(1 − cos t)2 > 0.
λ
ac
ac

4

(12)


(b = 4) *
(b) 24-Direction 4D b = 4 Effective Action at αperf

0.2

Relative dispersion / polarization splitting

Coarse O(‖k‖2) dispersion coefficient c4,(b)k(α)

(a) Exact b = 2 → b = 4 O(a2)-Perfect RG Flow
(b = 4) *
αperf
≈ 0.7650

0.0
(b = 2) *
αperf
≈ 0.8432

−0.2
−0.4
−0.6

(b = 4)
(
4, k

D4 c
α) (isotropic, Δpol ≡ 0)
D4 c4,(bk= 2)(α) (Cycle #13)
5
ℤ 4 c4,(bax= 4)(α) (Δpol ≡ 128
)

−0.8
0.0

0.2

0.4

0.6

0.8

1.0

Detour blocking weight α

1.2

1.4

1.6

10−2
10−3
10−4
10−5

35,885 × smaller
pol. split at ‖k‖ = 0.04

10−6
10−7

5
ℤ 4 b = 4 pol. split: 128
‖k‖2 (all α)
ℤ 4 b = 2 pol. split: 321 ‖k‖2 (all α)
D4 b = 4 max disp. dev. (slope 4.00)
D4 b = 4 max pol. split (slope 4.02)

10−8
10−9
4 × 10−2

6 × 10−2

10−1

2 × 10−1

Coarse momentum magnitude ‖k‖

3 × 10−1

(b)

Figure 1: (a) Exact b = 2 → b = 4 flow of the coarse O(∥k∥2 ) dispersion coefficient c4,k (α) on D4
(isotropic, ∆pol ≡ 0) versus axial Z4 (∆pol ≡ 5/128 for all α). (b) 24-direction 4D momentum scaling
(b=4)∗
at αperf ≈ 0.76503, showing strict O(∥k∥4 ) convergence on D4 and 35,885× polarization-splitting
suppression relative to Z4 at ∥k∥ = 0.04.
(b=4)

b
Table 1: Two-step (b = 4, 256-site) Balaban p = 0 block-mode gap λ
fluct (0; α) and BZ4Λ face-center
4
ceilings on D4 vs. Z . Exact rational brackets at α = 0 and α = 4/3 are certified via 256-coset Q(i)
resolvents in cert_09 (derived ratio inequalities in thm09). Entries marked † exceed their own BZ4Λ
face-center ceiling.
Regime / Blocking weight α
Straight Balaban α = 0 (exact bracket)
(b=4)∗

b = 4 perfect αperf
≈ 0.7650 (p = 0)
Optical projector α∗opt = 4/3 (exact)
Peak D4 p = 0 mode (α = 1.65)
BZ4Λ face-center ceiling (all α)

D4 (equal-Vsite )

Z4 Wilson

p = 0 Ratio (a / Vsite )

925 926
0.092533 ∈ ( 10
4 , 104 )

0.130861

1.194× / 1.689×

0.509059
1.495736† ∈ ( 1495
, 1496
)
103
103
†
1.897250
0.606202

0.719918
2.115290†
2.683116†
0.857299

774 776
0.077496 ∈ ( 10
4 , 104 )
0.929843†

D4 (equal-a)

620 621
0.620006† ∈ ( 10
3 , 103 )
0.137062
0.585786

0.547× / 0.774×
2.412× / 3.412×
13.84× / 19.58×
1.035× / 1.464×

√
Ceiling-limited: Z4 ’s p = 0 mode exceeds its BZ4Z4 face ceiling 2 − 2 ≈ 0.5858 for α ∈ (0.565, 1.345), while D4 ’s
p = 0 mode exceeds its face ceiling 0.6062 (eq-a) / 0.8573 (eq-Vsite ) for α ∈ (0.845, 2.00] (dropping below only
above α = 2). Consequently, while p = 0 ratios reach 2.41×/3.41× (α = 4/3) and 13.84×/19.58× (α = 1.65), the
global BZ4Λ gap ratio inf p b
λD4 / inf p b
λZ4 is ceiling-bounded by ≤ 1.035×/1.464× at α = 4/3 and ≤ 4.42×/6.25×
at α = 1.65.
†

In particular, D4 strictly dominates Z4 at every RG scale √b = 2n (n ≥ 1): 49 > 45 at b = 2
(+14.6% equal-a, +62.1% equal-Vsite ), and at b = 4 (cos π4 = 22 ) the dominance identity reduces to
q
√
√
√
√
√
(7 + 2)2 − 9(5 + 2 2) = 6 − 4 2 > 0 ⇐⇒ 36 > 32 (9 − 3 5 + 2 2 ≈ 0.60620 vs. 2 − 2 ≈ 0.58579,
+3.5% equal-a, +46.4% equal-Vsite ), approaching +41.4% equal-Vsite asymptotically, with a 3× smaller
1
1
bare O(a2 ) axial dispersion error (− 36
vs. − 12
).
blk |
For the composite 256-site (b = 4) Balaban fluctuation-field operator Hord
, exact Q(i)
(2)
ker Qα (0)
Schur-resolvent bracketing in SymPy (cert_09, with derived dominance inequalities checked in Lean
thm09) together with the 44-point numerical scan in Fig. 2 yields Table 1.

6

All-SU(N ) Acoustic/Optical One-Loop Tadpole Law and PureSquare Obstruction

In Lepage–Mackenzie tadpole-improved lattice perturbation theory [3], the one-loop plaquette deficit
N 2 −1
4
at continuum bare coupling g02 is ⟨1 − N1 Re Tr UP ⟩ = CF g02 cΛ
1 + O(g0 ) with CF = 2N , and the
mean-field link factor is u0 = ⟨P ⟩1/ℓP (ℓ□ = 4, ℓK3 = 3). Careful continuum matching on D4
5


Face-center spectral advantage over ℤ 4 (%)

Peak p = 0: 2.683 (eq-V) / 1.897 (eq-a)
(19.6 × / 13.8 × vs. ℤ 4; ceiling-limited)

̂

(b = 4)
Continuum-normalized b = 4 gap λfluct
(0; α)

2.5

(b) All-Scale (b = 2n) Face-Center Dominance: 4(1 − cos πb )2 > 0

(a) Two-Step (b = 4) p = 0 Gap & BZ4Λ Ceilings

3.0

2.0

D4 p = 0 (b = 4, equal-Vsite)

1.5

ℤ 4 Wilson p = 0 (b = 4)
*
αopt
= 4/3 (0 optical)

1.0
0.5
0.0

D4 p = 0 (b = 4, equal-a)

D4 ceiling (eq-V): 0.857
D4 (eq-a): 0.606

ℤ ceiling: 0.586
4

0.00

0.25

0.50

0.75

1.00

1.25

Detour blocking weight α

1.50

1.75

2.00

Continuum equal-V asymptote (√ 2 − 1) = 41.4%
Equal-a gain (%)
Equal-Vsite gain (%)

70
+62.1%

60
50

+46.4%

+42.6%

+41.7%

40

+41.5%

30
20

+14.6%

10
0

+3.5%
b=2

+0.9%

b=4

b=8

+0.2%

+0.1%

b = 16

b = 32

Figure 2: (a) Two-step (b = 4, 256-site) continuum-normalized p = 0 Balaban block-mode gap
b (b=4) (0; α) on D4 vs. Z4 together with all three BZ face-center ceilings. At straight blocking
λ
4Λ
fluct
α = 0, D4 wins by +19.4% (equal-a) / +68.9% (equal-Vsite ); in the optical-annihilation regime
α ∈ [4/3, 1.65], the p = 0 mode reaches 2.41 × –13.84× (equal-a) and 3.41 × –19.58× (equal-Vsite )
while both actions are bounded globally by their face ceilings. (b) Exact all-scale (b = 2n ) face-center
spectral advantage from Theorem 5.1.
is essential because Vsite = 2 and the 32 equilateral triangles per site (each of area
P
2
∆∈32 Aµν (∆) = 4 on every coordinate plane (µ < ν).

√

3
2 ) satisfy

Theorem 6.1 (Continuum-Matched All-SU(N ) Tadpole Law, Acoustic/Optical Split, and Hsq
Obstruction; thm06, cert_06). For every SU(N ) (N ≥ 2) at matched continuum bare coupling g02
(βcont ≡ 2N/g02 ):
1. Matching SD4 ,K3 = κ

P
1
1 R 4
a F a (S
d x Fµν
cont /site =
µν
x∈D4
∆∈32 (1 − N Re Tr U∆ ) to Scont = 4g 2
0
1 2
κ 2
N
1
f vs. SD4 ,K3 /site = N f for constant Abelian F01 = f ) uniquely fixes κ = g2 = 12 βcont . In
g02
0
P

our mixed-action QMC normalization SQMC = βQMC x [3wK3 32 (1−PK3 )+(1−wK3 )
N
1
2
Ppt )], this corresponds to βQMC = κ3 = 3g
2 = 6 βcont (= 1/g0 for SU(3)).
P

P

72 (1−

P

0

2. Exact Gaussian equipartition over the Nphys = 11 physical link modes (3 acoustic + 8 optical)
2
and 32 W (F4 )-equivalent triangles per site (32κ⟨1 − PK3 ⟩ = 11
2 (N − 1)) yields
4 ,K3
cD
=
1

11
=
32

3
32
|{z}

+

acoustic (3/11)

1
4
|{z}

,

1
4
cZ1 = ,
4

(13)

optical (8/11)

phys
verified non-tautologically on finite D4 tori (L = 4, 6) via 64N1mom p̸=0 Tr(HK
(p) Hcont (p)+ ).
3
8
Thus the 3 acoustic modes alone suppress the one-loop plaquette deficit by 3 ≈ 2.667× relative
to Z4 , while the 8 massive optical modes contribute + 14 (matching the entire Z4 value), raising
11 2
11
11
4
the total D4 plaquette deficit to 11
8 = 1.375× Z (⟨1 − PK3 ⟩ = 24 g0 = 4βcont = 24βQMC for

P

4
SU(3)) and the single-link tadpole shift δu0 to 11
6 ≈ 1.833× Z .

3. For the pure 18-square orthogonal plaquette action on D4 , Hsq (0) = 0 identically (verified
explicitly as a 12 × 12 zero matrix in Lean thm06), leaving all 8 optical branches massless—
whereas Hord (0) = 36Popt gaps all 8 optical modes uniformly at 36.
Theorem 6.1 clarifies the empirical coupling scale of 4D SU(3) D4 simulations: the confining
scaling window (⟨PK3 ⟩ ≈ 0.51–0.55, u0 ≈ 0.80–0.82) sits at βQMC ≈ 1.20–1.30, which equals
βcont = 6βQMC ≈ 7.20–7.80—modestly larger than βZ4 ≈ 5.6–5.9, in exact physical agreement with
1
4 ,K3
cD
= 11
1
32 > 4 driven by the 8 optical link modes.
6


Exact Oh Planar 2++ Glueball Algebra on 3D Spatial FCC Slices

7

Fixing any Euclidean time axis µ ∈ {0, 1, 2, 3}, each constant-xµ slice of D4 is a 3D face-centeredcubic (FCC, A3 ) lattice with 6 positive spatial roots per site, 8 elementary 3-link equilateral triangles
(lying in 4 unoriented {111} planes, 2 per plane), 3 elementary 4-link orthogonal squares (lying
in the 3 {100} planes), and 12 elementary 4-link 60◦ rhombuses (3 per {111} plane; 4 per shared
Cartesian axis).
Theorem 7.1 (Exact 48-Element Oh Irrep Decompositions and Quadrupole Decoupling; thm07,
thm08, cert_07, cert_08). Under the 48-element cubic point group Oh (all 10 irreducible characters
verified orthonormal in Lean 4.36.0), the elementary planar loop families on every 3D spatial FCC
slice of D4 decompose exactly as
+
4tri = A+
1 ⊕ T2 ,

−
−
+
8tri = A+
1 ⊕ T2 ⊕ A2 ⊕ T1 ,

(14)

+
3sq = A+
1 ⊕E ,

+
+
+
12rh60 = A+
1 ⊕ E ⊕ T1 ⊕ 2 T2 .

(15)

Furthermore:
1. Every {111} triangle normal n̂ has quadrupole tensor Qij (n̂) = n̂i n̂j − 31 δij with identically
vanishing diagonal (pure T2+ ), whereas every {100} square normal has identically vanishing
off-diagonal (pure E + ).
2. The explicit orthogonal matrices Htri = 12

1 1 1 1
1 1 −1 −1
1 −1 1 −1
1 −1 −1 1

!

and Bsq = diag( √13 , √12 , √16 )


1 1 1
1 −1 0
1 1 −2


block-diagonalize the Oh permutation actions across all 48 group elements and satisfy the exact
P
Schur orthogonality identity M ∈Oh RT + (M ) K RE + (M )⊤ = 0 for every K ∈ R3×2 (verified
2
directly on all 6 standard basis matrices Eab in both SymPy cert_08 and Lean thm08; zero
cross-channel mixing).
+ and have zero overlap
Unlike Z4 —where elementary spatial plaquettes span only A+
1 ⊕E
+
+
++
with T2 —D4 provides direct 3-link planar access to 2 (T2 ) (from triangles), direct 4-link planar
access to 2++ (E + ) (from squares), and a single 4-link planar family (60◦ rhombuses) coupling
++ (E + ), 2++ (T + ), and 1++ (T + ).
simultaneously to 0++ (A+
1 ), 2
2
1

8

Non-Perturbative 4D SU(3) L = 8 QMC: Tadpole Scaling and
0++ /2++ (E + , T2+ ) Glueball Spectrum

We validate Theorems 6.1 and 7.1 non-perturbatively using wrap-free 4D SU(3) Cabibbo–Marinari
heatbath + overrelaxation QMC on L = 8 (2,048 D4 sites, 24,576 links; 8 independent ensembles
totaling 12,255 s wall time on OVH Limburgo). Preflight audits pass at machine precision: 4D gauge
invariance 1.73 × 10−17 , 3D spatial APE gauge invariance 5.41 × 10−16 , and bit-for-bit zero cross-slice
time leakage (0.0). All statistical uncertainties are estimated via blocked jackknife.

8.1

Non-Perturbative Validation of the Continuum-Matched One-Loop Tadpole
Law

Across five pure-K3 ensembles spanning βQMC ∈ {1.20, 1.24, 1.80, 3.00, 5.00}, corresponding to
matched continuum bare couplings βcont = 6βQMC = 6/g02 ∈ {7.20, 7.44, 10.80, 18.00, 30.00} (Table 2
and Fig. 3), the non-perturbative plaquette deficit ⟨1 − PK3 ⟩ and mean-field link factor u0 = ⟨PK3 ⟩1/3
converge monotonically to the exact all-SU(N ) one-loop prediction 1 − 4β11
= 1 − 24β11
of
cont
QMC
Theorem 6.1: the residual higher-loop correction narrows from −3.80% at βcont = 10.80 to −0.99%
at βcont = 18.00 and −0.39% at βcont = 30.00 (u0 = 0.96721(1) vs. 0.96846, −0.13%). Plotted on the
common continuum coupling axis βcont = 6/g02 (Fig. 3), D4 ’s total plaquette deficit sits 1.375× above
2
Z4 ( 4β11
vs. βcont
) directly because of its 8 optical modes, whereas its acoustic-only contribution
cont
3
( 4βcont ) sits 2.67× below Z4 .
7


Table 2: Wrap-free L = 8 SU(3) pure-K3 (wK3 = 1) plaquette and mean-field link tadpole scaling
versus the exact continuum-matched one-loop law ⟨PK3 ⟩1-loop = 1 − 4β11
= 1 − 24β11
and
cont
QMC
u1-loop
= (1 − 4β11
)1/3 of Theorem 6.1.
0
cont
Ensemble (βQMC )

βcont = 6βQMC

Ncfg

⟨PK3 ⟩

1-loop
PK
3

u0 = ⟨PK3 ⟩1/3

u1-loop
0

a2t σ (APE2)

pureK3_b1p20 (1.20)
pureK3_b1p24 (1.24)
pureK3_b1p80 (1.80)
pureK3_b3p00 (3.00)
pureK3_b5p00 (5.00)

7.20
7.44
10.80
18.00
30.00

50
50
40
40
40

0.51594(21)
0.54285(20)
0.71703(17)
0.83880(6)
0.90482(3)

0.61806
0.63038
0.74537
0.84722
0.90833

0.80205(11)
0.81576(10)
0.89505(7)
0.94309(2)
0.96721(1)

0.85181
0.85743
0.90669
0.94624
0.96846

0.1432(11)
0.1156(11)
0.03985(28)
0.01831(12)
0.02236(105)‡

‡

At βcont = 30.0 (βQMC = 5.00) on L = 8, the physical box is deep in the perturbative/deconfined finite-volume
regime; Creutz ratios reflect Coulombic short-distance behavior rather than a confining string tension.

(a) Plaquette Tadpole: Acoustic ( 323 ) + Optical ( 14 ) = 11
32

1.00

D4 total 1-loop: 4β11
(c1 = 11
, 1.375 × ℤ 4)
32
cont

0.5

ℤ 4 total 1-loop: β 2 (c1 = 14 )
3 3
D4 acoustic-only: 4β3 (c1ac = 32
, 8 × ℤ 4)
D4 L = 8 SU(3) QMC ⟨1 − PK ⟩
cont

0.95

0.4

3

0.3
0.2

Mean-field link factor u0

cont

Plaquette deficit ⟨1 − P⟩

(b) Single-Link Tadpole Factor u0 at Matched g02

0.90
0.85
0.80

0.1

D4 1-loop (1 − 4β11
)1/3
cont

ℤ 4 1-loop (1 − β 2 )1/4 (δu0 11/6 × larger on D4)
D4 QMC link tadpole u0 = ⟨PK ⟩1/3
cont

0.0

10

15

20

25

Matched continuum bare coupling βcont = 6/g02 = 6βQMC

0.75

30

3

10

15

20

25

Matched continuum bare coupling βcont = 6/g02 = 6βQMC

30

Figure 3: Non-perturbative L = 8 SU(3) validation of Theorem 6.1 on the matched continuum bare
coupling axis βcont = 6/g02 = 6βQMC : (a) plaquette deficit ⟨1 − PK3 ⟩ vs. exact one-loop D4 total
2
1
3
3
4
ac
( 4β11
, c1 = 11
32 ), Z ( βcont , c1 = 4 ), and D4 acoustic-only ( 4βcont , c1 = 32 ); (b) mean-field link
cont
4

2
tadpole factor u0 = ⟨PK3 ⟩1/3 vs. uZ0 = (1 − βcont
)1/4 .

8.2

++
Multi-Channel 0++ (A+
(T2+ , E + ) Planar Glueball GEVP
1 ) and 2

On five confining L = 8 ensembles (Ncfg = 50 configurations each, separated by 4 compound sweeps
of 1 heatbath + 1 overrelaxation, analyzed with 10-block jackknife of 5 configs = 20 sweeps per block)
comparing pure K3 (wK3 = 1, βQMC ∈ {1.20, 1.24}) against the Symanzik-optimal double-isotropy
∗ = 2/3, β
action (wK
QMC ∈ {1.20, 1.25, 1.30}), we construct three independent 3D APE-smeared
3
spatial FCC variational bases (8 operators per channel) using strictly elementary 3- and 4-link
++ (T + ) (from {111} 3-link triangles and 60◦ rhombuses),
planar loops from Theorem 7.1: 0++ (A+
1 ), 2
2
++
+
and 2 (E ) (from {100} 4-link squares and 60◦ rhombuses). Table 3 and Fig. 4 summarize the
resulting single-step ∆t = 0 → 1 cosh-inverted effective masses, string-tension ratios, and signed
Schur cross-channel checks. (Because signal-to-noise degrades rapidly for 2++ at ∆t ≥ 2 on Ncfg = 50,
we qualify all Table 3 values explicitly as single-step t = 0 → 1 variational effective masses rather
than multi-step ∆t ≥ 2 asymptotic plateaus.)
Three physical observations stand out:
1. Statistically vanishing signed ∆t = 0 T2+ /E + cross-correlator: Across all five ensembles,
the normalized signed ∆t = 0 cross-correlator averaged over all 6 polarization pairs ranges
from −0.0060(76) to +0.0050(78) (all within 0.8σ of zero), consistent with Theorem 7.1. (An
initial tuple-unpacking bug affecting the unsigned RMS diagnostic in the cached JSON has
been fixed in src/verify_cycle14_tensor_glueball_qmc.py and locked by a regression
test; Table 3 reports strictly the audited signed cross-correlator.)
8


Table 3: Wrap-free L = 8 SU(3) multi-channel GEVP effective masses (at meff (0 → 1)), T2+ /E +
√
degeneracy ratios, continuum-normalized ratios m/ σ (using APE2 a2t σ), and normalized ∆t = 0
Schur cross-mixing across all five confining ensembles (50 configs each).
Ensemble
pureK3_b1p20
pureK3_b1p24
magic_b1p20
magic_b1p25
magic_b1p30

a2t σ

at m0++

at m2++ (T2+ )

at m2++ (E + )

mT + /mE +

√
mT + / σ

Schur ⟨T2+ E + ⟩0

0.1432(11)
0.1156(11)
0.6897(158)
0.1411(12)
0.1076(8)

1.663(110)
1.336(151)
1.276(141)
1.398(118)
1.474(118)

1.870(142)
1.588(55)
3.011(269)
1.780(76)
1.728(60)

1.595(45)
1.722(38)
2.376(175)
1.910(155)
1.671(144)

1.173(99)
0.922(46)
1.267(164)
0.932(74)
1.034(75)

4.94(38)
4.67(17)
3.63(32)
4.74(21)
5.27(18)

+0.005(8)
−0.003(10)
−0.006(8)
−0.003(9)
−0.003(9)

2

(b) 0+ + vs. 2+ + (T2+ & E + ) Spectrum Across Ensembles

(a) L = 8 SU(3) Principal Correlators (magic b1p25)
0+ + (A1+ )

100

atm0 (A1+ )
atm2 (T2+ )
atm2 (E + )
++

2+ + (T2+ , 3-link Δ + 60 ∘ )

++

3.0

2+ + (E + , 4-link sq. + 60 ∘ )

Effective mass atmeff(t = 0 → 1)

Normalized GEVP principal correlator λ0(Δt)

2

10−1

10−2

10−3

++

2.5

2.0

1.5

Noise-dominated points with
λ0 ≤ 0 (2+ + at Δt ≥ 3) omitted

10−4

0.0

0.5

1.0

1.5

2.0

2.5

3.0

Euclidean time separation Δt/at

3.5

4.0

K3
b1.20

K3
b1.24

Magic
b1.20

Magic
b1.25

Magic
b1.30

Figure 4: (a) Normalized L = 8 SU(3) variational GEVP principal correlators λ0 (∆t) for 0++ (A+
1 ),
∗ = 2/3,
2++ (T2+ ), and 2++ (E + ) on the scale-matched Symanzik-optimal ensemble magic_b1p25 (wK
3
β = 1.25). (b) Effective masses at meff (0 → 1) across all five confining ensembles showing clean 2++
(T2+ /E + ) degeneracy on the scaling-window ensembles.
2. 2++ (T2+ /E + ) rotational consistency on scale-matched ensembles: At matched
string tension a2t σ ≈ 0.141–0.143 (magic_b1p25 vs. pureK3_b1p20) and a2t σ ≈ 0.108–0.116
∗
(magic_b1p30 vs. pureK3_b1p24), the Symanzik-optimal wK
= 2/3 ensembles yield
3
+
+
m2++ (T2 )/m2++ (E ) = 0.932(74) (0.92σ from 1) and 1.034(75) (0.46σ from 1), compared with 1.173(99) (1.75σ) and 0.922(46) (1.68σ) for pure K3 . Meanwhile, the coarse
strong-coupling ensemble magic_b1p20 (a2t σ = 0.690(16)) shows heavier tensor masses
(at mT + = 3.01(27), at mE + = 2.38(18)) as expected deep in the strong-coupling regime.
2

√
3. Complete m2++ /m0++ and m/ σ ranges across all four scaling-window ensembles:
Across pureK3_b1p20, pureK3_b1p24, magic_b1p25, and magic_b1p30,
√
√
we find m0++ / σ ∈ [3.72(32), 4.49(35)], m2++ (T2+ )/ σ ∈ [4.67(17), 5.27(18)], and
√
m2++ (E + )/ σ ∈ [4.21(12), 5.09(44)], with m2++ (T2+ )/m0++ ∈ [1.125(138), 1.273(98)]
and m2++ (E + )/m0++ ∈ [0.959(65), 1.366(159)] (noting explicitly that on pureK3_b1p20 the
t = 0 → 1 E + ratio 0.959(65) sits within 0.6σ of unity due to finite-sample t = 0 → 1
excited-state overlap, while the other three scaling-window ensembles place both 2++ irreps
cleanly above 0++ ).

9

Machine-Checked Formal Verification and Reproducibility

Every analytical theorem in Sections 2–7 is certified across three independent layers, with explicit
separation of formal scope:
• AST-audited zero-float SymPy (src/verify_zero_float.py): 10/10 certificates pass
9


(cert_01–cert_10), including exact 256-coset Q(i) RG sums (cert_03, cert_04), exact 256coset Q(i) Schur-resolvent b = 4 fluctuation-gap brackets (cert_09), continuum-matched area
4 ,K3
sums and cD
= 11/32 (cert_06), Oh A+
1
2 multiplicativity (cert_07), all-6-basis-matrix
Schur orthogonality (cert_08), and the AST zero-float self-audit (cert_10).
• Standalone zero-import Lean 4.36.0 (lean/D4IteratedBalabanRGAndTensorGlueb
all.lean): 655 lines, SHA-256 d8d795a3fdc98a8f3ea4cbba4540603d92859062003e892b
4981c006d78b4812, compiled with lean -DwarningAsError=true (EXIT=0), zero imports,
zero sorry, zero native_decide, and standard core axioms [propext, Classical.choice,
Quot.sound] only across all 10 theorem modules: end-to-end operator proofs in thm01 (exact
spectral projector + rational contraction on α ∈ (0, 8/3)), thm02 (256-coset Q(i) phase closure,
minimal polynomials, and Moore–Penrose Mface Xface Mface = 5184Mface ), thm05 (all-t 2D
invariant subspace and (7 + 2c)2 − 9(5 + 4c) = 4(1 − c)2 with b = 4 36 > 32), thm06 (explicit
12 × 12 Hsq (0) = 0, Hord (0) = 36Popt , and exact 11/32 tadpole ratios), thm07 (48-element Oh
orthonormal characters, A+
2 homomorphism, and loop decompositions), and thm08 (quadrupole
decoupling, block-diagonalization, and all-6-basis-matrix Schur orthogonality); together with
algebraic/inequality post-checks of the SymPy-derived 256-coset polynomials and resolvent
brackets in thm03, thm04, thm09, and master conjunction thm10.
• Independent float64 & pytest regression (src/verify_auxiliary_numerical.py,
tests/test_verify.py): verifies 24-direction b = 4 isotropy, 44-point b = 4 gap curve, allscale face centers b = 2 . . . 32, non-tautological finite-torus continuum-normalized propagator
phys
sum Tr(HK
Gcont )/64 → 11/32 (splitting into 3/32 acoustic + 1/4 optical), 4D/3D APE
3
gauge invariance (< 10−12 ), bit-for-bit zero time-slice leakage (0.0), and exact blocked jackknife
/ cosh inversion.

10

Scope Boundaries and Open Frontier

All RG theorems in Sections 2–5 are exact for the Abelian/tree-level quadratic fluctuation operator;
extending the b = 4 exact rational Q(i) closure to curved non-Abelian small-field backgrounds
(combining with Balaban’s large-field/small-field induction) remains an active direction. On the
QMC side, L = 8 (N = 2,048 sites) is wrap-free for 3 × 3 loops, while future L = 12 ensembles
will push 2++ effective-mass plateaus to ∆t ≥ 2–3 and determine the continuum m2++ /m0++
extrapolation with sub-percent statistical precision.

References
[1] T. Balaban, Averaging operations for lattice gauge theories, Commun. Math. Phys. 98 (1985),
17–51; Renormalization group approach to lattice gauge field theories I–II, Commun. Math. Phys.
109 (1987), 249–301 and 119 (1988), 243–285.
[2] W. Celmaster, Gauge theories on the body-centered hypercubic lattice, Phys. Rev. D 26 (1982),
2955–2963.
[3] G. P. Lepage and P. B. Mackenzie, On the viability of lattice perturbation theory, Phys. Rev. D
48 (1993), 2250–2264.
[4] C. J. Morningstar and M. J. Peardon, The glueball spectrum from an anisotropic lattice study,
Phys. Rev. D 60 (1999), 034509.
[5] A. Athenodorou and M. Teper, The glueball spectrum of SU(3) gauge theory in 3 + 1 dimensions,
JHEP 11 (2020), 172.

10


[6] L. Eriksson, Global Optical Mass Gap, Exact Degree-8 Three-Gluon Coleman–Weinberg Potential,
∗ = 2/3, and APE-Smeared Wrap-Free L = 8 SU(3) QMC
Unique O(a4 F 4 ) Double-Isotropy at wK
3
on 4D D4 , AIRR.SCIENCE ARR-2026-5MGWGMWQAJ96DR4F (2026).
[7] L. Eriksson, Exact b = 2 Dual-Coset W (F4 ) Triality, Balaban Fluctuation-Field Gap, Tree-Level
O(a2 )-Perfect RG Blocking, and Scale-Matched L = 8 SU(3) Isotropy & 0++ Glueball QMC on
4D D4 , AIRR.SCIENCE ARR-2026-7F4W67VFQW9MS81Q (2026).

11
