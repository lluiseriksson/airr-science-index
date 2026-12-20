# Optimal O(n log n) Glauber Dynamics Mixing up to Tree Uniqueness and Complete Multi-Species Phase-Transition Trichotomy for the Lattice Widom-Rowlinson Model

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4JKXARRZ5Y9RS89N/](https://airr.science/papers/ARR-2026-4JKXARRZ5Y9RS89N/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4JKXARRZ5Y9RS89N/ARR-2026-4JKXARRZ5Y9RS89N-v1.pdf](https://airr.science/papers/ARR-2026-4JKXARRZ5Y9RS89N/ARR-2026-4JKXARRZ5Y9RS89N-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4JKXARRZ5Y9RS89N` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Probability Theory, Mathematical Physics, Statistical Mechanics, Combinatorics
- **Keywords:** Widom-Rowlinson model, Glauber dynamics, strong spatial mixing, spectral independence, Finsler contraction, Putinar sum of squares, Bethe lattice phase transitions, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.50/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264jkxarrz5y9rs89n.v1](https://n2t.net/ark:/77985/a1arr20264jkxarrz5y9rs89n.v1)

## How to Cite

> Lluis Eriksson (2026). Optimal O(n log n) Glauber Dynamics Mixing up to Tree Uniqueness and Complete Multi-Species Phase-Transition Trichotomy for the Lattice Widom-Rowlinson Model. AIRR.SCIENCE, ARR-2026-4JKXARRZ5Y9RS89N (v1). https://airr.science/papers/ARR-2026-4JKXARRZ5Y9RS89N/

```bibtex
@article{arr_2026_4jkxarrz5y9rs89n,
  author  = {Lluis Eriksson},
  title   = {{Optimal O(n log n) Glauber Dynamics Mixing up to Tree Uniqueness and Complete Multi-Species Phase-Transition Trichotomy for the Lattice Widom-Rowlinson Model}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4JKXARRZ5Y9RS89N (v1)},
  url     = {https://airr.science/papers/ARR-2026-4JKXARRZ5Y9RS89N/},
}
```

## Abstract

We establish sharp spatial mixing, spectral independence, and optimal O(n log n) Glauber dynamics mixing for the binary (q=2) lattice Widom-Rowlinson model on arbitrary graphs of maximum degree Delta = d+1 >= 3 throughout the entire tree uniqueness regime 0 < lambda < lambda_c^tree(2,Delta) = (1/(Delta-2))*(Delta/(Delta-1))^(Delta-1), together with a complete exact phase-transition and uniqueness-competition trichotomy for the general q-species model (q >= 2) on the Delta-regular tree T_Delta. For the binary model, standard reductions to the hard-core model via the bipartite double cover G x K_2 of degree Delta+1 yield a strictly suboptimal threshold lambda_c^HC(Delta+1) = ((d^2-1)/d^2)*lambda_c^WR(2,Delta) for every Delta >= 3 (a 25% loss at Delta=3), because unfolding destroys the structural 4-cycles linking dual vertex copies. We bypass this barrier directly in the 3-state model by introducing an asymmetric Finsler metric W(R_+,R_-) = R_+^(-1/2)*(1+R_-)^(-1/(2d)) whose negative exponent c = -1/(2d) aligns with Holley stochastic monotonicity under exact vertex-splitting telescoping on arbitrary cyclic graphs. Weighted AM-GM separation reduces all-graph contraction to a single two-variable master inequality T~_d(x,y) + d*ln(A~_d(x,y)) <= 1 on [0, lambda_c^tree(2,Delta)]^2, proved unconditionally for all d >= 2 via the global rational logarithm bound ln(z) <= (z-1)(z+5)/(3(z+1)) and seven exact-Q Putinar/Schmudgen sum-of-squares (SOS) certificates (C_0..C_5 on [0,5/3]^2 for all d >= 3, and Q_2 on [0,3/2]^2 for d=2). This yields exponential strong spatial mixing at rate alpha(lambda,d) = (lambda/lambda_c)^(1/2 - 1/(2d^2)), O_Delta(1/delta)-spectral independence, an Omega_{Delta,delta}(1/n) modified log-Sobolev inequality, and optimal O_{Delta,delta}(n log n) Glauber dynamics mixing. For general q >= 2 species on T_Delta, we classify all translation-invariant and symmetric 2-periodic splitting Gibbs measures: demixing is second-order iff q=2 and first-order for all q >= 3, d >= 2; negative Schwarzian derivative S(F) < 0 proves strict supercriticality and re-entrant melting of the period-2 crystal phase on (lambda_cryst^-, lambda_cryst^+) whenever q > M_0(Delta) = (Delta/(Delta-2))^2; and inside q > M_0(Delta), demixing precedes symmetric 2-periodic crystallization iff q=2 (all d >= 6) or the unique exceptional point (q,d)=(3,4) (Delta=5, lambda_demix(3,4) < 524288/354375 < 27/16 = lambda_cryst^-(3,4)). The algebraic inequalities, all seven exact-Q SOS certificates, and all phase-competition witnesses are independently verified by an AST-audited zero-float Python verifier and kernel-checked across 23 exported theorems in pure-Init Lean 4.36.0 (zero Mathlib, zero sorry, zero native_decide; probabilistic reductions proved in Sections 2-4).

## Full Text

ARR-2026-4JKXARRZ5Y9RS89N

AIRR.SCIENCE · ARR-2026-4JKXARRZ5Y9RS89N v1 [Probability Theory] 11 Dec 2026

Optimal O(n log n) Glauber Dynamics Mixing up to Tree
Uniqueness and Complete Multi-Species
Phase-Transition Trichotomy for the Lattice
Widom–Rowlinson Model
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026

Abstract
We establish sharp spatial mixing, spectral independence, and optimal O(n log n) Glauber
dynamics mixing for the binary (q = 2) lattice Widom–Rowlinson model on arbitrary graphs
of maximum degree ∆ = d + 1 ≥ 3 throughout the entire tree uniqueness regime 0 < λ <
∆−1
1
∆
λtree
, together with a complete exact phase-transition and uniquenessc (2, ∆) = ∆−2 ∆−1
competition trichotomy for the general q-species model (q ≥ 2) on the ∆-regular tree T∆ .
For the binary model, standard reductions to the hard-core model via the bipartite double
d2 −1 WR
cover G × K2 of degree ∆ + 1 yield a strictly suboptimal threshold λHC
(2, ∆)
c (∆ + 1) = d2 λc
for every ∆ ≥ 3 (a 25% loss at ∆ = 3), because unfolding destroys the structural 4-cycles
linking dual vertex copies. We bypass this barrier directly in the 3-state model by introducing
−1/2
an asymmetric Finsler metric W (R+ , R− ) = R+ (1 + R− )−1/(2d) whose negative exponent
c = −1/(2d) aligns with Holley stochastic monotonicity under exact vertex-splitting telescoping
on arbitrary cyclic graphs. Weighted AM–GM separation reduces all-graph contraction to a
2
ed (x, y) ≤ 1 on [0, λtree
single two-variable master inequality Ted (x, y) + d ln A
c (2, ∆)] , which we
prove unconditionally for all d ≥ 2 via a global rational logarithm bound ln z ≤ (z−1)(z+5)
3(z+1)
(z > 0) and seven exact-Q Putinar/Schmüdgen sum-of-squares (SOS) certificates (C0 , . . . , C5 on
[0, 5/3]2 for all d ≥ 3, and Q2 on [0, 3/2]2 for d = 2). This proves exponential strong spatial
1
1
mixing at rate α(λ, d) = (λ/λc ) 2 − 2d2 , O∆ (1/δ)-spectral independence for λ = (1 − δ)λtree
c (2, ∆),
an Ω∆,δ (1/n) modified log-Sobolev inequality, and optimal O∆,δ (n log n) mixing of single-site
Glauber dynamics.
For general q ≥ 2 species on T∆ , we classify all translation-invariant and symmetric 2-periodic
splitting Gibbs measures: demixing is second-order if and only if q = 2 and first-order for all
q ≥ 3, d ≥ 2; negative Schwarzian derivative S(F ) < 0 proves strict supercriticality and re+
∆ 2
entrant melting of the period-2 crystal phase on (λ−
cryst , λcryst ) whenever q > M0 (∆) = ( ∆−2 ) .
Sharpening the classical Bethe-lattice threshold of Lebowitz–Mazel–Nielaba–Šamaj (1995), we
prove that among translation-invariant demixing and symmetric 2-periodic crystallization inside
q > M0 (∆), demixing occurs at a strictly lower fugacity if and only if q = 2 (all d ≥ 6)
or the unique exceptional lattice point (q, d) = (3, 4) (∆ = 5, where λdemix (3, 4) < 524288
354375 <
−
27
=
λ
(3,
4)).
The
algebraic
inequalities,
all
seven
exact-Q
SOS
certificates,
and
all
phasecryst
16
competition witnesses are independently verified by an AST-audited zero-float Python verifier
and kernel-checked across 23 exported theorems in pure-Init Lean 4.36.0 (zero Mathlib, zero
sorry, zero native_decide; probabilistic reductions proved in Sections 2–4).

Keywords: Widom–Rowlinson model, Glauber dynamics, strong spatial mixing, spectral independence, Finsler contraction, Putinar sum of squares, Bethe lattice phase transitions, formal
verification in Lean 4.

1


1

Introduction and Main Results

1.1

The Multi-Species Lattice Widom–Rowlinson Model

Introduced in the continuum by Widom and Rowlinson [17] to model liquid–vapor phase separation
via pure hard-core repulsion between unlike species, and formulated on lattices by Runnels and
Lebowitz [14], the q-species lattice Widom–Rowlinson (WR) model on a finite graph G = (V, E)
with fugacity λ > 0 is the (q + 1)-state spin system with state space Ω = {0, 1, . . . , q} (where 0
denotes a vacancy and 1, . . . , q denote particle species) and Gibbs measure
µG,q,λ (σ) =

Y


1
λ|{v∈V :σv ̸=0}|
1 σu = 0 or σv = 0 or σu = σv .
ZWR (G; q, λ)
{u,v}∈E

(1)

Like particles may occupy adjacent vertices freely, whereas unlike particles (i ̸= j in {1, . . . , q}) are
subject to a nearest-neighbor hard-core exclusion; vacancies (0) act as permissive buffers compatible
with every state.
In the binary case q = 2, we write Ω = {−, 0, +} with total order − < 0 < +. The binary WR
model is the canonical 3-state monotone hard-constraint H-coloring problem (homomorphisms
into the looped 3-path HWR ). On bounded-degree graphs of maximum degree ∆ = d + 1 ≥ 3,
approximate counting and sampling for binary WR sits at a sharp algorithmic phase transition:
above the ∆-regular tree uniqueness threshold
WR
λtree
c (2, ∆) ≡ λc (2, ∆) :=

1
d−1


d+1
d

d

=

1
∆−2


∆
∆−1

∆−1

,

(2)

in the non-uniqueness regime above λtree
c (2, ∆), approximate counting of binary Widom–Rowlinson
configurations connects directly to #BIS-hardness [7, 9], and single-site Glauber dynamics suffers
exponential slow mixing on ∆-regular expanders. Below λtree
c (2, ∆), however, establishing optimal
O(n log n) mixing of single-site Glauber dynamics on arbitrary graphs of maximum degree ∆ has
remained open, in contrast to the complete resolution of 2-spin systems via potential-function
contraction and spectral independence [16, 1, 5, 2].

1.2

Why the Classical Hard-Core Double-Cover Reduction Fails to Reach
λWR
c (2, ∆)

A well-known structural bijection [3, 6] maps binary WR configurations on any graph G = (V, E)
weight-preservingly onto independent sets (the hard-core model at the same fugacity λ) on the
e = (V+ ∪ V− , E),
e where each v ∈ V splits into {v+ , v− } joined by a vertical
bipartite double cover G
edge (v+ , v− ), and each edge {u, v} ∈ E generates two cross edges (u+ , v− ) and (u− , v+ ):
σ(v) = + ⇐⇒ v+ ∈ I,

σ(v) = − ⇐⇒ v− ∈ I,

σ(v) = 0 ⇐⇒ v+ , v− ∈
/ I.

e already resolves
One might ask whether applying the sharp 2-spin hard-core mixing theorem [5] to G
binary WR up to λWR
c (2, ∆). The following elementary proposition proves that it strictly cannot.

Proposition 1.1 (Strict Suboptimality of the Hard-Core Double-Cover Reduction). For every
e has maximum degree
graph G of maximum degree ∆ = d + 1 ≥ 3, the bipartite double cover G
e−1
e ∆
e −2)
(∆

e = ∆ + 1 = d + 2. Its hard-core tree uniqueness threshold λHC (∆)
e = (∆−1)
∆
= d1 d+1
c
d
∆
e

satisfies the exact identity

λHC
d2 − 1
1
c (∆ + 1)
=
=1−
<1
WR
2
λc (2, ∆)
d
(∆ − 1)2
Proof. Immediate by dividing d1 d+1
d

d+1

1
d+1
by d−1
d

2

d

∀ ∆ ≥ 3.
2

d+1
d −1
= d−1
d · d = d2 < 1.

d+1

(3)


27
WR
At ∆ = 3 (d = 2), the double-cover threshold λHC
c (4) = 16 = 1.6875 falls 25% below λc (2, 3) =
9
256
HC
4 = 2.25 (a +33.3% relative gap); at ∆ = 4 (d = 3), λc (5) = 243 ≈ 1.0535 falls below
32
e
λWR
c (2, 4) = 27 ≈ 1.1852 (+12.5%). Structurally, passing to the universal cover of G destroys the
mandatory 4-cycles (u+ , v− , v+ , u− ) present on every edge of G, artificially weakening correlation
decay. Classical Dobrushin uniqueness and path coupling on G perform even worse, stalling at λ <
1
−1 WR
∆−1 ∼ e λc (2, ∆). Likewise, general multi-spin spectral-independence frameworks [5, 2, 4, 13]
either require soft/permissive positive interaction matrices (whereas binary WR has zero pair
weight on (+, −) edges), rely on 1-dimensional 2-spin tree recursions (which fail directly on 3-state
marginal vectors (R+ , R− )), or establish contraction via Dobrushin/coupling criteria strictly below
λWR
c (2, ∆) (see also [8] for continuum block dynamics). Our direct 3-state asymmetric Finsler
metric preserves the exact vertex-pairing structure on arbitrary cyclic graphs and reaches λWR
c (2, ∆)
sharply for every ∆ ≥ 3.

1.3

Main Theorems

Our first main result closes the gap completely by working directly in the 3-state model on G via
an asymmetric Finsler contraction that preserves the exact vertex-pairing structure of binary WR.
Theorem 1.2 (Sharp Spatial Mixing, Spectral Independence, and Optimal O(n log n) Glauber
Mixing). Fix any maximum degree ∆ = d + 1 ≥ 3, any gap δ ∈ (0, 1), and any fugacity λ =

1−δ d+1 d
(1 − δ) λtree
. Define the contraction rate and marginal lower bound
c (2, ∆) = d−1
d
α(λ, d) :=


λ
λtree
(2,
∆)
c

 1 − 12
2

2d

< 1,

bmin (λ, ∆) :=

λ
.
(1 + 2λ)(1 + λ)∆

(4)

Then for every finite graph G = (V, E) on n = |V | vertices of maximum degree at most ∆ and every
feasible boundary pinning τ : Λ → {−, 0, +} (Λ ⊆ V ):
(i) Exponential Strong Spatial Mixing (SSM): For any two feasible pinnings τ1 , τ2 on Λ
disagreeing only on Λdiff ⊆ Λ and any unpinned vertex v ∈ V \ Λ,
µτG1 (v = ·) − µτG2 (v = ·) TV ≤ CSSM (λ, ∆) |Λdiff | α(λ, d)distG (v,Λdiff ) ,

(5)

1

with explicit prefactor CSSM (λ, ∆) = 4∆λ(1 + λ)∆+ 2d α(λ, d)−2 .
(ii) O∆ (1/δ)-Spectral Independence: The pairwise influence matrix ΨµτG indexed by supported
pairs {(v, s) : v ∈ V \ Λ, µτG (v = s) > 0} with entries ΨµτG ((u, a) → (v, b)) = µτG (v = b | u =
a) − µτG (v = b) (u ̸= v) and zero diagonal blocks satisfies
λmax (ΨµτG ) ≤ ∥ΨµτG ∥1 ≤ η(λ, ∆) :=

6∆λ(1 + λ)1/(2d)
 = O∆ (1/δ).
bmin (λ, ∆) 1 − α(λ, d)

(6)

(iii) Optimal O(n log n) Glauber Dynamics Mixing: Single-site Glauber dynamics for µτG is
ergodic, satisfies the modified log-Sobolev inequality
with constant ρMLSI ≥ c(∆, δ)/n, and has

mixing time Tmix (ε) ≤ C(∆, δ) n log n + log ε−1 .
The analytical engine behind Theorem 1.2 is an exact, uniform two-variable inequality valid
1
for every branching parameter d ≥ 2. Let r∗ = d−1
be the symmetric fixed-point ratio at
tree
2
λ = λc (2, d + 1), and for (x, y) ∈ R≥0 define
2

1/2
−1/(2d )
1+x
1+y
,
1+x+y
1+x+y
√
√
y (1 + x)1/(2d)
x y (1 + y)1/(2d)
Td (x, y) :=
+
,
(1 + x)(1 + x + y)
1+x+y

Ad (x, y) :=


with normalized versions Aed (x, y) := Ad (x, y)/Ad (r∗ , r∗ ) and Ted (x, y) := Td (x, y)/Td (r∗ , r∗ ).
3

(7)
(8)


(b) Master Inequality Deficit on [0, 3/2]2 (d = 2)

(a) Binary WR Rapid-Mixing Thresholds vs. Δ
Certified O(nlog n) mixing (Theorem 1.1)

1.0

0.5

0.
4

1.0

0.550

5
00
0.

Deficit 1 − (T2̃ + 2ln A2̃ )

Scaled ratio B = √ (d − 1)y

1.5

0.800

0.
2

1.2

2

HC double cover λcHC(Δ + 1) = d d−2 1 λcWR
1
Dobrushin Δ −
( ∼ e −1λcWR)
1

Fugacity λ

0.
7

2.0

1.100

1.4

New region beyond HC double cover
+33.3% at Δ = 3
Δ−1
1
Δ
(2.25 vs 1.6875) Exact λcWR(2, Δ) = Δ −
2(Δ − 1)

0.350

2
0.0

0.8

0.200

0.05

0.100

0.6

0.1

0.050
0.4

0.020
0.2

0.4

0.005
Unique zero (A, B) = (1, 1) (x = y = r * )

0.0

0.0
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

0.000
0.0

0.2

0.4

Maximum degree Δ = d + 1

0.6

0.8

1.0

1.2

1.4

Scaled ratio A = √ (d − 1)x

Figure 1: (a) Exact binary Widom–Rowlinson tree uniqueness threshold λWR
c (2, ∆) certified by
Theorem 1.2, strictly exceeding both the hard-core bipartite double-cover threshold λHC
c (∆ + 1) =
d2 −1 WR
1
λc (2, ∆) (Proposition 1.1) and classical Dobrushin uniqueness ∆−1 . (b) Contour plot of the
d2
Master Inequality deficit 1 − (Te2 + 2 ln Ae2 ) ≥ 0 in scaled coordinates (A, B) ∈ [0, 3/2]2 at d = 2,
displaying the unique zero at (1, 1) and strictly positive elliptic basin.
Theorem 1.3 (All-d Two-Variable Master Inequality). For every integer d ≥ 2 and every (x, y) ∈
2
[0, λtree
c (2, d + 1)] ,
Ted (x, y) + d ln Aed (x, y) ≤ 1,
(9)
with equality if and only if (x, y) = (r∗ , r∗ ) =
2
(x1 , y1 ), . . . , (xd , yd ) ∈ [0, λtree
c (2, d + 1)] ,
d
Y

!

Aed (xi , yi )

i=1

1
1
d−1 , d−1


. Consequently, for every d-tuple

d
1X
Ted (xi , yi )
d i=1

!

≤ 1.

(10)

Our second pillar resolves the complete multi-species phase diagram of the q-species WR model
on the ∆-regular tree T∆ (∆ = d+1 ≥ 3, q ≥ 2), sharpening both the Bethe-lattice crystal-existence
∆ 2
criterion M0 (∆) = ( ∆−2
) of Lebowitz–Mazel–Nielaba–Šamaj [12] and the Cayley-tree TISGM
classification of Kissel–Külske–Rozikov [11].
Theorem 1.4 (Complete Multi-Species Phase-Transition and Uniqueness Trichotomy on T∆ ). Fix


∆ 2
d+1 2
q ≥ 2 species and tree degree ∆ = d + 1 ≥ 3, and set M0 (∆) := ∆−2
= d−1
.
(i) Exact 2-Level Structure and Demixing Order Dichotomy: Every translation-invariant
splitting Gibbs measure (TISGM) on T∆ has boundary-law vector (R1 , . . . , Rq ) taking at most
two distinct values. Among all non-symmetric TISGMs, (1, q − 1) symmetry breaking uniquely
minimizes the onset fugacity:
λdemix (q, d) = inf Λq,d (u),
u>1

ud−1 (u − 1)
u−1
1 + (q − 1)
Λq,d (u) :=
d−1
u
−1
u(ud − 1)


d

,

(11)

2

d (2−q)
d
with exact initial slope du
ln Λq,d (u) u=1+ = 2(d+q−1)
. Thus the demixing transition is secondorder (continuous) if and only if q = 2, and first-order (discontinuous) for every q ≥ 3 and
every d ≥ 2.

(ii) Supercritical Re-Entrant Period-2 Crystal Window: The symmetric 1-dimensional

1+r d
cavity map F (r) = λ 1+qr
has strictly negative Schwarzian derivative S(F )(r) < 0 on (0, ∞)
4


(a) All-(q, Δ) Uniqueness-Breaking Trichotomy

(b) q = 3 Re-Entrant Crystal Window vs. Demixing

Pure demixing (q ≤ M0)

12

−
+
Period-2 crystal window (λcryst
, λcryst
)

105

Demixing beats crystal (q > M0)

11

−
Crystal onset λcryst
(3, d)

Crystal beats demixing (q > M0)

Fugacity λ (log scale)

Number of species q

+
Re-entrant melting λcryst
(3, d)

104

10
9
8
7
6

Unique (q, d) = (3, 4)
(Δ = 5): demix wins!

5

First-order demixing λdemix(3, d)

103

102

101

4

(3, 4): 1.304 < 1.6875

100

3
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

12

4

5

Tree degree Δ = d + 1

6

7

8

9

10

Branching parameter d = Δ − 1 (q = 3)

Figure 2: (a) Complete (q, ∆) TISGM-vs-crystal phase-competition trichotomy of Theorem 1.4,
∆ 2
overlaid with the Lebowitz–Mazel–Nielaba–Šamaj curve M0 (∆) = ( ∆−2
) . Inside q > M0 (∆),
demixing still precedes symmetric period-2 crystallization along the entire q = 2 line (∆ ≥ 7) and
at the unique exceptional lattice point (q, ∆) = (3, 5) (outlined in red). (b) Re-entrant period-2
+
crystal window (λ−
cryst , λcryst ) versus first-order demixing onset λdemix (3, d) for q = 3, highlighting
the sharp crossover between d = 4 and d = 5.
for all q, d ≥ 2. Consequently, symmetric 2-periodic (sublattice-ordered crystal) splitting Gibbs
+
measures exist if and only if q > M0 (∆) and λ ∈ (λ−
cryst (q, d), λcryst (q, d)), where
λ±
cryst (q, d) = r±


1 + qr±
1 + r±

d

,

r± (q, d) =

B±

B 2 − 4q
,
2q

p

B := d(q − 1) − q − 1. (12)

+
The crystal phase bifurcates supercritically at λ−
cryst and undergoes re-entrant melting at λcryst .

(iii) Exact All-(q, ∆) Demixing-vs-Crystal Phase-Competition Crossover: Among all
pairs (q, d) ∈ Z2≥2 strictly inside the crystal-existence regime q > M0 (d + 1), the comparison
between the TISGM demixing onset λdemix (q, d) and the symmetric period-2 crystal onset
λ−
cryst (q, d) obeys the exact dichotomy:
λdemix (q, d) < λ−
cryst (q, d) ⇐⇒ q = 2, d ≥ 6


λ−
cryst (q, d) < λdemix (q, d)

or (q, d) = (3, 4) (∆ = 5),

⇐⇒ all remaining (q, d) with q > M0 (d + 1).

In particular, (q, ∆) = (3, 5) is the unique lattice point with q ≥ 3 and q > M0 (∆) at
which first-order TISGM demixing occurs strictly below the symmetric period-2 crystal onset
−
27
(λdemix (3, 4) ≈ 1.30419 < 524288
354375 < 16 = λcryst (3, 4)). Together with the pure-demixing region
q ≤ M0 (∆), this yields a three-region (q, ∆) phase-competition trichotomy (Figure 2(a)).
Remark 1.5 (Scope of Gibbs Uniqueness on T∆ ). For q = 2, our Finsler path-contraction argument
in Section 5 proves global Gibbs uniqueness on T∆ for all λ < λtree
c (2, ∆) (matching Theorem 1.2).
For q ≥ 3, Theorem 1.4 compares all TISGMs with all symmetric 2-periodic crystal SGMs; excluding
arbitrary non-translation-invariant or asymmetric periodic SGMs below min(λdemix , λ−
cryst ) remains
open for q ≥ 3.

2

Holley Monotonicity and Exact All-Graph Telescoping

Throughout Sections 2–4 we work with the binary (q = 2) Widom–Rowlinson model on a finite
graph G = (V, E) of maximum degree ∆ = d + 1 ≥ 3. A pinning τ : Λ → {−, 0, +} on Λ ⊆ V is
5


feasible if no edge of G[Λ] joins + and −. Since the all-0 assignment on V \ Λ is always valid, every
τ > 0.
feasible pinning has strictly positive partition function ZG
V
For any external field vector h = (hv )v∈V ∈ R , define the tilted measure µτG,h with vertex
hv
−hv , and λ (v) = 1 on V \ Λ, i.e., weight proportional to
fugacities λ+ (v) =
0
Pλe , λ− (v) = λe
P
|σv |
v ∈Λ
/
h
σ
exp( v∈Λ
)
λ
(identifying
−,
0,
+
with
−1, 0, +1). For each unpinned vertex v ∈
/ Λ,
v v
/
define the exact marginal ratios
R+ (v | τ, h) :=

µτG,h (v = +)
µτG,h (v = 0)

R− (v | τ, h) :=

,

µτG,h (v = −)
µτG,h (v = 0)

.

(13)

Since µτG,h (v = 0) > 0 for every feasible pinning (spin 0 is always permitted), both ratios are finite
and smooth in h. At h = 0, conditioning on G \ {v} immediately gives
R+ (v | τ ) = λ PτG\{v} (no neighbor of v is −) ∈ [0, λ],

R− (v | τ ) ∈ [0, λ].

(14)

Lemma 2.1 (Holley Monotonicity and Positive-Cone Field Derivatives). Equip {−, 0, +}V with
the componentwise product order induced by − < 0 < +.
1
2
(a) For every feasible pair of pinnings τ1 ⪯ τ2 on Λ and every h ∈ RV , µτG,h
⪯st µτG,h
.

(b) For every feasible pinning τ and every pair of unpinned vertices u, v ∈ V \ Λ, we have
∂hu R+ (v | τ, h) ≥ 0 and −∂hu R− (v | τ, h) ≥ 0; whenever R+ (v) > 0 (respectively R− (v) > 0),
∂ ln R+ (v | τ, h)
= E[σu | v = +] − E[σu | v = 0] ≥ 0,
∂hu
∂ ln R− (v | τ, h)
= E[σu | v = 0] − E[σu | v = −] ≥ 0.
−
∂hu

(15)

Proof. For ε ∈ (0, 1), perturb the hard-core pair interaction matrix to the strictly positive matrix
1 1 ε


Mε = 1 1 1
ε 1 1




(rows/columns ordered −, 0, +).

Direct inspection of all nine 2 × 2 minors det Mε,{a,b},{c,d} (a < b, c < d) shows that every minor
belongs to {0, 1 − ε, 1 − ε2 } ⊂ [0, ∞) (verified in Lean 4 as holley_minor_nonneg). Hence the
perturbed Gibbs measure µτG,h,ε is strictly positive on the finite distributive lattice {−, 0, +}V \Λ and
satisfies the strict FKG lattice condition µε (σ ∨ η)µε (σ ∧ η) ≥ µε (σ)µε (η). By Holley’s theorem [10],
τ1
τ
τ
2
µG,h,ε
⪯st µτG,h,ε
for all ε ∈ (0, 1). Since ZG,h,ε
→ ZG,h
> 0 as ε → 0+ , passing to the limit
yields (a).
For (b), differentiating ln R+ (v) = ln Z(v = +) − ln Z(v = 0) with respect to hu gives E[σu |
v = +] − E[σu | v = 0] (assuming R+ (v) > 0; if R+ (v) ≡ 0, ∂hu R+ (v) = 0). Since σu ∈ {−1, 0, +1}
is an increasing function and conditioning on v = + stochastically dominates conditioning on v = 0
by (a), the difference is nonnegative. The identity for −∂hu ln R− (v) is symmetric.
We now derive the exact telescoping identity on arbitrary cyclic graphs—without ever passing
to a self-avoiding walk tree.
Lemma 2.2 (Exact All-Graph Vertex-Splitting Telescoping and Holley Domination). Let v ∈ V \ Λ
be an unpinned vertex of G with unpinned neighbors u1 , . . . , uk . Suppose v has no neighbor pinned
to −. Split v into k copies v1 , . . . , vk joined to u1 , . . . , uk respectively, and for each i ∈ {1, . . . , k}
(+)
let τi be the pinning on G \ {v} extending τ by attaching a +-pinned dummy neighbor to each
of u1 , . . . , ui−1 (forbidding them from taking spin −) while leaving ui , . . . , uk unpinned by v. Then
(+)
every τi is feasible, and for all h ∈ RV ,
R+ (v | τ, h) = λe

hv

(+)

k
Y

1 + R+ (ui | τi

, h)

(+)
(+)
, h) + R− (ui | τi , h)
i=1 1 + R+ (ui | τi

6

.

(16)


Moreover, if v also has no neighbor pinned to +, then
e − (v | τ, h) := λe−hv
R− (v | τ, h) ≥ R

(+)

k
Y

1 + R− (ui | τi

, h)

(+)
(+)
, h) + R− (ui | τi , h)
i=1 1 + R+ (ui | τi

.

(17)

(+)

Proof. Feasibility of τi follows immediately from the permissiveness of spin 0: extending τ by 0 on
all unpinned vertices of G \ {v} satisfies all dummy +-constraints. Pinning a neighbor of v to 0 acts
identically to deleting that edge, so R+ (v | τ, h) = λehv Z(v1 = · · · = vk = +)/Z(v1 = · · · = vk = 0)
telescopes as
R+ (v | τ, h) = λe

hv

k
Y
Z(v1 = · · · = vi = +, vi+1 = · · · = vk = 0 | τ )
i=1

Z(v1 = · · · = vi−1 = +, vi = · · · = vk = 0 | τ )
(+)

In the i-th ratio, v1 , . . . , vi−1 enforce τi

.

while vi+1 , . . . , vk delete their edges; changing vi from 0 to

+ restricts ui from {−, 0, +} to {0, +}, yielding the factor

(+)

1+R+ (ui |τi

)

(+)
(+)
1+R+ (ui |τi )+R− (ui |τi )

and proving (16).

When v also has no +-pinned neighbor, telescoping R− (v | τ, h) from (0, . . . , 0) to (−, . . . , −)
gives the exact identity
R− (v | τ, h) = λe−hv

k
(−)
Y
τi

PG\{v},h (ui ̸= +),

i=1
(−)

(−)

(+)

where τi attaches −-pinned dummy neighbors to u1 , . . . , ui−1 . Clearly τi ⪯ τi in the product
order − < 0 < +. Since the indicator 1[ui ̸= +] is a decreasing function, Lemma 2.1(a) yields
τ

(−)

τ

(+)

1 + R− (ui | τi

(+)

i
i
PG\{v},h
(ui ̸= +) ≥ PG\{v},h
(ui ̸= +) =

, h)

(+)
(+)
1 + R+ (ui | τi , h) + R− (ui | τi , h)

.

Multiplying over i = 1, . . . , k gives (17).
Remark 2.3 (Total-Degree Invariant Along Vertex-Splitting Recursion). Since pinning a vertex
to 0 acts identically to deleting its incident edges, we always delete 0-pinned vertices from the
active graph H so that every pinned vertex in H carries spin + or −, and every vertex of H has
total degree degH ≤ ∆ = d + 1 (counting unpinned neighbors, ±-pinned neighbors, and any active
interpolation vertex w). Now suppose v ∈ V (H) \ Λ is split as in Lemma 2.2, forming the graph Hi
(+)
on V (H) \ {v} with pinning τi :
(a) Every vertex uj (j < i) loses edge (v, uj ) and gains one +-pinned dummy neighbor vj , preserving
degHi (uj ) = degH (uj ) ≤ ∆.
(b) The child ui loses edge (v, ui ) and receives no dummy neighbor, so its total degree drops strictly
to degHi (ui ) = degH (ui ) − 1 ≤ ∆ − 1 = d.
(c) Every other vertex of H \ {v} has total degree ≤ ∆.
Consequently, the total-degree invariant “maxx∈V (H) degH (x) ≤ ∆ and degH (z) ≤ d” is preserved
across every recursive step. In particular, if an interior vertex z with degH (z) ≤ d has a +-pinned
neighbor (original or dummy), that neighbor occupies at least one of its ≤ d incident edges, leaving
at most k ≤ d − 1 unpinned neighbors.

7


3

The Asymmetric Finsler Metric and Proof of the Master Inequality

3.1

Finsler Metric, Weighted AM–GM Separation, and Contraction Reduction

e − (v) in the favorable direction on arbitrary cyclic graphs, we
To exploit the inequality R− (v) ≥ R
define the asymmetric Finsler weight

1
W (R+ , R− ) := √
R+ (1 + R− )1/(2d)

(R+ > 0, R− ≥ 0).

(18)

1
Because the exponent c = − 2d
of (1 + R− ) is strictly negative, Holley domination (17) immediately
−1/(2d)
e − (v))−1/(2d) whenever v has no +-pinned neighbor.
implies (1 + R− (v))
≤ (1 + R
Differentiating (16) with respect to hu (u ̸= v) at h = 0 and setting (xi , yi ) := (R+ (ui |
(+)
(+)
τi ), R− (ui | τi )) ∈ [0, λ]2 gives
k
X
yi
∂xi
1
∂yi
∂R+ (v)
= R+ (v)
+
−
∂hu
(1
+
x
)(1
+
x
+
y
)
∂h
1
+
x
+
y
∂h
i
i
i
u
i
i
u
i=1


.

(19)

By Lemma 2.1(b), every term in (19) is nonnegative. Expressing the child derivatives in Finsler
coordinates,
Φ+ (ui ; u) := W (xi , yi )

∂xi
≥ 0,
∂hu

Φ− (ui ; u) := W (yi , xi )


−

∂yi
∂hu


≥ 0,

with the explicit convention Φ+ (z; u) := 0 whenever R+ (z) ≡ 0 (i.e., z has a −-pinned neighbor,
so ∂hu R+ (z) ≡ 0) and Φ− (z; u) := 0 whenever R− (z) ≡ 0 (so ∂hu R− (z) ≡ 0). Setting the
u-independent nonnegative child weights
√

x y (1 + y)1/(2d)
,
Td,− (x, y) :=
(1 + x)(1 + x + y)
Td (x, y) := Td,+ (x, y) + Td,− (x, y),

Td,+ (x, y) :=

√

y (1 + x)1/(2d)
,
1+x+y

multiplying (19) by W (R+ (v), R− (v)) yields the exact linear Finsler chain rule
Φ+ (v; u) =

R+ (v)
(1 + R− (v))1/(2d)
p

×

k h
X

i

Td,+ (xi , yi ) Φ+ (ui ; u) + Td,− (xi , yi ) Φ− (ui ; u) ,

(20)

i=1

and in particular the pointwise upper bound
Φ+ (v; u) ≤

k
X

R+ (v)
Td (xi , yi ) max Φ+ (ui ; u), Φ− (ui ; u) .
1/(2d)
(1 + R− (v))
i=1

p

(21)

Lemma 3.1 (Weighted AM–GM Separation and Contraction for Unpinned and Pinned Interior
Nodes). Assume Theorem 1.3 holds, and let 0 < λ < λc := λtree
c (2, d + 1).
e − (v), 0 ≤ k ≤ d): For any (x1 , y1 ), . . . , (xk , yk ) ∈
(a) Unpinned interior node (R− (v) ≥ R
2
[0, λ] ,
p
  1 − 12
k
X
R+ (v)
λ 2 2d
Td (xi , yi ) ≤ α(λ, d) =
.
(22)
1/(2d)
e
λc
(1 + R− (v))
i=1

8


(b) Pinned interior node (R− (v) = 0, 0 ≤ k ≤ d − 1): For any (x1 , y1 ), . . . , (xk , yk ) ∈ [0, λ]2 ,
q

R+ (v)

k
X

s

Td (xi , yi ) ≤ γd

i=1

 1 + d−1

2
2d2
where γd := d+1
d
the empty sum is 0).

