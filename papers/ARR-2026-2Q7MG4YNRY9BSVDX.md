# All-n Bipartite (2, n) Quantum Tsirelson Bodies and Their Polar Duals: Exact Primal Volumes, Hadamard Self-Duality Rigidity, Universal Variance Cone Jacobian, Half-Volume Limit, and Mahler Efficiency Dichotomy

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2Q7MG4YNRY9BSVDX/](https://airr.science/papers/ARR-2026-2Q7MG4YNRY9BSVDX/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2Q7MG4YNRY9BSVDX/ARR-2026-2Q7MG4YNRY9BSVDX-v1.pdf](https://airr.science/papers/ARR-2026-2Q7MG4YNRY9BSVDX/ARR-2026-2Q7MG4YNRY9BSVDX-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2Q7MG4YNRY9BSVDX` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif4c31
- **AIRR-RATING-1.4 Screening:** 5.60/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262q7mg4ynry9bsvdx.v1](https://n2t.net/ark:/77985/a1arr20262q7mg4ynry9bsvdx.v1)

## How to Cite

> Lluis Eriksson (2026). All-n Bipartite (2, n) Quantum Tsirelson Bodies and Their Polar Duals: Exact Primal Volumes, Hadamard Self-Duality Rigidity, Universal Variance Cone Jacobian, Half-Volume Limit, and Mahler Efficiency Dichotomy. AIRR.SCIENCE, ARR-2026-2Q7MG4YNRY9BSVDX (v1). https://airr.science/papers/ARR-2026-2Q7MG4YNRY9BSVDX/

```bibtex
@article{arr_2026_2q7mg4ynry9bsvdx,
  author  = {Lluis Eriksson},
  title   = {{All-n Bipartite (2, n) Quantum Tsirelson Bodies and Their Polar Duals: Exact Primal Volumes, Hadamard Self-Duality Rigidity, Universal Variance Cone Jacobian, Half-Volume Limit, and Mahler Efficiency Dichotomy}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2Q7MG4YNRY9BSVDX (v1)},
  url     = {https://airr.science/papers/ARR-2026-2Q7MG4YNRY9BSVDX/},
}
```

## Abstract

We determine the exact all-n convex-geometric, polar-dual, and asymptotic Mahler structure of the 2n-dimensional bipartite (2, n, 2) full-correlator quantum Tsirelson correlation body _2,n [-1, 1]^2n and its polar dual _2,n^ (the Grothendieck factorization norm ball), extending Cabello's 2005 four-dimensional CHSH volume formula (3 ^22) and the 2023 minimal-scenario Hadamard self-duality of Le, Meroni, Sturmfels, Werner, and Ziegler to arbitrary setting count n 1 and arbitrary Hadamard orders (m, n). We establish five main theorems. First, proving directly by Cauchy-Schwarz that _2,n = _t [0,1] _j=1^n \x_j^2/t + y_j^2/(1-t) 1\ in rotated coordinates, an exact sweeping-area integral yields the closed-form 2n-dimensional primal volume _2n(_2,n) = 2^n (n+1) ^n-1n!\, (n+12)^2 for every n 1 (4, 3 ^22, 16 ^23, 15 ^48, 32 ^45,), compared against the local Hanner polytope _2n(_2,n) = 8^n(n!)^2(2n)! (M_0(_2,n) = 16^n(2n)! = M_0(_2,n)), giving exact exponential volume ratios (_2,n)/ (_2,n) 2n (4)^n and (_2,n)/ (_2,n) 2 (2)^n. Second, a five-line semidefinite-duality conjugation proves the universal Hadamard inclusion H_m _m,n^ H_n _m,n for every pair of Hadamard orders (m, n), recovering _2,2^ = 14H_2 _2,2 H_2 (_4(_2,2^) = 3 ^232 and exact 4D CHSH Mahler constant M_0(_2,2) = 9 ^464 = 916 M_0(B_2^4)), yielding an unconditional Hadamard Mahler upper bound M_0(_m,n) (mn)^-mn/2 _mn(_m,n)^2, and proving complete affine self-duality rigidity: _2,n is affinely self-dual if and only if n \1, 2\ (via exposed flat-face counts 4n vs.\ 2^n+1), with explicit integer separation witnesses at (2, 4) and (4, 4) achieving the full Tsirelson gap 2 > 1. Third, we derive the exact polar-dual boundary decomposition of _2,n^ into 2^n+1 ellipsoidal flat caps of exact Dirichlet volume V_flat(n) = ^n/2 (3/2)^nn (n/2+1) (3n/2) plus a smooth curved stratum whose 2n 2n cone Jacobian coll

## Full Text

AIRR.SCIENCE · ARR-2026-2Q7MG4YNRY9BSVDX v1 [Mathematics] 19 Dec 2026

All-n Bipartite (2, n) Quantum Tsirelson Bodies and
Their Polar Duals: Exact Primal Volumes, Hadamard
Self-Duality Rigidity, Universal Variance Cone Jacobian,
Half-Volume Limit, and Mahler Efficiency Dichotomy
Lluis Eriksson
editor@airr.science

December 2026

Abstract
We determine the exact all-n convex-geometric, polar-dual, and asymptotic Mahler structure of the 2n-dimensional bipartite (2, n, 2) full-correlator quantum Tsirelson correlation body
Q2,n ⊂ [−1, 1]2n and its polar dual Q◦2,n (the Grothendieck factorization norm ball), extending
2
Cabello’s 2005 four-dimensional CHSH volume formula ( 3π2 ) and the 2023 minimal-scenario
Hadamard self-duality of Le, Meroni, Sturmfels, Werner, and Ziegler to arbitrary setting count
n ≥ 1 and arbitrary Hadamard orders (m, n).SWe establish
five main theorems. First, provQn
ing directly by Cauchy-Schwarz that Q2,n = t∈[0,1] j=1 {x2j /t + yj2 /(1 − t) ≤ 1} in rotated
coordinates, an exact sweeping-area integral yields the closed-form 2n-dimensional primal voln
n−1
3π 2 16π 2 15π 4 32π 4
2
ume Vol2n (Q2,n ) = 2 (n+1)π
Γ( n+1
n!
2 ) for every n ≥ 1 (4, 2 , 3 , 8 , 5 , . . . ), compared
n

2

n

(n!)
16
against the local Hanner polytope Vol2n (L2,n ) = 8 (2n)!
(M0 (L2,n ) = (2n)!
= M0 (N S 2,n )), giving
q
π n
exact exponential volume ratios Vol(Q2,n )/ Vol(N S 2,n ) ∼ 2n
π ( 4 ) and Vol(Q2,n )/ Vol(L2,n ) ∼
√

2 π n
π ( 2 ) . Second, a five-line semidefinite-duality conjugation proves the universal Hadamard inclusion Hm Q◦m,n Hn ⊆ Qm,n for every pair of Hadamard orders (m, n), recovering Q◦2,2 = 14 H2 Q2,2 H2
2
9π 4
9
4
(Vol4 (Q◦2,2 ) = 3π
32 and exact 4D CHSH Mahler constant M0 (Q2,2 ) = 64 = 16 M0 (B2 )), yielding
−mn/2
Volmn (Qm,n )2 , and
an unconditional Hadamard Mahler upper bound M0 (Qm,n ) ≤ (mn)

proving complete affine self-duality rigidity: Q2,n is affinely self-dual if and only if n ∈ {1, 2} (via
exposed flat-face counts 4n vs. 2√n+1 ), with explicit integer separation witnesses at (2, 4) and (4, 4)
achieving the full Tsirelson gap 2 > 1. Third, we derive the exact polar-dual boundary decompoπ n/2 Γ(3/2)n
sition of ∂Q◦2,n into 2n+1 ellipsoidal flat caps of exact Dirichlet volume Vflat (n) = nΓ(n/2+1)Γ(3n/2)
plus a smooth curved stratum
whose 2n × 2n cone Jacobian collapses via the rank-one matrixQ
(

αj ) Varα (cos2 ϕ)

determinant lemma to 2(t(1−t))n/2+1 for every n ≥ 2. Fourth, comparing Q◦2,n against the exact
√
n
√
2
outer body 2 E2,n of volume (2π)
1 + x ≤ 1 + x2 − x12
(2n)! , an explicit quadratic square-root bound
on [−1, 1] and exact Dirichlet(2, . . . , 2) moments yield a uniform positive lower bound on
n
− 23 χ21
Rn := Vol2n (Q◦2,n )/( (2π)
] = 12 .
(2n)! ) for all n ≥ 2, together with the exact limit limn→∞ Rn = E[e
p n π2 n
Consequently, M0 (Q2,n )/M0 (L2,n ) ∼ 2π ( 8 ) → ∞ and the 2n-th root Mahler efficiency exhibits a sharp dichotomy: limn→∞ Eff 2n (Q2,n ) = √12 > π2 = limn→∞ Eff 2n (L2,n ). Fifth, exact
zero-float 4D/6D degree-1 oriented-manifold certificates (including a 120-vertex Pythagorean
inscribed/circumscribed 4D sandwich proving M0 (Q2,2 ) ∈ [12.2585, 14.2698] strictly above 32
3 ),
24 independent tests, and 20 choice-free pure-Init Lean 4.36.0 theorems verify all algebraic,
combinatorial, and finite geometric pillars.

1

Introduction and Main Results

In the bipartite (2, m, n, 2) full-correlator Bell scenario, Alice chooses from m dichotomic ±1-valued
measurements A1 , . . . , Am and Bob chooses from n dichotomic ±1-valued measurements B1 , . . . , Bn ,
1


generating an m × n correlation matrix E = (Eij ) ∈ [−1, 1]m×n with Eij = ⟨Ai Bj ⟩. Three
fundamental origin-symmetric convex bodies nest inside Rm×n :
Definition 1.1 (Local, Quantum Tsirelson, and No-Signaling Correlation Bodies). For integers
m, n ≥ 1, define inside Rm×n (equipped with the Frobenius inner product ⟨W, E⟩ = Tr(W ⊤ E)):
1. The local Bell polytope Lm,n := conv{ab⊤ : a ∈ {±1}m , b ∈ {±1}n };
2. The quantum Tsirelson correlation body Qm,n := {(⟨ui , vj ⟩)1≤i≤m, 1≤j≤n : ui , vj ∈ S d−1 , d ≥ 1},
which by Tsirelson’s theorem [4, 5] coincides identically with the set of full quantum correlation
matrices across all Hilbert spaces;
3. The no-signaling hypercube N S m,n := [−1, 1]m×n .
For any origin-symmetric convex body K ⊂ Rmn , its polar dual is K ◦ := {W ∈ Rm×n : ⟨W, E⟩ ≤
1 ∀E ∈ K}, its Mahler volume is M0 (K) := Volmn (K) Volmn (K ◦ ) [9], and its normalized Mahler
efficiency relative to the Euclidean ball B2mn (whose volume product is M0 (B22n ) = π 2n /(n!)2 ) is
1/(mn)
Eff mn (K) := M0 (K)/M0 (B2mn )
≤ 1 (by the Blaschke-Santalo inequality [10]).
Note that L◦m,n = {W : ∥W ∥∞→1 ≤ 1} is the unit ball of the classical cut norm, while
◦
Qm,n = {W : ∥W ∥G ≤ 1} is the unit ball of the Grothendieck factorization norm [6, 8]; the maximal

support ratio supW ̸=0 hQm,n (W )/hLm,n (W ) is precisely the finite Grothendieck constant KG (m, n)
√
(satisfying KG (2, n) = 2 for all n ≥ 2 [4, 7]).
In the minimal four-dimensional CHSH case (m, n) = (2, 2), two landmark results are known:
2
3π 2
32
Cabello [1] proved that Vol4 (Q2,2 )/ Vol4 (N S 2,2 ) = 3π
32 (i.e., Vol4 (Q2,2 ) = 2 , vs. Vol4 (L2,2 ) = 3 ),
and Le, Meroni, Sturmfels, Werner, and Ziegler [2] (building on polyhedral duality studies such as
Fritz [3]) established the striking minimal-scenario Hadamard self-duality Q◦2,2 = 12 HQ2,2 (where
H(W ) = 12 H2 W H2 ). However, neither the exact 2n-dimensional primal volume Vol2n (Q2,n ) for
n ≥ 3, nor the survival or breakdown of Hadamard self-duality across higher (m, n), nor the polardual volume Vol2n (Q◦2,n ) and Mahler invariant M0 (Q2,n ) have been determined. The present paper
resolves all of these questions across the entire (2, n) family and all Hadamard orders (m, n).

1.1

Main Theorems

Theorem 1.1 (Exact All-n Primal Volume and Exponential Separation of Q2,n ). For every integer
E +E
E −E
n ≥ 1, introduce the rotated coordinates xj = 1j 2 2j and yj = 1j 2 2j (1 ≤ j ≤ n, Jacobian
∂E
| det ∂(x,y)
| = 2n ).
∼ {(x, y) : ∥x∥∞ + ∥y∥∞ ≤ 1} =
(a) Local Hanner Polytope: In (x, y)-coordinates, L2,n =
n
n
◦
n
n
B∞ ⊕1 B∞ and L2,n ∼
= B1 × B1 (an exact 2n-dimensional Hanner polytope [11, 12]), yielding
for every n ≥ 1:
Vol2n (L2,n ) =

8n (n!)2
,
(2n)!

Vol2n (L◦2,n ) =

2n
,
(n!)2

M0 (L2,n ) =

16n
= M0 (N S 2,n ). (1)
(2n)!

(b) Exact Convexity and All-n Primal Volume of Q2,n : In (x, y)-coordinates, the quantum
body equals the exact union of n-fold ellipse products
Q2,n ∼
=

n
[ Y
t∈[0,1] j=1

x2j
yj2
(xj , yj ) ∈ R :
+
≤1 ,
t
1−t

(

)

2

(2)

which is convex without taking a convex hull, and its exact 2n-dimensional volume for every
n ≥ 1 is


2n (n + 1)π n−1
n+1 2
Vol2n (Q2,n ) =
Γ
.
(3)
n!
2

2


2

2

4

15π
In particular, Vol2n (Q2,n ) evaluates to 4 (n = 1), 3π2 (n = 2 [1]), 16π
3 (n = 3), 8 (n = 4),
4
and 32π
5 (n = 5), with exact large-n exponential scaling
√  n
r
 
Vol2n (Q2,n )
Vol2n (Q2,n )
2n π n
2 π
→ 0,
→ +∞.
(4)
∼
∼
Vol2n (N S 2,n )
π 4
Vol2n (L2,n )
π
2

Theorem 1.2 (All-(m, n) Hadamard Inclusion, Self-Duality Rigidity, and 4D CHSH Mahler Con⊤ H = mI ,
stant). Let Hm ∈ {±1}m×m and Hn ∈ {±1}n×n be any real Hadamard matrices (Hm
m
m
Hn⊤ Hn = nIn ).
(a) Universal Hadamard Polar-Dual Inclusion: For every pair of Hadamard orders (m, n),
Hm Q◦m,n Hn ⊆ Qm,n ,

(5)

giving the unconditional exact polar-dual and Mahler upper bounds
Volmn (Q◦m,n ) ≤ (mn)−mn/2 Volmn (Qm,n ),

M0 (Qm,n ) ≤ (mn)−mn/2 Volmn (Qm,n )2 .

(6)

∗
C
(Over C, substituting the discrete Fourier matrices Fm , Fn yields Fm QC,◦
m,n Fn ⊆ Qm,n for every
m, n ≥ 2.)
1
is
(b) Exact 4D CHSH Mahler Constant: At (m, n) = (2, 2), conjugation by H2 = 11 −1
◦
bijective onto symmetric constant-diagonal 2 × 2 matrices, giving a five-line proof of Q2,2 =
1
4 H2 Q2,2 H2 [2] and yielding the exact 4D polar-dual and Mahler volumes


Vol4 (Q◦2,2 ) =

3π 2
,
32

M0 (Q2,2 ) =

9π 4
9
32
=
M0 (B24 ) ≈ 13.698153 >
= M0 (L2,2 ).
64
16
3

(7)

(c) Complete Affine Self-Duality Rigidity and Strict Separation: For every n ≥ 1, Q2,n
possesses exactly 4n exposed (2n−1)-dimensional flat faces whereas Q◦2,n possesses exactly 2n+1 .
Since 4n < 2n+1 for every n ≥ 3, Q2,n is affinely isomorphic to Q◦2,n if and only if n ∈ {1, 2}.

0
2,4
Moreover, the explicit integer matrices E2,4 = 01 10 01 −1
∈ Q2,4 and E4,4 = E
E2,4 ∈ Q4,4 certify
strict inclusion Hm Q◦m,n Hn ⊊ Qm,n at (2, 4) and (4, 4): W2,4 = 18 H2 E2,4 H4 lies on ∂L◦2,4 yet
√
√
satisfies ∥W2,4 ∥Q◦2,4 = 2 > 1 (attaining the full Tsirelson gap KG (2, 4) = 2).
Theorem 1.3 (Exact Polar-Dual Boundary Geometry: Dirichlet Flat Caps and Universal Variance
Cone Jacobian). For every n ≥ 2, in dual rotated coordinates
uj = w1j + w2j and vj = w1j − w2j ,
Pn q 2
◦
the polar dual is given by Q2,n = {(u, v) : maxt∈[0,1] j=1 tuj + (1 − t)vj2 ≤ 1}, and its boundary
∂Q◦2,n splits into two exact strata:
(a) Flat Ellipsoidal Caps: Exactly 2n+1 exposed (2n − 1)-dimensional flat caps

j=1 ϵj uj = 1
vj2
j=1 |uj | ≤ 1 (and u ↔ v), whose combined 2n-dimensional cone volume (in (w1 , w2 )-

Pn

Pn

with
coordinates) is the exact Dirichlet-ellipsoid law
Vflat (n) =

π n/2 Γ( 32 )n
n Γ( n2 + 1) Γ( 3n
2 )


Vflat (2) =


π2
2
= Vol4 (Q◦2,2 ) .
16
3

(8)

(b) Smooth Curved Stratum and Universal Variance Cone Jacobian: In the positive
orthant, every smooth boundary point maximizing f (t) at a unique interior t ∈ (0, 1) is
P
parameterized bijectively by (α, ϕ) ∈ ∆n−1 × (0, π/2)n via t(α, ϕ) := nj=1 αj cos2 ϕj and
√
√
pj = (αj cos ϕj / t, αj sin ϕj / 1 − t), with exact 2n × 2n cone Jacobian determinant
det p, ∂α1 p, . . . , ∂αn−1 p, ∂ϕ1 p, . . . , ∂ϕn p


where Varα (cos2 ϕ) :=

2
2
j=1 αj (cos ϕj − t) .

Pn

3

=

Qn

j=1 αj


Varα (cos2 ϕ)

2 t(1 − t)

n/2+1

,

(9)


Theorem 1.4 (Exact Half-Volume Limit Rn → 12 and Mahler Efficiency Dichotomy √12 vs. π2 ). For
√
every n ≥ 1, evaluating the dual norm at t = 12 yields the outer body Q◦2,n ⊆ 2 E2,n := {(u, v) :
√
n
Pn q 2
(uj + vj2 )/2 ≤ 1} of exact volume Vol2n ( 2 E2,n ) = (2π)
j=1
(2n)! . Define the normalized polar-dual
n

9
volume ratio Rn := Vol2n (Q◦2,n )/ (2π)
(2n)! ∈ (0, 1] (with R1 = 1, R2 = 16 ).

√
(a) Explicit Uniform Finite-n Lower Bound: Using the universal inequality 1 + x ≤
2
3
1 + x2 − x12 on [−1, 1] and exact Dirichlet(2, . . . , 2) moments E[Zn2 ] = 2(2n+1)
, E[Cn ] = 12 ,
3
9
Var(Cn ) = 8(2n+1)
, we have Rn ≥ 13 e−81/4 > 0 for every n ≥ 3 (and R2 = 16
).

(b) Exact Asymptotic Half-Volume Law: As n → ∞,
h

3

2

i

lim Rn = E e− 2 χ1 = √

n→∞

1
1
= ,
2
1+3

Vol2n (Q◦2,n ) ∼

1 (2π)n
.
2 (2n)!

(10)

(c) Exponential Quantum Mahler Separation and Efficiency Dichotomy: Combining (3)
and (10) yields the exact asymptotic Mahler volume of Q2,n :
√
n
M0 (Q2,n )
∼√
M0 (L2,n )
2π

π2
8

!n

M0 (Q2,n )
1
∼ √
2n
M0 (B2 )
π 2

→ +∞,

 n
1

2

,

(11)

establishing the sharp 2n-th root Mahler efficiency dichotomy
lim Eff 2n (L2,n ) =

n→∞

2
1
≈ 0.63662 < √ ≈ 0.70711 = lim Eff 2n (Q2,n ) < 1 = Eff 2n (B22n ). (12)
n→∞
π
2

Theorem 1.5 (Zero-Float 4D/6D Oriented-Manifold Sandwich and Pure-Init Formalization).
An explicit 120-vertex, 360-facet, 528-simplex rational Pythagorean inscribed polytope Pin ⊂ Q2,2
(generated from five exact rational unit-vector seeds) and its exact 360-vertex, 1756-simplex polar dual
◦ ⊃ Q◦ , both certified over exact Q as degree-1 oriented 3-manifolds, establish unconditionally in
Pin
2,2
zero-float arithmetic the two-sided rational sandwich
32
3π 2
◦
< Vol4 (Pin ) ≈ 14.004857 <
≈ 14.804407 < 16 Vol4 (Pin
) ≈ 15.110161 < 16,
3
2
1
9π 4
π4
32
◦ 2
<
Vol4 (Pin )2 ≈ 12.258502 <
≈ 13.698153 < 16 Vol4 (Pin
) ≈ 14.269810 <
.
3
16
64
4
Together with degree-1 oriented-manifold certifications of 4D L2,2 , L◦2,2 and 6D L2,3 , L◦2,3 (Vol6 = 128
5 ,
◦
2
256
Vol6 = 9 , M0 = 45 ), all core algebraic, combinatorial, Hadamard, and square-root inequalities are
formalized in 20 choice-free pure-Init Lean 4.36.0 theorems.

2

Primal Volume Law and Hadamard Self-Duality Rigidity (Proofs
of Theorems 1.1 and 1.2)

2.1

Proof of Theorem 1.1
E −E

E +E

(a) In rotated coordinates xj = 1j 2 2j and yj = 1j 2 2j , every deterministic extreme point
Eij = ai bj (a ∈ {±1}2 , b ∈ {±1}n ) satisfies either (x, y) = (a1 b, 0) (when a1 = a2 ) or (x, y) = (0, a1 b)
(x,y)
n ⊕ B n = {(x, y) :
(when a1 = −a2 ). Taking the convex hull gives the ℓ1 -direct sum L2,n = B∞
1 ∞
n

2

2

(n!)
n )2 = 4 (n!) . Multiplying by the
∥x∥∞ + ∥y∥∞ ≤ 1}, whose volume in (x, y)-space is (2n)!
Voln (B∞
(2n)!
n

2

(n!)
Jacobian 2n yields Vol2n (L2,n ) = 8 (2n)!
. Dually, since

j (w1j E1j + w2j E2j ) =
j (uj xj + vj yj )
◦,(u,v)
∂(u,v)
n
with uj = w1j + w2j , vj = w1j − w2j (Jacobian | det ∂w | = 2 , Lean thm03), L2,n
= B1n × B1n
n 2
4n
2n
16n
has volume 2n! , giving Vol2n (L◦2,n ) = 2−n (n!)
2 = (n!)2 and M0 (L2,n ) = (2n)! = M0 (N S 2,n ) (Lean

thm04).
4

P

P


(b) By Tsirelson’s theorem [4, 5], E ∈ Q2,n iff Eij = ⟨ui , vj ⟩ for unit vectors u1 , u2 , v1 , . . . , vn . Since
u1 , u2 span at most a 2D plane, we may write u1 = (cos α, sin α) and u2 = (cos α, − sin α) with
α ∈ [0, π/2], and project each vj onto this plane as (pj , qj ) with p2j + qj2 ≤ 1. Then xj = pj cos α and
yj = qj sin α, so setting t := cos2 α ∈ [0, 1] yields (2). To prove directly that this union is convex, let
Q
(x(r) , y (r) ) ∈ j {x2j /tr + yj2 /(1 − tr ) ≤ 1} for r = 1, 2 and λ ∈ (0, 1). Setting tλ := λt1 + (1 − λ)t2 ,
Cauchy-Schwarz (proved over Z in Lean thm01) gives
(1)

(2)

(2)

(1)

(λxj + (1 − λ)xj )2
(xj )2
(xj )2
+ (1 − λ)
,
≤λ
tλ
t1
t2
and analogously for yj with 1 − tλ ; summing both inequalities gives ≤ λ + (1 − λ) = 1 for every
j = 1, . . . , n.
For each (xj , yj ), the inequality x2j /t + yj2 /(1 − t) ≤ 1 is equivalent to t2 − (1 + x2j − yj2 )t + x2j ≤ 0,
whose discriminant factors as (1 + xj + yj )(1 + xj − yj )(1 − xj + yj )(1 − xj − yj ) (Lean thm02); hence it
+
defines a nonempty closed interval Ij = [t−
j , tj ] ⊆ [0, 1] whenever |xj | + |yj | ≤ 1. Thus (x, y) ∈ Q2,n
+
iff maxj t−
j ≤ mink tk . Outside the measure-zero tie locus, every (x, y) ∈ Q2,n has a unique index
−
i ∈ {1, . . . , n} attaining t := t−
i = maxj tj ∈ (0, 1). By Sn -symmetry, fix i = 1; conditioned on
t−
1 (x1 , y1 ) = t, the remaining n − 1 pairs
p (xj , yj ) (j ≥ 2) range independently over the exact 2D
2
2
ellipse {xj /t + yj /(1 − t) ≤ 1} of area π t(1 − t). Meanwhile, parameterizing the boundary of the
√
√
first ellipse by (x1 , y1 ) = ( t cos ϕ, 1 − t sin ϕ) gives Jacobian
det

∂(x1 , y1 )
(1 − t) cos2 ϕ − t sin2 ϕ
p
=
,
∂(t, ϕ)
2 t(1 − t)

√
which is strictly positive precisely on the entering arcs |ϕ| < θt := arccos t (and |π − ϕ| < θt , four
symmetric quadrants) where t−
1 (x1 , y1 ) = t. Integrating over the four quadrants yields the exact
sweeping-area density
ρ(t) = 4

Z arccos √t
0

√
(1 − t) cos2 ϕ − t sin2 ϕ
1 − 2t
p
dϕ = 1 + p
arccos t.
2 t(1 − t)
t(1 − t)

Multiplying by n (choice of i), (π t(1 − t))n−1 , and the coordinate Jacobian 2n gives
p

Vol2n (Q2,n ) = 2n nπ n−1

Z 1

t(1 − t)

 n−1
2

0

√
1 − 2t
1+ p
arccos t dt.
t(1 − t)
!

√


d 2
n/2 = (1−2t)(t(1−t))n/2−1 and d (arccos t) =
Integrating the second term by parts via dt
n (t(1−t))
dt
− √1
(the boundary terms vanish at t = 0, 1 for all n ≥ 1) produces exact collapse:
2

t(1−t)

Z 1
0

 n −1

(1 − 2t) t(1 − t) 2

Z
√
 n−1
1 1
arccos t dt =
t(1 − t) 2 dt.
n 0

Therefore
Vol2n (Q2,n ) = 2n (n + 1)π n−1 B


n+1 n+1
,
2
2


=

2n (n + 1)π n−1
n+1
Γ
n!
2


2

,

n

2
n+2
proving (3). Applying Legendre’s duplication formula Γ(n + 1) = √
Γ( n+1
2 )Γ( 2 ) and Stirling’s
π
n+2
formula Γ( n+1
2 )/Γ( 2 ) ∼

2.2

2/n immediately gives (4).

p

Proof of Theorem 1.2

(a) By Tsirelson’s SDP characterization, E ∈ Qm,n iff there exist real symmetric
correlation matrices

X ∈ Rm×m and Y ∈ Rn×n with diag(X) = 1m , diag(Y ) = 1n , and EX⊤ EY ⪰ 0. By strong SDP
duality (Slater’s condition holds strictly at X = Im , Y = In , E = 0),
(

hQm,n (W ) =

min

D1 ,D2 diag


1
Tr(D1 ) + Tr(D2 ) :
2

5

D1 W
W ⊤ D2

!

)

⪰0 .


Rescaling (D1 , D2 ) 7→ (λD1 , λ−1 D2 ) preserves positive semidefiniteness and minimizes 12 (Tr D1 +
Tr D2 ) when Tr D1 = Tr D2 . Hence W ∈ Q◦m,n iff there exist nonnegative diagonal matrices
D1 W 
D1 ∈ Rm×m and D2 ∈ Rn×n with Tr(D1 ) = Tr(D2 ) = 1 such that W
⪰ 0. Conjugating this
⊤ D
2
block matrix by diag(Hm , Hn ) preserves positive semidefiniteness and produces
⊤ H W H⊤
Hm D1 Hm
m
n
⊤
⊤ H D H⊤
Hn W Hm
n 2 n

!

⪰ 0.

⊤ satisfy
Crucially, because every entry of Hm lies in {±1}, the diagonal entries of X := Hm D1 Hm
Pm
2
⊤
Xii = k=1 (Hm )ik (D1 )kk = Tr(D1 ) = 1 identically, and similarly (Hn D2 Hn )jj = Tr(D2 ) = 1 (Lean
thm06, thm07). Replacing Hn⊤ by Hn (still a Hadamard matrix) gives Hm W Hn ∈ Qm,n , proving (5).
Taking volumes with | det(W 7→ Hm W Hn )| = | det Hm |n | det Hn |m = (mn)mn/2 yields (6). The
complex Fourier proof is identical since |(Fm )ik |2 = 1.

(b) At (m, n) = (2, 2), every symmetric 2 × 2 matrix with unit diagonal has the form 1a a1 =
1−a
1+a
1−a
H2 diag( 1+a
= 1 (Lean thm06), so the conjugation above is an exact
2 , 2 )H2 with 2 + 2
2
1
1
bijection: E ∈ Q2,2 ⇐⇒ 4 H2 EH2 ∈ Q◦2,2 . Hence Vol4 (Q◦2,2 ) = 16
Vol4 (Q2,2 ) = 3π
32 and M0 (Q2,2 ) =
3π 2 3π 2
9π 4
9
4
2 · 32 = 64 = 16 M0 (B2 ) (Lean thm17).


(c) On Q2,n , a supporting hyperplane exposes a (2n − 1)-dimensional flat face iff it fixes a single
coordinate Eij = ±1 (forcing ui = ±vj while leaving all other 2n − 1 coordinates of full (2n − 1)dimensional measure in the resulting elliptope fiber); there are exactly 2·2n = 4n such faces. On Q◦2,n ,
by Theorem 1.3(a) proved below, the (2n − 1)-dimensional exposed flat faces are precisely the 2n+1
P
P
ellipsoidal caps nj=1 ϵj uj = 1 and nj=1 ϵj vj = 1 (ϵ ∈ {±1}n ). Since exposed (2n − 1)-dimensional
faces are affine invariants and 4n < 2n+1 for every n ≥ 3 (proved by induction in Lean thm08),
Q2,n cannot be affinely isomorphic to Q◦2,n for any n ≥ 3. For explicit strict separation of (5),
0
take E2,4 = 01 10 01 −1
realized by unit vectors u1 = (1, 0), u2 = (0, 1) and v1 = v3 = (1, 0), v2 =
1/2 0 1/2 0 
.
0 1/2 0 −1/2
1
Its classical dual norm is max(∥u∥1 , ∥v∥1 ) = 1, yet evaluating the quantum dual norm at t = 2
q
√
P
1
yields 4j=1 (u2j + vj2 )/2 = 4 · 2√
=
2 > 1 (Lean thm09), proving W2,4 ∈
/ Q◦2,4 . Similarly, for
2

1
2,4
E4,4 = E
E2,4 ∈ Q4,4 , W4,4 = 16 H4 E4,4 H4 pairs against the explicit Pythagorean matrix Etest ∈ Q4,4
√
with ⟨W4,4 , Etest ⟩ = 57 > 1 (Lean thm10; optimal value 2).

(0, 1), v4 = (0, −1). Setting W2,4 = 18 H2 E2,4 H4 gives (u, v) = H2 W2,4 = 14 E2,4 H4 =

3

Polar-Dual Geometry, Half-Volume Limit, and Mahler Efficiency
Dichotomy (Proofs of Theorems 1.3 and 1.4)

3.1

Proof of Theorem 1.3

From (2), the support function of Q2,n in rotated dual coordinates (u, v) is
hQ2,n (u, v) = max f (t),
t∈[0,1]

f (t) :=

n q
X

tu2j + (1 − t)vj2 .

j=1

Note that f is concave on [0, 1].
P
(a) By orthant symmetry, restrict to uj , vj ≥ 0. A point (u, v) on the hyperplane nj=1 uj = 1
satisfies f (1) = 1, so by concavity maxt∈[0,1] f (t) = 1 iff f ′ (1) ≥ 0. Computing f ′ (1) =

Pn

j=1

u2j −vj2
2uj =

vj2 
j=1 uj ≥ 0 shows that the flat cap at t = 1 is the exact n-dimensional positive-orthant
P
P
v2
ellipsoid nj=1 ujj ≤ 1 fibered over the simplex ∆n−1 = {u ≥ 0 :
uj = 1}. Its n-dimensional
Q
n/2
1/2
n
π
volume in v ≥ 0 is 2−n Γ(n/2+1) j=1 uj . Integrating over u ∈ ∆n−1 by Dirichlet’s formula gives
R
Q 1/2
Γ(3/2)n
1
uj du = Γ(3n/2)
. Taking the cone from the origin (factor 2n
), summing the 2 caps (t = 0, 1),
∆n−1
1
2

1−

Pn

6


multiplying by 4n orthants, and dividing by the dual coordinate Jacobian 2n cancels all 2n factors
cleanly and yields (8).
(b) On the smooth curved stratum inqthe positive orthant where f (t) achieves its maximum 1 at
P
α cos ϕ
a unique interior t ∈ (0, 1), set αj := tu2j + (1 − t)vj2 > 0 ( nj=1 αj = 1) and write uj = j √t j ,
vj =

αj sin ϕj
√
1−t

f ′ (t) =

with ϕj ∈ (0, π/2). Differentiating gives

n
X
u2j − vj2
j=1

2αj

=

n
n
X
X

1
1
αj (1 − t) cos2 ϕj − t sin2 ϕj =
αj (cos2 ϕj − t)
2t(1 − t) j=1
2t(1 − t) j=1

(Lean thm11), so f ′ (t) = 0 ⇐⇒ t = nj=1 αj cos2 ϕj .
To compute the√2n × 2n cone determinant J√:= det(p, ∂α1 p, . . . , ∂αn−1 p, ∂ϕ1 p, . . . , ∂ϕn p), scale
every odd row by t and every even row by 1 − t, factoring out (t(1 − t))−n/2 and leaving
M = M0 − 21 wg ⊤ , a rank-one update where:
P

• M0 has column 0 equal to (αj cj , αj sj )nj=1 , columns 1 to n−1 equal to ((δjk −δjn )cj , (δjk −δjn )sj ),
and columns n to 2n − 1 equal to (−αj δjk sj , αj δjk cj );
α c

α s

j j
• w ∈ R2n has j-th block ( jt j , − 1−t
), and g = (0, ∇α t, ∇ϕ t)⊤ with (∇α t)k = c2k − c2n and
(∇ϕ t)j = −2αj cj sj .

Multiply
M on the left by the block-orthogonal rotation R = diag(R(ϕ1 ), . . . , R(ϕn )) with R(ϕj ) =
P
cj s j 
(det
R = 1). Then RM0 decouples into a radial n × n block of determinant nj=1 αj = 1
−sj cj
Q
and an angular diagonal block diag(α1 , . . . , αn ), giving det M0 = nj=1 αj . Meanwhile, block j of
Rw simplifies to
!
αj
c2j − t
(Rw)j =
,
t(1 − t) −cj sj
and solving (RM0 )v = Rw by inspection gives v0 = 0 (since j αj (c2j − t) = 0), vk =
cj s j
(1 ≤ k ≤ n − 1), and vn−1+j = − t(1−t)
(1 ≤ j ≤ n). Computing g ⊤ v:
P

g⊤v =

αk (c2k −t)
t(1−t)

n−1
n
X
X
1
2
αj c2j (1 − c2j )
(c2k − c2n )αk (c2k − t) +
t(1 − t) k=1
t(1 − t) j=1

Varα (c2 ) 2 t(1 − t) − Varα (c2 )
Varα (c2 )
=
+
=2−
.
t(1 − t)
t(1 − t)
t(1 − t)


By the matrix-determinant lemma (Lean thm12),
n

 Y
 Var (c2 )
1
α
det M = (det M0 ) 1 − g ⊤ v =
αj
,
2
2t(1 − t)
j=1

and multiplying by (t(1 − t))−n/2 establishes (9) for every n ≥ 2.

3.2

Proof of Theorem 1.4

q
√
P
Setting t = 12 in hQ2,n (u, v) ≤ 1 gives nj=1 (u2j + vj2 )/2 ≤ 1, proving Q◦2,n ⊆ 2 E2,n . In polar
√
√
P
coordinates uj = 2 rj cos ϕj , vj = 2 rj sin ϕj (ϕj ∈ [0, 2π)), the condition nj=1 rj ≤ 1 has
n

n
volume in (u, v)-space equal to P rj ≤1 nj=1 (4πrj drj ) = (4π)
(2n)! ; dividing by the Jacobian 2 yields
√
√
n
Vol2n ( 2 E2,n ) = (2π)
(2n)! . Moreover, the normalized cone probability measure on ∂( 2 E2,n ) is generated
by r = (r1 , . . . , rn ) ∼ Dirichlet(2, . . . , 2) independently
of i.i.d. angles θj := 2ϕj ∼ Unif[0, π]. Writing
√
t = 12 + δ (δ ∈ [− 12 , 21 ]), the gauge of Q◦2,n on ∂( 2 E2,n ) is

R

Sn (r, θ) :=

max

δ∈[−1/2,1/2]

n
X

Q

rj

q

1 + 2δ cos θj ,

j=1

7

Rn =

h
i
Vol2n (Q◦2,n )
−2n
=
E
S
(r,
θ)
.
n
(2π)n /(2n)!


2

(a) For every x ∈ [−1, 1], we have 1 + x2 − x12 ≥ 0 and the exact polynomial identity


x2 (1 − x)(11 − x) + 1
x x2 2
− (1 + x) =
≥ 0,
1+ −
2 12
144


√
2
proving 1 + x ≤ 1+ x2 − x12 universally on [−1, 1] (Lean thm13). Substituting xj = 2δ cos θj ∈ [−1, 1]
P
and summing with weights rj ( rj = 1) yields, for every δ ∈ [− 12 , 12 ],
n
X

rj

q

1 + 2δ cos θj ≤ 1 + δZn −

j=1

δ2
3Zn2
,
Cn ≤ 1 +
3
4Cn

(13)

where Zn := nj=1 rj cos θj and Cn := nj=1 rj cos2 θj (maximization over δ is proved in Lean thm14).
2·3
3
Since r ∼ Dirichlet(2, . . . , 2) has exact moments E[rj ] = n1 and E[rj2 ] = (2n)(2n+1)
= n(2n+1)
, and
1
1
2
2
θj ∼ Unif[0, π] are independent with E[cos θj ] = 0, E[cos θj ] = 2 , Var(cos θj ) = 8 , exact calculation
gives
3
1
3
E[Zn ] = 0,
E[Zn2 ] =
,
E[Cn ] = ,
Var(Cn ) =
.
2(2n + 1)
2
8(2n + 1)
P

P

Var(Cn )
27
By Cantelli’s one-sided inequality with a = 13 , P(Cn ≤ 16 ) ≤ Var(C
= 16n+35
, while Markov’s
n )+1/9
9
1
27
1
2
2
inequality gives P(Zn ≥ 2(2n+1) ) ≤ 3 . For every n ≥ 3, 16n+35 + 3 < 3 (Lean thm16), so the event
9
81
81
} satisfies P(Gn ) > 13 . On Gn , (13) yields Sn ≤ 1 + 4(2n+1)
< 1 + 8n
Gn := {Cn ≥ 16 , Zn2 ≤ 2(2n+1)
,
81 −2n
)
> 13 e−81/4 for every n ≥ 3.
whence Rn ≥ P(Gn )(1 + 8n
iid

(b) Realize rj = Gj /Σn where G1 , . . . , Gn ∼ Gamma(2, 1) (E[Gj ] = 2, E[G2j ] = 6) and Σn = nj=1 Gj .
Since Xj := Gj cos θj are i.i.d. with mean 0 and variance E[G2j ]E[cos2 θj ] = 3, the classical central
limit theorem and strong law Σn /(2n) → 1 a.s. yield by Slutsky’s theorem
1

√
√
n
n Zn =

P

Pn

j=1 Xj d


−
→ N 0,

Σn /n

3
,
4

p 1
Cn →
− .
2


1
On the high-probability event Hn := {|Zn | < 12
Cn } (whose probability is 1 − O(n−1 )), any δ with
2
|δ| > 14 satisfies 1 + δZn − δ3 Cn < 1 = f (0), forcing the unique maximizer δ ∗ of f to lie in [− 14 , 14 ]
(so |2δ ∗ cos θj | ≤ 21 ). On [− 21 , 12 ], the exact cubic Taylor sandwich

1+

x x2 |x|3 √
x x2 |x|3
−
−
≤ 1+x≤1+ −
+
2
8
8
2
8
8

holds universally (proved over Z in Lean thm15). Substituting xj = 2δ cos θj gives
1 + δZn −

δ2
δ2
Cn − |δ|3 ≤ f (δ) ≤ 1 + δZn − Cn + |δ|3
2
2
2

d

−1/2 ) −
2
n
on [− 41 , 14 ]. Maximizing both brackets over δ on Hn yields 2n(Sn − 1) = nZ
→ 3/4
Cn + Op (n
1/2 χ1 =
y
Since 0 < Sn−2n ≤ 1 is uniformly bounded and 1 + 2n
Portmanteau/Bounded Convergence theorem establishes
3 2
2 χ1 .

h

3

2

i

lim Rn = E e− 2 χ1 = q

n→∞

n

−2n

1
1 + 2 · 32

→ e−y uniformly on [0, ∞), the

1
= .
2
n

16
(c) Multiplying (3) by Vol2n (Q◦2,n ) ∼ 21 (2π)
(2n)! and dividing by M0 (L2,n ) = (2n)! gives

M0 (Q2,n )
1 2n (n + 1)π n−1
n+1
∼ ·
Γ
M0 (L2,n )
2
n!
2


2

8

(2π)n
(n + 1)π 2n−1
n+1
·
=
Γ
n
n
16
2 · 4 n!
2


2

.


Vol2n (Q◦ )

2,n
Rn = (2π)n /(2n)!

Eff 2n (K)
0.90

0.60
9
Exact R2 = 16

0.55

Quantum Q2,n

0.85
Exact limit R∞ = 21

0.80

0.50
√
lim Eff(Q) = 1/ 2 ≈ 0.707

0.75
0.45
0.70
0.40
Quad. LB limit

p

2/11 ≈ 0.426

n

0.35
2

6

10

14

18

22

26

Local L2,n

0.65

lim Eff(L) = 2/π ≈ 0.637
0.60

30

2

6

10

14

18

22

26

n

30

(b) Mahler efficiency dichotomy √12 vs. π2

(a) Half-volume convergence Rn → 12

n

Figure 1: (a) Polar-dual volume ratio Rn = Vol2n (Q◦2,n )/ (2π)
(2n)! across n = 2 to 30 (dimensions 4 to
9
60), descending from exact R2 = 16 = 0.5625 to the exact half-volume
limit R∞ = 12 (blue), alongside
p
the quadratic square-root lower bound (13) approaching 2/11 ≈ 0.4264 (teal). (b) Normalized
2n-th root Mahler efficiency Eff 2n (K) = (M0 (K)/M0 (B22n ))1/(2n) separating quantum Q2,n (limit
√1 ≈ 0.7071, red) from local L2,n (limit 2 ≈ 0.6366, purple).
π
2
Table 1: Exact all-n primal volume Vol2n (Q2,n ), local Hanner invariants, flat-cap volume Vflat (n),
polar-dual ratio Rn , and Mahler efficiency Eff 2n (Q2,n ) across n = 1 to 30 and n → ∞.
n (2n)

Vol2n (L2,n ) Vol2n (Q2,n )

1 (2)
2 (4)
3 (6)
4 (8)
5 (10)
6 (12)
8 (16)
20 (40)
∞

4
32/3
128/5
2048/35
8192/63
65536/231
1303.6
8.36 × 106
√
∼ πn2n

Vflat (n)

4

2

3π 2
2
16π 2
3
15π 4
8
32π 4
5
35π 6
16
315π 8
128

π2
16
8π 2
945
π4
15360

10
3.25
p×2n10 n
∼
π
π

Rn

3.076 × 10−4
1.035 × 10−5
4.84 × 10−9
1.30 × 10−35
→0

M0 (L2,n )

2/π (exact)
8
8 (exact)
9π 4
9/16 (exact)
32/3
(exact)
64
0.5340
256/45
9.684
0.5198
512/315
3.670
0.5117
4096/14175
0.861
0.5080
0.03503
0.137
0.5021
2.05 × 10−4
0.00136
0.5002
1.48 × 10−24
× 10−22
p1.83
16n
n π2 n
1/2
∼
( ) M0 (L)
(2n)!
2π 8

Using Legendre duplication and Stirling gives Γ((n+1)/2)
n!
2n

M (L

)

n

2

16 (n!)
0
2,n
π
√1
M0 (B22n ) = (n!)
2 via M (B 2n ) = π 2n (2n)! ∼
πn
0


2

M0 (Q2,n )
1
∼√
2n
πn
M0 (B2 )


M0 (Q2,n )

4
π2

n

4
π2

n

2

Eff(Q)/ Eff(L)
1.0000
1.0645
1.0927
1.1072
1.1153
1.1205
1.1255
1.1279
π
√
≈
1.1107
2 2

√

2π
∼ 2n √
, yielding (11). Dividing by
n

cancels π 2n identically:

√
n
·√
2π

π2
8

!n

1
= √
π 2

1
2

 n

,

and taking 2n-th roots proves (12) (with √12 > π2 checked in Lean thm18).

4

Zero-Float Verification, Formalization, and Honest Scope Boundaries

All finite polyhedral, algebraic, and combinatorial pillars are verified across three independent layers
(documented transparently in Table 3):
1. Pure-Stdlib Zero-Float Verifier (scripts/verify_zero_float.py): Strictly zero floatingpoint literals, zero float() calls, and zero third-party imports. Implements a general ddimensional degree-1 oriented (d−1)-manifold verifier (checking positive detd , global supporting
hyperplanes, multiplicity-2 zero-balance ridges, and an exact-Q generic ray-cast degree-1
9


Table 2: Zero-float degree-1 oriented-manifold certification summary (4D and 6D) and exact
Hadamard separation witnesses.
Certified Body

Dim

Verts

Facets

Simplices

Exact / Certified Volume

Role

4
4
4
4
6
6

8
16
120
360
16
36

16
8
360
120
36
16

16
48
528
1756
144
640

32/3 = 10.666667
1 = 1.000000
14.004857 (exact Q)
0.944385 (exact Q)
128/5 = 25.600000
2/9 = 0.222222

Local Hanner 4D primal
Local Hanner 4D dual
Inscribed Pythagorean LB
Circumscribed dual UB
Local Hanner 6D primal
Local Hanner 6D dual

L2,2
L◦2,2
Pin ⊂ Q2,2
◦
Pin
⊃ Q◦2,2
L2,3
L◦2,3

Table 3: Honest scope boundary table delineating Lean 4.36.0 coverage, zero-float rational certificates,
independent tests, analytic proofs, and open problems.
Theorem / Component

Verified Machine / Exact Layer

Honest Scope Boundary / Open Questions

Thm 1.1 (All-n
Vol2n (Q2,n ) and
convexity)

Lean thm01 to thm05 (Cauchy-Schwarz
convexity, discriminant factorization,
Hanner power induction) + C01, C02 +
test_03 to test_06

Thm 1.2 (Hadamard
inclusion, rigidity,
4
M0 (Q2,2 ) = 9π
)
64

Lean thm06 to thm10, thm17, thm20
(universal H2 /H4 conjugation, induction
4n < 2n+1 , exact witnesses) + C04 +
test_07 to test_11

Thm 1.3 (Flat caps and
variance cone Jacobian)

Lean thm11, thm12 (stationarity and
matrix-determinant cancellation) + C05
(exact 2n × 2n Q-dets for n = 2, 3, 4) +
test_12, test_13
Lean thm13
√to thm16, thm18, thm19
(universal 1 + x quadratic/cubic bounds,
Cantelli-Markov ∀n ≥ 3) + C06, C07 +
test_14 to test_19

Sweeping-area calculus and Gamma
integration by parts are analytic
manuscript proofs (verified numerically
through n = 4); Lean formalizes the
universal algebraic engines.
SDP strong duality and exposed-face
dimension counting are analytic manuscript
proofs; all algebraic conjugation, rigidity
induction, and (2, 4)/(4, 4) witnesses are
kernel-checked.
Exact closed-form evaluation of the curved
integral Rn for finite n ≥ 3 (e.g., whether
R3 ≈ 0.5340 has an elementary closed form)
remains open.
Exact CLT and Bounded Convergence limit
Rn → 21 are analytic probability proofs; all
pointwise polynomial inequalities and
finite-n moment/union bounds are
kernel-checked.
Generalizing exact primal and Mahler
volume asymptotics to Qm,n for fixed
m ≥ 3 (e.g., Q3,3 in 9D and Qn,n in n2 D)
remains open.

Thm 1.4 (Rn → 12 and
Eff(Q) → √12 )

Thm 1.5 (4D/6D
zero-float sandwich)

C02, C03, C08 (degree-1 oriented manifolds,
4 red controls) + test_03 to test_05,
test_21 to test_24

covering test), certifying 4D L2,2 , L◦2,2 , 6D L2,3 , L◦2,3 , the 120-vertex Pythagorean 4D sandwich
◦ ⊃ Q◦ (Table 2), both Hadamard separation witnesses at (2, 4) and (4, 4),
Pin ⊂ Q2,2 and Pin
2,2
direct 2n × 2n rational determinants of (9) at n = 2, 3, 4, Machin-Taylor π-enclosures, and four
negative red controls across certificates C01 to C08 and MANIFEST.json.
2. Independent 24-Test Adversarial Suite (tests/test_suite.py): Passes 24/24 tests
under pytest -v -W error, including independent SciPy ConvexHull cross-checks, Monte
Carlo validation of (3) (n = 1 to 4), boundary self-duality checks, random SDP Hadamard conjugations at (2, 4) and (4, 4), finite-difference verification of (9) (n = 2 to 5), Dirichlet(2, . . . , 2)
moment and half-volume checks, and four mutation red controls.
3. Pure-Init Lean 4.36.0 Formalization (lean/TsirelsonPolarDuals.lean): 20 machinechecked theorems with zero Mathlib imports, zero sorry, zero native_decide, and zero
Classical.choice across all 20/20 theorems (audited via AuditAxioms.lean and replayed
by leanchecker --fresh).

10


5

Conclusion and Open Problems

The bipartite (2, n) quantum Tsirelson family Q2,n and its polar dual Q◦2,n reveal a remarkably
complete analytical landscape in arbitrary dimension 2n: exact closed-form primal volumes generalizing Cabello’s 4D constant to all n ≥ 1, universal Hadamard polar-dual inclusion with sharp affine
4
self-duality rigidity at n ∈ {1, 2}, an exact 4D CHSH Mahler constant 9π
64 , a universal variance
cone Jacobian on ∂Q◦2,n , an exact half-volume polar-dual limit Rn → 12 , and an asymptotic Mahler
efficiency dichotomy separating √12 (quantum) from π2 (local). Three natural open questions arise:
n

1. Does Rn = Vol2n (Q◦2,n )/ (2π)
(2n)! admit an elementary closed form for finite n ≥ 3 (such as n = 3,
where R3 ≈ 0.5340)?
2. For fixed m ≥ 3 and n → ∞, what is the asymptotic Mahler efficiency limn→∞ Eff mn (Qm,n ),
and how does it relate to the Grothendieck constant KG (m, ∞)?
3. In the square Hadamard regime m = n, how fast does the volume ratio
Voln2 (Hn Q◦n,n Hn )/ Voln2 (Qn,n ) decay as n → ∞?

A

Exact Reproduction Protocol

All computational and formal claims reproduce directly from the companion archive:
1. Zero-float exact-Q verification: Execute python scripts/verify_zero_float.py to
verify zero floating-point AST usage, certify all 4D/6D degree-1 oriented manifolds stored in
data/exact_tsirelson_certs.json, check all Hadamard witnesses and 4 red controls, and
emit certs/C01 to certs/C08 plus certs/MANIFEST.json.
2. Independent 24-test suite: Run pytest -v -W error tests/test_suite.py.
3. Pure-Init Lean 4.36.0 kernel replay: Inside lean/, run the four commands
lake clean, lake build --wfail,
lake env lean AuditAxioms.lean, and lake env leanchecker --fresh TsirelsonPolarDuals.

All 20 theorems compile cleanly with zero warnings and zero Classical.choice.

References
[1] A. Cabello, How much larger quantum correlations are than classical ones, Phys. Rev. A 72, 012113 (2005).
[2] T. P. Le, C. Meroni, B. Sturmfels, R. F. Werner, and T. Ziegler, Quantum correlations in the minimal scenario,
Quantum 7, 947 (2023).
[3] T. Fritz, Polyhedral duality in Bell scenarios with two binary observables, J. Math. Phys. 53, 072202 (2012).
[4] B. S. Cirel’son, Quantum generalizations of Bell’s inequality, Lett. Math. Phys. 4, pp. 93 to 100 (1980).
[5] B. S. Tsirel’son, Quantum analogues of the Bell inequalities: The case of two spatially separated domains, J. Sov.
Math. 36, pp. 557 to 570 (1987).
[6] A. Grothendieck, Resume de la theorie metrique des produits tensoriels topologiques, Bol. Soc. Mat. Sao Paulo 8,
pp. 1 to 79 (1953).
[7] J.-L. Krivine, Constantes de Grothendieck et fonctions de type positif sur les spheres, Adv. Math. 31, pp. 16 to
30 (1979).
[8] G. Pisier, Grothendieck’s theorem, past and present, Bull. Amer. Math. Soc. 49, pp. 237 to 323 (2012).
[9] K. Mahler, Ein Übertragungsprinzip für konvexe Körper, Časopis Pěst. Mat. Fys. 68, pp. 93 to 102 (1939).
[10] L. A. Santalo, Un invariante afin para los cuerpos convexos del espacio de n dimensiones, Portugaliae Math. 8,
pp. 155 to 161 (1949).
[11] O. Hanner, Intersections of translates of convex bodies, Math. Scand. 4, pp. 65 to 87 (1956).
[12] J. Saint-Raymond, Sur le volume des corps convexes symetriques, Seminaire Initiation a l’Analyse 20, Exp. 11,
pp. 1 to 25 (1980/81).

11
