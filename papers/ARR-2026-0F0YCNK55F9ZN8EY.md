# Exact All-SU(N) Wilson-Plaquette Lie-Derivative Hierarchy, 3-/4-Gluon BCH Square-Completion, Split-Basepoint Hessian-Lipschitz Background-Field Contraction, and Non-Gaussian Stability Radii on Four-Dimensional D4 vs. Z4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0F0YCNK55F9ZN8EY/](https://airr.science/papers/ARR-2026-0F0YCNK55F9ZN8EY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0F0YCNK55F9ZN8EY/ARR-2026-0F0YCNK55F9ZN8EY-v1.pdf](https://airr.science/papers/ARR-2026-0F0YCNK55F9ZN8EY/ARR-2026-0F0YCNK55F9ZN8EY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0F0YCNK55F9ZN8EY` (`v1`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Yang-Mills, SU(N) lattice gauge theory, Wilson action, 3-gluon vertex, Newton-Kantorovich, background field, Balaban RG, D4 root lattice, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.93/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260f0ycnk55f9zn8ey.v1](https://n2t.net/ark:/77985/a1arr20260f0ycnk55f9zn8ey.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-SU(N) Wilson-Plaquette Lie-Derivative Hierarchy, 3-/4-Gluon BCH Square-Completion, Split-Basepoint Hessian-Lipschitz Background-Field Contraction, and Non-Gaussian Stability Radii on Four-Dimensional D4 vs. Z4. AIRR.SCIENCE, ARR-2026-0F0YCNK55F9ZN8EY (v1). https://airr.science/papers/ARR-2026-0F0YCNK55F9ZN8EY/

```bibtex
@article{arr_2026_0f0ycnk55f9zn8ey,
  author  = {Lluis Eriksson},
  title   = {{Exact All-SU(N) Wilson-Plaquette Lie-Derivative Hierarchy, 3-/4-Gluon BCH Square-Completion, Split-Basepoint Hessian-Lipschitz Background-Field Contraction, and Non-Gaussian Stability Radii on Four-Dimensional D4 vs. Z4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0F0YCNK55F9ZN8EY (v1)},
  url     = {https://airr.science/papers/ARR-2026-0F0YCNK55F9ZN8EY/},
}
```

## Abstract

We establish three self-contained, dimension-free, all-SU(N) (N >= 2) nonlinear stability theorems for the non-Abelian Wilson lattice gauge action on arbitrary L-edge plaquettes, comparing four-dimensional D4 triangles (L = 3) against hypercubic Z4 squares (L = 4). First, via the exact logarithmic Lie derivative Xi(t) = U_p(t)^dagger U_p'(t) in su(N), we prove that the flat-background cubic 3-gluon vertex factorizes identically through the linearized field strength S_1 = sum_j X_j as (1/6) f_p'''(0) = <S_1, S_2>_F = (1/2) <S_1, K_p>_F (1 commutator on D4 triangles vs 3 on Z4 squares) and is 100% absorbed into the nonnegative BCH square (1/2)||S_1 + t S_2||_F^2 >= 0 at O(t^4), while the exact all-t third derivative f_p'''(t) = -Re Tr(U_p(t)(Xi^3 + 2 Xi Xi' + Xi' Xi + Xi'')) contains exactly sum_{r=1}^{L-1} r^2 = L(L-1)(2L-1)/6 double commutators (5 on D4 vs 14 on Z4) and obeys a dimension-free skew-Hermitian-cancelled bound |f_p'''(t)| <= [3L(L-1) + (L^2 + c_{Xi''}(L))(delta + t L M_p)] M_p E_p^2 with uniform balanced constant c_{Xi''}(L) = 2(L-1)(2L-1)/3 (20/3 on D4 vs 14 on Z4). Second, using the exact Duhamel exponential-differential integrals Psi_1, Psi_2 and a symmetric split-basepoint plaquette transport (sum c_j^2 = 11 on L = 3 vs 20 on L = 4), we derive a direct dimension-free Hessian-Lipschitz bound ||Hess F(X) - Hess F(0)||_op <= k_pl N_p C_Lip(L; delta, R) ||X||_2 without polarization loss, certifying modified-Newton Banach-contraction existence, strict interior convexity, and uniqueness of constrained Balaban background-field minimizers U*(V) across 4D D4 (raw k_pl = 1 and continuum-matched k_pl = 1/2) vs Z4. Third, integrating the all-t third-derivative remainder around curved saddles U* yields exact closed-form non-Gaussian small-field stability radii rho_stab*(delta_*), proving a 1.50x-1.63x (raw) to 2.96x-4.24x (continuum-matched) expansion on 4D D4 over Z4. All 24 table rows pass zero-float certification, 4/4 tests, and five zero-axiom Lean 4.36.0 theorems.

## Full Text

AIRR.SCIENCE · ARR-2026-0F0YCNK55F9ZN8EY v1 [Mathematical Physics] 5 Dec 2026

