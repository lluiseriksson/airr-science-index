# Integral Formulas, Symmetry Breaking, and Extremal Phase Transitions for Slabs and Non-Central Sections of the Cross-Polytope

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-12G4XNK77M8A9APS/](https://airr.science/papers/ARR-2026-12G4XNK77M8A9APS/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-12G4XNK77M8A9APS/ARR-2026-12G4XNK77M8A9APS-v1.pdf](https://airr.science/papers/ARR-2026-12G4XNK77M8A9APS/ARR-2026-12G4XNK77M8A9APS-v1.pdf)
- **AIRR Identifier:** `ARR-2026-12G4XNK77M8A9APS` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Convex and Discrete Geometry, Formal verification
- **Keywords:** cross-polytope, non-central sections, Konig problem, convex geometry, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.40/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202612g4xnk77m8a9aps.v1](https://n2t.net/ark:/77985/a1arr202612g4xnk77m8a9aps.v1)

## How to Cite

> Lluis Eriksson (2026). Integral Formulas, Symmetry Breaking, and Extremal Phase Transitions for Slabs and Non-Central Sections of the Cross-Polytope. AIRR.SCIENCE, ARR-2026-12G4XNK77M8A9APS (v1). https://airr.science/papers/ARR-2026-12G4XNK77M8A9APS/

```bibtex
@article{arr_2026_12g4xnk77m8a9aps,
  author  = {Lluis Eriksson},
  title   = {{Integral Formulas, Symmetry Breaking, and Extremal Phase Transitions for Slabs and Non-Central Sections of the Cross-Polytope}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-12G4XNK77M8A9APS (v1)},
  url     = {https://airr.science/papers/ARR-2026-12G4XNK77M8A9APS/},
}
```

## Abstract

We study symmetric slabs and parallel hyperplane sections of the cross-polytope B_1^n in connection with Hermann K\"onig's AIM Problem~1.48(d). An exponential representation of the uniform measure gives Fourier, contour and residue formulas for the slab tail and the section volume, with a separate value for a supporting facet. A Hermite-Genocchi formula expresses the tail as a simplex average and leads to a complete classification of slab extrema in dimension two. For n 3 and 0<t<1, we determine the minimizing directions outside the interval (t_tan(n),t_S^ex(n)) of width O((n)/n). The diagonal v_n minimizes below this interval and the coordinate vector e_1 above it, including the respective endpoints. Their slab volumes cross at t_*(n) with n t_*(n) c_* 2.376428. The coordinate vector also maximizes the section volume for t_V^ex(n) t < 1, where t_V^ex(n) 6(n)/n. For maximal slabs, full containment gives all maximizers for 1/ n t < 1. For n 7 the diagonal already maximizes on [t_tan^+(n),1/ n). The global classification remains open for 0<t<1/ n when 3 n 6 and for 0<t<t_tan^+(n) when n 7. The coordinate vector changes from a strict local maximum to a strict local minimum at 2/(n+2). On an explicit interval above this threshold, a one-spike direction maximizes among directions with exactly one |a_j|>t and strictly beats both e_1 and v_n. Lean~4.36.0 verifies 26 algebraic identities and inequalities, and exact rational arithmetic certifies the numerical bounds.

## Full Text

AIRR.SCIENCE · ARR-2026-12G4XNK77M8A9APS v1 [Mathematics] 16 Dec 2026

Integral Formulas, Symmetry Breaking, and Extremal
Phase Transitions for Slabs and Non-Central Sections
of the Cross-Polytope
Lluis Eriksson
December 2026

Abstract
We study symmetric slabs and parallel hyperplane sections of the cross-polytope B1n in
connection with Hermann König’s AIM Problem 1.48(d). An exponential representation of
the uniform measure gives Fourier, contour and residue formulas for the slab tail and the
section volume, with a separate value for a supporting facet. A Hermite-Genocchi formula
expresses the tail as a simplex average and leads to a complete classification of slab extrema
in dimension two.
For n ≥ 3 and 0 < t < 1, we determine the minimizing directions outside the interval
(ttan (n), tex
S (n)) of width O((log n)/n). The diagonal vn minimizes below this interval and
the coordinate vector e1 above it, including the respective endpoints. Their slab volumes
cross at t∗ (n) with nt∗ (n) → c∗ ≈ 2.376428. The coordinate vector also maximizes the
ex
section volume for tex
V (n) ≤ t < 1, where tV (n) ≤ 6(log n)/n.
√
For maximal slabs, full containment gives √
all maximizers for 1/ n ≤ t < 1. For n ≥ 7
+
the diagonal already
maximizes on [ttan (n), 1/ n). The global classification remains open
√
for 0 < t < 1/ n when 3 ≤ n ≤ 6 and for 0 < t < t+
tan (n) when n ≥ 7. The coordinate
vector changes from a strict local maximum to a strict local minimum at 2/(n + 2). On
an explicit interval above this threshold, a one-spike direction maximizes among directions
with exactly one |aj | > t and strictly beats both e1 and vn . Lean 4.36.0 verifies 26 algebraic
identities and inequalities, and exact rational arithmetic certifies the numerical bounds.

1

Introduction and Main Results

Let B1n = {x ∈ Rn : nj=1 |xj | ≤ 1} denote the n-dimensional unit cross-polytope (the ℓn1 unit
ball), whose volume is voln (B1n ) = 2n /n!. For a unit direction a = (a1 , . . . , an ) ∈ S n−1 and a
threshold t ≥ 0, consider the normalized symmetric slab volume and the non-central hyperplane
section volume:
P

voln B1n ∩ {x ∈ Rn : |⟨a, x⟩| ≤ t}
Sn (a, t) :=
,
voln (B1n )


By symmetry of B1n , if Y
Sn (a, t) = 1 − 2Tn (a, t),

Vn (a, t) := voln−1 B1n ∩ {x ∈ Rn : ⟨a, x⟩ = t} .


is uniformly distributed on B1n , then
Tn (a, t) := P(⟨a, Y ⟩ > t),

Vn (a, t) = − voln (B1n )

(1)
∂
Tn (a, t) (2)
∂t

where the last identity uses the right derivative at
t = 0 and the left derivative at a supporting
R
facet. Indeed, slicing gives Tn (a, t) = voln (B1n )−1 t∞ Vn (a, u) du. For fixed a, the section volume
is continuous in the interior of the support by Brunn’s theorem. At b = ∥a∥∞ , the supporting
face is the convex hull of the signed coordinate vertices attaining b. As u ↑ b, the sections
approach this face in Hausdorff distance by compactness and dilation by u/b, so their volumes
1


√
converge to its (n − 1)-volume. This is zero unless every |aj | = b = 1/ n. In that case the face
is a facet, and the pyramid with this base and apex 0 has height b and volume 1/n!. Thus
√
n
= − voln (B1n ) ∂t− Tn (a, b),
∂t+ Tn (a, b) = 0.
(3)
Vn (a, b) =
(n − 1)!
Only the derivative identity in (2) requires this exception at positive t. Thus minimizing the slab
volume Sn (a, t) over a ∈ S n−1 is equivalent to maximizing the tail probability Tn (a, t), while
maximizing Sn (a, t) is equivalent to minimizing Tn (a, t). By sign and permutation symmetry of
P
B1n , we may assume without loss of generality that a1 ≥ a2 ≥ · · · ≥ an ≥ 0 with nj=1 a2j = 1.
We denote the coordinate direction by e1 = (1, 0, . . . , 0) and the main diagonal direction by
vn = √1n (1, . . . , 1).
For central sections (t = 0), Meyer and Pajor [9] established the Fourier integral formula
2n
Vn (a, 0) =
π(n − 1)!

Z ∞Y
n
0

1
dξ
1 + a2j ξ 2
j=1

√
and proved that x 7→ Vn ( x, 0) is Schur-convex on the unit simplex ∆n−1 = {x ∈ Rn≥0 :
Pn
j=1 xj = 1}, so that e1 maximizes and vn minimizes Vn (a, 0). At the 2007 AIM Workshop on
Fourier Analytic Methods in Convex Geometry, Hermann König posed Problem 1.48(d) [1]:
Find an integral formula for the slab-volume in B1n and for the non-central sections
of B1n . Find the extremal directions for the slabs in B1n .
n , where central sections and slabs were extensively analyzed
In contrast to the hypercube B∞
by Ball [2], Barthe and Koldobsky [4], and Moody, Stone, Zach, and Zvavitch [10], progress
n
on non-central sections
√ and slabs of B1 has been much more recent. Liu and Tkocz [8] proved
that for all t ≥ 1/ 2, the coordinate vector e1 maximizes the non-central section volume
Vn (a, t) (n ≥ 3) and minimizes the symmetric slab volume Sn (a, t) (n ≥ 2), using probabilistic
representations and explicit section formulas. König [6] developed integral representations
for non-central sections of the simplex, cross-polytope, and
√ cube, and
√ subsequently König [7]
extended the maximality of e1 for Vn (a, t) to the range 1/ 3 ≤ t ≤ 1/ 2 for n > 3. Notice that
for each fixed direction a ∈ S n−1 , Sn (a, t) = 2tVn (a, 0)/ voln (B1n ) + oa (t) as t → 0+ . The central
inequalities suggest that vn minimizes and e1 maximizes Sn (a, t) for small t. The first-order
expansion alone cannot
√ compare directions approaching either extremizer, since the leading gaps
tend to zero. For 1/ 2 ≤ t < 1, e1 minimizes Sn (a, t) and vn achieves full containment.
While explicit section representations for Vn (a, t) have appeared in Liu and Tkocz [8] and
König [6], in this paper we derive a unified family of exact formulas for both the symmetric slab
tail probability Tn (a, t) and the non-central section volume Vn (a, t) from a single SchechtmanZinn characteristic function, including the real Gil-Pelaez slab integral (4), the distinctness-free
Cauchy contour pair (6), and the new Hermite-Genocchi simplex expectation (8) with its explicit
survival polynomial Φn (r) (9). The representation yields different ranges for the minimum and
maximum slab problems. The primary minimal-slab and maximal-slab bifurcation thresholds
(tbif (n) = 2/(n + 2), ttan (n) ∼ ctan /n, and t∗ (n) ∼ c∗ /n) all occur at scale t = Θ(1/n), where
the rescaled projection n⟨a, Y ⟩ interpolates between a Laplace(1) law at a = e1 and
p a N (0, 2)
Gaussian law at a = vn (whereas the global Schur-concavity threshold rinfl (n) ∼ 6/n occurs
√
at scale Θ(n−1/2 ) and full containment occurs at 1/ n). Furthermore, the maximal slab
volume exhibits genuine symmetry breaking in every dimension n ≥ 2: global Schur-convexity
√
of x 7→ Sn ( x, t) fails instantaneously at every t ∈ (0, 1) for all n ≥ 3, and on the nonempty
√
interval (tbif (n), min(t∗ (n), 2/n)) (and throughout (tbif (n), 1/ n) for n ∈ {2, 3, 4}), the explicit
non-symmetric one-spike vector a∗ (n, t) strictly outperforms both e1 and vn .
We now state our six main theorems.

2


Theorem 1.1 (Exact Integral, Contour, Residue, and Hermite-Genocchi Formulas). Let n ≥ 2,
a ∈ S n−1 , and t > 0. In parts (a) and (b), the formulas for Vn exclude the facet case |a1 | =
√
· · · = |an | = t = 1/ n, where (3) applies instead. All formulas for Tn include this case.
(a) Real Fourier integrals. The slab tail probability and non-central section volume satisfy
1 1
Tn (a, t) = +
2 π

Z ∞
0

(1 + iut)n−1

Im Qn
2
2 2
j=1 (1 + iut) + u aj

2n
Vn (a, t) = −
π(n − 1)!

Z ∞
0

!

du
,
u

(4)

(iy)n−1 (t + iy)n−1
 dy.
Re Qn
2
2
j=1 (t + iy) − aj

(5)

!

Formula (5) extends continuously to t = 0, where the substitution y = 1/ξ recovers Meyer
and Pajor’s central section integral; at t = 0, Tn (a, 0) = 1/2 trivially (corresponding to
ψn,0 ≡ 1/2 on (0, ∞)).
(b) Cauchy contour and rational residue formulas. Let Ct ⊂ {s ∈ C : Re s > t} be any
positively oriented simple closed curve enclosing {|ak | : |ak | > t}. Then
1
Tn (a, t) =
2πi

1
2n
Vn (a, t) =
(n − 1)! 2πi

(s − t)n−1 sn−1
Qn
2 ds.
2
Ct
j=1 (s − aj )
(6)
In particular, whenever the magnitudes |ak | > t are pairwise distinct,
Tn (a, t) =

(s − t)n sn−1
Qn
2 ds,
2
Ct
j=1 (s − aj )

I

1 X (|ak | − t)n |ak |n−2
Q
,
2
2
2 k:|a |>t
j̸=k (ak − aj )

Vn (a, t) =

k

I

X (|ak | − t)n−1 |ak |n−2
2n−1
Q
.
2
2
(n − 1)! k:|a |>t
j̸=k (ak − aj )
k

(7)

√
(c) Hermite-Genocchi simplex expectation. Let gn,t (w) := 12 ( w − t)n+ w(n−2)/2 on [0, ∞),
and let Λ = (Λ1 , . . . , Λn ) be uniformly distributed on the standard simplex ∆n−1 . Then
gn,t ∈ C n−1 ([0, ∞)), and




Tn (a, t) = [a21 , . . . , a2n ] gn,t = EΛ ψn,t 

n
X



Λj a2j  ,

ψn,t (w) := Φn


j=1

t
√
1{w>t2 } ,
w


(8)
√
where Φn (r) := Tn (vn , r/ n) is the explicit odd-plus-constant polynomial of degree 2⌊(n −
1)/2⌋ + 1 on [0, 1] given by
1 1
Φn (r) = −
2 2

⌊(n−1)/2⌋

n
2m + 1

X
m=0

!

!

n − 23 − m 2m+1
r
.
n−1

(9)

Moreover, Φn (0) = 1/2, Φn (1) = 0, Φ′n (r) < 0 and Φ′′n (r) ≥ 0 on (0, 1], with exact boundary
derivatives
n
Φ′n (0) = − 2n−1
2

2n − 2
,
n−1
!

n
Φ′n (1) = − n ,
2

Φ′′n (1) =

n(n − 1)(n − 2)
.
2n+1

(10)

Theorem 1.2 (Inflection Geometry and Schur Monotonicity Phase Transitions). For n ≥ 2
′′ (w) = r h (r) for w > t2 with
and r ∈ (0, 1], define hn (r) := 3Φ′n (r) + rΦ′′n (r), so that ψn,t
4w2 n
√
r = t/ w.
(a) Single-inflection theorem. At r = 1, hn (1) = n(n + 1)(n − 4)/2n+1 . For n ∈ {2, 3, 4},
hn (r) < 0 on (0, 1), so ψn,t is strictly concave on (t2 , 1]. For every n ≥ 5, hn has a unique
zero rinfl (n) ∈ (0, 1), √
with hn (r) < 0 on (0, rinfl (n)) and hn (r) > 0 on (rinfl (n), 1), and
√
limn→∞ n rinfl (n) = 6.
3


(b) Global Schur-concavity for n ≥ 5. For every n ≥ 5 and every t ∈ [rinfl (n), 1), ψn,t is convex
√
on [0, 1] and the map x 7→ Sn ( x, t) is globally concave and Schur-concave on ∆n−1 .
(c) Instantaneous breakdown of Schur-convexity for n ≥ 3. At t = 0, Sn (·, 0) ≡ 0 is both
Schur-convex and Schur-concave in the squared coordinates. For n = 2 and 0 < t < 1, the
√
map x 7→ S2 ( x, t) is Schur-convex
on ∆1 if and only if 0 < t ≤ 1/2, and Schur-concave
√
on ∆1 if and only if 1/ 2 ≤ t < 1. In contrast, for every n ≥ 3 and every t ∈ (0, 1),
√
x 7→ Sn ( x, t) is not Schur-convex on ∆n−1 .
Theorem 1.3 (Complete Extremal Classification in Dimension n = 2). For every t ∈ (0, 1), the
extremal symmetric slabs of B12 are completely classified (uniquely up to sign flips and coordinate
swaps) as follows.
√
√
√
(a) Minimal slab. For√0 < t < 2 − √
2, the unique minimizer of S2 (a, t) is v2 = (1/ 2, 1/ 2),
with S2 (v2 , t) = 2 t. For 2 −√ 2 < t < 1, the unique minimizer is e1 = (1, 0), with
S2 (e1 , t) = 2t − t2 . At t = 2 − 2, both v2 and e1 are exact minimizers.
(b) Maximal slab.
• For 0 < t ≤ 1/2, the unique maximizer of S2 (a, t) is e1 , with S2 (e1 , t) = 2t − t2 .
√
• For 1/2 < t < 1/ 2, the unique maximizer is the non-symmetric one-spike vector
a∗ (2, t) =

1
,
2t

1
1− 2
4t

r

!

,

S2 a∗ (2, t), t =


1 + 2t2
,
2

√
which strictly exceeds both S2 (e1 , t) = 2t − t2 and S2 (v2 , t) = 2 t.
√
• For 1/ 2 ≤ t < 1, maxa∈S 1 S2 (a, t) = 1, attained precisely on {a ∈ S 1 : ∥a∥∞ ≤ t}.
Theorem 1.4 (Bifurcation, One-Spike Symmetry Breaking, and Sub-Critical Diagonal Maxi2
mization). Let n ≥ 2 and define the bifurcation threshold tbif (n) := n+2
.
(a) Exact local bifurcation at e1 . For every t ∈ (0, 1) and every direction y = (y2 , . . . , yn ) ∈
∆n−2 , along the ray x(ε) = (1 − ε, εy2 , . . . , εyn ) ∈ ∆n−1 ,
q


d
1
Tn x(ε), t = (1 − t)n−1 2 − (n + 2)t ,
dε ε=0+
4

(11)

independently of y ∈ ∆n−2 and with uniform Ot (ε2 ) remainder. Consequently, for every
n ≥ 2, the coordinate direction e1 is a strict local maximizer of Sn (a, t) for all t ∈ (0, tbif (n))
and a strict local minimizer (hence strictly suboptimal for maximizing Sn (a, t)) for all
t ∈ (tbif (n), 1).
(b) Exact one-spike maximizer on the one-active region. Define the one-active region A1 (t) :=
{a ∈ S n−1 : a(2) ≤ t < a(1) }, where a(1) ≥ a(2) ≥ · · · ≥ a(n) ≥ 0 denote the ordered
√
magnitudes of a. Set In := (tbif (n), 1/ n) for n ∈ {2, 3, 4} and In := (tbif (n), 2/n] for
n ≥ 5. For every n ≥ 2 and every t ∈ In , the unique maximizer of Sn (a, t) over A1 (t) (up
to signs and permutations) is the explicit one-spike direction


s

a∗ (n, t) = x∗ (n, t),
where
x∗ (n, t) =

1 − x∗ (n, t)2
n−1

(n − 1) +

4

p

s

, ...,



1 − x∗ (n, t)2 
n−1

(n − 1)2 − n2 (n − 2)t2
n2 t

,

(12)

(13)


is the p
larger root of n2 tx2 − 2(n − 1)x + (n − 2)t = 0. For n ≥ 5, the secondary coordinate
a2 = (1 − x2∗ )/(n − 1) satisfies a2 ≤ t < x∗ on In , with exact boundary contact a2 = t
at t = 2/n (where x∗ (n, 2/n) = 1 − 2/n > 2/n). For n ∈ {2, 3, 4}, a2 < t < x∗ holds
√
√
strictly throughout In and a∗ (n, t) → vn as t → (1/ n)− (at t = 1/ n, inf A1 (t) Tn = 0 is
unattained on A1 (t)).
(c) Strict refutation of coordinate and diagonal maximality in every dimension. Let t∗ (n) ∈
√
(0, 1/ n) be the unique crossover satisfying Sn (vn , t∗ (n)) = Sn (e1 , t∗ (n)) (established in
Theorem 1.6(c)). Then tbif (n) < t∗ (n) holds for every n ≥ 2. Consequently, for every
n ≥ 2 and every t ∈ (tbif (n), min(t∗ (n), 2/n)),
Sn a∗ (n, t), t > Sn (e1 , t) > Sn (vn , t),


so neither e1 nor vn maximizes Sn (a, t). Moreover, for n ∈ {2, 3, 4}, Sn (a∗ (n, t), t) >
√
max(Sn (e1 , t), Sn (vn , t)) holds on the entire interval (tbif (n), 1/ n), while for every n ≥ 5
and t ∈ (tbif (n), 2/n], Sn (a∗ (n, t), t) > Sn (e1 , t), with exact value at the second critical
point
1
4
Tn a∗ (n, 2/n), 2/n =
1−
2
n


2
1−
n


n−2

1
2
<
1−
2
n


n

= Tn (e1 , 2/n).

(d) Sub-critical diagonal maximization for n ≥ 7. For every n ≥ 7, define Γn (r) := Φn (r) −
√
r
′
2 (n − 1)Φn (r) − Φn (r/ n) on [rinfl (n), 1] and

1
t+
tan (n) := √ sup r ∈ [rinfl (n), 1] : Γn (r) > 0 .
n
√
√
√
Then rinfl (n)/ n < t+
(n) < 1/ n strictly (with Γn ( n t+
tan
tan (n)) = 0), and for every
√
+
t ∈ [ttan (n), 1/ n), the diagonal direction vn uniquely maximizes Sn (a, t) over all a ∈ S n−1
(up to signs and permutations), even though Sn (vn , t) < 1.

Theorem 1.5 (Sharp Tangent-Line Theorem for Minimal Slabs). For every n ≥ 2, the function
∆n (r) := Φn (r) + 2r Φ′n (r) has a unique zero rtan (n) ∈ (0, 1), satisfying rtan (n) < rinfl (n) whenever
√
n ≥ 5. Setting ttan (n) := rtan (n)/ n, for every 0 < t ≤ ttan (n) the diagonal direction vn is the
unique global minimizer (up to signs and permutations) of the symmetric slab volume over S n−1 :
√
min Sn (a, t) = Sn (vn , t) = 1 − 2Φn ( n t).
(14)
a∈S n−1

Moreover, ttan (n) satisfies the closed-form lower bound (sharp at n = 2) and exact asymptotic
limit
√
22n−1
2 3n − 2
√
,
lim n ttan (n) = ctan ≈ 1.683764,
(15)
ttan (n) ≥ √ 2n−2 ≥
n→∞
3n n
3n n n−1
2

where ctan = 2u∗ and u∗ ∈ (0, 1) is the unique positive root of erfc(u) = √uπ e−u .
Theorem 1.6 (Conditioned Chernoff-Schur Theorem for Large-t Minimal Slabs and Non-Central
Sections). For every n ≥ 3 and t ∈ (0, 3/4], define the strictly decreasing rational functions of t:
n
3 − 4t n
2(15 + 3t)3 (15 − 17t)
15 − 17t
,
BT (n, t) :=
,
3(1 − t)
9t(10 + t)(50 + 90t + 9t2 ) (15 + 3t)(1 − t)


n
3 − 4t n−1
18(1 − t)(5 + t)4
15 − 17t
CV (n, t) := 6
, BV (n, t) := 2
.
3(1 − t)
t (10 + t)(50 + 90t + 9t2 ) (15 + 3t)(1 − t)
√
Let tex
S (n) ∈ (0, 1/ 2) be the unique root of max(CT (n, t), BT (n, t)) = 1,√let t̃V (n) ∈ (0, 3/4) be
the unique root of max(CV (n, t), BV (n, t)) = 1, and set tex
V (n) := min(1/ 2, t̃V (n)).

CT (n, t) :=

9
2


5


(a) Minimal slabs. For every n ≥ 3 and every t ∈ [tex
S (n), 1), the coordinate vector e1 is the
unique global minimizer (up to signs and permutations) of Sn (a, t) over S n−1 :
min Sn (a, t) = Sn (e1 , t) = 1 − (1 − t)n .

a∈S n−1

(b) Maximal non-central hyperplane sections. For every n ≥ 3 and every t ∈ [tex
V (n), 1), the
coordinate vector e1 is the unique global maximizer (up to signs and permutations) of
Vn (a, t) over S n−1 :
max Vn (a, t) = Vn (e1 , t) =

a∈S n−1

2n−1
(1 − t)n−1 .
(n − 1)!

(c) Explicit O((log n)/n) bounds and asymptotic crossover. For every n ≥ 3,
1 3 log n + 4
1 6 log n
√ ,
,
tex
,
(16)
V (n) ≤ min √ ,
n
n
2
2
√
√
with strict inequality tex
5, and tex
(n) < 1/ 3
V (n) < min(1/ 2, 6(log n)/n) for every n ≥
V
√
for every n ≥ 10. Moreover, the unique crossover t∗ (n) ∈ (0, 1/ n) where Sn (vn , t) =
Sn (e1 , t) satisfies
lim n t∗ (n) = c∗ ≈ 2.376428,
(17)
tex
S (n) < min


n→∞

where c∗ is the unique positive solution of e−c = erfc(c/2).
Table 1 displays certified rational-interval values of all critical thresholds across dimensions
n = 2 through n = 20, computed via exact zero-float bisection in verify/verify_zero_
float.py and independently cross-checked at 55-digit precision in verify/hp_check.py.
Table 1: Certified critical thresholds for symmetric slabs and non-central sections of B1n (all
entries verified to 5 decimal places via exact rational interval arithmetic). Here tbif = 2/(n + 2) is
the maximal-slab bifurcation off e1 , ttan is the lower minimal-slab threshold (Theorem 1.5), t∗ is
the exact vn versus e1 crossover, rinfl is the global Schur-concavity threshold (Theorem 1.2), t+
tan is
ex
ex
the sub-critical diagonal √
maximization threshold
√ (Theorem 1.4(d)), and tS , tV are Theorem 1.6
thresholds improving 1/ 2 ≈ 0.70711 and 1/ 3 ≈ 0.57735.

2

n

tbif (n)

ttan (n)

t∗ (n)

rinfl (n)

t+
tan (n)

tex
S (n)

tex
V (n)

2
3
4
5
6
7
8
10
12
15
20

0.50000
0.40000
0.33333
0.28571
0.25000
0.22222
0.20000
0.16667
0.14286
0.11765
0.09091

0.47140
0.37036
0.30420
0.25766
0.22338
0.19714
0.17642
0.14579
0.12424
0.10169
0.07809

0.58579
0.47403
0.39764
0.34154
0.29891
0.26561
0.23895
0.19897
0.17043
0.14026
0.10830

none
none
none
0.88692
0.82331
0.77711
0.73952
0.67939
0.63227
0.57713
0.51059

none
none
none
none
none
0.36789
0.33438
0.28490
0.24927
0.21077
0.16865

none
0.68952
0.65597
0.62595
0.59883
0.57417
0.55163
0.51186
0.47784
0.43507
0.37962

none
0.70711
0.70711
0.68306
0.65628
0.63201
0.60984
0.57067
0.53701
0.49439
0.43835

Proof of Theorem 1.1

Lemma 2.1 (Probabilistic Representation of Unif(B1n )). Let E1 , . . . , En+1 be i.i.d. Exp(1)
random variables and let ε1 , . . . , εn be i.i.d. Rademacher signs (P(εj = ±1) = 1/2), independent
P
of (E1 , . . . , En+1 ). Set S := n+1
j=1 Ej and
Y :=


ε1 E1
εn En
, ...,
.
S
S


6


Then Y is uniformly distributed on B1n , and Y is independent of S ∼ Gamma(n + 1, 1).
Proof. This is a classical case of the Schechtman-Zinn and Barthe-Guédon-Mendelson-Naor
representation [12, 3]; we include the short Jacobian computation for completeness. Restrict
n+1
to the positive orthant R>0
and set uj = Ej /S (1 ≤ j ≤ n) and s = S, so that Ej = suj
P
P
(1 ≤ j ≤ n) and En+1 = s(1 − nj=1 uj ) on the simplex U = {u ∈ Rn>0 : nj=1 uj < 1}. The
Jacobian matrix ∂(E1 , . . . , En+1 )/∂(u1 , . . . , un , s) has determinant sn . Hence the joint density
of (u, s) on U × (0, ∞) is
−

e

Pn+1
j=1

Ej

sn = sn e−s =

1 n −s 
s e
· n!,
n!

which factors into the Gamma(n + 1, 1) density of S and the uniform density n! on the simplex
U of volume 1/n!. Attaching independent uniform signs (ε1 , . . . , εn ) ∈ {±1}n distributes Y
uniformly over the 2n orthants of B1n independently of S.
Proof of Theorem 1.1. Fix n ≥ 2, a ∈ S n−1 , and t > 0. By Lemma 2.1,
Tn (a, t) = P(⟨a, Y ⟩ > t) = P(Z > 0),

Z :=

n
X

(εj aj − t)Ej − tEn+1 .

j=1

Because E1 , . . . , En+1 and ε1 , . . . , εn are independent and E[eiucE ] = (1 − iuc)−1 for any c, u ∈ R,
averaging over εj = ±1 yields
 iu(ε a −t)E 

Ee

j j

j

1
=
2

1
1
+
1 + iut − iuaj
1 + iut + iuaj

!

=

1 + iut
.
(1 + iut)2 + u2 a2j

Multiplying across j = 1, . . . , n and by E[e−iutEn+1 ] = (1 + iut)−1 gives the exact characteristic
function
(1 + iut)n−1
.
ϕZ (u) := E[eiuZ ] = Qn
(18)
2
2 2
j=1 (1 + iut) + u aj
Let m = #{j : |aj | = t}. Exactly m denominator factors reduce to 1 + 2iut, and the others have
degree two in u. Thus |ϕZ (u)| = O(|u|−(n+1−m) ) at infinity. Even when m = n and ϕZ ∈
/ L1 (R),
Im ϕZ (u)/u = O(|u|−2 ) there, and it is bounded near zero since E|Z| < ∞. The independent
summand −tEn+1 has a density, so Z is absolutely continuous and P(Z = 0) = 0. Gil-Pelaez
inversion therefore gives (4) for every direction,
Tn (a, t) = P(Z > 0) =

1 1
+
2 π

Z ∞
0

Im ϕZ (u)
du.
u

To derive (6) and (7), write the Gil-Pelaez integral as a principal-value integral over R:
Tn (a, t) =

∞
1
(1 + iut)n−1
1
du

+
p.v.
.
Qn
2
2
2
2 2πi
u
−∞
j=1 (1 + iut) + u aj

Z

1
1
s
Perform the Möbius substitution s = t + iu
(equivalently u = i(s−t)
and 1 + iut = s−t
). Then

(1 + iut)2 + u2 a2j =

s2 − a2j
,
(s − t)2

du
ds
=−
,
u
s−t

so the integrand transforms identically into
(1 + iut)n−1
du
(s − t)n sn−1

Q
=
−
n
2 ds.
2
2
2 2
u
j=1 (s − aj )
j=1 (1 + iut) + u aj

Qn

7


As u runs from −∞ to 0− and from 0+ to +∞, s = t − i/u traverses the upward vertical rays
n sn−1
from t + i0+ to t + i∞ and from t − i∞ to t − i0+ , respectively. Let f (s) := Q(s−t)
, which
n
(s2 −a2 )
j=1

j

is analytic at s = t (the numerator vanishes to order n and theR denominator to order m ≤ n)
t+iR
1
and satisfies f (s) = 1s + O(|s|−2 ) as |s| → ∞. Setting IR := 2πi
t−iR f (s) ds (oriented upward),
the sign in ϕZ (u) du/u = −f (s) ds gives
1
1
Tn (a, t) = −
lim
+
2 ε→0 ,R→∞ 2πi

Z t−iε
t−iR

+

Z t+iR !
t+iε

f (s) ds =

1
− lim IR .
2 R→∞

On the other hand, by Cauchy’s residue theorem applied to the positively oriented right semicircle
ΓR (vertical line downward from t + iR to t − iR, followed by the counterclockwise semicircle
t + Reiθ , θ ∈ [−π/2, π/2]):
1
2πi

I
Ct

f (s) ds = lim

R→∞

1
−IR +
2πi

Z π/2
−π/2

!

f (t + Reiθ ) iReiθ dθ

= − lim IR +
R→∞

1
= Tn (a, t),
2

proving the first contour identity in (6). The poles of f (s) in {Re s > t} are precisely {|ak | :
|ak | > t}. When the active magnitudes |ak | > t are pairwise distinct, each such pole is simple
with residue
(|ak | − t)n |ak |n−1
(s − t)n sn−1
1 (|ak | − t)n |ak |n−2
Q
Q
Ress=|ak | Qn
=
,
=
2
2
2
2
2
2|ak | j̸=k (a2k − a2j )
j=1 (s − aj )
j̸=k (ak − aj )
giving the first formula in (7).
For thresholds just above t, the same contour encloses exactly the same active poles. Differentiation on this fixed contour thus computes ∂t+ Tn (a, t) even when some |aj | = t. For m < n,
slicing in (2) gives the second identities in (6) and (7), and the factor (s − t)n−1 cancels the
entire possible pole at s = t. For m = n, the contour encloses no active pole and returns zero
for the right derivative. The section integrand has a simple pole on the vertical line, and the
geometric section is given by (3).
Assume m < n. Deforming Ct in the Vn contour integral back to the vertical line s = t + iy
n−1 sn−1
Qn
(y ∈ (−∞, ∞)), the integrand (s−t)
decays as O(|s|−2 ) at infinity, so the semicircle at
(s2 −a2 )
infinity contributes 0, leaving

j=1

j

2n
Vn (a, t) = −
2π(n − 1)!

Z ∞
−∞

(iy)n−1 (t + iy)n−1
 dy.
2
2
j=1 (t + iy) − aj

Qn

Since the integrand takes complex-conjugate values under y 7→ −y, its imaginary part integrates
to 0 and its real part is even in y, establishing (5). To pass to the limit t → 0+ in (5), let
m ∈ {1, . . . , n} be the number of nonzero coordinates of a, relabeled as a1 , . . . , am > 0 and
am+1 = · · · = an = 0. Canceling (t + iy)2(n−m) against the numerator, the modulus of the
integrand is
|y|n−1 (t2 + y 2 )m−(n+1)/2
(t2 + y 2 )m−1
(y 2 + 1)m−1

 ∈ L1 ([0, ∞))
Qm
≤
≤
Q
Q
m
m
2 − a2 |
2 + a2 − t2
2 + a2 /2
|(t
+
iy)
y
y
j=1
j
j=1
j=1
j
j
for all 0 ≤ t ≤ min(1, √12 min1≤j≤m aj ). By dominated convergence, (5) extends continuously
Q
Q
to t = 0, where (iy)2n−2 / nj=1 (−y 2 − a2j ) = −y 2n−2 / nj=1 (y 2 + a2j ), and substituting y = 1/ξ
recovers Meyer and Pajor’s formula.
√
For part (c), let gn,t (w) := 12 ( w − t)n+ w(n−2)/2 . Since t > 0, gn,t vanishes identically on
[0, t2 ] and has a zero of order n at w = t2 , so gn,t ∈ C n−1 ([0, ∞)). When a21 , . . . , a2n are pairwise
distinct, the (n − 1)-th order divided difference [a21 , . . . , a2n ] gn,t equals
n
X

gn,t (a2k )
1 X (|ak | − t)n |ak |n−2
Q
=
= Tn (a, t).
2
2
2
2
2 k:|a |>t
j̸=k (ak − aj )
j̸=k (ak − aj )

Q
k=1

k

8


By the Hermite-Genocchi formula [5] and continuity in a ∈ S n−1 , for all a ∈ S n−1 ,


Tn (a, t) = [a21 , . . . , a2n ] gn,t =

Z
∆n−1


n
X
(n−1) 
g
λj a2  dλ1 · · · dλn−1 ,
j

n,t

j=1

where the coordinate measure dλ1 · · · dλn−1 has total mass 1/(n − 1)!. Converting the integral
P
to an expectation over Λ ∼ Unif(∆n−1 ) yields Tn (a, t) = EΛ [ψn,t ( nj=1 Λj a2j )] with ψn,t (w) :=
(n−1)
1
(w).
(n−1)! gn,t
√
For w > t2 , write w = t2 /r2 (so r = t/ w ∈ (0, 1)). Expanding gn,t (w) binomially gives
n
1X
n
gn,t (w) =
(−t)j wn−1−j/2 .
2 j=0 j

!

Differentiating n − 1 times with respect to w annihilates every even index j ≥ 2 (because
n − 1 − j/2 ∈ {0, 1, . . . , n − 2} is a nonnegative integer strictly less than n − 1). The term j = 0
yields 21 (n − 1)!, while each odd index j = 2m + 1 (0 ≤ m ≤ ⌊(n − 1)/2⌋) yields
1
n
n − 32 − m −(2m+1)/2
(−t)2m+1 · (n − 1)!
w
.
2 2m + 1
n−1
√
Dividing by (n − 1)! shows that ψn,t (w) = Φn (t/ w) with Φn (r) given by (9). Evaluating (8) at
√
√
Pn
a = vn (where j=1 Λj a2j = 1/n deterministically) gives Tn (vn , t) = Φn ( n t) for t ∈ [0, 1/ n],
√
so Φn (r) = Tn (vn , r/ n).
√
√
Clearly Φn (0) = 1/2, and Φn (1) = Tn (vn , 1/ n) = 0 because maxx∈B1n ⟨vn , x⟩ = 1/ n.
By (2) and (3), taking the left derivative at r = 1, we have
√
Vn (vn , r/ n)
′
−Φn (r) = √
>0
(r ∈ [0, 1]).
(19)
n voln (B1n )
!

!

By Brunn’s theorem applied to parallel hyperplane sections of the origin-symmetric convex body
√
B1n , the function r 7→ Vn (vn , r/ n)1/(n−1) is concave and even on [−1, 1], hence non-increasing
on [0, 1]. Therefore −Φ′n (r) is non-increasing, which gives Φ′′n (r) ≥ 0 on [0, 1].
Finally, we compute the three boundary derivatives in (10). At r = 0, the m = 0 coefficient
in (9) gives
n n − 23
Φ′n (0) = −
2 n−1

!

n (2n − 3)(2n − 5) · · · 1
n
2n − 2
= − 2n−1
=−
.
n−1
2
2
(n − 1)!
2
n−1
!

n−1

d
1
At r = 1, using Φn (r) = 2(n−1)!
dwn−1


√
√
( w − r)n w(n−2)/2 , set u := w − 1 = w−1
2 −

w=1
(w−1)2
3 ). Differentiating once in r at r = 1 gives
+
O((w
−
1)
8

−Φ′n (1) =

dn−1
(n − 1)!
n
n
n
n−1
n−2 
u
(1
+
u)
=
·
= n.
2(n − 1)! dwn−1 w=1
2(n − 1)!
2n−1
2

Differentiating twice in r at r = 1 gives
Φ′′n (1) =


n(n − 1) dn−1
un−2 (1 + u)n−2 .
n−1
2(n − 1)! dw
w=1

Expanding un−2 (1 + u)n−2 = un−2 + (n − 2)un−1 + O(un ) in powers of w − 1, the coefficient of
(w − 1)n−1 is
 n−3 

 n−1
1
1
1
n−2
(n − 2)
−
+ (n − 2)
=
.
2
8
2
2n
n(n−1)
Multiplying by 2(n−1)!
· (n − 1)! = n(n−1)
yields Φ′′n (1) = n(n−1)(n−2)
.
2
2n+1

9


3

Proof of Theorem 1.2

Lemma 3.1 (Convex-Order Majorization for Simplex Averages). Let Λ ∼ Unif(∆n−1 ) and
let x, y ∈ ∆n−1 satisfy x ≺ y (meaning x is majorized by y). For every convex function
ψ : [0, 1] → R,


E ψ(Λ · x) ≤ E ψ(Λ · y) .
Proof. By the Hardy-Littlewood-Pólya and Birkhoff-von Neumann theorems, x ≺ y implies
P
x = σ∈Sn cσ Πσ y for nonnegative weights cσ summing to 1 and permutation matrices Πσ . By
Jensen’s inequality and exchangeability of Λ,
 

E ψ(Λ · x) = Eψ 



X

cσ (Λ · Πσ y) ≤

σ∈Sn

X

cσ E ψ(Λ · Πσ y) = E ψ(Λ · y) .


σ∈Sn

√
Proof of Theorem 1.2. For w > t2 with r = t/ w ∈ (0, 1), direct differentiation of ψn,t (w) =
√
Φn (t/ w) gives
′
ψn,t
(w) = −

r ′
Φ (r) > 0,
2w n

′′
ψn,t
(w) =


r
r
3Φ′n (r) + rΦ′′n (r) =
hn (r).
2
4w
4w2

(20)

Part (a). By (19) and Brunn’s theorem, −Φ′n (r) is strictly positive and log-concave on [0, 1],
d
so dr log(−Φ′n (r)) = Φ′′n (r)/Φ′n (r) is non-increasing on (0, 1). Hence
qn (r) :=

3 Φ′′n (r)
+
r Φ′n (r)

is strictly decreasing on (0, 1) with limr→0+ qn (r) = +∞. Since hn (r) = rΦ′n (r) qn (r) and
Φ′n (r) < 0, the sign of hn (r) is opposite to that of qn (r). By (10),
3n n(n − 1)(n − 2)
n(n + 1)(n − 4)
hn (1) = 3Φ′n (1) + Φ′′n (1) = − n +
=
.
2
2n+1
2n+1
If n ∈ {2, 3, 4}, then hn (1) ≤ 0, so qn (1) ≥ 0, whence qn (r) > 0 and hn (r) < 0 for all r ∈ (0, 1).
If n ≥ 5, then hn (1) > 0, so qn (1) < 0, and strict monotonicity of qn guarantees a unique zero
rinfl (n) ∈ (0, 1) with hn < 0 on (0, rinfl (n)) and
√ hn > 0 on (rinfl (n), 1). √
√
For the asymptotic limit n rinfl (n) → 6,Pconsider fn (c) := Φn (c/ n) = P(n⟨vn , Y ⟩ > c)
n
n−1/2
ε E
√
j=1 j j
P
on (0, n). By Lemma 2.1, n⟨vn , Y ⟩ =
. Since E[εj Ej ] = 0 and Var(εj Ej ) =
n+1
−1
n

E[Ej2 ]

j=1

Ej

= 2, the central limit theorem, law of large numbers, and Slutsky’s theorem yield
d

n⟨vn , Y ⟩ −
→ N (0, 2). Hence fn (c) → f (c) := 12 erfc(c/2) pointwise on (0, ∞). Because each fn is
√
convex and differentiable on (0, n) and f is differentiable, Rockafellar’s theorem on convergence
2
of derivatives of convex functions [11, Theorem 25.7] implies −fn′ (c) → −f ′ (c) = 2√1 π e−c /4
uniformly on compact subsets of (0, ∞). Applying the same theorem to the convex functions
gn (c) := − log(−fn′ (c)) (convex by Brunn’s theorem) yields gn′ (c) → g ′ (c) = c/2 uniformly on
√
compacts. Now hn (c/ n) = 0 ⇐⇒ 3c − gn′ (c) = 0. Since 3c − 2c has the unique positive root
√
√
√
c = 6 and is strictly decreasing, n rinfl (n) → 6.
√
Part (b). Fix n ≥ 5 and t ∈ [rinfl (n), 1). For every w ∈ (t2 , 1], we have r = t/ w ≥ t ≥
′′ (w) ≥ 0 by Part (a). On [0, t2 ], ψ
2
rinfl (n), so ψn,t
n,t ≡ 0, while at w = t the right derivative
′

n
′ (t2 +) = −Φn (1) =
ψn,t
> 0 exceeds the left derivative 0. Thus ψn,t is convex on the
2t2
2n+1 t2
√
entire interval [0, 1]. Consequently, x 7→ Tn ( x, t) = EΛ [ψn,t (Λ · x)] is convex on ∆n−1 (as
an expectation of convex functions of x) and Schur-convex on ∆n−1 by Lemma 3.1. Hence
√
√
x 7→ Sn ( x, t) = 1 − 2Tn ( x, t) is globally concave and Schur-concave on ∆n−1 .

10


Part (c). At t = 0 every slab lies in a hyperplane and has zero n-volume.
Let 0 < t < 1
√
√
and n = 2. Write x = (s, 1 − s) for 1/2 ≤ s ≤ 1, with a1 = s and a2 = 1 − s. By (7) and
continuity,


0
a1 ≤ t,


√


2

( s − t)
√
a2 ≤ t < a1 ,
T2 ( x, t) = 2(2s − 1)



1
t


 −√
√
t < a2 .
2
s+ 1−s
The two-active expression decreases strictly in s. In the one-active region the derivative has
√
the sign of 2t s − 1. Hence the tail is non-increasing exactly when
√ t ≤ 1/2, since for larger t
it increases near s = 1. It is non-decreasing exactly when t ≥ 1/ 2, since then the two-active
√
interval disappears and 2t s ≥ 1 throughout. As majorization increases with s, the two criteria
give Schur-convexity and Schur-concavity of S2 , respectively.
2
2
Now
√ let n ≥ 3 and t ∈ (0, 1). Choose any ε with 0 < ε < min(t , 1 − t ), and set
a1 := 1 − ε > t. Consider the two points in ∆n−1 :
xA := (1 − ε, ε, 0, . . . , 0),


xB := 1 − ε,

ε ε
, , 0, . . . , 0 .
2 2


Clearly xB ≺ xA , and in both vectors every coordinate except the first is at most ε < t2 . By the
one-active case of (6) (evaluated at the unique pole s = a1 > t),
n
Y
√
1
1
Tn ( x, t) = (a1 − t)n a1n−2
.
2
2
a − xj
j=2 1

√
√
Because (a21 − ε)a21 = (a21 − ε/2)2 − ε2 /4 < (a21 − ε/2)2 , we obtain Tn ( xA , t) > Tn ( xB , t),
√
√
√
hence Sn ( xA , t) < Sn ( xB , t). Thus x 7→ Sn ( x, t) fails to be Schur-convex on ∆n−1 for every
n ≥ 3 and every t ∈ (0, 1).

4

Proof of Theorem 1.3

√ √
Proof of Theorem 1.3. Let n = 2 and parameterize a = (a1 , a2 ) = ( s, 1 − s) with s ∈ [1/2, 1].
From the proof of Theorem 1.2(c):
√
(a1 −t)2
• If t ≥ 1/ 2, then T2 (a, t) = 0 for a1 ≤ t and T2 (a, t) = 2(2a
2 −1) for a1 ∈ (t, 1]. Since
1

2ta1 − 1 > 2t2 − 1 ≥ 0 on (t, 1], T2 is strictly increasing in a1 ∈ [t, 1]. Thus min T2 = 0
is attained precisely for a1 ≤ t (giving S2 = 1), and max T2 = T2 (e1 , t) = (1 − t)2 /2 is
attained uniquely at e1 .
• If 0 < t ≤ 1/2, then T2 is strictly decreasing in s ∈ [1/2, 1] (both on [1/2, 1 − t2 ] and on
[1 − t2 , 1] since 2ta
√ 1 − 1 ≤ 2t − 1 ≤ 0 with strict inequality for a1 < 1). Hence max2T2 =
T2 (v2 , t) = (1 − 2 t)/2 is attained uniquely at v2 , and min T2 = T2 (e1 , t) = (1 − t) /2 is
attained uniquely at e1 .
√
2
2
• If 1/2 < t < 1/
√ 2, then T2 is strictly decreasing on s ∈ [1/2, 1 − t ], and on s ∈ [1 − t , 1]
(where a1 ∈ [ 1 − t2 , 1]) we have the exact algebraic identity (verified in Lean 4.36.0 as
n2_one_spike_square_identity):
(a1 − t)2
1 − 2t2
(2ta1 − 1)2
−
=
≥ 0,
4
2(2a21 − 1)
4(2a21 − 1)
√
with equality
if
and
only
if
a
=
1/(2t).
Notice
that
since
1/2
<
t
<
1/
2, we have
1
√
√
1/(2t) ∈ (1/ 2, 1) and 1/(2t) > 1 − t2 (because 1 − 4t2 + 4t4 = (1 − 2t2 )2 > 0). Thus
11


q

1
, 1 − 4t12 ) lies strictly inside the one-active region and is the unique global
a∗ (2, t) = ( 2t
minimizer of T2 (a, t), with T2 (a∗ (2, t), t) = (1 − 2t2 )/4 and S2 (a∗ (2, t), t) = (1 + 2t2 )/2.
2
Furthermore, T2 is strictly decreasing on [1/2, 1/(4t2 )] and strictly increasing on
√ [1/(4t ), 1],
so its maximum over [1/2, 1] is max(T2 (v2 , t), T2 (e1 , t)). Comparing (1 − 2 t)/2 with
(1 − t)2 /2 yields
√
√
(1 − 2 t) − (1 − t)2 = t(2 − 2 − t),
√
√
√
which is positive for t < 2 − 2, zero at t = 2 − 2, and negative for t > 2 − √2. Finally,
T2 (e1 , t) − T2 (a∗ (2, t), t) = (2t − 1)2 /4 > 0 and T2 (v2 , t) − T2 (a∗ (2, t), t) = (1 − 2 t)2 /4 >
0.

5

Proof of Theorem 1.4

and
Proof of Theorem 1.4. Part (a). Let 0 < t < 1, let y = (y2 , . . . , yn ) ∈ ∆n−2 be arbitrary,
√
2
2
let 0 < ε < min(t , 1 − t )/2. For x(ε) = (1 −pε, εy2 , . . . , εyn ) ∈ ∆n−1 , we have a1 = 1 − ε > t
√
√
and aj = εyj ≤ ε < t for every j ≥ 2, so x(ε) ∈ A1 (t). By the one-active case of (6),


log 2Tn

q


x(ε), t

n
X
√

n−2
= n log( 1 − ε − t) +
log(1 − ε) −
log 1 − ε(1 + yj ) .
2
j=2

Expanding each smooth term uniformly over y ∈ ∆n−2 (since 0 ≤ yj ≤ 1 and

j=2 yj = 1),

Pn

n
q

n
n
n−2 X
n+2
2 − (n + 2)t
d
log Tn x(ε), t = −
−
+ (1+yj ) = −
+
=
,
dε ε=0+
2(1 − t)
2
2(1 − t)
2
2(1 − t)
j=2

with a uniform Ot (ε2 ) remainder over all y ∈ ∆n−2 . Multiplying by Tn (e1 , t) = 12 (1 − t)n
yields (11). For 0 < t < 2/(n + 2), this directional derivative is strictly positive uniformly over
√
√
y ∈ ∆n−2 , so Tn ( x, t) > Tn (e1 , t) (and Sn ( x, t) < Sn (e1 , t)) in a punctured neighborhood
of e1 ; hence e1 is a strict local maximizer of Sn (a, t). For 2/(n + 2) < t < 1, the derivative is
strictly negative uniformly over y ∈ ∆n−2 , so e1 is a strict local minimizer of Sn (a, t) and strictly
suboptimal for maximizing Sn (a, t).
Part (b). Fix a ∈ A1 (t) ordered as a1 > t ≥ a2 ≥ · · · ≥ an ≥ 0. By (6),
n
Y
1
1
Tn (a, t) = (a1 − t)n an−2
1
2 − a2 .
2
a
j
j=2 1

For fixed a1 = x ∈ (t, 1], the variables uj := a2j ∈ [0, t2 ] (2 ≤ j ≤ n) satisfy
Since u 7→ log(x2 − u) is strictly concave on [0, x2 ), Jensen’s inequality gives
n
Y

(x2 − a2j ) ≤

j=2

1 − x2
x2 −
n−1

!n−1

=

nx2 − 1
n−1

2
j=2 uj = 1 − x .

Pn

!n−1

,

with equality if and only if a2 = · · · = an = (1 − x2 )/(n − 1). Note that the feasible
set for x in
t, i.e. x2 ≥ 1 − (n
− 1)t2 . On this one-parameter family
p A1 (t) requires a2 ≤ p

2
2
a(x) = x, (1 − x )/(n − 1), . . . , (1 − x )/(n − 1) ,
p

φ(x) := Tn a(x), t =


(n − 1)n−1 (x − t)n xn−2
.
2
(nx2 − 1)n−1

Differentiating log φ(x) gives
φ′ (x)
n
n − 2 2n(n − 1)x
n2 tx2 − 2(n − 1)x + (n − 2)t
=
+
−
=
,
φ(x)
x−t
x
nx2 − 1
x(x − t)(nx2 − 1)
12


where the cubic term n2 x3 + n(n − 2)x3 − 2n(n − 1)x3 vanishes identically for every n ≥ 2
(verified in Lean 4.36.0 as cubic_cancellation_exact).
√
Let P (x) := n2 tx2 − 2(n − 1)x + (n − 2)t. For t ∈ In (so tbif (n) < t < 1/ n if n ∈ {2, 3, 4},
√
and tbif (n) < t ≤ 2/n < 1/ n if n ≥ 5), we have
1
P √
n


P (1) = (n − 1) (n + 2)t − 2 > 0,


1
= 2(n − 1) t − √
n


< 0,

and the discriminant D(n, t) := 4 (n−1)2 −n2 (n−2)t2 satisfies D(n, t) > 4((n−1)2 −n(n−2)) =
√
4 > 0. Hence P has a unique root x∗ (n, t) ∈ (1/ n, 1), given by (13), with φ′ (x) < 0 for
√
x ∈ (1/ n, x∗ ) and φ′ (x) > 0 for x ∈ (x∗ , 1]. Thus x∗ (n, t) is the unique global minimizer of
√
√
φ(x) on (1/ n, 1], and note x∗ (n, t) > 1/ n > t strictly.
To check feasibility a2 (x∗ ) ≤ t, invert P (x) = 0 to express t rationally in terms of x ∈
√
(1/ n, 1):
2(n − 1)x
.
(21)
t(x) = 2 2
n x +n−2
2 x2 )
√
Since t′ (x) = 2(n−1)(n−2−n
< 0 on (1/ n, 1) (as n2 x2 > n > n − 2), x 7→ t(x) is a strictly
(n2 x2 +n−2)2
√
√
decreasing bijection from (1/ n, 1) onto (2/(n + 2), 1/ n). Writing w := nx2 ∈ (1, n), the
2
2
feasibility condition a2 (x)2 = 1−x
n−1 ≤ t(x) is equivalent to


4(n − 1)3 w − (n − w)(nw + n − 2)2 ≥ 0.
By the exact algebraic factorization (verified in Lean 4.36.0 as one_spike_feasibility_
factorization),
4(n − 1)3 w − (n − w)(nw + n − 2)2 = n(w − 1)2 nw − (n − 2)2 .


(22)

Because w > 1, this is nonnegative if and only if nw = n2 x2 ≥ (n − 2)2 , i.e. x ≥ 1 − 2/n.
√
For n ∈ {2, 3, 4}, we have 1 − 2/n ≤ 1/ n < x, so a2 (x∗ ) < t < x∗ holds strictly throughout
√
√
√
√
In = (2/(n + 2), 1/ n), while as t → (1/ n)− , x∗ (n, t) → 1/ n and a∗ (n, t) → vn (at t = 1/ n
√
√
itself, vn ∈
/ A1 (1/ n), and Tn > 0 on A1 (1/ n) with inf A1 (1/√n) Tn = 0, so no maximizer
√
√
over A1 (1/ n) exists). For n ≥ 5, 1 − 2/n > 1/ n and t(1 − 2/n) = n2(n−1)(1−2/n)
2 (1−2/n)2 +n−2 =
2(n−1)(n−2)
2
n(n−1)(n−2) = n , so a2 (x∗ ) ≤ t holds if and only if t ∈ In = (2/(n + 2), 2/n], with exact contact

a2 = t = 2/n < 1 − 2/n = x∗ at t = 2/n. Consequently, a∗ (n, t) ∈ A1 (t) is the unique minimizer
of Tn (a, t) over A1 (t) for every t ∈ In .
Part (c). Because e1 ∈ A1 (t) and a∗ (n, t) ̸= e1 , Part (b) immediately implies Tn (a∗ (n, t), t) <
Tn (e1 , t) for all t ∈ In . At t = 2/n (n ≥ 5), substituting x∗ = 1−2/n and nx2∗ −1 = (n−1)(n−4)/n
into φ(x∗ ) yields
(n − 1)n−1 ((n − 4)/n)n ((n − 2)/n)n−2
2
((n − 1)(n − 4)/n)n−1


1
4
2 n−2 1
2 n
=
1−
1−
<
1−
,
2
n
n
2
n

Tn a∗ (n, 2/n), 2/n =


since (n − 2)2 − n(n − 4) = 4 > 0.
Next we prove tbif (n) < t∗ (n) for every n ≥ 2. By the Brunn-Minkowski uniqueness of
t∗ (n) established in Step 5 of Theorem 1.6 (which uses only (24) below and is√ independent of
this proof), tbif (n) < t∗ (n) is equivalent to 2Φn (rn ) > (n/(n + 2))n at rn := 2n+2n . Write (9) as
2Φn (rn ) = 1 − a0 (n)rn
0 ≤ k < ⌊(n − 1)/2⌋,

P⌊(n−1)/2⌋
m=0

2n−2
n
(−1)m τm (n), where a0 (n) = 22n−2
n−1 , τ0 (n) = 1, and for


τk+1 (n)
(n − 2k − 1)(n − 2k − 2)(2k + 1)
4n
=
·
.
τk (n)
(2k + 2)(2k + 3)(2n − 3 − 2k)
(n + 2)2
13


n(n−2k−1)
1
n−2k−2
1
1
Because 2k+1
< 1, every ratio satisfies 0 <
2k+3 < 1, 2k+2 ≤ 2 , 2n−3−2k < 2 , and
(n+2)2
τk+1 (n)/τk (n) < 1. Hence the sum is strictly alternating with strictly decreasing terms, and
truncating at m = 4 (with the convention τm (n) := 0 for m > ⌊(n − 1)/2⌋) gives the exact lower
bound

2Φn (rn ) ≥ 1 − a0 (n)rn 1 − τ1 (n) + τ2 (n) − τ3 (n) + τ4 (n) .
(23)

For 2 ≤ n ≤ 149, the right side of (23) exceeds (n/(n + 2))n by more than 0.022. Here
is a rational certificate for the finite check in verify/verify_zero_float.py. Set An =
P
a0 (n) 4k=0 (−1)k τk (n) > 0 and Hn = 1 − (n/(n + 2))n . Compute the four ratios above up to
termination, padding with zeros, and compare
4nA2n
22
< Hn −
2
(n + 2)
1000


2

,

Hn >

22
.
1000

The smallest margin Hn − An rn occurs at n = 149 and lies between 0.022078 and 0.022079. For
all n ≥ 150, we verify (23) analytically (all integer polynomial margins verified in Lean 4.36.0
as wallis_step_identity, tbif_a0_bound, tbif_ratio_k1_margin, and tbif_ratio_k3_
margin):
m 2
1. Since (4m + 5)(2m + 1)2 − (4m + 1)(2m + 2)2 = 1 > 0, the sequence (m + 14 )( 2m
m /4 )
p

increases strictly to 1/π (Wallis’s product), giving 2−(2n−2) 2n−2
n−1 < 1/ π(n − 3/4). Since
3
2
√
4n < (n + 2) (4n − 3) for all n ≥ 1, this yields a0 (n)rn < 2π .


2. For k = 1 and k = 3, the inequalities 2n(n − 3)(n − 4) < (2n − 5)(n + 2)2 (n ≥ 3) and
2n(n − 7)(n − 8) < (2n − 9)(n + 2)2 (n ≥ 6) give τ2 (n)/τ1 (n) < 3/10 and τ4 (n)/τ3 (n) <
7/36 < 1/5, whence
1 − τ1 (n) + τ2 (n) − τ3 (n) + τ4 (n) < 1 −

7
4
τ1 (n) − τ3 (n).
10
5

τk+1 (n)
(n−2k−1)(n−2k−2)
2k+1
, whose right-hand side
τk (n) > (k+1)(2k+3)
(n+2)2
is manifestly increasing in n. Evaluating at n = 150 gives τ1 (n) > 149·148
> 0.3181 and
3·1522
τ3 (n) > 149·148·147·146·145·144
>
0.0190,
so
for
every
n
≥
150,
42·1526

4n
3. Since 2n−3−2k
> 2, we have


2
2Φn (rn ) > 1 − √ 1 − 0.7 · 0.3181 − 0.8 · 0.0190
π


n
150 150
n
> 0.1400 > 0.1372 >
≥
,
152
n+2
d
x
2
where monotonicity of (n/(n + 2))n follows from dx
(x log x+2
) = − log(1 + x2 ) + x+2
< 0.

Therefore tbif (n) < t∗ (n) holds for every n ≥ 2. In particular, on the nonempty open interval
(tbif (n), min(t∗ (n), 2/n)) ⊂ In , we have Sn (a∗ (n, t), t) > Sn (e1 , t) by Part (b) and Sn (e1 , t) >
Sn (vn , t) because t < t∗ (n), proving strict refutation of both e1 and vn in every dimension n ≥ 2.
√
To prove Tn (a∗ (n, t), t) < Tn (vn , t) on the entire interval (tbif (n), 1/ n) for n ∈ {2, 3, 4},
√
√
√
2(n−1)u
substitute u := n x ∈ (1, n) into (21) so that r(u) := n t(x) = nu
2 +n−2 and x − t(x) =
nx(nx2 −1)
. Then (nx2 − 1)n−1 cancels completely in φ(x), yielding
n2 x2 +n−2

Tn a(x), t(x) =


n(n − 1)n−1 u2n−2 (u2 − 1)
.
2
(nu2 + n − 2)n

14


Writing u = 1+y with y > 0 and evaluating Φn (r(u))−Tn (a(x), t(x)) directly from (9) (verified in
Lean 4.36.0 as n3_one_spike_beats_v3_identity and n4_one_spike_beats_v4_identity):
y2
> 0,
4u2
30y 6 + 99y 5 + 123y 4 + 64y 3 + 12y 2
n = 3 : Φ3 (r(u)) − T3 (a∗ , t) =
> 0,
4(3u2 + 1)3
37y 8 + 176y 7 + 351y 6 + 356y 5 + 181y 4 + 33y 3
n = 4 : Φ4 (r(u)) − T4 (a∗ , t) =
> 0.
8(2u2 + 1)4
n=2:

Φ2 (r(u)) − T2 (a∗ , t) =

Since every coefficient in y > 0 is strictly positive, Sn (a∗ (n, t), t) > Sn (vn , t) holds throughout
√
(tbif (n), 1/ n) for all n ∈ {2, 3, 4}.
√
√
√
Part (d). Let n ≥ 7 and t ∈ (rinfl (n)/ n, 1/ n), so that r0 := n t ∈ (rinfl (n), 1) and
w0 := 1/n ∈ (t2 , winfl ), where winfl := t2 /rinfl (n)2 . Consider the tangent line to ψn,t at w0 = 1/n:
L(w) := ψn,t

1
n

 

′
+ ψn,t

1
n

 

w−

1
n


= Φn (r0 ) −

r0 ′
Φ (r0 )(nw − 1).
2 n

By Theorem 1.2(a), ψn,t is strictly convex on [t2 , winfl ] and strictly concave on [winfl , 1]. Therefore:
1. On [t2 , winfl ], strict convexity implies L(w) ≤ ψn,t (w) with equality only at w = 1/n.
2. On [0, t2 ], since L is strictly increasing and L(t2 ) < ψn,t (t2 ) = 0, we have L(w) < 0 =
ψn,t (w).
3. On [winfl , 1] (if winfl < 1), strict concavity of ψn,t implies that L(w) ≤ ψn,t (w) holds on
all of [winfl , 1] (with strict inequality on (winfl , 1)) if and only if L(1) ≤ ψn,t (1) = Φn (t) =
√
Φn (r0 / n), i.e.
Γn (r0 ) := Φn (r0 ) −

r0
r0
(n − 1)Φ′n (r0 ) − Φn √
2
n


When Γn (r0 ) ≤ 0, taking expectations over Wa =


≤ 0.

2
j=1 Λj aj in (8) and using E[Wa ] = 1/n gives

Pn

1
n

 

Tn (a, t) = E[ψn,t (Wa )] ≥ E[L(Wa )] = L

= Φn (r0 ) = Tn (vn , t),

with strict inequality whenever Wa is not a.s. equal to 1/n, i.e. whenever a ̸= vn (up to signs).
It remains to prove that Γn (1) < 0 for every n ≥ 7. At r0 = 1, using (10),
L(1) r0 =1 = Φn (1) −

n−1 ′
n(n − 1)
Φn (1) =
.
2
2n+1

√
Let us prove Φn (1/ n) > n(n−1)
for all n ≥ 7 (all integer steps verified in Lean 4.36.0 as
2n+1
central_binom_sq_bound, tangent_endpoint_strict_lt_one_sixth, and sqrt_margin_gt_
one_sixth): First, by induction on m ≥ 1,
!2

2m
(3m + 1)
m

≤ 16m .

(24)

Indeed, for m = 1, 4 · 22 = 16; for the inductive step m → m + 1, using (m + 1) 2m+2
m+1 =
2m
2(2m + 1) m , it suffices to note that


(3m + 4)(2m + 1)2 = 12m3 + 28m2 + 19m + 4 ≤ 12m3 + 28m2 + 20m + 4 = 4(3m + 1)(m + 1)2 .
15


√

Taking m = n − 1 in (24) gives 2−(2n−2) 2n−2
n−1 ≤ 1/ 3n − 2. By convexity of Φn on [0, 1]
and (10),
!
√
√


1 Φ′n (0)
1
1
2n − 2
1
n
1
n
√
≥ + √
Φn √
= −
−
>
≥
n
2
n
2 2 · 22n−2 n − 1
2 2 3n − 2
6
√

n
for all n ≥ 3, since 2√3n−2
< 13 ⇐⇒ 9n < 4(3n − 2) ⇐⇒ 3n > 8. On the other
hand, 6n(n − 1) < 2n+1 holds for every n ≥ 7 (at n = 7, 6 · 7 · 6 = 252 < 256; for n ≥ 7,
√
(n+1)n
n(n−1)
1
n+1
8
n(n−1) = n−1 ≤ 6 < 2), hence 2n+1 < 6 < Φn (1/ n), proving Γn (1) < 0 for all n ≥ 7.
At the left endpoint r0 = rinfl (n) (where w0 = 1/n = winfl ), the function g(w) := ψn,t (w) −
′′ (w) < 0 strictly on (w , 1] by Theorem 1.2(a).
L(w) satisfies g(w0 ) = g ′ (w0 ) = 0 and g ′′ (w) = ψn,t
0
Hence g(1) < 0, which gives Γn (rinfl (n)) = −g(1) > 0. By continuity of Γn on [rinfl (n), 1] with
Γn (rinfl (n)) > 0 > Γn (1), the threshold


1
t+
tan (n) := √ sup r ∈ [rinfl (n), 1] : Γn (r) > 0
n
√
√
√
satisfies rinfl (n)/ n < t+
(n) < 1/ n strictly and Γn ( n t+
tan
tan (n)) = 0. Therefore every
√
√
t ∈ [t+
(n),
1/
n)
satisfies
both
r
=
n
t
>
r
(n)
and
Γ
(r
0
n 0 ) ≤ 0, completing the proof of
infl
tan
Part (d).

6

Proof of Theorem 1.5

Proof of Theorem 1.5. Differentiating ∆n (r) = Φn (r) + 2r Φ′n (r) gives the identity
3
r
1
∆′n (r) = Φ′n (r) + Φ′′n (r) = hn (r).
2
2
2
n
We have ∆n (0) = Φn (0) = 1/2 > 0 and ∆n (1) = Φn (1) + 12 Φ′n (1) = − 2n+1
< 0. By Theorem 1.2(a):

• For n ∈ {2, 3, 4}, ∆′n (r) = 12 hn (r) < 0 on (0, 1), so ∆n is strictly decreasing on [0, 1] and
has a unique zero rtan (n) ∈ (0, 1).
• For n ≥ 5, ∆n is strictly decreasing on [0, rinfl (n)] and strictly increasing on [rinfl (n), 1].
In particular, ∆n (rinfl (n)) < ∆n (1) < 0, so ∆n has a unique zero rtan (n) in (0, 1), and it
necessarily satisfies 0 < rtan (n) < rinfl (n).
In all dimensions n ≥ 2, ∆n (r) ≥ 0 for all r ∈ [0, rtan (n)].
√
√
Now fix 0 < t ≤ ttan (n) = rtan (n)/ n, so r0 := n t ∈ (0, rtan (n)]. Consider the tangent line
to ψn,t at w0 = 1/n:
L(w) := ψn,t

1
n

 

′
+ ψn,t

1
n

1
w−
n

 


= Φn (r0 ) −

r0 ′
Φ (r0 )(nw − 1).
2 n

Notice that L(0) = Φn (r0 ) + r20 Φ′n (r0 ) = ∆n (r0 ) ≥ 0, and L′ (w) = − nr20 Φ′n (r0 ) > 0. Set
winfl := t2 for n ∈ {2, 3, 4} and winfl := t2 /rinfl (n)2 for n ≥ 5. Because r0 < rinfl (n) (for n ≥ 5),
we have 1/n > winfl ≥ t2 . We verify ψn,t (w) ≤ L(w) for all w ∈ [0, 1]:
1. On [winfl , 1], ψn,t is strictly concave by Theorem 1.2(a), so ψn,t (w) ≤ L(w) with equality if
and only if w = 1/n.
2. On [0, t2 ], ψn,t (w) = 0 ≤ L(0) < L(w) (with strict inequality on (0, t2 ]).
3. On [t2 , winfl ] (for n ≥ 5), ψn,t is convex, and at both endpoints we have ψn,t (t2 ) = 0 < L(t2 )
and ψn,t (winfl ) < L(winfl ); hence ψn,t (w) < L(w) throughout [t2 , winfl ].
16


Taking expectations over Wa =

2
j=1 Λj aj in (8) and using E[Wa ] = 1/n, we obtain

Pn


1
n

 

Tn (a, t) = E ψn,t (Wa ) ≤ E L(Wa ) = L

√
= Φn ( n t) = Tn (vn , t),

with strict inequality whenever Wa is not a.s. constant, i.e. whenever a ̸= vn up to signs. This
proves (14) and uniqueness.
For the lower bound in (15), convexity of Φn on [0, 1] gives Φn (r) ≥ 12 + Φ′n (0)r and
Φ′n (r) ≥ Φ′n (0) for all r ∈ [0, 1], whence
r
1 3
∆n (r) = Φn (r) + Φ′n (r) ≥ + Φ′n (0)r.
2
2 2
Evaluating at r = rtan (n) (where ∆n = 0) and substituting (10) and (24) gives
√
1
22n−1
2 3n − 2
rtan (n) ≥
=
,
 ≥
3(−Φ′n (0))
3n
3n 2n−2
n−1
√
and dividing by n yields (15). At n = 2, Φ2 (r) = 1−r
2 is linear, so rtan (2) = 2/3 and
√
ttan (2) = 2/3, attaining equality in both bounds.
√
For the asymptotic limit, set fn (c) := Φn (c/ n) as in the proof of Theorem 1.2(a). Then
√
∆n (c/ n) = fn (c) + 2c fn′ (c). Since fn (c) → f (c) := 12 erfc(c/2) pointwise on (0, ∞) with each
fn convex and f differentiable, Pólya’s theorem and Rockafellar’s theorem [11, Theorem 25.7]
2
imply fn (c) → f (c) and fn′ (c) → − 2√1 π e−c /4 uniformly on compact subsets of (0, ∞). Setting
2

u = c/2, the limit function ∆(c) := f (c) + 2c f ′ (c) = 12 (erfc(u) − √uπ e−u ) has derivative
2
2
2
d
√u −u ) = 2u√ −3 e−u (negative on (0, 3/2) and positive on ( 3/2, ∞), while
du (erfc(u) − π e
π
q
p
3 −3/2
e
< 0 and the expression tends to 0− as u → ∞), so ∆(c) has a unique
erfc( 3/2) − 2π
p

p

p

positive root ctan = 2u∗ (u∗ ∈ (0, 3/2)), with ∆(c) > 0 on (0, ctan ) and ∆(c) < 0 on (ctan , ∞).
√
√
For any δ ∈ (0, ctan ), uniform convergence gives ∆n ((ctan − δ)/ n) > 0 > ∆n ((ctan + δ)/ n) for
√
all sufficiently large n; by uniqueness of the root rtan (n) = n ttan (n), this forces nttan (n) ∈
(ctan −δ, ctan +δ), proving limn→∞ nttan (n) = ctan . Exact alternating Taylor-series certification in
verify/verify_zero_float.py (with explicit tail bounds for exp(−u2 ) and erf(u)) establishes
ctan ∈ (1.683763, 1.683765).

7

Proof of Theorem 1.6

Lemma 7.1 (Conditioned Exponential Dominance). Let n ≥ 2, a1 ≥ a2 ≥ · · · ≥ an ≥ 0 with
Pn
2
j=1 aj = 1, and t > 0.
(a) If t < a1 , then for every λ > 0 satisfying a11+t ≤ λ ≤ a11−t and λ(a2 − t) < 1,
(1 + λt)n−2
.
2
2 2
j=2 (1 + λt) − λ aj

2Tn (a, t) ≤ Qn

(25)

(b) If t < a1 , then for every λ ≥ 0 satisfying λ ≤ a11−t and λ(a2 − t) < 1,
Vn (a, t)
1
(1 + λt)n−2
.
≤
Q
2n−1 /(n − 1)!
a1 − t nj=2 (1 + λt)2 − λ2 a2j

(26)

(c) For every t > 0 and every λ > 0 satisfying λ(a1 − t) < 1,
2(1 + λt)n−1
,
2
2 2
j=1 (1 + λt) − λ aj

Vn (a, t)
2
(1 + λt)n
.
<
Q
n
2n−1 /(n − 1)!
t j=1 (1 + λt)2 − λ2 a2j
(27)

2Tn (a, t) < Qn

17


Proof. Write Z = (ε1 a1 −t)E1 +Z ′ where Z ′ = nj=2 (εj aj −t)Ej −tEn+1 is independent of (ε1 , E1 ).
Because a1 > t, for any z ∈ R the conditional probability Fa1 ,t (z) := P((ε1 a1 − t)E1 + z > 0) is
P

Fa1 ,t (z) =


 1 ez/(a1 −t) ,

z ≤ 0,

1 − 1 e−z/(a1 +t) ,

z > 0.

2

2

We claim Fa1 ,t (z) ≤ 12 eλz for all z ∈ R whenever a11+t ≤ λ ≤ a11−t . For z ≤ 0, λ ≤ a11−t
implies z/(a1 − t) ≤ λz, so Fa1 ,t (z) ≤ 21 eλz . For z > 0, set b := a11+t ≤ λ and consider
η(z) := e−λz (1 − 12 e−bz ). Then η(0) = 12 and


η ′ (z) = e−λz −λ +

λ + b −bz
e
2


≤ e−λz −λ +

λ+λ
· 1 = 0,
2


′

so η(z) ≤ 12 for all z > 0. Taking expectations over Z ′ and using E[eλZ ] = (1 + λt)n−2 / nj=2 ((1 +
λt)2 − λ2 a2j ) (finite since λ(aj − t) ≤ λ(a2 − t) < 1 for all j ≥ 2) gives (25).
For parts (b) and (c), let W = ⟨a, Y ⟩ have density fW (t) = Vn (a, t)/ voln (B1n ) = 2n!n Vn (a, t).
By Lemma 2.1, Z = S(W − t) with S ∼ Gamma(n + 1, 1) independent of W , so we use the left
limit pZ (0− ) of its density. Indeed, averaging s−1 fW (t + z/s) over S = s and taking z ↑ 0 is
justified by boundedness of fW , E[S −1 ] = 1/n, and left continuity at every t > 0, including (3).
Thus
Z ∞
1
fW (t)
(n − 1)!
−
pZ (0 ) =
fW (t)fS (s) ds = fW (t) E[S −1 ] =
=
Vn (a, t),
s
n
2n
0
Q

whence Vn (a, t)/(2n−1 /(n − 1)!) = 2pZ (0− ). For part (b), a1 > t and Z ′ has a density because
it includes −tEn+1 . Hence conditioning on Z ′ gives pZ (0− ) = E[qa1 ,t (Z ′ )], where qa1 ,t (z) is the
density of (ε1 a1 − t)E1 at −z:



1
z/(a1 −t) ,
2(a1 −t) e
qa1 ,t (z) =
 1 e−z/(a1 +t) ,
2(a1 +t)

z < 0,
z > 0.

For every λ ∈ [0, a11−t ] and every z ̸= 0, we have qa1 ,t (z) ≤ 2(a11−t) eλz (immediate for z < 0 since
λ ≤ a11−t , and for z > 0 since a11+t < a11−t and e−z/(a1 +t) < 1 ≤ eλz ). Taking expectations over
Z ′ proves (26).
For part (c), the first inequality in (27) is Markov’s inequality Tn (a, t) = P(Z > 0) < E[eλZ ]
(strict because P(Z ≤ 0) ≥ 1/2 > 0 and eλZ > 0 a.s.). For the second inequality, write
P
Z = W0 − tEn+1 where W0 = nj=1 (εj aj − t)Ej is independent of En+1 ∼ Exp(1). For z < 0
the conditional density at z is t−1 e(z−W0 )/t 1{W0 ≥z} , bounded by 1/t. Taking z ↑ 0 retains the
event W0 = 0, which has probability 2−n at a supporting facet. Dominated convergence gives
pZ (0− ) =


1  −W0 /t
1 
1
(1 + λt)n
,
Ee
1{W0 ≥0} < E eλW0 = Qn
t
t
t j=1 (1 + λt)2 − λ2 a2j

since e−w/t 1{w≥0} ≤ eλw for all w ∈ R, strictly on {W0 < 0}, which contains the event that all
signs are negative. Multiplying by 2 and recalling Vn (a, t)/(2n−1 /(n − 1)!) = 2pZ (0− ) establishes
the second bound in (27).
Proof of Theorem 1.6. Fix n ≥ 3 and a ∈ S n−1 ordered as a1 ≥ a2 ≥ · · · ≥ an ≥ 0 with a ̸= e1 .
We divide the proof into five steps. √
√
√
Step 1: Self-contained proof on [1/ 2, 1). Suppose first that t ∈ [1/ 2, 1). Since t ≥ 1/ 2 >
√
1/ n, a supporting facet is impossible. If a1 ≤ t, then maxx∈B1n ⟨a, x⟩ = a1 ≤ t, so Tn (a, t) =

18


q
√
√
0 < Tn (e1 , t) and Vn (a, t) = 0 < Vn (e1 , t). If a1 > t ≥ 1/ 2, then a2 ≤ 1 − a21 < 1 − t2 ≤ t,
so a lies in the one-active region A1 (t). By Theorem 1.1(b),

(a1 − t)n an−2
1
2Tn (a, t) = Qn
2 − a2 ) ,
(a
j=2 1
j

(a1 − t)n−1 a1n−2
Vn (a, t)
Qn
=
2
2 .
2n−1 /(n − 1)!
j=2 (a1 − aj )

Since u 7→ − log(a21 − u) is strictly convex on [0, 1 − a21 ] and (a22 , . . . , a2n ) ≺ (1 − a21 , 0, . . . , 0),
Schur-convexity yields
n
Y

2(n−2)

(a21 − a2j ) ≥ (2a21 − 1) a1

(28)

,

j=2

q

with equality if and only if a2 = 1 − a21 and a3 = · · · = an = 0. Therefore 2Tn (a, t) ≤ fT (a1 )
and Vn (a, t)/(2n−1 /(n − 1)!) ≤ fV (a1 ), where
fT (a) :=

(a − t)n
,
(2a2 − 1)an−2

fV (a) :=

(a − t)n−1
(2a2 − 1)an−2

(a ∈ (t, 1]).

Differentiating their logarithms yields
fT′ (a)
QT (a)
=
,
fT (a)
a(a − t)(2a2 − 1)

fV′ (a)
QV (a)
=
,
fV (a)
a(a − t)(2a2 − 1)

(29)

with QT (a)√:= 2nta2 − 2a − (n − 2)t and QV (a) := −2a3 + 2nta2 − a − (n − 2)t. For n ≥ 3 and
a > t ≥ 1/ 2:
• Q′T (a) = 4nta − 2 > 12 · 12 − 2 = 4 > 0 and QT (t) = nt(2t2 − 1) ≥ 0, so QT (a) > 0 on (t, 1],
whence fT (a1 ) < fT (1) = (1 − t)n .
√
√
√
• Q′V (a) = a(4nt − 6a) − 1: since 4nt − 6a ≥ 12/ 2 − 6 = 6( 2 −
1) > 0 and a > 1/√2 > 0,
√
multiplying these positive lower bounds gives Q′V (a) > √12 · 6( 2 − 1) − 1 = 5 − 3 2 > 0;
combined with QV (t) = (n − 1)t(2t2 − 1) ≥ 0, we get QV (a) > 0 on (t, 1], whence
fV (a1 ) < fV (1) = (1 − t)n−1 .
√
This gives a self-contained proof of parts (a) and (b) for all t ∈ [1/ 2, 1) (recovering Liu and
Tkocz [8]).
3−4t
t
Step 2: Strict monotonicity and existence of tex
S (n) and t̃V (n). Set b1 (t) := 3(1−t) = 1 − 3(1−t)
2

15−17t
1
17t −30t+25
′
and b2 (t) := (15+3t)(1−t)
on (0, 3/4]. Clearly b′1 (t) = − 3(1−t)
2 < 0, and b2 (t) = − 3(1−t)2 (5+t)2 < 0
because the quadratic 17t2 − 30t + 25 has discriminant −800 < 0. Write BT (n, t) = pT (t) b2 (t)n
and BV (n, t) = pV (t) b2 (t)n , where

pT (t) :=

6(5 + t)3 (15 − 17t)
,
t(10 + t)(50 + 90t + 9t2 )

pV (t) :=

18(1 − t)(5 + t)4
.
t2 (10 + t)(50 + 90t + 9t2 )

Both prefactors are strictly decreasing on (0, 3/4] by one-line logarithmic differentiation (dropping
strictly negative terms):
p′T (t)
3
17
1
1
90 + 18t
3
1
3 4
11
=
−
− −
−
− < − = − < 0,
<
2
pT (t)
5 + t 15 − 17t
t
10 + t 50 + 90t + 9t
5+t
t
5 3
15
′
pV (t)
1
4
2
1
90 + 18t
4
2
4 8
28
=−
+
− −
−
<
− < − = − < 0.
pV (t)
1−t 5+t
t
10 + t 50 + 90t + 9t2
5+t
t
5 3
15
Hence CT , BT , CV , BV are all strictly decreasing on (0, 3/4]. As t → 0+ , BT (n, t) → +∞ and
BV (n, t) → +∞ (while CT (n, t) → 9/2 > 1 and CV (n, t) → 6 > 1), so both max(CT , BT ) and
max(CV , BV ) diverge to +∞ as t → 0+ . Take t2 = 7071/10000 and t3 = 5773/10000. We
19


have 2t22 = 99998082/108 < 1 and 3t23 = 99982587/108 < 1. Substitution and clearing positive
denominators give the following bounds. Each row lists ⌊106 BX (n, t)⌋ and ⌊106 CX (n, t)⌋, so
adding one to either entry and dividing by 106 gives a strict upper bound.
X n
t ⌊106 BX ⌋ ⌊106 CX ⌋
T 3
t2
779005
33515
V 3 3/4
942660
0
654512
8726
V 5
t2
V 10 t3
893881
25347
Since 0 ≤ b1 (t) < b2 (t) < 1 at these points, each bound persists in higher dimensions. The
first two rows
tex
< t2 and t̃V (n) < 3/4 for n ≥ 3. The last two give
S (n)√
√ yield unique roots
ex
ex
tV (n) < 1/ 2 for n ≥ 5 and tV (n) < 1/ 3 for√n ≥ 10.
√
Step 3: Case 1 (a1 ≥ 3/4) for t ∈ (0, 1/ 2). Assume t ∈ [tex
S (n), 1/ 2) (for
q part (a))
√
or t ∈ [tex
1 − a21 ≤
V (n), 1/ 2) (for part (b)), and let a1 ≥ 3/4. Then a1 > t and a2 ≤
√
7/4 < 3/4 ≤ a1 . Setting λ := 1/(a1 − t) satisfies a11+t < λ = a11−t and λ(a2 − t) < 1. Since
1 + λt = a1 /(a1 − t) and (1 + λt)2 − λ2 a2j = (a21 − a2j )/(a1 − t)2 , Lemma 7.1(a) and (b) combined
with (28) gives
(a1 − t)n−1 an−2
Vn (a, t)
1
Qn
≤
≤ fV (a1 ).
2
2
2n−1 /(n − 1)!
j=2 (a1 − aj )

(a1 − t)n an−2
1
2Tn (a, t) ≤ Qn
2
2 ≤ fT (a1 ),
j=2 (a1 − aj )

(30)

Notice that fT (3/4)/fT (1) = CT (n, t) and fV (3/4)/fV (1) = CV (n, t). For part (a), CT (n, t) ≤ 1
automatically forces t > 2/(n + 2), because


CT

2
n,
n+2


9
2
=
1−
2
3n


n

9
≥
2

7
9

 3

=

343
>1
162

for all n ≥ 3 (as n 7→ (1 − 2/(3n))n is increasing). Hence QT (1) = (n + 2)t − 2 > 0 while
QT (0) = −(n − 2)t < 0. Because QT is a convex quadratic with QT (0) < 0 < QT (1), QT changes
sign exactly once on (0, 1) from negative to positive; therefore fT is quasiconvex on [3/4, 1] with
fT (a1 ) < max(fT (3/4), fT (1)) = fT (1) for every a1 ∈ (3/4, 1).
Similarly, for part (b), CV (n, t) ≤ 1 automatically forces t > 3/(n + 2), because


CV n,

3
n+2


=6 1−

1
n−1

n−1

≥6

1
2

 2

=

3
>1
2

for all n ≥ 3. Hence QV (1) = (n+2)t−3 > 0, while QV (0) = −(n−2)t < 0 and lima→+∞ QV (a) =
−∞. By Descartes’ rule of signs, the cubic QV (a) = −2a3 + 2nta2 − a − (n − 2)t has coefficient
sign pattern (−, +, −, −), hence at most two positive roots; since one root lies in (1, ∞) by the
intermediate value theorem, QV has a unique root in (0, 1), changing sign once from negative
to positive. Thus fV is quasiconvex on [3/4, 1] with fV (a1 ) < max(fV (3/4), fV (1)) = fV (1) for
every a1 ∈ (3/4, 1).
It remains to confirm strict inequality at the boundary a1 = 3/4: if a2 > t, then P(Z ′ > 0) > 0,
while in Lemma 7.1(a) and (b) both Fa1 ,t (z) < 12 eλz and qa1 ,t (z) < 2(a11−t) eλz hold strictly for
√
all z > 0, making
the first inequality
√
√ in (30) strict; if a2 ≤ t and a2 <2 7/4, then (28) is strict;
and if a2 = 7/4 ≤ t, then t ≥ 7/4 > 33/50 (since 7/16 − (33/50) = 19/10000 > 0), where
CT (n, t) ≤ CT (3, 33/50) = 972/4913 < 1 and CV (n, t) ≤ CV (3, 33/50) = 216/289 < 1, giving
fT (3/4) < fT (1) and fV (3/4) < fV (1) strictly.
√
Step 4: Case 2 (a1 ≤ 3/4) for t ∈ (0, 1/ 2). Assume a1 ≤ 3/4 and the respective threshold
hypotheses of Step 3. We apply Lemma 7.1(c) directly, including when a1 ≤ t. In particular,
√
√
at a = vn and t = 1/ n the term W0 = 0 gives 2pZ (0− ) = 21−n n, precisely the normalized
20
3t
facet volume. Choosing λ := 15−17t
> 0 gives λ(a1 − t) ≤ 15−20t
15−17t = 1 − 15−17t < 1. Put
20


15+3t
15
A := 1 + λt = 15−17t
. Because A > 34 λ = 15−17t
, the function u 7→ − log(A2 − λ2 u) is
Pn
strictly convex on [0, 9/16]. Therefore x 7→ − j=1 log(A2 − λ2 xj ) is strictly Schur-convex on
{x ∈ ∆n−1 : xj ≤ 9/16}, whose unique maximal element under majorization (up to coordinate
9 7
permutations) is x∗ = ( 16
, 16 , 0, . . . , 0). At x∗ ,

A2 −

9t(10 + t)
9 2
λ =
,
16
(15 − 17t)2

A2 −

7 2 50 + 90t + 9t2
λ =
,
16
(15 − 17t)2

and the remaining n − 2 factors each equal A2 . Substituting into (27) and dividing by (1 − t)n
(for 2Tn ) and (1 − t)n−1 (for Vn /(2n−1 /(n − 1)!)) yields
−n
Tn (a, t)
2A3
<
· A(1 − t)
= BT (n, t) ≤ 1,
9
7
2
2
2
2
Tn (e1 , t)
(A − 16 λ )(A − 16 λ )

and

−n
Vn (a, t)
2(1 − t)A4
= BV (n, t) ≤ 1.
<
9 2
7 2 · A(1 − t)
2
2
Vn (e1 , t)
t(A − 16 λ )(A − 16 λ )
√
In particular, whenever tex
V (n) ≤ 1/ n, the last bound at the facet gives
√
√
n
√ n−1 < BV (n, 1/ n) ≤ 1.
[2(1 − 1/ n)]

Combining Steps 1, 3, and 4 proves parts (a) and (b).
Step 5: Explicit O((log n)/n) bounds and asymptotic crossover. By the exact algebraic
identities verified in Lean 4.36.0 (thm6_case1_lt_case2_base, thm6_rate_bound_identity,
thm6_diff_T_pos, and thm6_diff_V_pos), for every t ∈ (0, 3/4]:
15 − 17t
t
< 1 − < e−t/3 ,
(15 + 3t)(1 − t)
3
45
45
pT (t) < ,
pV (t) < 2 .
2t
2t

b1 (t) < b2 (t) =

Indeed:
• (3 − 4t)(15 + 3t) + 12t2 = 3(15 − 17t) gives b1 (t) < b2 (t);
• (3 − t)(15 − 12t − 3t2 ) − 3(15 − 17t) = 3t2 (1 + t) > 0 gives b2 (t) < 1 − t/3 < e−t/3 ;
• 405(10+t)(50+90t+9t2 )−4(15+3t)3 (15−17t) = 1836t4 +29565t3 +186300t2 +492750t > 0
gives pT (t) < 45/(2t);
• 5(10 + t)(50 + 90t + 9t2 ) − 4(1 − t)(5 + t)4 = 4t5 + 76t4 + 565t3 + 2300t2 + 5250t > 0 gives
pV (t) < 45/(2t2 ).
√
√
√
Now let n ≥ 3. For Tn , if (3 log n+4)/n ≥ 1/ 2 then tex
S (n)
√ < 1/ 2 = min(1/ 2, (3 log n+4)/n)
already holds by Step 2; if t := (3 log n + 4)/n < 1/ 2, then using log n ≥ log 3 > 1 and
293
e4/3 > 1 + 43 + 89 + 32
81 = 81 (thm6_elementary_T_margin),
BT (n, t) <

45 −nt/3
45
45 81
3645
e
=
e−4/3 <
·
=
< 1,
2t
2(3 log n + 4)
14 293
4102

9 −4/3
81
and CT (n, t) < 92 e−nt/3 = 2n
e
< 69 · 293
< 1, whence tex
S (n) < (3 log n + 4)/n. √
√
log n)/n ≥ 1/ 2 (which holds for all n ≤ 28), then tex
V (n) = min(1/ 2, t̃V (n)) ≤
√For Vn , if (6√
1/√2 = min(1/ 2, 6(log n)/n), with strict inequality for all n ≥ 5 by Step 2. If t := (6 log n)/n <
1/ 2 (so n ≥ 29), then using log n > 1 (thm6_elementary_V_margin),

BV (n, t) <

45 −nt/3
45n2
45
5
e
=
· n−2 =
< < 1,
2
2
2
2t
72(log n)
72(log n)
8
21


and CV (n, t) < 6e−(n−1)t/3 = 6n−2(n−1)/n < 6/n < 1 (since 2(n − 1)/n > 1 and n ≥ 29 > 6),
whence tex
V (n) = t̃V (n) < (6 log n)/n.
Finally, we prove uniqueness and the asymptotic limit of the crossover t∗ (n) where Sn (vn , t) =
√
Sn (e1 , t), i.e. 2Tn (vn , t) = (1 − t)n . For t ∈ [0, 1/ n], let Kt := {x ∈ B1n : ⟨vn , x⟩ ≥ t}.
By convexity of B1n , (1 − θ)Kt0 + θKt1 ⊆ K(1−θ)t0 +θt1 for all θ ∈ (0, 1), so by the BrunnMinkowski theorem the function gn (t) := (2Tn (vn , t))1/n = (2 voln (Kt )/ voln (B1n ))1/n is concave
√
√
on [0, 1/ n]. Therefore Dn (t) := gn (t) − (1 − t) is concave on [0, 1/ n], with Dn (0) = 0,
√
√
Dn (1/ n) = −(1 − 1/ n) < 0, and right derivative at 0 equal to
!
√
√
√
2 n ′
n 2n − 2
n
′
+
Dn (0 ) =
Φn (0) + 1 = 1 − 2n−2
>0
≥1− √
n
2
n−1
3n − 2
√
for every n ≥ 2 by (24). Hence Dn has a unique zero t∗ (n) in (0, 1/ n), with Sn (vn , t) < Sn (e1 , t)
√
on (0, t∗ (n)) and Sn (vn , t) > Sn (e1 , t) on (t∗ (n), 1/ n]. For the scaling limit, write c = nt
√
and consider dn (c) := 2Φn (c/ n) − (1 − c/n)n . As shown in the proof of Theorem 1.2(a),
√
2Φn (c/ n) → erfc(c/2) pointwise on (0, ∞) while (1 − c/n)n → e−c . On (0, ∞), the limit
2
2
function d(c) := erfc(c/2) − e−c satisfies d(0) = 0, d′ (c) = e−c − √1π e−c /4 = e−c (1 − √1π ec−c /4 ).
√
Since c − c2 /4 increases on (0, 2) and decreases on (2, ∞) with maximum 1 (and e/ π >
√
1 > 1/ π), d′ (c) has sign pattern (+, −, +) on (0, ∞), while limc→∞ d(c) = 0 from below (as
2
erfc(c/2) = O(e−c /4 ) ≪ e−c ). Thus d rises from 0 to a positive maximum, crosses 0 at a unique
root c∗ ∈ (0, ∞) with d′ (c∗ ) < 0, and remains strictly negative on (c∗ , ∞). Choosing any δ > 0
small enough that d(c∗ − δ) > 0 > d(c∗ + δ), for all sufficiently large n we have dn (c∗ − δ) > 0 >
dn (c∗ + δ), forcing nt∗ (n) ∈ (c∗ − δ, c∗ + δ) by uniqueness of t∗ (n). Hence limn→∞ nt∗ (n) = c∗ .
Exact alternating Taylor-series certification in verify/verify_zero_float.py establishes c∗ ∈
(2.376427, 2.376429).

8

Verification Architecture and Open Problems

All algebraic core identities, exact rational interval bounds, and numerical thresholds in this
paper are backed by a five-layer reproducible verification suite in the companion MIT-licensed
repository (https://github.com/lluiseriksson/b1-cross-polytope-slabs):
1. Lean 4.36.0 formalization. The files lean/CrossPolytopeSlabs.lean and lean/
Audit.lean are built strictly on Lean’s Init prelude with -DwarningAsError=true, zero
sorry, zero admit, zero native_decide, and every theorem audited by #print axioms
to depend only on axioms within {propext, Quot.sound}. The Lean module formalizes
the 26 algebraic and integer core identities (the analytic and probabilistic steps such as
Gil-Pelaez inversion, Hermite-Genocchi, Brunn-Minkowski, Rockafellar’s theorem, and
Chernoff conditioning are proved analytically in Sections 2 to 7):
• Binomial and sub-critical margins (Theorems 1.4(d), 1.5, 1.6(c)): binom_mul_fact,
central_binom_step, central_binom_sq_bound,
tangent_endpoint_strict_lt_one_sixth, sqrt_margin_gt_one_sixth.
• Dimension n = 2, one-spike bifurcation, and tbif < t∗ margins (Theorems 1.3, 1.4(a)
to (c)): n2_one_spike_square_identity, n2_one_spike_beats_e1,
cubic_cancellation_exact, bifurcation_factorization,
second_critical_discriminant, one_spike_feasibility_factorization,
one_spike_beats_e1_at_two_over_n, n3_one_spike_beats_v3_identity,
n4_one_spike_beats_v4_identity, wallis_step_identity, tbif_a0_bound,
tbif_ratio_k1_margin, tbif_ratio_k3_margin.
• Conditioned Chernoff-Schur bounds (Theorem 1.6): thm6_case1_lt_case2_base,
thm6_rate_bound_identity, thm6_diff_T_identity, thm6_diff_T_pos,
22


thm6_diff_V_identity, thm6_diff_V_pos, thm6_elementary_T_margin,
thm6_elementary_V_margin.

2. Zero-float exact verification. The script verify/verify_zero_float.py is self-audited
by Python’s ast module to contain zero float literals, zero float() calls, and zero floatingpoint imports (AST purity tuple (0, 0, 0)). It verifies Φn identities for 2 ≤ n ≤ 16,
the instantaneous Schur-convexity counterexample for 3 ≤ n ≤ 10, the finite-range
inequality tbif (n) < t∗ (n) for 2 ≤ n ≤ 149 (together with the n = 150 asymptotic tail
certificate), independent Bernstein checks for p′T (t) < 0 and p′V (t) < 0, and certified
rational interval brackets for every entry of Table 1 and for c∗ and ctan (written to verify/
cert_constants.json).
3. 55-digit arbitrary-precision cross-check. The script verify/hp_check.py independently verifies Theorem 1.1 real integrals (4) and (5) against the residue formulas (7)
to < 10−35 for 2 ≤ n ≤ 6, the complete n = 2 classification, one-spike superiority for
n ∈ {2, 3, 4}, and full agreement with verify/cert_constants.json.
4. Automated test suite with adversarial negative controls. The suite tests/test_
all.py runs under pytest -W error, including negative controls confirming that e1 fails
above tbif (n), that hn (r) ≤ 0 on (0, 1] for n ∈ {2, 3, 4}, that the sub-critical tangent
condition fails for n ∈ {5, 6}, and digit-for-digit concordance between verify/cert_
constants.json and Table 1 in paper/main.tex.
5. Clean LaTeX manuscript build. Continuous integration compiles paper/main.tex
with pdflatex and verifies zero warnings and zero overfull or underfull boxes.
Open problems. Theorem 1.3 settles both slab extrema in dimension two. For n ≥ 3 and
0 < t < 1, the two problems have different unresolved ranges.
1. Minimal slabs. Theorems 1.5 and 1.6 leave only (ttan (n), tex
S (n)), of width O((log n)/n).
Does the diagonal uniquely minimize up to symmetry for 0 < t < t∗ (n) and the coordinate
vector for t∗ (n) < t < 1? Are these the only minimizers at t∗ (n)?
√
2. Maximal slabs. For 1/ n ≤ t < 1, the maximizers are precisely the directions with ∥a∥∞ ≤
√
t, since maxx∈B1n |⟨a, x⟩| = ∥a∥∞ . Theorem 1.4(d) gives the diagonal on [t+
(n), 1/ n)
tan
√
for n ≥ 7. The global classification remains open on (0, 1/ n) for 3 ≤ n ≤ 6 and on
(0, t+
tan (n)) for n ≥ 7. Does e1 maximize globally throughout (0, 2/(n + 2)]? When is the
one-active maximizer a∗ (n, t) of Theorem 1.4(b) globally optimal on In ? Which directions
maximize beyond 2/n in the remaining open range for n ≥ 5?

References
[1] American Institute of Mathematics, Fourier Analytic Methods in Convex Geometry: Problem
List, AIM Workshop, Palo Alto, CA, August 2007, Problem 1.48(d) (Hermann König),
https://aimpl.org/fourierconvex/1/.
[2] K. Ball, Cube slicing in Rn , Proc. Amer. Math. Soc. 97 (1986), 465-473.
[3] F. Barthe, O. Guédon, S. Mendelson, and A. Naor, A probabilistic approach to the geometry
of the ℓnp -ball, Ann. Probab. 33 (2005), 480-513.
[4] F. Barthe and A. Koldobsky, Extremal slabs in the cube and the Laplace transform, Adv.
Math. 174 (2003), 89-114.
[5] C. de Boor, Divided differences, Surv. Approx. Theory 1 (2005), 46-69.
23


[6] H. König, Non-central sections of the simplex, the cross-polytope and the cube, Adv. Math.
376 (2021), 107458 (arXiv:2002.10743).
[7] H. König, Non-central sections of the ℓ1 -ball, arXiv:2312.01321 (2023).
[8] H. Liu and T. Tkocz, A note on extremal non-central sections of the cross-polytope, Adv.
Appl. Math. 118 (2020), 102031 (arXiv:1910.06993).
[9] M. Meyer and A. Pajor, Sections of the unit ball of ℓnp , J. Funct. Anal. 80 (1988), 109-123.
[10] J. Moody, C. Stone, D. Zach, and A. Zvavitch, A remark on the extremal non-central
sections of the unit cube, in: Asymptotic Geometric Analysis, Fields Inst. Commun. 68,
Springer, New York, 2013, pp. 211-228.
[11] R. T. Rockafellar, Convex Analysis, Princeton Mathematical Series 28, Princeton University
Press, Princeton, NJ, 1970.
[12] G. Schechtman and J. Zinn, On the volume of the intersection of two Lnp balls, Proc. Amer.
Math. Soc. 110 (1990), 217-224.

24
