# Ratio Monotonicity for a Killed von Mises Bridge: Exact Bridge Structure, Sharp TP2 Threshold, Certified Negative Couplings, Single-Bessel Reduction, and a Two-Scale Closure Map

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1FPFA1TSMY9M3T9S/](https://airr.science/papers/ARR-2026-1FPFA1TSMY9M3T9S/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1FPFA1TSMY9M3T9S/ARR-2026-1FPFA1TSMY9M3T9S-v2.pdf](https://airr.science/papers/ARR-2026-1FPFA1TSMY9M3T9S/ARR-2026-1FPFA1TSMY9M3T9S-v2.pdf)
- **AIRR Identifier:** `ARR-2026-1FPFA1TSMY9M3T9S` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, modified Bessel functions, ratio monotonicity, killed von Mises bridge, total positivity, lattice gauge theory, Amos-Segura bound, Neumann addition theorem, outward-rounded interval arithmetic, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.57/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261fpfa1tsmy9m3t9s.v2](https://n2t.net/ark:/77985/a1arr20261fpfa1tsmy9m3t9s.v2)

## How to Cite

> Lluis Eriksson (2026). Ratio Monotonicity for a Killed von Mises Bridge: Exact Bridge Structure, Sharp TP2 Threshold, Certified Negative Couplings, Single-Bessel Reduction, and a Two-Scale Closure Map. AIRR.SCIENCE, ARR-2026-1FPFA1TSMY9M3T9S (v2). https://airr.science/papers/ARR-2026-1FPFA1TSMY9M3T9S/

```bibtex
@article{arr_2026_1fpfa1tsmy9m3t9s,
  author  = {Lluis Eriksson},
  title   = {{Ratio Monotonicity for a Killed von Mises Bridge: Exact Bridge Structure, Sharp TP2 Threshold, Certified Negative Couplings, Single-Bessel Reduction, and a Two-Scale Closure Map}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1FPFA1TSMY9M3T9S (v2)},
  url     = {https://airr.science/papers/ARR-2026-1FPFA1TSMY9M3T9S/},
}
```

## Abstract

For beta > 0, let I_m = I_m(beta) denote the modified Bessel function of the first kind, and define a_m = I_m^2[(m-1)I_{m-1}^2 + (m+1)I_{m+1}^2], b_m = m I_m^4 (m >= 1), F_A(t) = sum_{m>=1} a_m sin(mt), F_B(t) = sum_{m>=1} b_m sin(mt), and E(t) = F_A(t)/(2 F_B(t)). We prove globally that F_B(t) > 0 on (0, pi) for all beta > 0 by two independent methods (strict kernel positivity and symmetric-decreasing Haar circle convolution), and we prove E'(t) < 0 on (0, pi) for 0 < beta <= 3 via a self-contained five-line Riccati barrier proof of the calibrated Amos-Segura bound rho_m(x) < x/(a + sqrt(a^2 + x^2)) (a = m + 1/2), exact Wronskian pair identities including the sum-of-squares floor T_{m,m+1}(t) = 4 sin(t) sum_{k=1}^m sin^2(kt), an exact rational small-beta proof on (0, 1/20], an explicit closed-form geometric tail-closure lemma, and dual outward-rounded interval certificates on [1/20, 3] (53 contiguous rational boxes verified both in AST-audited zero-float pure-integer 320-bit dyadic arithmetic and independently in 80-digit mpmath.iv). Structurally, E(t) = E_{omega_t}[cos psi] is the midpoint cosine expectation of a four-step killed von Mises bridge. We prove the sharp if-and-only-if TP_2 threshold that the killed step kernel q_1(u,t) is TP_2 on (0, pi)^2 if and only if 0 < beta <= 3/2, and certify four negative stochastic-monotonicity witnesses at beta = 20 (k = 1, 2, 3, 4; 26-digit agreement between 420-bit dyadic arithmetic and 120-digit mpmath.iv) ruling out every monotone full-path coupling. Via Neumann's addition theorem, F_B and E reduce to single-Bessel 2D integrals with an exact sum-of-squares saddle deficit, switched-off R = 0 corners, exact saddle cancellations yielding both O(beta^{-1}) terms of E and E' (with corrected two-term competition threshold beta > (4c_0^2+1)/(8c_0^3) <= 3*sqrt(2)/4), exact pi-endpoint telescoping and parity non-cancellation for c_3, and a quantified two-scale closure map for beta > 3 with candidate threshold beta_0 = 15. All 19 foundational algebraic, rational, and outward-rounding soundness theorems are machine-checked in standalone zero-Mathlib Lean 4.36.0.

## Full Text

--- Page 1 ---
Ratio Monotonicity for a Killed von Mises Bridge:
Exact Bridge Structure, Sharp TP2 Threshold, Certified Negative Couplings,
Single-Bessel Reduction, and a Two-Scale Closure Map
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 6, 2026
Abstract
For β > 0, let Im = Im(β) denote the modified Bessel function of the first kind, and define
am = I 2 m [ (m− 1)I 2 m−1 + (m + 1)I 2 m+1 ] , bm = mI 4 m (m≥ 1),
together with the real-analytic trigonometric series FA(t) = ∑ m≥1 am sin(mt), FB (t) =∑
m≥1 bm sin(mt), and E(t) = FA(t)/(2FB (t)). The global ratio-monotonicity problem arising
in a surface expansion for two-dimensional SU(2) lattice gauge theory asks whether, for
every β > 0: (i) FB (t) > 0 on (0,π), and (ii) E′(t) < 0 on (0,π). We prove (i) globally
by two independent methods (strict kernel positivity and symmetric-decreasing Haar circle
convolution), and we prove (ii) for 0 <β ≤ 3 by combining a self-contained weighted Turán-
type monotonicity proof (using an elementary five-line Riccati barrier proof of the calibrated
Amos–Segura bound ρm(x) <x/(a+
√
a2 + x2), a = m+1/2), exact Wronskian pair identities
including the sum-of-squares floor Tm,m+1(t) = 4 sin t∑m k=1 sin2(kt), an explicit closed-form
tail-closure lemma, an exact rational small-β proof on (0, 1/20], and a dual-implementation
outward-rounded interval certificate on [1/20, 3] (53 adaptive rational boxes verified both in
AST-audited zero-float pure-integer dyadic arithmetic with nested 200 → 320-bit refinement
and independently in mpmath.iv).
For the structural core, we establish exact identities showing that E(t) = Eωt[cos ψ] is
the midpoint cosine expectation of a four-step killed von Mises bridge. We prove the sharp
if-and-only-if TP2 threshold: the killed step kernel q1(u,t) is TP2 on (0,π)2 if and only
if 0 < β ≤ 3/2. At β = 20, four dual-certified negative witnesses (k = 1, 2, 3, 4, agree-
ing to 26 significant digits across pure-integer 420-bit dyadic arithmetic and mpmath.iv)
rule out every monotone full-path coupling. Via Neumann’s addition theorem, we re-
duce FB and E to two-dimensional integrals of a single Bessel kernel K = I1(2βR)/R
whose saddle deficit is an exact sum of two squares, whose R = 0 corner singularities
are switched off by bracket vanishing, and whose exact saddle cancellations yield both
O(β−1) asymptotic terms of E and E′ (with the corrected two-term competition threshold
β > (4c2 0 + 1)/(8c3 0) ≤ 3 √ 2/4). At the π-endpoint we prove exact telescoping and parity-
invariance identities for the cubic coefficient c3, forbidding cancellation between u = π/4 and
u = 3π/4, and we formulate a quantified two-scale closure map for β > 3 with candidate
threshold β0 = 15. All 19 foundational algebraic, rational, and outward-rounding soundness
theorems are machine-checked in standalone zero-Mathlib Lean 4.36.0 (0 sorry, 0 warnings,
0 native_decide, 0 custom axioms), and all reproducible artifacts are archived at https:
//github.com/lluiseriksson/killed-von-mises-bridge-ratio-monotonicity-v2 (tag
v1.0.1) and https://airr.science/papers/ARR-2026-1FPFA1TSMY9M3T9S/.
1 Introduction
This manuscript presents version 2 of AIRR record ARR-2026-1FPFA1TSMY9M3T9S (https://airr.
science/papers/ARR-2026-1FPFA1TSMY9M3T9S/), consolidating and upgrading the analytic,
1
AIRR.SCIENCE  ·  ARR-2026-1FPFA1TSMY9M3T9S v2  [Mathematical Physics]  6 Dec 2026

