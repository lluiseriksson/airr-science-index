# Sharp Monotonicity Boundaries, Monotone-Forbidden Spurious Quantum Mpemba Effects, Analytic Ordered-SWAP Phase Transitions, and Mixed-State Duality Laws for Rényi Entanglement Asymmetry

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-43BRWSE9WP9W9A6F/](https://airr.science/papers/ARR-2026-43BRWSE9WP9W9A6F/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-43BRWSE9WP9W9A6F/ARR-2026-43BRWSE9WP9W9A6F-v1.pdf](https://airr.science/papers/ARR-2026-43BRWSE9WP9W9A6F/ARR-2026-43BRWSE9WP9W9A6F-v1.pdf)
- **AIRR Identifier:** `ARR-2026-43BRWSE9WP9W9A6F` (`v1`) · **Date:** `2026-11-28` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum information, Information theory, Formalized mathematics
- **Keywords:** entanglement asymmetry, sandwiched Rényi divergence, Petz Rényi divergence, quantum Mpemba effect, data processing inequality, ordered SWAP model, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.12/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24642850](https://doi.org/10.5281/zenodo.24642850) · **ARK:** [ark:/77985/a1arr202643brwse9wp9w9a6f.v1](https://n2t.net/ark:/77985/a1arr202643brwse9wp9w9a6f.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp Monotonicity Boundaries, Monotone-Forbidden Spurious Quantum Mpemba Effects, Analytic Ordered-SWAP Phase Transitions, and Mixed-State Duality Laws for Rényi Entanglement Asymmetry. AIRR.SCIENCE, ARR-2026-43BRWSE9WP9W9A6F (v1). https://airr.science/papers/ARR-2026-43BRWSE9WP9W9A6F/ https://doi.org/10.5281/zenodo.24642850

```bibtex
@article{arr_2026_43brwse9wp9w9a6f,
  author  = {Lluis Eriksson},
  title   = {{Sharp Monotonicity Boundaries, Monotone-Forbidden Spurious Quantum Mpemba Effects, Analytic Ordered-SWAP Phase Transitions, and Mixed-State Duality Laws for Rényi Entanglement Asymmetry}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-43BRWSE9WP9W9A6F (v1)},
  url     = {https://airr.science/papers/ARR-2026-43BRWSE9WP9W9A6F/},
  doi     = {10.5281/zenodo.24642850},
}
```

## Abstract

Travaglino, Mazzoni, and Calabrese (2026, arXiv:2611.34853v1) introduced sandwiched Rényi divergence probes S^(alpha)(rho || rho_Q) of U(1) entanglement asymmetry, establishing a two-parameter replica framework, an asymptotic index-inversion correspondence S^(alpha) ~ Delta S^(1/alpha) for homogeneous quenches and Haar-random states, and numerical evidence for an alpha_c = 1/2 Mpemba transition in an ordered-SWAP toy model. We resolve the four central resource-theoretic, dynamical, and mixed-state structural questions left open by arXiv:2611.34853v1 via four exact, machine-checked theorems backed by 20 constructive Lean 4.36.0 theorems (zero external imports, zero sorry, zero Classical.choice, zero warnings), 16 AST-audited zero-float exact-rational SHA-256 certificates (MANIFEST SHA-256: 57f6d9f453cce79895bff08ac9f71c170f04dba3c41e6f4302555026ffb2a622), and 60 adversarial tests: (1) Exact Sharp U(1)-Monotonicity Phase Diagram & Low-Dimensional Counterexamples: we prove the exact U(1)-covariant monotonicity domains are {1} for Delta S^(alpha), [0, 2] for Petz D_alpha, and [1/2, infty] for sandwiched S^(alpha), via a two-qubit classical-flag escort-weight obstruction under Tr_B defeating Delta S^(alpha) for every alpha != 1 (exact rational witnesses 445 > 424 at alpha = 2, 973 > 820 at alpha = 3, and (1/5, 120/169, 24/25) at alpha = 1/2), single-qubit (d = 2) U(1)-covariant amplitude damping defeating Delta S^(alpha) for all alpha >= 2 (463/373 > 50/41) and Petz D_alpha for all alpha > 2 (exact limit ((alpha-2)/(alpha-1)) log(1/(1-eta)) > 0 and Cayley-Hamilton witness 7219/361 > 100/9 at alpha = 3), and a rank-2 qutrit (d = 3) family under strongly U(1)-symmetric pinching defeating S^(alpha) for every alpha in (0, 1/2) via strict convexity of g(p) = <u|B_0^(-p)|u>/4^p - 1/2 with exact zeros g(1) = g(2) = 0 plus a pure five-integer-inequality certificate at alpha = 1/4 (T = 815/6561, P = 1825/3^14); (2) Monotone-Forbidden Spurious Quantum Mpemba Effects: on two qubits under the U(1)-covariant Markov semigroup Lambda_t = E_{kappa t}^(A) x D_{gamma t}^(B), we exhibit an exact time-independent CPTP intertwining sigma_AB(t) = Phi_kill(rho_AB(t)) for all t >= 0 forbidding any QME crossing in every U(1)-asymmetry monotone, while Delta S^(2) displays a permanent spurious QME at the exact kappa-independent crossing time t_*(2) = (1/gamma) log((1-w)/q_*) (witness (3/4, 1/2, 1, 3/5) yielding 2048 q^2 - 848 q + 49 = 0), extending to every alpha in (0, 1) U (1, infty); (3) Analytic Resolution of the Ordered-SWAP Mpemba Phase Transition at alpha_c = 1/2: we prove all-k collision-entropy degeneracy at alpha = 1/2 via Parseval's identity and resolve the N_S = 2 phase transition analytically for every p in (0, 1/2) and every alpha > 0 using Laguerre-Descartes' Rule of Signs on a 5-term Dirichlet polynomial with 3 exact zeros {0, 1, 2} and at most 3 sign changes across all three base-ordering regimes, complemented by an exact rational reversal witness for homogeneous Bin(2, p) at beta = 5 (alpha = 1/5) on (p_1, p_2) = (2/5, 9/20); and (4) Mixed-State Duality Dichotomy, Universal Single-Qubit Deficits, d = 3 Breakdown, & Pinching/Replica Laws: resolving Open Question 1 of arXiv:2611.34853v1, we separate the pure-factorized index-inverted regime (S^(alpha) = Delta S^(1/alpha)) from the flat-twirl commuting index-preserving regime (S^(alpha) = D_alpha = Delta S^(alpha)), establish universal single-qubit (d = 2) ordering S^(1/2) <= min(Delta S^(1/2), Delta S^(2)) and S^(2) >= max(Delta S^(1/2), Delta S^(2)) via four exact polynomial deficit factorizations, prove simultaneous d = 3 breakdown of all four inequalities on rho_w = w|+_{02}><+_{02}| + (1-w)|1><1| at w = 1/5 (578 < 1089, 36 < 50) and w = 4/5 (162 < 196, 81 < 85), derive universal K-sector pinching ceilings (0 <= S^(alpha), Delta S^(2) <= log K), and prove an exact finite-group Z_K two-parameter replica charged-moment identity.

## Full Text

--- Page 1 ---
Sharp Monotonicity Boundaries,
Monotone-F orbidden Spurious Quantum Mpemba
Effects, Analytic Ordered-SW AP Phase T ransitions,
and Mixed-State Duality Laws for Rényi
Entanglement Asymmetry
Lluis Eriksson∗
November 28, 2026
Abstract
T ravaglino, Mazzoni, and Calabrese [1] recently introduced sandwiched Rényi divergence
probes S(α)(ρkρQ) of U(1) entanglement asymmetry , establishing a two-parameter replica
framework, an asymptotic index-inversion correspondence S(α) ' ∆S(1/α) for homogeneous
quenches and Haar-random states, and numerical evidence for an αc = 1 /2 Mpemba tran-
sition in an ordered-SW AP toy model. Here we resolve the exact sharp resource-theoretic,
dynamical, and mixed-state structural questions left open by [ 1] via four self-contained the-
orems, backed by 20 constructive Lean 4.36.0 theorems (zero external imports, zero sorry,
zero Classical.choice, zero warnings), 16 AST-audited zero-float exact-rational SHA-256
certificates, and 60 adversarial tests. (1) Sharp U(1)-Monotonicity Phase Diagram:
W e prove that the exact U(1)-covariant monotonicity domains are f1g for the Rényi en-
tropy difference ∆S(α), [0,2] for the Petz Rényi asymmetry Dα(ρkρQ), and [1/2,1] for the
sandwiched Rényi asymmetry S(α)(ρkρQ), with explicit low-dimensional ( d = 2 ,3,4) coun-
terexamples across every excluded index: an escort-weight obstruction under TrB on two
qubits ( d = 4 ) defeating ∆S(α) for every α 6= 1 ; minimal-dimension single-qubit ( d = 2 )
U(1)-covariant amplitude damping defeating ∆S(α) for all α 2 and Petz Dα for all α> 2;
and a rank- 2 qutrit family ( d = 3 ) under strongly U(1)-symmetric pinching defeating S(α)
for every α 2 (0,1/2) via strict convexity of g(p) = hujB−p
0 jui/4p  1/2 with exact ze-
ros g(1) = g(2) = 0 , supplemented by a five-integer-inequality certificate at α = 1 /4. (2)
Monotone-F orbidden Spurious Quantum Mpemba Effects: W e construct an explicit
two-qubit U(1)-covariant Markov semigroupΛt = E(A)
κt 
D(B)
γt and a pair of initial states satis-
fying exact time-independent CPTP intertwining σAB(t) = Φ kill(ρAB(t)) for all t 0, which
strictly forbids any quantum Mpemba crossing in every U(1)-asymmetry monotone; never-
theless, ∆S(2) exhibits a permanent spurious Mpemba crossing at the exact κ-independent
time t∗(2) = γ−1 log((1  w)/q∗) (with explicit rational witness (3/4,1/2,1,3/5) yielding
2048q2  848q+ 49 = 0 ), extending to every α2 (0,1) [ (1,1). (3) Analytic Resolution
of the Ordered-SW AP Phase T ransition: W e prove all-k collision-entropy degeneracy
at α= 1 /2 via Parseval’s identity and resolve the NS = 2 phase transition analytically for
every p 2 (0,1/2) and every α >0 using a five-term Dirichlet polynomial ϕ(β) with three
exact zeros f0,1,2g and at most three sign changes across all three base-ordering regimes,
establishing via Laguerre–Descartes’ Rule of Signs thatS(α)(P(2))S(α)(P(1)) is strictly pos-
itive for α> 1/2, zero at α= 1 /2, and strictly negative for α< 1/2; we also exhibit an exact
rational reversal witness for homogeneous Bin(2,p) at α= 1 /5. (4) Mixed-State Duality
Dichotomy , Single-Qubit Deficits,d= 3 Breakdown, and Ceilings: Resolving Open
∗ Independent Researcher. ORCID: 0009-0006-7494-9040. Code, Lean 4 formal proofs, and exact rational cer-
tificates: https://github.com/lluiseriksson/paper147-renyi-asymmetry-mpemba (tag v1.0.2). Manuscript
licensed under CC-BY-4.0; code and Lean 4 proofs under MIT.
1
AIRR:ARR-2026-43BRWSE9WP9W9A6F v1  [Quantum information]  28 Nov 2026  ·  AIRR.SCIENCE

--- Page 2 ---
Question 1 of [ 1], we contrast the pure-factorized index-inverted regime ( S(α) = ∆ S(1/α))
with the flat-twirl commuting index-preserving regime ( S(α) = Dα = ∆ S(α)), establish uni-
versal single-qubit ordering S(1/2)  min(∆S(1/2),∆S(2)) and S(2)  max(∆S(1/2),∆S(2))
via four exact polynomial deficit factorizations, prove simultaneous breakdown of all four
inequalities in d= 3 on ρw = wj+02ih+02j+(1 w)j1ih1j, derive universal K-sector pinching
ceilings 0  S(α),∆S(2)  log K, and prove an exact finite-group ZK two-parameter replica
charged-moment identity .
1 Introduction
Quantifying the breaking and dynamical restoration of global symmetries in quantum many-
body systems has emerged as a central meeting point between nonequilibrium statistical me-
chanics and quantum resource theories [ 2, 3, 4, 5, 6]. F or an Abelian U(1) charge operator
Q= P
q qΠq with orthogonal spectral projectors Πq, the symmetrized (charge-pinched) density
matrix of a state ρ is
ρQ = GQ(ρ) :=
X
q
ΠqρΠq =
Z 2π
0
dϕ
2πeiϕQρe−iϕQ. (1)
The von Neumann entanglement asymmetry [ 7] is uniquely blessed with two equivalent repre-
sentations:
∆S(ρ) := S(ρQ)  S(ρ) = S(ρkρQ), (2)
where S(ρ) = Tr(ρlog ρ) and S(ρkσ) = Tr[ ρ(log ρ log σ)] (natural logarithms throughout).
Because any U(1)-covariant completely positive trace-preserving (CPTP) channel Λ satisfies
Λ(eiϕQ()e−iϕQ) = eiϕQΛ()e−iϕQ and hence commutes with pinching ( Λ(ρQ) = [Λ( ρ)]Q), the
quantum data processing inequality (QDPI) for relative entropy [ 8, 9] guarantees ∆S(Λ(ρ)) 
∆S(ρ), making ∆S a faithful U(1)-asymmetry monotone.
In many-body applications—ranging from integrable spin chains and conformal field the-
ories to random circuits and trapped-ion/superconducting quantum simulators [ 7, 10, 11, 12,
13, 14, 15, 16]—exact evaluation of ∆S is typically achieved by replica continuation from the
conventional Rényi entanglement asymmetry [7, 11],
∆S(α)(ρ) := Sα(ρQ)  Sα(ρ) = 1
1  αlog
Tr(ρα
Q)
Tr(ρα) , α 2 (0,1) [ (1,1), (3)
which admits a direct charged-moment integral representation [ 17, 7]. However, ∆S(α) ceases
to be an asymmetry monotone for α6= 1 ; a Z2-symmetric counterexample at α= 2 was noted
in [ 18]. T o reconcile replica computability with resource-theoretic monotonicity , T ravaglino,
Mazzoni, and Calabrese [ 1] proposed replacing ∆S(α) by the sandwiched Rényi relative en-
tropy [19, 20],
S(α)(ρkρQ) := 1
α 1 log Qα(ρkρQ), Q α(ρkσ) := Tr
h
σ
1−α
2α ρσ
1−α
2α
αi
, (4)
alongside the classical alternative given by the Petz Rényi divergence [ 21],
Dα(ρkρQ) := 1
α 1 log Tr

ραρ1−α
Q

. (5)
All three families converge to ∆S(ρ) as α! 1, vanish if and only if ρ= ρQ, and are nonnegative
for all α> 0. By standard QDPI theorems [21, 19, 9], S(α)(ρkρQ) is a U(1)-asymmetry monotone
on α2 [1/2,1] and Dα(ρkρQ) is a U(1)-asymmetry monotone on α2 [0,2].
T ravaglino, Mazzoni, and Calabrese [ 1] made three striking discoveries: (i) via a two-
parameter replica trick S(m,n)(ρkρQ) = log Tr[( ρρm
Q )n] with analytic continuation m! (1α)/α,
2

--- Page 3 ---
T able 1:Summary of main theorems, exact sharp domains and phenomena, constructive Lean 4
theorems ( lean/RenyiAsymmetryMpemba.lean), and AST-audited zero-float SHA-256 certifi-
cates (verification/verify_renyi_asymmetry.py).
Theorem Core Mathematical Result Lean 4 SHA-256
Thm. 2.1 (1A–
1C)
Sharp U(1) monotonicity domains:
∆S(α) : f1g (d= 4 ,2); Dα : [0 ,2] (d= 2 );
S(α) : [1 /2,1] (d= 3 ).
thm01–thm10 C01 –C07
Thm. 3.1 (2) Exact CPTP intertwining
σAB(t) = Φ kill(ρAB(t)) forbids monotone
QME, yet ∆S(α) (α6= 1 ) has permanent
spurious QME with κ-invariant t∗(2).
thm11–thm12 C08 –C09
Thm. 4.2 (3) All- k Parseval degeneracy at α= 1 /2; exact
Laguerre–Descartes proof of αc = 1 /2
transition for NS = 2 , 8p2 (0,1/2); Bin(2,p)
reversal at α= 1 /5.
thm13–thm15 C10 –C12
Thm. 5.1 (4) Pure-factorized vs. flat-twirl duality
dichotomy; 4 universal d= 2 polynomial
deficits; simultaneous d= 3 breakdown;
K-sector ceilings; exact ZK replica identity .
thm16–thm20 C13 –C16
n ! α, the sandwiched monotones satisfy the pure-state index-inversion law S(α) = ∆ S(1/α)
asymptotically in homogeneous integrable quenches [ 22, 12] and Haar-random states [ 14]; (ii)
in an inhomogeneous ordered-SW AP toy model, numerical simulations suggested a sharp phase
transition at αc = 1 /2 separating Mpemba crossings ( α > 1/2) from no-crossing dynamics
(α <1/2); and (iii) in spatially inhomogeneous quenches [ 23], ∆S(α) can transiently increase
while S(α) obeys its monotone ceiling.
Y et four fundamental mathematical questions remained open:
1. Exact Sharpness of U(1)-Monotonicity Boundaries: While QDPI guarantees mono-
tonicity on f1g (∆S(α)), [0,2] (Dα), and [1/2,1] (S(α)) for arbitrary state pairs(ρ,σ), does
restricting to the highly constrained asymmetry submanifold (ρ,ρQ) and U(1)-covariant
(or even strongly U(1)-symmetric) channels enlarge any of these domains, or is every single
boundary point sharp in explicit low-dimensional systems ( d2 f2,3,4g)?
2. Spurious Quantum Mpemba Effects: T ransient non-monotonicity of ∆S(α) in in-
homogeneous quenches [ 1] leaves open whether ∆S(α) can fabricate a permanent quan-
tum Mpemba crossing [ 15, 24, 25, 26, 27] between two states where every genuine U(1)-
asymmetry monotone is mathematically forbidden from ever crossing.
3. Analytic Proof of the Ordered-SW AP αc = 1 /2 T ransition: Can the numerically
observed αc = 1 /2 phase transition of [ 1, Sec. 5] be proved analytically for all p2 (0,1/2)
and all α> 0, and does the homogeneous binomial no-Mpemba property [ 28, 29, 30] fail
below α= 1 /2?
4. Exact Mixed-State Duality Structure (Open Question 1 of [ 1]): Beyond pure
states, what exact structural dichotomy governs index inversion ( S(α) = ∆ S(1/α)) versus
index preservation ( S(α) = Dα = ∆ S(α)), what universal inequalities hold between S(α)
and ∆S(α) in d= 2 versus d 3, what are the universal K-sector pinching ceilings, and
what exact finite-group ZK replica identity replaces the continuous U(1) integral?
In this paper, we answer all four questions completely and constructively . T able 1 sum-
marizes our four main theorems alongside their machine-checked Lean 4 theorems and exact-
rational SHA-256 certificates.
3

--- Page 4 ---
2 Theorem 1: Sharp U(1)-Monotonicity Phase Diagram
W e first determine the exactU(1)-covariant monotonicity domains of all three Rényi asymmetry
families on the restricted asymmetry manifold (ρ,ρQ).
Theorem 2.1 (Sharp U(1)-Monotonicity Phase Diagram) . F or finite-dimensional quantum
systems equipped with a U(1) charge Q, the exact sets of positive Rényi indices α 2 (0,1)
for which monotonicity A(Λ(ρ))  A (ρ) holds for al l states ρ and al l U(1)-covariant CPTP
channels Λ are:
M(∆S(α)) = f1g, M(Dα) = (0 ,2], M(S(α)) = [1 /2,1) (6)
(extending by standard QDPI limit continuity to D0 at α= 0 and S(∞) at α= 1). Specifical ly,
every excluded index α2 (0,1) admits an explicit low-dimensional ( d2 f2,3,4g) violation:
(1A) Universal escort-weight obstruction for ∆S(α) (α 6= 1 , d = 4 ): Let QAB = QA 
I+ I
QB with QA = QB = j1ih1j on two qubits, let ρ(r) := 1
2 (I+ rσx) for r2 [0,1], and
define the classical-flag state
ρAB(w,r1,r2) := wρ(r1) 
 j0ih0j + (1  w) ρ(r2) 
 j1ih1j, w 2 (0,1). (7)
Under the U(1)-covariant partial trace TrB, setting ¯r:= wr1 + (1  w)r2, fα(r) := 1
2 [(1 +
r)α + (1  r)α], and escort weight pα(w) := wα/(wα + (1  w)α), we have identical ly
∆S(α)(TrB ρAB) = 1
α 1 log fα(¯r),
∆S(α)(ρAB) = 1
α 1 log
h
pα(w)fα(r1) +

1  pα(w)

fα(r2)
i
. (8)
Consequently, for α 2 (0,1), ∆S(α)(TrB ρAB)  ∆S(α)(ρAB) holds for al l (w,r1,r2) if
and only if α= 1 . At α= 2 , the exact deficit factorizes as
¯r2 

p2(w)r2
1 + (1  p2(w))r2
2

= 2w(1  w)
w2 + (1  w)2 (r2  r1)

w2r1  (1  w)2r2

, (9)
yielding strict violation for r2 >r1 >0 iff r2/r1 <(w/(1 w))2. Exact rational witnesses
are:
• α= 2 at (w,r1,r2) = (3 /4,1/2,1): f2(¯r) = 89 /64 >53/40 = fmix
2 (445 >424);
• α= 3 at (w,r1,r2) = (3 /4,1/2,1): f3(¯r) = 139 /64 >205/112 = fmix
3 (973 >820);
• α = 1 /2 at (w,r1,r2) = (1 /5,120/169,24/25): p1/2(1/5) = 1 /3, f1/2(r1) = 12 /13,
f1/2(r2) = 4 /5, fmix
1/2 = 164 /195, and 1¯r2 = 76703449
446265625 < 248598289
1445900625 =

2(164/195)2 
1
2, certifying f1/2(¯r) <f mix
1/2 and hence ∆S(1/2)(TrB ρAB) >∆S(1/2)(ρAB).
(1B) Minimal-dimension ( d = 2 ) breakdown of ∆S(α) (α  2) and Petz Dα (α >2):
On a single qubit with Q = j1ih1j, let ρ0 := jψpihψpj with jψpi = ppj0i + p1  pj1i
(p2 (0,1)) and let Eη (η 2 (0,1)) be the U(1)-covariant amplitude-damping channel with
Kraus operators K0 = j0ih0j + p1  ηj1ih1j and K1 = pηj0ih1j. Then:
(i) F or everyα 2 and every η2 (0,1/2), the initial slope of ∆S(α)(Eη(ρ0))∆S(α)(ρ0)
as p! 0+ is
lim
p→0+
∆S(α)(Eη(ρ0))  ∆S(α)(ρ0)
p = α
α 1  2η(1  η)α  ηα−1(1  2η2)
(1  2η)

ηα + (1  η)α , (10)
4

--- Page 5 ---
which equals 2η(1−2η)
η2+(1−η)2 > 0 for al l η 2 (0,1/2) at α = 2 , and extends continuously
as η ! 1/2− to α(α−2)
α−1 > 0 for al l α >2 (hence is strictly positive for al l η <1/2
suﬀiciently close to 1/2, certifying monotonicity violation for every α  2). At
(α,p,η ) = (2 ,1/10,1/5), exp(∆S(2)(Eη(ρ0))) = 463 /373 > 50/41 = exp(∆ S(2)(ρ0))
(exact margin 333/15293).
(ii) F or every α >2 and every η 2 (0,1), setting ϵ := 1  p, the Petz asymmetry jump
satisfies the exact limit
lim
ϵ→0+
h
Dα

Eη(ρ0)


[Eη(ρ0)]Q

 Dα

ρ0


(ρ0)Q
i
= α 2
α 1 log 1
1  η >0. (11)
At (α,p,η ) = (3 ,9/10,1/2), the 2  2 Cayley–Hamilton identity certifies
exp

2D3

Eη(ρ0)


[Eη(ρ0)]Q

= 7219
361 > 100
9 = exp

2D3

ρ0


(ρ0)Q

,
with exact margin 28871/3249.
(1C) Exact sharp α = 1 /2 threshold for sandwiched S(α) (d = 3 ): On a qutrit with
Q= j0ih0j (charge sectors f0g and f1,2g), consider the strongly U(1)-symmetric pinching
channel Λ(X) = P02XP02 + P1XP1 (where P02 = j0ih0j + j2ih2j and P1 = j1ih1j both
commute with Q) and the rank- 2 family ( c2 (0,1))
ρc := 1
2jψcihψcj + 1
2j1ih1j, jψci := cj0i +
p
1  c2 jui, jui := j1i + j2ip
2 . (12)
Setting p:= 1 /α >1 and B0 := 1
2 juihuj + 1
2 j1ih1j = 1
4
3 1
1 1

on spanfj1i,j2ig, we have as
c! 0+:
Q1/p(ρckρc,Q)  Q1/p

Λ(ρc)kΛ(ρc,Q)

= 2p−1
p g(p) c2p + O(c2p+2,c4p),
g(p) := hujB−p
0 jui
4p  1
2. (13)
The function g(p) is strictly convex on R with exact zeros g(1) = g(2) = 0 ; hence g(p) >0
for every p> 2 (α2 (0,1/2)), proving S(α)(Λ(ρc)kΛ(ρc,Q)) >S (α)(ρckρc,Q) for suﬀiciently
smal l c >0. Moreover, for the explicit rank- 2 mixed witness ρ:= 1
2 jψihψj + 1
2 j1ih1j with
jψi = 1
3 (2,1,2)T at α = 1 /4, the rank- 2 operator A = ρ3
Qρ has exact spectral invariants
T = Tr( A) = 815 /6561 and P = 1
2 (T2  Tr(A2)) = 1825 /314, and five exact integer
inequalities certify 9Q1/4(ρkρQ) >37/5 >5 + 32 1/4 = 9 Q1/4(Λ(ρ)kΛ(ρQ)).
Proof. The suﬀiciency inclusions f1g  M (∆S(α)), [0,2]  M (Dα), and [1/2,1]  M (S(α))
follow immediately from the QDPI for quantum relative entropy , Petz Rényi divergence [ 21],
and sandwiched Rényi divergence [ 19] combined with Λ(ρQ) = [Λ( ρ)]Q. W e prove sharpness in
parts (1A)–(1C).
Proof of (1A). The eigenvalues of ρ(r) are (1r)/2, while ρ(r)Q = I/2 has eigenvalues 1/2,1/2.
Since j0ih0j and j1ih1j are QB-eigenstates, (ρAB)Q = w(I/2) 
 j0ih0j + (1  w)(I/2) 
 j1ih1j.
Hence Tr(ρα
AB) = 2 1−α[wαfα(r1) + (1  w)αfα(r2)] and Tr((ρAB)α
Q) = 2 1−α[wα + (1  w)α].
Dividing and taking (α 1)−1 log gives the second identity of ( 8). Since TrB ρAB = ρ(¯r) with
(ρ(¯r))Q = I/2, Tr(ρ(¯r)α)/Tr((ρ(¯r))α
Q) = fα(¯r), yielding the first identity of ( 8).
Fix any α 2 (0,1) [ (1,1) and r0 2 (0,1), pick w 2 (1/2,1) when α >1 and w 2 (0,1/2)
when α 2 (0,1), and set r1 = r0  (1  w)δ, r2 = r0 + wδ for small δ >0, so 0  r1 < r2  1
and ¯r= r0. Expanding to first order in δ gives
pα(w)fα(r1) +

1  pα(w)

fα(r2)  fα(¯r) =

w pα(w)

f′
α(r0) δ+ O(δ2).
5

--- Page 6 ---
In both regimes we have pα(w) >w (since wα/(wα + (1  w)α) >w () wα−1 >(1  w)α−1,
which holds for w >1/2 when α >1 and for w <1/2 when α 2 (0,1)), so w pα(w) < 0.
Moreover, f′
α(r0) = α
2 [(1+ r0)α−1 (1r0)α−1] has the exact sign of α1 and is nonzero for r0 2
(0,1). Choosing δ >0 suﬀiciently small therefore makes the right-hand side strictly negative
when α >1 and strictly positive when α 2 (0,1); in both regimes, dividing by α 1 yields
∆S(α)(TrB ρAB) >∆S(α)(ρAB). At α= 2 , f2(r) = 1 + r2 and expanding (w2 + (1  w)2)(wr1 +
(1w)r2)2 (w2r2
1 +(1 w)2r2
2) directly gives (9) (verified symbolically in thm04). Evaluating at
(3/4,1/2,1) gives ¯r= 5 /8, f2(¯r) = 89 /64 >53/40 (445 >424, thm01), and f3(¯r) = 1+3(5 /8)2 =
139/64 > 205/112 (973 > 820, thm02). At α = 1 /2, 1  120/169 = (17 /13)2,(7/13)2 and
1  24/25 = (7 /5)2,(1/5)2, so f1/2(r1) = 12 /13, f1/2(r2) = 4 /5, p1/2(1/5) = 1
1+2 = 1 /3, and
fmix
1/2 = 164 /195. Since f1/2(r)2 = (1 +
p
1  r2)/2 and 2(164/195)2  1 = 15767 /38025 > 0,
f1/2(¯r) <164/195 is equivalent to 1  ¯r2 <(15767/38025)2, verified in exact integers in thm03.
Proof of (1B). Covariance of Eη holds because eiϕQK0e−iϕQ = K0 and eiϕQK1e−iϕQ = e−iϕK1.
Applying Eη to ρ0 = jψpihψpj gives
ρη := Eη(ρ0) =
a c
c b

, a = p+ η(1  p), b = (1  η)(1  p), c 2 = (1  η)p(1  p),
with exact determinant det ρη = ab c2 = η(1  η)(1  p)2. F or (i), as p ! 0+ with α >
1, ∆S(α)(ρ0) = 1
1−α log(pα + (1  p)α) = α
α−1 p+ O(pmin(2,α)). Meanwhile, for η 2 (0,1/2),
the eigenvalues λ± of ρη satisfy λ+ + λ− = 1 and λ+λ− = η(1  η)(1  2p+ p2), giving
λ− = η 2η(1−η)
1−2η p+ O(p2) and λ+ = 1  η+ 2η(1−η)
1−2η p+ O(p2), while a = η+ (1  η)p and
b= (1  η)  (1  η)p. Differentiating log(aα + bα)  log(λα
+ + λα
−) at p= 0 , dividing by 1  α,
and subtracting α
α−1 yields ( 10). At α = 2 , the numerator simplifies identically to η(1  2η)2
(thm06), giving 2η(1−2η)
η2+(1−η)2 >0 for all η 2 (0,1/2). F or α >2, applying L’Hôpital’s rule to ( 10)
as η ! 1/2 yields α(α−2)
α−1 >0. At (p,η) = (1 /10,1/5), a= 7 /25,b = 18 /25,c2 = 9 /125, giving
(a2 + b2 + 2c2)/(a2 + b2) = 463 /373 >50/41 (thm05).
F or (ii), set ϵ = 1  p ! 0+ and fix α >2, η 2 (0,1). Since ρ0 is pure, Tr(ρα
0 (ρ0)1−α
Q ) =
(1  ϵ)2−α + ϵ2−α = ϵ2−α(1 + O(ϵα−2)). F or ρη, a = 1  (1  η)ϵ, b = (1  η)ϵ, and det ρη =
η(1  η)ϵ2, so the eigenvalues are λ+ = 1  η(1  η)ϵ2 + O(ϵ3) and λ− = η(1  η)ϵ2 + O(ϵ3).
W ritingh1jρα
η j1i = b−λ−
λ+−λ−
λα
+ + λ+−b
λ+−λ−
λα
−, the first term is (1  η)ϵ(1 + O(ϵ)) while the second
is O(ϵ2α) = o(ϵ) because 2α> 4 >1. Multiplying by b1−α = ((1  η)ϵ)1−α dominates the O(1)
contribution from h0jρα
η j0ia1−α and gives Tr(ρα
η (ρη)1−α
Q ) = ((1  η)ϵ)2−α(1 + O(ϵ)). Dividing
by ϵ2−α and taking (α 1)−1 log proves ( 11). At (α,p,η ) = (3 ,9/10,1/2), a = 19 /20,b =
1/20,c2 = 9 /200,det ρη = 1 /400; since Trρη = 1 , Cayley–Hamilton gives ρ2
η = ρη  (det ρη)I
and ρ3
η = (1 det ρη)ρη (det ρη)I, whose diagonal entries are 7561/8000 and 379/8000, yielding
Tr(ρ3
η(ρη)−2
Q ) = 7219 /361 >100/9 = 1 /(p(1  p)) (thm07).
Proof of (1C). Each Kraus projector P02,P1 commutes with Q = j0ih0j, so Λ is strongly
U(1)-symmetric. W rite ρc = VcV†
c with 3  2 matrix Vc = 1√
2 [jψci,j1i]. Because Mc :=
ρ(p−1)/2
c,Q VcV†
c ρ(p−1)/2
c,Q shares its nonzero spectrum with the 2  2 Gram matrix Gc := V†
c ρp−1
c,Q Vc,
and ρc,Q = tj0ih0j  B(c) where t := c2/2 and B(c) := 1−c2
2 juihuj + 1
2 j1ih1j = WcW†
c with
invertible 2  2 factor Wc := 1√
2 [
p
1  c2jui,j1i], we obtain identically
Gc = Hp
c + tpE11, H c := W†
c Wc,
where E11 = diag(1 ,0) and Hc is similar to B(c) (so Tr(Hc) = Tr( B(c)) = 1  c2/2). Since
H1−p
c = W†
c B(c)−pWc, its (1,1)-entry is 1−c2
2 hujB(c)−pjui. Applying the first-order F réchet
derivative d
dδ Tr((Hp
c + δE11)1/p)


δ=0 = 1
p Tr(H1−p
c E11) at δ= tp = ( c2/2)p yields
Q1/p(ρckρc,Q) = Tr( G1/p
c ) = 1  c2
2 + c2p
2p+1phujB−p
0 jui + O(c2p+2,c4p).
6

--- Page 7 ---
Figure 1: Theorem 2.1: (a) Sharp U(1)-monotonicity phase diagram for sandwiched S(α)
([1/2,1]), Petz Dα ([0,2]), and Rényi difference ∆S(α) (f1g), with diamond markers locating
our exact rational witnesses. (b) Minimal-dimension ( d= 2 ) amplitude-damping breakdown of
Petz Dα for α> 2 at η= 1 /2, showing the exact ϵ! 0+ limit (11) and finite-ϵwitness at α= 3 ,
p= 9 /10. (c) Strictly convex qutrit ( d= 3 ) witness g(p) with exact zeros g(1) = g(2) = 0 and
strictly positive violation region p> 2 (α< 1/2).
On the other hand, Λ(ρc) = 3−c2
4 j1ih1j+ jvcihvcj on f0,2g with jvci = ( c/
p
2)j0i+
√
1−c2
2 j2i and
Λ(ρc,Q) = diag( c2/2,(3  c2)/4,(1  c2)/4), giving the closed form
Q1/p

Λ(ρc)kΛ(ρc,Q)

= 3  c2
4 +
c2
2
p
+
1  c2
4
p1/p
= 1  c2
2 + 2pc2p
4p + O(c2p+2,c4p).
Subtracting the two expansions cancels both O(1) and O(c2) terms identically and yields ( 13).
Now B0 = 1
4
3 1
1 1

has distinct positive eigenvalues λ± = (2 
p
2)/4, so 4λ± = 2 
p
2 6= 1 , and
jui is not an eigenvector of B0 (B0jui / (2,1)T ). W riting g(p) = P
j=± jhujejij2(4λj)−p  1/2,
we have g′′(p) = P
j=± jhujejij2(log(4λj))2(4λj)−p > 0 for all p 2 R. Direct exact arithmetic
using B−1
0 = 2
 1 −1
−1 3

gives g(1) = g(2) = 0 (thm08). By strict convexity , g(p) > 0 for every
p >2 (α 2 (0,1/2)), so for suﬀiciently small c >0, Qα(ρckρc,Q) > Qα(Λ(ρc)kΛ(ρc,Q)), which
(since α 1 <0) implies S(α)(Λ(ρc)kΛ(ρc,Q)) >S (α)(ρckρc,Q).
Finally , for the rank-2 witness ρ= 1
2 jψihψj+ 1
2 j1ih1j with jψi = 1
3 (2,1,2)T at α= 1 /4, direct
rational matrix multiplication yields T = Tr( ρ3
Qρ) = 815 /6561 and P = 1825 /314 (thm09), so
the scaled nonzero eigenvalues u1,u2 of 94ρ3
Qρ satisfy u1 + u2 = 815 and u1u2 = 16425 , while
9Q1/4(Λ(ρ)kΛ(ρQ)) = 5 + 32 1/4. Five pure-integer inequalities ( thm10): (i) 1282 = 16384 <
16425 ) pu1u2 >128; (ii) 3272 = 106929 <107100 = 100(815+2 128) ) u1/2
1 +u1/2
2 >327/10;
(iii) 1134 = 163047361 <164250000 = 10 4 16425 ) (u1u2)1/4 >113/10; (iv) 372 10 = 13690 <
13825 = 25(327 + 2  113) ) (u1/4
1 + u1/4
2 )2 > (37/5)2; and (v) 32  54 = 20000 < 20736 =
124 ) 5 + 32 1/4 < 37/5, together certify 9Q1/4(ρkρQ) > 37/5 > 9Q1/4(Λ(ρ)kΛ(ρQ)), hence
S(1/4)(Λ(ρ)kΛ(ρQ)) >S (1/4)(ρkρQ).
3 Theorem 2: Monotone-F orbidden Spurious Mpemba Effects
W e now show that non-monotonicity of∆S(α) is not merely a transient curiosity: it can manufac-
ture a permanent quantum Mpemba crossing under a single U(1)-covariant Lindblad semigroup
even when no genuine U(1)-asymmetry monotone can ever cross .
Theorem 3.1 (Monotone-F orbidden Spurious QME and Exactκ-Invariant Crossing Law). On
two qubits with QAB = j1ih1j 
 I+ I
 j1ih1j, let Λt := E(A)
