# Markov type controls maximal displacement

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5M83FN6Y0E9VBRPV/](https://airr.science/papers/ARR-2026-5M83FN6Y0E9VBRPV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5M83FN6Y0E9VBRPV/ARR-2026-5M83FN6Y0E9VBRPV-v1.pdf](https://airr.science/papers/ARR-2026-5M83FN6Y0E9VBRPV/ARR-2026-5M83FN6Y0E9VBRPV-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5M83FN6Y0E9VBRPV` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave95
- **AIRR-RATING-1.4 Screening:** 8.30/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265m83fn6y0e9vbrpv.v1](https://n2t.net/ark:/77985/a1arr20265m83fn6y0e9vbrpv.v1)

## How to Cite

> Lluis Eriksson (2026). Markov type controls maximal displacement. AIRR.SCIENCE, ARR-2026-5M83FN6Y0E9VBRPV (v1). https://airr.science/papers/ARR-2026-5M83FN6Y0E9VBRPV/

```bibtex
@article{arr_2026_5m83fn6y0e9vbrpv,
  author  = {Lluis Eriksson},
  title   = {{Markov type controls maximal displacement}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5M83FN6Y0E9VBRPV (v1)},
  url     = {https://airr.science/papers/ARR-2026-5M83FN6Y0E9VBRPV/},
}
```

## Abstract

We prove that Markov type implies maximal Markov type at the same exponent in every metric space. At exponent two the maximal constant is at most 88e/3 times the ordinary constant. The proof selects a state on a geometrically stopped path. It increases the holding times of the walk in proportion to the density of this selection law relative to stationarity. A scalar capacity estimate controls the effect of this change on the endpoint distribution. We also determine the sharp leading loss when every holding multiplier is capped at b and the mean horizon t satisfies t/b. The loss in the moment is asymptotic to t/(2b), already forced by a chain on two states.

## Full Text

AIRR.SCIENCE · ARR-2026-5M83FN6Y0E9VBRPV v1 [Mathematics] 17 Dec 2026

Markov type controls maximal displacement
Lluis Eriksson
17 December 2026
Abstract
We prove that Markov type implies maximal Markov type at √
the same exponent in every
metric space. At exponent two the maximal constant is at most 88e/3 times the ordinary
constant. The proof selects a state on a geometrically stopped path. It increases the holding
times of the walk in proportion to the density of this selection law relative to stationarity. A
scalar capacity estimate controls the effect of this change on the endpoint distribution. We
also determine the sharp leading loss when every holding multiplier is capped at b and the
mean horizon t satisfies t/b → ∞. The loss in the moment is asymptotic to t/(2b), already
forced by a chain on two states.

1 The maximal question
Let Z be a stationary reversible Markov chain on a finite set S, and let f map S into a metric
space (X, dX ). Write d(i, j) = dX (f (i), f (j)) and Dk = d(Z0 , Zk ). For 1 ≤ p < ∞, Ball’s
Markov type constant Mp (X) is the least M such that
EDnp ≤ M p n ED1p
for every such chain, map and positive integer n [1]. Define Mpmax (X) by replacing Dn on the
left by max0≤k≤n Dk . Allow either constant to be infinite.
Theorem 1. For every metric space and 1 ≤ p < ∞,
{

Mp (X) ≤ Mpmax (X) ≤

(88e/3)1/p Mp (X),
√
88e/3 Mp (X),

1 ≤ p ≤ 2,
2 ≤ p < ∞.

(1)

In particular the factor for every p ≥ 2 is less than nine.
Naor, Peres, Schramm and Sheffield asked for this implication in Section 8, item 8 of their 2004
preprint [5]. Their arguments give maximal estimates in several geometric settings. Hutchcroft
asked the exponent two question at the AIM workshop on metric embeddings [3]. One motivation
comes from escape estimates on random networks, where the full trajectory matters [4, Section
3.2].
A walk may make a large excursion and return before observation. Our proof uses the freedom
to apply Markov type to a second chain on the same set. Its transition probabilities depend on
which states are likely to witness a large excursion. The law of this second chain is fixed before
sampling it.
The difficulty is that the point of largest displacement can depend on the future. We first
separate off a scalar martingale. The remaining maximum is that of a deterministic function of
the current state, namely its expected distance to a fresh geometric endpoint. A bound on the
chance of visiting each level set of this function lets us change the clock without losing control
of the original walk.


Lluis Eriksson

Markov type and maximal displacement

2 A comparison at one time scale
Write P for the transition matrix and π for the stationary law. Remove states of zero mass.
We allow reducibility, periodicity and coincident images under f . Independently choose G with
1
P(G = k) =
1+t

(

t
1+t

)k

(k ≥ 0),

EG = t > 0.

For a function w ≥ 1 let W = diag(w) and
Pw = I + W −1 (P − I),

mw (i) = πi wi .

(2)

At i we run one step of P with probability 1/wi and otherwise stay put. The measure mw is
reversible since mw (i)Pw (i, j) = πi P (i, j) for i =
̸ j. We retain its total mass in the endpoint
cost
∑
Cp (w) =
mw (i)EPi w d(i, ZG )p ,
Xp = EPπ max Dkp .
0≤k≤G

i

Here and below, the constant function 1 gives the original walk.
Theorem 2. For every p ≥ 1 there is a w ≥ 1 with
Xp ≤ kpp max{Cp (1), Cp (w)},

kp =

i πi wi ≤ 7/6 such that

∑

⎧
⎨(88/3)1/p ,

√
p
⎩
+ 21−2/p 35/3,
p−1

p < 2,
p ≥ 2.

(3)

The same statement holds for every finite pseudometric d.
Proof of Theorem 1 from Theorem 2. The first inequality of (1) follows by keeping the last
term. For the other direction assume Mp (X) finite. Apply its defining inequality to Pw started
with the normalization of mw , multiply by the total mass and average over G. The contribution
at zero vanishes. Thus
Cp (w) ≤ Mp (X)p t

∑

mw (i)Pw (i, j)d(i, j)p = Mp (X)p t EPπ D1p .

i,j

The same bound holds at w = 1. Take t = n. Independence and P(G ≥ n) = (1 + 1/n)−n ≥ e−1
give E maxk≤n Dkp ≤ eXp . It remains to bound e1/p kp when p ≥ 2. As a function of x = 1/p it
is
√
ex
+ 2 35/3 e(1−2 log 2)x .
1−x
Both summands
are convex on [0, 1/2]. At zero its value is less than eight. At 1/2 its square is
√
e(2 + 35/3)2 ≤ 88e/3 by the quadratic inequality in Section 5. Since 24/11 < e < 30/11 by
the exponential series, the claim follows.
Scope of the comparison. No geometric assumption on X enters (3). The freedom to change
holding probabilities is important even when X has just two points. Section 7 measures exactly
the leading cost of restricting this freedom. We do not assert optimality of the constants in (1).
For instance, summing step lengths already gives constant one at p = 1 for every nontrivial
space.

2


Lluis Eriksson

Markov type and maximal displacement

3 A state selected from a path
Use the original chain and put
R = A−1 =

A = I + t(I − P ),

1 ∑
t
1 + t k≥0 1 + t
(

)k

P k.

Thus R is the kernel at G. Both operators are symmetric in L2 (π) and
E(u) = ⟨u, Au⟩π =

∑

πi u2i +

i

t∑
πi P (i, j)(ui − uj )2 .
2 i,j

Choose any random state I∗ among Z0 , . . . , ZG , with law µ under the stationary start. The
choice may use the entire path. Set ρi = µi /πi and D = diag(ρ). The event I∗ = i requires at
∑
least one visit to i. The expected number of visits is k≥0 P(G ≥ k)πi = (1 + t)πi . Thus
∑

0 ≤ ρi ≤ 1 + t,

πi ρi = 1.

(4)

i

Lemma 3. For every real function u on S,
∑
i

µi u2i ≤ Eπ max |u(Zk )|2 ≤ 4E(u).
k≤G

Proof. The first inequality holds pathwise before taking expectations. We give a finite proof of
the capacitary strong type estimate on the right, a form of the classical inequality in [2, Section
2]. Passing to |u| can only decrease the energy, so take u ≥ 0.
For B ⊆ S write HB (i) = Pi (Zk ∈ B for some k ≤ G). On B we have HB = 1. Elsewhere
HB = tP HB /(1 + t) by the first step rule. Thus AHB vanishes outside B and is nonnegative
on B. Its integral is ⟨1, HB ⟩π since A1 = 1. In particular, if B ⊇ B ′ then
⟨HB , AHB ′ ⟩π = ⟨1, HB ′ ⟩π .
List the positive values of u as r1 < · · · < rm , put r0 = 0 and let δj = rj − rj−1 . Write
∑
Hj = H{u≥rj } , cj = ⟨1, Hj ⟩π and V = j δj Hj . By nesting and symmetry,
E(V ) =

∑
i,j

j

⟨u, AV ⟩π ≥

∑

δj rj cj ≥ 21 E(V ).

δi δj cmax(i,j) =

∑

2
(rj2 − rj−1
)cj = Eπ max u(Zk )2 ,
k≤G

j
2 ) = r 2 . The second
For the first line, each path with largest value rk contributes j≤k (rj2 − rj−1
k
line uses the support of AHj . Expanding 0 ≤ E(2u − V ) now gives E(V ) ≤ 4E(u), including the
empty list case.

∑

3


Lluis Eriksson

Markov type and maximal displacement

4 From the maximum to two endpoint laws
Fix p ≥ 2 for now. Define di (j) = d(i, j) and the expected displacement
gi = (Rdi )(i) = Ei d(i, ZG ).
Choose I∗ to maximize g along the original stopped path, breaking ties by any fixed ordering of
states. With µ, ρ, D as above,
∥g∥pLp (µ) = Eπ max g(Zk )p .

(5)

k≤G

A martingale with the initial state fixed. At time k observe Z0 , . . . , Zk and the events
{G < j} for j ≤ k. Write Nk for the conditional expectation of DG given these observations.
On {G ≥ k} the remaining lifetime has the original geometric law. Hence Nk = (RdZ0 )(Zk )
there. The conditional triangle inequality yields
Dk ≤ Nk + g(Zk )

(0 ≤ k ≤ G).

Doob’s inequality and (5), with q = p/(p − 1), imply
Xp1/p ≤ qCp (1)1/p + ∥g∥Lp (µ) .

(6)

Indeed, for the maximum N ∗ up to any fixed time, the first crossing of r gives rP(N ∗ ≥ r) ≤
E[DG 1{N ∗ ≥r} ]. Integrating against prp−2 dr gives E(N ∗ )p ≤ qE[DG (N ∗ )p−1 ]. Apply Hölder and
increase the time bound. No conditioning at the selected maximum is involved.
The modified walk. Given a ≥ 0, take w = 1 + aρ and set
Sa = (A + aD)−1 ,

Rw = Sa W,

hi = (Rw di )(i),

K = Sa D.

The kernel at G for Pw is Rw because I + t(I − Pw ) = W −1 (A + aD). Thus Sa is entrywise
nonnegative and aK1 ≤ 1 since Rw = Sa + aK. The resolvent identity R = Sa + aSa DR gives
g ≤ h + aKg.

(7)

In row i, the term involving R uses (Rdi )(j) ≤ d(i, j) + gj . The part containing d(i, j) combines
with Sa di to give hi .
Lemma 4. For H = 4/(1 + 4a) one has ∥Ku∥L2 (µ) ≤ H∥u∥L2 (µ) .
Proof. Put v = Ku. Pair (A + aD)v = Du with v in L2 (π) and use Lemma 3 to obtain
⟨u, v⟩µ = E(v) + a∥v∥2L2 (µ) ≥ (1/4 + a)∥v∥2L2 (µ) .
The left side is at most ∥u∥L2 (µ) ∥v∥L2 (µ) . This proves the claim, including the case of zero norm.
Columns of K with µi = 0 vanish.

4


Lluis Eriksson

Markov type and maximal displacement

5 The quadratic comparison
Here p = 2. Use the symmetric joint measure Jij = πi wi Rw (i, j), with marginals mw . Symmetry
follows by averaging detailed balance for the powers of Pw . The mass of J is 1 + a. Put
∑

M=

µi gi2 ,

B=

∑

i

µi gi hi ,

T = ⟨g, Kg⟩µ ,

c = 1 + 4a.

i

By (7) and Lemma 4,
M ≤ B + aT,

T ≤ HM,

M ≤ cB.

(8)

The last step uses 1 − aH = 1/c. Define
L=

1+t
,
1 + a(1 + t)

Fi =

ρi
gi .
wi

The function z ↦→ z/(1 + az) is increasing on [0, ∞), so ρi /wi ≤ L by (4). Consequently
∑

Jij Fi2 =

∑

Jij Fi Fj =

∑

i,j

∑

µi (ρi /wi )gi2 ≤ LM,

i

i,j

µi gi (Sa Dg)i = T.

i

The second identity controls the cost of using both ends of a transition. In fact symmetry gives
∑
2B = i,j Jij (Fi + Fj )d(i, j). Cauchy’s inequality yields
4B 2 ≤ C2 (w)

∑

Jij (Fi + Fj )2 ≤ 2C2 (w)(LM + T ).

i,j

Together with (8), this proves the estimate
2M ≤ (c2 L + 4c)C2 (w)

(9)

by cancellation when M > 0. The case M = 0 is immediate. The coefficient of L in (9) will
give the sharp leading constant in Section 7.
Completing the argument at exponent two. Take a = 1/6. Then
L ≤ 6 and 3M ≤ 35C2 (w). For x, y, z ≥ 0 with x ≤ y + z,

∑

i πi wi = 7/6, c = 5/3,

15x2 ≤ 40y 2 + 24z 2 ,
40y 2 + 24z 2 − 15(y + z)2 = (5y − 3z)2 .
√
√
√
By (6) we may use x = X2 , y = 2 C2 (1) and z = M . This gives
15X2 ≤ 160C2 (1) + 280C2 (w) ≤ 440 max{C2 (1), C2 (w)}.
√

The unrounded bound in (6) gives k2 = 2 + 35/3. For 1 ≤ p < 2, apply the same proof to
dp/2 , a pseudometric by subadditivity of the power. All three second moments then become the
required p moments.

5


Lluis Eriksson

Markov type and maximal displacement

6 Higher moments
We record an estimate valid for all p ≥ 2, using the original g from Section 4. Set q = p/(p − 1),
H = 4/(1 + 4a), θ = aH and L = (1 + t)/(1 + a(1 + t)).
Proposition 5. With w = 1 + aρ one has
(

(1 − θ2/p )∥g∥Lp (µ) ≤ 2−1/p Lq−1 + H q−1

)1/q

Cp (w)1/p .

(10)

Proof. The row masses of aK are at most one. Jensen with the missing mass placed at zero
gives |aKg|p/2 ≤ aK(g p/2 ) pointwise. By Lemma 4,
∥aKg∥pLp (µ) ≤ θ2 ∥g∥pLp (µ) .
Write M = i µi gip and B = i µi gip−1 hi . Multiplying (7) by g p−1 and integrating against µ
gives (1 − θ2/p )M ≤ B by Hölder.
∑
∑
Set Fi = (ρi /wi )gip−1 . Then 2B = i,j Jij (Fi + Fj )d(i, j) and i,j Jij Fiq ≤ Lq−1 M . To
∑

∑

p/2

bound the mixed term, put ui = gi
∑

and ri = ρi /wi . There are two estimates

Jij ri rj ui uj = ⟨u, Ku⟩µ ≤ HM,

i,j

∑

∑
√
Jij ri rj ui uj ≤
Jij ri u2i = M.

i,j

i,j

The second line uses equal marginals. Hölder with weights q−1 and 2−q bounds
q/2

by H q−1 M , since Fi
exponent q/2,

q/2
i,j Jij (Fi Fj )

∑

q/2

= ri ui . For q = 2 only the first line is needed. By subadditivity at
(Fi + Fj )q ≤ Fiq + Fjq + 2(Fi Fj )q/2 .

Apply Hölder to the formula for 2B. This gives 2B ≤ Cp (w)1/p [2(Lq−1 +H q−1 )M ]1/q . Combining
the bounds on B gives (10) if M > 0, and the result is trivial otherwise.
Choosing a. Write s = p/2, β = 2/5, θ = β s and a = θ/[4(1 − θ)] ≤ 1/6. Then H = 4(1 − θ)
and L ≤ H/θ. After factoring out 21/q−1/p , the coefficient of Cp (w)1/p in (10) is at most
(

H

1/p

1 + β −q/2
2

)1/q

≤

(

1 + β −1
4(1 − β)
2

√

6

)1/2

=

√

21/5.

(11)


Lluis Eriksson

Markov type and maximal displacement

Here s(q − 1) = q/2, and the second factor in (11) uses monotonicity of power means. For
the first, the function (1 − xs )/(1 − x)s is increasing on [0, 1/2] by differentiation, and its value
at 1/2 is 2s − 1 ≤ 4s−1 by (2s−1 − 1)2 ≥ 0. This gives H ≤ [4(1 − β)]s . Since 1 − θ2/p = 3/5, we
conclude that
√
1−2/p
p
∥g∥L (µ) ≤ 2
35/3 Cp (w)1/p .
Substitution in (6) proves Theorem 2.

7 The sharp loss under a cap on holding times
For b ≥ 1 let Wb consist of all 1 ≤ w ≤ b with

i πi wi ≤ 7/6. Write

∑

Xp
,
P,π,d sup Cp (w)

Λp (t, b) = sup

w∈Wb

where the outer supremum ranges over finite stationary reversible chains and pseudometrics
with positive denominator. Unlike Theorem 1, this comparison uses a single time scale and no
increment energy.
Theorem 6. For every fixed 1 ≤ p < ∞ and all t > 0, b ≥ 1,
Λp (t, b) ≥

(t + 2)(b + t)
,
2b(1 + t)

Λp (t, b) ∼

t
2b

as t/b → ∞.

(12)

The asymptotic formula holds along every such sequence of real parameters.
Proof. First suppose p ≥ 2. Once t/b is large, a = (b − 1)/(1 + t) lies in [0, 1/6]. The choice
w = 1 + aρ belongs to Wb by (4). We have L = (1 + t)/b → ∞, H ≤ 4 and θ → 0. By (6) and
(10),
(
)1/q
1
−1/p
q−1
q−1
Λp (t, b)1/p ≤ q +
.
2
L
+
H
1 − θ2/p
Since (q − 1)/q = 1/p, the right side is asymptotic to (t/(2b))1/p . This proves the upper estimate.
For p < 2 apply the quadratic estimate to dp/2 with the same admissible set of clocks.
For the converse, put the discrete metric on two points and let both rows of P equal
π = (1 − ε, ε) with 0 < ε < 1. The maximum is one precisely when both points occur. Summing
the probabilities of a switch from each initial state gives
1
1
Xp = tε(1 − ε)
+
.
1 + tε 1 + t(1 − ε)
(

)

7


Lluis Eriksson

Markov type and maximal displacement

For w = (w0 , w1 ) the two switch probabilities per step are ε/w0 and (1 − ε)/w1 . Inverting
the two by two matrix I + t(I − Pw ) gives
Cp (w) =

2tε(1 − ε)
.
1 + t(ε/w0 + (1 − ε)/w1 )

This is increasing in both weights. Even if the mean budget is dropped, the endpoint cost is at
most its value at (b, b). Therefore
Xp
supw∈Wb Cp (w)

≥

(2 + t)(b + t)
.
2b(1 + t + t2 ε(1 − ε))

Let ε decrease to zero at fixed t, b to obtain (12). The lower bound divided by t/(2b) tends to
one as t/b → ∞, proving the theorem.
What the example measures. When t is large and tε is small, a rare state may be visited
with probability about tε but observed at the endpoint with probability only ε. Increasing the
holding multiplier at that state increases its endpoint weight while leaving the stationary flow
unchanged in the measure mw . The factor two counts both directions of a crossing. In the
upper bound it comes from symmetry of J, which allows the two endpoint contributions to be
estimated together.

8 A finite calculation and verification scope
For a small example take t = 3, p = 2 and assign positions 0, 1, 3 on the real line to the three
states. Normalize each row of the first matrix below to obtain P . The second is the resulting
kernel R at G.
⎛

⎞

1 2 1
⎜
⎟
⎝2 1 1⎠ ,
1 1 0

⎛

π = 15 (2, 2, 1),

⎞

10 6 3
1 ⎜
⎟
R=
⎝ 6 10 3⎠ .
19
6 6 7

Multiplication by the respective distance rows gives g = (15, 12, 30)/19. The third state wins if
visited. Otherwise the first wins if visited. The second wins only if the entire path stays there.
The probability of this last event is π2 /(1 + t(1 − P22 )) = 8/65. To hit state three from either
of the first two, the probability of success at a step is 1/4 before killing is taken into account.
Thus
(
)
152
41 61
µ3 = 51 + 45 · 37 = 19
µ1 = 455
, w = 311
(a = 1/6).
35 ,
273 , 39 , 42
In particular C2 (1) = 36/19, X2 = 1656/455 and M = 264564/164255. The last two values can
be computed by summing hitting probabilities over the squared levels of each distance row and
of g, respectively.

8


Lluis Eriksson

Markov type and maximal displacement

Exact checks. The accompanying verifier solves the finite hitting systems and both resolvents
over the rationals. For the selector it orders the states by g and takes successive differences of
the probabilities of hitting the top sets. It checks the layer identities, energy bound, preservation
of flow, resolvent equation, mixed endpoint inequality and final quadratic estimates. It also
checks the powers 4, 6, 8 on five examples, using integer powers to avoid roots.
The 405 quadratic cases combine all 45 symmetric binary matrices of order three with nonzero
row sums, three distance arrays and three pairs (t, a). These include reducible chains, periodic
chains and a distance array that identifies two states. Separate tests recover the distribution
of the visited set by determinant computations and inversion on subsets for each of the five
examples.
Formal scope. The file Maximal.lean uses only Init in Lean 4.36.0. Its arithmetic is
rational. The table gives the mathematical inputs to the main formal steps.
Lean result

Scope and inputs

nestedGram, traceBound

Nested pairings, charge bounds, selection domination and the
nonnegative expanded energy give the scalar estimate.

renewalRow

The row of the resolvent identity, positivity, stochasticity and the
triangle inequality give (7).

symBound

A nonnegative symmetric joint array and symmetric distance give
the quadratic estimate for the mixed sum.

comparison

With the preceding input data, joint marginals, density control and
the energy identity, the result is (9).

sixth, finalMoment

The rational specialization and recombination use the scalar
inequalities, including the martingale moment bound as input.

For a concrete instance, flip supplies every input to comparison on the alternating walk with
t = 1. The tie rule gives µ = (1/4, 3/4). Here M = 1/9 and C2 (w) = 65/177.
The general construction from a probability law, the martingale argument, the passage to
real exponents and the asymptotic statement are proved in the text. The finite computations
are checks on the proof and play no role as assumptions in the theorems.

References
[1] K. Ball. Markov chains, Riesz transforms and Lipschitz maps. Geom. Funct. Anal. 2 (1992), 137 to
172.
[2] M. Fukushima and T. Uemura. Capacitary bounds of measures and ultracontractivity of time changed
processes. J. Math. Pures Appl. 82 (2003), 553 to 572.
[3] T. Hutchcroft. Problem 3.2, Markov type and related problems. Metric embeddings, AIM Problem
Lists, July 2025 workshop.
[4] J. R. Lee. Relations between scaling exponents in unimodular random graphs. Geom. Funct. Anal.
33 (2023), 1539 to 1580.
[5] A. Naor, Y. Peres, O. Schramm and S. Sheffield. Markov chains in smooth Banach spaces and Gromov
hyperbolic metric spaces. Duke Math. J. 134 (2006), 165 to 197. Preprint of 2004, Section 8, item 8.

9
