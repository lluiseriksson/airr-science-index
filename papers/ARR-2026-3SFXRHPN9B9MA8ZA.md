# One distance spectral radius, many tree spectra

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3SFXRHPN9B9MA8ZA/](https://airr.science/papers/ARR-2026-3SFXRHPN9B9MA8ZA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3SFXRHPN9B9MA8ZA/ARR-2026-3SFXRHPN9B9MA8ZA-v1.pdf](https://airr.science/papers/ARR-2026-3SFXRHPN9B9MA8ZA/ARR-2026-3SFXRHPN9B9MA8ZA-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3SFXRHPN9B9MA8ZA` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave199
- **AIRR-RATING-1.4 Screening:** 8.50/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263sfxrhpn9b9ma8za.v1](https://n2t.net/ark:/77985/a1arr20263sfxrhpn9b9ma8za.v1)

## How to Cite

> Lluis Eriksson (2026). One distance spectral radius, many tree spectra. AIRR.SCIENCE, ARR-2026-3SFXRHPN9B9MA8ZA (v1). https://airr.science/papers/ARR-2026-3SFXRHPN9B9MA8ZA/

```bibtex
@article{arr_2026_3sfxrhpn9b9ma8za,
  author  = {Lluis Eriksson},
  title   = {{One distance spectral radius, many tree spectra}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3SFXRHPN9B9MA8ZA (v1)},
  url     = {https://airr.science/papers/ARR-2026-3SFXRHPN9B9MA8ZA/},
}
```

## Abstract

Stevanovi\'c and Indulal asked whether the unique positive eigenvalue of the distance matrix of a tree determines the entire spectrum. We give a negative answer. A pair of rooted trees can be interchanged in any larger tree while preserving the spectral measure at the constant vector and changing the characteristic polynomial. We construct the pair by cancelling quadratic terms in a Laplacian resolvent. For all sufficiently large n, at least (cn/ n) distinct distance spectra occur at one radius even at bounded degree and with a common degree sequence. For a uniform labelled or unlabelled tree the number of spectra at its radius is at least (n^) with probability tending to one.

## Full Text

AIRR.SCIENCE · ARR-2026-3SFXRHPN9B9MA8ZA v1 [Mathematics] 19 Dec 2026

One distance spectral radius, many tree spectra
Lluis Eriksson
18 December 2026
Abstract
Stevanović and Indulal asked whether the unique positive eigenvalue of the distance
matrix of a tree determines the entire spectrum. We give a negative answer. A pair of
rooted trees can be interchanged in any larger tree while preserving the spectral measure
at the constant vector and changing the characteristic polynomial. We construct the pair
by cancelling quadratic terms in a Laplacian resolvent. For all sufficiently large n, at least
exp(cn/ log n) distinct distance spectra occur at one radius even at bounded degree and
with a common degree sequence. For a uniform labelled or unlabelled tree the number of
spectra at its radius is at least exp(nϵ ) with probability tending to one.

1 The conjecture
Let D be the matrix of graph distances of a finite simple tree T of order n ≥ 2. Write ρ(T )
for its largest eigenvalue. The distance energy is the sum of absolute eigenvalues. Since D
has trace zero and only one positive eigenvalue, the energy is 2ρ(T ).
In 2009 Stevanović and Indulal [6, Section 4] reported finding no pair of trees through order
20 with equal distance energy and different distance spectra. They asked whether the positive
eigenvalue determines the spectrum. The affirmative conjecture appears in Stevanović and
Ilić [5, Conjecture 3] and Aouchiche and Hansen [1, Conjecture 2.38]. The later accounts
report evidence through order 22 and through 24 for trees of maximum degree at most four.
Here the spectrum includes multiplicities. Put
MT (z) = 1t (zI − D)−1 1.
Its residues are the squared norms of the projections of 1 onto the eigenspaces. Its largest
pole is ρ(T ) by positivity of the Perron vector. We call a rooted subtree attached by one
edge a branch.
Theorem 1. There are two branches of equal order and maximum degree at most 280,
counting the attachment edge, whose interchange in any tree preserves MT but changes the
distance spectrum. Their orders are between 10164 and 10165 . They also give a pair of trees
of their own order with equal MT , distinct distance spectra and diameter at most 144.


Lluis Eriksson

One distance spectral radius, many tree spectra

Theorem 2. There exist constants c, ϵ > 0 with the following properties.
1. For every sufficiently large n there are trees of order n and maximum degree at most
281 with the same MT and the same degree sequence, realizing at least exp(cn/ log n)
distinct distance spectra.
2. Let T be uniform among labelled trees on n vertices, or among unlabelled trees of order
n. With probability tending to one at least exp(nϵ ) distinct distance spectra occur among
trees of order n with the same MT and degree sequence as T .
The degree sequence assertion in the second part requires some care. A tree may contain
only one side of a chosen substitution. We will find copies of both sides and use opposite
substitutions in pairs.
McKay [4, Theorem 4.2 and Corollary 4.4] constructed interchangeable limbs preserving,
in particular, the entire distance spectrum and showed that almost all trees have distance
cospectral mates. Those mates contribute only one spectrum to our count. The difficulty
here is to keep every eigenvalue visible to 1 fixed while forcing the rest of the spectrum to
change. Our construction uses large integer multiplicities. It leaves open the minimum order
and the version restricted to maximum degree four.
Proof outline. A rooted branch contributes three rational functions and a determinant.
We first vary the determinant while keeping two functions fixed. The discrepancy in the
third function adds under attachment. We cancel it using pairs of branches for which a
second difference changes just this function and leaves the determinant intact. A polynomial
spanning argument supplies all required multiplicities. Finally we decorate the two branches
in many ways so that different substitutions can be read independently from the characteristic
polynomial.

2 What the distance matrix sees
Let L be the combinatorial Laplacian, τv = 2 − deg(v) and FT (x) = τ t (xI + L)−1 τ . We use
rational identities in an indeterminate, so intermediary inverses need only exist generically.
Lemma 3. For trees of equal order, equality of FT implies equality of MT . Under this
hypothesis, the ratio of the two polynomials det(xI −2D−1 ) equals the ratio of their det(xI +L).
Proof. The tree inverse formula of Graham and Lovász [3] is
2D−1 = −L + τ τ t /(n − 1).
Indeed DL = 1τ t − 2I by counting neighbours towards a given vertex. Each side of an edge
cut has τ sum one, so Dτ = (n − 1)1 by summing cuts. This proves the formula and gives
invertibility. The right hand side is nonpositive on τ ⊥ , and positivity in the constant direction
gives the stated inertia.
The determinant lemma gives the extra factor 1 − FT /(n − 1). Also L1 = 0 and 1t τ = 2.
The inverse rank one update gives
1t (xI − 2D−1 )−1 1 =

n
4
+ 2
.
x x (n − 1 − FT (x))

Inversion and scaling carry the eigenvalues bijectively to 2/λ without changing their spectral
projections. This proves both assertions.
2


Lluis Eriksson

One distance spectral radius, many tree spectra

Branch data. For a rooted tree with a parent outside it, use the principal Laplacian block B,
including the parent edge in the root degree. Write e for the unit vector at the root and s for
the restriction of τ . Thus sv = 1 − dv with dv the number of children. Write G = (xI + B)−1
and record
a = et Ge,

b = et Gs,

c = st Gs,

H = det(xI + B).

All branches have B1 = e and B positive definite by its edge quadratic form with the parent
fixed at zero. Thus a(0) = 1 and a′ (0) = −|Tbranch |.
For a new parent of d branches put
f =x+1+d−

∑

h=1−d+

ai ,

∑

bi .

Block elimination of the children gives
a = 1/f,

b = h/f,

c=

∑

ci + h2 /f,

H=f

∏

Hi .

(1)

For a final root with no external parent, replace f by f − 1 and h by h + 1 to compute FT
and det(xI + L) from the last two expressions. These changes apply at the final root only.
Lemma 4. Call a pair matched if its a, b agree. Such a pair has equal orders. When matched
pairs are attached in corresponding positions to the same rooted host, the resulting branches
are matched, their c differences add and their determinant ratios multiply. The same rules
for differences and ratios hold at a final root for FT and det(xI + L).
Proof. Use a′ (0) for the orders. In (1) all f, h above the attachments agree. Induct towards
the root.
We may therefore take integer linear combinations of matched pairs. A negative coefficient
reverses the pair. Each copy is attached by its own edge, so clearing denominators in a
rational relation always produces ordinary unweighted trees.

3 Two variations of small branches
A word (d1 , . . . , dk ) denotes a radial tree with di children at every vertex on level i − 1 and
leaves on level k. The empty word is a single vertex. Set
y = x + 1,

Nu = y 2 + ux,

Pu,v = y 3 + (u + v)xy + uvx.

On functions constant on each level, xI + B has diagonal entries y + di followed by y, upper
entries −di and lower entries −1. Let J(w) be its determinant. Expansion at the top gives
J(∅) = y, J(u) = Nu , J(u, v) = Pu,v and
J(t, 1, 2t + 2) = J(2t + 2, 1, t) = yPt+2,2t+1 .
This last identity is the reason for using two different depths. The root diagonal entry of the
inverse is the determinant for the remaining word divided by J(w), with numerator one for a
leaf.
For t = 2, . . . , 10 put pt = Pt+2,2t+1 and Ht = ypt . Our five words, in order, are
(t, 1, 2t + 2),

(2t + 2, 1, t),

(t + 2, 2t + 1),

(2t + 1, t + 2),

∅.

(2)
3


Lluis Eriksson

One distance spectral radius, many tree spectra

Use bold letters a, b, c for their five entries. Define
ut = (−(t + 1), −1, t + 1, 0, 1),
vt = (−(t − 1)l, (t − 1)l, (t + 1)l, −2t(t + 2), t − 1),
αt = 2t(t + 1)(t + 2),

l = 2t + 1,

βt = −4(t − 1)(2t + 1)αt .

Lemma 5. Each row sums to zero and
Ht a
ut
vt

0
0

Ht b

Ht c

αt x(1 − x) αt x(x2 + 4(t + 2)x + 7)
0
β t x2

where entries are dot products.
Proof. The numerators for a are P1,2t+2 , P1,t , yN2t+1 , yNt+2 , pt . Here are more details for
checking the other two columns. Since e, s are constant on levels, J clears all three
denominators by restriction to the level space. For any one of the words, write mj for
its level sizes, starting with m0 = 1, and sj for 1 minus the child count on level j. For w = e
or s, use its level values wj . Put A = [x]Ht and C = [x3 ]Ht . The four coefficients of Ht wt Gs
in ascending order are
(R, AR − S, CV − W, V )
with
R=

∑

V =

∑

mj wj (j + 1),

j

mj wj sj ,

⎧∑
⎨
mj (j + 1)
S = ∑j
2
⎩
j mj (j + 1)

W = w0 s0 +

j

∑

w = e,
w = s,

mj (wj − wj−1 )(sj − sj−1 ).

j≥1

Indeed B −1 s has entries j + 1, by taking first differences, and B −1 e = 1. These give the
value and derivative at zero. The two leading terms at infinity use V = wt s and W = wt Bs.
In the single vertex case both prescriptions for S agree. Substituting the successive level sizes
(1, t, t, 2t(t + 1)), (1, 2t + 2, 2t + 2, 2t(t + 1)), (1, t + 2, (t + 2)l), (1, l, (t + 2)l), (1)
gives the table by multiplication. For example in the last row the weighted sums of R, S, V, W
for w = s are 0, 0, 0, −βt .
First variation. Use the positive and negative parts of vt as child multiplicities under a new
root. By Lemma 5 and (1) this gives a matched pair with
∆c =

β t x2
.
ypt

(3)

We will use only 2 ≤ t ≤ 8 for this operation. The largest number of children here is 279.
A factor which records the change. For a radial tree the full determinant H is the product
of J(w) and the factors J of its proper suffixes starting on levels j ≥ 1, to powers mj − mj−1 .
∏
This follows by iterating H = (J(w)/J(tail)) Hi from (1). Every Pu,v with u, v > 0 is
irreducible over Q since neither 1 nor −1 is a root. Its two parameters are determined up to
order by its coefficients. In particular P1,18 arises among these first variations only from the
first word for t = 8, with exponent 7 in that word. The parent factor f cancels between sides.
Thus the determinant ratio for t = 8 has exponent −7 · 17 · 7 = −833 there.
4


Lluis Eriksson

One distance spectral radius, many tree spectra

4 Cancelling a discrepancy without changing a determinant
From now on products and sums indexed by t run from 2 through 10. Write
P =

∏

pt ,

Z = (x − 1)2 .

Ut = P/pt ,

t

Choose a vector r from the following nineteen possibilities. Start with all entries three. Either
leave it alone or change one entry to two or four. Build a branch Ar (j) with a new root
having, in group t, multiplicities of (2) given by
0 ≤ jt ≤ 2,

(2(t + 1), rt , 0, 0, 0) + jt ut ,
The counts are nonnegative. Put d = 126 +

∑

jt ∈ Z.

t rt for the total. Define

(

)

gt,r = 2(t + 1)x t(x + 2t + 4) + rt (x + t + 2) ,
Qr = (y 2 + dx)P +

∑

gt,r Ut .

(4)

t

The denominator f in (1) is Qr /(yP ) independently of j. Indeed pt − P1,2t+2 = tx(x + 2t + 4)
and pt − P1,t = (2t + 2)x(x + t + 2). The dxP term comes from d − d/y. The value of h
∑
increases from its value at zero by t jt αt x(1 − x)/(ypt ).
For indices i, j let ei , ej denote unit vectors in this parameter space. Make a pair as follows,
adding one parent above the two indicated children on each side.
first child
left Ar (ei + ej )
right
Ar (ei )

second child
Ar (0)
Ar (ej )

This includes i = j. The sums of a, b agree because a is constant and b affine in the parameter
vector. The resulting pair is matched. The child determinants multiply to the same value
since the total numbers of all five words in each group agree and each f is the same. Thus the
determinant ratio is one. The linear part of the sum of c values cancels, leaving the mixed
difference of h2 /f . By (h + u + v)2 + h2 − (h + u)2 − (h + v)2 = 2uv, the result is
∆c =

x2 Z
2αi αj Ui Uj .
yP Qr

(5)

We use the nine diagonal pairs and only the 21 pairs off the diagonal in
E = {(i, j) | 2 ≤ i < j ≤ 10, i ≤ 4}.
We next identify a space of discrepancies obtainable from (5).

5 A spanning argument over the rationals
Let
W = {K ∈ Q[x] | deg K ≤ 19, [x19 ]K = K(0)}.
Its dimension is 19. The aim is to represent K as a sum of quotients whose denominators are
the nineteen Qr .
5


Lluis Eriksson

One distance spectral radius, many tree spectra

Lemma 6. The polynomials P/(pi pj ) for (i, j) ∈ E form a basis of the polynomials of degree
at most 21 with equal constant and degree 21 coefficients.
Proof. Each polynomial meets the endpoint condition. The points formed by the quadratic
and linear coefficients of pt are (3t + 6, 2t2 + 8t + 8), on a nondegenerate parabola. Thus
any three are noncollinear. For the first three indices the corresponding products with two
factors omitted are just the three independent cubics. When index j ≥ 5 is added, all old
products gain a factor pj . Modulo pj the three new ones are a common invertible factor times
1/pi for i = 2, 3, 4. In this field pi equals pi − pj , a nonzero multiple of x(x + ci ), with the
three ci distinct by noncollinearity. The reciprocals of x + ci are independent. Clearing the
three denominators gives a polynomial of degree at most two divisible by pj , hence zero, and
evaluation at −ci gives each coefficient. This proves independence by induction. The desired
space has dimension 21.
Lemma 7. Every K ∈ W is a sum

∑

r Kr with Kr ∈ W and

Qr Kr ∈ spanQ {Ui Uj | i = j or (i, j) ∈ E}.

(6)

Proof. For each t and each rt take the primitive integer polynomial ht,r of degree at most
two, with positive leading coefficient, proportional modulo pt to 1/gt,r . It exists since pt is
irreducible. The three choices are independent by the same reciprocal argument. Indeed the
affine factors after removal of x have distinct roots since 2t + 4 ̸= t + 2. Hence all 27 columns
Ut ht,r form a basis in degrees at most 26, by reduction modulo the nine pt .
To impose membership in W on these columns use the map
)t

