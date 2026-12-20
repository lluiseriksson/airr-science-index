# Phase Structure, Fractional Layer Cake Bounds, Large-p Asymptotics, and Single-Function Obstructions for the Audenaert-Kittaneh Commutator Inequality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1HGHFC54PE8DSS5A/](https://airr.science/papers/ARR-2026-1HGHFC54PE8DSS5A/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1HGHFC54PE8DSS5A/ARR-2026-1HGHFC54PE8DSS5A-v1.pdf](https://airr.science/papers/ARR-2026-1HGHFC54PE8DSS5A/ARR-2026-1HGHFC54PE8DSS5A-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1HGHFC54PE8DSS5A` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Operator Theory, Quantum Information, Mathematical Analysis
- **Keywords:** Audenaert-Kittaneh conjecture, small incremental mixing, trace-norm commutator inequality, operator layer cake theorem, Tsallis entropy, operator-monotone functions, asymptotic phase structure, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.75/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261hghfc54pe8dss5a.v1](https://n2t.net/ark:/77985/a1arr20261hghfc54pe8dss5a.v1)

## How to Cite

> Lluis Eriksson (2026). Phase Structure, Fractional Layer Cake Bounds, Large-p Asymptotics, and Single-Function Obstructions for the Audenaert-Kittaneh Commutator Inequality. AIRR.SCIENCE, ARR-2026-1HGHFC54PE8DSS5A (v1). https://airr.science/papers/ARR-2026-1HGHFC54PE8DSS5A/

```bibtex
@article{arr_2026_1hghfc54pe8dss5a,
  author  = {Lluis Eriksson},
  title   = {{Phase Structure, Fractional Layer Cake Bounds, Large-p Asymptotics, and Single-Function Obstructions for the Audenaert-Kittaneh Commutator Inequality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1HGHFC54PE8DSS5A (v1)},
  url     = {https://airr.science/papers/ARR-2026-1HGHFC54PE8DSS5A/},
}
```

## Abstract

Let A, B be positive trace-class operators on a separable Hilbert space H with a = Tr A > 0 and b = Tr B > 0. In their 2012 problem list (published 2017), Audenaert and Kittaneh generalized Bravyi's small incremental mixing (SIM) inequality by asking for which functions f with antiderivative F(x) = int_0^x f(y) dy there exists a dimension-independent constant c(f) < infty such that ||[B, f(A+B)]||_1 <= c(f) |F(a+b) - F(a) - F(b)|, verifying c = 1 for f(x) = x and f(x) = x^2 and reporting numerical support for c = 1 for f(x) = log x and f_p(x) = x^p (0 < p <= 1). Following Van Acoleyen-Marien-Verstraete (2013) and Audenaert (2014) on finiteness at p = 0, and Stottmeister's September 2026 proof of c*(0) = 1 via the Cheng-Liu operator layer cake theorem, we establish the global finiteness and asymptotic phase structure of the optimal dimension-independent constant c*(p) across all integrable power exponents p > -1 and prove single-function blowup obstructions for operator-monotone and concave nondecreasing functions. First, we prove a Fractional Operator Layer Cake Identity (A+B)^p - B^p = (sin(pi p)/pi) int_0^infty (A - s B)_+^p / (s^p (1+s)) ds for all A, B in S_1(H)_+ and p in (0, 1), deriving unconditionally 1 <= c*(p) <= sin(pi p)/(pi p (1-p)) <= 4/pi (with limits 1 at 0+ and 1-), dimension-free small incremental mixing for Tsallis entropies S_q across q in (1, 2] with spectral semi-diameter Delta(H), and an exact convex-curve variational bound J_p^0[mu] <= 1 (attained pointwise by mu_*(tau) = (1 - tau + sqrt(1 + tau^2))/2) sharpening the rank-one commutator bound to ||[B, (A+B)^p]||_1 <= a b^p in any dimension. Second, we show that the natural extrapolation c*(p) = 1 fails on (1, 2) (with closed-form witness Q(3/2) = 5(9+4 sqrt(2)) sqrt(2 - sqrt(2))/56 ~ 1.001596 > 1) and on (p_c, infty), where p_c ~ 2.283732818340773866 is the unique crossing of unity on (2, 5/2] for the symmetric rank-one d = 2 slice a = b = 1/2 (globally certified via 65-digit interval unimodality and envelope bounds, locating inf{p > 2: c*(p) > 1} in [2, p_c], while a -> 0+ rays cross at p = 5/2), and at p = 3 we prove 1.009958 ~ c*_sym(3) <= c*(3) <= 8/7 with rational witness t = 9/16 (squared ratio 204687/200704 > 1). Third, via dominant-eigenvalue splitting we prove the exact all-dimension large-p law lim_{p->infty} c*_d(p)/sqrt(p) = lim_{p->infty} c*(p)/sqrt(p) = 1/sqrt(2e) with an explicit non-asymptotic bound for p >= 16. Finally, for all -1 < p < 0 we prove k^{|p|} dimensional blowup in d = 2k (while d = 2 satisfies c*_2(-1/2) = (1+sqrt(2))/2 and c*_2(p) <= 8(p+1)/(1-2^p) on (-1/2, 0)), establish an oscillation blowup criterion, and prove single-function d = 2 blowup c*_2(x/(1+x)) = +infty and c*_2(min(x, 1)) = +infty. Exact integer and polynomial algebraic cores are checked in pure-Init Lean 4.36.0 (30 theorems, 0 sorry, 0 warnings) alongside 65-digit interval certificates (AST=(0,0,0), 44/44 pytest -W error) at https://github.com/lluiseriksson/audenaert-kittaneh-commutator-phase (tag v1.2.1).

## Full Text

AIRR.SCIENCE · ARR-2026-1HGHFC54PE8DSS5A v1 [Operator Theory] 13 Dec 2026

Phase Structure, Fractional Layer Cake Bounds,
Large-p Asymptotics, and Single-Function
Obstructions for the Audenaert–Kittaneh
Commutator Inequality
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 13, 2026
Abstract
Let A, B be positive trace-class operators on a separable Hilbert space H with a =
Tr A > 0 and b = Tr B > 0. In their 2012 problem list (published 2017), Audenaert and
Kittaneh generalized Bravyi’s small incremental
mixing (SIM) inequality by asking for which
Rx
functions f with antiderivative F (x) = 0 f (y) dy there exists a dimension-independent
constant c(f ) < ∞ such that
∥[B, f (A + B)]∥1 ≤ c(f ) F (a + b) − F (a) − F (b) ,
verifying c = 1 for f (x) = x and f (x) = x2 and reporting numerical support for c = 1
for f (x) = log x and fp (x) = xp (0 < p ≤ 1). Following Van Acoleyen–Mariën–Verstraete
(2013) and Audenaert (2014) on finiteness at p = 0, and Stottmeister’s September 2026
proof of c∗ (0) = 1 via the Cheng–Liu operator layer cake theorem, we establish the global
finiteness and asymptotic phase structure of the optimal dimension-independent constant
c∗ (p) across all integrable power exponents p > −1 and prove single-function blowup
obstructions for operator-monotone and concave increasing functions.
First, extending the logarithmic operator layer-cake representations of Frenkel and
Cheng–Liu, we prove an exact Fractional Operator Layer Cake Identity: for all A, B ∈
S1 (H)+ and p ∈ (0, 1),
Z
p
sin(πp) ∞ (A − sB)+
ds.
(A + B)p − B p =
π
sp (1 + s)
0
Using this representation together with an alternating-series Leibniz comparison and
truncated Euler product estimates, we prove unconditionally in every dimension (and
separable Hilbert spaces) that c∗ (p) is finite for all p > 0 and satisfies
1 ≤ c∗ (p) ≤

sin(πp)
4
≤ ≈ 1.2732
πp(1 − p)
π

(0 < p < 1),

with limp→0+ c∗ (p) = limp→1− c∗ (p) = 1. As a direct physical consequence, binary quantum
ensembles satisfy dimension-free small incremental mixing for Tsallis entropies Sq (ρ) =
(1 − Tr ρq )/(q − 1) across all q = p + 1 ∈ (1, 2]. Moreover, we prove √
an exact convex-curve
2
variational bound Jp0 [µ] ≤ 1 (attained pointwise by µ∗ (τ ) = 1−τ +2 1+τ ), which for any
rank-one A = a|ψ⟩⟨ψ| and arbitrary B ∈ S1 (H)+ in any dimension sharpens the elementary
commutator bound a(a + b)p to ∥[B, (A + B)p ]∥1 ≤ abp .
Second, we show that the natural extrapolation c∗ (p) = 1 fails on (1, 2) (via an
1
exact leading term ( p+1
− 2−p )ap > 0 and the explicit 2 × 2 real rank-one witness at
√ √ √
2− 2
p = 3/2 giving Q(3/2) = 5(9+4 2)
≈ 1.001596 > 1) and on (pc , ∞), where pc ≈
56

1


2.283732818340773866 is the unique crossing of unity on (2, 5/2] for the symmetric rank-one
d = 2 slice a = b = 1/2 (certified globally via 65-digit interval unimodality and envelope
bounds, establishing maxt∈(0,1) Rp (1/2, t) < 1 for all p ∈ (2, pc ) and locating inf{p > 2 :
c∗ (p) > 1} ∈ [2, pc ], while the a → 0+ rays cross at the rational threshold p√= 5/2). At
√

√

p = 3 we obtain the closed-form symmetric lower bound c∗sym (3) = (21+ 57)11214 57−90 ≈
1.009958 > 1 (with rational witness t = 9/16 giving squared ratio 204687/200704 > 1) and
the universal upper bound c∗ (3) ≤ 8/7 ≈ 1.1429.
Third, by a dominant-eigenvalue splitting argument valid in every dimension, we prove
the exact large-p asymptotic law
1
c∗ (p)
√ = √ ≈ 0.42888194.
p→∞
p
2e
lim

Finally, for all −1 < p < 0 we prove dimensional blowup c∗2k (p) ≥ k |p| c∗2 (p) → ∞ (so
p = 0, von Neumann entropy, is the exact critical finiteness
√ boundary, even though
d = 2 remains finite down to p = −1/2 with c∗2 (−1/2) = (1 + 2)/2), establish a general
oscillation blowup criterion, and prove that even single bounded operator-monotone and
concave increasing functions fail the Audenaert–Kittaneh inequality already in d = 2:
c∗2 (x/(1 + x)) = +∞ and c∗2 (min(x, 1)) = +∞ (and under trace normalization Tr(A + B) =
1, the rescaled families x/(x + λ) and min(x, s) diverge as λ, s → 0+ ). Exact integer
and polynomial algebraic cores are checked in pure-Init Lean 4.36.0 (zero sorry, zero
warnings) alongside 65-digit interval certificates and a companion MIT repository at
https://github.com/lluiseriksson/audenaert-kittaneh-commutator-phase.

1

Introduction and Main Results

In quantum information theory, Bravyi [3] formulated the small incremental mixing (SIM)
conjecture to bound the maximum instantaneous rate at which the von Neumann entropy of a
binary ensemble E = {(a, ρ1 ), (b, ρ2 )} can change under unitary evolution B(t) = b eitH ρ2 e−itH .
Through the work of Van Acoleyen, Mariën, and Verstraete [11], Audenaert [1], and Mariën,
Audenaert, Van Acoleyen, and Verstraete [8], the sharp SIM problem was reduced to the
dimension-independent trace-norm commutator inequality
[B, log(A + B)] 1 ≤ c (a + b) log(a + b) − a log a − b log b ,

(1)


for positive trace-class operators A, B ≥ 0 with a = Tr A and b = Tr B. Very recently,
Stottmeister [10] proved (1) with the optimal constant c = 1 on arbitrary separable Hilbert
spaces by combining Frenkel’s integral formula [6] and the Cheng–Liu operator layer cake theorem [4, 5], and explicitly highlighted the general Audenaert–Kittaneh commutator conjectures
and entropy mixing rates beyond von Neumann entropy [12] as principal open directions.
In their influential collection of open problems [2, Section 6, Conjecture 7], Audenaert
and Kittaneh observedR that the right-hand side of (1) equals F (a + b) − F (a) − F (b) for the
antiderivative F (x) = 0x log y dy = x log x − x, and posed the following general conjecture.
Audenaert–Kittaneh Generalized Commutator Conjecture ([2, Sec. 6]).
Let A, B ≥ 0 be d×d positive semidefinite matrices with a = Tr A and b = Tr B. For
certain functions
f : (0, ∞) → R (of a class to be determined), with antiderivative
R
F (x) = 0x f (y) dy, there exists a constant c = c(f ), independent of d, such that
[B, f (A + B)] 1 ≤ c F (a + b) − F (a) − F (b) .

(2)

Audenaert and Kittaneh verified c = 1 for f (x) = x (using ∥[B, A]∥1 ≤ ab) and f (x) = x2
(using [B, (A + B)2 ] = [B, A2 ] + [B 2 , A] and Tr(X 2 ) ≤ (Tr X)2 ), and reported numerical
evidence that c = 1 is optimal for f (x) = log x and fp (x) = xp with 0 < p ≤ 1. However,
two fundamental questions remained completely open even after Stottmeister’s resolution of
f (x) = log x:
2


(i) What is the exact behavior of the optimal dimension-independent constant
c∗ (p) := sup

sup

[B, fp (A + B)] 1

d≥1 A,B∈Md (C)+
Tr A,Tr B>0

Fp (Tr A + Tr B) − Fp (Tr A) − Fp (Tr B)

(3)

for the integrable power family fp (x) = xp (p > −1, p ̸= 0, with Fp (x) = xp+1 /(p + 1)
and f0 (x) = log x; when p < 0 we additionally require A + B > 0 so that (A + B)p is
defined).
(ii) Do natural positive-cone classes such as bounded operator-monotone (complete Bernstein)
functions or concave nondecreasing functions admit finite constants c(f ) (or uniform
constants under trace normalization) in (2)?
The purpose of this paper is to establish the global finiteness, refutation, and large-p
asymptotic structure of c∗ (p) across all p > −1 (summarized in Table 1) and to prove sharp
single-function blowup obstructions in d = 2 for both operator-monotone and concave increasing
classes.
Regime

Fixed d = 2 (c∗2 (p))

All d ≥ 1 (c∗ (p))

Structural mechanism

−1 < p < −1/2 +∞ √
+∞
Rank-1 2 × 2 blowup as t → 1−
p = −1/2
(1 + 2)/2 ≈ 1.2071
+∞
d = 2 boundary; k1/2 in d = 2k
8(p+1)
−1/2 < p < 0 Finite (≤ 1−2p )
+∞
Direct sum k|p| → ∞ (Thm. 1.5)
p = 0 (log x)
1
1 [11, 1, 10]
Finiteness boundary (von Neumann)
0<p<1
≤ Cp (= 1 on b ≤ 2λ1 λ2 )
1 ≤ c∗ (p) ≤ Cp ≤ π4
Fractional Layer Cake (Thms. 1.1, 1.2)
p=1
1
1 [2]
Exact submultiplicative bound
1
1<p<2
> 1 (c = 1 fails)
> 1, finite
Term ( p+1
− 2−p )ap > 0 (Thm. 1.3)
p=2
1
1 [2]
Exact quadratic expansion
2 < p < pc
Msym (p) < 1; rays < 1
Finite; threshold in [2, pc ]
Certified sub-unitary sym. slice
√
p ≥ pc
Msym (pc ) = 1; c∗2 (p) > 1 (p > pc ) > 1 (p > pc ), ∼ (2e)−1/2 p Crossing at pc ≈ 2.28373; Thm. 1.4

Table 1: Phase structure of the Audenaert–Kittaneh constant c∗ (p) for fp (x) = xp (p > −1,
p ̸= 0) and f0 (x) = log x.

1.1

Summary of Main Theorems

Let S1 (H)+ denote the cone of positive trace-class operators on a separable Hilbert space
H (with S1 (Cd )+ = Md (C)+ ). For A, B ∈ S1 (H)+ , we write a = Tr A, b = Tr B, and
Tp (a, b) := ((a + b)p+1 − ap+1 − bp+1 )/(p + 1) for p > −1, p ̸= 0, and T0 (a, b) := (a + b) log(a +
b) − a log a − b log b.
Theorem 1.1 (Fractional Operator Layer Cake Identity). For every p ∈ (0, 1) and all positive
trace-class operators A, B ∈ S1 (H)+ , the following Bochner-convergent operator identity holds
in operator norm B(H) (and in S1 (H) whenever Ap ∈ S1 (H), in particular in every finite
dimension):
Z
p
sin(πp) ∞ (A − sB)+
p
p
(A + B) − B =
ds,
(4)
π
sp (1 + s)
0
where X+ denotes the positive spectral part of a self-adjoint operator X. Consequently, the
commutator identity
B, (A + B)


p

sin(πp)
=
π

B, (A − sB)p+
ds
sp (1 + s)

Z ∞
0

holds with Bochner convergence in S1 (H) for all A, B ∈ S1 (H)+ .
3


(5)


Theorem 1.2 (Sublinear Finiteness, Tsallis Mixing, and Variational Exactness). Let p ∈ (0, 1)
sin(πp)
and let Cp := πp(1−p)
.
(a) Universal dimension-independent bound. For every separable Hilbert space H and all
A, B ∈ S1 (H)+ with a = Tr A > 0 and b = Tr B > 0,
[B, (A + B)p ] 1 ≤ Cp

(a + b)p+1 − ap+1 − bp+1
.
p+1

(6)

Hence 1 ≤ c∗ (p) ≤ Cp ≤ π4 ≈ 1.27323954, with limp→0+ c∗ (p) = limp→1− c∗ (p) = 1.
(b) Small incremental mixing for Tsallis entropies. For any q ∈ (1, 2], any binary ensemble
E = {(a, ρ1 ), (b, ρ2 )} with a + b = 1, and any bounded self-adjoint Hamiltonian H with
spectral semi-diameter ∆(H) := 12 (sup σ(H) − inf σ(H)) ≤ ∥H∥∞ , the Tsallis entropy
Sq (ρ) = (1 − Tr ρq )/(q − 1) of ρ̄(t) = aρ1 + beitH ρ2 e−itH satisfies
d
≤ Cq−1 ∆(H) Sq (a, b) ≤ Cq−1 ∥H∥∞ Sq (a, b),
Sq (ρ̄(t))
dt
t=0

(7)

where Sq (a, b) = (1 − aq − bq )/(q − 1) is the binary Tsallis entropy.
p+1
(c) Universal finiteness for all p > 0. For every p > 0, 1 ≤ c∗ (p) ≤ 2(1−2
−p ) < ∞.

(d) Exact convex-curve variational bound and rank-one finite-a sharpening. For every
nonincreasing convex function µ : [0, ∞) → R with µ(0) ≤ 1 and µ′ = −q ∈ [−1, 0] a.e.
(setting r(τ ) = µ(τ ) + τ q(τ ) ∈ [0, 1] on {τ : µ(τ ) > 0}, with the integrand taken to vanish
where µ(τ ) ≤ 0),
Jp0 [µ] :=

sin(πp)
π

Z ∞
0

q

µ(τ )p+
1q
·
2
min
q(1
−
q),
r(1
−
r)
dτ ≤ 1,
τp
τ

(8)

1
with exact equality Jp0 [µ∗ ] = 1 attained pointwise in the majorant W (r, q; u) ≤ u(u+1)
√

2

by µ∗ (τ ) = 1−τ +2 1+τ . In particular, for every separable Hilbert space H, every rankone positive operator A = a|ψ⟩⟨ψ| (a > 0, ∥ψ∥ = 1), and every B ∈ S1 (H)+ with
b = Tr B > 0, the spectral curve µ(τ ) = Tr (|ψ⟩⟨ψ| − τ B/b)+ yields
[B, (A + B)p ] 1 ≤ a bp Jp0 [µ] ≤ a bp

(∀a > 0),

(9)

which sharpens the elementary all-rank bound ∥[B, (A + B)p ]∥1 ≤ a(a + b)p of Lemma 2.1
by removing the factor (1 + a/b)p (note that both bounds give lim supa→0+ ∥[B, (A +
B)p ]∥1 /Tp (a, b) ≤ 1, whereas Tp (a, b) < abp for a > 0 so (9) does not yield c ≤ 1 at finite
a > 0).
Theorem 1.3 (Failure of c = 1 on (1, 2) ∪ (pc , ∞) and Symmetric Sub-Unitary Slice [2, pc )).
(a) Failure of c = 1 throughout (1, 2). For every p ∈ (1, 2), we have c∗ (p) > 1 strictly. More
precisely, for rank-one 2 × 2 real positive matrices A = a|u⟩⟨u| and B = (1 − a)|v⟩⟨v|
with overlap |⟨u|v⟩|2 = t, the commutator ratio Rp (a, t) := ∥[B, (A + B)p ]∥1 /Tp (a, 1 − a)
satisfies


1
−p
1
Rp a, 2 = 1 +
−2
ap + O(a2 )
(a → 0+ ),
(10)
p+1
1
where p+1
− 2−p > 0 for all p ∈ (1, 2). At a = b = t = 1/2, the symmetric function
Q(p) := Rp (1/2, 1/2) satisfies the triple intersection Q(1) = Q(2) = Q(3) = 1 and yields
at p = 3/2 the closed-form witness

√ q
√
5(9
+
4
2) 2 − 2
∗
≈ 1.001595587834 > 1.
c (3/2) ≥ Q(3/2) =
56
4

(11)


(b) Asymptotic rational threshold p = 5/2 and symmetric-slice crossing pc . For every p > 2
and every α ∈ R, as a → 0+ ,


Rp a, 12 + αa

=1+

p(2p − 5)
p−2
−2 α−
24
4


2 !


a2 + O amin(3,p) .

(12)

Thus along each ray t = 12 + αa, the a → 0+ regime stays strictly below 1 for sufficiently
small a > 0 when p ∈ (2, 5/2), while for every p > 5/2 the optimal ray α = p−2
4
strictly exceeds 1 for sufficiently small a > 0. On the symmetric rank-one d = 2 slice
a = b = 1/2, the function t 7→ Rp (1/2, t) is globally unimodal on (0, 1) for every p ∈
[2, 5/2], and Msym (p) := maxt∈(0,1) Rp (1/2, t) satisfies Msym (p) < 1 for every p ∈ (2, pc )
and Msym (p) > 1 for every p ∈ (pc , 5/2], crossing unity at the unique symmetric-slice
exponent
pc ∈ [2.283732818340773866234917352386, 2.283732818340773866234917352387], (13)
attained at tc ∈ [0.51585433997222049713493035376, 0.51585433997222049713493035377].
Consequently, c∗ (p) > 1 for every p > pc , and inf{p > 2 : c∗ (p) > 1} ∈ [2, pc ].
(c) Exact cubic case p = 3. At p = 3, let c∗sym (3) := supt∈(0,1) R3 (1/2, t) denote the symmetric
a = b = 1/2 supremum in d = 2 (which by Lemma 2.2 coincides with the full d = 2
supremum at a = b = 1/2,
√ since Regime (i) forces λ1 = λ2 = 1/2 and zero commutator).
It is attained at t∗ = ( 57 − 3)/8 ≈ 0.56872930, giving
1.0099580524 ≈

(21 +

√

q √
57) 14 57 − 90
8
= c∗sym (3) ≤ c∗ (3) ≤ ≈ 1.142857,
112
7

(14)

with an explicit rational witness at a = b = 1/2, t = 9/16 satisfying R3 (1/2, 9/16)2 =
204687/200704 > 1.
Theorem 1.4 (Exact All-Dimension Large-p Asymptotic Law). For every fixed dimension
d ≥ 2 and for the all-dimension supremum c∗ (p),
c∗ (p)
c∗d (p)
1
lim √
= lim √ = √ ≈ 0.4288819424803534.
p→∞
p→∞
p
p
2e

(15)

Moreover, for every p ≥ 16,
!
√


8(p + 1) log p
p+1
e−p/(2p+1)
2 log p p
√
√
,
.
c (p) ≤ max 4,
+ 2(p + 1)
1 − p−1 − 2−p−1 2p + 1
p
2p
∗

Theorem 1.5 (Negative-Exponent Blowup and Single-Function Obstructions).
(a) Dimensional blowup for all −1 < p < 0. For every p ∈ (−1, 0) and every k ∈ N,
the k-fold scaled direct sum in dimension d = 2k satisfies c∗2k (p) ≥ k |p| c∗2 (p) → +∞
as k → ∞, whence c∗ (p) = +∞ for all p ∈ (−1, 0). In contrast, for fixed dimension
d = 2 (with A √
+ B > 0), one has c∗2 (p) = +∞ when −1 < p < −1/2, whereas
∗
c2 (−1/2) = (1 + 2)/2 ≈ 1.20710678 < ∞ (attained as a supremum in the limit t → 1− )
and c∗2 (p) ≤ 8(p+1)
1−2p < ∞ for every p ∈ (−1/2, 0).
(b) Oscillation blowup criterion. If f : (0, ∞) → R is integrable near 0 with F (1) − 2F (1/2) ̸=
0 and satisfies lim supu→0+ |f (3u)−f (u)| = +∞, then (2) fails for every finite dimensionindependent constant c.

5


(c) Single-function blowup for complete Bernstein and concave nondecreasing functions in
d = 2. Even a single bounded operator-monotone (complete Bernstein) function or a
single concave nondecreasing 1-Lipschitz function fails (2) already in d = 2:
c∗2


x
1+x


= +∞

and

c∗2 min(x, 1) = +∞.


(16)

In particular, even restricted to trace-normalized pairs Tr(A + B) = 1 in d = 2 rank one
at a = b = 1/2, the rescaled families fλ (x) = x/(x + λ) (λ > 0) and hs (x) = min(x, s)
(0 < s < 1/2) satisfy
c∗2, Tr=1 (fλ ) ≥

1
2

2(2λ + 1) λ(λ + 1) log (1/2+λ)
λ(1+λ)
p

>1

(∀λ > 0),

(17)

√
−1
diverging as 2 λ log(1/(4λ))
→ +∞ as λ → 0+ , and
c∗2, Tr=1 (hs ) ≥

p

2/s − 1 s→0+
−−−−→ +∞,
2

(18)

ruling out any uniform constant over either cone even under trace normalization.

1.2

Honest Scope and Open Questions

We state precisely what is proved unconditionally and what remains open:
• Theorems 1.1–1.5 hold across all dimensions d ≥ 1 and separable Hilbert spaces (for
trace-class A, B ≥ 0, with A + B > 0 when p < 0); the subintervals (0, 1/5] and [1/5, 4/5]
of Theorem 1.2(a) and the global enclosure of pc in Theorem 1.3(b) are computer-assisted
via 65-digit mpmath.iv interval arithmetic. Combined with the classical finiteness at
p = 0 [11, 1] (and sharp constant c∗ (0) = 1 in [10]), for the integrable power family
fp (x) = xp (p > −1), c∗ (p) is finite if and only if p ≥ 0, with c∗ (0) = c∗ (1) = c∗ (2) = 1,
sin(πp)
explicit bound 1 ≤ c∗ (p) ≤ πp(1−p)
≤ π4 on (0, 1), failure of the natural extrapolation
√
c∗ (p) = 1 on (1, 2) ∪ (pc , ∞), exact large-p law c∗ (p)/ p → (2e)−1/2 , and single-function
blowup c∗2 (x/(1 + x)) = c∗2 (min(x, 1)) = +∞.
• Three sharp problems remain open for future work: (1) closing the narrow gap between
sin(πp)
1 and Cp = πp(1−p)
on p ∈ (0, 1) for d ≥ 3 (Remark 4.1 shows that proving the shifted
Stottmeister inequality ∥[B, log(A + B + uI)]∥1 ≤ Hu (a, b) for u > 0 would immediately
yield c(f ) ≤ 1 for all fp , p ∈ (0, 1], and all Stieltjes-derivative functions); (2) determining
the exact value of inf{p > 2 : c∗ (p) > 1} ∈ [2, pc ] across non-symmetric a ∈ (0, 1/2),
higher-rank pairs, and d ≥ 3; and (3) characterizing the full class of non-power functions
f for which c(f ) < ∞ in (2).

2

Preliminaries and the Commutator Variance Lemma

We record two standard, self-contained inequalities for positive trace-class operators.
Lemma 2.1 (Commutator Variance Bound [3, 11, 10]). Let X ∈ S1 (H)+ with Tr X = x > 0,
and let P be an orthogonal projection on H. Writing q = Tr(XP ) ∈ [0, x] and Q = I − P , we
have
q
[X, P ] 1 = 2∥P XQ∥1 ≤ 2 q(x − q) ≤ x.
(19)
More generally, for any bounded positive operator T ∈ B(H)+ ,
[X, T ] 1 ≤ Tr(X) ∥T ∥∞ .
6

(20)


Proof. Since [X, P ] = QXP − P XQ is block anti-diagonal with respect to H = P H ⊕ QH and
(P XQ)∗ = QXP , its singular values are those of P XQ repeated twice, giving ∥[X, P ]∥1 =
2∥P XQ∥1 . Factoring P XQ = (P X 1/2 )(X 1/2 Q) and applying the Schatten Cauchy–Schwarz
inequality gives
∥P XQ∥1 ≤ ∥P X 1/2 ∥2 ∥X 1/2 Q∥2 =

q

Tr(P X) Tr(QX) =

q

q(x − q) ≤

x
.
2

For (20), shifting by 12 ∥T ∥∞ I (which commutes with X) gives T − 12 ∥T ∥∞ I ∞ ≤ 12 ∥T ∥∞ , and
therefore
[X, T ] 1 = [X, T − 21 ∥T ∥∞ I] 1 ≤ 2∥X∥1 · 12 ∥T ∥∞ = Tr(X) ∥T ∥∞ .

Lemma 2.2 (Exact 2 × 2 Rank-One Reduction). Let A, B ∈ M2 (C)+ with a = Tr A > 0,
b = Tr B > 0, a + b = 1, and let S = A + B have eigenvalues λ1 ≥ λ2 ≥ 0 (λ1 + λ2 = 1).
Assume without loss of generality that b ≤ 1/2 ≤ a, and let f be any real function defined on
{λ1 , λ2 }. Then:
(i) If b ≤ 2λ1 λ2 , then ∥[B, f (S)]∥1 ≤ b |f (λ1 ) − f (λ2 )|, with equality attained at B11 = B22 =
b/2, |B12 | = b/2 (where rank(B) = 1, and rank(A) = 2 whenever b < 2λ1 λ2 ).
(ii) If 2λ1 λ2 < b < λ1 , then
q

[B, f (S)] 1 ≤ 2 λ1 λ2 (λ1 − b)(b − λ2 )

|f (λ1 ) − f (λ2 )|
,
λ1 − λ2

(21)

with equality attained (whenever f (λ1 ) ̸= f (λ2 )) precisely when rank(A) = rank(B) = 1,
i.e., A = a|u⟩⟨u|, B = b|v⟩⟨v| with |⟨u|v⟩|2 = t = 1 − λ1 λ2 /(ab).
(iii) Unconditionally, for any rank-one pair A = a|u⟩⟨u|, B = b|v⟩⟨v| in M2 (C)+ with a + b = 1
and |⟨u|v⟩|2 = t ∈ (0, 1),
q

[B, f (A + B)] 1 = 2ab t(1 − t)
Proof. In an eigenbasis of S = diag(λ1 , λ2 ), write B =
iθ

|f (λ1 ) − f (λ2 )|
.
λ1 − λ2

(22)

b1 reiθ 
with b1 + b2 = b and r ≥ 0.
re−iθ b2

Then [B, f (S)] = (f (λ2 ) − f (λ1 )) −re0−iθ re0 , whose trace norm is 2r|f (λ1 ) − f (λ2 )|. The
operator constraint 0 ≤ B ≤ S is equivalent to b1 ∈ [max(0, b − λ2 ), min(λ1 , b)] and
r2 ≤ min q1 (b1 ), q2 (b1 ) ,


q1 (b1 ) := b1 (b − b1 ),

q2 (b1 ) := (λ1 − b1 )(λ2 − b + b1 ).

Both quadratics are concave in b1 , with peaks at b/2 and (λ1 −λ2 +b)/2. Note that b ≤ 2λ1 λ2 ≤
2λ2 implies b/2 ∈ [max(0, b − λ2 ), min(λ1 , b)], and at b1 = b/2 we have q2 (b/2) − q1 (b/2) =
λ1 λ2 − b/2 ≥ 0. Hence whenever b ≤ 2λ1 λ2 , the global peak q1 (b/2) = b2 /4 is feasible and
rmax = b/2, proving (i).
Now suppose 2λ1 λ2 < b < λ1 . Since 2λ1 λ2 ≥ λ2 (as λ1 ≥ 1/2), we have λ2 < b < λ1 ,
and the two quadratics cross uniquely at b∗1 = λ1 (b − λ2 )/(λ1 − λ2 ) ∈ (0, b), where b∗2 =
λ2 (λ1 − b)/(λ1 − λ2 ) and both q1 (b∗1 ) and q2 (b∗1 ) equal λ1 λ2 (λ1 − b)(b − λ2 )/(λ1 − λ2 )2 (Lean:
qubit_psd_box_intersection). Using λ1 + λ2 = 1 and b ≤ 1/2 ≤ a = 1 − b, exact algebraic
identities (Lean: lemma22_exact_dichotomy_signs) give
b∗1 −

b
b − 2λ1 λ2
=
> 0,
2
2(λ1 − λ2 )

λ1 − λ2 + b
a − 2λ1 λ2
b − 2λ1 λ2
− b∗1 =
≥
> 0.
2
2(λ1 − λ2 )
2(λ1 − λ2 )
7


Thus b/2 < b∗1 < (λ1 − λ2 + b)/2, so q1 is strictly decreasing and q2 is strictly increasing at
b∗1 . Consequently b∗1 is the unique global maximizer of min(q1 , q2 ), forcing det B = det A = 0,
i.e., rank(A) = rank(B) = 1, which proves (ii). Finally, for any rank-one pair (A, B) with
a + b = 1 and |⟨u|v⟩|2 = t, the constraints det B = det A = 0 directly force b1 = b∗1 and
λ1 λ2 = ab(1 − t), so (λ1 − b)(b − λ2 ) = ab − λ1 λ2 = abt, yielding (22) unconditionally. Note
that since b ≤ 1/2 ≤ λ1 , the boundary case b = λ1 occurs only when b = λ1 = λ2 = 1/2 (lying
in Regime (i) with S = I/2 and [B, f (S)] = 0), so Regimes (i) and (ii) are exhaustive.

3

Proof of the Fractional Operator Layer Cake Identity (Theorem 1.1)

Proof of Theorem 1.1. We first assume that A, B ∈ S1 (H)+ act on a finite-dimensional Hilbert
space with B > 0 strictly positive (so that Sτ := B + τ A > 0 along τ ∈ [0, 1], ensuring Fréchet
differentiability of S 7→ S p ), and then remove both the strict-positivity and finite-dimension
restrictions by norm continuity and finite-rank approximation.
Recall the standard Löwner integral representation for xp (0 < p < 1) and its Fréchet
derivative at S > 0 in direction T ≥ 0:
sin(πp)
D [S](T ) =
π

Z ∞

xp

0

rp (S + rI)−1 T (S + rI)−1 dr.

(23)

On the other hand, for every λ > 0, the Fréchet derivative of the operator logarithm at S + λI
is
Z ∞
(S + λI + µI)−1 T (S + λI + µI)−1 dµ.
Dlog [S + λI](T ) =
0

Integrating against λp−1 dλ over (0, ∞) and applying Tonelli’s theorem (valid since every
integrand is positive semidefinite) with the polar change of variables r = λ + µ, λ = rv,
µ = r(1 − v) (r > 0, v ∈ (0, 1), Jacobian r), we obtain
Z ∞

λ
0

p−1

Dlog [S + λI](T ) dλ =
=

Z 1

v

p−1

Z ∞

dv

0

0

rp (S + rI)−1 T (S + rI)−1 dr

π
1
Dxp [S](T ).
p sin(πp)

Hence, for every S > 0 and T ≥ 0,
p sin(πp)
π

Dxp [S](T ) =

Z ∞
0

λp−1 Dlog [S + λI](T ) dλ.

(24)

Now apply the Cheng–Liu operator layer cake theorem [4] (see also [10]) to Dlog [Sτ + λI](A)
along the path Sτ := B + τ A (τ ∈ [0, 1]):
Dlog [B + τ A + λI](A) =

Z ∞
0

1{A>u(B+τ A+λI)} du.

The spectral condition A > u(B + τ A + λI) requires 1 − τ u > 0 and is equivalent to
u
u
s
ds
A > 1−τ
u (B + λI). Setting s = 1−τ u ∈ (0, ∞), so u = 1+τ s and du = (1+τ s)2 , gives
Dlog [B + τ A + λI](A) =
Integrating over τ ∈ [0, 1] using
p

0

ds
1
.
(1 + τ s)2 {A−sB>sλI}

R1

(A + B) − B =
p

Z ∞

dτ
1
0 (1+τ s)2 = 1+s and substituting into (24) yields

Z 1
0

Dxp [B + τ A](A) dτ

p sin(πp)
=
π

Z ∞
0

8

ds
1+s

Z ∞
0

λp−1 1{A−sB>sλI} dλ.


For every self-adjoint operator M and s > 0, the spectral theorem gives the classical scalar
layer cake identity
Z
∞

0

pλp−1 1{M >sλI} dλ = s−p M+p .

Applying this to M = A − sB produces (4) for finite-dimensional B > 0. For singular finitep
dimensional B ≥ 0, replace
B by B = B + εI (ε > 0); since ∥(A − sBε )p+ ∥∞ ≤ ∥A∥p∞ , X 7→ X+
R ∞ ds ε
π
is norm-continuous, and 0 sp (1+s) = sin(πp)
< ∞, Bochner dominated convergence passes (4)
to ε ↓ 0 in operator norm (and hence in S1 ).
For infinite-dimensional separable H with A, B ∈ S1 (H)+ , let Pn be an increasing sequence
of finite-rank projections converging strongly to I, and set An = Pn APn , Bn = Pn BPn . Since
A, B are trace class (hence compact), An → A and Bn → B in S1 (H) and therefore in operator
norm. Thus (An + Bn )p − Bnp → (A + B)p − B p in operator norm, while for each s > 0,
(An − sBn )p+ → (A − sB)p+ in operator norm with uniform domination ∥(An − sBn )p+ ∥∞ ≤
∥An ∥p∞ ≤ ∥A∥p∞ . By Bochner dominated convergence in B(H), (4) holds in operator norm.
Whenever Ap ∈ S1 (H), Weyl’s eigenvalue inequality λj ((An − sBn )+ )p ≤ λj (An )p ≤ λj (A)p
implies Tr((An − sBn )p+ ) → Tr((A − sB)p+ ) by dominated convergence on eigenvalues; because
positive operators satisfy |X| = |X ∗ | = X and norm convergence implies strong convergence,
Grümm’s convergence theorem [9, Theorem 2.19] gives (An − sBn )p+ → (A − sB)p+ in S1 (H)
pointwise in s (and likewise continuity of s 7→ (A−sB)p+ in S1 (H), hence Bochner measurability)
with uniform trace-norm bound Tr(Ap ), establishing (4) in S1 (H). Finally, for arbitrary
A, B ∈ S1 (H)+ (without assuming Ap ∈ S1 (H)), the linear map X 7→ [B, X] is bounded from
B(H) to S1 (H) with norm at most 2∥B∥1 ; applying it directly to the B(H)-Bochner integral
(4) and noting [B, B p ] = 0 yields (5) in S1 (H) immediately.
Remark 3.1 (Relation to Quantum f -Divergence Integral Representations). Theorem 1.1
arises as a fractional subordination corollary of Cheng–Liu’s
logarithmic operator layer cake
p sin(πp) R ∞ p−1
p
theorem [4] via the integral identity x =
[log(x + λ) − log λ] dλ. Whereas the
0 λ
π
integral representations of Frenkel [6], Hirche–Tomamichel [7], and Cheng–Gour–Lami–Liu [5]
decompose scalar quantum f -divergences Df (ρ∥σ) as integrals of Hockey–Stick divergences
Tr((ρ − γσ)+ ), (4)–(5) operate directly at the operator level on (A + B)p − B p and [B, (A + B)p ],
which is what makes trace-norm commutator estimates (Theorem 1.2) accessible.

4

Proof of Sublinear Finiteness, Tsallis Mixing, and Variational
Exactness (Theorem 1.2)

4.1

sin(πp)
Proof of Parts (a) and (b): Universal Bound Cp = πp(1−p)
and Tsallis SIM

Proof of Theorem 1.2(a)–(b). Since [B, (A + B)p ] = −[A, (A + B)p ], the inequality (6) is
symmetric in A and B. Without loss of generality assume 0 < a ≤ b, and by homogeneity of
degree p + 1 normalize b = 1, writing x := a/b ∈ (0, 1], A = xρ, B = σ with Tr ρ = Tr σ = 1.
By finite-rank approximation (An = Pn APn → A, Bn = Pn BPn → B in S1 (H), whence
[Bn , (An + Bn )p ] → [B, (A + B)p ] in S1 (H)), it suffices toRprove (6) in finite dimensions. From
(5) (substituting s = xt and expanding t−p (ρ − tσ)p+ = 0∞ pλp−1 Pt,λ dλ via the scalar layer
cake identity, where Pt,λ := 1{ρ−tσ>tλI} ), we have
B, (A + B)p =


∞
p sin(πp)
dt
x
π
1
+
xt
0

Z

Z ∞
0

λp−1 σ, Pt,λ dλ.


(25)

We make two key observations for each t, λ > 0:
(1) Since Pt,λ is a spectral projection of ρ − tσ − tλI, it commutes with ρ − tσ − tλI. Because
tλI commutes with everything, [ρ, Pt,λ ] = t [σ, Pt,λ ]. Applying Lemma 2.1 to both σ and
9


ρ gives


[σ, Pt,λ ] 1 ≤ min 1, t−1 .
(2) Since σ ≥ 0 and ρ ≤ ∥ρ∥∞ I ≤ (Tr ρ)I = I, whenever tλ ≥ 1 we have ρ − tσ ≤ I ≤ tλI,
and therefore Pt,λ = 0. Moreover, for each fixed t > 0, ρ − tσ is compact self-adjoint,
so λ 7→ Pt,λ is piecewise constant on (0, 1/t) (with finite-rank jumps at its positive
eigenvalues), making the λ-Bochner integral in S1 (H) elementary.
Applying the triangle inequality inside (25) and integrating λ over (0, 1/t) via
t−p yields
sin(πp)
x
[B, (A + B) ] 1 ≤ I(x, p) :=
π

Z 1

p

0

p+1

−1−x
To compare I(x, p) with Cp Tp (x, 1) = Cp (1+x) p+1

t−p
dt +
1 + xt

p+1

Z ∞ −p−1
t
1

1 + xt

R 1/t
0

pλp−1 dλ =

!

(26)

dt .

, substitute s = xt in both integrals

R s−p
1
1
π
and use s(1+s)
= 1s − 1+s
together with Euler’s reflection identity 0∞ 1+s
ds = sin(πp)
:
Z ∞ −p−1
s
x

1+s

ds =
=

Z ∞
x

π
−
sin(πp)

x−p

Z x

s−p

0

1+s

−p−1

s

−

p

ds −

π
+
sin(πp)

Z x
0

!

s−p
ds
1+s

ds.

Substituting back into (26) gives the exact identity
x s−p
x
sin(πp) p
ds +
I(x, p) =
x (1 + x)
− xp+1 .
π
p
0 1+s

"

1
For x ∈ (0, 1], expanding 1+s
=
Abel’s theorem at x = 1) yields

