# Smaller exponential thresholds for Zarankiewicz, Turán and multicolour Ramsey numbers

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7HMACE4EYZ8CK9DM/](https://airr.science/papers/ARR-2026-7HMACE4EYZ8CK9DM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7HMACE4EYZ8CK9DM/ARR-2026-7HMACE4EYZ8CK9DM-v1.pdf](https://airr.science/papers/ARR-2026-7HMACE4EYZ8CK9DM/ARR-2026-7HMACE4EYZ8CK9DM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7HMACE4EYZ8CK9DM` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Bernardo Quintero
- **Subjects:** Combinatorics, Graph theory, Formal verification
- **Keywords:** Zarankiewicz problem, Turan numbers, multicolour Ramsey numbers, random algebraic constructions, Kovari-Sos-Turan, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.05/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267hmace4eyz8ck9dm.v1](https://n2t.net/ark:/77985/a1arr20267hmace4eyz8ck9dm.v1)

## How to Cite

> Bernardo Quintero (2026). Smaller exponential thresholds for Zarankiewicz, Turán and multicolour Ramsey numbers. AIRR.SCIENCE, ARR-2026-7HMACE4EYZ8CK9DM (v1). https://airr.science/papers/ARR-2026-7HMACE4EYZ8CK9DM/

```bibtex
@article{arr_2026_7hmace4eyz8ck9dm,
  author  = {Bernardo Quintero},
  title   = {{Smaller exponential thresholds for Zarankiewicz, Turán and multicolour Ramsey numbers}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7HMACE4EYZ8CK9DM (v1)},
  url     = {https://airr.science/papers/ARR-2026-7HMACE4EYZ8CK9DM/},
}
```

## Abstract

We obtain the Kővári–Sós–Turán order for the sided Zarankiewicz problem at balance, and the corresponding lower bound for m ≤ n^a, a ≥ 1, when t > 2^(s + O(√(as))). For ordinary graphs, where both orientations are forbidden, a sufficient condition is t > Λ^s 2^(O(√s)) with Λ = 4(135/16)^(1/16) < 4.571. The base comparisons are for sufficiently large s. We give explicit finite thresholds, including the constants 40 and 84 in the respective square-root errors in the binary logarithms. This reduces Bukh's sufficient exponential bases of 3 and 9 at balance. We construct one colouring controlling prescribed common-neighbour patterns. Applications include diagonal and off-diagonal multicolour Ramsey numbers, clique counts through K_{s+1}, and uniform hypergraphs. The method uses equations of several weighted degrees and a count of pairs of subspaces with small coordinatewise product. A separate lower bound shows that base two is optimal for a specified class of weighted degree certificates. All theorems, lemmas and corollaries have accompanying proofs in Lean.

## Full Text

Smaller exponential thresholds for Zarankiewicz,
Turán and multicolour Ramsey numbers
Bernardo Quintero
bernardo.quintero@gmail.com

19 December 2026
Abstract
We obtain the Kővári–Sós–Turán order for the sided Zarankiewicz problem
at balance,
√
ordinary
and the corresponding lower bound for m ≤ na , a ≥ 1, when t > 2s+O( as) . For √
graphs, where both orientations are forbidden, a sufficient condition is t > Λs 2O( s) with
Λ = 4(135/16)1/16 < 4.571. The base comparisons are for sufficiently large s. We give
explicit finite thresholds, including the constants 40 and 84 in the respective square-root
errors in the binary logarithms. This reduces Bukh’s sufficient exponential bases of 3
and 9 at balance. We construct one colouring controlling prescribed common-neighbour
patterns. Applications include diagonal and off-diagonal multicolour Ramsey numbers,
clique counts through Ks+1 , and uniform hypergraphs. The method uses equations of
several weighted degrees and a count of pairs of subspaces with small coordinatewise
product. A separate lower bound shows that base two is optimal for a specified class
of weighted degree certificates. All theorems, lemmas and corollaries have accompanying
proofs in Lean.

1

Results

Let z(m, n; s, t) be the maximum number of ones in an m by n zero-one matrix with no allone rectangle on s rows and t columns. Let ex(n, Ks,t ) be the maximum number of edges
in an ordinary n-vertex graph forbidding Ks,t in either orientation. The Kővári–Sós–Turán
estimate [11] gives
z(m, n; s, t) ≤ (t − 1)1/s mn1−1/s + (s − 1)n.
How large must t be to attain the power in the first term? The norm graphs of Kollár, Rónyai
and Szabó [10] and Alon, Rónyai and Szabó [1] led to the factorial threshold t > (s − 1)!
at balance. Bukh [4, Theorems 1 and 2] proved that exponential thresholds suffice. His
2/3
ordinary bound uses 9s s4s , and the sided one gives 3s+o(s) when m = n. We improve both
exponential bases.
Theorem 1. For s ≥ 2, a ≥ 1 and
√

1 ≤ m ≤ na ,

t > 2s+40 as ,

one has z(m, n; s, t) ≥ (1 − o(1))mn1−1/s as n1/s → ∞. The error tends to zero uniformly in
the indicated parameters.
For ordinary graphs define
Λ = 4(135/16)1/16 = 4.57033835 . . . .

(1)

√
Theorem 2. If s ≥ 2 and t > Λs 284 s , then

ex(n, Ks,t ) ≥ (1/2 − o(1))n2−1/s
uniformly as n1/s → ∞. For fixed s, t in this range the exponent is sharp. In particular
t > 4.571s suffices for all sufficiently large s.
1


The lower-order terms matter. At balance the displayed thresholds in Theorems 1 and 2
fall below 3s and 9s from s = 4676 and s = 7383, respectively. Indeed the two comparisons
√
√
require s > 40/ log2 (3/2) and s > 84/ log2 (9/Λ). The comparison with 4.571s instead
requires s > (84/ log2 (4.571/Λ))2 ≈ 1.62 · 1011 . The actual degree products in Sections 3
and 6 give sharper sufficient bounds.
The change in the thresholds is visible when s varies. For example let s ∼ c log log n and
t = ⌈(log n)α ⌉ with 0 < α < 1, using natural logarithms. The respective lower bounds hold for
c < α/ log 2 and c < α/ log Λ. The logarithm of the expected number of copies with disjoint
labelled sides in a random graph at density c0 n−1/s , with fixed c0 > 0, is (1 + o(1))s log n even
if one divides by s! t!. In this range the most direct first-moment test is far from sufficient.
The question concerns the sufficient size of the larger forbidden part. The diagonal exponent, already for K4,4 , remains open here. Also, for fixed s and very large a, the dependence
of Theorem 1 on a is weak. For that direction see Conlon [7], Bukh [4] and Chen, Liu, Yang
and Ye [5].

1.1

A simultaneous colouring theorem

A d-graph is a simple d-uniform hypergraph. For a (d − 1)-graph F with S edges and no
isolated vertices, write F (t) for the d-graph obtained by adjoining each of t new vertices
separately to every edge of F . Thus for d = 2 we obtain KS,t . We call the new vertices the
apex set.
Theorem 3. Fix d ≥ 2. For every S ≥ 2 the explicit integer of Section 6 satisfies
√

4S ≤ L = Ld (S) ≤ ΛS 2Cd S ,

C2 = 84,

and has the following property. As a prime q → ∞ there exists a colouring of the d-sets of
a set of size (1 + o(1))q S with colours in [q] such that, for every list E1 , . . . , ES of distinct
(d − 1)-sets and every list of colours γ1 , . . . , γS , at most L vertices v outside their union satisfy
χ(Ei ∪ {v}) = γi

(1 ≤ i ≤ S).

(2)

The size estimate is uniform for varying S. The sets Ei may intersect arbitrarily.
(d)

We can fix a common constant Cd in Theorem 3 and the applications below. Let RK (H)
be the diagonal K-colour Ramsey number. For graphs we write rK (H; Kn ) for the Ramsey
number with K colours targeting H and one further colour targeting Kn . Let ex(n, J, H) be
the maximum number of unlabelled, possibly non-induced copies of J in an H-free d-graph
on n vertices.
Corollary 4. Fix d, S, F as above with S ≥ 2, and use L = Ld (S).
1. For fixed positive integers h, t with t > hS L,
ex(n, F (t)) ≥ (h/d! − o(1))nd−1/S ,

(d)

RK (F (t)) ≥ (1 − o(1))(hK)S ,

as n → ∞ and K → ∞, respectively.
2. If t > L and J is a fixed d-graph with v vertices and e ≤ S 2 edges, then


ex(n, J, F (t)) ≥

1
− o(1) nv−e/S .
| Aut J|


In particular, for s ≥ 2, 2 ≤ m ≤ s + 1 and t > L2 (s),
m

ex(n, Km , Ks,t ) = Θm,s,t nm−( 2 )/s .
2


3. For fixed s ≥ 2, K ≥ 3 and t > L2 (s),
rK (Ks,t ; Kn ) = Θs,t,K (n/ log n)s .


There is no partiteness hypothesis on F in the first two conclusions. If F is not (d − 1)partite, then F (t) is not d-partite, since one apex rules out its own colour on the entire base.
In that case a complete balanced d-partite host already gives ex(n, F (t)) = Θd (nd ).
Chen, Liu, Yang and Ye [5, Theorems 1.3, 1.5, 1.7, 1.11 and 1.13] extended the random
algebraic method to these problems. In the graph case their Corollaries 1.9 and 1.12 give base
27 for clique counts and diagonal multicolour Ramsey numbers, with an additional restriction
on m for clique counts. Their off-diagonal result uses base 9. We lower all three bases to Λ
and allow the whole clique range above. The power laws themselves for sufficiently large t
have predecessors discussed in [5]. In particular the acknowledgements in [5] credit Jie Ma
and Boris Bukh with posing and resolving the problem of their Corollary 1.12. For mixed
Ramsey numbers with rational exponents and more general rooted bipartite graphs, see Yang
[15, Theorem 1.1].

1.2

Method

As in Bukh’s construction, the vertices are cut from an enlarged affine space by random
equations. We keep degree two on most coordinates. First we expose leading terms. A bound
on the dimension of their common cone forces the components left to cut to project onto many
independent coordinates of a small block. There we can use higher degrees at a small cost in
weighted Bézout.
In the symmetric problem we count minimal dependencies of point evaluations using two
nested subspaces. Quadratics force a bilinear form to vanish on the larger one and cubics
force a trilinear identity on the smaller one. A rank estimate for coordinatewise products
then allows some auxiliary equations of lower weighted degree. Finally we use a symmetric
tensor, paying explicitly for the correlations.
Section 2 gives the intersection estimate and Section 3 the sided result. Sections 4–5
treat evaluation ranks. Sections 6–8 give the colouring and applications. Section 9 proves a
limitation of the method.

2

Random intersections of several weights

All geometric statements are over an algebraic closure of the coefficient field. A hypersurface
cut on an irreducible affine variety gives the empty set, the whole variety or a pure codimensionone section. In a proper cut the sum of component degrees is at most the old degree times
the degree of the equation, by Bézout [12, Theorem 1.1]. Components contained entirely
in a hypersurface may be retained with their old degrees. A variety of dimension j has j
algebraically independent coordinate functions on a component of dimension j.
By geometric rank we mean the dimension of the image of the restriction map after
extending scalars to the algebraic closure. In particular, the probability that a fresh uniform
polynomial from a given Fq -space contains a specified geometric component is at most q −r
when the geometric rank of restrictions is at least r. Fix the coefficients outside r independent
columns of the restriction map. There is at most one choice for the remaining coefficients,
also for an affine translate of the sampling space.
Lemma 5. Over an algebraically closed field, let a finite union of irreducible affine cones with
vertex at the origin span a space of dimension j. If each cone has dimension at least u, the
restrictions of homogeneous quadratics to the union have rank at least (u + 1)j/2.

3


Proof. Choose a basis e1 , . . . , ej in the union. Vanishing forces the diagonal coefficients to be
zero. At ei the differential must annihilate the tangent space to a component containing ei .
This space contains the radial line and has dimension at least u. Thus we have at least u − 1
independent linear conditions on the off-diagonal coefficients indexed by pairs containing i.
Put each system separately in echelon form using the same ordering of all pairs. A leading
variable can belong to at most two such systems. Taking one row for each distinct leading
variable yields at least j(u−1)/2 independent conditions in addition to the j diagonal ones.

2.1

The spaces of equations

We work in characteristic at least five. Let S ≥ 2 and T ≥ S 2 be integers. Write R for the
number of z coordinates below. Set
u=

q


l

6T /S ,

1/4

v = (24T )

m

(

,

κ=

u
2u

R = 0,
R > 0,

w = κ + v.

For 1 ≤ i ≤ w set
i+j 
≥ T }.
i

δi = min{j ≥ 4 :
Since T ≥ S 2 , we have T 1/4 ≤
w
X

p

p

T /S, hence w = O( T /S). We use the explicit estimate
q

log2 δi ≤ 2w + 3v + 2 log2 T = O( T /S).

(3)

i=1

For i ≤ 3, δi ≤ 4T 1/i by i+j
≥ j i /i!. For 4 ≤ i ≤ v we have δi ≤ 9v/i. Indeed for i, j ≥ 4,
i

i j
4
1/4 /i⌉. Here j ≥ 4
Vandermonde’s identity gives i+j
≥
i
4 4 ≥ (ij/16) , so take j = ⌈16T
1/4
1/4
1/4
since v ≤ 4T , and ij ≤ 16T
+ v ≤ 9v since 16/24
< 8. For i ≥ v, δi = 4. Thus
Q
2
v
2
v
2
v
i (δi /4) ≤ T (9v/4) /v! ≤ T (9e/4) ≤ T 8 , as claimed.
Use blocks of affine coordinates


y ∈ AB ,

z ∈ AR ,

e ∈ Aw ,

x = (z, e),

M = B + R,

b = M + w.

Let P be the number of auxiliary equations of lower weighted degree. Assume
0 ≤ P ≤ R,

2M 2 ≤ T,

B − P ≥ S,

N = M − P.

(4)

We allow P = R = 0. In particular M ≥ S and T ≥ 2S 2 . All polynomial spaces use
independent uniform coefficients on their distinct monomials. Take
H = {polynomials of total degree at most two in all variables}
+ {cubics in x} + {quartics in e},


C = Q(x) +

PB

i=1 yi Ai (x) : deg Q ≤ 2, deg Ai ≤ 1

.

Here cubics and quartics in the additional summands may be taken homogeneous. When e is
fixed give y, z weights 3, 2 respectively. The parts of assigned weight five in the C equations
are bilinear forms in y, z.
Lemma 6. Fix P equations from C whose weight-five parts have common cone of dimension N
in the y, z variables. Add N independent uniform equations from H followed by w independent
uniform polynomials in all variables of respective total degrees at most δw , . . . , δ1 . Except with
probability at most
q −2T + b4b

w
Y

i=1

4


δi q −T ,

(5)


the common affine zero set is finite, possibly empty. Whenever finite it contains at most
2b (3/2)R (5/6)P

w
Y

δi

(6)

i=1

distinct geometric points. If the first P equations are drawn independently and uniformly,
their required cone condition fails with probability at most P 2P q −(B−P +1) .
Proof. For the last statement consider the first bilinear part failing to cut properly. Each
component before this cut has dimension at least M − P + 1 > B. Thus some z coordinate
is nonzero on it and its projection to the y block has dimension at least B − P + 1. Multiplying independent y coordinates by that z coordinate gives the required rank. At most 2P
components occur at any step.
The leading cone. With the P equations fixed as in the lemma, expose only the weight-six
parts in y, z of the next N equations. These are independent
Qi (y) + Ci (z),
where Qi , Ci are independent uniform homogeneous quadratics and cubics. If R = 0 take
Ci = 0. We first show that the cone cut out by all P + N leading forms has dimension less
than κ except with probability at most q −2T .
Each component of any prefix is stable under (y, z) 7→ (λ3 y, λ2 z) for λ ̸= 0. Indeed the
image closure of the component times the multiplicative group is irreducible and contains
the component. Both projected closures are therefore ordinary cones. A final component of
dimension at least κ must project in dimension at least u to one of the two blocks, necessarily
the y block if R = 0.
Trace the component backwards through the successive intersections, choosing a containing
component at each earlier step. At each step the dimension along this chain either drops by
one or the new equation contains the entire preceding component. This follows by maximality
of the chosen component after the cut. To estimate the probability of many containments,
prescribe their step indices. At each prescribed index condition only on the earlier equations
and take a union over their current components with the required properties. At most 3M
components occur. More precisely, let Ai denote the corresponding containment event at step
i. It depends only on the first i random forms. A component is eligible if its z-projection has
dimension at least u in the first case below. In the second case we work inside W × AR and
require a y-projection of dimension at least u whose Frobenius orbit spans the prescribed W .
If each eligible component requires rank at least r, the conditional probability given the past
is at most min(1, 3M q −r ). Iterating conditional expectation at the indices in I from last to
first gives
\ 
2
P
Ai ≤ 3M q −r|I| ,
i∈I

since |I| ≤ N ≤ M . There are at most 2M choices of I.
If the z-projection has dimension at least u, at least 2u containments occur since the
initial cone has dimension N . Choose |I| = 2u such steps. Each preceding component still
has projection
dimension at least u. Algebraically independent coordinates give cubic rank at
u+2
least 3 . The probability in this case is at most
u+2

2

2M 3M q −2u( 3 ) .
Otherwise the y-projection has dimension at least u. Let W be the linear span of all
Frobenius conjugates of its closure and j = dim W . This is a rational space, as seen from a

5


reduced echelon basis. For each u ≤ j ≤ B there are at most 4q j(B−j) possibilities, by the
Gaussian binomial formula.
Fix such a W and restrict all equations to W × AR . The final component remains a
component by maximality. Inside this product the same Bézout bound and stability under
(y, z) 7→ (λ3 y, λ2 z) apply again. The initial cone there has dimension at most min(N, j + R)
by the unrestricted initial dimension N . Thus at least
F = κ + max(0, B − P − j)
containments occur. Choose |I| = F such steps. Each preceding component on this chain still
has projected orbit spanning W , with projection dimension at least u. A rational equation
containing it vanishes on its entire orbit. From Qi alone, Lemma 5 gives at least (u + 1)j/2
independent conditions, also when Ci is fixed first. Since F j ≥ (B −P )u ≥ Su, the probability
in this case is at most
2
2
4B 2M 3M q B /4−Su(u+1)/2 .
For the inequality on F j, if j < B −P use (j −u)(B −P −j) ≥ 0 and otherwise use F ≥ κ ≥ u.
We used j(B − j) ≤ B 2 /4. Both negative exponents have magnitude at least 3T before the
subspace count, since Su2 /2 ≥ 3T and u4 /3 ≥ 12T by T ≥ S 2 . The two estimates sum to at
most q −2T because
2
2
2
(1 + 4B)2M 3M q B /4 ≤ q 2M ≤ q T .
2

Here M ≥ 2, so (1 + 4M )2M ≤ 5M , and 34 < 53 .
The remaining coefficients. Assume the leading cone has dimension less than κ. Each
component of the cone after the first P and any j of the N main equations in sequence contains
the origin. Hence its dimension is at most N − j + κ − 1, since the remaining N − j cuts
lower dimension by at most one each. For every fixed e, the corresponding affine fibre in y, z
satisfies the same upper bound.
To see the fibre bound, substitute third powers for y and squares for z. This finite surjective map preserves dimensions of inverse images. Homogenize the resulting equations to
the assigned degrees five and six. Their restrictions at infinity are the pulled-back leading
forms, including zero when a degree drops. The projective closure of a positive-dimensional
affine component meets infinity in dimension one less, there lying in the projectivization of
the pulled-back leading cone. The same argument applied just to the P equations gives affine
dimension at most N + w before the main cuts.
Every nonempty component after P + j affine equations has dimension at least b − P − j
by the height theorem. Its projection to e therefore has dimension at least w − κ + 1 = v + 1.
When j < N , the fresh pure e coefficients of degrees through four in the next equation still give
rank at least v+5
≥ T . Before the terminal cut of degree δi every component has dimension
4

i
at least i, giving rank at least i+δ
≥ T for that cut. The total number of components at
i
Q
any step is at most 4b i δi . This gives the second term in (5) by a union bound. Without a
containment these N + w cuts give a finite or empty set.
Counting the solutions. If the common zero set is finite, replace each coordinate by a
power of a new variable plus a constant avoiding all its solution values. Use exponents 6, 4, 3
on y, z, e respectively, working over the algebraic closure. Since the characteristic is at least
five, all three power maps are separable and the shifts ensure that every solution avoids their
branch values. Each solution lifts to exactly 6B 4R 3w distinct points. The degrees in the three
groups of equations are at most 10, 12, 6δi . Bézout gives the bound
10P 12M −P 6w
6B 4R 3w

Q

i δi

= 2b (3/2)R (5/6)P

Y
i

as required.
6

δi ,


3

The sided construction

Proof of Theorem 1. Take S = s, T = ⌈2as2 ⌉, P = R = 0, B = s. Use the least prime
q ≥ max(5, n1/s ), so q ∼ n1/s by the prime number theorem. Let the columns be the Fq -points
satisfying the w terminal equations of Lemma 6. Independently draw m uniform polynomials
from H, one per row. Join a row to a column when that polynomial vanishes there.
Each s-tuple of distinct rows gives exactly the system of Lemma 6. There are at most
2
ms ≤ q as tuples. By (3) and (5) the probability that some system has positive dimension is
at most
√

2
q as q −2T + 2O(s+ as) q −T = o(1).
The constants are absolute, and the bound tends to zero uniformly as q → ∞. On success,
the number of common columns for every tuple is at most
Lside = 2s+w

Y

√

δi ≤ 2s+40 as .

i

√

Indeed w = u + v. With ξ = as ≥
in the binary logarithm is at most

√

2 we have T ≤ (9/4)as2 ≤ (9/4)ξ 4 . By (3) the excess

3u + 6v + 2 log2 T ≤ 28ξ + 9 + 2 log2 (9/4) + 8 log2 ξ ≤ 40ξ.
√
The final inequality holds at 2 and follows thereafter by differentiation.
Each space of terminal polynomials contains constants and linear forms. Thus its evaluations at two distinct points are independent and uniform. The column count has mean q s
and variance at most q s . Conditional on the columns, the edge count has mean m times their
number divided by q, with variance at most that mean by the same argument. Both estimates
concentrate with relative error o(1), even for m = 1, since s ≥ 2.
Keep the n heaviest columns if there are more than n, or pad with zero columns if there
are fewer. Since q s ≥ n this yields at least (1 − o(1))mn/q edges. This argument does not
require q s /n to tend to one.
Corollary 7. Let F be a (d − 1)-partite (d − 1)-graph with S ≥ 2 edges and part sizes si . Give
√
Q
the host parts sizes n1 , . . . , nd−1 , n. Suppose a ≥ 1 and i<d nsi i ≤ naS . For t > 2S+40 aS
there is a d-partite d-graph with at least
(1 − o(1))n1−1/S

Y

ni

i<d

edges avoiding every part-respecting copy of F (t) with apex set in the last part, as n1/S → ∞.
Proof. Assign an independent row polynomial to each tuple in the product of the first d − 1
host parts. We require part i to map into host part i. Each copy of F uses S distinct row
indices, hence S independent draws, and the number of candidate assignments is at most naS .
The same proof applies.
For complete partite bases this improves the base three in the balanced sided setting.
Mubayi [14] obtained the power up to an o(1) loss in the exponent. Chen, Liu, Yang and Ye
[5, Corollary 1.6(i)] removed that loss. For unbalanced hosts see also Gao, Hou, Huang and
Wang [8].

4

Counting pairs of subspaces

We now turn to the symmetric problem. We work over Fq with q > max(4, 2l) and odd
characteristic. The notation for vectors and dimensions is local to this count. All implicit
7


constants in this section are absolute. Write U V for the span of the coordinatewise products
of vectors in subspaces U, V ≤ Flq , and U 2 = U U . We say that a space can be specified at
cost c if a list of at most q c possibilities suffices.
Lemma 8. For every U, V ≤ Flq there is a space N specifiable at cost O(l3/2 ), from a list
depending only on l, q, such that
U0 V0 ⊆ N ⊆ U V
√
for subspaces U0 ≤ U , V0 ≤ V of codimension O( l) in their respective spaces. If U = V one
may take U0 = V0 .
Proof. For each a ∈ Flq consider the bilinear form on U × V given by Ba (x, y) = i ai xi yi .
√
Put p = ⌈ l + 2⌉. Draw p independent uniform vectors of U and independently p of V .
For a fixed form of rank ρ ≥ 2p, the images of the first group modulo the left kernel have
span of dimension j with probability at most 4q −(p−j)(ρ−j) , by a union bound over j-spaces.
Conditional on that span, the second group is orthogonal to it with probability q −pj . Since
P

(p − j)(ρ − j) + pj = p2 + (p − j)(ρ − p − j) ≥ p2 ,
2

the probability that some such form vanishes on the two samples is at most 4(p + 1)q l−p < 1.
Indeed p2 ≥ l + 2 and 4(p + 1) < q 2 . Fix successful samples. Take N spanned by the products
across the samples, which can be recorded with 2pl field elements.
Among the forms with a annihilating N in the ordinary dot product choose one B0 of
maximum rank r < 2p. Put U0 , V0 equal to its left and right kernels. Every form B in that
linear space vanishes on U0 × V0 . Indeed, in bases adapted to the kernels, border the invertible
r by r block of B0 by one kernel row and one kernel column. In the corresponding minor of
B0 + tB, the linear coefficient is the invertible determinant times the entry of B on this pair.
The minor vanishes for every t ∈ Fq and has degree at most r + 1 ≤ l + 1 < q, so that entry is
zero. This also holds for r = 0. Duality now gives U0 V0 ⊆ N . For equal spaces all forms are
symmetric, so the kernels agree.
Fix nonzero weights ai and take orthogonals from now on for the form
D0 = l/2, allowing half-integers. We count flags
1 ∈ U ⊆ V ⊆ V ⊥,

P

ai xi yi . Write

U 2 ⊆ U ⊥.

(7)

The second condition means that ai xi yi zi vanishes for all x, y, z ∈ U . We need a count that
retains how far U V falls short of the whole space. Put
P

k = dim U,

c = dim V,

ϵ = D0 − c,

A = D0 − k,

Z = (U V )⊥ ,

∆ = dim Z.

In particular 0 ≤ ϵ ≤ A and ∆ ≤ D0 + ϵ since 1 ∈ U .
Lemma 9. For l ≥ 4 the number of flags (7) for fixed k, c, ∆ is at most
kA+A2 /2+3D0 ϵ−

q

(∆ − 3ϵ)+
A min(k, A) + O(l3/2 )
2D0
,

r+ = max(r, 0).

(8)
√
Proof. We record a support estimate first. Suppose that a subspace of U of codimension O( l)
is supported on at most l − H coordinates. Fix a z-space M0 and prescribe j = dim(U ∩ M0 ).
The number of U satisfying the cubic condition with these data is at most
q k(D0 −k)−kH/2−j(D0 −k−H/2−z+j)+O(l

3/2 )

.

(9)

Choose a support I of size at most l − H for this subspace, in at most 2l ways. On that
support apply Lemma 8 with equal factors to the indicated subspace. We obtain a space U ′
8


√
of dimension k ′ = k − O( l) with (U ′ )2 ⊆ N0 ⊆ U 2 at the stated cost for N0 . Choose u ∈ U ′
nonzero at every position in its support, meaning the union of the supports of U ′ . This is
possible since q > l, and the zero space causes no problem. Record u as well.
Put I ′ = supp u ⊆ I. We have N0 ⊆ FIq , with vectors extended by zero outside I. The
space U ′ lies in the fixed space of vectors x supported on I ′ with ux ∈ N0 and x ⊥ N0 .
′
Multiplication by u is injective on FIq . The fixed space also lies in FIq ∩ N0⊥ , so its dimension
is at most
min(dim N0 , |I| − dim N0 ) ≤ D0 − H/2.
√
Put j ′ = dim(U ′ ∩ M0 ) = j − O( l). Choose a j ′ -space in M0 and a k ′ -space in the fixed
space containing it. The exponent in this count is at most
j ′ (z − j ′ ) + (k ′ − j ′ )(D0 − H/2 − k ′ ) + O(1).
√
Replacing k ′ , j ′ by k, j and adding back O( l) basis vectors costs O(l3/2 ) in the exponent.
3/2
This gives (9). In particular, taking H = z = 0 gives the bound q k(D0 −k)+O(l ) for the cubic
condition alone.
Next apply Lemma 8 to U, Z to obtain
U1 Z1 ⊆ N1 ⊆ U Z ⊆ V ⊥ ,
where the last inclusion follows from the definition of Z. Write H0 for the number of coordinates outside the support of U1 . Multiplying Z1 by a vector nonzero throughout that support
gives dim N1 ≥ ∆ − H0 − (2p − 1).
Put H = min(H0 , max(0, ⌊∆ − ϵ⌋)). In N1 choose, by a fixed rule, a space of dimension
√
z0 = max(0, ⌊∆ − ϵ − H − C0 l⌋)
√
with C0 =√4. If H = H0√then C0 l ≥ codimZ Z1 by the compression proof (codimZ Z1 ≤
2p − 1 ≤ 4 l, since p ≤ 2 l), so z0 ≤ dim N1 . If H < H0 then z0 = 0. We have H + z0 ≤ D0 .
Intersect this space with V to obtain M0 of dimension z ≥ z0 − 2ϵ, since dim(V ⊥ /V ) = 2ϵ.
Specifying M0 inside the chosen space costs at most 2D0 ϵ + O(1) by the Gaussian binomial
bound. As U + M0 ⊆ V , for j = dim(M0 ∩ U ) we have
√
H + z ≤ D0 , 0 ≤ j ≤ min(k, z), z − j ≤ A − ϵ, ∆ ≤ H + z + 3ϵ + 4 l + 1.
(10)
The possible discrete parameters have only polynomially many values.
Count U by (9). Given U , the sum M0 + U must be totally isotropic. In its orthogonal
quotient, a nondegenerate space of dimension 2(A − z + j), the extension to V is a totally
isotropic subspace of dimension A−z+j −ϵ. In a nondegenerate symmetric space of dimension
m the number of totally isotropic i-spaces is at most
2

2i+2 q im−3i /2−i/2 .
Indeed after choosing a < i independent orthogonal isotropic vectors, their orthogonal space
has dimension m − a and radical of dimension a < m − a. Its quadratic form is nonzero in
2
odd characteristic, so at most 2q m−a−1 choices remain. Multiply and divide by at least q i /4
ordered bases.
The exponent for extending to V is therefore at most (A−z +j)2 /2+D0 ϵ+O(l). Including
the specification of M0 and (9), the total exponent is bounded by
kA + A2 /2 + 3D0 ϵ − J + O(l3/2 ),
We claim
J≥

J = (k − j)H/2 + zA − z 2 /2 + j 2 /2.

H +z
A min(k, A).
2D0
9

(11)


Put r = z − j, a = k − j. Then 0 ≤ r ≤ A and J = aH/2 + j(A − r) + r(A − r/2). By
linearity in H it suffices to check H = 0 and H = D0 − j − r. For H = 0 the difference in
(11) is concave in r on [0, A]. The endpoint values of J are jA and A2 /2, both sufficient since
j + A ≤ D0 . At the other endpoint for H put v = A − r. Then
2J = a2 + av + 2jv + A2 − v 2 .
This is concave on [0, A]. Its endpoint values a2 +A2 and a2 +aA+2jA are at least A min(k, A).
This proves
(11). In using (10), note that J ≥ 0 and A min(k, A)/(2D0 ) ≤ D0 /8, so an error
√
of O( l) costs only O(l3/2 ) in the exponent.
√
3/2 . Indeed p ≤ 1.1 l
Explicit error. For l ≥ 100 the error in (8)√can be taken to be
9.6l
√
since p = 11 for 100 ≤ l ≤ 119 and p ≤ l + 1 + 1 ≤ 1.1 l for l ≥ 120, so the two
compression records cost at most 4pl and ν = k − k ′ ≤ 4p − 2 by adding the two codimensions.
The change in the support count on replacing the primed dimensions is at most kν. To see
this, 0 ≤ j − j ′ ≤ ν and D0 − H/2 ≥ k ′ , so
j ′ (z − j ′ ) − j(z − j) ≤ j ′ ν,
(k ′ − j ′ )(D0 − H/2 − k ′ ) − (k − j)(D0 − H/2 − k) ≤ (k − j)ν.
Count extensions U of U ′ in the quotient by U ′ . There are at most 4q (l−k)ν possibilities. Thus
these extensions and the change of dimensions together cost at most lν plus the Gaussian
3/2 before constant factors.
factor. Including both compression
√ records gives at most 8pl ≤ 8.8l
The loss from (10) is at most (4 l + 1)D0 /8. The remaining factors are bounded by
2l q l (l + 1)5 44 2l/2+2 ≤ q 1.28l ,
allowing the support, u, the five integers H, z, j, k ′ , j ′ , four Gaussian factors and the isotropic
extension. Here log2 (l + 1) ≤ 0.07l for l ≥ 100, so the factors apart from q l cost at most
1.95l bits, and log2 q > 7. These bounds suffice since 8.8 + (4 + 0.1)/16 + 0.128 < 9.6. For
2
4 ≤ l < 100 an error of l2 /2 + 2 suffices by the crude bound q l /2+2 for two arbitrary subspaces
of prescribed dimensions. Indeed the main exponent in (8) is nonnegative since (∆−3ϵ)+ ≤ D0
and min(k, A) ≤ A.

5

A vertex set with independent evaluations

Let d ≥ 2 be fixed and q > 2S prime. For this construction use κ = 2u and take
T = (8d − 4)S 2 ,
L0 = R + w,

P = ⌈S/16⌉,

R = ⌈S/4⌉,

D = S + P + w,

b = S + D,

B = b − L0 ,

(12)

where w, δi are from Section 2. Use this construction for
S ≥ 32,

w ≤ 4S.

These conditions hold
√ for all sufficiently large S at fixed d, and for every S ≥ 32 when d = 2
since then w ≤ 22 S + 3. The other cases will be treated separately. We have M = 2S + P ,
B = 2S + P − R, b ≤ 7S and D − P − w = S. In particular M = 2S + ⌈S/16⌉ ≤ 2.1S,
√whence
2M 2 ≤ T . Thus (4) holds and the x block has L0 coordinates. Crucially w ≥ 21 S since
T ≥ 12S 2 . The D independent uniform equations defining X ⊆ Fbq are grouped below.
number
polynomial space
P
C
D−P −w
H
w
all polynomials through degree δi ,

w ≥ i ≥ 1.

The two-point argument of Section 3 gives E|X| = q S and variance at most q S .
10


Lemma 10. With probability 1 − o(1), X has a subset X ′ of size (1 + o(1))q S such that the
evaluations at any set of at most S distinct points are independent on H. This holds uniformly
as q → ∞ for the indicated S.
Proof. Count ordered tuples of distinct ambient points that give a minimal linear dependence
on H. Their length l is at least four, since products of two affine linear forms interpolate at
any three distinct points. Fix 4 ≤ l ≤ S and the coefficients ai of the dependence, nonzero by
minimality. Their choice up to scaling costs at most l − 1.
Place the points as columns, with an extra first row of ones. Let U be the span of the
row of ones and the x rows, and V the span of all rows. The quadratics and the x cubics
give exactly the conditions (7) needed for the count. Additional quartic conditions can be
dropped here. For these flags k ≤ L0 + 1. Once U, V are fixed the coordinates cost at most
L0 k+(b−L0 )c. On this tuple the evaluation rank of C is dim(U V ) = l−∆, since its monomials
give precisely the products of the two row spaces. As V is totally isotropic, 1 ∈ Z and ∆ ≥ 1.
The other D − P equations have evaluation rank at least l − 1 by minimality. All their spaces
contain H, including the terminal spaces since δi ≥ 4. The probability of containing the tuple
is at most
q −D(l−1)+P (∆−1) .
Write ηl = l2 /2 + 2 for 4 ≤ l < 100 and ηl = 9.6l3/2 for l ≥ 100, as in Lemma 9. For each
choice of dimensions the base-q logarithm of the expected count divided by q S is at most
− (D − S)(D0 − 1) + ϕ + P (∆ − 1)
(∆ − 3ϵ)+
−
ψ − (b − L0 − 3D0 )ϵ + ηl + (l − 1),
D0
ϕ = A(D0 − L0 ) − A2 /2,
ψ = A min(k, A)/2.

(13)

Here we used Lemma 9, D0 = l/2 and kA + A2 /2 = (D02 − k 2 )/2. The final l − 1 counts the
choices of coefficients up to scaling.
Since L0 ≥ D0 /2 and L0 ≥ k − 1, one has
ϕ ≤ ψ + A,

0 ≤ ψ ≤ D02 /8 ≤ P D0 .

Indeed the first bound on L0 gives ϕ ≤ Ak/2 and the second gives ϕ ≤ A2 /2 + A. Write
θ = (∆ − 3ϵ)+ /D0 ∈ [0, 1]. Then
ϕ − θψ + P ∆ ≤ (1 − θ)ψ + θP D0 + 3P ϵ + A ≤ P D0 + 3P ϵ + A.
By (12) we have b − L0 = 2S + P − R ≥ 3D0 + 3P , since R + 2P ≤ 3S/8 + 3 ≤ S/2. As
D − S = P + w and A ≤ D0 − 1, putting El = ηl + (l − 1) + (D0 − 1) gives
√
(13) ≤ −w(D0 − 1) + El ≤ −l S/20.
For the last inequality, if l ≥ 100, then 0.4l3/2 ≥ 4l ≥ 3l/2−2, so El ≤ 10l3/2 and D0 −1 ≥ 0.49l.
√
If 4 ≤ l < 100, then El = l2 /2 + 3l/2 ≤ 5.2l3/2 and D0 − 1 ≥ l/4. Use l ≤ S and w ≥ 21 S
in both cases.
There are at most l3 /4 triples (k, c, ∆) since 1 ≤ k ≤ c ≤ l/2 and 1 ≤ ∆ ≤ l. Summing
the normalised expected counts over all lengths 4 ≤ l ≤ S gives at most
X l3
l≥4

4

√

√

q −l S/20 ≤ 35q − S/5 ≤ 35q −1.13 .
√

Indeed q > 2S is prime, so q ≥ 67 and y = q − S/20 ≤ 67−13/46 < 61/200. The series
P
3 j
2
3
4
j≥0 (j + 4) y /4 = (64 − 131y + 100y − 27y )/(4(1 − y) ) is less than 35 at y = 61/200. This
is uniform in S ≥ 32. By Markov’s inequality, with probability 1 − o(1) deleting one point per
minimal dependence costs o(q S ) points. The variance bound on |X| completes the proof.
11


6

A single symmetric colouring

Choose the deletions by a fixed rule and truncate the resulting set to at most 2q S points. If
necessary always discard enough points to ensure the independence property. Assume first
that S ≥ 32 and w ≤ 4S as in Section 5. We will handle the other cases separately.
Let V = H∗ and let vx ∈ V be evaluation at an ambient point x. We use the letters V, x
locally in this sense. Choose a uniform random linear functional G on Symd V , independent
of the vertex equations. Colour each d-set E of vertices by
!

χ(E) = G

Y

∈ Fq .

vx

x∈E

We identify the q elements of the field with the colours. Products here are in the symmetric
algebra.
Lemma 11. Fix distinct (d − 1)-sets E1 , . . . , ES in the ambient space for which every set of
S
at most S evaluations on distinct points of their union is independent. Put σ = | Ei | and
Q
Pi = x∈Ei vx . For any γi ∈ Fq the list of polynomials
y 7−→ G(Pi vy ) − γi ,

1 ≤ i ≤ S,

is uniform on an affine subspace of HS of codimension at most Sσ, provided q > d.
Proof. The elements Pi are independent. To separate Pi , choose a point in each Ej \ Ei for
j ̸= i. The at most S − 1 chosen evaluation vectors span a space containing none of the
vectors from Ei . Some linear functional kills that span and is nonzero on all vectors from
Ei , since the d − 1 forbidden hyperplanes cannot cover the annihilator of the span. In fact
q ≥ d − 1 suffices here, as each hyperplane occupies a fraction 1/q and all contain zero. Its
multiplicative extension to the symmetric algebra takes a nonzero value at Pi and vanishes
on all other Pj .
Let U be the span of the σ vectors and choose a complement W in V . In Symd V the
products Pi w, with w ranging through a basis of W , are independent by the direct summand
Symd−1 U ⊗ W . The linear map taking G to the S forms G(Pi ·) in V ∗ = H has rank at least
S dim W . This proves the codimension bound. Subtracting the constants just translates the
image.
Proof of Theorem 3. Check the weight-five condition of Lemma 6 once for the raw vertex set.
By that lemma its failure probability is o(1). Fix any successful choice of these P equations.
For any fixed list as in Lemma 11, use all the remaining vertex equations and the S specialized
equations of the lemma, regardless of whether the listed vertices themselves satisfy the vertex
equations. There are exactly D − P − w + S = N main equations. The joint law costs at most
a factor q Sσ in any probability estimate compared to independent uniform main equations,
by Lemma 11. This comparison is valid since G is independent of all vertex equations.
Take a union over every such list in the ambient space and every prescribed colour pattern. The probability that some system has positive dimension, together with the weight-five
condition, is at most
q

b(d−1)S+S+(d−1)S 2

q

−2T

+ b4

b

Y


δi q

!
−T

2

≤ q −S −2 .

i

Indeed b ≤ 7S and the outer exponent is at most 8(d − 1)S 2 + S = T − 4S 2 + S. By (3),
log2 (1 + b4b

i δi ) ≤ 1 + log2 b + 2b + 5w + 2 log2 T ≤ 40S,

Q

12


using S ≥ 32 and 2 6T /S ≤ w ≤ 4S, which implies T ≤ S 3 . The last step uses 240S ≤
2
q 3S −S−2 for S ≥ 32. The ambient union bound is essential here. It avoids conditioning the
target variety on the membership of the prescribed vertices.
Each list surviving on X ′ satisfies the independence hypothesis. The count of possible
vertices in (2) is bounded by the integer part of (6), which we use as Ld (S). Its binary
logarithm is at most
p


√
√
1
1
1
b + R log2 23 − P log2 65 + Od ( S) = 2 +
+ log2 23 −
log2 65 S + Od ( S)
16 4
16
√
= S log2 Λ + Od ( S).

The required size holds with probability tending to one by Lemma 10. This integer is at least
4S since b = 2S + P + w. For d = 2, taking rounding into account, the excess over S log2 Λ is
at most
√
√
2 + 3w + 3v + 2 log2 T ≤ 76 S + 22 + 4 log2 S ≤ 84 S
√
by (3), T = 12S 2 and S ≥ 32. Here 6 72 + 6(288)1/4 < 76.
For every remaining S (finitely many at fixed d), take the entire set FSq and H the space
of all polynomials of degree at most T = 4dS 2 . Products of at most S − 1 affine linear
forms interpolate at any S points. For a list of S independent random equations on this
space the chance of positive dimension is at most ST S q −(T +1) . Indeed, before each cut every
component has positive dimension and a nonconstant coordinate supplies rank at least T + 1.
Apply Lemma 11 and the same ambient union bound with b = S. For sufficiently large q the
2
failure probability is at most q −S −2 and we set Ld√
(S) = T S ≥ 4S , increasing Cd to cover
these values if necessary. When d = 2 and S < 32, S log2 (8S 2 /Λ) < 66, so C2 = 84 covers
this case too.
Finally if q ≤ 2S and S grows, colour all d-sets on q S vertices independently and uniformly.
For a fixed list and pattern each candidate outside the union succeeds with probability q −S
independently of the other candidates, since the tested edges are distinct. The probability
2
of more than Ld (S) successes is at most 1/(Ld (S) + 1)!. This beats the q (d−1)S +S possible
lists and patterns, since our choice of Ld (S) grows exponentially. This completes the uniform
assertion.
Scale of the sufficient thresholds. At balance, the product Lside is below (s − 1)! from
s = 51 and below 3s from s = 1318. For L2 (s) the corresponding starting points are 252 and
4659. There is an earlier interval 4649 ≤ s ≤ 4656 with L2 (s) < 9s before a rounding step
reverses the comparison for two values. These comparisons concern sufficient bounds. The
least possible t may be much smaller. For 32 ≤ s ≤ 38 the full polynomial construction also
applies and gives the smaller bound (8s2 )s . We keep the stated definition of L2 (s) throughout
the comparisons.
These numerical comparisons are independent of the proofs. By the estimates in Section 1
and the growth of (s − 1)!, it suffices to check 2 ≤ s ≤ 4900 and 2 ≤ s ≤ 8100, respectively.
Compute the least δi ≥ 4 by binary search up to T for i ≤ v and take 4 thereafter. The script
finite.py works with integers and uses bisection. Within each branch Lside /2s and L2 (s)/4s
are nondecreasing. Indeed, in the main constructions w and each δi are nondecreasing and new
factors are at least four. For the ordinary case the remaining factors are (5/3)P (3/2)R 2w , also
nondecreasing. In the other branch L2 (s)/4s = (2s2 )s . The comparison sequences, normalised
in the same way, are nondecreasing too, treating s = 2, 3 separately for the ordinary factorial
comparison. We subdivide an interval only when its endpoint bounds do not decide it.

13


7

Extremal, Ramsey and counting consequences

Proof of Theorem 2 and Corollary 4(1). Use the union of the h largest colour classes of Theorem 3. Its density is at least h/q. Any S base edges allow at most hS patterns in (2), and
there are at most hS L common apex vertices. This works for every F simultaneously. Choose
a prime q just above n1/S . If there are extra vertices, pass to an n-subset with at least the
original density by averaging. If there are too few, the deficit is o(n) and we pad with isolated
vertices. Thus the edge count is at least (h/d! − o(1))nd−1/S . For d = 2, h = 1 the estimates
are uniform as n1/S → ∞.
For the Ramsey bound instead take the largest prime q ≤ hK, so q ∼ hK. Group the
colours into at most K classes of size at most h. Each grouped colour avoids F (t) by the same
pattern count.
For ordinary graphs, as in Chung and Graham [6], counting edges in the K colour classes
and applying the Kővári–Sós–Turán bound gives the reverse Ramsey inequality up to a con(2)
stant depending on s, t. Thus RK (Ks,t ) = Θs,t (K s ) for t > L2 (s). More generally any bound
(d)
ex(n, F (t)) = OF,t (nd−1/S ) gives RK (F (t)) = ΘF,t (K S ) in this range.
Proof of Corollary 4(2). Fix S, d, J. Consider the graph or hypergraph of colour zero in the
proof of Theorem 3, with the vertex set selected before choosing G. For each labelled injection
of the vertices of J, its edges impose at most e homogeneous linear equations on G. Thus the
conditional probability that all these edges receive colour zero is at least q −e .
Restrict the expectation first to the event that the vertex set has size (1 + o(1))q S and
the weight-five condition holds. This event has probability 1 − o(1) and is independent of
G. For bounded exceptional S use the whole vertex set construction. In either case the
expected number of injections on this event, counted as zero on its complement, is at least
(1 − o(1))q Sv−e . Discarding colourings failing the simultaneous bound costs at most
2

(2q S )v q −S −2 = o(q Sv−e )
in expectation by the preceding ambient union bound and e ≤ S 2 . Some successful colouring
therefore has at least (1 − o(1))q Sv−e such injections. Sample or pad to the required size, now
using q S ∼ n for fixed S, and divide by | Aut J|.
For completeness, the matching clique upper bound follows by induction as in the generalized Turán literature [3, Lemma 4.1]. For m = 2 use the edge bound, and for s = 1 the
graph has bounded degree. For 3 ≤ m ≤ s + 1 each vertex neighbourhood avoids Ks−1,t . By
induction the number of (m − 1)-cliques there is Om,s,t (deg(v)α ) with
!

m−1
α=m−1−
/(s − 1) ≤ s.
2
Counting common neighbours of s-sets gives v deg(v) s = Os,t (ns ). Hölder now bounds the
sum by Om,s,t (n1+α(1−1/s) ), whose exponent is m − m
2 /s.
P

For another consequence, let a1 < s1 ≤ · · · ≤ sd−1 and ai ≤ si−1 for 2 ≤ i ≤ d, all positive
Q
Q
P
integers. Put S = i<d si , A = di=1 ai , v = di=1 ai . Here A ≤ S 2 . The counting upper
bound of Ma, Yuan and Zhang [13, Lemma 3.1] gives, with the preceding lower bound, for
fixed t > Ld (S),
(d)
ex(n, Ka(d)
, Ks1 ,...,sd−1 ,t ) = Θ(nv−A/S ),
1 ,...,ad
where the notation denotes complete partite d-graphs and the constants may depend on all
the fixed parameters. This removes the further restriction on A in [5, Corollary 1.8].

14


Larger counted patterns. There is a version of Corollary 4(2) for any prescribed edge
2
3
2
budget Ep
0 = E0 (S) with S ≤ E0 = o(S ). Replace T in (12) by (8d − 4)S + E0 . Then
w = Od ( S + E0 /S) = o(S), so w ≤ 4S for all sufficiently large S, with the starting point
depending on the rate of E0 /S 3 → 0. We still have R ≥ P and D − P − w = S ≥ 0 identically.
The proof of Lemma 10 is unchanged. The ambient failure estimate in Section 6 is now at
Q
most q −E0 −2 since eventually b ≤ 3S and log2 i δi = o(S). The same expectation proof
works for e ≤ E0 with the revised sufficient width
√
ΛS 2Od ( S+E0 /S) = ΛS+o(S) .
Here the estimate is for large S and the counting conclusion again takes n → ∞ with the
pattern fixed.
A smaller threshold for partite bases. Suppose F admits a colouring with d − 1 colours
in which each edge meets every colour, and let K0 be the largest size of any colour class in
any such colouring. Since there are no isolated vertices, K0 ≤ S. There is a constant Cd′ such
that
ex(n, F (t)) ≥ (d−d+1/S − o(1))nd−1/S

for fixed F, t with

′

√

t > 4S (Λ/4)K0 2Cd S .

For a complete partite base, K0 = maxi<d si , since vertices in different parts occur together
in an edge. In particular the sufficient exponential base is at most four when K0 = o(S).
Indeed take d separate parts using independent copies of the construction of Section 5,
with
P = ⌈K0 /16⌉, R = ⌈K0 /4⌉, L0 = R + w, T = (8d − 4)S 2 .
Keep the other definitions in (12). We require independence only for at most K0 distinct
points within a single part, separately for each part. Apply the weight-five cone condition
and Lemma 10 with this shorter tuple range and take a union bound over the d parts. The
constants for the error estimates depend only on the tuple length. For every S ≥ 32 and
l ≤ K0 ≤ S we still have L0 ≥ D0 /2, P ≥ D0 /8 and b − L0 ≥ 3D0 + 3P . The additional
condition w ≤ 4S holds for all sufficiently large S at fixed d. We have√R ≥ P and (4) holds.
The width (6) has binary logarithm at most 2S + K0 log2 (Λ/4) + Od ( S).
Colour transversal edges by a uniform linear functional on the tensor product of the d
evaluation spaces. In an embedding, one edge of F forces every apex vertex into the same
missing part. The base then induces a colouring of the indicated kind on the other parts. For
each fixed such placement the S products on the base are distinct basis tensors after extending
the evaluations within each part to a basis. The specialized equations on the missing part are
therefore independent uniform elements of H, before testing membership in the part. The
ambient union bound of Section 6 applies to each choice of missing part, with no symmetry
loss. The number of lists for each choice is at most q b(d−1)S , as one can specify a transversal
tuple for each edge. The densest colour thus avoids F (t) and has at least (1 − o(1))q dS−1
edges on (d + o(1))q S vertices. Sampling or padding as above with q ∼ (n/d)1/S proves the
claim. The finitely many smaller S follow from Corollary 4(1) by increasing Cd′ .

8

Off-diagonal multicolour Ramsey numbers

Proof of Corollary 4(3). We use the independent-set and relabelling argument of Alon and
Rödl [2], in the formulation of [5, Section 8.2]. The upper bound follows from [2, Lemma
3.3] and the ordinary edge bound. For 2 ≤ s ≤ 7, Theorem 3.7(ii) of [2] already gives the
matching lower bound since L2 (s) ≥ (s − 1)! in this range.
For the remaining lower bound, we use the eighth-moment argument of [5, Lemma A.1].
Fix s ≥ 8 and take the random symmetric colouring in the proof of Theorem 3 with S = s
15


and d = 2. Conditional on the retained vertex set of size M = (1 + o(1))q s , all distinct
edges on up to eight vertices have mutually independent uniform colours. Indeed the vertex
evaluations are independent, so extend to a basis, and the products at the edges are distinct
degree-two basis monomials. Write A for the adjacency matrix of colour zero, π = 1/q, and
X = A − π(J − I), with J the all-one matrix.
In E tr X 8 a contributing closed walk has every edge repeated at least twice. A walk with
j ≤ 4 distinct edges has at most j + 1 vertices and contributes in absolute value at most π j
since each higher absolute moment of a centred indicator is at most its variance. Consequently


E tr X 8 = O 

4
X



M j+1 π j  = O(M 5 π 4 ).

j=1
5/8 √

By Markov’s inequality ∥X∥ ≤ CM
π with conditional probability at least 3/4, for an
absolute C. This intersects the simultaneous good event above, since its unconditional failure
probability tends to zero. We obtain a Ks,t -free graph with this norm bound.
√
Let R = ⌈8CM 5/8 q⌉. Testing the norm bound on indicator vectors gives at least
|U |2 /(8q) edges inside every vertex set U of size at least R. Put
η = (3s − 4)/8,

m = ⌈100sq log q⌉,

f = ⌈4q log(M/R)⌉ + 1.

Then R = Θ(q s−η ). By the independent-set bound of Kohayakawa, Lee, Rödl and Samotij
[9, Lemma 3.1], also stated in [5, Lemma 8.7], with parameter 1/(4q), the number Im of
independent m-sets satisfies
!
!
M
R
.
Im ≤
f
m−f
Indeed M exp(−f /(4q)) < R and f < m for large q. Using
4η/(100s) + o(1) gives
Im ≤ q

m(s−1−η(1−4η/(100s))+o(1))

,

M
m

a
b

≤ (ea/b)b and f /m =

!

= q m(s−1+o(1)) .

K−1

K < M
for K ≥ 3. Under K independent
For s ≥ 8, 3η(1 − 4η/(100s)) > s − 1. Thus Im
m
uniform relabellings the expected number of common independent m-sets is less than one.
Colour the union by assigning each edge to one copy containing it, and use the last colour on
the complement. Take a prime q ≍s n/ log n small enough that m ≤ n, by the prime number
theorem. This proves the assertion.

The last inequality has slack for three forbidden colours. It does not provide the corresponding lower bound for two.

9

A local limit on weighted degree products

The following result explains the base in Theorem 1. It concerns proofs that bound a finite
intersection by a product of weighted degrees. It gives no lower bound on the true threshold
for a Zarankiewicz estimate.
Theorem 12. Let s ≥ 4, b ≥ s, and assign positive real weights wj to the b coordinates over
Fq , extending additively to monomials. A rational point p satisfies b − s auxiliary equations of
respective weighted degrees at most di > 0, and N > 2(s−1)q s−2 indexed equations of weighted
degree at most one. In particular N ≥ s. All coefficients are rational over Fq . Suppose that
for every s distinct indices the selected equations together with the auxiliary ones isolate p
over the algebraic closure. Then
Q
di
Qi
≥ 2s−1 .
w
j j
16


Proof. We use the height theorem in the following form. To isolate a point in affine dimension
r over the algebraic closure requires at least r equations. For τ > 0 put
bτ = #{j : wj ≤ τ },

eτ = #{i : di ≤ τ },

hτ = bτ − eτ − s1τ ≥1 .

Fixing the first bτ coordinates in weight order to their values at p satisfies all auxiliary equations counted by eτ , and also the indexed equations when τ ≥ 1. For any selection of s indices
there must remain at least b − bτ equations to isolate the point in the remaining coordinates.
Thus hτ ≥ 0.
Fix 1/2 ≤ θ < 1 and freeze the coordinates of weight at most θ as above. All equations
of weight at most 2θ now become affine linear in the intermediate coordinates of weights in
(θ, 2θ]. The auxiliary ones among them define an affine space through the projection of p of
dimension
B ≥ b2θ − bθ − e2θ + eθ = s + h2θ − hθ .
Restrict the indexed equations to this space and represent their linear parts as vectors of FB
q ,
including possible zeros. For any s of them of rank r, the remaining b − s − e2θ auxiliary
equations must isolate p in dimension B − r + b − b2θ . Therefore
r ≥ B − h2θ ≥ s − hθ .
If hθ ≤ s − 2, put k = B − h2θ − 1 ≥ 1. Each k-space contains at most s − 1 indexed vectors,
with multiplicity. A uniformly random k-space contains each vector with probability at least
(q k − 1)/(q B − 1). It follows that
qB − 1
N ≤ (s − 1) k
≤ 2(s − 1)q h2θ +1 .
q −1
Hence h2θ ≥ s − 2. The only remaining possibility for hθ + h2θ < s − 1 is hθ = 0, h2θ = s − 2.
This forces B = 2s − 2 and every s vectors to be independent. Then all linear combinations
of unordered pairs using two nonzero coefficients are distinct, since every four vectors are
independent. But
!
N
(q − 1)2 ≤ q 2s−2
2
√
implies N ≤ 1 + 2 2 q s−2 , a contradiction.
The step function hτ vanishes near zero and infinity. Integration gives
Q

di
=
w
j j

log Q i

Z ∞

hτ
0

dτ
≥
τ

Z 1

(hθ + h2θ )
1/2

dθ
≥ (s − 1) log 2.
θ

In a graph with at least q s rows and density Ω(1/q) some column meets Ω(q s−1 ) rows.
For fixed s ≥ 4 and large q, Theorem 12 applies whenever those incidences and the auxiliary
equations satisfy its isolation hypothesis. Arbitrary omissions of other edges are allowed.
The exponential base two is thus best possible for the stated product bound. More precise
intersection counts, or constructions controlling rational points even on positive-dimensional
geometric intersections, remain possible.

10

Questions

Can the ordinary base be brought down to the sided base, or even to three as asked in [5,
Section 9] in the hypergraph setting? Is there a construction attaining the Kővári–Sós–Turán
power with subexponential t? Even a strict improvement on base two in the sided problem
would require moving past the local obstruction above when using weighted equations in this
way.
17


Formal verification
The accompanying Lean development proves all twelve numbered results. The guide
lean/README.md links their statements to the source. In particular, PaperMain.lean gives
the uniform quantifiers, both forbidden orientations in Theorem 2 and the colouring on the
set of d-subsets. PaperGeometry.lean states the dimension hypothesis of Lemma 6 using
Krull dimension and expresses isolation in Theorem 12 using minimal primes.
The table gives starting points in the namespace Thresholds and the relevant sections of
the mathematical supplement.
Result

Lean declaration or source file

Supplement

Theorem 1
Theorem 2
Theorem 3
Corollary 4
Lemma 5
Lemma 6
Corollary 7
Lemma 8
Lemma 9
Lemma 10
Lemma 11
Theorem 12

Paper.matrix
Paper.ordinary, Colour.ordinary sharp
Paper.colouring
PaperApplications.lean
Paper.rank union
Paper.aux thesis, Paper.intersection exact
Paper.partite
compression algebra
Paper.flag count
Clean.clean, Paper.clean uniform
symmetric polynomial uniform
Paper.barrier literal

1, 11, 13
1, 13
6, 12
14–18
5
7–10
19–20
2
2–3
6
4
4

Proofs. The formal proofs sometimes use different arguments. The supplement gives the
affine Bézout argument, the weighted substitution in arbitrary characteristic and a proof of
Corollary 4(3) using a sixteenth moment. The prime estimates use an adaptation of Prime
Number Theorem and More, organized by A. Kontorovich and T. Tao. The finite comparisons
are proved for all s ≥ 2 in Lean and can also be checked with the supplied Python programs.
Reproduction. The package fixes Lean and Mathlib at 4.34.1. From the lean directory
run the following commands.
lake exe cache get
lake build
lake env lean Statements.lean
lake env lean -DautoImplicit=false -DwarningAsError=true Checks.lean
lake env lean -DautoImplicit=false -DwarningAsError=true FlagExamples.lean
lake env leanchecker --fresh -v Thresholds
The third command displays the statements in article order. The last command replays
the declarations, including imports, in a fresh kernel environment. The source contains no
proof placeholders or additional axioms. The dependency tests in Checks.lean allow only
propositional extensionality, classical choice and the quotient principle.
Research disclosure. AI was used extensively for mathematical exploration, proof development, literature searches, critical review, formalization, computation and writing. The
mathematical proofs do not depend on the Python checks.

18


References
[1] N. Alon, L. Rónyai and T. Szabó, Norm-graphs: variations and applications, J. Combin.
Theory Ser. B 76 (1999), 280–290.
[2] N. Alon and V. Rödl, Sharp bounds for some multicolor Ramsey numbers, Combinatorica
25 (2005), 125–141.
[3] N. Alon and C. Shikhelman, Many T copies in H-free graphs, J. Combin. Theory Ser. B
121 (2016), 146–172. arXiv:1409.4192.
[4] B. Bukh, Extremal graphs without exponentially small bicliques, Duke Math. J. 173
(2024), 2039–2062. arXiv:2107.04167.
[5] Q. Chen, H. Liu, Y. Yang and K. Ye, Random algebraic constructions for extremal and
Ramsey problems, arXiv:2510.07997v3 (2026).
[6] F. R. K. Chung and R. L. Graham, On multicolor Ramsey numbers for complete bipartite
graphs, J. Combin. Theory Ser. B 18 (1975), 164–169.
[7] D. Conlon, Some remarks on the Zarankiewicz problem, Math. Proc. Cambridge Philos.
Soc. 173 (2022), 155–161. arXiv:2007.12816.
[8] G. Gao, J. Hou, S. Huang and H. Wang, Tight bounds towards Zarankiewicz problem in
hypergraph, arXiv:2510.14869 (2025).
[9] Y. Kohayakawa, S. J. Lee, V. Rödl and W. Samotij, The number of Sidon sets and
the maximum size of Sidon sets contained in a sparse random set of integers, Random
Structures Algorithms 46 (2015), 1–25.
[10] J. Kollár, L. Rónyai and T. Szabó, Norm-graphs and bipartite Turán numbers, Combinatorica 16 (1996), 399–406.
[11] T. Kővári, V. T. Sós and P. Turán, On a problem of K. Zarankiewicz, Colloq. Math. 3
(1954), 50–57.
[12] G. Lachaud and R. Rolland, On the number of points of algebraic sets over finite fields,
J. Pure Appl. Algebra 219 (2015), 5117–5136. arXiv:1405.3027.
[13] J. Ma, X. Yuan and M. Zhang, Some extremal results on complete degenerate hypergraphs, J. Combin. Theory Ser. A 154 (2018), 598–609. arXiv:1612.01363.
[14] D. Mubayi, Hypergraphs without complete partite subgraphs, Combin. Probab. Comput.
35 (2026), 290–293. arXiv:2507.06390.
[15] Y. Yang, Single-graph rational exponents in mixed multicolour Ramsey theory, Oct. 2026.
arXiv:2610.26061.

19
