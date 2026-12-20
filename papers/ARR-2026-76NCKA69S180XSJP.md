# The stationary cost of shortening queues

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-76NCKA69S180XSJP/](https://airr.science/papers/ARR-2026-76NCKA69S180XSJP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-76NCKA69S180XSJP/ARR-2026-76NCKA69S180XSJP-v1.pdf](https://airr.science/papers/ARR-2026-76NCKA69S180XSJP/ARR-2026-76NCKA69S180XSJP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-76NCKA69S180XSJP` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave57
- **AIRR-RATING-1.4 Screening:** 6.60/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202676ncka69s180xsjp.v1](https://n2t.net/ark:/77985/a1arr202676ncka69s180xsjp.v1)

## How to Cite

> Lluis Eriksson (2026). The stationary cost of shortening queues. AIRR.SCIENCE, ARR-2026-76NCKA69S180XSJP (v1). https://airr.science/papers/ARR-2026-76NCKA69S180XSJP/

```bibtex
@article{arr_2026_76ncka69s180xsjp,
  author  = {Lluis Eriksson},
  title   = {{The stationary cost of shortening queues}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-76NCKA69S180XSJP (v1)},
  url     = {https://airr.science/papers/ARR-2026-76NCKA69S180XSJP/},
}
```

## Abstract

How much does one lose by allowing only one waiting customer per server under shortest queue routing? For n exponential servers and arrival rate n n, the stationary Wasserstein error in customer units is asymptotic to C_ n^3/2(1 / n)^n/(). The constant is determined by the stationary diffusion. We show that its waiting coordinate has tail equivalent to (C_ /)x ^ x. A finite balance equation at a tilt just beyond the pooled queue singularity accounts for the factor 1/. We give explicit bounds at other loads and a separate comparison for sampling servers. These results address both approximations in Han Gan's AIM Problem 1.35.

## Full Text

AIRR.SCIENCE · ARR-2026-76NCKA69S180XSJP v1 [Mathematics] 19 Dec 2026

The stationary cost of shortening queues
Lluis Eriksson
Abstract
How much does one lose by allowing only one waiting customer√per server under
shortest queue routing? For n exponential servers and arrival rate√n − β n, the stationary
Wasserstein error in customer units is asymptotic to Cβ n3/2 (1 − β/ n)n /(eβ). The constant
is determined by the stationary diffusion. We show that its waiting coordinate has tail
equivalent to (Cβ /β)xe−βx . A finite balance equation at a tilt just beyond the pooled queue
singularity accounts for the factor 1/e. We give explicit bounds at other loads and a separate
comparison for sampling servers. These results address both approximations in Han Gan’s
AIM Problem 1.35.

1

Two costs of a rejected arrival

There are n queues, independent exponential servers of rate one, and an independent Poisson
stream of rate 0 < λ < n. Each customer joins a shortest queue, with uniform ties. At capacity
b per queue, counting service, an arrival finding all queues full leaves. Write πb for the stationary
law of the counts Qj of queues of length at least j, padded with zeros, and π∞ for unlimited
capacity. Set
ρ = λ/n,

s = n − λ,

pb = πb (Qb = n),

S=

X

Qj .

j≥1

Write W for Wasserstein distance of order one with cost j |qj − qj′ | and dTV for total variation
with the supremum over events. In particular dTV ≤ W.
√
Theorem 1. Fix β > 0 and take s = β n. There is a finite Cβ > 0 such that
P

p2 ∼ (Cβ /e)ρn ,
W(π∞ , π2 ) = Eπ∞ S − Eπ2 S ∼ λp2

√

(1)
n/β.

(2)

For the stationary diffusion (X, Y ) in (4), put Z = Y − X. Then
Cβ = lim u2 Ee(β−u)Z ,
u↓0

P(Y > x) ∼ P(Z > x) ∼ (Cβ /β)xe−βx .

(3)

The factor λp2 is the rate of refusals. The other factor in (2) is the mean lifetime of one
extra customer in a coupling. The total population is an extremal test, so the estimate is sharp
over all functions with Lipschitz constant one. The metric uses unscaled counts throughout.
The distinction between the two factors matters. Counting blocked arrivals alone misses a
√
factor of order n. Even replacing the population by a geometric tail with ratio ρ misses a
correction. Section 10 identifies the changing coefficient of that geometric term from moderate
deviations up to the last level of the capped system.

1


2

Scope and the finite comparison

The two parts of Problem 1.35 in [1] concern a cap of two and sampling k servers. We give
bounds for every load, including an explicit exponent for sampling in Section 11. The equivalent
(2) concerns the cap alone. It uses two results from Braverman [3], Theorem 1 and Lemmas
4 and 5, with his buffer parameter equal to our capacity less one. In particular, under π2 ,
√
√
((n − Q1 )/ n, Q2 / n) converges in law to the stationary solution of
√
dX = (β − X − Y )dt + 2 dB + dU,
dY = −Y dt + dU.
(4)
Here B is Brownian motion, X, Y ≥ 0, and U is the continuous regulator increasing only when
X = 0. The coordinates have finite moments of every order [2].
Banerjee and Mukherjee [2, Theorem 2.1] bound the tail of Y between exponentials. The
equivalent in (3) specifies both the decay rate and the prefactor. The rare event in [4, Theorem
2.5] is a buildup over a fixed time interval from a prescribed state. Here the state is stationary.
Other pertinent estimates include stretched exponential bounds in [7, Theorem 2.4], exponential
bounds under a small spare capacity condition in [5, Theorem 2], and the product identity in
[6, Lemma 2]. Our test functions combine a geometric weight on waiting jobs with a sum over
possible idle counts.
Stationary laws. All the routing rules considered here choose a queue stochastically no
P
longer than a uniform one. For queue lengths li , the generator G applied to i li2 is at most
λ + n − 2(1 − ρ)S, by expanding the change at each jump. The rates are bounded. The drift
criterion gives positive recurrence on the class accessible from zero, which every state can reach.
The same drift bound at finite capacities gives tightness uniformly in capacity for fixed n, λ.
For clarity, write
B0 = Q1 ,

I = n − B0 ,

D = Q2 ,

W = S − B0 ,

L = S − n = W − I.

For any j ≥ 1, flow across layer j gives EQj+1 ≤ λEQj /n, by counting arrivals to queues of
P
length at least j and departures there. For infinite capacity use bounded truncations of i>j Qi
and dominated convergence of generator increments. Thus EW ≤ ED/(1 − ρ). Finite capacity
stationary laws converge to the unlimited law by balance at each state and uniqueness. The
geometric layer bound gives convergence of means.
One coupling. Match servers in order of length and use common service clocks by rank. Add
a customer at a shortest queue in each system and sort again. Coordinate order is preserved
for ordered initial states and ordered capacities. Indeed one can always use the first rank for
arrivals, and if only the smaller system accepts, the larger is full. Order holds also for the count
vectors. Starting empty and passing to stationarity gives
W(πc , πb ) = Eπc S − Eπb S

(c ≥ b),

since S is Lipschitz and the coupling attains its difference.

2

(5)


3

A Stein identity for each extra place

Consider two copies at capacity b + 1, starting with every length equal to b in one, and with
one additional job in the other. Let τb be their meeting time. Until then there is a discrepancy
of exactly one job. Under the ordered coupling a service at the differing rank reduces the two
lengths together or removes the discrepancy if the shorter length is zero. Sorting may move
the differing rank. An arrival can remove the discrepancy only when the larger system blocks.
These rules are also the extra customer coupling of [3, Lemma 4].
Lemma 2. For every finite b ≥ 1,
W(πb+1 , πb ) = λpb Eτb ,

Eτb ≤ Hb :=

b+1
(2n)b+1 .
2n

(6)

Proof. For a test f , let g integrate Pt f − πb+1 f over t ≥ 0 for the larger capacity chain. The
finite chain converges exponentially, and Gb+1 g = πb+1 f − f . Taking πb expectations and
subtracting Gb g leaves just the missing arrival at the full state. Therefore
πb+1 f − πb f = λpb E

Z τb

f (Q+ (t)) − f (Q− (t)) dt.


0

For f = S the integrand is one. Uniformize at rate 2n. At each tick a service at the differing
rank has probability 1/(2n). A run of b + 1 such selections suffices, tracking the rank at every
step. Geometric trials in disjoint blocks give the stated bound.
Define the Erlang loss probability
Fj =

j
X

λi /i!,

B=

i=0

λn
,
n!Fn

A = λ(1 + λ)B.

For the loss chain b = 1 the busy count has weights λi /i! up to n. We shall use
Eπb D ≤ A,

λPπb (I = 0) ≤ A.

(7)

By order it suffices to prove both bounds in the unlimited system. Solve the loss chain Stein
equation Gg = Eπ1 B0 − B0 by integration as above. Its increments tj = g(j) − g(j − 1) for j ≥ 1
(set t0 = 0) are at least 1/(1 + λ). Couple adjacent counts, with an extra death at rate one
and a possible merger by arrival at rate at most λ. Their gap stays one until merger. Applying
the equation to the unlimited system adds DtB0 to the generator since only B0 − D services
remove a busy server. Thus E[DtB0 ] = λB since Eπ1 B0 = λ(1 − B) and population flow gives
Eπ∞ B0 = λ. Finally ED = λP(I = 0) there by waiting flow. In particular λPπb (I = 0) ≤ A for
all b.

3


4

Geometric weights and a finite bound

Fix b ≥ 2 and set K = (b − 1)n. Use the following notation under πb ,
[f ] = Eπb [z L f ],

df
f˙ = z ,
dz

h = n − λz,

z ≥ 1.

For r = 1, 2 let
F (r) (i) =

i
X

j r z −j ,

ψr (i) = z i F (r) (i).

j=1

In this section brackets may either use all states or restrict to W > 0. Write M = [1], T = [I],
P = λz K+1 pb .
Lemma 3. One has
T = hM + P − R,

(8)
r

r

0 ≤ [(n − I − D)(I + 1) − λzI − (z − 1)Dψr (I)].

(9)

With all states R = 0 and (9) is an equality. With the restriction, c = λPπb (W = I = 0) and


R = zc + Eπb 1{W =1}

I−1
X



z −j  ,

0 ≤ R ≤ (z + n)c,

Ṙ ≤ zc.

(10)

j=0

Proof. For z > 1 the generator of z L is (1 − 1/z)z L (I − h − λz1{L=K} ). Restriction adds an
entrance zc and subtracts an exit E[z −I 1{W =1} ] in the stationary equation. The exit rate at
W = 1 is one, so P(W = 1) = c. Dividing the correction by 1 − 1/z gives (10). Continuity
covers z = 1.
Next apply G to z W F (r) (I). Services at singletons increase I at rate n − I − D. Arrivals
when I > 0 decrease it at rate λ. Other services reduce W at rate D, and other arrivals have
zero effect since F (r) (0) = 0. Multiply by z and take expectations. On restriction the entrance
term vanishes and the exit subtracts a nonnegative amount, giving (9).
For h ≥ 0, expanding (9) at r = 1 gives
[ID] ≤ nM + hT − [I 2 ] ≤ nM + hR.

(11)

The second inequality uses [(I − h)2 ] ≥ 0 and (8). Since W ≤ (b − 1)D and LI ≤ W I,
differentiating (8) gives
hṀ = [LI] + λzM − (K + 1)P + Ṙ ≤ bnM + (b − 1)hR + Ṙ.

4

(12)


5

An explicit bound for every load

With unrestricted brackets, integration of (12) from 1 yields
M (z) ≤ (zs/h)b ,

1 ≤ z < 1/ρ,

(13)

since the logarithmic derivative of z/h is n/h. Restriction retains the cost of first filling all
servers, which matters at fixed load.
Theorem 4. Let b ≥ 2. For 1 ≤ z < 1/ρ put
Uj (z) = z −(j−1)n (zs/h)j min{1, (1 + n + z)A},

rz = 2n(zs/h)z −n .

Then
Bρ(b−1)n
≤ pb ≤ Ub (z),
1 + Bρ/(1 − ρ)

(14)


ρpb ≤ dTV (π∞ , πb ) ≤ W(π∞ , πb ) ≤ λHb Ub (z)

1
rz
+
1 − rz
(b + 1)(1 − rz )2


(15)

where the last bound requires rz < 1. Always W(π∞ , πb ) ≤ λB + A/(1 − ρ).
Proof. The stationary masses of successive values of S have ratio at least λ/ min(j, n) from
j − 1 to j by level flow. Summing backwards from bn gives the lower bound. More explicitly
the reciprocal of pb is at most


ρ−K B−1 +

K
X

ρj  ,

j=1

where the sum accounts for levels above n. For the upper bound use (13), then integrate (12)
with restricted brackets. On [1, z] the additive constant (n + z)A in M + (n + z)A absorbs both
error terms by (10). Indeed with u ∈ [1, z] and hu = n − λu,
(b − 1)hu R(u) + Ṙ(u) ≤ ((b − 1)n(n + z) + z)A ≤ bn(n + z)A.
Initially M (1) ≤ ED ≤ A. The full state contributes pb z (b−1)n to either transform. The
mean busy counts differ by λpb , proving the variation bound. Sum (6) over j ≥ b, using
Hb+i Ub+i /(Hb Ub ) = (1 + i/(b + 1))rzi . For the last assertion compare to capacity one via (5)
and (7).
In particular if ρ stays bounded below and s/ log n → ∞, take z = (n−1)/λ. Then z −n ≤ 4ρn ,
zs/h = O(n) and rz = o(1). For any fixed b ≥ 2 the logarithms of pb , dTV and W in the
theorem all equal
log B + (b − 1)n log ρ + Ob (log n).
(16)
Here and below constants may depend on the indicated lower bound on ρ. At fixed ρ the decay
rate per server is ρ − 1 − b log ρ by Stirling’s formula. When s = o(n) the leading logarithm is
−(b − 1)s under the same growth assumption, since log B = O(s2 /n + log n).

5


6

The boundary equation at capacity two

From here through Section 9, let b = 2 unless stated otherwise. Use unrestricted brackets, so
D = W and P = λz n+1 p2 . Allow z to reach (n + 1)/λ, corresponding to h = −1. This is
legitimate for a finite sum. Dots still mean differentiation in z multiplied by z. Write V = [I 2 ],
J = [W ψ1 (I)]. Expanding (9) at r = 1 gives
[IW ] = nM + (h − 1)T − V − [W ] − (z − 1)J.
Use [IW ] = Ṫ + V , [W ] = Ṁ + T and differentiate T = hM + P . The result is
(h + 1)Ṁ = (2n − h)M + (h − 2)T − 2V − (z − 1)J − (n + 1)P.

(17)

The shift by one comes from the singleton rate n − I − W . It is essential at the upper end of
the population range.
√
Lemma 5. Suppose 0 < s ≤ B∗ n for fixed B∗ > 0. For −1 ≤ h ≤ s and all sufficiently large
n,
0 ≤ P ≤ 2M,

0 ≤ T ≤ (h + 2)M,

(18)

[I ] + (z − 1)[W ψ2 (I)] ≤ Cn(h + 2)M,
√
V + (z − 1)J ≤ C n(h + 2)M.

(19)

3

(20)

The constants may depend on B∗ .
Proof. At h = −1 the left side in (17) vanishes, giving (n + 1)P ≤ (2n + 1)M . The ratio P/M
increases with z since Ṁ ≤ nM and Ṗ = (n + 1)P , proving (18). The first auxiliary identity
gives V ≤ nM + max(h, 0)T = O(nM ). The second gives
[I 3 ] + (z − 1)[W ψ2 (I)] ≤ n(2T + M ) + max(h, 0)V,
as follows by retaining just the terms n(2I + 1) + hI 2 on the positive side. This proves (19).
Now V 2 ≤ T [I 3 ]. Also [W I] ≤ CnM and [W I 2 ] ≤ Cn(h + 2)M by the same two identities.
Finally,
2ψ1 (i) ≤ i2 + 2i + (z − 1)ψ2 (i)
by shifting indices in the sum for ψ2 . Multiply by (z − 1)W and apply the preceding estimates
√
with z − 1 = O(1/ n). This proves (20).
A finite check. For orientation, here are integer parts of 106 p2 ρ−n when β = 1.
n
4
9
16
36
64
100
144
196
6
⌊10 an ⌋ 108753 99524 91871 82774 77740 74532 72294 70633
Here an = p2 ρ−n . These values follow by giving the full state weight one, solving balance in
descending order of W , then normalizing. At each level w < n, the weight at I = 0 is (w + 1)/λ
times the sum at level w + 1 by flow. Equations at I > 0 form a tridiagonal system. No
numerical estimate enters the limit argument.

6


7

Matching the two scales

View M as a function of h by substituting z = (n − h)/λ. Denote
an = p2 ρ−n ,

An (h) =

(h + 1)2
M,
n

kn (h) = (h + 1)(1 + 1/n)(1 − h/n)n .

Since Ṁ = −(n − h)∂h M and P = nan (1 − h/n)n+1 , equation (17) becomes
h+1
(−hM − (h − 2)T + 2V + (z − 1)J) .
(21)
n(n − h)
√
For 0 ≤ h ≤ s the absolute error after the first term is at most CAn (h)/ n by Lemma 5. On
√
[−1, 0], M (h) ≤ (1 + 1/n)n M (0) since L ≤ n. The error there is at most CAn (0)/ n. Integrate
from −1, where An vanishes. It follows that
A′n (h) = an kn (h) +

Z 0

An (0) = an

−1

√
kn (v) dv + O(1/ n) .


In particular the error is relative, even if an tends to zero. Applying integrating factors on [0, h]
gives
√
√
An (h)
e−Ch/ n ≤
≤ eCh/ n .
(22)
Rh
An (0) + an 0 kn (v) dv
∞
For h → ∞ in this range the denominator divided by an tends to −1
(v + 1)e−v dv = e, by
−v
domination. On v ≥ 0 use kn (v) ≤ 2(v + 1)e up to s and extend the integrand by zero beyond
s. This explains the constant in (1). It also gives a second regime without using a diffusion
limit.
√
Corollary 6. If s → ∞ and s = o( n), then p2 ∼ s2 ρn /(en).

R

Proof. Take h = s and use M (1) = 1 in the original z variable.
√
√
Now take s = β n. This time the full interval has length comparable to n, so the
exponential factors in (22) need not approach one at h = s. We first stop at a fraction of that
√
scale. For fixed 0 < u < β, putting h = u n gives
√
An (u n) −→ u2 Ee(β−u)Z .
√
Indeed n log z → β − u, and (13) bounds a power strictly greater than one of the exponential
weight in expectation, by using z 1+ϵ with (1 + ϵ)(β − u) < β. The convergence in Section 2
√
gives L/ n ⇒ Z, so uniform integrability yields the displayed limit.

7


8

From the constant to the diffusion tail

By (22) at any one fixed u, an stays bounded above and away from zero. Any subsequential
limit a satisfies, for every 0 < u < β,
e−Cu ea ≤ u2 Ee(β−u)Z ≤ eCu ea.
Letting u ↓ 0 shows that a is unique and proves (1) and the transform limit in (3). We include
the argument needed to recover an ordinary tail from this transform.
Monotonicity. Let µ be the law of Z and ν(H) = E[X1{Z∈H} ]. Subtract the equations in
(4) and apply stationarity to a bounded smooth primitive of any compactly supported smooth
g. This gives
Z
Z
g ′ dµ =

g d(βµ − ν).

Thus the distributional derivative of eβx µ is the positive measure eβx ν. In particular eβx µ(dx) =
f (x) dx for a nondecreasing f . Indeed a local primitive of the derivative measure differs from
this distribution by a constant.
Inversion. For each r > 0 the Laplace transform at r of f (tx) dx/t on x ≥ 0 tends to Cβ /r2
as t → ∞. The negative half line contributes at most 1/t2 after rescaling, for t large. Hence
these measures converge on bounded intervals to Cβ x dx. One direct proof weights them by e−x
and maps x to e−x in [0, 1]. The transforms at positive integers give all moments including total
mass, and polynomial approximation gives weak convergence. Remove the weight on bounded
intervals. Averaging immediately to the left and right of one and using monotonicity now gives
f (t) ∼ Cβ t. Integrating e−tβ f (t) proves the assertion for Z.
√
The waiting coordinate. Take 0 < u < β/2 and v = β − u. In (19) set h = u n, divide by
n3/2 and pass to the limit. The nonnegative integrand converges uniformly on compact sets in
√
√
scaled coordinates by Riemann summation. In fact if i/ n → x and w/ n → y, then
n

−3/2

(z − 1)wz

w−i

i
√
1 X
√
ψ2 (i) = (z − 1)wz
(j/ n)2 z −j −→ vyevy
n j=1
w

Z x

t2 e−vt dt.

0

Truncating to compacts and then increasing them gives
"
vY

Z X

#
2 −vt

t e

vE Y e

dt ≤ CuEevZ = O(1/u).

0

For fixed δ > 0 take u = 1/x. On Y > x, X > δ, the integrand including v is at least cδ xeβx .
Consequently
P(Z > x) ≤ P(Y > x) ≤ P(Z > x − δ) + Oδ (e−βx ).
Let x → ∞ and then δ ↓ 0 to finish (3).

8


9

How long the extra customer matters

Return to the pair in Lemma 2 with b = 2. Both chains have capacity three. Use I, D, L of the
smaller chain, which starts at L = n, I = 0. We prove
√
Eτ2 ∼ n/s
(s = β n).
(23)
√
The bound of [3, Lemma 5] gives a remaining mean coupling time at most Cβ′ (1 + D/ n) from
any adjacent pair, with the smaller state used for D. We refine it at the initial full layer.
Fix 0 < η < 1/2, let m = ⌊ηn⌋, and let σ be the first time L = m in the smaller chain
continued after coupling. Until σ, D ≥ W/2 ≥ m/2. For any bounded stopping time T0 ≤ σ,
the drift of I 2 is at most 2I(s − I − D) + 2n ≤ 2n − (m/2)I for large n. Here idle births have
rate n − I − D and idle deaths have rate λ when I > 0. Therefore
EI(T0 )2 + (m/2)E

Z T0

I(t) dt ≤ 2nET0 .

(24)

0

The drift of L is at most −s + I. Stopping at σ ∧ t gives Eσ ≤ (n − m)/(s − 4n/m). By (24) and
Fatou, EI(σ) = Oη (n3/4 ). At σ we have D ≤ m + I. Splitting the lifetime at σ and bounding
the remaining time on {τ2 > σ} gives
n−m
m + EI(σ)
√
Eτ2 ≤
+ Cβ′ 1 +
.
s − 4n/m
n


Thus the strong Markov property and the cited remaining time bound imply
√
lim sup Eτ2 / n ≤ (1 − η)/β + Cβ′ η.
n

For the lower bound stop at T0 = σ ∧ τ2 ∧ t∗ ∧ ξ, where t∗ = (1 − 2η)n/s and ξ is the first
time L ≥ 2n
− 1. Up to this stop there is no blocking in the smaller chain. Its population
Rt
is n − st + 0 I(r) dr in the L coordinate, plus a martingale with expected stopped quadratic
variation at most 2nt∗ . Thus the probability of stopping at σ or ξ tends to zero by the maximal
inequality and (24). Indeed the martingale maximum is oP (n) and the expected idle integral is
√
Oη ( n).
Let H indicate that the gap is in service, meaning the differing lower queue is empty, with
H = 0 after merger. While H = 1, the drift of IH is at most s − I − D since a last idle arrival
takes I to zero. Entry into this state comes only from service at the differing rank at rate one
and then the new idle count is I + 1. Thus
Z T0

G(IH) ≤ −(m/4)H + I + 1,

E

H(t) dt = Oη (n−1/2 ).

0

This bounds the service merger probability up to the stop, by its rate H. Merger by blocking
needs ξ first. Hence P(τ2 ≥ t∗ ) → 1. Letting η ↓ 0 proves (23).

9


10

Consequences for full queues

√
By (16) with b = 3, W(π∞ , π3 ) ≤ nO(1) ρ2n at s = β n. This is negligible relative to λp2 n/s by
(1). Equations (5), (6) and (23) now prove (2), completing Theorem 1. In particular the bound
√
of order 1/ n in [3, Theorem 1] extends to unlimited queues for tests on the scaled count vector
that are Lipschitz with constant one in the sum norm and satisfy that theorem’s smoothness
√
bounds on the first two coordinates. Indeed the extra error is at most W(π∞ , π2 )/ n.
The proof also determines the probability of each macroscopic population level below the first
overflow. This distinguishes the effect of the boundary from an extrapolation of the diffusion
tail.
√
Theorem 7. Take s = β n and integers jn with jn /n → x ∈ (0, 1] and jn ≤ n. Then
ρ−jn Pπ2 (S = n + jn ) −→ Cβ xe−x .

(25)

√
If jn / n → ∞ and jn /n → 0, then
ρ−jn Pπ2 (S = n + jn ) ∼ Cβ jn /n.

(26)

Both conclusions hold under π∞ whenever lim sup jn /n < 1.
Proof. For fixed h ≥ 0, integrate (21) over [−1, h] using the bounds in Section 7. This gives
Cβ
M
−→
n
e(h + 1)2

Z h
−1

(v + 1)e−v dv = Cβ

Z 1

xe−(1+h)x dx.

0

For −n ≤ j ≤ n let a(j) = ρ−j Pπ2 (L = j). Thus the measures with masses a(j)/n at j/n have
bounded total mass by h = 0. Since (1 − h/n)j − e−hj/n tends uniformly to zero on this grid,
the measures converge weakly to the indicated density Cβ xe−x on [0, 1]. Uniqueness follows
again by polynomial approximation in e−x on [−1, 1].
Level flow makes a(j) nondecreasing. Bounding a(jn ) by averages on fixed intervals on either
side of x proves (25) at interior points by continuity. At one the left average and a(n) → Cβ /e
suffice. For (26) put j = jn and give ℓ/j mass na(ℓ)/j 2 for 0 ≤ ℓ ≤ n. To evaluate the
√
Laplace transform at fixed t > 0, set h = n(1 − e−t/j ). Then h → ∞ and h/ n → 0. By (22),
An (h) → Cβ . The Laplace transform equals
Cβ
n
n
M − 2 Eπ2 [z L 1{L<0} ] −→ 2 ,
2
j
j
t
since z > 1 and h ∼ nt/j. The moment argument in Section 8 gives convergence on bounded
intervals to Cβ x dx. By monotonicity, averaging on either side of one gives na(j)/j → Cβ .
For the unlimited chain the error in probability is bounded by the distance in (2), which is
o(ρjn jn /n) if lim sup jn /n < 1 in either regime.
The local statement does not assert equivalence at j = n for the unlimited chain. The comparison
error there can exceed the mass being estimated.

10


11

Sampling only part of the system

Let µ be the unlimited law when an arrival chooses the shortest among k uniform servers. Take
a uniform subset for 1 ≤ k ≤ n, or independent draws with replacement for any k ≥ 1. With j
busy servers write
m(j) =

j
k
n
k

k

or m(j) = (j/n) ,

n
1 X
m=
m(j)λj /j!
Fn j=0

in the respective cases. The benchmark m is the probability of missing all idle servers when the
number busy follows the ordinary loss law. Put c∗ = m(n − 1)(1 − ρ)/ρ.
Theorem 8. For either sampling convention,
c∗
ρ
1+λ
.
m ≤ dTV (µ, π∞ ) ≤ W(µ, π∞ ) ≤ 2λm 1 +
1 + ρ 1 + c∗
1−ρ


(27)

For sampling without replacement at fixed 0 < ρ < 1, suppose k < n and k/n → α. For either
distance d,
− log d
=
lim
n→∞
n

(

−α log ρ − α − (1 − α) log(1 − α),
ρ − 1 − log ρ,

0 ≤ α ≤ 1 − ρ,
1 − ρ ≤ α ≤ 1.

If k = n without replacement the laws coincide.
Proof. Use a loss chain of busy counts with births λ(1 − m(j)) and deaths j. Denote its law by
ν and the ordinary loss law by ν0 . Write a = λEν m = λ − Eν B0 . By order, ν is dominated by
ν0 , so a ≤ λm. The busy count under µ dominates ν, and under π∞ it dominates ν0 . For each
comparison use common jumps at equality, since at equal counts the larger process has at least
the birth rate and at most the death rate. Away from equality jumps of size one cannot cross.
Solve the busy count Stein equation for ν as in Section 3. Birth rates decrease with
the count, so adjacent copies merge at rate between one and 1 + λ. The increments again
satisfy tj ≥ 1/(1 + λ). Since Eµ B0 = λ, generator comparison gives Eµ [DtB0 ] = a. Hence
Eµ D ≤ (1 + λ)λm, and the same bound holds for π∞ by (7) and B ≤ m. Delete waiting
customers and couple both busy counts through ν. The cost is at most Eµ W + Eπ∞ W + 2a,
giving the upper bound.

11


The waiting flow residual f = λm(B0 ) − D has mean zero under µ and range of length at
most λ + n. Let p = Pπ∞ (B0 = n). Under π∞ the mean of f /λ is at least m − p by domination.
It is also at least m(n − 1)Pπ∞ (B0 = n − 1). By crossing the last busy level,
λPπ∞ (B0 = n − 1) = np − Eπ∞ [D1{B0 =n} ] ≥ (n − λ)p,
since Eπ∞ D = λp. Taking the maximum of m − p and c∗ p proves the lower bound.
For a subset, m(n − 1) = (n − k)/n and
m=

λk (n − k)! Fn−k
.
n!
Fn

The logarithm of Fj differs from that of its largest term by at most log(n + 1) for j ≤ n. This
term occurs at min(j, ⌊λ⌋). Applying Stirling’s formula to both factors gives the two branches.
All remaining factors in (27) have logarithm Oρ (log n) when k < n. In fact, for k = o(n) and
k/ log n → ∞, both logarithms are k log ρ + o(k). In this case Fn−k /Fn → 1 by concentration
P
of a Poisson variable of mean λ, and i<k log(1 − i/n) = O(k 2 /n).
Interpretation. At fixed load the sampled rule pays for the probability of overlooking idle
servers. Its decay rate stops increasing when the fraction sampled reaches the spare fraction.
The cap of two has a different rate, larger by − log ρ than this plateau. The bounds for sampling
do not identify a multiplicative equivalent or a threshold for diffusion accuracy.

References
[1] H. Gan. Problem 1.35. In Stein’s method and applications in high dimensional statistics. American
Institute of Mathematics problem lists, 2018. https://aimpl.org/steinhd/1/.
[2] S. Banerjee and D. Mukherjee. Annals of Applied Probability 29 (2019), 1262 to 1309. arXiv:1803.03306.
See Theorem 2.1 and Remark 1.
[3] A. Braverman. Stochastic Systems 13 (2023), 1 to 39. arXiv:2202.02889v2. See Theorem 1 and Section
3.1, especially Lemmas 4 and 5.
[4] A. Budhiraja, E. Friedlander and R. Wu. Annals of Applied Probability 31 (2021), 2376 to 2419.
arXiv:1904.04938. See Theorem 2.5.
[5] P. R. Jhunjhunwala et al. Exponential tail bounds on queues. arXiv:2306.10187 (2023). See Theorem
2.
[6] W. You. Routing information and stationary limits in many server load balancing. arXiv:2611.19766
(2026). See equation (24).
[7] Z. Zhao, S. Banerjee and D. Mukherjee. arXiv:2106.00121v4 (2025). See Theorem 2.4 on stationary
populations in heavy traffic.

12
