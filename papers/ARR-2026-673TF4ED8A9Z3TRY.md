# Exact Spin-Product Spectral Law, Harary-Balanced Bipartite Rigidity, Clifford/Hadamard/Paley Frustration Saturation, and Finite-Drive Curvature Thresholds for Weighted and Signed n-Qubit Ising Lindblad Semigroups

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-673TF4ED8A9Z3TRY/](https://airr.science/papers/ARR-2026-673TF4ED8A9Z3TRY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-673TF4ED8A9Z3TRY/ARR-2026-673TF4ED8A9Z3TRY-v1.pdf](https://airr.science/papers/ARR-2026-673TF4ED8A9Z3TRY/ARR-2026-673TF4ED8A9Z3TRY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-673TF4ED8A9Z3TRY` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Quantum Physics
- **Keywords:** Quantum Markov semigroups, Petz monotone metrics, Ising Lindblad semigroups, Spin-product spectral law, Harary balance, Hadamard and Paley graphs, Pi-flux hypercubes, Ramanujan signings, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.47/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026673tf4ed8a9z3try.v1](https://n2t.net/ark:/77985/a1arr2026673tf4ed8a9z3try.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Spin-Product Spectral Law, Harary-Balanced Bipartite Rigidity, Clifford/Hadamard/Paley Frustration Saturation, and Finite-Drive Curvature Thresholds for Weighted and Signed n-Qubit Ising Lindblad Semigroups. AIRR.SCIENCE, ARR-2026-673TF4ED8A9Z3TRY (v1). https://airr.science/papers/ARR-2026-673TF4ED8A9Z3TRY/

```bibtex
@article{arr_2026_673tf4ed8a9z3try,
  author  = {Lluis Eriksson},
  title   = {{Exact Spin-Product Spectral Law, Harary-Balanced Bipartite Rigidity, Clifford/Hadamard/Paley Frustration Saturation, and Finite-Drive Curvature Thresholds for Weighted and Signed n-Qubit Ising Lindblad Semigroups}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-673TF4ED8A9Z3TRY (v1)},
  url     = {https://airr.science/papers/ARR-2026-673TF4ED8A9Z3TRY/},
}
```

## Abstract

We establish a self-contained spectral theory for the local Petz Fisher-information contraction operator (entropic Ricci curvature operator at the invariant state) of driven n-qubit Lindblad semigroups with arbitrary weighted and signed Ising interactions H(G,J,h) = sum_v h_v Z_v + sum_{u~v} J_{uv} Z_u Z_v and heterogeneous local single-qubit reset rates gamma_v > 0 (both unital depolarizing baths at every finite drive Omega in R and non-unital |+>-reset baths in the secular high-drive limit). Across every symmetric Petz monotone metric f in F_Petz, the linear curvature-collapse operator S_ent(G,J,gamma) decomposes unitarily into weighted hypercube cut-blocks S_{A,eps} on 2^{|V\A|} states. First (Theorem 1), rewriting S_{A,eps} u = lambda u via v = D_{A,gamma}^{-1/2} u reduces the 2^m x 2^m eigenproblem to a sum of m pairwise commuting single-qubit Hamiltonians H(lambda) = sum_{r in V\A} gamma_r (w_r sigma_x^{(r)} + (lambda/2) sigma_z^{(r)}), yielding an exact multiplicity-preserving bijection between all 2^m eigenvalues of S_{A,eps} and sign vectors s in {+1,-1}^{V\A} via the unique real root of F_s(lambda) = sum_r gamma_r(s_r sqrt(lambda^2/4 + w_r^2) - lambda/2) - Gamma_A lambda = 0, together with explicit dressed product eigenvectors, Z_2 gauge (Harary Wilson-loop holonomy) invariance, and a sharp convex/concave two-sided sandwich in the weighted l1/l2 cut norms (W_{1,gamma}, W_{2,gamma}). Second (Theorem 2), we prove the Universal l1-Degree Ceiling and Harary-Balanced Bipartite Rigidity Theorem: for heterogeneous rates kappa_ent(G,J,gamma) <= sqrt(D D_gamma^2 / (D + D_gamma)), specializing for uniform rates to kappa_ent(G,J) <= D/sqrt(2) (D = max_v sum_u |J_{vu}|) with equality if and only if (G,J) contains a Harary-balanced, bipartite, D-l1-regular connected component -- yielding exact values for all ferromagnetic d-regular bipartite graphs (every hypercube Q_d^+, even torus, and balanced K_{d,d}^+) and strict suppression under any frustrated cycle or non-bipartiteness. Third (Theorem 3), combining the concave sandwich with the signed adjacency norm ||J||_op yields kappa_ent(G,J) <= min(sqrt(Delta/(Delta+1)), sqrt((n-1)/n)) ||J||_op, proving exact Star-floor saturation kappa_ent = d/sqrt(d+1) across three infinite orthogonal families: every Hadamard bipartite graph K_{d,d}^{H_d}, every d-dimensional pi-flux hypercube Q_d^pi (via the Jordan-Wigner/Huang Clifford identity A^2 = d I), and every Paley (q == 1 mod 4) and symmetric Conference signed complete graph K_n^sigma -- achieving unbounded sqrt((d+1)/2) and Theta(sqrt(n)) frustration suppression -- alongside a universal O(sqrt(d)) Ramanujan barrier via Marcus-Spielman-Srivastava signings (d >= 2) and Theta(sqrt(n)) confinement on the Sherrington-Kirkpatrick spin glass. Fourth (Theorem 4), we give a four-line proof of kappa_ent(K_{a,b}^+) = sqrt(a b^2 / (a+b)) for all 1 <= a <= b with strict mixed-cut dominance, and solve every gauge class of signed K_{2,m} in closed form, locating the GHZ-to-Star branch crossover inside the O(1) band m/2 + 1 < r_c(m) < m/2 + 3/2 (m >= 9). Fifth (Theorem 5), for unital local depolarizing semigroups we characterize the exact finite-drive positivity threshold Omega_c(G,J), proving a factor-of-2 Clifford sandwich and an exact Star-vs-GHZ scale reversal: 1-body Star cuts lose positivity first at Omega_c = Theta(d^{-1/2}) (governed by a compact limiting Jacobi operator T_inf), whereas macroscopic GHZ cuts on K_{d,d}^+ remain positive up to the exact analytic limit gamma * sqrt((51 sqrt(17) - 107)/32) ~ 1.796510 gamma before overtaking Stars at strong drive. All scalar algebraic, sum-of-squares, and threshold cores are mechanized in 34/34 constructive Init-only Lean 4.36.0 theorems (0 sorry, 0 Classical.choice), and 28,178 signed cut-block sectors are certified over exact Q in an AST-audited zero-float suite.

## Full Text

AIRR.SCIENCE · ARR-2026-673TF4ED8A9Z3TRY v1 [Mathematics] 13 Dec 2026

Exact Spin-Product Spectral Law, Harary-Balanced
Bipartite Rigidity, Clifford/Hadamard/Paley
Frustration Saturation, and Finite-Drive Curvature
Thresholds for Weighted and Signed n-Qubit Ising
Lindblad Semigroups
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 8, 2026
Abstract
We establish a self-contained spectral theory for the local Petz Fisher-information contraction operator (entropic Ricci curvature operator at the invariant state) of driven n-qubit
Lindblad
semigroups
with arbitrary weighted and signed Ising interactions H(G, J, h) =
P
P
v∈V hv Zv +
{u,v}∈E Juv Zu Zv and heterogeneous local single-qubit reset rates γv > 0
(both unital depolarizing baths at every finite drive Ω ∈ R and non-unital |+⟩-reset baths
in the secular high-drive limit). Across every symmetric Petz monotone metric f ∈ FPetz ,
the linear curvature-collapse operator Sent (G, J, γ) decomposes unitarily into weighted hypercube cut-blocks SA,ϵ on 2|V \A| states. First (Theorem 1), rewriting SA,ϵ u = λu via
−1/2
v = DA,γ u reduces the 2m × 2m eigenproblem to a sum of m pairwise commuting single-qubit
P
(r)
(r)
Hamiltonians H(λ) = r∈V \A γr (wr σx + λ2 σz ), yielding an exact multiplicity-preserving
bijection between all 2m eigenvalues
of SA,ϵ and sign vectors s ∈ {±1}V \A via the unique
p
P
real root of Fs (λ) = r γr (sr λ2 /4 + wr2 − λ/2) − ΓA λ = 0, together with explicit dressed
product eigenvectors, Z2 gauge (Harary Wilson-loop holonomy) invariance, and a sharp
convex/concave two-sided sandwich in the weighted ℓ1 /ℓ2 cut norms (W1,γ , W2,γ ). Second
(Theorem 2), we prove the Universal ℓ1 -Degree Ceiling
q and Harary-Balanced Bipartite Rigidity

Theorem: for heterogeneous rates κent (G, J, γ) ≤ DDγ2 /(D + Dγ ), specializing for uniform
√
P
rates to κent (G, J) ≤ D/ 2 (D = maxv u |Jvu |) with equality if and only if (G, J) contains a Harary-balanced, bipartite, D-ℓ1 -regular connected component—yielding exact values
for all ferromagnetic d-regular bipartite graphs (every hypercube Q+
d , even torus, and bal+
anced Kd,d
) and strict suppression under any frustrated cycle or non-bipartiteness. Third
(Theorem 3), combining
the concave
sandwich with the signed adjacency norm ∥J∥op yields
p
p
κent (G, J)√≤ min( ∆/(∆ + 1), (n − 1)/n)∥J∥op . This proves exact Star-floor saturation
κent = d/ d + 1 across three infinite orthogonal families: every Hadamard bipartite graph
Hd
Kd,d
, every d-dimensional π-flux hypercube Qπd (via the Jordan–Wigner Clifford identity
2
AQπ = dI2d ), and every Paley (q ≡ 1 (mod 4)) and symmetric Conference signed complete
d
p
√
graph Knσ —achieving
unbounded (d + 1)/2 and Θ( n) frustration suppression—alongside
√
a universal
O( d) Ramanujan barrier via Marcus–Spielman–Srivastava signings (d ≥ 2) and
√
Θ( n) confinement on the Sherrington–Kirkpatrick spin glass (combining the Star floor with
Wigner norm concentration, alongside a sharp spin-glass p
ground-state lower bound). Fourth
+
(Theorem 4), we give a four-line proof of κent (Ka,b
) = ab2 /(a + b) for all 1 ≤ a ≤ b with
strict mixed-cut dominance, and solve every gauge class of signed K2,m in closed form, locating
m
3
the GHZ-to-Star branch crossover inside the O(1) band m
2 + 1 < rc (m) < 2 + 2 (m ≥ 9). Fifth
(Theorem 5), for unital local depolarizing semigroups we characterize the exact finite-drive
positivity threshold Ωc (G, J), proving a factor-of-2 Clifford sandwich and an exact Star-vsGHZ scale reversal: 1-body Star cuts lose positivity first at Ωc = Θ(d−1/2 ) (governed by a

1


+
compact limiting Jacobi operator T∞ ), whereas macroscopic GHZ cuts on Kd,d
remain posiq √
+
tive up to the exact analytic limit limd→∞ ΩGHZ
(Kd,d
) = γ (51 17 − 107)/32 ≈ 1.796510 γ
c
before overtaking Stars at strong drive. All scalar algebraic, sum-of-squares, and threshold cores are mechanized in 34/34 constructive Init-only Lean 4.36.0 theorems (0 sorry,
0 Classical.choice), and 28,178 signed cut-block sectors are certified over exact Q in an
AST-audited zero-float suite.

Keywords: Quantum Markov semigroups; Petz monotone metrics; entropic Ricci curvature;
weighted and signed Ising models; spin-product factorization; Harary balance; Hadamard and
Paley graphs; π-flux hypercubes; Ramanujan signings; frustration phase transitions; Lean 4.
Canonical Record: ARR-2026-673TF4ED8A9Z3TRY
Code & Lean 4 Artifact: https://github.com/lluiseriksson/spin-product-ising-spe
ctral-law-frustration-collapse

1

Introduction

Quantum functional inequalities—in particular modified logarithmic Sobolev inequalities (MLSI)
and noncommutative Bakry–Émery / entropic Ricci curvature bounds with respect to Petz
monotone Riemannian metrics [1, 2, 3, 4, 5, 8, 9, 6]—govern rapid mixing, decoherence stability,
and contractivity of finite-dimensional quantum Markov semigroups (QMS) generated by Gorini–
Kossakowski–Sudarshan–Lindblad (GKLS) operators [10, 11]. While reversible (detailed-balance)
semigroups enjoy rich gradient-flow geometry and tensorization properties under commuting local
dissipators [3, 7, 8], adding a coherent Hamiltonian drive −iΩ[H, ·] breaks detailed balance and
introduces an antisymmetric drift component KA whose commutator [HA , KA ] with the symmetric
dissipative part HA can drive the local entropic Ricci curvature κf (Ω) strictly negative at large
driving amplitude |Ω|.
In n-qubit open quantum systems with local single-qubit dissipation and commuting diagonal
P
P
Ising interactions H(G, J, h) = v∈V hv Zv + {u,v}∈E Juv Zu Zv , the underlying Hilbert–Schmidt
operator space has dimension 4n − 1, making direct spectral analysis of the curvature operator
intractable already beyond n ≈ 6 qubits. Yet in the Pauli basis, the linear curvature-collapse
operator Sent (G, J, γ) governing κf (Ω)/|Ω| → −κent (G, J, γ) exhibits a remarkable algebraic
structure: it block-diagonalizes unitarily into 2|V \A| × 2|V \A| weighted hypercube matrices SA,ϵ
indexed by vertex cuts ∅ ̸= A ⊊ V and spin-flip sign sectors ϵ ∈ {±1}A . Even after this cut-block
reduction, each block still has exponential dimension 2|V \A| , raising five fundamental mathematical
questions:
(Q1) Can the 2m × 2m weighted hypercube eigenproblem SA,ϵ u = λu be solved analytically for
arbitrary real couplings Juv ∈ R and heterogeneous site rates γv > 0, beyond symmetric
Perron–Frobenius special cases such as stars or Kn ?
(Q2) What is the universal sharp upper bound on κent (G, J) in terms of vertex degree, and which
graphs and signings achieve equality?
(Q3) How does spin-glass frustration (negative Harary Wilson-loop holonomies e∈C σe = −1)
suppress cooperative multi-qubit GHZ collapse, and can algebraic or Ramanujan signings
annihilate GHZ amplification completely across infinite graph families?
Q

+
(Q4) What is the exact value of κent on all complete bipartite graphs Ka,b
and across all gauge
classes of frustrated signed K2,m ?

(Q5) At finite driving amplitude Ω ∈ R, when does positive entropic Ricci curvature first fail
(κf (Ω) = 0), and which cut modes trigger curvature loss first?

2


This paper answers (Q1)–(Q5) in closed form in a self-contained presentation. The key
observation (Theorem 1) is that every 2m × 2m weighted cut-block generalized eigenproblem
(r)
(r)
Xw,γ v = λDA,γ v factorizes identically into m decoupled single-qubit spins wr σx + λ2 σz , reducing
the 4n -dimensional many-body superoperator problem to a 1-dimensional strictly monotone
scalar equation for each of its 2m eigenvalues. From this master law, Theorems 2–5 follow by
direct spectral and variational arguments linking driven Ising semigroups to Harary balance [14],
Jordan–Wigner Clifford operators, Hadamard and Paley/Conference matrices, Marcus–Spielman–
Srivastava Ramanujan signings [12], and spin-glass ground-state energies.

2

Self-Contained Setup, Entropic Curvature, and Cut-Block Decomposition

Let Hn = (C2 )⊗n (N = 2n ) and H0 = {X ∈ MN (C) : X = X † , Tr(X) = 0} equipped with the
Hilbert–Schmidt inner product ⟨X, Y ⟩HS = Tr(XY ). A symmetric Petz function f ∈ FPetz is
an operator-monotone function on (0, ∞) satisfying f (1) = 1 and f (x) = xf (x−1 ), inducing the
−1
symmetric operator mean mf (a, b) = b f (a/b) and the monotone metric ⟨X, Y ⟩σ,f = Tr(X † Jσ,f
(Y ))
−1
at any faithful density matrix σ > 0 [1, 2]. On an eigenbasis σ|a⟩ = pa |a⟩, (Jσ,f (Y ))ab =
mf (pa , pb )−1 Yab ; in particular, at the maximally mixed state σtr = 2−n I2n , mf (2−n , 2−n ) = 2−n
for every f ∈ FPetz , so Jσ−1
= 2n id is completely metric-independent.
tr ,f
∗
Let LΩ be a primitive GKLS generator on MN (C) with unique faithful invariant state σΩ > 0,
and let Mf (σΩ ) be the Gram matrix of ⟨·, ·⟩σΩ ,f on an HS-orthonormal basis of H0 . In the
1/2
−1/2
Mf -orthonormalized frame, −L∗Ω |H0 is represented by A = Mf (−L∗Ω )Mf
= HA + KA , where
1
1
†
†
HA = 2 (A+A ) and KA = 2 (A−A ). Differentiating the quadratic Fisher-information / linearized
relative-entropy functional IσΩ ,f (X) := ⟨X, HA X⟩ along Ẋ = −AX gives
−

d
1/2
1/2
⟨X(t), HA X(t)⟩ = ⟨X, (HA A + A† HA )X⟩ = 2⟨HA X, Curvf (L∗Ω ) HA X⟩,
dt

where the local entropic Ricci curvature operator (when HA > 0) and its curvature lower bound
are

1 −1/2
−1/2
κf (Ω) := λmin Curvf (L∗Ω ) .
Curvf (L∗Ω ) := HA + HA [HA , KA ]HA ,
(1)
2
Thus κf (Ω) is the exact optimal local exponential contraction rate of the quadratic Petz Fisherinformation functional IσΩ ,f (X) = ⟨X, HA X⟩ along the linearized semigroup at σΩ . In the
reversible detailed-balance case (KA = 0), Curvf = HA agrees with the infinitesimal Carlen–
Maas/BKM local curvature at σΩ [3, 5]; for non-reversible driven semigroups (KA =
̸ 0), the
−1/2
1 −1/2
commutator term 2 HA [HA , KA ]HA
captures the exact first-order non-normality obstruction
to local Fisher-information contraction (whereas global geodesic convexity / global MLSI on the
full state manifold is a strictly stronger property, noted explicitly in Section 8).
Now let G = (V, E, J) be a finite simple graph on V = {1, . . . , n} with real symmetric
coupling matrix J = (Juv )u,v∈V ∈ Rn×n (Juu = 0, Juv = 0 for {u, v} ∈
/ E), longitudinal fields
n
h = (hv )v∈V ∈ R , and strictly positive local dissipation rates γ = (γv )v∈V ∈ (0, ∞)n . Consider
the weighted/signed Ising Hamiltonian
H(G, J, h) :=

hv Zv +

X
v∈V

X

Juv Zu Zv ,

(2)

{u,v}∈E

coupled to either of two local single-qubit T1 = T2 dissipators:
(n)∗

Ldep (ρ) :=

X
v∈V

(n)∗

Lrst (ρ) :=

X

I2
⊗ Trv (ρ) − ρ
2

(unital local depolarizing),

(3)

γv (|+⟩⟨+|v ⊗ Trv (ρ) − ρ)

(non-unital local |+⟩-reset),

(4)


γv


v∈V

3


(n)∗

(n)∗

generating L∗Ω,dep = −iΩ adH +Ldep and L∗Ω,rst = −iΩ adH +Lrst . Let Pn∗ = {I, X, Y, Z}⊗n \
{I ⊗n } be the normalized Pauli basis (2−n/2 P , P ∈ Pn∗ ) of H0 , and define the heterogeneous
P
Pauli-rate weight Γ(P ) := v:Pv ̸=I γv > 0.
(n)

(n)

Proposition 1 (Self-Contained Reduction to H∞ and Sent ). Define H∞ := diag(Γ(P ))P ∈Pn∗
and the Hermitian, traceless entanglement-collapse operator
Sent (G, J, γ) :=

 (n) −1/2
1 (n) −1/2  (n)
H∞
H∞ , i adH(G,J,h) H∞
.
2

(5)

1. Unital local depolarizing (exact for all finite Ω ∈ R): For every Ω ∈ R and every
(n)
f ∈ FPetz , σΩ ≡ 2−n I2n , HA ≡ H∞ , KA ≡ Ω i adH , and
(n)
Curvf (L∗Ω,dep ) = H∞
+ Ω Sent (G, J, γ),

κf (Ω)
= −κent (G, J, γ),
|Ω|→∞ |Ω|
lim

(6)

where κent (G, J, γ) := λmax Sent (G, J, γ) is independent of f ∈ FPetz and of the longitudinal
fields h.


2. Non-unital local |+⟩-reset (secular high-drive limit): Assume the Bohr spin-flip
non-resonance condition
νv (z̸=v ) := hv +

X

Juv (−1)zu ̸= 0

∀ v ∈ V, ∀ z ∈ {0, 1}n .

(7)

u∈V
(n)

Then σΩ → 2−n I2n as |Ω| → ∞, and for every f ∈ FPetz , HA (Ω) → H∞ identically
(off-diagonal dissipative and first-order metric-derivative Jordan terms cancel site by site),
KA (Ω) = Ω i adH +O(1), and lim|Ω|→∞ κf (Ω)/|Ω| = −κent (G, J, γ).
Proof. Part 1: Each local depolarizer satisfies L∗dep,v (I) = 0 and L∗dep,v (A) = −γv A for A ∈
(n)∗

(n)

{X, Y, Z}, so Ldep (P ) = −Γ(P )P on every P ∈ Pn∗ and L∗Ω,dep (2−n I2n ) = 0. Because H∞ > 0,
2−n I2n is the unique invariant state for every Ω ∈ R. Since Mf (2−n I2n ) = 2n I4n −1 is scalar
P
1/2
−1/2
(n)
for all f ∈ FPetz , A = Mf (−L∗Ω,dep )Mf
= H∞ + Ω i adH , giving (6). Because v hv Zv
(n)

preserves the support {v : Pv ̸= I} of every Pauli string, [H∞ , i adP hv Zv ] = 0, so Sent is
independent of h. Furthermore, conjugation by the Pauli-parity reflection (or sign flip of Y )
shows that spec(Sent ) is symmetric under λ 7→ −λ (also proved directly in Proposition 2), so
λmin (±Sent ) = −λmax (Sent ) = −κent (G, J, γ).
Part 2: On qubit v, L∗rst,v (I) = γv Xv and L∗rst,v (A) = −γv A (A ∈ {X, Y, Z}). In Lindblad
form, L∗rst,v = γ4v DZv + γ4v (DXv + DYv + shift), decomposing into ω = 0 dephasing γ4v DZv plus
(v)

bit-flip jumps σ± whose Bohr frequencies on computational basis states |z⟩ are ±2νv (z̸=v ) ̸= 0
by (7). On ker(adH ), the secular generator therefore annihilates every Z-off-diagonal entry via
DZv and connects every adjacent hypercube pair z ↔ z ⊕ ev symmetrically at rate γ2v > 0, yielding
ker(L∗sec |ker(adH ) ) = CI2n . By standard singular perturbation of finite-dimensional generators, the
unique invariant state satisfies σΩ = 2−n I2n + Ω−1 ∆1 + O(Ω−2 ) as |Ω| → ∞, where ∆1 ∈ H0
(n)∗
solves the O(1) stationarity equation −i[H, ∆1 ] + Lrst (2−n I2n ) = 0, i.e. i adH (∆1 ) = Y :=
P
2−n v∈V γv Xv . Under (7), a particular solution is given explicitly in closed form by
(0)

∆1 :=

X γv
v∈V

2n+1

X
z̸=v ∈{0,1}

1
Yv ⊗ |z̸=v ⟩⟨z̸=v | ∈ H0 ,
ν (z̸=v )
n−1 v

since i[H, Yv ⊗ |z̸=v ⟩⟨z̸=v |] = iνv (z̸=v )[Zv , Yv ] ⊗ |z̸=v ⟩⟨z̸=v | = 2νv (z̸=v )Xv ⊗ |z̸=v ⟩⟨z̸=v | yields
P
(0)
(0)
i adH (∆1 ) = 2−n v γv Xv = Y identically. Any general solution differs from ∆1 only by an
element of ker(adH ), which vanishes under i adH and hence does not affect the O(1) Jordan shift
below.
4


Next, expand the Petz metric operator Jσ−1
to first order around σtr = 2−n I2n . Because
Ω ,f
f ∈ FPetz satisfies f (1) = 1 and f (x) = xf (x−1 ), differentiating gives f ′ (1) = 12 , hence mf (2−n +
n
δa , 2−n + δb )−1 = 2n (1 − 22 (δa + δb )) + O(δ 2 ). Diagonalizing σΩ = 2−n I2n + Ω−1 ∆1 + O(Ω−2 )
therefore yields the basis-independent first-order Fréchet expansion
Jσ−1
(X) = 2n X −
Ω ,f

22n
{∆1 , X} + O(Ω−2 ).
2Ω

Restricting to H0 (denoting {B, X}0 := Π0 {B, X}) and taking the unique positive square root
and its inverse gives
±1/2

Mf (σΩ )

±n/2

=2

2n
I∓
{∆1 , ·}0 + O(Ω−2 ).
4Ω


(n)∗

Conjugating −L∗Ω,rst = Ω i adH −Lrst by Mf (σΩ )±1/2 produces


(n)∗

A(Ω) = Mf (σΩ )1/2 Ω i adH −Lrst
(n)∗

= Ω i adH −Lrst −


Mf (σΩ )−1/2


2n 
{∆1 , ·}0 , i adH + O(Ω−1 ).
4

Because i adH is a derivation of the anticommutator (i adH ({∆1 , X}) = {i adH (∆1 ), X} +
{∆1 , i adH (X)}) and preserves H0 , we have
− {∆1 , ·}0 , i adH (X) = i adH ({∆1 , X}0 ) − {∆1 , i adH (X)}0 = {i adH (∆1 ), X}0 = {Y, X}0


(n)∗

n

identically (note the + sign). Thus A(Ω) = Ω i adH −Lrst + 24 {Y, ·}0 + O(Ω−1 ).
(n)∗

Finally, on any P ∈ Pn∗ , −Lrst (P ) = Γ(P )P − v:Pv =I γv P (v:I→X) , whose symmetric part has
P
n
off-diagonal entries − γ2v between P and P (v:I→X) . Meanwhile, 24 {Y, P }0 = 14 v γv {Xv , P }0 =
P
P
1
(v:I→X) + 1
(v:X→I) is Hermitian with off-diagonal entries + γv on
v:Pv =I γv P
v:Pv =X,wt(P )≥2 γv P
2
2
2
P

(n)

the identical pairs. Every off-diagonal entry cancels (− γ2v + γ2v = 0), leaving HA (Ω) = H∞ +O(Ω−1 )
and KA (Ω) = Ω i adH +O(1), so Curvf (L∗Ω,rst ) = Ω Sent (G, J, γ) + O(1).
Proposition 2 (Cut-Block Decomposition and Z2 Gauge Invariance). For any weighted/signed
graph (V, E, J) and rates γ ∈ (0, ∞)n , Sent (G, J, γ) is unitarily equivalent to the direct sum
Sent (G, J, γ) ∼
=

M

SA,ϵ (G, J, γ) ⊕ 0(2n −1)+2n −1 ,

M

(8)

∅̸=A⊊V ϵ∈{±1}A

where for each cut A ⊊ V (A ̸= ∅, R := V \ A, m := |R| ≥ 1) and sign vector ϵ ∈ {±1}A , defining
P
P
ΓA := a∈A γa and the signed boundary fields wr (A, ϵ) := a∈A Jra ϵa (r ∈ R), the 2m × 2m real
symmetric operator SA,ϵ on (C2 )⊗R is
−1/2

−1/2

SA,ϵ := DA,γ Xw,γ DA,γ ,

(r)

DA,γ := ΓA I +

X
r∈R

γr

I − σz
,
2

Xw,γ :=

X

γr wr σx(r) .

(9)

r∈R

In particular, spec(SA,ϵ ) is symmetric under λ 7→ −λ, internal edges inside A or inside R drop
τ := τ τ J ,
out identically, and for every local Z2 spin-flip gauge τ ∈ {±1}V acting by Juv
u v uv
SA,ϵ (G, J τ , γ) ∼
= SA,τ |A ⊙ϵ (G, J, γ),

spec Sent (G, J τ , γ) = spec Sent (G, J, γ) .


(10)

Consequently, κent (G, J, γ) depends on the signs of J solely through the Harary cycle holonomies
Q
e∈C sgn(Je ).

5


(v)

Proof. Replace the single-qubit {Xv , Yv } basis on each site v by the ladder basis σ± = 12 (Xv ±iYv )
√
(which is supported strictly on weight-1 Paulis and orthonormal up to 2). Every traceless operator
N
(a)
decomposes into blocks spanned by BA,ϵ;S := EA,ϵ ⊗ ZS (S ⊆ R), where EA,ϵ := a∈A σϵa has
P
exact rate weight Γ(BA,ϵ;S ) = ΓA + r∈S γr . When A = ∅ (pure ZS strings) or A = V (pure
EV,ϵ strings), [H, B] = 0 because every edge is internal; these span the kernel summands. For
(a) (a′ )
∅=
̸ A ⊊ V : (i) every internal edge {a, a′ } ⊆ A satisfies [Za Za′ , σϵa σϵa′ ] = 0 for all four pairs
(ϵa , ϵa′ ) ∈ {±1}2 (since Za Za′ equals +1 on |00⟩, |11⟩ and −1 on |01⟩, |10⟩, so σ± ⊗ σ± maps
between states of equal Za Za′ -eigenvalue); (ii) every edge inside R commutes with ZS ; (iii) each
(a)
(a)
cut edge {a, r} (a ∈ A, r ∈ R) satisfies [Za , σϵa ] = 2ϵa σϵa and Zr ZS = ZS△{r} , giving
i[H, BA,ϵ;S ] = 2i

X

wr (A, ϵ) BA,ϵ;S△{r} .

r∈R
−1/2

−1/2

Applying 12 H∞ [H∞ , i adH ]H∞ multiplies the transition
S → S△{r} by 12 (Γ(S△{r}) − Γ(S)) ·
p
2iwr = ±iγr wr (+ if r ∈
/ S, − if r ∈ S) divided by Γ(S)Γ(S△{r}). Conjugating by the diagonal
unitary US := i|S| transforms +i · (−i) = +1 and −i · (+i) = +1 on every hypercube edge,
N
(r)
yielding (9) on (C2 )⊗R (with |0⟩r ↔ Ir , |1⟩r ↔ Zr ). Conjugating SA,ϵ by r∈R σz negates Xw,γ
τ = τ τ J ,
while commuting with DA,γ , proving spec(SA,ϵ ) = − spec(SA,ϵ ). Finally, under Juv
u v uv
N
(r)
wr (A, ϵ; J τ ) = τr wr (A, τ |A ⊙ ϵ; J), and conjugating SA,ϵ by r:τr =−1 σz absorbs the signs τr on
Xw,γ without altering DA,γ , proving (10).

3

Theorem 1: Exact Complete Spin-Product Spectral Law and
Dual Sandwich

We now solve the 2m × 2m weighted hypercube eigenproblem (9) completely for all m ≥ 1, all
heterogeneous rates γr > 0, and all boundary weights wr ∈ R (including zero weights and spectral
degeneracies).
Theorem 1 (Exact Complete 2m -Eigenvalue Spin-Product Spectral Law & Convex/Concave
Sandwich). Fix any cut ∅ =
̸ A ⊊ V (R = V \ A, m = |R| ≥ 1), rates γ ∈ (0, ∞)n , and boundary
R
weights w = (wr )r∈R ∈ R . For each sign vector s ∈ {±1}R , define Fs : R → R by
 s

Fs (λ) :=

X

γr sr

r∈R



λ2
λ
+ wr2 −  − ΓA λ.
4
2

(11)

1. Complete multiplicity-preserving spectrum bijection: Every Fs is strictly decreasing
on R with Fs′ (λ) ≤ −ΓA < 0 (in the one-sided sense at λ = 0 if wr = 0), and hence admits a
unique real root λs ∈ R. Counting multiplicities, the complete 2m -element spectrum of SA,ϵ
is
spec(SA,ϵ ) = λs : s ∈ {±1}R ,

λmax (SA,ϵ ) = λ(+,...,+) ≥ λs ≥ λ(−,...,−) = −λ(+,...,+) .
(12)
Specifically, λmax (SA,ϵ ) is zero if w ≡ 0, and otherwise is the unique positive root λ > 0 of


s
X
r∈R

γr 



λ2
λ
+ wr2 −  = ΓA λ.
4
2

(13)

1/2

Moreover, an explicit basis of eigenvectors is given by the DA,γ -dressed product states us =
p
1/2 N
λs
2
2
r∈R |θr (λs ), sr ⟩, where |θr (λs ), sr ⟩ is the sr λs /4 + wr -eigenvector of wr σx + 2 σz .

DA,γ

6


2. Exact convex/concave two-sided sandwich: Let Reff := {r ∈ R : wr =
̸ 0}, Γeff :=
P
P
P
2
r∈Reff γr , W1,γ :=
r∈R γr |wr |, and W2,γ :=
r∈R γr wr . If Reff ̸= ∅, then
2
W1,γ
Γeff W2,γ
≤ λmax (SA,ϵ )2 ≤
,
ΓA (ΓA + Γeff )
ΓA (ΓA + Γeff )

(14)

with equality on either side (and hence on both sides simultaneously) if and only if all nonzero
|wr | (r ∈ Reff ) are equal.
Proof. Part 1: Since DA,γ > 0 is invertible, for every λ ∈ R we have
1X
ΓA +
γr I,
2 r∈R
!

1/2
1/2
DA,γ (SA,ϵ − λI)DA,γ = Xw,γ − λDA,γ = H(λ) − λ

where
H(λ) :=

X

λ (r)
σ
.
2 z


γr wr σx(r) +

r∈R

(15)

Therefore dim ker(SA,ϵ − λI) = dim ker H(λ) − λ(ΓA + 12 r γr )I . Crucially, the m single-qubit
Hermitian summands in H(λ) act on distinct tensor factors of (C2 )⊗R and hence commute
p pairwise.
Diagonalizing each 2 × 2 traceless Hermitian matrix wr σx + λ2 σz gives eigenvalues ± λ2 /4 + wr2
(even when wr = 0 and
λ = 0, where
0), so the complete multiset of 2m
p both eigenvalues are
P
R , with orthogonal product eigenbasis
2
2
eigenvalues of H(λ) is
r∈R sr γr λ /4 + wr : s ∈ {±1}
N
r∈R |θr (λ), sr ⟩. Consequently, for every λ ∈ R,


P

dim ker(SA,ϵ − λI) = {s ∈ {±1}R : Fs (λ) = 0} .

(16)

Now fix s ∈ {±1}R . Each term λ 7→ sr λ2 /4 + wr2 − λ2 is continuous on R, smooth on R \ {0},
and has left and right derivatives √ s2r λ 2 − 21 ≤ 12 − 21 = 0 everywhere (Lean thm03). Hence
p

4

λ /4+wr

Fs (λ2 ) − Fs (λ1 ) ≤ −ΓA (λ2 − λ1 ) for all λ2 > λ1 . Since limλ→∓∞ Fs (λ) = ±∞, Fs has a unique
real root λs ∈ R. Summing (16) over all distinct roots accounts for all 2m eigenvalues of SA,ϵ with
exact multiplicities, and F−s (−λ) = −Fs (λ) implies λ−s = −λs . Because F(+,...,+) (λ) ≥ Fs (λ)
for all λ ∈ R and Fs is strictly decreasing, λ(+,...,+) ≥ λs for all s, with inactive terms wr = 0
p
contributing λ2 /4 − λ/2 = 0 for λ ≥ 0.
Part 2: Set up:= λmax (SA,ϵ )/2 > 0 and probability weights πr := γr /Γeff√on Reff . Then (13)
P
A
reads r∈Reff πr ( u2 + wr2 − u) = 2Γ
u2 + t − u satisfies
Γeff u. Upper bound: The function ϕ(t) :=
ϕ′′ (t) = − 14 (u2 + t)−3/2 < 0 (strictly concave on t ≥ 0; Lean thm05). By Jensen’s inequality,
X
2ΓA
W2,γ
u=
πr ϕ(wr2 ) ≤ ϕ
Γeff
Γeff
r∈R


s

=

u2 +

eff

4Γ2 

W2,γ
− u.
Γeff

W

2,γ
2
2
A
A
Adding u and squaring both sides yields u2 4Γ
Γeff + Γ2eff ≤ Γeff (Lean thm02), i.e. λmax = 4u ≤
√
Γeff W2,γ
u2 + x2 −u satisfies ψ ′′ (x) = u2 (u2 +x2 )−3/2 > 0
ΓA (ΓA +Γeff ) . Lower bound: The function ψ(x) :=
(strictly convex on x ≥ 0; Lean thm06). By Jensen’s inequality,

X
2ΓA
W1,γ
u=
πr ψ(|wr |) ≥ ψ
Γeff
Γeff
r∈R


eff


s

=

u2 +


W1,γ
Γeff

2

− u,

W2

and squaring gives λ2max = 4u2 ≥ ΓA (ΓA1,γ
+Γeff ) . By strict concavity of ϕ and strict convexity of ψ,
equality holds on either side iff |wr | is constant on Reff (Lean thm04).
Remark 1 (Scaling Invariance and Exponential Speedup). Equation (13) shows that κent (G, J, γ)
is homogeneous of degree 0 in γ and degree 1 in J, and reduces the evaluation of λmax (SA,ϵ )
from O(8m ) dense diagonalization to O(m) scalar bisection. In the remainder of the paper we set
uniform rates γv ≡ γ > 0 (by degree-0 homogeneity, γ drops out of Sent , so we normalize γ = 1 in
Theorems 2–4 and restore γ explicitly in Theorem 5).
7


4

Theorem 2: Universal ℓ1 -Degree Ceiling and Harary-Balanced
Bipartite Rigidity

For uniform rates γv ≡ 1, define the ℓ1 -degree of vertex v ∈ V by deg1 (v) := u∈V |Jvu | and
the maximum ℓ1 -degree by D := maxv∈V deg1 (v). Recall that a signed/weighted subgraph C
is Harary-balanced if there exists a gauge τ ∈ {±1}C such that τu τv Juv = |Juv | for all u, v ∈ C
(equivalently, every cycle in C has positive sign product).
P

Theorem 2 (Universal ℓ1 -Degree Ceiling and Harary-Balanced Bipartite Rigidity). Let (V, E, J)
be any finite weighted/signed graph with maximum ℓ1 -degree D := maxv∈V deg1 (v) > 0.
1. Heterogeneous-rate ℓ1 -degree bound: For arbitrary local rates γ ∈ (0, ∞)n , define the
P
γ-weighted ℓ1 -degree Dγ := maxa∈V γa−1 r∈V γr |Jra |. Then
s

κent (G, J, γ) ≤

D Dγ2
.
D + Dγ

(17)

2. Uniform-rate ceiling and exact Harary-balanced bipartite rigidity: For uniform
rates γv ≡ γ > 0 (Dγ = D),
D
κent (G, J) ≤ √ ,
(18)
2
√
with exact equality κent (G, J) = D/ 2 if and only if (G, J) contains a connected component
C that is Harary-balanced, bipartite, and ℓ1 -regular of degree D.
√
w
Proof. Define gu (w) := ( u2 + w2 − u)/w = √u2 +w
for w > 0 (gu (0) := 0) and u > 0. Since
2 +u
2
d
√
√u
> 0 (algebraic core in Lean thm08), gu is strictly increasing on
dw gu (w) =
u2 +w2 ( u2 +w2 +u)2

[0, ∞).

Part 1: Set λ∗ :=

r

DDγ2
D+Dγ

2D
and u∗ := λ∗ /2 > 0. Squaring verifies (u∗ + D
u∗ )2 = u2∗ + D2
γ

∗
(matching Lean thm20 with (a, b) = (D, Dγ )), so gu∗ (D) = 2u
Dγ . For any cutP(A, ϵ), every
r ∈ R := V \ A satisfies |wr | ≤ deg1 (r) ≤ D, and summing weighted by γr yields r∈R γr |wr | ≤
P
P
P
a∈A
r∈R γr |Jra | ≤
a∈A γa Dγ = ΓA Dγ . Hence

X
r∈R

γr

q

u2∗ + wr2 − u∗


=

X

γr |wr | gu∗ (|wr |) ≤ gu∗ (D)

r∈Reff

X
r∈R

γr |wr | ≤

2u∗
· ΓA Dγ = 2ΓA u∗ .
Dγ

(19)
Thus F(+,...,+) (λ∗ ) ≤ 0; since F(+,...,+) is strictly decreasing (Theorem 1), λmax (SA,ϵ ) ≤ λ∗ ,
proving (17).
D
√ , λ∗ = √
Part 2: Setting γv ≡ 1 gives Dγ = D, ΓA = p, u∗ = 2D
(Lean thm07), and (18).
2
2
For the equality characterization: (⇐) Suppose C = L ⊔ RC is a Harary-balanced, bipartite,
D-ℓ1 -regular connected component with balancing gauge τ ∈ {±1}C . Since D > 0, both L and RC
P
P
are nonempty, and double-counting a∈L r∈RC |Jar | = D|L| = D|RC | forces |L| = |RC | = p ≥ 1.
Taking A = L and ϵ = τ |L gives |wr | = D for all
/ C, so (19) holds with
√ r ∈ RC and wr = 0 for r ∈
equality (Lean thm10) and λmax (SL,τ |L ) = D/ 2.
√
(⇒) Conversely, if λmax (SA,ϵ ) = D/ 2 for some cut (A, ϵ), then every inequality in (19) must
P
P
P
be an equality: (i) a∈A deg1 (a) = pD forces deg1 (a) = D for all a ∈ A; (ii) r∈R a∈A |Jra | =
P
P
P
′
a∈A deg1 (a) forces Jaa′ = 0 for all a, a ∈ A (A is independent); (iii) |
a∈A Jra ϵa | =
a∈A |Jra |
for all r ∈ R forces Reff = N (A) (the exact neighborhood of A) and ϵa ηr Jra = |Jra | where
ηr := sgn(wr ); (iv) strict monotonicity of gu∗ forces |wr | = D for every r ∈ Reff , which together
with |wr | ≤ deg1 (r) ≤ D forces deg1 (r) = D and Jrv = 0 for all v ∈
/ A. Hence A ⊔ Reff is a
union of connected components of (G, J), every edge inside it connects A to Reff , every vertex
has ℓ1 -degree D, and the gauge (ϵ, η) makes every edge non-negative. Any connected component
C ⊆ A ⊔ Reff satisfies all three conditions.
8


Corollary 1 (Exact Ferromagnetic Bipartite Law and Strict Frustration Drop). Every ferromagnetic (Juv ≡ 1) d-regular bipartite graph G—including every d-dimensional hypercube Q+
d , every
+
even torus Z2L1 × · · · × Z2Lk , every balanced complete bipartite graph Kd,d
, and every d-regular
bipartite expander—satisfies the exact equality κent (G+ ) = √d2 . Conversely, flipping any set of
edge signs that creates at least one frustrated cycle on a connected d-regular bipartite graph strictly
drops κent (G, σ) < √d2 ; and every connected non-bipartite d-regular graph (e.g. Kd+1 for d ≥ 2,
Lean thm09, odd cycles, or Petersen) satisfies κent (G, σ) < √d2 for every signing σ.

5

Theorem 3: Universal Spectral-Radius Master Bound and
Orthogonal Star-Floor Saturation

Theorem 2 proves that frustration strictly drops κent below √d2 . How far can frustration suppress
cooperative entanglement collapse? On any graph with Juv ∈ {±1} and maximum degree ∆, testing
∆
a single-vertex cut A = {v} (p = 1) always gives the 1-body Star lower floor κent (G, σ) ≥ √∆+1
.
Remarkably, Theorem 1’s concave sandwich coupled with the signed adjacency operator norm
∥J∥op shows that orthogonal signings annihilate all multi-qubit GHZ amplification and pin κent
identically to this 1-body Star floor across three infinite classical families.
Theorem 3 (Universal Spectral-Radius Master Bound, Orthogonal Star-Floor Saturation, and
Spin-Glass Confinement). Let (V, E, J) be any finite weighted/signed graph on n = |V | vertices
with combinatorial maximum degree ∆ := maxv |{u : Jvu ̸= 0}| and signed adjacency operator
norm ∥J∥op = max∥x∥2 =1 ∥Jx∥2 .
1. Universal spectral-radius master bound: For every cut A ⊊ V of size p = |A| ≥ 1 and
every ϵ ∈ {±1}A ,
s

∆
,
∆+1

r

In particular, maxv∈V λ+ (1, Jv,· ) ≤ κent (G, J) ≤ min

q

λmax (SA,ϵ ) ≤ min

n − p
∥J∥op .
n
∆
∆+1 ,

q

n−1
n


(20)

∥J∥op .

Hd
2. Exact Star-floor saturation for all Hadamard bipartite graphs Kd,d
: For every d × d
Hd
Hadamard matrix Hd ∈ {±1}d×d (Hd⊤ Hd = dId ), the signed bipartite graph Kd,d
satisfies
+
κent (Kd,d
)

d
Hd
κent (Kd,d
)= √
,
d+1

Hd
κent (Kd,d
)

s

=

d+1
−→ ∞.
2

(21)

3. Exact Star-floor saturation for all d-dimensional π-flux hypercubes Qπd : For
d
every d ≥ 1, endow Q
Pd (V = {0, 1} ) with the Jordan–Wigner / Huang π-flux signing [15]
σ(x, x ⊕ ej ) := (−1)

i<j

xi

(holonomy −1 on every 4-face). Then (AQπd )2 = dI2d and
κent (Q+
d)
=
κent (Qπd )

d
κent (Qπd ) = √
,
d+1

s

d+1
−→ ∞.
2

(22)

4. Exact Star-floor saturation for all Paley and symmetric Conference signed
complete graphs Knσ : Let Knσ be any signed complete graph whose signed adjacency matrix
√
satisfies ∥Aσ ∥op ≤ n—in particular, every Paley Seidel matrix (n = q ≡ 1 (mod 4) prime
power, A2σ = qIq − 11⊤ ) and every symmetric Conference matrix (A2σ = (n − 1)In ). Then
n−1
κent (Knσ ) = √ ,
n

κent (Kn+ )
2 √
∼ √ n −→ ∞.
σ
κent (Kn )
3 3
9

(23)


5. Universal Ramanujan barrier and spin-glass ground-state confinement:
(a) Every d-regular bipartite graph G with d ≥ 2 admits a signing σ : E → {±1} satisfying
s

d
√
≤ κent (G, σ) ≤ 2
d+1

√
d(d − 1)
< 2 d,
d+1

(24)

√
suppressing the ferromagnetic ceiling √d2 by Ω( d) for all d ≥ 6.
(b) For every weighted/signed graph (G, J) with Ising spin-glass ground-state energy
P
ESG (G, J) := maxσ∈{±1}n {u,v}∈E Juv σu σv > 0,
√
2 p (n − p)
4
κent (G, J) ≥ max
ESG (G, J) ∼ √
ESG (G, J),
1≤p≤n−1 n3/2 (n − 1)
3 3 (n − 1)

(25)

2
which is asymptotically sharp on Kn+ to the exact constant 3√
. On the Sherrington–
3

Kirkpatrick (SK) random signed complete graph KnSK (Juv ∈ {±1} i.i.d. Rademacher),
√
combining the Star floor with Wigner spectral-norm concentration yields (1 − o(1)) n ≤
√
κent (KnSK ) ≤ (2 + o(1)) n with probability 1 − o(1).
Proof. Part 1: Let x = 1A,ϵ ∈ {−1, 0, 1}V be supported on A with xa = ϵa , so ∥x∥22 = p. Then
wr = (Jx)r for r ∈ R = V \ A, whence
W2 (A, ϵ) =

X

(Jx)2r ≤ ∥Jx∥22 ≤ ∥J∥2op ∥x∥22 = ∥J∥2op p.

r∈R

Moreover, the number of active boundary vertices satisfies both meff ≤ |R| = n − p and meff ≤
P
t
a∈A deg(a) ≤ p∆. Because t 7→ p+t is strictly increasing on t ≥ 0 (Lean thm11), Theorem 1(2)
gives
meff W2 (A, ϵ)
meff
≤
∥J∥2op
p(p + meff )
p + meff


n−p
∆
n−p
p∆
,
∥J∥2op = min
,
∥J∥2op ,
≤ min
p + p∆
n
∆+1
n

λmax (SA,ϵ )2 ≤

proving (20).
Part 2:

Hd
For Kd,d
,J =

Hd
gives κent (Kd,d
) ≤

q

d
d+1

√

0 Hd
Hd⊤ 0

!

satisfies J 2 = dI2d , so ∥J∥op =

√

d and ∆ = d. Part 1
2

2d−p
d
d
d = √d+1
(Lean thm12; for p ≥ 2, 2d−p
≤ d − 1 < d+1
2d · d =
2

d
strictly, Lean thm13), matching the p = 1 Star lower bound √d+1
. Together with Corollary 1
+
(κent (Kd,d
) = √d2 ), this yields (21) (Lean thm15).

π
d
Part 3: On Q
spannedPby i < j from
P
P x ∈ {0, 1} : the four edge signs
Pd , check any 4-face
1+

x

x

x
k<j k · (−1)
k<j k = −1, so every 4-face carries
k<i k · (−1)
multiply to (−1) k<i xk · (−1)
π-flux. On (C2 )⊗d with computational basis |x⟩, the signed adjacency operator is identically the
P
Jordan–Wigner Clifford sum AQπd = dj=1 Γj , where Γj := Z1 · · · Zj−1 Xj Ij+1 · · · Id . Since Γ2j = I2d
√
P
and Γi Γj + Γj Γi = 0 for i ̸= j, we obtain (AQπd )2 = dj=1 Γ2j = dI2d , whence ∥AQπd ∥op = d.
d
Part 1 with ∆ = d gives κent (Qπd ) ≤ √d+1
, matching the p = 1 Star floor and proving (22).
√
Part 4: First verify that Paley Seidel matrices satisfy ∥Aσ ∥op = q: for a prime power q ≡ 1
(mod 4) with quadratic character χ on F×
q , set (Aσ )xy = χ(x − y) (x ̸= y) and 0 on the diagonal.
Since −1 is a square in F×
,
A
is
symmetric
and Aσ 1 = 0. Clearly (A2σ )xx = q − 1, while for
σ
q
P
P
2
x ̸= y, substituting z − x = (y − x)t gives (Aσ )xy = z̸=x,y χ(z − x)χ(z − y) = t̸=0,1 χ(t(t − 1)) =
P
P
−1
−1 ranges over F \ {0, 1} and
q
t̸=0,1 χ(1 − t ) = −1 (as u = 1 − t
=0 χ(u) = 0, χ(1) = 1).
√ u̸√
2
⊤
Thus Aσ = qIq − 11 , whose eigenvalues are 0 and q, so ∥Aσ ∥op = q = n. For any symmetric

10


√
√
Conference matrix (A2σ = (n−1)In ), ∥Aσ ∥op = n − 1 < n. Now for any cut A of size p ≥ 2, (20)
yields
n−p
1
(n − 1)2
λmax (SA,ϵ )2 ≤
∥Aσ ∥2op ≤ n − p ≤ n − 2 < n − 2 + =
n
n
n
2

(Lean thm14), while p = 1 attains (n−1)
exactly, proving (23). (For p
ferromagnetic Kn+ , every
n
2
+
p-cut has uniform wr = p on n − p vertices, giving κent (Kn ) = maxp p(n − p)2 /n ∼ 3√
n by
3
Lean thm18–thm19.)
Part 5: (a) By the Marcus–Spielman–Srivastava
theorem [12], every d-regular bipartite graph
√
G admits a√signing σ with ∥Aσ ∥op ≤ 2 d − 1; inserting this into (20) with ∆ = d yields (24)
(beating d/ 2 strictly for all d ≥ 6, Lean thm16). (b) Fix σ ∗ ∈ {±1}n attaining ESG (G, J) > 0
and any p ∈ {1, . . . , n − 1}. Averaging over a uniformly random p-subset A ⊂ V , each unordered
edge {u, v} crosses (A, V \ A) with probability 2p(n−p)
n(n−1) , so there exists A (|A| = p) with
W1 (A, σ ∗ |A ) ≥

X
r∈A
/

σr∗

X

2p(n − p)
ESG (G, J).
n(n − 1)

Jra σa∗ ≥

a∈A

Theorem 1(2)’s convex lower bound λmax (SA,σ∗ |A ) ≥ √

W1
1
≥ √Wpn
gives (25), whose optimal
p(p+meff )
4
p = ⌊(n + 1)/3⌋ factor 3√3(n−1)
matches κent (Kn+ ) identically when ESG (Kn+ ) = n(n−1)
(Lean
2
√
√ = (1 − o(1)) n, while Wigner’s
thm17–thm18). Finally, for KnSK , the Star floor gives κent ≥ n−1
n
√
semicircle norm concentration (∥J SK ∥op = (2 + o(1)) n w.h.p. [13]) inserted into (20) gives

√
κent ≤ (2 + o(1)) n.

6

(k)

+
Theorem 4: Exact Ka,b
Law and Sharp K2,m Frustration Phase
Transition

+
+
Theorem 2 settles balanced Kd,d
, while unbalanced complete bipartite graphs Ka,b
(1 ≤ a < b)
b
have κent < √2 and mixed cuts (p1 , p2 ) that do not reduce to single-spin SU (2) blocks. Using
+
gu (w) from Theorem 1, we now give a four-line proof of the exact formula for all Ka,b
, and then
solve every gauge class of signed K2,m in closed form.
(k)

Theorem 4 (Exact Complete Bipartite Law and Sharp K2,m Frustration Phase Transition).
+
Exact equality for all ferromagnetic Ka,b
(1 ≤ a ≤ b):
s
+
κent (Ka,b
)=

a b2
,
a+b

(26)

attained at the pure smaller-side cut A = L (|L| = a), which strictly dominates every mixed
cut (p1 ≥ 1, p2 ≥ 1).
2. Complete gauge classification and exact solution of all signed K2,m (m ≥ 2):
(k)
Every signing σ of K2,m (L = {0, 1}, R = {1, . . . , m}) is gauge-equivalent to K2,m having
all +1 edges at vertex 0 and k ∈ {0, 1, . . . , ⌊m/2⌋} negative edges (and r := m − k positive
edges) at vertex 1. For every m ≥ 2 and every 0 ≤ k ≤ ⌊m/2⌋,


m
(k)
κent (K2,m ) = max √
,
m+1

s



2r2 
,
r+2

The two branches cross at the critical majority count
√
m2 + m m2 + 16m + 16
rc (m) :=
4(m + 1)
11

r = m − k.

(27)

(28)

1.


(attaining the exact rational threshold rc (5) = 10/3 at m = 5, discriminant 121 = 112 ),
which for every m ≥ 9 lies strictly inside the O(1) band
m
m 3
+ 1 < rc (m) <
+ ,
2
2 2

rc (m) =

m 3 15
+ −
+ O(m−2 ),
2 2 2m

lim

m→∞

kc (m)
1
= . (29)
m
2

m
m−1
Thus for all m ≥ 9, the Star phase wins if and only if k ∈ { m
2 − 1, 2 } (even m) or k = 2
(odd m, strictly maximal frustration only).
+
Proof. Part 1 (Four-line proof): For Ka,b
(1 ≤ a ≤ b), by Perron–Frobenius (entrywise monotonicity in |wr |), the maximum on any cut A = A1 ⊔ A2 (|A1 | = p1 , |A2 | = p2 , p = p1 + p2 ≥ 1,
m1 = a − p1q
, m2 = b − p2 ) occurs at ϵ ≡ +1, with m1 weights wr = p2 and m2 weights wr = p1 .

Set u∗ := 21

ab2
a+b . Direct squaring verifies two exact identities (Lean thm20–thm21):
2
2u∗
2a
u∗ + u∗ − (u2∗ + a2 ) = 0 =⇒ gu∗ (a) =
,
b
b

2


2b
2u∗
2
2
2 b
u∗ + u∗ − (u∗ + b ) = b
− 1 ≥ 0 =⇒ gu∗ (b) ≤
.
a
a
a


Since 0 ≤ p2 ≤ b, 0 ≤ p1 ≤ a, and gu∗ is increasing on [0, ∞), we obtain (Lean thm22):
X q

u2∗ + wr2 − u∗


= m1 p2 gu∗ (p2 ) + m2 p1 gu∗ (p1 ) ≤ (a − p1 )p2 gu∗ (b) + (b − p2 )p1 gu∗ (a)

r∈R

2u∗
2u∗
+ (b − p2 )p1
a


b
1 1
= 2u∗ p1 + p2 − p1 p2
+
≤ 2(p1 + p2 )u∗ ,
a b

≤ (a − p1 )p2

strictly whenever p1 p2 > 0. Equality holds at (p1 , p2 ) = (a, 0) (and at (0, b) iff a = b, Lean thm23),
proving (26).
Part 2: Flipping the sign gauge on each r ∈ R to make J0r = +1 reduces any signing of K2,m
(k)
to K2,m (replacing 1 7→ −1 on vertex 1 swaps k ↔ m − k, so 0 ≤ k ≤ ⌊m/2⌋ is canonical). Denote
T∗ := max


√m ,
m+1

q

2r2
r+2


, which is attained by A = {0} (Star Sm ) and A = {0, 1}, ϵ = (+, +)
2

2

r ·4
2r
(giving r active vertices of weight 2 and k of weight 0, hence λ2 = 2(2+r)
= r+2
). We check all
three cut classes p1 = |A ∩ L| ∈ {0, 1, 2}:

• Case p1 = 2 (A = {0, 1}∪B, |B| = p2 ≥ 0): Every remaining vertex in R\B has |wr | ∈ {0, 2},
with r′ ≤ r active vertices for ϵ = (+, +) and k ′ ≤ k ≤ r active vertices for ϵ = (+, −).
p
p
(p′ ,r′ )
(2,r)
Because F(+,...,+) (λ) = r′ ( λ2 /4 + 4 − λ/2) − p′ λ ≤ r( λ2 /4 + 4 − λ/2) − 2λ = F(+,...,+) (λ)
for all λp≥ 0 whenever p′ = 2 + p2 ≥ 2 and r′ ≤ r, strict monotonicity of F+ yields
λmax ≤ 2r2 /(r + 2) ≤ T∗ .
• Case p1 = 1 (A = {0} ∪ B or {1} ∪ B, |B| = p2 ≥ 1): Set uS := 2√m
. On R \ B
m+1
(m − p2 vertices), |wr | = 1, and exact calibration gives
On the single remaining vertex of L, |w| ≤ p2 , so

q

q

S
u2S + 1 − uS = 2u
m (Lean thm25).

u2S + w2 − uS < p2 < 2p2 uS because

m
2uS = √m+1
> 1 for all m ≥ 2 (Lean thm26). Summing gives
p2
2uS (1 − m ) + 2p2 uS < 2(1 + p2 )uS , so λmax < 2uS ≤ T∗ .

P q 2

( uS + wr2 − uS ) <

• Case p1 = 0 (A ⊆ R, |A| = p2 ∈ {1, . . . , m}): Only {0, 1} are active, with |w0 |, |w1 | ≤ p2 , so
λ2max ≤ λ+ (p2 ; (p2 , p2 ))2 = 4p2 /(p2 +2) ≤ 4m/(m+2). For all m ≥ 4, m2 /(m+1)−4m/(m+
2) = m(m2 − 2m − 4)/((m + 1)(m + 2)) > 0 (Lean thm24), so λmax < T∗ immediately. For
m = 3: if p2 ≤ 2, 4p2 /(p2 + 2) ≤ 2 < 9/4 ≤ T∗2 ; if p2 = 3 and k = 0, 12/5 < 18/5 = T∗2 ; if
12


p2 = 3 and k = 1, letting sa (|sa | ≤ 2) and sb (|sb | ≤ 1) be the sign sums on the 2 positive
and 1 negative vertices, w02 + w12 = (sa + sb )2 + (sa − sb )2 = 2(s2a + s2b ) ≤ 10, so Theorem 1(2)
gives λ2max ≤ (2 · 10)/(3 · 5) = 4/3 < 9/4 = T∗2 . For m = 2: if k = 0, 4p2 /(p2 + 2) ≤ 2 = T∗2 ;
if k = 1, p2 = 2 gives w02 + w12 ≤ 2(1 + 1) = 4, so λ2max ≤ (2 · 4)/(2 · 4) = 1 < 4/3 = T∗2 (Lean
thm28).
2

2

2r
m
This proves (27). Finally, r+2
> m+1
⇐⇒ Q(m, r) := 2(m + 1)r2 − m2 r − 2m2 > 0, whose
positive root is (28) (Lean thm27, thm34). Evaluating 2Q(m, m+3
2 ) = 15m + 9 > 0 for all m ≥ 1
m+2
2
and 2Q(m, 2 ) = −(m − 8m − 4) < 0 for all m ≥ 9 (Lean thm29) establishes the razor-sharp
O(1) band (29).

7

Theorem 5: Finite-Ω Positivity Threshold and Star-vs-GHZ
Scale Reversal

For unital local depolarizing semigroups (3) (γv ≡ γ > 0), Proposition 1(1) provides the exact
(n)
finite-Ω curvature operator Curvf (L∗Ω,dep ) = H∞ + Ω Sent (G, J) for all Ω ∈ R and all f ∈ FPetz .
On each cut block (A, ϵ),
−1/2

Curvf (L∗Ω,dep ) A,ϵ = γDA + ΩDA

−1/2

Xw DA

−1/2

= DA


−1/2

2
+ ΩXw DA
γDA

,

(30)

which reveals a striking scale reversal between the onset of curvature loss at finite Ω and the
asymptotic collapse slope κent at large |Ω|.
Theorem 5 (Exact Finite-Ω Positivity Threshold and Star-vs-GHZ Scale Reversal). Let (V, E, J)
be any finite weighted/signed graph with at least one nonzero edge and uniform depolarizing rate
−1
−1
γ > 0. For each cut (A, ϵ), define BA,ϵ := DA
Xw DA
.
1. Exact positivity threshold and universal two-sided bounds: Positive entropic Ricci
curvature κf (Ω) ≥ 0 holds if and only if |Ω| ≤ Ωc (G, J) := γ/ maxA,ϵ λmax (BA,ϵ ), and
γ
2γ
qP
≤ Ωc (G, J) ≤
κent (G, J)
maxv∈V

2
u∈V Jvu

.

(31)

On every d-regular Clifford/Hadamard/π-flux/Paley/Conference
graph of Theorem 3,
√ this
√
pins Ωc within a universal factor of 2 across all d and n: ( d + 1/d)γ ≤ Ωc (G, σ) ≤ (2/ d)γ.
+
2. Exact Star-vs-GHZ scale reversal: On a balanced ferromagnetic biclique Kd,d
(d ≥ 3):

(a) The 1-body Star cut A = {v} (p = 1) reduces exactly to its (d+1)-dimensional symmetric
Dicke block √
B1,d and loses positivity at ΩStar
(d) = γ/λmax (B1,d ) = Θ(γd−1/2 ), with
c
λmax (B1,d )/ d → ∥T∞ ∥op , where T∞ is the compact tridiagonal Jacobi operator on
ℓ2 (Z≥0 ) with (T∞ )r,r+1 = (T∞ )r+1,r = (r+2)1√r+1 (r ≥ 0), rigorously bounded by
1
1
1
√
2 ≤ ∥T∞ ∥op ≤ 2 + 3 2 (numerically ∥T∞ ∥op ≈ 0.556514);

(b) The macroscopic GHZ cut A = L (p = d) satisfies λmax (Bd,d ) ≤ √12 and remains strictly
positive up to the exact analytic limit
s √
2
(1
+
t
)
51 17 − 107
∗
+
lim ΩGHZ
(Kd,d
)=γ p
=γ
≈ 1.796510 γ,
(32)
c
d→∞
32
2 t∗ (1 − t∗ )
√
where t∗ := (5 −√ 17)/4,√even though the GHZ cut strictly overtakes the Star cut at
strong drive (d/ 2 > d/ d + 1 for all d ≥ 2).

13


3. Closed-form Bernoulli-moment finite-Ω upper bound: For every cut (A, ϵ) with
λ := λmax (SA,ϵ ) > 0, evaluating Curvf (L∗Ω,dep ) on the exact dressed spin-product eigenvector
u∗ of Theorem 1 yields
V
κf (Ω) ≤ γ µ +
µ


where qr := 12


1 − √ 2λ/2

λ /4+wr2


µ := p +

− |Ω| λ,

X
r∈R


qr ,

V :=

X

qr (1 − qr ),

(33)

r∈R

∈ [0, 12 ). On any balanced d-regular ferromagnetic bipartite

graph (A = L, p = n/2), qr ≡ 31 identically, giving κf (Ω) ≤ γ( 23 n + 61 ) − |Ω| √d2 .
−1/2

Proof. Part 1: From (30), Curvf (L∗Ω,dep )|A,ϵ ⪰ 0 ⇐⇒ γI + ΩBA,ϵ ⪰ 0 (via congruence by DA ).
Since spec(BA,ϵ ) = − spec(BA,ϵ ), positivity holds across all blocks iff |Ω| ≤ γ/ maxA,ϵ λmax (BA,ϵ ).
Because DA ⪰ pI ⪰ I,
−1/2

λmax (BA,ϵ ) = max ⟨y, DA
∥y∥=1

−1/2

SA,ϵ DA

y⟩ ≤

λmax (SA,ϵ )
≤ κent (G, J),
p

yielding the left inequality of (31). For the right inequality, fix v ∈ V , take A = {v} (p = 1,
wr = Jvr ), and compress B{v},+ to the 2-dimensional subspace spanned by |0⟩⊗R (DA = 1) and
!
0
∥w∥2 /2
−1 P
∥w∥2
with top eigenvalue
r wr |er ⟩ (DA = 2). The 2 × 2 compression is
∥w∥2 /2
0
p
1
1 P
2
u Jvu (Lean thm30–thm31).
2 ∥w∥2 , so λmax (B{v},+ ) ≥ 2
−1
−1
+
Part 2: For A = {v} (p = 1) on Kd,d
, B{v},+ = DA
Xw DA
commutes with the d − 1 inactive
vertices (wr = 0); fixing k ∈ {0, . . . , d−1} inactive Z-factors shifts DA 7→ DA +kI, which entrywise
−1
−1
decreases the non-negative matrix DA
Xw DA
, so by Perron–Frobenius monotonicity the spectral
radius is attained uniquely at k = 0 (all inactive vertices in state I). On the d active neighbors (all
wr = 1), the resulting 2d × 2d matrix is entrywise non-negative, irreducible, and Sd -equivariant;
by Perron–Frobenius its unique positive principal eigenvector is Sd -invariant and therefore
lies
√
identically in the (d + 1)-dimensional symmetric Dicke subspace, where (B1,d )r,r+1 =
Thus
r
1
r
√ (B1,d )r,r+1 = 1 − (T∞ )r,r+1 −→ (T∞ )r,r+1
(d → ∞).
d
d
Since

(r+1)(d−r)
(r+1)(r+2) .

P∞

P∞
1
2
r=0 (T∞ )r,r+1 =
r=0 (r+1)(r+2)2

< ∞, T∞ is Hilbert–Schmidt and √1d B1,d → T∞ in
√
Hilbert–Schmidt norm, proving λmax (B1,d )/ d → ∥T∞ ∥op . The 2 × 2 leading submatrix gives
∥T∞ ∥op ≥ 12 , while Gershgorin’s row-sum bound gives ∥T∞ ∥op ≤ maxr≥0 ((T∞ )r−1,r + (T∞ )r,r+1 ) =
1
1
√
2 + 3 2.
For the macroscopic GHZ cut A = L (p = d, m = d), all d vertices of R are active with
w√
=
d; by identical Sd Perron–Frobenius symmetry, λmax (BL,+ ) = λmax (Bd,d ) where (Bd,d )r,r+1 =
r

d (r+1)(d−r)
r+1/2
1
2 r+1/2
d ) + 4 and (d +
(d+r)(d+r+1) . Setting t = r/d ∈ [0, 1], note that (r + 1)(d − r) ≤ d ( √d )(1 −
t(1−t)
2 1
−1
r)(d+r+1) = d2 (1+ r+1/2
d ) − 4 , so max0≤r<d (Bd,d )r,r+1 = maxt∈[0,1] (1+t)2 +O(d ). Differentiat√
√
t∗ (1−t∗ )
t(1−t)
5− 17
2
ing (1+t)4 gives 2t −5t+1 = 0, uniquely maximized on (0, 1) at t∗ = 4 , with β∗ := 2 (1+t
=
2
∗)
q
P
P 2
32
√
. By Cauchy–Schwarz (2 r cr xr xr+1 ≤ 2(maxr cr ) r xr ), lim supd→∞ λmax (Bd,d ) ≤
51 17−107
β∗ . Conversely, testing the normalized flat-top packet ψr = L−1/2 1|r−⌊t∗ d⌋|≤L/2 with L = ⌊d1/2 ⌋
gives ⟨ψ, Bd,d ψ⟩ =√β∗ (1 − O(d−1/2 )), proving limd→∞ λmax (Bd,d ) = β∗ and hence (32). Combined
with ΩGHZ
(d) ≥ 2 γ and ΩStar
(d) ≤ √2d γ, this yields strict scale reversal for all d ≥ 3 (Lean
c
c

thm32).
N
1/2
1/2
Part 3: With u∗ = DA v∗ /∥DA v∗ ∥ and product state v∗ = r∈R |θr , +⟩ (where cos θr =
√ 2λ/2

λ /4+wr2

(r)

), the diagonal operators Nr := I−σ2 z

are independent Bernoulli(qr ) random variables

14


θr
2 v ⟩ = µ2 + V , giving ⟨u , D u ⟩ =
under v∗ , with qr = 1−cos
. Hence ⟨v∗ , DA v∗ ⟩ = µ and ⟨v∗ , DA
∗
∗
A ∗
2
µ + Vµ . Taking the Rayleigh quotient of γDA ± ΩSA,ϵ at u∗ yields (33). At λ = √d2 and wr = d,

cos θr = 31 , so qr = 13 , µ = 34 p = 23 n, V = 29 p, and µ + Vµ = 23 n + 16 (Lean thm33).

8

Benchmarks, Figures, and Three-Layer Verification

Tables 1–2 and Figures 1–2 summarize exact benchmarks produced by reproduce_numerics.py
and generate_figures.py.
+
Table 1: Left: exact ferromagnetic bipartite ceiling √d2 (Q+
d , Kd,d ) vs. exact orthogonal Star-floor

q

Hd
d
saturation √d+1
(Qπd , Kd,d
) and the MSS Ramanujan barrier 2

d(d−1)
d+1 (Theorems 2–3). Right:

√ ).
complete graphs Kn+ vs. Paley/Conference Knσ ( n−1
n

d

+
κent (Q+
d , Kd,d )

Hd
κent (Qπd , Kd,d
)

Ratio

Ram. UB

Kn

κent (Kn+ )

κent (Knσ )

Ratio

2
3
4
8
12
16
32

1.414214
2.121320
2.828427
5.656854
8.485281
11.313708
22.627417

1.154701
1.500000
1.788854
2.666667
3.328201
3.880570
5.570485

1.2247
1.4142
1.5811
2.1213
2.5495
2.9155
4.0620

1.632993
2.449490
3.098387
4.988877
6.373020
7.514691
10.965511

K5
K6
K9
K13
K17
K25
K29

1.897367
2.309401
3.464102
4.992302
6.534974
9.616652
11.157184

1.788854
2.041241
2.666667
3.328201
3.880570
4.800000
5.199469

1.0607
1.1314
1.2990
1.5000
1.6840
2.0035
2.1458

(k)

Table 2: Left: exact K2,m frustration phase transition threshold rc (m) and minimal Star-phase
STAR = m − ⌊r (m)⌋ (Theorem 4). Right: exact finite-Ω positivity thresholds
minority count kmin
c
√
d+1 √2
GHZ (K + ), illusΩStar
(d)
(inside
the
Clifford
sandwich
[
c
d,d
d , d ]) vs. macroscopic GHZ onset Ωc
trating the exact scale reversal (Theorem 5).

8.1

m

κent (Sm )

rc (m)

STAR
kmin

d

(d)
ΩStar
c

Clifford band

+
(Kd,d
)
ΩGHZ
c

λmax (B1,d )
√
d

2
3
4
5
6
10
20

1.154701
1.500000
1.788854
2.041241
2.267787
3.015113
4.364358

1.5352
2.1645
2.7596
3.3333
3.8926
6.0485
11.2213

1
1
2
2
3
4
9

1
2
3
4
8
16
64
128

2.000000
1.341641
1.075918
0.923372
0.644071
0.452318
0.224998
0.158961

[1.4142, 2.0000]
[0.8660, 1.4142]
[0.6667, 1.1547]
[0.5590, 1.0000]
[0.3750, 0.7071]
[0.2577, 0.5000]
[0.1260, 0.2500]
[0.0887, 0.1768]

2.000000
1.897367
1.863498
1.846652
1.821503
1.808987
1.799626
1.798068

0.500000
0.527046
0.536612
0.541493
0.548935
0.552708
0.555560
0.556037

Three-Layer Machine-Checked Verification Architecture

1. Layer 1 — Constructive Init-only Lean 4.36.0 (SpinProductIsingSpectralLaw.lean):
34/34 substantive theorems compiled with lean -DwarningAsError=true with zero warnings, zero sorryAx, zero Classical.choice, zero Lean.ofReduceBool, and zero Mathlib
(axiom audit strictly [] or [propext, Quot.sound]), mechanizing the cleared-denominator
algebraic, SOS, monotonicity, and phase-transition cores of Theorems 1–5.
2. Layer 2 — AST-Audited Zero-Float Exact Q Suite (verify_zero_float.py): 6/6 exact
rational suites (ZERO_FLOAT_AST_CLEAN, master SHA-256 fc6b434bba958456bc7745c2417034d4
091b0ee81e4d891ddcf13eb8ced7e491): (S1) exact 15 × 15 (n = 2, γ = (1, 2), J = 3: Tr(S 2 ) =
426571
4
54, Tr(S 4 ) = 585) and 63×63 (n = 3, γ = (1, 2, 3), signed K3 : Tr(S 2 ) = 602
3 , Tr(S ) = 150 )
15


(b) Sharp GHZ-to-Star Frustration Phase Transition on K2,(k)m

Ramanujan frustration band [ √ dd+ 1 , 2√ d(dd+−11) ]
Ferro bipartite ceiling √d2 (Qd+ , Kd+, d)
Ferro complete Kd++ 1 ( ∼ 3√23 d)

20

Normalized collapse ratio κent(K2,(k)m)/κent(Sm)

Entanglement collapse slope κent(G, σ)

(a) Universal Degree Ceiling vs.\ Orthogonal Frustration Collapse

MSS Ramanujan barrier 2√ d(dd+−11)
Exact orthogonal floor √ dd+ 1 (Qdπ, KdH,dd, KdPaley
+1 )
Certified Qdπ, KdH,dd, Paley/Conf Kdσ + 1

15
10
5
0

5

10

15

20

25

Vertex degree d

K2,(k)4 (m = 4)
K2,(k)6 (m = 6)
K2,(k)12 (m = 12)
K2,(k)40 (m = 40)
Asymptotic kc/m → 12 (rc ∈ ( m2 + 1, m2 + 32 ))

1.4
GHZ-dominated
phase (A = L)

1.3
1.2
1.1

Star-locked (k ≥ m2 − 32 )

1.0

30

0.0

0.1

0.2

0.3

0.4

0.5

Minority-sign frustration fraction k/m ∈ [0, 12 ]

+
Figure 1: (a) Exact degree scaling of κent (G, σ): ferromagnetic bipartite ceiling √d2 (Q+
d , Kd,d )
+
and complete Kd+1
vs. the Marcus–Spielman–Srivastava Ramanujan frustration band and exact
Hd
d
σ ). (b) Sharp first-order
orthogonal Star-floor saturation √d+1
(Qπd , Kd,d
, Paley/Conference Kd+1
(k)

GHZ-to-Star frustration phase transition on signed K2,m as a function of minority fraction k/m,
m
3
converging into the razor-sharp O(1) band rc (m) ∈ ( m
2 + 1, 2 + 2 ) for all m ≥ 9.

2
0

−2
−4
K3,+3 Star cut (p = 1, Ωc ≈ 1.076)

−6

GHZ overtakes Star (Ω ≈ 3.64)

K3,+3 GHZ cut (p = 3, Ωc ≈ 1.863)

C4 = K2,+2 Star cut (Ωc = 3/√ 5 ≈ 1.342)
C4 = K2,+2 GHZ cut (Ωc ≈ 1.897)

−8
0

1

2

3

(b) Ωc(d) Scaling: O(d −1/2) Star Collapse vs.\ O(1) GHZ Onset
Curvature-loss threshold Ωc (log scale)

Cut-block entropic Ricci curvature κA, + (Ω)

(a) Exact Finite-Ω Star-vs-GHZ Scale Reversal (C4, K3,+3)

4

Driving amplitude Ω (γ = 1, |J| = 1)

5

100

Exact Clifford sandwich [ √ dd+ 1 , √2d ]

1-body Star onset Ωc(Sd) ∼ (0.5565√ d )−1
Macroscopic GHZ onset Ωc(Kd,GHZ
d ) → O(1)

10−1
100

101

Vertex degree d (log scale)

102

+
+
Figure 2: (a) Exact finite-Ω curvature trajectories on C4 = K2,2
and K3,3
(γ = 1, |J| = 1): 1-body
Star
Star cuts lose positivity first (Ωc = 1.342, 1.076) while macroscopic GHZ cuts remain positive to
ΩGHZ
= 1.897, 1.863 before overtaking Stars at strong
drive. (b) Degree scaling of Ωc (d): O(d−1/2 )
c
√
√2
Star onset pinned inside the Clifford sandwich [ d+1
d , d ] vs. O(1) macroscopic GHZ onset.

16


heterogeneous Pauli-weight cancellation and cut-block trace equivalence; (S2) exact all-2m eigenvalue spin-product trace matching, convex/concave sandwich, and rational LDL⊤ pencil
bracketing on heterogeneous and zero-weight blocks; (S3) exhaustive exact Q all-cut-block
H4 16
+
9
π 9
⊤
π 2
certifications of Q+
3 ( 2 ), Q3 ( 4 , (AQ3 ) = 3I8 ), K4,4 (8), K4,4 ( 5 , H4 H4 = 4I4 ), Paley K5
25
64
2
( 16
5 ), Conference K6 ( 6 , C6 = 5I6 ), and Paley K9 ( 9 ); (S4) exhaustive exact Q all-cut
(k)

+
+
48
certifications of K2,3
( 18
5 ), K3,4 ( 7 ), and all K2,m (m = 2..5, all k ≤ ⌊m/2⌋)—totaling 28,178
certified signed cut-block sectors; (S5) exact rational finite-Ω positivity pencils D2 + ΩXw
certifying K2 (Ωc = 2), S2 (Ωc = √35 ), and exact Star-vs-GHZ scale reversal on C4 (Ω = 23 )

+
and K3,3
(Ω = 1.1 vs. 1.8); and (S6) strict self-AST audit.

3. Layer 3 — Reproducible Numerics, Figures & Tests: scripts/reproduce_numerics.py
(complete 2m -spectrum errors 8.88 × 10−16 to 3.55 × 10−15 ), scripts/generate_figures.py,
and tests/test_c32.py (6/6 pytest checks passing).

9

Scope, Limitations, and Open Problems

Honest scope: Our results establish exact spectral laws for the local Petz/BKM entropic Ricci curvature operator Curvf (L∗Ω ) at the invariant state σΩ under commuting diagonal Ising interactions
and local single-qubit T1 = T2 baths (both unital depolarizing at all finite Ω and non-unital |+⟩reset as |Ω| → ∞). Extending these exact spectral laws from local Fisher-information contraction
at σΩ to global modified logarithmic Sobolev inequalities (MLSI) over the full state manifold, or
to non-commuting XY /Heisenberg/transverse-field interactions, remains open.
Three concrete open problems are directly motivated by Theorems 1–5:
√
1. Exact Sherrington–Kirkpatrick constant: Theorem 3(5b) proves (1 − o(1)) n ≤
√
√
κent (KnSK ) ≤ (2 + o(1)) n w.h.p. Does κent (KnSK )/ n converge in probability to a deterministic constant cSK ∈ (1, 2), and how does cSK relate to the Parisi ground-state constant
P∗ ≈ 0.7632?
2. Sharp ℓ1 -degree and spectral bounds for heterogeneous rates: Does a weighted
generalization of Theorem 2 characterize the exact extremal rate allocation γv > 0 minimizing
κent (G, J, γ) for a fixed interaction graph (G, J)?
3. Non-commuting XY /Heisenberg breakdown: When H contains non-commuting
Xu Xv + Yu Yv couplings, internal cut edges no longer commute with EA,ϵ ; identifying whether
an analogous integrable spin-chain reduction survives on 1D rings or bipartite lattices is an
open problem.

References
[1] D. Petz, Monotone metrics on matrix spaces, Linear Algebra Appl. 244 (1996), 81–96.
[2] A. Lesniewski and M. B. Ruskai, Monotone Riemannian metrics and relative entropy on
noncommutative probability spaces, J. Math. Phys. 40 (1999), 5702–5724.
[3] E. A. Carlen and J. Maas, Gradient flow and entropy inequalities for quantum Markov
semigroups with detailed balance, J. Funct. Anal. 273 (2017), 1810–1869.
[4] E. A. Carlen and J. Maas, Non-commutative calculus, optimal transport and functional
inequalities in dissipative quantum systems, J. Stat. Phys. 178 (2020), 319–378.
[5] N. Datta and C. Rouzé, Relating relative entropy, optimal transport and Fisher information:
a quantum HWI inequality, Ann. Henri Poincaré 21 (2020), 2115–2150.
17


[6] M. Wirth and H. Zhang, Complete gradient estimates of quantum Markov semigroups, Comm.
Math. Phys. 401 (2023), 241–274.
[7] M. J. Kastoryano and K. Temme, Quantum logarithmic Sobolev inequalities and rapid mixing,
J. Math. Phys. 54 (2013), 052202.
[8] L. Gao and C. Rouzé, Complete entropic inequalities for quantum Markov chains, Arch.
Ration. Mech. Anal. 245 (2022), 183–238.
[9] M. Brannan, L. Gao, and M. Junge, Complete logarithmic Sobolev inequalities via Ricci
curvature bounded below, Adv. Math. 394 (2022), 108129.
[10] G. Lindblad, On the generators of quantum dynamical semigroups, Comm. Math. Phys. 48
(1976), 119–130.
[11] V. Gorini, A. Kossakowski, and E. C. G. Sudarshan, Completely positive dynamical semigroups
of N -level systems, J. Math. Phys. 17 (1976), 821–825.
[12] A. W. Marcus, D. A. Spielman, and N. Srivastava, Interlacing families I: Bipartite Ramanujan
graphs of all degrees, Ann. of Math. 182 (2015), 307–325.
[13] Z. Füredi and J. Komlós, The eigenvalues of random symmetric matrices, Combinatorica 1
(1981), 233–241.
[14] F. Harary, On the notion of balance of a signed graph, Michigan Math. J. 2 (1953), 143–146.
[15] H. Huang, Induced subgraphs of hypercubes and a proof of the Sensitivity Conjecture, Ann. of
Math. 190 (2019), 949–955.

18