--- Page 2 ---
structural, and certified foundations of a two-part positivity problem arising as an analytic step
in a surface (character) expansion for two-dimensional SU(2) lattice gauge theory [5, 6]. We state
and analyze the problem purely in terms of modified Bessel functions and trigonometric series;
no physical consequence beyond the stated expansion is claimed.
Throughout, β > 0, Im = Im(β) (m∈ Z≥0) denotes the modified Bessel function of the first
kind [12, 9], and we define
am := I2 m [ (m− 1)I2 m−1 + (m + 1)I2 m+1 ] , bm := mI4 m (m≥ 1). (1)
Because Im(β) ≤ (β/2)m m! I0(β) decays super-exponentially in m, the series
FA(t) :=
∑
m≥1
am sin(mt), FB(t) :=
∑
m≥1
bm sin(mt), E(t) := FA(t) 2FB(t) (2)
are real-analytic on R (with E real-analytic wherever FB ̸= 0), and the Wronskian
W (t) := 2
(
F′ A(t)FB(t) −FA(t)F′ B(t) ) = 4FB(t)2E′(t) (3)
has the exact same sign as E′(t) wherever FB(t) ̸= 0.
Conjecture 1.1 (Global ratio monotonicity). For every β > 0:
(i) FB(t) > 0 for all t∈ (0,π);
(ii) E′(t) < 0 for all t∈ (0,π).
Part (i) is proved globally in Section 3 by two independent proofs. Part (ii) is proved for
0 <β ≤ 3 in Section 4 (analytically via exact rationals on (0, 1/20] and via dual outward-rounded
interval arithmetic on [1/20, 3]). For β > 3, the present paper establishes the exact probabilistic
bridge representation and sharp TP2 obstruction (Section 5), the single-Bessel reduction and
exact saddle cancellations (Section 6), the exact π-endpoint package (Section 7), and a quantified
two-scale closure map (Section 8), leaving β > 3 explicitly open here (see Remark 1.3 regarding
the separate companion archival record [3]).
Convention 1.2 (Epistemic trichotomy). Every mathematical assertion in this paper carries one
of three explicit status labels:
• Exact: a proved analytic or algebraic identity or inequality, independent of floating-point
arithmetic.
• Certified: a quantitative statement established by rigorous outward-rounded interval
arithmetic with explicit analytical tail bounds, nested precision refinement, and independent
confirmation by a second interval implementation.
• Verified: high-precision numerical evaluation with explicit precision rules and convergence
checks, not a proof. No verified statement is ever used as a hypothesis of an exact or
certified result.
Remark 1.3 (Relation to companion archival records). This version 2 supersedes version 1
of ARR-2026-1FPFA1TSMY9M3T9S by resolving every analytic, bibliographic, and reproducibility
defect identified in version 1’s screening assessments (including replacing the misquoted upper
bound in Appendix A with a self-contained Riccati barrier proof, correcting the factor-of-2
arithmetic slips in Lemma 4.3 and Section 8, upgrading the boundary TP2 limit into a sharp
if-and-only-if theorem, proving the explicit tail-closure bound for Theorem 4.5, and embedding
complete standalone Lean 4.36.0 and zero-float dyadic interval certificates). A separate archival
companion record [3] reports a hybrid analytic/interval global closure of Conjecture 1.1(ii) for
β > 3; independent replay of that companion record lies outside the scope of the present
self-contained manuscript.
2

--- Page 3 ---
2 Spectral Framework and Normalizations
Convention 2.1 (Normalizations). On (0,π), define the killed von Mises transition kernel q1,
the entry density s1, and the integral smoothing operator Q by
q1(u,v) := 2eβ cos u cos v sinh(β sin u sin v) = 4 ∑
m≥1
Im(β) sin(mu) sin(mv), (4)
s1(u) := β 2 sin ueβ cos u = ∑ m≥1 mIm(β) sin(mu), (5)
(Qf)(v) := 1 2π ∫ π 0 q1(v,u)f(u) du, (6)
so that Q sin(m·) = Im(β) sin(m·) for every m≥ 1.
Both closed forms (4)–(5) follow directly from the Jacobi–Anger generating identity eβ cos θ =
I0(β) + 2 ∑ m≥1 Im(β) cos(mθ) [9, §10.35]: differentiating in θ yields (5), while taking eβ cos(u−v) −
eβ cos(u+v) yields (4) via cos(m(u−v)) − cos(m(u + v)) = 2 sin(mu) sin(mv). Because q1(u,v) > 0
on (0,π)2 and s1(u) > 0 on (0,π), normalizing q1(u,v) by 2πI0(β) yields the sub-Markov transition
density on (0,π) of the von Mises walk killed on {0,π} (the reflection-killed von Mises walk on
the circle [8, 7]); all bridge laws ωt and ρ(k) t defined below are normalized probability densities
independent of this positive constant. By (1) and (6), FB = Q3s1. We also record the companion
functions
K2(ϕ) := I0
(
2β cos(ϕ/2)
)
, H(ψ) := β sin(ψ/2) I1
(
2β cos(ψ/2)
)
,
which govern the circle-convolution and single-Bessel reductions below.
3 Theorem A: Global Positivity of FB
Theorem 3.1 (Exact; global positivity of FB). For every β > 0 and every t∈ (0,π), FB(t) > 0.
First proof (kernel positivity). By Convention 2.1, Q sin(m·) = Im sin(m·) and s1(u) =∑
m≥1 mIm sin(mu), whence by uniform convergence of the super-exponentially decaying se-
ries,
(Q3s1)(t) = ∑
m≥1
mI4 m sin(mt) = FB(t).
Since s1(u) > 0 for all u ∈ (0,π) and q1(v,u) > 0 for all (v,u) ∈ (0,π)2, each application of
the integral operator Q maps strictly positive continuous functions on (0,π) to strictly positive
continuous functions on (0,π). Therefore FB(t) = (Q3s1)(t) > 0 pointwise on (0,π).
Second proof (symmetric-decreasing Haar circle convolution). Let K2(ϕ) = I0(2β cos(ϕ/2)) =∑
m∈Z Im(β)2eimϕ (the squared Graf addition identity [9, §10.23(ii)]), and let
P4(t) := (K2 ∗K2)(t) = 1 2π ∫ π −π K2(ϕ)K2(t−ϕ) dϕ = ∑ m∈Z Im(β)4eimt
denote the Haar-normalized circle convolution on T = R/(2πZ). Termwise differentiation
(justified by super-exponential decay) yields P′ 4(t) = −2 ∑ m≥1 mI4 m sin(mt) = −2FB(t), so
FB(t) = − 1 2 P′ 4(t).
Since I0 is strictly increasing on [0,∞) and cos(ϕ/2) is even and strictly decreasing in |ϕ| on
[0,π], the function K2 maps [−π,π] onto [1,I0(2β)] and admits the layer-cake representation
K2(ϕ) = 1 +
∫ I0(2β)
1
1Aλ(ϕ) dλ,
3

--- Page 4 ---
where for each λ∈ (1,I0(2β)) the superlevel set Aλ := {ϕ∈ [−π,π] : K2(ϕ) >λ} = (−a(λ),a(λ))
is a symmetric open arc whose half-length a(λ) ∈ (0,π) is continuous and strictly decreasing,
filling (0,π) onto. Because convolving any integrable function with the constant 1 yields a constant
(whose derivative vanishes), Fubini’s theorem gives
P4(t) = C0 + 1 2π ∫∫ (1,I0(2β))2 Φλ,µ(t) dλdµ, Φλ,µ(t) := ⏐⏐Aλ ∩ (t + Aµ) ⏐⏐,
where C0 = 1 + 2
∫I0(2β)
1
a(λ)
π dλ is independent of t and |·| denotes Lebesgue measure on T
(cf. [2]).
For any two centered arcs A = (−a,a) and B = (−b,b) with a,b∈ (0,π), the overlap function
t↦→|A∩ (t + B)| on (0,π) is piecewise linear and 1-Lipschitz: it equals min(2a, 2b) for t≤|a−b|,
decreases linearly with slope −1 on the open strict-decrease interval
I(a,b) :=
(
|a−b|, min(a + b, 2π−a−b)
)
,
and is constant for t≥ min(a + b, 2π−a−b). Fixing any t0 ∈ (0,π), the corner locus
N (t0) :=
{
(λ,µ) ∈ (1,I0(2β))2 : |a(λ) −a(µ)| = t0 or a(λ) + a(µ) ∈{t0, 2π−t0} }
is a finite union of graphs of monotone functions and therefore has two-dimensional Lebesgue
measure zero. For every (λ,µ) /∈N (t0), the difference quotient Φλ,µ(t0+h)−Φλ,µ(t0) h is bounded in
absolute value by 1 and converges as h→ 0 to −1{t0∈I(a(λ),a(µ))}. By dominated convergence,
P′ 4(t0) = − 1 2π meas2 { (λ,µ) ∈ (1,I0(2β))2 : t0 ∈I(a(λ),a(µ)) } .
Since a(·) maps (1,I0(2β)) continuously onto (0,π), choosing (λ∗,µ∗) with a(λ∗) = a(µ∗) = π/2
yields I(π/2,π/2) = (0,π), which contains every t0 ∈ (0,π) strictly in its interior. By continuity
of a, an open neighborhood of (λ∗,µ∗) also satisfies t0 ∈ I(a(λ),a(µ)), so its two-dimensional
measure is strictly positive. Hence P′ 4(t0) < 0 and FB(t0) = − 1 2 P′ 4(t0) > 0.
4 Theorem B: Ratio Monotonicity for 0 <β ≤ 3
We now prove Conjecture 1.1(ii) on the entire coupling interval 0 < β ≤ 3. Every ingredient
is self-contained: the weighted Turán sign cmn < 0 is proved completely in Appendix A via a
five-line Riccati barrier proof, the small-β regime (0, 1/20] is proved analytically in exact rational
arithmetic, the tail bound for [1/20, 3] is derived in closed form, and the compact cover [1/20, 3]
is certified by two independent outward-rounded interval implementations.
Lemma 4.1 (Exact; Wronskian antisymmetrization). For any real sequences (am)m≥1, (bm)m≥1
with ∑ m≥1 m(|am| + |bm|) <∞, the Wronskian (3) satisfies
W (t) = 2
(
F′ A(t)FB(t) −FA(t)F′ B(t) ) = ∑
1≤m<n
cmnTmn(t), (7)
where cmn := ambn −anbm and
Tmn(t) := (m−n) sin
(
(m + n)t
)
+ (m + n) sin
(
(n−m)t
)
. (8)
Proof. Set G(m,n) := m cos(mt) sin(nt) −n sin(mt) cos(nt). By product-to-sum identities,
2G(m,n) = m
[
sin((m + n)t) + sin((n−m)t)
]
−n
[
sin((m + n)t) − sin((n−m)t)
]
= Tmn(t).
Since G(n,m) = −G(m,n) and G(n,n) = 0, absolute convergence allows swapping indices:
2
∑
m,n≥1
ambnG(m,n) =
∑
m,n≥1
(ambn−anbm)G(m,n) =
∑
1≤m<n
cmn·2G(m,n) =
∑
1≤m<n
cmnTmn(t).
The finite-truncation antisymmetrization identity is formally proved in Lean 4
(wronskian_antisym_identity).
4