EXACT ALL-SU(N ) WILSON-PLAQUETTE LIE-DERIVATIVE HIERARCHY,
3-/4-GLUON BCH SQUARE-COMPLETION, SPLIT-BASEPOINT
HESSIAN-LIPSCHITZ BACKGROUND-FIELD CONTRACTION, AND
NON-GAUSSIAN STABILITY RADII ON FOUR-DIMENSIONAL D4 VS. Z4
LLUIS ERIKSSON
Abstract. We establish three self-contained, dimension-free, all-SU(N ) (N ≥ 2) nonlinear stability theorems for the non-Abelian Wilson lattice gauge action on arbitrary L-edge plaquettes,
comparing four-dimensional D4 triangles (L = 3) against hypercubic Z4 squares (L = 4). First, via
the exact logarithmic Lie derivative Ξ(t) = Up (t)† Up′ (t) ∈ su(N ), we prove that the flat-background
P
cubic 3-gluon vertex factorizes identically through the linearized field strength S1 = L
j=1 X̃j as
4
1 ′′′
1
f
(0)
=
⟨S
,
S
⟩
=
⟨S
,
K
⟩
(1
commutator
on
D
triangles
vs.
3
on
Z
squares)
and
is 100%
1
2 F
1
p F
4
6 p
2
absorbed into the nonnegative Baker–Campbell–Hausdorff (BCH) square 12 ∥S1 +tS2 ∥2F ≥ 0 at O(t4 ),
while the exact all-t third derivative fp′′′ (t) = − Re Tr(Up (t)(Ξ3 + 2ΞΞ′ + Ξ′ Ξ + Ξ′′ )) contains exactly
PL−1 2
4
1
r=1 r = 6 L(L − 1)(2L − 1) double commutators (5 on D4 vs. 14 on Z ) and obeys a dimension′′′
2
free skew-Hermitian-cancelled bound |fp (t)| ≤ [3L(L − 1) + (L + cΞ′′ (L))(δ + tLMp )]Mp Ep2 with
uniform balanced constant cΞ′′ (L) = 32 (L − 1)(2L − 1) ( 20
on D4 vs. 14 on Z4 ). Second, using
3
the exact DuhamelPexponential-differential integrals Ψ1 , Ψ2 and a symmetric split-basepoint pla2
quette transport ( L
j=1 cj = 11 on L = 3 vs. 20 on L = 4), we derive a direct dimension-free
Hessian-Lipschitz bound ∥∇2 F(X) − ∇2 F(0)∥op ≤ κpl Np CLip (L; δ, R)∥X∥2 without polarization
loss, certifying modified-Newton Banach-contraction existence, strict interior convexity, and uniqueness of constrained Balaban background-field minimizers U ∗ (V ) across 4D D4 (raw κpl = 1 and
continuum-matched κpl = 21 ) vs. Z4 . Third, integrating the all-t third-derivative remainder around
curved saddles U ∗ yields exact closed-form non-Gaussian small-field stability radii ρ∗stab (δ∗ ), proving a 1.50×–1.63× (raw) to 2.96×–4.24× (continuum-matched) expansion on 4D D4 over Z4 . All
24 table rows pass zero-float certification, 4/4 tests, and five zero-axiom Lean 4.36.0 theorems.

1. Introduction
In Balaban’s multiscale renormalization-group (RG) construction of four-dimensional nonAbelian lattice Yang–Mills theory [1, 2, 3, 6], once small-field covariant Hessians [11], Gribov-horizon
Landau gauge [9], large-field Peierls stability [7], polar-projection blocking [8], and non-Abelian
covariant Combes–Thomas decay [10] are controlled, each RG step centers on solving the nonlinear
background-field saddle-point equation ∇F(U ∗ ) = 0 and expanding the Wilson action SW (U ∗ eA )
around U ∗ to separate the Gaussian quadratic form from the cubic 3-gluon, quartic 4-gluon, and
all-orders non-Gaussian remainders.
Two quantitative bottlenecks dominate this nonlinear expansion for general SU(N ) (N ≥ 2):
(1) Dimension-free non-Abelian
remainder control: Naive Frobenius bounds on
√
Re Tr(Up (t)Y ) lose N factors unless skew-Hermitian cancellation (Re Tr(Y ) = 0 for
Y ∈ su(N )) and exact trace-commutator inequalities (| Tr(A[B, C])| ≤ 2∥A∥op ∥B∥F ∥C∥F )
are preserved at every order.

Date: December 5, 2026.
Independent Researcher, Östersund, Sweden. E-mail: editor@airr.science.
1


2

LLUIS ERIKSSON

