# When the optimal face loses the communities

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7ZFAEERXBF92E92W/](https://airr.science/papers/ARR-2026-7ZFAEERXBF92E92W/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7ZFAEERXBF92E92W/ARR-2026-7ZFAEERXBF92E92W-v1.pdf](https://airr.science/papers/ARR-2026-7ZFAEERXBF92E92W/ARR-2026-7ZFAEERXBF92E92W-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7ZFAEERXBF92E92W` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave151
- **AIRR-RATING-1.4 Screening:** 6.20/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267zfaeerxbf92e92w.v1](https://n2t.net/ark:/77985/a1arr20267zfaeerxbf92e92w.v1)

## How to Cite

> Lluis Eriksson (2026). When the optimal face loses the communities. AIRR.SCIENCE, ARR-2026-7ZFAEERXBF92E92W (v1). https://airr.science/papers/ARR-2026-7ZFAEERXBF92E92W/

```bibtex
@article{arr_2026_7zfaeerxbf92e92w,
  author  = {Lluis Eriksson},
  title   = {{When the optimal face loses the communities}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7ZFAEERXBF92E92W (v1)},
  url     = {https://airr.science/papers/ARR-2026-7ZFAEERXBF92E92W/},
}
```

## Abstract

Consider the symmetric stochastic block model with two communities and mean degree 1<d< 4. For every fixed cross probability parameter b with 0<b<d, the entire optimal face and value of the standard bisection semidefinite program have asymptotically the same law in total variation as in the homogeneous random graph. This holds jointly with the centred adjacency relaxation. This failure persists above the threshold for efficient recovery. The usual principal eigenvector rounding has zero limiting overlap for every rule that selects an exact optimizer from the graph. The loss of information has a sharp endpoint. At edge probability c/n^2 between communities, the limiting total variation distance is (c ^2/4), where is the survival probability of a Poisson branching process of mean d. The optimal expected absolute overlap from the faces is times this distance. Above 4, sufficiently small fixed positive mixing between communities gives a linear value gap and positive matrix overlap. We compare in total variation the list of component sizes together with the edge count, pooling the large components first. Differentiating along a path of models leaves signed sums over components. Independent edge choices smooth the resulting shifts, even with these random weights. We also compute the mutual information per vertex. It stays positive at fixed positive signal throughout the region where the faces have no testing power. center tikzpicture[x=1cm,y=1cm] (0,0) rectangle (15.5,4.0); (7.75,0.42) to (7.75,3.55); in 2.55,10.3 (,2.1) circle (0.82); (+2.55,2.1) circle (0.82); at (,2.1) C_+; at (+2.55,2.1) C_; (11.12,2.1) to (12.03,2.1); at (3.825,3.48) Two large components; at (11.575,3.48) One large component; at (3.825,0.62) w= (c ^2/4); at (11.575,0.62) 1 w; tikzpicture 15.45cm At cross probability c/n^2, the two class giants each occupy a fraction /2 in the limit. Below 4, one

## Full Text

AIRR.SCIENCE · ARR-2026-7ZFAEERXBF92E92W v1 [Mathematics] 19 Dec 2026

PROBABILITY

STATISTICAL INFERENCE

When the optimal face loses
the communities
Lluis Eriksson
Abstract. Consider the symmetric stochastic block model with two communities and
mean degree 1 < d < log 4. For every fixed cross probability parameter b with 0 < b < d,
the entire optimal face and value of the standard bisection semidefinite program have
asymptotically the same law in total variation as in the homogeneous random graph.
This holds jointly with the centred adjacency relaxation. This failure persists above the
threshold for efficient recovery. The usual principal eigenvector rounding has zero limiting
overlap for every rule that selects an exact optimizer from the graph.
The loss of information has a sharp endpoint. At edge probability c/n2 between
communities, the limiting total variation distance is exp(−cρ2 /4), where ρ is the survival
probability of a Poisson branching process of mean d. The optimal expected absolute
overlap from the faces is ρ times this distance. Above log 4, sufficiently small fixed positive
mixing between communities gives a linear value gap and positive matrix overlap.
We compare in total variation the list of component sizes together with the edge count,
pooling the large components first. Differentiating along a path of models leaves signed
sums over components. Independent edge choices smooth the resulting shifts, even with
these random weights. We also compute the mutual information per vertex. It stays
positive at fixed positive signal throughout the region where the faces have no testing
power.

Two large components

C+

C−

Pr −→ w = exp(−cρ2 /4)

One large component

C+

C−

Pr −→ 1 − w

At cross probability c/n2 , the two class giants each occupy a fraction ρ/2 in the limit. Below
log 4, one edge between them forces equal vectors at saturation.

Question. Problem 2.4 of the 2017 AIM list on the block model [1] asks whether the
SDP can miss the information theoretic threshold even for two symmetric groups. We give
an affirmative answer for the two standard programs on the full graph.


Lluis Eriksson

When the optimal face loses the communities

1 The statistical experiment
Let n be even. Take signs σi independently fair, or uniform subject to
the signs, edges are independent, with probabilities
pij =

d + tσi σj
,
n

0 ≤ t ≤ d,

a = d + t,

∑

i σi = 0. Given

b = d − t.

(1)

The null model has t = 0. For fixed d the mean degree tends to d. We work with fixed
d > 1 unless a sequence is specified. Write m for the edge count, A for adjacency, 1 for
the vector of ones and Cn for real positive semidefinite matrices with unit diagonal.
Two programs. In the notation of Javanmard, Montanari and Ricci Tersenghi [2,
equations (10) and (11)] and Montanari and Sen [3], consider
H=

max

X∈Cn , X1=0

⟨A, X⟩ ,

⟨

(2)
⟩

P = max A − (d/n)11T , X .

(3)

X∈Cn

We double the unordered edge objective in H. Brackets denote the entrywise inner product.
The observation F consists of both values and both full sets of maximizing matrices. The
vertex names remain. A test of F sees neither the input A nor any dual multipliers. The
observation takes finitely many possible values at fixed n.
Measure recovery by ov(y) = |σ T y|/n for signs y and by R(X) = σ T Xσ/n2 for a matrix.
Principal signs are entrywise signs of a top eigenvector, with a common fixed convention
at zero. Put
ρ = ρ(d) > 0,

1 − ρ = e−dρ ,

dc = log 4,

ρ(dc ) = 1/2.

Write ∆(F ) for total variation from the null law at the same d, with convention
supB |Pt (B) − P0 (B)|. Write V (F ) = supy Et ov(y(F )), allowing independent randomness.
We use oP (1) for a term tending to zero in probability. Events of high probability have
probability tending to one.

2 The loss and its endpoints
Theorem 1. Suppose 1 < d < dc and nb → c ∈ [0, ∞]. Set w = exp(−cρ2 /4), with w = 0
at infinity. Then
∆(F ) −→ w,
V (F ) −→ ρw.
(4)
Either program alone gives the same limits. The second limit also holds for the best
expected overlap from a principal sign of an exact optimizer, even allowing choices based on
the input graph. For c = ∞ every such sequence of choices has overlap oP (1). For c = ∞,
R(X) = oP (1) for any graph based selection of an exact optimizer. These quantifiers allow
arbitrary computation and independent randomness. They exclude inspecting the true
signs to choose among optima.

2


Lluis Eriksson

When the optimal face loses the communities

Theorem 2. For fixed 0 < b < d and 1 < d ≤ dc , every graph based sequence of feasible
matrices within oP (n) of either optimum has R(X) = oP (1). If d > dc , there exist b0 , η > 0
depending only on d such that at each fixed 0 < b < b0 both values exceed a deterministic
testing threshold by ηn with high probability, and under the null both fall below it by ηn
with high probability. Every such sequence of approximate optimizers satisfies R(X) ≥ η
with high probability under the alternative. In fact for each ε > 0 the lower bound may
be taken to be 2ρ − 1 − ε by decreasing b0 .
√
At the degree boundary. For dn = dc + z/ n with fixed z and nb → ∞, the probability
that both programs attain 2m tends to Φ(−z/2), where Φ is the standard normal
distribution function. In this window
lim sup ∆(F ) ≤ Φ(z/2).

(5)

This precludes consistent testing. Theorem 2 gives the sharp degree boundary for the
existence of a fixed positive b with matrix recovery. We do not determine the full curve of
thresholds above it.

3 Comparison with the reconstruction threshold
√
√
For fixed 0 < b < d − d, the signal λ = t/ d exceeds one. Theorems 3 and 4 of
Bordenave, Lelarge and Massoulié [4] separate the two models by the second eigenvalue in
modulus of the nonbacktracking matrix. Their Theorem 5 gives positive overlap with high
probability, allowing the two global signs. Indeed the mean matrix has positive entries,
constant row sum d, and simple eigenvalues d, t. Their type frequency error condition
holds for balanced signs and with high probability for independent signs. The statements
for deterministic type sequences apply by conditioning, or by taking a worst sequence with
frequency error at most n−1/3 .
A specific gap. Take a = 31/12, b = 1/12. Then
d = 4/3 < log 4,

t = 5/4,

λ2 = 75/64 > (51/50)2 .

The degree inequality follows from the first two terms of log 4 = 4 j≥0 3−(2j+1) /(2j + 1).
Thus the prediction of a threshold within two percent of one for all d [2, pages 8 and 9]
fails for the literal program and rounding on the full graph. The simulation points in their
Figure 3 were at d = 2, 5, 10, outside our negative range. We make no inference about
those points or about the asymptotic expansion for large d.
∑

What was known. Abbe [5, Lemma 3] already explained why a giant occupying less than
half the graph defeats minimum bisection. The elementary obstruction for the relaxation
below is closely related. Our main claim is stronger. Even a test using every optimal
matrix and the values loses all advantage in the interior, and the precise amount it retains
at the endpoint is given by (4). The large degree guarantees in [3, Theorem 3] and [6,
Theorem 2.5] concern a different range. Our results are specific to (2) and (3). They
leave open what one can gain by restricting to a core, changing the constraints or using
additional data from a solver.
3


Lluis Eriksson

When the optimal face loses the communities

4 What equality in the program reveals
Write Xij = ⟨ui , uj ⟩ for unit vectors and put
D(u) =

∑

∥ui − uj ∥2 ,

B(u) =

{i,j}∈E

∑

ui .

i

The losses from 2m are D subject to B = 0 and D + dB 2 /n. Hence both values attain
2m exactly when the component sizes are lengths of vectors summing to zero. This is
equivalent to the largest size being at most n/2. Indeed for lengths of total s and maximum
l the possible planar resultant lengths fill [max(0, 2l − s), s]. Induct by appending a length
r. Continuity on the connected space of angles gives an interval, whose lower endpoint is
the distance from r to the old interval.
At equality the two optimal faces coincide. They consist of all centred Gram matrices
constant on each component in the sense that ui = uj there. Thus they and the values are
functions of the partition into components and m. Every eigenvector of positive eigenvalue
is constant on components, since the corresponding rows of X agree. A principal eigenvalue
is positive by the trace.
Reading the partition back. Suppose some designated components have total size at
most (1/2 − ε)n, all others have size o(n) and there are linearly many isolated vertices
outside the designated set. For all large n, any two distinct components can be forced
to opposite signs in a balanced assignment constant on components. Assign these two
first, then all remaining designated components arbitrarily. Neither side yet exceeds n/2.
Assign remaining components of size at least two to the lighter side. No step overfills it,
since the unassigned isolates outnumber twice the size of any remaining component. Use
the isolates to finish.
For each such assignment y the matrix yy T is optimal and has principal sign ±y.
Consequently i, j are together precisely when Xij = 1 throughout the face. One may also
choose a rank one optimum separating any two designated components using the face
alone.

5 A comparison of component laws
Set h = ⌈n1/3 ⌉. Pool all components of size at least h into a single block U , omitted if
empty. Call these components large and all others small. Write Nk for the number of
components of size k < h, and set
T = (m, N1 , . . . , Nh−1 ).
Knowing n gives |U | from T . Conditional on T , the pooled partition is uniform with those
sizes by permutation invariance. This remains true on conditioning on any permutation
invariant event, with permutations acting on signs and graph together.

4


Lluis Eriksson

When the optimal face loses the communities

Theorem 3. For d in any compact interval I ⊂ (1, ∞) and 0 ≤ t ≤ d, there is γ > 0
depending only on I such that
∥Lt (T ) − L0 (T )∥TV = O(n−γ ).

(6)

The same holds jointly with the named pooled partition. The bound allows b = 0, when
pooling is essential.
Why take total variation? A weak limit of the fluctuations need not control a test based
on the parity of a count or on rare component sizes. For comparison, [7] gives Gaussian
fluctuation results for microscopic counts and giant statistics, and [8] studies type counts
in the giant. Our test functions may vary arbitrarily with n. We keep m because the SDP
value conveys it at equality.
Proof plan. Differentiate the expectation of an arbitrary bounded function of T with
respect to t. The effect of adding an edge is determined by component sizes and whether
the endpoints are together. Grouping these changes first reduces the total absolute weight
from order n to bounded order in expectation. We then show that each of the remaining
translations has small weighted effect. It suffices to smooth two kinds of changes, an extra
edge inside U and the attachment of a small component to U .
All constants through the proof of (6) may depend on I. They are uniform over the two
sign laws. Letters C, κ denote positive constants that can change between estimates.

6 Component estimates
Let M = i σi . Work first at fixed signs with |M | ≤ n2/3 , whose complement has
exponentially small probability in n1/3 . The row sums of edge probabilities are d+O(n−1/3 ).
For any vertex i with component C(i) and 1 ≤ k < h,
∑

P(|C(i)| = k | σ) ≤ Ce−κk .

(7)

This remains true with one edge forbidden, or after changing one sign. In fact for a set of
size k the probability of no outgoing edge is at most exp{−dk + O(kn−1/3 + k 2 /n)}. Sum
over rooted spanning trees of sets containing i. With i fixed at position one, each of k k−2
labelled trees gives weight at most (d + O(n−1/3 ))k−1 by dropping injectivity and summing
leaves first. Divide by (k − 1)! for the labellings. Stirling’s bound and log d + 1 − d < 0
give (7), with k = 1 immediate.
Mass in large components. Uniformly over these signs,
|U |/n = ρ(d) + oP (1),

N1 /n = e−d + oP (1).

(8)

For fixed k, exploration up to k vertices gives a Poisson branching process of mean d in
the limit. At each step the sum of fresh Bernoulli means differs from d by O(n−1/3 + k/n)
and their squared means sum to O(1/n). Coupling each trial to a Poisson of its mean
proves the assertion since each mismatch costs O(p2ij ). Equation (7) permits summation,
giving (8) in conditional mean by the extinction equation.
5


Lluis Eriksson

When the optimal face loses the communities

For concentration, changing one edge changes the count of vertices in components of size
k by at most 2k. Resampling that edge changes its value with probability O(1/n). The
Efron and Stein variance inequality for independent resampling gives variance O(nk 2 ).
For |U | the same proof gives O(nh2 ), since fewer than 2h vertices can join the pool in one
insertion. Thus deviations by a fixed fraction of n in (8) have probability O(n−1/3 ).

7 Cancellation from signed component counts
∑

For a component C write sC = i∈C σi . Let Sk =
over the signs and the graph we have
√
∥Sk ∥4 ≤ C ne−κk ,

∑

|C|=k sC , S⋆ =

√
∥S⋆ ∥4 ≤ C n.

∑

i∈U σi . With norms

(9)

Here and below the exponent can decrease between bounds.
Second moment. For fixed typical signs the conditional variance of Sk is at most
Cnk 2 e−κk . In resampling a pair, first delete its edge. For the statistic to change, one of
the endpoints must then be in a component of size k or in one of size between k/2 and k
that participates in a merger of total size k. Use (7) with that edge forbidden and the
independent resampling probability.
The conditional mean vanishes for balanced signs by symmetry. Flipping one sign changes
that mean by at most Cke−κk . The sign itself contributes at most twice the bound in (7).
To change incident probabilities one at a time, the same endpoint argument applies with
total change of probabilities O(1). The tree proof of (7) continues to apply at intermediate
steps. For the exceptional row of the flipped vertex, change incident probabilities in
alternating order of neighbour signs, exhausting the smaller class first. Its row sum then
stays within O(n−1/3 ) of d. All other rows change by O(1/n). Balancing with |M |/2 flips
√
and using EM 2 ≤ n proves ∥Sk ∥2 ≤ C ne−κk .
Higher moments. The conditional edge exposure martingale has jumps bounded by 2k
and total conditional variance bounded by Cnk 2 , since each jump is a centred Bernoulli
times a predictable difference of size at most 2k. The exponential martingale bound
gives tails 2 exp{−c min(x2 /(nk 2 ), x/k)} about the mean. Indeed for |θ| ≤ 1/(2k) each
conditional exponential moment is at most the exponential of twice θ2 times the conditional
variance, by Taylor expansion. Multiply and optimize.
√
√
Integrating gives ∥Sk ∥6 ≤ Ck n, using the preceding mean bound and ∥M ∥6 = O( n).
In both moment estimates the atypical signs cost at most a polynomial times exp(−cn1/3 ),
absorbable since k < h. Interpolate between the second and sixth norms and sum using
∑
S⋆ = M − k Sk . This proves (9).
We also use
∥k 2 Nk ∥2 ≤ Cne−κk .

(10)

Indeed kNk ≤ n and EkNk ≤ Cne−κk by (7). These estimates in particular exclude any
size in [h/2, h) with probability of exception smaller than every inverse polynomial.
6


Lluis Eriksson

When the optimal face loses the communities

8 An exact derivative on the lattice
For any |f | ≤ 1 on Zh , conditioning each pair absent in turn gives
[
]
∑
d
Ef (T ) = E
cij f (T (G + ij)) − f (T ) ,
dt
{i,j}∈E
/

(11)

where the sum uses distinct vertices and
cij =

σi σj
= ασi σj + β,
n − d − tσi σj

(α, β) =

(n − d, t)
.
(n − d)2 − t2

Indeed cij (1 − pij ) = ∂t pij . This also works at vanishing cross probability. The subtraction
of occupied edges below is important for this Bernoulli formula.
Use basis vectors ek with e0 for the edge count. The shifts are v0 = e0 within a block,
vk = e0 − ek between size k and U , and for distinct small components of sizes i, j,
vij = e0 − ei − ej + 1{i+j<h} ei+j .

(12)

The last term is omitted when i + j ≥ h. This convention counts a newly large component
as part of the pool.

9 The cost of each translation
For i < h, i ≥ 1, put Li = iNi and Qi = |C|=i s2C . Put L⋆ = |U |. Write ∇v f (x) =
f (x + v) − f (x). The total weights in (11) multiplying ∇v f (T ) are
∑

W0 = α2 (S⋆2 +

∑
∑
β
2
i iLi − n) −
{x,y}∈E cxy ,
i Qi − n) + 2 (L⋆ +

∑

Wi = αSi S⋆ + βLi L⋆ ,
Wij = αSi Sj + βLi Lj

(i < j),

Wii = α2 (Si2 − Qi ) + β2 (L2i − iLi ).
For example, squaring Si pairs all signs in the class. Removing Qi leaves ordered pairs
in different components of that size. Every occupied edge lies inside a block. Since
α = O(1/n), β = O(1/n2 ), Qi ≤ iLi and ∥m∥2 = O(n), (9) and (10) give
∥W0 ∥2 ≤ C,

∥Wi ∥2 ≤ Ce−κi ,

∥Wij ∥2 ≤ Ce−κ(i+j)

(i ≤ j).

(13)

For the product of ordinary counts use the smaller of the two bounds obtained by replacing
one factor by n.
Retain only indices at most K = ⌊δ log n⌋, with δ > 0 small and fixed. The discarded
expectation is O(e−κK ). Now vij = vi + vj − vi+j , so telescoping reduces the problem to
bounding
|EW ∇v f (T )|,
v = v0 or vk , k ≤ 2K,
(14)
for any retained weight W , with arbitrary translates of f . In particular, the weight stays
evaluated at the original graph even for a backward step.
7


Lluis Eriksson

When the optimal face loses the communities

10 Smoothing in the presence of a random weight
Here is a useful elementary estimate. Reveal information leaving r independent Bernoulli
trials Xj of a common conditional probability p ∈ (0, 1), with all other data fixed. Suppose
∑
T = T0 + vY for Y = Xj . Define
A0 =

r−Y
,
r(1 − p)

A1 =

Y
.
rp

Let W j,0 be the weight with trial j set to zero. Conditioning on all trials except j yields
the exact identity
[
]
1 ∑
j,0
Xj W f (T ) .
(15)
E[A0 W f (T + v)] = E
rp j
Expectations here are conditional. This is the change of measure that a comparison of the
two unweighted binomial masses would miss.
Suppose on a reveal event B we have rp(1 − p) ≥ nξ and |W j,0 − W | ≤ D whenever Xj = 1.
The bound D can depend on the trials. Subtract (15) from the first term in the difference
in (14) and add it to the second. Returning to joint expectations, the result is at most
q

2n−ξ/2 ∥W ∥2 + 2∥1B D∥2 + 2∥W ∥2 P(B c ).

(16)

Indeed both Ai have conditional mean one and variance at most n−ξ on B, and the weight
replacement costs at most E[1B A1 D]. Use Cauchy and Schwarz for these three terms and
bound the original difference directly on B c .
Exposing the trials. Fix 0 < θ < 1 so θ inf I > 1. First expose a graph J with probabilities
θpij . For missing edges use independent trials of probabilities (1 − θ)pij /(1 − θpij ). Let U0
be the pool in J. With probability 1 − O(n−1/3 ) it contains at least νn positive vertices
for some fixed ν > 0, by (8) and (9) at parameters (θd, θt).
The shift v0 . Reserve all missing pairs among the positive vertices of U0 . With the
preceding probability there are Ω(n2 ) of them, since J has O(n) edges except with
exponentially small probability by a binomial tail. Expose all other trials. Here p ≍ 1/n
and each success increases just m, since its endpoints already belong to the pool. Reversing
it changes only W0 among our weights and costs O(1/n).
The shift vk . Include the signs in the initial reveal. Take a set of ⌊νn⌋ positive vertices
in U0 , using vertex order. For every isolated path component of J of size k with all signs
positive, reserve the edges from one specified endpoint to that set. A singleton counts as a
path. Reveal all other trials. Keep paths still isolated with no extra edges. Reveal the
reserved trials of discarded paths. For each kept path reveal whether it has at least two
reserved successes, and if so reveal them all. For the others leave a binary choice between
zero and one, sampling a uniform prospective destination independently even in the zero
case.
These trials remain conditionally independent. Their common odds are ⌊νn⌋q/(1 − q),
where q ≍ 1/n is the second stage probability for equal signs. These odds are bounded
8


Lluis Eriksson

When the optimal face loses the communities

above and below by positive constants. A success absorbs exactly one path and realizes
vk . No other small component can change.
How many choices remain? A lower bound on the number, whenever the target set
exists, is the count Z of positive path components of size k present already in J and still
isolated paths with the same edges in the final graph. This lower bound is used only to
estimate the probability of a bad reveal. We never condition the remaining trials on Z.
For typical signs, E[Z | σ] ≥ ne−Ck . Indeed there are at least (n/4)k /2 candidate paths
for k ≤ 2K. Their specified edges have first stage probabilities at least c/n and the cost
of excluding all other incident edges in the final graph is at least e−Ck .
Different candidates meeting at a vertex are incompatible. For disjoint candidates the
ratio of joint to product probability is at most exp(Ck 2 /n), by the edges excluded twice.
Thus
Var(Z | σ) ≤ E[Z | σ] + O(k 2 /n)E[Z | σ]2 .
Choose δ so that the mean is at least n4/5 throughout. Consequently r ≥ n2/3 except with
probability O(n−1/3 ), including all initial exceptions. The good reveal in (16) uses only the
target availability and the actual number of trials left. Both constructions allow ξ = 1/2
for large n.
Checking the weight change. Undoing the attachment of one path changes each
affected S and L by at most k, each affected diagonal sum by at most k 2 , and the occupied
correction by O(1/n). For every retained weight one may take on the good reveal
(

))