--- Page 5 ---
By Theorem A.2 in Appendix A, the ratio ϕm = am/bm is strictly increasing in m≥ 1 for
every β > 0, whence every Wronskian minor is strictly negative:
cmn = ambn −anbm = bmbn(ϕm −ϕn) < 0 (1 ≤m<n, β > 0). (9)
Lemma 4.2 (Exact; trigonometric pair identities, sum-of-squares floor, and universal bound).
For all t∈ (0,π) and integers 1 ≤m<n, write p := n−m≥ 1 and q := n + m≥ 3. Then:
(a) T12(t) = 4 sin3 t, T13(t) = 16 sin3 t cos t, and T24(t) = 8 sin3(2t) = 64 sin3 t cos3 t; in particu-
lar |T13(t)|≤ 16 sin3 t and |T24(t)|≤ 64 sin3 t.
(b) For every adjacent pair (m,m + 1) (m≥ 1), the exact sum-of-squares identity holds:
Tm,m+1(t) = (2m + 1) sin t− sin
(
(2m + 1)t
)
= 4 sin t
m∑
k=1
sin2(kt) ≥ 4 sin3 t> 0. (10)
(c) For all 1 ≤m<n,
|Tmn(t)|≤ π3 48 pq(q2 + p2) sin3 t. (11)
Proof. (a) From 3 sin u− sin(3u) = 4 sin3 u at u = t and u = 2t we obtain T12(t) = 4 sin3 t and
T24(t) = 2(3 sin(2t) − sin(6t)) = 8 sin3(2t). Also T13(t) = 4 sin(2t) − 2 sin(4t) = 4 sin(2t)(1 −
cos(2t)) = 16 sin3 t cos t.
(b) For each k ≥ 1, the identity sin((2k + 1)t) − sin((2k− 1)t) = 2 cos(2kt) sin t = 2(1 −
2 sin2(kt)) sin t rearranges to
2 sin t−
[
sin((2k + 1)t) − sin((2k− 1)t)
]
= 4 sin t sin2(kt).
Summing from k = 1 to m telescopes the left-hand side to (2m + 1) sin t− sin((2m + 1)t) =
Tm,m+1(t), yielding (10). Dropping k≥ 2 gives Tm,m+1(t) ≥ 4 sin3 t> 0 on (0,π).
(c) Since p = n−m and q = n + m share the same parity, Tmn(t) = −p sin(qt) + q sin(pt)
satisfies Tmn(0) = T′ mn(0) = T′′ mn(0) = 0 and Tmn(π) = T′ mn(π) = T′′ mn(π) = 0. Moreover,
|T′′′ mn(u)| = ⏐⏐pq3 cos(qu) −qp3 cos(pu) ⏐⏐≤pq(q2 + p2) ∀u∈ R.
By Taylor’s theorem at 0 (for t ∈ (0,π/2]) and at π (for t ∈ [π/2,π)), |Tmn(t)|≤ 1 6 pq(q2 +
p2) min(t,π−t)3. Combining with Jordan’s inequality sin t≥ 2 π min(t,π−t) gives min(t,π−t)3 ≤
π3
8 sin3 t, proving (11).
Combining (7), (9), and Lemma 4.2 (dropping the negative adjacent contributions
cm,m+1Tm,m+1 < 0 for m≥ 2), we obtain the pointwise upper bound on (0,π):
W (t)
sin3 t ≤ Crit(β) := −4|c12| + 16|c13| + 64|c24| + π3 48 ∑ 1≤m<n,n−m≥2
(m,n)/∈{(1,3),(2,4)}
pq(q2 + p2)|cmn|. (12)
Lemma 4.3 (Exact; small-β regime 0 <β ≤ 1/20). For every 0 <β ≤ 1/20, Crit(β) < 0.
Proof. Set κ := β/2 ∈ (0, 1/40], Lm := κm/m!, and Um := e∗Lm with e∗ := eκ2 ≤e1/1600 < 1001 1000 .
Since every term of Im(β) = ∑ j≥0 κm+2j j!(m+j)! is positive and m! (m+j)! ≤ 1, we have Lm ≤Im(β) ≤Um
for all m ≥ 0, and in particular e8 ∗ < (1001/1000)8 < 101/100. Also π < 355/113 implies
π3/48 < 646/1000.
Leading negative minor. From a2b1 ≥ (I2 2 I2 1 )(I4 1 ) ≥L6 1L2 2 = κ10/4 and a1b2 = (2I2 1 I2 2 )(2I4 2 ) ≤
4U 2 1 U 6 2 = e8 ∗κ14/16,
4|c12| = 4(a2b1 −a1b2) ≥κ10
(
1 − e8 ∗κ4
4
)
> 999999 1000000 κ10.
Explicit low-order positive pairs. Using Um = e∗κm/m! and κ4 ≤ 40−4 = 1/2560000:
5

--- Page 6 ---
• Pair (1, 3): a3 ≤ I2 3 (2I2 2 + 4I2 4 ) ≤ e4 ∗κ10( 2 3!22!2 + 4κ4 3!24!2 ) = e4 ∗κ10( 1 72 + κ4 5184 ) , b1 ≤ e4 ∗κ4,
a1 ≤ 1 2 e4 ∗κ6, and b3 ≤ 1 432 e4 ∗κ12. Hence
16|c13|≤ 16(a3b1 + a1b3) ≤ 16e8 ∗κ14
(
1
72 + κ4 5184 + κ4 864 ) < 1 4 κ14.
• Pair (2, 4): a4 ≤ e4 ∗κ14( 3 242·62 + 5κ4 242·1202 ) , b2 ≤ 1 8 e4 ∗κ8, a2 ≤ e4 ∗κ6( 1 4 + 3κ4 144 ) , b4 ≤ 4 244 e4 ∗κ16,
giving 64|c24|≤ 64(a4b2 + a2b4) < 10−6κ14.
• Pair (1, 4) (p = 3,q = 5,pq(q2 + p2) = 510): π3 48 · 510 · (a4b1 + a1b4) < 10−4κ14.
Tail over levels s := m + n≥ 6 with p = n−m≥ 2. For any 1 ≤m<n with m + n = s≥ 6,
note that Ik+1(β) ≤ κ k+1 Ik(β) gives (k + 1)I2 k+1 ≤ κ2 k+1 I2 k ≤I2 k−1 for k ≥ 1, so ak ≤kI2 kI2 k−1 · 2
(for k = 1: a1 = 2I2 1 I2 2 ≤ 1 2 e4 ∗κ6 ≤e4 ∗κ6). In general,
anbm + ambn ≤ 2mne8 ∗κ4s−2
[ 1
((n− 1)!n!)2(m!)4 + 1 ((m− 1)!m!)2(n!)4
]
≤s2e8 ∗κ4s−2,
using 2mn≤s2/2 and the bracket ≤ 2. Since pq(q2 + p2) ≤s·s· 2s2 = 2s4 and there are at most
⌊(s− 1)/2⌋≤s/2 pairs (m,n) with 1 ≤m<n and m + n = s, each level s≥ 6 contributes at
most (s/2)(2s4)(s2e8 ∗κ4s−2) = s7e8 ∗κ4s−2. Using (s+1)7 s7 κ4 ≤ (7/6)7κ4 < 1/2 for all s≥ 6,
π3
48
∑
s≥6
∑
m+n=s
n−m≥2
pq(q2 + p2)|cmn|≤ 646 1000 e8 ∗ 67κ22 ∑ j≥0 ( (7/6)7κ4)j ≤ 646 1000 e8 ∗ 2 · 67κ8 ·κ14 < 10−3κ14.
Collecting all positive terms yields
Crit(β) ≤κ10
(
− 999999 1000000 + 761 1000κ4
)
< 0,
since κ4 ≤ 40−4. Every rational inequality above is machine-checked in Lean 4
(small_beta_rational_closure) and exact SymPy (exact_verify.py).
Lemma 4.4 (Exact; closed-form tail bound for box certification). For every x> 0 and integer
k≥ 0, the termwise-exact ratio bound
Ik+1(x) ≤ x 2(k + 1) Ik(x) (13)
holds. Consequently, for any cutoff M ≥ 4 and any box [β−,β+] ⊂ (0,∞) with h+ := β+/2
satisfying rB := 2
( h+
M+1
)4 < 1 2 and Rtail := (M+2 M+1 )5( h+ M+1 )4 < 1 2 , we have for every β ∈ [β−,β+]:
π3
48
∑
n≥M+1
n−2∑
m=1
pq(q2 + p2)|cmn(β)|≤ π3 48 · 10(M + 1)4 a+ M+1(β+) B+ tot(β+) 1 −Rtail , (14)
where B+ tot(β+) := ∑M m=1 bm(β+) + bM(β+) rB 1−rB and a+ M+1(β+) := IM+1(β+)2[ MIM(β+)2 + (M +
2)
( h+
M+2 IM+1(β+)
)2] .
Proof. Comparing the j-th series term of Ik+1(x) and Ik(x) gives (x/2)k+1+2j j!(k+1+j)! = x 2(k+1+j) (x/2)k+2j j!(k+j)! ≤
x
2(k+1)
(x/2)k+2j
j!(k+j)! for every j ≥ 0 (Lean 4: bessel_termwise_denom_bound), proving (13).
Since Ik is increasing in β, an(β) ≤ an(β+) and bm(β) ≤ bm(β+) on [β−,β+]. From (13),
bm+1(β+)/bm(β+) ≤ m+1 m ( h+ m+1 )4 ≤rB for all m≥M, yielding ∑ m≥1 bm(β+) ≤B+ tot(β+).
6

