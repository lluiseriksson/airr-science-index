# The Jordan-Dyson Synchronization Dichotomy: Universal Conformal-Hessian Global Synchronization across Simple Euclidean Jordan Grassmannians (beta >= 2), Nonlinear Phase Diagrams, and Dimension-Persistent Multistability Collapse on Real Grassmannians (beta = 1)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6YSRCP21FJ9MQ8WP/](https://airr.science/papers/ARR-2026-6YSRCP21FJ9MQ8WP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6YSRCP21FJ9MQ8WP/ARR-2026-6YSRCP21FJ9MQ8WP-v1.pdf](https://airr.science/papers/ARR-2026-6YSRCP21FJ9MQ8WP/ARR-2026-6YSRCP21FJ9MQ8WP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6YSRCP21FJ9MQ8WP` (`v1`) · **Date:** `2026-12-02` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Dynamical Systems, Differential Geometry, Mathematical Physics
- **Keywords:** global synchronization, Euclidean Jordan algebras, complex Grassmannians, quaternionic Grassmannians, octonionic projective plane, Albert algebra, nonconvex optimization landscapes, Transformer attention dynamics, nematic Lebwohl-Lasher model, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.10/10 (5★, n=4 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266ysrcp21fj9mq8wp.v1](https://n2t.net/ark:/77985/a1arr20266ysrcp21fj9mq8wp.v1)

## How to Cite

> Lluis Eriksson (2026). The Jordan-Dyson Synchronization Dichotomy: Universal Conformal-Hessian Global Synchronization across Simple Euclidean Jordan Grassmannians (beta >= 2), Nonlinear Phase Diagrams, and Dimension-Persistent Multistability Collapse on Real Grassmannians (beta = 1). AIRR.SCIENCE, ARR-2026-6YSRCP21FJ9MQ8WP (v1). https://airr.science/papers/ARR-2026-6YSRCP21FJ9MQ8WP/

```bibtex
@article{arr_2026_6ysrcp21fj9mq8wp,
  author  = {Lluis Eriksson},
  title   = {{The Jordan-Dyson Synchronization Dichotomy: Universal Conformal-Hessian Global Synchronization across Simple Euclidean Jordan Grassmannians (beta >= 2), Nonlinear Phase Diagrams, and Dimension-Persistent Multistability Collapse on Real Grassmannians (beta = 1)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6YSRCP21FJ9MQ8WP (v1)},
  url     = {https://airr.science/papers/ARR-2026-6YSRCP21FJ9MQ8WP/},
}
```

## Abstract

When does a nonconvex synchronization landscape on a compact Riemannian manifold admit no spurious local maxima on any connected graph? For spheres S^{d-1} under Kuramoto and convex nonlinear interactions (including idealized Transformer attention phi(t) = exp(gamma t)), celebrated results of Markdahl-Thunberg-Goncalves (2018) and Criscitiello-Rebjock-McRae-Boumal (2026) establish a sharp dimensional jump: S^1 harbors spurious local maxima up to minimum-degree density mu_c(S^1) in [11/16, 3/4], whereas every higher sphere S^{d-1} (d >= 3) satisfies mu_c(S^{d-1}) = 0. We dissolve this phenomenon into a single coordinate-free structural law covering all five families of the 1934 Jordan-von Neumann-Wigner classification of simple Euclidean Jordan algebras J: spin factors Spin(m+1) (spheres S^{m-1}, Peirce multiplicity beta = m - 1), Hermitian matrix algebras Herm_d(R), Herm_d(C), Herm_d(H) (beta = 1, 2, 4), and the 27-dimensional exceptional Albert algebra h_3(O) (Cayley octonionic projective plane OP^2 = F_4/Spin(9), beta = 8). On every rank-r Jordan Grassmannian M_r(J) = {P in J: P o P = P, tr(P) = r} (1 <= r < d), we prove an exact, dimension-independent conformal-Hessian trace identity over orthonormal bases {H_alpha} of J along the Peirce gradient fields V_P(H) = 4 L_P(I - L_P) H: sum_alpha d^2/dt^2 phi(<P_alpha(t), Q_alpha(t)>) = 4 phi'(C)[beta (sum_a (1-c_a))^2 + (beta-2) sum_a c_a(1-c_a)] + 8 phi''(C) sum_a c_a(1-c_a)^2, with sum_alpha ||V_P(H_alpha)||^2 = beta r(d-r) = dim_R M_r(J). Five consequences follow: (1) Universal beta >= 2 global synchronization & strict-saddle escape: for every connected positively weighted graph, every beta >= 2 (all spheres S^m for m >= 2, all complex Grassmannians Gr_C(r,d), all quaternionic Grassmannians Gr_H(r,d), and OP^2), and every C^2 increasing convex phi (including linear chordal/fidelity coupling and quantum/Jordan Transformers exp(gamma t)), every non-synchronized critical point is a strict saddle with explicit Rayleigh-quotient escape eigenvalue lambda_max(Hess F) >= (1/(r(d-r)n)) sum w_ij ||P_i - P_j||^4 > 0; for real-analytic phi, continuous-time gradient flow and small-step Riemannian gradient ascent converge almost globally, proving mu_c = 0. (2) Concave power and entropic log-fidelity phase diagrams: for rank-1 beta >= 2 spaces, the conformal-Hessian certificate stays strictly positive even for strictly concave regularized power potentials (c + eps)^alpha (all alpha > 0: globally for eps > 0, and on the smooth interior {c_ij > 0} at eps = 0, covering Uhlmann amplitude fidelity sqrt(c)); moreover, the log-fidelity certificate log(c + eps) sharply separates beta = 2 (vanishing at eps = 0^+) from beta >= 3 (strictly positive on {c_ij > 0} even at eps = 0). (3) Universal beta = 1 fidelity obstruction: on real Grassmannians Gr_R(r,d), every non-synchronized local maximum on RP^{d-1} must satisfy sum w_e(1-c_e)(2c_e-1) >= 0, forcing either an edge with strictly acute angle < pi/4 (c_e > 1/2) or c_e = 1/2 on every non-synchronized edge, and unconditionally ruling out all strictly > pi/4-separated local maxima (orthogonal frames, real MUBs in R^d for d >= 3, icosahedral equiangular lines) in every dimension d >= 2. (4) Exact four-block spectral lifting and topological multistability collapse: embedding any planar RP^1 equilibrium into Gr_R(r,d) block-diagonalizes Hess F identically into 2 H_par (+) (2 H_perp)^{(+)(d-2)} (+) (-2 L_G)^{(+)(r-1)(d-r-1)} with nullity equal to dim(O(d). P); on cycles C_n, all higher windings q >= 2 unwind out of plane, collapsing the count of lifted planar twisted attractors from floor((n-1)/4) on RP^1 to the unique fundamental Mobius half-twist q = 1 for all (r,d) != (1,2). (5) Dimension-persistent high-density chasm: analytically the continuum ring threshold mu_* ~ 0.680923 lifts intact, and exact rational Machin-Taylor interval arithmetic on the simple unweighted blow-up family C_22(l=7)[K_m] certifies mu_c(Gr_R(r,d)) >= 15/22 = 0.681818... uniformly across all 1 <= r < d. All core algebraic collapse identities, concrete rational witnesses across all five JvNW families (including direct 27-dim Albert algebra h_3(O) kernel evaluation), exact C_6 four-block eigenbases, and all 23 interval-certified eigenvalue bands of C_22(l=7)[K_m] are formally verified in standalone Lean 4.36.0 (18/18 theorems, 0 sorry, 0 warnings, 0 Classical.choice, 0 Quot.sound, 0 Lean.ofReduceBool, including rational alpha = p/q > 0 concave power coverage), paired with an AST-pure zero-float Python suite (5/5 pytest, master_sha256 57907d843a8801d0906a5df14475a25fa7204b5c7a541eb5461ed66df0518a85). Repository: https://github.com/lluiseriksson/jordan-dyson-synchronization-dichotomy (v1.0.1).

## Full Text

--- Page 1 ---
The Jordan–Dyson Synchronization Dichotomy:
Universal Conformal-Hessian Global Synchronization
across Simple Euclidean Jordan Grassmannians
(β≥2), Nonlinear Phase Diagrams, and
Dimension-Persistent Multistability Collapse on Real
Grassmannians (β= 1)
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
December 2, 2026
Abstract
When does a nonconvex synchronization landscape on a compact Riemannian manifold
admit no spurious local maxima on any connected graph? For spheres Sd−1 under Kuramoto
and convex nonlinear interactions (including idealized Transformer attention φ(t) = eγt),
celebrated results of Markdahl–Thunberg–Gon¸ calves (2018) and Criscitiello–Rebjock–McRae–
Boumal (2026) establish a sharp dimensional jump: the circle S1 harbors spurious local
maxima up to minimum-degree density µc(S1) ∈ [11/16, 3/4], whereas every higher sphere
Sd−1 (d≥3) satisfiesµ c(Sd−1) = 0.
We dissolve this phenomenon into a single coordinate-free structural law coveringall
five familiesof the 1934 Jordan–von Neumann–Wigner classification of simple Euclidean
Jordan algebras J : the spin factors Spin(m + 1) (spheres Sm−1, Peirce multiplicity β =
m− 1), the Hermitian matrix algebras Hermd(R),Herm d(C),Herm d(H) (β = 1, 2, 4), and
the 27-dimensional exceptional Albert algebra h3(O) (Cayley octonionic projective plane
OP2 = F4/Spin(9), β = 8). On every rank- r Jordan Grassmannian Mr(J ) = {P∈ J :
P◦P = P,tr (P) = r} (1 ≤r < d), we prove an exact, dimension-independent conformal-
Hessian trace identity over orthonormal bases {Hα} of J along the Peirce gradient vector
fieldsV P (H) = 4LP (I−L P )H:
X
α
d2
dt2


t=0
φ

⟨Pα(t), Qα(t)⟩

= 4φ′(C)
"
β
 rX
a=1
(1−c a)
2
+ (β−2)
rX
a=1
ca(1−c a)
#
+ 8φ′′(C)
rX
a=1
ca(1−c a)2,
together with P
α ∥VP (Hα)∥2 =βr(d−r) = dim R Mr(J). Five consequences follow:
1. Universal β≥ 2global synchronization and strict-saddle escape:Forevery
connected positively weighted graph,every β≥ 2 (all spheres Sm with m≥ 2,all
complex Grassmannians GrC(r, d),allquaternionic Grassmannians GrH(r, d), and OP2),
andevery C2 increasing convex φ (including linear chordal/fidelity coupling and quan-
tum/Jordan Transformers φ(t) = eγt for all γ > 0), every non-synchronized critical
point is a strict saddle with explicit Rayleigh-quotient escape eigenvalue λmax(HessF ) ≥
1
r(d−r)n
P
ij wij∥Pi −P j∥4 > 0; for real-analytic φ, continuous-time gradient flow and
small-step Riemannian gradient ascent converge almost globally, provingµ c = 0.
1
AIRR.SCIENCE  ·  ARR-2026-6YSRCP21FJ9MQ8WP v1  [Mathematics]  2 Dec 2026

--- Page 2 ---
2. Concave power and entropic log-fidelity phase diagrams:For rank-1 spaces with
β≥ 2, the conformal-Hessian certificate stays strictly positive even for strictlyconcave
regularized power potentials φ(c) = (c + ε)α (∀α >0: globally on M1(J )n for ε >0,
and on the smooth interior {cij > 0} at ε = 0, covering Uhlmann amplitude fidelity√c = |⟨ψi, ψj⟩|); moreover, the log-fidelity certificate φ(c) = log(c + ε) sharply separates
β= 2 (vanishing atε= 0 +) fromβ≥3 (strictly positive on{c ij >0}even atε= 0).
3. Universal β = 1fidelity obstruction:On real Grassmannians GrR(r, d) (β = 1, the
unique negative-(β− 2) case in the classification), every non-synchronized local maximum
on RPd−1 must satisfy P
e we(1−ce)(2ce−1) ≥ 0, forcing either an edge with strictly acute
angle < π/4 (ce > 1/2) or ce = 1/2 on every non-synchronized edge, and unconditionally
ruling out all strictly > π/4-separated local maxima (including orthogonal frames, real
MUBs inR d ford≥3, and icosahedral equiangular lines) in every dimensiond≥2.
4. Exact four-block spectral lifting and topological multistability collapse:Em-
bedding any planar RP1 equilibrium into GrR(r, d) block-diagonalizes the Riemannian
Hessian identically into 2H∥ ⊕(2H⊥)⊕(d−2) ⊕(−2LG)⊕(r−1)(d−r−1) with nullity matching
the O(d)-orbit dimension. On cycles Cn, all higher windings q≥ 2 destabilize out of
plane, collapsing the count of lifted planar twisted attractors from ⌊(n− 1)/4⌋ on RP1 to
the unique fundamental M¨ obius half-twistq= 1 for all (r, d)̸= (1,2).
5. Dimension-persistent high-density chasm forGrR(r, d):Unlike spheres ( µc(Sd−1) =
0 for d≥ 3), dense spurious local maxima persist acrossallranks 1 ≤r < dand dimensions
d→ ∞. We prove analytically that the continuum ring threshold µ∗ ≈ 0.680923 lifts
intact, and certify via exact rational intervals on the blow-up family C22(ℓ = 7)[Km] that
µc(GrR(r, d))≥15
22 = 0.681818. . .uniformly for all 1≤r < d.
All core algebraic collapse identities, concrete rational witnesses across all five Jordan–von
Neumann–Wigner families (including direct evaluation of the 27-dimensional Albert octonion
algebra h3(O)), exact C6 four-block eigenbases, and all 23 interval-certified eigenvalue bands
of C22(ℓ = 7)[ Km] are machine-verified in standalone, zero-Mathlib Lean 4.36.0 (18 /18
theorems, zero sorry, zero Classical.choice, zero Quot.sound) and an AST-audited
zero-float Python suite.
Keywords:Global synchronization, Euclidean Jordan algebras, complex and quaternionic Grass-
mannians, octonionic projective plane OP2, nonconvex optimization landscapes, Transformer
attention dynamics, nematic Lebwohl–Lasher model, Lean 4 formal verification.
1 Introduction
Understanding when nonconvex pairwise interaction energies on compact manifolds possess a
benign optimization landscape—meaning every non-synchronized critical point is a strict saddle,
so Riemannian gradient ascent converges almost globally to consensus—sits at the crossroads of
networked dynamical systems, nonconvex Burer–Monteiro optimization, statistical physics, and
modern deep learning.
For unit-vector oscillators x1, . . . , xn ∈S d−1 coupled along a connected undirected graph
G= (V, E) with positive weightsw ij >0 via
Fφ(x) =
X
{i,j}∈E
wij φ(⟨xi, xj⟩),(1)
a striking dichotomy governs the minimum-degree threshold µc(M) (the smallest µ∈ [0, 1] such
that every n-vertex simple graph with minimum degree δ(G) > µ(n− 1) is globally synchronizing
onM):
 On the circle S1 (d = 2) with linear Kuramoto coupling φ(t) = t, twisted equilibria on
sparse rings Cn (n≥ 5) and dense blow-ups persist far into the dense regime, yielding
µc(S1)∈[11/16,3/4] [20, 5, 13, 21, 22, 11, 4].
2

--- Page 3 ---
 On higher-dimensional spheres Sd−1 (d≥ 3), Markdahl, Thunberg, and Gon¸ calves [16]
discovered that the threshold collapses completely to µc(Sd−1) = 0:everyconnected graph
globally synchronizes on Sd−1 for d≥ 3. Very recently, Criscitiello, Rebjock, McRae, and
Boumal [6] extended this benign-landscape theorem on Sd−1 (d≥ 3) to arbitrary increasing
convex nonlinear interactions φ—motivated by continuous-time self-attention dynamics in
Transformers [8], where φ(t) = eγt—while showing that convexity alone fails on S1 even for
complete graphs.
Meanwhile, Markdahl and collaborators [ 17, 18] proved topological obstructions showing that
multiply connected manifolds ( π1(M) ̸= 0, such as SO(d) or real projective space RPd−1)
harbor multistable twisted equilibria on ring networks (including q = 1 obstructions on RPd−1),
and established sufficient dimension bounds ( r≤ 2
3 d− 1) on real Stiefel manifolds. Parallel
lines of research have studied non-Abelian Lohe quantum synchronization on CPd−1 and uni-
tary/Hermitian spaces [14], distributed consensus on Grassmannians [ 19], and benign landscapes
for orthogonal andZ 2 synchronization [15].
However, a unified landscape theory explaining benign versus rugged synchronization across
projective spaces and Grassmannians of all ranks and division algebras—including real nematic
directors RPd−1 (the Lebwohl–Lasher model), quantum pure-state fidelity synchronization on
CPd−1, subspace alignment on GrR(r, d), GrC(r, d), and GrH(r, d), and the exceptional octonionic
projective plane OP2—has remained absent. In particular: (i) Do complex and quaternionic
Grassmannians GrC(r, d) and GrH(r, d) (and OP2) globally synchronize oneveryconnected graph,
even for nonlinear/Transformer and concave fidelity potentials? (ii) On real projective spaces
RPd−1 and real Grassmannians GrR(r, d), does raising the ambient dimension d or subspace
rank r suppress dense spurious local maxima as on Sd−1, or does a high-density threshold
µc(GrR(r, d))>0 survive all the way tod→ ∞?
1.1 The Cross-Domain Synthesis: Jordan–von Neumann–Wigner Unification
The conceptual breakthrough of this paper comes from viewing spheres, projective spaces,
Grassmannians, and the Cayley octonionic plane through a single algebraic lens: the1934
Jordan–von Neumann–Wigner (JvNW) classification[ 10, 7] of finite-dimensional simple
Euclidean (formally real) Jordan algebras ( J,◦,⟨·,·⟩ ). Every simple Euclidean Jordan algebra
Jof rankd≥2 and Peirce multiplicityβbelongs to one of exactly five families (Table 1):
1. Spin factors Spin(m + 1) = R⊕R m (d = 2, r = 1, β = m− 1 ∈N ≥1), whose primitive
idempotent manifoldM 1(J) is the sphereS m−1 with⟨P 1, P2⟩= 1+⟨x1,x2⟩
2 .
2. Real symmetric matrices Hermd(R) (β = 1), with rank- r idempotent manifold Mr(J ) =
GrR(r, d) (nematic directorsRPd−1 atr= 1).
3. Complex Hermitian matrices Hermd(C) (β = 2), with Mr(J ) = GrC(r, d) (quantum pure
statesCP d−1 with Uhlmann–Jozsa fidelity|⟨ψ i, ψj⟩|2 = tr(PiPj) atr= 1).
4. Quaternionic Hermitian matrices Hermd(H) (β = 4), with Mr(J ) = GrH(r, d) (HPd−1 at
r= 1).
5. The 27-dimensional exceptional Albert algebra h3(O) = Herm3(O) (d = 3, β = 8), with
M1(J) ∼= M2(J) =OP 2 =F 4/Spin(9).
For any H∈ J, the Riemannian gradient of the linear functional P7→ ⟨H, P⟩on Mr(J ) is
thePeirce projection VP (H) = 4LP (I−L P )H = ΠV1/2(P) (H). Summing the second variation of
φ(⟨Pi(t), Pj(t)⟩) along the exact Jordan-automorphism geodesicsPi(t) = exp(4t[LVPi(H), LPi])(Pi)
over an orthonormal basis {Hα} of J yields an astonishingly compact, dimension-independent
3

--- Page 4 ---
Table 1: Complete Jordan–Dyson synchronization classification across all five simple Euclidean
Jordan algebras of Jordan–von Neumann–Wigner (1934). Here c = ⟨P, Q⟩ ∈[0, 1] at rank r = 1,
andS 1 = Pr
a=1(1−c a),T= Pr
a=1 ca(1−c a) for general rank 1≤r < d.
Jordan AlgebraJβManifoldM r(J) dim RMr Conformal Trace (φ(t) =t) log(c+ε) Cert. (r= 1)µ c(Mr)
Spin(3) 1S 1 ∼=RP1 1 4(1−c)(1−2c) Fails∈[11/16,3/4]
Spin(m+ 1) (m≥3)m−1S m−1 m−1 4(1−c)(m−1−2c)ε >0 (m= 3);ε≥0 (m≥4)0
Hermd(R) (d≥3) 1 Gr R(r, d)r(d−r) 4S 21 −4TFails≥15/22
Hermd(C) (d≥2) 2 Gr C(r, d) 2r(d−r) 8S 21 = 2∥P−Q∥4 ε >00
Hermd(H) (d≥2) 4 Gr H(r, d) 4r(d−r) 16S 21 + 8T ε≥00
h3(O) (Albert) 8OP 2 =F4/Spin(9) 16 32(1−c) 2 + 24c(1−c)ε≥00
identity (Theorem 2.2):
X
α
d2
dt2


t=0
φ(⟨Pα(t), Qα(t)⟩) = 4φ′(C)
"
β
 rX
a=1
(1−c a)
2
+ (β−2)
rX
a=1
ca(1−c a)
#
+ 8φ′′(C)
rX
a=1
ca(1−c a)2.(2)
The single coefficient ( β− 2) completely governs the global synchronization landscape across
the entire JvNW classification! Geometrically, inside every 2 × 2 principal-angle Peirce block
of dimension β, onerealgeodesic direction contributes (2 ca − 1)2 = 1 − 4ca(1 −c a), while
the remaining ( β− 1)imaginary/transversedirections stay aligned and contribute +1 each.
Thus β≥ 2 supplies at least one imaginary/transverse escape direction per principal angle,
annihilating every spurious local maximum on every connected graph, whereas β = 1—precisely
S1 and all real Grassmannians GrR(r, d)—has zero imaginary directions and suffers a negative
curvature trap wheneverc a >1/2.
1.2 Contributions and Verification Architecture
Our main results are structured into five interlocking theorems:
1. Theorem 2.2 (Universal Jordan–Dyson Conformal Hessian Identity):Exact
coordinate-free Peirce-decomposition derivation of (2), the first-variation square sum
8 P
a ca(1−c a)2, and the tangent-norm traceβr(d−r) across all five JvNW families.
2. Theorem 3.1 (Universal β≥ 2Benign Landscape and Quantitative Strict-Saddle
Bound):Proves µc(Mr(J )) = 0 for all β≥ 2, all ranks 1 ≤r < d, and all increasing convex
φ (including φ(t) = eγt for all γ >0), with an explicit Rayleigh-quotient escape eigenvalue
lower bound.
3. Theorem 3.2 (Nonlinear Power/Log-Fidelity Phase Diagram and β = 1Obstruc-
tion):Extends global synchronization on rank-1 β≥ 2 spaces to all concave power potentials
(c + ε)α (α >0), separates β = 2 from β≥ 3 under log(c + ε), and proves the universal π/4
acute-angle obstruction for spurious local maxima onRP d−1.
4. Theorem 4.1 (Exact Four-Block Spectral Lifting and Multistability Collapse
on GrR(r, d)):Decomposes the Riemannian Hessian of lifted planar equilibria on GrR(r, d)
with zero cross-terms, matches nullity to the O(d)-orbit dimension, and proves that cycle
attractors collapse from ⌊(n− 1)/4⌋ on RP1 to the unique M¨ obius half-twistq = 1 on every
GrR(r, d) with (r, d)̸= (1,2).
5. Theorem 5.1 (Dimension-Persistent High-Density Chasm µc(GrR(r, d)) ≥ 15/22):
Proves analytically that all out-of-plane modes of the continuum ring graphon Wµ remain
strictly negative for all µ∈ (0, 1) (lifting µ∗ ≈ 0.680923), and certifies via exact rational
4

--- Page 5 ---
Machin–Taylor interval arithmetic that the simple unweighted blow-up family Gm = C22(ℓ =
7)[Km] (N = 22m vertices, (15m− 1)-regular) harbors strict spurious local maxima on
GrR(r, d) for every m≥ 1 and every 1 ≤r < d, establishing µc(GrR(r, d)) ≥ 15/22 =
0.681818. . ..
All core algebraic collapse identities, concrete rational witnesses across all five JvNW
families (including direct Fano-plane octonion evaluation in the 27-dimensional Albert
algebra h3(O)), exact C6 four-block eigenbases, and C22(ℓ = 7)[ Km] interval certificates
are independently verified in two zero-float artifacts: (i) a standalone, zero-Mathlib
Lean 4.36.0 formalization ( lean/JordanDysonSync.lean, 18 /18 theorems compiling un-
der -DwarningAsError=true with zero sorryAx, zero Classical.choice, zero Quot.sound,
zero ofReduceBool, zero trustCompiler) and (ii) an AST-audited zero-float Python suite
(scripts/verify jordan dyson sync.py,ZERO FLOAT AST CLEAN, 5/5pytest).
2 Universal Jordan–Dyson Conformal Hessian Identity
2.1 Euclidean Jordan Algebras and Jordan Grassmannians
Let (J,◦, e) be a finite-dimensional simple Euclidean (formally real) Jordan algebra of rank
d≥ 2 and Peirce multiplicity β [7], equipped with its canonical Aut(J )-invariant inner product
⟨X, Y⟩= tr(X◦Y ) normalized so that every primitive idempotent u satisfies u◦u = u and
⟨u, u⟩= tr(u) = 1. Its real dimension is dim R J=d+ β
2 d(d−1).
For any rank 1≤r≤d−1, define therank-rJordan Grassmannian
Mr(J) :=

P∈ J:P◦P=P,tr(P) =r
	
,
endowed with the Riemannian metric induced from ⟨·,·⟩ on J . For P∈ Mr(J ), the left-
multiplication operator LP (X) = P◦X is self-adjoint with spectrum {0, 1
2 , 1}, yielding the
orthogonal Peirce decomposition
J=V 1(P)⊕V 1/2(P)⊕V 0(P), V λ(P) ={X∈ J:P◦X=λX}.
Differentiating P(t)◦P (t) = P(t) gives TP Mr(J ) = V1/2(P), whose dimension is dimR V1/2(P) =
βr(d−r). Moreover, the operator
ΠP := 4LP (I−L P ) :J → J
has eigenvalues 0 on V1(P)⊕V0(P) and 1 on V1/2(P); hence ΠP is theexact orthogonal projection
ontoT P Mr(J) =V 1/2(P).
Lemma 2.1(Exact Jordan-Automorphism Geodesics).For any P∈ Mr(J )and H∈ J,
let V = Π P (H) = 4( P◦H−P◦ (P◦H )) ∈T P Mr(J ), and define the linear operator
D:= 4[L V , LP ] :J → J. Then:
1.D∈Der (J )is a skew-symmetric derivation of J , so P(t) := exp(tD)(P)lies in Mr(J )for
all t∈R and is the exact Riemannian geodesic of Mr(J )starting at P with initial velocity
V.
2. Its first two derivatives att= 0are
P′(0) =V, P ′′(0) = 2V ◦2 −4P◦V ◦2 = 2(V ◦2)0 −2(V ◦2)1,
whereV ◦2 =V◦V= (V ◦2)1 + (V ◦2)0 ∈V 1(P)⊕V 0(P).
5

--- Page 6 ---
Proof. In every Jordan algebra, [ LA, LB] ∈Der (J ) for all A, B∈ J[7, Prop. II.4.1]. Because
LV and LP are symmetric with respect to ⟨·,·⟩, D = 4[LV , LP ] is skew-symmetric, so exp(tD) ∈
Aut(J) is an isometry preservingM r(J). SinceP◦P=PandP◦V= 1
2 V,
D(P) = 4

V◦(P◦P)−P◦(V◦P)

= 4
1
2 V− 1
4 V

=V.
Similarly, D(V ) = 4

V◦ (1
2 V ) −P◦V ◦2
= 2V ◦2 − 4P◦V ◦2. By the Peirce multiplication rules
V1/2(P) ◦V 1/2(P) ⊂V 1(P) ⊕V 0(P), writing V ◦2 = (V ◦2)1 + (V ◦2)0 gives P◦V ◦2 = (V ◦2)1 and
therefore D(V ) = 2(V ◦2)0 − 2(V ◦2)1 ∈V 0(P) ⊕V 1(P) = (TP Mr(J ))⊥. Because P′′(0) = D(V )
is purely normal to Mr(J ) at t = 0 (and by exp(tD)-invariance, P′′(t) ⊥T P(t) Mr(J ) for all t),
P(t) is the exact Riemannian geodesic with velocityV.
2.2 Proof of the Master Conformal-Hessian Identity
For any pair P, Q∈ Mr(J ), their relative geometry is specified by r principal-angle squared
cosinesc 1, . . . , cr ∈[0,1]:
 For J = Hermd(F) (F∈ {R,C,H}), the Halmos two-projections (CS) decomposition [ 9, 3]
(obtained overHvia the quaternionic SVD) placesP, Q—after passing to the complements
e−P, e−Q whenever 2r > d, which satisfies ( e−P )α(t) = e−P α(−t) and leaves V1/2,
(C′
α(0))2, C′′
α(0), P
a(1 −c a), P
a ca(1 −c a), and P
a ca(1 −c a)2 invariant since any extra
eigenvalues equal 1—into the simultaneous 2×2-block form
P=
rM
a=1
1 0
0 0

⊕0 d−2r, Q=
rM
a=1
ca sa
sa 1−c a

⊕0 d−2r, s a =
p
ca(1−c a).(3)
 For J = Spin(m + 1) ( d = 2 , r= 1), O(m) = Aut(J ) rotates any pair P = 1
2 (1, x),
Q= 1
2 (1, y) into the real 2-plane span(e1, e2) withc 1 =⟨P, Q⟩= 1+⟨x,y⟩
2 .
 For the exceptional Albert algebra J = h3(O) (d = 3, r = 1 or dual r = 2 via P7→e−P ), the
two-point homogeneity of OP2 = F4/Spin(9) [2] moves any pair (P, Q) by Aut(h3(O)) = F4
into the real upper-left subalgebra Herm 2(R)⊂h 3(O) of the form (3) withr= 1, d= 3.
In all cases,C:=⟨P, Q⟩= Pr
a=1 ca and 1
2 ∥P−Q∥ 2 =r−C= Pr
a=1(1−c a).
Theorem 2.2(Universal Jordan–Dyson Conformal Hessian Identity).Let J be any simple
Euclidean Jordan algebra of rank d≥ 2and Peirce multiplicity β, let1 ≤r≤d− 1, and let
{Hα} be any orthonormal basis of J . For any P, Q∈ Mr(J )with principal squared cosines
c1, . . . , cr ∈ [0, 1]( C = Pr
a=1 ca) and any C2 function φ : [0, r] →R , let Pα(t), Qα(t)be the
geodesics of Lemma 2.1 generated byH α. Then:
X
α
∥VP (Hα)∥2 =β r(d−r) = dim R Mr(J),(4)
X
α
 d
dt


t=0
⟨Pα(t), Qα(t)⟩
2
= 8
rX
a=1
ca(1−c a)2,(5)
X
α
d2
dt2


t=0
φ

⟨Pα(t), Qα(t)⟩

= 4φ′(C)
"
β
 rX
a=1
(1−c a)
2
+ (β−2)
rX
a=1
ca(1−c a)
#
+ 8φ′′(C)
rX
a=1
ca(1−c a)2.(6)
Proof.SinceV P (Hα) = ΠP (Hα) and ΠP is an orthogonal projection ontoV 1/2(P),
X
α
∥VP (Hα)∥2 =
X
α
⟨Hα,Π P Hα⟩= tr J (ΠP ) = dimR V1/2(P) =βr(d−r),
6

--- Page 7 ---
proving (4). For (5), writing Cα(t) = ⟨Pα(t), Qα(t)⟩, we have C′
α(0) = ⟨ΠP Hα, Q⟩+⟨P, ΠQHα⟩ =
⟨Hα, ΠP Q + ΠQP⟩. By Parseval’s identity, P
α(C′
α(0))2 = ∥ΠP Q + ΠQP∥2. In the simultaneous
block form (3), the blocks are pairwise orthogonal, and in the a-th real 2 × 2 block with
Pa = diag(1,0),Q a =
ca sa
sa 1−ca

, direct computation gives
ΠPaQa =
 0s a
sa 0

,Π QaPa =
2ca(1−c a)s a(1−2c a)
sa(1−2c a)−2c a(1−c a)

.
Each has Frobenius norm squared 2s 2
a = 2ca(1−c a), and their inner product is 2s 2
a(1−2c a) =
2ca(1−c a)(1−2c a). Hence
∥ΠPaQa + ΠQaPa∥2 = 4ca(1−c a) + 4ca(1−c a)(1−2c a) = 8ca(1−c a)2,
independent ofβandd; summing overa= 1, . . . , rproves (5).
For (6), by the chain rule C′′
α(0) multiplies φ′(C) and (C′
α(0))2 multiplies φ′′(C), so it suffices
to compute P
α C′′
α(0) = P
α

⟨P′′
α(0), Q⟩+⟨P, Q′′
α(0)⟩+ 2⟨Π P Hα,Π QHα⟩

.
Step 1 (Geodesic acceleration sum):Since Π P is an orthogonal projection, P
α VP (Hα)◦2 =P
u u◦2, where{u}runs over an orthonormal basis ofV 1/2(P). For every unitu∈V 1/2(P), the
Peirce trace identity tr((u◦2)1) = tr((u◦2)0) = 1
2 ∥u∥2 = 1
2 holds [7, Ch. IV], and the stabilizer
KP = {g∈Aut (J ) : g(P) = P} acts irreducibly on the trace-zero subspaces of the simple
Euclidean Jordan subalgebras V1(P) and V0(P) [7, Ch. IV–V]: explicitly, for Hermd(F) the
block-unitary group U(r,F) ×U (d−r,F ) acts irreducibly on trace-zero Hermitian r×r and
(d−r ) × (d−r ) blocks; for Spin(m + 1), V1(P) = RP and V0(P) = R(e−P ) are 1-dimensional;
and for h3(O) at P = E11, V1(P) = RE11 is 1-dimensional while V0(P) ∼= Spin(9) = R⊕R 8 has
8-dimensional trace-zero part on which KP = Spin(9) acts transitively via SO(8) [2]. By Schur’s
lemma, P
u(u◦2)1 is a scalar multiple of P and P
u(u◦2)0 is a scalar multiple of e−P . Matching
traces tr(P
u(u◦2)1) = 1
2 βr(d−r) against tr(P) =rand tr(e−P) =d−ryields
X
α
(VP (Hα)◦2)1 = β(d−r)
2 P,
X
α
(VP (Hα)◦2)0 = βr
2 (e−P).
By Lemma 2.1, P
α P′′
α(0) = 2 P
α(V ◦2)0 − 2 P
α(V ◦2)1 = βre−βdP . Taking the inner product
withQ(using⟨e, Q⟩=r,⟨P, Q⟩=C) and adding the symmetricP↔Qterm gives
X
α

⟨P′′
α(0), Q⟩+⟨P, Q′′
α(0)⟩

= 2βr2 −2βdC.(7)
Step 2 (Peirce projection overlap trJ (ΠP ΠQ)):By Parseval’s identity, P
α⟨ΠP Hα, ΠQHα⟩ =
trJ (ΠP ΠQ). Assuming without loss of generality 2 r≤d (else replace P, Qby e−P, e−Q ),
decompose J into the Peirce blocks of the d-frame in (3), consisting of r index pairs {2a− 1, 2a}
(a= 1, . . . , r) andd−2rspectator indicesk∈ {2r+ 1, . . . , d}:
(i) Diagonal2 × 2block a (1 ≤a≤r , dimension2 + β):Here V1/2(P) is the β-dimensional
off-diagonal space V2a−1,2a. Because Qa is rotated from Pa by angle θa (cos2 θa = ca) inside
thereal2 ×2 subalgebra, the single real tangent direction rotates by angle 2 θa (contributing
cos2(2θa) = (2ca −1)2 = 1−4ca(1−ca)), whereas the remaining (β− 1) imaginary/transverse
directions are fixed pointwise by this real rotation (contributing +1 each). Total per block:
β−4c a(1−c a).
(ii) Off-diagonal2 × 2pair block( a, b)(1 ≤a < b≤r, dimension4 β):Because the rotations
Rθa, Rθb are real orthogonal, they act identically on each of the β real components of F2×2.
On R2×2, ΠP (M) = PaM(I−P b)+(I−P a)MPb and ΠQ(M) = QaM(I−Q b)+(I−Q a)MQb.
Using the Kronecker trace identity tr(M7→AMB ) = tr(A) tr(B) together with tr(PaQa) =
7

--- Page 8 ---
0 0.1 0.2 0.3 0.4 0.5 0.6 0.7 0.8 0.9 1
0
10
20
30
β= 1 negative trap
(c >1
2 ,θ < π
4 )c= 1
2
Pairwise fidelityc=⟨P, Q⟩ ∈[0,1] (rankr= 1)
Conformal Hessian traceK β(c) = 4(1−c)(β−2c)
β= 8:OP 2 (Albert algebrah 3(O))
β= 4:HP d−1, S4
β= 3:S 3 (Spin factor Spin(5))
β= 2:CP d−1, S2 (exact critical boundary)
β= 1:RP d−1, S1 (sign flip atc= 1/2)
Figure 1: Exact rank-1 conformal Hessian traceK β(c) = 4(1−c)(β−2c) across all five simple
Euclidean Jordan algebra families of Jordan–von Neumann–Wigner. For β≥ 2 (CPd−1, HPd−1,
OP2, and Sm−1 for m≥ 3), Kβ(c) > 0 strictly on [0 , 1), guaranteeing global synchronization on
every connected graph. Only β = 1 (RPd−1 and S1) crosses zero at c = 1/2 (θ = π/4), opening
the negative curvature trapc∈(1/2,1).
tr((I−P a)(I−Q a)) = ca and tr(Pa(I−Q a)) = tr((I−P a)Qa) = 1 −c a (and analogously
forb) yields
trR2×2 (ΠP ΠQ) = tr(PaQa) tr((I−P b)(I−Q b)) + tr(Pa(I−Q a)) tr((I−P b)Qb)
+ tr((I−P a)Qa) tr(Pb(I−Q b)) + tr((I−P a)(I−Q a)) tr(PbQb)
= 2

cacb + (1−c a)(1−c b)

= 2(ca +c b) + 4(1−c a)(1−c b)−2,
henceβ

2(ca +c b) + 4(1−c a)(1−c b)−2

on the 4β-dimensional block.
(iii) Spectator block( a, k)(1 ≤a≤r ,2 r + 1 ≤k≤d , dimension2 β):Here V1/2(P) is the β-
dimensional space V2a−1,k and V1/2(Q) is rotated byθa into V2a,k, giving trace βcos 2 θa = βca
per pair (a, k), totalingβ(d−2r)C.
Summing (i)–(iii) with S1 = Pr
a=1(1−ca), S2 = Pr
a=1(1−ca)2, C = r−S1, P
a<b(1−ca)(1−cb) =
1
2 (S2
1 −S 2), and P
a ca(1−c a) =S 1 −S 2:
2 trJ (ΠP ΠQ) = 2

rβ−4(S 1 −S 2)

+ 2β

2(r−1)C−r(r−1) + 2(S 2
1 −S 2)

+ 2β(d−2r)C.
Adding (7) cancels every d- and r-dependent term identically (formally verified in Lean 4.36.0
aspeirce general rank collapse):
(2βr2 −2βdC) + 2 trJ (ΠP ΠQ) = 4βS2
1 + 4(β−2)(S 1 −S 2),
establishing (6).
8

--- Page 9 ---
3 Universal Global Synchronization for β≥ 2and Nonlinear
Phase Diagrams
Consider a connected undirected graph G = (V, E) on n = |V| vertices with positive edge weights
wij >0 ({i, j} ∈E) and the synchronization potential onMr(J) n:
Fφ(P1, . . . , Pn) :=
X
{i,j}∈E
wij φ(⟨Pi, Pj⟩).(8)
The global maxima of Fφ (when φ is strictly increasing) are precisely thesynchronizedconfigu-
rationsP 1 =···=P n ∈ Mr(J).
Theorem 3.1(Universal β≥ 2 Benign Landscape and Strict-Saddle Escape Bound).Let J be
any simple Euclidean Jordan algebra with β≥ 2—that is, Spin(m + 1)( m≥ 3, spheres Sm−1),
Hermd(C)(all complex Grassmannians GrC(r, d)), Hermd(H)(all quaternionic Grassmannians
GrH(r, d)), or the Albert algebra h3(O)(the octonionic projective plane OP2)—and let1 ≤r≤
d− 1. Suppose G = (V, E, w)is connected with wij > 0, and φ : [0, r] →R is C2 with φ′(t) > 0
and φ′′(t) ≥ 0on[0 , r](including linear chordal/fidelity coupling φ(t) = t and Jordan/quantum
Transformer attentionφ(t) =e γt for everyγ >0). Then:
1. Every non-synchronized critical point P = (P1, . . . , Pn) ∈ Mr(J )n of Fφ is astrict saddle
with explicit Rayleigh-quotient escape eigenvalue lower bound
λmax

HessF φ(P)

≥ 4
βr(d−r)n
X
{i,j}∈E
wij
"
φ′(Cij)

β(r−C ij)2
+ (β−2)
rX
a=1
cij,a(1−c ij,a)

+ 2φ′′(Cij)
rX
a=1
cij,a(1−c ij,a)2
#
>0.(9)
2. For linear chordal/fidelity coupling φ(t) = t, the factor β cancels on the leading quartic term:
λmax

HessF(P)

≥ 1
r(d−r)n
X
{i,j}∈E
wij ∥Pi −P j∥4
J >0.(10)
3. Consequently, Fφ admits no spurious second-order critical points. If in addition φ isreal-
analyticon[0 , r](covering φ(t) = t and φ(t) = eγt), then both continuous-time Riemannian
gradient flow and discrete-time Riemannian gradient ascent with step size η∈ (0, 1/L)(where
L is the Riemannian Lipschitz gradient constant of Fφ) converge almost globally to the
synchronized manifold, soµ c(Mr(J)) = 0.
Proof. At any critical point P = (P1, . . . , Pn), the Riemannian Hessian HessF φ(P) is evaluated
along the diagonal vector field V (H) := ( VP1 (H), . . . , VPn(H)) ∈T P Mr(J )n by the second
derivative along the product geodesict7→(P 1,H(t), . . . , Pn,H(t)):
⟨V(H),HessF φ(P)[V(H)]⟩= d2
dt2


t=0
Fφ

P1,H(t), . . . , Pn,H(t)

.
Summing over an orthonormal basis{H α}ofJand applying Theorem 2.2 edge by edge gives
X
α
⟨V(H α),HessF φ(P)[V(H α)]⟩
= 4
X
{i,j}∈E
wij

φ′(Cij)

β(r−C ij)2 + (β−2)T ij

+ 2φ′′(Cij)Uij

,
9

--- Page 10 ---
whereT ij = P
a cij,a(1−c ij,a)≥0 andU ij = P
a cij,a(1−c ij,a)2 ≥0. Simultaneously, by (4),
X
α
∥V(H α)∥2 =
nX
i=1
X
α
∥VPi(Hα)∥2 =βr(d−r)n >0.
Since G is connected and P is non-synchronized, at least one edge {i, j} ∈Esatisfies Pi ̸= Pj,
hence r−C ij = 1
2 ∥Pi −P j∥2 > 0. Because β≥ 2, φ′ > 0, and φ′′ ≥ 0, every edge sum-
mand is nonnegative and at least one is strictly positive. By the Rayleigh quotient bound
λmax(HessF φ(P)) P
α ∥V (Hα)∥2 ≥ P
α⟨V (Hα),HessF φ(P)[V (Hα)]⟩, both (9) and (10) follow
immediately, ruling out all spurious second-order critical points. When φ is real-analytic on
[0, r], Fφ is real-analytic on the compact real-analytic manifold Mr(J )n, so every trajectory of
continuous-time gradient flow or small-step ( η <1/L) Riemannian gradient ascent converges to
a single critical point by the  Lojasiewicz gradient inequality [ 1]; since every non-synchronized
critical point is a strict saddle, the stable-manifold theorem [ 12] implies that the set of initial-
izations converging to non-synchronized equilibria has measure zero, establishing almost-global
synchronization andµ c(Mr(J)) = 0.
3.1 Concave Power Interactions, Entropic Log-Fidelity, and the β = 1Ob-
struction
Remarkably, the positive curvature term 4 φ′(c)(1 −c )(β− 2c) is strong enough to overcome
strictlyconcaveinteractions (φ ′′(c)<0) on rank-1 spaces wheneverβ≥2.
Theorem 3.2(Exact Nonlinear Phase Diagram and β = 1 Fidelity Obstruction).Let M1(J ) ∈
{Sm−1,RPd−1,CPd−1,HPd−1,OP2} be any rank-1Jordan projective space with Peirce multiplicity
β.
1. Power interactions φ(c) = (c + ε)α (α >0, ε≥0):For every pair P, Q∈ M1(J )with
c=⟨P, Q⟩ ∈[0,1)andc+ε >0,
X
α
d2
dt2


t=0
(cα(t) +ε) α = 4α(c+ε) α−2(1−c)
h
c

β−2 + 2α(1−c)

+ε(β−2c)
i
.(11)
For every β≥ 2and every α >0(including strictly concave powers0 < α <1, such as
regularized Uhlmann amplitude fidelity √c+ε ), the right-hand side of (11) isstrictly positive
for all c∈ [0, 1)with c + ε >0; hence every connected graph has no spurious local maxima
(in the interior{c ij >0}whenε= 0, and globally on all ofM 1(J) n whenε >0).
2.Entropic log-fidelityφ(c) = log(c+ε)(ε≥0,c+ε >0):
X
α
d2
dt2


t=0
log(cα(t) +ε) = 4(1−c)
(c+ε) 2
h
(β−2)c+ε(β−2c)
i
.(12)
This produces a sharp separation in the conformal-Hessian certificate between β = 2and
β≥ 3: at β = 2( CPd−1, S2), (12) equals 8ε(1−c)2
(c+ε)2 , which certifies absence of spurious local
maxima for all ε >0but vanishes identically in the unregularized limit ε→ 0+; for all β≥ 3
(Sm with m≥ 3, HPd−1, and OP2), (12) satisfies ≥ 4(β−2)c(1−c)
(c+ε)2 > 0 even at ε = 0, certifying
absence of spurious local maxima on{c ij >0}.
3. Universal β = 1fidelity obstruction:On any real Grassmannian GrR(r, d)(1 ≤r <
d) and any positively weighted graph G = (V, E, w), every local maximum P of F(P) =P
{i,j}∈E wij tr(PiPj)satisfies
X
{i,j}∈E
wij
" rX
a=1
(1−c ij,a)
2
−
rX
a=1
cij,a(1−c ij,a)
#
≤0.(13)
10

--- Page 11 ---
In particular, on RPd−1 (r = 1), every non-synchronized local maximum satisfies P
e∈E we(1−
ce)(2ce − 1) ≥ 0, so its(1 −c e)-weighted mean fidelity is at least1 /2. Consequently,every
spurious local maximum on RPd−1 (in any dimension d≥ 2) either contains an edge with
strictly ce > 1/2 (acute angle < π/4) or satisfies ce = 1 /2 ( θe = π/4) on every non-
synchronized edge. In particular, this unconditionally rules out all strictly > π/4-separated
local maxima (ce < 1/2on all non-synchronized edges)—including all orthogonal frames, all
real MUBs in Rd for d≥ 3( c = 1/d≤ 1/3), and real equiangular-line frames with c <1/2
(such as the six icosahedral diagonals inR 3, wherec= 1/5).
Proof. Substitute φ′(c) = α(c+ε)α−1, φ′′(c) = α(α− 1)(c+ε)α−2 into (6) at r = 1 and apply the
polynomial identity ( β− 2c)(c + ε) + 2(α− 1)c(1 −c ) = c(β− 2 + 2α(1 −c )) + ε(β− 2c)
(Lean 4.36.0 power interaction algebraic identity); strict positivity for β≥ 2, α >
0, c∈ [0, 1), c + ε > 0 is verified in power interaction beta ge 2 positivity. Setting
φ′(c) = ( c + ε)−1, φ′′(c) = −(c + ε)−2 yields (12) (log fidelity algebraic identity and
log fidelity beta2 vs beta3 separation). Finally, at any local maximum on GrR(r, d),
HessF (P) ⪯ 0 implies P
α⟨V (Hα),HessF (P)[V (Hα)]⟩ ≤0, which by (6) at β = 1 gives (13); for
r = 1, if ce < 1/2 for all non-synchronized edges then 4(1 −c e)(1 − 2ce) > 0, contradicting (13)
(beta1 fidelity obstruction).
4 Exact Four-Block Spectral Lifting and Multistability Collapse
onGr R(r, d)
We now turn to the unique exceptional case β = 1: real Grassmannians GrR(r, d) (1 ≤r < d).
Given any positively weighted graph G = ( V, E, w) and any planar RP1 configuration θ =
(θ1, . . . , θn) ∈R n with unit vectors xk = (cosθ k,sinθ k, 0, . . . ,0)⊤ ∈R d, define itssingle-direction
Grassmannian liftP(θ) = (P 1, . . . , Pn)∈Gr R(r, d)n by
Pk :=x kx⊤
k +P fix, P fix :=
r+1X
j=3
eje⊤
j ,(14)
whereP fix = 0 whenr= 1. Clearly tr(P iPj) = (r−1) + cos 2(θi −θ j).
Define the twon×nsymmetric graph operators associated with ∆ ij :=θ i −θ j:
(H∥)ij :=
(
wij cos(2∆ij)i̸=j,
−P
l̸=i wil cos(2∆il)i=j, (15)
(H⊥)ij :=
(
wij cos(∆ij)i̸=j,
−P
l̸=i wil cos2(∆il)i=j, (16)
together with the weighted graph Laplacian ( LG)ij = −wij (i̸ = j), (LG)ii = P
l̸=i wil. Notice
that at any RP1-critical point (P
j wij sin(2∆ij) = 0), both1 ∈ker (H∥) and span(cosθ,sinθ ) ⊆
ker(H⊥), because
(H⊥ cosθ) i =
X
j
wij cos ∆ij

cosθ i cos ∆ij + sinθi sin ∆ij

−
X
j
wij cos2 ∆ij

cosθ i
= 1
2 sinθ i
X
j
wij sin(2∆ij) = 0,
and identically (H⊥ sinθ) i = 0.
Theorem 4.1(Exact Four-Block Spectral Lifting and Topological Multistability Collapse).Let
G = (V, E, w)be a connected positively weighted graph and let θ = (θ1, . . . , θn)be a critical point
11

--- Page 12 ---
of FRP1 (θ) = P
{i,j}∈E wij cos2(θi −θ j). Then its lift P(θ) ∈Gr R(r, d)n in (14) is a critical point
ofF(P) = P
{i,j}∈E wij tr(PiPj), and:
1. Exact four-block Hessian decomposition:In the canonical tangent coordinates Bk ∈
R(d−r)×r mapping to Xk = VkBkU⊤
k −U kB⊤
k V ⊤
k (with Uk = [ xk, e3, . . . , er+1]and Vk =
[yk, er+2, . . . , ed], yk = (−sinθ k,cosθ k, 0, . . . ,0)⊤, where ∥P(1)
k ∥2
F = 2∥Bk∥2
F ), the Rieman-
nian Hessian quadratic form in Bk coordinates (twice the Hessian operator spectrum in the
orthonormal basis Bk/
√
2, preserving all signs, inertia, and nullity) hasidentically zero
cross-termsbetween the four matrix blocks ofB k:
HessGrR(r,d)n F(P(θ)) ∼= 2H∥ ⊕(2H ⊥)⊕(d−r−1) ⊕(2H ⊥)⊕(r−1) ⊕(−2L G)⊕(r−1)(d−r−1),
(17)
givingd−2identical copies of2H ⊥ in total.
2. Exact O(d)-orbit rigidity:If H∥ ⪯ 0with dim ker(H∥) = 1and H⊥ ⪯ 0with
dim ker(H⊥) = 2, thenHessF(P(θ))⪯0with total nullity
1 + 2(d−2) + (r−1)(d−r−1) =
d
2

−
r−1
2

−
d−r−1
2

= dim

O(d)·P(θ)

,
soP(θ)is astrict (Bott–Morse non-degenerate) spurious local maximumonGr R(r, d)n.
3. Topological multistability collapse on cycles Cn (⌊(n− 1)/4⌋ →1):On the unweighted
cycle Cn, consider the q-half-twist θk = qπk
n (1 ≤q < n/4, cos(2qπ
n ) > 0). On RP1 = GrR(1, 2),
all ⌊(n− 1)/4⌋ such equilibria are strict local maxima. By contrast, oneveryhigher real
GrassmannianGr R(r, d)with(r, d)̸= (1,2):
 every even q≥ 2unwinds out of plane with positive eigenvalue λmax(H⊥) = 2 cos(qπ
n )

1 −
cos(qπ
n )

>0;
 every odd q≥ 3unwinds out of plane with positive eigenvalue λmax(H⊥) =
2 cos(qπ
n )

cos(π
n)−cos( qπ
n )

>0;
 only the fundamental M¨ obius half-twistq = 1( n≥ 5) survives, with strictly negative
non-rotational out-of-plane spectrumλ ⊥-nonrot
max (H⊥) = 2 cos(π
n)

cos(3π
n )−cos( π
n)

<0.
Proof. Write Bk =
uk w⊤
k
vk Zk

with uk ∈R , vk ∈R d−r−1, wk ∈R r−1, Zk ∈R (d−r−1)×(r−1). Under
the geodesic Pk(t) = exp(tXk)Pk exp(−tXk), the first-order variation is P(1)
k = VkBkU⊤
k +
UkB⊤
k V ⊤
k , whose four blocks live in pairwise orthogonal subspaces of Herm d(R):
(1,1)-blocku k: supported on span(e 1, e2)⊗span(e 1, e2), givingP (1)
k |11 =u k(ykx⊤
k +x ky⊤
k );
(>1,1)-blockv k: supported on span(e r+2, . . . , ed)⊗span(e 1, e2);
(1, >1)-blockw k: supported on span(e 1, e2)⊗span(e 3, . . . , er+1);
(>1, >1)-blockZ k: supported on span(e r+2, . . . , ed)⊗span(e 3, . . . , er+1).
Because Pl = xlx⊤
l + Pr+1
j=3 eje⊤
j is block-diagonal with respect to the triple orthogonal splitting
Rd = span(e1, e2) ⊕span (e3, . . . , er+1) ⊕span (er+2, . . . , ed), both the cross terms 2 tr(P(1)
k P(1)
l )
and the second-order terms 2 tr((VkBkB⊤
k V ⊤
k −U kB⊤
k BkU⊤
k )Pl) vanish identically between
distinct blocks! Evaluating each diagonal block directly yields:
Blocku k: 4 P
{i,j} wij

cos(2∆ij)uiuj − 1
2 cos(2∆ij)(u2
i +u 2
j )

= 2u⊤H∥u;
 Each coordinate of vk (d−r− 1 copies): 4 P
{i,j} wij

cos(∆ij)vivj − 1
2 cos2(∆ij)(v2
i + v2
j )

=
2v⊤H⊥v;
12

--- Page 13 ---
 Each coordinate of wk (r− 1 copies): xk is replaced by yk (θk 7→θ k + π/2), leaving ∆ij and
hence cos(∆ij) and cos2(∆ij) identical, giving 2w ⊤H⊥w;
 Each entry of Zk ((r− 1)(d−r− 1) copies): 2 tr(P(1)
k P(1)
l ) = 4zkzl and 2 tr(P(2)
k Pl +PkP(2)
l ) =
−2(z2
k +z 2
l ), yielding−2z ⊤LGz.
This proves (17). The dimension identity in (2) is purely algebraic (Theorem 14 of Table 2),
and the stabilizer of P(θ) in SO(d) is SO(r− 1) ×SO (d−r− 1) (fixing span(e1, e2) since P(θ)
spansR 2 non-synchronously), confirming exact Bott–Morse orbit rigidity.
For (3) on Cn with θk = qπk
n (1 ≤q < n/4, so cos(qπ
n ) >
√
2
2 > 0), the closing edge ( n− 1, 0)
satisfiesθ n−1 −θ 0 = qπ(n−1)
n =qπ− qπ
n , so cos(θn−1 −θ 0) = (−1)q cos(qπ
n ).
 If q≥ 2 iseven, H⊥ = cos(qπ
n )A(Cn) −2 cos2(qπ
n )In is periodic; testing v =1gives eigenvalue
2 cos(qπ
n )(1−cos( qπ
n ))>0.
 If q≥ 3 isodd, H⊥ = cos(qπ
n )Aanti(Cn) − 2 cos2(qπ
n )In is antiperiodic, with eigenvalues
2 cos(qπ
n )

cos((2m+1)π
n ) −cos (qπ
n )

for m = 0 , . . . , n−1. At m = 0, since 1 < q < n/4,
cos(π
n)>cos( qπ
n )>0, giving a strictly positive eigenvalue.
 If q = 1 (n≥ 5), the eigenvalues of H⊥ are 2 cos(π
n)

cos((2m+1)π
n ) −cos (π
n)

≤ 0, vanishing
only at m = 0 and m = n− 1 (the 2-dimensional rotational kernel span(cosθ,sinθ ))
and strictly bounded above by 2 cos(π
n)(cos(3π
n ) −cos (π
n)) < 0 on all remaining modes
(multistability collapse odd even).
Remark 4.2(Exact Rational Verification on GrR(2, 4) over C6).On C6 with q = 1 (θk = kπ/6),
all coordinates lie in Q(
√
3). Our zero-float symbolic suite builds the full 24 × 24 Riemannian
Hessian of GrR(2, 4) directly from the matrix geodesics, verifies identically zero cross-block
entries across all 24 × 24 pairs, and certifies the exact integer spectra {0,−1,−1,−3,−3,−4}
(2H∥), {0, 0,−3,−3,−6,−6} (two copies of 2 H⊥), and {0,−2,−2,−6,−6,−8} (−2LC6 ), with
total nullity 6 = dim(O(4)·P) (Lean 4.36.0c6 gr r 2 4 four block exact).
5 Dimension-Persistent High-Density Chasm on Real Grassman-
nians
On spheres Sd−1, adding a single extra dimension ( d = 2 → 3) collapses µc from ≥ 11/16 to
0. We now prove that on real Grassmannians GrR(r, d),no amount of ambient dimension d or
subspace rankrsuppresses dense spurious local maxima.
Theorem 5.1(Dimension-Persistent High-Density Chasm for GrR(r, d)).Let1 ≤r < d be
arbitrary.
1. Analytic Continuum Ring Lifting:For the1-band ring graphon Wµ(x) =1 |x|≤µ/2 on
R/Z with density µ∈ (0, 1)and fundamental half-twist θ(x) = πx, every non-rotational
out-of-plane eigenvalue (k= 2m+ 1≥3) is strictly negative forallµ∈(0,1):
λ⊥(k;µ) := 2
Z µ/2
0
cos(πx)

cos(kπx)−cos(πx)

dx <0.(18)
Hence the exact Wiley–Strogatz–Girvan in-plane threshold µ∗ ≈ 0.6809228343(the unique
root in(0,1)of2πµ+ sin(2πµ)−4 sin(πµ) = 0) lifts intact toGr R(r, d)for all1≤r < d.
13

--- Page 14 ---
2. Explicit Simple-Graph Dense Family ( µc(GrR(r, d)) ≥ 15/22):For every integer cluster
size m≥ 1, let Gm = C22(ℓ = 7)[Km]be the m-fold clique blow-up of the7-nearest-neighbor
circulant on22clusters (an unweighted simple(15 m− 1)-regular graph on N = 22m vertices
with degree density µm = 15m−1
22m−1 ↑ 15
22 = 0.681818 . . . > µ∗). Assigning θv = πj
22 to all m
vertices in clusterj∈ {0, . . . ,21}, the lifted configurationP(θ)∈GrR(r, d)22m has:
intra-clusterH ∥ eigenvalue−m

1 + 2P7
s=1 cos(2πs
22 )

<−4m(multiplicity22(m−1));
 all11non-zero inter-cluster H∥ modes2 m P7
s=1 cos(2πs
22 )(cos(2πm′s
22 ) − 1) <− m
40 (m′ =
1, . . . ,11);
 intra-cluster H⊥ eigenvalue −m

1 + 2P7
s=1 cos2(πs
22 )

<− 10m (multiplicity22( m− 1));
 all10non-rotational inter-cluster H⊥ modes2 m P7
s=1 cos(πs
22 )(cos(πks
22 )−cos(πs
22 )) <− 9m
(k= 3,5, . . . ,21).
Therefore P(θ)is a strict Bott–Morse spurious local maximum on GrR(r, d)22m for every
m≥1and every1≤r < d, proving uniformly
µc

GrR(r, d)

≥ 15
22 = 0.681818. . .∀1≤r < d.(19)
Proof. Part (1):Fix µ∈ (0, 1) and an odd integer k≥ 3, and set t = πµ∈ (0, π), so sint >0.
By elementary induction, |sin (kt)|< ksint for every t∈ (0, π) and k≥ 2 (base k = 2:
|sin 2t| = 2|cost|sint < 2 sint ; inductive step: |sin ((k +1)t)| ≤ |sin(kt)||cost| +|cos (kt)|sint <
ksint+ sint= (k+ 1) sint). Therefore sin(kt)
k <sint, which gives
Z µ/2
0
cos2(kπx)dx= µ
4 + sin(kπµ)
4kπ < µ
4 + sin(πµ)
4π =
Z µ/2
0
cos2(πx)dx.
Applying Cauchy–Schwarz immediately yields
Z µ/2
0
cos(πx) cos(kπx)dx≤
sZ µ/2
0
cos2(πx)dx·
Z µ/2
0
cos2(kπx)dx <
Z µ/2
0
cos2(πx)dx,
provingλ ⊥(k;µ)<0 for everyµ∈(0,1) and every oddk≥3.
Part (2):On the clique blow-upG m =C 22(ℓ= 7)[K m], every vertex in clusterjhasm−1
intra-cluster neighbors (at ∆ = 0, where cos 0 = cos 2 · 0 = 1) and m neighbors in each cluster
j±s (mod 22) for s = 1, . . . ,7, giving exact regularity 15 m− 1. By S22
m -symmetry, both H∥
andH ⊥ decompose orthogonally into:
 the 22( m− 1)-dimensional intra-cluster subspace (zero sum within each Km): because
the Laplacian of Km has exact eigenvalue m on1 ⊥
m (even though each vertex has m− 1
neighbors, the off-diagonal −1 entries on1 ⊥
m add +1 to m− 1), both H∥ and H⊥ act on
every intra-cluster mode as −m plus the inter-cluster diagonal, yielding exact eigenvalues
−m

1 + 2P7
s=1 cos(2πs
22 )

and −m

1 + 2P7
s=1 cos2(πs
22 )

withzero finite-size errorfor all
m≥1;
 the 22-dimensional cluster-constant subspace: acting as m times the circulant H∥(C22(7)) and
antiperiodic skew-circulant H⊥(C22(7)), whose eigenvalues are precisely the trigonometric
sums listed in the theorem.
Using Machin’s exact identity π = 16 arctan(1/5) − 4 arctan(1/239) and alternating Tay-
lor enclosures in pure rational arithmetic ( scripts/verify jordan dyson sync.py), we ob-
tain certified 10 −6-precision rational brackets for cos(kπ
22 ) ( k = 1 , . . . ,10), from which pure
integer interval arithmetic in Lean 4.36.0 ( c22 r7 dense witness all modes negative and
c22 r7 density bounds) proves all 23 non-rotational eigenvalue bands are strictly negative
(the tightest being inter-cluster H∥(m′ = 1) <− 0.025568 m and inter-cluster H⊥(k = 3) <
−9.114353m). Applying Theorem 4.1(2) completes the proof of (19).
14

--- Page 15 ---
2 3 4 5 6 7 8
0
0.2
0.4
0.6
0.8
Dimension-persistent
β= 1 vs.β≥2
chasm (≥15/22)
Ambient dimensiond
Global synchronization thresholdµ c(M)
Kuramoto upper boundµ c(S1)≤3/4 [11]
Real Grassmannians GrR(r, d) (β= 1):µ c ≥ 15
22 (Thm. 5.1)
SpheresS d−1: drops from [11/16,3/4] atd= 2 to 0 (d≥3)
GrC(r, d) (β= 2), GrH(r, d) (β= 4),OP 2 (β= 8):µ c = 0 (Thm. 3.1)
Figure 2: Comparison of the minimum-degree global synchronization threshold µc(M) as a
function of ambient dimension d. Spheres Sd−1 collapse to µc = 0 at d = 3; complex/quaternionic
Grassmannians and OP2 satisfy µc = 0 for all d≥ 2; real Grassmannians GrR(r, d) (β = 1)
maintain a dimension-persistent high-density chasm µc ≥ 15/22 ≈ 0.6818 across all 1 ≤r < das
d→ ∞.
Remark 5.2(Spectral-Gap Heuristic at the C4 Razor’s Edge and the 11 /16 Barrier).On the
4-cluster C4 blow-up (θj = jπ/4, µ = 3/4), the in-plane Hessian H∥ vanishes identically on
inter-cluster modes (the “razor’s edge” exploited by Canale [ 4] and subsequent split-cluster
constructions to push µc(S1) to 11 /16 = 0 .6875 and beyond). By contrast, H⊥ at the C4
razor’s edge has inter-cluster antiperiodic eigenvalues
√
2
2 (±
√
2) − 2(1
2 ) ∈ {0,−2} and intra-
cluster eigenvalue −2, exhibiting astrict negative spectral gap of −2. Although split-cluster
constructions alter the graph structure and therefore are not fixed-operator perturbations, this
wide negative gap strongly suggests that higher dense S1 lower bounds built near the C4 razor’s
edge also preserveH ⊥ ⪯0 and lift directly to Gr R(r, d) (see Open Problem 7.1).
6 Formal Verification in Lean 4.36.0 and Zero-Float Audit
To guarantee zero algebraic slips, zero floating-point artifacts, and complete reproducibility,
we pair this paper with two independent machine-checkable verification suites archived at
https://github.com/lluiseriksson/jordan-dyson-synchronization-dichotomy:
1. Pure-Constructive Lean 4.36.0 Formalization( lean/JordanDysonSync.lean):
Compiles cleanly under -DwarningAsError=true with zero external dependencies
(zero Mathlib). All 18 theorems are audited by lean/AuditAxioms.lean (archived
in data/lean axioms audit.txt), confirming zero sorryAx, zero Classical.choice, zero
Quot.sound, zero Lean.ofReduceBool, and zero Lean.trustCompiler: 4 theorems depend
onno axioms whatsoeverand 14 depend solely on [propext]. Notably, Theorems 6–7
directly implement the Fano-plane octonion multiplication table and the full 27-dimensional
exceptional Albert Jordan algebra h3(O) inside the Lean 4.36.0 kernel, certifying at the ratio-
nal Pythagorean pair c = 9/25 with generic non-real unit octonion q = 1
5 (1, 1, 1, 1, 2, 2, 2, 3)
15

--- Page 16 ---
Table 2: Summary of the 18 standalone Lean 4.36.0 theorems in lean/JordanDysonSync.lean
(all compiled with -DwarningAsError=true; zero sorryAx, zero Classical.choice, zero
Quot.sound, zeroofReduceBool).
# Lean 4.36.0 Theorem Name Mathematical Content Verified Axioms
1peirce generalrankcollapseExact rank-rPeirce trace collapse to 4βS 21 + 4(β−2)(S1 −S2)[propext]
2peirce rank2explicitExplicit rank-2 two-angle Peirce collapse over (β, d, c 1, c2, M)[propext]
3peirce rank1dysonpositivityStrict positivity 4(M−c)(βM−2c)>0 forβ≥2,c < M[propext]
4peirce generalrankbetage2 positivityGeneral-rank strict positivity & Rayleigh lower bound (β≥2)[propext]
5spin factorbeta1 to5 exactDirect Jordan sum for Spin(3). . .Spin(7) (S 1. . . S5,c= 16/25)[propext]
6albert octonionop2idempotent27-dim Albert algebrah 3(O) idempotency atc= 9/25, genericq∈ONone
7albert octonionop2conformalhessianExact 27-dimOP2 (β= 8) conformal sum (11648/625,18432/15625,16)None
8herm r c h rank1exactDirect Herm 3(R),Herm3(C),Herm3(H) sums with non-real phasesNone
9power interactionalgebraicidentityExact rational (c+ε)p/qconformal curvature identity (q >0)[propext]
10power interactionbetage2 positivityStrict positivity forβ≥2, rationalα=p/q >0 (incl. concave),ε≥0[propext]
11log fidelityalgebraicidentityExact log(c+ε) conformal curvature numerator identity[propext]
12log fidelitybeta2vsbeta3separationSharp separation:β= 2 vanishes atε= 0,β≥3 stays≥Mc >0[propext]
13beta1 fidelityobstructionUniversalβ= 1 acute-angle obstruction (c≥1/2) onRP d−1 [propext]
14od orbitdimensionidentityExact nullity = dim(O(d)·P) identity across all (r, d)[propext]
15multistabilitycollapseoddevenDestabilization of evenq≥2 and oddq≥3; stability ofq= 1[propext]
16c6 grr 2 4 fourblockexactExactZandQ( √3) eigenbases of all 4 blocks on GrR(2,4),C6 [propext]
17c22 r7densewitnessallmodesnegativePure integer interval certification of all 23 bands ofC22(7)[Km]None
18c22 r7densityboundsRegular densityµ m= (15m−1)/(22m−1)∈[2/3,15/22) and 15/22>0.6818[propext]
that P
H d2/dt2 = 11648/625 = 4(1 −c )(8 − 2c), P
H(d/dt)2 = 18432/15625 = 8c(1 −c )2,
and P
H ∥V∥ 2 = 16 by pure kernel reduction (rfl) with zero axioms.
2. AST-Audited Zero-Float Python Suite( scripts/verify jordan dyson sync.py):
Enforces an automatic Python AST self-audit rejecting all float literals, float/evalf/N
calls, and floating-point libraries ( numpy, scipy, math, cmath, mpmath), returning
ZERO FLOAT AST CLEAN and 5 /5 passing pytest checks with deterministic certificate
hashmaster sha256:
57907d843a8801d0906a5df14475a25fa7204b5c7a541eb5461ed66df0518a85.
It independently verifies all five JvNW families (including higher-rank Grassmannians
GrR(2, 4), GrR(2, 5), GrC(2, 4), GrC(2, 5), GrH(2, 4) with distinct rational principal angles
c1 = 9/25, c2 = 25/169 and non-real phases), symbolic Peirce collapse, the full 24 ×24 matrix
Hessian of GrR(2, 4) on C6 in Q(
√
3), and Machin–Taylor rational interval enclosures for
C22(ℓ= 7)[K m].
7 Open Problems
We conclude with three concrete open problems emerging directly from the Jordan–Dyson
dichotomy:
Open Problem 7.1(Exact Threshold Equality µc(GrR(r, d)) ?=µ c(S1) and Non-Planar 3 D
Equilibria).Does µc(GrR(r, d)) = µc(S1) hold for all 1 ≤r < d? Two complementary subques-
tions remain open: (a) Do all dense S1 non-synchronizing split-cluster constructions perturbing
the C4 razor’s edge (achieving µ = 11/16 and beyond) satisfy H⊥ ⪯ 0 with 2-dimensional kernel,
lifting directly to GrR(r, d)? (b) Conversely, does there exist a graph G that is globally synchro-
nizing on S1 = RP1 yet admits a genuinely non-planar ( rank≥ 3) spurious local maximum on
RP2?
Open Problem 7.2(Conformal-Hessian Global Synchronization on Simply Connected Lie
Groups and Complex Stiefel Manifolds).Among compact Lie groups and Stiefel manifolds, SU (d)
(d≥ 2), Sp(d) (d≥ 1), StC(r, d) (1 ≤r < d), and StH(r, d) (1 ≤r≤d ) are all simply connected
(π1 = 0). Does there exist a Lie-theoretic conformal vector-field family on SU (d), Sp(d), or
16

--- Page 17 ---
StC(r, d) proving µc = 0 on every connected graph, extending Markdahl–Thunberg–Gon¸ calves’s
r≤ 2
3 d−1 bound for real Stiefel manifolds to all 1≤r < doverCandH?
Open Problem 7.3(Optimal Escape and Mixing Times via the Quartic Strict-Saddle
Bound).Theorem 3.1 gives the universal quantitative escape bound λmax(HessF (P)) ≥
1
r(d−r)n
P
{i,j}∈E wij∥Pi −P j∥4 for every β≥ 2 Jordan Grassmannian. What is the tightest
scaling of the worst-case Riemannian gradient-flow convergence time (from random initialization
to ε-consensus) on GrC(r, d) and OP2 across sparse cycles Cn versus d-regular expander graphs,
and how does the extra +4( β− 2)Tij curvature accelerate escape on GrH(r, d) and OP2 relative
to GrC(r, d)?
AI Assistance and Reproducibility Disclosure.This research was conducted au-
tonomously by Lluis Eriksson using Google Antigravity (Gemini 4 Neon) for mathe-
matical synthesis, adversarial falsification, Lean 4.36.0 formalization, zero-float Python
verification, and manuscript preparation. All theorems, proofs, and verification artifacts
are publicly available under MIT (code/Lean) and CC-BY-4.0 (manuscript) licenses at
https://github.com/lluiseriksson/jordan-dyson-synchronization-dichotomy.
References
[1] P.-A. Absil, R. Mahony, and B. Andrews,Convergence of the iterates of descent methods
for analytic cost functions, SIAM J. Optim.16(2005), no. 2, 531–547.
[2] J. C. Baez,The octonions, Bull. Amer. Math. Soc.39(2002), no. 2, 145–205.
[3] R. Bhatia,Matrix Analysis, Graduate Texts in Mathematics, vol. 169, Springer, New York,
1997.
[4] E. A. Canale,Global synchronization of Kuramoto oscillators on dense graphs,
arXiv:2204.04193 (2022).
[5] E. A. Canale and P. Monz´ on,Exotic equilibria of Harary graphs and a new minimum degree
lower bound for synchronization, Chaos25(2015), 023106.
[6] C. Criscitiello, Q. Rebjock, A. D. McRae, and N. Boumal,Synchronization on circles and
spheres with nonlinear interactions, SIAM J. Appl. Dyn. Syst.25(2026), no. 2, 1207–1237.
[7] J. Faraut and A. Kor´ anyi,Analysis on Symmetric Cones, Oxford Mathematical Monographs,
Clarendon Press, Oxford, 1994.
[8] B. Geshkovski, C. Letrouit, Y. Polyanskiy, and P. Rigollet,A mathematical perspective on
Transformers, Bull. Amer. Math. Soc.62(2025), 427–479.
[9] P. R. Halmos,Two subspaces, Trans. Amer. Math. Soc.144(1969), 381–389.
[10] P. Jordan, J. von Neumann, and E. Wigner,On an algebraic generalization of the quantum
mechanical formalism, Ann. of Math. (2)35(1934), no. 1, 29–64.
[11] M. Kassabov, S. H. Strogatz, and A. Townsend,A global synchronization theorem for
oscillators on a random graph, Chaos32(2022), 093119; andSufficiently dense Kuramoto
networks are globally synchronizing, Chaos31(2021), 073135.
[12] J. D. Lee, I. Panageas, G. Piliouras, M. Simchowitz, M. I. Jordan, and B. Recht,First-order
methods almost always avoid strict saddle points, Math. Program.176(2019), 311–337.
17

--- Page 18 ---
[13] S. Ling, R. Xu, and A. S. Bandeira,On the landscape of synchronization networks: a
perspective from nonconvex optimization, SIAM J. Optim.29(2019), no. 3, 1879–1907.
[14] M. A. Lohe,Non-Abelian Kuramoto models and synchronization, J. Phys. A: Math. Theor.
42(2009), 395101.
[15] A. D. McRae, P. Abdalla, A. S. Bandeira, and N. Boumal,Nonconvex landscapes for Z2
synchronization and graph clustering are benign near exact recovery thresholds, Inf. Inference
14(2025), iaaf006.
[16] J. Markdahl, J. Thunberg, and J. Gon¸ calves,Almost global consensus on then-sphere, IEEE
Trans. Automat. Control63(2018), no. 6, 1664–1675.
[17] J. Markdahl, J. Thunberg, and J. Gon¸ calves,High-dimensional Kuramoto models on Stiefel
manifolds synchronize complex networks almost globally, Automatica113(2020), 108736.
[18] J. Markdahl,Synchronization on Riemannian manifolds: Multiply connected implies multi-
stable, IEEE Trans. Automat. Control66(2021), no. 9, 4311–4318.
[19] A. Sarlette and R. Sepulchre,Consensus optimization on manifolds, SIAM J. Control Optim.
48(2009), no. 1, 56–76.
[20] R. Taylor,There is no non-zero stable fixed point for dense networks in the homogeneous
Kuramoto model, J. Phys. A: Math. Theor.45(2012), 055102.
[21] A. Townsend, M. Stillman, and S. H. Strogatz,Dense networks that do not synchronize and
sparse ones that do, Chaos30(2020), 083142.
[22] R. Yoneda, T. Tatsukawa, and J. Teramae,The lower bound of the network connectivity
guaranteeing in-phase synchronization, Chaos31(2021), 063124.
18