C 2
∑
D=
k + k + k |S⋆ | + i<h |Si |
n
(

.

This follows by expanding the products in Section 9, using Li ≤ n and the smaller
coefficient β for unsigned products. The sums on the right are evaluated on the actual
√
graph. By (9), ∥D∥2 = O((log n)2 / n). In particular no independence of the weight and
the count of attached paths was used.
Applying (16) to each term now bounds (11) in absolute value by
C(1 + K)2 n−1/6 + Ce−κK .
Integration from zero to t proves (6) for some γ > 0. The lifting from sizes to a named
partition is the same random permutation in both laws. This completes Theorem 3. □
Why the edge count matters. For a pair of components adding an edge changes the
size histogram and m together. Formula (12) telescopes with exactly one net edge. A test
seeing m could in principle detect a shift invisible in the marginal law of the sizes alone.

11 When the pool contains two components
For d tending to any fixed limit above one, we give the required unpooling argument.
All limiting ρ in this section are evaluated at that limit. The largest small component is
O(log n) with high probability by (7).
9


Lluis Eriksson

When the optimal face loses the communities

One component when nb → ∞. Expose J as in Section 10, with θ sufficiently close to
one. It has at most n/h large components, but we need a bounded number. To see the
required strengthening, the proof of (7) works up to k ≤ α0 n for some fixed small α0 > 0.
The extra cost O(k 2 /n) in the exponent is absorbed by taking α0 small. The bound can
be taken uniform over θ near one. Thus all components reaching h in either graph have
size at least α0 n with high probability. Every two such components of J receive a joining
edge with failure probability at most exp{−(1 − θ)α02 nb}. By (8) and continuity choose θ
so the increase in pooled fraction is less than α0 /2 with high probability. This leaves no
room for a second large component.
A bounded number of cross edges. If nb → c < ∞, first expose the two graphs within
classes. Their orders are n/2 + oP (n) and their mean degrees tend to d in the limit. The
previous one component proof applied to each homogeneous graph gives giants C+ , C− of
sizes (ρ/2 + oP (1))n each, all other sizes O(log n) with high probability. The homogeneous
case needs no parity restriction as its edges ignore signs. Now add the cross edges. Their
count is tight, and given the count they are uniform without replacement across classes.
The chance a small component meets two of them is o(1) by the size bound, first restricting
to a fixed bounded count and then removing that restriction.
Thus up to an event of probability o(1) the two giants are separate precisely when there is
no edge directly between them, an event of conditional probability
(1 − b/n)|C+ ||C− | −→ exp(−cρ2 /4) = w

in probability.

12 What the edge count can tell about a merger
Let J1 be the event of a single large component. In the case nb → c < ∞ we claim
uniformly over |f | ≤ 1 that
Et [1J1 f (T )] = (1 − w)Et f (T ) + o(1).

(17)

The preceding conditional probability alone does not prove (17), since the joining edges
are counted by m.
Keep a source of independent edges. Split the graph inside the positive class into
two stages as before, with θd > 1 in the limit. With high probability the first stage has a
unique giant of size at least νn for some ν > 0. Reserve every missing edge within this
giant for the second stage. Reveal all other within class edges. The reserved outcomes
cannot alter any within class component. Use the event that the two class giants are
unique above h, the positive one contains the initial giant, and there are at least ν 2 n2 /4
reserved trials. This event is measurable at the reveal and has probability tending to one.
The number of reserved successes is binomial with variance of order n.
Reveal all cross edges except those in C+ × C− . Let Z count the latter ones and let T ′
omit them. Given the reveal, Z is independent of the reserved binomial and T = T ′ + Ze0 .
Conditional on Z, deleting this shift in any bounded test changes its conditional expectation
10


Lluis Eriksson

When the optimal face loses the communities

√
by at most CZ/ n. Indeed apply (15) with weight one to the reserved binomial, then
telescope. As EZ = O(1) the cost is o(1) even with the factor 1{Z>0} present.
Replace J1 by {Z > 0} at cost o(1) and use T ′ in both expectations. Now the conditional
probability of {Z > 0} can be replaced in mean by 1 − w, proving (17). For nb → ∞
equation (17) follows with w = 0 from Section 11.
Lifting the comparison. By permutation invariance, (17) also holds when the test
receives the named pooled partition. The vertex order used to construct independent trials
has no role in the definition of the final statistic.

13 Testing from the optimal faces
Assume 1 < d < dc . With probability tending to one the pool has total size below
(1/2 − ε)n for some ε > 0 and there are linearly many isolates. Thus Section 4 applies with
all large components designated. Let F ∗ denote the faces and values constructed as in
Section 4 using the pooled partition and m, defining the statistic arbitrarily if the balance
condition fails. Under the null F = F ∗ with high probability. Under the alternative this
equality holds on J1 up to an event of probability o(1).
For any measurable set B, equations (6) and (17) give uniformly
Pt (F ∈ B, J1 ) = (1 − w)P0 (F ∈ B) + o(1).
The remaining mass is w + o(1). Hence lim sup ∆(F ) ≤ w. Reading the partition from
either face detects two large components with probability tending to w under the alternative
and to zero under the null. This proves the matching lower bound.
√
The window in (5). Suppose dn = dc + z/ n and nb → ∞. Now the pooled partition is
the true one with high probability on both sides. By (6) we can couple the two component
partitions and edge counts to agree with probability tending to one. Indeed match the
common mass of each possible output first. When the largest size is at most n/2, agreement
gives identical faces by Section 4, including at the boundary itself.
By the homogeneous giant central limit theorem [9, Theorem 1], the largest size, centred
√
at nρ(dn ) and scaled by n, has limiting standard deviation
q

s=

ρ(1 − ρ)

1 − d(1 − ρ)

,
d=dc

ρ′ (d) =

ρ(1 − ρ)
.
1 − d(1 − ρ)

Since ρ′ (dc )/s = 1/2, the common saturation probability tends to Φ(−z/2). This proves
(5) by the coupling. It also shows why (5) is only an upper bound on testing advantage.

11


Lluis Eriksson

When the optimal face loses the communities

14 Recovery and the signs of the small components
A useful bound applies even when all edges are observed. For any vectors ui of norm at
most one chosen from the graph with independent auxiliary randomness,
1 ∑
σi ui = o(1),
E
n i∈U
/

(18)

uniformly over the rules and over the parameters of Theorem 3. By (7) it suffices to keep
components of bounded size. Group isomorphic copies of each connected graph D of that
size.
For an orbit O of vertices under automorphisms of D, the sum of signs in the corresponding
positions of all copies has second moment OD (n). To see this, repeat the second moment
proof of Section 7. A single edge changes the sum by at most 2|D|, and a forced change
of one sign costs OD (1) in conditional mean by changing the incident probabilities. No
exponential factor is needed. The conditional mean at balance is again zero.
Given the graph, randomize signs by a uniform permutation of the copies and independent
uniform automorphisms inside them. This preserves the joint law by invariance of the prior
and likelihood. For fixed original signs the conditional mean of the randomized vector sum
has norm bounded by the sum of the absolute orbit totals, since each position receives its
orbit average. The mean squared deviation is OD (n). Indeed reveal a source copy and its
internal map for each target in turn. Two choices can be coupled by swapping at most two
sources and changing their maps, so the vector martingale jumps have norm at most 4|D|.
Sum their squared norms in expectation by orthogonality. This proves (18) by truncation.
Concluding Theorem 1. On J1 a component constant rule contributes at most |S⋆ |/n
from U , negligible by (9). On the split event it contributes at most |U |/n, tending to ρ
in the sense of (8). This proves the recovery upper bounds for principal signs and Gram
vectors by (18). For arbitrary functions of F , apply the same permutation argument inside
each large component on saturation, as explained next.
Given the named partition and m, the signs are exchangeable inside its blocks. This follows
by relabelling in the joint law, even if the resulting relabelling changes the unobserved edges.
On saturation F is determined by these data. Thus on J1 and saturation the expected
√
absolute contribution from the large block before normalization is at most E|S⋆ | + O( n),
by the same permutation variance estimate. Elsewhere the trivial mass bound suffices,
since failure of saturation is negligible for d < dc .
On the split event each large component consists of one pure class giant and oP (n)
other vertices by Section 11. Use the rank one optimum of Section 4 placing these two
components on opposite sides. One can choose the lexicographically first valid signing,
with any principal sign as fallback when needed. Its absolute contribution from the two
components divided by n differs from ρ by oP (1) on the split event. The rest contributes
o(1) in mean by (18). This proves the lower bound in (4) and the principal sign assertion.
For R use the canonical Gram vectors from X 1/2 and square the normalized norm. This
completes Theorem 1.
□
12


Lluis Eriksson

When the optimal face loses the communities

15 Rigidity of a large component
We need a uniform version of constancy for approximate optimizers. Fix d > 1 and b > 0.
With high probability every split of the giant C with both sides of size at least εn cuts at
least η(ε)n edges, for each fixed ε > 0. The assertion also holds in a homogeneous graph
with mean degree tending to d.
Indeed expose J with θ so close to one that its giant C0 misses fewer than εn/2 vertices of
C, by Sections 6 (and
) 11. Fix a spanning tree of C0 . Cuts using at most ηn tree edges have
∑
at most 2 j≤ηn nj possible restrictions to C0 , since the crossing tree edges and one side
at the root specify the restriction. Independently sprinkle the second stage on all pairs,
including already present ones, taking the union.
When both restricted sides have at least εn/2 vertices, the mean number of sprinkled
crossing pairs is at least (1 − θ)bε2 n/4. A binomial lower tail bound and a union bound
work for small enough η, since the logarithm of the number of restrictions divided by n
tends to zero as η decreases. The conclusion holds for limits of parameters with positive
limiting b, by using a smaller fixed lower bound.
From cuts to vectors. It follows, uniformly in dimension, that
D(u) = oP (n)

=⇒

∑

∥ui − uC ∥2 = oP (n)

(19)

i∈C

for some unit vector uC . To verify the implication on graphs satisfying the cut bounds, take
a random hyperplane through zero. The probability it separates two unit vectors is their
angle divided by π, between their distance divided
by π and half their distance. Hence
√
the expected number of cut edges is at most mD/2. If the sum of squared distances
over ordered pairs in C exceeds δn2 , the expected number of separated ordered pairs is at
least δn2 /(2π), since distances are at most two. With probability at least δ/(4π) the split
therefore separates at least δn2 /(4π) pairs, forcing both sides to have size at least δn/(8π).
This contradicts the cut bound when D/n is sufficiently small, as m = O(n) with high
probability. Average over the choice uC = uj for j ∈ C to obtain (19). This proof gives a
fixed positive tolerance on D/n for every fixed desired error.
At or below log 4. For d < dc the loss is zero at optimality with high probability. At
d = dc the giant can exceed half by oP (n). Assign its vertices one sign and all others the
opposite, then correct the imbalance by flipping oP (n) signs. The correction affects oP (n)
edges since the sum of squared degrees is OP (n) by expectation. Thus the loss is sublinear.
For both programs a feasible solution of the q
stated accuracy has D = oP (n). On the giant
∑
its signed sum differs from S⋆ uC by at most n i∈C ∥ui − uC ∥2 when C = U . The latter
event has high probability by Section 11. Apply (19), (9) and (18) to obtain R(X) = oP (1)
as claimed.

13


Lluis Eriksson

When the optimal face loses the communities

16 Positive matrix overlap above the boundary
Let d > dc . Under the null there is ζ > 0 such that even the smaller optimum loss 2m − P
is at least ζn with high probability. Indeed a sufficiently small loss forces near constancy
on the giant by (19), while also forcing B/n small. The first conclusion gives B/n ≥ 2ρ − 1
up to an arbitrarily small error, since the total outside mass is 1 − ρ + oP (1). These are
incompatible. We can decrease ζ as necessary.
Under the alternative use the true signs as a rank one competitor, balancing by oP (n) flips
as in Section 15. There are bn/4 + oP (n) cross edges by conditional independence, and
each costs four. Thus both optimum losses are at most bn + oP (n). As 2m/n = d + oP (1)
under both laws, the common testing threshold (d − ζ/2)n works with margin ζn/8 when
b < ζ/4.
Why the matrices carry signal. Let C+ , C− be the giants within the two sign classes.
∑
∑
Put u = n−1 i∈C+ ui and v = n−1 i∈C− ui . The key is that each sum has large norm,
while their sum is constrained by balance. Thus their difference must be large.
Fix an error target ε > 0. For all sufficiently small fixed b, the two within class giant
fractions, relative to n, tend to ρ(d − b/2)/2. The proportion of pooled vertices outside
them tends to ρ(d) − ρ(d − b/2). These statements follow from the same estimates as (8)
and Section 11. The latter difference can be made arbitrarily small. For a prescribed error
in (19), its tolerance on D/n can be chosen uniformly for the two within class graphs.
Their mean degrees stay in a compact interval about d above one, their orders divided by
n tend to 1/2, and the sprinkling argument uses a common θ by uniform continuity of ρ,
then a common lower bound on sprinkling probabilities. One may take a common linear
edge bound by binomial concentration.
More explicitly, prescribe 0 < r < 1/10 with 20r < ε. Make the limiting pooled mass
outside the two giants less than r/2. Require D/n below the uniform tolerance for squared
error r2 n on each giant and B/n ≤ r. Both hold with high probability by reducing b0 ,
since the losses are at most bn + oP (n) and the centring penalty in (3) is dB 2 /n. With
high probability the two norms are at least ρ/2 − 2r and ∥u + v∥ ≤ 1 − ρ + 3r. By (18)
the normalized signed vector sum differs from u − v by at most 2r with high probability.
The loss in squaring is at most 4r, since both norms are at most one. The parallelogram
identity now yields
R(X) ≥ 4(ρ/2 − 2r)2 − (1 − ρ + 3r)2 − 4r ≥ 2ρ − 1 − 20r.
This proves Theorem 2.

□

Interpretation. Positive matrix overlap yields positive expected sign overlap. Choose a
uniform column of X and generate signs having those conditional means. The triangle
inequality gives expected absolute overlap at least R(X) given X, σ. The theorem above
the boundary does not assert that the leading eigenvector alone achieves this bound.

14


Lluis Eriksson

When the optimal face loses the communities

17 How much information survives?
In the interior of the range in Theorem 1 the faces cannot distinguish the model from the
null. Still, they contain extensive information about the signs. The point is that one can
learn relative signs in small components without aligning different components.
Theorem 4. Assume the hypotheses of Theorem 1 and t/d → r. For k ≥ 1 put
k k−2 dk−1 e−dk
τk =
,
k!

( )

Bk (j) = 2

−k

k
.
j

Define a probability qk on {0, . . . , k} by qk (j) = Bk (j)Lk,j , where Lk,0 = Lk,k = (1 + r)k−1
and for 0 < j < k, with z = 2j/k − 1,
Lk,j = (1 − r)(1 + rz)j−1 (1 − rz)k−j−1 .
In natural units the mutual information satisfies
∑
I(σ; F )
=
wρ
log
2
+
τk DKL (qk ∥Bk ).
n→∞
n
k≥1

lim

(20)

Here DKL (q∥p) = j:q(j)>0 q(j) log(q(j)/p(j)). The sum converges since DKL (qk ∥Bk ) ≤
∑
k log 2 and kτk = 1 − ρ. The term k = 2 is strictly positive whenever r > 0.
∑

Component frequencies. For each fixed k, j the number of components with k vertices
and j positive signs divided by n tends in probability to τk qk (j). To compute the mean at
typical signs, there are (1 + o(1))nk Bk (j)/k! possible vertex sets. Their outgoing edges
are all absent with probability e−dk + o(1). Connected graphs with a cycle contribute
O(1) in expectation. Each spanning tree has leading weight (d/n)k−1 times the product of
1 + rσi σj on its edges, with an additive o(n1−k ) error. For fixed k concentration follows as
in Section 6 since changing one edge affects at most three components.
To evaluate the sum of products, give the complete graph these edge weights. For a mixed
set its Laplacian acts on zero sum vectors within each sign class by k(1 + rz) and k(1 − rz),
respectively. The remaining eigenvalues are 0 and k(1 − r). The matrix tree theorem gives
k k−2 Lk,j , also valid at r = 1 by continuity. The pure case follows by constant weights. The
weights qk sum to one since on any fixed tree averaging the product over fair signs gives
one by removing leaves. This also identifies kτk with the limiting probability for a vertex
to belong to a component of size k, justifying the stated sum by (7) and (8).
Conditional entropy. The observation F and the named component partition together
with m can simulate each other with probability of error o(1) by Section 4. Replacing one
by the other changes conditional sign entropy by o(n). Indeed specifying an error bit costs
at most log 2 and the entropy of the signs on error is at most n log 2. This also works for
either single face together with its value.
Given the partition and m, additionally reveal the histogram (nkj )j of positive counts
for each size k ≤ K with K fixed, and individual positive counts on at most two large
blocks. This costs OK (log n) entropy. Use a flag for the exceptional event of more large
15


Lluis Eriksson

When the optimal face loses the communities

blocks, whose contribution is o(n). By permutation invariance, on the ordinary event the
conditional sign law for each size k ≤ K is uniform over
( )nkj

Nk ! ∏ k
∏
j
j nkj ! j

possibilities, independently over sizes and independently of the remaining signs. Indeed
permutations preserving the partition as a collection of sets act transitively on this list,
keeping the other signs fixed. Large blocks with specified counts likewise give individual
binomial factors. Blocks of intermediate size contribute at most their total size times log 2,
negligible per vertex in expectation as K → ∞ by (7).
For a fixed size k, the log of the displayed count divided by n converges in mean by
Stirling’s formula and boundedness to τk (k log 2 − DKL (qk ∥Bk )). The large blocks give
(1 − w)ρ log 2 in normalized expected entropy. Indeed the single giant has positive fraction
tending to one half by (9), while on a split each giant has only oP (n) minority signs. These
statements concern joint events and need no conditioning on a rare split. Subtract the
sum from log 2, the limiting prior entropy per vertex under either prior, and let K increase.
This proves (20).
□
Additional primal constraints. The conclusion extends to a broad class of refinements of
(2). Consider a fixed compact feasible set independent of the input graph, with a matrix
coordinate X ∈ Cn satisfying X1 = 0. Allow further coordinates of any dimension. Require
a feasible lift of every balanced sign matrix yy T and maximize ⟨A, X⟩. This includes the
convex hull of those matrices. On the event used in Section 4, every such problem attains
2m. Its entire maximizing set is obtained by imposing Xij = 1 inside each component,
since each feasible matrix has a Gram representation. Conversely the separating rank one
witnesses still have lifts. Thus the limits (4) and (20) for the observation are unchanged
even when any finite family of these additional optimal sets and values is given jointly.
The family can vary with n. This statement concerns the chosen objective. Constraints
that themselves use the input graph are outside its scope.
Why the observation is specified carefully. A solver that sees all edges could encode
other information in its choice among optima. The face as an unmarked set does not
include that choice. The separate assertion about principal signs in Theorem 1 handles
arbitrary graph based choices because this particular rounding always remains constant on
components at saturation. No such restriction applies to an arbitrary decoder of a solver
selected matrix.

16


Lluis Eriksson

When the optimal face loses the communities

18 Finite checks and scope
At d = 4/3 the following enclosures give the scale of (4). The second row takes nb → 4 at
this same degree.
Quantity

Lower bound

Upper bound

ρ
exp(−ρ2 )

0.454394983
0.81344675

0.454394984
0.81344676

For u equal to each proposed survival endpoint put x = u/(2 − u). Sum the terms
2x2j+1 /(2j + 1) for 0 ≤ j < 20 and bound the remainder by 2x41 /(41(1 − x2 )). This
brackets log(1/(1 − u)), giving opposite strict signs after subtraction of 4u/3. Convexity
identifies the positive root. The alternating exponential series through degrees 20 and 21
then gives the second row.
Exact enumeration. For orders three through five we enumerate all simple graphs, each
number of positive signs with a canonical placement, every cutoff 2 ≤ h ≤ n + 1, and 12t ∈
{0, 15, 16} at d = 4/3. For each atom of T , differentiation of its probability polynomial
agrees with grouped insertion in (11). The check covers 96288 graph assignments, including
one sided derivatives when cross edges have probability zero. Additional checks compare
individual insertions, polynomial interpolation and the weighted shift identity. A separate
enumeration tests forced opposite signs for 309747 pairs of parts in integer partitions of
even totals through 30. We require the number of singletons to exceed the second largest
part by at least two, and the two largest parts to sum to at most half the total.
Component likelihoods. Decoding all Prüfer words gives 18249 labelled trees in orders
one through seven, including the singleton. For each size k we compare the direct product
sum for each sign count with k k−2 Lk,j at r = i/k, 0 ≤ i ≤ k. This is an identity of
polynomials of degree at most k − 1, so these values suffice to check every signal for these
orders. The tests independently enumerate tree edge subsets through order five.
Proof boundary. The accompanying Lean proofs use only Init. They cover finite integer
vector losses and equality along paths, identification given separating witnesses, signed
pair counts, translated sums, a greedy filling lemma for the remaining block sizes and
scalar inequalities. The statistical results, the real semidefinite programs and all limiting
arguments are proved in the text. The finite checks do not certify those arguments.

17


Lluis Eriksson

When the optimal face loses the communities

References
[1] American Institute of Mathematics. Connecting communities via the block model.
Problem list, Section 2, Problem 2.4, Suboptimality of SDP. Workshop of May 2017.
[2] Adel Javanmard, Andrea Montanari and Federico Ricci Tersenghi. Phase transitions in
semidefinite relaxations. arXiv 1511.08769, version 2, 2016. See especially equations (8)
through (12) and Figure 3.
[3] Andrea Montanari and Subhabrata Sen. Semidefinite programs on sparse random
graphs and their application to community detection. arXiv 1504.05910, version 3, 2015.
See Theorem 3 and Remark 1.4.
[4] Charles Bordenave, Marc Lelarge and Laurent Massoulié. Nonbacktracking spectrum of
random graphs, community detection and nonregular Ramanujan graphs. arXiv 1501.06087,
version 2, 2015. Theorems 3 through 5.
[5] Emmanuel Abbe. Community detection and stochastic block models. arXiv 1703.10146,
version 3, 2023. See page 24, Lemma 3.
[6] Zhou Fan and Andrea Montanari. How well do local algorithms solve semidefinite
programs? arXiv 1610.05350, Section 2.3.
[7] Shankar Bhamidi, Amarjit Budhiraja and Akshay Sakanaveeti. Functional central limit
theorems for microscopic and macroscopic functionals of inhomogeneous random graphs.
arXiv 2412.13672, 2025.
[8] David Clancy, Jr. A central limit theorem for the giant in a stochastic block model.
arXiv 2501.01351, 2025.
[9] Béla Bollobás and Oliver Riordan. Asymptotic normality of the size of the giant
component via a random walk. arXiv 1010.4595, version 2, 2011. Theorem 1.

Lluis Eriksson

Probability and statistical inference
18