--- Page 7 ---
Table 1: Representative boxes from the 53-box exact rational partition of [1/20, 3] certifying
Crit(β) < 0 in Theorem 4.5 (nested 320-bit pure-integer dyadic pass, M = 28, confirmed
independently by mpmath.iv).
Box index Rational interval [β−,β+] Dyadic lower bound Dyadic upper bound (< 0)
0 (worst) [1/20, 91/640] −3.36016525691 × 10−12 −5.51711993108 × 10−17
13 [1271/640, 133/64] −5.40941575852 × 101 −8.47475235220 × 100
26 [3427/1280, 6913/2560] −3.83441750694 × 103 −1.01975220828 × 103
39 [1861/640, 14947/5120] −1.01337493611 × 104 −1.00033603921 × 103
52 (last) [61381/20480, 3] −6.43927118043 × 103 −1.81195974299 × 103
For any 1 ≤ m ≤ n− 2, we have p = n−m < n, q = n + m < 2n, so pq(q2 + p2) <
n(2n)(4n2 + n2) = 10n4, and |cmn| = anbm −ambn <anbm. Thus
∑
n≥M+1
n−2∑
m=1
pq(q2 + p2)|cmn(β)|≤B+ tot(β+) ∑
n≥M+1
10n4an(β+).
For every n ≥ M + 1 ≥ 5, applying (13) term-by-term to both summands of an+1(β+) =
I2 n+1[nI2 n + (n + 2)I2 n+2] against an(β+) = I2 n[(n− 1)I2 n−1 + (n + 1)I2 n+1] gives
nI2 n+1I2 n
(n− 1)I2nI2 n−1 ≤ n n− 1 ( h+ n + 1 )2 (h+ n )2 , (n + 2)I2 n+1I2 n+2 (n + 1)I2nI2 n+1 ≤ n + 2 n + 1 ( h+ n + 1 )2 ( h+ n + 2 )2 .
For every n≥M + 1 (M ≥ 1), both right-hand sides are strictly bounded by M+2 M+1 ( h+ M+1 )4: for
the second summand this is immediate from n + 2 > n + 1 ≥ M + 1 and n+2 n+1 ≤ M+2 M+1 , while
for the first summand monotonicity in n gives n n−1 1 (n+1)2n2 ≤ M+1 M 1 (M+2)2(M+1)2 < M+2 (M+1)5 since
(M + 1)4 <M(M + 2)3 for all M ≥ 1 (Lean 4: tail_ratio_M_bound). Multiplying by (n+1 n )4 ≤(M+2
M+1
)4 bounds the term ratio of 10n4an(β+) by Rtail < 1/2. Finally aM+1(β+) ≤ a+ M+1(β+)
by (13) at k = M + 1, closing the geometric series to (14).
Theorem 4.5 (Certified; ratio monotonicity on 0 < β ≤ 3). For every 0 < β ≤ 3 and every
t∈ (0,π), W (t) < 0 and consequently E′(t) < 0.
Proof. For 0 < β ≤ 1/20, Lemma 4.3 gives Crit(β) < 0. For β ∈ [1/20, 3], we apply adaptive
bisection in src/dyadic_certificates.py, which implements pure-integer outward-rounded
dyadic interval arithmetic (DyadicIV, AST-audited with zero floating-point operations; rounding
soundness is proved in Lean 4, outward_round_sound and interval_add_sub_sound). On each
rational box [β−,β+], monotonicity of Im yields rigorous enclosures [Ilo m(β−),Ihi m(β+)] via the
positive Bessel series with exact geometric truncation remainder, and Lemma 4.4 encloses the
infinite tail.
The primary pass (P = 200 binary bits, cutoff M = 24) partitions [1/20, 3] into exactly
53 contiguous rational boxes with zero gaps or overlaps and certifies Crit(β) < 0 on every
box. A full nested stability pass re-certifies all 53 boxes at (P,M) = (320, 28) with strictly
negative upper endpoints throughout (worst upper endpoint −5.517119931080535 × 10−17 on
box 0, [1/20, 91/640]; representative boxes are listed in Table 1). As a completely independent
second implementation, src/independent_mpmath_crosscheck.py re-evaluates all 53 boxes
using mpmath.iv at 80 decimal digits and confirms sup Crit < 0 on every box (max upper bound
−5.51711993108 × 10−17). Combining with Theorem 3.1 (FB > 0) and (3) gives E′(t) < 0 on
(0,π) for all 0 <β ≤ 3.
7

--- Page 8 ---
0.0 0.5 1.0 1.5 2.0 2.5 3.0
Coupling β
−1.0
−0.8
−0.6
−0.4
−0.2
0.0
0.2
0.4
Normalized criterion Crit(β)/(4|c12|)
(a) Certified Wronskian criterion on (0, 3]
Certified cutoff β = 3
Certified Crit(β) < 0
Crit(β)/(4|c12|)
0 π/4 π/2 3π/4 π
Endpoint angle t
0
1
2
3
4
5
Coupling β
(b) Sharp TP2 phase diagram of q1(u, t)
Sharp TP2 threshold β = 3/2
Corner zero locus βcos t = −3/2
−1.667
−0.867
−0.067
0.733
1.533
2.333
3.133
3.933
1 + 2 3βcos t
Figure 1: (a) Normalized Wronskian criterion Crit(β)/(4|c12|) across (0, 3.25], certified strictly
negative on (0, 3] by Lemma 4.3 and the 53-box certificate of Theorem 4.5. (b) Sharp TP2 phase
diagram of the killed von Mises step kernel q1(u,t) (Theorem 5.3), showing the boundary limit
1 + 2 3 β cos t and the sharp threshold β = 3/2.
Remark 4.6 (Verified; saturation of the Wronskian majorant). As illustrated in Figure 1(a),
the Wronskian majorant Crit(β) turns positive just above β = 3 (even if adjacent pairs m≥ 2
are retained via the sum-of-squares floor Tm,m+1 ≥ 4 sin3 t, the criterion crosses zero near
β ≈ 3.06). At β = 6 and t = 1, the true normalized Wronskian remains deeply negative
(W (1)/ sin3(1) ≈−6.18 × 1014), whereas termwise majorization loses all phase cancellation. This
saturation motivates the bridge and single-Bessel machinery of Sections 5–8.
5 Exact Bridge Structure, Sharp TP2 Threshold, and Negative
Couplings
Let k := q1 ◦q1 denote the two-step killed transition kernel,
k(ψ,t) := 1 2π ∫ π 0 q1(ψ,u)q1(u,t) du = 4 ∑ m≥1 Im(β)2 sin(mψ) sin(mt).
For each t∈ (0,π), define the probability measure ωt on (0,π) by
ωt(dψ) := (Qs1)(ψ) k(ψ,t) 2πFB(t) dψ. (15)
Since Qs1 > 0, k> 0, and FB(t) > 0 (Theorem 3.1), ωt is the exact conditional law of the time-2
midpoint of a four-step killed von Mises bridge entering from 0 with law s1 and conditioned to
terminate at t.
Lemma 5.1 (Exact; bridge expectation identity). For every β > 0 and t∈ (0,π),
∫ π
0
(Qs1)(ψ) k(ψ,t) dψ = 2πFB(t),
∫ π
0
cos ψ (Qs1)(ψ) k(ψ,t) dψ = πFA(t).
Consequently, as an exact identity,
E(t) = FA(t) 2FB(t) = Eωt[cos ψ]. (16)
8

--- Page 9 ---
Proof. Insert (Qs1)(ψ) = ∑ m≥1 mI2 m sin(mψ) and k(ψ,t) = 4 ∑ n≥1 I2 n sin(nψ) sin(nt). By orthog-
onality
∫π
0 sin(mψ) sin(nψ) dψ = π 2 δmn, the first integral equals 2π∑ m≥1 mI4 m sin(mt) = 2πFB(t).
For the second,
∫π
0 cos ψ sin(mψ) sin(nψ) dψ = π 4 (δm,n−1 + δm,n+1), producing
π
∑
n≥1
I2 n [ (n− 1)I2 n−1 + (n + 1)I2 n+1 ] sin(nt) = πFA(t).
Dividing the second identity by the first yields (16).
Lemma 5.2 (Exact; boundary entry law). For every β > 0 and ψ∈ (0,π), ∂tk(0+,ψ) = 2H(ψ),
where H(ψ) = β sin(ψ/2) I1(2β cos(ψ/2)).
Proof. Differentiating the squared Graf identity I2 0 + 2 ∑ m≥1 I2 m cos(mψ) = I0(2β cos(ψ/2)) [9,
§10.23(ii)] with respect to ψ gives −2 ∑ m≥1 mI2 m sin(mψ) = −β sin(ψ/2)I1(2β cos(ψ/2)) =
−H(ψ). Comparing with ∂tk(0+,ψ) = 4 ∑ m≥1 mI2 m sin(mψ) yields 2H(ψ).
Since ψ↦→ cos ψ is strictly decreasing on (0,π), stochastic monotonicity of ωt in t (or of the
full four-step bridge path) would immediately imply E′(t) < 0. A classical sufficient condition
for monotone full-path coupling is total positivity of order 2 (TP2) of the step kernel q1 (i.e.,
∂u∂t log q1(u,t) ≥ 0 on (0,π)2). The next theorem settles the TP2 property of q1 completely and
sharply, upgrading the boundary limit of version 1 into an exact if-and-only-if threshold.
Theorem 5.3 (Exact; sharp TP2 threshold of q1). For every β > 0, the killed von Mises step
kernel q1(u,t) on (0,π)2 satisfies
∂u∂t log q1(u,t) = β sin u sin t
[
1 + β cos u cos t·ψ(β sin u sin t)
]
, (17)
where ψ(z) := sinh(2z)−2z 2z sinh2 z satisfies 0 <ψ(z) < 2 3 for all z > 0 and limz↓0 ψ(z) = 2 3 . Moreover:
(a) At the boundary u↓ 0, for every t∈ (0,π),
lim
u↓0
∂u∂t log q1(u,t)
βu sin t = 1 + 2 3β cos t.
(b) The kernel q1 is TP2 on (0,π)2 if and only if 0 < β ≤ 3/2. When 0 < β ≤ 3/2,
∂u∂t log q1(u,t) > 0 everywhere on (0,π)2; when β > 3/2, ∂u∂t log q1(u,t) < 0 near u = 0
for every t∈ (π/2,π) with β| cos t|> 3/2.
Proof. Differentiating log q1(u,t) = log 2 + β cos u cos t + log sinh(β sin u sin t) with z :=
β sin u sin t> 0 gives
∂t log q1(u,t) = −β cos u sin t + β sin u cos t coth z,
and differentiating in u gives
∂u∂t log q1(u,t) = β sin u sin t+β cos u cos t
(
coth z−z csch2 z ) = β sin u sin t [ 1+β cos u cos t·ψ(z) ] ,
using coth z−z csch2 z = sinh z cosh z−z sinh2 z = sinh(2z)−2z 2 sinh2 z = zψ(z).
To bound ψ(z) on (0,∞), set w := 2z > 0. Since sinh w>w, we have ψ(z) > 0. On the other
hand, using 2 sinh2 z = cosh w− 1,
4
3z sinh2 z− ( sinh(2z) − 2z ) = w 3 (cosh w− 1) − sinh w + w
=
∞∑
n=2
( 1
3(2n− 2)! − 1 (2n− 1)! ) w2n−1 = ∞∑ n=3 2n− 4 3(2n− 1)! w2n−1 > 0,
9

