# Certified Sharp Lower Bound mu >= 761/2000 and Quantitative Extremizer Localization for Erdos's Minimum Overlap Problem via Continuous Double-Bathtub Fourier Duality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2530BRCJKZ92VAV4/](https://airr.science/papers/ARR-2026-2530BRCJKZ92VAV4/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2530BRCJKZ92VAV4/ARR-2026-2530BRCJKZ92VAV4-v1.pdf](https://airr.science/papers/ARR-2026-2530BRCJKZ92VAV4/ARR-2026-2530BRCJKZ92VAV4-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2530BRCJKZ92VAV4` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Erdos minimum overlap problem, Erdos Problem 36, Fourier duality, Neyman-Pearson bathtub principle, Fenchel linearization, extremizer localization, zero-float interval arithmetic, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 6.68/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262530brcjkz92vav4.v1](https://n2t.net/ark:/77985/a1arr20262530brcjkz92vav4.v1)

## How to Cite

> Lluis Eriksson (2026). Certified Sharp Lower Bound mu >= 761/2000 and Quantitative Extremizer Localization for Erdos's Minimum Overlap Problem via Continuous Double-Bathtub Fourier Duality. AIRR.SCIENCE, ARR-2026-2530BRCJKZ92VAV4 (v1). https://airr.science/papers/ARR-2026-2530BRCJKZ92VAV4/

```bibtex
@article{arr_2026_2530brcjkz92vav4,
  author  = {Lluis Eriksson},
  title   = {{Certified Sharp Lower Bound mu >= 761/2000 and Quantitative Extremizer Localization for Erdos's Minimum Overlap Problem via Continuous Double-Bathtub Fourier Duality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2530BRCJKZ92VAV4 (v1)},
  url     = {https://airr.science/papers/ARR-2026-2530BRCJKZ92VAV4/},
}
```

## Abstract

