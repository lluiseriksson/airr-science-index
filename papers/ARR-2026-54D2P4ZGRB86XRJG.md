# Complete Characterization of the Data-Processing Inequality Region for the alpha-z Quantum Fisher Information Matrix

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-54D2P4ZGRB86XRJG/](https://airr.science/papers/ARR-2026-54D2P4ZGRB86XRJG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-54D2P4ZGRB86XRJG/ARR-2026-54D2P4ZGRB86XRJG-v1.pdf](https://airr.science/papers/ARR-2026-54D2P4ZGRB86XRJG/ARR-2026-54D2P4ZGRB86XRJG-v1.pdf)
- **AIRR Identifier:** `ARR-2026-54D2P4ZGRB86XRJG` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, ymgenioc82
- **AIRR-RATING-1.4 Screening:** 7.18/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202654d2p4zgrb86xrjg.v1](https://n2t.net/ark:/77985/a1arr202654d2p4zgrb86xrjg.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Characterization of the Data-Processing Inequality Region for the alpha-z Quantum Fisher Information Matrix. AIRR.SCIENCE, ARR-2026-54D2P4ZGRB86XRJG (v1). https://airr.science/papers/ARR-2026-54D2P4ZGRB86XRJG/

```bibtex
@article{arr_2026_54d2p4zgrb86xrjg,
  author  = {Lluis Eriksson},
  title   = {{Complete Characterization of the Data-Processing Inequality Region for the alpha-z Quantum Fisher Information Matrix}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-54D2P4ZGRB86XRJG (v1)},
  url     = {https://airr.science/papers/ARR-2026-54D2P4ZGRB86XRJG/},
}
```

## Abstract

We determine the exact necessary and sufficient parameter region (,z) (0,)^2 for which the -z quantum Fisher information matrix I_,z() satisfies the data-processing inequality (DPI) under all completely positive trace-preserving (CPTP) maps, resolving the primary open problem posed by Wilde (arXiv:2510.02218v2, 2025). By the theorems of Petz (1996) and Loewner (1934), DPI holds for I_,z if and only if the associated Morozova-Chentsov-Petz function f_,z(x) = (1-)z (x-1)(x^1/z-1)(x^(1-)/z-1)(x^ /z-1) is operator monotone on (0,) (with f_1,z(x) = (x-1)/ x by continuity). We prove that this holds if and only if \[ z \! \ 12,\, 2,\, - 1 \ (1), z > 0 (= 1). \] This strictly enlarges the divergence DPI region of Zhang (2020) in two unbounded regimes: for 0 < < 1, the lower threshold drops from z \, 1- \ to the uniform floor z 1/2; for > 1, the upper cap z disappears entirely. Sufficiency follows from a short Cayley partial-fraction identity on the negative real axis together with a bounded-argument maximum principle. Necessity follows from explicit zeros in the open upper half-plane (for 0< <1, 0<z<1/2), poles in the open upper half-plane (for >1, 0<z< /2), and failure of scalar monotonicity at infinity (for >2, z< -1). We further derive the exact canonical Petz-Nevanlinna integral representation of f_,z across the entire DPI region (including the Dirac atom of weight -1 along z= /2, 1< 2), prove exact sum rules, establish strict z-monotonicity and -unimodality, identify the unique extremizers (,z)=(1/2,1/2) (SLD) and (2,1) (RLD), prove convergence along z= -1 to the dual Kubo-Mori metric x x/(x-1), exhibit explicit exact-rational counterexamples in every excluded regime (including a 2 2 non-commuting witness at (,z)=(3/2,1/2) where f_,z is strictly scalar-increasing), and show that the real-frequency thermal-state kernel diverges exponentially for all >1 and

## Full Text

AIRR.SCIENCE · ARR-2026-54D2P4ZGRB86XRJG v1 [Mathematics] 20 Dec 2026

Complete Characterization of the Data-Processing
Inequality Region
for the α-z Quantum Fisher Information Matrix
Lluis Eriksson
December 2026
Abstract
We determine the exact necessary and sufficient parameter region (α, z) ∈ (0, ∞)2 for which
the α-z quantum Fisher information matrix Iα,z (θ) satisfies the data-processing inequality
(DPI) under all completely positive trace-preserving (CPTP) maps, resolving the primary open
problem posed by Wilde (arXiv:2510.02218v2, 2025). By the theorems of Petz (1996) and
Loewner (1934), DPI holds for Iα,z if and only if the associated Morozova-Chentsov-Petz function
1/z

−1)
(x−1)(x
fα,z (x) = α(1−α)
is operator monotone on (0, ∞) (with f1,z (x) = (x−1)/ ln x
z
(x(1−α)/z −1)(xα/z −1)
by continuity). We prove that this holds if and only if
o
n1 α
(α ̸= 1),
and
z > 0 (α = 1).
z ≥ max , , α − 1
2 2

This strictly enlarges the divergence DPI region of Zhang (2020) in two unbounded regimes:
for 0 < α < 1, the lower threshold drops from z ≥ max{α, 1 − α} to the uniform floor z ≥ 1/2;
for α > 1, the upper cap z ≤ α disappears entirely. Sufficiency follows from a short Cayley
partial-fraction identity on the negative real axis together with a bounded-argument maximum
principle. Necessity follows from explicit zeros in the open upper half-plane (for 0 < α < 1,
0 < z < 1/2), poles in the open upper half-plane (for α > 1, 0 < z < α/2), and failure of
scalar monotonicity at infinity (for α > 2, z < α − 1). We further derive the exact canonical
Petz-Nevanlinna integral representation of fα,z across the entire DPI region (including the
Dirac atom of weight α − 1 along z = α/2, 1 < α ≤ 2), prove exact sum rules, establish strict
z-monotonicity and α-unimodality, identify the unique extremizers (α, z) = (1/2, 1/2) (SLD)
and (2, 1) (RLD), prove convergence along z = α − 1 to the dual Kubo-Mori metric x ln x/(x − 1),
exhibit explicit exact-rational counterexamples in every excluded regime (including a 2 × 2
non-commuting witness at (α, z) = (3/2, 1/2) where fα,z is strictly scalar-increasing), and show
that the real-frequency thermal-state kernel diverges exponentially for all α > 1 and z > 0.

1

Introduction

For a smooth parameterized family (ρ(θ))θ∈Θ of positive definite density operators on a finitedimensional Hilbert space, a quantum generalization of the Fisher information matrix derived from
the second-order expansion of a smooth quantum divergence takes the Petz-Morozova-Chentsov
form [4, 6]
X


Iζ (θ) i,j =
ζ(λk , λℓ ) Tr Πk (∂i ρ(θ))Πℓ (∂j ρ(θ)) ,
(1)
k,ℓ

where ρ(θ) = k λk Πk is the spectral decomposition of ρ(θ), and ζ : (0, ∞)2 → (0, ∞) is symmetric,
homogeneous of degree −1, and satisfies ζ(x, x) = κ/x for a constant κ > 0. Writing f (x) :=
1/ζ(x, 1) (normalized so that f (1) = 1 when κ = 1), the symmetry and homogeneity of ζ translate
to f (x) = xf (1/x) for all x > 0.
By Petz’s classification theorem [6, Theorems 3 and 5], the information matrix Iζ (θ) satisfies
the data-processing inequality (DPI)
Iζ (θ) ≥ IζN (θ)
(2)
P

1


for every parameterized family of positive definite states and every CPTP map N with positive
definite outputs N (ρ(θ)) > 0 (where IζN (θ) is evaluated on (N (ρ(θ)))θ∈Θ ) if and only if f is operator
monotone on (0, ∞). By Loewner’s theorem [3], a nonconstant function f : (0, ∞) → (0, ∞) is
operator monotone on (0, ∞) if and only if it extends holomorphically to the open upper half-plane
C+ := {w ∈ C : Im w > 0} as a Pick (Nevanlinna-Herglotz) function mapping C+ into C+ .
In the setting of α-z Renyi relative entropies Dα,z (ρ∥σ) [1], Wilde [7] (see also the follow-up on
bosonic Gaussian thermal states [5]) derived the explicit α-z quantum Fisher information matrix
Iα,z (θ) with kernel
z
ζα,z (x, y) =
α(1 − α)

1−α

1−α

x z −y z
x−y

!

α

α

1

1

xz − yz
xz − y z

!

,

(3)

corresponding to the normalized symmetric function
1

α(1 − α) (x − 1) x z − 1
1
=
fα,z (x) :=
 α

1−α
ζα,z (x, 1)
z
x z − 1 xz − 1


(x > 0, x ̸= 1),

(4)

with continuous extension fα,z (1) = 1 and continuous Kubo-Mori limit
f1,z (x) := lim fα,z (x) =
α→1

x−1
= fKM (x)
ln x

(z > 0).

(5)

For α > 1, letting s := (α − 1)/z > 0, u := 1/z > 0, and p := α/z = u + s > 0, multiplying
numerator and denominator of (4) by xs yields the manifestly positive form
α(α − 1) (x − 1) xu − 1 xs


fα,z (x) =
z
xs − 1 xp − 1


(α > 1, z > 0).

(6)

For 0 < α < 1, we write p := α/z > 0, q := (1 − α)/z > 0, and u := 1/z = p + q > 0, so that
α(1 − α) (x − 1) xu − 1


fα,z (x) =
z
xp − 1 xq − 1


(0 < α < 1, z > 0).

(7)

In both cases, fα,z satisfies fα,z (1) = 1 and the Petz symmetry fα,z (x) = xfα,z (1/x).
The divergence Dα,z itself satisfies DPI if and only if (α, z) lies in the region of Zhang [8,
Theorem 1.2] (building on [2, 1]):
RZhang := (α, z) : 0 < α < 1, z ≥ max{α, 1 − α} ∪ (1, z) : z > 0


∪ (α, z) : α > 1, α − 1 ≤ z ≤ α ≤ 2z .


(8)

For (α, z) ∈ RZhang ([7, Fact 9]), DPI for Iα,z follows from DPI for Dα,z ([7, Theorem 10 and
Corollary 14]). As Wilde notes, Theorem 3 of [7] (showing that the log-Euclidean limit z → ∞ gives
the Kubo-Mori matrix IKM , which satisfies DPI for all α > 0) suggests that the sufficient conditions
of Fact 9 are not necessary. In [7, Section 11], Wilde explicitly states: “it is an interesting open
question to determine the full range of α, z > 0 for which the data processing inequality holds for
the α-z information matrix... By [6, Theorems 3 and 5], determining the full range of α, z > 0 for
which data processing holds is equivalent to determining the full range of α, z > 0 for which the
function in Corollary 14 is operator monotone.’
Contributions. We resolve this problem completely and establish the surrounding structural
theory:
1. Exact DPI region (Theorem 1). We prove that Iα,z satisfies DPI if and only if (α, z) ∈
RDPI , where z ≥ max{1/2, α/2, α − 1} for α ̸= 1, and z > 0 for α = 1.

2


2. Canonical integral representation and monotonicity (Theorem 8). Across all of
RDPI , we obtain the explicit Petz-Nevanlinna integral representation of fα,z (with exact
sum rule equal to 1 and explicit Dirac mass α − 1 at t = 1 on z = α/2, 1 < α ≤ 2),
exact boundary decompositions along z = α/2 and z = α − 1, strict z-monotonicity and
α-unimodality, universal SLD/KM/RLD sandwiches with unique extremizers (1/2, 1/2) and
(2, 1), and convergence of fα,α−1 (x) to the dual Kubo-Mori mean x ln x/(x − 1) as α → ∞.
3. Explicit counterexamples and thermal kernel obstruction (Theorem 9 and Proposition 10). We give exact rational witnesses in every excluded regime (including a 2 × 2
non-commuting violation at (α, z) = (3/2, 1/2) where fα,z is strictly scalar-increasing), and
we show that the real-frequency Fourier transform required by the thermal-state convolution
formula of [7] fails to exist (even as a tempered distribution) for every α > 1 and z > 0.

2

Main Theorem and Phase Diagram

Define the region RDPI ⊂ (0, ∞)2 by
RDPI := (α, z) ∈ (0, ∞)2 : α ̸= 1, z ≥ max 12 , α2 , α − 1


∪ (1, z) : z > 0 .


(9)

Equivalently, for α ̸= 1, membership (α, z) ∈ RDPI splits into three regimes:


z ≥ 21




z > 0

z ≥ α2






z ≥α−1

if 0 < α < 1,
if α = 1,
if 1 < α ≤ 2,
if α > 2.

(10)

Theorem 1 (Complete Characterization of α-z QFIM Data Processing). Let α, z > 0 (with α = 1
understood as the continuous Kubo-Mori limit (5)). The following statements are equivalent:
(i) The α-z quantum Fisher information matrix Iα,z (θ) satisfies the data-processing inequality
(2) for every smooth family of positive definite density operators and every CPTP map N
producing positive definite outputs N (ρ(θ)) > 0.
(ii) The function fα,z defined in (4) and (5) is operator monotone on (0, ∞).
(iii) (α, z) ∈ RDPI .
Corollary 2 (Slices, Strict Widening, and Discontinuity at α = 1).
1. Strict widening: RZhang ⊊ RDPI . Explicitly,
RDPI \ RZhang = (α, z) : 0 < α < 1, 12 ≤ z < max{α, 1 − α} ∪ (α, z) : α > 1, z > α .


Witnesses include (1/4, 1/2) ∈ RDPI \ RZhang and (2, 3) ∈ RDPI \ RZhang .
2. Petz-Renyi slice (z = 1): Iα,1 satisfies DPI if and only if 0 < α ≤ 2.
3. Sandwiched Renyi slice (z = α): Iα,α satisfies DPI if and only if α ≥ 1/2.
4. Discontinuity at α = 1: For every fixed z ∈ (0, 1/2), I1,z = IKM satisfies DPI, whereas Iα,z
violates DPI for every α ∈ (0, 1) ∪ (1, ∞).
Proof. All four claims follow directly from Theorem 1 and (10). For z = 1, max{1/2, α/2, α − 1} ≤ 1
is equivalent to α ≤ 2. For z = α, α ≥ max{1/2, α/2, α−1} is equivalent to α ≥ 1/2. At z ∈ (0, 1/2),
the bound z ≥ 1/2 fails for every α ̸= 1.
3


z
3

New: z > α
RZhang

f →0

2
1
1
2

SLD
B
B

RLD

pole in C+

zero in C+
1
2

1

2

3

4

α

Figure 1: Exact DPI phase diagram in the (α, z) plane. Green denotes the Zhang (2020) divergence
DPI region RZhang (for α ̸= 1); blue denotes the strictly new regions where Iα,z still satisfies DPI
(Region B: 0 < α < 1, 1/2 ≤ z < max{α, 1 − α}; Region D: α > 1, z > α). The purple ray
α = 1, z > 0 gives the Kubo-Mori metric for all z > 0. Red indicates excluded regions with the
corresponding failure mechanism.

3

Proof of Theorem 1

The equivalence (i)⇔(ii) is Petz’s theorem [6, Theorems 3 and 5] together with the identification
fα,z (x) = 1/ζα,z (x, 1) established in [7]. By Loewner’s theorem [3], (ii) holds if and only if fα,z
extends holomorphically to C+ and satisfies Im fα,z (w) ≥ 0 for all w ∈ C+ . Throughout, for
w = reiθ ∈ C+ \ {0} (r > 0, θ ∈ [0, π]) and a ∈ R, we use the principal power branch wa := ra eiaθ ,
which is holomorphic on C+ and continuous on C+ \ {0}.R
For α = 1 and any z > 0, f1,z (x) = (x − 1)/ ln x = 01 xt dt is a positive average of operator
monotone power functions x 7→ xt (t ∈ [0, 1]), hence is operator monotone. We assume α =
̸ 1 in
the remainder of this section.

3.1

Cayley Partial-Fraction and Boundary Kernel Lemmas

Lemma 3 (Cayley Identities). For any z1 , z2 , zs , zu ∈ C avoiding the indicated poles:
1 − z1 z2
1 1 + z1 1 + z2
=
+
(1 − z1 )(1 − z2 )
2 1 − z1 1 − z2


zs (1 − zu )
1 1 + zs 1 + zs zu
=
−
(1 − zs )(1 − zs zu )
2 1 − zs 1 − zs zu


(z1 , z2 ̸= 1),
(zs , zs zu ̸= 1).

(11)
(12)

2 Im z
s iπs with r = e−x
Moreover, for any z ∈ C \ {1}, Im 1+z
1−z = |1−z|2 . In particular, setting z = r e
(x > 0) and s ∈ (0, 2] (with rs eiπs ̸= 1), we have


1 + rs eiπs
Im
1 − rs eiπs

!

=

sin(πs)
=: g(s, x).
cosh(sx) − cos(πs)

(13)

Proof. Putting the right-hand side of (11) over the common denominator 2(1 − z1 )(1 − z2 ) gives
(1+z1 )(1−z2 )+(1+z2 )(1−z1 ) = 2(1−z1 z2 ). Putting the right-hand side of (12) over 2(1−zs )(1−zs zu )
gives (1 + zs )(1 − zs zu ) − (1 + zs zu )(1 − zs ) = 2zs (1 − zu ). For (13), Im((1 + z)(1 − z̄)) = 2 Im z =
2rs sin(πs), and |1 − z|2 = 1 − 2rs cos(πs) + r2s = 2rs (cosh(sx) − cos(πs)).
Lemma 4 (Boundary Kernel Monotonicity). For every fixed x > 0, the function g(s, x) defined in
(13) satisfies:
(a) g(1, x) = 0, and g(2, x) = 0 for all x > 0.
4


(b) For all s ∈ (0, 1), g(s, x) > 0, and the map s 7→ g(s, x) is strictly decreasing on (0, 1).
(c) For all s ∈ (1, 2), g(s, x) < 0, and |g(s, x)| < g(2 − s, x).
Proof. Part (a) follows immediately from sin(π) = sin(2π) = 0, noting cosh(2x) − 1 > 0 for
x > 0. For (b), write cosh(sx) − 1 = 2 sinh2 (sx/2), 1 − cos(πs) = 2 sin2 (πs/2), and sin(πs) =
2 sin(πs/2) cos(πs/2). Dividing numerator and denominator of (13) by 2 sin2 (πs/2) yields
g(s, x) =

cot(πs/2)

sinh(sx/2) 2
1+
sin(πs/2)


(s ∈ (0, 1)).

(14)

For s ∈ (0, 1), cot(πs/2) is strictly positive and strictly decreasing. To show that h(s) :=
sinh(sx/2)/ sin(πs/2) is strictly positive and increasing on (0, 1), take its logarithmic derivative:

h′ (s)
1
= t coth t − u cot u ,
h(s)
s

t :=

sx
> 0,
2

u :=


πs
∈ 0, π2 .
2

For all t > 0, the function t cosh t − sinh t vanishes at 0 and has derivative t sinh t > 0, so t coth t > 1.
For all u ∈ (0, π/2), the function sin u − u cos u vanishes at 0 and has derivative u sin u > 0, so
u cot u < 1. Thus h′ (s)/h(s) > 0, so the denominator in (14) is strictly positive and strictly
increasing. As the quotient of a positive strictly decreasing function by a positive strictly increasing
function, s 7→ g(s, x) is strictly decreasing on (0, 1).
For (c), set s′ := 2 − s ∈ (0, 1). Then sin(πs) = − sin(πs′ ) and cos(πs) = cos(πs′ ). Since
s > s′ > 0 and x > 0, we have cosh(sx) > cosh(s′ x) > 1 ≥ cos(πs′ ), whence
|g(s, x)| =

3.2

sin(πs′ )
sin(πs′ )
<
= g(s′ , x).
cosh(sx) − cos(πs′ )
cosh(s′ x) − cos(πs′ )

Strict Boundary Positivity

Lemma 5 (Boundary Imaginary Part). Let (α, z) ∈ RDPI with α ̸= 1, excluding the two degenerate
points (1/2, 1/2) and (2, 1). Let r ∈ (0, 1) ∪ (1, ∞) and set x := | ln r| > 0. Then the boundary value
fα,z (reiπ ) := limθ→π− fα,z (reiθ ) is finite and satisfies
Im fα,z (reiπ ) =


α|1 − α|
(r + 1) g(s1 , x) + σ g(s2 , x) > 0,
2z

(15)

where (s1 , s2 , σ) = (α/z, (1 − α)/z, +1) if 0 < α < 1, and (s1 , s2 , σ) = ((α − 1)/z, α/z, −1) if α > 1.
Proof. First assume r ∈ (0, 1), so x = − ln r > 0. Notice that for any a > 0, |(reiπ )a | = ra < 1, so
none of the denominators vanish at w = reiπ .
Case 1: 0 < α < 1, z ≥ 1/2. Here s1 = p = α/z, s2 = q = (1−α)/z, and u = p+q = 1/z ∈ (0, 2].
Setting z1 = rp eiπp and z2 = rq eiπq (so z1 z2 = ru eiπu ) in (7) and applying (11) gives
α(1 − α)
1 − z1 z2
α(1 − α)
1 + z1 1 + z2
fα,z (re ) =
(r + 1)
=
(r + 1)
+
.
z
(1 − z1 )(1 − z2 )
2z
1 − z1 1 − z2


iπ


Taking the imaginary part via (13) yields (15) with σ = +1. Since p + q ≤ 2, at least one of
p, q lies in (0, 1], and by symmetry assume p ≤ q. If q ≤ 1, then g(p, x) ≥ 0 and g(q, x) ≥ 0;
they cannot both vanish because p = q = 1 corresponds to the excluded point (1/2, 1/2), so
g(p, x) + g(q, x) > 0. If q > 1, then p < 1 < q ≤ 2 − p, so p ≤ 2 − q < 1. By Lemma 4(b) and (c),
g(p, x) ≥ g(2 − q, x) > |g(q, x)| = −g(q, x), hence g(p, x) + g(q, x) > 0.
Case 2: α > 1, z ≥ max{α/2, α − 1}. Here s1 = s = (α − 1)/z ∈ (0, 1], u = 1/z > 0, and
s2 = p = u + s = α/z ∈ (s, 2]. Setting zs = rs eiπs and zu = ru eiπu (so zs zu = rp eiπp ) in (6) and
applying (12) gives
fα,z (reiπ ) =

α(α − 1)
zs (1 − zu )
α(α − 1)
1 + zs 1 + zs zu
(r + 1)
=
(r + 1)
−
.
z
(1 − zs )(1 − zs zu )
2z
1 − zs 1 − zs zu


5


Taking the imaginary part yields (15) with σ = −1. If p ≥ 1, then g(s, x) ≥ 0 and −g(p, x) ≥ 0
by Lemma 4(a) to (c); they cannot both vanish because (s, p) = (1, 1) is impossible (s < p) and
(s, p) = (1, 2) corresponds to the excluded point (2, 1), so g(s, x) − g(p, x) > 0. If p < 1, then
0 < s < p < 1, and Lemma 4(b) gives g(s, x) − g(p, x) > 0.
Finally, for r > 1, the functional equation fα,z (w) = wfα,z (1/w) holds on C+ by analytic
continuation. Since 1/(reiθ ) = r−1 e−iθ = r−1 eiθ , taking θ → π − yields fα,z (reiπ ) = −r fα,z (r−1 eiπ ),
so Im fα,z (reiπ ) = r Im fα,z (r−1 eiπ ). Since r(r−1 + 1) = r + 1 and | ln(r−1 )| = | ln r| = x, (15) holds
for all r > 1 as well.

3.3

Sufficiency via Bounded-Argument Maximum Principle

Assume (α, z) ∈ RDPI with α =
̸ 1. At the two degenerate points, f1/2,1/2 (w) = (w + 1)/2
and f2,1 (w) = 2w/(w + 1) = 2 − 2/(w + 1) are trivially Pick functions. Assume henceforth
(α, z) ∈
/ {(1/2, 1/2), (2, 1)}.
Holomorphy and zero-freeness on C+ . For w = reiθ ∈ C+ (θ ∈ (0, π)), a factor wa − 1 (a > 0)
vanishes if and only if r = 1 and aθ ∈ 2πZ>0 , which requires a > 2. In RDPI :
• For 0 < α < 1: p, q < u = 1/z ≤ 2, so no factor in numerator or denominator vanishes in C+ .
• For α > 1: s = (α − 1)/z ≤ 1, u = 1/z < p = α/z ≤ 2, so no factor in numerator or
denominator vanishes in C+ .
Also w − 1 ̸= 0 in C+ . Thus fα,z is holomorphic and zero-free on C+ , so it admits a unique
holomorphic logarithm L(w) = ln |fα,z (w)| + ih(w) on C+ with h(x) = 0 for all x > 0. The
harmonic function h is continuous on C+ \ {0, −1} (with w = 1 removable since fα,z (1) = 1).
Boundary bounds on h. For any η > 0, choose small ε, δ > 0 and large R > 1, and consider the
bounded domain
Ωε,R,δ := {w ∈ C+ : ε < |w| < R, |w + 1| > δ}.
We verify that −η ≤ h(w) ≤ π + η everywhere on ∂Ωε,R,δ :
1. Positive real axis [ε, R]: h(x) = 0.
2. Small semicircle |w| = ε: As w = εeiθ → 0 uniformly in θ ∈ [0, π]:
• If 0 < α < 1, fα,z (w) → α(1 − α)/z > 0, so h(εeiθ ) → 0 uniformly.
• If α > 1, fα,z (w) = α(α−1)
ws (1 + o(1)) with s ∈ (0, 1], so h(εeiθ ) → sθ ∈ [0, πs] ⊆ [0, π]
z
uniformly.
3. Large semicircle |w| = R: By fα,z (w) = wfα,z (1/w), we have h(Reiθ ) = θ − h(R−1 eiθ ), which
converges uniformly in θ ∈ [0, π] to θ ∈ [0, π] (Case 1) or (1 − s)θ ∈ [0, (1 − s)π] ⊆ [0, π] (Case
2).
4. Negative real axis [−R, −1−δ]∪[−1+δ, −ε]: By Lemma 5, for every r ∈ (0, 1)∪(1, ∞) we have
sin h(reiπ ) = Im fα,z (reiπ )/|fα,z (reiπ )| > 0. In Case 1, h(0+ ) = 0 and sin h(reiπ ) > 0 for small
r > 0, so h(reiπ ) enters (0, π) and cannot cross 0 or π on (0, 1). In Case 2, h(0+ ) = πs ∈ (0, π]
and sin h(reiπ ) > 0 for small r > 0, so even when s = 1, h(reiπ ) enters (0, π) strictly below π
and cannot cross 0 or π on (0, 1). Hence 0 < h(reiπ ) < π for all r ∈ (0, 1). By the reflection
h(reiπ ) = π − h(r−1 eiπ ), we also obtain 0 < h(reiπ ) < π for all r ∈ (1, ∞).
5. Small semicircle |w + 1| = δ around −1:
iπa

=
• If u < 2 and p < 2, then fα,z is continuous and nonzero at −1, and since 1+e
1−eiπa
i cot(πa/2) for a ∈ (0, 2), Lemma 3 gives

α|1 − α|
cot(πs1 /2) + σ cot(πs2 /2)
z
α|1 − α|
sin(πu/2)
=
>0
z
sin(πs1 /2) sin(πs2 /2)

Im fα,z (−1) =

6


(using s1 + s2 = u when σ = +1 and s2 − s1 = u when σ = −1, with 0 < s1 , s2 , u < 2).
Hence h(w) → h(−1) ∈ (0, π) uniformly as w → −1.
2

(w+1)
• If 0 < α < 1 and z = 1/2 (u = 2), then fα,1/2 (w) = 2α(1 − α) (w2α(w−1)
. At
−1)(w2(1−α) −1)

w = −1, (w − 1)2 = 4 and (e2πiα − 1)(e2πi(1−α) − 1) = |e2πiα − 1|2 = 4 sin2 (πα) > 0.
Thus fα,1/2 (w) = 2α(1−α)
(w + 1)(1 + o(1)). Since h(reiπ ) ∈ (0, π) for r near 1− (where
sin2 (πα)
w + 1 > 0) and arg(w + 1) ∈ [0, π] on C+ , we have h(w) = arg(w + 1) + o(1) ∈ [−η, π + η]
uniformly on |w + 1| = δ for small δ.
• If 1 < α < 2 and z = α/2 (p = 2), putting v := 2 − 2/α ∈ (0, 1) gives the exact identity
(proved in Proposition 6 below)
w−1
1
.
fα,α/2 (w) = 2(α − 1)
−
v
w −1 w+1


iπ
Hence fα,α/2 (w) = − 2(α−1)
w+1 (1 + o(1)) near w = −1 in C+ . Since h(re ) ∈ (0, π) near
r = 1− (where −(w + 1)−1 < 0), the branch satisfies h(w) = π − arg(w + 1) + o(1) ∈
[−η, π + η] uniformly on |w + 1| = δ for small δ.

By the maximum principle for harmonic functions, −η ≤ h(w) ≤ π + η throughout Ωε,R,δ .
Letting ε, δ → 0+ , R → ∞, and then η → 0+ gives 0 ≤ h(w) ≤ π on all of C+ . Because h is
nonconstant (approaching 0 on (0, ∞) and a nonconstant limit at ∞ or 0), the strong maximum
principle yields 0 < h(w) < π, i.e., Im fα,z (w) > 0, for all w ∈ C+ . Hence fα,z is a Pick function
and therefore operator monotone on (0, ∞).

3.4

Necessity

Suppose (α, z) ∈ (0, ∞)2 \ RDPI . By (10), at least one of the following three cases occurs:
1. 0 < α < 1 and 0 < z < 1/2: Consider w0 := e2πiz ∈ C+ (since 0 < 2πz < π). In (7), the
1/z
d
numerator vanishes to order 1 at w0 because w0 − 1 = e2πi − 1 = 0 (and dw
(w1/z )|w0 =
α/z

z −1 w0−1 ̸= 0) while w0 − 1 ̸= 0. The denominator does not vanish at w0 because w0 − 1 =
(1−α)/z
e2πiα − 1 ̸= 0 and w0
− 1 = e2πi(1−α) − 1 ̸= 0 (as 0 < α, 1 − α < 1). Thus fα,z
is holomorphic near w0 with a simple zero at w0 ∈ C+ . Since fα,z is nonconstant (as
fα,z (x) ∼ α(1−α)
x → ∞ as x → ∞), any Pick extension must map C+ into the open halfz
plane C+ by the open mapping theorem and cannot vanish at w0 . Thus fα,z is not operator
monotone.
2. α > 1 and 0 < z < α/2: Consider w0 := e2πiz/α ∈ C+ (since 0 < 2πz/α < π). In (6), the
factor wα/z − 1 has a simple zero at w0 . The numerator cannot vanish at w0 : w0 − 1 ̸= 0
1/z
since 0 < z/α < 1/2, w0s ̸= 0, and w0 − 1 = e2πi/α − 1 ̸= 0 since 0 < 1/α < 1. Thus fα,z
has a pole at w0 ∈ C+ , contradicting the holomorphy of Pick functions on C+ . Hence fα,z is
not operator monotone.
3. α > 2 and α/2 ≤ z < α − 1: From (6), as x → ∞ along (0, ∞),
fα,z (x) =

α(α − 1) (x − 1)(x1/z − 1) x(α−1)/z
α(α − 1) 1−(α−1)/z
∼
x
.
(α−1)/z
α/z
z
z
(x
− 1)(x
− 1)

Since z < α − 1, the exponent 1 − (α − 1)/z is strictly negative, so limx→∞ fα,z (x) = 0.
Because fα,z (1) = 1 > 0, fα,z is not even monotonically non-decreasing on (0, ∞), let alone
operator monotone.
This completes the proof of Theorem 1.

7


4

Integral Representation, Monotonicity, and Sharp Endpoints

Proposition 6 (Boundary Decompositions).
1. For 0 < α < 1 and z = 1/2:
fα,1/2 (x) = 2α(1 − α)

(x − 1)2 (x + 1)
,
(x2α − 1)(x2(1−α) − 1)

f1/2,1/2 (x) =

x+1
= fSLD (x).
2

2. For 1 < α ≤ 2 and z = α/2, letting v := 2 − 2/α ∈ (0, 1]:
fα,α/2 (x) = 2(α − 1)


x−1
1
,
−
v
x −1 x+1


f2,1 (x) =

2x
= fRLD (x).
x+1

3. For α ≥ 2 and z = α − 1, letting u := 1/(α − 1) ∈ (0, 1]:
x−1
,
fα,α−1 (x) = α 1 − 1+u
x
−1


lim fα,α−1 (x) =

α→∞

x ln x
∗
=: fKM
(x).
x−1

Proof. Part (1) follows from x2 − 1 = (x − 1)(x + 1). For (2), setting s = v = 2 − 2/α, u = 2 − v,
and p = 2 in (6) gives
(x − 1)(x2−v − 1) xv
x2 − xv
x−1
1
fα,α/2 (x) = 2(α − 1)
=
2(α
−
1)
= 2(α − 1)
−
,
v
2
v
v
(x − 1)(x − 1)
(x + 1)(x − 1)
x −1 x+1


using x2 − xv = (x2 − 1) − (xv − 1). For (3), setting s = 1, u = 1/(α − 1), and p = 1 + u in (6)

u −1)
x−1
cancels (x − 1) and yields α x(x
= α 1 − x1+u
. As α → ∞, u → 0+ , αu = 1 + u → 1, and
x1+u −1
−1
(xu − 1)/u → ln x, giving x ln x/(x − 1).
Remark 7. Parts (2) and (3) also provide one-line independent proofs of operator monotonicity
along the lower boundaries for α > 1: x 7→ (x − 1)/(xv − 1) is operator monotone for v ∈ (0, 1]
(as the reciprocal of the operator-antitone function (xv − 1)/(x − 1)), x 7→ −1/(x + 1) is operator
monotone, and x 7→ (x1+u − 1)/(x − 1) is operator monotone for u ∈ (0, 1] (so 1 − (x − 1)/(x1+u − 1)
is operator monotone).
Theorem 8 (Canonical Representation, Monotonicity, and Extremizers).
1. Exact integral identity: For all s ∈ (0, 2),

R∞
0

g(s, y) dy = π(1−s)
, while
s

R∞
0

g(2, y) dy = 0.

2. Canonical Petz-Nevanlinna representation: For every (α, z) ∈ RDPI with α ̸= 1 and every
x > 0,
fα,z (x) = aα,z (1 + x) + cα,z

2x
α|1 − α|
+
x+1
2πz

x(1 + ey ) x(1 + ey )
+
x + ey
1 + xey

× g(s1 , y) + σ g(s2 , y) dy,

Z ∞
0


(16)

where (s1 , s2 , σ) are as in Lemma 5, aα,z = α(1−α)
if 0 < α < 1 and 0 if α > 1, and
z
cα,z = α − 1 if 1 < α ≤ 2 with z = α/2, and 0 otherwise. The integrand density is everywhere
non-negative and satisfies the exact normalization sum rule
2aα,z + cα,z +

α|1 − α|
πz

Z ∞
0

g(s1 , y) + σ g(s2 , y) dy = 1.


(17)

3. Strict z-monotonicity: For every x > 0 with x ̸= 1, the map z 7→ fα,z (x) is strictly decreasing
on (0, ∞) for 0 < α < 1, constant for α = 1, and strictly increasing on (0, ∞) for α > 1. Thus,
on RDPI , Iα,z is monotonically increasing in z for 0 < α < 1 and monotonically decreasing
in z for α > 1.
8


4. Strict α-unimodality: For every fixed z > 0 and x > 0 with x ̸= 1, α 7→ fα,z (x) is strictly
increasing on (0, 1/2] and strictly decreasing on [1/2, ∞), with fα,z = f1−α,z on (0, 1).
5. Universal sandwiches and unique extremizers: For all (α, z) ∈ RDPI ,
ISLD ≤ Iα,z ≤ IKM
IKM ≤ Iα,z ≤ IRLD

(0 < α < 1, z ≥ 21 ),
(α > 1,

(18)

z ≥ max{ α2 , α − 1}),

(19)

with Iα,z = ISLD iff (α, z) = (1/2, 1/2) and Iα,z = IRLD iff (α, z) = (2, 1). Moreover, along z =
∗ (x) = x ln x/(x − 1).
α − 1 (α ≥ 2), fα,α−1 (x) is strictly increasing in α from fRLD (x) to fKM
Proof. (1) For s ∈ {1, 2}, g(s, y) = 0 identically for y > 0. For s ∈ (0, 2) \ {1}, substituting t = sy
and u = et ∈ [1, ∞) gives
Z ∞
0

1
g(s, y) dy =
s

Z ∞
1

2 sin(πs)
u − cos(πs)
2
arctan
du =
2
2
s
sin(πs)
(u − cos(πs)) + sin (πs)


∞

.
u=1

At u = 1, 1−cos(πs)
sin(πs) = tan(πs/2). If s ∈ (0, 1), sin(πs) > 0 and πs/2 ∈ (0, π/2), so the bracket equals
π(1−s)
πs
π
. If s ∈ (1, 2), sin(πs) < 0 and πs/2 ∈ (π/2, π), so arctan(tan(πs/2)) = πs
2 − 2 =
2
2 − π, and
π(1−s)
π
πs
the bracket equals − 2 − ( 2 − π) = 2 . Multiplying by 2/s gives π(1 − s)/s.

(2) By Loewner’s theorem, every positive operator monotone function f on (0, ∞) admits a unique
R
+
representation f (x) = a + bx + (0,∞) x(1+t)
x+t dν(t) with a = f (0 ) ≥ 0, b = limx→∞ f (x)/x ≥ 0,
and ν a finite positive Borel measure on (0, ∞). By Petz symmetry f (x) = xf (1/x), we have
b = a = aα,z directly from the x → 0+ limits of (7) and (6). On (0, ∞) \ {1}, fα,z extends
continuously to a neighborhood in C+ , so Stieltjes inversion yields the purely absolutely continuous
Im fα,z (teiπ )
density dν(t) = πt(1+t)
dt = α|1−α|
2πzt (g(s1 , | ln t|) + σg(s2 , | ln t|)) dt by Lemma 5. At t = 1, fα,z is
continuous unless 1 < α ≤ 2 and z = α/2, where Proposition 6(2) gives fα,α/2 (x) = − 2(α−1)
x+1 + O(1),
yielding the exact atom cα,z δ1 with cα,z = α − 1. Substituting t = ey and folding (−∞, 0) onto
(0, ∞) yields (16). Setting x = 1 gives (17), which reduces algebraically via part (1) to:
• Case 1: 2α(1−α)
+ (1 − α) 1 − αz + α 1 − 1−α
= 1;
z
z


• Case 2 (s2 < 2): α 1 − α−1
− (α − 1) 1 − αz = 1;
z


• Case 2 (s2 = 2, z = α/2): (α − 1) + α 1 − α−1
α/2 = (α − 1) + (2 − α) = 1.


(3) Write x = et with t ̸= 0; by Petz symmetry we may take t > 0. Setting w := t/(2z) > 0, (4)
simplifies to
α(1 − α) w sinh w
2et/2 sinh(t/2)
fα,z (et ) =
·
.
(20)
t
sinh(αw) sinh((1 − α)w)
Define ϕ(y) := y coth y (even, ϕ(0) = 1). Differentiating ln fα,z (et ) with respect to w gives
w

∂
ln fα,z (et ) = ϕ(0) + ϕ(w) − ϕ(αw) − ϕ((1 − α)w).
∂w

y−sinh y)
For y > 0, ϕ′′ (y) = 2(y cosh
> 0, so ϕ is strictly convex on [0, ∞). If 0 < α < 1, strict
sinh3 y
convexity gives ϕ(αw) < (1−α)ϕ(0)+αϕ(w) and ϕ((1−α)w) < αϕ(0)+(1−α)ϕ(w); summing shows
∂
t
> 1, let b := (α − 1)w > 0; since ϕ is even
∂w ln f > 0, so z 7→ fα,z (e ) is strictly decreasing. If α R
R
′
and ϕ is strictly increasing on [0, ∞), ϕ(αw) − ϕ(w) = 0b ϕ′ (w + r) dr > 0b ϕ′ (r) dr = ϕ(b) − ϕ(0),
∂
ln f < 0, and z 7→ fα,z (et ) is strictly increasing.
so ∂w
(4) Define η(y) := coth y − 1/y (odd, η(0) = 0). For all y ̸= 0, η ′ (y) = y −2 − sinh−2 y > 0 since
| sinh y| > |y|, so η is strictly increasing on R. Differentiating (20) with respect to α at fixed z > 0
and w = t/(2z) > 0 yields


∂
ln fα,z (et ) = w η((1 − α)w) − η(αw) ,
∂α

9


which holds for all α ∈ (0, ∞) (using oddness of η for α > 1, and continuity at α = 1 where it
equals −wη(w) < 0). This is strictly positive for α < 1/2 and strictly negative for α > 1/2.
(5) The inequalities (18) and (19) follow from part (3) and the limit limz→∞ fα,z = fKM ,
together with the universal Petz bounds fRLD (x) ≤ f (x) ≤ fSLD (x) for every normalized symmetric
operator monotone function. For strict uniqueness, observe the exact identities (for all x > 0, x =
̸ 1,
and t > 0):
x(1 + t) x(1 + t)
4x
x(x − 1)2 (t − 1)2
+
−
=
≥ 0,
x+t
1 + xt
x+1
(x + t)(1 + xt)(x + 1)
x(1 + t) x(1 + t)
t(x − 1)2 (1 + x)
−
=
> 0.
(1 + x) −
x+t
1 + xt
(x + t)(1 + xt)
Hence, in (16), equality fα,z (x) = fRLD (x) forces aα,z = 0 and the continuous density to vanish
identically, leaving only (α, z) = (2, 1); equality fα,z (x) = fSLD (x) forces cα,z = 0 and the continuous
density to vanish identically, leaving only (α, z) = (1/2, 1/2). Finally, along z = α − 1 (α ≥ 2),
with u = 1/(α − 1) ∈ (0, 1] and x = et (t > 0),
∂
t
1
1
t
ut
(1 + u)t
− coth
ln f1+1/u,1/u (et ) =
− + coth
∂u
1+u u 2
2
2
2
  


t
ut
(1 + u)t
=
η
−η
< 0,
2
2
2


∗ (x).
so fα,α−1 (x) is strictly increasing in α ∈ [2, ∞) from fRLD (x) to fKM

5

Explicit Counterexamples and Thermal Kernel Obstruction

Theorem 9 (Exact Rational Counterexamples in Every Excluded Regime). The following explicit
parameter pairs violate operator monotonicity (and hence DPI by [6, Theorems 3 and 5]):
2

+1
1. Regime I (0 < α < 1, 0 < z < 1/2), (α, z) = (1/2, 1/4): f1/2,1/4 (x) = xx+1
has a simple
zero at w = i ∈ C+ and violates scalar monotonicity: f1/2,1/4 (1/10) = 101/110 > 29/35 =
f1/2,1/4 (2/5).
2

6

−1)(t −1)
violates scalar monotonicity:
2. Regime I, (α, z) = (1/2, 1/3): f1/2,1/3 (t2 ) = 3(t4(t
3 −1)2
f1/2,1/3 (1/100) = 11011/14800 > 81/112 = f1/2,1/3 (1/4).
2

4x
3. Regime IIa (1 < α ≤ 2, 0 < z < α/2), (α, z) = (2, 1/2): f2,1/2 (x) = (x+1)(x
2 +1) has a simple
pole at w = i ∈ C+ and violates scalar monotonicity: f2,1/2 (1) = 1 > 400/1111 = f2,1/2 (10).
3x(x+1)
4. Regime IIb (strictly scalar-increasing), (α, z) = (3/2, 1/2): f3/2,1/2 (x) = 2(x
2 +x+1) is strictly
d x(x+1)
increasing on (0, ∞) (since dx
= (x22x+1
> 0), has a simple pole at w = e2πi/3 ∈ C+
x2 +x+1
+x+1)2
(minimal polynomial w2 + w + 1 = 0, numerator 3w(w + 1) = −3 ̸= 0), and fails 2-matrix
monotonicity on

!

A=

1 0
,
0 2

1 1 1
B =A+
2 1 1

!

=

3/2 1/2
1/2 5/2

!

≥ A > 0,

!

1
for which f3/2,1/2 (A) = diag(1, 9/7), f3/2,1/2 (B) = 70

81 6
, and
6 93

1 11 6
D := f3/2,1/2 (B) − f3/2,1/2 (A) =
,
70 6 3
!

3
det D = −
< 0,
4900


10

1
1 −2 D
−2


!

=−

1
< 0.
70


3

6t
5. Regime III (α > 2, α/2 ≤ z < α − 1), (α, z) = (4, 2): f4,2 (t2 ) = (t2 +1)(t
2 +t+1) violates scalar
monotonicity: f4,2 (1) = 1 > 2000/3737 = 6000/11211 = f4,2 (100).

Proof. Each rational formula is obtained by direct substitution into (4) and polynomial cancellation.
For item (4), (M 2 + M + I)f3/2,1/2 (M ) = 32 M (M + I) holds for both M = A and M = B
(with M 2 + M + I strictly positive definite since M > 0). Positive semidefiniteness of B − A
follows from v T (B − A)v = 12 (v1 + v2 )2 ≥ 0, while v T Dv = −1/70 < 0 at v = (1, −2)T shows
f3/2,1/2 (B) ̸≥ f3/2,1/2 (A). All scalar inequalities and matrix equations are verified in exact integer
arithmetic.
Finally, we note a sharp obstruction to extending the real-frequency thermal-state convolution
formula of [7, Theorem 32 and Lemma 33] (Section 8 of [7]; see also the second open question in [7,
Section 11], asking for appealing expressions for parameterized thermal states and time-evolved
states for α > 1) to α > 1.
Proposition 10 (Exponential Growth of the Thermal Kernel for α > 1). For every α > 1 and
z > 0, the even function
ψα,z (ω) := 2 ζα,z (e−ω , 1)

(e−ω − 1)2
ω 2 (e−ω + 1)

(ω ∈ R \ {0})

satisfies the exact asymptotic relation
ψα,z (ω) =


e(α−1)|ω|/z
2z
1 + o(1)
2
α(α − 1)
ω

(|ω| → ∞).

(21)

Consequently, ψα,z is not in L1 (R) and does not define a tempered
distribution; therefore no realR∞
valued integrable function (or tempered distribution) f satisfies −∞
f (t)eitω dt = ψα,z (ω) for all
ω ∈ R.
Proof. Since ψα,z (−ω) = ψα,z (ω), assume ω > 0 and write r := α − 1 > 0. From (3),
ψα,z (ω) =

2z (erω/z − 1)(1 − e−αω/z )(1 − e−ω )
.
αr
(1 − e−ω/z ) ω 2 (1 + e−ω )

As ω → +∞, every factor of the form 1 ± e−cω (c > 0) converges to 1, while erω/z − 1 =
erω/z (1 − e−rω/z ), yielding (21). Since r/z > 0, ψα,z (ω) grows faster than every polynomial as
|ω| → ∞, so it is neither integrable nor tempered (and cannot be the Fourier transform of any
f ∈ L1 (R) or tempered distribution).
Remark 11. Proposition 10 does not rule out all appealing expressions for α > 1, only the direct
real-frequency Fourier convolution ansatz of [7, Lemma 33]. Any alternative representation must
absorb the exponential factor e(α−1)|ω|/z , for instance via an imaginary-time (KMS) shift.
Remark 12 (Relation to Prior Operator-Monotonicity Literature). The exact characterization of
operator monotonicity for single power-difference ratios (xa − 1)/(xb − 1) and related symmetric
means has been studied extensively in matrix analysis (see, for example, [2] and [8] for the divergence
DPI context). To keep the resolution of the two-parameter α-z family (4) self-contained, our proof
derives the Pick property and exact Nevanlinna representation directly from Lemma 3 and Lemma 4
without invoking external classifications of four-exponent power ratios.

6

Verification Architecture and Scope Calibration

The repository accompanies this paper with a four-layer verification suite whose components are
strictly separated by assurance level (Table 1). No analytical claim is represented as formally
proved in Lean. In pure-Init Lean 4.36.0 (zero Mathlib, zero sorry, zero Classical.choice,
11


zero native_decide, and zero Lean.ofReduceBool), the kernel checks the cleared Cayley identities, the trigonometric denominator identity, the cross-multiplied monotonicity lemmas, the
cleared sum rules, the boundary algebraic decompositions, the region equivalence, Zhang inclusion, widening witnesses, slice equivalences, the 2 × 2 matrix equations and negativity witness at
(α, z) = (3/2, 1/2), and the final integer comparisons for the four scalar counterexamples. The
rational evaluations linking fα,z to those four scalar fractions are verified in exact rational arithmetic in Layer 1 (scripts/verify_zero_float.py) rather than inside Lean. Note also that the
Lean lemma excluded_alpha_gt_1_not_int certifies the integer-parameter case only; the general
real-parameter exclusion is proved in Section 3.4.
Layer

Artifact

Scope and Exact Status

Layer 1 (Exact
Q)

scripts/verify_zero_float.py

Layer 2 (Tests +
contrast)

tests/test_c82.py,
scripts/independent_mpmath_
check.py

Layer 3 (Lean
4.36.0)

lean/AlphaZFisherC82.lean,
lean/AuditAxioms.lean

Prose analysis

Sections 3 to 5 of this paper

Zero-float AST (0,0,0), 0 asserts; Cayley
identities over Q(i), sum rules, boundary
identities, all 5 counterexamples, region grid
(256 points); byte-identical check mode in
normal and -O runs.
pytest -v -W error (7/7 passed);
independent 40-digit mpmath check of (16)
(16 cases, max err 1.61 × 10−40 ), integral
identity (0.0), cut formula (2.30 × 10−41 ),
monotonicity, and (21).
Pure Init, 39/39 theorems
⊆ {propext, Quot.sound}, 0 warnings
(warnings-as-errors build), fresh kernel replay
exit 0. Covers cleared Cayley identities, trig
denominator, monotonicity helper, sum rules,
SLD/RLD/boundary algebra, region
equivalence, Zhang inclusion, widening
witnesses, slices, the 2 × 2 matrix
counterexample at (3/2, 1/2), and the final
integer comparisons (plus w = i /
w2 + w + 1 = 0 identities) for the four scalar
counterexamples. Linking the four scalar
fractions to fα,z is verified in Layer 1.
Complex analysis (holomorphy, zero-freeness,
bounded-argument maximum principle,
Stieltjes inversion), Loewner and Petz
theorems, ϕ-convexity, η-monotonicity, and
(21) asymptotics.

Table 1: Exact separation between machine-checked algebraic core, exact-rational verification,
independent numerical cross-check, and prose analytic proofs.

References
[1] K. M. R. Audenaert and N. Datta, α-z-Rényi relative entropies, Journal of Mathematical
Physics 56(2), 022202 (2015).
[2] F. Hiai, Concavity of certain matrix trace and norm functions, Linear Algebra and its
Applications 439(5), 1568-1589 (2013).
[3] K. Löwner, Über monotone Matrixfunktionen, Mathematische Zeitschrift 38, 177-216 (1934).
[4] E. A. Morozova and N. N. Chentsov, Markov invariant geometry on manifolds of states,
Journal of Soviet Mathematics 56(5), 2648-2669 (1991).
12


[5] H. S. Murray, D. Estrada, and M. M. Wilde, Quantum Fisher information matrices for
time-evolved bosonic Gaussian thermal states, arXiv:2611.21889 [quant-ph] (2026).
[6] D. Petz, Monotone metrics on matrix spaces, Linear Algebra and its Applications 244, 81-96
(1996).
[7] M. M. Wilde, Quantum Fisher information matrices from Rényi relative entropies,
arXiv:2510.02218v2 [quant-ph] (2025).
[8] H. Zhang, From Wigner-Yanase-Dyson conjecture to Carlen-Frank-Lieb conjecture, Advances in
Mathematics 365, 107053 (2020), arXiv:1811.01205.

13
