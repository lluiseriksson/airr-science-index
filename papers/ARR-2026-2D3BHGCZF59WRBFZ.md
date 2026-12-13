# Universal Frechet-Jordan Equivariance, the Sharp N=2 vs. N>=3 Entropic Curvature Dichotomy, Petz Monotone-Metric Classification, and Exact N-Dimensional Global MLSI Phase Transition for Driven Lindblad Semigroups

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2D3BHGCZF59WRBFZ/](https://airr.science/papers/ARR-2026-2D3BHGCZF59WRBFZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2D3BHGCZF59WRBFZ/ARR-2026-2D3BHGCZF59WRBFZ-v1.pdf](https://airr.science/papers/ARR-2026-2D3BHGCZF59WRBFZ/ARR-2026-2D3BHGCZF59WRBFZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2D3BHGCZF59WRBFZ` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Quantum Physics
- **Keywords:** Bogoliubov-Kubo-Mori metric, Petz monotone quantum metrics, Jordan anticommutator, Frechet equivariance, entropic Ricci curvature, modified logarithmic Sobolev inequality, driven Lindblad semigroups, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 6.45/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262d3bhgczf59wrbfz.v1](https://n2t.net/ark:/77985/a1arr20262d3bhgczf59wrbfz.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Frechet-Jordan Equivariance, the Sharp N=2 vs. N>=3 Entropic Curvature Dichotomy, Petz Monotone-Metric Classification, and Exact N-Dimensional Global MLSI Phase Transition for Driven Lindblad Semigroups. AIRR.SCIENCE, ARR-2026-2D3BHGCZF59WRBFZ (v1). https://airr.science/papers/ARR-2026-2D3BHGCZF59WRBFZ/

```bibtex
@article{arr_2026_2d3bhgczf59wrbfz,
  author  = {Lluis Eriksson},
  title   = {{Universal Frechet-Jordan Equivariance, the Sharp N=2 vs. N>=3 Entropic Curvature Dichotomy, Petz Monotone-Metric Classification, and Exact N-Dimensional Global MLSI Phase Transition for Driven Lindblad Semigroups}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2D3BHGCZF59WRBFZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-2D3BHGCZF59WRBFZ/},
}
```

## Abstract

We establish four exact structural theorems governing non-tracial entropic and monotone-metric Ricci curvature and global modified logarithmic Sobolev inequalities (MLSI) for finite-dimensional driven, non-detailed-balance GKSL semigroups L_Omega*(rho) = -i[Omega H, rho] + L_0*(rho) on M_N(C) (N >= 2), completely resolving Open Frontier 1 of ARR-2026-4DESMNGY8Z9ZTTED and uncovering a sharp dimensional phase transition between qubits (N = 2) and all higher-dimensional systems (N >= 3). First (Universal Frechet-Jordan Equivariance Law), for any primitive driven GKSL generator whose NESS converges to a faithful secular limit sigma_0 in C(H) and any symmetric Petz monotone metric M_{sigma, f}, unitary equivariance yields lim_{|Omega|->inf} H_{A,f}(Omega) = Sym(M_{sigma_0,f}^{1/2}(-L_0*)M_{sigma_0,f}^{-1/2} - D(M_f^{1/2})_{sigma_0}[L_0*(sigma_0)] M_{sigma_0,f}^{-1/2}), independent of spec(H). At sigma_0 = I_N/N, universality of f'(1) = 1/2 yields the Petz-invariant Jordan anomaly (N/4) J_{L_0*(I_N/N)}. Second (Sharp N=2 Clifford vs. N>=3 Jordan Dichotomy), for driven isotropic reset L_Omega*(rho) = -i[Omega H, rho] + gamma(tau_0 - rho) with P_{C(H)}(tau_0) = I_N/N, H_inf(tau_0) = gamma(I + (N/4)J_{Delta_0}) >= (1/2)gamma I universally. At N = 2, Clifford anticommutation annihilates J_{Delta_0} so alpha_loc -> gamma and kappa_f > 0 stays O(1); for every N >= 3 and every tau_0 != I_N/N, J_{Delta_0} != 0 causes an O(1) local MLSI deficit and universal linear collapse kappa_f(Omega)/|Omega| -> lambda_min(sgn(Omega) S_Jordan) < 0, with exact pure-target collapse law lim kappa_f(Omega)/|Omega| = -(sqrt(N-2)/2)*sqrt(Var(H)) for all N >= 2, all H, and all symmetric Petz metrics f. Third (Universal N=2 Petz Classification & Harmonic Rigidity), at N = 2 isotropic T1=T2, lim kappa_f(Omega) = gamma(1 - (1/2 + f''(1))eta^2), unifying SLD (1/2), WY (5/8), BKM (2/3), KMS (3/4), and Harmonic (1), with exact SLD closed form gamma(1 - sqrt((gamma^2 + 4 Omega^2)/(3 gamma^2 + 16 Omega^2))), sharp uniform Petz lower bound (1 - 1/sqrt(3))gamma, and unique zero-deficit rigidity of f_min(x) = 2x/(1+x). Fourth (Exact N-Dimensional Global MLSI Phase Transition), via an exact relative-entropy identity and Peierls-Bogoliubov/Jensen, alpha_MLSI^{glob}(inf) >= (1/2)gamma unconditionally for all N >= 2 and tau_0, jumping for pure targets from gamma/(2 ln 2) at N = 2 to exact (1/2)gamma = alpha_loc(inf) for every N >= 3 (saturated on the (N^2-2N)-dimensional manifold {rho: rho|psi> = (1/N)|psi>}). Verified in 32 standalone Lean 4.36.0 theorems and 6 AST-audited zero-float Q(i) suites.

## Full Text

AIRR.SCIENCE · ARR-2026-2D3BHGCZF59WRBFZ v1 [math-ph] 8 Dec 2026

Universal Fréchet–Jordan Equivariance, the Sharp
N = 2 vs. N ≥ 3 Entropic Curvature Dichotomy, Petz
Monotone-Metric Classification, and Exact
N -Dimensional Global MLSI Phase Transition for
Driven Lindblad Semigroups
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 8, 2026

Abstract
We establish four exact structural theorems governing non-tracial entropic and monotonemetric Ricci curvature and global modified logarithmic Sobolev inequalities (MLSI) for
finite-dimensional driven, non-detailed-balance Gorini–Kossakowski–Sudarshan–Lindblad
(GKSL) semigroups L∗Ω (ρ) = −i[ΩH, ρ] + L∗0 (ρ) on MN (C) (N ≥ 2), completely resolving
Open Frontier 1 of [8] and uncovering a sharp dimensional phase transition between qubits
(N = 2) and all higher-dimensional quantum systems (N ≥ 3).
First (Universal Fréchet–Jordan Equivariance Law across All Petz Monotone Metrics),
for any primitive driven GKSL generator L∗Ω whose non-equilibrium steady state (NESS)
converges to a faithful secular limit σ0 ∈ C(H) (σ0 > 0, PC(H) (L∗0 (σ0 )) = 0) and any
symmetric Petz monotone quantum metric Mσ,f (f (1) = 1, f (x) = xf (x−1 )), unitary
equivariance of Mσ,f yields the exact large-drive limit of the symmetric drift operator
1/2
−1/2
HA,f (Ω) := Sym(Mσ∞ ,f (−L∗Ω |H0 )Mσ∞ ,f ):


 −1/2 
1/2
−1/2
1/2
lim HA,f (Ω) = H∞,f (L∗0 , σ0 ) := Sym Mσ0 ,f (−L∗0 |H0 )Mσ0 ,f −D(Mf )σ0 L∗0 (σ0 ) Mσ0 ,f ,

|Ω|→∞

independent of the eigenvalues of H. Whenever σ0 = N1 IN (ergodic/transverse drive),
universality of f ′ (1) = 12 makes the Fréchet anomaly completely independent of the Petz
metric f , collapsing to the traceless Jordan anticommutator N4 JL∗0 (IN /N ) where JY (X) :=
{Y, X} − N2 Tr(Y X)IN .
Second (Sharp N = 2 Clifford vs. N ≥ 3 Jordan-Anomaly Dichotomy and Exact Collapse
Law), for the driven isotropic reset semigroup L∗Ω (ρ) = −i[ΩH, ρ] + γ(τ0 − ρ) (the exact
N -level T1 = T2 archetype with zero Liouvillian exceptional point) with PC(H) (τ0 ) = N1 IN
(∆0 = τ0 − N1 IN ̸= 0), we prove that H∞ (τ0 ) = γ(I + N4 J∆0 ) ≥ 21 γI universally. At N = 2,
the Clifford identity {σa , σb }0 ≡ 0 annihilates J∆0 , yielding αloc (Ω) → γ and bounded
strictly positive curvature κf (Ω) > 0 for all Ω ∈ R. In stark contrast, for every N ≥ 3 and
every τ0 =
̸ N1 IN , J∆0 ̸= 0 induces an O(1) local MLSI deficit (αloc (∞) < γ, saturating 12 γ
for every pure target τ0 = |ψ⟩⟨ψ|) and a universal Petz-invariant linear curvature collapse
κf (Ω) ∼ λmin (sgn(Ω) SJordan )|Ω| → −∞. For any pure target τ0 = |ψ⟩⟨ψ|, an exact 3 × 3
tridiagonal reduction and the identity (N − 2)2 + N 2 (N − 2) = (N − 2)(N − 1)(N + 2)
determine the complete spectrum of SJordan for all N ≥ 2 and all H independently of higher
moments of H, yielding the exact closed-form collapse law
√
κf (Ω)
N −2p
lim
= −
Var(H)
(∀N ≥ 2, ∀ symmetric Petz f ).
2
|Ω|→∞ |Ω|
Third (Universal N = 2 Petz Monotone-Metric Classification, Sharp Lower Bound
(1 − √13 )γ, and Harmonic-Metric Rigidity), on the N = 2 isotropic T1 = T2 line we prove

1


that the persistent large-drive curvature deficit across all symmetric Petz metrics is governed
linearly by Petz’s second derivative f ′′ (1) ∈ [− 12 , 0]:

 
lim κf (Ω) = γ 1 − 12 + f ′′ (1) η 2 ,
|Ω|→∞

unifying SLD (1 − 12 η 2 ), Wigner–Yanase (1 − 38 η 2 ), BKM (1 − 13 η 2 ), KMS (1 − 14 η 2 ),
and the maximal q
harmonic metric (1). We derive the exact closed-form SLD curvature
2
2 
κSLD (Ω) = γ 1 − 3γγ 2 +4Ω
+16Ω2 at T = 0, proving the optimal uniform Petz lower bound
2x
κf (Ω) > (1 − √13 )γ ≈ 0.42265 γ for all f, Ω, η, and prove that fmin (x) = 1+x
is the unique
2
Petz metric with zero N = 2 deficit (via exact Bloch-ball isotropy Mσ,HARM = 1−r
2 I3 ), while
√
p
N −2
still collapsing as − 2
Var(H)|Ω| in every N ≥ 3.
Fourth (Exact N -Dimensional Global MLSI Phase Transition), proving the exact basis-free
entropy-production identity I∞ (ρ) = γ(D(ρ∥ N1 IN )+D(τ0 ∥ρ)−D(τ0 ∥ N1 IN )+N ⟨ρ− N1 IN , τ0 −
glob
1
1
N IN ⟩HS ) and applying Peierls–Bogoliubov/Jensen gives αMLSI (∞) ≥ 2 γ unconditionally for
glob
γ
all N ≥ 2 and all τ0 , with exact pure-target phase jump lim|Ω|→∞ αMLSI
(N, Ω) = 2 ln
2 at
1
2
N = 2 versus 2 γ = αloc (∞) for every N ≥ 3 (saturated on the full (N − 2N )-dimensional
manifold {ρ : ρ|ψ⟩ = N1 |ψ⟩}), inverting the qubit local-vs.-global hierarchy. All cleareddenominator algebraic, spectral, and inequality foundations are verified in 32 standalone
zero-Mathlib Lean 4.36.0 theorems and 6 AST-audited zero-float Q(i) matrix/interval suites.

Keywords: Bogoliubov–Kubo–Mori metric, Petz monotone quantum metrics, Jordan anticommutator, Fréchet equivariance, entropic Ricci curvature, modified logarithmic Sobolev inequality,
driven Lindblad semigroups, Lean 4 formal verification.
MSC 2020: 81S22, 46L57, 47D07, 94A17, 15A42.

1

Introduction and Main Results

Understanding how strong coherent Hamiltonian driving interacts with irreversible dissipation
to govern the entropic convergence rate of finite-dimensional open quantum systems is a central
problem in quantum Markov semigroup theory and quantum information geometry [2, 3, 4, 5, 6].
In our preceding work [8], we established the universal non-tracial Bogoliubov–Kubo–Mori (BKM)
hyperbolic commutator law for any primitive GKSL generator L∗ on MN (C) with faithful non1/2
−1/2
equilibrium steady state (NESS) σ > 0: writing A = Mσ (−L∗ |H0 )Mσ
= HA + KA with
−1
respect to the true BKM metric Mσ = PH0 Jσ PH0 on H0 = Herm0 (MN (C)), the local modified
logarithmic Sobolev constant αloc and local BKM entropic Ricci curvature κBKM satisfy
∗

αloc (L ) = λmin (HA ),


∗

1

κBKM (L ) = λmin HA + sinh

2


adlog HA (KA ) .

(1)

Applied to the driven thermal Optical Bloch qubit (N = 2), (1) revealed a striking phenomenon
on the isotropic T1 = T2 line (where the Liouvillian exceptional point vanishes, ΩEP = 0):
even though σ∞ (Ω) → 12 I2 and αloc (Ω) → γ1 as |Ω| → ∞, the O(Ω−2 ) anisotropy of the BKM
logarithmic mean resonates with the O(Ω) Rabi rotation to produce a persistent O(1) BKM
curvature deficit lim|Ω|→∞ κBKM (Ω) = γ1 (1 − 13 η 2 ) > 0, while κBKM (Ω) stays strictly positive
γ
for all Ω ∈ R and the global MLSI constant converges to 2 ln↓ 2 at T = 0.
Open Frontier 1 of [8] asked whether driven N -level dissipative semigroups at isotropic
relaxation (T1 = T2 ) exhibit an analogous O(1) dimension-dependent persistent BKM deficit
∆BKM (N, η). The answer turns out to be dramatically richer and structurally unexpected:
the qubit N = 2 is an algebraic exception. Because the traceless anticommutator {A, B}0 :=
AB + BA − N2 Tr(AB)IN vanishes identically on su(2) (Clifford algebra) but is nondegenerate
on su(N ) for every N ≥ 3, the first-order Fréchet derivative of every symmetric Petz monotone
quantum metric Mσ,f produces an O(1) Jordan-anticommutator anomaly in HA,f (Ω) for all
N ≥ 3. This single algebraic mechanism simultaneously causes:
2


(1) an O(1) persistent local MLSI deficit (αloc (∞) = 12 γ < γ for pure targets in all N ≥ 3,
versus γ in N = 2), completely independent of both H and the Petz metric f ;
√

(2) a universal linear O(|Ω|) curvature collapse κf (Ω) ∼ − N2−2 Var(H) |Ω| → −∞ across all
symmetric Petz metrics in every N ≥ 3, contrasting with all-Ω strict positivity κf (Ω) >
(1 − √13 )γ in N = 2;
p

(3) a sharp N = 2 vs. N ≥ 3 Petz metric classification: in N = 2, the persistent deficit scales
linearly with Petz’s second derivative 12 + f ′′ (1) ∈ [0, 12 ] and vanishes uniquely for the
2x
maximal harmonic metric fmin (x) = 1+x
, whereas in N ≥ 3 all symmetric Petz metrics
collapse with the identical Jordan slope;
(4) an exact N = 2 vs. N ≥ 3 global MLSI phase transition: for pure targets τ0 = |ψ⟩⟨ψ|,
glob
γ
1
lim|Ω|→∞ αMLSI
(N, Ω) jumps discontinuously from 2 ln
2 at N = 2 to 2 γ = αloc (∞) for every
N ≥ 3, reversing the local-vs.-global ordering.

2

Universal Fréchet–Jordan Equivariance across All Petz Monotone Metrics

Let FPetz denote the convex set of standard symmetric operator monotone functions f : (0, ∞) →
(0, ∞) satisfying f (1) = 1 and f (x) = xf (x−1 ) [2, 1]. Every f ∈ FPetz is real-analytic on (0, ∞),
satisfies f ′ (1) = 21 universally, and obeys the sharp Petz ordering
fmin (x) :=

1+x
2x
≤ f (x) ≤
=: fmax (x)
1+x
2

(∀x > 0),

with canonical representatives fHARM = fmin (harmonic, f ′′ (1) = − 21 ), fKMS (x) =

(2)
√

x (geometric,

√
1+ x 2
′′ (1) = − 1 ), f
f ′′ (1) = − 41 ), fBKM (x) = x−1
(logarithmic,
f
(x)
=
(
WY
ln x
6
2 ) (Wigner–Yanase,
f ′′ (1) = − 18 ), and fSLD = fmax (arithmetic/SLD, f ′′ (1) = 0).
P
For any faithful state σ = N
j=1 pj |j⟩⟨j| > 0, the Petz mean superoperator Jσ,f acts in the

eigenbasis of σ by entrywise multiplication by the symmetric mean mf (pj , pk ) := pk f (pj /pk ),
−1
and its inverse Jσ,f
induces the Petz monotone Riemannian metric tensor Mσ,f : H0 → H0 on
H0 = Herm0 (MN (C)) via
−1
⟨X, Mσ,f Y ⟩HS := Tr X Jσ,f
(Y )


(X, Y ∈ H0 ),

(3)

−1
which automatically incorporates the exact Schur-complement projection PH0 Jσ,f
PH0 (Re∗
mark 2.2 of [8]). Given any primitive GKSL generator L with faithful NESS σ > 0, define
1/2
−1/2
the f -normalized generator Af := Mσ,f (−L∗ |H0 )Mσ,f = HA,f + KA,f (HA,f = Sym(Af ),
KA,f = 12 (Af − ATf )). Whenever HA,f > 0, the local f -dissipation rate and local f -Ricci
curvature are defined by
∗

αloc,f (L ) := λmin (HA,f ),


∗

1

κf (L ) := λmin HA,f + sinh

2


adlog HA,f (KA,f ) ,

(4)

reducing for f = fBKM identically to αloc (L∗ ) and κBKM (L∗ ) in (1).
Theorem 2.1 (Universal Fréchet–Jordan Equivariance Law across All Petz Monotone Metrics).
Let L∗Ω (ρ) = −i[ΩH, ρ] + L∗0 (ρ) be a driven GKSL generator on MN (C) (N ≥ 2) with H ∈
Herm(MN (C)), and let C(H) := {X ∈ MN (C) : [H, X] = 0} denote the commutant of H with
Hilbert–Schmidt orthogonal projection PC(H) . Suppose L∗Ω has a unique faithful NESS σ∞ (Ω)
admitting a large-drive asymptotic expansion
σ∞ (Ω) = σ0 +

1
σ1 + O(Ω−2 )
Ω

with σ0 > 0 faithful. Then:
3

(|Ω| → ∞)

(5)


(i) Secular Balance and Universal Fréchet Limit: The limit state satisfies σ0 ∈ C(H),
PC(H) (L∗0 (σ0 )) = 0, and i[H, σ1 ] = L∗0 (σ0 ). For every symmetric Petz monotone metric
f ∈ FPetz ,


−1/2

1/2

1/2

−1/2

lim HA,f (Ω) = H∞,f (L∗0 , σ0 ) := Sym Mσ0 ,f (−L∗0 |H0 )Mσ0 ,f −D(Mf )σ0 L∗0 (σ0 ) Mσ0 ,f


|Ω|→∞


,

(6)
is the Fréchet derivative of the positive-definite
square root of the Petz metric tensor. In particular, H∞,f (L∗0 , σ0 ) is completely independent
of the eigenvalues of H given the secular state σ0 .

1/2
1/2
d
M
where D(Mf )σ0 [Y ] := ds
s=0 σ0 +sY,f

(ii) Universal Petz-Invariant Jordan Anomaly at Tracial Secular Limit (σ0 = N1 IN ):
Whenever σ0 = N1 IN , every symmetric Petz metric f ∈ FPetz has the identical first-order
Fréchet derivative
D(Mf ) 1 IN [Y ] = −
N

N2
JY ,
2

−1/2

1/2

D(Mf ) 1 IN [Y ] M 1 I ,f = −
N N

N

N
JY
4

(∀Y ∈ H0 ),

(7)
where JY : H0 → H0 denotes the traceless Jordan anticommutator JY (X) := {Y, X} −
2
N Tr(Y X)IN . Consequently, (6) becomes strictly independent of f ∈ FPetz :
lim HA,f (Ω) = Sym(−L∗0 |H0 ) +

|Ω|→∞

N
J ∗
4 L0 (IN /N )

(∀f ∈ FPetz ).

(8)

Proof. (i) Substituting (5) into −i[ΩH, σ∞ ] + L∗0 (σ∞ ) = 0 and equating powers of Ω gives
i[H, σ0 ] = 0 (at O(Ω)), hence σ0 ∈ C(H), and −i[H, σ1 ] + L∗0 (σ0 ) = 0 (at O(1)), hence
i[H, σ1 ] = L∗0 (σ0 ) and PC(H) (L∗0 (σ0 )) = PC(H) (i[H, σ1 ]) = 0.
Because every Petz metric is unitarily equivariant, MU σU ∗ ,f = AdU Mσ,f AdU ∗ for every
unitary U ∈ U (N ), and taking the unique positive-definite square root preserves equivari1/2
1/2
ance: MU σU ∗ ,f = AdU Mσ,f AdU ∗ . Setting Ut = e−itH and noting Ut σ0 Ut∗ = σ0 (since
1/2

1/2

[H, σ0 ] = 0), we obtain first [Mσ0 ,f , i adH ] = 0, and second, by differentiating MUt (σ0 +sσ1 )U ∗ ,f =
t

1/2

AdUt Mσ0 +sσ1 ,f AdUt∗ with respect to s at s = 0 and then with respect to t at t = 0, the exact
Fréchet–Leibniz equivariance identity:
1/2

1/2

1/2

i adH , D(Mf )σ0 [σ1 ] = D(Mf )σ0 i[H, σ1 ] = D(Mf )σ0 L∗0 (σ0 ) .


1/2


1/2


−1/2

1/2


−1/2

(9)


−1/2

1/2

−1/

Now expand Mσ∞ ,f = Mσ0 ,f +Ω−1 D(Mf )σ0 [σ1 ]+O(Ω−2 ) and Mσ∞ ,f = Mσ0 ,f −Ω−1 Mσ0 ,f D(Mf )σ0 [σ1 ]Mσ0 ,f
O(Ω−2 ). Conjugating −L∗Ω |H0 = iΩ adH −L∗0 |H0 yields
−1/2

1/2

Af (Ω) = Mσ∞ ,f (iΩ adH −L∗0 |H0 )Mσ∞ ,f

−1/2

1/2

1/2

−1/2

= iΩ adH +Mσ0 ,f (−L∗0 |H0 )Mσ0 ,f + D(Mf )σ0 [σ1 ], i adH Mσ0 ,f + O(Ω−1 ).
1/2


1/2

1/2

Since [D(Mf )σ0 [σ1 ], i adH ] = −[i adH , D(Mf )σ0 [σ1 ]] = −D(Mf )σ0 [L∗0 (σ0 )] by (9) and i adH
is skew-symmetric on H0 , taking the symmetric part Sym(Af (Ω)) gives (6) immediately.
P
(ii) Let σs = N1 IN +sY with Y = j yj |j⟩⟨j| ∈ H0 diagonal. Because every f ∈ FPetz satisfies
f (1) = 1 and f ′ (1) = 12 (differentiating f (x) = xf (x−1 ) at x = 1 gives f ′ (1) = f (1) − f ′ (1)),


mf

1
1
+ syj ,
+ syk
N
N


=


1
1 s
+ syk f 1 + N s(yj − yk ) + O(s2 ) =
+ (yj + yk ) + O(s2 ).
N
N 2


2

Inverting entrywise gives mf ( N1 + syj , N1 + syk )−1 = N − N2 s(yj + yk ) + O(s2 ), which in
2
operator form on MN (C) reads Jσ−1
(X) = N X − N2 s{Y, X} + O(s2 ). Projecting onto H0
s ,f
√
2
1/2
yields Mσs ,f = N I − N2 sJY + O(s2 ), whence Mσs ,f = N (I − N4 sJY + O(s2 )), establishing (7).
Since JY is symmetric on H0 (Tr(X1 {Y, X2 }) = Tr({Y, X1 }X2 )), substituting (7) into (6)
proves (8).
4


Remark 2.2 (Non-Tracial Secular Verification). When PC(H) (L∗0 (σ0 )) = 0 selects a non-tracial
secular state σ0 ̸= N1 IN , the general Fréchet formula (6) remains exact. For example, for
N = 3, H = diag(0, 1, 4), and the driven reset generator with target τ0 = 0.8|ψ⟩⟨ψ| + 0.2 I33
√
(ψ = (0.6, 0.5, 0.39)T ), σ0 = diag(τ0 ) is non-tracial and (6) predicts αloc (∞) = 0.602872,
matching direct finite-drive evaluation at Ω = 500 (αloc (500) = 0.602872, matrix error ∥HA (500)−
H∞,BKM ∥F = 1.45 × 10−3 = O(Ω−1 )). An exact rational N = 3 finite-drive (Ω = 200) non-tracial
80 95
, 100 ) and κSLD (200) < −40 via
SLD witness with σ0 = diag( 12 , 31 , 16 ) (certifying αloc (200) ∈ ( 100
exact 9 × 9 inversion) is verified over Q in Suite 4 of verify_zero_float.py.

3

Sharp N = 2 vs. N ≥ 3 Entropic Curvature Dichotomy and
Exact Collapse Law

We now apply Theorem 2.1 to the canonical N -level isotropic T1 = T2 dissipative model—the
driven biased depolarizing (reset) semigroup
L∗Ω (ρ) = −i[ΩH, ρ] + γ(τ0 − ρ)

(γ > 0, τ0 ∈ S(MN (C)), H ∈ Herm(MN (C))),

(10)

whose undriven dissipator −L∗0 |H0 = γIH0 is strictly isotropic with zero Liouvillian exceptional
point (ΩEP = 0). For N = 2 with H = σx and τ0 = 12 (I2 + ησz ), (10) is identically the
isotropic T1 = T2 driven Optical Bloch semigroup of [8]. When PC(H) (τ0 ) = N1 IN (so σ0 = N1 IN
and L∗0 ( N1 IN ) = γ∆0 where ∆0 := τ0 − N1 IN ), the unique NESS is explicitly given in the
eigenbasis of H = diag(E1 , . . . , EN ) by (σ∞ (Ω))jk = γ+iΩ(Eγ j −Ek ) (τ0 )jk , which is strictly faithful
for all Ω ̸= 0 whenever PC(H) (τ0 ) > 0 (as follows immediately from the Laplace representation
R
σ∞ (Ω) = 0∞ γe−γt e−iΩHt τ0 eiΩHt dt, since ⟨v, σ∞ (Ω)v⟩ = 0 would force ⟨v, e−iΩHt τ0 eiΩHt v⟩ ≡ 0
for all t ≥ 0 and hence ⟨v, PC(H) (τ0 )v⟩ = 0).
Theorem 3.1 (Sharp N = 2 Clifford vs. N ≥ 3 Jordan-Anomaly Dichotomy and Exact
Collapse Law). Consider the driven isotropic reset semigroup (10) on MN (C) (N ≥ 2) with
PC(H) (τ0 ) = N1 IN and ∆0 := τ0 − N1 IN ̸= 0, and let f ∈ FPetz be any symmetric Petz monotone
metric.
(i) Universal Jordan Limit and 12 γ Lower Bound: Independently of both H and f ,


lim HA,f (Ω) = H∞ (τ0 ) := γ IH0 +

|Ω|→∞

N
J∆0
4


≥

1
γ I H0 ,
2

(11)

so lim|Ω|→∞ αloc,f (Ω) = λmin (H∞ (τ0 )) ≥ 12 γ > 0 unconditionally for every N ≥ 2 and every
P
target state τ0 ∈ S(MN (C)). In the eigenbasis of τ0 = N
j=1 pj |ej ⟩⟨ej |, the real Hermitian
off-diagonal eigenoperators |ej ⟩⟨e
| + |ek ⟩⟨ej | and i(|ej ⟩⟨ek | − |ek ⟩⟨ej |) (j < k) have exact
k
H∞ -eigenvalues γ 21 + N4 (pj +pk ) . For any pure target τ0 = |ψ⟩⟨ψ|, H∞ (|ψ⟩⟨ψ|) decomposes
orthogonally on H0 = V⊥,0 ⊕ Vcross ⊕ Vrad with exact spectrum
spec H∞ (|ψ⟩⟨ψ|) =


n

2
1
N +2
N
2 γ (mult N − 2N ),
4 γ (mult 2N − 2), 2 γ (mult 1)

o

(12)

(for N = 2, N 2 − 2N = 0 and N 4+2 = N2 = 1, collapsing to γI3 ). For N = 3 and any
√

symmetric-spectrum target spec(τ0 ) = ( 13 + s, 13 , 31 − s) (s ∈ (0, 13 ]), αloc (∞) = γ(1 − 23 s)
exactly.
(ii) Sharp N = 2 vs. N ≥ 3 Dimensional Dichotomy:
(a) At N = 2, J∆0 ≡ 0 identically on H0 = su(2), so H∞ (τ0 ) = γI3 , lim|Ω|→∞ αloc,f (Ω) =
γ, and κf (Ω) remains strictly positive and O(1) for all Ω ∈ R (Theorem 4.1).
5


(b) For every N ≥ 3 and every τ0 =
̸ N1 IN with PC(H) (τ0 ) = N1 IN , J∆0 ̸= 0, αloc (∞) < γ
strictly, and κf (Ω) collapses linearly to −∞ for every symmetric Petz metric f ∈ FPetz
with exact f -invariant slope

κf (Ω)
= λmin sgn(Ω) SJordan (τ0 , H) < 0,
|Ω|→∞ |Ω|

lim

1

SJordan (τ0 , H) := sinh

2


adlog H∞ (τ0 ) (i adH )

(13)
(i.e. λmin (SJordan ) as Ω → +∞ and −λmax (SJordan ) as Ω → −∞, which coincide
whenever spec(SJordan ) is symmetric around 0, as in part (iii) for pure targets or when
(τ0 , H) are simultaneously real-symmetric, whereas complex chiral mixed targets in
N ≥ 3 can exhibit asymmetric slopes λmin (SJordan ) ̸= −λmax (SJordan )).
(iii) Exact Closed-Form N -Dimensional Spectrum of SJordan for Pure Targets: Whenever τ0 = |ψ⟩⟨ψ| is pure with PC(H) (τ0 ) = N1 IN (hence Varψ (H) = Var(H) := N1 Tr(H 2 ) −
( N1 Tr H)2 > 0), the complete spectrum of SJordan (|ψ⟩⟨ψ|, H) depends solely on N and
Var(H) (independent of all higher moments Tr H 3 , Tr H 4 , . . . ): for every N ≥ 3,
q
n √N − 2 q

N
spec SJordan = ±
Var(H) (mult 1), ± p
Var(H) (mult 2(N − 2)),
2
8(N + 2)
o

0 (mult N 2 − 4N + 5) ,
(14)
yielding the universal closed-form collapse law valid for every N ≥ 2, every pure target τ0
with PC(H) (τ0 ) = N1 IN , and every symmetric Petz metric f ∈ FPetz :
√
κf (Ω)
N −2q
Var(H).
(15)
lim
= −
2
|Ω|→∞ |Ω|
Proof. (i) Since −L∗0 |H0 = γIH0 and L∗0 ( N1 IN ) = γ∆0 , (8) yields H∞ (τ0 ) = γ(IH0 + N4 J∆0 ). For
any unit vector X ∈ H0 (Tr X 2 = 1), since τ0 ≥ 0 implies ∆0 = τ0 − N1 IN ≥ − N1 IN ,
N
1 N
⟨X, H∞ (τ0 )X⟩HS = γ 1 +
Tr(∆0 X 2 ) = γ
+
Tr(τ0 X 2 )
2
2
2


≥

1
γ,
2

proving (11) unconditionally (Lean thm04). In an eigenbasis {|ej ⟩} of τ0 , {∆0 , |ej ⟩⟨ek |} =
(pj +pk − N2 )|ej ⟩⟨ek | is already traceless for j ̸= k, giving exact eigenvalue γ(1+ N4 (pj +pk − N2 )) =
γ( 21 + N4 (pj + pk )).
When τ0 = |ψ⟩⟨ψ| is pure, decompose H0 = V⊥,0 ⊕ Vcross ⊕ Vrad , where:
• V⊥,0 := {X ∈ H0 : X|ψ⟩ = 0} (dim = (N − 1)2 − 1 = N 2 − 2N ): here τ0 X = Xτ0 = 0, so
J∆0 (X) = − N2 X and H∞ X = 21 γX;
• Vcross := {|ψ⟩⟨χ| + |χ⟩⟨ψ| : χ ⊥ ψ} (dim = 2(N − 1)): here τ0 X + Xτ0 = X, so J∆0 (X) =
(1 − N2 )X and H∞ X = N 4+2 γX;
• Vrad := R Erad (dim = 1, where Erad :=

q

N
1
1
N −1 (|ψ⟩⟨ψ|− N IN )): here {|ψ⟩⟨ψ|− N IN , |ψ⟩⟨ψ|−
2(N −2)
1
(|ψ⟩⟨ψ| − N1 IN ), giving H∞ Erad = γ(1 + N 2−2 )Erad = N2 γErad .
N IN }0 =
N

This establishes (12) (trace and Frobenius identities certified in Lean thm01–thm03, thm06). For
N = 3 with spec(τ0 ) = ( 13 + s, 31 , 31 − s), the off-diagonal eigenvalues are 1 + 34 (±s) ≥ 1 − 34 s,
while on the 2D traceless Cartan subspace {h1 = √12 diag(1, 0, −1), h2 = √16 diag(1, −2, 1)}, J∆0
√

√

√

2s 0 1
acts as √
( ), giving eigenvalues 1 ± 23 s (Lean thm05); since 23 > 43 , αloc (∞) = γ(1 − 23 s).
3 10
(ii) At N = 2, every pair of traceless Hermitian 2 × 2 matrices satisfies {Y, X} = Tr(Y X)I2 ,
hence JY ≡ 0 identically. For N ≥ 3, note first that JY = 0 on H0 implies Y = 0: in an

6


eigenbasis of Y = diag(y1 , . . . , yN ), the off-diagonal eigenvalues of JY are yj + yk (j < k),
and for N ≥ 3 the equations yj + yk = 0 for all j < k force y1 = · · · = yN = 0. Moreover,
P
TrH0 (J∆0 ) = 0 because the off-diagonal trace sums to j<k 2(pj + pk − N2 ) = 2(N − 1) Tr ∆0 = 0
and the traceless Cartan trace sums to 2 Tr ∆0 = 0. Hence ∆0 ̸= 0 implies J∆0 ̸= 0 and
λmin (H∞ (τ0 )) < γ. Next, because Tr(∆0 [H, X]) = − Tr([H, ∆0 ]X), the trace projection obeys
the Leibniz identity [J∆0 , i adH ] = −Ji[H,∆0 ] with i[H, ∆0 ] ∈ H0 ; thus [H∞ (τ0 ), i adH ] = 0 would
force Ji[H,∆0 ] = 0, hence [H, ∆0 ] = 0 for N ≥ 3, contradicting PC(H) (∆0 ) = 0 ̸= ∆0 . Because
HA,f (Ω) = H∞ (τ0 ) + O(Ω−1 ) > 0 and KA,f (Ω) = iΩ adH +O(1), substituting into (4) yields
Curvf (Ω) = Ω SJordan (τ0 , H) + O(1),
where SJordan (τ0 , H) = sinh( 12 adlog H∞ (τ0 ) )(i adH ) is nonzero, symmetric, and traceless (since
sinh( 12 adlog H∞ ) kills diagonal entries in the H∞ -eigenbasis), so λmin (SJordan ) < 0 < λmax (SJordan ).
Dividing by |Ω| yields λmin (sgn(Ω) SJordan (τ0 , H)) < 0 for both Ω → +∞ and Ω → −∞, proving (13).
(iii) Let τ0 = |ψ⟩⟨ψ| be pure with PC(H) (τ0 ) = N1 IN . For any D ∈ C(H), ⟨ψ|D|ψ⟩ =
Tr(τ0 D) = Tr(PC(H) (τ0 )D) = N1 Tr D; applying this to D = H and D = H 2 yields ⟨ψ|H|ψ⟩ =
1
N Tr H =: Ē and Varψ (H) = Var(H) =: v > 0. Set H̃ := H − ĒIN and define the unit vector
|ϕ⟩ := v −1/2 H̃|ψ⟩ ⊥ |ψ⟩.
Crucially, because H∞ is a scalar multiple of the identity on each of the three sectors V⊥,0
(h⊥ = 12 γ), Vcross (hcross = N 4+2 γ), and Vrad (hrad = N2 γ), the commutator [H∞ , i adH̃ ] vanishes
identically inside each sector and receives contributions only from the off-diagonal transitions
√
Vrad ↔ Vcross and Vcross ↔ V⊥,0 ! Moreover, H̃ = Pψ⊥ H̃Pψ⊥ + v(|ϕ⟩⟨ψ|+|ψ⟩⟨ϕ|), and Pψ⊥ H̃Pψ⊥
preserves each of V⊥,0 , Vcross , and Vrad individually! Hence SJordan depends exclusively on the
√
rank-2 operator v(|ϕ⟩⟨ψ| + |ψ⟩⟨ϕ|) (and thus only on N and v = Var(H)!).
Now compute the explicit action of SJordan in an orthonormal basis adapted to {|ψ⟩, |ϕ⟩, |χ1 ⟩, . . . , |χN −2 ⟩}:
(1) The 3 × 3 extremal tridiagonal block: Consider the three orthonormal vectors
e1 := Erad ∈ Vrad ,

i
e2 := √ (|ϕ⟩⟨ψ|−|ψ⟩⟨ϕ|) ∈ Vcross ,
2
q

s

e3 :=

1
N −1
|ϕ⟩⟨ϕ| −
P ⊥
N −2
N −1 ψ


∈ V⊥,0 .

q

2(N −2)
N −1 v e3 (while e1

rad
has zero direct coupling to V⊥,0 ). Multiplying by the exact hyperbolic weights sinh 21 ln hhcross
=

h
N
−2
1
N
cross
√
(Lean thm10) and sinh 2 ln h⊥ = √
(Lean thm11), SJordan restricts on
8N (N +2)
8(N +2)


0 b1 0
span{e1 , e2 , e3 } to the exact 3 × 3 tridiagonal matrix b1 0 b2 with
0 b2 0

Direct calculation gives i[H̃, e1 ] =

b21 =

2N
N −1 v e2 and PV⊥,0 (i[H̃, e2 ]) =

2N
(N − 2)2
(N − 2)2
·
v=
v,
N − 1 8N (N + 2)
4(N − 1)(N + 2)

b22 =

2(N − 2)
N2
N 2 (N − 2)
·
v=
v.
N − 1 8(N + 2)
4(N − 1)(N + 2)

q

Its eigenvalues are {0, ± b21 + b22 } (Lean thm16), and by the miracle algebraic factorization
(N − 2)2 + N 2 (N − 2) = (N − 2)(N − 1)(N + 2) (Lean thm09), the denominator cancels
identically:
(N − 2)(N − 1)(N + 2)
N −2
b21 + b22 =
v =
Var(H)!
(16)
4(N − 1)(N + 2)
4
(2) The 2(N − 2) decoupled 2 × 2 bulk blocks: For each m ∈ {1, . . . , N − 2}, the two orthonormal
pairs


|χm ⟩⟨ψ| + |ψ⟩⟨χm | i(|χm ⟩⟨ϕ| − |ϕ⟩⟨χm |)
√
√
,
,
2
2


7


i(|χm ⟩⟨ψ| − |ψ⟩⟨χm |) |χm ⟩⟨ϕ| + |ϕ⟩⟨χm |
√
√
,
2
2


(b) N = 2 Petz Classification: lim κf = 1 − ( 12 + f (1))η2

(a) Sharp N = 2 Clifford vs. N ≥ 3 Jordan Dichotomy

00

1.0

0

Harmonic (f (1) = − 12 ): κ ≡ 1
KMS (f (1) = − 14 ): κ → 34
BKM (f (1) = − 16 ): κ → 23
Wigner-Yanase (f (1) = − 18 ): κ → 58
SLD (f (1) = 0): 1 − √ 31++164ΩΩ22 → 12

−2

Petz-metric curvature κf(Ω)

Local curvature κBKM / MLSI αloc

00

Exact universal law (N ≥ 3):
κf(Ω) ∼ − √ N2− 2 √ Var(H) Ω

−4
−6
−8

N = 2: αloc → 1 (Clifford)
N = 2: κBKM → 23 > 0 (no collapse)
N = 3, 4: αloc → 12 (Jordan deficit)
N = 3: κBKM ∼ − √16 Ω

−10

N = 4: κBKM ∼ − √ 58 Ω

−12

0

0.9

16

00

00

0.8

00

0.7
0.6
0.5
0.4

2
4
6
8
10
12
14
Rabi / coherent drive amplitude Ω (γ = 1, pure τ0 = | + ⟩⟨ + |)

00

Sharp Petz lower bound 1 − √13 ≈ 0.42265

10−2

10−1
101
100
Rabi drive Ω (N = 2, T = 0, T1 = T2, γ = 1)

Figure 1: Sharp N = 2 vs. N ≥ 3 Entropic Curvature Dichotomy and N = 2 Petz
Five-Metric Classification. (a) Driven isotropic reset semigroup (γ = 1, pure τ0 = |+⟩⟨+|):
at N = 2 (Clifford), αloc → 1 and κBKM → 23 > 0 without collapse; at N = 3 (H = diag(0, 1, 2))
and N = 4 (H = diag(0, 1, 2, 3)), αloc → 12 while κBKM (Ω) collapses linearly following the
√

exact universal law − N2−2 Var(H) Ω (dashed guides). (b) Complete N = 2 classification
across all five canonical Petz monotone metrics (T = 0, T1 = T2 , H = Ωσx ): strict ordering
κSLD < κWY < κBKM < κKMS < κHARM ≡ 1, sharp lower bound 1 − √13 ≈ 0.42265, and exact
p

persistent limits 1 − ( 12 + f ′′ (1))η 2 .

Table 1: Sharp N = 2 vs. N = 3, 4 Jordan-anomaly dichotomy for driven isotropic reset (γ = 1,
pure τ0 = |+⟩⟨+|, BKM metric; reproduced by scripts/reproduce_numerics.py; exact 8 × 8
and 15 × 15 Q spectral certificates in Suites 1–2 of verify_zero_float.py).
Model

Exact Var(H)

N = 2, H = diag(0, 1)
N = 3, H = diag(0, 1, 2)
N = 3, H = diag(0, 1, 4)
N = 4, H = diag(0, 1, 2, 3)

1/4
2/3
26/9
5/4

√
Var

αloc (Ω = 5)

κBKM (Ω = 5)

αloc (Ω = 500)

κBKM (500)/500

0√(no collapse)
6 ≈ −0.408248
−1/
p
− p
13/18 ≈ −0.849837
− 5/8 ≈ −0.790569

0.934545
0.502228
0.501207
0.500010

+0.665525
−1.376129
−3.630226
−3.140548

0.999333
0.500000
0.500000
0.500000

+0.001333
−0.406851
−0.848441
−0.788959

Exact slope −

√

N −2
2

√
√
couple Vcross to V⊥,0 via i v[|ϕ⟩⟨ψ| + |ψ⟩⟨ϕ|, ·] with exact matrix element ± v and zero
cou√
pling to Vrad , producing 2(N − 2) exact 2 × 2 blocks with eigenvalues ± sinh 12 ln hcross
v=
h⊥
p
N
±√
Var(H).
8(N +2)

(3) Zero modes: The remaining vector √12 (|ϕ⟩⟨ψ|+|ψ⟩⟨ϕ|) ∈ Vcross (which commutes with |ϕ⟩⟨ψ|+
|ψ⟩⟨ϕ|) together with the (N − 2)2 − 1 traceless operators supported on span{χ1 , . . . , χN −2 }
plus the kernel of the 3×3 block contribute 1+((N −2)2 −1)+1 = (N −2)2 +1 = N 2 −4N +5
zero eigenvalues (total multiplicity 2 + 4(N − 2) + (N 2 − 4N + 5) = N 2 − 1, Lean thm13).
2

2

N
N −8
Finally, for every N ≥ 3, N 4−2 − 8(N
+2) = 8(N +2) > 0 strictly (Lean thm12), proving that
√

− N2−2 Var(H) is the exact global minimum eigenvalue of SJordan and establishing (14)–(15)
(certified directly on 8 × 8 and 15 × 15 matrices over Q in Suite 1, and at finite Ω = 100 over Q
in Suite 2).
p

8


4

Universal N = 2 Petz Monotone-Metric Classification and
Harmonic-Metric Rigidity

Because J∆0 ≡ 0 at N = 2, the leading O(Ω0 ) Jordan anomaly vanishes and the O(Ω−2 )
curvature of the Petz metric function f ∈ FPetz governs the large-drive limit. We now classify
κf (Ω) completely across the entire Petz family on the isotropic T1 = T2 qubit line (L∗Ω (ρ) =
−i[Ωσx , ρ] + γ(τ0 − ρ) with τ0 = 12 (I2 + ησz ), η ∈ [0, 1], equivalent to Optical Bloch with
γ1 = γ2 = γ and γϕ = γ4 ).
Theorem 4.1 (Universal N = 2 Petz Classification, Exact SLD Formula, Sharp Lower Bound,
and Harmonic Rigidity). For the N = 2 isotropic T1 = T2 driven Optical Bloch semigroup (γ > 0,
η ∈ [0, 1], H = σx in (10)) and any symmetric Petz monotone metric f ∈ FPetz :
(i) Exact Closed-Form Curvature and Universal Petz Ordering: For every (Ω, η) ̸=
(0, 1) (so σ∞ (Ω) > 0 is faithful), with NESS purity r = √ 2ηγ 2 < 1 and Petz anisotropy
ratio ρm,f (r) :=

q

γ +4Ω
2
1+r 1−r
1
mf ( 2 , 2 ) ∈ [1, √1−r2 ], the exact curvature is
1−r2

κf (Ω) = γ − |Ω|(ρm,f

v
u
u
−1 t
−ρ ) 1+

2
Ω2 (ρm,f + ρ−1
m,f )
2
γ 2 − Ω2 (ρm,f − ρ−1
m,f )

m,f

.

(17)

For any two Petz metrics with f1 ≤ f2 on (0, ∞), κf2 (Ω) ≤ κf1 (Ω) pointwise for every
(Ω, η) ̸= (0, 1)! In particular, the five canonical metrics satisfy the exact pointwise chain
κSLD (Ω) ≤ κWY (Ω) ≤ κBKM (Ω) ≤ κKMS (Ω) ≤ κHARM (Ω) ≡ γ.

(18)

(ii) Exact Closed-Form SLD Curvature and Optimal Uniform Lower Bound: At
T = 0 (η = 1), the minimal Petz curvature κSLD admits the exact elementary closed form


γ 2 + 4Ω2



3γ 2 + 16Ω2



s

κSLD (Ω) η=1 = γ 1 −

(∀Ω ̸= 0),

(19)

which increases strictly with |Ω| from 1− √13 γ as Ω → 0+ to 12 γ as |Ω| → ∞. Consequently,
across all symmetric Petz metrics f ∈ FPetz and all faithful-NESS parameters (Ω, η) ̸= (0, 1),




κf (Ω) ≥ γ 1 −

s



γ 2 + 4Ω2 
>
3γ 2 + 16Ω2


1
1 − √ γ ≈ 0.42265 γ,
3


(20)

and the constant 1 − √13 is sharp.
(iii) Universal Petz Persistent-Deficit Law and Harmonic-Metric Rigidity: For every
f ∈ FPetz , Petz’s second derivative satisfies − 12 ≤ f ′′ (1) ≤ 0, the third derivative obeys
f ′′′ (1) = − 32 f ′′ (1), ρm,f (r) = 1 + ( 12 + f ′′ (1))r2 + O(r4 ), and


lim κf (Ω) = γ 1 −

|Ω|→∞

′′
2
1
2 + f (1) η


∈

i
1 
1 − η 2 γ, γ ,
2

h

(21)

yielding 12 γ (SLD), 58 γ (WY), 23 γ (BKM), 34 γ (KMS), and γ (HARM) at T = 0. Moreover,
2x
fmin (x) = 1+x
is the unique symmetric Petz metric with zero persistent deficit (equivalently
1
2
′′
f (1) = − 2 ): it satisfies exact Bloch-ball isotropy Mσ,HARM = 1−r
2 I3 (ρm,HARM (r) ≡ 1),
hence αloc,HARM (Ω) ≡ κ√
HARM (Ω) ≡ γ for all (Ω, η) ̸= (0, 1)—yet in every N ≥ 3 it collapses
p
identically with slope − N2−2 Var(H) by Theorem 3.1(iii)!
9


Table 2: Complete N = 2 Petz five-metric classification at T = 0, T1 = T2 (γ = 1, H = Ωσx ) vs.
Np
= 3 Petz universality at Ω = 500 (H = diag(0, 1, 4), pure τ0 = |+⟩⟨+|, exact universal slope
− 13/18 ≈ −0.849837; reproduced by scripts/reproduce_numerics.py; exact Q interval
certificates in Suite 3).
Metric f

f ′′ (1)

N = 2 (Ω = 0.01)

N = 2 (Ω = 0.25)

N = 2 (Ω = 1)

N = 2 (Ω = 50)

N = 2 Exact Limit

N = 3 αloc (500)

N = 3 κf (500)/500

SLD (fmax )
Wigner–Yanase
BKM (log mean)
KMS (geom mean)
Harmonic (fmin )

0
−1/8
−1/6
−1/4
−1/2

0.422688
0.617908
0.760807
0.930515
1.000000

0.440983
0.590269
0.650999
0.763859
1.000000

0.487011
0.616324
0.660722
0.748819
1.000000

0.499994
0.624996
0.666664
0.749999
1.000000

1/2 = 0.500000
5/8 = 0.625000
2/3 ≈ 0.666667
3/4 = 0.750000
1 = 1.000000

0.500000
0.500000
0.500000
0.500000
0.500000

−0.848747
−0.848517
−0.848441
−0.848289
−0.847837

Proof. (i) For any qubit state σ = 12 (I2 + rn̂ · ⃗σ ) with eigenvalues p± = 1±r
2 , Jσ,f acts identically
to Jσ,BKM on the commuting subspace span{I2 , n̂ · ⃗σ } (since mf (p, p) = p for every f ∈ FPetz ), so
2
the exact Schur complement yields M∥,f = 1−r
2 independently of f , while on the two orthogonal
2
−1
Pauli axes M⊥,f = mf (p+ , p− ) . Thus ρm,f (r)2 = M∥,f /M⊥,f = 1−r
2 mf (p+ , p− ), and (2) gives
1
2
2
2
1 = ρm,HARM ≤ ρm,f ≤ ρm,SLD = 1−r2 . Substituting into the exact T1 = T2 block reduction
(Theorem 3.1(iii)(b) of [8]) gives (17). Setting d(ρ) := |Ω|(ρ − ρ−1 ) and w(ρ) := |Ω|(ρ + ρ−1 ),
2 w2
both d(ρ) and w(ρ) are strictly increasing on ρ ≥ 1, and by Lean thm23 the radicand d2 + γd2 −d
2
is strictly increasing in (d, w) on 0 ≤ d < γ. Since f1 ≤ f2 =⇒ ρm,f1 ≤ ρm,f2 , this
proves κf2 (Ω) ≤ κf1 (Ω) pointwise, and Lean thm21 certifies fHARM ≤ fKMS ≤ fWY ≤ fSLD
(with fKMS ≤ fBKM ≤ fWY the standard geometric–logarithmic–Stolarsky mean inequality),
proving (18).
(ii) For SLD (mSLD = 12 ) at T = 0 (η = 1, γ = 1 without loss of generality), set u := 4Ω2 > 0.
2

(1+2u)
1
u
1
2
2
Then r2 = 1+u
, 1 − r2 = 1+u
, ρ2m,SLD = 1+u
u (Lean thm18), giving d = 4(1+u) , w = 4(1+u) ,
3+4u
and 1 − d2 = 4(1+u)
. Therefore, by Lean thm19 ((3 + 4u) + (1 + 2u)2 = 4(1 + u)2 ),

d2 +

(3 + 4u) + (1 + 2u)2
4(1 + u)2
1+u
d2 w2
=
=
=
,
2
1−d
4(1 + u)(3 + 4u)
4(1 + u)(3 + 4u)
3 + 4u

1+u
u
1+u
1
proving (19) identically! Since 13 − 3+4u
= 3(3+4u)
> 0 and 3+4u
− 41 = 4(3+4u)
> 0 for all
1
1
u > 0 (Lean thm20), κSLD increases strictly from 1 − √3 to 2 . For η < 1, r(η) < r(1) implies

ρm,SLD (r(η)) < ρm,SLD (r(1)), so by monotonicity κf (Ω, η) ≥ κSLD (Ω, η) ≥ κSLD (Ω, 1) > 1 − √13 ,
422
423
proving (20) (bracket 1000
< 1 − √13 < 1000
certified in Lean thm24 and Suite 3).
(iii) By the Kubo–Ando/Löwner integral representation of symmetric operator monotone
functions [1, 2], every f ∈ FPetz admits a unique probability measure µf on [0, 1] such that

f (x) =

Z 1
0

1+λ
2


x
x
dµf (λ),
+
x + λ 1 + λx


(22)

2λ
where µfmax = δ0 and µfmin = δ1 . Differentiating (22) twice at x = 1 gives f ′′ (1) = − 01 (1+λ)
2 dµf (λ) ∈

R

2λ
1
[− 12 , 0], with equality f ′′ (1) = − 12 if and only if (1+λ)
2 = 2 µf -a.e., i.e. µf = δ1 and f ≡ fmin iden′′

′′′

tically! Expanding f (1 + t) = 1 + 12 t + f 2(1) t2 + f 6(1) t3 + O(t4 ) in f (x) = xf (x−1 ) gives f ′′′ (1) =
2r
1
1−r
′′
2
4
− 23 f ′′ (1) (Lean thm07), and substituting t = 1−r
yields mf ( 1+r
2 , 2 ) = 2 + f (1)r + O(r ) and
′′
2
4
ρm,f (r)2 = 1+(1+2f ′′ (1))r2 +O(r4 ) (Lean thm08). Thus ρm,f −ρ−1
m,f = (1+2f (1))r +O(r ) =
2 2

( 12 + f ′′ (1)) η2Ωγ2 + O(Ω−4 ), and inserting into (17) proves (21) (certified for all five metrics in exact
2
2x
Q in Suite 3 and Lean thm22). For fmin (x) = 1+x
, mHARM (p+ , p− ) = p2p+++pp−− = 1−r
= M∥−1
2
(Lean thm17), so ρm,HARM (r) ≡ 1 and (17) gives κHARM (Ω) ≡ γ for all Ω ∈ R.

10


5

Exact N -Dimensional Global MLSI Phase Transition and Hierarchy Inversion

We finally lift the global-vs.-local analysis of [8] from N = 2 to arbitrary Hilbert-space dimension
N ≥ 2, proving an exact global MLSI phase transition between N = 2 and N ≥ 3 and a complete
structural inversion of the qubit curvature hierarchy.
γ
1
Theorem 5.1 (Exact N -Dimensional Global MLSI Phase Transition: 2 ln
2 at N = 2 vs. 2 γ for
All N ≥ 3). Consider the driven isotropic reset semigroup L∗Ω (ρ) = −i[ΩH, ρ] + γ(τ0 − ρ)
on MN (C) (N ≥ 2) with PC(H) (τ0 ) = N1 IN and faithful NESS σ∞ (Ω) = N1 IN + Ω1 σ1 +
glob
O(Ω−2 ) as |Ω| → ∞. Let IΩ (ρ) := − Tr[L∗Ω (ρ)(log ρ − log σ∞ (Ω))] and αMLSI
(N, Ω) :=
IΩ (ρ)
inf ρ∈S+ (MN (C))\{σ∞ (Ω)} 2D(ρ∥σ∞ (Ω)) . Then:

(i) Exact Basis-Free Relative-Entropy Identity: For every ρ ∈ S+ (MN (C)) and every
target τ0 ∈ S(MN (C)), IΩ (ρ) converges to the exact H-independent limit
I∞ (ρ) :=


lim IΩ (ρ) = γ Tr (ρ − τ0 ) log ρ + N Tr ρ(τ0 − N1 IN )


|Ω|→∞


= γ D(ρ∥ N1 IN ) + D(τ0 ∥ρ) − D(τ0 ∥ N1 IN ) + N ⟨ρ − N1 IN , τ0 − N1 IN ⟩HS .
(23)
(ii) Unconditional Global MLSI Lower Bound 12 γ for All N ≥ 2 and All τ0 : For
P
every ρ ∈ S+ (MN (C)) and every target state τ0 = N
k=1 λk |ek ⟩⟨ek | ∈ S(MN (C)), setting
pk := ⟨ek |ρ|ek ⟩ > 0,
I∞ (ρ) − γ D(ρ∥ N1 IN ) ≥ γ

N
X

λk N pk − 1 − ln(N pk ) ≥ 0,


(24)

k=1
glob
proving unconditionally that lim inf |Ω|→∞ αMLSI
(N, Ω) ≥ 12 γ for every N ≥ 2 and every
τ0 ∈ S(MN (C)).

(iii) Exact Pure-Target Dimensional Phase Transition and Saturation Manifold:
Whenever τ0 = |ψ⟩⟨ψ| is pure, the large-drive global MLSI constant obeys the exact dimensional phase jump

lim

|Ω|→∞

glob
αMLSI
(N, Ω)

 γ




≈ 0.721348 γ < γ = αloc (∞),
2 ln 2
=

 1 γ = α (∞),

loc
2

N = 2,
every N ≥ 3!

(25)

For every N ≥ 3, equality I∞ (ρ) = γD(ρ∥ N1 IN ) holds on the entire (N 2 − 2N )-dimensional
state manifold Mψ := {ρ ∈ S+ (MN (C)) \ { N1 IN } : ρ|ψ⟩ = N1 |ψ⟩} (of codimension
2N − 1 in S+ (MN (C))), explicitly realized in every N ≥ 3 by the rational state ρN =
3
1
diag( N1 , 2N
, 2N
, N1 , . . . , N1 ) in an eigenbasis of τ0 (Suite 5 and Lean thm26, thm29).
(iv) Structural Inversion of the Local-vs.-Global Hierarchy (N = 2 vs. N ≥ 3):
Combining Theorems 3.1, 4.1, and 5.1(iii) for pure target τ0 = |ψ⟩⟨ψ| at γ = 1,
N =2:
N ≥3:

1
2
1
glob
0 < 1− √ <
= lim κloc
= lim αMLSI
< 1 = lim αloc ,
(26)
BKM <
3
2 ln 2
3
√
N − 2q
1
glob
−∞←−
Var(H) |Ω| ∼ κloc
= lim αMLSI
= lim αloc .
BKM (Ω) < 0 <
2
2
(27)
11


−2
Proof. (i) Since Tr([−iΩH, ρ] log ρ) = 0 identically and log σ∞ (Ω) = − ln N IN + N
Ω σ1 + O(Ω )
(where scalar multiples of IN vanish against Tr L∗Ω (ρ) = 0),

IΩ (ρ) = − Tr (−iΩ[H, ρ] + γ(τ0 − ρ))(log ρ − log σ∞ (Ω))


−1
= −γ Tr (τ0 − ρ) log ρ − Tr (−iΩ[H, ρ])(− N
Ω σ1 ) + O(|Ω| ).


Using cyclicity of trace and i[H, σ1 ] = L∗0 ( N1 IN ) = γ(τ0 − N1 IN ), the coherent cross-term equals
−iN Tr([H, ρ]σ1 ) = +N Tr(ρ · i[H, σ1 ]) = N γ Tr(ρ(τ0 − N1 IN )), proving the first line of (23).
Adding and subtracting ln N + Tr(τ0 log τ0 ) (using Tr ρ = Tr τ0 = 1) yields the second line
immediately.
(ii) By Peierls–Bogoliubov / Jensen’s inequality for the concave function ln, ⟨ek | log ρ|ek ⟩ ≤
ln⟨ek |ρ|ek ⟩ = ln pk for every unit vector |ek ⟩, with equality iff |ek ⟩ is an eigenvector of ρ.
P
1
Substituting − Tr(τ0 log ρ) ≥ − N
k=1 λk ln pk into (23) and writing Tr(ρ log ρ) = D(ρ∥ N IN ) −
ln N gives
I∞ (ρ)−γD(ρ∥ N1 IN )

≥ γ − ln N −

N
X

λk ln pk + N

k=1

N
X

!

λk pk − 1

=γ

k=1

N
X

λk N pk −1−ln(N pk ) ≥ 0,


k=1

since x − 1 − ln x ≥ 0 for all x > 0 with equality iff x = 1 (quadratic equality core in Lean thm25;
transcendental ln-brackets certified in Suite 5).
I∞ (ρ)
glob
To pass rigorously from inf ρ 2D(ρ∥
≥ 12 γ to lim inf |Ω|→∞ αMLSI
(N, Ω) ≥ 12 γ uniformly
1
I )
N N

1
over S+ (MN (C)) \ {σ∞ (Ω)}, fix δ0 ∈ (0, 2N
):

• Near σ∞ (Ω) (∥ρ − σ∞ (Ω)∥2 ≤ δ0 ): Write ρ = σ∞ (Ω) + X (X ∈ H0 , ∥X∥2 ≤ δ0 ). Because
−iΩ[H, σ∞ ] = −L∗0 (σ∞ ) = O(1), expanding log(σ∞ + X) − log σ∞ = Jσ−1
(X) + R2 (σ∞ , X)
∞
around σ∞ = N1 IN + O(Ω−1 ) yields Tr((−iΩ[H, X]) · JI−1
(X))
=
0
identically,
while the
N /N
1
1
higher-order Taylor terms R2 ( N IN , X) of log( N IN + X) are polynomials in X and therefore
satisfy Tr([H, X]X k ) = 0 for every k ≥ 1! Moreover, ∥R2 (σ∞ , X) − R2 ( N1 IN , X)∥2 =
O(|Ω|−1 ∥X∥22 ), which cancels the factor of Ω in −iΩ[H, X] to leave a uniform O(∥X∥32 )
remainder for all |Ω| ≥ Ω0 :
IΩ (σ∞ + X) = ⟨Mσ1/2
X, HA (Ω)Mσ1/2
X⟩ + O(∥X∥32 ).
∞
∞
1/2

Since λmin (HA (Ω)) → λmin (H∞ (τ0 )) ≥ 12 γ and 2D(σ∞ + X∥σ∞ ) = ∥Mσ∞ X∥22 + O(∥X∥32 ),
IΩ (ρ)
choosing δ0 sufficiently small yields 2D(ρ∥σ
≥ 12 γ − ε uniformly for all ∥X∥2 ≤ δ0 and all
∞)
large |Ω|.
• Away from σ∞ (Ω) (∥ρ − σ∞ (Ω)∥2 ≥ δ0 ): Because Tr([−iΩH, ρ] log ρ) = 0 removes log ρ from
IΩ (ρ) − I∞ (ρ), both IΩ (ρ) − I∞ (ρ) = O(|Ω|−1 ) and D(ρ∥σ∞ (Ω)) − D(ρ∥ N1 IN ) = O(|Ω|−1 )
hold uniformly over the entire state space up to the boundary, while D(ρ∥ N1 IN ) ≥ c(δ0 ) > 0
glob
by Pinsker’s inequality, proving lim inf |Ω|→∞ αMLSI
(N, Ω) ≥ 12 γ.
(iii) At N = 2, the equality conditions of (24) require |ψ⟩ to be an eigenvector of ρ
with eigenvalue p0 = 12 , which uniquely forces p1 = 1 − p0 = 12 and ρ = 12 I2 (Lean thm27);
γ
since λmin (H∞ ) = γ > 2 ln
2 , the same near/far uniformity argument together with Theoglob
γ
1
5
50
rem 4.1(ii) of [8] gives lim|Ω|→∞ αMLSI
(2, Ω) = 2 ln
2 (rational bracket 2 < 7 < 69 in Lean thm28,
69
7
combined with 100
< ln 2 < 10
certified over Q in Suite 5). Conversely, for every N ≥ 3,
the manifold Mψ = {ρ ∈ S+ (MN (C)) \ { N1 IN } : ρ|ψ⟩ = N1 |ψ⟩} is non-empty of real dimension (N − 1)2 − 1 = N 2 − 2N ≥ 3 inside S+ (CN −1 ) (and contains the explicit rational
3
1
witness ρN = diag( N1 , 2N
, 2N
, N1 , . . . , N1 ), Lean thm26, thm29, thm32; Suite 5). For every
I∞ (ρ)
ρ ∈ Mψ , both inequalities in (24) are exact equalities, so 2D(ρ∥
= 12 γ identically; hence
1
I )
N N

glob
lim sup|Ω|→∞ αMLSI
(N, Ω) ≤ 12 γ, proving (25)!

12


1 (N = 2) vs. 1 (N ≥ 3)
(a) Global MLSI Phase Transition: 2ln2
2
−

−

00

0.4

∞

0.8
0.6
Exact ℚ witness ρ * = diag( 13 , 12 , 16 )
I (ρ * )/(2D (ρ * )) = 12

00

00

0.5

−

0.6

−

0.7

−

0.8

−

0.9

∞

0.2
0.4
0.6
0.8
Overlap p0 = ⟨ψ|ρ|ψ⟩ with pure target τ0 = |ψ⟩⟨ψ|

00

−

1.0

∞

SLD (f (1) = 0)
Wigner--Yanase (f (1) = − 18 )
BKM (f (1) = − 16 )
KMS (f (1) = − 14 )
Harmonic (f (1) = − 12 )
00

1.2

0.4

(b) Petz-Metric Universality of N = 3 Jordan Collapse

−

Normalized curvature κf(Ω)/Ω

1.4

∞

Asymptotic MLSI ratio I (ρ)/(2D (ρ))

0.3

−

1 ≈ 0.7213 (p0 → 1 )
= 2: inf = 2ln2
N = 3 symmetric (p0, 1 2p0 , 1 2p0 )
N = 3 skewed: hits exact 12 at p0 = 13
N = 4 skewed: hits exact 12 at p0 = 14
N

−

1.0

Universal Petz-invariant Jordan limit −√ 13
18 ≈ − 0.84984

101
102
Drive amplitude Ω (N = 3, H = diag(0, 1, 4), τ0 = | + ⟩⟨ + |)

Figure 2: Exact N -Dimensional Global MLSI Phase Transition and Petz Universality
of N = 3 Jordan Collapse. (a) Asymptotic global MLSI ratio I∞ (ρ)/(2D∞ (ρ)) vs. pure-target
1
−
overlap p0 = ⟨ψ|ρ|ψ⟩: at N = 2 the infimum is 2 ln
2 ≈ 0.7213 as p0 → 1 ; at N = 3 and N = 4,
skewed states in |ψ⟩⊥ hit the exact universal floor 12 at p0 = N1 (exact Q witness ρ∗ = diag( 13 , 21 , 16 )
certified in Suite 5). (b) Normalized curvature κf (Ω)/Ω in N = 3 (H = diag(0, 1, 4), pure
τ0 = |+⟩⟨+|) across all five canonical Petz metrics (SLD, WY,
p BKM, KMS, Harmonic): every
metric collapses to the exact same universal Jordan slope − 13/18 ≈ −0.84984.
(iv) Combining (15), (20), (21), and (25) (rational orderings in Lean thm31) establishes (26)–
(27).

6

Verification Architecture and Open Frontiers

All formal proofs, exact Q(i) certificates, and numerical benchmarks are publicly archived under
the MIT license at https://github.com/lluiseriksson/frechet-jordan-bkm-curvature
-petz-mlsi-dichotomy in a three-layer architecture:
Layer 1: Standalone Zero-Mathlib Lean 4.36.0 (lean/FrechetJordanPetzMlsi.lean):
32 substantive standalone theorems (thm01–thm32) importing only Init, compiled
with -DwarningAsError=true (0 sorry, 0 warnings, 0 custom axioms). Certifies the
cleared-denominator algebraic, spectral, and inequality foundations of Theorems 2.1–
5.1: H∞ trace/Frobenius norms, universal 12 γ lower bound, and N = 3 Cartan
determinant (thm01–thm08); the miracle tridiagonal factorization (N − 2)2 + N 2 (N −
2) = (N − 2)(N − 1)(N + 2), hyperbolic weights, extremal dominance N 2 − 8 > 0, and
exact multiplicity/Frobenius sums (thm09–thm16); exact harmonic Bloch isotropy,
1+u
exact SLD closed-form radicand 3+4u
, Petz mean ordering and radicand monotonicity,
422
1
423
and rational bracket 1000 < 1 − √3 < 1000
(thm17–thm24); and the global MLSI
N = 2 obstruction, general-N ≥ 3 saturation witnesses, and hierarchy inversion
(thm25–thm32).
Layer 2: AST-Audited Zero-Float Exact Q(i) Suite (verify/verify_zero_float.p
y): 6 self-contained suites running strictly over Q(i) and exact integer-rounded
rational interval arithmetic with 0 floating-point literals, calls, or numeric imports
(ZERO_FLOAT_AST_CLEAN). Certifies the exact 8 × 8 (N = 3) and 15 × 15 (N = 4)
2
spectra of H∞ and SJordan
via Gram-form Bunch–Kaufman inertia (Suite 1); exact
finite-Ω = 100 N = 3 NESS and linear SLD collapse κSLD (100) ∈ (−42, −40)
(Suite 2); exact N = 2 five-metric Petz ordering, harmonic unity, and persistent limits
13


(Suite 3); N = 3 Cartan block and exact finite-Ω = 200 non-tracial SLD witness
(σ0 = diag( 12 , 31 , 16 ), Suite 4); and exact N = 2 vs. N = 3, 4 global MLSI saturation
and excess witnesses (Suite 5), generating verify/c29_exact_certificate.json:
c5adf773910a949464b39ad3dd2d6bf6a2ebb1cd96251dfe093a765b454b73d5.

Layer 3: Reproducible Benchmarks and Vector Figures (scripts/reproduce_numeri
cs.py and scripts/generate_figures.py): reproduces Tables 1–2 and generates
Figures 1–2.
Open Frontiers. Three natural directions open from this work:
(1) Exact Global MLSI Constants for Mixed Isotropic Targets τ0 = (1 − η) N1 IN + η|ψ⟩⟨ψ|:
glob
Our exploratory numerics indicate that αMLSI
(∞) coincides with αloc (∞) = (1 − 21 η)γ at
1
N = 3 for η ∈ [ 2 , 1], but drops strictly below (1 − 21 η)γ for N ≥ 4 at intermediate η (e.g.
0.7400 < 0.7500 at N = 4, η = 0.5); characterizing the exact mixed-target phase boundary
ηc (N ) remains open.
(2) Anisotropic N -Level Davies Generators and Multi-Body Spin Chains: Applying Theorem 2.1
to non-isotropic thermal N -level Davies semigroups (where Sym(−L∗0 ) and N4 JL∗0 (IN /N )
compete) to classify whether finite-drive stabilization windows can suppress the N ≥ 3
Jordan collapse.
(3) Nonlinear Carlen–Maas Wasserstein–2 Geodesic Curvature under Non-Detailed Balance:
Extending the N = 2 vs. N ≥ 3 Jordan-anomaly dichotomy from local NESS BKM curvature
to global non-detailed-balance Wasserstein–2 geodesic convexity on S+ (MN (C)).

References
[1] F. Kubo and T. Ando, Means of positive linear operators, Math. Ann. 246 (1980), 205–224.
[2] D. Petz, Monotone metrics on matrix spaces, Linear Algebra Appl. 244 (1996), 81–96.
[3] E. A. Carlen and J. Maas, Gradient flow and entropy inequalities for quantum Markov
semigroups with detailed balance, J. Funct. Anal. 273 (2017), 1810–1869.
[4] N. Datta and C. Rouzé, Relating relative entropy, optimal transport and Fisher information:
a quantum HWI inequality, Ann. Henri Poincaré 21 (2020), 2115–2150.
[5] L. Gao and C. Rouzé, Complete entropic inequalities for quantum Markov chains, Arch.
Ration. Mech. Anal. 245 (2022), 183–238.
[6] H. Li, Complete Bakry–Émery Ricci curvature bounds for finite-dimensional quantum Markov
semigroups, Commun. Math. Phys. (2024).
[7] L. Eriksson, Universal N -Fold Factorization, the Dual Bohr–Bochner Chiral Rectification
Law, Driven Optical Bloch Curvature, and Goldilocks Over-Dephasing Windows for NonDetailed-Balance Lindblad Semigroups, AIRR ARR-2026-7DPYW2H7K49S9RB2 (2026),
https://airr.science/papers/ARR-2026-7DPYW2H7K49S9RB2/.
[8] L. Eriksson, Non-Tracial BKM Entropic Ricci Curvature of Non-Detailed-Balance Lindblad
Semigroups: Universal Hyperbolic Commutator Law, Persistent 13 η 2 Optical Bloch Anisotropy
Deficit, Five-Way Zero-Temperature Separation, and Exact Positive-Curvature τ -Cauchy–
Bochner Chiral Diodes, AIRR ARR-2026-4DESMNGY8Z9ZTTED (2026), https:
//airr.science/papers/ARR-2026-4DESMNGY8Z9ZTTED/.
14
