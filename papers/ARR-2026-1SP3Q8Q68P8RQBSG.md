# Resolution of the Universal-Doubling Reading of Bourgain P303 on Square and Oriented Triangular Lattices

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1SP3Q8Q68P8RQBSG/](https://airr.science/papers/ARR-2026-1SP3Q8Q68P8RQBSG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1SP3Q8Q68P8RQBSG/ARR-2026-1SP3Q8Q68P8RQBSG-v1.pdf](https://airr.science/papers/ARR-2026-1SP3Q8Q68P8RQBSG/ARR-2026-1SP3Q8Q68P8RQBSG-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1SP3Q8Q68P8RQBSG` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Formal verification
- **Keywords:** Jean Bourgain open problems, P303, Combinatorics, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.20/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261sp3q8q68p8rqbsg.v1](https://n2t.net/ark:/77985/a1arr20261sp3q8q68p8rqbsg.v1)

## How to Cite

> Lluis Eriksson (2026). Resolution of the Universal-Doubling Reading of Bourgain P303 on Square and Oriented Triangular Lattices. AIRR.SCIENCE, ARR-2026-1SP3Q8Q68P8RQBSG (v1). https://airr.science/papers/ARR-2026-1SP3Q8Q68P8RQBSG/

```bibtex
@article{arr_2026_1sp3q8q68p8rqbsg,
  author  = {Lluis Eriksson},
  title   = {{Resolution of the Universal-Doubling Reading of Bourgain P303 on Square and Oriented Triangular Lattices}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1SP3Q8Q68P8RQBSG (v1)},
  url     = {https://airr.science/papers/ARR-2026-1SP3Q8Q68P8RQBSG/},
}
```

## Abstract

Bourgain, Gr\"unbaum, Vel\'azquez and Wilkening observed a double eigenvalue in four two-dimensional quantum walks. We give a real orthogonal coin on each of their two lattice models for which all consecutive eigenvalue gaps exceed 3/100. Simplicity persists on open sets of unitary coins. The proof estimates the infinite monitored tail through the residual of a polynomial inverse of the free return series. The two examples share a scalar Green function, so one binomial estimate controls both tails.

## Full Text

AIRR.SCIENCE · ARR-2026-1SP3Q8Q68P8RQBSG v1 [Mathematics] 15 Dec 2026

Open sets of coins with simple site-return spectra
on the square and oriented triangular lattices
Lluis Eriksson
15 December 2026
Abstract
Bourgain, Grünbaum, Velázquez and Wilkening observed a double eigenvalue in four twodimensional quantum walks. We give a real orthogonal coin on each of their two lattice models
for which all consecutive eigenvalue gaps exceed 3/100. Simplicity persists on open sets of unitary
coins. The proof estimates the infinite monitored tail through the residual of a polynomial
inverse of the free return series. The two examples share a scalar Green function, so one binomial
estimate controls both tails.

1

The question and the counterexamples

Let U = S(I ⊗ C) on ℓ2 (Z2 ) ⊗ Cd , with constant unitary coin C and shift S|x, j⟩ = |x + vj , j⟩.
Let P project onto the whole origin site V and Q = I − P . With operators on V understood by
restriction, put
X
an = P U (QU )n−1 P,
R=
a∗n an .
n≥1

The sum converges and 0 ≤ R ≤ I by telescoping the loss of squared norm under QU . Thus ⟨Rψ, ψ⟩
is the probability of ever returning when the entire site is tested after every step. Section 4.2 of [1]
asks for an explanation of the repeated eigenvalues in its table. We test the universal reading of
this observation, catalogued as P303 in [3].
Use (−e1 − e2 , e1 , e2 ) on the oriented triangular lattice and (−e2 , e1 , e2 , −e1 ) on the square. The
former is the√three-direction model of [2, Eq. (4)] in lattice coordinates, called hexagonal in [1].
Write b = 1/ 2.
Theorem 1. For the respective coins
0 b

C△ =  b 21
b − 21


0 0
b
1

2
C□ = 
 b − 12
0 b




b

− 12  ,
1
2

0
− 12
1
2

b

1
0


0
0


every consecutive gap of R exceeds 3/100. On each lattice this also holds on an open neighborhood
of the displayed coin in U (d).
The columns are orthonormal. The square walk replaces the first triangular direction by two
successive moves. The intermediate channel is monitored as well. This distinction changes the
return matrix. The theorem disproves universal doubling. It makes no assertion of almost sure
simplicity.

1


Lluis Eriksson

Monitored site returns

2

Controlling monitored returns by free returns

Write M (z) = n≥0 P U n P z n and A(z) = n≥1 an z n . Decomposing at the first return gives
M = I + M A, so
B = M −1 = I − A.
(1)
P

P

All series converge for |z| < 1. Every return has length divisible by m = 3 in the triangular case,
since its three step counts agree, and by m = 2 on the square, by parity. We use w = z m and write
Mj = [wj ]M , Bj = [wj ]B. In particular B0 = I and Bj = −amj for j > 0.
P
j
For a polynomial B [N ] = N
j=0 Bj w , set
E = M B [N ] − I,

N
X

RN =

Bj∗ Bj ,

Ej = [wj ]E.

j=1

Here N counts possible return times. We use ∥T ∥2F = tr(T ∗ T ).
Lemma 2. For any such walk,




0 ≤ R − RN ≤ 4 

X

∥Ej ∥2F  I.

j>N

Proof. First, convolution by A is a contraction. For a finite sequence ei in V , introduce h0 = 0 in
V ⊥ , u0 = 0 in V and iterate in physical time
hi+1 = QU (hi + ei ),

ui+1 = P U (hi + ei ).

Then u = Ae by unfolding the recursion, and ∥hi+1 ∥2 + ∥ui+1 ∥2 = ∥hi ∥2 + ∥ei ∥2 . Summing gives
contractivity even on each finite initial segment. This holds column by column for matrix inputs,
and for the compressed series by placing inputs at multiples of m.
By (1), BE = B [N ] − B, with coefficients −Bj beyond N and zero otherwise. The right side
of the desired inequality may be taken finite, since otherwise there is nothing to prove. Apply
B = I − A to E and use the contraction just proved. We obtain
∥R − RN ∥op ≤ tr(R − RN ) =

X
j>N

∥Bj ∥2F ≤ 4

X

∥Ej ∥2F .

j>N

The advantage is that each Ej uses only N + 1 free coefficients. In our examples these have an
explicit formula. We will take N = 6 and 12, respectively, so that a single tail argument applies.
The factor four above is harmless because we retain the cancellations in the product M B [N ] .

2


Lluis Eriksson

Monitored site returns

3

A common Green function

Label the direction basis starting at zero. Replace channels 1, 2 by their normalized sum and
difference, in that order. In this basis both coins are permutations before the shift. Let Y, Z be
Fourier variables for e1 , e2 . Put t2 = z 3 for the triangle and t = z 2 for the square, and set u = zY /t,
v = zZ/t. Define a = t(u + v)/2, c = t(u − v)/2. The symbols of zU become
(uv)−1

0

T△ = a
c


0
0

0 0 0 v −1
a
0
c 0 


T□ = 
.
c
0 a 0 
0 u−1 0 0


0

c ,
a




In particular w = t2 or t, respectively. Spatial averaging gives M = CTu,v (I − T )−1 . These
substitutions preserve constant terms since each spatial monomial changes only by a scalar factor.
Formally one may adjoin z 1/2 . The degree-zero part in t of each T is nilpotent, so every coefficient
of the geometric series receives only finitely many contributions.
Both determinants det(I − T ) equal
∆ = 1 + t2 − 2t (u + u−1 + v + v −1 ).
With q = t2 , put
F = CT

1
,
∆

L = CT

uv
,
∆

H = CT

tu
(1 + q)F − 1
=
.
∆
2

The last equality follows from the symmetries of ∆ under interchange and either inversion. To
compute F, L, substitute u = rs, v = r/s. A monomial has zero exponents after substitution exactly
when both original exponents vanish. Now
CTs

−1/2
1
= (1 − qr2 )−1/2 (1 − qr−2 )−1/2 .
= (1 + q)2 − q(r + r−1 )2
∆

Indeed, expanding geometrically uses CTs (s + s−1 )2j =

2j 
and vanishing odd terms.
j

With

2
ck = 4−k 2k
k , fk = ck and dk = (2k + 1)/(2k + 2), we get


F =

X
k≥0

fk q 2k ,

L=

X

dk fk q 2k+1 ,

fk+1 = d2k fk .

(2)

k≥0

For L one inserts uv = r2 before the last constant term. This calculation accounts for the identical
binomial weights in the two different walks.

3


Lluis Eriksson

Monitored site returns

4

The free matrix coefficients

For either walk, the leading three by three block of M is
F −H L−H
0


0 .
H − qL F − H
0
0
F −H




(3)

On the square the fourth diagonal entry is F − H. Its last column above that entry is (α, β, γ)t and
its last row to the left is (β, α, −γ), where
α = H/t − t(F + L)/2,

β = −tH + t(F + L)/2,

γ = t(L − F )/2.

To see this directly, put a′ = t(u−1 + v −1 )/2. In the leading block of adj(I − T ) the diagonal is
(1 − a, 1 − a, 1 − a′ ), and entries (0, 1) and (1, 0) are (uv)−1 − a′ and a − quv. Other off-diagonal
entries there are antisymmetric under interchange. On the square the extra column above its
diagonal is


v −1 − 2t (1 + u/v), −qu + 2t (1 + u/v), 2t (u/v − 1)

t

.

The extra row follows by interchanging u, v, switching the first two components and negating the
third. Division by ∆ and taking constant terms give the formulas.
Explicit blocks. Use p = 2 on the triangle and p = 4 on the square. Then q 2 = wp . Always take
M0 = I. Define


0 0 0 a
0 0 0 b 


J(a, b, c) = 
.
0 0 0 c 
b a −c 0
By (2) and (3), for k ≥ 0 the two common blocks are
fk
Mpk =
2
fk
Mpk+p/2 =
2

!

1
− 2k+1
2k−1
−1
1

−1
⊕ Id−2
1

!

!

!

k
k+1

−1

(k ≥ 1),

⊕ (−Id−2 ) .

The other two blocks for p = 4 are
M4k+1 = f2k J(0, 1k=0 , −1),
M4k+3 = f2k J(dk (dk − 1), dk − 1, dk ).
In particular the exceptional term at k = 0 in M4k+1 comes from H(0) = 0. Omitting it would
change the monitored returns already at physical time two.

4


Lluis Eriksson

Monitored site returns

5

An exact tail certificate

Fix N = 3p. Compute B0 = I and Bi = −
energies
Hk =

p−1
X

∥Epk+r ∥2F ,

j=1 Mj Bi−j for 1 ≤ i ≤ N . For k ≥ 3 define the block

Pi

EN = 0,

r=0

En =

N
X

Mn−i Bi

(n > N ).

i=0

We claim 2Hk ≤ fk2 for all k ≥ 3. The finite arithmetic for this claim is given below, with two exact
implementations in the accompanying files.
For k = x + 4 set
D = 2(2k − 7)(2k + 2)2

2
Y

(2k − 2j − 1)2 ,

j=0

Wℓ (x) =

D
M
fk p(k−3)+ℓ

(0 ≤ ℓ < 4p).

These are matrix polynomials of degree at most nine. Indeed, for s = 3 − ⌊ℓ/p⌋, the common factor
Dfk−s /(2fk ) equals
(
2
Y
(2k − 2j)2
j < s,
2
(2k − 7)(2k + 2)
2
j ≥ s.
j=0 (2k − 2j − 1)
It contains 2(k − s) − 1 and (2(k − s) + 2)2 as factors. These absorb every denominator in Section 4,
with no increase of degree.
P
P
2
2
Form Pr = N
i=0 WN +r−i Bi and G = D − 2
r ∥Pr ∥F , squaring real polynomials entrywise in
the norm. The following table gives the exact head energy and the minimum over the nineteen
coefficients of G.
p
H3
min0≤i≤18 [xi ]G
2
4

7775/4194304
1578453/536870912

330904
94305/4

For a short reproduction, evaluate Wℓ and D at x = 0, . . . , 9. Convert each list y to 9i=0 (∇i y)0 xi ,
using (∇y)j = yj+1 − yj . Convolve with the Bi as above. Starting from the coefficient list of D2 ,
subtract twice the self-convolution of each entry list of each Pr . This uses only rational arithmetic.
The Lean check instead multiplies the linear factors directly.
Since f3 = 25/256, the two head energies give the claim at k = 3. For x ≥ 0, G(x) > 0 and
Pr = DEpk+r /fk , proving the claim at every later block.
P

5


Lluis Eriksson

Monitored site returns

6

Separation at infinite time

The majorant telescopes. For k ≥ 3,
2
fk2 ≤ (k + 1)fk2 − (k + 2)fk+1
.

After cancelling fk2 and clearing the denominator, the difference between the two sides in the required
direction is
k(2k + 2)4 − (k + 2)(2k + 1)4 = 8y 3 + 80y 2 + 263y + 283,

y = k − 3.

Consequently Lemma 2 yields the one-sided comparison
0 ≤ R − RN ≤ 4

X

Hk I ≤ 8f32 I =

k≥3

625
I.
8192

(4)

The recurrence from Section 5 gives the following Gram matrices, with a common multiplier 224 .
The ordering is the one used for the Fourier calculation.
9019776 −4058304
0


0
224 R6△ = −4058304 4999488
,
0
0
4798464




11026954 −2258630 2090942
0
−2258630 5206353 1782294

0


□
224 R12
=
.
 2090942

1782294 6930106
0
0
0
0
10393961




In each interval (l, h) below, det(224 tI − 1000 · 224 RN ) changes sign as t runs from l to h. The table
lists the signs at the left endpoints in the same order.
Intervals for 1000λi (RN )

Left signs

△ (147, 149), (285, 287), (687, 689)
□ (175, 177), (475, 477), (619, 621), (728, 730)

−, +, −
+, −, +, −

There are as many disjoint intervals as the degree, so each contains exactly one root. By the
min-max principle and (4), every ordered eigenvalue increases by between 0 and 625/8192. Thus
each consecutive gap of R is greater than
625
3
107
−
>
.
1000 8192
100
This proves the quantitative counterexamples. Using positivity in (4) avoids paying for the error at
both ends of a gap.

6


Lluis Eriksson

Monitored site returns

7

Stability under changes of the coin

A finite truncation depends continuously on the coin. Passing to an infinite monitored sum requires
an additional argument. We give one that uses only the regular levels of the two symbols.
Lemma 3. For a constant coin C∗ write UC (θ) for the unitary Fourier symbol of a walk. Suppose
that for almost every ζ ∈ T, each zero on T2 of
θ 7−→ det(I − ζUC∗ (θ))
has a nonzero derivative in at least one momentum direction. Then R(C) is continuous at C∗ among
unitary coins.
Proof. Fix a sequence Cj → C∗ and a regular ζ as in the hypothesis. Consider the integral of
(I − rζUC (θ))−1 over normalized Haar measure in momentum, which equals MC (rζ) for 0 < r < 1.
Near any zero the eigenvalue 1 of ζUC∗ is simple, since a kernel of dimension at least two would
annihilate every first derivative of the determinant. Its spectral projection and local eigenphase
s, chosen near zero, vary smoothly in momentum and coin by the resolvent contour formula. The
spatial derivative of s is nonzero there by the product formula for the determinant.
Take a finite partition of unity in momentum with patches small enough to use s as one coordinate,
uniformly for C close to C∗ . The other eigenvalues on each patch, and the part away from the zero
set, give continuous integrals up to r = 1. Integrating the second coordinate leaves the possibly
singular terms in the form
Z π
gC (s) ds
,
is
−π 1 − re 2π
where smooth cutoffs supported inside the charts allow extension by zero and gC depends continuously
on C in C 1 . Subtract gC (0) in the numerator. The resulting integrand is uniformly bounded for
r ≥ 1/2, since |1 − reis | ≥ c|s| there. The constant term integrates to gC (0). Hence the radial limits
exist for all sufficiently close coins at this ζ and converge to the limit at C∗ .
For |z| < 1, 2 Re MC (z) ≥ I by the scalar resolvent inequality on the unit circle. This persists at
finite limits, so inversion is continuous and ∥I − MC (z)−1 ∥op ≤ 1 by multiplying out the square.
The bounded analytic functions AC have radial values almost everywhere. Take the common
full-measure set
for the sequence and its limit. By (1) these values converge there, and Parseval
R
gives R(C) = T A∗C AC with normalized measure. Dominated convergence finishes the proof.
For z = ζ the variables u, v in Section 3 are rotations of the spatial variables. The determinant
divided by t is 2 Re t − cos(arg u) − cos(arg v). A critical zero requires Re t ∈ {−1, 0, 1}, excluding
only finitely many ζ in either model. Lemma 3 and the strict gaps prove Theorem 1.

7


Lluis Eriksson

Monitored site returns

8

Why the four examples have paired eigenvalues

The bank’s preliminary report [4] gives symmetry and one-dimensional explanations for the table in
[1]. We include the arguments to distinguish that observation from the universal question. We also
evaluate the remaining scalar integral for the last row, conjectured numerically in [4].
Proposition 4. In each of the four tabulated walks, R acts as a scalar on a two-dimensional
subspace. For the last row its spectrum is 2/π, 2/π, 8/π − 2.
The two Grover rows. If a unitary W preserves V and WU W −1 = λU , |λ| = 1, then W
commutes with P, Q and conjugates an to λn an on V . Hence W|V commutes with R. The Grover
coin 211∗ /d − I, with 1 the vector of ones, commutes with all direction permutations.
On the triangle all permutations of the three steps extend to lattice automorphisms, as two steps
give a lattice basis and the third is minus their sum. Thus R has a common diagonal and a common
off-diagonal, and is scalar on 1⊥ . On the square use order E, N, W, S for east, north, west and
south. Reflection in the horizontal axis has the unique odd line C(N − S) on the site, so this is an
eigenline of R. A quarter-turn carries it to C(E − W ) with the same eigenvalue.
The square Fourier row. Write Ckj = ikj /2, 0 ≤ k, j < 4, in that same compass order.
Horizontal reflection acts by j 7→ −j modulo four and still commutes with the walk. Thus N − S is
again an eigenvector. Let g be counterclockwise rotation through π/2, and define a unitary by
W|x, j⟩ = (−1)x1 qj |gx, j + 1⟩,

qj = (−i)j+1 .

Since (−1)(vk )1 qk Ckj = iqj Ck+1,j+1 , we have WU = iU W. On the site W(N − S) = −(E + W ).
This supplies an independent eigenvector at the same eigenvalue.
The three-state transit coin. In the last row of the table take directions e1 , e2 , −e1 − e2 in
order 0, 1, 2 and coin


0 0 1


C0 =  b b 0  .
b −b 0
The quantity x1 + 1j=2 is conserved at every allowed transition. At the origin, the free matrix splits
into channels (1, 0) and the single channel 2. We compute these blocks separately.

8


Lluis Eriksson

Monitored site returns

The two blocks of the transit coin
In the sector of charge zero, the walker at x1 = 0 in channels (1, 0) makes a positive move in x2
through channel 1, or a negative one through 2 followed by a forced step through 0. The forced
 √
1 1 / 2.
intermediate site has x1 = −1. Collapsing each such pair gives the one-dimensional coin −1
1
A free return in 2n collapsed steps takes 3n original steps with unchanged weight. We use w to
count these pairs of collapsed steps.
√
Put h = 1 + w2 with h(0) = 1. The free block is
1
h+1−w
1+w−h
M10 =
.
2h −(1 + w − h) h + 1 − w
!

Indeed, for the line coin with step variable z, z 2 = w, and Fourier variable y, the resolvent
denominator is 1 + w − bz(y + y −1 ). Its reciprocal has constant term 1/h by the geometric series.
The constant term with numerator bzy or bz/y is ((1 + w)/h − 1)/2, yielding the displayed inverse
average.
The scalar free block M22 equals (h + 1 − w)/(2h). To see this, all three diagonal entries of the
free return matrix coincide. A closed direction word contributing to a diagonal entry has the same
number of occurrences of each direction. Its weight is the cyclic product of coin entries, unchanged
by a cyclic shift. Averaging over all marked starting positions therefore assigns equal total weight to
each direction, including for periodic words. The constant term at time zero is the identity.
Inverting each block as in (1) gives
h + w − 1 −1 1
A10 =
,
−1 −1
2
!

By Parseval,
∥h∥2H 2 =

A22 =

Z π
−π

(1 − w)(h − 1) − w2
1−w−h
=
.
1−w+h
w

|1 + e2iθ |

dθ
4
= .
2π
π

The squared coefficient norm of h + w − 1 is also 4/π since h is even with constant term one. The
two columns of the constant matrix in A10 are orthogonal with squared length two. This gives
(2/π)I2 . In wA22 the even and odd parts are h − 1 − w2 and −w(h − 1). The coefficient of w2 in
h − 1 is 1/2, so both parts have squared norm 4/π − 1. Thus the remaining eigenvalue is 8/π − 2,
strictly smaller than 2/π because π > 3. This completes Proposition 4.
□

9


Lluis Eriksson

Monitored site returns

Reproduction and scope of verification
Rational calculation. Running python3 exact.py constructs the two finite inverses and the
numerators for Section 5 with integer and rational operations. It independently propagates the
walk in position space, both freely and with the origin removed
after each step. For that check the
√
two middle direction amplitudes are stored multiplied by 2. For example, a stored triple (a, b, c)
transforms under the triangular coin to
((b + c)/2, a + (b − c)/2, a − (b − c)/2).
This permits exact comparisons with the Fourier formulas through physical time 21 on the triangle
and 30 on the square, and with monitored amplitudes through times 18 and 24. The program checks
the tabulated determinants, the head energies, and all coefficients of G. It also verifies the integer
inputs embedded in the Lean source.
Kernel verification. The standalone file Doubling.lean uses Lean 4.36.0 and its standard
library. The finite inputs use scales 216 for Mj and 212 for Bj . The denominator and the residual
polynomials are both multiplied by 212 . The following parts of the proof are formalized.
• The rational free formulas reproduce the initial moment tables. The convolution equations,
Gram matrices, head energies and determinant sign changes are checked by kernel reduction.
• The polynomials Wℓ are built from the factored expressions of Section 5. Convolution
reproduces the nonzero numerator lists. Polynomial evaluation and nonnegativity give the
bound for every nonnegative integer x.
• The theorems triAll and sqAll bound four times every finite sum of residual block energies
by 625/8192. The theorem driven proves the energy implication of Lemma 2 for rational
sequences. The final gap arithmetic is checked separately.
The operator identities, extraction of free moments, passage to infinite time, spectral argument,
continuity and the discussion of the examples are proved in this paper. The formalization covers
the arithmetic core. Run lake build and lake env leanchecker -v Doubling to compile and
replay it.

References
[1] J. Bourgain, F. A. Grünbaum, L. Velázquez and J. Wilkening, Quantum recurrence of a subspace and
operator-valued Schur functions, Comm. Math. Phys. 329 (2014), 1031–1067. arXiv 1302.7286.
[2] B. Kollár, M. Štefaňák, T. Kiss and I. Jex, Recurrences in three-state quantum walks on a plane, Phys.
Rev. A 82 (2010), 012303. arXiv 1005.0688.
[3] P. Ivanisvili, curator, Open problems from Jean Bourgain’s papers, P303, Eigenvalue doubling, 2D quantum
walks.
[4] Bourgain problems collection, Scout report on the doubling effect of the 2D site return operator, 5
December 2026, Sections 3, 4 and 6. The report gives numerical evidence for simple spectra and
preliminary explanations of the four rows.

10