κt 
 D(B)
γt (t 0, κ 0, γ >0) be the
7

--- Page 8 ---
U(1)-covariant Markov semigroup whereE(A)
κt is pure dephasing onA(ρ(r) 7! ρ(e−κtr)) and D(B)
γt
is amplitude-damping reset on B (j0ih0j 7! j 0ih0j, j1ih1j 7! (1 e−γt)j0ih0j+ e−γtj1ih1j, and off-
diagonal coherences j0ih1j 7! e−γt/2j0ih1j). Given (w,r1,r2,r∗) with w2 (0,1), 0  r1 <r2  1,
r∗ >0, ¯r= wr1 + (1  w)r2, and
w2r2
1 + (1  w)2r2
2
w2 + (1  w)2 <r2
∗ <¯r2, (14)
initialize ρAB(0) := ρAB(w,r1,r2) as in (7) and σAB(0) := ρ(r∗) 
 j0ih0j, evolving as ρAB(t) =
Λt(ρAB(0)) and σAB(t) = Λ t(σAB(0)). Then:
(a) Exact CPTP intertwining (monotone no-crossing barrier): The time-independent
U(1)-covariant CPTP channel
Φkill(τ) := E(A)
deph

TrB τ; r∗/¯r


 j0ih0j, (15)
where E(A)
deph(; η) multiplies off-diagonal coherences by η= r∗/¯r2 (0,1), satisfies
σAB(t) = Φ kill