--- Page 10 ---
because the n = 2 term vanishes and 2n − 4 ≥ 2 > 0 for all n ≥ 3 (Lean 4:
tp2_taylor_coeff_pos). Dividing by 2z sinh2 z > 0 yields 0 <ψ(z) < 2 3 for all z > 0, while the
leading terms give limz↓0 ψ(z) = 2 3 .
Part (a) follows immediately from (17) as u ↓ 0 (sin u/u → 1, cos u → 1, z ↓ 0). For
part (b): if 0 < β ≤ 3/2, then on (0,π)2 we have | cos u cos t| < 1 and 0 < ψ(z) < 2/3, hence
β cos u cos t·ψ(z) >− 3 2 · 1 · 2 3 = −1, so ∂u∂t log q1(u,t) > 0 everywhere on (0,π)2 and q1 is strictly
TP2. Conversely, if β > 3/2, choosing t ∈ (π/2,π) with β| cos t| > 3/2 makes the limit in (a)
strictly negative, so ∂u∂t log q1(u,t) < 0 for sufficiently small u> 0, violating TP2.
Failure of TP2 for q1 does not by itself forbid stochastic monotonicity of a given bridge marginal.
The following dual-certified negative results prove that for the natural entry weights Qk−1s1
(k = 1, 2, 3, 4), one q1-step from the moving endpoint genuinely breaks stochastic monotonicity at
β = 20. For k∈{1, 2, 3, 4}, define the normalized marginal density and upper tail probability
ρ(k) t (u) := (Qk−1s1)(u) q1(u,t) Zk(t) , Tk(t,a) := ∫ π a ρ(k) t (u) du = Nk(t,a) Zk(t) , (18)
where Zk(t) =
∫π
0 (Qk−1s1)(u)q1(u,t) du = 2π∑ m≥1 mIk+1 m sin(mt) and
Nk(t,a) = 4
∑
m,n≥1
mIk mIn sin(nt) J(m,n,a),
with the exact closed-form trigonometric integral (eliminating all quadrature error)
J(m,n,a) :=
∫ π
a
sin(mu) sin(nu) du =



π−a
2 + sin(2ma) 4m , m = n,
−sin(|n−m|a) 2|n−m| + sin((m + n)a) 2(m + n) , m̸= n. (19)
Proposition 5.4 (Certified negative; no monotone full-path coupling). At β = 20, the time-3
marginal ρ(3) t (u) ∝ (Q2s1)(u) q1(u,t) of the four-step bridge fails stochastic monotonicity in t: at
a = 4802 10000 = 2401 5000 , t1 = 29621 10000 , and t2 = 30070 10000 = 3007 1000 , the tail difference satisfies T3(t2,a) <T3(t1,a)
with certified 420-bit pure-integer dyadic enclosure
T3(t2,a) −T3(t1,a) ∈
[
−2.5299150980081786690028090 × 10−10 ± 8.1 × 10−48] < 0,
independently confirmed to 26 significant digits by mpmath.iv. Consequently, no monotone
coupling of full four-step bridge paths exists at β = 20.
Proposition 5.5 (Certified negatives; the weight–kernel matrix). At β = 20, for every entry
weight Qk−1s1 (k = 1, 2, 3, 4), the marginal ρ(k) t one q1-step from the moving endpoint t fails
stochastic monotonicity. Table 2 records the exact rational witnesses and dual-certified enclosures
(420-bit pure-integer dyadic arithmetic with strict nested containment inside the 300-bit pass,
plus independent 120-digit mpmath.iv confirmation). In particular, k = 1 (the two-step bridge
midpoint) provides a minimal counterexample with margin ≈−1.339 × 10−2.
Remark 5.6 (Verified; structural reading of the obstruction). The boundary defect of Theo-
rem 5.3(b) explains Propositions 5.4–5.5: sine-type entry weights Qk−1s1 vanish linearly at u = 0
and distribute mass across both sides of the non-monotone corner region near u = 0, flipping
the sign of Covρ(k) t (1u≥a,∂t log q1) once β is sufficiently large (verified onset β ≳ 12). Conversely,
replacing one q1-step by two steps (k(ψ,t)) restores verified monotonicity across all tested natural
weights Qk−1s1, though k itself admits adversarial two-atom weights with a TP2 failure corner at
β ≳ 8 (see also the parity obstruction framework of [4]).
10

--- Page 11 ---
Table 2: Dual-certified negative stochastic-monotonicity witnesses for Tk(t2,a) −Tk(t1,a) < 0
at β = 20 (Propositions 5.4–5.5). Every 420-bit pure-integer dyadic enclosure (M = 90) is
strictly nested inside its 300-bit pass (M = 75) and agrees with independent 120-digit mpmath.iv
evaluation across all printed digits.
k a t1 t2 Width (420-bit) Certified enclosure of Tk(t2,a) −Tk(t1,a)
1 9/10 3 61/20 3.8 × 10−39 −1.3393377564073683794142132 × 10−2
2 3/4 3 61/20 1.3 × 10−44 −1.8030727822529937405906190 × 10−6
3 2401/5000 29621/10000 3007/1000 1.6 × 10−47 −2.5299150980081786690028090 × 10−10
4 3/10 3 61/20 5.6 × 10−49 −4.7537919635954765820565064 × 10−13
6 Single-Bessel Reduction and Exact Saddle Cancellations
Lemma 6.1 (Exact; Neumann product formulas). For all real x,y ∈ R, with w(x,y,α) :=√
x2 + y2 + 2xy cos α,
I0(x)I0(y) = 1 2π ∫ 2π 0 I0(w) dα, I0(x)I1(y) = 1 2π ∫ 2π 0 I1(w) w (y + x cos α) dα, (20)
where I1(w)/w extends smoothly to 1/2 at w = 0.
Proof. For x,y ≥ 0, the first identity is the α-averaged Graf/Neumann addition theorem [9,
§10.23(ii)], and the second follows by differentiating with respect to y (since I′ 0 = I1 and ∂yw =
(y+x cos α)/w). Both identities extend to all x,y∈ R because w(x,−y,α) = w(x,y,π−α): under
α↦→π−α over a full period, the first identity is invariant (both sides are even in y), while both
sides of the second negate simultaneously (I1 is odd and −y + x cos(π−α) = −(y + x cos α)).
Lemma 6.2 (Exact; single-Bessel master representation). For t ∈ (0,π), set s := ϕ−t/2,
c1 := cos(ϕ/2), c2 := cos((t−ϕ)/2), c0 := cos(t/4), C := cos(t/2), P := sin2(s/2), Q := sin2(α/2),
and
R2 := c2 1 + c2 2 + 2c1c2 cos α = 4 [ c2 0(1 −P −Q) + PQ ] . (21)
Define the strictly positive continuous kernel K(s,α; t) := I1(2βR)/R (extended continuously to
K = β at R = 0), and write ⟨f⟩ :=
∫∫
[−π,π]2 f(s,α)K(s,α; t) dsdα. Then
FB(t) = β sin(t/2) 8π2
∫∫
[−π,π]2
I1(2βR)
R
[
cos2(s/2) − sin2(α/2) ] dsdα = β sin(t/2) 16π2 ⟨D⟩, (22)
and
E(t) = ⟨N⟩ ⟨D⟩, (23)
where
N(s,α; t) := C cos(2s)+cos α
(
C cos s−sin2 s ) , D(s,α) := cos s+cos α = 2 ( cos2(s/2)−sin2(α/2) ) .
Proof. Inserting the first formula of Lemma 6.1 with x = 2βc1 and y = 2βc2 into P4(t) =
1
2π
∫π
−πK2(ϕ)K2(t−ϕ) dϕ yields
P4(t) = 1 4π2
∫∫
[−π,π]2
I0(2βR) dϕdα.
The (P,Q) identity in (21) is a direct trigonometric expansion (Lean 4:
single_bessel_R_sq_and_deficit). Differentiating FB(t) = − 1 2 P′ 4(t) under the inte-
gral sign (smooth integrand, compact domain) using ∂tI0(2βR) = 2βI1(2βR)∂tR and
11

