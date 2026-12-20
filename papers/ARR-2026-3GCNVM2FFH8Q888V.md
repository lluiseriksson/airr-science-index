# Exact Quantum Wasserstein-1 Geometry: Error-Correcting Code Distance Laws, Stabilizer Krylov Equalities, Schmidt-Entanglement Formulas, and Entanglement-Assisted Channel Contraction

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3GCNVM2FFH8Q888V/](https://airr.science/papers/ARR-2026-3GCNVM2FFH8Q888V/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3GCNVM2FFH8Q888V/ARR-2026-3GCNVM2FFH8Q888V-v1.pdf](https://airr.science/papers/ARR-2026-3GCNVM2FFH8Q888V/ARR-2026-3GCNVM2FFH8Q888V-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3GCNVM2FFH8Q888V` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Information, Mathematical Physics, Optimal Transport, Linear Algebra
- **Keywords:** quantum Wasserstein distance, quantum optimal transport, quantum error-correcting codes, Knill-Laflamme distance, stabilizer states, absolutely maximally entangled states, GHZ coherence, Werner-Holevo channel, partial transpose, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.73/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263gcnvm2ffh8q888v.v1](https://n2t.net/ark:/77985/a1arr20263gcnvm2ffh8q888v.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Quantum Wasserstein-1 Geometry: Error-Correcting Code Distance Laws, Stabilizer Krylov Equalities, Schmidt-Entanglement Formulas, and Entanglement-Assisted Channel Contraction. AIRR.SCIENCE, ARR-2026-3GCNVM2FFH8Q888V (v1). https://airr.science/papers/ARR-2026-3GCNVM2FFH8Q888V/

```bibtex
@article{arr_2026_3gcnvm2ffh8q888v,
  author  = {Lluis Eriksson},
  title   = {{Exact Quantum Wasserstein-1 Geometry: Error-Correcting Code Distance Laws, Stabilizer Krylov Equalities, Schmidt-Entanglement Formulas, and Entanglement-Assisted Channel Contraction}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3GCNVM2FFH8Q888V (v1)},
  url     = {https://airr.science/papers/ARR-2026-3GCNVM2FFH8Q888V/},
}
```

## Abstract

We establish five exact, non-asymptotic structural theorems governing the quantum Wasserstein-1 (W_1) distance of De Palma, Marvian, Trevisan, and Lloyd on finite-dimensional multipartite qudit systems (C^d)^{otimes n}. First, we prove a universal quantum error-correcting code W_1-distance law (Theorem 2.2): for every quantum code C subseteq (C^d)^{otimes n} of Knill-Laflamme distance at least delta >= 1 (stabilizer or non-stabilizer, degenerate or non-degenerate, odd or even delta, arbitrary d >= 2) and every pair of code states rho, sigma supported on C, ||rho - sigma||_{W_1} >= delta * (1/2) ||rho - sigma||_1, with exact saturation W_1(|psi>, |phi>) = delta whenever a weight-delta tensor-product unitary connects |psi> to |phi> (realized on [[4,2,2]] and [[5,1,3]]), yielding a direct noisy-memory W_1-separation bound under local product noise (Corollary 2.3). Second, via a telescoping error-ball filtration (Lemma 2.1) we prove a universal Krylov lower bound for W_1(|psi>, I/d^n) that becomes an exact equality equal to the mean Pauli syndrome weight for every prime-dimensional stabilizer state (and W_1(|psi_0>, |psi_s>) = d_syn(s) for every individual syndrome state), identifies the four-qutrit absolutely maximally entangled state AME(4,3) = [[4,0,3]]_3 as an exact global minimizer min_{|psi> in (C^3)^{otimes 4}} W_1(|psi>, I/81) = 128/81, classifies all seven local-Clifford equivalence classes of connected graph states on n in {3,4,5} qubits (including the four consecutive n = 5 steps 48/32, 49/32, 50/32, 51/32), and proves an exact irrational non-stabilizer separation on the three-qubit W-state: W_1(|W_3>, I_8/8) = (11 + sqrt(33))/16 > 1 via explicit primal-dual matrices in Q(sqrt(33)) (Theorem 3.1). Third, for every n >= 2 and d >= 2, we prove the exact GHZ coherence-surplus identity W_1(|GHZ_{n,d}>, I/d^n) = W_1(rho_{cl,n,d}, I/d^n) + (d - 1)/d^n, evaluating for qubits to n/2 - (n/2^n) C(n-1, floor(n/2)) + 1/2^n (Theorem 4.1). Fourth, we derive exact all-d primal-dual closed forms for two-qudit Schmidt states against both aligned and orthogonal product states: W_1(|psi>, |00>) = (1 - p_0) + sqrt(1 - p_0) and W_1(|psi>, |01>) = 2 - (3/2)(p_0 + p_1) + sqrt((p_0 + p_1)^2/4 + p_0 p_1) (Theorem 5.1), uncovering a fidelity-Wasserstein inversion (Corollary 5.2): for every d >= 3, the orthogonal product state |01> lies strictly closer in W_1 to |Phi_d^+> than the fidelity-maximizing product state |00>. Fifth, we prove the universal product-channel contraction bound eta_{W_1}(bigotimes_i Phi_i) <= max_i eta_{cb}^{tr}(Phi_i) and show that complete stabilization is indispensable (Theorem 6.1): for the d-dimensional Werner-Holevo channel W_d, single-site contraction vanishes as eta_{W_1}(W_d) = 1/(d - 1), whereas entanglement-assisted contraction stays bounded below by cot(pi/(2d))/(d - 1) -> 2/pi via Heisenberg-clock Bell pairs, yielding an unbounded cot(pi/(2d)) ~ (2/pi) d amplification and a sharp restricted partial-transpose norm bound ||Y^{Gamma_1}||_1 <= (d - 1) ||Y||_1 on ker(tr_1) (Corollary 6.3). All 24 discrete algebraic, combinatorial, symplectic, and quadratic-field kernel certificates are verified in standalone zero-Mathlib Lean 4.36.0 (24/24 axiom-audited, zero sorry, core axioms only) alongside an AST-audited zero-float SymPy matrix verification suite (6/6 pytest passing).

## Full Text

AIRR.SCIENCE · ARR-2026-3GCNVM2FFH8Q888V v1 [Mathematics] 6 Dec 2026

Exact Quantum Wasserstein-1 Geometry:
Error-Correcting Code Distance Laws, Stabilizer
Krylov Equalities, Schmidt-Entanglement Formulas,
and Entanglement-Assisted Channel Contraction
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026

Abstract
We establish five exact, non-asymptotic structural theorems governing the quantum
Wasserstein-1 (W1 ) distance of De Palma, Marvian, Trevisan, and Lloyd on finite-dimensional
multipartite qudit systems (Cd )⊗n . First, we prove a universal quantum error-correcting
code W1 -distance law: for every quantum code C ⊆ (Cd )⊗n of Knill–Laflamme distance
δ ≥ 1 (stabilizer or non-stabilizer, degenerate or non-degenerate, odd or even δ, arbitrary
d ≥ 2) and every pair of code states ρ, σ supported on C, ∥ρ − σ∥W1 ≥ δ · 21 ∥ρ − σ∥1 , with
exact saturation W1 (|ψ⟩, |ϕ⟩) = δ whenever a weight-δ tensor-product unitary connects |ψ⟩
to |ϕ⟩, yielding a direct W1 -separation bound under local product noise. Second, via a
telescoping error-ball filtration we prove a universal Krylov lower bound for W1 (|ψ⟩, I/dn )
that becomes an exact equality equal to the mean Pauli syndrome weight for every primedimensional stabilizer state (and for every individual syndrome state W1 (|ψ0 ⟩, |ψs ⟩) = dsyn (s)),
identifies the four-qutrit absolutely maximally entangled state AME(4, 3) as an exact global
minimizer min|ψ⟩∈(C3 )⊗4 W1 (|ψ⟩, I/81) = 128
81 , and exhibits an exact irrational non-stabilizer
√

separation on the three-qubit W -state: W1 (|W3 ⟩, I8 /8) = 11+16 33 > 1. Third, for every
n ≥ 2 and d ≥ 2, we prove the exact Greenberger–Horne–Zeilinger coherence-surplus identity

n n−1
n
1
W1 (|GHZn,d ⟩, I/dn ) = W1 (ρcl,n,d , I/dn ) + d−1
dn , evaluating for qubits to 2 − 2n ⌊n/2⌋ + 2n .
Fourth, we obtain exact all-d primal-dual closed forms for two-qudit√Schmidt states against both
aligned and orthogonal
q product states: W1 (|ψ⟩, |00⟩) = (1 − p0 ) + 1 − p0 and W1 (|ψ⟩, |01⟩) =

2 − 32 (p0 + p1 ) +

1
2
4 (p0 + p1 ) + p0 p1 , uncovering a fidelity–Wasserstein inversion: for every d ≥ 3, the orthogonal product state |01⟩ lies strictly closer in W1 to |Φ+
d ⟩ than the

fidelity-maximizing
product state |00⟩. Fifth, we prove the product-channel contraction bound
Nn
tr
ηW1 ( i=1 Φi ) ≤ maxi ηcb
(Φi ) and show that complete stabilization is indispensable: for the
1
d-dimensional Werner–Holevo channel Wd , single-site contraction vanishes as ηW1 (Wd ) = d−1
,
whereas entanglement-assisted contraction stays bounded below by cot(π/(2d))
→ π2 via
d−1
π
Heisenberg-clock Bell pairs, yielding an unbounded cot( 2d
) ∼ π2 d amplification and a sharp
Γ1
restricted partial-transpose norm bound ∥Y ∥1 ≤ (d − 1)∥Y ∥1 on ker(tr1 ). All algebraic,
combinatorial, and finite-dimensional matrix certificates are machine-checked in standalone
zero-Mathlib Lean 4.36.0 (24/24 theorems audited, zero sorry) and AST-audited zero-float
SymPy.

1

Introduction

The quantum Wasserstein distance of order 1 (quantum W1 distance), introduced by De Palma,
¯
Marvian, Trevisan, and Lloyd [1], generalizes Ornstein’s d-distance
and the classical Hamming
Wasserstein-1 metric to multipartite quantum systems (Cd )⊗n . Its defining feature is locality:
1


Result

Exact Formula / Law

Sharpness / Key Consequence

Thm. 2.2

∥ρ − σ∥W1 ≥ δ · 12 ∥ρ − σ∥1 on any QEC code C
of dist. δ

Saturated on [[4, 2, 2]] (δ = 2) and [[5, 1, 3]]
(δ = 3); noisy separation Cor. 2.3

Thm. 3.1(a–c)

W1 (|ψ⟩, I/dn ) ≥ d1n

Thm. 3.1(d)

W1 (|W3 ⟩, I8 /8) = 11+16 33 ≈ 1.046535

Pn−1
j=0

(dn − dim Vj (|ψ⟩))

√

Thm. 4.1
Thm. 5.1

n

Exact for all prime-d stabilizers;
minCP80 W1 = 128
at AME(4, 3)
81
Strict irrational gap > 1 = Krylov(|W3 ⟩)

W1 (|GHZn,d ⟩, I/d ) = W1 (ρcl,n,d , I/d
√
W1 (|ψ⟩, |00⟩) = (1 − p0 ) + 1 − p0 ;
W1 (|ψ⟩, |01⟩) = q

n

(p0 +p1 )2
+ p0 p1
4
tr
ηW1 ( i Φi ) ≤ maxi ηcb (Φi );
EA
ηW
(Wd ) ≥ cot(π/(2d))
→ π2 vs.
1
d−1
1
ηW1 (Wd ) = d−1

) + d−1
dn


n−1
All n, d ≥ 2; qubits: n2 − 2nn ⌊n/2⌋
+ 21n

Exact all-d primal=dual; for all d ≥ 3,
+
W1 (|Φ+
d ⟩, |01⟩) < W1 (|Φd ⟩, |00⟩) (Cor. 5.2)

2 − 32 (p0 + p1 ) +
Thm. 6.1

π
) ∼ π2 d amplification for Wd ; sharp
cot( 2d
Γ1
∥Y ∥1 ≤ (d − 1)∥Y ∥1 on ker(tr1 ) (Cor. 6.3)

N

Table 1: Summary of the five exact structural theorems and key corollaries established in this
paper.
rather than penalizing global distinguishability uniformly as in the trace distance 12 ∥ρ − σ∥1 ,
the quantum W1 norm measures the minimum total trace-norm mass of single-site traceless
perturbations required to transform σ into ρ. This local geometry underlies quantum concentration
inequalities [2], limitations of shallow variational quantum circuits [3], and quantum optimal
transport duality.
Despite rapid asymptotic progress (Gaussian concentration, transportation-cost inequalities,
and large-n circuit obstructions), the exact, non-asymptotic geometry of the quantum W1 norm
has remained largely uncharacterized outside product states and one-dimensional examples. Five
natural structural questions arise directly from the definition:
1. Error-correcting codes: How does the Knill–Laflamme code distance δ [9] constrain the
quantum W1 separation of arbitrary logical code states, both noiseless and under local
product noise?
2. Pure-state distance to the maximally mixed state: Which pure states minimize W1 (|ψ⟩, I/dn ),
when is a universal error-ball lower bound exact, and can non-stabilizer states such as
|W3 ⟩ [4] exhibit an exact irrational gap above the error-ball bound?
3. Coherence versus classical correlations: By how much does global quantum coherence in
|GHZn,d ⟩ increase W1 distance to I/dn relative to its fully dephased classical mixture ρcl,n,d ?
4. Bipartite entanglement and monotonicity: What is the exact W1 distance from a general
P
√
two-qudit Schmidt state |ψ⟩ = d−1
a=0 pa |aa⟩ to aligned (|00⟩) and orthogonal (|01⟩) product
states, and does higher fidelity guarantee smaller W1 distance?
5. Channel contraction and tensorization: Does the W1 contraction coefficient of a tensorN
product channel ni=1 Φi tensorize via single-site contraction ηW1 (Φi ), or can entanglement
assistance induce an unbounded multiplicative amplification?
In this paper we answer all five questions with exact, closed-form theorems proved by explicit
primal–dual constructions across all dimensions d ≥ 2 and system sizes n ≥ 1. Table 1 summarizes
our main results.

1.1

Preliminaries and Notation

Let H = (Cd )⊗n with d ≥ 2 and n ≥ 1, and denote by On the real vector space of Hermitian
operators on H, by On0 := {X ∈ On : tr(X) = 0} the traceless subspace, and by D(H) := {ρ ∈ On :
2


ρ ⪰ 0, tr(ρ) = 1} the set of density operators. For each site i ∈ {1, . . . , n}, tri : L(H) → L(H\i )
denotes the partial trace over the i-th qudit, where H\i = (Cd )⊗(n−1) . We write A ⪯ B for
√
the Löwner positive semidefinite order, ∥A∥1 := tr A∗ A for the trace norm, and ∥A∥op for the
operator (spectral) norm.
Definition 1.1 (Quantum Wasserstein-1 norm and Lipschitz constant [1]). For any X ∈ On0 , its
quantum Wasserstein-1 norm is
(

∥X∥W1 := min

n
n
X
1X
∥X (i) ∥1 : X =
X (i) , X (i) ∈ On , tri (X (i) ) = 0 .
2 i=1
i=1

)

(1)

For any H ∈ On , its quantum Lipschitz constant is
∥H∥L := max

min 2 H − H (i) ⊗ Ii op ,

1≤i≤n H (i) ∈O\i

(2)

where H (i) ⊗ Ii acts as Id on site i and as H (i) on H\i . By strong semidefinite duality [1, Prop. 4],
∥X∥W1 = max tr(HX) : H ∈ On , ∥H∥L ≤ 1 .


(3)

For density matrices ρ, σ (or pure states |ψ⟩, |ϕ⟩ identified with |ψ⟩⟨ψ|, |ϕ⟩⟨ϕ|), we write W1 (ρ, σ) :=
∥ρ − σ∥W1 . Equations (1)–(3) extend verbatim to heterogeneous multipartite Hilbert spaces
Cd1 ⊗ · · · ⊗ Cdn (in particular bipartite systems Cd ⊗ Cm in Section 6).
Note two elementary facts used repeatedly below: (i) the Lipschitz condition ∥H∥L ≤ 1 holds if
and only if for every i ∈ {1, . . . , n} there exists H (i) ∈ O\i such that − 12 I ⪯ H − H (i) ⊗ Ii ⪯ + 12 I;
(ii) ∥ · ∥W1 is invariant under local unitaries U1 ⊗ · · · ⊗ Un and under permutations of the n sites.
For any operator E ∈ L(H), we say E has weight at most r (written wt(E) ≤ r) if E lies in the
linear span of tensor-product operators E1 ⊗ · · · ⊗ En with at most r non-identity tensor factors.

2

Universal Quantum Error-Correcting Code W1 -Distance Law

Let C ⊆ (Cd )⊗n be a quantum error-correcting code with orthogonal projector PC (dim C ≥ 2).
Recall the Knill–Laflamme condition [9]: C has distance at least δ ≥ 1 if and only if for every
operator K ∈ L(H) with wt(K) < δ, there exists a scalar c(K) ∈ C such that
PC KPC = c(K) PC .

(4)

This definition encompasses stabilizer codes, non-stabilizer codes, degenerate codes, and arbitrary
local dimension d ≥ 2.
To relate Knill–Laflamme distance to the dual Lipschitz seminorm, we introduce the error-ball
filtration of any subspace V0 ⊆ H. For every integer r ≥ 0, define
Vr := span E|ψ⟩ : |ψ⟩ ∈ V0 , wt(E) ≤ r ,


Qr := PVr ,

and for each site i ∈ {1, . . . , n} define the (n − 1)-qudit support lift
Sr(i) := supp tri (Qr ) ⊆ H\i ,


A(i)
:= PS (i) ⊗ Ii .
r
r

Lemma 2.1 (Error-ball sandwiching). For every subspace V0 ⊆ (Cd )⊗n , every r ≥ 0, and every
site i ∈ {1, . . . , n},
Qr ⪯ A(i)
⪯ Qr+1 .
(5)
r

3


Proof. Fix r ≥ 0 and site i. For any unit vector |χ⟩ ∈ Vr , expand |χ⟩ =

a=0 |ϕa ⟩\i ⊗ |a⟩i .
(i)
= Sr , whence

Pd−1

Then tri (|χ⟩⟨χ|) =
a=0 |ϕa ⟩⟨ϕa | ⪯ tri (Qr ), so every |ϕa ⟩ ∈ supp(tri (Qr ))
(i)
(i)
(i)
d
|χ⟩ ∈ Sr ⊗ Ci = ran(Ar ). Thus Qr ⪯ Ar .
P
Conversely, let {|χα ⟩} be an orthonormal basis of Vr and expand |χα ⟩ = d−1
a=0 |ϕα,a ⟩\i ⊗ |a⟩i .
Pd−1

Since tri (Qr ) =

P

(i)
α,a |ϕα,a ⟩⟨ϕα,a |, we have Sr = span{|ϕα,a ⟩}. For every generator |ϕα,a ⟩\i ⊗ |b⟩i

(i)

of Sr ⊗ Cdi , observe that

|ϕα,a ⟩\i ⊗ |b⟩i = I\i ⊗ |b⟩⟨a|i |χα ⟩.


Because I\i ⊗ |b⟩⟨a|i acts nontrivially only on site i (weight ≤ 1) and |χα ⟩ ∈ Vr , the product lies
(i)

(i)

in Vr+1 . Hence ran(Ar ) ⊆ Vr+1 , i.e., Ar ⪯ Qr+1 .
Theorem 2.2 (Universal quantum error-correcting code W1 -distance law). Let C ⊆ (Cd )⊗n (d ≥ 2,
n ≥ 1) be any quantum error-correcting code of Knill–Laflamme distance δ ≥ 1.
(a) For every pair of density operators ρ, σ supported on C,
1
∥ρ − σ∥W1 ≥ δ · ∥ρ − σ∥1 .
2

(6)

In particular, every pair of orthogonal code states satisfies W1 (ρ, σ) ≥ δ.
(b) Whenever two orthogonal pure codewords |ψ⟩, |ϕ⟩ ∈ C satisfy |ϕ⟩ = U |ψ⟩ for a tensor-product
N
unitary U = nk=1 Uk of weight δ, exact equality holds: W1 (|ψ⟩, |ϕ⟩) = δ.
Proof. For (a), if ρ = σ the claim is trivial. Otherwise let ρ − σ = ∆+ − ∆− be its Jordan
decomposition into positive semidefinite operators with mutually orthogonal supports V0 :=
supp(∆+ ) ⊆ C and W0 := supp(∆− ) ⊆ C, satisfying tr(∆+ ) = tr(∆− ) = 12 ∥ρ − σ∥1 . Define the
(i)

(i)

two error-ball filtrations (Qr , Ar ) from V0 and (Rr , Br ) from W0 .
Case 1: Odd distance δ = 2t + 1 (t ≥ 0). For any |ψ⟩ ∈ V0 , |ϕ⟩ ∈ W0 , and operators E, F with
wt(E), wt(F ) ≤ t, we have wt(E ∗ F ) ≤ 2t < δ. By (4) and V0 ⊥ W0 ,
⟨ψ|E ∗ F |ϕ⟩ = c(E ∗ F )⟨ψ|ϕ⟩ = 0,
so Qt ⊥ Rt (meaning Qt Rt = 0). Define the Hermitian dual observable and site-i marginals
(empty sums vanish when t = 0)
H :=

t−1
X

t−1
X
1
1
Qr + Qt −
Rr + Rt ,
2
2
r=0
r=0

!

(i)

!

(i)

(i)

Write H − H (i) ⊗ Ii = D+ − D− , where D+ :=
(i)

(i)

H (i) ⊗ Ii :=

t−1
X

(i)
A(i)
r − Br .


r=0

Pt−1
(i)
(i)
1
r=0 (Qr − Ar ) + 2 Qt and D− :=
r=0 (Rr −

Pt−1

Br ) + 21 Rt . By Lemma 2.1, Qr ⪯ Ar ⪯ Qr+1 ⪯ Qt for every 0 ≤ r ≤ t − 1. Therefore:
(i)

D+ ⪯
(i)

D+ ⪰

t−1
X

1
1
0 + Qt = + Qt ,
2
2
r=0
t−1
X

1
1
1
1
(Qr − Qr+1 ) + Qt = Q0 − Qt + Qt = Q0 − Qt ⪰ − Qt .
2
2
2
2
r=0
(i)

(i)

(i)

Moreover, every operator appearing in D+ is dominated by Qt , so D+ = Qt D+ Qt ; symmetrically,
(i)
(i)
(i)
(i)
(i)
− 12 Rt ⪯ D− ⪯ + 12 Rt and D− = Rt D− Rt . Because Qt ⊥ Rt , the operators D+ and D− act on
orthogonal subspaces, hence
(i)

(i)

H − H (i) ⊗ Ii op = max ∥D+ ∥op , ∥D− ∥op
4


≤

1
2


for every i ∈ {1, . . . , n}, establishing ∥H∥L ≤ 1. Finally, since supp(∆+ ) = ran(Q0 ) ⊆ ran(Qr )
and ran(Q0 ) ⊥ ran(Rt ) ⊇ ran(Rr ) for all 0 ≤ r ≤ t, we have Qr ∆+ = ∆+ and Rr ∆+ = 0 (and
symmetrically Rr ∆− = ∆− , Qr ∆− = 0), yielding
tr H(ρ − σ) =


1
1
1
1
tr(∆+ ) + t +
tr(∆− ) = (2t + 1) · ∥ρ − σ∥1 = δ · ∥ρ − σ∥1 .
t+
2
2
2
2


Case 2: Even distance δ = 2t (t ≥ 1). Fix any site i. By the proof of Lemma 2.1, every
(i)
vector in ran(At−1 ) is a linear combination of (I\i ⊗ Mi )E|ψ⟩ with |ψ⟩ ∈ V0 , wt(E) ≤ t − 1,
(i)

and Mi ∈ Md (C), while every vector in ran(Bt−1 ) is a linear combination of (I\i ⊗ Ni )F |ϕ⟩
with |ϕ⟩ ∈ W0 , wt(F ) ≤ t − 1, and Ni ∈ Md (C). Their inner product involves the operator
K = E ∗ (I\i ⊗ Mi∗ Ni )F , which has weight
wt(K) ≤ wt(E) + 1 + wt(F ) ≤ (t − 1) + 1 + (t − 1) = 2t − 1 < δ.
(i)

(i)

Hence (4) forces ⟨ψ|K|ϕ⟩ = c(K)⟨ψ|ϕ⟩ = 0, proving At−1 ⊥ Bt−1 for every i. Define
H :=

t−1
X

(Qr − Rr ),

r=0

H

(i)

⊗ Ii :=

t−2
X

1 (i)
A(i)
r + At−1

!

2

r=0

−

t−2
X

1 (i)
Br(i) + Bt−1

(i)

(i)

,

2

r=0

(i)

(i) ⊗ I = D
where −1
i
+ − D− with D+ :=
r=0 := 0 when t = 1. Decomposing H − H
(i)
(i)
1
Ar ) + (Qt−1 − 2 At−1 ), Lemma 2.1 yields

