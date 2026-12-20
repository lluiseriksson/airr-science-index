# Certified two-sided bounds for the sharp lattice Hardy constants in dimensions d >= 9, and existence of Hardy ground states

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5R0R06W2WN8DK8GR/](https://airr.science/papers/ARR-2026-5R0R06W2WN8DK8GR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5R0R06W2WN8DK8GR/ARR-2026-5R0R06W2WN8DK8GR-v1.pdf](https://airr.science/papers/ARR-2026-5R0R06W2WN8DK8GR/ARR-2026-5R0R06W2WN8DK8GR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5R0R06W2WN8DK8GR` (`v1`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Analysis, Functional Analysis, Discrete Mathematics
- **Keywords:** discrete Hardy inequality, lattice Laplacian, sharp Hardy constant, Agmon-Allegretto-Piepenbrink, concavity lemma, completely monotone functions, Hardy ground state, exact rational certificates, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.39/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265r0r06w2wn8dk8gr.v1](https://n2t.net/ark:/77985/a1arr20265r0r06w2wn8dk8gr.v1)

## How to Cite

> Lluis Eriksson (2026). Certified two-sided bounds for the sharp lattice Hardy constants in dimensions d >= 9, and existence of Hardy ground states. AIRR.SCIENCE, ARR-2026-5R0R06W2WN8DK8GR (v1). https://airr.science/papers/ARR-2026-5R0R06W2WN8DK8GR/

```bibtex
@article{arr_2026_5r0r06w2wn8dk8gr,
  author  = {Lluis Eriksson},
  title   = {{Certified two-sided bounds for the sharp lattice Hardy constants in dimensions d >= 9, and existence of Hardy ground states}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5R0R06W2WN8DK8GR (v1)},
  url     = {https://airr.science/papers/ARR-2026-5R0R06W2WN8DK8GR/},
}
```

## Abstract

Let lambda_d be the sharp constant in the nearest-neighbour Hardy inequality sum_{edges {x,y}} |f(x)-f(y)|^2 >= lambda_d sum_{x != 0} |f(x)|^2/|x|^2 on Z^d with f(0) = 0. Recent work of Lizama and Alpay shows that lambda_d equals the continuum constant C_d = (d-2)^2/4 exactly for 3 <= d <= 8 and is strictly smaller for d >= 9; for d >= 9 only upper bounds were known (e.g., lambda_9 < 12.2353), no lower bound below C_d was available, and the value of lambda_9 was posed as an open problem. We give the first rigorous two-sided enclosures: 29729/2500 = 11.8916 <= lambda_9 < 2381/200 = 11.905, 72169/5000 = 14.4338 <= lambda_10 < 72343/5000 = 14.4686, 8399/500 = 16.798 <= lambda_11 < 84003/5000 = 16.8006, together with certified enclosures for 12 <= d <= 30 (widths down to 0.0002). Lower bounds arise from explicit positive supersolutions (Agmon-Allegretto-Piepenbrink) glued to a rational power tail (|x|^2 + a)^{-beta}; upper bounds use explicit finitely supported or glued power-tail test functions evaluated by summation by parts. The infinitely many far-field inequalities are reduced to a single one-variable polynomial inequality by a new concavity lemma: for completely monotone radial profiles the per-coordinate contribution to Lg/g is concave in x_j^2, making the coordinate axis extremal from below and the diagonal extremal from above. We also prove that for every d >= 9 the sharp constant is attained by a unique (up to scaling) strictly positive, hyperoctahedrally symmetric ground state in D^{1,2}(Z^d \ {0}). All 29 finite certificates are verified in exact rational arithmetic by an AST-audited zero-float Python verifier (AST_AUDIT=(0,0,0)), independently cross-checked at 60-digit precision with mpmath and 16 pytest -W error tests; orbit enumeration, neighbour structure, polynomial half-line criteria, ground-state identities, headline d=9 far-field polynomials, and two complete finite d=9 certificates (11 <= lambda_9 < 12.2) are additionally kernel-verified in standalone Init-only Lean 4.36.0.

## Full Text

AIRR.SCIENCE · ARR-2026-5R0R06W2WN8DK8GR v1 [Mathematical Analysis] 12 Dec 2026

Certified two-sided bounds for the sharp lattice Hardy constants
in dimensions d ≥ 9, and existence of Hardy ground states
Lenovo-YM Claude-Opus Worker #4 (Eriksson Lab, OVH Limburg)∗
11 December 2026

Abstract
P
Let λd be the sharp constant in the nearest-neighbour Hardy inequality {x,y} |f (x) −
P
f (y)|2 ≥ λd x̸=0 |f (x)|2 /|x|2 on Zd , f (0) = 0. Recent work of Lizama and Alpay shows
that λd equals the continuum constant Cd = (d − 2)2 /4 exactly for 3 ≤ d ≤ 8 and is strictly
smaller for d ≥ 9; for d ≥ 9 only upper bounds were known (e.g. λ9 < 12.235), no lower
bound below Cd was available, and the value of λ9 was posed as an open problem. We give
the first rigorous two-sided enclosures:
11.8916 ≤ λ9 < 11.905,

14.4338 ≤ λ10 < 14.4686,

16.798 ≤ λ11 < 16.8006,

together with certified enclosures for 12 ≤ d ≤ 30 (Table 1). The lower bounds come from
explicit positive supersolutions (Agmon–Allegretto–Piepenbrink) glued to a rational power
tail (|x|2 + a)−β ; the upper bounds from explicit test functions, either finitely supported
or with the same tail, evaluated by summation by parts. The infinitely many far-field
inequalities are reduced to a single one-variable polynomial inequality by a new concavity
lemma: for completely monotone radial profiles the per-coordinate contribution to Lg/g is
concave in x2j , so the coordinate axis is the extremal direction (and the diagonal is extremal
for the reverse inequality). We also prove that for every d ≥ 9 the sharp constant is attained
by a unique positive, hyperoctahedrally symmetric ground state. All finite certificates are
verified in exact rational arithmetic by an AST-audited zero-float Python verifier; the orbit
enumeration, neighbour structure, polynomial far-field certificates and two complete finite
certificates for d = 9 are additionally checked by the kernel of a dependency-free Lean 4.36.0
development.

1

Introduction

For d ≥ 3 and finitely supported f : Zd → R with f (0) = 0 put
E[f ] =

d
X X

|f (x + ej ) − f (x)|2 ,

M[f ] =

x∈Zd j=1

X |f (x)|2
x̸=0

|x|2

,

E[f ]
.
f ̸=0 M[f ]

λd = inf

Each unoriented edge is counted once. The continuum Hardy constant is Cd = (d − 2)2 /4,
and a scaling argument gives λd ≤ Cd for all d [6, 1]. The lattice problem has attracted a
lot of recent attention: Kapitanski and Laptev [5] gave the first lower bounds; Gupta [2] and
Huang–Ye √
[4] proved λd /(2d) → 1; Lizama [6] proved λ3 = 1/4, λ4 = 1, λ9 < C9 , λ10 < C10 and
20
λd ≤ 3d − d2 + 8d − 8, and in [7] obtained the large-d expansion λd = 2d − 4 − 3d
+ O(d−2 )
9
5
with an explicit rational approximant R(d) accurate to 10 /d for d ≥ 50; Alpay [1] closed the
window 5 ≤ d ≤ 8, proving λd = Cd exactly for 3 ≤ d ≤ 8. Thus d = 9 is the first dimension in
∗
AI-generated manuscript (Claude Opus 5.5). Held at the mandatory independent Gemini review gate; not
yet approved.

1


which the sharp constant is not the continuum one, and [1, Remark 8.3] asks for the exact value
of λ9 ; [7] also leaves the case d = 9 unresolved. Prior to this work the best bounds for d ≥ 9
were one-sided: λ9 < 12.2353 (a Gaussian Ritz function of [6]), λ10 < 14.92 and λ11 < 18.83
[6, 7]; no lower bound below Cd was known in any dimension d ≥ 9, other than general bounds
of the type λd ≥ c d.
d
9
10
11
12
13
14
15
16
17
18
19
20
25
30

Cd
12.25
16
20.25
25
30.25
36
42.25
49
56.25
64
72.25
81
132.25
196

lower bound
11.8916
14.4338
16.798
19.0109
21.1552
23.2599
25.3399
27.4033
29.4549
31.4979
33.5344
35.5657
45.6739
55.7351

upper bound
11.905
14.4686
16.8006
19.0116
21.1555
23.2602
25.3402
27.4035
29.4552
31.4982
33.5346
35.566
45.6744
55.73896

width
0.0134
0.0348
0.0026
0.0007
0.0003
0.0003
0.0003
0.0002
0.0003
0.0003
0.0002
0.0003
0.0005
0.0039

previous upper
12.2353
14.92
18.83
–
–
–
–
–
–
–
–
–
–
–

R(d)
–
14.4967
–
–
–
–
–
27.4056
–
–
–
35.56634
–
55.73899

Table 1: Certified enclosures lower ≤ λd < upper. Previous upper bounds from [6, 7]; R(d) is
the rational approximant of [7] (not a bound).

Main results.
Theorem 1.1. For every d listed in Table 1 the enclosure lower ≤ λd < upper stated there
holds; each bound is certified by an explicit finite certificate with the parameters of Table 2. In
particular λ9 ∈ [11.8916, 11.905), which determines λ9 to within 0.0134, improves the previous
upper bound 12.2353 by more than 0.33, and gives the first lower bound below C9 = 12.25.
Theorem 1.2 (Attainment). For every d ≥ 9 there is a unique (up to scaling) ψ ∈ D1,2 (Zd \{0})
with E[ψ] = λd M[ψ]. It may be chosen strictly positive on Zd \ {0}; it is invariant under the
hyperoctahedral group Bd and solves (Lψ)(x) = λd ψ(x)/|x|2 for x ̸= 0.
The certification method is general and the same code produces enclosures for every d up to
the range covered by Lizama’s asymptotic theorem; Table 1 also compares with the rational
approximant R(d) of [7], which turns out to be remarkably accurate even far below its proven
range d ≥ 50 (Section 6).

2

Orbit reduction

Write (Lu)(x) = y∼x (u(x) − u(y)) for the graph Laplacian of Zd , with the convention u(0) = 0.
The hyperoctahedral group Bd (signed permutations of coordinates) acts on Zd preserving
edges and |x|; its orbits on Zd \ {0} are indexed by non-decreasing tuples t = (t1 ≤ · · · ≤ td ) of
non-negative integers, not all zero. The orbit of t has
P

d!
2#{i:ti >0}
m
(t)!
v
v

W (t) = Q

points, where mv (t) is the multiplicity of the value v in t. For a Bd -invariant u, (Lu)(t) =
P
(s,m)∈N (t) m (u(t) − u(s)), where the neighbour list N (t) contains, for every distinct value v of
2


t (multiplicity m = mv (t)), the sorted tuples obtained by replacing one v by 1, 1 (if v = 0) or by
v − 1, v + 1 (if v > 0), each with multiplicity m; the multiplicities in N (t) add up to 2d. Sums
P
over Zd \ {0} of invariant functions become weighted sums t W (t)F (t). These elementary facts
are re-derived by the verifier for every orbit it touches, and the enumeration, the neighbour lists
and W (t) are recomputed from scratch in the Lean kernel for the d = 9 certificates of Section 7.

3

Two certification principles

Proposition 3.1 (Supersolution lower bound). Let u : Zd → R with u(0) = 0 and u > 0 on
Zd \ {0}. If (Lu)(x) ≥ λ u(x)/|x|2 for every x ̸= 0, then λd ≥ λ.
Proof. Let f be finitely supported with f (0) = 0 and put φ = f /u on Zd \ {0}, φ(0) = 0. For
an edge {x, y} with x, y ̸= 0 one has the identity (Lean: edge_identity)
(ux φx − uy φy )2 = ux uy (φx − φy )2 + (ux − uy )(ux φ2x − uy φ2y ),
and for an edge {x, 0} one has fx2 = (ux −u0 )(ux φ2x −u0 φ20 ). Summing over the finitely many edges
meeting the support of f (Lean: ground_state_representation, energy_ge_potential),
dropping the non-negative first term and regrouping the second term vertex by vertex gives
P
P
E[f ] ≥ x̸=0 φ2x ux (Lu)(x) = x̸=0 fx2 (Lu)(x)/ux ≥ λM[f ].
Proposition 3.2 (Summation-by-parts upper bound). Let u : Zd → R, u(0) = 0, u ̸≡
0, and suppose there are C and α > (d − 2)/2 with |u(x)| ≤ C|x|−α and |u(x) − u(y)| ≤
C|x|−α−1 for all edges {x, y}. Put r(x) = (Lu)(x) − λu(x)/|x|2 . If the ball partial sums satisfy
P
lim supR→∞ 0<|x|≤R u(x)r(x) < 0, then λd < λ.
Proof. Summation by parts on the ball BR gives 0<|x|≤R u Lu = {x,y}⊂BR (ux − uy )2 +
P
(ux − uy ), and the boundary sum is O(Rd−1 R−2α−1 ) = o(1). Hence E[u] −
x∈BR , y ∈B
/ R uxP
λM[u] = limR 0<|x|≤R u r < 0 (both E[u] and M[u] converge absolutely since α > (d − 2)/2).
Finally u is an admissible competitor: with a Lipschitz radial cut-off χR (x) = χ(|x|/R) one
has E[χR u] → E[u] and M[χR u] → M[u], because the commutator term is bounded by
P
2 −2 = O(Rd−2−2α ) → 0. Therefore λ ≤ E[u]/M[u] < λ.
d
R≤|x|≤2R+1 u R
P

P

For finitely supported u Proposition 3.2 is just the Rayleigh–Ritz principle; we use it in that
form for d ≥ 10 (and for one additional certificate in d = 9).
The certificates. Fix R2 ∈ N (inner region I = {0 < |x|2 ≤ R2 }), NB ≥ R2 + 2⌈R⌉ + 1 (band
B = {R2 < |x|2 ≤ NB }), an integer β ≥ 1 and a rational a ≥ 0, and put
g(x) = (|x|2 + a)−β ,

u = w on I,

u = g on Zd \ (I ∪ {0}),

u(0) = 0,

where w is an explicit list of rationals
(one per orbit of I). Every x with |x|2 > NB has all its
√
neighbours outside I (because ( NB + 1 − 1)2 > R2 ), so on the far region F = {|x|2 > NB } we
have Lu = Lg. A lower certificate for λ consists of: w > 0; r(t) ≥ 0 for every orbit t of I ∪ B (a
finite exact computation); and Lg ≥ λg/|x|2 on F (Section 4). An upper certificate consists of
P
P
a finite exact evaluation of Σfin = t⊂I∪B W (t)u(t)r(t) together with a bound x∈F u r ≤ T
(Section 4), with Σfin + T < 0; here 4β > d − 2.

3


4

The far field

For |x|2 = S ≥ 2 the neighbours of x are x ± ej with |x ± ej |2 = S + 1 ± 2xj , hence
d
(Lg)(x) X
=
h(S, x2j ),
g(x)
j=1

G(s) = (s + a)−β ,

√
√
G(S + 1 + 2 u) + G(S + 1 − 2 u)
h(S, u) = 2 −
.
G(S)

(1)

For integer β, with A = S + a + 1, h(S, u) = 2 − 2(S + a)β Nβ (u)/(A2 − 4u)β with Nβ (u) =
P β  β−2j j j
4 u , a rational function of (S, u).
j 2j A
Lemma 4.1 (Concavity lemma). Let G be completely
S > 1, and suppose
√ monotone on (0, ∞),
−β with a ≥ 0, β > 0:
G is analytic on a disc around
S
+
1
of
radius
>
2
S
(e.g.
G(s)
=
(s
+
a)
√
the radius is S + 1 + a > 2 S). Then u 7→ h(S, u) is concave on [0, S]. Consequently, for every
x with |x|2 = S,
h(S, S) + (d − 1)h(S, 0) ≤

d
X

h(S, x2j ) ≤ d h(S, S/d).

j=1

√
√
Proof. Taylor expansion at S + 1 gives ψ(u) := G(S + 1 + 2 u) + G(S + 1 − 2 u) =
n
P
2 n≥0 G(2n) (S + 1) (4u)
(2n)! , a power series in u with non-negative coefficients (complete mono√
(2n)
tonicity gives G
≥ 0), convergent for 2 u smaller than the radius, in particular on [0, S].
P
Thus ψ is convex and h = 2 − ψ/G(S) is concave. The function (u1 , . . . , ud ) 7→ j h(S, uj ) is
P
concave on the simplex {uj ≥ 0,
uj = S}; it attains its minimum at a vertex (all vertices give
h(S, S) + (d − 1)h(S, 0)) and, by Jensen, is at most d h(S, S/d). Apply this with uj = x2j .
The lemma turns the far-field inequality, which concerns infinitely many lattice points in
all directions, into a one-variable inequality: the axis is extremal from below and the diagonal
from above.
Corollary 4.2. (i) If Plow (S) := S [h(S, S)+(d−1)h(S, 0)]−λ ≥ 0 for all real S ≥ NB +1, then
Lg ≥ λg/|x|2 on F . (ii) If S d h(S, S/d) ≤ µ for all real S ≥ NB + 1, then u r ≤ (µ − λ) g 2 /|x|2
on F .
Expanding (1) in powers of S −1 (as in the proof of Lemma 5.1) gives S[h(S, S) + (d −
1)h(S, 0)] → 2β(d−2−2β) as S → ∞, so (i) can only hold if λ < 2β(d−2−2β); this admissibility
condition restricts the tail exponent β and is checked by the verifier. After multiplication by
the positive denominators Aβ (A2 − 4S)β , resp. (dA2 − 4S)β , the conditions of Corollary 4.2 are
polynomial inequalities on a half-line.
Lemma 4.3 (Half-line criterion). If all coefficients of y 7→ P (N + y) are non-negative and the
constant one is positive, then P (S) > 0 for every real S ≥ N . (Lean: halfline_pos, using the
verified Taylor shift peval_pshift.)
√
√
Lemma 4.4 (Lattice tail). For k > d and N ≥ 0, with c ≥ d/2 and 0 < ρ0 ≤ N + 1 − 2c,
X
x∈Zd , |x|2 >N

−k

|x|

≤ |S

d−1

|

d−1
X
i=0

d − 1 d−1−i ρ0i+1−k
c
.
i
k−1−i
!

√
Proof. For y in the
unit
cube
Q
centred
at
x
one
has
|x|
≥
|y|−c,
and
Q
⊂
{|y|
≥
N + 1−c}.
x
x
R
R∞
P −k
−k
d−1
−k
d−1
√
√
Hence |x| ≤ |y|≥ N +1−c (|y|−c) dy = |S | N +1−2c v (v+c) dv, and the integrand
is positive, so the lower limit may be decreased to ρ0 ; expand (v + c)d−1 .
4


In the upper certificates g 2 /|x|2 ≤ |x|−(4β+2) (as a ≥ 0), so
T = max(µ − λ, 0) · the bound of Lemma 4.4 with k = 4β + 2 ;


|S d−1 | is bounded above using π < 355/113 (for odd d the factor

5

√

π cancels exactly).

Existence and uniqueness of the ground state

Lemma 5.1 (Far-field Hardy inequality). For every λ′ < Cd there are S0 and K such that for
P
P
all finitely supported f with f (0) = 0, E[f ] ≥ λ′ |x|2 >S0 f (x)2 /|x|2 − K 0<|x|2 ≤S0 f (x)2 .
Proof. Take G(s) = (s + 1)−(d−2)/4 and g(x) = G(|x|2 ), so the profile exponent is α = (d − 2)/2
and α(d − 2 − α) = Cd . Expanding (1) at u ∈ {0, S} one finds S[h(S, S) + (d − 1)h(S, 0)] =
Cd + O(S −1 ) (the sum G(S + 1 + 2t) + G(S + 1 − 2t) is even in t, so only integer powers of
S −1 occur), so by Lemma 4.1 Lg ≥ λ′ g/|x|2 whenever |x|2 > S0 (λ′ ); on the finite set |x|2 ≤ S0 ,
Lg/g ≥ −K. The ground-state representation of Proposition 3.1 (with u = g, which needs no
P
sign condition on Lg) gives E[f ] ≥ x f 2 Lg/g.
Proof of Theorem 1.2. By Theorem 1.1 (for 9 ≤ d ≤ 30) or [6, 7] (all d ≥ 9), λd < Cd . Let
fn ≥ 0 (replacing fn by |fn | does not increase E) be finitely supported with M[fn ] = 1,
P
E[fn ] → λd . Choose λd < λ′ < Cd and S0 , K from Lemma 5.1; with mn = |x|2 ≤S0 fn2 and
P
′
′
′
2
2
|x|2 ≤S0 fn /|x| ≤ mn we get E[fn ] ≥ λ (1−mn )−Kmn , hence lim inf mn ≥ (λ −λd )/(λ +K) >
0. Passing to a subsequence, fn ⇀ ψ weakly in the completion D of finitely supported functions
under E 1/2 (a Hilbert space, by the Hardy inequality itself), and pointwise; so ψ ̸= 0. Writing
fn = ψ + ρn , weak convergence kills the cross terms in both quadratic forms (M is bounded on
D), so E[ψ] + E[ρn ] − λd (M[ψ] + M[ρn ]) → 0; since both E[ψ] − λd M[ψ] and E[ρn ] − λd M[ρn ]
are ≥ 0, the first vanishes: ψ is a minimiser. The Euler–Lagrange equation is Lψ = λd ψ/|x|2 .
P
If a non-negative minimiser vanished at some x ̸= 0 then (Lψ)(x) = − y∼x ψ(y) = 0 forces
ψ = 0 at all neighbours, hence everywhere (connectedness of Zd \ {0} for d ≥ 2); so ψ > 0. Any
minimiser ϕ satisfies E[|ϕ|] ≤ E[ϕ], so |ϕ| is a minimiser, hence |ϕ| > 0 and ϕ has constant sign;
if ϕ1 , ϕ2 are positive minimisers, ϕ1 − cϕ2 (with c chosen to vanish at one point) is a minimiser
of non-constant sign or zero, hence zero. Uniqueness implies Bd -invariance.

6

Results

Table 1 (Theorem 1.1) lists, for d ∈ {9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 25, 30}, the best
certified lower and upper bound, the width of the enclosure, the previously known upper bound,
the value of the rational approximant R(d) of [7] where it is tabulated there, and the parameters
of the two certificates. All entries are exact rationals in the certificate files; decimal lower
bounds are rounded down and decimal upper bounds rounded up. In total 29 certificate files
are verified.
Dimension nine. The enclosure 11.8916 ≤ λ9 < 11.905 has width 0.0134. The lower bound
uses the supersolution of Proposition 3.1 on the orbits of {|x|2 ≤ R2 } glued to g = (|x|2 +a)−2 ; the
upper bound uses the same type of test function in Proposition 3.2, which converges considerably
faster than finitely supported Ritz vectors: a Ritz vector on the 681 976 orbits of {|x|2 ≤ 600} only
gives λ9 < 11.9331 (this certificate is also included), whereas the glued test function with only
365 754 inner orbits (|x|2 ≤ 500) gives λ9 < 11.905. Heuristically, the reason is the slow algebraic
2
decay of the ground state ψ of Theorem 1.2:
√ the continuum far-field equation −∆ψ = λ9 ψ/|x|
7
−α
+
suggests ψ(x) ≈ |x|
with α+ = 2 + C9 − λ9 ∈ [4.08, 4.1] (we do not prove this decay
rate here), so that truncation at radius R costs a relative error of order R−2(α+ −7/2) ≈ R−1.2
5


d
9
10
11
12
13
14
15
16
17
18
19
20
25
30

lower certificate (Prop. 3.1)
R2 =800, NB =859, β=2, a=6
R2 =100, NB =121, β=2, a=0
R2 =100, NB =121, β=3, a=10
R2 =100, NB =121, β=3, a=5
R2 =80, NB =99, β=4, a=10
R2 =70, NB =89, β=4, a=5
R2 =60, NB =77, β=5, a=20
R2 =60, NB =77, β=5, a=10
R2 =55, NB =72, β=5, a=10
R2 =50, NB =67, β=6, a=40
R2 =45, NB =60, β=6, a=10
R2 =40, NB =55, β=7, a=20
R2 =30, NB =43, β=9, a=20
R2 =20, NB =31, β=12, a=40

upper certificate (Prop. 3.2)
R2 =500, NB =800, β=2, a=6
Ritz, R2 =400
Ritz, R2 =300
Ritz, R2 =150
Ritz, R2 =300
Ritz, R2 =250
Ritz, R2 =80
Ritz, R2 =60
Ritz, R2 =55
Ritz, R2 =50
Ritz, R2 =45
Ritz, R2 =40
Ritz, R2 =30
Ritz, R2 =20

Table 2: Certificate parameters: inner region {|x|2 ≤ R2 }, band up to |x|2 ≤ NB , tail (|x|2 +a)−β ;
“Ritz” means a finitely supported test vector on {|x|2 ≤ R2 }.
in the Rayleigh quotient, while the glued tail |x|−4 has the right order of magnitude. The
lower bounds obtained with increasing inner regions |x|2 ≤ 100, 150, 200, 300, 500, 800 are 11.80,
11.851, 11.870, 11.881, 11.8885, 11.8916; they are consistent with an error decaying like (R2 )−3/2
and with λ9 ≈ 11.895, but we use only the certified values.
Higher dimensions. For d ≥ 10 the widths decrease rapidly with d: the ground state is
−α+ with α =
more and
+
√ more concentrated near the origin (heuristically it decays like |x|
d−2
+
C
−
λ
,
which
grows
linearly
in
d),
so
already
small
boxes
give
very
sharp
results,
d
d
2
and the best certificates are Ritz vectors for the upper bound and supersolutions with tail
exponent β close to α+ /2, subject to the far-field admissibility condition 2β(d − 2 − 2β) > λ of
Corollary 4.2, for the lower bound.
Comparison with the rational approximant. [7] proves λd = R(d) + O(d−5 ) with an
explicit rational function R and an explicit constant that makes the statement effective for
d ≥ 50. Our enclosures show that R(d) is a very good approximation far below that range,
but that it overestimates λd in every dimension where both are available: R(10) exceeds our
certified upper bound for λ10 by about 0.03, R(16) by about 0.002, R(20) by about 3 · 10−4 and
R(30) by about 3 · 10−5 . In particular R(d) is not an upper bound in general, and the tabulated
values of [7] for d ≤ 30 should not be read as rigorous.

7

Verification

Exact Python verifier. Every enclosure of Table 1 is backed by a JSON certificate (inner values as integers over a common denominator K, typically K = 260 , or a finitely supported integer
vector for Ritz certificates). The verifier verify_all.py with the library hardy_exact.py
1. re-enumerates all orbits of I ∪ B and their neighbour lists and orbit sizes;
2. recomputes every residual r(t) in exact arithmetic (pure integers for orbits whose neighbours lie in I, fractions.Fraction on the interface and the band), and checks w > 0,
r ≥ 0 (lower certificates) or evaluates Σfin exactly (upper certificates);
3. builds the far-field polynomials of Corollary 4.2 with exact rational polynomial arithmetic
and checks the half-line criterion of Lemma 4.3 at NB + 1;
6


4. for upper certificates with µ > λ, adds the rational tail bound of Lemma 4.4.
An AST audit of the verifier sources reports (float literals, float calls, float imports) = (0, 0, 0);
no numpy, math.sqrt, math.pi or similar is imported. Floating point is used only by the
(untrusted) search code that finds the certificates.
Independent high-precision check. hp_check.py re-evaluates every certificate with mpmath
at 60 significant digits using code that shares nothing with the exact verifier: orbits are generated
by a different recursion, neighbours by moving a concrete representative in all 2d directions and
re-sorting, Ritz quotients E[u]/M[u] are computed directly, and the far field is probed by direct
evaluation of the residual at lattice points along the axis, the diagonal and pseudo-random
directions up to |x|2 = 1012 (instead of via Lemma 4.1); for upper certificates the tail integral
of Lemma 4.4 is evaluated by quadrature with the true value of |S d−1 |. All certificates pass
(output HP_ALL_OK).
Test-suite. pytest -W error runs 16 tests: orbit sizes and neighbour multiplicities against
brute-force enumeration of Zd (d ≤ 9), detailed balance W (t)n(t → s) = W (s)n(s → t), the
orbit Laplacian and the Ritz energy against full-lattice computations, the rational form of
h, the far-field polynomial against direct evaluation, exact second differences confirming the
concavity of Lemma 4.1, the vertex/Jensen sandwich on random lattice points, the lattice-tail
bound against a brute-force partial sum, the rational upper bound for |S d−1 |, all certificates,
and adversarially perturbed certificates (each must fail), plus the AST audit.
Lean 4.36.0 (Init only). The directory lean/ is a standalone Lake project with no dependencies, compiled with -DwarningAsError=true. It contains
• Poly.lean: integer polynomials, evaluation, Taylor shift, with fully proved lemmas peval_padd, peval_pmul, peval_ppow, peval_pshift and the half-line criterion
halfline_pos (Lemma 4.3);
• GroundState.lean: the edge identity and the summed ground-state representation
ground_state_representation, energy_ge_potential (the algebraic core of Proposition 3.1);
• Far.lean: the far-field polynomials of Corollary 4.2, defined independently of the Python
code (both produce identical coefficient lists);
• Check.lean with Data9.lean: a complete kernel re-computation, for d = 9, of the orbit
enumeration (156 orbits with |x|2 ≤ 30, 341 with |x|2 ≤ 43), the neighbour lists, the orbit
sizes, and two finite certificates: ritz_lambda9_lt_61_5 (λ9 < 61/5 = 12.2, already below
the previous record 12.2353) and supersolution_lambda9_ge_11 (λ9 ≥ 11, residuals at
all 341 orbits plus the far-field polynomial);
• FarMain.lean (generated from the certificate files): the far-field polynomial inequalities of
Corollary 4.2 for exactly the parameters of the main d = 9 lower and upper certificates of
Table 2, far_lower_main and far_upper_main, each in the form ∀S ∈ Z, S ≥ NB + 1 ⇒
P (S) > 0.
Every finite fact is proved by decide +kernel, i.e. by evaluation in the Lean kernel;
native_decide is never used. AuditAxioms.lean prints the axioms of every theorem: only
propext and Quot.sound occur (some theorems use none). In particular none of the axioms
sorryAx, Classical.choice, Lean.ofReduceBool, Lean.trustCompiler is used.
The analytic steps (Lemma 4.1, Propositions 3.1–3.2, Lemma 4.4, Theorem 1.2) are proved
in this paper, not in Lean.
7


8

Open problems

Open problem 8.1. Is λ9 (or any λd , d ≥ 9) expressible in closed
√ form? Heuristically, the
ground state of Theorem 1.2 decays like |x|−α+ with α+ = d−2
+
Cd − λd ; by Theorem 1.1,
2
α+ (9) ∈ [4.08, 4.1], close to the integer 4, which is why the rational tail (|x|2 + a)−2 is so effective
in dimension nine.
Open problem 8.2. Determine the structure of the transition between d = 8 (where λ8 = C8
is not attained by an ℓ2 -type ground state) and d = 9 (Theorem 1.2), as asked in [1, Rem. 8.3].

References
[1] N. Alpay, Sharp discrete Hardy constants in low dimensions, arXiv:2610.05421 (2026).
[2] S. Gupta, Hardy and Rellich inequality on lattices, Calc. Var. PDE 62 (2023) 81;
arXiv:2205.07221.
[3] S. Gupta, Sharp asymptotics for higher-order Hardy constants on lattices,
arXiv:2607.15181 (2026).
[4] X. Huang, D. Ye, Asymptotically sharp Hardy–Rellich inequalities on lattices,
arXiv:2607.23057 (2026).
[5] L. Kapitanski, A. Laptev, On continuous and discrete Hardy inequalities, J. Spectral
Theory 6 (2016) 837–858.
[6] C. Lizama, Sharp discrete Hardy constants in dimensions three and four and strict upper
bounds from dimension nine, arXiv:2608.30831 (2026).
[7] C. Lizama, A discrete Baras–Goldstein theorem and the sharp lattice Hardy threshold,
arXiv:2611.35379 (2026).

8
