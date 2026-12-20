# Fertility-Structured Population Models

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-13Z6GJF8998KXBKM/](https://airr.science/papers/ARR-2026-13Z6GJF8998KXBKM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-13Z6GJF8998KXBKM/ARR-2026-13Z6GJF8998KXBKM-v1.pdf](https://airr.science/papers/ARR-2026-13Z6GJF8998KXBKM/ARR-2026-13Z6GJF8998KXBKM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-13Z6GJF8998KXBKM` (`v1`) · **Date:** `2026-12-14` · **License:** `CC-BY-4.0`
- **Authors:** Daniel Maxin
- **Subjects:** Mathematical biology, Dynamical systems
- **Keywords:** fertility-structured population models, multistability, hyperbolic sinks, renewal polynomials, Routh stability, complex-product ordering inequality
- **AIRR-RATING-1.4 Screening:** 6.57/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202613z6gjf8998kxbkm.v1](https://n2t.net/ark:/77985/a1arr202613z6gjf8998kxbkm.v1)

## How to Cite

> Daniel Maxin (2026). Fertility-Structured Population Models. AIRR.SCIENCE, ARR-2026-13Z6GJF8998KXBKM (v1). https://airr.science/papers/ARR-2026-13Z6GJF8998KXBKM/

```bibtex
@article{arr_2026_13z6gjf8998kxbkm,
  author  = {Daniel Maxin},
  title   = {{Fertility-Structured Population Models}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-13Z6GJF8998KXBKM (v1)},
  url     = {https://airr.science/papers/ARR-2026-13Z6GJF8998KXBKM/},
}
```

## Abstract

We study a population model with irreversible progression through n successive fertility grades. We establish sharp bounds of 2n - 1 positive equilibria and n locally exponentially stable positive equilibria, with simultaneous attainment for any prescribed reproductive participation weights. We give a sharp fertility condition (f_n >= 1/2) that excludes multiple positive equilibria and sufficient stability conditions valid in any dimension. We establish that positive equilibria corresponding to roots of the scalar equilibrium function with positive slopes are unstable, whereas those corresponding to roots with negative slopes are locally exponentially stable for up to fourteen grades. Thus, n = 15 is the smallest number of grades for which this latter conclusion can fail, demonstrated by an exactly certified rational fifteen-grade counterexample.

## Full Text

Fertility-Structured Population Models
Daniel Maxin
December 13, 2026

Abstract
We study a population model with irreversible progression through n successive fertility
grades. We establish sharp bounds of 2n − 1 positive equilibria and n locally exponentially
stable positive equilibria, with simultaneous attainment for any prescribed reproductive
participation weights. We give a sharp fertility condition that excludes multiple positive
equilibria and sufficient stability conditions valid in any dimension. We establish that positive
equilibria corresponding to roots of the scalar equilibrium function with positive slopes are
unstable, whereas those corresponding to roots with negative slopes are locally exponentially
stable for up to fourteen grades. Thus, n = 15 is the smallest number of grades for which this
latter conclusion can fail.

Preface
The subject of this monograph is the relation between the scalar equilibrium equation of a
fertility-structured population model and the local stability of its positive equilibria. It is already
known that differences in reproductive ability between groups may give rise to bistability. In
this monograph we show that a chain with an arbitrary number of decreasing fertility grades
may give rise to multiple stable positive equilibria. When the corresponding roots of the scalar
equilibrium equation are simple, stable and unstable equilibria alternate for up to fourteen grades.
By means of a counterexample, we show that n = 15 is the smallest number of grades for which
this alternating stability pattern can fail. Thus, beyond fourteen grades, the scalar equilibrium
equation alone is no longer sufficient in general to determine local stability.
The analysis herein proceeds from the equilibrium reduction to an equivalent system in
proportions and makes use of classical results from ordinary differential equations, matrix analysis,
Laplace transforms and polynomial theory. For convenience and to help with the exposition
these are stated in Section 2 with bibliographic references. The background section is more
extensive than usual to make the monograph self-contained. Elementary consequences needed
for the subsequent proofs are established within that section. In particular, the rational factors
of the characteristic equation are derived from homogeneous and particular solutions of linear
differential equations and from their Laplace transforms.

1


Contents
1 Introduction: biological motivation and relationship to prior work

4

2 Preliminaries
2.1 Autonomous systems and local stability . . . . . . . . . . . . . . . . . . . . . . .
2.2 Existence, positive invariance and equilibrium continuation . . . . . . . . . . . .
2.3 Solutions of forced first-order linear equations . . . . . . . . . . . . . . . . . . . .
2.4 Laplace transforms and convolution . . . . . . . . . . . . . . . . . . . . . . . . . .
2.5 Sinusoidal particular solutions and complex products . . . . . . . . . . . . . . . .
2.6 Matrix exponentials and resolvents . . . . . . . . . . . . . . . . . . . . . . . . . .
2.7 Extension to forced linear systems . . . . . . . . . . . . . . . . . . . . . . . . . .
2.8 Elementary inequalities . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
2.9 Metzler matrices and positive linear systems . . . . . . . . . . . . . . . . . . . . .
2.10 Gershgorin disks and a positive-vector stability test . . . . . . . . . . . . . . . . .
2.11 Resolvent estimates for a bidiagonal chain . . . . . . . . . . . . . . . . . . . . . .
2.12 Rank-one perturbations and positive-feedback bounds . . . . . . . . . . . . . . .
2.13 Homogeneity, radial eigenvalues, and the scalar slope . . . . . . . . . . . . . . . .
2.14 Characteristic polynomials and Routh root counting . . . . . . . . . . . . . . . .
2.15 Polynomial signs and exact real-root counting . . . . . . . . . . . . . . . . . . . .
2.16 Continuity of roots . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

6
7
7
8
9
11
14
15
16
17
17
18
19
20
21
22
23

3 Model and the scalar equilibrium reduction
3.1 From the logistic equation to the fertility chain . . . . . . . . . . . . . . . . . . .
3.2 Composition and abundance are separate variables . . . . . . . . . . . . . . . . .
3.3 Equilibrium proportions and scalar reduction . . . . . . . . . . . . . . . . . . . .
3.4 A two-grade equilibrium . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

25
25
28
29
31

4 Number and stability of positive equilibria
4.1 Sharp bounds on the number of equilibria and sinks . . . . . . . . . . . . . . . .
4.2 A fertility condition preventing multiple equilibria . . . . . . . . . . . . . . . . .

32
32
41

5 Stability criteria for arbitrary numbers of grades
5.1 Composition feedback and exact resolvent . . . . . . . . . . . . . . . . . . . . . .
5.2 The characteristic equation and the scalar slope . . . . . . . . . . . . . . . . . . .
5.3 Characteristic polynomials for two and three grades . . . . . . . . . . . . . . . .

42
43
48
50

6 Universal downward-slope stability through fourteen grades
6.1 Signed characteristic polynomials . . . . . . . . . . . . . . . . . . . . . . . . . . .
6.2 A sharp ordering inequality for complex products . . . . . . . . . . . . . . . . . .
6.3 A stability theorem for the normalized one-sign-change renewal polynomial . . .
6.4 Application to the demographic model . . . . . . . . . . . . . . . . . . . . . . . .

50
51
53
63
64

7 A fully admissible fifteen-grade instability

66

2


8 Biological interpretation of the mathematical results
8.1 Reproductive stages and the meaning of the nonlinear feedback . . . . . . . . . .
8.2 Multiple positive equilibria and dependence on reproductive composition . . . . .
8.3 A model-specific threshold for uniqueness . . . . . . . . . . . . . . . . . . . . . .
8.4 The stability role of a chain of reproductive stages . . . . . . . . . . . . . . . . .
8.5 An empirical question suggested by the sharp threshold . . . . . . . . . . . . . .
8.6 Population size after fertility management . . . . . . . . . . . . . . . . . . . . . .

68
69
69
69
70
70
71

9 Illustrative application: reproductive impairment and nonlethal pest management
71
9.1 Biological motivation and scope of the example . . . . . . . . . . . . . . . . . . . 71
9.2 A three-grade intervention leading to a lower positive equilibrium . . . . . . . . . 71
9.3 Effective equilibrium population size and the meaning of carrying capacity . . . . 74
10 An exact three-grade illustration of maximal multistability

74

11 Conclusions

75

A An auditable record of AI-assisted counterexample discovery
A.1 Chronological research log . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
A.2 An exact three-grade illustration of sharpness . . . . . . . . . . . . . . . . . . . .
A.3 Why the numerical search could be reduced . . . . . . . . . . . . . . . . . . . . .
A.4 How the counterexamples were compressed . . . . . . . . . . . . . . . . . . . . .
A.5 Reproducibility and limits of the AI-assisted workflow . . . . . . . . . . . . . . .
A.6 Exact integer and rational checks of the ordered-filter certificate . . . . . . . . .
A.7 Exact rational certificate of the physical fifteen-grade witness . . . . . . . . . . .
A.8 Targeted literature comparison and scope of the priority claim . . . . . . . . . . .

76
76
77
77
79
79
80
81
83

3


1

Introduction: biological motivation and relationship to prior
work

In demography, individuals may differ considerably in their ability to reproduce. Such differences
may be due to their physiological state, their reproductive history, or the number and severity
of previous events affecting their fertility. In these situations, it may be more appropriate to
classify individuals according to successive reproductive grades. Demographic models in which
physiological state and age are treated separately have been considered in [1]. In humans, for
example, the Stages of Reproductive Aging Workshop (STRAW+10) provides a classification of
reproductive stages based on menstrual and endocrine criteria [2]. Of course, such a classification
does not imply that fertility changes abruptly at certain ages. The grades provide an approximation
of the continuum of changes in the reproductive condition of individuals.
Another example is provided by mosquitoes. A female Aedes aegypti goes through successive
gonotrophic cycles, each involving a blood meal, egg development, and oviposition. In their
laboratory experiments, Joy et al. [3] observed a decrease in egg production over successive
reproductive cycles. They also compared the egg production of females that began their first cycle
at different ages. This allows one to distinguish experimentally between the effects of reproductive
history and chronological age, although the two effects are not necessarily independent in general.
More recently, David et al. [5] observed a decrease in both fecundity and egg-hatching success
with the number of gonotrophic cycles. Their results suggest that the decrease in fertility is
associated with reproductive history rather than simply with the age of the mosquito. They also
found reduced deposition of several maternal transcripts in embryos from later cycles. Thus,
successive reproductive events may be used to distinguish between individuals of similar age but
with different reproductive histories. An example of a differential equation model incorporating
such stages is given by Ngwa et al. [6], who included the gonotrophic cycles in a model of malaria
vectors. Another example, in the case of humans, is the loss of reproductive ability following
repeated infections. In longitudinal studies of pelvic inflammatory disease, Weström [7] and
Weström et al. [8] found an increased risk of tubal obstruction or tubal-factor infertility associated
with the number and severity of inflammatory episodes. In this case, too, one may classify
individuals according to the extent of cumulative reproductive damage rather than their age.
These examples motivate the use of an irreversible, finite-stage approximation. In our model,
the transition rates between successive grades are constant per-capita rates. Hence, the time
spent by an individual in a given grade need not be the same for all individuals. Since the
newly recruited individuals enter the first fertility grade, recruitment represents entry into the
reproductive population considered in the model. Depending on the application, this may implicitly
account for a juvenile stage not modeled separately, rather than represent the immediate birth of a
reproductively mature individual. We consider one reproductive population without distinguishing
between females and males or assuming that the sex-specific parameters are equal. We distinguish
between the reproductive competence of individuals and their participation in reproduction: pi is
the participation weight of grade i, whereas fi is its relative intrinsic reproductive competence.
Let x = (x1 , . . . , xn )T , where xi is the number of individuals of grade i. Let
M (x) =

n
X

pi xi ,

q(x) =

i=1

Pn

i=1 fi pi xi

M (x)

(M (x) > 0).

We assume a population-composition effect in recruitment. More precisely, the realized per-capita
contribution to recruitment of an individual in grade i is bi (x) = βpi fi q(x). The total recruitment
4


is therefore
B(x) =

n
X

bi (x)xi = β M (x)q(x) = β
2

i=1

P

i fi pi xi

P

i pi xi

2

.

The biological assumption behind this frequency-dependent recruitment function is that reproductive success depends on the competence of the individual and on the mean competence of those
participating in reproduction. Such a dependence is not necessarily present in conventional one-sex
demographic models. In particular, we are interested in the changes in population dynamics
induced by the additional factor q in the recruitment contribution.
There is also an encounter interpretation of the recruitment function. Suppose that the
number of reproductive opportunities is proportional to M and that two independently sampled
reproductive contributions each succeed with mean probability q, yielding the factor q 2 . This
interpretation may be suitable for idealized populations in which individuals can supply either
reproductive contribution, but it is not required in deriving our single-population model. In
particular, the recruitment function should not be confused with the two-sex harmonic-mean
function 2F M/(F + M ). Female Aedes, for example, can store sperm across gonotrophic cycles [4,
Fig. 3B–C]. The studies mentioned above therefore provide a motivation for the fertility grades,
but not necessarily for repeated random pairing or the particular recruitment function we use.
We also point out that none of these studies establishes the existence of the large number of
stable coexisting equilibria that we obtain below. Our purpose is to study what demographic
behavior is possible under our recruitment assumption rather than to predict the dynamics of a
particular species.
Multiple demographic equilibria have also been studied in two-sex models with nonlinear
mating functions. Pollak [12] established existence and stability results using a birth matrix and
a mating rule and gave examples of multiple nontrivial equilibria. Caswell and Weeks [13] showed
that more complicated dynamics may occur in two-sex projection models. For continuous-time
and stage-specific models, see also Yang and Milner [14], Shyu and Caswell [17, 18], and Sundelöf
and Åberg [16]. These studies are relevant to the nonlinear dependence of reproduction on
population composition. However, our recruitment function is formulated directly for a single
population and is not obtained by imposing symmetry on a two-sex model.
The model studied here is motivated primarily by the reduced-fertility logistic model of Maxin,
Milner and Sega [11]. That model distinguishes between juveniles, adults with full fertility, and
older adults with reduced fertility. Bistability was shown to occur, with an alternating pattern
of sinks and saddles. In a different age-structured two-sex matching model, Montgomery [15]
obtained examples of multiple equilibria and numerical examples of cycles. Skakauskas [19]
obtained a local stability classification of separable solutions for certain age–sex models with
harmonic-mean recruitment. In the present paper we consider an arbitrary number n of successive
positive-fertility grades. We assume that fertility is strictly decreasing from one grade to the next,
while the participation weight in each grade is positive and can be chosen independently. This
distinction is important both for the construction that attains the upper bounds and for the
analysis of the signs of the marginal recruitment terms.
The fact that age structure and delayed fecundity feedback may alter the stability of population
equilibria is well known (see, for example, Cushing [20, 21]). The role of marginal demographic
sensitivities in local stability was studied by Weinstock and Rorres [22]. Related stability results
for feedback systems were obtained by Thron [23, 24], Arcak and Sontag [26], and Sontag [25].
The main contribution of the present article is to establish a precise relationship between the
number of fertility grades, the multiplicity of positive equilibria, and their local stability. In
5


particular, we obtain sharp bounds on the number of positive equilibria and stable positive
equilibria for arbitrary prescribed participation weights. Perhaps more surprisingly, we show
that the slope of the scalar equilibrium function determines local stability at simple roots for
populations with up to fourteen fertility grades, but not necessarily for populations with fifteen or
more grades. The feedback structure considered here differs from the terminal inhibitory coupling
studied by Thron in that recruitment depends on all fertility grades and may have both positive
and negative marginal contributions. The main distinction from earlier results is summarized in
the following remark.
Remark 1.1. Rather than establishing another instance in which reproductive delays may cause
instability, we identify the smallest dimension at which a particular stability criterion ceases to
be universally valid.
Our main results are as follows. First, we show that the upper bounds of 2n − 1 positive
equilibria and n hyperbolic positive sinks can be attained simultaneously for any prescribed
strictly positive participation vector. Second, we give sufficient conditions for local stability which
are valid for any number of fertility grades. Finally, we show that every simple downward crossing
of the scalar equilibrium equation corresponds to a hyperbolic sink for 2 ≤ n ≤ 14, regardless
of the ordering of the participation weights or the transition rates. A rather surprising result
is that this property no longer holds in general for fifteen grades. We construct an admissible
model with rational parameters in which a downward crossing corresponds to an equilibrium with
two non-real unstable eigenvalues. Therefore the smallest dimension in which this instability can
occur is exactly 15. We also illustrate a possible connection between the transition mechanism
considered in our model and fertility-based pest management.
Throughout the paper, the stability results refer to the local stability of strictly positive
equilibria of the full density-regulated system. We give detailed proofs and review the spectraltheory results needed for them in Section 2. In an appendix we also describe the role of numerical
counterexample searches in formulating the subsequent exact results. The purpose of this appendix
is to document the discovery and verification process.

2

Preliminaries

In this section we summarize several definitions, theorems and properties that are used in proving
the main results. Vectors are denoted by bold lowercase letters, for example x = (x1 , . . . , xm )T
and g; Greek vector symbols are similarly bold, for example γ. A vector is a column unless
explicitly transposed; gT denotes the corresponding row. Individual components and scalar
variables are written in ordinary italic type, e.g., xi , gi , r and λ. Capital letters denote matrices,
named scalar functions and established scalar quantities such as total population P , weighted
sums U, V and the slope sum S; their scalar status is explicit from their definitions. The vector
1 has all entries equal to one. The symbol I denotes an identity matrix. Vector and matrix
inequalities are componentwise: x ≥ 0 means xi ≥ 0 for every i, and x ≫ 0 means xi > 0 for
every i. The relations x ≤ 0 and x ≪ 0 are defined analogously. The vector |x| has components
|xi |. Classical results are cited in the statements below; the proofs of elementary auxiliary results
are included when they are used in the analysis.

6


2.1

Autonomous systems and local stability

Consider an autonomous system on an open subset of Rm ,
x′i = hi (x1 , . . . , xm ),

i = 1, . . . , m.

(1)

Definition 2.1 (Equilibrium and stability). Let h = (h1 , . . . , hm )T denote the vector field of the
differential equation system above. A point x∗ is an equilibrium if hi (x∗ ) = 0 for all i. It is stable
in the sense of Lyapunov if, for every ε > 0, there exists δ > 0 such that ∥x(0) − x∗ ∥ < δ implies
that the solution exists for all t ≥ 0 and ∥x(t) − x∗ ∥ < ε for all t ≥ 0. It is locally asymptotically
stable if it is stable and x(t) → x∗ for all initial conditions in a neighborhood of x∗ . It is locally
exponentially stable if there exist C, γ, δ > 0 such that ∥x(t) − x∗ ∥ ≤ Ce−γt ∥x(0) − x∗ ∥ for t ≥ 0
whenever ∥x(0) − x∗ ∥ < δ.
Definition 2.2 (Jacobian, spectrum and hyperbolic equilibrium points). For a continuously
differentiable vector field h, the Jacobian is the matrix Dh(x) = (∂hi /∂xj )m
i,j=1 . For a square
matrix J, its characteristic polynomial is det(λI − J), and its spectrum spec(J) consists of the
zeros of this polynomial. The spectral abscissa is the maximum of the real parts of these roots,
i.e. s(J) = maxλ∈spec(J) ℜλ; the spectral radius is ρ(J) = maxλ∈spec(J) |λ|. A matrix is Hurwitz
if s(J) < 0. An equilibrium is hyperbolic if no eigenvalue of Dh(x∗ ) has zero real part. It is a
hyperbolic sink if its Jacobian is Hurwitz and a hyperbolic saddle if it has eigenvalues with both
positive and negative real parts and none with zero real part.
Theorem 2.3 (Linearization; [34, Section 4.3]). Let h be continuously differentiable in a neighborhood of an equilibrium x∗ . If Dh(x∗ ) is Hurwitz, then x∗ is locally exponentially stable. If
Dh(x∗ ) has an eigenvalue with strictly positive real part, then x∗ is unstable. In the remaining
cases, linearization alone does not in general determine stability.
Taylor’s formula gives h(x∗ + y) = Dh(x∗ )y + o(∥y∥). The linearized equation is y′ = Jy,
where J = Dh(x∗ ). For an eigenpair Jv = λv, λ = a + ib, the corresponding complex solution is
eat (cos bt + i sin bt)v. Its real and imaginary parts are real solutions if J is real. Jordan blocks
may introduce polynomial factors in t, which do not prevent exponential decay if all eigenvalues
have strictly negative real parts.
Property 2.4 (The two-dimensional Hurwitz criterion). A real 2 × 2 matrix J is Hurwitz if and
only if tr J < 0 and det J > 0.
Proof. The characteristic polynomial is λ2 − tr(J)λ + det J. For real roots the conditions are
equivalent to a negative sum and positive product, and hence to two negative roots. For a
conjugate pair, the trace is twice their real part and the determinant is their squared modulus.

2.2

Existence, positive invariance and equilibrium continuation

Definition 2.5 (Forward invariance and local Lipschitz continuity). A set D is forward invariant
if solutions starting in D remain in D throughout their maximal forward interval of existence.
A function h is locally Lipschitz on its domain if every point has a relative neighborhood
on which ∥h(x) − h(y)∥ ≤ L∥x − y∥ for some finite constant L. The nonnegative cone is
Rm
+ = {x : xi ≥ 0, 1 ≤ i ≤ m}.

7


Theorem 2.6 (Existence, uniqueness and continuation; [34, Sections 3.1–3.2]). A locally Lipschitz
autonomous vector field on an open set has a unique maximal solution through each point. If its
maximal forward interval has a finite endpoint, the solution escapes any compact subset of the
domain throughout that interval.
Proposition 2.7 (Nonnegative invariance). Suppose h is locally Lipschitz on Rm
+ and hi (x) ≥ 0
whenever x ≥ 0 and xi = 0. Then Rm
is
forward
invariant
for
(1).
+
Proof. Extend h to Rm by h(x+ ), where x+
i = max(xi , 0). The extension is locally Lipschitz,
so Theorem 2.6 applies. On any interval on which a component is negative, its derivative is
nonnegative by hypothesis. If the interval begins at a zero of that component, integration
contradicts its negativity. Thus solutions starting in the positive cone remain in it.
Theorem 2.8 (Scalar comparison; [34, Section 3.4, Lemma 3.4]). Suppose g is locally Lipschitz,
v ′ = g(v) and a differentiable function y satisfies y ′ ≤ g(y) and y(0) ≤ v(0). Then y(t) ≤ v(t) on
the common forward interval.
In particular, a nonnegative solution of v ′ = av − bv 2 , a, b > 0, is bounded by max{v(0), a/b},
because a/b is an equilibrium and the derivative is negative above it.
Theorem 2.9 (Implicit function theorem; [35, Theorem 9.28]). Let h(x, ε) be continuously
differentiable on an open neighborhood of (x0 , 0), with values in Rm and x ∈ Rm . Suppose
h(x0 , 0) = 0 and the derivative Dx h(x0 , 0) is invertible. There is a continuously differentiable
function x(ε) defined near zero such that x(0) = x0 , h(x(ε), ε) = 0, and this solution is locally
unique. The parameter ε may be vector-valued.
For a scalar equation h(x, ε) = 0, the invertibility condition is hx (x0 , 0) ̸= 0.

2.3

Solutions of forced first-order linear equations

The complex factors used in the spectral analysis arise from ordinary nonhomogeneous differential
equations. The following facts follow from integrating factors and the Laplace transform; standard
differential-equation background is given in [36, Sections 2.1, 8.3 and 8.6].
Property 2.10 (Homogeneous and particular solutions). Let a > 0 and let u be a continuous
real or complex function on [0, ∞). The solution of
y ′ + ay = au(t),
is
y(t) = y0 e−at +

Z t

y(0) = y0 ,

(2)

ae−a(t−s) u(s) ds.

(3)

0

The first term is a homogeneous solution; the integral is the unique particular solution with zero
initial value.
Proof. Multiplication by eat gives (eat y)′ = aeat u(t). Integration from 0 to t and division by eat
yield (3). The formula also gives existence and uniqueness directly.
For constant forcing u(t) = u0 ,
y(t) = u0 + (y0 − u0 )e−at .
In particular, the limiting value is u0 . The corresponding homogeneous solution decays at rate a;
the time 1/a is the time required for its magnitude to decrease by the factor e−1 . If the forcing
in (2) were instead u(t), the limiting value for constant u0 would be u0 /a.
8


Property 2.11 (Exponential forcing). For λ ∈ C, consider (2) with u(t) = u0 eλt . If λ ̸= −a,
define
a
Ga (λ) =
.
(4)
a+λ
The particular solution of the same exponential form as the forcing is u0 Ga (λ)eλt , and the solution
with initial value y0 is
y(t) = u0 Ga (λ)eλt + (y0 − u0 Ga (λ))e−at .
(5)
If λ = −a, the solution is y(t) = (y0 + au0 t)e−at .
Proof. For a particular solution yp (t) = ceλt , substitution into (2) gives (λ + a)c = au0 . Adding
the general homogeneous solution and imposing the initial value gives (5). When λ = −a, the
integrating-factor formula instead gives eat y(t) = y0 + au0 t.
The number Ga (λ) is thus the ratio of the coefficient of eλt in the exponential particular
solution to the coefficient of eλt in the forcing, for u0 =
̸ 0. This ratio is independent of y0 . It
does not describe the entire initial-value solution, since the latter generally also contains the
homogeneous term. This distinction is important when λ is a candidate eigenvalue of a coupled
system: the eigenvalue calculation concerns a solution with a common exponential dependence on
time, rather than an arbitrary initial-value solution.

2.4

Laplace transforms and convolution

Definition 2.12 (Laplace transform). For a continuous function f : [0, ∞) → C of exponential
order, meaning |f (t)| ≤ Cect for some C > 0 and c ∈ R, define
fb(s) = L[f ](s) =

Z ∞
0

e−st f (t) dt,

ℜs > c.

The same definition applies componentwise to vectors and matrices.
Here s is the complex transform variable, whereas λ in Property 2.11 is the exponent of a
specified forcing function. They need not initially be equal.
Property 2.13 (Transform of a derivative). If f is continuously differentiable and f, f ′ are of
exponential order, then on a sufficiently far right half-plane
L[f ′ ](s) = sfb(s) − f (0).
Proof. Integration by parts on [0, T ] gives
Z T

e
0

−st ′

f (t) dt = e

−sT

f (T ) − f (0) + s

Z T
0

e−st f (t) dt.

For sufficiently large ℜs, the first term tends to zero and the integrals converge as T → ∞.
Definition 2.14 (Convolution and integral kernel). For functions f, g on [0, ∞), their convolution
is
Z
(f ∗ g)(t) =

t

0

f (t − ξ)g(ξ) dξ

whenever the integral exists. For a fixed f , this defines a linear integral operator on admissible
functions g; the function f is its kernel.
9


Property 2.15 (Transform of a convolution). If f, g are continuous and of exponential order,
then for sufficiently large ℜs,
L[f ∗ g](s) = fb(s)gb(s).
Proof. Absolute convergence permits interchanging the integrals:
L[f ∗ g](s) =
=

Z ∞Z ∞

e
0

Z ∞Z t
0

0

−s(v+ξ)

0

e−st f (t − ξ)g(ξ) dξ dt

f (v)g(ξ) dv dξ = fb(s)gb(s).

The second equality uses v = t − ξ; for ℜs larger than both exponential-order bounds, the double
integral of the absolute value is finite.
For the particular kernel ka (t) = ae−at , direct integration gives
kba (s) =

Z ∞
0

ae−(a+s)t dt =

a
= Ga (s)
a+s

(ℜs > −a).

(6)

Formula (3) is y(t) = y0 e−at + (ka ∗ u)(t). If u has exponential order, so do y and y ′ by the
formula and differential equation. Taking Laplace transforms and using Property 2.13 therefore
gives
y0
b(s),
b(s).
(s + a)yb(s) = y0 + au
yb(s) =
+ Ga (s)u
(7)
s+a
The same formula follows from Property 2.15. The first term is the transform of the homogeneous
solution determined by y0 . The second is the transform of the zero-initial-value particular solution.
b(s) = u0 /(s − λ) for ℜs > ℜλ. When λ ̸= −a, partial fractions in
For u(t) = u0 eλt , one has u
(7) give
u0 Ga (λ) y0 − u0 Ga (λ)
+
.
yb(s) =
s−λ
s+a
These are exactly the transforms of the two terms in (5). Thus the same rational function arises as
a coefficient of an exponential particular solution and as the Laplace transform of the convolution
kernel.
Definition 2.16 (Solution operator and first-order filter). For a > 0, define the linear operator
(Ta u)(t) =

Z t

ae−a(t−s) u(s) ds.

0

It assigns to each continuous forcing function u the unique solution of (2) with y(0) = 0. This
operator is also called a first-order linear filter. A signal, when that term is used, means simply a
time-dependent function such as u(t) or y(t).
Definition 2.17 (Transfer function). The function Ga (s) in (6) is called the transfer function of
b(s). For complex arguments outside the pole
Ta . It is the multiplicative factor in Td
a u(s) = Ga (s)u
at −a, it is defined by the rational expression (4). In particular Ga (0) = 1. The function Ga (iω),
ω ∈ R, describes the exponential particular solution for a forcing proportional to eiωt .
The terms filter and transfer function are customary in linear-system theory [37, Chapters
9–10]. They will be used only as abbreviations for the ODE solution operator and its rational
multiplier.
10


2.5

Sinusoidal particular solutions and complex products

Definition 2.18 (Modulus, argument and low-pass property). For real ω, the modulus |Ga (iω)|
is the amplitude ratio of a sinusoidal particular solution to its forcing. An argument of Ga (iω)
is the corresponding difference in phase angle. The term low-pass refers to the fact that the
modulus decreases as |ω| increases.
In fact,
Ga (iω) =

a2
aω
−i 2
,
a2 + ω 2
a + ω2

|Ga (iω)| = √

a
a2 + ω 2

.

Its continuous argument for ω ≥ 0 is − arctan(ω/a). For example, with u(t) = cos(ωt), taking
the real part of the exponential particular solution yields
yp (t) =


aω
a
a2
cos(ωt) + 2
sin(ωt) = √
cos ωt − arctan(ω/a) .
2
2
2
2
2
a +ω
a +ω
a +ω

The full solution is y(t) = yp (t) + (y0 − yp (0))e−at . Since the homogeneous term tends to zero, the
amplitude and angle of the particular solution also describe the asymptotic sinusoidal behavior.
Property 2.19 (Successive forced linear equations). Let a1 , . . . , ak > 0 and consider the following
triangular system of linear differential equations which can be solved successively starting with the
first one:
y1′ + a1 y1 = a1 u(t),
yj′ + aj yj = aj yj−1 (t), 2 ≤ j ≤ k.
(8)
For u(t) = u0 eλt and λ ∈
/ {−a1 , . . . , −ak }, it has a particular solution of the form
yj (t) = u0 Gj (λ)e ,

Gj (λ) =

λt

j
Y

aℓ
.
a +λ
ℓ=1 ℓ

For zero initial values and general continuous forcing,
yj = k (j) ∗ u,

k (j) = kaj ∗ · · · ∗ ka1 ,

kaℓ (t) = aℓ e−aℓ t .

The kernel k (j) is nonnegative, has integral one, and has Laplace transform Gj (s). Moreover,
−G′j (0) =

Gj (0) = 1,

Z ∞
0

tk (j) (t) dt =

j
X
1
ℓ=1

aℓ

.

(9)

Proof. Substitution of yj = cj eλt gives (a1 + λ)c1 = a1 u0 and (aj + λ)cj = aj cj−1 for j ≥ 2.
Repeated solution of these algebraic equations yields the product formula. With zero initial
values, Property 2.10 gives y1 = ka1 ∗ u and yj = kaj ∗ yj−1 . From associativity of convolution we
obtain yj = k (j) ∗ u.R The kernels are nonnegative and their integrals equal one. Applying Fubini’s
theorem we obtain 0∞ k (j) (t) dt = 1. From Property 2.15 and (6) we obtain the Laplace transform
of k (j) (t) as Gj (s). To justify differentiation under the Laplace integral, we first establish the
following bound on the convolution kernel:


k (j) (t) ≤ 

j
Y
ℓ=1



aℓ 

tj−1 −amin t
e
,
(j − 1)!
11

amin = min aℓ > 0.
1≤ℓ≤j


We prove this inequality by induction on j. For j = 1, the inequality becomes an equality since
k (1) (t) = a1 e−a1 t .
Suppose the inequality holds for j − 1. Since amin is no larger than any of the first j rates, we
have


j−1
Y
sj−2 −amin s
k (j−1) (s) ≤ 
aℓ 
e
.
(j − 2)!
ℓ=1
Using the convolution formula and the fact that aj ≥ amin , we obtain
k (j) (t) =
Qj

aℓ
≤ ℓ=1
(j − 2)!
=

Z t

k (j−1) (s)aj e−aj (t−s) ds

0

Z t

sj−2 e−amin s e−amin (t−s) ds

0

Qj

ℓ=1 aℓ −amin t

(j − 2)!


=

j
Y

Z t

e

sj−2 ds

0



tj−1 −amin t
e
.
(j − 1)!

aℓ 

ℓ=1

This completes the induction. Recall that the Laplace transform of k (j) is
Gj (s) =

Z ∞
0

e−st k (j) (t) dt.

Formally differentiating with respect to s gives
G′j (s) = −

Z ∞
0

te−st k (j) (t) dt.

To justify this interchange of differentiation and integration, consider real values of s in a
neighborhood of zero, with |s| ≤ amin /2. The bound established above yields
te

−st (j)

k

(t) ≤

Qj

ℓ=1 aℓ j −(amin +s)t

(j − 1)!

t e

Qj

≤

ℓ=1 aℓ j −amin t/2
t e
.
(j − 1)!

The expression on the right is independent of s and integrable on [0, ∞). Consequently, the
dominated convergence theorem, applied to the difference quotients, justifies differentiation under
the integral. Setting s = 0 gives
−G′j (0) =

Z ∞
0

tk (j) (t) dt.

On the other hand, logarithmic differentiation of
Gj (s) =

j
Y

aℓ
a +s
ℓ=1 ℓ

gives
G′j (s) = −Gj (s)
12

j
X

1
.
a +s
ℓ=1 ℓ


Since Gj (0) = 1, we conclude that
Z ∞
0

tk (j) (t) dt = −G′j (0) =

j
X
1
ℓ=1

aℓ

.

Thus the first moment of the convolution kernel is the sum of the first moments of the individual
kernels.
For arbitrary initial values, the solution of (8) is the sum of the zero-initial-value particular
solution and a homogeneous solution of the triangular system. The latter decays since its coefficient
matrix has diagonal entries −aj < 0; repeated rates may give polynomial factors multiplying
decaying exponentials. A sequence of equations of the form (8) is sometimes called a cascade
of filters. Its significance in the present analysis is simply the multiplication of the rational
coefficients of exponential particular solutions.
Example 2.20 (Two successive equations with equal rates). For y1′ + ay1 = au and y2′ + ay2 = ay1
with zero initial values, the kernel of y2 is
(ka ∗ ka )(t) =

Z t
0

a2 e−a(t−s) e−as ds = a2 te−at .

Its Laplace transform is a2 /(a + s)2 . For constant forcing u = 1, integration gives y1 (t) = 1 − e−at
and y2 (t) = 1 − (1 + at)e−at . For forcing eiωt , the coefficients of the exponential particular
solutions are a/(a + iω) and [a/(a + iω)]2 , respectively. At ω = a these coefficients are (1 − i)/2
and −i/2. The second has smaller modulus and twice the magnitude of the phase angle of the
first.
Property 2.21 (Moduli and arguments of complex products). Let a1 , . . . , ak > 0 and ω > 0.
Denote xj = ω/aj and θj = arctan xj . Then




Pk
k
Y
aj
−i j=1 θj
.
cos θj  e
=
a + iω
j=1
j=1 j
k
Y

For ℜλ ≥ 0,
k
Y

k
Y
aj
aj
≤ 1.
≤
a
+
λ
a
+
ℜλ
j=1 j
j=1 j

Proof. For x = tan θ > 0,
(1 + ix)−1 =

1 − ix
= cos θ e−iθ .
1 + x2

Multiplication gives the first formula. The second follows from |aj + λ| ≥ aj + ℜλ.
Remark 2.22. The sum j θj is the accumulated angle of these factors, without reduction modulo
2π. This will be used in the proof of the sharp ordering inequality for complex products, where
the sum may exceed 2π. The quantity −G′j (0) in (9) is the first moment of the normalized
convolution kernel. It is a measure of the time scale of successive linear equations; the same sum
of reciprocals appears in the derivative of the scalar equilibrium equation.
P

13


2.6

Matrix exponentials and resolvents

Definition 2.23 (Matrix exponential and semigroup). The exponential of Kt is the convergent
P
j j
matrix series eKt = ∞
j=0 t K /j!. A continuous family of matrices S(t), t ≥ 0, is a semigroup
if S(0) = I and S(t + s) = S(t)S(s). The exponential family S(t) = eKt has this property and
satisfies S ′ (t) = KS(t). The solution of x′ = Kx is x(t) = eKt x(0).
Theorem 2.24 (Linear exponential stability; [34, Sections 2.1 and 4.3]). A matrix K is Hurwitz
if and only if there exist constants C, δ > 0 for which ∥eKt ∥ ≤ Ce−δt for every t ≥ 0, in any fixed
matrix norm.
This follows from Jordan normal form: each block contributes products of an exponential
eλt and polynomials in t. If s(K) < 0, the polynomial factors can be absorbed into a slower
exponential decay. Conversely an exponential decay estimate applied to an eigenvector forces
ℜλ < 0 for every eigenvalue.
Converse to the exponential-stability assertion in Theorem 2.3. For a continuously
differentiable vector field near an equilibrium, local exponential stability is equivalent to being
a hyperbolic sink. To prove the converse, suppose that x∗ is a locally exponentially stable
equilibrium and let J = Dh(x∗ ). Let v be an arbitrary fixed vector and denote by yε (t) the
displacement from the equilibrium of the solution starting at x∗ + εv. By the assumption of local
exponential stability, there exist constants C, γ > 0, independent of the sufficiently small initial
perturbation, such that
∥yε (t)∥ ≤ Ce−γt |ε|∥v∥,
t ≥ 0.
Since h is continuously differentiable and h(x∗ ) = 0, Taylor’s formula gives
h(x∗ + y) = Jy + R(y),
where

∥R(y)∥
= 0.
y→0
∥y∥
lim

Consequently, yε (t) satisfies the initial value problem
yε′ = Jyε + R(yε ),

yε (0) = εv.

By variation of constants,
yε (t) = εe v +
Jt

Z t
0

eJ(t−s) R(yε (s)) ds.

Dividing by ε ̸= 0 gives

t
yε (t)
R(yε (s))
= eJt v +
eJ(t−s)
ds.
ε
ε
0
We now show that, for each fixed t ≥ 0, the integral on the right-hand side tends to zero as
ε → 0. By the definition of R, for any η > 0 there exists δ > 0 such that

Z

∥R(y)∥ ≤ η∥y∥

whenever ∥y∥ < δ.

On the other hand, the exponential-stability estimate implies that
∥yε (s)∥ ≤ C|ε|∥v∥,
14

s ≥ 0.


Thus, by choosing |ε| sufficiently small, we have ∥yε (s)∥ < δ for all s ≥ 0, and therefore
R(yε (s))
∥yε (s)∥
≤η
≤ ηC∥v∥.
ε
|ε|
For each fixed t, the continuity of the matrix exponential ensures that
Mt = max ∥eJ(t−s) ∥
0≤s≤t

is finite. Consequently,

Z t

eJ(t−s)

0

R(yε (s))
ds ≤ tMt ηC∥v∥.
ε

Since η > 0 can be chosen arbitrarily small, the integral tends to zero as ε → 0. It follows that
yε (t)
= eJt v.
ε→0
ε
lim

Finally, dividing the exponential-stability estimate by |ε| yields
yε (t)
≤ Ce−γt ∥v∥.
ε
Passing to the limit as ε → 0, we obtain
∥eJt v∥ ≤ Ce−γt ∥v∥,

t ≥ 0.

Since v was arbitrary, taking the supremum over all unit vectors gives
∥eJt ∥ ≤ Ce−γt .
By Theorem 2.24, J is Hurwitz, and hence x∗ is a hyperbolic sink. This explains why the bounds
on hyperbolic sinks established below also bound the number of locally exponentially stable
positive equilibria. We emphasize that ordinary asymptotic stability is not sufficient for this
converse. For example, the equilibrium x∗ = 0 of x′ = −x3 is asymptotically stable, although the
derivative of the right-hand side at zero is zero. In this case, the nonzero solutions converge to
zero algebraically rather than exponentially.
Definition 2.25 (Resolvent). For λ ∈
/ spec(K), the resolvent of K at λ is the matrix (λI − K)−1 .

2.7

Extension to forced linear systems

The preceding calculations extend to systems with constant coefficients.
Proposition 2.26 (Particular solutions and Laplace transforms of a linear system). Let A be a
constant real square matrix, b, c constant real column vectors, and d a scalar. Consider
x′ = Ax + bu(t),

y = cT x + du(t),

x(0) = x0 .

The solution for continuous forcing is
x(t) = eAt x0 +

Z t
0

15

eA(t−ξ) bu(ξ) dξ.

(10)


For u(t) = u0 eλt and λ ∈
/ spec(A) the system has a particular solution xp (t) = u0 (λI − A)−1 beλt .
The corresponding scalar function is yp (t) = u0 G(λ)eλt , where
G(λ) = cT (λI − A)−1 b + d.

(11)

For forcing of exponential order, on a sufficiently far right half-plane,
b(s).
yb(s) = cT (sI − A)−1 x0 + G(s)u

Proof. Differentiating e−At x(t) and integrating gives the solution formula (variation of constants).
Substitution of xp (t) = veλt gives (λI − A)v = u0 b and then (11). For the transform formula,
the solution and its derivative have exponential order, and Property 2.13 gives
b (s) = x0 + bu
b(s).
(sI − A)x
b and substituting in yb = cT x
b + du
b gives the result.
Solving for x

For zero initial state, the particular scalar solution is
y(t) = du(t) +

Z t

cT eA(t−ξ) bu(ξ) dξ.

0

The kernel is k(t) = cT eAt b; the term du(t) is an additional instantaneous term. Indeed,
d
integration of dt
(e−st eAt ) = −(sI −A)e−st eAt on [0, ∞) gives L[eAt ](s) = (sI −A)−1 for sufficiently
b
large ℜs. Thus G(s) = k(s)
+ d, in agreement with the scalar calculation. If A is Hurwitz, the
homogeneous part tends exponentially to zero by Theorem 2.24.

2.8

Elementary inequalities

Property 2.27 (Quadratic positivity). For A > 0, the quadratic Ax2 + Bx + C is strictly positive
on R if and only if 4AC − B 2 > 0. It is strictly positive on x > 0 if and only if C ≥ 0 and either
B ≥ 0 or B 2 < 4AC.
Proof. Completing the square gives
Ax2 + Bx + C = A(x + B/(2A))2 + C − B 2 /(4A).
If B ≥ 0, the infimum on x > 0 occurs at the boundary x = 0. If B < 0, the minimum on that
interval occurs at −B/(2A). These observations give the two conditions.
Property 2.28 (Affine functions on rectangles). An affine function of two real variables on a
closed rectangle attains its minimum at a corner.
Proof. Every point in the rectangle is a convex combination of the four corners, and affine
functions preserve convex combinations.
Property 2.29 (Weighted-sum comparison). Let b1 , . . . , bk be real with bj ≥ 0 for j ≤ m and
P
P
P
bj ≤ 0 for j > m. If u1 ≥ · · · ≥ uk ≥ 0, then j bj uj ≥ um j bj . If j bj = 0, both positive
and negative terms occur, and all uj with bj > 0 are strictly larger than all uj with bj < 0, then
P
j bj uj > 0.

16


Proof. The difference in the first inequality equals j bj (uj − um ), a sum of nonnegative terms.
For the strict assertion, the positive and negative weights have equal positive total mass. The
weighted mean on the positive support is strictly greater than that on the negative support, so
the signed weighted sum is positive.
P

Theorem 2.30 (Intermediate value theorem; [35, Chapter 4]). If a real function is continuous
on [a, b] and its endpoint values have opposite signs, it has a zero in (a, b).
Definition 2.31 (Elementary symmetric polynomials). For variables y1 , . . . , yk , the elementary
symmetric polynomial of order ℓ, denoted by Eℓ , is the sum of all products of ℓ distinct variables.
Thus E0 = 1, Eℓ = 0 for ℓ > k, and
k
Y

(1 + λyj ) =

j=1

k
X

Eℓ λℓ .

ℓ=0

Property 2.32 (Monotonicity under deletion). If the variables are nonnegative, deleting a
variable cannot increase any elementary symmetric polynomial.
Proof. Each retained monomial occurred in the original sum, and each omitted monomial is
nonnegative.
Definition 2.33 (Asymptotic order). For a > 0 tending to zero, X(a) = O(ak ) means that
|X(a)| ≤ Cak for some constants C, a0 > 0 and all 0 < a < a0 . The estimate is uniform over
additional parameters if the same constants apply throughout their specified domain.

2.9

Metzler matrices and positive linear systems

Definition 2.34 (Metzler matrix and positive linear system). A real square matrix K = (kij ) is
Metzler if kij ≥ 0 for all i ̸= j. The linear system x′ = Kx is positive if Rm
+ is forward invariant.
See [29, 30].

2.10

Gershgorin disks and a positive-vector stability test

Definition 2.35 (Gershgorin disks). For a complex matrix C = (cij ), its ith Gershgorin disk is
Di (C) = {z ∈ C : |z − cii | ≤ Ri },

Ri =

X

|cij |.

j̸=i

Lemma 2.36 (Gershgorin’s disk inclusion; [31, Section 6.1]). Every eigenvalue of C belongs to
S
i Di (C). In particular, if C is Metzler and every row sum is strictly negative, then C is Hurwitz.
Proof. If Cx = λx with x ̸= 0, select an index i such that |xi | = maxj |xj | > 0. The i-th
component of the eigenvector equation gives
(λ − cii )xi =

X

cij xj .

j̸=i

Taking absolute values and dividing by |xi | yields
|λ − cii | ≤

X

|cij |

j̸=i

17

|xj |
≤ Ri ,
|xi |


which proves the disk inclusion. If C is Metzler, the rightmost real coordinate in disk i is
P
cii + Ri = j cij . Negative row sums therefore place every disk strictly to the left of the imaginary
axis.
For example, the Metzler matrix

−3 1
1 −2

!

has disks centered at −3 and −2, both of radius 1; hence its eigenvalues have negative real part
without our having to solve the characteristic equation.
A more flexible version uses a positive test vector rather than the row sums of K itself.
Proposition 2.37 (Sufficient positive-vector criterion). If K is Metzler and v ≫ 0 satisfies
Kv ≪ 0, then K is Hurwitz.
f = D −1 KDv is similar to K, so it has the same
Proof. Let Dv = diag(v1 , . . . , vm ). The matrix K
v
eigenvalues. Since its entries off the diagonal are kij vj /vi ≥ 0, it is Metzler, and its row sums are
f = D −1 Kv ≪ 0.
K1
v
f and therefore of K, has strictly negative real
Lemma 2.36 shows that every eigenvalue of K,
part.

2.11

Resolvent estimates for a bidiagonal chain

Lemma 2.38 (Componentwise resolvent comparison). Let L be a real lower-bidiagonal matrix
of order m with diagonal entries −ai , where ai > 0, and subdiagonal entries ℓi ≥ 0 in rows
2 ≤ i ≤ m. For q ≥ 0, set
w = (−L)−1 q,

u = (λI − L)−1 q,

Then w ≥ 0 and

ℜλ ≥ 0.

1 ≤ i ≤ m.

|ui | ≤ wi ,

(12)

If q ≫ 0, then w ≫ 0, and every inequality is strict when λ ̸= 0.
Proof. Both inverses exist because L is triangular with strictly negative diagonal. With u0 =
w0 = 0 and ℓ1 = 0, the defining equations are
(ai + λ)ui = qi + ℓi ui−1 ,

ai wi = qi + ℓi wi−1 .

The second recurrence gives wi ≥ 0 by induction, with wi > 0 if qi > 0. Writing λ = σ + iω with
σ ≥ 0, we have
|ai + λ|2 = (ai + σ)2 + ω 2 ≥ a2i ,
strictly if λ ̸= 0. If |ui−1 | ≤ wi−1 , the triangle inequality gives
|ui | ≤

qi + ℓi wi−1
qi + ℓi |ui−1 |
≤
= wi .
|ai + λ|
ai

Induction proves the estimate for all i. If qi > 0, the last numerator is positive, so the estimate is
strict when λ ̸= 0.
18


For the composition equations below, ai = r + αi , ℓi = αi for i ≥ 2, and qi > 0. Thus both
the strict and nonstrict estimates apply.
Example 2.39 (Linear transfer system). Consider y1′ = −ay1 , y2′ = ay1 − by2 , a, b > 0. The
transfer matrix is lower triangular, Metzler and Hurwitz. For a ̸= b, direct integration gives
y1 (t) = y1 (0)e−at ,

y2 (t) = y2 (0)e−bt + ay1 (0)

e−at − e−bt
.
b−a

If a = b, the fraction tends to te−atR . Nonnegative initial conditions remain nonnegative, as follows
directly from y2 (t) = e−bt y2 (0) + 0t e−b(t−s) ay1 (s) ds.

2.12

Rank-one perturbations and positive-feedback bounds

Definition 2.40 (Rank-one perturbation). A rank-one perturbation of a square matrix L is a
matrix of the form L + qgT , with column vectors q, g. Its difference from L has rank at most one.
Lemma 2.41 (Matrix determinant lemma; [31, Section 0.8]). For an invertible square matrix A
and column vectors u, v,
det(A + uvT ) = det(A)(1 + vT A−1 u).
Proof. For column vectors a, b, the jth column of I + abT is ej + bj a. By multilinearity of
the determinant, the term with no replaced column equals one. Every term with two or more
replaced columns vanishes, since those columns are proportional to a. The term with only column
j replaced is aj bj . Hence
det(I + abT ) = 1 +

X

aj bj = 1 + bT a.

j

Factor A + uvT = A(I + A−1 uvT ) and apply the identity with a = A−1 u and b = v.
Proposition 2.42 (Rank-one characteristic identity). If J = L + qgT and λ ∈
/ spec(L), then
det(λI − J) = det(λI − L)(1 − gT (λI − L)−1 q).

(13)

Proof. Apply Lemma 2.41 to λI − L and the perturbation −qgT .
Proposition 2.43 (A signed small-gain condition). Let L be Metzler and suppose q ≫ 0 and
w ≫ 0 satisfy Lw = −q. If g is real and
X

|gi |wi < 1,

(14)

i

then J = L + qgT is Hurwitz.
Proof. Set K = L + q|g|T . This matrix is Metzler and
!

Kw = q −1 +

X
i

19

|gi |wi

≪ 0.


Put Dw = diag(w1 , . . . , wm ). For i =
̸ j, |Jij | ≤ Lij + qi |gj | = Kij , and Jii ≤ Kii . Hence the
−1 JD is at most
rightmost real coordinate of the ith Gershgorin disk of Dw
w
Kii +

X
j̸=i

Kij

(Kw)i
wj
=
< 0.
wi
wi

−1 JD and hence of J.
Lemma 2.36 proves Hurwitzness of Dw
w

This is a weighted diagonal-dominance criterion; J itself need not be Metzler. For the
bidiagonal composition matrix, Lemma 2.38 supplies w = (−L)−1 q ≫ 0. An alternative proof
using the characteristic equation follows from that lemma and (13): for ℜλ ≥ 0,
|gT (λI − L)−1 q| ≤

X

|gi |wi < 1.

i

For general background on feedback and positive systems, see [29, 37].
Example 2.44 (Rank-one feedback). Take L = diag(−2, −3), q = (1, 1)T and g = (g1 , g2 )T .
Solving (λI − L)v = q gives v1 = 1/(λ + 2) and v2 = 1/(λ + 3). The characteristic equation in
the closed right half-plane becomes
1=

g1
g2
+
.
λ+2 λ+3

Since |λ + 2| ≥ 2 and |λ + 3| ≥ 3 there, |g1 |/2 + |g2 |/3 < 1 rules out every unstable or marginal
eigenvalue. Multiplying by (λ + 2)(λ + 3) gives the quadratic characteristic equation.

2.13

Homogeneity, radial eigenvalues, and the scalar slope

Definition 2.45 (Homogeneity of degree one). A function B : Rn+ → R is homogeneous of degree
one if
B(tx) = tB(x)
for all t > 0 and all x ∈ Rn+ .
Property 2.46 (Euler’s identity). For a differentiable degree-one homogeneous function,
∇B(x)T x = B(x).

(15)

Proof. Differentiate B(tx) = tB(x) with respect to t at t = 1.
Proposition 2.47 (Radial eigenvalue and spectral splitting). Consider a population field
h(x) = T x + e1 B(x) − (µ + bP )x,

P = 1T x,

where e1 = (1, 0, . . . , 0)T is the first standard basis vector in Rn , T is constant, b > 0 and B is
continuously differentiable and positively homogeneous of degree one. Let x∗ ≫ 0 be an equilibrium,
P ∗ = 1T x∗ , r = µ + bP ∗ , and W = T + e1 ∇B(x∗ )T . The matrix W − rI has a zero eigenvalue
with eigenvector x∗ . The eigenvalues of Dh(x∗ ) are obtained by replacing one such zero eigenvalue
by −bP ∗ , counting algebraic multiplicities.

20


Proof. By Property 2.46 and the equilibrium condition, W x∗ = rx∗ . Differentiation gives
Dh(x∗ ) = W − rI − bx∗ 1T .

(16)

Thus Dh(x∗ )x∗ = −bP ∗ x∗ : the radial eigenvalue equals −bP ∗ < 0. Set M = W − rI. Complete
the nonzero vector x∗ to a basis B = (x∗ , v2 , . . . , vn ). Since M x∗ = 0, and since the image of
bx∗ 1T is contained in the span of x∗ , their matrices in this basis have the forms
[M ]B =

0 aT
0 K

!
∗ T

[bx 1 ]B =

,

bP ∗ dT
0
0

!

.

By (16), the full Jacobian in the same basis is
∗

[Dh(x )]B =

−bP ∗ aT − dT
0
K

!

.

The characteristic polynomial of a block triangular matrix is the product of those of its diagonal
blocks. Writing Q(λ) = det(λI − K) gives
det(λI − M ) = λQ(λ),

det(λI − Dh(x∗ )) = (λ + bP ∗ )Q(λ).

Thus exactly one zero eigenvalue is replaced by −bP ∗ , with all other eigenvalues and their algebraic
multiplicities preserved.
Remark 2.48. The eigendirection spanned by x∗ is called the radial direction because perturbations
in that direction change the total population size without changing the proportions in the fertility
grades.
The remaining characteristic factor Q describes changes in composition; the precise meaning
of this factor for the fertility model is given in Proposition 3.2. The determinant identity (13) may
relate the characteristic determinant at λ = 0 to the derivative of a scalar equilibrium equation.

2.14

Characteristic polynomials and Routh root counting

Definition 2.49 (Hurwitz polynomial). A real polynomial
p(λ) = a0 λm + a1 λm−1 + · · · + am ,

a0 > 0,

is Hurwitz if every zero satisfies ℜλ < 0.
A real Hurwitz polynomial with positive leading coefficient has strictly positive coefficients:
each real root contributes a factor λ + a with a > 0, and each nonreal conjugate pair contributes
λ2 + 2aλ + a2 + ω 2 with a > 0. For degree two coefficient positivity is sufficient by the same
sum-and-product argument as in Property 2.4. It is not sufficient in higher degrees. The following
criterion counts unstable roots exactly when the array is regular.
Definition 2.50 (Routh array). The Routh array of p is constructed from the coefficients of p
with first two rows
R0,j = a2j ,
R1,j = a2j+1 ,
using ak = 0 for k > m, and subsequent rows
Rk,j =

Rk−1,0 Rk−2,j+1 − Rk−2,0 Rk−1,j+1
,
Rk−1,0
21

k ≥ 2.

(17)


Theorem 2.51 (Routh root count, regular case; [33, Chapter XV]). If the first-column pivots
of the Routh array are all nonzero and there are no exceptional zero rows, the number of sign
changes in R0,0 , R1,0 , . . . , Rm,0 equals the number of roots in the open right half-plane, counted
with multiplicity. There are no roots on the imaginary axis in this regular case.
Example 2.52. The polynomial p(λ) = λ3 + 2λ2 + 3λ + 4 gives
λ3
λ2
λ1
λ0

first entry second entry
1
3
2
4
1
0
4
0

so there are no sign changes and the polynomial is Hurwitz. By contrast, λ3 + λ2 + λ + 4 has
first-column signs +, +, −, +, hence two open-right-half-plane roots even though every coefficient
is positive.

2.15

Polynomial signs and exact real-root counting

Definition 2.53 (Multiplicity and direction of crossing). A real zero r0 of a polynomial p is
simple if p(r0 ) = 0 and p′ (r0 ) ̸= 0. More generally it has multiplicity m if p(r) = (r − r0 )m q(r)
with q(r0 ) ̸= 0. An odd multiplicity produces a sign change, an even multiplicity does not. A
simple zero with positive derivative crosses from negative to positive; one with negative derivative
crosses from positive to negative. These are called upward and downward crossings, respectively.
Definition 2.54 (Sturm sequence). For a nonconstant real polynomial p, its Sturm sequence is
p0 = p, p1 = p′ , and pj+1 = − rem(pj−1 , pj ), stopping at the last nonzero polynomial. Let Vp (t)
be the number of sign variations in its evaluations at t, omitting zeros. At +∞ the signs are
those of the leading coefficients.
Theorem 2.55 (Sturm’s theorem; [38, Section 2.2.2, Theorem 2.50, p. 52]). If a < b and neither
endpoint is a zero of p, the number of distinct real zeros of p in (a, b) is Vp (a) − Vp (b). The
endpoint b = +∞ is allowed with the convention above.
The sequence can be evaluated by exact rational arithmetic when the coefficients and finite
endpoints are rational.
Example 2.56. The polynomial p(x) = x2 − 2 has Sturm sequence x2 − 2, 2x, 2. At zero the
signs after omitting the middle entry are −, +; at +∞ all are positive. The variation falls from
one to zero, proving that precisely one positive zero exists.
Property 2.57 (Polynomial positivity certificates). A polynomial with strictly positive coefficients
is strictly positive for every nonnegative real argument. If a substitution z = ϕ(u) maps [0, ∞)
onto an interval I, and M (u) > 0 on [0, ∞), then positivity of M (u)D(ϕ(u)) on [0, ∞) implies
D(z) > 0 on I. In particular, a rational substitution with positive denominator can be combined
with a positive power of that denominator to yield a polynomial certificate.
Proof. The constant coefficient is positive and each higher-order term is nonnegative on [0, ∞).
Division by M (u) > 0 preserves strict positivity, and surjectivity of ϕ proves the second assertion.

22


Remark 2.58 (Exact arithmetic and numerical approximation). An exact rational number is
represented by a pair of integers with a nonzero denominator. Addition, multiplication, division by
a nonzero rational number, and signs can therefore be decided without rounding. A sign pattern
in a Routh array obtained this way is a mathematical certificate. Floating-point arithmetic is
useful for discovering candidate parameters, but a very small computed positive real part or a
tiny polynomial coefficient need not have the reported sign. In the high-dimensional examples the
exact arithmetic, rather than the exploratory numerical eigenvalues, is what establishes instability.

2.16

Continuity of roots

Theorem 2.59 (Continuity of polynomial roots; [31, Appendix D]). The roots of a monic
polynomial of fixed degree vary continuously as a multiset with its coefficients. More precisely,
given disjoint sufficiently small disks centered at its distinct roots, every sufficiently small coefficient
perturbation has the same number of roots in each disk, counted with multiplicity.
Proof. Let pk (z) = z m + a1,k z m−1 + · · · + am,k have coefficients converging to those of a monic
polynomial p. Choose a common bound M ≥ 0 on the moduli of all nonleading coefficients. For
|z| > 1 + M ,
m−1
X
|z|m − 1
M
|z|j = M
< |z|m .
|z|
−
1
j=0
Thus no root lies outside |z| ≤ 1 + M . By the fundamental theorem of algebra, list all m roots of
pk with multiplicities as z1,k , . . . , zm,k . Every subsequence has a further subsequence on which
the bounded root lists converge in Cm , say to (ζ1 , . . . , ζm ). Passing to the limit in
pk (z) =

m
Y

(z − zj,k )

j=1

gives p(z) = m
j=1 (z − ζj ). Hence the limiting multiset is exactly the root multiset of p. If disjoint
small disks centered at the distinct roots of p failed to contain the prescribed numbers of roots of
pk for arbitrarily large k, select a subsequence with that failure. A further convergent root list as
above eventually lies in the disks with the correct multiplicities, a contradiction. This proves the
theorem.
Q

Definition 2.60 (Polynomial homotopy). A homotopy of monic polynomials of fixed degree is a
family whose coefficients depend continuously on a parameter in [0, 1].
Corollary 2.61 (Persistence of Hurwitzness along a homotopy). If a homotopy has no root on
the imaginary axis at any parameter value and its polynomial at zero is Hurwitz, every polynomial
in the family is Hurwitz.
Proof. By Theorem 2.59, the maximum of the real parts of the roots is continuous. If it
starts negative and becomes nonnegative, Theorem 2.30 implies that it must attain zero, a
contradiction.
Corollary 2.62 (Spectral continuity). The spectrum of a square matrix of fixed size varies
continuously as a multiset with its entries. In particular, Hurwitz stability and the existence of an
eigenvalue with strictly positive real part persist under sufficiently small matrix perturbations.

23


Proof. The coefficients of the characteristic polynomial are continuous functions of the matrix
entries. Apply Theorem 2.59 with disks that remain in the relevant open half-plane.
Corollary 2.63 (Continuation of hyperbolic sinks). Under the hypotheses of Theorem 2.9, if
Dx h(x0 , 0) is Hurwitz, the continued equilibria are hyperbolic sinks for all sufficiently small
parameter values.
Proof. The equilibrium branch and its Jacobian vary continuously. Corollary 2.62 preserves
Hurwitzness, and Theorem 2.3 gives local exponential stability.

Use of the preliminary results
We conclude the mathematical background of this paper with a brief summary of how these
preliminary results are being applied in proving the main results below. Some are used indirectly,
through a lemma or corollary proved in this section. The following guide identifies the main uses
and their dependencies.
• Existence and stability. Lemma 3.1 uses Theorems 2.6 and 2.8 and Proposition 2.7. Theorem 2.3 is used throughout the local stability analysis. Property 2.4 is used for the
three-grade example in Section 9.
• Scalar equilibrium roots and continuation. Theorem 4.1 uses the intermediate value theorem
(Theorem 2.30) and spectral continuity (Corollary 2.62) to preserve old sinks. Proposition 4.3
uses continuation of sinks (Corollary 2.63), which in turn uses Theorem 2.9 and Corollary 2.62.
Theorem 7.1 also uses continuity of the equilibrium and its spectrum in the discussion of
nearby parameters.
• Linear differential equations and Laplace transforms. The particular solutions in Properties 2.10 and 2.11, and the transform rules in Properties 2.13 and 2.15, lead to Property 2.19
and Proposition 2.26. These explain the characteristic factors after the proof of Proposition 5.2; they are not prerequisites of the algebraic proof. The matrix exponential estimate
in Theorem 2.24 also proves the converse connecting local exponential stability to hyperbolic
sinks.
• Matrix identities and sufficient stability tests. Propositions 3.2 and 5.2 use Lemma 2.41 and
the separation of eigenvalues in Proposition 2.47, which uses Euler’s identity (Property 2.46).
Lemma 2.36 underlies Propositions 2.37 and 2.43, used in Theorems 4.1 and 5.1.
• Polynomial and complex-product inequalities. Properties 2.32 and 2.29 are used in Lemma 6.1;
Properties 2.21, 2.27, 2.28 and 2.57 are used in the proof of Theorem 6.2. Theorem 2.59
underlies Corollary 2.61, used in Theorem 6.4.
• Root counting. The Routh test (Theorem 2.51) verifies the spectral classification in Theorem 7.1. Sturm’s theorem (Theorem 2.55) supplies independent polynomial root counts in
Appendices A.6 and A.2. The Routh count is essential to the fifteen-grade witness, whereas
the Sturm counts supplement the integer positivity and degree arguments.

24


3

Model and the scalar equilibrium reduction

We now introduce the population model with n ≥ 2 successive fertility grades. The state vector
x = (x1 , . . . , xn )T satisfies
x′1 = B(x) − [µ + bP + α1 ]x1 ,
x′i = αi−1 xi−1 − [µ + bP + αi ]xi ,
x′n = αn−1 xn−1 − (µ + bP )xn ,

2 ≤ i < n,
P =

n
X

(18)

xi .

i=1

The right-hand side defines the population vector field h(x). Denote the participation and fertility
vectors by p = (p1 , . . . , pn )T and f = (f1 , . . . , fn )T , respectively. We impose
αi > 0 (1 ≤ i < n),

αn = 0,

µ, b, β > 0,

1 = f1 > · · · > fn > 0,

0 < pi ≤ 1, (19)

and the positively homogeneous recruitment rule
B(x) = β

Pn

i=1 fi pi xi
P
n
i=1 pi xi

2

(x ∈ Rn+ \ {0}),

B(0) = 0.

(20)

Near any strictly positive equilibrium the denominator remains positive on an open neighborhood
in Rn , so the same rational expression is smooth there. Here xi counts members of a single
represented reproductive population. The parameter pi measures relative participation and fi
P
P
relative reproductive competence. Writing M = i pi xi and q = ( i fi pi xi )/M for x ̸= 0, grade i
contributes βpi fi qxi to recruitment. Summing yields (20). The factor q can be viewed as a
specified nonlinear population-composition effect. The direct reduced-fertility predecessor is [11];
broader nonlinear reproductive frameworks are discussed in [12, 16, 17, 18].

3.1

From the logistic equation to the fertility chain

For the one-grade case, with f1 = 1, recruitment is βp1 x1 , and the equation is
x′1 = (βp1 − µ − bx1 )x1 .
There is a positive equilibrium precisely when βp1 > µ, and the derivative of the right-hand side
there is negative. The usual logistic equation therefore answers both the equilibrium and the
local stability questions with the same scalar calculation.
For several grades, transfers occur in the order
α

αn−1

α

1
2
x1 −−−
→ x2 −−−
→ · · · −−−−→ xn .

Every individual dies at the same per capita rate µ + bP . The transfer from grade i to grade
i + 1 removes individuals from the former equation and adds exactly the same number to the
latter. Hence transfers do not change total abundance. The terminal grade is different only in
that it has no outgoing transfer.
Recruitment is homogeneous of degree one: if every xi is multiplied by a positive constant,
B is multiplied by the same constant. Consequently B/P depends on proportions alone. The
common mortality rate then cancels from the equations for the proportions but remains in the
equation for total population size.
25


A derivative with biological significance. To differentiate the recruitment function, first
P
P
write U = i fi pi xi and V = i pi xi temporarily. The quotient rule gives
∂B
2U (fi pi )V − U 2 pi
U
=β
= βpi
2
∂xi
V
V


U
2fi −
V


.

Although B is positive when the population is positive, some of its partial derivatives can be
negative. Adding an individual with very low reproductive competence changes the average
competence of the mating pool and may reduce total recruitment. The factor 2fi − U/V is the
reason the signs of the derivatives occur in a particular order when the fertilities decrease with
each grade. It is this ordered sign structure that will eventually help us obtain the sharp stability
result.
Lemma 3.1 (Positivity and boundedness). The nonnegative cone is forward invariant. Every
nonnegative initial state generates a global nonnegative solution, and
0 ≤ P (t) ≤ max{P (0), β/b}

(t ≥ 0).

Proof. At a boundary face x1 = 0, the first right-hand side is B(x) ≥ 0. At any other boundary
face xi = 0, its incoming transfer term is nonnegative. The vector field is locally Lipschitz away
from the origin. Although B is continuously differentiable on the nonnegative cone away from
the origin, its differentiability at the origin does not follow from its homogeneity. In particular,
we cannot simply invoke continuous differentiability to establish local Lipschitz continuity at the
origin. We therefore establish the Lipschitz estimate directly. Recall that
B(x) = β

U2
,
V

U=

n
X

fi pi xi ,

V =

i=1

n
X

p i xi .

i=1

Since 0 < fi ≤ 1 and xi ≥ 0, we have 0 ≤ U ≤ V . Consequently, for x ̸= 0,
0 ≤ B(x) = β

n
X
U2
p i xi .
≤ βV = β
V
i=1

Since the right-hand side tends to zero as x → 0, the definition B(0) = 0 makes B continuous at
the origin. For x ̸= 0, differentiation gives
∂B
2U (fi pi )V − U 2 pi
U
=β
= βpi
2
∂xi
V
V


2fi −

Using 0 ≤ U/V ≤ 1 and 0 < fi ≤ 1, we obtain
−1 ≤ 2fi −

U
≤ 2.
V

It follows that

∂B
≤ 2βpi .
∂xi
Therefore, using the Euclidean norm, we have
v
u n
uX
∥∇B(x)∥ ≤ 2β t p2 =: L.
i

i=1

26

U
V


.


Note that this bound is independent of x and remains valid arbitrarily close to the origin. Let x
and y be two nonzero vectors in Rn+ and consider the line segment joining them,
z(s) = y + s(x − y),

0 ≤ s ≤ 1.

Since Rn+ is convex, the entire segment lies in Rn+ . Moreover, since both endpoints are nonzero
and all participation weights are strictly positive, we have V (z(s)) > 0 for all s ∈ [0, 1].
Define
g(s) = B(z(s)).
By the chain rule,

g ′ (s) = ∇B(z(s)) · (x − y).

Applying the fundamental theorem of calculus, we obtain
B(x) − B(y) = g(1) − g(0) =

Z 1
0

g ′ (s) ds =

Z 1
0

∇B(z(s)) · (x − y) ds.

The Cauchy–Schwarz inequality and the uniform bound on the gradient yield
|B(x) − B(y)| ≤

Z 1

∥∇B(z(s))∥∥x − y∥ ds

0

≤ L∥x − y∥.
If one of the endpoints is the origin, the same inequality follows by continuity of B, by letting
that endpoint approach the origin through nonzero nonnegative vectors. Thus,
|B(x) − B(y)| ≤ L∥x − y∥,

x, y ∈ Rn+ .

We have therefore established that B is globally Lipschitz on Rn+ and, in particular, locally
Lipschitz in the sense of Definition 2.5.
The remaining terms in the vector field are polynomial in x, so the full vector field is locally
Lipschitz on Rn+ . By the boundary inequalities established at the beginning of the proof and
Proposition 2.7, the nonnegative cone is forward invariant. Summing all equations in (18) gives
P ′ = B(x) − µP − bP 2 .
Since 0 < pi ≤ 1, the estimate on B above gives
0 ≤ B(x) ≤ β

n
X

pi xi ≤ βP.

i=1

Consequently,

P ′ ≤ (β − µ)P − bP 2 ≤ βP − bP 2 .

Applying Theorem 2.8 to the solution of v ′ = βv − bv 2 with v(0) = P (0), we obtain
0 ≤ P (t) ≤ v(t) ≤ max{P (0), β/b}
throughout the maximal forward interval of existence. Each component satisfies 0 ≤ xi (t) ≤ P (t),
so the solution remains in a compact subset of Rn+ . Applying the continuation assertion in
Theorem 2.6 to the locally Lipschitz extension described in the proof of Proposition 2.7, we
conclude that the solution exists for all t ≥ 0. This proves the stated bound and global
existence.
27


3.2

Composition and abundance are separate variables

Suppose P > 0. The proportions of each fertility grade relative to the total population are xi /P
and add up to one. Therefore only n − 1 of the proportions are independent. We use cumulative
proportions as follows: let Ci = x1 + · · · + xi be the population size in the first i grades. Summing
the first i equations for i < n gives
Ci′ = B − (µ + bP )Ci − αi xi .
The only transfer that remains is the one leaving the first i grades. Differentiating Ci /P we have:
Ci
C ′ Ci P ′
= i−
P
P
P P


B
x i Ci B
Ci
=
− (µ + bP ) − αi −
− µ − bP
P
P
P
P P


B
Ci
xi
=
1−
− αi .
P
P
P
d
dt


The dynamics of the proportions is thus independent of the total population size. Set si =
P
T
j≤i xj /P for 1 ≤ i < n, s0 = 0, sn = 1. Let s = (s1 , . . . , sn−1 ) . If P > 0, the composition
equations and the radial equation form a triangular system:
s′i = R(s)(1 − si ) − αi (si − si−1 ),

R(s) =

B(x)
,
P

P ′ = [R(s) − µ − bP ]P.

(21)

Here R(s) is well defined through xi /P = si − si−1 for i < n and xn /P = 1 − sn−1 . The
transformation from x to (s, P ) is invertible whenever P > 0, with inverse
xi = P (si − si−1 ),

1 ≤ i ≤ n,

where s0 = 0 and sn = 1. For strictly positive populations,
0 < s1 < · · · < sn−1 < 1,

P > 0.

The transformation and its inverse are smooth on these open domains. Consequently, at a
strictly positive equilibrium, the full Jacobians in the two coordinate systems are similar. This
triangular form will allow us to distinguish composition stability in the cumulative proportions
from full-population stability.
The Jacobian of the reduced system. Denote by J the Jacobian of the first n−1 equations in
(21), evaluated at s∗ . These equations form an autonomous system in the cumulative proportions
si . Thus J is an ordinary Jacobian of order n − 1. When we refer to the composition Jacobian
below, we mean this matrix, not the Jacobian of the original n equations. Its characteristic
polynomial is det(λI − J). The full Jacobian in the coordinates (s, P ) has one additional diagonal
block, coming from the equation for total population. At a positive equilibrium this block is −bP ∗ ,
as shown in Proposition 3.2. Thus the full characteristic polynomial is (λ + bP ∗ ) det(λI − J). The
eigenvalues of J determine the local behavior of the proportions, and the additional eigenvalue
describes perturbations of total size at fixed composition.

28


3.3

Equilibrium proportions and scalar reduction

Let r = µ + bP ∗ at a positive equilibrium. This quantity is the common per capita mortality
rate: at an equilibrium the net growth rate of the total population is zero. Summing all equations
gives B = rP ∗ . If the first grade is in equilibrium, then
x∗1
r
.
=
∗
P
r + α1

(r + α1 )x∗1 = rP ∗ ,
For 2 ≤ i < n the balance equation gives

αi−1 x∗i−1
x∗i
=
.
P∗
r + αi P ∗
The same relation holds in the last grade with αn = 0. Applying this relation repeatedly yields
i−1
r j=1
αj
x∗i
=
,
Q
i
P∗
j=1 (r + αj )

Q

1 ≤ i ≤ n.

For i = n the factor r in the denominator cancels the numerator’s r. This product formula also
determines the characteristic equation. There is an equivalent tail-proportion interpretation. At
equilibrium, the total population size in grades i + 1, . . . , n changes only by inflow αi x∗i and
deaths. Hence
n
αi x∗i = r

X

x∗j .

j=i+1

Dividing by P ∗ and using x∗i /P ∗ as the difference between successive tail fractions gives the
product below. As r increases, each of its factors decreases. A larger common mortality therefore
shifts the equilibrium composition toward the earlier grades. For r > 0 define
Q0 (r) = 1,

i
Y

αj
Qi (r) =
r + αj
j=1

(

(i < n),

zi (r) =

Qi−1 (r) − Qi (r),
Qn−1 (r),

i < n,
i = n.

(22)

The zi are positive and sum to one. In the scalar reduction, U and V denote weighted sums of
proportions rather than of abundances. At x = P z(r), the corresponding abundance-based sums
are P U (r) and P V (r). Denote
U (r) =

X

fi pi zi (r),

V (r) =

i

X

pi zi (r),

i

H(r) = β

U (r)2
− r.
V (r)

(23)

Proposition 3.2 (Equilibrium correspondence and the slope determinant). Every strictly positive
equilibrium of (18) is uniquely represented by a root r > µ of H(r) = 0 through
r−µ
,
x∗i = P ∗ zi (r).
(24)
b
Conversely each such root gives a strictly positive equilibrium. At this equilibrium, the radial
eigenvalue is −bP ∗ . The remaining (n − 1) eigenvalues are those of J, the Jacobian of the first
n − 1 equations in (21) at s∗ , and
P∗ =

det(−J) = − det(−L)H ′ (r),

(25)

where L is the lower-bidiagonal Hurwitz matrix with Lii = −(r + αi ) for 1 ≤ i < n and Li,i−1 = αi
for 2 ≤ i < n. In particular a hyperbolic positive sink necessarily has H ′ (r) < 0; every equilibrium
with H ′ (r) > 0 has a positive real eigenvalue of J.
29


Proof.
Step 1: Existence of the equilibrium. The preceding scalar balance calculation shows that every
positive equilibrium has fractions zi (r). Substitution into the total population equation gives
R = r, or H(r) = 0. Conversely, choose a root r > µ. Set P ∗ = (r − µ)/b and x∗i = P ∗ zi (r). The
balance identities hold by construction and B = rP ∗ by the root equation. Since P ∗ > 0 and all
zi > 0, this is a strictly positive equilibrium. Thus the correspondence is exact.
Step 2: Separation of the eigenvalues. Order the variables as (s1 , . . . , sn−1 , P ). The first n − 1
equations do not depend on P . At an equilibrium, R(s∗ ) = µ + bP ∗ , so differentiating the last
equation with respect to P gives
∂
{[R(s) − µ − bP ]P } = R(s∗ ) − µ − 2bP ∗ = −bP ∗ .
∂P
The Jacobian of the full system in these coordinates is block lower triangular, with J as its
upper-left diagonal block. Its characteristic polynomial is therefore (λ + bP ∗ ) det(λI − J), in
agreement with the spectral splitting of Proposition 2.47. Since P ∗ > 0, stability reduces entirely
to the composition block.
Step 3: The Jacobian J of the reduced system. In the ith equation, the derivative with respect
to sj is
∂R ∗
(1 − s∗i )
(s ) − (r + αi )δij + αi δi−1,j .
∂sj
Here δij is one if i = j and zero otherwise; s0 = 0 is a constant, so it contributes no column. Thus
the Jacobian has the form


J = L + qg ,
T




L=



−(r + α1 )

0

α2

−(r + α2 )
..
.

0
0

···

Here
qi = 1 − s∗i (r) = Qi (r),

gj =

···
..
.
..
.

0
..
.

0
αn−1 −(r + αn−1 )





.



∂R ∗
(s (r)).
∂sj

The vector q consists of tail proportions and is distinct from the scalar mean fertility q(x). For
n = 2 the matrix L consists of its single diagonal entry. The subdiagonal in row i is αi , as follows
from differentiating −αi (si − si−1 ). The diagonal entries are strictly negative, so the triangular
matrix L is Hurwitz.
Step 4: Relating the determinant to the scalar derivative. For the purpose of differentiation,
extend the notation s∗ (r) to every r > 0 by setting
s∗i (r) = 1 − Qi (r),

1 ≤ i < n.

These are the candidate cumulative proportions determined by the transfer balance at the
prescribed common mortality rate r. They form an equilibrium of the composition system only
when H(r) = 0. They satisfy r(1 − s∗i ) − αi (s∗i − s∗i−1 ) = 0 for every r > 0. Differentiating with
respect to r, we obtain
ds∗
ds∗
(1 − s∗i ) − (r + αi ) i + αi i−1 = 0.
dr
dr
30


If wi = ds∗i /dr, the first n − 1 equations can be written as Lw = −q. Moreover, s∗i = 1 − Qi and
logarithmic differentiation of the product for Qi gives
wi = Qi

i
X

1
> 0.
r + αj
j=1

In particular w = (−L)−1 q. By the chain rule,
′

H (r) =

n−1
X

∂R ∗
(s (r)) wj − 1 = gT w − 1.
∂s
j
j=1

Evaluating at a root of H(r) = 0 and using the Jacobian obtained in Step 3, we have Jw =
Lw + qgT w = q(gT w − 1) = qH ′ (r). By Lemma 2.41, applied to −J = −L − qgT ,
h

i

det(−J) = det(−L) 1 − gT (−L)−1 q = det(−L)(1 − gT w) = − det(−L)H ′ (r).
As det(−L) = n−1
i=1 (r + αi ) > 0, the determinant sign is the opposite of the scalar slope.
Step 5: Necessary conditions for stability. If J is Hurwitz (Definition 2.2), its characteristic
polynomial is Hurwitz and has strictly positive coefficients, by the observation following Definition 2.49. In particular det(−J) > 0, forcing H ′ < 0. If H ′ > 0, the monic real polynomial
det(λI − J) is negative at zero and positive for sufficiently large positive λ, so Theorem 2.30 gives
a strictly positive real root. The instability conclusion follows from Theorem 2.3.
Q

3.4

A two-grade equilibrium

We illustrate the previous theorem with a two-dimensional case. Set α1 = 1, p1 = p2 = 1, f1 = 1,
f2 = 1/2, β = 16/9, µ = 1/2, and b = 1. For any r > 0,
z1 (r) =

r
,
r+1

z2 (r) =

1
,
r+1

U (r) =

r + 1/2
,
r+1

V (r) = 1.

At r = 1, U = 3/4 and H(1) = (16/9)(3/4)2 − 1 = 0. It follows that P ∗ = 1/2 and x∗1 = x∗2 = 1/4.
Since U ′ (r) = 1/[2(r + 1)2 ], we obtain
H ′ (1) = 2

16 3 1
2
−1=− .
9 48
3

One eigenvalue is the radial eigenvalue −1/2. The composition equation is the scalar equation
s′1 =

16
9


1 + s1
2

2

(1 − s1 ) − s1 .

Differentiating at s∗1 = 1/2 gives −4/3, in agreement with the scalar Jacobian identity J =
(r + α1 )H ′ (r) when n = 2. Both eigenvalues are negative. Thus the direct ODE calculation, the
equilibrium derivative and the spectral reduction agree. For a three-grade or larger system the
determinant alone would no longer determine both or all of the eigenvalues.
Remark 3.3. The scalar equation is independent of µ and b. The mortality parameter µ determines
which roots correspond to positive equilibria, and b rescales their abundances through P ∗ =
(r − µ)/b.
31


4

Number and stability of positive equilibria

In this section, we establish sharp upper bounds on the number of positive equilibria and locally
exponentially stable positive equilibria. We show that both bounds can be attained simultaneously
for any prescribed vector of participation weights. We then establish a sharp lower bound on
fertility above which multiple positive equilibria cannot occur.

4.1

Sharp bounds on the number of equilibria and sinks

Theorem 4.1. For each prescribed participation vector p = (p1 , . . . , pn )T ∈ (0, 1]n , (18)–(20)
admits at most 2n − 1 distinct strictly positive equilibria and at most n hyperbolic positive sinks.
For every such fixed p, there exist strictly decreasing positive fertilities, positive transition rates,
β = 1, b > 0 and µ > 0 for which the system has exactly 2n − 1 distinct strictly positive equilibria
corresponding to simple roots of H and exactly n hyperbolic sinks.
Proof.
Part I: Counting equilibria. An essential point is that the bound is on the number of distinct
positive equilibria at a fixed parameter set. We do not count a multiple root several times, and
we do not count a root r ≤ µ as a surviving population. The degree argument first bounds the
larger set of roots r > 0; the surviving set is a subset.
Define
D(r) =

n−1
Y

(r + αj ),

Φ(r) = D(r)U (r),

Ω(r) = D(r)V (r) and Ψ(r) = βΦ(r)2 − rD(r)Ω(r).

j=1

Since D(r) is a common denominator of the rational functions U (r) and V (r), the functions Φ(r)
and Ω(r) are polynomials of degree at most n − 1. Note that D(r) is a polynomial of degree n − 1
with leading coefficient one. From (22), as r → ∞, we have
z1 (r) → 1,

zi (r) → 0,

i = 2, . . . , n.

Consequently,
lim U (r) = lim

r→∞

r→∞

n
X

fi pi zi (r) = f1 p1 = p1 ,

i=1

lim V (r) = lim

r→∞

r→∞

Since p1 > 0 and
lim

n
X

D(r)

r→∞ r n−1

it follows that
lim

Φ(r)

r→∞ r n−1

pi zi (r) = p1 .

i=1

= p1 ,

= 1,
lim

Ω(r)

r→∞ r n−1

= p1 .

Thus both Φ(r) and Ω(r) have degree exactly n − 1 and leading coefficient p1 .
It follows that
deg(βΦ2 ) = 2n − 2,

32


whereas

deg(rDΩ) = 1 + (n − 1) + (n − 1) = 2n − 1.

Therefore, the highest-degree term of Ψ(r) comes exclusively from −rD(r)Ω(r) and is given by
−p1 r2n−1 . Hence Ψ(r) has degree exactly 2n − 1 with a strictly negative leading coefficient. Next,
we evaluate Ψ(r) at r = 0. Recall from (22) that
i−1
Y

r
zi (r) =

j=1
i
Y

n−1
Y

αj
,

(r + αj )

αj

j=1
i = 1, . . . , n − 1, and zn (r) = n−1
Y

.

(r + αj )

j=1

j=1

Since all transition rates are strictly positive, these expressions are well defined at r = 0 and give
zi (0) = 0,
Consequently,

U (0) = fn pn ,

i = 1, . . . , n − 1,

zn (0) = 1.

V (0) = pn , and hence Φ(0) = D(0)fn pn .

Evaluating Ψ(r) at r = 0, we obtain
Ψ(0) = βΦ(0)2 − 0 · D(0)Ω(0) = β[fn pn D(0)]2 .
Since D(0) = n−1
j=1 αj > 0 and β, fn and pn are strictly positive, we have Ψ(0) > 0. Thus we
have established that
Ψ(0) > 0,
lim Ψ(r) = −∞.
Q

r→∞

Furthermore, by the definitions of Φ and Ω,
H(r) = β

U (r)2
Φ(r)2
βΦ(r)2 − rD(r)Ω(r)
Ψ(r)
−r =β
−r =
=
.
V (r)
D(r)Ω(r)
D(r)Ω(r)
D(r)Ω(r)

Since D(r)Ω(r) > 0 for all r > 0, the positive zeros of H(r) coincide with the positive zeros of
Ψ(r). As Ψ(r) is a polynomial of degree 2n − 1, it has at most 2n − 1 distinct positive zeros.
Note that r = 0 is used here only to evaluate the polynomial and the limiting stage fractions. A
strictly positive population equilibrium requires r > µ. By Proposition 3.2, the number of strictly
positive equilibria is therefore at most 2n − 1.
A hyperbolic sink corresponds to a root with H ′ (r) < 0 by the determinant formula. Thus
each such root is simple and H(r) changes sign from positive to negative as r increases through
the root. Between two consecutive roots of this type, H(r) must return from negative to positive.
By Theorem 2.30, there must be at least one distinct intervening root. Therefore, k hyperbolic
positive sinks require at least 2k − 1 distinct positive roots of H. Since H has at most 2n − 1
distinct positive roots, we obtain k ≤ n.
Part II: Constructing the maximal number of equilibria. To establish sharpness, we construct,
via induction, a chain one grade at a time, keeping the participation weights fixed. The main
idea is to append a grade with very small fertility and a very small transition rate. We will
show that this construction preserves the existing roots of the equilibrium equation and their
stability properties, while introducing two additional roots, one of which corresponds to a stable
equilibrium.
33


Fix the entire participation vector p = (p1 , . . . , pn )T and set β = 1. For each m = 1, . . . , n,
consider the chain consisting of the first m grades, with participation weights p1 , . . . , pm . Denote
its scalar equilibrium function by
Hm (r) =

Um (r)2
− r,
Vm (r)

where Um and Vm are the weighted sums defined in (23) for the m-grade chain.
Induction claim. For each m = 1, . . . , n, there exist fertilities
1 = f1 > f2 > · · · > fm > 0
and positive transition rates α1 , . . . , αm−1 such that:
1. Hm has exactly 2m − 1 distinct simple positive roots,
0 < r1 < r2 < · · · < r2m−1 .
2. Exactly m of these roots correspond to equilibria of the reduced system of proportions
whose Jacobian is Hurwitz.
3. There exist 2m positive test points
0 < ξ1 < ξ2 < · · · < ξ2m
at which Hm has alternating strict signs, that is,
Hm (ξ2j−1 ) > 0,

Hm (ξ2j ) < 0,

j = 1, . . . , m.

The choice of the mortality parameter µ is postponed until the construction is complete. Thus,
during the induction, we count positive roots of Hm without imposing the additional requirement
r > µ. At the last stage, µ will be chosen sufficiently small so that every constructed root
corresponds to a strictly positive population equilibrium.
Base case (m = 1). With f1 = 1, the recruitment rate per individual is
R = p1 f12 = p1 , and therefore H1 (r) = p1 − r.
The function H1 has exactly one simple positive root, r1 = p1 . Moreover, choosing
ξ1 =
we have

p1
,
2

ξ2 = 2p1 ,

p1
> 0,
H1 (ξ2 ) = −p1 < 0.
2
For m = 1, there are no independent composition variables. The reduced Jacobian is the empty
matrix, which is Hurwitz since it has no eigenvalues. Thus the unique root satisfies the second
assertion of the induction claim as well. All three assertions hold for m = 1.
Inductive step: construction of grade m + 1. Suppose that the induction claim holds for some
m < n. In particular, the fertilities f1 , . . . , fm , the transition rates α1 , . . . , αm−1 , and the test
H1 (ξ1 ) =

34


points ξ1 , . . . , ξ2m have already been chosen. We append a new grade with the prescribed
participation weight pm+1 and choose
αm = a,

fm+1 = a2 ,

√
where a > 0 is sufficiently small. In particular, we require a < fm , so that the fertilities
remain strictly decreasing. All previously chosen parameters are kept fixed. We must show
that the resulting function Hm+1 has 2m + 1 distinct simple positive roots, that m + 1 of them
correspond to stable equilibria of the reduced system, and that there are 2m + 2 test points with
alternating strict signs. In what follows, U , V and Qi without a chain-size subscript refer to the
new (m + 1)-grade chain.
Step 1: Persistence of roots near the old equilibrium roots. Recall that, in the m-grade chain, the
fraction of the population in the terminal grade is Qm−1 (r). After appending the new grade, this
fraction is divided between grades m and m + 1 as follows:
zm (r) = Qm−1 (r) − Qm (r),
where

zm+1 (r) = Qm (r),

a
.
a+r
All earlier grade fractions remain unchanged. Consequently, the changes in the weighted sums are
Qm (r) = Qm−1 (r)

U (r) − Um (r) = a2 pm+1 − fm pm Qm (r),


V (r) − Vm (r) = pm+1 − pm Qm (r).


Since the fertilities and participation weights do not exceed one, we obtain
|U (r) − Um (r)| ≤ Qm (r),

|V (r) − Vm (r)| ≤ Qm (r).

Furthermore,

a
a
≤ .
a+r
r
Thus, for every fixed r > 0, the changes in the weighted sums tend to zero as a → 0+ . To estimate
the corresponding change in the equilibrium function, let
0 < Qm (r) ≤

pmin =

min

1≤i≤m+1

pi > 0.

Since the grade fractions are nonnegative and sum to one,
0 < Um (r), U (r) ≤ 1,

Vm (r), V (r) ≥ pmin .

It follows that
|Hm+1 (r) − Hm (r)| =

U (r)2 Um (r)2
−
V (r)
Vm (r)

|Vm (r) − V (r)|
|U (r)2 − Um (r)2 |
+ Um (r)2
V (r)
V (r)Vm (r)
2
1
≤
|U (r) − Um (r)| + 2 |V (r) − Vm (r)|
pmin
pmin


2
1
a
≤
+ 2
.
pmin pmin r

≤

35


In particular,

lim Hm+1 (r) = Hm (r)

for every fixed r > 0.

a→0+

We now apply this estimate at the old test points. Let
δ = min |Hm (ξj )| > 0,

ξmin = ξ1 ,

1≤j≤2m

and put
C0 =
Then

1

2


ξmin

+

pmin

1


p2min

.

max |Hm+1 (ξj ) − Hm (ξj )| ≤ C0 a.

1≤j≤2m

Choosing a sufficiently small that

δ
C0 a < ,
2
we ensure that Hm+1 has the same sign as Hm at every old test point. Hence, by the intermediate
value theorem, each of the 2m − 1 intervals
(ξj , ξj+1 ),

j = 1, . . . , 2m − 1,

contains a root of Hm+1 .
Step 2: Estimates near the new terminal grade. We next show that two additional roots can be
introduced below the first old test point ξ1 . For numbers u1 , . . . , um ∈ [0, 1], we have
1−

m
Y

uj ≤

j=1

m
X

(1 − uj ).

j=1

This inequality follows by induction from the identity
1 − uv = (1 − u) + u(1 − v) ≤ (1 − u) + (1 − v).
Applying the inequality to the product defining Qm , we obtain
m
Y

m
X
αj
αj
1 − Qm (r) = 1 −
≤
1−
r + αj
r + αj
j=1
j=1

Since αm = a, this gives



m−1
X

1 − Qm (r) ≤ r 

!

=

m
X

m
X
r
1
≤r
.
r + αj
α
j=1
j=1 j



1
1
+ .
α
a
j=1 j

In particular, for 0 < r ≤ a3 ,
1 − Qm (r) ≤ a

3

m−1
X

1
+ a2 = O(a2 ).
α
j
j=1

36


Here and below, all old parameters are held fixed as a → 0+ . The estimate is uniform for
0 < r ≤ a3 . Since Qm (r) is the fraction of the population in the new terminal grade, the sum of
all earlier grade fractions is 1 − Qm (r). Therefore,
U (r) =

m
X

fi pi zi (r) + a2 pm+1 Qm (r)

i=1

≤ 1 − Qm (r) + a2
= O(a2 ).
Moreover,

V (r) ≥ pm+1 Qm (r).

Since Qm (r) = 1 − O(a2 ), for sufficiently small a we have
V (r) ≥

pm+1
> 0.
2

Combining these estimates, we obtain
U (r) = O(a2 ),

V (r) ≥

pm+1
,
2

U (r)2
= O(a4 )
V (r)

uniformly for 0 < r ≤ a3 . Thus, in this range of r, most of the population is concentrated in the
almost sterile terminal grade, and the recruitment rate per individual is of order at most a4 .
Step 3: Construction of two additional roots. We introduce two new test points
ta =

pm+1 a4
,
4

ra = a3 .

For sufficiently small a > 0, they satisfy 0 < ta < ra < ξ1 . The purpose of these two test points is
to compare mortality of order a3 and a4 with the small recruitment rate established in Step 2.
At the larger test point ra = a3 , we have
Hm+1 (ra ) =

U (ra )2
− a3 = O(a4 ) − a3 < 0
V (ra )

for sufficiently small a. At the smaller test point ta , recall that every fertility is at least a2 . Hence
U (ta ) =

m+1
X

fi pi zi (ta ) ≥ a2

i=1

m+1
X

pi zi (ta ) = a2 V (ta ).

i=1

Using the lower bound for V obtained in Step 2, we find that
Hm+1 (ta ) =

U (ta )2
pm+1 a4
pm+1 a4 pm+1 a4
pm+1 a4
− ta ≥ a4 V (ta ) −
≥
−
=
> 0.
V (ta )
4
2
4
4

Since Step 1 guarantees that Hm+1 (ξ1 ) > 0, we have established the three signs
Hm+1 (ta ) > 0,

Hm+1 (ra ) < 0,

Hm+1 (ξ1 ) > 0.

The intermediate value theorem therefore gives at least one root in each of the intervals
(ta , ra ),

(ra , ξ1 ).
37


Together with the old test points, we now have an increasing sequence of 2m + 2 test points
ta , ra , ξ1 , ξ2 , . . . , ξ2m ,
at which Hm+1 has the alternating strict signs
+, −, +, −, . . . , +, −.
Thus Hm+1 has at least (2m − 1) + 2 = 2m + 1 distinct positive roots. On the other hand, by Part
I, the polynomial associated with Hm+1 has degree 2(m + 1) − 1 = 2m + 1. It follows that Hm+1
has exactly 2m + 1 distinct positive roots, one in each interval between successive test points.
Moreover, all these roots are simple: if any root had multiplicity greater than one, the sum of the
multiplicities would exceed the degree of the polynomial. We have therefore established the first
and third properties of the induction claim for m + 1. To complete the inductive step, it remains
to show that the m previously stable reduced equilibria remain stable and that the new lowest
equilibrium is also stable. This is established in Part III below.
Part III: Stability of the constructed equilibria. We have established that the (m + 1)-grade
chain has exactly 2m + 1 distinct simple positive roots. To complete the inductive step, we must
show that exactly m + 1 of the corresponding equilibria of the reduced system are hyperbolic
sinks.
Step 1: Preservation of stability at the old equilibria. Let rold be any root of Hm . Since this
root is simple, we can choose an arbitrarily small closed interval around it, contained in the
corresponding interval (ξj , ξj+1 ), at whose endpoints Hm has opposite signs. By Part II, for every
fixed r > 0,
lim Hm+1 (r) = Hm (r).
a→0+

Therefore, for sufficiently small a, the signs at the endpoints of the chosen interval are preserved.
The intermediate value theorem guarantees a root r(a) of Hm+1 in this interval. Since Part II
established that there is exactly one root in each old test-point interval, and since the smaller
interval can be chosen arbitrarily close to rold , we conclude that
lim r(a) = rold .

a→0+

We now examine the Jacobian of the reduced system at the equilibrium corresponding to r(a).
Since rold > 0, we have
Qm (r(a)) = Qm−1 (r(a))

a
−→ 0
a + r(a)

as a → 0+ .

Thus the fraction of the population in the newly appended grade tends to zero. In terms of the
cumulative proportions, this means that
sm = 1 − Qm (r(a)) −→ 1.
The last equation of the new reduced system is
s′m = R(s)(1 − sm ) − a(sm − sm−1 ).
Its partial derivatives with respect to the old coordinates are
∂R
∂s′m
= (1 − sm )
+ aδj,m−1 ,
∂sj
∂sj
38

j = 1, . . . , m − 1,


whereas

∂s′m
∂R
= (1 − sm )
− R(s) − a.
∂sm
∂sm

Since sm → 1 and R(s) = r(a) → rold at the equilibrium, we obtain
∂s′m
−→ 0,
∂sj

j = 1, . . . , m − 1, and

∂s′m
−→ −rold .
∂sm

On the face sm = 1, the recruitment function reduces to that of the old m-grade chain. Consequently, the upper-left block of the new Jacobian converges to the Jacobian Jold of the old
reduced system. The limiting Jacobian therefore has the form
!

lim J(a) =

a→0+

Jold
∗
,
T
0
−rold

where ∗ denotes a column whose entries are not needed for determining the eigenvalues of the
limiting matrix. For m = 1, only the scalar block −rold is present. The characteristic polynomial
of the limiting matrix is
(λ + rold ) det(λI − Jold ).
Hence, whenever Jold is Hurwitz, the limiting matrix is also Hurwitz, since rold > 0. By
Corollary 2.62, the new Jacobian J(a) remains Hurwitz for sufficiently small a > 0. By the
induction hypothesis, there are m such stable equilibria in the old reduced system. Since their
number is finite, we can choose a sufficiently small that the stability of all m equilibria is preserved.
Step 2: Stability of the new lowest equilibrium. Let r∗ (a) ∈ (ta , ra ) denote the smallest positive
root constructed in Part II. Recall that ra = a3 and that, uniformly for 0 < r ≤ a3 ,
U (r) = O(a2 ),

V (r) ≥

pm+1
> 0.
2

Since Hm+1 (r∗ ) = 0, we also have
r∗ =

U (r∗ )2
= O(a4 ).
V (r∗ )

′
Although this root is a downward crossing, we cannot infer stability from the sign of Hm+1
(r∗ )
alone in arbitrary dimension. We instead apply the stability criterion of Proposition 2.43. Let

gi =

∂R
,
∂si

i = 1, . . . , m,

evaluated at the new equilibrium. Since
R=

U2
,
V

∂U
= fi pi − fi+1 pi+1 ,
∂si

differentiation gives
U
gi = 2 (fi pi − fi+1 pi+1 ) −
V


U
V

∂V
= pi − pi+1 ,
∂si
2

(pi − pi+1 ).

The estimates above imply that VU = O(a2 ). Since all fertilities and participation weights are
bounded, it follows that
gi = O(a2 ),
i = 1, . . . , m.
39


Recall from Proposition 3.2 that the Jacobian of the reduced system has the form
w = −L−1 q,

J = L + qgT ,

where L is a Hurwitz Metzler matrix, qi = Qi , and q, w ≫ 0. Moreover, the components of w
satisfy
i
i
X
X
1
1
wi = Qi
≤
.
r + αj
α
j=1 ∗
j=1 j
Since all the old transition rates are fixed and αm = a, we have
wi = O(1),

wm = O(a−1 ).

i = 1, . . . , m − 1,

Combining these estimates with gi = O(a2 ) gives
m
X
i=1

|gi |wi =

m−1
X

|gi |wi + |gm |wm = O(a2 ) + O(a2 )O(a−1 ) = O(a).

i=1

In particular, for sufficiently small a > 0,
m
X

|gi |wi < 1.

i=1

Since Lw = −q, all the assumptions of Proposition 2.43 are satisfied. Therefore, J is Hurwitz, and
the new lowest equilibrium is a hyperbolic sink of the reduced system. Although the small terminal
transition rate increases the sensitivity wm , the recruitment sensitivities decrease sufficiently
rapidly to compensate for this increase. This is why the choice fm+1 = a2 ensures the small-gain
condition at the new lowest root.
Step 3: Completion of the induction. We have constructed 2m + 1 distinct simple positive roots,
of which at least m + 1 correspond to hyperbolic sinks: the m equilibria whose stability was
preserved in Step 1 and the new lowest equilibrium established in Step 2. Since the signs at the
2m + 2 test points alternate and the roots are simple, there are exactly m + 1 downward crossings
and m upward crossings. By the determinant identity in Proposition 3.2, an upward crossing
cannot correspond to a hyperbolic sink. Thus the new chain has exactly m + 1 hyperbolic sinks
in the reduced system. We have therefore established all three properties of the induction claim
for m + 1:
2m + 1 distinct simple positive roots,
m+1

hyperbolic sinks of the reduced system,

2m + 2

test points with alternating strict signs.

All the conditions imposed in Parts II and III hold simultaneously for sufficiently small a > 0.
We fix one such value of a before appending any further grade. Starting with m = 1, we repeat
the construction until the number of grades is n. Finally, let r1 , . . . , r2n−1 be the positive roots of
the resulting function Hn . Choose
0<µ<

min

1≤j≤2n−1

rj

and any b > 0. By Proposition 3.2, each root now corresponds to a strictly positive population
equilibrium with
rj − µ
P∗ =
> 0.
b
40


Since the additional eigenvalue of the full system is −bP ∗ < 0, each of the n hyperbolic sinks of
the reduced system gives a hyperbolic positive sink of the full system. Together with the upper
bounds established in Part I, this completes the proof.
Remark 4.2 (Scale separation in sharpness). The induction is constructive in the existence sense
but not designed for parameter magnitudes representative of any particular population. An exact
three-grade example is provided in Appendix A.2.

4.2

A fertility condition preventing multiple equilibria

The preceding construction relies on a sufficiently severe fertility reduction. A lower bound on
the fertility of every grade can rule out the phenomenon altogether. The reason is that the
recruitment map then becomes nondecreasing in each component. We show this in the following
result.
Proposition 4.3 (A fertility threshold excluding multiple equilibria). If fn ≥ 12 , then for arbitrary
n, positive transitions and positive participation weights, the model has at most one strictly positive
equilibrium. The floor 12 is sharp as a universal possibility threshold: for every 0 < c < 12 one can
choose admissible parameters with fn = c and at least two hyperbolic positive sinks.
Unlike the attainment result in Theorem 4.1, the sharpness assertion here allows the participation weights to be chosen as part of the construction.
Proof. Denote θ = (

P

fi pi xi )/(

P

pi xi ) ∈ [fn , 1]. For x ≫ 0,
∂B
= βθpi (2fi − θ).
∂xi

If fn ≥ 1/2, every derivative is nonnegative because 2fi ≥ 1 ≥ θ. Let T denote the n-by-n
lower-bidiagonal transfer matrix with diagonal entries −αi , subdiagonal entries αi−1 , and αn = 0.
Denote v(s) = (sI − T )−1 e1 for s > 0. Every component is positive and strictly decreasing in
s, as follows from the explicit product formula in (30) below. Since B is nondecreasing in each
of its variables and positively homogeneous, B(v(s)) is strictly decreasing: every component of
v(s) decreases strictly, and B is strictly increasing in at least its first argument. At equilibrium
z(s) = sv(s); homogeneity gives H(s) = s[B(v(s)) − 1]. Consequently B(v(s)) = 1 has at most
one positive solution.
To prove sharpness, first consider two fertility grades with f = (1, c)T and p = (1, p)T , where
0 < c < 1/2 and p > 0 will be small. In the ratio y = x1 /x2 the composition equation reduces to
y′ = β

(y + cp)2
− α1 y(1 + y).
y+p

Its positive equilibria solve G(y) = α1 /β, where
G(y) =

(y + cp)2
,
y(y + p)(1 + y)

(y + cp) Dp (y)
G′ (y) = − 2
,
y (y + p)2 (1 + y)2

Dp (y) = y 3 + 3cpy 2 + p[2c(1 + p) − 1]y + cp2 .

41


Two-grade reduction. If y = x1 /x2 , differentiating gives y ′ = x′1 /x2 − yx′2 /x2 . In the twograde equations the common mortality terms cancel, and x′2 = α1 x1 − (µ + bP )x2 . Substituting
the recruitment law gives the stated equation. For positive y, its right-hand side can be written
βy(1 + y)(G(y) − α1 /β). Thus at a root its derivative has the sign of G′ (y). The quotient rule for
G gives the displayed cubic Dp . For y ↓ 0, G(y) → +∞, whereas G(y) → 0 as y → +∞. The
argument below finds a region where G′ (y) > 0 between regions where it is negative, and chooses
a horizontal line intersecting all three branches. The equation after clearing denominators is
cubic, so three distinct intersections
already account for its degree and are simple.
√
√
Take y = t p with 0 < t < 1 − 2c. Then
√
p−3/2 Dp (t p) −→ t(t2 + 2c − 1) < 0

(p ↓ 0).

Meanwhile Dp (0) = cp2 > 0 and Dp (y) > 0 for all sufficiently large y. Thus for small positive
p, the graph of G has a strict local minimum followed by a strict local maximum. Choose α1 /β
strictly between these two levels. The equation has three distinct simple positive solutions by
Theorem 2.30 and the degree bound, the first and third being attracting in the scalar composition
equation by Theorem 2.3. Taking µ smaller than their intrinsic birth rates ensures strictly positive
abundances and negative radial eigenvalues; hence two hyperbolic positive sinks exist.
For n > 2, choose c < f2 < 1/2 so that the preceding two-grade construction gives two strictly
positive hyperbolic sinks. Choose any strictly decreasing intermediate fertilities f2 > f3 > · · · >
fn = c and strictly positive participation weights for the appended grades. We append one
terminal grade at a time. If the old m-grade system has two strictly positive hyperbolic sinks
A∗(1) , A∗(2) , let a be the transfer rate from grade m to the newly appended grade m + 1. At
a = 0, each augmented boundary equilibrium (A∗(k) , 0) has full Jacobian of block form
(k)

Jold
0

!

∗
,
−rk

rk = µ + bPk∗ > 0.

Indeed the last equation is x′m+1 = axm − (µ + bP )xm+1 , so its derivatives with respect to the
old coordinates vanish at a = 0, while the new transverse diagonal entry is −rk . Therefore both
augmented boundary equilibria are hyperbolic sinks. Corollary 2.63 continues both equilibria as
hyperbolic sinks for all sufficiently small a > 0. Their original m components remain positive by
continuity, and the new terminal balance equation gives exactly
x∗m+1 (a) =

ax∗m (a)
> 0.
µ + bP ∗ (a)

Thus both equilibria become strictly positive. Choose each successive positive transfer rate after
the preceding system is fixed, small enough to preserve both sinks. This completes the induction
up to n grades with fn = c.
Remark 4.4. The fertility-floor condition addresses equilibrium multiplicity. The dimension
threshold in Section 6 addresses local stability at a given equilibrium.

5

Stability criteria for arbitrary numbers of grades

The rank-one resolvent and small-gain arguments below use classical positive-system and feedback
ideas; see [23, 24, 25, 26] for related, but structurally different, negative-feedback criteria. A
42


negative equilibrium slope is necessary for a hyperbolic sink. Sufficient conditions for local stability
are stated in terms of the quantities qi = Qi = 1 − s∗i , the fraction beyond grade i; gi = ∂R/∂si ,
the sensitivity of per capita recruitment to the cumulative proportion; and wi = ds∗i /dr > 0, the
P
equilibrium response to common mortality. The chain rule gives i gi wi = 1 + H ′ (r). A negative
slope says that this signed sum is less than one. A stronger condition bounds the sum of the
absolute magnitudes. When the summands have different signs these two conditions are quite
different.

5.1

Composition feedback and exact resolvent

Recall that in cumulative coordinates the grade fractions are zi = si − si−1 , where s0 = 0 and
sn = 1. Thus the weighted sums U and V can be written as
U (s) = fn pn +

n−1
X

(fi pi − fi+1 pi+1 )si ,

V (s) = pn +

i=1

n−1
X

(pi − pi+1 )si .

i=1

An increase in si , with the other cumulative proportions held fixed, corresponds to a transfer of
individuals from grade i + 1 to grade i. Consequently,
∂U
= fi pi − fi+1 pi+1 ,
∂si

∂V
= pi − pi+1 .
∂si

Applying the quotient rule to the recruitment rate per individual, R = βU 2 /V , we obtain
gi =

U
U2
∂R
= 2β (fi pi − fi+1 pi+1 ) − β 2 (pi − pi+1 ).
∂si
V
V

Introducing the participation-weighted mean fertility θ = VU (s)
(s) , we obtain
gi = βθ [2(fi pi − fi+1 pi+1 ) − θ(pi − pi+1 )] ,

1 ≤ i < n.

(26)

Since θ is a weighted mean of the fertilities, fn ≤ θ ≤ f1 . Recall also from Proposition 3.2 that
w = −L−1 q ≫ 0.

J = L + qgT ,

Theorem 5.1 (Three arbitrary-dimensional sufficient criteria). Consider any strictly positive
equilibrium of (18)–(20). Each of the following conditions independently suffices for the equilibrium
to be a hyperbolic sink:
(a) Ordered cumulative feedback. Assume that H ′ (r) < 0 and that gi ≥ 0 for all 1 ≤ i < n. A
sufficient condition on the parameters for the second hypothesis to hold is
(

2(fi pi − fi+1 pi+1 ) ≥

f1 (pi − pi+1 ),
fn (pi − pi+1 ),

pi ≥ pi+1 ,
pi < pi+1 ,

1 ≤ i < n.

(27)

(b) Pointwise signed small gain.
n−1
X

|gi |wi < 1.

i=1

43

(28)


(c) Positive marginal recruitment confined to the first grade.
H ′ (r) < 0

∂B ∗
(x ) ≤ 0,
∂xi

and

2 ≤ i ≤ n.

(29)

For the recruitment function (20), the second condition is equivalent to θ(r) ≥ 2f2 . Moreover,
the function
U (r)
θ(r) =
V (r)
is strictly increasing in r. Therefore, the single parameter inequality θ(µ) ≥ 2f2 guarantees
the required sign of the recruitment derivatives at every positive equilibrium.
If at least one of these criteria is satisfied at each simple downward root, all such roots
correspond to hyperbolic sinks, whereas every simple upward root corresponds to an unstable
equilibrium. If, in addition, all roots corresponding to positive equilibria are simple, the sinks and
unstable equilibria alternate in increasing order of r.
Proof. (a) Ordered cumulative feedback. Recall that the Jacobian of the reduced system is
J = L + qgT .
The off-diagonal entries of L are nonnegative. Since qi > 0 and gj ≥ 0, we also have qi gj ≥ 0.
Consequently, J is a Metzler matrix (Definition 2.34). By the proof of Proposition 3.2,
Jw = H ′ (r)q.
Since H ′ (r) < 0 and q ≫ 0, it follows that
(Jw)i = qi H ′ (r) < 0,

1 ≤ i < n.

In the rescaled coordinates obtained by dividing component i by wi , the ith row sum of the
Jacobian is
qi ′
(Jw)i
=
H (r) < 0.
wi
wi
Thus every row sum is strictly negative. Proposition 2.37, which follows from Lemma 2.36, implies
that J is Hurwitz. It remains to justify the sufficient condition (27). Since βθ > 0, the sign of gi
in (26) is determined by the expression
2(fi pi − fi+1 pi+1 ) − θ(pi − pi+1 ).
This expression is affine in θ, and fn ≤ θ ≤ f1 . If pi ≥ pi+1 , the expression is nonincreasing in θ
and attains its minimum at θ = f1 . If pi < pi+1 , it is increasing in θ and attains its minimum at
θ = fn . Requiring these minima to be nonnegative gives precisely condition (27). In particular, if
all participation weights are equal, pi = p, then
gi = 2βθp(fi − fi+1 ) > 0.
Thus, with equal participation weights, every positive equilibrium with H ′ (r) < 0 is a hyperbolic
sink, regardless of the number of fertility grades.

44


(b) Pointwise signed small gain. By Proposition 3.2, the Jacobian of the reduced system has the
form
J = L + qgT ,
Lw = −q,
where L is Metzler and both w and q are strictly positive. The inequality
n−1
X

|gi |wi < 1

i=1

is precisely the hypothesis of Proposition 2.43. The weighted Gershgorin argument given there
(Lemma 2.36) implies that J is Hurwitz without requiring its off-diagonal entries to have a
particular sign. Since the remaining eigenvalue of the full system is −bP ∗ < 0, the equilibrium is
a hyperbolic sink by Theorem 2.3.
(c) Positive marginal recruitment confined to the first grade. In this case, the components of
g need not have the same sign. We therefore use the derivatives of the original recruitment
function and the characteristic equation associated with the chain. Unlike the first two criteria,
this argument uses the renewal characteristic equation derived independently in the following
subsection. We state the required identities here and refer to Proposition 5.2 for their derivation.
At a fixed positive equilibrium, define
vi (s) = Q

Q

j<i αj

j≤i (s + αj )

By Property 2.46,

ci =

,

n
X

zi (r) ∂B ∗
(x ),
r ∂xi

αn = 0.

(30)

ci = 1.

i=1

Let aj = r + αj ,

an = r, and define

j < n,

ηi (λ) =

i
Y
aj
vi (r + λ)
=
,
vi (r)
a
+
λ
j
j=1

η0 = 1.

We also introduce the functions

1 − ηi (λ)
.
λ
Since ηi (0) = 1, the singularity of Ki at zero is removable, and
Ki (λ) =

Ki (0) =

i
X
1
j=1

aj

.

As shown in Proposition 5.2, for λ ̸= 0 with ℜλ ≥ 0, the number λ is an eigenvalue of the reduced
system if and only if
F (λ) = 1 −

n
X

ci ηi (λ) = 0.

i=1

Using

i ci = 1, we can write

P

F (λ) =

n
X

ci 1 − ηi (λ) , and hence


i=1

45

n
F (λ) X
=
ci Ki (λ).
λ
i=1


One factor of λ is removed because F (0) = 0 is an identity resulting from the degree-one
homogeneity of the recruitment function. If F has a multiple zero at the origin, division by λ
removes only one of its zero factors. We now derive an expression for Ki (λ). Observe that
ak
ηk−1 (λ) − ηk (λ) = ηk−1 (λ) 1 −
ak + λ


=

ληk−1 (λ)
.
ak + λ

Summing these identities for k = 1, . . . , i gives
1 − ηi (λ) = λ

i
X
ηk−1 (λ)

a +λ
k=1 k

.

Consequently,
Ki (λ) =

i
X
ηk−1 (λ)
k=1

In particular,
K1 (λ) =

ak + λ

.

1
.
a1 + λ

Dividing the expression for Ki by K1 and simplifying gives
k−1
i
X
aj
a1 j=2
Ki (λ)
.
=1+
Qk
K1 (λ)
j=2 (λ + aj )
k=2

Q

(31)

Every summand is a positive constant multiplied by a product of rational factors of the form
aj /(aj + λ). By Property 2.21, for ℜλ ≥ 0,
Ki (0)
Ki (λ)
≤
.
K1 (λ)
K1 (0)
Condition (29) implies that ci ≤ 0 for i ≥ 2. Since i ci = 1, we also have c1 > 0. By the slope
formula (33),
n
n
X
H ′ (r) X
|ci |Ki (0).
ci Ki (0) = c1 K1 (0) −
0<−
=
r
i=2
i=1
P

It follows that

n
X
i=2

|ci |

Ki (0)
< c1 .
K1 (0)

Therefore, for every λ with ℜλ ≥ 0,
n
X
i=2

Since

|ci |

n
n
X
X
Ki (λ)
Ki (λ)
Ki (0)
≤
|ci |
≤
|ci |
< c1 .
K1 (λ)
K1 (λ)
K1 (0)
i=2
i=2
n
X
Ki (λ)
F (λ)
= K1 (λ) c1 −
|ci |
,
λ
K1 (λ)
i=2

"

#

and K1 (λ) ̸= 0 for ℜλ ≥ 0, the function F (λ)/λ cannot vanish in the closed right half-plane. By
Proposition 5.2, all eigenvalues of the reduced system have strictly negative real parts. Together
46


with Proposition 3.2 and Theorem 2.3, this proves the asserted stability. Finally, we establish the
condition on θ(µ). Recall that
∂B
= βθpi (2fi − θ).
∂xi
Since the fertilities are strictly decreasing,
∂B
≤ 0 for all i ≥ 2 ⇐⇒ θ ≥ 2f2 .
∂xi
To establish that θ(r) is strictly increasing, consider the ratio of two successive equilibrium
grade fractions. From (22),

r + αi+1


, i < n − 1,

zi (r)
αi
=
r
zi+1 (r) 

,
i = n − 1.

αn−1
Each of these ratios is strictly increasing in r. For any i < j, we can write
j−1

Y zk (r)
zi (r)
=
.
zj (r) k=i zk+1 (r)

Since every factor is positive and strictly increasing, the ratio zi (r)/zj (r) is also strictly increasing.
To differentiate the weighted mean fertility θ(r) = U (r)/V (r), let
hi =
Then

n
X

hi = 1,

pi zi (r)
.
V (r)
θ(r) =

i=1

n
X

hi fi .

i=1

By the quotient rule,
θ′ (r) =
Using

!



′
X
X zj′
z′
U X ′ X
i fi pi zi
hi fi i −
pi zi =
− 2
hi fi  hj  .
V
V i
zi
zj
i
i
j

P

j hj = 1 in the first sum, we obtain

P

′

θ (r) =

X

hi hj fi

i,j

zi′ zj′
−
zi zj

!

.

The terms with i = j vanish. Grouping the remaining terms corresponding to (i, j) and (j, i) we
obtain
!
X
X
zi′ zj′
d
zi (r)
′
θ (r) =
hi hj (fi − fj )
−
=
hi hj (fi − fj ) log
.
zi zj
dr
zj (r)
i<j
i<j
Since hi > 0, fi > fj for i < j, and

d
zi (r)
log
> 0,
dr
zj (r)
we conclude that θ′ (r) > 0. Every strictly positive equilibrium corresponds to a root r > µ.
Therefore, if θ(µ) ≥ 2f2 , then
θ(r) > θ(µ) ≥ 2f2 .
This guarantees the required sign of the recruitment derivatives at every strictly positive equilibrium. The instability of equilibria corresponding to upward roots follows from Proposition 3.2.
47


5.2

The characteristic equation and the scalar slope

The cumulative-coordinate representation of J is convenient for the sufficient stability criteria
above. To obtain a characteristic equation reflecting the signs of individual recruitment derivatives,
we return to the original population coordinates. The homogeneity of recruitment allows us to
remove one zero eigenvalue from the fixed-mortality linearization and recover the composition
spectrum. The actual density-regulated population system instead has the additional radial
eigenvalue −bP ∗ .
The term renewal characteristic equation refers here to the scalar equation obtained by
expressing the perturbation of recruitment in terms of the successive grade perturbations and
then substituting back into the linearized recruitment expression. We derive it below.
Proposition 5.2 (Characteristic equation and scalar equilibrium slope). Consider a strictly
positive equilibrium corresponding to a root r > µ of H(r) = 0. With vi and ci defined by (30), let
F (λ) = 1 −

n
X

ci ηi (λ),

ηi (λ) =

i=1

i
Y

r + αj
,
λ + r + αj
j=1

(32)

where αn = 0. Then the following properties hold:
1.

n
X

ci = 1 and, consequently, F (0) = 0.

i=1

2. A nonzero complex number λ with ℜλ ≥ 0 is an eigenvalue of the Jacobian J of the reduced
system if and only if F (λ) = 0.
3. Zero is an eigenvalue of J if and only if λ = 0 is a multiple zero of F .
4. The derivative of the scalar equilibrium function is given by
n
X

′

H (r) = −r

ci τi ,

τi =

i=1

i
X

1
.
r
+
αj
j=1

(33)

Proof.
Step 1: Derivation of the scalar characteristic equation from the individual differential equations.
First consider the linearization with the common mortality rate held fixed at its equilibrium
value r. The additional density-dependent term in the full Jacobian will be handled by the
radial splitting in Step 2. The resulting equations are a triangular linear system forced by the
recruitment perturbation. To identify the characteristic equation, seek a common exponential
dependence on time, with components ui eλt . Let di = ∂B/∂xi at the equilibrium and denote the
P
recruitment perturbation by D = i di ui . The equations for the amplitudes are
(λ + r + α1 )u1 = D,
(λ + r + αi )ui = αi−1 ui−1 ,

2 ≤ i ≤ n.

For ℜλ ≥ 0, all denominators are nonzero. If D = 0, the first equation implies u1 = 0 and the
remaining equations successively give ui = 0, contrary to the assumption of a nonzero perturbation.
Hence D ̸= 0. By substitution,
ui = D Q

Q

j<i αj

j≤i (λ + r + αj )

48

= Dvi (r + λ).


Insert these values into D = i di ui and divide by D. The result is 1 = i di vi (r + λ). Conversely,
if that equation holds, choose D = 1; the displayed amplitudes give a nonzero solution of all
P
P
equations. Property 2.46 gives i di zi = B(z) = r. Since zi = rvi (r), we have i di vi (r) = 1.
The coefficients ci = di vi (r) are therefore normalized, and the scalar equation is exactly F (λ) = 0.
Step 2: Algebraic multiplicities and the radial eigenvalue. The multiplicities are determined
by the characteristic determinant. Let T be the lower-bidiagonal transfer matrix with diagonal
−αi , subdiagonal αi−1 , and αn = 0. Denote di = ∂B/∂xi at the equilibrium. The Jacobian of the
unregulated, homogeneous vector field T x + e1 B(x) equals W = T + e1 dT . By Proposition 2.47,
W z = rz and the eigenvalues of W − rI, after removal of one zero eigenvalue, are the composition
eigenvalues. For ℜλ ≥ 0, the matrix (r + λ)I − T is invertible, and Lemma 2.41 yields
P

P

det λI − (W − rI) = det((r + λ)I − T ) 1 − dT ((r + λ)I − T )−1 e1 .


The resolvent vector has components vi (r + λ) by successive substitution in its lower-bidiagonal
Q
system. Thus the scalar bracket is exactly F (λ), and det((r + λ)I − T ) = i (λ + r + αi ). The
eigenvalue r of W corresponds to a zero at λ = 0 of the determinant of λI − (W − rI). By
Proposition 2.47 and the block factorization in Proposition 3.2, the characteristic polynomial
det(λI − J) of the Jacobian of the reduced system is obtained by dividing this determinant by
λ. Note that if zero is a multiple root of the determinant, this division reduces its multiplicity
by one. The characteristic polynomial of the Jacobian of the full system is then obtained by
multiplying det(λI − J) by λ + bP ∗ . Thus the eigenvalues of the full system consist of −bP ∗ and
the eigenvalues of J, with their algebraic multiplicities preserved.
Step 3: Differentiate the equilibrium equation. Each vi (r) is a constant numerator divided by
a product of positive factors r + αj . Logarithmic differentiation gives
i
X
1
vi′ (r)
=−
= −τi .
vi (r)
r + αj
j=1

Equivalently, differentiating zi (r) = rvi (r) gives zi′ (r) = zi (r)(1/r − τi ). The term 1/r will
P
cancel the derivative of the last term −r in H(r) because i ci = 1. Also z(r) = r(rI − T )−1 e1 .
Differentiating H(r) = B(z(r)) − r gives
H ′ (r) =

X

di vi (r) + rvi′ (r) − 1 = r


i

using

P

v ′ (r)
ci i ,
vi (r)
i

X

i ci = 1. Taking logarithmic derivatives of the product formula proves (33).

Relation to the forced linear equations and the Laplace transform. The proof above
required only the exponential solution form, elementary linear algebra and differentiation. The
same product formula can be obtained directly in the time variable. Denote the perturbations of
the population components by ξi (t) and temporarily regard the recruitment perturbation u(t) as
a prescribed forcing. With ai = r + αi and αn = 0, the equations are
ξ1′ + a1 ξ1 = u(t),

ξi′ + ai ξi = αi−1 ξi−1 ,

2 ≤ i ≤ n.

The positive numbers vi (r) satisfy a1 v1 (r) = 1 and ai vi (r) = αi−1 vi−1 (r) for i ≥ 2. Hence the
normalized variables yi = ξi /vi (r) satisfy
y1′ + a1 y1 = a1 u(t),

yi′ + ai yi = ai yi−1 ,
49

2 ≤ i ≤ n.


This is precisely (8). By Property 2.19, its exponential particular solution for u(t) = u0 eλt has
components yi (t) = u0 ηi (λ)eλt . With zero initial values, the Laplace transforms (Definition 2.12)
b(s). Thus ηi is simultaneously the coefficient of the normalized
instead satisfy ybi (s) = ηi (s)u
exponential particular solution and the Laplace transform of the corresponding nonnegative
convolution kernel. The recruitment perturbation is not actually prescribed independently of the
population. The linearization imposes
u(t) =

X

di ξi (t) =

i

X

ci yi (t).

i

Consequently an exponential solution with u0 ̸= 0 must satisfy 1 = i ci ηi (λ). For general initial
values the homogeneous solution must also be included. The equation identifies exponential
modes because the forcing is itself a linear function of the unknown population perturbation. The
matrix formulation gives the same interpretation: by Proposition 2.26, dT ((r + λ)I − T )−1 e1
is the coefficient of the recruitment expression for exponential forcing of amplitude one, and
its Laplace-transform multiplier for zero initial state. Property 2.19 also gives ηi (0) = 1 and
−ηi′ (0) = τi , the first moment of the corresponding convolution kernel. These identities explain
the role of τi in (33).
P

5.3

Characteristic polynomials for two and three grades

We illustrate the results above for two and three fertility grades. For n = 2 the numerator of the
renewal equation is
(λ + a1 )(λ + a2 ) − c1 a1 (λ + a2 ) − c2 a1 a2 .
Because c1 + c2 = 1, its constant coefficient is zero. After division by λ the remaining polynomial
is λ + a2 + c2 a1 . Its constant coefficient equals


a1 a2

c1
1
1
+ c2
+
a1
a1 a2


.

Hence a negative slope makes the sole eigenvalue of the reduced system strictly negative. For
n = 3, multiplying by the three denominators and dividing by λ gives
(λ + a2 )(λ + a3 ) + (c2 + c3 )a1 (λ + a3 ) + c3 a1 a2 .
The tail sums c2 + c3 and c3 appear naturally. They will also appear in the general polynomial
below.

6

Universal downward-slope stability through fourteen grades

The proof uses the renewal characteristic equation and a strict ordering of ratios for finite
products of the complex factors (1 + ix)−1 , x > 0. It avoids dimension-by-dimension Hurwitz
determinant estimates. For completeness, the coefficient-positivity lemma below is retained
because it excludes nonnegative real eigenvalues at downward crossings in arbitrary dimension,
even when complex instability is possible. The argument proceeds in three stages. First, we derive
the characteristic polynomial associated with the ordered signs of the recruitment derivatives.
Second, we establish an inequality for successive products of complex factors. This inequality
excludes nonzero purely imaginary characteristic roots at downward crossings when n ≤ 14.
Finally, a continuous deformation of the characteristic polynomial, along which a zero root is also
excluded, proves stability throughout this range of dimensions.
50


6.1

Signed characteristic polynomials

At a positive equilibrium define hi = pi zi /V , so hi > 0,
ci = hi


n
X

2fi
−1 ,
θ


P

i hi = 1, θ =

ci = 1,

i hi fi , and

P

c1 > 0.

(34)

i=1

Because f1 > f2 > · · · > fn , the sequence (ci ) has at most one sign change, from positive to
negative. Moreover,
X
m :=
|ci | < 1.
(35)
ci <0

The strict bound follows from |ci | < hi whenever ci < 0; if no coefficient is negative then m = 0.
This bound is an additional restriction imposed by the demographic recruitment function and is
used in the reconstruction of demographic parameters in Proposition A.1. The universal stability
theorem below, however, does not require this bound; it uses positive rates, normalized coefficients
with the indicated sign ordering, and the strict positivity condition specified in Theorem 6.4.
P
For arbitrary positive a1 , . . . , ak and real coefficients c1 , . . . , ck satisfying ki=1 ci = 1 and
having at most one positive-to-negative sign change, denote
Cj =

k
X

ci

i=j

and define
Qk (λ) =

k
X
j=1



Cj 


Y

aℓ 

ℓ<j

Y

(λ + aℓ ).

(36)

ℓ>j

Below we provide a direct derivation of (36). Recall that η0 (λ) = 1 and
ηj (λ) = ηj−1 (λ)

aj
.
λ + aj

ηj−1 (λ) − ηj (λ) =

ληj−1 (λ)
.
λ + aj

Therefore,

Adding these identities for j = 1, . . . , i, all the intermediate terms cancel, giving
1 − ηi (λ) = (η0 − η1 ) + (η1 − η2 ) + · · · + (ηi−1 − ηi ) = λ

i
X
ηj−1 (λ)
j=1

Since

λ + aj

.

i ci = 1, we obtain

P

1−





k
k
i
k
k
X
X
X
1 − ηi (λ) X
ηj−1 (λ) X
ηj−1 (λ)
i ci ηi (λ)

=
ci
=
ci
=
ci 
.
λ
λ
λ + aj
λ + aj
i=1
i=1
j=1
j=1 i=j

P

The last equality follows by reversing the order of summation over the indices 1 ≤ j ≤ i ≤ k.
P
Using Cj = ki=j ci and
Q
ηj−1 (λ)
ℓ<j aℓ
= Qj
,
λ + aj
ℓ=1 (λ + aℓ )
51


multiplication by

ℓ=1 (λ + aℓ ) cancels the denominators and gives (36). Setting λ = 0, we obtain

Qk

k
Y

Qk (0) =

aℓ

! k
X Cj
j=1

ℓ=1

aj

.

Reversing the order of summation once more yields
k
X
Cj
j=1

aj

=

k X
k
X
ci

aj

j=1 i=j

k
X

=

ci

i=1

i
X
1
j=1

aj

=

k
X

ci τi ,

i=1

where τi = ij=1 1/aj .
The polynomial Qk is monic of degree k − 1, since C1 = 1 and only the first term in (36) has
degree k − 1. Here and below, an empty product is taken to be one. The polynomial satisfies the
recursion
P

Qk (λ) = (λ + ak )Qk−1 (λ) + ck

k−1
Y

aj ,

(37)

j=1

where the coefficient vector used in Qk−1 is (c1 , . . . , ck−2 , ck−1 + ck ). The sign-change restriction
is preserved under this aggregation. For the fertility model, we have
ai = r + αi ,

i < n,

an = r.

In this case, Qn is precisely the characteristic polynomial det(λI − J) of the Jacobian of the
reduced system. This follows from the determinant calculation in Proposition 5.2 and the block
factorization in Proposition 3.2.
Indeed, applying the preceding derivation to (32) gives
n
Y

(λ + ai )F (λ) = λQn (λ),

Qn (0) = −

i=1

n
H ′ (r) Y
ai .
r i=1

(38)

The second equality follows from the expression for Qn (0) derived above and the slope formula
(33).
Lemma 6.1 (Coefficient positivity on every downward branch). For arbitrary k ≥ 2 and signed
data as above, Qk (0) > 0 implies that every coefficient of Qk is strictly positive. Consequently,
at an equilibrium with H ′ (r) < 0, the characteristic polynomial of the Jacobian of the reduced
system has no nonnegative real zero. In particular, if an eigenvalue has strictly positive real part,
it must be nonreal.
Proof. By Definition 2.31, the elementary symmetric polynomial of order ℓ in y1 , . . . , ys is the
sum of all products of ℓ distinct variables. In particular,
E1 =

X

yi ,

E2 =

i

These are the coefficients in

X

yi yj ,

E0 = 1.

i<j
s
Y

(1 + λyi ).

i=1

Removing a nonnegative variable can only decrease every coefficient by Property 2.32. We apply
this to successive tails of the reciprocal rates. For j ≤ k let Eℓ (j) be the elementary symmetric
52


polynomial of order ℓ in the reciprocals of aj+1 , . . . , ak . We use E0 (j) = 1 and Eℓ (j) = 0 if fewer
than ℓ variables are present. Expansion of (36) gives
[λ ]Qk (λ) =
ℓ

k
Y

ai

! k
X Cj

i=1

j=1

aj

Eℓ (j)

(0 ≤ ℓ ≤ k − 1).

Property 2.29 gives the weighted-sum comparison
X

bj uj ≥ um

X

j

bj

j

for nonnegative nonincreasing uj and weights bj whose nonnegative terms precede their nonpositive
terms. We apply it with
Cj
,
uj = Eℓ (j).
bj =
aj
The tail coefficients Cj have at most one positive-to-negative sign change, with C1 = 1 > 0,
and each Eℓ (j) is nonnegative and nonincreasing with j. Moreover, Eℓ (1) > 0. The hypothesis
Qk (0) > 0 implies that
k
X
Cj
> 0.
a
j=1 j
If m is the last index with Cm /am > 0, then the positive terms occur at or before m and all
negative terms after it.
If Eℓ (m) > 0, monotonicity gives
X Cj
j

aj

Eℓ (j) ≥ Eℓ (m)

X Cj
j

aj

> 0.

If Eℓ (m) = 0, all terms from m onward vanish, while the first term is strictly positive. Therefore
every polynomial coefficient is strictly positive. By Property 2.57, a real polynomial with positive
coefficients has no nonnegative real zero, proving the final assertion.

6.2

A sharp ordering inequality for complex products

We first establish an auxiliary theorem concerning successive products of (1 + ixj )−1 with positive
real xj . These factors arise from the exponential particular solutions in Property 2.19, evaluated
at λ = iω and normalized by xj = ω/aj . The result itself is purely a complex algebraic inequality.
All variables in this subsection are local: p counts factors, Aj denotes a real part, and Uj is a
sum of the xj .
Theorem 6.2 (Sharp ordering inequality for complex products). For arbitrary positive numbers
x1 , . . . , xp , define
Wj =

j
Y

(1 + ixℓ )−1 = Aj − iEj ,

ℓ=1

Uj =

j
X

xℓ ,

dj = 1 − Aj > 0,

ℓ=1

If 1 ≤ p ≤ 13, then
ρ1 < ρ2 < · · · < ρp
(with no comparison necessary when p = 1). This assertion fails for p = 14.
53

ρj =

Uj − Ej
.
dj


One-factor and two-factor values. For a single factor, A1 = 1/(1 + x21 ) and E1 = x1 /(1 + x21 ).
Hence d1 = x21 /(1 + x21 ) and ρ1 = x1 . If x1 = x2 = 1, then W1 = (1 − i)/2, W2 = −i/2, and
ρ1 = 1, ρ2 = 3/2. The theorem says this increase continues for arbitrary positive choices of the
factors, provided there are at most thirteen. The proof reduces the ordering to positivity of a
quadratic, then separates the accumulated phase into ranges. The large-phase range is treated by
pair averaging and exact polynomial positivity certificates.
Proof.
Step 1: Reduce the difference of two ratios to a quadratic. Consider the product of the first j ≥ 1
factors
W =

j
Y

(1 + ixℓ )−1 = A − iE,

U=

j
X

d = 1 − A > 0.

xℓ ,

ℓ=1

ℓ=1

−1
The corresponding ratio is ρ = U −E
d . We now multiply W by the next factor (1 + ix) , where
x = xj+1 > 0. The resulting product is

W′ =

W
= A′ − iE ′ .
1 + ix

Multiplying the numerator and denominator by 1 − ix gives
W′ =

(A − iE)(1 − ix)
A − xE − i(E + xA)
=
.
2
1+x
1 + x2

Consequently,

A − xE
E + xA
,
E′ =
,
2
1+x
1 + x2
and the corresponding sum, denominator, and ratio are
A′ =

U ′ = U + x,

d′ = 1 − A′ ,

ρ′ =

U ′ − E′
.
d′

Here the primed quantities refer to the product of the first j + 1 factors, not to derivatives. Since
|W |
< |W | < 1,
|W ′ | = √
1 + x2
we have d > 0 and d′ > 0. Expressing the difference between the two successive ratios over a
common denominator gives
ρ′ − ρ =

U + x − E′ U − E
d(U + x − E ′ ) − d′ (U − E)
−
=
.
d′
d
dd′

From the formulas for A′ and E ′ , we obtain
(1 + x2 )d′ = 1 + x2 − A + xE = d + xE + x2 ,
and
(1 + x2 )(U + x − E ′ ) = (1 + x2 )(U + x) − E − xA = (U − E) + xd + x2 U + x3 .

54


Therefore,
(1 + x2 )dd′ (ρ′ − ρ)
= d[(U − E) + xd + x2 U + x3 ] − (d + xE + x2 )(U − E)
= x[d2 − E(U − E)] + x2 [dU − U + E] + dx3
= x[d2 + E 2 − U E + (E − AU )x + dx2 ].
Thus we have established the identity
(1 + x2 )dd′ (ρ′ − ρ) = xQ(x),

Q(x) = dx2 + (E − AU )x + L,

L = d2 + E 2 − U E. (*)

Since x > 0, d > 0 and d′ > 0, it follows that
ρ′ > ρ

Q(x) > 0.

⇐⇒

Here, in this subsection, Q(x) denotes an auxiliary quadratic polynomial, not the characteristic
polynomial Qn of the reduced system. Writing K = E − AU for its linear coefficient, we have
Q(x) = dx2 + Kx + L.
Since d > 0, Property 2.27 gives the following necessary and sufficient condition:
Q(x) > 0 for every x > 0

L ≥ 0 and (K ≥ 0 or K 2 < 4dL).

⇐⇒

(39)

Indeed, if K ≥ 0, the infimum of Q(x) on x > 0 is the boundary value L. Since dx2 > 0 for
x > 0, the condition L ≥ 0 is necessary
If K < 0, the minimum is attained at

 and sufficient.
2
K
K
x = − 2d
> 0, and its value is Q − 2d
= L− K
.
This
minimum must be strictly positive,
4d
2
which is equivalent to K < 4dL. To establish the ordering ρ1 < ρ2 < · · · < ρp for p ≤ 13, it
therefore suffices to prove that Q(x) > 0 for every product of j factors, with 1 ≤ j ≤ 12, and
every additional factor determined by x > 0. For j = 1, we have
A=

1
,
1 + x21

Direct substitution gives

E=

x1
,
1 + x21

U = x1 ,

d=

x21
.
1 + x21

K = E − AU = 0

and
L = d2 + E 2 − U E =

x41 + x21
x21
−
= 0.
(1 + x21 )2 1 + x21

Consequently, Q(x) = dx2 > 0 for every x > 0. Thus the first comparison, ρ1 < ρ2 , is established.
The remaining comparisons are considered in the following steps.
Step 2: The case 0 < Θ ≤ 3π/2. Consider again the product of the first j factors, where
1 ≤ j ≤ 12. By Property 2.21, if we let
θℓ = arctan xℓ ∈ (0, π/2),

Θ=

j
X
ℓ=1

then
W =

j
Y

cos θℓ e−iΘ .

ℓ=1

55

θℓ ,


Note that Θ is the sum of the individual angles and is not restricted to the principal argument of
W . Since j ≤ 12, we have
0 < Θ < 6π.
We first consider the case 0 < Θ ≤ π. In this case, E ≥ 0. We will show that both
K = E − AU ≥ 0,

L = d2 + E 2 − U E ≥ 0.

If A ≤ 0, the first inequality follows immediately from E ≥ 0 and U > 0. If A > 0, then Θ < π/2.
For two nonnegative angles a, b with a + b < π/2, the tangent addition formula gives
tan(a + b) =

tan a + tan b
≥ tan a + tan b.
1 − tan a tan b

Applying this inequality successively to the partial sums of the angles, we obtain
tan Θ ≥

j
X

tan θℓ =

ℓ=1

j
X

xℓ = U.

ℓ=1

Since E = A tan Θ, it follows that
E − AU = A(tan Θ − U ) ≥ 0.
To establish the second inequality, consider the reciprocal of W ,
j

P =

Y
1
=
(1 + ixℓ ) = X + iY.
W
ℓ=1

Since
X=
we can write

L = |W |2 B∗ ,

A
,
|W |2

Y =

E
,
|W |2

B∗ = (1 − X)2 + Y 2 − U Y.

It therefore suffices to prove that B∗ ≥ 0. For a product consisting of a single factor P = 1 + ix1 ,
we have
X = 1,
Y = U = x1 ,
and hence B∗ = 0. Suppose now that we multiply a product of the first several factors by the
next factor 1 + ix. The new product is
(X + iY )(1 + ix) = (X − xY ) + i(Y + xX).
Thus the new values of X, Y and U are
X ′ = X − xY,

Y ′ = Y + xX,

U ′ = U + x.

Substitution into the expression for B∗ gives
B∗′ − B∗ = (1 − X ′ )2 + (Y ′ )2 − U ′ Y ′ − (1 − X)2 + Y 2 − U Y = x(Y − U X) + x2 (X 2 + Y 2 − X).


Since the total angle satisfies Θ ≤ π, the sum of the angles in every successive product is also at
most π. Therefore Y ≥ 0. If X ≤ 0, then Y − U X ≥ 0. If X > 0, the accumulated phase of this
56


prefix lies in (0, π/2). The tangent-addition argument above shows that Y /X, the tangent of this
phase, is at least U . Thus Y − U X ≥ 0 in either case. Furthermore, |P | > 1, and hence
X 2 + Y 2 − X ≥ |P |2 − |P | > 0.
Consequently, B∗′ − B∗ > 0. Starting with a single factor, for which B∗ = 0, we conclude that
B∗ ≥ 0 for every product under consideration. Thus L ≥ 0. Since both K and L are nonnegative,
we obtain
Q(x) = dx2 + Kx + L ≥ dx2 > 0.
We next consider the case π < Θ ≤ 3π/2. In this range, A ≤ 0, E ≤ 0. Consequently,
d = 1 − A ≥ 1 and L = d2 + E 2 − U E ≥ d2 ≥ 1. Also, since |W | < 1,
K = E − AU ≥ E ≥ −1.
It follows that

Q(x) = dx2 + Kx + L ≥ x2 − x + 1 > 0.

This completes the proof of positivity for 0 < Θ ≤ 3π/2.
Step 3: The case Θ > 3π/2. Estimates obtained by averaging pairs of angles. For the
remaining range of angles, define
C = |W |,
Then

J = U C.

A = C cos Θ,

E = C sin Θ.

We will derive upper bounds for C and J that depend only on the total angle Θ, rather than on
the individual angles. Since the product contains at most twelve factors, we extend the list of
angles to twelve by setting
θj+1 = · · · = θ12 = 0
when j < 12. This does not change the total angle Θ, the product W , or the sum U , since
cos 0 = 1,

tan 0 = 0.

Thus we can work with exactly twelve angles, allowing some of them to be zero. Let
v=

Θ
,
12

z = tan2 v.

Since 3π/2 < Θ < 6π, we have π8 < v < π2 . We will prove that
0 < J ≤ J¯ := 12 sin v cos11 v.

0 < C ≤ C̄ := cos12 v,
In terms of the twelve angles, we have
C=

12
Y

cos θℓ

ℓ=1

and
J = UC =

12
X
ℓ=1

tan θℓ

! 12
Y

cos θk =

k=1

57

12
X
ℓ=1

sin θℓ

Y
k̸=ℓ

cos θk .


Consider any two angles a and b in this list. Replace both angles by their arithmetic mean a+b
2 .
The total angle remains unchanged, and the new angles still belong to [0, π/2).
Since
cos a cos b =

cos(a + b) + 1
a+b
cos(a + b) + cos(a − b)
≤
= cos2
,
2
2
2


this replacement cannot decrease C. We now examine its effect on J. The two terms in the sum
defining J that correspond to the angles a and b contain the expression
sin a cos b + sin b cos a = sin(a + b).
Replacing both angles by their arithmetic mean leaves this expression unchanged, since
2 sin


a+b
a+b
cos
2
2


= sin(a + b).

Every other term in the sum defining J contains cos a cos b as a factor, and all remaining factors
are nonnegative. Thus replacing two angles by their arithmetic mean cannot decrease either C
or J. We now repeatedly apply this operation to the largest and smallest angles in the list. At
each step, denote these two angles by a and b. The mean v of all twelve angles remains fixed.
Consider the sum of squared deviations from the mean,
S=

12
X

(θℓ − v)2 .

ℓ=1

After averaging the two angles a and b, the decrease in S is
S − S ′ = (a − v)2 + (b − v)2 − 2


a+b
−v
2

2

=

(a − b)2
.
2

Since S ≥ 0, the sum of these successive decreases is finite. Consequently, (a − b)2 tends to zero.
Every angle, as well as the fixed mean v, lies between the smallest and largest angles. Therefore,
as the difference between these two angles tends to zero, all twelve angles converge to v. Since
neither C nor J decreases during this process, continuity gives
C ≤ cos12 v = C̄
and

¯
J ≤ 12 sin v cos11 v = J.

These bounds apply to every product consisting of at most twelve factors. Since π/8 < v < π/2,
we also have
√
1
z > tan2 (π/8) = 3 − 2 2 >
6
and
√ !6  6
2
+
2
41
2
C̄ < cos12 (π/8) =
<
< .
4
48
5
√
Here we have used 2 < 17/12, and the last inequality follows by direct comparison of the
corresponding rational numbers.
58


We now use these bounds to eliminate the dependence on the individual angles in the expression
for Q(x). Recall that
Q(x) = (1 − A)x2 + (E − AU )x + (1 − A)2 + E 2 − U E.
Substituting
gives

A = C cos Θ,

E = C sin Θ,

J = UC

Q(x) = 1 + x2 + C 2 − C[(2 + x2 ) cos Θ − x sin Θ] − J[sin Θ + x cos Θ].

Since C 2 ≥ 0, we obtain the lower bound
Q(x) ≥ 1 + x2 − C[(2 + x2 ) cos Θ − x sin Θ] − J[sin Θ + x cos Θ].
For fixed Θ and x, the right-hand side is an affine function of the two variables C and J. Moreover,
¯
0 ≤ J ≤ J.

0 ≤ C ≤ C̄,

We therefore consider this affine function on the rectangle
¯
[0, C̄] × [0, J].
This rectangle may contain pairs (C, J) that do not correspond to any actual list of angles.
Nevertheless, positivity throughout the rectangle is sufficient to establish Q(x) > 0.
By Property 2.28, the minimum of the affine function is attained at one of the four vertices
(0, 0),

¯
(0, J),

(C̄, 0),

¯
(C̄, J).

It suffices, therefore, to establish positivity at these four points. At (0, 0), the expression is simply
1 + x2 > 0. At (C̄, 0), using | cos Θ| ≤ 1 and | sin Θ| ≤ 1, it is bounded below by
1 − 2C̄ + (1 − C̄)x2 − C̄x.
Since C̄ < 2/5 and x > 0, we have
1 − 2C̄ + (1 − C̄)x2 − C̄x >

1 3 2 2
+ x − x > 0.
5 5
5

The last quadratic is strictly positive because its leading coefficient is positive and its discriminant
¯ and (C̄, J).
¯
is negative. It remains to establish positivity at the vertices (0, J)
Step 4: Reduction to the positivity of two polynomials. At the remaining two vertices, the
affine expression obtained in Step 3 is quadratic in x. By Property 2.27, each quadratic is strictly
positive if its leading coefficient is positive and its discriminant is negative. We now express the
coefficients of these quadratics in terms of the variable z = tan2 v. Recall that
Θ = 12v,

C̄ = cos12 v,

J¯ = 12 sin v cos11 v.

The exponent 12 arises because the largest product for which we must establish the next ratio
comparison contains twelve factors. This is where the restriction on the number of factors enters
the proof. Define the following polynomials with integer coefficients:
R(z) = (1 + z)12 ,
59


6
X

X(z) =

12 k
z ,
2k
!

(−1)k

k=0

By the binomial theorem,
On the other hand, since

Y (z) =

5
X

12
zk .
2k + 1
!

(−1)k

k=0

√
√
(1 + i z)12 = X(z) + i z Y (z).

√

z = tan v, we have
√
cos v + i sin v
.
1+i z =
cos v

Raising both sides to the twelfth power gives
√
cos Θ + i sin Θ
(1 + i z)12 =
.
cos12 v
Equating the real and imaginary parts, we obtain
X(z) =
Furthermore,

cos Θ
,
cos12 v

√

z Y (z) =

sin Θ
.
cos12 v

R(z) = (1 + z)12 = cos−24 v.

Consequently,
C̄ cos Θ =
Since

√

X
,
R

C̄ sin Θ =

zY
.
R

√
J¯ = 12 tan v C̄ = 12 z C̄,

we also obtain

√
12 z X
¯
J cos Θ =
.
R

12zY
J¯ sin Θ =
,
R

¯ as
Using these identities, we can express the quadratic at the vertex (0, J)
√
12zY
12 z X
¯
1 + x2 − J(sin
Θ + x cos Θ) = 1 + x2 −
−
x.
R
R
Multiplying by R > 0 gives

√
Rx2 − 12 z Xx + R − 12zY.

¯ multiplication by R gives
Similarly, at (C̄, J),
√
(R − X)x2 + z(Y − 12X)x + R − 2X − 12zY.
Thus it suffices to establish the positivity of these two quadratics. Their leading coefficients are
R and R − X, respectively. Since
2
√
X 2 + zY 2 = (1 + i z)12 = (1 + z)12 = R,

we have
|X| ≤

√
R < R,

60


where the last inequality follows from R > 1. Therefore both leading coefficients are strictly
positive. The negatives of the discriminants of the two quadratics are, respectively,
D0 (z) = 4R(R − 12zY ) − 144zX 2
and

D1 (z) = 4(R − X)(R − 2X − 12zY ) − z(Y − 12X)2 .

It remains to prove that
D0 (z) > 0,

D1 (z) > 0

1
for z ≥ .
6

Polynomial positivity by substitution. A polynomial need not have all its coefficients
positive in order to be positive on a particular interval. For example, the polynomial z 2 − z + 1
has a negative coefficient. However, making the substitution z = 1 + u gives
(1 + u)2 − (1 + u) + 1 = u2 + u + 1.
Since all the coefficients of the resulting polynomial are positive, its positivity for u ≥ 0 establishes
the positivity of the original polynomial for z ≥ 1. We use a similar argument to establish the
positivity of D0 and D1 . We divide the interval [1/6, ∞) into two parts,


1 1
,
6 2


and

1
,∞ .
2


For the first interval, we use the substitution
z=

1 + 3u
,
6 + 6u

u ≥ 0.

Indeed, the right-hand side is increasing in u, takes the value 1/6 at u = 0, and satisfies
lim

1 + 3u

u→∞ 6 + 6u

1
= .
2

For the second interval, we use

1+u
,
u ≥ 0.
2
Thus these two substitutions cover the entire interval [1/6, ∞). Now write either D0 or D1 in the
form
z=

D(z) =

24
X

bj z j .

j=0

For the first substitution, multiplication by the positive denominator (6 + 6u)24 gives
(6 + 6u)24 D


1 + 3u
6 + 6u


=

24
X

bj (1 + 3u)j (6 + 6u)24−j .

j=0

For the second substitution, multiplication by 224 gives
1+u
2 D
2
24


=

24
X
j=0

61

bj (1 + u)j 224−j .


Since the multiplying factors are strictly positive, it suffices to prove that both resulting polynomials are positive for u ≥ 0. For each of the polynomials D0 and D1 , both transformed polynomials
have 25 strictly positive integer coefficients. The smallest coefficient in each of the four polynomial
expansions is given in the following table:
first substitution second substitution
D0 2249632604836637081860
4
D1 2330396107369604347396
4
These values can be verified directly using the binomial theorem. In the first transformed
polynomial, the coefficient of uk is
24
X

min(j,k)

bj 6

j=0

j ℓ 24 − j
3
.
ℓ
k−ℓ
!

X

24−j

ℓ=max(0,k−24+j)

!

In the second transformed polynomial, the coefficient of uk is
24
X

!

bj 2

24−j

j=k

j
.
k

Together with the definitions of R, X, Y, D0 and D1 , these finite formulas provide a direct
verification of all the coefficients using integer arithmetic alone. The accompanying integer
certificate permits direct verification of every entry in the table. An independent verification using
Sturm’s theorem is given in Appendix A.6, although it is not needed for the present proof. By
Property 2.57, the strict positivity of the coefficients implies that all four transformed polynomials
are positive for u ≥ 0. Since the two substitutions cover [1/6, ∞), we conclude that
D0 (z) > 0,

D1 (z) > 0

1
for every z ≥ .
6

¯ and (C̄, J)
¯ have positive leading
It follows that both quadratics associated with the vertices (0, J)
coefficients and negative discriminants. By Property 2.27, they are strictly positive for every real
x. We have now established positivity at all four vertices of the rectangle introduced in Step 3.
Consequently,
Q(x) > 0
for every x > 0.
By the increment identity established in Step 1, this proves that
1 ≤ j ≤ 12.

ρj+1 > ρj ,
Hence, for every p ≤ 13, we have

ρ1 < ρ2 < · · · < ρp .
Step 5: Sharpness of the ordering inequality. The preceding arguments establish that ρj+1 > ρj
for every product of j factors with 1 ≤ j ≤ 12, and every choice of the next positive number
xj+1 . To show that the restriction p ≤ 13 is necessary, we construct a product of fourteen factors
for which the last ratio comparison is reversed. Take x1 = · · · = x13 = 99/175, x14 = 4/7.
Exact rational evaluation gives ρ14 − ρ13 < 0 (approximately −0.0421787773). The sign can be
checked directly using the displayed rational update formulas for A′ , E ′ , U ′ ; the exact certificate
is documented in Appendix A.6.
62


Remark 6.3. The ordering theorem is independent of population biology: its hypotheses concern
positive real factor parameters and a bound on their number. In the spectral equation these
parameters are ω/ai . The first factor is removed before applying the inequality. For fourteen
population grades this leaves thirteen factors. The comparison of successive products of at most
thirteen factors requires the increment inequality for prefixes containing at most twelve factors.
This accounts for the exponent twelve in the pair-averaging argument.

6.3

A stability theorem for the normalized one-sign-change renewal polynomial

Theorem 6.4 (Universal stability through fourteen factors). Let 2 ≤ n ≤ 14 and ai > 0 be
P
arbitrary. Let ci be real coefficients with i ci = 1, and suppose there exists k ∈ {1, . . . , n} such
that ci ≥ 0 for i ≤ k and ci ≤ 0 for i > k. In particular all nonzero positive coefficients precede
all nonzero negative coefficients; zeros and the case of nonnegative feedback are permitted. Define
S=

n
X

cj τj ,

τj =

j=1

j
X

a−1
ℓ ,

ηj (λ) =

ℓ=1

j
Y

aℓ
.
a +λ
ℓ=1 ℓ

Equivalently to the polynomial in (36), define
Qn (λ; c) =





n
X
ℓ=1 (aℓ + λ) 
1−
cj ηj (λ) ,
λ
j=1

Qn

with removable singularities. If S > 0, then Qn is Hurwitz.
Proof.
Step 1: Exclude every nonzero purely imaginary root. We seek a contradiction from the assumption
of a root on the imaginary axis. The real and imaginary parts of the characteristic equation
will give two identities. Together they will express the slope sum as a difference of two ordered
weighted means. At a hypothetical nonzero purely imaginary root iω, take ω > 0 by conjugacy
and xj = ω/aj > 0. Factor out the first transfer factor in the renewal equation:
1 + ix1 =

n
X

cj Wj ,

W1 = 1,

Wj =

j=1

j
Y

(1 + ixℓ )−1

(j ≥ 2).

ℓ=2

The subscript j now denotes a population grade: the product Wj contains j − 1 factors. Set
P
U1 = d1 = E1 = 0 and for j ≥ 2 let Uj = jℓ=2 xℓ , dj = 1 − ℜWj > 0, Ej = −ℑWj . The real and
imaginary parts imply
X
X
cj dj = 0,
cj Ej = −x1 .
j

j

Indeed the real part of 1 + ix1 is one, and j cj = 1. Subtracting the real part of the right-hand
P
side from the latter equality gives j cj (1 − ℜWj ) = 0. The imaginary part is x1 , whereas
P
P
ℑWj = −Ej . Hence j cj Ej = −x1 . Because ωτj = x1 + Uj and j cj = 1, the slope sum
satisfies
n
P

ωS = x1 +

X
j

cj Uj =

X

cj dj ρj ,

j=2

63

ρj = (Uj − Ej )/dj .


Theorem 6.2, applied to the n − 1 ≤ 13 post-first-grade factors, gives ρ2 < · · · < ρn . If among
j ≥ 2 all nonzero cj have the same sign, or there are none, the real balance forces every such cj
to vanish, contradicting the imaginary balance −x1 ̸= 0. Otherwise denote
M=

cj dj = −

X

X

j≥2:cj >0

cj dj > 0.

j≥2:cj <0

The strict comparison in Property 2.29, applied to the decreasing numbers ρn − ρj , gives the
same sign conclusion. In detail, the numbers cj dj on the positive side have total weight M ,
and the absolute values on the negative side have the same total weight. Divide both groups
of weights by M to obtain two weighted averages of the ρj . Every ratio on the positive side is
strictly smaller than every ratio on the negative side. The difference of their weighted averages is
therefore negative. More explicitly, all positive indices precede all negative indices, so


ωS ≤ M

max ρj −

j≥2:cj >0

min ρj


j≥2:cj <0

< 0.

This contradicts S > 0.
Step 2: Exclude every root with positive real part. The absence of purely imaginary roots
is not enough by itself. To rule out roots already in the open right half-plane, we connect the
coefficients to an explicitly stable choice through a continuous one-parameter family. Define
c1 (s) = 1 − s + sc1 ,

cj (s) = scj (2 ≤ j ≤ n),

0 ≤ s ≤ 1.

This is a homotopy in the sense of Definition 2.60. Its coefficients sum to one. The first coefficient
remains nonnegative, and the others retain their prescribed signs for s > 0. Also
S(s) =

1−s
+ sS > 0
a1

for every s in the interval. All hypotheses used in Step 1 are therefore preserved. The polynomial
is monic of degree n − 1, its coefficients vary continuously, and its constant term is
Qn (0; c(s)) = (

Y

aℓ )S(s) > 0.

At s = 0 the polynomial is nℓ=2 (λ + aℓ ), which is Hurwitz. The positive constant coefficient
excludes zero for every s, and Step 1 excludes every nonzero purely imaginary root for every s.
By Corollary 2.61, which follows from Theorem 2.59, the polynomial at s = 1 is Hurwitz.
Q

6.4

Application to the demographic model

Corollary 6.5 (Pointwise stability and conditional alternation). Consider (18)–(20) under (19),
with arbitrary strictly positive participation weights and positive transition rates between successive
grades. For 2 ≤ n ≤ 14, every strictly positive equilibrium with H ′ (r) < 0 is a hyperbolic sink of
the full n-dimensional system. For every n ≥ 2, a strictly positive equilibrium with H ′ (r) > 0 is
unstable and has a positive real eigenvalue. If H ′ (r) = 0, the Jacobian of the reduced system has
a zero eigenvalue and the hyperbolic classification does not apply.
If all intervening positive equilibrium roots are simple, their upward and downward crossings
alternate. In dimensions 2 through 14, the corresponding surviving positive equilibria therefore
alternate between sinks and unstable equilibria.
64


Proof. Equation (34) shows that the coefficients ci satisfy the hypotheses of Theorem 6.4, since
multiplication by the positive weights hi preserves the sign of 2fi /θ − 1. Moreover, by (33),
S=−

H ′ (r)
,
r

and (38) identifies Qn (λ) with the characteristic polynomial of the Jacobian J of the reduced
system. Thus, if H ′ (r) < 0 and n is within the stated range, Theorem 6.4 implies that all
eigenvalues of J have strictly negative real parts. Recall from Proposition 3.2 that, in the
coordinates consisting of the cumulative proportions and the total population size, the Jacobian
of the full system is block triangular. Its eigenvalues are those of J together with the additional
eigenvalue −bP ∗ < 0. Therefore all eigenvalues of the full Jacobian have strictly negative real
parts, and Theorem 2.3 implies that the equilibrium is a hyperbolic sink. If H ′ (r) > 0, then
Qn (0) < 0 by (38). Since Qn is a monic polynomial of degree n − 1, we have
lim Qn (λ) = +∞.

λ→+∞

By Theorem 2.30, Qn has a strictly positive real root. Thus J, and consequently the Jacobian of
the full system, has a positive real eigenvalue. By Theorem 2.3, the equilibrium is unstable. Note
that this argument holds for any number of fertility grades. If H ′ (r) = 0, then Qn (0) = 0, and
hence zero is an eigenvalue of J. Finally, at a simple root of H(r) = 0, the function H changes
sign. Consequently, if all roots in a given interval are simple, their crossing directions alternate.
If nonsimple roots are present, however, two successive simple roots may have the same crossing
direction, as can occur when a root of odd multiplicity greater than one lies between them. This
establishes the stated alternation property.
Corollary 6.6 (Extension beyond the specified recruitment kernel). Let the transition and
common density-mortality terms be as in (18), but replace (20) by a C 1 positively degree-one
homogeneous recruitment map in the positive cone. At a strictly positive equilibrium suppose
that the gradient sequence ∂B/∂xi has at most one positive-to-negative sign change, with all
nonzero positive entries preceding all nonzero negative entries. Then every downward crossing is
a hyperbolic sink when 2 ≤ n ≤ 14, and every upward crossing is unstable in any dimension.
Proof. The equilibrium-composition construction (22) depends on transfers, common mortality
P
and homogeneity. Property 2.46 yields i (zi /r)∂i B = 1, and each zi /r is positive. Thus the
normalized derivative vector satisfies the required sign and normalization constraints. Proposition 5.2 and Theorem 6.4 give the stability classification for the reduced system, and the radial
eigenvalue is negative as before.
Remark 6.7 (Scope). The theorem concerns local equilibrium stability under a single ordered sign
reversal. The model is formulated for n ≥ 2. If one also allows the one-grade case with f1 = 1,
then B(x1 ) = βp1 x1 and x′1 = (βp1 − µ − bx1 )x1 . Its positive equilibrium, when it exists, has
derivative −bx∗1 < 0 and H ′ = −1. It cannot furnish a downward-slope instability, so extending
the domain to n = 1 does not change the minimum dimension. In the original model the next
section supplies the exact strictly admissible example showing that the upper bound of fourteen
grades is sharp.

65


7

A fully admissible fifteen-grade instability

Age-specific reproductive delays and oscillatory instability have long been investigated [20, 21, 23,
24]. Our contribution here is a fully specified and exactly certified example within the restricted
positive-participation, strictly decreasing-fertility chain. Theorem 6.4 and Corollary 6.5 exclude
unstable downward equilibria for 2 ≤ n ≤ 14. The next result, developed through a targeted
computer-assisted search and certified by exact rational arithmetic, shows that this exclusion is
sharp. The construction verifies parameter admissibility, a positive equilibrium with a negative
scalar slope, and the number of unstable eigenvalues by exact rational arithmetic.
Theorem 7.1 (A downward but unstable fifteen-grade equilibrium). There exist strictly decreasing
positive fertilities, strictly positive reproductive-participation weights, positive transition rates,
and positive µ, b, β in (18)–(20) with n = 15 such that a strictly positive equilibrium at r = 1 has
H ′ (1) < −

1
<0
100

but its fourteen-dimensional reduced system Jacobian has exactly two eigenvalues in the open right
half-plane. These eigenvalues are a nonreal conjugate pair. Consequently, if nmin denotes the
smallest number n ≥ 2 of fertility classes admitting an unstable strictly positive equilibrium with
a strictly negative scalar slope under (19), then
(40)

nmin = 15 .
Proof. All parameters in the construction are rational. Set
r = 1,

α1 = 13,

α2 = · · · = α14 = 14 ,

µ = 21 ,

b = 1.

(41)

13 −13
5 .
14

(42)

The equilibrium fractions (22) take the explicit form
1
,
14

z1 =

zi =

26 −(i−2)
5
35

(2 ≤ i ≤ 14),

z15 =

The fractions are strictly positive and sum to one by telescoping. Define
t=

91
,
200

η = 10−6 ,

ρ = 10−12 ,

ε = 10−9 ,

and choose participation weights
p1 = tη

z15
,
z1

p14 = (1 − t)η

z15
,
z14

p15 = 1,

pi = ρ

z15
(2 ≤ i ≤ 13).
zi

(43)

This prescription has a useful interpretation. The products pi zi , divided by z15 , equal tη at grade
1, ρ at grades 2 through 13, (1 − t)η at grade 14, and 1 at grade 15. The population fractions
themselves are very unequal. The formula lets us prescribe the relative contributions to the
weighted participation pool despite those differences. To verify that the participation weights are
admissible, observe from (42) that
z15
13
= 13 < 1,
z1
5
and, for 2 ≤ i ≤ 14,
z15
5i−14
1
=
≤ < 1.
zi
4
4
66


Since

0 < tη < 1,

0 < (1 − t)η < 1,

0 < ρ < 1,

the definitions in (43) imply that 0 < pi < 1 for 1 ≤ i ≤ 14, whereas p15 = 1. Therefore all
participation weights are rational and satisfy 0 < pi ≤ 1. Set
fi = 1 − (i − 1)ε (1 ≤ i ≤ 14),

f15 = ε,

which is a strictly decreasing positive fertility schedule. Using U =
β=

P

(44)

i fi pi zi and V =

i pi zi , set

P

V
.
U2

(45)

The recruitment rate at the vector of equilibrium proportions z is therefore exactly one. With
P ∗ = 1/2 and x∗ = z/2, all equilibrium equations are satisfied and P ∗ > 0.
To analyze stability, write
pi zi
ci =
V

θ = U/V,


2fi
−1 .
θ


These are exact rational numbers and sum to one. The cumulative response times in (33) are
τi =

1
4
+ (i − 1)
14 5

(i ≤ 14),

τ15 =

1
52
+
+ 1.
14
5

Substituting the rational definitions and comparing integer numerators gives
−

15
X
18
1
19
ci τi < −
< H ′ (1) = −
<−
.
1000
1000
100
i=1

(46)

For the characteristic polynomial introduce s = 4λ. At the chosen rates the transfer factors are
56
ηi (λ) =
s + 56


5
s+5

i−1

Clearing denominators from F (λ) = 1 −

(1 ≤ i ≤ 14),
P

η15 (λ) = η14 (λ)

4
.
s+4

i ci ηi (λ) gives

N (s) = (s + 56)(s + 5)13 (s + 4) − 56(s + 4)

14
X

ci 5i−1 (s + 5)14−i − 224c15 513 .

(47)

i=1

For each i ≤ 14, multiplying ci ηi by (s + 56)(s + 5)13 (s + 4) gives 56ci 5i−1 (s + 5)14−i (s + 4). For
the last grade, the additional factor 4/(s + 4) cancels the last denominator and gives 224c15 513 .
Thus (47) is an exact polynomial identity. The scale change s = 4λ makes the rates in the rational
P
factors integers while preserving the signs of the real parts. Because i ci = 1, N (0) = 0 exactly.
The scaled composition characteristic polynomial
b
Q(s)
:= N (s)/s

is monic of degree fourteen. Its zeros have the same right-half-plane classification as the composition eigenvalues λ = s/4. For a reproducible exact certificate, expand
b
Q(s)
= a0 s14 + a1 s13 + · · · + a14

67

(a0 = 1),


where every ai is a rational number. Rational arithmetic establishes that ai > 0 for all i. Construct
the standard Routh array from these coefficients by setting, with zero padding,
R0,j = a2j ,
R1,j = a2j+1 ,
Rk−1,0 Rk−2,j+1 − Rk−2,0 Rk−1,j+1
Rk,j =
,
Rk−1,0

k ≥ 2.

Theorem 2.51 gives the number of roots in the open right half-plane, counted with multiplicity,
from the first-column sign changes in the regular case. For a degree-fourteen polynomial there
are fifteen rows. Because the coefficients here are rational, the sign of each pivot is determined
exactly, even when some of the pivots may be small in magnitude.
The exact first-column pivots are all nonzero, with signs
14

sgn Rk,0 k=0 = +, +, . . . , +, −, +, + .


|

{z

12 entries

(48)

}

Appendix A.7 gives a complete, executable standard-library rational-arithmetic certificate of
the witness, including every coefficient and Routh pivot. The matching supplement verify_
exact_certificates.py also forms the complete 15-by-15 Jacobian from the original differential
equations. As a separate exact check it establishes
det(λI − Dh(x∗ )) = (λ + 12 )

b
Q(4λ)
.
414

The version-matched file exact_15_certificate.json records all fifteen scaled polynomial coefficients and all fifteen first-column Routh pivots as exact rational strings, together with the exact
slope and physical parameters. The appendix script uses only Python’s fractions.Fraction
for the rational checks: it reconstructs (42)–(47), checks (46), coefficient positivity, absence of
zero pivots, and precisely the signs (48). The separate full-Jacobian check uses SymPy. Hence
b with positive real part. Lemma 6.1, applied at this
Theorem 2.51 gives exactly two zeros of Q
downward equilibrium, also guarantees positivity of the characteristic coefficients, independently of
the direct coefficient check. Property 2.57 then excludes positive real zeros; the two unstable zeros
are therefore a complex conjugate pair. Finally, the radial eigenvalue equals −bP ∗ = −1/2 < 0.
By Theorem 2.3, this proves instability despite the negative scalar slope. Combining the example
with Corollary 6.5 gives (40).
Remark 7.2 (Strict meaning of the counterexample). The construction is an existence theorem,
not a calibrated population model. Participation varies over many orders of magnitude (mini pi ≈
1.024 × 10−21 ), and the recruitment coefficient is approximately β ≈ 1.312 × 1021 . These ill-scaled
values make ordinary floating-point eigenvalue calculations delicate; the Routh classification and
full-Jacobian factorization are exact, not numerical. The theorem establishes instability through
a nonreal eigenvalue pair. This gives a locally growing oscillatory mode in the linearized system
but does not by itself establish a periodic solution of the nonlinear model. Since H ′ (1) < 0, the
equilibrium root persists locally under small parameter changes by Theorem 2.9; Corollary 2.62
and continuity of the slope preserve the strict inequalities.

8

Biological interpretation of the mathematical results

The theorems above characterize what is mathematically possible in a particular nonlinear, singlepopulation model; they do not assert that any one species realizes every admissible parameter
68


regime. Their biological meaning is best understood by distinguishing reproductive composition,
reproductive success, and total population size. The following interpretations require only the
assumptions stated in Section 3; the subsequent examples separately illustrate particular parameter
choices.

8.1

Reproductive stages and the meaning of the nonlinear feedback

The irreversible transfers xi → xi+1 represent progression through successive reproductive conditions. As discussed in the introduction, completed gonotrophic cycles, accumulated physiological
injury, or coarse-grained stages of reproductive senescence can motivate such progression. The
rates αi are constant hazards of leaving represented grades, not literal fixed intervals between
reproductive cycles. New recruits enter the first modeled reproductive grade, possibly after unmodeled juvenile survival and development. These simplifications would need to be assessed separately
for a particular species. Importantly, intrinsic competence fi and reproductive participation pi
play different roles. With
M (x) =

X
i

P

pi xi ,

fi pi xi
,
i pi xi

q(x) = Pi

B(x) = βM (x)q(x)2 ,

the total recruiting population depends both on the quantity of participants and on the compositiondependent mean competence q. For example, holding other class abundances fixed, one obtains
∂B
= βpi q(2fi − q).
∂xi

(49)

Consequently, a low-fertility grade with fi < q/2 can have a negative marginal effect on aggregate
recruitment, even though its own contribution to reproduction remains strictly positive. This is a
model-specific reproductive-composition or dilution effect.

8.2

Multiple positive equilibria and dependence on reproductive composition

The sharp bounds in Theorem 4.1 show that n successive fertility grades can support as many
as 2n − 1 distinct positive population equilibria, among them as many as n hyperbolic sinks,
under one fixed parameter set. In biological terms, the important possibility is that the same
external demographic conditions may be compatible with different locally attracting abundances
and grade compositions. Local attraction means that sufficiently small perturbations return to
the corresponding positive equilibrium; the theorem does not describe entire basins of attraction,
guarantee a particular switching mechanism, or establish that naturally observed populations
attain this maximum.
The result holds for any prescribed strictly positive participation vector, but it can require
very widely separated transition and fertility scales. Thus, it establishes a sharp model-level
possibility, not the routine occurrence of many distinct and ecologically observable population
plateaus. Section 10 gives a certified three-grade example attaining both upper bounds and
displays its strongly separated population equilibria on a logarithmic scale.

8.3

A model-specific threshold for uniqueness

Proposition 4.3 gives a particularly interpretable constraint: if the least competent grade retains
at least half the competence of the first grade, namely fn ≥ 1/2, then the model has at most
69


one strictly positive equilibrium. Equivalently, multiple strictly positive equilibria require the
presence of a grade with relative competence below one half. This is a necessary, not sufficient,
condition for multistability.

8.4

The stability role of a chain of reproductive stages

The roots of H(r) satisfying r > µ determine the strictly positive equilibria, but the sign of its
derivative does not generally determine their stability. Corollary 6.5 shows that for two through
fourteen grades, an equilibrium with H ′ (r) < 0 is a hyperbolic sink, whereas one with H ′ (r) > 0 is
unstable. When all positive roots are simple, stable and unstable equilibria alternate. Theorem 7.1
shows that this stability criterion can fail at fifteen grades, where a positive equilibrium with
H ′ (r) < 0 may have a pair of complex conjugate eigenvalues with positive real parts. Thus, the
stability guarantee holds for every dimension up to fourteen but cannot be extended to fifteen
grades. The proof relates the slope of the equilibrium function to the characteristic equation of
P
the linearized system. At λ = 0, the quantities −ηi′ (0) = j≤i a−1
j represent the mean response
times associated with successive grades. At λ = iω, the same rational factors determine the
response of the linearized equations to sinusoidal variations. The ordering inequality established
in Section 6 prevents imaginary eigenvalues when S > 0 and the number of grades does not
exceed fourteen. Beyond this dimension, the inequality can fail, allowing instability even when
H ′ (r) < 0.
This does not mean that longer chains are necessarily unstable. The sufficient stability
conditions in Section 5 remain valid in any dimension. Furthermore, these results concern local
stability only. They do not establish the existence of periodic solutions or global convergence to
an equilibrium. When several stable equilibria coexist, the long-term population size may depend
on the initial conditions.

8.5

An empirical question suggested by the sharp threshold

The exact value fifteen identifies a model-specific mathematical threshold rather than a universal
biological threshold. An empirical question is whether biologically realistic reproductive chains
can exhibit the instability mechanism established by the counterexample. Reproductive grades
must be defined by independently measurable physiological states or event histories, not created
by arbitrarily subdividing an age axis. Comparisons should therefore consider both the number
of states and their transition-time distribution.
A natural next step is to search for longitudinal or experimentally perturbed populations
for which grade-specific recruitment competence, participation, transition and mortality rates
can be estimated, as well as recovery of total abundance and reproductive composition after
small perturbations. The event-defined reproductive cycles discussed in the introduction motivate
this approach, but the cited evidence does not establish fifteen such effective states, a negative
equilibrium slope with a growing oscillatory mode, or the particular recruitment law. To test the
proposed mechanism, one should compare nested or competing stage models, estimate uncertainty
in H ′ (r) and the dominant complex eigenvalues, and assess whether the data support the onesign-change marginal-feedback structure and common mortality assumptions. Delayed density
regulation, environmental forcing, migration, sex structure, reversible stage transitions and
predator–prey interactions are competing explanations for observed fluctuations. An oscillatory
time series alone does not identify the mechanism in Theorem 7.1. Conversely, a stable population
with fifteen or more grades does not contradict that existence theorem.
70


The explicit fifteen-grade witness has extremely unequal participation weights and a large
recruitment coefficient. Determining whether more biologically realistic parameters admit the
same effect, and whether any observed populations require that many effective reproductive
stages, remains a separate research objective. The present paper supplies a mathematical stability
boundary as a reference point.

8.6

Population size after fertility management

For equal participation weights pi = 1, the equilibrium abundance in (57) depends on the
reproductive composition even when the density coefficient b is unchanged. This provides a
rationale for nonlethal pest management: a persistent intervention may change grade progression
and lead to a smaller positive population equilibrium without forcing extinction. The example in
Section 9 illustrates this possibility and explains why it need not hold when participation weights
differ.

9

Illustrative application: reproductive impairment and nonlethal pest management

9.1

Biological motivation and scope of the example

Fertility management aims in some settings to reduce pest abundance without seeking complete
eradication. In the Norway rat (Rattus norvegicus), experiments with reproductive-control baits
provide a concrete motivation for cumulative impairment of reproductive capacity. Dyer et al. [9]
examined 4-vinylcyclohexene diepoxide (VCD), which accelerates depletion of nonregenerating
ovarian follicles, in combination with triptolide, and documented reductions in multiple follicular
stages. Witmer and Raymond-Whish [10] compared treated and untreated Norway rats in
controlled indoor arenas across repeated breeding rounds and found reduced pup production
under contraceptive treatment. These studies support the biological plausibility of reproductive
impairment.
We therefore use Norway rats as a mechanistic motivation for our main result. One may
interpret x1 , x2 , x3 as classes with high, intermediate, and reduced (but still positive) reproductive
competence. Sustained exposure to a fertility-reducing intervention is represented by faster
irreversible progression through these classes. This is a coarse-grained description: follicle
depletion is continuous, baits can have reversible effects or affect both sexes, and real populations
exhibit immigration, heterogeneous exposure, juvenile development, and stage-specific mortality.
None of these complexities are taken into account here.

9.2

A three-grade intervention leading to a lower positive equilibrium

Take n = 3, p1 = p2 = p3 = 1, and choose the illustrative dimensionless parameters
(f1 , f2 , f3 ) = (1, 0.7, 0.4),

β = 2,

µ = 0.2,

b = 0.01,

α1 = α2 = a.

(50)

Here a is the rate of progression toward less fertile grades. We compare a baseline a0 = 0.05 with
a sustained intervention a1 = 1 initiated at time t = 0. All reproductive grades remain fertile,
and none of the other parameters is changed. Neither the time unit nor the population-index unit
is assigned a biological scale. At a positive equilibrium, set r = µ + bP ∗ and use Proposition 3.2.

71


The normalized class proportions are
z(r; a) =

r
,
r+a

ar
,
(r + a)2

a2
(r + a)2

!T

(51)

,

and the positive equilibrium condition reduces to the single scalar equation
r = 2 (z1 (r; a) + 0.7z2 (r; a) + 0.4z3 (r; a))2 ,

r > 0.2,

P∗ =

r − 0.2
.
0.01

(52)

Numerically solving (52) gives the two equilibria shown in Table 1. We emphasize that the two
rows refer to different parameter sets, not coexisting positive equilibria under one and the same
intervention.
Table 1: Equilibrium compositions and total abundance in the illustrative three-grade intervention.
All quantities are dimensionless; no rat census or laboratory fertility parameter was used to fit
these values.
Scenario
Baseline
Sustained intervention

a

z1∗

z2∗

z3∗

q∗

P∗

0.05
1.00

0.97524
0.57128

0.02414
0.24492

0.00061
0.18380

0.99239
0.81624

176.9673
113.2499

Exact stability classification. For the fractions in (51), the mean fertility is
q(r; a) = 1 −

3a
3a2
−
,
10(r + a) 10(r + a)2

H(r) = 2q(r; a)2 − r.

By differentiation,
q ′ (r; a) =

3a
3a2
+
,
10(r + a)2 5(r + a)3

H ′ (r) = 4q(r; a)q ′ (r; a) − 1 ≤ 4q ′ (r; a) − 1,

since 0 < q(r; a) ≤ 1 and q ′ > 0 for r > 0. The derivative q ′ decreases with r, so its value at
the left endpoint bounds it throughout a bracket. Exact rational substitution gives the signs
and strict upper bounds in the following table (all terminating decimals in this table are exact
rationals):
a
r−
r+
sgn H(r− ) sgn H(r+ ) 4q ′ (r− ) <
1/20 1.969 1.970
+
−
0.016
1
1.332 1.333
+
−
0.410
Theorem 2.30 supplies a root in each bracket, and H ′ < 0 throughout both brackets. In each
case the fertility floor f3 = 0.4 does not satisfy the sufficient uniqueness condition; the argument
certifies the roots in the indicated brackets, not global uniqueness. By Corollary 6.5, each
root gives a hyperbolic sink since n = 3 and r− > µ. The same classification follows from
Theorem 5.1(a) with g1 = g2 = 1.2q > 0.

72


Numerical eigenvalues and intervention trajectory. For comparison with the exact
classification, let s1 = x1 /P , s2 = (x1 + x2 )/P . Then
q(s) = 0.4 + 0.3s1 + 0.3s2 ,

R(s) = 2q(s)2 ,

so the composition equations are
s′1 = R(s)(1 − s1 ) − as1 ,

s′2 = R(s)(1 − s2 ) − a(s2 − s1 ).

(53)

Denote c(s) = 1.2q(s). At an equilibrium with R(s∗ ) = r, their Jacobian is
!

J=

c(s∗ )(1 − s∗1 ) − r − a
c(s∗ )(1 − s∗1 )
.
∗
∗
∗
c(s )(1 − s2 ) + a
c(s )(1 − s∗2 ) − r − a

(54)

For a = 0.05, its trace and determinant are approximately −4.00913 and 4.01659; for a =
1, they are approximately −4.06503 and 3.62120. These numerical values illustrate the twodimensional trace–determinant criterion (Property 2.4) and agree with the exact classification
above. The corresponding composition eigenvalues are approximately (−1.96331, −2.04583) and
(−1.31843, −2.74660), respectively. The remaining radial eigenvalues are −1.76967 and −1.13250.
Starting at the baseline positive equilibrium and replacing a = 0.05 by a = 1 at t = 0,
numerical integration of the original system (18) gives the trajectory in Figure 1. The total
abundance approaches the post-intervention equilibrium, a reduction of approximately


100 1 −

113.2499
% ≃ 36.0%.
176.9673


(55)

Total population index P (t)

The numerical trajectory is consistent with the verified local stability of the post-intervention
equilibrium; it does not assert global convergence for arbitrary initial compositions.
180
160
140
120
0

2

4

6
Time (arbitrary units)

8

10

12

Baseline equilibrium (no intervention)
After increased progression into reduced-fertility classes
Post-intervention equilibrium

Figure 1: Hypothetical fertility-management intervention. A population initially at the a = 0.05
equilibrium is subjected to sustained faster progression into reduced-fertility states (a = 1) at
t = 0. The horizontal dashed line is the untreated equilibrium, the solid curve is the computed
total population after intervention, and the dotted line is the new positive equilibrium.

73


9.3

Effective equilibrium population size and the meaning of carrying capacity

For pi = 1, write q(x) =

i fi xi /P . Summing the original equations gives the exact identity

P

P ′ = P βq(x)2 − µ − bP .


(56)


If q were fixed at one, the associated single-class logistic benchmark would have positive carrying
capacity
β−µ
K0 =
= 180.
b
For a positive equilibrium of the fertility chain, however,
P∗ =

βq(x∗ )2 − µ
.
b

(57)

Thus an intervention that changes the steady reproductive composition can lower the stable
population abundance without changing the density coefficient b or making fertility zero. Here
P ∗ falls from about 176.97 to 113.25 because the equilibrium mean competence falls from
approximately 0.99239 to 0.81624. Equation (56) is not a closed logistic equation: q(x(t)) changes
dynamically, and the quantity in (57) is a composition-dependent equilibrium abundance, not a
fixed environmental carrying capacity.
The population decrease is not universal for unequal participation weights: faster progression
into a lower-fertility class can increase recruitment when that class participates much more strongly.
For example, the admissible two-grade choices f = (1, 0.8)T , p = (0.1, 1)T , β = 2, µ = 0.05,
b = 0.01 lead to an increasing positive equilibrium as α1 rises from 0.001 to 100 (approximately
15.49 to 121.64). This numerical contrast illustrates why the intervention conclusion is parameterspecific and is not a monotonicity theorem.
This example illustrates one management use of stage structure: it permits population
reduction, rather than extinction, to be represented as a shift between stable positive equilibria
under two distinct intervention regimes.

10

An exact three-grade illustration of maximal multistability

The sharp upper bounds of Theorem 4.1 can both be attained under a single fixed parameter
set. The following exact rational three-grade construction has five distinct positive equilibria and
three hyperbolic sinks, the largest possible numbers for n = 3:
(α1 , α2 ) = (1/20, 10−8 ),

p = (7/10, 2/5, 9/10)T ,
f = (1, 1/400, 10−16 )T ,

β = b = 1,

µ = 10−100 .

(58)

The equilibrium equation H(r) = 0 has exactly the five simple positive solutions described in
Table 2. In this particular case the roots alternate between downward and upward crossings, and
Corollary 6.5 identifies all downward equilibria as hyperbolic sinks. The other two are unstable.
To display the roots on a common vertical scale, we plot the normalized equilibrium residual
e
H(r)
=

βU (r)2 /V (r) − r
.
βU (r)2 /V (r) + r

e
For r > 0 the denominator is strictly positive, so H(r)
has the same zeros and sign as H(r), and
its values lie in (−1, 1).

74


Normalized equilibrium residual

Table 2: Distinct equilibria for the exact rational three-grade model. The total population is
P ∗ = (r − 10−100 ) because b = 1; shown values are rounded. Stability is determined by the sign
of the scalar crossing together with Corollary 6.5.
Equilibrium

r (and approximately P ∗ )

Local classification

E1
E2
E3
E4
E5

9.0 × 10
9.1163 × 10−11
2.6572 × 10−6
0.00214265
0.619283

hyperbolic sink
unstable
hyperbolic sink
unstable
hyperbolic sink

−33

1
0.5
0
−0.5
−1
−30

−25

−20

−15

−10

−5

0

log10 r (logarithmic equilibrium-rate scale)


 

βU (r)2 /V (r) − r / βU (r)2 /V (r) + r


Figure 2: Five positive equilibrium roots under exactly the same three-grade demographic
parameters. The bounded signed residual has the same zeros and sign as H(r) and is plotted
against log10 r. Green markers denote hyperbolic sinks (E1 , E3 , E5 ) and orange markers unstable
equilibria (E2 , E4 ). The many-order-of-magnitude separation is part of the constructive example,
not a biological calibration. Certified rational root brackets and the independent Sturm count are
in Appendix A.2.
This coexistence of three locally stable positive population states is a theoretical feature
of the nonlinear composition feedback. The small transfer and fertility parameters make the
example an exact mathematical attainability demonstration, distinct from the moderate-scale
pest intervention in Section 9.

11

Conclusions

For the specified irreversible fertility chain with arbitrary positive reproductive participation, the
sharp number of hyperbolic positive sinks is n, and the sharp bound on positive equilibria is 2n − 1.
Multiple positive equilibria are excluded when fn ≥ 1/2. Several independent criteria ensure local
stability in every dimension. The complex-product ordering theorem proves that every strictly
positive downward crossing is a hyperbolic sink when 2 ≤ n ≤ 14. Every positive equilibrium
corresponding to an upward crossing is unstable, irrespective of n. The strictly admissible rational
75


example at fifteen grades has a negative equilibrium slope but an unstable nonreal conjugate
pair. Consequently the exact minimum dimension for failure of downward-slope stability is fifteen.
This identifies a sharp limit to the universal sufficiency of a scalar local-stability criterion.
The fertility-management application exhibits a numerically verified shift between positive
stable equilibria under distinct intervention regimes; the exact three-grade construction displays
five coexisting positive equilibria, of which three are sinks, under the same parameters. These
examples illustrate complementary effects of reproductive composition. The empirical question of
whether long, biologically defensible reproductive chains exhibit the downward-slope instability
mechanism remains open. The model-specific threshold suggests a focused investigation of
data on stages of fertility, parameter constraints, and competing mechanisms, rather than an
assumption that long chains are generically unstable. These questions will be the subject of
further investigation.

A

An auditable record of AI-assisted counterexample discovery

LLM-guided mathematical program search and automated evaluation have antecedents such as
FunSearch [27] and AlphaEvolve [28]. We describe the main steps in the discovery of the sharp
dimension threshold and provide exact verification programs. A public companion repository is
available at
https://github.com/danielmaxin/fertility-chain-mathematical-supplement.
The repository contains a selected research chronology, historical checks of the counterexamples,
exact verification programs, and code for the numerical illustrations. It is not a complete record
of all exploratory searches or discussions.
The work was conducted as an interactive, human-directed AI-assisted investigation. A
language model proposed reductions, numerical objectives and proof attempts, and the author
directed subsequent investigations. Numerical routines explored parameters; symbolic identities
and exact arithmetic were used to verify mathematical claims. Neither an AI-generated conjecture
nor a failed numerical search was treated as proof.

A.1

Chronological research log

Stage

Main result

005

A downward crossing with a nonreal unstable eigenvalue pair was established for
61 grades by an exact perturbation argument.
Downward-crossing stability was proved for three and four grades. A 32-grade
rational counterexample was certified by the Routh criterion.
Numerical searches with unequal transition rates led to the exact fifteen-grade
counterexample in Theorem 7.1.
Searches below fifteen grades did not yield a certified counterexample. Separate
proofs established downward-crossing stability for five and six grades.
Structural reductions to imaginary-axis crossings and signed polynomials led to a
seven-grade stability theorem.
Pair averaging of phase angles yielded a sharp threshold for a restricted feedback
family.
The ordering inequality in Theorem 6.2 removed the restriction on feedback support
and led to universal stability through fourteen grades.

006
007
008–011
012–020
023
024

76


The fifteen-grade example was found before the general proof excluding instability at downward
roots in smaller dimensions. The unsuccessful searches suggested the conjecture, but only the
subsequent analytical argument establishes the lower bound. The public file RESEARCH_HISTORY.
md describes the principal discoveries, and the selected historical tests in discovery/ reproduce
exact checks associated with the 61-, 32- and 15-grade examples. The final proofs do not depend
on the outcomes of the exploratory searches.

A.2

An exact three-grade illustration of sharpness

Here we show an explicit rational instance of Theorem 4.1 that also illustrates the small-scale
hierarchy discussed in its proof. Take n = 3 with
p=


7 2 9
10 , 5 , 10

T


,

1
, 10−16 ,
(f1 , f2 , f3 ) = 1, 400

(α1 , α2 ) =


β = 1,

b = 1,

−8
1
20 , 10


,
µ = 10−100 .

Construct zi (r) by (22) and the exact rational polynomial Ψ = Φ2 − rDΩ of Theorem 4.1. It
has degree five. The following five disjoint, rational intervals have opposite signs of Ψ at their
respective endpoints; every assertion can be checked using integer arithmetic:
interval for r
sgn Ψ(left) sgn Ψ(right)
(10−33 , 10−32 )
+
−
−11
−10
(10 , 10 )
−
+
(2 · 10−6 , 3 · 10−6 )
+
−
−3
−3
(2 · 10 , 3 · 10 )
−
+
(3/5, 7/10)
+
−
Thus Theorem 2.30 yields at least five distinct positive roots; degree five forces exactly five, all
simple. The supplement independently verifies this with an exact Sturm count (Theorem 2.55).
In increasing order, their approximations are
9.0 × 10−33 ,

9.1163 × 10−11 ,

2.6572 × 10−6 ,

0.00214265,

0.619283.

Each exceeds µ, so it gives a strictly positive equilibrium. The signs at simple roots alternate,
and the sign of H at zero is positive; Corollary 6.5 therefore gives three hyperbolic sinks. Both
the exact Sturm count and the construction of all parameters are reproduced by verify_exact_
certificates.py, with the results recorded in exact_3_certificate.json.

A.3

Why the numerical search could be reduced

The coefficients ci in (34) are useful because they carry the entire local birth-derivative information
relevant to the spectral equation. The following reconstruction principle explains why searching
these coefficients, subject to exact constraints, does not introduce an unrelated artificial model.
Proposition A.1 (Signed-feedback reconstruction). Fix r > 0 and positive transition rates,
hence positive candidate equilibrium fractions zi (r). Allow β to vary and choose 0 < µ < r and
b > 0. The closure of the normalized birth-gradient coefficient vectors attainable at equilibria with
this prescribed r, from strictly decreasing positive fertilities and positive participation weights, is
Kn =


n 
[
k=1

c ∈ Rn : ci ≥ 0 (i ≤ k), cj ≤ 0 (j > k),



X
i

77

ci = 1, −




X

cj ≤ 1 .

j>k




Any member of Kn with negative mass m < 1 is realized by a limiting step-fertility, nonnegativeparticipation model and can be approximated by strictly admissible models. Rational coefficients
and rates admit rational approximations.
Proof. Every strictly admissible coefficient satisfies (34)–(35), establishing necessity. The finite
union of closed polyhedra Kn is closed, so the closure of admissible vectors lies in it. Conversely,
let c ∈ Kn and m < 1. Choose a sign cutoff k. The positive coefficients sum to 1 + m. Define
shares and limiting fertilities by
bi =
h


1 − mc ,
i

1+m

−ci ,

b i ≥ 0,
b
b
Then h
i hi = 1, and θ =
for every i. Choose
P

1,
0,

(

i ≤ k,

fbi =

i > k,

i ≤ k,
i > k.

i hi fi = 1 − m > 0. Direct substitution gives hi (2fi /θ − 1) = ci

P b b

pbi = κ

bi
h
,
zi

b

0 < κ ≤ min

zi

bi
bh >0 h

b b

.

i

b i . Perturb the step fertility
Then 0 ≤ pbi ≤ 1 and the normalized participation shares are exactly h
to a strictly decreasing positive schedule with first entry one, and perturb each zero participation
weight to a small positive number. Since the expressions for ci are continuous wherever U, V > 0,
the resulting strictly admissible vectors converge to the target. For the limiting choice with m < 1
and for each strictly admissible approximation, define

U=

n
X

fi pi zi ,

V =

i=1

n
X

β=

pi zi ,

i=1

rV
,
U2

where the limiting choice uses the hatted parameters. Then βU 2 /V = r, and P ∗ = (r − µ)/b > 0
gives an equilibrium with fractions zi . By (34), the normalized recruitment coefficients are those
constructed above. All perturbations and the equilibrium normalization may be rational when r,
the rates and the target coefficients are rational. If m = 1, scale the positive coefficients (sum two)
to sum 2 − ϵ and the negative coefficients (sum minus one) to sum −(1 − ϵ), giving a sequence of
targets with negative mass below one. This establishes the full closure.
For a chosen sign cutoff k, prescribed positive rates, and complex trial value λ0 with Re λ0 > 0,
one can therefore search for ci = xi ≥ 0 (i ≤ k) and cj = −yj ≤ 0 (j > k) by linear feasibility:
X
i≤k

xi −

X

yj = 1,

j>k

X
j>k

X

xi ηi (λ0 ) −

i≤k

yj < 1,

X

X

yj ηj (λ0 ) = 1,

j>k

xi τi −

i≤k

X

yj τj > 0.

(59)

j>k

The complex equality represents two real linear equations. The first is Euler normalization; the
second is the spectral equation; the inequalities impose negative mass below one and a negative
scalar equilibrium slope. A feasible point satisfying both strict inequalities can be reconstructed
into a limiting participation profile and then perturbed to strictly admissible parameters. By
Theorem 2.59, a strict right-half-plane root persists under sufficiently small perturbations, and
the strict negative slope also persists. Linear programming provides candidate generation; exact
reconstruction and exact spectral verification provide the proof.
78


A.4

How the counterexamples were compressed

The initial 61-class certificate concentrated reproductive activity in grades 40 and 60, with almost
full fertility at the earlier active grade and almost none at the later one. Equal transfer rates
made the associated transfer functions powers of a common low-pass factor, allowing an analytic
comparison example and Rouché’s theorem [32]. A 32-class construction compressed that delay
using activity in grades 21 and 31; its ideal comparison system had only two nonzero normalized
feedback coefficients, c21 = 1999/1000 and c31 = −999/1000. Its strict-positive perturbation was
certified by an exact rational Routh array.
In Experiment 007, unequal transition rates and a three-support search permitted further
compression to fifteen classes. The essential features were a fast first transition, slower subsequent
ones, very small positive activity in early grades, substantial terminal activity and nearly vanishing
terminal fertility. The exact values (41)–(45) were selected after numerical exploration, then
verified independently by rational arithmetic. The existence of a certified example at fifteen classes
is a theorem; the failure to find one at smaller dimensions was not an exclusion proof. The later
ordered-filter argument supplies that missing exclusion.

A.5

Reproducibility and limits of the AI-assisted workflow

The public companion repository provides instructions in README.md and a correspondence
between the mathematical claims and verification programs in AUDIT_GUIDE.md. The fixed
repository revision used for this manuscript is
e0d780c74f2b457f19fe47ead4dc5c1e0647dc37.
The complete verification suite can be run after installing the dependencies listed in requirements.
txt, using python run_all.py. Python’s optimization flag -O must not be used, since assertions
are part of the verification.
The programs verify_witness.py and verify_ordered_filter.py use only the Python
standard library and are reproduced in the following subsections. The extended program verify_
exact_certificates.py verifies the two degree-24 Sturm counts, the exact three-grade five-root
construction, the full fifteen-grade Jacobian factorization, the scalar slope, and agreement with
the scaled numerator (47). The machine-readable files in the repository directory certificates/
are regenerated by this program: exact_15_certificate.json, exact_3_certificate.json,
and ordered_filter_certificate.json, which contain exact rational coefficients, pivots, root
brackets and counts. The verification suite compares the regenerated files with the archived
copies. The programs reproduce_pest_example.py and reproduce_three_grade.py generate
numerical data for the illustrations in Sections 9 and 10. These data are not used as mathematical
certificates. The exact checks can be reproduced without an AI service; the analytical steps in
the proofs must still be examined independently.
Two separately prompted adversarial AI reviews (OpenAI and Claude) examined the December
3 version of the mathematical manuscript. Their reports identified no fatal error or major
mathematical gap in the sharp-threshold argument and reported reproduction of the critical
exact certificates. Their recommendations informed subsequent revisions, particularly the explicit
certificates, phase bounds and boundary cases. The original review reports are not included in
the public supplement; this historical summary is not itself a reproducibility certificate. The
exact computations can instead be checked using the published programs and archived rational
data. These reviews concern the earlier version, not the present manuscript in its entirety, and do
not constitute human peer review.
79


A.6

Exact integer and rational checks of the ordered-filter certificate

For ease of independent verification, the following self-contained Python code uses integer
arithmetic for the polynomial checks and rational arithmetic for the sharpness example. Polynomial
coefficient lists are in ascending degree order. The functions add, mul, and scale implement
addition, multiplication, and scalar multiplication. The two transformations cover the intervals
[1/6, 1/2) and [1/2, ∞) as shown in the proof. The displayed minima are independent of the order
in which the coefficients are computed.
from math import comb
def add(a, b):
c = [0] * max(len(a), len(b))
for j, v in enumerate(a): c[j] += v
for j, v in enumerate(b): c[j] += v
return c
def mul(a, b):
c = [0] * (len(a) + len(b) - 1)
for j, v in enumerate(a):
for k, w in enumerate(b): c[j+k] += v*w
return c
def scale(a, k): return [k*v for v in a]
def sub(a, b): return add(a, scale(b, -1))
def shift(a): return [0] + a
R = [comb(12, j) for j in range(13)]
X = [(-1)**j*comb(12, 2*j) for j in range(7)]
Y = [(-1)**j*comb(12, 2*j+1) for j in range(6)]
T = sub(R, scale(shift(Y), 12))
D0 = sub(scale(mul(R, T), 4),
scale(shift(mul(X, X)), 144))
V = sub(Y, scale(X, 12))
D1 = sub(scale(mul(sub(R, X), sub(T, scale(X, 2))), 4),
shift(mul(V, V)))
def certificate(b):
N = 24
assert len(b) == N+1
low = [
sum(b[j]*6**(N-j)*
sum(comb(j,l)*3**l*comb(N-j,k-l)
for l in range(max(0,k-N+j),min(j,k)+1))
for j in range(N+1))
for k in range(N+1)]
high = [
sum(b[j]*2**(N-j)*comb(j,k)
80


for j in range(k,N+1))
for k in range(N+1)]
assert all(v > 0 for v in low+high)
return min(low), min(high)
assert certificate(D0) == (2249632604836637081860, 4)
assert certificate(D1) == (2330396107369604347396, 4)
# Exact sharpness: all quantities remain rational.
from fractions import Fraction as F
def ratio(xs):
A, E, U = F(1), F(0), F(0)
for x in xs:
A, E = (A-x*E)/(1+x*x), (E+x*A)/(1+x*x)
U += x
return (U-E)/(1-A)
prefix = [F(99,175)]*13
delta = ratio(prefix+[F(4,7)])-ratio(prefix)
assert delta < 0
print("Exact ordering difference:", delta)
Because every transformed coefficient is strictly positive, each transformed polynomial is positive
for every u ≥ 0, including zero. The denominators used in the transformations are positive. This
finite certificate proves the two negative-discriminant inequalities on the entire required domain;
it does not constitute a numerical grid or a sampled parameter exclusion. The final rational
recurrence explicitly checks the fourteen-factor failure ρ14 − ρ13 < 0; its exact numerator and
denominator are printed, rather than relying on the decimal approximation.
Independent Sturm verification. For the polynomials D0 , D1 in Theorem 6.2, use Definition 2.54 and Theorem 2.55. Define the Sturm sequence of D by D, D′ and successive negatives
of polynomial remainders, stopping at the last nonzero remainder. Omitting zero evaluations, let
VD (t) count its sign variations at t; at +∞ the signs are those of the leading coefficients. Exact
rational arithmetic gives
D0
D1

VD (1/6) VD (+∞)
624 D(1/6)
9
9
2249632604836637081860
9
9
2330396107369604347396

Theorem 2.55 therefore independently excludes every root on [1/6, ∞), and the positive endpoint
values fix the sign. The principal proof in Theorem 6.2 needs only the integer coefficient formulas.

A.7

Exact rational certificate of the physical fifteen-grade witness

This standalone Python script reconstructs the strictly admissible parameter values from Theorem 7.1, verifies the original equilibrium equations at x∗ = z/2 and certifies the exact slope.
b
It uses (36)–(37) with factors 4ai to build the scaled monic polynomial Q(s)
= 414 Q15 (s/4),
81


which equals N (s)/s in (47). It then computes the full exact Routh first column. All polynomial
coefficients and pivots are printed in descending-degree/row order as exact rational strings. No
external numerical or symbolic package is required. Save the code as verify_witness.py and
run python verify_witness.py. Its output is the standalone witness certificate; the extended
program generates exact_15_certificate.json, including the additional independent checks.
from fractions import Fraction as F
from math import prod
import json
def mul_linear(q, a):
# Ascending coefficients: multiply by s+a.
out = [F(0)]*(len(q)+1)
for j, v in enumerate(q):
out[j] += a*v
out[j+1] += v
return out
def certificate():
a = [F(14)] + [F(5,4)]*13 + [F(1)]
alpha = [v-1 for v in a]
z = [1/a[0]]
for j in range(1,15):
z.append(alpha[j-1]*z[-1]/a[j])
assert sum(z)==1 and min(z)>0
assert min(alpha[:-1])>0 and alpha[-1]==0
t, eta = F(91,200), F(1,10**6)
rho, eps = F(1,10**12), F(1,10**9)
p = [t*eta*z[-1]/z[0]]
p += [rho*z[-1]/z[j] for j in range(1,13)]
p += [(1-t)*eta*z[-1]/z[13], F(1)]
f = [1-j*eps for j in range(14)] + [eps]
assert all(0<v<=1 for v in p) and f[0]==1
assert all(f[j]>f[j+1]>0 for j in range(14))
U = sum(g*w*v for g,w,v in zip(f,p,z))
V = sum(w*v for w,v in zip(p,z))
beta = V/U**2
assert beta>0 and beta*U**2/V==1
A = [v/2 for v in z]
assert sum(A)==F(1,2) and min(A)>0
assert beta*U**2/(2*V)-a[0]*A[0]==0
assert all(alpha[j-1]*A[j-1]==a[j]*A[j]
for j in range(1,15))
c = [w*v/V*(2*g*V/U-1)
for g,w,v in zip(f,p,z)]
S = sum(c[j]*sum(1/v for v in a[:j+1])
for j in range(15))
82


assert sum(c)==1 and F(18,1000)<S<F(19,1000)
# Scale s=4*lambda. Use the exact tail-sum recursion.
rates = [4*v for v in a]
q = [F(1)]
pref = rates[0]
for j in range(1,15):
q = mul_linear(q, rates[j])
q[0] += pref*sum(c[j:])
pref *= rates[j]
assert len(q)==15 and q[-1]==1 and min(q)>0
assert q[0]==prod(rates)*S/4
co = q[::-1] # descending coefficients
rows = [co[::2], co[1::2]+[F(0)]]
for k in range(2,15):
u,v = rows[-2:]
assert v[0]!=0
rows.append([(v[0]*u[j+1]-u[0]*v[j+1])/v[0]
for j in range(7)]+[F(0)])
piv = [row[0] for row in rows]
assert all(v!=0 for v in piv)
signs = ’’.join(’+’ if v>0 else ’-’ for v in piv)
assert signs==’++++++++++++-++’
assert sum(u!=v for u,v in zip(signs,signs[1:]))==2
out = dict(Hprime=str(-S), beta=str(beta),
mu=’1/2’, b=’1’, r=’1’, Pstar=’1/2’,
routh_signs=signs, RHP_count=2)
for key, vals in [(’alpha’,alpha), (’f’,f), (’p’,p),
(’z’,z), (’Astar’,A), (’c’,c),
(’Qhat_descending’,co), (’routh_pivots’,piv)]:
out[key] = [str(v) for v in vals]
return out
if __name__ == ’__main__’:
print(json.dumps(certificate(), indent=2))
The Routh sign pattern alone gives the right-half-plane count in the regular, nonzero-pivot case.
The additionally supplied full-Jacobian and direct numerator checks in the supplement verify that
the polynomial used here is the one obtained from the original physical model. This appendix
provides the full finite rational computation within the paper itself.

A.8

Targeted literature comparison and scope of the priority claim

The closest model comparisons undertaken for this draft were the birth-matrix–mating-rule theory
of Pollak [12], the explicit three-age-group reduced-fertility model of Maxin, Milner and Sega [11],
Montgomery’s stage-structured matching construction [15], and the continuous-time mating-andtransition framework of Shyu and Caswell [18]. The accessible statements confirm that multiple
equilibria, age-dependent reproductive interaction and nonlinear reproductive feedback predate
83


this paper. None of the inspected statements provides the same sharp fixed-participation-vector
attainment theorem for the present irreversible chain.
For the stability claim, the closest algebraic comparisons are the secant criteria for cyclic
inhibitory feedback and upper Hessenberg matrices [24, 25, 26]; the closest age-demographic ones
are [20, 22, 19]. The available primary text of Cushing makes clear that delayed reproductive
feedback can both stabilize and destabilize, while Thron Part II imposes a structured terminal
inhibitory coupling. The publisher’s abstract of Thron Part II gives a secant-type necessary
condition for instability for an upper-Hessenberg Jacobian with a terminal inhibitory link,
assuming that the eigenvalues of −J0 are real and nonnegative. Here J0 is obtained by setting the
terminal inhibitory coupling to zero. This differs structurally from our distributed signed-gradient
renewal polynomial. Targeted searches of publicly indexed mathematical literature, including
terms associated with MathSciNet/zbMATH, did not locate an identical fixed-participation sharp
attainment theorem in the earlier searches.

References
[1] H. Caswell, C. de Vries, N. Hartemink, G. Roth, and S. F. van Daalen, “Age × stage-classified
demographic analysis: a comprehensive approach,” Ecological Monographs 88 (2018), 560–584.
doi:10.1002/ecm.1306.
[2] S. D. Harlow, M. Gass, J. E. Hall, R. Lobo, P. Maki, R. W. Rebar, S. Sherman, P. M. Sluss, and
T. J. de Villiers (for the STRAW+10 Collaborative Group), “Executive summary of the Stages
of Reproductive Aging Workshop + 10: addressing the unfinished agenda of staging reproductive aging,” Fertility and Sterility 97 (2012), 843–851. doi:10.1016/j.fertnstert.2012.01.128.
[3] T. K. Joy, A. J. Arik, V. Corby-Harris, A. A. Johnson, and M. A. Riehle, “The impact of larval
and adult dietary restriction on lifespan, reproduction and growth in the mosquito Aedes
aegypti,” Experimental Gerontology 45 (2010), 685–690. doi:10.1016/j.exger.2010.04.009.
[4] O. G. David, K. M. Sanchez, A. V. Arce, A. L. Costa-da-Silva, A. J. Bellantuono, and
M. DeGennaro, “Fertility decline in female mosquitoes is regulated by the orco olfactory
co-receptor,” iScience 26 (2023), 106883. doi:10.1016/j.isci.2023.106883.
[5] O. G. David, A. V. Arce, A. L. Costa-da-Silva, A. J. Bellantuono, and M. DeGennaro,
“Fertility decline in Aedes aegypti (Diptera: Culicidae) mosquitoes is associated with reduced
maternal transcript deposition and does not depend on female age,” Journal of Medical
Entomology 61 (2024), 1064–1070. doi:10.1093/jme/tjae058.
[6] G. A. Ngwa, T. T. Wankah, M. Y. Fomboh-Nforba, C. N. Ngonghala, and M. I. TebohEwungkem, “On a reproductive stage-structured model for the population dynamics of the
malaria vector,” Bulletin of Mathematical Biology 76 (2014), 2476–2516. doi:10.1007/s11538014-0021-0.
[7] L. Weström, “Effect of acute pelvic inflammatory disease on fertility,” American Journal of
Obstetrics and Gynecology 121 (1975), 707–713. doi:10.1016/0002-9378(75)90477-9.
[8] L. Weström, R. Joesoef, G. Reynolds, A. Hagdu, and S. E. Thompson, “Pelvic inflammatory
disease and fertility: a cohort study of 1,844 women with laparoscopically verified disease
and 657 control women with normal laparoscopic results,” Sexually Transmitted Diseases 19
(1992), 185–192. PMID:1411832.
84


[9] C. A. Dyer, S. Raymond-Whish, S. Schmuki, T. Fisher, B. Pyzyna, A. Bennett, and
L. P. Mayer, “Accelerated follicle depletion in vitro and in vivo in Sprague-Dawley rats using
the combination of 4-vinylcyclohexene diepoxide and triptolide,” Journal of Zoo and Wildlife
Medicine 44 (2013), S9–S17. doi:10.1638/1042-7260-44.4S.S9.
[10] G. W. Witmer and S. Raymond-Whish, “Reduced fecundity in free-ranging Norway rats
after baiting with a liquid fertility control bait,” Human–Wildlife Interactions 15 (2021),
Article 17. doi:10.26077/10a0-13c9.
[11] D. Maxin, F. A. Milner, and L. Sega, “Reduced fertility and asymptotics of the logistic
model,” Mathematical Population Studies 23 (2016), no. 1, 37–49. https://doi.org/10.
1080/08898480.2016.1117270.
[12] R. A. Pollak, “Two-sex demographic models,” Journal of Political Economy 98 (1990), no. 2,
399–420. https://doi.org/10.1086/261683.
[13] H. Caswell and D. E. Weeks, “Two-sex models: chaos, extinction, and other dynamic
consequences of sex,” The American Naturalist 128 (1986), no. 5, 707–735. https://doi.
org/10.1086/284598.
[14] K. Yang and F. A. Milner, “The logistic, two-sex, age-structured population model,”
Journal of Biological Dynamics 3 (2009), nos. 2–3, 252–270. https://doi.org/10.1080/
17513750802283261.
[15] J. D. Montgomery, “Multiple equilibria in an age-structured two-sex population model,” working paper, June 7, 2013. https://users.ssc.wisc.edu/~jdmontgomery/matchingeqbm.
pdf.
[16] A. Sundelöf and P. Åberg, “Birth functions in stage structured two-sex models,” Ecological
Modelling 193 (2006), nos. 3–4, 787–795. https://doi.org/10.1016/j.ecolmodel.2005.
08.040.
[17] E. Shyu and H. Caswell, “Frequency-dependent two-sex models: a new approach to sex
ratio evolution with multiple maternal conditions,” Ecology and Evolution 6 (2016), no. 19,
6855–6879. https://doi.org/10.1002/ece3.2202.
[18] E. Shyu and H. Caswell, “Mating, births, and transitions: a flexible two-sex matrix model
for evolutionary demography,” Population Ecology 60 (2018), 21–36. https://doi.org/10.
1007/s10144-018-0615-8.
[19] V. Skakauskas, “On the stability of separable solutions of a sexual age-structured population
dynamics model,” Mathematical Biosciences 191 (2004), no. 1, 41–67. https://doi.org/
10.1016/j.mbs.2004.05.005.
[20] J. M. Cushing, “Model stability and instability in age structured populations,” Journal of
Theoretical Biology 86 (1980), no. 4, 709–730. https://doi.org/10.1016/0022-5193(80)
90307-0.
[21] J. M. Cushing, “Oscillations in age-structured population models with an Allee effect,”
Journal of Computational and Applied Mathematics 52 (1994), nos. 1–3, 71–80. https:
//doi.org/10.1016/0377-0427(94)90349-2.
85


[22] E. Weinstock and C. Rorres, “Local stability of an age-structured population with densitydependent fertility and mortality,” SIAM Journal on Applied Mathematics 47 (1987), no. 3,
589–604. https://doi.org/10.1137/0147040.
[23] C. D. Thron, “The secant condition for instability in biochemical feedback control—I. The
role of cooperativity and saturability,” Bulletin of Mathematical Biology 53 (1991), no. 3,
383–401. https://doi.org/10.1016/S0092-8240(05)80394-5.
[24] C. D. Thron, “The secant condition for instability in biochemical feedback control—II.
Models with upper Hessenberg Jacobian matrices,” Bulletin of Mathematical Biology 53
(1991), no. 3, 403–424. https://doi.org/10.1016/S0092-8240(05)80395-7.
[25] E. D. Sontag, “Passivity gains and the ‘secant condition’ for stability,” Systems & Control
Letters 55 (2006), no. 3, 177–183. https://doi.org/10.1016/j.sysconle.2005.06.010.
[26] M. Arcak and E. D. Sontag, “Diagonal stability of a class of cyclic systems and its connection
with the secant criterion,” Automatica 42 (2006), no. 9, 1531–1537. https://doi.org/10.
1016/j.automatica.2006.04.009.
[27] B. Romera-Paredes et al., “Mathematical discoveries from program search with large language
models,” Nature 625 (2024), 468–475. https://doi.org/10.1038/s41586-023-06924-6.
[28] A. Novikov et al., “AlphaEvolve: a coding agent for scientific and algorithmic discovery,”
arXiv preprint arXiv:2506.13131 (2025). https://arxiv.org/abs/2506.13131.
[29] L. Farina and S. Rinaldi, Positive Linear Systems: Theory and Applications, John Wiley &
Sons, New York, 2000. https://doi.org/10.1002/9781118033029.
[30] A. Berman and R. J. Plemmons, Nonnegative Matrices in the Mathematical Sciences, SIAM
Classics in Applied Mathematics, vol. 9, Philadelphia, 1994 (reprint of the 1979 edition).
https://doi.org/10.1137/1.9781611971262.
[31] R. A. Horn and C. R. Johnson, Matrix Analysis, 2nd ed., Cambridge University Press,
Cambridge, 2012. https://doi.org/10.1017/CBO9781139020411.
[32] L. V. Ahlfors, Complex Analysis, 3rd ed., McGraw–Hill, New York, 1979, sections on the
argument principle and Rouché’s theorem.
[33] F. R. Gantmacher, The Theory of Matrices, Vol. II, Chelsea Publishing, New York, 1959,
chapters on the Routh–Hurwitz theorem and Liénard–Chipart criterion.
[34] H. K. Khalil, Nonlinear Systems, 3rd ed., Prentice Hall, Upper Saddle River, NJ, 2002.
Sections 2.1, 3.1–3.4 and 4.1–4.3. Author’s contents: https://www.hassankhalil.net/
NonlinearSystems/contents.html.
[35] W. Rudin, Principles of Mathematical Analysis, 3rd ed., McGraw–Hill, New York, 1976.
Theorem 9.28.
[36] W. F. Trench, Elementary Differential Equations with Boundary Value Problems, open
textbook, Sections 2.1, 8.3 (Solution of Initial Value Problems), and 8.6 (Convolution).
Mathematics LibreTexts, Chapter 8: https://math.libretexts.org/Bookshelves/
Differential_Equations/Elementary_Differential_Equations_with_Boundary_
Value_Problems_(Trench)/08:_Laplace_Transforms.
86


[37] K. J. Åström and R. M. Murray, Feedback Systems: An Introduction for Scientists and
Engineers, 2nd ed., Princeton University Press, Princeton, 2021. Chapters 9–10. https:
//fbsbook.org.
[38] S. Basu, R. Pollack and M.-F. Roy, Algorithms in Real Algebraic Geometry, 2nd ed., Algorithms and Computation in Mathematics, vol. 10, Springer, Berlin, 2006. Chapter 2.
https://doi.org/10.1007/3-540-33099-2.

87
