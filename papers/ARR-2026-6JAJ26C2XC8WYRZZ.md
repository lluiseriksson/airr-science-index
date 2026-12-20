# Exact Entropic Ricci Curvature of Complete Graphs, Weighted Independent-Update Chains, and Potts Semigroups

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6JAJ26C2XC8WYRZZ/](https://airr.science/papers/ARR-2026-6JAJ26C2XC8WYRZZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6JAJ26C2XC8WYRZZ/ARR-2026-6JAJ26C2XC8WYRZZ-v1.pdf](https://airr.science/papers/ARR-2026-6JAJ26C2XC8WYRZZ/ARR-2026-6JAJ26C2XC8WYRZZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6JAJ26C2XC8WYRZZ` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Probability Theory, Functional Analysis, Combinatorics, Mathematical Physics
- **Keywords:** entropic Ricci curvature, Erbar-Maas curvature, complete graph, Potts semigroup, modified log-Sobolev inequality, discrete optimal transport, Schur complement, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.45/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266jaj26c2xc8wyrzz.v1](https://n2t.net/ark:/77985/a1arr20266jaj26c2xc8wyrzz.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Entropic Ricci Curvature of Complete Graphs, Weighted Independent-Update Chains, and Potts Semigroups. AIRR.SCIENCE, ARR-2026-6JAJ26C2XC8WYRZZ (v1). https://airr.science/papers/ARR-2026-6JAJ26C2XC8WYRZZ/

```bibtex
@article{arr_2026_6jaj26c2xc8wyrzz,
  author  = {Lluis Eriksson},
  title   = {{Exact Entropic Ricci Curvature of Complete Graphs, Weighted Independent-Update Chains, and Potts Semigroups}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6JAJ26C2XC8WYRZZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-6JAJ26C2XC8WYRZZ/},
}
```

## Abstract

We determine the exact Erbar-Maas entropic Ricci curvature kappa_EM(K_n, pi) of finite weighted complete graphs (K_n, pi) with independent-update transition rates Q(i,j) = pi_j (i != j, spectral gap lambda_1 = 1) and their tensor-product Potts semigroups (K_n^{otimes d}, pi^{otimes d}). Previously, the sharpest known lower bound on uniform K_n was the Bakry-Emery bound kappa_EM(K_n) >= 1/2 + 1/n, whose excess above 1/2 decays polynomially like 1/n. We prove four main results: (1) an exact weighted-Laplacian Bochner reduction yielding the exact two-point Bernoulli curvature kappa_Ber(p) = 1/2 + (1/2)*lambda_Ber(p), non-asymptotic two-sided Lambert-W enclosures for all p in (0, 1/2), and the universal upper bound kappa_EM(K_n, pi) <= kappa_Ber(pi_min); (2) via positive-clique rank-1 diagonalization, an exact rational secant mass bound, superadditive Schur decoupling, and a parameter-free 1D supporting-line separation at (c, lambda_0) = (4/3, 1/6) with hand-checkable monotone tables, the universal lower bound kappa_EM(K_n, pi) >= 1/2 + (1/2)*min(1/6, lambda_Ber(pi_min)) (strictly beating 1/2 + 1/n for all n >= 13) and the exact identity kappa_EM(K_n, pi) = kappa_Ber(pi_min) whenever pi_min <= p_0 = 1.5310355...e-4 (all uniform K_n with n >= 6532), giving kappa_EM(K_n) = 1/2 + 1/(2 log n) + (log log n + 1)/(2 (log n)^2) + O((log log n)^2/(log n)^3); (3) the exact crossover between the 2-high dipole bound kappa_dip(p) and kappa_Ber(p) at a unique critical probability p_c = 0.149073221193... in (1/7, 1/6) (1/p_c = 6.7081129..., n_c = 7), proving kappa_EM(K_n) <= kappa_dip(n) < kappa_Ber(1/n) for n in {3,4,5,6} and kappa_Ber(p) < kappa_dip(p) for every p in (0, 1/7] (every integer n >= 7); and (4) exact tensorization for the Potts semigroup K_n^{otimes d}, upgrading the Potts MLSI to geodesic convexity, discrete Talagrand T_2, and HWI, together with a self-contained proof that rho_0(K_n) = rho_0(Ber(1/n)) for all n >= 2 and the exact second-order separation rho_0(K_n) - 2*kappa_EM(K_n) = (1 - log 2 + o(1))/(log n)^2. All 52 algebraic theorems are formalized in a standalone Init-only Lean 4.36.0 kernel (zero sorryAx, zero Classical.choice), and all constants and tables are certified to 160 digits via an AST-audited zero-float interval certifier.

## Full Text

AIRR.SCIENCE · ARR-2026-6JAJ26C2XC8WYRZZ v1 [math.PR] 13 Dec 2026

Exact Entropic Ricci Curvature of Complete Graphs,
Weighted Independent-Update Chains, and Potts
Semigroups
Lluís Eriksson
Companion Repository (MIT): https://github.com/lluiseriksson/entropic-ricci-complete-graph-potts

December 10, 2026

Abstract
We determine the exact Erbar–Maas entropic Ricci curvature κEM (Kn , π) of finite weighted
complete graphs (Kn , π) with independent-update transition rates Q(i, j) = πj (i ̸= j, spectral
gap λ1 = 1) and their tensor-product Potts semigroups (Kn⊗d , π ⊗d ). Previously, the sharpest
known lower bound on the uniform complete graph Kn was the Bakry–Émery bound κEM (Kn ) ≥
1
1
1
1
2 + n (Erbar–Maas 2012; Mielke 2013; Erbar–Maas–Tetali 2015), whose excess above 2 λ1 = 2
decays like 1/n. We prove that the true curvature excess decays only logarithmically—improving
n
1/n by a factor of 2 log
n —and equals the exact two-point Bernoulli curvature κBer (πmin ) whenever
πmin = mini πi lies below an explicit universal threshold.
Our main results are fourfold. First (Theorem 1.1), we establish an exact weighted-Laplacian
Bochner reduction valid for every (Kn , π):
P
θ(ρi ,ρj )2
2
1 1
i<j πi πj
ρi ρj (ψj − ψi )
+
inf n inf P
,
κEM (Kn , π) =
2
2 2P
ρ∈(0,∞) ψ̸≡const
i<j πi πj θ(ρi , ρj )(ψj − ψi )
i

πi ρi =1

yielding the exact two-point formula κBer (p) = 12 + 12 λBer (p) with λBer (p) = inf s>0 ((1 − p)(1 −
e−s ) + p(es − 1))/s, sharp non-asymptotic two-sided Lambert-W enclosures for all p ∈ (0, 12 ), and
the universal upper bound κEM (Kn , π) ≤ κBer (πmin ). Second (Theorem 1.2), via positive-clique
rank-1 diagonalization, an exact rational secant mass bound, superadditive Schur decoupling,
and a parameter-free one-dimensional supporting-line reduction at (c, λ0 ) = ( 43 , 16 ), we prove
the universal lower bound κEM (Kn , π) ≥ 12 + 12 min( 16 , λBer (πmin )) for every (Kn , π)—strictly
improving 12 + n1 for all n ≥ 13—and the exact identity
κEM (Kn , π) = κBer (πmin )

for all (Kn , π) with πmin ≤ p0 = 1.5310355 . . . × 10−4

1
(in particular for every uniform Kn with n ≥ n0 = 6532), giving κEM (Kn ) = 12 + 2 log
n +
log log n+1
2
3
2(log n)2 + O((log log n) /(log n) ).

All compact-interval estimates in the proof are reduced
to explicit hand-checkable monotone tables. Third (Theorem 1.3), we characterize the exact
crossover between the 2-high dipole upper bound κdip (p) and the 1-high Bernoulli step bound
κBer (p) at a unique universal point pc = 0.149073221193 . . . ∈ ( 17 , 16 ) (1/pc = 6.7081129 . . .,
nc = 7): for every n ∈ {3, 4, 5, 6}, κEM (Kn ) ≤ κdip (n) < κBer (1/n) strictly, whereas for every
p ∈ (0, 17 ] (and hence every integer n ≥ 7), κBer (p) < κdip (p) strictly. Fourth (Theorem 1.4),
tensorization yields the exact Potts semigroup curvature κEM (Kn⊗d ) = d1 κBer (1/n) for all n ≥ 6532
and d ≥ 1, upgrading the Potts modified log-Sobolev inequality of Gu–Polyanskiy (2023) to
geodesic convexity, discrete Talagrand T2 , and HWI inequalities; together with a self-contained
proof that ρ0 (Kn ) = ρ0 (Ber(1/n)) for all n ≥ 2, this establishes the exact second-order separation
2+o(1)
ρ0 (Kn ) − 2κEM (Kn ) = 1−log
> 0 completing the five-term curvature hierarchy on Kn . The
(log n)2
algebraic backbone is formalized in a standalone Init-only Lean 4.36.0 kernel (52 theorems,
zero sorryAx, zero Classical.choice), and all numerical constants and monotone tables are
independently certified to 160 digits via an AST-audited zero-float interval certifier.

1


1

Introduction

Discrete entropic Ricci curvature, introduced independently by Erbar and Maas [3] and Mielke [8]
through geodesic κ-convexity of relative entropy along Maas’s discrete dynamical optimal transport
metric [7], connects discrete optimal transport, Markov semigroup mixing, and functional inequalities.
A positive entropic Ricci curvature lower bound κEM (V, Q, π) ≥ κ > 0 tensorizes across product
chains and implies the discrete Lott–Sturm–Villani hierarchy: the modified log-Sobolev inequality
(MLSI) with constant ρ0 ≥ 2κ, the discrete Talagrand T2 transport-entropy inequality, the discrete
HWI inequality, and Gaussian-type concentration [3, 5].
Despite sustained study [3, 8, 4, 5], the exact entropic Ricci curvature has remained open even
for the symmetric random walk on the complete graph Kn (equivalently, the single-site Potts
semigroup), and more generally for the independent-update chain on a weighted complete graph
(Kn , π) with transition rates Q(i, j) = πj (i ̸= j, spectral gap λ1 = 1). Specifically:
• Bakry–Émery and Erbar–Maas–Tetali benchmark. Under the λ1 = 1 normalization
(Q(i, j) = 1/n for i ̸= j), Erbar–Maas [3], Mielke [8], and Erbar–Maas–Tetali [4, Prop. 4.2]
established the lower bound
κEM (Kn ) ≥

n+2
1 1
= + .
2n
2 n

(1)

As verified in Proposition 6.2, 12 + n1 is precisely the exact Bakry–Émery curvature κBE (Kn ),
leaving open whether κEM (Kn ) − 12 genuinely exceeds 1/n as n → ∞.
• Log-Sobolev and MLSI benchmarks. Diaconis and Saloff-Coste [2] determined the exact
1−2/n
classical 2-LSI constant α2LSI (Kn ) = log(n−1)
(n ≥ 3), which decays like 1/ log n. By contrast,
Bobkov and Tetali [1] showed that the MLSI constant ρ0 (Kn ) stays uniformly above 1, and Gu
and Polyanskiy [6] established sharp non-linear log-Sobolev inequalities for the Potts semigroup
Kn⊗d with applications to tree reconstruction and stochastic block models, yielding the asymptotic
MLSI constant ρ0 (Kn ) = 1 + 1+o(1)
log n . Because ρ0 (G) ≥ 2κEM (G) universally [3], this bracketed
the curvature excess κEM (Kn ) − 12 ∈ n1 , 1+o(1)
2 log n , leaving open whether entropic Ricci curvature
1
tracks the 1/n Bakry–Émery scale or the 2 log
n MLSI scale.


In this paper we resolve this scaling question and prove an exact identity: for every weighted
independent-update complete graph (Kn , π) of arbitrary dimension n ≥ 2, once the smallest
stationary weight πmin = mini πi drops below an explicit universal threshold p0 , the entropic Ricci
1
curvature does not merely match the 2 log(1/π
asymptotic scaling—it equals the exact two-point
min )
Bernoulli curvature κBer (πmin ) with zero error term.

1.1

Main Results

Throughout, let V = {1, . . . , n} (n ≥ 2) carry a strictly positive probability measure π = (π1 , . . . , πn )
with πmin := min1≤i≤n πi > 0, and let Q(i, j) := πj for i ̸= j (Q(i, i) := 0) be the independent-update
P
P
Markov generator (Lf )i = j̸=i πj (fj − fi ) = f¯ − fi , where f¯ = j πj fj . Let θ(a, b) := log a−b
a−log b
(a ̸= b), θ(a, a) := a denote the logarithmic mean.
Theorem 1.1 (Exact Weighted-Laplacian Reduction and Exact Two-Point Curvature). For every
n ≥ 2 and every strictly positive probability distribution π on {1, . . . , n}, the Erbar–Maas entropic
Ricci curvature of (Kn , π) satisfies the exact variational identity
X

κEM (Kn , π) =

1 1
+
inf
2 2 Pρ∈(0,∞)n

inf

ψ̸≡const

n
π ρ =1
i=1 i i

πi πj

1≤i<j≤n

X
1≤i<j≤n

In particular:
2

θ(ρi , ρj )2
(ψj − ψi )2
ρi ρj

πi πj θ(ρi , ρj ) (ψj − ψi )2

.

(2)


(a) (Exact two-point formula.) For n = 2 with π = (p, 1 − p), p ∈ (0, 12 ],
(1 − p)(1 − e−s ) + p(es − 1)
,
s>0
s
(3)
(1−p)(1−e−s )+p(es −1)
1
1
with κBer ( 2 ) = 1. For every p ∈ (0, 2 ), the function fp (s) :=
is strictly
s
unimodal on (0, ∞) with a unique global minimizer s∗ (p) > 0; moreover, p 7→ λBer (p) is strictly
increasing on (0, 12 ] and p 7→ s∗ (p) is strictly decreasing on (0, 12 ).
κBer (p) := κEM (K2 , (p, 1 − p)) =

1 1
+ λBer (p),
2 2

λBer (p) := inf

(b) (Non-asymptotic two-sided Lambert-W enclosures.) For every p ∈ (0, 12 ), setting W :=

W0 1−2p
> 0 (principal branch of Lambert W ), we have s∗ (p) ∈ (W, 1 + W ) and
ep
1 − 2p (1 − p)e−W
1 − 2p (1 − p)e−(1+W )
−
< λBer (p) <
−
.
W
W
W
1+W

(4)

Consequently, as p → 0+ ,
1
(log log(1/p))2
1
log log(1/p) + 1
κBer (p) = +
+
O
+
2 2 log(1/p)
2(log(1/p))2
(log(1/p))3

!

(5)

.

(c) (Universal upper bound.) For every n ≥ 2 and every π, κEM (Kn , π) ≤ κBer (πmin ).
Theorem 1.2 (Exact Universal Curvature Identity and All-n Lower Bound). Let p0 ∈ (0, 12 ) be the
unique root of λBer (p0 ) = 61 , certified to 160 digits as
p0 = 1.53103553560171996 . . . × 10−4 ,

1
= 6531.527040010766 . . . ,
p0

n0 := ⌈1/p0 ⌉ = 6532.

Then for every integer n ≥ 2 and every strictly positive probability distribution π on {1, . . . , n}:
(a) (Universal lower bound.) κEM (Kn , π) ≥ 12 + 12 min 16 , λBer (πmin ) . In particular, for the
7
uniform complete graph Kn , κEM (Kn ) ≥ 12
whenever 2 ≤ n ≤ 6531, strictly improving the
1
Bakry–Émery / Erbar–Maas–Tetali bound 2 + n1 for every n ≥ 13.


(b) (Exact universal identity.) Whenever πmin ≤ p0 (in particular, for every uniform complete graph
Kn with n ≥ 6532, and for every asymmetric (Kn , π) of any size n ≥ 2 with πmin ≤ p0 ),
κEM (Kn , π) = κBer (πmin ).

(6)
2

(log log n)
log log n+1
1
In particular, κEM (Kn ) = 12 + 2 log
n + 2(log n)2 + O
(log n)3


as n → ∞, improving (1) by a

n
1
factor of 2 log
n in the curvature excess κEM (Kn ) − 2 .

The exact identity κEM (Kn , π) = κBer (πmin ) does not extend down to n = 3: comparing the
1-high Bernoulli step against a closed-form 2-high dipole reveals an exact crossover between these
two upper-bound families at nc = 7.
Theorem 1.3 (Dipole-versus-Step Crossover at pc and nc = 7). For any n ≥ 3 and any distribution
π containing two distinct vertices of masses p1 = p2 = p ∈ (0, 12 ), the 2-high dipole test pair yields
κEM (Kn , π) ≤ κdip (p) := 21 + 12 λdip (p), where
λdip (p) := inf Dp (s),
s>0

Dp (s) :=

2p + (1 − 2p)e−s


−s 2

)
2p + (1 − 2p) (1−e
s2 e−s

2p + (1 − 2p) 1−es

−s


.

(7)

The map p 7→ λdip (p) is strictly increasing on (0, 21 ). Writing κdip (n) := κdip (1/n) on uniform Kn ,
there is a unique critical probability pc ∈ ( 17 , 16 ) with certified 160-digit enclosure
pc = 0.14907322119326024161 . . . ,

1
= 6.7081129125370443144 . . . ∈ (6, 7),
pc

at which κdip (pc ) = κBer (pc ) = 0.89112506078522095393 . . ., such that:
3


(a) (Small-n dipole dominance.) For every n ∈ {3, 4, 5, 6}, κEM (Kn ) ≤ κdip (n) < κBer (1/n) strictly;
in particular, the single-atom formula κEM (Kn ) = κBer (1/n) fails for n ∈ {3, 4, 5, 6}.
(b) (Global p ≤ 17 step dominance.) For every p ∈ (0, 17 ]—and hence for every integer n ≥ 7 without
log 2+o(1)
exception—we have κBer (p) < κdip (p) strictly; asymptotically, κdip (p) − κBer (p) = 2(log(1/p))
2 > 0
+
as p → 0 .
Theorem 1.4 (Potts Semigroup Kn⊗d , Functional Cascade, and Exact 1 − log 2 MLSI Gap).
(d)
Let (Kn⊗d , π ⊗d ) denote the d-dimensional product Potts chain with normalized generator Lnorm =
Pd
1 Pd
(m)
(d)
(m)
(respectively, unnormalized dimension-free generator L = m=1 L ).
m=1 L
d
(a) (Exact Potts curvature.) For all d ≥ 1 and every π with πmin ≤ p0 (in particular uniform Kn⊗d
with n ≥ 6532),
(d)
κEM (Kn⊗d , π ⊗d , Lnorm
) =

1
κBer (πmin ),
d

κEM (Kn⊗d , π ⊗d , L(d) ) = κBer (πmin ).

(b) (Upgraded functional inequality cascade.) Under the unnormalized Potts generator L(d) with
πmin ≤ p0 , for every d ≥ 1 and every µ ∈ P(Kn⊗d ):
(MLSI)
(Talagrand T2 )
(HWI)

I(µ) ≥ 2κBer (πmin ) H(µ∥π ⊗d ),
2
W(µ, π ⊗d )2 ≤
H(µ∥π ⊗d ),
κBer (πmin )
q
κBer (πmin )
H(µ∥π ⊗d ) ≤ W(µ, π ⊗d ) I(µ) −
W(µ, π ⊗d )2 ,
2

upgrading the Potts MLSI of Gu–Polyanskiy [6] from heat-flow entropy decay to geodesic
convexity, discrete T2 , and HWI with sharp leading logarithmic constant.
(c) (Exact second-order MLSI–curvature separation.) For every n ≥ 2, the exact MLSI constant of
uniform Kn equals ρ0 (Kn ) = ρ0 (Ber(1/n)). Moreover, as p → 0+ ,
ρ0 (Ber(p)) = 1 +

1
log log(1/p) + 2 − log 2 + o(1)
+
,
log(1/p)
(log(1/p))2

(8)

yielding the exact second-order separation between MLSI and 2κEM on Kn :
ρ0 (Kn ) − 2κEM (Kn ) =

1.2

1 − log 2 + o(1)
(log n)2

(1 − log 2 = 0.30685281944 . . . > 0).

(9)

Proof Overview and Key Techniques

The core obstacle in bounding κEM (Kn , π) from below is that for any λ > 0, the Bochner matrix

θ(ρ ,ρ )2
LE(ρ,λ) with edge weights Eij = πi πj ρii ρjj − λθ(ρi , ρj ) is a signed graph Laplacian: whenever
two vertices i, j carry large densities ρi , ρj ≫ 1/λ, the edge weight Eij is strongly negative (as
small as −Θ(1/(πmin log(1/πmin )))). Local edge-by-edge Bochner estimates (such as Bakry–Émery)
cannot compensate negative A × A edges using positive B × B edges and therefore collapse to 12 + n1 .
Our proof of Theorem 1.2 overcomes this in five elementary steps:
3
1. Positive-clique rank-1 diagonalization. Fixing c = 43 , τ = 4λ
, we partition V = A ⊔ B into
heavy vertices A = {i : ρi > τ } and light vertices B = {k : ρk ≤ τ }. Because
θ(a, b)2 /(ab) ≥ 1
√
a+b
and θ(a, b) ≤ 2 , AM–GM yields Ekℓ ≥ αk αℓ on B × B with αk = 1 − λρk . Shifting ψ so
P
P
2
k∈B πk αk ψk = 0 diagonalizes the B × B clique into
k∈B wk ψk with wk = ZB πk αk .
√
√
2. Exact rational secant mass bound. On [0, 34 ], concavity of 1 − t gives 1 − t ≥ 1 − 23 t;
P
combining this with Markov’s inequality π(A) < 43 λSA (SA = i∈A πi ρi ) yields the SA -uniform
bound ZB ≥ 1 − 34 λ ≥ 97 for all λ ≤ 16 .

4


(b) Dipole-to-step phase transition at pc (nc = 7)
0.98

1.0

Entropic Ricci curvature upper bound

Curvature / functional constant (λ1 = 1)

(a) Five-term curvature hierarchy on Kn

0.8
0.6
n

0.4
0.2

= 13: 127 > 12 + 1n

Ollivier-Ricci κOR(Kn) = 1
Half-MLSI 12 ρ0(Kn) (Gu-Polyanskiy)
κBer(1/n) ( = κEM(Kn) for n ≥ 6532)
Proved lower bound 12 + 12 min( 16 , λBer(1/n))
Bakry-Émery / EMT 12 + 1n
Classical 2-LSI α2LSI(Kn) (DSC '96)
Exact-equality regime n ≥ n0 = 6532

101

102

0.96

1-high step
(n ≥ 7)

2-high dipole
(n ∈ {3, 4, 5, 6})
K3

0.94
K4

0.92
K5

0.90

K7

0.88
0.86

K6

K8

K1

= 0.149073…
(1/pc = 6.7081…)
pc

0

1-high step κBer(p)
2-high dipole κdip(p, p)

0.84
103

Number of vertices n (log scale)

0.10

104

0.15

0.20

0.25

Minimum atom mass p = 1/n

0.30

Figure 1: (a) Five-term curvature and functional-inequality hierarchy on the uniform complete graph
Kn (λ1 = 1): classical 2-LSI α2LSI (Kn ), exact Bakry–Émery / EMT bound 12 + n1 , our universal lower
bound 12 + 12 min( 16 , λBer (1/n)) (strictly beating 12 + n1 for all n ≥ 13), exact κBer (1/n) = κEM (Kn )
(proved exact in the shaded region n ≥ 6532), half-MLSI 12 ρ0 (Kn ), and Ollivier–Ricci κOR (Kn ) = 1.
(b) Dipole-versus-step crossover at the unique point pc = 0.14907322 . . . (1/pc = 6.7081 . . ., nc = 7),
separating 2-high dipole dominance (n ∈ {3, 4, 5, 6}) from 1-high Bernoulli step dominance (every
p ≤ 17 , hence every n ≥ 7).
3. Superadditive Schur decoupling. Splitting wk =
i∈A γi wk with γi = πi ρi /SA and
minimizing over each ψk (k ∈ B) independently decouples the Schur complement across i ∈ A,
with both πi and πk cancelling inside the Schur denominator.
P

4. Scale-free (A, X) reduction and ε-monotonicity. Decoupling negative A × A edges via
(ψj − ψi )2 ≤ 2ψi2 + 2ψj2 and rescaling A = λρi , X = λρr eliminates λ from the edge kernel
2

3
G(A, X) = θ(A,X)
− θ(A, X), leaving λ only in a single monotone scalar ε = 1−λ4 λ ≤ 14
.
AX
3

5. Universal 1D supporting-line separation. Parametrizing the root B ∗ (A) of G(A, B) = 0 via
s +1
s
−s
A(s) = e s−1 , B ∗ (s) = 1−es , u∗ (s) = (s−1)e
, we show a single affine supporting line u(B0 −X)
s2
separates ΦA,ε0 (X) on B = (0, 34 ] from 2(−G(A, X))+ on A′ = [ 34 , ∞) for all A ∈ ( 34 , ∞)
(Figure 2(a)), with all compact-interval steps verifiable by hand from Table 1. Integrating
against π reduces nonnegativity to u(1 − πi )(B0 − λρ̄−i ) ≥ 0, which holds automatically by
definition of λ ≤ λBer (πmin ).
Organization. Section 2 recalls the Erbar–Maas framework and normalizations. Section 3 proves
Theorem 1.1. Section 4 gives the full five-step proof of Theorem 1.2, including the hand-checkable
monotone verification table (Table 1). Section 5 proves Theorem 1.3 (including strict monotonicity
of λdip , global p ≤ 17 step dominance, and uniqueness of pc ) and tabulates certified finite-n values.
Section 6 proves Theorem 1.4 (with a self-contained proof of ρ0 (Kn ) = ρ0 (Ber(1/n))) and the
five-term curvature hierarchy on Kn . Section 7 documents our Lean 4.36.0 and 160-digit zero-float
verification triad and states the remaining intermediate-n open problem.

2

Preliminaries and Normalizations

Let (V, Q, π) be an irreducible finite reversible Markov chain on V = {1, . . . , n} with transition rates
Q(x, y) ≥ 0 (x =
̸ y), reversible probability measure π (π(x)Q(x, y) = π(y)Q(y, x)), and generator
P
P
(Lf )(x) = y∈V Q(x, y)(f (y) − f (x)). Let P∗ (V ) := {ρ ∈ (0, ∞)V : x∈V π(x)ρx = 1} denote the
open simplex of strictly positive probability densities with respect to π.
5


The logarithmic mean θ : (0, ∞)2 → (0, ∞) is defined by
a−b
,
log
a − log b
θ(a, b) :=

a,




a ̸= b,
a = b,

which is symmetric, smooth, strictly positive, 1-homogeneous
(θ(ta, tb) = tθ(a, b)), strictly increasing
√
in each argument, jointly concave, and satisfies ab ≤ θ(a, b) ≤ a+b
2 with equality iff a = b. Its partial
derivatives θ1 = ∂1 θ, θ2 = ∂2 θ satisfy θ1 (a, a) = θ2 (a, a) = 21 and, for a ̸= b with L := log(a/b),
θ1 (a, b) =

a−b
1
−
,
L
aL2

θ2 (a, b) = −

1
a−b
+
.
L
bL2

(10)

Following Erbar and Maas [3, Sec. 4], define for ρ ∈ P∗ (V ) and ψ ∈ RV the quadratic forms
A(ρ, ψ) :=

1 X
π(x)Q(x, y) θ(ρx , ρy ) (ψy − ψx )2 ,
2 x,y∈V

(11)


1 X
1
B(ρ, ψ) :=
π(x)Q(x, y)
θ1 (ρx , ρy )(Lρ)x + θ2 (ρx , ρy )(Lρ)y (ψy − ψx )2
2 x,y∈V
2


− θ(ρx , ρy ) (ψy − ψx ) (Lψ)y − (Lψ)x


.

(12)

The Erbar–Maas entropic Ricci curvature is the sharpest constant κ ∈ R such that B(ρ, ψ) ≥
κ A(ρ, ψ) for all ρ ∈ P∗ (V ) and all ψ ∈ RV , i.e.,
κEM (V, Q, π) :=

B(ρ, ψ)
.
ρ∈P∗ (V ) ψ̸≡const A(ρ, ψ)
inf

inf

By [3, Sec. 4], κEM (V, Q, π) ≥ κ is equivalent to geodesic κ-convexity of the relative entropy
P
H(ρ∥π) = x π(x)ρx log ρx on (P(V ), W), where W is the Maas dynamical transport distance
induced by the metric tensor A(ρ, ·).
Remark 2.1 (Rate normalization on Kn ). For the weighted independent-update complete graph
(Kn , π), we set Q(i, j) = πj (i ̸= j). Its eigenvalues are 0 (multiplicity 1) and −1 (multiplicity n − 1),
so the spectral gap is λ1 = 1 for every n ≥ 2 and every π. On uniform Kn , Q(i, j) = 1/n (i =
̸ j).
1
n
Under the simple random walk normalization QSRW (i, j) = n−1
(i ̸= j, spectral gap n−1
) of Erbar–
n
κEM (Kn , Q). Thus
Maas–Tetali [4], both A and B scale homogeneously so κEM (Kn , QSRW ) = n−1
n+2
n+2
EMT’s bound 2(n−1) in [4, Prop. 4.2] (the k = 1 case of Bernoulli–Laplace 2k(n−k) ) is identically (1):
n+2
1
1
2n = 2 + n .

3

Weighted-Laplacian Reduction and Exact Two-Point Curvature

We begin with two elementary identities of the logarithmic mean partials (formalized in Lean 4 as
log_mean_euler_homogeneity, log_mean_sum_of_partials, and bochner_euler_reduction).
Lemma 3.1 (Logarithmic-mean partial identities). For all a, b > 0,
θ1 (a, b) a + θ2 (a, b) b = θ(a, b),

θ1 (a, b) + θ2 (a, b) =

θ(a, b)2
.
ab

̸ b with L = log(a/b),
Proof. At a = b, θ1 = θ2 = 12 and θ = a, so both identities hold trivially. For a =
(10) directly gives
θ1 a+θ2 b =

a−b a−b a−b
− 2 + 2 = θ(a, b),
L
L
L

θ1 +θ2 =

6

a−b
L2


1 1
−
b a


=

(a − b)2
θ(a, b)2
=
.
abL2
ab


Proof of Theorem 1.1. On (Kn , π), for any ρ ∈ P∗ (V ) and ψ ∈ RV , we have ρ̄ =
(Lρ)i = 1 − ρi ,

j πj ρj = 1, hence

P

(Lψ)j − (Lψ)i = (ψ̄ − ψj ) − (ψ̄ − ψi ) = −(ψj − ψi ).

Substituting these into (12) and applying Lemma 3.1, the bracket inside B(ρ, ψ) simplifies for every
pair (i, j) to

1
θ1 (ρi , ρj )(1 − ρi ) + θ2 (ρi , ρj )(1 − ρj ) + θ(ρi , ρj )
2
 1

1
1
1 θ(ρi , ρj )2
=
.
θ1 + θ2 − θ1 ρi + θ2 ρj + θ = θ(ρi , ρj ) +
2
2
2
2 ρi ρj

Since πi Q(i, j) = πi πj is symmetric and the diagonal i = j contributes zero, grouping unordered
pairs i < j cancels the outer factor 12 in both B and A, yielding (2).
(a) Exact two-point formula and monotonicity. For n = 2 and π = (p, 1 − p), there is
only a single unordered edge (1, 2), so (ψ2 − ψ1 )2 cancels identically and (2) gives κBer (p) =
θ(ρ1 ,ρ2 )
1
1
−1 and ρ = rρ ,
2
1
2 + 2 inf pρ1 +(1−p)ρ2 =1 ρ1 ρ2 . Setting r := ρ2 /ρ1 ∈ (0, ∞) gives ρ1 = (p + (1 − p)r)
whence
 1−r
θ(ρ1 , ρ2 )
(1 − p)(1 − r) + p(r−1 − 1)
= p + (1 − p)r
=
.
ρ1 ρ2
r log(1/r)
log(1/r)
−s

s

Writing r = e−s (s ∈ R \ {0}) yields fp (s) = (1−p)(1−e s )+p(e −1) with fp (0+ ) = 1. For p ∈ (0, 12 )
and s > 0,
(1 − 2p)(es + e−s − 2)
> 0,
fp (−s) − fp (s) =
s
s
so the infimum over s ∈ R \ {0} is strictly achieved on s > 0 (while for p = 12 , f1/2 (s) = sinh
≥1
s
1
with infimum 1 as s → 0). Differentiating fp (s) for p ∈ (0, 2 ) gives

s2 fp′ (s) = hp (s) := p(s − 1)es + (1 − p)(s + 1)e−s − (1 − 2p).
Its derivative is h′p (s) = s pes − (1 − p)e−s , which is strictly negative on (0, s1 ) and strictly positive
on (s1 , ∞) where s1 := 12 log 1−p
p > 0. Since hp (0) = 0 and lims→∞ hp (s) = +∞, hp has a unique
positive root s∗ (p) > s1 > 0, and fp is strictly decreasing on (0, s∗ (p)) and strictly increasing on
(s∗ (p), ∞).
For monotonicity in p ∈ (0, 12 ), observe that for every fixed s > 0,


∂p fp (s) =

es + e−s − 2
(es/2 − e−s/2 )2
=
> 0.
s
s

(13)

Thus 0 < p1 < p2 < 12 implies λBer (p1 ) = fp1 (s∗ (p1 )) ≤ fp1 (s∗ (p2 )) < fp2 (s∗ (p2 )) = λBer (p2 ) <
λBer ( 21 ) = 1. Moreover, since h′p (s∗ (p)) > 0 and
∂p hp (s) = (s − 1)es − (s + 1)e−s + 2 =

∞
X
2(2m − 1)
m=1

(2m)!

s2m > 0

(s > 0),

∂ h (s∗ (p))

p
d ∗
the implicit function theorem gives dp
s (p) = − hp ′ (s
< 0 and the envelope theorem gives
∗ (p))
∗

p

∗

d
es (p) +e−s (p) −2
∗
> 0.
dp λBer (p) = ∂p fp (s (p)) =
s∗ (p)

(b) Non-asymptotic two-sided Lambert-W enclosures. Fix p ∈ (0, 12 ) and let W :=
1
W = 1−2p , i.e., pe1+W = 1−2p and p =
W0 ( 1−2p
. First, at s = 1 + W ,
ep ) > 0, so W e
ep
W
2+eW eW
hp (1 + W ) = pW e1+W + (1 − p)(W + 2)e−(1+W ) − (1 − 2p) = (1 − p)(W + 2)e−(1+W ) > 0,

7


so s∗ (p) < 1 + W , and evaluating fp (1 + W ) yields the strict upper bound in (4):
λBer (p) < fp (1 + W ) =

−(1+W )
1 − 2p + 1−2p
1 − 2p (1 − p)e−(1+W )
W − (1 − p)e
=
−
.
1+W
W
1+W

Second, substituting p = (2 + eW eW )−1 into (2 + eW eW )hp (W ) yields
(2 + eW eW )hp (W ) = (W − 1)eW + (W + 1)e−W + eW (W + 1 − eW ).
Expanding in powers of W > 0, the W 0 , W 1 , W 2 terms cancel identically, and for every k ≥ 3:
e
= − ek
• the coefficient of W k in eW (W + 1 − eW ) is − (k−1)!
k! ;

• the coefficient of W k in (W − 1)eW + (W + 1)e−W is 0 for even k and 2(k−1)
for odd k ≥ 3.
k!
Since 2(k−1) < 2k < ek for all k ≥ 3, every term of the convergent power series for (2+eW eW )hp (W )
is strictly negative, proving hp (W ) < 0 and hence s∗ (p) > W for all p ∈ (0, 12 ). Finally, gp (s) :=
s
1−2p+pes
satisfies gp′ (s) = p(s−1)es2−(1−2p) = 0 ⇐⇒ s = 1 + W , so gp (s) ≥ gp (1 + W ) = 1−2p
s
W for all
−s∗

s > 0. Evaluating fp (s∗ ) = gp (s∗ ) − (1−p)e
s∗

and using s∗ > W yields the strict lower bound in (4):

λBer (p) = fp (s∗ ) >

1 − 2p (1 − p)e−W
−
.
W
W

log z)
epW
Since e−W = 1−2p
= O(p log(1/p)) and W0 (z) = log z −log log z + logloglogz z +O (log
(log z)2

2


for z = 1−2p
ep

log(1/p)
(with log z = log(1/p) − 1 + O(p)), we obtain W = log(1/p) − log log(1/p) − 1 + O loglog(1/p)
, and
inverting 1/W gives (5).


(c) Universal upper bound. Pick i0 ∈ V with πi0 = πmin and test (2) on the 1-high step
ρi0 = a, ρj = b (j ̸= i0 ) with πmin a + (1 − πmin )b = 1 and ψ = 1i0 . Only edges incident to i0 have
ψj − ψi ̸= 0, and on every such edge the weight ratio equals θ(a,b)
ab . Taking the infimum over (a, b)
gives κEM (Kn , π) ≤ κBer (πmin ).

4

Proof of Theorem 1.2: Exact Universal Curvature Identity

By Theorem 1.1, proving κEM (Kn , π) ≥ 12 + 12 λ for a given λ ∈ (0, min( 16 , λBer (πmin ))] is equivalent
to proving that for every ρ ∈ P∗ (V ) and every ψ ∈ RV ,
QE (ψ) :=

πi πj Eij (ψj − ψi )2 ≥ 0,

X

Eij :=

1≤i<j≤n

θ(ρi , ρj )2
− λ θ(ρi , ρj ).
ρi ρj

(14)

We fix the all-rational parameter pair (c, λ0 ) = ( 43 , 61 ) throughout this section, with derived rational
constants
τ=

4.1

1
3
= ,
c
4

√

1
1−τ = ,
2

2
σc = ,
3

7
ZB,min = ,
9

ε0 =

λ0
3
= ,
1 − cλ0
14

η=√

ε0
3
= .
7
1−τ
(15)

Steps 1–4: Clique Diagonalization, Secant Bound, Schur Decoupling, and
Scale-Free Reduction

Fix λ ∈ (0, min( 61 , λBer (πmin ))] and ρ ∈ P∗ (V ). Partition V = A ⊔ B by
A :=


i ∈ V : ρi >

3
,
4λ


B :=

8


k ∈ V : ρk ≤

3
.
4λ


−1
−1 −1
4
If A = ∅, then every pair (i, j) satisfies θ(ρ−1
i , ρj ) ≥ min(ρi , ρj ) ≥ 3 λ > λ, so Eij > 0 for all i, j
and QE (ψ) ≥ 0 trivially. Assume henceforth A ̸= ∅, and set

SA :=

X

αk :=

p

πi ρi ∈ (0, 1],

SB :=

i∈A

X

πk ρk = 1 − SA ,

k∈B

1 − λρk

(k ∈ B),

ZB :=

X

π ℓ αℓ .

ℓ∈B

Note that for all k ∈ B, λρk ∈ (0, 34 ] and therefore αk ≥ 12 .
Lemma 4.1 (Positive-clique rank-1 diagonalization and secant mass bound). Translating ψ by a
P
constant so that k∈B πk αk ψk = 0, we have:
(a) Ekℓ ≥ αk αℓ for all k, ℓ ∈ B, and consequently
πk πℓ Ekℓ (ψℓ − ψk )2 ≥

X

X

wk := ZB πk αk .

wk ψk2 ,

(16)

k∈B

k<ℓ
k,ℓ∈B

(b) ZB ≥ 1 − 43 λ ≥ 97 (in particular B ̸= ∅ and wk > 0 for all k ∈ B).
Proof. (a) For k, ℓ ∈ B, θ(ρk , ρℓ ) ≥
yield
Ekℓ ≥ 1 − λ

√

2

ℓ)
ℓ
ρk ρℓ gives θ(ρρkk,ρ
≥ 1, while θ(ρk , ρℓ ) ≤ ρk +ρ
and AM–GM
ρℓ
2

q
ρk + ρℓ
(1 − λρk ) + (1 − λρℓ )
=
≥ (1 − λρk )(1 − λρℓ ) = αk αℓ .
2
2

By the exact variance identity k<ℓ uk uℓ (ψℓ − ψk )2 = ( ℓ uℓ )( k uk ψk2 ) − ( k uk ψk )2 applied to
P
uk = πk αk (with k uk ψk = 0), (16) follows immediately.
√
(b) For every t ∈ [0, 43 ], (1 − 32 t)2 − (1 − t) = − 19 t(3 − 4t) ≤ 0, so 1 − t ≥ 1 − 23 t. Summing over
P
ℓ ∈ B and applying Markov’s inequality π(A) = i∈A πi < 43 λSA gives
P

P

P

P

2
2
2
4
7
2
ZB ≥ π(B) − λSB = 1 − π(A) − λ(1 − SA ) > 1 − λ − λSA ≥ 1 − λ ≥ ,
3
3
3
3
3
9
since SA ≤ 1 and λ ≤ 16 .
Lemma 4.2 (Superadditive Schur decoupling and scale-free reduction). Define the scale-free edge
kernel and Schur-damped response function
G(A, X) :=

θ(A, X)2
− θ(A, X),
AX

ΦA,ε (X) :=

G(A, X)
√
1 + ε AG(A,X)
1−X

(17)

.

3
For every i ∈ A and k ∈ B, setting Ai := λρi > 43 , Xk := λρk ∈ (0, 34 ], and ε := 1−λ4 λ ≤ ε0 = 14
:
3

√ i ,Xk ) ≥ 1 − η = 4 > 0.
(a) The Schur denominator satisfies 1 + ZSBAαk Eρik
≥ 1 + ε0 AG(A
7
1−X
i
i

k

(b) With ψ shifted as in Lemma 4.1,
"

QE (ψ) ≥

X
i∈A

πi

#
X

πk ΦAi ,ε0 (λρk ) − 2

k∈B

X

πj − G(Ai , λρj ) + ψi2 .


(18)

j∈A\{i}

2

Proof. Since θ(a,b)
is 0-homogeneous and θ(a, b) is 1-homogeneous, Eir = G(λρi , λρr ) identically
ab
P
for all i, r ∈ V . Set γi := πSiAρi > 0 for i ∈ A, so i∈A γi = 1, and vki := πi πk Eik . Observe that
vki
=
γ i wk

πi πk Eik
πi ρi
SA ZB πk αk

=

SA
λ
G(Ai , Xk )
· √
G(Ai , Xk ) = ε∗ √
,
ZB Ai 1 − Xk
Ai 1 − Xk
9


λ
3
A
where ε∗ := λS
ZB ≤ 1− 4 λ = ε ≤ ε0 = 14 by Lemma 4.1(b). Since −G(Ai , Xk ) < θ(Ai , Xk ) < Ai (as
3
√
Xk ≤ 43 < Ai ) and 1 − Xk ≥ 21 , we have

1 + ε0

3
4
G(Ai , Xk )
√
> 1 − 2ε0 = 1 − =
> 0,
7
7
Ai 1 − Xk

√ i ,Xk ) > 4 > 0, proving (a).
and likewise 1 + ε∗ AG(A
7
i 1−X
Pk
For (b), write wk = i∈A γi wk and apply the exact 1D completion-of-the-square identity

(γi wk + vki )ψk − vki ψi
γi wk vki 2
ψi +
=
γi wk + vki
γi wk + vki
2
≥ πi πk ΦAi ,ε∗ (Xk ) ψi .

γi wk ψk2 + vki (ψi − ψk )2

2

Moreover, for any D > 0 and 0 ≤ ε∗ ≤ ε0 with D + ε∗ G > 0 and D + ε0 G > 0,
GD
GD
(ε0 − ε∗ )G2 D
−
=
≥ 0,
D + ε∗ G D + ε0 G
(D + ε∗ G)(D + ε0 G)
so ΦAi ,ε∗ (Xk ) ≥ ΦAi ,ε0 (Xk ) regardless of the sign of G(Ai , Xk ). Summing over k ∈ B and i ∈ A, and
bounding every negative A × A edge via Eij (ψj − ψi )2 ≥ −(−Eij )+ (2ψi2 + 2ψj2 ), we obtain (18).

4.2

Step 5: Universal 1D Supporting-Line Separation and Hand-Checkable
Tables

To prove that the bracket in (18) is nonnegative for every i ∈ A, fix i ∈ A and write A := Ai =
3
i ρi
λρi > 34 . Since λ ≤ 61 , we have ρi > 4λ
≥ 92 > 1, so the leave-one-out average ρ̄−i := 1−π
1−πi satisfies
ρ̄−i < 1, hence λρ̄−i < λ ≤ 16 . At the same time, by definition of λ ≤ λBer (πmin ) ≤ λBer (πi ) and
−1
3
−1
−1
πi ρi + (1 − πi )ρ̄−i = 1, we have θ(ρ−1
i , ρ̄−i ) ≥ λ, i.e., θ(A , (λρ̄−i ) ) ≥ 1. Parametrize A > 4
uniquely by s ∈ (smin , ∞) via
(s − 1)es + 1
1 − B ∗ (s)
= A(s)
,
2
s
sB ∗ (s)
(19)
3
where smin = −0.60585997 . . . solves A(smin ) = 4 and scrit = −smin = 0.60585997 . . . solves
A(s) :=

es − 1
,
s

B ∗ (s) :=

1 − e−s
= e−s A(s),
s

u∗ (s) :=

−s

s

−1)
B ∗ (scrit ) = 34 . Direct calculation verifies θ(A(s)−1 , B ∗ (s)−1 ) = s/(1−e )−s/(e
= 1 identically,
s
so B ∗ (s) is the unique positive root of G(A(s), X) = 0 and −GX (A(s), B ∗ (s)) = u∗ (s). Because
X 7→ θ(A−1 , X −1 ) is strictly decreasing, θ(A−1 , (λρ̄−i )−1 ) ≥ 1 is equivalent to λρ̄−i ≤ B ∗ (s).
Combining both bounds:

λρ̄−i ≤ B0 (s) := min 16 , B ∗ (s)

and


λρ̄−i ≤ B ∗ (s).

(20)

Lemma 4.3 (Supporting-line integration). Fix i ∈ A with A = A(s) > 34 . Suppose there exist
B0 ∈ [λρ̄−i , ∞) and u ≥ 0 such that
(I)

ΦA,ε0 (X) ≥ u (B0 − X)

(II)

2 − G(A, X) + ≤ u (X − B0 )


for all X ∈ 0, 43 ,

(21)


for all X ∈

3


4, ∞ .

(22)

Then the bracket at vertex i in (18) is nonnegative.
Proof. Summing (21) over k ∈ B with weights πk and subtracting (22) summed over j ∈ A \ {i}
with weights πj yields
X

πk ΦA,ε0 (λρk ) − 2

k∈B

X

πj (−G(A, λρj ))+

j∈A\{i}

≥ u

X
k∈B

πk (B0 − λρk ) + u

X

πj (B0 − λρj ) = u (1 − πi ) (B0 − λρ̄−i ) ≥ 0.

j∈A\{i}

10


We now verify (21)–(22) for every s ∈ (smin , ∞) using two algebraic lemmas on G(A, X).
Lemma 4.4 (Exact (s, t) factorization and left/right comparison bounds). For every s > 0 with
A = A(s), B = B ∗ (s), u∗ = u∗ (s), and κ := ηB = 37 B:
(a) For all X = e−v B ∈ (0, B) (v > 0),
G(A, X)
s2
ev .
>
u∗ (B − X)
(s + v)2

(23)

Consequently, whenever 1 − κ ≥ 2s and s ≥ 1, we have ΦA,ε0 (X) ≥ u∗ (B − X) for all X ∈ (0, B).
3
(b) For all X = ew B ∈ (B, 43 ] (w ∈ (0, log( 4B
)]),

−G(A, X)
s2
≤
e−w .
u∗ (X − B)
(s − w)2

(24)

3
Consequently, whenever B < 34 and (1 − κ)(1 − 43 B) ≥ 2s log( 4B
), we have ΦA,ε0 (X) ≥ u∗ (B − X)
3
for all X ∈ (B, 4 ].
−t

Proof. Writing X = Ae−t (t = log(A/X)), we have θ(A, X) = A 1−et
A(t)
A(s) , yielding the exact factorization
G A(s), A(s)e−t


= AB ∗ (t) and θ(A−1 , X −1 ) =

= B ∗ (t) A(t) − A(s) .
s

e −1 s−1+e
(a) Set t = s + v (v > 0, so X = e−v B). Using u∗ B = A 1−B
s = s2 ·
s


s
e
v − 1) − v(1 − e−s ) , direct simplification gives
s(e
s(s+v)

G(A, e−v B)
s2
1 − e−(s+v)
=
u∗ B(1 − e−v )
(s + v)2 1 − e−s
−(s+v)

since 1−e
1−e−s

(25)


−s

1 − e−s ev − 1 − v
ev +
s − 1 + e−s 1 − e−v

and A(s + v) − A(s) =

!

>

s2
ev ,
(s + v)2
−s

> 1 and ev − 1 − v > 0 for all v > 0. Next, u∗ /A = s−1+e
s(1−e−s ) < 1 for all
∗

ε0 u
ε0
s > 0 (as es > s), so A√
< 1/2
= η on (0, 34 ]. Thus ΦA,ε0 (X) ≥ u∗ (B − X) follows from
1−X
G(A,X)
1
1
2
v
u∗ (B−X) ≥ 1−η(B−X) = 1−κ(1−e−v ) . By (23), it suffices to verify (1 − κ)e + κ ≥ (1 + v/s) , which
2
1
follows term-by-term from ev ≥ 1 + v + v2 whenever 1 − κ ≥ 2s and 1−κ
2 ≥ s2 (the latter implied by

the former for s ≥ 1).
3
(b) Set t = s − w (w ∈ (0, log( 4B
)] ⊂ (0, s)). The same algebra gives
−G(A, ew B)
s2
1 − e−(s−w)
=
u∗ B(ew − 1)
(s − w)2 1 − e−s
−(s−w)

since 1−e
1−e−s

−w

e

1 − e−s w − (1 − e−w )
−
s − 1 + e−s
ew − 1

!

≤

s2
e−w ,
(s − w)2

< 1 and w ≥ 1 − e−w . For X ∈ (B, 34 ], G(A, X) < 0 and B − X < 0, so ΦA,ε0 (X) ≥

1
−w +κ ≤ (1−w/s)2 ,
u∗ (B−X) follows from u−G(A,X)
∗ (X−B) ≤ 1+κ(ew −1) . By (24), it suffices to check (1−κ)e
2

w
−w ) ≥ 2w on [0, w
equivalently (1 − κ)(1 − e−w ) ≥ 2w
max ]
s − s2 , which is implied by (1 − κ)(1 − e
s
3
−w
(wmax := log( 4B )). Since w 7→ (1 − κ)(1 − e ) is concave and vanishes at w = 0, it lies above 2w
s
3
on [0, wmax ] iff this holds at w = wmax , which is (1 − κ)(1 − 34 B) ≥ 2s log( 4B
).

Lemma 4.5 (Convexity of G(A, ·) on (0, A)). For every A > 0, the map X 7→ G(A, X) is strictly
decreasing and strictly convex on (0, A].
2

(1−u)
Proof. Write G(A, X) = h(X/A) − θ(A, X) with h(u) := u(log
(u ∈ (0, 1]). Since θ(A, ·) is strictly
u)2
increasing and strictly concave on (0, ∞), −θ(A, ·) is strictly decreasing and strictly convex. For

11


Table 1: Complete hand-checkable monotone verification of the three compact-interval inequalities in the proof of Theorem 1.2 (Cases 1b, 2a, and 2b). Every bound follows from elementary one-sided monotonicity on each subinterval and is independently certified to 160 digits in
src/certify_kn_curvature.py.
7
Case 1b: Φlo > 12
= 0.5833
[t0 , t1 ]
Glo
Φlo

[1.50, 1.70]
[1.70, 1.90]
[1.90, 2.20]
[2.20, 2.55]
[2.55, 2.90]
[2.90, 3.23]

0.7291
0.7393
0.7108
0.7108
0.7371
0.7739

0.5932
0.6212
0.6182
0.6399
0.6818
0.7301

Case 2a: LHSlo > RHShi
[s0 , s1 ] LHSlo RHShi

Case 2b: LHShi < RHSlo
[s0 , s1 ]
LHShi RHSlo

[2.4, 3.1]
[3.1, 3.8]
[3.8, 4.5]
[4.5, 5.1]
[5.1, 5.7]
—

[2.40, 2.70]
[2.70, 3.00]
[3.00, 3.25]
[3.25, 3.45]
[3.45, 3.60]
[3.60, 3.70]

1.3393
1.1727
1.0403
0.9472
0.8686
—

1.1367
1.0830
1.0006
0.9007
0.8267
—

0.6488
0.7121
0.7607
0.7970
0.8229
0.8395

0.7004
0.7476
0.7939
0.8224
0.8407
0.8541

P
sinh(t/2) 2
2m with all c
= ∞
m > 0 (since
m=0 cm t
t/2
P
∞
sinh z
d
z 2k
d
−1
= k=0 (2k+1)! has strictly positive coefficients). Differentiating via du = −u dt
gives
z

h(u), substitute u = e−t (t > 0): h(e−t ) =

h′ (u) = −

∞
1 X
2mcm t2m−1 < 0,
u m=1

h′′ (u) =

∞

1 X
2mcm t2m−1 + (2m − 1)t2m−2 > 0
2
u m=1

for every u = e−t ∈ (0, 1) (and h′ (1) = 0, h′′ (1) = 16 > 0). Hence G(A, ·) is strictly decreasing and
strictly convex on (0, A].
Proof of Theorem 1.2. By Lemmas 4.1, 4.2, and 4.3, it suffices to exhibit B0 ≥ λρ̄−i and u ≥ 0
satisfying (21)–(22) for every s ∈ (smin , ∞). We split (smin , ∞) into three exhaustive regimes:
∗
Case 3 (s ≥ 57
10 ): purely analytic monotone proof for all s ∈ [5.7, ∞). Set B0 = B (s) (valid
by (20)) and u = u∗ (s).
170
229
• Condition (I) on (0, B ∗ (s)): Since B ∗ (s) < 1s , we have 1− 73 B ∗ (s)− 2s > 1− 17
7s ≥ 1− 399 = 399 > 0
∗
for all s ≥ 57
10 . Lemma 4.4(a) proves (21) on (0, B (s)).

• Condition (I) on (B ∗ (s), 34 ]: Consider R(s) := 1 − 37 B ∗ (s) 1 − 43 B ∗ (s) − 2s log 4B3∗ (s) . Since
B ∗ (s) is strictly decreasing, the product term is strictly increasing in s; meanwhile 2s log 4B3∗ (s) =


log(3s/4) ′
1
2
3s
2
4
) =
s log( 4 ) + s log 1−e−s is strictly decreasing for all s > 3 e = 3.62437 . . . (as (
s
1−log(3s/4)
< 0). Thus R(s) is strictly increasing on [3.7, ∞), and direct evaluation gives
s2

R(3.7) = 0.0100496 . . . > 0 (and R(5.7) = 0.198473 . . . > 0). Lemma 4.4(b) proves (21) on
(B ∗ (s), 43 ].
• Condition (II) on [ 34 , ∞): Since −G(A, X) < θ(A, X) and X 7→ θ(A, X) is concave with
∗
θ(A, B ∗ ) > 0, the quotient θ(A,X)
X−B ∗ is strictly decreasing on (B , ∞) because
d θ(A, X)
θ2 (A, X)(X − B ∗ ) − θ(A, X)
θ(A, X) − θ(A, B ∗ ) − θ(A, X)
=
<
< 0.
dX X − B ∗
(X − B ∗ )2
(X − B ∗ )2
Hence for all X ≥ 34 ,
2(−G(A, X))+
<
X − B ∗ (s)

2θ(A, 34 )
2A(s)
< 3
.
3
∗
∗
( 4 − B (s)) log( 43 A(s))
4 − B (s)

∗

(s)
∗
−s < 1 and B ∗ (s) < 1 ,
Dividing by u∗ (s) = A(s) 1−B
s
sB ∗ (s) and using sB (s) = 1 − e

2θ(A(s), 43 )
<
( 34 − B ∗ (s))u∗ (s)

3
1
4 − s


2

.
1 − 1s log 43 A(s)

Every factor in the denominator is positive and strictly increasing on [5.7, ∞), and at s = 57
10 the
3
denominator equals 2.0105780724 . . . > 2. Thus (22) holds for all s ≥ 57
and
all
X
≥
.
10
4
12


57
∗
∗
Case 2 (s ∈ [ 12
= 0.17485 . . . > 16 , so we set
5 , 10 ]): intermediate range. Here B (s) ≥ B (5.7)

1
24
3
B0 = 6 (valid by (20)) and u(s) := max u∗ (s), 7 (θ(A(s), 4 ) − 1) .
2

θ
• Condition (II) on [ 34 , ∞): Using AX
≥ 1, we have −G(A, X) ≤ θ(A, X) − 1. Since A(s) ≥
A(2.4) = 4.17632 . . . implies θ(A(s), 16 ) ≥ θ(A(2.4), 61 ) = 1.2449 . . . > 1, concavity of X 7→
3
3
θ(A, X) − 1 implies that θ(A,X)−1
X−1/6 is strictly decreasing on [ 4 , ∞), so for all X ≥ 4 ,


2(θ(A(s), 34 ) − 1)
2(−G(A, X))+
24  
3
≤
=
θ
A(s),
−
1
≤ u(s).
3
1
7
4
X − 16
4 − 6
2
• Condition (I) on (0, 16 ] (Case 2a): Since 1 − 37 B ∗ (2.4) − 2.4
= 0.0042948 . . . > 0 and s 7→
3 ∗
2
1 − 7 B (s) − s is strictly increasing, Lemma 4.4(a) yields ΦA,ε0 (X) ≥ u∗ (s)(B ∗ (s) − X) on
(0, B ∗ (s)) ⊃ (0, 16 ]. Comparing the two affine functions u∗ (s)(B ∗ (s) − X) and u(s)( 16 − X)
on [0, 16 ] reduces to the endpoints: at X = 16 , u∗ (s)(B ∗ (s) − 16 ) > 0; at X = 0, we need
3
6u∗ (s)B ∗ (s) ≥ u(s), where 6B ∗ (s) > 1 already holds and 6u∗ (s)B ∗ (s) > 24
7 (θ(A(s), 4 ) − 1) is
4
equivalent, upon dividing by A(s) > 0 and setting y(s) := 3 A(s) > 1, to

6 1 − B ∗ (s)
s
∗


>

24
7


1 − 1/y(s)
1
.
−
log y(s)
A(s)


−s

−s

Here s 7→ 1−Bs (s) = s−1+e
is strictly decreasing on (0, ∞) (its derivative 2−s−(s+2)e
< 0 since
s2
s3
P
1−1/y
∞ k−2 k
s
e (2 − s) − (s + 2) = − k=3 k! s < 0), y 7→ log y is strictly decreasing on (1, ∞) (derivative
log y−(y−1)
1
< 0), and s 7→ − A(s)
is strictly increasing. Hence on any subinterval [s0 , s1 ], the
y 2 (log y)2
∗
left-hand side is bounded below by LHSlo := 6(1−Bs1 (s1 )) and the right-hand side is bounded

1−1/y(s0 )
1
above by RHShi := 24
7
log y(s0 ) − A(s1 ) . The 5 subintervals in Table 1 verify LHSlo > RHShi

across all of [2.4, 5.7] with minimum margin > 0.039.

• Condition (I) on ( 16 , 43 ] (Case 2b): On ( 16 , B ∗ (s)], G(A, X) ≥ 0 so ΦA,ε0 (X) ≥ 0 ≥ u(s)( 16 −
57
X). On (B ∗ (s), 43 ]: for s ∈ [ 37
10 , 10 ], R(s) ≥ R(3.7) > 0, so Lemma 4.4(b) gives ΦA,ε0 (X) ≥
1
37
∗
∗
∗
u (s)(B (s) − X) ≥ u (s)( 6 − X) ≥ u(s)( 16 − X). For s ∈ [ 12
5 , 10 ], Lemma 4.5 gives −G(A, X) ≤
√
u∗ (s)(X − B ∗ (s)) on (B ∗ (s), 43 ], and the Schur denominator satisfies 1 − ε0 −G(A,X)
≥ 1 − η(X −
A 1−X
∗

(s)
B ∗ (s)) ≥ 1 − 73 ( 34 − 16 ) = 34 , hence −ΦA,ε0 (X) ≤ 43 u∗ (s)(X − B ∗ (s)). Because X 7→ X−B
X−1/6 is
∗

(s)
3
increasing on (B ∗ (s), 43 ], it suffices that 43 u∗ (s) 3/4−B
< 24
7 (θ(A(s), 4 ) − 1). Dividing by A(s)
7/12
yields


16 1 − B ∗ (s)  3
24 1 − 1/y(s)
1
∗
− B (s) <
−
.
7 sB ∗ (s) 4
7
log y(s)
A(s)
∗

(s)
1
1
1
1
Here 1−B
sB ∗ (s) = 1−e−s − s is strictly increasing on (0, ∞) (derivative s2 − (2 sinh(s/2))2 > 0), as is
3
∗
4 − B (s).

Thus on any subinterval [s0 , s1 ], the left-hand side is bounded above by its value

1−1/y(s1 )
1
LHShi at s1 , and the right-hand side is bounded below by RHSlo := 24
7
log y(s1 ) − A(s0 ) . The
6 subintervals in Table 1 verify LHShi < RHSlo across all of [2.40, 3.70] with minimum margin
> 0.014.
3
1
Case 1 (s ∈ (smin , 12
5 ], i.e., A ∈ ( 4 , A(2.4)]): moderate range. Set B0 = 6 and the constant
slope u = 72 .

• Condition (II) on [ 34 , ∞): Since θ(A, X) ≤ θ(A(2.4), X) and θ(A(2.4), 16 ) > 1, the concavity
3
7
3
+
argument of Case 2 gives 2(−G(A,X))
≤ 24
7 (θ(A(2.4), 4 ) − 1) = 3.41279 . . . < 2 for all X ≥ 4 .
X−1/6
• Condition (I) on (0, 16 ] (Case
Lemma 4.5, G(A, X) is strictly decreasing on (0, 16 ]
√ 1b): By
−1
and positive, while X 7→ (A 1 − X) is strictly increasing; hence ΦA,ε0 (X) = G(A, X)−1 +
13


30

τ = 34

20
10

Tangency B * (6) ≈ 0.166

0

−10
−20
−30
−40

0.9

Rescaled gap (ρ0 − 2κEM) (log n)2

Scale-free kernel value (s = 6, A ≈ 67.1)

(a) Universal 1D supporting-line separation at ( 43 , 16 )

ΦA, ε (X) on B = (0, 34 ]
−2(−G(A, X)) + on A = [ 34 , ∞)
Supporting line u * (s)(B * (s) − X)
0

0

−50

0.25

0.50

0.75

1.00

(b) Exact second-order MLSI–curvature gap 1 − log 2
(ρ0(Ber(e −L))

0.8
0.7
0.6

− 2κBer(e−L)) ⋅ L 2

Exact limit 1 − log 2 = 0.306853…
n0 = 6532

n = 106
n = 102

0.5
0.4
0.3

1.25

1.50

1.75

Rescaled coordinate X = λρ

2.00

101

L = log(1/p) = log n (log scale)

102

Figure 2: (a) Scale-free 1D supporting-line geometry at (c, λ0 ) = ( 43 , 16 ) and s = 6 (A ≈ 67.1,
B ∗ (6) ≈ 0.166): the tangent line u∗ (s)(B ∗ (s) − X) simultaneously under-bounds ΦA,ε0 (X) on B =
(0, 34 ] and over-bounds −2(−G(A, X))+ on A′ = [ 34 , ∞), proving QE (ψ) ≥ 0 in a single integration
step. (b) Exact convergence of the rescaled MLSI–curvature gap (ρ0 (Ber(e−L )) − 2κBer (e−L ))L2 to
the universal constant 1 − log 2 = 0.3068528 . . . (Theorem 1.4(c)).
√
−1
7
ε0 (A 1 − X)−1
is strictly decreasing on (0, 61 ]. Thus it suffices to verify ΦA,ε0 ( 16 ) > 12
= 72 · 61
for all A ∈ [ 34 , A(2.4)]. Writing A = 16 et with t ∈ [log 29 , log(6A(2.4))] ⊂ [1.50, 3.23], direct
substitution gives θ( 16 et , 61 ) = 16 A(t) and the product factorization
G

1

6

et ,


1
1
= A(t) B ∗ (t) − .
6
6

Since t 7→ A(t) and t 7→ 16 et are strictly increasing while t 7→ B ∗ (t) − 16 is strictly decreasing,
and g 7→ g/(1 + cg) is strictly increasing on g > 0, on every subinterval [t0 , t1 ] we
p have

1 t 1
1
1
3
1 t0
∗
G( 6 e , 6 ) ≥ Glo := A(t0 )(B (t1 ) − 6 ) > 0 and ΦA,ε0 ( 6 ) ≥ Φlo := Glo / 1 + 14 Glo /( 6 e
5/6) .
7
The 6 subintervals in Table 1 verify Φlo ≥ 0.5932 > 12
= 0.5833 . . . across all of [1.50, 3.23].
• Condition (I) on ( 16 , 43 ]: If X ≤ B ∗ (s), then ΦA,ε0 (X) ≥ 0 > 72 ( 16 − X). If X ∈ (B ∗ (s), 34 ] (which
occurs only for s ∈ (scrit , 12
5 ]), the convexity and Schur-denominator bound of Case 2 gives
−ΦA,ε0 (X) ≤ 43 u∗ (s)(X − B ∗ (s)). Since both u∗ (s) and 34 − B ∗ (s) are positive and strictly
increasing on [scrit , 12
5 ],
3
∗
−ΦA,ε0 (X)
4 ∗
7
4 − B (2.4)
≤
u
(2.4)
= 2.420085 . . . < .
1
3
1
3
2
X−6
4 − 6

This completes the proof of (14) for every λ ∈ (0, min( 16 , λBer (πmin ))]. Taking λ = min( 16 , λBer (πmin ))
7
yields part (a) (and for uniform Kn , 12
> 12 + n1 ⇐⇒ n ≥ 13). When πmin ≤ p0 , monotonicity
of λBer (Theorem 1.1(a)) gives λBer (πmin ) ≤ λBer (p0 ) = 16 , so κEM (Kn , π) ≥ κBer (πmin ), matching
Theorem 1.1(c) and proving (6).

5

Dipole-versus-Step Crossover at pc and nc = 7

Proof of Theorem 1.3. Step 1: Derivation of κdip (p). Suppose n ≥ 3 and π has two distinct
vertices (say 1, 2) with π1 = π2 = p ∈ (0, 12 ). Test Theorem 1.1 on the 2-high dipole ρ1 =
ρ2 = a, ρk = ra (k ≥ 3) with r = e−s ∈ (0, 1) and ψ = (+1, −1, 0, . . . , 0). Normalization gives
2pa + (1 − 2p)ra = 1, so a−1 = 2p + (1 − 2p)r. Only the single edge (1, 2) (with (ψ2 − ψ1 )2 = 4,
weight p2 , θ(a, a) = a, θ2 /a2 = 1) and the 2(n − 2) edges (1, k), (2, k) for k ≥ 3 (with (ψk − ψ1 )2 = 1,
14


total weight k≥3 πk = 1 − 2p, θ(a, ra) = a ϑ, θ2 /(a · ra) = ϑ2 /r, where ϑ := 1−r
s ) contribute to (2).
Cancelling 2p yields
P

θ2
2
i<j πi πj ρi ρj (ψj − ψi )
P
2
i<j πi πj θ(ψj − ψi )

P

=

4p2 · 1 + 2p(1 − 2p) ϑ2 /r
1 2p + (1 − 2p) ϑ2 /r
=
= Dp (s),
2
4p a + 2p(1 − 2p) aϑ
a 2p + (1 − 2p) ϑ

whose infimum over s > 0 is λdip (p), proving κEM (Kn , π) ≤ κdip (p).
Step 2: Strict monotonicity of λdip (p) on (0, 21 ). Fix s > 0 and set r := e−s ∈ (0, 1),
√
ϑ2
ϑ := 1−r
r), a := 1 − r ∈ (0, 1), b := 1 − ϑ ∈ (0, a), d := q − 1 > 0,
s ∈ (r, 1), q := r > 1 (since ϑ >
(1−ua)(1+ud)
and u := 1 − 2p ∈ (0, 1). Then Dp (s) =
. Note first that
1−ub
Dp (s) ≤ 1 ⇐⇒ (1 − ua)(1 + ud) ≤ 1 − ub ⇐⇒ d − a + b ≤ uad.
Differentiating in u, the ub(d − a) terms cancel identically (formalized in Lean 4; see Table 4):
∂Dp (s)
=
∂u

(d − a) − 2uad (1 − ub) + b(1 − ua)(1 + ud)
(d − a + b) − uad(2 − ub)
=
.
(1 − ub)2
(1 − ub)2


(26)

uad
Hence whenever Dp (s) ≤ 1, substituting d − a + b ≤ uad gives ∂u Dp (s) ≤ − 1−ub
< 0, so

∂Dp (s)
2(1 − 2p)(1 − r)(q − 1)
∂Dp (s)
= −2
≥
> 0.
∂p
∂u
2p + (1 − 2p)ϑ

(27)

2
< 0, and lims→∞ Dp2 (s) = +∞,
Now let 0 < p1 < p2 < 12 . Because Dp2 (0+ ) = 1, Dp′ 2 (0+ ) = − 1−2p
2
Dp2 attains its global minimum λdip (p2 ) < 1 at some s2 > 0. By (27), the function g(p) := Dp (s2 )
satisfies g(p2 ) < 1 and g ′ (p) > 0 whenever g(p) ≤ 1; hence g(p) stays strictly below 1 and strictly
increasing on all of [p1 , p2 ] (if p∗ := sup{p ∈ [p1 , p2 ] : g(p) ≥ 1} existed, then p∗ < p2 , g(p∗ ) = 1, and
g(p) < 1 on (p∗ , p2 ], contradicting g ′ (p∗ ) > 0). Therefore λdip (p1 ) ≤ Dp1 (s2 ) < Dp2 (s2 ) = λdip (p2 ),
proving strict monotonicity of λdip on (0, 21 ).

Step 3: Small-n dipole dominance and unique crossover pc ∈ ( 17 , 16 ). Rigorous 160-digit
interval enclosures in src/certify_kn_curvature.py (Table 2) certify κdip (n) < κBer (1/n) strictly
for every n ∈ {3, 4, 5, 6}, and κBer (1/7) < κdip (7) strictly at n = 7. Hence λdip (p) − λBer (p) is
strictly positive at p = 71 and strictly negative at p = 16 .
To prove uniqueness of pc ∈ ( 17 , 61 ) without assuming unimodality of Dp , we localize all global
3
minimizers of Dp (p ∈ [ 71 , 16 ]) to [ 23
20 , 2 ] = [1.15, 1.50]:
• On s ∈ (0, 15 ], 1 + ud > 1, 1 − ub < 1, and 1 − ua > r = e−s , so Dp (s) > e−1/5 = 0.8187 . . . >
7
], whenever Dp (s) ≤ 1 Step 2 gives Dp (s) ≥ D1/7 (s), and
λdip ( 16 ) ≥ λdip (p). On s ∈ [ 15 , 10
7
160-digit interval arithmetic certifies D1/7 (s) > λdip ( 61 ) ≥ λdip (p) throughout [ 51 , 10
].
−s 2 s

• On s ≥ 5, N1 > 2p, Den < 1, and N2 > (1 − 2p)ϑ2 /r, so Dp (s) > 2p(1 − 2p) (1−es2 ) e . Because
−s 2 s

−s

d
2e
2
p 7→ 2p(1 − 2p) is increasing on (0, 14 ] and ds
log (1−es2 ) e = 1 + 1−e
−s − s > 0 for all s > 2, we
−5 2 5

10 (1−e ) e
obtain Dp (s) > 49
= 1.195 . . . > 1 > λdip (p).
25
7 23
• On [ 17 , 16 ] × [ 10
, 20 ] and [ 17 , 16 ] × [ 32 , 5], 160-digit interval arithmetic certifies ∂s Dp (s) < 0 and
∂s Dp (s) > 0 respectively.

Therefore every global minimizer s1 of Dp1 (p1 ∈ [ 17 , 16 ]) lies in [1.15, 1.50]. On [ 17 , 16 ] × [1.15, 1.50],
160-digit interval arithmetic using (26) certifies ∂p Dq (s) ≤ Mdip := 1.345, while (13) and the
decreasing monotonicity of s∗ (q) yield
∗

∗

d
es (1/6) + e−s (1/6) − 2
λBer (q) ≥
= 1.36545 . . . > mBer := 1.365.
dq
s∗ (1/6)
15


Hence for any 17 ≤ p1 < p2 ≤ 61 and any minimizer s1 ∈ [1.15, 1.50] of Dp1 ,
λdip (p2 ) − λdip (p1 ) ≤ Dp2 (s1 ) − Dp1 (s1 ) =

Z p2
p1

∂p Dq (s1 ) dq

≤ Mdip (p2 − p1 ) < mBer (p2 − p1 ) ≤ λBer (p2 ) − λBer (p1 ).
Thus p 7→ λdip (p) − λBer (p) is strictly decreasing on [ 17 , 16 ] with slope ≤ −0.020 < 0, establishing
existence and uniqueness of pc ∈ ( 17 , 61 ); 160-digit bisection encloses pc = 0.14907322119326024161 . . .
and 1/pc = 6.7081129125370443144 . . ..
Step 4: Global p ≤ 17 step dominance (all n ≥ 7) and asymptotics. First, we prove
1
λBer (p) < λdip (p) analytically for all p ∈ (0, 800
]. Set L := log(1/p) ≥ log 800 = 6.6846 . . .. For any
s > 0, algebraic rearrangement gives
2p + (1 − 2p)ϑ2 /r
2p(ϑ/r − 1)
. (28)
Dp (s) = 2p + (1 − 2p)r ·
= f2p (s) 1 −
2
r 2p ϑ/r + (1 − 2p)ϑ /r
2p ϑ/r + (1 − 2p)ϑ2 /r
ϑ


−s 2 s

2 2

)
• If s ≥ 2L, then Dp (s) > 2p(1 − 2p) (1−es2 ) e ≥ (1−2p)(1−p
≥ 8.92 > 1 > λBer (p) (since 2L > 2
2pL2
−s 2 s

and (1−es2 ) e increases on (2, ∞)).
2p(ϑ/r−1)
2ps
4pL
2p
s
• If s ∈ (0, 2L], then 2p ϑ/r+(1−2p)ϑ
2 /r < (1−2p)ϑ = (1−2p)(1−e−s ) ≤ (1−2p)(1−p2 ) (as s 7→ 1−e−s is
4pL
strictly increasing on (0, ∞)), so Dp (s) > λBer (2p) 1 − (1−2p)(1−p
2) .


1−4p
L−1 = L−1 > 1−4p , we have W < L−1,
Now let W1 := W0 ( 1−2p
2
ep ) and W2 := W0 ( 2ep ). Since (L−1)e
ep
2ep

1−2p
W1 −W2
W1
W1
i.e., W2 + 1 < L. Moreover, (W1 − W2 ) + log W2 = log 2 1−4p > log 2, and log W2 < W2 , whence
log 2
log 2
−W2 = 2epW2 < 2epL and
2
1
W1 − W2 > WW2 +1
log 2 and W
W2 > 1 + W2 +1 > 1 + L . Using e
1−4p
1−4p
Theorem 1.1(b) at 2p and p:

λBer (2p)
4pL
1−
λBer (p)
(1 − 2p)(1 − p2 )


1 − 4p
4pL
− 2epL
1−
1 − 2p
(1 − 2p)(1 − p2 )


log 2
> 1+
1 − δ(p) ,
L
>

W1
W2


2p
4pL
2 ′
′
where δ(p) := 1−2p
+ 2epL + (1−2p)(1−p
2 ) . Because (pL) = L − 1 > 0 and (pL ) = L(L − 2) > 0 on
Lδ(p)
1
1
(0, e−2 ), both δ(p) and Lδ(p) are strictly increasing on (0, 800
]. At p = 800
, 1−δ(p)
= 0.59266 . . . <
1
log 2 = 0.69314 . . ., proving (1 + logL 2 )(1 − δ(p)) > 1 and hence λBer (p) < λdip (p) for every p ∈ (0, 800
].
1 1
Second, to bridge [ 800 , 7 ], consider the 22 rational subintervals [qk , qk+1 ] defined by the nodes

(q0 , . . . , q22 ) =


1
1
1
1
1
1
1
1
1
33
1
89
800 , 450 , 250 , 141 , 83 , 52 , 35 , 25 , 19 , 500 , 13 , 1000 ,
1
109
117
123
16
33
27
69
7
71 1
10 , 1000 , 1000 , 1000 , 125 , 250 , 200 , 500 , 50 , 500 , 7


.

In src/certify_kn_curvature.py, 160-digit interval arithmetic certifies λBer (qk+1 ) < λdip (qk )
strictly for every k = 0, . . . , 21. By strict monotonicity of both λBer (Theorem 1.1(a)) and λdip
(Step 2), for every p ∈ [qk , qk+1 ] we have λBer (p) ≤ λBer (qk+1 ) < λdip (qk ) ≤ λdip (p). Thus
κBer (p) < κdip (p) holds for every p ∈ (0, 71 ], and in particular for every integer n ≥ 7.
Finally, as p → 0+ , the same estimate (28) gives λdip (p) = λBer (2p)(1−O(pL)), so Theorem 1.1(b)
log 2+o(1)
log L
1
1
at 2p (where log(1/(2p)) = L − log 2) yields λdip (p) − λBer (p) = L−log
,
2 − L + O( L3 ) =
L2
log 2+o(1)
hence κdip (p) − κBer (p) = 2(log(1/p))
2 > 0.

16


Table 2: Certified 160-digit values (truncated to 8 decimals, enclosure radius < 10−90 ) of the
Bernoulli step bound κBer (1/n), the 2-high dipole bound κdip (n), the Bakry–Émery / EMT lower
bound κBE (Kn ) = 12 + n1 , and the certified status of κEM (Kn ) across the crossover at nc = 7 and
exact-equality threshold n0 = 6532.

6

n

κBE (Kn ) = 12 + n1

κBer (1/n)

κdip (n)

κdip − κBer

Lower bound

Regime / Status

2
3
4
5
6

1.00000000
0.83333333
0.75000000
0.70000000
0.66666667

1.00000000
0.97852133
0.94957209
0.92455731
0.90375332

—
0.96271099
0.93661856
0.91672274
0.90075162

—
−1.581 × 10−2
−1.295 × 10−2
−7.835 × 10−3
−3.002 × 10−3

1.000000
0.833333
0.750000
0.700000
0.666667

Exact (κEM = 1)
Dipole beats Ber
Dipole beats Ber
Dipole beats Ber
Dipole beats Ber

7
8
10
16
20
100
1000

0.64285714
0.62500000
0.60000000
0.56250000
0.55000000
0.51000000
0.50100000

0.88634817
0.87158691
0.84783231
0.80239077
0.78314805
0.68303110
0.61249003

0.88748127
0.87617772
0.85772522
0.82087012
0.80442136
0.70760316
0.62701331

+1.133 × 10−3
+4.591 × 10−3
+9.893 × 10−3
+1.848 × 10−2
+2.127 × 10−2
+2.457 × 10−2
+1.452 × 10−2

0.642857
0.625000
0.600000
0.583333
0.583333
0.583333
0.583333

Crossover nc = 7
Ber beats Dipole
Ber beats Dipole
7
beats EMT
12
7
beats EMT
12
7
beats EMT
12
7
beats EMT
12

6532
10000

0.50015309
0.50010000

0.58333248 0.59216475 +8.832 × 10−3
0.57855611 0.58649398 +7.938 × 10−3

0.58333248
0.57855611

Exact (κEM = κBer )
Exact (κEM = κBer )

Potts Semigroups, Five-Term Hierarchy, and Exact 1−log 2 MLSI
Gap

We first give a short, self-contained proof that the MLSI constant of the uniform complete graph
Kn equals that of the two-point chain Ber(1/n) for every n ≥ 2.
Lemma 6.1 (Exact reduction ρ0 (Kn ) = ρ0 (Ber(1/n)) for all n ≥ 2). For every integer n ≥ 2 under
the λ1 = 1 normalization (Q(i, j) = 1/n for i ̸= j), ρ0 (Kn ) = ρ0 (Ber(1/n)).
Proof. For any ρ ∈ P∗ (Kn ) (so n1
I(ρ) =

i=1 ρi = 1), the Dirichlet form of (ρ, log ρ) is

Pn

n
n
1X
1 X
(ρ
−
ρ
)(log
ρ
−
log
ρ
)
=
(ρi − 1) log ρi = H(ρ∥π) + H(π∥ρ),
i
j
i
j
2n2 i,j=1
n i=1

where H(π∥ρ) = n1 ni=1 (− log ρi ) > 0 for ρ ̸= 1. Restricting to two-valued densities (a, b, . . . , b)
gives ρ0 (Kn ) ≤ ρ0 (Ber(1/n)). Conversely, set λ := ρ0 (Ber(1/n)) − 1 > 0 (strictly positive since
I/H = 1 + H(π∥ρ)/H(ρ∥π) > 1 and limρ→1 I/H = 2). Then I(ρ)/H(ρ∥π) ≥ 1 + λ is equivalent to
P
Fλ (ρ) := n1 ni=1 φλ (ρi ) ≥ 0, where φλ (x) := − log x − λx log x.
Since φλ (x) → +∞ as x → 0+ and ρi ∈ (0, n), Fλ attains its global minimum over P∗ (Kn ) at
some interior point ρ∗ . Compute φ′′λ (x) = 1−λx
, so φλ is strictly convex on (0, 1/λ] and strictly
x2
concave on [1/λ, ∞). Partition {1, . . . , n} = L ⊔ H into L := {i : ρ∗i ≤ 1/λ} and H := {i : ρ∗i > 1/λ}.
P

• By strict convexity on (0, 1/λ], replacing every ρ∗i (i ∈ L) by their mean b̄ ∈ (0, 1/λ] preserves
1 P
ρi = 1 and strictly decreases Fλ unless all ρ∗i (i ∈ L) are already equal.
n
• If |H| ≥ 2, say 1/λ < ρ∗1 ≤ ρ∗2 , moving (ρ∗1 , ρ∗2 ) 7→ (ρ∗1 − t, ρ∗2 + t) for t ∈ (0, ρ∗1 − 1/λ] preserves
the mean and has derivative φ′λ (ρ∗2 + t) − φ′λ (ρ∗1 − t) < 0 (as φ′λ is strictly decreasing on [1/λ, ∞)),
strictly decreasing Fλ and contradicting minimality.
Thus |H| ≤ 1 and all coordinates in L coincide: either ρ∗ = 1 (where Fλ = 0), or ρ∗ is a permutation
of (a, b, . . . , b), which lies on Ber(1/n) and therefore satisfies Fλ (ρ∗ ) ≥ 0 by definition of λ. Hence
Fλ (ρ) ≥ 0 for all ρ ∈ P∗ (Kn ), proving ρ0 (Kn ) ≥ 1 + λ = ρ0 (Ber(1/n)).
Proof of Theorem 1.4. (a)–(b) By the tensorization theorem for Erbar–Maas entropic Ricci curP
vature [3, Sec. 4], the product chain (Kn⊗d , dm=1 Q(m) , π ⊗d ) satisfies κEM (Kn⊗d , π ⊗d , L(d) ) ≥
17


κEM (Kn , π). Conversely, restricting (11)–(12) to densities and potentials depending only on the
first coordinate, ρ(x) = ρ(1) (x1 ) and ψ(x) = ψ (1) (x1 ), yields κEM (Kn⊗d , π ⊗d , L(d) ) ≤ κEM (Kn , π),
establishing exact equality. Applying Theorem 1.2(b) for πmin ≤ p0 yields κEM (Kn⊗d , π ⊗d , L(d) ) =
(d)
κBer (πmin ) (and d1 κBer (πmin ) under Lnorm = d1 L(d) ). The MLSI, Talagrand T2 , and HWI inequalities
in part (b) then follow from [3, Sec. 7].
(c) Exact second-order MLSI–curvature separation. On Ber(p) (p ∈ (0, 12 ), L := log(1/p) →
∞), write µ = (x, 1 − x) with x ∈ (0, 1) so ρ1 = x/p, ρ2 = (1 − x)/(1 − p). Then
H(x) = x log

x
1−x
+ (1 − x) log
,
p
1−p

I(x) = (x − p) log

x(1 − p)
,
p(1 − x)

and ρ0 (Ber(p)) = inf x∈(0,1)\{p} I(x)/H(x). As in Lemma 6.1,
I(x) − H(x) = p log

p
1−p
+ (1 − p) log
= H(π∥µ) > 0.
x
1−x

(29)

Upper bound. Evaluating at x = 2/L (L ≥ 4) gives H(2/L) = L2 (L + log L2 − 1) + O(L−2 ) =
L−1)
2 + 2(log 2−log
+ O(L−2 ) and I(2/L) − H(2/L) = − log(1 − L2 ) + O(pL) = L2 + L22 + O(L−3 ),
L
whence
ρ0 (Ber(p)) ≤ 1 +

2
2
−3
L + L2 + O(L )
L−1)
2 + 2(log 2−log
+ O(L−2 )
L

= 1+

1
log L + 2 − log 2 + O(L−1 log2 L)
+
.
L
L2

Matching lower bound. We partition x ∈ (0, 1) \ {p} into four explicit regions for L ≥ 16 (so
p = e−L < 2 × 10−7 and L2 p < L−2 ):
1. Region x ∈ (0, 2p] \ {p}: Use the elementary bounds t log t − t + 1 ≤ 12 (t − 1) log t for t ∈ (0, 1]
3
(equivalent to θ(t, 1) ≤ t+1
2 ) and t log t − t + 1 ≤ 5 (t − 1) log t for t ∈ [1, 2] (since h(t) :=
3
− 52 log 2 > 0,
(t − 1) − ( 25 t + 35 ) log t has h(1) = 0, h′ (1) = 0, h′′ (t) = 3−2t
, and h′ (2) = 10
5t2
so h ≥ 0 on [1, 2]). Writing H(x) = p(ρ1 log ρ1 − ρ1 + 1) + (1 − p)(ρ2 log ρ2 − ρ2 + 1) and
noting ρ1 , ρ2 ∈ (0, 2] throughout x ∈ (0, 2p] (as p < 21 ), both terms are bounded by 35 times the
corresponding terms of I(x) = p(ρ1 − 1) log ρ1 + (1 − p)(ρ2 − 1) log ρ2 . Thus I(x)/H(x) ≥ 53 on
all of (0, 2p] \ {p}.
x
2. Region x ∈ (2p, L−2 ]: For x > p, (1 − x) log 1−x
1−p < 0 so H(x) < x log p ; meanwhile, writing
x
u = x−p
1−p ∈ (0, 1) and using − log(1 − u) ≥ u in (29) gives I(x) − H(x) ≥ (1 − p)u − p log p =
p
x − p − p log xp . If x ∈ (2p, L2 p], then H(x) ≤ 2x log L, while x log xp ≤ e−1 and p ≤ x2 give
1
2
−2
I(x) − H(x) ≥ ( 12 − e−1 )x > x8 , whence I(x)/H(x) ≥ 1 + 16 log
L . If x ∈ (L p, L ], then
−1
H(x) ≤ x(L − 2 log L) and I(x) − H(x) ≥ x − p(1 + L) ≥ x(1 − 2L ), yielding I(x)/H(x) ≥
2 log L−2−O(L−1 log L)
1−2L−1
1
1 + L−2
.
log L = 1 + L +
L2
x
3. Region x ∈ [L−3/4 , 1): Using (1 − x) log 1−x
1−p < 0 gives H(x) ≤ x log p ≤ xL, while − log(1 − x) ≥
2

2

x + x2 and log(1 − p) ≥ −2p in (29) give I(x) − H(x) ≥ (1 − p)(x + x2 ) − p(L + 2), whence
I(x)/H(x) ≥ 1 + L1 + 2L17/4 − O(pL2 ).
2

4. Region x ∈ [L−2 , L−3/4 ]: Set α := xL ∈ [L−1 , L1/4 ]. Using − log(1−x) ≥ x+ x2 , log(1−p) ≥ −2p,
2
and (1 − x) log 1−x
1−p ≤ (1 − x)(−x + 2p) ≤ −x + x + 2p, we have


I(x) − H(x) ≥ x 1 +


α
− O(pL3 ) ,
2L


H(x) ≤ x L − log L + log α − 1 + L−3/4 + O(pL2 ) .

Dividing yields
log L + 1 − log α + α2 + O(L−1/4 )
I(x)
1
1
log L + 2 − log 2 + O(L−1/4 )
≥ 1+ +
≥
1
+
+
,
H(x)
L
L2
L
L2
since minα>0

α
2 − log α


= 1 − log 2 is attained uniquely at α = 2.
18


Table 3: Complete five-term curvature and functional-inequality hierarchy on the uniform complete
graph Kn (λ1 = 1, Q(i, j) = 1/n for i ̸= j).
Exact / Asymptotic Law (n → ∞)

Quantity
Classical 2-LSI α2LSI (Kn )
Bakry–Émery κBE (Kn )
Entropic Ricci κEM (Kn )
Half-MLSI 12 ρ0 (Kn )
Ollivier–Ricci κOR (Kn )

1 − 2/n
1
∼
(n ≥ 3)
log(n − 1)
log n
1
1
+ (exact, all n ≥ 2)
2
n
log log n + 1 + o(1)
1
1
+
+
2
2 log n
2(log n)2
log log n + 2 − log 2 + o(1)
1
1
+
+
2
2 log n
2(log n)2
1 (exact, all n ≥ 2)

Reference
Diaconis–Saloff-Coste [2]
Prop. 6.2(a); EMT [4]
Theorems 1.1–1.2 (exact n ≥ 6532)
Lemma 6.1; Thm. 1.4(c); [6]
Prop. 6.2(b)

Combining all four regions proves (8). By Lemma 6.1, ρ0 (Kn ) = ρ0 (Ber(1/n)) for every n ≥ 2;
n+1+o(1)
subtracting 2κEM (Kn ) = 2κBer (1/n) = 1 + log1 n + log log
(from Theorem 1.2(b) and (5))
(log n)2
yields (9).
Proposition 6.2 (Five-term curvature hierarchy on Kn ). Under the λ1 = 1 normalization (Q(i, j) =
1/n for i ̸= j):
(a) The exact Bakry–Émery CD(κ, ∞) curvature of Kn is κBE (Kn ) = 12 + n1 = n+2
2n .
(b) The exact continuous-time Ollivier–Ricci (Lin–Lu–Yau) curvature of Kn with graph metric
d(x, y) = 1x̸=y is κOR (Kn ) = 1.
Hence, as n → ∞, the five canonical curvature and log-Sobolev constants of Kn are strictly ordered
at every asymptotic scale as summarized in Table 3.
1 P
1
2
2
Proof. (a) For any f ∈ Rn with f¯ = 0, Γ(f )(x) = 2n
y (fy − fx ) = 2 (Var(f ) + fx ), so
1 P
)(x). Since Lf = −f , Γ(f, Lf )(x) =
y Γ(f )(y) = Var(f ) and (LΓ(f ))(x) = Var(f ) − Γ(f
n

1
−Γ(f )(x), hence Γ2 (f )(x) = 2 (LΓ(f ))(x) − 2Γ(f, Lf )(x) = 12 (Var(f ) + Γ(f )(x)). Therefore

Γ2 (f )(x)
1
Var(f )
= +
.
Γ(f )(x)
2 Var(f ) + fx2
P
fx2
fx2
1
1
2
2
2
y̸=x fy = −fx , Var(f ) = n (fx +
y̸=x fy ) ≥ n (fx + n−1 ) = n−1 with
1
1
1
1
2 (f )(x)
equality iff f is a multiple of (n − 1, −1, . . . , −1). Thus inf f ΓΓ(f
)(x) = 2 + 1+(n−1) = 2 + n .
−t
(b) The heat kernel of L is Pt (x, z) = 1−en +e−t 1z=x . For x ̸= y, the W1 -distance with respect to the

By Cauchy–Schwarz on

P

discrete metric d(u, v) = 1u̸=v equals total variation distance W1 (δx Pt , δy Pt ) = dTV (δx Pt , δy Pt ) =
d
e−t , giving κOR (Kn ) = − dt
e−t = 1.
t=0

7

Machine Verification, Scope, and Open Problem

To cross-check all algebraic manipulations and high-precision enclosures, our companion MIT repository (https://github.com/lluiseriksson/entropic-ricci-complete-graph-potts) provides
a three-layer verification suite:
1. Standalone Init-only Lean 4.36.0 kernel (lean/Core.lean, lean/AuditAxioms.lean).
Compiled with lean -DwarningAsError=true with zero external imports (no Mathlib, no
Std), auditing 52 theorems in namespace EntropicRicciKn with ZERO_FORBIDDEN_AXIOMS
(zero sorryAx, zero Classical.choice, zero Lean.ofReduceBool). Table 4 maps the paper’s
algebraic lemmas to their formalized counterparts.
19


Table 4: Selected Lean 4.36.0 standalone Init-only theorems in lean/Core.lean (all 52 audited
with zero sorryAx, zero Classical.choice, zero Lean.ofReduceBool).
Paper Result

Formalized Lean 4 Theorem(s) in EntropicRicciKn

Lemma 3.1 & Theorem 1.1

log_mean_sum_of_partials, log_mean_euler_homogeneity,
bochner_euler_reduction
two_point_bernoulli_identity, lambertw_upper_simplification,
ber_optimality_identity, ber_eliminated_value
b_clique_lower_bound, amgm_square, rank1_variance_identity,
secant_sqrt_bound_34, secant_ZB_lower_bound
schur_1d_identity, schur_1d_ratq, schur_superadditive_list,
sym_pair_decoupling, phi_monotone_in_eps
supporting_line_integration, taylor_IL_algebraic_lemma,
rational_parameters_43_16, case3_IR_lhs_reduction,
case1_right_schur_denom
dipole_ratio_identity, dipole_deriv_numerator_identity,
dipole_deriv_neg_when_le_one, bakry_emery_kn_exact,
universal_lower_bound_beats_emt, potts_tensor_scaling

Theorem 1.1(a)–(b)
Lemma 4.1 (B-clique + secant)
Lemma 4.2 (Schur + ε-mono)
Lemmas 4.3–4.4

Theorem 1.3 & Prop. 6.2

2. AST-audited zero-float 160-digit interval certifier (src/certify_kn_curvature.py).
Passes static AST verification (PASS_ZERO_FLOAT, AST_VIOLATIONS=0; zero floating-point literals or float() calls, exclusively fractions.Fraction and mpmath.iv at 160 decimal digits).
Independently certifies p0 , n0 = 6532, pc , nc = 7, every row of Table 1, the Case 3 monotone
1 1
endpoints, the analytic cutoff nan = 800 plus all 22 monotone chain intervals on [ 800
, 7 ], the
1 1
sublevel-localization and derivative separation proving uniqueness of pc on [ 7 , 6 ], Table 2, all
Lambert-W enclosures, and 1 − log 2, producing deterministic certificate digest
CERT_SHA256 = e75e45b155d9a646e5959b8b4e7ed7310beaa8a1ffaa4aac72b188b0dd146b34.

3. Independent numerical pytest suite (tests/test_kn_curvature.py). Seven automated
tests (pytest -W error -v: 7/7 passed) checking the zero-float certifier, direct-versus-reduced
Bochner ratios on random asymmetric (Kn , π), the dipole-versus-step crossover and uniqueness
margin, exact Bakry–Émery 12 + n1 , Lambert-W enclosures, positivity of the B-clique rank-1
bound and signed Laplacian LE , and unconstrained optimization verifying Lemma 6.1 on
K3 –K6 .
Scope and transparency. Our Lean 4 kernel formalizes the exact rational and list-inductive
√
algebraic backbone of Theorems 1.1–1.4, while all transcendental calculus bounds (exp, log, ·,
Lambert W ) are proved analytically in Sections 3–6 (with all compact-interval steps of Theorem 1.2
explicitly tabulated in Table 1) and cross-certified via 160-digit zero-float interval arithmetic in
src/certify_kn_curvature.py.
Open Problem 7.1 (Complete Finite-n Characterization for 3 ≤ n ≤ 6531). Unconstrained
generalized-eigenvalue minimization of (2) on Kn for n ∈ {3, 4, 5, 6, 7, 8, 9, 10, 12, 16, 20} agrees
with min{κdip (n), κBer (1/n)} to 10−11 , and the un-decoupled Schur-complement matrix SA from
Lemma 4.1 remains empirically positive semidefinite at λ = λBer (1/n) all the way down to n = 7
(and on asymmetric (Kn , π) down to πmin = 0.148 < pc ). We conjecture that the exact formula
holds down to the crossover itself:
κEM (Kn ) =




1,

κ

(n),

dip


κ (1/n),
Ber

n = 2,
n ∈ {3, 4, 5, 6},
n ≥ 7.

Proving exact equality across 7 ≤ n ≤ 6531 (where the symmetric A × A decoupling (ψj − ψi )2 ≤
2ψi2 + 2ψj2 loses a factor of 2 near n = 7) and exact dipole optimality on K3 , K4 , K5 , K6 remains an
open problem.
20


References
[1] S. G. Bobkov and P. Tetali. Modified logarithmic Sobolev inequalities in discrete settings. J.
Theoret. Probab., 19(2):289–336, 2006.
[2] P. Diaconis and L. Saloff-Coste. Logarithmic Sobolev inequalities for finite Markov chains.
Ann. Appl. Probab., 6(3):695–750, 1996.
[3] M. Erbar and J. Maas. Ricci curvature of finite Markov chains via convexity of the entropy.
Arch. Ration. Mech. Anal., 206(3):997–1038, 2012.
[4] M. Erbar, J. Maas, and P. Tetali. Discrete Ricci curvature bounds for Bernoulli–Laplace and
random transposition models. Ann. Fac. Sci. Toulouse Math. (6), 24(4):781–800, 2015.
[5] M. Fathi and J. Maas. Entropic Ricci curvature bounds for discrete interacting systems. Ann.
Appl. Probab., 26(3):1774–1806, 2016.
[6] Y. Gu and Y. Polyanskiy. Non-linear log-Sobolev inequalities for the Potts semigroup and applications to reconstruction problems. Comm. Math. Phys., 404:769–831, 2023. (arXiv:2005.05444).
[7] J. Maas. Gradient flows of the entropy for finite Markov chains. J. Funct. Anal., 261(8):2250–
2292, 2011.
[8] A. Mielke. Geodesic convexity of the relative entropy in reversible Markov chains. Calc. Var.
Partial Differential Equations, 48(1–2):1–31, 2013.

21
