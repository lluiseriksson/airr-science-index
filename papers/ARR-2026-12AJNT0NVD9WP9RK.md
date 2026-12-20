# Exact Quantum Thermomajorization and Athermality Geometry: Supporting-Tangent Catalytic Amplification Ceilings, All-d ETO Depletion Laws, Harmonic-Geometric-Arithmetic Coherence Bounds, Single-Qubit Catalysis No-Go, and Correlated Thermal-Catalysis Floors

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-12AJNT0NVD9WP9RK/](https://airr.science/papers/ARR-2026-12AJNT0NVD9WP9RK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-12AJNT0NVD9WP9RK/ARR-2026-12AJNT0NVD9WP9RK-v1.pdf](https://airr.science/papers/ARR-2026-12AJNT0NVD9WP9RK/ARR-2026-12AJNT0NVD9WP9RK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-12AJNT0NVD9WP9RK` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Information, Mathematical Physics, Convex Analysis
- **Keywords:** thermomajorization, quantum thermodynamics, athermality, thermal operations, elementary thermal operations, Gibbs-preserving maps, quantum catalysis, correlated catalysis, Renyi divergence, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.67/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202612ajnt0nvd9wp9rk.v1](https://n2t.net/ark:/77985/a1arr202612ajnt0nvd9wp9rk.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Quantum Thermomajorization and Athermality Geometry: Supporting-Tangent Catalytic Amplification Ceilings, All-d ETO Depletion Laws, Harmonic-Geometric-Arithmetic Coherence Bounds, Single-Qubit Catalysis No-Go, and Correlated Thermal-Catalysis Floors. AIRR.SCIENCE, ARR-2026-12AJNT0NVD9WP9RK (v1). https://airr.science/papers/ARR-2026-12AJNT0NVD9WP9RK/

```bibtex
@article{arr_2026_12ajnt0nvd9wp9rk,
  author  = {Lluis Eriksson},
  title   = {{Exact Quantum Thermomajorization and Athermality Geometry: Supporting-Tangent Catalytic Amplification Ceilings, All-d ETO Depletion Laws, Harmonic-Geometric-Arithmetic Coherence Bounds, Single-Qubit Catalysis No-Go, and Correlated Thermal-Catalysis Floors}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-12AJNT0NVD9WP9RK (v1)},
  url     = {https://airr.science/papers/ARR-2026-12AJNT0NVD9WP9RK/},
}
```

## Abstract

In the resource theory of quantum thermodynamics, deterministic and probabilistic state transitions under thermal operations (TO), elementary thermal operations (ETO), Gibbs-preserving maps (GPM), and catalytic extensions are governed by thermomajorization relative to an ambient Gibbs state gamma_S = diag(g_1,..., g_d), yet sharp non-asymptotic closed laws quantifying catalytic probabilistic amplification, operational gaps among ETO subsetneq TO subsetneq GPM, finite-temperature dimensional catalysis thresholds, and residual system-catalyst correlations remain incomplete. We establish five unified, non-asymptotic structural theorems valid across all system dimensions d >= 2 and catalyst dimensions k >= 1. First, via supporting-tangent duality of concave thermomajorization Lorenz curves, we prove that while thermal-bath (c = g_C, R = 1) catalysts give P_max^(g x g_C)(p x c -> q x c) = P_0 identically, every non-Gibbs catalyst (c != g_C, R:= max_j c_j/(g_C)_j = exp(D_inf(c||g_C)) > 1, C_*:= sum_{j: c_j/(g_C)_j = R} c_j in (0, 1]) obeys the universal catalytic thermal amplification ceiling P_max^(g x g_C)(p x c -> q x c) <= ((R - C_*)/(1 + C_*(R - 2)))*P_0 <= min(exp(D_inf(c||g_C)), C_*^(-1))*P_0; we prove asymptotic sharpness for every (R > 1, C_* in (0, 1)) on every two-shell catalyst via an explicit 3-level family, immediately deducing both thermal-bath (R = 1) and pure-eigenstate (C_* = 1) catalyst uselessness as well as the exact degenerate-catalyst ceiling sup P_c/P_0 = (sqrt(k) + 1)/2 (yielding the silver-ratio ceiling (1 + sqrt(2))/2 approx 1.2071 for k = 2; Theorem 2.1 and Corollary 2.1). Second, for all d >= 3 and every ordered Gibbs spectrum g in Delta_d^(down, >0), we construct the convex Subset-Product Polytope M_d(g):= {v in Delta_d: sum_{j in S} v_j <= 1 - prod_{j in S}(1 - g_j/g_1) for all S subseteq {2,..., d}} and prove it is invariant under every 2-level ETO, yielding the exact ground-state depletion floor min_{q' in conv(ETO(e_1))} q'_1 = prod_{j=2}^d (1 - g_j/g_1) and the exact all-d TO-vs.-ETO L^1 gap 2*[prod_{j=2}^d (1 - g_j/g_1) - max(0, 2 - g_1^(-1))] to the ground-state-depleted TO target, uniquely maximized at g* = (1/2, 1/(2(d-1)),..., 1/(2(d-1))) with value 2*(1 - 1/(d-1))^(d-1) -> 2/e (Theorem 3.1). Third, we determine the exact maximum off-diagonal coherence creatable by any CPTP Gibbs-preserving map from an energy eigenstate |k><k| across any pair a != b (g_a >= g_b) for all d >= 2, uncovering a three-regime law governed by the harmonic, geometric, and arithmetic means (H, G, A) of (g_a, g_b) (C^1-smooth at both M = H and M = A for g_a > g_b), recovering the exact arbitrary-diagonal qubit law max |Phi(rho_p)_12| = |p_1 - g_1|/(2*g_1) (Theorem 4.1). Fourth, we prove an exact single-qubit (d = 2) deterministic thermal-catalysis and multi-copy no-go law (p >_g q iff D_{+/-inf}(p||g) >= D_{+/-inf}(q||g), via support reduction for arbitrary c in Delta_k), contrasted with strict probabilistic catalysis already in d = 2 (P_0 = 25/27 -> P_c = 95/97), finite-temperature deterministic catalysis already in d = 3 with a degenerate qubit catalyst, and a catalyst-dimension-free all-alpha >= 1 Renyi probabilistic thermal ceiling (proving failure for every alpha in (0, 1); Theorem 5.1). Fifth, for arbitrary CPTP correlated thermal catalysis under D_inf(p||g) < D_inf(q||g), we prove the mandatory free-energy cost D_inf(omega_C||gamma_C) >= D_inf(q||g) - D_inf(p||g), universal quantum residual correlation floors ||rho_SC - rho_q x omega_C||_1 >= 4*G_{I*}*(r_q - r_p)*C_* and I(S:C)_{rho_SC} >= (8/ln 2)*G_{I*}^2*(r_q - r_p)^2*C_*^2 bits via 4-block energy pinching (saturated with exact equality across all even k = 2m, even against coherent CPTP channels), and a k-independent Gibbs-bath approximate-output floor ||rho_q' - rho_q||_1 >= 2*Delta_th(p -> q; g) via quantum hockey-stick Legendre duality (Theorem 6.1). Twenty-six cleared-denominator algebraic, invariance, and positivity certificates are formally proved in standalone zero-Mathlib Lean 4.36.0 (zero sorry) alongside an AST-audited zero-float SymPy suite.

## Full Text

AIRR.SCIENCE · ARR-2026-12AJNT0NVD9WP9RK v1 [Quantum Information] 7 Dec 2026

Exact Quantum Thermomajorization and
Athermality Geometry:
Supporting-Tangent Catalytic Amplification Ceilings,
All-d ETO Depletion Laws,
Harmonic–Geometric–Arithmetic
Coherence Bounds, Single-Qubit Catalysis No-Go,
and Correlated Thermal-Catalysis Floors
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 7, 2026

Abstract
In the resource theory of quantum thermodynamics, deterministic and probabilistic state
transitions under thermal operations (TO), elementary thermal operations (ETO), Gibbspreserving maps (GPM), and catalytic extensions are governed by thermomajorization relative to an ambient Gibbs state γS = diag(g1 , . . . , gd ), yet sharp non-asymptotic closed laws
quantifying catalytic probabilistic amplification, operational gaps among ETO ⊊ TO ⊊ GPM,
finite-temperature dimensional catalysis thresholds, and residual system–catalyst correlations
remain incomplete. We establish five unified, non-asymptotic structural theorems valid across
all system dimensions d ≥ 2 and catalyst dimensions k ≥ 1. First, via supporting-tangent duality of concave thermomajorization Lorenz curves, we prove that while thermal-bath (c = gC ,
(g)
(g⊗g )
q) identically, every non-Gibbs
R = 1) catalysts give Pmax C (p⊗c → q ⊗c) = P0 := Pmax (p →P
catalyst (c ̸= gC , R := maxj cj /(gC )j = eD∞ (c∥gC ) > 1, C∗ := j:cj /(gC )j =R cj ∈ (0, 1]) obeys
(g⊗g )

R−C∗
the universal catalytic thermal amplification ceiling Pmax C (p ⊗ c → q ⊗ c) ≤ 1+C
P0 ≤
∗ (R−2)

min(eD∞ (c∥gC ) , C∗−1 ) P0 ; we prove asymptotic sharpness for every (R > 1, C∗ ∈ (0, 1)) on every two-shell catalyst via an explicit 3-level family, immediately deducing both thermal-bath
(R = 1) and pure-eigenstate √(C∗ = 1) catalyst uselessness as well as√the exact degeneratecatalyst ceiling sup Pc /P0 = k+1
(yielding the silver-ratio ceiling 1+2 2 ≈ 1.2071 for k = 2;
2
Theorem 2.1 and Corollary 2.1). Second, for all d ≥ 3 and every ordered Gibbs spectrum
P
g ∈Q
∆d↓,>0 , we construct the convex Subset-Product Polytope Md (g) := {v ∈ ∆d : j∈S vj ≤
1 − j∈S (1 − gj /g1 ) for all S ⊆ {2, . . . , d}} and prove it is invariant under every 2-level ETO,
Qd
yielding the exact ground-state depletion floor minq′ ∈conv(ETO(e1 )) q1′ = j=2 (1 − gj /g1 ) and
Qd

the exact all-d TO-vs.-ETO L1 gap 2 j=2 (1 − gj /g1 ) − max(0, 2 − g1−1 ) to the ground1
1
state-depleted TO target, uniquely maximized at g ∗ = ( 21 , 2(d−1)
, . . . , 2(d−1)
) with value
1 d−1
2
2(1 − d−1 )
→ e (Theorem 3.1). Third, we determine the exact maximum off-diagonal coherence creatable by any CPTP Gibbs-preserving map from an energy eigenstate |k⟩⟨k| across
any pair a ̸= b (ga ≥ gb ) for all d ≥ 2, uncovering a three-regime law governed by the harmonic,
geometric, and arithmetic means (H, G, A) of (ga , gb ) (C 1 -smooth at both M = H and M = A
−g1 |
for ga > gb ), recovering the exact arbitrary-diagonal qubit law maxΦ∈GPMg |Φ(ρp )12 | = |p12g
1
(Theorem 4.1). Fourth, we prove an exact single-qubit (d = 2) deterministic thermalcatalysis and multi-copy no-go law (p ≻g q ⇐⇒ D±∞ (p∥g) ≥ D±∞ (q∥g), via support
reduction for arbitrary c ∈ ∆k ), contrasted with strict probabilistic catalysis already in

1


95
d = 2 (P0 = 25
27 → Pc = 97 ), finite-temperature deterministic catalysis already in d = 3
with a degenerate qubit catalyst, and a catalyst-dimension-free all-α ≥ 1 Rényi probabilistic thermal ceiling (proving failure for every α ∈ (0, 1); Theorem 5.1). Fifth, for arbitrary
CPTP correlated thermal catalysis under D∞ (p∥g) < D∞ (q∥g), we prove the mandatory
free-energy cost D∞ (ωC ∥γC ) ≥ D∞ (q∥g) − D∞ (p∥g), universal quantum residual correlation
floors ∥ρSC − ρq ⊗ ωC ∥1 ≥ 4 GI ∗ (rq − rp ) C∗ and I(S : C)ρSC ≥ ln82 G2I ∗ (rq − rp )2 C∗2 bits
via 4-block energy pinching (saturated with exact equality across all even k = 2m, even
against coherent CPTP channels), and a k-independent Gibbs-bath approximate-output floor
∥ρ′q − ρq ∥1 ≥ 2∆th (p → q; g) via quantum hockey-stick Legendre duality (Theorem 6.1).
Twenty-six cleared-denominator algebraic, invariance, and positivity certificates are formally
proved in standalone zero-Mathlib Lean 4.36.0 (zero sorry) alongside an AST-audited zerofloat SymPy suite.

1

Introduction and Thermomajorization Framework

P
Consider a d-dimensional quantum system S with Hamiltonian HS = di=1 Ei |i⟩⟨i| (E1 ≤ E2 ≤
· · · ≤ Ed ) in contact with a heat bath at inverse temperature β > 0, whose thermalP
Gibbs state
−βE
i
is γS = diag(g1 , . . . , gd ) with gi = e
/ZS > 0 ordered as g1 ≥ g2 ≥ · · · ≥ gd > 0 ( di=1 gi = 1,
denoted g ∈ ∆↓,>0
; we write ∆>0
d
d when ordering is not imposed). Under Thermal Operations
(TO) [8, 7], the system interacts via an energy-conserving unitary with an arbitrary thermal
reservoir before tracing out the bath; restricting to energy-diagonal states ρp = diag(p1 , . . . , pd )
(p ∈ ∆d ), a transition p → q is achievable under TO (equivalently under Gibbs-preserving maps
GPMg on diagonal states, i.e. column-stochastic matrices G ≥ 0 satisfying Gg = g [2, 20, 7, 15])
if and only if p thermomajorizes q (p ≻g q).
Formally, the thermomajorization Lorenz curve Lg (p) : [0, 1] → [0, 1] is the concave, nondecreasing,
P piecewise-linear curve
Pm joining (0, 0) through the cumulative points (Gm , Pm ) with
Gm := m
g
and
P
:=
m
r=1 π(r)
r=1 pπ(r) (m = 1, . . . , d), where π sorts the Gibbs-rescaled ratios
pπ(1) /gπ(1) ≥ · · · ≥ pπ(d) /gπ(d) (β-order). Equivalently,
Lg (p)(x) = max

( d
X

ϕi pi : 0 ≤ ϕi ≤ 1,

i=1

d
X

)
ϕi gi = x

(x ∈ [0, 1]),

(1)

i=1

and p ≻g q holds iff Lg (p)(x) ≥ Lg (q)(x) for all x ∈ [0, 1] (equivalently at all breakpoints of
Lg (q)). We denote the thermomajorization polytope of states reachable from p under TO by
Tg (p) := {q ∈ ∆d : p ≻g q}. When deterministic conversion fails (p ̸≻g q), the maximum
(g)
success probability Pmax (p → q) of a heralded probabilistic Gibbs-preserving (or probabilistic
TO) instrument (G0 , G1 ) with G0 , G1 ≥ 0, 1T (G0 + G1 ) = 1T , (G0 + G1 )g = g, and G0 p = P q
is characterized by relative submajorization [1] (existence of G0 ≥ 0 with 1T G0 ≤ 1T , G0 g ≤ g,
G0 p = P q; any such GP
pair via the rank-1 remainder G1 =
0 completes to a Gibbs-stochastic
P
T
T
(g − G0 g)(1 − G0 1) / i (gi − (G0 g)i ) whenever i (gi − (G0 g)i ) > 0, and G1 = 0 otherwise):


Lg (p)(x)
(g)
Pmax (p → q) = min {1} ∪
: x ∈ (0, 1], Lg (q)(x) > 0
∈ (0, 1].
(2)
Lg (q)(x)
Since Lg (p) and Lg (q) are piecewise linear and p ∈ ∆d has Lg (p)(x) > 0 for all x > 0, the
minimum in (2) is strictly positive and attained at a positive breakpoint of Lg (p) or Lg (q).
The resource-theoretic landscape around TO features strict inclusions ETO ⊊ TO ⊊ GPMg [4,
11, 12, 13, 16, 14, 24] and rich catalytic extensions [3, 18, 17, 6, 21, 19, 10]. Yet sharp, nonasymptotic closed laws for finite-dimension catalytic probabilistic amplification, the exact alld L1 gap between ETO and TO, the exact all-d coherence-generation ceiling of GPM, finitetemperature dimensional catalysis thresholds, and finite-k correlated thermal-catalysis trade-offs
have remained fragmented or open. We resolve all five problems in closed form (Table 1).

2


Table 1: Summary of the five exact non-asymptotic structural theorems established in Sections 2–
6.
Result / Regime

Exact Closed Law

Key Geometric
Feature

Proof Mechanism

Thm. 2.1 &
Cor. 2.1
Catalytic ceiling

Pc
R−C∗
R > 1: P
≤ 1+C
∗ (R−2)
0

Pure (C∗ = 1) &
Gibbs (R = 1)
useless;
silver ratio
√
1+ 2
at
k=2
2

Supporting-tangent
Lorenz duality + 1-line
AM–GM

(R = eD∞ (c∥gC ) );
√
Pc
Degenerate gC = uk : sup P
= k+1
2
0

Thm. 3.1 All-d
ETO depletion &
TO gap

Q
g
minconv(ETO) q1′ = dj=2 (1 − g1j );
Q
g
∆∗TO/ETO = 2[ (1 − g1j ) − (2 − g1−1 )+ ]

Global peak
1
2(1 − d−1
)d−1 → 2e
1
( 2 at d = 3, 16
at
27
d = 4)

Subset-Product
Polytope Md (g)
Tij -invariance

Thm. 4.1 All-d
GPM coherence
law

Tri-regime (H, G, A) law on |k⟩⟨k|;
1|
Qubit: max |Φ(ρp )12 | = |p12g−g
1

C 1 -smooth at both
H and A (ga > gb );
min(M,ga )
if ga = gb
2gk

2-constraint
Cauchy–Schwarz +
explicit CPTP channels

Thm. 5.1 d = 2
no-go, d = 3 shift,
Rényi

d = 2:
p ≻g q ⇔ D±∞ (p∥g) ≥ D±∞ (q∥g);

d = 2 prob. boost
→ 95
); d = 3
( 25
27
97
det. catalysis; all
α ∈ (0, 1) fail

Support-reduced D±∞
additivity +
f -divergence
monotonicity

Universal CPTP 4δ
floor (sat. all even
k); bath error
≥ 2∆th

4-block energy pinching
+ hockey-stick
Legendre duality

Thm. 6.1
Correlated
thermal catalysis

2

1/n

max(Pc , Pn

P α 1−α
p g

) ≤ inf α≥1 ( P αi i1−α )1/α
qi gi

D∞ (ωC ∥γC ) ≥ D∞ (q∥g) − D∞ (p∥g);
∥ρSC − ρq ⊗ ωC ∥1 ≥ 4GI ∗ (rq − rp )C∗

Supporting-Tangent Catalytic Thermal Amplification Ceiling

Given a k-dimensional catalyst with state c ∈ ∆k and Gibbs spectrum gC ∈ ∆>0
k , define its peak
Gibbs-rescaled ratio (exponential max-relative entropy) and total peak-shell probability by
n
o
X
cj
cj
R := max
= eD∞ (c∥gC ) ≥ 1, J ∗ := j :
= R , C∗ :=
cj ∈ (0, 1], (3)
1≤j≤k (gC )j
(gC )j
∗
j∈J

P

so that G∗ := j∈J ∗ (gC )j = C∗ /R ∈ (0, 1]. Notice that R = 1 iff c = gC (a free thermal bath),
while C∗ = 1 holds iff c is supported exclusively on a single ratio shell (in particular, for every
pure energy eigenstate c = ej , regardless of how large R = 1/(gC )j may be). We call a catalyst
two-shell if {cj /(gC )j : 1 ≤ j ≤ k} takes exactly two distinct values R > r2 ≥ 0 (which includes
every non-Gibbs qubit catalyst k = 2 with C∗ < 1).
Theorem 2.1 (Supporting-Tangent Catalytic Amplification Ceiling and Sharpness). Let d ≥ 2
and k ≥ 1.
>0
(a) Universal All-d, All-k Amplification Ceiling: For every g ∈ ∆>0
d , gC ∈ ∆k , p, q ∈
(g)
∆d , and c ∈ ∆k , with P0 := Pmax (p → q) and (R, C∗ , G∗ ) defined in (3):

 If c = gC (R = 1, hence C∗ = G∗ = 1, which includes all k = 1 catalysts), then
(g⊗g )
Pmax C (p ⊗ c → q ⊗ c) = P0 identically.
 If c ̸= gC (R > 1, hence k ≥ 2), then 1 + C∗ (R − 2) > 0 strictly (even when C∗ = 1)
and

R − C∗
C∗ (1 − G∗ )
P0 = 2
P0
1 + C∗ (R − 2)
C∗ + G∗ (1 − 2C∗ )


1
D∞ (c∥gC )
≤ min e
,
P0 ,
C∗

(g⊗gC )
Pmax
(p ⊗ c → q ⊗ c) ≤

(4)

with strict inequality in the final bound whenever C∗ < 1. In particular, deterministic
∗ (R−2)
thermal catalysis (p ⊗ c ≻g⊗gC q ⊗ c) with c ̸= gC requires P0 ≥ 1+C
.
R−C∗
3


(b) Exact All-(R, C∗ ) Asymptotic Sharpness: For every two-shell catalyst (c, gC ) (k ≥ 2,
(R−1)
R > 1, C∗ ∈ (0, 1)), set λ∗ := C∗1−C
> 0 and define for 0 < ε ≪ α ≪ 1 the d = 3 family
∗
g(α, ε) := (1 − α − ε, α, ε),

p(α) := (1 − λ∗ α, 0, λ∗ α),

q := (0, 1, 0).

(5)

(g⊗gC )

R−C∗
Then limα→0+ limε→0+ Pmax (g)(p⊗c→q⊗c) = 1+C
identically. Taking C∗ → 0+ at fixed
∗ (R−2)
Pmax (p→q)

R > 1 saturates the eD∞ (c∥gC ) factor asymptotically.
(g⊗g )

Proof. Part (a). Write Pc := Pmax C (p ⊗ c → q ⊗ c). Note first that Pc ≥ P0 always holds
via the product Gibbs-substochastic map G0 ⊗ IC . If c = gC (R = 1, C∗ = 1), then every
entry of p ⊗ gC has the same Gibbs-rescaled ratio pi /gi as pi , so Lg⊗gC (p ⊗ gC ) = Lg (p) and
Lg⊗gC (q ⊗ gC ) = Lg (q) identically, giving Pc = P0 immediately. Assume now c ̸= gC , so R > 1
(which forces k ≥ 2). Then 1 + C∗ (R − 2) = (1 − C∗ ) + C∗ (R − 1) > 0 strictly (even at C∗ = 1)
and (R − C∗ ) − 1 + C∗ (R − 2) = (1 − C∗ )(R − 1) ≥ 0, so (4) is immediate if P0 = 1. Assume
P0 ∈ (0, 1) and pick x0 ∈ (0, 1] attaining P0 = Lg (p)(x0 )/Lg (q)(x0 ); set A := Lg (p)(x0 ) and
B := Lg (q)(x0 ) > 0, so A = P0 B.
Because Lg (p) is concave and non-decreasing on [0, 1] with Lg (p)(0) = 0, it admits a supporting
tangent line at x0 : there exists a slope s ≥ 0 with sx0 ≤ A such that, setting α := A−sx0 ∈ [0, A],
Lg (p)(x) ≤ α + sx

∀x ∈ [0, 1].

For any horizontal coordinate y ∈ (0, 1] and any fractional allocation 0 ≤ ϕij ≤ 1 satisfying
Pk
P
Pd
j=1 (gC )j xj = y) yields
i=1 ϕij gi ∈ [0, 1] (so
i,j ϕij gi (gC )j = y, setting xj :=
X
i,j

ϕij pi cj ≤

k
X
j=1

cj Lg (p)(xj ) ≤

k
X

cj (α + sxj ) = α + s

j=1

k
X
j=1

cj
(gC )j xj ≤ α + sRy.
(gC )j

Taking the maximum over ϕij gives P
Lg⊗gC (p ⊗ c)(y) ≤ α + sRy for every y ∈ (0, 1]. Meanwhile,
let ψi ∈ [0, 1] attain Lg (q)(x0 ) = B ( i ψi gi = x0 ). Evaluating (2) on (p ⊗ c, q ⊗ c) at two points
y:
P
1. At y = G∗ x0 = CR∗ x0 : testing the product indicator ϕij = ψi 1j∈J ∗ (width j∈J ∗ (gC )j x0 =
G∗ x0 ) gives Lg⊗gC (q ⊗ c)(G∗ x0 ) ≥ C∗ B, while Lg⊗gC (p ⊗ c)(G∗ x0 ) ≤ α + sR(G∗ x0 ) =
α + C∗ sx0 . Thus Pc ≤ α/C∗B+sx0 .
2. At y = x0 : testing ϕij = ψi (width x0 ) gives Lg⊗gC (q ⊗c)(x0 ) ≥ B, while Lg⊗gC (p⊗c)(x0 ) ≤
0
α + Rsx0 . Thus Pc ≤ α+Rsx
.
B
Setting θ := α/A ∈ [0, 1] (so sx0 = (1 − θ)A and A/B = P0 ), we obtain


Pc
θ
≤ min
+ (1 − θ), θ + R(1 − θ) .
P0
C∗
Since R > 1, the first branch is non-decreasing in θ (strictly if C∗ < 1) and the second is
C∗ (R−1)
strictly decreasing. Their unique intersection θ∗ = 1+C
∈ (0, 1] (which equals 1 when
∗ (R−2)
C∗ (1−G∗ )
C∗ = 1) yields (4). Substituting G∗ = C∗ /R gives the equivalent form C 2 +G
. Finally,
∗ (1−2C∗ )
∗


2
(1−C
R 1 + C∗ (R − 2) − (R − C∗ ) = C∗ (R − 1)2 > 0 and C1∗ 1 + C∗ (R − 2) − (R − C∗ ) = C∗∗ ) ≥ 0,
both strictly positive when C∗ < 1.
Part (b). Fix any two-shell catalyst (c, gC ) with R > 1 and C∗ ∈ (0, 1). Since G∗ = C∗ /R <
(R−1)
1−C∗
C∗ < 1, the second-shell ratio r2 = 1−G
satisfies 0 < r2 < 1 < R. Set λ∗ = C∗1−C
. Choose
∗
∗
1
∗
α > 0 small enough that λ α < 2 and α < G∗ (1 − α), and then take ε > 0 sufficiently small (at
∗ α)
∗
2
> R(1−λ
fixed α) so that ε < G∗ α, G∗ (1 − α − ε) > α, 1 − α − ε > α, and λ αr
ε
1−α−ε (ensuring both

4


spike blocks lie strictly before all bulk blocks). On (p, q, g), Lg (p) rises to λ∗ α on [0, ε] and then
1−λ∗ α
increases linearly with slope 1−α−ε
= 1 + O(α) on [ε, 1 − α], whereas Lg (q)(x) = min(1, x/α),
1−λ∗ α
∗
yielding P0 = Lg (p)(α) = λ α + (α − ε) 1−α−ε
= (λ∗ + 1)α + O(α2 + ε).
∗
On (p⊗c, q⊗c), the spike entries (λ α)cj (j = 1, . . . , k) occupy the two initial segments [0, G∗ ε]
(height C∗ λ∗ α) and [G∗ ε, ε] (reaching height λ∗ α), followed immediately by the peak-shell bulk
1−λ∗ α
entries (1−λ∗ α)cj (j ∈ J ∗ ) of slope σ := R 1−α−ε
= R(1+O(α)) spanning width G∗ (1−α−ε) > α.
Hence Lg⊗gC (p⊗c)(y) = λ∗ α+σ(y−ε) is strictly affine across the entire interval [ε, α]. Meanwhile,
because (c, gC ) is two-shell, Lg⊗gC (q ⊗ c) has only two nonzero segments: slope R/α on [0, G∗ α]
(height C∗ ) and slope r2 /α on [G∗ α, α] (height 1), and is constant 1 on [α, 1]. Checking all four
positive breakpoints in (0, α]:
∗

∗ 2

C∗ λ α
 At y = G∗ ε: Lg⊗gC (p ⊗ c)(G∗ ε)/Lg⊗gC (q ⊗ c)(G∗ ε) = (R/α)G
= λ εα → +∞ as ε → 0+ .
∗ε
∗

λ α
→ +∞ as ε → 0+ .
 At y = ε: Lg⊗gC (p ⊗ c)(ε)/Lg⊗gC (q ⊗ c)(ε) = (R/α)ε
ε→0+

∗

∗ α−ε)
−−−−→
 At y = G∗ α: λ α+σ(G
C∗
∗

λ∗
2
∗
2
C∗ + 1 α + O(α ) = (λ + R)α + O(α ).


ε→0+

−−−−→ (λ∗ + R)α + O(α2 ).
 At y = α: λ α+σ(α−ε)
1
Since both numerator and denominator are affine on [G∗ α, α] and Lg⊗gC (p ⊗ c) is non-decreasing
∗
R−C∗
while Lg⊗gC (q ⊗ c) = 1 on [α, 1], we obtain limα→0+ limε→0+ Pc /P0 = λλ∗+R
+1 = 1+C∗ (R−2) .
√

Corollary 2.1 (Pure-State/Bath Uselessness and Degenerate

k+1
Ceiling).
2

(a) Thermal-Bath and Pure-Eigenstate Uselessness: If c = gC (R = 1) or if c is a pure
energy eigenstate c = ej (C∗ = 1, regardless of arbitrarily large D∞ (ej ∥gC ) = ln(1/(gC )j )),
(g⊗g )
(g)
then Pmax C (p ⊗ c → q ⊗ c) = Pmax (p → q) identically for all d, p, q, g.
√

(b) Universal Degenerate-Catalyst Ceiling ( k+1
2 ): For every integer k ≥ 2 and every
degenerate k-dimensional catalyst (HC = 0, gC = uk = ( k1 , . . . , k1 )),
√
(g⊗u )
Pmax k (p ⊗ c → q ⊗ c)
k+1
sup
=
,
(6)
(g)
2
Pmax (p → q)
d≥2, p,q∈∆d , g∈∆>0 , c∈∆k
d

√
√
1−1/ k 
1−1/ k
√1 ,
,
.
.
.
,
(unique
k−1
k−1
k
with m = 1 and c∗max = √1k uniquely

attained asymptotically at the two-shell catalyst c∗ =

up to permutation among all two-shell catalysts,
forced for any catalyst saturating (6)). In particular, a degenerate qubit catalyst (k = 2)
can√ never amplify probabilistic thermal conversion by more than the silver-ratio constant
1+ 2
≈ 1.207107, in sharp contrast to pure-state bipartite entanglement catalysis under
2
LOCC (governed by reverse majorization and Vidal’s tail monotones [23, 9, 5]), where a
single qubit catalyst yields unbounded amplification.
Proof. For Part (a), the lower bound Pc ≥ P0 follows from G0 ⊗IC . When c = gC (R = 1), Pc = P0
is already established in Theorem 2.1(a). When c = ej with c ̸= gC , one has R = 1/(gC )j > 1
and C∗ = 1, so the denominator 1 + C∗ (R − 2) = R − 1 > 0 is strictly positive and (4) evaluates
R−1
to R−1
P0 = P0 , forcing Pc = P0 . For Part (b), let c1 := maxj cj ∈ [ k1 , 1] have multiplicity
m := |J ∗ | ∈ {1, . . . , k}. If m = k then c = uk (Pc = P0 ). For 1 ≤ m ≤ k − 1, we have R = kc1 > 1
and C∗ = mc1 , so (4) becomes
√
√
√
Pc
(k − m)c1
k−m
k−m
k+ m
k+1
√
≤
=
≤ √
=
≤
,
−1
P0
1 + mc1 (kc1 − 2)
2
2 m
mkc1 + c1 − 2m
2 mk − 2m
√
√
by AM–GM (mkc1 + c−1
equality iff c1 = 1/ mk) and strict monotonicity in m ≥ 1
1 ≥ 2 mk, √
(equality uniquely at m = 1, c∗1 = 1/ k). √Since c∗ is two-shell (and the unique two-shell catalyst
up
to permutation with m = 1, c1 = 1/ k), Theorem 2.1(b) certifies asymptotic sharpness of
√
k+1
2 .
5


3

All-d ETO Depletion Law and Exact TO-vs.-ETO Separation

Elementary Thermal Operations (ETOs) [13] are finite compositions of 2-level thermal operations
Eij (λ) (1 ≤ i < j ≤ d, λ ∈ [0, 1]) acting on a single pair of energy levels (i, j) with gi ≥ gj as
convex combinations Eij (λ) = (1 − λ)I + λTij , where the extremal β-swap Tij maps


gj
gj
(Tij v)i := 1 −
vi + vj ,
(Tij v)j :=
vi ,
(Tij v)r := vr (r ∈
/ {i, j}).
(7)
gi
gi
Lostaglio, Alhambra, and Perry [13] showed that ETO ⊊ TO strictly for d ≥ 3. We now determine
the exact all-d ground-state depletion limit of conv(ETO(e1 )) (all arbitrary-length ETO sequences
and convex mixtures starting from the ground state e1 = (1, 0, . . . , 0)) and the exact all-d L1
distance from conv(ETO(e1 )) to a ground-state-depleted TO target q ∗ ∈ Tg (e1 ).
Theorem 3.1 (Subset-Product Invariant Polytope and All-d TO-vs.-ETO L1 Separation). Let
d ≥ 3 and g = (g1 ≥ g2 ≥ · · · ≥ gd > 0) ∈ ∆↓,>0
, and set aj := gj /g1 ∈ (0, 1] (2 ≤ j ≤ d).
d
(a) Exact Eij (λ)-Invariance of the Subset-Product Polytope: Define the convex polytope





X
Y
gj
1−
Md (g) := v ∈ ∆d :
vj ≤ 1 −
∀ S ⊆ {2, . . . , d} .
(8)


g1
j∈S

j∈S


Then e1 ∈ Md (g), and Eij (λ) Md (g) ⊆ Md (g) for every 1 ≤ i < j ≤ d and every
λ ∈ [0, 1]. Consequently, conv(ETO(e1 )) ⊆ Md (g).
(b) Exact Ground-State Depletion Floor and TO-vs.-ETO L1 Gap: Every reachable
distribution q ′ ∈ conv(ETO(e1 )) satisfies
q1′


d 
Y
gj
≥
1−
,
g1

(9)

j=2

attained with exact equality by the (d − 1)-step ETO cascade v ∗ := T1d ◦ · · · ◦ T12 (e1 ).
Moreover, there exists a ground-state-depleted TO state q ∗ ∈ Tg (e1 ) with q1∗ = max(0, 2 −
g1−1 ) whose exact L1 distance to conv(ETO(e1 )) equals




d 
Y
gj
1 
∆∗TO/ETO (e1 ; g) :=
min
∥q ∗ − q ′ ∥1 = 2 
1−
− max 0, 2 −
′
g1
g1
q ∈conv(ETO(e1 ))
j=2

(10)
(in d = 3, this reduces to 2gg22g3
1

for g1 ≥ 12 and 2(1 − gg21 )(1 − gg31 ) for g1 ≤ 12 ).

(c) Exact Universal All-d Peak Law: Maximizing (10) over all ordered Gibbs spectra g ∈
∆d↓,>0 yields
max ∆∗TO/ETO (e1 ; g)
g∈∆↓,>0
d
attained uniquely at g ∗ =
d = 5).


1
= 2 1−
d−1

1
1
1
2 , 2(d−1) , . . . , 2(d−1)


d−1

d→∞

−−−−→

2
≈ 0.735759,
e

(11)

16
81
(giving 21 at d = 3, 27
at d = 4, and 128
at

P
Q
Proof. Part (a). Clearly e1 ∈ Md (g) since
j∈S (e1 )j = 0 ≤ 1 −
j∈S (1 − aj ) for all S ⊆
{2, . . . , d}. Because Md (g) is convex and Eij (λ) = (1 − λ)I + λTij , it suffices to prove Tij (v) ∈
Md (g) for every v ∈ Md (g) and every 1 ≤ i < j ≤ d. Fix v ∈ Md (g) and S ⊆ {2, . . . , d}.
6


P
P
Q
 Case 1 (i = 1, k ≥ 2): Let v ′ := T1k v.QIf k ∈
/ S, then j∈S vj′ = j∈S vj ≤ 1− j∈SP
(1−aj ).
′
′
If k ∈ S, set S := S \ {k} and P := j∈S ′ (1 − aj ). Since vk = ak v1 and v1 ≤ 1 − j∈S ′ vj
(as vr ≥ 0 for all r),
X
X
X
Y
vj′ =
vj + ak v1 ≤ ak + (1 − ak )
vj ≤ ak + (1 − ak )(1 − P ) = 1 −
(1 − aj ).
j∈S

j∈S ′

j∈S ′

j∈S

′
 Case 2 (2 ≤ i < k ≤ d, withPai ≥ ak and
P ρ := gk /gi = ak /ai ∈ (0, 1]): ′ Let v := Tik v.
′
If i, kQ∈
/ S or i, k ∈ S, then j∈S vj = j∈S vj . If i ∈ S, k ∈
/ S, set S := S \ {i} and
′
P := j∈S ′ (1 − aj ). Since vi = (1 − ρ)vi + vk = (1 − ρ)(vi + vk ) + ρvk ,
X
X
X
vj
vj + ρ
vj′ = (1 − ρ)
j∈S

j∈S ′ ∪{i,k}

j∈S ′ ∪{k}


≤ (1 − ρ) 1 − P (1 − ai )(1 − ak ) + ρ 1 − P (1 − ak )
= 1 − P (1 − ak )(1 − ai + ρai ) = 1 − P (1 − ak )(1 − ai + ak ) ≤ 1 − P (1 − ai ),
using the exact identity (1 − ak )(1 − aiQ+ ak ) − (1 − ai ) = ak (ai − ak ) ≥ 0. Finally, if
k ∈ S, i ∈
/ S, set S ′ := S \ {k} and P := j∈S ′ (1 − aj ); since vk′ = ρvi ,
X
X
X

vj′ = (1 − ρ)
vj + ρ
vj ≤ (1 − ρ)(1 − P ) + ρ 1 − P (1 − ai ) = 1 − P (1 − ak ).
j∈S

j∈S ′

j∈S ′ ∪{i}

Thus Tij (Md (g)) ⊆ Md (g) for all 1 ≤ i < j ≤ d, completing Part (a).
Q
P
Part (b). Setting S = {2, . . . , d} in (8) yields 1−q1′ = dj=2 qj′ ≤ 1− dj=2 (1−aj ), proving (9).
Q
Direct induction on the cascade v ∗ = T1d ◦ · · · ◦ T12 (e1 ) gives v1∗ = dj=2 (1 − aj ) and vk∗ =
Q
∗
ak k−1
r=2 (1 − ar ) ≤ ak for every k = 2, . . . , d. For the TO target q :
P
Pd
gj
∗
∗
1
 If g1 ≥ 12 ( dj=2 aj = 1−g
j=2 aj =
g1 ≤ 1), set qj := aj = g1 for j = 2, . . . , d and q1 := 1 −
1
2 − g1 ≥ 0.
P
P
P
 If g1 < 12 ( dj=2 aj > 1), since vj∗ ≤ aj and dj=2 vj∗ = 1 − v1∗ ≤ 1 < dj=2 aj , pick any
q ∗ ∈ ∆d with q1∗ = 0 and vj∗ ≤ qj∗ ≤ aj for all j = 2, . . . , d (in particular q ∗ = v ∗ whenever
g1 = g2 < 21 , where v1∗ = 0).
In both regimes qj∗ /gj ≤ 1/g1 for all j = 1, . . . , d, so Lg (q ∗ )(x) ≤ min(1, x/g1 ) = Lg (e1 )(x),
certifying q ∗ ∈ Tg (e1 ). For every q ′ ∈ conv(ETO(e1 )), q1′ ≥ v1∗ ≥ q1∗ implies ∥q ′ − q ∗ ∥1 ≥
2(q1′ − q1∗ ) ≥ 2(v1∗ − q1∗ ); equality is achieved by q ′ = v ∗ since v1∗ ≥ q1∗ and vj∗ ≤ qj∗ for all
P
j ≥ 2, giving ∥v ∗ − q ∗ ∥1 = (v1∗ − q1∗ ) + dj=2 (qj∗ − vj∗ ) = 2(v1∗ − q1∗ ) identically. In d = 3,
(1 − a2 )(1 − a3 ) − (2 − g1−1 ) = (1 − a2 )(1 − a3 ) − (1 − a2 − a3 ) = a2 a3 = g2 g3 /g12 .
Pd
Qd
1
Part (c). Fix g1 ∈ [ d1 , 1) and let s := 1−g
j=2 aj ∈ (0, d−1]. By AM–GM,
j=2 (1−aj ) ≤
g1 =


s d−1
s
s d−1
with equality iff a2 = · · · = ad = d−1 . Let h(s) := 2 (1 − d−1 )
− max(0, 1 − s)
1 − d−1
s d−1
for s ∈ [0, d − 1]. On s ∈ [1, d − 1] (g1 ≤ 12 ), h(s) = 2(1 − d−1
)
is strictly decreasing in s,


1
s d−2
′
uniquely maximized at s = 1. On s ∈ [0, 1] (g1 ≥ 2 ), h (s) = 2 1 − (1 − d−1
)
> 0 for s > 0, so
1
h(s) is strictly increasing in s and uniquely maximized at s = 1 (g1 = 21 , g2 = · · · = gd = 2(d−1)
),
1 d−1
giving h(1) = 2(1 − d−1
)
→ 2e .

4

All-d Gibbs-Preserving Maps Coherence Bounds: The H–G–A
Law

Thermal operations are time-translation covariant and therefore create identically zero coherence
between distinct energy eigenspaces from any energy-diagonal input ρp . By contrast, Faist,
7


Oppenheim, and Renner [4] proved that Gibbs-preserving CPTP maps (Φ ∈ GPMg , meaning
Φ(γS ) = γS ) can generate coherence from diagonal states already in d = 2. We now determine
the exact maximum off-diagonal coherence |Φ(|k⟩⟨k|)ab | across all dimensions d ≥ 2 and all Gibbs
1
spectra g ∈ ∆>0
d , revealing a C -smooth three-regime law uniting the harmonic, geometric, and
arithmetic means of (ga , gb ).
Theorem 4.1 (All-d GPM Coherence Tri-Regime H–G–A Law and Qubit Diagonal Law).
(a) Exact All-d Eigenstate Pairwise Coherence Law: Let d ≥ 2, g ∈ ∆>0
d , k ∈ {1, . . . , d},
and a ̸= b ∈ {1, . . . , d} with ga ≥ gb > 0. Define the effective budget M := min(gk , 1 − gk ) ∈
(0, 12 ] and the harmonic, geometric, and arithmetic means
H :=

2ga gb
,
ga + gb

G :=

√

ga gb ,

A :=

ga + gb
2

(H ≤ G ≤ A).

Then the exact maximum off-diagonal coherence creatable by any CPTP Gibbs-preserving
map Φ ∈ GPMg from the energy eigenstate |k⟩⟨k| equals

M


,
M ≤ H,


2gk



p
ga gb (ga − M )(M − gb )
max Φ(|k⟩⟨k|)ab =
(12)
, H < M < A,

Φ∈GPMg
g
(g
−
g
)

a
k
b




G


,
M ≥ A,
2gk
which is attained identically by an explicit 2-outcome measure-and-prepare CPTP Gibbspreserving channel. Whenever ga > gb , the piecewise ceiling (12) is C 1 -smooth at both
thresholds M = H and M = A; in the degenerate case ga = gb (where H = G = A = ga , so
a)
the strict middle interval is empty), it collapses to min(M,g
.
2gk
(b) Exact Arbitrary-Diagonal Qubit (d = 2) Coherence Law (recovering [4]): For
every qubit Gibbs spectrum g = (g1 , g2 ) ∈ ∆↓,>0
(g1 ≥ g2 > 0) and every energy-diagonal
2
state ρp = diag(p1 , 1 − p1 ),
max

Φ∈GPMg

Φ(ρp )12 =

|p1 − g1 |
,
2g1

max Cℓ1 Φ(ρp )

Φ∈GPMg


=

|p1 − g1 |
.
g1

(13)

Proof. Part (a). For any Φ ∈ GPMg , set ρj := Φ(|j⟩⟨j|) ⪰ 0 (Tr ρj = 1); Gibbs preservation reads
Pd
Pd
j=1 gj ρj = diag(g). Conversely, any tuple (ρ1 , . . . , ρd ) of density matrices obeying
j=1 gj ρj =
Pd
diag(g) defines a valid CPTP Gibbs-preserving channel Φ(X) := j=1 ⟨j|X|j⟩ρj . Aggregating the
1 P
complement into a single density matrix ρrest := 1−g
j̸=k gj ρj ⪰ 0 (which preserves Tr ρrest = 1
k
and gk ρk + (1 − gk )ρrest = diag(g) without changing ρk !), maximizing |(ρk )ab | over
 all Φ ∈
GPMg is equivalent to maximizing |z|/gk over 2 × 2 principal blocks Gk = xz̄ yz ⪰ 0 and
−x −z 
Gr = ga−z̄
gb −y ⪰ 0 satisfying 0 ≤ x ≤ ga , 0 ≤ y ≤ gb , x + y ≤ gk (from Tr(gk ρk ) = gk ), and
(ga − x) + (gb − y) ≤ 1 − gk (from Tr((1 − gk )ρrest ) = 1 − gk ). By symmetry under (x, y, gk ) ↔
(ga − x, gb − y, 1 − gk ), assume gk ≤ 1 − gk so M = gk ≤ 12 (when gk > 1 − gk , we swap
the roles of Gk and Gr , leaving the bound on |z| symmetric in M = min(gk , 1 − gk )). Then
(ga − x) + (gb − y) ≤ 1 − M holds automatically whenever x + y ≥ ga + gb + M − 1; because
M ≤ 12 and ga + gb ≤ 1, notice ga + gb + M − 1 ≤ M , so the maximization is
max

0≤x≤ga , 0≤y≤gb
max(0, ga +gb +M −1)≤x+y≤M

√

p
1
min xy, (ga − x)(gb − y) .
gk

Consider the three regimes for M ∈ (0, 12 ]:
8


b
1. Regime 3 (M ≥ A = ga +g
2 ): For every feasible (x, y),

p
p

ga gb
G2
min xy, (ga − x)(gb − y) ≤
x(ga − x) y(gb − y) ≤
·
=
,
2 2
4
so |z|/gk ≤ 2gGk . Equality is attained at (x, y) = ( g2a , g2b ), which satisfies x + y = A ≤ M
and x + y = A ≥ ga + gb + M − 1 (since A ≥ ga + gb + M − 1 ⇐⇒ 1 − M ≥ A, which holds
because 1 − M ≥ M ≥ A).
√
a gb
2. Regime 1 (M ≤ H = g2ga +g
): Since x + y ≤ M , AM–GM gives xy ≤ x+y
≤ M
2
2 , so
b
2

H
M
M
M
M
. Setting x = y = M
|z|/gk ≤ 2g
2 gives x ≤ 2 ≤ gb ≤ ga and (ga − 2 )(gb − 2 ) − 4 =
k
ga +gb
ga gb − M
2 (ga + gb ) =
2 (H − M ) ≥ 0, so both PSD constraints and x + y = M ≥
M
.
ga + gb + M − 1 hold with equality |z|/gk = 2g
k

3. Regime 2 (H < M < A, which requires gb < M < ga since gb ≤ H < M < A ≤ ga ): Any
feasible (x, y) satisfies s := x+y ≤ M < A. Set f (x, y) := min xy, (ga −x)(gb −y) . Because
xy = (ga − x)(gb − y) rearranges linearly to gb x + ga y = ga gb , while x + y = s < A < ga ,
a −s)
b)
the unique intersection on the line x + y = s is x∗ (s) = gag(s−g
, y ∗ (s) = gbg(g
(valid
a −gb
a −gb
a −s)(s−gb )
for s ∈ [gb , ga ]), giving common value x∗ (s)y ∗ (s) = ga gb (g
. For s ∈ (H, M ], note
(ga −gb )2

a gb
two exact strict inequalities: first, 2x∗ (s) − s = (ga +ggba)s−2g
> 0 (since s > H), so
−gb
s
∗
x (s) > 2 and the concave parabola x 7→ x(s − x) is strictly decreasing for x ≥ x∗ (s);
second, the concave parabola x 7→ (ga − x)(gb − s + x) peaks at xpeak (s) = ga −g2 b +s , which

2
g 2 +g 2 −s(g +g )
b)
satisfies (ga − gb ) xpeak (s) − x∗ (s) = a b 2 a b > (ga −g
> 0 (since s < A), so
4
(ga − x)(gb − s + x) is strictly increasing on (−∞, x∗ (s)]. Consequently, f (x, s − x) ≤
(ga − x)(gb − s + x) < x∗ (s)y ∗ (s) for every x < x∗ (s) and f (x, s − x) ≤ x(s − x) < x∗ (s)y ∗ (s)
for every x > x∗ (s). Thus on the line x + y = s (s ∈ (H, M ]), f (x, y) ≤ x∗ (s)y ∗ (s); for
2
2
s ≤ H, f (x, y) ≤ s4 ≤ H4 = x∗ (H)y ∗ (H). Finally, (ga − s)(s − gb ) is strictly increasing
on s ∈ [H,
√ A], so its maximum over s ≤ M is attained uniquely at s = M , yielding

|z|/gk =

ga gb (ga −M )(M −gb )
.
gk (ga −gb )

ek , G
e r by setIn all three regimes, extending the 2 × 2 blocks Gk , Gr to d × d PSD matrices G
ting the remaining diagonal entries outside {a, b} proportionally to gi yields valid PSD matrie
e
e
e
ces
√ with Gk + Gr = diag(g), Tr Gk = gk , Tr Gr = 1 − gk . When ga > gb , setting h(M ) :=
ga gb (ga −M )(M −gb )
ga −gb

(g −g )2
a
b
√
g g (g −g )
(ga −gb )· ag b +ga b
a
b

√

h′ (H + ) =

yields h′ (M ) =

ga gb · 2(ga +gb )

√

ga gb (A−M )
√

(ga −gb )

(ga −M )(M −gb )

, which evaluates to h′ (A− ) = 0 and

= 21 , proving C 1 -smoothness at both M = H and M = A (together
2

b)
− (M − A)2 and M 2 (ga − gb )2 − 4ga gb (ga − M )(M − gb ) =
with (ga − M )(M − gb ) = (ga −g
4
2
M (ga + gb ) − 2ga gb ≥ 0).

z
Part (b). For d = 2 with g1 ≥ g2 > 0 (g1 + g2 = 1), writing Φ(|1⟩⟨1|) = az̄ 1−a
and
g1
b
w
Φ(|2⟩⟨2|) = w̄ 1−b , Gibbs preservation forces g1 a + g2 b = g1 (b = g2 (1 − a)) and g1 z + g2 w = 0
1
(w = − gg12 z). Hence Φ(ρp )12 = p1 z + (1 − p1 )w = p1g−g
z. Meanwhile, by Part (a) at d = 2 (where
2
g2
g2
M = g2 ≤ 2g1 g2 = H since 2g1 ≥ 1), the exact maximum of |z| is 2g
(attained at a∗ = 1 − 2g
,
1
1

g2
1|
b∗ = 12 , z ∗ = 2g
, w∗ = − 12 ). Multiplying by |p1g−g
proves (13) (and Cℓ1 = 2|Φ(ρp )12 |).
1
2

5

Single-Qubit Catalysis No-Go, d = 3 Shift, and Rényi Ceiling

In infinite-temperature entanglement/majorization theory (g = ud ), deterministic catalysis and
multi-copy activation are impossible in both d = 2 and d = 3, turning on at d = 4 [9, 10].

9


Building on prior finite-temperature catalysis analyses [3, 18, 14, 10], we give a unified, selfcontained proof of the finite-temperature dimensional shift: deterministic thermal catalysis and
multi-copy activation remain strictly impossible in d = 2 for arbitrary (including rank-deficient)
catalysts, yet probabilistic catalysis already activates in d = 2 and deterministic catalysis already
turns on in d = 3 with an explicit degenerate qubit catalyst. Alongside this, we prove the
exact catalyst-dimension-free all-α ≥ 1 Rényi probabilistic thermal ceiling and show that every
α ∈ (0, 1) fails unconditionally.
Theorem 5.1 (d = 2 No-Go vs. Probabilistic Boost, d = 3 Shift, and All-α ≥ 1 Rényi Ceiling).
(a) Single-Qubit (d = 2) Deterministic No-Go vs. Probabilistic Activation and d = 3
Dimensional Shift:
 For every g ∈ ∆↓,>0
and every p, q ∈ ∆2 ,
2

p ≻g q

⇐⇒

D∞ (p∥g) ≥ D∞ (q∥g) and D−∞ (p∥g) ≥ D−∞ (q∥g),

(14)

where D∞ (v∥g) := ln maxi (vi /gi ) ∈ [0, ∞) and D−∞ (v∥g) := − ln mini (vi /gi ) ∈
[0, +∞] (with − ln 0 := +∞). By support reduction and strict additivity of D±∞
on full-support factors, neither deterministic thermal catalysis (p ⊗ c ≻g⊗gC q ⊗ c,
for any k ≥ 1 and arbitrary c ∈ ∆k ) nor deterministic multi-copy thermal activation
(p⊗n ≻g⊗n q ⊗n , for any n ≥ 1) can ever occur in d = 2.
 By contrast, probabilistic thermal catalysis already activates strictly in d = 2: on g =
9 1
7 3
( 32 , 31 ), p = ( 13 , 23 ), q = ( 10
, 10 ) with degenerate qubit catalyst gC = ( 12 , 12 ), c = ( 10
, 10 ),
(g)

(g⊗g )

C
25
140
one has Pmax (p → q) = 27
< 95
(p ⊗ c → q ⊗ c) (exact surplus 2619
> 0).
97 = Pmax

 Moreover, finite-temperature deterministic thermal catalysis turns on already at d = 3
3 1
1 11
3
with a degenerate qubit catalyst: on g = ( 53 , 10
, 10 ), p = ( 25 , 20
, 20 ), q = ( 15 , 12 , 10
),
1 1
7 3
15
gC = ( 2 , 2 ), c = ( 10 , 10 ), one has p ̸≻g q (P0 = 16 < 1) yet p ⊗ c ≻g⊗u2 q ⊗ c
deterministically.

(b) Catalyst-Dimension-Free All-α ≥ 1 Rényi Probabilistic Thermal Ceiling: For
>0
every d ≥ 2, k ≥ 1, n ≥ 1, g ∈ ∆>0
d , gC ∈ ∆k , p, q ∈ ∆d , and c ∈ ∆k ,


(g⊗gC )
(g ⊗n ) ⊗n
max Pmax
(p ⊗ c → q ⊗ c), Pmax
(p → q ⊗n )1/n

! 
Pd
1−α 1/α
(15)
α
pi gi
,
≤ min1, inf Pi=1
d
α 1−α
α≥1
i=1 qi gi
where α → +∞ recovers eD∞ (p∥g)−D∞ (q∥g) and whenever D1 (p∥g) < D1 (q∥g) the infimum over α > 1 is strictly less than 1 (certifying a k- and n-independent gap below
1). By contrast, every α ∈ (0, 1) fails unconditionally: on g(ϵ) = (1 − ϵ, ϵ), p(ϵ) =
(g(ϵ))
ϵ2
→ 1 as ϵ → 0+ while
(ϵ, 1 − ϵ), q = (1, 0) (0 < ϵ < 21 ), Pmax (p(ϵ) → q) = 1 − 1−ϵ
1/α
19
Fα (p(ϵ)∥g(ϵ))/Fα (q∥g(ϵ))
→ 0 (explicitly, at ϵ = 15 , α = 12 , P0 = 20
> 45 ).
Proof. Part (a). Necessity in (14) holds in all dimensions by monotonicity of D±∞ under thermomajorization. For sufficiency in d = 2 with g1 ≥ g2 > 0: if p1 and q1 lie on the same side of g1 , then
p and q share the same β-order and p ≻g q ⇐⇒ |p1 − g1 | ≥ |q1 − g1 | ⇐⇒ D∞ (p∥g) ≥ D∞ (q∥g).
Suppose p1 < g1 < q1 : then Lg (q) has its sole interior breakpoint at x = g1 (height q1 ), while
Lg (p) has breakpoint (g2 , 1 − p1 ) with g2 ≤ g1 , so Lg (p)(g1 ) = 1 − p1 + (g1 − g2 ) pg11 = 1 − gg12 p1 .
1
Hence p ≻g q ⇐⇒ 1 − gg12 p1 ≥ q1 ⇐⇒ pg11 ≤ 1−q
⇐⇒ D−∞ (p∥g) ≥ D−∞ (q∥g) (which
g2

automatically implies D∞ (p∥g) ≥ D∞ (q∥g) via the exact identity g2 (1 − p1 )g1 − q1 g2 =
g1 (1 − q1 )g1 − p1 g2 + (g1 − g2 )(q1 − g1 ) ≥ 0). Symmetrically, if q1 < g1 < p1 , Lg (q) has

10


its sole interior breakpoint at x = g2 (height 1 − q1 ), while Lg (p)(g2 ) = g2 pg11 , so p ≻g q ⇐⇒
p1
g1

1
≥ 1−q
⇐⇒ D∞ (p∥g) ≥ D∞ (q∥g) (automatically implying D−∞ (p∥g) ≥ D−∞ (q∥g) via
g2


g2 q1 g2 − (1 − p1 )g1 = g1 p1 g2 − (1 − q1 )g1 P
+ (g1 − g2 )(1 − q1 − g2 ) ≥ 0). Now let c ∈ ∆k
be arbitrary, set J+ := {j : cj > 0}, G+ := j∈J+ (gC )j > 0, and g̃C := gC |J+ /G+ ∈ ∆>0
|J+ | .
Zero entries of c append only an identical flat tail of height 1 on [G+ , 1] to both Lorenz curves,
so p ⊗ c ≻g⊗gC q ⊗ c ⇐⇒ p ⊗ c|J+ ≻g⊗g̃C q ⊗ c|J+ . Because c|J+ has full support on J+ ,
both D∞ (c|J+ ∥g̃C ) and D−∞ (c|J+ ∥g̃C ) are finite, so strict additivity D±∞ (v ⊗ c|J+ ∥g ⊗ g̃C ) =
D±∞ (v∥g) + D±∞ (c|J+ ∥g̃C ) permits valid cancellation (even when D−∞ (p∥g) or D−∞ (q∥g) is
+∞), while D±∞ (v ⊗n ∥g ⊗n ) = nD±∞ (v∥g) directly for every n ≥ 1. Hence any p ̸≻g q violates
at least one of D∞ or D−∞ on the tensor product, ruling out all finite-k deterministic catalysis
and all finite-n multi-copy activation in d = 2.
5/6
For the d = 2 probabilistic witness, Lg (p)( 32 ) = 23 + 13 · 12 = 65 gives P0 = 9/10
= 25
27 , while
1 1 1 1
direct evaluation of the 4-level Lorenz curves of p ⊗ c and q ⊗ c against g ⊗ u2 = ( 3 , 3 , 6 , 6 )
25
140
4
11
3
2
yields Pc = 95
97 = 27 + 2619 . For the d = 3 deterministic witness, Lg (p)( 10 ) = 20 + 10 · 3 =
3
4
4
15
4 < 5 = Lg (q)( 10 ) (P0 = 16 ), whereas scaling g ⊗ u2 by 20 and p ⊗ c, q ⊗ c by 200 puts the
cumulative Lorenz points of p ⊗ c at {(0, 0), (1, 77), (2, 110), (8, 166), (14, 190), (17, 197), (20, 200)}
and those of q ⊗ c at {(0, 0), (1, 42), (4, 112), (5, 130), (8, 160), (14, 188), (20, 200)}; testing all five
interior breakpoints of q ⊗ c (42 ≤ 77, 336 ≤ 386, 390 ≤ 414, 160 ≤ 166, 188 ≤ 190) proves
p ⊗ c ≻g⊗u2 q ⊗ c.
Part (b). Let G0 ≥ 0 be any Gibbs-substochastic matrix on Cd ⊗ Ck satisfying 1T G0 ≤ 1T ,
G0 (g⊗gC ) ≤ g⊗gC , and G0 (p⊗c) = P (q⊗c). Write w := g⊗gC and u := p⊗c, v := q⊗c. For every
ws
α ≥ 1, ϕ(t) := tα is convex, non-decreasing on [0, ∞) with ϕ(0) = 0. Define Wrs := (G0w)rs
≥ 0;
r
P
P
(G0 w)r
since
≤ 1, adding the slack (1 − s Wrs )ϕ(0) = 0 and applying Jensen’s
s Wrs =
wr
inequality gives
!
 
X  vr α X
X X
X
us
u
s
α
P
wr
≤
wr
Wrs ϕ
=
wr ϕ
Wrs
wr
ws
ws
r
r
s
r
s
!  


X
X X
us α
us α
≤
.
=
ws
(G0 )rs ws
ws
ws
s
s
r

P
, multiplicativity Fα (p⊗c∥g ⊗gC ) = Fα (p∥g)Fα (c∥gC ) and cancellaSetting Fα (a∥b) := i aαi b1−α
i
tion of Fα (c∥gC ) ≥ 1 > 0 yield P ≤ (Fα (p∥g)/Fα (q∥g))1/α ; the identical argument on p⊗n → q ⊗n
1/n
d
yields Pn ≤ (Fα (p∥g)/Fα (q∥g))1/α . As α → 1+ , dα
ln Fα (p∥g) α=1 = D1 (p∥g) (since g ∈ ∆>0
d
guarantees supp(p) ⊆ supp(g)), so D1 (p∥g) < D1 (q∥g) forces Fα (p∥g) < Fα (q∥g) for sufficiently
small α − 1 > 0. Finally, for any α ∈ (0, 1), on g(ϵ) = (1 − ϵ, ϵ), p(ϵ) = (ϵ, 1 − ϵ), q = (1, 0)
(g(ϵ))
ϵ
ϵ2
(0 < ϵ < 21 ), Lg(ϵ) (p(ϵ))(1 − ϵ) = (1 − ϵ) + (1 − 2ϵ) 1−ϵ
= 1 − 1−ϵ
= Pmax (p(ϵ) → q) → 1 as
ϵ → 0+ , whereas


Fα (p(ϵ)∥g(ϵ))
Fα (q∥g(ϵ))

1/α

 α
1/α
1/α ϵ→0+
ϵ (1 − ϵ)1−α + (1 − ϵ)α ϵ1−α
=
= ϵα + ϵ1−α (1 − ϵ)2α−1
−−−−→ 0
1−α
(1 − ϵ)

19
since both α > 0 and 1 − α > 0 (at ϵ = 15 , α = 12 : P0 = 20
> 45 ).

6

Correlated Thermal Catalysis: Universal 4δ Floors and Bath
Error Law

Allowing residual system–catalyst correlations in the final joint state ρSC = ΦSC (ρp ⊗ ωC ) (under
a CPTP Gibbs-preserving channel ΦSC (γS ⊗ γC ) = γS ⊗ γC with exact marginals TrC ρSC = ρq
and TrS ρSC = ωC ) collapses all Rényi free-energy constraints to the single Helmholtz free-energy
drop D1 (p∥g) > D1 (q∥g) in the k → ∞ limit [17, 21, 19, 10]. Complementing entropy-based
11


trade-offs [19] and smoothed thermomajorization bounds [7, 22], we prove exact non-asymptotic
free-energy, trace-distance, and mutual-information floors valid for every CPTP Gibbs-preserving
channel ΦSC (including arbitrary quantum coherence and entanglement), show that 4-block energy pinching locks the universal quantum trace-distance constant to 4 (saturated with exact
equality across all even catalyst dimensions k = 2m), and establish a k-independent approximateoutput floor for Gibbs-bath catalysts.
Theorem 6.1 (Universal Correlated Thermal-Catalysis Floors and Bath Error Law). Let d ≥ 2,
>0
k ≥ 1, γS = diag(g) (g ∈ ∆>0
d ), γC = diag(gC ) (gC ∈ ∆k ), ρp = diag(p), ρq = diag(q),
and ωC = diag(c) (c ∈ ∆k ). Let ΦSC be any CPTP Gibbs-preserving channel on Cd ⊗ Ck
(ΦSC (γS ⊗ γC ) = γS ⊗ γC ) producing ρSC := ΦSC (ρp ⊗ ωC ).
(a) Mandatory Catalyst Free-Energy Cost and Exact Universal 4δ Quantum Correlation Floor: Suppose TrC ρSC = ρq , TrS ρSC = ωC , and rp := maxi (pi /gi ) < rq :=
maxi (qi /gi ) (i.e. D∞ (p∥g) < D∞ (q∥g), where uncorrelatedPcatalysis is impossible for all k).
Define the peak-ratio shells I ∗ := {i : qi /gi = rq }, GI ∗ := i∈I ∗ gi , rc := maxj (cj /(gC )j ) =
P
eD∞ (c∥gC ) , J ∗ := {j : cj /(gC )j = rc }, and C∗ := j∈J ∗ cj . Then necessarily
D∞ (ωC ∥γC ) ≥ D∞ (q∥g) − D∞ (p∥g) > 0

(16)

(forbidding Gibbs-bath catalysts ωC = γC altogether), and for every CPTP Gibbs-preserving
channel ΦSC (including arbitrary output coherence and system–catalyst entanglement),
∥ρSC − ρq ⊗ ωC ∥1 ≥ 4 GI ∗ (rq − rp ) C∗ ,
(17)
8
I(S : C)ρSC ≥
G2I ∗ (rq − rp )2 C∗2 (bits).
ln 2
Moreover, the universal factor 4 in (17) is attained with exact equality for every even catalyst
3 3 3 1
7 1 1 7
dimension k = 2m (m ≥ 1) on g = ( 51 , 15 , 51 , 25 ), p = ( 10
, 10 , 10 , 10 ), q = ( 20
, 5 , 10 , 20 ),
3 1
1
3
∗
gC = u2m , and c = ( 4 , 4 ) ⊗ um (where I = {1}, GI ∗ = 5 , 4GI ∗ (rq − rp )C∗ = 20
).
(b) Gibbs-Bath No-Go and k-Independent Approximate-Output Floor: If ωC = γC is
a thermal bath of arbitrary dimension k ≥ 1 and p ̸≻g q, then exact correlated catalysis is
impossible; moreover, for any CPTP Gibbs-preserving map ΦSC producing ρSC = ΦSC (ρp ⊗
γC ) with approximate system output ρ′q := TrC ρSC ,
∥ρSC − ρq ⊗ γC ∥1 ≥ ∥ρ′q − ρq ∥1 ≥ 2 ∆th (p → q; g) > 0,
(18)

where ∆th (p → q; g) := maxx∈[0,1] Lg (q)(x) − Lg (p)(x) + > 0 (cf. [7, 22]) is strictly independent of both k and the bath Hamiltonian HC .
Proof. Part (a). By definition of rp and rc , ρp ⊗ ωC ⪯ rp rc (γS ⊗ γC ). Because ΦSC is positive
and Gibbs-preserving,
ρSC = ΦSC (ρp ⊗ ωC ) ⪯ rp rc (γS ⊗ γC ).
(19)
Tracing out C yields ρq ⪯ rp rc γS , hence rq ≤ rp rc , proving (16). Next, let DS ⊗ DC be the
CPTP energy-basis dephasing channel on Cd ⊗ Ck , and denote the energy-diagonal distribution
of (DS ⊗ DC )(ρSC ) by PSC (i, j) := ⟨i, j|ρSC |i, j⟩. Because ρq , ωC , γS , and
P γC are energydiagonal,
D
⊗
D
leaves
ρ
⊗
ω
invariant,
preserves
both
exact
marginals
(
q
S
C
C
j PSC (i, j) = qi ,
P
P
(i,
j)
=
c
),
preserves
the
diagonal
operator
cap
P
(i,
j)
≤
r
r
g
(g
)
j
p c i C j from (19), and
SC
i SC
contracts trace norm:
∥ρSC − ρq ⊗ ωC ∥1 ≥ ∥(DS ⊗ DC )(ρSC ) − ρq ⊗ ωC ∥1 = ∥PSC − q ⊗ c∥1 .
P
P
Set ∆ij := PSC (i, j) − qi cj , which has zero row and column sums ( j ∆ij = 0, i ∆ij = 0), and
write δ := GI ∗ (rq − rp )C∗ > 0. Using qi = rq gi for i ∈ I ∗ and rc (gC )j = cj for j ∈ J ∗ , the cap
PSC (i, j) ≤ rp rc gi (gC )j implies
 X  X 
X
X

∆ij ≤
rp rc gi (gC )j − qi cj = −(rq − rp )
gi
cj = −δ.
i∈I ∗ , j∈J ∗

i∈I ∗ , j∈J ∗

i∈I ∗

12

j∈J ∗


Partitioning {1, . . . , d} × {1, . . . , k} into the four disjoint blocks I ∗ × J ∗ , I ∗ × (J ∗ )c , (I ∗ )c × J ∗ ,
and (I ∗ )c × (J ∗ )c , zero marginal sums give:
X
X
X
X
|∆ij | ≥ δ
|∆ij | ≥ δ,
|∆ij | ≥ δ,
|∆ij | ≥ δ,
i∈I ∗ , j∈J ∗

i∈I
/ ∗ , j ∈J
/ ∗

i∈I
/ ∗ , j∈J ∗

i∈I ∗ , j ∈J
/ ∗

P

P

P

(the fourth following because i∈I
/ ∗ ,j ∈J
/ ∗ ∆ij = −
i∈I ∗ ,j ∈J
/ ∗ ∆ij =
i∈I ∗ ,j∈J ∗ ∆ij ≤ −δ). Summing the four disjoint blocks yields ∥ρSC − ρq ⊗ ωC ∥1 ≥ ∥PSC − q ⊗ c∥1 ≥ 4δ, and quantum
1
2
Pinsker’s inequality I(S : C)ρSC = D(ρSC ∥ρq ⊗ ωC ) ≥ 2 ln
2 ∥ρSC − ρq ⊗ ωC ∥1 bits proves (17).
(Equivalently, pinching by the four orthogonal product
, ΠS ⊗ (I − ΠC ),
P projectors ΠS ⊗ ΠC P
(I − ΠS ) ⊗ ΠC , (I − ΠS ) ⊗ (I − ΠC ) with ΠS :=
i∈I ∗ |i⟩⟨i| and ΠC :=
j∈J ∗ |j⟩⟨j| gives
∥M ∥1 ≥ 4| Tr((ΠS ⊗ ΠC )M )| for every zero-marginal Hermitian operator M .)
3 3 3 1
For exact saturation at k = 2, set g = ( 15 , 15 , 15 , 25 ), p = ( 10
, 10 , 10 , 10 ) (rp = 32 ), q =
7 1 1 7
3
( 20
, 5 , 10 , 20 ) (rq = 74 , I ∗ = {1}, GI ∗ = 51 ), gC = ( 21 , 12 ), c = ( 34 , 14 ) (C∗ = 43 , δ = 80
), and


18 10

1 
(2)
15 1  .
PSC :=

80 6 2 
21 7
12
3
Its marginals are exactly (q, c), its L1 distance to q ⊗ c is 80
= 20
= 4δ, and direct comparison of
(2)

all seven interior Lorenz breakpoints confirms p ⊗ c ≻g⊗u2 PSC (realizable by a diagonal thermal
(2m)
(2)
(2m)
operation). For every even k = 2m, PSC := PSC ⊗ um satisfies p ⊗ (c ⊗ um ) ≻g⊗u2m PSC with
(2m)
3
=4δ.
identical trace distance ∥PSC − q ⊗ (c ⊗ um )∥1 = 20
Part (b). If ωC = γC , then Ψ(·) := TrC ΦSC (· ⊗ γC ) is a CPTP Gibbs-preserving map on S
mapping ρp 7→ ρ′q . For any t ≥ 0, the quantum hockey-stick divergence Et (ρ∥γ) := Tr(ρ − tγ)+
obeys data processing under CPTP Gibbs-preserving maps:

Et (ρ′q ∥γS ) ≤ Et (ρp ∥γS ) = max Lg (p)(x) − tx
x∈[0,1]

(Legendre duality of the concave Lorenz curve). Let x∗ ∈ (0, 1) attain ∆th (p → q; g) = Lg (q)(x∗ )−
Lg (p)(x∗ ) > 0, and let t∗ ≥ 0 be a supporting slope of Lg (p) at x∗ so that Et∗ (ρp ∥γS ) =
Lg (p)(x∗ ) − t∗ x∗ . Since Et∗ (ρq ∥γS ) ≥ Lg (q)(x∗ ) − t∗ x∗ and Tr(A)+ − Tr(B)+ ≤ Tr(A − B)+ =
1
2 ∥A − B∥1 for equal-trace Hermitian matrices,
1
1
∥ρSC − ρq ⊗ γC ∥1 ≥ ∥ρ′q − ρq ∥1 ≥ Et∗ (ρq ∥γS ) − Et∗ (ρ′q ∥γS )
2
2
≥ Et∗ (ρq ∥γS ) − Et∗ (ρp ∥γS ) ≥ ∆th (p → q; g),
proving (18) (and impossibility of exact ρ′q = ρq ).

7

Independent Verification Artifacts and Scope Boundary

All quantitative pillars of Theorems 2.1–6.1 are backed by two independent verification artifacts
in https://github.com/lluiseriksson/quantum-thermomajorization-geometry:
1. Standalone Zero-Mathlib Lean 4.36.0 Formalization
(lean/QuantumThermomajorization.lean, lean/AuditAxioms.lean): Contains 26 formally proved
cleared-denominator integer certificates—comprising universally quantified algebraic,
invariance, and positivity lemmas, complete Lorenz-breakpoint certificates for the d = 2
probabilistic, d = 3 deterministic, and 4 × 2 correlated-catalysis witnesses, and rational
benchmark cross-checks (while full Lorenz-curve and CPTP channel constructions reside
in the accompanying SymPy suite)—compiled with -DwarningAsError=true, zero sorry, zero
external imports, and audited via #print axioms to depend exclusively on Lean 4 core
axioms:
13


(b) GPM Coherence gk |Φ(|k⟩⟨k|)ab |

d = 3 (peak 12 at g1 = 12 )

Regime 1 (M ≤ H): M
2

d = 4 (peak 16
at g1 = 12 )
27

Regime 2 (H < M < A):

d → ∞ ceiling 2e ≈ 0.736

Regime 3 (M ≥ A): G
=
2

2
e

Rescaled gk |Φab |

Exact L1 Gap ∆∗TO/ETO

(a) TO-vs.-ETO Gap ∆∗ (e1 ; g)

d = 4: 16
27

0.50

d = 3: 12

√
√

ga gb (ga −M )(M −gb )
ga −gb
ga gb
2

G
2
H
2
3
: |Φ13 | = 25
M = 10

0.25
0.0
1
4

1
3

1
2

2
3

5
6

1

0

g1

0

H

A

1
2

M

Figure 1: Exact operational gaps in ETO ⊊ TO ⊊ GPMg . (a) Exact TO-vs.-ETO L1 separation
1
∆∗TO/ETO (e1 ; g) (Theorem 3.1) along equal-excited Gibbs spectra g2 = · · · = gd = 1−g
d−1 for d = 3
16
(g1 ∈ [ 13 , 1], blue, peak 21 ) and d = 4 (g1 ∈ [ 14 , 1], teal, peak 27
), uniquely maximized at g1 = 12
2
and ascending to e (red). (b) Exact rescaled GPM coherence ceiling gk maxΦ∈GPMg |Φ(|k⟩⟨k|)ab |
1
versus M = min(gk , 1 − gk ) for (ga , gb ) = ( 53 , 10
) (Theorem 4.1), illustrating C 1 -smooth gluing
7
6
at both the harmonic mean H = 35 and the arithmetic mean A = 20
, together with the strict
M G
3
depression below min( 2 , 2 ) (gray dashed) across Regime 2 (hitting |Φ13 | = 25 at gk = M = 10
).
 Theorem 2.1 & Corollary 2.1 (5 theorems): catalytic_tangent_intersection_exact,
catalytic_ceiling_strictly_below_R_and_invC, pure_and_thermal_catalyst_uselessness,
degenerate_catalyst_amgm_sqrt_k_ceiling, and catalytic_sharpness_benchmark_R5_C_half.
 Theorem 3.1 (5 theorems): eto_subset_polytope_core_invariance,
eto_subset_polytope_T1k_step, eto_to_gap_d3_identity_and_continuity,
eto_to_gap_d3_global_peak_half, and eto_to_gap_peak_strict_ascent_d3_d4_d5.
 Theorem 4.1 (4 theorems): hga_mean_chain_exact,
gpm_coherence_tri_regime_gluing_and_dominance, gpm_coherence_boundary_intersection, and
gpm_qubit_regime1_and_positivity.
 Theorem 5.1 (6 theorems): qubit_d2_thermomajorization_dminf_equiv,
qubit_d2_thermomajorization_dinf_equiv, qubit_d2_probabilistic_catalysis_witness,
qutrit_d3_finite_T_deterministic_catalysis_certificate,
renyi_alpha2_thermal_ceiling_cancellation, and renyi_alpha_half_thermal_counterexample.
 Theorem 6.1 & dual benchmark (6 theorems): correlated_thermal_corner_deficit,
classical_4block_zero_marginal_doubling, correlated_thermal_4x2_exact_saturation,
correlated_thermal_min_catalyst_dinf_cost, thermal_bath_hockey_stick_legendre_gap, and
benchmark_qutrit_half_quarter_quarter_dual_gaps.

2. Zero-Float Exact Symbolic and Rational Suite
(scripts/verify_quantum_thermomajorization.py, tests/test_quantum_thermomajorization.py):
Six pytest test functions using exact rational and symbolic SymPy arithmetic exclusively,
enforced by a static AST audit (ZERO_FLOAT_AST_CLEAN):
√

R−C∗
 Exact symbolic derivation of 1+C
and k+1
2 , rational sharpness checks on three
∗ (R−2)
two-shell catalysts at α = 1/2000, and pure-eigenstate/Gibbs-bath uselessness;

 Exact Md (g) invariance checks across seven d = 3, 4 Gibbs spectra under all 2-level
81
β-swaps, exact L1 gap checks against TO targets q ∗ , and global peaks 12 , 16
27 , 128 ;
 Explicit PSD Gibbs-preserving channels verifying exact attainment in all three
(H, G, A) regimes across d = 2, 3, 4, plus the arbitrary-diagonal qubit law;

14


95
 Exact d = 2 probabilistic catalysis witness ( 25
27 → 97 ), d = 3 degenerate-qubit
deterministic catalysis witness, all-α ≥ 1 Rényi ceilings (α ∈ {2, 3, ∞}, catalytic and
n = 2, 3 multi-copy), and the α ∈ (0, 1) counterexample family (verified explicitly at
α ∈ { 14 , 21 , 43 });

 Exact 4 × 2, 4 × 4, and 4 × 6 non-uniform Gibbs saturation matrices (plus a 5 × 2
multi-index |I ∗ | = 2 saturation check) achieving
3
∥ρSC − ρq ⊗ ωC ∥1 = 4GI ∗ (rq − rp )C∗ = 20
, exact 4-block energy pinching contraction,
1
and exact hockey-stick Legendre deficit ∆th = 20
.

Scope Boundary and Open Problems
Theorems 2.1, 3.1, and 5.1 govern energy-diagonal (incoherent) states under thermomajorization,
while Theorems 4.1 and 6.1 hold for fully quantum CPTP Gibbs-preserving channels (allowing
arbitrary output coherence and system–catalyst entanglement). Four open problems emerge
naturally:
1. Tight sharpness of Theorem 2.1(a) for multi-shell catalysts (k ≥ 3): While (4)
holds universally for all non-Gibbs catalysts (k ≥ 2) and is asymptotically sharp for every
two-shell catalyst, characterizing the exact supremum of Pc /P0 when (c, gC ) has three or
more distinct ratio shells remains open.
2. Worst-case TO-vs.-ETO L1 gap over all initial states p ∈ ∆d and targets q ∈
Tg (p): Theorem 3.1 closes the ground-state depletion floor and exact L1 distance from
conv(ETO(e1 )) to the ground-state-depleted TO target q ∗ ∈ Tg (e1 ) for all d ≥ 3 and all g;
determining whether maxp∈∆ , q∈Tg (p), g∈∆↓,>0 minq′ ∈conv(ETO(p)) ∥q − q ′ ∥1 coincides globally
d

d

1 d−1
with 2(1 − d−1
)
(e.g. 12 in d = 3) remains open.

3. Exact all-d GPM ℓ1 -coherence ceiling from general diagonal inputs p ∈ ∆d : Theorem 4.1(a) solves all-d pairwise coherence from any eigenstate |k⟩⟨k| and Part (b) solves
arbitrary
diagonal inputs in d = 2; closing the simultaneous multi-pair ℓ1 -coherence sum
P
|Φ(ρ
p )ab | for d ≥ 3 is an inviting SDP problem.
a̸=b
4. Odd-k saturation and coherent-marginal correlated thermal catalysis: Theorem 6.1(a) establishes the universal CPTP floor 4GI ∗ (rq − rp )C∗ for diagonal marginals
(ρq , ωC ) and saturates it across all even catalyst dimensions k = 2m; characterizing exact
saturation for odd k ≥ 3, and determining the sharp constant when ρq or ωC itself carries
energy coherence (so DS ⊗ DC no longer fixes ρq ⊗ ωC ), remain open.

Acknowledgments and AI-Assistance Disclosure
The author thanks the open-source Lean 4 and SymPy communities for verification tooling. Computational exploration, Lean 4 formalization drafting, zero-float symbolic verification scripting,
and manuscript typesetting were assisted by Google Antigravity, with all mathematical statements, proofs, and verification artifacts audited and approved by the author.

References
[1] Á. M. Alhambra, J. Oppenheim, and C. Perry, Fluctuating states: What is the probability of
a thermodynamical transition?, Phys. Rev. X 6, 041016 (2016).
[2] D. Blackwell, Equivalent comparisons of experiments, Ann. Math. Stat. 24, 265–272 (1953).
[3] F. Brandão, M. Horodecki, N. Ng, J. Oppenheim, and S. Wehner, The second laws of quantum
thermodynamics, Proc. Natl. Acad. Sci. USA 112, 3275–3279 (2015).
15


[4] P. Faist, J. Oppenheim, and R. Renner, Gibbs-preserving maps outperform thermal operations
in the quantum regime, New J. Phys. 17, 043003 (2015).
[5] Y. Feng, R. Duan, and M. Ying, Catalyst-assisted probabilistic entanglement transformation,
IEEE Trans. Inf. Theory 51, 1090–1101 (2005).
[6] G. Gour, D. Jennings, F. Buscemi, R. Duan, and I. Marvian, Quantum majorization and
a complete set of entropic conditions for quantum thermodynamics, Nat. Commun. 9, 5352
(2018).
[7] M. Horodecki and J. Oppenheim, Fundamental limitations for quantum and nanoscale thermodynamics, Nat. Commun. 4, 2059 (2013).
[8] D. Janzing, P. Wocjan, R. Zeier, R. Geiss, and T. Beth, Thermodynamic cost of reliability
and low temperatures: Tightening Landauer’s principle and the second law, Int. J. Theor.
Phys. 39, 2717–2753 (2000).
[9] D. Jonathan and M. B. Plenio, Entanglement-assisted local manipulation of pure quantum
states, Phys. Rev. Lett. 83, 3566–3569 (1999).
[10] P. Lipka-Bartosik, H. Wilming, and N. H. Y. Ng, Catalysis in quantum information theory,
Rev. Mod. Phys. 96, 025005 (2024).
[11] M. Lostaglio, D. Jennings, and T. Rudolph, Description of quantum coherence in thermodynamic processes requires constraints beyond free energy, Nat. Commun. 6, 6383 (2015).
[12] M. Lostaglio, K. Korzekwa, D. Jennings, and T. Rudolph, Quantum coherence, timetranslation symmetry, and thermodynamics, Phys. Rev. X 5, 021001 (2015).
[13] M. Lostaglio, Á. M. Alhambra, and C. Perry, Elementary thermal operations, Quantum 2,
52 (2018).
[14] M. Lostaglio, An introductory review of the resource theory approach to thermodynamics,
Rep. Prog. Phys. 82, 114001 (2019).
[15] A. W. Marshall, I. Olkin, and B. C. Arnold, Inequalities: Theory of Majorization and Its
Applications, 2nd ed., Springer, New York (2011).
[16] P. Mazurek and M. Horodecki, Decomposability and convex structure of thermal processes,
New J. Phys. 20, 053040 (2018).
[17] M. P. Müller, Correlating thermal machines and the second law at the nanoscale, Phys. Rev.
X 8, 041051 (2018).
[18] N. H. Y. Ng, L. Mančinska, C. Cirstoiu, J. Eisert, and S. Wehner, Limits to catalysis in
quantum thermodynamics, New J. Phys. 17, 085004 (2015).
[19] R. Rubboli and M. Tomamichel, Fundamental limits on correlated catalytic state conversions,
Phys. Rev. Lett. 129, 120506 (2022).
[20] E. Ruch, R. Schranner, and T. H. Seligman, The mixing distance, J. Chem. Phys. 69, 386–392
(1978).
[21] N. Shiraishi and T. Sagawa, Quantum thermodynamics of correlated-catalytic state conversion at small scale, Phys. Rev. Lett. 126, 150502 (2021).
[22] R. van der Meer, N. H. Y. Ng, and S. Wehner, Smoothed generalized free energies for thermodynamics, Phys. Rev. A 96, 062135 (2017).
16


[23] G. Vidal, Entanglement of pure states for a single copy, Phys. Rev. Lett. 83, 1046–1049
(1999).
[24] F. vom Ende, Strict monotonicity of the thermomajorization preorder and the structure of
the thermomajorization polytope, J. Math. Phys. 63, 112202 (2022).

17
