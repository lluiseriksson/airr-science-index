# A universal lower bound for Potts mixing

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4F19QZ8B5J8KK8HC/](https://airr.science/papers/ARR-2026-4F19QZ8B5J8KK8HC/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4F19QZ8B5J8KK8HC/ARR-2026-4F19QZ8B5J8KK8HC-v1.pdf](https://airr.science/papers/ARR-2026-4F19QZ8B5J8KK8HC/ARR-2026-4F19QZ8B5J8KK8HC-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4F19QZ8B5J8KK8HC` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave51
- **AIRR-RATING-1.4 Screening:** 8.35/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264f19qz8b5j8kk8hc.v1](https://n2t.net/ark:/77985/a1arr20264f19qz8b5j8kk8hc.v1)

## How to Cite

> Lluis Eriksson (2026). A universal lower bound for Potts mixing. AIRR.SCIENCE, ARR-2026-4F19QZ8B5J8KK8HC (v1). https://airr.science/papers/ARR-2026-4F19QZ8B5J8KK8HC/

```bibtex
@article{arr_2026_4f19qz8b5j8kk8hc,
  author  = {Lluis Eriksson},
  title   = {{A universal lower bound for Potts mixing}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4F19QZ8B5J8KK8HC (v1)},
  url     = {https://airr.science/papers/ARR-2026-4F19QZ8B5J8KK8HC/},
}
```

## Abstract

For each fixed q 2, single site heat bath dynamics for the ferromagnetic Potts model takes at least c_q n n steps to mix on every graph with n vertices. The interactions can be arbitrary finite nonnegative numbers. This answers the order question for the ferromagnet in Problem 1.1 of the AIM list on Markov chain mixing times. A local partition function ratio controls both the rate at which a site changes color and the operator norm of the interaction matrix on sets of active sites. We use a polynomial approximation to propagate concentration of a stationary overlap to times beyond the range of a direct coupling. We obtain the sharp leading lower constant 1/2 under either a norm or a volume growth condition, and a lower bound of order n n/ n for uniform proper colorings on general graphs.

## Full Text

AIRR.SCIENCE · ARR-2026-4F19QZ8B5J8KK8HC v1 [Mathematics] 19 Dec 2026

A universal lower bound for Potts mixing
Lluis Eriksson

Abstract
For each fixed q ≥ 2, single site heat bath dynamics for the ferromagnetic Potts model
takes at least cq n log n steps to mix on every graph with n vertices. The interactions can be
arbitrary finite nonnegative numbers. This answers the order question for the ferromagnet in
Problem 1.1 of the AIM list on Markov chain mixing times. A local partition function ratio
controls both the rate at which a site changes color and the operator norm of the interaction
matrix on sets of active sites. We use a polynomial approximation to propagate concentration
of a stationary overlap to times beyond the range of a direct coupling. We obtain the sharp
leading lower constant 1/2 under either a norm or a volume growth condition, and a lower
bound of order n log n/ log log n for uniform proper colorings on general graphs.

1

Which interactions can speed up mixing?

On a simple graph with n vertices give each edge a weight Jij = Jji ≥ 0. Put zeros elsewhere,
including on the diagonal. The law on [q]n is
π(x) = Z −1 exp

(X

)

Jij 1xi =xj .

i<j

Each step chooses a uniform site and draws a new color from its conditional law. Write tmix for
the first step at which total variation distance from π is at most 1/4 from every starting state.
Times in sweeps refer to independent clocks of rate one at each site. All logarithms are natural.
Matrix norms are Euclidean operator norms.
Theorem 1. Fix q ≥ 2. For all sufficiently large n, uniformly in the graph and J,
tmix ≥ 2−41 q −3 n log n.
If Bij = tanh(Jij /2) and ∥B∥ ≤ 1 + o(1), then tmix ≥ (1/2 − o(1))n log n. The coefficient is
sharp in this class.
Theorem 2. For the uniform measure on proper q colorings of any colorable graph, with q ≥ 2
fixed and n sufficiently large,
tmix ≥ 2−21 q −4 n log n/ log log n.
A reducible chain has infinite mixing time here.
The question of Peres [1] asks for a universal order bound and the stronger constant 1/2.
Our first theorem covers all nonnegative inverse temperatures, including sequences depending
on n. The unrestricted half constant for q ≥ 3 and the removal of the iterated logarithm in
Theorem 2 remain open here. We make no assertion for general negative interactions or a
constant independent of q.
Hayes and Sinclair [4] proved an order bound for bounded degrees and gave examples of
faster dynamics in a broader class. Ding and Peres [2] obtained the general graph Ising bound,
including the half constant in their later appendix. Their argument uses a monotone coupling
with an extremal start. Our test uses a stationary start and remembers its colors. This choice
1


makes both moments of the test into positive spectral sums. Spectral bounds for matrices of
influences are familiar in proofs of rapid mixing [3]. Here they enter a lower bound even when
those matrices have norm much larger than one.
The key difficulty occurs when vertices with strong interactions can transmit dependence
quickly. We show that a large norm requires sites with exponentially small rates of change. We
discard the most extreme sites for a short time estimate, keeping many slow sites in the test. A
polynomial in a short time transition operator then suffices for the variance at the desired time.
All arguments below are finite dimensional.

2

A test using two observations of the chain

Write Pi for conditional expectation off site i, H = i (I − Pi ), Pt∗ = exp(−tH), and E(f ) =
⟨f, Hf ⟩π . Thus Pi is an orthogonal projection and H is positive semidefinite. The relaxation
time τ is the reciprocal of the least positive eigenvalue of H for an irreducible chain. In particular
P

d(T ) ≥ 12 exp(−T /τ ),

Varπ f ≤ τ E(f ),

(1)

where d is the worst distance in continuous time. For the latter bound start where an
eigenfunction for the gap has maximal absolute value and use that function as a test. We
assume irreducibility throughout. In the reducible case some closed class has mass at most half.
Let F = (f1 , . . . , fm ) be centered observables, bounded in absolute value by one, with
Varπ fi ≥ w > 0,

E(fi ) ≤ a Varπ fi .

(2)

For X0 ∼ π and a chain Xt starting there, put
Ut = m−1 F (X0 )T F (Xt ),

M (t) = EUt ,

V (t) = Var Ut .

Use U∞ for the same statistic on independent samples and V (∞) for its variance. Jensen’s
inequality for the spectral measure of each fi gives
M (t) ≥ we−at ,

d(t) ≥ 1 − 4 V (t) + V (∞) w−2 e2at .
(

)

(3)

Indeed, compare the probabilities of exceeding M (t)/2 by Chebyshev’s inequality. The distance
between the two joint laws is the average, over X0 , of the conditional distances.
Lemma 3. For T > 0, integers N ≥ 1, r ≥ 1, and s = T /N ,
V (T ) ≤ 7r max V (ls) + 4 exp(−r2 /N ).
0≤l≤r

(4)

Proof. The second moment is m−2 i,j ⟨fi fj , Pt∗ (fi fj )⟩π . It is a positive sum of exponentials
e−tλ of total mass at most one. The same holds for M (t)2 by multiplying the two spectral sums.
Hence V (ls) is the lth moment of a signed measure on [0, 1] of variation at most two, using
x = e−sλ .
For completeness let Cj (x) = cos(j arccos(2x − 1)). Its coefficient sum in absolute value
is at most 7j , by C0 = 1, C1 = 2x − 1 and Cj+1 = (4x − 2)Cj − Cj−1 . If S is the sum of 2N
independent fair signs then
xN = EC|S|/2 (x).
P

This follows by taking the real part of the characteristic function at arccos(2x − 1)/2. Keeping
only |S| ≤ 2r gives a polynomial of coefficient sum at most 7r and uniform error at most
2
2
2e−r /N , by cosh u ≤ eu /2 and exponential Markov. Integration proves (4). This is the shifted
version of the usual monomial approximation [7].

2


3

Concentration before extrapolation

Suppose the total variation change of an update at i between configurations x, y is at most
P
j Bij 1xj ̸=yj , where B is symmetric and nonnegative. For proper colorings take the adjacency
matrix. For the Potts model use Theorem 1’s matrix. Indeed a change at j multiplies
unnormalized weights by factors between e−Jij and eJij . For factors L ∈ [u, v] of mean z,
√
convexity bounds E|L − z|/(2z) by (v − z)(z − u)/(z(v − u)), maximized at uv. The case
u = v is immediate. Change one neighbor at a time for the Potts law.
P
Assume |fi (x) − fi (y)| ≤ j Aij 1xj ̸=yj with A ≥ 0, ∥A∥ ≤ p, p ≥ 1. Let D be a set of k
sites, G its complement, b ≥ 1 a bound on ∥BGG ∥ and K ≥ 1 a bound on ∥B∥.
Lemma 4. In this notation
V (∞) ≤ τ p2 /m,
V (t) ≤

(5)

2p2
(t + 4τ )(1 + tK)2 e2bt + 8ptKebt k/m.
m
q

(6)

When D is empty one can replace b by (∥B∥ − 1)+ and omit (1 + tK)2 .
Proof. Call u ≥ 0 a bound for differences of g if |g(x) − g(y)| ≤ j uj 1xj ̸=yj . Then E(g) ≤ ∥u∥2
by conditional variance, also on a constrained state space. With x fixed, gx (y) = m−1 F (x)T F (y)
√
has bound u = AT 1/m of norm at most p/ m. The same bound works in x with y fixed.
Conditioning on the first independent sample proves (5).
Freeze D at its initial colors and write Qt for this semigroup. Couple two such processes
by common clocks and maximal couplings at each update. The vector z of disagreement
probabilities satisfies
P

zD (t) = zD (0),

′
zG
≤ (BGG − I)zG + BGD zD (0).

Variation of constants gives a nonnegative linear upper bound z(t) ≤ Lt z(0) with ∥Lt ∥ ≤
(1 + tK)ebt =: L(t). Indeed the diagonal blocks are the identity and et(BGG −I) , and the integral
block has norm at most tKebt . Without frozen sites take L(t) = et(∥B∥−1)+ . Consequently Qt gx
has difference bound LT
t u.
For the frozen process Y with Y0 = X0 , the conditional variance of gx (Yt ) from x is at most
tL(t)2 p2 /m. To see this, differentiate Qs [(Qt−s gx )2 ](x) and integrate from 0 to t. The derivative
averages the sum over active sites of the expected squared update differences, bounded by
2
T
∥LT
t−s u∥ . The conditional mean Qt gx (x) as a function of x has difference bound u + Lt u. Its
variance under the original π is at most 4τ L(t)2 p2 /m by (1). This proves the claimed first term
even without its factor two for the frozen statistic.
Finally couple X and Y from the same configuration. On D bound disagreement probabilities
by one and on G use the same differential
√ inequality with this forcing. A disagreement on D needs
√
bt k.
at least one clock ring, so ∥zD (t)∥ ≤ t k. On G the integral bound gives
∥z
(t)∥
≤
tKe
G
p
Thus the expected absolute difference of the statistics is at most 2ptKebt k/m. Their difference
is bounded by two. Apply Var(U + W ) ≤ 2 Var U + 2EW 2 to conclude.
Here is the form we will use twice. Set L = log n. Suppose 1 ≤ T ≤ L and p, K, τ are
bounded above by fixed powers of L. If
R = log

m
,
max(1, k)

R/ log L −→ ∞,

take r = ⌊R/64⌋, N = ⌈bT ⌉. At the sampling times in Lemma 3 we have bt ≤ r. Equations (5)
and (6) give, uniformly for large n,
−R/4

V (T ) + V (∞) ≤ e

3

R2
+ 4 exp − 15
2 bT

!

.

(7)


Indeed, even after multiplication by 7r the terms before the approximation error are bounded
by a fixed polynomial in L times e4r−R/2 . Also r ≥ R/128 and N ≤ 2bT . No property of the
frozen process at time T enters this estimate.

4

Interaction strength and activity

Write Z−i for the partition function with vertex i removed. Define
ui = log

Z
1X
−
Jij ,
qZ−i q j

fi = 1xi =1 − 1/q,

v=

q−1
.
q2

(8)

Color symmetry gives Varπ fi = v. We need an estimate in each of two directions.
Proposition 5. The ui are nonnegative. For every set S of vertices with ui ≤ h on S, h ≥ 1,
one has
E(fi )
≤ qe−ui /2 (i ∈ V ),
∥JSS ∥ ≤ 223 q 2 h.
(9)
v
Proof. On the graph without i expand each edge factor as 1 + (eJab − 1)1xa =xb . This gives the
Q
random cluster law on edge subsets A proportional to q c(A) ab∈A (eJab − 1), where c(A) counts
components including isolated vertices. Conditional on A, color the components independently
P
and uniformly. With zC = j∈C Jij for a component C,
eui = EA

Y

g(zC ),

g(z) = e−z/q (ez + q − 1)/q.

C

Here log g is convex, vanishes with its derivative at zero and is superadditive on the positive
half line by integrating its increasing derivative. In particular ui ≥ 0. This formula also shows
that ui increases weakly with every interaction. For edges away from i, opening an edge merges
components or leaves them intact. The cluster laws are ordered since the odds of opening
an edge given the others are eJab − 1 if its ends are already connected, and 1/q times this
otherwise. Coupling successive conditional updates from empty edge sets proves the ordering
by convergence on the positive edge supports. Finally,
ui (λJ) ≤ λui (J)

(0 ≤ λ ≤ 1),

(10)

by the ordering off i, then convexity of log g and concavity of xλ . Deleting vertices outside S
has the same effect on ui for i ∈ S as isolating them.
Let pa be the conditional probability of color a at i. For a ̸= b,
√

Eπ pa pb =

EA

Q

C g2 (zC )
,
qeui

g2 (z) = e−z/q (2ez/2 + q − 2)/q.

Indeed the law off i contains the sum of the q weights at i, which cancels the denominator in
the square root. Each component now receives half the field for either of two colors. We have
g22 ≤ g for z ≥ 0. With y = ez/2 the derivative of log g − 2 log g2 equals
(y − 1){2y 2 + q(q − 1)y − (q − 1)(q − 2)}
≥ 0.
q(y 2 + q − 1)(2y + q − 2)
√
Both functions start at one. Cauchy Schwarz gives Eπ pa pb ≤ e−ui /2 /q. Summing Eπ p1 pb over
b ̸= 1 proves the first inequality of (9).
For the norm bound work on S with interactions W = JSS /(128qh). Use µ for this smaller
Potts law. By (10) its costs are at most 1/(128q). For a site i define
Ha =

X

Wij (1xj =a − 1/q),

Zi∗ = q −1

X
a

j

4

eHa .


The fields sum to zero. Under the law with i removed the expectation of Zi∗ is the exponential
of its cost, while under µ the law off i is tilted by Zi∗ . Hence
Eµ (1 − 1/Zi∗ ) ≤ 1/(128q).
If any |Ha | ≥ 1/2, then Zi∗ ≥ 1 + 1/(16q), using ex − 1 − x ≥ 1/16 for |x| ≥ 1/2. Consequently
this bad event has probability at most 17/128. In addition Wij < 1, since a single edge of
weight one has g(1) ≥ 1 + 1/(16q) by the same field bound and log g(1) > 1/(128q).
Let Ii = 1xi =1 , pi = Eµ [Ii | x−i ] and Ri = Ii − pi . The diagonal of the Gram matrix of the
residuals is at most v. For i ̸= j,
Eµ Ri Rj = −Eµ Covµ (pi , Ij | x−j ).

(11)

Indeed Ii is measurable off j and Rj has zero conditional mean. The conditional covariance is
pj (1 − pj ) times the difference between pi with xj = 1 and its conditional average with xj =
̸ 1.
The difference is always nonnegative.
On the event that the fields at both sites are good we have pj (1 − pj ) ≥ v/16, since each
probability is at least 1/(4q). For each color b ̸= 1 interpolate linearly in the fields at i from
xj = b to xj = 1. At every point the fields differ from the actual ones by at most Wij in
each coordinate, so their range is at most three. Each probability is at least 1/(27q). If
p and p′ denote the probabilities of colors 1 and b, the derivative of p in the interpolation
parameter on [0, 1] is Wij p(1 − p + p′ ) ≥ Wij v/729. The conditional covariance, evaluated at
this configuration, is therefore at least Wij v 2 /(16 · 729). This pointwise argument needs only
the actual configuration to be good. The event has probability at least half. Thus
Eµ Ri Rj ≤ −Wij v 2 /23328.
Taking a nonnegative unit vector maximizing the quadratic form of W gives 0 ≤ v−∥W ∥v 2 /23328
by positivity of the Gram matrix. Such a vector exists by taking absolute values, also for the
eigenvalue of largest modulus. Since v ≥ 1/(2q), rescaling gives (9).

5

Proof of the Potts bound

Take T = cL, c = 2−40 q −3 . If τ > 4T then d(T ) ≥ e−1/4 /2 > 1/3. Otherwise (1) and (9) imply
max ui ≤ 2 log(4qT ).
i

In particular K = max(1, ∥B∥) grows at most logarithmically in L by (9) and the entrywise
bound 0 ≤ B ≤ J.
Let mj = #{i : ui ≥ j} for integers j ≥ 0. The sum of the successive drops in log max(1, mj )
P
is L. Since h≥1 h−2 < 2, some j with mj > 1 satisfies, for h = j + 1,
R = log

mj
L
≥ 2.
max(1, mj+1 )
2h

(12)

Test all m = mj sites of cost at least j, using (8). In Lemma 4 freeze just those of cost at least
j + 1, even though they remain in the test. Then k = mj+1 , p = 1, and we may use
w = v,

a = qe−j/2 ,

b = 223 q 2 h.

The condition for (7) holds since h = Oq (log L). Substituting (12) into (7) gives the respective
lower bounds on the two decay exponents
L
,
8h2

L
240 cq 2 h5
5

.

(13)


Both expressions dominate 4aT , since h5 e−(h−1)/2 ≤ 105 by maximizing at h = 10. Both tend
uniformly to infinity. Thus (3) gives d(T ) ≥ 1 − o(1) in this case.
For the sharp assertion take any fixed 0 < ε < 1/2, T = (1/2 − ε)L and again dispose of
τ > 4T by (1). Test all sites without freezing. We may take a = 1 by conditional variance,
p = 1, w = v. Lemma 4 gives V (T ) + V (∞) ≤ n−1+o(1) , so (3) applies. At J = 0 the discrete
transition is diagonal in a product orthonormal basis with the constant as first vector at each
site. A tensor with s nonconstant
factors has eigenvalue 1 − s/n. At any fixed starting state the
( )
sum of squares in this group is ns (q − 1)s by completeness. Hence the squared L2 (π) distance
of the density from one after l steps is at most [1 + (q − 1)e−2l/n ]n − 1, which tends to zero at
l = ⌈(1/2 + ε)nL⌉.
Finally the number of updates by time T is Poisson with mean nT . By convexity and
monotonicity of the discrete worst distance ddisc ,
d(T ) ≤ ddisc (l) + P{Pois(nT ) < l}.

(14)

Taking l = ⌊nT /2⌋ for the order bound and l = ⌊(1 − ε)nT ⌋ for the sharp bound proves
Theorem 1.

6

Proper colorings

Here is a different source of slow observables for the second model of Problem 1.1. At a vertex i
of degree di > 0 put
1 X
fi =
(1x =1 − 1/q).
di j∼i j
At an isolated vertex take the centered indicator itself. These are centered by color symmetry.
With probability 1/q the vertex has color one and all its neighbors avoid it, so
Varπ fi ≥ q −3 ,

E(fi ) ≤ 1/ max(1, di ).

(15)

The first inequality also holds at isolated sites. The second follows by summing squared single
update differences. The matrix of averaging weights has row sums one and column sums at
most 1 + ∆, where ∆ is the maximum degree. Its norm, even after restricting to selected rows,
is at most 1 + ∆ by Cauchy Schwarz.
Put T = cL/ log L, c = 2−20 q −4 , and suppose τ ≤ 4T as before. By (15), ∆ ≤ 4q 3 T . Group
the vertices using mj = #{i : 1 + di ≥ 2j }, j ≥ 0. For large n there are at most 4 log L possible
nonzero successive drops in log max(1, mj ). Thus for some j, writing h = 2j ,
mj
R = log
≥ L/(4 log L) = T /(4c).
max(1, mj+1 )
Test the mj observables and freeze the mj+1 sites, using the original neighborhoods in the test.
Here p = K = 1 + ∆ suffice. On the complement of the frozen set the adjacency norm is at
most b = 2h. Take w = q −3 , a = 2q 3 /h in (2).
By (7) the two exponents are at least
T /(220 c2 h).

T /(16c),

Each exceeds 2aT + 20 log(2q) for large n. For the second, use h ≤ 1 + 4q 3 T ≤ 5q 3 T and
220 q 8 − 4q 3 > 100q 3 log(2q). It follows from (3) that d(T ) > 1/3, also true if τ > 4T by (1).
Equation (14) proves Theorem 2.
The loss here comes from the number of degree scales. In the ferromagnet the decay in (9)
pays for a summable allocation of the drops in (12). At degree h the test in (15) gives only an
inverse linear rate. For example, the same proof removes the iterated logarithm if the degrees
plus one occupy a bounded number of dyadic intervals, with a constant depending on that
number and q. Indeed then a drop of at least L divided by that number is available, and one
may use T equal to cL divided by that number.
6


7

The half constant from local tests

There is another regime where the sharp bound holds, even at strong coupling. Suppose the
maximum degree stays bounded and for every fixed C the largest graph ball of radius ⌈C log n⌉
has no(1) vertices. Both models qualify on such graphs, with no restriction on the magnitudes
of the nonnegative interactions. Growth conditions also appear in cutoff theorems [5]. The next
argument for the lower bound needs no spatial mixing hypothesis.
Theorem 6. On these graphs suppose there are m = n1−o(1) tests satisfying (2) with fixed
w, a > 0 and ∥A∥ = no(1) or smaller. Then
tmix
1
≥
.
n log n
2a

lim inf
n→∞

In particular the lower constant 1/2 holds in both models.
Proof. Use D = ∅ in the proof of Lemma 4 and take B to be adjacency. In the bound for
z(t) one can truncate every entry of et(B−I) at one. Indeed z(0) is a zero or one vector. If any
contributing entry is truncated, the new bound on that coordinate is already at least one.
For t ≤ C0 log n, choose C > 2eC0 (1 + ∆) uniformly. The sum in any row of the truncated
matrix over distances beyond l = ⌈C log n⌉ is at most
X (t∆)j
j>l

j!

≤

X

2−j .

j>l

Inside the ball use the entry bound one. By symmetry the norm is no(1) uniformly in this
time range. This replaces L(t) in both variance estimates in the proof of Lemma 4, using
the uniform bound also at intermediate times. At T = (1/2 − ε)L/a, either τ > 4T or
V (T ) + V (∞) ≤ n−1+o(1) . Equations (1), (3) and (14) give the result. Single site color
indicators centered at 1/q allow a = 1 by conditional variance, even for proper colorings.
For example, consider discrete tori of fixed dimension and fixed translation invariant nearest
neighbor interactions, with n denoting volume. Along any subsequence with a local limit ν of
the equilibrium measures put
i Eν Var(f | x−i )

P

γ = inf
f

Varν f

,

where f ranges over functions of finitely many sites with positive variance. The same definition
applies to uniform proper colorings. Then along that subsequence the lower constant is at least
1/(2γ), interpreted as infinity when γ = 0. Indeed the single site conditional rule passes to
the limit by testing against cylinder events off the site, since it depends only on the neighbors.
For any a > γ choose a fixed test with smaller quotient. The finitely many terms in its energy
and its variance converge by locality. Center and rescale it to have absolute value at most one
with variance bounded below. All translates qualify, and their matrix of difference bounds has
bounded row and column sums. Apply Theorem 6 and decrease a to γ. At sufficiently high
temperatures, Sly and Yang [6] obtain the much more precise Potts cutoff location in terms of
the decay of color bias. We do not need an identification of their rate with γ.

7


8

Verification scope

The proofs use no numerical input. The accompanying exact computations use rational edge
parameters r with eJ = r2q so that both the centering and the split field in Proposition 5 are
rational. They compare direct resampling with the cluster expansion, check (11), compare
frozen and original chains, and reconstruct the two overlap moments on small chains at integer
steps.
Here is the precise relation of the formal calculation to Lemma 3. For a difference of two
positive rational atomic measures on [0, 1] of mass at most one each, write vl for the moment of
degree l. If |vl | ≤ δ through degree r, then for rational z ≥ 1 the formal bound is
2 + z + z −1
vN z ≤ 7 δz + 4
4
r

r

r

!N

.

Indeed |S|/2 in Lemma 3 can be generated by N steps of a reflected walk with holding probability
1/2. The recurrence for Cj propagates the mixed moments of xl Cj by exactly this walk. Its
tail is bounded using z j + z −j , an eigenfunction of the reflected transition. The Lean proof
also checks the endpoint bounds on Cj and selected algebra in Proposition 5. The spectral
identification, probability estimates, real analysis and mixing theorems are paper proofs.

References
[1] Y. Peres. Universal lower bound for Potts. In Markov chain mixing times, American Institute
of Mathematics, workshop of June 2016, Problem 1.1.
[2] J. Ding and Y. Peres. Mixing time for the Ising model: a uniform lower bound for all graphs.
Ann. Inst. Henri Poincaré Probab. Stat. 47 (2011), 1020 to 1028. See the appendix in arXiv
0909.5162v2 (2013).
[3] T. P. Hayes. A simple condition implying rapid mixing of single site dynamics on spin
systems. FOCS (2006), 39 to 46.
[4] T. P. Hayes and A. Sinclair. A general lower bound for mixing of single site dynamics on
graphs. Ann. Appl. Probab. 17 (2007), 931 to 952.
[5] E. Lubetzky and A. Sly. Cutoff for general spin systems with arbitrary boundary conditions.
arXiv 1202.4246v3 (2012).
[6] A. Sly and S. Yang. Information percolation and cutoff for Potts Glauber dynamics. arXiv
2608.26259v2 (2026).
[7] S. Sachdeva and N. K. Vishnoi. Faster algorithms via approximation theory. Foundations
and Trends in Theoretical Computer Science 9 (2014), 125 to 210, Section 3.

8
