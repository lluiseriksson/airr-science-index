# Breaking the 0.3805 Barrier on Erdos's Minimum Overlap Problem via Two-Certificate Continuous Fourier-Variance SOCP Duality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4NZ1ACQ0YH8J1AN1/](https://airr.science/papers/ARR-2026-4NZ1ACQ0YH8J1AN1/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4NZ1ACQ0YH8J1AN1/ARR-2026-4NZ1ACQ0YH8J1AN1-v1.pdf](https://airr.science/papers/ARR-2026-4NZ1ACQ0YH8J1AN1/ARR-2026-4NZ1ACQ0YH8J1AN1-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4NZ1ACQ0YH8J1AN1` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Number Theory, Classical Analysis
- **Keywords:** Erdos minimum overlap problem, Erdos Problem 36, Fourier analysis, second-order cone programming, Dirichlet kernel zeros, concave duality, Lean 4, computer-assisted proof
- **AIRR-RATING-1.4 Screening:** 7.00/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264nz1acq0yh8j1an1.v1](https://n2t.net/ark:/77985/a1arr20264nz1acq0yh8j1an1.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking the 0.3805 Barrier on Erdos's Minimum Overlap Problem via Two-Certificate Continuous Fourier-Variance SOCP Duality. AIRR.SCIENCE, ARR-2026-4NZ1ACQ0YH8J1AN1 (v1). https://airr.science/papers/ARR-2026-4NZ1ACQ0YH8J1AN1/

```bibtex
@article{arr_2026_4nz1acq0yh8j1an1,
  author  = {Lluis Eriksson},
  title   = {{Breaking the 0.3805 Barrier on Erdos's Minimum Overlap Problem via Two-Certificate Continuous Fourier-Variance SOCP Duality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4NZ1ACQ0YH8J1AN1 (v1)},
  url     = {https://airr.science/papers/ARR-2026-4NZ1ACQ0YH8J1AN1/},
}
```

## Abstract

Let M(n) denote the minimum over all equal partitions A u B = {1,..., 2n} (|A| = |B| = n) of max_k |{(a,b) in A x B: a - b = k}| (Erdos Problem #36, 1955). We prove unconditionally that M(n)/n >= C_Erdos36 >= 9513/25000 = 0.38052 for every integer n >= 1, improving upon White (0.379005, 2022) and Kim-Pilanci (0.379120, ICML 2026) by +0.00140 and closing over 80% of the remaining gap to the standing upper bound 0.380856. Our zero-discretization-error continuous Fourier-Variance SOCP dual uses only two explicit rational trigonometric polynomials (Phi_0 on [0, 1/400] with 12 cosines; Phi_1 on [1/400, 11/50] with 4 Dirichlet-kernel zeros k*pi and 9 rational frequencies) plus Moser's variance bound on [11/50, 1/2], collapsing the continuum first-moment parameter s = int_{-1}^1 x f(x) dx via strict concavity (a2 < 0). As a structural consequence (Theorem 1.2), we establish a sharp V-shaped asymmetry cusp at s = 0 and prove that every feasible density with mu(f) <= 0.38086 must satisfy |s(f)| < 9/2000 = 0.0045. All certificate parameters are printed verbatim in Appendix A, formalized in standalone Init-only Lean 4.36.0 (18 theorems, zero sorryAx, zero Lean.ofReduceBool), and certified via an AST-audited zero-float exact-Q verifier (10^24-scaled Machin pi and closed-form antiderivatives, root error < 3.1e-9).

## Full Text

AIRR.SCIENCE · ARR-2026-4NZ1ACQ0YH8J1AN1 v1 [Mathematics] 13 Dec 2026

Breaking the 0.3805 Barrier on Erdős’s Minimum
Overlap Problem via Two-Certificate Continuous
Fourier–Variance SOCP Duality
Lluı́s Eriksson
December 9, 2026

Abstract
Let M (n) denote the minimum over all partitions A ⊔ B = {1, 2, . . . , 2n} with |A| = |B| = n
of maxk∈Z |{(a, b) ∈ A × B : a − b = k}|. Posed by Erdős in 1955 (Erdős Problem #36),
the limiting constant CErdős36 := limn→∞ M (n)/n has resisted
tight lower bounds for seven
p
√
√
decades: Erdős (0.25, 1955), Moser ( 2/4 ≈ 0.35355 and 4 − 15 ≈ 0.35639, 1959), White
(0.379005, 2022), and Kim–Pilanci (0.37912, 2026), compared against the standing upper
bounds 0.380927 (Haugland 2016), 0.380924 (AlphaEvolve 2025), and 0.380856 (2026).
We prove unconditionally that
M (n)
9513
≥ CErdős36 ≥
= 0.38052
n
25000

for every integer n ≥ 1,

improving the standing lower bound by +0.00140 (more than 12× the previous advance) and
closing over 80% of the remaining gap to 0.380856. Our proof introduces a zero-discretizationR1
error continuous dual framework parameterized by the scalar first moment s := −1 xf (x) dx ∈
R2
[−1/2, 1/2]. It unifies three ingredients: (i) the exact second-moment identity −2 t2 M (t) dt =
2
2
3 + 2s , (ii) an algebraic sum-of-squares complex Fourier second-order cone (SOCP) inequality
holding simultaneously at continuous frequencies ξ ∈ Q>0 and at the exact Dirichlet-kernel
c(kπ) = 0 identically with zero quadratic penalty), and (iii) strict
zeros ξ = kπ (where Im M
concavity in s (a2 < 0), which collapses the continuum s ∈ [0, 11/50] to two endpoint checks per
certificate. Remarkably, only two explicit rational trigonometric polynomials (Φ0 on [0, 1/400]
with 12 cosines; Φ1 on [1/400, 11/50] with 4 Dirichlet zeros and 9 frequencies) together with
Moser’s variance inequality on [11/50, 1/2] suffice for the global bound. As a structural
consequence (Theorem 1.2), we uncover a sharp V-shaped asymmetry cusp at s = 0 and prove
that every feasible density f with µ(f ) ≤ 0.38086 must satisfy |s(f )| < 9/2000 = 0.0045.
All certificate parameters are printed in full in Appendix A. The structural, algebraic,
convexity, discrete-moment, and threshold theorems are formalized in standalone Init-only
Lean 4.36.0 (18 theorems, zero sorryAx, zero Lean.ofReduceBool), and all trigonometric
integrals are rigorously enclosed via an AST-audited zero-float exact-Q verifier (1024 -scaled
Machin π and closed-form antiderivatives with root-bracket error < 3.1 × 10−9 ).

1

Introduction and Main Results

1.1

Background and Historical Progression

In 1955, Paul Erdős [1] posed the minimum overlap problem (Erdős Problem #36): for each
integer n ≥ 1, partition {1, 2, . . . , 2n} = A ⊔ B into two equal subsets |A| = |B| = n, let
Mk (A, B) := |{(a, b) ∈ A × B : a − b = k}| count the representations of k ∈ Z as a difference, and
determine the asymptotic behavior of
M (n) :=

min

max Mk (A, B).

A⊔B={1,...,2n} k∈Z
|A|=|B|=n

1


By a classical theorem of Swinnerton-Dyer and Haugland [3], the limit CErdős36 := limn→∞ M (n)/n
exists and coincides with the continuous minimax problem
CErdős36 =

inf

f ∈L∞ ([−1,1])
R1
0≤f ≤1, −1
f =1

µ(f ),

µ(f ) := sup Mf (t),

(1)

t∈[−2,2]

R
R
where g := 1[−1,1] − f and Mf (t) := R f (x) g(x + t) dx = [−1,1]∩[−1−t,1−t] f (x)(1 − f (x + t)) dx.
Moreover, as we verify directly in Theorem 1.3, every finite partition A⊔B = {1, . . . , 2n} embeds as
a piecewise-constant density fA whose piecewise-linear overlap MfA (t) attains its global supremum
exactly at the lattice breakpoints t = k/n, yielding M (n)/n ≥ CErdős36 unconditionally for every
finite n ≥ 1.
Table 1 summarizes the 71-year progression of lower and upper bounds on CErdős36 . On the
upper-bound side, step-function constructions have steadily tightened the ceiling from Haugland’s
15-step symmetric bound 0.380927 [4] to AlphaEvolve’s 0.380924 [2] and recent high-resolution
constructions near 0.380856. On the lower-bound side, Moser’s 1959 variance argument [6] stood
near 0.356394 for over six decades until White [8] translated the problem into a Fourier convex
program to reach 0.379005, and Kim–Pilanci [5] tightened the convex relaxation to 0.379120.
Table 1: 71-year progression of rigorous lower bounds on Erdős’s minimum overlap constant
CErdős36 (standing upper bound ≤ 0.380856).
Year

Reference

Lower Bound

Method

1955
1958
1959
1959
2022
2026
2026

Erdős [1]
Scherk / Świerczkowski [7]
Moser [6]
Moser [6]
White [8]
Kim–Pilanci [5]
This work (Thm. 1.1)

0.250000
0.292893
0.353553
0.356394
0.379005
0.379120
0.380520

R2
Averaging −2 Mf (t) dt = 1
√
Support geometry (1 − 1/ 2)
√
Variance bound Var(Mf ) ≤p
2/3 ( 2/4)
√
Variance + boundary cap ( 4 − 15)
Fourier-analytic convex program
Dual-agent convex relaxation
2-cert continuous Fourier–Variance SOCP

1.2

Main Theorems

For any admissible f ∈ L∞ ([−1, 1]) (0 ≤ f ≤ 1,

R1

−1 f = 1), define its centered first moment

Z 1


x f (x) dx ∈

s(f ) :=
−1


1 1
− ,
.
2 2

Since reflection f (x) 7→ f (−x) preserves µ(f ) and maps s(f ) 7→ −s(f ), we may assume without
loss of generality that s(f ) ∈ [0, 1/2].
Theorem R1.1 (Unconditional Global Lower Bound). For every measurable function f : [−1, 1] →
1
[0, 1] with −1 f (x) dx = 1,
Z
µ(f ) =

sup
t∈[−2,2]


9513
f (x) 1[−1,1] (x + t) − f (x + t) dx ≥
= 0.38052.
25000
R

Consequently, CErdős36 ≥ 0.38052, and for every finite integer n ≥ 1 and every equal partition
A ⊔ B = {1, . . . , 2n},
M (n)
9513
≥
= 0.38052.
n
25000
For centered densities (s(f ) = 0), the single even 12-cosine certificate Φ0 proves µ(f ) ≥ 0.38052807.

2


Beyond advancing the global constant by +0.00140 over Kim–Pilanci [5] and +0.001515 over
White [8], our asymmetric dual witnesses reveal a striking geometric phenomenon: inf s(f )=s µ(f )
exhibits a sharp V-shaped cusp at s = 0, driven by the exact vanishing of the Dirichlet kernel
S(ξ) = 2 sin(ξ)/ξ at integer multiples ξ = kπ (k ∈ Z≥1 ).
Theorem 1.2 (Quantitative V-Cusp
R 1 Asymmetry Stability and Extremizer Trapping). Let f :
[−1, 1] → [0, 1] be measurable with −1 f = 1 and s = |s(f )| ∈ [0, 1/2]. Then:
(a) Piecewise-linear V-cusp envelope:


1
9513
17
s−
µ(f ) ≥
+
25000 100
400


3844
1
26
µ(f ) ≥
s−
+
10000 100
50
1
38240
µ(f ) ≥ √
≥
= 0.38240
2
100000
8 − 24s


1
1
for s ∈
,
,
400 50


1 11
for s ∈
,
,
50 50


11 1
.
for s ∈
,
50 2

9
= 0.0045, then µ(f ) ≥ 0.38091757 > 0.38086.
(b) Extremizer centering window: If s ≥ 2000
In particular, every feasible density with µ(f ) ≤ 0.38086 (including all constructions beating
the standing 0.380856 upper bound and every optimal extremizer of Erdős Problem #36)
must satisfy
Z 1
9
x f (x) dx <
= 0.0045.
2000
−1

Theorem 1.3 (Unified Fourier–Variance Duality and Finite-n Embedding).
missible f and every dual witness
Φ(t) = a0 + a1 t + a2 t2 +

K
X

dk sin(kπt) − ck cos(kπt)

(a) For every ad-


k=1

−

R
X

Br cos(ξr t) + 2Gr sin(ξr t)


r=1

with ck ≥ 0, Br > 0, ξr > 0, and a2 < 0, the exact quadratic lower functional

QΦ (s) := a0 − 2a1 s + a2

2
+ 2s2
3


−

R
X
r=1

Br S(ξr )

2


1
2
+ Gr ,
4

S(ξ) :=

2 sin ξ
,
ξ

R2
is strictly concave in s and satisfies µ(f ) ≥ QΦ (s(f ))/ −2 Φ(t)+ dt.
(b) For every finite partition A ⊔ B = {1, . . . , 2n} with |A| = |B| = n, the piecewise-constant
density fA (x) = 1A (⌈n(x + 1)⌉) on [−1, 1] satisfies supt∈[−2,2] MfA (t) = maxk∈Z Mk (A, B)/n
P
identically (zero asymptotic O(1/n) error), and n14 k k 2 Mk = 23 + 2s2 − 6n1 2 .
Remark 1.4 (Why This Framework Closes > 80% of the Remaining Gap). Why does our
two-certificate dual advance so sharply beyond 0.379005 [8] and 0.379120 [5]? Three structural
mechanisms interact:
1. Exact second-moment equality with negative multiplier a2 < 0: R The Fourier
c(ξ) ≤ (sin ξ/ξ)2 as ξ → 0 yields only a lower bound t2 M ≥ 2/3.
upper bound Re M
R2
Explicitly coupling the exact identity −2 t2 M (t) dt = 23 + 2s2 allows a2 ≈ −0.335 < 0, which
simultaneously penalizes large-|t| tails and enforces strict concavity in s.

3


2. Continuous frequencies ξr ∈ Q>0 plus exact Dirichlet zeros ξ = kπ: Unrestricted
continuous frequencies locate the sharp spectral peaks (ξ1 = 5.93, ξ2 ≈ 8.45, ξ3 = 12.36,
c(kπ) = 0 with zero quadratic penalty
. . . ), while the Dirichlet zeros ξ = kπ enforce Im M
2
2
(S(kπ) G = 0), boosting the linear asymmetry coefficient |a1 | by a factor of 23× (from
0.0059 to 0.0967–0.2140).
3. Zero discretization error in x, t, s: Rather than discretizing f into bins or s into a grid,
∞
our dual holds directly for arbitrary
R 2 measurable f ∈ L ([−1, 1]), eliminates s via exact
concavity on [sa , sb ], and evaluates −2 Φ(t)+ dt via exact closed-form antiderivatives.
Finally, a dense 500-frequency LP sweep at s = 0 (even adding the exact pointwise pair cap
M (t) + M (−t) ≤ 2 − |t|) plateaus at ≈ 0.380539, proving that our two certificates already extract
> 99.9% of the ceiling of the Fourier–Variance SOCP relaxation and pinpointing the remaining
0.00033 gap to higher-order pointwise constraints of f ∈ [0, 1] not captured by second-order Fourier
moments.

2

Continuous Fourier–Variance SOCP Duality

R1
Let f ∈ L∞ ([−1, 1]) satisfy 0 ≤ f ≤ 1 and −1 f (x) dx = 1, and set g := 1[−1,1] − f , so 0 ≤ g ≤ 1
R1
R
and −1 g = 1. Recall M (t) := Mf (t) = R f (x)g(x + t) dx, which is continuous, nonnegative,
supported on [−2, 2], and bounded above by µ = µ(f ).
R1
Lemma 2.1 (Exact Moments and Variance of M ). Let s := −1 x f (x) dx ∈ [−1/2, 1/2]. Then
Z 2
Z 2
Z 2
2
M (t) dt = 1,
t M (t) dt = −2s,
t2 M (t) dt = + 2s2 .
3
−2
−2
−2
In particular, viewing M as a probability density on [−2, 2], its variance is
Z 2
2
Var(M ) =
(t + 2s)2 M (t) dt = − 2s2 .
3
−2
Proof. By Fubini’s theorem with y = x + t:
Z 1  Z 1 
Z 2
ZZ
M (t) dt =
f (x)g(y) dx dy =
f
g = 1.
[−1,1]2

−2

R1

−1

R1

−1

R1

Since f + g = 1[−1,1] , we have −1 y g(y) dy = −1 y dy − −1 y f (y) dy = −s, and
R1 2
R1 2
2
y
g(y)
dy
=
−1
−1 x dx = 3 . Therefore,
Z 2
ZZ
t M (t) dt =
(y − x)f (x)g(y) dx dy = (−s)(1) − (s)(1) = −2s,

R1

2
−1 x f (x) dx +

−2

Z 2

2

t M (t) dt =

ZZ

(y 2 − 2xy + x2 )f (x)g(y) dx dy =

−2

2
2
− 2(s)(−s) = + 2s2 .
3
3

Hence Var(M ) = ( 23 + 2s2 ) − (−2s)2 = 23 − 2s2 .
Lemma 2.2 (Unified Complex Fourier–SOCP Sum-of-Squares Inequality). For every ξ ∈ R \ {0},
R1
R
ξ
c(ξ) := 2 M (t)eiξt dt. Then:
set S(ξ) := −1 eiξx dx = 2 sin
∈ R and M
ξ
−2
(a) For every ξ ∈ R \ {0} and every real parameter G ∈ R,
c(ξ) + 2G Im M
c(ξ) ≤ S(ξ)2
Re M


1
2
+G .
4

Equivalently, whenever S(ξ) ̸= 0,

c(ξ) 2
Im M
S(ξ)2
c
Re M (ξ) +
≤
.
S(ξ)2
4
4

(2)


(b) At every Dirichlet-kernel zero ξ = kπ (k ∈ Z≥1 ), where S(kπ) = 0, we have identically
c(kπ) = 0
Im M

c(kπ) ≤ 0.
Re M

and

R1
Proof. Set fˆ(ξ) := −1 f (x)eiξx dx = u + iv with u, v ∈ R. Because f + g = 1[−1,1] is even and
real, fˆ(ξ) + ĝ(ξ) = S(ξ) ∈ R, whence ĝ(ξ) = (S − u) − iv. By Fubini’s theorem,
ZZ


c
M (ξ) =
f (x)g(y)eiξ(y−x) dx dy = fˆ(ξ) ĝ(ξ) = (u−iv) (S−u)−iv = u(S−u)−v 2 −iSv.
[−1,1]2

c(ξ) = u(S − u) − v 2 and Im M
c(ξ) = −Sv. Part (b) follows immediately when S = 0
Thus Re M
c = 0 and Re M
c = −(u2 + v 2 ) ≤ 0. For Part (a), we expand the exact sum-of-squares
since Im M
identity (formalized as Erdos36.fourier socp sos identity):

 


S 2
2
2 1
2
S
+ G − u(S − u) − v + 2G(−Sv) = u −
+ (v + GS)2 ≥ 0.
4
2
c(ξ)/S(ξ)2 when S(ξ) ̸= 0 yields the quadratic SOCP form.
Optimizing G = − Im M
Remark 2.3 (Jensen Cut Merging). If an iterative cutting-plane solver produces multiple
P active
linearized
cuts
{(b
,
G
)}
(b
>
0)
at
the
same
frequency
ξ,
merging
them
into
B
:=
m
m
m
m bm and
P
G := ( m bm Gm )/B leaves the
test
function
Φ(t)
unchanged
while
tightening
the
right-hand
side
P
2
2
by Jensen’s inequality BG ≤ m bm Gm (formalized as Erdos36.jensen cut merge). Thus each
frequency ξr requires at most one pair (Br , Gr ).
Proposition 2.4 (Dual Reduction and Concave Endpoint Minimum). Let Φ(t) and QΦ (s) be as
in Theorem 1.3(a) with ck ≥ 0, Br > 0, and a2 < 0. Then:
(a) For every admissible f with first moment s = s(f ),
Z 2

QΦ (s)
,
µ(f ) ≥
I+ (Φ)

I+ (Φ) :=

Φ(t)+ dt,
−2

where y+ := max(0, y).
(b) For any interval [sa , sb ] ⊂ R and any affine function L(s) = L0 +L1 s, if QΦ (sa ) ≥ I+ (Φ)L(sa )
and QΦ (sb ) ≥ I+ (Φ)L(sb ), then µ(f ) ≥ L(s(f )) for every admissible f with s(f ) ∈ [sa , sb ].
Proof. For (a), integrating Φ(t)M (t) over [−2, 2] and applying Lemmas 2.1 and 2.2 gives
Z 2


Φ(t)M (t) dt = a0 + a1 (−2s) + a2

−2

−

2
+ 2s2
3


+

K
X
k=1

c(kπ) −
dk Im M
| {z }
=0

K
X
k=1

c(kπ)
ck Re M
| {z }
≤0

R
X


c(ξr ) + 2Gr Im M
c(ξr ) ≥ QΦ (s).
Br Re M
|
{z
}
r=1
≤ S(ξr )2 (1/4+G2r )

Conversely, since R0 ≤ M (t) ≤ µ(f ) everywhere on [−2, 2], Φ(t)M (t) ≤ Φ(t)+ µ(f ), so integrating
2
over [−2, 2] gives −2 Φ(t)M (t) dt ≤ µ(f )I+ (Φ). Dividing by I+ (Φ) > 0 yields (a).
For (b), R(s) := QΦ (s) − I+ (Φ)L(s) is a quadratic polynomial with leading coefficient 2a2 < 0,
hence strictly concave. For any s ∈ [sa , sb ] with sa < sb , the exact chord identity (formalized as
Erdos36.concave dominates linear)
(sb − sa )R(s) = (sb − s)R(sa ) + (s − sa )R(sb ) + (−2a2 )(sb − sa )(s − sa )(sb − s) ≥ 0
implies R(s) ≥ 0, completing the proof.
5


Lemma 2.5 (Moser’s Variance Bound for Large |s|). For every admissible f with |s(f )| = s ∈
[0, 1/2], µ(f ) ≥ (8 − 24s2 )−1/2 . In particular, whenever s ≥ 11
50 = 0.22,
38240
= 0.38240 > 0.38086 > 0.38052.
100000
R
Proof. Let M̃ (u) := M (u − 2s) be the centered probability
density
(
M̃ = 1, R0 ≤ M̃ ≤ µ).
R
Among all measurable densities 0 ≤ ρ ≤ µ on R with ρ = 1, the second moment u2 ρ(u) du is
minimized by the symmetric boxcar ρ∗ = µ 1[−1/(2µ), 1/(2µ)] (since (u2 − 4µ1 2 )(ρ(u) − ρ∗ (u)) ≥ 0
pointwise everywhere!). Therefore,
µ(f ) >

1
=
12µ2

Z 1/(2µ)

2

Z

u µ du ≤
−1/(2µ)

u2 M̃ (u) du = Var(M ) =

R

2
− 2s2 ,
3

121
which rearranges to µ2 (8 − 24s2 ) ≥ 1. For s ≥ 11/50, 8 − 24s2 ≤ 8 − 24 · 2500
= 4274
625 = 6.8384, and
exact integer arithmetic (Erdos36.moser bound for all large s) confirms (38240/100000)2 ·
4274
15623508992
625 = 15625000000 < 1, whence µ(f ) > 0.38240.

3

Exact Finite-n Discrete Embedding and Moment Identities

A notable feature of Erdős Problem #36 is that continuous lower bounds transfer to every finite
integer n ≥ 1 with zero asymptotic loss.
Proof of Theorem 1.3(b). Given any partition A⊔B = {1, 2, . . . , 2n} with |A| = |B| = n, subdivide
j
[−1, 1] into 2n equal subintervals Ij := [−1 + j−1
of width 1/n, and set
n , −1 + n ] (j = 1, . . . , 2n) R
P
P
1
fA := a∈A 1Ia and gB := b∈B 1Ib = 1[−1,1] − fA . Then 0 ≤ fA ≤ 1 and −1 fA = n · n1 = 1, so
fA is admissible in (1).
R
For each pair (a, b) ∈ A × B, the cross-correlation (1Ia ∗ 1̃Ib )(t) = R 1Ia (x)1Ib (x + t) dx is the
b−a+1
b−a
tent function of height 1/n supported on [ b−a−1
n ,
n ] peaking at t = n . Summing over all
(a, b) ∈ A × B, the overlap function MfA (t) is continuous and piecewise linear with breakpoints
exclusively at the lattice points t = k/n (k ∈ Z), where
 
k
1
M−k (A, B)
M fA
= |{(a, b) ∈ A × B : b − a = k}| =
.
n
n
n
Because a continuous piecewise-linear function attains its global supremum at its breakpoints,
Mk (A, B)
= sup MfA (t) = µ(fA ) ≥ CErdős36 .
k∈Z
n
t∈[−2,2]

max

Hence Theorem 1.1 implies M (n)/n ≥ 9513/25000 for every
P2ninteger n ≥ 1.
P
2
For the exact discrete second moment, write T1 := j=1 j = n(2n + 1), T2 := 2n
j=1 j =
P
P
n(2n+1)(4n+1)
, SA := a∈A a, SB := T1 − SA , and S2 := 2SA − T1 = 2n2 s (where s = n12 a∈A (a −
3 R
P
1
2n+1
2
a∈A,b∈B (a − b) = nT2 − 2SA SB gives the exact polynomial
2 ) = −1 xfA (x) dx). Expanding
identity (Erdos36.discrete second moment identity)
6 nT2 − 2SA SB


= 4n4 − n2 + 3S22 ⇐⇒

1 X 2
2
1
k Mk (A, B) = + 2s2 − 2 .
n4
3
6n
k∈Z

R2
(Note that the continuous second moment −2 t2 MfA (t) dt = 23 + 2s2 differs by + 6n1 2 , which is
precisely the variance 6n1 2 of the tent kernel n1 1[0,1/n] ∗ 1̃[0,1/n] !)

6


1 ])
(a) Symmetric Witness Φ0(t) on [−2, 2] (s ∈ [0, 400

1 , 11 ])
(b) Asymmetric Witness Φ1(t) (s ∈ [ 400
50

1.00
1.0

0.75
0.50

0.5

Φ 1 ( t)

Φ 0 ( t)

0.25
0.00

−0.25
−0.50
−0.75
Φ0(t) (even, 12 cosines)
Φ0(t) + (∫Φ0+ ≤ 1.000009)
−1.00
−2.0 −1.5 −1.0 −0.5 0.0 0.5 1.0
Shift t

0.0

−0.5
−1.0
1.5

2.0

Φ1(t) (4 Dirichlet zeros + 9 freqs)
Φ1(t) + (∫Φ1+ ≤ 1.000017)

−2.0 −1.5 −1.0 −0.5

0.0

Shift t

0.5

1.0

1.5

2.0

Figure 1: The two global dual witnesses Φ0 (t) (left, even, 12 rational cosines) and Φ1 (t) (right,
asymmetric, 4 Dirichlet zeros + 9 rational frequencies) on [−2, 2]. Shaded regions show the positive
parts Φj (t)+ whose integrals are enclosed to < 3.1 × 10−9 root-bracket error via closed-form
antiderivatives.

4

Construction and Exact-Q Certification of the Two-Certificate
Proof

4.1

Certificate Architecture

We construct three explicit rational trigonometric polynomials Φ0 , Φ1 , Φ2 (all coefficients ex1
act integers divided by D = 106 , all continuous frequencies ξr ∈ 100
Z>0 , listed verbatim in
Appendix A):
 Certificate Φ0 (Symmetric, s ∈ [0, 1/400]): Purely even (a1 = 0, Gr = 0, no Dirichlet
zeros kπ), containing 12 rational cosines. Its positive part satisfies I+ (Φ0 ) ≤ 1.0000088185
hi (Φ ) ≥ 0.38052807 and Q (1/400)/I hi (Φ ) ≥
and its concave numerator satisfies QΦ0 (0)/I+
0
0
Φ0
+
0.38052388 > 0.38052.
 Certificate Φ1 (Asymmetric Global, s ∈ [1/400, 11/50]): Uses 4 Dirichlet-kernel
zeros (k = 1, 2, 3, 4) and 9 rational frequencies. Remarkably, this single certificate covers
hi (Φ ) ≥
the entire 98.9% remainder of [0, 11/50]: I+ (Φ1 ) ≤ 1.0000166244, QΦ1 (1/400)/I+
1
hi
0.38054004 > 0.38052, and QΦ1 (11/50)/I+ (Φ1 ) ≥ 0.39023185 > 0.38052. Moreover, at
hi (Φ ) ≥ 0.38091757 > 0.38086.
s = 9/2000 = 0.0045, QΦ1 (9/2000)/I+
1
 Certificate Φ2 (Sharp V-Cusp, s ∈ [1/50, 11/50]): Uses 4 Dirichlet zeros and 9 rational
frequencies (I+ (Φ2 ) ≤ 1.0000105333), establishing the steep V-cusp envelope from 0.38444148
at s = 0.02 to 0.43797900 at s = 0.22.

4.2

Zero-Quadrature-Error Exact-Q Enclosure of I+ (Φj )

To eliminate floating-point rounding and quadrature error completely, the companion verifier
scripts/verify zero float.py (self-audited via Python’s ast module: 0 float literals, 0 float()
calls, 0 ast.Div operators, and 0 math/NumPy/SciPy imports) executes in scaled integer interval
arithmetic at scale S = 1024 :
1. Exact π enclosure: Machin’s identity π = 16 arctan(1/5) − 4 arctan(1/239) evaluated
by alternating rational Taylor series (22 and 10 pairs respectively; soundness proved in
Lean 4 via altSum even le odd, altSum even mono, and altSum odd anti), enclosing π ∈
[3.14159265358979323846, 3.14159265358979323847].
7


(b) Global Certified Envelope Across s ∈ [0, 0.25]

(a) Sharp V-Cusp Handoff & Extremizer Trapping
0.44

Certified lower bound on μ(f)

Certified lower bound on μ(f)

0.38200
0.38175
0.38150
0.38125
0.38100
0.38075

Cert 0 (Φ0, [0, 1/400])
Cert 1 (Φ1, [1/400, 11/50])
New global floor 9513/25000 = 0.38052
Standing upper bound 0.380856
Allowed extremizer window |s| < 0.0045

0.38050
0.38025
0.38000
0.000

0.002

0.004
0.006
0.008
0.010
1
Centered first moment s = ∫−1xf(x) dx

0.42

Cert 1 (Φ1)
Cert 2 (Φ2, V-cusp)
Moser (8 − 24s2)−1/2
Prior record 0.37912 (Kim--Pilanci 2026)

0.40
0.38
0.36

0.012

0.00

0.05

0.10
0.15
Centered first moment s

0.20

0.25

Figure 2: (a) Zoom near s = 0 illustrating the sharp V-cusp handoff between Φ0 and Φ1 at
s = 1/400, the new global floor 9513/25000 = 0.38052, and the extremizer trapping window
|s| < 9/2000 = 0.0045 forced by the standing upper bound 0.380856. (b) Global certified lower
envelope across s ∈ [0, 0.25] combining Φ1 , Φ2 , and Moser’s variance curve (8 − 24s2 )−1/2 .
2. Exact sin / cos enclosures: Range reduction modulo π/2 onto [−1, 1] followed by degree-29
alternating Taylor series with outward integer floor/ceil rounding and Lipschitz-1 widening.
3. Exact closed-form antiderivative integration: Every witness Φj has the elementary
antiderivative


a1 2 a2 3 X dk
ck
Fj (t) = a0 t + t + t −
cos(kπt) +
sin(kπt)
2
3
kπ
kπ
k


X
sin(ξr t) 2Gr
−
Br
−
cos(ξr t) , (3)
ξr
ξr
r
and global second-derivative ceiling
X
X
M2,j := 2|a2 | +
(kπhi )2 (|dk | + ck ) +
Br ξr2 (1 + 2|Gr |) ≥
r

k

sup |Φ′′j (t)|.
t∈[−2,2]

Starting from a coarse dyadic partition of [−2, 2] (or [0, 2] for even Φ0 ), on each panel [a, b]
with midpoint m and half-width h = (b − a)/2, Taylor’s theorem guarantees
h
i
∀t ∈ [a, b].
Φj (t) ∈ Φj (m) − |Φ′j (m)|h − 12 M2,j h2 , Φj (m) + |Φ′j (m)|h + 12 M2,j h2
Rb
If the lower endpoint is ≥ 0, then Φj ≥ 0 everywhere on [a, b] and a Φj (t)+ dt = Fj (b)−Fj (a)
is added in closed form. If the upper endpoint is ≤ 0, the integral is Ridentically 0. Only
b
panels bracketing a root are bisected down to width ≤ 10−4 , where a Φj (t)+ dt ≤ (b −
a) max(0, Φmax
([a, b])) contributes a total error of at most 3.1 × 10−9 across the entire
j
domain.

5

Proofs of Main Theorems and Verification Audit

R1
Proof of Theorem 1.1. Let f : [−1, 1] → [0, 1] be measurable with −1 f = 1. By reflection
f (x) 7→ f (−x), we may assume s := s(f ) ∈ [0, 1/2]. By the exact partition [0, 1/2] = [0, 1/400] ∪
[1/400, 11/50] ∪ [11/50, 1/2] (formalized as Erdos36.coverage partition complete):

8


 Regime 1 (s ∈ [0, 1/400]): Since a2,0 = −335150/106 < 0, Proposition 2.4(b) with Φ0
yields

1
min QΦ0 (0), QΦ0 ( 400
)
9513
µ(f ) ≥
.
≥ min(0.38052807, 0.38052388) = 0.38052388 >
hi
25000
I+ (Φ0 )
 Regime 2 (s ∈ [1/400, 11/50]): Since a2,1 = −334587/106 < 0, Proposition 2.4(b) with Φ1
yields

1
min QΦ1 ( 400
), QΦ1 ( 11
9513
50 )
µ(f ) ≥
≥ min(0.38054004, 0.39023185) = 0.38054004 >
.
hi
25000
I+ (Φ1 )
9513
 Regime 3 (s ∈ [11/50, 1/2]): By Lemma 2.5, µ(f ) > 0.38240 > 25000
.

Combining all three regimes yields µ(f ) ≥ 9513/25000 = 0.38052 unconditionally. The finite-n
bound M (n)/n ≥ 9513/25000 for all n ≥ 1 follows immediately from Theorem 1.3(b).
Proof of Theorem 1.2. Without loss of generality, s := s(f ) ∈ [0, 1/2].
1
9513
17
(a) On [1/400, 1/50], let L1 (s) := 25000
+ 100
(s − 400
). Exact-Q evaluation of Φ1 at both
lo
hi
hi
endpoints gives QΦ1 (1/400)/I+ (Φ1 ) ≥ 0.38054004 > L1 (1/400) and Qlo
Φ1 (1/50)/I+ (Φ1 ) ≥
0.383662 > 0.383495 = L1 (1/50). By Proposition 2.4(b), µ(f ) ≥ L1 (s) on [1/400, 1/50].
3844
26
1
Similarly, on [1/50, 11/50], let L2 (s) := 10000
+ 100
(s − 50
). Exact-Q evaluation of Φ2 yields
lo
hi
lo
hi (Φ ) ≥ 0.43797900 >
QΦ2 (1/50)/I+ (Φ2 ) ≥ 0.38444148 > L2 (1/50) and QΦ2 (11/50)/I+
2
0.43640 = L2 (11/50), so µ(f ) ≥ L2 (s) on [1/50, 11/50]. On [11/50, 1/2], Lemma 2.5 gives
µ(f ) ≥ (8 − 24s2 )−1/2 > 0.38240.

(b) For s ∈ [9/2000, 11/50], exact-Q evaluation of Φ1 at both endpoints gives
Qlo
Φ1 (9/2000)
hi (Φ )
I+
1

≥ 0.38091757 > 0.38086,

Qlo
Φ1 (11/50)
hi (Φ )
I+
1

≥ 0.39023185 > 0.38086.

By strict concavity of QΦ1 , µ(f ) > 0.38086 on [9/2000, 11/50], while Lemma 2.5 gives µ(f ) >
0.38240 > 0.38086 on [11/50, 1/2]. Hence µ(f ) ≤ 0.38086 implies |s(f )| < 9/2000 = 0.0045.

5.1

Verification Summary and Scope Separation

To ensure complete transparency between formal theorem proving and exact-Q analytic certification:
 Standalone Init-only Lean 4.36.0 (lean/Erdos36MinimumOverlap.lean): Compiles
cleanly under lean -DwarningAsError=true with 18/18 theorems, zero sorryAx, and zero
Lean.ofReduceBool. SHA-256: e6a03cb719fe3ce0982a061d875fdeeaa544f8155cfcdf35ab3ec7a9bbd419d5.
Formally proves the unified complex Fourier–SOCP sum-of-squares identity, Dirichletzero vanishing, Jensen cut merging, pair-cap inequality, concave quadratic endpoint minimum, concave-dominates-linear lemma, exact finite-n sum/square/second-moment identities,
Moser’s bound for all s ≥ 11/50, alternating Taylor series enclosure soundness, certificate
admissibility, complete coverage of [0, 1/2], and threshold inequalities.
 AST-Audited Zero-Float Exact-Q Python Verifier (scripts/verify zero float.py):
Executes in 7.27 s (2/2 pytest passing, PASS ZERO FLOAT).
Script SHA-256: 50c30d00abfecddadc8d674943e6326e7a3d7ef2221c56864b03638e86d8dfec;
master digest: 39559f8202ecf74520a3a0f2b1c7144ef99bad580a21c95240044175d1fe8425.
Certifies the Machin π bounds, exact closed-form antiderivative enclosures of I+ (Φj ) and
QΦj (s) for all three certificates, all Theorem 1.1 and Theorem 1.2 inequalities, and exact
discrete moment cross-checks for n ∈ {4, 6, 8, 10, 12}.

9


6

Open Problems
1. Closing the remaining 0.00033 gap: Because the continuous Fourier–Variance SOCP
relaxation plateaus at ≈ 0.380539 at s = 0, surpassing 0.38054 requires incorporating
higher-order pointwise constraints of 0 ≤ f ≤ 1 (e.g., coupling
the Fourier–Gram PSD
R
matrix Z = ĥĥ∗ ⪰ 0 with Toeplitz positivity ⟨T (p), Z⟩ ≤ p for nonnegative trigonometric
polynomials p on [−1, 1]).
2. Exact symmetry of extremizers: Theorem 1.2 traps every extremizer within |s(f )| <
0.0045. Does every minimizer of (1) satisfy f (x) = f (−x) almost everywhere, and in
particular s(f ) = 0?
3. Tightness of the V-cusp slope: Determine the exact right-hand derivative lims→0+ (µ∗ (s)−
µ∗ (0))/s of the first-moment profile µ∗ (s) := inf s(f )=s µ(f ). Theorem 1.2 yields strict lower
slopes 0.17 on [0.0025, 0.02] and 0.26 on [0.02, 0.22].

References
[1] Paul Erdős. Some remarks on number theory. Riveon Lematematika, 9:45–48, 1955.
[2] Bogdan Georgiev, Javier Gómez-Serrano, Terence Tao, and Adam Zsolt Wagner. Mathematical
exploration and discovery at scale. arXiv:2511.02864, 2025.
[3] Jan Kristian Haugland. Advances in the minimum overlap problem. Journal of Number Theory,
58(1):71–78, 1996.
[4] Jan Kristian Haugland. The minimum overlap problem revisited. arXiv:1609.08000, 2016.
[5] Sungyoon Kim and Mert Pilanci. AI-assisted discovery of convex relaxations via dual agents.
In International Conference on Machine Learning (ICML), 2026.
[6] Leo Moser. On the minimal overlap problem of Erdős. Acta Arithmetica, 5(2):117–119, 1959.
[7] Stanislaw Świerczkowski. On the intersection of a linear set with the translation of its
complement. Colloquium Mathematicum, 5:185–197, 1958.
[8] Ethan Patrick White. Erdős’ minimum overlap problem. arXiv:2201.05704, 2022.

10


A

Complete Auditable Rational Certificates

Every rational parameter of all three certificates is printed verbatim below (D = 106 , so am =
am,n /106 , dk = dk,n /106 , ck = ck,n /106 , ξr = ξr,100 /100, Br = Br,n /106 , Gr = Gr,n /106 ). Any
independent reader can evaluate Φj (t), QΦj (s), and I+ (Φj ) directly from Tables 2–5.
Table 2: Certificate Φ0 (Even, s ∈ [0, 1/400]): a0,n = 607108, a1,n = 0, a2,n = −335150, no
Dirichlet zeros (K = 0), Gr,n = 0 for all 12 frequencies.
r

ξr,100

Br,n

Gr,n

r

ξr,100

Br,n

Gr,n

1
2
3
4
5
6

593
842
847
1236
1565
1948

390370
136935
45678
15623
12415
6235

0
0
0
0
0
0

7
8
9
10
11
12

2691
2713
3411
4154
4582
5302

2675
774
1320
125
280
145

0
0
0
0
0
0

Table 3: Certificate Φ1 (Asymmetric Global, s ∈ [1/400, 11/50]): a0,n = 606517, a1,n = −96726,
a2,n = −334587.
Dirichlet zeros ξ = kπ
k
dk,n
ck,n
1
2
3
4

−212571
158196
6418
−5804

0
2724
0
0

Continuous rational frequencies ξr = ξr,100 /100
r ξr,100
Br,n
Gr,n
1
2
3
4
5
6
7
8
9

593
845
1236
1565
1948
2695
3415
4582
5302

382978
178632
18102
12825
6661
3793
1542
618
323

11

200208
−147370
145036
−205893
132048
−131234
−246218
−55323
−258468


Table 4: Certificate Φ2 (Sharp V-Cusp, s ∈ [1/50, 11/50]): a0,n = 605716, a1,n = −214016,
a2,n = −334045.
k

Dirichlet zeros ξ = kπ
dk,n
ck,n

1
2
3
4

−562042
519556
117178
−61974

0
0
379
0

Continuous rational frequencies ξr = ξr,100 /100
r ξr,100
Br,n
Gr,n
1
2
3
4
5
6
7
8
9

593
845
1236
1565
1948
2695
3415
4582
5302

377095
170161
18405
11545
5791
1982
584
64
50

864933
189
−2199481
−144714
−11187
−322739
−600722
−2318871
−987713

Table 5: Exact-Q certification summary from scripts/verify zero float.py (scale S = 1024 ,
2/2 pytest in 7.27 s).
Cert

[sa , sb ]

Φ0
Φ1
Φ2

1
[0, 400
]
1
[ 400 , 11
50 ]
1
11
[ 50
, 50
]

hi
I+
(Φj )

1.0000088185
1.0000166244
1.0000105333

Panels (+/−/root)
345/330/20
563/605/43
768/1031/56

12

Root Err
−9

1.4 × 10
3.1 × 10−9
2.1 × 10−9

µlo (sa )

µlo (sb )

0.38052807
0.38054004
0.38444148

0.38052388
0.39023185
0.43797900