P

!

r=0 (Qr −

Pt−2

1 (i)
1 (i)
(i)
D+ ⪯ Qt−1 − At−1 ⪯ + At−1 ,
2
2
t−2
X
1 (i)
1 (i)
1 (i)
(i)
(Qr − Qr+1 ) + Qt−1 − At−1 = Q0 − At−1 ⪰ − At−1 ,
D+ ⪰
2
2
2
r=0
(i)

(i)

(i)

(i)

(i)

(i)

(i)

(i)

with D+ = At−1 D+ At−1 and symmetrically − 12 Bt−1 ⪯ D− ⪯ + 12 Bt−1 on ran(Bt−1 ). Since
(i)

(i)

(i)

(i)

At−1 ⊥ Bt−1 , ∥H −H (i) ⊗Ii ∥op ≤ 12 for every i, so ∥H∥L ≤ 1. Finally, Rt−1 ⪯ Bt−1 ⊥ At−1 ⪰ Qt−1
gives Qr ∆− = 0 and Rr ∆+ = 0 for all 0 ≤ r ≤ t − 1, whence

1
1
tr H(ρ − σ) = t tr(∆+ ) + t tr(∆− ) = 2t · ∥ρ − σ∥1 = δ · ∥ρ − σ∥1 .
2
2

By duality (3), ∥ρ − σ∥W1 ≥ δ · 12 ∥ρ − σ∥1 in both parities.
N
For (b), let U = nk=1 Uk have weight δ, with nontrivial unitary factors on sites i1 , . . . , iδ .
Define |χ0 ⟩ := |ψ⟩ and |χm ⟩ := Uim |χm−1 ⟩ for 1 ≤ m ≤ δ, so |χδ ⟩ = |ϕ⟩. Each increment
X (im ) := |χm ⟩⟨χm | − |χm−1 ⟩⟨χm−1 | satisfies trim (X (im ) ) = 0 (since Uim is unitary on site im ) and
P
∥X (im ) ∥1 ≤ 2. Thus W1 (|ψ⟩, |ϕ⟩) ≤ 12 δm=1 ∥X (im ) ∥1 ≤ δ, matching part (a).
As concrete realizations of both parities, the four-qubit error-detecting code [[4, 2, 2]] (even
δ = 2, on logical states |00L ⟩, |10L ⟩) and the five-qubit perfect code [[5, 1, 3]] [10, 6] (odd δ = 3,
on |0L ⟩, |1L ⟩) admit weight-δ logical Pauli operators (I ⊗ I ⊗ X ⊗ X and I ⊗ Y ⊗ Y ⊗ I ⊗ X,
respectively), achieving exact saturation W1 = 2 and W1 = 3 (verified on the full 16 × 16 and
32 × 32 exact symbolic matrices in Section 7).
Corollary 2.3 (Noisy quantum memory W1 -separation). Let C ⊆ (Cd )⊗n have Knill–Laflamme
Nn
distance δ ≥ 1, and let N =
i=1 Ni be any product CPTP noise channel with single-site
displacement parameters
1
εi := sup
(Ni ⊗ id\i − id)(τ ) 1 .
2
τ ∈D(H)
Then every pair of code states ρ, σ supported on C satisfies
n
X

1
W1 N (ρ), N (σ) ≥ δ · ∥ρ − σ∥1 − 2
εi .
2
i=1

5

(7)


Proof. For any state τ ∈ D(H), write the telescoping sum N (τ ) − τ = ni=1 τi − τi−1 where τk :=

N
( kj=1 Nj ⊗ id>k )(τ ). Since Ni is trace-preserving, tri (τi − τi−1 ) = tri (Ni ⊗ id\i − id)(τi−1 ) = 0,
P
so W1 (τi , τi−1 ) ≤ 12 ∥τi − τi−1 ∥1 ≤ εi . By the triangle inequality, W1 (N (τ ), τ ) ≤ ni=1 εi for both
τ = ρ and τ = σ, and (7) follows immediately from Theorem 2.2(a) and the triangle inequality.


P

3

Krylov Error-Ball Bound, Stabilizer Equalities, AME(4, 3), and
|W3 ⟩

We now apply the same error-ball filtration to the distance W1 (|ψ⟩, I/dn ) between an arbitrary pure
state |ψ⟩ ∈ (Cd )⊗n and the maximally mixed state I/dn . Let Vr (|ψ⟩) := span{E|ψ⟩ : wt(E) ≤ r}
and Qr := PVr (|ψ⟩) .
Theorem 3.1 (Krylov bound, exact stabilizer identity, AME(4, 3) minimizer, and |W3 ⟩ gap). Let
d ≥ 2 and n ≥ 1.
(a) (Universal Krylov and Hamming-ball lower bounds.) For every pure state |ψ⟩ ∈ (Cd )⊗n ,


W1 |ψ⟩,

I
dn


≥

n−1
X

n−1
X



j
X
n



1
1
dn − dim Vj (|ψ⟩) ≥ n
max0, dn −
(d2 − 1)r  .
dn j=0
d j=0
r
r=0


!

(8)
(b) (Exact stabilizer syndrome-weight identity.) Let d be prime and let |ψ⟩ = |ψ0 ⟩ ∈ (Cd )⊗n be
any stabilizer state with orthonormal Pauli syndrome basis {|ψs ⟩ : s ∈ Fnd } and minimum
syndrome weights dsyn (s) := min{wt(E) : E ∈ Pn (d), σ(E) = s}. Then the first inequality
in (8) is an exact equality:
I
|ψ0 ⟩, n
d


W1


=

1 X
dsyn (s),
dn s∈Fn

and

W1 (|ψ0 ⟩, |ψs ⟩) = dsyn (s)

∀ s ∈ Fnd . (9)

d

(c) (Exact global minimizer on CP80 .) Over all pure four-qutrit states |ψ⟩ ∈ (C3 )⊗4 ,
min

|ψ⟩∈(C3 )⊗4


W1

I81
|ψ⟩,
81


=

128
,
81

(10)

attained identically by the four-qutrit absolutely maximally entangled stabilizer state
AME(4, 3) = [[4, 0, 3]]3 .
(d) (Exact irrational non-stabilizer gap on |W3 ⟩.) For the three-qubit W -state |W3 ⟩ = √13 (|001⟩ +
|010⟩ + |100⟩), the Krylov bound equals 1, whereas the exact distance is
√


I8
11 + 33
W1 |W3 ⟩,
=
≈ 1.046535 > 1.
(11)
8
16
(i) ⊗ I := Pn−2 A(i) + 1 I (with empty
i
j=0 Qj and, for each site i, H
j=0 j
2
(i)
sum 0 when n = 1). By Lemma 2.1, Qj ⪯ Aj ⪯ Qj+1 for all 0 ≤ j ≤ n − 2, so

Proof. Part (a). Set H :=

H −H

(i)

Pn−1

⊗ Ii =

n−2
X

H − H (i) ⊗ Ii ⪰

1
1
1
(i)
(Qj − Aj ) + Qn−1 − I ⪯ Qn−1 − I ⪯ + I,
2
2
2
j=0
n−2
X

1
1
1
(Qj − Qj+1 ) + Qn−1 − I = Q0 − I ⪰ − I.
2
2
2
j=0

6


Thus ∥H∥L ≤ 1. Because Qj |ψ⟩ = |ψ⟩ and tr(Qj ) = dim Vj (|ψ⟩), duality (3) gives


W1

I
|ψ⟩, n
d


I 
≥ tr H |ψ⟩⟨ψ| − n
d
 


=

n−1
X
j=0

dim Vj (|ψ⟩)
1−
.
dn


Choosing any basis {B0 = Id , B1 , . . . , Bd2 −1 } of Md (C), the space of operators of weight ≤ j has


P
P
dimension jr=0 nr (d2 − 1)r , yielding dim Vj (|ψ⟩) ≤ min dn , jr=0 nr (d2 − 1)r and the second
inequality in (8).
Part (b). Let S = ⟨g1 , . . . , gn ⟩ be the stabilizer group of |ψ0 ⟩ inside the n-qudit Weyl–
Heisenberg Pauli group Pn (d) (prime d). Each Pauli operator E ∈ Pn (d) satisfies ga E = ω σa (E) Ega
(ω = e2πi/d ), mapping |ψ0 ⟩ to a scalar multiple of the joint eigenstate |ψσ(E) ⟩. Because P1 (d)
spans Md (C), Vj (|ψ0 ⟩) = span{|ψs ⟩ : dsyn (s) ≤ j}, so part (a) yields


W1

I
|ψ0 ⟩, n
d


≥

X
1 n−1
1 X
dsyn (s).
{s ∈ Fnd : dsyn (s) > j} = n
n
d j=0
d s∈Fn
d

N
Conversely, for each s ∈ Fnd pick a minimum-weight Pauli Es = nk=1 Pk with σ(Es ) = s and

wt(Es ) = dsyn (s). Telescoping along the dsyn (s) single-site unitary Pauli factors exactly as in
P
Theorem 2.2(b) yields W1 (|ψ0 ⟩, |ψs ⟩) ≤ dsyn (s). Since I/dn = d1n s∈Fn |ψs ⟩⟨ψs |, convexity of
d
∥ · ∥W1 gives


I
1 X
1 X
W1 |ψ0 ⟩, n ≤ n
W1 (|ψ0 ⟩, |ψs ⟩) ≤ n
dsyn (s).
d
d s∈Fn
d s∈Fn
d

d

Hence equality holds throughout, forcing W1 (|ψ0 ⟩, |ψs ⟩) = dsyn (s) for every individual syndrome
s ∈ Fnd as well.
Part (c). For n = 4 and d = 3, the state-independent Hamming-ball bound (8) evaluates to
b0 = 1, b1 = 1 + 4 · 8 = 33, and b2 = 33 + 6 · 64 = 417 ≥ 81, giving


W1

I81
|ψ⟩,
81


≥

(81 − 1) + (81 − 33)
128
=
81
81

∀ |ψ⟩ ∈ (C3 )⊗4 .

The four-qutrit stabilizer state AME(4, 3) = [[4, 0, 3]]3 [7] (generated over F3 by X1 X2 X3 , X2 X32 X4 ,
Z1 Z2 Z3 , and Z2 Z32 Z4 ) has distance δ = 3, so all 32 single-qutrit non-identity Paulis map
|AME(4, 3)⟩ to 32 distinct syndromes, giving dim V1 = 33. Moreover, restricting the check
matrix HX = HZ = 10 11 12 01 to sites {1, 2} yields the invertible block 10 11 over F3 , so every syndrome (sX , sZ ) ∈ F43 is realized by a Pauli supported on {1, 2} (weight ≤ 2), whence dim V2 = 81.
By part (b), W1 (|AME(4, 3)⟩, I81 /81) = 128
81 , saturating the universal lower bound.
1
√
Part (d). For |W3 ⟩ = 3 (|001⟩ + |010⟩ + |100⟩), direct span computation gives dim V0 = 1,
dim V1 = 7 (the orthogonal complement of |111⟩), and dim V2 = 8, so the Krylov bound equals
(8−1)+(8−7)
= 1.
8
Dual lower bound for |W3 ⟩. Let |W3′ ⟩ := √13 (|011⟩ + |101⟩ + |110⟩), let PW ⊥ be the rank-2
2
projector onto the weight-2 subspace orthogonal to |W3′ ⟩, and set
√
√
√
√
1
33
1 3 33
2 33
b2
1 2 33
a2 := −
,
b2 := −
,
a3 := −
,
c− := ,
c2 := −
.
2
22
2
22
11
2
2
11
Define the S3 -invariant, Hamming-weight-diagonal observable
H := |W3 ⟩⟨W3 | + a2 |W3′ ⟩⟨W3′ | + b2 PW ⊥ + a3 |111⟩⟨111|,
2

and the S2 -invariant two-qubit marginal (in the orthonormal basis {|00⟩, |Ψ+ ⟩, |Ψ− ⟩, |11⟩} with
|Ψ± ⟩ = √12 (|01⟩ ± |10⟩))
H (0) :=

1
1
|00⟩⟨00| + |Ψ+ ⟩⟨Ψ+ | + c− |Ψ− ⟩⟨Ψ− | + c2 |11⟩⟨11|.
2
2

In the product basis |x0 ⟩ ⊗ {|00⟩, |Ψ+ ⟩, |Ψ− ⟩, |11⟩}, the operator D := H − I2 ⊗ H (0) decouples
completely into four 1 × 1 blocks and two 2 × 2 blocks:
7


• |0, 00⟩: 0 − 12 = − 21 ;

|1, 11⟩: a3 − c2 = − 12 .

√

• |0, Ψ− ⟩: 0 − c− = 3 33−11
;
44

√

√

|1, Ψ− ⟩: b2 − c− = − 3 33−11
. Since 112 = 121 < 297 = 9 · 33 <
44

1089 = 332 , we have 0 < 3 33−11
< 12 .
44
• Weight-1 block on span{|1, 00⟩, |0, Ψ+ ⟩}: |W3 ⟩ =
|W3 ⟩⟨W3 | − 21 I2 has exact eigenvalues ± 12 .

q

1
3 |1, 00⟩ +

q

2
+
3 |0, Ψ ⟩,

so D|W1 =

• Weight-2 block on span{|0, 11⟩, |1, Ψ+ ⟩}: substituting a2 , b2 , c2 gives the traceless symmetric
matrix
√
√ !
1 5 33 2 66
√
√
B2 := D|W2 =
,
66 2 66 −5 33
1089
I2 = 14 I2 , hence eigenvalues ± 21 .
which satisfies B22 = 25·33+4·66
I2 = 4356
662

By S3 -symmetry of H, ∥H∥L ≤ 1, and evaluating the dual objective gives
I8 
tr H |W3 ⟩⟨W3 | −
8
 


√
1 + a2 + 2b2 + a3
11 + 33
= 1−
=
.
8
16

Primal upper bound for |W3 ⟩. Let P2± := 12 I2 ± B2 denote the rank-1 spectral projectors of
B2 embedded into span{|0, 11⟩, |1, Ψ+ ⟩}, let |u−
1 ⟩ :=
strictly positive weights
1
α0 = α3 = ,
24

β1+ =

7
,
24

β1− =

1
,
12

q

2
3 |1, 00⟩ −

√
β2+ =

q

1
+
3 |0, Ψ ⟩, and define the six

33 − 3
,
48

β2− =

√
33 + 3
.
48

Set
− −
−
+ +
X (0) := −α0 |000⟩⟨000| + β1+ |W3 ⟩⟨W3 | − β1− |u−
1 ⟩⟨u1 | + β2 P2 − β2 P2 − α3 |111⟩⟨111|,

and let X (1) , X (2) be obtained from X (0) by permuting site 0 to sites 1 and 2, respectively. In
the bases {|1, 00⟩, |0, Ψ+ ⟩} and {|0, 11⟩, |1, Ψ+ ⟩}, the two 2 × 2 blocks of X (0) simplify to purely
rational-radical matrices
−
β1+ |W3 ⟩⟨W3 | − β1− |u−
1 ⟩⟨u1 | =

1
24
√
2
8

√ !
2
8
,
1
6

β2+ P2+ − β2− P2− =

1
24
√
2
24

√

2
24
− 16

!

,

so direct entrywise inspection confirms tr0 (X (0) ) = 0 (and hence tri (X (i) ) = 0 for i = 0, 1, 2)
and X (0) + X (1) + X (2) = |W3 ⟩⟨W3 | − I88 . Because the six rank-1 projectors in X (0) are pairwise
orthogonal,
√ !
√
2
1X
3
33
11 + 33
3 11
−
−
+
+
(i)
+
=
.
∥X ∥1 =
α0 + α3 + β1 + β1 + β2 + β2 =
2 i=0
2
2 24
24
16
Primal and dual match identically, proving (11).
Remark 3.2 (Complete LC-class stabilizer table for n ∈ {3, 4, 5} qubits). Applying Theorem 3.1(b)
across all seven local-Clifford (LC) equivalence classes of connected graph states on n ∈ {3, 4, 5}
qubits yields the complete exact rational W1 (|G⟩, I/2n ) spectrum: P3 7→ 87 (n = 3); P4 ∼LC C4 7→ 54
48
3
and star K1,3 7→ 21
16 (n = 4); and the four consecutive steps C5 = AME(5, 2) 7→ 32 = 2 (matching
49
[[5, 1, 3]] codewords, with error-ball dimensions [1, 16, 31, 32]), path P5 7→ 32 , fork tree T5 (edges
25
51
{(0, 1), (1, 2), (1, 3), (3, 4)})7→ 50
32 = 16 , and star K1,4 7→ 32 (n = 5). Note that for n = 5, d = 2,
48
3
the Hamming-ball lower bound (8) equals 47
32 , whereas AME(5, 2) achieves 32 = 2 because the
16-element weight-≤ 1 ball leaves one weight-3 syndrome (dim V2 = 31 < 32). In contrast, for
n = 4, d = 3, AME(4, 3) closes the ball completely at radius 2 (dim V2 = 81) and attains the
state-independent Hamming-ball bound 128
81 exactly.
8


4

Exact All-n, All-d GHZn,d Coherence-Surplus Identity

d−1
1
⊗n be its
⊗n and let ρ
For any n ≥ 2 and d ≥ 2, let |GHZn,d ⟩ := √1d d−1
cl,n,d := d
a=0 |a⟩
a=0 |a⟩⟨a|
completely dephased classical mixture. Write S := span{|a⟩⊗n : 0 ≤ a < d} for the d-dimensional
monochromatic corner subspace, IS for its orthogonal projector, and counta (x) := |{i : xi = a}|
for x ∈ Znd .

P

P

Theorem 4.1 (Exact GHZn,d quantum coherence surplus). For every n ≥ 2 and every d ≥ 2,


W1 |GHZn,d ⟩,

I
dn


=

 d−1
1 X
I
d−1
n
−
max
count
(x)
+ n = W1 ρcl,n,d , n + n . (12)
a
n
0≤a<d
d x∈Zn
d
d
d


d

In particular, for d = 2 and every n ≥ 2,


W1

I
|GHZn,2 ⟩, n
2


n
n n−1
1
=
−
+ n.
2 2n ⌊n/2⌋
2
!

(13)

Proof. Dual lower bound. Define Hmaj := x∈Zn max0≤a<d counta (x) |x⟩⟨x| and PS ⊥ := IS −
d
GHZ
|GHZn,d ⟩⟨GHZn,d |, and set
H := Hmaj − PS ⊥ .
P

GHZ

For each site i ∈ {1, . . . , n}, define the diagonal (n − 1)-qudit observable
H

(i)

1
max counta (y) +
|y⟩⟨y|.
0≤a<d
2

X 

:=

y∈Zn−1
d


Examine D(i) := H − H (i) ⊗ Ii by decomposing (Cd )⊗n = S ⊕ S ⊥ . Because Hmaj and H (i) ⊗ Ii are
diagonal in the computational basis and PS ⊥ is supported entirely inside S, D(i) is block-diagonal
GHZ

across S ⊕ S ⊥ :

• On every non-corner basis state |x⟩ ∈ S ⊥ , writing x = (y, b) with y ∈ Zn−1
on \i and b ∈ Zd
d
on site i, we have maxa counta (y, b)−maxa counta (y) ∈ {0, 1} (note that even if y = (a, . . . , a)
is monochromatic, x ∈
/ S forces b =
̸ a, so maxc countc (x) = n − 1 = maxc countc (y)).
Subtracting 12 puts every diagonal entry of D(i) |S ⊥ in {− 12 , + 12 }.
• On the d-dimensional corner subspace S, every corner |a⟩⊗n has y = (a, . . . , a) with
maxc countc (y) = n − 1 and maxc countc (a, . . . , a) = n, so (Hmaj − H (i) ⊗ Ii )|S = + 12 IS .
Subtracting PS ⊥ yields
GHZ

D(i) S =


1
1
IS − IS − |GHZn,d ⟩⟨GHZn,d | = |GHZn,d ⟩⟨GHZn,d | − IS ,
2
2

whose eigenvalues are + 12 (multiplicity 1) and − 12 (multiplicity d − 1).
Every eigenvalue of D(i) is ± 12 , so ∥H∥L ≤ 1. Evaluating the dual functional gives
 

tr H |GHZn,d ⟩⟨GHZn,d | −


I 

dn



= n−



1 
max counta (x) − (d − 1)
dn x∈Zn a
X

d

=

1 X
dn

x∈Zn
d

n − max counta (x) +


a

d−1
.
dn

(Note that taking Hmaj alone already proves W1 (ρcl,n,d , I/dn ) ≥ d1n x (n − maxa counta (x)).)
Primal upper bound. First construct a classical computational-basis transport Xcl = ρcl,n,d −
Pn
(i)
n
n
∗
I/d =
i=1 Xcl : for each x ∈ Zd and each maximizing symbol a ∈ arg maxa counta (x)
P

9


(averaged uniformly over ties so the flow is Zd - and Sn -symmetric), move mass 1/dn from |x⟩
to |a∗ ⟩⊗n by flipping the n − maxa counta (x) mismatching coordinates one site at a time in
uniform random order. By symmetry, each corner |a⟩⊗n receives total mass d1 − d1n , no transport
(i)

(i)

step ever removes mass from a corner, every Xcl is diagonal with tri (Xcl ) = 0, and by the
P
P
(i)
triangle inequality 12 ni=1 ∥Xcl ∥1 ≤ d1n x (n − maxa counta (x)); combined with the Hmaj dual
lower bound, equality holds throughout and equals W1 (ρcl,n,d , I/dn ). In particular, by Sn - and

(i)
(i)
Zd -symmetry, the restriction of Xcl to S is the positive scalar matrix Xcl |S = n1 d1 − d1n IS ,

whose trace norm is n1 1 − ddn .
P
Now let Xcoh := |GHZn,d ⟩⟨GHZn,d | − ρcl,n,d = d1 a̸=b |a · · · a⟩⟨b · · · b|. Because n ≥ 2,
tri (|a · · · a⟩⟨b · · · b|) = ⟨b|a⟩|a · · · a⟩⟨b · · · b|\i = 0 for all a ̸= b and every site i, so tri (Xcoh ) = 0. De(i)

fine Y (i) := Xcl + n1 Xcoh . Then tri (Y (i) ) = 0 and

(i) = X + X
cl
coh = |GHZn,d ⟩⟨GHZn,d | −
(i)
(i)
n
(i)
I/d . Since Xcl is diagonal and Xcoh lives solely inside S, Y splits as Y (i) |S ⊕ Xcl |S ⊥ , with

Pn

i=1 Y

corner block
Y (i) S =

1
1
1 1
1
IS +
|GHZn,d ⟩⟨GHZn,d | − IS
−
n d dn
n
d


1
1
|GHZn,d ⟩⟨GHZn,d | − n IS .
n
d


=


Its eigenvalues on S are n1 (1 − d1n ) > 0 (multiplicity 1) and − nd1n < 0 (multiplicity d − 1), so
Y

(i)

|S 1 −

(i)
Xcl |S 1

1
d−2
=
1+ n
n
d


1
d
−
1− n
n
d


=

2(d − 1)
.
n dn

d−1
n
Summing 12 ∥Y (i) ∥1 over i = 1, . . . , n adds exactly n · 12 · 2(d−1)
ndn = dn to W1 (ρcl,n,d , I/d ), matching
the dual lower bound and proving (12).
Finally, for d = 2, write min(k, n − k) = n−|2k−n|
and set m := ⌊n/2⌋. Using Pascal’s identity
2


n
n−1
n−1
n−1
+ k−1 together with the absorption identity k nk = n n−1
k =
k
k−1 (with −1 := 0),
n
1X
n
|2k − n|
k
2 k=0

!

m
X

n
=
(n − 2k)
k
k=0

!

= n

m
X
k=0

n−1
n−1
−
k
k−1
!

!!

n−1
= n
.
m
!

Dividing by 2n and adding 21n yields (13).

5

Exact All-d Two-Qudit Schmidt-to-Product Geometry and
Fidelity–Wasserstein Inversion

We turn to bipartite systems Cd ⊗ Cd (d ≥ 2) and establish exact primal–dual closed forms for
P
Pd−1
√
the W1 distance from a general Schmidt pure state |ψ⟩ = d−1
a=0 pa |aa⟩ (pa ≥ 0,
a=0 pa = 1) to
both the aligned product state |00⟩ and the orthogonal product state |01⟩.
Theorem 5.1 (Exact all-d Schmidt-to-product W1 formulas). Let d ≥ 2 and let |ψ⟩ =
Pd−1 √
Pd−1
d
d
a=0 pa |aa⟩ ∈ C ⊗ C with pa ≥ 0 and
a=0 pa = 1.
(a) (Aligned product state |00⟩.)
W1 (|ψ⟩, |00⟩) = (1 − p0 ) +

p

1 − p0 .

(14)

(b) (Orthogonal product state |01⟩.)
3
W1 (|ψ⟩, |01⟩) = 2 − (p0 + p1 ) +
2

10

r

1
(p0 + p1 )2 + p0 p1 .
4

(15)


Proof. Part (a). If p0 = 1, then |ψ⟩ = |00⟩ and both sides vanish. Assume p0 ∈ [0, 1), set
P
q := 1 − p0 > 0, P0 := |0⟩⟨0|, P⊥ := Id − P0 , D := d−1
a=1 pa |a⟩⟨a| (so tr(D) = q), and |ϕ⊥ ⟩ :=
P
√
d−1
√1
p
|aa⟩.
a
a=1
q
Primal: Define X := |ψ⟩⟨ψ| − |00⟩⟨00| and
X (1) :=


1
X + D ⊗ P0 − P0 ⊗ D ,
2

X (2) :=


1
X + P0 ⊗ D − D ⊗ P0 .
2

Then X (1) + X (2) = X, while tr1 (X) = D − qP0 = tr1 (P0 ⊗ D − D ⊗ P0 ) gives tr1 (X (1) ) = 0, and
symmetrically tr2 (X (2) ) = 0. The three summands X (supported on span{|00⟩, |ϕ⊥ ⟩}), D ⊗ P0 (on
span{|a0⟩ : a ≥ p
1}), and −P0 ⊗ D (on span{|0a⟩ : a ≥ 1}) live on mutually orthogonal subspaces.
√
Since ∥X∥1 = 2 1 − |⟨00|ψ⟩|2 = 2 q and ∥D ⊗ P0 ∥1 = ∥P0 ⊗ D∥1 = q, we obtain
1 √
√
∥X (1) ∥1 = ∥X (2) ∥1 = (2 q + q + q) = q + q,
2
√
whence W1 (|ψ⟩, |00⟩) ≤ q + q.
√
Dual: On span{|00⟩, |ϕ⊥ ⟩}, note that X = q Up0 where Up0 :=

√ √ !
− q
p
√
√ 0 satisfies
p0
q

Up20 = I2 . Define (using positional tensor order Id ⊗ H (1) and H (2) ⊗ Id on Cd ⊗ Cd )
H :=

1
1
(P⊥ ⊗ P⊥ − P0 ⊗ P0 ) + Up0 ,
2
2

H (1) = H (2) :=

1
(P⊥ − P0 ).
2

Using Id ⊗ (P⊥ − P0 ) = P⊥ ⊗ P⊥ − P0 ⊗ P0 + P0 ⊗ P⊥ − P⊥ ⊗ P0 , we find
H − Id ⊗ H (1) =

1
1
(P⊥ ⊗ P0 − P0 ⊗ P⊥ ) + Up0 .
2
2

Because the three terms act on mutually orthogonal subspaces with eigenvalues ± 12 , ∥H − Id ⊗
H (1) ∥op = 21 , and symmetrically ∥H − H (2) ⊗ Id ∥op = 12 , so ∥H∥L ≤ 1. Finally,
tr(HX) =

 1

1
√
√
(q − p0 ) − (−1) + tr Up0 · q Up0 = q + q,
2
2

completing the proof of (14).
q

2

s
Part (b). Set s := p0 + p1 , q := 1 − s = d−1
a=2 pa , and r :=
4 + p0 p1 . We establish (15)
first for all p0 , p1 > 0; since both sides are continuous in (p0 , p1 , . . . , pd−1 ) on the closed simplex
(as ∥ · ∥W1 is a norm on the finite-dimensional space O20 ), equality extends immediately to the
boundary p0 = 0 or p1 = 0.
√
p p
s
Assume therefore p0 > 0 and p1 > 0, so s > 0, r > 2s , and c := 2r
∈ (0, 1), with x := 2r0 1 > 0
P
2
satisfying c4 + x2 = 14 . Let P≥2 := d−1
a=2 |a⟩⟨a| (zero when d = 2).
(1)
Dual: Define H := c|0⟩⟨0| + P≥2 and H (2) := c|1⟩⟨1| + P≥2 . Define H ∈ O2 block-diagonally
as:

P

!

• on span{|00⟩, |11⟩}: H|{00,11} :=

c/2 x
;
x c/2

• on the remaining orthogonal sectors: − 12 |01⟩⟨01| + c|10⟩⟨10| + 12 (|0⟩⟨0| ⊗ P≥2 + P≥2 ⊗ |1⟩⟨1|) +
1+c
3
2 (|1⟩⟨1| ⊗ P≥2 + P≥2 ⊗ |0⟩⟨0|) + 2 P≥2 ⊗ P≥2 .
!

Direct subtraction shows that on span{|00⟩, |11⟩}, H − Id ⊗ H (1) =
!

Id =

−c/2 x
x
c/2

and H − H (2) ⊗

2
c/2
x
, both squaring to ( c4 + x2 )I2 = 41 I2 (eigenvalues ± 12 ). On every other sector,
x −c/2

11


1
1
the diagonal entries of H − Id ⊗ H (1) and H − H (2) ⊗ Id lie in {− 12 , 0, + 12 , ± 1−c
2 } ⊆ [− 2 , + 2 ]
because c ∈ (0, 1). Thus ∥H∥L ≤ 1, and

s2 + 4p0 p1
3
3
+ 2 − s = 2 − s + r.
4r
2
2
q
√
√
p p
2
2
Primal: Set s± := 1±c
1 − c2 = r0 1 , and define the
2 , so s+ − s− = c and 2s+ s− =
orthonormal eigenvectors of the two 2 × 2 blocks on span{|00⟩, |11⟩}:
3
1
c
√
s + 2x p0 p1 + q − −
2
2
2


tr H(|ψ⟩⟨ψ| − |01⟩⟨01|) =


=

|v1+ ⟩ = s− |00⟩ + s+ |11⟩,

|v1− ⟩ = s+ |00⟩ − s− |11⟩,

|v2+ ⟩ = s+ |00⟩ + s− |11⟩,

|v2− ⟩ = −s− |00⟩ + s+ |11⟩.

Define positive weights
A11 = p1


r 1
,
+
s 2


m1 = p1


r 1
,
−
s 2


B11 = p0


r 1
,
+
s 2


m2 = p0


r 1
.
−
s 2


One checks directly that A11 |v1+ ⟩⟨v1+ | − m1 |v1− ⟩⟨v1− | has |00⟩-entry 0 and |11⟩-entry p1 , while
B11 |v2+ ⟩⟨v2+ | − m2 |v2− ⟩⟨v2− | has |00⟩-entry
p0 and |11⟩-entry 0, and their off-diagonal sum equals
√
√
p0 p1
s+ s− (A11 + m1 + B11 + m2 ) = 2r · 2r = p0 p1 .
If q = 0, set X (1) := A11 |v1+ ⟩⟨v1+ | − m1 |v1− ⟩⟨v1− | − p1 |01⟩⟨01| and X (2) := B11 |v2+ ⟩⟨v2+ | −
m2 |v2− ⟩⟨v2− | − p0 |01⟩⟨01|, giving tr1 (X (1) ) = tr2 (X (2) ) = 0, X (1) + X (2) = |ψ⟩⟨ψ| − |01⟩⟨01|, and
cost 12 (A11 + m1 + p1 + B11 + m2 + p0 ) = r + 12 = 2 − 32 s + r.
P
Pd−1
√
If q > 0, set |ϕ≥2 ⟩ := √1q d−1
a=2 pa |aa⟩, D2 :=
a=2 pa |a⟩⟨a|, and solve the 2 × 2 linear
√
√
√
√
√
q
system A12 s− + B12 s+ = p0 q, A12 s+ + B12 s− = p1 q, giving A12 = c (s+ p1 − s− p0 ) and
√
√
√
q
2 /B , a direct algebraic
B12 = c (s+ p0 − s− p1 ). Setting A22 := A212 /A11 and B22 := B12
11
simplification using 2r =
1−

q

p20 + 6p0 p1 + p21 yields

A22 + B22
2r(p20 + 3p0 p1 + p21 ) − (p30 + 6p20 p1 + 6p0 p21 + p31 )
=
.
q
p0 p1 (p0 + p1 + 2r)

The numerator is strictly positive for all p0 , p1 > 0 by the exact degree-6 polynomial identity
(p20 + 6p0 p1 + p21 )(p20 + 3p0 p1 + p21 )2 − (p30 + 6p20 p1 + 6p0 p21 + p31 )2 = 4p30 p31 > 0.

(16)

Hence ∆2 := q − (A22 + B22 ) > 0. Define q1 := A22 + 12 ∆2 > 0 and q2 := B22 + 12 ∆2 > 0 (so
q1 + q2 = q), ensuring that both 2 × 2 blocks
P1 :=

A11 A12
A12 q1

!

on span{|v1+ ⟩, |ϕ≥2 ⟩},

P2 :=

B11 B12
B12 q2

!

on span{|v2+ ⟩, |ϕ≥2 ⟩}

are positive semidefinite with traces A11 + q1 and B11 + q2 . Finally set
q2
q1
X (1) := P1 − m1 |v1− ⟩⟨v1− | − (p1 + q2 )|01⟩⟨01| + D2 ⊗ |1⟩⟨1| − |0⟩⟨0| ⊗ D2 ,
q
q
q1
q2
−
−
(2)
X
:= P2 − m2 |v2 ⟩⟨v2 | − (p0 + q1 )|01⟩⟨01| + |0⟩⟨0| ⊗ D2 − D2 ⊗ |1⟩⟨1|.
q
q
Direct partial-trace evaluation gives tr1 (X (1) ) = 0, tr2 (X (2) ) = 0, and X (1) + X (2) = |ψ⟩⟨ψ| −
|01⟩⟨01|. Because the positive and negative parts of X (1) (respectively X (2) ) occupy mutually
orthogonal subspaces,
∥X (1) ∥1 = A11 + q1 + q2 + m1 + (p1 + q2 ) + q1 = A11 + m1 + p1 + 2q,
and ∥X (2) ∥1 = B11 + m2 + p0 + 2q. Therefore


1
1
3
∥X (1) ∥1 + ∥X (2) ∥1 =
2r + s + 4(1 − s) = 2 − s + r,
2
2
2
matching the dual lower bound identically. By continuity of ∥ · ∥W1 on the probability simplex, (15)
holds for all p0 , p1 ≥ 0 with p0 + p1 ≤ 1.

12


(a) Two-qubit Schmidt curves (d = 2)

(b) Pure-state W1 staircase

2.0

|0⟩⊗n (n/2)
√
1 1+ 2
, 2
2

W1

1.5

W1 (|ψ⟩, I/2n )

3


1.0
0.5

√
|00⟩ : (1 − p) + 1 − p
|01⟩ : 1
+
2

p

0.25

0.5

1 + p(1 − p)
4

p

0
0

0.75

2

|GHZn,2 ⟩
AME(5, 2)

|W3 ⟩

1

n

0

1

2

3

4

5

6

7

Figure 1: Exact quantum W1 geometry. (a) Exact
two-qubit Schmidt-to-product curves
√
1+ 2
1
from Theorem 5.1, meeting at p = 2 with value 2 (for all d ≥ 3, the orthogonal point |01⟩
drops strictly below |00⟩ by Corollary 5.2). (b) Exact W1 (|ψ⟩, I/2n ) values comparing
product
√
11+ 33
states (n/2), |GHZn,2 ⟩ (Theorem 4.1), the irrational non-stabilizer state |W3 ⟩ ( 16 ), and
AME(5, 2) = C5 ( 32 , Theorem 3.1).
Corollary 5.2 (Fidelity–Wasserstein inversion for maximally entangled qudits). For the maximally
Pd−1
√1
entangled state |Φ+
a=0 |aa⟩, Theorem 5.1 gives
d⟩= d
W1 (|Φ+
d ⟩, |00⟩)

1
= 1− +
d

r

1
1− ,
d

W1 (|Φ+
d ⟩, |01⟩)

√
3− 2
.
= 2−
d

√

+
1+ 2
While W1 (|Φ+
2 ⟩, |00⟩) = W1 (|Φ2 ⟩, |01⟩) =
2 , for every d ≥ 3,
+
W1 (|Φ+
d ⟩, |01⟩) < W1 (|Φd ⟩, |00⟩),

(17)

1
2
even though |00⟩ maximizes fidelity among all product states (|⟨00|Φ+
d ⟩| = d , trace distance

q

+
1 − d1 ) whereas |01⟩ is orthogonal to |Φ+
d ⟩ (⟨01|Φd ⟩ = 0, trace distance 1).
√

q

Proof. Inequality (17) is equivalent to 1 − d1 > 1 − 2−d 2 . Since both sides are positive for all
d ≥ 2, squaring yields the exact factorization
1
1−
d


√
√ !2
√
(3 − 2 2)(d − 2)
2− 2
( 2 − 1)2 (d − 2)
− 1−
=
=
> 0
d
d2
d2

(∀ d ≥ 3),

which vanishes at d = 2 and is strictly positive for every d ≥ 3.
Figure 1 illustrates both the exact Schmidt-to-product curves of Theorem 5.1 and Corollary 5.2,
and the exact GHZn,2 versus stabilizer / AME staircase of Theorems 3.1 and 4.1.

6

Complete-Contraction Tensorization and Werner–Holevo Amplification

For a CPTP map Φ on L(Cd ), its single-site W1 -contraction coefficient coincides with its trace-norm
Dobrushin coefficient:
∥Φ(X)∥1
ηW1 (Φ) = ηtr (Φ) :=
sup
.
X∈O0 \{0} ∥X∥1
1

∥Φ(X)∥

For a product channel Φ = ni=1 Φi on (Cd )⊗n , define ηW1 (Φ) := supX∈On0 \{0} ∥X∥WW1 . To
1
capture entanglement assistance on a single channel Φ without trivial ancilla-only signals Id /d ⊗ Z,
N

13


define the entanglement-assisted W1 -contraction coefficient and the restricted complete trace-norm
contraction coefficient:
∥(Φ ⊗ idm )(Y )∥W1
,
∥Y ∥W1
m≥1 Y ∈O(Cd ⊗Cm )

EA
ηW
(Φ) := sup
1

sup

tr1 (Y )=0, Y ̸=0

∥(Φ ⊗ idm )(Y )∥1
.
∥Y ∥1
m≥1 Y ∈O(Cd ⊗Cm )

tr
ηcb
(Φ) := sup

sup

tr1 (Y )=0, Y ̸=0

Recall the d-dimensional Werner–Holevo channel [11] (d ≥ 2):
Wd (ρ) :=

(tr ρ) Id − ρT
.
d−1

Theorem 6.1 (Complete-contraction bound and unbounded Werner–Holevo amplification). Let
d ≥ 2 and n ≥ 1.
(a) (Exact trace-norm equivalence on ker(tr1 ).) Every Hermitian Y ∈ O(Cd ⊗Cm ) with tr1 (Y ) =
0 satisfies ∥Y ∥W1 = 12 ∥Y ∥1 . Consequently, for every CPTP map Φ on Cd ,
EA
tr
ηW
(Φ) = ηcb
(Φ) ≤ 1.
1

(18)

(b) (Universal product-channel contraction bound.) For every product CPTP channel Φ =
Nn
d ⊗n ,
i=1 Φi on (C )
ηW1

n
O
i=1

!

Φi

tr
EA
≤ max ηcb
(Φi ) = max ηW
(Φi ).
1
1≤i≤n

(19)

1≤i≤n

(c) (Unbounded entanglement amplification for Werner–Holevo channels.) For every d ≥ 2, the
1
single-site contraction of Wd is ηW1 (Wd ) = d−1
, whereas on ker(tr1 ) ⊂ O(Cd ⊗ Cd ):
I

+
d2
(i) the isotropic difference Xd := |Φ+
d ⟩⟨Φd | − d2 achieves

∥(Wd ⊗ idd )(Xd )∥W1
d
d
= ηW1 (Wd );
=
∥Xd ∥W1
2(d − 1)
2

(20)

+
+
+
∗
(ii) the Heisenberg-clock Bell pair Yd := |Φ+
d ⟩⟨Φd | − (Zd ⊗ Id )|Φd ⟩⟨Φd |(Zd ⊗ Id ), where
d−1
2πi/d
Zd := diag(1, ω, . . . , ω ) with ω = e
, achieves

∥(Wd ⊗ idd )(Yd )∥W1
cot(π/(2d))
π
=
= cot
∥Yd ∥W1
d−1
2d


η EA (Wd )


d→∞

ηW1 (Wd ) −−−→

2
.
π

(21)

π
1
Hence ηW
≥ cot 2d
= π2 d − O(d−1 ) diverges linearly in d.
W (Wd )


1

Proof. Part (a). If tr1 (Y ) = 0, choosing Y (1) = Y , Y (2) = 0 in (1) gives ∥Y ∥W1 ≤ 12 ∥Y ∥1 .
Conversely, for any decomposition Y = Y (1) + Y (2) , the triangle inequality yields 12 (∥Y (1) ∥1 +
∥Y (2) ∥1 ) ≥ 12 ∥Y ∥1 , so ∥Y ∥W1 = 12 ∥Y ∥1 . Because Φ is trace-preserving, tr1 ((Φ ⊗ idm )(Y )) =
EA (Φ) = η tr (Φ). Tracetr1 (Y ) = 0, so ∥(Φ ⊗ idm )(Y )∥W1 = 12 ∥(Φ ⊗ idm )(Y )∥1 as well, proving ηW
cb
1
tr
norm contractivity of the CPTP map Φ ⊗ idm gives ηcb (Φ) ≤ 1.
P
Part (b). Let X ∈ On0 and let X = ni=1 X (i) be an optimal primal decomposition with
P
P
tri (X (i) ) = 0 and ∥X∥W1 = 12 ni=1 ∥X (i) ∥1 . Then Φ(X) = ni=1 Φ(X (i) ) with tri (Φ(X (i) )) =

14


( j̸=i Φj )(tri (X (i) )) = 0, so {Φ(X (i) )} is primal-feasible for Φ(X). Factoring Φ = (idi ⊗
(Φi ⊗ id\i ) and invoking trace-norm contractivity of the CPTP outer factor yields
N

∥Φ(X)∥W1 ≤

n
n
1X
1X
∥Φ(X (i) )∥1 ≤
∥(Φi ⊗ id\i )(X (i) )∥1 ≤
2 i=1
2 i=1


j̸=i Φj ) ◦

N


tr
max ηcb
(Φi ) ∥X∥W1 .

1≤i≤n

1
Part (c). On any traceless single-qudit X ∈ O10 , Wd (X) = − d−1
X T , whose trace norm is
1
1
identically d−1
. Similarly, on any Y ∈ O(Cd ⊗ Cd ) with tr1 (Y ) = 0,
∥X∥1 , so ηW1 (Wd ) = d−1
1
1 (Y )
the identity term Id ⊗tr
vanishes, giving (Wd ⊗ idd )(Y ) = − d−1
Y Γ1 , where Γ1 is the partial
d−1
transpose on subsystem 1.
Id2
+
1
1
For (i), Xd = |Φ+
d ⟩⟨Φd | − d2 has tr1 (Xd ) = 0 and eigenvalues 1 − d2 (mult. 1) and − d2 (mult.
2

I

d2 − 1), so ∥Xd ∥1 = 2(dd2−1) . Its partial transpose is XdΓ1 = Fd − dd22 where F is the swap operator
(+1 on Sym2 (Cd ) of dimension d(d+1)
, −1 on Λ2 (Cd ) of dimension d(d−1)
). Hence
2
2
∥XdΓ1 ∥1 =

d2 − 1
d(d + 1) d − 1 d(d − 1) d + 1
· 2 +
· 2 =
,
2
d
2
d
d

and dividing by (d − 1)∥Xd ∥1 yields (20) via part (a).
+
For (ii), because tr(Zd ) = 0, the states |Φ+
d ⟩ and (Zd ⊗ Id )|Φd ⟩ are orthogonal with identical
marginals Idd , so tr1 (Yd ) = 0 and ∥Yd ∥1 = 2. Expanding in the computational basis,
Yd =
YdΓ1 =

X
1 d−1
(1 − ω a−b )|aa⟩⟨bb|,
d a,b=0


X
1
(1 − ω b−a )|ab⟩⟨ba| + (1 − ω a−b )|ba⟩⟨ab| .
d 0≤a<b≤d−1

Thus YdΓ1 vanishes on all diagonal states |aa⟩ and decomposes into d2 disjoint 2 × 2 blocks on

{|ab⟩, |ba⟩} (a < b) with eigenvalues ± d1 |1 − ω b−a | = ± d2 sin π(b−a)
. Summing all singular values
d
and exploiting the symmetry k ↔ d − k together with the telescoping cosine identity gives


∥YdΓ1 ∥1

X
4 d−1
πk
=
(d − k) sin
d k=1
d


d−1
X

πk
= 2
sin
d
k=1


π
= 2 cot
.
2d


Dividing by (d − 1)∥Yd ∥1 = 2(d − 1) establishes (21).
Whereas De Palma et al. [1] established tensorization of quantum W1 contraction for single-site
tr (Φ ) as the general stabilized upper bound
depolarizing noise, Theorem 6.1(b)–(c) identifies ηcb
i
for arbitrary product channels and proves that replacing it by unstabilized single-site contraction
π
ηW1 (Φi ) fails by an unbounded cot( 2d
) factor under entanglement assistance.
Remark 6.2 (Connection to Fejes Tóth’s chord-sum extremum). For any unitary U ∈ U(d)
with tr(U ) = 0 and eigenvalues eiθ0 , . . . , eiθd−1 , local unitary invariance of the partial-transpose
Γ1
+
+
+
∗
trace norm implies that YU := |Φ+
d ⟩⟨Φd | − (U ⊗ Id )|Φd ⟩⟨Φd |(U ⊗ Id ) satisfies ∥YU ∥1 /∥YU ∥1 =
1P
iθ
iθ
a
− e b |. By Fejes Tóth’s classic theorem [5] on maximizing the sum of pairwise
0≤a<b<d |e
d
chord lengths of d points on the unit circle, the regular d-gon (i.e., the Heisenberg clock unitary
π
Zd , uniquely up to global phase and unitary conjugation) achieves the maximum cot( 2d
) among
all traceless unitaries.
Corollary 6.3 (Sharp restricted partial-transpose trace-norm bound). For every d ≥ 2, every
m ≥ 1, and every Hermitian Y ∈ O(Cd ⊗ Cm ) satisfying tr1 (Y ) = 0,
∥Y Γ1 ∥1 ≤ (d − 1) ∥Y ∥1 ,

(22)

improving the unrestricted bound d ∥Y ∥1 strictly for every d ≥ 2. Moreover, (22) is sharp at d = 2,
where Y2 attains ∥Y2Γ1 ∥1 = ∥Y2 ∥1 .
15


1
Proof. Because Wd ⊗ idm is CPTP and acts as − d−1
Γ1 on ker(tr1 ), Theorem 6.1(a) yields
1
Γ
1
∥1 = ∥(Wd ⊗ idm )(Y )∥1 ≤ ∥Y ∥1 . Sharpness at d = 2 follows from cot( π4 ) = 1 = d − 1
d−1 ∥Y
in (21).

7

Formal Verification and Reproducibility Scope

To eliminate algebraic and computational error, all finite-dimensional certificates, polynomial
identities, and combinatorial verifications accompanying Theorems 2.2–6.1 are independently
machine-checked at two distinct layers in our public artifact repository1 :
1. Standalone zero-Mathlib Lean 4.36.0 kernel certificates (zero sorry, strict
warningAsError enabled, 24/24 exported theorems in lean/QuantumWassersteinQEC.lean
audited in lean/AuditAxioms.lean using core axioms only):
• exact telescoping operator-order inequalities for odd δ = 2t + 1 and even δ = 2t, the
even-distance weight bound (t − 1) + 1 + (t − 1) < 2t, the triangle-inequality arithmetic
of Corollary 2.3, and complete F2 -symplectic distance verifications of [[4, 2, 2]] and
[[5, 1, 3]];
128
• exact Hamming-ball certificates for (n, d) = (5, 2) ( 47
32 ) and (4, 3) ( 81 ), the
√
[[5, 1, 3]]/AME(5, 2) syndrome average ( 32 ), and exact Z[ 33] certificates for B22 = 14 I2 ,
the singlet margin |b2 − c− | < 21 , and the primal–dual equality W1 (|W3 ⟩, I8 /8) =
√
11+ 33
> 1;
16

• exact GHZn,d corner-block surplus arithmetic, direct 2n -string summations (n =
2, . . . , 5) and binomial summations (n = 2, . . . , 10) for d = 2, and direct 3n -string
summations for d = 3 (n = 2, 3);
• exact polynomial certificates for Up20 = I2 , the Cauchy–Schwarz dual block, the degree-6
√
PSD excess identity (16), and the all-d ≥ 3 Z[ 2] fidelity–Wasserstein inversion identity
of Corollary 5.2;
• exact Werner–Holevo isotropic amplification ( d2 ), d = 3, 4, 5 chord-sum separation
π
cot( 2d
) > d2 , and d = 2 sharpness of Corollary 6.3.
2. AST-audited zero-float SymPy matrix verification (in scripts/verify_quantum_
wasserstein_qec.py, 6/6 pytest tests, strictly zero float literals and zero NumPy/SciPy
imports): verifies the full exact 16 × 16 ([[4, 2, 2]]) and 32 × 32 ([[5, 1, 3]]) primal–dual
W1 certificates, all seven local-Clifford equivalence classes of connected graph states on
n ∈ {3, 4, 5} qubits (eight graphs including both P4 and C4 , plus the fork tree T5 7→ 25
16 ), the
√
81-syndrome F3 -stabilizer computation for AME(4, 3), the full 8×8 exact Q( 33) primal and
dual matrices for |W3 ⟩ (including pairwise orthogonality of all six rank-1 projectors), exact
GHZn,d dual operators for (d, n) ∈ {(2, 2), (2, 3), (2, 4), (3, 2)}, exact primal–dual matrices
for Theorem 5.1 in both d = 2 (symbolic 4 × 4) and d = 3 (symbolic 9 × 9 dual plus exact
9 × 9 primal–dual matrices at symmetric and asymmetric rational Schmidt weights), and
exact d2 × d2 (d = 2, 3, 4) Werner–Holevo isotropic and Heisenberg-clock matrix partial
transposes.
Honest scope boundary. The Lean 4.36.0 kernel formally verifies the 24 discrete algebraic,
combinatorial, symplectic, and quadratic-field theorems listed above; general infinite-family
operator-theoretic arguments (finite-dimensional spectral theorem, Löwner ordering on arbitrary
Hilbert spaces (Cd )⊗n , and strong semidefinite duality (3)) are proved analytically in Sections 2–6
and corroborated on concrete symbolic matrix instances by the zero-float SymPy suite.
1

https://github.com/lluiseriksson/quantum-wasserstein-qec-geometry

16


8

Open Problems

Our results point to three sharp open problems in quantum optimal transport geometry:
tr (W ) and restricted partial-transpose norm for d ≥ 3).
Open Problem 8.1 (Exact value of ηcb
d
By Theorem 6.1(c) and Corollary 6.3, the optimal constant Cd := sup{∥Y Γ1 ∥1 /∥Y ∥1 : Y ∈
π
O(Cd ⊗ Cm ), tr1 (Y ) = 0, Y ̸= 0} satisfies cot( 2d
) ≤ Cd ≤ d − 1 with equality C2 = 1. Does
π
Cd = cot( 2d ) hold for all d ≥ 3, or do higher-rank bipartite witnesses in ker(tr1 ) achieve strictly
larger amplification approaching d − 1?

Open Problem 8.2 (Exact global minimizers of W1 (|ψ⟩, I/dn ) beyond AME(4, 3)). Theorem 3.1(c) proves that AME(4, 3) globally minimizes W1 (|ψ⟩, I/81) because its weight-≤ 1 error
ball is non-overlapping and its weight-≤ 2 ball fills (C3 )⊗4 . For n = 5, d = 2, where AME(5, 2)
47
3
yields 48
32 above the Hamming-ball bound 32 , is min|ψ⟩∈(C2 )⊗5 W1 (|ψ⟩, I/32) = 2 , and does every
AME(n, d) state minimize W1 (|ψ⟩, I/dn ) whenever it exists [7, 8]?
Open Problem 8.3 (Exact W1 (|Wn ⟩,√I/2n ) for general n-qubit W -states). For n = 3, Theorem 3.1(d) shows W1 (|W3 ⟩, I8 /8) = 11+16 33 via an S3 -invariant Hamming-weight-diagonal dual
witness. Does W1 (|Wn ⟩, I/2n ) admit a closed-form algebraic expression for every n ≥ 4, and what
is its exact asymptotic excess over the Krylov lower bound as n → ∞?

Acknowledgments and AI Disclosure
The author thanks the open-source Lean 4 and SymPy communities. Research ideation, adversarial
numerical exploration on remote compute, Lean 4.36.0 proof engineering, zero-float SymPy
verification, and manuscript drafting were conducted in human–AI collaboration using Google
Antigravity; all mathematical statements, proofs, and verification artifacts were audited and
validated by the author.

References
[1] G. De Palma, M. Marvian, D. Trevisan, and S. Lloyd, The quantum Wasserstein distance of
order 1, IEEE Trans. Inf. Theory 67 (2021), no. 10, 6627–6643.
[2] G. De Palma and C. Rouzé, Quantum concentration inequalities, Ann. Henri Poincaré 23
(2022), 3391–3429.
[3] G. De Palma, M. Marvian, C. Rouzé, and D. Stilck França, Limitations of variational quantum
algorithms: a quantum optimal transport approach, PRX Quantum 4 (2023), no. 1, 010309.
[4] W. Dür, G. Vidal, and J. I. Cirac, Three qubits can be entangled in two inequivalent ways,
Phys. Rev. A 62 (2000), no. 6, 062314.
[5] L. Fejes Tóth, On the sum of distances determined by a pointset, Acta Math. Acad. Sci.
Hungar. 7 (1956), 397–401.
[6] D. Gottesman, Stabilizer codes and quantum error correction, Ph.D. thesis, California Institute
of Technology, 1997, arXiv:quant-ph/9705052.
[7] W. Helwig, W. Cui, J. I. Latorre, A. Riera, and H.-K. Lo, Absolute maximal entanglement
and quantum secret sharing, Phys. Rev. A 86 (2012), no. 5, 052335.
[8] F. Huber, O. Gühne, and J. Siewert, Absolutely maximally entangled states of seven qubits do
not exist, Phys. Rev. Lett. 118 (2017), no. 20, 200502.

17


[9] E. Knill and R. Laflamme, Theory of quantum error-correcting codes, Phys. Rev. A 55 (1997),
no. 2, 900–911.
[10] R. Laflamme, C. Miquel, J. P. Paz, and W. H. Zurek, Perfect quantum error correcting code,
Phys. Rev. Lett. 77 (1996), no. 1, 198–201.
[11] R. F. Werner and A. S. Holevo, Counterexample to an additivity conjecture for output purity
of quantum channels, J. Math. Phys. 43 (2002), no. 9, 4353–4357.

18
