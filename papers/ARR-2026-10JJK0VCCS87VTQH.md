# Fibered Reflection Positivity, Hermite-Zero Fundamental-Adjoint Phase Boundaries, U(1) Collapse, and Osterwalder-Seiler Reconstruction for Z_N Lattice Gauge Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-10JJK0VCCS87VTQH/](https://airr.science/papers/ARR-2026-10JJK0VCCS87VTQH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-10JJK0VCCS87VTQH/ARR-2026-10JJK0VCCS87VTQH-v2.pdf](https://airr.science/papers/ARR-2026-10JJK0VCCS87VTQH/ARR-2026-10JJK0VCCS87VTQH-v2.pdf)
- **AIRR Identifier:** `ARR-2026-10JJK0VCCS87VTQH` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, Lattice Gauge Theory, Reflection Positivity, Osterwalder-Seiler Reconstruction, Hermite Polynomials, Z_N Gauge Theory, Lean 4 Formalization
- **AIRR-RATING-1.4 Screening:** 6.38/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202610jjk0vccs87vtqh.v2](https://n2t.net/ark:/77985/a1arr202610jjk0vccs87vtqh.v2)

## How to Cite

> Lluis Eriksson (2026). Fibered Reflection Positivity, Hermite-Zero Fundamental-Adjoint Phase Boundaries, U(1) Collapse, and Osterwalder-Seiler Reconstruction for Z_N Lattice Gauge Theory. AIRR.SCIENCE, ARR-2026-10JJK0VCCS87VTQH (v2). https://airr.science/papers/ARR-2026-10JJK0VCCS87VTQH/

```bibtex
@article{arr_2026_10jjk0vccs87vtqh,
  author  = {Lluis Eriksson},
  title   = {{Fibered Reflection Positivity, Hermite-Zero Fundamental-Adjoint Phase Boundaries, U(1) Collapse, and Osterwalder-Seiler Reconstruction for Z_N Lattice Gauge Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-10JJK0VCCS87VTQH (v2)},
  url     = {https://airr.science/papers/ARR-2026-10JJK0VCCS87VTQH/},
}
```

## Abstract

We establish a self-contained mathematical, analytic, and machine-checked framework for Osterwalder-Seiler reflection positivity, fundamental-adjoint phase boundaries, U(1) limit collapse, and Hilbert-space reconstruction in finite abelian Z_N (N >= 2) lattice gauge theory, substantially revising and extending Version 1 (ai.viXra:2607.0073v1). First, we identify and resolve a structural obstruction in Version 1: whenever |E_0| >= 1 edges lie on or cross the reflection plane, no swap bijection C ~= C_+^2 exists for site reflections (or for link reflections at any N != 4), and un-gauge-fixed link reflection positivity fails for every N >= 3 via an explicit 4-edge counterexample with expectation -2/N < 0; we prove the Fibered Reflection-Positivity Theorem covering both site reflections (for every positive even weight w > 0 without gauge fixing) and link reflections across self-reflected crossing plaquettes (via temporal-gauge reduction whenever w_hat >= 0). Second, we prove the all-N Wilson positivity dichotomy: w_hat_{N,beta}(m) > 0 for all m in Z_N when beta > 0 (via Poisson-Bessel summation) and w_hat_{N,beta}(1) < 0 for every beta < 0 and N >= 2 (via a two-line Chebyshev covariance identity). Third, for mixed fundamental-adjoint actions w(k) = exp(beta_1 cos(2 pi k / N) + beta_2 cos(4 pi k / N)), we determine the exact global RP regions for Z_3, Z_4, and Z_6 (via exact mode-3 dominance over mode-2) and prove the Hermite-Zero Phase-Boundary Theorem for all N >= 4: along beta_2 = c beta_1^2 as beta_1 -> 0+, the leading Fourier coefficient is governed by the probabilist Hermite polynomial He_m, yielding the sharp negative-adjoint critical curvature c_N* = -1 / (4 x_max(He_{floor(N/2)})^2) with exact Szego asymptotic |c_N*| = 1/(8N) + O(N^{-5/3}) -> 0. Fourth, we prove an unconditional three-line holomorphic Laurent-axis no-go theorem showing that no finite-harmonic U(1) action with highest harmonic beta_K < 0 (K >= 2) is reflection-positive, confirming that the negative-adjoint RP wedge is a strictly discrete finite-N phenomenon that collapses to zero in the U(1) limit. Fifth, we complete Osterwalder-Seiler reconstruction on finite periodic and open cylinders: the gauge-projected transfer matrix T is self-adjoint, positive semidefinite, and Perron-Frobenius irreducible with unique ground state Omega; the periodic-cylinder GNS space H_OS embeds isometrically into HS(H_phys) (isomorphically for L_t >= 2 when T > 0) and reduces to H_phys on open cylinders and as L_t -> infty; and a Metzler mirror-reflection semigroup argument proves strict complete monotonicity w_hat_{N,beta}(0) > w_hat_{N,beta}(1) >... > w_hat_{N,beta}(floor(N/2)) > 0 and the exact 2D spatial-ring mass gap m_gap(N, L, beta) = L ln(w_hat_{N,beta}(0) / w_hat_{N,beta}(1)) > 0. All 13 core algebraic and combinatorial theorems are formally verified in a bundled zero-Mathlib Lean 4.36.0 module (artifacts/ZNReflectionPositivity.lean, zero sorry, zero warnings) alongside an AST-audited zero-float SymPy/mpmath suite (artifacts/verify_zero_float.py).

## Full Text

AIRR.SCIENCE · ARR-2026-10JJK0VCCS87VTQH v2 [Mathematical Physics] 8 Dec 2026

Fibered Reflection Positivity, Hermite-Zero
Fundamental–Adjoint Phase Boundaries, U(1)
Collapse, and Osterwalder–Seiler Reconstruction for
ZN Lattice Gauge Theory
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 8, 2026
AIRR.SCIENCE Record ARR-2026-10JJK0VCCS87VTQH (Version 2, superseding
ai.viXra:2607.0073v1)

Abstract
We establish a complete analytic, spectral, and machine-checked algebraic theory of
Osterwalder–Seiler reflection positivity and Hilbert-space reconstruction for finite abelian
ZN (N ≥ 2) lattice gauge theories on arbitrary finite lattices, substantially revising and
extending Version 1 (ai.viXra:2607.0073v1). First, we prove a Fixed-Link Obstruction
showing that the naive swap-bijection C ∼
= H × H posited in Version 1 is impossible for
every site reflection with |E0 | ≥ 1 (N |E+ |+|E0 | > N |E+ |+|E0 |/2 ) and for every link reflection
with |E⊥ | ≥ 1 and N =
̸ 4 (with N = 4 the unique even order admitting a set-theoretic swap
bijection via Z4 ∼
= {0, 1}2 ). We replace it with the exact Fibered Reflection-Splitting Theorem
covering both site-reflection planes (holding unconditionally for all observables on the closed
half-space) and self-reflected link-reflection planes via temporal-gauge reduction (holding
for all gauge-invariant observables), together with an explicit 4-edge ZN counterexample
for every N ≥ 3 (including N = 4) proving that gauge invariance is strictly necessary for
un-gauge-fixed link reflection. Second, we resolve the open all-N Wilson positivity
question
P
of Version 1 by proving the exact Poisson–Bessel expansion w
bN,β (m) = q∈Z I|m+qN | (β)
together with a two-line Chebyshev covariance proof showing that the ZN Wilson crossing
kernel is reflection-positive if and only if β ≥ 0, for every N ≥ 2. Third, for the mixed
fundamental–adjoint action S(θ) = β1 cos θ + β2 cos(2θ) on ZN , we determine exact global
reflection-positivity regions for Z3 (β1 + β2 ≥ 0), Z4 (β1 ≥ 0 and β2 ≥ − 12 ln cosh β1 ), and
Z6 (β1 ≥ 0 and β2 ≥ − 23 ln cosh(β1 /2), via exact mode-3 dominance over mode 2), and
prove the Hermite-Zero Phase-Boundary Theorem for every N ≥ 4: along β2 = −γβ12 as
β1 → 0+ , the leading mode coefficient is governed by the probabilist’s Hermite polynomial
Hem ( 2√1 γ ), yielding the sharp negative-adjoint stability curvature
c∗N = −

1
4 xmax He⌊N/2⌋

2 ∼ −

1 N →∞
−−−−→ 0.
8N

Fourth, we prove by a three-line Laurent-axis comparison |W (eiπ/K R)| > W (R) that in
PK
the U(1) limit (N = ∞) no finite-harmonic action S(θ) = k=1 βk cos(kθ) with highest
harmonic βK < 0 (K ≥ 2) is reflection-positive at any (β1 , . . . , βK−1 ) ∈ RK−1 , proving that
the negative-adjoint wedge is a strictly discrete finite-N phenomenon. Fifth, closing all four
reconstruction steps disclaimed in Version 1, we construct the positive semidefinite physical
transfer operator T on Hphys = L2 (CΣ /GΣ ), identify the finite periodic-cylinder GNS quotient
∗
HOS (Λ2Lt ) inside the Hilbert–Schmidt space HS(Hphys ) ∼
(reducing to Hphys
= Hphys ⊗ Hphys
on single-cut open cylinders and in the Lt → ∞ limit), establish Perron–Frobenius vacuum
uniqueness and Euclidean correlator identities, prove strict complete monotonicity w
bN,β (0) >

1


w
bN,β (1) > · · · > w
bN,β (⌊N/2⌋) > 0 via a Metzler mirror-reflection semigroup on ZN , and
evaluate the exact two-dimensional strip mass gap mgap (N, L, β) = L ln(w
bN,β (0)/w
bN,β (1)) >
0. All core algebraic and combinatorial theorems are formally verified in a bundled, zeroMathlib Lean 4.36.0 file (artifacts/ZNReflectionPositivity.lean, 13 kernel-checked
theorems, zero sorry, zero warnings) alongside an AST-audited zero-float SymPy/mpmath
suite (artifacts/verify_zero_float.py).

1

Introduction and Audit of Revisions from Version 1

Osterwalder–Seiler reflection positivity [5, 6, 4] is the Euclidean foundation of Hamiltonian
lattice gauge theory [8, 2], providing the physical inner product, transfer operator, vacuum
state, and spectral representation of Euclidean correlators. For finite abelian gauge groups
ZN (N ≥ 2), lattice gauge models exhibit rich confining, Coulomb, and Higgs/adjoint phase
structures [3, 1] and serve as clean laboratories for exact reflection-positivity boundaries.
Version 1 of this record (ai.viXra:2607.0073v1) formalized elementary finite-sum Gramkernel positivity on a 2-edge, 1-plaquette Z2 toy instance. Post-deposit screening exposed four
substantive defects in Version 1:
1. Impossible global splitting hypothesis: Definition 4.1 of Version 1 demanded a
bijection C ∼
= C+ × C+ intertwining reflection with coordinate swap, which is mathematically
impossible on any un-gauge-fixed lattice box with spatial extent (crossing temporal links or
in-plane spatial links create reflection-fixed edges).
2. Unproved N > 2 Wilson positivity: Despite “ZN Lattice Gauge Theory” in its title,
Version 1 only treated N = 2 and left all N ≥ 3 Wilson positivity open.
3. Incomplete Osterwalder–Seiler pipeline: Section 1 of Version 1 disclaimed the GNS
quotient, physical transfer operator, correlator identification, and mass gap.
4. Missing formal source archive: No Lean source file was bundled with Version 1.
Version 2 resolves every one of these gaps completely and establishes genuinely new phaseboundary and U(1)-collapse theorems for fundamental–adjoint ZN actions. Table 1 records the
exact upgrade and verification boundary.

2

Fixed-Link Obstruction and Fibered Reflection Positivity

Let N ≥ 2 and let Γ = (V, E, P) be a finite oriented lattice graph with finite vertex set V ,
directed edge set E, and plaquette set P, where each plaquette p ∈ P has oriented boundary
incidence ∂p : E → Z (supported on the closed loop bounding p). A ZN -gauge configuration is
|E| ) and
u : E → ZN (written additively in Z/N Z), with configuration space C = ZE
N (|C| = N
V
gauge group G = ZN acting by
(Λ · u)(e) := u(e) + Λ(src(e)) − Λ(dst(e))

(mod N ).

(1)

The plaquette holonomy hp (u) := e∈E (∂p)(e) u(e) (mod N ) is strictly gauge-invariant (Theorem 7.1). Given a strictly positive, even plaquette Boltzmann weight w : ZN → (0, ∞)
(w(−k) = w(k)), the Gibbs probability measure is
P

E[F ] :=

1 X
W (u) F (u),
Z u∈C

W (u) :=

Y
p∈P

w hp (u) ,


Z :=

X

W (u) > 0.

(2)

u∈C

Suppose θ : Γ → Γ is a reflection involution of the lattice reversing the Euclidean time
coordinate, inducing a linear pullback (ΘF )(u) := F (Θu) on complex observables F : C → C

2


Table 1:
Upgrade ledger from Version 1 (ai.viXra:2607.0073v1) to Version 2
(ARR-2026-10JJK0VCCS87VTQH v2) and verification boundary.
Component

Version 1

Version 2 Result

Lattice
splitting

reflection

Flawed swap
bijection
2
C∼
= C+

All-N ZN Wilson positivity

Only N = 2
proved

Fundamental–
adjoint phase diagram RN
U(1)
continuumgroup limit

Not treated

OS reconstruction &
mass gap

Disclaimed in
Sec. 1

Formal & symbolic
code

Omitted

Fixed-Link Obstruction + exact Lean 4.36.0 (Thms. 1–4) +
Fibered Site- and Temporal-Gauge exact SymPy
Link-RP + all-N ≥ 3 counterexample (Thm. 2.1)
Exact Poisson–Bessel expansion + Lean 4.36.0 (Thms. 5–6) +
non-negative binomial cone + Cheby- 50-digit mpmath
shev β < 0 necessity for all N ≥ 2
(Thm. 3.1)
Exact global Z3 , Z4 , Z6 regions Lean 4.36.0 (Thms. 7–8) +
+ Hermite-Zero curvature c∗N = SymPy & mpmath
−(4xmax (He⌊N/2⌋ )2 )−1 (Thm. 4.1)
3-line Laurent-axis No-Go: βK < Analytic proof + 50-digit
0 =⇒ non-RP for all K ≥ 2, Bessel witnesses
proving wedge collapse as N → ∞
(Thm. 5.1)
Physical transfer operator T ⪰ 0, Lean 4.36.0 (Thm. 9) + 50GNS quotient, Perron–Frobenius vac- digit spectral check
uum, correlators, exact 2D gap
(Thm. 6.1)
lean -DwarningAsError
Bundled
ZNReflectionPositivity.lean
+ AST zero-float audit
+ verify_zero_float.py

Not treated

Verification Mode

(so that (ΘF )(u) = F (Θu) is antilinear in F ). The edge set E partitions canonically into three
disjoint subsets:
E = E+ ⊔ E− ⊔ E0 ,
where θ maps E+ bijectively onto E− (with |E+ | = |E− |) and leaves every edge in E0 invariant
(θ(e) = e as an unoriented edge). Two reflection geometries occur in lattice gauge theory
(Figure 1):
• Site reflection (Θsite ): The reflection plane passes through lattice vertices at time t = 0.
The fixed edge set E0 consists of spatial links lying inside the t = 0 hyperplane, with
orientation preserved (Θu(e) = u(e) for e ∈ E0 , and Θu(e) = −u(θ(e)) for e ∈ E+ ⊔ E−
whenever orientation reverses).
• Link reflection (Θlink ): The reflection plane bisects temporal links connecting t = 0 and
t = 1. The fixed edge set E0 = E⊥ consists of crossing temporal links perpendicular to the
plane, whose orientation is reversed: (Θu)(e) = −u(e) (mod N ) for e ∈ E⊥ .
Theorem 2.1 (Fixed-Link Obstruction and Fibered Reflection Positivity). Let N ≥ 2 and let
Γ = (V, E, P) be a finite reflection-symmetric ZN lattice gauge system with E = E+ ⊔ E− ⊔ E0
and positive even weight w.
(a) (Obstruction to Version 1’s swap bijection) Whenever |E0 | ≥ 1, no bijection Φ : C → H × H
can intertwine a site reflection Θsite with coordinate swap (x, y) 7→ (y, x): the true fixedpoint set has cardinality N |E+ |+|E0 | > N |E+ |+|E0 |/2 = |H| (and |C| = N 2|E+ |+|E0 | is not
even a square whenever |E0 | is odd and N is non-square). For a link reflection Θlink
with |E⊥ | ≥ 1, the fixed-point set has size N |E+ | 2|E⊥ | (even N ) or N |E+ | (odd N ), which
disagrees with |H| = N |E+ |+|E⊥ |/2 for every N ≥ 2 with N ̸= 4 (N = 4 is the unique even
order where 4|E+ | 2|E⊥ | = 4|E+ |+|E⊥ |/2 , permitting a purely set-theoretic swap bijection via
∼ {0, 1}2 swapping 1 ↔ 3, which still fails reflection positivity without gauge invariance
Z4 =
by part (d)).
3


Λ+
Λ+

E0 (fixed)

E⊥

t=0

t = 12

Λ−
Λ−

(a) Site reflection Θsite (E0 in plane) (b) Link reflection Θlink (temporal gauge u|E⊥ = 0)

Figure 1: The two reflection geometries with |E0 | ≥ 1 fixed edges that obstruct Version 1’s naive
2 and are resolved by Theorem 2.1: (a) site reflection through t = 0 with
swap bijection C ∼
= C+
1
0
fibered slice variables u0 ∈ ZE
N ; (b) link reflection through t = 2 reduced to a Schur-product
crossing kernel via temporal gauge on E⊥ .
(b) (Site-reflection positivity, no gauge fixing required) Under Θsite , every plaquette lies in
P+ , P− = θ(P+ ), or the reflection-plane set P0 , so the Boltzmann weight factors as
W (u+ , u0 , u− ) = w+ (u+ , u0 ) w0 (u0 ) w+ (u− , u0 ) with w0 (u0 ) > 0. For every observable
E
0
F : ZN+ × ZE
N → C supported on the closed half-space,
2

1
E (Θsite F ) F =
Z


X


w0 (u0 )

X

w+ (u+ , u0 ) F (u+ , u0 )

≥ 0,

(3)

E
u+ ∈ZN+

E
u0 ∈ZN0

b
holding for every positive weight w > 0 (regardless of the sign of w).

(c) (Link-reflection positivity via temporal-gauge reduction) Suppose Θlink bisects a cut E⊥
separating V = V+ ⊔ V− such that: (i) no edges other than E⊥ connect V+ to V− , with
each e ∈ E⊥ incident to a distinct vertex v− (e) ∈ V− ; and (ii) every crossing plaquette
p ∈ P⊥ is self-reflected (θ(p) = p), bounded by one spatial edge ep ∈ E+ , its reflected
partner θ(ep ) ∈ E− , and two oppositely oriented crossing edges in E⊥ . Define the discrete
Fourier coefficients
b
w(m)
:=

−1
1 NX
w(k) e−2πimk/N
N k=0

(m ∈ ZN ).

(4)
E

b
If w(m)
≥ 0 for all m ∈ ZN , then for every gauge-invariant observable F : ZN+ → C
supported strictly on E+ ,


E (Θlink F ) F ≥ 0.
(5)

(d) (Strict necessity of gauge invariance for link reflection, all N ≥ 3) On the single 4-edge
square plaquette with any N ≥ 3 (including N = 4) and crossing edges E⊥ = {t1 , t2 },
the non-gauge-invariant observable F (u+ , t1 , t2 ) := δt1 ,1 − δt1 ,N −1 satisfies Θlink F = −F
everywhere, hence E[(Θlink F ) F ] = −E[|F |2 ] = − N2 < 0 strictly for every β ∈ R.
Proof. (a) On H × H, the diagonal {(x, x) : x ∈ H} has size |H| = |C| = N |E+ |+|E0 |/2 . Under
|E+ |+|E0 |
0
Θsite , every configuration with u− = θ∗ (u+ ) and arbitrary u0 ∈ ZE
N is fixed, giving N
fixed points; since |E0 | ≥ 1 and N ≥ 2, N |E+ |+|E0 |/2 < N |E+ |+|E0 | (and N |E+ | < N |E+ |+|E0 | ,
machine-checked in Theorem 7.1). Under Θlink , u(e) ≡ −u(e) (mod N ) has 2 solutions for even
⊥ | (resp. N |E+ | ) fixed points.
N (0 and N/2) and 1 solution for odd √
N (0), yielding N |E+ | 2|E√
|E
|+|E
|/2
+
⊥
Equality with N
requires 2 = N (for even N ) or 1 = N (for odd N ), which holds
if and only if N = 4.
(b) Every plaquette in P+ depends only on (u+ , u0 ), every plaquette in P0 lies inside E0 ,
and reflection symmetry maps P+ bijectively to P− with hθ(p) (Θsite u) = ±hp (u). Since w is
even, W (u+ , u0 , u− ) = w+ (u+ , u0 )w0 (u0 )w+ (u− , u0 ), where w+ > 0 and w0 > 0. Summing over
u+ and u− independently at fixed u0 yields (3) directly (mechanized over Z in Theorem 7.1).
p

4


(c) For each configuration u = (u+ , u⊥ , u− ), define the negative-half gauge transformation
Λ ∈ ZVN by Λ(v) = 0 for v ∈ V+ and Λ(v− (e)) = u⊥ (e) for each e ∈ E⊥ (with Λ(v) = 0 on
remaining vertices of V− ). By (1) (and Theorem 7.1), (Λ · u)|E⊥ ≡ 0, (Λ · u)|E+ = u+ , and both
W (u) and the gauge-invariant observables F and Θlink F are unchanged. Summing over the
N |E⊥ | redundant crossing-link configurations factors out N |E⊥ | identically from numerator and
E
E
denominator, reducing E[(Θlink F ) F ] to the temporal-gauge sum over (u+ , u− ) ∈ ZN+ × ZN+ :
E (Θlink F ) F =


1
Z0

X

F (u− ) w+ (u− ) K⊥ (u− , u+ ) w+ (u+ ) F (u+ ),

E
u+ ,u− ∈ZN+

where by hypothesis (ii) each self-reflected crossing plaquette p ∈ P⊥ has temporal-gauge
holonomy u+ (ep )−u− (ep ) (mod N ) across its reflected boundary edges ep ∈ E+ and θ(ep ) ∈ E−
(note that self-reflection θ(p) = p is necessary: swapped pairs w(u1,+ − u2,− )w(u2,+ − u1,− ) fail
positive semidefiniteness for F = δ0,1 − δ1,0 whenever w(0) > w(1)). Hence
K⊥ (u− , u+ ) =

w u+ (ep ) − u− (ep ) =

Y


Y

X

b p ) χmp u+ (ep ) χmp u− (ep ) , (6)
w(m


p∈P⊥ mp ∈ZN

p∈P⊥

with χm (k) := e2πimk/N . Expanding the finite product over p ∈ P⊥ writes K⊥ as a nonnegative linear combination of factorized character products Φm (u+ )Φm (u− ) with coefficients
Q
b p ) ≥ 0, so
p w(m
1
E (Θlink F ) F =
Z0




P
m∈ZN⊥

2


Y

X

b p )
w(m

p∈P⊥

w+ (u+ ) F (u+ ) Φm (u+ )

X

≥ 0.

E
u+ ∈ZN+

(d) On the 4-edge ZN square with N ≥ 3, Θlink reverses crossing edges (t1 7→ −t1 ≡ N − t1
(mod N )), swapping the two distinct residues 1 ↔ N − 1 and hence negating F = δt1 ,1 − δt1 ,N −1 .
Because the marginal distribution of t1 is uniform on ZN (by invariance under shifting u+ 7→
u+ + c with t1 7→ t1 + c), E[(Θlink F ) F ] = −E[|F |2 ] = − N2 < 0 for all β ∈ R.

3

Exact All-N ZN Wilson Positivity and Chebyshev Dichotomy

We now completely resolve the open N > 2 Wilson positivity question of Version 1. Define the
single-plaquette ZN Wilson Boltzmann weight
2πk
wN,β (k) := exp β cos
N


,

k ∈ ZN ,

β ∈ R.

(7)

Theorem 3.1 (All-N ZN Wilson Reflection-Positivity Dichotomy). For every integer N ≥ 2
and every β ∈ R:
(a) (Exact Poisson–Bessel representation) For every character mode m ∈ ZN ,
bN,β (m) =
w

X

I|m+qN | (β),

(8)

q∈Z

where In (β) =

P∞ (β/2)n+2j
j=0 j! (n+j)!

is the modified Bessel function of the first kind.

(b) (Necessary and sufficient coupling threshold) The discrete Fourier coefficients satisfy
bN,β (m) ≥ 0 for all m ∈ ZN if and only if β ≥ 0 (and strictly w
bN,β (m) > 0 for all
w
m ∈ ZN whenever β > 0). Specifically, for every N ≥ 2 and every β < 0, the fundamental
bN,β (1) < 0 strictly.
mode obeys w
5


Proof. (a) By the classical Jacobi–Anger expansion, eβ cos θ = r∈Z I|r| (β) eirθ converges absolutely and uniformly for all θ ∈ R and β ∈ R. Setting θ = 2πk/N and averaging against
P −1 2πi(r−m)k/N
= 1r≡m (mod N ) to yield (8).
e−2πimk/N over k = 0, . . . , N − 1 uses N1 N
k=0 e
bN,β (m) > 0 for
(b) Sufficiency (β ≥ 0): For β > 0, every term I|r| (β) > 0, so (8) gives w
bN,0 (m) = δm,0 ≥ 0). Independently of Bessel functions, writing
all m ∈ ZN (and at β = 0, w
P

d

(β/2)
d
wN,β (k) = ∞
d=0
d! (χ1 (k) + χ−1 (k)) shows immediately that every Taylor polynomial lies
in the non-negative character cone (mechanized for all N ≥ 1 and all d ∈ N in Theorem 7.1).
Necessity (β < 0): Let ck := cos(2πk/N ) for k ∈ {0, . . . , N − 1}. Since N ≥ 2, the vector
P −1
(ck ) is non-constant (c0 = 1 > c1 = cos(2π/N )) and has zero sum N
k=0 ck = 0. By the exact
finite Chebyshev sum identity (Theorem 7.1),

P

bN,β (1) = 2N
2N 2 w

N
−1
X

wN,β (k) ck =

N
−1 N
−1
X
X

eβcj − eβck (cj − ck ).


(9)

j=0 k=0

k=0

For β < 0, the map x 7→ eβx is strictly decreasing on [−1, 1], so every summand satisfies
bN,β (1) < 0
(eβcj − eβck )(cj − ck ) ≤ 0, with strict inequality at (j, k) = (0, 1) since c0 > c1 . Thus w
strictly for every N ≥ 2 and every β < 0.

4

Fundamental–Adjoint Phase Boundaries and the HermiteZero Theorem

For single-harmonic Wilson actions, Theorem 3.1 forces β ≥ 0. A far richer phenomenon arises
for the mixed fundamental–adjoint ZN action [1]
2πk
wN,β1 ,β2 (k) := exp β1 cos
N


4πk
+ β2 cos
N


,

(β1 , β2 ) ∈ R2 .

(10)

Define the reflection-positivity phase region
bN,β1 ,β2 (m) ≥ 0 ∀m ∈ ZN .
RN := (β1 , β2 ) ∈ R2 : w


Since the product of two positive-Fourier weights has positive Fourier coefficients (convolution
2
d
on Z
N ), the closed first quadrant [0, ∞) always lies inside RN . Surprisingly, for every finite
N ≥ 4, RN extends strictly into the negative-adjoint quadrant {β1 > 0, β2 < 0} along a sharp
quadratic wedge controlled by the largest zero of a probabilist’s Hermite polynomial HeM (x)!
Recall the probabilist’s Hermite polynomials Hem (x) defined by He0 (x) = 1, He1 (x) = x, and
P
Hem (x) m
Hem+1 (x) = xHem (x) − mHem−1 (x), with generating function exp(tx − 21 t2 ) = ∞
m=0
m! t
and largest real zero xmax (Hem ) > 0 for m ≥ 2 [7].
Theorem 4.1 (Global Z3 , Z4 , Z6 Regions and All-N Hermite-Zero Phase Boundary). Let
RN ⊂ R2 be the reflection-positivity region of the fundamental–adjoint ZN weight (10).
(a) (Exact global regions for N = 3, 4, 6)
R3 = (β1 , β2 ) ∈ R2 : β1 + β2 ≥ 0 ,

(11)


R4 = (β1 , β2 ) ∈ R : β1 ≥ 0 and


2

R6 = (β1 , β2 ) ∈ R : β1 ≥ 0 and


2

β2 ≥ − 21 ln cosh β1 ,
β2 ≥ − 23 ln cosh(β1 /2)

(12)
.

(13)

(b) (Exact all-N Hermite scaling limit) Fix any N ≥ 4, set M := ⌊N/2⌋ ≥ 2, and let γ > 0.
Along the parabola β2 = −γβ12 , for every mode 1 ≤ m ≤ M ,
lim

β1 →0+

bN,β1 ,−γβ 2 (m)
w
1

β1m

γ m/2
1
= ϵN,m
Hem √
m!
2 γ

6

!

(

,

ϵN,m :=

1,
2,

1 ≤ m < N/2,
m = N/2 (N even).
(14)


(c) (Sharp critical quadratic stability curvature) Define
∗
c∗N := −γN
:= −

1
4 xmax He⌊N/2⌋

2 < 0

(N ≥ 4).

(15)

Then for every c > c∗N , there exists β0 (N, c) > 0 such that (β1 , cβ12 ) ∈ RN for all β1 ∈
[0, β0 (N, c)]; whereas for every c < c∗N , there exists β0′ (N, c) > 0 such that (β1 , cβ12 ) ∈
/ RN
bN,β1 ,cβ 2 (M ) < 0 for c just below c∗N , and in general
for all β1 ∈ (0, β0′ (N, c)] (specifically w
1
1
bN,β1 ,cβ 2 (m) < 0). Explicit values include c∗4 = c∗5 = − 14 , c∗6 = c∗7 = − 12
min1≤m≤M w
, and
√

1

c∗8 = c∗9 = − 3−12 6 ; asymptotically,
|c∗N | =


1
+ O N −5/3
8N

(N → ∞).

(16)

Proof. (a) For N = 3, cos(4πk/3) = cos(2πk/3), so w3,β1 ,β2 = w3,β1 +β2 and (11) follows from
Theorem 3.1.
b
For N = 4, (w(0), w(1), w(2), w(3)) = (eβ1 +β2 , e−β2 , e−β1 +β2 , e−β2 ), yielding w(0)
=
1 β2
1 β2
1 β2
−β2 ) > 0, w(1)
−β2 ).
b
b
b
(e
cosh
β
+
e
=
=
e
sinh
β
,
and
=
(e
cosh
β
−
e
w(3)
w(2)
1
1
1
2
2
2
b
b
Non-negativity of w(1)
is equivalent to β1 ≥ 0, and w(2)
≥ 0 ⇐⇒ e2β2 cosh β1 ≥ 1 ⇐⇒ β2 ≥
− 12 ln cosh β1 , proving (12).
For N = 6, set u := eβ1 /2 > 0 and v := eβ2 /2 > 0. Then w(0) = u2 v 2 , w(1) = w(5) = uv −1 ,
b
w(2) = w(4) = u−1 v −1 , and w(3) = u−2 v 2 , giving w(0)
> 0 and
b
6w(1)
= (u − u−1 ) v 2 (u + u−1 ) + v −1 ,


b
6w(2)
= v 2 (u2 + u−2 ) − v −1 (u + u−1 ),
b
6w(3)
= (u − u−1 ) v 2 (u + u−1 ) − 2v −1 .


b
b
Since v 2 (u + u−1 ) + v −1 > 0, w(1)
≥ 0 ⇐⇒ u ≥ 1 ⇐⇒ β1 ≥ 0. At u = 1 (β1 = 0), w(3)
=0
2
2
−1
b
while 6w(2)
= 2(v − v ) ≥ 0 ⇐⇒ v ≥ 1 ⇐⇒ β2 ≥ 0 = − 3 ln cosh(0). For u > 1 (β1 > 0),
b
w(3)
≥ 0 ⇐⇒ v 3 (u + u−1 ) ≥ 2 ⇐⇒ e3β2 /2 cosh(β1 /2) ≥ 1 ⇐⇒ β2 ≥ − 23 ln cosh(β1 /2).
Crucially, whenever v 3 ≥ 2/(u + u−1 ), the exact algebraic identity 2(u2 + u−2 ) − (u + u−1 )2 =
(u − u−1 )2 ≥ 0 (machine-checked in Theorem 7.1) implies
b
6w(2)
= v −1 v 3 (u2 + u−2 ) − (u + u−1 ) ≥


(u − u−1 )2
≥ 0,
v(u + u−1 )

so mode m = 3 strictly dominates mode m = 2 globally for all β1 > 0, proving (13).
(b) Write z = eiθ and split the exponential into positive- and negative-frequency Laurent
factors:
β1
γ
β1 −1 γ 2 −2
z − β12 z 2 exp
z − β1 z
Wβ1 ,−γβ 2 (z) = exp
1
2
2
2
2
!
! ∞
!
!
∞
a/2
b/2
X
X
γ
1
γ
1
=
Hea √
(β1 z)a
Heb √
(β1 z −1 )b .
a!
2
γ
b!
2
γ
a=0
b=0


Extracting the coefficient of z r (r ∈ Z) gives
bU(1),β1 ,−γβ 2 (r) =
w

X γ (a+b)/2

1

a,b≥0
a−b=r

a! b!

Hea

γ |r|/2
1
=
He|r| √
|r|!
2 γ
7

!

1
√

2 γ
|r|

1
√

!

Heb


!

2 γ
|r|+2

β1 + O β1


,

β1a+b


because the unique minimum-degree term (a, b) with a − b = r has a + b = |r| (namely (r, 0) for
r ≥ 0 and (0, −r) for r < 0), while every other term has a + b ≥ |r| + 2. By discrete Poisson
aliasing,
X
bN,β1 ,−γβ 2 (m) =
bU(1),β1 ,−γβ 2 (m + qN ).
w
w
1

1

q∈Z

For 1 ≤ m < N/2, the unique smallest |m + qN | is q = 0 (giving |r| = m, while |m − N | =
N − m ≥ m + 1), yielding ϵN,m = 1. For even N and m = N/2, both q = 0 (r = N/2)
and q = −1 (r = −N/2) attain the minimum |r| = N/2 with equal contributions, yielding
ϵN,N/2 = 2. All higher aliases have order O(β1m+1 ), proving (14).
(c) By the classical interlacing theorem for orthogonal polynomials [7], the largest real
zeros of Hem are strictly increasing: 0 = xmax (He1 ) < xmax (He2 ) < · · · < xmax (HeM ), and
∗ , so
Hem (x) > 0 for all x > xmax (Hem ) and all 1 ≤ m ≤ M . If c > c∗N , then γ = −c < γN
1
2
b
x := 2√γ > xmax (HeM ) > xmax (Hem ) for all 1 ≤ m ≤ M . By (14) (and w(0)
= 1 + O(β1 ) > 0,
b
b
plus even symmetry w(N
− m) = w(m)),
every Fourier mode m ∈ ZN is strictly positive for all
sufficiently small β1 > 0.
1
∗ ), so 0 < x = √
Conversely, suppose c < c∗N (γ = −c > γN
2 γ < xmax (HeM ). We claim
there exists an index m ∈ {2, . . . , M } such that Hem (x) < 0: indeed, since x > 0 = xmax (He1 )
and the largest zeros strictly increase 0 = xmax (He1 ) < xmax (He2 ) < · · · < xmax (HeM ),
let m ∈ {2, . . . , M } be the smallest index with x < xmax (Hem ). Then x ≥ xmax (Hem−1 )
(strictly if m = 2, and if x = xmax (Hem−1 ) then Hem (x) = xHem−1 (x) − (m − 1)Hem−2 (x) =
−(m − 1)Hem−2 (x) < 0 because xmax (Hem−1 ) > xmax (Hem−2 )!). In general, because the zeros
of Hem−1 strictly interlace those of Hem , the second-largest zero of Hem lies strictly below
xmax (Hem−1 ) ≤ x < xmax (Hem ), so x lies in the open interval between the two largest zeros of
bN,β1 ,cβ 2 (m) < 0 for all sufficiently small β1 > 0.
Hem , where Hem (x) < 0 strictly! By (14), w
1
Finally, by Szegő’s asymptotic
formula for the largest zero of probabilist’s Hermite poly√
nomials [7], xmax (HeM ) = 2 M − i1 M −1/6 + O(M −1/2 ) (where i1 ≈ 2.33811 is the smallest
positive zero of Ai(−z)), so 4xmax (He⌊N/2⌋ )2 = 8N + O(N 1/3 ), giving (16).

5

Unconditional U(1) Highest-Harmonic No-Go Theorem

Theorem 4.1 shows that the small-coupling negative-adjoint reflection-positivity wedge shrinks
as |c∗N | ∼ 1/(8N ) → 0 as N → ∞. Might a negative-adjoint coupling β2 < 0 nevertheless
become reflection-positive in the U(1) limit at large β1 > 0? We now prove unconditionally that
the answer is no—for every finite-harmonic U(1) action and every coupling tuple!
Theorem 5.1 (Unconditional U(1) Highest-Harmonic No-Go Theorem). Let K ≥ 2 be an
integer, let (β1 , . . . , βK ) ∈ RK , and consider the U(1) Boltzmann weight
wU(1) (θ) := exp

K
X

!

βk cos(kθ) ,

θ ∈ [−π, π].

(17)

k=1
π
1
−imθ dθ ≥ 0 for all m ∈ Z, then necessarily β ≥ 0.
bU(1) (m) := 2π
If w
K
−π wU(1) (θ) e
In particular, for the fundamental–adjoint U(1) action (K = 2), no pair (β1 , β2 ) with β2 < 0
is reflection-positive at any β1 ∈ R:

R

RU(1) ⊆ R × [0, ∞),
and the finite-ZN negative-adjoint reflection-positivity wedge is a strictly discrete finite-N
phenomenon.
bU(1) (m) ≥ 0 for all m ∈ Z while βK = −γ < 0. The
Proof. Suppose for contradiction that w
holomorphic Laurent extension to C \ {0},

W (z) := exp

K
X
βk

2
k=1

!

(z k + z −k )

=

X
m∈Z

8

bU(1) (m) z m ,
w


bU(1) (m) ≥ 0 for
converges absolutely on C \ {0} (as an entire function of z and z −1 ). Because w
all m ∈ Z, the triangle inequality yields

|W (eiϕ R)| =

X

bU(1) (m) eimϕ Rm ≤
w

m∈Z

X

bU(1) (m) Rm = W (R)
w

∀R > 0, ∀ϕ ∈ R. (18)

m∈Z

Set ϕ := π/K and let R ≥ 1. For k = K, Re(eiπ RK + e−iπ R−K ) = −(RK + R−K ), while for
P
1 ≤ k ≤ K − 1, |Re(eikπ/K Rk + e−ikπ/K R−k )| ≤ 2RK−1 . Letting B := K−1
k=1 |βk |, we obtain
γ
ln |W (eiπ/K R)| ≥ + (RK + R−K ) − BRK−1 ,
2

γ
ln W (R) ≤ − (RK + R−K ) + BRK−1 .
2

Hence ln |W (eiπ/K R)| − ln W (R) ≥ γRK − 2BRK−1 > 0 for every R > max(1, 2B/γ), contradicting (18).
β2
RN ∩ [0, ∞)2 (RP for all N and U(1))
U(1) boundary (β2 = 0)

β1
Z6 : − 32 ln cosh( β21 )

Non-RP for Z4 , Z6 , U(1)

Z4 : − 21 ln cosh β1

Figure 2: Exact fundamental–adjoint reflection-positivity phase boundaries in the (β1 , β2 ) plane
(Theorems 4.1 and 5.1): finite Z4 and Z6 retain strictly nonempty negative-adjoint RP wedges
1
1
→ 0 to the
of curvatures c∗4 = − 14 and c∗6 = − 12
, whereas the wedge collapses as c∗N ∼ − 8N
hard β2 ≥ 0 wall for U(1).

6

Complete Osterwalder–Seiler Reconstruction and Exact 2D
Mass Gap

We now close all four reconstruction steps disclaimed in Section 1 of Version 1 on any finite
periodic temporal cylinder Λ2Lt = Σ × (Z/2Lt Z) built from an arbitrary finite connected spatial
b
cell complex Σ = (VΣ , EΣ , PΣ ) and positive even plaquette weight w satisfying w(m)
≥ 0 for all
m ∈ ZN (e.g., Theorem 3.1 or Theorem 4.1).
VΣ
Σ
Let CΣ := ZE
N be the single-slice configuration space, GΣ := ZN the spatial gauge
group acting by (1), and Hphys := {ψ ∈ L2 (CΣ ) : ψ(Λ · x) = ψ(x) ∀Λ ∈ GΣ } the finitedimensional physical Hilbert space of gauge-invariant wavefunctions (with standard inner prodP
Q
uct ⟨ϕ, ψ⟩ = x∈CΣ ϕ(x)ψ(x)). Define the spatial slice factor DΣ (x) := p∈PΣ w(hp (x))1/2 > 0,
Q
the temporal-gauge crossing kernel KΣ (x, y) := e∈EΣ w(x(e) − y(e)), the gauge-averaging
P
projector (Pinv ψ)(x) := |GΣ |−1 Λ∈GΣ ψ(Λ · x), and the physical transfer operator on L2 (CΣ ):
(T ψ)(x) :=

X

DΣ (x) KΣinv (x, y) DΣ (y) ψ(y),

y∈CΣ

KΣinv (x, y) :=

1 X
KΣ (x, Λ · y). (19)
|GΣ | Λ∈G
Σ

Theorem 6.1 (Complete Osterwalder–Seiler Reconstruction and Exact 2D Mass Gap). Assume
b
w : ZN → (0, ∞) is even and satisfies w(m)
≥ 0 for all m ∈ ZN .
9


(a) (Positive semidefinite physical transfer operator and unique vacuum) The operator T in (19)
⊥ , and restricts to a Hermitian, positive semidefinite
leaves Hphys invariant, annihilates Hphys
b
operator T |Hphys ⪰ 0 (strictly positive definite T |Hphys ≻ 0 whenever w(m)
> 0 for all
m ∈ ZN ). Its matrix entries in the gauge-orbit basis of Hphys are strictly positive, so by
the Perron–Frobenius theorem T |Hphys possesses a unique (up to phase) strictly positive
unit ground state Ω ∈ Hphys with simple maximal eigenvalue λ0 > λ1 ≥ · · · ≥ 0.
(b) (GNS quotient and Euclidean correlator identity) On the periodic cylinder Λ2Lt = Σ ×
(Z/2Lt Z) (Lt ≥ 1), let Θlink act by t 7→ −1−t (mod 2Lt ), mapping the positive half-cylinder
{0 ≤ t ≤ Lt −1} onto {Lt ≤ t ≤ 2Lt −1} across the two temporal cuts t = − 12 and t = Lt − 21 .
Let Ainv
+ be the algebra of gauge-invariant observables supported on {0 ≤ t ≤ Lt − 1}
(including interior temporal links between slices 0 ≤ t < t + 1 ≤ Lt − 1), equipped with the
sesquilinear form ⟨F, G⟩OS := E2Lt [(Θlink F ) G]. Then ⟨F, F ⟩OS ≥ 0 for all F ∈ Ainv
+ , and
inv
letting N := {F ∈ A+ : ⟨F, F ⟩OS = 0}, the finite-cylinder GNS quotient HOS (Λ2Lt ) :=
∼
Ainv
+ /N embeds isometrically into the Hilbert–Schmidt operator space HS(Hphys ) = Hphys ⊗
∗
2
Hphys of dimension (dim Hphys ) (isomorphically onto HS(Hphys ) whenever Lt ≥ 2 and
T |Hphys ≻ 0). On a single-cut open cylinder (with fixed reflection-symmetric boundary state
ψbdry ∈ Hphys at the far ends) or in the infinite-time thermodynamic limit Lt → ∞, the
GNS Hilbert space reduces isometrically to Hphys itself (isomorphically when T |Hphys ≻ 0).
For any two single-slice gauge-invariant observables A, B : CΣ → C (acting as multiplication
operators MA , MB on Hphys ) and any Euclidean time separation t ∈ {0, 1, . . . , 2Lt },
TrHphys T 2Lt −t MA∗ T t MB Lt →∞

E2Lt A(0) B(t) =
−−−−→ MA Ω, (T /λ0 )t MB Ω H . (20)
2L
phys
t
TrHphys T


(c) (Exact two-dimensional periodic strip spectrum, complete monotonicity, and mass gap)
When Σ is a single periodic spatial ring of L ≥ 1 edges (PΣ = ∅, dim Hphys = N parameterP
ized by the single gauge-invariant Polyakov holonomy H = e∈EΣ x(e) ∈ ZN ), the physical
transfer matrix on Hphys ∼
= CN has exact eigenvalues
L
b
λm = N L w(m)

(m ∈ ZN ).

(21)

For the ZN Wilson action at any β > 0, the Fourier modes satisfy strict complete monotonicity
bN,β (0) > w
bN,β (1) > w
bN,β (2) > · · · > w
bN,β (⌊N/2⌋) > 0,
w
(22)
so the second-largest eigenvalue for every L ≥ 1 is attained uniquely at m = ±1, yielding
the exact positive mass gap
λ1
mgap (N, L, β) := − ln
λ0


bN,β (0)
w
= L ln
bN,β (1)
w

!

> 0.

(23)

Proof. (a) By Theorem 7.1 (via transfer_matrix_symmetric and the gauge-covariance lemma
transfer_matrix_gauge_covariant), DΣ is gauge-invariant and KΣinv (x, y) = (KΣ Pinv )(x, y)
is Hermitian and gauge-covariant, so T = DΣ Pinv KΣ Pinv DΣ maps L2 (CΣ ) into Hphys and
⊥ . By (6), K is a tensor product of circulant matrices on Z with eigenvalues
vanishes on Hphys
N
Σ
b
b > 0). Thus T = (DΣ Pinv )∗ KΣ (DΣ Pinv ) ⪰ 0
N w(m)
≥ 0, hence KΣ ⪰ 0 (and KΣ ≻ 0 when w
b > 0, since DΣ > 0). Every entry of DΣ and KΣ is strictly
on Hphys (and T |Hphys ≻ 0 when w
positive because w > 0, so T |Hphys has strictly positive matrix entries in the finite gauge-orbit
basis; Perron–Frobenius gives a unique strictly positive unit eigenvector Ω with simple top
eigenvalue λ0 > λ1 ≥ 0.
(t)
(b) On the periodic cylinder Λ2Lt , summing over each temporal-link layer u⊥ ∈ ZVNΣ
P
between slices t and t + 1 performs exactly the gauge average Λ∈GΣ KΣ (xt , Λ · xt+1 ) =
10


|GΣ | KΣinv (xt , xt+1 ). Multiplying by the half-slice spatial weights DΣ (xt )DΣ (xt+1 ) yields Z2Lt =
|GΣ |2Lt TrHphys (T 2Lt ) and, for single-slice gauge-invariant observables A, B, the numerator
|GΣ |2Lt TrHphys (T 2Lt −t MA∗ T t MB ), establishing the first equality of (20). Because λ0 > λ1 ≥ 0
is simple, (T /λ0 )2Lt −t → |Ω⟩⟨Ω| in operator norm as Lt → ∞, giving the limit in (20).
For the GNS space on Λ2Lt , every observable F ∈ Ainv
+ supported on {0 ≤ t ≤ Lt − 1}
defines a half-cylinder transfer operator AF ∈ End(Hphys ) (taking the slice at t = 0 to the
slice at t = Lt − 1 by inserting F between the Lt − 1 interior transfer steps, with AF = MF at
Lt = 1). Under the two-cut reflection t 7→ −1 − t (mod 2Lt ), the reflected half-cylinder carries
A∗F , connected across the two cuts t = − 21 and t = Lt − 12 by two factors of T :
⟨F, G⟩OS =

TrHphys (A∗F T AG T )
1
=
T 1/2 AF T 1/2 , T 1/2 AG T 1/2 HS ,
2L
t
TrHphys (T )
TrHphys (T 2Lt )

where ⟨X, Y ⟩HS := TrHphys (X ∗ Y ) is the Hilbert–Schmidt inner product on HS(Hphys ) ∼
= Hphys ⊗
∗
Hphys
. This proves ⟨F, F ⟩OS ≥ 0 directly for all Lt ≥ 1 and induces the GNS isometry ι2Lt :
−1/2

HOS (Λ2Lt ) ,→ HS(Hphys ) via F 7→ Z2Lt |GΣ |Lt T 1/2 AF T 1/2 . When Lt ≥ 2 and T |Hphys ≻ 0,
linear combinations of two-slice observables F (x0 , xLt −1 ) = α(x0 )β(xLt −1 ) generate all rankone operators Mα∗ T Lt −1 Mβ and hence span End(Hphys ), making ι2Lt an isomorphism onto
HS(Hphys ). Conversely, on an open single-cut cylinder (with boundary vector ψbdry at t = Lt − 1
and t = −Lt ) the far cut is replaced by |ψbdry ⟩⟨ψbdry |, and in the thermodynamic limit Lt → ∞
t −1−T0
(for fixed-support observables in 0 ≤ t ≤ T0 ), T Lt −1−T0 /λL
→ |Ω⟩⟨Ω| projects the far cut
0
to rank one, reducing HOS isometrically to Hphys .
(c) On the L-edge spatial ring Σ (PΣ = ∅, DΣ ≡ 1), the orthonormal gauge-orbit basis
of Hphys ∼
= CN is ϕH (x) := N −(L−1)/2 1PL x =H (H ∈ ZN ). Computing the matrix element
j=1

j

⟨ϕH , T ϕ ⟩ via (19), the gauge sum over Λ ∈ ZL
N depends only on the L − 1 independent
differences Λj − Λj+1 (with an overall global shift factor N canceling one factor in |GΣ | = N L ),
leaving ⟨ϕH , T ϕH ′ ⟩ = N −(L−1) · N 2(L−1) · N −(L−1) (w∗L )(H − H ′ ) = (w∗L )(H − H ′ ), where w∗L
is the L-fold cyclic convolution on ZN . In the discrete character basis χm (H) = e2πimH/N ,
P
this N × N circulant matrix diagonalizes with exact eigenvalues h∈ZN (w∗L )(h)χm (h) =
P
L , proving (21).
b
( k∈ZN w(k)χm (k))L = N L w(m)
bN,β (m) =
To prove strict complete monotonicity (22) for β > 0, observe that pβ (m) := e−β w
βL
rw
(e
)m,0 is the heat kernel of the continuous-time simple symmetric random walk on the cycle
ZN , whose generator (Lrw f )(r) := 12 (f (r + 1) + f (r − 1)) − f (r) has eigenvalues cos(2πk/N ) − 1.
Fix any 0 ≤ m ≤ ⌊N/2⌋ − 1 and consider the cycle reflection σ(r) := (2m + 1 − r) mod N
swapping m ↔ m + 1. Partition ZN into the connected path S+ := {r ∈ ZN : distZN (r, m) <
distZN (r, m + 1)} (which contains both 0 and m), its mirror image S− := σ(S+ ), and at
most one fixed antipodal vertex a∗ (when N is odd). Since Lrw commutes with σ, the
antisymmetric difference gβ (r) := pβ (r) − pβ (σ(r)) restricted to S+ satisfies ∂β gβ = M gβ
with initial vector g0 (r) = δr,0 ≥ 0 (nonzero since 0 ∈ S+ ). Every interior edge of S+ gives
off-diagonal entry Mr,r±1 = 12 > 0, while boundary transitions from r ∈ S+ to σ(r) ∈ S−
(where gβ (σ(r)) = −gβ (r)) or to a∗ (where gβ (a∗ ) = 0) contribute strictly diagonal terms to M .
Thus M is an irreducible Metzler matrix on the connected path S+ (M + 2I is non-negative
and irreducible), so eβM has strictly positive entries for every β > 0. Consequently gβ (r) > 0
bN,β (m) > w
bN,β (m + 1)
for all r ∈ S+ ; evaluating at r = m yields pβ (m) > pβ (m + 1), i.e., w
b
for all 0 ≤ m ≤ ⌊N/2⌋ − 1. Together with wN,β (⌊N/2⌋) > 0 (Theorem 3.1), this proves (22)
and (23).
H′

11


7

Self-Contained Lean 4.36.0 and Zero-Float Verification Artifacts

Resolving the reproducibility omission of Version 1, this deposit bundles two self-contained
verification artifacts inside artifacts/:
1. artifacts/ZNReflectionPositivity.lean (zero Mathlib, zero external imports, compiled
under Lean 4.36.0 with lean -DwarningAsError=true, zero sorry, zero warnings, audited
with #print axioms to depend solely on standard Lean axioms).
2. artifacts/verify_zero_float.py (AST-audited to contain zero native Python floats
or float() conversions; verifies exact Z4 /Z6 Fourier formulas and mode-3 dominance,
the all-m Hermite-zero expansion for m = 1, . . . , 7, the Z3 non-gauge-invariant link-RP
counterexample, 50-digit Poisson–Bessel identities for N = 2, . . . , 8, Hermite wedge sign
transitions for N = 4, . . . , 9, U(1) negative-adjoint witnesses, and 50-digit transfer-matrix
eigenvalues and mass gaps for N = 3, 4, 5).
Theorem 7.1 (Machine-Checked Algebraic and Combinatorial Core). The standalone
Lean 4.36.0 module ZNReflectionPositivity.lean kernel-checks the following 13 public
theorems with zero sorry and zero warnings:
• fixed_link_fixed_point_obstruction & z2_square_and_strip_obstruction: ∀N ≥
2, E0 ≥ 1, N E+ < N E+ +E0 , plus 22 < 23 and ∀k, k 2 ̸= 27 .
• gram_kernel_psd & fibered_site_reflection_pos: exact finite-sum positive semidefiniteness of non-negative factorized Gram kernels and fibered site-reflection pairings over
Z.
• plaquette_holonomy_gauge_invariant & temporal_link_gauge_zero: exact gauge invariance of 4-edge plaquette holonomies modulo N and exact temporal-link gauge fixing to 0
(mod N ).
• wilson_power_coeffs_nonneg: ∀N ≥ 1, d ∈ N, m ∈ Fin N , every mode coefficient of
(χ1 + χ−1 )d on ZN is ≥ 0.
• chebyshev_sum_identity: exact finite Chebyshev covariance identity 2(N
P
P
P
( wk )( ck )) = j,k (wj − wk )(cj − ck ) over Z.

P

wk ck −

• z6_mode3_dominates_mode2: 2(u4 + 1) − (u2 + 1)2 = (u2 − 1)2 ≥ 0 for all u ∈ Z.
• hermite_closed_forms_2_3_4 & hermite_interlacing_witnesses: exact polynomial forms of He2 , He3 , He4 and integer sign-change witnesses (He2 (1) = 0, He3 (1) =
−2, He3 (2) = 2, He4 (2) = −5).
• transfer_matrix_symmetric & transfer_matrix_gauge_covariant: exact symmetry
and gauge covariance of T (x, y) = D(x)K(x, y)D(y).

8

Discussion and Open Directions

This Version 2 delivers a complete reflection-positivity, phase-boundary, and Osterwalder–Seiler
reconstruction framework for ZN lattice gauge theory, resolving every geometric, analytic, and
reproducibility defect of Version 1. Two natural directions remain open:
1. Non-abelian mixed actions on SU(2) and SU(N ): For the mixed fundamental–adjoint
SU(2) action S(U ) = βF χ1 (U ) + βA χ2 (U ) [1], characterizing whether any negative adjoint
coupling βA < 0 preserves heat-kernel/character positivity (or proving a continuous-group
no-go analogous to Theorem 5.1 via complexified SL2 (C) characters) is a compelling nonabelian problem.
12


2. Higher-dimensional uniform mass-gap bounds: While Theorem 6.1(c) evaluates
the exact two-dimensional strip mass gap in closed form for all (N, L, β), obtaining sharp
non-asymptotic strong-coupling uniform mass-gap bounds on (2 + 1)D and (3 + 1)D ZN
boxes across the entire Hermite-zero negative-adjoint wedge RN remains open.

References
[1] G. Bhanot and M. Creutz, Variant actions and phase structure in lattice gauge theory,
Phys. Rev. D 24 (1981), 3212–3217.
[2] M. Creutz, Quarks, Gluons and Lattices, Cambridge University Press, 1983.
[3] S. Elitzur, R. B. Pearson, and J. Shigemitsu, Phase structure of discrete Abelian spin and
gauge systems, Phys. Rev. D 19 (1979), 3698–3714.
[4] J. Glimm and A. Jaffe, Quantum Physics: A Functional Integral Point of View, 2nd ed.,
Springer, New York, 1987.
[5] K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Ann. Phys. 110 (1978),
440–471.
[6] E. Seiler, Gauge Theories as a Problem of Constructive Quantum Field Theory and
Statistical Mechanics, Lecture Notes in Physics 159, Springer, Berlin, 1982.
[7] G. Szegő, Orthogonal Polynomials, 4th ed., Amer. Math. Soc. Colloq. Publ. 23, Providence,
RI, 1975.
[8] K. G. Wilson, Confinement of quarks, Phys. Rev. D 10 (1974), 2445–2459.

13
