# Complete Resolution of the Baricz-Ponnusamy Conjecture and Sharp Weighted Correction of Theorem 2 for the Modified Bessel Product I_nu(u) K_nu(u)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-034VCMS5MP9C3B6M/](https://airr.science/papers/ARR-2026-034VCMS5MP9C3B6M/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-034VCMS5MP9C3B6M/ARR-2026-034VCMS5MP9C3B6M-v1.pdf](https://airr.science/papers/ARR-2026-034VCMS5MP9C3B6M/ARR-2026-034VCMS5MP9C3B6M-v1.pdf)
- **AIRR Identifier:** `ARR-2026-034VCMS5MP9C3B6M` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem36
- **AIRR-RATING-1.4 Screening:** 6.94/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026034vcms5mp9c3b6m.v1](https://n2t.net/ark:/77985/a1arr2026034vcms5mp9c3b6m.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Resolution of the Baricz-Ponnusamy Conjecture and Sharp Weighted Correction of Theorem 2 for the Modified Bessel Product I_nu(u) K_nu(u). AIRR.SCIENCE, ARR-2026-034VCMS5MP9C3B6M (v1). https://airr.science/papers/ARR-2026-034VCMS5MP9C3B6M/

```bibtex
@article{arr_2026_034vcms5mp9c3b6m,
  author  = {Lluis Eriksson},
  title   = {{Complete Resolution of the Baricz-Ponnusamy Conjecture and Sharp Weighted Correction of Theorem 2 for the Modified Bessel Product I_nu(u) K_nu(u)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-034VCMS5MP9C3B6M (v1)},
  url     = {https://airr.science/papers/ARR-2026-034VCMS5MP9C3B6M/},
}
```

## Abstract

In 2013, Baricz and Ponnusamy (Proc. Amer. Math. Soc. 141(2), 523-532) studied convexity and Turan-type properties of the modified Bessel product P_ (u):= I_ (u) K_ (u) as a function of the order. They stated as Theorem 2 that the unweighted second difference P_ -1(u) + P_ +1(u) - 2 P_ (u) is non-negative for all 1/2 and u > 0, and conjectured that P_ (u) is log-convex on (-1,) for every fixed u > 0. We completely resolve both statements and establish the exact log-convexity threshold on [0,) together with large-u inflection asymptotics for P_ (u). First, we refute Baricz-Ponnusamy Theorem 2 for every fixed 1/2 and all sufficiently large u > 0, giving the closed-form counterexample P_-1/2(1) + P_3/2(1) - 2 P_1/2(1) = (7 e^-2 - 1)/2 < 0 (with exact sign-change threshold u_disc(1/2) = 0.8966410664), together with integer-order counterexamples at (, u) = (1, 2) and (2, 5). We diagnose the exact algebraic slip in their proof (omission of the factor 2 in (u P_)'' = u P_ '' + 2 P_ ') and establish the sharp weighted repair: for every fixed 1/2, the inequality (12 + c) P_ -1(u) + (12 - c) P_ +1(u) P_ (u) holds for all u > 0 if and only if c 1/(4), and is strict for all u > 0 whenever c > 1/(4) (as well as at c = 1/2 for = 1/2). Second, we refute the Baricz-Ponnusamy conjecture on (-1,) for every fixed u > 0 via the exact reflection identity P_-1(u) = P_1(u) < P_0(u) and the boundary derivative _ P_ (u)|_ =0 = -K_0(u)^2 < 0. While this elementary obstruction settles the originally stated domain (-1,), the deeper question is the exact phase diagram on the natural corrected half-line [0,). Third, on [0,), we prove a complete global if-and-only-if characterization: P_ (u) is log-convex on [0,) if and only if 0 < u u_*, where u_* = 0.3403203351 is the unique positive zero of _0(u):= _ ^2 P_ (u)|_ =0. The proof combines a purely analytic Dixon-Ferrar barrier for 2

## Full Text

AIRR.SCIENCE · ARR-2026-034VCMS5MP9C3B6M v1 [Mathematics] 19 Dec 2026

Complete Resolution of the Baricz-Ponnusamy Conjecture and
Sharp Weighted Correction of Theorem 2 for the Modified Bessel
Product Iν (u)Kν (u)
Lluis Eriksson
December 2026

Abstract
In 2013, Baricz and Ponnusamy (Proc. Amer. Math. Soc. 141(2), 523-532) studied
convexity and Turan-type properties of the modified Bessel product Pν (u) := Iν (u)Kν (u) as
a function of the order ν. They stated as Theorem 2 that the unweighted second difference
Pν−1 (u) + Pν+1 (u) − 2Pν (u) is non-negative for all ν ≥ 1/2 and u > 0, and conjectured
that ν 7→ Pν (u) is log-convex on (−1, ∞) for every fixed u > 0. We completely resolve both
statements and establish the exact log-convexity threshold on [0, ∞) together with large-u
inflection asymptotics for Pν (u).
First, we refute Baricz-Ponnusamy Theorem 2 for every fixed ν ≥ 1/2 and all sufficiently
large u > 0, giving the closed-form counterexample P−1/2 (1) + P3/2 (1) − 2P1/2 (1) = (7e−2 −
1)/2 < 0 (with exact sign-change threshold udisc (1/2) = 0.8966410664 . . .), together with
integer-order counterexamples at (ν, u) = (1, 2) and (2, 5). We diagnose the exact algebraic
slip in their proof (omission of the factor 2 in (uPν )′′ = uPν′′ + 2Pν′ ) and establish the sharp
weighted repair: for every fixed ν ≥ 1/2, the inequality ( 12 + c)Pν−1 (u) + ( 12 − c)Pν+1 (u) ≥
Pν (u) holds for all u > 0 if and only if c ≥ 1/(4ν), and is strict for all u > 0 whenever
c > 1/(4ν) (as well as at c = 1/2 for ν = 1/2).
Second, we refute the Baricz-Ponnusamy conjecture on (−1, ∞) for every fixed u > 0
via the exact reflection identity P−1 (u) = P1 (u) < P0 (u) and the boundary derivative
∂ν Pν (u)|ν=0 = −K0 (u)2 < 0. While this elementary obstruction settles the originally stated
domain (−1, ∞), the deeper question is the exact phase diagram on the natural corrected
half-line [0, ∞).
Third, on [0, ∞), we prove a complete global if-and-only-if characterization: ν 7→ Pν (u)
is log-convex on [0, ∞) if and only if 0 < u ≤ u∗ , where u∗ = 0.3403203351 . . . is the unique
positive zero of Φ0 (u) := ∂ν2 log Pν (u)|ν=0 . The proof combines a purely analytic DixonFerrar barrier for 2ν arsinh(j0,1 /(2u)) ≥ 6, a quadratic integration-by-parts certificate for
u ∈ (0, 1/500], an elementary rational certificate for u ≥ 3, and a self-contained zerofloat FLINT/Arb interval certificate on the remaining compact domain. Finally, we prove
a Kontorovich-Lebedev spectral variance identity for ν 2 ∂ν2 log Pν (u), the exact asymptotic
13
inflection curves ν∗ (u)2 = u2 − 16
+ O(u−2 ) and νconv (u)2 = 12 u2 − 56 + O(u−2 ) (with global
sector uniqueness), the boundary convexity threshold uconv = 0.6391066785 . . . above which
ordinary convexity on [0, ∞) fails, and the discrete reverse Turan failure Pν−1 (u)Pν+1 (u) <
Pν (u)2 for large u. All computational steps are verified without floating-point arithmetic,
cross-checked at 50 digits, and paired with an Init-only Lean 4.36.0 formalization of all
algebraic and polynomial certificates.

1

Introduction and Main Results

The product of modified Bessel functions of the first and second kinds,
Pν (u) := Iν (u)Kν (u),

1

u > 0, ν ∈ R,

(1)


plays a central role in probability, potential theory, special functions, and spectral analysis. A
landmark result of Hartman [4] establishes that for every ν > 1/2, the function u 7→ uPν (u) is
concave on (0, ∞) (and for ν = 1/2, uP1/2 (u) = (1 − e−2u )/2 is strictly increasing and strictly
concave on (0, ∞)). While the u-monotonicity, u-concavity, and two-sided rational bounds in u
for Pν (u) have been extensively investigated [4, 1, 6], the convexity and log-convexity of Pν (u)
as a function of the order ν have remained open since the 2013 paper of Baricz and Ponnusamy
[2].
In [2, Theorem 2] (see also the companion preprint arXiv:1010.3346v1, Theorem 2), Baricz
and Ponnusamy stated verbatim:
“Moreover, for all ν ≥ 1/2 and u > 0 we have
2Iν (u)Kν (u) ≤ Iν−1 (u)Kν−1 (u) + Iν+1 (u)Kν+1 (u).

(2)

In particular, the sequence {In (u)Kn (u)}n≥1 is decreasing and convex and for all
u > 0 we have I0 (u)K0 (u) > I1 (u)K1 (u) > I2 (u)K2 (u) > · · · > In (u)Kn (u) > · · · .”
At the close of the same section ([2, Conjecture, p. 531]; arXiv:1010.3346v1, Conjecture),
motivated by their Theorems 1 and 2, they posed verbatim:
“Conjecture. The function ν 7→ Iν (u)Kν (u) is log-convex on (−1, ∞) for all u > 0
fixed.”
We completely settle both statements and establish the true global phase structure of ν 7→
Pν (u). First, (2) is false for every fixed ν ≥ 1/2 once u is sufficiently large, because the proof
in [2] omitted a factor of 2 when substituting recurrences into Hartman’s concavity inequality
uPν′′ (u) ≤ −2Pν′ (u); restoring that factor yields a sharp weighted inequality with exact threshold
weight c = 1/(4ν). Second, the conjecture as stated on (−1, ∞) fails for every u > 0 by an
elementary reflection obstruction P−1 (u) = P1 (u) < P0 (u). Third, on the natural corrected
half-line [0, ∞) where ν 7→ Pν (u) is strictly decreasing, log-convexity undergoes a sharp phase
transition at a single universal constant u∗ ≈ 0.3403203351: it holds globally on [0, ∞) if and
only if 0 < u ≤ u∗ .

1.1

Statement of Main Theorems

Throughout, j0,1 = 2.40482555769577276862 . . . denotes the first positive zero of the Bessel
function J0 , and we define the two boundary curvature functions at ν = 0:
Φ0 (u) :=

∂2
log Pν (u)
,
∂ν 2
ν=0

Ψ0 (u) :=

1 ∂ 2 Pν (u)
.
P0 (u) ∂ν 2 ν=0

(3)

Notice that Φ0 (u) = Ψ0 (u) − (∂ν log Pν (u)|ν=0 )2 < Ψ0 (u) for every u > 0.
Theorem 1.1 (Refutation of Baricz-Ponnusamy Theorem 2 and Sharp Weighted Repair). For
every ν ∈ R and every u > 0, the product Pν (u) = Iν (u)Kν (u) satisfies the exact differentialdifference identities

1 d
uPν′ (u) ,
u du

2ν d2
(2ν + 1)Pν−1 (u) + (2ν − 1)Pν+1 (u) − 4νPν (u) = −
uP
(u)
.
ν
u du2
Pν−1 (u) + Pν+1 (u) − 2Pν (u) = −

Consequently:

2

(4)
(5)


(a) Refutation of [2, Theorem 2]: For every fixed ν ≥ 1/2, the unweighted inequality Pν−1 (u)+
Pν+1 (u) ≥ 2Pν (u) fails for all sufficiently large u > 0, because
Pν−1 (u) + Pν+1 (u) − 2Pν (u) = −

1
+ O(u−5 )
2u3

(u → ∞).

(6)

In particular, for ν = 1/2 and every u > 0,
P−1/2 (u) + P3/2 (u) − 2P1/2 (u) =

(1 + 2u + 4u2 )e−2u − 1
,
2u3

(7)

which is strictly negative for all u > udisc (1/2), where udisc (1/2) = 0.89664106645 . . . is
the unique positive root of e2u = 1 + 2u + 4u2 . At u = 1,
P−1/2 (1) + P3/2 (1) − 2P1/2 (1) =

7e−2 − 1
= −0.0263265086 . . . < 0.
2

Integer-order counterexamples also occur:
P0 (2) + P2 (2) − 2P1 (2) = −0.0104934653 . . . < 0,
P1 (5) + P3 (5) − 2P2 (5) = −0.0017808789 . . . < 0;
the second example involves only positive integer orders and directly refutes the claimed
convexity of {Pn (u)}n≥1 .
(b) Sharp weighted repair: For every fixed ν ≥ 1/2 and real constant c ∈ R, the weighted
inequality


1
1
+ c Pν−1 (u) +
− c Pν+1 (u) ≥ Pν (u)
(8)
2
2
1
. Moreover, inequality (8) is strict for every u > 0
holds for all u > 0 if and only if c ≥ 4ν
1
whenever c > 4ν , and also at c = 1/2 when ν = 1/2.

Theorem 1.2 (Universal Refutation of the Conjecture on (−1, ∞)). For every fixed u > 0, the
function ν 7→ Pν (u) is neither log-convex nor convex on (−1, ∞). More precisely:
(a) P−1 (u) = P1 (u) < P0 (u) and ∂ν Pν (u)|ν=0 = −K0 (u)2 < 0 for every u > 0. Hence Pν (u)
attains a strict interior maximum on (−1, 0), and both P−1+ε (u)P1−ε (u) < P0 (u)2 and
P−1+ε (u) + P1−ε (u) < 2P0 (u) hold for all sufficiently small ε > 0.
(b) As u → 0+ , for every fixed ν ∈ (−1, 0),
∂2
log Pν (u) = ψ1 (−ν) − ψ1 (1 + ν),
u→0+ ∂ν 2
lim

(9)

2

d
where ψ1 (z) = dz
2 log Γ(z) is the trigamma function. This limit is strictly negative on
(−1, −1/2), vanishes at ν = −1/2, and is strictly positive on (−1/2, 0).

Theorem 1.3 (Complete Global Resolution on [0, ∞)). The boundary curvature function Φ0 (u)
has a unique positive zero
u∗ = 0.3403203351316797129600735426152923646 . . . ,

(10)

with Φ0 (u) > 0 for all u ∈ (0, u∗ ) and Φ0 (u) < 0 for all u ∈ (u∗ , ∞). Furthermore, for a fixed
u > 0, the function ν 7→ Pν (u) = Iν (u)Kν (u) is log-convex on [0, ∞) if and only if 0 < u ≤ u∗ .
In fact,

∂2
log
P
(u)
>
0
for
every
(u,
ν)
∈
(0,
u
]
×
[0,
∞)
\ {(u∗ , 0)}.
(11)
ν
∗
∂ν 2
3


Theorem 1.4 (Spectral Variance Identity and Inflection Curve).
(a) Kontorovich-Lebedev spectral variance identity: For every u > 0 and ν > 0,
Z ∞
τ sinh(πτ )
2
Kiτ (u)2 dτ.
Pν (u) = 2
π 0
τ 2 + ν2

(12)

)
Define the probability density pν,u (τ ) ∝ τ sinh(πτ
Kiτ (u)2 on (0, ∞) and the bounded ranτ 2 +ν 2
2

dom variable Y := τ 2ν+ν 2 ∈ (0, 1). Then ν∂ν log Pν (u) = −2E[Y ] and
ν2


∂2
log
P
(u)
=
2
4
Var(Y
)
+
E[Y
]
2E[Y
]
−
1
.
ν
∂ν 2

(13)

In particular, E[Y ] ≥ 1/2 (equivalently −ν∂ν log Pν (u) ≥ 1) is a sufficient condition for
strict log-convexity at (ν, u).
(b) Global analytic log-convexity cone: For every u > 0 and ν > 0 satisfying


j0,1
≥ 6,
2ν arsinh
2u

(14)

we have ∂ν2 log Pν (u) >q0. In particular, ∂ν2 log Pν (u) > 0 holds throughout the explicit
hyperbolic region ν ≥ 52

u2 + 32 for every u > 0.

(c) Exact large-u inflection asymptotics: For any fixed δ ∈ (0, 1) and all sufficiently large
u ≥ u0 (δ), the function ν 7→ ∂ν2 log Pν (u) has a unique zero ν∗ (u) in the sector [δu, δ −1 u],
and it satisfies
ν∗ (u)2 = u2 −

13
+ O(u−2 ),
16

ν∗ (u) = u −

13
+ O(u−3 )
32u

(u → ∞).

(15)

Theorem 1.5 (Ordinary Convexity and Reverse Turan Failure).
(a) The boundary second derivative Ψ0 (u) = P0 (u)−1 ∂ν2 Pν (u)|ν=0 has a unique positive zero
uconv = 0.6391066785732595775461410259632646082 . . . ,

(16)

with Ψ0 (u) > 0 on (0, uconv ) and Ψ0 (u) < 0 on (uconv , ∞). Consequently, ν 7→ Pν (u) fails
to be convex on [0, ∞) for every u > uconv (while it is strictly convex on [0, ∞) for all
u ∈ (0, u∗ ] by Theorem 1.3).
√
(b) For any fixed δ ∈ (0, 1/ 2) and all sufficiently large u ≥ u1 (δ), the function ν 7→ ∂ν2 Pν (u)
has a unique zero νconv (u) in [δu, δ −1 u], satisfying
√
1 2 5
u
5 2
2
−2
νconv (u) = u − + O(u ),
νconv (u) = √ −
+ O(u−3 )
(u → ∞). (17)
2
6
12u
2
(c) For every fixed ν ≥ 0, the discrete Turan expression satisfies
Pν−1 (u)Pν+1 (u) − Pν (u)2 = −

1
4ν 2 − 1
+
+ O(u−8 )
4u4
4u6

(u → ∞),

(18)

and is therefore strictly negative for all sufficiently large u (and for all u > 0 when ν = 0,
by Theorem 1.2(a)).

4


2

Proof of Theorem 1.1: Weighted Recurrences and Refutation
of Theorem 2

Proof of Theorem 1.1. Recall the classical Bessel differentiation recurrences Iν′ (u) = 12 (Iν−1 (u)+
2ν
Iν+1 (u)), Kν′ (u) = − 21 (Kν−1 (u) + Kν+1 (u)), 2ν
u Iν (u) = Iν−1 (u) − Iν+1 (u), and u Kν (u) =
Kν+1 (u) − Kν−1 (u). Multiplying Iν′ Kν + Iν Kν′ by 2ν and applying the two three-term recurrences gives the identity (cf. [2, eq. (2.4)])

2νPν′ (u) = u Pν+1 (u) − Pν−1 (u) .
(19)
2

Differentiating Pν twice and using Iν′′ + u1 Iν′ − (1 + uν 2 )Iν = 0 together with the same modified
Bessel equation for Kν yields the identity (cf. [2, eq. (2.5)])
2νPν′′ (u) = 4νPν (u) − (2ν − 1)Pν−1 (u) − (2ν + 1)Pν+1 (u).

(20)

Adding (19) to u times (20) produces


2ν uPν′′ (u) + Pν′ (u) = 2νu 2Pν (u) − Pν−1 (u) − Pν+1 (u) ,
which divides by 2νu to give (4) for all ν ̸= 0, and extends to ν = 0 by continuity of both sides
in ν. On the other hand, adding twice (19) to u times (20) gives


2ν uPν′′ (u) + 2Pν′ (u) = u 4νPν (u) − (2ν + 1)Pν−1 (u) − (2ν − 1)Pν+1 (u) .
Since (uPν (u))′′ = uPν′′ (u) + 2Pν′ (u), dividing by u yields (5) for all ν ∈ R (at ν = 0,
both sides vanish because P−1 (u) = P1 (u)). Both eliminations are verified formally in Lean
4 (BariczPonnusamy.lean) as the theorems unweighted recurrence identity and sharp weighted recurrence identity.
Diagnosis of the slip in [2]. In the proof of [2, Theorem 2] (arXiv:1010.3346v1, proof of
Theorem 2), after citing Hartman’s concavity of u 7→ uPν (u) for ν ≥ 1/2, the authors wrote
verbatim:
“Consequently, for all u > 0 and ν ≥ 1/2 we have uPν′′ (u) ≤ −2Pν′ (u). Now,
combining this with (19) and (20) we obtain for all u > 0 and ν ≥ 1/2


2ν 2Pν (u) − (Pν−1 (u) + Pν+1 (u)) ≤ 0,
which is equivalent to (2).”
Comparing with (4) and (5), we see that when substituting (19) and (20) into uPν′′ (u)+2Pν′ (u) ≤
0, the factor 2 multiplying Pν′ (u) was dropped, producing uPν′′ (u) + Pν′ (u) ≤ 0 and hence the
false unweighted inequality (2).
Proof of (a). By the standard Poincaré asymptotic expansion of Iν (u) and Kν (u) as u → ∞
(equivalently, solving the third-order linear ODE u3 y ′′′ + 3u2 y ′′ − u(4u2 + 4ν 2 − 1)y ′ − 4u2 y = 0
satisfied by y = Pν (u) in inverse powers of u), we have for every fixed ν ∈ R,


1
4ν 2 − 1 3(4ν 2 − 1)(4ν 2 − 9)
−6
Pν (u) =
1−
+
+ O(u )
(u → ∞).
(21)
2u
8u2
128u4
For any c ∈ R, substituting (21) at orders ν − 1, ν, and ν + 1 yields


1
1
4νc − 1 3(4ν 2 − 1)(4νc − 3)
+ c Pν−1 (u) +
− c Pν+1 (u) − Pν (u) =
−
+ O(u−7 ). (22)
2
2
4u3
32u5

5


Setting c = 0 gives (6), proving that Pν−1 (u) + Pν+1 (u) − 2Pν (u) < 0 for every fixed ν ≥ 1/2
and all sufficiently large u > 0.
For ν = 1/2, we have the elementary formulas P1/2 (u) = (1 − e−2u )/(2u), P−1/2 (u) =
2

2 −2u

e
(1 + e−2u )/(2u), and P3/2 (u) = (u −1)+(u+1)
, whose linear combination gives (7) directly.
2u3
2u
2
Setting f (u) := e − (1 + 2u + 4u ), we have f (0) = f ′ (0) = 0, f ′′ (u) = 4e2u − 8 (strictly
negative on (0, 12 ln 2) and strictly positive on ( 12 ln 2, ∞)), and f (1) = e2 − 7 > 0 (since
P
e2 > 5k=0 2k /k! = 109/15 > 7, proved in Lean as taylor e2 gt 7 cleared). Thus f has a
unique positive zero udisc (1/2) ∈ (0, 1), rigorously enclosed in Stage 1 of verify zero float.py
as 0.89664106645038050377 . . .. The integer counterexamples at (ν, u) = (1, 2) and (2, 5) are
likewise certified in Stage 1.
1
Proof of (b). If c < 4ν
, then 4νc − 1 < 0, so (22) shows that (8) fails for all sufficiently large
u > 0. Conversely, for ν > 1/2, Hartman’s theorem [4] (as directly invoked in [2, Theorem 2])
gives (uPν (u))′′ ≤ 0 on (0, ∞); for ν = 1/2, (uP1/2 (u))′′ = −2e−2u < 0 for all u > 0 directly.
Hence by (5),


1
1
1 d2
1
1
Pν−1 (u) +
Pν+1 (u) − Pν (u) = −
uPν (u) ≥ 0
+
−
2
2 4ν
2 4ν
2u du
1
for every ν ≥ 1/2 and every u > 0, with strict inequality when ν = 1/2. Finally, for any c > 4ν
,
writing


1
1
1
1
1
1
+ c Pν−1 +
− c Pν+1 − Pν =
+
Pν−1 +
−
Pν+1 − Pν
2
2
2 4ν
2 4ν


1
+ c−
Pν−1 − Pν+1 ,
4ν

we verify that Pν−1 (u) > Pν+1 (u) for all ν ≥ 1/2 and u > 0. By (12) (or [5]), ν 7→ Pν (u)
is strictly decreasing on [0, ∞). When ν ≥ 1, this directly yields Pν−1 (u) > Pν+1 (u) since
0 ≤ ν − 1 < ν + 1. When ν ∈ [1/2, 1), set α := 1 − ν ∈ (0, 1/2]; since K−α (u) = Kα (u)
and I−α (u) = Iα (u) + π2 sin(πα)Kα (u) > Iα (u), we obtain Pν−1 (u) = I−α (u)Kα (u) > Pα (u) >
1
Pν+1 (u) because 0 < α < ν + 1. Therefore the second term is strictly positive for every c > 4ν
,
completing the proof of (b).

3

Proof of Theorem 1.2: Universal Failure on (−1, ∞)

Proof of Theorem 1.2. Part (a). Since I−n (u) = In (u) and K−n (u) = Kn (u) for every integer n, we have P−1 (u) = P1 (u) for every u > 0. By (12) (proved in Section 6), the function
ν 7→ Pν (u) is strictly decreasing on [0, ∞), so 0 < P1 (u) < P0 (u). By the algebraic lemma
midpoint refutation criterion (formalized in BariczPonnusamy.lean), it follows immediately that P−1 (u)P1 (u) < P0 (u)2 and P−1 (u) + P1 (u) < 2P0 (u). By continuity of ν 7→ Pν (u) on
R, both strict inequalities persist on [−1 + ε, 1 − ε] ⊂ (−1, ∞) for all sufficiently small ε > 0.
Furthermore, from Iν (u) − I−ν (u) = − π2 sin(πν)Kν (u) and the evenness K−ν (u) = Kν (u),
we have
2
Pν (u) − P−ν (u) = − sin(πν)Kν (u)2 .
π
Dividing by 2ν and letting ν → 0 gives the exact boundary slope
∂Pν (u)
= −K0 (u)2 < 0
∂ν ν=0

(∀u > 0).

(23)

Since P−1 (u) = P1 (u) < P0 (u) and ∂ν Pν (u)|ν=0 < 0, Pν (u) achieves values strictly larger than
P0 (u) on (−1, 0) and hence attains a strict interior maximum in (−1, 0) for every u > 0.
6


Part (b). Fix ν ∈ (−1, 0) and set α = −ν ∈ (0, 1). As u → 0+ , the Frobenius series for Iν (u)
and Kν (u) = Kα (u) give
I−α (u) =


(u/2)−α
1 + O(u2 ) ,
Γ(1 − α)

Kα (u) =


Γ(α)
(u/2)−α 1 + O(u2α ) + O(u2−2α ) ,
2

uniformly together with ν-derivatives on compact subsets of (−1, 0). Hence
log Pν (u) = 2ν log(u/2) + log Γ(−ν) − log Γ(1 + ν) − log 2 + o(1)

(u → 0+ ),

and differentiating
respect to ν cancels the linear term 2ν log(u/2), yielding (9).
P∞ twice with
−2
Since ψ1 (x) = k=0 (x + k) is strictly decreasing on (0, ∞), ψ1 (−ν) − ψ1 (1 + ν) has the same
sign as (1 + ν) − (−ν) = 2ν + 1, completing the proof.

4

Analytic Barriers and Bounds for Theorem 1.3

To prove Theorem 1.3 globally on (0, ∞) × [0, ∞) with zero gaps, we decompose the quadrant
into four overlapping regions:
1. Global large-ν cone: 2ν arsinh(j0,1 /(2u)) ≥ 6 (purely analytic Dixon-Ferrar barrier, Section 4.2).
2. Large-u boundary: u ≥ 3 at ν = 0 (purely elementary rational proof that Φ0 (u) < Ψ0 (u) <
0, Section 4.3).
3. Small-u strip: u ∈ (0, 1/500] and 2ν arsinh(j0,1 /(2u)) ∈ [0, 6] (quadratic integration-byparts certificate, Section 4.4).
4. Compact interior: 1D certification of Φ0 and Ψ0 on [1/500, 3] and 2D certification on
[1/500, u∗ ] × [0, 8/5] via zero-float FLINT/Arb ball arithmetic (Section 5).

4.1

Self-Contained Nicholson Bounds for J0 and J1

We first record a two-line self-contained proof of the exact modulus bounds for J0 and J1 used
in our Dixon-Ferrar integrals.
q
2
Lemma 4.1 (Nicholson Modulus Bounds). For every z > 0, |J0 (z)| ≤ πz
. For every z ≥ j0,1 ,
C1
|J1 (z)| ≤ √
, where
z

q

j0,1 J1 (j0,1 )2 + Y1 (j0,1 )2 = 0.82068380638198839692 . . . ,
s
2
B0 :=
= 0.51451527428653885871 . . . .
πj0,1
C1 :=

(24)

In particular, |J0 (z)| ≤ B0 for all z ≥ j0,1 .
R∞
Proof. By Nicholson’s integral [7, §13.73], Jµ (z)2 + Yµ (z)2 = π82 0 K0 (2z sinh t) cosh(2µt) dt.
√
Substituting s = 2z sinh t (so dt = ds/ 4z 2 + s2 and cosh(2t) = 1 + 2 sinh2 t = 1 + s2 /(2z 2 ))
gives, with w = s/z,
Z ∞
Z ∞

4
2
4
2
2
2
z J0 (z) + Y0 (z) = 2
K0 (s) p
ds < 2
K0 (s) ds = ,
2
π 0
π 0
π
4 + (s/z)
Z ∞
2

4
2 + (s/z)
z J1 (z)2 + Y1 (z)2 = 2
K0 (s) p
ds.
π 0
4 + (s/z)2
7


√
R∞
Here we used 0 K0 (s) ds = π/2 and K0 (s) > 0. The function ϕ(w) := (2 + w2 )/ 4 + w2 has
derivative ϕ′ (w) = w(6 + w2 )/(4 + w2 )3/2 > 0 for all w > 0. Since w = s/z is strictly decreasing
in z, z(J1 (z)2 + Y1 (z)2 ) is strictly decreasing on (0, ∞). Thus zJ1 (z)2 ≤ z(J1 (z)2 + Y1 (z)2 ) ≤ C12
for all z ≥ j0,1 , and zJ0 (z)2 ≤ z(J0 (z)2 + Y0 (z)2 ) < 2/π for all z > 0.

4.2

Global Analytic Dixon-Ferrar Barrier (No-IBP Cone)

For all u > 0 and ν ≥ 0, Watson’s integral representation [7, §13.72] gives
Z ∞
e−2νt J0 (2u sinh t) dt.
Pν (u) =

(25)

0

Since |J0 (2u sinh t)| ≤

q

2
−t/2 ) as t → ∞ by Lemma 4.1, the integrals
π·2u sinh t = Ou (e

Z ∞
Ik (ν, u) :=

tk e−2νt J0 (2u sinh t) dt,

k ∈ {0, 1, 2},

(26)

0

converge absolutely for all u > 0 and ν > −1/4. Differentiating (25) under the integral sign
gives I0 = Pν (u) > 0 and
I0 (ν, u)I2 (ν, u) − I1 (ν, u)2
∂2
log
P
(u)
=
4
.
ν
∂ν 2
I0 (ν, u)2

(27)

Thus ∂ν2 log Pν (u) > 0 if and only if I0 I2 − I12 > 0.
Proposition 4.2 (Global No-IBP Cone). If u > 0 and ν > 0 satisfy


j0,1
K := 2ν arsinh
≥ 6,
2u
then ∂ν2 log Pν (u) > 0. In particular, ∂ν2 log Pν (u) > 0 holds whenever ν ≥ 52

q

u2 + 23 .

Proof. Set t1 := arsinh(j0,1 /(2u)) and t0 := arsinh(1/(2u)) < t1 , and decompose Ik = Mk +
Rt
R∞
Rk where Mk = 0 1 tk e−2νt J0 (2u sinh t) dt and Rk = t1 tk e−2νt J0 (2u sinh t) dt. On [0, t1 ],
J0 (2u sinh t) ≥ 0; on [0, t0 ], we have z := 2u sinh t ∈ [0, 1], and by the alternating power series
of J0 , J0 (z) ≥ 1 − z 2 /4 ≥ 3/4 =: c0 . Since the integrand of the double integral representation
Z Z
1 t1 t1
2
M0 M 2 − M 1 =
(t − s)2 e−2ν(t+s) J0 (2u sinh t)J0 (2u sinh s) dt ds
2 0 0
is pointwise non-negative on [0, t1 ]2 , restricting to [0, t0 ]2 and using J0 ≥ c0 gives, with L := 2νt0 ,
"Z
 Z
 Z
2 #
L

(2ν)4 (M0 M2 − M12 ) ≥ c20

L

e−x dx

0

L

x2 e−x dx −

0

xe−x dx

0

= c20 1 − (L2 + 2)e−L + e−2L .


Because y 7→ arsinh(y)/y is strictly decreasing on (0, ∞) and 1 < j0,1 , we have L/K =
d
(1 − (L2 +
arsinh(1/(2u))/ arsinh(j0,1 /(2u)) ≥ 1/j0,1 , so L ≥ L0 := K/j0,1 . Furthermore, dL
−L
−2L
−2L
2
L
2
2)e +e
)=e
((L −2L+2)e −2) > 0 for all L > 0, because h(L) := (L −2L+2)eL −2
satisfies h(0) = 0 and h′ (L) = L2 eL > 0 for all L > 0. Hence the lower bound is strictly in2 + 2)e−L0 + e−2L0 ).
creasing in L, and therefore (2ν)4 (M0 M2 − M12 ) ≥ c20 (1 − (L
0
R
∞
Next, on [0, t1 ], 0 ≤ J0 (2u sinh t) ≤ 1, so (2ν)k+1 Mk ≤ 0 xk e−x dx = k!, giving (2ν)M0 ≤
1, (2ν)2 M1 ≤ 1, and (2ν)3 M2 ≤ 2. On [t1 , ∞), |J0 (2u sinh t)| ≤ B0 by Lemma 4.1, so
Z ∞
k+1
(2ν) |Rk | ≤ B0
xk e−x dx = B0 e−K pk (K),
K

8


where p0 (K) = 1, p1 (K) = K + 1, and p2 (K) = K 2 + 2K + 2. Expanding I0 I2 − I12 =
(M0 M2 − M12 ) + M0 R2 + M2 R0 − 2M1 R1 + R0 R2 − R12 yields

(2ν)4 (I0 I2 − I12 ) ≥ c20 1 − (L20 + 2)e−L0 + e−2L0


− B0 e−K p2 (K) + 2p0 (K) + 2p1 (K) − B02 e−2K p0 (K)p2 (K) + p1 (K)2

= c20 1 − (L20 + 2)e−L0 + e−2L0
− B0 e−K (K 2 + 4K + 6) − B02 e−2K (2K 2 + 4K + 3).
The subtracted error terms are strictly decreasing in K > 0 (with derivatives −B0 e−K (K 2 +
2K + 2) < 0 and −2B02 e−2K (2K 2 + 2K + 1) < 0), while the leading term is strictly increasing
in K. At K = 6, Stage 2 of verify zero float.py certifies
LHS(6) = 0.184649682003 . . . > 0.084334513223 . . . = RHS(6),
with margin exceeding 0.09. HencepI0 I2 − I12 > 0 for all K ≥ 6.
p
d
Finally, using arsinh(y) ≥ y/ 1 + y 2 for all y > 0 (since dy
(arsinh y − y/ 1 + y 2 ) =
y 2 /(1 + y 2 )3/2 > 0), we obtain


j0,1
2νj0,1
νj0,1
2ν arsinh
.
≥q
=q
2u
2
2 /4
4u2 + j0,1
u2 + j0,1
2 /4 = 1.44579 . . . < 3/2, the condition ν ≥ 5
Because 6/j0,1 = 2.49498 . . . < 5/2 and j0,1
2

q
u2 + 23

implies K > 6.

4.3

Elementary Rational Proof of Φ0 (u) < Ψ0 (u) < 0 for All u ≥ 3

Rπ
R ∞ −u cosh t−νt
From Schlafli’s integralRIν (u) = π1 0 eu cos θ cos(νθ) dθ − sin(πν)
dt and Macdonπ
0 e
∞ −u cosh t
cosh(νt) dt, differentiating twice at ν = 0 gives
ald’s integral Kν (u) = 0 e
Z ∞
∂ν2 Kν (u) ν=0 =
t2 e−u cosh t dt,
∂ν Kν (u)|ν=0 = 0,
0
Z
Z ∞
1 π 2 u cos θ
2
∂ν Iν (u)|ν=0 = −K0 (u),
θ e
dθ + 2
te−u cosh t dt.
∂ν Iν (u) ν=0 = −
π 0
0
2

2

Kν |0
Therefore Ψ0 (u) = ∂νK
+ ∂νII0ν |0 = T1 (u) − T2 (u) + T3 (u) and Φ0 (u) = Ψ0 (u) − T4 (u), where
0

R ∞ 2 −u cosh t
t e
dt
,
T1 (u) := R0 ∞ −u cosh t
dt
0 e
R∞
2 0 te−u cosh t dt
T3 (u) :=
,
I0 (u)

R π 2 u cos θ
θ e
dθ
T2 (u) := R0 π u cos θ
,
dθ
0 e


K0 (u) 2
> 0.
T4 (u) :=
I0 (u)

Lemma 4.3 (Elementary Kernel Inequalities). The following inequalities hold point-wise:
(A1) (1 + s/2)−1/2 ≥ 1 − s/4 for all s ≥ 0.
(A2) (1 − s/2)−1/2 ≤ 1 + s/4 + s2 /2 for all s ∈ [0, 1].
p
(A3) arccos(1 − s)2 / 1 − s/2 ≥ 2s + 65 s2 for all s ∈ [0, 2).
p
(A4) arcosh(1 + s)2 / 1 + s/2 ≤ 2s − 56 s2 + 21 s3 for all s ≥ 0.

9

(28)
(29)


Proof. (A1) For s ≥ 4, 1 − s/4 ≤ 0; for s ∈ [0, 4), squaring gives 1 − (1 + s/2)(1 − s/4)2 =
s2 (6−s)
≥ 0.
32
9
2
(A2) Setting t = s/2 ∈ [0, 1/2], squaring gives (1 − t)(1 + t/2 + 2t2 )2 − 1 = t2 ( 13
4 − 4 t + 2t −
9
1
13
13
9
3
3
4t ) ≥ 0 since 4 t + 4t ≤ 8 + 2 = 8 < 4 .
p
(A3) Set s = 2 sin2 x with x = 21 arccos(1 − s) ∈ [0, π/2). Then arccos(1 − s)2 / 1 − s/2 =
1
4
2
4
2
4x2 / cos x, while 2s + 65 s2 = 4 sin2 x + 10
3 sin x. Since x ≥ sin x + 3 sin x (from the posi2n−1
2
P
2
((n−1)!) 2n
tive Taylor series arcsin(y)2 = ∞
y = y 2 + 31 y 4 + . . . ) and 1/ cos x = (1 −
n=1
(2n)!
sin2 x)−1/2 ≥ 1 + 21 sin2 x, multiplying yields 4x2 / cos x ≥ 4(sin2 x + 13 sin4 x)(1 + 12 sin2 x) =
2
5 2
4
6
4 sin2 x + 10
3 sin x + 3 sin x ≥ 2s + 6 s .
p
(A4) Set s = 2 sinh2 x with x = 21 arcosh(1 + s) ≥ 0. Then arcosh(1 + s)2 / 1 + s/2 =
4x2 / cosh x, so (A4) is equivalent to f (x) ≥ 4x2 for all x ≥ 0, where f (x) := cosh x (4 sinh2 x −
4
6
10
′
3 sinh x + 4 sinh x). We have f (0) = f (0) = 0. Differentiating twice and setting S :=
sinh2 x ≥ 0 gives f ′′ (x) = 13 cosh x Q(S), where Q(S) := 588S 3 + 110S 2 − 12S + 24. By the exact
algebraic identities formalized in BariczPonnusamy.lean as the theorems lemma A4 Q pos and
lemma A4 nonneg, for all S ≥ 0,
110(110S 2 − 12S + 24) = (110S − 6)2 + 2604 > 0 =⇒ Q(S) > 0,
and

(1 + S)Q(S)2 − 576 = 4S 2 86436S 5 + 118776S 4 + 31837S 3 + 5893S 2 + 7752S + 1212 ≥ 0.
√
√
Hence f ′′ (x) = 31 1 + S Q(S) ≥ 13 576 = 8 = (4x2 )′′ for all x ≥ 0. Integrating twice from 0
yields f (x) ≥ 4x2 .
Proposition 4.4 (Large-u Negativity). For every u ≥ 3, Φ0 (u) < Ψ0 (u) < 0.
Proof. In T1 (u), substitute s = cosh t − 1 ∈ [0, ∞) (so dt = (2s + s2 )−1/2 ds = (2s)−1/2 (1 +
s/2)−1/2 ds), and in T2 (u), substitute s = 1 − cos θ ∈ [0, 2] (so dθ = (2s)−1/2 (1 − s/2)−1/2 ds).
R∞
p π (2k−1)!!
Using 0 (2s)−1/2 sk e−us ds = 2u
for k = 0, 1, 2, 3 and Lemma 4.3:
(2u)k
 Upper bound on T1 (u): Applying (A4) in the numerator and (A1) in the denominator
gives
1
− 5 2 + 15 3
16u2 − 10u + 15
T1 (u) ≤ u 8u 1 16u =
.
2u2 (8u − 1)
1 − 8u
 Lower bound on T2 (u): Applying (A3) on [0, 2] and using (2s)−1/2 ≤ 1/2 on [2, ∞) for the
tail gives
r 
 Z ∞

Z 2
arccos(1 − s)2 −us
π 1
5
5
√
+ 2 −
e
ds ≥
s + s2 e−us ds
2u u 8u
12
2s − s2
0
2
r 


π 1
5
8
5
−2u 11
=
+
−e
+
+
.
2u u 8u2
3u 3u2 6u3
11
251
d
For u ≥ 3, 3u
+ 3u8 2 + 6u5 3 ≤ 54u
< u5 , and since du
(u4 e−2u ) = 2u3 (2−u)e−2u < 0 for u > 2,
p
21
we have u4 e−2u ≤ 81e−6 < 100
on [3, ∞). Dividing by π/(2u) yields a tail subtraction
p
√
bounded by 5 2/π (21/100)/(3 3 u3 ) < 1/(5u3 ) (Stage 3 of verify zero float.py).
For the denominator
splitting at s = 1, applying (A2) on [0, 1], and bounding
R 2 of T22(u),
−us
−u
−1/2
e
≤ e with 1 (2s − s )
ds = π/2 on [1, 2] gives

Z 2
0

e−us
√
ds ≤
2s − s2

r

π
2u
10


1
3
π
1+
+ 2 + e−u .
8u 8u
2


Because 72 log(2u/7) ≤ u − 72 for all u > 0, we have u7/2 e−u ≤ (7/2)7/2 e−7/2 <
√
p
−u
16
√
= π2 u1/2 e−u < 3πu−3 < 5u
(7/2)7 e−7 < 6), so (π/2)e
3 . Hence

√

6 (as

π/(2u)

T2 (u) ≥

1
5
1
u + 8u2 − 5u3
1
16
1 + 8u
+ 8u3 2 + 5u
3

=

40u2 + 25u − 8
.
40u3 + 5u2 + 15u + 128

R∞
R∞
2
 Upper bound on T3 (u): Since cosh t ≥ 1 + t2 /2, 2 0 te−u cosh t dt ≤ 2e−u 0 te−ut /2 dt =
u R2
u p π
−2u 
2e−u /u. For the denominator, I0 (u) = eπ 0 (2s − s2 )−1/2 e−us ds ≥ eπ
− e 2u
2u
p
R∞
−2u
(using (1 − s/2)−1/2 ≥ 1 and 2 (2s)−1/2 e−us ds ≤ e 2u ). Dividing by π/(2u) and using
√
√
3
u4 e−2u < 21/100 for u ≥ 3, the numerator is at most 2 2π(21/100)/(3 3 u3 ) < 10u
3 and
√
1
the denominator is at least 1 − (21/100)/(81 6π) > 9/10, so T3 (u) < 3u3 .
Combining the three rational bounds over the positive common denominator D(u) := 6u3 (8u −
1)(40u3 + 5u2 + 15u + 128) > 0 gives Ψ0 (u) < N (u)/D(u), where
N (u) := 3u(16u2 − 10u + 15)(40u3 + 5u2 + 15u + 128)
− 6u3 (8u − 1)(40u2 + 25u − 8) + 2(8u − 1)(40u3 + 5u2 + 15u + 128).
Substituting u = 3 + v (v ≥ 0) yields the exact identity

N (3 + v) = − 1920v 5 + 25256v 4 + 124401v 3 + 277120v 2 + 246163v + 24316 < 0
for every v ≥ 0 (certified in Stage 3 of verify zero float.py and formalized in Lean via
N large u shifted and N large u neg). Hence Φ0 (u) < Ψ0 (u) < 0 for all u ≥ 3.

4.4

Small-u Quadratic Integration-by-Parts Certificate on (0, 1/500]

For u ∈ (0, u0 ] with u0 := 1/500, Proposition 4.2 already certifies ∂ν2 log Pν (u) > 0 whenever
L := 2νt1 ≥ 6, where t1 := arsinh(j0,1 /(2u)) ≥ t1,min := arsinh(250j0,1 ) = 7.09209 . . .. It
remains to certify I0 I2 − I12 > 0 for all u ∈ (0, 1/500] and all ν ≥ 0 with L ∈ [0, 6].
Proposition 4.5 (QUAD-IBP Small-u Positivity). For every u ∈ (0, 1/500] and every ν ≥ 0,
we have ∂ν2 log Pν (u) > 0.
Proof. By Proposition 4.2, we may assume L = 2νt1 ∈ [0, 6]. Splitting Ik = Mk + Rk at t1 as
in Section 4.2, we group the cross terms into a single positive quadratic kernel before taking
absolute values:
I0 I2 − I12 = (M0 M2 − M12 ) + Jcross + (R0 R2 − R12 ),
(30)
where
Z ∞
Jcross :=

Q(t)e−2νt J0 (2u sinh t) dt,

t1
2

Z t1

Q(t) := M2 − 2M1 t + M0 t =

(t − s)2 e−2νs J0 (2u sinh s) ds.

0

We bound the three parts of (30) normalized by t41 :
1. Monotone lower bound on Dmain := (M0 M2 −M12 )/t41 . For every s ∈ [0, 1] and t1 > 0, we have
sinh(t1 s)
sinh(t1 s)
et1 s −e−t1 s
−t1 (1−s) (since et1 (1−2s) ≥ e−t1 ). Hence 2u sinh(t s) = j
1
0,1 sinh t1 ≤
sinh(t1 ) = et1 −e−t1 ≤ e
j0,1 e−t1,min (1−s) . Fix the exact rational cutoff s0 := 487/500 < 1 −
we have 2u sinh(t1 s) ≤ 2, so the alternating series for J0 yields
J0 (2u sinh(t1 s)) ≥ 1 −

log(j0,1 /2)
t1,min . For all s ∈ [0, s0 ],

2
j0,1
e−2t1,min (1−s) =: wlo (s) > 0.
4

11


Because (t − s)2 e−2ν(t+s) J0 (2u sinh t)J0 (2u sinh s) ≥ 0 on [0, t1 ]2 , restricting the double integral
for M0 M2 − M12 to [0, s0 t1 ]2 and substituting J0 ≥ wlo gives Dmain ≥ m
b 0 (L)m
b 2 (L) − m
b 1 (L)2 ,
where
Z s0
Z s0
(s0 − r)k e−(2t1,min −L)r dr,
m
b k (L) :=
sk e−Ls wlo (s) ds = Ek (L, s0 ) − cs0 e−Ls0
0

0

Rα
j2
−2t1,min (1−s0 ) < 1.
with Ek (a, α) := 0 sk e−as ds and cs0 := 0,1
4 e
d
2. Single integration by parts on Jcross and Rk . Let z(t) := 2u sinh t. Since dt
[z(t)J1 (z(t))] =
′
2
1
z(t)z (t)J0 (z(t)) = 2u sinh(2t)J0 (z(t)), integrating by parts once for any C function f (t) =
O(t2 e−2νt ) gives
′
Z ∞
Z ∞
f (t1 )J1 (j0,1 )
f (t)
f (t)J0 (z(t)) dt = − q
−
z(t)J1 (z(t)) dt,
(31)
2u2 sinh(2t)
2 + 4u2
t1
t1
j0,1
p
where the boundary term at ∞ vanishes because |z(t)J1 (z(t))| ≤ C1 z(t) = O(et/2 ) by
Lemma 4.1 while 2u2 sinh(2t) ≍ e2t . Moreover, for all t ≥ t1 , sinh t ≥ et−t1 sinh t1 (as
e2(t−t1 ) ≥ 1), so z(t) ≥ j0,1 et−t1 and 2u cosh t > z(t) ≥ j0,1 et−t1 , giving the uniform kernel
bound
3
|z(t)J1 (z(t))|
C1
C1
≤p
≤ 3/2 e− 2 (t−t1 )
(∀t ≥ t1 ).
(32)
2
2u sinh(2t)
z(t) · 2u cosh t
j0,1

Applying (31) to f (t) = Q(t)e−2νt , the quotient derivative inside the integral evaluates to

′

Q′ (t) − Q(t) 2ν + 2 coth(2t) −2νt
Q(t)e−2νt
=
e
.
2u2 sinh(2t)
2u2 sinh(2t)
For t = t1 + x ≥ t1 ≥ t1,min , we have Q(t) > 0, Q′ (t) > 0, e−2νt ≤ e−L , and 2ν + 2 coth(2t) ≤
L
t1,min + 2 coth(2t1,min ) =: ρ(L). By the triangle inequality and (32),

′

Q(t)e−2νt
C1 e−L − 3 x
z(t)J
(z(t))
≤
e 2 ρ(L) Q(t1 + x) + Q′ (t1 + x) .
1
2
3/2
2u sinh(2t)
j0,1
Expanding Q(t1 +x)/t31 = q0 +q1 (x/t1 )+q2 (x/t1 )2 with 0 ≤ q0 ≤ E0 (L, 1)−2E1 (L, 1)+E2 (L, 1),
0 ≤ q1q≤ 2(E0 (L, 1) − E1 (L, 1)), 0 ≤ q2 ≤ E0 (L, 1), noting Q′ (t1 + x)/t31 = (q1 + 2q2 x/t1 )/t1 ,
R
2 + 4u2 > j , and evaluating ∞ xj e− 23 x dx = j!/(3/2)j+1 for j = 0, 1, 2 yields the
using j0,1
0,1
0
u-uniform upper bound
"
!
#
q0 e−L J1 (j0,1 )
2
2q1
|Jcross |
e−L C1
4q1
16q2
8q2
≤
ρ(L)
q0 +
+
.
+ 3/2
+
+
j0,1 t1,min
3
9t1,min 27t21,min
3t1,min 9t21,min
t41
j t1,min
0,1

Applying the same steps to f (t) = tk e−2νt (k = 0, 1, 2), where (tk e−2νt /(2u2 sinh(2t)))′ =
tk e−2νt (k/t − 2ν − 2 coth(2t))/(2u2 sinh(2t)) and |k/t − 2ν − 2 coth(2t)| ≤ (k + L)/t1,min +
2 coth(2t1,min ), yields u-uniform upper bounds |Rk |/tk+1
≤ rk (L), where
1


X

k  
J1 (j0,1 )
C1
k+L
k
j!
.
rk (L) := e−L 
+
+ 2 coth(2t1,min )
j0,1 t1,min j 3/2 t1,min t1,min
j (3/2)j+1 tj1,min
j=0
0,1
Thus

 |Jcross |hi
I0 I2 − I12
2
≥
m
b
m
b
−
m
b
−
− (r0 r2 + r12 ).
0
2
1
t41
t41
In Stage 4 of verify zero float.py, adaptive interval subdivision in FLINT/Arb certifies this
lower bound to be strictly positive across the entire continuum L ∈ [0, 6] in 151 intervals, with
every certified subinterval having lower endpoint strictly above 1.11989 × 10−4 > 0 (pointwise
values range from 0.01282 at L = 0 to 0.000627 at L = 6, while the lower bound on an adaptive
subinterval naturally sits below the pointwise minimum near its stopping threshold).
12


5

Rigorous Zero-Float FLINT/Arb Certification on the Compact Domain

Combining Propositions 4.2, 4.4, and 4.5, it remains to certify:
(i) the exact unique roots u∗ of Φ0 and uconv of Ψ0 on [1/500, 3] (Stage 5), and
(ii) strict positivity ∂ν2 log Pν (u) > 0 on ([1/500, u∗ ] × [0, 8/5]) \ {(u∗ , 0)} (Stage 6), noting that
at the top edge ν = 8/5 we have 2(8/5) arsinh(j0,1 /(2u∗ )) = 6.319346 . . . > 6, so ν ≥ 8/5
is entirely inside the No-IBP cone of Proposition 4.2.

5.1

Analytic Power-Series Engine and Rigorous Tail Bounds

For any u > 0 and ν ∈ C, write
S(ν, u) :=

∞
X
k=0

(u/2)2k
,
k! Γ(ν + k + 1)

∞

Su (ν, u) := u

X 2k (u/2)2k
∂
S(ν, u) =
,
∂u
k! Γ(ν + k + 1)
k=1

π
(I−ν (u)−
so that Iν (u) = (u/2)ν S(ν, u) and, by Macdonald’s reflection formula Kν (u) = 2 sin(πν)
Iν (u)),


π
(33)
Pν (u) =
S(ν, u)S(−ν, u) − (u/2)2ν S(ν, u)2 .
2 sin(πν)

Expanding around a fixed point νpt ∈ R avoids interval blowup in rgamma(ν + k + 1).
Lemma 5.1 (Weierstrass-Cauchy Tail Enclosure for S and Su ). Fix νpt ∈ R, u ∈ [ulo , uhi ] ⊂
(uhi /2)2
(0, ∞), and truncation order K ≥ 1 such that xmin := νpt + K + 21 ≥ 2 and qu := (K+1)x
(1 +
min
1
1
K ) < 2 . Then for every complex d with |d| ≤ 1/2, the k ≥ K tails of S(νpt + d, u) and
Su (νpt + d, u) are bounded by
Mtail :=

2 (uhi /2)2K
,
K! Γ(xmin )(1 − qtail )

Mtail,u :=

4K (uhi /2)2K
,
K! Γ(xmin )(1 − qu )

2

(uhi /2)
where qtail := (K+1)x
. Consequently, the j-th Taylor coefficient in d of the tail has magnitude
min
j
at most Mtail · 2 (respectively Mtail,u · 2j ).

Proof. For |d| ≤ 1/2 and k ≥ K, write νpt + k + 1 + d = x + iy with x ≥ xmin + (k − K) ≥ 2
and |y| ≤ 1/2. By the Weierstrass product for 1/Γ,
s
!
∞
∞
Y
Γ(x)
y2
y2 X
1
2 2
2
=
1+
≤ exp
= eπ y /12 ≤ eπ /48 < 2.
2
2
Γ(x + iy)
(x + n)
2
(1 + n)
n=0

n=0

Since Γ is strictly increasing on [2, ∞), we have Γ(x) ≥ Γ(xmin + k − K) ≥ Γ(xmin ) xk−K
min .
2(k+1)
Bounding the tail by a geometric series with ratio qtail (for S) and qu (for Su , using 2k ≤
1 + K1 ) yields Mtail and Mtail,u , and Cauchy’s coefficient inequality on |d| ≤ 1/2 supplies the
factor 2j .
Whenever νpt = n ∈ {0, 1, . . . } is an integer, the removable singularity at d = 0 in (33)
is divided out exactly at the formal power-series level: we verify that the d0 coefficient of the
numerator contains 0, shift both numerator and denominator π2 sin(πd) down by one degree,
and divide in FLINT’s arb series.

13


Lemma 5.2 (Real Schlafli-Macdonald Circle Majorants and Cauchy Remainders). For any
νpt ∈ R, radius R0 > 0, and interval u ∈ [ulo , uhi ] ⊂ (0, ∞), define


2
Imaj (wc ) := cosh(πR0 ) I0 (uhi ) + K|R0 −wc | (ulo ) ,
Kmaj (wc ) := K|wc |+R0 (ulo ).
π
Then for every complex z with |z| ≤ R0 and every u ∈ [ulo , uhi ]:
|Pνpt +z (u)| ≤ M := Imaj (νpt )Kmaj (νpt ),

uhi h
u∂u Pνpt +z (u) ≤ Mu :=
Imaj (νpt − 1) + Imaj (νpt + 1) Kmaj (νpt )
2
i
+ Imaj (νpt ) Kmaj (νpt − 1) + Kmaj (νpt + 1) .

(34)

(35)

P
j
Moreover, if f (z) = ∞
j=0 aj z satisfies |f (z)| ≤ Mf on |z| ≤ R0 , then for any integer D ≥
m ≥ 0 and |z| ≤ r < R0 (q := r/R0 ),
f

(m)

(z) −

D
X
j=m

Mf (D + 1)!
q D+1−m
j!
.
aj z j−m ≤ m
(j − m)!
R0 (D + 1 − m)! (1 − q)m+1

(36)

Proof. Write w = wc + z = aq
+ ib with |b| ≤ R0 and a ∈ [wc − R0 , wc + R0 ]. In Macdonald’s

integral, | cosh((a + ib)t)| = cosh2 (at) − sin2 (bt) ≤ cosh(|a|t) ≤ cosh((|wc | + R0 )t), giving
|Kw (u)| ≤ K|wc |+R0 (ulo ) = Kmaj (wc ). In Schlafli’s integral, | cos((a + ib)θ)| ≤ cosh(πR0 ) for
θ ∈ [0, π], giving
Z
1 π u cos θ
e
cos(wθ) dθ ≤ cosh(πR0 )I0 (u) ≤ cosh(πR0 )I0 (uhi );
π 0

and | sin(πw)| ≤ cosh(πR0 ) while e−at ≤ e(R0 −wc )t ≤ 2 cosh(|R0 − wc |t) for all t ≥ 0, giving
Z
2
sin(πw) ∞ −u cosh t−wt
e
dt ≤ cosh(πR0 ) K|R0 −wc | (ulo ).
π
π
0
This proves (34), and (35) follows from the product rule applied to Iw′ (u) = 12 (Iw−1 (u)+Iw+1 (u))
and Kw′ (u) = − 21 (Kw−1 (u) + Kw+1 (u)).
For (36), Cauchy’s estimate |aj | ≤ Mf /R0j bounds the tail by
!
∞
m−1
X
Y D+1+n−i
Mf (D + 1)!
q D+1−m
qn.
R0m (D + 1 − m)!
D+1−i
n=0

i=0

n
n
n+m−i
Since D + 1 ≥ m, every factor satisfies D+1+n−i
D+1−i = 1 + D+1−i ≤ 1 + m−i = m−i (formalized in
Lean as cauchy derivative tail ratio), so the product is at most n+m
m , whose generating
−(m+1)
series is (1 − q)
.

Lemma 5.3 (Exact Integer Removable-Singularity Jet and u-Derivative). Let νpt ∈ R, d :=
ν − νpt , S+ (d) := S(νpt + d, u), S− (d) := S(−νpt − d, u), S+,u (d) := Su (νpt + d, u), and
S−,u (d) := Su (−νpt − d, u). Define
A(d) := S+ (d)S− (d) − (u/2)2(νpt +d) S+ (d)2 ,

Au (d) := S+,u (d)S− (d) + S+ (d)S−,u (d) − (u/2)2(νpt +d) 2(νpt + d)S+ (d)2 + 2S+ (d)S+,u (d) .
π
π
Then Pνpt +d (u) = 2 sin(π(ν
A(d) and Qνpt +d (u) := u∂u Pνpt +d (u) = 2 sin(π(ν
Au (d).
pt +d))
pt +d))
Moreover, whenever νpt = n ∈ Z≥0 , both A(0) = 0 and Au (0) = 0 vanish identically for
all u > 0, and
(−1)n A(d)/d
(−1)n Au (d)/d
Pn+d (u) = 2
,
Qn+d (u) = 2
,
π sin(πd)/d
π sin(πd)/d

14


2

where π2 sin(πd)/d = 2 − π3 d2 + . . . has invertible constant term 2. In particular, computing the
Taylor jets of S± , S±,u to precision D + 2 and shifting both numerator and denominator by one
degree yields rigorous degree-D Taylor jets of P and Q around n with no division by zero.
Proof. Differentiating A(d) in log u via u∂u ((u/2)2ν ) = 2ν(u/2)2ν gives u∂u A(d) = Au (d), hence
Qνpt +d (u) =

π
Au (d).
2 sin(π(νpt + d))

When νpt = n ∈ Z≥0 , the identity I−n (u) = In (u) implies (u/2)−n S(−n, u) = (u/2)n S(n, u),
hence S(n, u)S(−n, u) − (u/2)2n S(n, u)2 = 0 identically for all u > 0. Thus A(0) = 0 and
Au (0) = u∂u A(0) = 0. Since sin(π(n + d)) = (−1)n sin(πd), dividing both numerator and
denominator by d removes the apparent singularity exactly. Note that S− (d) = S(−νpt − d, u)
is obtained from the Taylor jet of S(−νpt +d, u) by multiplying the j-th coefficient by (−1)j .
Lemma 5.4 (Centered Mean-Value Enclosures in 1D and 2D). Let P (ν, u) := Pν (u) > 0,
Q(ν, u) := u∂u Pν (u), and g(ν, u) := ∂ν2 log Pν (u). Then
 
Q′′ P 2 − 2Q′ P ′ P − QP ′′ P + 2Q(P ′ )2
∂
∂2 Q
=
u g(ν, u) =
,
(37)
∂u
∂ν 2 P
P3
where primes denote ∂ν . For any rectangle [a, b] × [c, d] ⊂ (0, ∞) × [0, ∞) and any reference
point (um , νeval ) ∈ [a, b] × [c, d], set rlog u := max(| log b − log um |, | log um − log a|) and rν :=
max(|d − νeval |, |νeval − c|). Then for every (u, ν) ∈ [a, b] × [c, d],
!
!
g(ν, u) − g(νeval , um ) ≤

sup

|∂ν3 log P | rν +

[a,b]×[c,d]

sup

|u∂u g| rlog u .

Similarly, on any 1D interval [a, b] ⊂ (0, ∞) with um ∈ [a, b],
!
Φ0 (u) − Φ0 (um ) ≤

sup |uΦ′0 |
[a,b]

(38)

[a,b]×[c,d]

Ψ0 (u) − Ψ0 (um ) ≤

rlog u ,

!
sup |uΨ′0 |
[a,b]

rlog u ,

where uΨ′0 (u) = (Q′′ P − QP ′′ )/P 2 |ν=0 .
Proof. Since ∂ν and u∂u commute on (0, ∞) × R and u∂u log P = Q/P , differentiating twice
in ν gives (37). Applying the Mean Value Theorem to the smooth function (ξ, ν) 7→ g(ν, eξ )
along the line segment from (log um , νeval ) to (log u, ν) yields (38) and its 1D specializations
immediately.

5.2

Proof of Theorem 1.3 and Certification Summary

Proof of Theorem 1.3. Step 1 (Unique positive zero of Φ0 ). By Proposition 4.5, Φ0 (u) > 0 for
all u ∈ (0, 1/500]. By Proposition 4.4, Φ0 (u) < 0 for all u ≥ 3. On [1/500, 3], Stage 5 of
verify zero float.py evaluates Φ0 (u) and uΦ′0 (u) from Lemma 5.3 at νpt = 0 with K = 22
terms (Lemma 5.1 holds with xmin = 22.5 ≥ 2 and qu < 0.006 ≪ 1/2) at 50-digit working
precision, using the centered 1D mean-value enclosure of Lemma 5.4:
 Bisection on [34/100, 35/100] encloses a root

u∗ ∈ [0.34032033513167971296007354261529236463 ± 3.51 × 10−39 ].
 Adaptive log-midpoint subdivision certifies Φ0 (u) > 0 on [1/500, ulo
∗ −1/100] (51 intervals),
′
lo
hi
uΦ0 (u) < 0 on [u∗ − 1/100, u∗ + 1/100] (7 intervals), and Φ0 (u) < 0 on [uhi
∗ + 1/100, 3]
(955 intervals).

15


Hence u∗ is the unique positive zero of Φ0 on (0, ∞), with Φ0 > 0 on (0, u∗ ) and Φ0 < 0 on
(u∗ , ∞). In particular, for every u > u∗ , ∂ν2 log Pν (u)|ν=0 = Φ0 (u) < 0, so ν 7→ Pν (u) is not
log-convex on [0, ∞).
Step 2 (Global sufficiency for 0 < u ≤ u∗ ). For u ∈ (0, 1/500] and all ν ≥ 0, ∂ν2 log Pν (u) > 0 by
hi
Proposition 4.5. For u ∈ [1/500, u∗ ] and ν ≥ 8/5, 2ν arsinh(j0,1 /(2u)) ≥ 16
5 arsinh(j0,1 /(2u∗ )) =
2
6.319346 . . . > 6, so ∂ν log Pν (u) > 0 by Proposition 4.2.
It remains to cover [1/500, u∗ ] × [0, 8/5]. Stage 6 of verify zero float.py partitions this
rectangle into three subregions with ε := 1/100, using expansion degree D = 14, truncation
K = 12, circle radius R0 = 9/20, and integer snapping to n ∈ {0, 1} whenever |vm − n| < 3/25
and |c − n|, |d − n| < R0 /3 (which guarantees that the evaluation radius r = max(|c − νpt |, |d −
νpt |) < R0 /2 lies strictly inside the disk of Lemma 5.2). On each box, derivatives P (m) , Q(m)
(0 ≤ m ≤ 3) are enclosed via Lemmas 5.1, 5.2, and 5.3, and combined via the centered meanvalue enclosure (38) of Lemma 5.4:
hi
3
(a) Corner box [ulo
∗ − ε, u∗ ] × [0, ε]: 15 boxes certify ∂ν log Pν (u) > 0 everywhere on the
corner. For any (u, ν) in the corner with u ≤ u∗ and ν > 0, the Mean Value Theorem
gives ∂ν2 log Pν (u) = Φ0 (u) + ν ∂ν3 log Pν̃ (u) > 0 since Φ0 (u) ≥ 0 and ∂ν3 log Pν̃ (u) > 0; for
ν = 0 and u < u∗ , Φ0 (u) > 0 by Step 1.
2
(b) Bottom strip [1/500, ulo
∗ − ε] × [0, ε]: 77 boxes certify ∂ν log Pν (u) > 0 directly.

(c) Main region [1/500, uhi
∗ ] × [ε, 8/5]: 4924 evaluated boxes plus 43 boxes pruned directly by
Proposition 4.2 certify ∂ν2 log Pν (u) > 0 everywhere.
This establishes (11) and completes the proof of Theorem 1.3.

6

Proof of Theorems 1.4 and 1.5: Spectral Variance, Inflection
Curves, and Reverse Turan

Proof of Theorem
Part (a). Consider the self-adjoint modified Bessel differential operator
 1.4.
d
d
2
L := −u du u du +u on L2 ((0, ∞), du/u). For ν > 0, the resolvent kernel (L+ν 2 )−1 (u, v) is the
Green’s function Gν (u, v) = Iν (min(u, v))Kν (max(u, v)) (since (L + ν 2 )Iν = (L + ν 2 )Kν = 0,
Iν (u) → 0 as u → 0+ , Kν (u) → 0 as u → ∞, and the Wronskian satisfies u(Iν′ Kν − Iν Kν′ ) = 1).
On the other hand, by the Kontorovich-Lebedev spectral theorem [3, §10.43],
R ∞ L has purely continuous spectrum [0, ∞) with real generalized eigenfunctions Kiτ (u) = 0 e−u cosh t cos(τ t) dt
(LKiτ = τ 2 Kiτ ) and spectral density π22 τ sinh(πτ ) dτ on (0, ∞). Evaluating the spectral expansion of (L + ν 2 )−1 (u, v) on the diagonal v = u yields the exact Stieltjes representation (12) with
strictly positive density π22 τ sinh(πτ )Kiτ (u)2 > 0 (since Kiτ (u)2 = O(τ −1 e−πτ ) as τ → ∞, the
integral converges absolutely for all ν > 0). Differentiating (12) under the integral sign with
respect to ν gives
Z ∞
dµu (τ )
2
Pν′ (u) = −2ν
= − Pν (u) E[Y ],
2
2
2
(τ + ν )
ν
0
Z ∞ 2
2
6ν − 2τ
Pν′′ (u) =
dµu (τ )
(τ 2 + ν 2 )3
0
Z ∞ 2

2
4ν − (τ 2 + ν 2 ) ν 2
2
2
= 2
dµ
(τ
)
=
P
(u)
4E[Y
]
−
E[Y
]
,
u
ν
ν 0
(τ 2 + ν 2 )2 τ 2 + ν 2
ν2
where dµu (τ ) := π22 τ sinh(πτ )Kiτ (u)2 dτ and Y = ν 2 /(τ 2 + ν 2 ) ∈ (0, 1). Consequently,
 ′ 2
∂2
P ′′
P
ν 2 2 log Pν (u) = ν 2 ν − ν ν
∂ν
Pν
Pν


= 2(4E[Y 2 ] − E[Y ]) − 4(E[Y ])2 = 2 4 Var(Y ) + E[Y ](2E[Y ] − 1) ,
16


which is (13) (formalized in Lean as spectral variance identity). Since Y is non-degenerate
on (0, 1), Var(Y ) > 0, so E[Y ] ≥ 1/2 implies ∂ν2 log Pν (u) > 0.
Part (b) was proved in Proposition 4.2.
Part (c). By Olver’s uniform asymptotic expansion of Iν (u) and Kν (u) [3, §10.41],
√ Pν (u) is
analytic in ν in a sector around the positive real axis and satisfies uniformly as R := u2 + ν 2 →
∞ (with ν/u in any compact complex neighborhood of [δ, δ −1 ]):


B1 (u, ν)
1
u2 (u2 − 4ν 2 )
−4
1+
Pν (u) =
+
O(R
)
,
B
(u,
ν)
:=
,
(39)
1
2R
R2
8R4
1
where B1 is determined uniquely by substituting the ansatz y = 2R
(1 + B1 /R2 + O(R−4 ))
3 y ′′′ + 3u2 y ′′ − u(4u2 + 4ν 2 − 1)y ′ − 4u2 y = 0 (collecting the R−1
into the third-order ODE u√
coefficient in u = Rv, ν = R 1 − v 2 ). Because the O(R−4 ) remainder in (39) is holomorphic in
ν on disks of radius cδ R centered at ν ∈ [δu, δ −1 u], Cauchy’s integral formula permits term-byterm differentiation in ν, with each ∂ν multiplying the remainder by O(R−1 ). Taking logarithms
gives log Pν (u) = − log(2R) + B1 (u, ν)/R2 + O(R−4 ), and direct differentiation yields

 ν 2 − u2
∂2
−
log(2R)
=
,
∂ν 2 
R4

∂ 2 B1 (u, ν)
−u2 (40ν 4 − 73ν 2 u2 + 7u4 )
=
,
∂ν 2
R2
4R10

(40)
(41)

so that uniformly on [δu, δ −1 u],
∂2
ν 2 − u2 u2 (40ν 4 − 73ν 2 u2 + 7u4 )
log
P
(u)
=
−
+ O(R−6 ).
ν
∂ν 2
R4
4R10

(42)

To prove global uniqueness on [δu, δ −1 u], fix η := min(1/2, (1 − δ)/2). Outside |ν/u − 1| ≤ η, we
have |ν 2 − u2 |/R4 ≥ c1 (δ)u−2 , which strictly dominates the O(u−4 ) correction for all sufficiently
large u; thus every zero in [δu, δ −1 u] lies in Iu := [(1 − η)u, (1 + η)u]. On Iu , differentiating (40)
gives


∂ ν 2 − u2
2ν(3u2 − ν 2 )
=
≥ c2 u−3 > 0
∂ν
R4
R6
(since ν/u ≤ 3/2 implies 3u2 − ν 2 ≥ 34 u2 ), which strictly dominates the O(u−5 ) derivative of
the remainder. Hence ∂ν2 log Pν (u) is strictly increasing on Iu and changes sign from negative to
positive, proving existence and global uniqueness of ν∗ (u) on [δu, δ −1 u]. Finally, setting ν 2 =
2
4
13
u2 + a with a = O(1) in (42) and noting that (41) evaluates at ν = u to −u (40−73+7)u
= 64u
4
4(2u2 )5
gives
13
a + 16
∂2
a
13
−6
log
P
(u)
+
+
O(u
)
=
+ O(u−6 ),
=
ν
4
4
4
∂ν 2
4u
64u
4u
2
2
ν =u +a
−2
which yields ν∗ (u)2 = u2 − 13
16 + O(u ) and (15).

Proof of Theorem 1.5. Part (a). For u ∈ (0, 1/500], Ψ0 (u) > Φ0 (u) > 0 by Proposition 4.5.
For u ≥ 3, Ψ0 (u) < 0 by Proposition 4.4. On [1/500, 3], Stage 5 of verify zero float.py
encloses uconv ∈ [0.63910667857325957754614102596326460820 ± 4.30 × 10−39 ] and certifies (via
′
lo
hi
Lemma 5.4) Ψ0 > 0 on [1/500, ulo
conv −1/100] (35 boxes), uΨ0 < 0 on [uconv −1/100, uconv +1/100]
(1 box), and Ψ0 < 0 on [uhi
conv +1/100, 3] (623 boxes). Hence Ψ0 (u) < 0 for all u > uconv , proving
failure of convexity on [0, ∞) for every u > uconv .
Part (b). Differentiating (39) twice in ν (justified by Cauchy’s integral formula on complex
disks of radius cδ R as in Theorem 1.4(c)) yields uniformly on [δu, δ −1 u],
∂ 2 Pν (u)
2ν 2 − u2 15u2 (8ν 4 − 12ν 2 u2 + u4 )
=
−
+ O(R−7 ).
∂ν 2
2R5
16R11
17


√
√
On the neighborhood |ν/u − 1/ 2| ≤ η1 , with η1 := min(1/4, (1/ 2 − δ)/2), the leading
2
2)
2
2
= 3ν(3u2R−2ν
is uniformly bounded below by c3 u−4 > 0 (since ν/u < 1
derivative ∂ν 2ν2R−u
5
7
implies 3u2 − 2ν 2 > u2 ), while outside this neighborhood the leading term dominates O(u−5 ).
This proves global uniqueness of νconv (u) in [δu, δ −1 u] for large u. Substituting ν 2 = 21 u2 + a
√
√
2 (2−6+1)u4
10 6
=
yields
and noting that the subleading term evaluates at ν = u/ 2 to −15u
81u5
16(3/2)11/2 u11
√

4 6 a + 65
∂ 2 Pν (u)
=
+ O(u−7 )
∂ν 2 ν 2 =u2 /2+a
27u5

(u → ∞),

giving (17).
Part (c). Substituting the fixed-ν expansion (21) at ν − 1, ν, and ν + 1 into Pν−1 (u)Pν+1 (u) −
Pν (u)2 cancels the u−2 term identically and yields (18).

7

Multi-Layer Computational and Formal Verification

Every computational and algebraic claim in this paper is independently verified across four
layers in the accompanying public MIT repository (summarized in Table 1):
https://github.com/lluiseriksson/baricz-ponnusamy-ik-logconvex
Layer

Artifact

Scope Verified

Result

Zero-float
50-digit check
Test suite
Lean 4.36.0

verify zero float.py
hp check.py
test verification.py
BariczPonnusamy.lean

Stages 0 to 6, AST (0, 0, 0)
Identities, thresholds, KL, asymptotics
AST gate, 6 positive, 6 negative controls
14 Init-only theorems + audit

Pass (38.5s)
HP ALL PASS
pytest -W error
⊆ {propext, Quot.sound}

Table 1: Summary of the four independent verification layers in the accompanying repository.
 Zero-float AST (0, 0, 0) verification: The script verify zero float.py has zero floatingpoint literals, zero float() calls, and zero math or numpy imports (enforced by the AST
gate test). Exact rational checks use Python Fraction, while transcendental bounds use
flint.arb and flint.arb series.
 50-digit independent cross-check: The script verify/hp check.py independently verifies
all recurrence identities to < 10−32 , matches udisc (1/2), u∗ , and uconv to 35+ digits, checks
the Kontorovich-Lebedev integral and variance identity, and confirms the asymptotic inflection shifts ν∗ (u)2 − u2 → −13/16 and νconv (u)2 − u2 /2 → −5/6 at u = 10, 20, 40.
 Adversarial negative controls: The test suite tests/test verification.py runs under
pytest -W error and verifies sharpness by confirming failure when c < 1/(4ν), failure of
Φ0 past u∗ , failure of Ψ0 past uconv , failure of the No-IBP inequality at K = 5, discrete
reverse Turan failure at large u, and rejection of QUAD-IBP when u0 is pushed to 1/200.
 Lean 4.36.0 Init-only formalization: The module lean/BariczPonnusamy.lean compiles
with -DwarningAsError=true, zero sorry, zero admit, and zero native decide. The
audit file AuditAxioms.lean confirms that all 14 formalized theorems depend only on
axioms within {propext, Quot.sound}.

References
[1] A. Baricz, Bounds for modified Bessel functions of the first and second kinds, Proc. Edinb.
Math. Soc. (2) 53 (2010), no. 3, 575-599.
18


[2] A. Baricz and S. Ponnusamy, On Turan type inequalities for modified Bessel functions, Proc.
Amer. Math. Soc. 141 (2013), no. 2, 523-532.
[3] NIST Digital Library of Mathematical Functions, https://dlmf.nist.gov/, Chapter 10
(Bessel Functions).
[4] P. Hartman, On the products of solutions of second order disconjugate differential equations
and the Whittaker differential equation, SIAM J. Math. Anal. 8 (1977), no. 3, 558-571.
[5] P. Hartman and G. S. Watson, “Normal” distribution functions on spheres and the modified
Bessel functions, Ann. Probab. 2 (1974), no. 4, 593-607.
[6] J. Segura and T. Suzuki, Two-sided bounds for the product of modified Bessel functions
Iν (x)Kν (x) and its logarithmic derivative, arXiv:2610.07933 (2026).
[7] G. N. Watson, A Treatise on the Theory of Bessel Functions, 2nd ed., Cambridge University
Press, 1944.

19
