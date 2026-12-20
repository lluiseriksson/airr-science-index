# Cutoff for interchange on the hypercube

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-61PEJAFRVM84PR19/](https://airr.science/papers/ARR-2026-61PEJAFRVM84PR19/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-61PEJAFRVM84PR19/ARR-2026-61PEJAFRVM84PR19-v1.pdf](https://airr.science/papers/ARR-2026-61PEJAFRVM84PR19/ARR-2026-61PEJAFRVM84PR19-v1.pdf)
- **AIRR Identifier:** `ARR-2026-61PEJAFRVM84PR19` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave128
- **AIRR-RATING-1.4 Screening:** 8.35/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202661pejafrvm84pr19.v1](https://n2t.net/ark:/77985/a1arr202661pejafrvm84pr19.v1)

## How to Cite

> Lluis Eriksson (2026). Cutoff for interchange on the hypercube. AIRR.SCIENCE, ARR-2026-61PEJAFRVM84PR19 (v1). https://airr.science/papers/ARR-2026-61PEJAFRVM84PR19/

```bibtex
@article{arr_2026_61pejafrvm84pr19,
  author  = {Lluis Eriksson},
  title   = {{Cutoff for interchange on the hypercube}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-61PEJAFRVM84PR19 (v1)},
  url     = {https://airr.science/papers/ARR-2026-61PEJAFRVM84PR19/},
}
```

## Abstract

17 December 2026 Abstract. Put a distinct card at every vertex of a cube. At rate one per edge, exchange the two cards on that edge. We determine the mixing profile on the full permutation group. The centre in dimension d is (d log 2 + log d)/4, and the window has constant width. The limit in total variation is a Gaussian shift profile. At twice this time we obtain a uniform formula for the transition probabilities. We prove the corresponding result for Cartesian products of arbitrary connected graphs of a common fixed size. A spectral counting bound for ordered particles is the main step. It follows by processing disjoint groups of coordinates once each and controlling a polynomial in noncommuting projections.

## Full Text

AIRR.SCIENCE · ARR-2026-61PEJAFRVM84PR19 v1 [Mathematics] 17 Dec 2026

PROBABILITY

/

RANDOM PERMUTATIONS

Cutoff for interchange on the hypercube
Lluis Eriksson

17 December 2026

Abstract. Put a distinct card at every vertex of a cube. At rate one per edge, exchange
the two cards on that edge. We determine the mixing profile on the full permutation
group. The centre in dimension d is (d log 2 + log d)/4, and the window has constant
width. The limit in total variation is a Gaussian shift profile. At twice this time we
obtain a uniform formula for the transition probabilities. We prove the corresponding
result for Cartesian products of arbitrary connected graphs of a common fixed size. A
spectral counting bound for ordered particles is the main step. It follows by processing
disjoint groups of coordinates once each and controlling a polynomial in noncommuting
projections.

1 The cube
Write N = 2d , let U be uniform on SN , and start with each card at its namesake vertex.
Let pt be the law at time t and Rt = dpt /dU . All starting orders have the same distance
from equilibrium by relabelling. Write Φ for the standard normal distribution function
and use natural logarithms.
Theorem 1. For fixed c ∈ R, put t = (log N + log d + 2c)/4 and a = exp(−c). As
d → ∞,
∥pt − U ∥TV −→ 2Φ(a/2) − 1,
EU (Rt − 1)2 −→ exp(a2 ) − 1.
In particular for 0 < ε < 1, the total variation mixing time satisfies
tmix (ε) =

(
)
d log 2 + log d 1
− log 2Φ−1 ((1 + ε)/2) + o(1).
4
2

The correction log d inside the numerator comes from the number of slow directions.
One can observe all of them at once. For a permutation σ sending each position to the
name of its current card, record
F (σ) = √

)
X (
1
d − 2 distHam (x, σ(x)) .
N d x∈{0,1}d

At the displayed time this statistic has limiting law N (a, 1), against N (0, 1) under U .
The event F > a/2 attains the limiting distance.
At twice this time, the separation distance 1 − minσ R2t (σ) tends to 1 − exp(−a2 ).
Complementing every bit gives an asymptotically least likely order.


Lluis Eriksson

Cutoff for interchange on the hypercube

2 Products and the problem of multiplicity
Fix an integer q ≥ 2. Let G = H1 □ · · · □ Hd where every Hi is a connected simple graph
on q vertices. Allow all factors to change with d. Now N = q d . Use the positive graph
Laplacian D, so a walker crosses each incident edge at rate one. Write g for its smallest
positive eigenvalue and m for the multiplicity. Thus g is the least factor gap, and m
is the sum of the corresponding multiplicities over factors attaining it. Both g and its
reciprocal are bounded, and 1 ≤ m ≤ (q − 1)d.
Theorem 2. Put tc = (log(N m) + 2c)/(2g) and a = exp(−c). The two limits in
Theorem 1 hold at tc on G. In addition,
Rtc under U

=⇒

exp(aZ − a2 /2),

Z ∼ N (0, 1).

The relative entropy tends to a2 /2. For the discrete chain which holds with probability
one half and otherwise swaps a uniformly chosen edge, the same assertions hold after
⌊2|E(G)|tc ⌋ steps.
Question. AIM Problem 4.2 of 2016 asks for bounds on the cube [1]. Wilson gave a
linear lower bound [2]. Hermon and Salez proved the matching order for these products
[3, Corollary 2]. They explicitly left cutoff on Hamming graphs open in Remark 1. A
previous announcement covering the cube was withdrawn [4]. We address the sharp form
of the problem. On the cube a centre of (log N )/4 misses the window by a diverging
amount.
The spectral comparison of Hermon, Kozma and Salez [8] concerns exclusion and
gives a useful heat kernel inequality for interchange as well. Alon [9] applies it to Specht
modules. We use this inequality only for intermediate levels. To treat all levels we also
need the number of small eigenvalues in each tuple space.
Proof strategy. The squared norm of the density is a (heat
) trace. At level k of the
N
symmetric group, a trace on ordered k tuples costs at most k copies. A direct dimension
bound on the tuple space costs another factor of order N k . This second factor would
spoil the time constant. We remove it in two ways. For small k we compare with a tensor
heat trace, retaining the exact contribution of each slow mode. For larger k we show that
only exp(o(k log N )) tuple eigenvalues have size O(k), uniformly in k. A comparison of
spectral gaps alone would miss this saving.
The resulting upper bound for EU Rt2c is exp(a2 ) + o(1). A scalar normal limit then
accounts for this entire second moment. This last step identifies the likelihood without
matching individual eigenvectors of the permutation chain.

2


Lluis Eriksson

Cutoff for interchange on the hypercube

3 Counting copies with ordered tuples
Write L = xy∈E(G) (I − τxy ) for the positive interchange Laplacian. Each edge occurs
once. We use the same group algebra element in different representations, with τxy
the transposition of x, y. On the regular representation, symmetry and constant return
probabilities give
EU Rt2 = N ! p2t (id) = Tr exp(−2tL).
(1)
P

Here permutations are maps from positions to card names, and swaps act on the right.
Use counting inner products for matrices unless a probability law is indicated.
Let Xk be the ordered injective k tuples from V (G). On ℓ2 (Xk ) write Lk for the
operator induced by the simultaneous action on all entries. For a partition λ of N call
k = N − λ1 its level. Let Wk be the sum of all copies at level k in this tuple space.
Define Zk (t) as the contribution of level k to (1), including multiplicities in the regular
representation. In particular Z0 (t) = 1.
Lemma 1. For 1 ≤ k < N ,
(

N
Zk (t) ≤
k

)

TrWk exp(−2tLk ).

If f ∈ Wk is extended by zero to V (G)k , then it belongs to (1⊥ )⊗k , where 1 is the constant
vector on V (G).
Proof. Use the Young branching rule and tableau dimension formula [5]. Write f λ for
the dimension and ν for the diagram below the first row. The stabilizer of a tuple is
SN −k . By reciprocity the multiplicity is the number of ways to grow λ from(a )row of
length N − k. At level k this is f ν . The regular multiplicity f λ is at most Nk f ν by
choosing the entries below the first row and retaining their tableau. Each copy has the
same positive heat trace.
Summing over any one entry gives an intertwining map into the space of ordered
(k − 1) tuples. That space contains no level k, since the initial row would be too long.
Hence all these sums vanish. After zero extension the same conclusion is automatic when
the fixed entries already contain a repetition. This proves the tensor assertion.
We will also use a coarse estimate with a constant b = b(q) > 0,
Lk |Wk ≥ bkI.

(2)

Indeed, Theorem 2 of [3] bounds L below by a positive constant times the complete graph
Laplacian divided by
comparison passes to every representation. The complete
( N
) . The
P
N
graph eigenvalue is 2 − (i,j)∈λ (j − i) by the content formula [6]. The sum is at most
P ( λi )
i

2

≤ N (λ1 − 1)/2, giving the claim. The same b works for every subproduct.

3


Lluis Eriksson

Cutoff for interchange on the hypercube

4 Smoothing the moves of a tuple
For nonnegative symmetric rates w(x, y) let D(w) be the single walker Laplacian, D[k] (w)
the sum of its k coordinate copies, and Lk (w) the corresponding tuple operator. Diagonal
rates have no effect. Denote zero extension by J. On Xk define
Vw (x) =

X

w(xi , xj ).

i̸=j

The following inequality holds on the whole tuple space,
Lk (w) ≥ J ∗ D[k] (w)J − Vw .

(3)

Indeed, free jumps to vacant sites are common to both forms. In the compressed free
operator a jump to another occupied site adds its rate to the diagonal with no off diagonal
term. These rates sum to Vw . The tuple operator instead adds a positive form for
exchanges of two tracked entries. This explains the ordered pairs in Vw .
A local spectral bound. Use an orthonormal eigenbasis in each factor for counting
measure with first vector constant. A product vector has degree equal to the number
of nonconstant factors. Let Pr project onto degrees at most r. Its diagonal is constant,
even for irregular graphs,
Pr (x, x) = N

−1

r
X
j=0

( )

d
(q − 1)j .
j

(4)

The nonconstant projection on one site has diagonal 1 − 1/q. For any η > 0 we may take
r = ⌊ρd⌋ with ρ > 0 small enough to make (4) at most N −1+η . Indeed the sum is at most
u−r (1 + (q − 1)u)d for any 0 < u < 1. Choose u small, then ρ small.
Lemma 2. For fixed 0 < δ < 1 and ξ > 0, for all large d and k ≤ N 1−δ , one has
Lk |Wk ≥ (1 − ξ)gkI.
Proof. Set K = exp(−sD) for fixed s > 0. The dynamical comparison [8, Proposition
3], in the form [9, Lemma 5.6], gives Lk (K) ≤ sLk . Equivalently, apply the octopus
inequality [7] to square a symmetric stochastic matrix at cost two and iterate on I −sD/2j
for j squarings, then pass to the limit. For any k element set S, use (4) with η = δ/2.
The low part of K is dominated in quadratic form by Pr , whose entries are bounded in
modulus by its diagonal. The orthogonal part has energies of D at least g(r + 1). Hence
⟨1S , K1S ⟩ ≤ k 2 N −1+δ/2 + k exp(−sg(r + 1)) = o(k).
This bounds VK from above. On the tensor space of Lemma 1, D[k] (K) has bottom at
least k(1 − exp(−sg)). Apply (3), divide by s and choose s sufficiently small, uniformly
over the finitely many gaps.

4


Lluis Eriksson

Cutoff for interchange on the hypercube

5 Preserving the first modes
The previous lemma loses a fixed fraction. At small levels we need an error much smaller
than 1/ log N and a bound on the rest of the spectrum. Here we use the original edges.
Write V for Vw in this case.
Lemma 3. There exist constants α, ρ > 0 depending only on q such that for k ≤ N α and
large d,
[k]

Lk ≥ J ∗ Dcut J − N −1/2 I,

Dcut = D − 21 g(r + 1)(I − Pr ),

r = ⌊ρd⌋.

Proof. Use (4) with η = 1/4. Put P = Pr , Q = I − P and u = Jf . For i ̸= j let Aij
multiply by the indicator that xi is adjacent to xj . Write ∆ ≤ (q − 1)d for the maximum
degree. For any v, holding every entry except i fixed, at most ∆ sites contribute. Point
evaluation after projection has squared norm P (x, x). Thus ∥Aij Pi v∥2 ≤ ∆N −3/4 ∥v∥2 ,
and likewise for j. Since I − Qi Qj = Pi + Qi Pj ,
∥Aij u∥2 ≤ 2∥Aij Qi Qj u∥2 + 4∆N −3/4 ∥u∥2 .
Here the two low terms can be written Pi u and Pj Qi u, and ∥Pi u∥2 + ∥Qi u∥2 = ∥u∥2 .
P

Split u = B⊆[k] uB orthogonally according to which entries use Q. In the first term
only B containing both i, j occur. Distinct such B differ outside these entries, so their
images under Aij are still orthogonal. We must allow repetitions in each uB even though
u vanishes there.
Let Cij indicate xi = xj . For B containing i, j, the same orthogonality and Cij u = 0
give
X
∥Cij uB ∥2 = ∥Cij (Pi + Pj Qi )u∥2 ≤ 2N −3/4 ∥u∥2 .
(5)
B⊇{i,j}

This time there is just one possible site for entry i given j.
A set of h ≥ 1 vertices spans at most Cq h log h ordered adjacencies, where Cq =
(q − 1)/ log q. Indeed for a uniform point on the set, condition on all but one coordinate.
A fibre of size ℓ gives at most ℓ − 1 ≤ Cq log ℓ neighbours in that direction. Sum the
conditional entropies and use the chain rule, since conditioning on more coordinates can
only reduce entropy.
More explicitly, if Y is the random vertex and Y̸=i records the other coordinates, the
mean number of neighbours is at most
Cq

d
X
i=1

H(Yi | Y̸=i ) ≤ Cq

d
X

H(Yi | Y1 , . . . , Yi−1 ) = Cq log h.

i=1

Here H denotes entropy in natural units. We use this count inside each projected piece.

5


Lluis Eriksson

Cutoff for interchange on the hypercube

For h = |B| the number of ordered adjacencies among the entries in B is consequently
bounded pointwise by
X
Cq h log k + k 2
Cij .
i<j, i,j∈B

This also holds for h = 0. On a repetition the second term alone suffices. For each
projected piece, the squared norms ∥Aij uB ∥2 sum over ordered i =
̸ j in B to the integral
P
P
2
2
2
of this count against |uB | . Also B |B|∥uB ∥ = i ∥Qi u∥ . Summing the estimates for
Aij and using (5) gives
(

⟨f, V f ⟩ ≤ 2Cq log k

X

2

∥Qi u∥ + 4k(k − 1)∆ + 4k

i

( ))
2

k
2

N −3/4 ∥u∥2 .

(6)

Choose 0 < α < 1/16 small enough that 2Cq α log q ≤ gρ/2 for every possible g. The first
term fits into the reduction defining Dcut . The second is at most N −1/2 ∥u∥2 for all large
d. Equation (3) proves the lemma.
Why the diagonal matters. In (6) the multiplier testing adjacency depends only on
the two indicated entries. Including a test of injectivity in this multiplier would destroy
the orthogonality used when summing over B. The separate estimate (5) permits a count
on distinct vertices at an exponentially small cost.

6 How many tuple modes have small energy?
We now prove a bound uniform even when almost all the cards are tracked. Eigenvalues
are always counted with multiplicity.
Theorem 3. For every fixed A > 0,
log #{eigenvalues of Lk at most Ak}
−→ 0.
k log N
1≤k≤N
sup

Construction. Split the d coordinates into l disjoint blocks of sizes di differing by at
most one. We will take l large but fixed before sending d to infinity. The edges split
P
accordingly, giving Lk = li=1 L(i) . Each block acts separately within parallel fibres of
size Mi = q di . Let Gi be the direct product of the full symmetric groups of these fibres.
In a Gi orbit on Xk , a fibre F containing tF tuple entries contributes a space of ordered
injections into F . The indices of those entries are fixed throughout the orbit, as are all their
Q
coordinates outside the block. The orbit has size F (Mi )tF , with (M )t = M !/(M − t)!.
Each irreducible type is a list of diagrams λF of size Mi , of local levels hF = Mi − λF1 ≤ tF
by branching.

6


Lluis Eriksson

Cutoff for interchange on the hypercube

7 Projection estimates within one block
Fix 0 < θ < 1/2. Let P (i) be the orthogonal projection onto all types with F hF ≤ θk
and B (i) = I − P (i) . These are sums of central projections for Gi . They preserve orbits,
commute with the action of Gi , and are real. No commutation is assumed between
different blocks.
P

Lemma 4. The block projections satisfy

X

L(i) ≥ bθkB (i) ,

(7)

−(1−2θ)k
|P (i) (x, y)|2 ≤ (4e)k Mi
.

(8)

y

Both projections can have nonzero entries only between tuples whose coordinates outside
block i agree.
Proof. Apply (2) in the irreducible of each fibre, using that every fibre graph is itself a
product with side length q. The operators on the different factors of a tensor representation
P
add, so their lower bounds sum to b F hF .
Write M = Mi . The squared row norm of P (i) is its diagonal entry by idempotence.
Within an orbit this is the rank divided by the size, since the group acts transitively. The
denominator satisfies
Y
(M )tF ≥ (M/e)k .
F

Indeed the geometric mean of the largest t numbers among 1, . . . , M is at least (M !)1/M ≥
M/e.
For a fixed list of diagrams, the rank is at most the square of the representation
dimension. This follows by embedding the orbit space as functions
( ) on the group that are
constant on cosets. A diagram of level h has dimension at most M
h! ≤ M h , by the same
h
entry selection as in Lemma 1. The rank per retained list is at most M 2θk . The number
PF
of choices on a fibre is at most th=0
2h ≤ 4tF , using compositions to bound partitions and
counting the empty diagram once. Multiplication gives (8). Orbit preservation proves
the support statement.
Consequence. Let H be the spectral subspace in Theorem 3. For every unit vector
f ∈ H,
X
∥B (i) f ∥2 ≤ A/(bθ).
(9)
i

This does not say that the product of the P (i) retains f . The right side may be much
larger than one. The next argument uses a bounded number of factors B (i) in addition
to the P (i) .

7


Lluis Eriksson

Cutoff for interchange on the hypercube

8 A polynomial in the projections
Lemma 5. Let Pi be any orthogonal projections on a finite real Hilbert space, Bi = I − Pi ,
and write
T (z) = (Pl + zBl ) · · · (P1 + zB1 ) =

l
X

z j Tj .

j=0

Given C > 0, choose 0 < z < 1 and r ≥ 1 such that (1 − z)C ≤ 1/4 and z r /(1 − z) ≤ 1/8.
P
For every unit vector f with i ∥Bi f ∥2 ≤ C,
⟨f,

X

z j Tj f ⟩ ≥ 1/4.

(10)

j<r

Coefficients beyond degree l are zero.
Proof. Set v0 = f and vi = (Pi + zBi )vi−1 . On the range of Pi the error is unchanged.
On the other range the error vector is a convex combination of Bi (vi−1 − f ) and −Bi f .
Thus
∥vi − f ∥2 ≤ ∥vi−1 − f ∥2 + (1 − z)∥Bi f ∥2 .
Summing yields ∥T (z)f − f ∥2 ≤ 1/4, so by polarization ⟨f, T (z)f ⟩ ≥ 3/8.
At any stage let wj be the vector coefficients of the polynomial obtained so far on f .
An additional factor replaces wj by Pi wj + Bi wj−1 with zero padding. Orthogonality
gives
)
X
X(
X
∥Pi wj + Bi wj−1 ∥2 =
∥Pi wj ∥2 + ∥Bi wj ∥2 = ∥wj ∥2 .
j

j

j

In particular j ∥Tj f ∥2 = 1. Each scalar coefficient has absolute value at most one, so
deleting degrees j ≥ r costs at most z r /(1 − z) in the inner product.
P

Apply the lemma to (9), choosing z, r from A, b, θ before choosing l. Denote the
truncated operator by T<r (z). Summing (10) in squared norm over an orthonormal basis
of H yields
X
dim H ≤ 16∥T<r (z)∥2HS ,
∥M ∥2HS =
|M (x, y)|2 .
(11)
x,y

The number of words in the truncated operator depends on l, but their number of rejected
blocks is bounded independently of l.
For clarity, let J ⊆ {1, . . . , l} and let WJ be the word in the displayed order with Bi
chosen precisely on J. The expansion used in (11) is
T<r (z) =

X

z |J| WJ .

|J|<r

The coefficient energy identity concerns sums of words of the same degree. It does not
assert pairwise orthogonality of those words. We bound the norm of the last display by a
triangle inequality only after truncation.

8


Lluis Eriksson

Cutoff for interchange on the hypercube

9 One pass through the coordinates
Proof of Theorem 3. Consider a word W from the product in Lemma 5, choosing at each
block either P (i) or B (i) . Let J be the set of indices choosing B (i) . In computing W (y, x),
any nonzero term of the matrix product must go through specific intermediate tuples.
After i moves the processed coordinates already agree with y, and the rest still agree
with x. This specifies every entry of every intermediate tuple. A repeated vertex makes
that term impossible.
end

start

y1
y1
y1
x1

y2
y2
x2
x2

y3
x3
x3
x3

Read upward. Each cell represents one
block of coordinates across all k entries.
The endpoints force both middle rows,
even for signed matrices.

Thus the entrywise square of the product is the product of the entrywise squares. For
nonnegative matrices the maximum row sum is submultiplicative. A rejected projection
has squared row norm at most one, so (8) yields
∥W ∥2HS ≤ |Xk |(4e)kl

Y

−(1−2θ)k

Mi

.

i∈J
/

In particular for |J| < r, using |Xk | ≤ N k and

i∈J di ≤ r(d/l + 1), we get

P

log∥W ∥2HS ≤ (2θ + r/l)k log N + kl log(4e) + kr log q
for every nonzero word. The triangle inequality in (11) costs a factor at most 4l after
squaring, since each weight is at most one. Dividing by k log N and letting d increase
gives an upper limit at most 2θ + r/l, uniformly over k. First take θ small, then fix r
using (9) and Lemma 5, then take l large. This proves the theorem.
Quantitative form. For d large put v = (log d/d)1/3 and take θ = v, 1 − z = bv/(4A)
and r = ⌈log(8/(1−z))/(1−z)⌉. The two conditions of Lemma 5 follow from log z ≤ z −1.
Take l = ⌈dv⌉. Then r = OA,q (dv 2 ) and r/l = OA,q (v). The same finite inequalities,
including 16 · 4l in the norm bound, give
(

)

log #{eigenvalues at most Ak} = OA,q kd2/3 (log d)1/3 .
The proof uses the Cartesian structure twice. It supplies the same comparison constant
on every fibre, and it determines the route through the successive blocks. All the
projections act on the original injection space throughout this count.

9


Lluis Eriksson

Cutoff for interchange on the hypercube

10 The heat trace at the proposed centre
Fix c and put t = tc . We show
lim sup EU Rt2 ≤ exp(a2 ).

(12)

d→∞

Small levels. On 1⊥ the modified operator of Lemma 3 satisfies
H = Tr1⊥ exp(−2tDcut ) = m exp(−2tg) + o(N −1 ) =

a2 + o(1)
.
N

(13)

Indeed, the modes above the degree cutoff have eigenvalues at least g(r + 1)/2 and
contribute at most N exp(−tg(r + 1)). In degree one there are at most (q − 1)d modes.
All those strictly above g are separated from it by a fixed positive number since
( )there
P
are finitely many factor spectra. Degrees 2 through r contribute at most j≥2 dj ((q −
1) exp(−2tg))j = O(d2 /N 2 ).
By the variational principle, eigenvalues on a compression in increasing order are at
least the corresponding eigenvalues on the containing space. Apply Lemmas 1 and 3,
with the tensor space in the former lemma as containing space. The tensor heat trace
factors. Consequently
X
1≤k≤N α

Zk (t) ≤ exp(2tN −1/2 )

X (N H)k
k≥1

k!

≤ exp(a2 ) − 1 + o(1).

Remaining levels. Write g∗ for the largest possible gap. Choose A > 4g∗ . Eigenvalues
above Ak cost at most N 2k exp(−2tAk) ≤ N −k at each level for all large d, including the
multiplicity factor in Lemma 1. For the rest Theorem 3 gives the bound
(

)

exp k log(eN/k) + o(k log N ) − 2tλk ,

λk = min spec(Lk |Wk ).

Choose 0 < δ < min(1 − α, b/(2g∗ )). For N α < k ≤ N 1−δ , Lemma 2 with ξ = α/2
bounds the exponent by (−α/2 + o(1))k log N . Above this range use (2) to bound it by
(δ − b/g∗ + o(1))k log N . Both sums tend to zero. Adding the stationary term proves
(12). All estimates here are uniform for c in compact intervals.
Where the second term enters. The normalization in (13) makes N m exp(−2tg) = a2 .
There are m slow spatial modes and N − 1 copies of the standard representation in the
regular action. For example, W1 is the standard representation, so its contribution is
exactly
Z1 (t) = (N − 1) Tr1⊥ exp(−2tD) −→ a2 .
The remaining levels supply the higher powers in the exponential. The normal limit
below proves that the upper bound is attained.

10


Lluis Eriksson

Cutoff for interchange on the hypercube

11 An observable using all slow directions
Take a real basis ψ1 , . . . , ψm of the gap eigenspace, orthonormal under uniform probability
√
on vertices. Choose each basis element from a single factor, so |ψj | ≤ q. Set
K(x, y) =

m
X

F (σ) = √

ψj (x)ψj (y),

j=1

1 X
K(x, σ(x)).
Nm x

Every row and column of K sums to zero, x,y K(x, y)2 = N 2 m, and x K(x, x) = N m.
Each card moves as a single walker. Applying the generator separately to each card’s
contribution gives
P

F (id) =

√
N m,

LF = gF,

P

EU F 2 =

EU F = 0,

N
.
N −1

(14)

For the last equality, the diagonal terms in the unscaled second moment give N −1 K 2 .
P
The remaining sum has denominator N (N − 1) and numerator K 2 , by summing
K(x, y)K(x′ , y ′ ) over x′ ̸= x, y ′ ̸= y first.
P

Define the instantaneous squared jump rate
Γ(σ) =

X (

)2

F (στe ) − F (σ) .

e∈E(G)

There are at most m active coordinates. An edge changes only
√ one coordinate, involving
at most q − 1 basis functions, so the largest jump is Oq (1/ N m). There are Oq (N m)
active edges. Consequently
∥Γ∥∞ = Oq (1),

EU Γ = 2gN/(N − 1),

VarU (Γ) = Oq (1/N ).

(15)

The mean follows by reversibility and (14). For the variance, exchanging any two cards
affects at most Oq (m) active edges incident to their positions. Each term is Oq (1/(N m)),
so the total change is Oq (1/N ). Expose a uniform permutation one position at a time.
Two possible next names give completions paired by a single exchange. Thus each
difference in the conditional expectation martingale is Oq (1/N ), proving the variance
bound by orthogonality.
Transfer to the chain. Write Xs for the current permutation. For every fixed T > 0,
(12) at the earlier time tc − T gives a bounded density norm, since the corresponding
parameter is c − gT . By contraction and Cauchy Schwarz,
sup
tc −T ≤s≤tc

Eid |Γ(Xs ) − 2g| ≤ ∥Rtc −T ∥L2 (U ) ∥Γ − 2g∥L2 (U ) −→ 0.

(16)

11


Lluis Eriksson

Cutoff for interchange on the hypercube

12 The two normal limits
Lemma 6. Under U , F converges in law to N (0, 1). Under ptc it converges to N (a, 1).
Proof. We give one argument for both initial laws U and δid . Take t = tc , u ∈ R,
ws = exp(−g(t − s)) and
h(s) = E exp(iuws F (Xs )),

0 ≤ s ≤ t.

The generator is −L. Differentiation of this finite expectation gives a time derivative and
a jump term. For an edge increment De F , the latter uses
exp(iuws De F ) − 1 = iuws De F − 12 u2 ws2 (De F )2 + Ou (ws3 |De F |3 ).
The linear terms sum to −iuws gF and cancel the derivative of the phase. The sum of
absolute cubed jumps is bounded by the largest jump times Γ. We obtain
√
h′ (s) = −gu2 ws2 h(s) + e(s),
|e(s)| ≤ 12 u2 ws2 E|Γ(Xs ) − 2g| + Ou,q (ws3 / N m).
√
The integral of |e| tends to zero. Indeed the last term integrates to Ou,q (1/ N m). On
[0, t − T ] the first term integrates to Ou,q (exp(−2gT )) by (15). The last T units give o(1)
for fixed T by (16), or directly by (15) in stationarity. Now let T increase, using the
uniform positive lower bound on g.
Variation of constants, with a propagator of modulus at most one, therefore gives
(

)

h(t) = h(0) exp − 21 u2 (1 − exp(−2gt)) + o(1).
For the identity start w0 F (id) = a exactly. For a stationary start w0 F tends to zero in
mean square by (14). These are the two asserted characteristic function limits.
Two initial
orders. For a permutation π let Fπ (σ) = F (π −1 ◦ σ), and put ρπ =
√
F (π)/ N m. Under U we have
P

EU F Fπ =

x,y K(x, y)K(x, π

N m(N − 1)

−1

(y))

=

N
ρπ .
N −1

(17)

The first identity is the centred array calculation in (14). For the second use K 2 = N K
and symmetry. Along every sequence with ρπ → ρ, the pair converges under U to a
centred Gaussian pair with unit variances and correlation ρ. Indeed every fixed linear
combination is still a gap eigenfunction with the same jump bounds up to constants. Its
squared jump rate again has variance Oq (1/N ) by the exposure argument with constants
depending on the combination. The mean of the jump rate is 2g times the variance of the
linear combination. Repeating the stationary calculation above with this factor in the
differential equation gives the normal limit of each combination, including zero variance.

12


Lluis Eriksson

Cutoff for interchange on the hypercube

13 Recovering the full profile
Let Z be standard normal, h(x) = exp(ax − a2 /2) and hM = min(h, M ). For every fixed
M > 0, (12) and Lemma 6 imply
2

lim sup EU (Rtc − hM (F ))2 ≤ ea − 2EhM (Z + a) + EhM (Z)2
d

= E(h(Z) − hM (Z))2 .
Indeed the cross term uses expectation under the chain, and h is the likelihood ratio of
the two limiting normals. The right side tends to zero as M increases. Testing bounded
Lipschitz functions and then sending M to infinity gives the claimed weak limit of Rtc .
Lower semicontinuity of the second moment and (12) give convergence of that moment
2
to ea . Bounded second moments ensure uniform integrability of both |Rtc − 1| and
Rtc log Rtc , giving
lim∥ptc − U ∥TV = 12 E|h(Z) − 1| = 2Φ(a/2) − 1,
d

Eh(Z) log h(Z) = a2 /2.

The two normals cross at a/2. This proves optimality of the event in Section 1.
Monotonicity and continuity of the strictly decreasing profile give the mixing time
by inversion. On the cube g = 2, m = d, and the coordinate signs give exactly the
statistic in Theorem 1.
Discrete steps. Put B = 2|E(G)|, j = ⌊Btc ⌋, s = j/B. The lazy transition is I − L/B.
Its spectrum lies in [0, 1] since each edge contributes operator norm two. For 0 ≤ x ≤ B
we have
⎧
⎨(s/B)x2 e−x , x ≤ B/2,
0 ≤ e−sx − (1 − x/B)j ≤ e−(s−1)x −B/2
⎩e
,
x > B/2.
Use − log(1 − u) − u ≤ u2 for 0 ≤ u ≤ 1/2. The factor after the exponential is uniformly
o(1), since B ≍q N d and s = Oq (d). Replacing s by tc in the continuous multiplier costs
at most e−(s−1)x xe−x /B. By the constant diagonal argument of (1), the squared density
difference in L2 (U ) is the sum of squared multiplier differences with multiplicity. It is
o(1) by (12) at s − 1. All conclusions transfer, proving Theorem 2.
□
Numerical scale. At c = 0 the limiting total variation and squared density error lie in
the following open intervals,
0.382924922548 < 2Φ(1/2) − 1 < 0.382924922549,
1.718281828459 < e − 1 < 1.718281828460.
q

R 1/2

For the first enclosure, square the positive quantity 2/π 0 exp(−x2 /2) dx. Use 15 and
16 terms of the integrated alternating series and of each arctangent series in Machin’s
formula π = 16 arctan(1/5) − 4 arctan(1/239). For the second, sum through 1/20! and
bound the remaining tail by 2/21!.

13


Lluis Eriksson

Cutoff for interchange on the hypercube

14 The transition probabilities at twice the centre
A stronger pointwise conclusion follows from the same estimates. This section uses
continuous time. Keep c fixed and write t = tc .
Theorem 4. Uniformly over permutations π on any of the products of Theorem 2,
R2t (π) = exp(a2 ρπ ) + o(1),

ρπ =

1 X
K(x, π(x)).
Nm x

In particular on the cube
ρπ = 1 −

2 X
distHam (x, π(x)).
Nd x

Proof. By the semigroup law, symmetry and relabelling,
[

]

R2t (π) = EU Rt (σ)Rt (π −1 ◦ σ) .
Replace the factors by hM (F ) and hM (Fπ ) respectively. The absolute error is at most
(

)

∥Rt − hM (F )∥L2 (U ) ∥Rt ∥L2 (U ) + ∥hM (F )∥L2 (U ) .
Its upper limit tends to zero as M increases by Section 13, uniformly in π. By (17),
|ρπ | ≤ 1. Pass to a subsequence on which ρπ → ρ. For fixed M the truncated expectation
converges to EhM (Z1 )hM (Z2 ) for the Gaussian pair of Section 12. Letting M increase
gives
E exp(a(Z1 + Z2 ) − a2 ) = exp(a2 ρ).
Every sequence has such a subsequence, proving uniformity.
Separation on Hamming graphs. For Kq□d the contribution to K from a coordinate
is q1xi =yi − 1. Thus the minimum of ρπ is −1/(q − 1), attained by cyclically advancing
every coordinate. The maximum is one at the identity. It follows that
(

)

1 − min R2t (π) −→ 1 − exp −a2 /(q − 1) ,
π

max
|R2t (π) − 1| −→ exp(a2 ) − 1.
π
In particular the separation profile on the cube is attained in the limit by the antipodal
permutation. At c = 0, the cube limit 1 − 1/e lies between 0.632120558828 and
0.632120558829 by the bounds in Section 13. The uniform estimate applies even to
sequences of individual permutations whose probabilities are of order 1/N !.

14


Lluis Eriksson

Cutoff for interchange on the hypercube

15 Consequences and finite checks
Multiplicity can change the centre. On the Hamming graph Kq□d we have g = q
and m = d(q − 1). For a different example, take j ≥ 1 path factors on three vertices and
d − j triangle factors. A path has spectrum 0, 1, 3 and a triangle has spectrum 0, 3, 3.
Thus g = 1 throughout this family while m = j. Varying j from one to d delays the
centre by (log d)/2 with the same volume and gap.
Two starting orders on the cube. For the identity and the antipodal order the
statistics in Section 12 are exactly F and −F . By the truncated likelihood approximation
the total variation distance between their laws at tc tends to 12 E|h(Z)−h(−Z)| = 2Φ(a)−1.
Thus the same observation separates these two starting orders and distinguishes each one
from equilibrium.
A finite trace. For an exact check on the three dimensional cube take four steps of
the discrete chain. With common denominator 244 = 331776, the regular trace and the
tuple (trace
) restricted to Wk give the following numerators. The latter is multiplied by at
most k8 in Lemma 1.
Level

Regular

Tuple

Copy bound

0
1
2
3
4
5
6
7

331776
9014208
86271168
353309184
571798272
239873856
8030016
0

331776
1287744
4216896
11196288
21826560
21555072
2578176
0

1
8
28
56
70
56
28
8

The regular column sums to 40320 · 31464. Direct path counting gives return probability
31464/331776. The columns use the Frobenius character formula with cycle counts from
the walk and the branching recursion for dimensions. As further checks, enumerating all
40320 permutations gives EU F 2 = 8/7, EU Γ = 32/7 and VarU (Γ) = 1216/735.
A test of orthogonality. On the same cube number vertices by binary value. Use the
point mass at (0, 1, 2) and let P retain degrees zero and one. For adjacency of the first
two entries the mixed inner product between the pieces Q1 Q2 P3 u and Q1 Q2 Q3 u is zero.
Restricting that inner product to injective triples changes it to 1/256. The sum of their
squared norms on x1 = x2 is 1/32. These rational values illustrate why (5) is needed.

15


Lluis Eriksson

Cutoff for interchange on the hypercube

16 Verification and scope
The exact calculations accompanying the proof also check the dimension and content
inequalities on 7337 nonempty diagrams of size at most 24. For block orbit averages and
their complementary projections they check 94976 routes on ordered pairs and triples of
cube vertices. A separate example uses 32 projections on the plane with different rational
slopes.
24
For the comparison in Section
( 5,)take d = 1024, q = 2, r = 64 and k = 2 . With the
P
1024
exact diagonal p = 2−1024 64
, the coefficient 2C2 log k is 48, below g(r +1)/2 = 65.
j=0
j
The other coefficient in (6), using p in place of its asymptotic upper bound, satisfies

(

( ))

4k(k − 1)d + 4k

2

k
2

p < 2−512 .

This is a finite check of the absorption with the actual projector diagonal. The asymptotic
proof chooses its own ρ and α.
The companion Lean development proves a rational version of Lemma 5 with explicit
hypotheses on squared distances, the two complementary maps and a scalar probe. It also
proves uniqueness of the intermediate state and the product bound for squared row sums
on a finite list with injective coordinate encoding. The representation theory, product
estimates, real Hilbert space application and limit theorems are proved in the text. No
finite computation is an assumption of the proof.

References
[1] American Institute of Mathematics. Markov chain mixing times, 2016. Section 4, Problem
4.2, Interchange process on the hypercube.
[2] D. B. Wilson. Mixing times of lozenge tiling and card shuffling Markov chains. Annals of
Applied Probability 14 (2004), 274 to 325. Section 9.1. arXiv math/0102193.
[3] J. Hermon and J. Salez. The interchange process on high dimensional products. Annals of
Applied Probability 31 (2021), 84 to 98. arXiv 1905.02146, version 2.
[4] J. P. Chen and R. Marinho. Cutoffs for exclusion and interchange processes on finite graphs.
arXiv 2010.16227, withdrawn in December 2020.
[5] B. E. Sagan. The Symmetric Group. Second edition, Springer, 2001. Chapters 2 and 4.
[6] A. Okounkov and A. Vershik. A new approach to representation theory of symmetric groups.
Selecta Mathematica 2 (1996), 581 to 605. Preprint.
[7] P. Caputo, T. M. Liggett and T. Richthammer. Proof of Aldous’ spectral gap conjecture.
Journal of the American Mathematical Society 23 (2010), 831 to 851. arXiv 0906.1238.
[8] J. Hermon, G. Kozma and J. Salez. Universality of cutoff for the exclusion process. arXiv
2609.31187, version 2, 2026.
[9] G. Alon. Spectral comparison on Specht modules and mixing of the interchange process.
arXiv 2610.22151, version 1, 2026.

16
