# Trace-Inverse Lyapunov Invariants, Coupled Riccati Enclosures, Schur-Spectral Stein Lower Bounds, and Optimal Liouville-Wazewski Floquet Envelopes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6CSC54CQEH93GBK2/](https://airr.science/papers/ARR-2026-6CSC54CQEH93GBK2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6CSC54CQEH93GBK2/ARR-2026-6CSC54CQEH93GBK2-v1.pdf](https://airr.science/papers/ARR-2026-6CSC54CQEH93GBK2/ARR-2026-6CSC54CQEH93GBK2-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6CSC54CQEH93GBK2` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Dynamical systems, Differential equations
- **Keywords:** Lyapunov equation, algebraic Riccati equation, Stein equation, Hurwitz stability, Floquet exponents, Hill oscillator, Mathieu stability, Wazewski inequality
- **AIRR-RATING-1.4 Screening:** 3.13/10 (3★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731644](https://doi.org/10.5281/zenodo.24731644) · **ARK:** [ark:/77985/a1arr20266csc54cqeh93gbk2.v1](https://n2t.net/ark:/77985/a1arr20266csc54cqeh93gbk2.v1)

## How to Cite

> Lluis Eriksson (2026). Trace-Inverse Lyapunov Invariants, Coupled Riccati Enclosures, Schur-Spectral Stein Lower Bounds, and Optimal Liouville-Wazewski Floquet Envelopes. AIRR.SCIENCE, ARR-2026-6CSC54CQEH93GBK2 (v1). https://airr.science/papers/ARR-2026-6CSC54CQEH93GBK2/ https://doi.org/10.5281/zenodo.24731644

```bibtex
@article{arr_2026_6csc54cqeh93gbk2,
  author  = {Lluis Eriksson},
  title   = {{Trace-Inverse Lyapunov Invariants, Coupled Riccati Enclosures, Schur-Spectral Stein Lower Bounds, and Optimal Liouville-Wazewski Floquet Envelopes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6CSC54CQEH93GBK2 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6CSC54CQEH93GBK2/},
  doi     = {10.5281/zenodo.24731644},
}
```

## Abstract

We establish four self-contained, non-asymptotic theorems in linear dynamical systems, algebraic Lyapunov and Riccati equations, and periodic Floquet stability theory: (1) exploiting the skew-invariant identity Tr(P^{-1}Q) = -2 Tr(A) to prove the universal Lyapunov floor Tr(P) >= (Tr Q^{1/2})^2 / (-2 Tr A) for every Hurwitz A and an exact chord-Jensen sandwich tightening classical bounds by 10.11x in width and 9.17x on the upper bound; (2) coupling the exact CARE trace identity s Tr(P) - q Tr(P^{-1}) = 2 Tr(A) with quadratic eigenvalue bounds to narrow n[p_min, p_max] by 4.25x-9.05x; (3) a Schur-spectral discrete Stein-Lyapunov floor Tr(P) >= (Tr Q^{1/2})^2 / (n - sum |lambda_i(A)|^2) valid even when ||A||_2 > 1 (5.26x-6.51x tighter); and (4) an optimal root-mean-square Liouville-Wazewski Floquet envelope certifying global exponential stability of damped Hill/Mathieu oscillators at exact parametric resonance (chi_1 <= -0.0829 vs raw Wazewski +3.666).

## Full Text

Trace-Inverse Lyapunov Invariants, Coupled Riccati
Enclosures, Schur-Spectral Stein Lower Bounds, and
Optimal Liouville–Wa˙zewski Floquet Envelopes
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
November 30, 2026
Abstract
We establish four self-contained, non-asymptotic theorems in linear dynamical systems, algebraic
Lyapunov and Riccati equations, and periodic Floquet stability theory. First, exploiting the skew-
invariant identity Tr(P −1Q) = −2 Tr(A) for the continuous-time algebraic Lyapunov equation
A⊤P + PA = −Q, we prove the universal lower bound Tr(P) ≥(Tr Q1/2)2/(−2 Tr A) for every
Hurwitz matrix A (without dissipativity assumptions) and, for strictly dissipative matrices (H =
A+A⊤
2
≺0, Q = I), the exact chord–Jensen sandwich
n2
−2 Tr A ≤Tr(P) ≤n(µmax(A)+µmin(A))−Tr A
−2µmax(A)µmin(A)
,
tightening classical extremal bounds by 10.11× in width and 9.17× on the upper bound regardless
of non-normal skew coupling. Second, for the continuous-time algebraic Riccati equation A⊤P +
PA −PSP + Q = 0 (S = sI, Q = qI), coupling the exact trace identity s Tr(P) −q Tr(P −1) =
2 Tr(A) with quadratic eigenvalue bounds [plb, pub] yields a closed-form two-sided trace sandwich
narrowing n[plb, pub] by 4.25×–9.05× on unstable anisotropic systems. Third, via Schur’s inequality
on P 1/2AP −1/2, we prove the discrete-time Stein–Lyapunov floor Tr(P) ≥(Tr Q1/2)2/(n −
Pn
i=1 |λi(A)|2) valid for every Schur-stable matrix A even when ∥A∥2 > 1, improving trivial
floors by 5.26×–6.51×.
Fourth, combining the Liouville damping shift y(t) = e−ζtz(t) with
the optimal root-mean-square energy metric α∗=
p
(˜ω2
min + ˜ω2max)/2 establishes a closed-form
Floquet-exponent envelope for underdamped Hill/Mathieu oscillators certifying global exponential
stability even at exact parametric resonance (χ1 ≤−0.0829 < 0 versus raw Euclidean Wa˙zewski
+3.666).
Keywords: Lyapunov equation; algebraic Riccati equation; Stein equation; Hurwitz stability; Floquet
exponents; Hill oscillator; Mathieu stability; Wa˙zewski inequality.
1
Introduction
Quantitative stability analysis of linear and periodic dynamical systems relies on non-asymptotic
bounds for solutions of continuous-time Lyapunov equations [3], algebraic Riccati equations [4],
discrete-time Stein equations, and Floquet exponents of time-varying linear ODEs [1, 5]. Standard
extremal bounds replacing all modes by worst-case logarithmic norms µ(A) or discarding trace
invariants become severely conservative whenever decay rates span multiple scales or systems are
non-normal.
Sections 2–5 establish four elementary, self-contained theorems (Theorems 2.1–5.1) tightening each
classical enclosure in closed form. Section 6 reports deterministic verification benchmarks (Table 1,
Figures 1–2), and Section 7 delineates scope and extensions.
2
Trace-Inverse Invariant and Chord–Jensen Lyapunov Sandwich
Let A ∈Rn×n (n ≥2) be Hurwitz (Re λi(A) < 0 for all i) and let Q ∈Sn
++ be symmetric
positive definite, so the continuous-time algebraic Lyapunov equation A⊤P + PA = −Q admits
1


a unique solution P ∈Sn
++.
Write the symmetric part H :=
A+A⊤
2
with extremal eigenvalues
µmin(A) := λmin(H) ≤µmax(A) := λmax(H) and skew part K := A−A⊤
2
.
Theorem 2.1 (Universal Trace-Inverse Floor and Chord–Jensen Lyapunov Sandwich). Let A ∈Rn×n
be Hurwitz and P ≻0 solve A⊤P + PA = −Q (Q ≻0).
(a) Exact skew-invariant trace identity and universal floor. For EVERY Hurwitz A (even
when H ̸≺0) and every Q ≻0, Tr(P −1Q) = −2 Tr(A) identically, and consequently
Tr(P) ≥
Tr(Q1/2)
2
−2 Tr(A) .
(1)
(b) Exact chord–Jensen sandwich under dissipativity. If H ≺0 (µmin(A) ≤µmax(A) < 0)
and Q = I, then λi(P) ∈

1
−2µmin(A),
1
−2µmax(A)

for all i, and
n
−2µmin(A) ≤
n2
−2 Tr(A) ≤Tr(P) ≤n
µmax(A) + µmin(A)

−Tr(A)
−2 µmax(A) µmin(A)
≤
n
−2µmax(A), (2)
with exact attainment of the upper bound whenever A is normal with σ(H) ⊆{µmin(A), µmax(A)}.
Proof. Part (a). Left-multiplying A⊤P + PA = −Q by P −1 and taking traces gives Tr(P −1Q) =
−Tr(P −1A⊤P +A) = −Tr(A⊤)−Tr(A) = −2 Tr(A) > 0. Applying Cauchy–Schwarz to the Frobenius
inner product ⟨P 1/2, P −1/2Q1/2⟩F yields Tr(Q1/2) = Tr(P 1/2P −1/2Q1/2) ≤∥P 1/2∥F ∥P −1/2Q1/2∥F =
p
Tr(P) Tr(P −1Q) =
p
Tr(P) (−2 Tr A), and squaring proves (1).
Part (b). For any unit eigenvector v of P with eigenvalue p > 0, v⊤(A⊤P +PA)v = 2p v⊤Hv = −1
(since v⊤Kv = 0), so p =
1
−2v⊤Hv ∈

1
−2µmin(A),
1
−2µmax(A)

(since −2µmin(A) ≥−2µmax(A) > 0,
cf. [3]). Setting xi := λi(P)−1 ∈[x1, x2] := [−2µmax(A), −2µmin(A)] ⊂(0, ∞), Part (a) states
Pn
i=1 xi = −2 Tr(A). Because x 7→1
x is strictly convex on [x1, x2], it lies below its chord x1+x2−x
x1x2
on
[x1, x2] (with equality at x ∈{x1, x2}). Summing
1
xi ≤x1+x2−xi
x1x2
over i = 1, . . . , n yields
Tr(P) =
n
X
i=1
1
xi
≤n(x1 + x2) −(−2 Tr A)
x1x2
= n
µmax(A) + µmin(A)

−Tr(A)
−2 µmax(A) µmin(A)
,
while Tr(A) ∈[nµmin(A), nµmax(A)] implies both outer comparisons in (2).
3
Coupled Trace-Inverse Enclosure for Algebraic Riccati Equations
Consider the continuous-time algebraic Riccati equation (CARE) A⊤P + PA −PSP + Q = 0
with A ∈Rn×n (not necessarily Hurwitz), S ∈Sn
++, and Q ∈Sn
++, admitting a unique symmetric
positive-definite stabilizing solution P ∈Sn
++ [4].
Theorem 3.1 (Two-Sided CARE Eigenvalue and Coupled Trace-Inverse Sandwich). Let P ≻0 be
the unique stabilizing solution of A⊤P + PA −PSP + Q = 0 (S, Q ≻0), and define ϕ(h, s, q) :=
h+√
h2+sq
s
> 0.
(a) Eigenvalue sandwich. Every eigenvalue of P obeys
plb := ϕ
µmin(A), λmax(S), λmin(Q)

≤λmin(P)
≤λmax(P) ≤ϕ
µmax(A), λmin(S), λmax(Q)

=: pub.
(3)
(b) Coupled trace-inverse sandwich. When S = sI and Q = qI (s, q > 0), s Tr(P)−q Tr(P −1) =
2 Tr(A) identically, and
n plb ≤Tr(A) +
p
(Tr A)2 + n2sq
s
≤Tr(P) ≤
2 Tr(A) + qn(plb+pub)
plbpub
s +
q
plbpub
≤n pub.
(4)
2


Proof. Part (a).
For any unit eigenvector v of P with eigenvalue p > 0, taking the quadratic
form of the CARE gives p2(v⊤Sv) −2p(v⊤Hv) −v⊤Qv = 0, whose unique positive root is p =
ϕ(v⊤Hv, v⊤Sv, v⊤Qv). Because ϕ(h, s, q) =
q
√
h2+sq−h is strictly increasing in h and q and strictly
decreasing in s, substituting the extremal Rayleigh bounds v⊤Hv ∈[µmin(A), µmax(A)], v⊤Sv ∈
[λmin(S), λmax(S)], and v⊤Qv ∈[λmin(Q), λmax(Q)] proves (3).
Part (b). Left-multiplying A⊤P + PA −sP 2 + qI = 0 by P −1 and taking traces gives 2 Tr(A) −
s Tr(P)+q Tr(P −1) = 0. For the lower bound, Cauchy–Schwarz Tr(P −1) ≥n2/ Tr(P) gives s Tr(P)−
qn2/ Tr(P) ≥2 Tr(A), which solves to the middle-left inequality in (4).
For the upper bound,
convexity of p 7→p−1 on [plb, pub] gives Tr(P −1) ≤n(plb+pub)−Tr(P)
plbpub
; substituting into s Tr(P) =
2 Tr(A) + q Tr(P −1) and solving linearly for Tr(P) yields the middle-right inequality in (4). The outer
inequalities follow from splb −q/plb = 2µmin(A) ≤2
n Tr(A) ≤2µmax(A) = spub −q/pub.
4
Schur-Spectral Discrete Stein–Lyapunov Trace Lower Bound
Let A ∈Rn×n be Schur-stable (ρ(A) := maxi |λi(A)| < 1) and Q ∈Sn
++, so the discrete-time Stein–
Lyapunov equation P −A⊤PA = Q has the unique solution P = P∞
k=0(Ak)⊤QAk ∈Sn
++. Classical
singular-value lower bounds Tr(P) ≥
n
1−σmin(A)2 (for Q = I) degenerate toward the trivial floor n on
non-normal or singular matrices where σmin(A) is small while ∥A∥2 ≥1 prevents contractive upper
bounds.
Theorem 4.1 (Exact Schur-Spectral Discrete Stein–Lyapunov Trace Floor). For EVERY Schur-stable
matrix A ∈Rn×n (including non-normal matrices with ∥A∥2 ≥1) and every Q ∈Sn
++, the unique
solution P ≻0 of P −A⊤PA = Q satisfies
Tr(P −1Q) ≤n −
n
X
i=1
|λi(A)|2
and
Tr(P) ≥
Tr(Q1/2)
2
n −Pn
i=1 |λi(A)|2 ,
(5)
with exact equality when Q = qI and A is normal with constant eigenvalue modulus |λi(A)| ≡ρ.
Proof. Conjugating P −A⊤PA = Q by P −1/2 yields I −B⊤B = P −1/2QP −1/2 ≻0, where B :=
P 1/2AP −1/2 is similar to A and therefore has identical eigenvalues λ1(A), . . . , λn(A). By Schur’s
inequality [2], Tr(B⊤B) = ∥B∥2
F ≥Pn
i=1 |λi(B)|2 = Pn
i=1 |λi(A)|2. Taking traces gives Tr(P −1Q) =
Tr(P −1/2QP −1/2) = n −Tr(B⊤B) ≤n −Pn
i=1 |λi(A)|2 (strictly positive since |λi(A)| < 1). Applying
Cauchy–Schwarz (Tr Q1/2)2 ≤Tr(P) Tr(P −1Q) proves (5).
5
Optimal Liouville–Wa˙zewski Floquet Envelope for Damped Hill
Oscillators
Consider the T-periodic damped Hill oscillator [5]
¨y(t) + 2ζ ˙y(t) + ω(t)2 y(t) = 0,
(6)
where ζ > 0 is the damping rate and ω(t)2 is continuous, T-periodic, and strictly underdamped:
˜ω(t)2 := ω(t)2 −ζ2 ∈[˜ω2
min, ˜ω2
max] with 0 < ˜ωmin ≤˜ωmax. Let χ1 ≥χ2 be its two Floquet Lyapunov
exponents (χj := 1
T ln |ρj|, where ρ1, ρ2 are the eigenvalues of the monodromy matrix Φ(T, 0)).
Theorem 5.1 (Optimal RMS Liouville–Wa˙zewski Floquet Envelope). Under the underdamped
hypotheses above, set α∗:=
q
˜ω2
min+˜ω2max
2
> 0. Then the Floquet exponents χ1 ≥χ2 of (6) satisfy
χ1 + χ2 = −2ζ and the exact symmetric two-sided envelope
−ζ −∆int ≤χ2 ≤−ζ ≤χ1 ≤−ζ + ∆int ≤−ζ + ˜ω2
max −˜ω2
min
4 α∗
≤−ζ + ˜ωmax −˜ωmin
2
,
(7)
3


Table 1: Quantitative comparison of Theorems 2.1–5.1 against classical baselines (SEED = 20262400;
Lyapunov/Stein use Q = I, CARE uses S = I, Q = I; zero violations across all checks).
Theorem
Benchmark Configuration
Classical Baseline
Our Sharp Bound
Tightening / Cert.
Thm. 2.1 (Lyap.)
n = 10: 1 slow (−0.1) + 9 fast (−10), skew 2.0
[0.500, 50.00]
[0.555, 5.450] (ex. 1.138) 10.11× w. / 9.17× ub
Thm. 2.1 (Lyap.)
n = 10: 1 slow (−0.1) + 9 fast (−10), normal
[0.500, 50.00]
[0.555, 5.450] (ex. 5.450)
Exact ub (9.17×)
Thm. 3.1 (CARE)
n = 8, S = Q = I: 1 unst. (+4) + 7 damp. (−2)
[1.889, 64.98]
[2.806, 9.776] (ex. 7.932)
9.05× narrower
Thm. 3.1 (CARE)
n = 8, S = Q = I: 2 unst. (+3) + 6 damp. (−4)
[0.985, 49.30]
[1.698, 13.06] (ex. 11.37)
4.25× narrower
Thm. 4.1 (Stein)
n = 10, Q = I normal (ρ = 0.92, ex. 65.104)
≥10.0 (trivial n)
≥65.104 (exact)
6.51× sharper lb
Thm. 4.1 (Stein)
n = 10, Q = I Jordan-pert. (ρ = 0.90, ∥A∥2 = 1.24)
≥10.0 / 14.82 (σmin)
≥52.632
5.26× / 3.55× lb
Thm. 5.1 (Mathieu) ω0 = 3, ε = 2.5, ζ = 0.35, Ω= 6 (χ1 = −0.142)
χ1 ≤+3.666 (raw Wa˙z.)
[−0.617, −0.0829]
Certified stable
Thm. 5.1 (Mathieu) ω0 = 4, ε = 4.0, ζ = 0.40, Ω= 8 (χ1 = −0.150)
χ1 ≤+7.111 (raw Wa˙z.)
[−0.720, −0.0801]
Certified stable
where
∆int := 1
2T
Z T
0


α∗−˜ω(t)2
α∗


 dt =
1
2Tα∗
Z T
0


˜ω2
min + ˜ω2
max
2
−˜ω(t)2


 dt.
(8)
In particular, (6) is globally exponentially stable (χ1 < 0) for EVERY modulation frequency Ω=
2π/T (including exact parametric resonance) whenever ∆int < ζ (and unconditionally whenever
˜ωmax −˜ωmin < 2ζ).
Proof. Apply the Liouville damping substitution y(t) = e−ζtz(t), which transforms (6) identically into
the undamped Hill equation ¨z + ˜ω(t)2z = 0. Its monodromy matrix Ψ(T, 0) satisfies det Ψ(T, 0) = 1
(Liouville’s theorem), so the Floquet exponents of (6) satisfy χ1 + χ2 = −2ζ and χj = −ζ + ˜χj, where
˜χ1 = −˜χ2 ≥0 are the Floquet exponents of ¨z + ˜ω(t)2z = 0. For any scaling parameter α > 0, set
w(t) := (αz(t), ˙z(t))⊤, which solves ˙w(t) = Bα(t)w(t) with Bα(t) :=
0
α
−˜ω(t)2/α 0

. The symmetric
part of Bα(t) is 1
2(Bα(t) + Bα(t)⊤) = 1
2
α −˜ω(t)2
α
 0 1
1 0

, whose exact eigenvalues are ±1
2


α −˜ω(t)2
α


.
By Wa˙zewski’s inequality [1],
∥w(T)∥2 ≤∥w(0)∥2 exp
1
2
Z T
0


α −˜ω(t)2
α


 dt

∀w(0) ∈R2.
Iterating over m periods and taking
1
mT ln(·) as m →∞gives ˜χ1 ≤
1
2T
R T
0 |α −˜ω(t)2/α| dt for every
α > 0. Because α 7→sup˜ω∈[˜ωmin,˜ωmax] |α−˜ω2/α| = max(α−˜ω2
min/α, ˜ω2
max/α−α) is uniquely minimized
where both branches coincide, namely 2(α∗)2 = ˜ω2
min + ˜ω2
max, setting α = α∗gives ˜χ1 ≤∆int and,
pointwise at every t,
1
2


α∗−˜ω(t)2
α∗


 ≤˜ω2
max −˜ω2
min
4 α∗
= ˜ωmax −˜ωmin
2
·
˜ωmax + ˜ωmin
q
2(˜ω2
min + ˜ω2max)
≤˜ωmax −˜ωmin
2
,
since (˜ωmax + ˜ωmin)2 ≤2(˜ω2
min + ˜ω2
max). Averaging over [0, T] proves (7)–(8).
6
Deterministic Numerical Verification and Benchmarks
All four theorems were verified in a deterministic Python suite (SEED = 20262400) passing four
automated pytest modules with zero violations across 200 random Hurwitz/dissipative Lyapunov
instances plus three n = 10 non-normal benchmarks, 100 random CARE systems (including unstable
A) plus three n = 8 anisotropic benchmarks, 150 random Schur-stable discrete Stein systems plus
three n = 10 benchmarks (including ∥A∥2 = 1.239 > 1), and high-precision monodromy integrations
(rtol=1e-11) of damped Mathieu oscillators ¨y + 2ζ ˙y + (ω2
0 + ε cos(Ωt))y = 0. Figures 1–2 and Table 1
summarize the results.
7
Scope, Limitations, and Concluding Remarks
Each theorem operates within transparent structural boundaries:
4


0
10
20
30
40
50
Lyapunov solution trace Tr(P) (n = 10, Q = I)
1 slow+9 fast
(skew=2.0)
1 slow+9 fast
(normal)
Geometric
(skew=1.5)
(a) Continuous Lyapunov trace enclosures
Classical [n/(−2μmin ), n/(−2μmax )]
Thm. 2.1 chord–Jensen (10.1 × )
Exact Tr(P)
0
10
20
30
40
50
60
CARE trace Tr(P) (n = 8, S = I, Q = I)
1 unst. (+4)
+7 damp. (-2)
2 unst. (+3)
+6 damp. (-4)
Graded
[-5..+3]
(b) Continuous Riccati trace enclosures
Classical n[plb, pub]
Thm. 3.1 coupled trace (9.05 × )
Exact Tr(P)
Figure 1:
(a) Continuous Lyapunov trace enclosures (Theorem 2.1, Q = I) versus classical
[n/(−2µmin), n/(−2µmax)] (10.11× narrower on 1-slow + 9-fast non-normal systems).
(b) Cou-
pled CARE trace enclosures (Theorem 3.1, S = I, Q = I) versus n[plb, pub] (9.05× narrower on
unstable anisotropic systems).
Normal
(ρ = 0.92)
Jordan-pert.
(‖A‖2 = 1.24)
Mixed modes
(‖A‖2 = 1.10)
0
10
20
30
40
50
60
70
Lower bound on Tr(P) (n = 10, Q = I)
(a) Discrete Stein–Lyapunov trace lower bounds
Trivial floor Tr(Q) = n
σmin  floor n/(1 −σ2
min )
Thm. 4.1 Schur floor (5.3–6.5 × )
0
1
2
3
4
5
6
7
Parametric modulation amplitude ε (ω0 = 3, ζ = 0.35)
−1.0
−0.5
0.0
0.5
Floquet Lyapunov exponents χ1, χ2
(b) Damped Mathieu Floquet envelope (raw Wazewski = +3.67)
Thm. 5.1 sup-bound −ζ + ( ̃ωmax −
̃ωmin )/2
Thm. 5.1 RMS integral upper bound
Exact Floquet χ1 (Ω = 2ω0)
Exact Floquet χ2
Thm. 5.1 RMS integral lower bound
Figure 2: (a) Discrete Stein–Lyapunov Schur-spectral trace floor (Theorem 4.1, Q = I) versus trivial
n and σmin floors (5.26×–6.51× sharper, valid even when ∥A∥2 = 1.24 > 1). (b) Damped Mathieu
Floquet exponents at parametric resonance (Ω= 2ω0 = 6, ζ = 0.35) versus Theorem 5.1’s RMS
Liouville–Wa˙zewski envelope (certifying stability where raw Euclidean Wa˙zewski yields +3.67).
1. Dissipativity versus general Hurwitz stability (Theorem 2.1). While the universal
lower bound (1) holds for every Hurwitz matrix A, the chord upper bound in (2) requires strict
dissipativity H ≺0 (or a prior similarity transform TAT −1 making the symmetric part negative
definite).
2. General non-scalar CARE weights (Theorem 3.1). Part (a) holds for arbitrary S, Q ≻
0, while Part (b) specializes to S = sI, Q = qI; for general S, Q ≻0, replacing (s, q) by
(λmin(S), λmax(Q)) and (λmax(S), λmin(Q)) yields analogous inequalities at wider margins.
3. Overdamped and multi-DOF Hill systems (Theorem 5.1). Theorem 5.1 treats scalar
underdamped oscillators (˜ω(t)2 > 0); extending the optimal RMS scaling to coupled d-DOF
damped Hill systems ¨y+2ζ ˙y+K(t)y = 0 requires working with the shifted stiffness eK(t) := K(t)−
ζ2I ≻0 and selecting a constant metric M ≻0 minimizing supt ∥M1/2 −M−1/2 eK(t)M−1/2∥2,
where non-commutativity of eK(t) across t prevents a direct scalar minimax formula.
5


Reproducibility and Code Availability
The complete deterministic verification suite (Python code, pytest tests, figure scripts, and results.json)
is available under the MIT License at:
https://github.com/lluiseriksson/dynamical-lyapunov-riccati-floquet.
References
[1] W. A. Coppel, Stability and Asymptotic Behavior of Differential Equations, D. C. Heath, Boston,
MA, 1965.
[2] R. A. Horn and C. R. Johnson, Matrix Analysis, 2nd ed., Cambridge University Press, Cambridge,
2013.
[3] W. H. Kwon, Y. S. Moon, and S. C. Ahn, “Bounds in algebraic Riccati and Lyapunov equations:
a survey and some new results,” International Journal of Control, vol. 64, no. 3, pp. 377–389,
1996.
[4] P. Lancaster and L. Rodman, Algebraic Riccati Equations, Oxford University Press, Oxford,
1995.
[5] W. Magnus and S. Winkler, Hill’s Equation, Interscience Tracts in Pure and Applied Mathematics,
vol. 20, Wiley, New York, 1966.
6
