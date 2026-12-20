# Uniform Rademacher Type without a Power Saving in Distance to Hilbert Space: Disproof of Bourgain 1982

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3YW39GTB319EF8TW/](https://airr.science/papers/ARR-2026-3YW39GTB319EF8TW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3YW39GTB319EF8TW/ARR-2026-3YW39GTB319EF8TW-v1.pdf](https://airr.science/papers/ARR-2026-3YW39GTB319EF8TW/ARR-2026-3YW39GTB319EF8TW-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3YW39GTB319EF8TW` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Functional Analysis, Formal verification
- **Keywords:** Jean Bourgain open problems, P017, Functional Analysis, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.00/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263yw39gtb319ef8tw.v1](https://n2t.net/ark:/77985/a1arr20263yw39gtb319ef8tw.v1)

## How to Cite

> Lluis Eriksson (2026). Uniform Rademacher Type without a Power Saving in Distance to Hilbert Space: Disproof of Bourgain 1982. AIRR.SCIENCE, ARR-2026-3YW39GTB319EF8TW (v1). https://airr.science/papers/ARR-2026-3YW39GTB319EF8TW/

```bibtex
@article{arr_2026_3yw39gtb319ef8tw,
  author  = {Lluis Eriksson},
  title   = {{Uniform Rademacher Type without a Power Saving in Distance to Hilbert Space: Disproof of Bourgain 1982}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3YW39GTB319EF8TW (v1)},
  url     = {https://airr.science/papers/ARR-2026-3YW39GTB319EF8TW/},
}
```

## Abstract

For each fixed 1<p<2 we construct n-dimensional spaces of uniformly bounded type p whose Banach--Mazur distance to Euclidean space is at least c_p n/ (2n). This gives a negative answer to Bourgain's question. The unit ball is the closed convex hull of a set defined by coordinate truncations before and after a sign matrix. The key estimate compares truncations at three scales. It controls a fixed block of Rademacher sums before convexification.

## Full Text

AIRR.SCIENCE · ARR-2026-3YW39GTB319EF8TW v1 [Mathematics] 15 Dec 2026

Uniform Rademacher type without a power
saving in distance to Hilbert space
Lluis Eriksson
Abstract
For each fixed 1 < p < 2 we construct n-dimensional spaces of p
uniformly bounded type
p whose Banach–Mazur distance to Euclidean space is at least cp n/ log(2n). This gives
a negative answer to Bourgain’s question. The unit ball is the closed convex hull of a set
defined by coordinate truncations before and after a sign matrix. The key estimate compares
truncations at three scales. It controls a fixed block of Rademacher sums before convexification.

1

The question and the result

Write F = R or C. Let Tp (E) denote the least C such that for every finite family in E and
independent uniform signs εi ,

E

2

X

εi x i

i

1/2


!1/p

≤C

X

∥xi ∥pE

.

i

E

Write d(E, ℓn2 ) = inf T ∥T ∥ T −1 , over all linear isomorphisms from E onto ℓn2 (F). Bourgain [1,
Remark 3, p. 262] asked whether for every p > 1 and finite C the condition Tp (E) ≤ C forces
d(E, ℓn2 ) ≤ Kn1/2−η for some η > 0 and K < ∞ depending only on p, C.
Theorem 1. For every 1 < p < 2 there are constants Cp < ∞ and cp > 0 such that for each n ≥ 2
there is a norm on Fn giving a space En with
s

Tp (En ) ≤ Cp ,

d(En , ℓn2 ) ≥ cp

n
.
log(2n)

Even the choice p = 6/5 refutes the proposed implication, since nη / log(2n) is unbounded
for every η > 0. The qualitative result of Milman and Wolfson [3] and the known logarithmic
improvements are consistent with this lower bound. See [2, Section 5.3] for the rate problem. The
same examples work inside one space for fixed p. Take the ℓ2 sum of the En . It has type constant
at most Cp by summing the squared inequalities and applying Minkowski in ℓ2/p , and contains
each En isometrically.
p

Plan. Sections 2–4 give a self-contained disproof for 1 < p < 4/3. In this range all scale weights
in the squared estimates are rational. Section 5 treats the entire stated range by estimating groups
of output coordinates separately. The block size depends only on p.
The reason to use two truncations is that a sign matrix can have small Euclidean norm on every
sparse restriction even though each of its columns has full support. The first truncation confines
the error in interchanging a signed sum and a coordinate selection to a sparse set. The second
restricts that error to a small set of rows. This works even when both selections depend on the
signs.

1


Rademacher type and Euclidean distance

Lluis Eriksson

2

Two elementary tools

Lemma 2. For each n ≥ 2 there is an n by n sign matrix A such that
√
∥A∥2→2 ≤ 12 n,

q

q

∥AI,J ∥2→2 ≤ L max(|I|, |J|),

L = 12 log(2n)

(1)

for all row and column sets I, J.
Proof. Use independent signs. For real unit vectors u, v, the sum uT Av has moment generating
P
function bounded by exp(t2 /2) at t, since cosh x ≤ exp(x2 /2) and i,j u2i vj2 = 1. Hence its twosided tail at a is at most 2 exp(−a2 /2) by exponential Markov. A 1/4-net on the unit sphere in Rr
of size at most 9r is obtained by a maximal separated set and disjoint balls of radius 1/8 inside the
ball of radius 9/8. Approximating both extremizing vectors costs at most half the operator norm.
A fixed r by r submatrix thus exceeds 2a in norm with probability at most 2 · 81r exp(−a2 /2).
p
√
Use a = 6 n for the full matrix and a = 6 r log(2n) for each square restriction. The failure
probability is at most
!r
n
X
81n2
−18 n
2(81e ) + 2
< 1.
(2n)18
r=1
Pad rectangles to squares. A real matrix has the same Euclidean norm over both fields by applying
it to real and imaginary parts.
Lemma 3. Let H : Fn → [0, ∞) be absolutely homogeneous with bounded unit sublevel set
containing the coordinate vectors. Let B be the closed convex hull of this set and E the space with
unit ball B. Suppose m ≥ 2 and

EH

m
X

!2 1/2

εi x i

≤B



i=1

m
X

!1/2

H(xi )

2

(2)

i=1

for all xi . If B ≥ 1 and ρ = Bm1/2−1/p < 1 for 1 < p < 2, then Tp (E) ≤ 1 + B/(1 − ρ).
Proof. The hull is balanced, bounded and absorbing, with gauge ∥·∥E ≤ H. First take xi = ai ui
with ai ≥ 0 and each ui a finite convex combination of points with H ≤ 1. Let independent Yi
have the corresponding finite laws, so EYi = ui . Jensen for each sign choice, the gauge bound and
(2) give
Eε

m
X
i=1

2

m
X

≤ EY Eε H

εi x i

i=1

E

!2

εi ai Yi

≤ B2

X

a2i .

i

Pass to the closure by continuity of the norm, then take ai = ∥xi ∥E .
For mj inputs the resulting norm inequality has constant B j . Indeed, group into m blocks,
put independent signs inside them and multiply by independent block signs. The final signs are
still jointly uniform. Condition first on the internal signs and use induction. For an arbitrary
P
nonzero family, normalize i ∥xi ∥pE = 1 and order by decreasing norm. The first term costs at
most one. Ranks mj + 1 through mj+1 have norms at most m−j/p , so their L2 cost is at most
B j+1 mj(1/2−1/p) , padding by zeros. Sum by Minkowski.

2


Rademacher type and Euclidean distance

Lluis Eriksson

3

The construction and the distance bound

Fix the matrix of Lemma 2. For a real k > 0, let Pk x retain the min(n, ⌊k⌋) largest coordinates in
modulus, breaking ties by increasing index. Put
τk x = x − Pk x,

|y|[k] = ∥Pk y∥2 = max ∥yI ∥2 ,
|I|≤k

K = {4j : j ∈ Z}.

The selected sets depend on the input. They are nested for each fixed vector. The tail has the
smallest Euclidean norm left after changing at most k coordinates, by comparison of sums of
squares. For integer k ≥ 1,
∥τk y∥∞ ≤ k −1/2 |y|[k] .
(3)
This holds also for k ≥ n, when the tail vanishes.
For a positive integer a, choose m = 4a and set
√
W = 6(1 + m2 )L2 .
s = m,
For k ∈ K define uk (x) = ∥τk x∥22 and vk (x) = |Aτk x|2[k] . Use the nonnegative homogeneous function
H(x)2 = U (x) + W −1 V (x),

U (x) =

X√

k uk (x),

V (x) =

k∈K

X

k −1/2 vk (x).

(4)

k∈K

The terms with k ≥ n vanish. Those with k < 1 contribute exactly ∥x∥22 to U and zero to V . Thus
H ≥ ∥·∥2 and H(ej ) = 1. Take the closed convex hull in Lemma 3. No continuity or triangle
inequality for H is required.
√
√
Proposition 4. For the resulting norm, d(E, ℓn2 ) ≥ n/(12(1 + W )).
Proof. The scale k = 1 gives
∥Ax∥∞ ≤ ∥AP1 x∥∞ + ∥Aτ1 x∥∞ ≤ ∥x∥2 +

q

V (x) ≤ (1 +

√
W )H(x).

√
The bound 1 + W on each row functional passes to the closed convex hull. Given any isomorphism
T : E → ℓn2 , write A = F T with
AT −1 . Each column of T has Euclidean norm at most ∥T ∥,
√ F =−1
each row of F at most (1 + W ) T
. Consequently
√
√
n2 = | tr(A∗ F T )| ≤ ∥A∗ F ∥HS ∥T ∥HS ≤ 12 n · n(1 + W ) ∥T ∥ T −1 ,
where the norms on T, T −1 without subscripts refer to the displayed isomorphism. Take the
infimum.
It remains to show that convexification gives a uniform type bound. For that step we compare
the rows selected after taking a signed sum with larger sets selected on the individual inputs.

3


Rademacher type and Euclidean distance

Lluis Eriksson

4

Moving the truncation through a signed sum

Let z =

Pm

2
2
i=1 εi xi for independent uniform signs. For each k ∈ K write G = (1 + m )L k = W k/6.

Lemma 5. For all choices of the vectors,


E 6Guk (z) + vk (z) ≤

m
X


12Guk/m (xi ) + 6Gumk (xi ) + 6vmk (xi ) .

(5)

i=1

Proof. The union of the supports of Pk/m xi has size at most k. Approximate z on that union and
use orthogonality of the signs to get
Euk (z) ≤ E

m
X

2

εi τk/m xi

i=1

=

X

uk/m (xi ).

(6)

i

2

This proves (5) for k < 1 since vk = 0. Otherwise put wi = τmk xi , yi = Awi , hi = Pmk yi ,
fi = yi − hi . Then
Aτk z =

m
X

εi hi +

i=1

m
X

d = τk z −

εi fi + Ad,

m
X

i=1

εi w i =

i=1

m
X

εi Pmk xi − Pk z.

i=1

The maximizing rows on the left can depend on all signs. For the first term we can pay for all
rows, since the hi are fixed before sampling. For the second, (3) and Cauchy–Schwarz give
E

m
X
i=1
m
X
i=1

2

εi hi

[k]
2

εi fi

[k]

≤E

m
X

2

εi hi

=

X

vmk (xi ),

i=1

2

i

X

∥fi ∥2∞ ≤

X

≤ km

i

vmk (xi ).

i

By the second expression for d, its support has size at most k + m(mk). Apply (1) to this support
and any set of at most k rows. Thus
!

E|Ad|2[k] ≤ G E ∥d∥22 ≤ 2G

Euk (z) +

X

umk (xi ) .

i

Bound the squared norm of the three-term sum by three times the sum of squares, add 6GEuk (z)
and use (6). This gives (5).
√
Conclusion for 1 < p < 4/3. Divide (5) by k and sum. Both shifts permute K and all series
P
P
converge. Writing U∗ = i U (xi ) and V∗ = i V (xi ), we get
W EU (z) + EV (z) ≤ (2s + s−1 )W U∗ + 6sV∗ ≤ 6s(W U∗ + V∗ ).
√
√
Hence B = 6 m1/4 works in (2). Choose m so 6 m3/4−1/p < 1. For example, p = 6/5, m = 218
give ρ2 = 3/4. Lemma 3 and Proposition 4 now disprove the proposed power saving.

4


Rademacher type and Euclidean distance

Lluis Eriksson

5

Extension to every fixed type below two

Fix 1 < p < 2 and 0 < δ < 1/p − 1/2. Set β = 1/2 − δ. We keep the choice m = 4a with a to be
specified and change the weights in (4). Put
ak (x) = k δ ∥τk x∥2 ,

bk (x) = k −β |Aτk x|[k] ,

HD (x)2 =

X


ak (x)2 + D−2 bk (x)2 .

k∈K

Here D ≥ 1 will be a constant depending on m, δ times L. The sum of k 2δ over k < 1 in K is
c2δ = (42δ −1)−1 . Thus HD (ej ) = cδ and HD (x) ≥ cδ ∥x∥2 . On its unit sublevel set ∥Ax∥∞ ≤ c−1
δ +D
√
by k = 1. Repeating the proof of Proposition 4 with HD /cδ gives d(E, ℓn2 ) ≥ n/(12(1 + cδ D)).
P
Write a∗k = ( i ak (xi )2 )1/2 and similarly b∗k . Use ∥·∥L2 for the signs and ∥·∥ℓ2 for the scales. By
(6),
∥ak (z)∥L2 ≤ mδ a∗k/m .
(7)
We will show, with constants independent of n and with Cδ also independent of m, that


∥bk (z)∥L2 k

ℓ2

≤ Cδ ∥b∗ ∥ℓ2 + Cm,δ L ∥a∗ ∥ℓ2 .

(8)

Replacing the tail of the sum.
Take k ≥ 1, as bk = 0 otherwise. Set yi = Aτk xi at this
P
scale. The difference τk z − i εi τk xi is supported on at most (m + 1)k coordinates. By (1), (7)
and orthogonality, its contribution after applying A to the scaled top-coordinate norm satisfies
k −β

Aτk z −

m
X
i=1


√
≤ L m + 1 mδ a∗k/m + a∗k .

εi y i
[k] L2

This fits the second term of (8) after summation in ℓ2 since k 7→ k/m is injective on K. We now
estimate the signed sum of the yi .
A bound at larger ranks. Write yi∗ (j) for the jth largest modulus, zero past n. For l ∈ K
with l ≥ k, we have
yi∗ (l + 1) ≤ l−1/2 |yi |[l] ≤ l−δ bl (xi ) + Lk −δ ak (xi ).
(9)
Indeed, τk xi − τl xi has at most l nonzero coordinates and norm at most ∥τk xi ∥2 by nesting. Apply
(1) on any l output coordinates. The first term of (9) will be summable after a moment estimate.
Grouping the rows by rank. Choose an even integer r > 1/δ and R ∈ K with R ≥ m1/(2δ)
minimal. Split each yi by its own ranking into the first k terms, the groups of ranks (l, 4l]
for l = k, 4k, . . . , Rk/4, and the remainder past Rk. The first parts contribute at most b∗k to
√
P
k −β | i εi yi |[k] 2 by orthogonality. For the remainders, bound by k times the sum of their
L
supremum norms before scaling. By (9) their contribution is at most
√
√

m R−δ b∗Rk + La∗k ≤ b∗Rk + mLa∗k .

5


Rademacher type and Euclidean distance

Lluis Eriksson

Intermediate ranks.
gi ,

Let gi agree with yi on ranks (l, 4l] and vanish elsewhere. For any vectors
m
X

E

r !1/r

≤ Kr

εi gi

i=1

!1/2
X

∥gi ∥2r

.

i

r

Indeed the scalar rth moment estimate follows by expanding the even moment. Every surviving
P
tuple has a pairing of equal indices, and each pairing contributes at most ( i |gi (j)|2 )r/2 at
coordinate j after taking absolute values. We may take Kr = (1 · 3 · · · (r − 1))1/r . Sum over j and
apply the triangle inequality in ℓr/2 . Since |y|[k] ≤ k 1/2−1/r ∥y∥r and ∥gi ∥r ≤ (4l)1/r yi∗ (l + 1), use
L2 ≤ Lr on the sign probability space and (9) to obtain
m
X

k −β

h

i=1

i

≤ 41/r Kr (k/l)δ−1/r b∗l + L(l/k)1/r a∗k .

εi gi
[k] L2

Take the ℓ2 norm over k ≥ 1 for each fixed l/k = 4j and sum by Minkowski. The coefficients
4−j(δ−1/r) have a sum bounded independently of R. The other sum is finite for fixed m, δ. Together
with the first parts, the remainders and the replacement estimate this proves (8).
Explicitly, writing R = 4J and taking r to be the smallest eligible even integer, we may use
Cδ = 2 +
Cm,δ =

√

41/r Kr
,
1 − 4−(δ−1/r)
δ

m + 1(m + 1) +

√

m+4

1/r

Kr

J−1
X

4j/r .

j=0

Only the second constant contains the number of groups.
Choice of constants.

Take D = (1 + Cm,δ )L. By (7) and (8),


EHD (z)

2

1/2

!1/2
δ

≤ (m + 1 + Cδ )

X

HD (xi )

2

.

i

Choose a power of four m sufficiently large
that (mδ + 1 + Cδ )m1/2−1/p < 1. Lemma 3 applies to
p
HD /cδ . Since D is a fixed multiple of log(2n), the distance estimate proves Theorem 1.
□

References
[1] J. Bourgain, A Hausdorff–Young inequality for B-convex Banach spaces, Pacific J. Math. 101 (1982),
255–262.
[2] T. de Laat and M. de la Salle, Approximation properties for noncommutative Lp -spaces of high rank
lattices and nonembeddability of expanders, arXiv:1403.6415v3, 2015.
[3] V. D. Milman and H. Wolfson, Minkowski spaces with extremal distance from the Euclidean space,
Israel J. Math. 29 (1978), 113–131.

6
