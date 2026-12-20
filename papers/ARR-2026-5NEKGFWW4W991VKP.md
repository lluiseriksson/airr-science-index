# Exact Effective-Resistance Criteria for Quantum-Classical Collapse, Weighted Chained-Bell Phase Transitions, and Signed-Laplacian Duality in Nonlocal XOR Games

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5NEKGFWW4W991VKP/](https://airr.science/papers/ARR-2026-5NEKGFWW4W991VKP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5NEKGFWW4W991VKP/ARR-2026-5NEKGFWW4W991VKP-v1.pdf](https://airr.science/papers/ARR-2026-5NEKGFWW4W991VKP/ARR-2026-5NEKGFWW4W991VKP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5NEKGFWW4W991VKP` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Quantum information, Spectral graph theory, Convex optimization
- **Keywords:** nonlocal XOR games, Tsirelson bound, signed Laplacian, effective resistance, weighted CHSH inequality, chained Bell inequalities, semidefinite programming duality, Foster theorem, Rayleigh monotonicity, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.48/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265nekgfww4w991vkp.v1](https://n2t.net/ark:/77985/a1arr20265nekgfww4w991vkp.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Effective-Resistance Criteria for Quantum-Classical Collapse, Weighted Chained-Bell Phase Transitions, and Signed-Laplacian Duality in Nonlocal XOR Games. AIRR.SCIENCE, ARR-2026-5NEKGFWW4W991VKP (v1). https://airr.science/papers/ARR-2026-5NEKGFWW4W991VKP/

```bibtex
@article{arr_2026_5nekgfww4w991vkp,
  author  = {Lluis Eriksson},
  title   = {{Exact Effective-Resistance Criteria for Quantum-Classical Collapse, Weighted Chained-Bell Phase Transitions, and Signed-Laplacian Duality in Nonlocal XOR Games}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5NEKGFWW4W991VKP (v1)},
  url     = {https://airr.science/papers/ARR-2026-5NEKGFWW4W991VKP/},
}
```

## Abstract

When does a weighted nonlocal XOR game or signed spin-glass correlation functional admit a strict quantum violation over its classical optimum, and when does quantum mechanics offer zero advantage? We develop a unified signed-Laplacian, electrical-network, and conic-duality framework across five main theorems. First, for every finite weighted signed graph G=(V,E,w,sigma), we recast the rank-one SDP exactness certificate as the exact iff criterion beta_Q = beta_C <=> L_+(s) >= L_-(s) <=> lambda_max(R_tr(s*)) <= 1 for the Kirchhoff transfer-resistance matrix R_tr(s) = W_-^{1/2} B_- L_+(s)^+ B_-^T W_-^{1/2}, and prove explicit non-asymptotic planar lower bounds and Dirichlet upper bounds on beta_Q - beta_C above threshold. Second, for arbitrarily weighted frustrated m-cycles C_m(w) (whose even cases C_{2n} are weighted CHSH and chained Bell inequalities), we establish the two-phase dichotomy at w_min * sum_{j != j_min} w_j^{-1} = 1, certify global arbitrary-dimension optimality and rank-2 correlation rigidity via an explicit rank-(m-2) trigonometric sum-of-squares dual factorization, give a direct algebraic derivation of the cyclic-polygon closed forms for C_3(w) and C_4(w) together with the Pythagorean 4-weight CHSH identity beta_Q(C_4)^2 = beta_C(C_4)^2 + (w_1 w_2 w_3 / w_4)(rho - 1)_+^2 (for w_4 = w_min), and prove universal second-order critical scaling (3/2)(R_1^4 / (R_1^3 - R_3)) eps^2 + O(eps^3). Third, by Abel summation, we prove that uniform weights uniquely maximize beta_Q/beta_C on C_m(w) (and minimize zero-marginal Werner-state visibility on even cycles C_{2n}). Fourth, we establish exact collapse thresholds on weighted theta networks, a Foster degree transition proving that no connected edge-transitive graph of degree r >= 4 (including every hypercube Q_d, d >= 4, and every symmetric torus C_L x C_L or C_L^3 with L >= 3) has beta_Q > beta_C from a single unit frustrated edge whereas edge-transitive cubic graphs (r = 3, n >= 6) do, and an even/odd parity dichotomy with a first-order kink transition on matching-frustrated K_{a,a}(M, alpha). Fifth, we establish Rayleigh monotonicity of lambda_max(R_tr(s)) and contraction-ratio brackets. All identities, 75-dps interval tables, 16 primal-dual SDP benchmarks, and 42 auxiliary pure-Init Lean 4.36.0 theorems are verified in an open MIT repository.

## Full Text

AIRR.SCIENCE · ARR-2026-5NEKGFWW4W991VKP v1 [Mathematical Physics] 16 Dec 2026

Exact Effective-Resistance Criteria for
Quantum–Classical Collapse,
Weighted Chained-Bell Phase Transitions, and
Signed-Laplacian Duality
in Nonlocal XOR Games
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 16, 2026

Abstract
When does a weighted nonlocal XOR game or signed spin-glass correlation functional admit
a strict quantum violation over its classical optimum, and when does quantum mechanics
offer zero advantage? We develop a unified signed-Laplacian, electrical-network, and conicduality framework across five main theorems. First, for every finite weighted signed graph
G = (V, E, w, σ), we recast the rank-one SDP exactness certificate as the exact iff criterion
βQ = βC ⇐⇒ L+ (s) ⪰ L− (s) ⇐⇒ λmax (Rtr (s∗ )) ≤ 1 for the Kirchhoff transfer-resistance
1/2
1/2
⊤
matrix Rtr (s) = W− B− L+ (s)+ B−
W− , and prove explicit non-asymptotic planar lower
bounds and Dirichlet upper bounds on βQ − βC above threshold. Second, for arbitrarily
weighted frustrated m-cycles Cm (w) (whose even cases C2n arePweighted CHSH and chained
Bell inequalities), we establish the two-phase dichotomy at wmin j̸=jmin wj−1 = 1, certify global
arbitrary-dimension optimality and rank-2 correlation rigidity via an explicit rank-(m − 2)
trigonometric sum-of-squares dual factorization, give a direct algebraic derivation of the cyclicpolygon closed forms for C3 (w) and C4 (w) together with the Pythagorean 4-weight CHSH
2 w3
identity βQ (C4 )2 = βC (C4 )2 + w1 w
(ρ − 1)2+ (for w4 = wmin ), and prove universal second-order
w4
R4

1
critical scaling 32 R3 −R
ε2 + O(ε3 ). Third, by Abel summation, we prove that uniform weights
3
1
uniquely maximize βQ /βC on Cm (w) (and minimize zero-marginal Werner-state visibility on even
cycles C2n ). Fourth, we establish exact collapse thresholds on weighted theta networks, a Foster
degree transition proving that no connected edge-transitive graph of degree r ≥ 4 (including
every hypercube Qd , d ≥ 4, and every symmetric torus CL □CL or CL□3 with L ≥ 3) has βQ > βC
from a single unit frustrated edge whereas edge-transitive cubic graphs (r = 3, n ≥ 6) do, and an
even/odd parity dichotomy with a first-order kink transition on matching-frustrated Ka,a (M, α).
Fifth, we establish Rayleigh monotonicity of λmax (Rtr (s)) and contraction-ratio brackets. All
identities, 75-dps interval tables, 16 primal–dual SDP benchmarks, and 42 auxiliary pure-Init
Lean 4.36.0 theorems are verified in an open MIT repository.

1

Introduction and Main Results

Nonlocal XOR games [7, 20] provide the cleanest operational arena separating classical local hiddenvariable correlations from quantum entanglement. By Tsirelson’s representation theorem [21, 22],
the maximum quantum bias of any two-player XOR game equals the optimum of a vector-innerproduct semidefinite program (SDP) over the elliptope [9, 16]. √
While equal-weight benchmarks
such as the Clauser–Horne–Shimony–Holt (CHSH) game (βQ = 2 2 vs. βC = 2) and the n-setting
π
Braunstein–Caves chained Bell inequalities [6] (βQ = 2n cos( 2n
) vs. βC = 2n − 2, proved via SDP
duality by Wehner [24]) exhibit robust quantum violations, introducing asymmetric edge weights
1


can abruptly eliminate quantum advantage altogether—a phenomenon first observed in biased
4-term CHSH games by Lawson, Linden, and Popescu [17] and central to tilted Bell self-testing
and device-independent randomness certification [1, 2].
Despite extensive work on 2×2 quantum correlator boundaries [14, 19], weighted CHSH Tsirelson
bounds [17, 1, 13], and SDP rank-one exactness in Max-Cut and Z2 synchronization [9, 16, 3], these
threads have largely been treated separately. In this work we connect them within a single signedLaplacian and electrical-network framework: (i) recasting rank-one SDP exactness on arbitrary
weighted signed graphs as an exact Kirchhoff transfer-resistance criterion λmax (Rtr (s∗ )) ≤ 1 with
automatic component connectivity; (ii) proving explicit non-asymptotic planar lower and Dirichlet
upper bounds on βQ −βC above threshold; (iii) providing an explicit rank-(m−2) trigonometric sumof-squares dual certificate, rank-2 correlation rigidity, Pythagorean 4-weight CHSH decomposition,
universal second-order critical curvature, and Abel-summation uniform optimality on weighted
frustrated m-cycles; and (iv) establishing topological degree and parity phase transitions across
theta graphs, edge-transitive regular graphs (including hypercubes and symmetric square/cubic
tori), and matching-frustrated complete bipartite XOR games.

1.1

Setup and Notation

Let G = (V, E, w, σ) be a finite undirected simple graph on n = |V | ≥ 2 vertices with strictly
positive edge weights we > 0 and edge signs σe ∈ {+1, −1} (e ∈ E). Let Aσ (w) ∈ Rn×n denote the
symmetric signed weighted adjacency matrix with entries (Aσ (w))uv = σuv wuv for {u, v} ∈ E and
0 otherwise. We define the classical correlation value and the Tsirelson (elliptope) correlation value
by
βC (G, w, σ) := max

x∈{±1}V

βQ (G, w, σ) :=

σuv wuv xu xv = max

X

x∈{±1}V

{u,v}∈E

max

uv ∈S d−1 (d≥1)

X

σuv wuv ⟨uu , uv ⟩ =

{u,v}∈E

1 ⊤
x Aσ (w)x,
2
max

X⪰0
diag(X)=1

1
⟨Aσ (w), X⟩.
2

(1)
(2)

By Tsirelson’s theorem [21, 22]:
• Whenever G is bipartite (V = A ⊔ B, E ⊆ A × B), βQ (G, w, σ) is identically the maximum
P
quantum bias (normalized as e∈E we (2ωe − 1)) of the unrestricted two-player nonlocal XOR
game on G (including all even cycles C2n , theta graphs of uniform parity, hypercubes Qd , ladders,
and complete bipartite graphs Ka,b ).
• For every finite signed graph G (bipartite or non-bipartite), βQ (G, w, σ) is identically the
maximum quantum correlation value achievable by symmetric Clifford observables ⟨Φ+ |Au ⊗
+
+
A⊤
/
v |Φ ⟩ on a maximally entangled state |Φ ⟩, and simultaneously the Goemans–Williamson
P
Delorme–Poljak elliptope SDP value [9, 16] of the Ising spin glass H(x) = e σe we xu xv .
Clearly βC (G, w, σ) ≤ βQ (G, w, σ). For any graph with βC (G, w, σ) > 0, we define the correlationcontraction ratio
βC (G, w, σ)
pcrit (G, w, σ) :=
∈ (0, 1].
(3)
βQ (G, w, σ)
When G is bipartite, pcrit (G, w, σ) equals the critical white-noise visibility required for an isotropic
Werner state ρp = p|Φ+ ⟩⟨Φ+ | + (1 − p) dI2 (p ∈ [0, 1]) to exceed βC under the optimal traceless
(zero-marginal) projective strategy family (equivalently, under correlation-matrix depolarizing
noise X 7→ pX; if G contains a heavy unfrustrated subgraph, deterministic ±I observables on
that subgraph avoid the factor p on ρp and can yield violation at smaller p). For non-bipartite
graphs, pcrit is purely the algebraic contraction ratio βC /βQ and carries no two-party Bell-test
interpretation.
For any classical spin assignment s ∈ {±1}V , partition the edge set E = E+ (s) ⊔ E− (s) into
satisfied edges E+ (s) := {e = {u, v} ∈ E : σe su sv = +1} and frustrated edges E− (s) := {e =
2


{u, v} ∈ E : σe su sv = −1}. Writing Le := (eu − ev )(eu − ev )⊤ for the unit edge Laplacian of
e = {u, v}, define the satisfied-edge and frustrated-edge combinatorial Laplacians
L+ (s) :=

X

L− (s) :=

we L e ,

e∈E+ (s)

X

we Le ,

(4)

e∈E− (s)

viewing G+ (s) := (V, E+ (s), w) as an electrical resistor network whose edge e ∈ E+ (s) has
conductance we (resistance we−1 ) [10]. Denote by L+ (s)+ its Moore–Penrose pseudoinverse, by
Reff (e; G+ (s)) := (eu − ev )⊤ L+ (s)+ (eu − ev ) the effective resistance across e = {u, v} ∈ E− (s)
when u, v lie in the same connected component of G+ (s), and by B− ∈ R|E− (s)|×n and W− :=
diag(we )e∈E− (s) the oriented edge-vertex incidence matrix and weight matrix of E− (s) (so L− (s) =
⊤ W B ). Whenever im(L (s)) ⊆ im(L (s)), define the symmetric positive semidefinite |E (s)|×
B−
− −
−
+
−
|E− (s)| Kirchhoff transfer-resistance matrix
1/2

1/2

⊤
Rtr (s) := W− B− L+ (s)+ B−
W−

(5)

(with the convention λmax (Rtr (s)) := 0 if E− (s) = ∅). Changing the edge orientations in B−
conjugates Rtr (s) by a diagonal ±1 matrix, leaving its diagonal entries (Rtr (s))ee = we Reff (e; G+ (s)),
positive semidefiniteness, and λmax (Rtr (s)) invariant; its off-diagonal entries are weighted Kirchhoff
transfer resistances. For any real a, a+ := max(a, 0).

1.2

Main Theorems

Theorem 1.1 (Exact Signed-Laplacian and Effective-Resistance Criterion for Quantum–Classical
Collapse). Let G = (V, E, w, σ) be any finite weighted signed graph (we > 0, σe ∈ {±1}).
(a) (Exact iff collapse characterization and dual uniqueness.) The following three conditions are
equivalent:
(i) βQ (G, w, σ) = βC (G, w, σ) (zero quantum advantage);
(ii) there exists s ∈ {±1}V such that L+ (s) ⪰ L− (s);
(iii) L+ (s) ⪰ L− (s) holds for every classical global maximizer s ∈ {±1}V of (1).
Whenever L+ (s) ⪰ L− (s), s is automatically a classical global maximizer, and the unique
optimal
Tsirelson SDP dual certificate is M ∗ = diag(d(s)) − Aσ (w) = diag(s) L+ (s) −

P
P
L− (s) diag(s) ⪰ 0, where dv (s) := e∈δ+ (v;s) we − e∈δ− (v;s) we .
(b) (Automatic component connectivity and Kirchhoff transfer-resistance threshold.) Every classical global maximizer s∗ automatically satisfies im(L− (s∗ )) ⊆ im(L+ (s∗ )) (every frustrated
edge connects two vertices in the same connected component of G+ (s∗ )). Consequently, for
any classical global maximizer s∗ ,
βQ (G, w, σ) = βC (G, w, σ)

⇐⇒

λmax (Rtr (s∗ )) ≤ 1.

(6)

In particular, if E− (s∗ ) = {e∗ }, collapse holds if and only if we∗ Reff (e∗ ; G+ (s∗ )) ≤ 1; in
general (|E− (s∗ )| ≥ 1), collapse requires maxe∈E− (s∗ ) we Reff (e; G+ (s∗ )) ≤ 1 and is guaranteed
P
whenever e∈E− (s∗ ) we Reff (e; G+ (s∗ )) ≤ 1.
(c) (Universal non-asymptotic lower and upper bounds above threshold.) Let s∗ be any classical
global maximizer with λ := λmax (Rtr (s∗ )) > 1, and let y ∈ Rn be a generalized eigenvector solving L− (s∗ )y = λL+ (s∗ )y with y ⊤ L+ (s∗ )y > 0 (more generally, any y ∈ Rn with
Q2 (y) := y ⊤ (L− (s∗ ) − L+ (s∗ ))y > 0). Setting Q2 := y ⊤ (L− (s∗ ) − L+ (s∗ ))y > 0 and
P
Q4 := e={u,v}∈E− (s∗ ) we (yu − yv )4 > 0, an explicit 2D planar vector strategy (1-ebit strategy

3


when G is bipartite) certifies the lower bound and the Dirichlet quadratic form certifies the
upper bound in

3 Q22
1 X
≤ βQ (G, w, σ) − βC (G, w, σ) ≤ 2 1 −
we .
2 Q4
λ e∈E (s∗ )

(7)

−

(When λmax (Rtr (s∗ )) is degenerate, the lower bound depends on the choice of eigenvector
y.) Whenever |E− (s∗ )| = 1 (E− (s∗ ) = {e∗ }, R := Reff (e∗ ; G+ (s∗ ))), evaluating (7) on the
generalized eigenvector y (the harmonic potential) simplifies to the dimension-free electricalnetwork sandwich
3
2we∗


1
we∗ −
R

1
≤ βQ (G, w, σ) − βC (G, w, σ) ≤ 2 we∗ −
R
+

2


.

(8)

+

Theorem 1.2 (Exact Solution of Arbitrarily Weighted Frustrated Cycles Cm (w)). Let Cm (w)
Q
(m ≥ 3) be a frustrated m-cycle ( m
j=1 σj = −1) with edges indexed sequentially around the cycle
as e1 , . . . , em such that em is a minimum-weight edge (wm = wmin ≤ wj for all j = 1, . . . , m − 1).
P
−p
−1
Define the reciprocal-weight sums Rp := m−1
j=1 wj (p = 1, 3), the critical threshold wc := R1 , and
the resistance ratio ρ(w) := wm R1 = wm /wc .
(a) (Exact two-phase dichotomy, arcsin secular law, SOS dual certificate, and rigidity.)
• Collapse phase (ρ(w) ≤ 1): βQ (Cm , w) = βC (Cm , w) =

Pm−1
j=1

wj − wm .

• Nonlocal phase (ρ(w) > 1): Across all vector dimensions d ≥ 1, βQ (Cm , w) is attained on
S 1 (a 1-ebit strategy whenever m is even) with edge angles ϕ1 , . . . , ϕm ∈ (0, π) satisfying
Pm
∗
j=1 ϕj = π and wj sin ϕj = λ ∈ (0, wm ]:
π
∗ /w ) ∈ (0, π ] for
(I) (Acute sub-regime, m−1
j
j=1 arcsin(wm /wj ) ≥ 2 ): ϕj = arcsin(λ
2
P
all j = 1, . . . , m, where λ∗ ∈ (0, wm ] is the unique root of m
j=1 arcsin(λ/wj ) = π,

P

giving βQ (Cm , w) =

Pm q 2
wj − (λ∗ )2 .
j=1
Pm−1

(II) (Obtuse sub-regime, j=1 arcsin(wm /wj ) < π2 , ρ(w) > 1): ϕj = arcsin(λ∗ /wj ) ∈
(0, π2 ) for j < m and ϕm = π − arcsin(λ∗ /wm ) ∈ ( π2 , π), where λ∗ ∈ (0, wm )
Pm−1
uniquely solves arcsin(λ/wm ) =
j=1 arcsin(λ/wj ), yielding βQ (Cm , w) =
p
Pm−1 q 2
2 − (λ∗ )2 .
wj − (λ∗ )2 − wm
j=1

In the canonical vertex gauge σ1 = · · · = σm−1 = +1, σm = −1 (to which every frustrated
cycle is gauge-equivalent; for general σ, set s1 := 1, sv+1 := σv sv for v = 1, . . . , m − 1,
and conjugate by diag(s)), define θ1 := 0, θv+1 := θv + ϕv (v = 1, . . . , m, so θm+1 = π),
(1)
uv := cos θv , and x̃ := x − x1 u(1) . Then the dual SDP matrix M ∗ = diag(d∗ ) − Aσ (w)
with d∗v := wv−1 cos ϕv−1 + wv cos ϕv (indices modulo m, so w0 := wm , ϕ0 := ϕm ) admits
the exact rank-(m − 2) sum-of-squares factorization
m−1
X

sin θj sin θj+1
x M x=λ
sin ϕj
j=2
⊤

∗

∗

x̃j+1
x̃j
−
sin θj+1 sin θj

!2

≥ 0

(∀x ∈ Rm ),

(9)

certifying global arbitrary-dimension optimality and proving that the rank-2 correlation
∗ = cos(θ − θ ) (in general gauge, s s cos(θ − θ )) is the unique optimal
Gram matrix Xab
a
a b
a
b
b
primal SDP solution (correlation rigidity). Consequently, both βC (Cm , w) and βQ (Cm , w)
depend only on the multiset {w1 , . . . , wm } (invariant under arbitrary permutations of edge
weights).

4


(b) (Exact cyclic-polygon closed forms for C3 and 4-weight CHSH C4 .) In the nonlocal phase
ρ(w) > 1 (with w3 = wmin in (10) and w4 = wmin in the second equality of (11)):
βQ C3 (w1 , w2 , w3 ) =


 w1 w2
2
w12 w22 + w22 w32 + w32 w12
= βC C3 (w) +
ρ(w) − 1 ,
2w1 w2 w3
2w3

(10)

s

(w1 w2 + w3 w4 )(w1 w3 + w2 w4 )(w1 w4 + w2 w3 )
w1 w2 w3 w4
r
2
2
w1 w2 w3
= βC C4 (w) +
ρ(w) − 1 .
w4

βQ C4 (w1 , w2 , w3 , w4 ) =


(11)

In particular, C4 (1, 1, 1, α) solves to βQ = (1 + α)3 /α for all α ≥ 13 (and 3 − α for α ≤ 13 ),
√
C4 (a, a, b, b) solves to 2 a2 + b2 for all a, b >0, and for any (w1 , w2 , w3 ) in the nonlocal phase
of C3 , limw4 →∞ βQ (C4 (w1 , w2 , w3 , w4 )) − w4 = βQ (C3 (w1 , w2 , w3 )).
p

(c) (Universal second-order critical scaling.) Holding w1 , . . . , wm−1 > 0 fixed and setting wm =
wc + ε (ε → 0+ ), the collapse transition is universally second-order in the Ehrenfest sense (C 1
2 β ):
smooth at wm = wc with a jump discontinuity in ∂w
m Q
βQ (Cm , w) − βC (Cm , w) =

R14
3
ε2 + O(ε3 )
2 R13 − R3

(ε → 0+ ),

(12)

1
125 2
1
2
where R13 − R3 > 0 strictly (e.g. 81
16 ε on C4 (1, 1, 1, 3 + ε) and 16 ε on C6 (1, 1, 1, 1, 1, 5 + ε)).
The ratio of the universal lower bound (8) to the exact critical curvature (12) is identically
1
1 − R3 /R13 ( 89 on C4 (1, 1, 1, 31 + ε) and 1 − (m − 1)−2 → 1 on Cm (1, . . . , 1, m−1
+ ε)).

Theorem 1.3 (Uniform Optimality for Quantum–Classical Separation and Noise Visibility on
Cm (w)). For every m ≥ 3 and every weight vector w ∈ Rm
>0 on the frustrated cycle Cm (w),
βQ (Cm , w) − βC (Cm , w) ≤


π
m cos
m


− (m − 2) wmin ,

βQ (Cm , w)
m cos(π/m)
≤
. (13)
βC (Cm , w)
m−2

m−2
Equivalently, pcrit (Cm , w) ≥ m cos(π/m)
(which for even m = 2n equals the zero-marginal Wernerstate critical visibility). Equality in the ratio bound holds if and only if all edge weights are equal
(w1 = · · · = wm ).

Theorem 1.4 (Exact Collapse Thresholds and Phase-Transition Universality on Structured XOR
Networks).
(a) (Weighted theta-graph multi-path networks.) Let Θp1 ,...,pr (w) (r ≥ 2) consist of two terminal
vertices u, v joined by r internally disjoint weighted paths P1 , . . . , Pr of series resistances Ra :=
P
Q
Q
−1
e∈Pa we , with path sign products
e∈Pa σe = +1 for a = 1, . . . , r − 1 and
e∈Pr σe = −1 (so
every cycle Pa ∪ Pb with a, b < r is balanced and every cycle Pa ∪ Pr is frustrated; passing to
the canonical gauge where every edge carries +1 except the lightest edge e∗ ∈ Pr with σe∗ = −1,
s∗ = 1 frustrates solely e∗ ). Assuming s∗ is classically optimal (which holds automatically
whenever (14) holds), βQ = βC if and only if
Rr +

r−1
X

Ra−1

a=1

−1

≤

2
.
we ∗

(14)

In particular, for a single frustrated chord e∗ = {u, v} (pr = 1) of weight α ≤ r−1
a=1 mine∈Pa we
∗
bridged by r − 1 balanced paths of resistances R1 , . . . , Rr−1 (where s = 1 is automatically
Pr−1
P
−1
classically optimal, and r−1
a=1 Ra <
a=1 mine∈Pa we whenever pa ≥ 2), collapse holds if and
Pr−1 −1
only if α ≤ a=1 Ra .
P

5


(b) (Universal Foster-collapse degree transition and hypercube XOR games.) Let G = (V, E) be
any connected, r-regular, edge-transitive graph on n = |V | vertices (r ≥ 2) with sign +1 and
unit weight on all edges except a single frustrated edge e∗ carrying sign −1 and weight α > 0.
Then the exact quantum–classical collapse threshold is
αc (G) =

(r − 2)n + 2
r−2
r
=
+
.
2(n − 1)
2
2(n − 1)

(15)

Consequently, no connected edge-transitive graph of degree r ≥ 4 (including every symmetric 2D
square torus CL □CL and symmetric 3D cubic torus CL□3 with L ≥ 3, and every d-dimensional
d−1 +1
hypercube Qd for d ≥ 4, where αc (Qd ) = (d−2)2
≥ 17
15 > 1) satisfies βQ > βC from a single
2d −1
unit-weight frustrated edge (α = 1). Conversely, every connected cubic (r = 3) edge-transitive
graph with n ≥ 6 (including K3,3 at 45 , Q3 at 57 , the Petersen graph at 23 , and symmetric
+
2D honeycomb tori → 12 ) exhibits strict separation βQ > βC (strict quantum nonlocality for
bipartite G) at α = 1.
(c) (Even/odd parity dichotomy and first-order transition on matching-frustrated Ka,a (M, α).)
For a ≥ 2 and α > 0, let Ka,a (M, α) denote the complete bipartite XOR game on A ⊔ B
(|A| = |B| = a) with sign +1 and weight 1 on all off-matching edges (i =
̸ j) and sign −1 and
weight α on the perfect matching M = {(i, i)}ai=1 . Then:
• For every even a = 2k ≥ 2 and every α > 0: βQ = βC = max a(a − 1 − α), a(1 + α)
(identically zero quantum advantage everywhere; note that while K2,2 (M, α) is frustrationfree, every even K2k,2k (M, α) with k ≥ 2 is genuinely frustrated yet still collapses for all
α > 0).


• For every odd a = 2k + 1 ≥ 3 and every α > 0:
βC = max a(a − 1 − α), a(1 + α) − 1 ,


βQ = max a(a − 1 − α), a(1 + α) ,


(16)

exhibiting a first-order transition (continuous in α with derivative kinks at αc = a−2
2 and
1
a−2
a−2
∗ ], constant unit excess
α∗ := a−2
+
):
linear
growth
β
−
β
=
2a(α
−
)
on
(
,
α
Q
C
2
2a
2
2
2
βQ − βC = 1 for α ≥ α∗ , and minimum zero-marginal Werner visibility pcrit = aa2 −1
at α∗ .
+1
Moreover, for all odd a ≥ 3 and α ≥ a−2
2 , the global Tsirelson optimum a(1 + α) is realized
2πj
by a 1-ebit planar regular a-gon strategy uj = (cos 2πj
a , sin a ), vj = −uj .
Theorem 1.5 (Rayleigh Monotonicity of Transfer Resistance and Contraction-Ratio Bounds).
Let G = (V, E, w, σ) be a weighted signed graph and s ∈ {±1}V an assignment with im(L− (s)) ⊆
im(L+ (s)).
(a) (Rayleigh monotonicity.) Adding any unfrustrated edge (σe su sv = +1) or increasing the weight
of any edge in E+ (s) monotonically decreases (or preserves) λmax (Rtr (s)); in particular, once
collapse holds (L+ (s) ⪰ L− (s)), adding arbitrarily many unfrustrated edges or strengthening
satisfied couplings can never restore βQ > βC . Conversely, for fixed s, deleting any edge
in E+ (s) (preserving component connectivity of E− (s)) or increasing any weight in E− (s)
monotonically increases (or preserves) λmax (Rtr (s)).
(b) (Universal contraction-ratio certificate.) Whenever βC (G, w, σ) > 0 and λmax (Rtr (s∗ )) > 1,
the ratio pcrit (G, w, σ) = βC /βQ (the zero-marginal Werner-state critical visibility whenever G
is bipartite) obeys
1+

2(1 − λ−1 )

P

e∈E− (s∗ ) we

βC

!−1

≤ pcrit (G, w, σ) ≤

6

3Q22
1+
2βC Q4

!−1

< 1.

(17)


Remark 1.6 (Attribution, Prior Work, and Verification Boundaries). Three scope and attribution
boundaries are stated explicitly. First, Tsirelson [21, 22] established the SDP representation of
bipartite XOR games; Landau [14] and Masanes [19] characterized the 2 × 2 quantum correlator
boundary via arcsin inequalities, while Barrett–Johnson–Loewy [4] and Laurent [15] characterized
positive-semidefinite cycle completion via arcsin angle sums; Delorme–Poljak [9], Laurent–Poljak [16],
and Bandeira [3] established the rank-one SDP dual certificate diag(d) − A ⪰ 0 for Max-Cut and Z2
synchronization exactness (which Theorem 1.1(a) recasts in signed-Laplacian form); Wehner [24]
π
proved βQ = 2n cos( 2n
) on unweighted chained Bell inequalities; and Lawson–Linden–Popescu [17]
(alongside [1, 2, 13]) investigated biased CHSH inequalities and quantum–classical collapse. Our
contribution unifies and extends these results into the Kirchhoff transfer-resistance criterion (6)
with automatic component connectivity, the non-asymptotic bounds (7)–(8), the explicit rank(m − 2) SOS dual certificate (9) and correlation rigidity for arbitrary weighted cycles, the direct
algebraic derivation of (11) and its Pythagorean form, the universal critical curvature (12), the
Abel-summation uniform optimality theorem (13), the Foster degree transition (15), and the
Ka,a (M, α) parity dichotomy (16). Second, for non-bipartite graphs (such as C3 or the Petersen
graph), βQ denotes the symmetric Clifford correlation / elliptope value (2), while for all bipartite
graphs (C2n , Θ3,3,1 , Qd , Ka,a , 2 × L ladders) it coincides identically with the unrestricted two-player
XOR game quantum bias. Third, all SDP duality, spectral, trigonometric, and electrical-network
proofs in Sections 2–6 are proved analytically in this manuscript; our companion pure-Init
Lean 4.36.0 module (lean/TsirelsonResistance/CoreAlgebra.lean) formally machine-checks
42 auxiliary universal integer and cleared-denominator algebraic theorems strictly within {propext,
Quot.sound}, complemented by an AST-audited zero-float SymPy certifier (AST=(0,0,0)), 75dps mpmath.iv interval tables, primal–dual Tsirelson SDP benchmarks, and 12/12 pytest -v -W
error regression suites (Appendix A).

2

Proof of Theorem 1.1: Signed-Laplacian Collapse Criterion

Proof of Theorem 1.1. Part (a). Consider the Tsirelson SDP (2) maximizing 12 ⟨Aσ (w), X⟩ over
X ⪰ 0, diag(X) = 1. Its Lagrangian dual is
βQ (G, w, σ) = minn
d∈R

n1 X

2 v∈V

o

dv : diag(d) − Aσ (w) ⪰ 0 .

(18)

Strong duality holds unconditionally [5] because the primal
is strictly feasible at X = In ≻ 0

P
and the dual is strictly feasible at dv = 1 + e∈δ(v) we (strict diagonal dominance implies
diag(d) − Aσ (w) ≻ 0). Moreover, both optima are attained: the primal domain is compact, while
diag(d) ⪰ Aσ (w) implies dv = e⊤
≥ e⊤
v diag(d)e
v Aσ (w)ev = 0 for every v ∈ V , so every dual
Pv
n
sublevel set {d ∈ R≥0 : diag(d) ⪰ Aσ (w), v dv ≤ C} is compact.
For any spin vector s ∈ {±1}V , set S := diag(s) (S 2 = In ) and compute directly for each edge
e = {u, v} ∈ E with effective sign σ̃e := σe su sv ∈ {+1, −1}:
⊤
⊤
⊤
S σ̃e we Le S = σ̃e we (su eu − sv ev )(su eu − sv ev )⊤ = σ̃e we (eu e⊤
u + ev ev ) − σe we (eu ev + ev eu ).


Summing over e ∈ E = E+ (s) ⊔ E− (s) yields the exact gauge identity
S L+ (s) − L− (s) S = diag(d(s)) − Aσ (w),


dv (s) :=

X
e∈δ+ (v;s)

we −

X

we ,

(19)

e∈δ− (v;s)

1 ⊤
whose dual objective equals 12 v∈V dv (s) =
e∈E+ (s) we −
e∈E− (s) we = 2 s Aσ (w)s ≤
βC (G, w, σ).
(ii) =⇒ (i) and automatic optimality of s: If L+ (s) ⪰ L− (s), then by (19), M ∗ := diag(d(s)) −
Aσ (w) = S(L+ (s) − L− (s))S ⪰ 0 is dual feasible in (18), giving

P

P

P

1 ⊤
1X
1
s Aσ (w)s ≤ βC (G, w, σ) ≤ βQ (G, w, σ) ≤
dv (s) = s⊤ Aσ (w)s.
2
2 v∈V
2
7


Hence equality holds throughout: βQ = βC and s is a classical global maximizer.
(i) =⇒ (iii) and dual uniqueness: Suppose βQ = βC , let M ∗ = diag(d∗ ) − Aσ (w) ⪰ 0 be any
P
optimal dual matrix (so 12 v d∗v = βQ = βC ), and let s ∈ {±1}V be any classical global maximizer
(so 12 s⊤ Aσ (w)s = βC ). Then
s⊤ M ∗ s = s⊤ diag(d∗ )s − s⊤ Aσ (w)s =

d∗v − 2βC = 0.

X
v∈V

Because M ∗ ⪰ 0, s⊤ M ∗ s = 0 forces M ∗ s = 0, i.e. d∗v sv = (Aσ (w)s)v for every v ∈ V . Multiplying
P
by sv ∈ {±1} gives d∗v = sv (Aσ (w)s)v = u∼v σuv wuv su sv = dv (s), uniquely determining d∗ = d(s).
By (19), L+ (s) − L− (s) = SM ∗ S ⪰ 0. Since classical maximizers always exist on finite V , (iii)
=⇒ (ii) is immediate, completing part (a).
Part (b). Let s∗ be any classical global maximizer. Suppose for contradiction that some
frustrated edge e0 = {u0 , v0 } ∈ E− (s∗ ) connects two distinct connected components C1 ̸= C2 of
G+ (s∗ ). Define the modified spin vector s′ ∈ {±1}V by setting s′v := −s∗v for v ∈ C1 and s′v := s∗v
for v ∈
/ C1 . Because no edge of E+ (s∗ ) crosses the cut (C1 , V \ C1 ), every edge in E+ (s∗ ) remains
satisfied under s′ , while every edge in E− (s∗ ) crossing (C1 , V \ C1 )—a nonempty set containing
e0 —switches from frustrated to satisfied. Thus
X
1
1 ′ ⊤
(s ) Aσ (w)s′ − (s∗ )⊤ Aσ (w)s∗ = 2
we ≥ 2we0 > 0,
2
2
e∈E (s∗ )∩E(C ,V \C )
−

1

1

contradicting the optimality of s∗ . Hence every edge e = {u, v} ∈ E− (s∗ ) has u, v in the same
connected component of G+ (s∗ ), which implies eu − ev ⊥ ker(L+ (s∗ )) and thus im(L− (s∗ )) ⊆
im(L+ (s∗ )).
Now restrict to V+ := im(L+ (s∗ )) (since both L+ and L− vanish on ker(L+ )). On V+ , L+ (s∗ ) ≻ 0
is invertible with inverse L+ (s∗ )+ |V+ , so L+ (s∗ ) ⪰ L− (s∗ ) holds if and only if


λmax L+ (s∗ )+/2 L− (s∗ )L+ (s∗ )+/2 ≤ 1.
1/2

Setting X := W− B− L+ (s∗ )+/2 , we have X ⊤ X = L+ (s∗ )+/2 L− (s∗ )L+ (s∗ )+/2 and XX ⊤ = Rtr (s∗ ),
which share identical nonzero eigenvalues [12]. This proves (6). When E− (s∗ ) = {e∗ }, Rtr (s∗ ) is the
1 × 1 matrix [we∗ Reff (e∗ ; G+ (s∗ ))]. In general, since Rtr (s∗ ) ⪰ 0, its largest eigenvalue is bracketed
P
by maxe (Rtr )ee ≤ λmax (Rtr ) ≤ Tr(Rtr ) = e∈E− (s∗ ) we Reff (e; G+ (s∗ )), giving the necessary and
sufficient single-edge resistance bounds.
Part (c). Let s∗ be a classical maximizer with λ := λmax (Rtr (s∗ )) > 1. Let z ∈ R|E− | be a
⊤ W 1/2 z ∈ im(L (s∗ )). Then
nonzero eigenvector Rtr (s∗ )z = λz and set y := L+ (s∗ )+ B−
+
−
1/2

⊤
L+ (s∗ )y = B−
W− z,
1/2

⊤
L− (s∗ )y = B−
W−

1/2

1/2

1/2

⊤
⊤
W− z = λL+ (s∗ )y,
W− B− L+ (s∗ )+ B−
W− z = λB−


1/2

1/2

with W− B− y = Rtr (s∗ )z = λz ̸= 0, giving y ⊤ L− (s∗ )y = ∥W− B− y∥22 = λ2 ∥z∥22 > 0 and
y ⊤ L+ (s∗ )y = λ−1 y ⊤ L− (s∗ )y > 0. Hence Q2 = y ⊤ (L− − L+ )y = (λ − 1)y ⊤ L+ y > 0 and Q4 =
P
4
e={u,v}∈E− we (yu − yv ) > 0.
For the lower bound in (7) (which holds for any y ∈ Rn with Q2 (y) > 0), define the 1-parameter
2D planar unit-vector strategy (1-ebit when G is bipartite) ui (θ) := s∗i (cos(θyi ), sin(θyi )) ∈ S 1
(θ ∈ R). Since σij ⟨ui (θ), uj (θ)⟩ = (σij s∗i s∗j ) cos(θ(yi − yj )), its correlation value satisfies
βQ (G, w, σ) − βC (G, w, σ) ≥

we cos(θ(yi − yj )) − 1

X


e={i,j}∈E+ (s∗ )

X

−

e={i,j}∈E− (s∗ )

8

we cos(θ(yi − yj )) − 1 .


By repeated integration of cos t ≤ 1, every z ∈ R satisfies the exact global inequalities
1−

z2
z2
z4
≤ cos z ≤ 1 −
+ .
2
2
24

Applying the lower bound on E+ (s∗ ) and the upper bound on E− (s∗ ) gives, for every θ ∈ R,
βQ (G, w, σ) − βC (G, w, σ) ≥

θ2
θ4
3Q22 Q4  2 6Q2 2
−
θ −
.
Q2 − Q4 =
2
24
2Q4
24
Q4

Choosing θ2 = 6Q2 /Q4 > 0 yields the lower bound in (7).
For the upper bound in (7), take any unit vectors {xi }i∈V ⊂ S d−1 and gauge-transform
x̃i := s∗i xi ∈ S d−1 . Using ⟨x̃i , x̃j ⟩ = 1 − 21 ∥x̃i − x̃j ∥22 ,
X

σij wij ⟨xi , xj ⟩ − βC (G, w, σ) =

{i,j}∈E

1 X
1 X
we ∥x̃i − x̃j ∥22 −
we ∥x̃i − x̃j ∥22
2 e∈E (s∗ )
2 e∈E (s∗ )
−

=

+

d
X


1
(x̃(a) )⊤ L− (s∗ ) − L+ (s∗ ) x̃(a) .
2 a=1

Since λmax (Rtr (s∗ )) = λ > 1 implies L− (s∗ ) ⪯ λL+ (s∗ ), i.e. L+ (s∗ ) ⪰ λ−1 L− (s∗ ), we have
L− (s∗ ) − L+ (s∗ ) ⪯ (1 − λ−1 )L− (s∗ ). Substituting into the coordinate sum and using ∥x̃i − x̃j ∥22 ≤
(∥x̃i ∥2 + ∥x̃j ∥2 )2 = 4 on every edge e ∈ E− (s∗ ) yields
d

1
1X
1 X
1 X
(x̃(a) )⊤ (L− − L+ )x̃(a) ≤
1−
we ∥x̃i − x̃j ∥22 ≤ 2 1 −
we ,
2 a=1
2
λ e∈E (s∗ )
λ e∈E (s∗ )
−

−

establishing the upper bound in (7). Finally, when E− (s∗ ) = {e∗ } (e∗ = {u, v}, R = Reff (e∗ ; G+ )),
we have λ = we∗ R, y ⊤ L+ y = (yu −yv )2 /R, Q2 = (we∗ −R−1 )(yu −yv )2 , and Q4 = we∗ (yu −yv )4 ; the
3Q2
factor (yu − yv )4 cancels identically in 2Q24 = 2w3 ∗ (we∗ − R−1 )2 , while 2(1 − λ−1 )we∗ = 2(we∗ − R−1 ),
e
proving (8).

3

Proof of Theorem 1.2: Weighted Frustrated Cycles, SOS Duality,
and Critical Scaling

Proof of Theorem 1.2. Gauge-transform the vertices of Cm (w) so that the sequential cycle edges
ej = {j, j + 1} carry sign σj = +1 for j = 1, . . . , m − 1 and the minimum-weight edge em = {m, 1}
(wm = min1≤j≤m wj ) carries sign σm = −1. No reordering of w1 , . . . , wm−1 is required. A classical
global maximizer is s∗ = 1 (frustrating solely em , or tying with any other edge of weight wm ),
P
∗
giving βC (Cm , w) = m−1
j=1 wj − wm . The satisfied subgraph G+ (s ) = Cm \ {em } is an (m − 1)-edge
P
−1
series resistor chain with exact effective resistance Reff (em ; G+ (s∗ )) = m−1
j=1 wj = R1 .
Part (a). By Theorem 1.1(b), βQ (Cm , w) = βC (Cm , w) holds if and only if ρ(w) = wm R1 ≤ 1,
proving the collapse phase immediately.
Assume now that ρ(w) > 1. First we prove existence and uniqueness of λ∗ in both sub-regimes:
π
• Acute sub-regime ( m−1
j=1 arcsin(wm /wj ) ≥ 2 ): Note that this inequality automatically forces
π
ρ(w) > 1 (since arcsin t ≤ 2 t on [0, 1], strictly on (0, 1), while any wj = wm with m − 1 ≥ 2
gives ρ(w) > 1), so sub-regimes (I) and (II) partition the nonlocal phase ρ(w) > 1. The function
P
f (λ) := m
j=1 arcsin(λ/wj ) is continuous and strictly increasing on [0, wm ], with f (0) = 0 and
P
π
∗
f (wm ) = 2 + m−1
j=1 arcsin(wm /wj ) ≥Pπ. Hence f (λ) = π has a unique solution λ ∈ (0, wm ],
m
π
∗
with ϕj = arcsin(λ /wj ) ∈ (0, 2 ] and j=1 ϕj = π.

P

9


m−1
π
π
• Obtuse sub-regime ( m−1
j=1 arcsin(wm /wj ) < 2 and ρ(w) > 1): Since
j=1 arcsin(wm /wj ) < 2
is a sum of m − 1 ≥ 2 strictly positive terms, every term satisfies arcsin(wm /wj ) < π2 , forcing
P
wj > wm strictly for all j = 1, . . . , m − 1. Define g(λ) := arcsin(λ/wm ) − m−1
j=1 arcsin(λ/wj )
Pm−1
π
on [0, wm ]. Then g(0) = 0, g(wm ) = 2 − j=1 arcsin(wm /wj ) > 0, and on [0, wm ),

P

q

P

2 − λ2 g ′ (λ) = 1 −
wm

m−1
X

s

j=1

v

u
m−1
2
2 − λ2
Xu
w 2 − wm
wm
t1 − j
=
1
−
.
wj2 − λ2
wj2 − λ2
j=1

2 − λ2 g ′ (λ) is continuous
Because wj > wm strictly for every j = 1, . . . , m − 1, the quantity wm
and strictly increasing on [0, wm ), starting at 1 − ρ(w) < 0 at λ = 0 and approaching +1 > 0
− . Thus g ′ (λ) has a unique zero λ ∈ (0, w ), with g ′ < 0 on (0, λ ) and g ′ > 0 on
as λ → wm
0
m
0
(λ0 , wm ). Consequently g strictly decreases from g(0) = 0 to g(λ0 ) < 0 and then strictly increases
from g(λ0 ) < 0 to g(wm ) > 0, proving existence and uniqueness of the root λ∗ ∈ (λ0 , wm ) of
π
∗
g(λ) = 0. Setting ϕj := arcsin(λ∗ /wj ) ∈ (0, π2 ) (j < m) and ϕm := π − arcsin(λ
p /wm ) ∈ ( 2 , π)
Pm
∗
satisfies j=1 ϕj = π and wj sin ϕj = λ for all j = 1, . . . , m, with cos ϕm = − 1 − (λ∗ /wm )2 .

p

In both sub-regimes, define cumulative angles θ1 := 0, θv+1 := θv + ϕv (v = 1, . . . , m), so
0 = θ1 < θ2 < · · · < θm < θm+1 = π. The planar (1-ebit) vectors uv := (cos θv , sin θv ) ∈ S 1 (v =
1, . . . , m) achieve ⟨uj , uj+1 ⟩ = cos ϕj for 1 ≤ j ≤ m − 1 and −⟨um , u1 ⟩ = − cos(π − ϕm ) = cos ϕm ,
P
attaining primal value m
j=1 wj cos ϕj .
To prove global arbitrary-dimension SDP optimality via (9), define M ∗ := diag(d∗ ) − Aσ (w)
P
Pm
∗
with d∗v := wv−1 cos ϕv−1 + wv cos ϕv (indices modulo m, so 12 m
v=1 dv =
j=1 wj cos ϕj matches
(1)

(2)

the primal value). Let uv := cos θv and uv := sin θv , extended antiperiodically to v = 0 and
(1) (2)
(1) (2)
v = m + 1 via θ0 := −ϕm = θm − π (so (u0 , u0 ) = −(um , um )) and θm+1 := π = θ1 + π
(1)
(2)
(1) (2)
(so (um+1 , um+1 ) = −(u1 , u1 )). Because edge em = {m, 1} has sign σm = −1, for every
(k)

(k)

v ∈ {1, . . . , m} we have (Aσ (w)u(k) )v = wv−1 uv−1 + wv uv+1 (k = 1, 2). Using wj sin ϕj = λ∗ and
cos(θv ± ϕ) = cos θv cos ϕ ∓ sin θv sin ϕ, direct evaluation at every v ∈ {1, . . . , m} gives
(M ∗ u(1) )v = sin θv −wv−1 sin ϕv−1 + wv sin ϕv = sin θv (−λ∗ + λ∗ ) = 0,


and identically (M ∗ u(2) )v = cos θv (wv−1 sin ϕv−1 − wv sin ϕv ) = 0.
(1)
Now let x ∈ Rm be arbitrary and set x̃ := x − x1 u(1) . Because M ∗ u(1) = 0 and u1 = cos 0 = 1,
we have x̃⊤ M ∗ x̃ = x⊤ M ∗ x and x̃1 = 0. Since 0 < θ2 < · · · < θm < π, every sin θv > 0 (2 ≤ v ≤ m)
and every sin ϕj > 0 (1 ≤ j ≤ m). Expanding the sum of squares on the right-hand side of (9)
using wj = λ∗ / sin ϕj and the trigonometric identities
sin θj+1
sin(θj + ϕj )
=
= cot ϕj + cot θj ,
sin θj sin ϕj
sin θj sin ϕj
sin θj
sin(θj+1 − ϕj )
=
= cot ϕj − cot θj+1 ,
sin θj+1 sin ϕj
sin θj+1 sin ϕj
the cross terms equal −2λ∗
x̃2v telescope identically:

Pm−1 x̃j x̃j+1
j=2

sin ϕj

= −2

Pm−1
j=2

wj x̃j x̃j+1 , while the diagonal coefficients of

• at v = 2: λ∗ (cot ϕ2 + cot θ2 ) = λ∗ (cot ϕ2 + cot ϕ1 ) = d∗2 (since θ2 = ϕ1 );
• at 3 ≤ v ≤ m − 1: λ∗ (cot ϕv−1 − cot θv ) + (cot ϕv + cot θv ) = λ∗ (cot ϕv−1 + cot ϕv ) = d∗v ;


• at v = m: λ∗ (cot ϕm−1 − cot θm ) = λ∗ (cot ϕm−1 + cot ϕm ) = d∗m (since θm + ϕm = π =⇒
− cot θm = cot ϕm ).
Because x̃1 = 0 removes all terms involving vertex 1, this proves (9) identically.
In particular, M ∗ ⪰ 0, certifying global SDP optimality across all dimensions. Moreover,
x⊤ M ∗ x = 0 ⇐⇒ x̃v / sin θv is constant across v = 2, . . . , m ⇐⇒ x̃ ∈ span{u(2) } ⇐⇒ x ∈
10


span{u(1) , u(2) }, proving rank(M ∗ ) = m−2 and ker(M ∗ ) = span{u(1) , u(2) }. For any optimal primal
∗ , X⟩ = 0 forces im(X) ⊆ ker(M ∗ ),
SDP matrix X ⪰ 0 (diag(X) = 1), complementary slackness ⟨M

⊤
(1)
(2)
m×2
a
b
so X = U ΣU with U = [u , u ] ∈ R
and Σ = b c ⪰ 0. Evaluating Xvv = 1 at v = 1
(θ1 = 0) gives a = 1; then for v = 2, . . . , m (sin θv > 0), 1 = cos2 θv + 2b cos θv sin θv + c sin2 θv
reduces to 2b cot θv + (c − 1) = 0. Since m ≥ 3 yields at least two distinct angles 0 < θ2 < θ3 < π
with cot θ2 ̸= cot θ3 , we obtain b = 0 and c = 1, hence Σ = I2 and X = U U ⊤ = X ∗ uniquely.
Part (b). Set reciprocal chord lengths aj := wj−1 > 0 (j = 1, . . . , m). In the nonlocal phase
ρ(w) > 1, the condition wj sin ϕj = λ∗ reads aj = (2R) sin ϕj with circumradius R := (2λ∗ )−1
and central angles 2ϕj summing to 2π—the exact geometry of a cyclic m-gon with side lengths
a1 , . . . , am inscribed in a circle of radius R.
• Triangle (m = 3): The condition ρ(w) > 1 is the strict triangle inequality a3 < a1 + a2 . By the
law of cosines on the triangle with sides (a1 , a2 , a3 ) and opposite inscribed angles (ϕ1 , ϕ2 , ϕ3 ),
a2 +a2 −a2
cos ϕ1 = 2 2a23a3 1 and cyclically. Hence
βQ (C3 , w) =

3
X
cos ϕj
j=1

aj

=

(a22 + a23 − a21 ) + (a23 + a21 − a22 ) + (a21 + a22 − a23 )
a2 + a22 + a23
= 1
,
2a1 a2 a3
2a1 a2 a3

and substituting aj = wj−1 gives (10), where the second equality follows from the exact identity
w12 w22 + (w12 + w22 )w32 − 2w1 w2 w3 (w1 + w2 − w3 ) = (w1 w2 − (w1 + w2 )w3 )2 .
• Four-weight CHSH (m = 4): The condition ρ(w) > 1 is the strict cyclic-quadrilateral inequality
a4 < a1 + a2 + a3 (geometrically, Parameshvara’s circumradius formula [8] fixes 4(λ∗ )2 = R−2 =
16(s̄ − a1 )(s̄ − a2 )(s̄ − a3 )(s̄ − a4 )/[(a1 a2 + a3 a4 )(a1 a3 + a2 a4 )(a1 a4 + a2 a3 )] with semiperimeter
P
s̄ := 12 j aj ). To compute βQ (C4 , w)2 directly and symmetrically from ϕ1 +ϕ2 = π−(ϕ3 +ϕ4 ), set
cj := wj cos ϕj (so c2j = wj2 −(λ∗ )2 and βQ = c1 +c2 +c3 +c4 ). Since sin(ϕ1 +ϕ2 ) = sin(ϕ3 +ϕ4 ) and
cos(ϕ1 + ϕ2 ) = − cos(ϕ3 + ϕ4 ), multiplying through by w1 w2 w3 w4 and substituting wj sin ϕj = λ∗
gives
w3 w4 (c1 + c2 ) = w1 w2 (c3 + c4 ),

w3 w4 (c1 c2 − (λ∗ )2 ) = −w1 w2 (c3 c4 − (λ∗ )2 ).

(20)

w2
w4
From the first identity of (20), c1 + c2 = w1 ww21+w
βQ and c3 + c4 = w1 ww23+w
βQ . Squaring
3 w4
3 w4
2
2
2
∗
2
2
2
2
∗
2
(c1 + c2 ) = w1 + w2 − 2(λ ) + 2c1 c2 and (c3 + c4 ) = w3 + w4 − 2(λ ) + 2c3 c4 , and forming
the linear combination w3 w4 (c1 + c2 )2 + w1 w2 (c3 + c4 )2 cancels 2(w3 w4 c1 c2 + w1 w2 c3 c4 ) −
2(λ∗ )2 (w3 w4 + w1 w2 ) = 0 identically by the second identity of (20). Hence

w1 w2 w3 w4
β 2 = w3 w4 (w12 + w22 ) + w1 w2 (w32 + w42 ) = (w1 w3 + w2 w4 )(w1 w4 + w2 w3 ),
w1 w2 + w3 w4 Q
proving the first equality of (11) directly. The second (Pythagorean) equality of (11) is the
exact polynomial identity
(w1 w2 + w3 w4 )(w1 w3 + w2 w4 )(w1 w4 + w2 w3 ) − w1 w2 w3 w4 (w1 + w2 + w3 − w4 )2

2 (21)

= w1 w2 w3 − (w1 w2 + w2 w3 + w3 w1 )w4 ,

divided by w1 w2 w3 w4 (machine-checked in Lean 4, c4_parameshvara_pythagorean). Because
both βC and the secular equation in part (a) are symmetric in the multiset {w1 , . . . , wm }, the symP
metric formula (11) holds whenever wmin j̸=jmin wj−1 > 1; substituting (1, 1, 1, α) (ρ > 1 for all
α > 13 ), (a, a, b, b) (ρ = 1 + 2 min(a, b)/ max(a, b) > 1 for all a, b > 0), and taking w4 → ∞ (with
r

(w1 , w2 , w3 ) in the nonlocal phase of C3 , so βQ (C4 ) = w4 1 +

w12 w22 +w22 w32 +w32 w12
+ O(w4−2 ) =
w1 w2 w3 w4

w4 + βQ (C3 ) + O(w4−1 )) yields all three specializations immediately.

11


Part (c). Fix w1 , . . . , wm−1 > 0 (m ≥ 3) and let wm = wc + ε with wc = R1−1 and ε → 0+ .
P
Pm−1 π wc
π
π
Since m−1
j=1 arcsin(wc /wj ) <
j=1 2 wj = 2 (using arcsin t < 2 t on (0, 1) and wc < wj for all
j < m), sufficiently small ε > 0 lies strictly in the obtuse sub-regime (II). We verify λ∗ (ε) → 0+
as ε → 0+ : for any limit point λ̄ ∈ [0, wc ] along a sequence εk → 0+ , continuity
of g(λ; wm )
r

yields g(λ̄; wc ) = 0. Because g(0; wc ) = 0 and

p

wc2 − λ2 g ′ (λ; wc ) = 1 −

Pm−1
j=1

wc2 −λ2
is strictly
wj2 −λ2

increasing on [0, wc ) from 1 − wc R1 = 0 at λ = 0, we have g(λ; wc ) > 0 strictly on (0, wc ], forcing
λ̄ = 0 and thus λ∗ (ε) → 0+ . Setting µ := (λ∗ )2 , the divided secular equation
H(µ, ε) :=

∞
X


(2k)!
1
−
R
µk = 0
2k+1
k (k!)2 (2k + 1) (w + ε)2k+1
4
c
k=0

−p
defines a real-analytic function H in a neighborhood of (0, 0) (where Rp := m−1
j=1 wj ), with
H(0, 0) = 0, ∂ε H(0, 0) = −R12 , and ∂µ H(0, 0) = 16 (R13 − R3 ) > 0 strictly (every cross term
wi−1 wj−1 wk−1 is strictly positive because m − 1 ≥ 2). By the analytic implicit-function theorem,
there is a unique small root µ(ε) of H(µ, ε) = 0 near (0, 0), which is real-analytic in ε and therefore
coincides with (λ∗ (ε))2 for all sufficiently small ε > 0:

P

(λ∗ )2 = µ(ε) =
q

6R12
ε + O(ε2 ).
R13 − R3

2 − 1 in its convergent power
Expanding βQ − βC = m−1
1 − µ/wj2 − 1 − wm 1 − µ/wm
j=1 wj
√
2
series in (µ, ε) via 1 − u − 1 = − u2 − u8 + O(u3 ) yields

P

p


 µ2  1

µ 1
3
− R1 +
−
R
3 + O(µ )
3
2 wm
8 wm
 1
 R4
3
1
R14
= − · 6 + · 36 3 1
ε2 + O(ε3 ) =
ε2 + O(ε3 ),
2
8
2 R13 − R3
R1 − R3

βQ − βC =

proving (12). Comparing with the lower bound 2w3m ε2 = 32 R1 ε2 + O(ε3 ) from (8) yields the exact
ratio R4 /(RR31−R ) = 1 − R3 /R13 .
1

4

1

3

Proof of Theorem 1.3: Uniform Optimality by Abel Summation

Proof of Theorem 1.3. Let τ be a permutation of {1, . . . , m} sorting the edge weights wτ (1) ≥
wτ (2) ≥ · · · ≥ wτ (m) = wmin > 0, and write the exact Abel-summation cone decomposition
w=

m−1
X

wτ (r) − wτ (r+1) e(r) + wτ (m) 1m ,


r=1

where e(r) ∈ {0, 1}m is the indicator vector of {e

τ (1) , . . . , eτ (r) } and every coefficient wτ (r) −wτ (r+1) ≥
0 (1 ≤ r ≤ m − 1). Extending (1)–(2) trivially to nonnegative weights w ∈ Rm
≥0 (zero-weight edges
contribute 0 and may be omitted), βQ (Cm , ·) is the pointwise supremum of linear functionals of
w, hence convex, positively homogeneous, and subadditive on Rm
≥0 . For every 1 ≤ r ≤ m − 1,
(r)
the support of e omits edge eτ (m) and is therefore an acyclic forest of r unit-weight edges, so
βQ (Cm , e(r) ) = βC (Cm , e(r) ) = r. For the final term, 1m is the uniform frustrated cycle with
π
βQ (Cm , 1m ) = m cos( m
) (Theorem 1.2(a)). Subadditivity therefore gives

βQ (Cm , w) ≤
=

m−1
X
r=1
m−1
X


r wτ (r) − wτ (r+1) + wmin · m cos


wτ (r) − (m − 1)wmin + m cos

r=1


= βC (Cm , w) + m cos
12

π
m


π
m


π
wmin
m


− (m − 2) wmin ,


proving the additive bound in (13). Since βC (Cm , w) = m−1
r=1 wτ (r) − wmin ≥ (m − 2)wmin > 0
π
(with strict inequality whenever wτ (1) > wmin ), and m cos( m
) > m − 2 for every m ≥ 3 (since
2
π
2
2
cos(π/m) > 1 − 2m2 > 1 − m because π < 12 ≤ 4m for all m ≥ 3), dividing by βC (Cm , w) yields
P

π
π
m cos( m
) − (m − 2) wmin
m cos( m
) − (m − 2)
βQ (Cm , w)
m cos(π/m)
≤ 1+
≤ 1+
=
,
βC (Cm , w)
βC (Cm , w)
m−2
m−2


with strict inequality whenever wτ (1) > wmin and exact equality whenever w1 = · · · = wm . Taking
m−2
reciprocals gives pcrit (Cm , w) ≥ m cos(π/m)
with the identical unique equality condition.

5

Proof of Theorem 1.4: Theta Networks, Foster Degree Transition, and Ka,a (M, α) Parity

Proof of Theorem 1.4. Part (a). Removing the single frustrated edge e∗ from Θp1 ,...,pr (w) leaves
the satisfied resistor network G+ (s∗ ), consisting of the remaining segments of Pr (total series
resistance Rr − we−1
∗ ) placed in series with the parallel combination of the r − 1 unfrustrated
P
−1 −1
paths P1 , . . . , Pr−1 (total parallel resistance ( r−1
a=1 Ra ) ). By Rayleigh’s series–parallel resistance
laws [10],
Reff e∗ ; G+ (s∗ ) = Rr − we−1
+
∗


r−1
X

Ra−1

−1

.

a=1

Applying Theorem 1.1(a)–(b), L+ (s∗ ) ⪰ L− (s∗ ) holds (and simultaneously certifies that s∗ is
classically optimal and βQ = βC ) if and only if we∗ Reff (e∗ ; G+ (s∗ )) ≤ 1, which rearranges immediately to (14); conversely, when s∗ is classically optimal, βQ = βC forces (14). When pr = 1
P
Pr−1 −1
(Rr = α−1 ), every (u, v)-cut in Θ\{e∗ } has weight at least r−1
a we >
a=1 mine∈P
a=1 Ra (as pa ≥ 2
P
by simplicity), so s∗ = 1 is classically optimal throughout 0 < α ≤ r−1
min
e∈Pa we , yielding the
a=1
Pr−1 −1
exact threshold α ≤ a=1 Ra .
Part (b). Let G = (V, E) be connected, r-regular (r ≥ 2), and edge-transitive on n = |V |
∗
∗
vertices, with |E| = rn
2 unit-weight edges. First observe that G \ {e } is connected: if e were a
bridge, then by edge-transitivity every edge of G would be a bridge, forcing G to be a tree and hence
P
to possess a vertex of degree 1 < r, a contradiction. By Foster’s theorem [11, 10], e∈E Reff (e; G) =
2(n−1)
∈
n − 1; by edge-transitivity, every edge has identical effective resistance Reff (e∗ ; G) = n−1
rn
|E| =
(0, 1).
Write L(G) = L(G \ {e∗ }) + bb⊤ where b := eu − ev (e∗ = {u, v}). Since G \ {e∗ } is connected,
L(G \ {e∗ }) and L(G) share the identical kernel R1; restricting to 1⊥ and applying the Sherman–
Morrison formula to Ldel := L(G \ {e∗ })|1⊥ ≻ 0 gives
Reff (e∗ ; G) = b⊤ (Ldel + bb⊤ )−1 b =

b⊤ L−1
Reff (e∗ ; G \ {e∗ })
del b
.
=
1 + Reff (e∗ ; G \ {e∗ })
1 + b⊤ L−1
del b

Inverting yields the exact parallel-deletion law
αc (G) := Reff (e∗ ; G \ {e∗ })−1 = Reff (e∗ ; G)−1 − 1 =

rn
(r − 2)n + 2
−1=
,
2(n − 1)
2(n − 1)

proving (15) once we verify that βQ = βC holds for all α ≤ αc (G) and fails for all α > αc (G).
To cover all α > 0, we include a self-contained four-line proof that every connected r-regular
edge-transitive graph has edge-connectivity κ′ (G) = r (cf. [23, 18] for classical transitive-graph
connectivity results). Let A ⊊ V (A ̸= ∅) minimize |A| among all minimum edge-cuts (|∂A| = κ′ (G),
so |A| ≤ n/2 by taking complements if needed), and suppose for contradiction that κ′ (G) < r.
Then |A| ≥ 2 (as |∂{x}| = r) and G[A] contains an edge e1 (otherwise |∂A| = r|A| > r), while
connectedness gives an edge e2 ∈ ∂A. By edge-transitivity, some ϕ ∈ Aut(G) satisfies ϕ(e1 ) = e2 ;
then B := ϕ(A) satisfies |B| = |A| ≤ n/2, |∂B| = κ′ (G), A ∩ B =
̸ ∅, and B \ A ̸= ∅. Because
13


|A ∪ B| = |A| + |B| − |A ∩ B| ≤ n − 1, both A ∩ B and A ∪ B are nonempty proper subsets of V .
Cut submodularity |∂(A ∩ B)| + |∂(A ∪ B)| ≤ |∂A| + |∂B| = 2κ′ (G) forces |∂(A ∩ B)| = κ′ (G) with
0 < |A ∩ B| < |A|, contradicting the minimality of |A|. Thus κ′ (G) = r, and deleting e∗ leaves
κ′ (G \ {e∗ }) = r − 1.
Consequently, every spin assignment satisfying e∗ cuts at least r − 1 unit edges of G \ {e∗ },
(u)
(u)
with equality attained by the single-vertex flip s(u) (su = −1, sx = +1 for x =
̸ u). Note also
r(n−2)
that r − 1 − αc (G) = 2(n−1) > 0 strictly (since r ≥ 2 implies n ≥ r + 1 ≥ 3). Three regimes cover
all α > 0:
• 0 < α ≤ αc (G): s∗ = 1 satisfies αReff (e∗ ; G \ {e∗ }) = α/αc (G) ≤ 1, so L+ (s∗ ) ⪰ L− (s∗ ) and
βQ = βC by Theorem 1.1(a)–(b).
• αc (G) < α ≤ r − 1: s∗ = 1 remains a classical global maximizer (cost α ≤ r − 1), with
αReff (e∗ ; G \ {e∗ }) = α/αc (G) > 1, so βQ > βC by Theorem 1.1(a)–(b).
• α > r − 1: s(u) is a classical global maximizer with E− (s(u) ) = δ(u) \ {e∗ } (|E− | = r − 1),
while E+ (s(u) ) contains e∗ = {u, v} (weight α) and all r − 1 unit edges of δ(v) \ {e∗ }. Testing
α
ψ ∈ RV defined by ψu := 1, ψv := α+r−1
, and ψx := 0 for x ∈
/ {u, v} (using simplicity of G so
every neighbor of u other than v, and every neighbor of v other than u, lies in V \ {u, v}) gives
ψ ⊤ L− (s(u) )ψ = r − 1 and
ψ ⊤ L+ (s(u) )ψ = α(1 − ψv )2 + (r − 1)ψv2 =

α(r − 1)
< r − 1,
α+r−1

so L+ (s(u) ) ⪰̸ L− (s(u) ), forcing βQ > βC by Theorem 1.1(a)(iii).
Thus βQ = βC holds if and only if α ≤ αc (G).
Now compute αc (G) − 1 = (r−4)n+4
2(n−1) . For every r ≥ 4 and n ≥ 2, (r − 4)n + 4 ≥ 4 > 0, so
d−1

+1
αc (G) > 1 strictly and βQ = βC at α = 1. For Qd (n = 2d , r = d), αc (Qd ) = (d−2)2
, which
2d −1
17
4−n
exceeds 1 for all d ≥ 4 (αc (Q4 ) = 15 ). Conversely, for r = 3, αc (G) − 1 = 2(n−1) < 0 strictly for
every n ≥ 6 (with αc = 45 , 75 , 32 for K3,3 , Q3 , Petersen), forcing strict quantum advantage at α = 1
by Theorem 1.1(b).

Part (c). On Ka,a (M, α) (a ≥ 2), the signed adjacency matrix has block form Aσ = B0⊤ B0 with
B := Ja − (1 + α)Ia ∈ Ra×a . The symmetric matrix B has eigenvalues a − 1 − α (on 1a , multiplicity
1) and −(1 + α) (on 1⊥
a , multiplicity a − 1). Therefore Aσ has exact eigenvalues ±(a − 1 − α)
(multiplicity 1 each) and ±(1 + α) (multiplicity a − 1 each). Since |a − 1 − α| = (1 + α) − a < 1 + α
whenever α > a − 1 and a ≥ 2, we have for all α > 0

λmax (Aσ ) = max a − 1 − α, 1 + α .


Choosing the constant dual diagonal dv = λmax (Aσ ) for all 2a vertices in (18) immediately
certifies

the upper bound βQ (Ka,a (M, α)) ≤ a λmax (Aσ ) = max a(a − 1 − α), a(1 + α) .
For the matching primal lower bound: the classical all-ones vector s = 12a achieves a(a − 1 − α);
2πj
1
meanwhile, for every a ≥ 3, the 1-ebit planar regular a-gon vectors uj := (cos 2πj
a , sin a ) ∈ S and
Pa−1
vj := −uj (j = 0, . . . , a − 1) satisfy j=0 uj = 0 and ⟨uj , vj ⟩ = −1, hence
a−1
X
i,j=0

Bij ⟨ui , vj ⟩ =

DX
i

ui ,

X

E

vj − (1 + α)

j

a−1
X

⟨ui , vi ⟩ = 0 + a(1 + α) = a(1 + α),

i=0

proving βQ (Ka,a (M, α)) = max a(a − 1 − α), a(1 + α) identically for all a ≥ 3 (and at a = 2,
xA = (1, −1), xB = (−1, 1) already achieves 2(1 + α) classically).
To compute βC (Ka,a (M, α)) exactly for all a ≥ 2, take arbitrary xA , xB ∈ {±1}a , let m :=
|{i : xA,i = xB,i }| ∈ {0, . . . , a}, p := |{i : xA,i = xB,i = +1}| ∈ {0, . . . , m}, and q := |{i :


14


xA,i = +1, xB,i = −1}| ∈ {0, . . . , a − m}. Setting U := i xA,i and V := i xB,i , we have
P
U + V = 2(2p − m) and U − V = 2(2q − (a − m)), while i xA,i xB,i = 2m − a. Therefore
P

P

2
x⊤
A BxB = U V − (1 + α)(2m − a) = (2p − m) − 2q − (a − m)

2

+ (1 + α)(a − 2m).

Maximizing independently over p ∈ {0, . . . , m} (max m2 at p = 0 or m) and q ∈ {0, . . . , a − m}
(min 0 if a − m is even, 1 if a − m is odd) yields the exact fixed-m maximum
F (m) := g(m) − (a − m) mod 2 ,

g(m) := m2 + (1 + α)(a − 2m).


Since g is strictly convex on [0, a]:
• If a = 2k is even, both a − 0 and a − a are even, so F (m) ≤ g(m) ≤ max(g(0), g(a)) =
max(F (0), F (a)) = max(a(1 + α), a(a − 1 − α)) = βQ .
• If a = 2k + 1 ≥ 3 is odd, then F (0) = a(1 + α) − 1 and F (a) = a(a − 1 − α). We show
F (m) ≤ max(F (0), F (a)) for every interior m ∈ {1, . . . , a − 1}:
– At m = a−1, a−m = 1 is odd, so F (a−1) = g(a−1)−1 = F (a)+2(α−a+1). If α ≤ a−1, then
F (a−1) ≤ F (a); if α > a−1, then F (0)−F (a−1) = (2a−2)α−(a−1)(a−3) > (a−1)(a+1) > 0.
– For m ∈ {1, . . . , a − 2}, convexity of g gives F (m) ≤ g(m) ≤ max g(1), g(a − 2) . Direct
evaluation yields g(1) = a − 1 + (a − 2)α = F (0) − 2α < F (0) for all α > 0, while g(a −
2) = F (a) + 4(α − a + 2). If α ≤ a − 2, then g(a − 2) ≤ F (a); if α > a − 2, then
F (0) − g(a − 2) = (2a − 4)α − (a − 3)2 > (a − 1)2 − 2 ≥ 2 > 0 for all a ≥ 3.


Hence βC = max(F (0), F (a)) for all odd a ≥ 3 and all α > 0, proving (16).
2

a−2
1
a −1
∗
∗
∗
The transition point αc = a−2
2 , the crossing α = 2 + 2a where a(a−1−α ) = a(1+α )−1 = 2 ,
2

(a −1)/2
a −1
and the minimum visibility pcrit (α∗ ) = (a
2 +1)/2 = a2 +1 follow directly.

6

2

Proof of Theorem 1.5: Rayleigh Monotonicity and Contraction
Bounds

Proof of Theorem 1.5. Part (a). If L+ (s) = 0, then im(L− (s)) ⊆ im(L+ (s)) = {0} forces E− (s) =
∅ and λmax (Rtr (s)) = 0 trivially. Assume therefore L+ (s) ̸= 0; the spectral radius of Rtr (s) coincides
with the generalized Rayleigh quotient


λmax (Rtr (s)) = λmax L+ (s)+/2 L− (s)L+ (s)+/2 =

sup

v∈Rn
v ⊤ L+ (s)v>0

v ⊤ L− (s)v
,
v ⊤ L+ (s)v

because any v ∈ ker(L+ (s)) also lies in ker(L− (s)) and decomposes v = v⊥ +v0 with v⊥ ∈ im(L+ (s))
leaving both quadratic forms unchanged. Adding an unfrustrated edge e (weight we > 0) or
increasing any weight in E+ (s) replaces L+ (s) by L′+ ⪰ L+ (s) (hence ker(L′+ ) ⊆ ker(L+ (s)) and
im(L− (s)) ⊆ im(L′+ )), while leaving L− (s) fixed. For every v with v ⊤ L′+ v > 0: if v ⊤ L+ (s)v = 0
⊤

⊤

−v
−v
then v ⊤ L− (s)v = 0, and if v ⊤ L+ (s)v > 0 then vv⊤ L
≤ vv⊤ L
. Taking the supremum yields
L′ v
L+ v
+

′ )≤λ
′
λmax (Rtr
max (Rtr (s)). In particular, if L+ (s) ⪰ L− (s) then L+ ⪰ L+ (s) ⪰ L− (s), so collapse
persists by Theorem 1.1(a). Conversely, deleting an edge of E+ (s) (preserving im(L− (s)) ⊆ im(L′+ ))
decreases L+ and increases the supremum, and increasing weights in E− (s) increases the numerator
v ⊤ L− (s)v, monotonically increasing λmax (Rtr (s)).
Part (b). Dividing (7) by βC (G, w, σ) > 0, adding 1, and taking reciprocals yields (17)
directly.

15


7

Certified Tables and Primal–Dual Tsirelson SDP Benchmarks

Tables 1–3 report 75-dps mpmath.iv interval-certified values (with arcsin enclosures certified via
mp.iv.sin, src/hp_certify.py), and Table 4 reports exact brute-force βC , exact Kirchhoff
dual −
transfer-resistance λmax (Rtr (s∗ )), independently certified primal–dual Tsirelson SDP values (βQ
primal
βQ
< 10−5 on every row), and Theorem 1.1(c) analytical bounds across 16 canonical signed-graph
XOR game and spin-glass benchmarks.

Table 1: Certified 75-dps interval values on 10 weighted frustrated cycles Cm (w) across all regimes
(collapse ρ ≤ 1, where λ∗ = 0 is recorded by convention; acute (I); boundary; obtuse (II)): exact
ρ(w), secular parameter λ∗ , βC , βQ (matching (10)–(11) to > 55 digits for m = 3, 4), lower bound
LBER (8), Dirichlet upper bound UBDir (8), Abel upper bound UBAbel (13), and contraction ratio
pcrit = βC /βQ (zero-marginal Werner visibility on even cycles).
Cycle Cm (w)

Regime

ρ(w)

λ∗

βC

LBER

Exact βQ UBDir UBAbel

C3 (1, 1, 1)
acute
2.0000 0.866025 1.0000 1.375000 1.500000 2.0000
C3 (3, 2, 1)
collapse 0.8333 0.000000 4.0000 4.000000 4.000000 4.0000
C4 (1, 1, 1, 1)
acute
3.0000 0.707107 2.0000 2.666667 2.828427 3.3333
C4 (1, 1, 1, 31 )
collapse 1.0000 0.000000 2.6667 2.666667 2.666667 2.6667
C4 (1, 1, 1, 12 )
boundary 1.5000 0.500000 2.5000 2.583333 2.598076 2.8333
C4 (5, 4, 3, 2)
acute
1.5667 1.992460 10.000 10.39249 10.470594 11.447
C4 (10, 3, 2, 23 )
obtuse 1.4000 1.498051 13.500 13.68367 13.734992 14.357
C6 (unit)
acute
5.0000 0.500000 4.0000 4.960000 5.196152 5.6000
C6 (4, 3, 2, 2, 1, 12 ) obtuse 1.2917 0.474820 11.500 11.53824 11.542953 11.726
C8 (unit)
acute
7.0000 0.382683 6.0000 7.102041 7.391036 7.7143

1.5000
4.5000
2.8284
2.9428
2.9142
11.657
14.743
5.1962
12.098
7.3910

pcrit
0.6667
1.0000
0.7071
1.0000
0.9623
0.9551
0.9829
0.7698
0.9963
0.8118

Table 2: Certified 75-dps convergence of the scaled quantum excess (βQ − βC )/ε2 to the exact
R4

1
second-order critical curvature C2 = 32 R3 −R
(Theorem 1.2(c)), alongside the analytical ratio
1

3

1 − R3 /R13 of the universal lower bound (8) to C2 .
Cycle Family (wm = wc + ε)

Exact C2

R3
1− R
3

ε = 10−1 ε = 10−2 ε = 10−3 ε = 10−4 ε = 10−6

1

C4 (1, 1, 1, 31 + ε)
6
C4 (3, 2, 1, 11
+ ε)
C6 (1, 1, 1, 1, 1, 15 + ε)

81
= 5.0625
16

8/9 ≈ 0.8889 4.014558 4.933091 5.049247 5.061171 5.062487
3.389120
0.8114
2.909628 3.334116 3.383538 3.388561 3.389115
125
=
7.8125
24/25
=
0.9600
5.550171 7.503451 7.780411 7.809279 7.812468
16

Microscopic model specifications for Table 4. Every benchmark in Table 4 specifies
(V, E, w, σ) on 0-indexed vertices:
• Cycles and theta networks: Cm (w) has edges (j, j + 1 mod m) with sign +1 for j < m − 1 and
−1 for j = m − 1; Θ3,3,1 (α) has terminals 0, 1, two unit unfrustrated 3-edge paths 0–2–3–1 and
0–4–5–1, and frustrated chord (0, 1) of weight α (αc = 31 + 13 = 32 ).
• Matching-frustrated Ka,a (M, α): Bipartition {0, . . . , a − 1} ⊔ {a, . . . , 2a − 1}, edge (i, a + j)
has weight 1, sign +1 for i ̸= j and weight α, sign −1 for i = j. Because λmax (Rtr (s∗ )),
LBER , and UBDir depend on the choice of classical maximizer s∗ when tied (and LBER on
the eigenvector when λmax is degenerate), Table 4 audits the explicit maximizers: s∗ = 16
(|E− | = 3) on K3,3 (M, 12 ) and K3,3 (M, 23 ); the m = 0 maximizer sA = (+1, +1, −1), sB = −sA
(|E− | = 2) on K3,3 (M, 1); s∗ = 18 (|E− | = 4) on K4,4 (M, 1); and the m = 0 maximizer
sA = (+1, +1, +1, −1, −1), sB = −sA (|E− | = 8, tying with s = 110 at βC = 12) on K5,5 (M, 1.60).
For degenerate λmax , LBER uses the principal eigenvector of numpy.linalg.eigh on Rtr (s∗ ).
⊥
On K3,3 (M, 32 ) (λ = 43 ), the 2D eigenspace in R3 is 1⊥
3 , where every vector t ∈ 13 obeys
1
4
4
∥t∥4 = 2 ∥t∥2 , making LBER = 4.125 eigenspace-invariant. On K5,5 (M, 1.60) (λ = 32 ), the
2D eigenspace is parametrized by vertex modes t ∈ 1⊥
3 on the 3-element block, yielding edge
16


Table 3: Universal Foster-collapse thresholds αc (G) = (r−2)n+2
2(n−1) (Theorem 1.4(b)) across 11 canonical
connected r-regular edge-transitive graphs with one frustrated edge of weight α (the 4×4 honeycomb
torus is the symmetric quotient of the regular hexagonal lattice by 4a1 Z + 4a2 Z, n = 32, r = 3;
square and cubic tori are symmetric CL □CL and CL□3 , noting C4 □C4 ∼
= Q4 while larger tori such
13
as C5 □C5 give αc = 52
=
1).
Every
connected
edge-transitive
graph with r ≥ 4 satisfies
>
48
12
αc (G) > 1 (zero separation at α = 1), whereas every cubic edge-transitive graph (r = 3, n ≥ 6)
satisfies αc (G) < 1.
Graph G

n

Degree r

Exact αc (G)

Decimal αc (G)

βQ > βC at α = 1?

C4 (CHSH)
C6 (Chained-6)
K4
K3,3
Q3 (3D Cube)
Petersen
2D Honeycomb Torus (4 × 4)

4
6
4
6
8
10
32

2
2
3
3
3
3
3

1/3
1/5
1
4/5
5/7
2/3
17/31

0.333333
0.200000
1.000000
0.800000
0.714286
0.666667
0.548387

Yes
Yes
No (critical)
Yes
Yes
Yes
Yes

Q4 (4D Tesseract)
2D Square Torus (4 × 4)
Q5 (5D Hypercube)
3D Cubic Torus (3 × 3 × 3)

16
16
32
27

4
4
5
6

17/15
17/15
49/31
55/26

1.133333
1.133333
1.580645
2.115385

No (collapse)
No (collapse)
No (collapse)
No (collapse)

differences z(i,j) ∝ ti − tj on the 6 same-block frustrated edges with ∥z∥44 = 14 ∥z∥42 (equivalently
P
Q4 = i̸=j (ti − tj )4 = 6∥t∥44 + 6∥t∥42 = 9∥t∥42 ), making LBER = 12 + 23 = 12.666667 likewise
eigenspace-invariant.
• Hypercubes, Petersen, and 2 × 4 ladder: Qd (d = 3, 4, n = 2d ) has unit +1 edges on all Hammingdistance-1 pairs except frustrated edge (0, 1) of weight α; the Petersen graph (n = 10, 15 edges)
has unit +1 edges except frustrated edge (0, 1); the 2 × 4 ladder (n = 8, 10 unit edges) has +1
rails 0–1–2–3 and 4–5–6–7, +1 interior rungs (1, 5), (2, 6), and −1 end rungs (0, 4), (3, 7), audited
in Table 4 at the classical
maximizer s∗ = 18 (frustrating solely the two end rungs, |E− | = 2,

1
yielding Rtr = 14 11
1 11 and λmax = 3).
Four quantitative takeaways stand out from Tables 1–4:
(1) Behavior of the closed-form effective-resistance lower bound: On balanced or regular singledefect networks above threshold—including Q3 (10.122449 vs. 10.143101, capturing 85.6%
of the exact violation), Q4 at α = 1.5 (85.4%), Petersen (86.9%), Θ3,3,1 (85.0%), and
C6 (4, 3, 2, 2, 1, 0.5) (89.0%)—the closed-form electrical-network bound (8) captures 75.0%–
89.0% across all single-defect benchmark rows in Tables 1 and 4 (ranging from 75.0% on unit
C3 , 78.2% on C4 (10, 3, 2, 1.5), and 79.2% on unit C8 up to 89.0% on C6 (4, 3, 2, 2, 1, 0.5)) without
solving any SDP. By Theorem 1.2(c), however, the near-critical capture fraction 1 − R3 /R13
approaches 0 for strongly skewed weights (e.g. C3 with w1 ≫ w2 ), so no uniform lower bound
on the capture fraction holds across arbitrary weight asymmetries.
(2) Hypercube degree collapse on Q4 : Flipping a single unit-weight edge in the 3D cube Q3 yields
λmax (Rtr ) = 75 = 1.4 > 1 and strict violation βQ = 10.143101 > 10, whereas doing the exact
same thing in the 4D tesseract Q4 yields λmax (Rtr ) = 15
17 ≈ 0.8824 < 1 and complete collapse
βQ = βC = 30.000000; raising the defect weight to α = 1.5 > 17
15 restores strict nonlocality
(βQ = 29.657367 > 29.5).
(3) First-order vs. second-order universality: Table 2 confirms linear O(ε) convergence of the scaled
R14
excess (βQ − βC )/ε2 to the exact second-order curvature C2 = 32 R3 −R
(confirming the O(ε2 )
1

3

scaling of βQ − βC to < 0.0005% relative error at ε = 10−6 on weighted cycles), contrasting
sharply with the first-order kink transition on odd Ka,a (M, α) (where K3,3 (M, 32 ) hits exact
βQ = 5 vs. βC = 4, pcrit = 0.80, while even K4,4 (M, 1) collapses identically at 8 = 8).
17


Table 4: Exact combinatorial βC , exact Kirchhoff transfer-resistance λmax (Rtr (s∗ )), analytical lower
dual − β primal < 10−5
bound LBER (7), numerically certified primal–dual Tsirelson SDP value βQ (βQ
Q
on every row, distinct from the 75-dps interval-certified Tables 1–3), Dirichlet upper bound UBDir (7),
and contraction ratio pcrit = βC /βQ (zero-marginal Werner visibility on bipartite graphs) across 16
canonical signed-graph benchmarks.
Signed Graph G(w, σ)

(n, |E|, |E− |) λmax (Rtr )

βC

LBER

βQ (SDP)

UBDir

pcrit

C4 (1, 1, 1, 1) [CHSH]
C4 (1, 1, 1, 0.30) [collapse]
C4 (10, 3, 2, 1.5) [obtuse]
C6 (4, 3, 2, 2, 1, 0.5)

(4, 4, 1)
(4, 4, 1)
(4, 4, 1)
(6, 6, 1)

3.000000 2.000000 2.666667 2.828427 3.333333 0.707107
0.900000 2.700000 2.700000 2.700000 2.700000 1.000000
1.400000 13.500000 13.683673 13.734992 14.357143 0.982891
1.291667 11.500000 11.538241 11.542953 11.725806 0.996279

Θ3,3,1 (α = 1.0)
Θ3,3,1 (α = 0.6)

(6, 7, 1)
(6, 7, 1)

1.500000
0.900000

K3,3 (M, α = 0.50) [crit.]
K3,3 (M, α = 32 ) [peak]
K3,3 (M, α = 1.00)
K4,4 (M, α = 1.00) [even]
K5,5 (M, α = 1.60) [peak]

(6, 9, 3)
(6, 9, 3)
(6, 9, 2)
(8, 16, 4)
(10, 25, 8)

1.000000 4.500000 4.500000 4.500000 4.500000 1.000000
1.333333 4.000000 4.125000 5.000000 5.000000 0.800000
2.000000 5.000000 5.750000 6.000000 7.000000 0.833333
1.000000 8.000000 8.000000 8.000000 8.000000 1.000000
1.500000 12.000000 12.666667 13.000000 17.333333 0.923077

Q3 (1 defect, α = 1.0)
Q4 (1 defect, α = 1.0)
Q4 (1 defect, α = 1.5)
Petersen (1 defect, α = 1.0)
2 × 4 Ladder (2 end rungs)

(8, 12, 1)
(16, 32, 1)
(16, 32, 1)
(10, 15, 1)
(8, 10, 2)

1.400000
0.882353
1.323529
1.500000
3.000000

5.000000
5.400000

5.166667
5.400000

5.196152
5.400000

5.666667 0.962250
5.400000 1.000000

10.000000 10.122449 10.143101 10.571429 0.985892
30.000000 30.000000 30.000000 30.000000 1.000000
29.500000 29.634444 29.657367 30.233333 0.994694
13.000000 13.166667 13.191831 13.666667 0.985458
6.000000 7.333333 7.656854 8.666667 0.783612

(4) Multi-edge ladder and Rayleigh short-circuiting: On the 2 × 4 √
ladder with 2 frustrated end rungs
(|E− | = 2, λmax (Rtr ) = 3), the exact optimum is βQ = 2 + 4 2 ≈ 7.656854 vs. βC = 6: the 10
edges
√ partition edge-disjointly into the two frustrated end 4-cycles {0, 1, 5, 4} and {2, 3, 7,√6}
(≤ 2 2 each) plus the two middle rail edges {1, 2} and {5, 6} (≤ 1 each), giving βQ ≤ 2 + 4 2,
π
π
achieved with equality by planar angles θ0 = θ3 = 3π
8 , θ1 = θ2 = 8 , θ5 = θ6 = − 8 , and
3π
θ4 = θ7 = − 8 . Conversely, adding a second parallel 3-edge path to CHSH produces Θ3,3,1 ,
doubling the critical conductance from 13 to 23 and short-circuiting α = 0.6 into complete
classical collapse (βQ = βC = 5.4).

8

Discussion and Open Problems

We have established a signed-Laplacian and effective-resistance framework governing quantum–
classical collapse, weighted cycle rigidity, uniform noise-visibility optimality, Foster degree transitions,
and first- vs. second-order nonlocality phase transitions across weighted nonlocal XOR games. Two
concrete open directions stand out:
(1) Exact effective-resistance criteria for multipartite k-XOR games (k ≥ 3): Extending Theorem 1.1
from 2-party quadratic forms 12 x⊤ Aσ x to k-party hypergraph XOR games (k ≥ 3, where
no multilinear Grothendieck inequality holds and tripartite XOR games admit unbounded
quantum-to-classical ratios [20]) via k-uniform hypergraph Laplacians and higher-order NPA
sum-of-squares certificates remains an open structural problem.
(2) Higher-rank rigidity and optimal ebit thresholds on multi-frustrated-edge graphs: Theorem 1.2(a)
proves exact rank-2 (1-ebit) rigidity for every weighted frustrated cycle in the nonlocal phase,
and Theorem 1.4(c) shows 1-ebit planar optimality even on odd Ka,a (M, α) (a ≥ 3). Classifying
the minimal signed graphs whose Tsirelson optimum strictly requires rank(X ∗ ) ≥ 3 (and
characterizing their collapse transitions via the multiplicity of λmax (Rtr (s∗ )) = 1) is a natural
next step.

18


A

Summary of Machine-Checked Verification Artifacts

The open MIT verification suite,
https://github.com/lluiseriksson/tsirelson-resistance-lean4,
provides four independent check layers:
• Layer 1 (SymPy zero-float, src/verify_zero_float.py): Enforces AST=(0,0,0) (zero
floating-point literals, float()/Float() calls, or .evalf()/.n() calls) and certifies 10/10 exact
symbolic identities: signed-Laplacian gauge identity (and supplementary K2k rank-1 collapse
checks for k = 2, 3, 4); C3 reciprocal formula and Parameshvara 4-weight CHSH Pythagorean
identity (acute, obtuse, and w4 → ∞ limit); exact rank-(m − 2) trigonometric SOS dual
factorization (m = 3, 4, 5); exact second-order critical scaling C2 on C3 and general C4 ( 81
16
on CHSH); universal 32 Q22 /Q4 maximization and single-edge cancellation; Abel summation
(m = 3, 4, 5, 6); matrix pseudoinverse verification of Θ2,2,1 and Θ3,3,1 ; Foster-collapse Laplacian
solves on Q2 , Q3 , Q4 , K3,3 ; characteristic polynomial, critical nullity, and exhaustive βC of
Ka,a (M, α) (a = 3, 4, 5); and cyclotomic 1-ebit regular a-gon realization (a = 3, 5, 7) plus peak
2
visibility aa2 −1
.
+1
• Layer 2 (75-dps mpmath.iv + primal–dual Tsirelson SDP, src/hp_certify.py): Certifies
Tables 1–4 into data/certificates.json, including rigorous mp.iv.sin-certified arcsin
bisection, > 55-digit cross-checks of (10)–(11), exact brute-force βC , exact Kirchhoff Rtr (s∗ ),
and independently certified primal–dual SDP bounds (< 10−5 gap) on all 16 benchmarks.
• Layer 3 (Lean 4.36.0 pure-Init, lean/TsirelsonResistance/CoreAlgebra.lean):
Machine-checks 42/42 auxiliary universal integer and cleared-denominator algebraic theorems strictly within [’Quot.sound’, ’propext’] (0 sorry, 0 native_decide, lake build
–wfail): finite-sum algebra (9 theorems); universal Lagrange identity, Cauchy–Schwarz, weighted
series-resistance Cauchy–Schwarz (finSum_weighted_cauchy_schwarz, series_resistanc
e_collapse_sq); signed-spin gauge and supplementary even-clique collapse identities; completion of the square for 32 Q22 /Q4 ; exact C3 square and 4-weight CHSH Pythagorean identity
(c4_parameshvara_pythagorean); R13 − R3 > 0 and Abel-summation identities; Foster degreer ≥ 4 and hypercube d ≥ 4 collapse inequalities (hypercube_d_ge_4_strict_collapse);
Ka,a (M, α) parity and peak-visibility identities; and the cleared-denominator m = 3 trigonometric SOS dual identity (trig_sos_dual_m3_cleared).
• Layer 4 (Regression suite, tests/test_tsirelson_resistance.py): Runs 12/12 pytest
-v -W error checks including -O –check replays, 60 random signed-graph iff collapse tests, 40
random nonlocal lower/upper bound tests, 30 random cycle SOS-dual tests, 100 random 4-weight
CHSH Pythagorean checks, 150 random Abel-uniform optimality tests, Foster/Theta/Ka,a parity
tests, 40 Rayleigh monotonicity tests, and LaTeX-vs-JSON table consistency.

References
[1] A. Acín, S. Massar, and S. Pironio, “Randomness versus nonlocality and entanglement,” Phys.
Rev. Lett. 108, 100402 (2012); arXiv:1107.2754.
[2] C. Bamps and S. Pironio, “Sum-of-squares decompositions for a family of
Clauser–Horne–Shimony–Holt-like inequalities and their application to self-testing,” Phys.
Rev. A 91, 052111 (2015); arXiv:1504.06960.
[3] A. S. Bandeira, “Random Laplacian matrices and convex relaxations,” Found. Comput. Math.
18, 345–379 (2018); arXiv:1504.03987.

19


[4] W. W. Barrett, C. R. Johnson, and R. Loewy, “The real positive definite completion problem:
cycle completability,” Mem. Amer. Math. Soc. 122, no. 584 (1996).
[5] S. Boyd and L. Vandenberghe, Convex Optimization, Cambridge University Press, Cambridge
(2004).
[6] S. L. Braunstein and C. M. Caves, “Wringing out better Bell inequalities,” Ann. Phys. 202,
22–56 (1990).
[7] R. Cleve, P. Høyer, B. Toner, and J. Watrous, “Consequences and limits of nonlocal
strategies,” in Proc. 19th IEEE Conf. Computational Complexity (CCC 2004), pp. 236–249
(2004); arXiv:quant-ph/0404076.
[8] H. S. M. Coxeter and S. L. Greitzer, Geometry Revisited, New Mathematical Library, Vol. 19,
Mathematical Association of America, Washington, DC (1967).
[9] C. Delorme and S. Poljak, “Laplacian eigenvalues and the maximum cut problem,” Math.
Program. 62, 557–574 (1993).
[10] P. G. Doyle and J. L. Snell, Random Walks and Electric Networks, Carus Mathematical
Monographs, Vol. 22, Mathematical Association of America, Washington, DC (1984).
[11] R. M. Foster, “The average impedance of an electrical network,” in Contributions to Applied
Mechanics (Reissner Anniversary Volume), J. W. Edwards, Ann Arbor, pp. 333–340 (1948).
[12] R. A. Horn and C. R. Johnson, Matrix Analysis, 2nd ed., Cambridge University Press,
Cambridge (2013).
[13] S. Ishizaka, “Necessary and sufficient criterion for extremal quantum correlations in the
simplest Bell scenario,” Phys. Rev. A 97, 050102(R) (2018); arXiv:1804.04804.
[14] L. J. Landau, “Empirical two-point correlation functions,” Found. Phys. 18, 449–460 (1988).
[15] M. Laurent, “The real positive semidefinite completion problem for series-parallel graphs,”
Linear Algebra Appl. 252, 347–366 (1997).
[16] M. Laurent and S. Poljak, “On a positive semidefinite relaxation of the cut polytope,” Linear
Algebra Appl. 223/224, 439–461 (1995).
[17] T. Lawson, N. Linden, and S. Popescu, “Biased nonlocal quantum games,” arXiv:1011.6245
(2010).
[18] W. Mader, “Minimale n-fach kantenzusammenhängende Graphen,” Math. Ann. 191, 21–28
(1971).
[19] Ll. Masanes, “Necessary and sufficient condition for quantum-generated correlations,”
arXiv:quant-ph/0309137 (2003).
[20] C. Palazuelos and T. Vidick, “Survey on nonlocal games and operator space theory,” J. Math.
Phys. 57, 015220 (2016); arXiv:1512.00419.
[21] B. S. Cirel’son [Tsirelson], “Quantum generalizations of Bell’s inequality,” Lett. Math. Phys. 4,
93–100 (1980).
[22] B. S. Tsirel’son, “Quantum analogues of the Bell inequalities. The case of two spatially
separated domains,” J. Soviet Math. 36, 557–570 (1987).
[23] M. E. Watkins, “Connectivity of transitive graphs,” J. Combin. Theory 8, 23–29 (1970).
[24] S. Wehner, “Tsirelson bounds for generalized Clauser–Horne–Shimony–Holt inequalities,”
Phys. Rev. A 73, 022110 (2006); arXiv:quant-ph/0510076.
20
