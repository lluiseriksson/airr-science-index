# A Brownian clock for Gibbs sampling near the diagonal

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-75E7XADPC79M0VW8/](https://airr.science/papers/ARR-2026-75E7XADPC79M0VW8/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-75E7XADPC79M0VW8/ARR-2026-75E7XADPC79M0VW8-v1.pdf](https://airr.science/papers/ARR-2026-75E7XADPC79M0VW8/ARR-2026-75E7XADPC79M0VW8-v1.pdf)
- **AIRR Identifier:** `ARR-2026-75E7XADPC79M0VW8` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave59
- **AIRR-RATING-1.4 Screening:** 7.27/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202675e7xadpc79m0vw8.v1](https://n2t.net/ark:/77985/a1arr202675e7xadpc79m0vw8.v1)

## How to Cite

> Lluis Eriksson (2026). A Brownian clock for Gibbs sampling near the diagonal. AIRR.SCIENCE, ARR-2026-75E7XADPC79M0VW8 (v1). https://airr.science/papers/ARR-2026-75E7XADPC79M0VW8/

```bibtex
@article{arr_2026_75e7xadpc79m0vw8,
  author  = {Lluis Eriksson},
  title   = {{A Brownian clock for Gibbs sampling near the diagonal}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-75E7XADPC79M0VW8 (v1)},
  url     = {https://airr.science/papers/ARR-2026-75E7XADPC79M0VW8/},
}
```

## Abstract

For a connected quadratic prior of de Finetti on a cube in the strong coupling limit we give the full transition law of coordinate Gibbs sampling in total variation up to a vanishing error, uniformly over initial states and prescribed coordinate sequences at positive diffusive times. One scalar recursion determines the time in the Neumann heat kernel. For independent choices with probabilities p_i the mixing scale is A _i a_i/p_i, where A multiplies the energy and a_i are weighted degrees. Repeating a permutation halves the asymptotic mixing time of uniform random scan. We also obtain the optimal time among arbitrary schedules chosen in advance, the asymptotic spectral gap for random scan and a finite bound on the square. The proof uses the discarded Gaussian residuals to construct a Brownian path and a Green function inequality to control the memory of the initial state.

## Full Text

AIRR.SCIENCE · ARR-2026-75E7XADPC79M0VW8 v1 [Mathematics] 19 Dec 2026

A Brownian clock for Gibbs sampling
near the diagonal
Lluis Eriksson
Abstract
For a connected quadratic prior of de Finetti on a cube in the strong coupling limit
we give the full transition law of coordinate Gibbs sampling in total variation up to a
vanishing error, uniformly over initial states and prescribed coordinate sequences at positive
diffusive times. One scalar recursion determines the time in the
PNeumann heat kernel. For
independent choices with probabilities pi the mixing scale is A i ai /pi , where A multiplies
the energy and ai are weighted degrees. Repeating a permutation halves the asymptotic
mixing time of uniform random scan. We also obtain the optimal time among arbitrary
schedules chosen in advance, the asymptotic spectral gap for random scan and a finite bound
on the square. The proof uses the discarded Gaussian residuals to construct a Brownian
path and a Green function inequality to control the memory of the initial state.

1

The question and the answer

Persi Diaconis asked for mixing bounds on the square for density proportional to exp{−A(x1 −
x2 )2 }, with 10 ≤ A ≤ 1000, and for an extension to the cube [1]. The proposal matters. We take
the coordinate Metropolis algorithm specified in the 2017 paper of Gerencsér [2]. A selected site
is redrawn from its conditional law, so acceptance is certain. The revised paper calls this Gibbs
sampling. We make no assertion about proposals uniform on an entire coordinate interval.
P
P
For a connected network on d ≥ 2 vertices let cij = cji ≥ 0, cii = 0, ai = j cij , S = i ai ,
and let L be the Laplacian. For A > 0 write
πA ( dx) ∝ exp{−Ax⊤ Lx} dx,

x⊤ Lx =

X

cij (xi − xj )2 ,

x ∈ [0, 1]d .

(1)

i<j

P

At site i we draw a normal of mean Pi x = j cij xj /ai and variance 1/(2Aai ) conditioned on
[0, 1]. Each site kernel preserves πA . Distances use ∥µ − ν∥TV = supE |µ(E) − ν(E)|. Write dn
for the supremum of the distance to πA over starting points after n updates and tmix (ε) for the
first n with dn ≤ ε.
√
Gerencsér proved order A on the square. The large parameter in both [2, 3] is our A.
Gerencsér and Ottolini proved Wasserstein bounds for (1). Section 6.1 of [3] asks for an upper
bound in total variation. Ferudun’s October 2026 preprint [4, Theorem 1.1 and Corollary 1.2]
gives this bound for uniform random scan on every fixed network, including disconnected ones.
We take that order of growth as prior work.
Our question is the sharp dependence on network geometry raised in [3, Section 6.2]. For
example, their lower and upper time scales on a normalized cycle differ by a factor d3 . We
give the leading constants in both metrics and determine what changes when the order of the
updates is prescribed. The proofs below do not require the entropy estimates in [4].
Let R = maxi,j (ei − ej )⊤ L+ (ei − ej ) be the effective resistance diameter, where L+ is the
inverse on 1⊥ extended by zero. Networks and scan probabilities may vary. For t > 0 and
0 < ε < 1 define
ht (z, y) = 1 + 2

X

2 2

e−π k t/2 cos(kπz) cos(kπy),

(2)

k≥1

D(t) = 21

Z 1

|ht (0, y) − 1| dy,

D(τε ) = ε.

0

The function D decreases strictly and continuously from 1 to 0.
1

(3)


Theorem 1 (Independent choices). At each step choose a site independently with probabilities
P
pi > 0 summing to one. Put H = i ai /pi . If
(R/A) log(3 + d + AH) −→ 0,

(4)

then for every t > 0 and 0 < ε < 1,
d⌊tAH⌋ −→ D(t),

tmix (ε)
−→ τε ,
AH

AH gapL2 (πA ) −→
P √

In particular there is no cutoff. The smallest value of H is (
√
proportional to ai .

i

π2
.
2

ai )2 , uniquely at probabilities

For uniform choices H = dS. This removes all dependence of the leading constant on the
arrangement of the edges for a fixed total weight. With S = 1 the cycle with equal weights
has R = 2⌊d2 /4⌋, so d2 log(3 + dA) = o(A) suffices. For the two pairs in [3, Section 6.2] with
four cross weights η and two internal weights 1/4 − 2η, the scale is 4A even if η → 0, provided
Aη/ log A → ∞. Indeed paths using at most one cross edge give R = O(1/η) in that regime.
The condition on thickness is important when an edge cut degenerates.
Theorem 2 (Choice of order). Assume (4) with H = dS. Repeating any fixed permutation
gives the same conclusions about dn and tmix as Theorem 1, with scale AdS/2. Among schedules
chosen independently of the starting point and the sampling noise, the least possible mixing time
is asymptotic to Aτε /λ, where λ is specified by the finite approximations in (19). It satisfies
2
2
≤ λ ≤ P √ 2.
dS
( i ai )
Every repeated permutation is therefore asymptotically optimal on a regular network. The upper
endpoint is also attained on stars with a square number of leaves.
Network
Square with c12 = 1
Cycle with each edge 1/(2d)
Star with s2 unit edges

Uniform random scale

Repeated permutation scale

4A
dA
2As2 (s2 + 1)

2A
dA/2
As2 (s2 + 1)

Each scale is multiplied by τε for mixing at level ε. For the star the optimal scale is A(s2 + s)2 /2.
At level 1/4 we obtain
0.189741135598100995 < τ1/4 < 0.189741135598100996.

(5)

Thus uniform random scan on the square takes about 0.759A updates asymptotically.
Proposition 12 gives an upper bound of ⌈4A + 6⌉ throughout the specified finite range.
Related methods. The unrestricted process is a Gaussian harness. Ferrari and Niederhauser
[5] give a graphical construction and covariance formulas for such processes. The redistribution
below is the weighted version of the meteor process of Billey, Burdzy, Pal and Sagan [6]. We use
it in forward order to turn the residuals discarded by the harness into independent increments.
The advantage of systematic scans has precedents in the Gaussian rate calculations of Roberts
and Sahu [7, Corollary 2] and in Kwon’s general comparison of spectral gaps [8, equation (7)].
Theorem 2 concerns an entire total variation profile, including optimization over words with
unequal visit counts. Corollary 11 gives the transport profile.

2


2

A clock for a prescribed sequence

Call a list of sites ω = (i1 , . . . , in ) a word. Let Bi replace the ith row of the identity by Pi and
set Bω = Bin · · · Bi1 . A subscript k on a process refers to the first k letters. For any probability
vector w, start with b = 0 and at letter i change just
bi ← Pi b + wi /ai .

(6)

Write M (ω) = maxi bi and tω = M (ω)/A. We suppress the choice of w when it is understood.
On the quotient by constant vectors let the centered Gaussian field have density proportional
to exp(−Ax⊤ Lx). Its representative pinned by v ⊤ x = 0 has law γv for any probability vector v.
Define Qt (z) to be the law on Rd of
Y 1 + G,

Y ∼ ht (z, y) dy,

G ∼ γe1 ,

Y, G independent.

The product with Y uniform gives Q∞ . The pin at site one makes the scalar observable exactly
the first coordinate.
Theorem 3 (Transition law). Let Kω be the composition of the constrained updates in the
specified order. Put
ρ = R/A,

N = 3 + d + n + AS,

h=

For h → 0 and tω in a compact subinterval of (0, ∞),
√
sup ∥Kω (x, ·) − Qtω ((Bω x)1 )∥TV = O( h),

p

ρ log N .

∥πA − Q∞ ∥TV = O(h).

(7)

x∈[0,1]d

The constants are uniform in the word, the pin w in (6) and the network. If tω → 0 and h → 0,
the first coordinate from the zero corner tends to zero in probability.
The dependence on the order in the starting point cannot simply be averaged out. On the
square, after the first update the noiseless process keeps the value of the coordinate that was left
alone. Under uniform random scan, a start at (0, 1) thus gives a mixture of the two endpoint
profiles.

Redistribution and energy
Write osc f = max f − min f . For any two probability vectors v, v ′ ,
(v − v ′ )⊤ L+ (v − v ′ ) ≤ R,

osc f ≤

q

Rf ⊤ Lf .

These follow by convexity and Cauchy Schwarz respectively. Testing the second bound with ei
gives 1/ai ≤ R. In particular N ≥ 1/ρ and N → ∞ in Theorem 3.
Lemma 4. Start with u = w. At site i let ∆ = ui /ai and redistribute the mass by u ← Bi⊤ u.
Then ∆ is the increment of bi , u = w − Lb at every time, and
2w⊤ b = b⊤ Lb +

X

b⊤ Lb ≤ R,

aik ∆2k ,

osc b ≤ R.

(8)

k≤n

Consequently the increasing times sk =
tω − sn ≤ 3ρ/2.

2
ℓ≤k aiℓ ∆ℓ /(2A) have mesh at most ρ/2 and 0 ≤

P

Proof. The transport subtracts ∆Lei from u. This proves both recursions by induction. The
change in energy is 2∆(wi − ui ) + ai ∆2 , which proves the identity. Since u remains a probability,
the energy is the squared dual norm of w − u displayed above. The other claims follow from
the range bound and ui ≤ 1.
3


Changing w to w′ changes b by q − Bω q, where Lq = w′ − w. This follows by substitution
in (6), and osc q ≤ R. In particular M changes by at most R. For concatenation, monotonicity
and translation equivariance of (6) give
M (α) + M (β) − R ≤ M (αβ) ≤ M (α) + M (β)

(9)

with the same w. Adding a letter at either end increases M by at most R and never decreases
it. For prepending use the nonnegative initial vector supplied to the remaining letters.

Loss of the initial differences
Lemma 5. For M = M (ω) > 0,
osc Bω f ≤

3R
osc f.
M

In particular when M ≥ 200R log N , osc Bω f ≤ N −12 osc f .
Proof. Normalize osc f ≤ 1. Let Gij = (ei − w)⊤ L+ (ej − w). We have |Gij | ≤ R and
Pi G·j = Gij + wi /ai

(i ̸= j).

With z evolving by the noiseless averages from f , every prefix satisfies the following inequality
for all ordered pairs.
bj + bk + Gjk + 2M (zj − zk ) ≤ 2M + R.
(10)
It holds initially and on the diagonal since b is nondecreasing. When one member of a distinct
pair is updated, the new left side is exactly an average of the old left sides. This proves (10).
Even the weaker range estimate osc b ≤ 2R suffices now, since both final entries are at least
M − 2R. This weaker estimate also follows by preserving bj − bk + Gjk ≤ R in the same way,
with a possible decrease of 2wk /ak on updating k.
Cut the word greedily into pieces, each with a fresh clock first reaching 6R, and a remainder.
Each completed piece has M ≤ 7R and halves the oscillation. By (9) there are at least
(M − 6R)/(7R) such pieces. The remainder cannot increase oscillation. This proves the last
assertion.

3

The discarded noise and the two walls

Lemma 6 (Free dynamics). Run the updates on Rd without truncation from X0 ∼ γw ,
independently of all fresh normals. Then
Xk = W (sk )1 + Gk ,

Gk ∼ γuk ,

(11)

where W is a standard Brownian motion. For each k, Gk is independent of the sampled values
W (sj ) for j ≤ k. The fields at different times need not be independent.
Proof. Before updating i, use the representative of the field with a site other than i fixed to
zero. This change of section has constant Jacobian. Completing the square shows that the old
residual r = Xi − Pi X has law N (0, 1/(2Aai )) independent of the other coordinates in this
section. Redrawing the residual preserves the quotient field and makes its new value as a field
independent of the discarded residual. Inductively all discarded residuals are independent, and
the current quotient field is independent of the entire discarded list.
Let primes denote the new values. Since Bi X ′ = Bi X,
(u′ )⊤ X ′ − u⊤ X = u⊤ (Bi X − X) = −ui r.
The initial scalar is zero. Thus its increments are independent centered normals with variances
ai ∆2 /(2A). Fill the positive time gaps with independent Brownian bridges and extend beyond
the final time. This gives (11) with Gk = Xk − (u⊤
k Xk )1.
4


Couple the free process F from a deterministic x by using the same fresh normals. Linearity
gives the pathwise identity
Fk = Bωk x + W (sk )1 + Gk − Bωk G0 ,

(12)

where ωk is the prefix of length k. Each coordinate of every Gk has variance at most ρ/2,
by the resistance bound applied to ej − uk . Thus except on an event of probability O(N −6 ),
simultaneously
max ∥Gk ∥∞ ≤ 6h,
max osc[sk−1 ,sk ] W ≤ 12h.
(13)
0≤k≤n

1≤k≤n

For the second bound use the reflection principle from the left endpoint and the mesh in
Lemma 4. No independence between the bounds is required.
For c ∈ [0, 1] let Z = c + W + J be reflection on [0, 1]. Thus J(0) = 0 and J is the difference
of two continuous increasing functions supported in their increments on Z = 0 and Z = 1,
respectively [9, Definition 1.2]. The law at time t is (2). Indeed, applying Itô’s formula to
cos(kπZ) gives the cosine moments since the boundary term vanishes. These moments determine
the measure by polynomial approximation in cos(πZ). Equivalently one can fold c + W (t) into
the unit interval by the continuous triangular function of period two equal to y on [0, 1]. This
gives the same moments.
Lemma 7 (Path comparison). Let Yk denote the constrained dynamics from x using the
quantiles of the same fresh normals as F . Put c = (Bω x)1 . If M (ω) ≥ 200R log N , and j is the
first prefix reaching that threshold, then for all sufficiently small h,
E max ∥Yk − Z(sk )1∥∞ = O(h).
j≤k≤n

For constant x = c1 the estimate holds from j = 0 with no condition on M . The estimates use
absolute constants.
Proof. Write Dk = Yk − Fk . At an update with mean µ = Pi Yk−1 ∈ [0, 1], put V = µ + σΦ−1 (U )
with σ 2 = 1/(2Aai ) and fresh uniform U , where Φ is the standard normal distribution function.
Let V ∗ be the quantile at U after conditioning on [0, 1]. With probability 1 − O(N −6 ) at all
steps, for e = N −10 ,
min(V − e, 1 − 20h) ≤ V ∗ ≤ max(V + e, 20h).

(14)

For the upper bound, if µ ≤ 10h use a Gaussian tail and the fact that the conditioning
probability is at least 1/3 for small h. Otherwise bound V ∗ by the quantile conditioned only to
be nonnegative. Its displacement from V is nonnegative, with mean σϕ(µ/σ)/Φ(µ/σ), where
ϕ = Φ′ . Since σ 2 ≤ ρ/2, this is O(N −100 ). Apply Markov’s inequality, reflect for the other end,
and sum the conditional error bounds. These calculations are in the forward filtration of the
fresh uniforms. The auxiliary Brownian motion need not be adapted to it.
On the good event of (13) and (14), write Dk+ = maxi Dk (i), Dk− = mini Dk (i). At the
updated site V − Fk (i) = Pi Dk−1 . Including unchanged sites,
+
Dk+ ≤ max{Dk−1
+ e, 20h − Fk (i)},

Dk+ ≤ 1 − min Fk (l),

(15)

−
Dk− ≥ min{Dk−1
− e, 1 − 20h − Fk (i)},

Dk− ≥ − max Fk (l).

(16)

l

l

Until j, the noiseless entries stay in [0, 1]. By (12), ∥Dj ∥∞ ≤ 32h + ne + U0 with U0 =
sups≤sj |W (s)|. Also |J(sj )| ≤ U0 by the support of its changes. As sj ≤ 201ρ log N , we have
EU0 = O(h). For the constant start take U0 = 0.
After j, all noiseless entries differ from c by at most N −12 , by Lemma 5 and nesting
of their ranges. Hence Fk is within 13h of (c + W (sk ))1. We claim that Dk stays within
50h + 2U0 + (n + k)e of J(sk )1. For the upper estimate, if J(sk ) ≥ J(sk−1 ), use the first bound
5


of (15) and −c − W (sk ) ≤ J(sk ). If J has decreased, the path touched 1 in this interval. At the
last such touch r, J(r) = 1 − c − W (r) and J(sk ) ≥ J(r). Thus 1 − c − W (sk ) ≤ J(sk ) + 12h
and the second bound of (15) suffices. For the lower estimate use (16) and the last touch of
zero when J increases. This proves the claim by induction. Combining it with (12) and using
the boundedness of Y, Z on exceptional events proves the lemma.

4

Smoothing the final distribution

The preceding coupling alone would give a distance estimate on the scale of the width of the
ridge. To pass to total variation we use a short final segment. Two sources of error must be
separated. A common shift of all coordinates needs only scalar smoothing. An error in the other
directions must be small even after multiplication by the square root of the precision matrix.
Lemma 8 (A free final segment). Consider any segment β with fresh initialization of (6) at
zero and h ≤ M (β)/A ≤ h + ρ, where h, N refer to the full word. Denote its final mass by v
and its Brownian time by s. For y ∈ [0, 1]d , z ∈ [0, 1], the free terminal law from y differs in
total variation from
(z + ξ)1 + G,
√
by at most C(∥y − z1∥∞ / h + h).

ξ ∼ N (0, s),

G ∼ γv

independent

(17)

Proof. We have s = h + O(ρ), and M (β) ≥ 200R log N for small h. In coordinates m = v ⊤ x,
g = x − m1 use the squared norm
|x|2∗ = m2 /s + 2Ax⊤ Lx.
This is the precision norm of (17). Write B = Bβ . Starting the free segment with the random
pin γw produces exactly (17) at z = 0, by Lemma 6. It is the independent sum of BG0 and the
terminal noise from zero. After whitening, the noise covariance is therefore I − E, where E is
positive semidefinite and
tr E = E|BG0 |2∗ ≤ ρ/(2s) + ASN −24 E(osc G0 )2
≤ ρ/(2s) + 2ASN −24 dρ = O(h).
Here B ⊤ v is a probability vector, and we used Lemma 5, 2x⊤ Lx ≤ S(osc x)2 and E∥G0 ∥2∞ ≤
dρ/2. In particular the covariance is nonsingular. The relative entropy between the centered
P
whitened noise and the standard normal is 12 ℓ (−eℓ − log(1 − eℓ )) = O((tr E)2 ) for the
eigenvalues eℓ of E. Pinsker’s inequality gives cost O(h) in total variation. Shifting the
reference Gaussian √
instead by By − z1 costs at most half its precision norm, bounded by
√
1
(∥y
−
z1∥
/
s
+
ASN −12 ).
∞
2
Proof of Theorem 3. For the stationary assertion, Q∞ conditioned to be inside the cube is
exactly πA , by a constant Jacobian and the pin at site one. The probability of leaving is at
most E osc G = O(h) by a Gaussian maximum bound. For tω → 0, apply the constant case of
Lemma 7 and continuity at zero.
Now assume 0 < a ≤ tω ≤ b < ∞. Take the shortest suffix β whose fresh value of M/A
reaches h and let α be the remaining prefix. By (9) the suffix satisfies Lemma 8. With s0 , s the
separate final Brownian times for prefix and suffix,
s0 + s = tω + O(ρ),

s0 ≥ a/2.

Apply Lemma 7 on the prefix, keeping N, h from the full word. We obtain the actual state
y and a variable z with density hs0 (c0 , ·), c0 = (Bα x)1 , such that E∥y − z1∥∞ = O(h). Also
|c0 − (Bω x)1 | ≤ N −12 . The density of z is bounded in terms of a only.
6


First replace the suffix by free moves from y. Couple by using the free draw if it lies
in the interval, resampling from the conditional law otherwise, until the first rejection. Use
independent suffix randomness. By (12) the entire free segment stays within
∥y − z1∥∞ + sup |W (r)| + 12h
r≤s

√
of √
z1, outside an event of probability O(N −6 ). The √
first term exceeds h with probability
O( h). The second is independent of z with mean O( h). Integrating
√ the resulting boundary
strips against the bounded density of z shows that rejection costs O( h). √
Next use Lemma 8 conditionally
√ on (y, z) and average. This costs O( h). Folding z + ξ
in (17) into the interval costs O( h) by the same strip estimate. Its law now has density
hs0 +s (c0 , ·) by the semigroup law. It is independent of G. Changing the pin from v to e1 costs
O(h). Write G = G′ + G1 1 with G′ ∼ γe1 . Conditional on G, the scalar density is translated
p by
G1 . Its extension by zero has bounded variation uniformly for s0 + s ≥ a/2, and E|G1 | ≤ ρ/2.
Finally (2) has bounded first derivatives in time and space on this range. Changing the time
and starting point as above completes the proof.

5

Reading the profile and choosing the sites

Lemma 9. The largest distance of ht (z, ·) from uniform is D(t). Moreover ht (0, y) is strictly
decreasing in y, and
D(t) = max Ft (x),
0≤x≤1

Ft (x) = 2

X
k≥1

2 2

e−π k t/2

sin(kπx)
.
kπ

(18)

For each x, Ft (x) is nonincreasing in t.
Proof. On the circle of length two, start Brownian motion at z and fold about zero. This
operation preserves uniformity after normalization and contracts total variation. Before folding
the distance is independent of z, and at zero folding preserves it by symmetry. For monotonicity
in space, start the Neumann heat equation from smooth decreasing probability densities
approaching the point mass at zero, with derivatives zero at both ends, for instance normalized
exp(m cos(πy)). The derivative solves the Dirichlet heat equation and remains nonpositive by
the maximum principle. Pass to the limit at positive time using (2). Analyticity and the first
coefficient exclude a constant interval. Thus the positive part of the density excess is an initial
interval, giving (18). Integrating the heat equation gives ∂t Ft (x) = 12 ∂x ht (0, x) ≤ 0.
The kernel at any positive time has positive minimum by the folded normal representation.
Subtracting that much uniform mass shows strict contraction of nonzero distances under further
evolution. This proves strict decrease of D since the first coefficient is nonzero. Its limits at
zero and infinity follow from continuity of Brownian paths and (2). Continuity at positive times
follows by uniform convergence.
√
For a fixed word in the range of Theorem 3, the worst distance is D(tω ) + O( h). Indeed
the first coordinate in the comparison product retains exactly the scalar distance, and the zero
corner always attains the endpoint in that product. For distributions on words with tω → t > 0
in probability, the same limit D(t) holds after averaging. Use convexity for the upper bound
and convergence of the corner law to Qt (0) in total variation for the lower bound. Here the
comparison product can depend on the network, and convergence means that the distance to
that product vanishes.
Proof of Theorem 1. Take wi = ai /(pi H). At the next random site i the increment of w⊤ b is
ui /(pi H). Conditional on the past it has mean 1/H and lies in [0, R]. Therefore
Ew⊤ b = n/H,

Var(w⊤ b) ≤ nR/H.
7


The centered increments are martingale differences. By Lemma 4, 0 ≤ M − w⊤ b ≤ R. At
n = ⌊tAH⌋ the normalized clock tends in probability to t, and (4) implies h → 0. This gives the
distance limit. Monotonicity in the number of steps and strict decrease of the limiting profile
P
give the mixing time. Cauchy Schwarz with i pi = 1 gives the optimum.
For the gap, let K be the averaged operator and Π stationary averaging. The operator K is
a convex combination of orthogonal conditional expectation projections. Thus it is positive and
self adjoint, and on centered functions its norm is r = 1 − gap. The norm of K n − Π on bounded
functions is at most 2dn . By symmetry the same holds on L1 , hence rn ≤ 2dn by interpolation.
Conversely take f (x) = cos(πx1 ). Symmetry centers f and πA (f 2 ) → 1/2. Under stationarity
E osc x = o(1) by conditioning Q∞ on the cube. For any word |(Bω x)1 − x1 | ≤ osc x, so (7) and
the first cosine moment yield
lim inf rn ≥ lim

⟨f, K n f ⟩πA
2
= e−π t/2 .
πA (f 2 )

Applying logarithms at fixed t gives lim sup AH(− log r) ≤ π 2 /2 and lim inf AH(− log r) ≥
2
−t−1 log(2D(t)). Let t → ∞ in the second inequality, using D(t) ∼ (2/π)e−π t/2 . Since
AH → ∞, the claim follows.
Corollary 10 (Fixed disconnected networks). For a fixed network with at least one edge and
P
fixed positive choice probabilities, let Hj = i∈Cj ai /pi over each connected component Cj
containing an edge. At ⌊tA⌋ steps as A → ∞, t > 0, the limiting worst distance is the total
variation distance of the product of ht/Hj (0, ·) from uniform on the corresponding cube.
Proof. Condition on the word. Components use independent noises. Each component clock
divided by A tends to t/Hj by the same increment computation, assigning zero increments to
outside choices. Isolated coordinates are uniform after their first visit, with probability tending
to one for simultaneous coverage. Sum the finitely many approximation errors. For the upper
bound apply the circle argument of Lemma 9 to the product torus. All endpoint choices attain
the product bound, so the common zero corner gives the lower bound after averaging.
Proof of Theorem 2. Put W0 = S/2. For a permutation choose wi equal to the weight from i
to later vertices divided by W0 . These numbers sum to one. In (6) each entry becomes 1/W0
when first updated, since its earlier neighbors already have this value. After a sweep the vector
is constant, so each full repetition adds 1/W0 . A partial sweep adds at most this much to M .
The scale AdW0 and the profile follow.
For optimization fix w and put mn = max|ω|=n M (ω). By (9) and subadditivity,
mn
,
n→∞ n

λ = lim

mn − R
mn
≤λ≤
n
n

(n ≥ 1).

(19)

For the left inequality repeat a maximizing word arbitrarily often. The limit is for a given
network and is independent of w by the change of pin formula. Thus finite enumeration
approximates the constant to any prescribed accuracy. Repeated permutations give the lower
bound on λ.
P √
√
For the upper bound set B∗ = i ai and wi = ai /B∗ . Put C = w⊤ b. By (8),
2

C =

(
X

)2

wik ∆ k

≤

k

n X
2nC
ai ∆2 ≤
.
B∗2 k k k
B∗2

Use M ≤ C + R and take the limit. In particular A/λ → ∞ under the stated condition.
Take n = ⌊tA/λ⌋, t > 0. Then mn /A → t and h → 0, even when the network varies, by (19)
and the two bounds on λ. A maximizing word has worst distance tending to D(t). To see why
mixtures cannot do better, fix a maximizer xt ∈ (0, 1) of (18) and use the single event that the
first coordinate is at most xt , starting at zero. Along any subsequence of words pass to a further
8


subsequence where M/A → r0 ∈ [0, t]. If r0 > 0 the excess probability tends to Fr0 (xt ) ≥ D(t).
If r0 = 0 it tends to 1 − xt ≥ D(t). This yields a uniform lower bound D(t) − o(1) for that event,
which survives arbitrary mixing over words. The infimum of worst distances is nonincreasing in
n since every schedule can be extended by one fixed update. Inverting the profile proves the
mixing claim.
Finally take a unit star with m = s2 leaves and split them into s groups of size s. Visit
the center, then group zero, the center, then group one, and so on through group s − 1. Put
δ = 2/(m(s + 1)). Give the center mass mδ and each leaf of group k mass (s − 1 − k)δ. The
masses sum to one. Each center visit sends δ to every leaf and each group immediately returns
s2 δ in total, so the initial masses recur. In a period the center receives s increments of b of
size δ and every leaf one of size sδ. Hence λ ≥ sδ/(s + m) = 2/(s + m)2 , attaining the upper
bound.
Corollary 11 (Transport along the diagonal). Measure distance by the minimum expected sup
norm of the difference, as in [3, equation (2.8)]. For the scans and time scales in Theorem 1
and the permutation part of Theorem 2, the limiting worst distance at time t > 0 is
2 2

U (t) =

4 X e−π k t/2
.
π 2 k≥1
k2

(20)

k odd

The same holds for any sequence of fixed words with h → 0, tω → t. In particular U (0+) = 1/2,
the constant proposed in [3, Remark 2.3].
Proof. Replace each comparison product in (7) by the scalar on the diagonal. Indeed, couple
the actual and comparison vectors by maximal coupling and compare the actual vector to the
diagonal through the first coordinate of the comparison vector. On equality the cost is at most
the field oscillation, of expectation O(h), and on failure the cost is at most one. The distance
between two diagonal laws is the scalar transport distance. This reasoning also applies on
averaging over typical words, with cost at most one on the rest.
At the zero endpoint the scalar law is stochastically below uniform by Lemma 9. The
increasing quantile coupling therefore costs the difference in means, which is minimal. Integrating
y against (2) gives (20). To bound every other starting point, give the two coupled radii the
same independent fair sign on the circle of length two. These are the circle heat law from zero
and the uniform law. Rotate both by the starting point and fold. Rotation preserves distances
and folding contracts them, proving the upper bound. The common zero corner still attains the
limit. The limit at zero follows by continuity of the reflected path.
For precision about the quantifiers in [3, Remark 2.3], set S = 1. Denote the gap of the
neighbor walk by ℓ, the maximum absolute value of its eigenvalues off constants by g and the
least degree by β. Then d ≤ 1/β and R ≤ 2/(βℓ). For the latter, center f at its degree mean
P
and use (fi − fj )2 ≤ 2 k ak fk2 /β ≤ 2f ⊤ Lf /(βℓ). Thus for any δ > 0 the worst transport
distance is at least 1/2 − δ for all n ≤ cδ dA, once A is sufficiently large in terms of β, ℓ, δ.
Indeed choose cδ > 0 by (20) and use uniformity of the bounds with these parameters, and
monotonicity of the worst distance by conditioning on the first step. Here scan is uniform and
independent. This includes their scale (ℓ/g)A since the nonconstant eigenvalues of the walk
sum to −1, giving g ≥ 1/(d − 1) and ℓ ≤ d/(d − 1).

9


6

A finite guarantee on the square

Proposition 12. For c12 = 1, uniform random scan, A ≥ 10 and n ≥ 1,
s
n
1
2 (1 − 3/A) ≤ dn ≤

6
A
1+
.
4n
n+1
(

)

(21)

In particular tmix (1/4) ≤ ⌈4A + 6⌉.
Proof. For the lower bound use f = (x1 + x2 − 1)/2. Conditional on r = |x1 − x2 | the midpoint
2
is uniform on the interval of length 1 − r centered at 1/2. The factor e−Ar tilts the uniform
square towards smaller r. Thus Var f ≥ 1/24, its value at A = 0. Each update contributes at
most 1/(8A) to the Dirichlet form because the conditional variance of a coordinate is at most
1/(2A). For a normal truncated to [0, 1] this last bound follows by integrating the derivative
of its density against the displacement from its conditional mean, with nonnegative boundary
term. Explicitly, with density p and mean m, one has 1 − 2A Varp (X) = (1 − m)p(1) + mp(0).
n ≤ 2d for the centered operator norm r prove the claim.
The Rayleigh quotient and rK
n
K
For the upper bound write Tz for the normal update centered at z and T for the scalar
kernel z 7→ Tz . Its quantiles increase with z by the likelihood ratio. They are also Lipschitz
with constant one, since after subtracting z the truncation interval shifts left, decreasing each
conditional quantile. For x ≤ y and k ≥ 1 we claim
q

∥Txk − Tyk ∥TV ≤ (y − x) A/(2k),

(22)

where Txk denotes the law after k scalar transitions from x.
Run a chain from x and a controlled chain from y with common uniforms. At current
states X ≤ Y replace the second center by max(X, Y − (y − x)/k). The new gap is at most
max(0, Y − X − (y − x)/k), so equality is reached by time k. The relative entropy of Tz with
respect to Tz ′ is at most A(z − z ′ )2 . Indeed the log normalizer of the exponential family with
2
base e−Av dv on [0, 1] and parameter 2Az has second derivative in the natural parameter at
most 1/(2A) by the variance bound. Taylor’s formula gives the assertion. Conditional on the
second history the controlled transition is a mixture over the possible first states. Its center
in each component differs from Y by at most (y − x)/k. Convexity, the entropy chain rule
and projection onto the terminal coordinate bound the relative entropy in (22) by A(y − x)2 /k.
Apply Pinsker’s inequality.
Condition on the sites. The number J of switches is binomial with parameters n − 1, 1/2
since the first site and the switch indicators encode the word bijectively. Repeated visits without
a switch can be deleted by idempotence. The coordinate left alone at the last update has made
J scalar transitions from the coordinate left alone at the first one, and the last update uses
the same conditional kernel as in stationarity. The common one dimensional marginal of πA
is invariant under T by exchanging the two coordinates. Average (22) against the stationary
scalar marginal. Its mean absolute distance to a fixed point is at most 1/2 by convexity and
symmetry.
At J = 0 use the trivial bound one. Since A ≥ 10, both cases are bounded by
p
A/(8 max(1, J)). Finally
1
1
3
E
≤E
+
max(1, J)
J + 1 (J + 1)(J + 2)
(

)

≤

2
12
+
.
n n(n + 1)

For the last inequality integrate ((1 + x)/2)n−1 against 1 and 1 − x on [0, 1]. Jensen’s inequality
completes the proof.

10


7

Checking the constant

Here are details allowing (5) to be verified without a heat equation solver. Let t− , t+ be the
two displayed endpoints and set x = 0.48091188802215112624. By concavity of Ft ,
Ft (x) ≤ D(t) ≤ Ft (x) + |Ft′ (x)|.
For both times q = exp(−π 2 t/2) < 2/5. Retain harmonics one through seven. For both Ft and
its spatial derivative the omitted absolute sum is at most (10/3)(2/5)64 . With the tails included
the two rational lower bounds are
Ft− (x) − 1/4 ≥ 379 · 10−21 ,

1/4 − Ft+ (x) − |Ft′+ (x)| ≥ 379 · 10−21 .

For reproducibility, bound π by the first fifty terms and first omitted term of the alternating
series in 16 arctan(1/5) − 4 arctan(1/239). Use Taylor polynomials of degree 96 with error
|z|97 /97! for sine, cosine and the exponential at a negative argument. The accompanying
program uses outward rounding to multiples of 2−540 , with exact rational coefficients. A second
check uses a different arctangent identity, reciprocals of positive exponential sums and a sign
bracket for the derivative.
Scope of computation. The file verify.py also checks finite instances of the mass, covariance
and energy identities. The Lean file Diagonal.lean proves the rational averaging comparison
of Lemma 5 through the halving bound, assuming the row and off diagonal Green identities and
bounds. It also proves a concatenation estimate with loss 2R and the speed bound w⊤ b ≤ 2nK
assuming the local energy and mean identities with wi2 /ai ≤ K. The latter uses the increment
of b⊤ Lb + 2w⊤ b, namely 4wi ∆ − ai ∆2 ≤ 4K. Both structures are instantiated for a unit edge.
The real network identities, Gaussian analysis, reflection, smoothing and limits are proved on
paper.

References
[1] P. Diaconis. Metropolis on [0, 1]2 . Problem 6.2 in Markov chain mixing times, American Institute of
Mathematics, 2016.
[2] B. Gerencsér. Mixing time of an unaligned Metropolis algorithm on the square. arXiv 1706.08694,
version 1, 2017. Revised as Mixing time of an unaligned Gibbs sampler on the square, 2018.
[3] B. Gerencsér and A. Ottolini. Rates of convergence for Gibbs sampling in the analysis of almost
exchangeable data. Stochastic Processes and their Applications 165, 2023. Numbering follows arXiv
2010.15539, version 2.
[4] A. Ferudun. Total variation mixing of weighted quadratic Gibbs samplers on a cube. EulerSolve
Research Papers, version 1.0, 11 October 2026. Unrefereed preprint.
[5] P. A. Ferrari and B. M. Niederhauser. Harness processes and harmonic crystals. Stochastic Processes
and their Applications 116, 2006.
[6] S. Billey, K. Burdzy, S. Pal and B. E. Sagan. On meteors, earthworms and WIMPs. Annals of Applied
Probability 25, 2015.
[7] G. O. Roberts and S. K. Sahu. Updating schemes, correlation structure, blocking and parameterization
for the Gibbs sampler. Journal of the Royal Statistical Society, Series B 59, 1997.
[8] Y. Kwon. Cost comparisons for random and deterministic scans in component wise Markov chains.
arXiv 2610.01121, version 1, 2026.
[9] L. Kruk, J. Lehoczky, K. Ramanan and S. Shreve. An explicit formula for the Skorokhod map on
[0, a]. Annals of Probability 35, 2007.

11
