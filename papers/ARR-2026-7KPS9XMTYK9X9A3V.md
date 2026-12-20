# Universal Conservation Laws, Dimensional Thresholds, and Non-Negative Unit-Hypercube O(a^2)-Improved Lattice Gauge Actions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7KPS9XMTYK9X9A3V/](https://airr.science/papers/ARR-2026-7KPS9XMTYK9X9A3V/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7KPS9XMTYK9X9A3V/ARR-2026-7KPS9XMTYK9X9A3V-v1.pdf](https://airr.science/papers/ARR-2026-7KPS9XMTYK9X9A3V/ARR-2026-7KPS9XMTYK9X9A3V-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7KPS9XMTYK9X9A3V` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics, hep-lat
- **Keywords:** lattice Yang-Mills theory, Symanzik improved gauge action, unit-hypercube action, site-reflection positivity, link-reflection positivity, Farkas LP duality, Bernstein positivity certificate, Weingarten calculus, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.00/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267kps9xmtyk9x9a3v.v1](https://n2t.net/ark:/77985/a1arr20267kps9xmtyk9x9a3v.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Conservation Laws, Dimensional Thresholds, and Non-Negative Unit-Hypercube O(a^2)-Improved Lattice Gauge Actions. AIRR.SCIENCE, ARR-2026-7KPS9XMTYK9X9A3V (v1). https://airr.science/papers/ARR-2026-7KPS9XMTYK9X9A3V/

```bibtex
@article{arr_2026_7kps9xmtyk9x9a3v,
  author  = {Lluis Eriksson},
  title   = {{Universal Conservation Laws, Dimensional Thresholds, and Non-Negative Unit-Hypercube O(a^2)-Improved Lattice Gauge Actions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7KPS9XMTYK9X9A3V (v1)},
  url     = {https://airr.science/papers/ARR-2026-7KPS9XMTYK9X9A3V/},
}
```

## Abstract

Tree-level O(a^2)-improved Luscher-Weisz (Symanzik) lattice gauge actions use temporal-span-2 rectangles (c_1 = -1/12), retaining classical coercivity (S_Sym >= S_0) but destroying Osterwalder-Seiler reflection positivity and introducing unphysical ghost poles. Within unit-hypercube loops of length <= 6, no non-negative non-Abelian O(a^2)-improved action exists in d >= 4. Here we establish five exact results for unit-hypercube and temporal-span-<= 1 actions in d >= 4: (1) Every finite O(d, Z)-invariant action with temporal span <= 1 is automatically a unit-hypercube action and obeys the kinematic identity a_1 + 2 a_2 + a_3 = -(1/24) w_norm (locking a_3 = -1/24 in the fixed path-ordered link convention), while in 4D its quadratic kernel collapses to a universal 3-parameter form with K_{eff,--}(pi, pi, 0) = -24 a_1, forbidding strict Gaussian link reflection positivity whenever a_1 = 0; more generally, any spatial-O(d-1, Z)-invariant temporal-span-<= 1 action preserves site reflection positivity and has at most d - 2 finite k_hat_0^2-roots, all real when B_T > 0. (2) Classifying all 13 O(d, Z) unit-hypercube orbits of length <= 8 yields 4D non-negative non-Abelian solutions with sharp maximal plaquette weight max c_0 = 1/3 (unique LP dual (1/3, -16, -24)), headed by S_HC9 = (1/3) S_0 + (1/72) S_9 and S_HC11 = (1/3) S_0 + (1/48) S_11, and exact length-<= 8 feasibility thresholds d_c^{NA}(8) = 6 (non-Abelian) and d_c^{Ab}(8) = 9 (pure U(1)). (3) Every 4D unit-hypercube O(a^2)-improved free gluon action depends on a single parameter alpha_2 in R; exact degree-(2,2,2) Bernstein expansions prove global marginal Gaussian link reflection positivity iff alpha_2 >= 1/6 (degeneracies on T^3 confined to three face-diagonals for alpha_2 > 1/6, extending to three edges at alpha_2 = 1/6), separating S_HC9 (alpha_2 = 4/9) and S_{HC(2/5)} (alpha_2 = 8/45) from S_HC11 =_free S_HC7 (alpha_2 = 0). (4) At fixed even torus size L >= 4, a 12-edge spatial-chair observable under one-cut temporal gauge fixing proves strong-coupling link-RP breakdown across c_0 S_0 + c_9 S_9 + c_11 S_11 with exact leading correlator -(beta_tilde^2 / N^2)((1/8) c_9^2 + (1/4) c_11^2) for all SU(N) (N >= 3) and U(1). (5) We certify unit-normalized O(a^4) eigenvalues, dual-interval 4D dispersion spectra, and a local conditional stability margin on w_norm = 1, a_1 <= 0. Supporting algebraic, combinatorial, and Bernstein inequalities are verified across four layers: pure-Init Lean 4.36.0 (27 audited declarations, 0 sorry), zero-float exact-Q SymPy (AST=(0,0,0)), dual 256-bit Arb / 85-digit mpmath.iv intervals, and nonlinear 4D/2D SU(N) lattice gauge tests.

## Full Text

Universal Conservation Laws, Dimensional
Thresholds, and Non-Negative Unit-Hypercube
O(a2)-Improved Lattice Gauge Actions
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 17, 2026
Abstract
Tree-level O(a )-improved Lüscher–Weisz (Symanzik) lattice gauge actions use temporalspan-2 rectangles (c1 = −1/12), retaining classical coercivity (SSym ≥ S0 ) but destroying
Osterwalder–Seiler reflection positivity and introducing unphysical ghost poles. Within unithypercube loops of length ≤ 6, no non-negative non-Abelian O(a2 )-improved action exists in
d ≥ 4. Here we establish five exact results for unit-hypercube and temporal-span-≤ 1 actions
in d ≥ 4: (1) Every finite O(d, Z)-invariant action with temporal span ≤ 1 is automatically a
1
unit-hypercube action and obeys the kinematic identity a1 + 2a2 + a3 = − 24
wnorm (locking
1
a3 = − 24 in the fixed path-ordered link convention), while in 4D its quadratic kernel collapses
to a universal 3-parameter form with Keff,−− (π, π, 0) = −24a1 , forbidding strict Gaussian
link reflection positivity whenever a1 = 0; more generally, any spatial-O(d − 1, Z)-invariant
temporal-span-≤ 1 action preserves site reflection positivity and has at most d − 2 finite
k̂02 -roots, all real when BT ≻ 0. (2) Classifying all 13 O(d, Z) unit-hypercube orbits of
length ≤ 8 yields 4D non-negative non-Abelian solutions with sharp maximal plaquette
1
weight max c0 = 1/3 (unique LP dual (1/3, −16, −24)), headed by SHC9 = 13 S0 + 72
S9 and
1
1
NA
SHC11 = 3 S0 + 48 S11 , and exact length-≤ 8 feasibility thresholds dc (8) = 6 (non-Abelian)
2
and dAb
c (8) = 9 (pure U(1)). (3) Every 4D unit-hypercube O(a )-improved free gluon action
depends on a single parameter α2 ∈ R; exact degree-(2, 2, 2) Bernstein expansions prove
global marginal Gaussian link reflection positivity iff α2 ≥ 1/6 (degeneracies on T3 confined
to three face-diagonals for α2 > 1/6, extending to three edges at α2 = 1/6), separating SHC9
(α2 = 4/9) and SHC (2/5) (α2 = 8/45) from SHC11 ≡free SHC7 (α2 = 0). (4) At fixed even
torus size L ≥ 4, a 12-edge spatial-chair observable under one-cut temporal gauge fixing
proves strong-coupling link-RP breakdown across c0 S0 + c9 S9 + c11 S11 with exact leading
β̃ 2 1 2
1 2
correlator − N
2 ( 8 c9 + 4 c11 ) for all SU(N ) (N ≥ 3) and U(1). (5) We certify unit-normalized
4
O(a ) eigenvalues, dual-interval 4D dispersion spectra, and a local conditional stability
margin on wnorm = 1, a1 ≤ 0.
2

1

Introduction

A central structural tension in constructive and numerical lattice gauge theory is the trade-off
between Symanzik O(a2 ) discretization improvement and reflection positivity. The Wilson
plaquette action [1] satisfies Osterwalder–Seiler site and link reflection positivity [2, 8] and
real positive gluon dispersion across the entire Brillouin zone, but carries O(a2 ) discretization
errors. Conversely, the tree-level O(a2 )-improved Lüscher–Weisz (Symanzik) action [3, 5, 6]
adds 1 × 2 rectangular loops with negative weight crect = −1/12. Although tree-level Symanzik
still satisfies classical Wilson coercivity (via the unitary triangle bound ℓ(U V ) ≤ 2ℓ(U ) + 2ℓ(V ),
1
each plaquette belongs to four rectangles so Srect ≤ 8S0 and SSym = 53 S0 − 12
Srect ≥ S0 ), its
temporal-span-2 rectangles destroy standard Osterwalder–Seiler site and link reflection positivity
1


Table 1: Structural comparison across canonical 4D lattice gauge actions. “ci ≥ 0” indicates nonnegative loop weights (positive on occupied orbits); “Site-RP” denotes Osterwalder–Seiler site
reflection positivity on an even torus (failing for temporal-span-2 Symanzik [5], holding for every
real temporal-span-≤ 1 pure-gauge action); “k̂02 -roots” reports the gauge-reduced pole polynomial
z 2 +q 2 2
in z = k̂02 : for Symanzik at (p, 0, 0) with q = p̂2 , det Msp (z)/z = (1+ z+q
12 )(z+q+ 12 ) has degree
5 (two transverse quadratic factors plus a longitudinal electric ghost at z = −12 − q), whereas
temporal-span-≤ 1 actions with BT ≻ 0 have at most 2 finite roots (counting multiplicity), all
real (note that real z > 4 gives oscillatory energies E = Ere + iπ); “Gauss link-RP” denotes
Keff (⃗
p) ⪰ 0 on T3 \ {0}; “Non-pert. link-RP” summarizes Theorem 4 at small β̃ for SU(N )
(N ≥ 3) and U(1) (and [12] for 6-link actions).
Action

ci ≥ 0

Wilson S0
Yes (c0 = 1)
1
Symanzik (LW)
No (c1 = − 12
)
6-link HC [12]
No (NA, d ≥ 4)
SHC11 (α2 = 0)
Yes (c0 = 31 )
4
SHC9 (α2 = 9 )
Yes (c0 = 13 )
8
SHC (2/5) (α2 = 45
) Yes (c0 = 13 )

O(a2 ) Site-RP
No
Yes
Yes
Yes
Yes
Yes

k̂02 -roots

Gauss link-RP Non-pert. link-RP

All β
≤ 2 real
Strict (> 0)
No [5] Deg. 5 (complex)
No
All β
≤ 2 real
No (α2 = 0)
All β
≤ 2 real
No (α2 < 61 )
All β
≤ 2 real
Marginal (≥ 0)
All β
≤ 2 real
Marginal (≥ 0)

All β
No [5]
Fails [12]
Fails O(β̃ 2 )
Fails O(β̃ 2 )
Fails O(β̃ 2 )

E(π, π, π)
2.6339 (51.6%)
Complex pair
Oscill. (+iπ)
Oscill. (+iπ)
2.2072 (59.4%)
5.2040 (4.36%)

[5] and introduce extra ghost poles in the free gluon propagator, including a real ghost pole
at p⃗ = 0 (Eghost (0) = arccosh(7) ≈ 2.6339), a longitudinal electric ghost at z = −12 − p̂2 , and
transverse complex-conjugate ghost pairs above the collision threshold [5, 12].
Restricting the action to loops inside a unit hypercube {0, 1}d enforces temporal span at
most 1, which automatically preserves Osterwalder–Seiler site reflection positivity on an even
periodic torus at all couplings β > 0 for any finite real pure-gauge linear combination [2, 8],
while requiring non-negative loop weights (ci ≥ 0) guarantees termwise positivity and immediate
Wilson coercivity S ≥ c0 S0 . However, as also documented in [12], the first three rows of Table 2
show directly that among unit-hypercube loops of length at most 6 (O0 , O1 , O2 , all using at most
3 axes), 2a1,i (d)+3a2,i (d) < 0 for all d ≥ 4 (forbidding non-negative non-Abelian O(a2 )-improved
actions in d ≥ 4) and every 3-axis loop has α2 ≡ 0 identically (causing Gaussian link-RP failure
at (π, π, π) even for signed 6-link actions).
In this work we resolve five mathematical questions for unit-hypercube gauge actions:
1. What universal constraints govern all finite temporal-span-≤ 1 and unit-hypercube lattice
gauge actions of arbitrary loop length and arbitrary real weights?
2. Does extending unit-hypercube loops to length 8 yield non-negative non-Abelian O(a2 )improved actions in d = 4, what is the sharp maximal plaquette weight c0 , and in what
exact dimensions dc do length-≤ 8 non-negative non-Abelian and Abelian actions cease to
exist?
3. Which 4D unit-hypercube O(a2 )-improved actions satisfy global marginal Gaussian link
reflection positivity across the 3D Brillouin zone, and what is their exact degeneracy locus?
4. Do the optimal non-negative length-8 actions satisfy non-perturbative link reflection
positivity at small coupling, or does an exact obstruction persist when Gauss’s law is
retained?
5. How do the certified 4D dispersion branches, unit-normalized O(a4 ) null-wave eigenvalues,
and conditional weak-coupling stability margins compare across canonical actions?
Table 1 summarizes the structural landscape established by Theorems 1–5. Section 8 and
Appendix A document the exact scope of each of the four verification layers and distinguish
formalized algebraic consequences from exact computations, numerical checks, and analytical
arguments.
2


2

Lattice Gauge Actions, Dimension-6 Basis, and Reflection
Positivity

Let Λ = (Z/LZ)d be a d-dimensional hypercubic torus (d ≥ 4, L ≥ 4 even) with link variables
Uµ (x) ∈ G, where G is SU(N ) (N ≥ 2) or U(1) (N = 1). A closed lattice loop C of length
2k is a finite cyclic sequence of directed steps (a1 , s1 ), . . . , (a2k , s2k ) with ar ∈ {0, . . . , d − 1}
and sr ∈ {±1} returning to its basepoint. A loop is non-backtracking if consecutive steps
(cyclically) never satisfy ar+1 = ar and sr+1 = −sr , and simple if all 2k visited vertices are
distinct. Lifting a contractible loop C to Zd (avoiding periodic-seam ambiguity), we call C a
unit-hypercube loop if its lifted vertex set lies in a translate of {0, 1}d , and of temporal span
at most 1 if maxv∈C v0 − minv∈C v0 ≤ 1. Note that because O(d, Z) contains all coordinate
permutations, an O(d, Z)-invariant action has temporal span ≤ 1 if and only if every loop is a
unit-hypercube loop; by contrast, allowing only spatial O(d − 1, Z) and time-reversal invariance
yields the strictly broader anisotropic class of temporal-span-≤ 1 actions (e.g. actions including
spatial 1 × 2 rectangles).
For each O(d, Z)-orbit Oi of unoriented closed loops anchored per lattice site (counting each
unoriented geometric loop once per translate), define the dimensionless orbit action
Si [U ] =

X

X

x∈Λ C∈Oi (x)

1
Re Tr W (C) ,
1−
N


(1)

and consider finite linear combinations S[U ] =
c S [U ] with ci ∈ R. For a smooth antiRa i i i
Hermitian gauge field Aµ (x) ∈ g (Uµ (x) = P exp 0 Aµ (x+sêµ ) ds, Fµν = ∂µ Aν −∂ν Aµ +[Aµ , Aν ]),
the classical small-a expansion of any finite O(d, Z)-invariant action takes the Lüscher–Weisz
dimension-6 form [5, 4]
P

a4−d
S[U ] =
N

Z

h

i

dd x wnorm L4 + a2 (a1 I1 + a2 I2 + a3 I3 ) + O(a4 ) ,

(2)

where
L4 = −
I2 = −

1X
2
Tr(Fµν
),
4 µ,ν
X

I1 = −

X

Tr (Dµ Fµν )2 ,


µ,ν

Tr (Dµ Fνρ ) ,

I3 = −

2

X

Tr

ν

µ,ν,ρ

X

Dµ Fµν

2

!

.

(3)

µ

By the Bianchi identity Dµ Fνρ +Dν Fρµ +Dρ Fµν = 0 and integration by parts, with anti-Hermitian
P
Fµν and C3 = µ,ν,ρ Tr(Fµν Fνρ Fρµ ), the integrated invariants obey
Z

dd x I2 = 2

Z

dd x I3 + 4

Z

dd x C3

(4)

(for instance, on the constant SU(2) background A0 = iσ1 , A1 = iσ2 , A2 = iσ3 , A3 = 0, direct
calculation gives (I2 , I3 , C3 ) = (384, 384, −96), satisfying 384 = 2 · 384 + 4(−96)). Since C3 ≡ 0
for U(1):
• Non-Abelian on-shell O(a2 ) improvement requires wnorm = 1, a1 = 0, and a2 = 0 (I3
vanishes on the Yang–Mills equations of motion Dµ Fµν = 0 [5]).
• Off-shell O(a2 ) improvement additionally requires a3 = 0.
• Abelian (U(1)) on-shell O(a2 ) improvement requires only wnorm = 1 and a1 = 0.
1
For the Wilson plaquette orbit O0 , wnorm = 1, a1 = − 24
, and a2 = a3 = 0.
d
On the even periodic torus Λ = (Z/LZ) , define two standard Osterwalder–Seiler reflections
[2, 8]:

3


• Site reflection Θ0 : reflects across x0 = 0 and x0 = L/2 via x0 7→ −x0 (mod L), with
(0)
(0)
positive half-lattice Λ+ = {0 ≤ x0 ≤ L/2} (boundary slices x0 ∈ {0, L/2}) and Λ− =
{L/2 ≤ x0 ≤ L}. On link variables, (θ0 U )j (x0 , ⃗x) = Uj (−x0 , ⃗x) for spatial links j ≥ 1 and
(θ0 U )0 (x0 , ⃗x) = U0 (−x0 − 1, ⃗x)† for temporal links. The antilinear operator Θ0 acts on
(0)
observables F supported on links inside Λ+ by (Θ0 F )[U ] = F [θ0 U ]. An action is site
reflection positive (site-RP) at β > 0 if ⟨F Θ0 F ⟩β ≥ 0 for all such F .
• Link reflection Θ1/2 : reflects across the two half-integer hyperplanes x0 = 12 and x0 =
(1/2)

L+1
2 , mapping x0

7
→
1 − x0 (mod L), with positive half-lattice Λ+
= {1 ≤ x0 ≤
L/2} (containing no crossing temporal links at x0 = 0 or x0 = L/2), (θ1/2 U )j (x0 , ⃗x) =
Uj (1 − x0 , ⃗x), (θ1/2 U )0 (x0 , ⃗x) = U0 (−x0 , ⃗x)† , and (Θ1/2 F )[U ] = F [θ1/2 U ] for observables
(1/2)

supported strictly on links inside Λ+ . An action is link reflection positive (link-RP) at
β > 0 if ⟨F Θ1/2 F ⟩β ≥ 0 for all such F .
For any finite pure-gauge action supported strictly on temporal-span-≤ 1 loops with any real
weights ci ∈ R, no loop crosses the site-reflection cuts x0 = 0 or x0 = L/2. Therefore the action
splits cleanly as S[U ] = S+ [U ] + S+ [θ0 U ] + Sbdry [Ubdry ], where S+ depends only on links in
(0)
Λ+ and Sbdry depends only on links strictly inside the reflection hyperplanes x0 ∈ {0, L/2}.
Conditioning on the boundary links Ubdry produces
Z ⟨F Θ0 F ⟩β =

Z

dUbdry e−βSbdry [Ubdry ]

Z

dU+ F (U+ , Ubdry ) e−βS+ [U+ ,Ubdry ]

2

≥0

(5)

identically at all β > 0 [2, 8]. In particular, site-RP guarantees that the squared two-slice
transfer matrix is positive semidefinite, implying even-step Bachas concavity [7] and monotone
effective masses at even separations t = 2, 4, 6, . . . What distinguishes non-negative weights
(ci ≥ 0) with c0 > 0 from signed temporal-span-≤ 1 actions is termwise positivity, immediate
Wilson coercivity S ≥ c0 S0 , and (for α2 ≥ 61 ) global marginal Gaussian link-RP.
To analyze link-RP in the weak-coupling (Gaussian) regime, switch from the anti-Hermitian
P
continuum potential above to a Hermitian Lie-algebra field Aµ (x) = a Aaµ (x)T a normalized
to Tr(T a T b ) = δ ab and set Uµ (x) = exp(igaAµ (x)). On a finite torus Λ, momenta take discrete
values in (2πZ/L)d ; extending the resulting finite trigonometric-polynomial symbol Mµν (k) to
the continuous Brillouin-zone torus Td = (R/2πZ)d via midpoint-symmetric Fourier phases
R
dd k ik·(x+êµ /2) a
Aaµ (x) = Td (2π)
Ãµ (k), with k̂µ = 2 sin(kµ /2) and uµ = sin2 (kµ /2) = k̂µ2 /4 ∈ [0, 1],
de
direct expansion gives
g 2 a2 X
dd k a
Squad =
Ã (−k)Mµν (k)Ãaν (k).
2N a Td (2π)d µ
Z

(6)

Factoring out the overall coupling and trace prefactor g 2 a2 /N yields the normalized quadratic
R
dd k
action per color generator S (2) = 12 Td (2π)
d Ãµ (−k)Mµν (k)Ãν (k) with Ward identity M (k)k̂ = 0.
Whenever S has temporal span at most 1, the spatial block Msp is strictly affine in z := k̂02 =
2(1 − cos k0 ), while M00 is independent of k0 and the mixed entries M0j are linear in k̂0 :
!

M (k0 , p⃗) =

σ00 (⃗
p)
−k̂0 v(⃗
p)T
.
−k̂0 v(⃗
p) Bsp (⃗
p) + k̂02 Asp (⃗
p)

(7)

Integrating out A0 (k) on σ00 (⃗
p) > 0 (exact Gaussian Gauss-law projection) yields the effective
3 × 3 spatial quadratic form
Meff (k0 , p⃗) = Bsp (⃗
p) + k̂02 Keff (⃗
p),

Keff (⃗
p) = Asp (⃗
p) −
4

v(⃗
p)v(⃗
p)T
,
σ00 (⃗
p)

(8)


satisfying Keff (⃗
p)p⃗ˆ = 0 and Bsp (⃗
p)p⃗ˆ = 0. Since k̂02 = 2 − 2 cos k0 , Keff (⃗
p) is the Gauss-law-reduced
nearest-neighbor cross-slab temporal coupling between x0 = 0 and x0 = 1.
Definition 1 (Strict and Marginal Gaussian Link-RP). A temporal-span-≤ 1 4D lattice gauge
action satisfies marginal Gaussian link-RP if σ00 (⃗
p) > 0, Bsp (⃗
p) is strictly positive definite on p⃗ˆ⊥ ,
3
and Keff (⃗
p) ⪰ 0 for all p⃗ ∈ T \ {0}. It satisfies strict Gaussian link-RP if in addition Keff (⃗
p) ≻ 0
on p⃗ˆ⊥ for all p⃗ ∈ T3 \ {0}.
On the (d − 2)-dimensional transverse subspace p⃗ˆ⊥ (dimension 2 in d = 4, writing BT , KT
for the restrictions of Bsp , Keff ), the finite propagator poles are determined by the generalized
eigenproblem
BT (⃗
p) ϵ = (2 cosh E − 2) KT (⃗
p) ϵ

(z := k̂02 = 2 − 2 cosh E).

(9)

When BT ≻ 0 and KT ≻ 0, all d − 2 generalized eigenvalues satisfy z < 0 (cosh E > 1), yielding
strictly real positive energies E(⃗
p) ∈ (0, ∞). When BT ≻ 0 and KT has a zero eigenvalue, the
corresponding branch decouples (z → −∞, E → ∞ as the singular point is approached from the
KT ≻ 0 side). When BT ≻ 0 and KT has a negative eigenvalue, the corresponding finite root
T
z ∈ R is still real with cosh E = 1 − 2|ϵϵ TBKT ϵϵ| < 1; whenever ϵT BT ϵ > 4|ϵT KT ϵ|, cosh E < −1
T

(z > 4), producing an oscillatory transfer-matrix eigenvalue −e−Ere < 0 (E = Ere + iπ) and
violating Gaussian link-RP.

3

Theorem 1: Unit-Hypercube Kinematic Identity, Propagator
Structure, and Marginal Link-RP Ceiling

Theorem 1 (Universal Unit-Hypercube Kinematic Identity, Temporal-Span-≤ 1 Propagator
P
Structure, and 4D Marginal Link-RP Ceiling). Let S = C cC SC be a finite lattice gauge action
in dimension d ≥ 4 with arbitrary real weights cC ∈ R and arbitrary finite loop lengths.
1. (Universal Unit-Hypercube Kinematic Identity) Assume S is O(d, Z)-invariant and has
temporal span at most 1 (equivalently, every loop lies in a translate of {0, 1}d ). Then its
continuum coefficients in (2) obey
a1 + 2a2 + a3 = −

1
wnorm .
24

(10)

2. (Off-Shell No-Go and EOM Lock-In in the Fixed Field Convention) Under the hypotheses
of Part 1 and in the fixed path-ordered link-to-continuum map and basis (2) (prior to local
O(a2 ) field redefinitions), no normalized (wnorm = 1) unit-hypercube action of any finite
loop length can satisfy a1 = a2 = a3 = 0, and every on-shell O(a2 )-improved unit-hypercube
1
action (wnorm = 1, a1 = a2 = 0) has a3 = − 24
.
3. (Propagator Degree Reduction and Conditional Reality of Finite k̂02 -Roots) Assume only
spatial-O(d − 1, Z) and time-reversal invariance (without requiring temporal-spatial axis
exchange) and temporal span at most 1. Then M (k0 , p⃗) has the block form (7) with
spatial block Msp and Gauss-reduced kernel Meff (k0 , p⃗) strictly affine in z = k̂02 . On any
momentum p⃗ ∈ Td−1 \ {0} with σ00 (⃗
p) > 0, the gauge-reduced dispersion polynomial
det(BT (⃗
p) + zKT (⃗
p)) = 0 has degree at most d − 2 in z (at most 2 in d = 4), admitting zero
additional higher-temporal-derivative ghost branches. Moreover, whenever BT (⃗
p) ≻ 0 (which
3
holds globally on T \ {0} for every 4D unit-hypercube action in the normalized dispersionimproved family (α0 , α1 ) = (1, − 31 ) for all α2 ∈ R, since wij (0, um ) = 1 − 13 um ≥ 23 > 0,
and for every normalized action with ci ≥ 0, c0 > 0, since termwise positivity gives
M ⪰ c0 MWilson and hence BT ⪰ c0 BTWilson ≻ 0), all finite roots z = k̂02 are strictly real
5


(zero complex-conjugate z-poles anywhere in the Brillouin zone). They yield d − 2 strictly
real positive energies E(⃗
p) ∈ (0, ∞) (no oscillatory +iπ or E → ∞ decoupled branches) if
and only if KT (⃗
p) ≻ 0.
4. (Universal 3-Basis Representation and Marginal Gaussian Link-RP Ceiling in 4D) Under
the hypotheses of Part 1 in d = 4, in midpoint-symmetric link conventions the quadratic
gluon action takes the exact three-parameter form
2S (2) (k) =


X

α0 + α1 (uρ + uσ ) + α2 uρ uσ


2

k̂µ Ãν (k) − k̂ν Ãµ (k) ,

(11)

0≤µ<ν≤3

where {ρ, σ} = {0, 1, 2, 3} \ {µ, ν}, α0 = wnorm , and
α0 α1
−
.
(12)
a1 = −
24
8
Furthermore, whenever the Gauss-law denominator is non-zero so that the Schur complement Keff is defined, namely σ00 (π, 0, 0) = 4α0 ̸= 0 (resp. σ00 (π, π, 0) = 8(α0 + α1 ) ̸= 0,
both holding automatically for every normalized dispersion-improved action), the cross-slab
coupling Keff (⃗
p) obeys the two parameter-independent identities
1
Keff,⊥ (π, 0, 0) = α0 + 2α1 = wnorm − 16a1 ,
3
Keff,−− (π, π, 0) = α0 + 3α1 = −24a1 ,

(13)
(14)

where Keff,⊥ acts on (0, 1, 0), (0, 0, 1) and Keff,−− is the in-plane antisymmetric eigenvalue
on ϵ−− = √12 (1, −1, 0) (whose value is independent of σ00 since v ⊥ ϵ−− ). In particular,
every normalized dispersion-improved (a1 = 0) 4D unit-hypercube action of any loop length
has Keff,−− (π, π, 0) ≡ 0, forbidding strict Gaussian link-RP.
Proof. Part 1. Consider the smooth purely temporal Abelian wave A1 (x) = ε cos(ωx0 ) T (Aµ ≡ 0
for µ ̸= 1, anti-Hermitian generator T normalized to Tr(T 2 ) = −N ) on a continuum torus of
volume V . Here F01 = −εω sin(ωx0 ) T is the sole non-vanishing field-strength component and
D0 F01 = −εω 2 cos(ωx0 ) T . Including the trace factor Tr(T 2 ) = −N prior to the outer 1/N in
(2) gives
L4 =

N 2 2 2
ε ω sin (ωx0 ),
2

I1 = I3 = N ε2 ω 4 cos2 (ωx0 ),

I2 = 2N ε2 ω 4 cos2 (ωx0 ),

(15)

so the spatial average of (2) (at O(ε2 )) is
i
a4−d V 2 2 h
ε ω wnorm + 2a2 ω 2 (a1 + 2a2 + a3 ) + O(a4 ) .
(16)
4
On the lattice, every temporal-span-≤ 1 loop C occupies at most two adjacent time slices t and
t + 1. Because A0 = A2 = · · · = Ad−1 = 0 and A1 depends only on x0 , the Abelian loop phase is
Φ(C) = mt (C) aA1 (t) + mt+1 (C) aA1 (t + 1) with mt (C) + mt+1 (C) = 0 by loop closure along axis
1. Hence Φ(C) = m(C) a A1 (t + 1) − A1 (t) for an integer m(C) ∈ Z, so every loop contributes
proportionally to the nearest-neighbor squared difference

⟨S⟩ =

2

A1 (t + 1) − A1 (t)

∝ ω̂ = 4 sin
2

2


aω
2


= a2 ω 2 −

1 4 4
a ω + O(a6 ).
12

(17)

Therefore the ratio of the O(a4 ω 4 ) and O(a2 ω 2 ) terms in (17) holds identically for every single
loop (including when wnorm = 0 upon summing signed weights): equating the O(a2 ω 2 ) coefficient
1
1
of (16) directly to − 12
wnorm yields 2(a1 + 2a2 + a3 ) = − 12
wnorm , i.e. (10), without dividing by
wnorm .
Part 2. Immediate from (10).
Part 3. Every loop of temporal span at most 1 lies within a single temporal slab [t, t + 1],
which restricts the midpoint-symmetric temporal harmonic support block by block:
6


• Temporal links A0 (t + 12 , ⃗x) inside a span-≤ 1 loop all share the same temporal midpoint
t + 12 (∆x0 = 0), so M00 (⃗
p) = σ00 (⃗
p) is strictly independent of k0 .
• Spatial links inside a span-≤ 1 loop have temporal separation ∆x0 ∈ {−1, 0, +1}, so by
time-reversal symmetry Mij (k0 , p⃗) is a linear combination of 1 and cos k0 = 1 − k̂02 /2, i.e.
affine in z = k̂02 .
• Temporal-spatial pairs have midpoint separation ∆x0 ∈ {− 12 , + 12 } and odd time-reversal
parity, so M0j (k0 , p⃗) is proportional to sin(k0 /2) = 12 k̂0 , i.e. M0j = −k̂0 vj (⃗
p).
This yields (7) directly from temporal locality and time-reversal symmetry (and the Ward
identity M (k)k̂ = 0 then enforces Bsp p⃗ˆ = Keff p⃗ˆ = 0). Thus Meff (k0 , p⃗) = Bsp (⃗
p) + zKeff (⃗
p) is
affine in z = k̂02 , so on the (d − 2)-dimensional transverse subspace p⃗ˆ⊥ the characteristic equation
det(BT + zKT ) = 0 has degree at most d − 2 in z. For every 4D unit-hypercube action with
(α0 , α1 ) = (1, − 31 ), setting k0 = 0 (u0 = 0) gives spatial plaquette weights wij (0, um ) = 1− 31 um ≥
2
p) ≻ 0 globally on T3 \ {0}. Whenever BT (⃗
p) ≻ 0, setting
3 > 0 independently of α2 , so BT (⃗
−1/2

1/2

−1/2

−1/2

−1/2

y = BT ϵ transforms BT ϵ + zKT ϵ = 0 into (I + zBT KT BT )y = 0; since BT KT BT
is
−1/2
−1/2
−1
real symmetric, every finite generalized eigenvalue z = −µ (µ ∈ spec(BT KT BT ) \ {0})
is strictly real, and all d − 2 roots satisfy z < 0 (cosh E = 1 − z/2 > 1) iff µ > 0 for all d − 2
modes, i.e. KT (⃗
p) ≻ 0.
Part 4. Let S be any finite O(4, Z)-invariant unit-hypercube action. In midpoint-symmetric
link conventions, two link variables Ãµ (x + êµ /2) and Ãν (y + êν /2) lying inside a common unit
hypercube {0, 1}4 have coordinate separation ∆λ = (yλ + 12 δλν ) − (xλ + 21 δλµ ) obeying:
• for µ = ν: ∆µ = 0 and ∆λ ∈ {−1, 0, +1} for λ ̸= µ;
• for µ ̸= ν: ∆µ , ∆ν ∈ {− 12 , + 12 } and ∆λ ∈ {−1, 0, +1} for λ ∈
/ {µ, ν}.
Under reflection of a single axis λ, Ãλ 7→ −Ãλ while Ãα 7→ +Ãα (α ̸= λ). Hence Mµν (k) is:
• for µ ̸= ν: odd in kµ and kν , even in the two remaining momenta kρ , kσ , with Fourier
harmonics restricted to e±ikµ /2 e±ikν /2 eimρ kρ +imσ kσ (mρ , mσ ∈ {−1, 0, 1}), and symmetric
under ρ ↔ σ. The most general such function is
Mµν (k) = −k̂µ k̂ν α0 + α1 (uρ + uσ ) + α2 uρ uσ


(µ ̸= ν)

(18)

with three real constants (α0 , α1 , α2 ) independent of (µ, ν) by S4 axis-permutation symmetry (since sin(kµ /2) = k̂µ /2 and cos kρ = 1 − 2uρ ).
• for µ = ν: the Ward identity 3ν=0 Mµν (k)k̂ν = 0 uniquely determines the diagonal entry
for all k̂µ ̸= 0 (and hence everywhere by continuity of trigonometric polynomials):
P

Mµµ (k) = −

1 X
k̂µ ν̸=µ

Mµν (k)k̂ν =

X

α0 + α1 (uρ + uσ ) + α2 uρ uσ k̂ν2 .


(19)

ν̸=µ

Assembling Ã† M (k)Ã immediately gives (11).
To relate (α0 , α1 ) to (wnorm , a1 ), evaluate (11) on a smooth Abelian plane wave Aµ (x) =
R
sin(akµ /2)
ik·x
ϵµ e . The exact link phase along edge (x, µ) is θµ (x) = 0a Aµ (x+sêµ ) ds = a akµ /2
ϵµ eik·(x+aêµ /2) ,
so the lattice plaquette curl is
latt
Pµν
= k̂µ θν − k̂ν θµ = a2

sin(akµ /2)
akµ /2

7

!

sin(akν /2)
akν /2


(kµ ϵν − kν ϵµ ),

(20)


where here k̂µ = 2 sin(akµ /2). Thus
latt 2
Pµν
= a4

!

a2
1 − (kµ2 + kν2 ) + O(a4 )
12

|kµ ϵν − kν ϵµ |2 .

(21)

Multiplying by wµν (uρ , uσ ) = α0 + α41 a2 (kρ2 + kσ2 ) + O(a4 ) and rewriting kρ2 + kσ2 = k 2 − (kµ2 + kν2 )
(where k 2 |Fµν |2 maps to I3 on Abelian fields) yields α0 = wnorm and 2a1 = − α120 − α41 , proving
(12).
Finally, write wµν (uρ , uσ ) = α0 + α1 (uρ + uσ ) + α2 uρ uσ . From (11) and k̂02 = 4u0 , the blocks
of (7) are
σ00 (⃗
p) =

3
X

w0j (u) p̂2j ,

vj (⃗
p) = w0j (u) p̂j ,

(22)

j=1



(Asp )ij (⃗
p) = δij w0i (u) +

1X
4 ℓ̸=i



(α1 + α2 um ) p̂2ℓ 

1
− (1 − δij ) (α1 + α2 um ) p̂i p̂j ,
4

(23)

with {i, ℓ, m} = {1, 2, 3} (resp. {i, j, m} = {1, 2, 3}). At p⃗ = (π, 0, 0) (u = (1, 0, 0), p̂ = (2, 0, 0)):
v2 = v3 = 0, w02 = w03 = α0 + α1 , and (Asp )22 = (Asp )33 = (α0 + α1 ) + α1 = α0 + 2α1 =
1
⃗ = (π, π, 0) (u = (1, 1, 0), p̂ = (2, 2, 0)): v = (2w01 , 2w01 , 0) ⊥
3 wnorm − 16a1 , proving (13). At p
ϵ−− = √12 (1, −1, 0), so the Gauss-law subtraction vanishes on ϵ−− , while the 12-block of Asp
has diagonal α0 + 2α1 and off-diagonal −α1 , giving ϵT−− Keff (π, π, 0)ϵ−− = (α0 + 2α1 ) − (−α1 ) =
α0 + 3α1 = −24a1 , proving (14).

Remark 1 (Necessity of the BT ≻ 0 Hypothesis in Theorem 1(3)). Without positivity of BT ,
an affine Hermitian pencil BT + zKT with both BT and KT indefinite can still admit complexconjugate eigenvalues z. For example, the signed continuum-normalized unit-hypercube action
73
51
51
19
S = − 47
⃗ = ( π3 , 2π
40 S0 − 1280 S7 + 320 S9 has (α0 , α1 , α2 ) = (1, −2, 10 ). At p
3 , π), σ00 = 40 > 0, and
fixing the remaining spatial gauge freedom via A3 = 0 yields the 2 × 2 reduced blocks
√ !
√ !
1
3
169
−14
3
−5
√
Bg = √
,
Kg =
,
(24)
3 1
−47
95 −14 3
with det(Bg√+ zKg ) = −(449z 2 − 2440z + 3800)/475, yielding complex-conjugate roots z =
(1220 ± 330 2 i)/449. Thus BT ≻ 0 is genuinely required to rule out complex z-poles.

4

Theorem 2: Complete 13-Orbit Classification in General d ≥ 4
and Length-≤ 8 Dimensional Thresholds

Any unit-hypercube loop of length L ≤ 8 uses at most L/2 ≤ 4 coordinate axes, so the O(d, Z)
orbit list stabilizes for all d ≥ 4. Exhaustive enumeration modulo cyclic shifts, reversal, and
O(d, Z) symmetries yields exactly 13 non-backtracking orbits (totaling 892 loops per site in
4D): 1 of length 4 (O0 ), 2 of length 6 (O1 , O2 ), and 10 of length 8 (O3 , . . . , O12 , of which 3 are
non-simple and 7 are simple).
Decomposing each orbit by the number r ∈ {0, 1, 2} of active loop axes outside {0, 1, 2, 3}
(each carrying multiplicity d−4
r ) and evaluating exact quaternion SU(2) expansions through
O(t6 ) on 5 independent constant non-commuting backgrounds (solving on 3 and verifying
overdetermined consistency on the remaining 2, all obeying
(4)) yields
the exact general-d

d−2
rational polynomials in Table 2, simplified via 2d + d−4
−
7
≡
.
2
2
8


Table 2: Complete classification of all 13 O(d, Z) non-backtracking unit-hypercube orbits of

length ≤ 8 for d ≥ 4. Here B2 := d−2
= (d−2)(d−3)
, N4 is the 4D multiplicity (summing to
2
2
(4)

892 loops/site), “Simp.” denotes distinct vertices, and nππ is the number of loops per site in
d = 4 with W = −I on the 4D two-plane (0, 1) + (2, 3) π-flux background. Every row obeys
1
a1 (d) + 2a2 (d) + a3 (d) = − 24
wnorm (d) identically for all d ≥ 4.
i

L Ax. Simp. N4

wnorm (d) a1 (d)

0
1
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
6
6
8
8
8
8
8
8
8
8
8
8

1
8(d − 2)
4(d − 2)
4
8(d − 2)
32B2
2(d − 2)
96B2
128B2
48B2
80B2
32B2
24B2

2
3
3
2
3
4
3
4
4
4
4
4
4

Y
Y
Y
N
N
N
Y
Y
Y
Y
Y
Y
Y

6
48
16
6
48
96
24
192
192
96
96
48
24

1
− 24
2d−7
− 6
− d−5
6
− 16
− 2d−1
6
− 43 B2
− d+4
12
−2(d − 4)(d − 3)
(d−3)(8d−46)
−
3
(5 − d)(d − 3)
(d−3)(5d−34)
−
3
2
(5 − d)(d − 3)
3
1
(8 − d)(d − 3)
2

(4)

a2 (d)

a3 (d)

2a1 (d) + 3a2 (d)

nππ

0
0
− 16
0
0
0
+ 12
0
−2(d − 3)
0
−2(d − 3)
0
−(d − 3)

0
− 12
− 16
0
+ 12
0
− 12
−4(d − 3)
−6(d − 3)
−3(d − 3)
−4(d − 3)
−2(d − 3)
−(d − 3)

1
− 12
2
2d−7
− 3
32
− 2d−7
16
6
− 13
0
− 2d−1
32
3
− 38 B2
0
− d−5
8
6
−4(d − 4)(d − 3) 64
2(d−3)(8d−37)
−
128
3
2(5 − d)(d − 3)
96
10
(5 − d)(d − 3) 32
3
4
(5 − d)(d − 3)
0
3
(5 − d)(d − 3)
0

Canonical 4D representatives of the four principal simple 8-link orbits are:
O7 : (+0, +1, −0, +2, −1, +3, −2, −3),

O9 : (+0, +1, −0, +2, +3, −1, −3, −2),

O11 : (+0, +1, +2, −0, +3, −2, −1, −3),

O12 : (+0, +1, +2, +3, −0, −1, −2, −3).

(8)

(25)

Let P+ (d) = {c ∈ R13
i ci a1,i (d) = 0,
i ci a2,i (d) = 0} be the polyi ci wnorm,i (d) = 1,
≥0 :
tope of non-negative-weight (positive on occupied orbits) non-Abelian on-shell O(a2 )-improved
(8)
unit-hypercube actions of length ≤ 8 in dimension d, and let P+,Ab (d) be the corresponding
Abelian polytope (omitting a2 = 0).
P

P

P

Theorem 2 (4D Non-Negative Existence, Sharp Plaquette Ceiling max c0 = 13 , and Exact
Length-≤ 8 Dimensional Thresholds). For the 13-orbit unit-hypercube basis of length ≤ 8 in
Table 2:
(8)

1. (4D Existence, Sharp Plaquette Ceiling, and Minimal Actions) In d = 4, P+ (4) is
non-empty and satisfies the sharp upper bound
1
max c0 = ,
(8)
3
c∈P (4)

(26)

+

certified by the unique linear-programming dual (λw , λ1 , λ2 ) = ( 13 , −16, −24), whose reducedcost slacks si = 13 wnorm,i (4) − 16a1,i (4) − 24a2,i (4) − δi0 are the exact non-negative integers
s = (0, 8, 4, 4, 24, 32, 0, 32, 16, 0, 0, 0, 0).

(27)

(8)

1
There is exactly 1 single-orbit action in P+ (4), namely SHC7 = 96
S7 , and exactly 10
two-orbit non-negative actions, obtained by pairing any of {0, 1, 3, 4, 5} with either {9} or
{11}. The maximal plaquette weight c0 = 13 is uniquely attained among two-orbit actions
by the two simple-loop actions

1
1
SHC9 = S0 + S9
3
72

(96 8-loops/site),

9

1
1
SHC11 = S0 + S11
3
48

(48 8-loops/site).
(28)


Furthermore, in d = 4 and for any gauge group with −I ∈ G (namely U(1) and SU(2m)),
pure S11 and S12 admit exact non-flat Z2 two-plane π-flux zero modes (U1 (x) = (−1)x0 I,
U3 (x) = (−1)x2 I, U0 = U2 = I, where S0 > 0 yet S11 = S12 = 0), demonstrating the
physical importance of c0 > 0 in 4D.
(8)

2. (Critical d = 5 Zero-Plaquette Boundary) In d = 5, P+ (5) is non-empty (containing e.g.
1
1
144 S9 and 96 S11 ), but the Farkas functional 2a1 (5) + 3a2 (5) ≤ 0 forces
c0 = c1 = c2 = c3 = c4 = c5 = c7 = c8 = 0,

(29)

so maxP (8) (5) c0 = 0 and every d = 5 solution is supported strictly on {6, 9, 10, 11, 12}.
+

3. (Exact Non-Abelian Length-≤ 8 Phase Transition dNA
c (8) = 6) For every integer d ≥ 6 and
every orbit i ∈ {0, . . . , 12}, the two-integer Farkas dual obeys
2a1,i (d) + 3a2,i (d) < 0.

(30)

(8)

Hence P+ (d) = ∅ unconditionally for all d ≥ 6.
4. (Exact Abelian U(1) Length-≤ 8 Contrast and Phase Transition dAb
c (8) = 9) In pure U(1)
(8)
gauge theory, P+,Ab (d) is non-empty for all 4 ≤ d ≤ 8, with sharp maximal plaquette
weight
8−d
max c0 =
(d ∈ {4, 5, 6, 7, 8}),
(31)
(8)
6
c∈P
(d)
+,Ab

1
1
attained explicitly by c0 = 8−d
6 , c12 = 72(d−3) (with c0 = 0, c12 = 360 at d = 8). For every
(8)

integer d ≥ 9 and every orbit i ∈ {0, . . . , 12}, a1,i (d) < 0 strictly, so P+,Ab (d) = ∅ for all
d ≥ 9.
Proof. Part 1. Multiply the three 4D equality constraints by 31 , −16, and −24 and add them:
12
12
X
1
1 X
ci
si ci ,
=
wnorm,i (4) − 16a1,i (4) − 24a2,i (4) = c0 +
3 i=0
3
i=0


(32)

where s = (0, 8, 4, 4, 24, 32, 0, 32, 16, 0, 0, 0, 0) ≥ 0 (checked directly from Table 2, e.g. for i = 1:
16
1
1
3 − 16(− 6 ) = 8). Since ci ≥ 0, c0 ≤ 3 follows immediately. To prove uniqueness of the optimal
dual (λw , λ1 , λ2 ), note that strong LP duality forces λw = max c0 = 13 for every optimal dual
feasible vector obeying λw wi + λ1 a1,i + λ2 a2,i ≥ δi0 for all i. Evaluating the O0 inequality
1
( 13 − 24
λ1 ≥ 1) gives λ1 ≤ −16, while the O9 inequality ( 48
3 + λ1 ≥ 0) gives λ1 ≥ −16, forcing
λ1 = −16. Substituting (λw , λ1 ) = ( 13 , −16) into the O6 inequality (12+ 12 λ2 ≥ 0) gives λ2 ≥ −24,
while O10 (−48 − 2λ2 ≥ 0) gives λ2 ≤ −24, uniquely forcing λ2 = −24.
(8)
For two-orbit solutions in P+ (4), either both orbits have a2,i (4) = 0 or they have oppositesign a2 (4). Among the eight a2 (4) = 0 orbits {0, 1, 3, 4, 5, 7, 9, 11}, a1,7 (4) = 0 gives the unique
1
single-orbit solution c7 = 96
, while a1,i (4) < 0 for i ∈ {0, 1, 3, 4, 5} and a1,j (4) > 0 for j ∈ {9, 11},
giving 5 × 2 = 10 valid two-orbit solutions (with SHC9 , SHC11 uniquely saturating c0 = 13 ). For
opposite-sign a2 (4) pairs, the unique orbit with a2 (4) > 0 is O6 (a1 = − 23 , a2 = + 12 ), which must
pair with j ∈ {2, 8, 10, 12} (a2 < 0): imposing c6 a2,6 + cj a2,j = 0 gives c2 = 3c6 (a1 = − 16 c6 < 0),
c6 = 4c8 (a1 = +2c8 > 0), c6 = 4c10 (a1 = +2c10 > 0), or c6 = 2c12 (a1 = + 23 c12 > 0); none
cancels a1 , excluding all opposite-sign pairs completely.
On the 4D Z2 two-plane (0, 1) + (2, 3) π-flux configuration (−I ∈ G), every loop in O11 or
O12 encloses an even combined area modulo 2 in the (0, 1) and (2, 3) planes, so W (C) = +I
identically for all 48 (resp. 24) loops per site, whereas S0 has 2 plaquettes with W = −I per site.
(Note that in d = 5, where O11 has N5 = 240 loops/site and O12 has N5 = 120 loops/site, extra
10


embeddings using axis 4 detect a single flux plane, with 128/240 loops of O11 and 96/120 loops
of O12 yielding W = −I, so this zero mode is strictly a 4D phenomenon.)
Parts 2 and 3. From Table 2, every orbit i ∈ {0, 1, 2, 3, 4, 5, 7, 8} has 2a1,i (5) + 3a2,i (5) < 0,
while i ∈ {6, 9, 10, 11, 12} have 2a1,i (5) + 3a2,i (5) = 0, forcing ci = 0 for i ∈
/ {6, 9, 10, 11, 12}. For
every integer d ≥ 6, all 13 rational formulas in the penultimate column of Table 2 are strictly
negative (since 5 − d ≤ −1, d − 3 ≥ 3, d − 4 ≥ 2, and 8d − 37 ≥ 11), establishing (30) and
(8)
P+ (d) = ∅.
1
Part 4. For 4 ≤ d ≤ 8, Table 2 gives wnorm,0 = 1, a1,0 = − 24
, wnorm,12 (d) = 12(d − 2)(d − 3),
(8)

1
and a1,12 (d) = 12 (8 − d)(d − 3) ≥ 0. Thus c0 = 8−d
6 ≥ 0 and c12 = 72(d−3) > 0 lie in P+,Ab (d),
8−d
and c0 ≤ 8−d
6 holds because O12 maximizes a1,i (d)/wnorm,i (d) = 24(d−2) across all 13 orbits for
4 ≤ d ≤ 8. For d ≥ 9, a1,i (d) < 0 strictly for all 13 orbits (with a1,12 (d) ≤ −3 < 0), proving
(8)
P+,Ab (d) = ∅.

5

Theorem 3: Universal α2 -Classification and Degree-(2,2,2)
Bernstein Proof of Marginal Gaussian Link-RP

By Theorem 1(4), every normalized (wnorm = 1) dispersion-improved (a1 = 0) 4D unit-hypercube
action of any finite loop length fixes α0 = 1 and α1 = − 13 in (11), so its entire free gluon action
depends on a single parameter α2 ∈ R:
1
wµν (uρ , uσ ; α2 ) = 1 − (uρ + uσ ) + α2 uρ uσ .
3

(33)

Exact 4D orbit evaluation gives (α0 , α1 , α2 ) = (1, 0, 0) for O0 , (96, −32, 0) for O7 , (48, −24, 32)
for O9 , and (32, −16, 0) for O11 . Consequently:
4
SHC9 : α2 = ,
SHC11 ≡free SHC7 : α2 = 0,
9
1
θ
1−θ
4
SHC (θ) = S0 + S9 +
S11 : α2 (θ) = θ (θ ∈ [0, 1]).
3
72
48
9

(34)

Theorem 3 (Universal α2 -Phase Diagram and Exact Degree-(2,2,2) Bernstein Proof of Marginal
Gaussian Link-RP iff α2 ≥ 16 ). For the universal 1-parameter family (33) of all 4D unit-hypercube
O(a2 )-improved free gluon actions:
1. (4D Hessian Positivity Threshold) M (k; α2 ) ⪰ 0 for all k ∈ [−π, π]4 if and only if α2 ≥ − 13 ,
and M (k; α2 ) ≻ 0 on k̂ ⊥ for all k ̸= 0 if and only if α2 > − 13 .
2. (Uniform Gauss-Law Denominator Positivity) For all α2 ≥ 0 and all p⃗ ∈ [−π, π]3 ,
1
σ00 (⃗
p; α2 ) ≥ |p⃗ˆ|2 ,
3

1
and for all α2 ≥ ,
3

2
σ00 (⃗
p; α2 ) ≥ |p⃗ˆ|2 .
3

(35)

3. (Sharp Marginal Gaussian Link-RP Transition at α2 = 16 and Exact Zero Set) Global
marginal Gaussian link-RP (Keff (⃗
p; α2 ) ⪰ 0 on [−π, π]3 \ {0}) holds if and only if
1
α2 ≥ .
6

(36)

2 )), σ e (K ) factors identiOn p⃗ˆ⊥ , letting e1 = Tr(Keff ) and e2 = 12 ((Tr Keff )2 − Tr(Keff
00 2
eff
cally as

σ00 (⃗
p; α2 ) e2 Keff (⃗
p; α2 ) = 4(u1 + u2 + u3 ) Q(u1 , u2 , u3 ; α2 ),
(37)

11


Table 3: Exact symmetric degree-(2, 2, 2) Bernstein coefficients bijk (α2 ) (0 ≤ i ≤ j ≤ k ≤ 2)
P
in P (u1 , u2 , u3 ) = 0≤r,s,t≤2 bsort(r,s,t) Br2 (u1 )Bs2 (u2 )Bt2 (u3 ) on [0, 1]3 , where Br2 (u) = 2r ur (1 −
u)2−r ≥ 0. All 27 coefficients are non-negative for every α2 ≥ 61 .
(i, j, k)

bQ
ijk (α2 )

1
bQ
ijk ( 6 )

4
bQ
ijk ( 9 )

bTr
ijk (α2 )

1
bTr
ijk ( 6 )

4
bTr
ijk ( 9 )

(0, 0, 0)
(0, 0, 1)
(0, 0, 2)
(0, 1, 1)
(0, 1, 2)
(0, 2, 2)
(1, 1, 1)

1

1

1

1
3
1
9
27α2 −1
36
9α2 −1
18

1
3
1
9
7
72
1
36

1
3
1
9
11
36
1
6

0
4

0
4

0
4

0

0

0

8
3
14
3
2(27α2 +7)
9
16(9α2 −1)
9

8
3
14
3
23
9
8
9

27α2 −4
27
216α2
2 −3α2 −5
108
2(6α2 −1)(9α2 −1)
27
4(3α2 +1)(6α2 −1)2
27

1
54
1
216

8
27
109
324
10
27
700
729

3(2α2 + 1)

4

4(39α2 −2)
9
4(12α2
2 +19α2 −3)
3
16(3α2 +1)(6α2 −1)
3

2

8
3
14
3
38
9
16
3
17
3
184
27
844
81
560
27

(1, 1, 2)
(1, 2, 2)
(2, 2, 2)

0
0

2
3

0

where Q(u1 , u2 , u3 ; α2 ) and σ00 Tr(Keff ) are symmetric polynomials of degree (2, 2, 2) in
(u1 , u2 , u3 ) ∈ [0, 1]3 . Writing s1 = u1 + u2 + u3 , s2 = u1 u2 + u1 u3 + u2 u3 , and s3 = u1 u2 u3 ,
Q has the explicit closed form
4
1
4
4
2
Q(u; α2 ) = 1 − s1 + s2 + s3 + s21 − s1 s2
3
3
27
9
9

8
2
+ α2 3s2 − 4s3 − 2s1 s2 + s2 + s1 s3 + 8α22 s3 (s1 − s2 ) + 16α23 s23 ,
9

(38)

and all 27 degree-(2, 2, 2) Bernstein coefficients of both Q and σ00 Tr(Keff ) (Table 3) are
non-negative for every α2 ≥ 16 . Moreover:
• For every strict α2 > 61 , the zero set of Q on [0, 1]3 consists exclusively of the three
face-diagonal vertices (0, 1, 1), (1, 0, 1), (1, 1, 0) (i.e. p⃗ = (π, π, 0) and permutations on
the 3-torus T3 = (R/2πZ)3 , where the in-plane eigenvalue vanishes while the out-ofplane eigenvalue is 3α2 − 31 > 0, giving rank KT = 1), so KT (⃗
p; α2 ) ≻ 0 everywhere
else on T3 \ {0}.
• At the critical threshold α2 = 16 , the exact zero set of Q on [0, 1]3 is the union of the
three edges {(t, 1, 1), (1, t, 1), (1, 1, t) : t ∈ [0, 1]} (i.e. the three Brillouin-zone edges
(p1 , π, π) and permutations on T3 ); KT has rank 1 (one zero transverse eigenvalue)
on the edge interiors t ∈ [0, 1) and rank 0 (both transverse eigenvalues zero) at the
corner (π, π, π).
4. (Dichotomy SHC9 vs SHC11 ≡free SHC7 and Convex Interpolation)
• SHC9 (α2 = 49 > 16 ) satisfies global marginal Gaussian link-RP with KT (⃗
p) ≻ 0
everywhere away from the three face-diagonals and EHC9 (π, π, π) = arccosh(23/5) ≈
2.2072.
• SHC11 and SHC7 share the identical free gluon matrix M (k) (α2 = 0 < 16 ) and
violate Gaussian link-RP at (π, π, π), where KT (π, π, π) = − 23 I2 < 0 and E =
arccosh(5) + iπ ≈ 2.2924 + iπ.
• Along SHC (θ) (θ ∈ [0, 1]), global marginal Gaussian link-RP holds iff θ ≥ θ∗ = 38 . The
8
out-of-plane Pythagorean point θPyth = 52 (α2 = 45
) lies strictly inside ( 38 , 1].

12


Proof. Part 1. In degree-(1, 1) Bernstein form on [0, 1]2 ,
w(u, v) = (1 − u)(1 − v) +


2
u(1 − v) + v(1 − u) +
3


1
+ α2 uv,
3


(39)

so w(u, v) ≥ 0 on [0, 1]2 iff α2 ≥ − 13 (and > 0 iff α2 > − 13 ), giving sufficiency via (11). For
necessity, evaluate M (k) at k = (0, π, π, π) (u = (0, 1, 1, 1), k̂ = (0, 2, 2, 2)) on the transverse
vector A = (1, 0, 0, 0) ⊥ k̂:
M00 (0, π, π, π) =

3
X

w0j (1, 1) k̂j2 = 3 ·

j=1


1
1
+ α2 · 4 = 12
+ α2 ,
3
3


(40)

which is negative for α2 < − 31 and vanishes at α2 = − 13 .

Part 2. Expanding σ00 = 4 (u1 + u2 + u3 ) − 23 (u1 u2 + u1 u3 + u2 u3 ) + 3α2 u1 u2 u3 gives

4X
4
u1 (1 − u2 ) + (1 − u3 ) + 12α2 u1 u2 u3 ≥ 0
σ00 − (u1 + u2 + u3 ) =
3
3 cyc

(α2 ≥ 0),

8
4X
σ00 − (u1 + u2 + u3 ) =
u1 (1 − u2 )(1 − u3 ) + 4(3α2 − 1)u1 u2 u3 ≥ 0
3
3 cyc

(α2 ≥ 31 ), (42)

(41)

proving (35).
Part 3. Necessity: Evaluate at the spatial corner p⃗ = (π, π, π) (u = (1, 1, 1), p̂ = (2, 2, 2)),
where σ00 (π, π, π) = 12( 13 + α2 ). If α2 ≤ − 31 , then σ00 (π, π, π) ≤ 0, directly violating the
denominator positivity requirement of marginal Gaussian link-RP. If − 13 < α2 < 16 , then
σ00 (π, π, π) > 0 so Keff (π, π, π) is well defined, v ∥ p̂ vanishes on p̂⊥ , and (23) gives (Asp )ii =
( 13 + α2 ) + 2(α2 − 13 ) = 3α2 − 31 on the diagonal and (Asp )ij = −(α2 − 13 ) = 13 − α2 off the diagonal
(i ̸= j). Subtracting the off-diagonal entry from the diagonal yields the doubly degenerate
transverse eigenvalue
KT (π, π, π; α2 ) =


1
3α2 −
3


−

1
− α2
3


2
I2 = 4α2 −
I2 ≺ 0,
3


(43)

proving necessity of α2 ≥ 61 .
Sufficiency and zero set: Since σ00 (⃗
p) > 0 on p⃗ ̸= 0, the two transverse eigenvalues of Keff (⃗
p)
are non-negative iff σ00 Tr(Keff ) ≥ 0 and σ00 e2 (Keff ) = 4(u1 + u2 + u3 )Q(u; α2 ) ≥ 0. Converting
both symmetric degree-(2, 2, 2) polynomials to the non-negative tensor-product Bernstein basis
Br2 (u1 )Bs2 (u2 )Bt2 (u3 ) gives Table 3. Writing α2 = 16 + δ (δ ≥ 0), every entry in Table 3 is a
polynomial in δ with non-negative coefficients, establishing Q ≥ 0 and σ00 Tr(Keff ) ≥ 0 on [0, 1]3 .
Q
For strict α2 > 16 , every bQ
ijk (α2 ) > 0 except b022 ≡ 0. Since each Bernstein basis term is
non-negative, Q(u; α2 ) = 0 at u ∈ [0, 1]3 iff Br2 (u1 )Bs2 (u2 )Bt2 (u3 ) = 0 for every triple (r, s, t)
outside the permutation orbit of (0, 2, 2). Because B02 (x) > 0 on [0, 1), B12 (x) > 0 on (0, 1), and
B22 (x) > 0 on (0, 1], any coordinate uj ∈ (0, 1) makes B12 (uj ) > 0 and forces a positively weighted
Q
Q
term to be non-zero; thus u ∈ {0, 1}3 , and checking all 8 vertices against bQ
000 , b002 , b222 > 0
1
leaves exclusively (0, 1, 1), (1, 0, 1), (1, 1, 0). Conversely, at α2 = 16 , Table 3 shows that bQ
ijk ( 6 ) = 0
exclusively for (i, j, k) ∈ {(0, 2, 2), (1, 2, 2), (2, 2, 2)} while all other 7 symmetric orbits are strictly
positive. On any edge (t, 1, 1) (t ∈ [0, 1]), B02 (1) = B12 (1) = 0 leaves only s = t′ = 2, so
P
1
2
3
Q(t, 1, 1; 16 ) = 2r=0 bQ
r22 ( 6 )Br (t) = 0 identically. Conversely, if u ∈ [0, 1] does not have at least
two coordinates equal to 1, then at least two coordinates lie in [0, 1) (where B02 (x) + B12 (x) > 0),
so at least one triple (r, s, t) with at most one entry equal to 2 has Br2 (u1 )Bs2 (u2 )Bt2 (u3 ) > 0
1
1
1
and strictly positive coefficient bQ
sort(r,s,t) ( 6 ) > 0, forcing Q(u; 6 ) > 0. Finally, at α2 = 6 , Table 3
gives σ00 Tr(Keff ) = 0 at (1, 1, 1) (so both transverse eigenvalues vanish, rank KT (π, π, π) = 0),
1
8
2
Tr 1
whereas on any edge interior (t, 1, 1) with t ∈ [0, 1), bTr
022 ( 6 ) = 9 > 0 and b122 ( 6 ) = 3 > 0 ensure
Tr(Keff ) > 0 (so rank KT = 1).
Part 4. Immediate from (34). At (π, π, π), BT = 12w12 (0, 1)I2 = 8I2 , so cosh EHC9 (π, π, π) =
8
8
1 + 2(10/9)
= 23
5 and cosh EHC11 (π, π, π) = 1 + 2(−2/3) = −5 (E = arccosh(5) + iπ).
13


6

Theorem 4: Exact 12-Edge Joint-Saturated Spatial-Chair
Non-Perturbative Link-RP Breakdown

We now show that non-perturbative link reflection positivity fails at O(β̃ 2 ) across the entire
family S = c0 S0 + c9 S9 + c11 S11 (covering SHC9 , SHC11 , and every convex combination SHC (θ))
while retaining full Gauss-law integration.
On the even periodic torus Λ = (Z/LZ)4 (L ≥ 4), write the Boltzmann
weight in the standard

P
P
unnormalized-trace convention exp β̃ i ci C∈Oi Re Tr W (C) , where β̃ = β/N corresponds

P
β P
to the normalized Wilson convention exp N
i ci
C Re Tr W (C) (omitting the configurationindependent constant shift 1 in 1− N1 Re Tr W so that the partition function obeys Z = 1+O(β̃ 2 )).
Decompose the action exponent across the link-reflection cuts x0 = 12 and x0 = L+1
2 into Stot =
(1/2)

nc +θ
nc
nc
S+
= {1 ≤ x0 ≤ L/2}
1/2 S+ +Scross , where S+ sums all loops supported strictly inside Λ+
and Scross sums all loops crossing either cut. Perform exact one-cut temporal gauge fixing
U0 (0, ⃗x) = I for all ⃗x ∈ (Z/LZ)3 (an acyclic forest consisting of a perfect matching of temporal
links on the x0 = 0 slab, preserving Gauss’s law because temporal links at x0 ̸= 0 remain
dynamical [2, 8]).
Let C1 be the oriented 6-link spatial chair on slice x0 = 1,
+1 +2 −1 +3 −2 −3

C1 : (1, 0, 0, 0) −−→−−→−−→−−→−−→−−→ (1, 0, 0, 0),

(44)

and let C0 = θ1/2 (C1 ) be its translate on slice x0 = 0. Their union E12 = E(C1 ) ∪ E(C0 ) consists
of 12 distinct spatial edges. Define the real-valued, gauge-invariant observable supported strictly
(1/2)
inside Λ+ :
nc

Fβ̃ [U ] = e−β̃ H+ [U ] Im Tr W (C1 ),

nc
H+
[U ] :=

X
i

ci

X

Re Tr W (C),

(45)

(1/2)
C⊂Λ+
nc

nc

so that Fβ̃ Θ1/2 Fβ̃ cancels the non-crossing Boltzmann factor e+β̃(H+ +θ1/2 H+ ) identically (equivnc

nc = −H nc , F = e+β̃S+ Im Tr W (C )), leaving solely the crossing Boltzmann
alently, writing S+
1
+
β̃

factor e+β̃Hcross [U ] .
Theorem 4 (Exact 12-Edge Joint-Saturated O(β̃ 2 ) Non-Perturbative Link-RP Obstruction).
Let G = SU(N ) (N ≥ 3) or G = U(1) (N = 1) on Λ = (Z/LZ)4 (L ≥ 4 even), with action
S = c0 S0 + c9 S9 + c11 S11 where c0 ∈ R is arbitrary and c9 , c11 ∈ R are not both zero. Then:
1. (Exact Joint-Saturation Elimination of Plaquettes) Every crossing plaquette carries 2 spatial
edges, while every crossing 8-link loop carries at most 6 spatial edges. Since 2 + 6 = 8 < 12,
every c20 , c0 c9 , and c0 c11 contribution to ⟨Fβ̃ Θ1/2 Fβ̃ ⟩β̃ vanishes identically at O(β̃ 2 ).
2. (Exact General-SU(N ) and U(1) Weingarten Contraction and Vanishing Mixed Term)
Combining the rank-1 Haar/Weingarten contraction below with the complete analytical
classification of all 36 crossing 8-link loops inside E12 and topological loop-count proof
Lidx = 8 + 2 = 10 (Appendix B, cross-checked in Layers 2 and 4), the mixed c9 c11
exact-cover count vanishes identically by parity, and at fixed even torus side L ≥ 4,
β̃ 2
⟨Fβ̃ Θ1/2 Fβ̃ ⟩β̃ = − 2
N

c29 c211
+
8
4

!

β2
=− 4
N

c29 c211
+
8
4

!

+ OL (β̃ 3 )
+ OL (β 3 ) < 0.

(46)

Because both the numerator and the partition function Z(β̃) = 1 + OL (β̃ 2 ) are entire
4
functions of β̃ on the compact group manifold G4L , there exists β̃∗ (L, N, c) > 0 such that
14


SHC9 , SHC11 , and every convex combination SHC (θ) (θ ∈ [0, 1], including SHC (2/5)) violate
non-perturbative link reflection positivity for all 0 < β̃ < β̃∗ (L, N, c) in the strong-coupling
regime for every SU(N ) (N ≥ 3) and U(1). (Uniformity of β̃∗ in the thermodynamic limit
L → ∞ is not asserted here.)
nc

nc

nc

Proof. Because Fβ̃ is real-valued, (Θ1/2 Fβ̃ )[U ] = e−β̃θ1/2 H+ [U ] Im Tr W (C0 ). Cancelling eβ̃(H+ +θ1/2 H+ )
leaves
Z Y
Z ⟨Fβ̃ Θ1/2 Fβ̃ ⟩β̃ =
dUe Im Tr W (C1 ) Im Tr W (C0 ) e+β̃Hcross [U ] ,
(47)
e

with Z = 1 + O(β̃ 2 ). Expand
Im Tr W (C1 ) Im Tr W (C0 ) =

1
Tr W (C1 ) Tr W (C0−1 ) + Tr W (C1−1 ) Tr W (C0 )
4


− Tr W (C1 ) Tr W (C0 ) − Tr W (C1−1 ) Tr W (C0−1 ) .

(48)

Each of the 12 distinct
edges e ∈ E12 Rappears once in W (C1 )W (C0±1 ). For G =R U(1) and
R
G = SU(N ) (N ≥ 3), Uab dU = 0 and Uab Ucd dU = 0 (and a baryon contraction U U U dU
at N = 3 on one edge would consume 2 action incidences on that edge, leaving at most 10 action
incidences for the remaining 11 edges). Thus any non-vanishing O(β̃ 2 ) pair (L1 , L2 ) must pair
every edge e ∈ E12 with its exact inverse Ue† (multiplicity (1, 1) per link). Since 2 + 6 = 8 < 12,
all plaquette terms vanish (Part 1).
For Part 2, every surviving pair (L1 , L2 ) consists of two crossing 8-link loops (each carrying
6 spatial edges inside E12 and 2 temporal links at x0 = 0 fixed to I) that partition E12 disjointly
with reversed orientation against C1 ∪C0−1 (positive T− channel) or C1 ∪C0 (negative T+ channel).
Because every link in E12 has multiplicity (1, 1), the Weingarten integral [10, 11] reduces on
each of the 12 independent edges to
Z
G

(Ue )ab (Ue† )cd dUe =

1
δad δbc ,
N

(49)

exact for all N ≥ 3 and N = 1, reducing each four-trace contraction to N Lidx −12 . Exhaustive
geometric enumeration of crossing loops supported inside E12 (independently verified in Layers 2
and 4) yields:
(9,9)

• Orbit 9 (O9 ): 10 unoriented supported crossing loops, forming nT− = 4 ordered exact
(9,9)

covers in T− and nT+ = 6 in T+ , every cover having Lidx = 10 closed color-index loops.
(11,11)

• Orbit 11 (O11 ): 4 unoriented supported crossing loops, forming nT−

= 0 ordered

(11,11)
covers in T− and nT+
= 4 in T+ , every cover having Lidx = 10.
(9,11)

(9,11)

• Mixed (O9 , O11 ) pairs: nT− = nT+ = 0 ordered exact covers (no supported Orbit-9
loop is edge-disjoint complementary to any supported Orbit-11 loop inside E12 ).
Collecting the exact prefactors ( 2!1 from the exponential, ( β̃2 )2 from Re Tr W , 24 = 12 from the
two conjugate terms in Im · Im, and N 10−12 = N −2 ) yields

β̃ 2 
β̃ 2
2
2
3
(4
−
6)c
+
(0
−
4)c
+
O(
β̃
)
=
−
⟨Fβ̃ Θ1/2 Fβ̃ ⟩β̃ =
9
11
16N 2
N2

c29 c211
+
8
4

!

+ O(β̃ 3 ).

(50)

Remark 2 (The SU(2) Special Case (N = 2)). Since Tr W ∈ R for SU(2), Im Tr W (C1 ) ≡ 0, so
Theorem 4 does not apply to N = 2. At the Gaussian (free-gluon) level, SHC11 still violates
link-RP at (π, π, π) via KT (π, π, π) = − 23 I2 < 0 independently of G, whereas constructing an
explicit non-perturbative gauge-invariant SU(2) witness (both at large β for SHC11 and at small
β for SHC9 ) remains an open problem (Section 8).
15


7

Theorem 5: Unit-Normalized O(a4 ) Eigenvalues, Certified
Dispersion Table, and Conditional Stability Margin

Theorem 5 (Unit-Normalized O(a4 ) Eigenvalues on Fixed Spatial Polarizations, Certified
Pointwise 4D Dispersion, and Local Conditional Stability Margin).
1. (Exact Unit-Normalized O(a4 ) Eigenvalues on Two Fixed Spatial Polarizations) Analytically
continuing the trigonometric-polynomial entries of M (k) in (11) along k(t) = t v with
v = (iω, ⃗v ) (ω 2 = |⃗v |2 , so v 2 = 0), let λ(t v; ϵ) = ϵT M (t v)ϵ denote the symmetric bilinear
eigenvalue on the two fixed, t-independent real unit spatial eigenvectors below (∥ϵ∥ = 1,
ϵT k̂(t) = 0 for all t; exact eigenvector status holds identically in t by axis-3 reflection
decoupling for v1 and by 1 ↔ 2 coordinate exchange antisymmetry for v2 ). Every O(a2 )improved action has O(t2 ) = O(t4 ) = 0 on both branches, with exact O(t6 ) coefficients:
• On v1 = (5i, 4, 3, 0) with fixed out-of-plane unit polarization ϵout = (0, 0, 0, 1):
λout (t v1 ) = (120 − 675α2 ) t6 + O(t8 ),

(51)

giving +120 for Symanzik, SHC11 , and SHC7 ; −180 for SHC9 ; and exact cancellation
8
(0) for SHC (2/5) (α2 = 45
). By contrast, because k̂3 = 0, M (t v1 ) block-diagonalizes
into M33 and a 3×3 (0, 1, 2)-block whose complementary in-plane transverse dispersion
equation is w01 w02 k̂02 + w01 w12 k̂12 + w02 w12 k̂22 = 0; this in-plane determinant factor
is strictly α2 -independent (since u3 = 0) with expansion 45 t6 + O(t8 ), and does not
cancel at θ = 2/5.
• On v2 = (3i, 2, 2, 1) with fixed unit polarization ϵ = √12 (0, 1, −1, 0):
λ(t v2 ; ϵ) =


7
− 9α2 t6 + O(t8 ),
2


(52)

giving + 72 for Symanzik, SHC11 , and SHC7 ; − 21 for SHC9 (a 7× reduction in magnitude
on this polarization); and + 19
10 for SHC (2/5).
2. (Certified Dual-Interval Dispersion at Selected Canonical Momenta and Polarizations)
Table 4 gives rigorous, mutually consistent enclosures (internal pre-rounding hull width
< 2.1 × 10−75 across Arb 256-bit and mpmath.iv 85-digit; archived outward-rounded 10digit decimal brackets of width 10−10 in certs/interval_cert.json) at seven canonical
momenta and specified polarizations. Specifically:
• Symanzik collides into a complex-conjugate ghost pair already at (π/2, π/2, 0) and
(π/2, π/2, π/2), in addition to its p⃗ = 0 real ghost pole Eghost (0) = arccosh(7) ∈
[2.6339157938, 2.6339157939].
• At (π/4, 0, 0) and (π/2, 0, 0), all unit-hypercube O(a2 )-improved actions achieve
0.0039% and 0.254% relative error (6× and 8× smaller than Symanzik).
√ At (π, π, π),
SHC (2/5) attains E = 5.203976 (4.36% pointwise error against 3π, though intermediate body-diagonal points reach 6.12% at (2π/3, 2π/3, 2π/3) and 6.98% at
(3π/4, 3π/4, 3π/4)).
• (Universal In-Plane Face-Diagonal Branch) On (p, p, 0) (u = sin2 (p/2) ∈ (0, 1)), the
second physical polarization ϵ−− = √12 (1, −1, 0) satisfies the exact α2 -independent
dispersion law
1 + 3u
cosh E−− (p, p, 0) =
,
(53)
1−u
which is strictly real and positive for all p ∈ (0, π) and diverges logarithmically as
p ↑ π (reflecting the universal ceiling Keff,−− (π, π, 0) = 0 of Theorem 1). Hence no
global uniform relative-error bound holds across the entire Brillouin zone.
16


Table 4: Certified dual-interval (internal pre-rounding hull width < 2.1 × 10−75 across Arb
256-bit and mpmath.iv 85-digit; full outward-rounded 10-digit brackets of width 10−10 archived
in certs/interval_cert.json) free gluon dispersion energies E(⃗
p) (rounded to 6 digits) and
pointwise relative errors |E − |⃗
p||/|⃗
p| at seven canonical momenta. At the equal-component facediagonal momenta (p, p, 0), the out-of-plane polarization ϵ = (0, 0, 1) is listed; the complementary
in-plane branch on (p, p, 0) satisfies (53) identically for all unit-hypercube actions (giving
E−− ( π2 , π2 , 0) = arccosh(5) ≈ 2.292432, 3.19% error, and diverging as p ↑ π).
p
⃗

Wilson S0

( π4 , 0, 0)
( π2 , 0, 0)
(π, 0, 0)
( π2 , π2 , 0)out
(π, π, 0)out
( π2 , π2 , π2 )
(π, π, π)

0.747819 (4.78%)
1.316958 (16.2%)
1.762747 (43.9%)
1.762747 (20.6%)
2.292432 (48.4%)
2.063437 (24.2%)
2.633916 (51.6%)

Symanzik (LW)

SHC9 (α2 = 94 )

8
SHC (2/5) (α2 = 45
)

SHC11 (α2 = 0)

0.785584 (0.024%) 0.785368 (0.0039%) 0.785368 (0.0039%) 0.785368 (0.0039%)
1.603497 (2.08%) 1.566799 (0.254%) 1.566799 (0.254%) 1.566799 (0.254%)
2.25677 ± 0.59450i 2.633916 (16.2%)
2.633916 (16.2%)
2.633916 (16.2%)
2.20927 ± 0.52007i 1.924847 (13.4%)
2.200789 (0.930%)
2.477889 (11.5%)
2.52614 ± 0.88191i 1.973294 (55.6%)
3.354516 (24.5%)
2.633916 + iπ
2.42402 ± 0.65855i 2.310815 (15.1%)
2.800651 (2.94%)
3.464758 (27.3%)
2.81121 ± 0.92835i 2.207174 (59.4%)
5.203976 (4.36%)
2.292432 + iπ

3. (Global Classical Coercivity and Local Conditional Weak-Coupling Stability Margin) Every
SHC (θ) (θ ∈ [0, 1]) obeys the global nonlinear coercivity bound SHC (θ)[U ] ≥ 31 S0 [U ] ≥ 0,
vanishing iff every plaquette is flat. Furthermore, along any smooth weak-coupling trajectory
c(g 2 ) = c(0) + g 2 c(1) + O(g 4 ) in the 13-orbit unit-hypercube basis starting at SHC (θ)
(θ ∈ ( 38 , 1]) that preserves non-negativity on unoccupied orbits (cj (g 2 ) ≥ 0) and satisfies
wnorm (g 2 ) = 1 and a1 (g 2 ) ≤ 0 (in particular, any trajectory remaining on the non-negative
on-shell O(a2 )-improved manifold a1 (g 2 ) = a2 (g 2 ) = 0), there exists g∗2 > 0 such that for
all g 2 ∈ [0, g∗2 ), strict positivity of all initially occupied weights (c0 (g 2 ) > 0, c9 (g 2 ) > 0, and
c11 (g 2 ) > 0 when θ < 1), Wilson coercivity S ≥ c0 (g 2 )S0 , all-coupling site-RP, and global
marginal Gaussian link-RP (Keff (⃗
p; g 2 ) ⪰ 0) all persist.
Proof. Part 1 follows by exact Taylor expansion of the unit-normalized Rayleigh quotient
ϵ† M (t v)ϵ/∥ϵ∥2 from (11) through O(t6 ) (certified in Layer 2). Part 2 is verified by simultaneous
256-bit Arb and 85-digit mpmath.iv evaluation (Layer 3); equation (53) follows directly from
8u
(23) at (p, p, 0), where B−− = 8u and Keff,−− = 1 − u, giving cosh E−− = 1 + 2(1−u)
= 1+3u
1−u . For
1
θ
4
Part 3, c0 (0) = 13 > 0, c9 (0) = 72
> 0, c11 (0) = 1−θ
48 (> 0 for θ < 1), and α2 (0) = 9 θ > 6 are strict
2
inequalities; hence for small g ≥ 0 along the specified trajectory, all initially occupied weights
remain strictly positive and η(g 2 ) := −8a1 (g 2 ) ≥ 0 is small with α̃2 := α2 (g 2 )/(1 − 3η) > 16 .
At η = 0 (a1 (g 2 ) = 0), Keff (⃗
p; g 2 ) ⪰ 0 follows directly from Theorem 3 since α2 (g 2 ) > 16 . For
η > 0 (a1 (g 2 ) < 0), substituting α1 = − 13 + η into (11) decomposes M (k; 1, − 13 + η, α2 ) =
(1 − 3η)M (1) (k) + 3ηMWilson (k) where M (1) = M (k; 1, − 13 , α̃2 ) and both summands have strictly
positive scalar denominators σ1 , σ2 > 0. By the rank-1 superadditivity identity for Schur
complements,

v1 v1T
v2 v2T
(v1 + v2 )(v1 + v2 )T
σ1 σ2
+
−
=
σ1
σ2
σ1 + σ2
σ1 + σ2


v1
v2
−
σ1 σ2


v1
v2
−
σ1 σ2

T

⪰ 0,

(54)

we obtain Keff (M ) ⪰ (1−3η)Keff (M (1) )+3ηKeff (MWilson ) ≻ 0 on p⃗ˆ⊥ everywhere on T3 \{0}.
Remark 3 (Sharpness of the a1 (g 2 ) ≤ 0 Condition). Because Keff,−− (π, π, 0) = −24a1 is locked
to 0 on a1 = 0, marginal Gaussian link-RP is not an open condition in the unrestricted weight
1
space. Along the two-orbit perturbation c0 (g 2 ) = 13 − 48g 2 , c9 (g 2 ) = 72
+ g 2 , both weights
4
1
2
2
stay positive and wnorm = 1, α2 = 9 + 32g > 6 , yet a1 = +3g > 0 immediately drives
Keff,−− (π, π, 0) = −72g 2 < 0. By contrast, any perturbation with a1 (g 2 ) < 0 moves strictly into
the interior of Gaussian link-RP.
17


8

Four-Layer Verification Coverage, Scope Demarcation, and
Open Problems

The companion MIT repository
(https://github.com/lluiseriksson/hypercube-improved-ym) archives four
complementary verification layers. To maintain exact honesty about verification coverage, we
state precisely what each layer establishes and what rests on the analytical proofs in
Sections 3–7:
• Layer 1 (Pure-Init Lean 4.36.0 Formalization): Four standalone modules
(ConservationAndCeiling, FarkasDimensions, BernsteinGaussLaw,
LinkRPObstruction) proving 27 theorems over Int/Nat with zero Mathlib dependencies,
zero sorry, zero Classical.choice, zero native_decide, and zero warnings under lake
build –wfail (audit in certs/lean_axioms_audit.txt, showing all axioms lie inside
{propext, Quot.sound}). Layer 1 formally certifies the algebraic, Farkas-dual,
universal-d polynomial sign, degree-(2, 2, 2) Bernstein non-negativity, linear
weight-arithmetic coercivity inequalities, and rational-arithmetic consequences once the
loop coefficients, Bernstein expansions, and exact-cover counts are supplied; it does not
formalize continuum gauge expansions, nonlinear matrix actions, Haar integration, or
arbitrary-length loop enumeration.
• Layer 2 (Zero-Float Exact-Q Computation): src/verify_exact_q.py passes an
automated AST audit (AST=(0, 0, 0): zero float literals, zero float(), zero /) and
deterministically computes and verifies certs/exact_q_cert.json: exhaustive
enumeration of all 13 length-≤ 8 orbits, general-d rational polynomials via quaternion
SU(2) expansion, Farkas duals and all 10 two-orbit solutions, 4D 3-basis parameters, exact
degree-(2, 2, 2) Bernstein expansions and edge degeneracy Q(t, 1, 1; 61 ) = 0, exact 12-edge
chair Weingarten contractions (including vanishing mixed c9 c11 term), exact
unit-normalized O(a4 ) null-wave eigenvalues (both polarizations), and 8 length-10
stress-test orbits. Arbitrary-length universality in Theorem 1 is established by the
analytical proof in Section 3.
• Layer 3 (Dual Arbitrary-Precision Interval Arithmetic): src/verify_
intervals.py computes all Table 4 dispersion energies and thresholds simultaneously in
python-flint Arb (256-bit) and mpmath.iv (85-digit), emitting outward-rounded
10-digit brackets in certs/interval_cert.json (hull width < 2.1 × 10−75 ).
• Layer 4 (Independent Nonlinear Lattice Gauge & Concordance Tests): tests/
test_hypercube_ym.py (6 tests, pytest -W error) independently checks nonlinear
SU(2)/SU(3)/SU(4) positivity and 4D Z2 two-plane π-flux zero modes, non-constant
smooth 4D SU(3) continuum limit via Richardson extrapolation, direct 4D Brillouin-zone
3-basis, Hessian corner M00 (0, π, π, π), universal in-plane branch (53), α2 = 16 edge
degeneracy, exact U(1) 12-edge chair contraction including vanishing c9 c11 cross term,
exhaustive temporal-span-≤ 1 verification across all 892 4D loops/site, and cross-layer
SHA-256/schema/Lean concordance.
Scope Demarcation. Our results cover exact tree-level (O(a2 ) and O(a4 )) improvement,
finite-volume Osterwalder–Seiler site-RP, global classical coercivity, weak-coupling Gaussian linkRP classification, and small-β non-perturbative link-RP breakdown. Dimensional non-existence
in Theorem 2 applies specifically to unit-hypercube loops of length ≤ 8 (existence of non-negative
improved actions at loop length ≥ 10 in d ≥ 6 is not settled here). We do not compute 1-loop
(1)
radiative coefficients ci (g 2 ) [6, 9], nor do we construct a non-perturbative continuum limit or
Yang–Mills mass gap.
18


Open Problems.
1. 1-Loop Radiative Improvement on the 13-Orbit Unit-Hypercube Basis: Compute the
(1)
explicit 1-loop O(g 2 a2 ) counterterms ci for SHC9 and SHC (2/5) and determine whether
(1)
the resulting 1-loop trajectory enters the non-negative cone (cj ≥ 0 for unoccupied orbits)
and its maximal coupling g∗2 .
2. Non-Perturbative SU(2) Link-RP Witnesses: Since Im Tr W ≡ 0 for N = 2, construct an
explicit non-perturbative gauge-invariant SU(2) witness determining whether link-RP fails
at large β for SHC11 and at small β for SHC9 when G = SU(2).
3. Non-Perturbative Glueball Scaling of SHC9 and SHC (2/5): Test numerically in 4D SU(3)
Monte Carlo simulations whether all-coupling site-RP (exact even-step Bachas concavity),
ghost-freedom, and O(a2 ) improvement yield improved rotational symmetry and glueball
effective-mass plateaus compared to Wilson and Symanzik actions.

A

Statement-to-Artifact Concordance

Table 5 records the exact division of labor between analytical proofs in the manuscript and the
four verification layers.

B

Explicit Extraction Data for Theorems 2 and 4

All 13 Orbit Representatives and Completeness of the r ∈ {0, 1, 2} Decomposition
(Theorem 2). Writing ±a for a unit step in direction ±êa , canonical representatives for all 13
O(d, Z) non-backtracking unit-hypercube orbits of length ≤ 8 are:
O0 = (+0, +1, −0, −1),

O7 = (+0, +1, −0, +2, −1, +3, −2, −3),

O1 = (+0, +1, −0, +2, −1, −2),

O8 = (+0, +1, −0, +2, +3, −1, −2, −3),

O2 = (+0, +1, +2, −0, −1, −2),

O9 = (+0, +1, −0, +2, +3, −1, −3, −2),

O3 = (+0, +1, −0, −1, +0, +1, −0, −1),

O10 = (+0, +1, +2, −0, +3, −1, −2, −3),

O4 = (+0, +1, −0, −1, +0, +2, −0, −2),

O11 = (+0, +1, +2, −0, +3, −2, −1, −3),

O5 = (+0, +1, −0, −1, +2, +3, −2, −3),

O12 = (+0, +1, +2, +3, −0, −1, −2, −3),

O6 = (+0, +1, −0, +2, +0, −1, −0, −2).
For any loop of length L ≤ 8 inside {0, 1}d , each active axis must be traversed at least twice
(once +, once −); hence any embedding with r ≥ 3 axes outside the 4D test subspace {0, 1, 2, 3}
has at most L − 2r ≤ 2 active 4D steps, whose product on any 4D background (Uµ = I for µ ≥ 4)
reduces by closure to the identity W = I and contributes identically zero. Thus r ∈ {0, 1, 2} is
exhaustive for every d ≥ 4.
Using anti-Hermitian quaternion generators Aµ = vµ · (i⃗σ ) with vµ ∈ Z3 , the five constant
backgrounds used in Layer 2 are B (1) = (e1 , e2 , 0, 0), B (2) = (e1 , e2 , e3 , 0), B (3) = (e1 , e2 , e3 , e1 +
e2 + e3 ), B (4) = (e1 , 2e2 , 3e3 , 0), and B (5) = (e1 , 2e2 , 3e3 , e1 + 2e2 + 4e3 ). By completeness of the
three-operator Lüscher–Weisz dimension-6 basis {I1 , I2 , I3 } modulo integrated total derivatives
[6, Sec. 2] (which holds identically for all d ≥ 4 because every hypercubic-invariant dimension-6
contraction of D and F uses at most 3 distinct Lorentz indices), the nonsingular invariant matrix
across rows B (1) , B (2) , B (3) with columns (I1 , I2 , I3 ) in half-trace quaternion units (equal to 12
of the Section 2 SU(2) trace convention, so row B (2) reads (96, 192, 192) with C3 = −48),
32
64
32


M3 =  96 192 192  ,
480 1344 1056




det M3 = −1 179 648 ̸= 0,

19

(55)


Table 5: Exact concordance distinguishing analytical proofs from Layer 1 (Lean algebraic/Farkas/Bernstein/arithmetic kernel theorems), Layers 2–3 (exact-Q and dual-interval
JSON keys), and Layer 4 (independent pytest checks).
Result

Layer 1 (Lean 4.36.0 pure-Init)

Layers 2–3 (JSON
Keys)

Layer 4 (pytest)

Analytical Scope

Thm 1

temporal_span_le_one_
offshell_nogo, temporal_span_
le_one_eom_lockin, three_
basis_dispersion_fix, face_
diagonal_universal_ceiling,
zone_edge_universal_value

free_gluon_3basis_
4d, length10_
universal_sample

test_4d_brillouin_
zone_..., test_site_
reflection_
positivity_...

Arbitrary-length sum
rule, 3-basis Ward
proof, pencil pole
reality

Thm 2

all_13_orbits_conservation_
law_all_d, farkas_d4_max_c0_
one_third, farkas_d5_zero_
plaquette_forced, farkas_na_
strictly_negative_all_d_ge_6,
farkas_ab_strictly_negative_
all_d_ge_9, abelian_
plaquette_orbit12_all_4_to_8

orbits_le8, farkas_
and_polytope

test_nonlinear_sun_
positivity_...,
test_nonconstant_
smooth_su3_...

Dual uniqueness,
opposite-sign a2 pair
exclusion, 4D π-flux

Thm 3

hessian_weight_positivity_
all_u_v, zone_corner_
marginal_threshold, hc9_hc11_
hc7_3basis_parameters,
interpolation_threshold_and_
pythagorean, bernstein1d_
expand, symBernstein3D_nonneg,
s00_positivity_all_a2_nonneg,
Q_bernstein_coeffs_nonneg_
all_a2_ge_1_6, Tr_bernstein_
coeffs_nonneg_all_a2_ge_1_6,
universal_marginal_gaussian_
link_rp_sufficiency, Q_hc9_
exact_corner_values, Q_
threshold_exact_corner_
values

bernstein_gauss_
law_universal

test_4d_brillouin_
zone_...

Real-valued [0, 1]3
Bernstein lift, exact
zero set (α2 > 61 vs
1
)
6

Thm 4

joint_saturation_eliminates_
plaquettes_12edge, chair_
12edge_strict_negativity

chair_12edge_
weingarten_SUN

test_12edge_chair_
link_rp_...

One-cut gauge fixing,
rank-1
Haar/Weingarten
identity, O(β̃ 3 )

Thm 5

hc9_hc11_global_coercivity,
oa4_pythagorean_and_
sevenfold_gain

oa4_null_wave_
dispersion,
dispersion_table,
exact_thresholds

test_certificate_
provenance_...

Convex
decomposition on
a1 ≤ 0 manifold,
in-plane branch (53)

uniquely determines (a1 , a2 , a3 ) for arbitrary SU(N ) from these constant SU(2) probes, while
B (4) and B (5) provide overdetermined cross-checks (all five obeying (4)).
Complete Analytical Classification of All 36 Crossing 8-Link Loops in E12 and
Universal Proof of Lidx = 10 (Theorem 4). Label the six oriented edges of C1 sequentially
as e1 , . . . , e6 (W (C1 ) = e1 e2 e3 e4 e5 e6 ) and the corresponding slice-0 edges of C0 as f1 , . . . , f6
(W (C0 ) = f1 f2 f3 f4 f5 f6 ). Any crossing 8-link loop supported
inside E12 must traverse 2 temporal

links at a distinct pair of vertices {u, v} ⊂ V (C1 ) ( 62 = 15 pairs total), connecting u → v along
one arc of C1 of length k and returning v → u along one arc of C0 of length 6 − k. Classifying
all 15 pairs by cyclic distance dC1 (u, v) ∈ {1, 2, 3} yields exactly 36 unoriented candidate 8-link
loops:
• dC1 (u, v) = 1 (6 adjacent pairs, 2 loops/pair of slice lengths (1, 5) and (5, 1), 12 loops
total): 8 belong to O7 and 4 belong to O9 (M0 , M1 , M2 , M3 below).
• dC1 (u, v) = 2 (6 distance-2 pairs, 2 loops/pair of slice lengths (2, 4) and (4, 2), 12 loops
20


total): 8 belong to O8 and 4 belong to O11 (L0 , L1 , L2 , L3 below).
• dC1 (u, v) = 3 (3 antipodal pairs, 4 loops/pair of slice lengths (3, 3), 12 loops total): 2
belong to O6 (3-axis), 4 belong to O10 , and 6 belong to O9 (M4 , . . . , M9 below).
This exhausts all 12 + 12 + 12 = 36 crossing 8-link loops inside E12 , confirming analytically that
O9 has exactly 10 and O11 has exactly 4 supported crossing loops:
• Orbit 9 (O9 , 10 supported crossing loops): Their oriented spatial subwords (after setting
the two crossing temporal links at x0 = 0 to I) are:
M0 = e2 f3 f4 f5 f6 f1 ,

M1 = f2 e3 e4 e5 e6 e1 ,

−1 −1 −1 −1 −1
M2 = e−1
5 f4 f3 f2 f1 f6 ,

−1 −1 −1 −1
M3 = f5−1 e−1
4 e3 e2 e1 e6 ,

−1 −1
M4 = f1 e−1
1 e6 e5 f5 f6 ,

M5 = f3−1 e3 e4 e5 f5−1 f4−1 ,

M6 = f1 f2 f3 e4 e5 e6 ,

M7 = e1 e2 e3 f4 f5 f6 ,

−1 −1
M8 = f2 e−1
2 e1 e6 f6 f1 ,

M9 = f2−1 e2 e3 e4 f4−1 f3−1 .

The 6 ordered T+ exact covers (cancelling C1 C0 ) are (M0−1 , M1−1 ), (M2 , M3 ), (M6−1 , M7−1 )
and their swapped pairs. The 4 ordered T− exact covers (cancelling C1 C0−1 ) are (M4 , M9−1 ),
(M5−1 , M8 ) and their swapped pairs.
• Orbit 11 (O11 , 4 supported crossing loops) and parity exclusion of mixed covers: The
−1 −1 −1 −1 −1
4 supported crossing loops are L0 = e−1
1 e6 f5 f4 f3 f2 , L1 = e3 e4 f5 f6 f1 f2 , and
−1 −1 −1 −1 −1 −1
their slice-exchanged partners L2 = f1 f6 e5 e4 e3 e2 , L3 = f3 f4 e5 e6 e1 e2 , forming
(11,11)
(11,11)
−1
nT+
= 4 ordered T+ covers ((L0 , L2 ), (L−1
= 0. Every
1 , L3 ), and swaps) and nT−
O11 loop has even slice edge-counts (2, 4) or (4, 2), whereas every O9 loop has odd slice
(9,11)
edge-counts (1, 5), (5, 1), or (3, 3), forcing nT± = 0 by parity.
• Universal topological proof of Lidx = 10: Every exact cover (La , Lb ) partitions C1 into
two contiguous arcs of lengths (k, 6 − k) (1 ≤ k ≤ 5) and C0 into two contiguous arcs
of lengths (6 − k, k), each traversed in exact opposite order by La or Lb . Contracting
consecutive matched edges via (49) along any contiguous arc of length m ≥ 1 closes m − 1
interior color-index loops, yielding (k − 1) + (5 − k) + (5 − k) + (k − 1) = 8 interior
loops. Collapsing each of the four arcs to a single effective edge reduces the four traces
to Tr(AB) Tr(CD) Tr(A−1 D−1 ) Tr(B −1 C −1 ) (in T+ , or with C, D reversed in T− ), whose
four boundary junctions always pair into 2 outer color-index loops. Hence Lidx = 8 + 2 = 10
(N 10−12 = N −2 ) holds universally for all 14 exact covers.

References
[1] K. G. Wilson, Confinement of quarks, Phys. Rev. D 10 (1974), 2445–2459.
[2] K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Ann. Phys. 110 (1978),
440–471.
[3] K. Symanzik, Continuum limit and improved action in lattice theories. I. Principles and ϕ4
theory, Nucl. Phys. B 226 (1983), 187–204.
[4] G. Curci, P. Menotti, and G. Paffuti, Symanzik’s improvement for lattice gauge theory,
Phys. Lett. B 130 (1983), 205–208.
[5] M. Lüscher and P. Weisz, Definition and general properties of the transfer matrix in
continuum limit improved lattice gauge theories, Nucl. Phys. B 240 (1984), 349–361.
21


[6] M. Lüscher and P. Weisz, On-shell improved lattice gauge theories, Commun. Math. Phys.
97 (1985), 59–77; Erratum 98 (1985), 433.
[7] C. Bachas, Convexity of the quarkonium potential, Phys. Rev. D 33 (1986), 2723–2725.
[8] P. Menotti and A. Pelissetto, General proof of Osterwalder–Schrader positivity for the
Wilson action, Commun. Math. Phys. 113 (1987), 369–373.
[9] M. Alford, W. Dimm, G. P. Lepage, G. Hockney, and P. B. Mackenzie, Lattice QCD on
small computers, Phys. Lett. B 361 (1995), 87–94.
[10] D. Weingarten, Asymptotic behavior of group integrals in the limit of infinite rank, J. Math.
Phys. 19 (1978), 999–1001.
[11] B. Collins, Moments and cumulants of polynomial random variables on unitary groups, the
Itzykson–Zuber integral, and free probability, Int. Math. Res. Not. 2003 (2003), 953–982.
[12] L. Eriksson, Exact Reflection Positivity Thresholds, Ghost-Free Stability, and Dimensional
No-Go Bounds for 6-Link Unit-Hypercube Improved Lattice Gauge Actions, AIRR.SCIENCE
ARR-2026-10EGR8M6MQ8F48JQ (2026).

22