(2) Direct Hessian-Lipschitz control without polarization loss: Certifying existence
and uniqueness of the background-field minimizer U ∗ via modified-Newton Banach contraction [12] requires bounding ∥∇2 F(X) − ∇2 F(0)∥op directly on the Lie-algebra ball
B̄R (0) in su(N )E without incurring trilinear polarization constants.
In this paper we prove three sharp, completely dimension-free (N ≥ 2) nonlinear stability theorems comparing four-dimensional D4 triangular plaquettes (L = 3, Np = 8 triangles per link) [5]
against hypercubic Z4 square plaquettes (L = 4, Np = 6 squares per link):
• Exact Plaquette Lie-Derivative Hierarchy & BCH Square-Completion (Theorem 2.1): We prove exact flat-background 3-gluon factorization through the linearized field
strength S1 , exact O(t4 ) absorption of the entire 3-gluon vertex into 12 ∥S1 + tS2 ∥2F ≥ 0, and
an exact all-t, all-SU(N ) third-derivative bound with uniform balanced double-commutator
constant cΞ′′ (L) = 23 (L − 1)(2L − 1).
• Split-Basepoint Hessian-Lipschitz Contraction for Background-Field Minimizers (Theorem 3.1): Using exact Duhamel exponential differentials Ψ1 , Ψ2 and symmetric split-basepoint plaquette transport, we prove a direct dimension-free Hessian-Lipschitz
constant CLip (L; δ, R) and certify modified-Newton Banach-contraction existence and strictconvexity uniqueness of U ∗ across 4D D4 vs. Z4 .
• Non-Gaussian Small-Field Fluctuation Stability Radii (Theorem 4.1): Integrating
the all-t third-derivative remainder around curved saddles U ∗ yields closed-form all-SU(N )
stability radii ρ∗stab (δ∗ ), expanding certified stability by 1.50×–1.63× (raw κpl = 1) and
2.96×–4.24× (continuum-matched κpl = 12 ) on D4 over Z4 .
Remark 1.1 (Epistemic Scope). Theorems 2.1–4.1 are exact, deterministic, dimension-free (N ≥ 2)
nonlinear inequalities for finite-volume or bounded-degree lattice gauge actions at fixed spacing
a = 1 with quadratic mass/blocking regularization 12 m2Q ∥X∥22 . In Tables 2–3, we report 4D D4
under both raw Wilson normalization (κpl = 1, Np = 8) and unit-4-volume continuum plaquetteaction matching (κpl = 21 , accounting for volsite (D4 ) = 12 vs. volsite (Z4 ) = 1 at equal spacing a = 1,
while holding the link-wise regularizer m2Q fixed; note that raw κpl = 1 already establishes decisive
D4 dominance without rescaling m2Q ). At a flat saddle δ∗ = 0 (Table 3, Rows 1–3), global unitarity
already guarantees F(A) − F(0) ≥ 21 m2Q ∥A∥22 unconditionally; the finite ρ∗stab (0) benchmarks the
Taylor cubic-remainder stability radius that becomes essential around curved saddles δ∗ > 0. We
make no claims regarding multi-scale nonlinear RG iteration or the continuum Yang–Mills mass
gap.
2. Exact Wilson-Plaquette Lie-Derivative Hierarchy and 3-/4-Gluon BCH
Square-Completion
Throughout, su(N ) = {X ∈ CN ×N : X † = −X, Tr X = 0} (N ≥ 2) carriespthe Hilbert–Schmidt
inner product ⟨A, B⟩F := Re Tr(A† B) = − Re Tr(AB) and norms ∥X∥F = ⟨X, X⟩F and ∥X∥op
(spectral norm). Consider an oriented L-edge plaquette p = (e1 , . . . , eL ) (L ≥ 3) with background
links U1 , . . . , UL ∈ SU(N ), perturbations X1 , . . . , XL ∈ su(N ), and perturbed holonomy
Up (t) := U1 etX1 U2 etX2 · · · UL etXL = Up etX̃1 etX̃2 · · · etX̃L ,
where Up := U1 · · · UL , X̃j := Ad(Wj† )Xj ∈ su(N ) with Wj := Uj+1 · · · UL (WL := IN ), and fp (t) :=
P
2 1/2 , and δ := ∥U − I ∥ .
Re Tr(IN − Up (t)). Set Mp := max1≤j≤L ∥Xj ∥op , Ep := ( L
p
N op
j=1 ∥Xj ∥F )
Theorem 2.1 (Exact Plaquette Lie-Derivative Hierarchy, BCH Square-Completion, and All-t
Third-Derivative Bound). For every N ≥ 2, every plaquette perimeter L ≥ 3, and all Up ∈ SU(N ),
X1 , . . . , XL ∈ su(N ):


ALL-SU(N) WILSON LIE DERIVATIVES & BACKGROUND-FIELD STABILITY ON 4D D4 VS Z4

3

(1) Exact 3-gluon S1 -factorization and O(t4 ) BCH square-completion at flat backPL
ground (Up = IN ): Define the linearized field strength S1 :=
j=1 X̃j ∈ su(N ), the
P
commutator 2-form S2 := 21 1≤i<j≤L [X̃i , X̃j ] ∈ su(N ), and the reduced (L − 1)-edge com
P
L−1
terms: 1 on D4 triangles vs. 3 on Z4
mutator sum Kp :=
1≤i<j≤L−1 [X̃i , X̃j ] ( 2
2
3
squares). Writing Up (t) = exp(tS1 + t S2 + t S3 + O(t4 )) yields the exact Taylor expansion
at t = 0:


t2
1
2
4
2 2
fp (t) =
S1 + tS2 F + t ⟨S1 , S3 ⟩F − ∥S1 ∥F + O(t5 ).
(1)
2
24
In particular, the cubic 3-gluon vertex factorizes identically through S1 :
1
1
(L)
V3 (X) := fp′′′ (0)
= ⟨S1 , S2 ⟩F = ⟨S1 , Kp ⟩F ,
(2)
6
2
Up =IN
vanishes identically on the zero-curl subspace S1 = 0 (where the quartic 4-gluon vertex
(L)
V4 (X) S1 =0 = 21 ∥S2 ∥2F ≥ 0 is strictly nonnegative), and is 100% absorbed into the nonnegative square 21 ∥S1 + tS2 ∥2F at O(t4 ).
(2) All-t Lie-derivative hierarchy and dimension-free third-derivative bound: Define
P
−tX̃b · · · e−tX̃a .
Ξ(t) := Up (t)† Up′ (t) = L
j=1 Ad(Wj+1,L (t))X̃j ∈ su(N ), where Wa,b (t) := e
Then for every t ∈ R,


fp′′′ (t) = − Re Tr Up (t) Ξ(t)3 + 2Ξ(t)Ξ′ (t) + Ξ′ (t)Ξ(t) + Ξ′′ (t) ,
(3)

where Ξ′ (t) ∈ su(N ) is a sum of L2 commutators and Ξ′′ (t) ∈ su(N ) is a sum of exactly

 PL−1 2
NΞ′′ (L) = L3 + L+1
= r=1 r = 61 L(L − 1)(2L − 1) nested double commutators (5 on
3
D4 vs. 14 on Z4 ). Using skew-Hermitian cancellation on Ξ3 and Ξ′′ and ηp (t) := ∥Up (t) −
IN ∥op ≤ δ + |t|LMp , every t ∈ [0, 1] satisfies the dimension-free bound


