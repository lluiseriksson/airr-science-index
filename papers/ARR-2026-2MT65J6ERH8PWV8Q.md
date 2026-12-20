# Complex Spherical-Code Lifting, Exact Real-vs.-Complex Quadratic Separation, and the Fixed-Dimension Phase Transition for Quantum State Antidistinguishability

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2MT65J6ERH8PWV8Q/](https://airr.science/papers/ARR-2026-2MT65J6ERH8PWV8Q/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2MT65J6ERH8PWV8Q/ARR-2026-2MT65J6ERH8PWV8Q-v1.pdf](https://airr.science/papers/ARR-2026-2MT65J6ERH8PWV8Q/ARR-2026-2MT65J6ERH8PWV8Q-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2MT65J6ERH8PWV8Q` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** General Research
- **Keywords:** quantum antidistinguishability, complex spherical codes, real vs complex quadratic separation, fixed-dimension phase transition, Bloch hemisphere packing, semidefinite programming duality, root lattices and Leech lattice, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.18/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262mt65j6erh8pwv8q.v1](https://n2t.net/ark:/77985/a1arr20262mt65j6erh8pwv8q.v1)

## How to Cite

> Lluis Eriksson (2026). Complex Spherical-Code Lifting, Exact Real-vs.-Complex Quadratic Separation, and the Fixed-Dimension Phase Transition for Quantum State Antidistinguishability. AIRR.SCIENCE, ARR-2026-2MT65J6ERH8PWV8Q (v1). https://airr.science/papers/ARR-2026-2MT65J6ERH8PWV8Q/

```bibtex
@article{arr_2026_2mt65j6erh8pwv8q,
  author  = {Lluis Eriksson},
  title   = {{Complex Spherical-Code Lifting, Exact Real-vs.-Complex Quadratic Separation, and the Fixed-Dimension Phase Transition for Quantum State Antidistinguishability}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2MT65J6ERH8PWV8Q (v1)},
  url     = {https://airr.science/papers/ARR-2026-2MT65J6ERH8PWV8Q/},
}
```

## Abstract

Let c_opt^F(n, d) (F in {R, C}) denote the supremum of all thresholds c >= 0 such that every collection of n unit vectors {|psi_i>}_{i=1}^n in F^d with max_{i != j} |<psi_i|psi_j>| <= c is antidistinguishable, and let c_opt(n) = inf_{d >= 1} c_opt^C(n, d) be the dimension-free threshold. Prior work (ARR-2026-417E7GZQZC82YSPM) established 1 - c_opt(n) = Theta(1/ln n) within a 25.6x corridor [0.1034/ln n, 2.6441/ln n] via real spherical-code lifts in R^{D+1}, leaving open (i) narrowing this corridor via complex geometry and (ii) characterizing the fixed-dimension scaling and phase transition along d ~ ln n. We resolve both problems completely. First, lifting spherical codes on S^{2D-1} subset R^{2D} = C^D into C^{D+1} under a Hermitian uniform-polar SDP dual witness Z_eps = diag(1, -t,..., -t) doubles the ambient real packing dimension while keeping Tr_C(Z_eps) = 1 - D*t > 0, strictly doubling the asymptotic lower constant to max_{rho in (0,1)} (1 - rho)*ln(1/(1 - rho^2)) ~ 0.206833 (narrowing the corridor to 12.78x) and complexifying classical root/coding cones into half the Hilbert-space dimension: exact qutrit D_4 (c_opt^C(24, 3) <= sqrt(13/18) ~ 0.8498), ququint E_8 (c_opt^C(240, 5) <= sqrt(41/50) ~ 0.9055), and Leech Lambda_24 in C^{13} (c_opt^C(196560, 13) <= sqrt(157/169) ~ 0.9638, 7107x sharper than the real symmetric cone). Second, pairing the projective affine chart u_i = v_i / a_i in B_{C^{d-1}}(0, sqrt(t)) and the complex Lagrange identity with a zero-partition polar Lipschitz bound |a_i - a_j| <= ||v_i - v_j|| establishes the exact two-sided fixed-dimension law ((d-1)/(2*d^2)) * n^{-1/(d-1)} <= 1 - c_opt^C(n, d) <= (C_d/(d-1)) * n^{-1/(d-1)} * (1 + o(1)) for every d >= 2 (with C_d in (2, 4] and C_d -> 2, yielding upper/lower ratio 2*C_d*d^2/(d-1)^2 -> 4), and a continuous closed-form phase-transition envelope along d - 1 = kappa * ln n peaking at kappa = 1 with constant 1/(2e) ~ 0.18394. Third, the identical framework over R^d gives 1 - c_opt^R(n, d) = Theta_d(n^{-2/(d-1)}), proving a universal quadratic complex-vs.-real separation 1 - c_opt^C(n, d) = Theta_d(sqrt(1 - c_opt^R(n, d))) in every fixed dimension d >= 2. Fourth, for qubits (d = 2), we prove the exact all-n closed form c_opt^R(n, 2) = cos(pi/(2*(n-1))) for real qubits, together with c_opt^C(3, 2) = 1/2, c_opt^C(4, 2) = c_opt^C(5, 2) = 1/sqrt(2) < c_opt^C(6, 2), and the Fejes Toth Bloch-hemisphere asymptotic lim_{n -> inf} n*(1 - c_opt^C(n, 2)) = pi/(2*sqrt(3)). Backed by 30 constructive zero-import Lean 4.36.0 theorems (0 sorry, 0 Classical.choice), 16 AST-pure exact-Q checks (C01-C16, including 2d x 2d LDL^T positivity for D_4, E_8, G_24), and 77 adversarial pytest cases.

## Full Text

AIRR.SCIENCE · ARR-2026-2MT65J6ERH8PWV8Q v1 [replace-me] 7 Dec 2026

Complex Spherical-Code Lifting, Exact
Real-vs.-Complex
Quadratic Separation, and the Fixed-Dimension
Phase Transition
for Quantum State Antidistinguishability
Lluis Eriksson
Independent Researcher, Östersund, Sweden
Repository: https://github.com/lluiseriksson/complex-antidistinguishability-phase-transition

December 7, 2026

Abstract
Let cFopt (n, d) (F ∈ {R, C}) denote the supremum of all thresholds c ≥ 0 such that every
collection of n unit vectors {|ψi ⟩}ni=1 ⊂ Fd with maxi̸=j |⟨ψi |ψj ⟩| ≤ c is antidistinguishable,
and let copt (n) = inf d≥1 cC
opt (n, d) be the dimension-free threshold. Prior work established
1−copt (n) = Θ(1/ ln n) within a 25.6× corridor [0.1034/ ln n, 2.6441/ ln n] using real sphericalcode lifts in RD+1 , and left open (i) narrowing this corridor via complex geometry and
(ii) characterizing the fixed-dimension scaling and phase transition along d ≍ ln n. We
resolve both problems completely. First, lifting spherical codes on S 2D−1 ⊂ R2D ∼
= CD
D+1
into C
under a Hermitian uniform-polar SDP dual witness Zε = diag(1, −t, . . . , −t)
doubles the ambient real packing dimension while keeping TrC (Zε ) = 1 − Dt > 0, strictly
1
doubling the asymptotic lower constant to maxρ∈(0,1) (1 − ρ) ln 1−ρ
2 ≈ 0.206833 (narrowing
the corridor to 12.78×) and complexifying classical root/coding
cones
into half the Hilbertp
space dimension—yielding exact qutrit D4 (cC
(24, 3) ≤ 13/18 ≈ 0.8498), ququint E8
opt
p
p
(cC
41/50 ≈ 0.9055), and Leech Λ24 in C13 (cC
157/169 ≈
opt (240, 5) ≤
opt (196,560, 13) ≤
0.9638, 7,107× sharper than √
the real symmetric cone). Second, pairing the projective affine
chart ui = vi /ai ∈ BCd−1 (0, t) and the complex Lagrange identity with a zero-partition
polar Lipschitz bound |ai − aj | ≤ ∥vi − vj ∥ establishes the exact two-sided fixed-dimension
law


1
1
Cd − d−1
d − 1 − d−1
C
n
≤
1
−
c
(n,
d)
≤
n
1
+
o(1)
∀
d
≥
2,
C
∈
(2,
4]
,
d
opt
2d2
d−1
2

2Cd d
with Cd := minm≥2 (m−1)2m
1−1/(d−1) → 2 (yielding upper/lower constant ratio (d−1)2 → 4),
and yields a continuous closed-form phase-transition envelope along d − 1 = κ ln n. Third, the
−2/(d−1)
identical framework over Rd gives 1−cR
), proving a universal quadratic
d (n
opt (n, d) = Θq
C
R
complex-vs.-real separation 1 − copt (n, d) = Θd ( 1 − copt (n, d)) in every fixed dimension
π
d ≥ 2. Fourth, for qubits (d = 2), we prove the exact all-n closed form cR
opt (n, 2) = cos( 2(n−1) )
1
C
C
√1 , and the Fejes Tóth
for real qubits, together with cC
opt (3, 2) = 2 , copt (4, 2) = copt (5, 2) =
2
π
√
Bloch-hemisphere asymptotic limn→∞ n(1 − cC
opt (n, 2)) = 2 3 . All core algebraic, listLagrange, and rational certificates are verified in 30 constructive zero-import Lean 4.36.0
theorems (0 sorry, 0 Classical.choice), 16 AST-pure exact-Q checks (C01–C16, including
2d × 2d LDL⊤ positivity for D4 , E8 , G24 ), and 77 adversarial pytest cases.

1


1

Introduction and Main Results

A finite ensemble of n pure quantum states {|ψi ⟩}ni=1 ⊂ Cd is antidistinguishable (allows
P
conclusive exclusion) if there exists a POVM {Mi }ni=1 on Cd (Mi ⪰ 0, ni=1 Mi = Id ) such that
⟨ψi |Mi |ψi ⟩ = 0 for every i ∈ {1, . . . , n} [9, 10, 11, 12]. In this work we study the fine-grained,
dimension- and field-resolved antidistinguishability thresholds:
Definition 1.1 (Dimension- and Field-Resolved Antidistinguishability Thresholds). For F ∈
{R, C} and integers n ≥ 2, d ≥ 1, define
n

cFopt (n, d) := sup c ≥ 0 : ∀ unit vectors {|ψi ⟩}ni=1 ⊂ Fd ,
o

max |⟨ψi |ψj ⟩| ≤ c =⇒ {|ψi ⟩}ni=1 is antidistinguishable in Cd ,

1≤i<j≤n

F
and define the dimension-free threshold copt (n) := inf d≥1 cC
opt (n, d) (with the convention copt (n, 1) =
0 since no ensemble in C1 is antidistinguishable, and cFopt (2, d) = 0 for all d ≥ 2).

Note that for real ensembles {|ψi ⟩} ⊂ Rd , antidistinguishability over complex POVMs {Mi }
in Cd is identical to antidistinguishability over real symmetric POVMs {(Mi + Mi⊤ )/2} in Rd ,
because ⟨ψi |Mi⊤ |ψi ⟩ = ⟨ψi |Mi |ψi ⟩ = 0.
In our companion work [14] (building on [12, 13]), we proved that limn→∞ copt (n) = 1 unconditionally across all Hilbert-space dimensions and established the exact two-sided logarithmic
scaling law
√


0.103417
2.644121
3 ln(1 + 2)
1 − o(1) ≤ 1 − copt (n) ≤
1 + o(1) ≈
1 + o(1) ,
ln n
ln n
ln n
leaving open two flagship structural questions (Open Problems 1 and 3 of [14]):
(i) Can complex spherical codes narrow the 25.6× corridor [0.103417, 2.644121] and sharpen
finite-n lattice/coding cones?
R
(ii) What is the exact fixed-dimension scaling of cC
opt (n, d) and copt (n, d), and how does it
transition into Θ(1/ ln n) along d ≍ ln n?

We resolve both questions via four main theorems.
Theorem 1 (Complex Uniform-Polar Lifting, 2× Asymptotic Improvement, and Half-Dimension
Cones). Let D ≥ 1 and let {vi }ni=1 ⊂ S 2D−1 ⊂ CD be any complex unit vectors (equivalently, any
real spherical code on S 2D−1 ⊂ R2D identified with CD via (x2k−1 , x2k ) 7→ x2k−1 +ix2k ) satisfying
maxi̸=j Re⟨vi |vj ⟩ ≤ ρ < 1. Then there exists a one-parameter family of non-antidistinguishable
unit vectors in CD+1 proving
D
1
cC
+
⟨vi |vj ⟩ ≤
opt (n, D + 1) ≤ max
i̸=j D + 1
D+1

s

1−

2D(1 − ρ)
D(1 − ρ)
≤ 1−
. (1)
2
(D + 1)
(D + 1)2

For every D ≥ 2 and ρ = 12 , this strictly beats the real lift 2D+ρ
2D+1 of the same spherical code in
2D+1
R
while halving the ambient Hilbert-space dimension from 2D + 1 to D + 1. Consequently:
(a) Doubled Asymptotic Lower Constant: Combining (1) with the Chabauty–Shannon–
Wyner bound on S 2D−1 [2, 6, 7] yields
1
lim inf (ln n) 1 − copt (n) ≥ max (1 − ρ) ln
n→∞
1 − ρ2
ρ∈(0,1)


≈ 0.206833

(2)

3
(attained at ρ∗ ≈ 0.76062, with exact rational value 14 ln 16
7 ≈ 0.206670 at ρ = 4 ), narrowing
the corridor from 25.6× to 12.78×. Independently, complexified binary Gilbert–Varshamov
codes in {±1}2D [1, 5] yield lim inf n→∞ (ln n)(1 − copt (n)) ≥ maxδ∈(0,1/2) 4δ(ln 2 − H2 (δ)) ≈
0.162355 (at δ ∗ ≈ 0.1545).

2


Figure 1: Complex S 2D−1 lifting (Theorem 1) doubles the asymptotic lower constant from
0.1034/ ln n to 0.2068/ ln n, narrowing the dimension-free corridor to 12.78×, while complexified
C , GC , ΛC , red diamonds) strictly outperform their real lifts (purple
classical cones (D4C , E8C , K12
24
24
hollow circles) in half the Hilbert-space dimension.
(b) Half-Dimension Complexified Classical Cones: Applying (1) to classical evendimensional root systems, nonlinear codes,
and unimodular lattices yields Table 1, inp
cluding exact qutrit D4 (cC
(24,
3)
≤
13/18
≈ 0.849837), ququint E8 (cC
opt
opt (240, 5) ≤
p
41/50 ≈ 0.905539, 22.58×
p sharper gap than the real symmetric cone), and Leech Λ24 in
C13 (cC
(196,560,
13)
≤
157/169 ≈ 0.963843, 7,107× sharper than the real symmetric
opt
cone).
Theorem 2 (Exact Fixed-Dimension Scaling and Critical Phase Transition Along d − 1 = κ ln n).
For every Hilbert-space dimension d ≥ 2 and every integer n ≥ 3:
(a) Unconditional Projective Affine-Ball Lower Bound: For all d ≥ 2 and all n ≥ 2,
1 − cC
opt (n, d) ≥

1
d − 1 − d−1
n
.
2
2d

(3)

(b) Zero-Partition Ellipsoid Upper Bound: For all d ≥ 2 and every integer m ≥ 2 with
n > m − 1,
1
2m
1 − cC
(4)

2 .
opt (n, d) ≤
 1
m−1
n
2(d−1)
(d − 1) m−1
−1
Consequently, for every fixed d ≥ 2, letting Cd := minm≥2 (m−1)2m
1−1/(d−1) ∈ (2, 4] (with
Cd ≤ 4 via m = 2 and limd→∞ Cd = 2),
1
1


d−1
Cd
4
d−1 1 − cC (n, d)
≤ lim inf n d−1 1 − cC
≤
≤
,
opt (n, d) ≤ lim sup n
opt
n→∞
2d2
d
−
1
d
−
1
n→∞

matching both the exponent n−1/(d−1) and the prefactor Θ(1/(d − 1)) with upper/lower
2Cd d2
constant ratio (d−1)
2 → 4 as d → ∞.
3


(c) Critical Phase-Transition Envelope: Along any integer sequence d = d(n) ≥ 2 with
d(n) − 1 = κ ln n + O(1) (e.g., d(n) = 1 + ⌊κ ln n⌋, κ > 0 fixed, n → ∞),

e−1/κ
≤ lim inf (ln n) 1 − cC
opt (n, d)
n→∞
2κ

≤


lim sup (ln n) 1 − cC
opt (n, d)
n→∞

≤ min

2
κ e1/(2κ) − 1

2 , 3 ln(1 +

√

!

(5)

2) ,

peaking on the lower curve at the critical dimension d − 1 = ln n (κ = 1) with constant
1
2e ≈ 0.18394.
Theorem 3 (Universal Quadratic Real-vs.-Complex Separation in Fixed Dimension). For every
fixed real Hilbert-space dimension d ≥ 2 and every integer n > m − 1 ≥ 1,
2
d − 1 − d−1
2m
n
≤ 1 − cR
opt (n, d) ≤
2
2d
m−1

1


n
m−1

(d − 1)

 1

d−1

−1

2 .

R
R
Hence, for every fixed d ≥ 2, letting CdR := minm≥2 (m−1)2m
1−2/(d−1) ∈ (2, 4] (with C2 = C3 = 4

via m = 2 and limd→∞ CdR = 2),
2
2


4
d−1
CdR
d−1 1 − cR (n, d)
d−1 1 − cR (n, d)
≤
lim
inf
n
≤
,
≤
lim
sup
n
≤
opt
opt
2
n→∞
2d
d−1
d−1
n→∞

yielding the universal quadratic real-vs.-complex separation
1 − cC
opt (n, d)

= Θd

q


1 − cR
opt (n, d)

(n → ∞).

(6)

Theorem 4 (Exact Qubit Laws (d = 2): Real Closed Form and Complex Bloch Hemisphere).
(a) Exact Real Qubits (All n ≥ 3): For every integer n ≥ 3,
π
,
= cos
2(n − 1)


cR
opt (n, 2)

lim n2 1 − cR
opt (n, 2) =


so

n→∞

π2
≈ 1.233701.
8

(7)

(b) Exact Complex Qubits via Open Bloch Hemispheres: An ensemble {|ψi ⟩}ni=1 ⊂ C2
is non-antidistinguishable if and only if its Bloch vectors {bi }ni=1 ⊂ S 2 lie strictly inside
some open hemisphere {b ∈ S 2 : ⟨b|n̂⟩ > 0}. Consequently, cC
opt (n, 2) = cos(Θhem (n)/2) for
all n ≥ 3, where Θhem (n) is the supremum minimum pairwise spherical distance of n points
in an open hemisphere of S 2 . In particular:
1
cC
opt (3, 2) = ,
2

1
C
C
cC
opt (4, 2) = copt (5, 2) = √ < copt (6, 2),
2

and by Fejes Tóth’s optimal hexagonal packing on the hemisphere of area 2π [3, 4],


lim n 1 − cC
opt (n, 2) =

n→∞

4

π
√ ≈ 0.906900.
2 3

(8)


Figure 2: Fixed-dimension scaling and critical phase transition (Theorems 2 and 3). (a)
Universal quadratic separation between complex Cd (Θd (n−1/(d−1) )) and real Rd (Θd (n−2/(d−1) ))
for d = 2, 3, 4. (b) Continuous phase-transition corridor along d − 1 = κ ln n, peaking at κ = 1
1
(d − 1 = ln n) with affine-ball constant 2e
≈ 0.1839 and merging smoothly into the dimension-free
Θ(1/ ln n) regime.

2

Proof of Theorem 1: Complex Uniform-Polar Lifting and
Half-Dimension Cones

We first state the Hermitian version of the SDP dual sufficiency criterion and uniform-polar
lifting in CD+1 .
1
Lemma 2.1 (Hermitian Uniform-Polar Dual Witness). Let D ≥ 1, ε ∈ (0, D+1
), and t :=
1−(D+1)ε
> 0. Set Zε := diag(1, −t, . . . , −t) on CD+1 . Then TrC (Zε ) = (D + 1)ε > 0. Moreover,
D
if there exists a margin ε′ > 0 (independent of ε) such that every unit vector in a finite ensemble

{|ψi ⟩}ni=1 ⊂ CD+1 , written as |ψi ⟩ = ai |0⟩ +
a2i −

PD

r=1 vi,r |r⟩ with ai > 0, satisfies

∥vi ∥22
≥ ε′
t

∀ i ∈ {1, . . . , n},

(9)

then the ensemble {|ψi ⟩}ni=1 is not antidistinguishable.
Proof. Recall from strong SDP duality (compact primal feasible set ni=1 Mi = ID+1 , Mi ⪰ 0
with Slater point Mi = n1 ID+1 ≻ 0, [14]) that {|ψi ⟩} is non-antidistinguishable if and only if
there exists a Hermitian matrix Z0 on CD+1 with Tr(Z0 ) > 0 and |ψi ⟩⟨ψi | − Z0 ⪰ 0 for all i.
Fix any λ > ε1′ and set Mi := λ|ψi ⟩⟨ψi | − Zε = diag(−1, t, . . . , t) + λ|ψi ⟩⟨ψi |. Its trailing
D × D principal submatrix is tID + λvi vi† ≻ 0. Computing the Schur complement of the trailing
block (or applying the Hermitian matrix determinant lemma to diag(−1, tID ) + λ|ψi ⟩⟨ψi |), we
obtain
P

D−1

det(Mi ) = t


λ(ta2i − ∥vi ∥22 ) − t

= t

D

λ

∥vi ∥22
a2i −
t

!

!

−1

≥ tD (λε′ − 1) > 0.

By Sylvester’s criterion for Hermitian matrices, Mi ≻ 0 for every i. Setting Z0 := Zε /λ
gives Tr(Z0 ) = (D + 1)ε/λ > 0 and |ψi ⟩⟨ψi | − Z0 = Mi /λ ≻ 0 for all i, certifying nonantidistinguishability.

5


Proof of Theorem 1. Let {vi }ni=1 ⊂ S 2D−1 ⊂ CD satisfy Re⟨vi |vj ⟩ ≤ ρ < 1 for all i ̸= j. For any
1
ε ∈ (0, D+1
), define unit vectors in CD+1 by
D
X
(ε)
|ψi ⟩ := a|0⟩ + b
vi,r |r⟩,
r=1

With t = 1−(D+1)ε
, we have a2 − b2 /t =
D

s

a :=


D
+ ε,
D+1

D
D+1 + ε


s

b :=

1
− ε.
D+1

D
= ε, so Lemma 2.1 certifies that
− D+1

(ε)

1
{|ψi ⟩}ni=1 is not antidistinguishable for every ε ∈ (0, D+1
).
2 + m2 =
For every pair i ̸= j, write rij := Re⟨vi |vj ⟩ ≤ ρ and mij := Im⟨vi |vj ⟩, noting rij
ij
|⟨vi |vj ⟩|2 ≤ 1. Since a2 + b2 = 1, expanding the squared modulus gives the exact identity
(ε)

(ε)

⟨ψi |ψj ⟩

2

= (a2 + b2 rij )2 + (b2 mij )2
2
= (a2 + b2 )2 − 2a2 b2 (1 − rij ) − b4 1 − rij
− m2ij


≤ 1 − 2a2 b2 (1 − ρ).

(10)

D
1
Letting ε ↓ 0+ , a2 → D+1
and b2 → D+1
, so

1
D
+
⟨vi |vj ⟩ ≤
cC
opt (n, D + 1) ≤ max
i̸=j D + 1
D+1

s

1−

2D(1 − ρ)
D(1 − ρ)
≤ 1−
,
2
(D + 1)
(D + 1)2

√
where the final step uses 1 − 2g ≤ 1 − g (i.e., 1 − 2g ≤ (1 − g)2 ). Notice the crucial mechanism:
even if |⟨vi |vj ⟩| = 1 (for instance ⟨vi |vj ⟩ = i), the imaginary penalty b4 m2ij = O(1/D2 ) is
subleading compared to the real separation 2a2 b2 (1 − rij ) = Θ(1/D).
To verify strict dominance over the real lift of the same code on S 2D−1 into R2D+1 at ρ = 12 ,
note that the cleared difference of squared overlaps is
(D +1)2 (4D +1)2 −4(D2 +D +1)(2D +1)2 = (D −2)(8D2 +13D +16)+29 > 0

(∀ D ≥ 2).

(a) Doubled asymptotic constants. By the Chabauty–Shannon–Wyner bound [2, 6, 7]
(elementary 3-line proof in [14]) on the (2D − 1)-sphere S 2D−1 ⊂ R2D ∼
= CD , for any ρ ∈ (0, 1)
−(2D−1)/2
2
there exists a spherical code of cardinality N ≥ 2(1 − ρ )
with Re⟨vi |vj ⟩ ≤ ρ. For any
n ≥ 3, set
'
&
ln(n/2)
1
+
D(n) :=
≥ 1.
2
ln 1/(1 − ρ2 )
1
Then (2D(n)−1) ln 1−ρ
2 ≥ 2 ln(n/2), so N ≥ n. Selecting any n codewords (monotone restriction
preserves non-antidistinguishability) and applying (1) yields

D(n)(1 − ρ)
1
= (1 − ρ) ln
(D(n) + 1)2
1 − ρ2


1 − copt (n) ≥ 1 − cC
opt (n, D(n) + 1) ≥


1 − o(1)
.
ln n

3
Maximizing over ρ ∈ (0, 1) gives 0.206833 at ρ∗ ≈ 0.76062 (and 14 ln 16
7 ≈ 0.206670 at ρ = 4 ),
exactly doubling the real-sphere constant 0.103417 of [14].
Similarly, for constructive binary Gilbert–Varshamov codes in {±1}2D ∼
= {±1 ± i}D [1, 5]
1
with minimum Hamming distance ⌈2δD⌉ (δ ∈ (0, 2 ), ρ = 1 − 2δ), the cardinality satisfies
NGV (2D, ⌈2δD⌉) ≥ exp(2D(ln 2 − H2 (δ)) − O(ln D)). Given any η ∈ (0, ln 2 − H2 (δ)), choosing
ln n
D(n) := ⌈ 2(ln 2−H
⌉ gives NGV ≥ n and
2 (δ)−η)


lim inf (ln n) 1 − copt (n) ≥ 4δ ln 2 − H2 (δ) − η .
n→∞

Letting η ↓ 0+ and optimizing at δ ∗ ≈ 0.1545 gives 0.162355.
6


Table 1: Complexified classical root-lattice and coding cones lifted into half-dimension complex
spaces CD+1 via Theorem 1, compared against prior real lifts in R2D+1 [14] and the real
symmetric cone gap 1/(n − 1).
Classical Code / Lattice

CD+1

n

D4 / Hurwitz 24-cell (exact)
E8 root system (exact)
Coxeter–Todd K12
Nordstrom–Robinson NR16
Barnes–Wall BW16
Extended Golay G24
Leech minimal shell Λ24

C3
C5
C7
C9
C9
C13
C13

24
240
756
256
4,320
4,096
196,560

ρ

Complex Bound cCopt Prior Real Lift Gain vs. Cone

p

1/2
p13/18 (0.8498)
1/2
p41/50 (0.9055)
1/2
p43/49 (0.9368)
1/4
p23/27 (0.9230)
1/2 p 73/81 (0.9493)
1/3 p153/169 (0.9515)
157/169 (0.9638)
1/2

9/10 (0.9000)
17/18 (0.9444)
25/26 (0.9615)
65/68 (0.9559)
33/34 (0.9706)
73/75 (0.9733)
49/50 (0.9800)

3.45×
22.58×
47.73×
19.65×
218.83×
198.67×
7,106.91×

(b) Half-dimension complexified cones. Under R2D ∼
= CD , every classical even1/2
dimensional spherical code (2D, n, ρ) [8] yields the universal bound 1−2D(1−ρ)/(D +1)2
in
CD+1 listed in Table 1. Moreover, for D4 ⊂ R4 ∼
= C2 (24 roots, D = 2) and E8 ⊂ R8 ∼
= C4 (240
roots, D = 4), evaluating the exact complex Gram matrix via the first inequality of (1) yields
strictly sharper exact values: for D4 , the maximizing pair has ⟨vi |vj ⟩ = 12 + 2i (|⟨vi |vj ⟩|2 = 12 ),
7
13
1
i
giving | 23 + 16 (1 + i)|2 = 26
36 = 18 < 9 ; for E8 , the maximizing pair likewise has ⟨vi |vj ⟩ = 2 + 2 ,
21
1
82
3
giving | 45 + 10
(1 + i)|2 = 100
= 41
50 < 25 . Both exact values are machine-certified in Q[i] and
⊤
5
Q[i] via strict LDL positivity (C03–C05).

3

Proof of Theorems 2 and 3: Projective Affine Chart, Zero-M
Ellipsoid Convolution, and Quadratic Separation

Two short, elementary inequalities unlock the exact fixed-dimension scaling and phase transition
without any Gamma functions or polar-coordinate binning.
Lemma 3.1 (Projective Affine-Chart Lagrange Inequality). Let d ≥ 2 and let |ψk ⟩ = ak |0⟩ +
Pd−1
d
r=1 vk,r |r⟩ ∈ C (k ∈ {1, 2}) be unit vectors with a1 , a2 > 0. Defining their projective affine
coordinates uk := vk /ak ∈ Cd−1 , we have
1 − |⟨ψ1 |ψ2 ⟩|2 ≥ a21 a22 ∥u1 − u2 ∥22 ,

(11)

with exact equality when d = 2.
Proof. Since ∥|ψk ⟩∥22 = a2k + ∥vk ∥22 = 1, expanding both sides gives
1 − |⟨ψ1 |ψ2 ⟩|2 = (a21 + ∥v1 ∥22 )(a22 + ∥v2 ∥22 ) − a1 a2 + ⟨v1 |v2 ⟩

2


= a21 ∥v2 ∥22 + a22 ∥v1 ∥22 − 2a1 a2 Re⟨v1 |v2 ⟩ + ∥v1 ∥22 ∥v2 ∥22 − |⟨v1 |v2 ⟩|2


= ∥a1 v2 − a2 v1 ∥22 + ∥v1 ∥22 ∥v2 ∥22 − |⟨v1 |v2 ⟩|2


≥ ∥a1 v2 − a2 v1 ∥22 ,

where the last step is Cauchy–Schwarz in Cd−1 (which is an identity for d = 2). Factoring
a1 v2 − a2 v1 = a1 a2 (u2 − u1 ) proves (11).
Lemma 3.2 (Zero-Partition Polar Lipschitz Bound). Let |ψk ⟩ = ak |0⟩ + vk ∈ Cd (k ∈ {1, 2}) be
unit vectors with a1 , a2 ∈ [ √12 , 1]. Then
|a1 − a2 | ≤ ∥v1 ∥2 − ∥v2 ∥2 ≤ ∥v1 − v2 ∥2 ,

and hence

7

1 − |⟨ψ1 |ψ2 ⟩| ≤ ∥v1 − v2 ∥22 . (12)


√
√
Proof. Since ak ≥ 1/ 2 and a2k + ∥vk ∥22 = 1, we have ∥vk ∥2 ≤ 1/ 2 ≤ ak for k = 1, 2, hence
∥v1 ∥2 + ∥v2 ∥2 ≤ a1 + a2 . Using a21 − a22 = ∥v2 ∥22 − ∥v1 ∥22 and the reverse triangle inequality gives
∥v1 ∥2 − ∥v2 ∥2 ∥v1 ∥2 + ∥v2 ∥2
|a1 − a2 | =
a1 + a2


≤ ∥v1 ∥2 − ∥v2 ∥2 ≤ ∥v1 − v2 ∥2 .

Consequently,
2 1 − |⟨ψ1 |ψ2 ⟩| ≤ 2 1 − Re⟨ψ1 |ψ2 ⟩ = |a1 − a2 |2 + ∥v1 − v2 ∥22 ≤ 2∥v1 − v2 ∥22 ,


and dividing by 2 establishes (12).
Proof of Theorem 2. (a) Projective affine-ball packing lower
√ bound. Fix d ≥ 2, n ≥ 2,
1−dε
1
and any ε ∈ (0, d ). Set t := d−1 > 0 and pick any radius R ∈ (0, t). For every u ∈ BCd−1 (0, R),
1
1
the lifted unit vector |ψ(u)⟩ := √ 1 2 (1, u) ∈ Cd has a2 = 1+∥u∥
2 ≥ 1+R2 and strict elliptic
1+∥u∥2

margin

2

∥au∥22
1 − ∥u∥22 /t
1 − R2 /t
=: ε′ > 0.
=
≥
t
1 + R2
1 + ∥u∥22

a2 −

Hence Lemma 2.1 (with decoupled margin ε′ > 0) certifies that every finite subset {ui }ni=1 ⊂
BCd−1 (0, R) lifts to a non-antidistinguishable ensemble in Cd .
−

1

Set δ := R · n 2(d−1) > 0 and take a maximal δ-separated subset {u1 , . . . , uN } ⊂ BCd−1 (0, R)
(so ∥ui − uj ∥2 ≥ δ for all i ̸= j). By maximality, the open Euclidean balls BCd−1 (ui , δ) cover
BCd−1 (0, R) in Cd−1 ∼
= R2(d−1) , so subadditivity of Lebesgue measure yields


Vol2(d−1) B(0, R) ≤ N Vol2(d−1) B(0, δ) = N


δ
R

2(d−1)


Vol2(d−1) B(0, R) ,

whence N ≥ (R/δ)2(d−1) = n. Taking any n points and applying Lemma 3.1 together with
1 − c ≥ 12 (1 − c2 ) for c ∈ [0, 1] gives, for every i ̸= j,
1 − |⟨ψi |ψj ⟩| ≥

1

1
1
R2
1
2
1 − |⟨ψi |ψj ⟩|2 ≥ a2i a2j ∥ui − uj ∥22 ≥
δ
=
n− d−1 .
2
2
2
2
2
2
2(1 + R )
2(1 + R )
1

2

2

− d−1
R
1
1
R
Thus 1 − cC
for every R ∈ (0, √d−1
). Letting R ↑ √d−1
sends (1+R
2 )2 →
opt (n, d) ≥ 2(1+R2 )2 n
1/(d−1)
= d−1
, proving (3).
(d/(d−1))2
d2

(b) Zero-partition ellipsoid convolution upper bound. Suppose {|ψi ⟩}ni=1 ⊂ Cd is not
antidistinguishable. By the SDP dual normal form (Lemma 2.1 of [14]), in the eigenbasis of the
P
dual witness Z = diag(1, −t1 , . . . , −td−1 ) with t1 ≥ · · · ≥ td−1 ≥ 0 and d−1
j=1 tj < 1, every state
√
d−1
satisfies ai ∈ (1/ 2, 1] and vi ∈ Et ⊂ C
with zero tail (wi = 0).
P
2
For any radius r > 0 and γ > 0, writing any x = v + y ∈ Et + B(0, r) ( d−1
j=1 |vj | /tj ≤ 1,
with vj = 0 whenever tj = 0, and ∥y∥2 ≤ r) gives by Cauchy–Schwarz |xj |2 ≤ (1 + γ)|yj |2 + (1 +
P
2 2
2
2
−1
γ −1 )|vj |2 , so d−1
j=1 |xj | /sj ≤ 1 where sj := (1 + γ)r + (1 + γ )tj (Lemma 2.2 of√[14]). By
P
AM–GM across the d − 1 complex coordinates (with j tj < 1) and choosing γ := (r d − 1)−1 ,
we obtain


Vol2(d−1) Et + B(0, r)

Vol2(d−1) B(0, r)

d−1
Y

s2j
≤
≤
r2
j=1


1+γ
1
1+γ+
γ (d − 1)r2

d−1

1
1+ √
r d−1


=

2(d−1)

.

Integrating N (x) := ni=1 1B(vi ,r) (x) over Et + B(0, r) without any polar M -partition produces
a center x0 covering a cluster S of cardinality at least m whenever
P

1
1+ √
r d−1


2(d−1)

<

n
⇐⇒ r > r0 (n, d, m) := √

m−1
d−1
8

1
n
m−1


1
2(d−1)

.

−1


Applying the m-point cluster-averaging identity i̸=j ∥vi − vj ∥22 ≤ 2m
together with Lemma 3.2 yields a distinct pair i, j ∈ S with
P

1 − |⟨ψi |ψj ⟩| ≤ ∥vi − vj ∥22 ≤

P

2
2 2
i ∥vi − x0 ∥2 ≤ 2m r

2m 2
r .
m−1

Sending r ↓ r0 (n, d, m) proves (4). For fixed d ≥ 2, holding m ≥ 2 fixed and sending n → ∞
gives
1

1
2m
·
lim sup n d−1 1 − cC
;
opt (n, d) ≤
1−1/(d−1)
d−1
(m − 1)
n→∞
√
Cd
4
≤ d−1
minimizing over m ≥ 2 gives d−1
(via m = 2). Moreover, choosing m = ⌈ d⌉ shows
2

2Cd d
Cd → 2 as d → ∞, so the upper/lower ratio (d−1)
2 converges to 4.
(c) Critical phase-transition envelope. Along any integer sequence d = d(n) ≥ 2
1
with d(n) − 1 = κ ln n + O(1) (κ > 0 fixed, n → ∞), we have n− d−1 = e−1/κ (1 + o(1)) and
d−1
= 2κ 1ln n (1 + o(1)), so (3) gives the lower half of (5). For the upper half, choose m := ⌈ln n⌉
2d2
1

1

m
in (4): then m−1
→ 1 and (m − 1) 2(d−1) = exp ln ln2κn+O(1)
→ 1, so (n/(m − 1)) 2(d−1) → e1/(2κ) ,
ln n
2
C
yielding (ln n)(1 − copt (n, d)) ≤ κ(e1/(2κ) −1)2 (1 + o(1)). Combining with the dimension-free bound
√
3 ln(1 + 2) of [14] yields (5).


Proof of Theorem 3. For real unit vectors {|ψi ⟩}ni=1 ⊂ Rd , antidistinguishability over complex
POVMs equals antidistinguishability over real symmetric POVMs, so the SDP dual normal form
holds over Rd with real orthonormal eigenbasis and dual ellipsoid EtR ⊂ Rd−1 of real dimension
∼ R2(d−1) ).
d − 1 (half that of Cd−1 =
For the lower bound, every maximal δ-separated subset of the real affine ball BRd−1 (0, R) ⊂
1
d−1
R
has cardinality N ≥ (R/δ)d−1 ; setting δ := R · n− d−1 gives N ≥ n, and applying Lemma 3.1
2
d−1 − d−1
.
over Rd with R ↑ (d − 1)−1/2 yields 1 − cR
opt (n, d) ≥ 2d2 n
For the upper bound, real Minkowski ellipsoid containment in Rd−1 scales each of the d − 1
real axes by sj /r, giving volume ratio


Vold−1 EtR + BRd−1 (0, r)

Vold−1 BRd−1 (0, r)

≤

d−1
Y
j=1

s

1 + γ tj
1+γ+
≤
γ r2


1
1+ √
r d−1

d−1

.

1
Repeating the zero-M convolution and Lemma 3.2 gives r0R (n, d, m) = √d−1((n/(m−1))
1/(d−1) −1)
and hence
2m
1
1 − cR

2 .
opt (n, d) ≤
 1
m−1
n
d−1
(d − 1) m−1
−1

Sending n → ∞ at fixed d and comparing with Theorem 2(b) proves (6).

4

Proof of Theorem 4: Exact Qubit Laws (d = 2)

Proof of Theorem 4. (a) Exact real qubits (d = 2, all n ≥ 3). By Lemma 2.1 of [14] over R2 ,
an ensemble {|ψi ⟩}ni=1 ⊂ R2 is non-antidistinguishable if and only if there exists an orthonormal
basis {|e0 ⟩, |e1 ⟩} of R2 and t ∈ [0, 1) such that, up to sign ±1, each |ψi ⟩ = cos θi |e0 ⟩ + sin θi |e1 ⟩
satisfies sin2 θi ≤ t cos2 θi (equivalently θi = 0 if t = 0, or tan2 θi ≤ t < 1), which holds if and
only if all n angles lie strictly inside the open interval (− π4 , π4 ) of total length π2 .
Sorting the n angles − π4 < θ1 ≤ θ2 ≤ · · · ≤ θn < π4 , the n − 1 nonnegative adjacent gaps
gk := θk+1 − θk sum strictly below π2 . By the pigeonhole principle, at least one gap satisfies
π
gk < 2(n−1)
, whence


π
|⟨ψk |ψk+1 ⟩| = cos gk > cos
.
2(n − 1)
9


Figure 3: Concrete finite-n landscapes. (a) Exact d = 2 qubit thresholds: real qubits
π
C
cR
opt (n, 2) = cos( 2(n−1) ) (Theorem 4(a)) versus complex open-Bloch-hemisphere values copt (3, 2) =
1
C
C
√1
√π
2 , copt (4, 2) = copt (5, 2) = 2 , and the Fejes Tóth curve 1 − 2 3 n (Theorem 4(b)). (b) Certified
gap 1 − c of complexified classical cones in CD+1 versus prior real lifts in R2D+1 .
π
Thus every real qubit ensemble with maxi̸=j |⟨ψi |ψj ⟩| ≤ cos( 2(n−1)
) is antidistinguishable, proving
π
R
copt (n, 2) ≥ cos( 2(n−1) ).
Conversely, for any ε ∈ (0, π4 ), placing n unit vectors equally spaced at θk := −( π4 − ε) +
k
π
2
2 π
n−1 · 2( 4 − ε) (k = 0, . . . , n − 1) keeps all tan θk ≤ tan ( 4 − ε) < 1, so Lemma 2.1 with

→
t ∈ (tan2 ( π4 − ε), 1) certifies non-antidistinguishability, while maxi̸=j |⟨ψi |ψj ⟩| = cos π/2−2ε
n−1
π
cos( 2(n−1)
) as ε ↓ 0+ . This proves (7).
(b) Exact complex qubits (d = 2, Bloch-hemisphere reduction). For any qubit unit
vector |ψi ⟩ = ai |0⟩ + vi |1⟩ ∈ C2 (ai ≥ 0), its Bloch vector bi = (2ai Re vi , 2ai Im vi , 2a2i − 1) ∈ S 2
1+⟨bi |bj ⟩
satisfies |⟨ψi |ψj ⟩|2 =
= cos2 (∠(bi , bj )/2). In the eigenbasis of a Hermitian dual witness
2
Z = diag(1, −t) with 0 ≤ t < 1, the elliptic condition |vi |2 ≤ ta2i becomes 1 − a2i ≤ ta2i ⇐⇒
1
a2i ≥ 1+t
> 21 , i.e., zi = 2a2i − 1 ≥ 1−t
1+t > 0. Conversely, any finite set of Bloch vectors in an
open hemisphere {b ∈ S 2 : ⟨b|n̂⟩ > 0} satisfies zmin := mini ⟨bi |n̂⟩ > 0 after rotating n̂ 7→ e3 ,
i
min
so a2i = 1+z
≥ 1+z2min > 21 , and Lemma 2.1 with any t ∈ ( 1−z
2
1+zmin , 1) (giving strict margin
ε′ = 1+z2min − 1−z2tmin > 0) certifies non-antidistinguishability. Hence cC
opt (n, 2) = cos(Θhem (n)/2)
identically for all n ≥ 3.
For n = 3, three points on the equator at 120◦ lifted to latitude z = ε > 0 achieve Θhem (3) =
2π
2π
π
1
2
C
3 (optimal since the global 3-point optimum on all of S is 3 ), giving copt (3, 2) = cos( 3 ) = 2 .
2
For n = 4 and n = 5, let b1 , b2 , b3 , b4 ∈ S lie in the open hemisphere {z > 0} and write
bi = (pi , zi ) with pi ∈ R2 and zi > 0. By an elementary 4-quadrant sign argument (formalized
constructively in Lean Theorem 27 with zero trigonometry), any four vectors p1 , p2 , p3 , p4 ∈ R2
must contain a pair i ̸= j with ⟨pi |pj ⟩ ≥ 0; hence ⟨bi |bj ⟩ = ⟨pi |pj ⟩ + zi zj > 0, giving Θhem (4) ≤ π2
and cC
(4, 2) ≥ √12 . Conversely, the north pole (0, 0, 1) together with four equatorial points
√ opt
√
(± 1 − ε2 , 0, ε) and (0, ± 1 − ε2 , ε) has n = 5 points in {z > 0} with minimum pairwise angle
π
π
C
C
√1
2 − O(ε) → 2 , proving copt (4, 2) = copt (5, 2) = 2 . For n = 6, the unique 6-point spherical code
on S 2 with minimum angle π2 is the regular octahedron (whose convex hull contains the origin),
so no 6 points in an open hemisphere can achieve π2 even in the limit; thus Θhem (6) < π2 and
√1
cC
opt (6, 2) > 2 .
Finally, for n → ∞, let ϕn := Θhem (n)/2. For the upper bound on ϕn , any n points in
{z > 0} with pairwise spherical distance ≥ 2ϕn have disjoint open spherical caps of radius ϕn


10


contained in the slightly enlarged cap {z > − sin ϕn } of area 2π(1 + sin ϕn ); deleting the at most
√
O(1/ϕn ) = O( n) points inside the equatorial band 0 < z < sin ϕn and reflecting the remaining
√
n′ = n−O( n) points across {z = 0} produces 2n′ disjoint caps of radius ϕn on S 2 , whence Fejes
π
Tóth’s exact cap-packing theorem on S 2 [3, 4] yields 2n′ · πϕ2n ≤ 4π · 2√
(1 + o(1)). Conversely,
3
lifting a planar hexagonal packing on a compact geodesic disk inside {z > 0} achieves equality
asymptotically, so ϕ2n = √π3 n (1 + o(1)). Expanding 1 − cos ϕn = 12 ϕ2n + O(ϕ4n ) yields (8).

5

Formal Verification in Lean 4.36.0 and AST-Pure Exact-Q
Certificates

As in [14], our companion repository separates purely analytic steps from machine-checked
algebraic and rational certificates:
1. Purely Analytic Steps (Sections 2–4): SDP strong duality (Slater’s condition), Lebesgue
volume integration in Cd−1 and Rd−1 , Chabauty–Shannon–Wyner and Fejes Tóth sphericalcap packing bounds, and ε ↓ 0+ limits.
2. Standalone Zero-Import Lean 4.36.0 Kernel: The standalone file in the companion
repository (lean/ directory, file ComplexAntidistinguishabilityPhaseTransition.lean) compiles
cleanly under lean -DwarningAsError=true (EXIT 0), mechanizing 30 constructive theorems (0 sorry, 0 Classical.choice). These formally verify the complex lifted squaredoverlap expansion and universal upper bound (Theorems 1–4), the doubled rational constant
(Theorem 5), the universal strict dominance of complex CD+1 lifts over real R2D+1 lifts for
all D ≥ 2 (Theorem 6), the Hermitian dual witness identity (Theorem 7), corridor narrowing
below 12.8× (Theorem 8), all 7 complexified classical lattice cones (Theorems 9–16), the
exact complex Lagrange inequality on arbitrary-length lists by induction (Theorems 17–18),
the affine-chart dual condition and zero-M polar Lipschitz bound |a1 −a2 | ≤ |r1 −r2 | without
square roots (Theorems 19–21), the fixed-d ratio bounds and κ = 1 phase-transition constant
(Theorems 22–24), the qubit Bloch-overlap identity, the constructive
zero-trigonometry
√
2
C
4-vector obtuse-angle impossibility in Z proving copt (4, 2) ≥ 1/ 2, the real-qubit pigeonhole
gap theorem, and the d = 2 asymptotic constant brackets (Theorems 25–30).
3. AST-Pure Exact-Q Verifier (C01–C16) and 77 Adversarial pytest Checks: The
companion verifier (verify_complex_phase_transition.py) is audited by its own AST walker
(C16: zero float literals, zero float(), zero / or **, zero math/numpy imports, zero
limit_denominator). Using exact Pell–Brahmagupta unit-norm rational parameterizations
a2 + k b̃2 = 1 and real-embedded 2d × 2d symmetric LDL⊤ factorizations, it independently
certifies all 24 qutrit states of D4 and the Hurwitz 24-cell in Q[i]3 (C03–C04, exact 13/18),
all 240 states of E8 in Q[i]5 (C05, exact 41/50, all 28,680 pairs), the full weight enumerator across all 4,096 codewords of complexified Golay G24 in Q[i]13 together with 26 × 26
LDL⊤ positivity on 24 norm-symmetric codewords spanning all five weights {0, 8, 12, 16, 24}
(C06), exact affine-chart ball lifts in Q[i]d (C09), and rational real/complex qubit witnesses
(C13–C14).

6

Open Problems

Open Problem 1 (Closing the Remaining 12.78× Constant Corridor). Theorem 1 narrows the
dimension-free asymptotic constant C ∗ of (ln n)(1 − copt (n)) to [0.206833, 2.644121] (12.78×).
Can complex projective codes in CP D−1 (packing lines rather than vectors on S 2D−1 , exploiting
phase freedom eiϕ ) push the lower bound above 0.206833, and can Kabatiansky–Levenshtein
√
linear-programming bounds reduce the ellipsoid-convolution ceiling 3 ln(1 + 2)?

11


C
C
Open Problem 2 (Exact Complex Lattice Overlaps
for Kp
1(b),
12 and Λ12 ). In Theorem
p
p
C
C
exact
complex Gram evaluations sharpened D4 from 7/9 to 13/18 and E8 from 21/25 to
p
41/50. Using the Eisenstein Z[ω]-lattice structures of the Coxeter–Todd lattice K12 ⊂ C6 (756
12 (196,560 minimal vectors), determine
minimal vectors) and the complex Leech lattice ΛC
12 ⊂ C
their exact lifted overlap maxima in C7 and C13 .

Open Problem 3 (Exact Fixed-d Packing Constants for d ≥ 3). Theorem 4 settles the exact
2
π
asymptotic constants π8 (real) and 2√
(complex) at d = 2. For fixed d ≥ 3, Theorem 2(b) pins
3
2
2
lim n1/(d−1) (1 − cC
opt (n, d)) within a factor ≤ 2Cd d /(d − 1) → 4. Does this limit coincide with
the optimal sphere-packing density ∆2(d−1) of R2(d−1) inside the uniform dual ball of radius
(d − 1)−1/2 ?

References
[1] E. N. Gilbert, A comparison of signalling alphabets, Bell System Technical Journal 31,
504–522 (1952).
[2] C. Chabauty, Résultats sur l’empilement de calottes égales sur une périsphère de Rn et
correction à un travail antérieur, Comptes Rendus de l’Académie des Sciences 236, 1462–
1464 (1953).
[3] L. Fejes Tóth, Über die Abschätzung des kürzesten Abstandes zweier Punkte eines auf einer
Kugelfläche liegenden Punktsystems, Jahresbericht der Deutschen Mathematiker-Vereinigung
53, 66–68 (1943).
[4] L. Fejes Tóth, Lagerungen in der Ebene, auf der Kugel und im Raum, Springer-Verlag,
Berlin (1953).
[5] R. R. Varshamov, Estimate of the number of signals in error correcting codes, Doklady
Akademii Nauk SSSR 117, 739–741 (1957).
[6] C. E. Shannon, Probability of error for optimal codes in a Gaussian channel, Bell System
Technical Journal 38, 611–656 (1959).
[7] A. D. Wyner, Capabilities of bounded discrepancy decoding, Bell System Technical Journal
44, 1061–1122 (1965).
[8] J. H. Conway and N. J. A. Sloane, Sphere Packings, Lattices and Groups, 3rd ed., SpringerVerlag, New York (1999).
[9] C. M. Caves, C. A. Fuchs, and R. Schack, Conditions for compatibility of quantum-state
assignments, Physical Review A 66, 062111 (2002).
[10] M. F. Pusey, J. Barrett, and T. Rudolph, On the reality of the quantum state, Nature
Physics 8, 475–478 (2012).
[11] T. Heinosaari and O. Kerppo, Antidistinguishability of pure quantum states, Journal of
Physics A: Mathematical and Theoretical 51, 365303 (2018).
[12] N. Johnston, V. Russo, and J. Sikora, Tight bounds for antidistinguishability and circulant
sets of pure quantum states, Quantum 9, 1622 (2025).
[13] L. Eriksson, Complete classification
√ of the Johnston–Russo–Sikora antidistinguishability
bound (n ≥ 6), shattering of the 1/ 2 asymptotic barrier, and exact circulant upper bounds,
AIRR Science Preprint ARR-2026-114NRFWAHG9A49HZ (2026).
12


[14] L. Eriksson, Exact two-sided Θ(1/ ln n) asymptotic law and unconditional convergence lim copt (n) = 1 for quantum state antidistinguishability, AIRR Science Preprint
ARR-2026-417E7GZQZC82YSPM (2026).

13
