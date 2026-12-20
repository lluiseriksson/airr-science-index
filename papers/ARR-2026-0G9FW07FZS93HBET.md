# Universal Simplex-Rotation Infrared Bounds, Non-Asymptotic O(log q) Potts Scaling, and Machine-Checked Critical-Point Enclosures for d-Dimensional Potts and Ising Models

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0G9FW07FZS93HBET/](https://airr.science/papers/ARR-2026-0G9FW07FZS93HBET/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0G9FW07FZS93HBET/ARR-2026-0G9FW07FZS93HBET-v1.pdf](https://airr.science/papers/ARR-2026-0G9FW07FZS93HBET/ARR-2026-0G9FW07FZS93HBET-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0G9FW07FZS93HBET` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Potts model, Ising model, infrared bound, reflection positivity, Gaussian domination, simplex rotation, Fortuin-Kasteleyn random-cluster model, semidefinite programming, self-avoiding walks, Dobrushin-Shlosman uniqueness, critical temperature bounds, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 7.00/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260g9fw07fzs93hbet.v1](https://n2t.net/ark:/77985/a1arr20260g9fw07fzs93hbet.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Simplex-Rotation Infrared Bounds, Non-Asymptotic O(log q) Potts Scaling, and Machine-Checked Critical-Point Enclosures for d-Dimensional Potts and Ising Models. AIRR.SCIENCE, ARR-2026-0G9FW07FZS93HBET (v1). https://airr.science/papers/ARR-2026-0G9FW07FZS93HBET/

```bibtex
@article{arr_2026_0g9fw07fzs93hbet,
  author  = {Lluis Eriksson},
  title   = {{Universal Simplex-Rotation Infrared Bounds, Non-Asymptotic O(log q) Potts Scaling, and Machine-Checked Critical-Point Enclosures for d-Dimensional Potts and Ising Models}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0G9FW07FZS93HBET (v1)},
  url     = {https://airr.science/papers/ARR-2026-0G9FW07FZS93HBET/},
}
```

## Abstract

We generalize Qiu's (2026) planar-rotation infrared bound from the three-dimensional Ising model to the ferromagnetic q-state Potts model on all hypercubic lattices Z^d (d >= 3, q >= 2) and establish machine-checked, zero-float two-sided critical-point enclosures across three and four dimensions. By embedding the q Potts colors into a regular (q-1)-simplex in R^q tilted toward the diagonal with mutual inner products e^{-beta} and rotating in the single plane span{u_0, u_1}, we prove global Gaussian domination |Z(a)| <= Z(0) via per-site orthogonal factorization and bond-bisecting reflection positivity on Z^d, obtaining lambda(k) G_P_hat(k) <= C_P(q, v, g_tilde_L):= (1+v)((1-v)^2 + q v (1 - g_tilde_L)) / (v(1 + (q-1)v)), which reduces identically at q = 2 to Qiu's planar-rotation bound v^{-1} + v - 2 g_L. We also establish a periodic-torus reflection-positivity obstruction explaining why the standard pointwise-fixing torus ansatz fails on non-hypercubic root lattices D_d (d >= 3) and 3D BCC. Eliminating g_tilde_L via the nearest-neighbor sum rule produces a universal closed-form cubic critical-point criterion with two direct consequences: (i) an explicit non-asymptotic O(log q) upper bound e^{beta_c(Z^d, q)} <= q/(2d-2) + 2 W_d + 1 improving exponentially over Frohlich-Simon-Spencer (1976) Theta(q) and sharpening the leading e^{beta_c} slope of Fortuin-Kasteleyn Bernoulli percolation comparison on Z^3 and Z^4 without external percolation thresholds; and (ii) a one-line Ising bound K_c(Z^d) <= (1/4) log(1 + 2d I_d/(d-1)) matching the Fisher-Gaunt (1964) 1/d expansion through O(d^{-3}) and closing 83.2% of the 4D Ising FSS gap. Upgrading the pointwise infrared bound into a Full Spectral Infrared Linear Matrix Inequality (LMI) combined with generalized q >= 2 Fortuin-Kasteleyn Z_I(b)^{-1} exterior-deletion inequalities and full/punctured reflection-positivity constraints yields exact rational LDL^T Shell-SDP dual certificates for 3D/4D Potts and Ising models. Paired with exact integer Collatz-Wielandt Perron-Frobenius certificates for finite-memory self-avoiding-walk automata (up to 126,348 states on Z^4, plus independent D_3 and D_4 lower bounds) and a constructive four-site square Dobrushin-Shlosman sequential coupling, we certify 0.147739 < K_c(Z^4) < 0.150566 (1.89% relative width, 83.4% FSS gap closed), 0.4158 < beta_c(Z^3, 3) < 0.6180, 0.4571 < beta_c(Z^3, 4) < 0.7490, 0.3015 < beta_c(Z^4, 3) < 0.4215, K_c(Z^3) < 0.23038, K_c(D_3) > 0.097108, and K_c(D_4) > 0.044681. All finite algebraic identities, rational weak-duality lemmas, and benchmark polynomial inequalities are kernel-verified in 9 standalone pure-Init Lean 4.36.0 theorems, while all quadrature, Shell-SDP, SAW, and Dobrushin-Shlosman enclosures are audited by an AST-checked zero-float exact-Q verifier. Code: https://github.com/lluiseriksson/potts-ising-simplex-ir-critical-bounds (v1.0.0).

## Full Text

AIRR.SCIENCE · ARR-2026-0G9FW07FZS93HBET v1 [Mathematical physics] 10 Dec 2026

Universal Simplex-Rotation Infrared Bounds,
Non-Asymptotic O(log q) Potts Scaling, and
Machine-Checked Critical-Point Enclosures for
d-Dimensional Potts and Ising Models
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026
AIRR Record ID: ARR-2026-0G9FW07FZS93HBET

Abstract
We establish a universal simplex-rotation infrared bound for the ferromagnetic q-state
Potts model (q ≥ 2) on d-dimensional hypercubic lattices Zd (d ≥ 3). Embedding the q
−β
Potts colors into the regular (q − 1)-simplex S q−1 ⊂ Rq with mutual inner product e√
and
rotating in the two-dimensional plane spanned by u0 = q −1/2 1 and u1 = (e1 − e2 )/ 2, we
prove global Gaussian domination |Z(a)| ≤ Z(0) on every even periodic torus ΛL = (Z/LZ)d
via bond-bisecting reflection positivity and orthogonal factorization. Differentiating twice at
ϵ = 0 collapses the first-order cross-term into an exact site gradient for every q ≥ 2, yielding

2
(1
+
v)
(1
−
v)
+
q
v
(1
−
g̃
)
eβ − 1
L
b P (k) ≤ CP (q, v, g̃L ) :=

λ(k) G
,
v := β
,
e +q−1
v 1 + (q − 1)v
which reduces identically at q = 2 to the recent planar-rotation bound of Qiu (2026). We
also prove an explicit finite-torus no-go obstruction showing why the analogous simultaneous
root-bisecting torus reflection-positivity step fails on every periodic quotient of the simply-laced
root lattices Dd (d ≥ 3) as well as on the 3D BCC lattice. On Zd , eliminating g̃L through
the nearest-neighbor sum rule gives a closed-form cubic critical-point upper bound with three
d
q
immediate consequences: (i) an explicit non-asymptotic bound eβc (Z ,q) ≤ 2d−2
+ 2dId + 1,
d
−1
giving βc (Z , q) ≤ log q − log(2d − 2) + O(q ), which improves exponentially over the classical
Fröhlich–Simon–Spencer (1976) infrared bound Θ(q) and strictly sharpens even the leading
constant of Fortuin–Kasteleyn Bernoulli-percolation comparison in d = 3, 4 without requiring
external percolation
thresholds; (ii) for Ising models (q = 2), the closed-form bound Kc (Zd ) ≤

2dId
1
4 log 1 + d−1 , which matches the Fisher–Gaunt (1964) high-dimensional expansion through
O(d−3 ) (whereas Fröhlich–Simon–Spencer fails at O(d−3 )) and closes 83.2% of the classical
four-dimensional Ising gap in a single line; and (iii) a Full Spectral Infrared Linear Matrix
Inequality coupled with generalized Fortuin–Kasteleyn ZI (b)−1 exterior-deletion inequalities
and exact reflection-positivity semidefinite constraints that strictly sharpens the cubic bound
on finite shells (pushing 4D Ising to 83.4% gap closure and 3D 3- and 4-state Potts to 67.5% and
68.5%). Pairing these upper bounds with finite-memory self-avoiding-walk Perron–Frobenius
automata (Z4 memory 4, 6, 8, 10, plus independent root-lattice lower bounds on D3 and D4 ) and
a constructive sequential-coupling four-site square Dobrushin–Shlosman criterion yields exact-Q
certified two-sided enclosures including 0.147739 < Kc (Z4 ) < 0.150566 (1.89% relative width),
0.4158 < βc (Z3 , 3) < 0.6180, 0.4571 < βc (Z3 , 4) < 0.7490, and 0.3015 < βc (Z4 , 3) < 0.4215.
All Watson/Green enclosures (O(h4 ) Simpson–Milne quadrature), dual SDP LDLT witnesses,
integer Collatz–Wielandt eigenvectors, and four-site couplings are verified in an AST-audited
zero-float exact-Q certifier, and the core algebraic, non-asymptotic O(log q), O(d−3 ), weakduality, and Z4 memory-4 SAW theorems are formally kernel-checked in standalone pure-Init
Lean 4.36.0.

1


Keywords: Potts model, Ising model, infrared bound, reflection positivity, semidefinite programming, self-avoiding walks, Dobrushin–Shlosman uniqueness, computer-assisted proof, Lean 4.

1

Introduction and Summary of Main Results

Determining rigorous, quantitative enclosures for the critical inverse temperature βc (Zd , q) of
ferromagnetic q-state Potts models (q ≥ 2) on d-dimensional hypercubic lattices (d ≥ 3) is a classical
benchmark problem in rigorous statistical mechanics. On the two-dimensional square lattice Z2 ,
√
planar self-duality and random-cluster methods yield the exact critical point βc (Z2 , q) = log(1+ q)
for every q ≥ 1 [1]. In dimensions d ≥ 3, no exact closed form is known, and rigorous critical-point
upper bounds have historically followed three distinct paradigms:
1. Infrared bounds via reflection positivity: The foundational bound of Fröhlich, Simon, and
Spencer (FSS) [10, 9, 3] yields
βcFSS (Zd , q)

Id
=
q,
2

Id :=

Z
[−π,π]d

dd k
1
.
(2π)d
j=1 (1 − cos kj )

Pd

(1)

While universal across all d ≥ 3, (1) suffers from two structural limitations: it grows linearly
as Θ(q) for fixed d, and at q = 2 (where the standard Ising coupling is K = β/2) its high1
dimensional expansion KFSS (Zd ) = 12 Id = 2d
+ 4d12 + 8d33 + O(d−4 ) deviates already at O(d−3 )
from the exact Fisher–Gaunt expansion [8, 11]:
Kc (Zd ) =

1
1
7
+ 2+
+ O(d−4 ).
2d 4d
24d3

(2)

2. Fortuin–Kasteleyn (FK) stochastic comparison to Bernoulli percolation: By the standard
β −1
stochastic domination ϕZd ,p,q ⪰st ϕZd ,v,1 with v = eβe+q−1
[13, Theorem 3.21], percolation
bond
d
occurs whenever v > pc (Z ), yielding the universal O(log q) upper bound
d

eβc (Z ,q) ≤

pbond
(Zd )
c
q + 1.
1 − pbond
(Zd )
c

(3)

However, turning (3) into an explicit rigorous number requires an external rigorous upper
bound on pbond
(Zd ) (e.g., pbond
(Zd ) ≤ pbond
(Z2 ) = 1/2, which gives only eβc ≤ q + 1), and
c
c
c
even plugging in the non-rigorous numerical thresholds pbond
(Z3 ) ≈ 0.24881 and pbond
(Z4 ) ≈
c
c
0.16013 gives leading coefficients 0.3312 and 0.1907.
3. Large-q contour, Pirogov–Sinai, and mean-field discontinuous-transition methods: For sufficiently large q, Kotecký and Shlosman [16] and Laanait et al. [17] established the exact
asymptotic scaling βc (Zd , q) = d1 log q + O(q −1/d ), while Biskup and Chayes [4] combined
reflection positivity with mean-field energy-entropy bounds to prove discontinuous transitions
at large q or high d, without producing sharp explicit finite-q enclosures for q = 3, 4 in d = 3, 4.
Very recently, Qiu [19] introduced a new infrared mechanism for the three-dimensional Ising
model (d = 3, q = 2) by replacing the linear spin-space shift of [10] with an orthogonal planar
rotation of two unit vectors in R2 separated by angle 2α = arccos(e−2K ). This produced an
b L (k) ≤ u−1 + u − 2gL (u = tanh K) depending explicitly on the
improved infrared bound λ(k)G
nearest-neighbor correlation gL , which combined with an 18-spin local shell linear program and
an induced-bond shortest-path lower bound pinned Kc (Z3 ) ∈ (0.2164203058, 0.2293910295).
In the present paper, we generalize this rotation mechanism to the ferromagnetic q-state Potts
model for all q ≥ 2 and all dimensions d ≥ 3 on Zd , prove a structural torus reflection-positivity
obstruction explaining why the analogous finite-torus step fails on non-hypercubic lattices (Dd and
BCC), upgrade the pointwise infrared bound into a Full Spectral Infrared Linear Matrix Inequality
(LMI) with generalized FK–FKG ZI (b)−1 exterior-deletion inequalities, and combine it with finitememory self-avoiding-walk (SAW) automata and a four-site square Dobrushin–Shlosman sequential
coupling to obtain machine-checked, zero-float exact-Q two-sided critical-point enclosures.
2


1.1

Setup and Notation

On the even periodic d-dimensional hypercubic torus ΛL = (Z/LZ)d (d ≥ 3, L ∈ 2N) with
undirected edge set EL and coordination number z = 2d, the ferromagnetic q-state Potts model
(q ≥ 2) at inverse temperature β > 0 is given by the Gibbs measure
µL (σ) =


X
1
exp β
δσx ,σy ,
ZL
{x,y}∈E

(4)

σ ∈ {1, . . . , q}ΛL .

L

When q = 2, identifying σx ∈ {1, 2} with sx ∈ {+1, −1} gives δσx ,σy = 12 (1 + sx sy ), so β = 2K
P
recovers the standard Ising Hamiltonian −K {x,y} sx sy . We define the normalized Potts two-point
function and nearest-neighbor correlation
GP (x − y) :=

q ⟨δσx ,σy ⟩L − 1
,
q−1

g̃L := GP (e1 ),

(5)

b P (k) =
which satisfies GP (0) = 1, GP (x) ∈ [0, 1], and reduces to ⟨s0 sx ⟩L at q = 2. Let G
P
Pd
−ik·x
∗
GP (x) denote its Fourier transform on the dual torus ΛL , let λ(k) := 2 j=1 (1−cos kj )
x∈ΛL e
be the discrete Laplacian symbol, and define the Watson return constant Wd := d Id and randomwalk Green’s function at the origin Jd := Wd /(2d) = Id /2.

1.2

Main Results

Theorem 1.1 (Universal q-State Potts Simplex-Rotation Infrared Bound on Zd ). Let d ≥ 3, q ≥ 2,
β −1
and β > 0, and set v := eβe+q−1
∈ (0, 1). On every even periodic hypercubic torus ΛL = (Z/LZ)d
(L ∈ 2N) and for every nonzero dual momentum k ∈ Λ∗L \ {0},


b P (k) ≤ CP (q, v, g̃L ) :=
λ(k) G

(1 + v) (1 − v)2 + q v (1 − g̃L )
v 1 + (q − 1)v


(6)

.

At q = 2 (where v = tanh K and g̃L = ⟨s0 se1 ⟩L ), (6) reduces identically to Qiu’s planar-rotation
b P (k) ≤ v −1 + v − 2g̃L [19, Proposition 6.1].
bound λ(k)G
Theorem 1.2 (Closed-Form Cubic Bound, Non-Asymptotic O(log q) Scaling, and O(d−3 ) Match).
Let d ≥ 3, q ≥ 2, z = 2d, and Wd = d Id . Write E := eβ > 1.
(a) Universal cubic critical-point bound: Long-range order (lim supL→∞ |Λ1L |2

x,y GP (x −

P

y) > 0, hence β ≥ βc (Zd , q)) holds whenever

Wd q (2E + q − 2) < (E − 1)(E + q − 1) (z − 2)E − (q − 2) ,


(7)

E−1
or equivalently, in terms of v = E+q−1
, Wd (1 + v)(1 − v)2 < v z(1 + (q − 1)v) − q(1 + v) .


(b) Non-asymptotic O(log q) infrared bound: For every q ≥ 2 and every d ≥ 3,
q
d
eβc (Z ,q) ≤
+ 2Wd + 1,
hence
βc (Zd , q) ≤ log q − log(2d − 2) + O(q −1 ). (8)
2d − 2
This improves exponentially over the classical FSS infrared bound βcFSS (Zd , q) = I2d q = Θ(q),
1
and its explicit leading constant 2d−2
strictly beats even the exact-percolation FK–Bernoulli
comparison (3) on Z3 (0.2500 < 0.3312) and Z4 (0.1667 < 0.1907) with no external percolation
threshold.
(c) Closed-form Ising bound and exact O(d−3 ) Fisher–Gaunt match: At q = 2, (7)
factorizes explicitly to
Kc (Zd ) ≤ K1 (Zd ) :=

1
2d Id
log 1 +
4
d−1


=

1
1
7
1
+ 2+
+ 4 + O(d−5 ),
3
2d 4d
24d
2d

(9)

matching the Fisher–Gaunt expansion (2) through O(d−3 ). At d = 4, K1 (Z4 ) = 0.15057458
closes 83.2% of the classical FSS gap (0.15493339 → 0.1496947) in a single line.
3


Table 1: Summary of zero-float exact-Q certified two-sided critical-point enclosures on Zd , compared
against classical baselines (1-site Dobrushin / basic SAW lower bounds and Fröhlich–Simon–Spencer
1976 upper bounds) and Monte Carlo benchmarks [18, 15, 2, 14]. For 3D Ising (Z3 , q = 2), Qiu
[19] obtained the specialized 18-shell-spin bound (0.2164203, 0.2293910); our universal framework
provides new exact-Q certified enclosures for 4D Ising and 3D/4D q-state Potts (q ≥ 3).
Model (Zd , q)
4

Classical LB FSS UB Certified LB Certified UB MC Ref. FSS Closed

4D Ising (Z , 2), Kc
3D Ising (Z3 , 2), Kc
3D 3-Potts (Z3 , 3), βc
3D 4-Potts (Z3 , 4), βc
4D 3-Potts (Z4 , 3), βc
3D 10-Potts (Z3 , 10), βc

0.146134†
0.211180
0.390378
0.424296
0.289958
—

0.154933
0.252731
0.758193
1.010924
0.464800
2.527310

0.147739
0.216420∗
0.415800
0.457100
0.301500
—

0.149695
0.221655
0.550565
0.628630
0.386300
∼ 0.903

0.150566
0.230380
0.618000
0.749000
0.421500
1.309000

83.4%
71.9%
67.5%
68.5%
55.2%
75.0%

† Z4 SAW memory-4 baseline (also Lean-verified). ∗ Specialized 3D Ising induced-bond lower bound of Qiu [19]. Every bold

number in the Certified LB and Certified UB columns is verified in exact zero-float rational arithmetic by src/verify_zero_
float.py.

Theorem 1.3 (Full Spectral Infrared LMI and Certified Shell-SDP Refinement). On any finite
shell S = I ∪ B ⊂ ΛL (where B = ∂I is the exterior vertex boundary of I), let GP |S and GRW |S be
b P (0)
the |S| × |S| correlation and random-walk Green matrices on S, and let m2 := limL→∞ |Λ1L | G
along any convergent subsequence of torus Gibbs states. Then:
(a) The limiting boundary marginal µ on {1, . . . , q}B satisfies the Full Spectral Infrared LMI
m2 11T + CP (q, v, g̃) GRW S − GP S ⪰ 0,

(10)

together with exact translation-invariance equalities, full and punctured reflection-positivity
PSD constraints on µ(b) and µ(b)/ZI (b), and exact Fortuin–Kasteleyn ZI (b)−1 exteriorP
δ
−p (u,v)
deletion inequalities b µ(b) bu ,bvZI (b)Γ
≥ 0 for every finite subgraph Γ ⊂ ΛL \ I and every
pair u, v ∈ B.
(b) Exhibiting explicit rational dual PSD witnesses (Yeven , Yodd , Z (p) ⪰ 0) verified by exact rational
LDLT factorization and scalars (λs ≥ 0, νr ) yields the strict exact-Q Shell-SDP critical-point
upper bounds (each strictly improving Theorem 1.2 with certified positive spontaneous order
m2 > 0, closing 83.4% of the 4D Ising FSS gap):
βc (Z3 , 3) < 0.6180,

βc (Z3 , 4) < 0.7490,

Kc (Z3 ) < 0.23038,

βc (Z4 , 3) < 0.4215,

Kc (Z4 ) < 0.150566.

Theorem 1.4 (Certified Two-Sided Enclosures on Zd and Root-Lattice SAW Lower Bounds).
Combining Theorems 1.2 and 1.3 with exact integer Collatz–Wielandt Perron–Frobenius certificates
for finite-memory SAW automata (Z4 memory 4, 6, 8, 10) and an explicit sequential-coupling foursite square Dobrushin–Shlosman uniqueness certificate establishes the exact-Q verified two-sided
Zd enclosures in Table 1. Independently, applying the finite-memory SAW automaton method to
the simply-laced root lattices D3 (3D FCC, memory 6) and D4 (memory 5) certifies the rigorous
lower bounds Kc (D3 ) > 0.097108 and Kc (D4 ) > 0.044681.

2

Proof of the General q-State Potts Simplex-Rotation Infrared
Bound

2.1

Regular (q − 1)-Simplex Embedding and Planar Rotation
β

−1
Fix q ≥ 2 and β > 0, and let v := eβe+q−1
∈ (0, 1), so that

eβ =

1 + (q − 1)v
,
1−v

e−β =

1−v
,
1 + (q − 1)v
4

1 − e−β =

qv
.
1 + (q − 1)v

(11)


q
Let u0 := q −1/2 (1, . . . , 1) ∈ Rq be the unit diagonal vector, and let w1 , . . . , wq ∈ u⊥
0 ⊂ R be the
unit vertices of a regular (q − 1)-simplex centered at the origin, satisfying

∥wa ∥ = 1,

wa · u0 = 0,

wa · wb = −

1
,
1 + (q − 1)v

sin2 α :=

1
q−1

(a ̸= b).

(12)

Define α ∈ (0, π/2) by
cos2 α :=

(q − 1)v
,
1 + (q − 1)v

(13)

and embed the q Potts colors into the unit sphere S q−1 ⊂ Rq via
na := cos α u0 + sin α wa

(a ∈ {1, . . . , q}).

(14)

Then ∥na ∥2 = cos2 α + sin2 α = 1, and for a ̸= b,
na · nb = cos2 α −

sin2 α
1−v
=
= e−β .
q−1
1 + (q − 1)v

Consequently, up to the constant prefactor eβ|EL | , the Potts edge weight on every bond {x, y} ∈ EL
is exact:
eβδσx ,σy = eβ (nσx · nσy ).
w1 −w2
Now choose the unit vector u1 := ∥w
=
1 −w2 ∥

q

q−1
⊥
2q (w1 − w2 ) ∈ u0 , and let R(θ) ∈ SO(q) denote
the planar rotation by angle θ ∈ R in the two-dimensional subspace span{u0 , u1 } fixing {u0 , u1 }⊥

pointwise:

R(θ)u0 = cos θ u0 + sin θ u1 ,

R(θ)u1 = − sin θ u0 + cos θ u1 ,

R(θ) {u0 ,u1 }⊥ = Id.

(15)

For any scalar field a : ΛL → R, define the rotated partition function
Z(a) :=

X

Y

wσx ,σy (ay − ax ),

wa′ ,b′ (θ) := na′ · R(θ)nb′ .

(16)

σ∈{1,...,q}ΛL {x,y}∈EL

Note that wa′ ,b′ (−θ) = na′ ·R(−θ)nb′ = (R(θ)na′ )·nb′ = wb′ ,a′ (θ), so wσx ,σy (ay −ax ) is independent
of the orientation of the undirected edge {x, y}. Clearly Z(0) = e−β|EL | ZL > 0, and Z(a + c1) =
Z(a) for any constant c ∈ R.

2.2

Gaussian Domination on Zd and Torus Obstructions on Non-Hypercubic
Lattices

Lemma 2.1 (Global Gaussian Domination via Bond-Bisecting Reflection Positivity on Zd ). Let
ΛL = (Z/LZ)d (d ≥ 3, L ∈ 2N). For every real field a ∈ RΛL ,
(17)

|Z(a)| ≤ Z(0).

In particular, for any fixed h : ΛL → R, the smooth function ψ(ϵ) := log Z(ϵh) attains a global
maximum at ϵ = 0, so ψ ′′ (0) ≤ 0.
Proof. Because R(·) is a one-parameter subgroup of SO(q) satisfying R(θ1 )T R(θ2 ) = R(θ2 − θ1 ),
every rotated edge weight admits the exact rank-q per-site orthogonal factorization
wσx ,σy (ay − ax ) = nσx · R(ay − ax ) nσy = R(ax ) nσx · R(ay ) nσy


=

q
X
r=1

5

ur (σx , ax ) ur (σy , ay ),
(18)


where the vector u(c, ϕ) := R(ϕ) nc ∈ Rq depends solely on the single-site color c ∈ {1, . . . , q}
and single-site field ϕ ∈ R. Crucially, orthogonality of R(ϕ) makes the single-site inner product
independent of ϕ:
u(c, ϕ) · u(c′ , ϕ) = R(ϕ) nc · R(ϕ) nc′


= nc · nc′ = wc,c′ (0)

(19)

identically for all ϕ ∈ R and all c, c′ ∈ {1, . . . , q}.
Let H be any hyperplane perpendicular to a coordinate axis ej bisecting two opposite layers of
edges (e.g., xj ≡ 12 and xj ≡ L+1
(mod L)). Then H partitions ΛL = Λ− ⊔ Λ+ into two congruent
2
halves exchanged by the reflection ΘH , with no vertices on H, and every cut edge e ∈ Ecut is a
mirror pair {xe , ye } with xe ∈ Λ− and ye = ΘH xe ∈ Λ+ . Substituting (18) on Ecut separates the
two halves completely:
X

X

⃗
r∈{1,...,q}|Ecut |

σ−

Z(a) =

Ψ− (σ− ; a− )

Y

ure (σxe , axe )

X

Ψ+ (σ+ ; a+ )

σ+

e∈Ecut


ure (σye , aye ) ,

Y
e∈Ecut

where the first parenthesized factor depends exclusively on (σ− , a− ) in Λ− and the second
exclusively on (σ+ , a+ ) in Λ+ . Applying Cauchy–Schwarz over ⃗r ∈ {1, . . . , q}|Ecut | yields
|Z(a)|2 ≤

X X
⃗
r

σ−

Ψ− (σ− ; a− )

Y

ure (σxe , axe )

e∈Ecut

2 X X
⃗
r

σ+

Ψ+ (σ+ ; a+ )

Y

ure (σye , aye )

2

.

e∈Ecut

′ on
Since all factors are real, expanding the first square introduces an independent spin copy σ−
′ (z) (z ∈ Λ ). Summing over r ∈ {1, . . . , q}
Λ− , which we place on Λ+ by setting σ+ (ΘH z) := σ−
−
e
on each cut edge e = {xe , ΘH xe } applies (19) with the same single-site field ϕ = axe , yielding
q
X

ure (σxe , axe ) ure (σΘH xe , axe ) = u(σxe , axe ) · u(σΘH xe , axe ) = wσxe ,σΘH xe (0).

re =1

Meanwhile, every interior edge {z1 , z2 } ⊂ Λ− and its reflected copy {ΘH z1 , ΘH z2 } ⊂ Λ+ carry
weights wσz1 ,σz2 (az2 − az1 ) and wσΘH z1 ,σΘH z2 (az2 − az1 ), matching the reflected field asym
defined
−
sym
sym
sym
sym
by a− (z) = a(z) (z ∈ Λ− ) and a− (ΘH z) = a(z) (which satisfies a− (ΘH xe ) − a− (xe ) = 0 on
sym
every cut edge and asym
− (ΘH z2 ) − a− (ΘH z1 ) = az2 − az1 on every reflected interior edge). The
sym
second square equals Z(a+ ) identically, so
sym
|Z(a)|2 ≤ Z(asym
− ) Z(a+ )

(20)

holds for every a ∈ RΛL .
Now fix any a ∈ RΛL and let A ⊂ R be the finite set of values taken by a. Among all fields
b ∈ AΛL , let M := max |Z(b)|, and choose a maximizer b∗ with the largest number of constant
edges |{{x, y} ∈ EL : b∗x = b∗y }|. If b∗ is not constant on ΛL , there exists an edge {x, y} ∈ EL
with b∗x ̸= b∗y . Let H be the bond-bisecting coordinate hyperplane bisecting {x, y}. By (20), both
(b∗ )sym
and (b∗ )sym
also belong to AΛL and attain M. Every constant edge of b∗ in Λ− remains
−
+
sym
constant in (b∗ )− , every constant edge of b∗ in Λ+ remains constant in (b∗ )sym
+ , and every cut
edge becomes constant in both reflections (while {x, y} was non-constant in b∗ ). Hence the sum
of constant-edge counts of (b∗ )sym
and (b∗ )sym
strictly exceeds twice that of b∗ , contradicting
−
+
maximality. Therefore b∗ is constant, and |Z(a)| ≤ |Z(b∗ )| = Z(0).
Remark 2.2 (Torus Reflection-Positivity Obstructions on Non-Hypercubic Lattices: 3D BCC
and Root Lattices Dd ). One might naturally ask whether Lemma 2.1 extends directly to nonhypercubic lattices such as 3D BCC or the simply-laced root lattices Dd (d ≥ 3, including 3D
FCC = D3 and 4D D4 ). Two distinct structural obstructions prevent the finite-torus chessboard
argument from applying:

6


1. 3D BCC lattice (z = 8): Coordinate planes {x1 = m} carry no crossing bonds (site-RP holds),
but integer-site reflections fix the staggered field a(x) = (−1)x1 . Across a bond-bisecting
plane x1 = 12 , each site (0, y, z) couples obliquely to (1, y ± 1, z ± 1) with crossing kernel
c y , kz ) = 4 cos ky cos kz , which takes negative values and violates bond-bisecting reflection
K(k
positivity.
2. Obstruction to standard periodic-torus Weyl reflection positivity on root lattices Dd (d ≥ 3):
On infinite Dd , a Weyl reflection Θγ,m (x) = x − (γ · x − m)γ across {γ · x = m} bisects parallel
edges {x, x + γ} while fixing the hyperplane {γ · x = m} pointwise. In the standard finite-torus
reflection-positivity ansatz on a quotient Dd /Γ (d ≥ 3), one requires Θγ,m to decompose
Dd /Γ = Λ− ⊔ ΛH ⊔ Λ+ with both opposite boundary hyperplanes fixed pointwise so that each
Cauchy–Schwarz squared factor reproduces a partition function on the same quotient graph
Dd /Γ. Letting Pγ := min{n > 0 : n ∈ γ · Γ} denote the period of γ · x, this pointwise-fixing
P
condition for every root γ requires Pγ to be even and 2γ γ ∈ Γ. Picking any two roots
α, β ∈ Φ(Dd ) with α · β = 1 (e.g., α = e1 + e2 , β = e1 + e3 ) then yields β · ( P2α α) = P2α ∈ Pβ Z
P
P
and α · ( 2β β) = 2β ∈ Pα Z, forcing Pα ≤ 21 Pβ ≤ 14 Pα , which is impossible. (On the standard
quotient Dd /(LZ)d , the opposite plane H2 = {α · x ≡ m + L/2} is shifted by L2 α ̸≡ 0 (mod L),
and direct enumeration on a 16-site D3 torus violates (20).)
For this reason, Theorems 1.1–1.3 are stated and proved strictly on Zd (d ≥ 3), whereas Fisher’s
SAW lower bound in Section 5 requires no reflection positivity and applies directly to D3 and D4 .

2.3

Proof of Theorem 1.1

Proof of Theorem
q 1.1. For each color a ∈ {1, . . . , q}, define its u1 -projection τa := wa · u1 . From
(12) and u1 = q−1
2q (w1 − w2 ), direct evaluation gives
s

τ1 =

q
,
2(q − 1)

s

τ2 = −

q
,
2(q − 1)

τa = 0

(a ≥ 3).

(21)

These satisfy the exact Sq -symmetric moments:
q
X

q

1X 2
1
,
τa =
q a=1
q−1

τa = 0,

a=1

X
1
1
τa τb = −
,
q(q − 1) a̸=b
(q − 1)2

X
1
2q
(τa − τb )2 =
.
q(q − 1) a̸=b
(q − 1)2

(22)

⊥
Decomposing na = cos α u0 + (sin α τa ) u1 + n⊥
a with na ⊥ {u0 , u1 }, the rotated edge weight (16)
evaluates exactly for all a, b ∈ {1, . . . , q} to
⊥
wab (θ) = cos2 α + sin2 α τa τb cos θ + cos α sin α (τa − τb ) sin θ + n⊥
a · nb .


(23)

Hence at θ = 0:
′
wab
(0) = cos α sin α (τa − τb ),

′′
wab
(0) = − cos2 α + sin2 α τa τb .


(24)

The decisive cancellation is that whenever τa − τb ̸= 0, we necessarily have a =
̸ b, and therefore
wab (0) = e−β in all color combinations (whether {a, b} = {1, 2} or one color lies in {3, . . . , q}).
Consequently,
′ (0)
wab
= eβ cos α sin α (τa − τb )
∀ a, b ∈ {1, . . . , q}.
(25)
wab (0)

7


Fix any real test function h : ΛL → R, and let W (ϵ) :=
first derivative collapses into an exact site gradient:

Q

{x,y}∈EL

wσx ,σy (ϵ(hy −hx ))
. By (25), the
wσx ,σy (0)

X
X
d
τσx (−∆h)x .
= eβ cos α sin α
(τσx − τσy )(hy − hx ) = −eβ cos α sin α
log W (ϵ)
dϵ
ϵ=0
x∈Λ
{x,y}∈E
L

L

(26)

1
By Sq color-permutation symmetry of µL , ⟨τσx ⟩L = 0 and ⟨τσx τσy ⟩L = q−1
GP (x − y) (checking
1
1
x = y gives q−1 via (22), and x ̸= y follows by Sq invariance since τa τb averages to − (q−1)
2 for

a ̸= b). Therefore,
VarµL


d
log W
dϵ
0


X
1
(−∆h)x (−∆h)y GP (x − y).
q − 1 x,y∈Λ

= e2β cos2 α sin2 α ·

(27)

L

Using (11) and (13), the prefactor simplifies to
e2β cos2 α sin2 α
(1 + (q − 1)v)2
1
(q − 1)v
1
v
=
·
·
·
=
.
q−1
(1 − v)2
1 + (q − 1)v 1 + (q − 1)v q − 1
(1 − v)2
Next, compute the expected second derivative
*

d2
− 2 log W
dϵ
0

+

*

=

(hy − hx )

X

2

{x,y}∈EL

L

−

wσ′′x ,σy (0)
wσx ,σy (0)

+


σx ,σy (0) 2

 w′

+

wσx ,σy (0)

.
L

L
By Sq color symmetry of µL , conditioned on σx = σy (probability peq = 1+(q−1)g̃
) the shared
q
color is uniform on {1, . . . , q}, so (22) gives

w′′  w′ 2
κeq := E −
σx = σy
+
w
w


= cos2 α +

sin2 α
1+v
=
.
q−1
1 + (q − 1)v

L)
Conditioned on σx ̸= σy (probability pne = (q−1)(1−g̃
), the ordered pair (σx , σy ) is uniform on
q
the q(q − 1) distinct pairs, so (22), (11), and (13) yield

w′′  w′ 2
+
σx ̸= σy
κne := E −
w
w


=


= e

β

sin2 α
cos α −
(q − 1)2

!

2

+ e2β cos2 α sin2 α ·

2q
(q − 1)2

q−1−v
2qv
(q − 1) + qv + v 2
+
=
.
(q − 1)(1 − v) (q − 1)(1 − v)2
(q − 1)(1 − v)2

Combining both cases via peq = 1 − pne and factoring the exact polynomial identity
(q − 1) + qv + v 2 1 + (q − 1)v − (q − 1)(1 + v)(1 − v)2 = q 2 v(1 + v)


gives

1+v
q−1
+
(1 − g̃L ) κne − κeq
1 + (q − 1)v
q


1+v
qv(1 − g̃L )
=
1+
.
1 + (q − 1)v
(1 − v)2

κ(g̃L ) := peq κeq + pne κne =

(28)

By Lemma 2.1, ψ ′′ (0) = VarµL ((log W )′ |0 ) + ⟨(log W )′′ |0 ⟩L ≤ 0. Substituting (27) and (28) and
taking hx = cos(k · x) (or sin(k · x)) for any k ∈ Λ∗L \ {0}, we have (−∆h)x = λ(k)hx and
P
P 2
2
{x,y} (hy − hx ) = λ(k)
x hx , whence
v
b P (k) ≤ λ(k) κ(g̃L ).
λ(k)2 G
(1 − v)2
v
Dividing both sides by (1−v)
2 λ(k) > 0 yields (6). At q = 2, the factor 1 + v cancels identically
2

2

L)
L
against 1 + (q − 1)v = 1 + v, leaving (1−v) +2v(1−g̃
= 1+v −2vg̃
= v −1 + v − 2g̃L .
v
v

8


3

Closed-Form Cubic Bound, O(log q) Scaling, and O(d−3 ) Match

Proof of Theorem 1.2. (a) On any even hypercubic torus ΛL = (Z/LZ)d (z = 2d), Fourier inversion
at x = 0 and x = e1 gives
1 = GP (0) =
1 − g̃L =

1 X b
1 b
1 X 1
GP (0) +
GP (k) ≤ m2L + CP (q, v, g̃L )
,
|ΛL |
|ΛL | k̸=0
|ΛL | k̸=0 λ(k)

(29)


1 X
1 X
b P (k) ≤ 1 CP (q, v, g̃L ),
GP (0) − GP (e) =
λ(k) G
z e∈N (0)
z |ΛL | k̸=0
z

b P (0) = 1 2
where m2L := |Λ1L | G
|ΛL |

CP (q, v, g̃L ) ≤

(30)

x,y GP (x − y). Substituting (30) into (6) gives

P

(1 + v)(1 − v)2
q(1 + v)
+
CP (q, v, g̃L ).
v(1 + (q − 1)v) z(1 + (q − 1)v)

Whenever z(1 + (q − 1)v) − q(1 + v) > 0, rearranging yields the g̃L -independent upper bound
z (1 + v)(1 − v)2
.
v z(1 + (q − 1)v) − q(1 + v)

CP (q, v, g̃L ) ≤ CP∗ (q, v, z) :=

(31)

Passing to the thermodynamic limit L → ∞ in (29), the Riemann sum |Λ1L | k̸=0 λ(k)−1 converges
to Jd = Wd /z = Id /2 (since λ(k) ≍ ∥k∥2 near 0 is integrable in d ≥ 3). Hence
P

lim sup m2L ≥ 1 − Jd CP∗ (q, v, z) = 1 −
L→∞

Wd (1 + v)(1 − v)2
.
v z(1 + (q − 1)v) − q(1 + v)

To pass from lim supL→∞ m2L > 0 to β ≥ βc (Zd , q), invoke the Edwards–Sokal coupling [13,
(L)
−β . Fix any integer R ≥ 1
Theorem 1.16], which gives GP (0, x) = ϕper
ΛL ,p,q (0 ↔ x) with p = 1 − e
and box BR = [−R, R]d . For every L > 2R and every site x ∈ ΛL \ BR , the connection event
{0 ↔ x} in ΛL implies {0 ↔ ∂BR } inside BR . Since q ≥ 1, FKG positive association implies that
the marginal of ϕper
ΛL ,p,q on the edges of BR is stochastically dominated by the wired random-cluster
wired
wired
measure ϕBR ,p,q [13, Theorem 3.8 and Proposition 4.10], so ϕper
ΛL ,p,q (0 ↔ x) ≤ ϕBR ,p,q (0 ↔ ∂BR )
for all x ∈
/ BR . Averaging over x ∈ ΛL yields
m2L =

1 X (L)
|BR |
G (0, x) ≤
+ ϕwired
BR ,p,q (0 ↔ ∂BR ).
Ld x∈Λ P
Ld
L

wired (p, q) := ϕwired (0 ↔
Taking lim supL→∞ and then R → ∞ (where ϕwired
BR ,p,q (0 ↔ ∂BR ) ↓ θ
Zd ,p,q
2
wired
∞) by monotone convergence [13, Theorem 4.19]) gives lim supL→∞ mL ≤ θ
(p, q). Thus
lim supL→∞ m2L > 0 implies θwired (p, q) > 0, hence p ≥ pc (Zd , q) and β ≥ βc (Zd , q) [13, Section 5.1].
q
qE
E−1
Substituting v = E+q−1
, 1 + v = 2E+q−2
E+q−1 , 1 − v = E+q−1 , and 1 + (q − 1)v = E+q−1 , clearing the
positive factor (E + q − 1)3 , and cancelling q > 0 produces (7) (kernel-verified in Lean 4.36.0 as
cubic_E_polynomial_identity).
q
(b) Set E := z−2
+ 2Wd + 1. For every q ≥ 2, z ≥ 3, and Wd > 0:
q
q
1. E − 1 = z−2
+ 2Wd > z−2
> 0;

2. (z − 2)E − (q − 2) = (z − 2)(2Wd + 1) + 2 > 2Wd (z − 2) > 0;
3. 2E + q − 2 < 2(E + q − 1) (equivalently 0 < q).
Multiplying these three strict positive inequalities yields
Wd q (2E + q − 2) < 2Wd q (E + q − 1) < (E − 1)(E + q − 1) (z − 2)E − (q − 2) ,


9


(a) 3D Hypercubic Potts (ℤ 3, z = 6)
FSS (1976) IR:
Θ(q)
FK-Bernoulli (pc ≈ 0.2488): log(1 + 0.331q)
Explicit Thm. 1.2(b): log( q4 + 2W3 + 1)
Cubic IR bound β1(ℤ 3, q)
Large-q asymp. 13 log q
Monte Carlo reference

12
10

6
4
2
0

10

20

FSS (1976) IR: I2 q = Θ(q)
FK-Bernoulli (pc ≈ 0.1601): log(1 + 0.191q)
Explicit Thm. 1.2(b): log( q6 + 2W4 + 1)
Cubic IR bound β1(ℤ 4, q)
Large-q asymp. 14 log q
Monte Carlo reference
4

8

0

(b) 4D Hypercubic Potts (ℤ 4, z = 8)

9

I3
q=
2

Critical inverse temperature βc

Critical inverse temperature βc

14

30

Number of Potts states q

40

8
7
6
5
4
3
2
1
0

50

0

10

20

30

Number of Potts states q

40

50

Figure 1: Large-q critical-point upper bounds on (a) Z3 and (b) Z4 . Our closed-form cubic infrared
bound β1 (Zd , q) stays strictly below the FK–Bernoulli percolation curve log(1 + q pc /(1 − pc ))
for all q ≥ 2 without
external percolation input, while the explicit non-asymptotic bound

q
log 2d−2 + 2Wd + 1 reduces FSS (1976) Θ(q) to O(log q) with a strictly smaller leading eβc slope
than FK–Bernoulli (0.2500 < 0.3312 in 3D; 0.1667 < 0.1907 in 4D), surpassing FK–Bernoulli for
q ≥ 38 in 3D and q ≥ 104 in 4D.
q
so (7) holds strictly at E = z−2
+ 2Wd + 1. Taking logarithms gives (8) (kernel-verified for all
integers q ≥ 2, z ≥ 3 and all positive rationals Wd = Wn /Wd′ as universal_log_q_potts_bound
in Lean 4.36.0).
(c) At q = 2, (7) reduces to 4Wd E < (z − 2)E(E 2 − 1) (verified in Lean as ising_q2_clo
2d Id
d
sed_form_factorization). Cancelling E = e2K > 0 yields e4K > 1 + 4W
z−2 = 1 + d−1 , proving

−1 dd k
1 Pd
by moments of
j=1 cos kj
[−π,π]d 1 − d
(2π)d
Pd
P
P
P
d
3 2
15 3
3
2
4
6
cos kj ) ] = 2 , E[( cos kj ) ] = 4 d − 8 d, E[( cos kj ) ] = 8 d + O(d2 )) yields
j=1 cos kj (E[(
Id = x + 12 x2 + 43 x3 + 23 x4 + O(x5 ) with x := 1/d. Defining

the first equality in (9). Expanding Id = d1

u :=

R

2Id
9
15
2d Id
=
= 2x + 3x2 + x3 + x4 + O(x5 ),
d−1
1−x
2
2
2

3

4

expanding 41 log(1 + u) = 41 (u − u2 + u3 − u4 + O(x5 )) yields
K1 (Zd ) =

1
1
7
1
x + x2 + x3 + x4 + O(x5 ),
2
4
24
2

matching Fisher–Gaunt (2) through O(d−3 ) (rational series algebra verified in Lean as high_dim
_d3_coefficients_exact).
Figure 1 compares our cubic and explicit bounds against FSS (1976), FK–Bernoulli percolation
comparison (3), and the Pirogov–Sinai large-q asymptotic d1 log q, while Figure 2 displays the
O(d−3 ) Fisher–Gaunt convergence. At d = 4, q = 2, (9) gives K1 (Z4 ) = 0.15057458, closing 83.2%
of the classical FSS gap in a single line.

4

Full Spectral Infrared LMI, Generalized FK–FKG Exterior
Deletion, and Shell-SDP Refinement

While Theorem 1.2 uses only the two scalar Fourier projections k = 0 and λ(k), Theorem 1.1 holds
pointwise for every k ̸= 0. We now convert this pointwise bound into a single semidefinite constraint
on any finite shell S = I ∪ B ⊂ ΛL and combine it with generalized Potts exterior-deletion and
reflection-positivity inequalities.
10


Scaled residual d 3(Kub(ℤ d) − KFG, 3(d))

Exact O(d −3) High-Dimensional Fisher–Gaunt Match of K1(ℤ d) vs. FSS (1976)
FSS (1976): d 3(KFSS − KFG, 3) → 38 − 247 = 121
Our 1-line bound: d 3(K1 − KFG, 3) = 21d + O(d −2) → 0

1.2
1.0
0.8
0.6
0.4
0.2
0.0

Asymptotic FSS gap 1/12 ≈ 0.0833

3

4

5

6

7

8

Spatial dimension d

9

10

11

12

Figure 2: Scaled high-dimensional residual d3 Kub (Zd ) − KFG,3 (d) comparing K1 (Zd ) against
KFSS (Zd ) = Id /2 for d = 3, . . . , 12. Our closed-form bound matches Fisher–Gaunt through O(d−3 )
1
7
1
(d3 residual = 2d
+ O(d−2 ) → 0), whereas FSS retains a permanent gap 38 − 24
= 12
.


4.1

Proof of the Full Spectral Infrared LMI and Generalized ZI (b)−1 Deletion

Proof of Theorem 1.3(a). 1. Full Spectral Infrared LMI. Fix a finite region I ⊂ ΛL , its exterior
P
vertex boundary B = ∂I, and S = I ∪ B. For any vector c ∈ RS , let cb(k) := x∈S cx e−ik·x . By
Plancherel’s identity on ΛL and Theorem 1.1,
cT GP S c =
≤

X
1
b P (k)
b P (0) + 1
|cb(k)|2 G
|cb(0)|2 G
|ΛL |
|ΛL | k̸=0

x∈S

1 X |cb(k)|2
|ΛL | k̸=0 λ(k)


X

cx

2

m2L + CP (q, v, g̃L )

= cT m2L 11T + CP (q, v, g̃L ) GRW,L S c,
→ GRW (x − y) as L → ∞ (since d ≥ 3). Because
where GRW,L (x − y) := |Λ1L | k̸=0 cos(k·(x−y))
λ(k)
S
this holds for all c ∈ R , passing to any convergent subsequence of the finite-dimensional
boundary marginals µL on {1, . . . , q}B and order parameter m2L → m2 ∈ [0, 1] yields (10).
Observe that (10) simultaneously enforces every nonnegative trigonometric test polynomial
P
PQ (k) = x,y∈S Qxy eik·(x−y) (Q ⪰ 0) supported on S, and because CP (q, v, g̃) is affine linear in g̃
P
and every entry of GP |S is linear in µ(b) via the DLR conditional expectation ⟨f ⟩L = b µL (b)⟨f ⟩I,b ,
(10) is an exact linear matrix inequality in (µ, m2 ).
2. Generalized ZI (b)−1 Fortuin–Kasteleyn
Exterior-Deletion Inequalities (all q ≥ 2). Let

P
P
ZI (b) := σI ∈{1,...,q}I exp β e∈E(I,I∪B) δσe be the interior partition function with boundary
condition b ∈ {1, . . . , q}B , and let ZΛL \I (b) be the partition function of the punctured torus ΛL \ I
(deleting I and all edges incident to I) conditioned on σB = b. Then µL (b) = ZL−1 ZI (b) ZΛL \I (b),
so the boundary marginal in the punctured torus satisfies the exact Radon–Nikodym identity
P

µΛL \I (b) =

µL (b)
ZL
.
·
ZΛL \I ZI (b)

(32)

Under the Edwards–Sokal coupling [13] between the q-state Potts model at β > 0 and the
Fortuin–Kasteleyn random-cluster measure ϕG,p,q with p = 1 − e−β ∈ (0, 1) and cluster weight
q⟨δ ,σv ⟩G −1
q ≥ 1, every two-point correlation satisfies σuq−1
= ϕG,p,q (u ↔ v). Because q ≥ 1, Holley’s
criterion implies that ϕG,p,q satisfies the FKG lattice condition and is stochastically monotone
increasing in the graph G [13]. Consequently, for any finite subgraph Γ ⊆ ΛL \ I and any pair
11


u, v ∈ B, ⟨δσu ,σv ⟩ΛL \I ≥ pΓ (u, v) := ⟨δσu ,σv ⟩Γ . Substituting (32) and multiplying by ZΛL \I /ZL > 0
yields the linear constraint
X

µL (b)

b∈{1,...,q}B

δbu ,bv − pΓ (u, v)
≥ 0,
ZI (b)

(33)

generalizing the q = 2 deletion rows of [19] to all q ≥ 2.
3. Full and Punctured Reflection-Positivity PSD Constraints. Let Π be any coordinate reflection
hyperplane of ΛL preserving I (either a site-containing plane through 0 for the 1-site star I = {0},
or the bond-bisecting plane x1 = 12 or transverse plane x2 = 0 for the 2-site edge I = {0, e1 }).
Because the Potts transfer matrix Ma,b = eβδa,b = 1 + (eβ − 1)δa,b is positive definite for all β > 0
and q ≥ 2, both µL and the punctured measure µΛL \I (since ΘΠ (I) = I) are reflection positive
across Π. Hence, conditioning on spins fixed by Π, both the full boundary probability matrix
µL (b− , ΘΠ b+ ) and the punctured matrix µL (b− , ΘΠ b+ )/ZI (b− , ΘΠ b+ ) are positive semidefinite.

4.2

Square-Root-Free Symmetry Reduction and Exact-Q Weak Duality

We implement Theorem 1.3 on two compact shells on Zd :
• 1-Site Star (I = {0}, B = {±e1 , . . . , ±ed }) for 3D 3-Potts, 3D 4-Potts, and 4D 3Potts: Under Sq × Bd , the boundary configurations collapse to 14, 20, and 28 symmetry orbits,
respectively. Retaining the symmetry-reduced trivial, dipole, and quadrupole blocks of (10) (a
sound relaxation since dropping unused irreducible blocks only enlarges the primal feasible
P
set), the unnormalized (square-root-free) trivial-Bd basis {δ0 , y∼0 δy } gives a pure-rational

1 2d
2 × 2 LMI with B0 = 2d
, supplemented by the scalar dipole (CP (G0 − G200 ) ≥ 1 − g200 )
4d2
and quadrupole (CP (G0 + G200 − 2G110 ) ≥ 1 + g200 − 2g110 ) modes, conditional full/punctured
Site-RP q × q PSD matrices across x1 = 0, and two exact multi-path Z0 (b)−1 FK–FKG deletion
rows (a (2d − 4)-layered corner cube subgraph Γ110 ⊂ ΛL \ {0} connecting e1 , e2 , and 2(d − 1)
internally disjoint 4-edge paths connecting e1 , −e1 ).
• 2-Site Edge Shell (I = {0, e1 }, |B| = 4d − 2) for 3D Ising (68 orbits) and 4D Ising
(252 orbits): Under S2 × Bd−1 × Zswap
, the unnormalized swap-even and swap-odd bases
2
P
P
P
{δ0 + δe1 , δ−e1 + δ2e1 , trans δx } and {δ0 − δe1 , δ−e1 − δ2e1 , L,trans δx − R,trans δx } yield
pure-rational 3 × 3 LMIs coupled with five exact translation-invariance equalities (including
2⟨δσej ,σe1 +ej ⟩ − 1 = gL ), ZI (b)−1 FK–FKG deletion on the direct edge {e2 , e1 + e2 } plus 2d − 3
parallel 3-edge paths, full/punctured Bond-RP across x1 = 12 , and conditional full/punctured
Site-RP across x2 = 0.
To certify m2 > 0 with zero floating-point solver trust, we solve the SDP numerically with
Clarabel to extract dual multipliers, round them to exact rationals, and verify weak duality in pure
exact-Q interval arithmetic: given rational PSD matrices Yeven , Yodd , Z (p) ⪰ 0 (each certified via
exact rational LDLT Cholesky factorization with all pivots Dk ≥ 0), scalars λs ≥ 0, and equality
multipliers νr ∈ Q, any feasible (µ, m2 ) satisfies
m2 ≥

1

n
orb
X

Tr(Yeven B0 ) i=1

µi ri ≥

min

rilo

1≤i≤norb Tr(Yeven B0 )

> 0,

(34)

where rilo is a dependency-free exact rational interval lower bound on the exact reduced cost ri (β0 )
of orbit i (exploiting GRW (v) = G0 − ∆(v) so G0 cancels identically from all non-Tr(Yeven B0 )
terms). With the rational dual witness (Yeven , Yodd , Z (p) , λs , νr ) held fixed, each of the finitely
many exact reduced costs ri (β) (i = 1, . . . , norb ≤ 252) is an explicit rational function of eβ
(hence continuous on (0, ∞)) satisfying ri (β0 ) ≥ rilo (β0 ) > 0. Consequently, the finite minimum
β 7→ min1≤i≤norb ri (β)/ Tr(Yeven B0 ) is continuous on (0, ∞) and strictly positive at β0 , so it
remains strictly positive on a nonempty interval [β0 − ε, β0 ] for some ε > 0. Evaluating weak
12


Table 2: Exact-Q certified Shell-SDP dual witnesses (Theorem 1.3), each verified by exact rational
LDLT factorization and dependency-free interval weak duality in src/verify_zero_float.py
(0.54 s total).
Model
3D 3-Potts
3D 4-Potts
4D 3-Potts
3D Ising
4D Ising

Shell
1-site
1-site
1-site
2-site
2-site

norb
14
20
28
68
252

1-Line UB

Certified m2min

Certified Shell-SDP UB

β ≤ 0.622031
β < 618/1000 = 0.6180
β ≤ 0.757697
β < 749/1000 = 0.7490
β ≤ 0.421582
β < 4215/10000 = 0.4215
K ≤ 0.230706
K < 23038/100000 = 0.23038
K ≤ 0.150575 K < 150566/1000000 = 0.150566

−4

≥ 1.160 × 10
≥ 1.000 × 10−4
≥ 3.264 × 10−5
≥ 1.589 × 10−4
≥ 1.848 × 10−5

Gain
−0.004031
−0.008697
−0.000082
−0.000326
−0.000009

duality at β0 − ε yields m2 (β0 − ε) > 0, establishing βc ≤ β0 − ε < β0 in Theorem 1.3(b). Table 2
lists all five exact-Q certified Shell-SDP dual witnesses; the general simplex weak-duality lemma
and 2 × 2 LDLT PSD theorem are also kernel-proved in Lean 4.36.0 (simplex_weak_duality,
psd_2x2_from_ldlt).

5

Certified Lower Bounds: Finite-Memory SAW Automata and
4-Site Dobrushin–Shlosman Couplings

5.1

Finite-Memory Self-Avoiding-Walk Automata on Z4 , D3 , and D4

For the Ising model (q = 2) on any vertex-transitive graph L (requiring no reflection positivity),
P
Fisher’s self-avoiding-walk inequality [7, 12] states that ⟨s0 sx ⟩ ≤ ω:0→x SAW (tanh K)|ω| , whence
P
χ(K) = x ⟨s0 sx ⟩ < ∞ whenever tanh K < 1/µ(L), where µ(L) := limn→∞ cn (L)1/n is the
connective constant. Thus

Kc (L) ≥ artanh 1/µ(L) .
(35)
To obtain a rigorous machine-checked upper bound on µ(L), fix a memory length Lmem ≥ 4
and let SLmem be the set of canonical equivalence classes (modulo the full point group Bd of L)
of self-avoiding walks of length Lmem − 1. Define the nonnegative integer transfer matrix M
on SLmem whose (i, j) entry counts one-step extensions of a representative walk i that avoid all
Lmem vertices of i (banning every cycle of length ≤ Lmem ) and whose trailing (Lmem − 1)-step
suffix canonicalizes to j. Because every true SAW is accepted by this finite-memory automaton,
cn (L) ≤ C ∥M n−Lmem +1 ∥∞ , so µ(L) ≤ ρ(M ). By the Collatz–Wielandt theorem, for any strictly
|S|
positive integer vector v ∈ N>0 and positive integers λnum , λden ,
λden (M v)i ≤ λnum vi

∀ i ∈ SLmem

=⇒

µ(L) ≤

λnum
.
λden

(36)

We verify (36) in exact integer arithmetic (with zero floating-point operations) for six automata:
• Z4 , Lmem = 4 (6 states, also kernel-verified in Lean 4.36.0 as z4_saw_mem4_certified):
µ(Z4 ) ≤ 6.891675 =⇒ Kc (Z4 ) > 0.146134.
• Z4 , Lmem = 6 (108 states): µ(Z4 ) ≤ 6.851216 =⇒ Kc (Z4 ) > 0.147009.
• Z4 , Lmem = 8 (3,287 states): µ(Z4 ) ≤ 6.830291 =⇒ Kc (Z4 ) > 0.147466.
• Z4 , Lmem = 10 (126,348 states): µ(Z4 ) ≤ 6.817856 =⇒ Kc (Z4 ) > 0.147739.
• 3D FCC (D3 ), Lmem = 6 (3,196 states): µ(D3 ) ≤ 10.330109 =⇒ Kc (D3 ) > 0.097108.
• 4D D4 , Lmem = 5 (916 states): µ(D4 ) ≤ 22.395734 =⇒ Kc (D4 ) > 0.044681.
Combined with Theorem 1.3, the 4D hypercubic Ising critical coupling is rigorously pinned to
0.147739 < Kc (Z4 ) < 0.150566 (width 0.002827, or 1.89% relative uncertainty; see Figures 3
and 4).
13


5.2

Constructive Sequential-Coupling 4-Site Square Dobrushin–Shlosman
Lower Bounds for q-State Potts

For q ≥ 3, Fisher’s Ising SAW bound does not apply directly, and stochastic comparison of
the FK random-cluster measure with Bernoulli percolation (p = 1 − e−β ) loses the 1/q factor
and yields weak lower bounds (e.g., βc (Z3 , q) ≥ 0.238). Instead, we establish sharp uniqueness
(hence exponential decay and β < βc ) via the finite-volume Dobrushin–Shlosman criterion CV
[5, 20] on the 4-site elementary square plaquette V = {0, 1, 2, 3} ⊂ Zd (arranged in cycle order
0 − 1 − 2 − 3 − 0).
Each vertex i ∈ V has 2 internal neighbors in V and 2d − 2 external neighbors in ∂V ; since Zd
is triangle-free, all |∂V | = 4(2d − 2) = 8(d − 1) boundary sites are distinct and each touches a
unique site of V . By lattice symmetry, every y ∈ ∂V is equivalent to a boundary neighbor of site 0.
By the Dobrushin–Shlosman uniqueness theorem [5], if for every pair of boundary configurations
b, b′ differing only at y (say by = 0, b′y = 1) there exists a valid joint probability coupling (X, Y ) of
µV,b and µV,b′ such that
αV (β) :=


1 X
sup E |{x ∈ V : Xx ̸= Yx }| = 2(d − 1) sup E dH (X, Y ) < 1,
|V | y∈∂V b=y b′
b=y b′

(37)

then the infinite-volume Gibbs state is unique and exhibits exponential decay of correlations,
implying β < βc (Zd , q).
Proposition 5.1 (Explicit Sequential Joint Coupling on the 4-Site Square). For any boundary
pair (b, b′ ) differing only at y ∼ 0, construct (X, Y ) ∼ (µV,b , µV,b′ ) in three steps:
1. Sample (X0 , Y0 ) from the maximal coupling π0 of the single-site marginals µV,b |0 and µV,b′ |0 .
2. If X0 = Y0 , then since y is adjacent only to site 0, the conditional distributions on {1, 2, 3}
under b and b′ are identical; set (X1 , X2 , X3 ) = (Y1 , Y2 , Y3 ) (zero disagreements).
3. If X0 = a =
̸ c = Y0 , sample (X2 , Y2 ) from the maximal coupling π2 (·, · | a, c) of the conditional
marginals on site 2. Conditioned on (X0 , X2 ) = (a, u) and (Y0 , Y2 ) = (c, v), sites 1 and 3 are
conditionally independent; sample (X1 , Y1 ) and (X3 , Y3 ) independently from their respective
maximal single-site couplings.
Then (X, Y ) is an exact joint coupling of (µV,b , µV,b′ ) with expected Hamming distance
E[dH (X, Y )] =

X
a̸=c

h

π0 (a, c) 1 +

X

(1)

(3)

i

π2 (u, v | a, c) 1u̸=v + dTV (a, u; c, v) + dTV (a, u; c, v) .

u,v

Exhaustively evaluating all external boundary color-count profiles (h0 , h1 , h2 , h3 ) in exact
zero-float integer fixed-point interval arithmetic (S = 109 outward rounding) inside src/veri
fy_zero_float.py rigorously certifies αV (β) < 1 (with outward ceiling-rounded decimal upper
bounds) for:
• 3D 3-State Potts: β = 2079
5000 = 0.4158 =⇒ αV ≤ 0.999726 < 1 (vs. 1-site Dobrushin
0.390378).
4571
• 3D 4-State Potts: β = 10000
= 0.4571 =⇒ αV ≤ 0.999914 < 1 (vs. 1-site Dobrushin
0.424296).
603
• 4D 3-State Potts: β = 2000
= 0.3015 =⇒ αV ≤ 0.999997 < 1 (vs. 1-site Dobrushin
0.289958).

14


Rigorous Two-Sided Critical-Point Enclosures: Classical vs. Certified Exact-ℚ Bounds
[-1.3%, +0.6%]

4D Ising (ℤ 4)

[-2.4%, +3.9%]

3D Ising (ℤ 3)

[-24.5%, +12.2%]

3D 3-Potts (ℤ 3)

[-27.3%, +19.1%]

3D 4-Potts (ℤ 3)

[-22.0%, +9.1%]

4D 3-Potts (ℤ 4)

−20

0

Classical baseline (1-site Dobrushin/SAW & FSS 1976)
This work (exact-Q Shell-SDP + SAW/4-site DS)
Monte Carlo critical point (0% reference)

20

40

60

Relative deviation from Monte Carlo critical point (%)

Figure 3: Normalized two-sided rigorous critical-point enclosures across all five Zd benchmark
models, expressed as percentage deviation from Monte Carlo reference values. Compared to
classical baselines (light red), our certified exact-Q bounds (deep blue) reduce total interval widths
by 31%–50% on Potts models and pin 4D Ising to 1.89% total width.

6

Zero-Float Exact-Q Watson/Green Enclosures and Formal Verification Scope

6.1

Elementary O(h4 ) Simpson–Milne Quadrature for Completely Monotone
Schwinger Integrals

To eliminate all floating-point dependencies in certifying Theorems 1.2–1.4, we certify all hypercubic
Watson integrals Id and lattice Green’s differences ∆(v) = GRW (0) − GRW (v) in pure exact rational
arithmetic (fractions.Fraction and integer fixed-point arithmetic) as follows:
1. By the Schwinger proper-time representation, GRW (v) = 12 0∞ dj=1 gvj (t) dt, where gn (t) :=
R
R
e−t In (t) = π1 0π cos(nθ)e−t(1−cos θ) dθ. Both g0 (t) and hn (t) := g0 (t) − gn (t) = π1 0π (1 −
cos nθ)e−t(1−cos θ) dθ are completely monotone on [0, ∞) (F (2k) (t) > 0 for all k ≥ 0), and
products of completely monotone functions are completely monotone.
R

Q

2. For any completely monotone integrand F on [a, b] (h = b−a), F (4) > 0 implies that Simpson’s
rule is a rigorous O(h4 ) upper bound while Milne’s open 3-point rule is a rigorous O(h4 ) lower
bound:
Z b


h
h
h
h
3h
≤
F (t) dt ≤
2F a + 4 − F a + 2 + 2F a + 4
F (a) + 4F a + h2 + F (b) . (38)
3
6
a
3. We
partition of [0, T ] with T = 64 = 82 (exact integer
√ integrate (38) on a graded rational
t
T = 8), evaluating In (t) and e by exact rational Taylor series with geometric remainder
bounds. On [64, ∞), the integral g0 (t) = π2

R 1 e−2tx2
0

√

1−x2

dx is enclosed on [0, 1/2] by the truncated
10

5x
binomial series k=0 ck x2k plus the pointwise-valid remainder bound k≥5 ck x2k ≤ c1−x
2 ≤
4
2 −t/2
10
(since 1/(1 − 1/4) = 4/3 and ck+1 < ck ), together with exponential tails ≤ 3 e
3 c5 x
(upper) and e−3t/8 (lower) on [1/2, 1], yielding closed-form rational power-law integrals.
For Green differences ∆(v), the exact identities h1 = −g0′ , Rh2 = 4(−g0′ ) − 2g0′′ , and h3 =
9(−g0′ ) − 12g0′′ + 4(−g0′′′ ) yield exact closed-form tail bounds T∞ g0d−1 (−g0′ ) dt = g0 (T )d /d.

P4

P

In under 2 s of pure exact-Q Python execution, this certifies outward-rounded seven-digit enclosures
I3 ∈ [0.50546197, 0.50546208],

I4 ∈ [0.30986672, 0.30986684],
15

I5 ∈ [0.23126155, 0.23126171].


(a) 4D Ising (ℤ 4) Two-Sided Pinning

4D Ising coupling K

0.154
0.152
0.150
0.148

Certified lower bound on m2(β)

Certified SAW lower bound Klb(mem)
MC Kc(ℤ 4) ≈ 0.149695
1-line IR upper bound 0.150575
2-site Shell-SDP upper bound 0.150566
FSS (1976) upper bound 0.154933
Certified interval (1.89% width)

0.12

0.146

0.10

(b) Certified Spontaneous Order m2(β) > 0 (3D Potts)
3D 3-Potts 1-line m2(β)
3D 3-Potts Shell-SDP cert (β = 0.618)
3D 4-Potts 1-line m2(β)
3D 4-Potts Shell-SDP cert (β = 0.749)

0.08
0.06
0.04
0.02
0.00

4

6

8

SAW finite-memory length Lmem

10

0.625 0.650 0.675 0.700 0.725 0.750 0.775 0.800
Inverse temperature β

Figure 4: (a) Two-sided pinning of the 4D Ising coupling Kc (Z4 ) across all four exact-Q certified
SAW automata (Lmem = 4, 6, 8, 10), narrowing the certified interval to (0.147739, 0.150566). (b)
Certified spontaneous order parameter lower bound m2 (β) > 0 from the 1-line cubic bound vs.
the exact-Q 1-site Shell-SDP certificates for 3D 3-state and 4-state Potts.

6.2

Verification Architecture and Honest Scope Calibration

To maintain complete clarity between formal kernel proofs, zero-float computer-assisted arithmetic,
and analytic mathematical proofs, our artifact repository [6] separates verification into two explicit
layers:
1. Standalone Pure-Init Lean 4.36.0 (lean/PottsIsingSimplexIRBounds.lean): Compiles cleanly with lean -DwarningAsError=true, zero external imports, zero sorry, zero
native_decide, and core axioms only (propext, Quot.sound, Classical.choice). It formally kernel-verifies nine theorems:
• q = 2 infrared reduction (simplex_ir_q2_reduction) and cleared E = eβ cubic identity
(cubic_E_polynomial_identity);
• Ising closed-form factorization (ising_q2_closed_form_factorization) and universal
non-asymptotic O(log q) inequality for all q ≥ 2, z ≥ 3, and positive rationals Wd (univer
sal_log_q_potts_bound);
• exact rational series algebra matching Fisher–Gaunt through O(d−3 ) from the analytically
derived Id moment coefficients (high_dim_d3_coefficients_exact);
• finite-orbit weak duality (simplex_weak_duality) and the 2 × 2 LDLT PSD theorem
(psd_2x2_from_ldlt);
• exact 6-state Z4 SAW memory-4 Collatz–Wielandt certificate (z4_saw_mem4_certified)
and seven Z3 , Z4 , Z5 benchmark cubic-bound certifications (benchmark_oneline_bounds
_certified) using our zero-float Watson upper bounds.
2. AST-Audited Zero-Float Exact-Q Certifier (src/verify_zero_float.py): Audits its
own AST to reject any floating-point literal, float() call, or numerical library import, and
independently executes in under 22 s all Z3 , Z4 , Z5 Watson/Green enclosures, all 8 Theorem 1.2
cubic checks, all 5 Theorem 1.3 Shell-SDP rational LDLT and weak-duality proofs, all 6
integer SAW Collatz–Wielandt checks (up to 126,348 states), and all 3 four-site square
Dobrushin–Shlosman coupling checks.
Analytic probability and Fourier-analysis arguments (Lemma 2.1, the thermodynamic limit passage,
the Edwards–Sokal FKG monotonicity, Fisher’s SAW inequality, and the Dobrushin–Shlosman
uniqueness theorem) are proved in Sections 2–5 and are not formalized in Lean 4.
16


7

Discussion and Open Directions

Several natural directions emerge directly from this framework:
1. Closing the O(log q) prefactor gap: Our closed-form bound (8) yields βc (Zd , q) ≤ log q −
log(2d − 2) + O(q −1 ), reducing FSS’s exponential gap Θ(q) to a constant factor d above the
exact Pirogov–Sinai asymptotic d1 log q and sharpening the FK–Bernoulli constant. Whether
a multi-plane simplex rotation in SO(q) (simultaneously rotating ⌊q/2⌋ orthogonal planes) or
larger-shell Potts SDPs can reduce the coefficient of log q remains open.
2. Larger shells and induced-bond 4D lower bounds: Extending our 2-site Full Spectral
LMI + Bond-RP SDP to the 2×2 plaquette shell for 3D 3-state Potts (with S3 ×D4 symmetry)
and generalizing Qiu’s induced-bond shortest-path weighting [19] to Z4 could narrow the 4D
Ising interval below 1% relative width and push βc (Z3 , 3) below 0.60.
3. Bypassing the finite-torus obstruction on non-hypercubic lattices: Remark 2.2
shows that no periodic torus quotient of Dd (d ≥ 3) simultaneously supports all Weyl-root
reflections. Whether free-boundary reflection positivity (with boundary corrections vanishing
in the infinite-volume limit) or bipartite sublattice embeddings can recover a rigorous simplexrotation infrared bound on 3D FCC (D3 ) and 4D D4 is an intriguing open problem.

References
[1] V. Beffara and H. Duminil-Copin, The self-dual point of the two-dimensional random-cluster model is
critical for q ≥ 1, Probab. Theory Relat. Fields 153 (2012), 511–542.
[2] A. Bazavov, B. A. Berg, and S. Dubey, Phase transition properties of 3D Potts models, Nucl. Phys. B
802 (2008), 421–434.
[3] M. Biskup, Reflection positivity and phase transitions in lattice spin models, in Methods of Contemporary
Mathematical Statistical Physics, Lecture Notes in Math. 1970, Springer, Berlin (2009), pp. 1–86.
[4] M. Biskup and L. Chayes, Rigorous analysis of discontinuous phase transitions via mean-field bounds,
Commun. Math. Phys. 238 (2003), 53–93.
[5] R. L. Dobrushin and S. B. Shlosman, Constructive criterion for the uniqueness of Gibbs field, in
Statistical Physics and Dynamical Systems, Progr. Phys. 10, Birkhäuser, Boston (1985), pp. 347–370.
[6] L. Eriksson, Potts and Ising Simplex-Rotation Infrared Bounds and Exact-Q / Lean 4.36.0 Verification
Artifacts, MIT-licensed repository, https://github.com/lluiseriksson/potts-ising-simplex-i
r-critical-bounds (2026).
[7] M. E. Fisher, Critical temperatures of anisotropic Ising lattices. II. General upper bounds, Phys. Rev.
162 (1967), 480–485.
[8] M. E. Fisher and D. S. Gaunt, Ising model and self-avoiding walks on hypercubical lattices and
“high-density” expansions, Phys. Rev. 133 (1964), A224–A239.
[9] J. Fröhlich, R. Israel, E. H. Lieb, and B. Simon, Phase transitions and reflection positivity. I. General
theory and long range lattice models, Commun. Math. Phys. 62 (1978), 1–34.
[10] J. Fröhlich, B. Simon, and T. Spencer, Infrared bounds, phase transitions and continuous symmetry
breaking, Commun. Math. Phys. 50 (1976), 79–95.
[11] P. R. Gerber and M. E. Fisher, Critical temperatures of classical n-vector models on hypercubic lattices,
Phys. Rev. B 10 (1974), 4697–4703.
[12] R. B. Griffiths, Correlations in Ising ferromagnets. II. External magnetic fields, J. Math. Phys. 8
(1967), 484–489.

17


[13] G. Grimmett, The Random-Cluster Model, Grundlehren der mathematischen Wissenschaften 333,
Springer, Berlin (2006).
[14] A. J. Guttmann and I. G. Enting, Series studies of the Potts model. III. The 3-state model on the
simple cubic lattice, J. Phys. A: Math. Gen. 27 (1994), 5801–5812.
[15] W. Janke and R. Villanova, Three-dimensional 3-state Potts model revisited with new techniques, Nucl.
Phys. B 489 (1997), 679–696.
[16] R. Kotecký and S. B. Shlosman, First-order phase transitions in large entropy lattice models, Commun.
Math. Phys. 83 (1982), 493–515.
[17] L. Laanait, A. Messager, S. Miracle-Solé, J. Ruiz, and S. Shlosman, Interfaces in the Potts model.
I. Pirogov–Sinai theory of the Fortuin–Kasteleyn representation, Commun. Math. Phys. 140 (1991),
81–91.
[18] P. H. Lundow and K. Markström, Critical behavior of the Ising model on the four-dimensional cubic
lattice, Phys. Rev. E 80 (2009), 031104.
[19] Z. Qiu, Upper and lower bounds for the critical point of the three-dimensional Ising model, preprint
arXiv:2611.31872 (November 2026).
[20] D. Weitz, Combinatorial criteria for uniqueness of Gibbs measures, Random Structures Algorithms
27 (2005), 445–475.

18