2(L − 1)(2L − 1)
cΞ′′ (L) :=
fp′′′ (t) ≤ 3L(L − 1) + L2 + cΞ′′ (L) (δ + tLMp ) Mp Ep2 ,
. (4)
3
1
Tr(Z 4 ) +
Proof. Part (1). For any skew-Hermitian Z ∈ su(N ), Re Tr(IN − eZ ) = − 12 Tr(Z 2 ) − 24
1
1
6
6
2
4
2
2
2
2
O(∥Z∥ ) = 2 ∥Z∥F − 24 ∥Z ∥F + O(∥Z∥ ) (since Z ⪯ 0 is Hermitian so Tr(Z ) = ∥Z ∥2F ≥ 0).
Substituting the BCH series Z(t) = tS1 + t2 S2 + t3 S3 + O(t4 ) gives


1
t2
2
2
3
4 1
2
∥Z(t)∥F = ∥S1 ∥F + t ⟨S1 , S2 ⟩F + t
∥S2 ∥F + ⟨S1 , S3 ⟩F + O(t5 ),
2
2
2
P
1
1 PL−1
which combines directly into (1). Substituting X̃L = S1 − L−1
i=1 X̃i into S2 = 2 Kp + 2
i=1 [X̃i , X̃L ]
gives
L−1

L−1

1
1X
1 X
1
⟨S1 , S2 ⟩F = ⟨S1 , Kp ⟩F +
⟨S1 , [X̃i , S1 ]⟩F −
⟨S1 , [X̃i , X̃j ]⟩F = ⟨S1 , Kp ⟩F ,
2
2
2
2
i=1
i,j=1
P
since Tr(S1 [X̃i , S1 ]) = 0 by cyclicity and L−1
i,j=1 [X̃i , X̃j ] = 0 by antisymmetry, proving (2).
′
Part (2). Differentiating Up (t) = Up (t)Ξ(t) twice gives Up′′ = Up (Ξ2 + Ξ′ ) and Up′′′ =
PL
Up (Ξ3 + 2ΞΞ′ + Ξ′ Ξ + Ξ′′ ), establishing (3). Differentiating Ξ(t) =
j=1 Ad(Wj+1,L (t))X̃j
d
−tY
−tY
via dt Ad(e
)Z = [Ad(e
)Z, Y ] yields
X


Ξ′ (t) =
Ad Wj+1,L (t) Ad(Wi+1,j (t))X̃i , X̃j ,
1≤i<j≤L
L
2


a sum of
commutators. Differentiating once more produces two families of nested double


P
commutators: L3 outer terms (1 ≤ i < j < k ≤ L) from Wj+1,L (t) and 1≤i<j≤L (j − i) = L+1
3


4

LLUIS ERIKSSON

Table 1. Strictly outward-rounded 32-digit mpmath.iv certification of Theo1
rems 2.1–3.1 across plaquette perimeters L ∈ {3, 4, 6, 8} at R = ρ = 20
: 3-gluon

L−1
commutator count 2 , double-commutator count NΞ′′ (L), exact uniform conP
stant cΞ′′ (L), split-basepoint sum c2j , normalized integral third-derivative constant
R1
2
hi
B3,int
[3L(L − 1) +
(where B3,int := 3L(L − 1) + (L2 + cΞ′′ (L))(δ + 14 Lρ) = 6 0 (1−t)
2
2
(L + cΞ′′ (L))(δ + tLρ)] dt), and split-basepoint Hessian-Lipschitz constant
hi (L; δ, R).
CLip
Row L Plaquette
1
2
3
4
5
6
7
8

3
4
3
4
3
4
6
8

D4 triangle
Z4 square
D4 triangle
Z4 square
D4 triangle
Z4 square
D4 planar hexagon
Z4 2 × 2 loop

δ

L−1
2

NΞ′′ (L)

cΞ′′ (L)

P 2
cj

hi
B3,int

hi
CLip

0
0
1/20
1/20
1/10
1/10
1/20
1/20

1
3
1
3
1
3
10
21

5
14
5
14
5
14
55
140

20/3
14
20/3
14
20/3
14
110/3
70

11
20
11
20
11
20
70
168

18.5876
37.5000
19.3709
39.0000
20.1542
40.5000
99.0834
188.1001

26.5892
46.0219
27.0225
46.7553
27.4558
47.4886
109.1212
197.3213


= 61 L(L − 1)(2L − 1) =
inner terms (1 ≤ i < m ≤ j ≤ L) from Wi+1,j (t), totaling L3 + L+1
3
PL−1 2
r=1 r .
We now bound
the three pieces of (3) using unitary invariance of ∥ · ∥op , ∥ · ∥F , ∥Ξ(t)∥op ≤ LMp ,
√
∥Ξ(t)∥F ≤ LEp , √
and the sharp trace-commutator inequality | Tr(A[B, C])| ≤ 2∥A∥op ∥B∥F ∥C∥F
(which avoids any N factor; cf. [4]):
• Since Ξ3 is skew-Hermitian (in u(N )) and hence satisfies Re Tr(Ξ3 ) = 0, | Re Tr(Up (t)Ξ3 )| =
| Re Tr((Up (t) − IN )Ξ3 )| ≤ ηp (t)∥Ξ∥op ∥Ξ∥2F ≤ ηp (t)L2 Mp Ep2 .
• Each commutator in Ξ′ (t) has Frobenius norm ≤ ∥Xi ∥op ∥Xj ∥F + ∥X
√ j ∥op ∥Xi ∥F ≤
PL
′
Mp (∥Xi ∥F + ∥Xj ∥F ), so ∥Ξ (t)∥F ≤ (L − 1)Mp k=1 ∥Xk ∥F ≤ (L − 1) LMp Ep . Since
∥Up (t)∥op = 1, | Re Tr(Up (t)(2ΞΞ′ + Ξ′ Ξ))| ≤ 3∥Ξ∥F ∥Ξ′ ∥F ≤ 3L(L − 1)Mp Ep2 .
• Since Ξ′′ (t) ∈ su(N ) has Re Tr(Ξ′′ (t)) = 0, writing A := Up (t) − IN (∥A∥op = ηp (t)), every
double commutator [[Ya , Yb ], Yc ] obeys | Tr(A[[Ya , Yb ], Yc ])| ≤ 2ηp (t)∥[Ya , Yb ]∥F ∥Yc ∥F ≤
4ηp (t)∥Ya ∥op ∥Yb ∥F ∥Yc ∥F (and symmetrically with ∥Yb ∥op ), as well as | Tr(A[[Ya , Yb ], Yc ])| =
| Tr([Yc , A][Ya , Yb ])| ≤ 2∥Yc ∥op ηp (t) · 2∥Ya ∥F ∥Yb ∥F = 4ηp (t)∥Yc ∥op ∥Ya ∥F ∥Yb ∥F by trace
cyclicity. Applying AM–GM and averaging over all three choices
of the operator-norm