--- Page 12 ---
2R∂tR = −(c2 + c1 cos α) sin((t−ϕ)/2), then symmetrizing over ϕ↔t−ϕ (which preserves R)
via the exact identity
1
2
[
sin
(t−ϕ
2
)
(c2 + c1 cos α) + sin
(ϕ
2
)
(c1 + c2 cos α)
]
= 1 2 sin(t/2)(cos s + cos α),
yields (22). Applying the companion second formula of Lemma 6.1 to the integral representation
of FA from Lemma 5.1 and cancelling the common prefactor β sin(t/2)/(8π2) yields (23). As
an independent verified end-to-end check, numerical quadrature of (22)–(23) at β = 4 and
t ∈{0.4, 1.1, 2.3, 2.9} agrees with the Fourier series (2) to ratio 1.0000000000000 (14 digits;
data/diagnostics.json).
Lemma 6.3 (Exact; geometry of the (P,Q) square and sum-of-squares saddle deficit). For
t∈ (0,π), on the unit square (P,Q) ∈ [0, 1]2:
(a) The unique global maximum (main saddle) of R is (P,Q) = (0, 0) with R = 2c0 = 2 cos(t/4);
the secondary saddle is (1, 1) with R = 2 sin(t/4) and strictly positive gap 2(cos(t/4) −
sin(t/4)) > 0, degenerating only at t = π.
(b) The zero set {R = 0} consists of precisely the two corners (P,Q) = (1, 0) and (0, 1). At both
corners, both brackets N and D vanish identically, switching off the singular locus of R.
(c) The saddle deficit is an exact sum of two squares in sin(s/2) and sin(α/2) on the region
|s|≤π−t/2:
4c2 0 −R2 = 4c2 0 sin2(s/2) + 4c1c2 sin2(α/2), c1c2 = c2 0 − sin2(s/2). (24)
Proof. Identities (24) and bracket vanishing at (cos s, cos α) ∈ {(−1, 1), (1,−1)} are proved
in Lean 4 (single_bessel_R_sq_and_deficit, master_brackets_vanish_at_R_zero). Since
R2 ≥ (|c1|−|c2|)2, R = 0 forces |c1| = |c2| (i.e., s∈{0,±π}) and cos α = − sgn(c1c2), landing
precisely on (P,Q) ∈{(0, 1), (1, 0)}. Note that the Jacobian dsdα = dPdQ/
√
P (1 −P )Q(1 −Q)
per quadrant is singular at all four corners; near the main saddle one therefore works in (s,α),
using (P,Q) only for global geometry (Figure 2(a)).
Lemma 6.4 (Exact; saddle cancellations and regularized derivative quotient). Write C = cos(t/2),
c0 = cos(t/4), c′ 0 = − 1 4 sin(t/4), and m0 := − 1 2 sin(t/2).
(a) At the main saddle (s,α) = (0, 0),
N
D
⏐⏐⏐
(0,0)
= C, Nαα −CDαα = 0, Nss −CDss = −4C− 2 = −2(4c2 0 − 1),
and for Nt = − 1 2 sin(t/2)[cos(2s) + cos α cos s],
Nt
D
⏐⏐⏐
(0,0)
= m0, Nt,αα −m0Dαα = 0, Nt,ss −m0Dss = 2 sin(t/2).
(b) Since ∂tD≡ 0, differentiating (23) yields the exact quotient identity
E′(t) = ⟨Nt⟩ ⟨D⟩ + ⟨(N −E(t)D) ∂t log K⟩ ⟨D⟩ , (25)
where ∂t log K(s,α; t) = 4c0c′ 0(1 −P −Q) zI0(z)/I1(z)−2 R2 (z = 2βR) extends continuously to
4β2c0c′ 0(1 −P −Q) at R = 0.
12

--- Page 13 ---
Proof. Part (a) is direct evaluation at (0, 0) (Lean 4: saddle_cancellations_and_Ep_sum).
Part (b) follows from ∂t⟨f⟩ = ⟨ft⟩ + ⟨f∂t log K⟩, ∂tR2 = 8c0c′ 0(1 −P −Q), and the Bessel
derivative identity ∂z log(I1(z)/z) = (zI0(z)/I1(z) − 2)/z, which approaches z/4 as z→ 0 (giving
(z/4) · (2β/R) = β2 times 4c0c′ 0(1 −P −Q) at R = 0).
Proposition 6.5 (Exact leading coefficients; verified second-order asymptotic laws). For fixed
t∈ (0,π), the formal Gaussian saddle expansion around (s,α) = (0, 0) built on (24) (where 2βR =
4βc0 −βc0 2 (s2 + α2) + O((s2 + α2)2), so ⟨s2⟩ = ⟨α2⟩ = 1 βc0 + O(β−2) and Var(s2) = 2 β2c2 0 + O(β−3)) yields
E(t) = C
(
1 − c(t) β ) + O(β−2), E′(t) = −1 2 sin(t/2) + sin(t/4)(4c2 0 + 1) 8βc2 0 + O(β−2), (26)
where c(t) := 4c2 0−1 2c0C . Specifically, in the exact decomposition (25):
(i) In E = C + ⟨N −CD⟩/⟨D⟩, the cancellation Nαα −CDαα = 0 eliminates the α2-variance
at O(β−1), leaving 1 2 −2(4c2 0−1) 2 ⟨s2⟩ = − 4c2 0−1 2βc0 = −Cc(t)/β.
(ii) In E′, the first term ⟨Nt⟩/⟨D⟩ has Nt,αα−m0Dαα = 0 and contributes − 1 2 sin(t/2)+ sin(t/4) β +
O(β−2).
(iii) The covariance term ⟨(N − ED)∂t log K⟩/⟨D⟩ contributes at O(β−1): using 2β∂tR =
−β sin(t/4) + β 8 sin(t/4)(s2 + α2) + O(4th order) (since ∂2 s(2β∂tR)|(0,0) = 2β · sin(t/4) 8 =
β
4 sin(t/4), giving Taylor coefficient 1 2 · β 4 sin(t/4) = β 8 sin(t/4)) and N −ED = −(4c2 0 −
1)(s2 −⟨s2⟩) + O(4th order) (again with zero α2-fluctuation at quadratic order), the s2-
covariance contributes
−(4c2 0 − 1) · β 8 sin(t/4) · Var(s2)
2 = −(4c2 0 − 1) sin(t/4) 8βc2 0 + O(β−2),
since Var(s2) = 2/(β2c2 0) + O(β−3). Adding (ii) and (iii) gives sin(t/4) β − (4c2 0−1) sin(t/4) 8βc2 0 =
+ (4c2 0+1) sin(t/4) 8βc2 0 , matching d dt(−Cc(t)/β) identically.
The coefficient identities (i)–(iii) are exact (verified symbolically in exact_verify.py and alge-
braically in Lean 4); the remainder bounds O(β−2) are verified at fixed t (at t = 1, β2(E−C(1 −
c(1)/β)) = 0.17764, 0.17670, 0.17624 and β(E′ + 1 2 sin 1 2 ) = 0.15585, 0.15625, 0.15645 → 0.1566438
at β = 30, 60, 120; Figure 2(b)). Notice that the O(β−1) correction to E′ is strictly positive: it
opposes E′< 0 and must be dominated by − 1 2 sin(t/2).
7 The π-Endpoint Package
Near t = π, the secondary saddle (1, 1) coalesces with (0, 0) and the bulk expansion (26)
degenerates. Writing t = π−ε, FB(π−ε) = ε∑ m≥1(−1)m+1m2I4 m + O(ε3) vanishes linearly,
while FA vanishes to third order:
Lemma 7.1 (Exact; telescoping at t = π). With am defined by (1),
∑
m≥1
(−1)m+1mam = 0, ∑
m≥1
(−1)m+1m3am = − ∑
m≥1
(−1)m+1m(m + 1)(2m + 1)I2 mI2 m+1.
Hence FA(π−ε) = c3(β) ε3 + O(ε5), where
c3(β) := 1 6 ∑ m≥1 (−1)m+1m(m + 1)(2m + 1)Im(β)2Im+1(β)2. (27)
13

--- Page 14 ---
0.0 0.2 0.4 0.6 0.8 1.0
P = sin2 (s/2)
0.0
0.2
0.4
0.6
0.8
1.0Q = sin2 (α/2)
(a) Single-Bessel modulus R(P, Q) at t = 1.6
Main saddle (0, 0)
Secondary saddle (1, 1)
R = 0 switched-off corners
0.0 0.5 1.0 1.5 2.0 2.5
Angle t
0.0
0.1
0.2
0.3
0.4
β(E0(t) + 1 2sin(t/2))
(b) Convergence to the O(β−1) derivative law
Exact limit sin(t/4)(4c2 0 + 1) 8c2 0
β = 25
β = 50
β = 100
0.0
0.2
0.4
0.6
0.8
1.0
1.2
1.4
1.6
1.8
R(P, Q)
Figure 2: (a) Contour landscape of the single-Bessel modulus R(P,Q) on [0, 1]2 at t = 1.6
(Lemma 6.3), displaying the main saddle (0, 0), secondary saddle (1, 1), and switched-off R = 0
corners (1, 0), (0, 1). (b) High-precision verified convergence of β(E′(t) + 1 2 sin(t/2)) at β =
25, 50, 100 to the exact O(β−1) law sin(t/4)(4c2 0+1) 8c2 0 of Proposition 6.5.
Proof. Split mram = mr(m− 1)I2 m−1I2 m + mr(m + 1)I2 mI2 m+1 and shift m↦→m + 1 in the first
sum (justified by absolute convergence). Since (−1)m+2 = −(−1)m+1, the combined coefficient
of (−1)m+1I2 mI2 m+1 is m(m + 1)[mr−1 − (m + 1)r−1], which vanishes for r = 1 and equals
−m(m + 1)(2m + 1) for r = 3 (Lean 4: pi_endpoint_telescoping_identities). Expanding
sin(m(π−ε)) = (−1)m+1(mε− 1 6 m3ε3 + O(ε5)) yields (27).
Lemma 7.2 (Exact; integral representation and parity non-cancellation). Let g(u) :=
1
2 I1(2β cos u) = ∑ m≥0 Im(β)Im+1(β) cos((2m + 1)u). Then
c3(β) = S3 −S1 24 , S1 := 2 π ∫ π 0 g (π 2 −u ) g′(u) du, S3 := 2 π ∫ π 0 g′ (π 2 −u )( −g′′(u) ) du.
(28)
Moreover, g(−u) = g(u) and g(π−u) = −g(u) (by oddness of I1), whence g′(π−u) = g′(u) and
g′′(π−u) = −g′′(u). Consequently, both integrands in (28) are invariant under u↦→π−u: the
two half-intervals [0,π/2] and [π/2,π] contribute identically, and no phase cancellation between
the two saddle maxima u = π/4 and u = 3π/4 can occur.
Proof. The cosine expansion of g is the unit-shifted Graf addition theorem [9, §10.23(ii)]. Since
cos((2m + 1)(π 2 −u)) = (−1)m sin((2m + 1)u), we have
g
(π
2 −u
)
=
∑
m≥0
(−1)mImIm+1 sin((2m + 1)u),
g′(u) = − ∑
k≥0
(2k + 1)IkIk+1 sin((2k + 1)u),
g′
(π
2 −u
)
= −
∑
m≥0
(−1)m(2m + 1)ImIm+1 cos((2m + 1)u),
−g′′(u) = ∑
k≥0
(2k + 1)2IkIk+1 cos((2k + 1)u).
By L2[0,π]-orthogonality of {sin((2m+1)u)} and {cos((2m+1)u)} (each with squared norm π/2),
S1 = −∑ m≥0(−1)m(2m + 1)(ImIm+1)2 and S3 = −∑ m≥0(−1)m(2m + 1)3(ImIm+1)2. Using
(2m + 1)3 − (2m + 1) = 4m(m + 1)(2m + 1) (Lean 4: pi_endpoint_telescoping_identities)
and the vanishing of the m = 0 term gives (S3 −S1)/24 = c3(β). The parity identities follow
from I1(−z) = −I1(z) applied to g(π−u) = 1 2 I1(−2β cos u) and differentiation.
14

