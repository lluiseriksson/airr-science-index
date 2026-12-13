# Exact All-SU(N) Schwinger-Dyson Riccati-Bessel Bounds, Edge-Peeling L^{N_p} Character-Positivity Collapse, and Certified Non-Perturbative Osterwalder-Seiler Area-Law and Glueball Mass-Gap Envelopes on Four-Dimensional D4 vs. Z4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-307BYMDH4J9TJVTH/](https://airr.science/papers/ARR-2026-307BYMDH4J9TJVTH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-307BYMDH4J9TJVTH/ARR-2026-307BYMDH4J9TJVTH-v1.pdf](https://airr.science/papers/ARR-2026-307BYMDH4J9TJVTH/ARR-2026-307BYMDH4J9TJVTH-v1.pdf)
- **AIRR Identifier:** `ARR-2026-307BYMDH4J9TJVTH` (`v1`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Yang-Mills, SU(N) lattice gauge theory, Schwinger-Dyson, Riccati-Bessel, Osterwalder-Seiler, Wilson area law, glueball mass gap, D4 root lattice, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.83/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026307bymdh4j9tjvth.v1](https://n2t.net/ark:/77985/a1arr2026307bymdh4j9tjvth.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-SU(N) Schwinger-Dyson Riccati-Bessel Bounds, Edge-Peeling L^{N_p} Character-Positivity Collapse, and Certified Non-Perturbative Osterwalder-Seiler Area-Law and Glueball Mass-Gap Envelopes on Four-Dimensional D4 vs. Z4. AIRR.SCIENCE, ARR-2026-307BYMDH4J9TJVTH (v1). https://airr.science/papers/ARR-2026-307BYMDH4J9TJVTH/

```bibtex
@article{arr_2026_307bymdh4j9tjvth,
  author  = {Lluis Eriksson},
  title   = {{Exact All-SU(N) Schwinger-Dyson Riccati-Bessel Bounds, Edge-Peeling L^{N_p} Character-Positivity Collapse, and Certified Non-Perturbative Osterwalder-Seiler Area-Law and Glueball Mass-Gap Envelopes on Four-Dimensional D4 vs. Z4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-307BYMDH4J9TJVTH (v1)},
  url     = {https://airr.science/papers/ARR-2026-307BYMDH4J9TJVTH/},
}
```

## Abstract

We establish three self-contained, non-perturbative, all-SU(N) (N >= 2) theorems governing single-plaquette character weights, polymer cluster convergence, Wilson-loop area laws, and glueball mass gaps in pure four-dimensional lattice Yang-Mills theory, comparing the four-dimensional root lattice D4 (equilateral triangular plaquettes, L = 3, N_p = 8) against the hypercubic lattice Z4 (unit square plaquettes, L = 4, N_p = 6). First, from the exact SU(N) Casimir Schwinger-Dyson identity for w_beta(U) = exp((beta/N) Re Tr U), we isolate the exact three-term nonnegative variance deficit (fluctuation variance, intra-plaquette eigenvalue spread, and CP-odd imaginary-trace variance) and prove the universal Riccati-Bessel comparison chain u_fund(beta; N) <= u_Ric(beta; N):= I_{N^2/2}(beta)/I_{N^2/2 - 1}(beta) < u_SD(beta; N):= (sqrt((N^2 - 1)^2 + 4 beta^2) - (N^2 - 1))/(2 beta) and the single-plaquette partition-function envelope Z_N(beta) <= Gamma(N^2/2)(2/beta)^{N^2/2 - 1} I_{N^2/2 - 1}(beta) for all N >= 2 and beta > 0, with exact equality at N = 2 and asymptotically exact weak-coupling matching 1 - u = (N^2 - 1)/(2 beta) + O(beta^{-2}) for every N >= 2. Second, exploiting exact Peter-Weyl character positivity c_R(beta; N) > 0, we prove both the exact L^infty collapse ||rho||_{L^infty} = sum_{R != 0} d_R^2 a_R = exp(beta)/Z_N(beta) - 1 =: Z_nt(beta; N) and a universal edge-peeling generalized Holder theorem |z(gamma)| <= kappa_{N_p}(beta; N)^{|gamma|} for arbitrary simple-cycle gauge polymers gamma, where the even-moment norm kappa_{2m}(beta; N) = (sum_{k=0}^{2m} (-1)^{2m-k} C(2m, k) Z_N(k beta)/Z_N(beta)^k)^{1/(2m)} scales as O(beta/N) and is rigorously enclosed via Bars-Green Toeplitz-Bessel determinants with a certified |q| > Q tail bound. Third, combining exact zero-free-edge polymer thresholds (m_min^{D4} = 4, m_min^{Z4} = 6) with Lagrange-inversion Raney subtree generating functions and a five-line Lebesgue linking-number calibration |S| >= A(C)/A_p, we prove uniform-in-volume Kotecky-Preiss convergence, positive Euclidean area-law string tensions sigma_rig^Lambda(beta; N) > 0, and positive glueball mass gaps m_G^Lambda(beta; N) > 0. Across N in {2, 3, 4, 6}, edge-peeling L^{N_p} expands certified convergence radii beta_crit by 1.538x-5.429x (Z4) and 1.445x-4.741x (D4) over L^infty, continuum-matched D4 reaches 35%-40% weaker bare coupling g_{0,cm}^2, and D4 yields 1.849x-2.163x stronger physical string tension and 1.168x-1.538x larger glueball mass gap than Z4 at equal beta. All 24 table rows pass zero-float 80-digit interval certification, 4/4 independent tests, and five literally zero-axiom Lean 4.36.0 theorems.

## Full Text

AIRR.SCIENCE · ARR-2026-307BYMDH4J9TJVTH v1 [Mathematical Physics] 5 Dec 2026

Exact All-SU(N ) Schwinger–Dyson Riccati–Bessel
Bounds, Edge-Peeling LNp Character-Positivity Collapse,
and Certified Non-Perturbative Osterwalder–Seiler
Area-Law and Glueball Mass-Gap Envelopes on
Four-Dimensional D4 vs. Z4
Lluı́s Eriksson*
December 5, 2026

Abstract
We establish three self-contained, non-perturbative, all-SU(N ) (N ≥ 2) theorems governing
single-plaquette character weights, polymer cluster convergence, Wilson-loop area laws, and
glueball mass gaps in pure four-dimensional lattice Yang–Mills theory, comparing the fourdimensional root lattice D4 (equilateral triangular plaquettes, L = 3, Np = 8) against the
hypercubic lattice Z4 (unit square plaquettes, L = 4, Np = 6). First, from the exact SU(N )
β
Casimir Schwinger–Dyson identity for wβ (U ) = exp( N
Re Tr U ), we isolate the exact three-term
nonnegative variance deficit (fluctuation variance, intra-plaquette eigenvalue spread, and CP-odd
imaginary-trace variance) and prove the universal Riccati–Bessel comparison chain
p
IN 2 /2 (β)
(N 2 − 1)2 + 4β 2 − (N 2 − 1)
ufund (β; N ) ≤ uRic (β; N ) :=
< uSD (β; N ) :=
IN 2 /2−1 (β)
2β
2

2

and the single-plaquette partition-function envelope ZN (β) ≤ Γ( N2 )(2/β)N /2−1 IN 2 /2−1 (β)
for all N ≥ 2 and β > 0, with exact equality at N = 2 and asymptotically exact weak2
coupling matching 1 − u = N2β−1 + O(β −2 ) for every N ≥ 2. Second, exploiting exact
Peter–Weyl
character positivity cR (β; N ) > 0, we prove both the exact L∞ collapse ∥ρ∥L∞ =
P
2
β
R̸=0 dR aR = e /ZN (β) − 1 =: Znt (β; N ) and a universal edge-peeling generalized Hölder theorem |z(γ)| ≤ κNp (β; N )|γ| for arbitrary simple-cycle gauge polymers γ, where the even-moment

P2m
k 1/(2m)
norm κ2m (β; N ) = ( k=0 (−1)2m−k 2m
scales as O(β/N ) and is rigork ZN (kβ)/ZN (β) )
ously enclosed via Bars–Green Toeplitz–Bessel determinants with a certified |q| > Q tail bound.
Z4
4
Third, combining exact zero-free-edge polymer thresholds (mD
min = 4, mmin = 6) with Lagrangeinversion Raney subtree generating functions and a five-line Lebesgue linking-number calibration
|S| ≥ A(C)/Ap , we prove uniform-in-volume Kotecký–Preiss convergence, positive Euclidean
Λ
area-law string tensions σrig
(β; N ) > 0, and positive glueball mass gaps mΛ
G (β; N ) > 0. Across
N ∈ {2, 3, 4, 6}, edge-peeling LNp expands certified convergence radii βcrit by 1.538×–5.429×
(Z4 ) and 1.445×–4.741× (D4 ) over L∞ , continuum-matched D4 reaches 35%–40% weaker bare
2
coupling g0,cm
, and D4 yields 1.849×–2.163× stronger physical string tension and 1.168×–1.538×
larger glueball mass gap than Z4 at equal β. All 24 table rows pass zero-float 80-digit interval
certification, 4/4 independent tests, and five literally zero-axiom Lean 4.36.0 theorems.

1

Introduction

In Wilson’s lattice formulation of four-dimensional pure SU(N ) Yang–Mills theory [13], Osterwalder
and Seiler [11, 12] established that at sufficiently strong bare coupling (small β), the infinite-volume
Gibbs measure exists uniquely, Wilson loops obey a strict area law with positive string tension
*

Independent Researcher, Östersund, Sweden. Correspondence: lluis@airr.science.

1


σ(β; N ) > 0, and connected plaquette correlations decay exponentially with a strictly positive
glueball mass gap mG (β; N ) > 0. Quantitative strong-coupling expansions [10, 6, 4] and recent
large-field Peierls analyses on four-dimensional root lattices [3, 5, 7] show that lattice geometry
enters non-perturbative cluster bounds through three competing invariants: the plaquette length L,
the maximal edge-plaquette incidence Np , and the Euclidean plaquette area Ap .
Standard textbook derivations of Osterwalder–Seiler convergence bound polymer activities either
by the uniform supremum norm ∥ρ∥L∞ (SU(N )) —which grows as β + O(β 2 ) independently of N
and thus loses an entire factor of N relative to ’t Hooft scaling—or by uncertified asymptotic
character truncations. On the other hand, replacing L∞ directly by the L2 -Plancherel norm
κ
polymers where k ≥ 4 plaquettes meet at a common link, since
R 2 (β; N ) is 4false for branched
4
4
SU(N ) ρ(U ) dU ∼ 3 κ2 > κ2 .
In this paper we resolve these analytical and geometric bottlenecks simultaneously through three
sharp, self-contained, all-SU(N ) (N ≥ 2) theorems:
1. Exact Schwinger–Dyson Variance Decomposition and Riccati–Bessel Comparison
(Theorem 2.1): Using the quadratic Casimir of the fundamental representation on SU(N ),
d
log ZN (β) isolating three nonnegative variance
we derive an exact identity for ufund (β; N ) = dβ
2

deficits, prove the universal Riccati differential inequality u′fund + u2fund + N β−1 ufund ≤ 1,
and deduce closed-form Riccati–Bessel and algebraic Schwinger–Dyson upper envelopes for
ufund (β; N ) and ZN (β) that are exact at N = 2 and asymptotically exact as β → ∞ for every
N ≥ 2.
2. Character-Positivity Collapse, Edge-Peeling LNp Polymer Bounds, and Certified
Bars–Green Determinants (Theorem 3.1): We prove that all Peter–Weyl character
coefficients satisfy cR (β; N ) > 0, collapsing ∥ρ∥L∞ identically to Znt (β; N ) = eβ /ZN (β) − 1;
we prove by Fubini–Hölder edge peeling that every simple-cycle polymer γ on a complex of
maximum edge-plaquette incidence Np satisfies |z(γ)| ≤ κNp (β; N )|γ| with O(β/N ) scaling;
and since Np ∈ {6, 8} is even on both 4D Z4 and D4 , κNp evaluates in closed form from ZN (kβ)
(0 ≤ k ≤ Np ) via Bars–Green Toeplitz–Bessel determinants [1, 2] with a certified |q| > Q tail
bound.
3. Zero-Free-Edge Lagrange-Inversion Cluster Expansion, Area Law, and Glueball
Mass Gap on 4D D4 vs. Z4 (Theorem 4.1): Subtracting all vanishing orders 1 ≤ n < mΛ
min
Z4 = 6) from the exact Raney rooted-subtree generating function R(z) =
4
(mD
=
4,
m
min
min
z(1 + g(z))∆pl inside the Kotecký–Preiss criterion [9, 8] and proving the universal ZN -homology
isoperimetric bound |S| ≥ A(C)/Ap via Lebesgue-measure linking calibration, we establish
Λ (β; N ) > 0,
certified uniform-in-volume convergence radii, positive Euclidean string tensions σrig
Λ
and positive glueball mass gaps mG (β; N ) > 0 across N ∈ {2, 3, 4, 6}.
Remark 1.1 (Epistemic Scope). Theorems 2.1–4.1 are exact, non-perturbative theorems for fourdimensional pure SU(N ) Wilson lattice gauge theory on finite periodic subvolumes Λ ⊂ D4 , Z4 with
constants uniform in |Λ| (hence surviving the thermodynamic limit |Λ| → ∞ at fixed unit lattice
Λ (N )). We make no claim of bridging
spacing a = 1 in the certified strong-coupling regime β < βcrit
the strong-coupling convergence regime to the weak-coupling continuum limit g0 → 0 or solving the
continuum Yang–Mills mass gap problem.

2

All-SU(N ) Schwinger–Dyson Identity and Riccati–Bessel Bounds

Let G = SU(N ) (N ≥ 2) equipped with normalized Haar measure dU . For β > 0, define the
single-plaquette Wilson Boltzmann weight, partition function, and normalized fundamental plaquette

2


expectation by


Z
β
wβ (U ) := exp
wβ (U ) dU,
Re Tr U ,
ZN (β) :=
N
SU(N )
1
d
ufund (β; N ) := ⟨Re Tr U ⟩β =
log ZN (β).
N
dβ

(1)

Write X(U ) := N1 Re Tr U ∈ [−1, 1] and Y (U ) := N1 Im Tr U ∈ [−1, 1]. For any U ∈ SU(N ) with
eigenvalues eiθ1 , . . . , eiθN (θj ∈ R), define the intra-plaquette eigenvalue cosine variance
N

Vareig (cos θ; U ) :=

2
1 X
cos θj − X(U ) ≥ 0.
N

(2)

j=1

Theorem 2.1 (Exact Schwinger–Dyson Decomposition and Riccati–Bessel Comparison). For every
2
N ≥ 2 and every β > 0, let νN := N2 − 1 ≥ 1. Then:
1. Exact gradient-squared and Schwinger–Dyson variance identity:

β 
2
′
2
ufund (β; N ) = 2
1 − ufund (β; N ) − ufund (β; N ) − Vareig (cos θ) β − Y β ,
N −1

(3)

where u′fund (β; N ) = Varβ (X) > 0, ⟨Vareig (cos θ)⟩β ≥ 0, and ⟨Y 2 ⟩β ≥ 0, with the last two terms
vanishing identically if and only if N = 2.
2. Universal Riccati–Bessel and algebraic Schwinger–Dyson upper bounds:
p
(N 2 − 1)2 + 4β 2 − (N 2 − 1)
IνN +1 (β)
< uSD (β; N ) :=
, (4)
ufund (β; N ) ≤ uRic (β; N ) :=
IνN (β)
2β
and consequently the single-plaquette partition function satisfies
 νN
2
Ric
IνN (β).
1 ≤ ZN (β) ≤ ZN (β) := Γ(νN + 1)
β

(5)

Ric (β) hold with exact equality for N = 2 and
Both ufund (β; N ) = uRic (β; N ) and ZN (β) = ZN
strict inequality for every N ≥ 3 and β > 0.

3. Asymptotic exactness: As β → ∞, all three functions in (4) share the exact leading
2
weak-coupling expansion 1 − u = N2β−1 + O(β −2 ) for every N ≥ 2.
2

−1
1 ab
a b
Proof. Let {T a }N
a=1 be a basis of su(N ) normalized by Tr(T T ) = − 2 δ , satisfying the exact
PN 2 −1 a
completeness relation a=1 (T )jk (T a )ℓm = − 21 (δjm δkℓ − N1 δjk δℓm ) and the quadratic Casimir
P 2 −1 a 2
N 2 −1
d
tT a ) and
identity N
a=1 (T ) = − 2N IN . Define left-invariant derivatives La h(U ) := dt t=0 h(U e
PN 2 −1 2
the Laplacian ∆SU(N ) := a=1 La . For f (U ) := Re Tr U = 12 (Tr U + Tr U † ), direct differentiation
yields


1
La f (U ) = Tr (U − U † )T a ,
2

2 −1
NX

1 
N2 − 1
†
∆SU(N ) f (U ) = Tr (U + U )
(T a )2 = −
f (U ).
2
2N

a=1

Applying the completeness relation to M := U − U † (with M 2 = U 2 + (U † )2 − 2IN , Tr(M 2 ) =
2 Re Tr(U 2 ) − 2N , and Tr M = 2i Im Tr U ) gives the exact gradient-squared identity
2

|∇f (U )| :=

2 −1
NX

a=1

2
1
La f (U ) = −
8


1
Tr(M ) − (Tr M )2
N
2

3


=


1
1
N − Re Tr(U 2 ) −
(Im Tr U )2 .
4
2N
(6)


Integrating by parts on the compact unimodular group SU(N ),
−

N2 − 1
β
|∇f |2 β ,
⟨f ⟩β = ⟨∆SU(N ) f ⟩β = −
2N
N

2

whence dividing by − N 2−1 yields


1
2
2
ufund (β; N ) =
1 − ⟨Re Tr(U )⟩β − 2⟨Y ⟩β .
2(N 2 − 1)
N
P
2 PN
2
2
Now substitute N1 Re Tr(U 2 ) = N1 N
j=1 cos(2θj ) = N
j=1 cos θj −1 = 2X(U ) +2 Vareig (cos θ; U )−
d
1 and ⟨X 2 ⟩β = u2fund + Varβ (X) = u2fund + u′fund (β; N ) (from dβ
⟨X⟩β = Varβ (X)). This immediately
′
yields (3). Since X is nonconstant on SU(N ), ufund = Varβ (X) > 0. For N = 2, eigenvalues occur in
conjugate pairs e±iθ with cos(−θ) = cos θ and Im Tr U = 0, so both Vareig (cos θ) ≡ 0 and Y ≡ 0. For
N ≥ 3, wβ (U ) > 0 everywhere while diag(eiπ/3 , eiπ/3 , e−2iπ/3 , 1, . . . , 1) ∈ SU(N ) has strictly positive
Vareig (cos θ) and Y 2 , so by continuity both expectations are strictly positive.
For part (2), rewrite (3) as
β

u′fund (β; N ) + ufund (β; N )2 +

N2 − 1
ufund (β; N ) = 1 − DN (β),
β

(7)

where DN (β) := ⟨Vareig (cos θ)⟩β + ⟨Y 2 ⟩β ≥ 0 (identically 0 for N = 2 and strictly positive for N ≥ 3).
ν
′
′
2
Using the modified Bessel identities Iν+1
= Iν − ν+1
β Iν+1 and Iν = Iν+1 + β Iν with 2νN + 1 = N − 1,
the function v(β) := uRic (β; N ) = IνN +1 (β)/IνN (β) solves the exact Riccati ODE
v ′ (β) + v(β)2 +

N2 − 1
v(β) = 1,
β

v(0+ ) = 0.


2
Subtracting (7) from this ODE for w := v − ufund gives w′ + v + ufund + N β−1 w = DN (β) ≥ 0.

Rβ
2
Multiplying by the strictly positive integrating factor µ(β) := β N −1 exp 0 (v(s) + ufund (s)) ds
gives (µw)′ = µDN ≥ 0 with limβ→0+ µ(β)w(β) = 0; integrating from 0 to β proves ufund (β; N ) ≤
uRic (β; N ), with equality for N = 2 and strict
 inequality for N ≥ 3.
d
−ν
N
IνN (β) has strictly positive derivative u′Ric (β; N ) > 0 for
Next, uRic (β; N ) = dβ log β
R 1 βt (1−t2 )νN −1/2
1
all β > 0 (indeed, β −νN IνN (β) = Γ(νN +1)2
dt is a nondegenerate Laplace
νN
−1 e
B( 1 ,ν + 1 )
2

N
2

2

transform, hence strictly log-convex!). Therefore u2Ric + N β−1 uRic = 1 − u′Ric < 1, which solves
to uRic (β; N ) < uSD (β; N ). Integrating 0 ≤ ufund (s; N ) ≤ uRicR(s; N ) on [0, β] with ZN (0) = 1 =
lims→0+ Γ(νN + 1)(2/s)νN IνN (s) yields (5) (and ZN (β) ≥ exp(β X dU ) = 1 by Jensen’s inequality).
β
2
Finally, for part (3), the standard asymptotic Iν (β) = √e2πβ (1− 4ν8β−1 +O(β −2 )) gives uRic (β; N ) =
2

2

N +1
1 − 2ν2β
+ O(β −2 ) = 1 − N2β−1 + O(β −2 ), matching uSD (β; N ) = 1 − N2β−1 + O(β −2 ) and the
2

Gaussian saddle expansion ufund (β; N ) = 1 − N2β−1 + O(β −2 ) for every N ≥ 2.

3

Character-Positivity Collapse, Edge-Peeling LNp Bounds, and
Certified Bars–Green Determinants

Let Λ = (V, E, P ) be a finite simple 2-complex (every plaquette p ∈ P is a simple cycle traversing
each edge e ∈ ∂p at most once, and every edge e ∈ E belongs to at most Np plaquettes). Writing
ρ(U ) := wβ (U )/ZN (β) − 1, the Wilson partition function expands into edge-connected polymers
γ ⊆ P (two plaquettes are incompatible if they share an edge):
Z
m
Y
Y
X
Y
ZΛ (β)
1
+
ρ(U
)
dU
=
z(γj ),
=
p
e
ZN (β)|P |
SU(N )|E| p∈P
j=1
e∈E
{γ1 ,...,γm }
E(γi )∩E(γj )=∅

Z
z(γ) :=

Y
e∈E(γ)

dUe

Y

ρ(Up ).

p∈γ

4

(8)


Denote the Peter–Weyl character expansion by wβ (U ) =
malized ratios aR (β; N ) := cR (β; N )/ZN
m ≥ 1:

P

\) dR cR (β; N ) χR (U ) with norR∈SU(N
2m
(β), and define the L -moment norm for any integer

!1

2m

Z

ρ(U )2m dU

κ2m (β; N ) := ∥ρ∥L2m (SU(N )) =

.

(9)

SU(N )

Theorem 3.1 (Character-Positivity Collapse, Edge-Peeling LNp Bound, and Certified Bars–Green
Tail). Let N ≥ 2 and β > 0.
1. Exact all-irrep character positivity and L∞ collapse: Every irreducible representation
\) satisfies cR (β; N ) > 0, and
R ∈ SU(N
Znt (β; N ) :=

X

d2R aR (β; N ) = ∥ρ∥L∞ (SU(N )) =

R̸=0

eβ
− 1.
ZN (β)

(10)

2. Universal edge-peeling LNp polymer bound: For every finite set of simple-cycle plaquettes
γ ⊆ P in a 2-complex of maximum edge-plaquette incidence Np ≥ 2 and every measurable
function h : SU(N )|E| → C with |h| ≤ 1,
Z

Y

dUe h(U )

Y

Z
ρ(Up ) ≤

p∈γ

e∈E(γ)

Y
e∈E(γ)

dUe

Y

|γ|

|ρ(Up )| ≤ ρ LNp (SU(N )) .

(11)

p∈γ

Moreover, when Np = 2m is even (Np = 6 on 4D Z4 ; Np = 8 on 4D D4 ), κ2m (β; N ) evaluates
in closed form via single-plaquette partition functions:
κ2m (β; N ) =

1
!2m
 
2m
X
2m
Z
(kβ)
N
(−1)2m−k
,
k ZN (β)k

(12)

k=0

with κ2 (β; N ) < κ6 (β; N ) < κ8 (β; N ) < Znt (β; N ) and small-coupling asymptotics κ2m (β; N ) =
(β/N )∥ Re Tr U ∥L2m + O((β/N )2 ) = O(β/N ) uniformly in N ≥ 2 at fixed β/N .
3. Certified Bars–Green Toeplitz–Bessel evaluation: Set x := β/N and
P DN (q; x) :=
det1≤j,k≤N [Ij−k+q (x)]. Then DN (−q; x) = DN (q; x) and ZN (β) = DN (0; x)+2 ∞
q=1 DN (q; x).
x/2 N
For every integer Q ≥ N − 2 with r := ( Q+2
) < 1, the tail obeys

2

∞
X

DN (q; x) ≤

q=Q+1

2 N ! I0 (x)N (x/2)N (Q+1)
,
1−r
((Q + 1)!)N

(13)

P
PN
′ (β) = 1
(q,i) ]
and for Q ≥ N − 1 with 2r < 1, the exact derivative ZN
q∈Z
i=1 det[M
N
′
(replacing row i of M (q) by Ii−k+q
(x) = 12 (Ii−k+q−1 (x) + Ii−k+q+1 (x))) has truncation tail
N

N (Q+1)−1

(Q+N ) (x/2)
bounded by 2N !I0 (x)
.
1−2r
((Q+1)!)N

P
))m+n
χfund (U )m χfund (U )n . Complete reducibility
Proof. For part (1), expand wβ (U ) = m,n≥0 (β/(2N
m! n!
L
⊗n ∼
decomposes fund⊗m ⊗ fund =
R Mm,n (R) R with Mm,n (R) ∈ Z≥0 ; faithfulness of the fundamen\) occurs with Mm,0 (R) ≥ 1 for some m ≥ 0. Uniform
tal representation ensures every R ∈ SU(N
P
))m+n
convergence on SU(N ) and Schur orthogonality give cR (β; N ) = d1R m,n≥0 (β/(2N
Mm,n (R) > 0.
m!
n!
P
Evaluating ρ(IN ) = eβ /ZN (β) − 1 = R̸=0 d2R aR gives the first and third equalities of (10). For
P
the L∞ norm, since |χR (U )| ≤ dR and aR > 0, |ρ(U )| ≤ R̸=0 d2R aR = ρ(IN ) if ρ(U ) ≥ 0, while
R
R
1−X −β
β
convexity of t 7→ eβt on [−1, 1] yields ZN (β) = eβX dU ≤ ( 1+X
) dU = 12 (eβ + e−β ),
2 e + 2 e
−β
β
hence 1 − e /ZN (β) ≤ e /ZN (β) − 1. Thus ∥ρ∥L∞ = ρ(IN ) = Znt (β; N ).
5


Table 1: Exact 80-digit interval-certified single-plaquette hierarchy (Theorems 2.1 and 3.1) across
N ∈ {2, 3, 4, 6} and β ∈ {1, 4}. Upper bounds (hi ) are rounded strictly upward and lower bounds
(lo ) strictly downward. At N = 2, Riccati–Bessel saturation ∆Ric := uRic − ufund ≡ 0 is exact; for
N ≥ 3, ∆lo
Ric > 0 and κ6 < κ8 ≪ Znt grows rapidly with N and β.
N

β

uhi
fund

uhi
Ric

uhi
SD

∆lo
Ric

hi
Znt

4
κhi
6 (Z )

κhi
8 (D4 )

2
2
3
3
4
4
6
6

1
4
1
4
1
4
1
4

0.240194
0.658048
0.060127
0.279620
0.031331
0.129810
0.013889
0.055562

0.240194
0.658048
0.110008
0.387684
0.062285
0.237357
0.027758
0.109840

0.302776
0.693001
0.123106
0.414214
0.066373
0.250000
0.028549
0.112831

0.000000
0.000000
0.049881
0.108064
0.030953
0.107547
0.013868
0.054278

1.4049
10.1888
1.6398
31.1394
1.6761
41.3114
1.6995
47.8564

0.74065
4.29700
0.50012
5.63824
0.33377
3.45527
0.19583
1.32913

0.82430
5.06016
0.59641
7.51700
0.40557
4.96762
0.23269
1.89584

For part (2), we prove (11) by strong induction on |γ|. The base |γ| = 0 is trivial. For |γ| ≥ 1,
choose any edge e ∈ E(γ) incident to at least one plaquette in γ, and let Se := {p ∈ γ : e ∈ ∂p} with
1 ≤ ke := |Se | ≤ Np . No plaquette in γ \ Se depends on Ue , while each simple-cycle plaquette p ∈ Se
σ
traverses e exactly once, so Up = Wp,1 Ue p Wp,2 (σp ∈ {±1}) with Wp,1 , Wp,2 independent of Ue . By
Tonelli’s theorem and generalized Hölder’s inequality with ke equal exponents ke on the probability
space (SU(N ), dUe ),
Z
dUe
SU(N )

Y

σ
|ρ(Wp,1 Ue p Wp,2 )| ≤

p∈Se

Y
p∈Se

!1

Z

σ
|ρ(Wp,1 Ue p Wp,2 )|ke dUe

SU(N )

ke

|S |

= ∥ρ∥kLeke ≤ ∥ρ∥LNe p ,

where bi-invariance and inversion invariance of Haar measure render the integral identically independent of all remaining links, and Jensen’s inequality gives ∥ρ∥Lke ≤ ∥ρ∥LNp for ke ≤ Np . Factoring
this constant outside the remaining integrals over E(γ) \ {e} and applying the induction hypothesis
2m = ρ2m = (w /Z − 1)2m , and integrating
to γ \ Se yields
N
β
R (11). k When Np = 2m is even, |ρ|
termwise via wβ (U ) dU = ZN (kβ) yields (12). Strict monotonicity κ2 < κ6 < κ8 < ∥ρ∥L∞ holds
because |ρ| is continuous and nonconstant on SU(N ).P
For part (3),P
Fourier decomposition δ(det U = 1) = q∈Z (det U )q on U(N ) and Andréief’s identity
yield ZN (β) = q∈Z DN (q; x) [1, 2], with DN (−q; x) = det[Ij−k−q (x)] = det[Ik−j+q (x)] = DN (q; x)
via I−m = Im and matrix transposition. For any integer m ≥ 0 and x > 0, (m + r)! ≥ m! r! gives
m+2r
P
(x/2)m
0 < Im (x) = r≥0 (x/2)
m! I0 (x). For any q ≥ N − 1 and any permutation σ ∈ SN ,
r!(m+r)! ≤
P
the indices mj := j − σ(j) + q are nonnegative with mean N1 N
j=1 mj = q. Log-convexity of Γ
QN
QN
N
(Bohr–Mollerup) implies j=1 mj ! = j=1 Γ(mj + 1) ≥ Γ(q + 1) = (q!)N . Summing over the N !
Nq

permutations in the Leibniz expansion of DN (q; x) gives |DN (q; x)| ≤ N ! I0 (x)N (x/2)
. For q ≥
(q!)N

x/2 N
′ (β),
Q+1 ≥ N −1, consecutive upper bounds drop by at most Q+2
= r < 1, yielding (13). For ZN
′ (x) = 1 (I
differentiating row-by-row using Im
2 m−1 (x) + Im+1 (x)) and Im+1 (x) < Im−1 (x) (m ≥ 1)
m−1

m−1

(x/2)
(x/2)
′ (x)| ≤ I
yields |Im
m−1 (x) ≤ (m−1)! I0 (x) = m
m!

I0 (x); since mj ≤ q + N − 1, summing over N
N q−1

′ (q; β/N )| ≤ N ! I (x)N (q + N − 1) (x/2)
rows and dividing by N (from dx/dβ = 1/N ) gives |DN
0
(q!)N
+1
for q ≥ N , whose geometric tail ratio is at most Q+N
Q+N r ≤ 2r < 1.

4

Non-Perturbative Osterwalder–Seiler Convergence, Area Law,
and Glueball Mass Gap on 4D D4 vs. Z4

We compare finite periodic subvolumes Λ of the unit-edge-length hypercubic P
lattice Z4 (L = 4,
1
4
Np = 6, plaquette area A□ = 1) and the rescaled root lattice D4 = √2 {x ∈ Z : 4µ=1 xµ ∈ 2Z} (24
6


unit-length √
roots per site, 96 equilateral triangles incident to each site, L = 3, Np = 8, plaquette
area A∆ = 43 , site covolume vD4 = 12 ). Since two distinct plaquettes share at most one edge on
both lattices, the plaquette edge-adjacency graph is regular of open degree ∆Λ
pl = L(Np − 1) and
Λ
Λ
closed neighborhood size ∆cl = 1 + ∆pl :
4

4

4

D4
D4
4
(∆D
pl , ∆cl , mmin ) = (21, 22, 4).

(∆Zpl , ∆Zcl , mZmin ) = (20, 21, 6),

(14)

Here mΛ
γ: any polymer with a free edge e
min is the exact minimal size of a nonvanishing polymer
R
belonging to a unique p ∈ γ satisfies z(γ) = 0 because SU(N ) ρ(Ue±1 V ) dUe = 0. On D4 , covering
every edge of γ at least twice requires |γ| ≥ 4 (if |γ| ≤ 3, 2|E(γ)| ≤ 3|γ| ≤ 9 =⇒ |E(γ)| ≤ 4, which
accommodates at most 1 simple triangle), achieved uniquely by the 4-triangle tetrahedron ∂∆3 . On
Z4 , covering all 4 edges of one square requires 4 distinct adjacent squares, whose outer boundaries
require at least a 6th closing square, so |γ| ≥ 6 (achieved by the 3-cube ∂[0, 1]3 ).
Summing the squared flux Φp (dx1 ∧ dx2 )2 = 14 (r1,1 r2,2 − r1,2 r2,1 )2 over the 96 origin triangles of
unrescaled D4 gives exactly 48 × 41 = 12; dividing by 3 vertices per triangle and covolume 2 gives
the exact scale-invariant continuum-matching ratio 2 relative to Z4 . Hence at fixed bare coupling g02 ,
continuum-matched Wilson couplings satisfy
(
2N/β (Z4 ),
2N
N
cm
2
βZ4 = 2 ,
βD
=
⇐⇒
g
=
(15)
0,cm
4
g0
g02
N/β
(D4 ).
P∞

n solve g = z(1 + g)∆−1 on 0 < z ≤ z
max (∆) :=
1
(corresponding to 0 < g ≤ gmax (∆) := ∆−2 ). By Lagrange inversion, the rooted plane
P
n
subtree generating function R∆ (z) := z(1 + g(z))∆ = ∞
n=1 rn (∆)z has exact Raney coefficients

For any integer ∆ ≥ 3, let g(z) =

(∆−2)∆−2
(∆−1)∆−1

n=1 cn z


(∆ − 1)n
∆
rn (∆) =
(∆ − 2)n + 2
n−1

(n ≥ 1),

(16)

which upper-bound the number of connected plaquette sets γ of size n containing a fixed root
plaquette in any graph of maximum degree ∆. Explicitly, [r1 , . . . , r5 ](20) = [1, 20, 570, 19000, 692075]
−(∆Λ
pl −1) and
and [r1 , r2 , r3 ](21) = [1, 21, 630]. For g ∈ (0, gmax (∆Λ
pl )], define z(g) := g(1 + g)

Λ



mΛ
min −1

∆pl

aΛ (g) := ∆Λ
−
cl z(g)(1 + g)

X

n
rn (∆Λ
,
pl ) z(g)

n=1

κΛ
KP :=

sup

Λ

z(g) e−a (g) . (17)

g∈(0,gmax (∆Λ
pl )]

Theorem 4.1 (Certified Osterwalder–Seiler Convergence, Euclidean Area Law, and Glueball Mass
Gap). Let Λ be a finite subvolume (open/free boundary conditions embedded in R4 , or a periodic
4-torus) of 4D Z4 or D4 , let N ≥ 2, and suppose β > 0 satisfies κNpΛ (β; N ) < κΛ
KP .
1. Uniform-in-volume cluster convergence: For any witness gβ ∈ (0, gmax (∆Λ
pl )) with
P
Λ (g )
−a
a|γ|
β
κNpΛ (β; N ) ≤ z(gβ )e
, the Kotecký–Preiss condition
≤ a holds for
γ∋e p |z(γ)|e
1
Λ
every p ∈ P with a = a (gβ ), so |P | log ZΛ (β) converges absolutely and uniformly in |Λ|.
4

34987
6221
Evaluating (17) at rational witnesses g∗Z = 1000000
and g∗D4 = 200000
(both strictly below gmax )
certifies
4

κZKP ≥ 0.016570

4

(aZ∗ ≤ 0.093951),

4
κD
KP ≥ 0.014697

4
(aD
∗ ≤ 0.137086).

2. Universal ZN -homology calibration and Euclidean Wilson-loop area law: Let C
be any planar simple closed lattice loop lying in a 2-plane Π ⊂ R4 and enclosing Euclidean
area A(C) with perimeter |C|, and assume either open boundary conditions on Λ ⊂ R4 or
that Λ is a periodic 4-torus whose minimal homologically nontrivial 2-cycle area exceeds
2 A(C) (automatically satisfied for every fixed C in the thermodynamic limit |Λ| → ∞). Every
7


̸ 0 satisfies |S| ≥ A(C)/AΛ
p . Consequently,
p∈S ρ(Up ) dU =
Λ
Λ
for any strict interior witness gβ ∈ (0, gmax (∆pl )) with κNpΛ (β; N ) ≤ z(gβ )e−a (gβ ) , setting
Λ
w := zmax (∆Λ
pl ) and a := a (gβ ) gives
plaquette set S ⊆ P with

R

Tr U (C)

Q


|C|

Λ
⟨WC ⟩Λ,β ≤ ea 1 + NpΛ R∆Λ (w)
exp −σrig
(β; N ) A(C) ,
pl

yielding the uniform-in-volume strictly positive Euclidean string-tension lower bound
!
(
zmax (∆Λ
1
(Z4 ),
1
1
pl )
Λ
√
σrig (β; N ) := Λ ln
>
0,
=
Λ
Ap
AΛ
4/ 3 > 2.309401 (D4 ).
κNpΛ (β; N ) ea (gβ )
p

(18)

(19)

3. Certified Euclidean glueball mass gap: For any two plaquettes p0 , p1 ∈ P whose centroids
x0 , x1 have geodesic Euclidean separation |x1 − x0 |Λ,2 (equal to |x1 − x0 |2 in R4 on open
subvolumes and in the thermodynamic limit |Λ| → ∞), the connected plaquette correlation
G2 (p0 , p1 ) := ⟨χfund (Up0 )χfund (Up1 )⟩conn
Λ,β decays exponentially at rate at least
!
(
1
(Z4 ),
κΛ
Λ
Λ
Λ
KP
> 0,
ηgeom = √
mG (β; N ) := ηgeom ln
(20)
κNpΛ (β; N )
3 > 1.732050 (D4 ).
̸ ∅) contains
Proof. For part (1), any polymer γ incompatible with a fixed plaquette p (E(γ) ∩ ∂p =
at least one plaquette p′ in the closed neighborhood Ncl (p) of size ∆Λ
.
Since
every
nonvanishing
cl
|γ|
Λ
polymer satisfies |γ| ≥ mΛ
min and |z(γ)| ≤ κNp by Theorem 3.1(2), choosing gβ ∈ (0, gmax (∆pl )) with
z := z(gβ ) ≥ κNp ea (a := aΛ (gβ )) yields


mΛ
∞
min
X
X
X−1
n
Λ
n
|z(γ)| ea|γ| ≤ ∆Λ
rn (∆Λ
rn (∆Λ
= a,
cl
pl ) z = ∆cl R∆Λ (z) −
pl ) z
γ∋e p

pl

n=1

n=mΛ
min
′

which implies the Kotecký–Preiss condition γ ′ ̸∼γ |z(γ ′ )|ea|γ | ≤ a|γ| for every polymer γ [9].
R
Q
For part (2), let S ⊆ P satisfy Tr U (C) p∈S ρ(Up ) dU =
̸ 0. Expanding each ρ(Up ) =
P
2πik
/N
e
Ue at every link e ∈ E forces the existence
R̸=0 dR aR χR (Up ), center invariance Ue 7→ e
of a ZN -valued 2-chain q : S → ZN whose boundary satisfies ∂q ≡ C (mod N ). On open Λ ⊂ R4 , S
lies in R4 ; on a periodic 4-torus whose minimal homologically nontrivial 2-cycle area exceeds 2 A(C),
any 2-chain S wrapping the torus relative to a planar spanning surface S0 of C forms a nontrivial
2-cycle S − S0 of area > 2 A(C), so |S|AΛ
p > 2A(C) − A(C) = A(C) directly. For any non-wrapping
(null-homologous relative to S0 ) 2-chain S lifted to R4 , let πΠ : R4 → Π be orthogonal projection
onto the loop plane Π. For every point y ∈ int(C) \ πΠ (E(S)) (full 2-dimensional Lebesgue measure
A(C)), the affine orthogonal 2-plane Π⊥ + y has mod-N linking number lk(C, Π⊥ + y) ≡ 1 ̸≡ 0
(mod N ); hence Π⊥ +
Sy must intersect at least one plaquette p ∈ S, meaning y ∈ πΠ (p). Thus
int(C) \ πΠ (E(S)) ⊆ p∈S πΠ (p), and orthogonal-projection area contraction Area2 (πΠ (p)) ≤ AΛ
p
yields
X

A(C)
A(C) ≤
Area2 πΠ (p) ≤ |S| AΛ
.
p =⇒ |S| ≥
AΛ
p
P

p∈S

Now let ZbΛ (β) := ZΛ (β)/ZN (β)|P (Λ)| denote the normalized polymer partition function of (8), and
bΛ\F (β) by restricting the product in (8) to plaquettes with ∂p ∩ F = ∅.
for any edge set F define Z
R
bΛ (β; WC ) := 1 Tr U (C) Q
Expanding the normalized Wilson-loop integral Z
p∈P (Λ) (1 + ρ(Up )) dU
N
into S = SC ∪ Sext , where SC is the union of all edge-connected components of S intersecting C and
Sext is edge-disjoint from E(SC ) ∪ C, factorization of the Haar integral gives
bΛ\(E(S )∪C) (β)
Z
ZbΛ (β; WC ) X
C
=
wC (SC )
,
bΛ (β)
bΛ (β)
Z
Z
SC
Z
Y
1
Tr U (C)
ρ(Up ) dU.
wC (SC ) :=
N

⟨WC ⟩Λ,β =

p∈SC

8


Table 2: Certified non-perturbative Osterwalder–Seiler convergence radii βcrit (Theorem 4.1) comparing our edge-peeling LNp bound against L∞ character positivity across N ∈ {2, 3, 4, 6} on 4D
Z4 (mmin = 6, Np = 6) and D4 (mmin = 4, Np = 8). Edge-peeling expands βcrit by Θ(N ) (1.445×–
2
5.429×), and continuum-matched D4 reaches 35%–40% lower bare g0,cm
than Z4 .
N

Lattice

mΛ
min

2
2
3
3
4
4
6
6

Z4
D4
Z4
D4
Z4
D4
Z4
D4

6
4
6
4
6
4
6
4

Λ,lo
κKP

Λ,lo
βcrit,L
∞

Λ,lo
βcrit,L
Np

Gainlo
LNp /L∞

2,hi
g0,cm

0.016570
0.014697
0.016570
0.014697
0.016570
0.014697
0.016570
0.014697

0.01646
0.01461
0.01644
0.01459
0.01643
0.01459
0.01643
0.01459

0.02534
0.02113
0.04367
0.03386
0.05640
0.04362
0.08924
0.06918

1.538×
1.445×
2.656×
2.320×
3.431×
2.989×
5.429×
4.741×

157.85
94.65
137.38
88.58
141.83
91.69
134.46
86.73

|S |

C
Here wC (SC ) = 0 unless |SC | ≥ A(C)/AΛ
p , and |wC (SC )| ≤ κNp by Theorem 3.1(2) since
| N1 Tr U (C)| ≤ 1. By Kotecký–Preiss pinning (every edge e ∈ C is incident to Np < ∆cl plabΛ\(E(S )∪C) /Z
bΛ )| ≤ a(|SC | + |C|). Finally, distinct edgequettes, hence pins at most a), | log(Z
C
connected components of SC cannot share an edge of C; mapping each component to the first
edge of C it meets and choosing one of the
Q Np root plaquettes incident to that edge Λembeds all
valid SC injectively into the expansion of e∈C (1 + Np R∆pl (w)). Since gβ ∈ (0, gmax (∆pl )) strictly,
Λ

|SC | ≤ (κ ea /w)A(C)/Ap yields (18) and
a
κNp ea ≤ z(gβ ) < zmax (∆Λ
Np
pl ) = w, so factoring (κNp e /w)
Λ (β; N ) > 0 in (19).
strict positivity σrig
Λ

Λ

−a (gopt )
Λ
Λ ∈ (0, g
Λ
Λ
For part (3), let gopt
max (∆pl )) attain the continuous supremum κKP = z(gopt )e
Λ,lo
Λ
(Table 3 conservatively evaluates mΛ
G using the certified lower bound κKP ≤ κKP ), and set c :=
hj χfund (Upj )
c
Λ
ln(κΛ
at p0 , p1
KP /κNpΛ (β; N )) > 0, so κNp e = κKP . Perturbing wβ (Upj ) 7→ wβ (Upj )e

(j ∈ {0, 1}) replaces ρ(Upj ) by ρpj (Upj ; hj ) := wβ (Upj )ehj χfund (Upj ) /ZN (β; hj ) − 1. At h0 = h1 = 0,
the differentiated plaquette weight ρ̇pj (U ) := ∂hj ρpj 0 = (wβ (U )/ZN (β))(χfund (U ) − N ufund ) has
finite LNp (SU(N )) norm ∥ρ̇pj ∥LNp ≤ 2N (ZN (Np β)/ZN (β)Np )1/Np =: Ksrc (β, N ) independent of
bΛ (β; h0 , h1 ) expresses G2 (p0 , p1 ) as a sum over connected polymer clusters
|Λ|. Differentiating log Z
X meeting both ∂p0 and ∂p1 , each having total plaquette count ∥X∥ ≥ dpl (p0 , p1 ) − 1 in the
plaquette edge-adjacency graph; by heterogeneous edge-peeling generalized Hölder (the identical
induction of Theorem 3.1(2)), each differentiated source plaquette replaces one factor of κNp by
Ksrc (β, N ), contributing at most an overall |Λ|-independent factor (Ksrc /κNp )2 . Rescaling all
Λ ),
remaining polymer weights by ec|γ| preserves the Kotecký–Preiss condition at parameter aΛ (gopt
yielding |G2 (p0 , p1 )| ≤ C(β, N ) e−c dpl (p0 ,p1 ) uniformly in |Λ|. On Z4 , edge-adjacent unit squares have
4
centroids at Euclidean distance at most 1, so dZpl (p0 , p1 ) ≥ |x1 − x0 |Λ,2 . On D4 , the centroid of a
1
unit equilateral triangle lies at distance 2√
from each edge midpoint, so by the triangle inequality
3
√
4
edge-adjacent triangles have centroids separated by at most √13 , giving dD
(p
,
p
)
≥
3 |x1 − x0 |Λ,2
0
1
pl
and hence (20).

5

Discussion and Machine-Verified Reproducibility

Two structural features emerge from Tables 1–3 and Figure 1:
β
1. O(1) large-N bare coupling plateau: Because κNp (β; N ) = N
∥ Re Tr U ∥LNp + O((β/N )2 )
2
uniformly in N ≥ 2 at fixed β/N while the continuum-matched bare coupling is g0,cm
∝ N/β,
N
p
edge-peeling L cancels the N factor identically. As N grows from 2 to 6, the certified bare

9


Λ (using
Table 3: Certified non-perturbative Euclidean area-law string-tension lower bounds σrig
per-row optimal interior witness gβ ∈ (0, g∗Λ ] minimizing aΛ (gβ )) and glueball mass-gap lower bounds
Λ,lo
mΛ
coupling β across N ∈ {2, 3, 4, 6}. On 4D D4 , the
G (using κKP in (20)) at equal single-plaquette
√
√
−1
D4 =
4
exact geometric calibration factors A∆ = 4/ 3 and ηgeom
3 overcome the slightly tighter κD
KP
threshold to deliver 1.849×–2.163× stronger string tension and 1.168×–1.538× larger glueball mass
gap.

N

β

Z ,lo
σrig

4

D4 ,lo
σrig

Gainlo
σ

mZG ,lo

4

4 ,lo
mD
G

Gainlo
mG

2
2
3
3
4
4
6
6

1/200
1/100
1/100
1/50
1/80
1/40
1/50
1/25

1.8055
1.1123
1.6654
0.9695
1.6897
0.9964
1.6785
0.9852

3.9056
2.3013
3.4103
1.7933
3.4641
1.8549
3.4436
1.8340

2.163×
2.068×
2.047×
1.849×
2.050×
1.861×
2.051×
1.861×

1.6231
0.9299
1.4829
0.7872
1.5073
0.8141
1.4961
0.8029

2.4967
1.2961
2.1254
0.9196
2.1657
0.9650
2.1503
0.9495

1.538×
1.393×
1.433×
1.168×
1.436×
1.185×
1.437×
1.182×

lo , mlo
σrig
G

lo
βcrit

0.095
0.08

5.43×

Z4 L∞ (flat ≈ 0.0164)
4

4.0

6

Z L edge-peeling
D4 L8 edge-peeling

σ D4

2.05×

2.05×

1 )
(3, 100

1 )
(4, 80

4

mZ
G

D

mG 4

2.05×

3.0

3.43×

0.06

4

σZ

2.16×

2.66×

2.0

0.04
1.54×

1.0

0.02

2

3

4

6

(N, β)

N

1 )
(2, 200

1 )
(6, 50
lo
and gap mlo
(b) Euclidean string tension σrig
G

lo
(a) Convergence radius βcrit
(N )

Figure 1: Visual comparison of the certified non-perturbative bounds in Tables 2–3. (a) Edge-peeling
LNp expands the Osterwalder–Seiler convergence radius βcrit linearly in N (1.54×–5.43× on Z4
and 1.45×–4.74× on D4 ) over the flat L∞ bound, stabilizing the continuum-matched bare coupling
2
threshold g0,cm
at an N -independent plateau (≈ 87–95 on D4 vs. ≈ 134–158 on Z4 ). (b) At equal
single-plaquette coupling β, D4 triangular geometry delivers 2.05×–2.16× stronger Euclidean string
tension σrig and 1.43×–1.54× larger glueball mass gap mG than Z4 .
2,hi
coupling threshold g0,cm
stabilizes at a finite N -independent plateau (134.46 on Z4 and 86.73
on D4 , a 35%–40% improvement on D4 ), whereas L∞ diverges linearly as O(N ).

2. Geometric confinement amplification on 4D D4 : Although D4 ’s higher link incidence
4
(Np = 8 vs. 6) and smaller minimal closed cage (mmin = 4 vs. 6) tighten κD
= 0.014697
KP√
4
−1
Z
slightly below√κKP = 0.016570, the exact Euclidean calibration factors A∆ = 4/ 3 ≈ 2.3094
D4 =
and ηgeom
3 ≈ 1.7321 dominate decisively, yielding 1.849×–2.163× larger certified physical
string tension and 1.168×–1.538× larger physical glueball mass gap across all tested groups
and couplings.
All 24 rows of Tables 1–3 are certified by the standalone zero-float 80-digit mpmath.iv script
certify ym222.py (AST-audited for zero floating-point literals or calls), using exact interval power
series for Im (x) and Im+1/2 (x), certified Bars–Green tail bounds (13), exact rational bisection,
and strict outward decimal rounding. Four independent pytest checks (test ym222.py) verify
exact SU(2) Bessel identities, D4 root-system geometry (24 roots, 96 origin triangles, Np = 8,
continuum-matching factor 2), Raney counts, and monotonicity. Five standalone theorems in
10


Core.lean compile under Lean 4.36.0 (-DwarningAsError=true) with literally zero axioms (neither
propext, Classical.choice, Quot.sound, nor Lean.ofReduceBool), formally certifying universal
all-N discrete Cauchy–Schwarz, Riccati–Casimir matching 2(N 2 /2 − 1) + 1 = N 2 − 1, D4 /Z4
combinatorial
invariants,
all vanishing-order Raney counts, and the geometric dominance bounds
√
√
4/ 3 > 2.3094 and 3 > 1.7320.

References
[1] Itzhak Bars and Frederic Green. Complete integration of U(N ) lattice gauge theory in a large-N
limit. Physical Review D, 20(12):3311–3330, 1979.
[2] Richard C. Brower, Paolo Rossi, and Chung-I Tan. The external field problem for QCD. Nuclear
Physics B, 190(4):699–718, 1981.
[3] William Celmaster. Gauge theories on the body-centered hypercubic lattice. Physical Review
D, 26(10):2955–2964, 1982.
[4] Sourav Chatterjee. Wilson loop expectations in SU(N ) lattice gauge theory. Communications
in Mathematical Physics, 377(1):307–340, 2020.
[5] John H. Conway and Neil J. A. Sloane. Sphere Packings, Lattices and Groups. Springer, New
York, 3rd edition, 1999.
[6] Jean-Michel Drouffe and Jean-Bernard Zuber. Strong coupling and mean field methods in
lattice gauge theories. Physics Reports, 102(1–2):1–119, 1983.
[7] Lluı́s Eriksson. Exact all-SU(n) non-abelian Peierls action floors, 3+3 Bianchi star bounds, and
large-field polymer suppression on four-dimensional d4 vs. Z4 . AI Research Repository, 2026.
ARR-2026-6YFZ1AP9SR8HAB2F.
[8] Roberto Fernández and Aldo Procacci. Cluster expansion for abstract polymer models: new
bounds from an old approach. Communications in Mathematical Physics, 274(1):123–140, 2007.
[9] Roman Kotecký and David Preiss. Cluster expansion for abstract polymer models. Communications in Mathematical Physics, 103(3):491–498, 1986.
[10] Gernot Münster. High temperature expansions for the free energy of vortices, respectively the
string tension in lattice gauge theories. Nuclear Physics B, 180(1):23–60, 1981.
[11] Konrad Osterwalder and Erhard Seiler. Gauge field theories on a lattice. Annals of Physics,
110(2):440–471, 1978.
[12] Erhard Seiler. Gauge Theories as a Problem of Constructive Quantum Field Theory and
Statistical Mechanics, volume 159 of Lecture Notes in Physics. Springer, Berlin, 1982.
[13] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.

11