L
L
factor on each distinct triple (a, b, c distinct: 3 outer + 3 inner m < j, each giving
4
2
2
2
3 Mp (∥Xa ∥F+ ∥Xb ∥F + ∥Xc ∥F )) and pulling out ∥Xj ∥op on each repeated-index inner term
(m = j: L2 pairs, each giving 2Mp (∥Xi ∥2F + ∥Xj ∥2F )) assigns every index r ∈ {1, . . . , L}
the exact uniform weight


2(L − 1)(2L − 1)
L−1
4
wr = 2
· + (L − 1) · 2 =
= cΞ′′ (L).
2
3
3
Hence | Re Tr(Up (t)Ξ′′ (t))| ≤ cΞ′′ (L) ηp (t)Mp Ep2 .
Summing all three bounds proves (4). Table 1 certifies (4) and the split-basepoint constants of
Section 3 across L ∈ {3, 4, 6, 8}.
□
3. Split-Basepoint Hessian-Lipschitz Contraction for Balaban Background-Field
Minimizers
Consider a finite lattice 2-complex G = (V, E, P ) with simple-cycleP
plaquettes of uniform perimeter L (each link e ∈ E traversed at most once per plaquette p, so p∈P Ep (Y )2 ≤ Np ∥Y ∥22 ) and


ALL-SU(N) WILSON LIE DERIVATIVES & BACKGROUND-FIELD STABILITY ON 4D D4 VS Z4

5

maximum plaquette-link incidence Np := maxe∈E |{p ∈ P : e ⊂ ∂p}| (Np = 6, L = 4 on 4D Z4 ;
Np = 8, L = 3 on 4D D4 ). Around an admissible initial small-field configuration U (0) ∈ SU(N )E
(0)
satisfying maxp∈P ∥Up − IN ∥op ≤ δ, consider the quadratic-regularized Wilson background-field
P
functional on the Euclidean space su(N )E (∥X∥22 := e∈E ∥Xe ∥2F ):
X
 1
Ue (X) := Ue(0) eXe .
(5)
F(X) := κpl
Re Tr IN − Up (X) + m2Q ∥X∥22 ,
2
p∈P

For X, Y ∈ su(N ), define the exact Duhamel exponential-differential operators Ψ1 (X)[Y ] :=
R 1 −uX uX
R1Ru
Y e du ∈ su(N ) and Ψ2 (X)[Y ] := 0 0 [e−uX Y euX , e−vX Y evX ] dv du ∈ su(N ), to0 e
gether with the symmetric split-basepoint transport weights cj := 2j − 1 (1 ≤ j ≤ ⌊L/2⌋) and
cj := 2(L − j) + 1 (⌊L/2⌋ < j ≤ L).
Theorem 3.1 (Dimension-Free Split-Basepoint Hessian-Lipschitz Bound and Modified-Newton
P
2
Contraction). Let N ≥ 2, L ≥ 3, and set Csplit (L) := L
j=1 cj (11 for L = 3; 20 for L = 4) and
PL
Ccomm (L) := max1≤k≤L ((L − 2)ck + j=1 cj ) (8 for L = 3; 14 for L = 4).
(1) Curved Hessian floor at X = 0: Whenever δ ∈ [0, 1),
∇2 F(0) ⪰ µ(δ) I,

µ(δ) := m2Q − κpl Np (L − 1)δ.

(6)

(2) Direct dimension-free Hessian-Lipschitz bound (zero polarization loss): For every X ∈ B̄R (0) := {X ∈ su(N )E : ∥X∥2 ≤ R} (so maxe ∥Xe ∥op ≤ ∥X∥2 ≤ R),
∇2 F(X) − ∇2 F(0) op ≤ LHess (δ, R) ∥X∥2 ,

LHess (δ, R) := κpl Np CLip (L; δ, R),

(7)

where


q
2
2
CLip (L; δ, R) := L + L(L − 1) + 2 L Csplit (L) + Ccomm (L) +
δ + LR.
3
3
2

(8)

(3) Modified-Newton Banach contraction for background-field minimizers U ∗ (V ):
Suppose δ ∈ [0, 1), µ(δ) > 0, q := LHess (δ, R)R/µ(δ) < 1, and
1
(9)
∇F(0) 2 ≤ g0,crit (δ, R) := µ(δ)R − LHess (δ, R)R2 .
2
Then F is strictly convex on B̄R (0) (∇2 F(X) ⪰ (1 − q)µ(δ)I ≻ 0), the modified-Newton
map T (X) := X − (∇2 F(0))−1 ∇F(X) is a strict q-contraction mapping B̄R (0) into itself,
and there exists a unique critical point (strict global minimizer on the certified uniqueness
ball of radius runiq := R) X ∗ ∈ B̄R (0); whenever R < π (so exp is injective on ∥Xe ∥op ≤ R),
∗
this determines a unique background field U ∗ = U (0) eX ∈ SU(N )E .
(0)

