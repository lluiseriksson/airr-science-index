# Volume Products of One-Sided Truncated Cubes: Exact Polar Volumes, Corner-Cut Ascent, Gaussian and Cramer Limits, and Low-Dimensional Comparisons

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-48E43DX3JN8TY9GM/](https://airr.science/papers/ARR-2026-48E43DX3JN8TY9GM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-48E43DX3JN8TY9GM/ARR-2026-48E43DX3JN8TY9GM-v1.pdf](https://airr.science/papers/ARR-2026-48E43DX3JN8TY9GM/ARR-2026-48E43DX3JN8TY9GM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-48E43DX3JN8TY9GM` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif16c21v3v2
- **AIRR-RATING-1.4 Screening:** 5.60/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202648e43dx3jn8ty9gm.v1](https://n2t.net/ark:/77985/a1arr202648e43dx3jn8ty9gm.v1)

## How to Cite

> Lluis Eriksson (2026). Volume Products of One-Sided Truncated Cubes: Exact Polar Volumes, Corner-Cut Ascent, Gaussian and Cramer Limits, and Low-Dimensional Comparisons. AIRR.SCIENCE, ARR-2026-48E43DX3JN8TY9GM (v1). https://airr.science/papers/ARR-2026-48E43DX3JN8TY9GM/

```bibtex
@article{arr_2026_48e43dx3jn8ty9gm,
  author  = {Lluis Eriksson},
  title   = {{Volume Products of One-Sided Truncated Cubes: Exact Polar Volumes, Corner-Cut Ascent, Gaussian and Cramer Limits, and Low-Dimensional Comparisons}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-48E43DX3JN8TY9GM (v1)},
  url     = {https://airr.science/papers/ARR-2026-48E43DX3JN8TY9GM/},
}
```

## Abstract

We study the volume product M_S(K)= _n(K) _c K _n((K-c)^) along the one-parameter family K_n^+(r)=[0,1]^n \ x_i r\, 0<r n, which joins the simplex (r 1) to the cube (r=n). We give a closed form for the polar volume at every diagonal centre, written as a binomial expectation. Consequences: cutting one corner off the cube increases M_S with first-order relative slope 1/(n2^n-1); the map r _S(K_n^+(r)) has strictly upward derivative jumps at every integer k \1,,n-1\; and for n=2 the maximiser on (0,2] is the unique root in (1,2) of an explicit irreducible sextic. In the window r=n/2+ n we prove a Gaussian limit law R_ CLT() for M_S(K_n^+(r))/M_S(Q_n), with certified enclosures 0.89598182<R_ CLT(0)<0.89598183 and R_ CLT(4503/10000)>1.02897254, so _ _ CLT>1 and the supremum is attained. For r= n we identify the limiting Blaschke-Santal\'o efficiency through Cram\'er's rate function and prove that it is strictly increasing in on (0, 12). Finally, we prove 20 strict inequalities placing K_n^+(r) between the simplex, the cube, root-lattice Voronoi cells and the ball for n 5, with every numerical bracket printed in the text.

## Full Text

AIRR.SCIENCE · ARR-2026-48E43DX3JN8TY9GM v1 [Mathematics] 19 Dec 2026

Volume Products of One-Sided Truncated Cubes: Exact
Polar Volumes, Corner-Cut Ascent, Gaussian and
Cramér Limits, and Low-Dimensional Comparisons
Lluis Eriksson
Independent Researcher

editor@airr.science

December 2026

Abstract
◦
We study the volume product M
PS (K) = Voln (K) minc∈int K Voln ((K − c) ) along the oneparameter family Kn+ (r) = [0, 1]n ∩ { xi ≤ r}, 0 < r ≤ n, which joins the simplex (r ≤ 1) to the
cube (r = n). We give a closed form for the polar volume at every diagonal centre, written as a
binomial expectation. Consequences: cutting one corner off the cube increases MS with first-order
relative slope 1/(n2n−1 ); the map r 7→ MS (Kn+ (r)) has strictly upward derivative jumps at every
integer k ∈ {1, . . . , n − 1}; and for n = 2 the maximiser
√ on (0, 2] is the unique root in (1, 2) of an
explicit irreducible sextic. In the window r = n/2 + β n we prove a Gaussian limit law RCLT (β)
for MS (Kn+ (r))/MS (Qn ), with certified enclosures 0.89598182 < RCLT (0) < 0.89598183 and
RCLT (4503/10000) > 1.02897254, so supβ RCLT > 1 and the supremum is attained. For r = αn
we identify the limiting Blaschke-Santaló efficiency through Cramér’s rate function and prove
that it is strictly increasing in α on (0, 21 ). Finally, we prove 20 strict inequalities placing Kn+ (r)
between the simplex, the cube, root-lattice Voronoi cells and the ball for n ≤ 5, with every
numerical bracket printed in the text.

1

Introduction

For a convex body K ⊂ Rn (compact, convex, non-empty interior) put
MS (K) := min Voln (K) Voln ((K − c)◦ ),
c∈int K

Eff n (K) := MS (K)/ωn2

1/n

,

(1)

where ωn = π n/2 /Γ( n2 + 1) is the volume of the Euclidean unit ball B2n . The minimiser c∗ (K), the
Santaló point, is unique [22, 19]. MS is affine invariant.
Background. The Blaschke-Santaló inequality MS (K) ≤ ωn2 , with equality only for ellipsoids,
is due to Blaschke (n ≤ 3) and Santaló [22]; see Meyer and Pajor [19] for a proof covering the
non-symmetric case with the Santaló point. Mahler [17, 18] conjectured the reverse bounds:
MS (K) ≥ MS (∆n ) = (n + 1)n+1 /(n!)2 for all convex bodies, and MS (K) ≥ MS (Qn ) = 4n /n!
for centrally symmetric ones, and proved both for n = 2. Bourgain and Milman [5] proved
MS (K) ≥ cn ωn2 for an absolute constant c > 0, and Kuperberg [16] gave a different proof with
an explicit constant. The symmetric conjecture is known for n = 3 by Iriyeh and Shibata [14].
Fradelizi, Meyer and Zvavitch [12] used shadow systems to prove the conjecture for three-dimensional
bodies that are convex hulls of two hyperplane sections; a 2026 preprint by Chen, Li, Xi and Xu [7]
announces the non-symmetric case for n = 3, which we do not rely on. Locally, the cube is a strict
local minimiser among centrally symmetric bodies (Nazarov, Petrov, Ryabogin and Zvavitch [21])
and the simplex is a local minimiser among all bodies (Kim and Reisner [15]). The basic tool
of shadow systems is due to Campi and Gronchi [6], who proved that along a shadow system of
origin-symmetric bodies the reciprocal of the volume of the polar is convex; Meyer and Reisner [20]
extended this to general bodies (with the polar taken at the Santaló point) and deduced that among
1


polygons with at most m vertices the regular m-gon maximises MS . Alexander, Fradelizi and
Zvavitch [1] studied polytopes of maximal volume product with a given number of vertices and gave
another proof of the m-gon result. A survey of the area is [13].
The family. We consider
n

Kn+ (r) := x ∈ [0, 1]n :

n
X

o

xi ≤ r ,

0 < r ≤ n.

(2)

i=1

For r ≤ 1 it is the simplex r∆n , for r = n it is the cube [0, 1]n (affinely equivalent to Qn = [−1, 1]n ),
and Kn+ (n/2) is the half-cube. It is Sn -invariant but, for 1 < r < n, not centrally symmetric.
What is new, and what is elementary. The facet description of Kn+ (r) and hence the vertex set
of its polar (Theorem 1(b)) are elementary; the decomposition of the polar into a cross-polytope plus
pyramids is a routine computation, which we include because everything else rests on it. Volumes of
∆n , Qn , regular polygons, root-lattice Voronoi cells and balls are classical. To our knowledge the
following are not in the literature: the closed binomial-expectation form (3) of the polar volume at
all diagonal centres; the exact corner-cut slope; the derivative jumps at integers; the 2D sextic; the
Gaussian-window limit law RCLT and the fact that its supremum exceeds 1 (so in high dimension
a non-symmetric truncation of the cube beats the cube by about 2.9%, while the half-cube loses
about 10.4%); and the Cramér formula for the efficiency along proportional cuts, together with
its monotonicity. None of these results bears on the truth of Mahler’s conjectures: every Kn+ (r)
with r > 1 has MS > MS (∆n ), as the conjecture predicts, and the family gives explicit test values
between the two conjectured minimisers.

2

Main results

Theorem 1 (Polar volume at diagonal centres). Let n ≥ 2, 0 < r ≤ n and 0 < s < min(1, r/n).

1 P⌊r⌋
j n
n
(a) Voln (Kn+ (r)) = P(U1 + · · · + Un ≤ r) = n!
j=0 (−1) j (r − j) , with Ui i.i.d. uniform on
[0, 1].
(b) For 1 < r < n, (Kn+ (r) − s1)◦ has exactly the 2n + 1 vertices −s−1 ei , (1 − s)−1 ei (1 ≤ i ≤ n)
and w = (r − ns)−1 1. For all 0 < r ≤ n,
⌊n−r⌋


Vd (n, r, s) := Voln (Kn+ (r) − s1)◦ =

X
1
1
+
n! sn (1 − s)n n! (r − ns) j=0

!

n n−j−r
j sj (1 − s)n−j


E[(n − r − Ys )+ ] 
1
=
1
+
,
n! sn (1 − s)n
r − ns

(3)

where Ys ∼ Bin(n, 1 − s).
Theorem 2 (Corner cut, integer kinks, and the planar optimum).
(a) For every n ≥ 2, as ε → 0+ ,
ε
MS (Kn+ (n − ε))
=1+
+ O(ε2 ).
MS (Qn )
n 2n−1

(4)

(b) For every n ≥ 2 and every integer k ∈ {1, . . . , n − 1}, M (r) := MS (Kn+ (r)) has one-sided
derivatives at r = k and
′

′

M (k ) − M (k
+

−

n
+
k Voln (Kn (k))
)=
> 0,
n! (k − ns∗ ) (s∗ )n−k (1 − s∗ )k

(5)

where s∗ = s∗ (k) is the Santaló parameter of Kn+ (k). For k = 1 one has M ′ (1− ) = 0 and
M ′ (1+ ) = MS (∆n ). In particular no r = k is a local maximiser of M .
2


(c) For n = 2, M has a unique maximiser r∗ on (0, 2]; it is the unique root in (1, 2) of the
polynomial
P (r) = 5r6 − 42r5 + 146r4 − 280r3 + 308r2 − 176r + 40,
(6)
which is irreducible over Q and has exactly two real roots, r∗ ∈ (1.628, 1.629) and one in
(3.059, 3.060). Moreover 8.3431 < M (r∗ ) < 8.4071.
Theorem 3 (Gaussian window). Let φ, Φ be the standard normal density and distribution function,
h(u) := Φ(u) + φ(u)/u and gβ (u) := (u − 2β)2 + ln h(u) for u > 0.
(a) For every β ∈ R, gβ′′ > 2 on (0, ∞), and gβ has a unique minimiser u(β), which satisfies
u(β) > max(0, 2β).
(b) For every β ∈ R,
√
√
MS (Kn+ ( n2 + β n))
RCLT (β) := lim
(7)
= Φ(2 3 β) min egβ (u) ,
n→∞
u>0
MS (Qn )
√
and the Santaló parameter satisfies s∗ = 12 − u(β)−2β
+ o(n−1/2 ).
2 n
4503
(c) 0.89598182 < RCLT (0) < 0.89598183 and 1.02897254 < RCLT ( 10000
) < 1.02897256.
(d) RCLT is continuous on R, RCLT (β) → 0 as β → −∞ and RCLT (β) → 1 as β → +∞.
Consequently supβ RCLT (β) > 1.02897 is attained, and the set of maximisers is a non-empty
compact subset of R.

Remark 1. We do not prove that
√ the√maximiser√is unique. Floating-point evaluation of the envelope
derivative (ln RCLT )′ (β) = 2 3 φ(2 3β)/Φ(2 3β) − 4(u(β) − 2β) (see the proof) shows a single
sign change on [−3, 3], near β ≈ 0.45032, where RCLT ≈ 1.0289725. These digits are numerical, not
certified; the certified statement is (c). Since β0 = 4503/10000 is within about 2.4 × 10−5 of this
numerical maximiser, (c) also shows the maximum exceeds 1.02897254.
−t

Theorem 4 (Proportional cuts). Let 0 < α ≤ 1 and IU (α) = supt>0 −tα − ln 1−et
(Cramér rate
function of the uniform law, below its mean). Then the Santaló parameter of Kn+ (αn) tends to
min(α, 12 ), and



2




e−IU (α)
, 0 < α < 12 ,
+
+
π
4α(1
−
α)
Eff ∞ (α) := lim Eff n (Kn (αn)) =
(8)
n→∞


1
2,
2 ≤ α ≤ 1.
π
e
2
+
On (0, 12 ) the function Eff +
∞ is strictly increasing, from 2π at 0 (the simplex value) to π (the cube
value).
To compare Kn+ (r) with symmetric bodies we use the following classical values [8, 3]: for
the root lattices An , Dn (n ≥ 3), the Voronoi
cell V (L) is the polar of the root polytope P (L),
√
√
n n
n+1 2n
Voln V (An ) = n + 1, Voln P (An ) = n! n , Voln V (Dn ) = 2, Voln P (Dn ) = 2 (2n!−n) (here

2n
175 63
P (Dn ) = {∥x∥∞ ≤ 1, ∥x∥1 ≤ 2}). Hence MS (V (An )) = n+1
n!
n ( 12 , 5 for n = 4, 5) and
n+1

n

−n) 40
MS (V (Dn )) = 2 (2
( 3 , 16, 72
has MS = m2 sin2 (π/m):
n!
5 for n = 3, 4, 5).√The regular m-gon
√
√
RegPent = 25
5) and, for the octagon, P2 ( 2) = 32 − 16 2. Finally MS (B22 ) = π 2 ,
8 (5 −
16 2
3
MS (B2 ) = 9 π .

Theorem 5 (Ladders for n ≤ 5). The following 20 strict inequalities between volume products hold:
√
n = 2 : ∆2 < Q2 < K2+ (r∗ ) < RegPent < P2 ( 2) < B22 ,
n=3:

3
∆3 < K3+ ( 32 ) < Q3 < K3+ ( 49
20 ) < V (D3 ) < B2 ,

n=4:

∆4 < K4+ (2) < Q4 < K4+ ( 109
40 ) < V (A4 ) < V (D4 ),

n=5:

∆5 < K5+ ( 52 ) < Q5 < K5+ ( 72 ) < V (A5 ) < V (D5 ).

109 7
The values 49
20 , 40 , 2 are short rationals close to the numerically located maximisers of r 7→
MS (Kn+ (r)) for n = 3, 4, 5 (approximately 2.445, 2.70, 3.53); any r with MS (Kn+ (r)) > MS (Qn )
would serve. Note that for n = 4, 5 these cuts remove more than one unit (ε = n − r ≥ 1), so
Theorem 2(a), which is local, does not apply; they are handled by direct computation in Section 5.

3


3

Proofs of Theorems 1 and 2

We use two general facts.
Lemma 6. Let K be a convex body. Then c 7→ Voln ((K − c)◦ ) is convex on int K. If K is invariant
under a finite group G of linear maps, then minc∈int K Voln ((K − c)◦ ) is attained at a G-fixed point.
In particular, for K = Kn+ (r),
MS (Kn+ (r)) = Voln (Kn+ (r)) · D(r),

D(r) :=

inf

0<s<min(1,r/n)

Vd (n, r, s),

and s 7→ Vd (n, r, s) is convex.
Proof. For c ∈ int K, Voln ((K − c)◦ ) = n1 S n−1 (hK (θ) − ⟨c, θ⟩)−n dθ, where hK is the support
function. The integrand is a convex function (t 7→ t−n is convex on (0, ∞)) of an affine function of
c, so the integral is convex in c. If g ∈ G then (K − gc)◦ = ((K − c)◦ ) transformed by g −∗ , which
has the same volume since | det g| = 1 for a finite group. Averaging c over G gives a G-fixed point c̄
with Voln ((K − c̄)◦ ) ≤ Voln ((K − c)◦ ) by convexity. For Kn+ (r) and G = Sn the fixed points are the
diagonal points s1, and s1 ∈ int Kn+ (r) iff 0 < s < min(1, r/n).
R

Lemma 7 (Tangent sandwich). Let f be convex and differentiable on an open interval J, and
s1 < s2 in J with f ′ (s1 ) < 0 < f ′ (s2 ). Then inf J f is attained in (s1 , s2 ) and, for every su ∈ J,
f (s1 ) + f ′ (s1 )(s2 − s1 ) ≤ inf f ≤ f (su ).
J

Proof. f ′ is non-decreasing, so f decreases left of s1 and increases right of s2 , and the infimum is a
minimum at some s† ∈ (s1 , s2 ). By convexity f (s† ) ≥ f (s1 ) + f ′ (s1 )(s† − s1 ) ≥ f (s1 ) + f ′ (s1 )(s2 − s1 ),
using f ′ (s1 ) < 0 and s† − s1 < s2 − s1 . The upper bound is trivial.
Proof of Theorem 1. (a) is the classical inclusion-exclusion formula for the distribution function of a
sum of uniforms (Irwin-Hall).
(b) Kn+ (r) − s1 is defined by ⟨−ei , x⟩ ≤ s, ⟨ei , x⟩ ≤ 1 − s (1 ≤ i ≤ n) and ⟨1, x⟩ ≤ r − ns, all
right-hand sides positive. Hence its polar is the convex hull of the 2n + 1 points −s−1 ei , (1 − s)−1 ei ,
w, and the vertices of the polar are exactly the points coming from irredundant inequalities. For
1 < r < n each inequality is irredundant: removing it enlarges the set, as shown by a point that
violates only that inequality, namely −ηei for xi ≥ 0; (1 + η)ei for xi ≤ 1 (feasible for the others
P
when 0 < η < r − 1); and θ1 with r/n < θ ≤ 1 for
xi ≤ r (this needs r < n). Thus there are
exactly 2n + 1 vertices. (For r ≤ 1 the constraints xi ≤ 1 are implied by the others, and for r = n
the sum constraint is; the formula below remains valid since it is derived from the convex hull, not
from the vertex count.)
The 2n points vi− = −s−1 ei , vi+ = (1 − s)−1 ei span the cross-polytope Bs with Voln Bs =
Q
1
1
−1 + (1 − s)−1 ) =
i (s
n!
n! sn (1−s)n . Its facets FS are indexed by S ⊆ {1, . . . , n} (the coordinates
where the negative vertex is used); with |S| = j, FS lies in {⟨uS , y⟩ = 1} where (uS )i = −s for i ∈ S
and 1 − s otherwise. Then
⟨uS , w⟩ − 1 =

(n − j)(1 − s) − js
n−j−r
−1=
,
r − ns
r − ns

so w lies strictly beyond FS iff j < n − r, independently of s. The convex hull of Bs ∪ {w} is Bs
together with the pyramids conv(FS ∪ {w}) over the facets visible from w; these pyramids have
disjoint interiors (a standard fact for the convex hull of a polytope and one exterior point). The
1
cone conv({0} ∪ FS ) has volume n! sj (1−s)
n−j and height 1/|uS |, and the pyramid over FS with apex
n
1
w has height (⟨uS , w⟩ − 1)/|uS |; so its volume is n−j−r
r−ns · n! sj (1−s)n−j . Summing over the j sets S
with |S| = j and 0 ≤ j ≤ ⌊n − r⌋ (a term with j = n − r vanishes) gives the first line of (3). Writing
j sn−j
n
1
j n−j = P(Y = j) gives the second line.
= (1−s)
s
sn (1−s)n and recognising j (1 − s) s
sj (1−s)n−j


4


Proof of Theorem 2. (a) For 0 < ε < 1 only j = 0 contributes, Voln (Kn+ (n − ε)) = 1 − εn /n!, and
n! Vd (n, n − ε, s)
1
ε
=
+
.
4n
(4s(1 − s))n 4n (n − ε − ns)(1 − s)n
ε
With s = 12 − δ, the first term is (1 − 4δ 2 )−n ≥ 1 + 4nδ 2 , and the second equals n2n−1
(1 + 2δ − 2ε
n )(1 +

−1
ε
1
ε
2δ)n
, which is n2n−1 (1 + O(ε + |δ|)) for |δ| ≤ 4 . Taking δ = 0 gives mins ≤ 1 + n2n−1 + O(ε2 ).
ε
ε
Conversely, for |δ| ≤ 14 the sum is at least 1 + n2n−1
+ 4nδ 2 − Cε|δ| − Cε2 ≥ 1 + n2n−1
− C ′ ε2
1
3 −n
4
(minimise the quadratic in |δ|), while for |δ| > 4 the first term alone is ≥ ( 4 ) ≥ 3 . Hence the
ε
minimum over s is 1 + n2n−1
+ O(ε2 ). Multiplying by 1 − εn /n! = 1 + O(ε2 ) gives (4).
+
The perturbation Kn (n − ε) is not centrally symmetric, so (4) is outside the scope of the local
minimality theorem of [21]; it neither follows from nor implies that result.
(b) Fix k. On each of the intervals [k − η, k] and [k, k + η], Vd (n, r, s) is given by (3) with a fixed
index range and is a rational function of (r, s), smooth for s in a compact neighbourhood N of s∗ (k)
inside the feasible range. The minimiser s∗ (r) is unique (strict convexity, [22, 19]) and depends
continuously on r, so for r near k the infimum D(r) is attained in N . Danskin’s theorem [9] then gives
D′ (k ± ) = ∂r Vd± (k, s∗ ), the one-sided partial derivatives of the two rational expressions. They differ

(k−r)+
n
1
only in the j = n − k term nk n!(r−ns)s
n−k (1−s)k , whose r-derivative at r = k is − k n!(k−ns)sn−k (1−s)k

from the left and 0 from the right. Since Voln (Kn+ (r)) is C 1 (the Irwin-Hall density is continuous for
n ≥ 2), the product rule gives (5). For k = 1: M is constant (= MS (∆n )) on (0, 1], so M ′ (1− ) = 0;
(n+1)n+1
1
n
at r = 1 the Santaló point is the centroid, s∗ = n+1
, and (5) evaluates to (n!)
= MS (∆n ).
2 ·
n
′
−
′
+
A local maximum would require M (k ) ≥ 0 ≥ M (k ), which contradicts (5).
(c) For n = 2 and 1 < r < 2, Vol2 (K2+ (r)) = Vp (r) := (4r − r2 − 2)/2 and, from (3) with j = 0
only and the identity (r − 2s) + (2 − r)s2 = (rs + r − 2s)(1 − s),
Vd (2, r, s) =

rs + r − 2s
2s2 (1 − s)(r − 2s)

,

0 < s < r/2.

On (0, 1], M ≡ 27
4 , and M (2) = 8. By the bracket proved at the end of this proof, M (r) > 8.34 on
[1.628, 1.629], so M attains its maximum over (0, 2] in (1, 2), at a point where M ′ = 0. By Danskin’s
theorem with a unique minimiser, M is differentiable on (1, 2) with M ′ (r) = ∂r (Vp Vd )(r, s∗ (r)), and
∂s Vd (r, s∗ (r)) = 0. So (r, s∗ (r)) is a common zero of the numerators N1 (r, s) of ∂s Vd and N2 (r, s) of
∂r (Vp Vd ), whose denominators do not vanish in the domain. A common zero forces the resultant to
vanish, and a direct computer-algebra computation gives Ress (N1 , N2 ) = 32r4 P (r). Hence every
critical point in (1, 2) is a root of P .
1629
3059
3060
Real roots. P (1) = 1 > 0, P ( 1628
1000 ) > 0 > P ( 1000 ), P (2) = −8 < 0, P ( 1000 ) < 0 < P ( 1000 )
(exact integer evaluations). A Sturm sequence shows that P has exactly two real roots. Thus
r∗ ∈ (1.628, 1.629) is the unique root in (1, 2), hence the unique critical point and the unique
maximiser.
Irreducibility. gcd(5, 42, 146, 280, 308, 176, 40) = 1. Modulo 3, 2P ≡ r6 + r4 + r3 + r2 + 2r + 2,
and an exhaustive check shows that this polynomial has no root in F3 and no monic factor of degree
2 or 3 over F3 (there are 9 and 27 candidates), so it is irreducible over F3 . Suppose P = AB in Q[r]
with 1 ≤ deg A ≤ deg B. By Gauss’s lemma we may take A, B ∈ Z[r]. The leading coefficients of A
and B multiply to 5, which is prime to 3, so reducing modulo 3 preserves both degrees and gives a
factorisation of P mod 3 with a factor of degree 1, 2 or 3, a contradiction. (The finite check over F3
is mechanised; this lifting argument is not.)
Two-sided bracket for M (r∗ ). By Theorem 1 and the identity above, for s fixed with 0 < s < 1

1
2s2
s + 1 + r−2s
the function r 7→ Vd (2, r, s) = 2s2 (1−s)
is decreasing on r > 2s, and the feasible
range of s grows with r; hence D is non-increasing on (1, 2). Also Vp is increasing on (1, 2), since
1629
11
Vp (r2 ) − Vp (r1 ) = 12 (r2 − r1 )(4 − r1 − r2 ). For every r ∈ [ra , rb ] = [ 1628
1000 , 1000 ], Lemma 7 with s1 = 25 ,
s2 = 23
50 gives
Vp (ra ) Vd (2, rb , s1 ) + ∂s Vd (2, rb , s1 )(s2 − s1 ) ≤ M (r) ≤ Vp (rb ) Vd (2, ra , s1 ),


and these two rational numbers lie in (8.3431, 8.4071) (Table 1, first row).
5


4

Proofs of Theorems 3 and 4

Proof of Theorem 3. (a) From φ′ = −uφ we get h′ (u) = −φ(u)/u2 < 0, so (ln h)′ = −1/q with
q(u) := u2 Φ(u)/φ(u) + u > 0, and
q ′ (u) = (u3 + 2u)

Φ(u)
+ u2 + 1 > 0.
φ(u)

Hence (ln h)′′ = q ′ /q 2 > 0 and gβ′′ = 2 + q ′ /q 2 > 2. As u → 0+ , h(u) → ∞; as u → ∞, (u − 2β)2 → ∞
while h → 1. So gβ has a unique minimiser u(β), characterised by 2(u − 2β) = φ(u)/(u2 h(u)) > 0,
so u(β) > max(0, 2β).
√
√
1
(b) Put rn = n2 +β n. Since EUi = 12 and Var Ui = 12
, the CLT gives Voln (Kn+ (rn )) → Φ(2 3β).
2
√
√
√ , u ∈ (0, n + 2β); then rn − ns = u n, 4s(1 − s) = 1 − (u−2β) , and
Reparametrise s = 12 − u−2β
2
n
2 n
by Theorem 1
Fn (u) :=

E[(n − rn − Ys )+ ] 
n! Vd (n, rn , s) 
(u − 2β)2 −n 
1
+
.
=
1
−
u√
4n
n
2 n

1
−1/2 ) uniformly. Let
Uniform convergence
p on compacts. Fix [a, b] ⊂ (0, ∞). There s = 2 + O(n
W = (EYs − Ys )/ ns(1
bounded uniformly).
p − s) (mean 0, variance 1, third absolute moment
Then n − rn − Ys = ns(1 − s) (W − t) with t = √ u
= u + O(n−1 ). Writing E(W − t)+ =
2

s(1−s)

∞
t P(W > x)dx + M P(W > x)dx, the Berry-Esseen theorem [4, 11] bounds the error of the first
integral against Z ∼ N (0, 1) by C(M − t)n−1/2 , and Chebyshev’s inequality bounds both tails
by 1/M ; with M = n1/4 we get |E(W − t)+ − E(Z − u)+ | ≤ Cn−1/4 uniformly on [a, b]. Since
2
E(Z −u)+ = φ(u)−u(1−Φ(u)) we have 1+E(Z −u)+ /u = h(u), and (1−(u−2β)2 /n)−n → e(u−2β)
uniformly; hence Fn → F∞ := egβ uniformly on [a, b].
Tails. Let L = 2F∞ (u(β)). Right:
the bracket in Fn is ≥ 1 and (1 − x)−n ≥ enx , so Fn (u) ≥
√
2
e(u−2β) ≥ L for u ≥ b := 2|β| + ln L + 1. Left: for u ≤ 12 and n large, s ∈ ( 14 , 34 ), t ≤ 1, and
√
2 s(1−s)
1
1
1
Berry-Esseen gives P(W > 2) ≥ 100 , so E(W − t)+ ≥ 100 and Fn (u) ≥ 100u ≥ 120u
≥ L for
1
1
u ≤ a := min( 2 , 120L ). Since Fn (u(β)) → L/2, for large n all minimisers of Fn lie in [a, b], where
uniform convergence gives min Fn → min F∞ . This proves (7). Since F∞ has a unique minimiser
on [a, b] and Fn → F∞ uniformly there, the minimisers of Fn converge to u(β), which is the stated
expansion of s∗ .
(c) This is a rigorous numerical computation in exact rational arithmetic. Rational enclosures of
1
π come from Machin’s formula π = 16 arctan 15 − 4 arctan 239
truncated with the alternating-series

RM

R

remainder; ex and Φ(x) = 12 + √12π

P (−1)k x2k+1
k 2k k!(2k+1)

are enclosed by Taylor polynomials with explicit

4503
remainder bounds; square roots by Newton brackets [x/y, y]. For β ∈ {0, 10000
} we bisect to rationals
−12
′
′
u1 < u2 , u2 − u1 < 10 , at which the enclosures certify gβ (u1 ) < 0 < gβ (u2 ), so u(β) ∈ (u1 , u2 ).
2
2
Because u 7→ e(u−2β) is increasing and h is decreasing on u >
2β, e(u1 −2β) h(u2 ) ≤ min egβ ≤
√
2
e(u2 −2β) h(u1 ). Multiplying by enclosures of Φ(0) = 12 , resp. Φ(2 3β), yields (c). The computation
is C07 in scripts/verify_zero_float.py; we obtain u(0) ∈ (0.501647529160, 0.501647529161) and
4503
u( 10000
) ∈ (1.009404019177, 1.009404019178).
(d) Write m(β) = minu egβ (u) . The function (u, β) 7→ (u − 2β)2 + ln h(u) is jointly convex on
(0, ∞) × R by (a), so ln m, its partial minimum, is a finite convex function on R, hence continuous.
By the envelope theorem (ln m)′ (β) = −4(u(β) − 2β), which gives the formula in Remark 1.
gβ (2β) = h(2β) → 1. With
β
√ → +∞: h > 1 (it decreases to 1), so m(β) ≥ 1; and m(β) ≤ e
Φ(2 3β) → 1, RCLT → 1.
β → −∞: write b = −β ≥ 1 and take u = 1/b. Then (u − 2β)2 = 4b2 +√ 4 + b−2 ≤ 4b2 + 5
√
2
√ 3b) ≤ e−6b . Hence
and h(1/b) ≤ 1 + bφ(0) ≤ 1 + b, while Mills’ inequality gives Φ(−2 3b) ≤ φ(2
2 3b
2

RCLT (β) ≤ e5 (1 + b)e−2b → 0.
By (c) there is a point where RCLT > 1.02897, and by the limits there is T with RCLT < 1
outside [−T, T ]. A continuous function on [−T, T ] attains its maximum, and the set of maximisers
is closed and contained in [−T, T ].
6


Figure 1: (a) MS (Kn+ (r))/MS (Qn ) against α = r/n for n = 2, . . . , 5; open circles mark integer
kinks, stars the numerical maximisers. (b) RCLT (β) with finite-n curves (n = 10, 40). Floating-point
plots, for illustration only.
Proof of Theorem 4. Since Eff n (Qn ) = (4n /(n!ωn2 ))1/n → π2 by Stirling’s formula, it suffices to find
lim(MS (Kn+ (αn))/MS (Qn ))1/n . Write ρn (s) := n!Vd (n, αn, s)/4n = (4s(1 − s))−n Bn (s), where
Bn (s) ≥ 1 is the bracket in (3).
P
Ui about n2 , 12 ≤ Voln (Kn+ (αn)) ≤ 1. Lower bound:
Case 12 ≤ α ≤ 1. By symmetry of
1
1
ρn (s) ≥ 1. Upper bound: sn = 2 − 2√n is feasible, (4sn (1 − sn ))−n = (1 − n1 )−n → e, and since
√
√
2
r−nsn ≥ 12 n and (n−r−Y )+ ≤ n, Bn (sn ) ≤ 1+2 n. So the n-th root tends to 1 and Eff +
∞ (α) = π .
√
Location of s∗ : for |s − 12 | ≥ δ, ρn (s) ≥ (1 − 4δ 2 )−n , which exceeds e(1 + 2 n) ≥ min ρn for large n;
hence s∗ → 21 .
Case 0 < α < 21 . By Cramér’s theorem [10], Voln (Kn+ (αn))1/n → e−IU (α) . Feasible s satisfy
s < α < 21 , so ρn (s) ≥ (4s(1 − s))−n ≥ (4α(1 − α))−n . At sn = α − n1 we have r − nsn = 1,
Bn (sn ) ≤ 1 + n and (4sn (1 − sn ))−1 → (4α(1 − α))−1 . Hence (min ρn )1/n → (4α(1 − α))−1 , which
gives (8). For s ≤ α − δ, ρn (s)1/n ≥ (4(α − δ)(1 − α + δ))−1 , which is strictly larger than the limit,
so s∗ > α − δ for large n; with s∗ < α this gives s∗ → α.
Monotonicity. The supremum defining IU (α) is attained at the unique t = t(α) > 0 with
α = 1t − et1−1 , and IU′ (α) = −t(α). With x = t/2 and L(x) = coth x − x1 ∈ (0, 1) one has α = 1−L(x)
,
2
1 − 2α = L(x), 4α(1 − α) = 1 − L(x)2 , and
d
1 − 2α
2x(1 − L2 ) − 4L
ln Eff +
(α)
=
t
−
=
.
∞
dα
α(1 − α)
4α(1 − α)
x
Since 1 − L2 = − sinh12 x + 2 coth
− x12 , the coth terms cancel:
x

x(1 − L(x)2 ) − 2L(x) =

1
x
sinh2 x − x2
−
=
> 0,
x sinh2 x
x sinh2 x

+ +
x2k+1
e
+
k≥0 (2k+1)! > x for x > 0. As α → 0 , IU (α) = − ln(eα)+o(1), so Eff ∞ (0 ) = 2π ,
−
2
the limiting efficiency of ∆n . As α → 12 , t → 0, IU → 0 and Eff +
∞ → π.

because sinh x =

5

P

Proof of Theorem 5

Proof of Theorem 5. Each of the 20 inequalities is reduced to a comparison of explicit rational
numbers. All quantities below are exact rationals obtained by evaluating the closed forms of
Theorem 1; decimals are rounded outward (lower bounds down, upper bounds up).
7


Table 1: Two-sided brackets LB ≤ MS ≤ UB for the Kn+ rungs. Columns: primal volume Vp ; tangent
points s1 < s2 ; f ′ (s1 ) (rounded up) and f ′ (s2 ) (rounded down), confirming f ′ (s1 ) < 0 < f ′ (s2 ); LB
(rounded down); upper-bound centre su ; UB (rounded up). (∗): uniform bracket from the proof of
1629
Theorem 2(c), with Vp and f evaluated at ra = 1628
1000 and rb = 1000 as stated there. Generated by
scripts/verify_zero_float.py.
Body

Vp

s1

s2

f ′ (s1 )

f ′ (s2 )

LB

su

UB

K2+ (r∗ )

∗

0.6345

8.3431

−7.3020

7.4160

9.9308

−5.9584

0.4882

10.9856

−14.8994

2.6790

9.2228

−0.0292

11.8475

11.0148

−13.7516

24.4894

7.7285

−6.9714

2.8196

8.7639

11
25
71
200
23
50
3
8
23
50
39
100
23
50

8.4071

1
2
46669
48000
1
2
54733363
61440000
1
2
1801
1920

23
50
9
25
12
25
19
50
12
25
2
5
12
25

−3.0922

K3+ ( 32 )
K3+ ( 49
20 )
+
K4 (2)
K4+ ( 109
40 )
+ 5
K5 ( 2 )
K5+ ( 72 )

11
25
7
20
23
50
37
100
23
50
19
50
23
50

9.9581
11.1016
9.2708
11.0154
7.8415
8.8948

Brackets for the Kn+ rungs. For (n, r) in Table 1, let f (s) = Vd (n, r, s) on J = (0, min(1, r/n)).
By Lemma 6, f is convex and MS (Kn+ (r)) = Vp · inf J f with Vp = Voln (Kn+ (r)). All listed centres
lie in J, and the table records f ′ (s1 ) < 0 < f ′ (s2 ). Lemma 7 gives
LB := Vp f (s1 ) + f ′ (s1 )(s2 − s1 ) ≤ MS (Kn+ (r)) ≤ Vp f (su ) =: UB.


Here f ′ is obtained by differentiating (3) term by term. With
1
,
T0 =
n
n! s (1 − s)n
we have
f ′ (s) = T0

 n

1−s

!

Tj =

n−j−r
n
,
j n! (r − ns) sj (1 − s)n−j

⌊n−r⌋

−

 n
X
n
j n − j
+
Tj
− +
.
s
r − ns s 1 − s
j=0
3

+ 49
The primal volumes are: Vp = 12 at r = n2 (symmetry of Ui ); Vp = 1 − (11/20)
= 46669
6
48000 for K3 ( 20 );
1
4 = 54733363 for K + ( 109 ); and V = 1 − 1 ( 3 )5 − 5( 1 )5 = 1801 for K + ( 7 )
Vp = 1 − 24
( 51 )4 − 4( 11
p
4 40
5 2
40 )
120 2
2
1920
P 40
P61440000
(using P( Ui ≤ r) = 1 − P( Ui ≤ n − r)). For K2+ (r∗ ), r∗ is irrational, and we use the uniform
1629
∗
bracket from the proof of Theorem 2(c), valid on all of [ 1628
1000 , 1000 ] ∋ r .
27 64 3125 46656
32 128
Comparison values. MS (∆n ) = 4 , 9 , 576 , 14400 and MS (Qn ) = 8, 32
n = 2, 3, 4, 5;
3 , 3 , 15 for√
the Voronoi values
√ are listed before Theorem 5. For the irrational ones we use 2.23606 < 5 < 2.23607
and 1.41421 <√ 2 < 1.41422 (checked by squaring), which give 8.63728 < RegPent < 8.63732 and
2
9.37248 < P2 ( 2) < 9.37264, and Archimedes’ bound π > 223
71 [2], which gives π > 9.8649 and
16 2
16
9 π > 9 · 9 = 16 (already π > 3 suffices for the latter).
The chains. Reading off Table 1:
• n =√2: 6.75 < 8 < 8.3431 ≤ M (r∗ ) ≤ 8.4071 < 8.63728 < RegPent < 8.63732 < 9.37248 <
P2 ( 2) < 9.37264 < 9.8649 < π 2 .
32
40
16 2
• n = 3: 64
9 < 7.12 < 9.9308 ≤ · ≤ 9.9581 < 3 < 10.9856 ≤ · ≤ 11.1016 < 3 < 16 < 9 π .
32
175
• n = 4: 3125
576 < 5.43 < 9.2228 ≤ · ≤ 9.2708 < 3 < 11.0148 ≤ · ≤ 11.0154 < 12 < 16.
46656
128
63
• n = 5: 14400 < 3.25 < 7.7285 ≤ · ≤ 7.8415 < 15 < 8.7639 ≤ · ≤ 8.8948 < 5 < 72
5 .
128
40
175
63
(Here 32
>
10.666,
>
8.533,
<
13.34,
>
14.58,
=
12.6.)
This
proves
all
20
inequalities.
3
15
3
12
5
∗
The upper rung RegPent > M (r ) is also a consequence of the Meyer-Reisner theorem [20], since
K2+ (r∗ ) is a non-regular pentagon.

P

Remark 2. Every number in Table 1 can be recomputed from (3) with any exact-rational arithmetic
system; the only non-elementary inputs are Lemma 6, Lemma 7, the classical volume formulas
quoted before Theorem 5, and π > 223
71 .
8


e
2
Figure 2: (a) Eff +
∞ (α)√from 2π to π with finite-n values (n = 12, 40). (b) Finite-n ratios at r = n/2
and r = n/2 + 0.4503 n up to n = 160. Floating-point plots, for illustration only.

Figure 3: Efficiencies Eff n of the bodies in the n = 2 and n = 4 ladders of Theorem 5 (floating-point
values, for illustration).

6

Computational checks and their scope

The proofs above are complete on paper except for three finite computations, each of which is
elementary and reproducible with any computer algebra system: the exact rational evaluations
behind Table 1; the resultant Ress (N1 , N2 ) = 32r4 P (r) and the Sturm count in Theorem 2(c); and
the interval enclosures of Theorem 3(c). The accompanying bundle contains three independent
implementations, with the following scope.
Availability. The accompanying bundle contains scripts/verify_zero_float.py, tests/
test_all.py, the Lean project lean/ (EqPuzzleSimplexCube/Basic.lean, Audit.lean), the generated certificates certificates/C01..C12.json, and a SHA256SUMS manifest. The Lean development
builds with lake build --wfail; #print axioms reports only propext and Quot.sound (or no
axioms) for all 17 theorems, and there is no sorry.

