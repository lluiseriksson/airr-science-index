# A balanced edge in a uniform grid tree

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4XF9550FYK8KMBDP/](https://airr.science/papers/ARR-2026-4XF9550FYK8KMBDP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4XF9550FYK8KMBDP/ARR-2026-4XF9550FYK8KMBDP-v1.pdf](https://airr.science/papers/ARR-2026-4XF9550FYK8KMBDP/ARR-2026-4XF9550FYK8KMBDP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4XF9550FYK8KMBDP` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave99v2
- **AIRR-RATING-1.4 Screening:** 7.80/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264xf9550fyk8kmbdp.v1](https://n2t.net/ark:/77985/a1arr20264xf9550fyk8kmbdp.v1)

## How to Cite

> Lluis Eriksson (2026). A balanced edge in a uniform grid tree. AIRR.SCIENCE, ARR-2026-4XF9550FYK8KMBDP (v1). https://airr.science/papers/ARR-2026-4XF9550FYK8KMBDP/

```bibtex
@article{arr_2026_4xf9550fyk8kmbdp,
  author  = {Lluis Eriksson},
  title   = {{A balanced edge in a uniform grid tree}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4XF9550FYK8KMBDP (v1)},
  url     = {https://airr.science/papers/ARR-2026-4XF9550FYK8KMBDP/},
}
```

## Abstract

1pt. A uniform spanning tree on a rectangle of the square lattice with N vertices, N even, has probability at least 1/N of admitting an edge whose removal bisects the tree. We match two independent paths by area modulo the short side, translate them to obtain exact balance, and count all allowed edges joining the two pieces. A separate estimate for loops crossing the middle of the rectangle and a length estimate for loop erased walks give the stronger lower bound c/n^3/2, where n is the shorter side. The same method applies to several simultaneous cuts.

## Full Text

AIRR.SCIENCE · ARR-2026-4XF9550FYK8KMBDP v1 [Mathematics] 18 Dec 2026

PROBABILITY

/

RANDOM SPANNING TREES

A balanced edge in a uniform grid tree
Lluis Eriksson

17 December 2026

Abstract. A uniform spanning tree on a rectangle of the square lattice with N vertices, N even,
has probability at least 1/N of admitting an edge whose removal bisects the tree. We match
two independent paths by area modulo the short side, translate them to obtain exact balance,
and count all allowed edges joining the two pieces. A separate estimate for loops crossing the
middle of the rectangle and a length estimate for loop erased walks give the stronger lower
bound c/n3/2 , where n is the shorter side. The same method applies to several simultaneous
cuts.

1 The question
Write Gm,n = Pm □ Pn for the grid with free boundary, m columns and n rows. A tree is balanced
if deleting a single edge leaves equal numbers of vertices. Write B(m, n) for the probability
of this event under the uniform spanning tree law. In the applications to sampling, 1/B is
precisely the expected number of independent trials up to and including the first success. The
restriction to rectangles matters.
Theorem 1. If m ≥ n ≥ 1 and N = mn is even, then

B(m, n) >

1
26
>
.
25N
N

In fact B(m, n) ≥ c/n3/2 ≥ c/N 3/4 for an absolute c > 0.
The explicit bound answers Problem 2.7 (list item 32) of Tucker Foltz [1], which asks whether
the known lower bound 1/N 2 for an exactly balanced split edge can be improved to 1/N; the
constant 26/25 obtained here is slightly larger than the constant 1 asked for. Cannon, Pegden
and Tucker Foltz [2, Theorem 11] proved 1/N 2 for every grid graph with an even number N
of vertices, by starting at a central edge and matching areas exactly. Cannon, Pankow, Pegden
and Tucker Foltz [3, Section 1.1] isolate the success probability as the remaining cost in their
linear time trial. Gallagher and Tapp [4] give exact formulas for height two. We do not claim
the optimal exponent for squares.
Two confined walks cost order 1/n2 together. Matching just a
residue costs a further factor 1/n. The interface supplies at least n possible edges. This already
gives the requested order. Sections 2 to 6 keep all constants, with finite integer checks. Sections
7 to 9 gain two further factors of n1/4 , one from loops and one from length. Neither gain is
needed for the constant in the question.

Where the powers come from

With a fixed central edge, a half path can give order mn different areas.
Moving the whole interface one column changes its left area by exactly n. We can therefore
retain pairs whose areas differ by any permitted multiple of n. A second label controls the size
of the translation so that neither path can leave the grid.

Why translation helps

1


A balanced edge in a uniform grid tree

Lluis Eriksson

2 Counting a cut by its dual path
Place the primal vertices at the centres of unit cells of [0, m] × [0, n]. The interior dual vertices
are D = {1, . . . , m − 1} × {1, . . . , n − 1}. Wire the exterior to one root, retaining the identities
of parallel edges. A path C from the bottom boundary to the top with simple interior in D gives
a dual cycle through the root. We specify both boundary edges. Let S be its interior vertices
and L(C ) = |S| + 1 its length. The number of cells to its left is

∑ x(e) ∆y(e).

(1)

e∈C

Only vertical steps contribute. Indeed, slice at each half integral height. The signed sum counts
the total width to the left even when the path returns several times across a slice.
For a finite set U ⊂ Z2 let PU be simple random walk killed on leaving U, KU = I − PU and
−1
GU = KU
. Define
FU (V ) =

det KU \V
,
det KU

V ⊂ U,

det K∅ = 1.

Lemma 1. If C bisects the rectangle, its contribution to B(m, n) is

L(C ) 4−|S| FD (S).

(2)

Distinct such paths give disjoint contributions, also when the two orientations of the rectangle are used.
Proof. A tree has at most one bisecting edge. After one bisection any other edge cuts off a
proper subset of a half on its side away from the first edge. Complementation identifies primal
trees with dual trees. For each choice of one edge to omit from the cycle, the remaining cycle
edges form a tree on S and the root. Contract it. The matrix tree theorem counts the completions
by det(4K D\S ), out of det(4K D ) dual trees. Conversely the omitted edge belongs to the primal
tree and is the sole crossing of this cut. Its fundamental cut recovers the full cycle, including
the two exterior edges. These identify its orientation, and we always read a vertical crossing
upwards.

Removing one site z gives FU ({z}) = GU (z, z) by cofactors.
Products of successive factors telescope. They also have a useful expansion

Two uses of the same determinant

log FU (V ) = ∑

k ≥1

tr PUk − tr PUk \V
k

.

(3)

It counts rooted closed walks hitting V with weight 4−k /k. The series converges since a finite
killed walk has spectral radius below one. Restricting to disjoint families of loops thus gives
lower bounds.

2


A balanced edge in a uniform grid tree

Lluis Eriksson

3 Matching areas after a translation
Use m for the horizontal side in either orientation, and suppose first that both sides are at least
three. Put h = ⌈n/2⌉. For integral w ≥ 1 take the open lattice rectangle
R = {( x, y) : | x | < w, 0 < y < h}.
Start a walk at (0, 1), kill it on exit, and keep it only if it exits at y = h. Write p(h, w) for the
retained mass. Erase loops chronologically, keeping the last step. Call (0, 1) the tip and its
abscissa the anchor column. For each resulting arm γ let Vγ be its vertices in R. Its mass and
horizontal area offset are
q(γ) = 4−|Vγ | FR (Vγ ),

u(γ) = ∑ x (e) ∆y(e),

|u(γ)| ≤ A = (h − 1)(w − 1).

(4)

e∈γ

At each successive site all possible loops before the last departure sum to the diagonal Green
function with earlier sites deleted. This gives the first formula. Prepend the vertical step from
(0, 0) and apply the slice argument of (1) to obtain the bound.
Use an upper arm of offset u and a lower arm of offset v rotated through a
half turn. The lower arm is traversed backwards, so its contribution relative to its anchor is −v.
At odd height the tips lie one step apart, at levels h − 1, h, with common abscissa x. Join them
by that step and put j = 0. At even height use a horizontal segment of length j on row h, with
endpoints x and x + j. Join the two tips to the respective endpoints by vertical steps, in either
assignment when j > 0. Write m = 2a + j and require w ≤ x ≤ m − j − w. In both cases the
doubled left area is
2(nx + u − v) + nj.
(5)
Joining two arms

For even height each anchor accounts for h layers. At odd height the middle step supplies the
remaining layer. The middle step or segment identifies both tips through their incident edges,
hence also the origins of the two rectangles. Cutting there recovers the ordered pair.
Even height
Odd height

42

j=1

j=0

52

42

52

Figure 1. Two exact cuts. The central steps are coral. Counts refer to cells.

In the left drawing m = 12, n = 7, u = 3 and v = −4. With the seam at column six the left area
would be 49. Moving it to column five brings the area to 42. The right drawing shows how a
horizontal step accommodates an odd number of columns.

3


A balanced edge in a uniform grid tree

Lluis Eriksson

4 A finite lower bound
Lemma 2. Let 1 ≤ w ≤ a, b = a − w + 1, and ℓ be a positive integer with 2A < ℓnb. From any

subfamily of arms of total mass p∗ we can form distinct balanced cuts for a fixed assignment with total
pair mass at least p2∗ /(ℓn).
Proof. Write u + A = nQu + ru with 0 ≤ ru < n. Group by (ru , ⌊ Qu /b⌋). There are at most ℓn

groups. The sum of their squared masses is at least p2∗ /(ℓn) by the discrete Cauchy inequality.
Within a group set
s = Qv − Qu ,
x = a + s.
Then |s| ≤ b − 1, so the required margin holds, and ns + u − v = 0. Equation (5) gives mn
exactly. Recoverability gives the claim.
For r = min(w, ⌊n/2⌋) let gr be the central Green value in the open square | x |, |y| < r. Let
dr be the value with (−1, 0), (−2, 0) also deleted when present, and put d = dmin(r,5) . Both
values increase weakly with r. Use the following runs and coefficients. Here a run means the
horizontal part of the seam. Each positive run includes both assignments.
Height n

Width m

j

a

cj

odd
even
even
even

even
even
even
odd

0
0
2
1

m/2
m/2
(m − 2)/2
(m − 1)/2

2/3
1/4
2(d/4)2 /4
2(d/4)/4

Lemma 3. For any admissible w, ℓ the contribution for this run is at least

c j gr p(h, w)2 /ℓ.

(6)

The bounds may be added over runs and orientations.
Proof. For even n remove the j + 1 seam vertices first, from left to right. Their Green factors

are at least gr , d, . . . , d by square inclusion. Next remove the arms. Their separate rectangles
are still available, so their factors dominate those in (4). Each extra vertex costs 1/4 in (2). At
odd height remove the upper tip first. This gains at least gr in place of its arm factor, which
is at most 3/2 as shown below. No extra vertex is needed. Use L(C ) ≥ n and Lemma 2. At
even height the intersection with row h is exactly the segment, which distinguishes all runs
and assignments. Lemma 1 handles orientation.

4


A balanced edge in a uniform grid tree

Lluis Eriksson

5 Exact arithmetic for the narrower grids
Starting one step from a killing line in a half plane, the Fourier transform
along that line of the hitting distribution is e−α , where cosh α = 2 − cos θ, α ≥ 0. Indeed the
harmonic extension of eiθx to height y is eiθx−αy by substitution and bounded stopping, since
the vertical coordinate hits zero almost surely. The probability of exiting just below the starting
point is a quarter of its diagonal Green value, by counting last steps. The value is therefore


Z π
Z
4 1p
8
3
−α dθ
2
4
e
= 4 2−
2 − t dt = 4 − < ,
π
π 0
π
2
0
The tip bound

using t = cos(θ/2). Domain inclusion proves the asserted bound.
For m, n ≥ 3 let V (m, n) be the sum over the allowed j in the table of the
maximum of (6) over ℓ = 1, 2, 3, using


ℓ n ( a + 1) + 2( h − 1) − 1
.
(7)
w=
ℓ n + 2( h − 1)
Finite recurrence

This is the largest admissible width by rearranging 2A < ℓnb. It is at least one and at most a.
Thus B(m, n) ≥ V (m, n) + V (n, m). For fixed n, V (m, n) is nondecreasing along each parity of
m, since w increases weakly, as do the Green values and the chance to exit at the top.
For reproducibility, let H act on even row vectors viewed as functions of | x | = 0, . . . , w − 1 by
( H f )( x ) = 4 f ( x ) − f ( x − 1) − f ( x + 1) with zero side data and even reflection at zero. Define
R0 = 0,

R1 = I,

Ri+1 = HRi − Ri−1 .

With bottom zero and first row v, row i is Ri v. Hence


1
p(h, w) = ( R−
gr = ( Rr+1 − Rr−1 )−1 4Rr e0 0
h 1 )0 ,

( w = r ).

The second equation uses reflection at the central row with source 4e0 and commutation of
polynomials in H. For dr through r = 5 solve directly on the punctured square with source
4e0 . All systems have unique solutions by the Dirichlet principle. The verifier uses integer
elimination, checks every division remainder and substitutes the full solution back into the
original system. In particular
g24 > 3,

d5 =

16610202371984834813
3
> .
10985079808918161881
2

5


A balanced edge in a uniform grid tree

Lluis Eriksson

6 Certification of the constant
For 3 ≤ n < 72, take each allowed parity separately. Scan m from n or
n + 1 in steps of two. Stop as soon as mnV (m, n) > 26/25. This covers the entire remaining
progression. At earlier points test mn(V (m, n) + V (n, m)). The scan always stops by 2n + 1.
The first two rows below report these computations. The last column is the floor of a million
times the smallest lower bound on mnB. The remaining rows will be justified on this and the
next page.
Finite comparison

Comparison

Cases

Minimum at

Scaled bound

Both orientations
Infinite progressions

326
103

(15, 14)
(39, 28)

1046297
1040108

Even width, even height
Odd width, even height
Even width, odd height
Aspect ratio at least two

128
128
128
1

i = 128
i = 162
i = 128
2

1044246
1049961
1404177
1779664

At height one every tree is balanced for even area. At height two, take the straight central
vertical cut for even m, and the two cuts with a central unit horizontal step for odd m. Formula
(2) and FD ≥ 1 give at least 2/4 and 2 · 3/16, respectively. Both suffice.
For now let both sides be at least 72, with z = m/n ∈ [1/2, 2]. Take
w = ⌊m/3⌋, ℓ = 2 for every run. Indeed 2A ≤ n(w − 1) < 2n( a − w + 1) by 3w ≤ m and j ≤ 2.
Thus r ≥ 24. The sums of valid coefficients c j , in the order of the three parity rows above, are
at least
C = 41/128, 3/16, 2/3,
(8)
Large rectangles

using d ≥ 3/2. By Lemma 3 this orientation contributes at least 3Cz (np(h, w))2 /2 to mnB.
To estimate p, put θ j = jπ/(2w), α j = 2 arsinh(sin(θ j /2)). Separation of variables gives

p(h, w) =

∑

(−1)( j−1)/2

1≤ j<2w
j odd

2

q

1 − sin4 (θ j /2)

w sinh(hα j )

.

(9)

In the sine basis on 1, . . . , 2w − 1, constant top data have coefficient cot(θ j /2)/w for odd j and
zero otherwise. The first row multiplies this by sinh α j / sinh(hα j ). Evaluation at the centre
q
gives the alternating sign. The numerators 2 1 − sin4 (θ j /2) decrease in j and lie in (0, 2],
while sinh(hα j ) increases, so the magnitudes of the terms decrease. Grouping the alternating
series in pairs after its first term gives p(h, w) ≥ t1 − t3 , where t j > 0 is the magnitude of the
jth term.

6


A balanced edge in a uniform grid tree

Lluis Eriksson

Completing the finite bound
Let x = πh/(2w). We have hα1 ≤ x, and hα3 ≥ (29/10) x. For the latter, use sin t ≥ t − t3 /6
and arsinh t ≥ t − t3 /6 for t ≥ 0 in the range t = 3π/(4w) ≤ π/32. The first numerator in (9)
is at least 1999/1000 by w ≥ 24, and the third numerator is at most 2. Since 1/w = 2x/(πh)
and 7/11 < 2/π < 100/157, which follows from 157/50 < π < 22/7,
t1 ≥

x
1999 2
· ·
,
1000 π h sinh x

Hence

t3 ≤ 2 ·

2
x
200
x
·
≤
.
π h sinh(29x/10)
157 h sinh(29x/10)


n 1999 7
x
x
200
np(h, w) ≥
.
−
h 1000 11 sinh x 157 sinh(29x/10)

The factor 2 of the third numerator is kept explicitly here.
A rational mesh

For z ∈ [ a0 , b0 ] ⊂ [1/2, 2], set
X=

33 73
,
14 70a0

Y=

471
.
200b0

Then Y ≤ x ≤ X by (m − 2)/3 ≤ w ≤ m/3 and n/2 ≤ h ≤ (n + 1)/2. The function t/ sinh(ct)
2j+1 / (2j + 1) ! and U ( t ) = S ( t ) + 2t63 /63!. For
is decreasing for positive c, t. Let S(t) = ∑30
j =0 t
0 < t ≤ 16, these enclose sinh t by comparison of the tail with a geometric series. Define


144 1999 7 X
Y
200
Q( a0 , b0 ) =
−
.
73 1000 11 U ( X ) 157 S(29Y/10)
The finite checks give Q > 0 throughout the list below. Thus np ≥ Q since n/h ≥ 144/73.
Now take m ≥ n and a0 = i/128, b0 = (i + 1)/128 for i = 128, . . . , 255. With C ′ the coefficient
after rotation, the quantity tested for each interval is


3
C′
2
2
(10)
Ca0 Q( a0 , b0 ) + Q(1/b0 , 1/a0 ) .
2
b0
This is a lower bound for mnB by the two orientations. When m ≥ 2n, keep w = ⌊2n/3⌋ even
as m increases. The margin condition continues to hold for all runs. Use only one orientation
and the smallest coefficient to obtain mnB ≥ 3(3/16) Q(2, 2)2 . This gives the last row on the
preceding page and proves the first assertion of Theorem 1.
In fact B ≥ c/n2 follows directly. With w = ⌊n/4⌋ and
ℓ = 1 the first two terms of (9) give p ≥ c/n for large n. One allowed run suffices with every
Green factor bounded below by one. For bounded n one may use the same straight or stepped
cuts as at height two, with length at most n + 1. This argument is uniform in m.

An order bound without computation

7


A balanced edge in a uniform grid tree

Lluis Eriksson

7 Loops across the middle row
We turn to the asymptotic improvement. Constants in ≍ are positive and absolute unless a
dependence is indicated. All loop masses here use (3), including the divisor by the walk length.
Lemma 4. In the open square | x |, |y| < 3R, R a positive integer, delete all sites on y = 0 outside

J = {− R, . . . , R} × {0}. The mass of loops that visit the origin or visit both the strictly negative and
strictly positive parts of J is 14 log R + O(1).

JL

JR

Figure 2. The dotted parts of the middle row
are deleted. The coral loop visits both sides of
the retained interval and must meet the teal
interface. Neither of the two rectangles used to
generate the arms can contain this loop.

Proof. Write H for the Schur complement of I − P on J, eliminating all sites off the row. For

E ⊆ J, keeping only E on the row gives the principal submatrix HE after elimination. A loop
with row visits fails the condition precisely when these visits lie entirely in JL or entirely in JR .
Subtracting these disjoint classes from all loops visiting the row, the required exponential is
det H JL det H JR
.
det H

(11)

This follows directly from (3) since loops hitting the retained set E in its domain have
exponential mass 1/ det HE .
First remove the outer square boundary, keeping the deletion on the row. The operator on J
is then the Toeplitz compression TJ ( f ) with
q
f (θ ) = 1 − 21 cos θ − 21 e−α = 12 (1 − cos θ )(3 − cos θ ).
(12)
Indeed, I − H records the first return to the row before killing, by expanding the inverse on the
eliminated set. In the plane the first step is horizontal with probability 1/2, and otherwise the
half plane calculation of Section 5 applies. Restricting the two endpoints to J gives (12).

8


A balanced edge in a uniform grid tree

Lluis Eriksson

Let E be any of the three intervals in (11) and write ∆ E =
HE − TE ( f ). This matrix is positive semidefinite. Indeed extension by zero is allowed in the
larger Dirichlet minimization with the same values on E and zero elsewhere on the row. One
can first compare two finite squares and then pass to the limit by monotone convergence of
return probabilities.
Cost of the outer boundary

For clarity, the minimization uses the quadratic form of I − P on the square with Dirichlet
boundary. For prescribed data on E the minimum over all other free vertices is precisely the
form of HE .
The diagonal entries of ∆ E are O( R−2 ). To see this, start at a point of E and consider a first
return excursion lost by killing. After the first vertical step, reflect if needed to start at height
one. Stop on reaching zero or height R. The upper exit has probability 1/R and the expected
stopping time is 2( R − 1) by the lazy gambler’s ruin equations. The horizontal displacement
stopped there has second moment R − 1, by the stopped square martingale. The maximal
inequality bounds the chance of travelling horizontally by R before stopping by O(1/R). Thus
reaching the square boundary before returning has probability O(1/R).
From a boundary hit the probability of first hitting the row at the original point is also
O(1/R). For vertical distance y > 0 and horizontal separation k, this probability is the kth
Fourier coefficient of e−yα . Its absolute value is O(1/y) by α ≥ c|θ | on [−π, π ], and O(1/|k |)
for k ̸= 0 by bounded variation, uniformly in y. One distance is at least 2R. A horizontal
first step cannot be lost and return to its starting point in the same excursion. This proves the
diagonal claim by the Markov property.
On [−π, π ] we have f ≥ c|θ |, so ∥ TE ( f )−1 ∥ = O( R). Indeed a
unit vector on E gives a trigonometric polynomial of squared modulus at most 2R + 1 and
normalized integral of its square modulus one. At least half the mass lies outside |θ | < 1/(4R).
Consequently
Determinant comparison

0 ≤ log

det HE
≤ tr( TE ( f )−1 ∆ E ) ≤ ∥ TE ( f )−1 ∥ tr ∆ E = O(1).
det TE ( f )

√
√
Finally f = |1 − eiθ | 3 − cos θ/(2 2). The Fisher and Hartwig asymptotic in [5, Theorem
1.1] applies with one root of parameter 1/2, no jump, and a smooth strictly positive remaining
factor. For an interval of size s this gives
log det Ts ( f ) = s c0 + 14 log s + O(1).
In (11) the sizes are R, R, 2R + 1. The linear terms leave only a constant, and the logarithmic
terms give the claim.

9


A balanced edge in a uniform grid tree

Lluis Eriksson

8 Long arms under the crossing law
Here is the second gain. We only need a positive fraction of long arms in a rectangle, with no
regularity assumption at its corners.
Lemma 5. Fix 0 < ρ < 1. If ρn ≤ w, h ≤ n and n is sufficiently large, the mass in (4) with

|Vγ | ≥ cρ n5/4 is at least cρ /n.
Proof. The success probability is at most 1/h by dropping the sides and at least cρ /n even if

the walk must stay within half the width. For the latter bound, use the smaller half width
w′ = ⌊w/2⌋ and replace constant top data by cos(πx/(2w′ )) there. The first mode gives
sinh α1 / sinh(hα1 ) ≍ρ 1/n, with α1 evaluated at w′ . Thus, conditional on success, the erased
path hits the middle horizontal segment | x | ≤ w/2, y = ⌊h/2⌋ with probability bounded
below.
This conditional law is a mixture of chordal loop erased walks. Prepend the fixed entrance
edge and condition on the top exit edge. The entrance weight is constant and the walk stays in
the rectangle between those two edges. We use two estimates of Lawler and Viklund [6, Section
6, Corollary 6.3, equation (6.6), and Corollary 6.5, equation (6.7)]. They concern the loop erased
walk η from a to b in a triple ( A, a, b), where A is a finite simply connected subset of Z2 and
a, b are distinct fixed edges of its edge boundary. Corollary 6.3 assumes that the open disk of
radius 2r about the marked point lies in A and gives P(η meets the open disk of radius r ) ≍
r3/4 P(0 ∈ η ). Corollary 6.5 assumes the open disk of radius r lies in A and gives P(ζ ∈ η | 0 ∈
η ) ≤ c|ζ |−3/4 for |ζ | ≤ r/4. Translated to z with r = s, and with the open disk of radius 2s
about z in the domain, they give
P(z ∈ γ) ≍ s−3/4 P(γ ∩ B(z, s) ̸= ∅),
P(z, t ∈ γ) ≤ C |z − t|−3/4 P(z ∈ γ),

(13)
0 < |t − z| ≤ s/4.

(14)

The second estimate uses their radius s. Both inequalities survive mixing because the constants
are uniform and the probabilities enter linearly.
Choose s = ⌊ρn/20⌋. Cover the middle segment by a bounded number depending on ρ
of disks of radius s/32, centred on the segment. Some such disk is hit with probability at
least cρ . For every lattice point z in it, B(z, s) contains the disk and B(z, 2s) is interior. Let Z
count visited sites in this disk. Equation (13) gives EZ ≍ρ n5/4 . All pairs satisfy the distance
restriction, so
!
EZ2 ≤ EZ

s

1 + C ∑ k k−3/4

≤ Cρ n5/2

k =1

by summing in unit annuli. The second moment inequality now gives P( Z ≥ EZ/2) ≥
(EZ )2 /(4EZ2 ) ≥ cρ under the conditional law. Multiplying by the success probability proves
the lemma.

10


A balanced edge in a uniform grid tree

Lluis Eriksson

9 Putting the two gains together
Take m ≥ n and n sufficiently large. Use w = ⌊n/10⌋ and j = 0 for even m, j = 1 otherwise. We
make one change to the arms to free a whole row at odd height. For even height keep h = n/2
and the construction of Section 3. For n = 2H + 1 use arm height H in place of h. Reserve the
two central rows H, H + 1 of dual sites. Connect the tips at H − 1 and H + 2 with three vertical
steps at the same abscissa. The extra two vertices cost just 4−2 . The doubled area is still (5),
since the added steps are vertical at x and j = 0.
Keep only long arms from Lemma 5. By Lemma 2 with ℓ = 1
the matched pairs have total mass at least c/n3 . Here 2A < nw with the appropriate arm
height, so |s| < w for every match. All the cuts stay in a band of radius 2w + 1 about the centre.

A lower bound for forest mass

Choose the seam row y = ⌊n/2⌋ and centre a square as in Lemma 4 at its leftmost interface
site. Take R = ⌊n/20⌋. The square is interior. Every counted loop hits the interface. In fact a
visit to the centre suffices. If the loop avoids the interface and has visits on both sides of the
centre on the row, these visits are strictly to the left and right of the entire seam segment. They
lie on opposite sides of the simple crossing, which is impossible for a lattice walk avoiding it.
A lattice edge cannot cross another lattice edge in its interior transversely. These loops visit the
reserved row and hence occur in neither arm rectangle. Equation (3) counts them in addition
to the loops for both arms. Uniformly for the matched cuts,
4−|S| FD (S) ≥ c n1/4 q(γ1 )q(γ2 ).
This estimate replaces the central Green factor used in the finite proof.
If τ counts spanning trees and F counts spanning forests with two equal trees, then

F /τ ≥ c/n11/4 .

(15)

Indeed each term in Lemma 1 without L(C ) counts these forests relative to τ. For one fixed
reconnecting edge the correspondence is bijective, and the forest determines its cut. Restoring
L(C ) ≥ cn5/4 gives
B(m, n) ≥ c n5/4 n1/4 n−3 = c/n3/2 .
For bounded heights the straight or stepped construction gives a positive uniform lower bound,
including for F /τ, since FD ≥ 1 and the number of specified sites is at most n. At height one
there is just one balanced forest. This completes Theorem 1.
□

11


A balanced edge in a uniform grid tree

Lluis Eriksson

10 Several cuts and sampling
Corollary 1. For fixed k ≥ 2, if m ≥ n and k | m, a uniform tree on Gm,n admits a split into k equal

components with probability at least ck n−3(k−1)/2 .

Proof. For large n use one band at each ai = im/k, 1 ≤ i < k, with no horizontal run and

w = ⌊n/(20k )⌋. Match the two offsets modulo n in each band and translate by s as before. Left
areas are now nai , since ns + u − v = 0. Each arm rectangle is within 2w of its band centre. Use
R = ⌊w/3⌋ in the loop estimate. All rectangles and squares for distinct bands are disjoint, and
the constants in Lemma 5 can depend on k.
The cycles share only the exterior root. Omitting one edge of each cycle leaves a single tree
on their union, so contraction gives exactly the same determinant as in Lemma 1, now with
the union of interior sites. The allowed loop contributions add in its logarithm. The omissions
give ∏i L(Ci ) choices. The resulting primal tree has exactly one edge across each interface and
no edge crosses two of them. Removing these edges leaves the k strips connected, since there
are exactly k components.
For uniqueness, root the primal tree anywhere. An edge must be cut precisely when its
descendant subtree has size divisible by N/k. Indeed a cut edge has a union of whole parts
below it. An uncut edge has in addition a nonempty proper portion of one part. The edge set
is therefore unique. The cuts are recovered in order from the chain of components starting
at the left boundary. Multiplying the lower estimates for the k − 1 bands proves the result.
For bounded heights take the straight cuts at ai , using FD ≥ 1 for their union. Height one is
immediate.
Rejection sampling Theorem 1 gives at most N independent trials in expectation and also
O(n3/2 ). In combination with the linear time trial of [3, Theorem 1.1], the latter gives expected
work O( Nn3/2 ) for the law of the split conditional on success. Its partition weights include the
number L of crossing edges.

To sample with weights just the product of the two tree counts, accept a successful trial with
probability n/L. Indeed L ≥ n for any bisection. If all rows are mixed this follows by counting
horizontal edges. If there are pure rows of both colours, all columns are mixed. Otherwise
the colour absent from a pure √
row occupies at most uv cells for u mixed rows and v mixed
columns. Then L ≥ u + v ≥ 2 mn/2. The total probability of acceptance is nF /τ, at least
c/n7/4 by (15).

12


A balanced edge in a uniform grid tree

Lluis Eriksson

11 Verification and scope
The constant in Theorem 1 uses finite rational comparisons. The asymptotic lower bound,
including Corollary 1, is independent of those comparisons. In particular no numerical estimate
of a scaling limit enters either assertion.
In the accompanying files, python verify.py evaluates
(7), the Dirichlet systems and (10) from their parameters and compares a fresh record to
certificate.json. The integer elimination in exact.py checks every division remainder. For
the narrow grids the following is equivalent pseudocode, with ordered pairs always written as
width and height.
Reproducing the comparisons

For each height from 3 through 71, start one progression at each of n, n + 1 with even
product. For successive widths spaced by two up to 2n + 1, compute v = mnV (m, n).
When v > 26/25, record it and close the progression. Otherwise record v + mnV (n, m).
Require every recorded number to exceed 26/25 and every progression to close.

The tests separately solve the unreduced Dirichlet systems on small domains, count tree edge
sets and compare dual contributions with primal counts from equal vertex partitions. They
also check a failure of restricting the finite bound to ℓ ≤ 2 at (15, 14). For seven rectangles with
both sides at least 72 they check, in exact rational arithmetic, that the mesh lower bound for
np(h, w) does not exceed the exact crossing probability obtained by elimination.
An earlier version bounded the third term of (9) by (100/157) x/(h sinh(29x/10)),
which drops the factor 2 of its numerator. The display in Section 6 now uses 200/157, and the
four mesh rows of the table were regenerated from it. The smallest is 1.044246, at the square
end of the even by even mesh, and every row still exceeds 26/25. The rows for rectangles with
a side below 72 did not use (9) and are unchanged.
Revision

The Lean file GridBalance.lean uses only Init. It verifies the arithmetic of the
area code, the shift and its uniqueness, the seam identities, the width formula and the weighted
sum over all matching pairs after clearing denominators. In particular GridBalance.matching
produces an allowed translate for every pair counted. The identification of those masses with
paths, the graph arguments, the finite certificate, and the analytic estimates require separate
review. No optimality claim is made for the power in either asymptotic estimate.
Formal scope

References
[1] J. Tucker Foltz. Improving bound from 1/N 2 to 1/N on grid graphs, Problem 2.7 (item 32). AIM
problem list on sampling connected balanced graph partitions, June 2025 workshop.
[2] S. Cannon, W. Pegden and J. Tucker Foltz. Sampling balanced forests of grids in polynomial time.
arXiv 2310.15152, version 3, 2026.
[3] S. Cannon, T. Pankow, W. Pegden and J. Tucker Foltz. Sampling tree weighted partitions without
sampling trees. arXiv 2508.11130, version 2, 2026.
[4] M. Gallagher and K. Tapp. Balanced spanning trees of the 2 by N grid. arXiv 2508.10614, version 2,
2025.
[5] P. Deift, A. Its and I. Krasovsky. Asymptotics of Toeplitz, Hankel, and Toeplitz+Hankel determinants
with Fisher Hartwig singularities. arXiv 0905.0443, version 3, 2011.
[6] G. F. Lawler and F. Viklund. Convergence of loop erased random walk in the natural parametrization.
arXiv 1603.05203, version 2, 2016.

13
