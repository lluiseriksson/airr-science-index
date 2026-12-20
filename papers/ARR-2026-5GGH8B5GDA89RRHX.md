# Complete Continuous Delay Regions, Quantized Passive Memory, and Pick Tomography for Quantum Networks

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5GGH8B5GDA89RRHX/](https://airr.science/papers/ARR-2026-5GGH8B5GDA89RRHX/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5GGH8B5GDA89RRHX/ARR-2026-5GGH8B5GDA89RRHX-v2.pdf](https://airr.science/papers/ARR-2026-5GGH8B5GDA89RRHX/ARR-2026-5GGH8B5GDA89RRHX-v2.pdf)
- **AIRR Identifier:** `ARR-2026-5GGH8B5GDA89RRHX` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** passive quantum networks, Wigner-Smith delay, weak majorization, McMillan degree, rational inner functions, de Branges-Rovnyak Pick matrix, subspace transport, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 4.30/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265ggh8b5gda89rrhx.v2](https://n2t.net/ark:/77985/a1arr20265ggh8b5gda89rrhx.v2)

## How to Cite

> Lluis Eriksson (2026). Complete Continuous Delay Regions, Quantized Passive Memory, and Pick Tomography for Quantum Networks. AIRR.SCIENCE, ARR-2026-5GGH8B5GDA89RRHX (v2). https://airr.science/papers/ARR-2026-5GGH8B5GDA89RRHX/

```bibtex
@article{arr_2026_5ggh8b5gda89rrhx,
  author  = {Lluis Eriksson},
  title   = {{Complete Continuous Delay Regions, Quantized Passive Memory, and Pick Tomography for Quantum Networks}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5GGH8B5GDA89RRHX (v2)},
  url     = {https://airr.science/papers/ARR-2026-5GGH8B5GDA89RRHX/},
}
```

## Abstract

Lower bounds do not by themselves determine which resource profiles are physically attainable. We close the continuous inverse problem for passive subspace transport and pair it with an exact rational memory law and multi-frequency positive-kernel tomography. Let X, Y in C^N (k >= 1, N >= 2k) be rank-k subspaces with ordered canonical angles beta_1 >=... >= beta_k in [0, pi/2], and let q_j = int_0^Delta lambda_j(Q(t)) dt (Delta > 0) be the integrated leading eigenvalues of a positive-semidefinite Wigner-Smith generator Q(t) = -i S(t)^* dS/dt >= 0. Giving a self-contained proof of both necessity (via Rellich perturbation, reflection eigenangles, and an elementary off-diagonal spectral-spread bound) and sufficiency, we establish the exact equivalence: q is attainable iff 2*beta <=_w q. Every feasible profile admits an explicit piecewise-constant compiler using at most k+1 mutually commuting positive-semidefinite generators of rank at most k with constant ordered top spectrum q/Delta; we prove that the Caratheodory count k+1 is generically sharp within this signed-orbit compiler class even inside the physical canonical-angle Weyl chamber, which retains strictly positive k-dimensional Lebesgue measure. Analytic rationality introduces a transverse integer resource: for any 1 <= k <= N, distinct boundary frequencies zeta_0, zeta_1 in T, and fixed target subspaces X, Y_0, Y_1 in C^N, the least McMillan degree of an N x N rational inner matrix satisfying S(zeta_0)X = Y_0 and S(zeta_1)X = Y_1 is exactly r_beta = #{j: beta_j > 0} = k - dim(Y_0 cap Y_1), attained by an explicit closed-form real-parameter Blaschke-Hadamard construction that simultaneously saturates the continuous arc-action floor 2 sum_j beta_j. For N >= 2k, arbitrarily small full-rank rotations thus have vanishing continuous arc action (2 k eps -> 0) yet enforce a fixed k-state memory floor. A single fail-closed noisy projector certificate bounds both resources simultaneously. At L >= 1 distinct boundary frequencies, Wigner-Smith delays form only the block diagonal of a boundary de Branges-Rovnyak Pick matrix G >= 0 with rank G <= deg_McM(S), which is the Gram matrix of the frequency-excited internal states. An exact scalar pair at zeta = +-1 exhibits identical local delays Q_1(+-1) = Q_2(+-1) = 1 for degrees one and two while Pick spectra (2, 0) and (1 +- sqrt(3)/2) separate them cleanly. We derive a purely data-driven observable noise budget eta_G^obs yielding fail-closed Pick-rank bounds, passive-model falsification, and Eckart-Young reduction tails, plus a finite-dimensional transfer-delay dictionary explicitly separated from interacting mass-gap claims. Core algebraic, reflection, compiler-commutativity, Weyl-chamber, Blaschke-parameter, effective-rank, Example 6.2, observable-telescoping, and transfer-dictionary lemmas are machine-checked in standalone zero-Mathlib Lean 4.36.0 (32 audited declarations, 0 sorry, 0 warnings, 0 custom axioms), complemented by an AST-audited zero-float SymPy verifier (19 certificates, 8/8 pytest -W error) and a seeded adversarial audit of 2,240 randomized theorem interfaces at https://github.com/lluiseriksson/continuous-delay-quantized-passive-memory-v2 (tag v1.0.2; AIRR record https://airr.science/papers/ARR-2026-5GGH8B5GDA89RRHX/).

## Full Text

--- Page 1 ---
Complete Continuous Delay Regions, Quantized
Passive Memory, and Pick Tomography for Quantum
Networks
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
6 December 2026
Abstract
Lower bounds do not by themselves determine which resource profiles are physically
attainable. We close the continuous inverse problem for passive subspace transport and
pair it with an exact rational memory law and multi-frequency positive-kernel tomography.
Let X,Y ⊂ CN (k ≥ 1, N ≥ 2k) be rank-k subspaces with ordered canonical angles
β1 ≥···≥ βk ∈ [0,π/2], and let qj =
∫ ∆
0 λj(Q(t)) dt (∆ > 0) be the integrated leading
eigenvalues of a positive-semidefinite Wigner–Smith generator Q(t) = −iS(t)∗ ˙S(t) ⪰ 0.
Giving a self-contained proof of both necessity (via Rellich perturbation, reflection eigenangles,
and an elementary off-diagonal spectral-spread bound) and sufficiency, we establish the
exact equivalence q is attainable ⇐⇒ 2β ≺w q. Every feasible profile admits an explicit
piecewise-constant compiler using at most k + 1 mutually commuting positive-semidefinite
generators of rank at most k with constant ordered top spectrum q/∆; we prove that the
Carathéodory countk+1 is generically sharp within this signed-orbit compiler class even inside
the physical canonical-angle Weyl chamber, which retains strictly positive k-dimensional
Lebesgue measure.
Analytic rationality introduces a transverse integer resource. For any 1 ≤ k ≤ N,
distinct boundary frequencies ζ0,ζ1 ∈ T, and fixed target subspaces X,Y0,Y1 ⊂ CN, the
least McMillan degree of an N ×N rational inner matrix satisfying S(ζ0)X = Y0 and
S(ζ1)X = Y1 is exactly rβ = #{j : βj > 0} = k− dim(Y0 ∩Y1), attained by an explicit
closed-form real-parameter Blaschke–Hadamard construction that simultaneously saturates
the continuous arc-action floor 2 ∑ jβj. For N ≥ 2k, arbitrarily small full-rank rotations
thus have vanishing continuous arc action (2kε→ 0) yet enforce a fixed k-state memory floor.
A single fail-closed noisy projector certificate bounds both resources simultaneously.
At L ≥ 1 distinct boundary frequencies, Wigner–Smith delays form only the block
diagonal of a boundary de Branges–Rovnyak Pick matrix G⪰ 0 with rank G≤ degMcM(S),
which is the Gram matrix of the frequency-excited internal states. An exact scalar pair
at ζ = ±1 exhibits identical local delays Q1(±1) = Q2(±1) = 1 for degrees one and two
while Pick spectra (2, 0) and (1 ±
√
3/2) separate them cleanly. We derive a purely data-
driven observable noise budget ηobs G yielding fail-closed Pick-rank bounds, passive-model
falsification, and Eckart–Young reduction tails, plus a finite-dimensional transfer-delay
dictionary explicitly separated from interacting mass-gap claims. Core algebraic, reflection,
compiler-commutativity, Weyl-chamber, Blaschke-parameter, effective-rank, Example 6.2,
observable-telescoping, and transfer-dictionary lemmas are machine-checked in standalone
zero-Mathlib Lean 4.36.0 (32 audited declarations, 0 sorry, 0 warnings, 0 custom axioms),
complemented by an AST-audited zero-float SymPy verifier (19 certificates, 8/8 pytest -W
error) and a seeded adversarial audit of 2,240 randomized theorem interfaces at https:
//github.com/lluiseriksson/continuous-delay-quantized-passive-memory-v2 (tag
v1.0.2; AIRR record https://airr.science/papers/ARR-2026-5GGH8B5GDA89RRHX/).
Keywords: passive quantum networks; Wigner–Smith delay; weak majorization; McMillan
1
AIRR.SCIENCE  ·  ARR-2026-5GGH8B5GDA89RRHX v2  [Quantum Physics]  6 Dec 2026

--- Page 2 ---
degree; rational inner functions; de Branges–Rovnyak Pick matrix; subspace transport; Lean 4
formal verification.
1 Introduction: two resources hidden in one routing event
The preceding works in this passive-network research programme progressed from finite-sample
spectral-gap falsification and noncommuting architectural separation to decoherence suppression,
topological McMillan-degree calibration laws, robust spectral-switch speed limits, and a Finsler
Ky Fan delay hierarchy [10, 11, 6, 12, 7, 14] (later extended to action–memory diamonds and
multi-frequency spectral fan-out [5, 13, 8]). In [14], it was shown that transporting a rank-k
subspace through canonical angles β1 ≥···≥βk ∈ [0,π/2] constrains the integrated leading-
delay profile q = (q1,...,qk) of a passive-monotone unitary path by the weak-majorization
(Lorenz) law
2β ≺w q, 2
r∑
j=1
βj ≤
r∑
j=1
qj (r = 1,...,k). (1)
Every symmetric-gauge lower bound follows from (1). Two fundamental questions remained
open: first, whether (1) is merely a necessary obstruction or the complete attainable resource
region; and second, what additional constraints appear once the scattering trajectory is required
to be the boundary trace of a finite-degree rational inner quantum network.
We resolve both questions cleanly and make the entire proof chain self-contained:
1. Self-contained necessity and complete continuous attainability (Sections 2–3). We first give
a self-contained proof of (1) (Theorem 2.2), combining an elementary four-line reflection
bound for off-diagonal spectral spreads (Lemma 2.1) with Rellich analytic perturbation for
unitary curves. We then prove sufficiency (Theorem 3.1): every nonnegative decreasing
vector q ∈ Rk with 2β ≺w q is realized exactly by at most k + 1 mutually commuting,
positive-semidefinite piecewise-constant generators of rank at most k and constant ordered
top spectrum q/∆. Within this signed-orbit compiler class, k + 1 segments are generically
required even inside the physical canonical-angle Weyl chamber (Proposition 3.3).
2. Quantized two-node rational memory and action–memory separation (Section 4). Analytic
rationality adds an integer resource invisible to continuous speed limits: for fixed rank-k
subspaces X,Y0,Y1 ⊂ CN (1 ≤k≤N) and distinct boundary nodes ζ0,ζ1 ∈ T, the minimal
McMillan degree of a rational inner matrix sending X to Y0,Y1 is exactly the support size
rβ = #{j : βj > 0} = k− dim(Y0 ∩Y1) (Theorem 4.1). An explicit real-parameter Blaschke–
Hadamard compiler achieves both degMcM(S) = rβ and the minimal continuous arc action
2 ∑ j βj, exposing a sharp discontinuity between amplitude and support (Corollary 4.2).
3. Fail-closed joint projector certification (Section 5). From noisy rank-k projector estimates
ˆP0, ˆP1 with operator-norm tolerances η0,η1, Weyl’s singular-value bound simultaneously
certifies both the integer McMillan-degree floor and every continuous Lorenz prefix (Theo-
rem 5.1).
4. Multi-frequency Pick–Wigner–Smith tomography and observable noise certificates (Sections 6–
7). At L≥ 1 distinct boundary nodes ζ1,...,ζL ∈ T, the boundary de Branges–Rovnyak
Pick kernel
KS(z,w) = I−S(z)S(w)∗ 1 −z ¯w (2)
assembles into a positive-semidefinite block matrix G⪰ 0 of rank at most degMcM(S) whose
diagonal blocks are the unitarily conjugated Wigner–Smith proper delays UiQiU∗ i and
whose off-diagonal blocks record cross-frequency overlaps between excited internal states
(Theorem 6.1). Exact Example 6.2 exhibits degree-one and degree-two scalar inner networks
2

--- Page 3 ---
with identical local delays Q1(±1) = Q2(±1) = 1 yet Pick ranks 1 and 2. Using an exact
noncommutative telescoping identity, Theorem 7.1 establishes a purely data-driven observable
noise threshold ηobs G for robust Pick-rank certification and passive-model falsification, while
Corollary 7.2 yields unavoidable Eckart–Young spectral-tail lower bounds in measured Gram
coordinates.
5. Restricted finite-dimensional transfer-delay dictionary (Section 8). Proposition 8.1 records
the exact Schur-to-inner dictionary linking finite-dimensional positive contractions 0 <
T = e−H < I to Wigner–Smith Poisson kernels and coth(H/2) zero-frequency caps, ex-
plicitly scoped as a finite-dimensional reparametrization rather than a mass-gap proof
(Limitation 8.2).
Priority audit and precise scope. The underlying mathematical tools are classical, and
we keep the attribution boundary explicit: weak majorization and signed permutahedra belong
to majorization theory [19]; unitarily invariant Grassmann metrics are due to Qiu, Zhang, and
Li [22] (with a recent projector-holonomy treatment by Huang [17]); Hermitian spectral-spread
block inequalities are due to Massey, Stojanoff, and Zárate [20]; analytic eigenperturbation
is Rellich’s theorem [18]; boundary Schur interpolation and de Branges–Rovnyak spaces are
established theories [4, 3]; minimal passive realizations follow classical linear-system theory
[21, 16, 1]; general minimum-degree rational matrix interpolation predates this work [2]; and a
recent Naimark realization theory computes McMillan degree from positive choice sequences [15].
Our contribution is the exact attainable continuous delay region and commuting signed-orbit
compiler (with Weyl-chamber Carathéodory sharpness), the explicit closed-form two-subspace
McMillan-degree quantization theorem, their joint fail-closed noisy projector certificate, and
the operational Pick–Wigner–Smith memory tomography with observable noise bounds and
local-delay blindness witness.
2 Setup and self-contained proof of the necessary Lorenz law
Fix integers k ≥ 1 and N ≥ 2k, and a real interval length ∆ > 0. Let X,Y ⊂ CN be k-
dimensional subspaces with orthogonal projections PX,PY, and let β1 ≥···≥ βk ∈ [0,π/2]
be their ordered canonical (principal) angles, defined so that the k largest singular values of
(I−PX)PY are sin β1 ≥···≥ sin βk ≥ 0 (and the remaining N −k singular values are zero).
For any Hermitian matrix H ∈ CN×N with ordered eigenvalues λ1(H) ≥···≥λN(H), define
its first k spectral spreads (well-defined and disjoint-indexed since N ≥ 2k) by
sj(H) := λj(H) −λN+1−j(H), j = 1,...,k. (3)
Notice that s1(H) ≥···≥sk(H) ≥ 0, and whenever H ⪰ 0 we have λN+1−j(H) ≥ 0 and hence
sj(H) ≤λj(H) for all 1 ≤j ≤k.
Let S : [0, ∆] →U(N) be an absolutely continuous unitary path (with ˙S ∈L1([0, ∆], CN×N))
transporting X to Y, meaning S(0)X = X and S(∆)X = Y. Its Hermitian generator (Wigner–
Smith delay operator when t is a frequency parameter) is
Q(t) := −iS(t)∗ ˙S(t), t∈ [0, ∆] a.e. (4)
We call the path passive-monotone if Q(t) ⪰ 0 almost everywhere on [0, ∆]. Its integrated
leading-delay profile is the nonnegative decreasing vector q = (q1,...,qk) ∈ Rk defined by
qj :=
∫ ∆
0
λj(Q(t)) dt, q1 ≥···≥qk ≥ 0. (5)
3

--- Page 4 ---
To make the present manuscript completely self-contained (eliminating any unproved external
dependency on [14]), we prove the necessity of (1) directly in two elementary steps: first the off-
diagonal spectral-spread inequality of Massey–Stojanoff–Zárate [20], and then the Grassmannian
Lorenz path-length inequality.
Lemma 2.1 (Off-diagonal block spectral-spread inequality). Let N ≥ 2k≥ 2, let P ∈ CN×N be
an orthogonal projection of rank k, and let H ∈ CN×N be Hermitian. Let B := PH(I−P ) and
let σ1(B) ≥···≥σk(B) ≥ 0 be the k leading singular values of B. Then for every r∈{1,...,k},
2
r∑
j=1
σj(B) ≤
r∑
j=1
sj(H). (6)
In particular, if H ⪰ 0, then 2 ∑r j=1 σj(B) ≤∑r j=1 λj(H).
Proof. Set the Hermitian unitary reflection J := 2P −I ∈ U(N) (J∗ = J = J−1). In an
orthonormal basis adapted to ran P ⊕ ran(I−P ), writing H =
(H11 B0
B∗ 0 H22
)
with B0 ∈ Ck×(N−k)
(whose singular values match σ1(B),...,σk(B) since N −k≥k), we have the exact identity
H−JHJ =
(
0 2B0
2B∗ 0 0
)
.
The eigenvalues of this block off-diagonal Hermitian matrix are ±2σ1(B),...,±2σk(B) together
with N − 2k zeros. Consequently, its r largest eigenvalues are 2σ1(B),..., 2σr(B). By Ky Fan’s
maximum principle,
2
r∑
j=1
σj(B) =
r∑
j=1
λj(H−JHJ) = max U∗U=Ir
(
tr(U∗HU) − tr((JU)∗H(JU)) ) ,
where the maximum runs over N ×r isometries U. Since J is unitary, JU is also an N ×r
isometry. Applying Ky Fan’s maximum principle to tr(U∗HU) and minimum principle to
tr((JU)∗H(JU)) yields
tr(U∗HU) ≤
r∑
j=1
λj(H), tr((JU)∗H(JU)) ≥
r∑
j=1
λN+1−j(H),
which gives (6). When H ⪰ 0, λN+1−j(H) ≥ 0, so sj(H) ≤λj(H).
Theorem 2.2 (Self-contained Lorenz necessity law). Let k ≥ 1, N ≥ 2k, ∆ > 0, and let
S : [0, ∆] → U(N) be absolutely continuous with S(0)X = X, S(∆)X = Y, and Hermitian
generator Q(t) = −iS(t)∗ ˙S(t). Then for every r∈{1,...,k},
2
r∑
j=1
βj ≤
∫ ∆
0
r∑
j=1
sj(Q(t)) dt. (7)
If moreover Q(t) ⪰ 0 almost everywhere on [0, ∆], then
2
r∑
j=1
βj ≤
r∑
j=1
qj (r = 1,...,k), (8)
that is, 2β ≺w q.
Proof. We first prove (7) when Q(t) is real-analytic (e.g. a matrix polynomial) on [0, ∆], and
then pass to general Q∈L1([0, ∆]).
4

--- Page 5 ---
Step 1: Real-analytic generators. Assume Q is real-analytic on [0, ∆], so the unique unitary
solution of ˙S = iSQ, S(0) = S0, is real-analytic on [0, ∆]. Put P (t) := S(t)PXS(t)∗ and the
reflection curve J(t) := 2P (t) −I ∈ U(N), with endpoints J0 = 2PX −I and J1 = 2PY −I.
Define the real-analytic unitary curve W (t) := J0J(t) (W (0) = I, W (∆) = J0J1) and its
Hermitian generator K(t) := −iW (t)∗ ˙W (t) = −iJ(t) ˙J(t) = −2iJ(t) ˙P (t).
For any t0 ∈ [0, ∆], pick α ∈ R such that −eiα /∈ σ(W (t0)). On a neighborhood of
t0, the Cayley transform A(t) := i(eiαI + W (t))−1(eiαI − W (t)) is a real-analytic family
of Hermitian matrices. By Rellich’s analytic perturbation theorem [18, Ch. II, Thm. 6.1],
A(t) admits real-analytic eigenvalue branches µa(t) and a real-analytic unitary eigenbasis
V (t), yielding real-analytic eigenphase branches ϕa(t) = α + 2 arctan(µa(t)) satisfying W (t) =
V (t) diag(eiϕ1(t),...,eiϕN(t))V (t)∗. Covering compact [0, ∆] by finitely many such neighborhoods
and matching continuous phase branches from ϕa(0) = 0 produces continuous, piecewise real-
analytic eigenphases ϕ1,...,ϕN : [0, ∆] → R and a piecewise real-analytic unitary eigenframe
V (t) (changing at finitely many junctions by permutations and unitary rotations within any
degenerate eigenspace, which leaves the continuous eigenphases ϕa(t) and the smooth diagonal
velocity identity on each open subinterval unaffected).
On every smooth subinterval, writing Λ(t) = diag(eiϕa(t)) and differentiating W = V ΛV∗
gives
V∗KV = −iV∗(V Λ∗V∗)( ˙V ΛV∗ + V ˙ΛV∗ + V Λ ˙V∗)V
= diag( ˙ϕ1,..., ˙ϕN) −i ( Λ∗(V∗ ˙V )Λ −V∗ ˙V ) .
Since the (a,a) entry of Λ∗MΛ −M is e−iϕaMaaeiϕa −Maa = 0, we obtain the exact diagonal
velocity identity (V (t)∗K(t)V (t))aa = ˙ϕa(t) for every a = 1,...,N.
Fix r ∈ {1,...,k}, any index subset A ⊂ {1,...,N} of cardinality 2r, and any signs
εa ∈{±1} (a∈A). Letting UA(t) ∈ CN×2r select the columns of V (t) indexed by A and setting
Dε := diag(εa)a∈A, von Neumann’s trace inequality and singular-value interlacing give
∑
a∈A
εa ˙ϕa(t) = tr ( DεUA(t)∗K(t)UA(t) ) ≤∥UA(t)∗K(t)UA(t)∥1
=
2r∑
j=1
σj
(
UA(t)∗K(t)UA(t) ) ≤ 2r∑
j=1
σj(K(t)).
Now inspect σj(K(t)). Since J(t) is unitary and ˙P (t) = i[H(t),P (t)] with H(t) := S(t)Q(t)S(t)∗,
the off-diagonal block of ˙P (t) in ran P (t) ⊕ ran(I −P (t)) is Z(t) := P (t) ˙P (t)(I −P (t)) =
−iP (t)H(t)(I−P (t)). Because ˙P (t) is Hermitian and purely off-diagonal in this splitting, its
nonzero singular values occur in equal pairs σ1(Z(t)),σ1(Z(t)),...,σk(Z(t)),σk(Z(t)). Hence
K(t) = −2iJ(t) ˙P (t) satisfies
2r∑
j=1
σj(K(t)) = 2
2r∑
j=1
σj( ˙P (t)) = 4
r∑
j=1
σj(Z(t)) = 4
r∑
j=1
σj
(
P (t)H(t)(I−P (t))
)
.
Integratingover [0, ∆] withεa := +1 ifϕa(∆) ≥ 0 andεa := −1 ifϕa(∆) < 0, andnotingthateach
principaleigenangleθa(∆) ∈ (−π,π] ofW (∆) = J0J1 satisfies|θa(∆)| = minm∈Z |ϕa(∆)−2πm|≤
|ϕa(∆)|, we obtain
∑
a∈A
|θa(∆)|≤
∑
a∈A
|ϕa(∆)|≤ 4
∫ ∆
0
r∑
j=1
σj
(
P (t)H(t)(I−P (t))
)
dt.
By the CS decomposition of (PX,PY ), in each 2D principal plane span{ej,fj} we have J0 =( 1 0
0 −1
)
and J1 =
( cos 2βj − sin 2βj
− sin 2βj − cos 2βj
)
, so J0J1 =
( cos 2βj − sin 2βj
sin 2βj cos 2βj
)
has eigenvalues e±2iβj (and 1 on
the remaining N − 2k directions). Choosing A to be the 2r eigenvalue indices corresponding
5

--- Page 6 ---
to e±2iβ1 ,...,e±2iβr gives ∑ a∈A|θa(∆)| = 4 ∑r j=1 βj. Dividing by 2 and applying Lemma 2.1
(using λ(H(t)) = λ(Q(t))) yields (7).
Step 2: General absolutely continuous paths. For general Q∈L1([0, ∆]), choose a sequence
of Hermitian matrix polynomials Qm →Q in L1([0, ∆]), and let Sm solve ˙Sm = iSmQm with
Sm(0) = S(0). Differentiating Sm(t)S(t)∗ using ˙Sm = iSmQm and ˙S∗ = −iQS∗ gives
d
dt
(
Sm(t)S(t)∗) = iSm(t) ( Qm(t) −Q(t) ) S(t)∗ a.e. on [0, ∆].
Since Sm(0)S(0)∗ = I, integrating over [0, ∆] and using unitary invariance yields
∥Sm(∆) −S(∆)∥op = ∥Sm(∆)S(∆)∗−I∥op ≤
∫ ∆
0
∥Qm(t) −Q(t)∥op dt→ 0,
so the canonical angles β(m) between X and Sm(∆)X converge to β. By Weyl’s inequality,
|sj(Qm(t)) −sj(Q(t))|≤ 2∥Qm(t) −Q(t)∥op, so
∫ ∆
0 sj(Qm(t)) dt→
∫ ∆
0 sj(Q(t)) dt. Passing to
the limit m→∞ proves (7) for all absolutely continuous paths; (8) then follows immediately
because Q(t) ⪰ 0 implies sj(Q(t)) ≤λj(Q(t)) a.e.
3 The complete continuous delay region
Write Bk for the hyperoctahedral group of k×k signed permutation matrices (|Bk| = 2kk!). A
classical orbit-polytope characterization of weak majorization [19] states that for nonnegative
decreasing vectors x,q∈ Rk,
x≺w q ⇐⇒ x∈ conv{Rq : R∈Bk}. (9)
The signs in Bk, which drop out of symmetric gauge functions, acquire direct dynamical meaning
in passive subspace transport: flipping a sign reverses rotation within a principal plane while
preserving positive proper delay.
Theorem 3.1 (Complete positive-delay region). Let k≥ 1, N ≥ 2k, ∆ > 0, and let q∈ Rk be
nonnegative and decreasing (q1 ≥···≥qk ≥ 0). There exists an absolutely continuous unitary
path S : [0, ∆] → U(N) with S(0)X = X, S(∆)X = Y, Q(t) = −iS(t)∗ ˙S(t) ⪰ 0 a.e., and
integrated leading-delay profile (5) equal to q if and only if
2β ≺w q. (10)
Whenever (10) holds, there exists such a path with all four properties simultaneously:
1. at most k + 1 piecewise-constant segments;
2. rank Q(t) = #{j : qj > 0}≤k on every segment;
3. (λ1(Q(t)),...,λk(Q(t))) = q/∆ almost everywhere on [0, ∆];
4. all segment generators mutually commute.
The exact same equivalence holds if q denotes the integrated vector of the first k spectral spreads∫ ∆
0 sj(Q(t)) dt of an arbitrary (not necessarily positive) Hermitian generator Q(t).
Proof. Necessity for both positive generators and general Hermitian generators is Theorem 2.2.
For sufficiency, assume 2β ≺w q. By (9) and Carathéodory’s theorem in Rk, there exist an
integer m≤k + 1, nonnegative weights t1,...,tm ≥ 0 summing to 1, and signed permutation
matrices R1,...,Rm ∈Bk such that
2β =
m∑
s=1
tsRsq. (11)
6

--- Page 7 ---
By the CS decomposition of (X,Y ) in CN (N ≥ 2k), choose mutually orthogonal principal pairs
{ej,fj}k j=1 such that
X = span{ej}k j=1, Y = span{cos βj ej − sin βj fj}k j=1.
Write (Rsq)j = εs,jqπs(j) with εs,j ∈{±1} and πs ∈Sk. Partition [0, ∆] into m subintervals of
lengths ts∆ (omitting any zero-weight segment). On segment s, define the constant generator
Qs := ⨁k j=1 Qs,j ⊕ 0N−2k, where in the 2D plane span{ej,fj} we set
Qs,j := qπs(j) 2∆
(
1 −iεs,j
iεs,j 1
)
. (12)
Each 2 × 2 block Qs,j is Hermitian with trace qπs(j)/∆ and determinant 0, hence positive
semidefinite with eigenvalues {qπs(j)/∆, 0}. Thus Qs ⪰ 0 has rank equal to #{j : qj > 0}≤k,
ordered top k eigenvalues q/∆ on every segment, and at least N−k≥k zero eigenvalues (so its
first k spectral spreads sj(Qs) = λj(Qs) −λN+1−j(Qs) also equal qj/∆).
Within each fixed plane span{ej,fj}, the normalized matrices 1 2 ( 1 −i i 1 ) and 1 2 ( 1 i −i 1 ) are
complementary orthogonal rank-one projections whose product is identically zero; hence Qs,j and
Qs′,j commute for all s,s′. Blocks in distinct orthogonal planes also commute, so [Qs,Qs′] = 0
for all s,s′.
Finally, in plane j, exp(its∆Qs,j)ej = eitsqπs(j)/2(cos( 1 2 tsεs,jqπs(j)) ej − sin( 1 2 tsεs,jqπs(j)) fj).
Because all segment blocks commute, the cumulative signed rotation angle in plane j is
1
2
m∑
s=1
tsεs,jqπs(j) = βj
by (11), so each principal basis vector ej maps to cos βj ej − sin βj fj up to a per-plane scalar
phase, giving exact subspace equality S(∆)X =
(∏m
s=1 eits∆Qs ) X = Y, while the integrated
leading-eigenvalue (and spectral-spread) profile is ∑m s=1 ts∆(q/∆) = q.
Definition 3.2 (Signed-orbit compiler class). For fixed subspaces X,Y ⊂ CN (N ≥ 2k) with a
chosen CS principal-plane frame {ej,fj}k j=1, profile q1 ≥···≥qk ≥ 0, and duration ∆ > 0, the
signed-orbit compiler class consists of all finite piecewise-constant paths on [0, ∆] with segment
durations ts∆ (ts > 0, ∑m s=1 ts = 1) and segment generators Qs = ⨁k j=1 Qs,j ⊕ 0N−2k of the
block form (12) indexed by signed permutations Rs ∈Bk, realizing the direct canonical-angle
target 2β = ∑m s=1 tsRsq (without 2πZk plane-winding shifts).
Proposition 3.3 (Sharpness within signed-orbit compilation inside the physical Weyl chamber).
Let q∈ Rk satisfy q1 >···>qk > 0, and let
Wk := {x∈ Rk : π≥x1 ≥x2 ≥···≥xk ≥ 0}
denote the physical canonical-angle Weyl chamber for x = 2β. Then conv(Bkq) ∩Wk has
strictly positive k-dimensional Lebesgue measure at least min(qk,π)k/k! > 0, and almost every
2β ∈ conv(Bkq) ∩Wk requires all k + 1 vertices in any convex representation (11). Consequently,
the k + 1 segment count of Theorem 3.1 cannot be lowered uniformly within the signed-orbit
compiler class.
Proof. For every coordinate xj ∈ [−qj,qj] (j = 1,...,k), the exact convex decomposition
xj = qj+xj 2qj qj + qj−xj 2qj (−qj) has nonnegative weights summing to 1. Taking the product of these
weights acrossj = 1,...,k expresses every point of the axis-aligned hyperrectangle [−q1,q1]×···×
[−qk,qk] as a convex combination of the 2k sign-flip vertices {(ε1q1,...,εkqk) : ε∈{±1}k}⊂Bkq.
Setting ρ := min(qk,π) > 0, the open simplex Ωρ := {x∈ Rk : ρ>x1 >···>xk > 0} satisfies
Ωρ ⊂ [0,qk]k ∩Wk ⊂ conv(Bkq) ∩Wk,
7

--- Page 8 ---
so volk(conv(Bkq)∩Wk) ≥ volk(Ωρ) = ρk/k! > 0. Meanwhile, the subset of conv(Bkq) expressible
as a convex combination of at most k vertices of Bkq is a finite union of simplices of dimension at
most k−1, hence has k-dimensional Lebesgue measure zero. Its intersection with conv(Bkq)∩Wk
therefore also has measure zero.
Remark 3.4. Proposition 3.3 is sharp within signed-orbit compilation, not for unrestricted
single-segment positive generators. Already for k = 1, tilting the eigenbasis of a single rank-one
positive generator Q = (q/∆)vv∗ relative to X can realize interior angles 2β <q in one segment
by trading excess rotation for a dynamical phase.
4 Quantized passive memory: two-node McMillan degree
Continuous speed limits see only the amplitude of β. Analytic rationality exposes a transverse,
integer-valued resource. Recall that a rational matrix function S : D → CN×N is rational inner if
it is analytic on the open unit disk D and has unitary boundary values S(ζ) ∈U(N) for all ζ ∈ T
(equivalently, all finite poles of S lie strictly outside the closed unit disk D = {z∈ C : |z|≤ 1},
with e.g. S(z) = z having its pole at ∞, so S is automatically analytic everywhere on T). Its
McMillan degree degMcM(S) is the minimal state-space dimension n of a minimal realization
S(z) = D + zC(I −zA)−1B with A ∈ Cn×n, which for square rational inner functions is
equivalently the state dimension of a minimal conservative unitary colligation [21, 16] and
satisfies the global sum rule
∫
T tr Q(θ) dθ = 2π degMcM(S).
Theorem 4.1 (Exact two-node McMillan-degree quantization). Fix integers 1 ≤k≤N, two
distinct boundary nodes ζ0 = eiθ0 and ζ1 = eiθ1 in T (θ0 <θ1 <θ0 + 2π), and three fixed rank-k
subspaces X,Y0,Y1 ⊂ CN. Let β1 ≥···≥βk ∈ [0,π/2] be the canonical angles between Y0 and
Y1, and let
rβ := #{j ∈{1,...,k} : βj > 0} = k− dim(Y0 ∩Y1). (13)
Then among all N ×N rational inner matrices S (regular at ζ0,ζ1) satisfying S(ζ0)X = Y0 and
S(ζ1)X = Y1,
min degMcM(S) = rβ. (14)
Moreover, an explicit degree-rβ rational inner construction simultaneously attains the continuous
trace-action floor
∫
I
tr Q(θ) dθ = 2
k∑
j=1
βj (15)
on the positively oriented arc I = [θ0,θ1] ⊂ T from ζ0 to ζ1 (either geometric arc may be selected
by ordering the two nodes accordingly).
Proof. Lower bound. Let S be any N ×N rational inner matrix satisfying S(ζ0)X = Y0 and
S(ζ1)X = Y1, with n = degMcM(S) and minimal realization S(z) = D + zC(I −zA)−1B
(A∈ Cn×n). The resolvent identity gives
S(ζ1) −S(ζ0) = (ζ1 −ζ0) C(I−ζ1A)−1(I−ζ0A)−1B, (16)
whence rank(S(ζ1) −S(ζ0)) ≤ n. Restricting to the k-dimensional subspace X, the kernel
K0 := ker
(
(S(ζ1) −S(ζ0))|X
)
has dimension at least k−n. Every x ∈ K0 satisfies S(ζ0)x =
S(ζ1)x ∈ Y0 ∩Y1; since S(ζ0) is unitary, dim(Y0 ∩Y1) ≥ dim K0 ≥ k−n, which yields n ≥
k− dim(Y0 ∩Y1) = rβ.
Explicit degree-rβ upper bound and phase alignment. Let d0 := dim(Y0 ∩Y1) = k−rβ. Since
dim(Y0 + Y1) = 2k−d0 = d0 + 2rβ ≤ N, the CS decomposition of (Y0,Y1) in CN supplies
8

--- Page 9 ---
an orthonormal basis {u1,...,ud0 } of Y0 ∩Y1 and rβ mutually orthogonal 2D principal planes
span{ej,fj} (j = 1,...,rβ, all orthogonal to Y0 ∩Y1) such that
Y0 = span{u1,...,ud0 ,e1,...,erβ},
Y1 = span{u1,...,ud0 , cos β1e1 + sin β1f1,..., cos βrβerβ + sin βrβfrβ}.
Define the phase-aligned unit vectors ˜fj := ifj (j = 1,...,rβ), so that cos βjej −i sin βj ˜fj =
cos βjej + sin βjfj ∈Y1.
Letϕ := (θ1−θ0)/2 ∈ (0,π) be half the lengthof the arcI = [θ0,θ1], and letζmid := eiθmid with
θmid := (θ0 + θ1)/2. For each j ∈{1,...,rβ} (where βj ∈ (0,π/2]), set τβ,j := tan(βj/2) ∈ (0, 1],
τϕ := tan(ϕ/2) > 0, and the explicit real Blaschke parameter (the zero in rotated coordinates
w = z¯ζmid, corresponding to the finite pole z = ζmid/aj ∈ C \ D, or at ∞ when aj = 0)
aj := τβ,j −τϕ τβ,j + τϕ ∈ (−1, 1), so that 1 + aj 1 −aj = tan(βj/2) tan(ϕ/2) . (17)
Define the degree-one scalar disk automorphism
bj(z) := eiβj z¯ζmid −aj
1 −ajz¯ζmid . (18)
Because e±iϕ = 1±iτϕ 1∓iτϕ , direct substitution into (17)–(18) gives e±iϕ−aj 1−aje±iϕ = 1±iτβ,j 1∓iτβ,j = e±iβj, and
therefore
bj(ζ0) = 1, bj(ζ1) = e2iβj.
With the unitary Hadamard matrix H2 := 2−1/2( 1 1 1 −1 ) , form the degree-one 2 × 2 rational inner
block
Rj(z) := H2 diag
(
1,bj(z)
)
H2 = 1 2
(
1 + bj(z) 1 −bj(z)
1 −bj(z) 1 + bj(z)
)
. (19)
Then Rj(ζ0) = I2 and Rj(ζ1)
(1
0
)
= eiβj ( cos βj −i sin βj ) . Now assemble the N ×N unitary frame
W :=
[
e1, ˜f1,...,erβ, ˜frβ,u1,...,ud0 ,w1,...,wN−d0−2rβ
]
∈U(N),
pick any constant unitary U0 ∈U(N) satisfying U0X = Y0, and define
S(z) := W
(
R1(z) ⊕···⊕Rrβ(z) ⊕IN−2rβ
)
W∗U0. (20)
Because left/right constant unitaries preserve innerness and McMillan degree, S is rational inner
of degree ∑rβ j=1 degMcM(Rj) = rβ. At ζ0, S(ζ0)X = INU0X = Y0. At ζ1, R(ζ1)uℓ = uℓ for all
ℓ≤d0 and R(ζ1)ej = eiβj(cos βjej −i sin βj ˜fj) = eiβj(cos βjej + sin βjfj) for all j ≤rβ, whence
S(ζ1)X = Y1.
Finally, the Wigner–Smith trace of S(eiθ) is the sum of the scalar phase derivatives (Poisson
kernels) of b1,...,brβ:
tr Q(θ) =
rβ∑
j=1
1 −a2 j
1 − 2aj cos(θ−θmid) + a2 j .
Because d du [ 2 arctan ( 1+aj 1−aj tan u 2 )] = 1−a2 j 1−2aj cos u+a2 j for u∈ (−π,π), integrating over I = [θmid −
ϕ,θmid + ϕ] via (17) yields
∫
I
tr Q(θ) dθ =
rβ∑
j=1
4 arctan
(1 + aj
1 −aj
tan ϕ 2 ) = rβ∑ j=1 4 arctan ( tan(βj/2) ) = 2 k∑ j=1 βj.
9

--- Page 10 ---
To confirm that 2 ∑k j=1 βj is indeed the continuous passive trace-action floor for every 1 ≤k≤N
(including k≤N < 2k and Y0 ̸= X), note that for any passive-monotone path S(eiθ) transporting
X to Y0 at ζ0 and Y1 at ζ1, the re-anchored padded path ~S(θ) := ( S(eiθ)S(ζ0)∗) ⊕Ik acts in CN+k
(where N + k ≥ 2k), satisfies ~S(θ0)Y0 = Y0 and ~S(θ1)Y0 = Y1, preserves the canonical angles
β, and has positive-semidefinite generator ~Q(θ) = ( S(ζ0)Q(θ)S(ζ0)∗) ⊕ 0k with identical trace
tr ~Q(θ) = tr Q(θ) ≥∑k j=1 λj( ~Q(θ)). Applying Theorem 2.2 to ~S at r = k yields ∫ I tr Q(θ) dθ≥
2 ∑k j=1 βj.
Corollary 4.2 (Topological complementarity and action–memory separation). Every degree-
minimal construction in Theorem 4.1 stores exactly
∫
T\I
tr Q(θ) dθ = 2πrβ − 2
k∑
j=1
βj (21)
of its total circle trace action outside the active arc I. In particular, whenever N ≥ 2k (so full-rank
rotations with Y0 ∩Y1 = {0} exist), for isotropic small rotations β1 = ··· = βk = ε∈ (0,π/2],
min degMcM(S) = k while inf
∫
I
tr Q(θ) dθ = 2kε ε→0+ −−−−→ 0. (22)
Proof. Because
∫
T tr Q(θ) dθ = 2π degMcM(S) = 2πrβ, subtracting (15) gives (21); setting
βj = ε> 0 gives rβ = k and (22).
Figure 2(a) visualizes this discontinuity: continuous action vanishes linearly with ε, whereas
rational memory stays quantized at k and pushes the entire 2πk− 2kε topological delay budget
onto the complementary arc T \I.
5 One noisy projector measurement certifies both resources
Let P0,P1 be the rank-k orthogonal projections onto Y0,Y1 ⊂ CN (1 ≤k ≤N), and suppose
finite-sample tomography yields rank-k orthogonal projections ˆP0, ˆP1 satisfying
∥ˆP0 −P0∥op ≤η0, ∥ˆP1 −P1∥op ≤η1. (23)
Let ˆs1 ≥···≥ ˆsk ≥ 0 be the k largest singular values of ˆA := (I− ˆP0) ˆP1.
Theorem 5.1 (Fail-closed joint certificate). Set η := η0 + η1 and define the certified canonical-
angle lower bounds
βcert j := arcsin ( min { 1, [ˆsj −η]+ }) , j = 1,...,k, (24)
where [x]+ := max(0,x). On the event (23), every N×N rational inner S realizing S(ζ0)X = Y0
and S(ζ1)X = Y1 obeys
degMcM(S) ≥ #{j ∈{1,...,k} : ˆsj >η}, (25)
and, whenever N ≥ 2k, every passive-monotone path along the positively oriented arc I from ζ0
to ζ1 obeys ∫
I
r∑
j=1
λj(Q(θ)) dθ≥ 2
r∑
j=1
βcert j , r = 1,...,k. (26)
Boundary values ˆsj = η are strictly excluded from the count (25).
10

--- Page 11 ---
Proof. Put A := (I−P0)P1. Because orthogonal projections have operator norm at most 1,
∥ˆA−A∥op = ‖‖(I− ˆP0)( ˆP1 −P1) − ( ˆP0 −P0)P1 ‖‖ op ≤∥ˆP1 −P1∥op + ∥ˆP0 −P0∥op ≤η0 + η1 = η.
The k largest singular values of A (padded with zeros if rank A<k) are precisely sin β1 ≥···≥
sin βk ≥ 0, with the remaining N −k singular values identically zero. By Weyl’s singular-value
perturbation inequality, sin βj ≥ [ˆsj −η]+ for every j = 1,...,k. Whenever ˆsj >η, we obtain
sin βj > 0 strictly, so βj > 0; Theorem 4.1 therefore yields (25). Monotonicity of arcsin on [0, 1]
yields βj ≥βcert j . Re-anchoring the path by right-multiplication ~S(θ) := S(eiθ)S(ζ0)∗ preserves
λj(Q(θ)) (via unitary conjugation of Q(θ) by S(ζ0)) while mapping Y0 to Y1; Theorem 2.2
therefore yields (26).
6 Proper delays are only diagonal memory: boundary Pick
tomography
Two boundary frequencies detect only directions that rotate between them. Sampling at L≥ 1
distinct boundary nodes reveals hidden internal states that no collection of local proper-delay
spectra can resolve.
Let p≥ 1, let S : D → Cp×p be a rational inner matrix of McMillan degree d = degMcM(S),
and let ζ1,...,ζL ∈ T (L≥ 1) be distinct boundary nodes (since S is rational inner, S is analytic
across T). Define the boundary scattering matrices and Wigner–Smith proper delays
Ui := S(ζi) ∈U(p), Qi := −iU∗ i ( ∂θS(eiθ) )⏐⏐ eiθ=ζi ⪰ 0 (i = 1,...,L), (27)
and assemble the Lp×Lp Hermitian boundary Pick matrix G = [Gij]L i,j=1 with p×p blocks
Gij :=



Ip −UiU∗ j
1 −ζi¯ζj , i̸= j,
UiQiU∗ i , i = j.
(28)
Theorem 6.1 (Pick–Wigner–Smith memory theorem). For any p×p rational inner matrix S
of McMillan degree d and distinct boundary nodes ζ1,...,ζL ∈ T, the finite-data Pick matrix
(28) satisfies
G⪰ 0, rank G≤d. (29)
Specifically, for any minimal unitary colligation S(z) = D + zC(I−zA)−1B (A∈ Cd×d), setting
Fi := C(I−ζiA)−1 ∈ Cp×d yields the exact Gram factorization
Gij = FiF∗ j (1 ≤i,j ≤L). (30)
Thus G is the Gram matrix of the Lp internal state vectors excited by the measured frequencies
and ports, and rank G = d holds if and only if these states span Cd.
Proof. Every p×p rational inner matrix of McMillan degree d admits a minimal unitary
realization
(A B
C D
)
∈U(d + p) with all eigenvalues of A strictly inside D [16, 3], so (I−ζiA) is
invertible for every ζi ∈ T. The conservative realization identity gives, for all z,w away from the
poles of S,
Ip −S(z)S(w)∗
1 −z ¯w = C(I−zA)−1(I− ¯wA∗)−1C∗. (31)
Evaluating (31) at z = ζi and w = ζj (i ̸= j) yields Gij = FiF∗ j . On the diagonal i = j,
since S is analytic near ζi = eiθi and S(ζi)S(ζi)∗ = Ip, taking w = ζi and z → ζi gives the
Carathéodory–Julia boundary limit
lim
z→ζi
Ip −S(z)U∗ i
1 −z¯ζi = lim z→ζi
(S(ζi) −S(z))U∗ i
¯ζi(ζi −z) = ζiS′(ζi)U∗ i .
11

--- Page 12 ---
Because ∂θS(eiθ) ⏐⏐ eiθ=ζi = iζiS′(ζi), we have Qi = −iU∗ i (iζiS′(ζi)) = ζiU∗ i S′(ζi), and therefore
UiQiU∗ i = ζiS′(ζi)U∗ i = FiF∗ i . Stacking F := [F∗ 1 ,...,F∗ L]∗ ∈ CLp×d gives G = FF∗ ⪰ 0 and
rank G = rank F ≤d.
By the pinching inequality, the diagonal blocks alone are majorized by the full Pick spectrum:
λ
( L⨁
i=1
UiQiU∗ i
)
≺λ(G). (32)
Cross-frequency coherence can concentrate many nonzero local delay blocks inside a lower-
dimensional state space. Moreover, by Cauchy–Schwarz applied to the active eigenvalues of
G⪰ 0, whenever G̸= 0 we obtain the basis-independent effective-rank degree bound
d≥ rank G≥ (tr G)2
tr(G2) (G̸= 0) (33)
(when G = 0, the trivial bound d≥ 0 holds and the ratio is not formed).
Example 6.2 (Equal local delays, different hidden memory). Take scalar (p = 1) nodes ζ1 = 1,
ζ2 = −1 and the degree-one and degree-two rational inner functions
S1(z) := z, S2(z) :=
(
z−i/
√
3
1 + iz/
√
3
)2
. (34)
For any scalar Blaschke factor bα(z) = (z−α)/(1 − ¯αz), its proper delay on T is the Poisson
kernel (1 −|α|2)/|eiθ −α|2. With α = i/ √ 3 (|α|2 = 1/3), |± 1 −i/ √ 3|2 = 4/3, so each factor
contributes (2/3)/(4/3) = 1/2 at ζ = ±1. Summing the two factors gives identical local proper
delays:
Q1(1) = Q1(−1) = Q2(1) = Q2(−1) = 1. (35)
However, the boundary scattering phases differ: S1(1) = 1, S1(−1) = −1, whereas S2(1) =
e−2iπ/3 = (−1 −i √ 3)/2 and S2(−1) = e2iπ/3 = (−1 + i √ 3)/2. Assembling (28) yields
G1 =
(
1 1
1 1
)
, G2 =

 1 3−i
√
3
4
3+i
√
3
4 1

, (36)
with exact spectra and invariants
λ(G1) = (2, 0), λ(G2) =
(
1 +
√
3
2 , 1 −
√
3
2
)
, det G1 = 0, det G2 = 1 4 > 0. (37)
Even the scalar effective-rank invariant (33) separates them cleanly without eigendecomposition:
(tr G1)2/ tr(G2 1) = 4/4 = 1, whereas (tr G2)2/ tr(G2 2) = 4/(7/2) = 8/7 > 1, certifying d ≥
⌈8/7⌉ = 2 (Figure 1(b)). Furthermore, S2 admits the explicit minimal d = 2 unitary colligation
A2 =

−i
√
3
3
2
3
0 −i
√
3
3

, B2 =

−i
√
2
3√
6
3

, C2 =
(√
6
3 −i
√
2
3
)
, D2 = −1 3,
for which
(A2 B2
C2 D2
)
∈ U(3), D2 + zC2(I −zA2)−1B2 = S2(z), and G2 = FF∗ hold identically
(verified symbolically in verification/verify_zero_float.py).
12

--- Page 13 ---
1 2 3
Prefix index r
1.5
2.0
2.5
3.0
3.5
4.0
4.5
5.0
Cumulative delay 
r
∑
j = 1
qj
(a) Attainable Lorenz Region (k = 3)
Feasible region (2β ≺ wq)
Pareto frontier (q = 2β)
Flagship surplus (q = (5/2, 3/2, 1/2))
Rank-1 serial (q = (18/5, 0, 0))
Mode 1 / ζ1 = +1 Mode 2 / ζ2 = −1
0.0
0.5
1.0
1.5
2.0Delay / Gram eigenvalue 1 − √ 3 2 ≈ 0.134
(b) Local-Delay Blindness (Example 6.2)
Local delays Q1(±1) = Q2(±1)
Pick λ(G1) (deg 1, rank 1)
Pick λ(G2) (deg 2, rank 2)
0.5 1.0 1.5 2.0 2.5 3.0 3.5
Spectral gap / excitation energy h > 0
1
2
3
4
5
6
7Zero-frequency proper delay QT(0)
n = 1
n = 2
n = 3
(c) Transfer–Delay Dictionary (Prop. 8.1)
QT(0) = coth(h/2)
SU(2) 2D YM (a = 0.8, n = 1, 2, 3)
Asymptotic floor q = 1
Figure 1: (a) Complete attainable Lorenz delay region for the flagship rank-3 target 2β =
(9/5, 6/5, 3/5), showing the Pareto frontier q = 2β, the flagship surplus profile q = (5/2, 3/2, 1/2)
compiled in four commuting segments, and the rank-1 serialized extreme q = (18/5, 0, 0). (b)
Local-delay blindness (Example 6.2): degree-one S1 and degree-two S2 have identical local proper
delays Q(±1) = 1, while their Pick spectra (2, 0) and (1 ±
√
3/2) recover their exact degrees. (c)
Finite-dimensional transfer-delay dictionary QT (0) = coth(h/2) (Proposition 8.1) with exact
SU(2) 2D Yang–Mills non-vacuum eigenvalues hn = an(n + 2)/4 (a = 0.8, n = 1, 2, 3) overlaid.
7 Robust Pick rank, observable error budgets, and reduction
barriers
In laboratory tomography, one measures unitary estimates ˆUi ∈U(p) and Hermitian estimates
ˆQi satisfying
max
1≤i≤L
∥ˆUi −Ui∥op ≤εU, max 1≤i≤L ∥ˆQi −Qi∥op ≤εQ, (38)
at distinct boundary nodes ζ1,...,ζL ∈ T with minimum chordal separation
δ := min
i̸=j
|1 −ζi¯ζj|> 0 (for L≥ 2; omit off-diagonal term if L = 1). (39)
Build the Hermitian empirical Pick matrix ˆG from ( ˆUi, ˆQi) via (28), and set both the purely
data-driven observable norm ˆqmax := maxi∥ˆQi∥op and the true delay norm qmax := maxi∥Qi∥op.
Theorem 7.1 (Deterministic observable noisy-memory certificate). Define the observable and
true-norm error budgets
ηobs G := εQ + 2ˆqmaxεU + (L− 1)2εU δ , ηtrue G := εQ + 2qmaxεU + (L− 1)2εU δ , (40)
and let ηG := ηobs G (or min(ηobs G ,ηtrue G ) when an a priori bound on qmax is also known). On the
event (38), ∥ˆG−G∥op ≤ηG, and therefore every p×p rational inner network compatible with
(38) satisfies
degMcM(S) ≥ #{j ∈{1,...,Lp} : λj( ˆG) >ηG}. (41)
Furthermore, if λmin( ˆG) <−ηG, then no lossless passive rational inner network of any finite
McMillan degree is compatible with the stated error budget (38).
Proof. For each diagonal block i, apply the exact associative-ring telescoping identity
ˆUi ˆQiˆU∗ i −UiQiU∗ i = ( ˆUi −Ui) ˆQiˆU∗ i + Ui ˆQi( ˆUi −Ui)∗ + Ui( ˆQi −Qi)U∗ i . (42)
Taking operator norms and using unitarity of ˆUi and Ui immediately gives the strictly data-driven
bound
∥ˆGii −Gii∥op ≤ 2∥ˆQi∥opεU + εQ ≤εQ + 2ˆqmaxεU,
13

--- Page 14 ---
with no extra O(εQεU) inflation. Swapping ( ˆUi, ˆQi) with (Ui,Qi) in (42) yields the identical
bound with qmax. For each off-diagonal block i̸= j,
∥ˆGij −Gij∥op = ∥UiU∗ j − ˆUiˆU∗ j∥op
|1 −ζi¯ζj| = ∥(Ui − ˆUi)U∗ j + ˆUi(Uj − ˆUj)∗∥op |1 −ζi¯ζj| ≤ 2εU δ .
Because ˆG−G is Hermitian, the block Gershgorin / row-sum bound gives ∥ˆG−G∥op ≤
maxi
∑L
j=1 ∥ˆGij −Gij∥op ≤ηG. Weyl’s eigenvalue inequality then ensures λj(G) ≥λj( ˆG) −ηG:
any index with λj( ˆG) >ηG forces λj(G) > 0, so Theorem 6.1 gives (41). Similarly, λmin( ˆG) <
−ηG forces λmin(G) ≤λmin( ˆG) + ηG < 0, contradicting G⪰ 0.
Corollary 7.2 (Unavoidable model-reduction tails). Let G be the exact Lp×Lp boundary Pick
matrix of a passive network, with ordered eigenvalues λ1(G) ≥···≥λLp(G) ≥ 0 (extended by
λj(G) := 0 for j >Lp). For every integer r≥ 0 (non-vacuous for 0 ≤r<Lp), every degree-r
rational inner approximant ~S with corresponding Pick matrix ~G at the same nodes satisfies
∥G− ~G∥op ≥λr+1(G), ∥G− ~G∥F ≥


Lp∑
j=r+1
λj(G)2


1/2
, (43)
and more generally every unitarily invariant norm ∥G−~G∥ is bounded below by the corresponding
norm of the spectral tail (λr+1(G),...,λLp(G)).
Proof. By Theorem 6.1, rank ~G≤r; (43) is immediate from the Eckart–Young–Mirsky theorem.
8 A finite-dimensional transfer-matrix delay dictionary
As an auxiliary application of the boundary Poisson-kernel calculus in Sections 4 and 6, we
record an exact finite-dimensional dictionary between positive self-adjoint transfer contractions
and Wigner–Smith proper delays. Let 0 ≺T ≺I be a finite-dimensional positive self-adjoint
contraction on CM, and define the classical self-adjoint Schur-to-inner transform [1]
ST (z) := (zI−T )(I−zT )−1. (44)
Proposition 8.1 (Transfer–delay dictionary). The function (44) is rational inner on D of McMil-
lan degree M, and its boundary Wigner–Smith proper-delay operator QT (θ) = −iST (eiθ)∗∂θST (eiθ)
satisfies
QT (θ) = (I−T 2)(I− 2T cos θ + T 2)−1 = I + 2
∞∑
n=1
Tn cos(nθ) = ∑
n∈Z
T|n|einθ. (45)
Hence, for any observable map V : Cp → CM, the Euclidean correlators Cn := V∗TnV (n≥ 0)
are identically the complex Fourier coefficients 1 2π ∫π −πV∗QT (θ)Ve−inθdθ (and, for n≥ 1, half the
cosine-series coefficients in V∗QT (θ)V = C0 + 2 ∑ n≥1 Cn cos(nθ)). Writing T = e−H (H ≻ 0)
on a vacuum-orthogonal sector, we have for every m> 0:
QT (0) = coth(H/2), H ⪰mI ⇐⇒ QT (0) ⪯ coth(m/2) I. (46)
Proof. Diagonalizing T = U diag(t1,...,tM)U∗ with tα ∈ (0, 1), each scalar factor (z−tα)/(1 −
ztα) is a degree-one inner Blaschke factor whose proper delay is the Poisson kernel (1 −t2 α)/(1 −
2tα cos θ +t2 α) = ∑ n∈Z t|n| α einθ. At θ = 0 with tα = e−hα (hα > 0), (1+tα)/(1−tα) = coth(hα/2).
Because t↦→ (1 + t)/(1 −t) is strictly increasing on (0, 1) and h↦→e−h is strictly decreasing on
(0,∞), hα ≥m ⇐⇒ coth(hα/2) ≤ coth(m/2) for every m> 0.
14

--- Page 15 ---
Table 1: Three-tier verification ledger archived in tag v1.0.2 (all checks run in GitHub Actions
CI).
Tier Artifact Scope Observed result
1. Lean 4.36.0 lean/ContinuousDelayPick
Memory.lean
Finite algebraic & order ker-
nels
32 audited lemmas, 0 sorry, 0
warnings
lean/AuditAxioms.lean Axiom audit
(-DwarningAsError=true)
0 custom axioms, 0
native_decide
2. Exact SymPy verification/verify_zero
_float.py
AST-audited zero-float sym-
bolic suite
19/19 symbolic certificates
passed
tests/test_verification.
py
Strict pytest -W error +
AST gate
8/8 tests passed (0 floats, 0
NumPy)
3. Numerical verification/numerical_a
udit.py
Seed 20260810, 2,240 ran-
dom tests
0 violations, 0 rank over-
counts
data/audit_ledger.json Flagship k = 3, Ex. 6.2,
8,192-pt FFT
Max endpoint err 1.93×10−15
For example, in two-dimensional SU(2) lattice Yang–Mills theory with coupling parameter
a> 0, the non-vacuum class-function heat-semigroup eigenvalues are tn = exp[−an(n + 2)/4] for
n≥ 1 (machine-checked in [9]). On any finite truncation of the non-vacuum sector containing
the lowest mode n = 1, Proposition 8.1 yields hn = an(n + 2)/4, qn(0) = coth(an(n + 2)/8), and
since n(n + 2) ≥ 3 for all n≥ 1, ∥Q(0)∥op = coth(3a/8) (Figure 1(c)).
Limitation 8.2 (Dictionary, not a mass-gap proof). Equation (46) reparametrizes a known finite-
dimensional transfer spectrum; it does not prove a spectral gap for any interacting quantum
field theory. The vacuum eigenvalue T = 1 must be projected out beforehand; a compressed
observable V∗QTV probes only the cyclic subspace generated by ran V and can be completely
blind to an orthogonal slower mode; and infinite-dimensional transfer operators lie outside the
finite-degree rational theorems of Sections 4–7.
9 Machine-checked formalization, zero-float verification, and
adversarial audit
All theorems in Sections 2–8 are proved analytically in the text. To provide independent,
reproducible verification at three strictly separated tiers of assurance, the companion repository
https://github.com/lluiseriksson/continuous-delay-quantized-passive-memory-v2
(MIT license, immutable tag v1.0.2) archives:
1. Tier 1 — Standalone zero-Mathlib Lean 4.36.0 algebraic kernels (lean/). Thirty-
two finite algebraic, ring-theoretic, and order-theoretic lemmas compiled with lean-Dwarn
ingAsError=true and audited via AuditAxioms.lean depend exclusively on Lean core ax-
ioms (propext, Classical.choice, Quot.sound, or none), certifying the discrete/algebraic
building blocks underlying: Lemma 2.1 (H−JHJ off-diagonal isolation and squared spread
domination); Theorem 3.1 (Hermiticity, trace, determinant zero, orthogonal annihilation, and
full commutativity of signed compiler blocks across all signs ε1,ε2 ∈{±1}); Proposition 3.3
(1D signed hyperrectangle convex decomposition and positive Weyl-simplex factor ρk > 0);
the flagship rank-3 exact rational Carathéodory certificate; Theorem 4.1 (rotated Blaschke
parameter |aj|< 1, Möbius scaling (1 + a)/(1 −a) = τβ/τϕ, Hadamard block unitarity, and
exact −i phase alignment ˜fj = ifj); Theorem 5.1 (fail-closed strict threshold); Eq. (33) (uni-
versal Cauchy–Schwarz effective-rank inequality for arbitrary finite spectra); Example 6.2
(exact algebraic verification over Z[
√
3][i] of identical delays Q1 = Q2 = 1, det G1 = 0,
4 det G2 = 1, and 2(tr G2)2 = 8 > 7 = 2 tr(G2 2)); Theorem 7.1 (universal noncommutative
15

--- Page 16 ---
ring telescoping (42) in arbitrary dimension p, plus eigenvalue certification and falsifier);
and Proposition 8.1 (exact order-equivalence of t↦→ (1 + t)/(1 −t) and SU(2) Casimir floor
n(n + 2) ≥ 3). Analytic steps (Rellich perturbation, L1 ODE approximation, Carathéodory’s
theorem, and unitary colligation realization) are proved analytically in Sections 2–8.
2. Tier 2 — AST-audited zero-float exact SymPy verification (verification/verif
y_zero_float.py). Enforced by an AST gate in tests/test_verification.py forbidding
all floating-point literals, float/complex calls, .evalf(), and numeric libraries, 19 symbolic
certificates verify exact matrix exponentials exp(i∆Qs,j), the 6 × 6 commuting flagship
compiler with exact rational weights (17/45, 1/6, 11/45, 19/90) for 2β = (9/5, 6/5, 3/5) and
q = (5/2, 3/2, 1/2), the Blaschke Poisson antiderivative and arc integral, the explicit d = 2
unitary colligation (A2,B2,C2,D2) and Gram identity G2 = FF∗ of Example 6.2, and the
symbolic Poisson/coth transfer identities.
3. Tier 3 — Separated deterministic numerical adversarial audit (verification/num
erical_audit.py). With fixed seed 20260810 (saved to data/audit_ledger.json), the
suite tests:
• theflagshiprank-3 compiler(4 commutingsegments, positiveLorenzmargins (0.7, 1.0, 0.9),
endpoint projector error 3.89 × 10−16, profile error 0.0, commutator norm 0.0);
• 192 random feasible profiles (k∈{1, 2, 3, 4}) solved by simplex LP over conv(Bkq) and
propagated via matrix exponentials (at most k + 1 segments in all 192/192 cases, max
endpoint error 1.93 × 10−15, max profile error 2.22 × 10−15, max commutator norm
1.21 × 10−14);
• 256 random two-node Blaschke–Hadamard compilers (max subspace error 3.69 × 10−15,
max Gauss–Legendre arc-action error 2.36 × 10−12, strictly positive delay ≥ 9.54 × 10−3);
• 512 noisy rank-k projector pairs (0 degree overcounts, 0 Lorenz prefix violations);
• 768 random matrix Blaschke–Potapov networks (p∈{1, 2, 3}, d∈{1, 2, 3, 4}; 0 Pick-rank
violations, 768/768 full-degree recoveries);
• 512 noisy matrix Pick instances (0 robust rank overcounts; maximum empirical ratio
∥ˆG−G∥op/ηobs G = 0.8340 < 1.0; Figure 2(b));
• an 8,192-node FFT test of Proposition 8.1 on the SU(2) spectrum (a = 0.8), recovering
Fourier coefficients n = 0,..., 3 with max error 1.11×10−16 and zero-frequency coth(hn/2)
error 8.88 × 10−16.
10 Scope, falsifiers, and open problems
Limitation 10.1 (Continuous synthesis is not fixed-degree rational synthesis). The commuting
piecewise-constant compiler of Theorem 3.1 constructs an absolutely continuous unitary path
on [0, ∆]. It need not be the boundary trace of a rational inner matrix function of prescribed
McMillan degree. Theorem 4.1 solves the two-node rational subspace problem exactly, not
arbitrary integrated-delay profile interpolation along an entire frequency arc.
Limitation 10.2 (Subspaces versus calibrated frames and lossy ports). The degree rβ = k−
dim(Y0 ∩Y1) is exact for uncalibrated subspace transport S(ζi)X = Yi. Fixing individual relative
phases or full orthonormal frames can require strictly larger McMillan degree. Likewise, open
or lossy passive networks with hidden dissipation ports require a unitary dilation before any
inner-function or Wigner–Smith Pick-rank lower bound applies.
Limitation 10.3 (Node separation is a physical resource). The observable noise threshold ηobs G in
Theorem 7.1 scales as O(εU/δ) as the minimum chordal separation δ = mini̸=j |1 −ζi¯ζj|→ 0.
Clustered frequency samples require higher-accuracy derivative tomography or a confluent Pick
16

--- Page 17 ---
0.0 0.2 0.4 0.6 0.8 1.0 1.2 1.4
Isotropic canonical angle ε ∈ (0, π/2]
0.0
2.5
5.0
7.5
10.0
12.5
15.0
17.5
20.0
Integrated trace delay ∫tr Q dθ
(a) Vanishing Arc Action vs. Fixed Memory (k = 3)
Minimal arc action 2kε (k = 3)
Off-arc stored action 2πk − 2kε
Topological circle budget 2π degMcM = 6π
Min. McMillan degree rβ
0.0 0.2 0.4 0.6 0.8 1.0
Empirical ratio ‖ ̂G − G‖op/ηobs G
0
20
40
60
80Instance count
(b) Fail-Closed Pick Robustness Audit (Thm. 7.1)
512 noisy matrix Pick instances
Certified bound ‖ ̂G − G‖op = ηobs G
Observed max ratio = 0.834
0
1
2
3
4
Minimal McMillan degree rβ
Figure 2: (a) Action–memory separation (Theorem 4.1 and Corollary 4.2) for isotropic rank-
3 canonical angles β = (ε,ε,ε): minimal arc action 2kε → 0 continuously while minimal
McMillan degree remains pinned at rβ = 3 and off-arc stored action approaches 6π. (b)
Empirical distribution of ∥ˆG−G∥op/ηobs G across the 512 randomized noisy matrix Pick instances
in data/audit_ledger.json: all instances remain strictly below the certified threshold 1.0
(maximum 0.8340), with zero rank overcounts.
formulation. Conversely, any empirical eigenvalue λmin( ˆG) <−ηobs G rigorously falsifies the lossless
passive rational inner model at the declared noise tolerances.
Three sharp open problems follow directly from this framework: (i) characterize the exact
rational-inner subset of the Lorenz polytope {q : 2β ≺w q} at fixed McMillan degree d ≥ rβ;
(ii) derive a fail-closed confluent boundary Pick matrix for clustered multi-frequency derivative
data; and (iii) determine quantitative sufficient conditions under which small Pick spectral tails
λr+1(G) guarantee an operator-norm-nearby degree-r passive reduced model, complementing
the necessary Eckart–Young lower bounds of Corollary 7.2.
11 Conclusion
Passive subspace transport obeys a complete two-layer resource theory. In the continuous
layer, 2β ≺w q is both necessary (proved self-containedly via reflection eigenangles and off-
diagonal spectral spreads) and sufficient, with every feasible profile compiled by at most k + 1
commuting positive-semidefinite segments of rank at most k and constant top spectrum q/∆—a
Carathéodory count that is generically sharp even inside the physical Weyl chamber. In the
rational layer, analyticity quantizes a transverse integer cost: the minimum two-node McMillan
degree equals the support size rβ = k− dim(Y0 ∩Y1), attained constructively by explicit real-
parameter Blaschke–Hadamard blocks that simultaneously saturate the continuous arc-action
floor. Across multiple boundary frequencies, Wigner–Smith delays capture only the diagonal
blocks of the positive de Branges–Rovnyak Pick Gram matrix, whose off-diagonal scattering
coherences distinguish devices with identical local delays and yield purely observable fail-closed
degree certificates, passive-model falsifiers, and model-reduction obstructions.
Data and code availability. All LaTeX sources, vector PDF figures, standalone Lean 4.36.0
formalization (lean/ContinuousDelayPickMemory.lean and lean/AuditAxioms.lean),
AST-audited zero-float SymPy verifier (verification/verify_zero_float.py), deterministic
numerical audit suite (verification/numerical_audit.py), pytest suite (tests/test_verif
ication.py), and frozen audit ledger (data/audit_ledger.json) are publicly archived under
the MIT license (manuscript CC-BY-4.0, data CC0-1.0) at https://github.com/lluiserikss
17

--- Page 18 ---
on/continuous-delay-quantized-passive-memory-v2 (immutable release tag v1.0.2) and
deposited at the canonical AIRR record https://airr.science/papers/ARR-2026-5GGH8B5
GDA89RRHX/.
References
[1] Yu. M. Arlinski˘ı and Seppo Hassi. Holomorphic operator-valued functions generated by
passive selfadjoint systems. Methods of Functional Analysis and Topology, 24(2):101–127,
2018.
[2] Joseph A. Ball and Jeongook Kim. Stability and McMillan degree for rational matrix
interpolants. Linear Algebra and its Applications, 196:207–232, 1994.
[3] Vladimir Bolotnikov and Harry Dym. On Boundary Interpolation for Matrix Valued Schur
Functions, volume 181, no. 856 of Memoirs of the American Mathematical Society. American
Mathematical Society, Providence, RI, 2006.
[4] Louis de Branges and James Rovnyak. Square Summable Power Series. Holt, Rinehart and
Winston, New York, 1966.
[5] Lluis Eriksson. The action–memory diamond: Exact resource regions for passive matrix
networks. AIRR Record ARR-2026-1CYF5ZA33T9A2AD6, https://airr.science/pap
ers/ARR-2026-1CYF5ZA33T9A2AD6/, 2026.
[6] Lluis Eriksson. Architecture-dependent decoherence suppression in passive quantum net-
works: Irreducible channel mixing, squared rate gaps, and the price in dwell time. AIRR
Record ARR-2026-4F7SF8FXM18ANAXH, https://airr.science/papers/ARR-2026-4
F7SF8FXM18ANAXH/, 2026.
[7] Lluis Eriksson. Every spectral switch costs memory: Sharp robust Wigner–Smith speed
limits for passive quantum networks. AIRR Record ARR-2026-6352FQW52B9AGB8Z,
https://airr.science/papers/ARR-2026-6352FQW52B9AGB8Z/, 2026.
[8] Lluis Eriksson. Exact memory of direct-sum spectral fan-out: Generic maximality, colliding
targets, and the three-line phase diagram. AIRR Record ARR-2026-33BE6K3HW78F4T7F,
https://airr.science/papers/ARR-2026-33BE6K3HW78F4T7F/, 2026.
[9] Lluis Eriksson. Exact two-dimensional SU(2) Yang–Mills in Lean: Weyl integration, heat-
kernel convolution, Migdal invariance, and the exact simple-loop area law. AIRR Record
ARR-2026-1DNF7Z9F579X8SQA, https://airr.science/papers/ARR-2026-1DNF7Z9F5
79X8SQA/, 2026.
[10] Lluis Eriksson. Finite-sample spectral-gap falsification: Exact weighted visibility min-
imax, hidden-atom LAN, and honest dependent tests. AIRR Record ARR-2026-
77QM18J2KG9679B7, https://airr.science/papers/ARR-2026-77QM18J2KG9679B7/,
2026.
[11] Lluis Eriksson. Irreducible channel mixing and exponential calibration laws for
matrix-polynomial and linear-phase MIMO FIR filters. AIRR Record ARR-2026-
26MRFNJPNM82XVWG, https://airr.science/papers/ARR-2026-26MRFNJPNM8
2XVWG/, 2026.
[12] Lluis Eriksson. Lossless calibration is stored memory: A topological McMillan-degree
and Wigner–Smith law for passive quantum networks. AIRR Record ARR-2026-
07EH3CZRD89YC8JN, https://airr.science/papers/ARR-2026-07EH3CZRD89YC8JN/,
2026.
18

--- Page 19 ---
[13] Lluis Eriksson. Orthogonal spectral fan-out costs K(L− 1) states: A global memory
law beyond pairwise routing. AIRR Record ARR-2026-1WXCVX96S68GA9VK, https:
//airr.science/papers/ARR-2026-1WXCVX96S68GA9VK/, 2026.
[14] Lluis Eriksson. Proper-delay spectra majorize subspace rotation: Exact Finsler resource
laws for passive networks. AIRR Record ARR-2026-127X6SRKAV9ZSVFM, https://airr
.science/papers/ARR-2026-127X6SRKAV9ZSVFM/, 2026.
[15] A. E. Frazho, A. C. M. Ran, and F. van Schagen. Finite dimensional Naimark realizations
and choice sequences. Integral Equations and Operator Theory, 98(2):1–25, 2026.
[16] John E. Gough and Guofeng Zhang. On realization theory of quantum linear systems.
Automatica, 59:139–151, 2015.
[17] Shin-Ming Huang. Quantum-state projectors on Grassmannian: Geometry, holonomy, and
topology. Preprint, 7 August 2026, 2026.
[18] Tosio Kato. Perturbation Theory for Linear Operators. Classics in Mathematics. Springer-
Verlag, Berlin, reprint of the 2nd edition, 1995.
[19] Albert W. Marshall, Ingram Olkin, and Barry C. Arnold. Inequalities: Theory of Majoriza-
tion and Its Applications. Springer, New York, 2nd edition, 2011.
[20] Pedro Massey, Demetrio Stojanoff, and Sebastián Zárate. The spectral spread of Hermitian
matrices. Linear Algebra and its Applications, 616:19–44, 2021.
[21] Brockway McMillan. Introduction to formal realizability theory—I. Bell System Technical
Journal, 31(2):217–279, 1952.
[22] Li Qiu, Yanxia Zhang, and Chi-Kwong Li. Unitarily invariant metrics on the Grassmann
space. SIAM Journal on Matrix Analysis and Applications, 27(2):507–531, 2005.
19