References
[1] M. Alexander, M. Fradelizi, and A. Zvavitch, Polytopes of maximal volume product, Discrete
Comput. Geom. 62 (2019), 583-600.
9


Table 2: What each computational artifact checks, and what it does not.
Artifact

Checks

Does not check

Exact rational
script (verify_
zero_float.py,
Python standard
library, fractions
only; no
floating-point
literals or
operations)
Lean 4.36.0, core
library only (no
Mathlib)

Table 1 (and writes it), the 20 rational
comparisons, the F3 factor search, the
sign changes of P , and the enclosures of
Theorem 3(c) with π, ex , Φ enclosed as
described there.

Theorem 1 and Lemmas 6, 7 (used as
proved above); the resultant and
Sturm count.

Integer polynomial identities used in
Theorems 1 and 2(c); the F3 factor
search; sign changes of P ; exact rational
evaluation (by decide) of the closed
forms at the points of Table 1 and the
20 resulting rational inequalities;
feasibility of all centres.
Independent sanity checks: hull volumes
and vertex counts versus (3),
unconstrained Santaló search, the
resultant and Sturm count (SymPy),
the CLT and Cramér constants, Voronoi
volumes, Remark 1.

Lean core has no real numbers:
nothing about convexity, polarity,
volumes, Φ, e or π is formalised. The
identification of the closed forms with
volumes, the Gauss-lemma lift from
F3 to Q, and π > 223
71 are paper
inputs.
Not proofs; no statement of the paper
relies on floating-point output, apart
from the explicitly labelled numerical
observations.