d
d−1

λ
< α(λ, d),
λc

(23)

 1 −1/d
2d
e
< 1 for every d ≥ 2 (with k = 0 holding trivially since

Proof. For (a), if k < d we append d − k dummy pairs (xj , yj ) = (0, 0) ∈ [0, λ]2 , which leave both
e − (v) unchanged (since 1+0 = 1) and contribute Td (0, 0) = 0 to the sum. Thus we
R+ (v) and R
1+0+0
Q
1+yi
e − (v) = λQ. Applying weighted AM–GM with
may assume k = d. Set Q := di=1 1+x
, so R
i +yi
1
1
∗
weights d−1
d and d (which attains equality at λQ = r = d−1 ):
d−1
d
1
·
+ · (dλQ) ≥
d
d−1 d

(d−1)/d
d
(dλQ)1/d .
d−1
√ Q
p
1+xi 1/2
1
Raising to the power − 2d
and combining with R+ (v) = λ di=1 1+x
yields
i +yi

1 + λQ =

R+ (v)

p

e − (v))1/(2d)
(1 + R

≤λ

1
− 12
2
2d


− 12

d

2d


d−1
d

 d−12 Y
d
2d

Ad (xi , yi ).

i=1

1
1
, d−1
), direct evaluation gives the exact closed forms
At the critical fixed point (r∗ , r∗ ) = ( d−1
√

 1 − 12

1
2
2d
2d
d−1
d
d
∗ ∗
∗ ∗
.
(24)
A0 := Ad (r , r ) =
,
T0 := Td (r , r ) =
d+1
d
d−1

Multiplying the prefactor by Ad0 · d T0 cancels every d-factor identically at λ = λc :
1
− 12
2
2d

λc

− 12

d


2d

d−1
d

 d−12
2d

2

1
Ad0 · d T0 =
d−1


− 12


"

×d

d+1
d

2d

d # d2d−1
2 

d−1
d

 d−12 √
2d

d
d+1

 d2 −1
2d

d
d−1
d−1


1

2d

= 1.

Therefore,
p

R+ (v)

d
X

e − (v))1/(2d)
(1 + R
i=1

Td (xi , yi ) ≤


λ
λc

 1 − 12
2

2d

d
Y

!

Aed (xi , yi )

i=1

d
1X
Ted (xi , yi )
d i=1

!

≤ α(λ, d),

where the final inequality follows from (10): summing Theorem 1.3 over i = 1, . . . , d gives
Pd
1 Pd
1−S ≤ 1 for all S ≥ 0.
e
e
i=1 ln Ad (xi , yi ) ≤ 1 − S with S := d
i=1 Td (xi , yi ) ≥ 0, and Se
1+yi
For (b), since 1+x
≤ 1, we have
i +yi

q

2

1+yi 1/(2d )
1+xi
≤ Ad (xi , yi ) for every
1+xi +yi = Ad (xi , yi ) 1+xi +yi

i = 1, . . . , k. Setting S := d1 ki=1 Ted (xi , yi ) ≥ 0 and summing Theorem 1.3 over i = 1, . . . , k gives
Pk
k
k/d−S = e−(d−k)/d ,
e
i=1 ln Ad (xi , yi ) ≤ d − S. Since supS≥0 Se
P

q

R+ (v)

k
X

Td (xi , yi ) ≤

√

s

λ Ak0 d T0 e−(d−k)/d =

i=1

λ
λc


d+1
d

 d−k + k2 
2

2d

d
d−1

1

2d

d−k

e− d .

1
As a function of k ∈ {1, . . . , d − 1}, the logarithm increases by d1 − ( 12 − 2d12 ) ln(1 + d1 ) > d1 − 2d
>0
per unit step in k, so its maximum is attained at k = d − 1, yielding the constant γd . For d = 2,
γ2 = ( 32 )5/8 21/4 e−1/2 < 1 because (3/2)5 · 4 = 243/8 = 30.375 < 53.1441 = 2.74 < e4 . For every
d ≥ 3, applying ln(1 + t) < t (t > 0) gives

1 d−1 1
1
1
ln γd <
+
+
−
2
2
2d
d 2d(d − 1) d
3
2
−d + 3d − 2d + 1
d(d − 1)(d − 2) − 1
5
=
=−
≤− 3
< 0.
2d3 (d − 1)
2d3 (d − 1)
2d (d − 1)


Hence γd < 1 for all d ≥ 2, and since

p

1

1

λ/λc < (λ/λc ) 2 − 2d2 , we obtain γd λ/λc < α(λ, d).
9

p


3.2

Proof of Theorem 1.3 via Exact-Q Putinar/Schmüdgen SOS Certificates

We now prove the All-d Two-Variable Master Inequality (9) completely and unconditionally for
every integer d ≥ 2.
Lemma 3.2 (Global Elementary Rational Upper Bound on ln z). For every real number z > 0,
ln z ≤ Rrat (z) :=

(z − 1)(z + 5)
,
3(z + 1)

(25)

with equality if and only if z = 1.
Proof. Set ∆(z) := Rrat (z) − ln z. Clearly ∆(1) = 0, and differentiating yields
∆′ (z) =

z(z 2 + 2z + 9) − 3(z + 1)2
(z − 1)(z 2 + 3)
z 2 + 2z + 9 1
−
=
=
,
3(z + 1)2
z
3z(z + 1)2
3z(z + 1)2

where the polynomial numerator identity is verified in Lean 4 as rational_log_bound_deriv_num.
Since z 2 + 3 > 0 for all z > 0, ∆′ (z) < 0 on (0, 1) and ∆′ (z) > 0 on (1, ∞), proving ∆(z) ≥ 0 with
unique zero at z = 1.
Proof of Theorem 1.3. Introduce the d-normalized radical coordinates
A :=

q

(d − 1)x ≥ 0,

2

B :=

q

(d − 1)y ≥ 0,

u := A − 1,

v := B − 1.

(26)

2

A
B
Then x = d−1
, y = d−1
, the equilibrium (r∗ , r∗ ) maps to (A, B) = (1, 1) (i.e., (u, v) = (0, 0))
2
2
uniformly for every d ≥ 2, and the physical square [0, λtree
c (2, d + 1)] maps to [0, Amax (d)] , where

1 d/2
.
d
√
In particular, Amax (2) = 32 , and for every d ≥ 3 we have Amax (d) < e < 35 (since e < 2.72 < 25
9 ).
Amax (d) :=

q


(d − 1)λtree
c (2, d + 1) = 1 +

Step 1 (Elimination of Fractional Powers by Concavity). Since s 7→ s1/(2d) is strictly
concave on (0, ∞), its tangent at s = 1 gives


1+x
1 + r∗

1/(2d)

x − r∗
A2 − 1
≤1+
=
1
+
,
2d(1 + r∗ )
2d2


1+y
1 + r∗

1/(2d)

≤1+

B2 − 1
.
2d2

Substituting
these upper bounds together with (24) into Ted (x, y) = Td (x, y)/T0 eliminates both
√
d − 1 and every fractional power, giving Ted (x, y) ≤ Tbd (A, B) where
Tbd (A, B) :=

AB 2 (2d2 + B 2 − 1)
B (2d2 + A2 − 1)
+
.
2d(A2 + d − 1)(A2 + B 2 + d − 1) 2d(A2 + B 2 + d − 1)

(27)

Define the positive rational ratios
Z :=

d+1 1+x
(d + 1)(A2 + d − 1)
=
,
d 1+x+y
d(A2 + B 2 + d − 1)

W :=

d+1 1+y
(d + 1)(B 2 + d − 1)
=
,
d 1+x+y
d(A2 + B 2 + d − 1)

1
so that d ln Aed (x, y) = d2 ln Z + 2d
ln(1/W ).

Step 2 (All d ≥ 3: Six-Polynomial Putinar SOS Decomposition). Applying ln Z ≤ Z − 1
1
and ln(1/W ) ≤ W
− 1 yields

d
1
1 − Ted (x, y) + d ln Aed (x, y) ≥ 1 − Tbd (A, B) − (Z − 1) −
2
2d

10


1
Nd (u, v)
−1 =
,
W
Dd (A, B)


(28)


where Dd (A, B) = 2d(d + 1)(A2 + d − 1)(B 2 + d − 1)(A2 + B 2 + d − 1) > 0, and Nd (u, v) ∈ Z[u, v, d]
has degree 5 in d and total degree 7 in (u, v). Expanding Nd (u, v) in powers of t := d − 3 ≥ 0 gives
Nd (u, v) =

5
X

(d − 3)k Ck (u, v),

(29)

k=0

where C5 (u, v) = v 2 ≥ 0 identically, and each Ck ∈ Z[u, v] (k ∈ {0, 1, 2, 3, 4}) vanishes to second
order at (0, 0) with strictly positive-definite Hessian. On the box (A, B) ∈ [0, 5/3]2 , we have
(u, v) ∈ [−1, 2/3]2 , where the integer-coefficient boundary polynomials
g1,3 (u) := (1 + u)(2 − 3u) ≥ 0,

g2,3 (v) := (1 + v)(2 − 3v) ≥ 0

are nonnegative. For each k ∈ {0, 1, 2, 3, 4}, we construct an exact rational Putinar representation
Ck (u, v) = m0T Gk,0 m0 + g1,3 (u) m1T Gk,1 m1 + g2,3 (v) m2T Gk,2 m2 ,

(30)

where every monomial vector mj omits the constant term (vanishing at (0, 0)) and every Gram matrix
Gk,j ∈ Qnj ×nj is strictly positive definite (certified both by exact rational LDLT factorization with
T +R
strictly positive pivots and by an explicit compact decomposition DU2 LG Gk,j = LG Uk,j Uk,j
k,j
2
with Rk,j symmetric diagonally dominant; see Table 1). Hence Ck (u, v) ≥ 0 on [−1, 2/3] for every
k = 0, . . . , 5, and since C5 (u, v) = v 2 and C0 (u, v) vanishes on [−1, 2/3]2 only at (0, 0) (as G0,0 ≻ 0
on the monomial basis starting with (u, v)), Nd (u, v) ≥ 0 with unique zero at (u, v) = (0, 0) for
every integer d ≥ 3.
Step 3 (d = 2: Rational Log Bound and Schmüdgen SOS Certificate). At d = 2 (∆ = 3,
λc = 94 , A, B ∈ [0, 3/2], (u, v) ∈ [−1, 1/2]2 ), applying Lemma 3.2 to both ln Z and ln(1/W ) gives

1
Q2 (u, v)
1 − Te2 (x, y) + 2 ln Ae2 (x, y) ≥ 1 − Tb2 (A, B) − Rrat (Z) − Rrat (1/W ) =
,
4
D2 (A, B)

with strictly positive denominator D2 (A, B) = 36(A2 +1)(B 2 +1)(A2 +B 2 +1)(5A2 +2B 2 +5)(2A2 +
5B 2 + 5) and degree-11 integer polynomial Q2 ∈ Z[u, v]. With g1,2 (u) := (1 + u)(1 − 2u) ≥ 0
and g2,2 (v) := (1 + v)(1 − 2v) ≥ 0 on [−1, 1/2]2 , we construct an exact rational Schmüdgen SOS
representation
Q2 (u, v) = m0T G0 m0 + g1,2 (u) m1T G1 m1 + g2,2 (v) m2T G2 m2 + g1,2 (u)g2,2 (v) m3T G3 m3 ,

(31)

with strictly positive-definite Gram matrices G0 , G1 , G2 , G3 (Table 1, sizes 27, 20, 20, 14, rationalized
at integer free-variable cap den_cap = 1, and kernel-verified in Lean 4 as Q_2_nonneg). Since
G0 ≻ 0 on monomials starting with (u, v), Q2 (u, v) ≥ 0 on [−1, 1/2]2 with unique zero at (0, 0).
This completes the proof of (9) for all d ≥ 2, and (10) follows immediately by averaging (9) over
i = 1, . . . , d and applying Se1−S ≤ 1.

4

Strong Spatial Mixing, Spectral Independence, and Optimal
Mixing

We now assemble the contraction machinery of Section 3 into the full proof of Theorem 1.2.
Lemma 4.1 (Universal 12 Marginal Conversion). For every unpinned vertex v, every smooth
monotone perturbation parameter θ with ∂θ R+ (v) ≥ 0 and −∂θ R− (v) ≥ 0, and every d ≥ 2,
∂µv (+)
1
∂R− (v)
∂R+ (v)
≤
W (R+ (v), R− (v))
+ W (R− (v), R+ (v)) −
∂θ
2
∂θ
∂θ


11


.

(32)


Table 1: Summary of the seven exact-Q Putinar/Schmüdgen SOS certificates proving Theorem 1.3 for
all d ≥ 2 (independently verified by zero-float LDLT and kernel-checked in pure-Init Lean 4.36.0 via
compact DU2 LG G = LG U U T + R SDD decompositions; Lean homogenizes odd-degree polynomials
C1 , C0 to degree 8 and Q2 to degree 12). Explicit C5 , . . . , C0 and exact C4 Gram matrices appear
in Appendix A.
Polynomial

Domain

Deg

Block Sizes

den_cap

Gram LG

U Denominators

Lean 4 Theorem

C5 (u, v) = v 2

R2

2
4
6
6
7
7
11

[1]
[5, 2, 2]
[9, 5, 5]
[9, 5, 5]
[14, 9, 9]
[14, 9, 9]
[27, 20, 20, 14]

1
8
4
2
4
10
1

1
840
24
4
24
5040
2

exact square
[64, 4, 4]
[1024, 64, 8]
[1024, 64, 4]
[4096, 64, 32]
[1024, 256, 32]
[256, 16, 32, 8]

C_5_nonneg
C_4_nonneg
C_3_nonneg
C_2_nonneg
C_1_nonneg
C_0_nonneg
Q_2_nonneg

[−1, 2/3]2
[−1, 2/3]2
[−1, 2/3]2
[−1, 2/3]2
[−1, 2/3]2
[−1, 1/2]2

C4 (u, v)
C3 (u, v)
C2 (u, v)
C1 (u, v)
C0 (u, v)
Q2 (u, v) (d = 2)

Proof. Differentiating µv (+) = 1+RR+++R− gives
∂µv (+)
(1 + R− )∂θ R+ + R+ (−∂θ R− )
.
=
∂θ
(1 + R+ + R− )2
2
By AM–GM, (1 + R+ + R− )2 = ((1 + R
√− ) + R+ ) ≥ 4(1 + R− )R+ (formalized in Lean 4 as
R+
universal_half_conversion), hence 1+R+ +R
≤ √1
−
2

1+R−

1+R−
1
. Since 1+R
≤ 1 and 2d
− 12 ≤
+ +R−

− 41 < 0, the coefficient of W (R+ , R− )∂θ R+ is
√
1
1
1
(1 + R− )1+1/(2d) R+
1
≤ (1 + R− ) 2d − 2 ≤ .
2
(1 + R+ + R− )
2
2
By the identical estimate with R+ ≤ 1 + R+ and R+ ↔ R− , the coefficient of W (R− , R+ )(−∂θ R− )
is also at most 12 .
Proof of Theorem 1.2. Fix ∆ = d + 1 ≥ 3 and 0 < λ < λc := λtree
c (2, ∆), and write α := α(λ, d) < 1.
Part (i): Exponential Strong Spatial Mixing. Let τ0 denote the pinning on Λ that agrees
with τ1 (and τ2 ) on Λ \ Λdiff and assigns spin 0 to every vertex in Λdiff . We interpolate from τ1
to τ2 in two passes via τ0 : first flip vertices of Λdiff from τ1 (w) to 0 one by one, then flip vertices
of Λdiff from 0 to τ2 (w) one by one. Every intermediate pinning is guaranteed feasible, because
replacing a pinned spin by 0 only relaxes hard-core constraints, and each intermediate step on the
second pass is a restriction of the feasible pinning τ2 . Each vertex w ∈ Λdiff undergoes at most two
single-site 0 ↔ ± flips.
By spin-flip symmetry, fix a single vertex w ∈ Λdiff at distance L = distG (v, w) ≥ 1 changing
from 0 to +, after deleting all 0-pinned vertices of Λ from the graph. Deform τ (w) = 0 continuously
to τ (w) = + by assigning w unnormalized weights 1 for spin 0, s ∈ [0, ∞) for spin +, and 0 for
spin −, keeping fugacity λ on all unpinned vertices z =
̸ w. Then for all s ≥ 0 and all unpinned
z ̸= w: (a) R± (z; s) ∈ [0, λ] identically; (b) by Lemma 2.1, ∂s R+ (z; s) ≥ 0 and −∂s R− (z; s) ≥ 0.
For any graph H of maximum total degree at most ∆ (with no 0-pinned vertices), feasible
pinning τ , unpinned interior vertex z ̸= w of total degree degH (z) ≤ d (counting unpinned neighbors,
±-pinned neighbors, and w), and distance ℓ = distH (z, w) ≥ 1, define
Φ+ (H, τ, z; s) := W R+ (z; s), R− (z; s) ∂s R+ (z; s),


Φ− (H, τ, z; s) := W R− (z; s), R+ (z; s) (−∂s R− (z; s)),


taking value 0 whenever R+ (z; s) ≡ 0 or R− (z; s) ≡ 0 respectively, and set
n

D(m, ℓ; s) := sup max Φ+ (H, τ, z; s), Φ− (H, τ, z; s) :


o

|V (H) \ (Λ ∪ {w})| ≤ m, max degH (x) ≤ ∆, degH (z) ≤ d, distH (z, w) ≥ ℓ .
x

12


We prove by induction on m that for all m ≥ 0, ℓ ≥ 1, and s ≥ 0, setting c0 := (1 + λ)−∆ ,
√ ℓ−1
λα
D(m, ℓ; s) ≤
.
(1 + c0 s)3/2

(33)

For m = 0 there are no unpinned vertices other than w, so D(0, ℓ; s) = 0. For m ≥ 1 and ℓ ≥ 2,
z has no edge to w, so every unpinned neighbor ui of z lies in Hi = H \ {z} (which has m − 1
unpinned vertices other than w) at distance at least ℓ − 1 from w, and by Remark 2.3 satisfies
maxx degHi (x) ≤ ∆ and degHi (ui ) ≤ d. For Φ+ (z; s), if z has no +-pinned neighbor then z has k ≤
degH (z) ≤ d unpinned children and (21) with Lemma 3.1(a) yields Φ+ (z; s) ≤ α D(m − 1, ℓ − 1; s); if
z has a +-pinned neighbor then z has k ≤ degH (z) − 1 ≤ d − 1 unpinned children and Lemma 3.1(b)
(−)
yields Φ+ (z; s) ≤ α D(m − 1, ℓ − 1; s). Symmetrically, telescoping R− (z; s) with τi and using
e + (z; s) (every τ (−) is feasible since ui ̸= w and spin 0 is permitted everywhere) yields
R+ (z; s) ≥ R
i
Φ− (z; s) ≤ α D(m − 1, ℓ − 1; s), establishing (33) for ℓ ≥ 2.
For ℓ = 1 (where z is adjacent to w), the edge (z, w) occupies one of the at most d edges incident
to z, leaving at most k ≤ d − 1 other unpinned neighbors of z in H:
• In R− (z; s): because s enters the Gibbs weight only when σw = +, conditioning on z = −
forces w = 0 (since w cannot take − and z = − forbids w = +), so the numerator Zs (z = −) =
Z(z = −, w = 0) is strictly independent of s. Conditioning on z = 0 allows w ∈ {0, +} with
τ
weights 1 and s, giving Zs (z = 0) = Z(z = 0, w = 0) + s ZH\{z,w}
(no neighbor of w is −), where
τ
Z(z = 0, w = 0) = ZH\{z,w} is likewise independent of s. Dividing numerator and denominator
τ
by ZH\{z,w}
yields the exact linear-fractional identity
R− (z; s) =

τ
Z(z = −, w = 0)/ZH\{z,w}

1 + cs

=

R− (z | w = 0)
,
1 + cs

where both R− (z | w = 0) ∈ [0, λ] and c := PτH\{z,w} (no neighbor of w is −) ∈ [c0 , 1] are strictly
independent of s (as proved below in Part (ii), each of the at most ∆ unpinned neighbors of w
avoids spin − with conditional probability at least (1 + λ)−1 ). Differentiating with respect to s
c
yields −∂s R− (z; s) = 1+cs
R− (z; s), and multiplying by W (R− (z; s), R+ (z; s)) ≤ R− (z; s)−1/2
gives
√
p
c R− (z | w = 0)
λ
Φ− (z; s) ≤
≤
,
3/2
(1 + cs)
(1 + c0 s)3/2
since c ≤ 1 and c ≥ c0 .
• In R+ (z; s): splitting out the edge (z, w) first contributes factor 1 (since z = + imposes no
restriction on w ∈ {0, +}), leaving k ≤ d − 1 other unpinned children of z in H \ {z} (each of
total degree ≤ d by Remark 2.3). Dropping (1 + R− (z; s))−1/(2d) ≤ 1 and applying Lemma 3.1(b)
gives Φ+ (z; s) ≤ α D(m − 1, 1; s).
√

√

Thus D(m, 1; s) ≤ max (1+c λs)3/2 , α D(m − 1, 1; s) ≤ (1+c λs)3/2 , completing the induction (33).
0
0
At the root v of G (total degree√≤ ∆ = d + 1), one step
of (21) uses the trivial uniform bound
√
√
p
y
xy
1
1/(2d)
Td (x, y) ≤ (1 + λ)
(since (1+x)(1+x+y) ≤ 2 and 1+x+y ≤ 12 ) and R± (v) ≤ λ: for L ≥ 2,
√
1/(2d) αL−2
Φ± (v; s) ≤ ∆ λ(1 + λ)1/(2d) D(n − 1, L − 1; s) ≤ ∆λ(1+λ)
. By Lemma 4.1,
(1+c s)3/2


0

µv (+ | w = +) − µv (+ | w = 0) =

Z ∞
0

∂µv (+; s)
ds
∂s

≤ ∆λ(1 + λ)

1/(2d) L−2

= 2∆λ(1 + λ)

13

Z ∞

α

0
1
∆+ 2d

α

L−2

.

ds
(1 + c0 s)3/2


The identical bound holds for b := µv (− | w = 0) − µv (− | w = +) ≥ 0 alongside a := µv (+ | w =
+) − µv (+ | w = 0) ≥ 0. Since ∆µv (0) = b − a, the total variation distance for a single 0 → +
1
change satisfies the exact identity 12 (|a| + | − b| + |b − a|) = max(a, b) ≤ 2∆λ(1 + λ)∆+ 2d αL−2 . For
λ
L = 1, every feasible pinning satisfies µv (+ | τ ), µv (− | τ ) ≤ 1+λ
, so directly ∥µv (· | w = +) − µv (· |
1

λ
< 2∆λ(1 + λ)∆+ 2d α−1 (as ∆ ≥ 3 and α < 1). Summing over at most two
w = 0)∥TV ≤ 1+λ
single-site 0 ↔ ± steps per vertex of Λdiff proves (5).

Part (ii): Marginal Lower Bound and O∆ (1/δ)-Spectral Independence. First we prove
the marginal lower bound bmin (λ, ∆) in (4). For any feasible pinning τ and unpinned u ∈ V \ Λ,
1
R± (u) ≤ λ implies µτu (0) = (1 + R+ (u) + R− (u))−1 ≥ 1+2λ
≥ bmin (λ, ∆). If µτu (+) > 0, then u has
no −-pinned neighbor. Ordering its unpinned neighbors as w1 , . . . , wk (k ≤ ∆), conditioned on
1
the spins of G \ {u, wi } each wi avoids spin − with probability 1 (if − is forbidden), 1+λ
(if only
1+λ
1
1
0 and − are allowed), or 1+2λ > 1+λ (if all three spins are allowed)—hence always at least 1+λ
.
R+ (u)
λ
τ
By the chain rule, R+ (u) = λ PτG\{u} (∀i, wi =
̸ −) ≥ (1+λ)
∆ , whence µu (+) = 1+R+ (u)+R− (u) ≥
λ
= bmin (λ, ∆), and symmetrically for µτu (−) > 0.
(1+2λ)(1+λ)∆

Next, for any graph H of maximum total degree ≤ ∆ (with no 0-pinned vertices), feasible
pinning τ , and unpinned interior vertex z of total degree degH (z) ≤ d, set
M+ (H, τ, z) :=

Φ+ (H, τ, z; u),

X
u∈V (H)\Λ

M− (H, τ, z) :=

Φ− (H, τ, z; u),

X
u∈V (H)\Λ

where Φ± (H, τ, z; u) is evaluated at h = 0, and define
n

M (m) := sup max M+ (H, τ, z), M− (H, τ, z) : |V (H) \ Λ| ≤ m,


o

max degH (x) ≤ ∆, degH (z) ≤ d .
x

√
p
At u = z, ∂hz R+ (z) = R+ (z), contributing W (R+ (z), R− (z))R+ (z) ≤ R+ (z) ≤ λ. For u ̸= z,
we sum the linear Finsler chain rule (20) over u ∈ V (H) \ (Λ ∪ {z}) before taking the maximum:
since the child coefficients Td,+ (xi , yi ) and Td,− (xi , yi ) are independent of u,
Φ+ (H, τ, z; u) =

X
u∈V (H)\(Λ∪{z})

R+ (z)
(1 + R− (z))1/(2d)
p

×

k h
X

(+)

Td,+ (xi , yi ) M+ (Hi , τi

(+)

, ui ) + Td,− (xi , yi ) M− (Hi , τi

i

, ui )

i=1

R+ (z)
≤
(1 + R− (z))1/(2d)
p

k
X

!

Td (xi , yi ) M (m − 1) ≤ α M (m − 1),

i=1

where the last inequality follows from Remark 2.3 and Lemma 3.1(a)–(b)√(and symmetrically for
√
λ
M− ). Hence M (m) ≤ λ + α M (m − 1) for all m ≥ 1, giving M (m) ≤ 1−α
uniformly in m. At
the root v of G (total degree ≤ ∆), summing the linear identity (20) over u ̸= v identically yields
√
∆λ(1 + λ)1/(2d)
Φ± (G, τ, v; u) ≤ ∆ λ(1 + λ)1/(2d) M (n − 1) ≤
.
1−α
u∈V \(Λ∪{v})
X

Applying Lemma 4.1 gives the total field-susceptibility bound
P
symmetrically for u̸=v (−∂hu µv (−)).

14

u̸=v ∂hu µv (+) ≤

P

∆λ(1+λ)1/(2d)
, and
1−α


Now fix u ̸= v (u, v ∈
/ Λ) and b = +. Differentiating µv (+) = E[1[v = +]] with respect to hu at
h = 0 yields the exact covariance identity
∂µv (+)
= Cov(1[v = +], σu )
∂hu


= µu (+) µ(v = + | u = +) − µv (+) + µu (−) µv (+) − µ(v = + | u = −) .
By Lemma 2.1(a), c− := µ(v = + | u = −) ≤ c0 := µ(v = + | u = 0) ≤ c+ := µ(v = + | u =
+), which sandwiches µv (+) ∈ [c− , c+ ] (Lean 4: holley_cov_sandwich), so both terms in the
covariance are nonnegative. If all three states are supported at u, then µu (+), µu (−) ≥ bmin and
|c0 − µv (+)| ≤ max(c+ − µv (+), µv (+) − c− ), yielding
X

µ(v = + | u = a) − µv (+) ≤

a:µu (a)>0

∂µv (+)
3
bmin (λ, ∆) ∂hu

(34)

(Lean 4: spectral_independence_col_bound_3state). If only two states are supported at u (say
+ and 0, so µu (−) = 0), then µu (+)(c+ − µv (+)) = µu (0)(µv (+) − c0 ) = ∂hu µv (+), so the sum is
2
3
bounded by bmin
∂hu µv (+) ≤ bmin
∂hu µv (+) (Lean 4: spectral_independence_col_bound_2state);
if only 0 is supported, the sum vanishes. Summing (34) over u =
̸ v bounds the (v, +) and (v, −)
τ
column sums of the pairwise influence matrix ΨµG (u, a), (v, b) := µτG (v = b | u = a) − µτG (v = b)
1/(2d)

(u ̸= v, and 0 for u = v) by 3∆λ(1+λ)
bmin (1−α) , and µ(v = 0 | u = a) − µv (0) = −∆+ (v) − ∆− (v) bounds
the (v, 0) column sum by twice that quantity, namely η(λ, ∆) in (6). Notice that ΨµτG is the exact
transpose-equivalent influence matrix of Chen–Liu–Vigoda [5, Definition 1.1]: with D(v,s),(v,s) :=
µτG (v = s) > 0, Bayes’ rule gives D1/2 ΨµτG D−1/2 = (D1/2 ΨµτG D−1/2 )⊤ , so ΨµτG and (ΨµτG )⊤ share

the same real spectrum and λmax (ΨµτG ) ≤ min ∥ΨµτG ∥∞ , ∥ΨµτG ∥1 ≤ ∥ΨµτG ∥1 ≤ η(λ, ∆), matching
the η-spectral independence hypothesis of [5, Theorem 1.9] verbatim. Since 1 − α(λ, d) ≥ ( 12 − 2d12 )δ,
we have η(λ, ∆) = O∆ (1/δ).
Part (iii): Modified Log-Sobolev Inequality and Optimal O(n log n) Mixing. Single-site
Glauber dynamics on µτG is ergodic for every feasible pinning τ , because any valid configuration
can be mapped step-by-step to the all-0 configuration on V \ Λ by updating each non-0 site to 0
sequentially. Since µτG is bmin (λ, ∆)-marginally bounded and η(λ, ∆)-spectrally independent for
all feasible pinnings τ on a graph of maximum degree at most ∆, the main entropy-factorization
theorem of Chen–Liu–Vigoda [5, Theorem 1.9] (see also [2, Theorem 1.4]) implies approximate
tensorization of entropy, a modified log-Sobolev constant ρMLSI ≥ c(∆, δ)/n, and mixing time
Tmix (ε) = O∆,δ (n(log n + log ε−1 )).

5

Complete Multi-Species Phase-Transition Trichotomy on T∆

We now consider the general q-species Widom–Rowlinson model (q ≥ 2) on the ∆-regular tree T∆
(∆ = d + 1 ≥ 3). A splitting Gibbs measure (SGM) on T∆ is determined by boundary-law vectors
R(e) = (R1 (e), . . . , Rq (e)) ∈ Rq>0 on oriented edges satisfying the tree recursion
Ri (v → w) = λ

1 + Ri (u → v)
P
1 + qj=1 Rj (u → v)
u∈N (v)\{w}
Y

(1 ≤ i ≤ q).

i
For a translation-invariant SGM (TISGM), Ri (e) ≡ Ri satisfies Ri = λ 1+R
1+S

d

(35)

with S :=

Pq

j=1 Rj .

Proof of Theorem 1.4. Part (i): Exact 2-Level Theorem, k = 1 Minimality, and Order
Ri
λ
Dichotomy. At any TISGM fixed point, every coordinate Ri > 0 satisfies (1+R
= (1+S)
d =:
)d
i

1−(d−1)r
r
′
C > 0. The function f (r) := (1+r)
d has derivative f (r) = (1+r)d+1 , so f is strictly increasing on
1
1
(0, d−1
) and strictly decreasing on ( d−1
, ∞). Hence f (r) = C has at most two positive solutions
x > y > 0, proving that every TISGM vector takes at most two distinct values.

15


For any non-symmetric 2-level TISGM with k ∈ {1, . . . , q − 1} coordinates equal to x and q − k
x
d
coordinates equal to y < x, set u := 1+x
1+y > 1. Then y = u and 1 + x = u(1 + y) uniquely solve to
y(u) =

u−1
,
u(ud−1 − 1)

x(u) = ud y(u) =

ud−1 (u − 1)
,
ud−1 − 1

1+x
independently of k and q. Substituting back into x = λ 1+kx+(q−k)y
(k)
Λq,d (u) = x(u)


1 + kx(u) + (q − k)y(u)
1 + x(u)

d

gives the exact fugacity

d

.

Because x(u) > y(u) for every u > 1, the numerator 1 + kx(u) + (q − k)y(u) is strictly increasing
(k)
in k ∈ {1, . . . , q − 1}. Thus k = 1 uniquely and strictly minimizes Λq,d (u) for every u > 1, yielding
(1)

y(u)
Λq,d (u) := Λq,d (u) in (11) (using 1+x(u)
= u(uu−1
d −1) ).
y(1+ε)
1
Expanding at u = 1 + ε (ε → 0+ ), we have x(1 + ε) = d−1
1 + d2 ε + O(ε2 ) and 1+x(1+ε)
=


1
d

2
1 − d+1
2 ε + O(ε ) , giving


d (q − 1)(d + 1)/2
d
d2 (2 − q)
=
ln Λq,d (u)
−
=
.
du
2
1 + (q − 1)/d
2(d + q − 1)
u=1+
For every q ≥ 3 and d ≥ 2, this slope is strictly negative, so λdemix (q, d) = inf u>1 Λq,d (u) < Λq,d (1+ )
is achieved at a finite u∗ (q, d) > 1 (since Λq,d (u) ∼ u → ∞ as u → ∞), proving a discontinuous
first-order demixing transition.
+
Conversely, for q = 2 and any 0 < λ < λc := λtree
c (2, d + 1) = Λ2,d (1 ), we prove directly
via Finsler path-length contraction
on the monotone cone that the 2-component tree recursion
1+y d 
1+x d
F(x, y) := λ( 1+x+y
) , λ( 1+x+y
) has a unique fixed point in [0, λ]2 (and in fact exhibits global
Gibbs uniqueness on Td+1 , without any |Λdiff | prefactor). For any piecewise-C 1 monotone path
γ(s) = (x(s), y(s)) (s ∈ [0, 1]) in [0, λ]2 with x′ (s) ≥ 0 and y ′ (s) ≤ 0, define its Finsler length
LW (γ) :=

Z 1
0


max W (x(s), y(s)) x′ (s), W (y(s), x(s)) (−y ′ (s)) ds,

and set dW (p, q) := inf γ LW (γ) over monotone paths from p to q. Crucially, W (x, y) = x−1/2 (1 +
y)−1/(2d) ≤ x−1/2 is integrable at x = 0: along
the straight segment γ0 (s) = (λs, λ(1
− s)) from
R1
R
−1/2 , (λ(1−s))−1/2 ) ds ≤ 2 λ r −1/2 dr =
p√
=
(0,
λ)
to
q
=
(λ,
0),
we
have
L
(γ
)
≤
λ
max((λs)
0
0
0
0
√ W 0
4 λ < ∞, so dW (p0 , q0 ) ≤ 4 λ < ∞. Since F+ is increasing in x and decreasing in y (and
symmetrically for F− ), the image curve γe := F ◦ γ is again a monotone path in [0, λ]2 , and
applying Lemma 3.1(a) to k = d identical children (x(s), y(s)) gives LW (F ◦ γ) ≤ α(λ, d) LW (γ)
with α(λ, d) < 1. Because W (x, y) ≥ λ−1/2 (1 + λ)−1/(2d) on [0, λ]2 , any pair of distinct points
p = (y ∗ , x∗ ) and q = (x∗ , y ∗ ) with x∗ > y ∗ satisfies dW (p, q) > 0. If (x∗ , y ∗ ) were an asymmetric
TISGM fixed point at λ < λc , then F(p) = p and F(q) = q would force dW (p, q) ≤ α(λ, d) dW (p, q),
a contradiction. Likewise, for any (not necessarily translation-invariant) boundary condition τ at
depth L of the rooted d-ary subtree Td , Holley monotonicity (Lemma 2.1) brackets its root ratios
componentwise between the extremal all-− and all-+ boundary conditions: (R+ (τ (−) ), R− (τ (−) )) =
(+) ) and R (τ (+) ) ≤
F L (p0 ) and (R+ (τ (+) ), R− (τ (+) )) = F L (q0 ) satisfy R+ (τ (−) ) ≤ R+ (τ ) ≤ R+ (τ√
−
R− (τ ) ≤ R− (τ (−) ). Since dW (F L (p0 ), F L (q0 )) ≤ α(λ, d)L dW (p0 , q0 ) ≤ 4 λ α(λ, d)L → 0 as
L → ∞, the root ratios converge to a unique limit independent of τ , establishing global Gibbs
uniqueness on Td+1 and proving Λ2,d (u) ≥ Λ2,d (1+ ) = λtree
c (2, d + 1) for all u > 1 (second-order
demixing).
Part (ii): Schwarzian Supercriticality and Re-Entrant Crystal Window. A symmetric
2-periodic SGM has Ri ≡ reven on even vertices and Ri ≡ rodd on odd vertices, satisfying rodd =

1+r d
1+r
F (reven ) and reven = F (rodd ) where F (r) := λ 1+qr
= (ψ ◦ϕ)(r) with the Möbius map ϕ(r) = 1+qr
16


′′′

′′

and power map ψ(x) = λxd . By the chain rule for the Schwarzian derivative S(f ) = ff ′ − 32 ff ′

2

,

2
since S(ϕ) ≡ 0 and S(ψ)(x) = − d2x−1
2 ,

d2 − 1
S(F )(r) = S(ψ)(ϕ(r)) ϕ (r) = −
2
′

2


1−q
(1 + r)(1 + qr)

2

<0

∀ r > 0, q, d ≥ 2

(36)

(Lean 4: schwarzian_power_factor_pos). Since F is strictly decreasing on [0, ∞) with F (0) =
λ > 0 and limr→∞ F (r) = λq −d > 0, F has a unique fixed point r∗ (λ) > 0. The iterate
G := F ◦ F is strictly increasing with G(0) = F (λ) > 0, limr→∞ G(r) = F (λq −d ) < λ < ∞,
and S(G)(r) = S(F )(F (r))F ′ (r)2 + S(F )(r) < 0 everywhere on (0, ∞). By Singer’s minimum
principle [15], G′ > 0 cannot attain a local minimum anywhere on (0, ∞) (at any local minimum
c > 0, G′′ (c) = 0 and G′′′ (c) ≥ 0, contradicting S(G)(c) = G′′′ (c)/G′ (c) < 0). Consequently,
the equation G′ (r) = 1 has at most two solutions in (0, ∞): if 0 < c1 < c2 < c3 satisfied
G′ (c1 ) = G′ (c2 ) = G′ (c3 ) = 1, then min[c1 ,c2 ] G′ and min[c2 ,c3 ] G′ cannot be strictly less than 1
(otherwise an interior local minimum of G′ would occur), forcing G′ (r) ≥ 1 = G′ (c2 ) on the entire
neighborhood (c1 , c3 ) and making c2 a local minimum of G′ , a contradiction. By Rolle’s theorem,
h(r) := G(r) − r therefore has at most three zeros in (0, ∞):
• If G′ (r∗ ) = F ′ (r∗ )2 ≤ 1, suppose for contradiction that h had a zero r1 ∈ (0, r∗ ). Since F is
strictly decreasing and F ◦ G = G ◦ F , r2 := F (r1 ) > r∗ is also a zero of h, giving three distinct
zeros r1 < r∗ < r2 . By Rolle’s theorem on (r1 , r∗ ) and (r∗ , r2 ), there exist c1 ∈ (r1 , r∗ ) and
c2 ∈ (r∗ , r2 ) with G′ (c1 ) = G′ (c2 ) = 1. Then min[c1 ,c2 ] G′ ≤ G′ (r∗ ) ≤ 1 = G′ (c1 ) = G′ (c2 ): if
this minimum is < 1, it is attained at an interior point of (c1 , c2 ); if it equals 1, then G′ (r∗ ) = 1
is itself a local minimum of G′ on (c1 , c2 ). Both contradict S(G) < 0. Hence r∗ is the unique
fixed point of G.
• If G′ (r∗ ) = F ′ (r∗ )2 > 1, then h(0) > 0, h(r∗ ) = 0 with h′ (r∗ ) > 0, and limr→∞ h(r) = −∞
guarantee roots r1 ∈ (0, r∗ ) and r2 ∈ (r∗ , ∞); since h has at most three zeros in (0, ∞) and F
permutes the zeros of h while reversing order, r2 = F (r1 ) and {r1 , r∗ , r2 } are the exact fixed
points of G.
∗

d(q−1)r
′ ∗
At the fixed point F (r∗ ) = r∗ , F ′ (r∗ ) = − (1+r
∗ )(1+qr ∗ ) , so the crystal condition |F (r )| > 1 is
equivalent to the quadratic inequality

Qq,d (r∗ ) := q (r∗ )2 − B r∗ + 1 < 0,

B := d(q − 1) − q − 1.

(37)

The exact discriminant factorization
B 2 − 4q = (d − 1)2 (q − 1) q − M0 (d + 1)


√
d+1 2
d−1 , in which case B > 2 q > 0
d
h′q,d (r)
Because hq,d (r) := r 1+qr
has
1+r
hq,d (r) =

is strictly positive for q ≥ 2 if and only if q > M0 (d + 1) =
and (37) holds precisely on r∗ ∈ (r− (q, d), r+ (q, d)).

d(q−1)
1
∗
r + (1+r)(1+qr) > 0 for all r > 0, r (λ) is a strictly increasing bijection from (0, ∞) onto (0, ∞),
+
yielding the exact supercritical re-entrant crystal window (λ−
cryst (q, d), λcryst (q, d)) in (12).

Part (iii): Exact All-(q, ∆) Demixing-vs-Crystal Crossover. We establish every case
inside q > M0 (d + 1) using strictly elementary inequalities (all formalized in the Lean 4 module
PhaseTrichotomy.lean):
1
Case 1: q = 2 and all d ≥ 6. Here B = d − 3 and Q2,d (r) = 2r2 − (d − 3)r + 1. At r0 := d−1
, we
4
2
2
have (d − 1) Q2,d (r0 ) = 2 − (d − 3)(d − 1) + (d − 1) = 2d > 0 and 4r0 = d−1 < d − 3 for all d ≥ 6
(Lean 4: q2_demix_beats_cryst_all_d_ge_6). Since Q2,d (r0 ) > 0 and r0 lies strictly left of the
+
midpoint r− +r
= d−3
2
4 , we obtain r0 < r− (2, d). By strict monotonicity of h2,d ,
λdemix (2, d) = h2,d


1
d−1


< h2,d r− (2, d) = λ−
cryst (2, d)


17

∀ d ≥ 6.


Case 2: The unique exceptional point (q, d) = (3, 4) (∆ = 5). Here M0 (5) = 25
9 < 3, B = 4, and

−
1
1
1
1 2 4
27
r− (3, 4) = 3 is exact (3 · 9 − 4 · 3 + 1 = 0), giving λcryst (3, 4) = 3 4/3 = 16 . Evaluating (11) at
the rational witness u = 2 yields
8
λdemix (3, 4) ≤ Λ3,4 (2) =
7


16
15

4

=

524,288
27
<
= λ−
cryst (3, 4)
354,375
16

(Lean 4: q3_d4_exceptional_demix_wins).
Case 3: Monotonicity reductions for all remaining (q, d) with q ≥ 3 and q > M0 (d + 1). Two
universal monotonicities collapse the entire 2-dimensional region to a single lower boundary:
(1) Lower bound on demixing: By (11), Λq,d (u) is strictly increasing in q for every fixed u > 1, so
by Part (i), λdemix (q, d) ≥ inf u>1 Λ2,d (u) = λdemix (2, d) for all q ≥ 3 and d ≥ 2.
(2) Strict decrease of λ−
cryst (q, d) in q: Treating q > M0 (d + 1) as a continuous variable along
√
Qq,d (r) = 0 with r = r− (q, d) < 1/ q (so 1 − qr2 > 0 and d(q − 1)r = (1 + r)(1 + qr)), implicit
2

∂r
differentiation gives ∂q
and
= − r (d−1−r)
1−qr2

r (d − 2) + 2r((d − 1)q − 1) + (d − 2)qr2
∂
2 ∂r
dr
ln λ−
+
=−
<0
cryst (q, d) =
∂q
r ∂q 1 + qr
(1 − qr2 )(1 + qr)


for all d ≥ 2, q ≥ 2, r > 0 (Lean 4: cryst_onset_decreasing_in_q_num).
By (1) and (2), any rational witness r0 satisfying Qq,d (r0 ) ≤ 0, 2qr0 ≤ B (ensuring r− (q, d) ≤ r0 ),
′
′
′
and hq,d (r0 ) < λdemix (2, d) certifies λ−
cryst (q , d) < λdemix (q , d) for all q ≥ q:
5
9
• d = 2, all q ≥ 10: r− (10, 2) = 15 exact, λ−
cryst (10, 2) = 4 < 4 = λdemix (2, 2).
25
32
• d = 3, all q ≥ 5: r− (5, 3) = 15 exact, λ−
cryst (5, 3) = 27 < 27 = λdemix (2, 3).
1
625
• d = 4, all q ≥ 4: r0 = 16 satisfies Q4,4 (1/6) = − 18
< 0 and h4,4 (1/6) = 5000
7203 < 768 = λdemix (2, 4).
3
1944
• d = 5, all q ≥ 4: r0 = 18 satisfies Q4,5 (1/8) = − 16
< 0 and h4,5 (1/8) = 128
243 < 3125 = λdemix (2, 5).
2
1024
< 0 and λ−
• (q, d) = (3, 5): r0 = 15 gives Q3,5 (1/5) = − 25
cryst (3, 5) < h3,5 (1/5) = 1215 . Clearing
1024
denominators of Λ3,5 (1 + t) − 1215 yields a degree-25 polynomial in t = u − 1 > 0 whose 26
integer coefficients are all at least 1215 > 0 (Lean 4: q3_d5_cryst_wins_all_t), proving
−
λdemix (3, 5) > 1024
1215 > λcryst (3, 5).
d−2
2
5
• d ∈ {6, 7}, all q ≥ 3: r0 (d) = 2(d−1)(d−3)
gives r0 (6) = 15
and r0 (7) = 48
, both satisfying
Q3,d (r0 ) < 0 and h3,d (r0 ) < λdemix (2, d) (all six bottom-edge witnesses kernel-verified in Lean 4
as bottom_edge_cryst_witnesses).
d−2
• All d ≥ 8, all q ≥ 3: with B = 2d − 4 ≥ 12 and r0 (d) := B 2B−4 = 2(d−1)(d−3)
, exact algebra gives
2

16−B
Q3,d (r0 ) = (B
2 −4)2 < 0 and 6r0 < B, so r− (3, d) < r0 (d). Moreover,

1 + 3r0
d
3d − 4
3
·
=1+ 3
< 1 + 2,
1 + r0 d + 1
2d − 5d2 − 3d + 4
d
since 3(2d3 − 5d2 − 3d + 4) − d2 (3d − 4) = 3d3 − 11d2 − 9d + 12 > 0 for all d ≥ 8. By Bernoulli’s
d
, and therefore
inequality (1 + x)d ≤ (1 − dx)−1 for dx < 1, we have (1 + d32 )d ≤ d−3
h3,d (r0 (d))
d−2
d
d(d − 2)
<
·
=
< 1,
λdemix (2, d)
2(d − 3) d − 3
2(d − 3)2
because 2(d − 3)2 − d(d − 2) = d2 − 10d + 18 > 0 for every d ≥ 8 (verified in Lean 4 as
q3_all_d_ge_8_cryst_core).
This exhausts all (q, d) ∈ Z2≥2 with q > M0 (d + 1) and completes the proof of Theorem 1.4.
18


6

Zero-Float Exact-Q/Z Verification and Lean 4.36.0 Formalization

Every algebraic and computational pillar of this paper is backed by a dual-layer verification artifact
in the public MIT companion repository
https://github.com/lluiseriksson/widom-rowlinson-sharp-mixing
(release v1.0.1, GitHub Actions CI green):
Layer 1. Standalone Zero-Float Exact-Q/Z Verifier and Hostile Test Suite: Implemented
in scripts/verify_zero_float.py using only Python standard-library exact integer
and fractions.Fraction arithmetic—verified by a self-AST audit (V01) confirming
(0, 0, 0) floating-point literals, float() calls, and floating-point library imports—the
verifier independently checks: (V02) all nine 2 × 2 minors of Mε ; (V03–V04) exact bivariate
polynomial identities, exact rational LDLT strict positive-definiteness, and compact
U U T + R SDD decompositions for all seven SOS certificates C5 , . . . , C0 and Q2 (stored in
certificates/sos_certificates.json, SHA-256 in Appendix A); (V05) the derivative
identity of Lemma 3.2; (V06) all Pillar 2 crossover witnesses including the 26-term allpositive polynomial for (3, 5); (V07) the double-cover separation ratio for d = 2, . . . , 24;
and (V08) exact partition-function enumeration on cyclic and non-bipartite finite graphs
(K4 , C5 , K3,3 , K5 , and the Petersen graph) at fugacities strictly exceeding λHC
c (∆ + 1)
(e.g., λ = 2 ∈ (1.6875, 2.25) for ∆ = 3, and λ = 11/10 ∈ (1.0535, 1.1852) for ∆ = 4),
confirming Holley monotonicity, bmin , and ∥ΨτG ∥1 ≤ η(λ, ∆) in exact Q (Table 2). A 9-test
adversarial pytest -W error suite additionally verifies negative controls (corrupted SOS
entries, indefinite matrices, non-SDD residuals, and supercritical λ > λWR
are strictly
c
rejected).
Layer 2. Pure-Init Lean 4.36.0 Formalization of the Algebraic and Certificate Core: Located in lean/WidomRowlinson/ with zero Mathlib dependencies and -DwarningAsError=true,
six modules (Basic, RationalBounds, SOSCore, SOSCertificates, PhaseTrichotomy,
and AuditAxioms) export 23 audited theorems. Specifically, the Lean 4 layer machineproves: all nine Holley 2 × 2 minors (Basic); the rational logarithm derivative identity,
universal 12 marginal conversion, and 2-state/3-state covariance-to-column-sum inequalities
(RationalBounds); full soundness of homogeneous sparse bivariate polynomial reflection
and of the SDD Gram decomposition DU2 G = sU U T + R =⇒ xT Gx ≥ 0 (SOSCore);
all seven Putinar/Schmüdgen SOS certificates via kernel decide, yielding both the alld ≥ 3 theorem master_poly_all_d_ge_3_nonneg and the d = 2 theorem Q_2_nonneg
(SOSCertificates); and every algebraic witness of Theorem 1.4 (PhaseTrichotomy). The
probabilistic and analytic bridge steps (the ε → 0+ Holley limit, all-graph vertex-splitting
telescoping, induction on D(m, ℓ; s) and M (m), and the entropy-factorization invocation
of [5]) are proved directly in Sections 2–4. Running #print axioms across all 23 Lean theorems confirms zero sorryAx and zero Lean.ofReduceBool (no native_decide), depending solely on standard Lean 4 core axioms (propext, Classical.choice, Quot.sound).

7

Discussion and Open Problems

Three natural frontier directions emerge directly from our results:
(1) Sharp Mixing for q ≥ 3 Species up to min(λdemix (q, ∆), λ−
cryst (q, ∆)): Because demixing
becomes first-order for q ≥ 3 (Theorem 1.4(i)), the symmetric fixed point remains linearly
stable at λdemix (q, ∆) while a discontinuous demixed phase coexists; characterizing the
exact spectral-independence and Glauber-mixing threshold for q ≥ 3—in particular whether
optimal O(n log n) mixing holds up to the exact tree uniqueness threshold or only up to a
spinodal/free-energy barrier—remains an appealing open problem.
19


Table 2: Exact-Q finite-graph verification (V08) strictly inside the new regime λHC
c (∆ + 1) < λ <
λWR
(2,
∆)
(unattainable
via
the
bipartite
double-cover
reduction
of
Proposition
1.1).
c
Graph G

∆

Pinning τ

Fugacity λ

Exact ∥ΨτG ∥1

K4 (complete)
C5 (odd cycle)
K3,3 (bipartite)
K3,3 (bipartite)
Petersen (non-bipartite)
K5 (complete)

3
3
3
3
3
4

unpinned
unpinned
unpinned
v0 = +, v3 = 0
v0 = +, v2 = −
unpinned

2 ∈ (1.6875, 2.25)
2 ∈ (1.6875, 2.25)
2 ∈ (1.6875, 2.25)
2 ∈ (1.6875, 2.25)
2 ∈ (1.6875, 2.25)
11/10 ∈ (1.0535, 1.1852)

2.0126
2.2136
3.2000
1.6174
2.3454
2.1098

(2) Continuum Scaling Limit (∆ → ∞, λ∆ → e): Since lim∆→∞ ∆ λtree
c (2, ∆) = e, lifting our
asymmetric Finsler metric W (R+ , R− ) to Poisson point processes via discretization [8] offers
a promising route to sharp continuum Glauber mixing for the original Widom–Rowlinson
fluid.
(3) Asymmetric Fugacities (λ+ , λ− ): Extending our two-variable Master Inequality and
Putinar SOS architecture to the full 2-parameter uniqueness boundary of asymmetric binary
Widom–Rowlinson [11] would determine optimal mixing across the entire (λ+ , λ− ) uniqueness
region.

References
[1] N. Anari, K. Liu, and S. Oveis Gharan, Spectral independence in high-dimensional expanders
and applications to the hard-core model, SIAM J. Comput. 53 (2024), FOCS20-1–FOCS20-37
(FOCS 2020).
[2] A. Blanca, P. Caputo, Z. Chen, D. Parisi, D. Štefankovič, and E. Vigoda, On mixing of
Markov chains: coupling, spectral independence, and entropy factorization, Proc. 33rd Annual
ACM–SIAM Symposium on Discrete Algorithms (SODA 2022), pp. 3670–3692.
[3] G. R. Brightwell, O. Häggström, and P. Winkler, Nonmonotonic behavior in hard-core and
Widom–Rowlinson models, J. Stat. Phys. 94 (1999), 415–435.
[4] W. Feng, H. Guo, Y. Yin, and C. Zhang, Rapid mixing from spectral independence beyond the
Boolean domain, ACM Trans. Algorithms 18 (2022), no. 3, Art. 34, 1–32.
[5] Z. Chen, K. Liu, and E. Vigoda, Optimal mixing of Glauber dynamics: entropy factorization
via high-dimensional expansion, Proc. 53rd Annual ACM SIGACT Symposium on Theory of
Computing (STOC 2021), pp. 1537–1550.
[6] E. Cohen, W. Perkins, and P. Tetali, On the Widom–Rowlinson occupancy fraction in regular
graphs, Combin. Probab. Comput. 26 (2017), 183–194.
[7] M. Dyer, L. A. Goldberg, C. Greenhill, and M. Jerrum, The relative complexity of approximate
counting problems, Algorithmica 38 (2004), 471–500.
[8] T. Friedrich, A. Göbel, M. S. Krejca, and M. Pappik, A spectral independence view on hard
spheres via block dynamics, Proc. 49th International Colloquium on Automata, Languages,
and Programming (ICALP 2022), LIPIcs 229, 64:1–64:19.
[9] A. Galanis, D. Štefankovič, E. Vigoda, and L. Yang, Ferromagnetic Potts model: refined
#BIS-hardness and related results, SIAM J. Comput. 45 (2016), 2004–2065.
[10] R. Holley, Remarks on the FKG inequalities, Commun. Math. Phys. 36 (1974), 227–231.
20


[11] S. Kissel, C. Külske, and U. A. Rozikov, Hard-core and soft-core Widom–Rowlinson models on
Cayley trees, J. Stat. Mech. Theory Exp. (2019), 043204 (arXiv:1901.09258).
[12] J. L. Lebowitz, A. Mazel, P. Nielaba, and L. Šamaj, Ordering and demixing transitions in
multicomponent Widom–Rowlinson models, Phys. Rev. E 52 (1995), 5985–5996.
[13] K. Liu, From coupling to spectral independence and blackbox comparison with the down-up
walk, Proc. 25th International Conference on Randomization and Computation (RANDOM
2021), LIPIcs 207, 32:1–32:21.
[14] L. K. Runnels and J. L. Lebowitz, Phase transitions of a multicomponent Widom–Rowlinson
model, J. Math. Phys. 15 (1974), 1712–1717.
[15] D. Singer, Stable orbits and bifurcation of maps of the interval, SIAM J. Appl. Math. 35
(1978), 260–267.
[16] D. Weitz, Counting independent sets up to the tree threshold, Proc. 38th Annual ACM
Symposium on Theory of Computing (STOC 2006), pp. 140–149.
[17] B. Widom and J. S. Rowlinson, New model for the study of liquid–vapor phase transitions, J.
Chem. Phys. 52 (1970), 1670–1684.

A

Explicit Polynomials and Exact-Q Certificate Data

To make the algebraic core of Theorems 1.3 and 1.4 self-contained within the manuscript, we record
the explicit integer polynomials C5 , . . . , C0 of (29), the complete exact-Q Putinar Gram matrices
for C4 , the SHA-256 digest of the full machine-readable certificate archive, and the 26-coefficient
all-positive witness polynomial for (q, d) = (3, 5).

A.1

Explicit Shifted-d Numerator Polynomials C5 , . . . , C0 (All d ≥ 3)

With u = A − 1, v = B − 1, and t = d − 3 ≥ 0, the numerator Nd (u, v) =
has exact integer coefficients:

k
k=0 t Ck (u, v) of (28)

P5

C5 (u, v) = v 2 ,
C4 (u, v) = u2 − 4uv + 16v 2 + 2v 3 + u2 v 2 + v 4 ,
C3 (u, v) = 17u2 − 46uv + 102v 2 + 4u3 + 5u2 v − 4uv 2 + 26v 3
+ u4 + 16u2 v 2 − 4uv 3 + 13v 4 + 2u2 v 3 + u2 v 4 ,
C2 (u, v) = 91u2 − 194uv + 320v 2 + 28u3 + 54u2 v − 33uv 2 + 122v 3
+ 7u4 + 4u3 v + 103u2 v 2 − 30uv 3 + 62v 4 + u4 v + 4u3 v 2
+ 27u2 v 3 + 3uv 4 + u4 v 2 + 12u2 v 4 ,
C1 (u, v) = 187u2 − 344uv + 485v 2 + 44u3 + 183u2 v − 81uv 2 + 234v 3
+ u4 + 12u3 v + 291u2 v 2 − 74uv 3 + 116v 4 − 6u5 + 3u4 v
+ 12u3 v 2 + 111u2 v 3 + 8uv 4 − 6v 5 − u6 + 3u4 v 2 − 4u3 v 3
+ 47u2 v 4 − 6uv 5 − v 6 − u4 v 3 − uv 6 ,
C0 (u, v) = 120u2 − 200uv + 272v 2 − 12u3 + 200u2 v − 48uv 2 + 132v 3
− 33u4 + 294u2 v 2 − 64uv 3 + 47v 4 − 18u5 − 8u3 v 2 + 144u2 v 3
− 14uv 4 − 24v 5 − 3u6 − 2u4 v 2 − 16u3 v 3 + 61u2 v 4 − 24uv 5
− 4v 6 − 4u4 v 3 − 4uv 6 .

21


In particular, C4 (u, v) even admits the immediate global SOS identity C4 (u, v) = (u − 2v)2 +
(v 2 + v)2 + 11v 2 + u2 v 2 ≥ 0 on R2 , while our uniform Putinar certificate (30) on [−1, 2/3]2 has
strictly positive-definite exact-Q Gram matrices (monomial bases m0 = (u, v, u2 , uv, v 2 )T and
m1 = m2 = (u, v)T ):
 1
3
 11
− 10
 1
G4,0 = 
 12
 7
− 24

G4,1 =

1
420
1
6
− 14

− 11
10

1
12
1
8
1
2
− 34

53
6
1
8
5
7
15
1
8
!
− 41
≻ 0,
11
6

7
− 24
5
7

− 34
5
− 35

1 
420
15 
8 


1 
 ≻ 0,

− 53 
25
4

G4,2 =

1
6

− 15

− 15

7
4

!

≻ 0.

All seven exact-Q Gram certificates (C5 , . . . , C0 and Q2 ) and their compact SDD factors are archived
in certificates/sos_certificates.json with SHA-256 digest:
8253da4a1191a16e3004e9feb679ac98761c345597d6c9dbc68b90ce75d7ba5b

A.2

Explicit 26-Coefficient Positive Polynomial for (q, d) = (3, 5)

Setting u = 1 + t (t > 0) and Sm (u) =
5

Pm−1 j
1024
j=0 u , clearing denominators of Λ3,5 (1 + t) − 1215 yields
P
25
5
k

P3,5 (t) := 1215 uS5 (u) + 2 − 1024 u S4 (u) S5 (u) = k=0 ak t , whose 26 exact integer coefficients
(a0 , . . . , a25 ) are all strictly positive (mink ak = a25 = 1215 > 0):
(a0 , . . . , a5 ) = (7620505, 58791125, 237397750, 680567375, 1643902075, 3741806450),
(a6 , . . . , a10 ) = (8211455250, 16622977125, 29619629200, 45363513275, 59311639950),
(a11 , . . . , a15 ) = (66243659750, 63363173475, 52016317175, 36673390800, 22179964225),
(a16 , . . . , a20 ) = (11469134000, 5041462175, 1867463100, 575681950, 145089169),
(a21 , . . . , a25 ) = (29139635, 4487460, 497805, 35426, 1215).

22
