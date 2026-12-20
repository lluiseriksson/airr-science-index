# Exact Theta(n^-4) Entropic Ricci Curvature of Discrete Cycles, Paths, Tori, and Finite Abelian Cayley Graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4K19KQHDYR8XG9EW/](https://airr.science/papers/ARR-2026-4K19KQHDYR8XG9EW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4K19KQHDYR8XG9EW/ARR-2026-4K19KQHDYR8XG9EW-v1.pdf](https://airr.science/papers/ARR-2026-4K19KQHDYR8XG9EW/ARR-2026-4K19KQHDYR8XG9EW-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4K19KQHDYR8XG9EW` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Probability Theory, Mathematics, Mathematical physics
- **Keywords:** entropic Ricci curvature, Erbar-Maas curvature, discrete cycles, discrete paths, discrete tori, abelian Cayley graphs, Bregman divergence, logarithmic mean, fourth-order variational problem, Lean 4.36.0 formalization
- **AIRR-RATING-1.4 Screening:** 6.35/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264k19kqhdyr8xg9ew.v1](https://n2t.net/ark:/77985/a1arr20264k19kqhdyr8xg9ew.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Theta(n^-4) Entropic Ricci Curvature of Discrete Cycles, Paths, Tori, and Finite Abelian Cayley Graphs. AIRR.SCIENCE, ARR-2026-4K19KQHDYR8XG9EW (v1). https://airr.science/papers/ARR-2026-4K19KQHDYR8XG9EW/

```bibtex
@article{arr_2026_4k19kqhdyr8xg9ew,
  author  = {Lluis Eriksson},
  title   = {{Exact Theta(n^-4) Entropic Ricci Curvature of Discrete Cycles, Paths, Tori, and Finite Abelian Cayley Graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4K19KQHDYR8XG9EW (v1)},
  url     = {https://airr.science/papers/ARR-2026-4K19KQHDYR8XG9EW/},
}
```

## Abstract

We determine the exact asymptotic order of the Erbar-Maas entropic Ricci curvature kappa_EM(C_n) of the discrete n-cycle C_n, resolving the (log n)^2 gap left open by Kamtue, Liu, Munch, and Peyerimhoff (2024), who established 1/(100 n^4) <= kappa_EM(C_n) <= 640,000 (log n)^2 / n^4. We prove that kappa_EM(C_n) = Theta(n^-4) with explicit, unconditional two-sided bounds for every n >= 3: 1/(2 n^4) < 8 / (n * (((n-1)*((n-1)^2+2))^(1/4) + 2 n^(1/4))^4) <= kappa_EM(C_n) < 1000 / n^4, and asymptotically 8 <= liminf n^4 kappa_EM(C_n) <= limsup n^4 kappa_EM(C_n) <= Lambda_* <= 22627 pi^4 / 12800 < 172.2. This eliminates the (log n)^2 factor completely, improves the lower bound by 50x unconditionally (all n >= 3) and 800x asymptotically, improves the upper bound by > 3,700 (log n)^2 -> infinity, and compresses the asymptotic upper-to-lower ratio from 6.4 x 10^7 (log n)^2 down to < 21.6. Our proof rests on an exact Bregman-Square Bochner identity decomposing 8n B_{C_n}(rho, psi) into nonnegative discrete gradient-difference squares and symmetrized logarithmic-mean Bregman divergences D_1 + D_2, coupled with two sharp pointwise Bregman laws: (i) the Sharp Concave Bregman-Laplacian Inequality D_1 + D_2 >= (2/3)(2 sqrt(b) - sqrt(a) - sqrt(c))_+^2 (unimprovable constant 2/3, proved in six lines via an even power series with strictly positive coefficients for k >= 3), and (ii) the sharp pointwise upper bound D_1 <= ((a+b)/24)(b^2-ac)^2/(ab min(b^2,ac)). In the continuum scaling limit, the O(h^4) term decouples into a fourth-order variational constant Lambda_* admitting a four-way exact representation and the rigorous enclosure omega_1^4/6 ~ 83.427 <= Lambda_* <= 22627 pi^4 / 12800 ~ 172.193, where omega_1 ~ 4.73004 is the first clamped-beam eigenvalue (cos omega_1 cosh omega_1 = 1). Finally, the same framework establishes the identical Theta(n^-4) law for paths P_n (all n >= 2), exact tensorization for discrete tori C_{n_1} x... x C_{n_d} and grids P_{n_1} x... x P_{n_d}, and a universal sharp lower bound for every finite abelian Cayley graph (G, S) with maximal generator order r = max_{s in S} ord(s) >= 2: kappa_EM(G, S) >= (2/|S|) min{1, min_{ord(s)>=3} kappa_EM(C_{ord(s)})} > 1/(|S| r^4) (and >= (16 - o(1))/(|S| r^4) as r -> infinity), improving the previous 1/(50 |S| r^4) bound by 50x unconditionally and 800x asymptotically. All proofs are elementary and hand-verifiable, and all universal inductive identities and finite-n certificates are machine-checked in 35 standalone Init-only Lean 4.36.0 theorems (zero sorry, zero Classical.choice, zero Lean.ofReduceBool) and an AST-audited zero-float 160-digit interval certifier.

## Full Text

AIRR.SCIENCE · ARR-2026-4K19KQHDYR8XG9EW v1 [Probability Theory] 13 Dec 2026

Exact Θ(n−4) Entropic Ricci Curvature of Discrete
Cycles,
Paths, Tori, and Finite Abelian Cayley Graphs
Lluís Eriksson
Companion Repository (MIT): https://github.com/lluiseriksson/ym-entropic-ricci-cycles-exact-order

December 10, 2026

Abstract
We determine the exact asymptotic order of the Erbar–Maas entropic Ricci curvature
κEM (Cn ) of the discrete n-cycle Cn , resolving the (log n)2 gap left open by Kamtue, Liu, Münch,
n)2
and Peyerimhoff (2024), who established 1001n4 ≤ κEM (Cn ) ≤ 640,000n(log
. We prove that
4
κEM (Cn ) = Θ(n−4 ) with explicit, unconditional two-sided bounds for every n ≥ 3:
1
<
2 n4

8
n


(n − 1)((n − 1)2 + 2)

1/4

+ 2 n1/4

4 ≤ κEM (Cn ) <

1000
,
n4

and asymptotically
8 ≤ lim inf n4 κEM (Cn ) ≤ lim sup n4 κEM (Cn ) ≤ Λ∗ ≤
n→∞

n→∞

22627 π 4
< 172.2.
12800

This eliminates the (log n)2 factor completely, improves the lower bound by 50× unconditionally
(∀ n ≥ 3) and 800× asymptotically, improves the upper bound by > 3,700 (log n)2 → ∞, and
compresses the asymptotic upper-to-lower ratio from 6.4 × 107 (log n)2 down to < 21.6.
Our proof rests on an exact Bregman–Square Bochner identity decomposing 8n BCn (ρ, ψ) into
nonnegative discrete gradient-difference squares and symmetrized logarithmic-mean Bregman
divergences D1 + D2 , coupled with two sharp√
pointwise
laws: (i) the Sharp Concave
√ Bregman
√
Bregman–Laplacian Inequality D1 + D2 ≥ 23 (2 b − a − c)2+ (with unimprovable constant 23 ,
proved in six lines via an even power series with strictly positive coefficients for k ≥ 3), and
(b2 −ac)2
(ii) the sharp pointwise upper bound D1 ≤ a+b
24 ab min(b2 ,ac) . In the continuum scaling limit,
the O(h2 ) and O(h3 ) contributions of the raw Bochner form cancel identically at the discrete
level, while the O(h4 ) term decouples into a fourth-order variational constant Λ∗ admitting a
ω4
π4
four-way exact representation and the rigorous enclosure 61 ≈ 83.427 ≤ Λ∗ ≤ 22627
12800 ≈ 172.193,
where ω1 ≈ 4.73004 is the first clamped-beam eigenvalue (cos ω1 cosh ω1 = 1). Finally, the same
framework establishes the identical Θ(n−4 ) law for paths Pn (∀ n ≥ 2), exact tensorization for
discrete tori Cn1 × · · · × Cnd and grids Pn1 × · · · × Pnd , and a universal sharp lower bound for
every finite abelian Cayley graph (G, S) with maximal generator order r = maxs∈S ord(s) ≥ 2:


2
1
16 − o(1)
κEM (G, S) ≥
as
r
→
∞
,
min 1, min κEM (Cord(s) ) >
and
≥
|S|
|S| r4
|S| r4
ord(s)≥3
1
improving the previous 50 |S|
r 4 bound by 50× unconditionally and 800× asymptotically. All
proofs are completely elementary and hand-verifiable; in addition, every universal inductive
identity and finite-n certificate is machine-checked in standalone Init-only Lean 4.36.0 (zero
sorry, zero Classical.choice, zero Lean.ofReduceBool) and an AST-audited zero-float 160digit interval certifier.

1


Contents
1 Introduction and Main Results
1.1 Background and the Kamtue–Liu–Münch–Peyerimhoff Gap . . . . . . . . . . . . . .
1.2 Main Results . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

2
2
3

2 Bregman–Square Bochner Identities and Sharp Pointwise Laws
2.1 Erbar–Maas Curvature Forms . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
2.2 Proof of Theorem 1.1(a) and (b): Cycle and Path Bochner Identities . . . . . . . . .
2.3 Proof of Theorem 1.1(c): The Sharp 23 Concave Bregman–Laplacian Inequality . . .
2.4 Proof of Theorem 1.1(d): The Sharp Pointwise Bregman Upper Bound . . . . . . . .

5
5
7
8
9

3 Proof of Theorem 1.2: Exact Θ(n−4 ) Law for Cycles
3.1 Discrete Green’s Function and Closed-Form Lower Bound . . . . . . . . . . . . . . .
3.2 4-Buffer ε-Cut Localization and Unconditional All-n Upper Bound . . . . . . . . . .
3.3 Passage to the Continuum Limit: Proof of Theorem 1.2(c) . . . . . . . . . . . . . . .

11
11
13
16

4 Proof of Theorem 1.3: Decoupled O(h4 ) Continuum Law and Λ∗
17
4
4.1 Decoupled O(h ) Scaling Limit and Four-Way Variational Identity . . . . . . . . . . 17
4.2 Clamped-Beam Lower Bound and Exact Closed-Form Upper Families . . . . . . . . 19
5 Proof of Theorem 1.4: Paths, Tori, Grids, and Abelian Cayley Graphs
20
5.1 Paths Pn . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 20
5.2 Self-Contained Commuting-Generator Lemma and Product / Cayley Bounds . . . . 20
6 Machine Verification and Open Problems
22
6.1 Zero-Float Interval Certification and Standalone Lean 4.36.0 Audit . . . . . . . . . . 22
6.2 Open Problems . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 23

1

Introduction and Main Results

1.1

Background and the Kamtue–Liu–Münch–Peyerimhoff Gap

Discrete Ricci curvature plays a central role in spectral geometry, concentration of measure, functional
inequalities, and optimal transport on graphs. Three major notions have been intensively studied
on finite reversible Markov chains (V, Q, π): the Bakry–Émery curvature κBE [1, 9, 5], the Ollivier–
Lin–Lu–Yau coarse Ricci curvature κLLY [8, 4], and the Erbar–Maas (and independently Mielke)
entropic Ricci curvature κEM [6, 2, 7], defined as the optimal geodesic convexity modulus of the
relative entropy Entπ along the discrete 2-Wasserstein space (P+ (V ), W) induced by the logarithmic
mean θ(a, b) = log a−b
a−log b .
A striking phenomenon discovered by Kamtue, Liu, Münch, and Peyerimhoff [3] is that κEM
is strictly non-comparable to κBE and κLLY even on the simplest one-dimensional graphs. On the
discrete n-cycle Cn (equipped with the continuous-time simple random walk generator Lf (i) =
1
1
2 (f (i + 1) + f (i − 1) − 2f (i)) and uniform stationary distribution π ≡ n ), both Bakry–Émery and
Ollivier–Lin–Lu–Yau curvatures vanish identically for all n ≥ 5 (κBE (Cn ) = κLLY (Cn ) = 0). By
contrast, Kamtue, Liu, Münch, and Peyerimhoff [3] proved that Cn has strictly positive entropic
Ricci curvature for every n ≥ 3, establishing:
• For every finite abelian Cayley graph (G, S) with symmetric generating set S = −S (0 ∈
/ S),
uniform transition rates 1/|S|, and maximal generator order r = maxs∈S ord(s),
κEM (G, S) ≥

1
,
50 |S| r4

which in particular yields κEM (Cn ) ≥ 1001n4 on Cn (|S| = 2, r = n).
2

(1)


• On cycles C4r (r ≥ 2), constructing a piecewise-exponential density profile with a logarithmic
barrier yields
κEM (C4r ) ≤

2500 (log r)2
r4

=⇒

κEM (Cn ) ≤

640,000 (log(n/4))2
640,000 (log n)2
<
.
4
n
n4
(2)

This left open two natural questions: (1) what is the exact asymptotic order of κEM (Cn ) as n → ∞—
specifically, is the (log n)2 factor genuine or an artifact of the barrier construction?—and (2) what
are sharp quantitative constants for cycles, paths, tori, and general finite abelian Cayley graphs?

1.2

Main Results

We resolve both questions completely. The (log n)2 factor is purely an artifact: κEM (Cn ) decays
at the exact quartic rate Θ(n−4 ), governed in the continuum limit by a decoupled fourth-order
variational problem Λ∗ ∈ [83.427, 172.194].
Throughout, for a, b > 0, let θ(a, b) := log a−b
a−log b (with θ(a, a) := a) be the logarithmic mean,
θ1 (a, b) := ∂a θ(a, b) and θ2 (a, b) := ∂b θ(a, b) its partial derivatives, and
Dθ (u, v) ∥ (a, b) := θ1 (a, b)(u − a) + θ2 (a, b)(v − b) − θ(u, v) − θ(a, b) ≥ 0


the Bregman divergence of the concave function −θ (nonnegative by joint concavity of θ). For a
triple (a, b, c) ∈ (0, ∞)3 , we abbreviate the adjacent-edge Bregman pair by
D1 (a, b, c) := Dθ (b, c) ∥ (a, b) ,

D2 (a, b, c) := Dθ (a, b) ∥ (b, c) .


On a graph with density ρ > 0 and potential ψ, we write di := ψi+1 − ψi , θi := θ(ρi , ρi+1 ),
θ1,i := θ1 (ρi , ρi+1 ), θ2,i := θ2 (ρi , ρi+1 ), and Dν (i) := Dν (ρi , ρi+1 , ρi+2 ) (ν ∈ {1, 2}). All vertex
indices on Cn are taken modulo n.
Theorem 1.1 (Bregman–Square Bochner Identities and Sharp Pointwise Bregman Laws). Let
ρ > 0 and ψ ∈ Rn .
(a) Cycle Bochner identity. On Cn (n ≥ 3, rate 12 per edge, π ≡ n1 ), the Erbar–Maas forms
P
2
ACn and BCn satisfy 2n ACn (ρ, ψ) = n−1
i=0 θi di and
8n BCn (ρ, ψ) =

n−1
Xh

i

(θi + θi+1 )(di+1 − di )2 + D1 (i) d2i + D2 (i) d2i+1 .

(3)

i=0

(b) Path Bochner identity. On the path Pn with vertices {0, 1, . . . , n − 1} (n ≥ 2, uniform
P
2
π ≡ n1 , rate 21 on each edge (i, i + 1) for 0 ≤ i ≤ n − 2), 2n APn (ρ, ψ) = n−2
i=0 θi di and
8n BPn (ρ, ψ) = θ0 + (θ1,0 + θ2,0 )ρ0 d20 + θn−2 + (θ1,n−2 + θ2,n−2 )ρn−1 d2n−2


+

n−3
Xh


i

(θi + θi+1 )(di+1 − di )2 + D1 (i) d2i + D2 (i) d2i+1 .

(4)

i=0

(c) Sharp Concave Bregman–Laplacian Inequality. For all a, b, c > 0,
√
√ 2
2 √
D1 (a, b, c) + D2 (a, b, c) ≥
2 b − a − c +,
3

(5)

where x+ := max(x, 0). The constant 23 is sharp and unimprovable, attained in the limit
a = c → b− .
(d) Sharp Pointwise Bregman Upper Bound. For all a, b, c > 0,
D1 (a, b, c) ≤

a + b (b2 − ac)2
.
24 ab min(b2 , ac)

1
The constant 24
is sharp, attained as a, c → b.

3

(6)


Theorem 1.2 (Exact Θ(n−4 ) Entropic Ricci Curvature Law for Discrete Cycles Cn ). For every
integer n ≥ 3, the Erbar–Maas entropic Ricci curvature of Cn satisfies:
(a) Closed-form finite-n lower bound:
κEM (Cn ) ≥

8


n (n − 1)((n − 1)2 + 2)

1/4

+ 2 n1/4

4 >

1
.
2 n4

(7)

Moreover, κEM (Cn ) > n14 for all n ≥ 7.
(b) Unconditional all-n two-sided enclosure: For every n ≥ 3,
1000
1
< κEM (Cn ) <
.
4
2n
n4

(8)

(c) Asymptotic corridor:
8 ≤ lim inf n4 κEM (Cn ) ≤ lim sup n4 κEM (Cn ) ≤ Λ∗ ≤
n→∞

n→∞

22627 π 4
< 172.2,
12800

(9)

where Λ∗ is the continuum variational constant defined in Theorem 1.3.
Theorem 1.3 (Decoupled O(h4 ) Continuum Bochner Law and Variational Constant Λ∗ ). Define
the admissible profile class
D :=

n

g ∈ C 2 ([0, 1]) : g > 0 on (0, 1), ∃ a > 2 with g(x) = Θ d∂ (x)a ,


g ′ (x) = O d∂ (x)a−1 , g ′′ (x) = O d∂ (x)a−2


o

,

where d∂ (x) := min(x, 1 − x). For g ∈ D, set ρ := g 3/2 and f := ρ1/2 = g 3/4 .
(a) Decoupled O(h4 ) interior scaling limit. Let [a0 , b0 ] ⊂ (0, 1) be any closed subinterval,
let ρ ∈ C 4 ([a0 , b0 ]) satisfy min[a0 ,b0 ] ρ > 0, and let ϕ ∈ C 4 ([a0 , b0 ]). Sampling ρk = ρ(kh)
and ψk = k + ϕ(kh) on a mesh of step h = 1/M and summing over Kh := {k ∈ Z :
[(k − 1)h, (k + 2)h] ⊆ [a0 , b0 ]} yields
i
1 Xh
(θk + θk+1 )(dk+1 − dk )2 + D1 (k) d2k + D2 (k) d2k+1
4 k∈K
h

= h

3

1
2

1
ρ(ϕ ) dx +
24
a0

Z b0

′′ 2

Z b0
a0

′′ 2

ρ (log ρ)

!

dx + O(h4 ).

In particular, the discrete summation by parts (19) cancels all O(h2 ) and O(h3 ) contributions
of the raw Erbar–Maas form (18) identically at the discrete level.
(b) Four-way exact variational identity. For every g ∈ D (with ρ = g 3/2 and f = g 3/4 ), all
four integrals below are finite and satisfy
1
24

Z 1
0

′′ 2

ρ (log ρ)

1
dx =
72
1
=
6

Z 1
0

(ρ′′ )2 (ρ′ )4
3
− 3
ρ
ρ

1
(f ) dx +
18
0

Z 1

′′ 2

Z 1
0

!

dx
(f ′ )4
3
dx =
f2
32

Z 1
0

(g ′′ )2
dx.
g 1/2

(10)

(c) Rigorous two-sided enclosure of Λ∗ . Define the continuum variational constant
Λ∗ := inf J [g
g∈D

3/2

],

J [ρ] :=

1 R1
′′ 2 dx
24 0 ρ (log ρ)
R1
0 ρ(x) dx


4

=

3 R 1 ′′
2
−1/2 dx
32 0 g (x) g(x)
.
R1
3/2 dx
0 g(x)

(11)


Then

ω14
22627 π 4
≤ Λ∗ ≤
< 172.1935,
(12)
6
12800
where ω1 ≈ 4.730040744862704 is the smallest positive root of cos ω cosh ω = 1. Furthermore,
for all q > 2 and a > 2, the explicit profiles g(x) = (x(1 − x))q ∈ D and g(x) = sina (πx) ∈ D
satisfy the exact identities
83.4273 <

3π 4 a3 (3a − 4)
,
32(a − 2)(3a − 2)
(13)
715
10 1248
16π 4
8
giving 4 = 178.75 at q = 3 , 7 ≈ 178.286 at q = 3, 9 ≈ 173.172 at a = 3 , and
11
22627π 4
12800 ≈ 172.193 at a = 4 .
J (x(1 − x))3q/2 =


2q(3q − 1)(3q + 1)(3q 2 − 6q + 4)
,
(q − 2)(3q − 4)(3q − 2)

J sin3a/2 (πx) =


Theorem 1.4 (Paths, Tori, Grids, and All Finite Abelian Cayley Graphs). (a) Paths Pn . For
n = 2, κEM (P2 ) = 1. For every n ≥ 3,
1
<
2 n4

8


(n − 1) (n − 1)((n − 1)2 + 2)

1/4

+ 2 n1/4

4 ≤ κEM (Pn ) <

1000
,
n4

and asymptotically 8 ≤ lim inf n→∞ n4 κEM (Pn ) ≤ lim supn→∞ n4 κEM (Pn ) ≤ Λ∗ < 172.2.
(b) Discrete tori and grids. For any d ≥ 1 and n1 , . . . , nd ≥ 3 (with uniform transition rates
1
2d per coordinate step),
1
1
κEM (Cn1 × · · · × Cnd ) =
min κEM (Cnj ) = Θ
d 1≤j≤d
d maxj n4j


and identically κEM (Pn1 ×· · ·×Pnd ) = d1 min1≤j≤d κEM (Pnj ) = Θ

1
d maxj n4j


!

,

for n1 , . . . , nd ≥ 2.

(c) Universal bound for all finite abelian Cayley graphs. Let G be a finite abelian group
1
with symmetric generating set S = −S (0 ∈
/ S), uniform transition rates |S|
, and maximal
generator order r := maxs∈S ord(s) ≥ 2. Then
κEM (G, S) ≥





2
min 1,

|S|


min κEM (Cord(s) )

s∈S
ord(s)≥3





>




1
.
|S| r4

(14)

Furthermore, κEM (G, S) ≥ 16−o(1)
as r → ∞ (with the o(1) term depending only on r), and
|S| r4
this scaling is sharp in both |S| and r on discrete tori Crd (|S| = 2d).
Table 1 summarizes our quantitative improvements over [3], and Figure 1 illustrates the collapse
of the curvature corridor across n ∈ [3, 104 ].

2

Bregman–Square Bochner Identities and Sharp Pointwise Laws

2.1

Erbar–Maas Curvature Forms

Let (V, Q, π) be a finite reversible Markov chain with generator (Lf )(x) = y∈V Q(x, y)(f (y)−f (x))
and reversible measure π satisfying π(x)Q(x, y) = π(y)Q(y, x). Following Erbar and Maas [2] (see
also [6, 7, 3]), for any positive density ρ ∈ (0, ∞)V and potential ψ ∈ RV , define the discrete
P

5


Table 1: Quantitative comparison between Kamtue–Liu–Münch–Peyerimhoff [3] and this work
1
(normalized random walk rates: 12 per edge on Cn , Pn ; |S|
per generator on abelian Cayley graphs).
Graph / Quantity

KLMP (2024) [3]

This Work

Improvement

1
1
>
(eq. (7))
100 n4
2 n4
Cn lim inf n4 κEM
0.01
≥8
640,000 (log n)2
1000
(4 | n) <
(∀ n ≥ 3)
Cn upper (∀ n ≥ 3)
n4
n4
22627
π4
Cn lim sup n4 κEM
640,000 (log n)2
≤
< 172.2
12800
7
2
Asympt. ratio on Cn
6.4 × 10 (log n)
< 21.6 (8 vs. 172.2)
); [8, 172.2]
Paths Pn (∀ n ≥ 2)
not treated
∈ ( 2n1 4 , 1000
n4
16 − o(1)
1
1
Abelian Cayley (∀ r ≥ 2)
>
(≥
)
50 |S| r4
|S| r4
|S| r4
Cn lower (∀ n ≥ 3)

106

(a) Elimination of the (log n)2 gap across n ∈ [3, 104]

> 640 (log n)2 → ∞
> 3,700 (log n)2 → ∞
Θ((log n)2 ) → O(1)
exact Θ(n−4 )
50× (∀r), 800× (r → ∞)

(b) Convergence to the asymptotic window [8, 172.19]

KLMP (2024) corridor: [0.01, 6.4 × 105(log n)2]
This work: exact Θ(n−4) corridor
Upper bound ( → 22627π4/12800 ≈ 172.19)
Lower bound (Thm. 1.2, → 8)

4-buffer ε-cut (sin33/8 )
Closed-form lower bound (Thm. 1.2)
π ≈ 172.19
Certified asympt. UB 22627
12800
Clamped-beam floor ω14/6 ≈ 83.43
Asymptotic lower limit 8

400

4

300

104

n 4 κEM(Cn)

Normalized curvature n4 κEM(Cn)

108

50× (∀ n ≥ 3)
800×

102
100

200

100

10−2
101

102

Cycle length n

103

0

104

101

102

Cycle length n

Figure 1: Exact Θ(n−4 ) entropic Ricci curvature corridor on discrete cycles Cn . (a) Log–log
comparison of n4 κEM (Cn ) over n ∈ [3, 104 ], showing the collapse of the diverging KLMP (2024)
corridor [0.01, 6.4 × 105 (log n)2 ] into our uniform all-n strip (0.5, 1000) (dotted) and tight asymptotic
corridor [8, 172.19]. (b) Close-up linear-scale view for n ∈ [8, 400], highlighting the convergence of
4
the 4-buffer ε-cut upper bound (sin33/8 ) to 22627π
12800 ≈ 172.19, the clamped-beam continuum floor
ω14 /6 ≈ 83.43, and the closed-form lower bound to 8.
Dirichlet energy A and Bochner form B by
A(ρ, ψ) :=

1 X
π(x)Q(x, y) θ(ρx , ρy ) (ψy − ψx )2 ,
2 x,y∈V

B(ρ, ψ) :=

h1

1 X
θ1 (ρx , ρy )(Lρ)x + θ2 (ρx , ρy )(Lρ)y (ψy − ψx )2
π(x)Q(x, y)
2 x,y∈V
2

(15)

i

− θ(ρx , ρy )(ψy − ψx ) (Lψ)y − (Lψ)x .

(16)

By [2, Theorem 4.5], the entropic Ricci curvature κEM (V, Q, π) is the largest constant κ ∈ R such
that B(ρ, ψ) ≥ κ A(ρ, ψ) for all ρ ∈ (0, ∞)V and ψ ∈ RV , i.e.,
κEM (V, Q, π) =

inf

ρ∈(0,∞)V

B(ρ, ψ)
.
A(ρ, ψ)

(17)

ψ∈RV nonconstant

Notice that both A(ρ, ψ) and B(ρ, ψ) are homogeneous of degree 1 in ρ and degree 2 in ψ, so we
P
need not restrict ρ to x π(x)ρx = 1.
6


We record the elementary properties of the logarithmic mean θ(a, b) =

R 1 1−s s
b ds (a, b > 0):
0 a

(i) Symmetry and homogeneity: θ(a, b) = θ(b, a) and θ1 (a, b)a + θ2 (a, b)b = θ(a, b).
R1

(ii) Exact integral formulas for the partials: θ1 (a, b) =
R1
1−s ds > 0.
0 s(a/b)

s
0 (1 − s)(b/a) ds > 0 and θ2 (a, b) =

(iii) Joint concavity: for every s ∈ [0, 1], (a, b) 7→ a1−s bs is jointly concave on (0, ∞)2 , so θ is jointly
concave and Dθ ((u, v)∥(a, b)) ≥ 0 for all a, b, u, v > 0.
√
(iv) Ordering and derivative sum: ab ≤ θ(a, b) ≤ a+b
θ1 (a, b) + θ2 (a, b) ≥ 1, since substituting
2 and


R1
R
s 7→ 1 − s in θ2 gives θ1 (a, b) + θ2 (a, b) = 0 (1 − s) (b/a)s + (a/b)s ds ≥ 01 2(1 − s) ds = 1.

2.2

Proof of Theorem 1.1(a) and (b): Cycle and Path Bochner Identities

Proof of Theorem 1.1(a). On Cn , π(i) = n1 and Q(i, i ± 1) = 12 , so summing over undirected edges
ei = {i, i + 1} (i ∈ Zn ) gives
X
1 n−1
ACn (ρ, ψ) =
θi d2i ,
2n i=0
and since (Lρ)i = 12 (ρi+1 +ρi−1 −2ρi ) and (Lψ)i+1 −(Lψ)i = 12 (di+1 −2di +di−1 ), each undirected edge
P
P
1 Pn−1
{i, i + 1} appears twice in x,y with equal contribution, so 12 x,y π(x)Q(x, y)[· · · ] = 2n
i=0 [· · · ].
Multiplying by 8n yields
n−1
Xh

8n BCn (ρ, ψ) =

i

θ1,i (ρi+1 + ρi−1 − 2ρi ) + θ2,i (ρi+2 + ρi − 2ρi+1 ) d2i − 2

n−1
X

i=0

θi di (di+1 − 2di + di−1 ).

i=0

(18)

Now split the second sum of (18) by grouping adjacent indices (i, i + 1):
−2

n−1
X

θi di (di+1 − di ) − (di − di−1 ) = 2


i=0

n−1
X

θi+1 di+1 − θi di (di+1 − di ).


i=0

Apply the elementary identity
2(θi+1 di+1 − θi di )(di+1 − di ) = (θi + θi+1 )(di+1 − di )2 + (θi+1 − θi )(d2i+1 − d2i ).

(19)

Rewrite the second term as −(θi+1 − θi )d2i − (θi − θi+1 )d2i+1 . Meanwhile, split the first sum of (18)
into forward and backward increments of (ρi , ρi+1 ):
θ1,i (ρi+1 + ρi−1 − 2ρi ) + θ2,i (ρi+2 + ρi − 2ρi+1 ) = θ1,i (ρi+1 − ρi ) + θ2,i (ρi+2 − ρi+1 )


+ θ1,i (ρi−1 − ρi ) + θ2,i (ρi − ρi+1 ) .


Shift the index i 7→ i + 1 in the backward part multiplying d2i (valid on Cn by cyclic periodicity):
n−1
Xh

i

θ1,i (ρi−1 − ρi ) + θ2,i (ρi − ρi+1 ) d2i =

i=0

n−1
Xh

i

θ1,i+1 (ρi − ρi+1 ) + θ2,i+1 (ρi+1 − ρi+2 ) d2i+1 .

i=0

Combining with −(θi+1 − θi )d2i − (θi − θi+1 )d2i+1 from (19), the coefficient of d2i at step i is precisely
θ1,i (ρi+1 − ρi ) + θ2,i (ρi+2 − ρi+1 ) − (θi+1 − θi ) = Dθ (ρi+1 , ρi+2 ) ∥ (ρi , ρi+1 ) = D1 (i),


and the coefficient of d2i+1 is precisely
θ1,i+1 (ρi − ρi+1 ) + θ2,i+1 (ρi+1 − ρi+2 ) − (θi − θi+1 ) = Dθ (ρi , ρi+1 ) ∥ (ρi+1 , ρi+2 ) = D2 (i).


This proves (3).
7


Proof of Theorem 1.1(b). On Pn with vertices {0, 1, . . . , n − 1}, uniform π ≡ n1 , and rate 12 on each
edge (i, i + 1) (0 ≤ i ≤ n − 2), the generator satisfies (Lf )0 = 12 (f1 − f0 ), (Lf )n−1 = 12 (fn−2 − fn−1 ),
and (Lf )i = 12 (fi+1 + fi−1 − 2fi ) for 1 ≤ i ≤ n − 2. Introducing dummy boundary differences
d−1 := 0 and dn−1 := 0, we have (Lψ)i+1 − (Lψ)i = 12 (di+1 − 2di + di−1 ) for all 0 ≤ i ≤ n − 2.
Summing by parts in the potential term yields
−2

n−2
X

θi di (di+1 − 2di + di−1 ) = 2θ0 d20 + 2θn−2 d2n−2 + 2

i=0

n−3
X

(θi+1 di+1 − θi di )(di+1 − di ).

i=0

Applying (19) to the interior sum i = 0, . . . , n − 3 gives the interior Bregman–Square sum plus
boundary terms 2θ0 d20 and 2θn−2 d2n−2 . For the Lρ sum, the interior transitions i = 0, . . . , n − 3
pair identically into D1 (i)d2i + D2 (i)d2i+1 , while at the left endpoint i = 0 the unpaired term from
(Lρ)0 = 12 (ρ1 −ρ0 ) and (Lρ)1 = 12 (ρ2 +ρ0 −2ρ1 ) leaves θ2,0 (ρ0 −ρ1 ) d20 (since θ1,0 (ρ1 −ρ0 )+θ2,0 (ρ2 −ρ1 )
went into D1 (0)). Adding 2θ0 d20 and invoking Euler homogeneity θ1,0 ρ0 + θ2,0 ρ1 = θ0 :
2θ0 + θ2,0 (ρ0 − ρ1 ) d20 = θ0 + (θ1,0 ρ0 + θ2,0 ρ1 ) + θ2,0 ρ0 − θ2,0 ρ1 d20 = θ0 + (θ1,0 + θ2,0 )ρ0 d20 .


By left–right symmetry, the right boundary (i = n − 2) leaves (θn−2 + (θ1,n−2 + θ2,n−2 )ρn−1 ) d2n−2 .
(Note that for n = 2, the interior sum is empty and both boundary terms combine on the single
edge e0 into (2θ0 + (θ1,0 + θ2,0 )(ρ0 + ρ1 ))d20 , matching (4).)

2.3

Proof of Theorem 1.1(c): The Sharp 23 Concave Bregman–Laplacian Inequality

√
√
√
side of (5) is zero and the inequality
Proof of Theorem 1.1(c). If 2 b ≤ a + c, the right-hand
√
√
√
holds trivially by D1 , D2 ≥ 0. Assume now that 2 b > a + c. By homogeneity of degree 1 in
(a, b, c), normalize b = 1 and write a = x2 , c = y 2 with x, y > 0 and
m :=
Using θ(p, q) =

u := xy ≤ m2 < 1.

R 1 1−s s
q ds, we compute D1 (x2 , 1, y 2 ) explicitly:
0 p

D1 (x , 1, y ) =
2

x+y
∈ (0, 1),
2

2

=

Z 1h
0

Z 1h
0

i

(1 − s)x−2s (1 − x2 ) + sx2−2s (y 2 − 1) − (y 2s − x2−2s ) ds
i

(1 − s)x−2s + sx2−2s y 2 − y 2s ds =

Z 1
0

h

i

x−2s (1 − s) + su2 − u2s ds,

where the x2−2s terms cancel identically via −(1 − s) − s + 1 = 0 and y 2s = x−2s u2s . By symmetry
(x ↔ y), D2 (x2 , 1, y 2 ) = D1 (y 2 , 1, x2 ), yielding the exact integral identity
D1 (x2 , 1, y 2 ) + D2 (x2 , 1, y 2 ) =

Z 1
0

h

i

x−2s + y −2s (1 − s) + su2 − u2s ds.

(20)

For each fixed s ∈ (0, 1):
(1) The function ϕs (u) := (1 − s) + su2 − u2s satisfies ϕ′s (u) = 2su(1 − u2s−2 ) < 0 for all u ∈ (0, 1)
(since 2s − 2 < 0 =⇒ u2s−2 > 1). Since u = xy ≤ m2 < 1, we have ϕs (u) ≥ ϕs (m2 ) > 0.
(2) The function z 7→ z −2s is convex on (0, ∞), so x−2s + y −2s ≥ 2m−2s .
Substituting both inequalities into (20) and writing m = e−t (t > 0) gives
D1 + D2 ≥ G(t) := 2

Z 1h
0

i

(1 − s)e2st + s e(2s−4)t − e−2st ds.

8


Each integral evaluates in closed form via
2

R 1 αs
R
α
α +1
eα −1
and 01 seαs ds = αe −e
:
0 e ds = α
α2

e2t − 2t − 1
,
2t2
0
Z 1
(2t − 1)e−2t + e−4t
s e(2s−4)t ds =
2
,
2t2
0
Z 1
e−2t − 1
e−2st ds =
−2
.
t
0
Z 1

(1 − s)e2st ds =

Summing these three expressions, multiplying G(t) − 23 (2 − 2e−t )2 = G(t) − 83 (1 − e−t )2 by 2t2 et ,
and grouping exponentials into hyperbolic functions yields


8
H(t) := 2t2 et G(t) − (1 − e−t )2
3

= e3t + e−3t − et + e−t − 4t et − e−t −


= 2 cosh(3t) − 2 cosh(t) − 8t sinh(t) −


16 2 t
t e + e−t − 2
3

32 2
t (cosh t − 1).
3

Expanding H(t) in its globally convergent even power series:
• Constant term (k = 0): 2 − 2 = 0.
= 0 (note t2 (cosh t − 1) starts at t4 ).
• t2 term (k = 1): 2·9−2−16
2!
2k

t
• For every k ≥ 2, the coefficient of (2k)!
is

2 · 9k − 2 − 16k −

32
ak
· 2k(2k − 1) =
,
3
3

ak := 6 · 9k − (128k 2 − 16k + 6).

Direct evaluation gives a2 = 6 · 81 − (512 − 32 + 6) = 0 and a3 = 6 · 729 − (1152 − 48 + 6) = 3264 > 0.
By induction on k ≥ 3, since 6 · 9k+1 = 9(6 · 9k ) > 9(128k 2 − 16k + 6) and
9(128k 2 − 16k + 6) − 128(k + 1)2 − 16(k + 1) + 6 = 1024k 2 − 384k − 64 > 0


(∀ k ≥ 3),

ak
2k > 0 for every t > 0, proving
we obtain ak > 0 for all k ≥ 3. Thus H(t) = ∞
k=3 3 (2k)! t
D1 + D2 > 32 (2 − 2m)2 strictly whenever m < 1.
Finally, for sharpness, set a = c = e−2t and b = 1; then equality holds in both Jensen steps, so

P

D1 + D2
G(t)
2
H(t)
2
a3
t→0+ 2
2
3
=
=
+
=
+
t
+
O(t
)
−
−−→ ,
(2 − 2e−t )2
4(1 − e−t )2
3 8t2 et (1 − e−t )2
3 3 · 6! · 8
3
a3
3264
= 17280
= 17
with 3·6!·8
90 . Figure 2(a) displays this sharp convergence.

2.4

Proof of Theorem 1.1(d): The Sharp Pointwise Bregman Upper Bound

Proof of Theorem
1.1(d). As in the proof of part (c), write D1 (a, b, c) using the integral representaR 1 1−s s
tion θ(p, q) = 0 p q ds with t := ac
> 0:
b2
D1 (a, b, c) =

h
b
c b1−s cs i
a1−s bs (1 − s) + s − 1−s s ds =
a
b a b
0

Z 1

Z 1
0

h

i

a−s bs+1 (1 − s) + st − ts ds.

(21)

For fixed s ∈ (0, 1), set ψs (t) := (1 − s) + st − ts . Then ψs (1) = ψs′ (1) = 0 and ψs′′ (ξ) = s(1 − s)ξ s−2 .
We verify directly that
1
(t − 1)2
ψs (t) ≤ s(1 − s)
(∀ t > 0) :
(22)
2
min(1, t)
• If t ≥ 1: for all ξ ∈ [1, t], ξ s−2 ≤ 1, so Taylor’s integral remainder gives ψs (t) = s(1 − s) 1t (t −
(t−1)2
ξ)ξ s−2 dξ ≤ 21 s(1 − s)(t − 1)2 = 21 s(1 − s) min(1,t)
.
R

9


• If 0 < t < 1: define g(t) := 12 s(1 − s)(1 − t)2 − tψs (t). Then g(1) = g ′ (1) = 0, and
g ′′ (t) = s(1 − s) − 2s + s(s + 1)ts−1 = s(s + 1) ts−1 − 1 > 0


(∀ t ∈ (0, 1)),

since s − 1 < 0 =⇒ ts−1 > 1. Integrating g ′′ > 0 twice from t to 1 yields g(t) > 0, i.e.,
2
(t−1)2
ψs (t) < 12 s(1 − s) (1−t)
.
= 12 s(1 − s) min(1,t)
t
Substituting (22) into (21) with t = ac
gives
b2
D1 (a, b, c) ≤

(t − 1)2
2 min(1, t)

Z 1

s(1 − s) a−s bs+1 ds.

0

Now note that a−s bs+1 = ab · a1−s bs and by Young’s inequality a1−s bs ≤ (1 − s)a + sb; since
R1
R1 2
1
2
0 s(1 − s) ds = 0 s (1 − s) ds = 12 , we obtain
Z 1
0

Therefore,
D1 (a, b, c) ≤

s(1 − s) (1 − s)a + sb ds =


a+b
.
12

a + b (b2 − ac)2
b a + b (ac/b2 − 1)2
·
·
=
,
a
24
min(1, ac/b2 )
24 ab min(b2 , ac)

establishing (6). For sharpness, let a = b(1 − ε) and c = b(1 + ε) with ε → 0; then t = 1 − ε2 , so
(1 − s) + st − ts = 21 s(1 − s)ε4 + O(ε6 ) and
b 4
ε + O(ε5 ),
12
a + b (b2 − ac)2
2b(1 − ε/2)
b4 ε4
b 4
=
=
ε + O(ε5 ),
2
4
2
24 ab min(b , ac)
24
b (1 − ε)(1 − ε )
12
D1 (a, b, c) =

1
confirming sharpness of the constant 24
.

(a) Sharpness of the 23 Concave Bregman–Laplacian Law
Symmetric ratio D1 + D2 2 at a = c = m2, b = 1
(2 − 2m)
Exact infimum c * = 23 (Thm. 1.1)

1.6
1.4
1.2
1.0

Sharp limit 23 as m → 1 −

0.8

(b) Variational enclosure of Λ * (Thm. 1.3)
300

Continuum Rayleigh quotient [ρ]

Normalized Bregman ratio

1.8

[sin3a/2 (πx)]
[(x(1 − x))3q/2]

Clamped-beam floor ω14/6 ≈ 83.43

250

q = 3: 1248
≈ 178.29
7

200
150

π ≈ 172.19
a = 114 : 22627
12800
4

100

0.6
0.2

0.4

0.6

0.8

Mean root parameter m = √ a2√+b√ c ∈ (0, 1)

1.0

2.5

3.0

3.5

4.0

Exponent parameter a or q (g(x) = ρ2/3)

4.5

Figure 2: Pointwise and continuum analytical backbones. (a) Symmetric Concave Bregman–
Laplacian ratio (D1 + D2 )/(2 − 2m)2 at a = c = m2 , b = 1, decreasing monotonically to the
sharp infimum c∗ = 23 as m → 1− . (b) Exact continuum variational families J [sin3a/2 (πx)] and
4
11
1248
J [(x(1 − x))3q/2 ] (eq. (13)), achieving 22627π
12800 ≈ 172.19 at a = 4 and
7 ≈ 178.29 at q = 3,
4
strictly above the clamped-beam lower bound ω1 /6 ≈ 83.43.

10


3

Proof of Theorem 1.2: Exact Θ(n−4 ) Law for Cycles

3.1

Discrete Green’s Function and Closed-Form Lower Bound

Lemma 3.1 (Exact Discrete Green’s Function Sum and AM–GM Bound). Let ℓ ≥ 2 and r ∈
{1, . . . , ℓ − 1}. Define Gr (k) := min(k,r) (ℓ−max(k,r))
for k ∈ {1, . . . , ℓ − 1}. Then:
ℓ
(a) For every vector w = (w0 , w1 , . . . , wℓ ) ∈ Rℓ+1 ,


wr −

ℓ−r
r
w0 + wℓ
ℓ
ℓ


=

ℓ−1
X

Gr (k) (2wk − wk−1 − wk+1 ).

(23)

k=1

(b) Moreover,
r(ℓ − r) 2r(ℓ − r) + 1
Gr (k) =
6ℓ
k=1
ℓ−1
X


2

≤

ℓ(ℓ2 + 2)
.
48

(24)

Proof. For part (a), extend Gr (0) := Gr (ℓ) := 0. Summing by parts twice gives
ℓ−1
X

Gr (k)(2wk − wk−1 − wk+1 ) =

k=1

ℓ−1
X

2Gr (k) − Gr (k − 1) − Gr (k + 1) wk − Gr (1)w0 − Gr (ℓ − 1)wℓ .


k=1

r
Direct inspection shows 2Gr (k)−Gr (k −1)−Gr (k +1) = 1k=r , while Gr (1) = ℓ−r
ℓ and Gr (ℓ−1) = ℓ ,
proving (23).
For part (b), set a := r ≥ 1 and b := ℓ − r ≥ 1 (so ℓ = a + b). Splitting at k = a and using
Pm 2
m(m+1)(2m+1)
,
j=1 j =
6

6ℓ2

ℓ−1
X



Gr (k)2 = 6 b2

k=1

a
X

k 2 + a2

b−1
X



j2

j=1

k=1

= a(a + 1)(2a + 1)b2 + (b − 1)b(2b − 1)a2
h

i

= ab (a + 1)(2a + 1)b + (b − 1)(2b − 1)a = ab(a + b)(2ab + 1).
Dividing by 6ℓ2 yields the equality in (24). Since 4ab ≤ (a + b)2 = ℓ2 , we have
8ab(2ab + 1) = (4ab)2 + 2(4ab) ≤ ℓ4 + 2ℓ2 = ℓ2 (ℓ2 + 2),
and dividing by 48ℓ gives the upper bound in (24).
Proposition 3.2 (Unified Closed-Form Lower Bound on Cn and Pn ). For every n ≥ 3,
κEM (Cn ) ≥

8


n (n − 1)((n − 1)2 + 2)

1/4

+ 2 n1/4

4 ,

(25)

and for the path Pn (n ≥ 3), the identical lower bound holds with the leading factor n replaced by
n − 1:
8
κEM (Pn ) ≥
(26)

4 .
1/4
1/4
2
(n − 1) (n − 1)((n − 1) + 2)
+ 2n
Consequently, κEM (Cn ) > 2 1n4 for all n ≥ 3, κEM (Cn ) > n14 for all n ≥ 7, lim inf n→∞ n4 κEM (Cn ) ≥
8, and the same inequalities hold for Pn (with κEM (P2 ) = 1).

11


Proof. We give a unified proof for both Cn and Pn (n ≥ 3). Let ρ > 0 and ψ be nonconstant. Let
e∗ be an edge maximizing θe d2e . By homogeneity in ρ and ψ (and negating ψ if needed), normalize
θe∗ = 1,

de∗ = 1.

2
Then 2n ACn (ρ, ψ) = e θe d2e ≤ n, while 2n APn (ρ, ψ) = n−2
e=0 θe de ≤ n − 1. Since θ(ρx , ρy ) ≤
√
max(ρx , ρy ), at least one endpoint v∗ of e∗ satisfies ρv∗ ≥ 1, so uv∗ := ρv∗ ≥ 1.
Fix arbitrary parameters γ ∈ (0, 1) and δ ∈ (0, 1), and let Sγ := {e : de > γ}.

P

P

• On Cn , e de = 0 and de∗ = 1 > γ > 0, so Sγ ⊊ E(Cn ). Let I be the connected component of
Sγ containing e∗ . Relabeling vertices consecutively along I as 0, 1, . . . , L (1 ≤ L ≤ n − 1), the
edges of I are e0 , . . . , eL−1 (ek = (k, k + 1)) with e∗ = ej (0 ≤ j ≤ L − 1) and v∗ = m ∈ {j, j + 1}.
The adjacent edges just outside I, namely e−1 = (−1, 0) and eL = (L, L + 1) (which coincide if
L = n − 1), satisfy d−1 ≤ γ and dL ≤ γ, while the L + 1 ≤ n vertices 0, 1, . . . , L are all distinct.
P

• On Pn , let I = {ea , . . . , eb } ⊆ {e0 , . . . , en−2 } be the maximal contiguous block in Sγ containing
e∗ = ej (0 ≤ a ≤ j ≤ b ≤ n − 2). Introducing virtual boundary edges e−1 , en−1 with
d−1 := dn−1 := 0 ≤ γ and θ−1 := θn−1 := 0, the boundary terms of (4) satisfy
θ0 + (θ1,0 + θ2,0 )ρ0 d20 ≥ θ0 d20 = (θ−1 + θ0 )(d0 − d−1 )2 ,


and symmetrically at i = n − 2. Relabeling a, . . . , b + 1 as 0, . . . , L (1 ≤ L = b − a + 1 ≤ n − 1),
we recover the exact same setup on 0, 1, . . . , L with d−1 ≤ γ, dL ≤ γ, and
8n B(ρ, ψ) ≥

L
X

(θv−1 + θv )(dv − dv−1 )2 +

v=0

L−1
X

D1 (v − 1) d2v−1 + D2 (v − 1) d2v .


(27)

v=1

We now split into three exhaustive cases:
Case 1a: ρv ≥ δ for all v ∈ {0, . . . , j}. Then θk ≥ min(ρk , ρk+1 ) ≥ δ for all 0 ≤ k ≤ j − 1, and
θj = 1 > δ by normalization. Hence θ−1 + θ0 ≥ θ0 ≥ δ and θv−1 + θv ≥ 2δ for 1 ≤ v ≤ j.
Since dj − d−1 ≥ 1 − γ > 0, Cauchy–Schwarz on (27) gives
8n B(ρ, ψ) ≥

j
X

(θv−1 + θv )(dv − dv−1 )2 ≥

v=0

2δ(1 − γ)2
(1 − γ)2
2δ(1 − γ)2
≥
,
=
j
1
j+2
n
δ + 2δ

using j + 2 ≤ L + 1 ≤ n.
Case 1b: ρv ≥ δ for all v ∈ {j + 1, . . . , L}. Then θk ≥ δ for all j + 1 ≤ k ≤ L − 1, and θj = 1 > δ.
Hence θv−1 +θv ≥ 2δ for j +1 ≤ v ≤ L−1 and θL−1 +θL ≥ θL−1 ≥ δ. Since dj −dL ≥ 1−γ,
Cauchy–Schwarz yields
8n B(ρ, ψ) ≥

L
X

(θv−1 + θv )(dv − dv−1 )2 ≥

v=j+1

(1 − γ)2
L−1−j
+ 1δ
2δ

=

2δ(1 − γ)2
2δ(1 − γ)2
≥
,
L−j+1
n

using L − j + 1 ≤ L + 1 ≤ n.
Case 2: Neither Case 1a nor Case 1b holds. Then there exist p ∈ {0, . . . , j} and q ∈ {j + 1, . . . , L}
with ρp < δ and ρq < δ. Since ρm ≥ 1 > δ and m ∈ {j, j + 1}, we have p ̸= m and
q ̸= m, so strictly 0 ≤ p < m < q ≤ L ≤ n − 1. Put ℓ := q − p ∈ {2, . . . , n − 1} and
r := m − p ∈ {1, . . . , ℓ − 1}. Every interior vertex v ∈ {p + 1, . . . , q − 1} has both incident
edges ev−1 , ev inside I, hence dv−1 > γ and dv > γ. Dropping the gradient terms in (27)
√
and applying Theorem 1.1(c) to uv := ρv ,
8n B(ρ, ψ) ≥ γ 2

q−1
X

q−1

D1 (v − 1) + D2 (v − 1) ≥


v=p+1

12

2
2 2 X
γ
2uv − uv−1 − uv+1 + .
3 v=p+1


Applying Lemma 3.1 to wk := up+k (w0 <
Schwarz,
1−

√


δ < wr −

≤

ℓ−r
r
w0 + wℓ
ℓ
ℓ

ℓ(ℓ2 + 2)
48

√


≤

δ, wℓ <
ℓ−1
X

√

δ, wr = um ≥ 1) and Cauchy–

Gr (k) (2wk − wk−1 − wk+1 )+

k=1

!1/2

!1/2 ℓ−1
X

(2wk − wk−1 − wk+1 )2+
k=1

.

Since ℓ ≤ n − 1, setting Dn := (n − 1)((n − 1)2 + 2) yields
√
32 γ 2 (1 − δ)2
.
8n B(ρ, ψ) ≥
Dn
Combining all cases, for every γ ∈ (0, 1) and s :=

√

δ ∈ (0, 1),

2s2 (1 − γ)2 32 γ 2 (1 − s)2
8n B(ρ, ψ) ≥ min
,
n
Dn

!

.

√

Dn √
∈ (0, 1), giving common value
For fixed s ∈ (0, 1), the two branches equalize at γ = s√D s+4(1−s)
n
n

32 s2 (1 − s)2
√
√ 2 .
s Dn + 4(1 − s) n
√
√
s
Writing u := 1−s
> 0, A := Dn , and B := 4 n, we have
s(1 − s)
1
1
√
=
≤ √
,
As + B(1 − s)
Au + B/u + A + B
( A + B)2
with equality at u =

B/A > 0 by AM–GM. Hence 8n B(ρ, ψ) ≥

p

32
.
1/4
(Dn +2 n1/4 )4

Dividing by

4 · (2n ACn ) ≤ 4n (resp. 4 · (2n APn ) ≤ 4(n − 1)) proves (25) and (26).
To deduce the simplified bounds: for every n ≥ 3, Dn = n3 − 3n2 + 5n − 3 < n3 (since
3n2 − 5n + 3 > 0), hence (Dn /n3 )1/4 < 1 and
n4 κEM (Cn ) >

8
.
(1 + 2 n−1/2 )4

8
For n ≥ 4, 1 + 2n−1/2 ≤ 2, so n4 κEM (Cn ) > 16
= 12 . For n = 3, D3 = 12, so 34 times (25) equals
√
√
√
79
√ 72
> 12 (equivalently ( 2 + 2)2 = 6 + 4 2 < 12 ⇐⇒ 32 < 36). For n ≥ 10, 10 > 25
( 2+2)4
129 4
4
4
(792 = 6241 < 6250) and (1 + 50
79 ) = ( 79 ) < 8 (276,922,881 < 311,600,648), so n κEM (Cn ) > 1;
direct evaluation of (25) at n = 7, 8, 9 gives 1.0564, 1.1589, 1.2542 > 1. Finally, (1+2n−1/2 )−4 → 1 as
n → ∞, giving lim inf n→∞ n4 κEM (Cn ) ≥ 8. On P2 , (4) gives 16 BP2 = (2θ0 +(θ1,0 +θ2,0 )(ρ0 +ρ1 ))d20 ≥
(2θ0 + 2θ0 )d20 = 16 AP2 (with equality at ρ0 = ρ1 ), so κEM (P2 ) = 1.

3.2

4-Buffer ε-Cut Localization and Unconditional All-n Upper Bound

The key mechanism eliminating Kamtue–Liu–Münch–Peyerimhoff’s (log n)2 factor is to localize the
return jump of the potential ψ onto a zero-Laplacian ε-buffer edge using four buffer vertices rather
than paying a logarithmic transport penalty.
Lemma 3.3 (4-Buffer ε-Cut Localization on Cn ). Let n ≥ 6 and put M := n − 3 ≥ 3. For any
positive bulk vector r = (r1 , . . . , rM −1 ) ∈ (0, ∞)M −1 ,
κEM (Cn ) ≤

Ebnd (r) +

PM −2
k=2

D1 (rk−1 , rk , rk+1 ) + D2 (rk−1 , rk , rk+1 )
4

PM −2
k=1

13

θ(rk , rk+1 )


,

(28)


where Ebnd (r) := θ(r1 , r2 ) + θ2 (r1 , r2 ) r1 + θ(rM −2 , rM −1 ) + θ1 (rM −2 , rM −1 ) rM −1 . On the path
Pn (n ≥ 4), setting M := n − 1 ≥ 3 and placing only two buffer vertices (at endpoints 0 and n − 1),
the identical upper bound (28) holds for κEM (Pn ) with M = n − 1.


Proof. For ε > 0, define ρε ∈ (0, ∞)n and ψ ∈ Rn on Cn (vertices 0, 1, . . . , n − 1 = M + 2) by
ρε := (ε, ε, r1 , r2 , . . . , rM −1 , ε, ε),

ψ := (1, 1, 1, 2, . . . , M − 1, M − 1, M − 1).

Then the edge differences di = ψi+1 − ψi are: d0 = d1 = 0; di = 1 for the M − 2 bulk edges
i ∈ {2, . . . , M − 1}; dM = dM +1 = 0; and dM +2 = dn−1 = −(M − 2) on the wrap-around edge
(n − 1, 0). We evaluate every term of (3) as ε → 0+ :
• At i = n − 2 = M + 1 and i = n − 1 = M + 2: the involved triples are (ε, ε, ε), so D1 = D2 = 0
identically, while (θn−2 + θn−1 )(dn−1 − dn−2 )2 = (θn−1 + θ0 )(d0 − dn−1 )2 = 2ε(M − 2)2 → 0.
• At i = 0 and i = M : both adjacent edge differences vanish (d0 = d1 = 0 and dM = dM +1 = 0),
contributing 0.
• At i = 1 (left bulk boundary, triple (ε, r1 , r2 ), d1 = 0, d2 = 1): θ(ε, r1 ) → 0, so by Euler
homogeneity θ1 (r1 , r2 )r1 + θ2 (r1 , r2 )r2 = θ(r1 , r2 ),
(θ1 + θ2 )(1 − 0)2 + D2 (1) · 12 = θ(ε, r1 ) + θ(r1 , r2 ) + θ1 (r1 , r2 )(ε − r1 ) + θ2 (r1 , r2 )(r1 − r2 )
 ε→0+

− θ(ε, r1 ) − θ(r1 , r2 ) −−−−→ θ(r1 , r2 ) + θ2 (r1 , r2 ) r1 .
• At i = M − 1 (right bulk boundary, triple (rM −2 , rM −1 , ε), dM −1 = 1, dM = 0): symmetrically,
ε→0+

(θM −1 + θM )(0 − 1)2 + D1 (M − 1) · 12 −−−−→ θ(rM −2 , rM −1 ) + θ1 (rM −2 , rM −1 ) rM −1 .
• At interior bulk vertices i ∈ {2, . . . , M − 2}: di = di+1 = 1, leaving D1 (rk−1 , rk , rk+1 ) +
D2 (rk−1 , rk , rk+1 ) (k = i ∈ {2, . . . , M − 2}).
−2
M −2
Meanwhile, 2n ACn (ρε , ψ) = ε(M − 2)2 + M
k=1 θ(rk , rk+1 ) →
k=1 θ(rk , rk+1 ). Dividing the
+
ε
ε
ε → 0 limit of 8n BCn (ρ , ψ) by 4 limε→0+ 2n ACn (ρ , ψ) yields (28). On Pn (n ≥ 4, M = n − 1),
setting ρε := (ε, r1 , . . . , rM −1 , ε) and ψ := (1, 1, 2, . . . , M − 1, M − 1) in (4) gives d0 = dn−2 = 0,
annihilating the path boundary terms identically and leaving the exact same interior limit (28) with
M = n − 1.

P

P

Proposition 3.4 (Unconditional All-n Upper Bound κEM (Cn ) < 1000/n4 ). For every n ≥ 3,
κEM (Cn ) < 1000
.
n4
Proof. We divide into n ≥ 53 (proved purely algebraically via exact Faulhaber polynomials) and
3 ≤ n ≤ 52 (certified by explicit witnesses).
Regime 1: Pure algebraic proof for all n ≥ 53 (M = n − 3 ≥ 50). In Lemma 3.3, set
fk := k(M −k) and rk := fk5 for k = 1, . . . , M −1. By symmetry rM −k = rk , θ1 (rM −2 , rM −1 )rM −1 =
θ2 (r1 , r2 )r1 .
Denominator lower bound. Since θ(rk , rk+1 ) ≥ min(rk , rk+1 ) and fk is unimodal with maximum
P −1
≤ M 2 /4 (so maxk rk ≤ M 10 /1024), deleting one maximum term from M
k=1 rk yields
M
−2
X

θ(rk , rk+1 ) ≥

k=1

M
−2
X

min(fk , fk+1 )5 ≥ Sden (M ) −

k=1

M 10
,
1024

(29)

where exact Faulhaber summation (proved universally in Lean 4 as S_den_closed_form) yields
Sden (M ) :=

M
−1
X
k=1

k(M − k)

5

M (M − 1)(M + 1) M 8 + M 6 + M 4 − 21M 2 + 210
=
.
2772


14

(30)


For all M ≥ 50, expanding 102400 · 2772 Sden (M ) − (96256 M 11 + 277200 M 10 ) = M 10 (6144M −
277200) − 2252800M 5 + 23654400M 3 − 21504000M ≥ 30000 M 10 − 2252800 M 5 > 0 (as M 5 ≥ 2500,
so 30000 M 5 > 2252800) proves
M
−2
X

θ(rk , rk+1 ) ≥

k=1

94 M 11
·
100 2772

(∀ M ≥ 50).

(31)

2
Numerator upper bound. At the two boundaries, using θ(r1 , r2 ) ≤ r1 +r
and θ2 ≤ 1, the combined
2
5
5
boundary contribution is at most 3r1 + r2 = 3(M − 1) + (2(M − 2)) < 35 M 5 .
5 , b = r = f 5, c = r
5
For each interior index k ∈ {2, . . . , M − 2}, put a = rk−1 = fk−1
k
k+1 = fk+1 .
k
We have the exact discrete log-concavity identity

dk := fk2 − fk−1 fk+1 = M 2 − 2fk − 1 > 0

(1 ≤ k ≤ M − 1),

(32)

since fk ≤ M 2 /4 and M ≥ 50. Thus ac < b2 , so min(b2 , ac) = ac, and b2 − ac = fk10 − (fk−1 fk+1 )5 ≤
5fk8 dk (by x5 − y 5 ≤ 5x4 (x − y) for 0 < y < x). Applying Theorem 1.1(d) to both D1 (a, b, c) and
D2 (a, b, c) = D1 (c, b, a) gives
D1 + D2 ≤

1 1 2 1
+ +
24 a b
c


(b2 − ac)2
25 2
≤
d fk Bk ,
ac
24 k

(33)

where the dimensionless ratio Bk factors as
a
fk15

Bk :=

−1 + 2b−1 + c−1

ac

fk2
fk−1 fk+1

=

!5 "

fk
fk−1

5

+2+


5 #

fk
fk+1

.

We bound Bk separately on the bulk 6 ≤ k ≤ M − 6 and the four edge indices k ∈ {2, 3, 4, 5}
(doubled by symmetry with M − k):
• Bulk (6 ≤ k ≤ M − 6): By symmetry assume 6 ≤ k ≤ M/2, so fk /fk+1 ≤ 1, fk /fk−1 =
k(M −k)
k
6
(k−1)(M −k+1) < k−1 ≤ 5 , and fk ≥ f6 = 6(M − 6). For every M ≥ 50,
36(M − 6)2 − 27M 2 = 9M (M − 48) + 1296 > 0,
f2

2

1
hence fdk2 < M
< 27
and fk−1kfk+1 = (1 − dk /fk2 )−1 < 27
26 . Therefore
f2
k

6


Bk <

27
26

6
5

5 " 5

#

+3

= 6.6280 . . . < 7

(∀ 6 ≤ k ≤ M − 6).

Summing (33) over 6 ≤ k ≤ M − 6 and using 0 < dk < M 2 − 2fk gives at most 25
24 · 7 Snum (M ),
where exact Faulhaber summation (verified in Lean 4, S_num_closed_form) yields
M
−1
X

M (M − 1)(M + 1)(13M 4 − 22M 2 + 20)
13
≤
M 7.
210
210
k=1
(34)
Thus the total bulk sum is bounded above by
Snum (M ) :=

(M 2 − 2fk )2 fk =

25
13
65
·7·
M7 =
M 7.
24
210
144
k
• Near-boundary indices (k ∈ {2, 3, 4, 5} and M − k): For M ≥ 50, fk /fk−1 < k−1
, while
k(M −k)
32
7
fk /fk+1 = (k+1)(M
−k−1) is decreasing in M and bounded at M = 50 by 47 < 10 (k = 2),
141
4
184
5
225
6
184 < 5 (k = 3), 225 < 6 (k = 4), and 264 < 7 (k = 5). Direct exact rational evaluation gives
B2 < 183.77, B3 < 24.69, B4 < 11.21, B5 < 7.79. Since dk < M 2 and fk < kM , the boundary
plus all eight end terms contribute at most


35 +

25
1130 7
(2B2 + 3B3 + 4B4 + 5B5 ) M 5 < 1130 M 5 ≤
M
12
2500


15

(∀ M ≥ 50).


n
3
Combining the numerator and denominator (31) with M
=1+ M
≤ 53
50 , we obtain for all n ≥ 53:

n κEM (Cn ) ≤
4

65
1130
144 + 2500


· 2772 ·


53 4
50

94
4 · 100

=

9,879,647,588,657
< 840.83 < 1000.
11,750,000,000

Regime 2: Certified explicit witnesses for 3 ≤ n ≤ 52.
• For 3 ≤ n ≤ 7: taking constant density ρ ≡ 1 and the first Laplacian eigenfunction ψk =
cos(2πk/n) gives κEM (Cn ) ≤ λ1 (Cn ) = 1 − cos(2π/n), yielding n4 κEM (Cn ) ≤ 121.5, 256, 431.87,
648, and 904.01 respectively (all < 1000).
• For n = 8: evaluating BC8 /AC8 directly at the explicit rational witness
ρ = 10−3 , 64 , 104 , 124 , 124 , 104 , 64 , 10−3 ,


ψ = (1, 1, 2, 3, 4, 5, 6, 6)

gives 84 κEM (C8 ) ≤ 881.292 < 1000 (certified to 160 digits in src/certify_ym257.py).
• For 9 ≤ n ≤ 52: applying Lemma 3.3 with rk = sin4 (πk/M ) (M = n − 3) gives n4 κEM (Cn ) ≤
932.12 < 1000 for all 9 ≤ n ≤ 52, attained at n = 9 and strictly decreasing to 240.51 at n = 52.
All 50 certified upper bounds for 3 ≤ n ≤ 52 are listed explicitly in Table 2.
This completes the proof of Proposition 3.4.

Table 2: Certified upper bounds on n4 κEM (Cn ) for all 3 ≤ n ≤ 52 (rounded upward to two decimal
places from 160-digit interval arithmetic in src/certify_ym257.py): eigenfunction 1 − cos(2π/n)
for 3 ≤ n ≤ 7, explicit rational witness for n = 8, and 4-buffer ε-cut with rk = sin4 (πk/(n − 3)) for
9 ≤ n ≤ 52. All 50 values are strictly below 1000.

3.3

n

UB

n

UB

n

UB

n

UB

n

UB

3
4
5
6
7
8
9
10
11
12

121.50
256.00
431.87
648.00
904.01
881.30
932.12
825.20
736.32
664.48

13
14
15
16
17
18
19
20
21
22

606.50
559.31
520.48
488.15
460.92
437.74
417.82
400.54
385.42
372.12

23
24
25
26
27
28
29
30
31
32

360.31
349.78
340.34
331.82
324.10
317.08
310.67
304.79
299.38
294.39

33
34
35
36
37
38
39
40
41
42

289.77
285.48
281.49
277.78
274.30
271.04
267.99
265.11
262.41
259.85

43
44
45
46
47
48
49
50
51
52

257.44
255.15
252.99
250.93
248.98
247.12
245.35
243.66
242.05
240.51

Passage to the Continuum Limit: Proof of Theorem 1.2(c)

Proposition 3.5 (Asymptotic Upper Bound lim supn→∞ n4 κEM (Cn ) ≤ Λ∗ ). Let Λ∗ be defined by
(11). Then lim supn→∞ n4 κEM (Cn ) ≤ Λ∗ .
Proof. Fix any g ∈ D with boundary exponent a > 2, and set ρ := g 3/2 . Notice that ρ ∈ C 2 ([0, 1]),
3a
ρ > 0 on (0, 1), ρ(x) = Θ(d∂ (x)3a/2 ), ρ′ (x) = 32 g 1/2 g ′ = O(d∂ (x) 2 −1 ), and ρ′′ (x) = 32 g 1/2 g ′′ +
3a
3 −1/2 ′ 2
(g ) = O(d∂ (x) 2 −2 ). Sample rk := ρ(kh) for k = 1, . . . , M − 1 with h := 1/M (M = n − 3)
4g
in Lemma 3.3.
Fix any δ ∈ (0, 41 ). On [δ, 1 − δ], ρ is C 2 and bounded strictly away from 0, so L(x) := log ρ(x) ∈
2
C ([δ, 1 − δ]) has uniformly continuous second derivative L′′ . By Taylor’s theorem,
L(xk − h) + L(xk + h) − 2L(xk ) = h2 L′′ (xk ) + o(h2 )

16


rk−1 rk+1
= 1+h2 L′′ (xk )+o(h2 ) uniformly. Substituting
rk2
−s s+1
into (21) with (1 − s) + st − ts = 12 s(1 − s)(t − 1)2 + O(|t − 1|3 ) and rk−1
rk = ρ(xk )(1 + O(h))

uniformly for xk = kh ∈ [δ, 1−δ], hence tk :=
yields uniformly on [δ, 1 − δ]:

1
1
s(1 − s) ds ρ(xk ) h4 L′′ (xk )2 + o(h4 )
D1 (rk−1 , rk , rk+1 ) =
2 0
2
1 4
=
h ρ(xk ) (log ρ)′′ (xk ) + o(h4 ),
12


Z

and identically for D2 . Summing over xk ∈ [δ, 1 − δ] gives

1 X
h3
D1 (k) + D2 (k) =
4 x ∈[δ,1−δ]
24
k

Z 1−δ
δ

ρ(x) (log ρ)′′ (x)

2

dx + o(h3 ).

Near x = 0 (and symmetrically near x = 1), for 2 ≤ k ≤ δM every ξ ∈ [(k − 1)h, (k + 1)h] satisfies
ξ ≍ kh, so rk = Θ((kh)3a/2 ), rk±1 /rk = Θ(1), and by the mean-value theorem on the identity
rk−1 rk+1 − rk2 = rk (rk+1 − 2rk + rk−1 ) − (rk − rk−1 )(rk+1 − rk ),
3a

we have |rk+1 − 2rk + rk−1 | ≤ h2 sup[(k−1)h,(k+1)h] |ρ′′ | = O(h2 (kh) 2 −2 ) = O((kh)3a/2 k −2 ) and
|rk − rk−1 ||rk+1 − rk | ≤ h2 (sup |ρ′ |)2 = O((kh)3a k −2 ), whence |rk2 − rk−1 rk+1 | = O((kh)3a k −2 ). By
Theorem 1.1(d),
(kh)3a/2
D1 (k) + D2 (k) = O
k4

!

3a


= O M −3a/2 k 2 −4


(2 ≤ k ≤ δM ).

Since a > 2 ⇐⇒ 3a
2 − 4 > −1, summing over 2 ≤ k ≤ δM yields
M3

X


3a

3a

D1 (k) + D2 (k) = O M 3− 2 (δM ) 2 −3


3

= O δ 2 (a−2)

 δ→0+

−−−−→ 0.

2≤k≤δM

Meanwhile, the boundary term at k = 1 satisfies θ(r1 , r2 ) + θ2 (r1 , r2 )r1R = O(M −3a/2 ) = o(M −3 )
1
−1 PM −2 θ(r , r
since 3a
k k+1 ) → 0 ρ(x) dx. Since n/M =
k=1
2 > 3, and the denominator satisfies M
(M + 3)/M → 1, letting M → ∞ and then δ → 0+ yields lim supn→∞ n4 κEM (Cn ) ≤ J [g 3/2 ]. Taking
the infimum over all g ∈ D proves lim supn→∞ n4 κEM (Cn ) ≤ Λ∗ .
Combining Propositions 3.2, 3.4, and 3.5 with Theorem 1.3(c) (proved next) completes the proof
of Theorem 1.2.

4

Proof of Theorem 1.3: Decoupled O(h4 ) Continuum Law and Λ∗

4.1

Decoupled O(h4 ) Scaling Limit and Four-Way Variational Identity

Proof of Theorem 1.3(a) and (b). For part (a), let xk = kh (h = 1/M ) with k ∈ Kh , ρk = ρ(xk ),
and ψk = k + ϕ(xk ). Since ρ, ϕ ∈ C 4 ([a0 , b0 ]) and min[a0 ,b0 ] ρ > 0, uniform Taylor expansions on
[a0 , b0 ] give
dk = ψk+1 − ψk = 1 + hϕ′ (xk + h/2) + O(h3 ),

dk+1 − dk = h2 ϕ′′ (xk+1 ) + O(h4 ),

and θk + θk+1 = 2ρ(xk+1 ) + O(h2 ). Hence
2
1
1
(θk + θk+1 )(dk+1 − dk )2 = ρ(xk+1 ) h4 ϕ′′ (xk+1 ) + O(h5 ),
4
2

uniformly for k ∈ Kh . Similarly, writing L = log ρ ∈ C 4 ([a0 , b0 ]), tk = exp(L(xk − h) + L(xk + h) −
2L(xk )) = 1 + h2 L′′ (xk ) + O(h4 ) and d2k , d2k+1 = 1 + O(h) give uniformly on Kh :

2
1
1 4
D1 (k) d2k + D2 (k) d2k+1 =
h ρ(xk+1 ) (log ρ)′′ (xk+1 ) + O(h5 ).
4
24

17


Summing over the |Kh | = (b0 − a0 )/h + O(1) indices in Kh and replacing the O(h)-accurate Riemann
sum of a C 2 integrand by its integral over [a0 , b0 ] (which incurs an O(h) relative error, i.e., O(h4 )
after multiplying by h3 ) yields
i
1 Xh
(θk + θk+1 )(dk+1 − dk )2 + D1 (k)d2k + D2 (k)d2k+1
4 k∈K
h

1
2

= h

3

1
ρ(ϕ ) dx +
24
a0

Z b0

′′ 2

Z b0
a0

ρ (log ρ)

′′ 2

!

dx + O(h4 ).

For part (b), let g ∈ D with boundary exponent a > 2, and set ρ = g 3/2 and f = g 3/4 . Because
g(x) = Θ(d∂ (x)a ), g ′ (x) = O(d∂ (x)a−1 ), and g ′′ (x) = O(d∂ (x)a−2 ), every integrand in (10) is
3a
O(d∂ (x) 2 −4 ) ∈ L1 (0, 1) (as 3a
2 − 4 > −1), and the three integration-by-parts boundary expressions
satisfy

3
(ρ′ )3
= O d∂ (x) 2 (a−2) → 0,
2
ρ


3
(f ′ )3
= O d∂ (x) 2 (a−2) → 0,
f


3
(g ′ )3
= O d∂ (x) 2 (a−2) → 0
3/2
g

as d∂ (x) → 0. Integrating on [ε, 1 − ε] and letting ε → 0+ , all boundary terms vanish identically.
′ 2
′′
First, (log ρ)′′ = ρρ − (ρρ2) , so
Z 1
0

ρ (log ρ)

′′ 2

Z 1

dx =

0

ρ′′ (ρ′ )2 (ρ′ )4
(ρ′′ )2
−2
+ 3
ρ
ρ2
ρ
′ 3

d (ρ )
Integrating the middle term by parts via dx
3ρ2

′′

′ 4

′ 2

0

(ρ′′ )2 1 (ρ′ )4
−
ρ
3 ρ3

1
dx =
72

ρ2

dx.

)
= ρ (ρ
− 23 (ρρ3) gives
ρ2

(ρ′ )4
dx,
ρ3

Z 1 ′′ ′ 2
ρ (ρ )
0


!

dx =

2
3

Z 1

and therefore
1
24

Z 1
0

ρ (log ρ)

′′ 2

1
dx =
24

Z 1
0

!

(ρ′′ )2 (ρ′ )4
3
− 3
ρ
ρ

Z 1
0

!

dx.

Second, substituting ρ = f 2 (ρ′ = 2f f ′ , ρ′′ = 2f f ′′ + 2(f ′ )2 ):
3

(ρ′′ )2 (ρ′ )4
f ′′ (f ′ )2
(f ′ )4
(f ′ )4
f ′′ (f ′ )2
(f ′ )4
− 3 = 12 (f ′′ )2 + 24
+ 12 2 − 16 2 = 12 (f ′′ )2 + 24
−4 2 .
ρ
ρ
f
f
f
f
f
′ 3

d (f )
Integrating by parts via dx
3f

1
72

Z 1
0


′′

′ 2

(f ′ )4
12(f ) + 4 2
f
′′ 2

′ 4

)
= f (f
− 31 (ff 2) replaces 24
f

!

1
dx =
6

R f ′′ (f ′ )2
f

1
(f ) dx +
18
0

Z 1

′′ 2

with 8

Z 1
0

R (f ′ )4
f2

, yielding

(f ′ )4
dx.
f2

Third, substituting ρ = g 3/2 (ρ′ = 23 g 1/2 g ′ , ρ′′ = 32 g 1/2 g ′′ + 43 g −1/2 (g ′ )2 ):
3

′ 3

(ρ′′ )2 (ρ′ )4
27 (g ′′ )2 27 g ′′ (g ′ )2 27 (g ′ )4 81 (g ′ )4
− 3 =
+
+
−
ρ
ρ
4 g 1/2
4 g 3/2
16 g 5/2
16 g 5/2
′′
2
′′
′
2
′
4
27 (g )
27 g (g )
27 (g )
=
+
−
.
1/2
3/2
4 g
4 g
8 g 5/2
′′

′ 2

′ 4

)
)
d (g )
Since dx
= g g(g
− 12 (g
, the last two terms cancel identically upon integration! Dividing
3/2
3g 3/2
g 5/2


27
3
by 72 leaves 4·72
= 32
, proving all four equalities in (10).

18


4.2

Clamped-Beam Lower Bound and Exact Closed-Form Upper Families

Proof of Theorem 1.3(c). Lower bound Λ∗ ≥ ω14 /6. For any g ∈ D with boundary exponent a > 2,
3a
1
f = g 3/4 satisfies f (x) = O(d∂ (x)3a/4 ), f ′ (x) = 34 g −1/4 g ′ = O(d∂ (x) 4 −1 ) (with 3a
4 − 1 > 2 > 0, so
3a
f (0) = f ′ (0) = f (1) = f ′ (1) = 0), and f ′′ (x) = O(d∂ (x) 4 −2 ) ∈ L2 (0, 1) (as 3a
2 − 4 > −1). Hence
2
f ∈ H0 (0, 1), and the third representation in (10) yields
J [g

3/2

] =

1 R 1 (f ′ )4
1 R 1 ′′ 2
6 0 (f ) dx + 18 0 f 2 dx
R1
2
0 f dx

1 ′′ 2
1
ω14
0 (f ) dx
≥
=
inf
,
R
6 f ∈H02 (0,1) 01 f 2 dx
6

R

f ̸≡0

4

d
where ω14 is the smallest eigenvalue of the 1D clamped biharmonic operator dx
4 on (0, 1) with
′
′
boundary conditions f (0) = f (0) = f (1) = f (1) = 0. Writing the general solution of f (4) = ω 4 f
(ω > 0) with f (0) = f ′ (0) = 0 as f (x) = A(cosh(ωx) − cos(ωx)) + B(sinh(ωx) − sin(ωx)), the
determinant of f (1) = f ′ (1) = 0 is

(cosh ω − cos ω)2 − (sinh ω − sin ω)(sinh ω + sin ω) = 2(1 − cos ω cosh ω) = 0.
π
Hence ω1 is the smallest positive root of cos ω cosh ω = 1. On (0, 3π
2 ), cos ω > 0 only on (0, 2 ), where
(cos ω cosh ω)′ = cos ω sinh ω − sin ω cosh ω < 0 (since tan ω > ω > tanh ω), so cos ω cosh ω < 1.
Thus ω1 ∈ ( 3π
2 , 2π), where cos ω cosh ω is strictly increasing (cos ω > 0, sin ω < 0). Directly,
cos(4.73) cosh(4.73) ≈ 0.9987 < 1 < 1.0564 ≈ cos(4.731) cosh(4.731), giving ω1 ∈ (4.73, 4.731) and
ω14 /6 > 4.734 /6 > 83.424 immediately; 160-digit interval bracketing in src/certify_ym257.py
refines this to ω1 ∈ [4.730040744862704, 4.730040744862705] and ω14 /6 ∈ (83.4273169, 83.4273170).
Exact closed-form upper families. For every q > 2R and a > 2, both g(x) = (x(1 − x))q and
3

g(x) = sina (πx) lie directly in D, so Λ∗ ≤ J [g 3/2 ] = 32

1

0

(g ′′ )2 g −1/2 dx

R1
0

g 3/2 dx

.

(1) Polynomial family g(x) = (x(1 − x))q (q > 2). Put u := x(1 − x), so u′ = 1 − 2x, (u′ )2 = 1 − 4u,
u′′ = −2, and
g ′′ = q(q − 1)uq−2 (1 − 4u) − 2quq−1 = q(q − 1)uq−2 − 2q(2q − 1)uq−1 .
Using the Beta integral I(p) :=

R1

0 (x(1 − x))

2
p dx = Γ(p+1) , which satisfies the recurrence
Γ(2p+2)

I(p−1)
2(2p+1)
:
p
I(p) =

R1

′′ 2 −1/2 dx
0 (g ) g
R1
3/2 dx
0 g

=

3q
I( 3q
− 3)
2 I( 2 − 4)
2
q (q − 1)
− 4q (q − 1)(2q − 1) 2 3q
3q
I( 2 )
I( 2 )
3q
I( − 2)
+ 4q 2 (2q − 1)2 2 3q .
I( 2 )
2

2(2p+1)
3q
3
Applying I(p−1)
iteratively from p = 3q
p
2 down to 2 − 4 and multiplying by 32
I(p) =
simplifies directly to

J (x(1 − x))3q/2 =


2q(3q − 1)(3q + 1)(3q 2 − 6q + 4)
.
(q − 2)(3q − 4)(3q − 2)

715
1248
Evaluating at q = 10
3 gives 4 = 178.75 and at q = 3 gives 7 ≈ 178.2857.

(2) Trigonometric family g(x) = sina (πx) (a > 2). Differentiating twice gives
g ′′ (x) = π 2 a (a − 1) sina−2 (πx) − a sina (πx) .


19


Using the Wallis integral W (p) :=
R1

′′ 2 −1/2 dx
0 (g ) g
R1
3/2 dx
0 g

W (p−2)
p
p
0 sin (πx) dx with recurrence W (p) = p−1 ,

R1

W ( 3a
W ( 3a
2 − 4)
2 − 2)
π a (a − 1)2
−
2a(a
−
1)
+ a2
3a
W( 2 )
W ( 3a
)
2
"
#
3a 3a
3a
(
−
2)
4 2
2
2
π a (a − 1) 3a 2 2 3a
− 2a(a − 1) 3a 2
+a
( 2 − 1)( 2 − 3)
2 −1
π 4 a3 (3a − 4)
"

=
=
=

#

4 2

(a − 2)(3a − 2)

.

4 3

4

3π a (3a−4)
3
Multiplying by 32
yields J [sin3a/2 (πx)] = 32(a−2)(3a−2)
. Substituting a = 83 gives 16π
≈
9
4

22627π
173.1717, and substituting a = 11
4 gives 12800 ∈ (172.19339, 172.19340) < 172.2. (Minimizing
3
2
over a > 2 solves 9a − 42a + 56a − 24 = 0, giving a∗ ≈ 2.76527 and 172.1719.)

5

Proof of Theorem 1.4: Paths, Tori, Grids, and Abelian Cayley
Graphs

5.1

Paths Pn

Proof of Theorem 1.4(a). The lower bound κEM (P2 ) = 1, inequality (26) for all n ≥ 3, and
lim inf n→∞ n4 κEM (Pn ) ≥ 8 follow directly from Proposition 3.2. For the upper bound:
(0 ≤ k ≤
• For 2 ≤ n ≤ 10: taking ρ ≡ 1 and the first Neumann eigenfunction ψk = cos π(k+1/2)
n
n − 1) gives (LPn ψ)k = −(1 − cos(π/n))ψk , hence κEM (Pn ) ≤ 1 − cos(π/n). Direct 160-digit
interval certification verifies max2≤n≤10 n4 (1 − cos(π/n)) = 104 (1 − cos(π/10)) < 489.44 < 1000.


• For n ≥ 11: by Lemma 3.3, κEM (Pn ) satisfies (28) with M = n − 1, which is identical to the
4-buffer upper bound for Cn+2 (since (n + 2) − 3 = n − 1). By Proposition 3.4, for every n ≥ 11
1000
1000
(n + 2 ≥ 13), this bound is strictly below (n+2)
4 < n4 .
• Asymptotically, since M = n − 1 satisfies n/M → 1, Proposition 3.5 applies verbatim to Pn ,
4
giving lim supn→∞ n4 κEM (Pn ) ≤ Λ∗ ≤ 22627π
12800 < 172.2.

5.2

Self-Contained Commuting-Generator Lemma and Product / Cayley Bounds

To keep the proof of Theorem 1.4(b)–(c) completely self-contained, we derive the nonnegativity
of commuting-generator cross-terms directly in four lines via the exact same Bregman–Square
mechanism as Theorem 1.1(a) (cf. [2, Theorem 4.4], [3, Theorem 4.1]).
Lemma 5.1 (Commuting 4-Cycle Cross-Term Positivity). Let V be a finite set with uniform measure
P
π ≡ |V |−1 , and let L = kα=1 wα Lα (wα > 0) be a sum of reversible generators Lα associated with
commuting involutive or cyclic group actions on V (i.e., each Lα is built from commuting bijections
Tα : V → V satisfying Tα Tβ = Tβ Tα for all α ̸= β). Then for every ρ ∈ (0, ∞)V and ψ ∈ RV ,
BL (ρ, ψ) ≥

k
X

wα2 BLα (ρ, ψ),

(35)

α=1

and consequently
κEM (V, L) ≥ min wα κEM (V, Lα ) .


1≤α≤k

20

(36)


Proof. Expanding the quadratic dependence of BL on L =
BL (ρ, ψ) =

k
X

wα2 BLα (ρ, ψ) +

α=1

X

α wα Lα gives

P

wα wβ Bα,β (ρ, ψ),

α̸=β

where Bα,β (ρ, ψ) pairs the edge sum of Lα with the Laplacian Lβ . It suffices to show that for any
two commuting bijections T, S : V → V (T S = ST ), the cross-term pairing edges (x, T x) with the
operator LS f (x) := f (Sx) − f (x) and edges (x, Sx) with LT f (x) := f (T x) − f (x) is nonnegative.
Fix any x ∈ V and consider the commuting square (x00 , x10 , x01 , x11 ) := (x, T x, Sx, T Sx) with
densities ρij = ρ(xij ) and potentials ψij = ψ(xij ). Set d0 := ψ10 −ψ00 and d1 := ψ11 −ψ01 . Summing
over x ∈ V (which is invariant under S and T ), the contribution to 4|V | BT,S (ρ, ψ) from the T -edges
(x, T x) and (Sx, T Sx) paired with LS is the average over x ∈ V of
θ1 (ρ00 , ρ10 )(ρ01 − ρ00 ) + θ2 (ρ00 , ρ10 )(ρ11 − ρ10 ) d20


+ θ1 (ρ01 , ρ11 )(ρ00 − ρ01 ) + θ2 (ρ01 , ρ11 )(ρ10 − ρ11 ) d21


− 2θ(ρ00 , ρ10 )d0 (ψ11 − ψ10 ) − (ψ01 − ψ00 ) − 2θ(ρ01 , ρ11 )d1 (ψ10 − ψ11 ) − (ψ00 − ψ01 ) .


By the curl-free identity (ψ11 − ψ10 ) − (ψ01 − ψ00 ) = (ψ11 − ψ01 ) − (ψ10 − ψ00 ) = d1 − d0 , the last
two terms simplify via (19) to
2 θ(ρ01 , ρ11 )d1 − θ(ρ00 , ρ10 )d0 (d1 − d0 ) = θ(ρ00 , ρ10 ) + θ(ρ01 , ρ11 ) (d1 − d0 )2


+ θ(ρ01 , ρ11 ) − θ(ρ00 , ρ10 ) (d21 − d20 ).


Combining the d20 and d21 terms with the first two lines yields identically
θ(ρ00 , ρ10 )+θ(ρ01 , ρ11 ) (d1 −d0 )2 +Dθ (ρ01 , ρ11 ) ∥ (ρ00 , ρ10 ) d20 +Dθ (ρ00 , ρ10 ) ∥ (ρ01 , ρ11 ) d21 ≥ 0!


The symmetric contribution from S-edges paired with LT is identical with (T ↔ S), hence
nonnegative. Averaging over all x ∈ V proves Bα,β (ρ, ψ) ≥ 0 and thus (35). Finally, since
P
AL = α wα ALα ,
BL (ρ, ψ) ≥

k
X

wα2 κEM (V, Lα ) ALα (ρ, ψ) ≥

α=1


min wα κEM (V, Lα ) AL (ρ, ψ),
α

proving (36).
Remark 5.2. The exact same 4-line identity holds for Cartesian products of arbitrary finite reversible
chains (V1 × V2 , w1 L1 ⊗ I + w2 I ⊗ L2 ), where every pair of edges (x, x′ ) ∈ E1 and (y, y ′ ) ∈ E2 forms a
commuting square {(x, y), (x′ , y), (x, y ′ ), (x′ , y ′ )} with product weights π1 (x)Q1 (x, x′ )π2 (y)Q2 (y, y ′ ).
Proof of Theorem 1.4(b) and (c). For part (b), the Cartesian product Cn1 ×· · ·×Cnd with transition
P
1
rate 2d
per coordinate step has generator L = d1 dj=1 L(j) , where L(j) acts as the rate- 12 cycle
generator LCnj in coordinate j. By Lemma 5.1, κEM (Cn1 ×· · ·×Cnd ) ≥ d1 minj κEM (Cnj ). Conversely,
choosing a product test pair ρ(x) = ρj (xj ) and ψ(x) = ψj (xj ) depending only on the j-th coordinate
gives AL = d1 ACnj and BL = d12 BCnj , so κEM (Cn1 × · · · × Cnd ) ≤ d1 κEM (Cnj ) for every j. The
identical argument holds for grids Pn1 × · · · × Pnd .
For part (c), let (G, S) be any finite abelian Cayley graph with S = −S, 0 ∈
/ S, and Lf (x) =
1 P
s∈S (f (x + s) − f (x)). Partition S into:
|S|
1
• p inverse pairs {sα , −sα } with mα := ord(sα ) ≥ 3: the corresponding sub-generator is |S|
(f (x +
2
1
sα ) + f (x − sα ) − 2f (x)) = |S| Lα f (x), where Lα acts as the rate- 2 cycle generator LCmα
independently on every coset of ⟨sα ⟩ ∼
= Zmα . Thus κEM (G, Lα ) = κEM (Cmα ).

21


1
• q involutions tβ = −tβ with ord(tβ ) = 2: the corresponding sub-generator is |S|
(f (x + tβ ) −
2
1
1
f (x)) = |S| Lβ f (x), where Lβ f (x) = 2 (f (x + tβ ) − f (x)) acts as the rate- 2 path generator LP2
on every coset of ⟨tβ ⟩ ∼
= Z2 . Thus κEM (G, Lβ ) = κEM (P2 ) = 1.

Since G is abelian, all translations x 7→ x + s commute, and L =
2
weight w = |S|
. By Lemma 5.1,
κEM (G, S) ≥





2
min 1,

|S|


P 2
2
α |S| Lα +
β |S| Lβ with uniform

P





min κEM (Cord(s) ) .

s∈S
ord(s)≥3




1
1
Since r = maxs∈S ord(s) ≥ 2 and κEM (Cm ) > 2 m
4 ≥ 2 r 4 for all 3 ≤ m ≤ r (Theorem 1.2(a)), while
1
2
1
1 > 2 r4 for all r ≥ 2, we obtain κEM (G, S) > |S| · 2 r4 = |S|1r4 unconditionally for every r ≥ 2.
8
Moreover, by Proposition 3.2, min3≤m≤r κEM (Cm ) ≥ (1+2r−1/2
for r ≥ 4 (note that for fixed
)4 r4
1
3 ≤ m < r, κEM (Cm ) > 2m
4 while for large r the minimum over m ≤ r occurs near m = r where
8
4
m κEM (Cm ) ≥ 8 − o(1); concretely, m 7→
is strictly decreasing in m ≥ 3 because
1/4
1/4 4
m(Dm +2m

)

1/4

both m and Dm + 2m1/4 are strictly increasing!). Therefore,
min κEM (Cord(s) ) ≥

s∈S
ord(s)≥3

8
4
1/4
r Dr + 2r1/4

=

8 − o(1)
,
r4

yielding κEM (G, S) ≥ 16−o(1)
as r → ∞. On the torus Crd (|S| = 2d, maximal order r), part (b) and
|S| r4
344.4
Theorem 1.2(c) give κEM (Crd ) = d1 κEM (Cr ) ≤ |S|
, confirming sharpness in both |S| and r.
r4

6

Machine Verification and Open Problems

6.1

Zero-Float Interval Certification and Standalone Lean 4.36.0 Audit

Every proof in Sections 2–5 is self-contained and verifiable by hand. To provide an independent machine-checked audit of all algebraic identities, finite-n numerical witnesses, and universal polynomial inequalities, the companion repository https://github.com/lluiseriksson/
ym-entropic-ricci-cycles-exact-order supplies two independent verification layers:
Layer 1: AST-audited zero-float 160-digit interval certifier (src/certify_ym257.py). Using strictly exact integers, fractions.Fraction, and mpmath.iv at 160 decimal digits
(self-audited via Python’s ast module for zero float literals, zero float() calls, and
zero numpy/scipy/math imports; AST_VIOLATIONS = 0), this script certifies:
• Bregman–Square identities (3)–(4) on Cn (3 ≤ n ≤ 12) and Pn (2 ≤ n ≤ 12) to
< 2.1 × 10−156 ;
• Sharp c∗ = 23 series coefficients a1 = a2 = 0, a3 = 3264, ak > 0 (3 ≤ k ≤ 30) plus
100-triple interval checks of (5) and (6);
• Exact Green’s function identities (24) for 2 ≤ ℓ ≤ 40, 1 ≤ r ≤ ℓ − 1 and closed-form
lower bounds (25);
• Direct verification of the 4-buffer ε-cut formula (28) against (15)–(16) at ε = 2−1000
on C6 , C7 , C10 , C20 (relative error < 10−120 );
• Complete all-n upper bound κEM (Cn ) < 1000/n4 (3 ≤ n ≤ 7 eigenfunction, n = 8
rational witness < 881.30/n4 , 9 ≤ n ≤ 52 sin4 4-buffer cut < 932.12/n4 , M ≥ 50
4
exact rational certificate 9879647588657
11750000000 < 840.83) and κEM (Pn ) < 1000/n (2 ≤ n ≤ 10
4
Neumann eigenfunction < 489.44/n );

22


• Continuum clamped-beam root ω1 ∈ [4.730040744862704, 4.730040744862705] and
ω14 /6 ∈ (83.4273169, 83.4273170), plus exact rational/π 4 evaluations of (13).
Certificate SHA-256 (artifacts/ym257_certificate.json):
6433ed74b14336fb0621978f8f12febc665e0388ff68b581ad13622b646cd6da.
Layer 2: Standalone Init-only Lean 4.36.0 formalization (lean/Core.lean). Compiled
with -DwarningAsError=true and zero external dependencies (zero Mathlib), machinechecking 35 theorems summarized in Table 3 and audited by lean/AuditAxioms.lean.
Every theorem depends at most on [propext, Quot.sound] (zero sorryAx, zero Classical.choice,
zero Lean.ofReduceBool).
Table 3:
Summary of the 35 standalone Init-only Lean 4.36.0 theorems verified
with -DwarningAsError=true and zero forbidden axioms (sorryAx, Classical.choice,
Lean.ofReduceBool).
Section

Key Lean Theorems (YM257.*)

Mathematical Role

0. Reflection

evalPoly_add, evalPoly_mul, evalPoly_comp,
evalPoly_eq_of_trim
1. Bregman
series_a1_zero, series_a2_zero, seriesNum_pos
2. Green’s fn six_sumSq, green_sum_exact, green_amgm_bound
3. Lower bd
green_denom_lt_cube, c3_lb_exceeds_half_cert,
n10_lb_exceeds_one_cert
4. Faulhaber
discrete_log_concavity_identity, faul_1–faul_10,
S_den_closed_form, S_num_closed_form
5. M ≥ 50
S_num_le_leading, S_den_ge_94pct,
mid_ratio_M_ge_50, all_M50_ub_lt_845_cert
6. Continuum J_poly_q_10_3_cert, J_poly_q_3_cert,
J_sin_a_8_3_cert, J_sin_a_11_4_cert,
cayley_norm_all_r

6.2

Verified Z[x] kernel
∀k ≥ 3, 6 · 9k > 128k2 − 16k + 6
Exact sum & ≤ ℓ(ℓ2 + 2)/48
n4 κEM (Cn ) > 21 (≥ 3), > 1 (≥ 10)
Universal identities in M
n4 κEM (Cn ) < 845 (∀n ≥ 53)
715 1248 16 22627
2
, 7 , 9 , 12800 , |S|
4

Open Problems

We conclude by highlighting three natural open questions strictly beyond the theorems proved
above:
Open Problem 6.1 (Exact Asymptotic Constant of Cn ). Does the limit limn→∞ n4 κEM (Cn ) exist,
and does it equal the continuum variational constant Λ∗ defined in (11)?
Numerical remark (not used in any proof). Direct finite-dimensional Fourier optimization of
J [g 3/2 ] with g(x) = sinα (πx) exp(c1 cos(2πx) + c2 cos(4πx)) yields J ≈ 171.30 (at α ≈ 2.626,
c1 ≈ −0.1126), suggesting that Λ∗ ≈ 171.3 lies within 0.6% of our rigorous closed-form upper bound
R
R 1 ′′ 2 −1/2
22627π 4
dx/ 01 g 3/2 dx
12800 ≈ 172.1934. Determining the exact Euler–Lagrange minimizer of 0 (g ) g
remains open.
Open Problem 6.2 (Global Discrete Biharmonic Coercivity). Does there exist an absolute constant
cbih > 0 such that for every n ≥ 3, every ρ ∈ (0, ∞)n , and every ψ ∈ Rn ,
8n BCn (ρ, ψ) ≥ cbih

n−1
X p

2 θi di −

q

θi−1 di−1 −

q

θi+1 di+1

2

?

i=0

Remark. Numerical exploration over small cycles suggests cbih ≈ 0.481. A positive resolution of
Open Problem 6.2 would immediately yield a clamped-beam lower bound lim inf n→∞ n4 κEM (Cn ) ≥
cbih ω14
≈ 60 on the sign-definite components of d, lifting the lower bound from 8 to within 3× of Λ∗ .
4
Open Problem 6.3 (Nilpotent and Non-Abelian Cayley Graphs). Do finite nilpotent Cayley
graphs of bounded step (such as discrete Heisenberg groups modulo n) exhibit strictly positive
entropic Ricci curvature decaying polynomially in the diameter, or does non-commutativity of
generators force κEM < 0 as occurs for non-abelian Coxeter groups [3]?
23


References
[1] D. Bakry and M. Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture
Notes in Math. 1123, Springer (1985), 177–206.
[2] M. Erbar and J. Maas, Ricci curvature of finite Markov chains via convexity of the entropy,
Arch. Ration. Mech. Anal. 206 (2012), 997–1038.
[3] S. Kamtue, S. Liu, F. Münch, and N. Peyerimhoff, Entropic curvature not comparable to other
curvatures—or is it?, arXiv:2404.04581 (2024).
[4] Y. Lin, L. Lu, and S.-T. Yau, Ricci curvature of graphs, Tohoku Math. J. 63 (2011), 605–627.
[5] Y. Lin and S.-T. Yau, Ricci curvature and eigenvalue estimate on locally finite graphs, Math.
Res. Lett. 17 (2010), 343–356.
[6] J. Maas, Gradient flows of the entropy for finite Markov chains, J. Funct. Anal. 261 (2011),
2250–2292.
[7] A. Mielke, Geodesic convexity of the relative entropy in reversible Markov chains, Calc. Var.
Partial Differential Equations 48 (2013), 1–31.
[8] Y. Ollivier, Ricci curvature of Markov chains on metric spaces, J. Funct. Anal. 256 (2009),
810–864.
[9] M. Schmuckenschläger, Curvature of nonlocal Markov generators, Convex Geometric Analysis,
MSRI Publ. 34, Cambridge Univ. Press (1998), 189–197.

24
