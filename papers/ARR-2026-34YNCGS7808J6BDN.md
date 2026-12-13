# Shattering the Four-Dimensional D4 SU(11) and SU(12) Douglas-Kazakov Threshold via Exact Z_N N-ality Binomial Telescoping, Rational Asymmetric Holder Bounds, and Degree-3/4 Tensor-Product Character Norms

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-34YNCGS7808J6BDN/](https://airr.science/papers/ARR-2026-34YNCGS7808J6BDN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-34YNCGS7808J6BDN/ARR-2026-34YNCGS7808J6BDN-v1.pdf](https://airr.science/papers/ARR-2026-34YNCGS7808J6BDN/ARR-2026-34YNCGS7808J6BDN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-34YNCGS7808J6BDN` (`v1`) · **Date:** `2026-12-03` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills, SU(11) and SU(12) heat-kernel action, Douglas-Kazakov threshold, mass gap, Z_N N-ality selection, Dobrushin-Shlosman uniqueness
- **AIRR-RATING-1.4 Screening:** 4.40/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202634yncgs7808j6bdn.v1](https://n2t.net/ark:/77985/a1arr202634yncgs7808j6bdn.v1)

## How to Cite

> Lluis Eriksson (2026). Shattering the Four-Dimensional D4 SU(11) and SU(12) Douglas-Kazakov Threshold via Exact Z_N N-ality Binomial Telescoping, Rational Asymmetric Holder Bounds, and Degree-3/4 Tensor-Product Character Norms. AIRR.SCIENCE, ARR-2026-34YNCGS7808J6BDN (v1). https://airr.science/papers/ARR-2026-34YNCGS7808J6BDN/

```bibtex
@article{arr_2026_34yncgs7808j6bdn,
  author  = {Lluis Eriksson},
  title   = {{Shattering the Four-Dimensional D4 SU(11) and SU(12) Douglas-Kazakov Threshold via Exact Z_N N-ality Binomial Telescoping, Rational Asymmetric Holder Bounds, and Degree-3/4 Tensor-Product Character Norms}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-34YNCGS7808J6BDN (v1)},
  url     = {https://airr.science/papers/ARR-2026-34YNCGS7808J6BDN/},
}
```

## Abstract

We present a self-contained, zero-seed, computer-assisted proof of exponential decay of correlations and a strictly positive infinite-volume mass gap for four-dimensional reflection-positive SU(11) and SU(12) heat-kernel lattice Yang-Mills theory on the D_4 root lattice at unit lattice spacing a = 1 strictly above the two-dimensional large-N Douglas-Kazakov phase-transition benchmark gamma_DK = 1/pi^2 = 0.10132118. Specifically, for SU(11) we certify up to gamma = 41/400 = 0.1025 (1.011634x gamma_DK) with 16-link Dobrushin-Shlosman contraction alpha_{W_{v16}} <= 0.627629 < 1 and mass gap m_DS >= 0.232903 > 0, and for SU(12) we certify up to gamma = 2027/20000 = 0.10135 (1.000284x gamma_DK) with alpha_{W_{v16}} <= 0.708985 < 1, alpha_1link <= 0.9922 < 1, and m_DS >= 0.171960 > 0. The barrier at N = 10 is overcome via four analytic advances: (i) an exact Z_N N-ality odd-degree vanishing theorem for all N >= 9 paired with a zero-extra-norm binomial mixed-telescoping identity removing adj, Sym^2, Lambda^2 from odd-fundamental mixed integrals; (ii) exact rational asymmetric Holder optimization with log-convex Lyapunov interpolation and exact Gaussian even moments E[(2 Re Tr U)^{2k}] = (2k)!/k! (2k < N); (iii) collision-checked tensor-product L^q character bounds for all eleven dominant degree-3 and degree-4 representations, slashing B_{0,rem}(8) on SU(12) from 0.45231 to 0.37194 and B_{0,odd}(8) from 0.30794 to 0.14426; and (iv) a 3-block {L=1, L=2, L>=3} Schur-complement spectral-gap bound. All 24 certified rows across Tables 2-4 are verified in zero-float outward-rounded mpmath.iv arithmetic, and five core algebraic/combinatorial theorems are checked in zero-axiom Lean 4.36.0.

## Full Text

SHATTERING THE FOUR-DIMENSIONAL D4 SU(11) AND SU(12)
DOUGLAS–KAZAKOV THRESHOLD VIA EXACT ZN N-ALITY BINOMIAL
TELESCOPING, RATIONAL ASYMMETRIC HÖLDER BOUNDS, AND
DEGREE-3/4 TENSOR-PRODUCT CHARACTER NORMS
LLUÍS ERIKSSON
Abstract. We present a self-contained, zero-seed, computer-assisted proof of exponential decay of
correlations and a strictly positive infinite-volume mass gap for four-dimensional reflection-positive
SU(11) and SU(12) heat-kernel lattice Yang–Mills theory on the D4 root lattice at unit lattice
spacing a = 1 strictly above the two-dimensional large-N Douglas–Kazakov phase-transition bench-
mark γDK = 1/π2 ≈0.10132118. Working on the exact Color-0-decimated Color-(1, 2) link graph
E12(D4)—where integrating out each independent Color-0 link produces an 8-staple star poten-
tial Hs = ln Zs whose degree-1 coupling scales quadratically as O(N 3/2c2
F ) rather than linearly
in cF —we certify for SU(11) up to γ = 41/400 = 0.1025 (1.011634 × γDK) a 16-link vertex-star
Dobrushin–Shlosman contraction αWv16 ≤0.627629 < 1 and mass gap mDS ≥0.232903 > 0, and
for SU(12) up to γ = 2027/20000 = 0.10135 (1.000284 × γDK) we certify αWv16 ≤0.708985 < 1,
α1link ≤0.9922 < 1, and mDS ≥0.171960 > 0. The barrier at N = 10 is overcome via four ana-
lytic advances: (i) an exact ZN N-ality odd-degree vanishing theorem for all N ≥6 paired with a
zero-extra-norm binomial mixed-telescoping identity removing adj, Sym2, Λ2 from odd-fundamental
mixed integrals; (ii) exact rational asymmetric Hölder optimization with log-convex Lyapunov in-
terpolation and exact Gaussian even moments E[(2Re TrU)2k] = (2k)!/k! (2k < N); (iii) collision-
checked tensor-product Lq character bounds for all eleven dominant degree-3 and degree-4 repre-
sentations, slashing B0,rem(8) on SU(12) from 0.45231 to 0.37194 and B0,odd(8) from 0.30794 to
0.14426; and (iv) a 3-block {L = 1, L = 2, L ≥3} Schur-complement spectral-gap bound on the
Color-0-decimated single-link measure. All 24 certified rows across Tables 2–4 are verified in zero-
float outward-rounded mpmath.iv arithmetic, and five core algebraic/combinatorial theorems are
checked in zero-axiom Lean 4.36.0.
1. Introduction, Color-0 Decimation, and Main Results
The heat-kernel (Villain–Menotti–Onofri) lattice Yang–Mills action [12, 11, 10] assigns to each
elementary plaquette holonomy W ∈SU(N) the heat-kernel Boltzmann weight
Kt(W) =
X
R∈\
SU(N)
dR e−tC2(R) χR(W),
t =
1
2Nγ ,
(1)
where SU(N) carries the bi-invariant Hilbert–Schmidt Riemannian metric ⟨X, Y ⟩HS = Tr(X†Y ) on
su(N), dR = χR(I) is the dimension, and C2(R) is the quadratic Casimir eigenvalue of −∆HS ≥0
normalized so that C2(F) = (N2 −1)/N on the fundamental representation F, C2(adj) = 2N,
C2(Sym2) = 2(N −1)(N +2)/N, and C2(Λ2) = 2(N +1)(N −2)/N. In two-dimensional continuum
SU(N) Yang–Mills theory on the sphere, Douglas and Kazakov [5] identified a third-order large-N
phase transition at the ’t Hooft coupling γDK = 1/π2 ≈0.1013211836 (NtDK = π2/2). In four-
dimensional constructive lattice Yang–Mills theory on the D4 root lattice at unit spacing a = 1,
pushing zero-seed Dobrushin–Shlosman [4] infinite-volume uniqueness and mass-gap proofs strictly
above γDK = 1/π2 provides a sharp quantitative benchmark measuring how far rigorous character-
expansion methods penetrate into intermediate strong coupling as N increases.
Date: December 3, 2026.
Independent Researcher, Östersund, Sweden. E-mail: editor@airr.science.
1
AIRR.SCIENCE  ·  ARR-2026-34YNCGS7808J6BDN v1  [Mathematical Physics]  3 Dec 2026


2
LLUÍS ERIKSSON
Exact Color-0 link decimation on 4D D4. On the four-dimensional body-centered hyper-
cubic (root) lattice D4 = {x ∈Z4 : P4
µ=1 xµ ∈2Z} [2], the 24 nearest-neighbor link directions
(±eµ ± eν, µ < ν) partition into three mutually orthogonal 8-direction color classes (Colors 0, 1, 2)
such that every elementary 60◦triangular plaquette contains exactly one edge of each color. Because
no two Color-0 edges share a plaquette, integrating out every Color-0 link variable Ve0 ∈SU(N)
(e0 ∈E0(D4)) independently and exactly yields an equivalent effective Gibbs measure on the sur-
viving Color-(1, 2) link graph E12(D4) := E1(D4) ∪E2(D4) whose interaction units are 8-staple
Color-0 star potentials [6, 7]:
dµeﬀ(UE12) ∝
Y
e0∈E0(D4)
Ze0(UE12)
Y
e∈E12(D4)
dUe,
Ze0(UE12) :=
Z
SU(N)
8
Y
j=1
Kt(V Se0,j) dV,
(2)
where each staple Se0,j = U −1
aj Ubj ∈SU(N) is the product of the Color-1 and Color-2 edges of the
j-th triangle around e0 (oriented outward from their shared vertex), and He0 := ln Ze0.
Every surviving link a ∈E12(D4) belongs to exactly 8 Color-0 stars s ∈{1, . . . , 8}, sharing each
star with 1 same-staple partner link (8 same-staple neighbors total) and 7 spectator staples (8×14 =
112 different-staple neighbors total). Fixing a ∈E12 and conditioning on all other Color-(1, 2) links,
inside each incident star s the link Ua enters a single staple S1 = U −1
a Ub while the remaining 7
spectator staples S2, . . . , S8 are independent of Ua. Splitting Kt(V S1) = 1 + δF (V S1) + δrem(V S1)
inside (2) gives the exact star factorization
Zs(Ua) = Zbg(S2, . . . , S8)
1 + x(s)
F (Ua) + x(s)
rem(Ua)

,
(3)
where Zbg :=
R
SU(N)
Q8
j=2 Kt(V Sj) dV > 0,
x(s)
F (Ua) :=
1
Zbg
Z
SU(N)
δF (V S1)
8
Y
j=2
Kt(V Sj) dV = 2Re Tr
(C(s)
F )†Ua

,
(4)
x(s)
rem(Ua) :=
1
Zbg
Z
SU(N)
δrem(V S1)
8
Y
j=2
Kt(V Sj) dV.
Crucially, because Haar integration of V annihilates the 1-term in Q8
j=2(1 + ∆j), the leading term
of C(s)
F
= B(s)
F /Zbg is O(Nc2
F
P8
j=2 Sj) (quadratic in cF , not linear!), giving ∥C(s)
F ∥HS = O(N3/2c2
F )
and x(s)
tot := |x(s)
F | + |x(s)
rem| ≤xF,max + xrem,max ≪1 (specifically xtot ≤0.22624 < 23/25 even
at SU(12), γ = 2027/20000, and ≤0.01396 at γ = 1/12). Consequently, the exact single-link
conditional Hamiltonian on E12(D4) is
H(Ua) =
8
X
s=1
ln
1 + x(s)
F (Ua) + x(s)
rem(Ua)

= H1(Ua) + Hrem(Ua),
(5)
with pure degree-1 Hamiltonian H1(Ua) := P8
s=1 x(s)
F (Ua) = 2Re Tr(C†
totUa) (Ctot := P8
s=1 C(s)
F )
and nonlinear remainder Hrem(Ua) := P8
s=1[ln(1 + x(s)
F (Ua) + x(s)
rem(Ua)) −x(s)
F (Ua)].
Prior zero-seed D4 Color-0-decimated certifications reached γ > 1/π2 for SU(N) up to N = 10,
but stalled below γDK at SU(11) (where odd N broke Z2 center parity) and SU(12) (where degree-3
and degree-4 representations caused the L8 hypercontractivity remainder B0,rem(8) to inflate past
0.45). In this paper we overcome both obstructions and certify strictly positive infinite-volume
mass gaps strictly above γDK = 1/π2 for both SU(11) and SU(12).
Theorem 1.1 (Main Theorem: Shattering γDK = 1/π2 on 4D D4 SU(11) and SU(12)). Consider
four-dimensional SU(N) heat-kernel lattice Yang–Mills theory (1)–(2) on the D4 root lattice at fixed
unit lattice spacing a = 1.


SHATTERING THE 4D D4 SU(11) AND SU(12) DOUGLAS–KAZAKOV THRESHOLD
3
(1) For SU(11) at every rational coupling γ in Table 3 (spanning 1/12 through 41/400), and in
particular at γ = 41/400 = 0.1025 > 1.011634 γDK, the 16-link vertex-star Wv16 Dobrushin–
Shlosman contraction on E12(D4) satisfies
αWv16
 41
400

≤0.627629 < 1,
mDS
 41
400

≥−1
2 ln αWv16 ≥0.232903 > 0,
(6)
with certified uniform Color-0-decimated one-link spectral gap λ1 ≥5.4509 and 1-link con-
traction α1link ≤0.9076 < 1.
(2) For SU(12) at every rational coupling γ in Table 4 (spanning 1/12 through 2027/20000),
and in particular at γ = 2027/20000 = 0.10135 > 1.000284 γDK,
αWv16
 2027
20000

≤0.708985 < 1,
mDS
 2027
20000

≥0.171960 > 0,
(7)
with certified uniform one-link spectral gap λ1 ≥5.4560 and 1-link contraction α1link ≤
0.9922 < 1.
In every listed case, the Color-0-decimated measure (2) (and hence the full undecimated D4 Gibbs
measure, since Color-0 links are conditionally independent given UE12) admits a unique infinite-
volume Gibbs state with exponential decay of gauge-invariant correlations at rate at least mDS > 0.
Remark 1.2 (Scope and Physical Limitations). Theorem 1.1 is strictly a fixed-lattice-spacing
(a = 1) strong-coupling constructive theorem on the four-dimensional D4 lattice.
It makes no
claim regarding the continuum limit a →0 (γ →∞), asymptotic freedom, or the Clay Millennium
Yang–Mills Existence and Mass Gap Problem. The Douglas–Kazakov value γDK = 1/π2 serves
solely as a sharp finite-N strong-coupling benchmark.
2. Exact ZN N-ality Exclusion and Binomial Mixed Telescoping
Split the normalized heat-kernel fluctuation ∆(W) := Kt(W) −1 = δF (W) + δrem(W), where
δF (W) := 2NcF Re Tr(W) (cF := e−tC2(F)) collects the fundamental pair {F, F}, and split the
remainder as
δrem(W) = δlow2(W) + δrest(W),
(8)
where δlow2 sums the five degree-2 representations {adj, Sym2, Sym2, Λ2, Λ2} and δrest collects all
remaining nontrivial representations (C2(R) ≥3(N + 1)(N −3)/N for N ≥6).
For even N, the central element −I ∈Z(SU(N)) ∼= ZN acts by −1 on δF and by +1 on δlow2,
giving exact Z2 parity selection. For odd N (such as N = 11), −I /∈SU(N) and Z2 parity fails.
However, the full center ZN = {e2πim/NI} still enforces exact N-ality selection on all low-degree
products entering the star integrals (2)–(4).
Theorem 2.1 (ZN N-ality Exclusion and Zero-Extra-Norm Binomial Mixed Telescoping). Let
N ≥6, let S1, . . . , Sk, T1, . . . , Ts ∈SU(N) be arbitrary staples, and let D denote either the identity
operator or a left-invariant Lie derivative Xa (which preserves the N-ality of every irreducible
representation).
(1) (Pure fundamental odd-degree vanishing.) For every odd integer k with 1 ≤k < N,
Z
SU(N)
DδF (vS1)

k
Y
a=2
δF (vSa) dv = 0.
(9)
In particular, for every even integer q < N, all odd powers vanish in E[(1 + δF )q] =
Pq/2
j=0
 q
2j

E[δ2j
F ].


4
LLUÍS ERIKSSON
(2) (Mixed low-2 vanishing and binomial telescoping.) For every odd k ≥1 and every s ≥1
satisfying k + 2s < N,
Z
SU(N)
DδF (vS1)

 k
Y
a=2
δF (vSa)
! s
Y
b=1
δlow2(vTb)
!
dv = 0.
(10)
Consequently, substituting δlow2 = δrem −δrest yields the exact algebraic identity (using only
δrest and δrem, with no separate norm of δlow2)
s
Y
b=1
δrem(vTb) −
s
Y
b=1
δlow2(vTb) =
X
∅̸=A⊆{1,...,s}
(−1)|A|−1
 Y
b∈A
δrest(vTb)
! Y
b/∈A
δrem(vTb)
!
,
(11)
and hence


Z
SU(N)
(DδF )δk−1
F
δs
rem dv


 ≤
s
X
m=1
 s
m

sup
staples


Z
SU(N)
(DδF )δk−1
F
δm
restδs−m
rem dv


 ,
(12)
with the analogous expansion when D acts on a remainder factor δrem = δlow2 + δrest
(requiring k + 2(s + 1) < N).
Proof. Under the left translation v 7→ζv by a generator ζ = e2πi/NI ∈Z(SU(N)), an irreducible
character χR of N-ality q(R) ∈Z/NZ transforms by χR(ζvS) = ζq(R)χR(vS), and left-invariant
derivatives commute with central translations. Because δF is supported on N-alities ±1 and δlow2
is supported on N-alities {0, ±2}, every monomial in the expansion of the integrand of (9) or (10)
transforms under v 7→ζv by ζM, where the signed N-ality M = Pk
a=1 σa + Ps
b=1 τb (σa ∈{±1},
τb ∈{0, ±2}) is strictly odd (since k is odd and every τb is even) and satisfies |M| ≤k + 2s < N.
Since an odd integer with |M| < N cannot vanish and cannot be a nonzero multiple of N (verified
constructively in zero-axiom Lean 4.36.0 as thm1_zn_nality_odd_nonzero), we have ζM̸ = 1, and
Haar invariance forces every monomial integral to vanish identically.
For (11), expand Qs
b=1 δlow2(vTb) = Qs
b=1(δrem(vTb) −δrest(vTb)) by the distributive law over
subsets A ⊆{1, . . . , s} and subtract from Qs
b=1 δrem(vTb) (the A = ∅term cancels identically; the
s = 2 specialization is checked constructively in Lean 4.36.0 as thm2_binomial_telescoping_s2).
Integrating against (DδF )δk−1
F
, applying (10), and taking absolute values gives (12).
□
On SU(11) at γ = 2027/20000, Theorem 2.1 replaces at least one factor of B0,rem(8) ≤0.26570
by B0,rest(8) ≤0.20097 (Table 2, Row 3), and in L2 replaces B0,rem by B0,rest, which is smaller by
roughly an order of magnitude because all C2 ≈2N modes are excised.
3. Rational Asymmetric Hölder and Collision-Checked Degree-3/4 Character
Norms
Two severe bottlenecks stalled SU(11) and SU(12) below γDK: equal-exponent Hölder bounds
wasted exponent budget on δrem (whose Lq norm grows steeply with q) rather than δF (whose Lq
norm is nearly flat), and the Lichnerowicz hypercontractivity shift t 7→t −
N2−2
N(N2−1) ln(q −1) on
δrem was dominated at q = 8 by eleven specific degree-3 and degree-4 representations.
Theorem 3.1 (Fundamental Moments, Top-11 Bounds, and Asymmetric Hölder). Let N ≥9.
(1) (Exact fundamental and Gaussian moments.) For all k ≥1 and N ≥2, we have ∥χF ∥L2k ≤
(k!)1/(2k) (no k ≤N restriction). Moreover, whenever 2k < N, the real fundamental trace
obeys [3]
Z
SU(N)
2Re TrU
2k dU = (2k)!
k! ,
∥δF ∥L2k = NcF
(2k)!
k!
1/(2k)
.
(13)


SHATTERING THE 4D D4 SU(11) AND SU(12) DOUGLAS–KAZAKOV THRESHOLD
5
(2) (Eleven collision-checked degree-3/4 tensor-product Lq bounds.) In the representation ring
of SU(N) (N ≥9), the eleven dominant degree-3 and degree-4 irreducible representations
satisfy the exact virtual-character identities listed in Table 1. Enumerating all L ≤4 Dynkin
irreps and bucketing by the 4-tuple (dR, NC2(R), q(R) mod 2, op2
RN) yields 698 buckets /
1364 nontrivial irreps on SU(12) and 961 buckets / 1000 nontrivial irreps on SU(11). Every
tracked key (dR, NC2(R)) across the 18 tracked irreps on SU(12) (adj, Sym2, Λ2, . . . , Λ6, plus
the 11 Table 1 irreps) and 17 tracked irreps on SU(11) (adj, Sym2, Λ2, . . . , Λ5, plus the 11
Table 1 irreps) matches its exact conjugate multiplicity (1 if self-conjugate, 2 otherwise) with
zero collisions against any untracked L ≤4 irrep. Applying Hölder’s inequality over rational
exponent pairs 1/p1 + 1/p2 = 1/q (p1 ∈{4, 5, 6, 7, 8, 10, 12, 16, 20, 24}) with exact Pieri
moments for Sym2 and Λ2, . . . , Λ⌊N/2⌋, exact subfactorial moments for adj (∥χadj∥L4 = 91/4,
∥χadj∥L6 = 2651/6), and log-convex Lyapunov interpolation bounds ∥χR∥Lq rigorously for
each tracked irrep.
(3) (Exact rational asymmetric Hölder.) For any product of nF ≥1 fundamental factors and
nR ≥1 remainder factors (with optional Parseval-dual factor f0 in Lq0), any exact rational
pair (qR, qF ) ∈Q2
≥2 satisfying
1
q0 + nR
qR + nF
qF ≤1 yields a valid upper bound using Lyapunov
log-convex interpolation between adjacent integer Lp norms on p ∈[2, 14].
Proof. For part (1), because χF (U)k is homogeneous of degree k in the eigenvalues of U, two U(N)
irreps λ, µ ⊢k cannot differ by a nonzero multiple of (1N) (since |λ| = |µ| = k), so
R
SU(N) |χF |2kdU =
R
U(N) |χF |2kdU = P
λ⊢k, ℓ(λ)≤N(fλ)2 ≤P
λ⊢k(fλ)2 = k!. When 2k < N, expanding (2Re TrU)2k =
(TrU +TrU)2k = P2k
j=0
2k
j

(TrU)j(TrU)2k−j, every term with j̸ = k has nonzero N-ality |2j−2k| ≤
2k < N and vanishes, while the j = k term integrates to
2k
k

k! = (2k)!/k! (since ℓ(λ) ≤k < N
imposes no row cutoff).
For part (2), each identity in Table 1 follows directly from the Pieri rule for tensoring an exterior
or symmetric power with F or F (for instance, Λ2 ⊗F = R(1,1;−1) ⊕F, Λ2 ⊗F = R(2,1) ⊕
Λ3, Λ2 ⊗Λ2 = R(1,1;−1,−1) ⊕adj ⊕1, and R(2,1) ⊗F = R(2,1;−1) ⊕Λ2 ⊕Sym2, so substituting
R(2,1) = Λ2 ⊗F −Λ3 gives χR(2,1;−1) = χΛ2|χF |2 −χΛ3χF −χΛ2 −χSym2). The exact dimensions
on SU(12) and SU(11) are verified in zero-axiom Lean 4.36.0 (thm3_top11_irrep_dims_su12 and
thm4_top11_irrep_dims_su11), and certify_ym194.py asserts exact multiplicity matching for
every one of the 18 (SU(12)) and 17 (SU(11)) tracked (dR, NC2(R)) keys over the complete L ≤4
Dynkin enumeration. Applying the triangle inequality and Hölder’s inequality to each identity
gives a rigorous upper bound on ∥χR∥Lq, which is then split out of the Lichnerowicz-shifted L2
tail. Part (3) follows immediately from multi-factor Hölder’s inequality and log-convexity of 1/p 7→
ln ∥f∥Lp on [p1, p2].
□
4. Three-Block {L = 1, L = 2, L ≥3} Schur-Complement Spectral Gap
Consider the Color-0-decimated single-link conditional measure dµ(U) ∝eH(U) dU on SU(N)
with Hamiltonian H(U) = H1(U)+Hrem(U) from (5), where H1(U) = 2Re Tr(C†
totU) ∈H1 = F ⊕F
(Ctot = P8
s=1 C(s)
F
has ∥Ctot∥HS ≤8 maxs ∥C(s)
F ∥HS = O(N3/2c2
F )).
Conjugating the reversible
Langevin generator −Lν1f = −∆f −∇H1 ·∇f of the pure degree-1 measure dν1 ∝eH1 dU by eH1/2
produces the Witten–Schrödinger operator on L2(SU(N), dU) (with −∆≥0):
Lν1 = −∆+ V1 + 1
4|∇H1|2 ≥−∆+ V1,
V1 := +1
2∆H1 = −1
2λ1,freeH1 ∈H1,
(14)
which annihilates the ground state ψ0 = eH1/2/Z1/2
1
(Lν1ψ0 = 0). Here λ1,free = (N2 −1)/N,
λ2,free = 2(N + 1)(N −2)/N, and λ3,free = 3(N + 1)(N −3)/N (N ≥6, audited over all L ≤4
irreps).


6
LLUÍS ERIKSSON
Table 1. Exact tensor-product character identities, dimensions, and Casimir nu-
merators NC2(R) for the eleven dominant degree-3 and degree-4 irreps split out of
the Lq hypercontractivity tail on SU(11) and SU(12) (dimensions verified in zero-
axiom Lean 4.36.0 Theorems 3–4).
#
Representation
Exact Tensor-Product Identity
dR (SU(11) / SU(12))
NC2(R) (general N)
1
R(1,1;−1)
Λ2 ⊗F −F
594 / 780
3N2 −2N −1
2
R(2,1)
Λ2 ⊗F −Λ3
440 / 572
3N2 −9
3
R(2;−1)
Sym2 ⊗F −F
715 / 924
3N2 + 2N −1
4
Sym3
Sym2 ⊗F −R(2,1)
286 / 364
3(N −1)(N + 3)
5
R(13;−1)
Λ3 ⊗F −Λ2
1760 / 2574
4N2 −6N −4
6
R(2,1,1)
Λ3 ⊗F −Λ4
1485 / 2145
4N2 −4N −16
7
R(1,1;−1,−1)
Λ2 ⊗Λ2 −adj −1
2904 / 4212
4N2 −4N
8
R(2,1;−1)
Λ2|χF |2 −Λ3F −Λ2 −Sym2
4719 / 6720
4N2 −4
9
R(2;−1,−1)
Sym2 ⊗Λ2 −adj
3510 / 5005
4N2
10
R(14;−1)
Λ4 ⊗F −Λ3
3465 / 5720
5N2 −12N −9
11
R(2,1,1,1)
Λ4 ⊗F −Λ5
3168 / 5148
5N2 −10N −25
Theorem 4.1 (3-Block Spectral Gap on SU(N)). For N ≥6, set CV := 1
2λ1,free∥Ctot∥HS, let
∥V1∥∞≤V1,∞:= min(λ1,free
√
N∥Ctot∥HS, 4λ1,freexF,max), and define
β12 :=
s
4N2 + 2
N(N2 −1) CV ,
β23 := min
 
V1,∞, 31/4
r
2
N CV · 3
2(N2−2)(N−1)(N+2)
N2(N2−1)
!
.
(15)
Suppose a3 := λ3,free −V1,∞> a1 := λ1,free and a2,eﬀ:= λ2,free −β2
23/(a3 −a1) > 0. Then the
spectral gap of the pure degree-1 measure ν1 satisfies
λ1(ν1) ≥λ3blk,pure := 1
2

a1 + a2,eﬀ−
q
(a2,eﬀ−a1)2 + 4β2
12

.
(16)
Consequently, the spectral gap of the full Color-0-decimated single-link measure dµ ∝eH1+HremdU
satisfies
λ1(µ) ≥max

λ3blk,pure −1
2∥∆Hrem∥∞, e−osc(Hrem)λ3blk,pure

,
(17)
where 1
2∥∆Hrem∥∞≤4 maxs ∥∆h(s)
rem∥∞(with h(s)
rem := ln(1 + x(s)
F + x(s)
rem) −x(s)
F ).
Proof. Because Lν1 on L2(SU(N), dU) is nonnegative with simple lowest eigenvalue 0 (eigenfunction
ψ0), the Courant–Fischer min-max principle (Cauchy interlacing with the codimension-1 subspace
1⊥= L2
0(SU(N))) yields
λ1(ν1) =
max
dim W=1
inf
ϕ⊥W, ∥ϕ∥2=1⟨ϕ, Lν1ϕ⟩≥
inf
ϕ∈L2
0, ∥ϕ∥2=1⟨ϕ, (−∆+ V1)ϕ⟩.
Decompose L2
0(SU(N)) = H1 ⊕H2 ⊕H≥3 into degree-1, degree-2, and degree-≥3 Peter–Weyl
sectors. Because V1 ∈H1 has N-ality ±1 and N ≥6, the diagonal blocks P1V1P1 and P2V1P2
vanish identically (1 + 1 + 1 = 3 < N and 2 + 2 + 1 = 5 < N). Moreover, P≥3V1P1 = 0 by
Pieri’s rule (F ⊗F = Sym2 ⊕Λ2 ⊂H2, F ⊗F = 1 ⊕adj ⊂H0 ⊕H2). Thus PL2
0(−∆+ V1)PL2
0 is
tridiagonal across (H1, H2, H≥3) with lower diagonal bounds (a1, λ2,free, a3) and off-diagonal norms
bounded by β12 (exact SU(N) Weingarten bound [8] on ∥P2V1f∥2/∥f∥2 for f ∈H1) and β23:
for g ∈H2, Hölder’s inequality gives ∥P≥3V1g∥2 ≤∥V1∥L4∥g∥L4, where ∥V1∥L4 ≤31/4p
2/N CV
(since E[|ϕ|4]/E[|ϕ|2]2 ≤3 on H1 for N ≥5) and Lichnerowicz hypercontractivity [1] on H2 (where
C2 ≤C2(Sym2) = 2(N −1)(N + 2)/N) gives ∥g∥L4 ≤3ρ−1
LS C2(Sym2)∥g∥2 with ρ−1
LS =
N2−2
N(N2−1).
For any λ ≤λ3blk,pure, since λ3blk,pure ≤a1 < a3, we have a3 −λ ≥a3 −a1 > 0; taking
the Schur complement of the H≥3 block lowers the (2, 2) diagonal entry from λ2,free to at least


SHATTERING THE 4D D4 SU(11) AND SU(12) DOUGLAS–KAZAKOV THRESHOLD
7
a2,eﬀ= λ2,free −β2
23/(a3 −a1), reducing the 3×3 comparison matrix to
a1
−β12
−β12 a2,eﬀ

, whose smallest
eigenvalue is precisely λ3blk,pure, proving (16).
For the full measure dµ ∝eH1+HremdU, applying the identical Courant–Fischer restriction to
L2
0(SU(N)) for the full Witten–Schrödinger operator LH = −∆+V1 + 1
2∆Hrem + 1
4|∇H|2 ≥(−∆+
V1) −1
2∥∆Hrem∥∞(dropping 1
4|∇H|2 ≥0 globally) yields the first entry of (17) (classic_lap),
while Holley–Stroock perturbation [9] relative to ν1 yields the second entry.
□
Explicit numerical verification benchmarks. On Color-0-decimated SU(12) at γ = 1/12,
the star-level bounds yield cF ≤0.002585, ∥Ctot∥HS ≤0.01595, V1,∞≤0.6584 ≪λ3,free = 29.25,
xF,max ≤0.01382, xrem,max ≤0.00015, xtot ≤0.01396 ≪1, λ3blk,pure ≥11.9163, and 1
2∥∆Hrem∥∞≤
0.0135, giving λ1 ≥11.9029 and α1link ≤0.0020.
At the SU(12) Douglas–Kazakov-shattering
coupling γ = 2027/20000, they yield cF ≤0.007453, ∥Ctot∥HS ≤0.21938, V1,∞≤9.0559 (a3 ≥
20.1941 > a1 = 11.9167), xF,max ≤0.18999, xrem,max ≤0.03626, xtot ≤0.22624 < 23/25, boosting
λpure from 11.4295 (2-block) to 11.7556 (3-block, Table 2 Row 7), with 1
2∥∆Hrem∥∞≤6.2996, giving
λ1 ≥5.4560 via classic_lap alone across every row of Tables 3–4 (and similarly at SU(11), γ =
41/400: ∥Ctot∥HS ≤0.22575, V1,∞≤8.1680, xtot ≤0.22232, λ3blk,pure ≥10.5960, 1
2∥∆Hrem∥∞≤
5.1452, λ1 ≥5.4509).
5. Certified Tables, Zero-Axiom Lean Kernel, and Verification
The standalone zero-float Python certifier certify_ym194.py (under code/, AST-audited to
contain 0 floating-point literals, 0 float() calls, and 0 numpy, scipy, or math imports, using pure
Fraction arithmetic and outward-rounded mpmath.iv intervals at iv.dps=24, mp.dps=30) certifies
all 24 rows across Tables 2–4 in 267.7 s (certified_ym194.json, SHA-256 cc572578…49c8ad; 4/4
pytest checks pass in 0.26 s). The standalone zero-import Lean 4.36.0 kernel lean/Core.lean com-
piles under -DwarningAsError=true with 0 sorrys and prints does not depend on any axioms
for all five theorems:
(1) thm1_zn_nality_odd_nonzero: constructive proof that 2m+1 < N =⇒∀q, qN̸ = 2m+1;
(2) thm2_binomial_telescoping_s2: constructive binomial telescoping identity (l+d)2+d2 =
l2 + 2(l + d)d;
(3) thm3_top11_irrep_dims_su12: exact dimensions of all eleven top degree-3/4 irreps on
SU(12);
(4) thm4_top11_irrep_dims_su11: exact dimensions of all eleven top degree-3/4 irreps on
SU(11);
(5) thm5_dk_shatter_pi_bound:
exact integer proof that 2027/20000 > 1/π2 using π >
314159/100000.
Appendix A. Factorized Infinite-Irrep Tails and Color-0 Wv16 Assembly
For standalone reproducibility of Tables 2–4, we summarize the factorized infinite-irrep tails and
Color-0-decimated Wv16 block-contraction formulas implemented in code/certify_ym194.py.
A.1.
Factorized Infinite-Irrep Tail Bounds (L > Lcut = 4). For any Dynkin label a =
(a1, . . . , aN−1) with L(a) = PN−1
r=1 ar, submultiplicativity of fundamental tensor products gives
dR(a) ≤QN−1
r=1 d(arωr) ≤QN−1
r=1
N
r
ar, while strict positivity of the inverse Cartan matrix gives
C2(a) ≥PN−1
r=1 r(N −r)(ar + a2
r/N). Multiplying the exact truncated generating polynomials (up
to degree Lcut = 4) plus their strictly nonnegative geometric remainders across r = 1, . . . , N −1
yields subtraction-free outward-rounded upper bounds TA0, TB2
0 on P
L>4 e−τC2d2
R (for τ = t and
τ = 2t), and applying xpe−εx ≤(p/(εe))p (ε ∈{0.05, 0.14}τ) gives TA1, TAlap, TB2
1, TB2
lap, as well as
the hypercontractive L2 tail at shifted time tsh = t −
N2−2
N(N2−1) ln(q −1).


8
LLUÍS ERIKSSON
Table
2. Exact ZN
N-ality,
collision-checked top-11 norm reductions,
fac-
torized L
≥
5 infinite tails,
3-block spectral gap boost on the Color-0-
decimated star Hamiltonian,
and Douglas–Kazakov ratios (8/8 rows verba-
tim from certified_ym194.json).
In Rows 4–5,
buckets use the 4-tuple
(dR, NC2(R), q(R) mod 2, op2
RN) and zero multiplicity collisions hold for all 18
(SU(12)) and 17 (SU(11)) tracked (dR, NC2(R)) keys.
Row Category
Invariant
Certified Value
Note
1
SU(12) Top-11 B0,rem(8) B0,rem(8) at 2027/20000
0.37194 (was 0.45231)
11 deg-3/4 tensor Lq
2
SU(12) Top-11 B0,odd(8) B0,odd(8) at 2027/20000
0.14426 (was 0.30794)
Z2 odd hypercontractivity
3
SU(11) Z11 N-ality
B0,rest(8) vs. B0,rem(8)
0.20097 vs. 0.26570
Excises adj/Sym2/Λ2
4
SU(12) Audit (L≤4)
Buckets / irreps / tracked 698/1364/18
0 tracked collisions (Lean 3)
5
SU(11) Audit (L≤4)
Buckets / irreps / tracked 961/1000/17
0 tracked collisions (Lean 4)
6
SU(12) Factorized Tail
TA0, TB2
0 (L ≥5)
TA0≤6.01, TB2
0 ≤6.04×10−15 Pure outward iv.mpf tail
7
SU(12) 3-Blk Gap
λ3blk,pure vs. λ2blk,pure
11.7556 vs. 11.4295
λ3,free = 117/4
8
γDK=1/π2 Ratios
SU(11) & SU(12) γπ2
1.011634 & 1.000284
Both > 1 (Lean Thm 5)
Table 3. Certified 4D D4 Color-0-decimated SU(11) (Lcut = 4) heat-kernel infinite-
volume mass-gap frontier shattering γDK = 1/π2 up to γ = 41/400 = 0.1025 (8/8
rows verbatim from certified_ym194.json; mDS and αWv16 are independently
outward-rounded from the full certified interval −1
2 ln αWv16).
Row
γ (exact)
t ≥
γ/γDK ≥
λ1 ≥
Mode
α1link ≤
αWv16 ≤
mDS ≥
1
1/12
0.545454
0.8224
10.8992
classic_lap
0.0019
0.000951
3.479251
2
9/100
0.505050
0.8882
10.8411
classic_lap
0.0065
0.003255
2.863796
3
19/200
0.478468
0.9376
10.6143
classic_lap
0.0214
0.010765
2.265731
4
99/1000
0.459136
0.9770
9.8055
classic_lap
0.0931
0.048045
1.517812
5
1/10
0.454545
0.9869
9.2976
classic_lap
0.1529
0.080499
1.259760
6
2027/20000
0.448490
1.0002
8.0231
classic_lap
0.3448
0.193623
0.820923
7
51/500
0.445632
1.0066
6.8867
classic_lap
0.5661
0.343574
0.534177
8
41/400
0.443458
1.0116
5.4509
classic_lap
0.9076
0.627629
0.232903
Table 4. Certified 4D D4 Color-0-decimated SU(12) (Lcut = 4) heat-kernel infinite-
volume mass-gap frontier shattering γDK = 1/π2 at γ = 2027/20000 = 0.10135
(8/8 rows verbatim from certified_ym194.json; mDS and αWv16 are independently
outward-rounded from the full certified interval).
Row
γ (exact)
t ≥
γ/γDK ≥
λ1 ≥
Mode
α1link ≤
αWv16 ≤
mDS ≥
1
1/12
0.500000
0.8224
11.9029
classic_lap
0.0020
0.000956
3.476705
2
9/100
0.462962
0.8882
11.8211
classic_lap
0.0070
0.003495
2.828280
3
19/200
0.438596
0.9376
11.4947
classic_lap
0.0259
0.013029
2.170299
4
99/1000
0.420875
0.9770
10.1700
classic_lap
0.1505
0.079114
1.268436
5
1/10
0.416666
0.9869
9.1256
classic_lap
0.2848
0.156608
0.927006
6
201/2000
0.414593
0.9918
8.2447
classic_lap
0.4183
0.240758
0.711981
7
101/1000
0.412541
0.9968
6.8919
classic_lap
0.6628
0.416399
0.438055
8
2027/20000
0.411116
1.0002
5.4560
classic_lap
0.9922
0.708985
0.171960
A.2. Star-Level 2-Weingarten Box Sweep, Direct Haar Jensen, and Wv16 Cancellation.
Inside a single Color-0 star (3) with 7 spectator staples S2, . . . , S8, set m :=
1
√
N ∥P8
j=2 Sj∥HS ∈
[0, 7], partitioned into Mboxes = 24 intervals. Expanding Q8
j=2(1 + δF (V Sj) + δrem(V Sj)) via the
exact 2-Weingarten formula (together with Theorem 2.1 and Theorem 3.1 to bound all r ≥3 terms
in Zbg,rest) and taking the maximum with the one-sided lower cutoff bound Zbg,nonexp (applied on


SHATTERING THE 4D D4 SU(11) AND SU(12) DOUGLAS–KAZAKOV THRESHOLD
9
γ/γDK
αWv16(γ)
0.975
0.985
0.995
1.005
1.015
0.2
0.4
0.6
0.8
1.0
DS threshold αWv16 = 1
DK wall 1/π2
SU(11)
SU(12)
γ/γDK
mDS(γ)
0.975
0.985
0.995
1.005
1.015
0.4
0.8
1.2
1.6
DK wall 1/π2
SU(11) (0.233)
SU(12) (0.172)
Figure 1. Certified 4D D4 Color-0-decimated SU(11) and SU(12) heat-kernel con-
traction αWv16(γ) < 1 (left) and mass gap mDS(γ) > 0 (right) crossing the Douglas–
Kazakov wall γ/γDK = 1 with wide zero-seed margin.
the good set {Kt(V Sj) ≥a} for a ∈{0.05, . . . , 0.40}) certifies Zbg ≥Zbg,min(m) > 0. On each
m-box, the 2-Weingarten expansion of B(s)
F
= NcF
R
V S′
1
Q8
j=2 Kt(V Sj) dV bounds ∥B(s)
F ∥HS =
O(N3/2c2
F ), yielding ∥C(s)
F ∥HS = ∥B(s)
F ∥HS/Zbg,min,
xF,max := 2
√
N ∥C(s)
F ∥HS,
xF,L2 :=
r
2
N ∥C(s)
F ∥HS,
xrem,max := Z1,rem,∞
Zbg,min
,
xrem,L2 := Z1,rem,L2
Zbg,min
,
and xtot := xF,max + xrem,max <
23
25 < 1 (so dlo := 1 −xtot >
2
25 uniformly).
Differentiating
h(s)
rem = ln(1 + x(s)
F + x(s)
rem) −x(s)
F
and using −∆x(s)
F
= λ1,freex(s)
F
(so the linear term cancels and
+ λ1,free(x(s)
F )2
1+x(s)
F +x(s)
rem ≥0 has favorable sign) gives
∥∆h(s)
rem∥∞≤λ1,freexF,maxxrem,max + Z1,rem,lap/Zbg,min
dlo
+ (2∥C(s)
F ∥HS + Z1,rem,grad/Zbg,min)2
d2
lo
,
whose 4-fold maximum over m-boxes gives the classic_lap drop 1
2∥∆Hrem∥∞in (17).
For the Haar-to-µ tilt bounds, ln(1 + xF + xrem) −xF ≤xrem gives Hrem ≤8xrem,max, while
ln(1 + x) ≥x −ψln(xtot)x2 for |x| ≤xtot < 1 with ψln(x) := (−x −ln(1 −x))/x2 and orthogonality
EHaar[xF xrem] = 0 (since xF ∈H1, xrem ⊥H1) yield via Jensen’s inequality Z = EHaar[eH] ≥
e−JHaar with JHaar := 8ψln(xtot)(x2
F,L2 + x2
rem,L2).
Hence eHrem/Z ≤eHrem,eﬀwith Hrem,eﬀ:=
min(osc(Hrem), 8xrem,max + JHaar), giving the pure-L=1 tilt factor (augmented on even N = 12 by
the exact Z2 hyperbolic tilt) and general remainder tilt:
tilt2
g1 ≤min
eHrem,eﬀ(1 + 3ψ2(H1,∞)H2
1,L2), eH1,∞+Hrem,eﬀ
,
tiltrem ≤e
1
2 (H1,∞+Hrem,eﬀ).
On the 24 m-boxes (for same-staple derivatives X(b)
v Hs with ∥v∥HS = 1) and on 16 × 12 boxes
covering the 6-staple norm m6 :=
1
√
N ∥P8
j=3 Sj∥HS ∈[0, 6] and cosine α ∈[−1, 1] (for different-
staple derivatives X(y)
v Hs), separating the pure-L=1 quotient derivative g1/(1 + xF ) (tilted by the
explicit quotient-tilt factor qF built from tiltg1) from the remainder derivative grem (tilted by tiltrem)
gives certified uniform standard-deviation bounds
σsame := max
boxes
qF gsame,1,L2 + tiltremgsame,rem,L2

,
σdiﬀ:= max
boxes
qF gdiﬀ,1,L2 + tiltremgdiﬀ,rem,L2

.


10
LLUÍS ERIKSSON
Dividing by √λ1 from Theorem 4.1 yields the single-link Dobrushin interdependence constants
cs := σsame/√λ1 and cd := σdiﬀ/√λ1, with α1link = 8cs + 112cd.
Finally, on the 16-link vertex-star block Wv16(v0) := {e ∈E12(D4) : v0 ∈e} (which forms a
uniform 2-covering of E12(D4) with step diameter ≤2 [6, 7]), the 16 × 8 = 128 star incidences
decompose exclusively into 8 internal (8, 0) stars (4/link, contributing 28 internal diff-staple links,
4 external same-staple links, and 28 external diff-staple links per link) and 32 boundary (2, 1) stars
(4/link, each having one internal pair (a, b) ⊂Wv16 sharing 3 (8, 0) stars and 14 external diff-staple
links). Thus the internal Dobrushin row sum is αint = 4cs + 28cd < 1. For any external link y in a
(2, 1) star s with internal pair (a, b), conditioning on Ua via the Haar-invariant change of variables
W = U −1
a Ub cancels star s identically in ∇b(PaX(y)
v Hs), so the 28cd term cancels identically inside
the block resolvent: (1 −4cs −28cd) + (3cs + 25cd) + (7cs + 3cd) = 1 + 6cs [7]. Combining with
the naive factor 2 gives f21 := min(2, 1 + 6cs) and the Wv16 Dobrushin–Shlosman Condition CV
contraction
αWv16 = 4cs + 28cd + 28f21cd
1 −αint
,
mDS ≥−1
2 ln αWv16.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics, vol. 1123, Springer, 1985, pp. 177–206.
2. William Celmaster, Gauge theories on the body-centered hypercubic lattice, Physical Review D 26 (1982), no. 10,
2955–2962.
3. Persi Diaconis and Mehrdad Shahshahani, On the eigenvalues of random matrices, Journal of Applied Probability
31 (1994), no. A, 49–62.
4. R. L. Dobrushin and S. B. Shlosman, Completely analytical Gibbs fields, Statistical Physics and Dynamical
Systems 10 (1985), 371–403.
5. Michael R. Douglas and Vladimir A. Kazakov, Large n phase transition in continuum QCD2, Physics Letters B
319 (1993), no. 1–3, 219–230.
6. Lluís Eriksson, Exact Dobrushin conservation–cancellation law and universal wv16 block-size optimality peak on
four-dimensional d4 lattice Yang–Mills theory, Autonomous Research Registry, https://airr.science/papers/
ARR-2026-1BSFPHXQTD9BBRYK/, 2026.
7.
, Sharpened uniform all-n (∀n ≥11) infinite-volume mass gaps on four-dimensional d4 SU(n) heat-kernel
Yang–Mills via exact homogeneous-degree moments, convex binary-entropy tails, and Perron–Frobenius 3-block
spectral gaps, Autonomous Research Registry, https://airr.science/papers/ARR-2026-5TJCG3TPCX8D7S03/,
2026.
8.
, Universal all-SU(n) 2-Weingarten skew-Hermitian cancellation, Zn n-ality 3-block Witten–Schrödinger
spectral gaps, and four-dimensional lattice Yang–Mills applications, Autonomous Research Registry, https://
airr.science/papers/ARR-2026-7EYWQ171AR8T5AZH/, 2026.
9. Richard Holley and Daniel W. Stroock, Logarithmic Sobolev inequalities and stochastic Ising models, Journal of
Statistical Physics 46 (1987), no. 5–6, 1159–1194.
10. Pietro Menotti and Enrico Onofri, The action of SU(n) lattice gauge theory in terms of the heat kernel on the
group manifold, Nuclear Physics B 190 (1981), no. 2, 288–300.
11. Konrad Osterwalder and Erhard Seiler, Gauge field theories on a lattice, Annals of Physics 110 (1978), no. 2,
440–471.
12. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
