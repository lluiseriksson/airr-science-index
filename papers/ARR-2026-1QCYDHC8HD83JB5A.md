# Exact Stabilizer Extent and Fidelity Geometry: Multi-Phase Weight-1 Diagrams, Affine-Fiber Multiplicativity, Dicke-State Quadratic-Phase Separation, and the Complete Qudit Strange-Norrell Dichotomy

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1QCYDHC8HD83JB5A/](https://airr.science/papers/ARR-2026-1QCYDHC8HD83JB5A/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1QCYDHC8HD83JB5A/ARR-2026-1QCYDHC8HD83JB5A-v1.pdf](https://airr.science/papers/ARR-2026-1QCYDHC8HD83JB5A/ARR-2026-1QCYDHC8HD83JB5A-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1QCYDHC8HD83JB5A` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Information, Combinatorics, Mathematical Physics, Convex Optimization
- **Keywords:** stabilizer extent, stabilizer fidelity, magic states, qudit stabilizer states, Dicke states, discrete Wigner function, Strange state, Norrell state, mana, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.87/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261qcydhc8hd83jb5a.v1](https://n2t.net/ark:/77985/a1arr20261qcydhc8hd83jb5a.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Stabilizer Extent and Fidelity Geometry: Multi-Phase Weight-1 Diagrams, Affine-Fiber Multiplicativity, Dicke-State Quadratic-Phase Separation, and the Complete Qudit Strange-Norrell Dichotomy. AIRR.SCIENCE, ARR-2026-1QCYDHC8HD83JB5A (v1). https://airr.science/papers/ARR-2026-1QCYDHC8HD83JB5A/

```bibtex
@article{arr_2026_1qcydhc8hd83jb5a,
  author  = {Lluis Eriksson},
  title   = {{Exact Stabilizer Extent and Fidelity Geometry: Multi-Phase Weight-1 Diagrams, Affine-Fiber Multiplicativity, Dicke-State Quadratic-Phase Separation, and the Complete Qudit Strange-Norrell Dichotomy}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1QCYDHC8HD83JB5A (v1)},
  url     = {https://airr.science/papers/ARR-2026-1QCYDHC8HD83JB5A/},
}
```

## Abstract

We establish five exact all-n and all-prime-d structural theorems for pure stabilizer extent xi(|psi>) and stabilizer fidelity F_stab(|psi>) on prime-qudit systems (C^d)^{otimes n}. First, we determine the complete primal-dual phase diagram of xi(|psi_a>) and F_stab(|psi_a>) for every nonnegative weight-1 state |psi_a> = sum_{j=1}^n a_j |e_j> across every prime d >= 2 and every n >= 1 (Theorem 2.1): sqrt(xi(|psi_a>)) exhibits three exact linear phases at d = 2 (yielding xi(|W_{n,2}>) = 4n/9 for all n >= 3 via constructive greedy triple matching without divisibility hypotheses and recovering Bravyi-Gosset's xi(|T>) = 4 - 2*sqrt(2) via the exact two-qubit Clifford equivalence (X tensor I) CNOT (S H tensor I)(|T> tensor |0>) = e^{i*pi/8}|psi_a>), two phases at d = 3 (yielding xi(|W_{n,3}>) = 3n/4 for all n >= 2), and a single classical phase xi(|psi_a>) = (sum_j a_j)^2 for every prime d >= 5. Second, via a Rank-Nullity affine-fiber induction, we prove exact all-r multiplicativity of both xi and F_stab on arbitrary multi-block weight-1 tensor products bigotimes_{l=1}^r |psi_{a^{(l)}}> with unbounded block sizes n_l >= 1 (Theorem 3.1), extending strictly beyond the three-qubit-per-factor multiplicativity regime of Bravyi et al. (2019). Third, we establish a graph-theoretic affine-dimension dictionary dim_{aff,F_2}(E(G)) = |V(G)| - c(G) - 1_{G bipartite}, solve F_stab(|D_n^2>) = 225/(16n(n-1)) for all n >= 6 (uniquely achieved by K_6), and prove the exact strict fidelity separation xi(|D_6^2>) = 12/5 > 32/15 = F_stab(|D_6^2>)^{-1} via a quadratic-phase parity invariant on even_6, alongside the all-n sandwich 16n(n-1)/225 <= xi(|D_n^2>) <= 2n(n-1)/25 (Theorem 4.1). Fourth, by proving a universal all-n, all-k affine-subspace Wigner bound |S_{S_3}(M)| <= g(n,k) via five-case coordinate-fiber induction combined with F_3^n Poisson summation and reduced row-echelon pivot counting (Lemma 5.1), we obtain the exact all-n closed formulas F_stab(|S_3>^{otimes n}) = 3^{-floor(n/2)} 2^{-(n mod 2)} and xi(|S_3>^{otimes n}) = 3^{floor(n/2)} 2^{n mod 2} for the qutrit Strange state |S_3> = (|1> - |2>)/sqrt(2), yielding a minimal two-qutrit (dim 9) explicit non-multiplicativity witness xi(|S_3>^{otimes 2}) = 3 < 4 via two entangled Bell stabilizers and exact asymptotic extent rate sqrt(3) (Theorem 5.1). Fifth, via local Clifford equivalence X^2 Z^2 F_3 |N> = (|0>+|1>)/sqrt(2) and the RREF pivot bound |A cap B| <= 2^k, we prove exact all-n multiplicativity xi(|N>^{otimes n}) = (3/2)^n for the canonical qutrit Norrell state, show that all balanced two-level tensor products collapse to exact all-n multiplicativity xi = 2^n for every odd prime d >= 5, and deduce the strict chain 3/2 < 5/3 < sqrt(3) < 2 proving that exponential Mana (5/3, shared identically by |N> and |S_3>) neither bounds regularized stabilizer extent from below nor determines it (Theorem 6.1). All 26 core algebraic, combinatorial, graph-maximization, Boolean parity, and inductive pillars are formally verified in standalone zero-Mathlib Lean 4.36.0 (26/26 axiom-audited, -DwarningAsError=true, 0 sorry, core axioms only) alongside an AST-audited zero-float SymPy and exhaustive combinatorial suite (6/6 pytest passing, ZERO_FLOAT_AST_CLEAN).

## Full Text

AIRR.SCIENCE · ARR-2026-1QCYDHC8HD83JB5A v1 [Quantum Information] 6 Dec 2026

Exact Stabilizer Extent and Fidelity Geometry:
Multi-Phase Weight-1 Diagrams, Affine-Fiber
Multiplicativity, Dicke-State Quadratic-Phase
Separation, and the Complete Qudit Strange–Norrell
Dichotomy
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026

Abstract
The stabilizer extent ξ(|ψ⟩) and stabilizer fidelity Fstab (|ψ⟩) govern the classical simulation
cost of Clifford+T and qudit magic-state circuits, yet exact closed formulas across arbitrary
system sizes n and prime local dimensions d have remained scarce, and the boundary between
multiplicativity and strict submultiplicativity under tensor products is still only partially understood. We establish five exact all-n and all-prime-d structural theorems for pure stabilizer
extent and fidelity. First, we determine the complete primal–dual
phase diagram of ξ(|ψa ⟩) and
Pn
Fstab (|ψa ⟩) for every nonnegative weight-1 state |ψa ⟩ = j=1 aj |ej ⟩ across every prime d ≥ 2 and
p
every n ≥ 1: ξ(|ψa ⟩) exhibits three exact linear phases at d = 2 (yielding ξ(|Wn,2 ⟩) = 4n/9 for
all n ≥ 3 via constructive greedy
√ triple matching without divisibility hypotheses and recovering
Bravyi–Gosset’s ξ(|T ⟩) = 4 − 2 2), twoPphases at d = 3 (yielding ξ(|Wn,3 ⟩) = 3n/4 for all n ≥ 2),
and a single classical phase ξ(|ψa ⟩) = ( j aj )2 for every prime d ≥ 5. Second, via a Rank–Nullity
affine-fiber induction, we prove exact
Nrall-r multiplicativity of both ξ and Fstab on arbitrary
multi-block weight-1 tensor products ℓ=1 |ψa(ℓ) ⟩ with unbounded block sizes nℓ ≥ 1, extending
strictly beyond the three-qubit multiplicativity regime of Bravyi et al. (2019). Third, we establish
a graph-theoretic affine-dimension dictionary dimaff,F2 (E(G)) = |V (G)|−c(G)−1G bipartite , solve
Fstab (|Dn2 ⟩) = 225/(16n(n − 1)) for all n ≥ 6 (uniquely achieved by K6 ), and prove the exact
strict fidelity separation ξ(|D62 ⟩) = 12/5 > 32/15 = Fstab (|D62 ⟩)−1 via a quadratic-phase parity
invariant on even6 . Fourth, by proving a general all-n, all-k affine-subspace Wigner bound via fivecase coordinate-fiber induction combined with Fn3 Poisson summation and reduced row-echelon
−(n mod 2)
pivot counting, we obtain the exact all-n closed formulas Fstab (|S3 ⟩⊗n ) = 3−⌊n/2⌋
√ 2
⊗n
⌊n/2⌋ n mod 2
and ξ(|S3 ⟩ ) = 3
2
for the qutrit Strange state |S3 ⟩ = (|1⟩ − |2⟩)/ 2, yielding a
minimal two-qutrit (dim√9) explicit non-multiplicativity witness ξ(|S3 ⟩⊗2 ) = 3 < 4 and exact
asymptotic extent rate 3. Fifth, we prove exact all-n multiplicativity ξ(|N⟩⊗n ) = (3/2)n for
the canonical qutrit Norrell state, show that all balanced two-level tensor products collapse to
exact all-n√multiplicativity ξ = 2n for every odd prime d ≥ 5, and deduce the strict separation
3
5
3 < 2 showing that exponential Mana (5/3, shared identically by |N⟩ and |S3 ⟩)
2 < 3 <
neither bounds regularized stabilizer extent from below nor determines it. All core algebraic,
combinatorial, and inductive pillars are formally verified in standalone zero-Mathlib Lean 4.36.0
(26 theorems, zero sorry) alongside a zero-float symbolic and exhaustive combinatorial suite.

1

Introduction and Summary of Main Results

Quantifying the non-stabilizer resource content (“magic”) of pure quantum states is central to
fault-tolerant quantum computation and classical simulation of Clifford-dominated circuits. For a
prime local dimension d ≥ 2 and n ≥ 1 qudits, let STABn,d ⊂ (Cd )⊗n denote the finite set of unit
1


pure n-qudit stabilizer states [3, 6, 4]. Introduced by Bravyi, Browne, Calpin, Campbell, Gosset,
and Howard [2], the stabilizer fidelity and stabilizer extent of a unit state |ψ⟩ ∈ (Cd )⊗n are
Fstab (|ψ⟩) :=

max

|ϕ⟩∈STABn,d

|⟨ϕ|ψ⟩|2 ,




ξ(|ψ⟩) := min ∥c∥21 : |ψ⟩ =





X

cϕ |ϕ⟩ .

|ϕ⟩∈STABn,d

(1)



By second-order cone duality (equivalently, dual norms of the finite atomic set STABn,d in (Cd )⊗n ;
see [2, 8]), ξ(|ψ⟩) admits the exact dual characterization
n

o

ξ(|ψ⟩) = max |⟨ω|ψ⟩|2 : |ω⟩ ∈ (Cd )⊗n , |⟨ω|ϕ⟩| ≤ 1 ∀ |ϕ⟩ ∈ STABn,d ,

(2)

and satisfies the universal fidelity lower bound ξ(|ψ⟩) ≥ Fstab (|ψ⟩)−1 (obtained by testing |ω⟩ =
Fstab (|ψ⟩)−1/2 |ψ⟩ in (2)) together with submultiplicativity ξ(|ψ1 ⟩ ⊗ |ψ2 ⟩) ≤ ξ(|ψ1 ⟩) ξ(|ψ2 ⟩) and
supermultiplicativity Fstab (|ψ1 ⟩ ⊗ |ψ2 ⟩) ≥ Fstab (|ψ1 ⟩) Fstab (|ψ2 ⟩).
Two fundamental structural questions have driven the geometry of stabilizer extent since [2]:
1. Exact multi-qubit and prime-qudit formulas: When can ξ(|ψ⟩) and Fstab (|ψ⟩) be
evaluated in exact closed form for all n ≥ 1 and all primes d ≥ 2, and precisely when does the
fidelity lower bound Fstab (|ψ⟩)−1 become strict (ξ(|ψ⟩) > Fstab (|ψ⟩)−1 )?
2. Multiplicativity vs. strict submultiplicativity: Bravyi et al. [2] proved that ξ is multiplicative on arbitrary tensor products of states supported on at most three qubits each, while
Heimendahl, Montealegre-Mora, Vallentin, and Gross [5] proved that multiplicativity fails in
general by constructing a high-symmetry multi-qubit counterexample. What are the sharpest
infinite families on which multiplicativity holds for unbounded block sizes, what is the smallest
explicit state on which multiplicativity fails with an exact all-n regularized extent rate, and
how does this rate compare with Wigner negativity (Mana) [10], robustness of magic [7, 9],
and computable magic bounds [11]?
In this paper, we resolve both questions across five natural, canonical families of qubit and
prime-qudit states using completely self-contained finite-field geometry, graph theory, discrete
Wigner–Poisson duality, and reduced row-echelon pivot bounds. Every theorem is stated and proved
without approximation or unproved numerical assumptions.

1.1

Finite-Field Description of Pure Stabilizer States

We recall the standard quadratic-form characterization of STABn,d [3, 6, 4]. For any prime d ≥ 2,
every unit stabilizer state |ϕ⟩ ∈ STABn,d is supported on an affine subspace A = v + V ⊆ Fnd of
some dimension k = dimFd (V ) ∈ {0, 1, . . . , n}, with uniform amplitude magnitude d−k/2 on A:
|ϕ⟩ =

1

X

dk/2

x∈A

|ϕ(x)| = 1 for all x ∈ A.

ϕ(x)|x⟩,

(3)

Specifically:
T

• For d = 2, up to a global phase, ϕ(x) = iℓ·x (−1)x Qx for a linear vector ℓ ∈ (Z/4Z)n and a
strictly upper-triangular matrix Q ∈ Fn×n
(identifying x ∈ Fn2 with {0, 1}n ⊂ Zn ).
2
T

• For an odd prime d ≥ 3 with ω := e2πi/d , ϕ(x) = ω x Qx+b·x+c for a symmetric matrix
Q ∈ Fn×n
, b ∈ Fnd , and c ∈ Fd .
d
For odd prime d ≥ 3, we also use Gross’s discrete phase space (F2d )n [4]: letting X|x⟩ = |x+1⟩, Z|x⟩ =
−1
ω x |x⟩, A0 |x⟩ = | − x⟩, and Dq,p = ω 2 qp X q Z p on Cd (where 2−1 ∈ Fd is the multiplicative inverse of
N
2, so 2−1 = 2 for d = 3), the phase-point operators Au = ni=1 (Dqi ,pi A0 Dq†i ,pi ) for u = (u1 , . . . , un ) ∈
(F2d )n , ui = (qi , pi ), form a Hermitian orthogonal basis with Tr(Au Av ) = dn δu,v . The discrete Wigner
2


function Wρ (u) := d−n Tr(Au ρ) satisfies Parseval’s identity Tr(ρσ) = dn

u∈(F2d )n Wρ (u)Wσ (u), and
P
M(ρ)
the exponential Mana (Wigner sum-negativity) is 2
:= u∈(F2 )n |Wρ (u)| [10]. Crucially, by
d
Hudson’s theorem for odd-prime qudits [4], a pure state |ϕ⟩ ∈ (Cd )⊗n belongs to STABn,d if and
only if W|ϕ⟩⟨ϕ| (u) = d−n 1u∈M for an n-dimensional affine Lagrangian (maximal isotropic) subspace
P
M = v + L ⊆ (F2d )n with respect to the standard symplectic form [u, u′ ] = ni=1 (qi p′i − pi qi′ ) ∈ Fd .

1.2

P

Overview of Results

Table 1 summarizes the five main theorems proved in Sections 2–6.
Table 1: Summary of exact stabilizer fidelity Fstab , exact stabilizer extent ξ, multiplicativity status,
and proof mechanism across the five main theorems.
Result / Family

Exact Fstab

Thm. 2.1 Weight-1
|ψa ⟩ (d = 2)

maxk (

Pk+1

Thm. 2.1 Weight-1
|ψa ⟩ (d = 3)

maxk (

Pk+1

Thm. 2.1 Weight-1
|ψa ⟩ (d ≥ 5)

a21

Thm. 3.1
(all d, r, nℓ )

Nr
ℓ=1

|ψa(ℓ) ⟩

Qr
ℓ=1

j=1

j=1

Exact ξ

Key Mechanism

aj )2 /2k

3-phase diagram;
ξ(|Wn,2 ⟩) = 4n
(n ≥ 3)
9

Greedy 3-matching + dual
cone

aj )2 /3k

2-phase diagram;
ξ(|Wn,3 ⟩) = 3n
(n ≥ 2)
4

Clifford PQ line + greedy
2-matching

S 2 ; ξ(|Wn,d ⟩) = n (n ≥ 1)

Classical dual witness wj = 1

Qr

Rank–Nullity affine-fiber
induction

Fstab (|ψa(ℓ) ⟩)

ξ(|ψa(ℓ) ⟩) (all-r mult.)

ℓ=1

−1
ξ(|D62 ⟩) = 12
> 32
= Fstab
5
15

Graph dimaff + even6 quad.
parity

3−⌊n/2⌋ 2−(n mod 2)

3⌊n/2⌋ 2n mod 2 (non-mult.
n ≥ 2)

5-case Wigner fiber + Fn
3
Poisson

Thm. 6.1 Norrell
|N⟩⊗n (d = 3, all n)

(2/3)n

(3/2)n (all-n mult.; < 53 Mana)

X 2 Z 2 F3 |N⟩ = |N3 ⟩ + RREF
pivot

Thm. 6.1 Balanced
2-level (d ≥ 5, all n)

2−n

2n (all-n mult. collapse)

RREF
√ pivot bound
(2/ d)k ≤ 1

Thm. 4.1 Dicke |Dn2 ⟩
(d = 2, n ≥ 6)

225
16n(n−1)

Thm. 5.1 Strange
|S3 ⟩⊗n (d = 3, all n)

2

(K6 max)

Multi-Phase Weight-1 Stabilizer Extent and Fidelity Diagrams
(n)

Let S1

:= {e1 , . . . , en } ⊂ Fnd denote the Hamming-weight-1 standard basis vectors, and let
|ψa ⟩ :=

n
X

aj |ej ⟩ ∈ (Cd )⊗n ,

a1 ≥ a2 ≥ · · · ≥ an ≥ 0,

∥a∥2 = 1,

S :=

n
X

aj .

j=1

j=1

The symmetric n-qudit W -state corresponds to aj = n−1/2 : |Wn,d ⟩ := n−1/2

Pn

j=1 |ej ⟩.

(n)

Lemma 2.1 (Affine-subspace intersection bound on S1 ). For every prime d ≥ 2, every n ≥ 1,
and every k-dimensional affine subspace A = v + V ⊆ Fnd (0 ≤ k ≤ n),
(n)

|A ∩ S1 | ≤ k + 1.
Moreover, for every subset I ⊆ {1, . . . , n} of cardinality m = |I| ≥ 1, there exists an (m − 1)(n)
dimensional affine subspace AI ⊆ Fnd with AI ∩ S1 = {ei : i ∈ I}.
(n)

Proof. If A ∩ S1 contains m ≥ 1 distinct unit vectors ej0 , ej1 , . . . , ejm−1 , then the m − 1 differences
P
n
ejt − ej0 (1 ≤ t ≤ m − 1) lie in V . If m−1
t=1 ct (ejt − ej0 ) = 0 in Fd , reading coordinate jt immediately
yields ct = 0 in Fd for every t = 1, . . . , m − 1. Hence these m − 1 differences are linearly independent
over Fd , so m − 1 ≤ dimFd (V ) = k. Conversely, for any nonempty I = {j0 , . . . , jm−1 }, the affine
span AI := ej0 + spanFd {ejt − ej0 : 1 ≤ t ≤ m − 1} has dimension m − 1 and every x ∈ AI is
(n)

supported inside I, so AI ∩ S1

= {ei : i ∈ I}.
3


Lemma 2.2 (Constructive greedy r-uniform hypergraph matching). Let r ∈ {2, 3} and let
P
a = (a1 , . . . , an ) ∈ Rn≥0 satisfy max1≤j≤n aj ≤ 1r nj=1 aj . Then a admits an exact nonnegative
decomposition
n
X
X
1X
a=
λT 1T ,
λT ≥ 0,
λT =
aj ,
r j=1
[n]
T
T ∈( r )
with at most n + r − 1 nonzero terms λT > 0.
Proof. We proceed by induction on the lexicographic pair (s(a), r − t(a)) ∈ Z2≥0 , where s(a) :=
|{j : aj > 0}| is the support size and t(a) := |{j : aj = 1r S(a)}| is the number of tight coordinates
P
(S(a) := j aj ). If S(a) = 0, the empty sum suffices. If S(a) > 0, sort coordinates so a1 ≥ a2 ≥ · · · ≥
P
an ≥ 0. Since a1 ≤ S(a)/r, we must have ar > 0 (otherwise S(a) = r−1
j=1 aj ≤ (r − 1)a1 , forcing
a1 ≥ S(a)/(r − 1) > S(a)/r). Moreover, setting ar+1 := 0 when n = r, we have ar+1 < S(a)/r
P
strictly (otherwise r+1
j=1 aj ≥ (r + 1)S(a)/r > S(a)), and all tight coordinates lie in {1, . . . , r}.
Define


S(a)
ε := min ar ,
− ar+1 > 0,
a′ := a − ε1{1,...,r} .
r
Then a′ ∈ Rn≥0 and S(a′ ) = S(a) − rε. For every j ∈ {1, . . . , r}, a′j = aj − ε ≤ S(a)/r − ε = S(a′ )/r,
with equality preserved for every previously tight coordinate. For every j ≥ r + 1, a′j = aj ≤ ar+1 ≤
S(a)/r − ε = S(a′ )/r. Hence a′ preserves the invariant maxj a′j ≤ S(a′ )/r, and neither s increases
nor t decreases. If ε = ar , then a′r = 0, so s(a′ ) ≤ s(a) − 1; otherwise ε = S(a)/r − ar+1 < ar ,
so a′r+1 = S(a′ )/r becomes newly tight and t(a′ ) ≥ t(a) + 1. Since s(a) ≤ n and t(a) ≤ r (when
t(a) = r, all mass lies on {1, . . . , r} and one step terminates at 0), the process terminates in at most
n + r − 1 steps.
Theorem 2.1 (Complete All-n, All-Prime-d Multi-Phase Weight-1 Extent and Fidelity Diagram).
P
Let d ≥ 2 be prime, n ≥ 1, and |ψa ⟩ = nj=1 aj |ej ⟩ with a1 ≥ · · · ≥ an ≥ 0, ∥a∥2 = 1, and
Pn
S = j=1 aj .
(a) Exact Stabilizer Fidelity: For every prime d ≥ 2 and every n ≥ 1,
Pk+1

Fstab (|ψa ⟩) =

max

0≤k≤n−1

j=1 aj
dk

2

.

(4)

9
4
In particular, Fstab (|Wn,2 ⟩) = 4n
(n ≥ 3), Fstab (|Wn,3 ⟩) = 3n
(n ≥ 2), and Fstab (|Wn,d ⟩) = n1
for all primes d ≥ 5 and all n ≥ 1.

(b) Exact Stabilizer Extent Phase Diagram:
• For d = 2 (three exact phases):

q

ξ(|ψa ⟩) =

2


S,


3




√
√
(3 2 − 4) a + (2 − 2) S,

1





√
√

(2 − 2) a + ( 2 − 1) S,
1

• For d = 3 (two exact phases):
√
3


q

S,
2
ξ(|ψa ⟩) =

√
√

(2 − 3) a + ( 3 − 1) S,
1

4

1
a1 ≤ S (Phase I: Triple),
3
1
1
S ≤ a1 ≤ S (Phase II: Pair–Triple),
3
2
1
a1 ≥ S (Phase III: Singleton–Pair).
2
(5)

1
a1 ≤ S
2
1
a1 ≥ S
2

(Phase I: Pair),
(Phase II: Singleton–Pair).

(6)


• For every prime d ≥ 5 (single classical phase):
ξ(|ψa ⟩) = S 2 .
Proof. Part (a). Let |ϕ⟩ = d−k/2
and a1 ≥ · · · ≥ an ≥ 0 implies

(7)

(n)
x∈A ϕ(x)|x⟩ ∈ STABn,d . By Lemma 2.1, m := |A ∩ S1 | ≤ k + 1,

P

min(k+1,n)

|⟨ϕ|ψa ⟩| ≤ d−k/2

X

aj ≤ d−k/2

X
j=1

(n)
ej ∈A∩S1

aj ≤

max d−r/2

0≤r≤n−1

r+1
X

aj ,

j=1

since k ≥ n only increases the denominator dk/2 without increasing the numerator. Equality is atP
tained for every r ∈ {0, . . . , n−1} by the uniform-phase stabilizer state |ϕr ⟩ = d−r/2 x∈A{1,...,r+1} |x⟩
from Lemma 2.1. For |Wn,d ⟩, maximizing (k + 1)2 /dk over 0 ≤ k ≤ n − 1 gives k = 2 (9/4) for
d = 2, n ≥ 3, k = 1 (4/3) for d = 3, n ≥ 2, and k = 0 (1) for prime d ≥ 5 (since (k + 1)2 ≤ dk for all
d ≥ 5 and k ≥ 0, formally verified in Lean 4).
P
Part (b): Dual Lower Bounds. For any weight-1 vector |ω⟩ = nj=1 wj |ej ⟩ with w1 ≥ · · · ≥ wn ≥
0, Lemma 2.1 implies that |ω⟩ is dual-feasible (|⟨ω|ϕ⟩| ≤ 1 for all |ϕ⟩ ∈ STABn,d ) whenever
m
X

for all 1 ≤ m ≤ n.

wj ≤ d(m−1)/2

(8)

j=1

We verify (8) for the explicit dual witnesses in every phase:
(m−1)/2 , i.e., 4m2 ≤ 9 · 2m−1 ,
• d = 2, Phase I: Set wj = 23 for all j. Then (8) reads 2m
3 ≤ 2
which holds for m ∈ {1, 2, 3, 4} (4 ≤ 9, 16 ≤ 18, 36 = 36, 64 ≤ 72) and for all m ≥ 5 by
induction since (m + 1)2 ≤ 2m2 . Thus ⟨ω|ψa ⟩ = 32 S.
√
√
• d = 2, Phase
√ II: Set w1 = 2 2 − 2 and wj = 2 − 2 for j ≥ 2. Then w1 > w2 > 0,√w1 < 1,
w1 + w2 = 2, w1 + 2w√
each increment
2 = 2, and for m ≥ 3√
√ of the LHS is w2 = 2 − 2 while
(m−1)/2
the RHS increases√by ( 2 − 1)2
√ ≥ 2 2 − 2 > 2 − 2. Hence (8) holds for all m ≥ 1,
giving ⟨ω|ψa ⟩ = (3 2 − 4)a1 + (2 − 2)S.
√
√
• d = 2, Phase III: Set w1 = 1 and
w
=
2
−
1
for
j
≥
2.
Then
w
=
1,
w
+
w
=
2,
j
1
1
2
√
√
and √
for m ≥ 2√ each increment 2 − 1 is bounded by ( 2 − 1)2(m−1)/2 , giving ⟨ω|ψa ⟩ =
(2 − 2)a1 + ( 2 − 1)S.
√

• d = 3, Phase I: Set wj = 23 for all j. Then (8) reads 3m2 ≤ 4 · 3m−1 , tight at m = 2
(12 = 12)√and true for all m ≥ 1 by induction since (m + 1)2 ≤ 3m2 for m ≥ 2, giving
⟨ω|ψa ⟩ = 23 S.
√
√
• d = 3, Phase II: Set
3 − 1 for j ≥ 2. Then w1 =√1, w1 + w
√ w1 = 1 and
√ wj =(m−1)/2
√2 = 3, and
for m ≥ 2 the step 3 − 1 ≤ ( 3 − 1)3
, giving ⟨ω|ψa ⟩ = (2 − 3)a1 + ( 3 − 1)S.
• Prime d ≥ 5: Set wj = 1 for all j. Then (8) reads m2 ≤ dm−1 , which holds for m = 1, 2
(4 < 5 ≤ d) and all m ≥ 3 by induction since (m + 1)2 ≤ 5m2 ≤ dm2 , giving ⟨ω|ψa ⟩ = S.
Part (b): Matching Primal Upper Bounds. We exhibit explicit stabilizer decompositions whose
ℓ1 -norms match every dual lower bound identically.
• Building blocks
for d = 2: Every singleton |ei ⟩ is a unit√stabilizer (cost 1). Every pair
√
|ei ⟩ + |ej ⟩ = 2|Ψ+
2). Every triple T = {i, j, k} ∈
ij ⟩ uses one unit Bell-type stabilizer (cost
[n]
3 satisfies

|ei ⟩ + |ej ⟩ + |ek ⟩ = |oddT , +⟩ + |oddT , −⟩,

where |oddT , +⟩ = 12 (|ei ⟩ + |ej ⟩ + |ek ⟩ + |ei + ej + ek ⟩) ∈ STABn,2 (supported on the 2dimensional odd-parity affine subspace on T ) and |oddT , −⟩ = −iSi Sj Sk |oddT , +⟩ = 21 (|ei ⟩ +
|ej ⟩ + |ek ⟩ − |ei + ej + ek ⟩) ∈ STABn,2 (total cost 2 per triple).
5


1. In Phase I (a1 ≤ S/3), Lemma 2.2 (r = 3) writes a = T λT 1T with T λT = S/3,
P
yielding a decomposition into at most 2n + 4 unit stabilizers of ℓ1 -norm 2 T λT = 23 S.
P

P

2. In Phase II (S/3 ≤ a1 ≤ S/2), define t := 3a1 − S ≥ 0 and b1 := S − 2a1 ≥ 0. Observe
P
that nj=2 aj = S − a1 ≥ 3a1 − S = t (since a1 ≤ S/2), and setting J := {j ≥ 2 : aj > b1 },
P
we have j∈J (aj − b1 ) ≤ t (trivial if |J| = 0; equals a2 − b1 ≤ a1 − b1 = t if |J| = 1; and
P
if |J| ≥ 2, j∈J aj − |J|b1 ≤ (S − a1 ) − 2(S − 2a1 ) = 3a1 − S = t). Therefore there exist
P
P
cj ∈ [max(0, aj − b1 ), aj ] for j = 2, . . . , n with nj=2 cj = t. Peeling off nj=2 cj (|e1 ⟩ + |ej ⟩)
√
(cost 2t) leaves a nonnegative vector b = (b1 , a2 − c2 , . . . , an − cn ) satisfying maxj bj =
b1 = 13 S(b), where S(b) = S − 2t = 3b1 . Applying Lemma 2.2 (r = 3) to b adds cost
√
√
√
2
2(3a1 − S) + 2(S − 2a1 ) = (3 2 − 4)a1 + (2 − 2)S.
3 S(b) = 2b1 , for total ℓ1 -norm
3. In Phase III (a1 ≥ S/2), write |ψa ⟩ = (2a1 − S)|e1 ⟩ + nj=2 aj (|e1 ⟩ + |ej ⟩), whose ℓ1 -norm
√
√
√
is (2a1 − S) + 2(S − a1 ) = (2 − 2)a1 + ( 2 − 1)S.
P

• Building blocks for d = 3: On any pair {i, j}, the 1-dimensional affine line Aij = {ei , ej , 2ei +
2ej } ⊂ Fn3 carries the quadratic Clifford phase Qij (x) := x2i + x2j − 1 (mod 3), which evaluates
to 0 on ei and ej and to 1 on 2ei + 2ej (since 22 + 22 − 1 = 7 ≡ 1 (mod 3)). Defining the
P
three unit stabilizer states |ϕij,m ⟩ := 3−1/2 x∈Aij ω mQij (x) |x⟩ ∈ STABn,3 (m = 0, 1, 2), the
root-of-unity sum 1 + ω + ω 2 = 0 cancels |2ei + 2ej ⟩ identically:
√
|ϕij,0 ⟩ + |ϕij,1 ⟩ + |ϕij,2 ⟩ = 3 (|ei ⟩ + |ej ⟩).
√
Thus every pair |ei ⟩ + |ej ⟩ has stabilizer cost
3. In Phase I (a1 ≤ S/2), Lemma 2.2
√
√
3
(r = 2) yields total ℓ1 -norm 3 · (S/2) = 2 S. In Phase II (a1 ≥ S/2), writing |ψa ⟩ =
√
√
√
P
(2a1 − S)|e1 ⟩ + nj=2 aj (|e1 ⟩ + |ej ⟩) yields (2a1 − S) + 3(S − a1 ) = (2 − 3)a1 + ( 3 − 1)S.
• Prime d ≥ 5: The computational-basis decomposition |ψa ⟩ =

j=1 aj |ej ⟩ has ℓ1 -norm S.

Pn

In all cases primal and dual values coincide, proving (5)–(7).
Corollary 2.1 (All-n W -states and Bravyi–Gosset T -state recovery). For every n ≥ 3, ξ(|Wn,2 ⟩) =
4n
3n
9 (with no 3 | n divisibility assumption); for every n ≥ 2, ξ(|Wn,3 ⟩) = 4 ; and for every prime d ≥ 5
and n ≥ 1, ξ(|Wn,d ⟩) = n. Moreover, for d = 2, n = 2, and a1 = cos(π/8), a2 = sin(π/8), the state
√
|ψa ⟩ = cos(π/8)|10⟩+sin(π/8)|01⟩ is Clifford equivalent to |T ⟩⊗|0⟩ (where |T ⟩ = (|0⟩+eiπ/4 |1⟩)/ 2)
via the exact two-qubit Clifford unitary (X ⊗I)CNOT(SH ⊗I)(|T ⟩⊗|0⟩) = eiπ/8 |ψa ⟩ (and equivalently
(X ⊗ I)CNOT(|H⟩ ⊗ |0⟩) = |ψa ⟩ for |H⟩ = cos(π/8)|0⟩ + sin(π/8)|1⟩); hence Phase III of (5) yields
√
√
2
ξ(|T ⟩) = cos(π/8) + ( 2 − 1) sin(π/8) = sec2 (π/8) = 4 − 2 2,
recovering the exact Bravyi–Gosset single-qubit magic-state extent [1, 2].

3

Unbounded-Block All-r Multiplicativity via Affine-Fiber Rank–
Nullity

Bravyi et al. [2] established that ξ is multiplicative on arbitrary tensor products of states supported
on at most 3 qubits each. We now prove that for nonnegative weight-1 states across every prime
d ≥ 2, every phase of Theorem 2.1, and arbitrary unbounded block sizes n1 , . . . , nr ≥ 1, both ξ and
Fstab are exactly multiplicative.
Theorem 3.1 (All-r Unbounded-Block Weight-1 Multiplicativity). Let d ≥ 2 be prime, r ≥ 1, and
P ℓ (ℓ)
n1 , . . . , nr ≥ 1 be arbitrary integers. For any r nonnegative weight-1 states |ψa(ℓ) ⟩ = nj=1
aj |ej ⟩ ∈
(Cd )⊗nℓ (1 ≤ ℓ ≤ r),
ξ

r
O
ℓ=1

!

|ψa(ℓ) ⟩

=

r
Y

ξ(|ψa(ℓ) ⟩),

Fstab

ℓ=1

r
O
ℓ=1

6

!

|ψa(ℓ) ⟩

=

r
Y
ℓ=1

Fstab (|ψa(ℓ) ⟩).

(9)


Proof. Since blockwise qudit permutations are SWAP-generated Clifford unitaries leaving both ξ
(ℓ)
(ℓ)
and Fstab invariant, we may assume without loss of generality that a1 ≥ · · · ≥ anℓ ≥ 0 in every
P ℓ
(ℓ)
block ℓ ∈ {1, . . . , r}. Let N := n1 + · · · + nr , and for each ℓ ∈ {1, . . . , r} let |ω (ℓ) ⟩ = nj=1
wj |ej ⟩
be any nonnegative weight-1 vector satisfying the subset prefix condition
X (ℓ)

wj ≤ d(|I|−1)/2

for every nonempty I ⊆ {1, . . . , nℓ }.

(10)

j∈I

We claim that the tensor-product vector |ω⟩ := rℓ=1 |ω (ℓ) ⟩ is dual-feasible on (Cd )⊗N , i.e., for every
k-dimensional affine subspace A = v + V ⊆ Fnd 1 × · · · × Fnd r ,
N

r
Y

X

(n )

(n )

Sr := S1 1 × · · · × S1 r ,

≤ dk/2 ,
wx(ℓ)
ℓ

(11)

(x1 ,...,xr )∈A∩Sr ℓ=1
(n )

where we identify xℓ = ej ∈ S1 ℓ with index j. We prove (11) by induction on r ≥ 1. For r = 1,
P
(n )
(1)
Lemma 2.1 gives m := |A ∩ S1 1 | ≤ k + 1, so (10) yields j∈I wj ≤ d(m−1)/2 ≤ dk/2 .
For the inductive step (r ≥ 2), set E := A ∩ Sr . If E = ∅, (11) holds trivially. Otherwise, let
(n )
−n1
π1 : Fnd 1 × FN
→ Fnd 1 be the projection onto the first block, and let I := π1 (E) ⊆ S1 1 with
d
m := |I| ≥ 1. Since π1 (A) = π1 (v) + π1 (V ) contains the m distinct unit vectors in I, Lemma 2.1
−n1
implies dimFd (π1 (V )) ≥ m − 1. Setting V0 := ker(π1 |V ) ⊆ {0} × FN
and k0 := dimFd (V0 ), the
d
Rank–Nullity Theorem gives
k = dimFd (V ) = dimFd (π1 (V )) + k0 ≥ (m − 1) + k0 .

(12)

For each ei ∈ I, the fiber Ei := {y ∈ Sr−1 : (ei , y) ∈ E} lies in a single affine translate of V0 inside
−n1
FN
of dimension k0 . By the induction hypothesis on r − 1 blocks,
d
r
X Y

for every ei ∈ I.

wy(ℓ)
≤ dk0 /2
ℓ

y∈Ei ℓ=2

Summing over ei ∈ I and applying (10) together with (12) yields
X

r
(1) Y

wi

wy(ℓ)
=
ℓ

ei ∈I

ℓ=2

(ei ,y)∈E

X

r
(1) X Y

wi



wy(ℓ)
≤
ℓ


X

(1)
wi  dk0 /2 ≤ d(m−1)/2 dk0 /2 ≤ dk/2 ,

ei ∈I

y∈Ei ℓ=2

completing the induction.
Now apply (11) twice:
1. Taking |ω (ℓ) ⟩ to be the optimal dual witness of Theorem 2.1(b) for |ψa(ℓ) ⟩ (which satisfies (10)
N
(ℓ)
(ℓ)
because w1 ≥ · · · ≥ wnℓ ≥ 0 and (8) holds), |ω⟩ is dual-feasible for ℓ |ψa(ℓ) ⟩, yielding
N
N
Q
ξ( ℓ |ψa(ℓ) ⟩) ≥ |⟨ω| ℓ ψa(ℓ) ⟩|2 = ℓ ξ(|ψa(ℓ) ⟩). Combined with submultiplicativity of ξ,
equality holds.
(ℓ)

(ℓ)

q

2. Setting wj := aj / Fstab (|ψa(ℓ) ⟩), Theorem 2.1(a) guarantees (10). Hence (11) yields
N
Q
|⟨ϕ| ℓ ψa(ℓ) ⟩|2 ≤ ℓ Fstab (|ψa(ℓ) ⟩) for every |ϕ⟩ ∈ STABN,d , which combines with supermultiplicativity of Fstab to give equality.
Remark 3.1. Theorem 3.1 operates simultaneously across all phases and arbitrary unbounded
block sizes: for example, ξ(|Wn1 ,2 ⟩ ⊗ |Wn2 ,2 ⟩) = 16n811 n2 for all n1 , n2 ≥ 3. Whenever at least one
factor has nℓ ≥ 4 or d ≥ 3, this lies strictly outside the ≤ 3-qubit-per-factor multiplicativity theorem
6
of [2]. In particular, our zero-float suite exhaustively verifies (11) over every affine
√ subspace of F2
for the 6-qubit product |W4,2 ⟩ ⊗ |ψ(3,1) ⟩ (n1 = 4 > 3, |ψ(3,1) ⟩ = (3|10⟩ + |01⟩)/ 10 in Phase III,
√

2

(2+ 2)
ξ = 16
), over F52 for |W3,2 ⟩⊗|ψ(3,1) ⟩, and over F43 for the 4-qutrit product |W2,3 ⟩⊗2 (ξ = 9/4).
9 ·
10

7


4

Graph-Theoretic Affine-Dimension Dictionary and Dicke-State
Quadratic-Phase Separation

We now move from weight-1 states to qubit weight-2 Dicke states
|Dn2 ⟩ :=

n
2

!−1/2
X

(n)

|x⟩ ∈ (C2 )⊗n ,

S2

:= {x ∈ Fn2 : |x| = 2},

(n)

x∈S2

(n)

where |x| denotes the Hamming weight of x ∈ Fn2 . Every subset E ⊆ S2 is naturally the edge
set of a simple graph G = (V (G), E) whose vertex set V (G) ⊆ {1, . . . , n} consists of the vertices
incident to at least one edge in E (no isolated vertices).
Theorem 4.1 (Graph-Affine Dictionary, Exact All-n Fstab (|Dn2 ⟩), and Exact |D62 ⟩ Fidelity Gap).
(a) Graph-Theoretic Affine-Dimension Dictionary: For every nonempty simple graph
(n)
G = (V (G), E) with c(G) connected components and edge-indicator set E ⊆ S2 ⊂ Fn2 ,
dimaff,F2 (E) = |V (G)| − c(G) − 1G bipartite .

(13)

(b) Exact All-n Stabilizer Fidelity of |Dn2 ⟩:


1,




3


,


4

n = 2,

,


8




225




n = 5,

n ∈ {3, 4},

Fstab (|Dn2 ⟩) = 5


16 n(n − 1)

,

(14)

for every n ≥ 6.

For n ≥ 6, the unique optimal stabilizer fidelity is achieved on the 5-dimensional even-weight
subspace supported on 6 qubits (corresponding to K6 , with |E(K6 )|2 /25 = 225/32).
(c) Exact Stabilizer Extent for n ≤ 6, Strict Fidelity Separation at n = 6, and All-n
Bounds: For n ∈ {3, 4, 5}, the fidelity lower bound is tight:
4
ξ(|D32 ⟩) = ,
3

4
ξ(|D42 ⟩) = ,
3

8
ξ(|D52 ⟩) = .
5

At n = 6, a strict separation opens between stabilizer extent and inverse stabilizer fidelity:
12
32
>
= Fstab (|D62 ⟩)−1 .
5
15

(15)

16 n(n − 1)
2 n(n − 1)
≤ ξ(|Dn2 ⟩) ≤
.
225
25

(16)

ξ(|D62 ⟩) =
More generally, for every n ≥ 6,

V (G)

Proof. Part (a). Let W := spanF2 (E) ⊆ F2

be the linear span of the edge vectors eu + ev
V (G)
⊥
({u, v} ∈ E). A vector w ∈ F2
lies in W if and only if wu + wv = 0 in F2 for every edge
{u, v} ∈ E, i.e., w is constant on each connected component of G. Hence dimF2 (W ⊥ ) = c(G) and

dimF2 (W ) = |V (G)| − c(G). Now E is contained in an affine hyperplane {x : u · x = 1} (equivalently,
V (G)
dimaff (E) = dimF2 (W ) − 1) if and only if there exists u ∈ F2
with ua + ub = 1 in F2 for every
edge {a, b} ∈ E—precisely the condition that u is a proper 2-coloring of G, i.e., G is bipartite.
Otherwise 0 ∈ aff(E), so dimaff (E) = dimF2 (W ) = |V (G)| − c(G). This proves (13).
8


(n)

Part (b). For any stabilizer state |ϕ⟩ = 2−k/2 x∈A ϕ(x)|x⟩, let E := A ∩ S2 and let G =
(V (G), E) be the induced graph. By Part (a), k ≥ dimaff (E) = |V (G)| − c(G) − 1G bipartite , so
P

!

n
|E|2
|⟨ϕ|Dn2 ⟩|2 ≤ dim (E) .
2
2 aff
We maximize Φ(G) := |E|2 /2dimaff (E) over all nonempty simple graphs G on at most n vertices:
• Reduction to connected graphs: Suppose G has c ≥ 2 connected components G1 , . . . , Gc
(|V (Gi )| ≥ 2). If G is non-bipartite, identify one vertex of G1 with one vertex of G2 to obtain
a graph G′ : then G′ remains non-bipartite (preserving every odd cycle), has |E(G′ )| = |E(G)|,
|V (G′ )| = |V (G)| − 1 < n, c(G′ ) = c(G) − 1, and therefore the exact same affine dimension
dimaff (G′ ) = |V (G)| − c(G) = dimaff (G). If G is bipartite, fix a proper 2-coloring of G
and identify a color-0 vertex of G1 with a color-0 vertex of G2 : the resulting graph G′
remains bipartite with |E(G′ )| = |E(G)|, |V (G′ )| = |V (G)| − 1 < n, c(G′ ) = c(G) − 1, and
dimaff (G′ ) = |V (G)| − c(G) − 1 = dimaff (G). Repeating c − 1 times yields a connected graph
on at most n vertices with identical Φ(G), so it suffices to maximize Φ(G) over connected
graphs (c = 1).
• Connected bipartite graphs (v = a + b ≤ n, a, b ≥ 1): Here |E| ≤ ab and dimaff = a + b − 2,
so Φ(G) ≤ (ab)2 /2a+b−2 . For a + b ≤ 7, direct evaluation gives maxima 1 (v = 2), 2
(v = 3), 4 (v = 4: K2,2 ), 9/2 (v = 5: K2,3 ), 81/16 (v = 6: K3,3 ), 9/2 (v = 7: K3,4 ).
For a + b ≥ 8, the larger part (say b ≥ 4) satisfies b2 ≤ 2(b − 1)2 , so (ab)2 /2a+b−2 ≤
(a(b − 1))2 /2a+b−3 ; by induction, Φ(G) ≤ 81/16 for all bipartite graphs (formally verified in
Lean 4, dicke_bipartite_k33_max).
• Connected non-bipartite graphs (3 ≤ v ≤ n): Here |E| ≤ v2 = v(v − 1)/2 and dimaff = v − 1,


2

2

(v−1)
so Φ(G) ≤ v 4·2
v−1 . Evaluating for v = 3, 4, 5, 6, 7 gives 9/4, 9/2, 25/4, 225/32, 441/64.
For v ≥ 8, (v/(v − 2))2 ≤ (8/6)2 = 16/9 < 2, so Φ(Kv ) < Φ(Kv−1 ) strictly; by induction, Φ(Kv ) ≤ 225/32 for all v ≥ 3 with unique global maximum at K6 (Lean 4,
dicke_nonbipartite_k6_max).

Comparing the bipartite and non-bipartite maxima for each n gives max Φ = 1 (n = 2), 9/4 (n = 3),
9/2 (n = 4), 25/4
(n = 5), and 225/32 (n ≥ 6, since 225/32 > 81/16 and 225/32 > 441/64).

Dividing by n2 = n(n − 1)/2 yields (14), with attainability by uniform-phase stabilizers on the
affine span of Kn (for n ≤ 6) or K6 embedded in {1, . . . , n} (for n ≥ 6).
Part (c). For n = 3, |D32 ⟩ = X ⊗3 |W3,2 ⟩, so ξ(|D32 ⟩) = ξ(|W3,2 ⟩) = 43 . For n = 4, |even4 , ±⟩ :=
P
|x|/2 |x⟩ are unit stabilizers (since (−1)|x|/2 = i|x| = S ⊗4 on even ) satisfying
√1
4
|x| even (±1)
8
√
√ 2
4
2
2
2
−1
|even4 , +⟩ − |even4 , −⟩ = 3|D4 ⟩, giving ξ(|D4 ⟩) ≤ (2/ 3) = 3 = Fstab (|D4 ⟩) . For n = 5,
P
P
|even5 , +⟩ := 14 |x| even |x⟩ and |even5 , −⟩ := S ⊗5 |even5 , +⟩ = 14 |x| even i|x| |x⟩ (which carries phase
+1 on weights 0,√4 and −1 on weight 2, with no weight-6 strings in F52 ) satisfy |even5 , +⟩−|even5 , −⟩ =
√ 2 8
10
1P
2
2
2 −1
|x|=2 |x⟩ = 2 |D5 ⟩, giving ξ(|D5 ⟩) ≤ (4/ 10) = 5 = Fstab (|D5 ⟩) . 
2
For every n ≥ 5, averaging this 5-qubit decomposition over all n5 five-qubit subsets U ⊂

{1, . . . , n} (each weight-2 string lies in n−2
subsets U , and each subset uses two unit stabilizers
3
√
2
with total ℓ1 -norm 4/ 10 per |D5 ⟩):
|Dn2 ⟩ =

2

X

q 
n−2
n
3

2

|evenU , +⟩ − |evenU , −⟩ ,


|U |=5

whose ℓ1 -norm squared is



2

4 n5


q  =
n−2
n
3

2

4 · n(n − 1)/20
p
n(n − 1)/2
9

!2

=

2 n(n − 1)
,
25


proving the upper bound in (16) and giving ξ(|D62 ⟩) ≤ 12
5 at n = 6. The lower bound in (16) is
2
−1
Fstab (|Dn ⟩) from (14).
It remains to prove the matching dual lower bound ξ(|D62 ⟩) ≥ 12
5 . Consider the dual vector



X
2

|ω6 ⟩ := 
|x⟩ − |16 ⟩ ,

5

(17)

(6)
x∈S2

2

12
which achieves |⟨ω6 |D62 ⟩|2 = 25 · √1515 = 36
15 = 5 . We prove that |⟨ω6 |ϕ⟩| ≤ 1 for every |ϕ⟩ ∈ STAB6,2
supported on a k-dimensional affine subspace A ⊆ F62 . First, since |ω6 ⟩ is supported purely on
even-weight strings, let Aeven := A ∩ even6 . If Aeven = ∅, then ⟨ω6 |ϕ⟩ = 0. If Aeven is nonempty
and A ̸⊆ even6 , then Aeven is a (k − 1)-dimensional affine subspace of even6 , and restricting
ϕ to Aeven (equivalently post-selecting the Pauli stabilizer Z ⊗6 = +1) defines a valid stabilizer
state |ϕeven ⟩ ∈ STAB6,2 satisfying |⟨ω6 |ϕ⟩| = 2−1/2 |⟨ω6 |ϕeven ⟩| < |⟨ω6 |ϕeven ⟩|. Hence it suffices to
(6)
verify |⟨ω6 |ϕ⟩| ≤ 1 for all affine subspaces A ⊆ even6 (0 ≤ k ≤ 5). Let m := |A ∩ S2 | and
2
−k/2
ε := 116 ∈A ∈ {0, 1}. By the triangle inequality, |⟨ω6 |ϕ⟩| ≤ 5 (m + ε)2
, which is ≤ 1 whenever
2
k
4(m + ε) ≤ 25 · 2 :

• k ∈ {0, 1, 2}: m + ε ≤ |A| = 2k , and 4(2k )2 ≤ 25 · 2k holds for k ≤ 2 (4 ≤ 25, 16 ≤ 50, 64 ≤ 100).
• k = 3: We need m + ε ≤ 7 (4 · 49 = 196 ≤ 200). If ε = 0, Part (a) gives dimaff (E) ≤ 3 on ≤ 6
vertices, whose maximum edge count is 6 (K4 or K2,3 ), so m + ε ≤ 6 < 7. If ε = 1 (16 ∈ A),
(6)
(6)
suppose m ≥ 7; then m + ε = 8 forces A ⊆ S2 ∪ {16 }. Yet for any two edges x, y ∈ A ∩ S2
(6)
(6)
sharing a vertex, x ⊕ y ⊕ 16 ∈ A has Hamming weight 4 ∈
/ S2 ∪ {16 }, so A ∩ S2 would be a
matching of size ≤ 3, contradiction. Thus m ≤ 6, so m + ε ≤ 7.
• k = 4: We need m + ε ≤ 10 (4 · 100 = 400 = 25 · 16). Every 4-dimensional affine subspace of
even6 is cut out by a single linear equation u · x = b (u ∈ F62 \ {0, 16 }, b ∈ F2 ). Replacing u by
u ⊕ 16 preserves the equation on even6 , so WLOG |u| = t ∈ {1, 2, 3}:
– t = 1 (x1 = b): b = 0 =⇒ m = 52 = 10, ε = 0; b = 1 =⇒ m = 5, ε = 1.


– t = 2 (x1 + x2 = b): b = 0 =⇒ m = 1 + 42 = 7, ε = 1; b = 1 =⇒ m = 2 · 4 = 8, ε = 0.


– t = 3 (x1 + x2 + x3 = b): b = 0 =⇒ m = 3 + 3 = 6, ε = 0; b = 1 =⇒ m = 3 · 3 = 9, ε = 1.
In all six cases, m + ε ≤ 10, proving dual feasibility for all k = 4.
• k = 5 (A = even6 ): Here |⟨ω6 |ϕ⟩| ≤ 1 is equivalent to
|Z(ϕ)|2 ≤ 200,

Z(ϕ) :=

X

ϕ(x) − ϕ(16 ).

(6)

x∈S2
T

Write ϕ(x) = iℓ·x (−1)x Qx with ℓ ∈ (Z/4Z)6 and strictly upper-triangular Q ∈ F6×6
2 . Let
rj := ℓj mod 2 ∈ F2 and h := |r| ∈ {0, 1, . . . , 6}. A term ϕ(x) is purely real (±1) when r · x ≡ 0
(6)
(mod 2) and purely imaginary (±i) when r · x ≡ 1 (mod 2). Among the 15 edges in S2 ,
exactly Iedge = h(6 − h) are purely imaginary and Redge = 15 − h(6 − h) are purely real, while
ϕ(16 ) is real iff h is even.
2 + I 2 gives 102 + 62 = 136
1. For h ∈ {1, 2, 3, 4, 5}: bounding | Re Z|2 + | Im Z|2 ≤ Rtot
tot
2
2
2
2
(h ∈ {1, 5}), 8 + 8 = 128 (h ∈ {2, 4}), and 6 + 10 = 136 (h = 3), all strictly below
200.

2. For h ∈ {0, 6}: all 16 terms are purely real (±1). Writing ℓj = 2sj (h = 0) or ℓj = 1 + 2sj
Q
(h = 6) with s ∈ F62 , we compute the product of the 16 signs ϕ(16 ) 1≤j<k≤6 ϕ(ej + ek ).
Each linear variable sj occurs 5 + 1 = 6 times (even), each quadratic variable Qjk occurs
10


1 + 1 = 2 times (even), and when h = 6 the extra factor i6 (i2 )15 = (−1)16 = +1 also
cancels. Therefore
Y
ϕ(16 )
ϕ(ej + ek ) = +1.
1≤j<k≤6

Consequently, the 16 signed summands {ϕ(ej + ek )}j<k ∪ {−ϕ(16 )} of Z(ϕ) have product
−1 (an odd number of −1 signs), so they cannot be all +1 or all −1. Since Z(ϕ) is an
even integer, |Z(ϕ)| ≤ 14 and |Z(ϕ)|2 ≤ 196 < 200.
This proves dual feasibility of |ω6 ⟩, establishing (15).

5

Exact All-n Stabilizer Extent of the Qutrit Strange State via
Affine Wigner–Poisson Duality

We now turn to the canonical qutrit magic state of Veitch, Mousavian, Gottesman, and Emerson [10],
the Strange state

1
(18)
|S3 ⟩ := √ |1⟩ − |2⟩ ∈ C3 .
2
A direct computation with the Gross phase-point operators Aq,p on F23 (Section 1.1) gives its exact
discrete Wigner function: A0,0 |S3 ⟩ = −|S3 ⟩, so WS3 (0, 0) = − 13 , and by SL(2, 3)-covariance (or direct
evaluation across all nine points),
WS3 (u) =


1


− ,

u = (0, 0),

3
1


+ ,
6

u ∈ F23 \ {(0, 0)}

=

1 1
− 1
.
6 2 u=(0,0)

(19)

In particular, u∈F2 |WS3 (u)| = 13 + 8 · 61 = 53 . By Parseval’s identity and Hudson’s theorem for
3
d = 3 [4], for every n-qutrit stabilizer state |ϕ⟩ ∈ STABn,3 with affine Lagrangian phase-space
support M ⊆ (F23 )n (dimF3 (M ) = n),
P

n
X Y

2
|⟨ϕ|S⊗n
3 ⟩| = SS3 (M ) :=

WS3 (ui ) =

u∈M i=1

1 X
(−2)z(u) ,
6n u∈M

(20)

where z(u) := #{i ∈ {1, . . . , n} : ui = (0, 0)}.
Remarkably, the sharp upper bound on |SS3 (M )| does not even require M to be isotropic: it
holds for every k-dimensional affine subspace M ⊆ (F23 )n !
Lemma 5.1 (Universal All-n, All-k Affine Wigner–Poisson Bound for |S3 ⟩). For every n ≥ 0 and
every k ∈ {0, 1, . . . , 2n}, define
g(n, k) :=



3−(n−k/2) ,

1

 3−(n−(k+1)/2) ,
2

k even,
k odd.

(21)

Then for every k-dimensional affine subspace M = v + V ⊆ (F23 )n ,
|SS3 (M )| ≤ g(n, k).

(22)

Proof. We first record four elementary identities satisfied by g(n, k) (all formally verified in cleareddenominator integer form in Lean 4):
g(n − 1, k) = 3 g(n, k)
g(n − 1, k − 2) = g(n, k)
1
1
6 g(n − 1, k) + 2 g(n − 1, k − 2) = g(n, k)
1
2 g(n − 1, k − 1) ≤ g(n, k)

11

(n ≥ 1, 0 ≤ k ≤ 2n − 2),

(23)

(n ≥ 1, 2 ≤ k ≤ 2n),

(24)

(n ≥ 2, 2 ≤ k ≤ 2n − 2),

(25)

(n ≥ 1, 1 ≤ k ≤ 2n − 1).

(26)


(Identity (25) follows immediately from (23)–(24): 16 · 3 + 12 · 1 = 1; for (26), when k = 2m + 1
equality holds, while when k = 2m the LHS equals 34 g(n, 2m) < g(n, 2m).)
We prove (22) by induction on n ≥ 0. The base case n = 0 (k = 0) is 1 = g(0, 0). For n ≥ 1,
let M = v + V ⊆ (F23 )n have dimF3 (V ) = k. For each coordinate i ∈ {1, . . . , n}, let πi : (F23 )n → F23
denote projection onto site i and π−i : (F23 )n → (F23 )n−1 deletion of site i. Set Mi := πi (M ),
di := dimF3 (Mi ) ∈ {0, 1, 2}, Wi := πi (ker(π−i |V )) ⊆ F23 , and ri := dimF3 (Wi ) ∈ {0, . . . , di }. By
Rank–Nullity, every fiber Mi,y := {u′ ∈ (F23 )n−1 : (y, u′ ) ∈ M } (y ∈ Mi ) is an affine subspace of
(F23 )n−1 of dimension k − di , while π−i (M ) is an affine subspace of dimension k − ri . We consider
five exhaustive cases:
Case 1: There exists i with di = 0 (Mi = {y}). Then M = {y} × Mi,y with dim Mi,y = k ≤ 2(n − 1).
By the induction hypothesis and (23),
|SS3 (M )| = |WS3 (y)| |SS3 (Mi,y )| ≤

1
g(n − 1, k) = g(n, k).
3

Case 2: There exists i with di = 2 (Mi = F23 ).
• If ri = 2, then M = F23 × π−i (M ) with dim π−i (M ) = k − 2. Since
gives |SS3 (M )| = |SS3 (π−i (M ))| ≤ g(n − 1, k − 2) = g(n, k).

y∈F23 WS3 (y) = 1, (24)

P

• If ri = 1, then Wi ⊂ F23 is a 1-dimensional linear subspace partitioning F23 into three parallel
P
cosets: L0 = Wi (containing (0, 0), with y∈L0 WS3 (y) = − 13 + 2 · 61 = 0) and L1 , L2 (not
P
containing (0, 0), each with y∈Lj WS3 (y) = 3 · 16 = 12 ). Since ker(π−i |V ) = Wi × {0}, the
fiber Mi,y depends only on the coset Lj ∋ y and has dimension k − 2. Writing MLj := Mi,y
(y ∈ Lj ),
1
1
|SS3 (M )| = 0 · SS3 (ML0 ) + SS3 (ML1 ) + SS3 (ML2 ) ≤ g(n − 1, k − 2) = g(n, k).
2
2
• If ri = 0, then π−i |M is injective, so the nine fibers {Mi,y : y ∈ F23 } are pairwise disjoint
with union π−i (M ) of dimension k ≤ 2(n − 1) (hence n ≥ 2 and 2 ≤ k ≤ 2n − 2), while
dim Mi,(0,0) = k − 2. Using WS3 (y) = 16 − 12 1y=(0,0) ,
SS3 (M ) =


1
1
1
− 1y=(0,0) SS3 (Mi,y ) = SS3 (π−i (M )) − SS3 (Mi,(0,0) ).
6 2
6
2

X 1
y∈F23

By the induction hypothesis and (25), |SS3 (M )| ≤ 16 g(n − 1, k) + 12 g(n − 1, k − 2) = g(n, k).
Case 3: There exists i with di = 1 and (0, 0) ∈
/ Mi . Then WS3 (y) = 61 for all three points y ∈ Mi .
• If ri = 1, then M = Mi × Mi,y with dim Mi,y = k − 1 (1 ≤ k ≤ 2n − 1), so (26) gives
|SS3 (M )| = 12 |SS3 (Mi,y )| ≤ 12 g(n − 1, k − 1) ≤ g(n, k).
• If ri = 0, then π−i |M is injective, so SS3 (M ) = 16 SS3 (π−i (M )) with dim π−i (M ) = k ≤ 2(n − 1),
and (23) gives |SS3 (M )| ≤ 16 g(n − 1, k) = 12 g(n, k) < g(n, k).
Case 4: There exists i with di = 1, (0, 0) ∈ Mi , and ri = 1. Then M = Mi × Mi,(0,0) and
P
1
1
1
y∈Mi WS3 (y) = − 3 + 6 + 6 = 0, so SS3 (M ) = 0 ≤ g(n, k).
Case 5: For every i ∈ {1, . . . , n}, di = 1 and (0, 0) ∈ Mi . Then each projection Mi = Li
∼ Fn (in particular k ≤ n).
is a 1-dimensional linear subspace of F23 , so M ⊆ L1 × · · · × Ln =
3
n
∼
Identifying each Li = F3 with (0, 0) ↔ 0, M = v + V ⊆ F3 is a k-dimensional affine subspace and
WS3 (xi ) = w(xi ) := 16 − 12 1xi =0 for xi ∈ F3 . The 1-dimensional Fourier transform of w on F3 is
1 1 1
b
w(0)
= − + + = 0,
3 6 6

1 1
1
b
b
w(1)
= w(2)
= − + (ω + ω 2 ) = − .
3 6
2
12


Applying Poisson summation on Fn3 (where V ⊥ ⊆ Fn3 has dimension n − k), every term ξ ∈ V ⊥
b
having any zero coordinate vanishes because w(0)
= 0:


n
3k X −ξ·v Y
1 n
k−n
b
SS3 (M ) = n
ω
w(ξi ) = 3
−
3
2
⊥
i=1
ξ∈V

ω −ξ·v .

X

(27)

n
ξ∈V ⊥ ∩(F×
3 )

Choosing a reduced row-echelon basis of V ⊥ yields n − k pivot coordinates on which the projection
×
n
V ⊥ → Fn−k
is a bijection. Every vector in V ⊥ ∩ (F×
3
3 ) has all n − k pivot coordinates in F3 = {1, 2},
× n
⊥
n−k
so |V ∩ (F3 ) | ≤ 2
. Substituting this pivot bound into (27) yields
|SS3 (M )| ≤ 3−(n−k) 2−n 2n−k = 3−(n−k) 2−k ≤ g(n, k),
where the last inequality holds for all 0 ≤ k ≤ n because setting m = ⌊k/2⌋ gives 3−(n−k) 2−k =
(3/4)m g(n, k) ≤ g(n, k). This completes all five cases and the induction.
Theorem 5.1 (Exact All-n Stabilizer Extent and Fidelity of the Qutrit Strange State |S3 ⟩⊗n ). For
every integer n ≥ 1,
Fstab (|S3 ⟩⊗n ) =

1
3⌊n/2⌋ · 2n mod 2

,

ξ(|S3 ⟩⊗n ) = 3⌊n/2⌋ · 2n mod 2 .

(28)

In particular:
(a) Minimal Two-Qutrit Explicit Non-Multiplicativity (dim 9): On two qutrits (C3 ⊗ C3 ),
Fstab (|S3 ⟩⊗2 ) =

1
1
> = Fstab (|S3 ⟩)2 ,
3
4

ξ(|S3 ⟩⊗2 ) = 3 < 4 = ξ(|S3 ⟩)2 ,

achieved explicitly by the two-term entangled Bell stabilizer decomposition
√
√
3 +
3 −
1 X
⊗2
|S3 ⟩ =
|Φ3 ⟩ −
|Φ3 ⟩,
|Φ±
|x, ±x⟩.
3 ⟩ := √
2
2
3 x∈F3
(b) Exact Regularized Extent Rate: limn→∞ ξ(|S3 ⟩⊗n )1/n =

(29)

√
3 < 2 = ξ(|S3 ⟩).

Proof. Lower bound on ξ and upper bound on Fstab . For every |ϕ⟩ ∈ STABn,3 , its affine Lagrangian
support M ⊆ (F23 )n has dimension k = n. Applying (20) and Lemma 5.1 at k = n yields
2
|⟨ϕ|S⊗n
3 ⟩| = SS3 (M ) ≤ g(n, n) =

1
3⌊n/2⌋ · 2n mod 2

,

whence Fstab (|S3 ⟩⊗n ) ≤ 3−⌊n/2⌋ 2−(n mod 2) and ξ(|S3 ⟩⊗n ) ≥ Fstab (|S3 ⟩⊗n )−1 ≥ 3⌊n/2⌋ 2n mod 2 .
Matching upper bound on ξ and lower bound on Fstab . For n = 1, |S3 ⟩ = √12 |1⟩ − √12 |2⟩ gives

−
ξ(|S3 ⟩) ≤ ( √22 )2 = 2 and |⟨1|S3 ⟩|2 = 12 . For n = 2, the states |Φ+
3 ⟩ and |Φ3 ⟩ are supported on the
1-dimensional linear subspaces {(x, x)} and {(x, −x)} of F23 with uniform phase 1, hence belong to
STAB2,3 . Expanding (29),
√

3
1
− 
|Φ+
|11⟩ + |22⟩ − |12⟩ − |21⟩ = |S3 ⟩⊗2 ,
3 ⟩ − |Φ3 ⟩ =
2
2
√

√

⊗2 2
1
which gives ξ(|S3 ⟩⊗2 ) ≤ ( 23 + 23 )2 = 3 and |⟨Φ+
3 |S3 ⟩| = 3 . For general n = 2m + r (m =
⌊n/2⌋, r = n mod 2 ∈ {0, 1}), submultiplicativity of ξ and supermultiplicativity of Fstab on
(|S3 ⟩⊗2 )⊗m ⊗ |S3 ⟩⊗r yield ξ(|S3 ⟩⊗n ) ≤ 3m 2r and Fstab (|S3 ⟩⊗n ) ≥ 3−m 2−r , matching the bounds
above identically.

13


6

All-n Norrell Multiplicativity, Odd-Prime d ≥ 5 Collapse, and
Exact Mana–Extent Separation

The second canonical maximal-Mana qutrit magic state of Veitch et al. [10] is the Norrell state

1
|N⟩ := √ −|0⟩ + 2|1⟩ − |2⟩ ∈ C3 .
6

(30)

We compare |N⟩ both against |S3 ⟩ at d = 3 and against all balanced two-level states |ψθ ⟩ := √12 (|a⟩ +
eiθ |b⟩) (a ̸= b ∈ Fd , θ ∈ R)—in particular the generalized Strange state |Sd ⟩ := √12 (|1⟩ − |d − 1⟩)—at
odd primes d ≥ 5.

Theorem 6.1 (All-n Norrell Multiplicativity, Odd-Prime d ≥ 5 Collapse, and Mana–Extent
Separation).
(a) Exact All-n Multiplicativity of the Norrell State (d = 3): For every integer n ≥ 1,
Fstab (|N⟩

⊗n

)=

 n
2

3

,

⊗n

ξ(|N⟩

)=

 n
3

2

.

(31)

(b) Exact Odd-Prime d ≥ 5 Collapse (Universal Balanced 2-Level Multiplicativity): For
N
every odd prime d ≥ 5, every n ≥ 1, and every tensor product |Ψ⟩ := nj=1 √12 (|aj ⟩ + eiθj |bj ⟩)
(aj ̸= bj ∈ Fd , θj ∈ R)—in particular |Sd ⟩⊗n —exact multiplicativity holds:
Fstab (|Ψ⟩) =

1
,
2n

ξ(|Ψ⟩) = 2n .

(32)

Thus Strange-state non-multiplicativity is a sharp prime-3 phenomenon.
(c) Strict Mana–Extent Separation on Maximal-Mana Qutrit States: Both |N⟩ and |S3 ⟩
share the identical maximal single-qutrit exponential Mana 2M(|N⟩) = 2M(|S3 ⟩) = 53 , yet their
exact regularized stabilizer extents strictly straddle exponential Mana:
√
3
5
= ξ(|N⟩⊗n )1/n <
= 2M(|N⟩) = 2M(|S3 ⟩) < 3 = lim ξ(|S3 ⟩⊗n )1/n < 2 = ξ(|S3 ⟩).
n→∞
2
3
(33)
Proof. We first state the two-line RREF pivot bound governing both Parts (a) and (b). Let d ≥ 3
be prime, let B1 , . . . , Bn ⊂ Fd be arbitrary 2-element subsets (|Bj | = 2), and let A = v + V ⊆ Fnd be
any k-dimensional affine subspace (0 ≤ k ≤ n). Choosing a reduced row-echelon basis of V yields k
pivot coordinates on which the projection A → Fkd is a bijection. Every point x ∈ A ∩ (B1 × · · · × Bn )
has its k pivot coordinates inside the corresponding 2-element sets, so
A ∩ (B1 × · · · × Bn ) ≤ 2k .

(34)

Hence for any unit state |Ψ⟩ supported on B1 × · · · × Bn with uniform amplitude magnitude 2−n/2
and any |ϕ⟩ ∈ STABn,d supported on a k-dimensional affine subspace A ⊆ Fnd ,
2

|⟨ϕ|Ψ⟩| ≤


|A ∩ (B1 × · · · × Bn )|
dk/2 2n/2

2

1
≤ n
2

4
d

 k

.

(35)

Part (a). Let F3 := 3−1/2 (ω jk )j,k∈F3 be the single-qutrit Clifford Fourier gate (ω = e2πi/3 ).
Direct evaluation gives F3 |N⟩ = √12 (ω|1⟩ + ω 2 |2⟩), whence Z 2 F3 |N⟩ = √12 (|1⟩ + |2⟩) and

1
X 2 Z 2 F3 |N⟩ = √ |0⟩ + |1⟩ =: |N3 ⟩.
2

14

(36)


Since X 2 Z 2 F3 is a single-qutrit Clifford unitary, Fstab (|N⟩⊗n ) = Fstab (|N3 ⟩⊗n ) and ξ(|N⟩⊗n ) =
ξ(|N3 ⟩⊗n ) for all n ≥ 1. Applying (35) to |N3 ⟩⊗n (d = 3, Bj = {0, 1}), since 4/3 > 1 and k ≤ n, the
maximum is attained at k = n:
Fstab (|N⟩⊗n ) ≤

1
2n

4
3

 n

=

2
3

 n

=⇒ ξ(|N⟩⊗n ) ≥

3
2

 n

.

2
2
Equality in Fstab is achieved by |+⟩⊗n
3 (|⟨+|N3 ⟩| = 3 ). For the matching primal upper bound on
ξ(|N3 ⟩), define for m ∈ {0, 1, 2} the three single-qutrit stabilizer states


1 X m(2x2 +x)
1
|ϕm ⟩ := √
ω
|x⟩ = √ |0⟩ + |1⟩ + ω m |2⟩ ∈ STAB1,3 .
3 x∈F3
3

√
Because 1 + ω + ω 2 = 0, we have |N3 ⟩ = √16 (|ϕ0 ⟩ + |ϕ1 ⟩ + |ϕ2 ⟩), yielding ξ(|N3 ⟩) ≤ (3/ 6)2 = 32
(equivalently, directly in the canonical basis, |N⟩ = √16 (|1⟩ + e7πi/6 |v+ ⟩ + e5πi/6 |v− ⟩) with |v± ⟩ =
3−1/2 (|0⟩ + ω ±1 |1⟩ + |2⟩) ∈ STAB1,3 ). By submultiplicativity, ξ(|N⟩⊗n ) ≤ (3/2)n , proving (31).
Part (b). For every odd prime d ≥ 5, we have 4/d ≤ 4/5 < 1, so (35) is maximized at k = 0:
|⟨ϕ|Ψ⟩|2 ≤ 2−n for all |ϕ⟩ ∈ STABn,d , giving Fstab (|Ψ⟩) ≤ 2−n and ξ(|Ψ⟩) ≥ 2n . Conversely,
|⟨a1 . . . an |Ψ⟩|2 = 2−n and expanding |Ψ⟩ in the computational basis uses 2n terms of magnitude
2−n/2 (squared ℓ1 -norm (2n · 2−n/2 )2 = 2n ), proving (32).
Part (c). Direct evaluation of the Gross discrete Wigner function WN (q, p) = 13 Tr(Aq,p |N⟩⟨N|)
on F23 gives


−1/6 +1/6 +1/6


,
WN (q, p) = +1/3 +1/6 +1/6
−1/6 +1/6 +1/6 q,p∈{0,1,2}
whose sum of absolute values is 16 + 13 + 16 + 6 · 61 = 53 = u∈F2 |WS3 (u)|. Combining Part (a) and
3
√
√
Theorem 5.1(b) yields (33), since 23 < 53 (9 < 10), 53 < 3 (25 < 27), and 3 < 2 (3 < 4).
P

Remark 6.1 (Geometric origin of the Strange–Norrell contrast and mixed product |S3 ⟩ ⊗ |N⟩). Both
|S3 ⟩ and |N⟩ have 1-qutrit affine Wigner maxima f (1, k) := maxdim M =k |S(M )| over k ∈ {0, 1, 2}
given by (1/3, 1/2, 1) for |S3 ⟩ versus (1/3, 2/3, 1) for |N⟩. For |S3 ⟩, f (1, k) is strictly log-convex
(f (1, 0)f (1, 2) = 1/3 > 1/4 = f (1, 1)2 ), so pairing a 0-dimensional and a 2-dimensional marginal
beats two 1-dimensional marginals and creates entangled two-qutrit Bell super-fidelity 1/3 > 1/4.
For |N⟩, f (1, k) is strictly log-concave (1/3 < 4/9), preserving exact multiplicativity to all n.
Furthermore, an exhaustive check over all 360 two-qutrit stabilizer states shows that the mixed pair
is also strictly multiplicative: Fstab (|S3 ⟩ ⊗ |N⟩) = 13 = 12 · 32 and ξ(|S3 ⟩ ⊗ |N⟩) = 3 = 2 · 32 . Finally,
since the robustness of magic R(ρ) satisfies R(ρ) ≥ 2M(ρ) = 53 on |N⟩⟨N| [7, 10], (33) provides a
crisp single-qutrit witness that ξ(|N⟩) = 32 < 53 ≤ R(|N⟩⟨N|), reflecting the advantage of off-diagonal
cross-terms |ϕ⟩⟨ϕ′ | in pure-state stabilizer decompositions [9].

7

Independent Mechanical and Symbolic Verification and Scope
Boundary

To eliminate algebraic or combinatorial oversight, all quantitative pillars of Theorems 2.1–6.1 are
backed by two independent verification artifacts in the companion repository https://github.com/
lluiseriksson/stabilizer-extent-exact-geometry:
1. Standalone Zero-Mathlib Lean 4.36.0 Formalization
(lean/StabilizerExtentGeometry.lean, lean/AuditAxioms.lean): Contains 26 formally proved
theorems compiled with -DwarningAsError=true, zero sorry, zero external imports, and audited
via #print axioms to depend exclusively on Lean 4 core axioms (including 7 zero-axiom
constructive proofs):
15


(a) Weight-1 Multi-Phase Extent

(b) Regularized Extent vs. Mana
|Sd ⟩⊗n (d ≥ 5, rate 2)
√
|S3 ⟩⊗n (limit 3)
M
Exp. Mana 2 = 53
|N⟩⊗n (rate 32 )

ξ(|ψ⟩⊗n )1/n

p

ξ(|ψa ⟩) / S

Prime d ≥ 5 (classical)
d = 3 (2 phases)
d = 2 (3 phases)
1
√
3
2
√
2
2
2
3

2
√

3

5
3
I (Triple)

0

1
3

3
2

III (Sing.–Pair)

II
1
2

1

a1 /S

1

2

3

4

5

6

7

8

n

Figure
1: Geometric phase diagrams and regularized extent rates. (a) Normalized stabilizer extent
p
ξ(|ψa ⟩)/S versus peak ratio a1 /S for nonnegative weight-1 states (Theorem 2.1): three exact
linear phases at d = 2, two phases at d = 3, and a single classical phase at every√prime d ≥ 5.
(b) Exact per-qudit stabilizer extent ξ(|ψ⟩⊗n )1/n for |S3 ⟩⊗n (oscillating between 3 at even n
and (2 · 3(n−1)/2 )1/n at odd n, Theorem 5.1), |N⟩⊗n (constant 3/2), and odd-prime |Sd ⟩⊗n (d ≥ 5,
constant 2, Theorem 6.1), strictly straddling the shared exponential Mana 2M = 5/3.
• Theorem 2.1 (8 theorems): dual_d2_triple_witness_bound,
dual_d2_triple_witness_tight_at_3, dual_d3_pair_witness_bound,
dual_d3_pair_witness_tight_at_2, dual_prime_ge5_classical_bound,
bravyi_gosset_t_state_radical_identity, d2_phase2_primal_dual_balance, and
d2_phase_boundary_continuity.
• Theorem 3.1 (1 theorem): affine_fiber_multiplicativity_exponent_bound.
• Theorem 4.1 (6 theorems): dicke_bipartite_k33_max, dicke_nonbipartite_k6_max,
dicke_k6_strictly_beats_k33_and_k7, d62_quadratic_phase_parity_invariant (formalizing
Q
ϕ(16 ) j<k ϕ(ej + ek ) = +1 for all s : Fin 6 → Bool and Q : Fin 6 → Fin 6 → Bool),
signedSum_bound_of_odd_parity (|Z|2 ≤ 196), and d62_mixed_phase_bounds_and_separation.
• Theorem 5.1 (6 theorems): strange_G_scale_k, strange_G_scale_k_minus_2,
strange_G_case2c_exact, strange_G_case3a_bound, strange_G_case5_poisson_bound, and
strange_lagrangian_exact_formula (all five inductive laws and exact Lagrangian
specialization of Lemma 5.1).
• Theorem 6.1 (5 theorems): norrell_all_n_rref_bound,
odd_prime_ge5_balanced_multiplicativity_bound, mana_extent_strict_chain,
strange_strict_submultiplicativity_all_n, and strange_strictly_above_mana_all_n.
2. Zero-Float Symbolic and Exhaustive Combinatorial Suite
(scripts/verify_stabilizer_extent_geometry.py, tests/test_stabilizer_extent_geometry.py): Six
pytest modules using exact integer, rational, and algebraic-number (SymPy) arithmetic
exclusively, enforced by a static Python AST audit (ZERO_FLOAT_AST_CLEAN). The suite verifies:
• Constructive greedy primal–dual decompositions and subspace-exhaustion dual
feasibility across all phases of Theorem 2.1 (d = 2, 3, 5), the exact Clifford
√ equivalence
(X ⊗ I)CNOT(SH ⊗ I)(|T ⟩ ⊗ |0⟩) = eiπ/8 |ψa ⟩, and exact ξ(|T ⟩) = 4 − 2 2;
• Exhaustive multi-block affine-subspace dual feasibility on 6-qubit |W4,2 ⟩ ⊗ |ψ(3,1) ⟩ (all
26,387 affine subspaces of F62 , strictly beyond the ≤ 3-qubit-per-factor bound of [2]),
5-qubit |W3,2 ⟩ ⊗ |ψ(3,1) ⟩ (F52 ), 4-qubit mixed-phase products (F42 ), and 4-qutrit |W2,3 ⟩⊗2
(F43 );

16


• The graph affine-dimension dictionary on all 63 nonempty 4-vertex graphs plus
K3,3 , K5 , K6 , K7 , C5 , K2,4 , the exact 2-stabilizer |D52 ⟩ and 12-stabilizer |D62 ⟩ primal
decompositions, and exhaustive enumeration of all 2,451 affine subspaces of even6 ⊂ F62 ;
• Exact Gross Wigner and Fourier transforms of |S3 ⟩, the 2-qutrit Bell decomposition (29),
all 2,452 affine subspaces of (F23 )2 across k = 0, . . . , 4 matching g(2, k), and all 12
(n = 1), 360 (n = 2), and 30,240 (n = 3) pure qutrit stabilizer states via affine
Lagrangian subspaces;
• Exact local Clifford equivalence X 2 Z 2 F3 |N⟩ = |N3 ⟩, 3-stabilizer decompositions of both
|N⟩ and |N3 ⟩, all 360 two-qutrit stabilizers on |N⟩⊗2 (Fstab = 4/9) and |S3 ⟩ ⊗ |N⟩
(Fstab = 1/3), and all 56 affine subspaces of F25 for |S5 ⟩⊗2 (Fstab = 1/4).

Scope Boundary and Open Problems
Our results are intentionally scoped to pure stabilizer extent and fidelity in prime local dimensions
d ≥ 2 for the structured families above. Four natural open directions remain outside the scope of
the present theorems:
1. Exact ξ(|Dn2 ⟩) for n ≥ 7: Theorem 4.1 establishes exact ξ(|D62 ⟩) = 12
5 and the tight asymptotic
16
2 ⟩) ≤ 2 n(n − 1) (constant-factor ratio 9 = 1.125), leaving open
sandwich 225
n(n − 1) ≤ ξ(|D
25
8
n
4
32
whether limn→∞ ξ(|Dn2 ⟩)/ n2 equals 25
, 225
, or an intermediate value.
2. Complex-phase weight-1 states: Theorems 2.1 and 3.1 assume nonnegative real amplitudes
aj ≥ 0 (equivalently, amplitudes transformable to Rn≥0 by diagonal Clifford gates); arbitrary
irrational relative phases on n ≥ 3 qudits are not covered.
3. Composite local dimensions d: Our affine-subspace and Gross-Wigner frameworks rely on
Fd being a prime field; composite dimensions d = p1 p2 involve finite rings Z/dZ and non-free
modules where pivot bounds require modification.
4. Higher mixed qutrit products: While Remark 6.1 verifies ξ(|S3 ⟩ ⊗ |N⟩) = 3, exact
evaluation of ξ(|S3 ⟩⊗r ⊗ |N⟩⊗s ) for general r, s ≥ 1 remains open.

Acknowledgments and AI-Assistance Disclosure
The author thanks the open-source Lean 4 and SymPy communities for verification tooling. Computational exploration, Lean 4 formalization drafting, zero-float symbolic verification scripting, and
manuscript typesetting were assisted by Google Antigravity, with all mathematical statements,
proofs, and verification artifacts audited and approved by the author.

References
[1] S. Bravyi and D. Gosset, Improved classical simulation of quantum circuits dominated by
Clifford gates, Phys. Rev. Lett. 116, 250501 (2016).
[2] S. Bravyi, D. Browne, P. Calpin, E. Campbell, D. Gosset, and M. Howard, Simulation of
quantum circuits by low-rank stabilizer decompositions, Quantum 3, 181 (2019).
[3] J. Dehaene and B. De Moor, Clifford group, stabilizer states, and linear and quadratic operations
over GF(2), Phys. Rev. A 68, 042318 (2003).
[4] D. Gross, Hudson’s theorem for finite-dimensional quantum systems, J. Math. Phys. 47, 122107
(2006).
[5] A. Heimendahl, F. Montealegre-Mora, F. Vallentin, and D. Gross, Stabilizer extent is not
multiplicative, Quantum 5, 400 (2021).
17


[6] E. Hostens, J. Dehaene, and B. De Moor, Stabilizer states and Clifford operations for systems
of arbitrary dimensions and modular arithmetic, Phys. Rev. A 71, 042315 (2005).
[7] M. Howard and E. Campbell, Application of a resource theory for magic states to fault-tolerant
quantum computing, Phys. Rev. Lett. 118, 090501 (2017).
[8] B. Regula, Convex geometry of quantum resource quantification, J. Phys. A: Math. Theor. 51,
045303 (2018).
[9] J. R. Seddon and E. T. Campbell, Quantifying magic for multi-qubit operations, Proc. R. Soc.
A 475, 20190251 (2019).
[10] V. Veitch, S. A. Hamed Mousavian, D. Gottesman, and J. Emerson, The resource theory of
stabilizer quantum computation, New J. Phys. 16, 013009 (2014).
[11] X. Wang, M. M. Wilde, and Y. Su, Efficiently computable bounds for magic state distillation,
Phys. Rev. Lett. 124, 090505 (2020).

18