Floating-point and
CAS tests (pytest:
SciPy ConvexHull,
SymPy, mpmath)

[2] Archimedes, Measurement of a Circle; see T. L. Heath, The Works of Archimedes, Cambridge
University Press, 1897, 91-98.
[3] F. Ardila, M. Beck, S. Hoşten, J. Pfeifle, and K. Seashore, Root polytopes and growth series of
root lattices, SIAM J. Discrete Math. 25 (2011), 360-378.
[4] A. C. Berry, The accuracy of the Gaussian approximation to the sum of independent variates,
Trans. Amer. Math. Soc. 49 (1941), 122-136.
[5] J. Bourgain and V. D. Milman, New volume ratio properties for convex symmetric bodies in
Rn , Invent. Math. 88 (1987), 319-340.
[6] S. Campi and P. Gronchi, On volume product inequalities for convex sets, Proc. Amer. Math.
Soc. 134 (2006), no. 8, 2393-2402.
[7] S. Chen, Y. Li, D. Xi, and Z.-F. Xu, The Mahler conjecture in three dimensions, preprint,
arXiv:2605.09334 (2026).
[8] J. H. Conway and N. J. A. Sloane, Sphere Packings, Lattices and Groups, 3rd ed., Springer,
New York, 1999.
[9] J. M. Danskin, The Theory of Max-Min and Its Application to Weapons Allocation Problems,
Springer, Berlin, 1967.
[10] A. Dembo and O. Zeitouni, Large Deviations Techniques and Applications, 2nd ed., Springer,
2010.
[11] C.-G. Esseen, On the Liapounoff limit of error in the theory of probability, Ark. Mat. Astron.
Fys. 28A (1942), 1-19.
[12] M. Fradelizi, M. Meyer, and A. Zvavitch, An application of shadow systems to Mahler’s
conjecture, Discrete Comput. Geom. 48 (2012), 721-734.
10