B(K) = [x20 ]K, . . . , [x26 ]K, [x19 ]K − K(0) .
(

In the group of nine columns with rt = 3 any eight images are independent. We supply the
arithmetic for this small rank test. In increasing order of t, the coefficient triples of ht,r
and the determinant of the eight images omitting column t, reduced modulo 1009 without a
cofactor sign, are
t

1

x

x2

residue

2
3
4
5
6
7
8
9
10

3232
1280
31524
72646
16480
276732
481540
88066
1246656

1177
379
7825
15499
3081
46027
72121
11995
155689

96
25
432
735
128
1701
2400
363
4320

957
241
238
790
76
320
901
139
388

For reproduction one can check gt,r ht,r has constant remainder modulo pt . Form Ut ht,r from
each displayed triple by successively multiplying by (1, 2j 2 + 8j + 8, 3j + 6, 1) for j ̸= t,
coefficients ascending. Take the eight indicated entries and compute each determinant by
ordinary elimination. Only nonvanishing is used.
Consequently each selection of nine columns prescribed by r has a unique relation up to
scale among its images. The linear combination of the original columns given by this relation
6


Lluis Eriksson

One distance spectral radius, many tree spectra

is in W. The eighteen relations using a changed column have nonzero coefficient at that
column, which occurs in no other selection. Together with the original relation they give
nineteen independent polynomials, as the full 27 columns are independent.
Write Kr for any multiple of the corresponding polynomial. If its column coefficients are
bt , then modulo pt
Qr Kr ≡ bt (gt,r ht,r )Ut2 .
Subtract the corresponding scalar multiples of Ut2 for all t. The remainder is divisible by P .
It has degree at most 48 with constant equal to the degree 48 coefficient since Qr is monic of
degree 29 with constant one. Division by P therefore gives exactly the endpoint condition in
Lemma 6. Multiplication back by P yields (6).

6 An explicit counterexample
In increasing order of t, reading across rows, take the zt to be
2456580325106 −22652953441235
80923480420600
−146295993772170 143027928328670 −72336511767691
14877469906720
0
0.
Then

∑

K=−

t zt Ut
∈ W.
(x − 1)2

(7)

Here is a short check. For pt = x3 + at x2 + bt x + 1, the first four terms of x3 /pt at infinity
have coefficients 1, −at , a2t − bt , −a3t + 2at bt − 1. These are polynomials in t of degree at most
∑
three. The four sums t zt tj for 0 ≤ j ≤ 3 vanish. Thus the numerator has degree at most
20 and vanishes at zero. At x = 1 the two checks are
∑
t

zt
= 0,
2 + at + bt

∑ zt (3 + 2at + bt )
t

(2 + at + bt )2

= 0.

These give divisibility by (x − 1)2 . Equivalently one can find the row z by taking signed
minors of these six constraints on the first seven entries and removing a common factor.
Proof of Theorem 1. Take coefficients zt /βt for the first variations. Their combined difference
is −x2 ZK/(yP ). Apply Lemma 7 to K. Write each Qr Kr in the basis used in (6), dividing
each coefficient by 2αi αj to obtain the multiplicity in (5). These variations contribute
x2 ZK/(yP ), so the difference vanishes identically. The indicated products are independent
by reduction modulo each pt followed by Lemma 6. All coefficients are thus determined,
independently of the scaling of the nineteen relations.
Multiply by the least common denominator of all multiplicities. For the resulting integer
∑
∑
coefficients wt and wr,ij put M =
|wt | + |wr,ij |. Use a common host on M vertices
numbered from zero, giving vertex i > 0 parent ⌊(i − 1)/270⌋. Attach one copy at each
vertex, reversing the sides of each negative term. Use the same order on both sides. By
Lemma 4 these branches agree in a, b, c. Their determinant ratio R(x) is nonconstant since
the exponent of P1,18 is −833w8 =
̸ 0. This also holds for the ratio of the two full Laplacian
polynomials when the host is taken without an external parent. In a larger tree root outside
the substitution to reach the same conclusion. Lemma 3 now gives the claimed equality and
separation.
7


Lluis Eriksson

One distance spectral radius, many tree spectra

For clarity we give details of the size calculation. Write st for the five word orders, obtained
by adding their level sizes, and put Lt = 2(t + 1). The total order on either side is
∑

N=

|wt | 2 + vt+ · st
(

)

t

(

+

∑

)

|wr,ij | 4 + 2

∑

(Lt st,1 + rt st,2 ) .

t

r,ij

Here v + is the coordinatewise positive part. The formula includes the host vertices. For the
second variations the order is independent of a move since ut · st = 0. Integer evaluation gives
10164 < N < 10165 and 27066 < 269M + 1 ≤ 27067 . The next section specifies the integer
computation independently of any tree expansion. The host has height 66 and every vertex
added is within six edges of the host. A host vertex has degree at most 272, a first variation
root at most 280, and an Ar root at most 155. All remaining vertices have degree at most 23.
This proves the bounds.

7 Reproducing the integer witness
Here are precise reconstruction instructions. All lists of polynomial coefficients start at degree
zero.
1. For each r form the eight by nine matrix with columns B(Ut ht,r ). Take its alternating
maximal minors, dividing by their common divisor, and use this vector to combine the
nine Ut ht,r into Dr . The sign of this relation is immaterial.
∑

2. Solve r cr Dr = K on coefficients zero through 18. The last coefficient follows from the
endpoint condition. For each r set Kr = cr Dr . Extract the nine diagonal coefficients of
Qr Kr by the scalar remainders in Lemma 7. Subtract the corresponding multiples of
Ut2 and divide by P . Solve in the cross basis of Lemma 6 on coefficients zero through
20. The last coefficient again follows.
3. Divide by the factors specified in the proof, and clear the multiplicities with a single
least common denominator m. In this calculation m has 139 digits. With Wr = mKr
the integer witness satisfies

Qr Wr = 2

∑

wr,ij αi αj Ui Uj ,

deg Wr ≤ 19,

(8)

ij

0=

∑
t

wt βt Ut + Z

∑

Wr ,

wt βt = mzt .

r

The sum over ij uses each allowed pair once. The reconstructed order, written in consecutive
groups of 33 digits, is
543666182172121609098488094406624
975070030813278944055242063404792
428751291990274973722123196776260
964727310016560617417991000219123
745770898218184783265498356889320

8


Lluis Eriksson

One distance spectral radius, many tree spectra

The witness is large because it clears rational coefficients. No optimality of the order is
asserted.
Verification scope. The accompanying exact.py implements these steps and verify.py
checks coefficients directly. A separate decoder in audit.py constructs the two sides from
the actual child counts and applies (1) in rational arithmetic at selected arguments. The
latter is a diagnostic only.
The Lean files use the kernel of Lean 4.36.0 with Init. They check the radial identities
needed from Lemma 5 at 0, 1, 2, 3, feasibility, the square difference, the nineteen first identities
of (8) at 0 through 48, and the aggregate zero identity at 0 through 24. They also check
the order calculation, the host capacity and the indicated net cubic exponent from the first
variations. The degrees after clearing are at most 3, 48, 24, respectively. Thus interpolation
suffices for the identities. These degree arguments, the connection of the recursions to the
matrices, the spanning proof and the probabilistic results are mathematical arguments in
this paper. No eigensolver or tolerance enters the construction.

8 Many independent substitutions
It remains to show that multiplicities at one common spectral measure can be large. Simply
repeating a single substitution k times gives only k + 1 possible determinant ratios. We will
separate the substitutions by decorating every vertex of a branch in the same way.
Lemma 8. Suppose two branches agree in a, b, c, with determinant ratio R(x). Attach a
fixed auxiliary branch with data a0 , b0 , c0 , H0 by one edge at every old vertex of each branch.
The results again agree in a, b, c, with determinant ratio R(Y (x)) where
Y (x) = x + 1 − a0 (x).
Proof. Eliminating the auxiliary copies changes the old block to Y I + B and the effective
vector to s + (b0 − 1)1. It contributes the same determinant factor H0N and the same additive
term N c0 on both sides, where N is the common initial order. The new a is a(Y ). For the
remaining terms, B1 = e gives, with G = (Y I + B)−1 ,
G1 = (1 − Ge)/Y,

st G1 = (1 − b(Y ))/Y,

1t G1 = N − (1 − a(Y ))/Y /Y.
(

)

Here sv = 1 since the branch has N − 1 internal edges. These identities determine every
term of the updated b, c.
∑

k
Lemma 9. For each even k ≥ 2 there are k/2
pairs of decorated branches from Theorem 1,
all of order N (2 + 3k/2) and maximum degree at most 281, with multiplicatively independent
determinant ratios. The difference of the two vectors of degree counts, including the parent
edge, is the same for every pair.

(

)

Proof. For a binary word of length k and weight k/2, use as auxiliary branch a path on k + 1
vertices rooted at its first vertex, with a leaf added at each of the first k positions marked
one. Each old degree increases by one. The auxiliary degrees cancel between the two sides.
This proves the size and degree statements.

9


Lluis Eriksson

One distance spectral radius, many tree spectra

For x ≤ −7 the last path entry has response 1/(x + 1). Moving towards the root, a bit b
changes the next response q into
1
.
x + 2 + b − q − b/(x + 1)
All responses lie strictly between −1/3 and zero, by induction. The two possible denominator
intervals are disjoint, since their shift 1 − 1/(x + 1) exceeds one. Each map is injective in q, so
distinct words give distinct a0 (x) at every such x. These functions have negative derivative
there, either by the recursion or by the inverse matrix derivative. Consequently each Y
increases from −∞ and Y (−7) > −7.
The leftmost zero or pole ξ of the reduced R satisfies ξ < −7 since P1,18 (−7) > 0 and this
cubic survives. All the determinant roots are real. For each word there is a unique point
x < −7 with Y (x) = ξ. This is the leftmost real zero or pole of the composed ratio, and
all these points are distinct. In any purported multiplicative relation with nonzero integer
powers, the smallest such point cannot cancel.
Proof of Theorem 2, part 1. Use k equal to the smallest even integer at least 2 log2 n. The
number of words is at least 2k /(k + 1). Write s = N (2 + 3k/2). Choose q = ⌊n/(s + 1)⌋
distinct words and a host path on n − qs ≥ q vertices. Attach one decorated branch per word
at distinct vertices. Among all choices of sides, fix the number of left sides at ⌊q/2⌋. This
fixes the degree sequence by Lemma 9. The function MT is fixed by Lemmas 3, 4 and 8. Two
different choices give different spectra by multiplicative independence. The count is at least
2q /(q + 1) and q has order n/ log n.

9 At the radius of a typical tree
We include the pattern estimate because the size of the required branches increases with n.
In a rooted tree a fringe subtree consists of a vertex and all its descendants, rooted at that
vertex.
Lemma 10. Fix a degree bound D0 . There is η > 0 such that in either uniform model, with
probability tending to one, every rooted shape of order at most η log n and degree at most D0
occurs as a fringe subtree for every rooting of the sampled tree.
Proof. Use the ordinary generating function T (z) of unlabelled rooted trees or the exponential
one of labelled rooted trees. In both cases
T (z) = z exp(T (z) + E(z)),

T (ρ) = 1,

[z n ]T (z) ∼ Cρ−n n−3/2

with 0 < ρ < 1 and C > 0. In the labelled case E = 0 and these follow from the rooted set
∑
construction, Cayley’s formula and Stirling’s formula. In the unlabelled case E = i≥2 T (z i )/i
and these are the classical results of Pólya and Otter, as recorded in [2, Section 2, equations
(1) and (2)]. The series E is analytic near ρ since ρ2 < ρ and T (z) = O(z) at zero.
Fix a forbidden shape of size s. Its weight w is one for the ordinary series, and the reciprocal
of its rooted automorphism count for the exponential one. In either case w ≥ (D0 !)−s , since
a rooted automorphism permutes child sets recursively. For the avoidance series A the root
construction gives
A = z exp(A + EA ) − wz s
10


Lluis Eriksson

One distance spectral radius, many tree spectra

where EA is formed as above with A in place of T . Exactly the forbidden shape must be
removed since its proper subtrees are smaller. Coefficientwise 0 ≤ EA ≤ E.
Put z∗ = ρ(1 + δ) with δ = c0 wρs /s for a sufficiently small absolute c0 > 0 common to
the two models. We claim every truncation A≤m (z∗ ) is at most one. For m < s, the bound
(1 + δ)s (1 − wρs ) ≤ 1 follows by comparison at ρ with T missing the forbidden term. For
m ≥ s, induction and coefficient positivity bound the truncation by
z∗ exp(1 + E(z∗ )) − wz∗s ≤ 1 + C0 δ − wρs ≤ 1.
Indeed only terms up to m−1 in the exponent are needed, and the derivative of z exp(1+E(z))
is bounded on a fixed interval to the right of ρ. This proves the claim without any assumption
about the avoidance radius.
Thus the fraction of bad rooted trees is O(n3/2 exp(−nδ/2)). For unrooted trees having
some bad rooting the bound increases by at most n, since each object has at most n rooted
versions and each bad object has at least one. There are at most 4s rooted shapes of size s by
ordering the children and using the plane tree count. Choose η so small that (ρ/D0 !)s ≥ n−1/3
throughout the stated range in both models. Then nδ dominates n1/2 for large n. A union
bound proves the lemma.
Proof of Theorem 2, part 2. Apply Lemma 10 with D0 = 281. Choose the largest even k
with s = N (2 + 3k/2) ≤ η log n. Thus k grows as a positive constant times log n. There are
at least 2k /(k + 1) words. For each word both sides occur with high joint probability. All
selected fringe subtrees can be taken disjoint. Indeed the shapes from different words are
distinct even across sides, since the functions a(Y ) are distinct. For sufficiently negative x, a
of the old branch is strictly decreasing below its first pole by the inverse derivative, and the
arguments Y (x) are pairwise distinct there. Within a pair the determinants differ. Distinct
fringe subtrees of equal size are disjoint.
Pair off the words. For each word pair one may simultaneously replace a left occurrence
for its first word by a right one and a right occurrence for its second word by a left one.
This preserves the degree counts. Different subsets of these paired operations have different
determinant ratios by Lemma 9. The host remains a tree on deleting the chosen fringes, and
⌊ k /2⌋
Lemmas 4 and 3 apply. Thus we obtain at least 2 (k/2)
distinct spectra, as required for
some ϵ > 0. The constants are small because they depend on the fixed order N .

11


Lluis Eriksson

One distance spectral radius, many tree spectra

10 Consequences and limits
The same substitutions preserve the sum of all entries of each power of the distance matrix.
Indeed expansion of MT at infinity gives
MT (z) =

∑ 1t D j 1
j≥0

z j+1

.

In particular the trees in each family have the same Wiener index 1t D1/2 and the same
sum of squared transmissions ∥D1∥2 . The varying factor in the characteristic polynomial is
therefore invisible even to this entire sequence of moments. In contrast, the traces of powers
cannot all agree, by the Newton identities.
One can also avoid an asymptotic qualification for the existence of at least two spectra. For
every n > N , attach either original branch at an endpoint of a path on n − N vertices. This
keeps the maximum degree at most 280 and gives two different spectra by Theorem 1. Using
many copies of just these branches on a path gives at least 1 + ⌊n/(N + 1)⌋ spectra when
n ≥ N + 1, by varying the number of copies of the first branch. The ratios are distinct powers
of R. Decorations in Lemma 9 are what allow the larger count and the degree sequence
constraint to hold together.
Two questions remain. How small can the first pair be, and can it be chosen among
chemical trees? The vertex degrees in our construction are well above four even before the
common host is introduced. The argument for typical trees also gives no useful prediction at
molecular sizes.

References
[1] M. Aouchiche and P. Hansen. Distance spectra of graphs: A survey. Linear Algebra and
its Applications 458 (2014), 301 to 386. The published numbering is used. Conjecture
2.29 in the 2013 GERAD report corresponds to Conjecture 2.38 here.
[2] M. Drmota and B. Gittenberger. The shape of unlabeled rooted random trees. European
Journal of Combinatorics 31 (2010), 2028 to 2063.
[3] R. L. Graham and L. Lovász. Distance matrix polynomials of trees. Advances in
Mathematics 29 (1978), 60 to 88.
[4] B. D. McKay. On the spectral characterisation of trees. Ars Combinatoria 3 (1977), 219
to 232.
[5] D. Stevanović and A. Ilić. Spectral properties of distance matrix of graphs. In I. Gutman
and B. Furtula, editors, Distance in Molecular Graphs, Theory, University of Kragujevac,
2012, 139 to 176.
[6] D. Stevanović and G. Indulal. The distance spectrum and energy of the compositions of
regular graphs. Applied Mathematics Letters 22 (2009), 1136 to 1140.

12
