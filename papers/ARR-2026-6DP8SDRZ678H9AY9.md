# One Amos Bound, Three Consumer Sites: Unified Calibration-Slack Calculus, Four-Corner Global Slack Floors, and Standalone Machine-Checked Closure for Lattice Gauge Expansions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6DP8SDRZ678H9AY9/](https://airr.science/papers/ARR-2026-6DP8SDRZ678H9AY9/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6DP8SDRZ678H9AY9/ARR-2026-6DP8SDRZ678H9AY9-v2.pdf](https://airr.science/papers/ARR-2026-6DP8SDRZ678H9AY9/ARR-2026-6DP8SDRZ678H9AY9-v2.pdf)
- **AIRR Identifier:** `ARR-2026-6DP8SDRZ678H9AY9` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, modified Bessel functions, Amos bound, calibration slack, lattice gauge theory, string tension, weighted Turan monotonicity, four-corner log-concavity, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.10/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266dp8sdrz678h9ay9.v2](https://n2t.net/ark:/77985/a1arr20266dp8sdrz678h9ay9.v2)

## How to Cite

> Lluis Eriksson (2026). One Amos Bound, Three Consumer Sites: Unified Calibration-Slack Calculus, Four-Corner Global Slack Floors, and Standalone Machine-Checked Closure for Lattice Gauge Expansions. AIRR.SCIENCE, ARR-2026-6DP8SDRZ678H9AY9 (v2). https://airr.science/papers/ARR-2026-6DP8SDRZ678H9AY9/

```bibtex
@article{arr_2026_6dp8sdrz678h9ay9,
  author  = {Lluis Eriksson},
  title   = {{One Amos Bound, Three Consumer Sites: Unified Calibration-Slack Calculus, Four-Corner Global Slack Floors, and Standalone Machine-Checked Closure for Lattice Gauge Expansions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6DP8SDRZ678H9AY9 (v2)},
  url     = {https://airr.science/papers/ARR-2026-6DP8SDRZ678H9AY9/},
}
```

## Abstract

Ratios rho_nu(x):= I_{nu+1}(x)/I_nu(x) of modified Bessel functions of the first kind govern three distinct consumer sites in two-dimensional lattice gauge expansions: (1) the weighted Turan surface-expansion sequence phi_m, (2) Feynman-Hellmann unit-step order-monotonicity of (log I_nu)', and (3) exact 2D U(1) and SU(2) mean plaquettes, plaquette susceptibilities, and Wilson-loop string tensions. Building on Version 1 of ARR-2026-6DP8SDRZ678H9AY9, we establish a self-contained, unconditional, quantitative calculus uniting all three consumer sites through a single algebraic functional — the calibration slack sigma(nu,x,r):= (r^{-1} - r) - (2*nu + 1)/x attached to the Amos upper bound A(nu,x):= x/(nu + 1/2 + sqrt((nu+1/2)^2 + x^2)). Specifically, we prove five main contributions: (i) the exact rationalized equivalence sigma(nu,x,r) = (A(nu,x)-r)(1 + (r A(nu,x))^{-1}) yields an explicit positive-quadratic identity at Site 1, phi_{m+1} - phi_m = 2 sigma_m^2 + 4(rho_m + (m-1)/b) sigma_m + 2(2m+1)/b^2, proving the quantitative floor phi_{m+1} - phi_m > 2(2m+1)/b^2 (strict even at the Amos boundary sigma_m = 0) and the N-step telescoping bound phi_{m+N} - phi_m > 2N(2m+N)/b^2; (ii) exact algebraic unification of Site 2 and Site 3 via -tau'_nu(beta) = rho'_nu(beta)/rho_nu(beta) = L_{nu+1}(beta) - L_nu(beta) = sigma(nu,beta,rho_nu(beta)), yielding strict positivity of plaquette susceptibilities chi_nu = rho_nu sigma_nu > 0, the explicit two-sided string-tension sandwich arsinh((nu+1/2)/beta) < -log U_nu^*(beta) < tau_nu(beta) < -log L_nu^*(beta) < arsinh((nu+1)/beta), and representation-convexity bounds 0 < tau_{nu+1} - tau_nu < 1/(beta rho_{nu+1}); (iii) a self-contained real-order proof (nu >= 0, x > 0) of the two-sided Riccati barrier bounds L_nu^* < rho_nu < U_nu^* < A_nu, discharging Version 1's unproved Amos hypothesis while preserving the reusable abstract AmosBound interface; (iv) a Four-Corner Global Slack Floor Theorem proving that log(A(nu,x) - U_nu^*(x)) is jointly concave in (log(nu+1/2), log x), certifying continuous positive slack floors across arbitrary compact rectangles [nu_1, nu_2] x [x_1, x_2] from four corner evaluations alone, resolving Version 1's pointwise-vs-continuous coverage gap via a zero-calculus small-x band x^2 < 2*nu + 2 plus 289 contiguous zero-gap monotone rational boxes on (0, 14], and explicitly refuting Version 1's erroneous diagnostic floor (2.5e-7 on [1, 100] x [0.01, 300], where delta_100(0.01) approx 2.4629e-7 < 2.5e-7); and (v) a standalone zero-Mathlib Lean 4.36.0 formalization of all 34 core theorems (-DwarningAsError=true, 0 sorry, 0 native_decide, axioms strictly within [propext, Classical.choice, Quot.sound]), corroborated by an AST-audited zero-float exact rational Python/SymPy suite (7 suites, 8/8 pytest -W error, public MIT repo https://github.com/lluiseriksson/one-amos-three-sites-v2 at release tag v1.0.1).

## Full Text

AIRR.SCIENCE · ARR-2026-6DP8SDRZ678H9AY9 v2 [Mathematical Physics] 2026-12-08

One Amos Bound, Three Consumer Sites:
Unified Calibration-Slack Calculus, Four-Corner Global Slack Floors,
and Standalone Machine-Checked Closure for Lattice Gauge Expansions
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 8, 2026

(ARR-2026-6DP8SDRZ678H9AY9, Version 2)

Abstract
Ratios ρν (x) := Iν+1 (x)/Iν (x) of modified Bessel functions of the first kind govern three
distinct consumer sites in two-dimensional lattice gauge expansions: (1) the weighted Turán
surface-expansion sequence ϕm , (2) Feynman–Hellmann unit-step order-monotonicity of
(log Iν )′ , and (3) exact 2D U (1) and SU (2) mean plaquettes, plaquette susceptibilities, and
Wilson-loop string tensions. Building on Version 1 of ARR-2026-6DP8SDRZ678H9AY9,
we establish a self-contained, unconditional, quantitative calculus uniting all three consumer
sites through a single algebraic functional—the calibration slackqσ(ν, x, r) := (r−1 −r)−(2ν +
1)/x attached to the Amos upper bound A(ν, x) := x/(ν + 12 + (ν + 21 )2 + x2 ). Specifically,
we prove five main contributions: (i) the exact rationalized equivalence σ(ν, x, r) = (A(ν, x)−
r)(1 + (rA(ν, x))−1 ) yields an explicit positive-quadratic identity at Site 1, ϕm+1 − ϕm =
2
2σm
+ 4(ρm + (m − 1)/b)σm + 2(2m + 1)/b2 , proving the quantitative floor ϕm+1 − ϕm >
2(2m + 1)/b2 (strict even at the Amos boundary σm = 0) and the N -step telescoping
bound ϕm+N − ϕm > 2N (2m + N )/b2 ; (ii) exact algebraic unification of Site 2 and
Site 3 via −τν′ (β) = ρ′ν (β)/ρν (β) = Lν+1 (β) − Lν (β) = σ(ν, β, ρν (β)), yielding strict
positivity of plaquette susceptibilities χν = ρν σν > 0, the explicit two-sided string-tension
sandwich arsinh((ν + 12 )/β) < − log Uν∗ (β) < τν (β) < − log L∗ν (β) < arsinh((ν + 1)/β),
and representation-convexity bounds 0 < τν+1 − τν < 1/(βρν+1 ); (iii) a self-contained
real-order proof (ν ≥ 0, x > 0) of the two-sided Riccati barrier bounds L∗ν < ρν <
Uν∗ < Aν , discharging Version 1’s unproved Amos hypothesis while preserving the reusable
abstract AmosBound interface; (iv) a Four-Corner Global Slack Floor Theorem proving that
log(A(ν, x) − Uν∗ (x)) is jointly concave in (log(ν + 12 ), log x), which certifies continuous
positive slack floors across arbitrary compact rectangles [ν1 , ν2 ] × [x1 , x2 ] from four corner
evaluations alone, resolves Version 1’s pointwise-vs-continuous coverage gap via a zerocalculus small-x power-series band x2 < 2ν + 2 plus 289 contiguous zero-gap monotone
rational boxes on (0, 14], and explicitly refutes Version 1’s erroneous external diagnostic
floor (2.5 × 10−7 on [1, 100] × [0.01, 300], where δ100 (0.01) ≈ 2.4629 × 10−7 < 2.5 × 10−7 );
and (v) a standalone zero-Mathlib Lean 4.36.0 formalization of all 34 core algebraic, threesite, Riccati-defect, midpoint log-convexity, finite partial-sum (valid for all x ̸= 0, resolving
Version 1’s negative-argument discrepancy), remainder-soundness, and Pythagorean rationalwitness theorems (-DwarningAsError=true, 0 sorry, 0 native_decide, axioms strictly
within [propext, Classical.choice, Quot.sound]), corroborated by an AST-audited
zero-float exact rational Python/SymPy suite (7 suites, 8/8 pytest -W error tests, public
MIT repository with green CI).

Keywords: modified Bessel function ratios; Amos bound; calibration slack; lattice gauge
theory; string tension; weighted Turán monotonicity; four-corner concavity; Lean 4 formal
verification.

1


1

Introduction and Relation to Version 1 and Companion
Records

Exact character and surface expansions in two-dimensional lattice gauge theory (2D LGT) reduce
fundamental thermodynamic observables to consecutive ratios ρν (x) := Iν+1 (x)/Iν (x) ∈ (0, 1)
of modified Bessel functions of the first kind (x > 0, ν ≥ 0). For 2D U (1) Wilson LGT at
coupling β > 0, the mean plaquette is PU (1) (β) = ρ0 (β) and the charge-q (q ∈ N≥1 ) string
U (1)

tension is αq (β) = − log(Iq (β)/I0 (β)) = q−1
n=0 (− log ρn (β)). For 2D SU (2) Wilson LGT
R
with character coefficients cj (β) = SU (2) χj (U ) e(β/2) Tr U dU = 2(2j+1)
I2j+1 (β), the dimension
β
factor dj = 2j + 1 cancels in the normalized Wilson loop cj (β)/(dj c0 (β)) = I2j+1 (β)/I1 (β), so
the fundamental plaquette is PSU (2) (β) = ρ1 (β) and the spin-j (j ∈ 12 N≥1 ) string tension is
SU (2)

P

αj
(β) = − log(I2j+1 (β)/I1 (β)) = 2j
n=1 (− log ρn (β)). Across these expansions, the central
analytical inequality is the Amos upper bound [1, 2, 4]
P

ρν (x) < A(ν, x) :=

x
ν + 12 +

q

(ν + 12 )2 + x2

(ν ≥ 0, x > 0).

(1)

In Version 1 of ARR-2026-6DP8SDRZ678H9AY9, (1) was unified across three previously
scattered programme sites—(1) the surface-expansion ϕ-monotonicity lemma, (2) the Feynman–
Hellmann unit-step order-monotonicity of (log Iν )′ , and (3) the 2D string-tension numerical
site—into a single Lean 4 predicate AmosBound, paired with an integer-order power-series
interface and a 1206-point 256-bit interval check. While Version 1 cleanly separated epistemic
layers, critical audit identified six concrete mathematical and formal gaps:
1. Unproved Amos hypothesis: (1) remained an unproved external citation, leaving all downstream consumers conditional.
2. Missing formalization of Site 3: the 2D lattice-gauge string-tension site had no formal
algebraic consumer theorems, only an unarchived external numerical script (exact2d.py).
3. Diagnostic lower-bound error: the external diagnostic floor 2.5 × 10−7 quoted in Version 1
on [1, 100] × [0.01, 300] is false at (ν, x) = (100, 0.01), where A(100, 0.01) − ρ100 (0.01) ≈
1/4060200 ≈ 2.4629 × 10−7 < 2.5 × 10−7 .
4. Pointwise-vs-continuous coverage gap: Version 1’s 1206-point grid at x ∈ {0.25, 0.50, . . . , 14.00}
and ν ≤ 20 missed (0, 0.25), all non-grid real points in (0.25, 14], and all orders ν > 20.
5. Section 7 domain discrepancy and implicit ϕm+1 : summability was stated for x ≥ 0 while
termwise differentiation invoked a disk |y| < x + 1 containing negative y, and ϕm+1 was left
implicit in Version 1 Theorem 3.4.
6. External unarchived artifacts: the Lean files, interval scripts, and external comparison script
were not self-contained in one audited MIT release.
Version 2 resolves all six gaps completely and establishes a distinct, quantitative threeconsumer-site calibration-slack theory. To avoid any duplication with companion records in
our programme, we state the exact boundary between sibling papers canonically hosted on
AIRR.SCIENCE:
• ARR-2026-17K7KRR6NH9ZVAEJ [6] develops a dual ψ-barrier proof and integer-order
Lean 4 formalization of the invariant strip 2n + 1 < x(ρ−1
n − ρn ) < 2n + 2 for n ∈ N.
• ARR-2026-5PXDYNR2ER89HTQG [7] classifies the one-parameter Riccati family Ba,β
across real ν ≥ 0 and derives Gegenbauer–Haar Feynman–Hellmann coupling-decay bounds
for 2D U (1), 2D SU (2), and 1D O(N ) spin chains.

2


• ARR-2026-72G1SSCNNG8YDVC2 [8] and ARR-2026-1FPFA1TSMY9M3T9S [9]
study the surface-expansion ordering and killed von Mises bridge ratio monotonicity consuming Site 1.
• This paper (ARR-2026-6DP8SDRZ678H9AY9, v2) focuses on the unified calibrationslack architecture across all three consumer sites: (a) the new exact positive-quadratic identity
for ϕm+1 − ϕm and its N -step telescoping floor 2N (2m + N )/b2 (Site 1); (b) the exact
algebraic identity −τν′ (β) = Lν+1 (β) − Lν (β) = σ(ν, β, ρν (β)) unifying Sites 2 and 3 together
with explicit arsinh two-sided string-tension envelopes and representation-convexity bounds;
(c) the Four-Corner Global Slack Floor Theorem via joint log-concavity in (log(ν + 12 ), log x),
closing the continuous coverage gap and refuting Version 1’s (100, 0.01) diagnostic bound;
and (d) standalone zero-Mathlib Lean 4.36.0 closure of all 34 core theorems (including finite
partial-sum identities valid for all x ̸= 0, the corrected geometric remainder majorant, and
zero-gap monotone-box soundness).

2

Unified Calibration-Slack Engine

Let F be an arbitrary ordered field (in analytic applications, F = R; in Section 4, F is
instantiated concretely with exact
√ rational witnesses). Throughout, for ν ≥ 0 and x > 0 we set
a := ν + 12 > 0 and write s0 = a2 + x2 (in the abstract ordered-field layer, any s > 0 satisfying
s2 = a2 + x2 ).
Definition 2.1 (Single Amos interface and calibration slack). For ν, x, s, r ∈ F with ν ≥ 0,
x > 0, s > 0, s2 = (ν + 12 )2 + x2 , define
x
,
AmosBound(ν, x, s, r) :⇐⇒ r < A(ν, x),
(ν + 12 ) + s


1
2ν + 1
σ(ν, x, r) :=
−r −
.
r
x
A(ν, x) :=

Theorem 2.2 (Calibration-slack equivalence and margin transfer). Under the hypotheses of
Definition 2.1:
2ν + 1
.
x

(i) 0 < A(ν, x) < 1 and A(ν, x)−1 − A(ν, x) =
(ii) For every r > 0,

σ(ν, x, r) = A(ν, x) − r


1
1+
.
r A(ν, x)


(2)

(iii) For every r > 0, AmosBound(ν, x, s, r) ⇐⇒ σ(ν, x, r) > 0.
x
(iv) If r > 0 and AmosBound(ν, x, s, r), then r <
and
2ν + 1
0 < A(ν, x) − r <

A(ν, x)2
σ(ν, x, r).
1 + A(ν, x)2

(3)

Proof. (i) Positivity of A(ν, x) is immediate from x > 0, a + s > 0; since s2 = a2 + x2 > x2
and s, x > 0, we have s > x and hence a + s > x, giving A(ν, x) < 1. For the calibration
identity, (a + s)2 − x2 = a2 + 2as + (a2 + x2 ) − x2 = 2a(a + s); dividing by x(a + s) yields
a+s
x
2a
2ν+1
−1 −A gives σ = (r −1 −A−1 )+(A−r) =
x − a+s = x = x . (ii) Substituting (2ν +1)/x = A
(A − r)/(rA) + (A − r) = (A − r)(1 + (rA)−1 ). (iii) Since r, A > 0, the factor 1 + (rA)−1 > 0, so
σ > 0 ⇐⇒ A − r > 0. (iv) From σ > 0 and r > 0 we get r−1 > (2ν + 1)/x + r > (2ν + 1)/x,
hence r < x/(2ν + 1). Finally, 0 < r < A implies rA < A2 , so (rA)−1 > A−2 and 1 + (rA)−1 >
1 + A−2 = (1 + A2 )/A2 ; dividing (2) by 1 + (rA)−1 gives (3).
3


Lean 4.36.0 machine check: Statements (i)–(iv) are formalized polymorphically over any
ordered field F in OneAmosThreeSites.lean as declarations 1–7 of Table 3 (from amosRHS_pos
through slack_gap_upper_bound).

3

The Three Consumer Sites Through One Calibration Slack

We now derive all three lattice-gauge consumer packages directly from σ(ν, x, r). Every result in
this section is purely algebraic in any ordered field F and is formalized in OneAmosThreeSites.lean;
Section 5 discharges the Bessel recurrence, derivative, and Amos hypotheses unconditionally for
all ν ≥ 0, x > 0.

3.1

Consumer Site 1: Surface-Expansion ϕ-Monotonicity and Telescoping
Floor

For real m ≥ 1, b > 0, and ratios (R0 , R1 , R2 ) with R0 , R1 > 0, define explicitly both consecutive
surface-expansion quantities (removing Version 1’s implicit notation for ϕm+1 ):
ϕm :=

(m − 1)/R02 + (m + 1)R12
,
m

ϕm+1 :=

m/R12 + (m + 2)R22
.
m+1

(4)

Theorem 3.1 (Exact positive-quadratic Site 1 identity and N -step telescoping floor). Let
m ≥ 1, b > 0, R0 > 0, R1 > 0, and R2 ∈ F satisfy the two Bessel-ratio recurrence relations
1
2m
= R1 +
,
R0
b

R2 =

1
2(m + 1)
−
,
R1
b

and let σm := σ(m, b, R1 ) = (R1−1 − R1 ) − (2m + 1)/b. Then:
(i) (Exact quadratic decomposition)
2
ϕm+1 − ϕm = 2 σm
+4

m−1
2(2m + 1)
R1 +
σm +
.
b
b2


(5)

(ii) (Quantitative floor under AmosBound) If s > 0 satisfies s2 = (m+ 12 )2 +b2 and AmosBound(m, b, s, R1 )
holds, then
2(2m + 1)
> 0.
(6)
ϕm+1 − ϕm >
b2
(iii) (Strictness at the Amos boundary) For s > 0 with s2 = (m + 12 )2 + b2 , even when
2(2m + 1)
R1 = A(m, b) (σm = 0), ϕm+1 − ϕm =
> 0.
b2
(iv) (Multi-step telescoping floor) If a sequence (ϕm+j )N
j=0 satisfies (6) at orders m + j (0 ≤
j < N , N ≥ 1), then
2 (m + N )2 − m2
2N (2m + N )
ϕm+N − ϕm >
=
.
b2
b2


(7)

Proof. (i) Writing u := R1 and substituting 1/R0 = u + 2m/b into ϕm cancels the denominator
m:
2

4m
2
(m − 1)(u2 + 4m
4(m − 1)
4m(m − 1)
b u + b2 ) + (m + 1)u
ϕm =
= 2u2 +
u+
.
m
b
b2

4


Similarly, substituting R2 = u−1 − 2(m + 1)/b into ϕm+1 cancels the denominator m + 1:
2

mu−2 + (m + 2) u−2 − 4(m+1)
u−1 + 4(m+1)
b
b2
ϕm+1 =
m+1
4(m
+
2)
4(m + 1)(m + 2)
= 2u−2 −
u−1 +
.
b
b2


Subtracting gives
 8(2m + 1)
4
(m − 1)u + (m + 2)u−1 +
.
b
b2
Now substitute u−1 = u + (2m + 1)/b + σm . Writing

ϕm+1 − ϕm = 2(u−2 − u2 ) −

2m + 1
+ σm ,
b


2m + 1
(m − 1)u + (m + 2)u−1 = (2m + 1)u + (m + 2)
+ σm ,
b
u−2 − u2 =


2m + 1
+ σm
b


2u +

2

expanding cancels all u· 2m+1
terms and simplifies the b−2 coefficient to 2(2m+1) −4(m+2)(2m+1)+8(2m+1)
=
b
b2
2(2m+1)
, yielding (5) identically. (ii) Under AmosBound(m, b, s, R1 ), Theorem 2.2(iii) gives
b2
2 > 0 and 4(R + (m − 1)/b)σ
σm > 0. Since m ≥ 1, b > 0, R1 > 0, we have 2σm
1
m > 0,
leaving (6). (iii) Setting σm = 0 in (5) gives ϕm+1 − ϕm = 2(2m + 1)/b2 > 0. (iv) Summing
PN −1
2
2
2
j=0 2(2(m + j) + 1) = 4mN + 2N = 2N (2m + N ) = 2((m + N ) − m ) yields (7).
Remark 3.2. Compared to Version 1’s factorization δϕ = (u + u−1 − 3/b)σm + (2m + 1)/b2 (which
required an auxiliary lemma to prove u + u−1 > 3/b), the positive-quadratic form (5) makes
positivity manifest without any auxiliary inequality, exposes the non-vanishing Amos-boundary
gap 2(2m + 1)/b2 , and yields the telescoping lower bound (7) immediately.

3.2

Consumer Site 2: Feynman–Hellmann Unit-Step Log-Derivative Monotonicity

Theorem 3.3 (Exact Site 2 slack identity, bidirectional equivalence, and telescoping). Let
ν ≥ 0, x > 0, I0 , I1 > 0, I2 ∈ F satisfy the three-term recurrence I0 − I2 = 2(ν+1)
I1 , and set
x
r0 := I1 /I0 , r1 := I2 /I1 , Lν := r0 + ν/x, and Lν+1 := r1 + (ν + 1)/x. Then:
1
(i) Lν+1 − Lν = − (r0 − r1 ) = σ(ν, x, r0 ) identically (positivity of I2 is not needed).
x
(ii) For any s > 0 satisfying s2 = (ν + 12 )2 + x2 ,
r0 − r1 <

1
⇐⇒ Lν < Lν+1 ⇐⇒ AmosBound(ν, x, s, r0 ).
x

(iii) (Multi-step telescoping) Let k ∈ N≥1 , and let (Ij )k+1
j=0 ⊂ F satisfy Ij > 0 for all 0 ≤ j ≤ k,
the three-term recurrence Ij − Ij+2 = 2(ν+j+1)
Ij+1 , and AmosBound(ν + j, x, sj , rj ) for
x
each 0 ≤ j < k, where rj := Ij+1 /Ij , Lν+j := rj + (ν + j)/x, and sj > 0 satisfies
s2j = (ν + j + 12 )2 + x2 . Then
Lν+k − Lν =

k−1
X

σ(ν + j, x, rj ) > 0.

j=0

Proof. Dividing I0 − I2 = 2(ν+1)
I1 by I1 yields r1 = r0−1 − 2(ν+1)
. Hence
x
x


Lν+1 − Lν = r0−1 −

2(ν + 1) ν + 1
+
x
x


− r0 +

ν
x


= (r0−1 − r0 ) −

2ν + 1
= σ(ν, x, r0 ),
x

and clearly Lν+1 − Lν = 1/x − (r0 − r1 ). Claim (ii) follows from Theorem 2.2(iii), and (iii) by
telescoping.
5


3.3

Consumer Site 3: 2D Lattice-Gauge Mean Plaquette, Susceptibility, and
String Tension

Version 1 left Site 3 as an unformalized external numerical script. Here we promote Site 3 to a
first-class algebraic and analytic theorem package driven by the exact same calibration slack σ.
For a Bessel ratio ρν (β) = Iν+1 (β)/Iν (β) at lattice coupling β > 0, define the representation-step
string tension τν (β) := − log ρν (β) and the plaquette susceptibility χν (β) := ρ′ν (β). Recall from
2
Section 5 that ρν solves the exact Riccati ODE ρ′ν (β) = 1 − 2ν+1
β ρν (β) − ρν (β) .
Theorem 3.4 (Site 3 plaquette/string-tension calculus and Site 2/Site 3 unification). Let
2
ν ≥ 0, β > 0, a := ν + 12 , and let r > 0, r′ ∈ F satisfy the Riccati relation r′ = 1 − 2ν+1
β r−r .
(i) (Riccati–slack factorization) r′ = r σ(ν, β, r) identically. Consequently, if s > 0 satisfies
s2 = (ν + 12 )2 + β 2 and AmosBound(ν, β, s, r) holds, then the plaquette susceptibility is
strictly positive (χ = r′ > 0) and the negative string-tension derivative satisfies −τ ′ :=
r′ /r = σ(ν, β, r) > 0.
(ii) (Site 2 / Site 3 exact unification) If in addition I0 , I1 > 0, I2 ∈ F , r = I1 /I0 , and
I0 − I2 = 2(ν+1)
I1 , then
β
r′
=
r


I2 ν + 1
+
I1
β


−

I1
ν
+
I0 β


= σ(ν, β, r).

(8)

In particular, for genuine Bessel ratios, −τν′ (β) = (log Iν+1 )′ (β)−(log Iν )′ (β) = σ(ν, β, ρν (β)) >
P
U (1)
0, so every 2D U (1) charge-q string tension αq (β) = q−1
n=0 τn (β) (q ≥ 1) and every 2D
P2j
SU (2)
1
SU (2) spin-j string tension αj
(β) = n=1 τn (β) (j ∈ 2 N≥1 ) is strictly decreasing in β
P
with exact derivative − σn (β).
(iii) (Exact arsinh and four-barrier string-tension sandwich) Let
β
,
ν + 1 + (ν + 1)2 + β 2
β
p
Uν∗ (β) :=
.
a + a(a + 1) + β 2
Vν (β) :=

L∗ν (β) :=

p

a+

β
,
(a + 1)2 + β 2

p

Then Vν (β) < L∗ν (β) < Uν∗ (β) < A(ν, β) holds strictly for all ν ≥ 0, β > 0, and
− log A(ν, β) = arsinh((ν + 12 )/β), − log Vν (β) = arsinh((ν + 1)/β). Combined with Section 5’s unconditional bounds L∗ν < ρν < Uν∗ , every representation-step string tension obeys
the explicit two-sided sandwich
ν + 12
arsinh
β

!

< − log Uν∗ (β) < τν (β) < − log L∗ν (β) < arsinh
U (1)


ν+1
.
β


(9)

U (1)

(iv) (Representation convexity) Since τn (β) = αn+1 (β) − αn

(β) (and for n ≥ 1, τn (β) =
SU (2)
SU (2)
α(n+1)/2 (β) − αn/2 (β)) is the discrete first difference of the cumulative string tension, the

second discrete difference equals τn+1 (β) − τn (β). Under the two-sided unit-step strip 0 <
ρν (β) − ρν+1 (β) < 1/β, the ratio ρν /ρν+1 satisfies 1 < ρν (β)/ρν+1 (β) < 1 + (βρν+1 (β))−1 ,
hence using log(1 + t) < t (t > 0),
0 < τν+1 (β) − τν (β) = log

ρν (β)
1
<
,
ρν+1 (β)
β ρν+1 (β)

(10)

establishing strict discrete convexity of the cumulative string tension in representation index
with an explicit upper bound.
6


Table 1: Exact Site 3 lattice-gauge observables and two-sided string-tension sandwich (9) for
2D U (1) (n = 0) and 2D SU (2) (n = 1), verified to > 35 decimal digits in pure-integer 256-bit
rational arithmetic (src/exact_verify.py).
n

β

ρn (β)

σn (β)

χn (β)

arsinh( n+1/2
)
β

− log Un∗

τn (β)

− log L∗n

0
0
0
0
0

1/2
1
2
4
10

0.242500
0.446390
0.697775
0.863523
0.948600

1.881218
0.793804
0.235353
0.044525
0.005586

0.456195
0.354346
0.164223
0.038448
0.005298

0.881374
0.481212
0.247466
0.124677
0.049979

1.098612
0.600415
0.292464
0.138169
0.052349

1.416755
0.806562
0.359859
0.146735
0.052768

1.426062
0.834115
0.405465
0.176472
0.059388

1
1
1
1
1

1/2
1
2
4
10

0.123718
0.240194
0.433127
0.658047
0.854185

1.959185
0.923112
0.375662
0.111600
0.016521

0.242386
0.221726
0.162710
0.073438
0.014112

1.818446
1.194763
0.693147
0.366725
0.149443

1.945910
1.302763
0.761712
0.396104
0.155787

2.089751
1.426309
0.836723
0.418479
0.157607

2.091743
1.433317
0.854748
0.440992
0.166172

2
′
Proof. (i) Expanding rσ(ν, β, r) = r(r−1 − r − (2ν + 1)/β) = 1 − 2ν+1
β r − r = r proves
the identity; positivity under AmosBound follows fromqTheorem 2.2(iii). (ii) Immediate by

combining (i) with Theorem 3.3(i). (iii) Write sV =

(a + 12 )2 + β 2 , sL =

p

(a + 1)2 + β 2 ,

sU = a(a + 1) + β 2 , sA = a2 + β 2 . Clearly sA < sU < sL , giving L∗ν < Uν∗ < Aν . For
Vν < L∗ν , we need a + sL < (a + 12 ) + sV , i.e., sL − sV < 12 . Since sL > a + 1 and sV > a + 12 ,
we have sL + sV > 2a + 32 , whence
p

p

sL − sV =

1
(2a + 32 )
s2L − s2V
1
= 2
< .
sL + sV
sL + sV
2

Furthermore, sinh(− log A) = 12 (A−1 −A) = βa by Theorem 2.2(i), so − log A(ν, β) = arsinh(a/β),
and identically − log Vν (β) = arsinh((a + 12 )/β) = arsinh((ν + 1)/β). Taking − log reverses the
strict ordering Vν < L∗ν < ρν < Uν∗ < Aν and yields (9). (iv) Dividing 0 < r0 − r1 < 1/β by
r1 > 0 gives 1 < r0 /r1 < 1 + 1/(βr1 ); applying log and log(1 + t) < t for t > 0 gives (10).

4

Pythagorean Non-Vacuity Witnesses Across All Three Sites

In OneAmosThreeSites.lean, the abstract ordered-field theorems of Sections 2–3 are instantiated simultaneously across all three consumer sites at two concrete Pythagorean calibration
points (valid in every ordered field F , proved as witness_nu1_x2_all_three_sites and
witness_nu3_x12_all_three_sites):
q

1. Witness 1: ν = 1 (a = 32 ), x = 2, s = 94 + 4 = 52 , A(1, 2) = 12 , witness ratio r = 25 < 12 ,
8
yielding σ = 35 , R0 = 57 , R2 = 12 , Site 1 values ϕ1 = 25
< 72 = ϕ2 with exact gap
159
3 2
2 3
2·3
3
ϕ2 − ϕ1 = 50 = 2( 5 ) + 4( 5 )( 5 ) + 4 , Site 2 step L2 − L1 = 5 = σ, and Site 3 susceptibility
6
χ = rσ = 25
.
q

25
3
2. Witness 2: ν = 3 (a = 72 ), x = 12, s = 49
4 + 144 = 2 , A(3, 12) = 4 , witness ratio
7
61
121
995
r = 10
< 34 , yielding σ = 420
, R0 = 56 , R2 = 16
21 , Site 1 values ϕ3 = 75 < 441 = ϕ4 with
7088
61
61
exact gap ϕ4 − ϕ3 = 11025
, Site 2 step L4 − L3 = 420
= σ, and Site 3 susceptibility χ = 600
.

5

Self-Contained Unconditional Closure for Real Orders ν ≥ 0

To discharge Version 1’s unproved Amos hypothesis while keeping this paper fully self-contained
(see [6] for the dual ψ-barrier integer-order formalization and [7] for the complete Ba,β classifi7


cation), we give a compact, completely self-contained proof of Vν < L∗ν < ρν < Uν∗ < Aν for all
real ν ≥ 0 and all x > 0.
P∞
(x/2)ν+2k
For real ν ≥ 0 and x > 0, define Iν (x) :=
k=0 k! Γ(ν+1+k) . Since Γ(ν + 1 + k) =
(ν + 1)k Γ(ν + 1) ≥ k! Γ(ν + 1), the series converges absolutely and uniformly on compact subsets
of [0, ∞) × (0, ∞), so (ν, x) 7→ Iν (x) and (ν, x) 7→ ρν (x) are jointly continuous on [0, ∞) × (0, ∞),
C ∞ in x > 0, and strictly positive. Termwise differentiation and index shifting (using only
orders ν, ν + 1, ν + 2 ≥ 0, avoiding ν − 1 at ν = 0; cf. [5, 10.29] and the integer-order finite
partial-sum identities of Section 7) give
Iν (x)−Iν+2 (x) =

2(ν + 1)
Iν+1 (x),
x

ν
Iν′ (x) = Iν+1 (x)+ Iν (x),
x

′
Iν+1
(x) = Iν (x)−

ν+1
Iν+1 (x).
x

Differentiating ρν (x) = Iν+1 (x)/Iν (x) yields the exact Riccati equation
ν
Iν − ν+1
2ν + 1
2a
x Iν+1 Iν − Iν+1 Iν+1 + x Iν
= 1−
ρν (x)−ρν (x)2 = 1− ρν (x)−ρν (x)2 ,
2
Iν
x
x
(11)
where a := ν + 12 ≥ 12 .

ρ′ν (x) =


Lemma 5.1 (Exact small-argument initialization). For every real ν ≥ 0 and every x > 0:
x
.
(i) (Global series upper bound) ρν (x) <
2(ν + 1)
(ii) (Small-x Riccati sandwich) There exists εν > 0 such that L∗ν (x) < ρν (x) < Uν∗ (x) for all
x ∈ (0, εν ).
Proof. (i) For every k ≥ 0, Γ(ν + 2 + k) = (ν + 1 + k)Γ(ν + 1 + k) ≥ (ν + 1)Γ(ν + 1 + k), with
P
(x/2)ν+2k
strict inequality for every k ≥ 1. Summing positive terms gives Iν+1 (x) = x2 ∞
k=0 k! Γ(ν+2+k) <
x
2(ν+1) Iν (x). (ii) Expanding the convergent series near x = 0 yields
x
x2
ρν (x) =
1−
+ O(x4 )
2(ν + 1)
4(ν + 1)(ν + 2)

!

=

x
x3
−
+ O(x5 ).
2a + 1 (2a + 1)2 (2a + 3)

Meanwhile, for Uν∗ (x) = x/(a+ a(a + 1)p+ x2 ), as x → 0+ we have a+ a(a + 1) < a+(a+ 12 ) =
2a + 12 < 2a + 1, so Uν∗ (x)/x → (a + a(a + 1))−1 > (2a + 1)−1 = limx→0+ ρν (x)/x. For
p
p
x2
L∗ν (x) = x/(a + (a + 1)2 + x2 ), expanding (a + 1)2 + x2 = (a + 1) + 2(a+1)
+ O(x4 ) yields
p

L∗ν (x) =

p

x
x3
−
+ O(x5 ).
2a + 1 2(a + 1)(2a + 1)2

1
∗
Since 2a + 3 > 2a + 2 = 2(a + 1) > 0, we have (2a+1)12 (2a+3) < 2(a+1)(2a+1)
2 , so ρν (x) − Lν (x) =
x3
+ O(x5 ) > 0 for all sufficiently small x > 0.
2(a+1)(2a+1)2 (2a+3)

Theorem 5.2 (Unconditional real-order Amos–Segura sandwich). For every real ν ≥ 0 and
every x > 0,
Vν (x) < L∗ν (x) < ρν (x) < Uν∗ (x) < A(ν, x).
(12)
In particular, AmosBound(ν, x, s0 , ρν (x)) holds unconditionally on [0, ∞) × (0, ∞), as does the
two-sided unit-step strip 0 < ρν (x) − ρν+1 (x) < 1/x.
Proof. Let a = ν + 12 > 0, S1 = a(a + 1) + x2 , and S2 = (a + 1)2 + x2 . Direct differp
entiation of B(x) = x/(a + β 2 + x2 ) gives B ′ (x) = (aS + β 2 )/(S(a + S)2 ). Subtracting
2
the Riccati right-hand side 1 − 2a
x B − B (algebraically machine-checked in Lean 4.36.0 as
riccati_defect_Ustar_pos and riccati_defect_Lstar_neg) yields
p

(Uν∗ )′ (x) −


p

2a
a(a + 1)
1 − Uν∗ − (Uν∗ )2 =
> 0,
x
S1 (a + S1 )2


8


(L∗ν )′ (x) −

(a + 1) S2 − (a + 1)
2a
< 0.
1 − L∗ν − (L∗ν )2 = −
x
S2 (a + S2 )2


Suppose for contradiction that {x > 0 : ρν (x) ≥ Uν∗ (x)} is non-empty, and let c > 0 be its
infimum. By Lemma 5.1(ii), c ≥ εν > 0, and by continuity ρν (c) = Uν∗ (c) with ρν (x) < Uν∗ (x)
for all x ∈ (0, c). Hence ρ′ν (c) ≥ (Uν∗ )′ (c). Yet (11) and the strict positivity of the Uν∗ defect
∗
2
∗ ′
∗
give ρ′ν (c) = 1 − 2a
c Uν (c) − Uν (c) < (Uν ) (c), contradiction. The identical first-touch argument
using the strictly negative L∗ν defect proves ρν (x) > L∗ν (x) for all x > 0. Together with
Vν < L∗ν and Uν∗ < Aν from Theorem 3.4(iii), this proves (12). Finally, ρν > Vν is equivalent to
−1
ρ−1
ν − ρν < 2(ν + 1)/x, i.e., ρν+1 = ρν − 2(ν + 1)/x < ρν , giving 0 < ρν − ρν+1 , while ρν < Aν
gives ρν − ρν+1 < 1/x by Theorem 3.3(ii).

6

Four-Corner Global Slack Floors, Continuous Certification,
and Refutation of Version 1’s Diagnostic Bound

We now resolve BOTH Version 1’s pointwise-vs-continuous coverage gap and its erroneous
external diagnostic lower bound 2.5 × 10−7 by proving an exact structural theorem for the
Amos slack δν (x) := A(ν, x) − ρν (x).
Theorem 6.1 (Global closed-form slack envelope and
Theorem). For
√ Four-Corner Minimum
p
every real ν ≥ 0 and every x > 0, let a = ν + 12 , S0 = a2 + x2 , and S1 = a(a + 1) + x2 , and
define
ax
flb (ν, x) := A(ν, x) − Uν∗ (x) =
> 0.
(13)
(a + S0 )(a + S1 )(S0 + S1 )
Then:
(i) (Global lower bound and zero-calculus small-x enhancement) For all ν ≥ 0 and x > 0,
δν (x) > flb (ν, x) > 0. Moreover,
√ on the entire unbounded small-argument band 0 < x <
√
2ν + 2 (which contains (0, 2) for every ν ≥ 0), Lemma 5.1(i) alone—with no ODE or
Riccati barrier—yields
x (2ν + 2) − x2
x
=
> 0.
δν (x) > A(ν, x) −
2ν + 2
(2ν + 2)(a + S0 )(a + 1 + S0 )


(14)

(ii) (Joint log-concavity in (log a, log x)) The map (u, v) 7→ log flb (eu − 21 , ev ) is jointly concave
on R2 .
(iii) (Four-Corner Global Slack Floor) On every compact rectangle [ν1 , ν2 ] × [x1 , x2 ] ⊂ [0, ∞) ×
(0, ∞),
inf
δν (x) >
min
flb (ν, x) > 0.
(15)
(ν,x)∈{ν1 ,ν2 }×{x1 ,x2 }

(ν,x)∈[ν1 ,ν2 ]×[x1 ,x2 ]

x(S1 −S0 )
Proof. (i) Rationalizing A − Uν∗ = (a+S
via S12 − S02 = a gives (13); δν > flb follows
0 )(a+S1 )
x((a+1)−S0 )
x
from Theorem 5.2. Similarly, rationalizing A − 2ν+2
= (2ν+2)(a+S
via (a + 1)2 − S02 =
0)
2a + 1 − x2 = (2ν + 2) − x2 gives (14) (formalized as slack_lower_envelope_identity and
small_x_series_slack_identity). (ii) Set a = eu , x = ev . Recall that if p, q : R2 → (0, ∞)
2 2
are continuous and midpoint log-convex (p( z1 +z
2 ) ≤ p(z1 )p(z2 )), then by Cauchy–Schwarz
(formalized in Lean 4 as cauchy_schwarz_log_convexity_core),

2

z1 +z2
2
p( z1 +z
2 ) + q( 2 )

≤

q

p(z1 )p(z2 ) +

q

q(z1 )q(z2 )

2

≤ p(z1 ) + q(z1 ) p(z2 ) + q(z2 ) ,


so p + q is log-convex, as is pα for any α > 0. Since every exponential eαu+βv is log-affine
(hence log-convex), both e2u + e2v and e2u + eu + e2v are jointly log-convex in (u, v), hence
9


(a) Two-regime Amos slack and envelope flb

Amos slack δν(x) = A(ν, x) − ρν(x)

10−1

flb(0, x)

δ1(x)
δ5(x)

10−2

(b) Site 3 two-sided string-tension sandwich

δ20(x)
δ100(x)
flb(100, x)

v1 diagnostic 2.5 × 10−7

10−3
10−4
10−5
10−6

(0, 300): 2.782 × 10−6

String-tension step τn(β) = −log ρn(β)

δ0(x)

τ0(β) (2D U(1) (n = 0))
τ1(β) (2D SU(2) (n = 1))
arsinh((n + 12 )/β)
arsinh((n + 1)/β)

2.5

−

[ log Un* ,

2.0

− log Ln* ] band

1.5
1.0
0.5

(100, 0.01): 2.463 × 10−7

10−7
10−2

10−1

100

Argument x

101

0.0

102

1

2

3

4

5

Lattice coupling β

6

7

8

Figure 1: (a) Two vanishing regimes of the Amos slack δν (x) = A(ν, x) − ρν (x) across x ∈
[0.01, 300]: small-x/large-ν decay ∼ x/((2ν + 1)(2ν + 2)) and large-x/small-ν decay ∼ (2ν +
1)/(4x2 ), together with the closed-form lower envelope flb (ν, x) and the refuted Version 1
diagnostic threshold 2.5 × 10−7 lying above δ100 (0.01) ≈ 2.4629 × 10−7 . (b) Site 3 two-sided
string-tension sandwich (9) for 2D U (1) (n = 0) and 2D SU (2) (n = 1).
so are their square roots S0 = (e2u + e2v )1/2 and S1 = (e2u + eu + e2v )1/2 . Therefore each
denominator factor eu + S0 , eu + S1 , and S0 + S1 is jointly log-convex in (u, v), and their
product D(u, v) = (eu + S0 )(eu + S1 )(S0 + S1 ) has a jointly convex logarithm log D(u, v).
Thus log flb (eu − 12 , ev ) = u + v − log D(u, v) is jointly concave on R2 . (iii) The rectangle
[ν1 , ν2 ] × [x1 , x2 ] maps bijectively under (ν, x) 7→ (log(ν + 12 ), log x) onto the compact convex
rectangle R = [log(ν1 + 12 ), log(ν2 + 12 )] × [log x1 , log x2 ] ⊂ R2 . Every concave function on a
compact convex polygon attains its minimum at an extreme point (one of the four vertices of R),
so flb (ν, x) ≥ mincorners flb throughout [ν1 , ν2 ]×[x1 , x2 ]. Because (ν, x) 7→ δν (x) = A(ν, x)−ρν (x)
is jointly continuous on the compact rectangle [ν1 , ν2 ]×[x1 , x2 ] (Section 5), its infimum is attained
at some point (ν∗ , x∗ ) ∈ [ν1 , ν2 ] × [x1 , x2 ], where δν∗ (x∗ ) > flb (ν∗ , x∗ ) ≥ mincorners flb > 0,
establishing (15) strictly.
Remark 6.2 (Two vanishing regimes and explicit refutation of Version 1’s diagnostic bound). As
illustrated in Figure 1(a) and Table 2, the Amos slack δν (x) vanishes in two opposite corners of
the (ν, x)-quadrant:
• Large-x, small-ν regime: flb (ν, x) ∼ 2ν+1
as x → ∞, capturing > 99.5% of the true slack
4x2
at (0, 300) (flb (0, 300) = 2.7685 × 10−6 vs. δ0 (300) = 2.782430724 × 10−6 , reproducing
Version 1’s 1206-point grid floor to ten significant digits).
x
x
• Small-x, large-ν regime: δν (x) ∼ (2ν+1)(2ν+2)
as x → 0+ (with flb (ν, x) ∼ 8(ν+1/2)
2 ).

Version 1 quoted an unarchived diagnostic lower bound of 2.5 × 10−7 on [1, 100] × [0.01, 300].
Our pure-integer 256-bit rational enclosure (src/exact_verify.py, Suite 3) proves rigorously
that at the upper-left corner (ν, x) = (100, 1/100),
2.462932829 × 10−7 < δ100 (1/100) < 2.462932831 × 10−7 < 2.5 × 10−7 ,
explicitly refuting Version 1’s quoted diagnostic figure. Replacing it with Theorem 6.1(iii) yields
the provable continuous floor inf [1,100]×[0.01,300] δν (x) > flb (100, 1/100) = 1.231473963 × 10−7
over the entire continuous rectangle.

10


Table 2: Four-corner continuous slack certification across all three benchmark rectangles using
pure-integer 256-bit rational enclosures (zero floats). Bold entries denote the global minimum
corner of flb certifying the entire continuous rectangle via Theorem 6.1(iii).
Rectangle [ν1 , ν2 ] × [x1 , x2 ]

(ν, x)

flb (ν, x)

True δν (x) (256-bit)
−2

−1

Role

Bulk [0, 20] × [0.25, 14]

(0, 0.25)
(0, 14)
(20, 0.25)
(20, 14)

5.767339 × 10
1.184630 × 10−3
7.258973 × 10−5
2.765895 × 10−3

1.120345 × 10
1.326881 × 10−3
1.451546 × 10−4
5.122856 × 10−3

interior-large
large-x corner
bulk floor
upper-right

Wide [0, 5] × [20, 300]

(0, 20)
(0, 300)
(5, 20)
(5, 300)

5.937886 × 10−4
2.768519 × 10−6
3.818827 × 10−3
2.944926 × 10−5

6.419433 × 10−4
2.782431 × 10−6
5.082532 × 10−3
3.009038 × 10−5

left-bottom
wide floor (v1)
left-top
right-top

Diag. [1, 100] × [0.01, 300]

(1, 0.01)
(1, 300)
(100, 0.01)
(100, 300)

4.233737 × 10−4
8.250210 × 10−6
1.231474 × 10−7
2.739872 × 10−4

8.333067 × 10−4
8.319305 × 10−6
2.462933 × 10−7
3.621576 × 10−4

left-bottom
right-bottom
refutes 2.5×10−7
right-top

Zero-gap monotone-box rational certificate on (0, 14]. Complementing Theorem 6.1’s
four-corner envelope, we also upgrade Version 1’s pointwise grid witness into a zero-gap
continuous rational box certificate covering the entire surface-track interval x ∈ (0, 14] for
physical integer orders n ∈ {0, 1, 2, 3, 4, 5}:
√
1. On (0, xstart ] with xstart = 1 (n = 0) and xstart = ⌊ 2n + 1⌋ (n ≥ 1), we have x2start < 2n + 2,
so (14) certifies every real x ∈ (0, xstart ] with zero computation.
n+1/2
+
x

q

−1

2
2. On [xstart , 14], x 7→ A(n, x) =
( n+1/2
is strictly increasing directly by
x ) +1
inspection, and x 7→ ρn (x) is strictly increasing by Theorem 3.4(i) together with Theorem 5.2.
Hence every real x ∈ [xL , xR ] satisfies A(n, x) − ρn (x) ≥ Alo (n, xL ) − ρhi (n, xR ) (formalized
in Lean 4 as monotone_interval_box_soundness). Suite 4 of src/exact_verify.py partitions [xstart , 14] into 289 contiguous rational boxes (including 52 uniform h = 1/4 boxes
each for n = 0 and n = 1) and certifies Alo (n, xL ) > ρhi (n, xR ) strictly on every box in
exact pure-integer rational arithmetic. (This rational box verification is independent of
Theorem 6.1’s four-corner envelope, though it uses monotonicity of ρn from Section 5.)

7

Entire-Function Integer-Order Series Interface and RemainderEnclosure Soundness
n+2k

(x/2)
Version 1’s Section 7 stated summability of In (x) = ∞
k=0 k!(n+k)! for x ≥ 0, while invoking
termwise differentiation on an open ball |y| < x + 1 containing negative arguments y. We resolve
this scope mismatch cleanly by working on all y ∈ R from the start: for every n ∈ N and R > 0,
every y ∈ [−R, R] satisfies
(y/2)n+2k
(R/2)n (R2 /4)k
,
≤
k! (n + k)!
n!
k!

P

so by the Weierstrass M -test the power series defines an entire function In : R → R whose series
and termwise derivative series converge absolutely and uniformly on every compact interval
[−R, R].
P
(x/2)n+2k
At the finite partial-sum level Sn,K (x) := K−1
k=0 tn,k (x) with tn,k (x) := k!(n+k)! and formal
′
termwise derivative Sn,K
(x) :=

PK−1 n+2k
k=0

x

tn,k (x), we prove zero-boundary-error finite identities

11


(b) Site 2 / Site 3 unified slack and plaquette susceptibility

(a) Site 1 exact ϕ-increment vs. boundary floor

ϕm + 1(b) − ϕm(b)

Amos boundary floor 2(2m + 1)/b

Calibration slack σn and susceptibility χn

ϕ2(b) − ϕ1(b)
ϕ3(b) − ϕ2(b)
ϕ4(b) − ϕ3(b)
ϕ6(b) − ϕ5(b)

102

2

101

100

10−1
2

4

6

Surface-expansion parameter b

8

10

σ0(β) = −dτ0/dβ = L1 − L0
χ0(β) = dρ0/dβ
σ1(β) = −dτ1/dβ = L2 − L1
χ1(β) = dρ1/dβ
σ2(β) = −dτ2/dβ = L3 − L2
χ2(β) = dρ2/dβ

100

10−1

10−2
2

4

6

Lattice coupling β

8

10

Figure 2: (a) Consumer Site 1: exact surface-expansion increment ϕm+1 (b)−ϕm (b) (solid) strictly
exceeding the Amos-boundary quadratic floor 2(2m + 1)/b2 (dashed) for m = 1, 2, 3, 5. (b)
Consumer Sites 2 and 3 unified: the single calibration slack σn (β) = Ln+1 (β) − Ln (β) = −τn′ (β)
(solid) and plaquette susceptibility χn (β) = ρ′n (β) = ρn (β)σn (β) (dashed) for n = 0, 1, 2.
holding in every ordered field F for all x ̸= 0 (positive or negative!) and every K ∈ N:
2(n + 1)
Sn,K+1 (x) − Sn+2,K (x) =
Sn+1,K+1 (x),
x
n
′
Sn,K+1
(x) − Sn,K+1 (x) = Sn+1,K (x),
x

(16)
(17)

x
Sn,K (x) with strict inequality for all K ≥ 2 (Lean
and for all x > 0, Sn+1,K (x) ≤ 2(n+1)
declarations 28–30 of Table 3). Passing to K → ∞ by uniform convergence on [−R, R]
immediately recovers the exact infinite-series recurrence, derivative identity In′ (x) = In+1 (x) +
(n/x)In (x), and Lemma 5.1(i) on all of R \ {0}.
Finally, we formally machine-check both the soundness of the corrected geometric remainder
majorant from Version 1 Remark 5.1 and the exact algebraic diagnosis of the superseded Run 1
(x/2)2
defect (declarations 27 and 31 of Table 3): for any x =
̸ 0, the term ratio qk (n, x) = (k+1)(n+k+1)
is strictly decreasing in k, and whenever t0 ≥ 0, 0 ≤ q < 1, and tj ≤ t0 q j for all j, every finite
remainder satisfies
M
−1
X
j=0

tj ≤

t0
,
1−q

whereas

t0
t0 q
−
= t0 ,
1−q 1−q

explaining algebraically why the superseded majorant tK q/(1 − q) omitted exactly the first
excluded term tK .

8

Formalization Boundary, Verification Architecture, and Reproducibility

To preserve strict epistemic transparency, we state the exact boundary between what is kernelchecked in standalone zero-Mathlib Lean 4.36.0 and what is proved in prose or verified in exact
zero-float Python/SymPy:
• Standalone zero-Mathlib Lean 4.36.0 kernel (lean/OneAmosThreeSites.lean, 34
audited theorems): compiles cleanly with lean -DwarningAsError=true (zero Mathlib,
zero sorry, zero warnings, zero native_decide); lean/AuditAxioms.lean confirms that
12


Table 3:
Complete theorem-to-artifact map for the 34 standalone zero-Mathlib
Lean 4.36.0 theorems in lean/OneAmosThreeSites.lean (all audited strictly within [propext,
Classical.choice, Quot.sound]).
#

Lean 4.36.0 Declaration

Paper Reference

1–7

amosRHS_pos, amosRHS_lt_one, amos_exact_calibration,
slack_rationalized_identity, amos_calibration_iff,
amos_smallness, slack_gap_upper_bound
phi_step_exact_quadratic, phi_step_quantitative_floor,
phi_step_strict_at_boundary, phi_step_telescoping_floor
unit_step_slack_identity, unit_step_iff_amos,
logderiv_unit_step_increase, logderiv_multistep_telescope
riccati_slack_unification, plaquette_susceptibility_pos,
site2_site3_unification, amos_reciprocal_arsinh_identity,
string_tension_sandwich_algebra, string_tension_convexity_increment
riccati_defect_Ustar_pos, riccati_defect_Lstar_neg,
slack_lower_envelope_identity, small_x_series_slack_identity,
cauchy_schwarz_log_convexity_core
bessel_term_ratio_decreasing, bessel_partial_sum_recurrence,
bessel_partial_sum_deriv_identity, bessel_partial_sum_ratio_upper,
remainder_majorant_soundness, monotone_interval_box_soundness
witness_nu1_x2_all_three_sites, witness_nu3_x12_all_three_sites

Theorem 2.2 (Sec. 2)

8–11
12–15
16–21

22–26

27–32

33–34

Theorem 3.1 (Site 1)
Theorem 3.3 (Site 2)
Theorem 3.4 (Site 3)

Theorems 5.2, 6.1

Section 7
& Sec. 6
Section 4

all 34 theorems depend strictly on [propext, Classical.choice, Quot.sound]. Every
ordered-field algebraic identity, bidirectional calibration equivalence, Site 1 quadratic and N step telescoping floor, Site 2 unit-step and telescoping identity, Site 3 Riccati–slack unification,
arsinh reciprocal identity, four-barrier ordering V < L∗ < U ∗ < A, representation-convexity
ratio bound, Riccati defects for Uν∗ and L∗ν , global and small-x slack identities, midpoint
log-convexity Cauchy–Schwarz core, finite partial-sum recurrence/derivative/ratio-upper
identities (for all x =
̸ 0), remainder-majorant soundness, monotone-box soundness, and both
Pythagorean rational witnesses across all three sites are machine-checked (Table 3).
• Prose analytic layer (Sections 5–7): real completeness, existence of square roots,
Weierstrass M -test limit passage K → ∞ for Iν , continuity/first-touch ODE comparison in
Theorem 5.2, midpoint-to-continuous convexity of log D(u, v) in Theorem 6.1, and strict
monotonicity of log/arsinh in (9)–(10) are proved in full in prose and are not re-formalized
inside the zero-Mathlib kernel.
• AST-audited zero-float exact Python/SymPy suite (src/, tests/): the AST audit
script (ast_zero_float_audit.py) inspects every AST node in src/ and tests/ and
verifies 0 floating-point literals and 0 floating-point calls or imports. The exact verifier
(exact_verify.py) runs 7 independent exact suites (11 symbolic SymPy identities with
residual 0; 2 Pythagorean rational witnesses; 3 four-corner continuous rectangles + exact
refutation of Version 1’s 2.5 × 10−7 diagnostic bound; 289 zero-gap continuous monotone
rational boxes covering (0, 14]; 65 v1 grid checkpoints + Remark 5.1 remainder gap; 30 Site 3
lattice-gauge points; 240 partial-sum checks on positive and negative rational x), verified by
8/8 passing pytest -W error tests.
Public MIT repository and clean-clone reproduction. All Lean 4.36.0 sources, exact
zero-float Python/SymPy scripts, pytest suites, figure scripts, LaTeX source, and CI workflows
are archived under the MIT license at
https://github.com/lluiseriksson/one-amos-three-sites-v2

(release tag v1.0.1).

From a clean clone, the entire verification pipeline reproduces in under 15 seconds via:
13


cd lean
lean -DwarningAsError=true -o OneAmosThreeSites.olean OneAmosThreeSites.lean
LEAN_PATH=. lean -DwarningAsError=true AuditAxioms.lean
cd ..
python src/ast_zero_float_audit.py
python src/exact_verify.py
pytest -W error -v

9

Conclusion

Version 2 of ARR-2026-6DP8SDRZ678H9AY9 completes the unification of the Amos bound
across all three lattice-gauge consumer sites. Rather than leaving AmosBound as an unproved
hypothesis and Site 3 as an unformalized external script, we have shown that one calibration-slack
functional σ(ν, x, r) simultaneously governs the exact positive-quadratic ϕ-step and telescoping
floor at Site 1, the exact log-derivative increment at Site 2, and the plaquette susceptibility,
string-tension coupling decay, arsinh two-sided sandwich, and representation-convexity bounds
at Site 3. Discharging the real-order Amos–Segura bounds self-containedly and proving the
Four-Corner Global Slack Floor Theorem via joint log-concavity in (log(ν + 12 ), log x) closes
Version 1’s continuous coverage gap and refutes its erroneous (100, 0.01) diagnostic bound,
backed by 34 standalone zero-Mathlib Lean 4.36.0 theorems and an AST-audited zero-float
verification suite.

References
[1] D. E. Amos, Computation of modified Bessel functions and their ratios, Math. Comp. 28
(1974), 239–251.
[2] J. Segura, Bounds for ratios of modified Bessel functions and associated Turán-type inequalities, J. Math. Anal. Appl. 374 (2011), 516–528.
[3] K. Hornik and B. Grün, Amos-type bounds for modified Bessel function ratios, J. Math.
Anal. Appl. 408 (2013), 91–101.
[4] D. Ruiz-Antolín and J. Segura, A new type of sharp bounds for ratios of modified Bessel
functions, J. Math. Anal. Appl. 443 (2016), 1232–1246.
[5] F. W. J. Olver et al. (eds.), NIST Digital Library of Mathematical Functions, https:
//dlmf.nist.gov/, Chapter 10.
[6] L. Eriksson, A Dual-Barrier Proof and Standalone Lean 4 Formalization of the TwoSided Amos Bounds and Unconditional Consumers for Modified Bessel Function Ratios,
AIRR.SCIENCE record ARR-2026-17K7KRR6NH9ZVAEJ, https://airr.science/
papers/ARR-2026-17K7KRR6NH9ZVAEJ/.
[7] L. Eriksson, Exact Recurrence–Amos Calibration, Quantitative Unit-Step Order-Monotonicity
of (log Iν )′ , and Two-Sided Feynman–Hellmann Coupling Bounds for Two-Dimensional
Lattice Gauge Theories, AIRR.SCIENCE record ARR-2026-5PXDYNR2ER89HTQG,
https://airr.science/papers/ARR-2026-5PXDYNR2ER89HTQG/.
[8] L. Eriksson, A Weighted Turán-Type Monotonicity Lemma for Modified Bessel Functions via the Calibrated Amos Bound, with an Application to the Ordering of a
Surface Expansion in Two-Dimensional Lattice Gauge Theory, AIRR.SCIENCE
record
ARR-2026-72G1SSCNNG8YDVC2,
https://airr.science/papers/
ARR-2026-72G1SSCNNG8YDVC2/.
14


[9] L. Eriksson, Ratio Monotonicity for a Killed von Mises Bridge: Exact Bridge Structure,
Sharp TP2 Threshold, Certified Negative Couplings, Single-Bessel Reduction, and a TwoScale Closure Map, AIRR.SCIENCE record ARR-2026-1FPFA1TSMY9M3T9S, https:
//airr.science/papers/ARR-2026-1FPFA1TSMY9M3T9S/.

15
