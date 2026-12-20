# Exact Optimal Constants and Phase Transitions in the Noncommutative Khintchine Inequality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-32P4TPD5SW8TDTFS/](https://airr.science/papers/ARR-2026-32P4TPD5SW8TDTFS/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-32P4TPD5SW8TDTFS/ARR-2026-32P4TPD5SW8TDTFS-v1.pdf](https://airr.science/papers/ARR-2026-32P4TPD5SW8TDTFS/ARR-2026-32P4TPD5SW8TDTFS-v1.pdf)
- **AIRR Identifier:** `ARR-2026-32P4TPD5SW8TDTFS` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Functional Analysis, Probability, Operator Algebras
- **Keywords:** noncommutative Khintchine inequality, matrix Khintchine inequality, Schatten p-norms, optimal constants, Lowner-Heinz operator concavity, Daleckii-Krein, Steinhaus variables, phase transition, exact certificates, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.60/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202632p4tpd5sw8tdtfs.v1](https://n2t.net/ark:/77985/a1arr202632p4tpd5sw8tdtfs.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Optimal Constants and Phase Transitions in the Noncommutative Khintchine Inequality. AIRR.SCIENCE, ARR-2026-32P4TPD5SW8TDTFS (v1). https://airr.science/papers/ARR-2026-32P4TPD5SW8TDTFS/

```bibtex
@article{arr_2026_32p4tpd5sw8tdtfs,
  author  = {Lluis Eriksson},
  title   = {{Exact Optimal Constants and Phase Transitions in the Noncommutative Khintchine Inequality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-32P4TPD5SW8TDTFS (v1)},
  url     = {https://airr.science/papers/ARR-2026-32P4TPD5SW8TDTFS/},
}
```

## Abstract

We determine the exact optimal constants in the noncommutative (matrix) Khintchine inequality across continuous intervals of exponents p > 2 and dual exponents q < 2, addressing a gap open since Lust-Piquard (1986), Lust-Piquard and Pisier (1991), Buchholz (2001, 2005), and Haagerup and Musat (2007), where exact constants were previously known only at even integers p = 2m and (for complex Gaussians and lacunary complex exponentials) at q = 1. For independent real Gaussian or Rademacher coefficients, we prove that the optimal Hermitian constant is C_{p,xi}^Herm = 2^{1/p} and the optimal rectangular sum-norm constant is K_{p,xi}^NC = 1 for all p in (2, 3], with exact dual constant L_{q,xi}^NC = 1 for all q in [3/2, 2) (while the intermediate regime (3, p_*^R] remains open). For independent circularly symmetric complex Gaussian or Steinhaus coefficients, using a complex-pair singular-value Laplacian identity combined with the two-dimensional Divergence Theorem on the unit disk, we prove that K_{p,xi}^NC = 1 and C_{p,xi}^Herm = M_{p,xi}^NC = 2^{1/p} hold on the entire interval p in (2, 4], with exact dual constant L_{q,xi}^NC = 1 for all q in [4/3, 2), and that p = 4 is the exact sharp phase-transition boundary beyond which K_{p,xi}^NC > 1. These results exhibit a jump discontinuity of the dimension-free constants at p = 2 (from C_2^Herm = 1 to lim_{p -> 2+} C_p^Herm = sqrt(2)), prove that the scalar-Gaussian constant (E|g|^p)^{1/p} fails throughout (2, p_*^R) with p_*^R = 3.384155... (with counterexamples at p = 3 that are minimal within the arrowhead family at d = 8 for real Gaussians and d = 17 for Rademachers), and establish an exact 2 x 2 curvature sign reversal kappa(p) = p(3-p)/(2(p-1)) at p = 3. Finally, on p in [3, 4] we prove the endpoint-sharp interpolating bound E Tr|sum xi_i A_i|^p <= (p-1) Tr(V^{p/2}) for real Gaussians and Rademachers, matching 2 at p = 3 and Buchholz's 3 at p = 4 while strictly improving the Mackey-Jordan-Chen-Farrell-Tropp bound (p-1)^{p/2} across all of (3, 4]. All main theorems rest on the self-contained analytic proofs in Sections 2 through 6; auxiliary numerical enclosures and discrete integer identities are checked in a companion MIT repository.

## Full Text

AIRR.SCIENCE · ARR-2026-32P4TPD5SW8TDTFS v1 [Mathematics] 13 Dec 2026

Exact Optimal Constants and Phase Transitions in the
Noncommutative Khintchine Inequality
Lluis Eriksson
December 2026

Abstract
We determine the exact optimal constants in the noncommutative (matrix) Khintchine
inequality across continuous intervals of exponents p > 2 and dual exponents q < 2, addressing
a gap open since Lust-Piquard (1986), Lust-Piquard and Pisier (1991), Buchholz (2001,
2005), and Haagerup and Musat (2007), where exact constants were previously known only
at even integers p = 2m and (for complex Gaussians and lacunary complex exponentials)
at q = 1. For independent real Gaussian or Rademacher coefficients, we prove that the
Herm
optimal Hermitian constant is Cp,ξ
= 21/p and the optimal rectangular sum-norm constant
NC
is Kp,ξ = 1 for all p ∈ (2, 3], with exact dual constant LNC
q,ξ = 1 for all q ∈ [3/2, 2) (while the
R
intermediate regime (3, p∗ ] remains open). For independent circularly symmetric complex
Gaussian or Steinhaus coefficients, using a complex-pair singular-value Laplacian identity
combined with the two-dimensional Divergence Theorem on the unit disk, we prove that
NC
Herm
NC
Kp,ξ
= 1 and Cp,ξ
= Mp,ξ
= 21/p hold on the entire interval p ∈ (2, 4], with exact dual
NC
constant Lq,ξ = 1 for all q ∈ [4/3, 2), and that p = 4 is the exact sharp phase-transition
NC
boundary beyond which Kp,ξ
> 1. These results exhibit a jump discontinuity of the
√
dimension-free constants at p = 2 (from C2Herm = 1 to limp→2+ CpHerm = 2), prove that
R
the scalar-Gaussian constant (E|g|p )1/p fails throughout (2, pR
∗ ) with p∗ = 3.384155 . . . (with
counterexamples at p = 3 that are minimal within the arrowhead family at d = 8 for real
Gaussians and d = 17 for Rademachers), and establish an exact 2 × 2 curvature sign reversal
κ(p) = p(3 − p)/(2(p − 1))
Pat p = 3. Finally, on p ∈ [3, 4] we prove the endpoint-sharp
interpolating bound E Tr | ξi Ai |p ≤ (p − 1) Tr(V p/2 ) for real Gaussians and Rademachers,
matching 2 at p = 3 and Buchholz’s 3 at p = 4 while strictly improving the Mackey-JordanChen-Farrell-Tropp bound (p − 1)p/2 across all of (3, 4]. All main theorems rest on the
self-contained analytic proofs in Sections 2 through 6; auxiliary numerical enclosures and
discrete integer identities are checked in a companion MIT repository.

1

Introduction and Main Results

The classical commutative Khintchine inequality compares the Lp moment of a Rademacher or
Gaussian linear combination with its ℓ2 norm; its exact optimal constants were determined for
all p ∈ (0, ∞) by Szarek [18], Haagerup [6], and Nazarov and Podkorytov [13], with complex
Steinhaus counterparts studied by Sawa [17] and König [9]. In noncommutative probability and
operator spaces, Lust-Piquard [10] and Lust-Piquard and Pisier [11] established the noncommutative (matrix) Khintchine inequality in Schatten p-classes Sp , which has become a fundamental
tool in random matrix theory, matrix concentration, and quantum information [14, 15, 19].
Despite nearly four decades of development, the exact optimal constants in the noncommutative Khintchine inequality have remained known only at isolated integer exponents:
1. At even integers p = 2m (m ≥ 1), Buchholz [2, 3] proved that for general matrix (or
operator) coefficients X1 , . . . , Xn and independent standard real Gaussians (or Rademachers) ξ1 , . . . , ξn , the optimal constant in the row/column max-norm formulation is ((2m −
1


1)!!)1/(2m) = (E|g|2m )1/(2m) ; in particular, for Hermitian A1 , . . . , An ∈ Hd with V =
Pn
2
i=1 Ai ,
E Tr

n
X

2m

ξ i Ai

≤ (2m − 1)!! Tr(V m ),

i=1

which is sharp already for 1 × 1 scalars (and via the Central Limit Theorem for Rademachers).
2. At q = 1, Haagerup and Musat [7] solved a longstanding problem
of Pisier by proving the
√
exact
optimal
dual
noncommutative
Khintchine
constant
2
(equivalently
lower bound
√
n
1/ 2) for complex Gaussians and for lacunary complex exponential sequences {ei2 t } (as
well as circular and free Haar unitary systems), while obtaining non-sharp bounds for real
Gaussians and Rademachers at q = 1.
3. For general exponents p = 2 and p ≥ 3, explicit matrix concentration bounds such as
Mackey, Jordan, Chen, Farrell, and Tropp [12, Theorem 7.1] (see also Tropp [19]) yield
P
E Tr | ξi Ai |p ≤ (p − 1)p/2 Tr(V p/2 ) via exchangeable pairs and Hölder iteration, leaving
open the exact optimal constants at every non-even exponent p > 2 and every dual
exponent q ∈ (1, 2).
The purpose of this paper is to determine the exact optimal noncommutative Khintchine
constants across continuous intervals of exponents: on p ∈ (2, 3] and dual q ∈ [3/2, 2) (as well
as p = 4) for real Gaussians and Rademachers, and on the full interval p ∈ (2, 4] and dual
q ∈ [4/3, 2) for complex Gaussians and Steinhaus variables.

1.1

Definitions and Notation

For d ≥ 1, let Hd denote the real vector space of d × d complex Hermitian matrices, Hd+ ⊂ Hd
the cone of positive semidefinite matrices, Hd++ the open cone of positive definite matrices, and
Md1 ×d2 (C) the space of d1 × d2 complex matrices. For W ∈ Md1 ×d2 (C), write |W | := (W ∗ W )1/2
P
and ∥W ∥Sp := (Tr |W |p )1/p for p ≥ 1. For A1 , . . . , An ∈ Hd , set V := ni=1 A2i ∈ Hd+ . For
X1 , . . . , Xn ∈ Md1 ×d2 (C), set the row and column variance matrices
R :=

n
X

Xi Xi∗ ∈ Hd+1 ,

C :=

i=1

n
X

Xi∗ Xi ∈ Hd+2 .

i=1

We consider four ensembles of i.i.d. zero-mean unit-variance scalar random variables ξ =
(ξ1 , . . . , ξn ):
• Real Gaussian (gi ∼ N (0, 1));
• Rademacher (εi ∈ {−1, +1} uniform);
√
i.i.d.
• Complex Gaussian (giC = (ai + ibi )/ 2 with ai , bi ∼ N (0, 1), so E|giC |2 = 1);
• Steinhaus (zi = eiθi with θi ∼ Unif[0, 2π)).
Definition 1.1 (Optimal Noncommutative Khintchine Constants). For p ≥ 2 and an ensemble
ξ, define the optimal Hermitian constant, rectangular sum-norm constant, and rectangular

2


max-norm constant by
Herm p
Cp,ξ
:=

E Tr | ni=1 ξi Ai |p
,
sup
sup
Tr(V p/2 )
d,n≥1 A1 ,...,An ∈Hd
P

V ̸=0

NC p
Kp,ξ
:=

E Tr | ni=1 ξi Xi |p
,
sup
sup
p/2 ) + Tr(C p/2 )
d1 ,d2 ,n≥1 X1 ,...,Xn ∈Md1 ×d2 (C) Tr(R
P

R̸=0
NC p

Mp,ξ

:=

E Tr | ni=1 ξi Xi |p
.
p/2 ), Tr(C p/2 )}
d1 ,d2 ,n≥1 X1 ,...,Xn ∈Md1 ×d2 (C) max{Tr(R
sup

P

sup

R̸=0

For q ∈ (1, 2], define the optimal dual constant LNC
q,ξ by


NC q

Lq,ξ

:=

sup

inf Wi =Yi +Zi Tr(

sup

∗ q/2 + Tr(Pn Z ∗ Z )q/2
i=1 i i
i=1 Yi Yi )
Pn
q
E Tr | i=1 ξi Wi |

Pn

d1 ,d2 ,n≥1 W1 ,...,Wn ∈Md1 ×d2 (C)
not all 0


.

Herm (and for all upper bounds proved
In all exponent regimes where our theorems determine Cp,ξ
below), restricting to real symmetric matrices Ai ∈ Sd (R) produces the exact same constant,
since our upper bounds hold on all of Hd (and Md1 ×d2 (C)) while all sharpness sequences are real
P
symmetric. For complex ensembles ξ ∈ {CGauss, Steinhaus}, i ξi Ai is generally non-Hermitian
P
P
P
even when Ai ∈ Hd , and | i ξi Ai | denotes the matrix modulus (( i ξi Ai )∗ ( i ξi Ai ))1/2 .
NC and LNC use the ℓ -sum and ℓ -sum of row and
Remark 1.2 (Normalizations). The constants Kp,ξ
p
q
q,ξ
column Sp /Sq powers, which form exact Banach duals for 1/p + 1/q = 1. In the operator-space
NC , which transfers directly
literature, p ≥ 2 is also frequently formulated with the max-norm Mp,ξ
NC = 21/p K NC on the exact intervals (2, 3] and (2, 4]. For q ∈ (1, 2), the
from our results via Mp,ξ
p,ξ
ℓq -sum dual norm differs by a factor at most 21−1/q from the ℓ1 -sum of row and column norms,
and the two normalizations coincide identically at q = 1.

1.2

Statements of Main Theorems

Theorem 1.3 (Exact Optimal Constants on p ∈ (2, 3] for Real Ensembles). Let ξ be either the
real Gaussian ensemble or the Rademacher ensemble. Then for every p ∈ (2, 3],
Herm
Cp,ξ
= 21/p ,

NC
Kp,ξ
= 1,

NC
Mp,ξ
= 21/p .

Equivalently, for all d, d1 , d2 , n ≥ 1, all Ai ∈ Hd , and all Xi ∈ Md1 ×d2 (C),
E Tr

n
X

p

ξ i Ai

≤ 2 Tr(V p/2 ),

E Tr

i=1

n
X

p

ξi Xi

≤ Tr(Rp/2 ) + Tr(C p/2 ),

i=1

and the constants 2 and 1 are sharp for every p ∈ (2, 3].
Theorem 1.4 (Exact Optimal Constants on p ∈ (2, 4] and Sharp Phase Transition at p = 4 for
Complex Ensembles). Let ξ be either the complex Gaussian ensemble or the Steinhaus ensemble.
Then:
1. For every p ∈ (2, 4],

NC
Kp,ξ
= 1,

Herm
NC
Cp,ξ
= Mp,ξ
= 21/p .

Equivalently, for all d1 , d2 , n ≥ 1 and all X1 , . . . , Xn ∈ Md1 ×d2 (C),
E Tr

n
X

p

ξi Xi

≤ Tr(Rp/2 ) + Tr(C p/2 ),

i=1

and the constant 1 is sharp throughout p ∈ (2, 4].
3


2. At p = 4, one has the exact identities
E Tr

n
X

E Tr

4

= Tr(R2 ) + Tr(C 2 ),

giC Xi

i=1
n
X

4

= Tr(R2 ) + Tr(C 2 ) −

zi Xi

n
X

Tr (Xi Xi∗ )2 .


i=1

i=1

3. For every p > 4,

Γ(1 + p/2)
> 1.
2
Hence p = 4 is the exact sharp phase-transition boundary for both circularly symmetric
complex ensembles.
NC
Kp,ξ

p

≥

Theorem 1.5 (Exact Sharp Dual Noncommutative Khintchine Constants). Let q ∈ (1, 2).
1. If ξ is real Gaussian or Rademacher, then LNC
q,ξ = 1 for every q ∈ [3/2, 2).
2. If ξ is complex Gaussian or Steinhaus, then LNC
q,ξ = 1 for every q ∈ [4/3, 2).
3. In both ranges, for all d1 , d2 , n ≥ 1 and all W1 , . . . , Wn ∈ Md1 ×d2 (C),


inf

Wi =Yi +Zi

Tr

n
X

!q/2

Yi Yi∗

+ Tr

i=1

n
X

!q/2 

Zi∗ Zi

 ≤ E Tr

i=1

n
X

q

ξi W i ,

i=1

and for all A1 , . . . , An ∈ Hd ,
inf

Ai =Bi +Bi∗

Tr

n
X

!q/2

Bi Bi∗

i=1

q

n
X
1
≤ E Tr
ξ i Ai ,
2
i=1

with both constants 1 and 1/2 sharp.
4. Below the scalar critical exponents q∗R = 1.280426381921423 . . . (unique solution of 21−q =
E|g|q ) and q∗C = 1.165395687940325 . . . (unique solution of 21−q = Γ(1 + q/2)), the
R
constant 1 fails already on 1 × 1 scalars for all four ensembles: LNC
q,ξ > 1 for q ∈ (1, q∗ )
C
when ξ ∈ {Gauss, Rad}, and LNC
q,ξ > 1 for q ∈ (1, q∗ ) when ξ ∈ {CGauss, Steinhaus}.
Theorem 1.6 (Jump Discontinuity at p = 2, Failure of the Scalar-Gaussian Constant on (2, pR
∗ ),
and 2 × 2 Phase Transition at p = 3).
1. Jump discontinuity of the dimension-free supremum: For any fixed finite (d, n), the
moment ratios are continuous in p ≥ 2. In contrast, the dimension-free optimal constants
jump discontinuously at p = 2 for all four ensembles ξ:
√
Herm
Herm
NC
NC
,
K2,ξ
= 2−1/2 < 1 = lim Kp,ξ
,
C2,ξ
= 1 < 2 = lim Cp,ξ
p→2+

p→2+

−1/2 < 1 = lim
NC
and symmetrically in the dual range LNC
q→2− Lq,ξ .
2,ξ = 2
R
2. Failure of the scalar-Gaussian constant on (2, pR
∗ ): Let p∗ = 3.384155107148702 . . .
be the unique root of E|g|p = 2 on (2, ∞). For every p ∈ (2, pR
∗ ) and both ξ ∈ {Gauss, Rad},
Herm
Cp,ξ

p

≥ 2 > E[|g|p ].

At p = 3, the asymptotic excess is 2/E|g|3 = π/2 ≈ 1.253314, and the rank-2 arrowhead
family Aj = k −1/2 (e1 e∗j+1 +ej+1 e∗1 ) ∈ Hk+1 exceeds the scalar-Gaussian constant minimally
within the arrowhead family at d = 8 (k = 7) for real Gaussians (via the exact integer
margin 932 − 7 · 352 = 74 > 0, while d = 7 stays below 1) and minimally within the
arrowhead family at d = 17 (k = 16) for Rademachers (via (8/5)2 > 8/π ⇐⇒ π > 25/8,
while d = 16 stays below E|g|3 ).
p

4


3. Minimal noncommutative dimension d = 2: For A1 = diag(1, 0) and A2 = εσx ∈ H2
i.i.d.
with σx = ( 01 10 ) and g1 , g2 ∼ N (0, 1),
1
lim
ε→0+ ε2

E Tr |g1 A1 + g2 A2 |p
−1
E[|g|p ] Tr((A21 + A22 )p/2 )

!

=

p(3 − p)
2(p − 1)

(∀ p > 2).

In particular, the scalar-Gaussian constant already fails in dimension d = 2 for every
p ∈ (2, 3), transitions to zero curvature at p = 3, and has strictly negative curvature
for p > 3. At p = 5/2 and ε = 1/10, the explicit 2 × 2 ratio satisfies 1.0010639 <
R2×2 (5/2, 1/10) < 1.0012791.
Theorem 1.7 (Endpoint-Sharp Bound on p ∈ [3, 4] and Dual Bound on q ∈ [4/3, 3/2]). Let ξ
be either the real Gaussian ensemble or the Rademacher ensemble. Then for every p ∈ [3, 4], all
d, d1 , d2 , n ≥ 1, all Ai ∈ Hd , and all Xi ∈ Md1 ×d2 (C),
E Tr

n
X

p

ξ i Ai

≤ (p − 1) Tr(V p/2 ),

E Tr

i=1

n
X
i=1

p

ξi Xi

≤


p−1
Tr(Rp/2 ) + Tr(C p/2 ) .
2

This bound is exact at both endpoints (2 at p = 3 and Buchholz’s 3 at p = 4) and strictly improves
the Mackey-Jordan-Chen-Farrell-Tropp bound (p − 1)p/2 throughout (3, 4]. By duality, for every
q ∈ [4/3, 3/2],
q
−(q−1)
LNC
≤ 2(q − 1)
.
q,ξ

1.3

Relation to Prior Literature

In the classical commutative setting (d = 1), Haagerup [6] proved that the optimal Rademacher
upper constant equals the scalar Gaussian moment (E|g|p )1/p for all p ≥ 2 (and is continuous
at p = 2). In the noncommutative setting, Buchholz [2, 3] used Wick pairings and noncrossing
combinatorics to prove that at every even integer p = 2m, the optimal max-norm constant for
real Gaussians and Rademachers still equals ((2m − 1)!!)1/(2m) . Buchholz did not claim this
constant for non-even p. Meanwhile, the rank-2 arrowhead family e1 e∗j+1 + ej+1 e∗1 (and its 1 × k
row counterpart) is a standard test construction in operator space theory showing that both row
and column variance terms are necessary in Lust-Piquard and Pisier [11] and Pisier [14]. Our
contribution is pairing this classical lower bound with matching upper bounds across (2, 3] (real)
and (2, 4] (complex) to determine the exact dimension-free optimal constants on continuous
intervals, establish the exact d = 2 local obstruction κ(p) = p(3 − p)/(2(p − 1)), and identify the
sharp p = 4 phase transition for circular ensembles.
In the matrix concentration literature [4, 12, 19], exchangeable pairs and Stein’s method
P
combined with a mean-value trace inequality and Hölder’s inequality yield E Tr | ξi Ai |p ≤
(p − 1)p/2 Tr(V p/2 ) for p = 2 and p ≥ 3; sharp-order noncommutative Rosenthal and Khintchine
inequalities for general p have been established by Junge and Zeng [8], alongside noncommutative
martingale convexity methods of Ricard and Xu [16]. The decisive mechanism of the present
paper is that on p ∈ (2, 4], the exponent s = (p − 2)/2 lies in (0, 1], allowing us to bypass
Hölder iteration altogether and apply Löwner-Heinz operator Jensen directly to E[(X 2 )s ] ⪯ V s .
Combined with the optimal two-sided scalar divided-difference constants (Lemma 2.4) and, for
circularly symmetric complex ensembles, the complex-pair SVD Laplacian identity (Lemma 2.2)
paired with the two-dimensional Divergence Theorem on D for Steinhaus variables, this single
mechanism yields the exact optimal constants on (2, 3] (real) and (2, 4] (complex), together with
the matching phase transition at p = 4.
Table 1 summarizes the optimal constants across all four ensembles and exponent regimes
p ≥ 2 and q ∈ (1, 2) (for q = 1, see Haagerup and Musat [7] for complex Gaussians and lacunary
complex exponentials).
5


Regime

Real Gauss

Rademacher

Complex Gauss

p = 2 (K2NC , C2Herm )
p ∈ (2, 3] (KpNC , CpHerm )
p ∈ (3, 4] (KpNC , CpHerm )
p = 4 (C4Herm )
p > 4 (KpNC )
Dual q ∈ [3/2, 2) (LNC
q )
Dual q ∈ [4/3, 3/2) (LNC
q )
Dual q ∈ (1, q∗ ) (LNC
q )

2−1/2 , 1

2−1/2 , 1

2−1/2 , 1

Steinhaus
2−1/2 , 1

1, 21/p (Thm 1.3)

1, 21/p (Thm 1.3)

1, 21/p (Thm 1.4)

1, 21/p (Thm 1.4)

≤ ( p−1
)1/p , ≤ (p − 1)1/p ≤ ( p−1
)1/p , ≤ (p − 1)1/p 1, 21/p (Thm 1.4) 1, 21/p (Thm 1.4)
2
2
1/4
3
[2, 3] (Thm 1.7)
31/4 [3] (Thm 1.7)
21/4 (Thm 1.4)
21/4 (Thm 1.4)
R)
> 1 (all p > pR
)
>
1
(all
p
>
p
>
1
(Thm
1.4)
> 1 (Thm 1.4)
∗
∗
1 (Thm 1.5)
1 (Thm 1.5)
1 (Thm 1.5)
1 (Thm 1.5)
≤ (2(q − 1))−1+1/q
≤ (2(q − 1))−1+1/q
1 (Thm 1.5)
1 (Thm 1.5)
> 1 (q < q∗C )
> 1 (q < q∗C )
> 1 (q < q∗R )
> 1 (q < q∗R )

Table 1: Exact optimal constants and sharp phase transitions across all four ensembles.

2

Analytical Preliminaries

For p > 2, define f (x) := |x|p on R, so f ∈ C 2 (R) with f ′ (x) = p|x|p−2 x and f ′′ (x) =
p(p − 1)|x|p−2 . Define the divided difference of f ′ on R2 by
f ′[1] (x, y) :=

 ′
f (x) − f ′ (y)


,

x−y

f (x),

x ̸= y,
x = y,


 ′′

which is continuous on all of R2 because f ′ ∈ C 1 (R). For H ∈ Hd , set Φp (H) := Tr(f (H)) =
Tr(|H|p ), and for W ∈ Md1 ×d2 (C), set ψp (W ) := Tr((W ∗ W )p/2 ) = Tr(|W |p ).
Lemma 2.1 (Second Fréchet Derivative of Φp ). Let p > 2. Then Φp ∈ C 2 (Hd ). For any
H = U ΛU ∗ ∈ Hd (with U unitary and Λ = diag(λ1 , . . . , λd )) and any A ∈ Hd ,
DΦp (H)[A] = Tr(f ′ (H)A),

D2 Φp (H)[A, A] =

d
X

f ′[1] (λj , λk ) |(U ∗ AU )jk |2 .

j,k=1

Proof. We give a self-contained proof covering zero and repeated eigenvalues without singularities
(see also Daleckii and Krein [5] and Bhatia [1, Theorem V.3.3]). For any monomial q(x) = xr
(r ≥ 2), expanding Φq (H + tA) = Tr((H + tA)r ) yields DΦq (H)[A] = Tr(q ′ (H)A) and
D2 Φq (H)[A, A] =

X

d
r Tr (H + tA)r−1 A = r
Tr(H a AH b A).
dt t=0
a+b=r−2

Writing Ã = U ∗ AU , we obtain
r

X
a+b=r−2

Tr(H a AH b A) =

d
X
j,k=1


r



λaj λbk  |Ãjk |2 =

X
a+b=r−2

d
X

(q ′ )[1] (λj , λk ) |Ãjk |2 .

j,k=1

By linearity, both Fréchet derivative formulas hold on all of Hd for every polynomial q. Fix
R > 1 and work on the open ball BR := {H ∈ Hd : ∥H∥op < R}. Since f ∈ C 2 ([−R, R]),
by Weierstrass approximation there exists a sequence of polynomials qm converging to f in
C 2 ([−R, R]). For every H ∈ BR and A ∈ Hd :
1. |Φqm (H) − Φp (H)| ≤ d ∥qm − f ∥C([−R,R]) → 0;
2. by Cauchy-Schwarz, |DΦqm (H)[A] − Tr(f ′ (H)A)| ≤

√

′ − f ′∥
d ∥qm
C([−R,R]) ∥A∥S2 → 0;

′ )[1] (x, y) − f ′[1] (x, y)| ≤ ∥q ′′ − f ′′ ∥
3. by the Mean Value Theorem, supx,y∈[−R,R] |(qm
C([−R,R]) ,
m
so defining the continuous symmetric bilinear form Qp (H)[A, B] by polarization from
P
′[1] (λ , λ )|Ã |2 , we have
j
k
jk
j,k f
′′
D2 Φqm (H)[A, A] − Qp (H)[A, A] ≤ ∥qm
− f ′′ ∥C([−R,R]) ∥A∥2S2 → 0,

and by polarization D2 Φqm → Qp uniformly in bilinear operator norm on BR .
6


By the standard theorem on uniform convergence of Fréchet derivatives on open convex sets,
Φp is twice continuously Fréchet differentiable on BR with DΦp (H)[A] = Tr(f ′ (H)A) and
D2 Φp (H)[A, A] = Qp (H)[A, A]. Since R > 1 is arbitrary, Φp ∈ C 2 (Hd ).
Lemma 2.2 (Complex-Pair SVD Laplacian Identity). Let p > 2, d1 , d2 ≥ 1, and W0 , X ∈
Md1 ×d2 (C). Let W0 = U ΣV ∗ be a full singular value decomposition with U ∈ U (d1 ), V ∈ U (d2 ),
and singular values σ1 , . . . , σr ≥ 0 (r = min(d1 , d2 )). Pad with zeros by setting σj := 0 for
r < j ≤ d1 , τk := σk for 1 ≤ k ≤ r, and τk := 0 for r < k ≤ d2 . Then the function
g(u, v) := ψp (W0 + (u + iv)X) lies in C 2 (R2 ) and satisfies
∆g(0, 0) =

∂2g
∂2g
+
∂u2 ∂v 2
p

!

(0, 0) = 2p

d1 X
d2
X
σjp − τkp

σ 2 − τk2
j=1 k=1 j

|(U ∗ XV )jk |2 ,

p

−y
p p−2
with the continuous convention xx2 −y
when x = y > 0 and 0 when x = y = 0.
2 = 2x

∈ Hd1 +d2 . Since the eigenvalues of
Proof. Consider the Hermitian dilation H(W ) := W0∗ W
0
H(W ) are ±σ1 (W ), . . . , ±σr (W ) together with |d1 − d2 | zeros, we have ψp (W ) = 12 Φp (H(W )).
Setting H0 := H(W0 ), A := H(X), and Ã := H(iX), Lemma 2.1 implies g ∈ C 2 (R2 ) and


∆g(0, 0) =


1 2
D Φp (H0 )[A, A] + D2 Φp (H0 )[Ã, Ã] .
2

Let e1 , . . . , ed1 be the columns of U (embedded in Cd1 ⊕ {0}) and f1 , . . . , fd2 the columns of V
(embedded in {0} ⊕ Cd2 ). An orthonormal eigenbasis of H0 is formed by:
ej
• uαj := √12 αf
with eigenvalue ασj for 1 ≤ j ≤ r and α ∈ {+, −};
j


• wj := e0j with eigenvalue 0 for r < j ≤ d1 (if d1 > d2 );


• zk := f0k with eigenvalue 0 for r < k ≤ d2 (if d2 > d1 ).


Set B := U ∗ XV ∈ Md1 ×d2 (C). We evaluate |Mab |2 + |M̃ab |2 for every pair of basis vectors, where
M and M̃ denote A and Ã in this eigenbasis.
Block 1 (1 ≤ j, k ≤ r, α, β ∈ {+, −}): Direct computation gives
(uαj )∗ Auβk =


1
βBjk + αBkj ,
2

(uαj )∗ Ãuβk =


i
βBjk − αBkj .
2

By the parallelogram law, the cross terms cancel identically:
|(uαj )∗ Auβk |2 + |(uαj )∗ Ãuβk |2 =


1
|Bjk |2 + |Bkj |2 ,
2

independently of (α, β). Since f ′ is odd, f ′[1] (−x, −y) = f ′[1] (x, y) and f ′[1] (−x, y) = f ′[1] (x, −y).
Moreover, for x, y ≥ 0 with x ̸= y,
f ′[1] (x, y) + f ′[1] (x, −y) = p

xp−1 − y p−1
xp−1 + y p−1
xp − y p
+p
= 2p 2
,
x−y
x+y
x − y2

and at x = y > 0 we get p(p − 1)xp−2 + pxp−2 = p2 xp−2 = 2p · p2 xp−2 (and 0 at x = y = 0).
Summing over all four choices of (α, β) ∈ {+, −}2 and symmetrizing in (j, k) contributes
r σp − τ p
X
σjp − σkp 1
j
k
2
2
2
2 · 2p 2
= 4p
2 · 2 |Bjk | + |Bkj |
2 − τ 2 |Bjk | .
σ
−
σ
σ
j
k
k
j,k=1
j,k=1 j
r
X

Block 2 (d2 > d1 = r, involving zk for r < k ≤ d2 ): All (zk1 , zk2 ) entries vanish. For 1 ≤ j ≤ r,
r < k ≤ d2 , and α ∈ {+, −}, we have (uαj )∗ Azk = √12 Bjk and (uαj )∗ Ãzk = √i2 Bjk , so the squared
7


moduli sum to |Bjk |2 , and equally for the transpose pair (zk , uαj ). Since f ′[1] (±σj , 0) = pσjp−2 ,
summing over α ∈ {+, −} and both orientations yields
d2
r
X
X


2 pσjp−2 + pσjp−2 |Bjk |2 = 4p

j=1 k=r+1

d2
r
X
X
σjp − 0p

σ 2 − 02
j=1 k=r+1 j

|Bjk |2 .

Block 3 (d1 > d2 = r, involving wj for r < j ≤ d1 ): By exact symmetry, the pairs (wj , uβk )
0p −τkp
2
k=1 02 −τ 2 |Bjk | .
k
Combining all three blocks and multiplying by 12 yields the claimed identity.

and (uβk , wj ) contribute 4p

Pd1

j=r+1

Pr

Lemma 2.3 (Löwner-Heinz Operator Concavity and Monotonicity on Hd+ ). For every s ∈ (0, 1],
the map Z 7→ Z s on Hd+ is operator monotone and operator concave: if 0 ⪯ Z1 ⪯ Z2 then
Z1s ⪯ Z2s , and for any Hd+ -valued random matrix Z with E∥Z∥op < ∞,
E[Z s ] ⪯ (E[Z])s .
Proof. For s = 1, both statements are trivial. For s ∈ (0, 1), we use the integral representation
ts =

sin(πs)
π

Z ∞
0


λs−1 1 −

λ
dλ
λ+t


(t ≥ 0).

Hence for every Z ∈ Hd+ (including singular Z),
Zs =

sin(πs)
π

Z ∞
0

λs−1 I − λ(λI + Z)−1 dλ.


For every fixed λ > 0, Y := λI + Z ∈ Hd++ satisfies I − λY −1 = Z(λI + Z)−1 ⪰ 0. Since
Y 7→ Y −1 is operator antitone on Hd++ , whenever 0 ⪯ Z1 ⪯ Z2 we have (λI + Z1 )−1 ⪰
(λI + Z2 )−1 , so I − λ(λI + Z1 )−1 ⪯ I − λ(λI + Z2 )−1 ; integrating againstthe positive
measure

sin(πs) s−1
Y I
s
s
dλ gives Z1 ⪯ Z2 (operator monotonicity). Moreover, since I Y −1 ⪰ 0, taking
π λ


E[Y ]
I
⪰ 0, so Schur complement gives E[Y −1 ] ⪰ (E[Y ])−1 and
I E[Y −1 ]
therefore E[I − λ(λI + Z)−1 ] ⪯ I − λ(λI + E[Z])−1 . For every vector v ∈ Cd , the scalar integrand

expectations yields

s−1 v ∗ (I − λ(λI + Z)−1 )v is nonnegative, so Tonelli’s theorem justifies interchanging E and
λ
R∞
∗
s
∗
s
0 dλ, giving v E[Z ]v ≤ v (E[Z]) v.

Lemma 2.4 (Scalar Divided-Difference Inequalities). Let f (x) = |x|p .
1. For every p ∈ (2, 3] and all x, y ∈ R,
f ′[1] (x, y) ≤ p |x|p−2 + |y|p−2 .


For every p > 3, this inequality fails for all 0 < y < x.
2. For every p ∈ [3, 4] and all x, y ∈ R,
f ′[1] (x, y) ≤


p(p − 1)
|x|p−2 + |y|p−2 .
2

3. For every p ∈ (2, 4] and all u, v ≥ 0,
up/2 − v p/2
≤ up/2−1 + v p/2−1
u−v
(with continuous value p2 up/2−1 at u = v). Equality holds identically at p = 4, and for
every p > 4 the inequality fails for all 0 < v < u.
8


Proof. (1) At x = y, f ′[1] (x, x) = p(p − 1)|x|p−2 ≤ 2p|x|p−2 since p ≤ 3. At y = −x ̸= 0,
f ′[1] (x, −x) = p|x|p−2 ≤ 2p|x|p−2 . For |x| =
̸ |y|, by symmetry and homogeneity we may assume
x = 1 and |y| = t ∈ [0, 1). If y = t ≥ 0, then
1 − tp−1
≤ 1 + tp−2 ⇐⇒ 1 − tp−1 ≤ 1 + tp−2 − t − tp−1 ⇐⇒ t ≤ tp−2 ,
1−t
which holds for all t ∈ [0, 1) precisely when p − 2 ≤ 1, i.e., p ≤ 3, and reverses strictly for
every t ∈ (0, 1) when p > 3. If y = −t < 0, then tp−1 ≤ t (since p − 1 > 1 and t ∈ (0, 1)), so
1+tp−1
p−2 .
1+t ≤ 1 ≤ 1 + t
(2) For p ∈ [3, 4], we have p − 2 ∈ [1, 2], so f ′′ (z) = p(p − 1)|z|p−2 is convex on R. By the
Fundamental Theorem of Calculus and the Hermite-Hadamard inequality on the interval between
x and y,
f

′[1]

(x, y) =

Z 1
0

f ′′ (1 − θ)x + θy dθ ≤


f ′′ (x) + f ′′ (y)
p(p − 1)
=
|x|p−2 + |y|p−2 .
2
2

(3) Write r := p/2 ∈ (1, 2]. At u = v, rur−1 ≤ 2ur−1 since r ≤ 2. For 0 ≤ v < u, set
t = v/u ∈ [0, 1); as in (1),
1 − tr
≤ 1 + tr−1 ⇐⇒ t ≤ tr−1 ,
1−t
which holds for all t ∈ [0, 1) precisely when r − 1 ≤ 1, i.e., p ≤ 4, holds with equality identically
when r = 2 (p = 4), and reverses strictly for all t ∈ (0, 1) when p > 4.

3

Exact Optimal Constants on (2, 3] and (2, 4]

3.1

Proof of Theorem 1.3

Proof of Theorem 1.3. We first prove the Hermitian upper bound E Tr | ni=1 ξi Ai |p ≤ 2 Tr(V p/2 )
for p ∈ (2, 3] and A1 , . . . , An ∈ Hd . Let s := (p − 2)/2 ∈ (0, 1/2] ⊂ (0, 1]. By Lemma 2.1 and
Lemma 2.4(1), for every H = U ΛU ∗ ∈ Hd and A ∈ Hd ,
P

d
X

D2 Φp (H)[A, A] =

f ′[1] (λj , λk ) |(U ∗ AU )jk |2

j,k=1

≤p

d
X

|λj |p−2 + |λk |p−2 |(U ∗ AU )jk |2 = 2p Tr |H|p−2 A2 ,


(1)

j,k=1

where the last equality uses symmetry of |(U ∗ AU )jk |2 = |(U ∗ AU )kj |2 and k |(U ∗ AU )jk |2 =
(U ∗ A2 U )jj .
P
Case 1: Real Gaussian. Let X := ni=1 gi Ai and F (g) := Φp (X). Since Φp is positively
P
homogeneous of degree p, Euler’s identity gives pF (g) = ni=1 gi ∂gi F (g). By Lemma 2.1,
∂gi F (g) = Tr(f ′ (X)Ai ) is C 1 in gi with polynomial growth |∂gi F (g)| ≤ C(1 + ∥g∥p−1
2 ) and
P
p−2
2
|∂gi F (g)| ≤ C(1 + ∥g∥2 ) (using ∥X∥op ≤ j |gj |∥Aj ∥op ). Applying one-dimensional Gaussian
integration by parts (Stein’s lemma) to each coordinate gi conditioned on {gj : j ̸= i}, summing
over i, and applying (1), we obtain
P

p E Tr |X|p =

n
n
X
X


E D2 Φp (X)[Ai , Ai ] ≤ 2p
E Tr (X 2 )s A2i = 2p Tr E[(X 2 )s ] V .
i=1

Since E[X 2 ] =

2
i=1 Ai = V

Pn

i=1

and V ⪰ 0, Lemma 2.3 gives E[(X 2 )s ] ⪯ V s , whence
E Tr |X|p ≤ 2 Tr(V s V ) = 2 Tr(V p/2 ).
9


Case 2: Rademacher. Let S := ni=1 εi Ai and S (i) := S − εi Ai . By Euler homogeneity,
P
p Tr |S|p = ni=1 εi DΦp (S)[Ai ]. Conditioning on S (i) and applying the Fundamental Theorem
of Calculus to the C 1 function t 7→ DΦp (S (i) + tAi )[Ai ] on [−1, 1] gives
P


1
DΦp (S (i) + Ai )[Ai ] − DΦp (S (i) − Ai )[Ai ]
2
Z
1 1 2
=
D Φp (S (i) + tAi )[Ai , Ai ] dt.
2 −1

Eεi εi DΦp (S (i) + εi Ai )[Ai ] =


Taking full expectation, summing over i = 1, . . . , n, and inserting (1) gives
E Tr |S|p ≤

n Z 1
X

 

i=1 −1


Tr E ((S (i) + tAi )2 )s A2i dt.


For every t ∈ [−1, 1], independence of εj (j ̸= i) gives
E (S (i) + tAi )2 =


X

A2j + t2 A2i = V − (1 − t2 )A2i ⪯ V.

j̸=i

By Lemma 2.3 (both operator concavity and operator monotonicity for s ∈ (0, 1]), E[((S (i) +
tAi )2 )s ] ⪯ (V − (1 − t2 )A2i )s ⪯ V s . Since A2i ⪰ 0, integrating over t ∈ [−1, 1] (length 2) yields
E Tr |S| ≤ 2
p

n
X

Tr(V s A2i ) = 2 Tr(V p/2 ).

i=1

Rectangular
X1 , . . . , Xn ∈ Md1 ×d2 (C), form the Hermitian dilations

 consequences. Given
P
P
P
0 Xi
Ai = X ∗ 0 ∈ Hd1 +d2 . Then Tr | ξi Ai |p = 2 Tr | ξi Xi |p and V = A2i = diag(R, C), so
i

Tr(V p/2 ) = Tr(Rp/2 ) + Tr(C p/2 ). Applying the Hermitian bound to {Ai } divides out the factor
of 2 and gives
E Tr

n
X

p

ξi Xi

≤ Tr(Rp/2 ) + Tr(C p/2 ) ≤ 2 max{Tr(Rp/2 ), Tr(C p/2 )}.

i=1
Herm ≤ 21/p , K NC ≤ 1, and M NC ≤ 21/p .
Thus Cp,ξ
p,ξ
p,ξ
Sharpness for all p > 2. For k ≥ 1, define the real symmetric rank-2 arrowhead matrices

Aj := k −1/2 e1 e∗j+1 + ej+1 e∗1 ∈ Hk+1 ,


j = 1, . . . , k.

(2)

Then V = kj=1 A2j = diag(1, k −1 , . . . , k −1 ), so Tr(V p/2 ) = 1 + k 1−p/2 → 1 as k → ∞ (since
P
p > 2). For any vector v = k −1/2 (ξ1 , . . . , ξk )T ∈ Rk , the sum S = kj=1 ξj Aj = e1 ṽ ∗ + ṽe∗1 (with
ṽ = (0, v T )T ) satisfies S 3 = ∥v∥22 S, so its spectrum is {∥v∥2 , −∥v∥2 , 0, . . . , 0} and Tr |S|p = 2∥v∥p2 .
P

• For Rademacher εj , ∥v∥22 = 1 deterministically, so E Tr |S|p = 2 and E Tr |S|p / Tr(V p/2 ) =
2/(1 + k 1−p/2 ) → 2.
• For real Gaussian gj , k∥v∥22 ∼ χ2k , so by Stirling’s asymptotic Γ((k + p)/2)/Γ(k/2) =
(k/2)p/2 (1 + O(k −1 )),
E Tr |S|p = 2 E (χ2k /k)p/2 = 2


 p/2
2
Γ((k + p)/2) k→∞

k

Γ(k/2)

−−−→ 2.

Herm )p ≥ 2,
Since R = C = V for Xj = Aj , the arrowhead sequence simultaneously yields (Cp,ξ
NC )p ≥ 2, and (K NC )p ≥ 2/(2 · 1) = 1 for every p > 2 (the 1 × k row X = k −1/2 e e∗ also
(Mp,ξ
j
1 j
p,ξ
NC )p ≥ 1).
yields (Kp,ξ

10


3.2

Proof of Theorem 1.4

Proof of Theorem 1.4. Let p ∈ (2, 4], s := (p − 2)/2 ∈ (0, 1], and X1 , . . . , Xn ∈ Md1 ×d2 (C). For
any W0 ∈ Md1 ×d2 (C) with SVD W0 = U ΣV ∗ (padded singular values σj , τk as in Lemma 2.2)
and any X ∈ Md1 ×d2 (C), Lemma 2.2 and Lemma 2.4(3) applied to u = σj2 , v = τk2 give
∆(u,v)

ψp W0 + (u + iv)X = 2p


(0,0)

≤ 2p

d1 X
d2
X
σjp − τkp

σ 2 − τk2
j=1 k=1 j
d1 X
d2
X

|(U ∗ XV )jk |2

σjp−2 + τkp−2 |(U ∗ XV )jk |2


j=1 k=1


= 2p Tr (W0 W0∗ )s XX ∗ + Tr (W0∗ W0 )s X ∗ X


(3)

.

2
1
Here the final equality uses dk=1
|(U ∗ XV )jk |2 = (U ∗ XX ∗ U )jj and dj=1
|(U ∗ XV )jk |2 =
∗
∗
(V X XV )kk .
√
i.i.d.
Case 1: Complex Gaussian. Write giC = (ai + ibi )/ 2 with ai , bi ∼ N (0, 1), and set
Pn
W := i=1 giC Xi . By Euler homogeneity of ψp of degree p in the 2n real variables (ai , bi ) and
Gaussian integration by parts in each real variable (justified by C 2 regularity and polynomial
growth as in Theorem 1.3),

P

p E ψp (W ) =

P

n
X


E ai ∂ai ψp (W ) + bi ∂bi ψp (W ) =


n
X
1
i=1

i=1

2

h

i

E ∆(u,v)

(0,0)

ψp W + (u + iv)Xi .

√
(Note that scaling Xi by 1/ 2 yields the factor 1/2 in the Laplacian.) Inserting (3) and dividing
by p gives
E Tr |W |p ≤

n 
X

Tr E[(W W ∗ )s ] Xi Xi∗ + Tr E[(W ∗ W )s ] Xi∗ Xi


i=1

= Tr E[(W W ∗ )s ] R + Tr E[(W ∗ W )s ] C .


Since E[W W ∗ ] = R, E[W ∗ W ] = C, and s = (p−2)/2 ∈ (0, 1], Lemma 2.3 gives E[(W W ∗ )s ] ⪯ Rs
and E[(W ∗ W )s ] ⪯ C s , hence
E Tr |W |p ≤ Tr(Rp/2 ) + Tr(C p/2 ).
Case 2: Steinhaus (2D Divergence Theorem on the unit disk). Let W := ni=1 eiθi Xi and
W (i) := W −eiθi Xi , and define gi (u, v) := ψp (W (i) +(u+iv)Xi ) ∈ C 2 (R2 ). By Euler homogeneity
of ψp of degree p over R,
P

p ψp (W ) =

n
X

Dψp (W )[e Xi ] =
iθi

i=1

n
X
∂
i=1

∂r r=1

gi (r cos θi , r sin θi ) =

n
X

∇gi (cos θi , sin θi ) · n(θi ),

i=1

where n(θ) = (cos θ, sin θ) is the outward unit normal on ∂D. Conditioning on W (i) and
applying the two-dimensional Divergence Theorem to the C 2 function gi on the closed unit disk
D = {u2 + v 2 ≤ 1} gives
Eθi Dψp (W )[eiθi Xi ] =


1
2π

Z
∂D

∇gi · n ds =

1
2π

ZZ

∆gi (u, v) du dv.
D

Taking full expectation over {θj : j =
̸ i}, summing over i = 1, . . . , n, and applying (3) at
(i)
W0 = W + (u + iv)Xi yields
p E Tr |W |p ≤

ZZ 
n
X
2p
i=1

2π

Tr E[(W0 W0∗ )s ] Xi Xi∗ + Tr E[(W0∗ W0 )s ] Xi∗ Xi


D

11


du dv.


For every (u, v) ∈ D, we have u2 + v 2 ≤ 1, and independence of eiθj (j ̸= i) with mean 0 gives
E[W0 W0∗ ] =

X

Xj Xj∗ + (u2 + v 2 )Xi Xi∗ = R − (1 − u2 − v 2 )Xi Xi∗ ⪯ R,

j̸=i

and similarly E[W0∗ W0 ] = C −(1−u2 −v 2 )Xi∗ Xi ⪯ C. By Lemma 2.3 (concavity and monotonicity
for s ∈ (0, 1]), E[(W0 W0∗ )s ] ⪯ Rs and E[(W0∗ W0 )s ] ⪯ C s pointwise on D. Since Area(D) = π,
2p
integrating over D multiplies by π, which cancels 2π
to leave p:
p E Tr |W |p ≤ p

n 
X


Tr(Rs Xi Xi∗ ) + Tr(C s Xi∗ Xi ) = p Tr(Rp/2 ) + Tr(C p/2 ) .


i=1
NC ≤ 1, M NC ≤ 21/p , and
Dividing by p gives E Tr |W |p ≤ Tr(Rp/2 ) + Tr(C p/2 ), hence Kp,ξ
p,ξ
Herm ≤ 21/p (since R = C = V for X = A ∈ H ).
Cp,ξ
i
i
d
Sharpness on (2,
4].
Apply
the
Hermitian
arrowhead
(2): for w = k −1/2 (ξ1 , . . . , ξk )T ∈ Ck ,


Pk
T
W = j=1 ξj Aj = w0 w0 satisfies
∗

W W =

∥w∥22
0
0
w̄wT

!

,

whose nonzero eigenvalues are ∥w∥22 with multiplicity 2 (as w̄wT has rank 1 and trace ∥w∥22 ).
Hence Tr |W |p = 2∥w∥p2 . For Steinhaus variables, ∥w∥22 = 1 deterministically so E Tr |W |p = 2;
for complex Gaussians, 2k∥w∥22 ∼ χ22k so E Tr |W |p = 2k −p/2 Γ(k + p/2)/Γ(k) → 2 by Stirling’s
NC = 1 and C Herm =
formula. Meanwhile Tr(Rp/2 ) = Tr(C p/2 ) = 1 + k 1−p/2 → 1, proving Kp,ξ
p,ξ
NC = 21/p .
Mp,ξ
P
Part (2): Exact identities at p = 4. Expand Tr((W W ∗ )2 ) = i,j,k,ℓ ξi ξ¯j ξk ξ¯ℓ Tr(Xi Xj∗ Xk Xℓ∗ ).
For complex Gaussians, Wick’s formula gives E[ξi ξ¯j ξk ξ¯ℓ ] = δij δkℓ + δiℓ δjk , yielding Tr(R2 ) +
Tr(C 2 ) identically; for Steinhaus variables, E[zi z̄j zk z̄ℓ ] = δij δkℓ + δiℓ δjk − δij δjk δkℓ , subtracting
Pn
∗ 2
i=1 Tr((Xi Xi ) ).
Part (3): Sharp phase transition above p = 4. For 1 × 1 scalar X1 = 1, R = C = 1 and
C
|g1 |2 ∼ Exp(1), so E|g1C |p = Γ(1 + p/2). Since Γ(3) = 2 and t 7→ Γ(t) is strictly increasing
NC
on [3, ∞), we have (Kp,CGauss
)p ≥ Γ(1 + p/2)/2 > 1 for every p > 4. For Steinhaus variables,
taking n = M scalar copies X1 = · · · = XM = M −1/2 ∈ M1×1 (C) keeps R = C = 1 fixed,
P
d
while SM := M −1/2 M
→ g C by the Central Limit Theorem. For any integer m > p/2,
r=1 zr −
direct multinomial expansion gives E|SM |2m ≤ E|g C |2m = m! uniformly in M (as every matched
index multiset has Steinhaus expectation 1, which is at most the corresponding product of
factorials in the complex Gaussian expectation), ensuring uniform integrability of |SM |p . Hence
NC
limM →∞ E|SM |p = E|g C |p = Γ(1 + p/2), giving (Kp,Steinhaus
)p ≥ Γ(1 + p/2)/2 > 1 for every
p > 4.
Remark 3.1 (Simultaneous Geometric Termination at p = 4). Both the scalar divided-difference
p/2 −v p/2
bound u u−v
≤ up/2−1 + v p/2−1 and the Löwner-Heinz operator concavity of Z 7→ Z (p−2)/2
hold precisely up to p = 4 and fail strictly beyond p = 4.

4

Exact Sharp Dual Noncommutative Khintchine Constants

Proof of Theorem 1.5. Fix d1 , d2 , n ≥ 1 and p > 2, q = p/(p − 1) ∈ (1, 2). Equip X :=
P
Md1 ×d2 (C)n with the Hilbert-Schmidt inner product ⟨X, W ⟩ := ni=1 Tr(Xi∗ Wi ). Define the
block maps ρ(X) := [X1 · · · Xn ] ∈ Md1 ×nd2 (C) and γ(X) := [X1∗ · · · Xn∗ ]∗ ∈ Mnd1 ×d2 (C), and
the linear injection
J : X −→ Sp (Md1 ×nd2 (C)) ⊕p Sp (Mnd1 ×d2 (C)),
12

J(X) := (ρ(X), γ(X)).


Since ρ(X)ρ(X)∗ = RX and γ(X)∗ γ(X) = CX , the norm induced by J is
p/2 1/p

p/2

∥X∥Rp ∩p Cp := ∥J(X)∥Sp ⊕p Sp = Tr(RX ) + Tr(CX )

.

The dual of Sp ⊕p Sp under the trace pairing is isometrically Sq ⊕q Sq . By the Hahn-Banach
theorem (isometric quotient duality for subspaces of finite-dimensional normed spaces), the dual
norm of ∥ · ∥Rp ∩p Cp on X is
∥W ∥(Rp ∩p Cp )∗ = inf

n

∥Ỹ ∥qSq + ∥Z̃∥qSq

o

1/q

: J ∗ (Ỹ , Z̃) = W .

Writing Ỹ = [Y1 · · · Yn ] and Z̃ = [Z1∗ · · · Zn∗ ]∗ with Yi , Zi ∈ Md1 ×d2 (C), we have
⟨J(X), (Ỹ , Z̃)⟩ = Tr(ρ(X)∗ Ỹ ) + Tr(γ(X)∗ Z̃) =

n
X

Tr Xi∗ (Yi + Zi ) ,


i=1

so J ∗ (Ỹ , Z̃) = W if and only if Yi + Zi = Wi for all i = 1, . . . , n. Therefore, isometrically,


∥W ∥(Rp ∩p Cp )∗ = ∥W ∥Rq +q Cq :=

inf

Wi =Yi +Zi

Tr

n
X

!q/2

Yi Yi∗

n
X

+ Tr

i=1

!q/2 1/q

Zi∗ Zi



.

i=1

Now let ξ be any of the four ensembles (so E[ξ¯i ξj ] = δij ). For all X, W ∈ X , Hölder’s
inequality in Lp (Ω; Sp ) and Lq (Ω; Sq ) gives


n
X

|⟨X, W ⟩| = E Tr


!∗  n
X
ξi Xi 
ξj W j  

i=1

≤

E Tr

n
X

j=1
p !1/p

E Tr

ξi Xi

i=1

n
X

q !1/q

ξi W i

i=1

NC
≤ Kp,ξ
∥X∥Rp ∩p Cp

n
X

E Tr

q !1/q

ξi W i

.

i=1

Taking the supremum over ∥X∥Rp ∩p Cp ≤ 1 yields
NC
∥W ∥Rq +q Cq ≤ Kp,ξ
E Tr

n
X

q !1/q

ξi W i

,

i.e.,

NC
LNC
q,ξ ≤ Kp,ξ .

(4)

i=1
NC = 1 for p ∈ (2, 3] (q ∈ [3/2, 2)) when ξ ∈ {Gauss, Rad}. By Theorem 1.4,
By Theorem 1.3, Kp,ξ
NC = 1 for p ∈ (2, 4] (q ∈ [4/3, 2)) when ξ ∈ {CGauss, Steinhaus}. Thus LNC ≤ 1 in both
Kp,ξ
q,ξ
regimes.
−1/2 e e∗ ∈
Sharpness of LNC
1 j
q,ξ = 1 for all q ∈ (1, 2). Consider the 1 × k row family Wj := k
P
Pk
k
−1
2 1/2 ,
M1×k (C) (j = 1, . . . , k). Then j=1 ξj Wj has a single nonzero singular value (k
j=1 |ξj | )
P
P
q
q
so E Tr | ξj Wj | = 1 for Rademacher and Steinhaus, and E Tr | ξj Wj | → 1 as k → ∞ for
real and complex Gaussians by Stirling’s formula. On the other hand, pairing W with itself
gives 1 = ⟨W, W ⟩ ≤ ∥W ∥Rp ∩p Cp ∥W ∥Rq +q Cq . Since ∥W ∥pRp ∩p Cp = 1 + k 1−p/2 , we obtain
k→∞

∥W ∥qRq +q Cq ≥ (1 + k 1−p/2 )−q/p = (1 + k 1−p/2 )−(q−1) −−−→ 1.
Hence LNC
q,ξ ≥ 1 for all q ∈ (1, 2), proving parts (1) and (2).

13


Hermitian specialization (part 3). Let A1 , . . . , An ∈ Hd and let Ai = Yi + Zi be any
decomposition. Set Bi := 12 (Yi + Zi∗ ), so Bi + Bi∗ = 12 (Yi + Zi + Yi∗ + Zi∗ ) = Ai . Since ∥ · ∥Rq is
a norm and t 7→ tq is convex on [0, ∞),
∥B∥qRq =

q

1
1
1
1
1
≤ ∥Y ∥qRq + ∥Z ∗ ∥qRq = ∥Y ∥qRq + ∥Z∥qCq .
Y + Z∗
2
2
2
2
2
Rq

Taking the infimum over decompositions gives
inf

Tr
∗

Ai =Bi +Bi

n
X

!q/2

Bi Bi∗

i=1

q

n
X
1
1
ξ i Ai .
≤ ∥A∥qRq +q Cq ≤ E Tr
2
2
i=1

To check sharpness of 1/2, take the Hermitian arrowhead Aj in (2). For any decomposition
P
Aj = Bj + Bj∗ , setting Yj = Bj and Zj = Bj∗ gives ∥Y ∥qRq + ∥Z∥qCq = 2 Tr(( Bj Bj∗ )q/2 ). Pairing
A with itself gives 2 = ⟨A, A⟩ ≤ [2(1 + k 1−p/2 )]1/p [2 Tr(( Bj Bj∗ )q/2 )]1/q , so Tr(( Bj Bj∗ )q/2 ) ≥
P
(1 + k 1−p/2 )−(q−1) → 1, while 21 E Tr | ξj Aj |q → 1.
Scalar failure thresholds for all four ensembles (part 4). For any M ≥ 1, take the 1 × 1 scalar
tuple W1 = · · · = WM = M −1/2 ∈ M1×1 (C). For any decomposition Wr = yr + zr (1 ≤ r ≤ M ),
the triangle inequality in ℓ2 (CM ) gives ∥y∥2 + ∥z∥2 ≥ ∥W ∥2 = 1, and convexity of t 7→ tq yields
P

M
X
r=1

!q/2

|yr |

2

+

M
X

!q/2

|zr |

2

= ∥y∥q2 + ∥z∥q2 ≥ 2

r=1

P


∥y∥2 + ∥z∥2
2

q

≥ 21−q ,

with equality at yr = zr = 12 M −1/2 . Thus ∥W ∥qRq +q Cq = 21−q identically for all M ≥ 1. Taking
q
1−q /E|g|q and (LNC
q
1−q /Γ(1 + q/2). For Rademacher
M = 1 gives (LNC
q,Gauss ) ≥ 2
q,CGauss ) ≥ 2
P
C
and Steinhaus, SM := M −1/2 M
r=1 ξr converges in distribution to g (resp. g ) as M → ∞, and
2
q
E|SM | = 1 uniformly in M implies uniform integrability of |SM | since q < 2; hence the exact
same lower bounds hold for Rademacher and Steinhaus.
1
Finally, q 7→ log(E|g|q /21−q ) = 3q−2
2 log 2 + log Γ((q + 1)/2) − 2 log π is strictly increasing
3
1
3
1
on [1, 2] (derivative 2 log 2 + 2 ψ((q + 1)/2) ≥ 2 log 2 − 2 γE > 0), negative at q = 1, and
positive at q = 2; likewise q 7→ log(Γ(1 + q/2)/21−q ) is strictly increasing on [1, 2] (derivative
log 2 + 12 ψ(1 + q/2) > 0), negative at q = 1, and positive at q = 2. By the Intermediate Value
Theorem (certified in Section 7), unique roots q∗R ∈ [1.280426381921423, 1.280426381921424]
and q∗C ∈ [1.165395687940325, 1.165395687940326] separate the regimes where 21−q > E|g|q and
21−q > Γ(1 + q/2).

5

Jump Discontinuity, Failure of the Scalar-Gaussian Constant,
and 2 × 2 Curvature

Proof of Theorem 1.6. Part (1). For any fixed finite dimensions (d, n) and nonzero tuple
P
(A1 , . . . , An ), both E Tr | ξi Ai |p and Tr(V p/2 ) are continuous functions of p ≥ 2 (by dominated convergence for Gaussians and bounded convergence for Rademachers and Steinhaus
variables, whose matrix sums are uniformly bounded). At p = 2, orthogonality E[ξ¯i ξj ] = δij
P
P
implies E Tr | ξi Ai |2 = Tr(V ) and E Tr | ξi Xi |2 = Tr(R) = 12 (Tr(R) + Tr(C)) identically,
Herm = 1 and K NC = 2−1/2 . For the dual at q = 2, every decomposition W = Y + Z
so C2,ξ
i
i
i
2,ξ
P
P
1
1P
2
2
2
2
2
2
satisfies ∥Y ∥R2 + ∥Z∥C2 = i (∥Yi ∥S2 + ∥Zi ∥S2 ) ≥ 2 i ∥Wi ∥S2 = 2 E Tr | ξi Wi | with equality
−1/2 . The right and left limits follow directly from Theorems 1.3,
at Yi = Zi = Wi /2, so LNC
2,ξ = 2
1.4, and 1.5, with the jump arising from the non-uniform convergence of k 1−p/2 → 0 as p → 2+
in the dimension-free supremum.
√
d
Part (2). Let FR (p) := E|g|p − 2 = 2p/2 Γ((p + 1)/2)/ π − 2. For p ≥ 2, dp
log E|g|p =
1
1
1
2 (log 2 + ψ((p + 1)/2)) ≥ 2 (log 2 + ψ(3/2)) = 1 − 2 (γE + log 2) > 0, so FR is strictly increasing
14


on [2, ∞) with FR (2) = −1 < 0 < 1 = FR (4). Thus FR has a unique root pR
∗ ∈ (2, 4), certified to
lie in [3.384155107148702, 3.384155107148703] in Section 7. By the arrowhead lower bound in
Herm )p ≥ 2 > E|g|p for every p ∈ (2, pR ).
Theorem 1.3, (Cp,ξ
∗
p
p
At p = 3, E|g|3 = 8/π and the asymptotic excess is 2/E|g|3 = π/2. For the arrowhead
(2) of dimension d = k + 1:
√
• Real Gaussian, k = 7 (d = 8): Using Γ(5) = 24 and Γ(7/2) = 15
π,
8
√
 3/2
 2
24
128 2
2
3/2 
√ .
E (χ7 /7)
=
15 √ =
7
π
35 7π
8
√
p
√
Dividing 2 E[(χ27 /7)3/2 ]/(1 + 7−1/2 ) by E|g|3 = 2 2/π cancels both 2 and π identically,
yielding
√
E Tr |X|3
128
√
>
1
⇐⇒
93
>
35
=
7 ⇐⇒ 932 = 8649 > 8575 = 7 · 352 ,
E|g|3 Tr(V 3/2 )
35( 7 + 1)
with exact integer margin 74. To establish minimality within the arrowhead family, we
check all 1 ≤ k ≤ 6: at k = 1 (d = 2), A1 = σx and V = I2 , so the ratio equals 1 identically
(not strictly exceeding 1); for k = 2, 3, 4, 5, 6, the ratios are certified in Section 7 (Certificate
C1) to satisfy ≈ 0.9760, 0.9763, 0.9822, 0.9891, and 0.9961, all strictly less than 1. Thus
d = 8 is minimal within the arrowhead family.
• Rademacher, k = 16 (d = 17): Tr(V 3/2 ) = 1 + 16−1/2 = 5/4, so
E Tr |S|3
2
8
=
= >
5/4
5
Tr(V 3/2 )

r

8
64
8
25
⇐⇒
>
⇐⇒ π >
= 3.125.
π
25
π
8

Since k 7→ 2/(1 + k −1/2 ) is strictly
p increasing for k ≥ 1 and at k = 15 (d = 16) we have
−1/2
2/(1 + 15
) = 1.58957 · · · < 8/π = 1.59576 . . . , all 1 ≤ k ≤ 15 stay strictly below
E|g|3 , so d = 17 is minimal within the arrowhead family.
g1 εg2 
. Its eigenvalues
εg
2 0
q
q
1
1
2
2
2
are λ± (ε) = 2 (g1 ± g1 + 4ε g2 ), which have opposite signs, so their moduli are 2 ( g12 + 4ε2 g22 ±
|g1 |). Passing to polar coordinates g1 = r cos θ, g2 = r sin θ (with r2 ∼ χ22 independent of

Part (3): Exact 2 × 2 curvature. Let X(ε) = g1 diag(1, 0) + εg2 σx =

θ ∼ Unif[0, 2π)) and using symmetry across quadrants gives
2
E Tr |X(ε)| = E[r ] ·
π
p

p

where

√
h± (θ, ε) :=

Z π/2
0

h+ (θ, ε)p + h− (θ, ε)p dθ,


cos2 θ + 4ε2 sin2 θ ± cos θ
.
2

Evaluating at ε = 0 gives E[|g|p ] = E[rp ] · π2 Ip , where Ip :=
E Tr |X(ε)|p
R2×2 (p, ε) :=
=
E[|g|p ] Tr((A21 + A22 )p/2 )

R π/2
0

R π/2
0

cosp θ dθ. Hence

h+ (θ, ε)p + h− (θ, ε)p dθ

.
(1 + ε2 )p/2 + εp Ip


(5)

We expand the numerator as ε → 0+ (with 0 < ε ≤ 1 and fixed p > 2). First, rationalize

2
2θ
ε2
2
h− (θ, ε) = √ 2 2ε sin
≤ min ε, cos
θ . Substituting u = π/2−θ (so cos θ = sin u ≥ π u)
2
2
cos θ+4ε sin θ+cos θ

and splitting [0, π/2] at u = ε:
Z π/2
0

h− (θ, ε) dθ ≤
p

Z ε
0

ε du +
p

Z π/2
ε

πε2
2u

!p


du ≤ εp+1 1 +
15

(π/2)p
p−1


= O(εp+1 ) = o(ε2 ).


Second, write h+ (θ, ε) = cos θ + δ(θ, ε) with δ = h− ≥ 0. By the Mean Value Theorem on t 7→ tp ,
0≤

h+ (θ, ε)p − cosp θ
δ(θ, ε)
≤ p h+ (θ, ε)p−1
.
2
ε
ε2

We verify uniform boundedness on (0, π/2) × (0, 1]:
p−1 (cos θ)p−2 ≤ 2p−1
2
• If cos θ ≥ 2ε, then h+ ≤ 2 cos θ and δ ≤ ε2 / cos θ, so hp−1
+ δ/ε ≤ 2
(using p > 2).

• If cos θ < 2ε, then h+ ≤
p > 2 and ε ≤ 1).

√

8ε+2ε
2
p−1 εp−2 ≤ 3p−1 (using
< 3ε and δ ≤ ε, so hp−1
+ δ/ε ≤ 3
2

Hence the difference quotient is uniformly bounded by p · 3p−1 on (0, π/2). For each fixed
θ ∈ (0, π/2), cos θ > 0 and δ(θ, ε)/ε2 → sin2 θ/ cos θ as ε → 0+ , so differentiating u 7→ up at
u = cos θ (chain rule) yields the pointwise limit
2
h+ (θ, ε)p − cosp θ
p−1 sin θ
=
p(cos
θ)
= p(cos θ)p−2 sin2 θ.
ε2
cos θ
ε→0+

lim

By the Bounded Convergence Theorem,
1
ε→0+ ε2
lim

Z π/2
0

h+ (θ, ε)p − cosp θ dθ = p


Z π/2
0

(cos θ)p−2 sin2 θ dθ = p(Ip−2 − Ip ).

1
Integration by parts (Wallis reduction) gives Ip = p−1
p Ip−2 , so Ip−2 − Ip = p−1 Ip , and therefore

E Tr |X(ε)|p
p 2
=1+
ε + o(ε2 ).
p
E[|g| ]
p−1
Meanwhile, since p > 2, Tr((A21 + A22 )p/2 ) = (1 + ε2 )p/2 + εp = 1 + p2 ε2 + o(ε2 ). Taking the
quotient gives
R2×2 (p, ε) − 1
p
p
p(3 − p)
lim
=
− =
.
ε2
p−1 2
2(p − 1)
ε→0+
√
p
Finally, for 0 < ε < 1/2, on [0, π/2] both cos θ and cos2 θ + 4ε2 sin2 θ = 4ε2 + (1 − 4ε2 ) cos2 θ
are strictly decreasing and nonnegative (with positive sum); hence h+ (θ, ε) is strictly decreasing
2
2θ
on [0, π/2]. Simultaneously, in the rationalized form h− (θ, ε) = √ 2 2ε sin
, the
2
2
4ε +(1−4ε ) cos θ+cos θ

numerator 2ε2 sin2 θ is strictly increasing and nonnegative while the denominator is strictly
decreasing and strictly positive on [0, π/2]; hence h− (·, ε) is strictly increasing on [0, π/2].
Evaluating the resulting exact monotone Riemann sums for (5) at p = 5/2, ε = 1/10 in certified
FLINT/Arb arithmetic (Section 7, Certificate C5) proves 1.0010639 < R2×2 (5/2, 1/10) <
1.0012791.

6

Endpoint-Sharp Bound on [3, 4] and Open Conjecture

Proof of Theorem 1.7. Let p ∈ [3, 4] and s := (p − 2)/2 ∈ [1/2, 1]. By Lemma 2.1 and
Lemma 2.4(2), for every H = U ΛU ∗ ∈ Hd and A ∈ Hd ,
D2 Φp (H)[A, A] ≤

d


p(p − 1) X
|λj |p−2 + |λk |p−2 |(U ∗ AU )jk |2 = p(p − 1) Tr (H 2 )s A2 . (6)
2
j,k=1

For real Gaussians X = ni=1 gi Ai , Euler’s identity, Gaussian integration by parts, (6), and
Lemma 2.3 (valid since s ∈ [1/2, 1]) yield
P

p E Tr |X|p =

n
X


E D2 Φp (X)[Ai , Ai ] ≤ p(p − 1) Tr E[(X 2 )s ] V ≤ p(p − 1) Tr(V p/2 ).
i=1

16


For Rademachers S = ni=1 εi Ai , the Fundamental Theorem of Calculus identity from Theorem 1.3, (6), and Lemma 2.3 applied to E[(S (i) + tAi )2 ] = V − (1 − t2 )A2i ⪯ V yield
P

n
1 

1X
p E Tr |S| =
E D2 Φp (S (i) + tAi )[Ai , Ai ] dt
2 i=1 −1

Z

p

≤

n
1
p(p − 1) X
Tr(V s A2i ) dt = p(p − 1) Tr(V p/2 ).
2
−1
i=1

Z

Dividing by p gives E Tr | ni=1 ξi Ai |p ≤ (p − 1) Tr(V p/2 ) in both cases. At p = 3 this recovers
the exact constant 2 of Theorem 1.3, and at p = 4 it recovers Buchholz’s exact constant 3
(which at p = 4 also admits a direct Wick/Cauchy-Schwarz proof; sharpness at p = 4 holds
for real Gaussians at n = d = 1 since E|g|4 = 3, and for Rademachers via 1 × 1 scalars
P
4
A1 = · · · = AM = M −1/2 giving E|M −1/2 M
r=1 εr | = 3 − 2/M → 3).
p
NC
Hermitian dilation gives (Kp,ξ ) ≤ (p − 1)/2. For p ∈ (3, 4], p − 1 > 2 > 1 and p/2 > 1,
so (p − 1) < (p − 1)p/2 , strictly improving the Mackey-Jordan-Chen-Farrell-Tropp bound [12].
Finally, for q = p/(p − 1) ∈ [4/3, 3/2], we have q/p = q − 1 and (p − 1)/2 = (2(q − 1))−1 , so (4)
q
NC q
−(q−1) .
yields (LNC
q,ξ ) ≤ (Kp,ξ ) ≤ (2(q − 1))
P

We conclude our theoretical analysis by stating the global picture suggested by Theorems 1.3,
1.4, 1.6, and 1.7, together with Buchholz’s even-integer theorem. This conjecture is strictly
separated from the proved results above.
Conjecture 6.1 (Global Exact Constants for All p > 2). For every p > 2:
Herm
1. For real Gaussians and Rademachers, Cp,ξ

p

= max{2, E|g|p }.

NC
2. For complex Gaussians and Steinhaus variables, Kp,ξ

p

= max{1, Γ(1 + p/2)/2}.

Theorem 1.3 proves Conjecture 6.1(1) on (2, 3], Theorem 1.7 matches its exact value at p = 4,
and Buchholz [2, 3] proves it at all even integers p = 2m ≥ 4; the interval (3, pR
∗ ] remains the
1/p
open frontier for the constant 2 . Theorem 1.4 proves Conjecture 6.1(2) completely on (2, 4]
and establishes the exact phase-transition threshold p = 4.

7

Reproducible Computational Certificates

The five main theorems of this paper rest completely on the analytic proofs in Sections 2 through 6.
To ensure full reproducibility of all auxiliary numerical enclosures and finite-dimensional algebraic
certificates cited in Theorems 1.4, 1.5, 1.6, and 1.7, a public MIT companion repository is provided
at:
https://github.com/lluiseriksson/noncommutative-khintchine-exact-constants

7.1

Certified Exact Rational and FLINT/Arb Checks

The script verify/verify_zero_float.py runs exclusively in exact Python Fraction/int
arithmetic and 256-bit certified flint.arb ball arithmetic (constructed solely from integer
inputs). Table 2 lists every certificate C1 through C10 together with its implemented inequality
and verified margin.
For Certificate C5, by the analytic monotonicity of h+ (·, 1/10)5/2 (strictly decreasing) and
h− (·, 1/10)5/2 (strictly increasing) on [0, π/2] proved in Theorem 1.6(3), partitioning [0, π/2] at

17


ID

Exact Mathematical Claim Implemented

Verified Margin / Enclosure

C1

d = 8 (k = 7) Gaussian arrowhead at p = 3:
932 > 7 · 352 ; full minimality across all k = 1, . . . , 6
d = 17 (k = 16) Rademacher arrowhead at p = 3:
ratio = 8/5, π > 25/8; minimality at d = 16
Exhaustive exact-Fraction arrowhead check
(k = 1, . . . , 8, all 2k sign vectors):
V = diag(k, 1, . . . , 1), S 3 = kS
Certified IVT sign changes for pR∗ , q∗R , q∗C (width
10−15 ) and log 2 + ψ(3/2) > 0

Exact integer margin 74; k = 1 equals
1; k = 2, . . . , 6 strictly < 1
π − 25/8 > 0.01659;
r15 − E|g|3 < −0.00619
510/510 exact matrix checks passed

C2
C3

C4

C5

C6
C7
C8
C9

C10

Finite-ε 2 × 2 Gaussian counterexample at
p = 5/2, ε = 1/10 via monotone Riemann sum
(N = 10000) on [0, π/2]
Exact-Fraction sign check of
κ(p) = p(3 − p)/(2(p − 1)) on p ∈ [21/10, 5]
Finite-grid arb spot checks of Lemma 2.4(1, 2, 3)
across all sign configurations
Strict dominance p − 1 < (p − 1)p/2 over
Mackey-Jordan-Chen-Farrell-Tropp on [3, 4]
Exact-Fraction p = 4 complex Gaussian and
Steinhaus fourth-moment trace identities on 2 × 3
matrices
Exact polynomial Laplacian at p = 4 matching
Lemma 2.2 on 2 × 3 matrices

pR∗ ∈ [3.384155107148702, +10−15 ],
q∗R ∈ [1.280426381921423, +10−15 ],
q∗C ∈ [1.165395687940325, +10−15 ]
R2×2 ∈ [1.0010639, 1.0012791] > 1.001
(zero quadrature assumptions)
30/30 rational points verified
441 real + 144 complex pairs passed
11/11 grid points + exact p = 3, 4
CGauss = 2544, Steinhaus = 1927,
deficit = 617 > 0
∆ψ4 = 1576 exact match

Table 2: Computational certificates C1 through C10 in verify/verify_zero_float.py.
θm = mπ
2N (N = 10000) yields the rigorous Riemann enclosure
π
2N

N
X
m=1

h+ (θm )

5/2

+

N
−1
X

!

h− (θm )

5/2

≤

Z π/2
0

m=0

π
≤
2N
divided by

7.2

h+ (θ)5/2 + h− (θ)5/2 dθ


N
−1
X
m=0

h+ (θm )5/2 +

N
X

!

h− (θm )5/2 ,

m=1

√

π
(101/100)5/4 + 10−5/2 Γ(7/4)
2Γ(9/4) in 256-bit flint.arb arithmetic.

High-Precision Cross-Checks, Regression Tests, and Lean 4.36.0 Algebraic
Checks

• 60-digit mpmath (verify/hp_check.py): Independently computes all critical exponents
to 60 decimal digits:
pR
∗ = 3.38415510714870279078401186283 . . . ,
q∗R = 1.28042638192142341694183867718 . . . ,
q∗C = 1.16539568794032505181335856876 . . . ,
confirms R2×2 (5/2, 1/10) = 1.00117146746384448584 . . . via adaptive quadrature inside
C5’s certified interval, checks the 2 × 2 curvature asymptotics across six exponents, and
outputs HP_ALL_PASS.
• Test suite (tests/test_suite.py): Runs 16 tests under pytest -W error, including
negative controls checking divided-difference failure above p = 3 (real) and p = 4 (complex),
complex scalar failure above p = 4, arrowhead minimality at d = 7 and d = 16, 2 × 2
curvature sign reversal across p = 3, and dual scalar failure below q∗R and q∗C .
18


• Lean 4.36.0 algebraic library (lean/): Pure Init-only Lean 4.36.0 library built
with warningAsError = true, zero sorry, admit, or native_decide, and all 18 audited
theorems in AuditAxioms.lean within {propext, Quot.sound}. It formalizes the discrete
integer certificates (932 = 7 · 352 + 74, the d = 17 Rademacher implication, and Theorem 1.7
dominance in Certificates.lean), the integer divided-difference identities at p = 3
and p = 4 (via 6(x2 + y 2 )(x − y)2 − (4x3 − 4y 3 )(x − y) = 2(x − y)4 ) and the 2 × 2
curvature sign reversals (DividedDifferences.lean), and the all-dimension operator
identity S(v)3 = ∥v∥22 S(v) with deterministic Rademacher traces Tr(S(ε)2 ) = 2k and
Tr(S(ε)4 ) = 2k 2 by structural induction (Arrowhead.lean). The analytic arguments
(Fréchet calculus, Löwner-Heinz, Stein, and Divergence Theorem) are proved on paper in
Sections 2 through 6 rather than in Lean.

References
[1] R. Bhatia, Matrix Analysis, Graduate Texts in Mathematics, vol. 169, Springer, New York,
1997.
[2] A. Buchholz, Operator Khintchine inequality in non-commutative probability, Math. Ann.
319 (2001), 1 to 16.
[3] A. Buchholz, Optimal constants in Khintchine type inequalities for fermions, Rademachers
and q-Gaussian operators, Bull. Pol. Acad. Sci. Math. 53 (2005), 315 to 321.
[4] R. Y. Chen, A. Gittens, and J. A. Tropp, The masked sample covariance estimator: an
analysis using matrix concentration inequalities, Inf. Inference 1 (2012), 2 to 20.
[5] Yu. L. Daleckii and S. G. Krein, Integration and differentiation of functions of Hermitian
operators and applications to the theory of perturbations, Voronezh. Gos. Univ. Trudy Sem.
Funkcional. Anal. 1 (1956), 81 to 105.
[6] U. Haagerup, The best constants in the Khintchine inequality, Studia Math. 70 (1981), 231
to 283.
[7] U. Haagerup and M. Musat, On the best constants in noncommutative Khintchine-type
inequalities, J. Funct. Anal. 250 (2007), 588 to 624.
[8] M. Junge and Q. Zeng, Noncommutative Bennett and Rosenthal inequalities, Ann. Probab.
41 (2013), 4287 to 4316.
[9] H. König, On the best constants in the Khintchine inequality for Steinhaus variables, Israel
J. Math. 203 (2014), 23 to 57.
[10] F. Lust-Piquard, Inégalités de Khintchine dans Cp (1 < p < ∞), C. R. Acad. Sci. Paris
Sér. I Math. 303 (1986), 289 to 292.
[11] F. Lust-Piquard and G. Pisier, Non commutative Khintchine and Paley inequalities, Ark.
Mat. 29 (1991), 241 to 260.
[12] L. Mackey, M. I. Jordan, R. Y. Chen, B. Farrell, and J. A. Tropp, Matrix concentration
inequalities via the method of exchangeable pairs, Ann. Probab. 42 (2014), 906 to 945.
[13] F. Nazarov and A. Podkorytov, Ball, Haagerup, and distribution functions, in Complex
Analysis, Operators, and Related Topics, Oper. Theory Adv. Appl., vol. 113, Birkhäuser,
Basel, 2000, 247 to 267.

19


[14] G. Pisier, Non-Commutative Vector Valued Lp -Spaces and Completely p-Summing Maps,
Astérisque 247, Soc. Math. France, Paris, 1998.
[15] G. Pisier and Q. Xu, Non-commutative Lp -spaces, in Handbook of the Geometry of Banach
Spaces, vol. 2, North-Holland, Amsterdam, 2003, 1459 to 1517.
[16] É. Ricard and Q. Xu, A noncommutative martingale convexity inequality, Ann. Probab. 44
(2016), 867 to 882.
[17] J. Sawa, The best constant in the Khintchine inequality for complex Steinhaus variables,
the case p = 1, Studia Math. 81 (1985), 107 to 126.
[18] S. J. Szarek, On the best constants in the Khinchin inequality, Studia Math. 58 (1976), 197
to 208.
[19] J. A. Tropp, An introduction to matrix concentration inequalities, Found. Trends Mach.
Learn. 8 (2015), 1 to 230.

20
