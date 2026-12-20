# The missing limit for complementary adjacency eigenvalues

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-23WASF79Y68WTTVA/](https://airr.science/papers/ARR-2026-23WASF79Y68WTTVA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-23WASF79Y68WTTVA/ARR-2026-23WASF79Y68WTTVA-v1.pdf](https://airr.science/papers/ARR-2026-23WASF79Y68WTTVA/ARR-2026-23WASF79Y68WTTVA-v1.pdf)
- **AIRR Identifier:** `ARR-2026-23WASF79Y68WTTVA` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave214
- **AIRR-RATING-1.4 Screening:** 7.55/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202623wasf79y68wttva.v1](https://n2t.net/ark:/77985/a1arr202623wasf79y68wttva.v1)

## How to Cite

> Lluis Eriksson (2026). The missing limit for complementary adjacency eigenvalues. AIRR.SCIENCE, ARR-2026-23WASF79Y68WTTVA (v1). https://airr.science/papers/ARR-2026-23WASF79Y68WTTVA/

```bibtex
@article{arr_2026_23wasf79y68wttva,
  author  = {Lluis Eriksson},
  title   = {{The missing limit for complementary adjacency eigenvalues}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-23WASF79Y68WTTVA (v1)},
  url     = {https://airr.science/papers/ARR-2026-23WASF79Y68WTTVA/},
}
```

## Abstract

Nikiforov and Yuan asked whether the maximum sum of the absolute values of corresponding adjacency eigenvalues of a graph and its complement has a constant second term whenever the leading bound is sharp. For the third largest eigenvalue we prove that the centred maximum has upper limit 3/2, approached precisely along orders congruent to one modulo four. On the other three residue classes there is a uniform positive gap. The second smallest eigenvalue gives the same obstruction with upper limit 1/2. We determine both maxima and all maximizers on the exceptional progression for all sufficiently large orders. The proof recovers four classes and a small set of additional vertices from the spectrum of a Seidel matrix. The required multiplicities force an integer equation for the size of that set. A general diagonal estimate rules out the proposed additive constants at every fixed index.

## Full Text

AIRR.SCIENCE · ARR-2026-23WASF79Y68WTTVA v1 [Mathematics] 20 Dec 2026

The missing limit for complementary
adjacency eigenvalues
Lluis Eriksson

Abstract
Nikiforov and Yuan asked whether the maximum sum of the absolute values of
corresponding adjacency eigenvalues of a graph and its complement has a constant second
term whenever the leading bound is sharp. For the third largest eigenvalue we prove that
the centred maximum has upper limit −3/2, approached precisely along orders congruent
to one modulo four. On the other three residue classes there is a uniform positive gap. The
second smallest eigenvalue gives the same obstruction with upper limit 1/2. We determine
both maxima and all maximizers on the exceptional progression for all sufficiently large
orders. The proof recovers four classes and a small set of additional vertices from the
spectrum of a Seidel matrix. The required multiplicities force an integer equation for the
size of that set. A general diagonal estimate rules out the proposed additive constants at
every fixed index.

1

The question

Write λ1 ≥ · · · ≥ λn for eigenvalues of a real symmetric matrix, counted with multiplicity. On
a graph these refer to its adjacency matrix. For fixed k ≥ 1 put


Fk (n) = max |λk+1 (G)| + |λk+1 (G)| ,
G


Bk (n) = max |λn−k+1 (G)| + |λn−k+1 (G)| .
G

The maxima range over simple graphs on n vertices. These are fk+1 (n) and fn−k (n) in [6],
respectively. The offset in the second subscript matters.
√
Nikiforov and Yuan [6, Problem 19] ask, assuming the leading coefficient 1/ 2k is attained
in the limit, whether the additive correction for Fk tends to −1. Their second display
√ in the
cited preprint has a normalization issue. Literally it asks whether Bk (n)/n − 1/ 2k tends
to one under the assumption that it tends to zero. We treat the substantive additive version
suggested by their Theorem 8, with proposed correction +1. The distinction has no effect on
the first question.
Theorem 1. For every fixed k ≥ 1,
n−1
Fk (n) ≤ √
− 1 + Ok (n−1 ),
2k

n−1
Bk (n) ≤ √
+ 1 + Ok (n−1 ).
2k

(1)

For k = 2 both leading coefficients are 1/2. Moreover
lim sup(F2 (n) − n/2) = −3/2,

lim sup(B2 (n) − n/2) = 1/2.

n

n

Along a sequence of orders tending to infinity either centred maximum converges to its upper
limit if and only if eventually n ≡ 1 (mod 4). In particular neither sequence has a limit.

1


We give exact eventual maximizers on this progression. Throughout, J denotes an all ones
matrix of the indicated size. Use the sign convention S = 2A − J + I for the Seidel matrix of
G. Switching by a vector w of signs means conjugating by diag(w). Set n = 4m + 1 = 2a + 1,
so a = 2m. Start with four classes of size m, in order A1 , A2 , B1 , B2 . Put the following signs
on pairs according to the matrix below, including pairs in the same class. The diagonal of the
expanded matrix is zero.


1
1
1 −1
 1
1 −1 1 


H=
(2)
.
 1 −1 −1 −1
−1 1 −1 −1
Join one further vertex by positive signs to all four classes. Call this matrix S0 . Let Gm have
the switched matrix of S0 with last sign +1 and class sums of switching signs given by
(0, 0, 0, 0)

(−1, −1, 1, 1)

(m even),

(m odd).

(3)

These prescriptions determine one graph up to isomorphism. It is self complementary. Fix
the extra vertex and send Ai to Bi and Bi to A3−i by bijections reversing the switching signs,
possible by (3). This negates every ordinary pair sign by (2), and every sign to the fixed vertex
by reversal.
Theorem 2. For all sufficiently large m, Gm is the unique maximizer up to isomorphism for
each of F2 (4m + 1) and B2 (4m + 1). Their respective values are
a−1−

1
+ O(a−2 ),
2a

a+1+

1
+ O(a−2 ).
6a

Equation (13) below gives the exact
√ values. Among all Seidel matrices of this order the
maximum of λ2 (S) − λn−1 (S) is 2 a2 + 1, with equality precisely for S0 up to switching and
permutation.
Consequently, on the same progression, the best possible minimum of the two absolute
eigenvalues is exactly half their best sum in each problem, with the same unique graph. Indeed
the minimum never exceeds the average, and self complementarity gives equality.
The order threshold in Theorem 2 and the gap in Theorem 1 are existential. We make no
claim to identify the best corrections on the other progressions.
Context. Nikiforov [4] initiated the spectral problem. Nikiforov and Yuan [6, Theorems 4, 8
and 9] gave the bounds with n in place of n − 1 and constructions for the leading terms at
powers of two. See also Nikiforov [5, Section 3] for extensions via sign matrices and Agarwal
et al. [2, Theorems 8 and 9] for mixed indices. The leading coefficient here is known. At k = 1
the proof in the
p Davis collection [3] of Conjecture 17 of Abreu et al. [1] gives the sharper finite
bound −1 + n2 /2 − n + 1 for the sum without absolute values, with equality at multiples of
four. It uses the spread of a Seidel matrix. We use the same interlacing principle. The issue at
k = 2 is that the two eigenvalues at each end must nearly coincide. Matching their averages
alone misses the arithmetic obstruction.

2

The cost of a zero diagonal

Let S be any symmetric matrix with diagonal zero and all other entries ±1. Write
dk (S) = λk (S) − λn−k+1 (S),

r = 2k.

The two doubled adjacency matrices are J ± S − I. Positive rank one interlacing bounds the
sum of their (k + 1)st eigenvalues by dk (S) − 2. Monotonicity bounds the sum of the negatives
of their kth smallest eigenvalues by dk (S) + 2.
2


For completeness, unexpected signs cannot affect these bounds for the maxima near the
claimed scale. By interlacing with a principal submatrix of order k + 1 or k, a negative (k + 1)st
largest or positive kth smallest
padjacency eigenvalue has magnitude at most k. A term of the
expected sign is at most (1 + n(n − 1)/k)/2 in magnitude
√ by the same rank one inequalities
2
and tr S = n(n − 1). This leaves a linear gap below n/ 2k if either sign is unexpected.
√
√
Lemma 3. For fixed k, dk (S) ≤ 2(n − 1)/ r + Ok (n−1 ). When dk (S) ≥ 2(n − 1)/ r − o(1),
let P+ , P− project onto the first and last k eigenvectors and put
X
n
T = √ (P+ − P− ),
E=
(Sij − Tij )2 .
r
i̸=j
Then E = o(n) and each of the two groups of k eigenvalues has diameter o(1). With O(1/n)
in place of o(1) in the hypothesis, these conclusions become E = O(1) and diameters O(1/n).
√
Proof. For n ≥ 64, assume dk (S) ≥ 2(n − 2)/ r, as suffices here. Write x = λk (S) and
y = −λn−k+1 (S). Both are positive, since otherwise the other alone costs at least k(x + y)2 >
n(n − 1) in squared norm. Now k(x2 + y 2 ) ≤ n(n − 1) gives
√
√
√
(x − y)2 ≤ 4(3n − 4)/r,
min(x, y) ≥ (n − 2 − 3n − 4)/ r ≥ n/(2 r).
√
√
In particular x, y = n/ r + Ok ( n). The diagonal of S 2 is n − 1, so by the spectral
√
decomposition (P+ + P− )ii ≤ 4r/n. Cauchy Schwarz now gives |Tij | ≤ C = 4 r.
The matrix K = (Tij2 − 1)ij has rank at most h = r(r + 1)/2 + 1, by expanding products of
P
the r rank one terms of T . Write L = i |Kii |. Expanding
in orthonormal eigenvectors and
√
P
using the triangle inequality gives L ≤ j |λj (K)| ≤ h ∥K∥F , with F denoting Frobenius
norm. Factoring the difference of squares off the diagonal gives
L2 ≤ h (C + 1)2 E + (C 2 + 1)L ≤ c(E + L),
c = h(C + 1)2 .
√
Thus L = Ok (1 + E). More explicitly L2 ≥ 4cL − 4c2 yields 3L ≤ E + 4c, so ∥S − T ∥2F ≥
n + E − L ≥ n + E/2 − 2c. 
Write b = tr S(P+ − P− ) − kdk (S) ≥ 0, the total excess over the two inner endpoints.
Direct expansion gives


√
∥S − T ∥2F = n + n r

2(n − 1)
2n
√
− dk (S) − √ b.
(4)
r
r
√
√
√
Consequently E/2 + 2nb/ r ≤ n r(2(n − 1)/ r − dk (S)) + 2c. This proves all assertions
since b dominates each diameter. In particular the error in the upper bound for dk (S) can be
√
taken to be 2c/(n r) for n ≥ max(64, r).


p

Together with interlacing this proves (1). Even the crude bound dk (S) ≤ 2 n(n − 1)/r
rules out the proposed constants. The full loss in Lemma 3 will be needed to distinguish
residue classes.

3

Four classes from four eigenvectors

We now take k = 2. All asymptotic arguments below apply to arbitrary sequences tending
to infinity. We may pass to subsequences. For a conclusion asserted eventually, a contrary
infinite subsequence will itself admit the stated analysis.
Lemma 4. Suppose d2 (S) ≥ n − 1 − o(1). After passing to a subsequence and switching
√
√
and permuting vertices, there are four ordinary classes of sizes n/4 + o( n) and e = o( n)
exceptional vertices. Up to f = o(n) unordered sign errors involving an ordinary vertex,
ordinary pairs follow (2), and each exceptional vertex has a row to the four classes as listed in
the table.
3


row

allowed choices

total number

(1, 1, η, η)
(1, −1, 1, −1)
(1, −1, −1, 1)

η = ±1

t
p
q

We impose no signs between exceptional vertices. If d2 (S) ≥ n − 1 − O(1/n), all size errors, e
and f are bounded.
Proof. Factor T = ZRZ T where R = diag(1, 1, −1, −1) and Z T Z = (n/2)I. The row vectors
zi of Z are uniformly bounded by the eigenvector estimate above. A subsequence of their
empirical probability measures converges weakly on a compact ball to a measure ν. Then
Z

zz T dν(z) = I/2,

z T Rz ′ ∈ {1, −1} (z, z ′ ∈ supp ν).

Indeed the integral of (|z T Rz ′ | − 1)2 for the product measures tends to zero by Lemma 3,
including a bounded contribution on n diagonal positions divided by n2 . Continuity gives the
assertion on the entire support.
Choose four independent support vectors. Pairings against them determine a vector and
give four signs. Identify opposite vectors and orient the sign patterns with first sign positive.
There are at most eight types. In fact there are at most five. To see this, suppose there are
at least six. Their patterns have the form (1, x, y, z) on at least six corners of a cube. Every
support type gives an affine function there taking values ±1, distinct up to sign because the
support spans. Each slope is 0 or ±1, since each direction retains an edge. With at most
one nonzero slope the only possibilities up to sign are the four coordinates including the
constant. With two slopes the varying part has values −2, 0, 2 of multiplicities 2, 4, 2. The
omitted corners must be the two on one extreme edge, fixing the slopes and intercept up to
sign. With three slopes the multiplicities are 1, 3, 3, 1 at −3, −1, 1, 3. Both extreme corners
must be missing, an opposite pair which again fixes the function up to sign. These omissions
cannot both occur. Thus at most five functions exist.
Let C be the matrix of pairings of representatives and W the diagonal of their combined
masses. The nonzero spectrum of W 1/2 CW 1/2 is 1/2, 1/2, −1/2, −1/2 by the second moment
identity. Its square has diagonal W since the entries of C are signs. Hence each mass is at
most 1/4, and trace zero requires half the mass on either diagonal sign. If there are five types,
two masses on one side must both equal 1/4. The square is one quarter of a projection, so a
null vector is supported on the other three coordinates. This is impossible. Any three distinct
sign columns up to sign are independent, since a combination of two nonproportional sign
vectors taking only sign values has coefficients c, d with |c + d| = |c − d| = 1, hence cd = 0.
The columns of C are indeed distinct up to sign by nondegeneracy and spanning.
Thus there are four types of equal mass and C 2 = 4I. Permute to put the two positive
diagonals first. Switch to make the two internal blocks J2 , −J2 . Orthogonality of rows forces
the two cross rows to be opposites and the two cross columns to be opposites. This gives (2)
after a permutation.
We next upgrade this limiting description. Every row of Z is uniformly within o(1) of a
vector having sign pairings against the four representatives. Otherwise a convergent sequence
of offending rows has a limit whose pairing with one representative stays away from both signs.
A positive fraction of rows then contribute a fixed amount each to E, contradicting E = o(n).
Assign the nearest pattern and switch signs as needed. Four patterns up to sign are the rows
of H, and the other four are in the table. Ordinary classes each have size n/4 + o(n) by the
limiting masses. Two assigned rows with patterns c, c′ have actual pairing
cT H −1 c′ + o(1),

H −1 = H/4,
4


uniformly. Between two table patterns this leading value is even, since on the orthonormal
basis
√
√
√
√
u = (1, 1, 0, 0)/ 2, v = (0, 0, 1, 1)/ 2, x = (1, −1, 0, 0)/ 2, y = (0, 0, 1, −1)/ 2 (5)
H/2 fixes u, negates v and interchanges x, y. Consequently e(e − 1) + f = O(E). This gives
the asserted bounds on e and f .
Let N be the diagonal of ordinary sizes and M = N 1/2 HN 1/2 . The ordinary√principal
√
block of T differs from the expansion of H to these sizes√in Frobenius norm by O(1 + E + f ),
P
by the off diagonal estimate and i |Tii2 − 1| = O(1 + E) together with uniform closeness of
ordinary diagonal entries to the correct signs. Indeed |Tii − Hjj |2 ≤ |Tii2 − 1| there. Removing
the exceptional rows of Z changes Z T Z by O(e) in operator norm. Thus the four large
eigenvalues of the remaining block of T are ±n/2 + O(e), by taking the square root of the new
Gram matrix on either√side of
√R. By Weyl’s inequality the eigenvalues of M have these signs
with errors O(1 + e + E + f ). Denote this error scale by h0 . Then
M 2 = (n2 /4)I + O(nh0 ),

(M 2 )ii = Nii (n − e).

This proves the size estimates.

4

The multiplicity constraint

Put a1 , a2 , b1 , b2 for the four ordinary sizes, A = a1 + a2 , B = b1 + b2 and
l = (A + B)/2,

D = (A − B)/2,

hA = a1 − a2 ,

hB = b1 − b2 .

Here A, B refer to sizes only. We first compute the four large eigenvalues to additive error
o(1).
Lemma 5. In the setting of Lemma 4, the two largest eigenvalues of S, and those of −S,
respectively, equal l plus the ordered eigenvalues of
√ !
√ !
D − 1√+ t hA / 2
−D − √
1 + t hB / 2
C+ =
,
C− =
(6)
2p
2q
hA / 2
hB / 2
up to o(1). In particular, eventually
hA = hB = 0,

D = p − q,

t = p + q + 1,

n = 4(b1 + p) + 1.

(7)

Proof. Use the fournormalized
ordinary class indicators as the first subspace U . In U ⊕ U ⊥

√
write the matrix as YLT VY . The error matrix of the f incorrect pairs has norm at most 8f ,
and its compression to U is O(f /n) entrywise. With D0 = diag(1, 1, −1, −1) this gives
L = M − D0 + o(1),

p

Y = Y0 + O( f ),

∥V ∥ = O(1 + e +

p

f ),

where Y0 has columns N 1/2 c on the exceptional vertices for the table patterns c, and zero on
√
ordinary contrasts. In particular ∥Y0 ∥ = O( ne).
For clarity, the cross error in Y Y T needs a sharper estimate than the norm bound alone.
√
If Fj ordinary signs at exceptional vertex j are wrong, its column error has norm O(Fj / n).
P
The cross terms with Y0 are therefore O( j Fj ) = O(f ), and the quadratic error is also O(f ).
Hence Y Y T = Y0 Y0T + O(f ).
For σ = ±1 consider σS near +l. Elimination of the second block gives
σL + Y (λI − σV )−1 Y T = σL + l−1 Y0 Y0T + o(1)
5

(8)


√
uniformly for |λ − l| = o( n). Indeed the error is bounded by a constant times
f /n + (e + f /n)(|λ − l| + ∥V ∥)/n = o(1).
The two eigenvalues in question lie in this range. First Weyl comparison with diag(σL, 0) gives
l + o(n), with all others separated from l by order n. In this larger window the resolvent term
√
has size O(e + f /n), so the eigenvalue equation puts them at l + o( n). The comparison in
(8) preserves the ordered pair with multiplicities. Indeed for any test value in the window
the number above it is the positive inertia of the left side minus λI by block elimination.
Bracket each ordered eigenvalue of the right side without its error by the uniform error bound,
√
enlarging the window within o( n) if needed.
Write R0 = H/2, N = (l/2)I + ∆. Expansion of the square roots gives
M = lR0 + ∆R0 + R0 ∆ + O(∥∆∥2 /n),

l−1 Y0 Y0T = 21

X

ccT + o(1),

c

where the sum counts repetitions and the last error is O(e ∥∆∥ /n). All perturbations of σlR0
√
have size o( n). Compressing to the +1 eigenspace of σR0 thus costs o(1), by the same
elimination with gap 2l and squared coupling o(n). The size correction compresses to 2∆ in
quadratic forms on that space.√
√
Use the bases (u, (x + y)/ 2) and (v, (x − y)/
√ 2) from
√ (5). The compression of 2∆ has
diagonal (σD, 0) and respective off diagonal hA / 2, hB / 2. The deleted diagonal contributes
(−1, 0) in both bases. Each first row type in the table adds one to the first position for both
signs. Each other type adds two to the second position for its own sign. This proves (6).
Lemma 3 forces both eigenvalue differences to tend to zero. Their squares are
(D − 1 + t − 2p)2 + 2h2A ,

(−D − 1 + t − 2q)2 + 2h2B .

All entries inside squares are half integers, so eventual vanishing is exact. Solving gives (7),
using n = A + B + t + p + q.
Thus along orders outside 1 (mod 4), d2 (S) ≤ n − 1 − δ for some absolute δ > 0 and all
large n. Otherwise a sequence contradicts Lemma 5. This argument also explains why ordinary
balanced duplications of the four rows miss the optimum. The table must supply at least one
vertex.

5

The attaining graph and the rank one update

√
For S0 put ρ = a2 + 1. On ordinary class indicators take the basis (5) and let z denote the
extra coordinate vector. On (u, v, z) and (x, y) the matrices are respectively

√ 
!
a−1
0
a
√ 
−1 a

1−a
a ,
K= 0
Q=
.
(9)
√
√
a 1
a
a
0
The first has spectrum ρ, 0, −ρ and the second ρ, −ρ. Ordinary contrasts give −1 and 1, each
a − 2 times. Thus d2 (S0 ) = 2ρ.
Let w be any switching vector with last coordinate one. Denote the four sums by s1 , s2 , s3 , s4
and write
U = s1 + s2 , V = s3 + s4 , X = s1 − s2 , Y = s3 − s4 .
√
√
√
√
The five coordinates on the two blocks are (U/ a, V / a, 1) and (X/ a, Y / a). Write Pσ for
the σρ projection of S0 and cσ = ∥Pσ w∥2 . For bounded sums,
ac+ = (U + 1)2 + (X + Y )2 /2 + O(1/a),
ac− = (V − 1)2 + (X − Y )2 /2 + O(1/a).
6

(10)


Indeed the projectors on the five coordinates are (S02 + σρS0 )/(2ρ2 ) restricted there, so
substitution gives the formulas. Alternatively the positive unit eigenvector of K has coordinates
(1+O(1/a), O(1/a), a−1/2 +O(a−3/2 )), and the negative one has the second coordinate dominant
and last coordinate −a−1/2 + O(a−3/2 ).
For τ = +1 take the third largest eigenvalue of σS0 + wwT and for τ = −1 take the second
largest of σS0 − wwT . Write it as ρ − gσ,τ , with gσ,τ ≥ 0 by interlacing. These two choices
give the upper and lower adjacency objectives respectively, using negation for the latter. For
bounded sums cσ > 0 for large orders since U, V are even. The exact g = gσ,τ is given by the
unique root with 1 < ρ − g < ρ of
τ = wT (ρ − g)I − σS0

−1

w = −cσ /g + Rσ (ρ − g),

(11)

where Rσ sums the terms from the remaining eigenvalues. In this interval the resolvent quadratic
form is strictly decreasing in its spectral argument. For g = O(1/a), Rσ (ρ − g) = 2 + O(1/a)
since the contrasts carry 2a + O(1) squared mass. Hence a root exists between g = 0 and
g = C/a for a sufficiently large constant C, and
gσ,τ = cσ /(2 − τ ) + O(a−2 ).

(12)

The determinant identity for a rank one update and interlacing give the specified indices. One
copy of ρ persists, and another eigenvalue is above ρ for the positive update. For the negative
update only the persisting copy is above the root.
For the signs (3), both leading coefficients in (10) equal one. This proves the claimed
expansions for the values at Gm . For the exact values, let d be the residue of m modulo two.
For τ = 1 the value at this graph is z1 − 1 for F2 , and for τ = −1 it is z−1 + 1 for B2 , where
z = zτ is the unique root in (1, ρ) of
2(a − 4d/a)z 1 + 8d/a 2(a − 2d(a − 1))2
+
+
= τ.
z2 − 1
z
az(z 2 − ρ2 )

(13)

Indeed, after conjugating the doubled adjacency matrices by diag(w) they become wwT ±S0 −I.
In (11) each contrast space has weight a − 4d/a and the Q block has weight zero. For
√
√
b = (−2d/ a, 2d/ a, 1) the K block has bT Kb = 0 and ∥Kb∥2 = 2(a − 2d(a − 1))2 /a. Using
K 3 = ρ2 K gives the last two fractions for either σ, so both selected eigenvalues before shifting
equal zτ . The two graphs contribute equally to their sum.
This already proves Theorem 1. In detail, the construction gives the upper limits and
convergence on the stated progression. Adjoining at most three vertices to a construction
at the previous such order gives the leading coefficients at all orders by principal submatrix
interlacing for both graphs and both ends of the spectrum. Lemma 5 and the sign reduction
give the strict gap elsewhere.

6

Rigidity at the next order

It remains to show that no competitor can improve (13). We work with n = 2a + 1 = 4m + 1
and the necessary condition
d2 (S) ≥ 2ρ − 2/a − O(a−2 ).
(14)
This holds for every maximizer of either graph objective by interlacing and (12), and also for
a maximizer of d2 . Lemmas 4 and 5 apply in the bounded regime, and the two diameters are
O(1/a). We may take subsequences fixing all bounded counts.
Lemma 6. Let W be the sum of squares of all eigenvalues of S except the first two and last
two. Under (14),
W ≥ n − 5 + (e − 1)2 + 4(p + q) + 8f + o(1).
(15)
7


Proof. Complete the ordinary pattern to a rank four matrix L as follows. Its ordinary block
is the expansion of H, including its diagonal. The ordinary to exceptional entries are the
prescribed signs. Between exceptional vertices use cT H −1 c′ , also on the diagonal. Indeed
L = Y HY T with ordinary rows of Y the coordinate vectors and additional rows cT H −1 . Let
P be the orthogonal projection onto its range and set Z = S − L. Every entry of P is O(1/n)
because Y T Y = (n/4)I + O(1). The four large eigenvalues of L have magnitudes n/2 + O(1).
The matrix Z is the negated ordinary diagonal extended by zeros, plus a bounded number
of bounded entries, so ∥Z∥ = O(1). Its sparse part times P has Frobenius norm O(n−1/2 ).
The diagonal part maps the span of ordinary class indicators to itself. More explicitly its
product with Y equals −Y D0 up to bounded errors on boundedly many rows. Multiplying by
(Y T Y )−1/2 shows
∥(I − P )ZP ∥F = O(n−1/2 ),

∥P ZP ∥2F = 4 + o(1).

For the second identity, the diagonal part is isometric on ordinary coordinates and the four
orthonormal columns of Y (Y T Y )−1/2 have total squared mass O(1/n) off them.
Relative to P and I − P the coupling therefore moves each of the four large eigenvalues
from its value in the first block by O(n−2 ). This follows by the inertia argument of (8), with
squared coupling O(1/n) and resolvent norm O(1/n). Subtracting the four large squared
eigenvalues from the total gives
W = ∥(I − P )Z(I − P )∥2F + o(1) = ∥Z∥2F − 4 + o(1).
There are n − e ordinary unit diagonal costs, 8f from incorrect pairs and at least e(e − 1) from
ordered distinct exceptional pairs by evenness. The exceptional diagonal has completion values
0, 2, −2 respectively in the table. This gives W ≥ n − e + 8f + e(e − 1) + 4(p + q) − 4 + o(1) as
required.
Lemma 7. Every sequence satisfying (14) is eventually S0 up to switching and permutation.
Proof. Write x = λ2 (S), y = −λn−1 (S) and b+ , b− for the two nonnegative top and bottom
spacings. The four extreme squares sum to
(x + y)2 + (x − y)2 + 2xb+ + 2yb− + b2+ + b2− .

(16)

Since n(n − 1) = 4ρ2 + n − 5 and (x + y)2 ≥ 4ρ2 − 8 − o(1), Lemma 6 implies
(e − 1)2 + 4(p + q) + 8f + (x − y)2 + 2xb+ + 2yb− ≤ 8 + o(1).

(17)

Here e = 2(p + q) + 1 and x − y = 2(p − q) + o(1) by (6) and (7). Even p + q = 1 costs at least
twelve. Hence e = t = 1, the ordinary sizes are equal and f ≤ 1. The last row can be made all
positive. If η = −1, switch the two B classes and exchange A1 , A2 to restore the pattern.
T
Suppose f = 1. The matrix is S0 + E for a single pair change E = ±2(ei eT
j + ej ei ) in
standard coordinate vectors. The first two eigenvalues equal ρ plus the eigenvalues on the
positive two dimensional space of P+ EP+ up to O(a−2 ). Indeed ∥EP+ ∥ = O(a−1/2 ) and the
√
other block is at distance of order a, so the same elimination applies. Put vi = aP+ ei in
the unit positive eigenbases of K, Q, oriented toward u and x + y. By (9), the five limiting
coordinate pairs for A1 , A2 , B1 , B2 and the last vertex are
√
√
√
√
(1, 1/ 2), (1, −1/ 2), (0, 1/ 2), (0, −1/ 2), (1, 0).
None is zero. For real planar vectors v, w, the eigenvalue spacing of vwT + wv T is 2 ∥v∥ ∥w∥,
by expanding the discriminant. Thus ab+ stays bounded away from zero. This contradicts
(17), since x/a → 1 and the error pair already costs eight.
8


Proof of Theorem 2. The Seidel assertion follows from Lemma 7 and (9). For the graph
assertions it remains to choose the switching signs. Normalize the last sign to one by a global
negation. A maximizing graph must have each loss gσ,τ = O(1/a), since the total loss compared
to ρ − τ has this order and both losses are nonnegative.
We justify using (10) for such a switch without assuming bounded sums. If cσ = 0 there
is nothing to bound for this sign. Otherwise the updated ρ has multiplicity exactly one, by
projection of the eigenvector equation onto its original space. For the positive update one
eigenvalue is strictly above ρ, by the Rayleigh quotient. Thus for either update the selected
root lies strictly below ρ and above one for large a. Equation (11) gives cσ = O(1/a) since
the remaining resolvent contribution is at most n/(ρ − g − 1). The two projections together
contain the entire Q block, so X, Y = O(1). In the K block their orthogonal complement is
spanned by
√
√
(− a/(a − 1), a/(a − 1), 1).
√
√
√
The vector (U/ a, V / a, 1) is within O(1/ a) of this line. Its last coordinate forces the
multiplier to be bounded, hence U, V = O(1) too.
Now (10) and (12) reduce the leading loss to minimizing
(U + 1)2 + (V − 1)2 + X 2 + Y 2 .
The first two squares are odd squares. The value two requires X = Y = 0 and U ∈ {0, −2}, V ∈
{0, 2}. Since each si ≡ m (mod 2), these are exactly (3). All other bounded tuples lose by
a positive multiple of 1/a for large orders. Permutations within the classes identify all
switches with the required sums. The subsequence argument proves eventual uniqueness, and
substitution in (13) finishes the proof.
Verification. The proofs above require no finite search. Companion material includes exact
checks of the pattern calculations and independent inertia tests for the rank one updates. The
Lean file proves discrete and algebraic steps including the integer obstruction. The spectral
estimates, limits and eventual classification are proved here on paper.

References
[1] N. Abreu, A. E. Brondani, L. de Lima and C. Oliveira. A note on the Nordhaus Gaddum
type inequality to the second largest eigenvalue of a graph. Appl. Anal. Discrete Math. 11
(2017), 123 to 135.
[2] S. Agarwal, C. Antley, J. Aulenbacher, G. Brooks, I. Gonzalez, L. Hawranick, W. Linz,
L. Lu and A. Williams. Generalized Nordhaus Gaddum inequalities for eigenvalues.
arXiv 2607.15941v2 (2026).
[3] C. Davis, Solved conjectures. Second adjacency eigenvalues of a graph and its complement.
Conjecture 17, announced by Cinna Davis, proof reconstructed by WadeDavis and Codex.
Consulted 19 December 2026.
[4] V. Nikiforov. Eigenvalue problems of Nordhaus Gaddum type. Discrete Math. 307 (2007),
774 to 780. arXiv math/0506260.
[5] V. Nikiforov. Extrema of graph eigenvalues. arXiv 1502.00359 (2015).
[6] V. Nikiforov and X. Yuan. More eigenvalue problems of Nordhaus Gaddum type. Linear
Algebra Appl. 451 (2014), 231 to 245. See arXiv 1401.4365v2, page 11, Problems 18 and 19.

9
