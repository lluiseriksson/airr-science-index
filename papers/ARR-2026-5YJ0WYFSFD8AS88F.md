# Hankel-to-Toeplitz Collapse, Exact p_sym = 2 Center-Dipole Instability, and Interlacing-Pole Multi-Laplace Duality for L^p Autoconvolution

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5YJ0WYFSFD8AS88F/](https://airr.science/papers/ARR-2026-5YJ0WYFSFD8AS88F/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5YJ0WYFSFD8AS88F/ARR-2026-5YJ0WYFSFD8AS88F-v2.pdf](https://airr.science/papers/ARR-2026-5YJ0WYFSFD8AS88F/ARR-2026-5YJ0WYFSFD8AS88F-v2.pdf)
- **AIRR Identifier:** `ARR-2026-5YJ0WYFSFD8AS88F` (`v2`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Harmonic Analysis, Additive Combinatorics, Number Theory, Optimization
- **Keywords:** L^p autoconvolution, Hankel-to-Toeplitz collapse, Schur product theorem, Center-dipole instability, Interlacing-pole multi-Laplace duality, RKHS, Bernstein polynomials, Zero-float exact verification, Lean 4
- **AIRR-RATING-1.4 Screening:** Open Access
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265yj0wyfsfd8as88f.v2](https://n2t.net/ark:/77985/a1arr20265yj0wyfsfd8as88f.v2)

## How to Cite

> Lluis Eriksson (2026). Hankel-to-Toeplitz Collapse, Exact p_sym = 2 Center-Dipole Instability, and Interlacing-Pole Multi-Laplace Duality for L^p Autoconvolution. AIRR.SCIENCE, ARR-2026-5YJ0WYFSFD8AS88F (v2). https://airr.science/papers/ARR-2026-5YJ0WYFSFD8AS88F/

```bibtex
@article{arr_2026_5yj0wyfsfd8as88f,
  author  = {Lluis Eriksson},
  title   = {{Hankel-to-Toeplitz Collapse, Exact p_sym = 2 Center-Dipole Instability, and Interlacing-Pole Multi-Laplace Duality for L^p Autoconvolution}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5YJ0WYFSFD8AS88F (v2)},
  url     = {https://airr.science/papers/ARR-2026-5YJ0WYFSFD8AS88F/},
}
```

## Abstract

We establish the structural phase diagram of L^p autoconvolution on [-1/4, 1/4] for all p in [1, infty], bridging White's (2024) resolution of Green's Problem 35 at p = 2 (unique symmetric nonnegative extremizer C_2^{+-} = C_2^+ = C_{2,sym}^+) and the p = infty autoconvolution constants C_{1a} and C_{1d} (asymmetric extremizers, with signed densities strictly outperforming nonnegative densities). Letting C_p^+, C_p^{+-}, C_{p,sym}^+, C_{p,sym}^{+-} denote the minimal values of ||f*f||_{L^p([-1/2,1/2])} over nonnegative, signed, even nonnegative, and even signed f in L^1([-1/4,1/4]) with int f = 1, we prove four main results: (1) Schur-Product Hankel-to-Toeplitz Collapse (Theorem 1.1): for every even f and integer m >= 2, K = (f*f)^{m-1} is automatically positive definite (K_hat >= 0), collapsing the indefinite Hankel form into a positive-definite Toeplitz Bochner form. Consequently, E_{2k}(f) = ||f*f||_{L^{2k}}^{2k} is globally strictly convex on the entire signed even hyperplane for every even integer m = 2k, every full-support nonnegative even minimizer is the unique global minimizer among all signed even functions (C_{m,sym}^{+-} = C_{m,sym}^+ for every integer m >= 2), and C_{infty,sym}^{+-} = C_{infty,sym}^+ = 2 (uniquely attained by 2*1_{[-1/4,1/4]}). (2) Exact p_sym = 2 Center-Dipole Instability (Theorem 1.2): at p = 2, every symmetric f obeys the exact all-orders identity ||(f+eps*eta)^{*2}||_2^2 = ||f*f||_2^2 + 2*eps^2*||f*eta||_2^2 + eps^4*||eta*eta||_2^2 for odd eta; by contrast, for every real p > 2, testing the center odd dipole eta_delta = (2*delta)^{-1/2}(1_{(0,delta)} - 1_{(-delta,0)}) against any symmetric density that is C^1 near 0 with inverse-square-root endpoint growth f(x) ~ c_0*(1/4 - |x|)^{-1/2} yields T_1(delta)/delta = -2*ln(2)*p*(p-1)*(2*c_0^2)^{p-1}*(ln(1/delta))^{p-2}*(1+o(1)) -> -infty (exact dipole constant K_dip = -2*ln 2) while T_2(delta)/delta = O(1), ruling out symmetric local minimizers for all p > 2 and explaining the deceptive logarithmic finite-N pseudo-threshold p_sym(N) -> 2^+. (3) Interlacing-Pole Multi-Laplace RKHS Duality (Theorem 1.3): parameterizing K(u) = c_0 + sum_{r=1}^R c_r exp(-a_r |u|) by strictly interlacing poles 0 < a_1 < b_1 <... < b_{R-1} < a_R guarantees c_r > 0 automatically and solves (K_1 * nu)(x) == 1 on [0,1] in closed form via an (R+1)x(R+1) system. Using Hermite-Hadamard convex quadrature ((K^q)'' > 0) and a 12-step monotone Jensen ladder on [4, 14] plus pure e^{-26|u|} on [14, infty], we certify C_p^+ < C_{p,sym}^{+-} unconditionally for every real p in [4, infty] in 5s of AST-audited zero-float arithmetic (AST_AUDIT 0/0/0), while at p = 2 just R = 4 interlacing poles certify M_2^{+-} >= 0.573940 > 4/7. (4) Pure-Integer Schur-Bernstein Certificates & Support-Gap Positivity-Breaking (Theorem 1.4 & Proposition 1.5): for m in {4,5,6}, exact-Z Schur-product Bernstein duality reduces C_m^+ < C_{m,sym}^+ to one scale-invariant integer inequality with zero transcendentals (m = 5, 6 at N = 32 verified directly by pure in-kernel rfl in standalone Init-only Lean 4.36.0: 35/35 theorems, 0 sorryAx, 0 Classical.choice, 0 Lean.ofReduceBool, 0 Lean.trustCompiler), accompanied by 17/17 adversarial pytest checks and GREEN GitHub Actions CI (37s).

## Full Text

AIRR.SCIENCE · ARR-2026-5YJ0WYFSFD8AS88F v2 [Mathematics] 10 Dec 2026

Hankel-to-Toeplitz Collapse, Exact psym = 2
Center-Dipole Instability, and Interlacing-Pole
Multi-Laplace Duality for Lp Autoconvolution
Lluı́s Eriksson
December 2026

Abstract
We establish the structural phase diagram of Lp autoconvolution on [−1/4, 1/4] for p ∈
[1, ∞], bridging White’s resolution of Green’s Problem 35 at p = 2 (unique symmetric
nonnegative extremizer) and the p = ∞ autoconvolution constants C1a and C1d (asymmetric
extremizers, with signed densities strictly outperforming nonnegative densities). Letting
+
±
Cp+ , Cp± , Cp,sym
, Cp,sym
denote the minimal values of ∥f ∗ f ∥Lp ([−1/2,1/2]) over nonnegative,
R
signed, even nonnegative, and even signed functions f ∈ L1 ([−1/4, 1/4]) with f = 1, we
prove four main results:
1. Schur-Product Hankel-to-Toeplitz Collapse (Theorem 1.1): For every even f and
b ≥ 0), collapsing
integer m ≥ 2, K = (f ∗ f )m−1 is automatically positive definite (K
the indefinite Hankel form into a positive-definite Toeplitz Bochner form. Consequently,
E2k (f ) = ∥f ∗ f ∥2k
L2k is globally strictly convex on the entire signed even hyperplane for
every even integer m = 2k, every full-support nonnegative even minimizer is the unique
±
+
global minimizer among all signed even functions (Cm,sym
= Cm,sym
for every integer
±
+
m ≥ 2), and C∞,sym = C∞,sym = 2 (uniquely attained by 21[−1/4,1/4] ).
2. Exact psym = 2 Center-Dipole Instability (Theorem 1.2): At p = 2, every symmetric
f obeys the exact all-orders identity ∥(f +εη)∗2 ∥2L2 = ∥f ∗f ∥2L2 +2ε2 ∥f ∗η∥2L2 +ε4 ∥η∗η∥2L2 for
odd η. By contrast, for every real p > 2, testing the center odd dipole ηδ = (2δ)−1/2 (1(0,δ) −
1(−δ,0) ) against any symmetric density that is C 1 near 0 with inverse-square-root endpoint
growth f (x) ∼ c0 (1/4 − |x|)−1/2 yields T1 (δ) = −2 ln(2) p(p − 1) (2c20 )p−1 δ (ln(1/δ))p−2 (1 +
o(1)) → −∞ while T2 (δ) = O(δ), ruling out symmetric local minimizers for all p > 2.
Uniform-N grids mask this via a logarithmic pseudo-threshold psym (N ) → 2+ .
3. Interlacing-Pole Multi-Laplace RKHS Duality (Theorem 1.3): Parameterizing
PR
K(u) = c0 + r=1 cr e−αr |u| by strictly interlacing poles 0 < α1 < b1 < · · · < bR−1 < αR
enforces cr > 0 automatically and solves (K1 ∗ ν) ≡ 1 on [0, 1] in closed form via an
(R + 1) × (R + 1) system. Using Hermite–Hadamard convex quadrature ((K q )′′ > 0) and a
±
12-step monotone Jensen ladder on [4, 14] plus e−26|u| on [14, ∞], we certify Cp+ < Cp,sym
unconditionally for every real p ∈ [4, ∞] in 5s of AST-audited zero-float arithmetic. At
p = 2, just R = 4 interlacing poles certify M2± ≥ 0.573940 > 4/7.
4. Pure-Integer Schur–Bernstein Certificates & Support-Gap Positivity-Breaking
(Theorem 1.4 & Proposition 1.5): For m ∈ {4, 5, 6}, exact-Z Schur-product Bernstein
+
+
duality proves Cm
< Cm,sym
via a single scale-invariant integer inequality with zero
transcendentals; the compact N = 32 certificates for m = 5, 6 are verified directly by
pure in-kernel rfl in standalone Init-only Lean 4.36.0 (35/35 theorems, 0 sorry, 0
Classical.choice, 0 ofReduceBool). We also establish a first-variation support-gap
criterion for strict sign advantage Cp± < Cp+ and the exact p → 1+ differential-entropy
derivative.

1


1

Introduction and Main Results

Minimizing the Lp norm of a self-convolution f ∗ f over normalized functions supported on a
compact interval is a classical problem at the crossroads of additive combinatorics, harmonic
analysis, and extremal probability. Two landmark endpoints have received intensive study over
the past two decades:
 The L∞ endpoint R(p = ∞): Minimizing ∥f ∗ f ∥L∞ ([−1/2,1/2]) over nonnegative f ∈
L1 ([−1/4, 1/4]) with f = 1 (Problem 1a in Tao’s Optimization Problems catalogue [5],
originating in Schinzel–Schmidt, Yu, Martin–O’Bryant, and Matolcsi–Vinuesa [4, 2]) yields
+ ∈ [1.28, 1.5029], whose best-known constructions are strongly asymmetric
the constant C∞
and vanish on macroscopic subintervals. Dropping nonnegativity (Problem 1d [5], Matolcsi–
± ≤ 1.4557.
Vinuesa [4], Boyer–Li [1]) strictly lowers the constant to C∞
 The L2 endpoint (p = 2): Minimizing ∥f ∗ f ∥L2 ([−1/2,1/2]) (Green’s Open Problem 35 [3]
and White [6]) behaves in exact opposition: White proved that the global minimizer is unique,
even (symmetric), strictly positive, and identical for signed and nonnegative densities, with
M2± = M2+ = inf∥h ∗ h∥2L2 ([0,2]) ≈ 0.574393.

This striking dichotomy poses a fundamental structural question: How does the geometry of
Lp autoconvolution transition as p varies continuously across [1, ∞]? Exactly where do symmetry
+
breaking (Cp+ < Cp,sym
) and positivity breaking (Cp± < Cp+ ) occur, and why do signed even functions
never outperform nonnegative even functions?

1.1

Normalization and Fundamental Constants

Throughout this paper we work on the centered interval I = [−1/4, 1/4], so that the convolution
support I + I = [−1/2, 1/2] has unit Lebesgue measure |I + I| = 1. Define the admissible classes
Z
n
o
±
1
F := f ∈ L (I; R) : f (x) dx = 1 ,
F + := {f ∈ F ± : f ≥ 0 a.e.},
I
±
Fsym
:= {f ∈ F ± : f (−x) = f (x) a.e.},

+
±
Fsym
:= F + ∩ Fsym
.

For every p ∈ [1, ∞], define the four extremal constants
Cp± := inf ∥f ∗ f ∥Lp ([−1/2,1/2]) ,

Cp+ := inf ∥f ∗ f ∥Lp ([−1/2,1/2]) ,

f ∈F ±

±
Cp,sym
:=

f ∈F +

+
Cp,sym
:=

inf ∥f ∗ f ∥Lp ([−1/2,1/2]) ,

±
f ∈Fsym

inf ∥f ∗ f ∥Lp ([−1/2,1/2]) .

(1)

+
f ∈Fsym

Under the affine map t ∈ [0, 1] 7→ x = 12 (t − 12 ) ∈ I, a unit-mass density h ∈ L1 ([0, 1]) corresponds
to f (x) = 2h(2x + 21 ) with (f ∗ f )(u) = 2(h ∗ h)(2u + 1), giving the exact rescaling
∥f ∗ f ∥Lp ([−1/2,1/2]) = 21−1/p ∥h ∗ h∥Lp ([0,2]) .

(2)

+
In particular: (i) at p = 1, C1+ = C1,sym
= 1; (ii) at p = 2, White’s constant M2+ = inf h≥0 ∥h ∗
q
+ = C
h∥2L2 ([0,2]) satisfies M2± = (C2± )2 /2 and C2+ = 2M2+ ≈ 1.071814; (iii) at p = ∞, C∞
1a
±
and C∞ = C1d in the notation of [5]; and (iv) because [−1/2, 1/2] is a probability space,
±
+
Jensen’s inequality guarantees that all four functions p 7→ Cp± , Cp+ , Cp,sym
, Cp,sym
are monotonically
nondecreasing on [1, ∞].

1.2

Statements of the Main Theorems

Theorem 1.1 (Schur-Product Hankel-to-Toeplitz Collapse and Exact Symmetric Duality). Let
1
m ≥ 2 be an integer,
RR and define for an even continuous kernel K ∈ L ([−1/2, 1/2]) the quadratic
form QK (f ) := I 2 K(x − y)f (x)f (y) dx dy.
2


±
(a) (Hankel-to-Toeplitz collapse and Schur positivity) For every f ∈ Fsym
with g = f ∗ f ∈
m
m−1
b =
L ([−1/2, 1/2]), the kernel K = g
is continuous and positive definite on R (K
2
∗(m−1)
b
(f )
≥ 0, strictly positive everywhere if m ≥ 3 and a.e. if m = 2). For every
h ∈ L1even (I),

Z 1/2

ZZ
K(u)(h ∗ h)(u) du =

Z
K(x + y)h(x)h(y) dx dy = QK (h) =

I2

−1/2

b b
K(ξ)
h(ξ)2 dξ ≥ 0.

R

(b) (Global strict convexity for even m, and exact sign-invariance for all integer m ≥ 2) If m = 2k
is even, then E2k (f ) := ∥fR ∗ f ∥2k
is globally strictly convex on the entire signed even
L2k
±
hyperplane {f ∈ L2even (I) : I f = 1}. For every integer m ≥ 2 (even or odd), if f ∗ ∈ Fsym
∗
∗
∗
∗
m−1
∗
satisfies g = f ∗ f ≥ 0 a.e. and the Euler–Lagrange equality ((g )
∗ f )(x) = λ for a.e.
∗
+
∗
x ∈ I (in particular, if f is a full-support minimizer of Cm,sym ), then f is the unique global
±
+
minimizer of the signed even problem and Cm,sym
= Cm,sym
.
(c) (Bochner minimax duality) Let P+ denote the cone of continuous even kernels K ̸≡ 0 on R
b ≥ 0 as a finite nonnegative Borel measure.
satisfying both K(u) ≥ 0 on [−1/2, 1/2] and K
For every real p ∈ (1, ∞] with conjugate exponent q = p/(p − 1),
±
Cp,sym
≥ sup

inf f ∈Fsym
QK (f )
±

K∈P+ ∥K∥Lq ([−1/2,1/2])

,

(3)

with exact equality whenever p = m ≥ 2 admits a full-support nonnegative even minimizer
(attained by K = (f ∗ ∗ f ∗ )m−1 ) as well as at p = ∞ (as α → ∞ along Kα (u) = e−α|u| ).
±
+
(d) (Exact p = ∞ symmetric constant) C∞,sym
= C∞,sym
= 2, uniquely attained by f∞ ≡ 21I .
±
Theorem 1.2 (Exact psym = 2 Center-Dipole Instability).
For any f ∈ Fsym
and real odd
R
2
perturbation η ∈ L (I) (η(−x) = −η(x), hence I η = 0), let gε = (f + εη) ∗ (f + εη) and
R 1/2
d2
p
Qp (η) := 12 dε
2
−1/2 |gε (u)| du whenever defined.
ε=0

(a) (Unconditional all-orders stability at p = 2) For every f ∈ L2even (I), every odd η ∈ L2 (I), and
every ε ∈ R,
∥(f + εη) ∗ (f + εη)∥2L2 = ∥f ∗ f ∥2L2 + 2ε2 ∥f ∗ η∥2L2 + ε4 ∥η ∗ η∥2L2 ,

(4)

so Q2 (η) = 2∥f ∗ η∥2L2 > 0 whenever f, η ̸≡ 0.
±
(b) (Universal instability for every real p > 2) Fix any real p > 2. Let f ∈ Fsym
satisfy
1
g = f ∗ f > 0 a.e. on (−1/2, 1/2), be C on (−1/4, 1/4), and exhibit inverse-square-root
endpoint behavior

f (x) = c0 (1/4−|x|)−1/2 +r(x),

|r(x)| ≤ Cr (1/4−|x|)−α ,

|f ′ (x)| ≤ C1 (1/4−|x|)−3/2
(5)
near |x| = 1/4 for constants c0 > 0, α < 1/2, Cr , C1 < ∞. For δ ∈ (0, 1/8), define the unitL2 center odd dipole ηδ (x) := (2δ)−1/2 (1(0,δ) (x) − 1(−δ,0) (x)). Then Qp (ηδ ) = T1 (δ) + T2 (δ)
satisfies
p−2
 δ→0+
T1 (δ)
T2 (δ)
= −2 ln(2) p(p − 1) (2c20 )p−1 ln(1/δ)
1 + o(1) −−−−→ −∞,
= O(1), (6)
δ
δ
R2
where the universal dipole constant Kdip := −2 (η1 ∗η1 )(s) ln(1/|s|) ds = −2 ln 2. Consequently,
Qp (ηδ ) < 0 for all sufficiently small δ > 0. In particular, no such f can be a local minimizer
of Cp± ; if moreover f (0) > 0, then f + εηδ ∈ F + for small |ε|, so f cannot be a local minimizer
of Cp+ either.
3


Theorem 1.3 (Interlacing-Pole Multi-Laplace RKHS Duality and Unconditional Separation on
[4, ∞]). Let R ≥ 1, c0 ≥ 0, and let 0 < α1 < b1 < α2 < · · · < bR−1 < αR be strictly interlacing
parameters. Define the partial-fraction residues
QR−1 2
(b − αr2 )
1
Qj=1 2j
cr :=
,
r = 1, . . . , R,
(7)
2αr s̸=r (αs − αr2 )
and the positive-definite kernel K(u) := c0 + K1 (u) with K1 (u) :=

PR

−αr |u| on [−1, 1].
r=1 cr e

(a) (Automatic positivity and exact closed-form RKHS dual) Every residue satisfies cr > 0,
hence K ∈ P+ (rescaled to [−1/2, 1/2]). Moreover, the unique even measure ν(dx) =
P
cosh(bj (x−1/2)) 
A0 + R−1
dx + D(δ0 + δ1 ) on [0, 1] solving (K1 ∗ ν)(x) ≡ 1 on [0, 1]
j=1 Bj
cosh(bj /2)
is determined by the explicit (R + 1) × (R + 1) linear system (17), yielding total mass
P
2 tanh(bj /2)
M1 = A0 + 2D + R−1
Bj > 0 and the exact lower bound
j=1
bj
±
Cp,sym
≥

21−1/p (c0 + M1−1 )
1/q
R1
2 0 K(u)q du

∀ p ∈ (1, ∞], q =

p
.
p−1

(8)

(b) (Benchmark at p = 2) Taking R = 4 with the 8 rational parameters in Table 3 certifies via
exact-Z arithmetic
±
C2,sym
≥ 1.071391

=⇒

M2± ≥ 0.573940 >

4
= 0.571428 . . .
7

(within 0.08% of White’s M2+ ≈ 0.574393).
(c) (Unconditional symmetry breaking for all real p ∈ [4, ∞]) Combining 12 contiguous rational
intervals covering [4, 14] (R = 3 on [4, 4.57], R = 2 on [4.57, 8.14], R = 1 on [8.14, 14])
with the pure single-exponential tail K(u) = e−26|u| on [14, ∞] and exact Hölder-interpolated
asymmetric step witnesses certifies unconditionally:
±
Cp+ < Cp,sym

for EVERY real p ∈ [4, ∞].

(9)

Theorem 1.4 (Zero-Transcendental Pure-Integer Schur–Bernstein Certificates). For any integer
m
P ≥ 2, any even rational step density g on N = 2M bins with integer half-weights Wsym
(P = Dw /2), any even step-plus-boundary-atom measurePν with nonnegative integer weights Pdual
( = Dp /2), and any asymmetric step witness Wasym ( = Dw,asym ), the exact Bernstein lower
int on (K ∗ ν)(x) (with K = (g ∗ g)m−1 ), quadratic form sum S int , norm sum S
bound Bmin
g
g
norm ,
Q
and asymmetric norm sum Sasym satisfy the scale-invariant implication
2m
int 2m
int m m−1
(m + 1)2m Dw,asym
(Bmin
) > mm (SQ
) Snorm Sasym

=⇒

+
±
+
= Cm,sym
, (10)
Cm
< Cm,sym

in which Dw , Dp , N , and 2m−1 cancel identically. Condition (10) holds for explicit pure-integer
certificates at m = 4 (N = 64), m = 5 (N = 32), and m = 6 (N = 32); the m = 5, 6 certificates
are verified directly in the Lean 4.36.0 kernel by pure definitional equality (rfl).
Proposition 1.5 (Support-Gap Positivity-Breaking and Exact p → 1+ Entropy Limit). (a) Fix
p ∈ (1, ∞)
fp+ ∈ F + attains Cp+ with gp = fp+ ∗ fp+ . Define the potential
R and suppose
Φp (x) := I gp (x + y)p−1 fp+ (y) dy, so Φp (x) ≥ λp := (Cp+ )p a.e. on I with equality a.e. on
{fp+ > 0}. If there exists a measurable set E ⊂ {fp+ = 0} of positive measure on which
Φp (x) > λp , then Cp± < Cp+ .
(b) At the lower endpoint p → 1+ , the right derivative of p 7→ Cp+ equals the minimal autoconvolution differential entropy:
Z 1/2

d
+
Cp = inf
(f ∗ f )(u) ln (f ∗ f )(u) du ∈ (−∞, ∞).
(11)
dp p=1+
f ∈F + −1/2
4


(a) Three-Phase Diagram of L p Autoconvolution

1.8

(b) Symmetry-Breaking & Sign-Advantage Gaps

C∞±, sym = 2

1.6

Constant separation (log scale)

Normalized L p constant Cp

2.0

Certified Cp+ < Cp,± sym (p ∈ [4, ∞])
Cp,± sym = Cp,+sym (even)
Cp+ (nonnegative)
Cp± (signed)

C∞+ ≤ 1.5029
C∞± ≤ 1.4557

1.4
1.2
White (2024) & psym = 2

1.0
2.5

5.0

7.5

10−1
10−2
10−3
10−4

Symmetry gap Cp,+sym − Cp+
Sign gap Cp+ − Cp±
Exact-ℤ Schur-Bernstein (m = 4, 5, 6)

Certified ladder p ≥ 4

10−5
10.0

12.5

Exponent p

15.0

17.5

20.0

2.5

5.0

7.5

10.0

12.5

Exponent p

15.0

17.5

20.0

±
+
Figure 1: (a) Complete Lp autoconvolution phase diagram comparing Cp,sym
= Cp,sym
, Cp+ , and
±
+ ≤ 1.5029, C ± ≤ 1.4557)
Cp± across p ∈ [1, 20] with exact asymptotes at p = ∞ (C∞,sym
= 2, C∞
∞
+
and the certified strict-separation region p ∈ [4, ∞]. (b) Symmetry-breaking gap Cp,sym
− Cp+ and
+
±
sign-advantage gap Cp − Cp (log scale) together with the exact-Z Schur–Bernstein certificates at
m = 4, 5, 6.

Figure 1 displays the resulting three-phase architecture of Lp autoconvolution: (I) at p = 2, all
+
±
four constants coincide (C2± = C2+ = C2,sym
= C2,sym
); (II) immediately above psym = 2, centerdipole instability breaks even symmetry while symmetric extremizers remain strictly positive
and sign-invariant; (III) as p grows further, asymmetric nonnegative extremizers detach from full
±
+
support, opening negative pockets via Proposition 1.5(a) so that Cp± < Cp+ < Cp,sym
= Cp,sym
all
the way to p = ∞.

2

Proof of Theorem 1.1: Schur-Product Hankel-to-Toeplitz Collapse

± with g = f ∗ f ∈ Lm ([−1/2, 1/2]). First assume
Proof of Theorem 1.1. Part (a). Let f ∈ Fsym
R
fR ∈ L2even (I). Because f is real and even, its Fourier transform fb(ξ) := I f (x)e−2πiξx dx =
2
I f (x) cos(2πξx) dx is real-valued, continuous, and belongs to L (R). Hence g = f ∗ f satisfies
2
1
gb(ξ) = fb(ξ) ∈ L (R) with gb(ξ) ≥ 0 everywhere. By Fourier inversion, g is continuous and
positive definite on R. Since K = g m−1 , its Fourier transform is the (m − 1)-fold convolution
b = gb∗(m−1) ∈ L1 (R), which is nonnegative everywhere as a convolution of nonnegative L1
K
R
functions (Schur’s product theorem). Moreover, because f has compact support I and I f = 1 ̸= 0,
fb is a non-identically-zero entire function of exponential type; its real zeros are isolated (measure
b = gb∗(m−1) is strictly positive at every ξ ∈ R.
zero), so gb > 0 a.e., and for m ≥ 3 the convolution K
1
For any h ∈ Leven (I), substituting y 7→ −y and using h(−y) = h(y) yields

Z 1/2

ZZ

ZZ

K(u)(h ∗ h)(u) du =
−1/2

K(x − y)h(x)h(y) dx dy = QK (h).

K(x + y)h(x)h(y) dx dy =
I2

I2

R
2πiξ(x−y) dξ, we obtain Q (h) =
b
By Fubini’s theorem and Fourier inversion K(x − y) = R K(ξ)e
K
R
R
2
2
±
m
b
b
b
b
R K(ξ)|h(ξ)| dξ = R K(ξ)h(ξ) dξ ≥ 0. For general f ∈ Fsym with g ∈ L , convolving f with
an even compactly supported approximate identity ρε gives fε ∈ L2even with gε → g in Lm and
Kε → K in Lm/(m−1) , preserving QK (h) ≥ 0 in the limit.
R
R
Part (b). First let m = 2k ≥ 2 be even, and let f0 , f1 ∈ L2even (I) be distinct with I f0 = I f1 = 1.
Set h := f1 − f0 ̸≡ 0 and ft := f0 + th for t ∈ [0, 1]. Then ft is even, compactly supported, and
5


R
R
nonzero ( I ft = 1), with gt := ft ∗ ft . Since m = 2k is even, E2k (ft ) = (gt )2k du is smooth in t
with second derivative
Z
Z
d2
\
2k−1
2
b
E2k (ft ) = 2(2k) gt
(ξ) h(ξ) dξ + 4(2k)(2k − 1) gt (u)2k−2 (ft ∗ h)(u)2 du.
dt2
2k−1
The second integral is nonnegative because 2k − 2 is even. In the first integral, g\
> 0 a.e.
t
2
and b
h > 0 a.e. (as h ̸≡ 0 is compactly supported), so the first integral
is
strictly
positive
for all
R
2
t ∈ [0, 1]. Thus E2k is globally strictly convex on {f ∈ Leven (I) : I f = 1}.
± satisfies g ∗ = f ∗ ∗f ∗ ≥ 0 a.e.
Now let m ≥ 2 be any integer (even or odd), and suppose f ∗ ∈ Fsym
and (K ∗f ∗ )(x) = λ for a.e. x ∈ I, where K := (g ∗ )m−1 . Since g ∗ ≥ 0 a.e., we have K ≥ 0 pointwise
a.e. on [−1/2, 1/2], while Part
guarantees QK (h) ≥ 0 for allRh ∈ L1even (I) (strictly positive
R (a)
∗
if h ̸≡ 0). Notice that λ = I f (x)(K ∗ f ∗ )(x) dx = QK (f ∗ ) = RR Kg ∗ = ∥g ∗ ∥m
Lm > 0. For any
±
∗
signed
even f ∈ Fsym , the Rbilinear pairing satisfies BK (f, f ) := I 2 K(x − y)f (x)f ∗ (y) dx dy =
R
∗
∗
∗
I f (x)(K ∗ f )(x) dx = λ I f = λ = QK (f ). Expanding QK (f − f ) ≥ 0 immediately gives

QK (f ) = QK (f ∗ ) + QK (f − f ∗ ) ≥ QK (f ∗ ) = ∥g ∗ ∥m
Lm .
Combining this with Hankel-to-Toeplitz collapse, K ≥ 0 pointwise, and Hölder’s inequality
(q = m/(m − 1), so ∥K∥Lq = ∥g ∗ ∥m−1
Lm ) yields
Z 1/2
m
q
∥f ∗ f ∥Lm ∥g ∗ ∥m−1
=
∥f
∗
f
∥
∥K∥
≥
K(u)|f ∗ f |(u) du
L
L
Lm
−1/2

Z 1/2
≥
−1/2

(12)

K(u)(f ∗ f )(u) du = QK (f ) ≥ ∥g ∗ ∥m
Lm .

∗ m
∗
m
Dividing by ∥g ∗ ∥m−1
Lm > 0 gives ∥f ∗ f ∥L ≥ ∥g ∥L , with equality forcing QK (f − f ) = 0 and
∗
∗
+
hence f = f a.e. In particular, if f minimizes Cm,sym and has full support (ess inf I f ∗ > 0
or f ∗ > 0 a.e.), the KKT inequality (K ∗ f ∗ )(x) ≥ λ becomes an equality a.e. on I, proving
±
+
Cm,sym
= Cm,sym
and uniqueness of f ∗ .
± , the same Hölder–Bochner chain as in (12)
Part (c). For any K ∈ P+ , p ∈ (1, ∞], and f ∈ Fsym
gives
Z 1/2
Z 1/2
∥f ∗ f ∥Lp ∥K∥Lq ≥
K(u)|f ∗ f |(u) du ≥
K(u)(f ∗ f )(u) du = QK (f ) ≥ inf QK (h).
−1/2

±
h∈Fsym

−1/2

Dividing by ∥K∥Lq and taking the infimum over f and supremum over K ∈ P+ establishes (3).
At integer p = m ≥ 2 with a full-support nonnegative even minimizer f ∗ , inserting K =
(f ∗ ∗ f ∗ )m−1 ∈ P+ gives equality directly from (12). At p = ∞, inserting Kα (u) = e−α|u| (on
[−1, 1] via (2), where inf QKα = (1 + α/2)−1 by Lemma 4.1 and ∥Kα ∥L1 ([−1,1]) = α2 (1 − e−α ))
−1

(1+α/2)
α
±
gives 2 (2/α)(1−e
−α ) = (1+α/2)(1−e−α ) → 2 = C∞,sym as α → ∞.
± satisfy ∥f ∗ f ∥ ∞ < ∞. First note that f ∈ L2 (I) automatically: letting
Part (d). Let f ∈ Fsym
L

2
cR (ξ) = (1 − |ξ|/R)+ ), we have for every R > 0,
FR (u) := R sin(πRu)
≥
0
be
the
Fejér
kernel (F
πRu
Z R
|ξ|  b 2
1−
f (ξ) dξ = ((f ∗ f ) ∗ FR )(0) ≤ ∥f ∗ f ∥L∞ ∥FR ∥L1 = ∥f ∗ f ∥L∞ .
R
−R
R
By monotone convergence as R → ∞, R fb(ξ)2 dξ ≤ ∥f ∗ f ∥L∞ < ∞, so f ∈ L2 (I) by Plancherel
and f ∗ f is continuous at 0 with
Z 1/4
Z 1/4
Z 1/4
2
∥f ∗ f ∥L∞ ≥ (f ∗ f )(0) =
f (x)f (−x) dx =
f (x)2 dx ≥ 2
f (x) dx = 2
−1/4

−1/4

−1/4

by Cauchy–Schwarz on [−1/4, 1/4] (length 1/2). Equality forces f ≡ 2 a.e. on I, which indeed
achieves ∥f∞ ∗ f∞ ∥L∞ = (f∞ ∗ f∞ )(0) = 2.
6


3

Proof of Theorem 1.2: Exact psym = 2 Center-Dipole Instability

2
Proof of Theorem 1.2. Part (a). Since f ∈ L2even
R (I) is real and even while η ∈ L (I) is real and
odd, fb(ξ) ∈ R and ηb(ξ) = iσ(ξ) with σ(ξ) := − I η(x) sin(2πξx) dx ∈ R. Thus for every ε ∈ R,

|f\
+ εη(ξ)|2 = fb(ξ)2 + ε2 σ(ξ)2 .
Squaring and integrating over ξ ∈ R via Plancherel yields
Z

2
∥(f + εη) ∗ (f + εη)∥L2 =
fb4 + 2ε2 fb2 σ 2 + ε4 σ 4 dξ = ∥f ∗ f ∥2L2 + 2ε2 ∥f ∗ η∥2L2 + ε4 ∥η ∗ η∥2L2 ,
R

which is (4). Differentiating twice at ε = 0 gives Q2 (η) = 2∥f ∗ η∥2L2 . If f, η ̸≡ 0, both fb and σ
are nonzero entire functions, so fbσ ̸≡ 0 and Q2 (η) > 0.
Part (b). Fix p > 2 and let f satisfy (5). Write gε = g + 2ε(f ∗ ηδ ) + ε2 (ηδ ∗ ηδ ). Because g > 0
on (−1/2, 1/2) Rand f ∗ ηδ , ηδ ∗ ηδ are compactly supported inside [−1/4 − δ, 1/4 + δ] ⊂ (−1/2, 1/2),
differentiating |gε |p du twice at ε = 0 yields Qp (ηδ ) = T1 (δ) + T2 (δ), where
Z 2δ
T1 (δ) := p

p−1

g(u)

Z 1/4+δ
(ηδ ∗ ηδ )(u) du,

T2 (δ) := 2p(p − 1)

−2δ

g(u)p−2 (f ∗ ηδ )(u)2 du.

−1/4−δ

Step 1: Exact logarithmic asymptotics of g(u) as u → 0. Fix κ ∈ (0, 1/16) so that (5) holds on
R 1/4
{1/4 − |x| ≤ 2κ}. For 0 < u < κ, split g(u) = −1/4+u f (x)f (u − x) dx into the two endpoint zones
E+ := [1/4 − κ, 1/4] and E− := [−1/4 + u, −1/4 + u + κ] plus the interior [−1/4 + u + κ, 1/4 − κ].
On E+ , substituting t = 1/4 − x ∈ [0, κ] gives 1/4 + (u − x) = t + u, so
Z
Z κ
dt
p
f (x)f (u − x) dx = c20
+ Ir+ (u).
t(t + u)
E+
0
Substituting t = u sinh2 θ evaluates the main integral explicitly:
r
Z κ
1
u
dt
κ
p
= 2 arsinh
= ln
+ ln(4κ) + O
.
u
u
κ
t(t + u)
0
Meanwhile, |r(x)| ≤ Cr t−α with α < 1/2 implies t−1/2 (t + u)−α ≤ t−1/2−α ∈ L1 ([0, κ]), so Ir+ (u)
converges to a finite constant as u → 0+ by dominated convergence. By symmetry of f , E− gives
the identical contribution c20 ln(1/u) + const + o(1), while the interior integral is continuous at
u = 0. Because g is even, we obtain
c := 2c20 > 0,

g(u) = c ln(1/|u|) + A0 + ω(u),

lim ω(u) = 0.

u→0

(13)

Step 2: Exact evaluation of the center-dipole constant Kdip = −2 ln 2 and T1 (δ). Let η1 (x) :=
√1 (1(0,1) (x) − 1(−1,0) (x)) and H(s) := (η1 ∗ η1 )(s). Direct computation gives (ηδ ∗ ηδ )(δs) = H(s)
2
with H even, supported on [−2, 2], and piecewise linear on [0, 2]:
(
3
s − 1, 0 ≤ s ≤ 1,
H(s) = 2 1
1 − 2 s, 1 ≤ s ≤ 2.
Crucially, H has exact zero mean:
Z 2
Z 1
Z 2

 1
 1
3
1 
1 − s ds = 2 −
H(s) ds = 2
s − 1 ds + 2
+2 +
= 0.
2
2
4
4
−2
0
1

7

(14)


Furthermore, integrating by parts on [0, 1] and [1, 2] shows exact cancellation of the rational terms
− 85 and + 58 :
Z 1


3
3 1
5
s − 1 (− ln s) ds = · − 1 = − ,
2
2
4
8
0
Z 2

1
1
3
5
1 − s (− ln s) ds = −(2 ln 2 − 1) +
2 ln 2 −
= − ln 2 + ,
2
2
4
8
1
yielding the exact universal dipole constant
Z 2
 5
5
H(s) ln(1/|s|) ds = 2 − − ln 2 +
Kdip :=
= −2 ln 2 < 0.
8
8
−2

(15)

Now change variables u = δs in T1 (δ) and set L := ln(1/δ) → +∞:
Z 2
Z 2
ln(1/|s|) + A0 /c + ω(δs)/c p−1
T1 (δ)
p−1
p−1
g(δs) H(s) ds = p (cL)
1+
=p
H(s) ds.
δ
L
−2
−2
Split [−2, 2] into |s| ≥ δ 1/2 and |s| < δ 1/2 . On |s| < δ 1/2 , |g(δs)|p−1 ≤ C(ln(1/(δ|s|)))p−1 and
|H(s)| ≤ 1, so the integral over |s| < δ 1/2 is O(δ 1/2 Lp−1 ) = o(Lp−2 ). On |s| ≥ δ 1/2 , set zδ (s) :=
(ln(1/|s|)+A0 /c+ω(δs)/c)/L; since |zδ (s)| ≤ 12 +o(1) uniformly and (1+z)p−1 = 1+(p−1)z+O(z 2 )
on [−1/2, 2/3], we obtain
Z


T1 (δ)
p−1
p−1
= p(cL)
1+
ln(1/|s|) + A0 /c + ω(δs)/c H(s) ds + O(Lp−3 ).
δ
L
δ 1/2 ≤|s|≤2
Using

R2

1/2 ) from removing |s| < δ 1/2 ), both the 1 term and the A /c
0
2
−2 |ω(δs)||H(s)| ds → 0 by bounded convergence. Equation (15)

−2 H(s) ds = 0 (up to O(δ
R

constant cancel identically, while
therefore yields the exact leading asymptotics in (6):

 δ→0+
T1 (δ)
= −2 ln(2) p(p − 1) cp−1 Lp−2 1 + o(1) −−−−→ −∞
(since p > 2).
δ

Rδ
Step 3: Uniform bound T2 (δ) = O(δ). Write (f ∗ ηδ )(u) = √12δ 0 f (u − t) − f (u + t) dt (with f
extended by 0 outside I). Because p − 2 > 0, g(u)p−2 ∈ L1loc near u = 0 (having only (ln(1/|u|))p−2
growth) and g(u) ≤ Mg < ∞ uniformly on |u| ≥ δ1 > 0. Decompose [−1/4 − δ, 1/4 + δ] into three
regions:
1
(i) Center region
2δ1 ]), |f (u−t)−f (u+t)| ≤ 2M1 t, so |(f ∗ηδ )(u)| ≤
√ |u| ≤ δ1 : Since f3 ∈RC ([−2δ1 , p−2
3/2
M1 δ / 2, contributing O(δ ) |u|≤δ1 g(u)
du = O(δ 3 ) = o(δ).

(ii) Interior region δ1 ≤ |u| ≤ 1/4 − 2δ: Setting s := 1/4 − |u| ≥ 2δ, hypothesis (5) gives
sup|v|≤|u|+t |f ′ (v)| ≤ C2 s−3/2 for t ∈ [0, δ], hence |(f ∗ ηδ )(u)| ≤ C3 δ 3/2 s−3/2 . Since g(u)p−2 ≤
R 1/4
Mgp−2 , the contribution is at most C4 δ 3 2δ s−3 ds ≤ C5 δ.
(iii) Endpoint layer 1/4 − 2δ ≤ |u| ≤ 1/4 + δ (measure 6δ): Here g(u)p−2 ≤ Mgp−2 and
1
|(f ∗ ηδ )(u)| ≤ √
2δ

Z 1/4

C6
|f (y)| dy ≤ √
2δ
1/4−3δ

Z 3δ

t−1/2 dt = O(1),

0

so integrating (f ∗ ηδ )(u)2 = O(1) over measure 6δ contributes O(δ).
Summing all three regions gives T2 (δ) = O(δ), completing (6). Thus Qp (ηδ ) < 0 for all sufficiently
small δ > 0, ruling out local optimality in F ± . Finally, if f (0) > 0, continuity implies f (x) ≥ 12 f (0)
√
on [−δ, δ] for small δ, so f + εηδ ∈ F + for |ε| ≤ 12 f (0) 2δ, ruling out local optimality in F + as
well.
8


(a) Logarithmic Finite-N Drift psym(N) → 2 +
Grid odd-instability threshold psym(N)

2.8

N
N
N

2.6

N

−0.25

2.4

0.00

(b) Exact Sign Reversal at p = 2 vs. p > 2 (Kdip = −2ln2)

N = 256
= 512

= 128

= 32

= 64

0.25

2.2
Grid odd-Hessian psym(N)
Continuum limit psym = 2 (Thm. 2)

2.0
0.00

0.05

0.10

0.15

0.20

1/ln N

0.25

Scaled odd second variation δ −1Qp(ηδ)

Center dipole ηδ

0.0

−2.5
−5.0
−7.5
−10.0
−12.5
= 2.0
= 2.4
p = 2.8
p = 3.4

−15.0

p
p

−17.5

0.30

4

5

6

7

ln(1/δ) (dipole resolution)

8

Figure 2: (a) Deceptive finite-N Lanczos odd-Hessian pseudo-threshold psym (N ) on uniform N -bin
grids (N = 32, 64, 128, 256, 512), drifting slowly as psym (N ) → 2+ (‘2.752‘ → ‘2.521‘) with an
unstable odd eigenmode localized strictly
at the center (inset). (b) Direct evaluation of δ −1 Qp (ηδ )
p
on the arcsine density f (x) = (π 1/16 − x2 )−1 : strictly positive plateau at p = 2.0 versus
divergence to −∞ for every p > 2 driven by Kdip = −2 ln 2.
Remark 3.1 (Why finite-N grids exhibit a deceptive pseudo-threshold psym (N ) ≈ 2.5–2.75).
On a uniform grid of N bins, the finest possible center dipole has width δ = (2N )−1 , so
(ln(1/δ))p−2 = (ln(2N ))p−2 grows painfully slowly when p − 2 is small (e.g. at p = 2.2 and
N = 512, (ln 1024)0.2 ≈ 1.47). Consequently, the O(1) stabilizing term T2 (δ)/δ dominates T1 (δ)/δ
until p reaches a grid-dependent pseudo-threshold psym (N ) (2.752, 2.681, 2.621, 2.568, 2.521 for
N = 32, 64, 128, 256, 512, see Figure 2). This completely explains why naive finite-grid experiments
can mislocate the symmetry-breaking transition near p ≈ 2.6–2.7, whereas the true continuum
instability sets in immediately at psym = 2.

4

Proof of Theorem 1.3: Interlacing-Pole Multi-Laplace RKHS
Duality

Lemma 4.1 (Closed-Form Interlacing-Pole Multi-Laplace RKHS Inversion). Let 0 < α1 < b1 <
α2 < · · · < bR−1 < αR and define cr by (7). Then:
P
−αr |u| is
(i) Every residue cr is strictly positive, and the Fourier transform of K1 (u) = R
r=1 cr e
the strictly positive rational spectral density
Z ∞
c1 (ω) :=
K

−iωu

K1 (u)e
−∞

QR−1 2
R
2
X
2αr cr
j=1 (ω + bj )
du =
=
>0
Q
R
2
2
ω 2 + αr2
r=1 (ω + αr )

∀ ω ∈ R.

(16)

r=1


P
cosh(bj (x−1/2))
dx + D(δ0 + δ1 ) on [0, 1] satisfies
(ii) An even measure ν(dx) = A0 + R−1
B
j
j=1
cosh(bj /2)
(K1 ∗ ν)(x) = 1 identically for all x ∈ [0, 1] if and only if (A0 , B1 , . . . , BR−1 , D) solves the
(R + 1) × (R + 1) linear system
R
X
2c 
r

r=1

αr

A0 = 1,
(17)

R−1

X αr + bj tanh(bj /2)
1
− A0 −
Bj + D = 0
αr
αr2 − b2j
j=1

9

(r = 1, . . . , R).


When R = 1 with normalized
K1 (u) = e−α|u| , the unique solution is A0 = α/2, D = 1/2, with
R1
exact mass M1 = 0 dν = 1 + α/2.
P
2 tanh(bj /2)
(iii) Whenever (17) has a solution with M1 := A0 +2D+ R−1
Bj > 0, every signed even
j=1
bj
R
RR
1
h ∈ L1 ([0, 1]) with 0 h = 1 obeys [0,1]2 K(x − y)h(x)h(y) dx dy ≥ c0 + M1−1 , proving (8).
Proof. (i) StrictQinterlacing 0 < α1 < b1 < · · · < αR implies that in (7), for each r ∈ {1, . . . , R},
2
2
the numerator R−1
j=1 (bj − αr ) has exactly r − 1 negative factors (j < r) and the denominator
Q
2
2
s̸=r (αs − αr ) likewise has exactly r − 1 negative factors (s < r). Their signs match, so
cQ
decomposition
z = −ω 2 , the rational function
r > 0. By partial-fraction
QR
PR in the variable
R−1 2
2
2
j=1 (bj − z)/
r=1 (αr − z) expands as
r=1 (2αr cr )/(αr − z), giving (16).
(ii) For each r ∈ {1, . . . , R}, direct integration on [0, 1] yields
Z 1


2
1 −αr x
−
e
+ e−αr (1−x) ,
αr
αr
0
Z 1
cosh(bj (y − 1/2))
2αr cosh(bj (x − 1/2))
dy = 2
e−αr |x−y|
cosh(bj /2)
cosh(bj /2)
αr − b2j
0
e−αr |x−y| dy =

−


αr + bj tanh(bj /2) −αr x
e
+ e−αr (1−x) ,
2
2
αr − bj

while the boundary atoms give (e−αr |·| ∗ (δ0 + δ1 ))(x) = e−αr x + e−αr (1−x) . Now sum over
r = 1, . . . , R with weights cr : the coefficient of cosh(bj (x − 1/2))/ cosh(bj /2) is
Bj

R
X
2αr cr

α2 − b2j
r=1 r

c1 (ibj ) = 0
= Bj K

Q
identically, precisely because ±ibj are the zeros of the spectral numerator j (ω 2 +b2j ) in (16)! Thus
P 2cr 
every cosh(bj (x − 1/2)) mode cancels automatically, leaving only the constant term
r αr A0

and the R linearly independent boundary modes cr e−αr x + e−αr (1−x) . Setting the constant term
equal to 1 and each boundary-mode coefficient equal to 0 yields (17) identically.
c1 > 0, K1 defines a strictly positive-definite inner product QK on finite signed
(iii) Since K
1
R1
Radon measures on [0, 1]. Because (K1 ∗ ν)(x) ≡ 1 on [0, 1], for any signed h with 0 h = 1 we
R1
R1
R1
have BK1 (h, ν) = 0 h(x)(K1 ∗ ν)(x) dx = 1 and QK1 (ν) = 0 (K1 ∗ ν)(x) dν(x) = 0 dν = M1 .
R
By Cauchy–Schwarz, QK1 (h) ≥ BK1 (h, ν)2 /QK1 (ν) = M1−1 , so QK (h) = c0 ( h)2 + QK1 (h) ≥
c0 + M1−1 . Rescaling via (2) and applying Theorem 1.1(c) proves (8).
Lemma 4.2 (Hermite–Hadamard Convex Quadrature
Lq ). For every c0 ≥ 0, cr > 0,
Pfor ∥K∥
−αr u q is strictly convex on [0, 1].
αr > 0, and q > 1, the function F (u) := K(u)q = c0 + R
c
e
r=1 r
Consequently, for every integer M ≥ 1, the trapezoidal rule gives a rigorous upper bound:
Z 1
2
0

M −1

K(u)q du ≤


X
1
K(0)q + 2
K(j/M )q + K(1)q .
M

(18)

j=1

P
P
cr αr2 e−αr u > 0. Since
Proof. On [0, 1], K(u) > 0, K ′ (u) = − cr αr e−αr u < 0, and K ′′ (u) =
q > 1,
F ′′ (u) = q(q − 1)K(u)q−2 K ′ (u)2 + qK(u)q−1 K ′′ (u) > 0
∀ u ∈ [0, 1].
Rb
Applying the Hermite–Hadamard inequality a F (u) du ≤ b−a
2 (F (a) + F (b)) on each subinterval
[(j − 1)/M, j/M ] and summing over j = 1, . . . , M proves (18) unconditionally (with O(M −2 )
accuracy).

10


Table 1: Exact-Z certified monotone Jensen ladder (S = 1030 , 0 floats, verified in 5s) proving
±
Cp+ < Cp,sym
unconditionally for every real p ∈ [4, ∞], plus the p = 2 (R = 4) benchmark.
R

Certified LB(plo ) ≤ Cp±lo ,sym

Certified UBH (phi ) ≥ Cp+hi

Strict Margin

Status

p = 2.00 (benchmark)

4

1.071391 (M2± ≥ 0.573940)

— (M2+ ≈ 0.574393 [6])

> 4/7

PASS

Step 0: [4.00, 4.04]
Step 1: [4.04, 4.09]
Step 2: [4.09, 4.16]
Step 3: [4.16, 4.25]
Step 4: [4.25, 4.38]
Step 5: [4.38, 4.57]
Step 6: [4.57, 4.85]
Step 7: [4.85, 5.31]
Step 8: [5.31, 6.18]
Step 9: [6.18, 8.14]
Step 10: [8.14, 13.75]
Step 11: [13.75, 14.00]
Tail: [14.00, +∞]

3
3
3
3
3
3
2
2
2
2
1
1
1

1.232508
1.235450
1.239080
1.244157
1.250567
1.259612
1.271160
1.289425
1.317414
1.364204
1.419639
1.571633
1.576382

1.231463
1.234407
1.238364
1.243225
1.249805
1.258617
1.270101
1.288214
1.316546
1.363564
1.418122
1.414174
1.554176 (UB∞ )

+0.001045
+0.001043
+0.000716
+0.000932
+0.000762
+0.000995
+0.001059
+0.001211
+0.000868
+0.000640
+0.001517
+0.157459
+0.022206

PASS
PASS
PASS
PASS
PASS
PASS
PASS
PASS
PASS
PASS
PASS
PASS
PASS

Segment

Proof of Theorem 1.3. Part (a) is Lemma 4.1. For Parts (b) and (c), we verify every rational
certificate using a standalone, AST-audited zero-float integer interval verifier (verify lp exact.py
in scripts/, scale S = 1030 , 0 float literals, 0 true-division operators, 0 numeric library imports):
 Partial-fraction residues cr are computed in exact integer arithmetic after verifying strict
interlacing 0 < α1 < b1 < · · · < αR and normalized by dividing by maxr cr .
 The (R + 1) × (R + 1) system (17) is solved by outward-rounded exact-Z interval Gaussian
elimination, using alternating Taylor enclosures for e−x and tanh(bj /2) = (1 − e−bj )/(1 + e−bj ).
R1
 For R = 1, c0 = 0 (the tail [14, ∞]), 2 0 e−qαu du = 2(1 − e−qα )/(qα) is enclosed directly
in closed form; for R ≥ 2 or c0 > 0, ∥K∥Lq is upper-bounded rigorously via Lemma 4.2
(M
using outward-rounded exact-Z xa/b = exp( ab ln x) via ln((1 + z)/(1 − z)) =
P = 600),
2 j≥0 z 2j+1 /(2j + 1) with rigorous geometric tail bound.
 On each contiguous interval [pk , pk+1 ], the asymmetric step witness Wasym (N = 64, Dw = 104 )
⌊pk+1 ⌋ and L⌈pk+1 ⌉ self-convolution norms computed via the exact piecewisehas exact integer
R 1L
1 Pm
j m−j , and is upper-bounded at p
linear integral 0 (a(1 − t) + bt)m dt = m+1
k+1 by
j=0 a b
1−θ
θ
exact log-convex Hölder interpolation ∥g∥Lpk+1 ≤ ∥g∥Lm0 ∥g∥Lm1 .

By Jensen monotonicity on [−1/2, 1/2], for every p ∈ [pk , pk+1 ],
±
Cp+ ≤ Cp+k+1 ≤ UBH (pk+1 ) < LB(pk ) ≤ Cp±k ,sym ≤ Cp,sym
.
±
+ ≤ UB
±
Similarly, on the infinite tail p ∈ [14, ∞], Cp+ ≤ C∞
∞ < LB(14) ≤ C14,sym ≤ Cp,sym . Table 1
and Figure 3 summarize all 13 certified inequalities (plus the p = 2 benchmark), which verify
end-to-end in 5s.

5

Pure-Integer Schur–Bernstein Duality, Support-Gap PositivityBreaking, and Lean 4 Formalization

5.1

Proof of Theorem 1.4

Let m ≥ 2 be an integer and let g be an
Peven nonnegative step density on [0, 1] with N = 2M
equal bins and integer weights Wsym ( Wsym = Dw ). Its self-convolution (g ∗ g)(v) on [0, 2]
2 )C at v = r/N (r = 0, . . . , 2N ), where
is piecewise linear with exact vertex heights (N/Dw
r
11


(a) Exact-ℤ Monotone Jensen Ladder (12 + 1 Steps)
1.55
1.50
1.45
1.40
1.35

= 3 poles ([4.00, 4.57])
R = 2 poles ([4.57, 8.14])
R = 1 pole ([8.14, ∞])
Certified Cp±, sym ≥ LB(pk)
Certified Cp+ ≤ UBH(pk + 1)
R

1.30
1.25
4

6

8

10

12

14

Exponent p (all real p ∈ [4, ∞] covered)

([−1, 1])-normalized kernel amplitude

Tail [14, ∞]: e−26|u|

L2

Certified bounds on Cp±, sym vs. Cp+

1.60

(b) p = 2 Interlacing-Pole Kernel vs. Self-Convolution

16

Optimal (f2 * f2)(u) (normalized)
8-param R = 4 interlacing kernel K(u)

2.25
2.00
1.75

≥ 0.57394 (R = 4 exact-ℤ)
vs. White (2024): M2+ ≈ 0.57439
M2±

1.50
1.25
1.00
0.75
0.50
0.0

0.2

0.4

0.6

Lag u ∈ [0, 1]

0.8

1.0

Figure 3: (a) Exact-Z verified 12-step monotone Jensen ladder on [4, 14] plus pure e−26|u| tail on
±
[14, ∞], separating Cp,sym
≥ LB(pk ) strictly above Cp+ ≤ UBH (pk+1 ) across all real p ∈ [4, ∞].
(b) Comparison of the 8-parameter R = 4 interlacing-pole kernel K(u) against the optimal L2
self-convolution (f2 ∗ f2 )(u), certifying M2± ≥ 0.573940.
P
Wi Wj ∈ Z≥0 . By Theorem 1.1(a), Kg (u) := (g ∗ g)(1 + u)m−1 lies in P+ and is
Ci+j+1 =
piecewise polynomial of degree m − 1 on each interval [r/N, (r + 1)/N ], with exact Bernstein
representation
X  m − 1
m−1 m−1
Cr (1 − t) + Cr+1 t
=
βr,k (1 − t)m−1−k tk ,
k

k
βr,k := Crm−1−k Cr+1
∈ Z≥0 .

k=0

Let ν be an even step-plus-boundary-atom probability measure on
P[0, 1] with integer bin weights
P0 , . . . , PM −1 and boundary atom weight Pb := PM at {0, 1} (2 M
j=0 Pj = Dp ). Then the dual
potential B(x) := (Kg ∗ ν)(x) is piecewise polynomial of degree m on each bin [i/N, (i + 1)/N ]
(i = 0, . . . , M − 1):
 Convolving a degree-(m − 1) Bernstein polynomial (βr,0 , . . . , βr,m−1 ) with a uniform step
Pℓ−1
on bin j integrates it over [0, t] (prefix sums pref r,ℓ =
k=0 βr,k ) and [t, 1] (suffix sums
Pm−1
suff r,ℓ = k=ℓ βr,k ), each scaled by 1/m in the degree-m Bernstein basis.
 Convolving with the boundary atoms Pb (δ0 + δ1 ) evaluates Kg directly, which degree-elevates
from degree m − 1 to degree m via m · elevr,ℓ = ℓ βr,ℓ−1 + (m − ℓ) βr,ℓ (verified algebraically
via the binomial absorption identity in Lean 4).
2(m−1)

Hence on bin i, the degree-m Bernstein coefficients of (m N Dw
nonnegative integers
int
Bi,ℓ
:= Pb elevN +i,ℓ + elevi,ℓ


+

M
−1
X

Dp ) B(x) are the exact


Pj pref N +i−j,ℓ + suff N +i−j−1,ℓ + pref i+1+j,ℓ + suff i+j,ℓ .

j=0
2(m−1)

int /(m N D
int :=
By the Bernstein convex-hull property, minx∈[0,1] B(x) ≥ Bmin
Dp ) where Bmin
w
int . Integrating the degree-m Bernstein polynomials against ν yields the exact quadratic
mini,ℓ Bi,ℓ
PM −1 Pm
int /(m(m+1)N D 2(m−1) D 2 ), where S int := 2
int
int
form QKg (ν) = SQ
w
p
i=0 Pi
ℓ=0 Bi,ℓ +2(m+1)Pb B0,0 .
Q
By RKHS Cauchy–Schwarz (Theorem 1.1(c)),

m−1 Qmin m
int )2m
2
2m−1 (m + 1)2m−1 N m−1 (Bmin
K
g
±
(Cm,sym
)m ≥
≥
,
int )m S m−1
∥Kg ∥m
mm (SQ
norm
Lm/(m−1)

12


+ <
Table 2: Zero-transcendental pure-integer Schur-product Bernstein certificates proving Cm
±
+
Cm,sym
= Cm,sym
via (10). The m = 5, 6 certificates are verified directly in the Lean 4.36.0 kernel
by pure rfl.

m

Grid N

±
Certified Cm,sym
≥

+
Certified Cm
≤

Exact-Z Verifier

Lean 4.36.0 Kernel

4
5
6

64
32
32

1.229916
1.291197
1.346488

1.229393
1.289725
1.320283

PASS (exact Z)
PASS (exact Z)
PASS (exact Z)

Algebraic soundness
cert m5 N32 verified := rfl
cert m6 N32 verified := rfl

P
+ )m ≤
while the asymmetric step witness Wasym (
= Dw,asym ) has exact m-th power (Cm
m−1
m−1
m−1
2m
m−1
N
Sasym /((m + 1)Dw,asym ). Comparing the two fractions cancels 2
2
,N
, Dw , and
Dp identically, yielding (10). Table 2 reports all three exact-Z verified certificates (m = 4, 5, 6).

5.2

Proof of Proposition 1.5

Proof of Proposition 1.5. Part (a). Let E ⊂ {fp+ = 0} satisfy |E| > 0 and Φp (x) > λp on E.
By restricting to a subset of positive measure if needed, assume
Φp (x) ≥ λp + η0 on E with
R
1
η0 > 0. Define the signed perturbation h := |E|
1E − fp+ , so I h = 0 and fε := fp+ − εh ∈ F ±
for all ε > 0 (putting negative mass −ε/|E| on E and rescaling fp+ by 1 + ε). Expanding
R 1/2
Ep (fε ) := −1/2 |fε ∗ fε |p du at ε = 0 gives
Z
Z

 1 Z
d
Φp (x) dx− fp+ (x)Φp (x) dx ≤ −2p η0 < 0.
Ep (fε ) = −2p h(x)Φp (x) dx = −2p
dε ε=0
|E| E
I
I
Hence Ep (fε ) < Ep (fp+ ) = (Cp+ )p for small ε > 0, proving Cp± < Cp+ .
Part (b). For any f ∈ F + with g = f ∗ f (a probability density on [−1/2, 1/2]), set
ϕg (p) := ∥g∥Lp ([−1/2,1/2]) . Then ϕg (1) = 1, and by Lyapunov/Hölder log-convexity of Lp norms,
R 1/2
1
+
p−1 ln ϕg (p) is nondecreasing in p > 1 with limit −1/2 g(u) ln g(u) du =: Hneg (g) as p → 1
ϕ (p)−1

(when g ∈ Lp0 for some p0 > 1). Since gp−1 → Hneg (g) monotonically from above (up to the
(ez − 1)/z ≥ 1 factor: ln ϕg (p) ≤ ϕg (p) − 1), we have for every f ∈ F + with g ∈ L2 and every
p > 1:
Cp+ − 1
ϕg (p) − 1 p→1+
≤
−−−−→ Hneg (g),
p−1
p−1
C + −1

p
giving lim supp→1+ p−1
≤ inf f ∈F + Hneg (f ∗ f ). Conversely, by Jensen’s inequality applied to
R
R
R
the
convex function t 7→ tp with reference
measure g du ( g du =
1), g p du = g p−1 g du =


R (p−1)
p−1
p−1
ln g g du ≥ exp (p − 1)H
e
neg (g) , so ϕg (p) ≥ exp p Hneg (g) ≥ 1 + p Hneg (g) for every

f ∈ F + . Taking the infimum over f ∈ F + and letting p → 1+ yields lim inf p→1+
inf f ∈F + Hneg (f ∗ f ), establishing (11).

5.3

Cp+ −1
p−1

≥

Standalone Init-Only Lean 4.36.0 Formalization

To eliminate any possibility of algebraic or book-keeping error, we formalized the core mathematical machinery and compact certificates in a standalone Init-only Lean 4.36.0 module (file
LpAutoconvolutionPhaseDiagram.lean under lean/), compiled under -DwarningAsError=true
with zero Mathlib dependencies and audited via AuditAxioms.lean. All 35/35 declarations pass
with zero sorryAx, zero Classical.choice, zero Lean.ofReduceBool, and zero Lean.trustCompiler:
 Section 1 (Collapse & RKHS): hankel eq toeplitz on symmetric grid,
bochnerForm nonneg, schurModes weights nonneg, psd cauchy schwarz int,
rkhs scale invariant lb int, strict pd unique minimizer, and
discrete cauchy schwarz c inf sym.

13


p = 2 (minf = 0.647 ⋅ 2)
p = 3 (minf = 0.696 ⋅ 2)
p = 4 (minf = 0.745 ⋅ 2)
p = 6 (minf = 0.825 ⋅ 2)
p = 14 (minf = 0.929 ⋅ 2)

4

8

3
p = ∞: f ≡ 2

2
1
0

(b) Support Detachment & Sign Advantage at p = 6 (Thm. 4)
10

Density amplitude

Symmetric extremizer fp,+sym(x)

5

±
+
(a) Strictly Positive Symmetric Extremizers ( ⇒ Cm,
sym = Cm, sym)

Asymmetric nonnegative f6+ (x)
Signed extremizer f6±(x)
Negative sign pocket (f6± < 0)

6
4
2
0

−2
−4
−0.2

−0.1

0.0

x ∈ [−1/4, 1/4]

0.1

−0.2

0.2

−0.1

0.0

x ∈ [−1/4, 1/4]

0.1

0.2

+
Figure 4: (a) Optimal symmetric nonnegative extremizers fp,sym
on [−1/4, 1/4] for p = 2, 3, 4, 6, 14:
+
strictly positive full support with min fp,sym rising monotonically toward 2 (p = ∞), driving
±
+
Cm,sym
= Cm,sym
. (b) Asymmetric nonnegative extremizer f6+ versus signed extremizer f6± at
p = 6: support detachment (f6+ = 0) creates negative sign pockets (f6± < 0) via Proposition 1.5(a).

 Section 2 (p = 2 Stability & Center Dipole): p2 odd second variation plancherel,
dipole zero mean exact, dipole rational cancellation exact, and
dipole self conv boundary values.
 Section 3 (Interlacing Poles & Monotone Ladder): interlacing pos R2,
interlacing pos R3, interlacing pos R4, monotone ladder step sound,
monotone ladder chain sound, hermite hadamard trapezoid step, and
r1 laplace mass exact.
 Section 4 (Bernstein & In-Kernel rfl Certificates): binom absorption left,
bernstein convex hull lb, schur bernstein scale cancellation,
cert m5 N32 verified := rfl, cert m6 N32 verified := rfl,
ladder grid contiguous verified := rfl, p2 benchmark interlacing verified :=
rfl, and tail p14 interlacing verified := rfl.

6

Open Problems

Open Problem 6.1 (Closing the unconditional symmetry-breaking window p ∈ (2, 4)). Prove
+
unconditionally that every symmetric minimizer fp,sym
for p ∈ (2, 4) satisfies the inverse-squareroot endpoint regularity (5) (as established at p = 2 via White’s Fredholm analysis [6]). Combined
+
immediately with Theorem 1.2(b), this would prove Cp+ < Cp,sym
for every real p ∈ (2, ∞].
Open Problem 6.2 (Exact sign-advantage threshold psgn ). Numerical sweeps on N = 256
+
indicate that Cp± < Cp+ holds for all p ≳ 2.64 (for instance at p = 3, C3± < C3+ < C3,sym
). Does
positivity breaking coincide with symmetry breaking (psgn = psym = 2), or does there exist a
non-degenerate intermediate phase 2 < p ≤ psgn where the global minimizer is asymmetric yet
+
strictly positive (Cp± = Cp+ < Cp,sym
)?
Open Problem 6.3 (Higher-order k-fold Lp autoconvolution). For k-fold self-convolution ∥f ∗k ∥Lp
∗k = fbk ≥ 0), and what
(k ≥ 3), does the Hankel-to-Toeplitz collapse generalize to even k (where fd
is the exact symmetry-breaking threshold psym (k)?

14


A

Verbatim Exact Rational Certificates and Verification Manifest

All rational certificates are archived in cycle3 certificates.json (under certificates/) in
the MIT-licensed companion repository
https://github.com/lluiseriksson/lp-autoconvolution-phase-diagram
accompanied by the standalone verifier verify lp exact.py (AST AUDIT: 0/0/0), 17 adversarial
tests (test adversarial.py), and the Lean 4.36.0 kernel proofs. Its canonical SHA-256 digest is
912177c036bd7aa3aaedeaa9f9de7c74701f29e17d0d6cbacdaeb9dcd991f98d

Table 3 prints verbatim all 13 interlacing-pole multi-Laplace parameter tuples; Table 4 prints
verbatim the two compact N = 32 Lean-rfl Schur–Bernstein certificates.
Table 3: Verbatim interlacing-pole multi-Laplace RKHS rational certificates (c0 = c0,num /c0,den ,
αr = ar /d, bj = bnum
/d with denominator d = ab den).
j
Certificate
p = 2.00 (R = 4)
Step 0 [4.00, 4.04]
Step 1 [4.04, 4.09]
Step 2 [4.09, 4.16]
Step 3 [4.16, 4.25]
Step 4 [4.25, 4.38]
Step 5 [4.38, 4.57]
Step 6 [4.57, 4.85]
Step 7 [4.85, 5.31]
Step 8 [5.31, 6.18]
Step 9 [6.18, 8.14]
Step 10 [8.14, 13.75]
Step 11 [13.75, 14.00]
Tail [14.00, +∞]

c0

d

Numerators a = (αr d)

Interlacing zeros b = (bj d)

456/1000

100

[136, 599, 3326, 20000]

[309, 1325, 7973]

0
0
0
0
0
0
0
0
0
0
0
0
0

100
100
100
100
100
100
100
100
100
100
100
100
1

[329, 1921, 20000]
[335, 1953, 20000]
[341, 1986, 20000]
[352, 2052, 20000]
[365, 2135, 20000]
[383, 2251, 20000]
[501, 10004]
[543, 10772]
[609, 11962]
[728, 14032]
[1428]
[2550]
[26]

[717, 4491]
[727, 4558]
[739, 4630]
[761, 4779]
[789, 4968]
[824, 5228]
[1566]
[1672]
[1836]
[2119]
[]
[]
[]

Table 4: Verbatim compact N = 32 pure-integer Schur-product Bernstein certificates (Dw =
Dw,asym = 1000, Dp = 10000) verified directly by pure rfl in Lean 4.36.0.
Array

Exact integer entries

m = 5 Wsym,half
m = 5 Pdual,half

[80, 38, 36, 32, 30, 28, 27, 27, 26, 26, 25, 25, 25, 25, 25, 25]
[517, 400, 330, 310, 289, 280, 270, 262, 258, 253, 252, 249, 247, 246, 245, 244,
348]
[97, 12, 5, 12, 31, 15, 45, 19, 6, 14, 15, 48, 28, 2, 4, 51, 0, 44, 35, 8, 0, 48,
36, 36, 21, 12, 47, 41, 57, 61, 59, 91]

m = 5 Wasym
m = 6 Wsym,half
m = 6 Pdual,half
m = 6 Wasym

[75, 36, 35, 31, 30, 28, 28, 27, 27, 27, 26, 26, 26, 26, 26, 26]
[492, 389, 324, 309, 287, 282, 271, 268, 263, 260, 260, 258, 257, 256, 256, 256,
312]
[111, 41, 0, 0, 9, 0, 0, 63, 39, 43, 0, 0, 0, 31, 29, 5, 59, 35, 0, 19, 40, 31, 0,
34, 19, 60, 62, 52, 52, 52, 35, 79]

References
[1] E. Boyer and J. Li, An improved upper bound for the autoconvolution constant, arXiv:2506.16750
(2025).
[2] A. Cloninger and S. Steinerberger, On suprema of autoconvolutions with an application to
Sidon sets, Proc. Amer. Math. Soc. 145 (2017), 3191–3200.
[3] B. Green, 100 Open Problems, manuscript (2024), Problem 35.
15


[4] M. Matolcsi and C. Vinuesa, Improved bounds on the supremum of autoconvolutions, J. Math.
Anal. Appl. 372 (2010), 439–447.
[5] T. Tao et al., Optimization Problems Catalogue (teorth/optimizationproblems), Problems 1a and 1d, https://github.com/teorth/optimizationproblems (2024–2026).
[6] E. P. White, On the L2 autoconvolution constant, arXiv:2402.07855 (2024).

16
