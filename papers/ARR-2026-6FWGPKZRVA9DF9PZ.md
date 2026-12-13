# The Asymmetric Non-Tracial Quantum Bochner-Sherman-Morrison Master Equation: Dephasing-Removal Collapse on Complete Thermal Graphs, Secularization-Induced Sign Flip on Thermal Hypercubes, Chiral Cycle Flatness, and W(F_4) Thermal Symmetry Breaking

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6FWGPKZRVA9DF9PZ/](https://airr.science/papers/ARR-2026-6FWGPKZRVA9DF9PZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6FWGPKZRVA9DF9PZ/ARR-2026-6FWGPKZRVA9DF9PZ-v1.pdf](https://airr.science/papers/ARR-2026-6FWGPKZRVA9DF9PZ/ARR-2026-6FWGPKZRVA9DF9PZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6FWGPKZRVA9DF9PZ` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Quantum Physics
- **Keywords:** Bakry-Emery curvature, Davies semigroups, non-tracial quantum Markov semigroups, Sherman-Morrison Schur complement, generalized depolarizing semigroup, secular approximation, thermal hypercube, Ising model, chiral cycles, W(F4) RG bridge, tricritical crossover, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 5.88/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266fwgpkzrva9df9pz.v1](https://n2t.net/ark:/77985/a1arr20266fwgpkzrva9df9pz.v1)

## How to Cite

> Lluis Eriksson (2026). The Asymmetric Non-Tracial Quantum Bochner-Sherman-Morrison Master Equation: Dephasing-Removal Collapse on Complete Thermal Graphs, Secularization-Induced Sign Flip on Thermal Hypercubes, Chiral Cycle Flatness, and W(F_4) Thermal Symmetry Breaking. AIRR.SCIENCE, ARR-2026-6FWGPKZRVA9DF9PZ (v1). https://airr.science/papers/ARR-2026-6FWGPKZRVA9DF9PZ/

```bibtex
@article{arr_2026_6fwgpkzrva9df9pz,
  author  = {Lluis Eriksson},
  title   = {{The Asymmetric Non-Tracial Quantum Bochner-Sherman-Morrison Master Equation: Dephasing-Removal Collapse on Complete Thermal Graphs, Secularization-Induced Sign Flip on Thermal Hypercubes, Chiral Cycle Flatness, and W(F_4) Thermal Symmetry Breaking}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6FWGPKZRVA9DF9PZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-6FWGPKZRVA9DF9PZ/},
}
```

## Abstract

Every exact closed-form evaluation of complete quantum Bakry-Emery Ricci curvature kappa_BE^cb(L) on finite-state diagonal-basis Davies semigroups has heretofore been restricted to the infinite-temperature, symmetric-rate tracial regime (r_{ij} = r_{ji}, invariant state sigma = I/N). We break this tracial barrier completely by establishing the Universal Asymmetric / Non-Tracial Quantum Bochner-Sherman-Morrison (ABSM) Master Equation for arbitrary directed non-negative transition rates r_{ij} >= 0 (assuming neither rate symmetry nor detailed balance) and deriving four sharp non-tracial phenomena: (1) Universal Asymmetric BSM Decomposition (Theorem 3.1): For any finite-state dephasing-free diagonal-basis Davies generator L_R(X) = sum_{i != j} r_{ij}(E_{ij} X E_{ji} - (1/2){E_{ii}, X}), the full N^3 x N^3 complete-positivity Choi pair (M_Gamma, M_{Gamma_2}) decomposes orthogonally into N Cartan-coherence Schur-complement blocks M^{(w)}(R) governed by local 2-cycle reciprocities rho_i:= (R^2)_{ii} = sum_{m != i} r_{im} r_{mi} and the global harmonic reciprocity sum S_harm(R):= sum_m rho_m^{-1} (with exact singular pseudoinverse limit when some rho_m = 0), plus N(N-1)^2 pure 1x1 off-diagonal coherence scalars kappa_{a,b,p}(R) = d_a + (d_b - d_p)/2 + (R^2)_{pb}/(2 r_{pb}). (2) Dephasing-Removal Negative Collapse on Complete Thermal Graphs (Theorem 4.1 & Remark 4.2): For the dephasing-free complete-graph thermal jump generator L_{K_N(pi)} (r_{ij} = pi_j for i != j, r_{ii} = 0; identical on the Cartan algebra D to L_sigma(X) = Tr(sigma X)I - X, spectral gap 1 - (pi_1^down + pi_2^down)/2), we prove kappa_BE^cb(L_{K_N(pi)}) = 1/2 - pi_max + 2/((1 - pi_max) S_harm(pi)). Whereas the genuine depolarizing semigroup L_sigma (with r_{ii} = pi_i) satisfies kappa_BE^cb(L_sigma) >= 1/2 + 1/(1 + sum_i pi_i^{-1}) > 1/2 unconditionally for all sigma in Delta_{N-1}^o and classically kappa_BE^cl = 1/2 + pi_min > 1/2, removing diagonal dephasing keeps kappa_BE^cb == +1/2 for N = 2 yet for every N >= 3 produces a unique global tracial maximum at sigma = I/N (1/2 - 1/N + 2/N^2) and a universal negative infimum inf_pi kappa_BE^cb(L_{K_N(pi)}) = -1/2 (negative on every 2-level Gibbs state above an explicit threshold p_c(N) in (1/2, 1)). (3) Secularization-Induced Sign Flip on Thermal Hypercubes & Universal Ising Q_2 Criticality (Theorem 5.1): While genuine non-interacting thermal qubits L_tens tensorize identically to kappa_BE^cb(L_tens) = (a+b)/2 > 0, lifting Bohr-frequency degeneracy into the secularized edge-resolved thermal hypercube Davies graph L_{Q_n}(a, b) (identical classical dynamics on D, kappa_BE^cl = (3a+b)/2 > 0) yields kappa_BE^cb(L_{Q_n}(a, b)) = min(a/2 - (1/2 - 2^{1-n})b, (n + 1/2)a - b/2) across all Hamming weights 0 <= k <= n, flipping strictly negative at n = 2 (b/a > 5, coherence) and for every n >= 3 at (b/a)_c(n) = 2^{n-1}/(2^{n-1}-1) (kink n*2^{n-1}). On the interacting 2-spin Ising model Q_2(beta), every detailed-balance dynamics shares beta_c(Q_2) = (1/2) ln 2 and beta_x(Q_2) = ln 2. (4) Chiral Cycle Collapse & W(F_4) Thermal Tricritical Symmetry Breaking (Theorems 6.1-7.1): On driven non-reversible cycles C_n(p, 1-p), kappa_BE^cb is strictly increasing in s = pq on C_3 (~ 3pq) and C_4 (~ 8 p^2 q^2) and identically flat (== 0 via rank-1 factorization) for all n >= 5. On the 48-root self-dual W(F_4) RG bridge G_RG(F_4; alpha, beta), complete 14D W(B_3) diagonalization proves exact z <-> 1/z duality and the unconditional global equivalence kappa_BE^cb > 0 iff P_vec(alpha, beta) > 0 and N_triv(beta, alpha) > 0 across all 0 < beta <= alpha, revealing a tricritical crossover at g_x ~= 4.48 between Q_vec(L) (z_c^vec(inf) = 9/13, governing g = 27/10) and Q_triv(S) (existing iff g > g_*^triv ~= 0.680884, unique by Descartes' rule, z_c^triv(inf) = 71/72), plus unconditional all-temperature Glauber positivity on both shells for all 0 < g <= g_Glauber^* = (27 + sqrt(7449))/192 ~= 0.590144, contrasting with monotonic thermal enhancement on full F_4(z). All results are dual-verified by 29 standalone zero-Mathlib Lean 4.36.0 theorems (-DwarningAsError=true, 0 sorry, 0 custom axioms) and an AST-audited zero-float exact Q Python suite (6/6 suites).

## Full Text

The Asymmetric Non-Tracial Quantum
Bochner–Sherman–Morrison Master Equation:
Dephasing-Removal Collapse on Complete Thermal Graphs, Secularization-Induced Sign
Flip on Thermal Hypercubes, Chiral Cycle Flatness, and W (F4 ) Thermal Symmetry
Breaking
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 7, 2026

Abstract
Every exact closed-form evaluation of complete quantum Bakry–Émery Ricci curvature
κcb
BE (L) on finite-state diagonal-basis Davies semigroups has heretofore been restricted to the
infinite-temperature, symmetric-rate tracial regime (rij = rji , invariant state σ = I/N ). We
break this tracial barrier completely by establishing the Universal Asymmetric / Non-Tracial
Quantum Bochner–Sherman–Morrison (ABSM) Master Equation for arbitrary directed nonnegative transition rates rij ≥ 0—assuming neither rate symmetry nor detailed balance—and
deriving four sharp non-tracial phenomena:
3.1): For any finite-state
1. Universal Asymmetric BSM Decomposition (Theorem
P
dephasing-free diagonal-basis Davies generator LR (X) = i̸=j rij (Eij XEji − 12 {Eii , X}),
the full N 3 × N 3 complete-positivity Choi pair (MΓ , MΓ2 ) decomposes orthogonally
(w)
into N Cartan–coherence Schur-complement blocks
P M (R) (degout (w) × degout (w))
2
governed by local 2-cycle reciprocities ρi := (R )ii = m̸=i rim rmi and the global harmonic
P
reciprocity sum Sharm (R) := m∈V ρ−1
m (with exact singular pseudoinverse limit when
∃m : ρm = 0), plus N (N − 1)2 pure 1 × 1 off-diagonal coherence scalars κa,b,p (R) =
da + 12 (db − dp ) + (R2 )pb /(2rpb ).
2. Dephasing-Removal Negative Collapse on Complete Thermal Graphs (Theorem 4.1): For the dephasing-free complete-graph thermal jump generator LKN (π) (rij = πj
for i ̸= j, rii = 0, which agrees identically on the diagonal Cartan algebra D with the
π ↓ +π ↓

generalized depolarizing semigroup Lσ (X) = Tr(σX)I −X and has spectral gap 1− 1 2 2 ),
we prove the exact closed-form law
κcb
BE (LKN (π) ) =

1
2
− πmax +
PN
2
(1 − πmax ) m=1

1
πm (1−πm )

.

Whereas the genuine depolarizing semigroup Lσ (with diagonal dephasing jumps rii = πi )
1
1
remains strictly above + 12 and classically κcl
BE = 2 + πmin > 2 , removing diagonal
1
cb
dephasing keeps κBE ≡ + 2 for N = 2 yet for every N ≥ 3 produces a unique global
tracial maximum at σ = I/N (κmax (N ) = 12 − N1 + N22 ) and a universal negative infimum
1
inf π∈∆◦N −1 κcb
BE (LKN (π) ) = − 2 (negative on every 2-level Gibbs state above an explicit
1
threshold pc (N ) ∈ ( 2 , 1)).
3. Secularization-Induced Sign Flip on Thermal Hypercubes & Universal
Ising Q2
Pn
Criticality (Theorem 5.1): While the genuine tensor product Ltens = k=1 I ⊗(k−1) ⊗
La,b ⊗ I ⊗(n−k) of n non-interacting thermal qubits (r01 = a > 0, r10 = b ≥ a) tensorizes
a+b
identically to κcb
BE (Ltens ) = 2 > 0, lifting Bohr-frequency degeneracy into the secularized
edge-resolved thermal hypercube Davies graph LQn (a, b) (preserving identical classical

1


3a+b
dynamics on D, κcl
> 0) yields, across all Hamming weights 0 ≤ k ≤ n,
BE =
2


1
1
1
1
a
cb
b, n +
−
−
a− b ,
κBE (LQn (a, b)) = min
2
2 2n−1
2
2

flipping strictly negative at n = 2 for b/a > 5 (pure 1 × 1 coherence) and for every n ≥ 3
2n−1
n−1
at (b/a)c (n) = 2n−1
). For the interacting 2-spin Ising
−1 (coherence kink at n · 2
model Q2 (β) (where −s1 s2 lifts Bohr degeneracy physically), all detailed-balance dynamics
(b/a = e2β ) share βc (Q2 ) = 12 ln 2 and β× (Q2 ) = ln 2.
4. Chiral Cycle Collapse & W (F4 ) Thermal Tricritical Symmetry Breaking (Theo⃗ n (p, 1 − p), κcb is strictly increasing
rems 6.1–7.1): On driven non-reversible cycles C
BE
⃗ 3 (∼ 3pq) and C
⃗ 4 (∼ 8p2 q 2 ) and identically flat (κcb ≡ 0 via
in s = pq ∈ (0, 41 ] on C
BE
exact rank-1 factorization) for all n ≥ 5. On the 48-root self-dual W (F4 ) RG bridge
GRG (F4 ; α, β), complete 14D W (B3 ) diagonalization proves exact z ↔ 1/z duality and the
unconditional global equivalence κcb
BE > 0 ⇐⇒ Pvec (α, β) > 0 ∧ Ntriv (β, α) > 0 across all
0 < β ≤ α, revealing a tricritical crossover at g× ≈ 4.48 between the long-shell 3D vector
9
irrep Qvec (L) (zcvec (∞) = 13
, governing the dipole peak g = 27
10 ) and the short-shell 1D
triv
trivial irrep Qtriv (S) (zc (∞) = 71
all-temperature Glauber positivity
72 ), plus unconditional
√
∗
on both shells for all 0 < g ≤ gGlauber
= 27+1927449 ≈ 0.590144, contrasting with monotonic
thermal enhancement on full F4 (z).
All results are dual-verified by 29 standalone zero-Mathlib Lean 4.36.0 theorems (compiled with
-DwarningAsError=true, zero sorry, zero custom axioms) and an AST-audited zero-float
exact Q Python suite (6/6 suites, including direct N 3 × N 3 rational Choi checks of LR , Lσ ,
and Ltens , plus exact 14 × 14 LDLT inertia certificates).

1

Introduction

Bakry–Émery curvature [1] and its non-commutative completely bounded extension κcb
BE (L) [6,
2, 7, 8] govern modified logarithmic Sobolev inequalities (MLSI), complete gradient estimates,
and thermalization rates of quantum Markov semigroups Pt = etL on finite-dimensional matrix
algebras MN (C). For dephasing-free diagonal-basis Davies generators of the form
LR (X) =

1
rij Eij XEji − {Eii , X} ,
2
i̸=j

X


rij ≥ 0,

rii := 0,

(1)

previous work established a nonlocal Quantum Bochner–Sherman–Morrison (BSM) formula
under the symmetric-rate tracial assumption rij = rji [9], enabling exact classifications across
all nine Cartan–Killing root systems [10, 11], distance-regular graphs, and self-dual W (F4 )
renormalization-group (RG) bridges [11].
Yet physical open quantum systems in thermal equilibrium at finite inverse temperature β > 0
are never tracial: detailed balance with respect to a non-uniform Gibbs state σβ = diag(π1 , . . . , πN )
P
(πi > 0, i πi = 1) enforces
πi rij = πj rji
(i ̸= j),
(2)
so rij ̸= rji whenever πi ̸= πj , and driven nonequilibrium Markov semigroups violate (2) altogether.
Because LR in (1) is simultaneously GNS- and KMS-symmetric whenever (2) holds (every offdiagonal matrix unit Eab , a ̸= b, is an exact eigenvector LR (Eab ) = − 12 (da + db )Eab with real
P
eigenvalue, where da := j̸=a raj is the out-degree), a fundamental question arises:
How does complete quantum Bakry–Émery curvature κcb
BE (LR ) behave once rate symmetry rij = rji is dropped—at finite temperature β > 0 and under non-reversible
driving?
In this paper we answer this question completely. First, we prove that the entire N 3 × N 3
complete-positivity Choi operator (MΓ , MΓ2 ) of (1) still admits an exact orthogonal block
2


Table 1: Summary of exact non-tracial complete Bakry–Émery curvature laws established in this
paper (all verified in Lean 4.36.0 and AST-clean zero-float Q arithmetic).
Family

Exact κcb
BE (LR ) / Phase Law

Critical / Extremal Points

Classical / Structural Contrast

Deph.-free LK2 (π)
Deph.-free LKN (π) (N ≥ 3)

≡ + 21 (∀π ∈ ∆◦1 )
1
2
2 − πmax + (1−πmax )Sharm (π)

a
1
1−n
min 2 − ( 2 − 2
)b, (n + 12 )a − 2b

a(β) min 1 − 21 e2β , 3 − e2β
Exact tr, det; λ′min (s) > 0
≡ 0 (∀p ∈ [0, 1], rank-1 M (0) )

Constant + 21
Max NI ; inf π = − 12
2n−1
; kink n2n−1
n = 2: 5; n ≥ 3: 2n−1
−1
βc = 12 ln 2, β× = ln 2
⃗ 3 ∼ 3pq, C
⃗ 4 ∼ 8p2 q 2 → 0
C

Lσ : 34 at I2 , > 12
1
Lσ & κcl
BE stay > 2

Secularized LQn (a, b)
Ising Q2 (β) (all DB)
⃗ 3, C
⃗4
Chiral C
⃗ n (n ≥ 5)
Chiral C
GRG (F4 ) SQRT
GRG (F4 ) Glauber

S >0
14D W (B3 ); Pvec > 0 ∧ Ntriv
S >0
14D W (B3 ); Pvec > 0 ∧ Ntriv

Identically flat
9
vs. 71
g× ≈ 4.48: 13
72
∗
All-T pos. for 0 < g ≤ gGlauber

Tensor Ltens ≡ a+b
2 >0
Physical Bohr splitting
Peak at p = 21
≡0
z ↔ 1/z self-dual
Vs. full F4 (z) gain

diagonalization and rank-1 Sherman–Morrison Schur reduction for arbitrary non-negative directed
rates rij ≥ 0 (Theorem 3.1). The tracial vertex degree squared is replaced by the local 2-cycle
P
P
reciprocity ρi := (R2 )ii = m̸=i rim rmi and its global harmonic sum Sharm (R) := m∈V ρ−1
m .
Second, applying this master equation uncovers a unified non-tracial quantum theme across four
exact families:
• Dephasing-removal negative collapse on LKN (π) (Section 4): The dephasing-free
complete-graph thermal jump generator LKN (π) (rij = πj for i =
̸ j, rii = 0) restricts on the
1
1
diagonal algebra D to the exact classical heat-bath Markov chain (κcl
BE = 2 + πmin > 2 ).
While adding diagonal dephasing rii = πi yields the generalized depolarizing semigroup
Lσ (X) = Tr(σX)I − X (which stays strictly above + 12 ), removing diagonal dephasing crashes
cb
κcb
BE (LKN (π) ) from its unique tracial maximum at σ = I/N all the way to inf π κBE (LKN (π) ) =
− 12 for every N ≥ 3.
• Secularization-induced sign flip on LQn (a, b) and Ising Q2 (β) criticality (Section 5):
P
True non-interacting thermal qubits Ltens = nk=1 I ⊗(k−1) ⊗ La,b ⊗ I ⊗(n−k) (degenerate Bohr
a+b
frequencies, coherent spectator jumps) tensorize identically to κcb
BE (Ltens ) = 2 > 0 [2, 8].
Breaking Bohr-frequency degeneracy into the secularized edge-resolved thermal hypercube
3a+b
Davies graph LQn (a, b) preserves the identical classical dynamics on D (κcl
BE = 2 > 0) yet
flips κcb
BE (LQn (a, b)) strictly negative at b/a > 5 (n = 2, via pure 1 × 1 coherence) and at
2n−1
(b/a)c (n) = 2n−1
(n ≥ 3, via Cartan collapse). On the interacting 2-spin Ising model Q2 (β),
−1
every detailed-balance dynamics shares βc (Q2 ) = 12 ln 2 and β× (Q2 ) = ln 2.
• Chiral destruction and all-n ≥ 5 flatness (Section 6): Breaking detailed balance
⃗ n (p, 1 − p) strictly destroys curvature as s = pq decreases on C
⃗ 3 and
on directed cycles C
⃗
C4 down to 0 at the unidirectional limit p = 1 (ρi = 0), and yields exact rank-1 flatness
⃗
κcb
BE (Cn (p, 1 − p)) ≡ 0 for all n ≥ 5 and all p ∈ [0, 1].
• W (F4 ) thermal tricritical symmetry breaking vs. full F4 (z) enhancement (Section 7): On the self-dual 48-root W (F4 ) RG bridge GRG (F4 ; α, β) [11], complete 14D
W (B3 ) diagonalization proves z ↔ 1/z duality and the unconditional global equivalence
κcb
BE > 0 ⇐⇒ Pvec (α, β) > 0 ∧ Ntriv (β, α) > 0 for all 0 < β ≤ α, revealing a tricritical
9
crossover at g× ≈ 4.48 between the long-shell 3D vector irrep Qvec (L) (zcvec (∞) = 13
) and
71
triv
the short-shell 1D trivial irrep Qtriv (S) (zc (∞) = 72 ), plus unconditional all-temperature
√

∗
Glauber positivity on both shells for all 0 < g ≤ gGlauber
= 27+1927449 ≈ 0.590144, contrasting
with monotonic thermal enhancement on full F4 (z).

3


2

Preliminaries: Complete Bakry–Émery Curvature and the
Choi Matrix

Let V = {0, . . . , N − 1} with N ≥ 2, and let R = (rij )i,j∈V be any matrix of non-negative
P
transition rates with rii = 0. Define the out-degrees di := j̸=i rij , out-neighborhoods N + (i) :=
{j ̸= i : rij > 0}, and local 2-cycle reciprocities
ρi := (R2 )ii =

X

rim rmi ≥ 0.

(3)

m̸=i

The dephasing-free diagonal-basis Heisenberg Lindblad (Davies) generator LR : MN (C) → MN (C)
in (1) satisfies LR (I) = 0, preserves the Cartan subalgebra D = span{Eii }, and acts on matrix
units Eab by
LR (Eaa ) =

X

ria Eii − da Eaa ,

LR (Eab ) = −

i̸=a

da + db
Eab
2

(a ̸= b).

(4)

Notice that (4) holds for arbitrary directed rates R, with no symmetry assumption. The carré du
champ and iterated carré du champ sesquilinear forms are defined on MN (C) ⊗ Md (C) (extending
LR as LR ⊗ idd ) by
2Γ(X, Y ) := LR (X ∗ Y ) − LR (X)∗ Y − X ∗ LR (Y ),

(5)

2Γ2 (X, Y ) := LR (Γ(X, Y )) − Γ(LR (X), Y ) − Γ(X, LR (Y )).

(6)

Definition 2.1 (Complete Bakry–Émery Curvature). The generator LR satisfies complete Bakry–
Émery curvature CDcb (κ, ∞) if Γ2 (X, X) ≥ κ Γ(X, X) in MN (C) ⊗ Md (C) for all d ≥ 1 and all
X ∈ MN (C) ⊗ Md (C). The optimal constant is κcb
BE (LR ) := sup{κ ∈ R : CDcb (κ, ∞) holds}.
Expanding X = a,b Eab ⊗ Xab and evaluating ⟨ψ, (Γ2 − κΓ)(X, X)ψ⟩ for arbitrary ψ =
N
d
p ep ⊗ ψp ∈ C ⊗ C gives
P

P

⟨ψ, F (X, X)ψ⟩ =

d X X
X

F (Eab , Ecd′ )pq (Xab ψp )k (Xcd′ ψq )k

k=1 a,b,p c,d′ ,q

for F ∈ {Γ, Γ2 }. At auxiliary dimension d = N , taking ψp := ep ∈ CN and setting (Xab )1p :=
3
w(a,b,p) (with all remaining rows zero) realizes every vector w ∈ CN freely across all N 3 triples
(a, b, p) ∈ V 3 . Therefore CDcb (κ, ∞) is equivalent to positive semidefiniteness of the N 3 × N 3
real symmetric Choi operator pencil MΓ2 − κ MΓ ⪰ 0, where
(MΓ2 )(a,b,p),(c,d′ ,q) := Γ2 (Eab , Ecd′ )pq .

(MΓ )(a,b,p),(c,d′ ,q) := Γ(Eab , Ecd′ )pq ,

(7)

(A posteriori, because no decoupled block in Theorem 3.1 repeats the pair (a, b), each individual
extremal eigenvector of (7) can in fact be realized at d = 1 as well; d = N guarantees full Choi
freedom a priori.)

3

The Universal Asymmetric Non-Tracial Quantum BSM Master
Equation

We now prove that for every directed rate matrix R = (rij )i̸=j ≥ 0, the N 3 × N 3 Choi pencil (7)
decouples orthogonally into N Schur-reduced Cartan blocks and N (N − 1)2 pure 1 × 1 coherence
sectors.

4


Theorem 3.1 (Universal Asymmetric / Non-Tracial Quantum BSM Master Equation). Let
P
R = (rij )i̸=j ≥ 0 be any finite-state transition-rate matrix with out-degrees di = j̸=i rij , 2-cycle
reciprocities ρi = (R2 )ii , and at least one positive rate. Define the nonlocal reciprocity factor at
each vertex w ∈ V by

θw (R) :=



0,




 1

ρw = 0,
ρw > 0 and ∃ m ̸= w with ρm = 0,

,

ρw



1
1


− 2
,


ρw
ρw Sharm (R)

ρm > 0 ∀m ∈ V,

X 1

Sharm (R) :=

m∈V

ρm

(8)
.

Then the N 3 × N 3 Choi pencil (MΓ , MΓ2 ) decomposes orthogonally into:
1. N Cartan–coherence vertex blocks M (w) (R) (w ∈ V ): For each w ∈ V with |N + (w)| > 0,
M (w) (R) is the |N + (w)| × |N + (w)| real symmetric matrix indexed by j, j ′ ∈ N + (w) given by
(w)

M (w) (R) = Mbare (R) −

2

X
+ (w)
k∈{w}∪N
/

(R2 )

wk

v (w,k) (v (w,k) )T − 2 θw (R) u(w) (u(w) )T ,

(9)

(R2 )wk >0
(w)

where the 1-hop bare matrix Mbare (R) has entries
3dj − dw
(R2 )wj
+ rwj +
,
2
2rwj
rwj rwj ′ − rwj rjj ′ − rwj ′ rj ′ j
(w) 
Mbare jj ′ =
√
rwj rwj ′
(w) 

Mbare jj =

(10)
(j ̸= j ′ ),

(11)

and the 2-hop and nonlocal coherence rank-1 vectors have coordinates
(w,k)

vj

=

√

rwj rjk ,

(w)

uj

=

√

rwj rjw

(j ∈ N + (w)).
1/2

(12)
1/2

Equivalently, in square-root-free rational congruence form S (w) (R) := Dw M (w) (R)Dw with
Dw := diag(rwj )j∈N + (w) , the pencil M (w) (R) − κI has the exact same Sylvester inertia as
S (w) (R) − κDw .
2. N (N − 1)2 pure 1 × 1 off-diagonal coherence sectors: Each triple (a, b, p) ∈ V 3 with
a ̸= b, p ̸= b, and rpb > 0 decouples as a 1 × 1 block with exact curvature eigenvalue
κa,b,p (R) = da +

db − dp (R2 )pb
+
.
2
2rpb

(13)

Consequently, whenever MΓ ̸= 0,


κcb
BE (LR ) = min




min

w∈V
|N + (w)|>0

λmin M (w) (R) ,


min κa,b,p (R) .


a̸=b, p̸=b
rpb >0

(14)

∗ E ′ = δ E ′.
Proof. We compute Γ(Eab , Ecd′ ) and Γ2 (Eab , Ecd′ ) directly from (4)–(6), using Eab
ac bd
cd
Case 1: Pure off-diagonal triples (a, b, p) with a =
̸ b and p ̸= b. For any diagonal matrix unit
∗ E = δ E and E ∗ L (E ) = P
Ecc (c = d′ ), Eab
cc
ac bc
cc
i̸=c ric δai Ebi − dc δac Ebc , so both Γ(Eab , Ecc )
ab R
and Γ2 (Eab , Ecc ) are linear combinations of Eba (supported solely at row p = b!). Similarly, for
∗ E ′ = δ E ′ is supported solely at (b, d′ ), again requiring p = b. Thus
c=
̸ d′ with d′ ̸= b, Eab
ac bd
cd

5


any triple (a, b, p) with p ̸= b decouples orthogonally from every other triple in both MΓ and
∗ E = E and (4) give
MΓ2 . On (a, b, p) itself, Eab
ab
bb
Γ(Eab , Eab ) =


1
da
1X
LR (Ebb ) + (da + db )Ebb =
rib Eii + Ebb ,
2
2 i̸=b
2

b
so Γ(Eab , Eab )pp = 12 rpb (p ̸= b). Applying LR once more and using LR (Eab ) = − da +d
2 Eab yields

2Γ2 (Eab , Eab )pp = LR (Γ(Eab , Eab ))pp + (da + db )Γ(Eab , Eab )pp




1 X
rpk rkb + (2da + db − dp )rpb  .
= 
2 k̸=p,b
Dividing by 2Γ(Eab , Eab )pp = rpb produces (13) (valid both for a ̸= p and for a = p ̸= b).
Case 2: Cartan–coherence block B (w) (w ∈ V ). The remaining triples partition cleanly by
vertex w ∈ V into the (2N − 1)-dimensional subspaces
B (w) := span {(j, j, w) : j ∈ V } ∪ {(w, m, m) : m ∈ V \ {w}} .


Direct evaluation of (5) shows that the constant vector 1w := j∈V e(j,j,w) lies in ker MΓ ∩
ker MΓ2 . Modulo 1w , introduce the (2N − 2)-element basis consisting of: (i) active neighbors
ej := e(j,j,w) (j ∈ N + (w)); (ii) non-neighbors nk := e(k,k,w) (k ∈
/ {w} ∪ N + (w)); and (iii)
coherence difference modes km := e(w,m,m) − e(w,w,w) (m ∈ V \ {w}). In this basis, MΓ |B(w) /1w =

diag ( 12 rwj )j∈N + (w) , 0, 0 , so the active range is purely span{ej : j ∈ N + (w)} while ker MΓ is
spanned by {nk } and {km }. Evaluating MΓ2 in this basis via (4)–(6) yields exact block separation
inside ker MΓ :
P

(MΓ2 )nk ,nk′ = 14 δkk′ (R2 )wk ,

(MΓ2 )nk ,km = 0,

(MΓ2 )km ,km′ = 14 (δmm′ ρm + ρw ),

(MΓ2 )ej ,nk = − 21 rwj rjk ,
(w)

(MΓ2 )ej ,km = + 12 rwj rjw ,

(w)

1/2

(w)

1/2

while the active block (MΓ2 )ej ,ej ′ equals 12 (Sbare )jj ′ with Sbare = Dw Mbare Dw given by (10)–
(11).

Taking the Schur complement of the kernel block K = diag 14 (R2 )wk ⊕ Kcoh with Kcoh :=
1
T
4 (diag(ρm )m̸=w + ρw 11 ):
rwj r

′r

r ′

(w)

wj jk j k
• Each non-neighbor k with (R2 )wk > 0 subtracts
from 12 Sbare (if (R2 )wk = 0, then
(R2 )wk
rwj rjk = 0 for all j, so the cross column vanishes).

• Because (MΓ2 )ej ,km = 12 rwj rjw is independent of m, the coherence Schur complement requires
+
only 1T Kcoh
1. When ρm > 0 for all m ∈ V , Sherman–Morrison gives (Lean Theorem 24)
1

T

diag(ρm )m̸=w + ρw 11

T −1

1 =

−1
m̸=w ρm

P

1 + ρw

−1
m̸=w ρm

P

=

1
1
− 2
.
ρw
ρw Sharm (R)

If ρw > 0 and Z := {m =
̸ w : ρm = 0} is nonempty, then Kcoh v = 14 ρw |Z|1 for the indicator
v = 1Z (with ker Kcoh = 1⊥
Z if |Z| ≥ 2), so 1 ∈ ran(Kcoh ) and the Moore–Penrose pseudoinverse
+
+
satisfies Kcoh
1 = ρw4|Z| 1Z , yielding 1T Kcoh
1 = ρ4w (matching Sharm → ∞ in (8)). Finally, if
ρw = 0, then rwj rjw = 0 for every j ∈ N + (w), so the cross-coupling vanishes identically and
θw (R) = 0.
−1/2

Multiplying the resulting Schur complement by 2Dw

−1/2

(·)Dw

produces (9)–(14).

2
Remark 3.2 (Symmetry Recovery and Unidirectional Limit). When rij = rji , we have ρi = m rim
and (9)–(13) reduce verbatim to the symmetric tracial BSM master equation of [9]. Conversely,
on any purely unidirectional network (no 2-cycles, so ρi = 0 for all i ∈ V ), the entire nonlocal
quantum coherence penalty vanishes identically (θw ≡ 0).

P

6


4

Dephasing-Removal Negative Collapse on Complete Thermal
Graphs LKN (π)

For any full-rank invariant distribution π = (π1 , . . . , πN ) ∈ ∆◦N −1 (σ = diag(π1 , . . . , πN )), consider
the dephasing-free complete-graph thermal jump Davies generator LKN (π) := LR in (1) with offdiagonal rates rij = πj (i =
̸ j) and rii = 0. It satisfies detailed balance πi rij = πi πj =
πj rji , restricts on the diagonal Cartan algebra D to the exact classical heat-bath Markov chain
1
1
LKN (π) |D (D) = Tr(σD)I−D (with classical Bakry–Émery curvature κcl
BE (LKN (π) ) = 2 +πmin > 2 ),
πa +πb
and acts on off-diagonal matrix units by LKN (π) (Eab ) = −(1 − 2 )Eab (so its full spectral gap
π ↓ +π ↓

is λgap (LKN (π) ) = 1 − 1 2 2 ∈ [ 21 , 1 − N1 ], where π1↓ ≥ π2↓ are the two largest weights).
By contrast, the generalized depolarizing semigroup Lσ (X) = Tr(σX)I − X includes the N
√
diagonal pure-dephasing jump operators πi Eii (rii = πi > 0), giving Lσ (Eab ) = −Eab and
λgap (Lσ ) ≡ 1. As we now prove, removing those N diagonal dephasing jumps—leaving the
classical Markov chain on D completely unchanged—triggers a dramatic negative-curvature
collapse for every N ≥ 3.
Theorem 4.1 (Exact Curvature, Tracial Optimality, and Universal − 12 Collapse of LKN (π) ).
P
1
Let N ≥ 2 and π = (π1 , . . . , πN ) ∈ ∆◦N −1 with πmax := maxi πi and Sharm (π) := N
m=1 πm (1−πm ) .
Then:
1. Exact Universal Closed Form: For every N ≥ 2 and every π ∈ ∆◦N −1 ,
κcb
BE (LKN (π) ) =

1
2
− πmax +
.
2
(1 − πmax ) Sharm (π)

(15)

1
◦
2. Qubit Invariance (N = 2): For N = 2, κcb
BE (LK2 (π) ) ≡ + 2 for all π ∈ ∆1 .

3. Unique Global Tracial Maximum (N ≥ 3): For every N ≥ 3, κcb
BE (LKN (π) ) is uniquely
maximized on ∆◦N −1 at the uniform state πunif = (1/N, . . . , 1/N ):
cb
κcb
BE (LKN (π) ) ≤ κBE (LKN (πunif ) ) =

1
2
1
−
+ 2,
2 N
N

(16)

with equality if and only if π1 = · · · = πN = 1/N .
4. Universal − 21 Negative Infimum and Phase Threshold (N ≥ 3): For every N ≥ 3:
1
1
◦
cb
• κcb
BE (LKN (π) ) > − 2 for all π ∈ ∆N −1 , and κBE (LKN (π) ) > 0 whenever πmax ≤ 2 .
1
• For every fixed p ∈ ( 12 , 1), inf{κcb
BE (LKN (π) ) : πmax = p} = 2 − p < 0; consequently,

inf

π∈∆◦N −1

κcb
BE (LKN (π) ) = −

1
2

(∀N ≥ 3),

attained along hierarchical Gibbs sequences π = (1 − ε, ε − δ, δ, . . . ) with 0 < δ ≪ ε → 0+ .
cb
• On the symmetric 2-level Gibbs state π0 = p, π1 = · · · = πN −1 = N1−p
−1 , κBE (LKN (π) )
1
crosses zero at a unique threshold pc (N ) ∈ ( 2 , 1) (pc (3) ≈ 0.868005, pc (4) ≈ 0.672570,
2

3−(N −1)
pc (5) ≈ 0.602979, pc (10) ≈ 0.522871, with limp→1− κcb
BE = 2(1+(N −1)2 ) < 0).

Proof. For rij = πj (i ̸= j, rii = 0), KN has no 2-hop non-neighbors, di = 1 − πi , ρi = πi (1 − πi ),
and (R2 )wj = πj (1 − πw − πj ) for j ̸= w. Substituting into (10)–(11):
(w) 

Mbare jj =

3(1 − πj ) − (1 − πw )
1 − πw − πj
3
+ πj +
= − πj ,
2
2
2

7

√
(w) 
Mbare jj ′ = − πj πj ′ .


√
(w)
(w)
Hence Mbare = 32 I − v (w) (v (w) )T , where vj = πj satisfies ∥v (w) ∥2 = 1 − πw . Moreover,
√
(w)
(w)
uj = rwj rjw = πw vj is collinear with v (w) , so the entire Cartan block is a scalar multiple of
the identity minus a rank-1 matrix:
M (w) (LKN (π) ) =

3
2
I − 1 + 2πw
2


1
1
− 2
ρw
ρw Sharm (π)


v (w) (v (w) )T .

Its eigenvalues are 23 (on (v (w) )⊥ ) and, along v (w) (using ρw = πw (1 − πw )),
f (πw ) :=

2
1
2
3
− (1 − πw ) − 2πw +
= − πw +
.
2
(1 − πw )Sharm (π)
2
(1 − πw )Sharm (π)

Meanwhile, every 1 × 1 off-diagonal coherence scalar (13) evaluates to
κa,b,p (LKN (π) ) = (1 − πa ) +

3
1
πp − πb 1 − πp − πb
+
= − πa − πb ≥ .
2
2
2
2

Minimizing vertex w (Lean Theorem 1): For any two distinct indices a ̸= b with x := πa >
y := πb (x + y ≤ 1),
f (x) − f (y) = (x − y)


2
−1 .
(1 − x)(1 − y)Sharm (π)


1
1
+ y(1−y)
, we obtain
Since Sharm (π) ≥ x(1−x)

(1 − x)(1 − y)Sharm (π) ≥

1−y 1−x
(x + y)(1 − x − y)
+
= 2+
≥ 2,
x
y
xy

with strict inequality for all N ≥ 3 (as x + y < 1 and Sharm has at least one additional positive
term). Thus f (πa ) < f (πb ) whenever πa > πb , so minw f (πw ) = f (πmax ).
Cartan dominance over 1 × 1 coherence (Lean Theorems 2–3): For N = 2, π1 (1 − π1 ) =
2
π2 (1 − π2 ) implies Sharm (π) = π1 (1−π
, so f (πmax ) = 12 − πmax + πmax ≡ 12 = min κa,b,p . For
1)
N ≥ 3, πmax ≥ 1/N and Cauchy–Schwarz yield
πmax (1 − πmax )Sharm (π) = 1 + πmax (1 − πmax )

X
m̸=wmax

> 1 + πmax (N − 1)2 ≥ 1 +

1
πm (1 − πm )

(N − 1)2
> 2,
N

2
whence (1−πmax )S
< πmax and f (πmax ) < 21 ≤ κa,b,p . This proves (15) and (2).
harm (π)
Global tracial maximum (Lean Theorems 4–5): Fix p = πmax ∈ [ N1 , 1) and N ≥ 3. Because
1
t 7→ t(1−t)
is strictly convex on (0, 1), Jensen’s inequality on the N − 1 remaining coordinates

(with mean N1−p
−1 ) yields
Sharm (π) ≥ Ssym (p, N ) :=

1
(N − 1)3
+
,
p(1 − p) (1 − p)(N − 2 + p)

cb
with equality iff πm = N1−p
−1 for all m ̸= wmax . Hence κBE (LKN (π) ) ≤ κsym (p, N ). Writing
−1)
N = m + 3 (m ≥ 0) and p = 1+t(N
(t ∈ [0, 1)), direct algebraic factorization (Lean Theorems 4–
N
5) gives

(N − 2)(N p − 1)(N 3 p − N 2 p + N p + N − 2)
N 2 (N 3 p − 3N 2 p + 3N p + N − 2)
t(m + 1)(m + 2)2 ((m2 + 5m + 7)t + m + 4)
,
=
N 2 (m + 2)2 (m + 3) + t(m + 1)(m + 2)(m2 + 3m + 3)

κunif (N ) − κsym (p, N ) =

8


which is strictly positive for all t ∈ (0, 1) and m ≥ 0, proving (16).
Universal − 12 infimum and 2-level threshold (Lean Theorems 6–8): Since πmax < 1 and
1
1
cb
Sharm (π) > 0, (15) gives κcb
BE (LKN (π) ) > 2 − 1 = − 2 always, and κBE (LKN (π) ) > 0 whenever
πmax ≤ 21 . For any N ≥ 3 and any fixed p ∈ ( 12 , 1), letting πN = δ → 0+ drives Sharm (π) ≥ 1δ → ∞,
1
1
−
cb
so κcb
BE (LKN (π) ) → 2 − p < 0; letting p → 1 gives inf π κBE (LKN (π) ) = − 2 . On the symmetric
2-level Gibbs state, the numerator polynomial PHB (N, p) satisfies PHB (N, 12 ) = 8N − 12 > 0
and PHB (N, 1) = −(N 3 − 3N 2 + 2) < 0 for all N ≥ 3 (Lean Theorem 7), with certified roots
6725 6726
6029 603
868 8681
, 10000 ), pc (4) ∈ ( 10000
, 10000 ), pc (5) ∈ ( 10000
, 1000 ) (Lean Theorem 8).
pc (3) ∈ ( 1000
Remark 4.2 (Sharp Contrast with Generalized Depolarizing Lσ (X) = Tr(σX)I − X). Adding
√
the N diagonal pure-dephasing jump operators πi Eii (rii = πi ) converts LKN (π) into Lσ (X) =
P
E(X) − X, where E(X) := IN ⊗ N
i=1 πi Xii is the conditional expectation on MN (Md (C)),
without altering the diagonal restriction on D. Writing Y := X − E(X) (so E(Y ) = 0 and
Lσ (X) = Lσ (Y ) = −Y ), direct expansion gives Γ(X, X) = 12 (E(Y ∗ Y ) + Y ∗ Y ) and Γ2 (X, X) =
PN
1
∗
∗
∗
∗
k=1 πk Akk , we have
4 (3E(Y Y ) + Y Y ). Writing A := Y Y = Z Z ∈ MN (Md (C))+ and B :=
−1
0 ≤ πi Aii ≤ B for every i, so weighted Cauchy–Schwarz with ci = πi yields
⟨v, Y ∗ Y v⟩ =

N
X

2

Zi vi

≤

i=1

N
N
X
1 X

π
i=1 i

πi ⟨vi , Aii vi ⟩ ≤

i=1

N
X
1

π
i=1 i

⟨v, E(Y ∗ Y )v⟩

−1
∗
for every v = i ei ⊗ vi ∈ CN ⊗ Cd , i.e., Y ∗ Y ≤ ( N
i=1 πi )E(Y Y ) in Loewner order for all d ≥ 1.
P
−1 −1
3−2κ
1−2κ
Consequently, Γ2 (X, X)−κΓ(X, X) = 4 E(Y ∗ Y )+ 4 Y ∗ Y ≥ 0 for κ = 12 + 1+ N
,
i=1 πi
proving unconditionally that

P

P

κcb
BE (Lσ ) ≥

1
1
1
>
+
PN
−1
2 1 + i=1 πi
2

(∀N ≥ 2, ∀σ ∈ ∆◦N −1 ).

Direct N 3 × N 3 exact rational Choi certification in Suite 2b confirms this complete healing
3
1
11
7
17
cb
cb
quantitatively: κcb
BE (LI/2 ) = 4 (vs. 2 ), κBE (LI/3 ) = 18 (vs. 18 ), κBE (Ldiag(3/5,3/10,1/10) ) = 30
151
999 999 1
1
(vs. 1010
), and even on the hierarchical state π = ( 1000
, 106 , 106 ) we have κcb
BE (Lσ ) > 2 whereas
497
κcb
BE (LK3 (π) ) < − 1000 .

5

Secularization-Induced Sign Flip on Thermal Hypercubes and
Ising Q2 Criticality

For n genuinely non-interacting thermal qubits, the tensor-product semigroup Pt⊗n = (etLa,b )⊗n
P
has generator Ltens := nk=1 I ⊗(k−1) ⊗ La,b ⊗ I ⊗(n−k) with spectator-coherent jump operators
(k)
Lα = I ⊗(k−1) ⊗ Eα ⊗ I ⊗(n−k) (arising from exact Bohr-frequency degeneracy across all 2n−1
(k)
spectator configurations). Because [Lα , L(m) ] = 0 for k ̸= m, direct commutator expansion gives
2Γtens
2 (X, X) =

n
X
k=1

≥

(k)

2Γ2 (X, X) +

(m)

(m)

∗
(k)
[Lβ , [L(k)
α , X]] [Lβ , [Lα , X]]

XX
k̸=m α,β

a + b tens
2Γ (X, X),
2

a+b
so genuine non-interacting thermal qubits tensorize identically to κcb
BE (Ltens ) = 2 > 0 for all
n ≥ 1 and a, b > 0 (consistent with [2, 8] and certified directly at n = 2, a = 1, b = 7 in Suite 3b).
Now suppose weak generic energy splittings lift the n-qubit Bohr-frequency degeneracy so
that the rotating-wave (secular) approximation resolves each single-spin flip into an edge-specific
jump operator Exy along the hypercube Qn = {0, 1}n , producing the secularized edge-resolved
thermal hypercube Davies generator LQn (a, b) in (1) (rate a for 0 → 1, rate b for 1 → 0). On

9


(a) Dephasing-Free KN(π): Tracial Max & − 12 Collapse

(b) Secularized Qn (a, b) Collapse vs. Tensor tens
Tensor tens (all n): (1 + b/a)/2 > 0

Tracial global max σ = I/N

0.2

0.0
cb
Negative phase (κBE
< 0)

−0.2

N = 2 (qubit)

N=5

N=3
N=4

N = 10

−0.4

0.6

0.8

Ising Q2: βc = 12 ln 2, β × = ln 2

0
n = 3 kink (b/a = 12)

−2

−4

0.4

Secularized Q4 : Cartan 8/7

n = 2 coh. zero (b/a = 5)

Hierarchical infimum − 12 (∀N ≥ 3)

0.2

Secularized Q3 : Cartan 2, kink 12

2
cb
Normalized curvature κBE
/a

0.4
cb
Complete curvature κBE
(KN(π))

b
Secularized Q2 : min( 12 , 52 − 2a
)

πmax ≤ 12 ⇒ κ > 0

Ising Q2 kink (b/a = 4)

1.0

2

Ground-state population p = πmax (2-level Gibbs state)

4

6

8

10

12

14

Boltzmann rate ratio b/a = e βΔ (or e 2β for Ising Q2)

Figure 1: (a) Complete curvature κcb
BE (LKN (π) ) of the dephasing-free complete-graph thermal
jump generator on 2-level Gibbs states vs. ground-state population p = πmax : constant + 12 for
N = 2, unique global maximum at σ = I/N and negative collapse for all N ≥ 3, approaching
the universal hierarchical infimum − 12 (whereas Lσ with rii = πi stays > 12 ). (b) Secularized
a+b
edge-resolved thermal hypercube LQn (a, b) collapse vs. exact tensorization κcb
BE (Ltens ) = 2 > 0
of genuine non-interacting qubits, alongside the interacting 2-spin Ising model Q2 (β).
the diagonal algebra D, LQn (a, b)|D = Ltens |D has identical classical dynamics and tensorizing
3a+b
1
classical curvature κcl
BE (LQn (a, b)) = 2 > 0. At infinite temperature (a = b = 2 ), secularization
−n
cb
reduces curvature exponentially to κBE (Qn ) = 2 > 0 [9]. At any finite temperature (b > a > 0),
secularization drives κcb
BE (LQn (a, b)) strictly negative!
Theorem 5.1 (Secularization-Induced Sign Flip on LQn (a, b) and Universal Ising Q2 Criticality).
Let b ≥ a > 0 be the downward and upward single-bit transition rates (Boltzmann ratio b/a =
eβ∆ ≥ 1).
a+b
cb
1. Single Thermal Qubit (n = 1): κcb
BE (La,b ) = 2 > 0 for all a, b > 0 (matching κBE (Ltens ) =
a+b
3a+b
cl
2 for all n ≥ 1), strictly smaller than the classical curvature κBE (La,b ) = 2 .

2. Secularized Edge-Resolved Thermal Hypercube LQn (a, b) (all n ≥ 2): For every n ≥ 2
and every b ≥ a > 0,


κcb
BE (LQn (a, b))



= min





a
−
2
|


1
1
− n−1 b
2 2


{z

}

ground-state Cartan block M (0)

1
1
n+
a− b
2
2


|

{z

,

}



.



(17)

pure 1×1 coherence κ0, 1⊕e1 , 1

In particular:
• For n = 2, λmin (M (0) ) = a2 > 0 at all temperatures, yet the pure 1 × 1 coherence sector
5a−b
drives κcb
BE (LQ2 (a, b)) = 2 < 0 for all b/a > 5 (β∆ > ln 5).
• For every n ≥ 3, the ground-state Cartan block turns strictly negative at the exponentially
2n−1
1
shrinking critical ratio (b/a)c (n) = 2n−1
(βc (n)∆ = ln 1 + 2n−1
), and the 1 × 1
−1
−1
coherence sector overtakes the Cartan block at the exact crossover ratio (b/a)× (n) =n · 2n−1 .
β∆ − 1)−1 .
Thus at any fixed β > 0, κcb
BE (LQn (a, b)) < 0 for all n > 1 + log2 1 + (e
3. Universal Criticality of Interacting 2-Spin Ising Q2 (β): Consider the ferromagnetic
2-spin Ising Hamiltonian H(s1 , s2 ) = −s1 s2 on Q2 (whose interaction physically lifts Bohrfrequency degeneracy into edge-resolved jumps) with any detailed-balance single-spin-flip dynamics (r↑ = a(β) > 0, r↓ = b(β) = e2β a(β): Glauber, SQRT/Barker, or Metropolis).
10


Then

!

κcb
BE (LQ2 ,β )

e2β
, 3 − e2β ,
= a(β) min 1 −
2

(18)

yielding the dynamics-independent critical inverse temperature βc (Q2 ) = 12 ln 2 and exact
Cartan–coherence crossover β× (Q2 ) = ln 2 = 2βc (Q2 ).
2
Proof. Part (1). For N = 2 (r01 = a, r10 = b), d0 = a, d1 = b, ρ0 = ρ1 = ab, Sharm = ab
, and
1
1
2 = a+b ,
θw = 2ab
. The 1 × 1 Cartan block at w = 0 evaluates to M (0) = 3b−a
+
a
−
2(
)ab
2
2ab
2
identical to M (1) and to the two active 1 × 1 coherence scalars κ0,1,0 = κ1,0,1 = a+b
.
2
Part (2). On Qn = {0, 1}n with edge-resolved single-bit flips (0 → 1 at rate a, 1 → 0 at rate
b), Qn is triangle-free ((R2 )wj = 0 for all edges), every vertex x has identical reciprocity ρx = nab,
2n
c
so Sharm = nab
and θw = nab
where c := 1 − 2−n .
First evaluate the 1 × 1 coherence minimum (13): since (R2 )pb = 0, κx,y,p = dx + 21 (dy − dp ).
Across x ∈ Qn , minx dx = d0 = na; across edges p → y, dy − dp ∈ {a − b, b − a}, minimized at
a − b on any downward flip 1 → 0. Since n ≥ 2, taking x = 0, p = 1, y = 1 ⊕ e1 satisfies x =
̸ y
1
1
and p ̸= y, giving exact minimum (n + 2 )a − 2 b.
Next consider any vertex w ∈ Qn of Hamming weight k ∈ {0, . . . , n}, with k downward
neighbors D (rate b, reverse a, out-degree (m + 1)a + (k − 1)b) and m := n − k upward neighbors
U (rate a, reverse b, out-degree (m − 1)a + (k + 1)b). The distance-2 non-neighbors partition into
three types:

•
•

k
2
2
2 DD-vertices: (R )w,dd = 2b , subtracting b((k − 2)ID + JDD ) on D × D;

m
2
2
2 U U -vertices: (R )w,uu = 2a , subtracting a((m − 2)IU + JU U ) on U × U ;

• km DU -vertices:√ (R2 )w,du = 2ab, with v =
on U × U , and ab JDU on D × U .

√

√
ba ei + ab er , subtracting maID on D × D, kbIU

(w)

Comparing with Mbare , all off-diagonal blocks and all k, m-dependent diagonal shifts cancel
identically:


3a + b
a + 3b
(w)
(w)
Mbare − M2-hop = diag
ID ,
IU ,
(19)
2
2
recovering exact classical tensorization!
the rank-1 nonlocal quantum coherence
√ Subtracting
√
2c (w) (w) T
penalty − nab
u (u ) (where uD = ba, uU = ab), the Sk × Sm symmetry leaves eigenvalues
a+3b
3a+b
(on 1⊥
(on 1⊥
D ),
U ), and:
2
2
a
1
1−n )b.
• At k = 0 (w = 0): λ0 := a+3b
2 − 2cb = 2 − ( 2 − 2
b
1
1−n )a ≥ λ (Lean Theorem 10).
• At k = n (w = 1): 3a+b
0
2 − 2ca = 2 − ( 2 − 2
√
√
• At every intermediate weight 1 ≤ k ≤ n − 1: on span(1D / k, 1U / m), the 2 × 2 quotient
block Q(k) satisfies
√
!

2ck
2c
a
1
−
+
b(2c
−
1)
−
abkm
n
n
Q(k) − λ0 I =
.
√
2bck
− 2c
n abkm
n
2acm
Its diagonal entries are strictly positive (writing a(1− 2ck
n )+b(2c−1) = (b−a)(2c−1)+ n > 0
since 2c − 1 = 1 − 21−n ≥ 21 for n ≥ 2), and its determinant simplifies to (Lean Theorem 9)

det Q(k) − λ0 I


=

2bck
(b − a) (2c − 1) ≥ 0
n

(∀n ≥ 2, 1 ≤ k ≤ n − 1, b ≥ a > 0). (20)

Thus Q(k) ⪰ λ0 I for every k, proving (17). Comparing the two branches yields the exact crossover
(b/a)× (n) = n · 2n−1 (Lean Theorem 11).
11


Part (3). On Q2 with ground states {00, 11} (d = 2a, all edges rate a) and excited states
3
{01, 10} (d = 2b, all edges rate b), every vertex has reciprocity ρx = 2ab and θw = 8ab
. Direct
2a−b
evaluation of (9) gives 2 × 2 symmetric Cartan blocks with exact eigenvalues { 2 , 3b − a} at
{00, 11} and { 2b−a
2 , 3a − b} at {01, 10}, while the 1 × 1 coherence scalars take values {3a − b, 3b −
a, a + b}. Taking the minimum for b = e2β a ≥ a proves (18) (Lean Theorem 12).

6

Non-Reversible Chiral Cycles: Linear/Quadratic Collapse and
All-n ≥ 5 Flatness

⃗ n (p, q) (n ≥ 3,
We next break detailed balance (2) completely on the driven chiral cycle C
ri,i+1 = p ∈ [0, 1], ri,i−1 = q := 1 − p).
Theorem 6.1 (Chiral Curvature Collapse and All-n ≥ 5 Flatness). Let p ∈ (0, 1), q = 1 − p, and
⃗ n (p, q):
s := pq ∈ (0, 14 ] (with unidirectional limit p ∈ {0, 1}, s = 0). For the driven chiral cycle C
⃗ 3 (p, q): The 2 × 2 Cartan block M (0) has exact invariants
1. Triangle C
⃗ 3) =
Tr M (0) (C

3 + 5s
,
6s

⃗ 3) =
det M (0) (C

3(2 − s)
,
4

(0) ) strictly increasing in s = pq ∈ (0, 1 ] (λ′
⃗
with κcb
min (s) > 0) from
BE (C3 (p, q)) = λmin (M
4
7
1
0 (at p ∈ {0, 1}) to its reversible maximum 12 (at p = 2 ), exhibiting linear chiral collapse
−
⃗
κcb
BE (C3 (p, q)) ∼ 3pq as p → 1 .

⃗ 4 (p, q): The 2 × 2 Cartan block M (0) has exact invariants
2. Square C
⃗ 4) =
Tr M (0) (C

1 + 6s
,
4(1 − 2s)

⃗ 4) =
det M (0) (C

2s2
,
1 − 2s

1
′
⃗
with κcb
BE (C4 (p, q)) strictly increasing in s = pq ∈ (0, 4 ] (λmin (s) > 0) from 0 to its reversible
2 2
−
⃗
maximum 14 (at p = 12 ), exhibiting quadratic chiral collapse κcb
BE (C4 (p, q)) ∼ 8p q as p → 1 .

3. Universal All-n ≥ 5 Flatness: For every n ≥ 5 and every p ∈ [0, 1], the Cartan block
admits the exact rank-1 factorization
√ !
√ !

1
1
pq
q √ √ 
q
⃗ n (p, q) =
q
p
√
√
=
M (0) C
(p ∈ (0, 1)),
(21)
pq
p
p
n
n
with spec(M (0) ) = {0, n1 } (and M (0) = [0] when p ∈ {0, 1}), while all 1 × 1 coherence scalars
⃗
equal 1. Consequently, κcb
BE (Cn (p, 1 − p)) ≡ 0 identically for all n ≥ 5 and all p ∈ [0, 1].
Proof. By rotational invariance all n Cartan blocks M (w) are identical, with di ≡ 1, ρi ≡ 2s, and
⃗
θ0 = n−1
2ns for p ∈ (0, 1). For n ≥ 5, Cn has no triangles and two distinct 2-hop non-neighbors
2
(k = 2 hit solely by j = 1 with (R )0,2 = p2 , subtracting 2pE11 ; k = n − 2 hit solely by j = n − 1
with (R2 )0,n−2 = q 2 , subtracting 2qE22 ). Hence
!
√
√ !
√ !
q
1 + p − 2p
pq
pq
q
(0)
(0)
T
√
Mbare − M2-hop =
= √
= ww ,
w := √ .
pq
1 + q − 2q
pq
p
p
√
√
√
T
Meanwhile u(0) = ( p q, q p)T = pq w is parallel to w, so subtracting 2θ0 u(0) (u(0) )T = n−1
n ww
(0)

leaves (21) (Lean Theorem 15). When p = 1 (ρi = 0), N + (0) = {1} has size 1, Mbare = [2], k = 2
subtracts 2, and θ0 = 0, giving M (0) = [0] for all n ≥ 3.
For n = 3 (no non-neighbors, (R2 )01 = q 2 , (R2 )02 = p2 ) and n = 4 (single common nonneighbor k = 2 with (R2 )02 = 1 − 2s), direct substitution into (9) yields the stated exact traces
7
and determinants, with every 1 × 1 coherence scalar ≥ 1 > 12
and positive discriminant on (0, 14 ]
(Lean Theorems 13–14). To prove strict monotonicity λ′min (s) > 0 on (0, 14 ]:
12


(a) Chiral Curvature Collapse & All-n ≥ 5 Flatness on C⃗ n
7 , ∼ 3pq)
C⃗ 3(p, 1 − p) (peak 12

C⃗ 4(p, 1 − p) (peak 14 , ∼ 8p 2q 2)

9
SQRT Qvec(L) = 0 ( → 13
)

7
Reversible max p = 12 : 12

SQRT Qtriv(S) = 0 ( → 71
)
72
Glauber Qvec(L) = 0

C⃗ n(p, 1 − p), ∀n ≥ 5: κ ≡ 0

Boltzmann ratio z = πL/πS = e −βΔ

cb
Complete curvature κBE
(C⃗ n(p, 1 − p))

0.6

(b) W(F4) RG Bridge: Qvec(L) vs. Qtriv(S) Crossover
2.5

0.5

0.4

0.3

0.2
Quadratic collapse ∼ 8p 2q 2

0.1

2.0

1.5

*
gGlauber
≈ 0.590
(all-T positive)

Positive RG phase (κ > 0, z ↔ 1/z)

1.0

0.5
Tricritical g× ≈ 4.48

Unidirectional p = 1 (ρi = 0): κ = 0

0.0

Dipole g = 27
(zc ≈ 0.483)
10

0.0
0.0

0.2

0.4

0.6

0.8

1.0

1

Forward transition probability p (q = 1 − p)

2

3

4

5

6

7

8

Inter-shell RG coupling g

⃗
Figure 2: (a) Exact chiral curvature κcb
BE (Cn (p, 1 − p)) vs. forward drift p: reversible peaks at
1
7
1
⃗
⃗
p = 2 ( 12 on C3 , 4 on C4 ) decrease strictly to 0 linearly (∼ 3pq) and quadratically (∼ 8p2 q 2 )
at the unidirectional limit p ∈ {0, 1}, while all n ≥ 5 cycles remain identically flat (κcb
BE ≡ 0).
(b) Exact thermal phase diagram of the self-dual 48-root W (F4 ) RG bridge GRG (F4 ; g, z) in the
(g, z) plane: exact z ↔ 1/z self-dual positive dome bounded by the competing curves Qvec (L) = 0
9
71
(→ 13
) and Qtriv (S) = 0 (→ 72
), meeting at the tricritical crossover g× ≈ 4.48, with unconditional
∗
all-temperature Glauber positivity for all 0 < g ≤ gGlauber
≈ 0.590144.
⃗ 3 , let F3 (s, λ) := λ2 − 3+5s λ + 3(2−s) = 0. At λ = λmin (s) < 1 Tr M (0) , we have ∂λ F3 < 0
• On C
6s
4
2
2
3 2
1
(0) and F (s, 3 s2 ) = 9s4 −5s2 −6s+6 > 0 for all s ∈ (0, 1 ]
and ∂s F3 = 2λ−3s
.
Since
s
<
Tr
M
3
2
2
2
4
4
4s2
(Lean Theorem 27), we have λmin (s) > 32 s2 , hence ∂s F3 > 0 and λ′min (s) = −∂s F3 /∂λ F3 > 0.
⃗ 4 , let G4 (s, λ) := 4(1 − 2s)λ2 − (1 + 6s)λ + 8s2 = 0. Eliminating λ2 via G4 = 0 gives
• On C
(1 − 2s)∂s G4 = 8(2s(1 − s) − λ) while ∂λ G4 < 0 at λ = λmin (s). Since G4 (s, 2s(1 − s)) =
−2s(1 − 2s)(1 − 5s + 16s2 − 8s3 ) < 0 for all s ∈ (0, 14 ] (Lean Theorem 28), the intermediate value
2s(1 − s) lies strictly between λmin (s) and λmax (s), so λmin (s) < 2s(1 − s), whence ∂s G4 > 0
and λ′min (s) > 0.

7

Thermal Symmetry Breaking on the Self-Dual W (F4 ) RG
Bridge vs. Full F4 (z) Enhancement

In [11], deleting the 72 symmetry-breaking 90◦ short-short edges of the 48-root F4 system produced
the self-dual W (F4 ) renormalization-group shell-coupling bridge GRG (F4 ; g): two isomorphic
24-root D4 shells (long roots L and short roots S, intra-shell weight 12 ) coupled by 6 inter-shell
edges per root of weight g > 0, achieving a +126% efficiency boost over unweighted F4 and
+73% over pure D4 at the dipole peak g = 27
10 . We now turn on a finite shell energy splitting
∆ = EL − ES with Boltzmann ratio z := πL /πS = e−β∆ ∈ (0, ∞), yielding asymmetric inter-shell
transition rates rLS = α > 0 and rSL = β > 0 satisfying detailed balance zα = β (SQRT rates:
√
√
2g
2gz
α = g/ z, β = g z; Glauber rates: α = 1+z
, β = 1+z
).
Theorem 7.1 (Complete 14D W (B3 ) Decomposition and Thermal Symmetry Breaking of
GRG (F4 ; α, β)). Let GRG (F4 ; α, β) have intra-shell rate 12 on ALL + ASS60 and inter-shell rates α
on ALS , β on ASL (α, β > 0).

13


1. Exact Thermal Self-Duality: Swapping the long and short shells exchanges (α, β) ↔ (β, α),
∼ M (wL ) (β, α) and κcb (GRG (F4 ; g, z)) = κcb (GRG (F4 ; g, 1/z)) under both
so M (wS ) (α, β) =
BE
BE
SQRT and Glauber dynamics.
2. Complete 14D W (B3 ) Diagonalization: The 14 × 14 long-root block M (wL ) (α, β) at
wL = (2, 2, 0, 0) splits orthogonally under W (B3 ) into five irreducible sectors accounting for
all 14 = 2 + 6 + 2 + 3 + 1 eigenvalues:
• 1D L-irrep (x0 − x1 )(x22 − x23 ) (mult. 1): λL1 = 43 (4αβ + 8α + 9) > 0;
• 3D L-irrep {(x0 − x1 )x2 , (x0 − x1 )x3 , x22 − x23 } (mult. 3): λL3 = 41 (12αβ + 20α + 19) > 0;
2

2

;
• 2D S-irrep {21x2 =0 − 1, x2 x3 } (mult. 2): λS2 = 14αβ −6α β+15αβ+18β−6α+15
2(αβ+1)
√
√
• 1D trivial 2 × 2 block Qtriv (α, β) (mult. 1), spanned by (1L / 8, 1S / 6), recovering QRG (g)
of [11] at α = β = g, and satisfying Qtriv (α, β) ≻ 0 unconditionally for all 0 < β ≤ α;
• 3D vector 2 × 2 block Qvec (α, β) (mult. 3), spanned by the three coordinate pairs (x0 −
2 2
2
2 +43αβ+4α+36β+27
x1 , x2 , x3 ) on (L, S), with exact trace Tr Qvec = 12α β +4α β+28αβ
> 0 and
4(αβ+1)
exact determinant
Pvec (α, β)
det Qvec (α, β) =
,
(22)
4(αβ + 1)
where
Pvec (α, β) = −36α3 β 2 − 48α3 β + 52α2 β 3 + 108α2 β 2 − 21α2 β − 48α2
+ 121αβ 2 + 163αβ + 27α + 63β + 35.

(23)

Meanwhile, the minimum 1 × 1 off-diagonal
coherence scalar for α ≥ β > 0 is κoff (α, β) =

min 6 + 9β − 3α, 19
+
6β
+
3αβ
(inter-shell
vs. intra-shell coherence).
4
3. Unconditional Global Positivity Equivalence and Tricritical Thermal Phase Boundary: Across the entire half-plane 0 < β ≤ α (and symmetrically for 0 < α ≤ β via duality),
κcb
BE GRG (F4 ; α, β) > 0


⇐⇒

Pvec (α, β) > 0 and Ntriv (β, α) > 0,

(24)

where Ntriv (α, β) := 96(αβ + 1)(3αβ + 1) det Qtriv (α, β) is the 14-term polynomial governing
Qtriv (with M (wL ) (α, β) ≻ 0 ⇐⇒ Pvec (α, β) > 0 and M (wS ) (α, β) ≻ 0 ⇐⇒ Ntriv (β, α) > 0).
Consequently:
√
√
• Under SQRT rates (α = g/ z, β = g z), for every g > 0 the long-shell vector irrep
9
Qvec (L) has a unique zero-crossing zcvec (g) ∈ (0, 1) with limg→∞ zcvec (g) = 13
, while the
short-shell trivial irrep Qtriv (S) stays strictly positive for all z ∈ (0, 1] whenever 0 < g ≤
g∗triv ≈ 0.680884 (the unique positive root of 666 + 683g 2 − 3387g 4 − 2556g 6 = 0) and crosses
zero at a unique root zctriv (g) ∈ (0, 1) for every g > g∗triv , with limg→∞ zctriv (g) = 71
72 . The
two boundaries intersect at a tricritical crossover g× ≈ 4.48: for g < g× (including the
vec ∈ ( 4761 , 49 ), z vec ≈ 0.483239 > z triv ≈ 0.391756, certified
dipole peak g = 27
c
c
10 , where zc
10000 100
by (14, 0, 0) → (11, 3, 0) on M (wL ) while M (wS ) stays (14, 0, 0)), the 3D vector irrep breaks
(wL ) is (14, 0, 0) while
positivity first; for g > g× (certified at g = 10, z = 25
36 , where M
M (wS ) has already flipped to (13, 1, 0)), the 1D short-shell trivial irrep breaks positivity first,
71 72
narrowing the asymptotic strong-coupling corridor to z ∈ ( 72
, 71 ).
2g
2gz
• Under Glauber rates (α = 1+z
, β = 1+z
), setting
√
27 + 7449
∗
gGlauber :=
≈ 0.590144,
192

GRG (F4 ; g, z) satisfies BOTH Pvec (α, β) > 0 and Ntriv (β, α) > 0—hence κcb
BE > 0 on both
∗
shells—at all finite temperatures z ∈ (0, ∞) for every 0 < g ≤ gGlauber (with inf z>0 κcb
BE = 0
∗
∗
at the boundary g = gGlauber
), whereas for g = 27
>
g
symmetry
breaking
occurs
at
Glauber
10
47 12
the unique Qvec (L) root zc ∈ ( 100 , 25 ) (zc ≈ 0.470362).
14


4. Contrast with Full 48-Root F4 (z) Thermal Enhancement: Retaining the 72 90◦ shortshort edges breaks L ↔ S duality and enhances curvature upon cooling into the short-root
1
z
6
shell: under Glauber inter-shell coupling (α = 1+z
, β = 1+z
), κcb
BE (F4 ; z = 1) < 5 (≈ 1.18327)
1
19
whereas κcb
BE (F4 ; z = 5 ) > 10 (≈ 1.94809), certified unconditionally by exact rational 14 × 14
and 20 × 20 LDLT inertia.
Proof. Every vertex of GRG (F4 ; α, β) has identical reciprocity ρi = 8( 12 )2 + 6αβ = 2 + 6αβ, hence
47
θw = 48(2+6αβ)
. Because Aut(F4 ) = W (F4 ) ⋊ Z/2Z swaps long and short roots while preserving
ALL + ASS60 and transposing ALS ↔ ASL , Part (1) is immediate. Fixing wL = (2, 2, 0, 0),
its 14 neighbors split into 8 long roots {(2, 0, ±2, 0), (2, 0, 0, ±2), (0, 2, ±2, 0), (0, 2, 0, ±2)} and 6
short roots {(2, 0, 0, 0), (0, 2, 0, 0), (1, 1, ±1, ±1)}. Applying (9) symbolically and projecting onto
the five W (B3 )-irreps yields all 14 closed-form eigenpairs (verified identically by exact rational
matrix-vector multiplication S (0) u = λD0 u in Suite 5). The 2 × 2 block Qvec has entries
√
12α2 β 2 + 16α2 β + 23αβ + 16α + 7
2α(2αβ 2 + 2αβ + 3β + 2)
, (Qvec )12 = −
,
(Qvec )11 =
4(αβ + 1)
αβ + 1
2

2

and (Qvec )22 = 7αβ −3α β+5αβ+9β−3α+5
; Lean Theorem 17 verifies the exact cleared determinant
αβ+1
identity (22)–(23).
For Part (3), fix 0 < β ≤ α. First, Tr Qtriv > 0 (Lean Theorem 22), and det Qtriv (α, β) =
Ntriv (α,β)
3 4
96(αβ+1)(3αβ+1) has only two negative monomials in its 14-term expansion (−2556α β and
−3387α2 β 3 ), which pair cleanly against +2592α4 β 3 and +7560α3 β 2 via α ≥ β > 0 to prove
Ntriv (α, β) > 0 unconditionally (Lean Theorem 25), hence Qtriv (α, β) ≻ 0 for all 0 < β ≤ α.
Second, substituting α = 2β + 65 + t (t ≥ 0) into −Pvec (α, β) yields a 17-term polynomial with
every coefficient strictly positive (Lean Theorem 26), so Pvec (α, β) ≥ 0 forces α < 2β + 65 . On the
interval 0 < α ≤ 2β + 65 , both branches of κoff (α, β) are strictly positive (6 + 9β − 3α ≥ 12
5 + 3β > 0
19
and 19
+
6β
+
3αβ
>
>
0)
and
the
concave
quadratic
numerator
of
λ
is
strictly
positive
at
S
2
4
4
both endpoints α = 0 (18β + 15 > 0) and α = 2β + 65 (4β 3 + 90β 2 + 384β + 975 in homogenized
units, Lean Theorem 26). Together with λL1 , λL3 > 0 (Lean Theorem 21) and Tr Qvec > 0, this
proves M (wL ) (α, β) ≻ 0 ⇐⇒ Pvec (α, β) > 0 and κoff > 0 whenever Pvec (α, β) > 0. On the
short shell M (wS ) (α, β) = M (wL ) (β, α) with 0 < β ≤ α, Lean Theorem 29 proves unconditionally
that Pvec (β, α) > 0 and λS2 (β, α) > 0 (every negative monomial pairs cleanly against a larger
positive monomial since α ≥ β), so M (wS ) (α, β) ≻ 0 ⇐⇒ Ntriv (β, α) > 0, establishing the exact
two-sector equivalence (24).
√
For SQRT rates (α = g/u, β = gu with u = z ∈ (0, 1]), expanding u2 Pvec (g/u, gu) gives
u2 Pvec (g/u, gu) = g(52g 4 +121g 2 +63)u3 +(4g 2 +5)(27g 2 +7)u2 −3g(12g 4 +7g 2 −9)u−48g 2 (g 2 +1),
whose coefficient signs (+, +, ±, −) exhibit exactly one sign change for every g > 0. Since the value
is negative as u → 0+ and strictly positive at u = 1 (Lean Theorem 16), Descartes’ rule of signs
9
5
vec
yields a unique root uvec
c (g) ∈ (0, 1) for every g > 0, with asymptotic O(g ) limit zc (∞) = 13
(Lean Theorem 18). Analogously, expanding u Ntriv (gu, g/u) yields
u Ntriv (gu, g/u) = 864g 2 (g 2 + 1)(3g 2 + 1)u3 + 6g(432g 6 + 1260g 4 + 577g 2 + 37)u2
+ 36g 2 (121g 4 + 225g 2 + 72)u + g(666 + 683g 2 − 3387g 4 − 2556g 6 ).
Its first three coefficients are strictly positive for all g > 0, while the constant term has signs
851 6809
(+, +, −, −) in g 2 and hence a unique positive root g∗triv ≈ 0.680884 ∈ ( 1250
, 10000 ). Thus
triv
triv
Ntriv (gu, g/u) > 0 on all of (0, 1] for 0 < g ≤ g∗ , whereas for every g > g∗ the signs in u are
(+, +, +, −) with Ntriv (g, g) > 0, so Descartes’ rule yields a unique root utriv
c (g) ∈ (0, 1). Its leading
7
4
3
3
4
3
3
O(g ) balance 2592β α − 2556β α = 36β α (72β − 71α) (Lean Theorem 29) gives the exact
9
strong-coupling asymptote zctriv (∞) = 71
72 > 13 and the tricritical crossover g× ≈ 4.48 (certified in
25
Suite 5 at g = 10, z = 36
, where M (wL ) is (14, 0, 0) while M (wS ) is (13, 1, 0)). For Glauber rates
15


Table 2: Explicit theorem-to-artifact verification scope mapping (Lean 4.36.0 Layer 1 and ZeroFloat Q Layer 2).
Paper Result

Lean 4.36.0 Layer 1 (Initonly)

Zero-Float Exact Q Layer 2

Thm 3.1 (Asymmetric
BSM)

thm23 (1 × 1 coherence sign),
thm24 (Sherman–Morrison reciprocity)

Thm 4.1 (LKN (π) vs.
Lσ )

thm01–thm08 (pairwise dominance, N = 2 const, tracial max
all N ≥ 3, > − 12 , pc (3..5))

Thm 5.1 (LQn vs.
Ltens & Ising Q2 )

thm09–thm12 (all-k PSD det identity, Cartan threshold, n2n−1
crossover, Ising Q2 )

Suite 1: Direct N 3 × N 3 rational
Choi vs. ABSM across 7 asymmetric/chiral/unidirectional/thermal
graphs
Suite 2 & 2b: Exact rational Cartan
inertia across 11 states (N = 2..10, col498
lapse < − 1000
) + direct N 3 × N 3 Choi
of genuine Lσ (> 21 )
Suite 3 & 3b: Exact 2n × 2n ABSM
inertia (n = 1..4), Ising Q2 (b/a = 1..5),
+ 64 × 64 Choi of genuine Ltens (κ =
4 > 0)
Suite 4: Exact Tr, det and inertia for
⃗ 3 ..C
⃗ 8 at p ∈ { 1 , 3 , 3 , 9 , 1}
C
2 5 4 10

⃗ n)
Thm 6.1 (Chiral C

thm13–thm15,
thm27–thm28
⃗ 3 /C
⃗4
(C
strict
monotonicity
λ′min (s) > 0, all-n ≥ 5 flatness)
Thm 7.1 (W (F4 ) ther- thm16–thm22,
thm25–thm26, Suite 5: Exact 14D rational eigenvecmal bridge & F4 (z))
thm29 (Qvec det, Qtriv ≻ 0, tor check, 14 × 14 LDLT inertia flips
separator α = 2β + 65 , short-shell (14, 0, 0) → (11, 3, 0) at g = 27
10 & tri& 71
,
Glauber
2D)
critical
(13,
1,
0)
at
g
=
10,
full
F4 (z)
72
enhancement
∗
∗
with 0 < g ≤ gGlauber
and z ∈ (0, 1], we have 0 < β ≤ α < 2gGlauber
< 65 and −48α2 +27α+35 > 0;
Lean Theorem 26 proves Pvec (α, β) > 0 while Lean Theorem 29 proves Ntriv (β, α) > 0 for all
0 < β ≤ α ≤ 65 (via 8100 − 3387α > 0 and 7560 − 2556α2 > 0), proving unconditional all2g 2gz
∗
5
temperature positivity on both shells for all 0 < g ≤ gGlauber
. At g = 27
10 , (1 + z) Pvec ( 1+z , 1+z )
has coefficient signs (+, +, +, −, −, −) (unique positive root by Descartes’ rule), bracketed in
47 12
4761 49
( 100
, 25 ) alongside the SQRT bracket ( 10000
, 100 ) in Lean Theorem 19 and Suite 5, which also
1
19
6
cb
certifies the full F4 (z) thermal enhancement κcb
BE (F4 ; 5 ) > 10 > 5 > κBE (F4 ; 1).

8

Dual Machine Verification Architecture and Scope

Every algebraic identity, matrix Sylvester positivity proof, rational inertia certificate, and full
N 3 × N 3 Choi equivalence in this paper is independently certified by two complementary zero-float
verification layers archived in the public MIT repository (https://github.com/lluiseriksson/
non-tracial-asymmetric-quantum-bsm-ricci):
1. Layer 1 — Standalone Lean 4.36.0 (lean/NonTracialAsymmetricQuantumBsm.lean): 29
standalone Init-only theorems compiled under lean -DwarningAsError=true with zero
Mathlib dependencies, zero sorry, zero warnings, zero native_decide, and zero custom
axioms (#print axioms audited).
2. Layer 2 — Zero-Float Exact Q Suite (verify/verify_zero_float.py): Pure Python standard library (fractions.Fraction, ast, hashlib, json), audited ZERO_FLOAT_AST_CLEAN,
certifying 6/6 suites with canonical digest
master_sha256:

55925f68aa3b25c95ecf51bfbac05467dbec4243e841e81687916f9bc419f4a4.

16


9

Discussion and Open Problems

The Universal Asymmetric BSM Master Equation (Theorem 3.1) uncovers a sharp structural
fragility of complete Bakry–Émery curvature κcb
BE at finite temperature: both removing diagonal
pure dephasing (LKN (π) vs. Lσ ) and secularizing degenerate Bohr frequencies into edge-resolved
jumps (LQn (a, b) vs. Ltens ) leave the classical diagonal Markov chain unchanged (κcl
BE > 0) yet
cb
drive κBE strictly negative. Three concrete open problems arise naturally:
1. KMS-Entropic vs. Complete Bakry–Émery Separation on LKN (π) and LQn (a, b):
Determine whether the Carlen–Maas / Datta–Rouzé optimal entropic Ricci curvature κent
and complete modified logarithmic Sobolev constant αCMLSI [3, 4, 5] remain strictly positive
inside the negative-κcb
BE phases of LKN (π) and LQn (a, b), and quantify the minimal diagonal
dephasing rate rii = γπi (γ ∈ (0, 1]) required to restore κcb
BE ≥ 0 on LKN (π) .
2. Interacting Thermal Ising Lattices Qn (β) (n ≥ 3): Determine the exact thermodynamic
scaling of βc (Qn ) for nearest-neighbor Ising–Glauber rings and d-dimensional lattices, and test
whether the 1 × 1 coherence crossover persists in the thermodynamic limit.
3. Non-Diagonal Bohr-Frequency Davies Semigroups: Extend the asymmetric Choi
block reduction beyond diagonal-basis generators to general Davies semigroups with partially
degenerate Bohr frequencies and diagonal pure-dephasing terms rii > 0.

References
[1] D. Bakry and M. Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture
Notes in Math. 1123, Springer (1985), 177–206.
[2] M. Brannan, L. Gao, and M. Junge, Complete logarithmic Sobolev inequalities via Ricci
curvature bounded below, Adv. Math. 394 (2022), 108129.
[3] E. A. Carlen and J. Maas, Gradient flow and entropy inequalities for quantum Markov
semigroups with detailed balance, J. Funct. Anal. 273 (2017), 1810–1869.
[4] E. A. Carlen and J. Maas, Non-commutative calculus, optimal transport and functional
inequalities in dissipative quantum systems, J. Stat. Phys. 178 (2020), 319–378.
[5] N. Datta and C. Rouzé, Relating relative entropy, optimal transport and Fisher information:
a quantum HWI inequality, Ann. Henri Poincaré 21 (2020), 2115–2150.
[6] H. Li, M. Junge, and N. LaRacuente, Graph Hörmander systems and complete Bakry–Émery
curvature, arXiv:2006.14578 (2020).
[7] M. Wirth and H. Zhang, Complete gradient estimates of quantum Markov semigroups,
Commun. Math. Phys. 387 (2021), 761–791.
[8] M. Wirth and H. Zhang, Curvature-dimension conditions for symmetric quantum Markov
semigroups, Ann. Henri Poincaré 24 (2023), 717–750.
[9] L. Eriksson, The Nonlocal Quantum Bochner–Sherman–Morrison Formula for Davies Graphs,
Exponential Hypercube Collapse, Exact D4 Root-System Curvature, and Minimal-Dimension
Positive Healing, AIRR ARR-2026-598NVGA40Z8Z980X (2026).
[10] L. Eriksson, Complete Cartan–Killing Classification of Complete Bakry–Émery Curvature
Across All Nine Irreducible Root Systems and the Deligne Exceptional Taylor-Graph Law,
AIRR ARR-2026-74AQQY7PQ69B2A2F (2026).

17


[11] L. Eriksson, Closing the Cartan–Killing Quantum Ricci Classification and the Chevalley
Sign Dichotomy: Unconditional All-Rank Global Equality for Bn and Cn , Structure-Constant
Collapse, and Self-Dual W (F4 ) RG-Bridge Optimality, AIRR ARR-2026-1YEPNQ1A288J6A8S
(2026).

18