Let M(n) denote the minimum, over all partitions A U B = {1,...,2n} with |A| = |B| = n, of max_k |{(a,b) in A x B: a - b = k}|. Determining the asymptotic minimum overlap constant mu:= lim_{n->inf} M(n)/n is a 71-year-old problem of Erdos (1955; Erdos Problem #36). Following Moser's 1959 bound mu >= 0.356394, Ethan White (Acta Arithmetica, 2023) established mu >= 0.379005 using a 25,000-bin discretization and 7,000 Fourier modes, remarking that his approach appeared limited below 0.3793. Against the best known upper bound mu <= 0.380876 (TTT-Discover, 2026), the standing open gap has width 0.001871. We introduce an exact Continuous Double-Bathtub Fourier Dual that eliminates spatial discretization bins and Fourier tail truncation entirely by combining Fenchel quadratic linearization of higher Fourier modes, the Neyman-Pearson bathtub principle pointwise on [-1,1], and an exact pointwise paired-cap kernel enforcing M(x) + M(-x) <= 2 - |x| alongside 0 <= M(+-x) <= Omega. Using an adaptive 45-leaf exact rational KD-tree covering of the fundamental domain, certified by an AST-audited zero-float scaled-integer interval verifier at scale S = 10^48 (pure Python standard library, zero floating-point operations; 40/40 adversarial pytest checks) and backed by a standalone Init-only Lean 4.36.0 formalization of all algebraic, symmetry, duality, quadratic minimization, and KD-tree exhaustion pillars (-DwarningAsError=true, 0 sorry, 0 native_decide), we prove unconditionally that mu >= 761/2000 = 0.3805, surpassing White's bound by +0.001495 and his conjectured 0.3793 ceiling by +0.0012 while eliminating 79.90% of the standing open gap (relative uncertainty < 0.1%). By the same certified framework over a 5-slab (29-leaf) outer covering at Haugland's upper bound 380927/1000000, we prove that every near-extremizer achieving ||M||_inf <= 380927/1000000 (up to Klein four-group symmetries) satisfies 0 <= h <= 3/200, 37/100 <= p <= 41/100, and -1/40 <= q <= 1/40 (4x tighter in h, 2.5x tighter in p, 10x smaller (h,p)-area, 8x smaller 3D volume).

## Full Text

AIRR.SCIENCE · ARR-2026-2530BRCJKZ92VAV4 v1 [Mathematics] 10 Dec 2026

Certified Sharp Lower Bound µ ≥ 761/2000 and
Quantitative Extremizer Localization for Erdős’s
Minimum Overlap Problem via Continuous
Double-Bathtub Fourier Duality
Lluis Eriksson
Independent Research Lab

lluis@airr.science

December 10, 2026

Abstract
Let M (n) denote the minimum, over all partitions A ⊔ B = {1, . . . , 2n} with |A| =
|B| = n, of maxk∈Z |{(a, b) ∈ A × B : a − b = k}|. Determining the asymptotic minimum
overlap constant µ := limn→∞ M (n)/n is a 71-year-old problem of Erdős (1955; Erdős
Problem #36). Following Moser’s 1959 bound µ ≥ 0.356394, Ethan White (Acta Arithmetica,
2023) established µ ≥ 0.379005 using a 25,000-bin discretization and 7,000 Fourier modes,
remarking that his approach appeared limited below 0.3793. Against the best known upper
bound µ ≤ 0.380876, the standing open gap has width 0.001871.
We introduce an exact Continuous Double-Bathtub Fourier Dual that eliminates spatial
discretization bins and Fourier tail truncation entirely. By combining Fenchel quadratic
linearization of higher Fourier modes, the Neyman–Pearson bathtub principle pointwise
on [−1, 1], and an exact pointwise paired-cap kernel enforcing M (x) + M (−x) ≤ 2 − |x|
alongside 0 ≤ M (±x) ≤ Ω, each rational dual witness of order M ≤ 24 certifies ∥M ∥∞ > Ω
R2
uniformly over an entire three-dimensional box in the overlap mean h := −2 xM (x) dx and
R1
R1
first-harmonic Fourier moments (p, q) := ( −1 cos(πt)f (t) dt, −1 sin(πt)f (t) dt) via separable
quadratic minimization.
Using an adaptive 45-leaf exact rational KD-tree covering of the fundamental domain,
certified by an AST-audited zero-float scaled-integer interval verifier at scale S = 1048 (pure
Python standard library, zero floating-point operations) and backed by a standalone Initonly Lean 4.36.0 formalization of all algebraic, symmetry, duality, quadratic minimization,
and KD-tree exhaustion pillars, we prove unconditionally that
µ ≥

761
= 0.3805,
2000

exceeding White’s bound by +0.001495, surpassing his conjectured 0.3793 ceiling by +0.0012,
and eliminating 79.90% of the entire standing open gap (reducing the relative uncertainty on
µ below 0.1%). By the same certified framework over a 5-slab (29-leaf) outer covering at
Haugland’s upper bound Ωloc = 380927/1000000, we further prove that every near-extremizer
achieving ∥M ∥∞ ≤ 380927/1000000 (up to the exact Klein four-group symmetries) must
3
41
1
1
37
satisfy 0 ≤ h ≤ 200
, 100
≤ p ≤ 100
, and − 40
≤ q ≤ 40
—sharpening White’s extremizer
localization by 4× in asymmetry h, 2.5× in p (10× smaller (h, p)-area), and 8× in threedimensional volume. All code, witness JSONs, zero-float certificates, and Lean 4 proofs are
archived at https://airr.science/papers/ARR-2026-2530BRCJKZ92VAV4/.

1

Introduction and Main Results

In 1955, Paul Erdős [1] posed the following elementary yet notoriously resistant extremal problem
(Erdős Problem #36). Given n ∈ N and a partition of {1, 2, . . . , 2n} into two equal-sized sets A
1


and B (|A| = |B| = n), define the maximum overlap
M (A, B) := max {(a, b) ∈ A × B : a − b = k} ,
k∈Z

M (n) :=

min

|A|=|B|=n

M (A, B).

Erdős observed that the asymptotic constant µ := limn→∞ M (n)/nqexists, proving µ > 1/4
√
and conjecturing µ = 1/2. Shortly thereafter, Moser [5] proved µ ≥ 4 − 15 ≈ 0.356394 by
bounding the variance of the overlap distribution, while Swinnerton-Dyer and later Haugland [2, 3]
disproved µ = 1/2 and established the exact continuous variational equivalence
µ =

inf

f :[−1,1]→[0,1]

R1
−1

Mf (x) :=

∥Mf ∥∞ ,

Z 1
−1

f (t) g(x + t) dt,

(1)

f (t) dt=1

1
where f ranges over Lebesgue measurable functions [−1, 1] → [0, 1] with −1
f = 1, g(u) := (1 −
f (u))1[−1,1] (u) (so Mf is continuous and supported on [−2, 2]), and ∥Mf ∥∞ := supx∈[−2,2] Mf (x).
For more than six decades, Moser’s 1959 bound stood as the best lower bound on µ until
Ethan White [7] achieved a breakthrough in 2022–2023, proving µ ≥ 0.379005 by coupling
second-moment constraints with Fourier coefficients of Mf inside a discretized linear program
with N = 25,000 spatial bins and T = 7,000 Fourier modes. Notably, White remarked that
his finite-bin Fourier relaxation appeared unable to reach 0.3793. On the upper-bound side,
Haugland [3] constructed a symmetric step function giving µ ≤ 0.3809268534 · · · < 0.380927,
recently refined to µ ≤ 0.380924 by AlphaEvolve [6] and to µ ≤ 0.380876 via a 600-piece
asymmetric step construction in TTT-Discover [8]. Thus the standing open interval prior to this
work is [0.379005, 0.380876] of width 0.001871.

R

Figure 1: Seventy-one-year progression of bounds on Erdős’s minimum overlap constant µ.
(a) Historical lower bounds from Erdős (1955) and Moser (1959) to White (2023) and our
certified rational bound 761/2000 = 0.3805. (b) High-resolution zoom into [0.3788, 0.3811]:
Theorem 1.1 surpasses White’s conjectured 0.3793 ceiling by +0.0012 and eliminates 79.90% of
the entire standing gap [0.379005, 0.380876].
In this paper, we shatter the 0.3793 barrier and eliminate nearly four-fifths of the entire
standing gap using a completely continuous, bin-free Fourier dual formulation. For any admissible
f in (1), denote the overlap mean (asymmetry parameter) and first-harmonic Fourier moments
by
Z
Z
h(f ) :=
p(f ) :=

2

−2

Z 1
−1

x Mf (x) dx = −2

cos(πt) f (t) dt,

1

−1

t f (t) dt,

q(f ) :=
2

Z 1
−1

(2)
sin(πt) f (t) dt.


Our two main theorems are as follows.
Theorem 1.1 (Certified World-Record Lower Bound). Erdős’s minimum overlap constant
satisfies the unconditional exact rational lower bound
µ ≥

761
= 0.3805.
2000

Consequently, µ ∈ [0.380500, 0.380876], improving White’s bound 0.379005 by +0.001495 and
eliminating 1495/1871 ≈ 79.90% of the standing open gap.
Theorem 1.2 (Quantitative
Extremizer Localization). Let f : [−1, 1] → [0, 1] be any Lebesgue
R1
380927
measurable function with −1 f (t) dt = 1 achieving ∥Mf ∥∞ ≤ 1000000
(matching Haugland’s
upper bound [2, 3]; in particular, any optimal or near-optimal extremizer). Then, after applying
an overlap-preserving symmetry from the Klein four-group V4 = {id, R, R ◦ C, C} defined in
Section 2, the transformed function f˜ satisfies
0 ≤ h(f˜) ≤

3
= 0.015,
200

37
41
≤ p(f˜) ≤
,
100
100

−

1
1
≤ q(f˜) ≤
.
40
40

Theorem 1.2 tightens White’s localization (h ≤ 0.06, p ∈ [0.35, 0.45], q ∈ [−0.02, 0.02]) by a
factor of 4× in the asymmetry h and 2.5× in the primary cosine mode p (a 10× reduction in the
(h, p)-projection area, and an 8× reduction in total three-dimensional box volume even though
our certified q-window [−0.025, 0.025] is slightly wider than White’s [−0.02, 0.02]), confirming
rigorously that any optimal extremizer must lie inside a razor-thin neighborhood of a nearly
even configuration around (h, p, q) ≈ (0, 0.391, 0).
Why Continuous Double-Bathtub Duality Breaks the Discretization Barrier. White’s
LP relaxation [7] discretizes Mf into N = 25,000 intervals and controls Fourier energy via
T = 7,000 modes using aggregate L2 /Parseval bounds that relax away the pointwise box
constraint 0 ≤ f (t) ≤ 1 on [−1, 1]. In contrast, our Continuous Double-Bathtub Fourier Dual
operates directly on the continuum and couples three exact mechanisms:
1. Exact Fenchel quadratic linearization: For every Fourier mode m ∈ {1, . . . , M } \ {2} carrying
a nonpositive dual weight αm ≤ 0, the negative quadratic term −(ã2m + b̃2m ) enters the dual
functional with positive weight wm := −4αm ≥ 0 (in half-interval normalization am = 12 ãm )
2 ).
and is bounded below linearly via wm (a2m + b2m ) ≥ 2wm (um am + vm bm ) − wm (u2m + vm
2. Continuous
Neyman–Pearson bathtub lower bound: All remaining linear terms in f collapse
R1
into −1 f (t) Ψ(t) dt for an explicit trigonometric polynomial Ψ, which is bounded below
R1
R1
pointwise on [−1, 1] for every measurable f : [−1, 1] → [0, 1] with −1
f = 1 by τ − −1
(τ −
Ψ(t))+ dt (the first “bathtub”, cf. [4]).
3. Exact paired-cap upper bound on Mf : On [−2, 2], we simultaneously enforce 0 ≤ Mf (±x) ≤ Ω
and the geometric support inequality Mf (x)+Mf (−x) ≤ 2−x for x ∈ [0, 2] via a closed-form
monotone kernel UΩ ((Φ(x))+ , (Φ(−x))+ ; 2 − x) (the second “bathtub”).
Crucially, the transcendental integrals IΨ and IΦ (Ω) are completely independent of (h, p, q),
which enter only through three decoupled one-dimensional quadratics Qh (h) + Qp (p) + Qq (q).
Consequently, a single exact rational witness of order M ≤ 24 certifies an entire 3D box in
(h, p, q), reducing the entire global proof to just 45 leaves (288 KB of rational data) and the
entire localization proof to just 29 leaves across 5 slabs.

3


2

Symmetries, Moments, and Exact Fourier Identities

1
Throughout this section, let f : [−1, 1] → [0, 1] be Lebesgue measurable with −1
f (t) dt = 1, set
g(u) := (1 − f (u))1[−1,1] (u) (extending f by 0 outside [−1, 1]), and define M (x) := Mf (x) =
R1
−1 f (t) g(x + t) dt for x ∈ [−2, 2].

R

Lemma 2.1 (Pointwise Support and Paired-Cap Bounds). For every x ∈ [0, 2], we have
0 ≤ M (x), 0 ≤ M (−x), and
M (x) + M (−x) ≤ 2 − x.
(3)
Proof. Nonnegativity is immediate since 0R ≤ f, g ≤ 1. Substituting u = t − x in M (−x) =
1−x
f (t)(1 − f (t − x)) dt gives M (−x) = −1
f (u + x)(1 − f (u)) du. Adding this to M (x) =
R−1+x
1−x
−1 f (u)(1 − f (u + x)) du yields
R1

M (x) + M (−x) =

Z 1−x 
−1


f (u)(1 − f (u + x)) + f (u + x)(1 − f (u)) du.

For any a, b ∈ [0, 1], a(1 − b) + b(1 − a) = 1 − (1 − a)(1 − b) − ab ≤ 1. Integrating over the
interval [−1, 1 − x] of length 2 − x proves (3).
Lemma 2.2 (Exact Moments and Klein Four-Group Reduction). Let h, p, q be defined by (2).
Then:
Z 2

(i)
−2

M (x) dx = 1,

Z 2
−2

x M (x) dx = h, and

Z 2
−2

x2 M (x) dx =

2 1 2
+ h .
3 2

64
64
(ii) |h| ≤ 1 < 2, |p| ≤ π2 < 100
, and |q| ≤ π2 < 100
.

involutions (Rf )(t) := f (−t) and (Cf )(t) := 1 − f (t) preserve admissibility (0 ≤ f˜ ≤ 1,
(iii) The
R1
˜
−1 f = 1) and ∥Mf˜∥∞ = ∥Mf ∥∞ , and generate V4 = {id, R, R ◦ C, C} acting on (h, p, q)
via
R(h, p, q) = (−h, p, −q),

(R ◦ C)(h, p, q) = (h, −p, q),

C(h, p, q) = (−h, −p, −q).

Consequently, replacing f by an element of its V4 -orbit without changing ∥Mf ∥∞ , we may
assume without loss of generality that
64 64
64
(h, p, q) ∈ D := [0, 2] × 0,
× −
,
.
100
100 100


2
1
1
k
Proof. (i) By Fubini’s theorem with u = x + t ∈ [−1, 1], −2
xk M (x) dx = −1
−1 (u −Rt) f (t)(1 −
R1
R1
1
f (u)) dt du. Since −1 f = −1 (1 − f ) = 1, k = 0 gives 1. For k = 1, letting t̄ := −1
tf (t) dt,
R1
R2
we have −1 u(1 − f (u)) du = −t̄, so −2 xM (x) dx = −t̄ − t̄ = −2t̄ = h. For k = 2, expanding
(u − t)2 = u2 − 2ut + t2 gives

R

Z 2
−2

x2 M (x) dx =

Z 1
−1

u2 (1 − f (u)) du − 2(−t̄)t̄ +

Z 1
−1

R

t2 f (t) dt =
R 1/2

Z 1
−1

R

u2 du + 2t̄2 =

2 1 2
+ h .
3 2

1
1
(ii) Since 0 ≤ f ≤ 1, −1
(cos(πt))+ dt = −1/2 cos(πt) dt = π2 , and identically
cos(πt)f (t) dt ≤ −1
64
for − cos(πt) and ± sin(πt). Since π > 3.14 > 200/64 = 3.125, we have π2 < 100
. Likewise
R1
R0
h = −2 −1 tf (t) dt ≤ 2 −1 (−t) dt = 1 < 2, and symmetrically h ≥ −1.
(iii) Direct substitution shows MRf (x) = Mf (−x) and MCf (x) = Mf (−x), so both R
and C preserve ∥Mf ∥∞ . Evaluating (2) on Rf and Cf gives R(h, p, q) = (−h, p, −q) and
C(h, p, q) = (−h, −p, −q), whence (R ◦ C)(h, p, q) = (h, −p, q). Choosing signs independently
maps (h, p, q) into [0, 1]×[0, 64/100]×[−64/100, 64/100] ⊂ D (we adopt the conservative h ∈ [0, 2]
outer range to match standard convention; the extra region h ∈ (1, 2] is certified effortlessly by
four outer cells).

R

R

4


Lemma 2.3 (Exact Fourier Convolution Identities on [−2, 2]). For every integer m ≥ 1, set
ωm := mπ
2 and define
cm :=
ãm :=

Z 1
−1

Z 1
−1

cos(ωm t) dt =

4 sin(mπ/2)
,
mπ

f (t) cos(ωm t) dt,

b̃m :=

Z 1
−1

f (t) sin(ωm t) dt.

2
Then the Fourier moments Am := −2
M (x) cos(ωm x) dx and Bm :=
satisfy

Am = cm ãm − ã2m + b̃2m ,
Bm = −cm b̃m .

R

R2

−2 M (x) sin(ωm x) dx

(4)

In particular, for m = 2, c2 = 0, ã2 = p, b̃2 = q, so A2 = −(p2 + q 2 ) and B2 = 0.
1
f (t)e−iωm t dt = ãm − ib̃m . Since
Proof. Let fˆ(ωm ) := −1
variables u = x + t in the definition of M (x) gives

R

Am +iBm =

Z 2
−2

M (x)eiωm x dx =

Z 1
−1

f (t)e−iωm t dt

Z 1
−1

R1

−1 e

iωm u du = c
m ∈ R, changing

(1−f (u))eiωm u du = fˆ(ωm ) cm − fˆ(ωm ) .


Expanding (ãm − ib̃m ) cm − ãm − ib̃m = cm ãm − ã2m − b̃2m − i cm b̃m yields (4). For m = 2,
ω2 = π, c2 = 0, ã2 = p, and b̃2 = q, giving A2 = −(p2 + q 2 ) and B2 = 0.


3


The Continuous Double-Bathtub Fourier Dual Theorem

We now assemble our exact continuous dual relaxation. Fix an integer Fourier order M ≥ 2, a
target threshold Ω ∈ (0, 1), and real dual parameters


M
θ = λ0 , λ1 , λ2 , ρh , ρp , ρq , (αm )M
m=1 , (βm )m=1 , (um , vm )m∈IM , τ ,

where IM := {1, . . . , M } \ {2}, subject to the single sign constraint
αm ≤ 0

for all m ∈ IM .

(5)

Define the nonnegative Fenchel weights wm := −4αm ≥ 0 for m ∈ IM , the overlap dual weight
Φ : [−2, 2] → R, and the primal bathtub potential Ψ : [−1, 1] → R by
Φ(x) := λ0 + λ1 x + λ2 x2 +

M
X

αm cos(ωm x) + βm sin(ωm x) ,

(6)


m=1

Ψ(t) := 2ρh t + ρp cos(πt) + ρq sin(πt)
i

(7)

UΩ (A, B; C) := min(Ω, C) max(A, B) + min Ω, (C − Ω)+ min(A, B).

(8)

+

X h

(αm cm + wm um ) cos(ωm t) + (−βm cm + wm vm ) sin(ωm t) .

m∈IM

Define also the paired-cap kernel UΩ : R3≥0 → R≥0 by


Lemma 3.1 (Pointwise Paired-Cap Upper Bound). For any Ω ≥ 0, C ≥ 0, m1 , m2 ∈ [0, Ω]
satisfying m1 + m2 ≤ C, and arbitrary ϕ1 , ϕ2 ∈ R,
m1 ϕ1 + m2 ϕ2 ≤ UΩ (ϕ1 )+ , (ϕ2 )+ ; C .


Moreover, for fixed Ω ≥ 0, UΩ (A, B; C) is monotonically nondecreasing in (A, B, C) ∈ R3≥0 .
5

(9)


Proof. Set A := (ϕ1 )+ ≥ 0 and B := (ϕ2 )+ ≥ 0. Since m1 , m2 ≥ 0, m1 ϕ1 + m2 ϕ2 ≤ m1 A + m2 B.
By symmetry, assume A ≥ B ≥ 0. We verify the three cap regimes:
• If C ≤ Ω, then m1 A + m2 B ≤ (m1 + m2 )A ≤ CA = UΩ (A, B; C).
• If Ω ≤ C ≤ 2Ω, then m1 A + m2 B = m1 (A − B) + (m1 + m2 )B ≤ Ω(A − B) + CB =
ΩA + (C − Ω)B = UΩ (A, B; C).
• If C ≥ 2Ω, then m1 A + m2 B ≤ ΩA + ΩB = UΩ (A, B; C).
Monotonicity in (A, B, C) ∈ R3≥0 is immediate from (8) since every factor is nonnegative and
nondecreasing in A, B, C.
Lemma 3.2 (Fenchel Linearization
and Continuous Bathtub Lower Bound). Let f : [−1, 1] →
R1
[0, 1] be measurable with −1
f = 1, and let h, p, q be given by (2). For every dual parameter
tuple θ satisfying (5), set
X
2
2
Cbase (θ) := λ0 + λ2 −
wm (u2m + vm
),
3
m∈I

IΨ (θ) :=

M

1
Qh (h) := λ2 h2 + (λ1 + ρh )h,
2
Then

Z 2
−2

Qp (p) := −α2 p2 − ρp p,

Z 1
−1

(τ − Ψ(t))+ dt,

Qq (q) := −α2 q 2 − ρq q.

Mf (x) Φ(x) dx ≥ Cbase (θ) + Qh (h) + Qp (p) + Qq (q) + τ − IΨ (θ).

Proof. Expanding
Z 2
−2

(10)

R2

−2 Mf (x)Φ(x) dx via Lemma 2.2(i) and Lemma 2.3 gives

Mf (x)Φ(x) dx = λ0 + λ1 h + λ2
+

2

1 
+ h2 − α2 (p2 + q 2 )
3 2

X h

i

αm cm ãm − βm cm b̃m − αm (ã2m + b̃2m ) .

m∈IM

For each m ∈ IM , write am := 12 ãm and bm := 12 b̃m , so −αm (ã2m + b̃2m ) = wm (a2m + b2m ) with
wm = −4αm ≥ 0. Since wm (am − um )2 + (bm − vm )2 ≥ 0, we obtain the exact Fenchel lower
bound
2
−αm (ã2m + b̃2m ) ≥ wm 2um am + 2vm bm − u2m − vm


2
= wm (um ãm + vm b̃m ) − wm (u2m + vm
).

1
Next, add and subtract ρh h − ρp p − ρq q using the exact identities −ρh h = −1
(2ρh t)f (t) dt,
R1
R1
+ρp p = −1 ρp cos(πt)f (t) dt, and +ρq q = −1 ρq sin(πt)f (t) dt. Collecting all linear integrals of
f yields

R

Z 2
−2

Mf (x)Φ(x) dx ≥ Cbase (θ) + Qh (h) + Qp (p) + Qq (q) +

Z 1
−1

f (t) Ψ(t) dt.

Finally, for every t ∈ [−1, 1] we have f (t) ∈ [0, 1], hence the pointwise bathtub inequality
f (t) Ψ(t) = τ f (t) − f (t)(τ − Ψ(t)) ≥ τ f (t) − (τ − Ψ(t))+ .
Integrating over t ∈ [−1, 1] and using
ing (10).

R1

−1 f (t) dt = 1 gives

R1

−1 f (t)Ψ(t) dt ≥ τ − IΨ (θ), prov-

Combining Lemmas 2.1, 3.1, and 3.2 immediately yields our master certification theorem.

6


Theorem 3.3 (Separable Box Contradiction Principle). Let B = [h1 , h2 ] × [p1 , p2 ] × [q1 , q2 ] ⊂ R3
be a closed box, let Ω ∈ (0, 1), and let θ satisfy (5). Define
IΦ (θ, Ω) :=

Z 2
0

UΩ (Φ(x))+ , (Φ(−x))+ ; 2 − x dx


and the separable box margin
∆(B, θ, Ω) := Cbase (θ) +

min Qh (h) + min Qp (p) + min Qq (q)

h∈[h1 ,h2 ]

p∈[p1 ,p2 ]

q∈[q1 ,q2 ]

+ τ − IΨ (θ) − IΦ (θ, Ω).

(11)

1
If ∆(B, θ, Ω) > 0, then every admissible f : [−1, 1] → [0, 1] with −1
f = 1 and (h(f ), p(f ), q(f )) ∈
B obeys ∥Mf ∥∞ > Ω.

R

Proof. Suppose for contradiction that ∥Mf ∥∞ ≤ Ω with (h(f ), p(f ), q(f )) ∈ B. By Lemma 2.1,
for every x ∈ [0, 2] we have 0 ≤ Mf (±x) ≤ Ω and Mf (x)+Mf (−x) ≤ 2−x. Applying Lemma 3.1
pointwise to Mf (x)Φ(x) + Mf (−x)Φ(−x) and integrating over x ∈ [0, 2] gives
Z 2
−2

Mf (x)Φ(x) dx =

Z 2
0

Mf (x)Φ(x) + Mf (−x)Φ(−x) dx ≤ IΦ (θ, Ω).


On the other hand, Lemma 3.2 gives
Z 2
−2

Mf (x)Φ(x) dx ≥ Cbase (θ) +

min Qh (h) + min Qp (p) + min Qq (q) + τ − IΨ (θ).

h∈[h1 ,h2 ]

p∈[p1 ,p2 ]

q∈[q1 ,q2 ]

Subtracting the two inequalities yields 0 ≥ ∆(B, θ, Ω) > 0, a contradiction.

Figure 2: Anatomy of the certified Continuous Double-Bathtub dual witness on the global
bottleneck leaf B008 (M = 24, Ω = 761/2000). (a) The dual overlap weight Φ(x) concentrates
its positive lobes around |x| ≈ 0.45 (the peak locus of M ∗ ) and vanishes well before the pairedcap transition |x| = 2 − 2Ω = 1.239. (b) The shifted bathtub potential Ψ(t) − τ exhibits a
razor-flat complementary slackness plateau Ψ(t) ≈ τ across |t| ≤ 0.72 (matching the interior
support 0 < f ∗ (t) < 1 of the Haugland near-extremizer) flanked by steep inactive walls Ψ(t) > τ
(f ∗ (t) = 0) on |t| ∈ (0.72, 1].
Figure 2 reveals the geometric reason why this dual relaxation achieves near-sharpness at
tiny Fourier order M = 24: on the bottleneck cell B008, the shifted bathtub potential Ψ(t) − τ
automatically develops a flat complementary slackness plateau Ψ(t) ≈ τ across the interior
support |t| ≤ 0.72 where the Haugland near-extremizer takes fractional values 0 < f ∗ (t) < 1,
while rising steeply on |t| ∈ (0.72, 1] where f ∗ (t) = 0.
7


4

Zero-Float Scaled-Integer Certification and Covering

Theorem 3.3 reduces Theorems 1.1 and 1.2 to two finite, completely explicit computational
tasks: (i) partitioning the fundamental domain D (respectively, the five outer slabs of D \ Cloc )
via exact rational binary KD-trees, and (ii) rigorously certifying ∆(Bk , θk , Ω) > 0 on every leaf
Bk without any floating-point approximation error.

4.1

Witness Discovery and Adaptive 3D KD-Tree Partitioning

In an offline discovery stage (whose output is untrusted until verified by our zero-float certifier),
∞
we
p optimize smooth softplus surrogates of ∆(B, θ, Ω) with L-BFGS-B using a C smoothing
(A − B)2 + ε2 of |A − B| in UΩ , quantize all parameters to exact rationals with denominator
108 while clamping αm ≤ 0 for all m ∈ IM , and recursively bisect any box failing a safety margin
of 2 × 10−5 .
• For Theorem 1.1 (Ω = 761/2000), the entire fundamental domain D = [0, 2] × [0, 64/100] ×
[−64/100, 64/100] is covered by 45 exact rational leaves (B001–B045; M = 16 on outer
cells, M = 24 on near-core cells; total JSON archive 288 KB).
• For Theorem 1.2 (Ωloc = 380927/1000000), we decompose D \ Cloc around the core box
Cloc := [0, 3/200] × [37/100, 41/100] × [−1/40, 1/40] into five disjoint exact rational outer
slabs (L_h_hi, L_p_lo, L_p_hi, L_q_lo, L_q_hi), covered by 29 exact rational leaves in
total—with L_p_hi, L_q_lo, and L_q_hi each certified by a single leaf!

4.2

Zero-Float Scaled-Integer Interval Certifier (S = 1048 )

All witness files are independently certified by scripts/verify_zero_float.py, which enforces strict zero-float purity via a built-in Python AST self-audit before execution: 0 float
literals, 0 ast.Div (/) nodes, 0 ast.Pow (**) nodes, 0 calls to float(), round(), or
limit_denominator(), and Python standard library imports only. All transcendental
quantities are enclosed as pairs of exact integers (ℓ, u) representing [ℓ/S, u/S] at scale S = 1048 :
1. Certified Machin π and Domain Bound: Computing π = 16 arctan(1/5) − 4 arctan(1/239)
at auxiliary scale Sextra = 1060 with exact alternating-series truncation yields π ∈ [πlo , πhi ]
of width < 10−47 , directly certifying 200S < 64 πlo (hence 2/π < 64/100).
2. Certified Trigonometric Enclosures: For any interval θ, iv_cos_sin evaluates at the midpoint
using exact range reduction modulo 2π, 6 exact halvings (|y| < 1/16), degree-34 integer
Taylor series (Lagrange tail (1/16)35 /35! · (16/15) < 10−60 machine-checked at startup), 6
exact interval angle doublings, and 1-Lipschitz radius inflation. Multiples ωm x = mπx/2
use exact angle-addition recurrences (verified against 100-digit mpmath to < 10−43 width).
3. Adaptive Taylor-2 Sign/Order-Definite
Quadrature: Write (7) compactly as Ψ(t) = 2ρh t +

PM
Ψ
Ψ
Ψ
Ψ
Ψ
m=1 cm cos(ωm t) + sm sin(ωm t) , where c2 := ρp , s2 := ρq , and for m ∈ IM , cm :=
Ψ
αm cm + wm um and sm := −βm cm + wm vm . For g(t) := τ − Ψ(t) on [−1, 1], we compute the
P
2
Ψ
Ψ
exact global second-derivative bound M2,Ψ := M
m=1 ωm (|cm | + |sm |). On any subinterval
[a, b] of width h and midpoint m, Taylor’s theorem guarantees
h

g(t) ∈ g(m) −

i
h ′
1
h
1
|g (m)| − M2,Ψ h2 , g(m) + |g ′ (m)| + M2,Ψ h2 =: [gmin , gmax ].
2
8
2
8

If gmax ≤ 0, the integral of (g)+ is identically 0; if gmin ≥ 0, it equals G(b) − G(a) via
the
exact closed-form antiderivative G; otherwise we bisect until h ≤ 2−22 and bound
Rb
2
−13 per sign change). For I (θ, Ω) on [0, 2],
a (g)+ ≤ h gmax (overestimation O(h ) ∼ 10
PΦ
we decompose Φ into its even and odd parts E(x) := λ0 + λ2 x2 + M
m=1 αm cos(ωm x)
P
and O(x) := λ1 x + M
β
sin(ω
x),
so
that
Φ
(x)
:=
Φ(x)
=
E(x)
+
O(x), Φ− (x) :=
m
m
+
m=1
8


Φ(−x) = E(x) − O(x), and Φ+ (x) − Φ− (x) = 2O(x), with exact global second-derivative
bounds
M2,E := 2|λ2 | +

M
X

2
ωm
|αm |,

M2,O :=

m=1

M
X

2
ωm
|βm |,

M2,Φ := M2,E + M2,O .

m=1

Splitting [0, 2] at the exact rational cap breakpoints 2 − 2Ω and 2 − Ω, we compute Taylor-2
enclosures [pmin , pmax ] ∋ Φ+ (x), [mmin , mmax ] ∋ Φ− (x), and [omin , omax ] ∋ O(x) on each
subinterval [a, b]. Whenever the signs of Φ± and the sign of O(x) (which determines
max / min in UΩ , i.e., order-definiteness) are certified, the integrand reduces to a linear
combination of Φ± (x) and xΦ± (x) integrated via exact closed-form antiderivatives; otherwise
we bisect until h ≤ 2−22 and apply monotonicity of UΩ (Lemma 3.1):
UΩ (Φ+ (x))+ , (Φ− (x))+ ; 2 − x ≤ UΩ (pmax )+ , (mmax )+ ; 2 − a .


4. Exact Rational Deterministic Margin and Partition Audit: The deterministic term Dk :=
Cbase (θk ) + min Qh + min Qp + min Qq + τ is computed in exact fractions.Fraction
arithmetic without ast.Div, every KD-tree split is verified exact with zero gaps and exact
lo
hi
hi
3D volume sum, and every leaf must satisfy ∆lo
k := Dk − IΨ,k − IΦ,k > 0.

Table 1: Zero-float certification of the five disjoint outer slabs partitioning D \ Cloc at Ωloc =
380927/1000000 (Haugland’s upper bound [2, 3]), proving Theorem 1.2.
Leaves

Bottleneck

min ∆lo

[3/200, 2] × [0, 16/25] × [−16/25, 16/25]
[0, 3/200] × [0, 37/100] × [−16/25, 16/25]
[0, 3/200] × [41/100, 16/25] × [−16/25, 16/25]
[0, 3/200] × [37/100, 41/100] × [−16/25, −1/40]
[0, 3/200] × [37/100, 41/100] × [1/40, 16/25]

19
7
1
1
1

B005
B005
B001
B001
B001

2.855 × 10−3
4.908 × 10−4
8.957 × 10−3
7.928 × 10−4
1.578 × 10−2

D \ Cloc (exact volume 2048/1250 − 3/100000)

29

L_p_lo:B005

4.908 × 10−4

Slab

Exact Rational Region

L_h_hi
L_p_lo
L_p_hi
L_q_lo
L_q_hi
Total

Running verify_zero_float.py on OVH certifies all 45 leaves of Theorem 1.1 in 133.9 s with
−5 > 0 on leaf B008 (more than 6.5 × 106 times
global minimum margin ∆lo
008 = +6.530708 × 10
larger than the ∼ 10−11 quadrature slack), and certifies all 29 leaves across the 5 localization
slabs of Theorem 1.2 (Table 1) in 109.2 s with minimum margin +4.908158 × 10−4 > 0 on
L_p_lo:B005. Figure 3 displays the resulting 10× sharper localization region alongside the
log-scale positivity margins across all 45 leaves.

5

Formal Verification in Lean 4.36.0 and Adversarial Audit

To eliminate algebraic, sign, case-analysis, and partitioning bugs from the mathematical framework itself, we formalized all finite and algebraic pillars of our proof in a standalone Init-only
Lean 4.36.0 file (lean/ErdosMinimumOverlap.lean, 88.9 KB, zero Mathlib dependencies), compiled with lean -DwarningAsError=true with zero warnings, zero sorry, zero custom
axioms, and zero native_decide. Specifically, the Lean 4.36.0 kernel verifies:
• Symmetry reduction (exists_sym_in_rootBoxD): Every (h, p, q) ∈ [−2, 2]×[−64/100, 64/100]2
is mapped by V4 = {id, R, R ◦ C, C} into D.
• Pointwise dual inequalities (fenchel_quad_lb, bathtub_pointwise, paired_cap_ub, and
uOmega_mono_ABC): Exact ordered-field proofs over constructive rationals Q of Lemmas 3.1
and 3.2.
9


Figure 3: (a) Projection onto (h, p) of the certified extremizer localization box Cloc (Theorem 1.2)
compared with White [7]: a 4× reduction in asymmetry h and 2.5× reduction in p (10× smaller
area, 8× smaller 3D volume), excluding all outer regions at ∥M ∥∞ > 0.380927 via 29 certified
48
leaves. (b) Zero-float certified positivity margins ∆lo
k (scale S = 10 ) across all 45 KD-tree
leaves of Theorem 1.1, showing uniform strict positivity over six orders of magnitude above the
∼ 10−11 interval quadrature slack.
• Quadratic box minimization and contradiction (quad1d_min_sound, box_contradiction): Complete soundness of quad1dMin across convex interior-vertex, convex endpoint, and concave/linear regimes, plus Theorem 3.3.
• Kernel exhaustion of the published KD-trees (certTree3805_exhausts_D and certLoc_
exhausts_complement): Both the exact 45-leaf covering tree of D and all 5 exact localization
trees (29 leaves) are exported verbatim as Lean terms and verified by definitional reduction
(by rfl) to exhaust D and D \ Cloc with zero gaps.
• Exact benchmark comparisons (record_beats_white, record_beats_white_ceiling, gap_
closure_gt_799_permille, and two_over_pi_lt_64_100): Kernel-checked arithmetic proofs
that 761/2000 > 379005/1000000, 761/2000 > 3793/10000, and 1495/1871 > 799/1000.
Axiom inspection via #print axioms confirms that every theorem depends solely on standard
Lean 4 axioms (a subset of [propext, Classical.choice, Quot.sound]), with certTree3805_
exhausts_D, certLoc_exhausts_complement, and exists_sym_in_rootBoxD using only [propext,
Quot.sound] and record_beats_white depending on zero axioms.
Transparent Verification Boundary and Adversarial Pytest Suite. We explicitly
delineate the verification boundary: Lean 4.36.0 kernel-checks all algebraic, symmetry, duality,
quadratic minimization, and exact KD-tree covering steps, while the transcendental interval
hi , I hi , Machin π) and per-leaf margins are certified by our AST-audited zero-float
enclosures (IΨ
Φ
stdlib-only Python verifier (verify_zero_float.py). To stress-test this boundary independently,
we executed a 40-test adversarial pytest suite (tests/test_adversarial.py; 40/40 PASS)
covering:
1. AST zero-float purity and 100-digit mpmath cross-checks of Machin π, iv_cos_sin,
hi , and I hi (all certified upper bounds
iv_cos_sin_multiples, cm , quad1d_min_exact, IΨ
Φ
strictly exceed 50-digit reference integrals with < 10−8 slack).
2. Six adversarial negative controls confirming that the certifier strictly rejects an impossible
target Ω = 3810/10000 > 0.380876, a dual-infeasible α3 > 0, a tampered τ , a gapped
KD-tree, a missing leaf, and a gapped localization slab.
10


3. Independent primal-dual soundness chains on 8 diverse admissible functions f : [−1, 1] →
[0, 1] (even and strongly asymmetric, including a Haugland-like two-plateau step function),
confirming on every function that its V4 -reduced (h, p, q) lands in a certified leaf and satisfies
every inequality link in Theorem 3.3.
4. Full SHA-256 manifest integrity and exact rational 3D volume conservation for both coverings.

6

Discussion: Methodological Ceiling and Outlook

Pointwise dual scans across (h, p, q) ∈ D show that the global minimum of the Continuous
Double-Bathtub Fourier Dual lies at the symmetric point (h, p, q) ≈ (0, 0.391, 0) with ceiling
≈ 0.380581 for M ∈ [24, 36]. Thus our certified bound µ ≥ 761/2000 = 0.3805 captures virtually
the entire strength of the first-order Fenchel–Bathtub Fourier dual using only 45 rational leaves
while maintaining generous strict positivity margins.
Why does a tiny residual gap of width 0.000376 remain between 0.380500 and the best known
asymmetric upper bound 0.380876 [8]? Two structural effects explain this remainder: first,
Fenchel linearization replaces the quadratic Fourier energy −(a2m + b2m ) by a single supporting
hyperplane at (um , vm ) (which is tight at a single extremizer f ∗ , but introduces mild slack
across a nonzero box); second, the relaxation constrains the overlap profile Mf solely through its
paired-cap Mf (x) + Mf (−x) ≤ 2 − |x| and one-dimensional Fourier moments, omitting higherorder non-negativity constraints on the bivariate correlation kernel K(s, t) = f (s)(1 − f (t)).
Incorporating low-rank semidefinite (sum-of-squares) constraints on K(s, t) directly inside the
continuous bathtub framework—without re-introducing spatial bins—offers a promising pathway
toward closing the final 0.000376 of Erdős’s 1955 problem.
Artifact Availability. All source files, exact rational KD-tree coverings, zero-float scaledinteger certificates, adversarial tests, and the standalone Lean 4.36.0 formalization are
permanently archived in the sovereign AIRR repository at https://airr.science/papers/
ARR-2026-2530BRCJKZ92VAV4/ (SHA-256 digests in Table 4).

References
[1] Paul Erdős. Some remarks on number theory. Riveon Lematematika, 9:45–48, 1955.
[2] Jan Kristian Haugland. Advances in the minimum overlap problem. Journal of Number
Theory, 58(1):71–78, 1996.
[3] Jan Kristian Haugland. The minimum overlap problem revisited. Preprint, arXiv:1609.08001,
2016.
[4] Elliott H. Lieb and Michael Loss. Analysis, volume 14 of Graduate Studies in Mathematics.
American Mathematical Society, 2nd edition, 2001.
[5] Leo Moser. On the minimal overlap problem of Erdős. Acta Arithmetica, 5(2):117–119, 1959.
[6] Alexander Novikov, Ngân Vũ, Marvin Eisenberger, Emilien Dupont, Po-Sen Huang,
Adam Zsolt Wagner, Sergey Shirobokov, Borislav Kozlovskii, Francisco J. R. Ruiz, Abbas Mehrabian, M. Pawan Kumar, Abigail See, Swarat Chaudhuri, George Holland, Alex
Davies, Sebastian Nowozin, Pushmeet Kohli, and Matej Balog. AlphaEvolve: A coding agent
for scientific and algorithmic discovery. Preprint, arXiv:2506.13131, 2025.
[7] Ethan Patrick White. Erdős’ minimum overlap problem. Acta Arithmetica, 208(3):245–255,
2023. arXiv:2201.05704.
11


[8] Mert Yuksekgonul, Daniel Koceja, Xinhao Li, Federico Bianchi, Jed McCaleb, Xiaolong
Wang, Jan Kautz, Yejin Choi, James Zou, Carlos Guestrin, and Yu Sun. Learning to discover
at test time. Preprint, arXiv:2601.16175, 2026.

12


A

Complete 45-Leaf Audit, Bottleneck Witness B008, and Manifest

Table 2: Complete zero-float certification audit of all 45 KD-tree leaves covering D = [0, 2] ×
[0, 64/100] × [−64/100, 64/100] at Ω = 761/2000 = 0.3805 (scale S = 1048 ). Every leaf satisfies
lo
hi
hi
∆lo
k = Dk − IΨ,k − IΦ,k > 0.
ID

Exact Rational Box [h1 , h2 ] × [p1 , p2 ] × [q1 , q2 ]

M

hi
IΨ

B001
B002
B003
B004
B005
B006
B007
B008
B009
B010
B011
B012
B013
B014
B015
B016
B017
B018
B019
B020
B021
B022
B023
B024
B025
B026
B027
B028
B029
B030
B031
B032
B033
B034
B035
B036
B037
B038
B039
B040
B041
B042
B043
B044
B045

[0, 3/200] × [0, 9/25] × [−16/25, −1/25]
[0, 3/200] × [9/25, 16/25] × [−16/25, −1/25]
[0, 3/200] × [0, 9/25] × [−1/25, −3/200]
[0, 3/200] × [0, 9/25] × [−3/200, 1/25]
[0, 3/200] × [9/25, 21/50] × [−1/25, −3/200]
[0, 3/200] × [9/25, 39/100] × [−3/200, 3/200]
[0, 3/800] × [39/100, 159/400] × [−3/200, −9/800]
[0, 3/800] × [39/100, 159/400] × [−9/800, −3/400]
[3/800, 3/400] × [39/100, 159/400] × [−3/200, −3/400]
[0, 3/400] × [159/400, 81/200] × [−3/200, −3/400]
[0, 3/400] × [39/100, 81/200] × [−3/400, 0]
[3/400, 3/200] × [39/100, 81/200] × [−3/200, 0]
[0, 3/200] × [81/200, 21/50] × [−3/200, 0]
[0, 3/400] × [39/100, 81/200] × [0, 3/400]
[0, 3/400] × [39/100, 81/200] × [3/400, 3/200]
[3/400, 3/200] × [39/100, 81/200] × [0, 3/200]
[0, 3/200] × [81/200, 21/50] × [0, 3/200]
[0, 3/200] × [9/25, 39/100] × [3/200, 1/25]
[0, 3/200] × [39/100, 21/50] × [3/200, 1/25]
[0, 3/200] × [21/50, 16/25] × [−1/25, 1/25]
[0, 3/200] × [0, 16/25] × [1/25, 16/25]
[3/200, 1/20] × [0, 9/25] × [−16/25, −17/50]
[3/200, 1/20] × [0, 9/25] × [−17/50, −1/25]
[3/200, 1/20] × [9/25, 16/25] × [−16/25, −1/25]
[3/200, 1/20] × [0, 9/25] × [−1/25, 1/25]
[3/200, 1/20] × [9/25, 21/50] × [−1/25, 1/25]
[3/200, 1/20] × [21/50, 16/25] × [−1/25, 1/25]
[3/200, 1/20] × [0, 16/25] × [1/25, 16/25]
[1/20, 43/80] × [0, 9/25] × [−16/25, −17/50]
[1/20, 43/80] × [0, 9/25] × [−17/50, −1/25]
[43/80, 41/40] × [0, 9/25] × [−16/25, −1/25]
[41/40, 2] × [0, 9/25] × [−16/25, −1/25]
[1/20, 43/80] × [9/25, 21/50] × [−16/25, −1/25]
[43/80, 41/40] × [9/25, 21/50] × [−16/25, −1/25]
[41/40, 2] × [9/25, 21/50] × [−16/25, −1/25]
[1/20, 2] × [21/50, 16/25] × [−16/25, −1/25]
[1/20, 41/40] × [0, 9/25] × [−1/25, −3/200]
[41/40, 2] × [0, 9/25] × [−1/25, −3/200]
[1/20, 41/40] × [0, 9/25] × [−3/200, 3/200]
[41/40, 2] × [0, 9/25] × [−3/200, 3/200]
[1/20, 2] × [0, 9/25] × [3/200, 1/25]
[1/20, 2] × [9/25, 21/50] × [−1/25, 1/25]
[1/20, 2] × [21/50, 16/25] × [−1/25, −3/200]
[1/20, 2] × [21/50, 16/25] × [−3/200, 1/25]
[1/20, 2] × [0, 16/25] × [1/25, 16/25]

16
16
16
16
16
24
24
24
24
24
24
24
24
24
24
24
24
16
24
16
24
16
16
16
16
16
16
16
16
16
16
16
16
16
16
16
16
16
16
16
16
16
16
16
16

0.001371
0.003062
0.001578
0.001111
0.001048
0.000517
0.006599
0.000555
0.000555
0.000555
0.000555
0.000555
0.000555
0.000555
0.003833
0.000555
0.000555
0.001152
0.003022
0.001911
0.003871
0.003026
0.001836
0.003511
0.001288
0.000787
0.006060
0.007930
0.130126
0.001981
0.007918
10.600305
0.002258
0.002983
4.698634
0.006238
0.001076
3.956837
0.001362
1.551263
0.002067
0.002067
0.007952
0.009619
0.002067

13

hi
IΦ

∆lo
k

3.358038
3.308974
4.340234
6.044016
3.373626
3.352738
3.437126
3.344341
3.344341
3.344341
3.344341
3.344341
3.344341
3.344341
3.464335
3.344341
3.344341
3.280817
3.517702
5.595145
2.799543
3.824696
5.257619
3.895679
4.209535
2.970249
3.182358
2.052562
4.210428
3.637542
4.157807
0.000000
2.601981
2.717276
0.000000
3.125444
3.810468
0.000000
3.524630
0.000000
1.419124
1.419124
3.053252
3.392843
1.419124

3.174 × 10−2
3.125 × 10−2
8.715 × 10−3
9.344 × 10−3
3.723 × 10−3
2.337 × 10−4
2.407 × 10−3
6.531 × 10−5
8.793 × 10−5
6.049 × 10−4
1.483 × 10−4
1.991 × 10−4
1.128 × 10−3
1.483 × 10−4
3.549 × 10−4
1.991 × 10−4
1.128 × 10−3
1.107 × 10−2
5.040 × 10−3
3.222 × 10−2
1.000 × 10−2
3.304 × 10−1
2.803 × 10−2
2.287 × 10−2
1.133 × 10−2
5.810 × 10−3
3.841 × 10−2
2.536 × 10−2
8.705 × 10−1
3.323 × 10−2
7.419 × 10−2
3.789 × 10−2
4.503 × 10−2
4.158 × 10−1
5.165 × 10−1
1.136 × 10−1
6.993 × 10−2
7.217 × 10−2
1.071 × 10−1
4.211 × 10−1
2.084 × 10−4
4.521 × 10−3
1.118 × 10−1
1.428 × 10−1
3.587 × 10−3


Verbatim Exact Rational Bottleneck Witness (B008)
To enable complete independent re-verification of the tightest certified cell directly from the
manuscript, we record the exact rational dual witness for the global bottleneck leaf B008 covering
3
39 159
9
3
B008 = 0,
×
× −
,
,−
800
100 400
800
400


with Fourier order M = 24 and common denominator D = 108 . Its zero-float certified bounds at
hi = 0.000554996080, I hi = 3.344340680412, yielding
Ω = 761/2000 are Dlo = 3.344960983569, IΨ
Φ
lo
strict margin ∆008 = +0.000065307076 > 0.
Scalar parameters (all multiplied by 108 ):
108 λ0 = 479526272,

108 λ1 = 1601613,

108 λ2 = −196598296,

108 ρh = 2467949,

108 ρp = −101670693,

108 ρq = −7,

108 τ = −33492425.

Table 3: Complete exact integer numerators (denominator 108 ) of the Fourier dual parameters
for the bottleneck leaf B008 (M = 24). Note αm ≤ 0 holds strictly for every m ̸= 2.
m

108 αm

108 βm

108 um

108 vm

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24

-43443
118003212
-200544417
-192146262
-137130723
-34471029
-11490329
-4410062
-12345023
-2937519
-2780706
-49018
-2140208
-8
-74893
-9650
-3217
-200239
-12579
-368461
-797
-2590
-23
-90847

2891337
6448595
530600
144959
-775283
1216673
-320526
-1442974
-1054490
-1312814
314031
-1788819
253584
-1558017
717610
-1156492
849858
-203539
981380
7014
569486
289700
404715
84264

35199890
—
1882426
-2848769
2367314
7085943
4884648
-1080277
-3155238
1588914
7593275
1778600
-1223994
-142279
-3576128
-724162
419833
3108756
-79348
-1924565
-195586
8661
170571
845826

162042
—
-5393
-7080
-12221
-14989
-40186
-76652
-136135
-222592
-243049
-100547
-22986
18729
-66895
283592
-6539
22649
120667
-74442
-18742
-1423
3475
-137542

Cryptographic SHA-256 Manifest. Table 4 lists the SHA-256 digests of the complete
self-contained verification artifacts archived in the sovereign repository.

14


Table 4: SHA-256 verification manifest for all code, witness data, and zero-float certificates.
Artifact

SHA-256 Digest

verify_zero_float.py
covering_3805.json
localization_380927.json
CERT_3805.json
CERT_LOCALIZATION_380927.json
ErdosMinimumOverlap.lean
test_adversarial.py

55881dc4a7e8d04d050876edc24dcc4b2baff1d7e0bb85fc39dafa69910d5d49
33cc384832650544e415e079b4713ca04349853a6fbd6af55b3204f0ca8e32bd
f37cd0d15047be0adde9e05a78bf3c71b88622323fd53353216ef918981787a9
d2bde4fe43f492192d95ee920737c0b01cf13a54bc2b0f90286d9bb7ddc1410f
f37a3912f504f69f0e980cd4359b8544ded27995ab5f070b439162ac1c749775
5c4e0d743fc224736b32e1f85e22691aee4fff49bbd7fbafb0c23b7aa71a331d
648bbb73a849907f4505117de9215a9de88224e3cfe1bbaa11dd4bb2f514a265

15