[13] M. Fradelizi, M. Meyer, and A. Zvavitch, Volume product, in: Harmonic Analysis and Convexity
(A. Koldobsky and A. Volberg, eds.), De Gruyter, Berlin, 2023; arXiv:2301.06131.
[14] H. Iriyeh and M. Shibata, Symmetric Mahler’s conjecture for the volume product in the
3-dimensional case, Duke Math. J. 169 (2020), no. 6, 1077-1134.
[15] J. Kim and S. Reisner, Local minimality of the volume-product at the simplex, Mathematika
57 (2011), 121-134.
[16] G. Kuperberg, From the Mahler conjecture to Gauss linking integrals, Geom. Funct. Anal. 18
(2008), no. 3, 870-892.
[17] K. Mahler, Ein Minimalproblem für konvexe Polygone, Mathematica (Zutphen) B 7 (1939),
118-127.
[18] K. Mahler, Ein Übertragungsprinzip für konvexe Körper, Časopis Pěst. Mat. Fys. 68 (1939),
93-102.
[19] M. Meyer and A. Pajor, On the Blaschke-Santaló inequality, Arch. Math. 55 (1990), no. 1,
82-93.
[20] M. Meyer and S. Reisner, Shadow systems and volumes of polar convex bodies, Mathematika
53 (2006), no. 1, 129-148.
[21] F. Nazarov, F. Petrov, D. Ryabogin, and A. Zvavitch, A remark on the Mahler conjecture: local
minimality of the unit cube, Duke Math. J. 154 (2010), no. 3, 419-430.
[22] L. A. Santaló, An affine invariant for convex bodies of n-dimensional space, Portugaliae Math.
8 (1949), 155-161.

11