--- Page 15 ---
0.0 0.5 1.0 1.5 2.0 2.5 3.0
Angle t
−0.25
−0.20
−0.15
−0.10
−0.05
0.00
0.05
0.10
g(t, β) = E0(t) + 1 4sin(t/2)
(a) Truth map near candidate threshold β0 = 15
β = 12
β = 15
β = 20
Bulk seal [0.05, π − 0.10]
20 40 60 80 100 120
Coupling β
0.0056
0.0058
0.0060
0.0062
Scaled cubic coefficient c3(β)/(β3/2e2√ 2 β)
(b) π-endpoint prefactor convergence
Exact A = (24 ⋅ 21/4π3/2)−1 ≈ 0.006292
c3(β)/(β3/2e2√ 2 β)
Figure 3: (a) Verified truth map g(t,β) = E′(t) + 1 4 sin(t/2) at β = 12, 15, 20, showing negativity
on the bulk seal [0.05,π − 0.10] for β ≥ 15 and failure at β = 12. (b) Convergence of the
scaled π-endpoint cubic coefficient c3(β)/(β3/2e2
√
2β) to the exact prefactor A = 1/(24 · 21/4π3/2)
(Proposition 7.3).
Proposition 7.3 (Verified; prefactor law for c3(β)). Evaluated at cancellation-adjusted precision
(dps ≥ 1.2β + 80, since the alternating sum (27) cancels at scale e−(4−2
√
2)β), c3(β) > 0 at every
tested β ∈{20, 30,..., 120}, and the doubled saddle integral at u = π/4 predicts
c3(β) ∼Aβ3/2e2
√
2β, A := ( 24 · 21/4π3/2)−1 ≈ 0.006292257.
Measured ratios c3(β)/(β3/2e2
√
2β) are 0.0058646, 0.0060049, 0.0060996, and 0.0061474 at β =
40, 60, 90, 120, converging monotonically to A with O(β−1) gap (Figure 3(b)).
8 Two-Scale Closure Map for β > 3
We record the verified truth map and the exact open-program architecture for completing
Conjecture 1.1(ii) beyond Theorem 4.5.
Proposition 8.1 (Verified truth map near β0 = 15). Define g(t,β) := E′(t) + 1 4 sin(t/2). At
β = 15, high-precision evaluation at 110 decimal digits confirms g(t, 15) < 0 across [0.05,π−0.09],
with thinnest margin −0.005734 at t = 0.05 on the bulk seal [0.05,π− 0.10] and −0.002161 at
t = π− 0.09 (Figure 3(a)). At β = 12, g(π− 0.10, 12) > 0, showing that β0 = 15 sits close to the
sharp threshold for the fixed bulk window [0.05,π− 0.10].
Conjecture 8.2 (Quantified two-scale closure map for β > 3). Part (ii) of Conjecture 1.1 closes
via three regimes:
(a) Small and moderate coupling (0 <β ≤ 3): proved in Theorem 4.5.
(b) Compact transition (β ∈ [3, 15]): finite interval-certified evaluation over a bounded (β,t)
box cover (using the exact Fourier series and endpoint Taylor envelopes).
(c) Large coupling (β ≥ 15): uniform separation into three angular blocks:
• Left edge t∈ (0, 0.05]: positivity of the quadratic Taylor coefficient e2 = −E′′(0)/2 > 0
(following from Chebyshev’s sum inequality applied to ϕm of Theorem A.2) paired with
an explicit remainder radius 0.05.
15

--- Page 16 ---
Table 3: Verification and epistemic audit boundary for all results in ARR-2026-1FPFA1TSMY9M3T9S
v2.
Result Label Analytic / Formal Proof Independent Computation
Theorem 3.1 (FB > 0) Exact 2 complete proofs (Sec. 3) Master integral check (14 digits)
Theorem A.2 (ϕm <ϕm+1) Exact Riccati barrier + Lean 4 (App. A) SymPy zero residual
Lemmas 4.1–4.2 Exact Analytic + 5 Lean 4 theorems SymPy trig zero (m≤ 8)
Lemma 4.3 (β ≤ 1/20) Exact Exact rationals + Lean 4 AST zero-float exact_verify.py
Lemma 4.4 & Thm. 4.5 Certified Tail lemma + Lean 4 rounding 53 boxes: Dyadic (320b) + mpmath.iv
Theorem 5.3 (β ≤ 3/2 TP2) Exact Exact power series + Lean 4 SymPy series (n≤ 8)
Props. 5.4–5.5 Certified Exact J(m,n,a) + tails 4 witnesses: Dyadic (420b) + mpmath.iv
Lemmas 6.1–6.4 Exact Analytic + 3 Lean 4 theorems SymPy zero + 14-digit quadrature
Prop. 6.5 & Rem. 8.3 Exact/Verif. Coeffs exact (Lean 4) Remainders verified (β ≤ 120)
Lemmas 7.1–7.2 Exact Analytic + Lean 4 SymPy zero residual
Props. 7.3, 8.1, Rem. 4.6 Verified — mpmath (80–180 dps)
• Bulk t∈ [0.05,π−C/β]: uniform non-asymptotic enclosure of ⟨s2⟩ and of the exact
covariance term in (25).
• Right edge with moving boundary t ∈ [π−C/β,π): matching the bulk assembly at
π−C/β to the quadratic regime of c3(β) on [π−C/β,π) with Cmirror ≤C ≤Cquad.
(A fixed β-independent quadratic window is provably impossible: near t = π−ε, the
quadratic law E(π−ε) ≈κπε2 with κπ ∝β matches the linear bulk envelope cos((π−
ε)/2) = sin(ε/2) ≈ε/2 at ε∼ (2κπ)−1 = O(β−1), corresponding simultaneously to the
saddle-coalescence scale 2β(cos(t/4) − sin(t/4)) = O(1).)
Remark 8.3 (Exact; corrected first-order competition threshold). At leading O(β−1) order
in (26), substituting sin(t/2) = 2 sin(t/4)c0 shows that the two-term approximation is strictly
negative if and only if
−1 2 sin(t/2) + sin(t/4)(4c2 0 + 1) 8βc2 0 < 0 ⇐⇒ β > 4c2 0 + 1 8c3 0 = 1 2c0 + 1 8c3 0 .
Because c0 = cos(t/4) ∈ (1/
√
2, 1) on (0,π), the right-hand side is strictly bounded above by its
value at t = π (c0 = 1/
√
2), namely
4(1/2) + 1
8(1/
√
2)3 = 3
√
2
4 ≈ 1.06066.
(This corrects a factor-of-2 arithmetic slip in version 1, which reported 3
√
2/2; the squared
rational inequality (4u + 1)2 ≤ 9 8 · 64u3 for u = c2 0 ≥ 1/2 is formally verified in Lean 4,
corrected_two_term_threshold.) Thus first-order competition is already defeated for all β ≥
1.07; everything between β = 3 and β0 = 15 represents non-asymptotic remainder slack rather
than a first-order obstacle.
9 Formal Verification, Certificates, and Reproducibility
All code, Lean 4 proofs, JSON certificates, and vector figure scripts are archived in the public
MIT-licensed repository
https://github.com/lluiseriksson/killed-von-mises-bridge-ratio-monotonicity-v2
(release tag v1.0.1)
linked to AIRR record ARR-2026-1FPFA1TSMY9M3T9S (https://airr.science/papers/
ARR-2026-1FPFA1TSMY9M3T9S/). Table 3 summarizes the complete verification boundary.
16

