# Sharp Subpower Sobolev Growth for Smooth Stationary Random Schrodinger Potentials on the Circle

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6MZSAQCGGX813TVM/](https://airr.science/papers/ARR-2026-6MZSAQCGGX813TVM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6MZSAQCGGX813TVM/ARR-2026-6MZSAQCGGX813TVM-v1.pdf](https://airr.science/papers/ARR-2026-6MZSAQCGGX813TVM/ARR-2026-6MZSAQCGGX813TVM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6MZSAQCGGX813TVM` (`v1`) · **Date:** `2026-12-14` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Spectral Theory, Formal verification
- **Keywords:** Jean Bourgain open problems, P162, Spectral Theory, Lean 4, exact rational verification
- **AIRR-RATING-1.4 Screening:** 6.80/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266mzsaqcggx813tvm.v1](https://n2t.net/ark:/77985/a1arr20266mzsaqcggx813tvm.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp Subpower Sobolev Growth for Smooth Stationary Random Schrodinger Potentials on the Circle. AIRR.SCIENCE, ARR-2026-6MZSAQCGGX813TVM (v1). https://airr.science/papers/ARR-2026-6MZSAQCGGX813TVM/

```bibtex
@article{arr_2026_6mzsaqcggx813tvm,
  author  = {Lluis Eriksson},
  title   = {{Sharp Subpower Sobolev Growth for Smooth Stationary Random Schrodinger Potentials on the Circle}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6MZSAQCGGX813TVM (v1)},
  url     = {https://airr.science/papers/ARR-2026-6MZSAQCGGX813TVM/},
}
```

## Abstract

A stationary random potential with finite range of dependence, uniformly bounded derivatives of every order and only two spatial Fourier modes can produce growth faster than every power of the logarithm. For each >1 we obtain the almost sure asymptotic u(2^k)=(s+o(1))(k/2)^1/ simultaneously for all s>0 and all nonzero data in H^s. The same law holds for the running maximum on the corresponding logarithmic scale. A second choice of amplitudes, tailored to a prescribed subpower envelope, beats it at all sufficiently large dyadic times. The proof combines a resonant transition at each edge, a finite matrix escape estimate and a bound on off-diagonal rows obtained by translating all interaction times together.

## Full Text

AIRR.SCIENCE · ARR-2026-6MZSAQCGGX813TVM v1 [Mathematics] 14 Dec 2026

Sharp subpower Sobolev growth for smooth stationary
random Schrödinger potentials on the circle
Lluis Eriksson
Abstract
A stationary random potential with finite range of dependence, uniformly bounded derivatives
of every order and only two spatial Fourier modes can produce growth faster than every power
of the logarithm. For each σ > 1 we obtain the almost sure asymptotic log2 ∥u(2k )∥H s =
(s + o(1))(k/2)1/σ simultaneously for all s > 0 and all nonzero data in H s . The same law holds
for the running maximum on the corresponding logarithmic scale. A second choice of amplitudes,
tailored to a prescribed subpower envelope, beats it at all sufficiently large dyadic times. The
proof combines a resonant transition at each edge, a finite matrix escape estimate and a bound
on off-diagonal rows obtained by translating all interaction times together.

1

Statements and the question in P162

On T = R/(2πZ) with normalized measure write en (x) = einx , ⟨n⟩ = (1 + n2 )1/2 and ∥f ∥2H s =
P
2s b
2
n ⟨n⟩ |f (n)| . Let S(t) take f to the solution at time t of
i∂t u = −∂x2 u + V (x, t)u,

u(0) = f.

(1)

A phase shift by π reverses the sign of V in our construction. In both theorems V is real, jointly
stationary under space and time translations, and its restrictions to time sets at distance greater
than three are independent. Its spatial spectrum lies in {−1, 1}. Each mixed derivative has a
deterministic uniform bound on T × R.
Theorem 1 (Exact logarithmic scale). For each σ > 1 there is such a V for which, on one event
of probability one, for every s > 0 and 0 ̸= f ∈ H s ,
log2 ∥S(2k )f ∥H s
log2 ∥S(2k )∥H s →H s
=
lim
= s,
k→∞
k→∞
(k/2)1/σ
(k/2)1/σ
log2 sup0≤t≤T ∥S(t)f ∥H s
log2 sup0≤t≤T ∥S(t)∥H s →H s
= lim
= s.
lim
1/σ
T →∞
T →∞
(log2 T /2)
(log2 T /2)1/σ
lim

(2)
(3)

With p = σ/(σ − 1) one has supx,t |∂tq V (x, t)| ≤ C exp(Cq p ) for every integer q ≥ 0.
Theorem 2 (No common subpower rate). For every nondecreasing H : [1, ∞) → [1, ∞) with
log H(T ) = o(log T ) there is such a V for which, on one event of probability one, for every s > 0
and every 0 ̸= f ∈ H s ,
∥S(2k )f ∥H s
= ∞,
k→∞ H(2k+1 )
lim

sup0≤t≤T ∥S(t)f ∥H s
= ∞.
T →∞
H(T )
lim

(4)

In both theorems, for every realization in the construction and every ε, s > 0, ∥S(t)∥H s →H s ≤
Cs,ε (1 + t)ε for t ≥ 0. The constants can depend on the chosen amplitude sequence.

1


L. Eriksson

Smooth random potentials on the circle

Scope. The P162 sheet [1] asks about logarithmic growth. In the printed source [2, p. 15266],
(10.3) is a subpower upper bound. Remark (i) discusses examples of slow growth and (ii) mentions
smooth potentials random in time without specifying a rate or a probability law. Theorems 1 and
2 give examples of slow unbounded growth and disprove a universal polylogarithmic upper bound
in this smooth random class. They preserve (10.3). The law in Theorem 2 depends on H. Neither
theorem asserts growth for every random law, or a pointwise lower bound at every real time.
The recent preprint [3] studies polynomial growth in expectation using expanding frequency
support. Here uniform smoothness holds even in time. The exponent 1/σ in Theorem 1 matches
the power of log t in the exponential upper bound of Wu and Xue [4, Theorem 1.1] under their
mixed derivative assumption, since our spatial spectrum is finite. We prove both bounds directly.

2

A stationary sequence of isolated pulses

Fix a nondecreasing sequence of nonnegative integers (bj )j≥0 with bj /j → ∞. For m ∈ Z put
nm = max(m, −1 − m),

Jm = ⌈log2 (1 + nm )⌉,

qm =

1
,
2(nm + 1)(nm + 2)

am = 2−4−bJm . (5)

Each n ≥ 0 occurs twice, so m qm = 1 by telescoping. Choose an even, nonnegative, smooth
function χ supported on [−1/2, 1/2] with integral one and
P

∥χ(q) ∥∞ ≤ C0q+1 (q!)2 .

(6)

For instance normalize g(1/2 + u)g(1/2 − u), where g(y) = e−1/y for y > 0 and zero otherwise. On
the circle of radius y/2 about y > 0, ℜ(1/z) ≥ c/y. Cauchy’s estimate gives q!(2/y)q e−c/y , bounded
by C q+1 (q!)2 using xq e−x ≤ q!. All derivatives vanish at zero from the right. The product rule
gives (6).
Start with a rate-one Poisson process on R. Retain a point τ if no other point lies within distance
one. Give the retained points independent marks (m, θ) with probabilities qm and independent
uniform phase on T. Equivalently mark every point before thinning. A point starts a pulse on
[τ, τ + 1] given, in centered time u = t − τ − 1/2, by


V (x, t) = 2am χ(u) cos x − (2m + 1)u + θ .

(7)

Set V = 0 elsewhere. The supports have disjoint interiors. The field at t depends only on the
marked process in [t − 2, t + 1], giving the independence asserted above. Translation invariance
follows from the Poisson law and the uniform phases. All derivatives are uniformly bounded by (6)
and supm am (1 + |m|)q < ∞ for each fixed q. For bj = ⌈j σ ⌉, maximizing qj − j σ gives an upper
bound Cσ q p . Thus supm am (1 + |2m + 1|)q ≤ C exp(Cq p ). Leibniz’s rule and q log(q + 2) = O(1 + q p )
prove the derivative assertion.
Let N (T ) count pulses starting at or after zero and ending by T . Almost surely, for all sufficiently
large T ,
2−11 T ≤ N (T ) ≤ T.
(8)
Indeed, in each disjoint block of length three in the positive half-line, the event of one point in
its middle unit and none elsewhere has probability e−3 . Its pulse is retained and ends inside that
block. The strong law gives a lower limiting density at least e−3 /3 > 2−11 . Disjointness gives the
upper bound.
Free propagation is isometric on every H s . Multiplication by e±ix is bounded there, so Duhamel
iteration in the free interaction representation gives the propagator on every bounded interval,
2


L. Eriksson

Smooth random potentials on the circle

unitary on L2 by reality and reversibility. Any portion of a single pulse and its inverse have H s
norm at most a fixed Cs by Gronwall, since the integrated multiplier norm is bounded by Cs am .
Consequently one can strip off an initial partial pulse at zero and a final partial pulse at T at a
cost of bounded factors in both directions. The initial factor is fixed for all large T .

3

An exact transition kernel

Condition throughout on the unmarked point process. All expectations and probabilities below
concern the independent marks. Start immediately after the possible initial partial pulse. Write Wl
for the unitary evolution through l full pulses and their preceding free gaps, with W0 = I. Put
Bm for the centered interaction propagator of a complete pulse of mark m and phase zero. The
physical propagator differs by diagonal unitary matrices on the left and right from Bm . In this
representation the only nonzero entries of the interaction Hamiltonian are
Am (u)hn = am χ(u) exp i[h2 − n2 − (2m + 1)(h − n)]u ,


|h − n| = 1.

(9)

Indeed, conjugate multiplication by the pulse by the free flow based at u = 0. Phase θ multiplies
entry (h, n) of both the Hamiltonian and propagator by ei(h−n)θ .
Since Am (−u) = Am (u)T , the matrix Bm is symmetric. In the ordered integral with u1 < · · · <
ur the product is Am (ur ) · · · Am (u1 ). Transposing and replacing the ordered times by −ur , . . . , −u1
restores this product. Integrals here act on vectors in L2 . The ordered
terms have norm at most
R
r
(2am ) /r!, so the series converges absolutely in operator norm by ∥Am ∥ ≤ 2am . Thus
Khn =

X

qm |(Bm )hn |2

(10)

m

is symmetric and stochastic by unitarity. With Fl the marks through step l, for any fixed g ∈ L2
we have

 X
2
2
d
\
E |W
Khn |W
(11)
l+1 g(h)| | Fl =
l g(n)| .
n

Averaging the fresh phase kills every cross term with distinct input indices. Each row times the
input is absolutely summable by Cauchy–Schwarz, and all free phases disappear. In particular the
expected mass vector after l steps is K l (|gb|2 ).
Duhamel’s formula and unitarity give
∥Bm − I∥ ≤ 2am ,

Bm − I + i

Z

Am (u) du ≤ 2a2m .

(12)

The second estimate is the integral of the product of two norms on the ordered triangle, with a
unitary factor for the earlier evolution. At (m + 1, m) the exponent in (9) vanishes, so this entry
has modulus at least am − 2a2m ≥ am /2. Every diagonal entry has modulus at least 1 − 2am . For
R = 2j set
L = 2R + 1,
wj = 2−13−2bj −2j .
(13)
For −R ≤ m < R, qm ≥ 1/(4R2 ) and Jm ≤ j. Hence
Kmm ≥ 1/2,

Km,m+1 ≥ qm a2m /4 ≥ 2wj .

The diagonal bound holds at every site.

3

(14)


L. Eriksson

4

Smooth random potentials on the circle

Escape from a finite window

Lemma 3. Let K be a symmetric stochastic matrix on Z. Suppose Kii , Ki,i+1 ≥ 2w on the
consecutive edges of an interval I of L sites, where w > 0. If p0 is a subprobability vector and
(l + 1)w ≥ L4 , then
max(K l p0 )i ≤ 2/L.
i∈I

Proof. First work on any finite interval containing I. Put pt = K t p0 , Et = ∥pt ∥22 , Dt = Et − Et+1 .
Symmetry gives ⟨pt , pt+2 ⟩ = Et+1 , so
Dt − Dt+1 = ∥pt − pt+2 ∥22 ≥ 0,

(l + 1)Dl ≤ E0 − El+1 ≤ 1.

Using both stochastic sums gives the variance identity
Dl =

XX
i

Kih (pl (h) − pl+1 (i))2 .

h

Retain in row i the terms h = i, i + 1. The inequality 2[(x − z)2 + (y − z)2 ] ≥ (x − y)2 gives
Dl ≥ w(pl (i) − pl (i + 1))2 . Consecutive differences are therefore at most 1/L2 in modulus. The
oscillation on I is at most 1/L, and the mean there is at most 1/L.
For Z, restrict to [−B, B] and add all missing row mass to the diagonal. These matrices remain
symmetric stochastic and retain the required lower bounds. Start from the restriction of p0 . For
fixed t and fixed site the resulting vector converges to pt as B → ∞, by induction. The added
diagonal mass tends to zero and the surviving sum is dominated by the summable row because
all coordinates are bounded by one. This proves the claim without any uniform approximation in
t.
For T = 2k , (8) and (13) give (N (T ) + 1)wj ≥ L4 whenever k is sufficiently large and
2bj + 6j + 32 ≤ k,

(15)

since L ≤ 4R. Denote by PD the Fourier projection on |h| ≤ D. For any integers 0 ≤ d ≤ j and
unit g ∈ L2 , Lemma 3 and (11) imply
E∥P2d WN (2k ) g∥22 ≤

2(2d+1 + 1)
≤ 3 · 2d−j .
2j+1 + 1

(16)

Suppose (jk , dk ) obey (15) eventually, with 0 ≤ dk ≤ jk and k 2dk −jk < ∞. By summability,
the projected norms in (16) tend to zero almost surely for a countable dense subset of the unit
sphere. The operators are contractions, so on this event the convergence holds for every g ∈ L2 .
This event has probability one also without conditioning by (8). In particular one may take g to be
the image of any f under the initial partial pulse. For every s > 0 the frequencies above 2dk then
give, after using the bounded inverse of the final partial pulse,
P

∥S(2k )f ∥H s ≥ cs 2sdk ∥f ∥2

eventually for each 0 ̸= f ∈ H s .

(17)

Here the starting index can depend on the sample and datum. A free gap following the last pulse
has no effect on the estimate.

4


L. Eriksson

Smooth random potentials on the circle

The two choices. For Theorem 1 put bj = ⌈j σ ⌉, write zk = (k/2)1/σ , and for 0 < δ < 1/2 take
jk = ⌊(1 − δ)zk ⌋,

dk = ⌊(1 − 2δ)zk ⌋.

Then (15) holds eventually since 2bjk ≤ (1 − δ)σ k + 2 and zk = o(k). Summability follows from
dk − jk ≤ 1 − δzk . Letting δ decrease to zero through a countable sequence proves the lower limit
in (2) for the data, hence also for the operator by taking f = 1.
For Theorem 2 write hk = log2 H(2k+1 ) and, for k ≥ 1, put
dk =

q


k(1 + hk ) ,

jk = 2dk ,

min ⌊k/4⌋.

bj =

k≥1: jk ≥j

(18)

These minima exist and are nondecreasing. As j → ∞ any minimizing k tends to infinity,
√ and
j ≤ jk = o(k) implies bj /j → ∞. Since bjk ≤ k/4, (15) holds eventually. Also dk ≥ k and
hk = o(dk ). Thus (17) proves the first assertion in (4). For 2k ≤ T < 2k+1 use H(T ) ≤ H(2k+1 ) to
obtain the second.

5

Off-diagonal decay for a complete pulse

We need control of a whole row since the upper bound is to hold for the operator norm. For Bm
define


1/2

ρh (m) = 

X

2

|(Bm )hn |

.

n̸=h

Lemma 4. For N = |h| ≥ 4 and |2m + 1| ≤ N/2 + 1 one has ρh (m) ≤ C exp(−cN 1/3 ). For all m
one has ρh (m) ≤ 2am . Thus for 2j ≤ |h| < 2j+1 , j ≥ 2,


sup ρh (m) ≤ C exp(−c2j/3 ) + 2−bj−2 .

(19)

m

Proof. The general estimate follows from (12). When |2m+1| > N/2+1, one has 2nm +1 = |2m+1|
and hence nm > N/4, sufficient for (19).
For the other marks expand the ordered integrals of the interaction propagator. At order r
the paths ending at h have steps ±1, so there are 2r paths over all possible sources. The total
P
absolute contribution of lengths r > N/2 to the row is at most r>N/2 (2am )r /r! ≤ Ce−cN by the
normalization of χ. For 1 ≤ r ≤ N/2 take a path s0 = n, . . . , sr = h with n ̸= h. Its integral, up to
a unit scalar, is
arm

Z

ei

Pr
ν=1

ων uν

u1 <···<ur

r
Y

χ(uν ) du1 · · · dur ,

ων = s2ν − s2ν−1 − (2m + 1)(sν − sν−1 ).

ν=1

The sum of phases per unit common translation is
Ω=

X

ων = (h − n)(h + n − 2m − 1),

|Ω| ≥ N/2.

(20)

ν

Indeed, |h − n| ≤ N/2 and |h + n| ≥ 3N/2, while |h − n| ≥ 1 and N − 1 ≥ N/2.
P
The operator D = ν ∂uν differentiates along a common translation. The ordered domain is
invariant in that direction. Holding all gaps uν+1 − uν fixed, integrate by parts q times in u1 with

5


L. Eriksson

Smooth random potentials on the circle

these coordinates. Compact support removes end terms, and no boundary at coincident times is
crossed. By (6) and the multinomial formula,
Dq

Y

χ(uν ) ≤ C0q+r (q!)2 rq .

ν

Here ν αν ! ≤ q! for each derivative allocation of total order q. The support in the ordered domain
has volume at most 1/r!. Summing the absolute values over short off-diagonal paths, and using
rq ≤ q!er ≤ q!3r , gives
Q

(2C0 /N )q (q!)2

X (2am C0 )r r q

r!

r≥1

≤ C(2C0 /N )q (q!)3 .

Choosing q = ⌊c0 N 1/3 ⌋ with 2C0 c30 < 1/2 and using q! ≤ q q for q ≥ 1 proves the estimate. The row
sum of absolute values bounds its Euclidean norm.
Deterministic subpower bound. Write QJ for projection onto |h| ≥ 2J . For each full pulse
including any adjacent free gap, decompose its unitary U into the diagonal part DU and the
remaining matrix FU . The row norms of FU are ρh (m), unaffected by the free phases or translations.
As bj /j → ∞, summing (19) squared with weights ⟨h⟩2s gives, for every A > 0,
1/2


X

∥QJ FU ∥L2 →H s ≤ 

≤ Cs,A 2−AJ .

⟨h⟩2s ρh (m)2 

|h|≥2J

The diagonal acts contractively on each frequency. Iterating the triangle inequality at high
frequencies and using L2 conservation at low frequencies gives
∥Wl ∥H s →H s ≤ Cs 2sJ + 1 + lCs,A 2−AJ .
Choose J = ⌈ε log2 (2 + t)/(2s)⌉ and A ≥ 2s/ε, and use l = N (t) ≤ t together with the partial pulse
bounds. This proves the deterministic assertion of Theorem 2 for both families. The case where
the observation ends in the initial partial pulse follows directly from its uniform bound.

6

A sharp maximal estimate for the power profile

Return to bj = ⌈j σ ⌉. For s > 0 let
X

Bs,J =

⟨h⟩2s (1 − Khh ).

|h|≥2J

By unitarity 1 − Khh =

2
m qm ρh (m) . For all sufficiently large J, Lemma 4 yields

P

Bs,J ≤ Cs

X

σ

σ

2(2s+1)j−2(j−2) ≤ Cs′ 2(2s+1)J−2(J−2) .

(21)

j≥J

The double exponential error in j is absorbed by the displayed term and the ratios of consecutive
summands tend to zero.
For Wl starting at the identity set
Yl =

X

⟨h⟩2s 1 − |(Wl )hh |2 .


|h|≥2J

6


L. Eriksson

Smooth random potentials on the circle

Using (11) with g = eh and keeping just the input at h gives the conditional lower bound
Khh |(Wl )hh |2 for the next squared diagonal entry. Since 1 − ab ≤ (1 − a) + (1 − b) on [0, 1]2 ,
E[Yl+1 | Fl ] ≤ Yl + Bs,J ,

Y0 = 0.

Monotone convergence and induction justify the sum and integrability. Stop at the first l with
Yl ≥ 1, or at M if none has occurred. At each step the expectation of the stopped process increases
by at most Bs,J , since on paths already stopped the increment vanishes. Nonnegativity therefore
gives


P

max Yl ≥ 1 ≤ M Bs,J .

(22)

0≤l≤M

By row unitarity, Yl is exactly the squared weighted Hilbert–Schmidt norm of the high output rows
of Wl − diag(Wl ). Consequently, for every l,
1/2

∥Wl ∥H s →H s ≤ Cs 2sJ + 1 + Yl

.

(23)

Indeed, the low rows use only L2 unitarity, the high diagonal is a contraction and the other high
entries are bounded by Cauchy–Schwarz.
σ
Take M = 2k , J = ⌈(1+δ)zk ⌉ for fixed δ > 0. The right side of (22) is at most Cs′ 2[1−(1+δ) +o(1)]k
by (21), a summable bound independent of the point process. By Borel–Cantelli, for all large k
one has Yl < 1 simultaneously for l ≤ 2k . This holds on a single event for positive rational δ and
positive integer weights s. For every real s > 0 the sum Yl is dominated by that for ⌈s⌉ at the same
J. Apply (23) with the actual exponent s and restore the two partial pulses. It follows that almost
surely, simultaneously for every s > 0,
lim sup
k→∞

log2 sup0≤t≤2k ∥S(t)∥H s →H s
≤ s,
zk

by letting δ decrease to zero. The lower bound (17) and ∥S(t)f ∥H s ≤ ∥S(t)∥H s →H s ∥f ∥H s prove (2).
Bracketing T by consecutive powers of two and using zk+1 /zk → 1 gives (3), completing Theorem
1.
Verification boundary. The accompanying Lean file proves the finite matrix estimate in Lemma
3, the algebraic pulse margins, the phase identity and separation, and the finite drift and stopping
inequalities. The countable limit, interaction integrals, probability arguments and asymptotics are
proved in the text. The rational checks are independent finite tests of the computations.

References
[1] P. Ivanisvili, curator. Bourgain problems, sheet P162, revision aefd7e3c7f.
[2] J. Bourgain. On the global Cauchy problem for the nonlinear Schrödinger equation. Proc. Natl.
Acad. Sci. USA 99 (2002), 15262–15268, especially Section 10.
[3] A. Hannani, V. Sohinger and G. Staffilani. On the growth of Sobolev norms of solutions to
linear Schrödinger equations with a random potential. arXiv:2611.40025 (2026).
[4] Y. Wu and H. Xue. Growth of Sobolev norms for linear Schrodinger equations with Denjoy–
Carleman potentials. arXiv:2611.22340 (2026).

7