ρAB(t)

8t 0. (16)
Consequently, every U(1)-asymmetry monotone A (including ∆S, al l sandwiched S(α) for
α2 [1/2,1], and al l Petz Dα for α2 [0,2]) satisfies A(σAB(t))  A(ρAB(t)) for al l t 0,
strictly forbidding any QME crossing.
(b) Permanent spurious QME in ∆S(2) with exact κ-independent crossing time:
Under the same evolution, ∆S(2)(ρAB(0)) <∆S(2)(σAB(0)), yet there is a unique crossing
time
t∗(2) = 1
γ log 1  w
q∗
, (17)
strictly independent of the dephasing rate κ 0, where q∗ 2 (0,1  w) is the unique root
in (0,1  w) of
P(q) := 2( r2
2  r2
∗) q2  2(¯rr2  r2
∗) q+ (¯r2  r2
∗) = 0 , (18)
such that ∆S(2)(ρAB(t)) > ∆S(2)(σAB(t)) permanently for al l t > t∗(2). F or the exact
rational instance (w,r1,r2,r∗) = (3 /4,1/2,1,3/5), ¯r = 5 /8, 13/40 < 9/25 < 25/64,
ηkill = 24 /25, and 1600P(q) = 2048 q2  848q+ 49 = 0 with q∗ 2 (1/15,1/14).
(c) Extension to al l α2 (0,1)[(1,1): F or everyα2 (0,1)[(1,1), there exist parameters
(w,r1,r2,r∗) with 0 < r∗ < ¯r such that σAB(t) = Φ kill(ρAB(t)) for al l t  0 while
∆S(α)(ρAB(0)) <∆S(α)(σAB(0)) and ∆S(α)(ρAB(t)) >∆S(α)(σAB(t)) for al l suﬀiciently
large t (for any κ 0, γ >0).
Proof. Let λ(t) := e−κt 2 (0,1] and q(t) := (1  w)e−γt 2 (0,1  w]. Applying Λt yields
σAB(t) = ρ(λr∗) 
 j0ih0j and
ρAB(t) = (1  q) ρ

λ¯r qr2
1  q


 j0ih0j + qρ(λr2) 
 j1ih1j, (19)
since wr1+(1wq)r2 = ¯rqr2. T akingTrB gives TrB ρAB(t) = ρ

λ[(¯rqr2)+qr2]

= ρ(λ¯r) for
all t 0 (thm12). Applying E(A)
deph(; r∗/¯r) 
j0ih0j scales the Bloch coherence by r∗/¯r2 (0,1) (a
valid U(1)-covariant CPTP dephasing map) and produces ρ(λr∗)
j0ih0j = σAB(t), proving (16)
and part (a).
8

--- Page 9 ---
Figure 2: (a) Theorem 3.1: Under Λt = E(A)
κt 
 D(B)
γt (κ = 0 .2,γ = 1 ) on (w,r1,r2,r∗) =
(3/4,1/2,1,3/5), the non-monotone ∆S(2) displays a permanent spurious Mpemba crossing
at t∗(2)  1.28 (independent of κ), whereas the true monotone S(2) never crosses because
σAB(t) = Φ kill(ρAB(t)) for all t 0. (b) Theorem 4.2: Exact late-time gap S(α)(P(2))S(α)(P(1))
in the ordered-SW AP model (NS = 2 ) across all three base-ordering regimesp2 f1/16,1/3,2/5g,
flipping sign sharply at the exact Parseval zero αc = 1 /2.
F or part (b), direct evaluation of exp(∆S(2)) = Tr( ρ2)/Tr(ρ2
Q) on (19) and σAB(t) gives
exp

∆S(2)(ρAB(t))

= 1 + λ2 (¯r qr2)2 + q2r2
2
(1  q)2 + q2 , exp

∆S(2)(σAB(t))

= 1 + λ2r2
∗.
Subtracting the two expressions, the strictly positive factor λ2 = e−2κt factors out completely ,
and the numerator satisfies the universal algebraic identity ( thm12)

(¯r qr2)2 + q2r2
2

 r2
∗

(1  q)2 + q2
= P(q),
where P(q) is given by ( 18). By ( 14), P(0) = ¯ r2  r2
∗ > 0 while P(1  w) = ( w2 + (1 
w)2)
w2r2
1+(1−w)2r2
2
w2+(1−w)2 r2
∗

<0. Moreover, r2
2 >¯r2 >r2
∗ makes the leading coeﬀicient2(r2
2r2
∗) >0,
so P is a convex parabola with P(0) > 0 > P(1  w) and therefore possesses a unique root
q∗ 2 (0,1w). Since q(t) = (1 w)e−γt decreases strictly from 1wto 0, P(q(t)) flips sign once
and permanently from negative to positive att∗(2) = γ−1 log((1w)/q∗), independently of κ 0.
F or(3/4,1/2,1,3/5), exact integer arithmetic ( thm11) certifies 1600P(q) = 2048 q2  848q+ 49,
1600P(0) = 49 > 0, 152  1600P(1/15) = 353 > 0, 142  1600P(1/14) = 220 < 0, and
42  1600P(1/4) = 560 <0, bracketing q∗ 2 (1/15,1/14).
F or part (c), fix any α 2 (0,1) [ (1,1). By Theorem 2.1(1A), choose (w,r1,r2) with
∆S(α)(ρAB(0)) < ∆S(α)(ρ(¯r)). Because r 7! ∆S(α)(ρ(r)) = 1
α−1 log fα(r) is continuous and
strictly increasing on [0,1], pick r∗ 2 (0,¯r) satisfying
∆S(α)(ρAB(0)) <∆S(α)(ρ(r∗)) <∆S(α)(ρ(¯r)).
Then σAB(t) = Φ kill(ρAB(t)) for all t  0 and ∆S(α)(ρAB(0)) < ∆S(α)(σAB(0)). If κ = 0 ,
ρAB(t) ! ρ(¯r) 
 j0ih0j as t ! 1 , so ∆S(α)(ρAB(t)) ! ∆S(α)(ρ(¯r)) > ∆S(α)(σAB(t)). If
κ >0, then as t ! 1 both λ(t) ! 0 and q(t) ! 0. Using fα(x) = 1 + α(α−1)
2 x2 + O(x4) and
pα(1  q) = 1  O(qα) ! 1, we obtain ∆S(α)(σAB(t)) = α
2 r2
∗λ2 + O(λ4) and ∆S(α)(ρAB(t)) =
α
2 ¯r2λ2(1 + o(1)), so the ratio ∆S(α)(ρAB(t))/∆S(α)(σAB(t)) converges to ¯r2/r2
∗ >1, proving a
permanent spurious crossing for all suﬀiciently large t.
9

--- Page 10 ---
4 Theorem 3: Ordered-SW AP Phase T ransition at αc = 1/2
In [ 1, Sec. 5], T ravaglino, Mazzoni, and Calabrese introduced a pure-state ordered-SW AP toy
model comparing a homogeneous slow-qubit state jψ(1)
0 iA = j+i⊗NF 
 (p1  pj0i + ppj1i)⊗NS
against a staggered slow-qubit state
jψ(2)
0 iA =
p
1  pj0i + ppj1i
⊗NF 
hp
1  pj0i + ppj1i
ppj0i +
p
1  pj1i
i⊗NS/2
for p2 (0,1/2), observing numerically a phase transition at αc = 1 /2. Since the reduced state
remains pure, S(α)(ρA(t)kρA,Q(t)) = H1/α(P(j)(t)), where at late times t NF only k= N  t
slow qubits remain, with charge distributions P(1) (all parameter p) and P(2) (alternating pand
1  p).
T o prove the sharp αc = 1 /2 phase transition analytically for all p2 (0,1/2) and all α> 0,
we first record a self-contained proof of Laguerre–Descartes’ Rule of Signs for real Dirichlet
polynomials.
Lemma 4.1 (Laguerre–Descartes’ Rule of Signs for Dirichlet Polynomials) . Let b1 > b2 >
 > bm > 0 be strictly decreasing positive real bases and let c1,...,c m 2 R n f0g. Then the
real Dirichlet polynomial F(β) := Pm
j=1 cjbβ
j has at most V(c1,...,c m) real zeros counted with
multiplicity, where V(c1,...,c m) := jf1  j  m1 : cjcj+1 <0gj is the number of sign changes
in the coeﬀicient sequence.
Proof. W e proceed by induction on V = V(c1,...,c m). If V = 0 , all cj share the same sign, so
F(β) has no real zeros. F or V  1, let k 2 f1,...,m  1g be an index where ckck+1 <0, and
pick b∗ 2 (bk+1,bk). Define G(β) := b−β
∗ F(β) = Pm
j=1 cj(bj/b∗)β. Since b−β
∗ >0, G and F have
the exact same real zeros with identical multiplicities. Differentiating yields
G′(β) =
mX
j=1
h
cj log(bj/b∗)
i
(bj/b∗)β.
Because log(bj/b∗) > 0 for j  k and log(bj/b∗) < 0 for j  k+ 1 , the sign change between
indices k and k+ 1 is strictly eliminated while every other adjacent sign relation is preserved,
so V(G′) = V(F)  1. By the induction hypothesis, G′ has at most V  1 real zeros counted
with multiplicity . By Rolle’s theorem, between any two consecutive distinct real zeros of Glies
at least one zero of G′, and a zero of Gof multiplicity µ 2 is a zero of G′ of multiplicity µ1.
Hence the total number of real zeros of G (and thus F) counted with multiplicity is at most
(V  1) + 1 = V.
Theorem 4.2 (Exact Ordered-SW AP Phase T ransition atαc = 1 /2 and Homogeneous Bin(2,p)
Reversal). Let p2 (0,1/2), a:= 1  p, and b:= p (so 0 <b<a and a+ b= 1 ).
(a) Al l-k Parseval col lision-entropy degeneracy atα= 1 /2: F or every numberk 1 of
remaining slow qubits (with k1 qubits of parameter p and k2 = k k1 qubits of parameter
1  p in State 2), the characteristic functions ϕP (1) (θ) = ( a + beiθ)k and ϕP (2) (θ) =
(a+ beiθ)k1 (b+ aeiθ)k2 satisfy


ϕP (1) (θ)


2 =


ϕP (2) (θ)


2 =

1  4absin2(θ/2)
k 8θ2 [0,2π]. (20)
By Parseval’s identity, P
q(P(1)
q )2 = P
q(P(2)
q )2, and hence S(1/2)(P(2)) = S(1/2)(P(1)) for
al l k 1.
10

--- Page 11 ---
(b) Exact sharp phase transition at αc = 1 /2 for NS = 2 : F or k = NS = 2 , P(1) =
(a2,2ab,b2) and P(2) = ( ab,a2 + b2,ab). Setting β := 1 /α >0, the five-term Dirichlet
polynomial
ϕ(β) :=
2X
q=0
(P(1)
q )β 
2X
q=0
(P(2)
q )β = ( a2)β + (2ab)β + (b2)β  (a2 + b2)β  2(ab)β (21)
has exactly three simple real zeros β 2 f0,1,2g for every p 2 (0,1/2), and no other real
zeros. Consequently, for every p2 (0,1/2) and every α> 0:
S(α)(P(2))  S(α)(P(1))
8
><
>:
>0 if α> 1/2 ( strict Mpemba crossing),
= 0 if α= 1 /2 ( exact Parseval degeneracy),
<0 if 0 <α< 1/2 ( no Mpemba crossing).
(22)
(c) Sharpness on homogeneous Bin(2,p) below α= 1 /2: While Hβ(Bin(N,p)) is strictly
increasing in p 2 (0,1/2) for β = 1 (Shepp–Olkin [ 28, 29]) and β = 2 (α = 1 /2),
monotonicity in p fails below α = 1 /2: at β = 5 (α = 1 /5), for the exact rational pair
p1 = 2 /5 <p2 = 9 /20 <1/2,
Z5(9/20) = 33374102497
1024000000000 > 61781
1953125 = Z5(2/5)
=) H5

Bin(2,9/20)

<H5

Bin(2,2/5)

, (23)
where Zβ(p) = (1  p)2β + (2 p(1  p))β + p2β (exact cleared integers 333741024970 >
323910369280).
Proof. Part (a) follows immediately from ja + beiθj2 = a2 + b2 + 2 abcos θ = jb + aeiθj2 =
1  4absin2(θ/2) (thm13) and Parseval’s identity P
q P2
q = 1
2π
R2π
0 jϕP (θ)j2 dθ.
F or part (b), direct algebraic expansion (thm13) gives ϕ(0) = 1 + 1 + 1  1  2 = 0 , ϕ(1) =
(a+ b)2  (a+ b)2 = 0 , and ϕ(2) = a4 + 4a2b2 + b4  (a2 + b2)2  2a2b2 = 0 . Since 0 < b < a,
the five positive bases satisfy the invariant strict orderings ( thm14)
a2 + b2 >a2 >ab>b 2, a 2 + b2 >2ab>ab.
Only the relative order of a2 and 2ab varies with p2 (0,1/2), giving three exhaustive regimes:
• a > 2b (0 < p < 1/3): descending bases (a2 + b2, a2, 2ab, ab, b2) have coeﬀicients
(1,+1,+1,2,+1) and hence V = 3 sign changes;
• a = 2 b (p = 1 /3): a2 = 2 ab merges into +2(a2)β, giving bases (a2 + b2, a2, ab, b2) with
coeﬀicients (1,+2,2,+1) and V = 3 sign changes;
• b < a <2b (1/3 < p <1/2): descending bases (a2 + b2, 2ab, a2, ab, b2) have coeﬀicients
(1,+1,+1,2,+1) and hence V = 3 sign changes.
By Lemma 4.1, ϕ(β) has at most 3 real zeros counted with multiplicity . Sincef0,1,2g are already
three distinct real zeros, each must be a simple zero, and ϕ(β) changes sign at β = 0 ,1,2 and
nowhere else! Because the strictly largest base is a2 + b2 with coeﬀicient 1, ϕ(β) < 0 for all
β >2. Flipping sign across the simple zeros 2 and 1 gives:
ϕ(β) <0 ( β >2), ϕ (β) >0 (1 <β <2), ϕ (β) <0 (0 <β <1).
Now S(α)(P(2))S(α)(P(1)) = Hβ(P(2))Hβ(P(1)) = 1
1−β log
P
q(P(2)
q )β/P
q(P(1)
q )β
for β 6= 1 .
When β >2 (0 < α <1/2), ϕ(β) <0 ) P(P(2)
q )β >P(P(1)
q )β and 1  β <0, so Hβ(P(2)) <
11

--- Page 12 ---
Hβ(P(1)). When β 2 (1,2) (1/2 < α <1), ϕ(β) > 0 and 1  β <0, so Hβ(P(2)) > Hβ(P(1)).
When β 2 (0,1) (α > 1), ϕ(β) < 0 and 1  β > 0, so again Hβ(P(2)) > Hβ(P(1)). At
β = 1 (α = 1 ), ϕ′(1) > 0 (as ϕ crosses from negative to positive at simple zero β = 1 ), and
H1(P(2))  H1(P(1)) = ϕ′(1) >0! This proves ( 22) for every α> 0 and every p2 (0,1/2).
Part (c) follows by exact rational evaluation of 2010Z5(p) = (20 n)10 + (2n(20 n))5 + n10
at n = 8 (323910369280) versus n = 9 (333741024970), verified in thm15 and C12. Since
1  β = 4 <0, Z5(9/20) >Z5(2/5) implies H5(Bin(2,9/20)) <H5(Bin(2,2/5)).
5 Theorem 4: Mixed-State Duality , d = 2 Deficits, d = 3 Break-
down, and ZK Replica
Finally , we resolve Open Question 1 of [ 1] by characterizing when mixed states obey index
inversion versus index preservation, proving exact universal inequalities in d= 2 together with
their simultaneous breakdown in d = 3 , and deriving exact K-sector ceilings and discrete ZK
replica identities.
Theorem 5.1 (Mixed-State Duality ,d= 2 Deficits, and d= 3 Breakdown).
(a) Exact mixed-state duality dichotomy:
• Pure-factorized (index-inverted) regime: If ρ = jϕihϕj 
 τ with global charge Q =
QA 
 I+ I
 QB and [τ,QB] = 0 , then for every α> 0,
S(α)(ρkρQ) = ∆ S(1/α)(ρ) = H1/α(fpqg), p q = hϕjΠ(A)
q jϕi. (24)
• Flat-twirl commuting (index-preserving) regime: If ρ = ρA 
 τ with [τ,QB] = 0
and flat pinching (ρA)QA = IdA/dA (in particular, any state with ρQ = Id/d), then
[ρ,ρQ] = 0 and for every α> 0,
S(α)(ρkρQ) = Dα(ρkρQ) = ∆ S(α)(ρ). (25)
Commutativity [ρ,ρQ] = 0 alone is insuﬀicient: on ρAB(3/4,1/2,1), [ρAB,(ρAB)Q] =
0 yet exp(S(2)) = 23 /16 differs from exp(∆S(2)) = 53 /40.
(b) Universal single-qubit ( d = 2 ) ordering and four exact polynomial deficits:
On a single qubit with non-degenerate charge Q = j1ih1j, for every state ρ with Bloch
vector (x,y,z ) (so ρQ = diag( 1+z
2 ,1−z
2 )), let s:=
p
1  z2 and t:=
p
1  x2  y2  z2 (so
0  t s 1). Then
S(1/2)(ρkρQ)  min

∆S(1/2)(ρ), ∆S(2)(ρ)

, S (2)(ρkρQ)  max

∆S(1/2)(ρ), ∆S(2)(ρ)

,
(26)
governed by four exact polynomial deficit factorizations:
(2  s2 + st)(1 + s)  2(1 + t) = (1  s)(s+ 2)(s t)  0 , S(1/2)  ∆S(1/2),
(27)
(2  t2)(2  s2 + st)  2(2  s2) = t(s t)(st+ 2)  0 , S(1/2)  ∆S(2),
(28)
(s2  t2)(2  s s2) = (1  s)(s+ 2)(s t)(s+ t)  0 , S(2)  ∆S(2),
(29)
(s+ s2  t2)(1 + t)  s(1 + s) = t(s t)(s+ t+ 1)  0 , S(2)  ∆S(1/2).
(30)
Equality holds in (28),(30) iff ρ is pure ( t= 0 ) or symmetric ( t= s), and in (27),(29) iff
ρ has flat twirl ( s= 1 , z= 0 ) or is symmetric ( t= s).
12

--- Page 13 ---
(c) Sharp d = 3 simultaneous breakdown of al l four inequalities: On the one-
parameter qutrit family ρw := wj+02ih+02j + (1  w)j1ih1j with j+02i = |0⟩+|2⟩√
2 and
Q= diag(0 ,1,2) (sectors f0g,f1g,f2g), al l four inequalities of (26) fail:
• At w = 1 /5: S(1/2) > ∆S(2) (certified by 17
p
2 < 33 () 578 < 1089) and
S(2) <∆S(1/2) (certified by 6 <5
p
2 () 36 <50);
• At w = 4 /5: S(1/2) > ∆S(1/2) (certified by 9
p
2 < 14 () 162 < 196) and
S(2) <∆S(2) (certified by 9/5 <17/9 () 81 <85).
(d) Universal K-sector pinching ceilings and exact ZK replica identity: If Q has K
distinct eigenspaces Π1,..., ΠK, then for every state ρ,
0  S(α)(ρkρQ)  log K (8α2 (0,1]), 0  ∆S(2)(ρ)  log K, (31)
both saturated by jψKi = K−1/2 PK
j=1 jji with unit vectors jji 2 ran(Πj). F urthermore, for
any finite cyclic symmetry ZK generated by U = e2πiQ/K (where Qhas integer eigenvalues
modulo K, so UK = I) and its ZK-twirl ρZK := K−1 PK−1
a=0 UaρU−a (which coincides
with the U(1)-pinching ρQ whenever the distinct eigenvalues of Q are incongruent modulo
K), for integers n  1,m  0 the two-parameter replica moment M(m,n)(ρkρZK ) :=
Tr[(ρm/2
ZK
ρρm/2
ZK
)n] = Tr[( ρρm
ZK )n] satisfies the exact finite-group identity
M(m,n)(ρkρZK ) = 1
Knm
X
{aj,k∈ZK}
Zn(m+1)
⃗δ(1),..., ⃗δ(n)
, (32)
where δ(j)
k := aj,k+1  aj,k (mod K) (0  k  m) with boundary pins aj,0 = aj,m+1 = 0 ,
and ZN (⃗b) := Tr
QN
ℓ=1 ρUbℓ

.
Proof. Part (a). When ρ= jϕihϕj
τ with [τ,QB] = 0 , ρQ = GQA(jϕihϕj)
τ. Additivity of S(α)
and Sα on tensor products cancels τ and reduces both sides of ( 24) to the pure-state identity
of [ 1]. When ρ = ρA 
 τ with (ρA)QA = IdA/dA, [ρA,(ρA)QA] = 0 and Tr((ρA)α
QA) = d1−α
A , so
S(α)(ρAkIdA/dA) = Dα(ρAkIdA/dA) = 1
α−1 log(dα−1
A Tr(ρα
A)) = log dA  Sα(ρA) = ∆ S(α)(ρA),
and tensoring with symmetric τ preserves all three quantities. On ρAB(3/4,1/2,1), (ρAB)Q =
3
8 I2  1
8 I2 commutes with ρAB, yet Tr(ρ2
AB(ρAB)−1
Q ) = 1 + 3
4 (1/4) + 1
4 (1) = 23 /16 6= 53 /40 (C13).
Part (b). F or a single qubit with Bloch vector (x,y,z ) (r2 = x2 + y2 + z2, s =
p
1  z2,
t =
p
1  r2), ρQ = diag( 1+z
2 ,1−z
2 ) has det ρQ = s2/4 and det ρ = t2/4. At s = 0 (z = 1,
t = 0 ), ρ = ρQ is symmetric so all four quantities vanish identically; for s >0, direct 2  2
algebra yields the four closed forms:
e−S(1/2)
= Tr(ρQρ) + 2
p
det ρQ det ρ= 2  s2 + st
2 , eS(2)
= 1 + s2  t2
s ,
e−∆S(1/2)
= 1 + t
1 + s, e∆S(2)
= 2  t2
2  s2 .
Clearing positive denominators converts e−S(1/2)
 e−∆S(1/2)
, e∆S(2)
e−S(1/2)
 1, eS(2)
 e∆S(2)
,
and eS(2)
 e∆S(1/2)
into ( 27)–(30), respectively . All four polynomial identities and their non-
negativity on 0  t s 1 are proved universally in thm16.
Part (c). On ρw = wj+02ih+02j + (1  w)j1ih1j with ρw,Q = diag( w/2,1  w,w/2), block
evaluation on f0,2g  f1g gives:
e−S(1/2)
=

1  w+ wp
2
2
, eS(2)
= 1 + w,
e∆S(2)
= w2 + (1  w)2
1
2 w2 + (1  w)2 , e∆S(1/2)
=
 p
2w+ p1  wpw+ p1  w
!2
.
13

--- Page 14 ---
Figure 3: Theorem 5.1: (a) Single-qubit Bloch-quadrant ordering landscape plotting S(2) 
max(∆S(1/2),∆S(2))  0, highlighting the pure-state index-inversion semicircle ( t = 0 ), the
flat-twirl index-preservation axis ( z = 0 ), and the symmetric zero axis ( rxy = 0 ). (b) Sharp
simultaneous breakdown of all four single-qubit inequalities in d = 3 on ρw = wj+02ih+02j +
(1w)j1ih1j, certified at w= 1 /5 and w= 4 /5, bounded above by the universal K = 2 pinching
ceiling ln 2.
At w = 1 /5: e−S(1/2)
e∆S(2)
= 33+8
√
2
50  34
33 < 1 () 17
p
2 < 33 () 578 < 1089, and
eS(2)
= 6 /5 < (6 + 4
p
2)/9 = e∆S(1/2)
() 6 < 5
p
2 () 36 < 50 (thm17). At w = 4 /5:
e−S(1/2)
e∆S(1/2)
= (9+4
√
2)2
225 < 1 () 9
p
2 < 14 () 162 < 196, and eS(2)
= 9 /5 < 17/9 =
e∆S(2)
() 81 <85 (thm18).
Part (d). F or any vectorjvi and ρ 0, expanding 0  P
1≤j<k≤Khvj(Πj Πk)ρ(Πj Πk)jvi =
KhvjρQjvi  hvjρjvi (the operator form of Lagrange’s identity proved in thm19) gives ρ KρQ.
Hence S(∞)(ρkρQ)  log K, and monotonicity of α7! S(α) [19] yields 0  S(α)(ρkρQ)  log K
for all α 2 (0,1]. F or ∆S(2), writing ρ = X†X and Aj = XΠj, Cauchy–Schwarz in Hilbert–
Schmidt norm gives kΠjρΠkk2
2 = Tr( AjA†
jAkA†
k)  k AjA†
jk2kAkA†
kk2 = kΠjρΠjk2kΠkρΠkk2,
whence Tr(ρ2) = P
j,k kΠjρΠkk2
2  (PK
j=1 kΠjρΠjk2)2  KPK
j=1 kΠjρΠjk2
2 = KTr(ρ2
Q) by
thm19, proving 0  ∆S(2)(ρ)  log K.
Finally , for ZK, ρQ = K−1 PK−1
a=0 UaρU−a. Substituting this finite average into each of
the nm factors of ρQ in Tr[(ρρm
Q )n] and collecting adjacent powers U−aj,k Uaj,k+1 = Uδ(j)
k with
aj,0 = aj,m+1 = 0 immediately yields ( 32) (formally verified for all 2  2 matrices under Z2 in
thm20 and over the exact cyclotomic field Q(ω) for Z3 in C16).
6 F ormal V erification and Reproducibility Audit
Every algebraic identity , exact rational witness, matrix invariant, and pure-integer inequality
supporting Theorems 2.1–5.1 has been independently machine-verified along three orthogonal
axes:
1. Constructive Lean 4.36.0 F ormalization: File lean/RenyiAsymmetryMpemba.lean
contains 20 theorems ( thm01–thm20) with zero external imports , zero sorry, zero grind,
zero Classical.choice, and zero warnings under lean with -DwarningAsError=true
(EXIT=0). Axiom inspection ( #print axioms ) confirms every theorem depends exclusively
on the constructive core axioms [propext, Quot.sound] (with thm15 depending on no
axioms at all).
14

--- Page 15 ---
2. AST-Audited Zero-Float V erifier: The pure-stdlib verifier ( verification/verify_
renyi_asymmetry.py) uses exact int and Fraction arithmetic (including exact Q(ω)
cyclotomic arithmetic for Z3), passes a self-enforcing AST zero-float audit (zero float
violations), and emits 16 canonical SHA-256 certificates ( C01–C16) with manifest digest:
MANIFEST SHA-256: 57f6d9f453cce79895bff08ac9f71c170f04dba3c41e6f4302555026ffb2a622
3. Adversarial T est Suite: File tests/test_adversarial.py executes 60 adversarial
pytest checks (60/60 passing) validating positive certificates, exact boundary thresholds,
negative no-violation controls (e.g., Petz D2 and sandwiched S(1/2) respecting DPI on the
same states where D3 and S(1/4) fail, and S(2) forbidding the spurious QME crossing),
AST tamper rejection, and SHA-256 tamper detection.
7 Discussion and Outlook
Our four theorems sharpen the resource-theoretic foundations of Rényi entanglement asymme-
try [ 1] in four concrete ways. First, Theorem 2.1 demonstrates that restricting QDPI to the
asymmetry manifold (ρ,ρQ) and U(1)-covariant (or even strongly symmetric) channels does not
widen the monotonicity window of any Rényi family by even an infinitesimal margin: ∆S(α)
fails for every α 6= 1 , Petz Dα fails immediately above α = 2 already on a single qubit, and
sandwiched S(α) fails immediately below α= 1 /2 already on a qutrit. Second, Theorem 3.1 sup-
plies a decisive operational warning for quantum Mpemba studies: because ∆S(α) (α6= 1 ) can
display a permanent, κ-independent crossing on states intertwined by a U(1)-covariant channel
Φkill, observing a Mpemba crossing exclusively in ∆S(2) is insuﬀicient to certify a resource-
theoretic Mpemba inversion unless corroborated by a monotone such as S(α) (α 1/2). Third,
Theorem 4.2 turns the ordered-SW AP transition of [ 1] into an exact theorem via Laguerre–
Descartes’ Rule of Signs, revealing how the breakdown of monotonicity below α= 1 /2 coincides
with both the loss of the staggered Mpemba crossing and the failure of homogeneous binomial
entropy monotonicity . F ourth, Theorem 5.1 maps the mixed-state geometry separating index
inversion from index preservation and shows that single-qubit universality is sharp at d = 2 ,
breaking simultaneously in d = 3 . Extending our Laguerre–Descartes analysis to arbitrary
even NS  4 and characterizing exact non-Abelian ( SU(2)) mixed-state duality laws remain
compelling directions for future work.
References
[1] Riccardo T ravaglino, Michele Mazzoni, and Pasquale Calabrese. Monotonic probes of asym-
metry and robustness of the quantum Mpemba effect, 2026. arXiv:2611.34853v1.
[2] Stephen D. Bartlett, T erry Rudolph, and Robert W. Spekkens. Reference frames, superse-
lection rules, and quantum information. Reviews of Modern Physics , 79:555, 2007.
[3] Joan A. V accaro, F. Anselmi, Howard M. Wiseman, and Kurt Jacobs. T radeoff between
extractable mechanical work, accessible entanglement, and ability to act as a reference
system, under arbitrary superselection rules. Physical Review A, 77:032114, 2008.
[4] Gilad Gour, Iman Marvian, and Robert W. Spekkens. Measuring the quality of a quantum
reference frame: The relative entropy of frameness. Physical Review A, 80:012307, 2009.
[5] Iman Marvian and Robert W. Spekkens. Extending Noether’s theorem by quantifying the
asymmetry of quantum states. Nature Communications, 5:3821, 2014.
15

--- Page 16 ---
[6] Eric Chitambar and Gilad Gour. Quantum resource theories. Reviews of Modern Physics ,
91:025001, 2019.
[7] Filiberto Ares, Sara Murciano, and Pasquale Calabrese. Entanglement asymmetry as a
probe of symmetry breaking. Nature Communications, 14:2036, 2023.
[8] Michael A. Nielsen and Isaac L. Chuang.Quantum Computation and Quantum Information.
Cambridge University Press, 2010.
[9] John W atrous. The Theory of Quantum Information . Cambridge University Press, 2018.
[10] Filiberto Ares, Sara Murciano, Eric V ernier, and Pasquale Calabrese. Lack of symmetry
restoration after a quantum quench: An entanglement asymmetry study . SciPost Physics ,
15:089, 2023.
[11] Sara Murciano, Filiberto Ares, Israel Klich, and Pasquale Calabrese. Entanglement asym-
metry and quantum Mpemba effect in the XY spin chain. Journal of Statistical Mechanics:
Theory and Experiment, 2024:013103, 2024.
[12] Colin Rylands, Katja Klobas, Filiberto Ares, Pasquale Calabrese, Sara Murciano, and
Bruno Bertini. Microscopic origin of the quantum Mpemba effect in integrable systems.
Physical Review Letters, 133:010401, 2024.
[13] Lata Kh Joshi, Johannes F ranke, Aniket Rath, Filiberto Ares, Sara Murciano, Florian
Kranzl, Rainer Blatt, Peter Zoller, Benoît V ermersch, Pasquale Calabrese, Christian F.
Roos, and Manoj K. Joshi. Observing the quantum Mpemba effect in quantum simulations.
Physical Review Letters, 133:010402, 2024.
[14] Filiberto Ares, Sara Murciano, Lorenzo Piroli, and Pasquale Calabrese. Entanglement
asymmetry study of black hole radiation. Physical Review D, 110:L061901, 2024.
[15] Filiberto Ares, Pasquale Calabrese, and Sara Murciano. The quantum Mpemba effects.
Nature Reviews Physics, 7:451, 2025.
[16] Pasquale Calabrese. The quantum Mpemba effect in closed systems: from theory to exper-
iment. Journal of Statistical Mechanics: Theory and Experiment , 2026:034002, 2026.
[17] Moshe Goldstein and Eran Sela. Symmetry-resolved entanglement in many-body systems.
Physical Review Letters, 120:200602, 2018.
[18] Y uya Kusuki, Sridip Pal, and Hiroyasu T ajima. Resource-theoretic quantifiers of weak and
strong symmetry breaking: Strong entanglement asymmetry and beyond, 2026.
[19] Martin Müller-Lennert, F rédéric Dupuis, Oleg Szehr, Serge F ehr, and Marco T omamichel.
On quantum Rényi entropies: A new generalization and some properties. Journal of
Mathematical Physics, 54:122203, 2013.
[20] Horacio Casini, Raúl Medina, Ignacio Salazar Landea, and Gonzalo T orroba. Rényi relative
entropies and renormalization group flows. Journal of High Energy Physics , 09:166, 2018.
[21] Dénes Petz. Quasi-entropies for finite quantum systems. Reports on Mathematical Physics,
23:57, 1986.
[22] Bruno Bertini, Katja Klobas, Mario Collura, Pasquale Calabrese, and Colin Rylands. Dy-
namics of charge fluctuations from asymmetric initial states.Physical Review B, 109:184312,
2024.
16

--- Page 17 ---
[23] M. Olivier, Filiberto Ares, and Pasquale Calabrese. Entanglement asymmetry and the
quantum Mpemba effect in inhomogeneous quenches, 2026.
[24] Konstantinos Chalas, Filiberto Ares, Colin Rylands, and Pasquale Calabrese. Multiple
crossing during dynamical symmetry restoration and implications for the quantum Mpemba
effect. Journal of Statistical Mechanics: Theory and Experiment , 2024:103101, 2024.
[25] Filiberto Ares, Colin Rylands, and Pasquale Calabrese. A simpler probe of the quantum
Mpemba effect in closed systems. Journal of Physics A: Mathematical and Theoretical ,
58:445302, 2025.
[26] Filiberto Ares, Vittorio Vitale, and Sara Murciano. Quantum Mpemba effect in free-
fermionic mixed states. Physical Review B, 111:104312, 2025.
[27] Alessandro Summer, Matteo Moroder, Laetitia P . Bettmann, Xhek T urkeshi, Iman Mar-
vian, and John Goold. Resource-theoretical unification of Mpemba effects: Classical and
quantum. Physical Review X, 16:011065, 2026.
[28] Lawrence A. Shepp and Ingram Olkin. Entropy of the sum of independent Bernoulli random
variables and of the multinomial distribution. Contributions to Probability, page 201, 1981.
[29] Erwan Hillion and Oliver Johnson. A proof of the Shepp–Olkin entropy concavity conjec-
ture. Bernoul li, 23:3638, 2017.
[30] Michele Mazzoni, Luca Capizzi, and Lorenzo Piroli. Breaking global symmetries with
locality-preserving operations. Physical Review Research, 8:L012056, 2026.
17
