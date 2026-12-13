# Exact All-Coupling Comparison of Wilson, Heat-Kernel, and Manton Actions in 2D SU(2) Lattice Yang-Mills Theory: Riccati Sub-Casimir Scaling, Weierstrass Super-Casimir Scaling, and Unique Crossing Couplings

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3A2NH636EK9JHSCH/](https://airr.science/papers/ARR-2026-3A2NH636EK9JHSCH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3A2NH636EK9JHSCH/ARR-2026-3A2NH636EK9JHSCH-v1.pdf](https://airr.science/papers/ARR-2026-3A2NH636EK9JHSCH/ARR-2026-3A2NH636EK9JHSCH-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3A2NH636EK9JHSCH` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills theory, action universality, Wilson action, heat-kernel action, Manton action, Casimir scaling, modified Bessel Riccati equation, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.12/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24651511](https://doi.org/10.5281/zenodo.24651511) · **ARK:** [ark:/77985/a1arr20263a2nh636ek9jhsch.v1](https://n2t.net/ark:/77985/a1arr20263a2nh636ek9jhsch.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-Coupling Comparison of Wilson, Heat-Kernel, and Manton Actions in 2D SU(2) Lattice Yang-Mills Theory: Riccati Sub-Casimir Scaling, Weierstrass Super-Casimir Scaling, and Unique Crossing Couplings. AIRR.SCIENCE, ARR-2026-3A2NH636EK9JHSCH (v1). https://airr.science/papers/ARR-2026-3A2NH636EK9JHSCH/ https://doi.org/10.5281/zenodo.24651511

```bibtex
@article{arr_2026_3a2nh636ek9jhsch,
  author  = {Lluis Eriksson},
  title   = {{Exact All-Coupling Comparison of Wilson, Heat-Kernel, and Manton Actions in 2D SU(2) Lattice Yang-Mills Theory: Riccati Sub-Casimir Scaling, Weierstrass Super-Casimir Scaling, and Unique Crossing Couplings}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3A2NH636EK9JHSCH (v1)},
  url     = {https://airr.science/papers/ARR-2026-3A2NH636EK9JHSCH/},
  doi     = {10.5281/zenodo.24651511},
}
```

## Abstract

We prove exact, non-asymptotic comparison theorems relating the three canonical single-plaquette lattice actions of two-dimensional SU(2) Yang-Mills theory—the Wilson cosine action, the Migdal-Menotti-Onofri heat-kernel (Villain) action, and the Manton geodesic quadratic action—across all irreducible representations j in (1/2)Z_{>=1} and all bare couplings beta > 0. First, transforming the modified Bessel Riccati equation for r_nu(beta) = I_nu(beta)/I_{nu-1}(beta) into the hyperbolic ODE q_nu'(beta) = beta^{-1} - 2 sinh((2nu-1)q_nu)/(2nu-1) for q_nu:= (-ln r_nu)/(2nu-1), we prove in four lines that Wilson string tensions obey a strict sub-Casimir hierarchy sigma_{1/2}^W(beta)/C_2(1/2) > sigma_1^W(beta)/C_2(1) >... for every beta > 0, alongside closed-form two-sided Riccati bounds L_nu(beta) < r_nu(beta) < U_nu(beta) proving sigma_j^W(beta) > sigma_j^{HK}(beta) for all beta > (1/3)(2j+1/2)^2 + (2j+1/2). Second, we decompose exact Manton character coefficients into a closed-form Gaussian core plus an exponentially small tail |Delta_j(beta)| <= 2 e^{-pi^2 beta/2}/((2j+1)pi^2 beta); using the Weierstrass product of sinh(sqrt(u))/sqrt(u), we prove strict concavity of u -> ln(sinh(sqrt(u))/sqrt(u)) on (0, inf), establishing the opposite super-Casimir hierarchy for the Manton core and automatic O(beta^{-2}) Symanzik improvement with universal (15/2)beta error reduction. Third, combining analytic Riccati bounds with 180-digit zero-quadrature mpmath.iv interval arithmetic and standalone zero-import, zero-axiom Lean 4.36.0 verification, we certify 24 action-hierarchy points (up to 391.7x sharper ratio m_gap/sigma_{1/2} vs. 8/3 at beta=50) and the unique Wilson-heat-kernel crossing couplings beta_*(j) on (0, inf) to width 10^{-6} for j in {1/2, 1, 3/2, 2, 5/2, 3}.

## Full Text

AIRR.SCIENCE · ARR-2026-3A2NH636EK9JHSCH v1 [Mathematical Physics] 29 Nov 2026
EXACT ALL-COUPLING COMPARISON OF WILSON, HEAT-KERNEL, AND
MANTON ACTIONS IN 2D SU(2) LATTICE YANG–MILLS THEORY:
RICCATI SUB-CASIMIR SCALING, WEIERSTRASS SUPER-CASIMIR
SCALING, AND UNIQUE CROSSING COUPLINGS
LLUÍS ERIKSSON
Abstract. We prove exact, non-asymptotic comparison theorems relating the three canonical
single-plaquette lattice actions of two-dimensional SU(2) Yang–Mills theory—the Wilson cosine
action, the Migdal–Menotti–Onofri heat-kernel (Villain) action, and the Manton geodesic qua-
dratic action—across all irreducible representations j ∈
1
2Z≥1 and all bare couplings β > 0.
First, transforming the modified Bessel Riccati equation for rν(β) = Iν(β)/Iν−1(β) into the hy-
perbolic ODE q′
ν(β) = β−1 −2 sinh((2ν −1)qν)/(2ν −1) for qν := (−ln rν)/(2ν −1), we prove
in four lines that Wilson string tensions obey a strict sub-Casimir hierarchy σW
1/2(β)/C2( 1
2) >
σW
1 (β)/C2(1) > σW
3/2(β)/C2( 3
2) > · · · for every β > 0, alongside closed-form two-sided Riccati
bounds Lν(β) < rν(β) < Uν(β) proving σW
j (β) > σHK
j
(β) for all β > 1
3(2j + 1
2)2 + (2j + 1
2). Sec-
ond, we decompose the exact Manton character coeﬀicients into a closed-form Gaussian core plus
an exponentially small tail |∆j(β)| ≤2e−π2β/2/((2j + 1)π2β); using the Weierstrass product of
sinh(√u)/√u, we prove strict concavity of u 7→ln(sinh(√u)/√u) on (0, ∞), establishing that the
Manton Gaussian core obeys the opposite super-Casimir hierarchy ˜σM
j (β)/˜σM
1/2(β) > 4
3j(j + 1) for
all β > 0 and enjoys automatic O(β−2) Symanzik improvement: its leading Casimir-ratio error is
+
1
270(N 2−1)(N 2−4)β−3 (N = 2j+1), whereas Wilson’s is −1
36(N 2−1)(N 2−4)β−2, a universal 15
2 β
improvement factor independent of j. Third, combining our analytic Riccati bounds with 180-digit
zero-quadrature mpmath.iv interval arithmetic and standalone zero-import, zero-axiom Lean 4.36.0
verification (ActionUniversalityCerts.lean), we certify 24 explicit action-hierarchy points show-
ing σM
j
< σHK
j
< σW
j
and opposite-side Casimir bracketing σW
j /σW
1/2 <
4
3j(j + 1) < σM
j /σM
1/2
(including up to 391.7× sharper glueball-to-tension ratios mgap/σ1/2 = σ1/σ1/2 vs. 8
3 at β = 50),
and we certify the unique Wilson–heat-kernel crossing couplings β∗(j) on (0, ∞) to width 10−6 for
j ∈{ 1
2, 1, 3
2, 2, 5
2, 3}.
1. Introduction
A foundational principle of lattice gauge theory [12] is action universality: distinct lattice dis-
cretizations of the classical Yang–Mills action sharing the same weak-coupling quadratic expansion
must converge to identical physical observables in the continuum limit β = 4/g2 →∞, differing
at finite lattice spacing only by irrelevant discretization artifacts [10]. In two-dimensional SU(2)
lattice Yang–Mills theory, the exact Migdal–Witten character expansion [8, 2, 7] reduces the string
tension σj(β) in every irreducible representation j ∈1
2Z≥1 (and the adjoint transfer-matrix gap
per unit spatial width mgap(β) = σ1(β)) to a single-plaquette Fourier–Peter–Weyl ratio, providing
an ideal testing ground for exact, non-asymptotic action comparisons [6, 5].
Three canonical single-plaquette Boltzmann weights occupy central roles in lattice Yang–Mills
theory on SU(2) (parameterized by half-geodesic class angle θ ∈[0, π] with 1
2 Tr U = cos θ, geodesic
distance d(U, I) =
√
2 θ, Weyl Haar density dν(θ) = 2
π sin2 θ dθ, characters χj(θ) = sin((2j+1)θ)
sin θ
, and
quadratic Casimir C2(j) = j(j + 1)):
(1) Wilson cosine action [12]: wW(θ; β) = eβ cos θ, whose exact normalized character ratios yield
σW
j (β) = −ln
I2j+1(β)/I1(β)

;
Date: November 29, 2026.
Independent Researcher, Östersund, Sweden | https://airr.science/papers/ARR-2026-3A2NH636EK9JHSCH/


2
LLUÍS ERIKSSON
(2) Heat-kernel (Migdal–Menotti–Onofri / Villain) action [8, 7]: wHK(θ; β) = P
j∈1
2 Z≥0(2j +
1)e−2
β j(j+1)χj(θ), whose string tensions satisfy exact Casimir scaling σHK
j
(β) = 2
βj(j +1) at
every coupling β > 0;
(3) Manton geodesic quadratic action [6]: wM(θ; β) = e−β
2 θ2, matching eβ(cos θ−1) = exp(−β
2 θ2 +
β
24θ4 −· · · ) to O(θ2) while eliminating the + β
24θ4 quartic cosine distortion.
While asymptotic weak-coupling expansions and numerical comparisons of these actions have
been studied since [6, 7, 5], exact all-coupling monotonicity theorems, non-asymptotic Casimir-
scaling brackets, and rigorously certified crossing couplings have not previously been established in
unified, mechanically verified form. In this paper we prove four clean, self-contained results:
• All-β Wilson sub-Casimir hierarchy and sharp Riccati bounds (Section 3):
By rewrit-
ing the modified Bessel Riccati equation as a hyperbolic ODE for qν(β) defined by
−ln(Iν(β)/Iν−1(β))/(2ν −1), we give a four-line proof that q2(β) > q3(β) > · · · for
all β > 0, proving σW
1/2(β)/C2( 1
2) > σW
1 (β)/C2(1) > · · · globally.
In particular, the
2D SU(2) Wilson glueball-to-string-tension ratio satisfies mW
gap(β)/σW
1/2(β) < 8
3 for every
β > 0 (complementing strong-coupling d-dimensional ratio bounds in [3, 4]). A six-line
Riccati supersolution/subsolution argument [1, 9] also yields closed-form global enclosures
Lν(β) < rν(β) < Uν(β) proving σW
j (β) > σHK
j
(β) for all β > 1
3(2j + 1
2)2 + (2j + 1
2).
• Exact Manton Gaussian-plus-tail decomposition, Weierstrass super-Casimir scaling, and
automatic O(β−2) Symanzik improvement (Section 4): Integrating cos(mθ)e−βθ2/2 over
[0, π] = [0, ∞)\[π, ∞) yields an exact closed-form Gaussian core plus a non-perturbative tail
|∆j(β)| ≤2e−π2β/2/((2j +1)π2β). Using the Weierstrass product sinh √u
√u
= Q∞
k=1(1+
u
π2k2 ),
we prove in three lines that u 7→ln(sinh(√u)/√u) is strictly concave on (0, ∞), yielding the
exact opposite super-Casimir hierarchy for the Manton Gaussian core (˜σM
j (β)/˜σM
1/2(β) >
4
3j(j + 1) for all β > 0) and proving that its leading Casimir-ratio discretization error
vanishes identically at both O(β−1) and O(β−2), entering only at + 1
270(N2 −1)(N2 −4)β−3
(N = 2j + 1)—universally 15
2 β times smaller than Wilson’s −1
36(N2 −1)(N2 −4)β−2 error.
• Unique Wilson–heat-kernel crossing couplings β∗(j) on (0, ∞) (Section 5): Combining our
analytic Riccati lower bound on (0, 1
2], analytic Riccati upper bound on [βub(j), ∞), and 180-
digit zero-black-box interval branch-and-bound on [ 1
2, βub(j)], we prove that σW
j (β)−σHK
j
(β)
has a unique zero β∗(j) on (0, ∞) for each j ∈{ 1
2, 1, 3
2, 2, 5
2, 3}, certified to width 10−6.
• Computer-assisted 180-digit and zero-axiom Lean 4.36.0 certification (Section 6): All 24
comparison points (showing simultaneous σM
j
< σHK
j
< σW
j
and σW
j /σW
1/2 < 4
3j(j + 1) <
σM
j /σM
1/2) and all 6 unique crossings are certified without black-box special functions or
numerical quadrature, with all algebraic identities and cross-multiplied certificate checks
mechanically verified in standalone zero-import, zero-axiom Lean 4.36.0.
2. Exact Character Expansions of the Three 2D SU(2) Actions
In two-dimensional SU(2) lattice gauge theory with free boundary conditions on ΛL ⊂Z2 (or in
the thermodynamic limit on the infinite plane Z2), choosing an axial gauge renders every single-
plaquette holonomy Up ∈SU(2) an independent random variable with normalized probability den-
sity proportional to a class function w(Up; β) > 0. Expanding w(U; β) = P
j∈1
2 Z≥0(2j+1)cj(β)χj(U)
in irreducible characters χj(θ) = sin((2j+1)θ)
sin θ
(where U ∼diag(eiθ, e−iθ), θ ∈[0, π], and cj(β) :=
1
2j+1
R
SU(2) w(U; β)χj(U) dU), the expectation of an R×S rectangular Wilson loop in representation


ACTION UNIVERSALITY AND CASIMIR BRACKETING IN 2D SU(2) LATTICE YM
3
j factorizes identically [8, 7]:

1
2j + 1χj
WR×S

β
=
cj(β)
c0(β)
RS
,
σj(β) := −ln
cj(β)
c0(β)

,
(1)
whenever cj(β) > 0. Because pure 2D Yang–Mills theory has no local propagating gluons, the
transfer-matrix gap between the trivial sector (j = 0) and the adjoint sector (j = 1) on a periodic
cylinder of spatial circumference L equals Lσ1(β); we write mgap(β) := σ1(β) for the adjoint
transfer-matrix gap per unit spatial width (equivalently, the gap at L = 1). The exact continuum
Casimir scaling ratio for representation j ∈1
2Z≥1 relative to the fundamental (j = 1
2, C2( 1
2) = 3
4),
and the corresponding string-tension ratio and Casimir defect for action A ∈{W, HK, M}, are
Cj := C2(j)
C2( 1
2) = 4
3 j(j + 1) = N2 −1
3
,
RA
j (β) :=
σA
j (β)
σA
1/2(β),
∆RA
j (β) := RA
j (β) −Cj,
(2)
where N := 2j + 1 ∈{2, 3, 4, . . . }.
Proposition 2.1 (Exact Character Coeﬀicients of Wilson, Heat-Kernel, and Manton Actions). For
every j ∈1
2Z≥0 (with N = 2j + 1) and every β > 0:
(1) (Wilson) For wW(θ; β) = eβ cos θ,
cW
j (β) = 2
β I2j+1(β),
σW
j (β) = −ln
I2j+1(β)
I1(β)

=
2j+1
X
ν=2
−ln rν(β)

,
(3)
where Iν(β) = P∞
k=0
(β/2)ν+2k
k!(ν+k)! is the modified Bessel function of the first kind and rν(β) :=
Iν(β)/Iν−1(β) ∈(0, 1) (cf. Theorem 3.1).
(2) (Heat-Kernel) For the SU(2) heat kernel wHK(θ; β) = P
j∈1
2 Z≥0(2j + 1)e−2
β j(j+1)χj(θ) > 0,
cHK
j
(β) = exp

−2j(j + 1)
β

,
σHK
j
(β) = 2j(j + 1)
β
= N2 −1
2β
,
σHK
j
(β)
σHK
1/2(β) ≡Cj.
(4)
(3) (Manton) For wM(θ; β) = e−β
2 θ2 (θ ∈[0, π]),
cM
j (β) = 1
N
G2j(β) −G2j+2(β)

,
Gm(β) := 1
π
Z π
0
cos(mθ) e−β
2 θ2 dθ.
(5)
Proof. By the Weyl integration formula on SU(2), cj(β) =
2
πN
R π
0 sin θ sin(Nθ) w(θ; β) dθ. Using
2 sin θ sin(Nθ) = cos((N −1)θ) −cos((N + 1)θ) immediately yields (5) for wM. For wW, using
Im(β) =
1
π
R π
0 cos(mθ)eβ cos θ dθ gives cW
j (β) = IN−1(β)−IN+1(β)
N
=
2
βIN(β) by the Bessel identity
IN−1(β) −IN+1(β) =
2N
β IN(β) [11], proving (3).
Relation (4) is immediate from Peter–Weyl
orthogonality.
□
3. Wilson Action: Hyperbolic Riccati Sub-Casimir Hierarchy and Global Bounds
We now prove both our closed-form two-sided Riccati bounds for rν(β) and the exact all-coupling
strict sub-Casimir hierarchy of the Wilson action from the single first-order Bessel Riccati equation.
Theorem 3.1 (Global Two-Sided Riccati Enclosures and Weak-Coupling Domination). For every
integer ν ≥1 (setting a := ν −1
2 ≥1
2) and every β > 0,
Lν(β) :=
β
a +
p
β2 + (a + 1)2 < rν(β) < Uν(β) :=
β
a +
p
β2 + a(a + 1)
.
(6)
Consequently, for every j ∈1
2Z≥1 (setting aj := 2j + 1
2):


4
LLUÍS ERIKSSON
(1) (Explicit weak-coupling domination σW
j
> σHK
j
) Whenever β >
a2
j
3 + aj,
σW
j (β) >
2j+1
X
ν=2
−ln Uν(β)

> 2j(j + 1)
β
= σHK
j
(β).
(7)
(2) (Strong-coupling monotonicity of Lν) For every ν ≥2, the function hν(β) := β ln(1/Lν(β))
is strictly increasing on (0, 1
2], so βσW
j (β) < P2j+1
ν=2 hν( 1
2) for all β ∈(0, 1
2].
Proof. From the Bessel identities I′
ν = Iν−1 −ν
βIν and I′
ν−1 = Iν + ν−1
β Iν−1 [11], the ratio rν =
Iν/Iν−1 satisfies the Riccati ODE
r′
ν(β) = 1 −2a
β rν(β) −rν(β)2,
a = ν −1
2.
(8)
For any c > 0, set Fc(β) :=
β
a+S with S :=
p
β2 + c2. Direct differentiation gives F ′
c(β) =
aS+c2
S(a+S)2 ,
while 1 −2a
β Fc −F 2
c = (a+S)2−2a(a+S)−β2
(a+S)2
=
c2−a2
(a+S)2 . Subtracting yields the exact Riccati defect
R[Fc](β) := F ′
c(β) −

1 −2a
β Fc(β) −Fc(β)2
=
a(a + 1) −c2
S + c2
S(a + S)2
.
(9)
• Taking c2 = a(a + 1) = ν2 −1
4 (the identity 4a(a + 1) = (2ν −1)(2ν + 1) = 4ν2 −1 is
certified in Lean 4 by riccati_discriminant_identity) gives R[Uν](β) =
c2
S(a+S)2 > 0
for all β > 0.
As β →0+, rν(β) =
β
2ν + O(β3) whereas Uν(β) =
β
a+√
a(a+1) + O(β3)
with a +
p
a(a + 1) < 2a + 1 = 2ν, so rν(β) < Uν(β) for small β > 0.
At any first
crossing β0 > 0 with rν(β0) = Uν(β0), one would have r′
ν(β0) ≥U ′
ν(β0), contradicting
U ′
ν(β0) −r′
ν(β0) = R[Uν](β0) > 0. Hence rν(β) < Uν(β) for all β > 0.
• Taking c = a + 1 = ν + 1
2 gives a(a + 1) −c2 = −c, so R[Lν](β) = −c(S−c)
S(a+S)2 < 0 for all
β > 0 (since S > c).
Expanding as β →0+, rν(β) =
β
2ν −
β3
8ν2(ν+1) + O(β5) whereas
Lν(β) =
β
2ν −
β3
4ν2(2ν+1) + O(β5); since
1
8ν2(ν+1) <
1
4ν2(2ν+1) (as 2ν + 1 < 2ν + 2), we have
Lν(β) < rν(β) for small β > 0. A first crossing β0 > 0 would require r′
ν(β0) ≤L′
ν(β0),
contradicting L′
ν(β0) −r′
ν(β0) = R[Lν](β0) < 0. Hence Lν(β) < rν(β) for all β > 0.
For (1), let x := a/β > 0. Then −ln Uν(β) > a/β ⇐⇒x +
p
1 + x2 + x/β > ex ⇐⇒
x
β >
e2x −2xex −1. Expanding in power series gives
e2x −2xex −1 =
∞
X
n=3
2n −2n
n!
xn.
For every n ≥3,
2n−2n
n!
≤
1
3 (equality at n = 3, 4; at n = 5,
25−10
5!
=
11
60 <
1
3; and for all
n ≥5,
2n−2n
n!
<
2n
n! ≤
25
5! =
4
15 <
1
3 since 2n+1/(n+1)!
2n/n!
=
2
n+1 < 1), so whenever 0 < x < 1,
e2x −2xex −1 <
x3
3(1−x). Thus x
β >
x3
3(1−x) ⇐⇒3(β −a) > a2 ⇐⇒β > a2
3 + a (which also ensures
x = a/β < 1). Since a = ν −1
2 ≤aj for all ν ∈{2, . . . , 2j + 1} and P2j+1
ν=2 (ν −1
2) = 2j(j + 1),
summing over ν = 2, . . . , 2j + 1 proves (7).
For (2), differentiating hν(β) = β ln
(a + S)/β

(with c = a + 1) yields
h′
ν(β) = ln
a + S
β

−

1 −
β2
S(a + S)

.
For all ν ≥2 (a ≥3
2) and β ∈(0, 1
2], a+S
β
> 2a+1
β
≥8 > e, so ln((a + S)/β) > 1 > 1 −
β2
S(a+S),
proving h′
ν(β) > 0 on (0, 1
2].
□


ACTION UNIVERSALITY AND CASIMIR BRACKETING IN 2D SU(2) LATTICE YM
5
Theorem 3.2 (All-Coupling Strict Sub-Casimir Hierarchy of the Wilson Action). For every β > 0,
the Casimir-normalized Bessel log-ratios qν(β) := −ln rν(β)
2ν−1
satisfy
q2(β) > q3(β) > q4(β) > · · · > qν(β) > · · · .
(10)
Consequently, for every coupling β > 0, the 2D SU(2) Wilson string tensions obey the strict all-
coupling sub-Casimir hierarchy
σW
1/2(β)
C2( 1
2)
> σW
1 (β)
C2(1)
>
σW
3/2(β)
C2( 3
2)
> · · · >
σW
j (β)
C2(j)
> · · · ,
(11)
and in particular σW
j (β)/σW
1/2(β) < Cj =
4
3j(j + 1) for all j ≥1 and β > 0 (including
mW
gap(β)/σW
1/2(β) < 8
3). Furthermore, as β →∞(with N = 2j + 1 ≥3),
σW
j (β)
σW
1/2(β) −Cj = −(N2 −1)(N2 −4)
36 β2
+ O(β−3).
(12)
Proof. Set uν(β) := −ln rν(β) > 0, so rν = e−uν and r′
ν = −u′
νe−uν. Dividing the Riccati ODE (8)
by −rν transforms it identically into the hyperbolic ODE
u′
ν(β) = 2ν −1
β
−
 1
rν
−rν

= 2ν −1
β
−2 sinh
uν(β)

.
(13)
Dividing (13) by n := 2ν −1 gives, for qν(β) = uν(β)/(2ν −1) > 0,
q′
ν(β) = 1
β −2 sinh
(2ν −1)qν(β)

2ν −1
.
(14)
For every fixed q > 0, the power series sinh(nq)
n
= P∞
k=0
n2kq2k+1
(2k+1)! is strictly increasing in n > 0. As
β →0+, qν(β) = ln(2ν/β)
2ν−1
+ O(β2) satisfies qν(β) > qν+1(β) for all suﬀiciently small β > 0 (since
1
2ν−1 >
1
2ν+1). Suppose for contradiction that qν(β) = qν+1(β) =: q0 > 0 at a first point β0 > 0.
Then q′
ν(β0) ≤q′
ν+1(β0), whereas (14) gives
q′
ν(β0) −q′
ν+1(β0) = 2 sinh
(2ν + 1)q0

2ν + 1
−2 sinh
(2ν −1)q0

2ν −1
> 0,
a contradiction. This proves (10).
Now observe that σW
j (β) = P2j+1
ν=2 (2ν −1)qν(β) is a weighted average of q2(β) > q3(β) > · · · >
q2j+1(β) with positive weights wν := 2ν −1 summing to P2j+1
ν=2 (2ν −1) = (2j +1)2−1 = 4j(j +1) =
4C2(j). Adding one strictly smaller term q2j+2(β) < qν(β) (∀ν ≤2j+1) strictly lowers the weighted
average
σW
j (β)
4C2(j), proving (11).
Finally, inserting qν(β) = c1β−1+c2β−2+c3β−3+O(β−4) into (14) yields 1−2c1 = 0 =⇒c1 = 1
2,
−c1 = −2c2 =⇒c2 = 1
4, and −2c2 = −2c3 −n2c3
1
3
=⇒c3 = 1
4 −n2
48. Using the exact odd-cube sum
identity PN
ν=2(2ν −1)3 = N2(2N2 −1) −1 = (N2 −1)(2N2 + 1) (elementary induction in general;
checked in Lean 4 for N ≤11 by odd_cubes_and_symanzik_ratio), summing (2ν −1)qν(β) gives
σW
j (β) = N2 −1
2β

1 + 1
2β + 11 −2N2
24β2
+ O(β−3)

.
Dividing by σW
1/2(β) (at N = 2, where 11−8
24
= 1
8) yields
σW
j (β)
σW
1/2(β) = N2−1
3
1 −N2−4
12β2 + O(β−3)

, which
is (12).
□


6
LLUÍS ERIKSSON
4. Manton Action: Exact Gaussian Decomposition, Weierstrass Super-Casimir
Scaling, and Automatic O(β−2) Improvement
We now analyze the Manton geodesic quadratic action wM(θ; β) = e−β
2 θ2 and prove that it lies
on the exact opposite side of the heat-kernel action from Wilson, while achieving automatic O(β−2)
Symanzik improvement for all string-tension ratios.
Theorem 4.1 (Exact Manton Gaussian-Plus-Tail Decomposition). For every j ∈
1
2Z≥0 (with
N := 2j + 1) and every β > 0,
cM
j (β) = 2 sinh(N/β)
N√2πβ
exp

−2j2 + 2j + 1
β

|
{z
}
=: ˜cM
j (β)
−∆j(β),
(15)
where the non-perturbative tail ∆j(β) satisfies the explicit elementary bound


∆j(β)


 ≤2 e−π2
2 β
Nπ2β .
(16)
Proof. Splitting [0, π] = [0, ∞) \ [π, ∞) in (5) gives Gm(β) =
1
π
R ∞
0 cos(mθ)e−β
2 θ2 dθ −Tm(β) =
1
√2πβe−m2
2β −Tm(β), where Tm(β) := 1
π
R ∞
π cos(mθ)e−β
2 θ2 dθ. Substituting m = 2j and m = 2j +
2 into cM
j (β) =
1
N (G2j(β) −G2j+2(β)) and factoring e−2j2
β −e−2(j+1)2
β
= 2 sinh( 2j+1
β )e−2j2+2j+1
β
gives (15) with ∆j(β) = 1
N (T2j(β) −T2j+2(β)). Since | cos(mθ)| ≤1 and 1 ≤θ/π on [π, ∞),
|Tm(β)| ≤1
π
Z ∞
π
θ
π e−β
2 θ2 dθ = e−π2
2 β
π2β ,
so |∆j(β)| ≤1
N (|T2j| + |T2j+2|) ≤2e−π2β/2
Nπ2β .
□
Define the Gaussian-core Manton string tension ˜σM
j (β) := −ln
˜cM
j (β)/˜cM
0 (β)

.
Directly
from (15) (since (2j2 + 2j + 1) −1 = 2j(j + 1)),
˜σM
j (β) = 2j(j + 1)
β
−ln
 sinh(N/β)
N sinh(1/β)

= σHK
j
(β) −ln
 sinh(N/β)
N sinh(1/β)

.
(17)
Theorem 4.2 (Weierstrass Super-Casimir Hierarchy and Automatic O(β−2) Improvement). For
every β > 0 and every j ∈1
2Z≥1 (N = 2j + 1):
(1) (Strict core domination ˜σM
j < σHK
j
) ˜σM
j (β) < σHK
j
(β) for all β > 0.
(2) (All-β strict super-Casimir hierarchy of the Manton core)
˜σM
1/2(β)
C2( 1
2)
< ˜σM
1 (β)
C2(1)
<
˜σM
3/2(β)
C2( 3
2)
< · · · <
˜σM
j (β)
C2(j)
< · · · ,
(18)
and in particular ˜σM
j (β)/˜σM
1/2(β) > Cj = 4
3j(j + 1) for all j ≥1 and all β > 0.
(3) (Automatic O(β−2) Symanzik improvement of the full Manton action) As β →∞, for every
j ∈1
2Z≥2 (N = 2j + 1 ≥3),
σM
j (β)
σM
1/2(β) −Cj = +(N2 −1)(N2 −4)
270 β3
+ O(β−4),
(19)


ACTION UNIVERSALITY AND CASIMIR BRACKETING IN 2D SU(2) LATTICE YM
7
so the O(β−1) and O(β−2) Casimir-breaking artifacts vanish identically, and the asymptotic
Wilson-to-Manton discretization error ratio is universally
lim
β→∞
1
β


σW
j (β)/σW
1/2(β) −Cj
σM
j (β)/σM
1/2(β) −Cj


 = 270
36 = 15
2
∀j ∈1
2Z≥2.
(20)
Proof. (1) Set x := 1/β > 0. By the identity sinh(Nx)
sinh x
= PN−1
k=0 e(N−1−2k)x, pairing k with N −1 −k
and applying cosh((N −1 −2k)x) > 1 for every 2k̸ = N −1 gives sinh(Nx)
N sinh x > 1 for every N ≥2 and
x > 0, whence ln sinh(Nx)
N sinh x > 0 and ˜σM
j (β) < σHK
j
(β).
(2) Define ψ(t) := ln sinh t
t
for t > 0, so ln sinh(Nx)
N sinh x = ψ(Nx)−ψ(x). By (17) and 4C2(j) = N2 −1,
˜σM
j (β)
4C2(j) = x
2 −ψ(Nx) −ψ(x)
N2 −1
= x
2 −x2 ψ(
√
N2x2) −ψ(
√
x2)
N2x2 −x2
.
By Euler’s Weierstrass product sinh √u
√u
= Q∞
k=1
1 +
u
π2k2

for u > 0,
ψ(√u) =
∞
X
k=1
ln

1 +
u
π2k2

=⇒
d2
du2 ψ(√u) = −
∞
X
k=1
1
(π2k2 + u)2 < 0
∀u > 0.
Thus u 7→ψ(√u) is strictly concave on (0, ∞), so its secant slope
ψ(
√
N2x2)−ψ(
√
x2)
N2x2−x2
is strictly
decreasing in N ∈{2, 3, 4, . . . }. Subtracting from x
2 yields that ˜σM
j (β)/(4C2(j)) is strictly increasing
in j, proving (18).
(3) Expanding ψ(t) = t2
6 −t4
180 + O(t6) as t →0+ gives
˜σM
j (β) = N2 −1
2β
−N2 −1
6β2
+ N4 −1
180β4 + O(β−6) = N2 −1
2β

1 −1
3β + N2 + 1
90β3
+ O(β−5)

.
Because the non-perturbative tail (16) modifies σM
j (β) −˜σM
j (β) by O(β1/2e−π2β/2) = o(β−m) for
every m ≥1 (since ˜cM
j (β) ≍β−3/2 while |∆j(β)| = O(β−1e−π2β/2)), dividing σM
j (β) by σM
1/2(β) (at
N = 2, where N2+1
90
= 5
90) yields
σM
j (β)
σM
1/2(β) = N2 −1
3

1 + N2 −4
90β3
+ O(β−4)

= Cj + (N2 −1)(N2 −4)
270 β3
+ O(β−4),
proving (19), and comparing with (12) yields (20) (with 270 × 2 = 36 × 15 certified in Lean 4).
□
Remark 4.3 (Strong-coupling sign of full Manton character coeﬀicients). Unlike the strictly positive
Gaussian core ˜cM
j (β) > 0, the non-perturbative boundary truncation ∆j(β) at θ = π can render the
full Manton character coeﬀicient cM
j (β) non-positive at suﬀiciently strong coupling (for example,
cM
1 (0.1) < 0 and cM
2 (0.5) < 0). This is why our all-β Theorem 4.2(1)–(2) is stated for the Gaussian
core ˜σM
j (β), whereas Table 1 operates in the regime β > β∗(j) where strict positivity cM
j (β) > 0 of
the full Manton coeﬀicient is rigorously certified via (15)–(16).
5. Unique Wilson–Heat-Kernel Crossing Couplings on (0, ∞)
At strong coupling (β →0+), σW
j (β) ∼2j ln(1/β) ≪
2j(j+1)
β
= σHK
j
(β), whereas at weak
coupling (β >
a2
j
3 + aj), Theorem 3.1(1) proves σW
j (β) > σHK
j
(β). Defining
gj(β) := β
σW
j (β) −σHK
j
(β)

= −β ln
I2j+1(β)
I1(β)

−2j(j + 1),
(21)
we prove that gj(β) has a unique zero β∗(j) on the entire half-line (0, ∞) for each j ∈{ 1
2, 1, 3
2, 2, 5
2, 3}.


8
LLUÍS ERIKSSON
Theorem 5.1 (Certified Unique Crossing Couplings β∗(j) on (0, ∞)). For each j ∈{ 1
2, 1, 3
2, 2, 5
2, 3},
the equation σW
j (β) = σHK
j
(β) admits a unique solution β∗(j) ∈(0, ∞), enclosed within the width-
10−6 interval [β−
∗(j), β+
∗(j)] listed in Table 2, with σW
j (β) < σHK
j
(β) for all β ∈(0, β∗(j)) and
σW
j (β) > σHK
j
(β) for all β ∈(β∗(j), ∞). Moreover, the crossing couplings are strictly increasing in
j:
β∗( 1
2) < β∗(1) < β∗( 3
2) < β∗(2) < β∗( 5
2) < β∗(3).
Proof. Fix j ∈{ 1
2, 1, 3
2, 2, 5
2, 3} and partition (0, ∞) into four regions using the integer up-
per threshold βub(j) := ⌊a2
j/3 + aj⌋+ 1 >
a2
j
3 + aj (aj = 2j + 1
2, checked in Lean 4 by
all_6_unique_crossings_verified):
(1) On (0, 1
2]: by Theorem 3.1(2), βσW
j (β) < P2j+1
ν=2 hν( 1
2). Direct 180-digit mpmath.iv evalua-
tion confirms P2j+1
ν=2 hν( 1
2) < 2j(j + 1), so gj(β) < 0 everywhere on (0, 1
2].
(2) On [βub(j), ∞): Theorem 3.1(1) proves gj(β) > 0 analytically everywhere on [βub(j), ∞).
(3) On [β−
∗(j), β+
∗(j)]: using zero-black-box Bessel power series In(β) = PK−1
k=0
(β/2)n+2k
k!(n+k)! +
[0, RK] (K = 160, with tK
:=
(β/2)n+2K
K!(n+K)!
and geometric remainder RK
≤tK/(1 −
(β/2)2
(K+1)(n+K+1))), 180-digit interval evaluation verifies gj(β−
∗(j)) < 0, gj(β+
∗(j)) > 0,
and strict positivity of the exact derivative
g′
j(β) = σW
j (β) + 2j −β
 I2j(β)
I2j+1(β) −I0(β)
I1(β)

≥g′
lb(j) > 0
throughout the entire interval [β−
∗(j), β+
∗(j)], establishing existence and uniqueness of
β∗(j) ∈(β−
∗(j), β+
∗(j)).
(4) On [ 1
2, β−
∗(j)] and [β+
∗(j), βub(j)]: adaptive interval branch-and-bound in the Python cer-
tifier (certify_action_universality.py) partitions each interval into finitely many sub-
boxes (counts listed in Table 2) and verifies gj < 0 on every left subbox and gj > 0 on every
right subbox, ruling out all other zeros on (0, ∞).
Strict ordering β+
∗( 1
2) < β−
∗(1) < · · · < β−
∗(3) is checked mechanically in Lean 4.
□
6. Certified Comparison Tables, Visual Comparison, and Zero-Axiom Lean 4 Audit
Combining Theorems 3.1, 3.2, 4.1, 4.2, and 5.1 with 180-digit outward-rounded mpmath.iv inter-
val arithmetic (zero black-box special functions, zero quadrature, direct mp.floor/mp.ceil outward
integer rounding) yields 24 certified comparison points (Table 1) and 6 certified unique crossings
(Table 2), illustrated in Figure 1.
Remark 6.1 (Scope of Mechanical Verification in Zero-Axiom Lean 4.36.0). The standalone
zero-import Lean file ActionUniversalityCerts.lean (in src/lean/) compiles under lean
-DwarningAsError=true with exit code 0, and #print axioms confirms that all five theorems
depend on zero axioms (not even propext, Quot.sound, or Classical.choice):
• riccati_discriminant_identity: exact N-identity (2n + 1)(2n + 3) + 1 = 4(n + 1)2
underlying Theorem 3.1;
• odd_cubes_and_symanzik_ratio: exact odd-cube sum identity PN−1
k=0 (2k+1)3+N2 = 2N4
(N ≤11) and universal improvement ratio 270 × 2 = 36 × 15;
• total_certificate_counts and all_24_action_comparisons_verified:
exact cross-
multiplied integer verification of every row in Table 1 (σM
j
< σHK
j
< σW
j , opposite-side
Casimir bracketing RW
j
< Cj < RM
j , and ≥14× improvement);
• all_6_unique_crossings_verified: exact integer verification of all six crossings in Ta-
ble 2 (width-10−6 brackets, strict Riccati thresholds 12βub > (4j + 1)2 + 6(4j + 1), g′
lb > 0,
and strict monotonicity β∗( 1
2) < · · · < β∗(3)).


ACTION UNIVERSALITY AND CASIMIR BRACKETING IN 2D SU(2) LATTICE YM
9
(a) Glueball Ratio σ1/σ1/2 vs. Exact 8/3
2
4
6
10
20
50
2.40
2.50
2.60
8/3
2.70
Manton (> 8/3)
Heat-Kernel (8/3)
Wilson (< 8/3)
Bare coupling β (log scale)
Ratio R1(β) = σ1/σ1/2
(b) Universal Error Ratio |∆RW/∆RM|
4
10
20
30
40
50
0
100
200
300
400
j = 1 (certified LB)
j = 2 (certified LB)
Asymptotic 15
2 β
Bare coupling β
Error ratio |∆RW/∆RM|
Figure 1. Exact action comparison in 2D SU(2) lattice Yang–Mills theory from
Table 1. (a) Opposite-side bracketing of the continuum adjoint-to-fundamental ten-
sion ratio R1 = mgap/σ1/2 = 8
3 by the Wilson (< 8
3, O(β−2)) and Manton (> 8
3,
O(β−3)) actions. (b) Certified lower bounds on the Wilson-to-Manton Casimir error
ratio |∆RW
j /∆RM
j | collapsing onto the universal asymptotic law 15
2 β across repre-
sentations j ≥1.
Table 1. All 24 rigorously certified action-comparison points (180-digit zero-
quadrature mpmath.iv + zero-axiom Lean 4.36.0), with RA
j
:= σA
j /σA
1/2 and im-
provement factor |∆RW
j /∆RM
j |.
Upper bounds (σM
j , RW
j ) are rounded strictly
upward and lower bounds (σW
j , RM
j , improvement factor) strictly downward, cer-
tifying σM
j
< σHK
j
< σW
j
on all 24 rows and opposite-side Casimir bracketing
RW
j
< Cj < RM
j on all 18 rows with j ≥1.
j
β
σM
j
(UB)
σHK
j
(exact)
σW
j
(LB)
RW
j
(UB)
Cj
RM
j (LB)
Impr. (LB)
1/2
2
0.629943
3/4
0.836723
—
1
—
—
1/2
4
0.344071
3/8
0.418478
—
1
—
—
1/2
6
0.236175
1/4
0.270856
—
1
—
—
1/2
10
0.145009
3/20
0.157607
—
1
—
—
1/2
20
0.073751
3/40
0.076894
—
1
—
—
1/2
50
0.029801
3/100
0.030301
—
1
—
—
1
2
1.691089
2
2.011819
2.404402
8/3
2.684251
14.30×
1
4
0.918343
1
1.073082
2.564249
8/3
2.669055
42.86×
1
6
0.629968
2/3
0.710260
2.622280
8/3
2.667375
62.65×
1
10
0.386711
2/5
0.418055
2.652515
8/3
2.666818
93.16×
1
20
0.196670
1/5
0.204809
2.663522
8/3
2.666685
167.35×
1
50
0.079467
2/25
0.080789
2.666200
8/3
2.666667
391.70×
3/2
4
1.723956
15/8
1.930206
4.612440
5
5.010476
36.99×
3/2
6
1.181619
5/4
1.304861
4.817541
5
5.003150
57.91×
3/2
10
0.725141
3/4
0.778291
4.938176
5
5.000680
90.84×
3/2
20
0.368759
3/8
0.383390
4.985938
5
5.000084
166.49×
3/2
50
0.149001
3/20
0.151443
4.997900
5
5.000005
391.42×
2
6
1.891452
2
2.040971
7.535256
8
8.008688
53.49×
2
10
1.160342
6/5
1.234521
7.832903
8
8.001894
88.18×
2
20
0.590022
3/5
0.612150
7.960938
8
8.000236
165.40×
2
50
0.238401
6/25
0.242233
7.994126
8
8.000015
391.06×
5/2
10
1.692371
7/4
1.782508
11.309820
35/3
11.670848
85.32×
5/2
20
0.860462
7/8
0.890488
11.580687
35/3
11.667190
164.11×
5/2
50
0.347668
7/20
0.353121
11.653631
35/3
11.666700
390.61×


10
LLUÍS ERIKSSON
Table 2. Certified unique Wilson–heat-kernel crossing couplings β∗(j) on (0, ∞) for
j ∈{ 1
2, 1, 3
2, 2, 5
2, 3} (Theorem 5.1), with certified derivative lower bound g′
lb(j) > 0
on [β−
∗, β+
∗], analytic Riccati upper threshold βub(j) >
a2
j
3 +aj, and adaptive interval
subbox counts certifying gj < 0 on [ 1
2, β−
∗] and gj > 0 on [β+
∗, βub].
j
Certified bracket [β−
∗(j), β+
∗(j)]
g′
lb(j) on bracket
Riccati βub(j)
Subboxes (left + right)
1/2
[1.166259, 1.166260]
0.387876
3
124 + 149
1
[1.943144, 1.943145]
0.430656
5
180 + 225
3/2
[3.031022, 3.031023]
0.349599
8
285 + 457
2
[4.485071, 4.485072]
0.263217
12
528 + 817
5/2
[6.300917, 6.300918]
0.200212
16
983 + 1356
3
[8.460822, 8.460823]
0.155829
21
1452 + 2596
All transcendental evaluations (zero-black-box Bessel power series with geometric remainder bounds,
Manton Gaussian-plus-tail bounds, and adaptive branch-and-bound sign certification) are exe-
cuted at 180-digit precision in certify_action_universality.py and cross-checked against 60-
digit quadrature, reference Bessel values, Lean table parity, and exact LaTeX table parity in
test_action_universality.py (4/4 tests passing).
7. Discussion
The hyperbolic Riccati ODE (14) and Weierstrass concavity of ln(sinh(√u)/√u) provide an
unexpectedly transparent explanation for why the Wilson and Manton actions bracket exact Casimir
scaling from opposite sides in 2D SU(2) Yang–Mills theory, and why the Manton geodesic action
automatically eliminates O(β−2) Casimir-breaking discretization artifacts—improving the glueball-
to-string-tension ratio mgap/σ1/2 toward
8
3 by a universal factor
15
2 β (exceeding 391× at β =
50). Extending these exact all-coupling comparisons to 2D SU(N) (N ≥3) via Weyl-determinant
character ratios and to d ≥3 via cluster-expansion / character-expansion perturbations around the
2D plaquette weights are natural directions for future work.
References
1. Donald E. Amos, Computation of modified Bessel functions and their ratios, Mathematics of Computation 28
(1974), no. 125, 239–251.
2. Jean-Michel Drouffe, Transitions and duality in gauge lattice systems, Physical Review D 18 (1978), no. 4,
1174–1182.
3. Lluís Eriksson, Constructive glueball-to-string-tension ratio bounds in lattice Yang–Mills theory, AIRR Preprint
ARR-2026-7Q0QKC6WC58YMAN6, 2026.
4.
, Constructive k-string tension bounds and rigorous exclusion of Casimir and sine-law scaling in strong-
coupling lattice Yang–Mills theory, AIRR Preprint ARR-2026-2EV2GBS5C88TBS0C, 2026.
5. Christian B. Lang, Claudio Rebbi, Per Salomonson, and Bo-Sture Skagerstam, The transition from strong coupling
to weak coupling in the SU(2) lattice gauge theory, Physics Letters B 101 (1981), no. 3, 173–179.
6. Nicholas S. Manton, An alternative action for lattice gauge theories, Physics Letters B 96 (1980), no. 3–4, 328–330.
7. Pietro Menotti and Enrico Onofri, The action of SU(N) lattice gauge theory in terms of the heat kernel on the
group manifold, Nuclear Physics B 190 (1981), no. 2, 288–300.
8. Alexander A. Migdal, Recursion equations in gauge field theories, Soviet Physics JETP 42 (1975), no. 3, 413–418.
9. Javier Segura, Bounds for ratios of modified Bessel functions and associated Turán-type inequalities, Journal of
Mathematical Analysis and Applications 374 (2011), no. 2, 516–528.
10. Kurt Symanzik, Continuum limit and improved action in lattice theories. I. Principles and φ4 theory, Nuclear
Physics B 226 (1983), no. 1, 187–204.
11. George Neville Watson, A treatise on the theory of bessel functions, 2nd ed., Cambridge University Press, 1944.
12. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.


ACTION UNIVERSALITY AND CASIMIR BRACKETING IN 2D SU(2) LATTICE YM
11
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-3A2NH636EK9JHSCH/
