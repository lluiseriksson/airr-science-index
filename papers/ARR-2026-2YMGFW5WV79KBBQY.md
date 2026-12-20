# Elementary Resolution of the Matthews-Wehner-Winter Uniform-POVM Conjecture: Parity Interlacing, Dyson-Index Hierarchy, Asymmetric Prior Transition, and Bipartite Werner Laws

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2YMGFW5WV79KBBQY/](https://airr.science/papers/ARR-2026-2YMGFW5WV79KBBQY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2YMGFW5WV79KBBQY/ARR-2026-2YMGFW5WV79KBBQY-v1.pdf](https://airr.science/papers/ARR-2026-2YMGFW5WV79KBBQY/ARR-2026-2YMGFW5WV79KBBQY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2YMGFW5WV79KBBQY` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem127
- **AIRR-RATING-1.4 Screening:** 7.05/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262ymgfw5wv79kbbqy.v1](https://n2t.net/ark:/77985/a1arr20262ymgfw5wv79kbbqy.v1)

## How to Cite

> Lluis Eriksson (2026). Elementary Resolution of the Matthews-Wehner-Winter Uniform-POVM Conjecture: Parity Interlacing, Dyson-Index Hierarchy, Asymmetric Prior Transition, and Bipartite Werner Laws. AIRR.SCIENCE, ARR-2026-2YMGFW5WV79KBBQY (v1). https://airr.science/papers/ARR-2026-2YMGFW5WV79KBBQY/

```bibtex
@article{arr_2026_2ymgfw5wv79kbbqy,
  author  = {Lluis Eriksson},
  title   = {{Elementary Resolution of the Matthews-Wehner-Winter Uniform-POVM Conjecture: Parity Interlacing, Dyson-Index Hierarchy, Asymmetric Prior Transition, and Bipartite Werner Laws}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2YMGFW5WV79KBBQY (v1)},
  url     = {https://airr.science/papers/ARR-2026-2YMGFW5WV79KBBQY/},
}
```

## Abstract

In their study of quantum state distinguishability under restricted measurements (Commun.\ Math.\ Phys.\ 291, 813-843, 2009; arXiv:0810.2327v2), Matthews, Wehner, and Winter proved that the Haar-uniform rank-one POVM _d maximizes the minimal trace-norm distinguishability constant (M) over all POVMs in dimension d, showed that (_d) = _1 a d/2 F(a, d-a) for an explicit double binomial sum F(a,b), and conjectured that the minimum is attained at the balanced rank split a = d/2, b = d/2. While the core balanced-rank inequality can be deduced retrospectively from matrix-cube Beta-distribution lemmas of Helton, Klep, McCullough, and Schweighofer (2019) without reference to the uniform-POVM problem, we provide a direct elementary resolution of the Matthews-Wehner-Winter conjecture in every dimension d 2 and establish five structural theorems. First, via a Gamma-Beta factorization and integration by parts, we collapse the double sum to F(a,b) = a+ba(a/(a+b))^a(b/(a+b))^b, yielding exact step ratios governed by (1+1/x)^x that prove strict balanced-split monotonicity, strict componentwise monotonicity, strict dimension monotonicity of (_d), and strict global uniqueness of the optimal traceless operators up to unitary conjugation and overall sign (one unitary orbit for even d, and two orbits exchanged by negation for odd d). Second, we establish tight non-asymptotic two-sided bounds for all even and odd d 2, exact parity interlacing across 2/((d+1/2)), parity-split asymptotic expansions through O(d^-5) whose O(d^-2) coefficients differ by 1/2, and an exact odd-to-even sawtooth inequality 2m+1\, (_2m+1) > 2m+2\, (_2m+2) for every m 1. Third, we extend the resolution to all Dyson indices > 0, showing that strict convexity of (u) = u u - (u+1) proves balanced-split optimality for every > 0, strict decrease of the balanced minimum in d, the strict division-ring hierarchy (_d^

## Full Text

AIRR.SCIENCE · ARR-2026-2YMGFW5WV79KBBQY v1 [Mathematics] 19 Dec 2026

Elementary Resolution of the
Matthews-Wehner-Winter Uniform-POVM
Conjecture: Parity Interlacing, Dyson-Index
Hierarchy, Asymmetric Prior Transition, and
Bipartite Werner Laws
Lluis Eriksson
December 2026
Abstract
In their study of quantum state distinguishability under restricted measurements (Commun. Math. Phys. 291, 813-843, 2009; arXiv:0810.2327v2), Matthews, Wehner, and Winter
proved that the Haar-uniform rank-one POVM Ud maximizes the minimal trace-norm
distinguishability constant λ(M) over all POVMs in dimension d, showed that λ(Ud ) =
min1≤a≤d/2 F (a, d − a) for an explicit double binomial sum F (a, b), and conjectured that
the minimum is attained at the balanced rank split a = ⌊d/2⌋, b = ⌈d/2⌉. While the core
balanced-rank inequality can be deduced retrospectively from matrix-cube Beta-distribution
lemmas of Helton, Klep, McCullough, and Schweighofer (2019) without reference to the
uniform-POVM problem, we provide a direct elementary resolution of the Matthews-WehnerWinter conjecture in every dimension d ≥ 2 and establish five structural theorems. First,
via a Gamma-Beta
factorization and integration by parts, we collapse the double sum to

a
b
x
F (a, b) = a+b
a (a/(a + b)) (b/(a + b)) , yielding exact step ratios governed by (1 + 1/x)
that prove strict balanced-split monotonicity, strict componentwise monotonicity, strict
dimension monotonicity of λ(Ud ), and strict global uniqueness of the optimal traceless
operators up to unitary conjugation and overall sign (one unitary orbit for even d, and
two orbits exchanged by negation for odd d). Second, we establish tightpnon-asymptotic
two-sided bounds for all even and odd d ≥ 2, exact parity interlacing across 2/(π(d + 1/2)),
parity-split asymptotic expansions through O(d√−5 ) whose O(d−2 ) coefficients
differ by 1/2,
√
and an exact odd-to-even sawtooth inequality 2m + 1 λ(U2m+1 ) > 2m + 2 λ(U2m+2 ) for
every m ≥ 1. Third, we extend the resolution to all Dyson indices β > 0, showing that
strict convexity of ϕ(u) = u ln u − ln Γ(u + 1) proves balanced-split optimality for every
β > 0, strict decrease of the balanced minimum in d, the strict
hierarchy
√
√ division-ring
λ(UdR ) > λ(UdC ) > λ(UdH ) for every d ≥ 2 (asymptotic ratios 2 : 1 : 1/ 2), and exact
quaternionic-complex scaling F (4) (a, b) = F (2) (2a, 2b). Fourth, for unequal prior weights
(1 − q, q) with q ∈ (0, 1/2), we prove that balanced-split optimality breaks down asymptotically: every sequence of optimal rank fractions converges to the logarithmic-mean limit
θ∗ (q) = (1 − q − L(1 − q, q))/(1 − 2q) ∈ (1/2, 1) with exact exponential excess decay rate
E ∗ (q) = ln S((1 − q)/q) > E(1/2; q) > 0, where S(h) is the Specht ratio. Fifth, we evalu(β)
(β)
(β)
ate exact bipartite Werner-state distinguishability Wd under Ud ⊗ Ud for β ∈ {1, 2}:
(2)
2
in complex spaces (β = 2), Wd = d+1 (1 − 1/d)d−1 lies strictly above λ(UdC )2 for every
d ≥ 2 (ratio → π/e) and equals (1 − 1/d)d−1 → e−1 times the optimal PPT Werner bias
(2)
2
C
C
C 2
d+1 , while product minimizers give λ(Ud ⊗ Ud ) ≤ λ(Ud ) < Wd ; in real spaces (β = 1),
(1)

4
the Werner-to-product ratio crosses 1 between d = 2 (W2 = 3π
> π42 = λ(U2R )2 ) and
p
(1)
every d ≥ 3 (Wd < 1/d ≤ λ(UdR )2 , ratio → π/(2e)), whereas local-tomography failure
R
forces λ(Ud ⊗ UdR ) = 0 for all d ≥ 2. All exact rational certificates, 50-digit constants, ten
pytest checks, and sixteen constructive Lean 4.36.0 theorems are verified by an open-source
companion suite.

1


1

Introduction and Main Results

Quantifying how much information about a quantum state survives a restricted class of measurements is a central theme in quantum information theory, governing quantum data hiding [2, 3],
local state discrimination, and measurement-induced norms [1]. For a positive operator-valued
measure (POVM) M on Cd , viewed as a quantum-to-classical channel sending a Hermitian
operator ξ to its outcome-probability signed measure M(ξ), Matthews, Wehner, and Winter [1]
introduced the optimal constant of domination
n
o
λ(M) := inf ∥M(ξ)∥1 : ξ = ξ † , Tr(ξ) = 0, ∥ξ∥1 = 1 ,
(1)
where ∥ · ∥1 denotes the trace norm on operators (and the L1 norm on outcome measures).
Equivalently, λ(M) is the worst-case total-variation bias 12 ∥M(ρ − σ)∥1 for distinguishing two
orthogonal quantum states ρ, σ with equal prior probabilities (1/2, 1/2) using M.
In Section 2A, Theorem 9 of the arXiv version [1] (published as Section 3A, Theorem 10
in Commun. Math. Phys. 291, 813-843, 2009; below we cite arXiv:0810.2327v2 numbering
with published numbers in parentheses), Matthews, Wehner, and Winter proved that among
all POVMs in dimension d, the supremum of λ(M) is attained by the Haar-uniform rank-one
POVM Ud with operator-valued density d |ψ⟩⟨ψ| dψ (where dψ is the normalized U (d)-invariant
probability measure on the unit sphere S2d−1 ⊂ Cd ), for which (Eq. (12), published Eq. (19))
Z
∥Ud (ξ)∥1 = d
⟨ψ|ξ|ψ⟩ dψ.
(2)
S2d−1

By unitary invariance and the triangle inequality (Eq. (10), published Eq. (17)), they showed
1
1
Pa − 2b
that the infimum in (1) is achieved at a projector difference ξa,b = 2a
(Id − Pa ) with
rank(Pa ) = a and b = d − a, and evaluated ∥Ud (ξa,b )∥1 via Lemma 23 in Appendix B (published
Lemma 24) as the double binomial sum (published Eq. (20))
a−1 b−1 

1 XX
F (a, b) := 1 −
a+b
k=0 ℓ=0

a
a+b

k 

b
a+b


ℓ 
k+ℓ
,
k

(3)

p
so that λ(Ud ) = min1≤a≤d/2 F (a, d − a). They proved the asymptotic law λ(Ud ) = 2/(πd) ±
o(d−1/2 ) via a central-limit approximation with Berry-Esseen error control and explicitly posed
the exact finite-dimension minimization as an open conjecture (Eq. (13), published Eq. (21),
and the surrounding discussion in the proof of Theorem 9):
“It is quite natural to conjecture that the minimal choice of ranks is a = ⌊d/2⌋ and
b = ⌈d/2⌉. . . . However, we have not been able to prove that this is indeed the
minimum.”
Even in the equal-rank case a = b = d/2, their auxiliary identity (Eq. (14) and Lemma 24,

Pd/2−1
published Eq. (22) and Lemma 25) reduced (3) only to the single sum d1 k=0 2−2k 2k
k .
Prior art and relation to the matrix-cube literature. Although the Matthews-WehnerWinter conjecture itself does not appear to have been explicitly resolved in the quantuminformation literature, closely related Beta-distribution inequalities were later proved in the freeconvexity and matrix-cube literature. Specifically, Helton, Klep, McCullough, and Schweighofer
[4] (Sections 9 and 12, Lemmas 12.3-12.7) introduced the function

Γ (s + t)/2 + 1
gs,t (z) :=
z s/2 (1 − z)t/2 ,
Γ(s/2 + 1) Γ(t/2 + 1)

2


so that our closed form (4)
 satisfies F (a, b) = g2a,2b a/(a + b) . Their Lemma 12.7 establishes
gs+2,t−2 (s+4)/(s+t+4) ≥ gs,t s/(s+t) for s ≥ t > 2. Since (s+4)/(s+t+4) < (s+2)/(s+t)
and z 7→ gs+2,t−2 (z) is strictly increasing up
 to its mode at (s + 2)/(s + t), one can deduce
retrospectively that gs+2,t−2 (s + 2)/(s + t) > gs,t s/(s + t) and hence, setting s = 2a and
t = 2b, that F (a + 1, b − 1) > F (a, b) for a ≥ b ≥ 2, which by symmetry implies the balanced-rank
comparison needed for the MWW conjecture. Related Gaussian optimization bounds for matrixjewel inclusion constants also appear in Bluhm and Nechita [5] (Lemma 6.2 and Theorem 6.3).
However, [4] treated the unrestricted matrix-cube inclusion problem without connecting their
multi-lemma Section 12 machinery to the trace-zero MWW uniform-POVM problem, without
identifying the direct double-sum collapse (3) to (4), and without analyzing global uniqueness of
trace-zero minimizers, parity-resolved asymptotics, general Dyson indices, asymmetric priors, or
bipartite Werner states.
In this paper we give a direct, self-contained elementary resolution of the Matthews-WehnerWinter conjecture (requiring only Gamma-Beta independence, one integration by parts, and
monotonicity of (1 + 1/x)x ) and develop the complete structural theory in five theorems.
Theorem 1 (Exact Collapse, Resolution of the MWW Conjecture, and Global Uniqueness).
For all integers a, b ≥ 1, the double sum F (a, b) in (3) collapses identically to the single term


a 
b
a+b
a
b
F (a, b) =
.
a
a+b
a+b

(4)

Consequently, F obeys three strict monotonicity laws:
(i) Balanced-split monotonicity: For all integers 1 ≤ a < b − 1,
(1 + 1/a)a
F (a + 1, b − 1)
=
< 1.
F (a, b)
(1 + 1/(b − 1))b−1

(5)

(ii) Componentwise monotonicity: For all integers a, b ≥ 1,
F (a + 1, b)
(1 + 1/a)a
=
< 1,
F (a, b)
(1 + 1/(a + b))a+b

(1 + 1/b)b
F (a, b + 1)
=
< 1.
F (a, b)
(1 + 1/(a + b))a+b
(6)

(iii) Exact value, dimension monotonicity, and global uniqueness: For every integer
d ≥ 2,

λ(Ud ) = F ⌊d/2⌋, ⌈d/2⌉ =


d
⌊d/2⌋


⌊d/2⌋
d

⌊d/2⌋ 

⌈d/2⌉
d

⌈d/2⌉
,

(7)

the sequence d 7→ λ(Ud ) is strictly decreasing for d ≥ 2, and a traceless Hermitian operator
ξ on Cd with ∥ξ∥1 = 1 achieves ∥Ud (ξ)∥1 = λ(Ud ) if and only if
ξ =

1
1
P−
(Id − P )
2a
2(d − a)

(8)

for an orthogonal projection P of rank a ∈ {⌊d/2⌋, ⌈d/2⌉}. In particular, the minimizers
are unique up to unitary conjugation and overall sign, forming a single unitary orbit when
d is even and exactly two unitary orbits exchanged by ξ 7→ −ξ when d is odd.
 −2m
For even d = 2m, (7) simplifies to the central binomial probability λ(U2m ) = 2m
2
,
m
 m
m+1 /(2m +
whereas for odd d = 2m + 1 it takes the non-dyadic rational value 2m+1
m
(m
+
1)
m
1)2m+1 . This parity asymmetry induces tight non-asymptotic bounds, exact√parity interlacing,
an O(d−2 ) parity split, and a persistent odd-to-even sawtooth oscillation in d λ(Ud ).
3


Theorem 2 (Parity Interlacing, Non-Asymptotic Bounds, Parity-Split Asymptotics, and Sawtooth). For every integer m ≥ 1, the exact constants λ(U2m ) and λ(U2m+1 ) satisfy:
(i) Tight non-asymptotic two-sided bounds:
s
s
2
2
 < λ(U2m ) <
,
1
1
π 2m + 2 + 8m
π 2m + 12
s
s
2
2
 < λ(U2m+1 ) <
.
3
π(2m
+ 1)
π 2m + 2

(9)

(10)

p
In particular, the smooth curvep
d 7→ 2/(π(d + 1/2)) strictly separates the two parities
p for every d ≥ 2: λ(Ud ) < 2/(π(d + 1/2)) for all even d ≥ 2, whereas λ(Ud ) >
2/(π(d + 1/2)) for all odd d ≥ 3.
(ii) Parity-split asymptotic expansions: As d → ∞,
r


1
2
1
5
21
−5
1−
λ(Ud ) =
+
+
−
+ O(d )
πd
4d 32d2 128d3 2048d4
r


2
1
17
161
2849
−5
λ(Ud ) =
+
−
+
+ O(d )
1−
πd
4d 32d2 384d3 6144d4

(d even),

(11)

(d odd),

(12)

1
17
− 32
= 12 .
so the O(d−2 ) coefficients differ by exactly 32

(iii) Odd-to-even sawtooth non-monotonicity: For every integer m ≥ 1,
√
√
2m + 1 λ(U2m+1 ) > 2m + 2 λ(U2m+2 ),
(13)
√
so the rescaled distinguishability d λ(U
pd ) drops strictly at every odd-to-even transition
2m + 1 → 2m + 2 while converging to 2/π.
The mechanism behind Theorem 1 generalizes seamlessly across real (R, β = 1), complex (C,
β = 2), and quaternionic (H, β = 4) Hilbert spaces, and to all continuous Dyson indices β > 0.
For F ∈ {R, C, H} with β = dimR F ∈ {1, 2, 4}, let UdF denote the Haar-uniform rank-one POVM
on the unit sphere Sβd−1 ⊂ Fd under the compact symmetry
group Gd (F) ∈ {O(d), U (d), Sp(d)},
R
F
F
and let λ(Ud ) be the infimum of ∥Ud (ξ)∥1 = d Sβd−1 |⟨ψ|ξ|ψ⟩| dψ over traceless self-adjoint
operators ξ on Fd with ∥ξ∥1 = 1.
Theorem 3 (Unified Dyson-Index Resolution and R > C > H Hierarchy). For every real β > 0
and integers a, b ≥ 1, define


βa/2 
βb/2
Γ β(a+b)
+1
a
b
(β)
2
F (a, b) :=
.
(14)


a+b
a+b
Γ βa + 1 Γ βb + 1
2

2

Then:
1
1
(i) Exact representation: For F ∈ {R, C, H} (β ∈ {1, 2, 4}) and ξa,b = 2a
Pa − 2b
Pb with
F
orthogonal projections Pa , Pb of ranks a, b satisfying Pa Pb = 0 (a + b ≤ d), ∥Ud (ξa,b )∥1 =
F (β) (a, b).

(ii) Universal strict convexity and balanced-split optimality: With ϕ(u) := u ln u −
ln Γ(u + 1) on (0, ∞),
 
 


βa
βb
β(a + b)
1
(β)
ln F (a, b) = ϕ
+ϕ
−ϕ
,
ϕ′′ (u) =
− ψ1 (u + 1) > 0.
2
2
2
u
(15)
4


Consequently, for every real β > 0 and integer d ≥ 2, a 7→ F (β) (a, d − a) is uniquely
minimized on {1, . . . , d − 1} at a ∈ {⌊d/2⌋, ⌈d/2⌉}, F (β) (a, b) is strictly decreasing in a and
in b, the balanced minimum d 7→ F (β) (⌊d/2⌋, ⌈d/2⌉) is strictly decreasing in d ≥ 2, and for
F ∈ {R, C, H},
r


4
F
(β)
λ(Ud ) = F
⌊d/2⌋, ⌈d/2⌉ =
1 + O(d−1 ) ,
(16)
πβd
with strict global uniqueness of minimizers (8) up to conjugation by Gd (F) and overall
sign.
(iii) Strict Dyson-index hierarchy and quaternionic scaling: For all integers a, b ≥ 1,
the map β 7→ F (β) (a, b) is strictly decreasing on (0, ∞). In particular, for every integer
d ≥ 2,
λ(UdR ) > λ(UdC ) > λ(UdH ),

λ(UdR ) √
= 2,
d→∞ λ(U C )
d
lim

λ(UdH )
1
=√ .
C
d→∞ λ(U )
2
d
lim

(17)

C)
Moreover, F (4) (a, b) = F (2) (2a, 2b) holds identically for all a, b ≥ 1; hence λ(UdH ) = λ(U2d
H
(2)
C
for every even d ≥ 2, while λ(Ud ) = F (d − 1, d + 1) > λ(U2d ) strictly for every odd
d ≥ 3.

Theorem 1 holds specifically for equal prior probabilities (1/2, 1/2). For asymmetric Bayesian
state discrimination with unequal priors (1 − q, q), q ∈ (0, 1/2], the Helstrom bias for orthogonal
states ρ, σ on Cd under Ud satisfies ∥Ud ((1 − q)ρ − qσ)∥1 ≥ 1 − 2q, with minimum
λq (Ud ) := inf {∥Ud ((1 − q)ρ − qσ)∥1 : ρ, σ ≥ 0, Tr ρ = Tr σ = 1, ρσ = 0} .

(18)

Theorem 4 proves that balanced-split optimality breaks down asymptotically for every fixed
q ∈ (0, 1/2), undergoing a smooth rank-fraction transition governed by the logarithmic mean
1/(h−1)

L(1 − q, q) := (1 − 2q)/ ln((1 − q)/q) and the classical Specht ratio S(h) := (h−1)e hln h

[7].

Theorem 4 (Asymmetric-Prior Distinguishability and Logarithmic-Mean Rank Transition).
q
Fix q ∈ (0, 1/2] and integers a, b ≥ 1 with a + b ≤ d. For ξa,b,q := 1−q
a Pa − b Pb (rank Pa = a,
qa
rank Pb = b, Pa Pb = 0), define F (a, b; q) := ∥Ud (ξa,b,q )∥1 and t := (1−q)b+qa
∈ (0, 1). Then:
(i) Exact incomplete-beta representation:


F (a, b; q) = (1 − 2q) + 2 q It (a, b + 1) − (1 − q) It (a + 1, b) ,

(19)


R t α−1
P
α+β−1 j
1
t (1 − t)α+β−1−j is the
where It (α, β) = B(α,β)
(1 − u)β−1 du = α+β−1
j=α
j
0 u
regularized incomplete beta function.
(ii) Strict rank-sum saturation and two-sided binomial sandwich: For every q ∈
(0, 1/2], F (a + 1, b; q) < F (a, b; q) and F (a, b + 1; q) < F (a, b; q) strictly, so λq (Ud ) =
min1≤a≤d−1 Fd (a; q) where Fd (a; q) := F (a, d − a; q). Moreover, for all 1 ≤ a ≤ d − 1,
 
 
2q
d a
d a
d−a
t (1 − t)
≤ Fd (a; q) − (1 − 2q) ≤ 2q
t (1 − t)d−a .
(20)
a+1 a
a
(iii) Breakdown of balanced split, Specht-ratio exponent, and asymptotic limit: For
every fixed q ∈ (0, 1/2), the rate function

E(θ; q) := ln (1 − q) − (1 − 2q)θ − θ ln q − (1 − θ) ln(1 − q)
(21)
5


is strictly concave on [0, 1] with unique global maximizer


(1 − q) − L(1 − q, q)
1
1 − 2q
∗
θ (q) =
∈
,1 ,
L(1 − q, q) =
,
1 − 2q
2
ln((1 − q)/q)

(22)

∗

∗
E (q) = S((1 − q)/q) together with
and maximum value E ∗ (q) :=
p E(θ (q);
 q) obeying e
∗
E (q) > E(1/2; q) = − ln 2 q(1 − q) > 0. Every sequence of minimizers a∗ (d, q) ∈
arg min1≤a≤d−1 Fd (a; q) satisfies

a∗ (d, q)
1
= θ∗ (q) > ,
d→∞
d
2


1
lim − ln λq (Ud ) − (1 − 2q) = E ∗ (q).
d→∞ d

lim

(23)

In particular, for every q ∈ (0, 1/2), balanced-split optimality fails for all sufficiently large
d (for instance at d = 6, q = 1/5 with a∗ = 4, at d = 10, q = 3/10 with a∗ = 6, and at
d = 20, q = 2/5 with a∗ = 11).
Finally, we analyze the bipartite quantum data-hiding benchmark in Section 4 of [1]. On
I+Fswap
I−Fswap
d = d(d+1) and αd = d(d−1) be the normalized
symmetric and antisymmetric Werner states, where Fswap (|u⟩ ⊗ |v⟩) = |v⟩ ⊗ |u⟩ is the swap
operator. In Corollary 17, Eq. (20) of arXiv:0810.2327v2 (published Corollary 18, Eq. (28)),
Matthews, Wehner, and Winter established
Fd ⊗ Fd for F ∈ {R, C} (β ∈ {1, 2}), let σ

√

2
1
≤ λ(UdC ⊗ UdC ) ≤ λ(LO) ≤ λ(LOCC) ≤ λ(SEP) ≤ λ(PPT) ≤
,
d
+
1
153 d

(24)

2
using the PPT bias ∥ 21 σd − 12 αd ∥PPT = d+1
. Evaluating the exact product uniform-POVM
Werner distinguishability
(β)

Wd

:=

(β)

(Ud

(β)

⊗ Ud )

1
1
2 σd − 2 αd


(25)

1
(β)

and comparing it with both the single-copy product benchmark λ(Ud )2 and the global product
(β)
(β)
constant λ(Ud ⊗ Ud ) exposes a sharp contrast between complex and real spaces.
Theorem 5 (Exact Bipartite Werner Laws, Real Crossing, and Local-Tomography Kernel). For
F ∈ {R, C} (β ∈ {1, 2}) and every integer d ≥ 2,
(β)
Wd

=

4d
β(d2 − 1) B β2 , β(d−1)
2

d

−β/2


1 β(d−1)/2
1−
.
d

(26)

In particular:
(i) Complex bipartite Werner law (β = 2): For every d ≥ 2,
(2)
Wd

2
=
d+1


1
1−
d

d−1

(2)

λ(UdC ⊗ UdC ) ≤ λ(UdC )2 < Wd ,

,

(2)

(27)

Wd
π
lim
=
≈ 1.155727.
C
d→∞ λ(U )2
e
d
2
Thus UdC ⊗ UdC reduces the Werner-state bias relative to the optimal PPT bias d+1
by the
exact factor (1 − 1/d)d−1 → e−1 ≈ 0.367879, while Werner states remain strictly easier to
distinguish under UdC ⊗ UdC than tensor products of single-copy minimizers.

6


(1)

(ii) Real bipartite Werner law and d = 2 → 3 crossing (β = 1): At d = 2, W2
4
= λ(U2R )2 . By contrast, for every integer d ≥ 3,
π2
r
(1)
Wd
1
π
(1)
R 2
Wd <
≤ λ(Ud ) ,
lim
=
≈ 0.760173.
R
2
d→∞ λ(U )
d
2e
d

4
= 3π
>

(28)

(1)

Hence the real Werner-to-product ratio Wd /λ(UdR )2 exhibits a sharp sign reversal relative
to 1 between d = 2 and d = 3.
(iii) Real product measurement kernel: In contrast to the strictly positive Werner bias
(1)
Wd > 0, failure of local tomography in real quantum mechanics [6] implies
λ(UdR ⊗ UdR ) = 0

(∀ d ≥ 2),

(29)

1
witnessed by
 the real symmetric traceless operator X = 4 A ⊗ A with ∥X∥1 = 1, where
0
1
A = −1 0 ⊕ 0d−2 .

The remainder of the paper is organized as follows. Sections 2 through 6 give complete,
self-contained analytical proofs of Theorems 1 through 5, accompanied by exact numerical
tables and figures. Section 7 documents the four-layer computational and formal verification
architecture with exact scope delineation, and Appendix A provides the standalone manifest of
rational certificates and Lean 4.36.0 theorem identifiers.

2

Exact Collapse, Resolution, and Global Uniqueness (Theorem 1)

We begin with the probabilistic representation of the uniform-POVM L1 norm, which bypasses
the double sum (3) altogether and exposes the exact single-term collapse (4).
Lemma 6 (Exponential Representation and Beta MAD). Let ξ = diag(µ1 , . . . , µd ) be any real
diagonal d × d matrix, and let X1 , . . . , Xd be independent Exp(1) random variables. Then
∥Ud (ξ)∥1 = E

d
X

µj Xj .

(30)

j=1
x
Furthermore, if U ∼ Beta(x, y) with parameters x, y > 0 and mean µ = x+y
, then

E U −µ =

2
µx (1 − µ)y .
(x + y) B(x, y)

(31)

Proof. Let Z = (Z1 , . . . , Zd ) ∼ CN (0, Id ) be a standard complex Gaussian vector in Cd . Then
P
i.i.d.
Xj := |Zj |2 ∼ Exp(1), their sum S := dj=1 Xj ∼ Gamma(d, 1) has expectation E[S] = d, and
√
the normalized vector ψ := Z/ S is Haar-uniform on S2d−1 and independent of S. By (2),
∥Ud (ξ)∥1 = d E

d
X
j=1

µj

Xj
S

d

= E[S] E

d

X
1X
µj Xj ,
µj Xj = E
S
j=1

j=1

R1

x−1 (1−u)y−1

proving (30). For (31), since E[U − µ] = 0, we have E|U − µ| = 2 µ (u − µ) u
Direct differentiation yields

B(x,y)

du.


d x
−u (1 − u)y = −xux−1 (1 − u)y + yux (1 − u)y−1 = (x + y) ux−1 (1 − u)y−1 (u − µ). (32)
du
R1
1
Integrating (32) over u ∈ [µ, 1] gives µ (u−µ)ux−1 (1−u)y−1 du = x+y
µx (1−µ)y , and multiplying
2
by B(x,y)
gives (31).
7


Proof of Theorem 1. Exact collapse (4). Fix integers a, b ≥ 1 and d ≥ a + b, and consider
1
1
ξa,b = 2a
Pa − 2b
Pb with orthogonal projections Pa , Pb of ranks a, b (Pa Pb = 0). By unitary
invariance we may take Pa = diag(1a , 0d−a ) and Pb = diag(0a , 1b , 0d−a−b ). In (30), the d − a − b
zero eigenvalues drop out identically, leaving
∥Ud (ξa,b )∥1 = E

Ga Gb
−
,
2a
2b

(33)

P
P
where Ga := ai=1 Xi ∼ Gamma(a, 1) and Gb := a+b
j=a+1 Xj ∼ Gamma(b, 1) are independent.
For d = a + b, Lemma 23 in Appendix B of [1] identifies the left-hand side of (33) with the
double sum F (a, b) in (3). Now let Sab := Ga + Gb ∼ Gamma(a + b, 1) and U := Ga /Sab . By
standard Gamma-Beta independence, U ∼ Beta(a, b) is independent of Sab and E[Sab ] = a + b.
a
U
a+b
Setting p := a+b
, we have 2a
− 1−U
2b = 2ab (U − p). Substituting into (33) and applying (31)
with x = a, y = b, B(a, b) = (a−1)!(b−1)!
(a+b−1)! yields
(a + b)2
(a + b)2
2
E|U − p| =
·
pa (1 − p)b
2ab
2ab
(a + b) B(a, b)
a 
b


b
a+b
a
,
=
a+b
a+b
a

F (a, b) =

which proves (4) for all a, b ≥ 1.
Parts (i) and (ii): Exact step ratios and strict monotonicities. Let g(x) := (1 + 1/x)x
t
for x > 0. By the strict inequality ln(1 + t) > 1+t
for t > 0,


d
1
1
ln g(x) = ln 1 +
−
> 0,
dx
x
x+1
so g is strictly increasing on (0, ∞). For integers a, b ≥ 1 with a < b − 1, direct cancellation of
(a + b)!/(a + b)a+b in (4) gives
F (a + 1, b − 1)
b
(a + 1)a+1 (b − 1)b−1
(a + 1)a /aa
g(a)
=
·
< 1,
=
=
a
b
b−1
b−1
F (a, b)
a+1
g(b − 1)
a b
b /(b − 1)
proving (5). Similarly, for any a, b ≥ 1,
F (a + 1, b)
a + b + 1 (a + 1)a+1
(a + b)a+b
=
·
·
F (a, b)
a+1
aa
(a + b + 1)a+b+1
a
(1 + 1/a)
g(a)
=
=
< 1,
a+b
g(a + b)
(1 + 1/(a + b))
and by symmetry F (a, b) = F (b, a) we also have F (a, b + 1)/F (a, b) = g(b)/g(a + b) < 1, proving
(6).
Part (iii): Exact value, dimension monotonicity, and global uniqueness. From (5)
and symmetry F (a, d − a) = F (d − a, a), the function a 7→ F (a, d − a) on {1, . . . , d − 1} is strictly
decreasing for a ≤ ⌊d/2⌋ and strictly increasing for a ≥ ⌈d/2⌉, hence is uniquely minimized at
a ∈ {⌊d/2⌋, ⌈d/2⌉}, establishing (7). Moreover, for every d ≥ 2,


λ(Ud+1 ) = F ⌊(d + 1)/2⌋, ⌈(d + 1)/2⌉ < F ⌊d/2⌋, ⌈d/2⌉ = λ(Ud )
by (6), because moving from d to d + 1 increments exactly one of ⌊d/2⌋, ⌈d/2⌉ by 1 while holding
the other fixed.
It remains to prove strict global uniqueness of the minimizers (8). Let ξ = ξ † on Cd satisfy
Tr(ξ) = 0 and ∥ξ∥1 = 1. By unitary invariance we may assume ξ = diag(µ1 , . . . , µd ) with
8


µ1 ≥ · · · ≥ µa > 0 > µa+1 ≥ · · · ≥ µa+b and µj = 0 for j > a + b, where a, b ≥ 1, a + b ≤ d,
Pa
Pa+b
1
1
d
i=1 µi = 2 , and
j=a+1 (−µj ) = 2 . Let G := Sa × Sb act on C by unitary permutation
matrices Uπ permuting coordinates {1, . . . , a} and {a + 1, . . . , a + b} independently while fixing
{a + b + 1, . . . , d}. The orbit average is
1 X
1
1
ξ¯ :=
Uπ ξUπ† =
Pa − Pb ,
|G|
2a
2b
π∈G

where Pa , Pb project onto span{e1 , . . . , ea } and span{ea+1 , . . . , ea+b }. By unitary invariance of
Ud and the triangle inequality applied pointwise on S2d−1 ,
Z
Z
1 X
†
¯
dψ = F (a, b).
(34)
⟨ψ|ξ|ψ⟩
∥Ud (ξ)∥1 =
d
⟨ψ|Uπ ξUπ |ψ⟩ dψ ≥ d
|G|
S2d−1
S2d−1
π∈G

By (6), if a + b < d then F (a, b) > F (d − b, b) ≥ λ(Ud ) strictly. By (5), if a + b = d and
a ∈
/ {⌊d/2⌋, ⌈d/2⌉}, then F (a, b) > λ(Ud ) strictly. Thus equality ∥Ud (ξ)∥1 = λ(Ud ) forces
a + b = d and a ∈ {⌊d/2⌋, ⌈d/2⌉}.
¯ Then at least one of the positive eigenvalue block {µ1 , . . . , µa } or
Finally, suppose ξ ̸= ξ.
the negative eigenvalue block {µa+1 , . . . , µa+b } is nonconstant. Replacing ξ by −ξ if necessary,
the positive block contains two unequal eigenvalues µi > µj > 0 (1 ≤ i, j ≤ a); relabeling the
positive eigenbasis so that these occupy indices 1 and 2, we have µ1 > µ2 > 0 and µk < 0 for
k := a + 1. Let τ = (1 2) ∈ G be the transposition swapping coordinates 1 and 2, and choose
∗ = 0 for m ∈
the unit vector ψ ∗ ∈ S2d−1 with |ψ1∗ |2 = t∗ , |ψk∗ |2 = 1 − t∗ , and ψm
/ {1, k}, where
t∗ :=

|µk |
∈ (0, 1).
|µk | + 12 (µ1 + µ2 )

Direct substitution gives
|µk |(µ1 − µ2 )
> 0,
2|µk | + µ1 + µ2
|µk |(µ1 − µ2 )
⟨ψ ∗ |Uτ ξUτ† |ψ ∗ ⟩ = µ2 t∗ + µk (1 − t∗ ) = −
< 0.
2|µk | + µ1 + µ2
⟨ψ ∗ |ξ|ψ ∗ ⟩ = µ1 t∗ + µk (1 − t∗ ) =

By continuity of ψ 7→ ⟨ψ|Uπ ξUπ† |ψ⟩ on S2d−1 , there exists an open neighborhood V ⊂ S2d−1
of ψ ∗ (having strictly positive Haar measure) on which zid (ψ) := ⟨ψ|ξ|ψ⟩ > 0 and zτ (ψ) :=
⟨ψ|Uτ ξUτ† |ψ⟩ < 0 simultaneously. For every ψ ∈ V ,
X

X

zπ (ψ) ≤ |zid (ψ) + zτ (ψ)| +

π∈G

|zπ (ψ)|

π ∈{id,τ
/
}

< |zid (ψ)| + |zτ (ψ)| +

X
π ∈{id,τ
/
}

|zπ (ψ)| =

X

|zπ (ψ)|,

π∈G

¯ When d = 2m,
so the inequality in (34) is strict. Thus ∥Ud (ξ)∥1 = λ(Ud ) implies ξ = ξ.
1
1
1
1
⌊d/2⌋ = ⌈d/2⌉ = m, so all minimizers share the spectrum ( 2m , . . . , 2m , − 2m , . . . , − 2m
) and form
a single unitary orbit. When d = 2m + 1, the two rank choices a = m and a = m + 1 produce
distinct spectra exchanged by ξ 7→ −ξ, yielding exactly two unitary orbits.
Example 7 (Explicit d = 3 Uniqueness Gap). For the non-uniform traceless Hermitian operator
ξ = diag(1/3, 1/6, −1/2) on C3 (which has the optimal rank split (a, b) = (2, 1) and ∥ξ∥1 = 1),
Lemma 6 gives ∥U3 (ξ)∥1 = E|Z| with Z = 13 X1 + 16 X2 − 12 X3 and E[Z] = 0. Since X3 ∼ Exp(1)
obeys E[(cX3 − y)+ ] = c e−y/c for c > 0 and y ≥ 0, conditioning on (X1 , X2 ) yields


 2   1 
1
9
∥U3 (ξ)∥1 = 2 E ( 21 X3 − 31 X1 − 16 X2 )+ = E e− 3 X1 E e− 3 X2 =
=
,
(1 + 2/3)(1 + 1/3)
20
9
1
strictly exceeding λ(U3 ) = F (2, 1) = 49 by the exact rational margin 20
− 94 = 180
.

9


3

Parity Interlacing, Bounds, and the Sawtooth (Theorem 2)

We recall Robbins’ refinement of Stirling’s formula [8] and Binet’s
first integral bound for the

1
Stirling remainder R(x) := ln Γ(x + 1) − x ln x − x + 2 ln(2πx) : for every positive integer n ≥ 1
and every real x > 0,
1
1
1
1
1
< R(n) <
,
and
−
< R(x) <
,
3
12n + 1
12n
12x 360x
12x
 −xt
R∞
with R(x) = 0 et1−1 − 1t + 12 e t dt strictly decreasing on (0, ∞).

(35)

Proof of Theorem
2. Part (i): Even bounds (9). For d = 2m (m ≥ 1), set Lm :=
 −2m
λ(U2m ) = 2m
2
. Notice the recurrence Lm+1 /Lm = 2m+1
m
2m+2 , while Wallis’s product im1
2
plies limm→∞ mLm = π . Define the sequences


1
1
1
2
um := 2m +
Lm ,
vm := 2m + +
L2m .
2
2 8m
Both um and vm converge to π2 as m → ∞. For every m ≥ 1,
1
um+1
(2m + 1)2 (4m + 5)
= 1+
> 1,
=
2
um
(2m + 2) (4m + 1)
(2m + 2)2 (4m + 1)
2
by the polynomial identity (2m + 1)2 (4m + 5) − (2m +
p2) (4m + 1) = 1. Hence um is strictly
2
increasing and um < limk→∞ uk = π , giving λ(U2m ) < 2/(π(2m + 1/2)). Similarly,

(2m + 1)2 16(m + 1)2 + 4(m + 1) + 1 m
vm+1
=
vm
(2m + 2)2 (16m2 + 4m + 1)(m + 1)
4m2 + 7m + 4
= 1−
< 1,
(2m + 2)2 (16m2 + 4m + 1)(m + 1)

since (2m+2)2 (16m2 +4m+1)(m+1)−(2m+1)2 (16(m+1)2 +4(m+1)+1)m = 4m2 +7m+4 > 0.
Thus vm is strictly decreasing and vm > π2 , proving (9).
Part (i): Odd bounds (10). For odd d = 2m + 1 ≥ 3, expressing the factorials in (7) via
Stirling’s remainder R(n) gives


λ(Ud )
1
1
d−1
d+1
ln p
= − ln 1 − 2 + R(d) − R
−R
.
(36)
2
d
2
2
2/(πd)

1
1
1
> 4d
− 16d
For the lower bound in (10), we apply the elementary bounds 12 ln 1 + 2d
2 (from
1
1
1
2
2
ln(1 + x) > x − x /2 for x > 0), − 2 ln(1 − 1/d ) > 2d2 , and (35) in the form R(d) > 12d+1
=
1
1
1
1
1
1
d
12d − 12d(12d+1) > 12d − 144d2 together with R((d−1)/2)+R((d+1)/2) < 6(d−1) + 6(d+1) = 3(d2 −1) :


λ(Ud )
1
1
1
1
d−1
d+1
p
ln
= ln 1 +
− ln 1 − 2 + R(d) − R
−R
2
2d
2
d
2
2
2/(π(d + 1/2))


1
1
1
1
1
d
>
−
+ 2+
−
−
4d 16d2
2d
12d 144d2
3(d2 − 1)
1
d
31
31(d2 − 1) − 24d
=
−
+
=
> 0,
3d 3(d2 − 1) 72d2
72d2 (d2 − 1)
because 31(d2 − 1) − 24d > 0 for every d ≥ 2 (for d ≥ 2, 31d2 ≥ 62d > 24d + 31). This proves
the lower bound in (10).

10


x
For the upper bound in (10), apply − ln(1 − x) < 1−x
at x = 1/d2 together with (35) in (36):

1
1
1
λ(Ud )
1
+
−
−
ln p
<
2
2(d − 1) 12d 6(d − 1) + 1 6(d + 1) + 1
2/(πd)
= −

108d4 − 204d3 − 145d2 + 198d − 35
.
12d(d2 − 1)(6d − 5)(6d + 7)

Writing d = k + 3 (k ≥ 0), the numerator expands as
108k 4 + 1092k 3 + 3851k 2 + 5484k + 2494 > 0,
p
so λ(Ud ) < 2/(πd) for every
podd d ≥ 3. Comparing (9) and (10) immediately yields strict
parity interlacing across d 7→ 2/(π(d + 1/2)).
Part (ii): Parity-split asymptotic expansions (11)-(12). From the Stirling asymptotic
1
1
−5 ), for even d we obtain
series R(x) = 12x
− 360x
3 + O(x
λ(Ud )
ln p
= R(d) − 2R(d/2)
2/(πd)


1
1 1
1
16
1
1
1
=
−
+ −
+
+ O(d−5 ) = − +
+ O(d−5 ).
3
12 3 d
360 360 d
4d 24d3
2
1
1
1
5
1
1
21
Exponentiating gives (11), since 12 − 41 = 32
, 24
− 384
= 128
, and − 14 · 24
+ 24·256
= − 2048
. For
1
1
1
2
−6
odd d, substituting − 2 ln(1 − 1/d ) = 2d2 + 4d4 + O(d ) and


d−1
d+1
1
d
1
1
7
R(d) − R
−R
=
−
+
+ O(d−5 ) = − −
+ O(d−5 )
2
2
12d 3(d2 − 1) 24d3
4d 24d3
p

1
1
7
−5 ), whose exponential is
into (36) yields ln λ(Ud )/ 2/(πd) = − 4d
+ 2d12 − 24d
3 + 4d4 + O(d
1
7
1
1
161
1
7
1
1
1
2849
(12) with coefficients 12 + 32
= 17
32 , − 24 − 8 − 384 = − 384 , and 4 + 96 + 8 + 64 + 6144 = 6144 .
Part (iii): Sawtooth
p inequality (13). Fix m ≥ 1. Using (36) at d = 2m + 1 and the even
identity ln λ(U2m+2 )/ 2/(π(2m + 2)) = R(2m + 2) − 2R(m + 1), we obtain
√
2m + 1 λ(U2m+1 )
∆m := ln √
2m + 2 λ(U2m+2 )


1
1
+ R(2m + 1) − R(2m + 2) + R(m + 1) − R(m).
= − ln 1 −
2
(2m + 1)2
Because R is strictly decreasing on (0, ∞), R(2m + 1) − R(2m + 2) > 0. Applying − 12 ln 1 −
1
(2m + 1)−2 > 2(2m+1)
2 and the Binet bounds (35) to R(m + 1) − R(m) yields


1
1
1
1
∆m >
+
−
−
2
3
2(2m + 1)
12(m + 1) 360(m + 1)
12m
2
6m(m + 1) − (2m + 1)
1
=
−
.
12m(m + 1)(2m + 1)2
360(m + 1)3
Since 6m(m + 1) − (2m + 1)2 = 2m2 + 2m − 1 > 0, we have ∆m > 0 provided
30(m + 1)2 (2m2 + 2m − 1) > m(2m + 1)2 .
Expanding both sides gives 30(m + 1)2 (2m2 + 2m − 1) − m(2m + 1)2 = 60m4 + 176m3 + 146m2 −
m − 30 > 0 for every m ≥ 1 (since 60m4 + 176m3 + 146m2 ≥ 382m2 > m + 30). Thus ∆m > 0,
proving (13).

11


√
Table
1:
Exact
values
of
λ(U
),
scaled
values
d λ(Ud ), the parity separator
S(d) :=
d
p
p
2 λ(U )/ 2/(πd) − 1 + 1
2/(π(d + 1/2)), and the effective O(d−2 ) coefficient ceff
(d)
:=
d
d
2
4d
converging to 1/32 = 0.03125 (even d) and 17/32 = 0.53125 (odd d). Exact fractions for
d ≤ 20 are certified in verify zero float.py; decimal columns are computed at 50 digits in
hp check.py and rounded once directly to the displayed precision.
d
2
3
4
5
6
7
8
9
10
20
21
50
51
100
101

4

Exact λ(Ud )

√

d λ(Ud )

S(d)

ceff
2 (d)

0.7071067812
0.7698003589
0.7500000000
0.7727850930
0.7654655446
0.7772030813
0.7733980419
0.7805472570
0.7782167679
0.7879771714
0.7893128177
0.7939053595
0.7941338606
0.7958923739
0.7959508303

0.5046265044
0.4264872372
0.3761263890
0.3402191199
0.3129560727
0.2913462482
0.2736721466
0.2588679347
0.2462325212
0.1762232194
0.1720762098
0.1122779236
0.1111825030
0.0795897299
0.0791966917

0.04490770
0.43321505
0.03976965
0.46356205
0.03727639
0.47990086
0.03588478
0.48994388
0.03500771
0.03317153
0.51229871
0.03202676
0.52320458
0.03163955
0.52714391

λ(Ud )

1/2
4/9
3/8
216/625
5/16
34560/117649
35/128
11200000/43046721
63/256
46189/262144
(rational in Q)
(rational in Q)
(rational in Q)
(rational in Q)
(rational in Q)

0.5000000000
0.4444444444
0.3750000000
0.3456000000
0.3125000000
0.2937551530
0.2734375000
0.2601824190
0.2460937500
0.1761970520
0.1722421778
0.1122751727
0.1112009829
0.0795892374
0.0792000678

Unified Dyson-Index Extension and Hierarchy (Theorem 3)

We now show that all monotonicity laws of Theorem 1, together with the division-ring hierarchy
R > C > H, follow from the strict convexity of a single one-variable function ϕ(u) = u ln u −
ln Γ(u + 1).
Proof of Theorem 3. Part (i): Exact Dyson-index representation. For F ∈ {R, C, H} with
β = dimR F ∈ {1, 2, 4}, every self-adjoint operator ξ on Fd has real eigenvalues µ1 , . . . , µd and
is diagonalized by Gd (F) ∈ {O(d), U (d), Sp(d)}. If Z = (Z1 , . . . , Zd ) ∈ Fd has independent
standard F-Gaussian coordinates (each coordinate consisting of β independent real N (0, 1/2)
P
i.i.d.
components), then Xj := |Zj |2 ∼ Gamma(β/2, 1), S := dj=1 Xj ∼ Gamma(βd/2, 1) has
√
E[S] = βd/2, and ψ := Z/ S is Haar-uniform on Sβd−1 ⊂ Fd and independent of S. Hence
∥UdF (ξ)∥1

= dE

d
X
j=1

Xj
µj
S

d

X
2
E
=
µj Xj .
β
j=1

1
For ξa,b = 2a
Pa − 1 P with Pa Pb = 0, let x := βa/2, y := βb/2, and s := x + y = β(a + b)/2.
Pa 2b b
P
Then Ga := i=1 Xi ∼ Gamma(x, 1) and Gb := a+b
j=a+1 Xj ∼ Gamma(y, 1) are independent,
Sab := Ga + Gb ∼ Gamma(s,
1) has E[Sab ] = s, and U := Ga /Sab ∼ Beta(x, y) is independent

Sab
of Sab . Using β2 G2aa − G2bb = 12 Gxa − Gyb = s2xy
(U − xs ) and applying Lemma 6, equation (31),
gives

 x x  y y
 x x  y  y
s2
2
s Γ(s)
·
=
2xy s B(x, y) s
s
xΓ(x) yΓ(y) s
s

x 
y
Γ(s + 1)
a
b
=
,
Γ(x + 1)Γ(y + 1) a + b
a+b

∥UdF (ξa,b )∥1 =

which is (14).

12


(b) Dyson-Index Hierarchy (ℝ > ℂ > ℍ)

(a) Exact Parity Interlacing and Odd-to-Even Sawtooth
0.80

Scaled distinguishability √ d λ(d)

1.4
1.3

0.78

Ratio λ(d)/λ(ℂd )

1.1
1.0

0.74
Sawtooth drop
d=3→4

0.72
0.70

Real / Complex: λ(ℝd )/λ(ℂd )
Complex baseline (β = 2)
Quaternionic / Complex: λ(ℍd )/λ(ℂd )
Asymptotic √ 2 ≈ 1.4142
Asymptotic 1/√ 2 ≈ 0.7071

1.2

0.76

Even d = 2m (strictly below separator)
Odd d = 2m + 1 (strictly above separator)
Separator √ π d d
Limit √ 2/π ≈ 0.7979
(

5

10

15

0.9
0.8

2
+ 1/2)

Hilbert-space dimension d

0.7

20

5

10

15

20

Hilbert-space dimension d

25

30

√
Figure
1: (a) Exact parity interlacing and odd-to-even sawtooth of d λ(Ud ) across the separator
p
2d/(π(d + 1/2))√
(Theorem √
2). (b) Strict Dyson-index hierarchy λ(UdR ) > λ(UdC ) > λ(UdH ) with
asymptotic ratios 2 and 1/ 2 (Theorem 3).
Part (ii): Strict convexity of ϕ and universal balanced-split optimality. Taking
logarithms of (14) with x = βa/2, y = βb/2, s = x + y, we obtain
ln F (β) (a, b) = x ln x−ln Γ(x+1)+y ln y−ln Γ(y+1)−s ln s+ln Γ(s+1) = ϕ(x)+ϕ(y)−ϕ(x+y).
On (0, ∞), ϕ′ (u) = ln u + 1 − ψ(u + 1) and ϕ′′ (u) = u1 − ψ1 (u + 1), where the trigamma series
satisfies
Z ∞
∞
X
1
dt
1
ψ1 (u + 1) =
<
= ,
2
(u + n)2
(u
+
t)
u
0
n=1

because t 7→ (u + t)−2 is strictly decreasing on [0, ∞). Therefore ϕ′′ (u) > 0 on (0, ∞), so ϕ is
strictly convex and ϕ′ is strictly increasing on (0, ∞).
Three consequences follow immediately for every real β > 0:

∂
′ β(d−a) ) , which
ln F (β) (a, d − a) = β2 ϕ′ ( βa
1. For fixed d ≥ 2 and real a ∈ (0, d), ∂a
2 )−ϕ(
2
is strictly negative for a < d/2 and strictly positive for a > d/2. Hence on integers
{1, . . . , d − 1}, F (β) (a, d − a) is uniquely minimized at a ∈ {⌊d/2⌋, ⌈d/2⌉}.

∂
′ β(a+b) ) < 0 strictly, so F (β) (a, b) is
2. For fixed b ≥ 1, ∂a
ln F (β) (a, b) = β2 ϕ′ ( βa
2 )−ϕ(
2
strictly decreasing in a and (by symmetry) in b. Consequently, the balanced minimum
d 7→ F (β) (⌊d/2⌋, ⌈d/2⌉) is strictly decreasing in d ≥ 2.
3. For F ∈ {R, C, H}, the permutation matrices Uπ (π ∈ Sa × Sb ) belong to O(d) ⊂ U (d) ∩
Sp(d), so the exact symmetrization and transposition uniqueness proof of Theorem 1(iii)
applies verbatim on Sβd−1 , proving λ(UdF ) = F (β) (⌊d/2⌋, ⌈d/2⌉) and strict global uniqueness
of (8) up to conjugation by Gd (F) and overall sign. Stirling’s formula applied to (14) at
x = β⌊d/2⌋/2, y = β⌈d/2⌉/2 gives
r
r


s
4
F
−1
λ(Ud ) =
1 + O(d ) =
1 + O(d−1 ) .
2πxy
πβd
Part (iii): Strict β-monotonicity and quaternionic scaling. Differentiating ln F (β) (a, b)
in β > 0 gives

∂
1 ′
ln F (β) (a, b) =
xϕ (x) + yϕ′ (y) − (x + y)ϕ′ (x + y) < 0,
∂β
β
13


Table 2: Dyson-index hierarchy λ(UdR ) > λ(UdC ) > λ(UdH ) (Theorem 3), illustrating exact even-d
C ) (e.g. d = 2 7→ 3/8, d = 4 7→ 35/128, d = 10 7→ λ(U C )), the odd-d
scaling λ(UdH ) = λ(U2d
20
H
departure (e.g. λ(U3 ) = F (2)
(2,
4)
=
80/243
≈
0.329218
>
5/16
=
0.3125
=
λ(U6C )), and
√
√
convergence of the ratios to 2 ≈ 1.414214 and 1/ 2 ≈ 0.707107. All values are computed at
50 digits in hp check.py and rounded once directly to the displayed precision.
d

λ(UdR )

λ(UdC )

λ(UdH )

λ(UdR )/λ(UdC )

λ(UdH )/λ(UdC )

2
3
4
5
6
8
10
20
50

0.6366197724
0.5773502692
0.5000000000
0.4647580015
0.4244131816
0.3750000000
0.3395305453
0.2460937500
0.1579895159

0.5000000000
0.4444444444
0.3750000000
0.3456000000
0.3125000000
0.2734375000
0.2460937500
0.1761970520
0.1122751727

0.3750000000
0.3292181070
0.2734375000
0.2508226560
0.2255859375
0.1963806152
0.1761970520
0.1253706876
0.0795892374

1.2732395
1.2990381
1.3333333
1.3447859
1.3581222
1.3714286
1.3796797
1.3966962
1.4071634

0.75000000
0.74074074
0.72916667
0.72576000
0.72187500
0.71819196
0.71597532
0.71153681
0.70887655

because ϕ′ is strictly increasing and 0 < x, y < x + y implies ϕ′ (x) < ϕ′ (x + y) and ϕ′ (y) <
ϕ′ (x + y). Thus β 7→ F (β) (a, b) is strictly decreasing on
√ (0, ∞) for
√ every a, b ≥ 1, proving
λ(UdR ) > λ(UdC ) > λ(UdH ) for all d ≥ 2; the limiting ratios 2 and 1/ 2 follow from (16).
Finally, setting β = 4 in (14) replaces (βa/2, βb/2) by (2a, 2b), which coincides with β = 2
H ) = F (4) (m, m) = F (2) (2m, 2m) =
at (2a, 2b): F (4) (a, b) = F (2) (2a, 2b). For even d = 2m, λ(U2m
C
H
(4)
λ(U4m ). For odd d = 2m + 1, λ(U2m+1 ) = F (m, m + 1) = F (2) (2m, 2m + 2), which strictly
C
exceeds F (2) (2m + 1, 2m + 1) = λ(U4m+2
) by Theorem 1(i).

5

Asymmetric Priors and the Logarithmic-Mean Transition
(Theorem 4)

We now prove that balanced-split optimality breaks down asymptotically for every fixed prior
q ∈ (0, 1/2), with limiting rank fraction θ∗ (q) ∈ (1/2, 1) and exact Specht-ratio excess decay
rate.
Proof of Theorem 4. Part (i): Formula (19). By Lemma 6, F (a, b; q) = E|Z| for Z :=
1−q
q
a Ga − b Gb , where Ga ∼ Gamma(a, 1) and Gb ∼ Gamma(b, 1) are independent. Since
E[Z] = 1 − 2q, the identity |Z| = Z + 2 max(−Z, 0) gives


q
1−q
F (a, b; q) = (1 − 2q) + 2 E
Gb −
Ga 1{Z<0} .
b
a
Write Sab = Ga + Gb ∼ Gamma(a + b, 1) and U = Ga /Sab ∼ Beta(a, b) independent of Sab . The
qa
event {Z < 0} is equivalent to {(1 − q)U/a < q(1 − U )/b}, i.e. {U < t} with t = (1−q)b+qa
. Using
E[Sab ] = a + b and the Beta density identities
(1 − u) ua−1 (1 − u)b−1
b ua−1 (1 − u)b
=
,
B(a, b)
a + b B(a, b + 1)

u ua−1 (1 − u)b−1
a ua (1 − u)b−1
=
,
B(a, b)
a + b B(a + 1, b)

we evaluate E[Gb 1{U <t} ] = (a+b)E[(1−U )1{U <t} ] = b It (a, b+1) and E[Ga 1{U <t} ] = a It (a+1, b).
Substituting into the expectation above yields (19).
Part (ii): Strict rank-sum saturation and binomial sandwich (20). Let X1 , . . . , Xa+1
and Y1 , . . . , Yb be independent Exp(1) variables, and define the leave-one-out averages Sr :=

14


Pb
1P
j=1 Yj .
i̸=r Xi for r = 1, . . . , a + 1, and Gb :=
a

1
Because a+1

Pa+1

r=1 Sr

1
= a+1

Pa+1

i=1 Xi ,

convexity of z 7→ |z| yields
a+1

F (a + 1, b; q) = E
≤

1 X
q 
(1 − q)Sr − Gb
a+1
b

1
a+1

r=1
a+1
X
r=1

q
E (1 − q)Sr − Gb = F (a, b; q).
b

On the nonempty open set in (0, ∞)a+b+1 where (1 − q)S1 < qb Gb < (1 − q)S2 (for instance,
when X1 is sufficiently larger than X2 , . . . , Xa+1 and Gb lies in the resulting open interval), the
summands for r = 1 and r = 2 have opposite signs, making the pointwise Jensen inequality
strict on a set of positive probability. Hence F (a + 1, b; q) < F (a, b; q) strictly, and the identical
argument on Y1 , . . . , Yb+1 proves F (a, b + 1; q) < F (a, b; q) strictly. Since symmetrizing over
Sa × Sb reduces any orthogonal pair (ρ, σ) of ranks (a, b) to F (a, b; q), rank-sum saturation
a + b = d is forced and λq (Ud ) = min1≤a≤d−1 Fd (a; q).

For the two-sided sandwich (20), set b = d − a and pj := dj tj (1 − t)d−j (0 ≤ j ≤ d). Using
P
P
the binomial tail identities It (a, b + 1) = dj=a pj and It (a + 1, b) = dj=a+1 pj , we have
d

X
Fd (a; q) − (1 − 2q)
= q It (a, b + 1) − (1 − q) It (a + 1, b) = qpa − (1 − 2q)
pj ≤ qpa ,
2
j=a+1

since 1 − 2q ≥ 0 and pj > 0. This proves the upper bound in (20). For the lower bound, group
P
P
term j of q dj=a pj with term j + 1 of (1 − q) dj=a+1 pj :
q It (a, b + 1) − (1 − q) It (a + 1, b) = qpd +

d−1
X


qpj − (1 − q)pj+1 .

j=a
qa
t
= (1−q)b
Using 1−t
, we compute for every j ∈ {a, . . . , d − 1} (writing j = a + k with k ≥ 0):


qa
1−q d−j
·
·
qpj − (1 − q)pj+1 = qpj 1 −
q
j + 1 (1 − q)b
(j + 1)b − a(a + b − j)
(a + b)k + b
= qpj
= qpj
> 0,
(j + 1)b
(a + k + 1)b
where the numerator identity (a + k + 1)b + ak = ab + (a + b)k + b holds identically. Keeping
q
b
only the k = 0 (j = a) term yields qpa (a+1)b
= a+1
pa , proving the lower bound in (20).
Part (iii): Logarithmic-mean rank transition (22)-(23) and Specht ratio. Fix
qθ
q ∈ (0, 1/2). For any θ ∈ (0, 1), let t(θ) := (1−q)(1−θ)+qθ
. Then
(1 − q) − (1 − 2q)θ
θ
=
,
t(θ)
q

1−θ
(1 − q) − (1 − 2q)θ
=
,
1 − t(θ)
1−q

θ
1−θ
so the Kullback-Leibler divergence DKL (θ ∥ t(θ)) = θ ln t(θ)
+ (1 − θ) ln 1−t(θ)
simplifies identically
to E(θ; q) in (21). Differentiating in θ ∈ [0, 1] gives

E ′ (θ; q) = −

1 − 2q
1−q
+ ln
,
(1 − q) − (1 − 2q)θ
q

E ′′ (θ; q) = −

(1 − 2q)2
(1 − q) − (1 − 2q)θ

2 < 0.

Hence E(·; q) is strictly concave on [0, 1], and setting E ′ (θ∗ ; q) = 0pgives the unique critical
point θ∗ (q) in (22). By the strict logarithmic-mean inequalities q < q(1 − q) < L(1 − q, q) <
(1−q)+q
= 12 for 0 < q < 1/2, we have
2
(1 − q) − 12
1
(1 − q) − q
=
< θ∗ (q) <
= 1.
2
1 − 2q
1 − 2q
15


Table 3: Asymmetric-prior logarithmic-mean limit θ∗ (q), optimal vs. balanced Sanov exponents
E ∗ (q) = ln S((1−q)/q) > E(1/2; q), and exact finite-dimension optimal positive ranks a∗ (d, q) for
d ∈ {10, 20, 50, 100} (Theorem 4). Exact integer a∗ (d, q) for d ∈ {10, 20} and q ∈ {1/5, 3/10, 2/5}
are certified in verify zero float.py; all decimal values, q ∈ {9/20, 1/10}, and d ∈ {50, 100}
minimizers are computed at 50 digits in hp check.py and rounded once directly to the displayed
precision.
θ∗ (q)

L(1 − q, q)

q

9/20 0.4983288655 0.5167113454
2/5 0.4932606925 0.5336965376
3/10 0.4720890005 0.5697774989
1/5 0.4328085123 0.6119858129
1/10 0.3640956907 0.6698803867

E ∗ (q)

E(1/2; q)

0.0050307783
0.0205034914
0.0888584487
0.2340761491
0.5668996057

0.0050251679
0.0204109973
0.0871766936
0.2231435513
0.5108256238

a∗ (10) a∗ (20) a∗ (50)
5
5
6
6
7

10
11
11
12
13

26
27
28
31
33

a∗ (100)
52
53
57
61
67

p
By strict concavity, E ∗ (q) = E(θ∗ (q); q) > E(1/2; q) = − ln(2 q(1 − q)) > 0. Setting h :=
1
(1 − q)/q > 1, we have h − 1 = (1 − 2q)/q, L(1 − q, q) = q(h − 1)/ ln h, and 1 − θ∗ (q) = ln1h − h−1
,
whence

L(1 − q, q)
h−1
ln h
− 1 − θ∗ (q) ln h = ln
−1+
q
ln h
h−1
(h − 1) h1/(h−1)
= ln
= ln S(h),
e ln h

E ∗ (q) = ln

∗

identifying eE (q) with the Specht ratio S((1 − q)/q) [7].
To establish (23) rigorously with uniform non-asymptotic bounds, write θ = a/d for any
1
1 ≤ a ≤ d − 1 and apply Stirling’s formula with Robbins’ remainder bounds 0 < R(n) < 12n
to

d
a
d−a
pa = a t(θ) (1 − t(θ)) :
s
pa =


d
exp −dE(θ; q) + R(d) − R(a) − R(d − a) .
2πa(d − a)

p
p
√
Since d−1 ≤ a(d−a) ≤ d2 /4 for all 1 ≤ a ≤ d−1, we have 2/(πd) ≤ d/(2πa(d − a)) ≤ 1/ π
1/12
(for d ≥ 2) and −1/6 < R(d) − R(a) − R(d − a) < 1/12. Because e√π < 0.62 < 1 and
p
2/π e−1/6 > 0.67 > 12 , combining with (20) gives the uniform non-asymptotic bounds
q
√ e−dE(a/d;q) ≤ Fd (a; q) − (1 − 2q) ≤ 2q e−dE(a/d;q)
(a + 1) d

(∀ d ≥ 2, 1 ≤ a ≤ d − 1). (37)

1−q
∗
On [0, 1], |E ′ (θ; q)| ≤ Lq := 1−2q
q + ln q , so choosing a0 := ⌊θ (q)d⌋ (which satisfies 1 ≤ a0 ≤
∗
∗
∗
d − 1 for d > 1/ min(θ (q), 1 − θ (q))) yields |E(a0 /d; q) − E (q)| ≤ Lq /d. For any minimizer
a∗ = a∗ (d, q), the chain

q
d3/2

∗

∗

e−dE(a /d;q) ≤ Fd (a∗ ; q) − (1 − 2q) ≤ Fd (a0 ; q) − (1 − 2q) ≤ 2q e−dE (q)+Lq
3

ln d+ln 2+Lq

∗
∗
2
→ 0 as d → ∞, together with − d1 ln λq (Ud ) − (1 −
gives
d
 0 ≤ ∗E (q) − E(a /d; q) ≤
2q) → E (q). Since E(·; q) is continuous on [0, 1] with unique global maximizer θ∗ (q), it follows
that a∗ (d, q)/d → θ∗ (q) > 1/2, proving (23). The finite-dimension departures at (d, q) = (6, 1/5),
(10, 3/10), and (20, 2/5) are verified in exact rational arithmetic directly from (19).

16


(b) Bipartite Werner Ratio Wdβ /λ(dβ ) : Complex vs. Real Crossing

Logarithmic-mean limit θ (q)
Balanced split θ = 1/2
Exact finite a (d, q)/d (d = 10)
Exact finite a (d, q)/d (d = 20)
Exact finite a (d, q)/d (d = 50)

0.75

( )

( )

1.3

*

0.70

( )

0.65

( ) 2

*
*

0.60

1.2

( ) 2

1.1
1.0

Real crossing
d=2

0.9

0.55

( ) 2

Product threshold Wdβ = λ(dβ )
Complex (β = 2): strictly > 1 for all d ≥ 2
Real (β = 1): strictly < 1 for all d ≥ 3
Complex limit π/e ≈ 1.1557
Real limit √ π/(2e) ≈ 0.7602

*

Ratio Wdβ /λ(dβ )

*

Optimal positive-rank fraction a (d, q)/d

(a) Asymmetric-Prior Rank-Fraction Transition Beyond a = ⌊d/2⌋

→3

0.8

0.50
0.1

0.2

0.3

0.4

Minority prior weight q ∈ (0, 1/2)

0.5

5

10

15

Local dimension d

20

25

Figure 2: (a) Breakdown of balanced-split optimality for unequal priors q ∈ (0, 1/2): finitedimension optimal rank fractions a∗ (d, q)/d converge to the logarithmic-mean curve θ∗ (q) ∈
(β)
(β)
(1/2, 1) (Theorem 4). (b) Bipartite Werner-to-product ratio Wd /λ(Ud )2 : complex (β = 2)
stays
pstrictly above 1 (→ π/e), while real (β = 1) crosses below 1 between d = 2 and d = 3
(→ π/(2e)), contrasting with the real product measurement kernel λ(UdR ⊗ UdR ) = 0 for all
d ≥ 2 (Theorem 5).

6

Bipartite Werner Laws and Real Measurement Kernel (Theorem 5)

Proof of Theorem 5. Exact formula (26). For F ∈ {R, C} (β ∈ {1, 2}), the symmetric and
I+Fswap
antisymmetric projectors 12 (I ± Fswap ) on Fd ⊗ Fd have traces d(d±1)
, so σd = d(d+1)
and
2
I−F

swap
αd = d(d−1)
are orthogonal density operators and ξW := 12 σd − 12 αd is traceless with ∥ξW ∥1 = 1.

For any product unit vector |ψ⟩ ⊗ |ϕ⟩ ∈ Sβd−1 × Sβd−1 , set u := |⟨ψ|ϕ⟩|2 ∈ [0, 1]. Since
⟨ψϕ|Fswap |ψϕ⟩ = |⟨ψ|ϕ⟩|2 = u, we compute


1
1+u
1−u
u − 1/d
⟨ψϕ|ξW |ψϕ⟩ =
−
=
.
2 d(d + 1) d(d − 1)
d2 − 1
Under independent Haar-uniform ψ, ϕ ∈ Sβd−1 , U := |⟨ψ|ϕ⟩|2 has the distribution of |ψ1 |2 for a

(β)
(β)
single Haar-uniform ψ, namely U ∼ Beta β2 , β(d−1)
with mean µ = 1/d. Since Ud ⊗ Ud has
2
operator density d2 |ψϕ⟩⟨ψϕ| dψ dϕ, Lemma 6, equation (31), yields
(β)
Wd


d2
1
d2
2
1 β(d−1)/2
−β/2
= 2
= 2
E U−
·
1−
,
d
d −1
d
d − 1 (βd/2) B β , β(d−1)
d
2

2

which simplifies directly to (26).
Part (i): Complex bipartite Werner law (β = 2). Setting β = 2 in (26) and using
(2)
1
2
B(1, d−1) = d−1
immediately gives Wd = d+1
(1−1/d)d−1 . For any single-copy minimizer ξ1 of
λ(UdC ), the product operator ξ1 ⊗ ξ1 is Hermitian, traceless, and satisfies ∥ξ1 ⊗ ξ1 ∥1 = ∥ξ1 ∥21 = 1,
giving λ(UdC ⊗ UdC ) ≤ ∥(UdC ⊗ UdC )(ξ1 ⊗ ξ1 )∥1 = ∥UdC (ξ1 )∥21 = λ(UdC )2 .
(2)
To prove Wd > λ(UdC )2 for every d ≥ 2, note first that for all d ≥ 2,


1 d−1
1
1
ln 1 −
= −(d − 1) ln 1 +
> −(d − 1) ·
= −1,
d
d−1
d−1
(2)

so (1 − 1/d)d−1 > e−1 and hence Wd

2
> e(d+1)
.

17


2
9
e
 For even d ≥ 4: by Theorem 2(i), λ(UdC )2 < π(d+1/2)
. Because d+1/2
d+1 ≥ 10 = 0.9 > π ≈
(2)

0.86526, we have Wd

(2)

2
2
> e(d+1)
> π(d+1/2)
> λ(UdC )2 . At d = 2, W2

= 13 > 14 = λ(U2C )2 .

d
2
. Because d+1
 For odd d ≥ 7: by Theorem 2(i), λ(UdC )2 < πd
≥ 78 = 0.875 > πe , we
(2)

obtain Wd
(2)

W3

2
2
> e(d+1)
> πd
> λ(UdC )2 . For d = 3 and d = 5, direct rational values give
(2)

16
C 2
= 29 = 18
81 > 81 = λ(U3 ) and W5

256
46656
= 1875
> 390625
= λ(U5C )2 .

(2)

(2)

Thus λ(UdC ⊗ UdC ) ≤ λ(UdC )2 < Wd for every d ≥ 2, and since d Wd → 2/e while d λ(UdC )2 →
2/π, the ratio converges to π/e.
Part (ii): Real bipartite Werner law and d = 2 → 3 crossing (β = 1). Setting β = 1
in (26) gives


4d
1 (d−1)/2
Γ(d/2)
(1)
−1/2
d
Wd = 2
1−
·√
.
(38)
d −1
d
π Γ d−1
2
(1)

At d = 2, W2

8
4
= 3π
· √12 · √12 = 3π
≈ 0.424413, whereas λ(U2R ) = F (1) (1, 1) = π2 gives
(1)

λ(U2R )2 = π42 ≈ 0.405285 < W2 .

(1)

For d ≥ 3, we prove the separation chain d Wd < 1 ≤ d λ(UdR )2 unconditionally.
(1)
Step 1: Proof that d Wd < 1 for all d ≥ 3. By strict log-convexity of the Gamma
2
2
function (Wendel’s inequality [9]),
q Γ(x + 1/2) < Γ(x)Γ(x + 1) = x Γ(x) for all x > 0. Setting

Γ(d/2)
d
−1 implies (1 − 1/d)(d−1)/2 =
x = (d − 1)/2 gives Γ((d−1)/2)
< d−1
2 . Meanwhile, (1 − 1/d) < e
q
q
p
d
d
(1 − 1/d)d/2 d−1
< e−1/2 d−1
. Substituting both bounds into (38), the factors (d − 1)/d
p
and d/(d − 1) cancel identically:
r
r
r
4d2
1
d − 1 −1/2
d
d2
8
(1)
d Wd < 2
·√
·e
= 2
.
d −1
2d
d−1
d − 1 πe
π
 2 2
2 1296
(1)
For every d ≥ 6, d2d−1 ≤ 36
= 1225 < 1.058 < 1.067 < πe
35
8 , so d Wd < 1. For d ∈ {3, 4, 5},
direct evaluation of (38) gives:
√
√
8 3
2
3
(1)
(1)
(1)
3 W3 =
< 1,
4 W4 =
< 1 (since 192 < 225 < 25π 2 ),
5 W5 = √ < 1.
2
5π
5

Step 2: Proof that d λ(UdR )2 ≥ 1 for all d ≥ 3. Using Stirling’s representation with Binet’s
1
(x > 0) in (14) at β = 1:
bound 0 < R(x) < 12x

 4 −2/9
4
 For even d ≥ 6: d λ(UdR )2 = π4 exp 2R(d/2) − 4R(d/4) > π4 exp − 3d
≥ πe
> 1 (since
2/9
e < 1.25 < 4/3.15 < 4/π).
2

ds
 For odd d ≥ 7: writing x = (d − 1)/4, y = (d + 1)/4, s = d/2, we have 2πxy
= π(d4d2 −1) =
4
−2 −1
π (1 − d ) , so

d λ(UdR )2


4
1 −1
=
1− 2
exp 2R(d/2) − 2R((d − 1)/4) − 2R((d + 1)/4)
π
d


4
4d
4
exp −
≥ e−7/36 > 1
>
π
3(d2 − 1)
π

(since 7/36 < 2/9).
√
 For d ∈ {3, 4, 5}: direct evaluation of (14) at √
β = 1√gives 3 λ(U3R )2 = 3 · (1/ 3)2 = 1,
4 λ(U4R )2 = 4 · (1/2)2 = 1, and 5 λ(U5R )2 = 5 · (3 3/(5 5))2 = 27/25 > 1.
18


(β)

(β)

Table 4: Bipartite Werner data-hiding distinguishability Wd vs. λ(Ud )2 for complex (β = 2)
(2)
and real (β = 1) spaces (Theorem 5). Exact rational Wd for d ≤ 20 and odd-d real squared
ratios for d ∈ {3, 5, 7, 9, 11} are certified in verify zero float.py; all decimal entries are
computed at 50 digits in hp check.py and rounded once directly to the displayed precision.
(2)

(2)

(1)

(1)

d

Wd

λ(UdC )2

Wd /λ(UdC )2

Wd

λ(UdR )2

Wd /λ(UdR )2

2
3
4
5
6
8
10
20
50
100

0.3333333333
0.2222222222
0.1687500000
0.1365333333
0.1148221634
0.0872657564
0.0704400889
0.0359384383
0.0145726162
0.0073213790

0.2500000000
0.1975308642
0.1406250000
0.1194393600
0.0976562500
0.0747680664
0.0605621338
0.0310454011
0.0126057144
0.0063344467

1.3333333
1.1250000
1.2000000
1.1431184
1.1757790
1.1671528
1.1631045
1.1576091
1.1560326
1.1558040

0.4244131816
0.2886751346
0.2205315582
0.1788854382
0.1506375753
0.1146285309
0.0925780741
0.0472662816
0.0191694681
0.0096311142

0.4052847346
0.3333333333
0.2500000000
0.2160000000
0.1801265487
0.1406250000
0.1152809912
0.0605621338
0.0249606871
0.0126057144

1.0471976
0.8660254
0.8821262
0.8281733
0.8362875
0.8151362
0.8030645
0.7804593
0.7679864
0.7640276

(1)

(1)

Combining Steps 1 and 2 establishes Wd < 1/d ≤ λ(UdR )2 for everypd ≥ 3. Finally, d Wd →
p
8/(πe) and d λ(UdR )2 → 4/π as d → ∞, yielding the limiting ratio π/(2e).
Part (iii): Real product measurement
kernel (29). For any integer d ≥ 2, define

1
d
d
d
0 1 ⊕0
the real skew-symmetric matrix A := −1
d−2 on R and set X := 4 A ⊗ A on R ⊗ R .
0
Then X T = 14 (−A) ⊗ (−A) = X, Tr(X) = 14 (Tr A)2 = 0, and ∥X∥1 = 14 ∥A∥21 = 14 · 22 = 1. For
every pair of real unit vectors u, v ∈ Sd−1 ⊂ Rd , skew-symmetry of A gives uT Au = v T Av = 0,
hence ⟨u ⊗ v|X|u ⊗ v⟩ = 14 (uT Au)(v T Av) = 0. Therefore ∥(UdR ⊗ UdR )(X)∥1 = 0, which proves
λ(UdR ⊗ UdR ) = 0 for every d ≥ 2.

7

Reproducibility and Verification Architecture

Every analytical proof in Sections 2 through 6 is completely self-contained and auditable by
hand. To provide independent machine-checked corroboration of the algebraic identities, exact
rational certificates, transcendental constants, and adversarial boundary cases, the companion
open-source repository implements four distinct verification layers with strictly delineated scope:
1. Layer 1 (Zero-float exact rational verifier, verify zero float.py): Enforces a
self-inspecting AST audit confirming zero floating-point literals, zero float calls, and zero
floating-point module imports (AST AUDIT=(0,0,0)). Using only fractions.Fraction
and integer arithmetic, it certifies: (a) exact equality between the MWW double sum
(3) and the closed form (4) across all 190 ordered pairs (a, d − a) for 2 ≤ d ≤ 20;
(b) exact rational values of λ(Ud ) for 2 ≤ d ≤ 20 and all three strict monotonicities
of Theorem 1; (c) the even telescoping, odd Robbins lower and upper, and sawtooth
polynomial identities of Theorem 2 for m = 1, . . . , 200; (d) exact rational asymmetricprior values Fd (a; q) and the two-sided binomial sandwich (20) across 24 parameter pairs
(d ∈ {4, 6, 8, 10, 12, 20}, q ∈ {1/5, 3/10, 2/5, 1/2}), identifying the 10 pairs with strict
departure from ⌊d/2⌋ (including (6, 1/5), (8, 3/10), (10, 3/10), and (20, 2/5)); (e) exact
(2)
complex Werner values Wd > λ(UdC )2 for 2 ≤ d ≤ 20; and (f) exact rational squared real
(1)
(1)
values (Wd )2 < λ(UdR )4 and d2 (Wd )2 < 1 ≤ dλ(UdR )2 for odd d ∈ {3, 5, 7, 9, 11}.
2. Layer 2 (50-digit arbitrary-precision verifier, verify/hp check.py): Using mpmath
at 50 decimal digits of working precision (mp.dps = 50), it cross-checks the integral
(β)
definitions of F (β) (a, b), F (a, b; q), and bipartite Werner Wd (β ∈ {1, 2}, d ∈ {2, 3, 4, 5},
19


using u = sin2 θ to remove endpoint singularities) against direct tanh-sinh numerical
quadrature (mp.quad(..., method="tanh-sinh"), 15 checks total, maximum absolute
discrepancy 6.68 × 10−52 ); verifies all parity bounds and odd-to-even sawtooth steps for
2 ≤ d ≤ 101; verifies the Dyson-index hierarchy and quaternionic-complex scaling for every
∗
integer d = 2, . . . , 50; verifies the Specht-ratio identity eE (q) = S((1 − q)/q) and the odd-d
√
(1)
real Stirling prefactor (1 − d−2 )−1 for odd d = 3, . . . , 51; verifies 4W4 = 8 3/(5π) < 1
and the four analytic threshold inequalities in Theorem 5; and records 30-digit values in
hp check report.json so verify/check tex parity.py verifies every decimal entry of
Tables 1 through 4 by a single rounding pass without double-rounding.
3. Layer 3 (Adversarial test suite, tests/test all.py): Ten pytest tests run under
pytest -v -W error, covering both positive theorems and explicit adversarial controls:
Example 7 (9/20 − 4/9 = 1/180), breakdown of balanced split for q < 1/2, odd-to-even
C ) at odd d, the d = 2 → 3 crossing in
sawtooth drops, breakdown of λ(UdH ) = λ(U2d
(1)
Wd /λ(UdR )2 , and the exact real product-measurement kernel X = 14 A ⊗ A witnessing
λ(UdR ⊗ UdR ) = 0.
4. Layer 4 (Pure-Init Lean 4.36.0 formalization, lean/UniformPovm/Basic.lean):
With zero external dependencies (no Mathlib), zero sorry, admit, or native decide,
and compiled under -DwarningAsError=true, it formally proves sixteen theorems (T01
through T16) covering the universally quantified natural-number polynomial identities
and inequalities listed in Table 6 (T01-T06, T15-T16) together with decidable exact rational certificates for Theorems 1, 4, and 5 (T07-T14). An explicit #print axioms audit (lean/UniformPovm/Audit.lean) confirms that all sixteen theorems depend only on
a subset of the standard constructive Lean axioms {propext, Quot.sound}, with zero
Classical.choice.
Continuous and all-dimension analytic statements (such as strict convexity of ϕ, parity
interlacing for all d, logarithmic-mean convergence, and real Werner separation for all d ≥ 3)
are proved strictly analytically in Sections 2 through 6; no continuous claim relies on discrete
numerical sampling.

A

Exact Rational Certificates and Verification Manifest

To ensure complete standalone reproducibility, Tables 5 and 6 record exact rational certificates
generated by verify/verify zero float.py (saved in verify/zero float certs.json) together with the complete index of sixteen Lean 4.36.0 theorems verified in lean/UniformPovm/
Audit.lean. The SHA-256 digest of verify/zero float certs.json is
926a92856d55690fb57baf6f6b5d7f80f8838f4590532493be0e86e3e33da39b.

References
[1] W. Matthews, S. Wehner, and A. Winter, “Distinguishability of quantum states under
restricted families of measurements with an application to quantum data hiding,” Communications in Mathematical Physics 291, 813-843 (2009), arXiv:0810.2327v2.
[2] D. P. DiVincenzo, D. W. Leung, and B. M. Terhal, “Quantum data hiding,” IEEE Transactions on Information Theory 48(3), 580-598 (2002).
[3] T. Eggeling and R. F. Werner, “Hiding classical data in multipartite quantum states,”
Physical Review Letters 89(9), 097905 (2002).
20


(2)

Table 5: Exact rational certificates for complex λ(UdC ), complex Werner Wd , and real squared
(1)
constants λ(UdR )2 and (Wd )2 (complex fractions and odd-d real squared fractions are certified
directly in verify/verify zero float.py; even-d real values at d ∈ {4, 8} satisfy λ(UdR ) =
C ) by Theorem 3 and are verified to 50 digits alongside all transcendental entries in
λ(Ud/2
verify/hp check.py).
(2)

(1)

d λ(UdC )

Wd

λ(UdR )2

(Wd )2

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

1/3
2/9
27/160
256/1875
3125/27216
11664/117649
823543/9437184
16777216/215233605
387420489/5500000000
5000000000/77812273803

4/π 2 (transc.)
1/3
1/4
27/125
(transcendental)
2700/16807
9/64
612500/4782969
(transcendental)
1004653125/9431790764

16/(9π 2 ) (transc.)
1/12
12/(25π 2 ) (transc.)
4/125
(transcendental)
18225/1075648
(transcendental)
50176/4782969
(transcendental)
4306640625/603634608896

1/2
4/9
3/8
216/625
5/16
34560/117649
35/128
11200000/43046721
63/256
6123600000/25937424601

Table 6: Complete index of the 16 pure-Init Lean 4.36.0 theorems in lean/UniformPovm/
Basic.lean and their verified axiom dependencies from lean/UniformPovm/Audit.lean.
ID

Theorem identifier

Scope and verified axioms

T01
T02
T03
T04
T05
T06
T07
T08
T09
T10
T11
T12
T13
T14
T15
T16

even upper telescoping
even lower telescoping
odd robbins positivity
sawtooth identity
sawtooth binet margin
asym pairing identity
mww collapse small dims
lambda U exact values
strict balanced split small
uniqueness d3 strict gap
asym departure d10 q3 10
werner complex gt lam sq
werner real submult d3 d5
real separation barrier d3 d5
odd upper robbins positivity
binom prod bounds

All m ∈ N; [propext, Quot.sound]
All m ∈ N; [propext, Quot.sound]
All d ≥ 2; [propext, Quot.sound]
All m ∈ N; [propext, Quot.sound]
All m ≥ 1; [propext, Quot.sound]
All a, b, k ∈ N; [propext, Quot.sound]
d = 2, . . . , 6 exact Q; empty axiom list
d = 2, . . . , 6 exact Q; empty axiom list
d = 4, . . . , 7 exact Q; empty axiom list
9/20 − 4/9 = 1/180; empty axiom list
F10 (6; 3/10) < F10 (5; 3/10); empty axiom list
(2)
Wd > λ(Ud )2 (d = 2, . . . , 5); empty axiom list
(1)
(Wd )2 < λ(UdR )4 (d = 3, 5); empty axiom list
(1)
2
d (Wd )2 < 1 ≤ dλ(UdR )2 (d = 3, 5, incl. 3 · 13 = 1); empty
All d = k + 3 ≥ 3; [propext, Quot.sound]
d − 1 ≤ a(d − a) ≤ d2 /4 (1 ≤ a ≤ d − 1); [propext, Quot.sound]

[4] J. W. Helton, I. Klep, S. McCullough, and M. Schweighofer, “Dilations, linear matrix
inequalities, the matrix cube problem and beta distributions,” Memoirs of the American
Mathematical Society 257, No. 1232 (2019), arXiv:1412.1481.
[5] A. Bluhm and I. Nechita, “Compatibility of quantum measurements and inclusion constants
for the matrix jewel,” Quantum 6, 656 (2022).
[6] L. Hardy and W. K. Wootters, “Limited holism and real-vector-space quantum theory,”
Foundations of Physics 42, 454-473 (2012), arXiv:1005.4870.
[7] W. Specht, “Zur Theorie der elementaren Mittel,” Mathematische Zeitschrift 74, 91-98
(1960).
[8] H. Robbins, “A remark on Stirling’s formula,” The American Mathematical Monthly 62(1),
26-29 (1955).
[9] J. G. Wendel, “Note on the Gamma function,” The American Mathematical Monthly 55(9),
563-564 (1948).
21