--- Page 17 ---
Standalone zero-Mathlib Lean 4.36.0 formalization. The file
lean/KilledVonMisesBridge.lean compiles cleanly under lean -DwarningAsError=true
with zero external dependencies (no Mathlib), 0 sorry, 0 warnings, 0 native_decide,
and 0 custom axioms. Running lean/AuditAxioms.lean confirms that all 19 ex-
ported theorems depend exclusively on Lean’s standard core axioms (propext,
Quot.sound, and Classical.choice where rational order tactics invoke classicality):
weighted_turan_factorization, weighted_turan_pos, riccati_barrier_identity,
wronskian_antisym_identity, T12_polynomial_identity, T13_polynomial_identity,
T24_polynomial_identity, T_adj_step_identity, single_bessel_R_sq_and_deficit,
master_brackets_vanish_at_R_zero, saddle_cancellations_and_Ep_sum,
corrected_two_term_threshold, pi_endpoint_telescoping_identities,
tp2_taylor_coeff_pos, bessel_termwise_denom_bound, tail_ratio_M_bound,
small_beta_rational_closure, outward_round_sound, and interval_add_sub_sound.
Analytic inputs from Bessel function theory (the differential/three-term recurrences and series
positivity) are proved directly in prose from classical definitions [12, 9]; the Lean 4 module
formalizes every finite algebraic, polynomial, rational-closure, and integer outward-rounding step
without circularity.
AST-audited zero-float Python suite and independent cross-check. Running python
src/ast_zero_float_audit.py verifies via Python’s AST that src/exact_verify.py and
src/dyadic_certificates.py contain zero floating-point literals, zero float()/round() calls,
and zero imports of numerical floating-point libraries. Executing pytest -W error -v replays
the AST audit, all SymPy symbolic identities, the nested 53-box Theorem 4.5 and 4-witness
β = 20 pure-integer dyadic certificates, the independent mpmath.iv cross-check, and vector figure
integrity in under 10 seconds.
Precision policies. Every high-precision diagnostic obeys explicit cancellation-aware policies:
dps ≥ 2.2β + 40 near t→π (mirror cancellation) and dps ≥ 1.2β + 80 for c3-type alternating
sums. Appendix B preserves the 15-item audit ledger of formulation and numerical artifacts
caught during development.
A Self-Contained Proof of the Weighted Turán-Type Lemma
We give a completely self-contained proof of Theorem A.2, replacing the misquoted upper bound
in version 1 with an elementary five-line Riccati barrier proof of the calibrated Amos–Segura
bound.
Lemma A.1 (Exact; calibrated Amos–Segura upper bound via Riccati barrier). For every real
order m≥ 0 and every x> 0, set a := m + 1 2 and ρm(x) := Im+1(x)/Im(x). Then
ρm(x) <Um(x) := x a + √ a2 + x2 . (29)
Proof. This is the sharp upper bound of Amos [1, Eq. (11)] and Segura [11, Thm. 2, Eq. (16)]
(evaluated at ν = m + 1 ≥ 1; note that the companion bound in Ruiz-Antolín and Segura [10]
with
√
(ν + 1/2)2 + x2 in the denominator is a lower bound, not an upper bound). We prove (29)
directly in five lines.
From the classical modified Bessel differential recurrences I′ m+1(x) = Im(x) − m+1 x Im+1(x)
and I′ m(x) = Im+1(x) + m xIm(x) [9, §10.29.2], the ratio y(x) := ρm(x) > 0 satisfies the Riccati
ODE
y′(x) = I′ m+1Im −Im+1I′ m
I2m = 1 − 2m + 1 x y(x) −y(x)2 = 1 − 2a x y(x) −y(x)2. (30)
17

--- Page 18 ---
For Um(x) = x/(a +
√
a2 + x2) > 0, direct algebra (Lean 4: riccati_barrier_identity) gives
1 − 2a x Um(x) −Um(x)2 = 0, and differentiating yields U′ m(x) = aUm(x) x √ a2+x2 > 0 for all x > 0. As
x↓ 0, the power series of Im and Im+1 give
y(x) = x 2(m + 1) + O(x3), Um(x) = x 2m + 1 + O(x3).
Since 2(m + 1) > 2m + 1 > 0, there exists δ > 0 such that y(x) < Um(x) on (0,δ). If
y(x) ≥ Um(x) for some x > 0, let x0 := inf{x > 0 : y(x) ≥ Um(x)} > 0. By continuity,
y(x0) = Um(x0) and y(x) < Um(x) on (0,x0), which forces y′(x0) ≥ U′ m(x0) > 0. However,
substituting y(x0) = Um(x0) into (30) gives y′(x0) = 1 − 2a x0 Um(x0) −Um(x0)2 = 0 <U′ m(x0), a contradiction. Hence y(x) <Um(x) for all x> 0.
Theorem A.2 (Exact; weighted Turán-type monotonicity [6]). For every x> 0 and every real
m≥ 1, with ϕm := am/bm formed from (1) at argument x, we have ϕm <ϕm+1. Equivalently,
with ρµ = Iµ+1(x)/Iµ(x),
1
m
(
(m− 1)ρ−2 m−1 + (m + 1)ρ2 m
)
< 1 m + 1 ( mρ−2 m + (m + 2)ρ2 m+1 ) .
Proof. Set u := ρm(x) > 0, v := 1/u, c := 1/x> 0, S := u+v, and P := v−u. By the three-term
modified Bessel recurrence Iν−1(x)−Iν+1(x) = 2ν x Iν(x) [9, §10.29.1], we have ρ−1 m−1 = u+2mc and
ρm+1 = v− 2(m + 1)c. Substituting these into ϕm+1 −ϕm and clearing the positive denominator
m(m + 1) gives the numerator
∆m := m
(
mv2 + (m + 2)(v− 2(m + 1)c)2) − (m + 1) ( (m− 1)(u + 2mc)2 + (m + 1)u2) .
Expanding and collecting terms yields the exact algebraic factorization (Lean 4:
weighted_turan_factorization)
∆m = 2m(m + 1)
[
(S− 3c)
(
P − (2m + 1)c
)
+ (2m + 1)c2
]
. (31)
By Lemma A.1, 0 < u < Um(x), where 1/Um(x) −Um(x) = 2a/x = (2m + 1)c. Because
w↦→w−1 −w is strictly decreasing on (0,∞), we obtain P = v−u> (2m + 1)c. Furthermore,
S = P + 2u > (2m + 1)c ≥ 3c for all m ≥ 1. Hence every term inside the brackets of (31) is
strictly positive, proving ∆m > 0 (Lean 4: weighted_turan_pos) and thus ϕm <ϕm+1.
B Audit Trail (Ghost Ledger)
Table 4 preserves the audit ledger of numerical, analytic, and formulation artifacts caught during
the development of version 1 and the version 2 upgrade, together with the permanent verification
rule each catch produced.
References
[1] D. E. Amos. Computation of modified Bessel functions and their ratios. Mathematics of
Computation, 28(125):239–251, 1974.
[2] Sudhakar Dharmadhikari and Kumar Joag-Dev. Unimodality, Convexity, and Applications.
Academic Press, 1988.
[3] Lluis Eriksson. Global ratio monotonicity for a killed von Mises bridge.
AIRR Record ARR-2026-3CEWH763KG84B8TM, 2026. https://airr.science/papers/
ARR-2026-3CEWH763KG84B8TM/.
18

--- Page 19 ---
Table 4: Audit trail of caught artifacts and resulting verification rules.
# Artifact caught Permanent rule produced
1 Random TP2 scan missed adversarial corners Targeted corner search; adversarial grids mandatory
2 Verification cell with unbound parameter Explicit binding rule for inline diagnostics
3 Near-π scan at low precision gave false violation Precision rule dps ≥ 2.2β + 40 for t≥ 2,β > 30
4 Stale-PDF claim misattributed Exact provenance ledger tied to SHA-256 digests
5 Float64 CDF increments outside [−1, 1] Zero-float pure-integer dyadic interval preference
6 t = 2,β = 240 residue drift Boundary t≥ 2 included in precision policy
7 I1 series truncated at 60 terms for z≤ 480 Adaptive series cutoffs with explicit geometric tails
8 c3 sign flip at β = 120 from cancellation Alternating-sum rule dps ≥ 1.2β + 80
9 R = 0 corner misplaced at (1, 1) Complete critical-point census in both prose and code
10 Single-saddle c3 prefactor off by factor 2 Exact parity invariance proof (Lemma 7.2)
11 I1 lower bound dropped negative tail Separate sign-audit pass for every analytic inequality
12 Fixed quadratic window at π provably false Moving boundary π−C/β in Conjecture 8.2
13 Thm. 3.1 Proof 2 missing Haar normalization Explicit 1/(2π) and K2 = 1 +
∫I0 (2β)
1 1Aλ dλ
14 Misquoted lower bound for ρm <Um (v1 App. A) Self-contained Riccati barrier proof (Lemma A.1)
15 Factor-of-2 slip in two-term threshold (v1 Sec. 8) Exact SymPy + Lean 4 check of 3
√
2/4 (Rem. 8.3)
[4] Lluis Eriksson. Parity barriers for decoupling inequalities: Why no com-
parison functional of bounded marginal order can certify uniform decoupling.
AIRR Record ARR-2026-5HRC3PS9HZ9WDAA5, 2026. https://airr.science/papers/
ARR-2026-5HRC3PS9HZ9WDAA5/.
[5] Lluis Eriksson. Recurrence–Amos proof of the unit-step order-monotonicity of
(log iν)′, with a Feynman–Hellmann application to two-dimensional lattice gauge the-
ory. AIRR Record ARR-2026-5PXDYNR2ER89HTQG, 2026. https://airr.science/papers/
ARR-2026-5PXDYNR2ER89HTQG/.
[6] Lluis Eriksson. A weighted Turán-type monotonicity lemma for modified Bessel functions
via the calibrated Amos bound, with an application to the ordering of a surface expansion
in two-dimensional lattice gauge theory. AIRR Record ARR-2026-72G1SSCNNG8YDVC2, 2026.
https://airr.science/papers/ARR-2026-72G1SSCNNG8YDVC2/.
[7] Samuel Karlin and James McGregor. Coincidence probabilities. Pacific Journal of Mathe-
matics, 9(4):1141–1164, 1959.
[8] Kanti V. Mardia and Peter E. Jupp. Directional Statistics. John Wiley & Sons, 2000.
[9] NIST Digital Library of Mathematical Functions. NIST digital library of mathematical
functions. https://dlmf.nist.gov/, 2024. Release 1.2.1; Section 10.23 (Addition Theorems)
and Section 10.29 (Recurrence Relations and Derivatives).
[10] Diego Ruiz-Antolín and Javier Segura. A new type of sharp bounds for ratios of modified
Bessel functions. Journal of Mathematical Analysis and Applications, 443(2):1232–1246,
2016.
[11] Javier Segura. Bounds for ratios of modified Bessel functions and associated Turán-type
inequalities. Journal of Mathematical Analysis and Applications, 374(2):516–528, 2011.
[12] G. N. Watson. A Treatise on the Theory of Bessel Functions. Cambridge University Press,
2nd edition, 1944.
19