Proof. Part (1). For each plaquette p, D2 fp (0)[Y, Y ] = ∥S1 ∥2F − Re Tr((Up − IN )(S12 +
P
P
δ)∥S1 ∥2F − 2δ i<j ∥Yi ∥F ∥Yj ∥F ≥ −δ(L − 1)Ep (Y )2 by AM–GM. Sumi<j [Ỹi , Ỹj ])) ≥ (1 − P
ming over p ∈ P using p∈P Ep (Y )2 ≤ Np ∥Y ∥22 gives (6).
Part (2). Set m := ⌊L/2⌋. On links j > m, right-factor eXj +sYj = eXj (I + sΨ1 (Xj )[Yj ] +
QL
2
(0) Xk
s
2
3
(L − j
k=j+1 Uk e
2 (Ψ1 (Xj )[Yj ] + Ψ2 (Xj )[Yj ]) + O(s )) and transport right past Rj (X) :=
2

perturbed links). On links j ≤ m, left-factor eXj +sYj = (I + sΨ̃1 (Xj )[Yj ] + s2 (Ψ̃1 (Xj )[Yj ]2 +
Ψ̃2 (Xj )[Yj ]) + O(s3 ))eXj with Ψ̃1 (X)[Y ] = Ψ1 (−X)[Y ] and Ψ̃2 (X)[Y ] = −Ψ2 (−X)[Y ], and transQ
(0) Xk
(0)
port left past Lj (X) := ( j−1
)Uj (j − 1 perturbed links). By cyclic invariance of Tr,
k=1 Uk e
moving the left-transported factors past Up (X) produces the exact ordered representation


2

L
L
X
X
X
D2 fp (X)[Y, Y ] = − Re TrUp (X)
Zj (X) +
[Zπ(a) (X), Zπ(b) (X)] +
Qj (X) ,
j=1

1≤a<b≤L

j=1


6

LLUIS ERIKSSON

Table 2. Strictly outward-rounded 32-digit mpmath.iv certification of Theorem 3.1
(all-SU(N ) modified-Newton Banach contraction for background-field minimizers
U ∗ ) comparing 4D Z4 (κpl = 1, Np = 6) against 4D D4 raw (κpl = 1, Np = 8)
and continuum-matched (κpl = 12 , Np = 8). All 8 rows satisfy δ < 1, R < π, and
q = LHess R/µ < 1 (strict interior convexity on B̄R , with certified uniqueness-ball
lo
radius runiq
≤ R).
Row
1
2
3
4
5
6
7
8

4D Scheme

m2Q

Z4 (raw, κpl =1)
D4 (raw, κpl =1)
D4 (cont., κpl = 12 )
Z4 (raw, κpl =1)
D4 (raw, κpl =1)
D4 (cont., κpl = 12 )
Z4 (raw, κpl =1)
D4 (cont., κpl = 12 )

2
2
2
4
4
4
4
4

µlo (δ)

Lhi
Hess

lo
g0,crit

lo
runiq

1/100 1/200 1.81999
1/100 1/200 1.83999
1/100 1/200 1.91999
1/100 1/100 3.81999
1/100 1/100 3.83999
1/100 1/100 3.91999
1/50 1/100 3.63999
1/50 1/100 3.83999

276.292
212.687
106.344
276.372
212.767
106.384
277.252
106.730

0.005646
0.006541
0.008270
0.024381
0.027761
0.033880
0.022537
0.033063

0.004999
0.004999
0.004999
0.009999
0.009999
0.009999
0.009999
0.009999

δ

R

where π = (m + 1, . . . , L, 1, . . . , m), ∥Zj (X)∥F ≤ ∥Yj ∥F , and ∥Zj (X) − Zj (0)∥F ≤ (2dj +
R1
1)Mp ∥Yj ∥F = cj Mp ∥Yj ∥F (since ∥Ψ1 (±Xj )[Yj ] − Yj ∥F ≤ 0 2u∥Xj ∥op ∥Yj ∥F du = ∥Xj ∥op ∥Yj ∥F
and telescoping the dj perturbed link factors shifts Ad by ≤ 2dj Mp ). Subtracting D2 fp (0)[Y, Y ]
term-by-term with ∥Up (X) − Up (0)∥op ≤ LMp and ηp (X) := ∥Up (X) − IN ∥op ≤ δ + LMp :
√
2 difference: bounded by LM ∥S (X)∥2 + 2 LE (Y )∥S (X) − S (0)∥
• Quadratic
S
p
1
p
1
1
F ≤
1
F
p
(L2 + 2 L Csplit (L))Mp Ep (Y )2 .
• Commutator K difference (skew-Hermitian, zero against IN ): bounded by
X
X

2LMp
∥Ya ∥F ∥Yb ∥F + 2δMp
(ca + cb )∥Ya ∥F ∥Yb ∥F ≤ L(L − 1) + Ccomm (L)δ Mp Ep (Y )2 .
a<b

a<b

• Duhamel Ψ2 term (skew-Hermitian, zero at X = 0): since ∥e−(u−v)Xj Yj e(u−v)Xj − Yj ∥F ≤
2(u − v)Mp ∥Yj ∥F ,
Z 1Z u

2
Re Tr (Up (X) − IN )Qj (X) ≤ ηp (X)
4(u − v)Mp ∥Yj ∥2F dv du = ηp (X)Mp ∥Yj ∥2F .
3
0 0
Summing over j and over p ∈ P with Mp ≤ ∥X∥2 ≤ R yields (7)–(8).
Part (3). Set H0 := ∇2 F(0) ⪰ µ(δ)I. For every X ∈ B̄R (0), ∥DT (X)∥op = ∥H0−1 (∇2 F(0) −
2
Hess
∇ F(X))∥op ≤ Lµ(δ)
∥X∥2 ≤ q < 1, so T is a strict q-contraction on B̄R (0) and ∇2 F(X) ⪰
µ(δ)I − LHess RI = (1 − q)µ(δ)I ≻ 0. Moreover, for any X ∈ B̄R (0),
Z 1
∥∇F(0)∥2 LHess (δ, R) 2
∥T (X)∥2 ≤ ∥T (0)∥2 +
∥DT (tX)∥op ∥X∥2 dt ≤
+
R ≤R
µ(δ)
2µ(δ)
0
by (9). Banach’s fixed-point theorem yields a unique X ∗ ∈ B̄R (0) with T (X ∗ ) = X ∗
∇F(X ∗ ) = 0. Table 2 certifies (6)–(9) across 4D D4 vs. Z4 .

⇐⇒
□

4. Exact All-SU(N ) Non-Gaussian Small-Field Stability Radii Around Curved
Saddles
We now apply Theorem 2.1(2) to quantify the exact non-Gaussian fluctuation stability radius
around a curved background saddle U ∗ (∇F(U ∗ ) = 0, maxp∈P ∥Up∗ − IN ∥op ≤ δ∗ ) for arbitrary
fluctuations A ∈ su(N )E satisfying maxe∈E ∥Ae ∥op ≤ ρ.


ALL-SU(N) WILSON LIE DERIVATIVES & BACKGROUND-FIELD STABILITY ON 4D D4 VS Z4

7

Table 3. Strictly outward-rounded 32-digit mpmath.iv certification of Theo∗,lo
rem 4.1: exact all-SU(N ) non-Gaussian small-field stability radii ρstab
(δ∗ ), ex4
act linear slope BΛ (δ∗ ), certified D4 /Z gain, and fractional stability margin
(µ − Aρ2 − Bρ)/µ at ρ = ρ∗stab /2.
Row
1
2
3
4
5
6
7
8

ρ∗,lo
stab

4D Scheme

m2Q

δ∗

µlo (δ∗ )

Z4 (raw, κpl =1)
D4 (raw, κpl =1)
D4 (cont., κpl = 12 )
Z4 (raw, κpl =1)
D4 (raw, κpl =1)
D4 (cont., κpl = 12 )
Z4 (raw, κpl =1)
D4 (cont., κpl = 12 )

1
1
1
2
2
2
4
4

0
0
0
1/20
1/20
1/20
1/20
1/20

1.00000
72
0.013731
1.00000
48
0.020557
1.00000
24
0.040591
1.09999
75
0.014498
1.19999 2254/45 0.023608
1.59999 1127/45 0.061518
3.09999
75
0.040050
3.59999 1127/45 0.132724

BΛ (δ∗ )

∗

Gain vs. Z4

Margin ( ρ2 )

1.0000×
1.4970×
2.9560×
1.0000×
1.6283×
4.2431×
1.0000×
3.3139×

0.5028
0.5033
0.5064
0.5028
0.5036
0.5092
0.5077
0.5191

Theorem 4.1 (All-SU(N ) Non-Gaussian Fluctuation Stability Radii on 4D D4 vs. Z4 ). Let U ∗
be a critical point of F (∇F(0) = 0 in coordinates Ue (A) = Ue∗ eAe ) with maxp∈P ∥Up∗ − IN ∥op ≤
δ∗ ∈ [0, 1) and µ(δ∗ ) = m2Q − κpl Np (L − 1)δ∗ > 0. Then for every A ∈ su(N )E (N ≥ 2) with
maxe∈E ∥Ae ∥op ≤ ρ,

1
F(A) − F(0) ≥
µ(δ∗ ) − AΛ ρ2 − BΛ (δ∗ ) ρ ∥A∥22 ,
(10)
2
where

κpl Np L 2
AΛ :=
L + cΞ′′ (L) ,
12


BΛ (δ∗ ) := κpl Np


L2 + cΞ′′ (L)
δ∗ .
L(L − 1) +
3

Hence F(A) > F(0) for every nonzero fluctuation with maxe ∥Ae ∥op < ρ∗stab (δ∗ ), where
p
BΛ (δ∗ )2 + 4AΛ µ(δ∗ ) − BΛ (δ∗ )
∗
ρstab (δ∗ ) :=
.
2AΛ

(11)

(12)

In particular, at δ∗ = 0, the exact linear stability slope drops from BZ4 (0) = 72 to BD4 ,raw (0) = 48
(1.50× smaller) and BD4 ,cont (0) = 24 (3.00× smaller), expanding ρ∗stab (δ∗ ) by 1.50×–1.63× (raw)
and 2.96×–4.24× (continuum-matched) on 4D D4 over Z4 .
Proof. Since ∇F(0) = 0, Taylor’s theorem with integral remainder along t 7→ tA (t ∈ [0, 1]) gives
X Z 1 (1 − t)2
1
2
F(A) − F(0) = ⟨A, ∇ F(0)A⟩ + κpl
fp′′′ (t) dt.
2
2
0
p∈P

Bounding ⟨A, ∇2 F(0)A⟩ ≥ µ(δ∗ )∥A∥22 via Theorem 3.1(1) and |fp′′′ (t)| via Theorem 2.1(2) with
R1
R1
2
2
1
Mp ≤ ρ, then evaluating 0 (1−t)
dt = 16 and 0 (1−t)
2
2 t dt = 24 , yields
κpl

X Z 1 (1 − t)2
p∈P

0

2

fp′′′ (t) dt ≤


1
AΛ ρ2 + BΛ (δ∗ )ρ ∥A∥22 ,
2

proving (10)–(12). Strict outward-rounded 32-digit mpmath.iv certification produces Table 3 and
Figure 1.
□


8

LLUIS ERIKSSON
1
2
ρ∗,lo
stab (δ∗ = 20 , mQ = 2)

Lhi
Hess (lower is better)

(a) Hessian-Lipschitz LHess
300

276.3
212.7

2.60× tighter
than Z4

200

(b) Non-Gaussian Stability Radius
0.0615 (4.24×)
0.06
0.04
0.0236 (1.63×)

106.35
100

0.02

0.0145

Scheme
Z4 raw

D4 raw

Scheme
Z4 raw

D4 cont.

D4 raw

D4 cont.

Figure 1. Dimension-free all-SU(N ) nonlinear stability advantage of 4D D4 (L =
3 triangles) over Z4 (L = 4 squares) (Tables 2–3). (a) Split-basepoint Hessian1
1
Lipschitz constant Lhi
Hess at δ = 100 , R = 200 : D4 reduces LHess by 23.0% at raw
Wilson normalization (κpl = 1) and by 2.60× at continuum-matched normalization
∗,lo
(κpl = 12 ). (b) Certified non-Gaussian small-field stability radius ρstab
around a
1
2
∗
curved saddle (δ∗ = 20 , mQ = 2): D4 expands ρstab by 1.63× (raw) and 4.24×
(continuum-matched).
5. Discussion and Independent Reproducibility
Our three theorems complete a six-paper, dimension-free, all-SU(N ) small-field and large-field
deterministic analysis of four-dimensional D4 versus Z4 Balaban RG building blocks [11, 9, 7, 8, 10].
Reducing plaquette perimeter from L = 4 (Z4 squares) to L = 3 (D4 equilateral triangles) cuts
3-gluon commutators by 3× (1 vs. 3), nested double commutators in Ξ′′ by 2.80× (5 vs. 14), and
the uniform balanced constant cΞ′′ (L) by 2.10× ( 20
3 vs. 14), overpowering D4 ’s higher plaquettelink incidence (8 vs. 6) even at raw Wilson normalization κpl = 1, while at continuum-matched
normalization κpl = 12 (at fixed link-wise m2Q ) D4 tightens LHess by 2.60× and expands the certified
stability radius ρ∗stab by 2.96×–4.24×.
Independent Reproducibility. All 24 rows of Tables 1–3 are generated deterministically
by the standalone zero-float script code/certify ym221.py (0 float literals, 0 float() calls,
0 numpy/scipy/math imports, AST-audited at runtime) using exact integer/Fraction combinatorics and 32-digit strictly outward-rounded mpmath.iv interval certification, verified by 4/4
tests in tests/test ym221.py. All core plaquette Lie-derivative counts, split-basepoint transport
sums, cleared-radical Hessian-Lipschitz dominance, flat stability slope ratios, and balanced doublecommutator constants are independently machine-checked in lean/Core.lean under Lean 4.36.0
(-DwarningAsError=true, 0 sorry) via five literally zero-axiom theorems: plaquette lie
derivative counts, split basepoint and commutator amgm bounds, d4 hessian lipschitz
cleared radical dominance, flat stability slope exact ratios, and balanced xipp and
table counts (each verified via #print axioms to depend on zero axioms).
References
[1] Tadeusz Balaban. Averaging operations for lattice gauge theories. Communications in Mathematical Physics,
98:17–51, 1985.
[2] Tadeusz Balaban. Propagators for lattice gauge theories in a background field. Communications in Mathematical
Physics, 99:389–434, 1985.
[3] Tadeusz Balaban. Large field renormalization. II. Localization, exponentiation, and bounds for the R operation.
Communications in Mathematical Physics, 122:355–392, 1989.
[4] Albrecht Böttcher and David Wenzel. The Frobenius norm and the commutator. Linear Algebra and its Applications, 429:1864–1885, 2008.
[5] John H. Conway and Neil J. A. Sloane. Sphere Packings, Lattices and Groups. Springer, New York, 3rd edition,
1999.


ALL-SU(N) WILSON LIE DERIVATIVES & BACKGROUND-FIELD STABILITY ON 4D D4 VS Z4

9

[6] Jonathan Dimock. The renormalization group according to Balaban. I. Small fields. Reviews in Mathematical
Physics, 25:1330010, 2013.
[7] Lluis Eriksson. Exact all-SU(N ) determinant-constrained plaquette action floors, non-Abelian 3-simplex and
3-octahedron Bianchi-star Peierls coercivity, and Fernández–Procacci large-field polymer thresholds on fourdimensional D4 vs. Z4 . AIRR Science, 2026. ARR-2026-6YFZ1AP9SR8HAB2F.
[8] Lluis Eriksson. Exact all-SU(N ) non-Abelian polar-projection blocking maps on four-dimensional D4 vs. Z4 .
AIRR Science, 2026. ARR-2026-000P1PK6C481HRBN.
[9] Lluis Eriksson. Exact commutator-difference signless-Laplacian Gribov-horizon radii and geodesic-convex allSU(N ) discrete Landau gauge on four-dimensional D4 vs. Z4 Balaban blocks. AIRR Science, 2026. ARR-20267AY14R954B9DVAC2.
[10] Lluis Eriksson. Exact non-Abelian covariant Combes–Thomas decay via hyperbolic cosh / sinh factorization,
universal W (F4 ) four-dimensional D4 propagator-mass dominance, and all-SU(N ) gauge-invariant determinantratio bounds. AIRR Science, 2026. ARR-2026-0BA895MCWC8Y0B2W.
[11] Lluis Eriksson. Sharp all-SU(N ) Bochner–Zeeman–Toeplitz covariant Hessian bounds, exact D4 vs. Z4 curvature suppression, and conditional all-scale geometric tower envelopes. AIRR Science, 2026. ARR-20267CGHWPRQN19V3RX7.
[12] Leonid V. Kantorovich and Gleb P. Akilov. Functional Analysis. Pergamon Press, Oxford, 2nd edition, 1982.
