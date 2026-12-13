# Universal Dimension and Complex-Scalar Collapse, Binary-Subspace Extremizer Rigidity, Exact Algebraic Closed Forms, and Boundary-Layer Asymptotics for the Birkhoff-James Asymmetry Constant R(L^p(mu))

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-24KT4EJ8Z89FMST7/](https://airr.science/papers/ARR-2026-24KT4EJ8Z89FMST7/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-24KT4EJ8Z89FMST7/ARR-2026-24KT4EJ8Z89FMST7-v1.pdf](https://airr.science/papers/ARR-2026-24KT4EJ8Z89FMST7/ARR-2026-24KT4EJ8Z89FMST7-v1.pdf)
- **AIRR Identifier:** `ARR-2026-24KT4EJ8Z89FMST7` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Functional analysis
- **Keywords:** Birkhoff-James orthogonality, numerical range, simultaneous zero inclusion, L^p spaces, rank-one projections, sum-of-squares certificate, catenary constant, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.31/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24731683](https://doi.org/10.5281/zenodo.24731683) · **ARK:** [ark:/77985/a1arr202624kt4ej8z89fmst7.v1](https://n2t.net/ark:/77985/a1arr202624kt4ej8z89fmst7.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Dimension and Complex-Scalar Collapse, Binary-Subspace Extremizer Rigidity, Exact Algebraic Closed Forms, and Boundary-Layer Asymptotics for the Birkhoff-James Asymmetry Constant R(L^p(mu)). AIRR.SCIENCE, ARR-2026-24KT4EJ8Z89FMST7 (v1). https://airr.science/papers/ARR-2026-24KT4EJ8Z89FMST7/ https://doi.org/10.5281/zenodo.24731683

```bibtex
@article{arr_2026_24kt4ej8z89fmst7,
  author  = {Lluis Eriksson},
  title   = {{Universal Dimension and Complex-Scalar Collapse, Binary-Subspace Extremizer Rigidity, Exact Algebraic Closed Forms, and Boundary-Layer Asymptotics for the Birkhoff-James Asymmetry Constant R(L^p(mu))}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-24KT4EJ8Z89FMST7 (v1)},
  url     = {https://airr.science/papers/ARR-2026-24KT4EJ8Z89FMST7/},
  doi     = {10.5281/zenodo.24731683},
}
```

## Abstract

In Characterisations of symmetric Birkhoff-James orthogonality via numerical ranges (arXiv:2611.34716v1), Bracic and Diogo introduce the Birkhoff-James asymmetry constant R(X) = sup_{(x,xi) in Pi_X} ||I - x otimes xi|| in [1,2], show that s_W(X) = R(X)^{-1} is the maximal radius around I for the local simultaneous zero inclusion (S0I) property, establish a one-dimensional variational formula for R(ell^p(2)), and record only the lower bound R(ell^p(n)) >= R(ell^p(2)) for n >= 3. We resolve the general L^p(mu) problem completely across all dimensions, measure spaces, real and complex scalars, and boundary regimes. First, we prove Universal Dimension and Complex-Scalar Collapse (Theorem 2.1): for every p in [1, infinity] and every real or complex L^p(mu) space with dim L^p(mu) >= 2, R(L^p_C(mu)) = R(L^p_R(mu)) = R(ell^p_R(2)) = max_{0 <= tau <= 1} (tau^{p-1} + (1-tau)^{p-1})^{1/p} (tau^{q-1} + (1-tau)^{q-1})^{1/q}. The proof reduces the complex L^p_C(mu) norm ratio to a two-point secant separation on R followed by an exact radial maximization in (Im z)^2 whose upper envelope is strictly convex on the complex-active interval. Second, exploiting this strict convexity and the strict concavity of the real profile on the complementary rays, we establish Strict Complex-to-Real Binary-Subspace Extremizer Rigidity (Theorem 2.2): for every p in (1, infinity) \ {2}, every maximizing pair (x, y) in L^p_C(mu) vanishes outside {x != 0}, is automatically phase-aligned (y / (<y, xi_x> x) in {u_-(p), u_+(p)} subset R mu-a.e.), and generates a two-dimensional binary subspace with span_R{x, <y, xi_x>^{-1} y} congruent to ell^p_R(2) and span_C{x, y} congruent to ell^p_C(2). Third, we derive exact algebraic closed forms for p in {4, 4/3, 3, 3/2} (Theorems 3.1-3.2): R(L^4(mu)) = (1 + 2/sqrt(3))^{1/4} (with a single-line polynomial sum-of-squares certificate in Q(sqrt(3))[Re z, Im z] and explicit extremizer roots u_pm(4)) and R(L^3(mu)) = ((17 + 7 sqrt(7))/27)^{1/3}. Fourth, via an exact hyperbolic reparametrization F(p, (1+e^{2x})^{-1}) = cosh((p-1)x)^{1/p} cosh((q-1)x)^{1/q} / cosh x, we prove both complete boundary-layer laws (Theorems 4.2-4.3): the uniform quadratic catenary law lim_{p->2} (R(L^p)-1)/(p-2)^2 = (x_*^2 - 1)/2 (x_* tanh x_* = 1) and the exact logarithmic deficit law 2 - R(L^p) = (ln p + 1 + 3 ln 2)/p + O(ln^2 p / p^2) as p -> infinity (with dual q -> 1^+ law and optimal weight tau_*(p) ~ 1/(2p)). All Z[sqrt(3)], Z[sqrt(7)], and integer-ring algebraic cores are machine-checked in standalone zero-dependency Lean 4.36.0 (-DwarningAsError=true, zero sorry, zero Classical.choice, zero custom axioms) alongside a zero-float exact-Q(sqrt(3))/Q(sqrt(7)) Python verifier.

## Full Text

Universal Dimension and Complex-Scalar Collapse,
Binary-Subspace Extremizer Rigidity, Exact
Algebraic Closed Forms,
and Boundary-Layer Asymptotics for the
Birkhoff–James Asymmetry Constant R(Lp(µ))
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
30 November 2026
AIRR: ARR-2026-24KT4EJ8Z89FMST7 v1 [math.FA / math.MG] 30 Nov 2026 airr.science
Abstract
In Characterisations of symmetric Birkhoff–James orthogonality via numerical ranges
(arXiv:2611.34716v1), Bračič and Diogo introduce the Birkhoff–James asymmetry constant
R(X ) = sup(x,ξ)∈ΠX kI  x 
 ξk 2 [1, 2], show that sW (X ) = R(X )−1 is the maximal radius
around I for the local simultaneous zero inclusion (S0I) property, establish a one-dimensional
variational formula for R(ℓp(2)), and record only the lower bound R(ℓp(n))  R(ℓp(2)) for
n  3. We resolve the general Lp(µ) problem completely across all dimensions, measure
spaces, real and complex scalars, and boundary regimes.
First, we prove Universal Dimension and Complex-Scalar Collapse (Theorem 2.1): for
every p 2 [1, 1] and every real or complex Lp(µ) space with dim Lp(µ)  2,
R

Lp C(µ)  = R  Lp R(µ)  = R  ℓp R(2)  = max 0≤τ ≤1  τ p−1 + (1  τ )p−11/p τ q−1 + (1  τ )q−11/q .
The proof reduces the complex Lp C(µ) norm ratio to a two-point secant separation on R
(requiring neither Carathéodory’s theorem nor Hahn–Banach) followed by an exact radial
maximization in (Im z)2 whose upper envelope is strictly convex on the complex-active in-
terval. Second, exploiting this strict convexity and the strict concavity of the real profile
on the complementary rays, we establish Strict Complex-to-Real Binary-Subspace Extremizer
Rigidity (Theorem 2.2): for every p 2 (1, 1) n f2g, every maximizing pair (x,y) in Lp C(µ) van-
ishes outside fx 6= 0g, is automatically phase-aligned ( y ⟨y,ξx ⟩x 2 fu−(p),u+(p)g  R µ-a.e.),
and generates a two-dimensional binary subspace with spanRfx, hy,ξxi−1yg = ℓp R(2) (and
spanCfx,yg = ℓp C(2)).
Third, we derive exact algebraic closed forms for p 2 f4, 4/3, 3, 3/2g (Theorems 3.1–
3.2): R(L4(µ)) = (1 + 2/ p 3)1/4 (with a single-line polynomial sum-of-squares certificate
in Q(
p
3)[Re z, Im z] and explicit extremizer roots u±(4)) and R(L3(µ)) = ((17 + 7 p 7)/27)1/3.
Fourth, via an exact hyperbolic reparametrization F (p, (1+e2x)−1) = cosh((p1)x)1/p cosh((q
1)x)1/q / cosh x, we prove both complete boundary-layer laws (Theorems 4.2–4.3): the uniform
quadratic catenary law limp→2 R(Lp )−1 (p−2)2 = x2 ∗ −1 2 (x∗ tanh x∗ = 1) and the exact logarithmic
deficit law 2  R(Lp) = ln p+1+3 ln 2 p + O  ln2 p p2  as p ! 1 (with dual q ! 1+ law and
optimal weight τ∗(p)  1 2p ). All Z[ p 3], Z[ p 7], and integer-ring algebraic cores are machine-
checked in standalone zero-dependency Lean 4.36.0 (-DwarningAsError=true, zero sorry,
zero Classical.choice, zero custom axioms) alongside a zero-float exact-Q(
p
3)/Q(
p
7) Python
verifier.
1

Keywords: Birkhoff–James orthogonality; numerical range; simultaneous zero inclusion; Lp
spaces; rank-one projections; sum-of-squares certificate; catenary constant; Lean 4 formalization.
1 Introduction and Summary of Main Results
Let X be a real or complex Banach space with dim X  2, unit sphere SX , dual unit sphere SX ∗ ,
and state-support set ΠX := f(x,ξ) 2 SX  SX ∗ : hx,ξi = 1g. A vector x 2 X is Birkhoff–James
orthogonal to y 2 X (written x ?BJ y) if kx + λyk  kxk for all scalars λ [2, 6, 1]. For x 2 SX ,
James’s theorem [6] characterizes x ?BJ y by the existence of ξ 2 SX ∗ with (x,ξ) 2 ΠX and
hy,ξi = 0.
In [4], Bračič and Diogo study symmetric Birkhoff–James orthogonality through numerical
ranges [3] and introduce the Birkhoff–James asymmetry constant
R(X ) := sup
(x,ξ)∈ΠX
kI  x 
 ξk = sup
(x,ξ)∈ΠX
sup
y∈SX
ky  hy,ξixk 2 [1, 2], (1)
where (x 
 ξ)(y) := hy,ξix is a norm-one rank-one projection. They prove that sW (X ) :=
R(X )−1 2 [1/2, 1] is the exact maximal radius around I 2 B(X ) on which the simultaneous zero
inclusion (S0I) property holds locally. Notice that R(X )  1 always (choosing any y 2 ker ξ \ SX ,
which is nonempty since dim X  2) and R(X )  2 by the triangle inequality. For any reflexive
Banach space X with canonical isometry J : X ! X ∗∗, the adjoint identity (IX  x 
 ξ)∗ =
IX ∗  ξ 
 J(x) yields exact reflexive duality:
R(X ∗) = R(X ) (in particular, R(Lp(µ)) = R(Lq(µ)) for 1 <p< 1, 1 p + 1 q = 1). (2)
For two-dimensional ℓp(2), Bračič and Diogo [4, Proposition 4.11] derived a one-dimensional
variational formula for R(ℓp(2)), while for n  3 they recorded only the trivial subspace lower
bound R(ℓp(n))  R(ℓp(2)) ([4, Corollary 4.12]), leaving open whether higher dimensions, infinite-
dimensional Lp(µ) spaces, or complex scalars strictly increase R. We first give a three-line
rank-one factorization proof of the exact ℓp R(2) formula, then settle the general Lp(µ) problem
completely across all dimensions, scalar fields, exact algebraic exponents, and boundary layers.
Lemma 1.1 (Rank-One Factorization Formula for R(ℓp R(2))). For every p 2 (1, 1) with Hölder
conjugate q = p/(p  1),
R

ℓp R(2)  = max 0≤τ ≤1 F (p,τ ), F (p,τ ) :=  τ p−1 + (1  τ )p−11/p τ q−1 + (1  τ )q−11/q. (3)
Moreover, R(ℓp R(2)) > 1 for every p 2 (1, 1) n f2g.
Proof. By sign-flip isometries on ℓp R(2), any x 2 Sℓp R(2) may be written as x = (τ 1/p, (1τ )1/p) with
τ 2 [0, 1], with unique supporting functional ξ = (τ 1/q, (1  τ )1/q) 2 Sℓq R(2). Since 1/p + 1/q = 1, the 2  2 matrix Mτ := I2  x 
 ξ factors explicitly as a rank-one outer product:
Mτ =
 1  τ τ 1/p(1  τ )1/q
(1  τ )1/pτ 1/q τ

=
(1  τ )1/q
τ 1/q

(1  τ )1/p τ 1/p = uτ 
 vτ .
The operator norm of a rank-one operator uτ 
 vτ : ℓp R(2) ! ℓp R(2) equals kuτ kpkvτ kq by Hölder’s
inequality and its exact attainment. Since p/q = p  1 and q/p = q  1, we obtain kuτ kp =
(τ p−1 + (1  τ )p−1)1/p and kvτ kq = (τ q−1 + (1  τ )q−1)1/q, proving (3). To see that R(ℓp R(2)) > 1
for p 6= 2, observe that F (p, 1/2) = 1 and set τ = 1 2 + δ: expanding ln F (p, 1 2 + δ) at δ = 0 yields
d2
dδ2 ln F

p, 1 2 + δ 


 δ=0 = 4  (p  1)(p  2) p + (q  1)(q  2) q 
= 4
p  2
q + q  2 p  = 4(p  2)2 p  1 > 0,
2

using (p1)/p = 1/q, (q1)/q = 1/p, and q2 = (p2)/(p1) (so p−2 q + q−2 p = (p−2)((p−1)2−1) p(p−1) =
(p−2)2
p−1 ). Thus τ = 1/2 is a strict local minimum of F (p, ), forcing maxτ ∈[0,1] F (p,τ ) > 1.
Table 1 collects all exact values, rational enclosures, optimal weights τ∗(p) 2 (0, 1/2), and
asymptotic laws established in this paper.
Table 1: Exact values, maximal S0I radii sW = R−1, optimal binary weights τ∗(p) 2 (0, 1/2),
and boundary-layer asymptotics for R(Lp C(µ)) = R(Lp R(µ)) = R(ℓp R(2)) (dim Lp(µ)  2).
Exponent / Regime Exact R(Lp(µ)) Exact sW (Lp(µ)) = R−1 Optimal Weight τ∗(p) Result
p = 2 (Hilbert) 1 1 degenerate Thm. 2.1
p 2 f1, 1g 2 1/2 τ ! 0+ Thm. 2.1
p 2 f3, 3/2g
 17+7 √ 7
27
1/3  1.095731  7 √ 7−17 2 1/3  0.912632 1 2  p 1+2 √ 7 6  0.081952 Thm. 3.2
p 2 f4, 4/3g

1 + 2√ 3 1/4  1.211565  2 p 3  3 1/4  0.825379 1 2  2+ √ 3 2 p 9+6 √ 3  0.076257 Thm. 3.1
p ! 2 (x∗ tanh x∗ = 1) 1 + x2 ∗−1 2 (p  2)2 + O(jp  2j3) 1  x2 ∗−1 2 (p  2)2 + O(jp  2j3) 1−1/x∗ 2  0.083222 Thm. 4.2
p ! 1 (dual q ! 1+) 2  ln p+1+3 ln 2 p + O  ln2 p p2  1 2 + ln p+1+3 ln 2 4p + O  ln2 p p2  1 2p  1 + o(1)  Thm. 4.3
2 Universal Dimension/Complex Collapse and Binary-Subspace
Rigidity
Theorem 2.1 (Universal Dimension and Complex-Scalar Collapse). Let (Ω, Σ,µ) be any measure
space and let p 2 [1, 1] be such that dim Lp(µ)  2 (including ℓp(n) for all n  2, ℓp(N), and
Lp([0, 1])). Then
R

Lp C(µ)  = R  Lp R(µ)  = R  ℓp R(2)  . (4)
In particular, R(L2(µ)) = 1, R(L1(µ)) = R(L∞(µ)) = 2, and for every p 2 (1, 1), R(Lp C(µ)) =
R(Lp R(µ)) = max0≤τ ≤1 F (p,τ ).
Proof. We treat the boundary exponents p 2 f1, 2, 1g first. For p = 2, L2(µ) is a Hilbert space
and I  x 
 ξ is an orthogonal projection of norm 1 (as dim  2), giving R(L2(µ)) = 1. For p = 1,
since dim L1(µ)  2 there exist disjoint measurable sets E1,E2 with 0 < µ(E1),µ(E2) < 1;
setting x = µ(E1)−11E1 2 SL1(µ), ξ(f ) := R E1∪E2 fdµ 2 S(L1(µ))∗ (so hx,ξi = 1), and y =
µ(E2)−11E2 2 SL1(µ) yields hy,ξi = 1 and ky  hy,ξixk1 = ky  xk1 = 2, whence R(L1(µ)) = 2.
For p = 1, pick disjoint E1,E2 of positive measure, x = 1E1 + 1E2 2 SL∞(µ), a norm-one
functional ξ 2 S(L∞(µ))∗ supported on E1 with h1E1 ,ξi = 1 and h1E2 ,ξi = 0 (extending c1E1 7! c
by Hahn–Banach on L∞(E1) and zero on L∞(Ω n E1)), and y = 1E1  1E2 2 SL∞(µ); then
hy,ξi = 1 and ky  xk∞ = k  21E2 k∞ = 2, giving R(L∞(µ)) = 2.
Now fix p 2 (1, 1) n f2g. For the lower bound, pick disjoint measurable sets E1,E2 with 0 <
µ(E1),µ(E2) < 1. The subspace spanfµ(E1)−1/p1E1 ,µ(E2)−1/p1E2 g is isometrically isomorphic
to ℓp R(2), and the unique supporting functional ξx = sgn(x)jxjp−1 of any x supported in E1 [ E2
vanishes outside E1 [ E2; hence R(Lp C(µ))  R(Lp R(µ))  R(ℓp R(2)).
For the reverse inequality, by reflexive duality (2) we may assume 2 < p < 1. Set C :=
R(ℓp R(2))p > 1 (by Lemma 1.1). Let x 2 SLp C(µ) with unique supporting functional ξx =
sgn(x)jxjp−1 2 SLq C(µ), and let y 2 Lp C(µ) n f0g. Set s := hy,ξxi. If s = 0, then ky  sxkp = kykp <
C1/pkykp. Suppose s 6= 0. Let E := fx 6= 0g, define the probability measure dν := jxjp dµ on E,
and set T := y sx 2 Lp C(E,ν). Because jxjp/x = sgn(x)jxjp−1, we have
Eν [T ] = 1 s Z E y sgn(x)jxjp−1 dµ = 1,
and splitting the Lp integral over E and Ω n E = fx = 0g gives
ky  sxkp p  Ckykp p = (1  C)
Z
{x=0}
jyjp dµ + jsjp Eν  jT  1jp  CjT jp . (5)
3

Since 1  C < 0, the first term is  0, so it suﬀices to establish a real aﬀine upper bound
jz  1jp  Cjzjp  b∗(Re z  1) for all z 2 C, (6)
for some real slope b∗ 2 R; taking Eν [] at z = T and using Eν [Re T  1] = Re(Eν [T ]  1) = 0
immediately yields Eν [jT  1jp  CjT jp]  0.
Step 1 (Real supporting tangent line via elementary 2-point secant separation). Define f (u) :=
ju  1jp  Cjujp for u 2 R. For any real numbers u1 < 1 < u2, put τ := u2−1 u2−u1 2 (0, 1),
so 1  τ = 1−u1 u2−u1 and τu1 + (1  τ )u2 = 1. Evaluating ky0  x0kp ℓp(2)  Cky0kp ℓp(2) on x0 =
(τ 1/p, (1  τ )1/p) 2 Sℓp R(2) and y0 = (u1τ 1/p,u2(1  τ )1/p) (which satisfies hy0,ξx0 i = 1) gives
τf (u1) + (1  τ )f (u2)  0. Multiplying by u2  u1 > 0 yields (u2  1)f (u1) + (1  u1)f (u2)  0,
which rearranges identically to
f (u2)
u2  1  f (u1) 1  u1 = f (u1) u1  1 for all u1 < 1 <u2. (7)
Because f (1) = C < 0 and lim|u|→∞ f (u)/jujp = 1  C < 0, the supremum of the left-hand
side over u2 > 1 and the infimum of the right-hand side over u1 < 1 are finite. Picking any real
number b∗ between them,
sup
u2>1
f (u2)
u2  1  b∗  inf u1<1 f (u1) u1  1 ,
yields f (u)  b∗(u  1) for all u> 1, all u< 1, and u = 1 (where f (1) = C < 0 = b∗(1  1)).
Step 2 (Exact radial maximization in (Im z)2 and convexity on the active interval). Write
z = u + iv (u,v 2 R) and s := v2  0, and define
hp(u,s) :=

(u  1)2 + s p/2  C(u2 + s)p/2.
Differentiating with respect to s> 0 gives
∂shp(u,s) = p 2  (u  1)2 + s  p−2 2  C(u2 + s) p−2 2  .
Set γ := C2/(p−2) > 1 (valid since C > 1 and p > 2). Then ∂shp(u,s)  0 () (u  1)2 + s 
γ(u2 + s) () (γ  1)s  (u  1)2  γu2.
• Complex-passive region R n Iγ := fu 2 R : (u  1)2  γu2g: here ∂shp(u,s) < 0 strictly
for all s > 0, so hp(u,s)  hp(u, 0) = f (u)  b∗(u  1) for all s  0, with strict inequality
whenever s> 0.
• Complex-active interval Iγ := fu 2 R : (u  1)2 > γu2g = (uγ −,uγ +), where uγ − =
 1√γ−1 < 0 and uγ + = 1√γ+1 2 (0, 1/2): for every u 2 Iγ , ∂shp(u, ) changes sign from
positive to negative uniquely at s∗(u) := (u−1)2−γu2 γ−1  0. Elementary algebra gives the exact
linear identities
u2 + s∗(u) = 1  2u γ  1 , (u  1)2 + s∗(u) = γ(1  2u) γ  1 . (8)
Since u  uγ + = 1√γ+1 < 1 2 onIγ , we have 12u> 0 strictly onIγ . Using γp/2 C = C(γ 1),
substituting (8) into hp(u,s∗(u)) collapses the radial maximum to a pure power function:
hp(u,s)  hp(u,s∗(u)) = C
(γ  1)
p−2
2
(1  2u)p/2 =: gp(u). (9)
4

Because p/2 > 1 and 1  2u > 0 on Iγ , g′′ p (u) = p(p  2) C (γ−1)(p−2)/2 (1  2u)(p−4)/2 > 0, so
u 7! gp(u)  b∗(u  1) is strictly convex on the compact intervalIγ = [uγ −,uγ +]. Therefore, for
every u 2Iγ and every s  0,
hp(u,s)  b∗(u  1)  gp(u)  b∗(u  1)
 max
σ∈{−,+}

gp(uγ σ)  b∗(uγ σ  1)  = max σ∈{−,+}  f (uγ σ)  b∗(uγ σ  1)   0,
since s∗(uγ ±) = 0, with strict inequality whenever u 2 Iγ .
This proves (6) for all z 2 C, completing the proof.
A remarkable structural consequence of the strict inequalities in Step 2 is that every extrem-
izer in infinite-dimensional complex Lp C(µ) collapses rigidly onto a real two-dimensional ℓp R(2)
subspace.
Theorem 2.2 (Strict Complex-to-Real Binary-Subspace Extremizer Rigidity). Let p 2 (1, 1) n
f2g and let (Ω, Σ,µ) be any measure space with dim Lp(µ)  2.
(a) For 2 < p < 1, there exist unique real numbers u−(p) < 0 < 1 < u+(p) and a unique
weight τ∗(p) = u+(p)−1 u+(p)−u−(p) 2 (0, 1/2) such that a pair (x,y) 2 SLp C(µ)  SLp C(µ) attains
ky  hy,ξxixkp = R(Lp(µ)) if and only if, with s := hy,ξxi 6= 0 and dν := jxjp dµ on fx 6= 0g:
(i) y = 0 µ-a.e. on fx = 0g;
(ii) y sx 2 fu−(p),u+(p)g  R µ-a.e. on fx 6= 0g (automatic phase alignment); and
(iii) setting E− := fx 6= 0 : y/(sx) = u−(p)g and E+ := fx 6= 0 : y/(sx) = u+(p)g, the
weights satisfy ν(E−) = τ∗(p) and ν(E+) = 1  τ∗(p).
In particular, the real span spanRfx,s−1yg is isometrically isomorphic to ℓp R(2) and spanCfx,yg
is isometrically isomorphic to ℓp C(2) (generated by the disjointly supported functions x1E−
and x1E+ ).
(b) For 1 < p < 2 with conjugate q = p/(p  1) > 2, every maximizing pair (x,y) 2 S2 Lp C(µ)
likewise satisfies y = 0 µ-a.e. on fx = 0g and y ⟨y,ξx⟩x takes exactly two real values µ-a.e. on
fx 6= 0g with exact jxjp dµ-weights (τ∗(q), 1  τ∗(q)), so spanRfx, hy,ξxi−1yg = ℓp R(2) and
spanCfx,yg = ℓp C(2).
Proof. (a) Assume 2 <p< 1 and let (x,y) 2 S2 Lp C(µ) attain ky  sxkp = C1/p, where s = hy,ξxi
(necessarily s 6= 0 since C > 1). By (5) and (6), both nonpositive terms in (5) must vanish:
(1  C)
Z
{x=0}
jyjp dµ = 0 and Eν  jT  1jp  CjT jp  b∗(Re T  1)  = 0.
The first forces y = 0 µ-a.e. on fx = 0g. Since the integrand in the second is  0 everywhere
by (6), equality holds ν-a.e. at z = T = U + iV . By Step 2 of Theorem 2.1, for u 2 Iγ we have
strict inequality hp(u,s)  b∗(u  1) < 0 for all s  0, and for u /2 Iγ we have strict inequality
whenever s = V 2 > 0. Consequently, V = 0 (so T 2 R) and T 2 R n Iγ ν-a.e., and ϕ(T ) = 0
ν-a.e., where ϕ(u) := f (u)  b∗(u  1) = ju  1jp  Cjujp  b∗(u  1)  0.
Now examine the second derivative of ϕ 2 C2(R) (smooth everywhere since p> 2):
ϕ′′(u) = p(p  1)  ju  1jp−2  Cjujp−2 .
Observe that ju  1jp−2 <Cjujp−2 () (u  1)2 <γu2 () u 2 (1,uγ −) [ (uγ +, +1). Thus
ϕ is strictly concave on each of the two closed rays (1,uγ −] and [uγ +, +1), and strictly negative
on the open interval (uγ −,uγ +) = Iγ . A strictly concave nonpositive function on a ray vanishes
5

at most once; therefore ϕ(u) = 0 has at most one root u−(p) 2 (1,uγ −]  (1, 0) and at
most one root u+(p) 2 [uγ +, +1). Because Eν [T ] = 1 and ϕ(1) = C < 0, the random variable
T cannot be concentrated on a single point nor solely on (1, 1]; hence both roots must exist
and satisfy u−(p) < 0 < 1 < u+(p), uniquely determining ν(E−) = u+(p)−1 u+(p)−u−(p) =: τ∗(p) (and
conversely, any pair satisfying (i)–(iii) attains ϕ(T ) = 0 ν-a.e. and y = 0 on fx = 0g, hence
attains ky  sxkp = R(Lp(µ))). To see that τ∗(p) 2 (0, 1/2), take any maximizer τ0 2 (0, 1/2) of
F (p, ) (by symmetry F (p,τ ) = F (p, 1  τ ) and Lemma 1.1) with x(0) = (τ 1/p 0 , (1  τ0)1/p) and
Hölder-dual maximizer y(0) / ((1  τ0)(q−1)/p, τ (q−1)/p 0 ) (normalized in Sℓp R(2)); then (x(0),y(0))
attains ky(0)  hy(0),ξ(0)ix(0)kp = F (p,τ0) = R(ℓp R(2)) = R(Lp C(µ)), so the uniqueness proved
above applies to (x(0),y(0)). Then
jy(0) 1 ξ(0) 1 j
jy(0) 2 ξ(0) 2 j =
 1  τ0
τ0
 q−1
p − 1 q
=
 1  τ0
τ0
− p−2 p−1
< 1 (p> 2, τ0 < 1/2),
so s0 = hy(0),ξ(0)i = y(0) 1 ξ(0) 1 +y(0) 2 ξ(0) 2 < 0. Hence y(0) 1 /(s0x(0) 1 ) < 0 equals u−(p) on the coordinate
of weight τ0, proving τ∗(p) = τ0 2 (0, 1/2) and establishing uniqueness of the maximizer τ∗(p) of
F (p, ) on (0, 1/2).
(b) Let 1 <p< 2 and q = p/(p  1) > 2, and suppose (x,y) 2 S2 Lp C(µ) attains ky  hy,ξxixkp =
R(Lp(µ)) = R(Lq(µ)). Let η 2 SLq C(µ) be the unique norming functional of z := y  hy,ξxix. Then
R(Lq(µ)) = hy  hy,ξxix,ηi = hy,η  hx,ηiξxi  kykpkη  hx,ηiξxkq  R(Lq(µ)),
forcing both equalities: (ξx,η) is a maximizing pair in Lq C(µ) (since hξx,J(x)i = 1), and y is the
unique Hölder-dual unit vector to w := η  hx,ηiξx, i.e., y = c sgn(w)jwjq−1 (c> 0). By part (a)
applied in Lq C(µ) (q > 2), η = 0 on fξx = 0g = fx = 0g and η/(hx,ηiξx) 2 fu−(q),u+(q)g
µ-a.e. on fx 6= 0g with jξxjq dµ = jxjp dµ weights (τ∗(q), 1  τ∗(q)). Substituting α := hx,ηi 6= 0
into w = α (η/(αξx)  1)ξx and using sgn(ξx)jξxjq−1 = x in y = c sgn(w)jwjq−1 yields y = 0
on fx = 0g and y = β sgn(uσ(q)  1)juσ(q)  1jq−1 x on Eσ (σ 2 f, +g), where the common
complex scalar β := c sgn(α)jαjq−1 6= 0 cancels identically in y ⟨y,ξx⟩x . Thus y ⟨y,ξx⟩x takes two real
values on the exact same two-set partition (E−,E+) of fx 6= 0g, so spanRfx, hy,ξxi−1yg = ℓp R(2)
and spanCfx,yg = ℓp C(2).
3 Exact Closed Forms and Complex SOS for p 2 f4, 4/3, 3, 3/2g
Theorem 3.1 (Exact L4/L4/3 Closed Form, Complex SOS Certificate, and Extremizer Roots).
For every real or complex L4(µ) or L4/3(µ) space with dim  2,
R

L4(µ)  = R  L4/3(µ)  =  1 + 2p 3 1/4 2 [1.211565, 1.211566],
sW

L4(µ)  =  2 p 3  3 1/4 2 [0.825378, 0.825379]. (10)
Moreover, the complex collapse inequality (6) admits the single-line exact polynomial sum-of-
squares identity in Q(
p
3)[Re z, Im z] valid for all z 2 C:
jz  1j4 

1 + 2p 3  jzj4 +  10 + 6 p 3  (Re z  1)
=  2p 3
2
4
 
jzj2 + p 3 Re z  3 + 3 p 3 2 !2 +  3 + 2 p 3  (Im z)2 3 5  0.
(11)
6

Equality in (11) holds if and only if z 2 fu−(4),u+(4)g  R, where
u±(4) = 
p
3 
p
9 + 6
p
3
2 , τ∗(4) = 1 2  2 +
p
3
2
p
9 + 6
p
3
2 [0.076256, 0.076257]. (12)
Proof. For p = 4 and q = 4/3, set a := τ 1/3, b := (1  τ )1/3 (a,b  0, a3 + b3 = 1), and
y := (a + b)3 = 1 + 3ab(a + b) 2 [1, 4], so ab(a + b) = (y  1)/3. Using a9 + b9 = (a3 + b3)3 
3a3b3(a3 + b3) = 1  3a3b3, we get
F (4,τ )4 = (a9 + b9)(a + b)3 = y  3  ab(a + b) 3 = y  (y  1)3
9 .
Setting t := y  1 2 [0, 3], direct expansion in Q(
p
3)[t] yields the exact cubic factorization

1 + 2p 3    t + 1  t3 9  = 1 9  t  p 3 2 t + 2 p 3   0, (13)
with equality uniquely at t∗ =
p
3 2 (0, 3) (y∗ = 1 +
p
3). Since (1 + 2√ 3 )(2 p 3  3) =
(3+2
√
3)(2
√
3−3)
3 = 1, Theorem 2.1 establishes (10).
For (11), write z = u + iv and s = v2  0, so jzj2 = u2 + s and jz  1j2 = (u  1)2 + s. Clearing
denominators by 12
p
3, both the rational and
p
3-components of
12
p
3

(u  1)2 + s 2  (12 p 3 + 24)(u2 + s)2 + (120 p 3 + 216)(u  1)
= 6
h
2(u2 + s) + 2 p 3u  3  3 p 3 2 + 4(3 + 2 p 3)s i
hold identically across all nine monomials in (u,s) (machine-checked in Lean 4 via p4_complex_
sos_identity_ZSqrt3). Since 3 + 2
p
3 > 0, the right-hand side vanishes if and only if v = 0 and
2u2 + 2 p 3u  (3 + 3 p 3) = 0, whose exact roots are u±(4) in (12), giving τ∗(4) = u+(4)−1 u+(4)−u−(4) =
1
2  2+
√
3
2
p
9+6
√
3
.
Theorem 3.2 (Exact L3/L3/2 Closed Form and Extremizer Weight). For every real or complex
L3(µ) or L3/2(µ) space with dim  2,
R

L3(µ)  = R  L3/2(µ)  =
 
17 + 7
p
7
27
!1/3
2 [1.095731, 1.095732],
sW

L3(µ)  =
 
7
p
7  17
2
!1/3
2 [0.912632, 0.912633], (14)
attained uniquely at w∗ =
p
τ∗(1  τ∗) =
√
7−1
6 , i.e., τ∗(3) = 1 2 
p
1+2
√
7
6 2 [0.081952, 0.081953].
Proof. For p = 3 and q = 3/2, set w :=
p
τ (1  τ ) 2 [0, 1/2]. Then τ 2 + (1  τ )2 = 1  2w2 and
(pτ + p1  τ )2 = 1 + 2w, so F (3,τ )3 = (1  2w2)(1 + 2w). Direct expansion in Q( p 7)[w] gives
27
 
17 + 7
p
7
27  (1  2w2)(1 + 2w)
!
=

6w + 1 
p
7
2

3w + 1 2 + p 7   0, (15)
with equality uniquely at w∗ =
√
7−1
6 2 (0, 1/2). Solving τ (1  τ ) = w2 ∗ = 4−
√
7
18 yields ( 1 2  τ∗)2 =
1
4  4−
√
7
18 = 1+2
√
7
36 . Finally, (17 + 7
p
7)(7
p
7  17) = 343  289 = 54 = 27  2 gives sW (L3(µ))
in (14).
7

4 Complete Boundary-Layer Asymptotics: p ! 2 and p ! 1
(q ! 1+)
Both boundary-layer laws follow transparently from an exact hyperbolic reparametrization of
F (p,τ ).
Lemma 4.1 (Exact Hyperbolic Reparametrization). For every p 2 (1, 1) with conjugate q =
p/(p  1) and every τ 2 (0, 1), setting x := 1 2 ln 1−τ τ 2 R (so τ = (1 + e2x)−1 = e−x 2 cosh x and
1  τ = ex 2 cosh x ) yields
F (p,τ ) =

cosh((p  1)x)
1/p cosh((q  1)x) 1/q
cosh x . (16)
Proof. Substituting τ = e−x 2 cosh x and 1  τ = ex 2 cosh x gives τ p−1 + (1  τ )p−1 = 2 cosh((p−1)x) (2 cosh x)p−1 and
τ q−1 + (1  τ )q−1 = 2 cosh((q−1)x) (2 cosh x)q−1 . Raising to 1/p and 1/q and multiplying, the identities 1 p + 1 q = 1
and p−1 p + q−1 q = 1 cancel all powers of 2 and combine the denominators into a single factor cosh x,
yielding (16).
Theorem 4.2 (Exact Catenary Second-Order Law as p ! 2). Let x∗ 2 [1.199678, 1.199679] be
the unique positive root of the catenary (Laplace-limit) equation x∗ tanh x∗ = 1 [5, Section 4.8].
For every Lp(µ) space with dim Lp(µ)  2,
lim
p→2
R

Lp(µ)   1
(p  2)2 = 1 2 max x≥0 x2 sech2 x = x2 ∗  1 2 2 [0.219613, 0.219615], (17)
with optimal weight τ∗(p) ! 1 1+e2x∗ = 1−1/x∗ 2  0.083222 and uniform rate R(Lp(µ)) = 1 +
x2 ∗−1
2 (p  2)2 + O(jp  2j3).
Proof. By symmetry F (p,τ ) = F (p, 1  τ ) and duality (2), take p = 2 + ε with 0 < ε  1 4 and
restrict to x  0. Set ψ(t) := ln cosh t and η :=  ε 1+ε = q  2, so that p  1 = 1 + ε, q  1 = 1 + η,
and the exact conjugate identities
ε
p + η q = 0, ε2 p + η2 q = ε2 1 + ε (18)
hold identically. By Lemma 4.1 and Taylor’s theorem with integral remainder applied to ψ at x,
ln F

p, (1 + e2x)−1 = 1 p  ψ(x + εx)  ψ(x)  + 1 q  ψ(x + ηx)  ψ(x) 
=
ε
p + η q  | {z }
= 0
xψ′(x) + 1 2 ε2 p + η2 q  x2 ψ′′(x) + E(ε,x)
= ε2
2(1 + ε) x2 sech2 x + E(ε,x),
where
E(ε,x) = 1 2p Z εx 0 (εx  u)2ψ′′′(x + u) du + 1 2q Z ηx 0 (ηx  u)2ψ′′′(x + u) du.
For every t  0, jψ′′′(t)j = 2 sech2 t tanh t  8e−2t. Because 0 < ε  1/4 implies jηj < ε  1/4,
every x + u in either integral satisfies x + u  3 4 x, so jψ′′′(x + u)j  8e−3x/2. Consequently,
jE(ε,x)j  4 3 ε3x3e−3x/2
 1
p + 1 q  = 4 3 ε3x3e−3x/2  C0 ε3 uniformly over all x 2 [0, 1),
8

since supx≥0 x3e−3x/2 = 8e−3 < 1. Dividing by ε2 and taking maxx≥0 commutes uniformly with
ε ! 0+:
ln R(L2+ε(µ)) = ε2
2 max x≥0 x2 sech2 x + O(ε3).
Differentiating x sech x gives sech x(1  x tanh x) = 0, which has a unique positive root x∗ (as
x tanh x increases strictly from 0 to 1 on (0, 1)). Because x 7! 1 2 x2 sech2 x vanishes at 0 and 1
with unique global maximizer x∗, uniform convergence of ε−2 ln F (2 + ε, (1 + e2x)−1) on [0, 1)
forces the maximizer x∗(2 + ε) ! x∗, hence τ∗(2 + ε) = (1 + e2x∗(2+ε))−1 ! (1 + e2x∗ )−1 =
1−tanh x∗
2 = 1−1/x∗ 2 . At x∗, tanh x∗ = 1/x∗ implies sech2 x∗ = 1  1/x2 ∗, hence 1 2 x2 ∗ sech2 x∗ = x2 ∗−1 2 .
Since R  1 = ln R + O(ln2 R) = ln R + O(ε4) and for p = 2  ε 2 [7/4, 2) duality (2) gives
(q  2)2 = ε2/(1  ε)2 = ε2 + O(ε3) and τ∗(p) = τ∗(q), (17) follows for both p ! 2+ and
p ! 2−.
Theorem 4.3 (Exact Logarithmic Deficit Law as p ! 1 and q ! 1+). For every Lp(µ) space
with dim Lp(µ)  2, as p ! 1,
2  R

Lp(µ)  = ln p + 1 + 3 ln 2 p + O  ln2 p p2  , τ∗(p) = 1 2p  1 + o(1)  , (19)
where 1 + 3 ln 2 2 [3.079441, 3.079442]. Dually, as q ! 1+,
2  R

Lq(µ)  = (q  1)  ln 1 q  1 + 1 + 3 ln 2  + O  (q  1)2 ln2 1 q  1  . (20)
Proof. Set δ := q  1 = 1 p−1 > 0 (so p  4 implies δ  1/3) and write G(p,τ ) := ln F (p,τ ) 2 for
τ 2 (0, 1/2]. Since 1 q  1 =  1 p , we decompose
G(p,τ ) = 1 p ln  τ p−1 + (1  τ )p−1 + 1 q ln τ δ + (1  τ )δ 2   ln 2 p . (21)
Lower bound (at τ = 1 2p ). Using τ p−1 + (1  τ )p−1  (1  1 2p )p−1, the first term is at least
p−1
p ln(1  1 2p ) =  1 2p + O(p−2). For the second term, (2p)−δ = exp(δ ln(2p)) = 1  δ ln(2p) +
O(δ2 ln2 p) and (1  1 2p )δ = 1  O(p−2), so
1
q ln
 
(2p)−δ + (1  1 2p )δ
2
!
=

1  1 p   δ 2 ln(2p) + O(δ2 ln2 p)  =  ln p + ln 2 2p +O  ln2 p p2  .
Adding the third term  ln 2 p yields
G

p, 1 2p    ln p + 1 + 3 ln 2 2p  O  ln2 p p2  . (22)
Matching global upper bound. Let τ 2 (0, 1/2] and take p  16 (so δ = 1 p−1  1 15 , p−3 <
4 ln p
p < 1, and 3−(p−1) <p−2).
• If τ 2 [1/4, 1/2], then τ p−1 + (1  τ )p−1  2(3/4)p−1 and τ δ + (1  τ )δ  2, so the  ln 2 p terms
in (21) cancel and G(p,τ )  p−1 p ln(3/4) ! ln(3/4) < 0, strictly below (22) for all large p.
• If τ 2 (0,p−3], then τ δ  p−3δ = exp(3δ ln p)  1  3δ ln p + 9 2 δ2 ln2 p (by e−u  1  u + u2/2
for u  0), while τ p−1 + (1  τ )p−1  1 and (1  τ )δ  1, giving G(p,τ )   3 ln p 2p + O( ln2 p p2 ),
strictly below (22) for all large p.
9

• If τ 2 [p−3, 1/4], then τ/(1  τ )  1/3, so the first term obeys
1
p ln

(1  τ )p−1(1 + 3−(p−1))   p  1 p ln(1  τ ) + 3−(p−1) p   p  1 p τ + 3−(p−1).
For the second term, the function ϕ0(a) := ln e−a+1 2 satisfies ϕ0(0) = 0, ϕ′ 0(0) = 1/2, and
ϕ′′ 0 (a) = e−a (1+e−a)2  1 4 for all a  0 (by AM–GM), so Taylor’s theorem gives ϕ0(a)   a 2 + a2 8
for all a  0. Applying this to a := δ ln(1/τ ) 2 [0, 3δ ln p] and using (1  τ )δ  1 and δ q = 1 p
gives
1
q ln
τ δ + (1  τ )δ
2

 1 qϕ0  δ ln(1/τ )    ln(1/τ ) 2p + 9 ln2 p 8(p  1)2 .
Combining all three terms in (21) and writing x := pτ > 0 yields
G(p,τ )   p  1 p τ  ln(1/τ ) 2p  ln 2 p + O  ln2 p p2 
= 1 p  x + 1 2 ln x   ln p + 2 ln 2 2p + τ p + O  ln2 p p2  .
Observe that for τ 2 [ 4 ln p p , 1 4 ], the first term alone satisfies  p−1 p τ + 3−(p−1)   4 ln p p (1 
1
p ) + 3−(p−1) while the remaining two terms in (21) are nonpositive, dropping G(p,τ ) strictly
below (22). On the remaining interval τ 2 [p−3, 4 ln p p ], we have τ p  4 ln p p2 = O( ln2 p p2 ), and
since x + 1 2 ln x is strictly concave on (0, 1) with unique global maximum  1+ln 2 2 attained
at x = 1/2, we obtain
G(p,τ )   ln p + 1 + 3 ln 2 2p + O  ln2 p p2  for all τ 2 (0, 1/2]. (23)
Combining (22) and (23), and using 2  F = 2(1  eG) = 2G + O(G2) with G2 = O( ln2 p p2 ),
establishes (19). Moreover, since x + 1 2 ln x =  1+ln 2 2  Ω((x  1/2)2) near x = 1/2, any
maximizer τ∗(p) must satisfy pτ∗(p) ! 1/2. Substituting p = 1 + 1 q−1 into (19) via (2) yields (20).
Figures 1 and 2 illustrate the exact R(Lp(µ)) profile together with its two boundary-layer
asymptotics and the exact L4 C(µ) supporting tangent geometry.
5 Machine Verification in Lean 4.36.0 and Exact Python
All exact quadratic-field identities, complex sum-of-squares certificates, cubic optimality factor-
izations, root-separation certificates, and rational enclosures of the boundary-layer constants have
been machine-verified without floating-point arithmetic (while the measure-theoretic integration,
real calculus convexity/concavity, and asymptotic remainder arguments are proved analytically
in Sections 2–4):
(1) Standalone Lean 4.36.0 formalization (archived in lean/ as BirkhoffJamesLp
Asymmetry.lean): compiles with exit code 0 under lean -DwarningAsError=true, with
zero sorry, zero external dependencies, zero Classical.choice, and zero custom ax-
ioms (every theorem depends solely on Lean 4’s standard foundational axioms [propext,
Quot.sound] or no axioms at all, audited via #print axioms). Table 2 summarizes all nine
verified Lean declarations.
10

p
Value
1 2 3 4 6 8
0.5
1.0
1.5
2.0
L4
L3
Exact R(Lp(µ)) = R(ℓp R(2))
Exact sW (Lp(µ)) = R(Lp)−1
· · · · · · Catenary law 1 + x2 ∗ −1 2 (p − 2)2
· − · Large-p law 2 − ln p+1+3 ln 2 p
Figure 1: Exact Birkhoff–James asymmetry constant R(Lp(µ)) and maximal S0I radius
sW (Lp(µ)) across p 2 [1, 9.2], showing exact algebraic points (p 2 f4/3, 3/2, 2, 3, 4g) and both
boundary-layer asymptotics (Theorems 4.2–4.3).
u = Re z
h4(u,s)  b∗(u  1)
−3 −2 −1 1
−20
−10
u−(4) u+(4)
Active interval Iγ
Real slice s = 0: ϕ4(u) ≤ 0
Radial max g4(u) − b∗(u − 1) (convex on Iγ )
Figure 2: Exact complex-collapse profile for L4 C(µ) (b∗ = (10 + 6 p 3)). The radial maximum
envelope g4(u)  b∗(u  1) is strictly convex and strictly negative on the complex-active inter-
val Iγ , while ϕ4(u) is strictly concave on both exterior rays, forcing unique real tangency at
fu−(4),u+(4)g.
11

(2) Pure-stdlib zero-float exact-Q(
p
3)/Q(
p
7) Python verifier (archived at src/verify_
bj_lp_asymmetry.py and tests/test_bj_lp_asymmetry.py, 4/4 pytest pass): verifies all
nine monomials of (11), exact cubic factorizations (13) and (15), exact rational enclosures
of R(L4), sW (L4), τ∗(4), R(L3), sW (L3), τ∗(3), x∗, (x2 ∗  1)/2, and 1 + 3 ln 2, outputting the
SHA-256-sealed ledger data/bj_lp_asymmetry_certs.json (SHA-256 6cebd56debbf669c
97db706d9a0cb4c05dfa060e9d48e064a6fa5b97b4b2a7ff).
Table 2: Correspondence between paper results and standalone Lean 4.36.0 declarations
in BirkhoffJamesLpAsymmetry.lean (all verified over Z or Z[
p
d] with zero sorry, zero
Classical.choice, zero custom axioms).
Paper Result Lean 4.36.0 Declaration(s) Algebraic Core Verified
Thm. 2.1 (Step 1) two_point_secant_separation Cleared-denominator 2-point slope separation
Thm. 2.1 (Step 2) complex_collapse_linear_identities, complex_active_interval_pos Radial-max identities & 1  2u  0 on Iγ
Thm. 3.1 (L4 SOS) p4_complex_sos_identity_ZSqrt3 2-variable complex SOS in Z[ p 3] (all u,s)
Thm. 3.1 (L4 opt. & roots) p4_cubic_optimality_ZSqrt3, p4_extremizer_quadratic_disc_and_separation Cubic optimality & u−(4) < 0 < 1 <u+(4)
Thm. 3.2 (L3 opt.) p3_cubic_optimality_ZSqrt7, exact_reciprocals_p4_and_p3 Cubic optimality in Z[ p 7] & sW reciprocals
Thm. 4.2 (p ! 2) conjugate_entropy_cancellation Exact identity (p  2)q + (q  2)p = 0
6 Concluding Remarks and Open Problems
We have completely resolved the evaluation of the Birkhoff–James asymmetry constant R(Lp(µ))
and maximal S0I radius sW (Lp(µ)) across all exponents p 2 [1, 1], all measure spaces with
dim Lp(µ)  2, and both real and complex scalars, proving exact collapse to ℓp R(2), strict two-
dimensional binary-subspace extremizer rigidity, exact radical closed forms for p 2 f4, 4/3, 3, 3/2g,
and sharp boundary-layer asymptotics at both p ! 2 and p ! 1 (q ! 1+). Two natural
extensions remain open: (1) characterizing whether universal dimension collapse holds for non-
commutative Schatten p-classes Sp (where operator-norm interactions between singular subspaces
obstruct the diagonal reduction (5)); and (2) determining whether R(Lp(µ)) admits closed-form
algebraic expressions in radicals for any integer p  5 (for p = 6, the analogous substitution
a = τ 1/5,b = (1  τ )1/5 leads to a higher-degree algebraic equation in a + b).
Data and Code Availability. All source code, exact verification certificates, and standalone
Lean 4.36.0 proofs are archived in the AIRR record ARR-2026-24KT4EJ8Z89FMST7.
References
[1] Javier Alonso and Carlos Benítez. Orthogonality in normed linear spaces: a survey. I. Main
properties. Extracta Mathematicae, 3(1):1–15, 1988.
[2] Garrett Birkhoff. Orthogonality in linear metric spaces. Duke Mathematical Journal, 1(2):169–
172, 1935.
[3] F. F. Bonsall and J. Duncan. Numerical Ranges of Operators on Normed Spaces and of
Elements of Normed Algebras, volume 2 of London Mathematical Society Lecture Note Series.
Cambridge University Press, Cambridge, 1971.
[4] Janko Bračič and Cristina Diogo. Characterisations of symmetric Birkhoff–James orthogonal-
ity via numerical ranges. arXiv preprint arXiv:2611.34716, 2026.
[5] Steven R. Finch. Mathematical Constants, volume 94 of Encyclopedia of Mathematics and its
Applications. Cambridge University Press, Cambridge, 2003.
[6] Robert C. James. Orthogonality and linear functionals in normed linear spaces. Transactions
of the American Mathematical Society, 61(2):265–292, 1947.
12
