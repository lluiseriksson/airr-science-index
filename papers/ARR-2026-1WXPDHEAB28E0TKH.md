# Multi-Degree Telescoping Perspective Barriers and Improved Explicit Poincaré and KLS Constants for Isotropic Log-Concave Measures

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1WXPDHEAB28E0TKH/](https://airr.science/papers/ARR-2026-1WXPDHEAB28E0TKH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1WXPDHEAB28E0TKH/ARR-2026-1WXPDHEAB28E0TKH-v1.pdf](https://airr.science/papers/ARR-2026-1WXPDHEAB28E0TKH/ARR-2026-1WXPDHEAB28E0TKH-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1WXPDHEAB28E0TKH` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Functional Analysis, Probability Theory, Convex Geometry
- **Keywords:** KLS conjecture, Poincare constant, isotropic log-concave measures, Appell tensors, multi-degree perspective barrier, Bernstein polynomial certificates, Lyapunov operator recurrence, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 5.30/10 (5★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261wxpdheab28e0tkh.v1](https://n2t.net/ark:/77985/a1arr20261wxpdheab28e0tkh.v1)

## How to Cite

> Lluis Eriksson (2026). Multi-Degree Telescoping Perspective Barriers and Improved Explicit Poincaré and KLS Constants for Isotropic Log-Concave Measures. AIRR.SCIENCE, ARR-2026-1WXPDHEAB28E0TKH (v1). https://airr.science/papers/ARR-2026-1WXPDHEAB28E0TKH/

```bibtex
@article{arr_2026_1wxpdheab28e0tkh,
  author  = {Lluis Eriksson},
  title   = {{Multi-Degree Telescoping Perspective Barriers and Improved Explicit Poincaré and KLS Constants for Isotropic Log-Concave Measures}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1WXPDHEAB28E0TKH (v1)},
  url     = {https://airr.science/papers/ARR-2026-1WXPDHEAB28E0TKH/},
}
```

## Abstract

We introduce a multi-degree telescoping perspective barrier for the Appell-energy variational method of Balasubramanian and Kasiviswanathan (arXiv:2610.07728v3, 2026), which proposed the first explicit dimension-free Poincare bound C_P(mu) <= 25 (and inverse Cheeger KLS bound C_20c <= 5*sqrt(pi) ~ 8.86227) for all isotropic log-concave probability measures mu on R^n. Whereas a one-step perspective barrier faces an intrinsic zero-remainder asymptotic floor K_{1-step}^* ~ 20.0819 (certified at K = 223/10 = 22.30 in prior work), replacing E_{j-1}/h_{j-1} by a multi-degree convex combination Y_k = sum_{m=m_bot}^k alpha_m (E_m/h_m) preserves exact affine invariance, polynomial reduction to P_{<= j}, perspective concavity under the measure-tilt operator D (with Dg = 0), and exact simultaneous all-degree terminal cumulant cancellation under the single linear test-function perturbation f_t = f_* + t*ell_{B_1} (whose g-variation g_dot = 2|B_1|^2 accounts precisely for the +2 shifts across all active degrees). Within the geometric-weight, linear-barrier, zero-remainder ansatz, inter-degree telescoping lowers the optimal growth constant to the exact closed-form value K_{multi}^* = min_{beta in (0,1)} 4/(beta*(1-beta)) = 16 (uniquely at beta = 1/2, lambda = 3/4). Combining this variational criterion with exact sqrt(y_{j-1}) remainder retention and Bernstein-certified cubic inverse barriers (d = 3..6, B_3 = 601/20 = 30.05), exact-Q multi-degree telescoping certificates (d = 7..100) locked onto an exact geometric envelope at d_1 = 76, a uniform all-d >= 101 infinite-tail theorem proving c_d^2 <= (71/40)*(448/25)^{d-2} for all d >= 3 (K_tail = 448/25 = 17.92, -19.64%), and a 99-step conservative rational Lyapunov induction with monotone tail energy invariant, we prove -- explicitly conditional on the analytic variation framework of arXiv:2610.07728v3 (and Klartag's Cheeger-Poincare inequality arXiv:2303.14938 Eq. 1.4 for C_20c) -- that ||J||_op^2 <= 79/4 = 19.75 (-17.71%), C_P(mu) <= 83/4 = 20.75 (-17.00%), and C_20c <= sqrt(83*pi/4) <= 1009239/125000 = 8.073912 (-8.90%). We also prove an unconditional backward weighted-shift sharpness theorem for the discrete recurrence and independently verify the four-block certificate via an AST-audited zero-float Python verifier (0 floats, 12/12 adversarial tests) and a standalone Init-only Lean 4.36.0 formalization (15 theorems, 0 warnings, 0 sorryAx, 0 Lean.ofReduceBool).

## Full Text

AIRR.SCIENCE · ARR-2026-1WXPDHEAB28E0TKH v1 [Functional Analysis] 11 Dec 2026

Multi-Degree Telescoping Perspective Barriers and
Improved Explicit Poincaré and KLS Constants for
Isotropic Log-Concave Measures
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 11, 2026
Abstract
We introduce a multi-degree telescoping perspective barrier for the Appell-energy variational method of Balasubramanian and Kasiviswanathan (arXiv:2610.07728v3, 2026),
which proposed the first explicit
√ dimension-free Poincaré bound CP (µ) ≤ 25 (and inverse
Cheeger KLS bound C20c ≤ 5 π ≈ 8.86227) for all isotropic log-concave probability measures µ on Rn . Whereas a one-step perspective barrier ϕ(Ej−1 /(hj−1 g)) faces an intrinsic
A
∗
asymptotic floor K1-step
= minβ∈(0,1) ββ (Aβ /2)2/(Aβ −2) ≈ 20.0819 in the zero-remainder
limit (certified at K = 223/10 = 22.30 in [1]), replacing Ej−1 /hj−1 by a multi-degree conPk
vex combination Yk = m=mbot αm (Em /hm ) preserves exact affine invariance, polynomial
reduction to P≤j , perspective concavity under the measure-tilt operator D (with Dg = 0),
and exact simultaneous all-degree terminal cumulant cancellation under the single linear
test-function perturbation ft = f∗ + tℓB1 (whose g-variation ġ = 2|B1 |2 accounts precisely
for the +2 terms across all active degrees). Within the geometric-weight, linear-barrier,
zero-remainder ansatz, inter-degree telescoping lowers the optimal growth constant to the
4
∗
exact closed-form value Kmulti
= minβ∈(0,1) β(1−β)
= 16 (uniquely attained at β = 1/2,
λ = 3/4).
√
Combining this variational criterion with (i) exact yj−1 top-degree remainder retention
and degree-3 concave polynomial inverse barriers certified by exact rational Bernstein
arithmetic for d ∈ {3, 4, 5, 6}, (ii) exact-Q multi-degree telescoping certificates for d ∈
{7, . . . , 100} locked onto an exact geometric envelope at d1 = 76, (iii) a uniform all-d ≥
448 d−2
101 infinite-tail theorem establishing c2d ≤ 71
for all d ≥ 3 (Ktail = 448/25 =
40 ( 25 )
17.92, −19.64%), and (iv) a 99-step conservative rational Lyapunov operator induction
with monotone tail energy invariant, we prove—explicitly conditional on the unrefereed
analytic variation and operator-comparison framework of [1] (and Klartag’s Cheeger–Poincaré
inequality [7] for C20c ):
r
79
83
83π
1009239
2
∥J∥op ≤
= 19.75,
CP (µ) ≤
= 20.75,
C20c ≤
≤
= 8.073912,
4
4
4
125000
improving the standing explicit bounds by −17.71%, −17.00%, and −8.90%. We further
prove an unconditional weighted-shift sharpness theorem showing that the discrete Lyapunov
recurrence is algebraically exact, and independently verify the entire four-block certificate
via both an AST-audited zero-float Python verifier (0 floats, 12/12 adversarial tests) and
a standalone Init-only Lean 4.36.0 formalization (15 theorems, 0 warnings, 0 sorryAx, 0
Lean.ofReduceBool).

1

Introduction

Let Cn denote the class of isotropic log-concave probability measures on Rn : Borel probability
measures µ with log-concave density (with respect to Lebesgue measure on their affine support)
1


satisfying x dµ(x) = 0 and xx⊤ dµ(x) = In . The Poincaré constant CP (µ) and inverse
Cheeger isoperimetric constant ψµ = h−1
µ are defined by
R

R

CP (µ) := sup R
f

Varµ (f )
,
|∇f |2 dµ

ψµ := sup
A

min(µ(A), 1 − µ(A))
,
µ+ (∂A)

where f ranges over non-constant
locally Lipschitz functions with finite gradient energy, and
µ(Aε )−µ(A)
+
µ (∂A) := lim inf ε→0+
denotes the standard Euclidean Minkowski boundary measure
ε
(Aε = {x ∈ Rn : dist(x, A) < ε}). The Kannan–Lovász–Simonovits (KLS) conjecture [6] asks
whether supn≥1 supµ∈Cn CP (µ) and C20c := supn≥1 supµ∈Cn ψµ are finite universal constants
independent of n. Following breakthroughs via stochastic localization [5, 4, 8, 7] and Cheeger–
Poincaré equivalence [3, 2, 9, 10], Balasubramanian and Kasiviswanathan [1] introduced a static
variational method based on Appell cumulant-perturbation energies and centered integration
operators, obtaining the first explicit dimension-free bound CP (µ) ≤ 25 (via ∥J∥2op ≤ 24 and
Appell geometric growth constant K = 223/10 = 22.30). Combined with Klartag’s Cheeger–
Poincaré comparison ψµ2 ≤ πCP (µ) [7, Eq. (1.4)] (valid for every log-concave probability measure
µ on Rn with finite CP (µ) under the Euclidean Minkowski normalization above), this yielded
√
C20c ≤ 5 π ≈ 8.86227.

1.1

Explicit Dependency Scoping and Contributions

Because [1] is a recent unrefereed preprint (arXiv:2610.07728v3) whose main theorem would
itself resolve the KLS conjecture, we maintain a strict separation between unconditional results
proved in full here and conditional consequences that rely on [1]:
• Imported analytic axioms (from [1]): We import verbatim the Appell tensor definition
µ (f ), the compactness and moment-continuity lemma for isotropic log-concave laws in
Bm
fixed dimension n, the second-order measure-perturbation operator D along (θ, s)-tilts
with Dg = 0 for g(µ, f ) := ∥f ∥22,µ , the base bounds h1 = 1 and h2 = 8, the upper and
4
adjustable curvature-variation inequalities for DEj and DEm (with Aβ = 1−β
− 2), and
∗
∗
∗
the centered integration operator comparison J J ⪯ ga (JJ + LL ) (ga (t) = t/(1 + at)
for regular isotropic laws with D2 V ⪰ aI, a > 0), ∥J m L∥2op ≤ hm+1 /((m + 1)!)2 , and
CP (µ) ≤ 1 + ∥J∥2op together with regular approximation as a → 0+ . All concrete bounds
on Ed , ∥J∥2op , CP (µ), and C20c (Corollaries 4.3 and 5.3) are rigorously conditional on these
imported inequalities (and on [7, Eq. (1.4)] for C20c ).
• Self-contained mathematical contributions proved here:
1. Multi-degree telescoping perspective barrier (Theorem 3.1): Given the Appell variation
identities of Section 2, we prove line-by-line that replacing Ek /hk by any convex
P
combination Yk = km=mbot αm (Em /hm ) preserves exact affine invariance, reduction
to P≤j , the perspective D-chain rule (accounting explicitly for ∇θ g and Dg = 0),
and simultaneous all-degree terminal cumulant cancellation from the single scalar
d
stationarity equation dt
Fj (µ∗ , f∗ + tℓB1 ) = 0, including the exact ġ-contribution
t=0
x(1 + uq(u))ġ. Within the geometric-weight, linear-barrier, zero-remainder ansatz, we
∗
prove unconditionally that the optimal growth constant drops from K1-step
≈ 20.0819
4
∗
to the exact closed-form value Kmulti = minβ∈(0,1) β(1−β) = 16 (uniquely at β = 1/2,
λ = 3/4).
√
2. Four-block exact-Q Appell certificate (Theorem 4.2 and Lemma 4.1): Using yj−1
top-degree remainder retention and Bernstein-certified cubic inverse barriers for
d ∈ {3, 4, 5, 6}, exact-Q telescoping certificates for d ∈ {7, . . . , 100} locked onto
m−2
c2m = Ctail Ktail
at d1 = 76, and an unconditional all-degree remainder envelope
2


Table 1:
Comparison between the standing explicit bounds of Balasubramanian–
Kasiviswanathan [1] (with Klartag [7, Eq. (1.4)] for C20c ) and the exact-Q / Lean 4.36.0
bounds proved here (conditional on [1]).
Quantity

Standing [1, 7]

Exact Q

Decimal

Change

Cubic constant B3 = h3 /36
Asymptotic Appell growth Ktail
Centered integration norm ∥J∥2op
Poincaré constant CP (µ)
KLS constant C20c = sup ψµ

121/4 = 30.25
223/10 = 22.30
24
25
√
5 π ≈ 8.86227

601/20
448/25
79/4
83/4
1009239/125000

30.0500
17.9200
19.7500
20.7500
8.073912

−0.66%
−19.64%
−17.71%
−17.00%
−8.90%

√
lemma (Ctail ≥ 8/9 =⇒ dℓ /(ℓ2 hℓ ) ≤ 12 rbase for all ℓ ≥ d1 ), we prove that the
multi-degree criterion holds strictly for every d ≥ 3 with Ktail = 448/25 = 17.92 and
Ctail = 71/40 = 1.775.
3. Multi-step conservative Lyapunov induction & unconditional weighted-shift sharpness
(Lemma 5.1, Theorem 5.2, Theorem 5.4): We prove an unconditional monotone tailenergy invariant Em , certify a 99-step rational lower-bound Lyapunov chain proving
∥J∥2op ≤ 79/4, CP (µ) ≤ 83/4, and C20c ≤ 1009239/125000, and prove unconditionally
via an explicit backward weighted shift and diagonal defect operator that the discrete
recurrence rm+1 = rm − c2m+1 /um cannot be tightened in the abstract a → 0+ setting.
4. Dual independent machine verification (Section 6 and Appendix A): An AST-audited
zero-float Python verifier (src/verify_zero_float.py, 12/12 adversarial tests) and
a standalone Init-only Lean 4.36.0 formalization (lean/KlsPoincare.lean, 15 theorems, 0 warnings, 0 sorryAx, 0 Lean.ofReduceBool) independently certify all algebraic lemmas and the complete Block 3 and Block 4 rational inequalities (including
Machin’s π < 355/113).

2

Preliminaries: Imported Appell-Energy Identities

We record verbatim the notation and analytic identities imported from [1]. For a log-concave
probability measure µ on Rn with non-degenerate covariance Σ = Cov(µ)Rand a test function f ∈
µ (f ) ∈ (Rn )⊗m be the m-th Appell tensor (generated by z 7→ f (x)ez·x /M (z) dµ(x),
L2 (µ), let Bm
µ
R
where Mµ (z) = ez·x dµ(x) is the moment generating function), and define the covariancenormalized energies and L2 (µ)-norm squared:
−1/2 ⊗m

Em (µ, f ) := (Σ

)

2
µ
Bm
(f ) HS ,

g(µ, f ) := ∥f ∥22,µ =

Z

f 2 dµ.

For any invertible affine map T (x) = Ax + b and fT := f ◦ T −1 , change of variables gives [1,
Eq. (6.1)]:
T µ

µ
Bm# (fT ) = A⊗m Bm
(f ),

Cov(T# µ) = AΣA⊤ ,

g(T# µ, fT ) = g(µ, f ).

(1)

Since A⊤ (AΣA⊤ )−1 A = Σ−1 , every energy Em (µ, f ) and g(µ, f ) is individually invariant under
every invertible affine transformation T . Furthermore, for any linear function ℓb (z) := b · z
(b ∈ Rn ), the Appell generating function yields the exact identity for every order a ≥ 1:
Baµ (ℓb ) = κµa+1 (·, b),

(2)

where κµa+1 is the (a + 1)-st cumulant tensor of µ.
Let {hm }m≥1 be positive constants with c2m := hm /(m!)2 and ym := Em /(hm g). From [1],
the base bounds E1 (µ, f ) ≤ h1 g(µ, f ) (h1 = 1, c21 = 1) and E2 (µ, f ) ≤ h2 g(µ, f ) (h2 = 8,
3


c22 = 2) hold for all isotropic µ ∈ Cn and f ∈ L2 (µ). Given an isotropic pair (µ∗ , f∗ ) with
f∗ ∈ P≤j (polynomials of degree at most j) and g(µ∗ , f∗ ) = 1, consider the two-parameter
measure perturbation µθ,s (θ ∈ Rn near 0, s ≥ 0 small) and second-order differential operator D
of [1], evaluated at (θ, s) = (0, 0) with f∗ fixed. We import the following four analytic properties
from [1]:
1. Norm annihilation: For fixed polynomial f∗ , Dg = 0, and D satisfies the product rule
D(ab) = a Db + b Da + ⟨∇θ a, ∇θ b⟩ and chain rule D(ϕ(u)) = ϕ′ (u)Du + 21 ϕ′′ (u)|∇θ u|2 .
2. Upper energy bound at degree j:
DEj ≥ −(2j 2 − j)Ej − 2⟨Bj , Rj ⟩.

(3)

3. Adjustable energy bound at every degree m ∈ {2, . . . , j − 1}: For any β ∈ (0, 1) with
4
Aβ := 1−β
− 2:
DEm ≥ βEm+1 − Aβ m2 + (Aβ − 3)m Em − 2⟨Bm , Rm ⟩.

(4)


4. Remainder decomposition and contraction bound: For every ℓ ≥ 2, Rℓ = κℓ+1 (·, B1 ) + Rℓ◦ ,
where R2◦ = 0 and each summand of Rℓ◦ is a one-index contraction of κm+1 with Br
(2 ≤ m ≤ ℓ − 1, r = ℓ − m + 1). When the induction hypothesis Er (µ∗ , f ) ≤ hr g(µ∗ , f )
holds
≤ ℓ − 1 and g(µ∗ , f∗ ) = 1, applying (2) to ℓv bounds each contraction
√ for all 1 ≤ r √
ℓ
by hm ∥Br ∥HS = hm hr yr (with m
terms of size m), yielding
ℓ−1
X
∥Rℓ◦ ∥HS
√
√
wℓ,r yr ,
≤
hℓ
r=2

ℓ
ℓ−r+1

wℓ,r :=

!s

v
u

u c2
c2r
hℓ−r+1 hr
= rt ℓ−r+1
,
hℓ
c2ℓ

(5)

(ℓ−r+1)! r!
ℓ
ℓ−1
where we used ℓ−r+1
= r. Setting dℓ :=
r=2 wℓ,r (d1 = d2 = 0) gives
ℓ!
√
√
◦
∥Rℓ ∥HS / hℓ ≤ dℓ whenever yr ≤ 1 for all r < ℓ, while retaining yℓ−1 on r = ℓ − 1 gives


P

ℓ−2
X
∥Rℓ◦ ∥HS
√
√
≤ wℓ,ℓ−1 yℓ−1 +
wℓ,r .
hℓ
r=2

(6)

Finally, for every regular isotropic law µ ∈ Cn with potential V satisfying D2 V ⪰ aI (a > 0),
the centered integration operator J and defect operator L of [1] satisfy
t
,
1 + at
(m ≥ 0), CP (µ) ≤ 1 + ∥J∥2op .

J ∗ J ⪯ ga (JJ ∗ + LL∗ ),
∥J

3

m

L∥2op ≤ c2m+1

ga (t) :=

(7)

The Multi-Degree Telescoping Perspective Barrier
E

j
In [1], Proposition 6.2 uses the one-step perspective quotient Fj1-step (µ, f ) = g ϕ(Ek /(h
(k =
k g))
′

(u)
j−1). Even in the zero-remainder large-j limit (dℓ = 0, hj /hk = Kj 2 ), requiring − ϕϕ(u)
(βKϕ(u)−
2
Aβ u) > 2 to admit a positive, decreasing, concave C barrier ϕ on [0, 1] with ϕ(0) = 1 forces
∗
K ≥ K1-step
:=

Aβ
min
β∈(0,1) β


Aβ
2


2
Aβ −2

= 20.0819 . . .

(attained near β ≈ 0.445). We now break this one-step barrier by replacing Ek /hk with a
multi-degree convex combination Yk . Every step below is derived line-by-line from Section 2.
4


Theorem 3.1 (Multi-Degree Telescoping Perspective Barrier and Exact Ansatz Floor 16). Fix
P
k ≥ 2, j = k + 1, 2 ≤ mbot ≤ k, positive weights αmbot , . . . , αk > 0 with km=mbot αm = 1,
4
curvature splitting β ∈ (0, 1) with Aβ = 1−β
− 2, and a positive, strictly decreasing, concave C 2
function ϕ on a neighborhood of [0, 1] with ϕ(0) = 1. Suppose h1 = 1, h2 = 8, . . . , hk > 0 satisfy
Em (µ, f ) ≤ hm g(µ, f ) for all 1 ≤ m ≤ k, all µ ∈ Cn , and all f ∈ L2 (µ), and let hj > 0 be a
proposed bound at degree j. Define
Yk (µ, f ) :=

k
X
m=mbot

αm

Em (µ, f )
,
hm

Fj (µ, f ) :=

Ej (µ, f )
.
g(µ, f ) ϕ Yk (µ, f )/g(µ, f )

1. (Line-by-line multi-degree induction criterion) Write q(u) := −ϕ′ (u)/ϕ(u) > 0. Under the
imported analytic axioms of Section 2, if for every vector y = (ymbot , . . . , yk ) ∈ [0, 1]k−mbot +1
P
with u := km=mbot αm ym ∈ [0, 1],
k
k
X
hj
2 X
√ 
√
2
p
q(u) αk β ϕ(u) −
cm ym + 2αm dm ym > 2j − j + 2 +
wj,r yr ,
hk
ϕ(u) r=2
m=mbot
(8)
where yr ≤ 1 for r < mbot and the telescoped coefficients are

"

#

cm := αm Aβ m2 + (Aβ − 3)m + 2 − 1m>mbot αm−1 β


hm
,
hm−1

(9)

then Ej (µ, f ) ≤ hj g(µ, f ) for every dimension n ≥ 1, every µ ∈ Cn , and every f ∈ L2 (µ).
2. (Exact optimal growth constant within the geometric-weight, linear-barrier, zero-remainder
ansatz) In the zero-remainder large-j limit (dℓ = 0, wj,r = 0, hm /hm−1 = Km2 ), choosing
geometric weights αk−t ∝ λt (λ ∈ (0, 1)) and a linear barrier ϕ(u) = 1 − su (s → 1− ) makes
non-positivity of the telescoping coefficients (Aβ ≤ λβK) and positivity of the top-degree
net gain ((1 − λ)βK ≥ 2) simultaneously feasible if and only if
Aβ + 2
4
= min
= 16,
β
β∈(0,1) β(1 − β)
β∈(0,1)

K ≥ min

(10)

with strict equality attained uniquely at β = 1/2, A1/2 = 6, and λ = 3/4.
Proof. We prove (1) in five explicit steps mirroring and generalizing [1, Section 6]. Fix n ≥ 1
and suppose for contradiction that Ej (µ, f ) > hj g(µ, f ) for some µ ∈ Cn and nonzero f ∈ L2 (µ).
Since 0 < ϕ(u) ≤ 1 on [0, 1], supµ∈Cn , f ̸=0 Fj (µ, f ) > hj .
Step 1: Affine invariance, polynomial reduction, and existence of a maximizer.
By (1), every Em (µ, f ) (1 ≤ m ≤ j) and g(µ, f ) is invariant under any invertible affine map
T (x) = Ax + b paired with fT = f ◦ T −1 . Hence Yk (µ, f ) and Fj (µ, f ) are affine-invariant and
0-homogeneous in f . For any fixed µ ∈ Cn , write f = f0 + f⊥ with f0 ∈ P≤j and f⊥ ⊥L2 (µ) P≤j .
µ (f ) depends only on integrals of f against Appell polynomials of degree ≤ m ≤ j,
Since Bm
we have Em (µ, f ) = Em (µ, f0 ) for all 1 ≤ m ≤ j, while g(µ, f ) = g(µ, f0 ) + ∥f⊥ ∥22,µ ≥ g(µ, f0 ).
Because the perspective function (g, Y ) 7→ gϕ(Y /g) is strictly increasing in g > 0 (its partial
derivative ϕ(u) − uϕ′ (u) > 0 since ϕ > 0 and ϕ′ < 0), replacing f by f0 ∈ P≤j can only increase
Fj . By the weak compactness and moment-continuity lemma of [1] (and continuity of Em , g,
and ϕ > 0 on [0, 1]), Fj attains its finite-dimensional maximum at an isotropic pair (µ∗ , f∗ ) with
f∗ ∈ P≤j and g(µ∗ , f∗ ) = 1. Set x := Ej (µ∗ , f∗ ), ym := Em (µ∗ , f∗ )/hm ∈ [0, 1] (mbot ≤ m ≤ k),
P
u := Yk (µ∗ , f∗ ) = km=mbot αm ym ∈ [0, 1], and D := ϕ(u) > 0. Since Fj (µ∗ , f∗ ) = x/ϕ(u) > hj ,
we have x > hj ϕ(u) > 0.
Step 2: Measure perturbation (D-operator with f∗ fixed and exact Dg = 0 reduction).
Consider the covariance-normalized quotient (θ, s) 7→ Fj (µθ,s , f∗ ) along the (θ, s)-tilt family with
5


f∗ held fixed. Because Fj is affine-invariant, whitening µθ,s produces an admissible isotropic
pair (and keeps the transformed test function in P≤j ), so (θ, s) = (0, 0) is a local maximum for θ
near 0 and s ≥ 0. Hence ∇θ Fj = 0, Dθ2 Fj ⪯ 0, ∂s+ Fj ≤ 0, and therefore DFj ≤ 0 at (0, 0).
Let Y := Yk (µθ,s , f∗ ), u := Y /g, and D := gϕ(u). Applying the product rule of D to Y = gu
together with Dg = 0 gives
∇θ u =

∇θ Y − u∇θ g
,
g

g Du + ⟨∇θ g, ∇θ u⟩ = DY =

k
X

αm
DEm .
m=mbot hm

Notice that the ∇θ g cross-term cancels identically in gDu + ⟨∇θ g, ∇θ u⟩. Applying the product
and chain rules to D = gϕ(u) at g = 1 and using ϕ′′ (u) ≤ 0 yields
DD = ϕ′ (u) g Du + ⟨∇θ g, ∇θ u⟩ +


k
X
αm
gϕ′′ (u)
DEm .
|∇θ u|2 ≤ ϕ′ (u) DY = ϕ′ (u)
2
m=mbot hm

Finally, applying the product rule to x = Fj · D with ∇θ Fj = 0, D = ϕ(u) > 0, and Fj = x/ϕ(u)
gives
k
X
x
DD ≥ Dx +
0 ≥ D DFj = Dx −
wm DEm ,
ϕ(u)
m=mbot

wm :=

xq(u)αm
≥ 0.
hm

(11)

Step 3: Test-function stationarity (ft = f∗ + tℓB1 , µ∗ fixed) and exact all-degree Tm
cancellation. Hold µ∗ fixed (so Cov(µ∗ ) = In identically throughout) and set ft := f∗ + tℓB1
where ℓB1 (z) := B1 · z ∈ P≤1 ⊂ P≤j with B1 = B1µ∗ (f∗ ). For small t, ft ∈ P≤j is nonzero, so
d
d
maximality gives the single scalar stationarity equation dt
Fj (µ∗ , ft )
= 0. Denoting dt
t=0
t=0
by a dot, linearity of Baµ∗ and (2) with b = B1 yield for every a ≥ 1:
Ėa = 2⟨Ba , Baµ∗ (ℓB1 )⟩ = 2⟨Ba , κa+1 (·, B1 )⟩,

ġ = 2⟨f∗ , ℓB1 ⟩2,µ∗ = 2|B1 |2 .

m
Ėm . Differentiating D = gϕ(Y /g) at t = 0 (g = 1) gives the
In particular, Ẏ = km=mbot αhm
exact g-variation identity

Ḋ = ϕ(u) − uϕ′ (u) ġ + ϕ′ (u)Ẏ .

P

x
By the quotient rule on Fj = x/D, stationarity Ḟj = 0 is equivalent to ẋ − ϕ(u)
Ḋ = 0.

Substituting Ḋ and recalling q(u) = −ϕ′ (u)/ϕ(u) and wm = xq(u)αm /hm produces
k
X

ẋ +

wm Ėm = ẋ + xq(u)Ẏ = x 1 + uq(u) ġ.


m=mbot

Crucially, the exact coefficients wm generated by Ḟj = 0 match the exact weights wm in (11).
Substituting ẋ = Ėj , Ėm , and ġ = 2|B1 |2 , dividing by 2, and using |B1 |2 = E1 (µ∗ , f∗ ) ≤
h1 g(µ∗ , f∗ ) = 1 with q(u) ≥ 0 yields the exact simultaneous cancellation bound:
⟨Bj , κj+1 (·, B1 )⟩ +

k
X

wm ⟨Bm , κm+1 (·, B1 )⟩ = x 1 + uq(u) |B1 |2 ≤ x 1 + uq(u) .


(12)

m=mbot

Step 4: Telescoping
and combining the inequalities. Since Rℓ = κℓ+1 (·, B1 ) + Rℓ◦ and
√
◦ ∥
∥Rm
hm dm by (5), combining (12) with Cauchy–Schwarz gives
HS ≤
⟨Bj , Rj ⟩ +

k
X

wm ⟨Bm , Rm ⟩ ≤ x 1 + uq(u) +


m=mbot

√

x ∥Rj◦ ∥HS +

k
X
m=mbot

6

p

wm Em hm dm .


(b) Certified Step Ratios Kd (d = 3 … ∞)
23

1-step floor K1−step(β) (min 20.082)

26

Multi-degree floor Kmulti(β) = β(14− β) (min 16)
BK2026 certified K = 223/10 = 22.30

24

This work certified Ktail = 448/25 = 17.92

22

20

18

16

Certified step growth Kd = cd2/cd2 − 1

Asymptotic geometric growth constant K

(a) Breaking the 1-Step Barrier (20.08 → 16)

( 12 , 16)
0.3

0.4

0.5

22

Envelope
lock d1 = 76

21
20
19
18
17

Block 1: Poly Ud (d = 3 … 6)
Block 2a: Telescoping (d = 7 … 75, min 17.84)

16

Blocks 2b & 3: Uniform tail Ktail = 17.92 (d ≥ 77)
BK2026 uniform K = 22.30
Multi-degree ideal floor K * = 16

15
0.6

0.7

20

40

60

80

100

Appell degree d

Curvature splitting parameter β ∈ (0, 1)

Figure 1: (a) Zero-remainder asymptotic growth floors: the one-step perspective barrier [1]
∗
hits a transcendental floor at K1-step
≈ 20.082 (certified at 22.30), whereas our multi-degree
∗
telescoping ansatz lowers the floor to Kmulti
= 16 at β = 1/2, enabling our certified uniform
bound Ktail = 448/25 = 17.92. (b) Certified exact rational step multipliers Kd = c2d /c2d−1 across
Blocks 1–3 (d = 3 . . . ∞), dipping to 17.84 in Block 2a and locking onto the exact envelope at
d1 = 76.
Substituting (3) for Dx = DEj and (4) for each DEm (mbot ≤ m ≤ k) into (11), and inserting
the bound above, yields
0 ≥ wk βx +

k−1
X

k
X

wm βEm+1 − (2j − j)x −
2

m=mbot

wm Aβ m2 + (Aβ − 3)m Em


m=mbot
k
X

√

− 2x 1 + uq(u) − 2 x ∥Rj◦ ∥HS − 2

p

wm Em hm dm .

m=mbot

Now expand the ġ-variation term −2x(1 + uq(u)) = −2x − 2xq(u) km=mbot αm y√
m , divide the entire inequality by x > 0, substitute wm = xq(u)αm /hm and Em = hm ym (so wm Em hm dm /x =
P
Pk
√
q(u)αm dm ym ), and re-index k−1
m=mbot αm β(hm+1 /hm )ym+1 =
m=mbot +1 αm−1 β(hm /hm−1 )ym .
The −2x/x term upgrades 2j 2 − j to 2j 2 − j + 2, while −2q(u)αm ym upgrades Aβ m2 + (Aβ − 3)m
to Aβ m2 + (Aβ − 3)m + 2, producing
P

k
X
2∥Rj◦ ∥HS
x
√ 
√
q(u) αk β
−
cm ym + 2αm dm ym − (2j 2 − j + 2) −
≤ 0,
hk m=mbot
x

"

#

(13)

where cm is precisely (9).

p
P
√
Step 5: Strict monotonicity in x > hj ϕ(u). Using (5) at ℓ = j, ∥Rj◦ ∥HS / hj ≤ kr=2 wj,r yr ,
so hypothesis (8) asserts that the left-hand side of (13) is strictly positive at x = hj ϕ(u). Since
αk βq(u)/hk > 0 and ∥Rj◦ ∥HS ≥ 0, the left-hand side of (13) is strictly increasing in x > 0.
Because x > hj ϕ(u) at the maximizer, the left-hand side of (13) must be strictly positive there
too, contradicting (13). Since n was arbitrary, Ej (µ, f ) ≤ hj g(µ, f ) holds in every dimension.

For (2), eliminating λ ∈ (0, 1) between Aβ ≤ λβK and 2 ≤ (1 − λ)βK yields Aβ + 2 ≤ βK,
i.e., K ≥ (Aβ + 2)/β = 4/(β(1 − β)). Because 4 − 16β(1 − β) = 4(1 − 2β)2 ≥ 0 with equality
∗
if and only if β = 1/2, we obtain Kmulti
= 16, attained uniquely at β = 1/2, A1/2 = 6, and
λ = A1/2 /(βK) = 3/4. (Formally verified in Lean 4.36.0 as multidegree_floor_eq_16 and
multidegree_optimal_point_exact.)

7


4

Four-Block Exact-Q Appell Growth Certificate

We now construct an explicit, zero-float rational certificate verifying (8) for every degree d ≥ 3.
Recall c2d := hd /(d!)2 (c21 = 1, c22 = 2) and Kd := c2d /c2d−1 , so hd /hd−1 = Kd d2 .

4.1

Block 1 (d ∈ {3, 4, 5, 6}): Concave Polynomial Inverse Barriers via Exact
Bernstein Arithmetic

At low degrees d ∈ {3, 4, 5, 6}, we set mbot = k = d − 1 (αk = 1, u = yk ∈ [0, 1]), retain the
√
√
exact u = yk factor in (6), and construct ϕ as the inverse of an explicit cubic polynomial
Ud (v) = (1 − v)(p0 + p1 v + p2 v 2 ) (p0 , p1 , p2 ∈ Q) on [vmin , 1] with vmin = t2min (tmin ∈ Q ∩ (0, 1)).
Whenever Ud (1) = 0, Ud (vmin ) ≥ 1, −Ud′ (v) > 0, and −Ud′′ (v) ≥ 0 on [vmin , 1], its inverse
ϕ is positive, strictly decreasing, and concave on [0, 1] (with ϕ(0) = 1, ϕ′ (u) = 1/Ud′ (v),
ϕ′′ (u) = −Ud′′ (v)/(Ud′ (v))3 ≤ 0, extending smoothly past both endpoints since Ud′ < 0). Applying
√
the exact linear tangent u ≤ c0,u + c1,u u with c0,u = tu /2, c1,u = 1/(2tu ) (4c0,u c1,u = 1, Lean 4
√
sqrt_tangent_algebraic) and substituting v = t2 (so v = t is exact!), multiplying (8) by
ϕ(u)(−Ud′ (v)) > 0 reduces the verification to strict positivity of a single exact rational polynomial
Md (t) > 0 on [tmin , 1]:
Md (t) := βKd d2 t2 − (Cu + 2dd−1 c1,u )Ud (t2 ) − 2dd−1 c0,u
h

i

− (−Ud′ (t2 )) (2d2 − d + 2)t2 + 2 Wu (c0,u + c1,u Ud (t2 )) + Wc t > 0,
where Cu = Aβ (d − 1)2 + (Aβ − 3)(d − 1) + 2, Wu = wd,d−1 , and Wc = d−2
r=2 wd,r . Adaptive
rational Bernstein subdivision over Q certifies all four degrees (parameters printed verbatim in
Appendix A), giving:
P

601
167
89
37
= 30.05,
K4 =
= 16.70,
K5 =
= 17.80,
K6 =
= 18.50.
20
10
5
2
√
√
(At d = 3, retaining u in ∥R3◦ ∥HS ≤ 24 u improves B3 from 30.25 to 30.05, and c24 = 501.835
improves [1]’s 674.6 by 25.6%.)
B3 = c23 =

4.2

Block 2 (d ∈ {7, . . . , 100}): Multi-Degree Telescoping Linear Barrier and
Envelope Lock

For d ≥ 7, we specialize Theorem 3.1 to ϕ(u) = 1 − su (s ∈ Q ∩ (0, 1), −ϕ′ (u) = s). Bounding
√
Pk
√
√
√
d
√j
r=2 wj,r yr ≤ dj and applying 2dj 1 − su ≤ v0 (1 − su) + dj v0 ( v0 ∈ Q>0 ), multiply (8)
by ϕ(u) = 1 − su > 0 and set
dj
R0 := (2j 2 − j + 2) + √ ,
v0

√
R1 := dj v0 ,

P := sαk βKj j 2 − R0 .

Then (8) holds for all y ∈ [0, 1]k−mbot +1 whenever P > R1 and
(P − R1 ) −

k
X


√ 
max Ay,m y + By,m y > 0,

m=mbot y∈[0,1]

(14)

where Ay,m := s(cm + P αm ) and By,m := 2sαm dm ≥ 0. By exact elementary algebra (formalized
in Lean 4 as quadratic_sqrt_vertex_bound and quadratic_sqrt_endpoint_bound), for every
A, B ∈ R with B ≥ 0:
√ 
max Ay + B y =

y∈[0,1]

 2

 B

−4A

A + B

Block 2 runs in two phases:
8

if A < 0 and B < −2A,
otherwise.

(15)


• Block 2a (d = 7, . . . , 75): Greedy exact-Q certification of Kd (listed in full in Appendix A),
descending to 446/25 = 17.84 at d = 40 . . . 74 and 357/20 = 17.85 at d = 75.
• Block 2b (d = 76, . . . , 100, Envelope Lock): Defining Ktail := 448
25 = 17.92 and
m−2
71
2
Ctail := 40 = 1.775 (which strictly exceeds max3≤m≤75 cm /Ktail < 1.762), at d1 := 76
d−2
we lock c2d := Ctail Ktail
with exact equality for all d ∈ {76, . . . , 100} (so K76 > Ktail and
Kd = Ktail identically for d = 77, . . . , 100). Every step d = 7, . . . , 100 passes (14) in exact
Fraction arithmetic.

4.3

Block 3 (ALL d ≥ 101): Unconditional Uniform Infinite-Tail Theorem

With d1 = 76, window W = 24, and d0 = d1 + W = 100, every active index m ∈ {j − 1 −
m−2
W, . . . , j − 1} for any j ≥ d0 + 1 = 101 satisfies m ≥ d1 , so c2m = Ctail Ktail
holds with exact
r−2
2
equality across the entire window, while cr ≤ Ctail Ktail for all r ≥ 3 and c22 = 2.
m−2
Lemma 4.1 (Unconditional All-Degree Remainder Envelope). Suppose c22 = 2, c2m ≤ Ctail Ktail
ℓ−2
for all m ≥ 3, and c2ℓ = Ctail Ktail
for all ℓ ≥ d1 ≥ 4. If Ctail ≥ 89 and rbase ∈ Q>0 satisfies
2
rbase ≥ Ctail /Ktail , then for every ℓ ≥ d1 :

v
u

ℓ−1 u 2
2
1 X
dℓ
t cℓ−r+1 cr ≤ 1 r
=
r
base =: Rtail .
ℓ2
ℓ2 r=2
2
c2ℓ

(16)

Proof. Set r2 := 2/Ktail . For the boundary terms r = 2 (weight 2) and r = ℓ − 1 (weight ℓ − 1),
c22 c2ℓ−1 /c2ℓ ≤ 2/Ktail , contributing at most (ℓ + 1)r2 . For the interior terms 3 ≤ r ≤ ℓ − 2 (total
P
ℓ2 −3ℓ−4
weight ℓ−1
), both r ≥ 3 and ℓ − r + 1 ≥ 3, so c2ℓ−r+1 c2r /c2ℓ ≤ Ctail /Ktail ≤
r=2 r − (ℓ + 1) =
2
2
rbase . Since Ctail ≥ 8/9 implies 2r2 ≤ 3rbase , we have for every ℓ ≥ 4:
p

h

i

ℓ2 rbase − (ℓ2 − 3ℓ − 4)rbase + 2(ℓ + 1)r2 = ℓ(3rbase − 2r2 ) + (4rbase − 2r2 ) ≥ 0.
Dividing by 2ℓ2 yields (16). (Formalized in Lean 4.36.0 as all_degree_remainder_envelope.)
Theorem 4.2 (Unconditional Four-Block Verification of Criterion (8)). For the explicit rational
sequence {c2d }d≥1 with c21 = 1, c22 = 2, c23 = 601/20, c2d = c2d−1 Kd (4 ≤ d ≤ 75, Appendix A), and
71 448 d−2
c2d = 40
( 25 )
(d ≥ 76), inequality (8) holds strictly for every integer d ≥ 3.
Proof. Degrees d = 3, . . . , 100 are certified directly in Blocks 1 and 2. For any j ≥ d0 +1 = 101, fix
√
W = 24, β = 13/25 (Aβ = 19/3), λ = 147/200, s = 997/1000, v0 = 7/10, rbase = 31472423/108
71/40
2
(satisfying rbase
> 448/25
and 9Ctail = 639/40 > 8), and αj−1−t = α0 λt (0 ≤ t ≤ W , α0 =
(1 − λ)/(1 − λW +1 )). Dividing (14) by j 2 :
1. For all j ≥ 3, (2j 2 − j + 2)/j 2 < 2 (top_degree_lin_strict), and by Lemma 4.1,
√
√
dj /j 2 ≤ Rtail = rbase /2. Thus R0 /j 2 ≤ R0,ub := 2 + Rtail / v0 , R1 /j 2 ≤ R1,ub := Rtail v0 ,
and P/j 2 ≥ Plb := sα0 βKtail − R0,ub . Since 1 − su ≥ 1 − s > 0, replacing P/j 2 by Plb is
monotonically conservative.
2. For m = j − 1 − t ≥ d1 = 76, Aβ m2 + (Aβ − 3)m + 2 ≤ A+ m2 where A+ := Aβ +
d0 −t
t+1
(Aβ − 3)/d1 + 2/d21 . Since A+ < λβKtail and m
j = 1 − j ≥ d0 +1 =: ρt > 0 for all
j ≥ d0 +1 (block3_ratio_monotone), every 0 ≤ t ≤ W −1 satisfies cj−1−t /j 2 ≤ α0 λt (A+ −
λβKtail )ρ2t , while t = W satisfies cj−1−W /j 2 ≤ α0 λW A+ and 2αm dm /j 2 ≤ 2αm Rtail .
3. Evaluating the resulting j-independent rational sum via (15) yields (Plb − R1,ub ) −
P24
−4 > 0, certified both by verify_zero_float.py and in pure-kernel
t=0 Mt ≈ +6.582×10
Lean 4.36.0 (block3_uniform_infinite_tail_certified, 0 axioms).
9


Corollary 4.3 (Conditional Uniform Appell Bounds). Assuming the imported Appell variation
axioms of [1], every n ≥ 1, µ ∈ Cn , f ∈ L2 (µ), and d ≥ 3 satisfy Ed (µ, f ) ≤ c2d (d!)2 ∥f ∥22,µ , where
448 d−2
c2d ≤ 71
for all d ≥ 3.
40 ( 25 )

5

Multi-Step Lyapunov Operator Bound and Weighted-Shift
Sharpness

Consider any bounded operators J, L on a Hilbert space H satisfying (7) for some a > 0 with
∥J m L∥2op ≤ c2m+1 (m ≥ 0). Suppose ∥J∥2op > M0 > Ktail . Choosing a unit vector f ∈ H with
∥J ∗ f ∥2 > M0 and setting vm := (J ∗ )m f , um := ∥vm ∥2 , pm := ∥L∗ vm ∥2 = ∥(J m L)∗ f ∥2 ≤ c2m+1
√
(u0 = 1, u1 > M0 ), and rm := um /um−1 , testing (7) on w = vm / um via Cauchy–Schwarz
(rm ≤ ∥Jvm ∥2 /um ), ⟨w, ga (T )w⟩ ≤ ga (⟨w, T w⟩), and ga−1 (t) = t/(1 − at) ≥ t + at2 (as in [1,
Section 7]) yields
c2
pm
2
≥ rm − m+1
(m ≥ 1),
(17)
rm+1 ≥ rm + arm
−
um
um
whenever rm > 0. Since (r, u) 7→ (r − c2 /u, u(r − c2 /u)) is componentwise non-decreasing
on {(r, u) : r > Ktail , u > 0}, any conservative rational lower-bound sequence (rm , um ) with
r1 = u1 = M0 , rm+1 ≤ rm − c2m+1 /um , and 0 < um+1 ≤ um rm+1 satisfies rm ≥ rm and um ≥ um
for all m ≥ 1.
d0 −1
Lemma 5.1 (Unconditional Monotone Tail Energy Invariant). Let d0 ≥ 1 and Btail := Ctail Ktail
m−d0
2
(so pm ≤ cm+1 ≤ Btail Ktail for all m ≥ d0 ). Define

Em := (rm − Ktail )2 −

m−d0
2Btail Ktail
um−1

(m ≥ d0 ).

If rd0 > Ktail and Ed0 > 0, then p
rm > Ktail and Em+1 ≥ Em ≥ Ed0 > 0 for every m ≥ d0 .
In particular, rm ≥ t := Ktail + Ed0 > Ktail for all m ≥ d0 , forcing um ≥ ud0 −1 tm−d0 +1
and pm /um ≤ u Ctail
(Ktail /t)m → 0 geometrically; once pm /um ≤ 12 at2 , (17) yields rm+1 ≥
t1−d0
d0 −1

rm + 21 at2 → +∞, contradicting rm ≤ ∥J∥2op < ∞.
m−d0
/um−1 ≥ 0, and ε := c2m+1 /um ≥ 0. Since
Proof. Write am := rm − Ktail > 0, D := Btail Ktail
um = rm um−1 = (am +Ktail )um−1 , we have ε(am +Ktail ) ≤ D, while Dnext = DKtail /(am +Ktail ).
Because a2m > 2D ≥ 2ε(am + Ktail ) and Ktail > 0, we must have ε < am , so rm+1 − Ktail ≥
am − ε > 0. Moreover,

(am − ε)

2am D − ε(am + Ktail ) + ε2 (am + Ktail )
− 2Dnext − (a2m − 2D) =
≥ 0,
am + Ktail


2

proving Em+1 ≥ Em (Lean 4.36.0 lyapunov_energy_step_monotone). Divergence of rm follows
directly from (17).
Theorem 5.2 (Unconditional Operator Norm Certificate). For any bounded operators J, L
satisfying (7) for some a > 0 with ∥J m L∥2op ≤ c2m+1 (m ≥ 0) for the sequence {c2d } of Theorem 4.2,
one has ∥J∥2op ≤ 79
4 = 19.75 (independently of a > 0).
Proof. Starting from M0 = 79/4 and running 99 conservative lower-bound steps (rm floored
to grid 10−9 , um floored conservatively) using {c2m }100
m=2 gives r m > 448/25 for every m ∈
{1, . . . , 100}, with r100 = 18.239284321 and E100 ≈ 6.840 × 10−3 > 0, certified both by
verify_zero_float.py and by Lean 4.36.0 (block4_lyapunov_and_kls_certified). Lemma 5.1
then rules out ∥J∥2op > 79/4.

10


20.0

(a) Multi-Step Lyapunov Trajectory (m = 1 … 100)

(b) Standing vs. New Explicit Constants

Certified M0 = 79/4 = 19.75 (E100 > 0)

BK2026 (arXiv:2610.07728v3)

Sub-threshold M0 = 19.65 (crosses Ktail)

Certified explicit upper bound

Tail growth Ktail = 448/25 = 17.92

19.5

Lower-bound ratio rm

25

19.0
r100 = 18.239

18.5

18.0

17.5

This work (exact-Q + Lean 4)
25.00

24.00
22.30

20

17.92
(-19.6%)

20.75
(-17.0%)

19.75
(-17.7%)

15

10

8.86

8.07
(-8.9%)

5

0
20

40

60

80

Ktail

100

CP(μ)

‖J‖2

C20c (KLS)

Lyapunov step m

Figure 2: (a) Multi-step conservative Lyapunov trajectory rm for m = 1 . . . 100 starting from
M0 = 79/4 = 19.75 (remaining strictly above Ktail = 17.92 with E100 > 0) versus the subthreshold trajectory M0 = 19.65, which crosses below Ktail . (b) Side-by-side comparison of the
four certified explicit constants against Balasubramanian–Kasiviswanathan [1] and Klartag [7].
Corollary 5.3 (Conditional Sharp Explicit Poincaré and KLS Bounds). Conditional on the
analytic framework and regular-approximation argument of [1], every n ≥ 1 and every isotropic
log-concave probability measure µ ∈ Cn satisfy
79
83
=
= 20.75.
4
4

CP (µ) ≤ 1 +

Combined with Klartag’s Cheeger–Poincaré inequality ψµ2 ≤ πCP (µ) [7, Eq. (1.4)] and our
certified Machin upper bound π < 355/113, the KLS inverse Cheeger constant satisfies
C20c = sup sup ψµ ≤
n≥1 µ∈Cn

r

83π
1009239
≤
= 8.073912.
4
125000

Theorem 5.4 (Unconditional Weighted-Shift Sharpness of the Discrete Lyapunov Recurrence).
Given any positive sequence {c2m+1 }m≥1 and any initial value r1 > 0 for which the exact recurrence
u0 = 1, um = rm um−1 , rm+1 = rm − c2m+1 /um stays strictly positive for all m ≥ 1, there exist
bounded operators J, L on ℓ2 (N0 ) and a unit vector f = e0 such that
J ∗ J ⪯ JJ ∗ + LL∗ ,
∥(J ∗ )m f ∥2 = um ,

∥J∥2op = r1 ,
pm := ∥L∗ (J ∗ )m f ∥2 = c2m+1

(∀m ≥ 1).

Proof. On the standard orthonormal basis {em }m≥0 of ℓ2 (N0 ), define the backward weighted shift
√
Je0 := 0, Jem+1 := rm+1 em (m ≥ 0) and the diagonal operator Le0 := 0, Lem := c√m+1
um em
2
∗
2
(m ≥ 1). Since {rm }m≥1 is positive and non-increasing, ∥J∥op = ∥J ∥op = supm≥1 rm = r1 , and
L is bounded because c2m+1 /um = rm − rm+1 ≤ r1 . Direct computation yields
J ∗ Je0 = 0,

JJ ∗ e0 = r1 e0 ,

(J ∗ J − JJ ∗ )em = (rm − rm+1 )em =

c2m+1
em = LL∗ em
um

(m ≥ 1),

so J ∗ J ⪯ JJ ∗ + LL∗ holds globally (with exact equality on span{em : m ≥ 1}). For f = e0 , the
√
adjoint unilateral shift gives vm = (J ∗ )m e0 = um em , so ∥vm ∥2 = um and pm = ∥L∗ vm ∥2 = um ·
(c2m+1 /um ) = c2m+1 identically for every m ≥ 1 (Lean 4 weighted_shift_sharpness_identity).
Thus no sharpening of the abstract a → 0+ operator deduction from (17) can beat the threshold
M∗ of the discrete recurrence; numerically, rm drops below Ktail at M0 = 19.74, indicating that
our certified upper bound M0 = 79/4 = 19.75 sits within ≈ 0.01 of M∗ .
11


Table 2: All 15 formally verified theorems in standalone Init-only lean/KlsPoincare.lean
(Lean 4.36.0, -DwarningAsError=true, 0 warnings, 0 sorryAx, 0 Lean.ofReduceBool).
Lean Theorem

Mathematical Role

Axiom Footprint

sq_nonneg,
floorDiv_mul_le,
le_ceilDiv_mul
multidegree_floor_eq_16
multidegree_optimal_point_exact
sqrt_tangent_algebraic
quadratic_sqrt_vertex_bound,
quadratic_sqrt_endpoint_bound
top_degree_lin_strict
all_degree_remainder_envelope
block3_ratio_monotone
block3_uniform_infinite_tail_certified

Conservative division soundness
4
≥ 16, eq. iff β = 12
β(1−β)
(β, λ, K) = ( 12 , 34 , 16) exact
2tx ≤ x2 + t2 tangent bound
√
Exact max[0,1] (Ay + B y)

[propext, Quot.sound]

lyapunov_energy_step_monotone
weighted_shift_sharpness_identity
block4_lyapunov_and_kls_certified

2j 2 − j + 2 < 2j 2 (∀j ≥ 3)
Lemma 4.1 (∀ℓ ≥ 4)
j−1−t
−t
≥ dd00+1
(∀j > d0 )
j
Block 3 ALL d ≥ 101
(Ktail = 448
)
25
Lemma 5.1 (Em+1 ≥ Em )
Theorem 5.4 recurrence identity
Block 4 (∥J∥2 ≤ 79
, CP ≤
4
83
, C20c )
4

[propext, Quot.sound]
[] (zero axioms)
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[] (zero axioms)
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Classical.choice,
Quot.sound]

6

Dual Independent Machine Verification

All rational certificates and algebraic lemmas are verified independently by two disjoint toolchains,
released under the MIT license at
https://github.com/lluiseriksson/kls-poincare-multidegree-barrier:
1. AST-Audited Zero-Float Python Verifier (src/verify_zero_float.py): Uses the
Python standard library exclusively (fractions.Fraction, math.comb, math.isqrt, ast,
json, hashlib) and parses certs/kls_cert.json with parse_float=str so no IEEE754 float object is ever constructed (certificate SHA-256: f6b1e228aa86daebcbd8d7d0ec96d52c
cadbec1fe337b525cff32b0b7bce30a9). It self-audits its own AST (zero float literals, zero float()
calls, zero float attributes, zero forbidden imports) and independently verifies Blocks 1–4
plus Machin’s π < 355/113. A 12-test adversarial suite (tests/test_adversarial.py,
12/12 passing under pytest -W error) adds an independent 50-digit mpmath cross-check
and 9 negative tamper controls.
2. Standalone Init-Only Lean 4.36.0 Formalization (lean/KlsPoincare.lean): Compiles cleanly under lean -DwarningAsError=true with 0 warnings, 0 errors, 0 sorryAx,
and 0 Lean.ofReduceBool. Table 2 lists all 15 formally verified theorems and their exact
#print axioms footprints. Note transparently that the Lean file certifies the algebraic
lemmas and Blocks 3 and 4 (not the imported analytic framework of [1], nor the finite degreeby-degree Block 1/Block 2 JSON tables, which are certified by verify_zero_float.py).

7

Structural Limits and Open Directions

Our analysis also pinpoints three structural bottlenecks governing any further improvement
below CP (µ) < 20 and C20c < 8:
1. Concavity obstruction for multi-degree barriers: Numerical ODE integration of (8) indicates
that the unconstrained optimal inverse barrier U (v) becomes convex as v → 0, so concavity
of ϕ keeps the linear barrier ϕ(u) = 1 − su within ≈ 0.05 of the optimum for the current
12


remainder bounds dℓ . Breaking Ktail < 17.8 therefore requires sharpening the analytic
inputs rather than the barrier shape alone.
4
2. Sharpening the Hodge curvature constant Sk2 ⪯ 8I: In [1], the factor 4 in Aβ = 1−β
−2
P 2
∗
arises from Sk ⪯ 8I (yielding Kmulti = 16). Any improvement of 8 to c < 8 scales the
∗
zero-remainder ansatz floor linearly to Kmulti
= 2c (heuristically suggesting that c = 7
could bring CP into the 17–18 range).

P

3. Cancellation in Rℓ◦ and independent verification of [1]: Exploiting orthogonality across r in
P
Rℓ◦ instead of the triangle inequality dℓ = wℓ,r would shrink Rtail and move Ktail closer
∗
to the Kmulti
= 16 ansatz floor (heuristically toward CP < 19 and C20c < 7.8). Above all,
independent formalization and peer verification of the foundational variation framework
of [1] remains the decisive priority for making all explicit bounds unconditional.

A

Verbatim Exact-Q Certificate Parameters

For full self-contained auditability, we reproduce verbatim the exact rational parameters of
Block 1 (Table 3), the complete Block 2a step ratios K7 , . . . , K75 , and the tight rational margin
inequalities of Blocks 3 and 4. The full degree-by-degree weight vectors {αm } for d = 7, . . . , 100
are archived in certs/kls_cert.json.
Table 3: Exact rational parameters of the Block 1 cubic inverse barriers Ud (v) = (1 − v)(p0 +
p1 v + p2 v 2 ) on [t2min , 1] (tu = 3/4 for all four degrees).
d

Kd

β

tmin

p0

p1

p2

3
4
5
6

601/40
167/10
89/5
37/2

53/100
13/25
13/25
13/25

143/200
29/40
37/50
149/200

41/250
23/200
847/10000
827/10000

4363/1250
34049/10000
2066/625
15837/5000

3771/10000
1849/2500
132/125
3309/2500

Exact Block 2a step ratios K7 , . . . , K75 (in degree order):
1809/100, 1829/100, 1809/100, 901/50, 363/20, 907/50, 1811/100, 452/25, 901/50,
1799/100, 899/50, 893/50, 447/25, 447/25, 447/25, 447/25, 1787/100, 1787/100,
1787/100, 893/50, 1787/100, 893/50, 893/50, 893/50, 893/50, 893/50, 893/50, 893/50,
893/50, 357/20, 357/20, 357/20, 357/20, 446/25, 357/20, 446/25, 357/20, 446/25,
446/25, 446/25, 357/20, 446/25, 446/25, 446/25, 446/25, 446/25, 446/25, 446/25,
446/25, 446/25, 446/25, 446/25, 357/20, 446/25, 446/25, 446/25, 446/25, 446/25,
446/25, 357/20, 446/25, 446/25, 446/25, 446/25, 357/20, 446/25, 446/25, 446/25,
357/20.
448 d−2
identically.
For d ≥ 76, c2d = 71
40 ( 25 )
Exact tight-margin checks in Blocks 3 and 4:
71/40
355
2
• Block 3 radical enclosure: Ctail /Ktail = 448/25
= 3584
, whereas rbase
=
satisfying 314724232 · 3584 − 355 · 1016 = 59615489536 > 0.
83
29465
• Block 4 KLS enclosure: 355
113 · 4 = 452 , whereas
29465 · 1250002 = 13322692 > 0.


1009239
125000

2


31472423
108

2

,

satisfies 10092392 · 452 −

References
[1] Krishnakumar Balasubramanian and Shiva Kasiviswanathan. A dimension-free bound on
the poincaré constant of isotropic log-concave measures, 2026. arXiv:2610.07728v3.
13


[2] Sergey G. Bobkov. Isoperimetric and analytic inequalities for log-concave probability
measures. Annals of Probability, 27(4):1903–1921, 1999.
[3] Peter Buser. A note on the isoperimetric constant. Annales Scientifiques de l’École Normale
Supérieure, 15(2):213–230, 1982.
[4] Yuansi Chen. An almost constant lower bound of the isoperimetric coefficient in the KLS
conjecture. Geometric and Functional Analysis, 31(1):34–61, 2021.
[5] Ronen Eldan. Thin shell implies spectral gap up to polylog via a stochastic localization
scheme. Geometric and Functional Analysis, 23(2):532–569, 2013.
[6] Ravi Kannan, László Lovász, and Miklós Simonovits. Isoperimetric problems for convex
bodies and a localization lemma. Discrete & Computational Geometry, 13(3–4):541–559,
1995.
[7] Bo’az Klartag. Logarithmic bounds for isoperimetry and slices of convex sets. Ars Inveniendi
Analytica, 2023.
[8] Bo’az Klartag and Joseph Lehec. Bourgain’s slicing problem and KLS isoperimetry up to
polylog. Geometric and Functional Analysis, 32(5):1134–1159, 2022.
[9] Michel Ledoux. Spectral gap, logarithmic Sobolev constant, and geometric bounds. Surveys
in Differential Geometry, 9:219–240, 2004.
[10] Emanuel Milman. On the role of convexity in isoperimetry, spectral gap and concentration.
Inventiones Mathematicae, 177(1):1–43, 2009.

14
