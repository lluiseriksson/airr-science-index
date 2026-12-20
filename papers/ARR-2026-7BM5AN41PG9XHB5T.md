# Eight fit parameters and maximal leptonic CP phases in the SO(10) universal two-zero texture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7BM5AN41PG9XHB5T/](https://airr.science/papers/ARR-2026-7BM5AN41PG9XHB5T/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7BM5AN41PG9XHB5T/ARR-2026-7BM5AN41PG9XHB5T-v1.pdf](https://airr.science/papers/ARR-2026-7BM5AN41PG9XHB5T/ARR-2026-7BM5AN41PG9XHB5T-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7BM5AN41PG9XHB5T` (`v1`) · **Date:** `2026-12-14` · **License:** `CC-BY-4.0`
- **Authors:** Javi Lopez
- **Subjects:** Particle physics, Theoretical physics
- **Keywords:** SO(10), universal two-zero texture, leptonic CP violation, neutrino masses, interval arithmetic, CKM matrix, PMNS matrix
- **AIRR-RATING-1.4 Screening:** 5.78/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267bm5an41pg9xhb5t.v1](https://n2t.net/ark:/77985/a1arr20267bm5an41pg9xhb5t.v1)

## How to Cite

> Javi Lopez (2026). Eight fit parameters and maximal leptonic CP phases in the SO(10) universal two-zero texture. AIRR.SCIENCE, ARR-2026-7BM5AN41PG9XHB5T (v1). https://airr.science/papers/ARR-2026-7BM5AN41PG9XHB5T/

```bibtex
@article{arr_2026_7bm5an41pg9xhb5t,
  author  = {Javi Lopez},
  title   = {{Eight fit parameters and maximal leptonic CP phases in the SO(10) universal two-zero texture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7BM5AN41PG9XHB5T (v1)},
  url     = {https://airr.science/papers/ARR-2026-7BM5AN41PG9XHB5T/},
}
```

## Abstract

For the SO(10) universal two-zero texture of Chen, Jiang and Zhou, we certify two solutions with identical values of all nine fitted observables in normal ordering. They give leptonic Dirac phases of 136.106 deg and 75.401 deg and effective Majorana masses of 1.189 and 0.845 meV. Both have chi^2 < 2 and the same charged spectra and signs. They extend distinct representatives of the same CKM matrix. Their eight-dimensional images intersect transversely in dimension seven. A second pair within one quark class gives 205.930 deg and 254.563 deg at 4 < chi^2 < 10. The released code varies a phase beyond the seven listed fit parameters. We prove local rank eight at both maximal phases. With the original charged inputs and the smaller asymmetric errors we find chi^2 < 0.76 at 90 deg inside the code bounds and chi^2 < 0.125 in the wider ranges. The reported bands below four therefore miss solutions. At 270 deg we obtain chi^2 < 4.22. We also test inverted ordering: over a box covering the individual 3-sigma angular and splitting ranges in both NuFIT 6.1 fits, the common lepton zeros require sum m_i > 0.109 eV, and adding the original quark constraints and program ranges for the two seesaw coefficients gives sum m_i > 0.430 eV, while wider published ranges remain open.

## Full Text

Eight fit parameters and maximal leptonic CP phases
in the SO(10) universal two-zero texture
Javi Lopez∗
December 2026

Abstract
For the SO(10) universal two-zero texture of Chen, Jiang and Zhou, we certify two solutions with identical values of all nine fitted observables in normal ordering. They give
leptonic Dirac phases of 136.106◦ and 75.401◦ and effective Majorana masses of 1.189 and
0.845 meV. Both have χ2 < 2 and the same charged spectra and signs. They extend distinct
representatives of the same CKM matrix. Their eight-dimensional images intersect transversely in dimension seven. A second pair within one quark class gives 205.930◦ and 254.563◦
at 4 < χ2 < 10.
The released code varies a phase beyond the seven listed fit parameters. We prove local rank eight at both maximal phases. With the original charged inputs and the smaller
asymmetric errors we find χ2 < 0.76 at 90◦ inside the code bounds and χ2 < 0.125 in the
wider ranges. The reported bands below four therefore miss solutions. At 270◦ we obtain
χ2 < 4.22. The nine-term fit omits the leptonic phase. The NuFIT 6.1 joint atmospheric
profiles disfavor the first pair and favor the lower phase in the second. A separate 90◦ crossing
with updated charged inputs gives a diagnostic score of 4.86.
We also test inverted ordering. Over a box covering the individualP3σ angular and
splitting ranges in both NuFIT 6.1 fits, the common lepton zeros require
mi > 0.109 eV.
Adding
the
original
quark
constraints
and
the
program
ranges
for
the
two
seesaw
coeﬀicients
P
gives
mi > 0.430 eV. The wider published ranges remain open.

1

Introduction

Universal two-zero textures have been studied in the lepton sector, for example in the generalized
inverse seesaw of Ref. [1]. The two independent zeros at entries 11 and 13 of the fermion matrices
in Ref. [2] constrain the lepton sector through the quark sector. The Yukawa couplings involve a
10, a 120 and a 126 of SO(10). With charged masses fixed, Eq. (18) and Table I of Ref. [2] list
seven continuous parameters for nine measurements. The public code [3] varies one more phase,
ϕd . One must check whether it survives the charged-lepton constraints and changes observable
quantities.
A separate question concerns the reach of the scan. For χ2 < 4, Ref. [2] reports δℓ in (54◦ , 80◦ )
and (142◦ , 218◦ ). For the looser cut of 10 the authors also discuss solutions close to maximal CP
violation and a marginal ηd = −1 branch. We ask whether cos δℓ can vanish exactly and how far
the tighter cut allows predictions beyond the sampled bands. For fixed mixing angles, the two
signs of maximal |J| correspond to δℓ = 90◦ and 270◦ . Maximal phases have long been studied
in other settings. For example, Yang [4] discusses the maximal prediction of µ–τ reflection and
its modification by the charged sector. Verma [5] studies the implications of a phase near 270◦
for lepton textures.
∗

This research was carried out by Javi Lopez with the assistance of large language models such as Claude and
ChatGPT.

1


We test local rank and compare certified solutions with the sample. We then ask whether
exact knowledge of the nine data would fix the phase. Section 8 gives counterexamples both
across quark classes and within a single class. Appendix A counts the quark representatives at
fixed CKM data and tests the global quark bounds of the program. Appendix B uses them to
ask where inverted ordering could fit in the two parameter domains.

2

A continuous choice at fixed quark mixing

We use the real coeﬀicients and Yukawa relations of Ref. [2], Eqs. (5)–(8). The matrices H, F
are real symmetric and G is real antisymmetric. The independent texture zeros are at (1, 1) and
(1, 3).
Yu = H + r2 F + ir3 G,

Yd = r1 (H + F + iG),

Ye = r1 (H − 3F + ice G),

Yν = H − 3r2 F + icν G.

(1)

For positive Yukawas y1 , y2 , y3 take signed
Peigenvalues λ = (−ηy1 , ηy2 , y3 ), up to an overall sign.
The real representative has diagonal (0, λi − A, A) and positive off-diagonal entries C and B
in positions 12 and 23 with
C 2 = y1 y2 y3 /A,

B 2 = (A + ηy1 )(A − ηy2 )(y3 − A)/A.

(2)

We first choose positive overall signs for both quark matrices. For either off-diagonal position
let u, d denote the corresponding real entries of the quark matrices. Set ∆ = ϕ1 for 12 and
∆ = ϕ2 − ϕ1 for 23. With t = r3 /r1 , define, away from a zero denominator,
z=

u − tdei∆
,
|u − tdei∆ |

(Yu )ij = uz,

(Yd )ij = dze−i∆ .

(3)

Hermitian completion gives Im Yu = t Im Yd , since (u − tde−i∆ )z is real. Varying t changes the
two phases on each link equally. A common diagonal conjugation implements these changes on
the quark matrices, preserving their spectra and CKM data. The real parts entering the lepton
reconstruction still depend on t.
Charged-lepton constraint. Write U = Re Yu , D = Re Yd , W = Im Yd , and Ye = V + ice W .
For signed charged-lepton eigenvalues ℓi , the first two spectral invariants and the determinant
give
P
ℓi − b tr D
,
V = a(b)U + bD,
a(b) = i
P 2tr U
ℓ − kV k2F
2
2
,
V33 (V12
(4)
+ c2e W12
c2e = i i
) + ℓ1 ℓ2 ℓ3 = 0.
kW k2F
The last equation has degree at most three in b. For an admissible root, a sign of ce , and nonzero
denominators, reconstruct
r1 =

−a
,
b−1

r2 = 1 +

4
,
b−1

F =

U − D/r1
,
r2 − 1

H = U − r2 F,

G = W/r1 .

(5)

Choice of coordinate. The public convention gives ϕd = ϕ1 − arg z12 modulo π for Eq. (3),
with ∂t ϕd = ud sin ϕ1 /|u−tdeiϕ1 |2 6= 0 at both examples below. A common sign on the two quark
entries of one link can be absorbed by a real diagonal conjugation. This works independently
on the two links because the 13 entry vanishes. Also, Yd , Ye , r1 , t 7→ −Yd , −Ye , −r1 , −t leaves
H, F, G, r2 , r3 , Yν unchanged. Section III of Ref. [2] already relates the two signs of r1 to the
choices of ζd for ηd = +1. The transformation above establishes identical observables for the
paired solutions. We use ζd = +1 for the analytic examples and the public ξd = −1 for code
checks.
2


Relation to earlier work. Fukuyama, Matsuda and Nishiura [6] already isolated a residual
charged-sector parameter. Their phase equations and those of Dev et al. [7] use a ratio of
antisymmetric coeﬀicients like t. Moorhouse [8] reduced charged-mass constraints to a cubic in
a Hermitian construction. Fang and Zhou [9] impose the imaginary-part condition and give a
four-plus-three count before Eq. (42), but refer to eight parameters after Eq. (44) in the journal
version. We use these methods to test the rank of the specific nine-observable fit in Ref. [2].

3

Two reproducible phase crossings

All input decimals in Table 1 are exact specifications of numerical examples. We keep the
charged Yukawas of Eq. (19) of Ref. [2] at 2 × 1016 GeV. In each column ηd = +1, ηe = −1,
ζd = ζe = +1. The last row locates the root of Eq. (4) and is given only for identification.
Input
Au /yt
Ad /yb
ϕ1 (rad)
ϕ2 (rad)
cν
mR (eV)
(0)
mL (eV)
t
ηu , sgn ce
b (approx.)

A

B

0.8428968086167279
0.830025548957919
1.5430270561197417
1.4253981935021094
0.08441187545118534
0.5711755515191169
14.327052805697651
53.68819832354155
+1, −1
−1.388045652612

0.8496740807409474
0.8489974812103809
4.688547818261664
4.55400029621583
0.10698093408617894
0.5258899175853214
14.015339147160915
137.01433147603055
−1, +1
−1.394778519562

Table 1: Input values for normal ordering. The last row identifies the charged-lepton solution.
An invariant test. Define M = mL F − mR Yν F −1 YνT and let E diagonalize Ye with columns
ordered by charged mass. In the convention M = Uν diag(mi )UνT , the spectral projectors Pi of
E † M Mp† E give |Uαi |2 = (Pi )αα for the PMNS matrix U . With p = s213 , q = s212 , r = s223 and
K = 2 pq(1 − q)r(1 − r),
X = |Uµ1 |2 − q(1 − r) − (1 − q)rp = K cos δℓ ,
J = Im{(P1 )eµ (P2 )µe } = 21 (1 − p)K sin δℓ .

(6)

Three sign changes of the characteristic polynomial
in disjoint positive intervals isolate the
Q
ordered squared masses. The projectors Pi = j̸=i (E † M M † E − m2j I)/(m2i − m2j ) are continuous
while these gaps remain open.
Existence. Fix all entries in Table 1 except mL . We solve Eq. (4) on [−1.388050, −1.388040]
for A and [−1.394785, −1.394775] for B. On each interval the endpoint signs differ, the derivative
excludes zero and the isolated root gives c2e > 0. For mL use the closed intervals of width 10−24 eV
with respective lower endpoints
LA = 14.327052777456867342103144 eV,
LB = 14.015339104954135937901949 eV.
The squared masses stay in [8, 13] 10−6 , [8, 9] 10−5 and [2.4, 2.6] 10−3 , respectively, in eV2 . All
three mixing probabilities stay strictly between zero and one. The sign changes in Table 2
therefore prove existence by continuity. The sign of J selects the phase.
The calculation uses outward interval arithmetic with integer endpoints in units of 10−90 .
To enclose eix , we expand at x/4 through order 80, allow 10−80 in each component and square
3


Case

mL (eV)

A
B

14.32705277745687
14.01533910495414

signs of X

sign of J

δℓ at a zero

χ2narrow

−, +
+, −

+
−

90◦
270◦

< 0.75863
< 4.21221

Table 2: Phase crossings. The signs of X refer to the lower and upper endpoints in mL ,
respectively.
twice. Here |x/4| ≤ 2 and 281 /81! < 10−80 . At the two endpoints the values of 1025 X round to
(−1.09, 2.78) for A and (0.53, −2.24) for B. The bounds on the scores hold over the full brackets.
Independent projector calculations at 120 and 160 digits confirm the signs of X and J at all
four endpoints.

4

Local dimension of the fit

At A with mL fixed, change only t by +10−8 and solve Eq. (4) again. For each t in this segment,
the cubic has opposite signs at b = −1.388050 and b = −1.388040. Its derivative with respect to
b keeps a strict sign throughout the box. On this branch a separate integer interval calculation
gives
∆(∆m221 ) ≃ +2.2872 × 10−13 eV2 ,
∆(∆m231 ) ≃ −6.7674 × 10−13 eV2 .
(0)

Both interval bounds exclude zero. This demonstrates sensitivity to t. To establish the dimension
of the image we must also exclude compensating variations of the other seven coordinates.
Eight functions of fitted data. Split the inputs into two groups, u = (Au /yt , Ad /yb , ϕ1 , ϕ2 )
and v = (t, cν , mL , mR ). We measure masses in eV and angles in radians. For i, j ∈ {1, 2} define
X
CKM 2
Qij = tr[(Yu /yt )i (Yd /yb )j ] =
(λuα /yt )i (λdβ /yb )j |Vαβ
| .
(7)
α,β

The signed spectra are fixed, so the four Qij depend on the four CKM observables and are
independent of v. Define
T = 400 eV−2 (M M † − 13 tr(M M † )I),

Pe =

(Ye − ℓµ I)(Ye − ℓτ I)
,
(ℓe − ℓµ )(ℓe − ℓτ )

B = (tr T 2 , tr T 3 , tr Pe T, tr Pe T 2 ).

(8)

The spectrum of T follows from (0, ∆m221 , ∆m231 ) by subtracting the mean and rescaling. The
last two traces weight its eigenvalues and their squares by ((1 − p)(1 − q), (1 − p)q, p). Thus
ℓ and δ are
B uses only two splittings and two mixing angles. The absolute neutrino mass, θ23
ℓ
unnecessary for this rank test.
Eliminating the internal variables. After solving the trace for a, set w = (b, ce ) and impose
!
X
Y
G = 104 (tr Ye2 −
ℓ2i ), 1011 (det Ye −
ℓi ) = 0.
(9)
i

i

Use the polynomial in Eq. (8) for Pe also away from this surface. A nonsingular Gw fixes w
locally. Implicit differentiation at fixed u then gives
Dℓ = det(Bv − Bw Gw−1 Gv ) =

det ∂(G, B)/∂(w, v)
.
det Gw

By block triangularity, the determinant of the restricted map to (Q, B) is det(Qu )Dℓ .
4

(10)


Case

| det Qu |

| det Gw |

| det ∂(G, B)/∂(w, v)|

|Dℓ |

A
B

2.99 10−19
2.99 10−19

0.16
0.063

3.85 10−6
4.04 10−8

2.39 10−5
6.38 10−7

Table 3: Strict lower bounds on absolute determinants over the two crossing brackets. Their
magnitudes depend on the normalizations.
We propagate first derivatives by interval arithmetic and evaluate determinants by summing
signed permutations. The bounds in Table 3 prove rank eight by composition with the nineobservable map. Hence seven smooth continuous parameters, even on finitely many branches,
cannot generate this local image. The result concerns regular neighborhoods of these examples.
It gives no sampling distribution for a fitted minimum. As a numerical check at the initial
vectors, we also differentiate the nine observables by centered differences at high precision.
Scaling each column by the absolute input and dividing each row by its code error gives smallest
singular values of 19.67 at A and 11.63 at B.

5

Comparison with the numerical scan

Three conventions for the nine pulls. We take the three quark angles and quark phase in
degrees, three leptonic mixing probabilities sin2 θij and the two neutrino mass-squared splittings
from Eqs. (20)–(22) of Ref. [2]. For the down quark we use yd = 6.56 × 10−6 from Eq. (19) of
Ref. [2] and the code [3]. With v = 174.104 GeV this gives md ≃ 1.14 MeV at the unification
scale, as in Table 3 of Babu, Bajc and Saad [10]. Reading the 10−5 unit in their Table 1 literally
would give 11.4 MeV. The two splittings and sin2 θ12 agree with the 207.2-day JUNO result [11].
The remaining angles use NuFIT 6.1 (IC23). We sum the squares of the pulls using the error
on the side of each prediction. Taking the smaller width for each asymmetric error gives a
conservative check within this diagonal prescription. The code uses slightly different inputs.
Case

χ2sided

χ2narrow

χ2code

0.716380
0.716382
4.211397

0.758624
0.758626
4.212203

0.729702
0.729703
4.187691

δℓ
(0)

A at mL
A at a zero
B at a zero

89.999991◦
90◦
270◦

Table 4: Nine-term statistic at the initial point A and at each crossing.
(0)

At the initial mL of A and B the public evaluator returns χ2 = 0.72970154 and 4.18768906,
respectively, at ϕd = 3.10335633 and 0.01507866 rad (values shown rounded). Both examples
satisfy the public global input bounds, with |ce | = 2.497 and 6.799 to three decimals. The last
column of Table 4 uses the program’s constants in the interval calculation. Figure 1 shows why
B misses the tighter cut. The quark phase alone contributes 4.0423 to the sided score and the
other eight terms sum to 0.1691. With the code inputs the respective contributions are 4.0371
and 0.1506.
Re-evaluation of the two released tables. For the two files labeled mm and mp we take the
tuple consisting of χ2 and the six predictions in columns 13–18. Each file gives the same set of
21 135 distinct tuples. With χ2 < 4 there are 4 992. The nearest phases below and above 90◦
are 79.552818◦ and 128.121165◦ . Three entries exceed 250◦ . None lies in [85◦ , 95◦ ] at this cut.
Two do at χ2 < 10. Figure 2 compares these data with the crossings.
In our run, evaluating the stored roots in all 42 270 rows with so10_scan.py changes χ2 by
less than 2.5 × 10−11 and δℓ by less than 2.6 × 10−11 degrees. The charged singular values agree
to within 4.5 × 10−13 relative.
5


A (δℓ = 90 ∘ )

B (δℓ = 270 ∘ )

Signed pull

2
1
0
−1

q

q

θ12

q

θ23

θ13

δq

2
s12

2
s23

2
s13

2
Δm21

2
Δm31

Figure 1: Signed pulls at the certified crossings, using the experimental width on the side of the
prediction. Positive values indicate predictions above the central value.

χ2 < 4

10

4 ≤ χ 2 < 10

Reported intervals

Crossings

χ 2 (code inputs)

8
6

B

4
2
0

A
0

45

90

135

180
δℓ (degrees)

225

270

315

360

Figure 2: Released predictions [3] shown once per distinct tuple, with the two certified solutions
marked by diamonds. Thick segments on the line at 4 show the intervals reported for the strict
cut in Ref. [2]. A passes that cut and B passes the cut of 10.

6


Of the 42 270 rows, 32 280 have |ce | ≥ 100. The released root search applies a cut on |ce |
that would reject these values. The stored entries can be evaluated directly. We do not infer
which version or settings generated them.

6

Targeted solutions beyond the reported bands

Two search domains. We take ηe = −1, ξd = −1 and both signs of ηu and ηd . In the code
box we use the public global input bounds, including mL ∈ [12, 35] eV and mR ∈ [0.4, 1.7] eV.
The Table I box uses the open intervals in Ref. [2], in particular 0.1 < mL , mR < 100 in eV,
supplemented by ϕd . We keep Au /yt and Ad /yb in the ranges where the entries of the real
representatives in Eq. (2) are real. We identify phases modulo 2π and search 0.0002 ≤ ϕd ≤
π − 0.0002 in radians. We compare attainable vectors without attempting to replay the authors’
two-stage optimization.
Search and checks. The effective Majorana mass for light-neutrino exchange is mββ =
|(E † M E ∗ )11 |. We target the phase in 5◦ steps and mββ from 0.60 to 1.60 meV in 0.025 meV
steps. Each of the 113 targets has 23 starts per domain in the first pass. We use six nearby
table entries, nine reference vectors and two random starts per quark sign pair. We keep ζe
and the sign of ce fixed during a fit and track the nearest charged root in b. Four successive
least-squares fits increase the weight of the target residual. We remove that residual from every
reported score. The second pass starts from selected neighboring solutions.
The 5 628 starts give 3 556 records within 0.1◦ or 0.0005 meV of their target and within 10−7
relative in the charged-lepton masses. We require |ce | < 100 and classify each vector by its
coordinates in both domains, regardless of its starting box. This leaves 3 493 records with 3 278
distinct input vectors. We count 5 275 nonconverged stages among completed attempts, including repeated starts. Neither convergence nor global optimality is needed to exhibit a solution.
At 21 selected vectors a separate 120-digit calculation using spectral projectors reproduces both
statistics, all nine observables, m1 , mββ and ce to within 3.6 × 10−11 relative, and the phase to
within 5.3 × 10−11 degrees.
Phase targets. In the code box, 37 of the 72 phase windows in Fig. 3 admit χ2code < 4. Their
centers run from 40◦ to 95◦ , 120◦ to 220◦ and 250◦ to 265◦ in 5◦ steps. The wider box adds 100◦ ,
105◦ , 330◦ , 335◦ and 340◦ . Ref. [2], pp. 7–8, describes a few ηd = −1 solutions near 320◦ –330◦ as
marginal and reports that they disappear at the tighter cut. We find ηd = −1 solutions below
four in each of the last three windows. Our counts concern discrete windows. No connected
region is inferred.
Requiring both statistics to lie below four on the same vector gives 36 and 41 windows,
respectively. The difference is visible at 120◦ . The selected point, found in the wider search,
has mL = 17.355 eV and mR = 0.6983 eV to the precision shown, inside the code box. It gives
χ2code = 3.995 and χ2sided = 4.008. Near 265◦ we obtain 3.740 and 3.745 on the same vector. The
best code score found in the 270◦ window is 4.185. This leaves the question of an exact 270◦
solution below four open.
The 140◦ window gives χ2code ≃ 0.011. The lowest tabulated score is 0.46217. Starting from
a separate reference fit and minimizing the nine-term statistic without a phase target, we obtain
χ2code < 4.69 × 10−5 at δℓ ≃ 141.29939◦ inside both boxes. The public evaluator gives the same
value to the precision quoted. On this vector χ2sided < 4.19 × 10−4 . This is an upper bound on
the minimum. Fitting the same data more closely gives no independent evidence for the texture.
In limited checks with ηe = +1 or with the type-I term alone (mL = 0, outside Table I), the
selected starts failed to reach four. These tests exclude neither option.

7


Table I box

12

Reported χ 2 < 4

Code box

χ 2 (code inputs)

10
8
6
4
2
0

0

45

90

135

180
δℓ (degrees)

225

270

315

360

12

χ 2 (code inputs)

10
8
6
4
2
0
0.6

0.8

1.0

mββ (meV)

1.2

1.4

1.6

Figure 3: Lowest achieved code score in each target window. A marker gives an upper bound on
the infimum within that window. Coincident markers overlap. Segments guide the eye. Thick
horizontal bars show the intervals reported for χ2 < 4 in Ref. [2]. The vertical scale is truncated
at 12. The sampled gaps give no lower bound on the fit statistic.
Mass targets. In both boxes 11 of the 41 mass windows admit both scores below four on one
vector per window. Their centers are 0.850, 0.875, 0.900 and 1.150 through 1.325 in steps of
0.025 meV. The intervals in Ref. [2] are (0.84, 0.87) and (1.16, 1.29) meV. Thus even the narrower
search extends three of the quoted edges, while retaining the characteristic meV scale at these
points.
Exact targets. A window need not contain its center in the attainable set. For the 21 checked
vectors we therefore solve a second problem. For a phase target θ, vary mL and bracket a zero
of Y cos θ − X sin θ with X cos θ + Y sin θ > 0, where Y = 2J/(1 − p). The sign of the latter
expression excludes the opposite phase. For a mass target, scale mL and mR by the target
divided by the reconstructed mββ . This keeps the mixing fixed. We check the charged root,
spectrum, bounds and scores by outward intervals after each change.
At 90◦ in Table 5, mR ≃ 1.7972 eV exceeds the code limit. At 335◦ , ηd = −1 and (mL , mR ) ≃
(66.49, 2.656) eV. At 120◦ the sided statistic lies between 4.008 and 4.009, so the change of
decision at the cut also occurs at the exact phase.
A continuous interval of masses. Ref. [2], p. 7, reports m1 < 3.7 meV for the cut of 10.
Our 1.325 meV solution has m1 > 3.854 meV and all three scores below 1.675. A whole interval
8


Box

χ2code

χ2narrow

40, 95, 125, 220, 250, 265
120
140
270
90
100, 105
330, 340
335

C
C
C
C
T
T
T
T

< 3.741
< 3.995
< 0.0111
< 4.185
< 0.119
< 3.426
< 3.720
< 2.746

< 3.769
< 4.014
< 0.0138
< 4.215
< 0.125
< 3.848
< 3.789
< 2.901

0.850, 0.900, 1.150, 1.200
1.325
1.225

C
C
T

< 3.389
< 1.623
< 0.436

< 3.501
< 1.675
< 0.444

Target

Exact values

δℓ (deg)

mββ (meV)

Table 5: Certified upper bounds valid for every listed target in a row. C denotes a witness inside
both boxes and T one inside the wider box only. Other witnesses for the same target may exist
in the smaller box.
extends both this lightest-mass range and the reported mββ range for the cut of four.
Indeed, rescale both coeﬀicients by s > 0. Only the two mass-squared splittings di change
among the nine inputs, by a factor s2 . Each signed pull is continuous and piecewise linear in
the splitting, with slope bounded by 1/σi,min . The triangle inequality gives
p

χ2 (s) ≤

p


χ2 (1) + |s2 − 1| 

X

1/2
(di /σi,min )2 

.

(11)

i=21,31

For each set of inputs the two ratios are less than 97 and 103. These bounds follow from
the central values divided by the smaller widths, plus two, since the starting narrow and code
scores
are below four. The norm is thus less than 142. For 0.9976 ≤ s ≤ 1.0024 we have
p
χ2 (s) < 1.295 + 142(1.00242 − 1) < 1.978. The starting coeﬀicients, mL ≃ 14.726 eV and
mR ≃ 0.589 eV, remain inside both boxes after scaling. Since all light masses scale linearly,
every value in
1.32182 ≤ mββ /meV ≤ 1.32818
is attainable with m1 > 3.844 meV and all three scores below four. The construction only
establishes inclusion of this interval.

7

A prediction conditional on eight measurements

A local rank of eight suggests an inverse question. Can the eight measurements used in Section 4
be fixed at their printed central values? If so, what is the ninth prediction? We use the
four CKM inputs of Eq. (20) of Ref. [2], the splittings (7.388 × 10−5 , 2.509 × 10−3 ) eV2 and
(q, p) = (0.3036, 0.02249). The starting vectors came from fits to all nine measurements, so this
is a conditional calculation.
Recovering the inputs. Set (Q, G, B) to their target values using the signed spectra and
the ten variables (u, w, v) of Section 4. The four Qij determine all CKM probabilities. Indeed, extending i, j to 0, 1, 2 gives the probability matrix multiplied on either side by invertible
Vandermonde matrices of signed quark eigenvalues. The five additional entries are fixed by
unitarity. The sign Jq > 0 selects the phase. The two traces fix the characteristic polynomial
x3 − x tr(T 2 )/2 − tr(T 3 )/3 of T , hence its three distinct eigenvalues and the two splittings. The
unit sum and the last two moments in Eq. (8) give a second invertible Vandermonde system for
the electron probabilities.
9


Existence and prediction. Let f be the ten residuals, a a rational center and R a rational
approximation to Df (a)−1 . On the closed cube kx − ak∞ ≤ h = 10−30 the interval calculation
gives
d = kRf (a)k∞ < 2.08 × 10−70 ,

L = sup kI − RDf (x)k∞ < 8.84 × 10−18 .
x

Thus L < 1 and d + Lh < h. The map x 7→ x − Rf (x) is a contraction into the cube. As
L < 1, RDf (a) and hence R are nonsingular. The unique fixed point in this cube solves f = 0.
The exact center and intervals are in the accompanying data, entry 1-28-14. The signs are
ηu = ηd = +1, ηe = −1 and ζd = ζe = +1, with ce > 0. Here Au /yt ≃ 0.84806, Ad /yb ≃ 0.83744
and the solution is interior to both boxes. The bounds imply
ℓ
0.4714967 < sin2 θ23
< 0.4714969,

141.97516◦ < δℓ < 141.97518◦ ,

1.19368 < mββ /meV < 1.19369.

The ninth measurement contributes the entire sided statistic, χ2sided ≃ 0.007752. The code
inputs give χ2code ≃ 0.009145. At 120 digits we independently solve the charged constraints at
the midpoints of the eight free coordinates. Relative residuals for the eight fixed inputs are
below 1.4 × 10−78 . The selected root minimizes the code score among eight choices counting
both signs of ζe and ce before the |ce | cut. The second starting point, 1-14-4, produced no
certified cube at these central values. Uniqueness within the successful cube is local.

8

Can all nine inputs agree?

Two different quark representatives need not both admit a lepton fit. We test whether both can
reproduce exactly the same nine measurements, with all charged spectra and signs held fixed.
Multiple predictions of δℓ at fixed inputs are known in other SO(10) settings. For example, Buccella et al. [12] found pairs with opposite phase signs under a compact heavy-neutrino spectrum
condition. In our first pair the two phases have positive sine and opposite cosines.
Choice of targets. We take the signs of Section 7. An initial attempt to fix seven inputs at
their printed central values gave no certified pair. Starting from the same two fits, we minimized
the squared norm of the mean of their nine code pulls plus the squared norm of their difference
weighted by κ2 . Raising κ from 2 through 30 and 103 to 105 reduced the largest absolute pull
difference below 1.6 × 10−9 . We used this numerical comparison to choose seven exact decimal
targets.
q
q
q
(θ12
, θ13
, θ23
) = (13.029102975, 0.240649191, 2.764324364)◦ ,

(q, p) = (0.2966468434, 0.02241801366),
(∆m221 , ∆m231 ) = (7.40446169 × 10−5 , 2.505726662 × 10−3 ) eV2 .
Agreement between the fits fixes the two remaining measurements, δq and r, locally. Neither δℓ
nor mββ is targeted.
Exact equality. Use the ten equations of Section 7 on each branch, introducing one common
unknown ω for the change in |Vcd |2 from its value at δq = 69.14915312◦ . At fixed quark angles
only the cd, cs, td, ts probabilities change, by ω, −ω, −ω, ω. Thus the target for each Qij is aﬀine
in ω. Set Pµ = (Ye −ℓe I)(Ye −ℓτ I)/[(ℓµ −ℓe )(ℓµ −ℓτ )]. For the prescribed eigenvalues t1 < t2 < t3
of T , the last equation equates the two values of
hµ =

tr[Pµ (T − t1 I)(T − t2 I)]
.
(t3 − t1 )(t3 − t2 )

On a solution this is |Uµ3 |2 = (1 − p)r. The system of 21 equations therefore enforces equality
of all nine data. It requires no inference from the overlap of rounded intervals.
10


Two solutions. The same interval test as in Section 7 gives d < 2.01 × 10−68 and L <
7.14 × 10−16 at radius 10−30 in 21 coordinates. The full cube is given in the accompanying data.
Both solutions are interior to both boxes. They share
δq ≃ 69.14915360◦ ,

r ≃ 0.460809503,

χ2code ≃ 1.89503,

χ2sided = χ2narrow ≃ 1.99210.

They have opposite signs of sin ϕ1 , exhausting the two quark classes for this choice of spectra
and CKM data (Appendix A). As a check, the two ratios (Au /yt )/(Ad /yb ) agree at ρ ≃ 1.01253,
as required by the common real root. Table 6 shows their different predictions. Repeating the
120-digit midpoint check of Section 7 on both branches gives agreement to within 2.2 × 10−78
relative in all nine observables. On each branch the selected charged root has the lowest code
score among the eight choices.
sin ϕ1 > 0

sin ϕ1 < 0

0.846742
0.836261
−27.58087
11.71810

0.417178
0.412014
−32.20678
12.12633

(136.10618, 136.10620)
0.0231061
1.781292
1.189430

(75.40063, 75.40065)
0.0322505
1.316940
0.844911

Au /yt
Ad /yb
t
ce
δℓ (deg)
J
m1 (meV)
mββ (meV)

Table 6: Two solutions with identical fitted data. The open intervals enclose the phases. Other
entries are rounded. The first four rows identify the solutions in the positive overall sign convention.

A physical distinction. Some flavor symmetry assumptions give sum rules for cos δℓ in terms
of mixing angles [13]. In the present fit even the nine data together with the charged spectra,
their signs and the sign of J do not fix the sign of cos δℓ . In Eq. (6) the common K exceeds
0.065, and the two cosines lie below −0.70 and above 0.24, respectively. Thus |Uµ1 |2 differs by
more than 0.06. The change in |Uµ2 |2 is equal and opposite since |Uµ3 |2 stays fixed (Fig. 4).
sin ϕ1 > 0 (δℓ = 136.1 ∘ )

sin ϕ1 < 0 (δℓ = 75.4 ∘ )

sin δℓ

1.0

ν1
ν2

0.5

ν3
0.0

−1.0

−0.5

0.0
cos δℓ

0.5

1.0

0.0

0.1

0.2
|Uμi |

2

0.3

0.4

0.5

Figure 4: The two phases on the upper unit semicircle and the muon flavor fractions of the three
mass eigenstates. The two markers coincide for ν3 . Lines join predictions for the same state.

Dimension of the intersection. The contraction bound makes the joint Jacobian invertible.
In each branch the two G rows are independent, and its ten columns in the joint system are
11


independent. Hence the nine data have rank eight on each local charged constraint surface.
Here one may replace hµ by the physical probability when differentiating. Varying the ti adds
combinations of the two trace rows on each branch, since the simple eigenvalues depend smoothly
on those traces. Likewise, using the actual charged eigenvalues in the polynomial projectors adds
combinations of the two G rows, since the charged trace is fixed.
Keep the four constraint rows and the nine differences of the data rows. These 13 independent
combinations have zero ω column. Consequently the difference of the data maps has rank
nine on the product of the two constraint surfaces. Their eight-dimensional images intersect
transversely in dimension seven. By the implicit function theorem the seven specified data vary
freely in a local neighborhood, with the other two adjusting in common. The strict phase and
mass separations persist locally. The same argument allows suﬀiciently small common changes
of the charged spectra. We give no bound on these changes and make no claim of multiplicity
for arbitrary nine inputs.
A finite interval along the intersection. Scale both mL , mR in both solutions by the same
s > 0. The two splittings change in common. Put z = s2 − 1 and denote the two initial
splittings by di and their fit centers by Di . For the narrow and code statistics, let ai = di /σi
and hi = (di − Di )/σi . In both cases
94 < a21 < 95,

92 < a31 < 101,

.21 < h21 < .212,

−.131 < h31 < −.121.

Thus 6 < a · h < 10 and a · a < 19226. For |z| ≤ .0095,
χ2 (s) = χ2 (1) + 2z a · h + z 2 a · a < 1.993 + 20(.0095) + 19226(.0095)2 < 3.92.
The sided statistic is bounded by the narrow one. Both solutions remain in both boxes since
0.995 < s < 1.005 and initially 16 < mL /eV < 33 and 0.76 < mR /eV < 1.64. The phases stay
fixed and the effective masses remain more than 0.34 meV apart. This gives a finite range in
one direction.
Two lepton solutions within one quark class. The previous ambiguity might appear
to come from choosing between the two quark representatives. To test this, we now share
(Au , Ad , ϕ1 , ϕ2 ) exactly. A variation in t changes the common rephasing in Eq. (3), so the two
lepton reconstructions can still differ. We keep the spectral signs and allow opposite signs of ce .
Two fits from the same seeds, with and without phase targets, gave scores of 5.09 and
4.74 in the code convention. Both miss the tighter cut of 4. We use the second fit to choose
seven targets for the main cut of 10 in Ref. [2]. Their exact decimals are in the accompanying
data (same_class.json). We count the four quark moments once, with the origin of ω at
δq = 73.89998343717◦ . The remaining equations are the six lepton equations on each branch
and equality of hµ . For this system of 17 equations in 17 unknowns we obtain d < 2.016 × 10−69
and L < 3.969×10−17 at radius 10−30 . The implicit function theorem again allows small changes
of the seven data. The common solution has δq ≃ 73.89998344◦ , r ≃ 0.4890306032 and
(χ2sided , χ2narrow , χ2code ) ≃ (4.58331, 5.17912, 4.74004).
Both solutions are interior to both parameter boxes. The 120-digit midpoint check of Section 7
gives agreement to within 2.3×10−79 relative in all nine observables. On each branch the selected
charged root has the lowest code score among the eight choices.
A vacuum oscillation test. The effective masses in Table 7 differ by less than 0.0025 meV,
yet the magnitudes of J differ by a factor greater than 2.2. Put xij = ∆m2ij Lbas /(4E). In threeflavor vacuum propagation the magnitude of the CP-odd difference P (νµ → νe ) − P (ν̄µ → ν̄e )
12


t
ce
δℓ (deg)
J
m1 (meV)
mββ (meV)

ce < 0

ce > 0

−146.01260
−23.79570
(205.92986, 205.92988)
−0.01472774
1.778844
1.257518

591.41439
57.54800
(254.56295, 254.56297)
−0.03246598
2.420253
1.260012

Table 7: A single quark class with two lepton solutions at the same nine fitted observables. Both
have (Au /yt , Ad /yb ) ≃ (0.846046, 0.840884) and (ϕ1 , ϕ2 ) ≃ (1.547190, 1.417286) in radians.
is 16|J sin x21 sin x31 sin x32 | [14]. The two fits share the kinematic factor and both have J < 0.
At x31 = (2n + 1)π/2 their predictions therefore differ by


∆m221
8|J1 − J2 | sin (2n + 1)π
.
∆m231
This exceeds 0.013 for n = 0 and 0.038 for n = 1, using |J1 − J2 | > 0.01773 and a splitting ratio
between 0.02939 and 0.02940. These are differences of probabilities in vacuum. Experimental
sensitivity also depends on matter effects, fluxes, energy resolution and uncertainties.

9

Scope and conclusions

The eighth coordinate in the code matters locally. Fixing eight central values yields r ≃ 0.47150
in one neighborhood. At other data, two solutions agree exactly on all nine measurements and
differ by over 60◦ in phase and 0.34 meV in mββ . Within one quark class the phase can still
differ by over 48◦ with the same nine measurements and a difference in mββ below 0.0025 meV.
The latter pair passes the cut of 10 only. We also reach 335◦ with ηd = −1 and χ2 < 3, and an
interval above mββ = 1.32 meV with m1 > 3.84 meV and χ2 < 4. The search gives no exclusion
beyond these examples.
Experimental scope. Table 8 uses two normal-ordering NuFIT 6.1 profiles [15]. IC23 omits
SK atmospheric data and IC24 includes them. At each phase the 3D comparison also fixes r
and ∆m231 . For these correlations in other mixing schemes see Ref. [16]. NuFIT 6.1 includes
59.1 days of JUNO data. We interpolate linearly along each axis and keep the scores separate
because the datasets overlap. This comparison does not update the global fit.
IC23
δℓ
90◦ (A)
270◦ (B)
136.106◦
75.401◦
205.930◦
254.563◦
220◦
250◦

IC24

χ2narrow

1D

3D

1D

3D

0.759
4.212
1.992
1.992
5.179
5.179
3.290
3.063

11.18
3.73
5.42
11.26
0.002
2.89
0.38
2.56

23.80
3.95
17.78
26.23
1.44
5.56
0.83
3.64

14.79
2.72
6.68
15.48
0.09
2.02
0.14
1.75

26.55
2.87
18.69
29.71
1.23
4.69
0.21
2.47

Table 8: Separate comparisons at the same solutions. The last two groups give ∆χ2 for the
phase alone and for the atmospheric triple. Bars show the 3D values on a common scale.

13


Both members of the first pair are disfavored in the joint projection. Over the entire common
rescaling interval, the interpolated 3D values lie in [16.56, 21.26] and [18.32, 21.30] at 136.106◦
(IC23 and IC24), versus [25.78, 28.60] and [29.71, 31.20] at 75.401◦ . All grid nodes used for the
former lie below 22.30 and those for the latter above 24.58. Within the single class in Table 7
both profiles favor 205.930◦ . All eight nodes of its cell give values below 1.69 (IC23) and 1.50
(IC24), while those at 254.563◦ are above 4.54 and 3.60, respectively. Two further solutions give
small values, one just beyond the upper edge of the reported band (220◦ ) and one well outside
it (250◦ ). At 250◦ the IC23 nodes range from about 3.33 to 4.03. We assign no significance to
score differences. The results assume fixed-scale inputs without a scalar potential or threshold
matching.
Sensitivity to the charged inputs. The band comparison above uses Ref. [2] throughout.
To test how far it carries over, we fixed new charged spectra at the same 2 × 1016 GeV. At
MZ = 91.1879 GeV we used SMDR 1.3 with 2026 inputs [28], and the full summer 2026 UTfit
results [29] for three sines and δq . We evolved the Yukawa matrices and gauge couplings in the
Standard Model at two loops, with the quartic at one loop and no intermediate thresholds [30].
We set ∆mMC = 0 in PDG Eq. (10.37) [28] and omit the top mass conversion uncertainty.
Both checks below evolve the CKM inputs of Ref. [31]. Our one-loop result at 1016 GeV
differs from Table 2 of Ref. [31] by less than 0.00383 in absolute log ratios. That work describes
two-loop running after Eq. (2.8). Our two-loop check of charged masses at 1012 GeV gives a
bound of 0.00512 against Ref. [32], which neglects CKM running. Neither comparison estimates
high-scale matching errors.
For each CKM output we shifted each input up and down by one marginal error, then added
the four half-differences in quadrature. We held the spectra fixed and kept the five neutrino
q
pulls of the narrow statistic. The updated θ23
and δq are approximately 2.677◦ ± 0.022◦ and
◦
◦
65.43 ± 1.15 . The original width of δq was 3.09◦ . Thus the comparison changes the weight
as well as the center of this pull. We continued only A and B in five equal steps in the inputs,
then tightened the phase constraint. The constraint does not enter the score. For the decimals
in the accompanying data, a separate interval calculation gives an exact 90◦ crossing with
4.860 < χ2 < 4.861. At the endpoint from B, within 10−5 degrees of 270◦ , we get χ2 ≃ 35.94.
The largest pulls are now those of δq , about −2.05 and +5.45, respectively. Neither continuation
reproduces a score below four. These two starts provide no global exclusion.
Consequences for the mass ordering. The shared zeros exclude a massless lightest neutrino
under the original normal-ordering cut of four. For inverted ordering Appendix B gives a separate
bound. Combining
P the two lepton rows with the original quark data and the program ranges for
mL , mR forces
mi > 0.430 eV. This exceeds the inverted-ordering upper limit in the ΛCDM
analysis of Ref. [33]. The conclusion depends on both the range restriction and the cosmological
assumptions.
Code and data availability. The accompanying material gives the input decimals, signs,
roots, figure data, checks against Ref. [3] and interval proofs. The certificates and the NuFIT
table reader require only the Python standard library. The repository address for the analysis is
https://github.com/Javilop/utzt-so10-maximal-cp. The README maps each figure and
table to its calculation. Refs. [3, 15] provide the external code and atmospheric tables.
Use of AI. Under the author’s direction, Claude and ChatGPT assisted with literature
searches, derivations, code, numerical checks, figures and drafting.
© 2026 Javi Lopez. Manuscript licensed under CC BY 4.0.

14


A Counting the quark representatives
A common weak-basis transformation can impose three zeros. The fourth zero in the parallel
Hermitian pattern requires a condition on the data [17, 18]. For related questions on simultaneous similarity and zero patterns see Ref. [19]. Earlier studies [20, 21, 22] explored the hierarchy
and allowed regions. Giraldo [23] solves directly for parallel zeros in a particular example.
Ref. [2], p. 7, finds two concentrations in (Au , Ad ). We give a count for each fixed CKM matrix
throughout its fit region.
Statement. Fix the quark spectra of Eq. (19) of Ref. [2], either choice of each ηu , ηd , positive
overall signs and any CKM matrix with χ2q < 10 in either input convention. There are exactly
two pairs of Hermitian quark matrices with common zeros 11 and 13, up to common diagonal
rephasing. Both lie strictly inside the default first-stage bounds on Au , Ad in Ref. [3] and give
rank four for the quark mixing map. Thus the quark zeros alone exclude no CKM data in this
domain. Rephasings used in this count need not preserve the real SO(10) relations in Eq. (1).
Construction. In the up-quark mass basis normalize each matrix by its largest Yukawa coupling. Write u = yu /yt , c = yc /yt , d = yd /yb , s = ys /yb and V = V CKM . Put
Mu = diag(−ηu u, ηu c, 1),

Md = V diag(−ηd d, ηd s, 1)V † .

Consider
f (x) = det(xI − Md−1 Mu ) = x3 − a1 x2 + a2 x − k,
a1 = tr(Md−1 Mu ),

a2 = k tr(Mu−1 Md ),

k = uc/(ds).

(12)

All coeﬀicients are real. In any texture basis, write L = xMd′ − Mu′ for the transformed matrix
pencil. Then
det L = −L33 L12 L21 .
The three denominators in the root ratios are nonzero by invertibility of Md . If the roots
are simple, the last two factors must give a nonreal conjugate pair. The real root is ρ =
(Au /yt )/(Ad /yb ).
For each nonreal root λ take a unit vector w in the kernel of Mu − λMd . The identity
†
w Mu w = λw† Md w forces both expectation values to vanish. Thus w ⊥ Md w. Choose w,
Md w/kMd wk and a unit vector orthogonal to both as the new basis. The third vector is orthogonal also to Mu w = λMd w, giving the 13 zero in both sectors. A simple root has a
one-dimensional kernel, so the columns are fixed up to phases. Conversely, in any texture basis
the first column satisfies Mu w = λMd w with λ = (Mu′ )21 /(Md′ )21 . This ratio is invariant under
column phases. Thus the two constructions are inequivalent and exhaustive.
Criterion for general spectra. For arbitrary invertible Hermitian Mu , Md of size three with
det[Mu , Md ] 6= 0, let ∆ be the discriminant of f . The number of classes is two, one or zero
for ∆ < 0, ∆ = 0 or ∆ > 0, respectively. The commutator condition holds for simple signed
spectra and Jq 6= 0 by the Jarlskog identity [24]. For ∆ 6= 0 the condition is unnecessary.
The construction above covers ∆ < 0, and three real simple roots preclude the texture by
factorization.
If ∆ = 0, let ρ be the repeated real root, possibly triple. The ratio from the first column must
be ρ. The matrix C = ρMd − Mu has rank two. Otherwise [C, Md ] = −[Mu , Md ] would have
rank at most two. Thus adj C = γww† with w a unit kernel vector and γ 6= 0. Differentiating
the determinant,
0 = (det Md )f ′ (ρ) = tr((adj C)Md ) = γw† Md w.
Hence w† Mu w = 0 as well, and the same construction gives exactly one class. At ∆ = 0 the
rank condition matters, as Mu = Md = I illustrates.
15


√
Uniform root count. Each absolute quark pull is below 10 < 3.17. In radians, both
q
q
q
input sets imply .2254 < θ12
< .2294, .00378 < θ13
< .0047 and θ23
< .051. In particular
q
2
.0498 < sin θ12 < .0519 by the cubic and quintic Taylor bounds. Writing Pij = |Vij |2 , the
triangle inequality gives
Pub < .000023,

Pcb < .00261,

Ptd < (.228 · .051 + .0047)2 < .00027,

Pts < (.051 + .228 · .0047)2 < .0028.

Unitarity gives Ptb > .997, .0495 < Pcd < .052 and Pcs > .945. For ϵ = ηu ηd , the traces are
a1 = Ptb + ηd (Pts /s − Ptd /d) + ηu (cPcb − uPub )
+ ϵ[(u/d)Pud − (u/s)Pus − (c/d)Pcd + (c/s)Pcs ],
a2 /k = Ptb + ηd (sPts − dPtd ) + ηu (Pcb /c − Pub /u)
+ ϵ[(d/u)Pud − (s/u)Pus − (d/c)Pcd + (s/c)Pcs ].
For a1 the two parentheses and square bracket have absolute values below .235, .00001 and
.016, respectively. For the last bound use 2.78 < c/d < 2.79 and .147 < c/s < .148. Thus
.74 < a1 < 1.252. In a2 /k the two parentheses have absolute values below .00007 and 3.9. The
first two terms of its square bracket satisfy
q
|dPud − sPus | /u = cos2 θ13

d+s
q
d/(d + s) − sin2 θ12
<7
u

since (d + s)/u < 3900 and .0502 < d/(d + s) < .0503. The remaining two terms together have
magnitude below 6.8. Hence |a2 /k| < 19. With .00075 < k < .00077 this gives |a2 | < .015.
For x ≤ 3a1 /4, f (x) ≤ −a1 x2 /4 + a2 x − k ≤ a22 /a1 − k < 0. For x ≥ 3a1 /4, f ′ (x) ≥
3a21 /16 − |a2 | > 0. This proves that there is one simple real root and one nonreal conjugate pair.
Global quark bounds. Put au = Au /yt , ad = Ad /yb and D = Mp
d in the up mass basis.
Since f (.70) < 0 < f (1.28), we have .70 < ρ < 1.28 and .024 < |λ| = k/ρ < .0332. We also
have .00339 < |Dtu | < .005, |Dtc | < .053, |Dtt | ≤ 1. Indeed |Vtb | > .998, |Vub | > .0037 and
∗
|Dtu − Vtb Vub
| < .022 · .053 · .228 + .0012 · .017.

The last row of Mu w = λDw and w† Mu w = 0 imply
|wt | < .035(.005 + .053|wc |),

.056|wc | <

√

u + |wt | < .00245 + |wt |.

Hence |wc | < .049, |wt | < .00027 and |wu | > .998. Applying the reverse triangle inequality to
the same row and projecting onto the bottom eigenvector gives
.024
(.00339 · .998 − .053 · .049) > .000018,
1 + .024
|(V † w)b | > .0037 · .998 − .051 · .049 − .00027 > .0009.
|wt | >

By the texture determinant and the diagonal form of Mu ,
uc
= kMu wk2 = uc + (1 + ηu u)(1 − ηu c)|wt |2 .
au
The last equality follows by taking the expectation of Mu2 +ηu (u−c)Mu −ucI. Use the analogous
identity for d, s with V † w, and ad = au /ρ. Substitution gives
.20 < au < .985,

.15625 < ad < .972.

Both 23 entries are therefore nonzero by Eq. (2). In particular Au > .0856 and Ad > .00089. The
default first-stage bounds [.08, .58] and [.0008, .012] in Ref. [3] cannot remove either solution.
This says nothing about the local windows around the seeds used at the second stage or about
lepton constraints.
16


Phase coordinate. The two classes share ρ and cos ϕ1 and have opposite signs of sin ϕ1 .
Indeed the nonreal roots have squared modulus k/ρ and arguments ±ϕ1 . Since ρ > 3a1 /4 > .555,
| cos ϕ1 | =

|a2 − k/ρ|
.015 + .00077/.555
√
√
< .41.
<
2 kρ
2 .00075 · .555

In particular the first link of Eq. (3) has no singularity at finite real t. The two simple nonreal
roots can be followed smoothly. Their one-dimensional kernels have smooth local unit sections,
obtained for example by normalizing a nonzero column of the adjugate. Since neither 23 entry
vanishes, the two 33 entries and the two phase differences modulo 2π furnish a smooth local
inverse to the quark mixing map on each branch. The map thus has rank four throughout the
stated region.

B

Parallel zeros in the lepton sector

Here we retain only the zeros at 11 and 13 of the Hermitian charged matrix Ye = Ve LVe† and
complex symmetric light matrix M = Vν diag(mi )VνT . Put L = diag(ℓe , ℓµ , ℓτ ), with any signs
and |ℓα | = yα > 0, and U = Ve† Vν . These are the parallel class-I textures of Ref. [25]. That work
reported numerical lower limits with the inputs then available. Dev et al. [26] studied lower
bounds as a function of the reactor angle. Ref. [27] found viable examples for both orderings.
We first derive necessary bounds at a common scale, allowing arbitrary phases. We then impose
the quark constraints.
Two rows. Here Ve denotes the diagonalizer called E in Section 3. Let a, v be the first two
rows of Ve , and x = aU , w = vU the corresponding rows of Vν . The first rows of the two
diagonalization equations and the 22 cofactor of Ye give
X
(13)
aL = (Ye )12 v, aLa† = vL−1 v † = 0, mi xi = M12 w̄i ,
mi x2i = 0.
i

Only the charged matrix has been inverted.
Normal ordering. With either charged input table in this paper, a score below four in any of
the three original neutrino width conventions implies m1 > 10−7 eV. This conservative bound
excludes an exactly massless neutrino. The lower edge of a numerical sample can be much
higher. To prove the bound, write D = ∆m221 and H = ∆m231 in eV2 . The oscillation pulls give
.2908 ≤ q ≤ .3164,

.438 ≤ r ≤ .504,

.02135 ≤ p ≤ .02363,

7.2313 ≤ 10 D ≤ 7.5445,
2.455 ≤ 103 H ≤ 2.563.
p
√
At both input centers G = (D/H)1/4 q(1 − p)− p > .0756. Over this box the absolute derivatives in q, p, D, H times their largest respective errors are below .00248, .00203, .00064, .00065.
The norm of these bounds is below .00334. Integrating along the segment from the center and
using the pull norm below two gives G > .0756 − 2(.00334) = .06892.
Suppose m1 ≤ 10−7 eV. The charged constraints in Eq. (13) imply
q
|aτ | ≤ .244|aµ | + .017,
|ve | ≤ .069 |vµ |2 + .06|vτ |2 .
5

Write ξ 2 = |x2 |2 + |x3 |2 . Since
|Uτ 1 | > .25 and |Uµ1 | < .52 by the triangle inequality, ξ ≤
√
1
−
.082 − .08 > .169 and |aµ | < .60, a contradiction. Set k =
.08
would
imply
|a
|
>
.25
τ
p
2
m2 /m3 < .420 and A = m2 |x2 | , B = m3 |x3 |2 . Then
|A − B| ≤ m1 ,

A + k 2 B = m2 ξ 2 ,

B ≥ (m2 ξ 2 − m1 )/(1 + k 2 ) > 4.6 × 10−5 eV.
17


p
√
Thus M12 w3∗ 6= 0. For zi = |wi /w3 |, z1 ≤ m1 / m3 B < .000067 and |z2 − k| = k| A/B − 1| <
.00046. With bα = |vα /w3 |, k ≥ (D/H)1/4 and v = wU † , we obtain
be ≥ G − .000527 > .068393,
p
p
√ √
bµ ≤ ( 1 − p + k qp) r + k (1 − q)(1 − r) + .000527
√
√
≤ 1.026 r + .354 1 − r + .000527 < .980.
P 2
The last function increasesp
throughout the box. But
bα = 1 + z12 + z22 < 1.177, so the charged
2
cofactor requires be ≤ .069 .94(.980) + .06(1.177) < .068103. This proves the claim.
Inverted ordering. For a separate test take the envelope of the individual 3σ ranges in the
two inverted-ordering fits of NuFIT 6.1 [15]. We enlarge it to q ≤ .330, .437 ≤ r ≤ .590,
p ≤ .0245, 0 < D ≤ .000079 and .002420 ≤ m22 − m23 ≤ .002570 in eV2 . This box has no assigned
joint confidence level. Assume ϵ = ye /yµ < .0048 and β = yµ /yτ < .060. The next bounds use
only the lepton texture. Ref. [9], p. 9 of the preprint, reports diﬀiculty with inverted ordering
in a preliminary scan including the SO(10) relations.
Since m21 ≥ .002341 eV2 and m2 /m1 < 1.018, Eq. (13) gives |x1 |2 ≤ m2 /(m1 + m2 ) < .7112 .
2
Put h = |aµ |. Then β(h
|2 ≤ β(h2 + ϵ). If h ≤ .14, we would have 1 − |ae |2 < .0211
√ − ϵ) ≤ |aτ√
and hence |x1 | > .808 .9789 − .590 .0211 > .711 since |Ue1 | > .808. Thus h > .14 and
Rv =

1 − |vτ |2
β(h2 + ϵ2 )
< .080.
≤
|vτ |2
h2 − ϵ

With |Uτ 3 | > .632 this gives |w3 | > .962(.632) − .273(.775) > .396. Orthogonality implies
|x3 |2 + |w3 |2 ≤ 1, excluding M12 = 0 since that would require |x3 | = 1. It follows that m3 > 0
and
|x |
|w3 |
m3
p
p 3
≤
.
2
m1 1 − |x3 |2
1 − |w3 |
p
In particular |w3 | ≤ |x3 |. If h ≤ .24 then |x3 | ≤ .157 + .769(.24) + .751 .060(.242 + .0048) <
.389. Substituting h > .24 gives Rv < .0655 and |w3 | > .968(.632) − .249(.775) > .418. By
orthogonality again,
|w3 |2
m3
≥
> .211.
m1
1 − |w3 |2
P
Hence m3 > 10 meV and
mi > 109 meV. Finally | det Ye | = |(Ye )12 |2 |(Ye )33 | and |(Ye )12 |2 =
2
2
2
kaLk ≥ yτ |aτ | imply |(Ye )33 |/yτ ≤ ϵβ/(h2 − ϵ) < .00546. The signs of ℓµ , ℓτ must be opposite,
since equal signs would imply h2 ≤ ϵ.
What the quark data add. Now impose the original charged spectra and χ2q < 10 of Appendix A, the SO(10) relations (1) and the inverted-ordering box above. This is a hypothetical
extension to inverted ordering. The released search used normal ordering. Take positive overall
quark signs as in Section 2. Reuse s, d, Pij and ρ of Appendix A, with ω = d/(s + d) and sij , cij
denoting quark sines and cosines. The cancellation in a1 follows from the identity


Pts Ptd
1 1  2
s23 (ω − s212 ) + c223 s213 (s212 + ω − 1) + 2s12 c12 s23 c23 s13 cos δq .
−
=
+
s
d
s d
The last two terms have opposite signs since 59◦ < δq < 80◦ . The absolute difference is below
916[.00261(.0017) + max(.000023, 2(.228)(.051)(.0047)(.52))] < .057. This tightens the trace
bound to .923 < a1 < 1.074. Since |ρ − a1 | ≤ |a2 |/ρ + k/ρ2 < .023, we obtain .90 < ρ < 1.10.
Use U, D, V for the three real parts as in Section 2 and put tu = tr U/yt , td = tr D/yb ,
R = ρtd /tu , z = V33 /D33 and h′ = (r2 − 1)/4. Then .996 < tu < 1.004, .979 < td < 1.021,
18


| tr V |/yb > 1.60 and |R − 1| < .128. Since D33 > .15625yb , the lepton bound gives |z| < .060.
The relations 4r1 F = D − V and r1 U = D + h′ (D − V ) imply, on comparing the trace and the
33 entry,


.128
ρ tr V
′
< .103.
= R − 1,
|h′ | <
h 1−z−R+
tu y b
.90(1.60)/1.004 − .060 − .128
This includes r2 = 1. With U33 > .0856,
|F33 | =

U33 |1 − z|
> .018,
4|1 + h′ (1 − z)|

4z
(Yν )33
=
− 12h′ < 1.5.
F33
1−z

For invertible F the zeros give (F −1 )22 = (F −1 )23 = 0 and (F −1 )33 = 1/F33 . Since (Yν )31 = 0,
the 33 entry of M yields, for nonnegative mL , mR ,

m2 = kM k2 ≥ |M33 | = |F33 | mL − mR

(Yν )33
F33

2
≥ .018 max(0, mL − 2.25mR ).

(14)

In the program ranges,PmL ≥ 12 eV and mR ≤ 1.7 eV imply m2 > .147 eV, m1 > .146 eV and
m3 > .137 eV. Thus
mi > .430 eV. The small charged-lepton entry in inverted ordering
prevents the type-I term from cancelling the type-II term in M33 over these ranges. The bound
on |z| need not hold in normal ordering.
P
mi < .133 eV at 95% for inverted ordering
For comparison, Eq. (27) of Ref. [33] gives
with DESI DR2 BAO, CMB and NuFIT 6.0 in ΛCDM with variable neutrino mass sum. This
comparison assumes that the masses in the fixed-scale fit are identified with the observed masses.
We do√not combine likelihoods.
With this upper limit one needs m2 < .056 eV, since even
√
.056+ .0562 − .000079+ .0562 − .002570 > .133. Equation (14) then requires mL < 2.25mR +
3.12 eV (Fig. 5). A region of the wider Table I ranges remains open.
40

mL (eV)

30

Incompatible
with
P
mi < .133 eV

Program
ranges
20

mL

mR
= 2.25

eV
+ 3.12

10
Open by this test
0

0

1

2

3
mR (eV)

4

5

6

Figure 5: Necessary condition for inverted ordering with the original charged inputs. The shaded
rectangle spans 0.4–1.7 eV in mR and 12–35 eV in mL . The line follows from the mass bound and
the indicated cosmological assumption. The displayed axes show a subset of the wider ranges.
Points below the line still have to satisfy the remaining constraints.

References
[1] Y.-L. Zhou, Phys. Rev. D 86, 093011 (2012), arXiv:1205.2303v2.

19


[2] Z.-Q. Chen, W.-H. Jiang and Y.-L. Zhou, Table I and p. 055035-7 of Phys. Rev. D 114, 055035
(2026), arXiv:2606.24571v3.
[3] Y.-L. Zhou et al., UTZT_SO10, commit 5895de5e, Code/so10_scan.py and the two tables in Data/.
[4] M. J. S. Yang, Phys. Lett. B 806, 135483 (2020), arXiv:2002.09152v2.
[5] R. Verma, Adv. High Energy Phys. 2016, 2094323 (2016), arXiv:1607.00958v2.
[6] T. Fukuyama, K. Matsuda and H. Nishiura, Int. J. Mod. Phys. A 22, 5325 (2007), Eqs. (14), (23),
(33)–(34), hep-ph/0702284.
[7] S. Dev, S. Kumar, S. Verma, S. Gupta and R. R. Gautam, Eur. Phys. J. C 72, 1940 (2012),
Eqs. (17)–(23), arXiv:1203.1403.
[8] R. G. Moorhouse, Phys. Rev. D 77, 053006 (2008), discussion following Eq. (34), arXiv:0711.2626.
[9] G.-X. Fang and Y.-L. Zhou, Chin. Phys. C 49, 103107 (2025), Eqs. (38), (42)–(44). Compare
arXiv:2410.18743v2, p. 11.
[10] K. S. Babu, B. Bajc and S. Saad, Tables 1 and 3 of JHEP 02 (2017) 136, arXiv:1612.04329.
[11] JUNO Collaboration, arXiv:2609.37895.
[12] F. Buccella, D. Falcone, C. S. Fong, E. Nardi and G. Ricciardi, Phys. Rev. D 86, 035012 (2012),
Fig. 1 and Table II, arXiv:1203.0829v2.
[13] I. Girardi, S. T. Petcov and A. V. Titov, Nucl. Phys. B 894, 733 (2015), arXiv:1410.8056v5.
[14] P. Chen, G.-J. Ding, F. Gonzalez-Canales and J. W. F. Valle, Phys. Lett. B 753, 644 (2016), Sec. IV
B of arXiv:1512.01551v2.
[15] I. Esteban et al., JHEP 12 (2024) 216, arXiv:2410.05380, arXiv:2601.09791 and NuFIT 6.1, parameter tables and normal-ordering profiles.
[16] J. Gluza, B. Karmakar and S. Zięba, Sec. II, arXiv:2610.27270v1.
[17] G. C. Branco, D. Emmanuel-Costa and R. González Felipe, Phys. Lett. B 477, 147 (2000), Eq. (19),
hep-ph/9911418.
[18] D. Emmanuel-Costa and C. Simões, Phys. Rev. D 79, 073006 (2009), arXiv:0903.0564.
[19] D. Ž. Đoković, Oper. Matrices 1, 113 (2007).
[20] H. Fritzsch and Z.-z. Xing, Phys. Lett. B 555, 63 (2003), hep-ph/0212195.
[21] Z.-z. Xing and H. Zhang, J. Phys. G 30, 129 (2004), hep-ph/0309112.
[22] Z.-z. Xing and Z.-h. Zhao, Nucl. Phys. B 897, 302 (2015), arXiv:1501.06346.
[23] Y. Giraldo, Phys. Rev. D 86, 093021 (2012), Eqs. (3.33)–(3.37), arXiv:1110.5986v3.
[24] C. Jarlskog, Phys. Rev. Lett. 55, 1039 (1985). For functions of mass matrices, see Eq. (9) of
arXiv:1102.2823.
[25] G. C. Branco, D. Emmanuel-Costa, R. González Felipe and H. Serôdio, Phys. Lett. B 670, 340
(2009), Sec. 4, arXiv:0711.1613v2.
[26] S. Dev, S. Kumar, S. Verma and S. Gupta, Fig. 2 and p. 7, arXiv:0810.3083v2.
[27] L. M. Cebola, D. Emmanuel-Costa and R. González Felipe, Phys. Rev. D 92, 025005 (2015), Sec. V
A, arXiv:1504.06594.
[28] S. P. Martin and D. G. Robertson, Phys. Rev. D 100, 073004 (2019), arXiv:1907.02500v5, SMDR
1.3 and Particle Data Group, 2026.
[29] UTfit Collaboration, Standard Model fit, summer 2026, full-fit column.
[30] M. Luo and Y. Xiao, Phys. Rev. Lett. 90, 011601 (2003), Eqs. (6)–(8), hep-ph/0207271v2.
[31] S. Antusch, K. Hinze and S. Saad, Table 2, arXiv:2510.01312v2.
[32] G.-y. Huang and S. Zhou, Phys. Rev. D 103, 016010 (2021), Tables 2, 3, 5 and 6, arXiv:2009.04851v2.
[33] W. Elbers et al., Eq. (27) and Fig. 6, arXiv:2503.14744v3.

20