x (1 + x)
p

Z x
0

#

Z

(27)

P∞

n n
n=0 (−1) s and integrating term by term (justified by

∞
X
s−p
x
xk+1
ds =
+
(−1)k−1
.
1+s
1 − p k=1
(k − p)(k + 1 − p)
p+1

−1−x
Meanwhile, the binomial series for Tp (x, 1) = (1+x) p+1

p+1

on x ∈ [0, 1] is

∞
X
p k−1
xp+1
p
j=1 (j − p) k+1
Tp (x, 1) = x −
+ x2 +
(−1)k−1
x .
p+1 2
(k + 1)!
k=2

Q

sin(πp)
Multiplying Tp (x, 1) by Cp = πp(1−p)
and subtracting (27) cancels the linear term Cp x identically
and yields


Cp Tp (x, 1) − I(x, p) = 1 −

∞
Cp
sin(πp) X
xp+1 −
(−1)k−1 dk (p) xk+1 ,
p+1
π
k=1


1
1
where dk (p) := bk (p) − ak (p) with bk (p) = (k−p)(k+1−p)
, a1 (p) = 2(1−p)
, and ak (p) =

(28)
Qk−1

(j−p)
(k+1)!

j=2

for k ≥ 2.
We claim that dk (p) > 0 and dk (p) > dk+1 (p) for every k ≥ 1 and p ∈ (0, 1). Indeed,
(k−1)!
p
1
1
d1 (p) = 2(1−p)(2−p)
> 0, and for all k ≥ 2 we have ak (p) ≤ (k+1)!
= k(k+1)
< (k−p)(k+1−p)
=
2
bk (p), so dk (p) > 0. Moreover, bk (p) − bk+1 (p) = (k−p)(k+1−p)(k+2−p) , while:
10


2+p
, so clearing denominators gives
• For k = 1: a1 (p) − a2 (p) = 6(1−p)

6(1 − p)(2 − p)(3 − p) (b1 − b2 ) − (a1 − a2 ) = 12 − (2 + p)(2 − p)(3 − p) = p(4 + 3p − p2 ) > 0


(formalized in Lean as leibniz_k1_pos).
2
• For k = 2: a2 (p) − a3 (p) = 2+p
24 , and (2 + p)(2 − p)(3 − p)(4 − p) = (4 − p )(3 − p)(4 − p) <
4 · 3 · 4 = 48 (formalized as leibniz_k2_pos), so b2 − b3 > a2 − a3 .
(k−1)!
2−p
• For k ≥ 3: ak (p) ≤ 2−p
2 · (k+1)! = 2k(k+1) , hence

ak (p) − ak+1 (p) = ak (p)

2+p
4 − p2
2
≤
<
< bk (p) − bk+1 (p).
k+2
2k(k + 1)(k + 2)
k(k + 1)(k + 2)

Therefore (dk (p))k≥1 is strictly positive and strictly decreasing to 0, and so is (dk (p)xk+1 )k≥1
P
k−1 d (p)xk+1 ≤ d (p)x2 ≤
for every x ∈ (0, 1]. By the Leibniz alternating series test, ∞
1
k
k=1 (−1)
d1 (p)xp+1 (since x ∈ (0, 1] and p + 1 ≤ 2). Substituting into (28), we obtain
"

Cp Tp (x, 1) − I(x, p) ≥ x

p+1

1 − Cp
2

1
p2
+
p + 1 2(2 − p)

!#

(29)

.

p
1
> 0 for all p ∈ (0, 1). We split (0, 1)
It remains to check that M (p) := 1 − Cp p+1
+ 2(2−p)
into three subintervals covering (0, 1):


sin(πp)
(i) On p ∈ (0, 1/5]: Euler’s infinite product πp(1−p)
= (1 + p)
2
2
Cp ≤ (1 + p)(1 − p /4)(1 − p /9), so

2(2 − p)M (p) ≥ −p

2

Q∞

2
2
n=2 (1 − p /n ) yields

4 31
1
5
1
1
− + p − p2 − p3 + p4 + p5 > 0,
9 18
4
12
36
36


where the quintic polynomial is certified strictly negative (upper bound ≤ −0.1125)
across [0, 1/5] in verify_zero_float.py via 65-digit interval arithmetic.
(ii) On p ∈ [1/5, 4/5]: 600-box 65-digit interval arithmetic in verify_zero_float.py certifies
M (p) ≥ 0.006894 > 0.
(iii) On p ∈ [4/5, 1): by reflection symmetry Cp = C1−p = (2−p)
so
1 − Cp

1
p2
+
p + 1 2(2 − p)

!

>1−

2 − p p2
+
p+1
2

!

=

Q∞

2
2
n=2 (1−(1−p) /n ) < 2−p,

(1 − p)(p2 + 2p − 2)
> 0,
2(p + 1)

since p2 + 2p − 2 ≥ (4/5)2 + 8/5 − 2 = 6/25 > 0 (formalized in Lean as euler_right_
margin_pos).
1
This proves (6). By Euler’s reflection formula, Cp = Γ(1+p)Γ(2−p)
; strict log-convexity of Γ
implies that Cp is symmetric about p = 1/2 and strictly unimodal on (0, 1), attaining its
maximum C1/2 = 4/π and tending to 1 as p → 0+ and p → 1− . Finally, evaluating (22) at
t = 1/2 as a → 0+ yields lima→0+ Rp (a, 1/2) = 1, establishing c∗ (p) ≥ 1 for all p > 0.
For part (b), let q = p + 1 ∈ (1, 2], A = aρ1 , B = bρ2 (a + b = 1), and ρ̄(t) = A + eitH Be−itH .
Restricting the C 1 Schatten-norm functional X 7→ ∥X∥qq on Sq (H) (which contains S1 (H)
continuously) to the norm-C 1 positive curve t 7→ ρ̄(t) ∈ S1 (H)+ with ρ̄′ (0) = i[H, B] gives
d
q
= q Tr((A + B)q−1 i[H, B]), whence
dt Tr(ρ̄(t) )
t=0


d
q
iq
Sq (ρ̄(t))
=−
Tr (A + B)q−1 i[H, B] = −
Tr H [B, (A + B)q−1 ] .
dt
q−1
q−1
t=0

11


By invariance of Tr(H[B, (A + B)q−1 ]) under shifting H 7→ H − µI (choosing µ = 12 (sup σ(H) +
inf σ(H)) so ∥H −µI∥∞ = ∆(H) ≤ ∥H∥∞ ), trace-norm duality | Tr((H −µI)X)| ≤ ∆(H)∥X∥1 ,
and part (a) (with p = q − 1, where C1 := 1 at q = 2),
q
1 − aq − bq
d
≤
Sq (ρ̄(t))
∆(H) [B, (A + B)q−1 ] 1 ≤ Cq−1 ∆(H)
,
dt
q−1
q−1
t=0
which is (7). Unlike earlier entropy-mixing estimates beyond the von Neumann case [12] (which
involve state-dependent prefactors or alternative mixing measures), (7) provides an explicit
dimension-free constant Cq−1 ≤ 4/π multiplying the exact binary Tsallis entropy Sq (a, b) across
all q ∈ (1, 2].

4.2

Proof of Parts (c) and (d): All-p Finiteness and Exact Convex-Curve
Bound

Proof of Theorem 1.2(c)–(d). For (c), let p > 0 and normalize a + b = 1 with 0 < a ≤ 1/2 ≤ b.
By Lemma 2.1 and ∥A + B∥∞ ≤ Tr(A + B) = 1,
[B, (A + B)p ] 1 = [A, (A + B)p ] 1 ≤ Tr(A) ∥(A + B)p ∥∞ ≤ a.
On the other hand, the function g(a) := 1−ap+1 −(1−a)p+1 satisfies g(0) = 0, g(1/2) = 1−2−p ,
and g ′′ (a) = −p(p + 1)(ap−1 + (1 − a)p−1 ) < 0 on (0, 1), so g is strictly concave on [0, 1/2].
Consequently g(a) ≥ 2g(1/2) a = 2(1 − 2−p ) a for all a ∈ [0, 1/2], whence Tp (a, 1 − a) = g(a)
p+1 ≥
2(1−2−p )
p+1
a and therefore c∗ (p) ≤ 2(1−2
−p ) .
p+1

For (d), let µ : [0, ∞) → R be convex and nonincreasing with µ(0) ≤ 1, µ′ (τ ) = −q(τ ) ∈
[−1, 0] (a.e.), and r(τ ) = µ(τ ) + τ q(τ ). Since µ is convex, r′ (τ ) = τ q ′ (τ ) ≤ 0 in the sense of
distributions, so r(τ ) ≤ r(0) = µ(0) ≤ 1 and r(τ ) ≥ 0 whenever µ(τ ) > 0. Define the monotone
decreasing variable u(τ ) := µ(τ )/τ on the open interval (0, τ0 ) where µ(τ ) > 0 (here u(τ )
decreases from +∞ as τ → 0+ to 0 as τ → τ0− ). Differentiating gives
−u′ (τ ) =

µ(τ ) − τ µ′ (τ )
r(τ )
= 2 ,
2
τ
τ

r(τ )
= u(τ ) + q(τ ),
τ

and

i.e., τ =

r
.
u+q

2

Changing variables from τ to u (using dτ = − τr du) transforms the integrand of Jp0 [µ] into
up W (r, q; u) (−du), where
q

τ2
1q
2r q(1 − q) 2 r(1 − r)
W (r, q; u) :=
· 2 min q(1 − q),
,
.
r(1 − r) = min
r
τ
(u + q)2
u+q
√
p
2 q(1−q)
For fixed u > 0 and q ∈ (0, 1), write W (r, q; u) = min(Ar, B r(1 − r)) with A := (u+q)2 > 0
p

!

p

2
and B := u+q
> 0. The increasing line r 7→ Ar and the concave semicircle r 7→ B r(1 − r)
intersect uniquely on (0, 1) at

p

r∗ =

B2
(u + q)2
(u + q)2
=
=
,
A2 + B 2
(u + q)2 + q(1 − q)
u2 + (2u + 1)q

where the last equality uses the cancellation (up
+ q)2 + q(1 − q) = u2 + (2u + 1)q (Lean:
variational_denom_identity). Because r 7→ B r(1 − r) attains its global maximum B/2
at r = 1/2 and is strictly decreasing on [1/2, 1], we have two exhaustive cases:
√
p
2 q(1−q)
∗
∗
• If r ≥ 1/2, then maxr∈[0,1] min(Ar, B r(1 − r)) = Ar = u2 +(2u+1)q . By the exact
sum-of-squares identity (Lean: variational_discriminant_sos)
u2 + (2u + 1)q

2

− 4q(1 − q) u2 (u + 1)2 = u2 − (2u2 + 2u + 1)q

1
this value satisfies Ar∗ ≤ u(u+1)
for all u > 0 and q ∈ [0, 1].

12

2

≥ 0,


1
• If r∗ < 1/2, then maxr∈[0,1] min(Ar, B r(1 − r)) ≤ maxr∈[0,1] B r(1 − r) = B2 = u+q
.
∗
2
2
2
Moreover, r < 1/2 is equivalent to (u + q) < q(1 − q), i.e., q − u > 2uq + 2q > 0.
1
1
Consequently u + q > u2 + u = u(u + 1), which gives u+q
< u(u+1)
.

p

p

1
Thus W (r, q; u) ≤ u(u+1)
holds unconditionally for all u > 0 and all r, q ∈ [0, 1]. Integrating
over u ∈ (0, ∞) yields
Z
sin(πp) ∞ up−1
Jp0 [µ] ≤
du = 1.
π
u+1
0
√

2

To see that (8) is exact, take µ∗ (τ ) := 1−τ +2 1+τ (the spectral curve Tr((ρ−τ σ)+ ) for two 2×2
√
2
1+s
rank-one states with |⟨u|v⟩|2 = 1/2). Setting s := 1 + τ 2 −τ ∈ (0, 1) gives τ = 1−s
2s , µ∗ = 2 ,
2

2

2

(1+s)
s
u
s
u
u = µτ∗ = 1−s
(so s = u+1
), q = −µ′∗ (τ ) = 1+s
2 = 2u2 +2u+1 , and r = µ∗ + τ q = 2(1+s2 ) =
(2u+1)2
≥ 12 .
2(2u2 +2u+1)

Direct substitution shows r = r∗ and u2 − (2u2 + 2u + 1)q = 0 identically

1
for every u > 0 (Lean: variational_extremizer_exact_identity), so W (r, q; u) ≡ u(u+1)
pointwise and Jp0 [µ∗ ] = 1.
Finally, to derive the operator bound (9) for any rank-one A = a|ψ⟩⟨ψ| (a > 0, ∥ψ∥ = 1)
and any B ∈ S1 (H)+ with b = Tr B > 0, rescale b = 1 by homogeneity of degree p + 1, putting
ρ = |ψ⟩⟨ψ| and σ = B. For every τ > 0, ρ−τ σ ≤ 0 on the codimension-1 subspace ψ ⊥ , so by the
min-max theorem ρ − τ σ has at most one strictly positive eigenvalue. Therefore its positive part
has rank at most 1: (ρ−τ σ)+ = µ(τ ) Pτ , where µ(τ ) := Tr((ρ−τ σ)+ ) = sup0≤P ≤I Tr(P (ρ−τ σ))
and Pτ := 1{ρ−τ σ>0} . Because Pτ is an orthogonal projection, (ρ − τ σ)p+ = µ(τ )p Pτ identically.
Moreover, µ is convex and nonincreasing with µ(0) = Tr ρ = 1, and for all τ, τ ′ > 0 we have
µ(τ ′ ) ≥ Tr(Pτ (ρ − τ ′ σ)) = µ(τ ) − (τ ′ − τ ) Tr(Pτ σ), so − Tr(Pτ σ) is a subgradient of µ at τ ;
hence q(τ ) := −µ′ (τ ) = Tr(Pτ σ) ∈ [0, 1] and r(τ ) := µ(τ ) + τ q(τ ) = Tr(Pτ ρ) ∈ [0, 1] for a.e.
τ > 0. Since [ρ − τ σ, Pτ ] = 0, Lemma 2.1 yields

q

[σ, (ρ − τ σ)p+ ] 1 = µ(τ )p [σ, Pτ ] 1 ≤ µ(τ )p · 2 min

q(1 − q),


1q
r(1 − r) .
τ

Substituting s = aτ into (5) and using (1 + aτ )−1 ≤ 1 gives
[σ, (aρ + σ)p ] 1 ≤ a

sin(πp)
π

Z ∞
0

∥[σ, (ρ − τ σ)p+ ]∥1
dτ ≤ a Jp0 [µ] ≤ a,
τ p (1 + aτ )

which restores to (9) by homogeneity; since Tp (a, b) = bp a + O(ap+1 ) as a → 0+ , dividing by
Tp (a, b) gives lim supa→0+ ∥[B, (A + B)p ]∥1 /Tp (a, b) ≤ 1.
Remark 4.1 (Partial Sharpness in d = 2 and the Shifted Stottmeister Inequality). For d = 2 and
p ∈ (0, 1], Lemma
2.2(i) handles the entire regime b ≤ 2λ1 λ2 = 2λ2 (1−λ2 ) (b ≤ 1/2 ≤ a = 1−b):
√
1− 1−2b
here λ2 ≥
= 1+√b1−2b ≥ 2b , while h(u) := (1 − u)p − up is decreasing and convex on
2
(0, 1/2] (as h′′ (u) = p(1 − p)(up−2 − (1 − u)p−2 ) ≥ 0). Monotonicity and Jensen’s inequality
therefore yield
[B, S p ] 1 ≤ b(λp1 − λp2 ) = b h(λ2 ) ≤ b h(b/2) ≤

Z b
0

h(u) du = Tp (a, b).

In the remaining rank-one regime 2λ1 λ2 < b < λ1 , writing w = ab ∈ (0, 1/4]
p and s = λ1 λ2 ∈
(0, w), the inequality ∥[B, S p ]∥1 ≤ Tp (a, b) takes the single-variable form 2 s(w − s) ψp (s) ≤
Rw
p
p
P∞
λ1 (u)
p 
√ −λ2 (u) = 21−p
(1 − 4u)k has strictly positive
k=0
0 ψp (u) du, where ψp (u) =
2k+1
1−4u
p
binomial coefficients 2k+1
= p(1−p)···(2k−p)
> 0 for p ∈ (0, 1), hence is positive, decreasing,
(2k+1)!
and convex on (0, 1/4]. In particular, for Rall s ∈ [w/2, w] the inequality follows immediately by
integrating the tangent line of ψp at s: 0w ψp (u) du ≥ wψp (s) + w( w2 − s)ψp′ (s) ≥ wψp (s) ≥


13


2 s(w − s) ψp (s) (the subrange s ∈ (0, w/2) remains open analytically in d = 2, though
numerically < 1).
In arbitrary dimension d ≥ 3, our proof of Theorem 1.1 also yields the identity
p

[B, (A + B)p ] =
while Tp (a, b) = p sin(πp)
π

p sin(πp)
π

Z ∞
0

up−1 B, log(A + B + uI) du


(0 < p < 1),

R ∞ p−1
Hu (a, b) du, where
0 u

Hu (a, b) := (u + a + b) log(u + a + b) + u log u − (u + a) log(u + a) − (u + b) log(u + b).
High-precision numerical tests across d = 2, . . . , 5 and u ∈ [10−4 , 102 ] support the following
Shifted Logarithmic Commutator Conjecture: ∥[B, log(A + B + uI)]∥1 ≤ Hu (a, b) for all u ≥ 0
(interpolating between p = 0 at u = 0 and p = 1 as u → ∞). A proof of this shifted inequality
would immediately yield c(f ) ≤ 1 Rfor every function admitting a convergent normalized integral
representation f (x) = α + βx + 0∞ log(1 + x/u) dµ(u) (β ≥ 0, µ ≥ 0), including fp (x) = xp
for all p ∈ (0, 1]. Notably, non-rigorous
numerical probes indicate that placing the trace norm
R
dt
inside the shifted layer-cake integral 0∞ 1+t
[B, 1{A>t(B+uI)} ] slightly exceeds Hu (a, b) (reaching
≈ 1.0089 at u = 5), indicating that a sharper non-triangle-inequality mechanism is required to
close the gap 1 ≤ c∗ (p) ≤ Cp .

5

Proof of Failure of c = 1 on (1, 2) ∪ (pc , ∞) and Symmetric-Slice
Analysis (Theorem 1.3)

Proof of Theorem 1.3. For a ∈ (0, 1), b = 1−a, and t ∈ (0, 1), let A = a|e1 ⟩⟨e1 | and √
B = b|v⟩⟨v|
in M2 (R)+ with |⟨e1 |v⟩|2 = t. By Lemma 2.2, the eigenvalues of A+B are λ1,2 =
and
p
2ab t(1 − t) (λp1 − λp2 )/(λ1 − λ2 )
∥[B, (A + B)p ]∥1
Rp (a, t) :=
.
=
Tp (a, 1 − a)
(1 − ap+1 − (1 − a)p+1 )/(p + 1)

1±

1−4ab(1−t)
2

(30)

Part (a): Complete refutation on (1, 2). Set t = 1/2 and let a → 0+ . Then
2
2
λ1 λ2 = a(1−a)
, so λ2 = a2 − a4 + O(a3 ), λ1 = 1 − a2 + a4 + O(a3 ), and λ1 − λ2 = 1 − a + O(a2 ).
2
For p ∈ (1, 2) we have λp2 = 2−p ap + O(ap+1 ) and
1 − p2 a − 2−p ap + O(a2 )
λp1 − λp2
2−p
=
=1+
a − 2−p ap + O(a2 ).
2
λ1 − λ2
1 − a + O(a )
2
Multiplying by 2a(1 − a)
denominator is

q

Tp (a, 1 − a) =


p
1
−p p
2
4 = a(1 − a) gives numerator a 1 − 2 a − 2 a + O(a ) , while the

p
ap
1 − (1 − a)p+1 − ap+1
=a 1− a−
+ O(a2 ) .
p+1
2
p+1


The O(a) terms − p2 a cancel identically, yielding (10):


Rp a, 12 = 1 +


1
− 2−p ap + O(a2 ).
p+1


Since h(p) := 2p − (p + 1) is strictly convex on R with h(0) = h(1) = 0, we have h(p) > 0 for
1
all p > 1, so p+1
− 2−p > 0 for every p ∈ (1, 2). Because ap ≫ a2 as a → 0+ when p ∈ (1, 2),
there exists a0 (p) > 0 with Rp (a0 (p), 1/2) > 1, proving c∗ (p) > 1 for every p ∈ (1, 2).

14


√

√

At a = b = t = 1/2, we have λ1 = 2+4 2 = cos2 (π/8), λ2 = 2−4 2 = sin2 (π/8), and
√
λ1 − λ2 = 1/ 2, giving
"
√ !p #
√ !p


2− 2
p+1
2+ 2
1 1
Q(p) = Rp 2 , 2 = √
−
.
4
4
2 2(1 − 2−p )
Direct evaluation gives Q(1) = Q(2) = Q(3) = 1 (since λ31 −λ32 = (λ1 −λ2 )(1−λ1 λ2 ) = 78 (λ1 −λ2 )
√

7
and T3 (1/2, 1/2) = 32
). At p = 3/2, writing cos3 (π/8) − sin3 (π/8) = (cos π8 − sin π8 )(1 + 42 )
√ √
q
√
√
√ 2 and T3/2 (1/2, 1/2) = 4− 2 gives
with cos π8 − sin π8 = 1 − 22 = 2−
10
2

√
√ q
5(9 + 4 2) 2 − 2
Q(3/2) =
.
56
√
√
√
Squaring,
Q(3/2) > 1 ⇐⇒ 25(113 + 72 2)(2 − 2) > 3136 ⇐⇒ 25(82 + 31 2) > 3136 ⇐⇒
√
775 2 > 1086 ⇐⇒ 2 · 7752 = 1,201,250 > 1,179,396 = 10862 (axiom-free Lean proof:
refutation_p_three_halves_algebraic), proving (11).
Part (b): The O(a2 ) rational threshold p = 5/2 and global certification of pc . Now
let p > 2 and set t = 12 +αa (α ∈ R). Since λ2 = O(a) and p > 2, both λp2 = O(ap ) and ap+1 are
p
O(amin(3,p) ) after dividing by a. Expanding λp1 /(λ1 − λ2 ) and 2a(1 − a) t(1 − t)/Tp (a, 1 − a)
to second order in a (verified symbolically in verify_zero_float.py and algebraically in Lean
as asymptotic_o_a2_completed_square) gives


Rp a, 12 + αa


p2 − 7p + 12
= 1 + −2α + (p − 2)α −
a2 + O amin(3,p) .
24
!

2

Completing the square in α yields (12), whose maximum over α ∈ R is p(2p−5)
at α∗ (p) = p−2
24
4 .
p−2
1
Consequently, for every p > 5/2 we have Rp (a, 2 + 4 a) > 1 for all sufficiently small a > 0,
proving c∗ (p) > 1 for all p > 5/2.
For
the symmetric rank-one branch a = b = 1/2 in the coordinate
√ p ∈ [2, 5/2], we analyze1±s
s = t ∈ (0, 1), where λ1,2 = 2 and
Rp


1 2
2, s


=


p+1 p
2 (1 + s)p − (1 − s)p .
1
−
s
2p+1 − 2

The sign of ∂s Rp (1/2,
s2 ) coincides with that of H(p, s) := p(1 − s2 ) (1 + s)p−1 + (1 − s)p−1 −

s (1 + s)p − (1 − s)p . Three-part 65-digit interval arithmetic in verify_zero_float.py (with
all first and second symbolic derivative expressions cross-checked in SymPy) certifies globally
on [2, 5/2] × [0, 1]:


(i) Global unimodality in s: across all p ∈ [2, 5/2], H(p, s) ≥ 0.24995 > 0 on s ∈ [0, 0.68],
H(p, s) ≤ −0.27167 < 0 on s ∈ [0.75, 1], and ∂ss Rp (1/2, s2 ) ≤ −6.521 < 0 on s ∈
[0.68, 0.75]. Hence for every p ∈ [2, 5/2], s 7→ Rp (1/2, s2 ) has a unique global maximizer
s∗ (p) ∈ (0.68, 0.75), and Msym (p) := Rp (1/2, s∗ (p)2 ) is smooth with Envelope derivative
′ (p) = ∂ R (1/2, s∗ (p)2 ).
Msym
p p
d
(ii) Sub-unitarity on (2, 2.27]: bracketing s∗ (p) via sign changes of H certifies dp
log Msym (p) ≤
−0.001555 < 0 throughout [2, 2.02] (so Msym (p) < Msym (2) = 1 on (2, 2.02]), and the
Envelope Mean Value Theorem across 50 subintervals certifies Msym (p) ≤ 0.9999771 < 1
on [2.02, 2.27].
d
(iii) Unique crossing pc and monotonicity to 5/2: on [2.27, 2.30], dp
log Msym (p) ≥ 0.002085 >
0 strictly, while Msym (2.27) ≤ 0.9999771 < 1 and Msym (2.30) ≥ R23/10 (1/2, ŝ2 ) >

15


1.000052 > 1, proving that Msym (p) crosses 1 at a unique point pc ∈ (2.27, 2.30). Explicit
rational endpoints plo and phi = plo +10−30 (the endpoints of (13)) satisfy 1−Msym (plo ) >
0 (certified via a plo -specific 120-iteration bisection bracket [sL (plo ), sR (plo )] of width
< 10−37 around s∗ (plo )) and Rphi (1/2, ŝ2 ) − 1 > 0 (both margins emitted as strictly
positive values in certificates.json) at ŝ = 0.718230004923367495715427408973,
enclosing pc in (13). Directly evaluating H([plo , phi ], slo ) > 0 and H([plo , phi ], shi ) < 0
(both margins emitted in certificates.json) encloses s∗ (p) ∈ [slo , shi ] uniformly for
every p ∈ [plo , phi ], and in particular sc := s∗ (pc ) ∈ [slo , shi ]. Finally, 400-box 65-digit
interval arithmetic certifies ∂p Rp (1/2, s2 ) ≥ 0.002559 > 0 across the entire rectangle
[plo , 5/2] × [slo , shi ] (covering the exact critical point sc ).
Therefore Msym (p) < 1 for every p ∈ (2, pc ), while Msym (p) ≥ Rp (1/2, s2c ) > Rpc (1/2, s2c ) = 1
for every p ∈ (pc , 5/2]. Combined with the a → 0+ refutation for p > 5/2, this proves c∗ (p) > 1
unconditionally for all p ∈ (pc , ∞) and inf{p > 2 : c∗ (p) > 1} ∈ [2, pc ].
λ3 −λ3
Part (c): Exact cubic case p = 3. At p = 3 and a = b = 1/2, we have λ11 −λ22 =
7
1 − λ1 λ2 = 3+t
4 and T3 (1/2, 1/2) = 32 , so
R3
At the rational overlap t = 9/16,
√
171 7
448


1
2, t

q
4
= (3 + t) t(1 − t).
7
√

p

t(1 − t) = 3167 and 3 + t = 57
16 , giving R3 (1/2, 9/16) =

and R3 (1/2, 9/16)2 = 204687
200704 > 1 (Lean: refutation_p_three_rational_witness).
2
Differentiating
(3 + t) t(1 − t) gives the quadratic 4t2 + 3t − 3 = 0, whose unique root in (0, 1)
√
∗
is t = ( 57 − 3)/8, yielding the exact symmetric slice maximum c∗sym (3) in (14).
For the universal upper bound c∗ (3) ≤ 8/7 in every dimension, expand
[B, (A + B)3 ] = [B, A3 ] + [B 3 , A] + [B 2 , A2 ] + [B, ABA].
Applying Lemma 2.1 (with ∥X k ∥∞ ≤ (Tr X)k and ∥ABA∥∞ ≤ ∥A∥2∞ ∥B∥∞ ≤ a2 b, or
Tr(ABA) ≤ ∥B∥∞ Tr(A2 ) ≤ ba2 ) to each of the four positive operators A3 , B 3 , A2 , and
ABA gives
[B, (A + B)3 ] 1 ≤ ba3 + ab3 + a2 b2 + b(a2 b) = a3 b + 2a2 b2 + ab3 .
4

4

4

Since T3 (a, b) = (a+b) 4−a −b = a3 b + 32 a2 b2 + ab3 , we have
8 T3 (a, b) − 7(a3 b + 2a2 b2 + ab3 ) = ab(a − b)2 ≥ 0
(Lean: c_star_three_upper_eight_sevenths), establishing c∗ (3) ≤ 8/7.

6

Proof of the Exact Large-p Asymptotic Law (Theorem 1.4)

Proof of Theorem 1.4. Lower bound. Take d = 2 rank-one matrices with a = b = 1/2 and
√
1
1
tp = 1 − p1 (p ≥ 2). Then 1 − tp = p2 − p12 , λ1 = 1 − 2p
, and λ2 = 2p
. Evaluating (30) gives


Rp 12 , tp
Dividing by

√

e−1/2 , whence


p+1
=
2(1 − 2−p )

s

2
1
−
p p2


1−

1
2p

p+1
1
p and letting p → ∞, we have p(1−2
−p ) → 1, 2

c∗ (p)
1
lim inf √ ≥ √ .
p→∞
p
2e
16

p


−

1
2p

p 

.

1 p
2 − 1/p → √12 , and (1 − 2p
) →

p


Upper bound in arbitrary dimension. Let A, B ∈ S1 (H)+ with a = Tr A > 0,
b = Tr B > 0. By symmetry and homogeneity, normalize a + b = 1 with 0 < a ≤ 1/2 ≤ b. Let
P
λ1 ≥ λ2 ≥ · · · ≥ 0 be the eigenvalues of S = A + B (counted with multiplicity, j λj = 1).
p
Assume p ≥ 16, so that 2 log
< 12 and Tp (a, 1 − a) satisfies the elementary lower bounds:
p
1 p
1
1 p
• For a ≤ p+1
: on u ∈ [0, a] we have (1 − u)p − up ≥ (1 − p+1
) − ( p+1
) ≥ e−1 − 17−16 > 14 ,
Ra
so Tp (a, 1 − a) = 0 ((1 − u)p − up ) du ≥ a4 .
1
1
1
• For a > p+1
: by monotonicity of Tp (a, 1 − a) on [0, 1/2], Tp (a, 1 − a) ≥ Tp ( p+1
)≥
, 1 − p+1
1
4(p+1) .
1
If a ≤ p+1
, then Lemma 2.1 gives ∥[B, S p ]∥1 = ∥[A, S p ]∥1 ≤ a∥S p ∥∞ ≤ a, so the ratio is at
√
1
most 4 = o( p). We therefore assume a > p+1
and split into two cases according to λ1 :
p
p
2 log p p
p
−2 log p = p−2 . Hence
Case 1: λ1 ≤ 1 − 2 log
p . Then ∥S ∥∞ = λ1 ≤ (1 −
p ) ≤ e
1
∥[B, S p ]∥1 ≤ ap−2 ≤ 2p12 , and dividing by Tp (a, 1 − a) ≥ 4(p+1)
gives a ratio at most 2(p+1)
=
p2
√
−1
O(p ) = o( p).
P
p
Case 2: λ1 > 1 − 2 log
j λj = 1, the top eigenvalue λ1 is simple
p . Since λ1 > 1/2 and
with rank-one spectral projection P1 . Setting Q = I − P1 , we decompose S p = λp1 P1 + QS p Q,
p p
where ∥QS p Q∥∞ = λp2 ≤ (1 − λ1 )p < ( 2 log
p ) . By the triangle inequality,

[B, S p ] 1 ≤ λp1 [B, P1 ] 1 + [B, QS p Q] 1 .
p p
1 2 log p p
The remainder satisfies ∥[B, QS p Q]∥1 ≤ a( 2 log
p ) ≤ 2 ( p ) , contributing at most 2(p +
p p
1)( 2 log
p ) = o(1) to the ratio. For the main term, set x := Tr(QB) ≥ 0 and y := Tr(QA) ≥ 0,
so x + y = Tr(QS) = 1 − λ1 . Since Tr(P1 B) ≤ b and Tr(P1 A) ≤ a, Lemma 2.1 applied to both
B and A yields
√
√ 
[B, P1 ] 1 ≤ 2 min bx, ay .

Since a + b = 1 and a, b, x, y ≥ 0, we have min(bx, ay) = (a + b) min(bx, ay) ≤ a(bx) + b(ay) =
ab(x + y) = ab(1 − λ1 ) (Lean: dominant_eigenvalue_min_bound). Hence
q

[B, P1 ] 1 ≤ 2 ab(1 − λ1 ).

(31)

√
2p
Furthermore, maximizing λp 1 − λ over λ ∈ [0, 1] at λ∗ = 2p+1
yields the universal bound


λp1 1 − λ1 ≤ 1 −
p

1
2p + 1

p

√

e−p/(2p+1)
1
≤ √
.
2p + 1
2p + 1

1
We now distinguish two subcases for a ∈ ( p+1
, 12 ]:
√
p
1
1
• If p+1
< a ≤ logp p , then 2 ab ≤ 2 (log p)/p and Tp (a, 1 − a) ≥ 4(p+1)
, so the main term
√
√
√
log
p
1
contributes at most 8(p + 1) √p √2p = O( log p) = o( p).

• If logp p < a ≤ 12 , then (1−a)p+1 ≤ (1− logp p )p+1 ≤ p−1 and ap+1 ≤ 2−p−1 , so Tp (a, 1−a) ≥
√
1−p−1 −2−p−1
. Using 2 ab ≤ a + b = 1 (Lean: four_ab_le_sq_sum), the main term ratio
p+1
is bounded by
√

p
p+1
e−p/(2p+1)
√
√
=
·
1 + O(p−1 ) .
−1
−p−1
1−p −2
2p + 1
2e
Combining all cases gives the explicit non-asymptotic upper bound for every p ≥ 16,
!
√


−p/(2p+1)
log
p
e
2 log p p
8(p
+
1)
p
+
1
∗
√
√
c (p) ≤ max 4,
,
+ 2(p + 1)
,
1 − p−1 − 2−p−1 2p + 1
p
2p
√
whence lim supp→∞ c∗ (p)/ p ≤ √12e , completing the proof of (15).
17


7

Proof of Negative-Exponent Blowup and Single-Function
Obstructions (Theorem 1.5)

Proof of Theorem 1.5. Part (a). Let p ∈ (−1, 0) and fix any 2×2 positive definite pair (A0 , B0 )
with Tr A0 = a0 > 0, Tr B0 = b0 > 0, and ratio r0 = ∥[B0 , (A0 + B0 )p ]∥1 /Tp (a0 , b0 ) > 0, where
Tp (a0 , b0 ) =

ap+1
+bp+1
−(a0 +b0 )p+1
0
0
> 0. For any k ∈ N, define the 2k ×2k block-diagonal matrices
p+1

A(k) :=

k
M
1
j=1

k

B (k) :=

A0 ,

k
M
1
j=1

k

B0 .

Then Tr A(k) = a0 and Tr B (k) = b0 are independent of k, so the denominator is unchanged,
whereas
[B

(k)

, (A

(k)

+B

) ] 1=

(k) p

k
X

1
[B0 , (A0 + B0 )p ] 1 = k −p [B0 , (A0 + B0 )p ] 1 .
p+1
k
j=1

Since −p = |p| > 0, this yields c∗2k (p) ≥ k |p| r0 → +∞ as k → ∞, proving c∗ (p) = +∞ for all
p ∈ (−1, 0).
For fixed d = 2 and p ∈ (−1, 0) (with A + B > 0), consider
A, B with a + b = 1
p rank-one √
and overlap t = 1 − ε (ε → 0+ ). Then λ2 = abε + O(ε2 ) and t(1 − t) = ε + O(ε3/2 ), so by
(22) the numerator scales as
√

2ab ε · λp2 = 2(ab)p+1 εp+1/2 1 + o(1) .
If −1 < p < −1/2, then εp+1/2 → +∞ as ε → 0+ , so c∗2 (p) = +∞.
√
+ is 2 ab/(2(√a +
At p = −1/2,
the
ε
factors
cancel
identically
and
the
limit
as
ε
→
0
√
√
√
√
ab
uv
b − 1)) = √a+√
.
Writing
u
=
a,
v
=
b (u2 + v 2 = 1), maximizing u+v−1
= s+1
2 over
b−1
√
√
s = u + v ∈ (1, 2] gives the unique maximum 1+2 2 ≈ 1.20710678 at a = b = 1/2. For the
upper bound across all 2 × 2 pairs with a + b = 1 and 0 < b ≤ 1/2 ≤ a, we apply the exact
dichotomy of Lemma 2.2:
pairs (22),
where
• In Regime (ii) (2λ1 λ2 < b < λ1 ), Lemma 2.2(ii) reduces to rank-one
√
√
p
−1/2
−1/2
−1/2
t
t
−1/2
< λ2
≤1
λ2
− λ1
= λ1 /(ab(1 − t)) ≤ (ab(1 − t))
and λ1 −λ2 = √
1−4ab(1−t)
√
(since
4ab ≤ 1).√ Thus the numerator is at most 2 ab uniformly in t, giving ratio at most
√
ab
√ √
≤ 1+2 2 .
a+ b−1
√
• In Regime (i) (b ≤ 2λ1 λ2 = 2λ2 (1 − λ2 )), set c := 1 − 2b ∈ [0, 1), so λ2 ≥ 1−c
and
2 √
√
1+c
−1/2
−1/2
2
λ1 ≤ 2 . Because u 7→ u
− (1 − u)
is decreasing on (0, 1/2] and 1 − c = 2b,
s
−1/2
−1/2
b(λ2
− λ1 ) ≤ b

2
−
1−c

s

2
1+c

!

=

q
√ √
√
√

b 1 + c − 1 − c = 2b(1 − 2b).

√
√ √
√
√
We claim 2b(1 − 2b) ≤ √12 T−1/2 (1 − b, b) = 2( b + 1 − b − 1), i.e., 1 − 1 − b ≤
q
√
√
b(1 − 1 − 2b). Indeed, for all b ∈ (0, 1/2],
√
q
√
√ 
√
√
b
b
2b
q
√
1− 1−b=
≤ (2 − 2) b < √ ≤
=
b
1
−
1 − 2b ,
√
1+ 1−b
2
1 + 1 − 2b
√
√
√
where 2 − 2 < 1/ 2 ⇐⇒ √
2 2 < 3 ⇐⇒ √
8 < 9 (Lean: neg_half_regime1_constant_gap).
Thus the ratio is at most 1/√ 2 < 1 < (1 + 2)/2 on all of Regime (i), completing the
proof that c∗2 (−1/2) = (1 + 2)/2.
q

18


For −1/2 < p < 0 and 0 < b ≤ 1/2 ≤ a = 1 − b, set q = p + 1 ∈ (1/2, 1). Since
(1 − b)q ≥ 1 − b, we have the uniform denominator lower bound
Tp (1 − b, b) =

bq + (1 − b)q − 1
bq − b
bq (1 − b1−q )
1 − 2p p+1
≥
=
≥
b .
q
q
q
p+1

For the numerator, in√Regime (i) (b ≤ 2λ1 λ2 ) we have λ2 ≥ b/(2λ1 ) ≥ b/2, so b(λp2 − λp1 ) ≤
b(b/2)p = 2−p bp+1 < 2 bp+1 . In Regime (ii) (2λ1 λ2 < b < λ1 ), Lemma 2.2(ii) reduces to
rank-one (22):
√
p
≥
• If 4ab(1 − t) ≤ 1/2, then λ1 − λ2 = 1 − 4ab(1 − t) ≥ 1/ 2 and λ2 = √2ab(1−t)
1+ 1−4ab(1−t)
√
√
ab(1 − t), so the numerator is at most 2 2 (ab)p+1 (1 − t)p+1/2 ≤ 2 2 bp+1 (as a ≤ 1,
1 − t ≤ 1, and p + 1/2 > 0).
√

2
• If 4ab(1 − t) > 1/2, then λ2 > 1−1/
> 81 and b ≥ ab(1 − t) > 18 . By the Mean Value
2
λp −λp

< |p| 81−p , while 2ab t(1 − t) ≤ 1/4, so the numerator is at
Theorem λ21 −λ21 ≤ |p| λp−1
2
most 14 |p| 81−p = 2|p| 8−p < 2|p| 8−p (8b)p+1 = 16|p| bp+1 < 8 bp+1 (as |p| < 1/2).
p

Combining both regimes yields the uniform finite bound c∗2 (p) ≤ 8(p+1)
1−2p < ∞ for all p ∈
(−1/2, 0).
Part (b). Take the 2 × 2 rank-one pair (A0 , B0 ) with a0 = b0 = 1/2 √and t = 1/4, so
A0 + B0 has eigenvalues λ1 = 34 and λ2 = 14 , and ∥[B0 , f (4u(A0 + B0 ))]∥1 = 43 |f (3u) − f (u)|.
Given a sequence um → 0+ realizing lim supu→0+ |f (3u) − f (u)| = +∞, set km = ⌊1/(4um )⌋,
so 4km um ∈ (1 − 4um , 1]. Form the km -fold direct sum of (4um A0 , 4um B0 ) in dimension 2km ,
and if 4km um < 1, append a 1 × 1 commuting remainder block (1 − 4km um )|e0 ⟩⟨e0 | split equally
between A and B (omitting it when 4km um = 1) so that Tr A = Tr B = 1/2 exactly. The
denominator |F (1) − 2F (1/2)| > 0 is fixed, whereas the numerator equals
√
√
3
3
m→∞
km · 4um ·
f (3um ) − f (um ) >
(1 − 4um ) f (3um ) − f (um ) −−−−→ +∞,
4
4
proving that no finite dimension-independent constant exists.
x
Part (c). First consider the operator-monotone Bernstein family fλ (x) = x+λ
(λ > 0),
whose antiderivative is Fλ (x) = x − λ log(1 + x/λ), giving
Fλ (a + b) − Fλ (a) − Fλ (b) = λ log

(a + λ)(b + λ)
.
λ(a + b + λ)

For d = 2 rank-one matrices with a = b = 1/2 and overlap t = 1 − x (x ∈ (0, 1)), λ1 + λ2 = 1
and λ1 λ2 = x/4, so
fλ (λ1 ) − fλ (λ2 )
λ
λ
=
=
.
λ1 − λ2
(λ1 + λ)(λ2 + λ)
λ(λ + 1) + x/4
√
√
2λ x(1−x)
x(1−x)
Setting c := 4λ(λ + 1), (22) yields ∥[B, fλ (A + B)]∥1 =
.
Maximizing
c+x
c+x
c
over x ∈ (0, 1) at x∗ = 2c+1
gives √ 1
. Since c(c + 1) = 4λ(λ + 1)(2λ + 1)2 (Lean:
2

c(c+1)

resolvent_rank1_factorization), we obtain ∥[B, fλ (A + B)]∥1 =

λ
√

2(2λ+1)

(1/2+λ)2

λ(λ+1)

. Dividing
2

1
by Fλ (1) − 2Fλ (1/2) = λ log λ(1+λ) yields (17). Writing w := 4λ(λ+1)
> 0, we have (1/2+λ)
λ(1+λ) =

1 + w and 2(2λ + 1) λ(λ + 1) =
p

√

√

1+w
w , so the right-hand side of (17) equals

w
>1
1 + w log(1 + w)
19

(∀w > 0),


w
by the strict inequality log(1 + w) < √1+w
(whose difference vanishes at w = 0 and has
√

√

2

1+w−1)
w
1
1
+
√
derivative − (2(1+w)
→ +∞.
3/2 < 0). As λ → 0 , w ∼ 4λ → ∞, giving log w ∼
2 λ log(1/(4λ))

Now observe the scaling identity fλ (x) = f1 (x/λ) and Fλ (x) = λF1 (x/λ) for the single
x
1
function f1 (x) = 1+x
: rescaling (A, B) 7→ (λ−1 A, λ−1 B) (so Tr A = Tr B = 2λ
) multiplies both
numerator and denominator by λ−1 and leaves the ratio identical. Letting λ → 0+ therefore
yields c∗2 (x/(1 + x)) = +∞ already for the single operator-monotone function f1 in d = 2.
Second, consider the concave increasing hinge hs (x) = min(x, s) with 0 < s < 1/2.
Its antiderivative is Hs (x) = x2 /2 for x ≤ s and Hs (x) = s2 /2 + s(x − s) for x ≥ s, so
Hs (1) − 2Hs (1/2) = s2 /2. Choosing d = 2 rank-one matrices with a = b = 1/2 andp
t = (1 − s)2
gives λ2 = s/2 < s < 1 − s/2 = λ1 , λ1 − λ2 = 1 − s,
√ hs (λ1 ) − hs (λ2 ) = s/2, and t(1 − t) =
s

s(2−s)

(1 − s) s(2 − s). By (22), ∥[B, hs (A + B)]∥1 =
, and dividing by s2 /2 yields (18):
4
√
2/s−1
→ +∞ as s → 0+ . By scaling hs (x) = s h1 (x/s) and Hs (x) = s2 H1 (x/s),
c∗2, Tr=1 (hs ) ≥
2
1
rescaling (A, B) 7→ (s−1 A, s−1 B) (with Tr A = Tr B = 2s
) leaves the ratio identical for the
single 1-Lipschitz concave increasing function h1 (x) = min(x, 1), yielding c∗2 (min(x, 1)) = +∞
in d = 2.
p

8

Formal Verification and Reproducibility

All computational and formal algebraic claims in this paper are backed by a three-layer
reproducible verification suite in the public MIT repository
https://github.com/lluiseriksson/audenaert-kittaneh-commutator-phase
v1.2.1):

(tag

1. Zero-float exact and 65-digit interval verifier (python/verify_zero_float.py):
Verified to have AST hygiene (0, 0, 0) (zero floating-point literals, zero float() calls,
zero floating-point numerical libraries). Uses exclusively fractions.Fraction, sympy
(including symbolic verification of ∂s R, ∂ss R, and ∂p log R), and 65-digit mpmath.iv interval arithmetic to certify the Lemma 2.2 dichotomy, the Leibniz/Euler bounds on (0, 1),
the variational extremizer µ∗ , the algebraic constants Q(3/2) and c∗sym (3), the global
unimodality (∂ss R ≤ −6.521 < 0) and Envelope MVT proof on [2, 5/2] × [0, 1] enclosing
(pc , tc ) in (13) with ∂p Rp (1/2, s2 ) ≥ 0.002559 > 0 across [plo , 5/2] × [slo , shi ], the asymptotic constant (2e)−1/2 , and the single-function blowup tables for x/(1 + x) and min(x, 1),
emitting deterministic outward-rounded enclosures in artifacts/certificates.json.
2. Independent test suite (tests/test_commutator_phase.py): 44 automated tests
executed under pytest -W error, independently validating the Fractional Operator
Layer Cake Identity (4) by high-resolution quadrature across d = 2, 3, 4, the Tsallis
mixing derivative (7), the Lemma 2.2 boundary including the λ2 < b < 2λ1 λ2 regime,
the rank-one operator bound (9) and extremizer µ∗ , the dominant-eigenvalue bound (31),
all witnesses including c∗ (3) ≤ 8/7, direct-sum blowup in d = 2k, single-function blowup
at unnormalized traces, and strict enclosure integrity.
3. Pure-Init Lean 4.36.0 formalization of algebraic cores: The standalone module AudenaertKittanehCommutator.lean (in lean/) compiles under lake build and lean
-DwarningAsError=true with zero sorry, zero warnings, zero Mathlib imports, and only
standard Lean axioms (propext, Classical.choice, Quot.sound, with all integer arithmetic
certificates completely axiom-free). It formalizes 30 theorems over Int covering the
cleared-denominator polynomial identities (for rational p = n/D) and exact integer arithmetic inequalities underlying our proofs (while the operator-theoretic and real-analytic
arguments are proved in Sections 2–7 and checked via 65-digit interval arithmetic):
20


• variational discriminant and extremizer identities (variational_discriminant_nonneg,
variational_discriminant_sos, variational_extremizer_exact_identity);
• 2 × 2 PSD box intersection (qubit_psd_box_intersection), exact dichotomy (lemma22_
exact_dichotomy_signs), and dominant-eigenvalue splitting (dominant_eigenvalue_min_
bound);
• p = 3/2 witness (refutation_p_three_halves_algebraic), p = 3 rational witness
(refutation_p_three_rational_witness), and upper bound c∗ (3) ≤ 8/7 (c_star_three_
upper_eight_sevenths);
• the O(a2 ) completed square (asymptotic_o_a2_completed_square), Leibniz positivity
(leibniz_k1_pos, leibniz_k2_pos), and right-end Euler bound (euler_right_margin_pos);
• p = −1/2 certificates (neg_half_boundary_gt_six_fifths, neg_half_regime1_constant_
gap), resolvent factorization (resolvent_rank1_factorization), and concave hinge certificates (concave_hinge_obstruction_certs).
AI Disclosure. Computational exploration, formal Lean 4 proof engineering, and manuscript
drafting were conducted with Google Antigravity AI assistance under the mathematical
direction, verification standards, and final editorial responsibility of the author.

References
[1] K. M. R. Audenaert, Quantum skew divergence, J. Math. Phys. 55 (2014), 112202,
arXiv:1304.5935.
[2] K. M. R. Audenaert and F. Kittaneh, Problems and conjectures in matrix and operator
inequalities, Banach Center Publ. 112 (2017), 15–31, arXiv:1201.5232.
[3] S. Bravyi, Upper bounds on entangling rates of bipartite Hamiltonians, Phys. Rev. A 76
(2007), 052319, arXiv:0704.0964.
[4] H.-C. Cheng and P.-C. Liu, Error exponents for quantum packing problems via an operator
layer cake theorem, preprint (2025/2026), arXiv:2507.06232.
[5] H.-C. Cheng, G. Gour, L. Lami, and P.-C. Liu, The operator layer cake theorem is
equivalent to Frenkel’s integral formula, preprint (2025), arXiv:2512.04345.
[6] P. E. Frenkel, Integral formula for quantum relative entropy implies data processing
inequality, Quantum 7 (2023), 1102, arXiv:2208.12194.
[7] C. Hirche and M. Tomamichel, Quantum Rényi and f -divergences from integral representations, Commun. Math. Phys. 405 (2024), 208, arXiv:2306.12343.
[8] M. Mariën, K. M. R. Audenaert, K. Van Acoleyen, and F. Verstraete, Entanglement rates
and the stability of the area law for the entanglement entropy, Commun. Math. Phys. 346
(2016), 35–73, arXiv:1411.0680.
[9] B. Simon, Trace Ideals and Their Applications, 2nd ed., Mathematical Surveys and
Monographs 120, American Mathematical Society, Providence, RI, 2005.
[10] A. Stottmeister, Sharp quantum entropy mixing rates and the operator layer cake theorem,
preprint (September 2026), arXiv:2609.39814.
[11] K. Van Acoleyen, M. Mariën, and F. Verstraete, Entanglement rates and area laws, Phys.
Rev. Lett. 111 (2013), 170501, arXiv:1304.5931.
21


[12] A. Vershynina, Entanglement rates for Rényi, Tsallis, and other entropies, J. Math. Phys.
60 (2019), 022201, arXiv:1803.07117.

22
