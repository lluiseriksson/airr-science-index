# Characteristic Phase Diagram of Stabilizer Genuine Multi-Entropy Collapse: Universal Coxeter Factorization, Semisimple Maschke Collapse, and Minimal Six-Qubit Modular Refutation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-38CFT2ZFBJ8PB80Q/](https://airr.science/papers/ARR-2026-38CFT2ZFBJ8PB80Q/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-38CFT2ZFBJ8PB80Q/ARR-2026-38CFT2ZFBJ8PB80Q-v1.pdf](https://airr.science/papers/ARR-2026-38CFT2ZFBJ8PB80Q/ARR-2026-38CFT2ZFBJ8PB80Q-v1.pdf)
- **AIRR Identifier:** `ARR-2026-38CFT2ZFBJ8PB80Q` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics, Mathematical Physics, Quantum Information
- **Keywords:** genuine multi-entropy, stabilizer states, Coxeter factorization, Maschke theorem, finite-field Gauss sums, modular representation theory, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.75/10 (9★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202638cft2zfbj8pb80q.v1](https://n2t.net/ark:/77985/a1arr202638cft2zfbj8pb80q.v1)

## How to Cite

> Lluis Eriksson (2026). Characteristic Phase Diagram of Stabilizer Genuine Multi-Entropy Collapse: Universal Coxeter Factorization, Semisimple Maschke Collapse, and Minimal Six-Qubit Modular Refutation. AIRR.SCIENCE, ARR-2026-38CFT2ZFBJ8PB80Q (v1). https://airr.science/papers/ARR-2026-38CFT2ZFBJ8PB80Q/

```bibtex
@article{arr_2026_38cft2zfbj8pb80q,
  author  = {Lluis Eriksson},
  title   = {{Characteristic Phase Diagram of Stabilizer Genuine Multi-Entropy Collapse: Universal Coxeter Factorization, Semisimple Maschke Collapse, and Minimal Six-Qubit Modular Refutation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-38CFT2ZFBJ8PB80Q (v1)},
  url     = {https://airr.science/papers/ARR-2026-38CFT2ZFBJ8PB80Q/},
}
```

## Abstract

We determine the arithmetic structure governing low-index collapse of the q-partite Renyi genuine multi-entropy GM_n^(q) (2 <= n < q) for pure prime-dimensional (p-dit) stabilizer states, resolving the stabilizer collapse conjecture of Akella, Iizuka, and Miyata (arXiv:2607.06050v2) together with the open Coxeter factorization, semisimple collapse, and five-party qubit problems posed by Camargo, Iizuka, and Nishida (arXiv:2612.15680v1, Section 9). First, we prove the all-q, all-prime-p Coxeter bipartition factorization Z_2^(q) = prod Tr(rho_X^2) directly on arbitrary pure stabilizer groups via Walsh-Hadamard decomposition (odd p) and Z_4 unnormalized-Pauli Boolean Mobius inversion (p = 2), yielding GM_2^(q) = 0 for odd q >= 3 and GM_2^(q) = u_1 I_{q-1,2} for even q >= 4. Second, in the semisimple regime p not dividing n (2 <= n < q), Fourier similarity to alternating commutators [D_chi, A], odd-order group averaging, uniform finite-field Hermitian/hyperbolic Gauss sums, and partition-lattice Mobius inversion prove unconditional positivity Z_n^(q) > 0 and universal collapse for all pure prime-p stabilizer states. Third, in the modular regime p | n (n >= 3), we derive the exact half-rank 3n^3 - 2n^2 - n - 1_{p|n}(n-1)(n-2) on the six-qudit core |Psi_4>, exhaustively verify zero violations across all 34 five-qubit graph classes (covering all 1,024 labeled graphs by S_5 symmetry, with Gauss sign +1 certified on all 1,734/1,734 merged partitions) at (p = 2, q = 5, n = 4), and prove minimal six-qubit refutation on |P_6> with Delta_Gauss^(5,4) = +1/32 log 2 (after correcting a coefficient swap in Eq. (37) of arXiv:2612.15680v1). Fourth, explicit same-prime integer dual vectors rule out any real affine or linear collapse formula at (3,4,3), (2,5,4), (2,6,4) (where |Phi_6>^(2) gives +1/640 log 2), and (3,6,3), while unit-weight trees |Psi_q>^(p) exhibit exact modular jump -1_{p|n}(n-2)/n^(q-2) with provably prime-independent <= 3-party mergers for all q >= 4, violating the semisimple Mobius reduction at (p = 3, q >= 4, n = 3). Backed by an exact rational Python verifier (AST=(0,0,0,0,0)), 15 parametrized pytest test cases, and 47 audited pure-Init Lean 4.36.0 companion lemmas.

## Full Text

AIRR.SCIENCE · ARR-2026-38CFT2ZFBJ8PB80Q v1 [Quantum Physics] 17 Dec 2026

Characteristic Phase Diagram of Stabilizer Genuine
Multi-Entropy Collapse: Universal Coxeter
Factorization, Semisimple Maschke Collapse, and
Minimal Six-Qubit Modular Refutation
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 17, 2026
Abstract
We determine the arithmetic structure governing low-index collapse of the q-partite
Rényi genuine multi-entropy GM(q)
n (2 ≤ n < q) for pure prime-dimensional (p-dit) stabilizer states, resolving the stabilizer collapse conjecture of Akella, Iizuka, and Miyata
(arXiv:2607.06050v2) together with the open Coxeter factorization, semisimple collapse,
and five-party qubit problems posed by Camargo, Iizuka, and Nishida (arXiv:2612.15680v1,
(q)
Section
9). First, we prove the all-q, all-prime-p Coxeter bipartition factorization Z2 (|ψ⟩) =
Q
2
{X,X c } Tr(ρX ) directly on arbitrary pure stabilizer groups: for odd primes p via Walsh–
Hadamard decomposition and for qubits (p = 2, where −1 = +1 obstructs sign-character
methods) via Boolean Möbius inversion on unnormalized Pauli operators U (a, b) = X a Z b
over Z4 , combined with a disjoint-support and commutativity cancellation identity. A
(q)
self-contained GHZ bipartition-recurrence argument then yields GM2 = 0 for every odd
(q)
q ≥ 3 and GM2 = u1 Iq−1,2 for every even q ≥ 4. Second, in the semisimple regime p ∤ n
(2 ≤ n < q), we prove that over a splitting field Fpm containing a primitive n-th root of unity,
L b
the replica bilinear operator of any weighted graph state |G⟩ is similar to χ B(χ)
with
−1
b
b
B(χ)
= A − Dχ ADχ obeying the alternating commutator identity Dχ B(χ)
= [Dχ , A]. Combining even rank of alternating matrices with an odd-order group-averaging lemma (for p = 2)
and finite-field Hermitian/hyperbolic
Gauss-sum evaluation proves unconditional positivity
P
(q)

−1

rank([D ,A])

χ
Zn (|ψ⟩) = +p 2 χ
> 0, while partition-lattice Möbius inversion proves that
every sector-law collapse identity (including the Gaussian low-index collapse formulas) holds
universally for all pure stabilizer states whenever p ∤ n and 2 ≤ n < q. Third, in the modular
regime p | n (n ≥ 3), we compute the exact replica half-rank of the six-qudit four-party
linear cluster core |Ψ4 ⟩ for all primes p and all n ≥ 2, proving the universal modular jump
1
3
2
2 rankFp (BΨ4 ) = 3n − 2n − n − 1p|n (n − 1)(n − 2), which vanishes at n = 2 and is strictly
negative whenever p | n and n ≥ 3. For qubits (p = 2) at (q = 5, n = 4), exhaustive exact verification over all 34 isomorphism classes of five-qubit graph states (covering all 1,024 labeled
five-qubit graphs by S5 symmetry, with Gauss sign +1 certified across all 34 × 51 = 1,734
merged partitions) shows zero violations at N = 5, whereas the six-qubit linear cluster state
|P6 ⟩ (five edges, partition A = {0, 5}, B = {1}, C = {2}, D = {3}, E = {4}) strictly refutes
(5,4)
(2)
1
collapse with ∆Gauss = + 32
log 2 (after correcting a coefficient swap between S4 [4 : 1]
(2)
and S4 [3 : 2] in Eq. (37) of arXiv:2612.15680v1). Fourth, explicit same-prime integer
dual vectors (combined with |0⟩⊗q and Sq -symmetrization) prove that no state-independent
affine or linear collapse formula over R exists at (p = 3, q = 4, n = 3), (p = 2, q = 5, n = 4),
(6,4)
1
(p = 2, q = 6, n = 4) (where |Φ6 ⟩(2) gives ∆Gauss = + 640
log 2), or (p = 3, q = 6, n = 3),
(p)
while unit-weight trees |Ψq ⟩ exhibit exact modular jump −1p|n (n − 2)/nq−2 with provably
prime-independent ≤ 3-party mergers for all q ≥ 4, violating the semisimple Möbius reduction
at (p = 3, q ≥ 4, n = 3). All finite-field certificates, exhaustive enumerations, brute-force

1


Arf cross-checks, and direct Hilbert-space contractions are independently checked in exact
rational Python (scripts/verify_zero_float.py), 15 parametrized pytest test cases, and
a companion pure-Init Lean 4.36.0 library of 47 audited arithmetic, combinatorial, and rational dual-vector lemmas (0 sorry, 0 Classical.choice, 0 native_decide) at https://
github.com/lluiseriksson/stabilizer-genuine-multientropy-collapse-lean4 (tag
v1.0.0).

1

Introduction

Multipartite entanglement cannot be reconstructed from bipartite entanglement spectra alone.
To probe genuinely q-partite correlations systematically, Gadde, Krishna, and Sharma [1] and
(q)
Penington, Walter, and Witteveen [2] introduced the q-party Rényi multi-entropy Sn and
(q)
its genuine subtraction GMn , designed so that every contribution supported on fewer than q
parties cancels identically [4, 3]. While GM(q)
n detects genuine q-partite entanglement in general
quantum states, a striking simplification was recently discovered in structured classes of states at
low replica index 2 ≤ n < q: the q-partite genuine multi-entropy collapses to a state-independent
linear combination of lower-party multi-entropies.
(4)
For pure qubit stabilizer states, the four-party n = 2 identity GM2 (a = 13 ) = − 14 I3,2 was
observed numerically on random graph states by Iizuka and Lin [5] and linked to a conjectured
all-q Coxeter factorization formula of Akella, Gadde, and Pandey [6] that had been proved
only for q = 2, 3. Studying Kitaev’s toric code, Akella, Iizuka, and Miyata [8] discovered that
(4)
four-party collapse persists at n = 3 with GM3 (a) = ( 19 − a)I3 , breaks down at n = 4, and
formulated the general conjecture:
Conjecture (Akella, Iizuka, and Miyata [8]): For any pure stabilizer state and q ≥ 4,
the q-partite genuine multi-entropy GM(q)
n at integer replica index 2 ≤ n < q collapses
to a linear combination of multi-entropies involving at most q − 2 parties.
Subsequently, Czech, Feng, Harper, Ju, and Zhao [10] recast the Rényi multi-entropy of
prime-p stabilizer states as a finite-field quadratic Gauss sum problem (see also [7] for graph-state
inner products and the Arf invariant) and highlighted an arithmetic branching between p ∤ n and
p | n on loop cores. Separately, Chang, Goswami, Iizuka, and Miyata [9] constructed Abelian
Chern–Simons link states exhibiting breakdown of four-party n = 3 collapse for qutrits (p = 3).
Most recently, Camargo, Iizuka, and Nishida [11] proved that for arbitrary finite-mode pure
bosonic Gaussian states, low-index collapse holds universally for all 2 ≤ n < q via Fourier
diagonalization of the replica group Zq−1
n : because each Fourier character assigns at most n < q
distinct phases to the q parties, the pigeonhole principle forces at least two parties to share a
phase and merge. In Section 9 of [11], the authors highlighted three fundamental open problems
for stabilizer states:
(i) All-q Coxeter factorization at n = 2: Because −1 = +1 in F2 , the Gaussian sign-character
Q
(q)
derivation does not transfer to qubit stabilizer states; proving Z2 = {X,X c } Tr(ρ2X ) for
general q ≥ 4 remained open.
(ii) General stabilizer collapse in the semisimple regime: Extending the q = 4, n = 3 toric-code
observation to arbitrary qubit (and prime-p qudit) stabilizer states with p ∤ n and 2 ≤ n < q
remained open.
(iii) Qubit stabilizer collapse at q = 5, n = 4: Observing that the four-qutrit link state of [9]
breaks collapse at (p = 3, q = 4, n = 3) where x3 − 1 = (x − 1)3 over F3 , Camargo, Iizuka,
and Nishida emphasized that over F2 , x4 − 1 = (x − 1)4 obstructs the Gaussian proof at
n = 4, yet left completely open whether qubit stabilizer genuine multi-entropy collapses at
(q = 5, n = 4).
2


In this paper we resolve all three problems and establish the arithmetic phase diagram of
stabilizer genuine multi-entropy collapse across the Coxeter, semisimple, and primary modular
regimes (Table 1), showing that the controlling invariant is the modular divisibility condition
p | n versus p ∤ n together with the special Coxeter rescue at n = 2.
Table 1: Characteristic phase diagram of low-index (2 ≤ n < q) genuine multi-entropy collapse
for pure prime-p stabilizer states across the Coxeter, semisimple, and established modular regimes
(see Section 8 for remaining modular points such as (3, 5, 3), (2, q ≥ 7, 4), and p | n, n ≥ 5, q =
n + 1).
Regime

Parameters (2 ≤ n < q)

Collapse Status

Controlling Mechanism

Coxeter (n = 2)

n = 2, all q ≥ 3, all
primes p

Holds universally
(Thm. 1, Cor. 1)

Semisimple
(p ∤ n)

p ∤ n, all 2 ≤ n < q, all
p

Holds universally
(Thm. 2)

Modular (p | n,
n ≥ 3)

(3, 4, 3), (2, 5, 4),
(2, 6, 4), (3, 6, 3);
(3, q ≥ 4, 3)

Fails: no affine/linear
collapse over R at (3, 4, 3),
(2, 5, 4), (2, 6, 4), (3, 6, 3);
semisimple reduction (22)
violated for all (3, q ≥ 4, 3)
(Thms. 3–4)

Z4 Boolean Möbius (p = 2)
/ Walsh–Hadamard (p
odd)
Maschke splitting +
[Dχ , A] even rank +
partition Möbius inversion
Non-semisimple D|U2 ×U3
jump
∆( 12 rank) = −(n−1)(n−2)
on |Ψ4 ⟩

2

Preliminaries, Conventions, and Local Clifford Reduction

2.1

Rényi multi-entropy and genuine multi-entropy

Let |ψ⟩ ∈ qk=1 Hk be a pure q-party quantum state with density operator ρ = |ψ⟩⟨ψ|, and let
n ≥ 2 be an integer replica index. Label the M := nq−1 replicas by elements r = (r1 , . . . , rq−1 ) ∈
Γ := Zq−1
n . For each k ∈ {1, . . . , q−1}, let πk ∈ SM be the translation permutation πk (r) := r+ek
(mod n), where ek is the k-th standard basis vector of Zq−1
n , and let πq := id ∈ SM . (By relabeling
ket replicas r 7→ r + ek , the cyclic permutation shifts are fully symmetric under Sq permutations
of the q parties.) The replica partition function and q-party Rényi-n multi-entropy are
N


Zn(q) (|ψ⟩) := Tr ρ⊗M

q
O

(q)


Sn(q) (|ψ⟩) := −

πk ,

k=1

log Zn (|ψ⟩)
,
(n − 1)nq−2

(1)

(q)

whenever Zn (|ψ⟩) > 0. Throughout this paper we work in base-p logarithms (log = logp ) when
evaluating prime-p stabilizer states, so that every entropy is an exact rational number; restoring
natural logarithms multiplies all entropies by log p. At q = 2, (1) reduces to the ordinary
(2)
1
bipartite Rényi-n entropy Sn (A) = 1−n
log Tr(ρnA ).
For any set partition τ of {1, . . . , q} into |τ | blocks, merging the parties inside each block
(|τ |)
yields a coarsened |τ |-party state and its multi-entropy Sn (τ ). Given an integer partition [λ]
(|λ|)
of q (such as [2 : 1 : 1] for q = 4 or [2 : 1 : 1 : 1] for q = 5), we write Sn [λ] for the sum of
(|τ |)
Sn (τ ) over all set partitions τ of shape [λ], matching the convention of [11]. Explicitly:
(3)

(2)

(2)

• For q = 4, writing T211 := Sn [2 : 1 : 1] (6 partitions), U := Sn [3 : 1] (4 cuts), V := Sn [2 :
2] (3 cuts), and I3,n := U − V , the one-parameter genuine multi-entropy family [8, 11] is
1

1
(4)
GM(4)
− a U + aV,
n (a) := Sn − T211 +
3
3

3

(2)


and the Gaussian low-index collapse identity [11, Eq. (1)] reads
GM(4)
n (a) =

 n2 − 3n + 3

3n2


− a I3,n ,

n ∈ {2, 3}.

(3)

At n = 3, substituting (2) into (3) cancels a identically and is equivalent to the a-independent
identity
1
2
1
(4,3)
(4)
∆Gauss := S3 − T211 + U + V = 0.
(4)
3
9
9
(4)

(3)

• For q = 5, writing P2111 := Sn [2 : 1 : 1 : 1] (10 partitions), P311 := Sn [3 : 1 : 1]
(3)
(2)
(10 partitions), P221 := Sn [2 : 2 : 1] (15 partitions), P41 := Sn [4 : 1] (5 cuts), and
(2)
P32 := Sn [3 : 2] (10 cuts), the one-parameter genuine multi-entropy family [11, Eqs. (35)–
(5)
(5)
(36)] is GM(5)
n (b) = GMn (0) + b ∂b GMn , where
2
4
1
∂b GM(5)
n = P221 − P311 − P32 + P41 ,
5
5
5
(5)
n−1
and the Gaussian collapse identity for n ∈ {2, 3, 4} reads GM(5)
n (b) = b + 2n2 ∂b GMn . At
n = 4 and n = 3, canceling b yields the exact parameter-free discrepancies


1
1
1
3
1
(5,4)
(5)
∆Gauss := S4 − P2111 + P311 + P221 − P41 − P32 ,
4
8
16
32
32
5
1
1
1
1
(5,3)
(5)
∆Gauss := S3 − P2111 + P311 + P221 − P41 − P32 .
4
36
18
9
36

(5)
(6)

Remark 1 (Correction to the printed coefficients in Eq. (37) of [11]). In [11, Section 6.4],
using the 2(n − 1)n|τ |−2 sector-sum normalization B[λ] (which differs by an overall factor

(5)
of 2 from B(σ) in Lemma 3 below), the sector-weight table for 384K = 384 S4 − 14 P2111
correctly gives 384K = −2B[3 : 1 : 1] − B[2 : 2 : 1] − 5B[4 : 1] − 3B[3 : 2] together with
24P311 = B[3 : 1 : 1] + 4B[4 : 1] + B[3 : 2], 24P221 = B[2 : 2 : 1] + 3B[4 : 1] + 3B[3 : 2],
6P41 = B[4 : 1], and 6P32 = B[3 : 2]. Substituting these relations yields
384K = −48P311 − 24P221 + (48 + 18 − 30)P41 + (12 + 18 − 18)P32
= −48P311 − 24P221 + 36P41 + 12P32 ,
1
3
1
and dividing by 384 gives − 18 P311 − 16
P221 + 32
P41 + 32
P32 as in (5). In the displayed Eq. (37)
1
3
of [11], the coefficients 32 and 32 on P41 and P32 were inadvertently transposed (an immediate
(5)

check on a single Bell pair with three spectators gives S4 = 1, P2111 = 9, P311 = 7, P221 =
12, P41 = 2, P32 = 6, for which (5) vanishes identically while the transposed expression
evaluates to − 41 ). We have also verified (5) directly to < 10−12 on random five-party complex
bosonic Gaussian kernels in tests/test_adversarial.py and checked the integer sector identity
in StabilizerGM/CoxeterAndSemisimple.lean. Importantly, Eq. (36) of [11] is completely
unaffected by this display typo in Eq. (37).

2.2

Prime-dimensional stabilizer states and local Clifford graph reduction

Let p be a prime, ωp := e2πi/p , and consider N p-level qudits partitioned among q parties via a
P
surjection P : {1, . . . , N } → {1, . . . , q} (with Nk := |P −1 (k)| qudits in party k, qk=1 Nk = N ).
The single-qudit generalized Pauli operators are X|x⟩ = |x + 1 mod p⟩ and Z|x⟩ = ωpx |x⟩. A
pure N -qudit stabilizer state |ψ⟩ is the unique simultaneous +1-eigenstate of a maximal abelian
subgroup S of order pN in the N -qudit Pauli group (not containing non-trivial scalar multiples
of I), so that
1 X
ρ = |ψ⟩⟨ψ| = N
g.
(7)
p g∈S
4


For every subset X ⊆ {1, . . . , q} of parties, let SX := {g ∈ S : supp(g) ⊆ P −1 (X)} denote the
subgroup of stabilizers supported exclusively on X (identity on X c ). Tracing out X c in (7)
P
immediately yields ρX = p−NX g∈SX gX , whence the bipartite purity and Rényi-2 entropy obey
the exact subgroup counting law
Tr(ρ2X ) =

(2)
|SX |
−S2 (X)
=
p
,
pNX

(2)

|SX | = pNX −S2 (X) .

(8)

Every pure p-dit stabilizer state (p prime) is locally Clifford equivalent (via single-qudit
Clifford gates acting individually on each qudit, hence strictly within each party) to a weighted
graph state [12, 14, 15, 10]
|G⟩ = p−N/2

X

QG (x) :=

ωpQG (x) |x⟩,

x∈FN
p

X

(9)

Auw xu xw ,

1≤u<w≤N

×N is a symmetric matrix with zero diagonal (A
where A = (Auw ) ∈ FN
uu = 0, Auw = Awu ).
p
(q)

(q)

(q)

Because Zn is invariant under all local unitaries qk=1 Uk , proving a property of Zn or Sn
for all weighted graph states (9) establishes it for all pure prime-p stabilizer states without loss
of generality.
Substituting (9) into (1) contracts each bra variable yr,u with ket variable xπP (u) (r),u , yielding
the exact finite-field quadratic Gauss sum
N

Zn(q) (|G⟩) = p−M N

X

Qtot (x) := Φ(x) − Φ(T x),

ωpQtot (x) ,

(10)

N
x∈FM
p

where Φ(x) := r∈Γ QG (x(r) ) and (T x)r,u := xπP (u) (r),u is the local replica-shift permutation.
Because Auu = 0, every monomial in Qtot (x) has the form c xr1 ,u xr2 ,w with u ̸= w; hence Qtot
has zero diagonal terms and zero linear terms in every characteristic p ≥ 2. Its associated
symmetric bilinear form B(x, y) := Qtot (x + y) − Qtot (x) − Qtot (y) = xT By has matrix
P

N ×M N
B = BΦ − T T BΦ T ∈ FM
,
p

(BΦ )(r,u),(r′ ,w) = δr,r′ Auw ,

(11)

which is symmetric with zero diagonal (hence alternating over F2 ) and Γ-translation invariant.

3

Universal All-q, All-Prime-p Coxeter Factorization at n = 2

We first prove the all-q Coxeter bipartition factorization directly on the stabilizer group S,
without invoking graph-state reduction or sign characters of Z2 over F2 .
Theorem 1 (Universal stabilizer Coxeter factorization at n = 2). Let p ≥ 2 be any prime, q ≥ 2
be any integer, and |ψ⟩ be any pure q-party p-dit stabilizer state (with arbitrary qudit counts
N1 , . . . , Nq and no symmetry assumptions). Then
(q)

Z2 (|ψ⟩) =

Y

(q)

Tr(ρ2X ),

S2 (|ψ⟩) =

{X,X c }

1

X

2q−2

{X,X c }

(2)

S2 (X),

(12)

where the product and sum run over all 2q−1 − 1 unordered nontrivial bipartitions {X, X c } of
{1, . . . , q}.
Proof. Set M := 2q−1 and index the replicas by binary vectors r = (r1 , . . . , rq−1 ) ∈ {0, 1}q−1 =
Zq−1
2 . Substituting (7) into (1) gives
(q)
Z2 (|ψ⟩) = p−M N

q
Y

X
(g (r) )

q−1 ∈S
r∈Z
2

5

M k=1

 O

Tr

r∈Zq−1
2

(r)

gk


πk .

(13)


For each k ∈ {1, . . . , q − 1}, πk is a product of 2q−2 disjoint 2-cycles (r, r + ek ) (uniquely indexed
(r) (r+e ) 
by r ∈ {0, 1}q−1 with rk = 0), contributing Tr gk gk k on each 2-cycle; for k = q, πq = id
(r) 

consists of 2q−1 1-cycles, contributing Tr gq
primes p.

on each replica r. We separate p = 2 and odd

Case 1: Qubits (p = 2). Rather than Hermitian Paulis ia·b X a Z b (whose sign cocycle fails to
be bilinear on general Lagrangian subspaces, e.g., on the four-qubit complete graph K4 ), we
work with the unnormalized Pauli strings U (a, b) := X a Z b for v = (a, b) ∈ F2N
2 , which satisfy
the strictly bilinear multiplication law
′

U (a, b) U (a′ , b′ ) = (−1)b·a U (a + a′ , b + b′ ),

U (a, b)2 = (−1)a·b I,

(14)

and trace orthogonality Tr U (a, b)U (a′ , b ) = 2N (−1)a·b δv,v′ , where dot products a · b ∈ Z are
evaluated on {0, 1}-representatives (so only their parity mod 2 enters (−1)a·b and 2(a · b) mod 4).
The stabilizer group S is parametrized by a Lagrangian (maximal isotropic) subspace L ⊂ F2N
2
(dimF2 L = N ) and a Z4 -valued phase exponent η : L → Z4 via g(v) = iη(v) U (v). Because every
g(v) ∈ S obeys g(v)2 = +I and g(v)g(v ′ ) = g(v + v ′ ), (14) yields two exact congruences modulo 4
for all v = (a, b), v ′ = (a′ , b′ ) ∈ L:

′

η(v + v ′ ) ≡ η(v) + η(v ′ ) + 2(b · a′ )

η(v) ≡ a · b (mod 2),

(mod 4).

(15)

Because L is globally isotropic (a·b′ +b·a′ ≡ 0 (mod 2)), the bilinear cross-term 2(b·a′ ) ≡ 2(a·b′ )
(mod 4) is symmetric on L × L, and vanishes identically whenever v and v ′ have disjoint qubit
supports.
(r)
In (13), the trace on party q vanishes unless vq = 0 for all r, and the 2-cycle traces on
(r+e )
(r)
parties k ∈ {1, . . . , q − 1} vanish unless vk k = vk for all r. When these linear constraints
hold, every 1-cycle on party q contributes 2Nq , every 2-cycle (r, r + ek ) on party k P
(rk = 0)
(r)

(r)

(r)

contributes Tr U (vk )2 = 2Nk i2(ak ·bk ) , and the stabilizer prefactors multiply to i
Thus the total phase of any valid tuple (v (r) ) is iΘ with
Θ≡


η v (r) +

X


r∈{0,1}q−1

q−1
X

(r)

(r) 

2 ak · bk

X

(mod 4).

r

η(v (r) )

.

(16)

k=1 r∈{0,1}q−1
rk =0

Every function v : {0, 1}q−1 → L admits a unique Boolean Möbius (multilinear polynomial)
expansion over F2 :
v (r) =

X

wT

T ⊆{1,...,q−1}

Y

rj =

j∈T

X
T ⊆supp(r)

wT ,

wT =

X

v (1S ) ∈ L.

(17)

S⊆T

(r)

(r)

Since vk is independent of rk if and only if (wT )k = 0 whenever k ∈ T , and vq = 0 for all r if
and only if (wT )q = 0 for all T , the valid tuples (v (r) ) are in exact bijection with unconstrained
tuples (wT )T ⊆[q−1] satisfying
XT := {1, . . . , q − 1} \ T,

wT ∈ LXT ,

(18)

where LX ⊂ L is the subspace of stabilizers supported on party subset X. Write wT =
(a(wT ), b(wT )) and set Tk := [q − 1] \ {k} (so XTk = {k}). We evaluate both sums in (16)
modulo 4:
1. First sum r η(v (r) ): Iterating the bilinear law (15) on v (r) = T ⊆supp(r) wT and counting
the 2q−1−|U | vectors r ∈ {0, 1}q−1 containing a given subset U ⊆ [q − 1] gives
P

X
r∈{0,1}q−1

P

2q−1−|T | η(wT )

X

η v (r) ≡


T ⊆[q−1]

+

X

2q−1−|T1 ∪T2 | · 2 b(wT1 ) · a(wT2 )

{T1 ,T2 }, T1 ̸=T2

6


(mod 4).


In the pairwise sum, if |T1 ∪T2 | ≤ q−2, then 2q−1−|T1 ∪T2 | ·2 is divisible by 4; if T1 ∪T2 = [q−1],
then XT1 ∩ XT2 = [q − 1] \ (T1 ∪ T2 ) = ∅, so wT1 and wT2 have disjoint qubit supports
and b(wT1 ) · a(wT2 ) = 0. In the single sum, if |T | ≤ q − 3, then 2q−1−|T | ≡ 0 (mod 4); if
T = [q − 1], then X[q−1] = ∅ forces w[q−1] = 0 and η(0) = 0. Hence only the q − 1 subsets
T = Tk (|Tk | = q − 2, XTk = {k}) survive, contributing (via η(wTk ) ≡ a(wTk ) · b(wTk ) =
ak (wTk ) · bk (wTk ) (mod 2))
X

q−1
X

η v (r) ≡


r∈{0,1}q−1

2 η(wTk ) ≡

k=1

q−1
X

2 ak (wTk ) · bk (wTk )


(mod 4).

k=1

2. Second sum (party-k 2-cycle traces): Fix k ∈ {1, . . . , q − 1}. For every r with rk = 0, only
P
(r)
subsets T ⊆ Tk occur in vk = T ⊆supp(r) (wT )k , and each U ⊆ Tk is contained in 2q−2−|U |
(r)

(r)

vectors r with rk = 0. Expanding 2(ak · bk ) modulo 4 yields
X

(r)

(r) 

2 ak · bk

≡

2q−2−|T | · 2 ak (wT ) · bk (wT )

X


T ⊆Tk

r: rk =0

+

2q−2−|T1 ∪T2 | · 2 ak (wT1 ) · bk (wT2 )

X
{T1 ,T2 }⊆2Tk
T1 ̸=T2

+ ak (wT2 ) · bk (wT1 )


(mod 4).

Every single term with T ⊊ Tk has coefficient divisible by 4, leaving only T = Tk , which
contributes 2 ak (wTk ) · bk (wTk ) . Every cross-term with T1 ∪ T2 ⊊ Tk has coefficient divisible
by 4; for the remaining pairs with T1 ∪ T2 = Tk = [q − 1] \ {k}, the party supports intersect
exclusively on party k:
XT1 ∩ XT2 = [q − 1] \ (T1 ∪ T2 ) = {k}.
Because L is globally isotropic (commuting), the global symplectic inner product of wT1
and wT2 vanishes modulo 2 and restricts identically to their sole overlapping party k:
ak (wT1 ) · bk (wT2 ) + ak (wT2 ) · bk (wT1 ) = a(wT1 ) · b(wT2 ) + b(wT1 ) · a(wT2 ) ≡ 0

(mod 2).

Multiplying by 2 kills every surviving cross-term modulo 4.
Θ
Adding both sums in (16) gives Θ ≡ q−1
k=1 4 ak (wTk ) · bk (wTk ) ≡ 0 (mod 4), so i = +1 for
every valid tuple (wT ) and every q ≥ 2.


P

Case 2: Odd primes (p ≥ 3). Represent each N -qudit Weyl operator by W (a, b) :=
−1
ωp2 a·b X a Z b (2−1 := (p + 1)/2 mod p), so W (v)† = W (−v), Tr(W (v)W (v ′ )) = pN δv′ ,−v , and
W (v)W (v ′ ) = W (v + v ′ ) whenever v, v ′ lie in an isotropic subspace L ⊂ F2N
p . Each element of S
ϕ(v)

has the form g(v) = ωp W (v) where ϕ : L → Fp is an additive homomorphism (ϕ(v + v ′ ) =
(r)
(r+e )
(r)
ϕ(v)+ϕ(v ′ )). The trace conditions in (13) force vq = 0 and vk k = −vk for k ∈ {1, . . . , q−1},
(r)
(r)
with every 2-cycle evaluating to Tr(W (vk )W (−vk )) = pNk . Since 2 is invertible in Fp , every
q−1
function v : {0, 1}
→ L admits a unique Walsh–Hadamard expansion over Fp :
v (r) =

X

ws

s∈{+1,−1}q−1
(r+e )

(r)

q−1
Y

r

sj j ,

ws ∈ L.

j=1

(r)

The shift constraints vk k = −vk and vq = 0 hold if and only if ws ∈ LXs with Xs := {k ∈
[q − 1] : sk = −1}. By linearity of ϕ, the total phase exponent is
X
r∈{0,1}q−1


ϕ v (r) = ϕ


X


v (r) = ϕ 2q−1 w(+1,...,+1) = ϕ(0) = 0 (mod p),


r∈{0,1}q−1

7


since X(+1,...,+1) = ∅ implies w(+1,...,+1) = 0. Hence every nonzero term again has phase +1.
Exact count and exponent cancellation (all primes p ≥ 2). In both cases, as T (resp. s)
ranges over all 2q−1 indices, XT (resp. Xs ) ranges once over all subsets of {1, . . . , q − 1}; the
empty subset gives |L∅ | = 1, while the 2q−1 − 1 nonempty subsets X ⊆ {1, . . . , q − 1} correspond
bijectively to the unordered nontrivial bipartitions {X, X c } of {1, . . . , q} (each containing q in
X c ). By (8), |LX | = |SX | = pNX Tr(ρ2X ). Each party k ∈ {1, . . . , q − 1} lies in exactly 2q−2
P
q−1
subsets X ⊆ [q − 1], so X⊆[q−1] NX = 2q−2 (N − Nq ). Combining the prefactor p−2 N , the
trace factor p2

q−2 (N −N )+2q−1 N
q
q

q−2 (N +N )
q

= p2

, and

q−1 N +2q−2 (N +N )+2q−2 (N −N )
q
q

(q)

Z2 (|ψ⟩) = p−2

X |SX | yields

Q

Y

Tr(ρ2X ) =

{X,X c }

Y

Tr(ρ2X ),

{X,X c }

1
since −2q−1 N + 2q−2 (N + Nq ) + 2q−2 (N − Nq ) = 0. Taking − 2q−2
log gives (12).

Corollary 1 (Universal n = 2 genuine multi-entropy collapse). For every prime p ≥ 2, every
(q)
q ≥ 3, and every pure q-party p-dit stabilizer state |ψ⟩, let GM2 be any permutation-symmetric
(|λ|)
genuine multi-entropy (a linear combination of S2 [λ] vanishing identically whenever at least
(q)
one party is unentangled from the remaining q − 1 parties). Writing GM2 via (12) in the
P⌊q/2⌋
(2)
bipartite basis r=1 ur S2 [q − r : r] (ur ∈ R), we have:
(q)

(i) For every odd q ≥ 3, ur = 0 for all r and hence GM2 (|ψ⟩) = 0 identically (in particular,
(3)
(5)
GM2 = 0 and GM2 (b) = 0).
(2m)

(ii) For every even q = 2m ≥ 4, ur = (−1)r−1 u1 for all 1 ≤ r ≤ m, and hence GM2 (|ψ⟩) =
P
r−1 S (2) [2m − r : r] (in particular, GM(4) (a) =
u1 I2m−1,2 (|ψ⟩), where I2m−1,2 := m
r=1 (−1)
2
2
1
( 12
− a)I3,2 ).
(|τ |)

(q)

(q)

Proof. Applying (12) to every multi-entropy term S2 (τ ) in GM2 expresses GM2 in the
P⌊q/2⌋
(2)
bipartite basis r=1 ur S2 [q − r : r] with state-independent coefficients ur ∈ R. Evaluate this
expression on any (q − 1)-party pure stabilizer state with party q as an unentangled spectator,
P
(2)
|ϕ⟩1...q−1 ⊗ |0⟩q . Set L′ := q − 1, K := ⌊L′ /2⌋, and Ek (|ϕ⟩) := X⊂[L′ ], |X|=k S2 (X) (E0 := 0).
(2)

(2)

Because S2 (Z ∪ {q}) = S2 (Z) for every Z ⊆ [L′ ], each bipartite shape sum restricts as
(2)
S2 [q − r : r] = Er + Er−1 for 1 ≤ r < q/2, while for even q = 2m the balanced shape satisfies
(2)
S2 [m : m] = Em−1 (every unordered {m, m} cut uniquely places q in one half, leaving an
(q)
(m − 1)-subset of [2m − 1]). Thus spectator vanishing GM2 (|ϕ⟩ ⊗ |0⟩q ) = 0 reads:
m−1
X

(uk + uk+1 )Ek (|ϕ⟩) + um Em (|ϕ⟩) = 0

(q = 2m + 1 odd),

k=1
m−2
X

(uk + uk+1 )Ek (|ϕ⟩) + (um−1 + um )Em−1 (|ϕ⟩) = 0

(q = 2m even).

k=1

The functionals E1 , . . . , EK are linearly independent already on the L′ -party GHZ stabilizer
′
(2)
states |GHZs ⟩ ⊗ |0⟩⊗(L −s) (s = L′ − t, 0 ≤ t ≤ K): a k-subset X ⊂ [L′ ] has S2 (X) = 1
t
unless X ∩ [s] = ∅ ( kt subsets) or [s] ⊆ X ( k−s
subsets, which vanishes whenever s > k).

Consequently, for t = 1, . . . , K, the differences Ek (|GHZL′ ⟩) − Ek (|GHZL′ −t ⟩) equal kt (except
at t = k = m for odd q = 2m + 1, where it equals m
m + 1 = 2), forming a nonsingular
lower-triangular K × K matrix with positive diagonal entries. Therefore every coefficient of Ek
must vanish: for odd q = 2m + 1, um = 0 and uk + uk+1 = 0 force u1 = · · · = um = 0; for even
q = 2m, uk + uk+1 = 0 (1 ≤ k ≤ m − 1) forces ur = (−1)r−1 u1 .
8


4

Universal Positivity and Exact Collapse in the Semisimple
Regime (p ∤ n)

We now resolve the entire semisimple regime p ∤ n for all primes p ≥ 2, all q ≥ 2, and all
n ≥ 2. By local Clifford equivalence (9), it suffices to consider an arbitrary weighted graph
×N and party assignment
state |G⟩ with symmetric zero-diagonal adjacency matrix A ∈ FN
p
P : {1, . . . , N } → {1, . . . , q}.
Lemma 1 (Alternating commutator identity and strictly even character rank). Let p ≥ 2 be
prime, n ≥ 2 satisfy p ∤ n, and let Fpm be a finite extension of Fp containing a primitive n-th
root of unity ζ. For every replica
character χ = (ω1 , . . . , ωq−1 ) ∈ Zq−1
(setting ωq := 0), let
n
ωP (1)
ωP (N ) 
Dχ := diag ζ
,...,ζ
∈ GLN (Fpm ). Then:
N
(i) Viewed as a linear operator on FM
pm , the Γ-translation-invariant replica bilinear matrix
T
B = BΦ − T BΦ T in (11) is similar via the discrete Fourier transform F ⊗ IN to the
L
b
block-diagonal operator χ∈Zq−1
B(χ)
with N × N blocks
n

b
B(χ)
= A − Dχ−1 ADχ ,

ωP (w) −ωP (u)
b
B(χ)
.
u,w = Auw 1 − ζ


(19)

(ii) Left-multiplying by the invertible matrix Dχ yields the commutator
b
Dχ B(χ)
= Dχ A − ADχ = [Dχ , A],

(20)

which is skew-symmetric with identically zero diagonal in every characteristic (including
p = 2).
b
(iii) Consequently, the rank rχ := rankFpm (B(χ))
= rankFpm ([Dχ , A]) is even for every χ ∈ Zq−1
n ,
P
and rankFp (B) = χ∈Zq−1
r
.
χ
n

Proof. Since p ∤ n, n is invertible in Fpm and the discrete Fourier transform Fχ,r = ζ −χ·r on
Γ = Zq−1
is invertible (F −1 = M −1 F † with M = nq−1 ∈ F×
n
p ). Acting on a Fourier mode
P
−χ·r
(r)
x̂(χ) = r∈Γ ζ
x , the party-k shift πk acts as multiplication by ζ ωk (with ωq = 0 for
πq = id), so T acts on x̂(χ) by Dχ and T T = T −1 acts by Dχ−1 . Conjugating the linear operator
L
b
b
B = BΦ − T T BΦ T by F ⊗ IN gives χ∈Zq−1
with B(χ)
= A − Dχ−1 ADχ , proving (i). (As a
B(χ)
n

b
bilinear form, Fourier congruence pairs x̂(−χ) with ŷ(χ) via B(x, y) = M −1 χ x̂(−χ)T B(χ)ŷ(χ),
which we use in Theorem 2(a).)
For (ii), [Dχ , A]u,w = Auw (ζ ωP (u) − ζ ωP (w) ) satisfies [Dχ , A]u,u = 0 and (since Awu = Auw )
[Dχ , A]w,u = −[Dχ , A]u,w in every characteristic p ≥ 2. Every alternating (skew-symmetric,
zero-diagonal) matrix over any field has even rank [16, Ch. XV]; since Dχ is invertible, rχ =
b
rankFpm (B(χ))
= rankFpm ([Dχ , A]) ∈ 2Z≥0 . Because matrix rank is invariant under field
P
extension Fp ,→ Fpm , rankFp (B) = rankFpm (B) = χ rχ .
P

Lemma 2 (Odd-order kernel vanishing for p = 2, odd n). Let p = 2 and let n ≥ 3 be odd. For
every qubit graph state |G⟩ and every q ≥ 2, the replica quadratic form Qtot in (10) vanishes
identically on kerF2 (B).
Proof. For any u, w ∈ kerF2 (B), Qtot (u + w) = Qtot (u) + Qtot (w) + uT Bw = Qtot (u) + Qtot (w)
(mod 2), so Qtot restricts to an additive Γ-invariant functional on kerF2 (B). Because n is odd,
|Γ| = nq−1 ≡ 1 (mod 2). Hence for every v ∈ kerF2 (B),
Qtot (v) ≡ |Γ| Qtot (v) =

X

X

Qtot (γ · v) = Qtot

γ∈Γ

γ·v


(mod 2).

γ∈Γ

The averaged vector v̄ := γ∈Γ γ · v is Γ-invariant (independent of the replica coordinate r ∈ Γ),
so T v̄ = v̄. Therefore Qtot (v̄) = Φ(v̄) − Φ(T v̄) = 0 (mod 2).
P

9


(k)

Lemma 3 (Sector coarsening and partition-lattice Möbius inversion). Suppose Sn (τ ) obeys a
character-sum representation
Sn(|τ |) (τ ) =

1
(n − 1)n|τ |−2

f (χ)

X

(21)

χ∈Zq−1
n : τ ⪯Π(χ)

for every set partition τ of {1, . . . , q} with |τ | ≥ 2, where Π(χ) is the equal-phase partition of
{1, . . . , q} defined by i ∼ j ⇐⇒ ωi = ωj (ωq := 0) and f (χ) ∈ R satisfies f (0) = 0. Then
whenever 2 ≤ n < q:
(q)

(i) Setting B(σ) := χ:Π(χ)=σ f (χ) (with B(σ) = 0 for |σ| > n or |σ| = 1), Sn admits the
exact state-independent, prime-independent reduction onto ≤ n-party multi-entropies
P

!

Sn(q) =

µPq (σ, τ ) n|τ |−q Sn(|τ |) (τ ),

X

X

2≤|τ |≤n

σ⪯τ
2≤|σ|≤n

(22)

where µPq is the Möbius function of the set-partition lattice Pq (ordered by refinement
σ ⪯ τ ).
(q)

(q−1)

1
(ii) When n = q−1, all (q−1)-party terms cancel identically in Sq−1 − q−1
Sq−1 [2 : 1q−2 ]. Conse(q)

(q)

(|λ|)

quently, every permutation-symmetric genuine multi-entropy GMq−1 = Sq−1 + λ cλ Sq−1 [λ]
1
(summed over 2 ≤ |λ| ≤ q − 1) whose spectator vanishing forces c[2:1q−2 ] = − q−1
collapses to
a state-independent rational linear combination of multi-entropies on at most q − 2 parties.
P

Proof. By (21), for every partition σ ∈ Pq with 2 ≤ |σ| ≤ n,
g(σ) := (n − 1)n|σ|−2 Sn(|σ|) (σ) =

B(τ ),

X
τ ⪰σ, 2≤|τ |≤n

since |Π(χ)| ≤ n for every χ ∈ Zq−1
by the pigeonhole principle, and B({1, . . . , q}) = f (0) = 0.
n
Because the subposet {2 ≤ |σ| ≤ n} is order-convex in Pq , inverting this upper-triangular
P
relation yields B(σ) = τ ⪰σ, |τ |≥2 µPq (σ, τ ) g(τ ) for every 2 ≤ |σ| ≤ n. Summing over all σ with
2 ≤ |σ| ≤ n and dividing by (n − 1)nq−2 gives (22).
For (ii), when n = q − 1, each (q − 1)-block partition τ has shape [2 : 1q−2 ] and is a minimal
1
element among {2 ≤ |σ| ≤ q−1}, so its coefficient in (22) is µPq (τ, τ ) (q−1)−1 = q−1
. Subtracting
(q−1)
1
q−2 ] cancels every (q−1)-party term identically, leaving only |τ | ≤ q−2. (Under the
q−1 Sq−1 [2 : 1
(q−1)
standard genuine-multi-entropy normalization where Sq−1 is not identically a linear combination

of ≤ (q − 2)-party entropies on general (q − 1)-party pure states, evaluating on any spectator state
(q)
(q−1)
|ϕ⟩1...q−1 ⊗ |0⟩q yields Sq−1 = Sq−1 (|ϕ⟩), while the q − 1 partitions of shape [2 : 1q−2 ] merging
(q−1)

party q with one of {1, . . . , q − 1} each yield Sq−1 (|ϕ⟩) and all remaining mergers reduce to
1
≤ (q − 2)-party entropies of |ϕ⟩, forcing 1 + (q − 1)c[2:1q−2 ] = 0, i.e., c[2:1q−2 ] = − q−1
.)
Theorem 2 (Universal positivity and exact low-index collapse for p ∤ n). Let p ≥ 2 be any
prime, q ≥ 2, n ≥ 2 satisfy p ∤ n, and let |ψ⟩ be any pure q-party p-dit stabilizer state locally
×N .
Clifford equivalent to a weighted graph state |G⟩ with adjacency matrix A ∈ FN
p
(a) (Strict positivity and exact character-rank formula) Over a splitting field Fpm
containing a primitive n-th root of unity ζ,
Zn(q) (|ψ⟩) = +p
Sn(q) (|ψ⟩) =

− 12

P

q−1 rankFpm ([Dχ ,A])
χ∈Zn

1
2(n − 1)nq−2
10

X
χ∈Zq−1
n

> 0,

rankFpm [Dχ , A] .


(23)


(q)

(b) (Exact universal low-index collapse) Whenever 2 ≤ n < q and p ∤ n, Sn (|ψ⟩)
obeys the exact partition-Möbius reduction (22) onto at most n parties, and every collapse
identity whose derivation uses only the sector-coarsening law (21) (including the Gaussian
low-index collapse identities of [11] to at most min(n, q − 2) parties) holds with identical
state-independent rational coefficients. Consequently, every pure qubit stabilizer state (p = 2)
at every odd n < q obeys (4) at (q = 4, n = 3) and (6) at (q = 5, n = 3), proving the
Akella–Iizuka–Miyata conjecture [8] across the entire semisimple regime p ∤ n.
N into a
Proof. Part (a). Because p ∤ |Γ| = nq−1 , Maschke’s theorem decomposes V := FM
p
Qtot -orthogonal direct sum of Fp [Γ]-isotypic components indexed by Frobenius orbits O ⊂ Zq−1
n
(under the additive action χ 7→ pχ), paired with their contragredient orbits −O:

V = Vtriv ⊕

(VO ⊕ V−O ) ⊕

M

M

VO ⊕

O=−O, χ̸=−χ

{O,−O}, O̸=−O

M

Vχ .

χ=−χ̸=0

Hence the quadratic Gauss sum (10) factorizes over these Qtot -orthogonal summands, and we
evaluate each type explicitly:
1. Trivial character (χ = 0): On Vtriv , every vector is replica-constant (T v = v), so Qtot |Vtriv ≡ 0,
r0 = 0, and the sum over Vtriv equals +pN .
̸ −O): Writing d := |O|, the bilinear form B pairs VO
2. Non-self-conjugate orbit pair (O =
and V−O non-degenerately modulo their radicals while B|VO ≡ 0 and B|V−O ≡ 0 (since
χ + χ′ ̸= 0 for all χ, χ′ ∈ O). Hence Qtot |VO ≡ 0: for odd p this follows immediately from
Qtot (v) = 2−1 B(v, v) = 0; for p = 2 (odd |Γ|), B|VO ≡ 0 implies that Qtot restricts to an
P
additive Γ-invariant functional on VO , and because γ∈Γ γ ·v = 0 on every nontrivial isotypic
P
component VO , we obtain Qtot (v) ≡ |Γ|Qtot (v) = Qtot ( γ∈Γ γ · v) = Qtot (0) = 0 (mod 2)
(and identically on V−O ). Thus the non-degenerate quotient splits into drχ hyperbolic
planes over Fp , each contributing Gauss sum +p, while the radical contributes pdim ker (by
Lemma 2 for p = 2, and automatically for odd
P p since Qtot has no linear term). Total
contribution: +p2dN −drχ = +p

dimFp (VO ⊕V−O )− 21

r
χ∈O∪(−O) χ

.

3. Self-conjugate Frobenius orbit (O = −O with χ ̸= −χ): Here −χ = pk χ for a minimal
k ≥ 1, so |O| = 2k is even and E := Fp2k is a separable quadratic extension of K := Fpk
k
with Frobenius involution z̄ := z p . Under Fourier isomorphism VO ∼
= E N , the matrix
−1
†
−1
b
b
b
B(χ) = A − Dχ ADχ is E/K-Hermitian (B(χ) = B(χ), since ζ = ζ ) with zero diagonal
P
b ′ )ŷ(χ′ ); on the orbit O
and rank rχ . By Parseval’s identity, B(x, y) = M −1 χ′ x̂(−χ′ )T B(χ
P
j
p = 2 Tr
b
of size 2k, h(x̂) := x̂† B(χ)x̂
lies in K, so 2k−1
K/Fp (h(x̂)). Multiplying by
j=0 h(x̂)
−1
−1
2 in Qtot (x) = 2 B(x, x) cancels the factor of 2 for odd p and gives the unified formula
b
QO (x̂) = TrK/Fp M −1 x̂† B(χ)x̂


(∀x̂ ∈ E N , every prime p ≥ 2),

b
where for p = 2, M = nq−1 ≡ 1 (mod 2) gives M −1 = 1, and QO equals TrK/F2 (x̂† B(χ)x̂)
b
because both quadratic forms share the exact same polarization TrE/F2 (x̂† B(χ)ŷ)
and
vanish identically on all spanning lines Eeu . Over E/K in every characteristic p ≥ 2,
any nonzero Hermitian matrix H = H † attains a nonzero value v † Hv ∈ K × : if Huu ̸= 0
for some u, take v = eu ; if all diagonal entries vanish and Huw =
̸ 0, surjectivity of the
−1 z e
trace TrE/K : E → K provides z ∈ E with TrE/K (z) ̸= 0, and setting v = eu + Huw
w
gives v † Hv = TrE/K (z) ∈ K × . By surjectivity of the finite-field norm NE/K : E × → K × ,
×
⊥
rescaling v absorbs both v † Hv and M −1 ∈ F×
p ⊆ K , so induction on Ev ⊕ (Ev)
k

b
diagonalizes M −1 B(χ)
to diag(Irχ , 0) over E. Each diagonal unit yj yj = yjp +1 has singlek

variable Gauss sum

P
TrK/Fp (y p +1 )
TrK/Fp (t)
= 1 + (pk + 1) t∈K × ωp
= −pk , while
y∈F 2k ωp

P

p

11


b
b
on the radical ker B(χ)
the form QO (x̂) = TrK/Fp (M −1 x̂† B(χ)x̂)
vanishes identically,
r
2k(N
−r
)
k
krχ > 0, giving
χ
χ
contributing +p
. Because rχ is even
P by Lemma 1(iii), (−p ) = +p

total factor +p2kN −krχ = +p

dimFp (VO )− 12

r
χ∈O χ

.

4. Real nontrivial character (χ = −χ =
̸ 0): This occurs only when p is odd and n is
even, with ωk ∈ {0, n/2}, so Dχ = diag(+IX , −IX c ) for a bipartition {X, X c }. Then
0

b
B(χ)
= 2 AT

X,X c

AX,X c 
is bipartite over Fp , so Qtot |Vχ splits into 12 rχ = rankFp (AX,X c )
0
1

hyperbolic planes over Fp , contributing +pN − 2 rχ .
Multiplying all positive factors together and dividing by pM N proves (23).
Part (b). Fix a weighted graph state |G⟩ and party assignment P . For any set partition τ
of {1, . . . , q} into k := |τ | ≥ 2 blocks, merging parties within each block restricts the replica
characters χ ∈ Zq−1
to the subgroup of characters constant on every block of τ , i.e., those
n
satisfying τ ⪯ Π(χ); for every such χ, all parties merged into the same block of τ already
carry the same phase in Dχ , so Dχ and hence f (χ) := 12 rankFpm ([Dχ , A]) remain identically
unchanged under coarsening by τ . Applying (23) to every merged state therefore verifies (21)
with f (0) = 0. Lemma 3 immediately yields (22) and (q − 1)-party cancellation at n = q − 1.
Because the bosonic Gaussian Fourier determinant sum [11, Eq. (17)] satisfies the identical
sector-coarsening law (21) (with f (χ) = 12 log(det H(χ)/ det R)), every collapse identity derivable
from (21) (including (4) and (6)) holds with the exact same rational coefficients for every prime-p
stabilizer state with p ∤ n.

5

Exact Modular Defect of |Ψ4 ⟩ and Minimal Six-Qubit Refutation at (p = 2, q = 5, n = 4)

We now turn to the modular regime p | n (n ≥ 3), where Maschke’s theorem fails because xn − 1
has repeated roots over Fp . The central object is the six-qudit unit-weight linear cluster state
|P6 ⟩(p) := p−3

X

ωpx0 x1 +x1 x2 +x2 x3 +x3 x4 +x4 x5 |x0 , x1 , x2 , x3 , x4 , x5 ⟩,

(24)

x0 ,...,x5 ∈Fp

a path graph of 5 edges (0–1–2–3–4–5). We equip |P6 ⟩(p) with two nested party partitions:
• the four-party core |Ψ4 ⟩(p) : A0 = {0, 5}, A1 = {1, 4}, A2 = {2}, A3 = {3};
• the five-party witness |Φ5 ⟩(p) : A = {0, 5}, B = {1}, C = {2}, D = {3}, E = {4} (so merging
(B, E) in |Φ5 ⟩(p) produces |Ψ4 ⟩(p) ).
Theorem 3 (Modular rank defect of |Ψ4 ⟩ and minimal six-qubit refutation).
(a) (Exact modular defect for p ≥ 2 and n ≥ 2) For every prime p ≥ 2 and integer n ≥ 2,
the replica bilinear matrix BΨ4 of the four-party six-qudit state |Ψ4 ⟩(p) has exact half-rank
1
rankFp (BΨ4 ) = 3n3 − 2n2 − n − 1p|n (n − 1)(n − 2),
2

(25)

which produces the modular entropy jump
∆Sn(4) |Ψ4 ⟩(p) := Sn(4) |Ψ4 ⟩(p) − Sn(4) |Ψ4 ⟩(semi) = −1p|n


n−2
.
n2

(26)

In particular, the modular jump vanishes identically at n = 2 and is strictly negative for
every n ≥ 3 with p | n.
12


(b) (Exhaustive five-qubit stability and minimal six-qubit refutation at (p = 2, q =
5, n = 4))
(i) Every pure five-qubit stabilizer state (one qubit per party; exhaustively verified over all 34
isomorphism classes of five-qubit graph states, covering all 1,024 labeled five-qubit graphs
by S5 permutation symmetry, with Gauss sign +1 certified across all 34 × 51 = 1,734
merged 5-, 4-, 3-, and 2-party partitions) satisfies the exact five-party collapse identity
(5,4)
∆Gauss = 0.
(ii) At the sharp minimal qubit count N = 6, the linear cluster state |Φ5 ⟩(2) has positive
(5)
replica partition function Z4 (|Φ5 ⟩(2) ) = +2−606 > 0 (Arf = 0, Qtot |ker ≡ 0), agrees
with its semisimple value on 50 of the 51 party partitions, differs by − 18 solely on
the single four-party merger (B, E) 7→ |Ψ4 ⟩(2) , and strictly refutes five-party Gaussian
collapse for every b ∈ R:


(5)

GM4 (b) − b +


1
3
(5)
(5,4)
∂b GM4 = ∆Gauss |Φ5 ⟩(2) = + log 2 ̸= 0.
32
32

(27)

(iii) (Impossibility of any affine or linear collapse formula over R) Across the five
qubit graph states {|GHZ3 ⟩, |GHZ5 ⟩, |P5 ⟩, |C5 ⟩, |Φ5 ⟩(2) } (rows 2–6 of Table 2, which to25
gether with |Bell5 ⟩ form a nonsingular 6 × 6 matrix M of determinant det M = 512
̸= 0),
5
T
the integer dual vector w = (0, −10, 3, −5, 2, 5) satisfies w M = ( 32 , 0, 0, 0, 0, 0). Together with |0⟩⊗5 and S5 -symmetrization, no state-independent affine or linear combination over R of two-, three-, and four-party multi-entropies (symmetric or asymmetric)
(5)
(5)
can reproduce S4 or GM4 (b) across pure qubit stabilizer states.
Proof. Part (a). Label the n3 replicas by r = (r1 , r2 , r3 ) ∈ Z3n , with translation operators
(τk f )(r) := f (r + ek ) (k = 1, 2, 3) and party shifts πA0 = id, πA1 = τ1 , πA2 = τ2 , and πA3 = τ3 .
Because the graph P6 is bipartite with bipartition {0, 2, 4} ⊔ {1, 3, 5}, the 6n3 × 6n3 replica
bilinear matrix BΨ4 has the block-off-diagonal form K0T K0 , where K maps (x1 , x3 , x5 ) to
(x0 , x2 , x4 ), so 12 rankFp (BΨ4 ) = rankFp (K). We reduce K in three elementary steps:
1. Leaf elimination of x0 , x5 ∈ A0 : Variable x0 couples only to x1 via (1 − τ1 )x1 , and x5
Z3
couples only to x4 via (1 − τ1 )x4 . Since rankFp (1 − τ1 ) = n3 − n2 on Fp n for every prime p,
eliminating these two blocks contributes 2(n3 −n2 ) to rankFp (K) and restricts x1 = x1 (r2 , r3 )
and x4 = x4 (r2 , r3 ) to be independent of r1 .
2. Elimination of x1 , x4 ∈ A1 : On r1 -independent functions
x1 (r2 , r3 ), the edge (1, 2) couples

P
P
x1 to x2 via r2 ,r3 x1 (r2 , r3 )(1 − τ2 ) r1 x2 (r1 , r2 , r3 ) . Similarly, the edge (3, 4) couples

P
x4 (r2 , r3 ) to x3 via (1 − τ3 ) r1 x3 (r1 , r2 , r3 ) . Each operator has exact rank n2 − n over
every Fp , contributing 2(n2 − n) to rankFp (K) and constraining (x2 , x3 ) to the subspaces
n

3

U2 := x2 ∈ FZp n :

X

o

x2 (r1 , r2 , r3 ) = f (r3 ) ,

r1 ∈Zn

U3 :=

n

3
x3 ∈ FZp n :

X

o

x3 (r1 , r2 , r3 ) = g(r2 ) ,

r1 ∈Zn

each of dimension dimFp U2 = dimFp U3 = n3 − n2 + n.
3. Exact rank of the remaining edge (2, 3) on U2 × U3 : The final edge induces the bilinear
P
−1
pairing ⟨x2 , Dx3 ⟩ :=
r∈Z3n x2 (r)(Dx3 )(r) where D := 1 − τ2 τ3 . Its right kernel is
Z3

K3 := U3 ∩ D−1 (U2⊥ ). By definition of U2 , its orthogonal complement in Fp n is the
(n2 − n)-dimensional space of r1 -independent functions with zero r2 -sum:
n

2

U2⊥ = α(r2 , r3 ) ∈ FZp n :

X
r2 ∈Zn

13

o

α(r2 , r3 ) = 0 ∀r3 ∈ Zn .


An element α ∈ U2⊥ lies in im(D) if and only if α also sums to zero along every cyclic
diagonal r2 + r3 ≡ s (mod n). Define
n

2

W := α ∈ FZp n :

X

α(r2 , r3 ) = 0 ∀r3 ,

r2

X

o

α(r2 , r3 ) = 0 ∀s .

r2 +r3 ≡s

The 2n linear equations defining W obey exactly one dependency over every field Fp (both
P
totals equal r2 ,r3 α(r2 , r3 ); any dual relation cr3 +dr2 +r3 = 0 for all r2 , r3 forces cr3 constant
and ds = −c), so dimFp W = n2 − (2n − 1) = (n − 1)2 .
Next, for any x3 ∈ U3 solving Dx3 = α ∈ W , summing both sides over r1 ∈ Zn (using
P
P
D ◦ r1 = r1 ◦D and r1 -independence of α) yields the single master equation
g(r2 ) − g(r2 − 1) = n · α(r2 , r3 )

(mod p).

(28)

The homogeneous kernel ker(D) ∩ U3 consists of functions x3 (r1 , r2 , r3 ) = h(r1 , r2 + r3 )
P
whose r1 -sum r1 h(r1 , s) is independent of s (a single constant), so dimFp (ker(D) ∩ U3 ) =
n2 − (n − 1) = n2 − n + 1 for every prime p.
−1
• If p ∤ n, then n ∈ F×
p is invertible, so (28) forces α(r2 , r3 ) = n (g(r2 ) − g(r2 − 1))
to be independent of r3 . Conversely, every r3 -independent α(r2 ) ∈ W (a subspace of
P
dimension n − 1, characterized by r2 α(r2 ) = 0) is realized by choosing y : Zn → Fp
with y(r2 ) − y(r2 − 1) = α(r2 ) and setting x3 (r1 , r2 , r3 ) := y(r2 ), which obeys Dx3 =
P
y(r2 ) − y(r2 − 1) = α(r2 ) and r1 x3 = n y(r2 ) =: g(r2 ), hence x3 ∈ U3 . Therefore
dimFp K3 = (n2 − n + 1) + (n − 1) = n2 , and rankFp (D|U2 ×U3 ) = (n3 − n2 + n) − n2 =
n(n − 1)2 .

• If p | n, then n ≡ 0 (mod p), so (28) imposes no constraint on α ∈ W . Indeed, for
(0)
(0)
every α ∈ W , pick any solution x3 (r2 , r3 ) to Dx3 = α on Z2n and set x3 (r1 , r2 , r3 ) :=
P
(0)
(0)
x3 (r2 , r3 ) independent of r1 ; since p | n, r1 ∈Zn x3 = n x3 ≡ 0 (mod p), so x3 ∈ U3
2
automatically. Thus all (n − 1) dimensions of W survive, giving dimFp K3 = (n2 − n +
1) + (n − 1)2 = n2 + (n − 1)(n − 2) and rankFp (D|U2 ×U3 ) = n(n − 1)2 − (n − 1)(n − 2) =
(n − 1)(n2 − 2n + 2).
Adding 2(n3 − n2 ) + 2(n2 − n) to rankFp (D|U2 ×U3 ) gives (25); dividing by (n − 1)n2 gives (26).

(Because BΨ4 is bipartite of block-off-diagonal form K0T K0 , every non-degenerate pair is
(4)

hyperbolic and Qtot |ker ≡ 0, so Zn (|Ψ4 ⟩(p) ) = +p− rankFp (K) > 0 unconditionally for every prime
p and every n ≥ 2.)
Part (b). For (i), every five-qubit pure stabilizer state is locally Clifford equivalent to one of
the 1,024 labeled five-qubit graph states, which fall into 34 graph isomorphism classes (and 4
connected local-complementation orbits [13]). Exhaustive exact verification over all 34 classes
in scripts/verify_zero_float.py certifies both Gauss sign +1 across every single one of
the 34 × 51 = 1,734 merged 5-, 4-, 3-, and 2-party partitions (via symplectic Gram–Schmidt
(5,4)
reduction, with zero exceptions) and ∆Gauss = 0 identically.
For (ii), exhaustive comparison of all 51 nontrivial party partitions of |Φ5 ⟩(2) against their
semisimple (F5 ) character sums in scripts/verify_zero_float.py certifies that 50 of the 51
partitions agree identically with their semisimple values, while the sole differing partition is
the four-party merger (B, E) = {{0}, {1, 4}, {2}, {3}}. This merger produces |Ψ4 ⟩(2) , whose
(5,4)
modular jump
at n = 4 is − 4−2
= − 81 by (26). Substituting into (5) yields ∆Gauss (|Φ5 ⟩(2) ) =
42

1
1
0 − 14 − 18 = + 32
in base-2 logarithms (i.e., + 32
log 2). Symplectic Gram–Schmidt reduction
(5)

confirms Qtot |ker ≡ 0, Arf = 0, and Z4 (|Φ5 ⟩(2) ) = +2−606 > 0.
(5)
For (iii), suppose an arbitrary (not necessarily S5 -symmetric) real affine identity S4 =
P
(|τ |)
c0 + 2≤|τ |≤4 cτ S4 (τ ) (c0 , cτ ∈ R) held on all pure qubit stabilizer states. Evaluating on
14


|0⟩⊗5 forces c0 = 0. Averaging the identity over all 5! = 120 party permutations σ ∈ S5 (using
(5)
S5 -invariance of S4 and closure of qubit stabilizer states under party permutations) produces a
(5)
symmetric real linear relation S4 = c̄1 P2111 + c̄2 P311 + c̄3 P221 + c̄4 P41 + c̄5 P32 (c̄k ∈ R). Table 2
lists the exact rational vectors for the six named qubit graph states; taking the w-weighted
combination with w = (0, −10, 3, −5, 2, 5) (certified in Python and checked over Q from the hard5
coded integer matrix in SixQubitRefutation.lean) yields 32
= wT M (1, −c̄1 , . . . , −c̄5 )T = 0, a
contradiction.
Table 2: Exact base-2 rational five-party Rényi-4 entropy vectors at (p = 2, q = 5, n = 4)
25
for six named qubit graph states (det M = 512
, dual vector w = (0, −10, 3, −5, 2, 5) giving
5
T
w M = ( 32 , 0, 0, 0, 0, 0)).
S4

(5)

P2111

P311

P221

P41

P32

∆Gauss

1
5/4
85/64
157/64
165/64
101/32

9
47/4
105/8
183/8
195/8
115/4

7
39/4
25/2
37/2
20
45/2

12
33/2
75/4
127/4
135/4
40

2
3
5
5
5
6

6
9
10
18
20
22

0
0
0
0
0
+1/32

State (N qubits)
|Bell5 ⟩ (N = 5)
|GHZ3 ⟩ (N = 5)
|GHZ5 ⟩ (N = 5)
|P5 ⟩ (N = 5)
|C5 ⟩ (N = 5, [[5, 1, 3]])
|Φ5 ⟩(2) = |P6 ⟩ (N = 6)

6

(5,4)

Higher-Party Modular Refutation Family |Φq ⟩ and Same-Prime
Impossibility

Theorem 3(a) extends modular collapse failure beyond (p = 2, q = 5, n = 4) to odd primes and
higher party counts using unit-weight tree graph states. For q ≥ 5, define the (q + 1)-qudit
unit-weight tree graph state |Φq ⟩(p) by taking the six-vertex path 0–1–2–3–4–5 and attaching
m := q − 5 ≥ 0 leaves L1 , . . . , Lm to vertex 2, with q-party partition A0 = {0, 5}, A1 = {1},
A2 = {2}, A3 = {3}, A4 = {4}, and A4+j = {Lj } (1 ≤ j ≤ m). Similarly, for q ≥ 4, define
the (q + 2)-qudit tree state |Ψq ⟩(p) by attaching q − 4 leaves L1 , . . . , Lq−4 to vertex 2 of the
four-party core |Ψ4 ⟩(p) . Below, a subscript 6 on a k-party state (such as |GHZ4 ⟩6 , |C4 ⟩6 , |GHZ5 ⟩6 ,
|Link3 ⟩6 ) denotes padding with 6 − k unentangled single-qudit spectators to q = 6 parties, and
|Link3 ⟩ := C4 (1, 1, 1, 2) denotes the four-qutrit weighted four-cycle.
Theorem 4 (Modular collapse failure and same-prime affine impossibility across primes and
higher q).
(a) (Qutrit refutation and same-prime affine impossibility at (p = 3, q = 4, n = 3)) On
the four-party unit-weight six-qutrit state |Ψ4 ⟩(3) , all 13 two- and three-party mergers match
(4)
their semisimple values, while (26) gives ∆S3 = − 91 , yielding
(4)

GM3 (a) −

1


1
− a I3,3 = − log 3 ̸= 0
9
9

(∀a ∈ R).

Moreover, across the four unit-weight qutrit graph states |Bell4 ⟩(3) , |GHZ4 ⟩(3) , |C4 ⟩(3) , and
(4)
8
|Ψ4 ⟩(3) , the 4 × 4 matrix M4 of (S3 , T211 , U, V ) has exact determinant det M4 = 27
̸= 0,
and the integer dual vector w4 = (0, −1, 7, −4) satisfies w4T M4 = ( 49 , 0, 0, 0), ruling out any
state-independent affine or linear collapse formula over R for pure qutrit stabilizer states at
(q = 4, n = 3). Likewise, the four-qutrit weighted four-cycle C4 (1, 1, 1, p − 1) (reproducing the
(4,3)
(4,3)
link state of [9] and [11, Eq. (71)] at p = 3) has ∆Gauss = − 92 log 3 at p = 3 and ∆Gauss = 0
for every prime p ̸= 3 (by Theorem 2).
15


(b) (All-q leaf-scaling law and prime-independent ≤ 3-party mergers on |Ψq ⟩(p) ) For
every q ≥ 4, every prime p, and every n ≥ 2, the (q + 2)-qudit tree state |Ψq ⟩(p) obeys the
exact modular entropy jump
∆Sn(q) |Ψq ⟩(p) = −1p|n


n−2
,
nq−2

(29)

while every merger of |Ψq ⟩(p) into at most 3 parties has zero modular jump (prime(q)
independent replica rank). In particular, at (p = 3, n = 3), for every q ≥ 4, S3 (|Ψq ⟩(3) ) vi1
olates the semisimple Möbius reduction (22) to ≤ 3-party multi-entropies by − 3q−2
log 3 ̸= 0.
(c) (Six-party qubit anomaly and same-prime affine impossibility at (p = 2, q = 6, n =
4) and (p = 3, q = 6, n = 3))
(i) From Lemma 3 (22), the six-party n = 4 semisimple/Gaussian collapse residual for
(6)
(5)
K6 := S4 − 15 S4 [2 : 14 ] is explicitly
7 (4)
3 (4)
1 (5)
(6,4)
(6)
∆Gauss := S4 − S4 [2 : 14 ] + S4 [3 : 13 ] + S4 [22 : 12 ]
5
80
80
9 (3)
1 (3)
1 (3) 3
2
−
S4 [4 : 1 ] − S4 [3 : 2 : 1] −
S [2 ]
160
64
160 4
3 (2)
1 (2)
3 (2)
S4 [4 : 2] +
S [3 : 3].
+ S4 [5 : 1] +
64
320
160 4

(30)

On the seven-qubit six-party unit-weight tree state |Φ6 ⟩(2) at (p = 2, q = 6, n = 4),
among all 202 party partitions (k = 6, 5, 4, 3, 2) only two mergers carry a nonzero
modular jump relative to their semisimple (F5 ) values: the five-party merger (A1 , A4 )
1
(∆ = − 32
) and the four-party merger {(A1 , A4 ), (A2 , A5 )} (∆ = − 18 ). Evaluating (30)
gives

1 1 
3  1
1
(6,4)
∆Gauss |Φ6 ⟩(2) = − −
+
−
=+
log 2 ̸= 0
(31)
5
32
80
8
640
(6,4)

(6,4)

1
(while ∆Gauss (|C6 ⟩) = − 32
log 2 and ∆Gauss = 0 on |Bell6 ⟩, |GHZ4 ⟩6 , |C4 ⟩6 , |GHZ5 ⟩6 ,
and |GHZ6 ⟩).

(ii) No state-independent affine or linear combination over R of any ≤ 4-party multi(6)
(5)
entropies can reproduce the six-party genuine subtraction K6 := Sn − 51 Sn [2 : 14 ]
at either (p = 2, q = 6, n = 4) or (p = 3, q = 6, n = 3). Explicitly, against all eight
≤ 4-party shape sums ([3 : 13 ], [22 : 12 ], [4 : 12 ], [3 : 2 : 1], [23 ], [5 : 1], [4 : 2], [3 : 3]):
• at (p = 2, q = 6, n = 4), the six qubit graph states |GHZ4 ⟩6 , |C4 ⟩6 , |GHZ5 ⟩6 , |GHZ6 ⟩,
|C6 ⟩, and |Φ6 ⟩(2) with integer dual vector (20, −10, −28, 10, −5, 10) annihilate all
eight ≤ 4-party shape sums while evaluating to + 11
64 ̸= 0 on K6 ;
• at (p = 3, q = 6, n = 3), the eight qutrit graph states |GHZ3 ⟩6 , |GHZ4 ⟩6 , |GHZ5 ⟩6 ,
|GHZ6 ⟩, |C6 ⟩, |Link3 ⟩6 , |Φ6 ⟩(3) , and |Ψ6 ⟩(3) with integer dual vector (−724, −1626,
2124, −636, −60, 51, 756, −408) annihilate all eight ≤ 4-party shape sums while
evaluating to + 376
135 ̸= 0 on K6 .
(4)

Proof. Part (a). The modular jump ∆S3 (|Ψ4 ⟩(3) ) = − 91 follows from Theorem 3(a), and
prime-independence of all 13 two- and three-party mergers follows from Part (b) below (and
is explicitly verified against p = 7 in scripts/verify_zero_float.py). The exact base-3
(4)
rows of (S3 , T211 , U, V ) for |Bell4 ⟩(3) , |GHZ4 ⟩(3) , |C4 ⟩(3) , and |Ψ4 ⟩(3) are (1, 5, 2, 2), ( 13
9 , 8, 4, 3),
19 32
29 50
8
4
T
( 9 , 3 , 4, 5), and ( 9 , 3 , 6, 8), giving det M4 = 27 and w4 M4 = ( 9 , 0, 0, 0) for w4 = (0, −1, 7, −4);
combined with |0⟩⊗4 and S4 -symmetrization, this rules out any real affine/linear collapse formula
(checked over Q in SixQubitRefutation.lean). The p ̸= 3 vanishing of C4 (1, 1, 1, p − 1) is an
immediate instance of Theorem 2(b).
16


Part (b). On |Ψq ⟩(p) , each leaf Lj ∈ A3+j (1 ≤ j ≤ m :=
q − 4) attaches only to vertex

P
xLj (r) x2 (r) − x2 (r + e2 − e3+j ) . Eliminating the m leaf variables
2 ∈ A2 , contributing r∈Zq−1
n
sequentially imposes τ2 x2 = τ3+j x2 for j = 1, . . . , m with telescoping half-rank (nq−1 − nq−2 ) +
· · · + (n4 − n3 ) = nq−1 − n3 independent of p, forcing x2 (r) = x̃2 (r1 , R2 , r3 ) to depend on
(r2 , r4 , . . . , rq−1 ) solely through the combined coordinate R2 := r2 + r4 + · · · + rq−1 (mod n).
Next, eliminating x0 , x5 ∈ A0 contributes 2(nq−1 −nq−2 ) independently of p and restricts x1 , x4 to
P
be independent of r1 . On r1 -independent x1 , edge (1, 2) couples x1 to (1 − τR2 ) r1 x̃2 (r1 , R2 , r3 )
(rank n2 − n, independent of p), forcing x̃2 ∈ U2 on the single three-torus (r1 , R2 , r3 ). On
P
r1 -independent x4 , edge (3, 4) couples x4 to (1 − τ3 ) r1 x3 (rank nq−2 − nq−3 , independent of
P
p), restricting x3 to satisfy r1 x3 (r1 , r2 , r3 , r4 , . . . , rq−1 ) = g(r2 , r4 , . . . , rq−1 ). Finally, changing
coordinates from (r2 , r4 , . . . , rq−1 ) to (R2 , r4 , . . . , rq−1 ) (leaving r4 , . . . , rq−1 invariant under
τ2−1 τ3 , which shifts R2 7→ R2 − 1 and r3 7→ r3 + 1) and summing over (r4 , . . . , rq−1 ) ∈ Zm
n
expresses the final edge (2, 3) pairing directly as ⟨x̃2 , (1 − τR−1
τ )x̄3 ⟩ on Z3n , where
2 3
x̄3 (r1 , R2 , r3 ) :=

X


x3 r1 , R2 − r4 − · · · − rq−1 , r3 , r4 , . . . , rq−1 .

r4 ,...,rq−1 ∈Zn

Because r1 x̄3 (r1 , R2 , r3 ) = r4 ,...,rq−1 g(R2 − j rj , r4 , . . . , rq−1 ) =: ḡ(R2 ) depends solely on
R2 , and the map x3 7→ x̄3 is surjective onto U3 over every field Fp (realizing any x̄3 ∈ U3 on
the single slice r4 = · · · = rq−1 = 0 and zero elsewhere, with no division by n), the rank of the
final edge (2, 3) is identically rankFp (D|U2 ×U3 ). Hence the modular half-rank drop of |Ψq ⟩(p)
is identically −(n − 1)(n − 2) independent of q ≥ 4. Dividing by the q-party normalization
(n − 1)nq−2 proves (29).
We now prove rigorously that every merger τ of |Ψq ⟩(p) into |τ | ≤ 3 blocks has primeindependent replica half-rank rankFp (K) for all q ≥ 4, all primes p, and all n ≥ 2. First, observe
that every biadjacency submatrix M of a forest (tree) is totally unimodular: any cycle in the
bipartite graph of nonzero entries of a square submatrix M would yield a cycle in the forest,
so the bipartite graph of M is a forest and iterative Laplace expansion along degree-1 vertices
gives det M ∈ {−1, 0, +1}; hence rankFp (M ) is independent of p.
P

P

P

• Case |τ | = 2 (bipartition B0 ⊔ B1 ): With πB0 = id and πB1 = τ1 on Zn , an inter-block edge
(u, v) connecting an even-side vertex u ∈ {0, 2, 4} to an odd-side vertex v ∈ {1, 3, 5} carries
(1 − τ1 ) if u ∈ B0 , v ∈ B1 and (1 − τ1−1 ) = −τ1−1 (1 − τ1 ) if u ∈ B1 , v ∈ B0 . Applying the
invertible diagonal rescaling xu 7→ −τ1 xu on even-side vertices u ∈ {0, 2, 4} ∩ B1 (invertible
over Z, hence over every Fp ) converts every inter-block entry to (1−τ1 ), so K = (1−τ1 )⊗Kinter
has rank (n − 1) rankFp (Kinter ), which is prime-independent by total unimodularity of the
forest biadjacency matrix Kinter .
• Case |τ | = 3 (blocks B0 , B1 , B2 on Z2n , with πB0 = id, πB1 = τ1 , πB2 = τ2 ): First reduce all
leaves attached to vertex 2: any leaf in the same block B(2) as vertex 2 is an internal local
CZ gate (eliminated), and any two leaves Li , Lj in the same block B ̸= B(2) share identical
shifts πB on vertex 2, so replacing xLi 7→ xLi + xLj decouples Lj . Thus at most one leaf
remains in each of the two blocks ̸= B(2). There are three exhaustive subcases according to
how many blocks the four core parties {A0 , A1 , A2 , A3 } occupy:
(a) Core occupies 1 block; the other two blocks hold only leaves L1 , L2 : By S3 symmetry,
place the entire core {0, . . . , 5} in B0 (id), L1 ∈ B1 (τ1 ), and L2 ∈ B2 (τ2 ). Every core
edge is an internal CZ gate inside B0 . Eliminating xL1 via (1 − τ1 )x2 (rank n2 − n)
restricts x2 = x̃2 (r2 ), and eliminating xL2 via (1 − τ2 )x̃2 (r2 ) contributes rank n − 1 over
every Fp (total half-rank n2 − 1, prime-independent).
(b) Core occupies 2 blocks; the third block holds only a leaf L: By S3 block-relabeling
symmetry, place vertex 2 in B0 (id), the other core block in B1 (τ1 ), and leaf L in B2
(τ2 ). Eliminating xL via (1 − τ2 )x2 (rank n2 − n) restricts x2 (r1 , r2 ) = x̃2 (r1 ) to be
17


independent of r2 . If a second leaf L′ resides in B1 , eliminating xL′ via (1−τ1 )x̃2 (r1 ) (rank
n − 1) forces x̃2 constant, decoupling vertex 2 from all core edges and leaving a 2-block
forest (prime-independent by Case |τ | = 2). Otherwise, apply first the invertible rescaling
xu 7→ −τ1 xu on even-side vertices u ∈ {0, 4} ∩ B1 (leaving vertex 2 ∈ B0 untouched)
so every remaining inter-block edge carries (1 − τ1 ), and then apply the unimodular
GLn (Z) contragredient change of basis along the r2 -coordinate to all non-vertex-2 core
variables: let S ∈ GLn (Z) have row 0 equal to (1, 1, . . . , 1) and rows 1, . . . , n − 1 equal to
e1 , . . . , en−1 (det S = +1 over Z, hence invertible over every Fp , including p | n). Setting
yv := (In ⊗S)xv for v ∈ {1, 3, 5} and zu := (In ⊗(S −1 )T )xu for u ∈ {0, 4} leaves every nonvertex-2 edge diagonal across j ∈ {0, . . . , n−1} (zuT ((1−τ1 )⊗In )yv = xTu ((1−τ1 )⊗In )xv ),
P
while x̃2 (r1 ) couples exclusively to slice j = 0 via r1 x̃2 (r1 )(1 − τ1 )yv (r1 , 0). Hence
K block-diagonalizes over every Fp into slice j = 0 (rank (n − 1) rankFp (Kcore )) plus
n − 1 copies of slices j = 1, . . . , n − 1 (total rank (n − 1)2 rankFp (Kcore\{2} )), both
prime-independent by total unimodularity.
(c) Core occupies all 3 blocks (exactly one of the 42 = 6 core pairs merged): If leaves reside
in both blocks ̸= B(2), eliminating them forces x2 to be constant on all of Z2n , decoupling
vertex 2 completely and leaving two disjoint components {0, 1} (one edge, carrying 0
or 1 − σ of rank n2 − n) and 3–4–5 (two edges: if either edge is internal, at most one
inter-block edge remains; if all three vertices lie in distinct blocks, eliminating leaf x5
via (1 − σ1 )x4 of rank n2 − n restricts x4 to ker(1 − σ1 ), whereupon edge (3, 4) acts via
P
(1 − σ2 ) orbit x3 of rank n − 1 over every Fp ). It therefore suffices to check all 6 core
mergers with 0 or 1 leaf L on vertex 2:


1. (A2 , A3 ) (B0 = {0, 5}, B1 = {1, 4}, B2 = {2, 3}): Edge (2, 3) is an internal CZ gate,
splitting the graph into 3–4–5 (eliminating x5 restricts x4 = x̃4 (r2 ), then (3, 4) has
rank n − 1) and 0–1–2 (+ optional leaf L): with no leaf it mirrors 3–4–5; with
L ∈ B0 (x2 = x̃2 (r1 )) or L ∈ B1 (τ1−1 τ2 x2 = x2 ), the (1, 2) pairing with x̃1 (r2 )
vanishes identically over every Fp .
2. (A0 , A1 ) (B0 = {0, 1, 4, 5}, B1 = {2}, B2 = {3}): Internal CZ gates (0, 1), (4, 5)
leave the length-3 path 1–2–3–4. Eliminating x1 , x4 ∈ B0 (rank 2(n2 − n)) restricts
x2 = x̃2 (r2 ) and x3 = x̃3 (r1 ) (an optional leaf L ∈ B0 is redundant; L ∈ B2
forces x̃2 constant with rank n − 1). The remaining middle edge (2, 3) pairs
P
P
r1 ,r2 x̃2 (r2 ) x̃3 (r1 ) − x̃3 (r1 − 1) = ( r2 x̃2 ) · 0 ≡ 0 identically over every Fp .
3. (A1 , A2 ) (B0 = {0, 5}, B1 = {1, 2, 4}, B2 = {3}): Internal CZ gate (1, 2) leaves
isolated edge (0, 1) (rank n2 −n) and the length-3 path 2–3–4–5. Eliminating x5 ∈ B0
(rank n2 − n) restricts x4 = x̃4 (r2 ), and eliminating x̃4 via (3, 4) (rank n − 1) restricts
Z2 P
x3 to U3′ := {x3 ∈ Fp n : r1 x3 (r1 , r2 ) = const} (dim U3′ = n2 − n + 1). Edge (2, 3)
pairs x2 with (1 − τ1−1 τ2 )x3 : with no leaf on 2, every x3 (r1 , r2 ) = h(r1 + r2 ) ∈
P
ker(1 − τ1−1 τ2 ) has constant r1 -sum s h(s) over every Fp , so ker(1 − τ1−1 τ2 ) ⊆ U3′
unconditionally and the rank is (n2 − n + 1) − n = (n − 1)2 ; with leaf L ∈ B2
P
((1 − τ1−1 τ2 )x2 = 0) or L ∈ B0 (x2 = x̃2 (r2 ) paired with (1 − τ2 ) r1 x3 = 0), edge
(2, 3) vanishes identically over every Fp .
4. (A1 , A3 ) (B0 = {0, 5}, B1 = {1, 3, 4}, B2 = {2}): Internal CZ gate (3, 4) leaves
isolated edge (4, 5) and path 0–1–2–3. Eliminating x3 ∈ B1 imposes (1−τ1−1 τ2 )x2 = 0
(rank n2 − n), which identically annihilates the parallel edge (1, 2) pairing x1 (1 −
τ1−1 τ2 )x2 ≡ 0, decoupling (0, 1) (rank n2 − n); any optional leaf L ∈ B1 is redundant,
while L ∈ B0 acts via (1 − τ2 ) on ker(1 − τ1−1 τ2 ) ∼
= FZp n with prime-independent
rank n − 1.
5. (A0 , A2 ) (B0 = {0, 2, 5}, B1 = {1, 4}, B2 = {3}): Eliminating x0 ∈ B0 imposes
(1−τ1 )x1 = 0 (rank n2 −n), which identically annihilates edge (1, 2) (⟨x1 , (1−τ1 )x2 ⟩ =
⟨(1 − τ1−1 )x1 , x2 ⟩ ≡ 0), leaving the length-3 path 2–3–4–5. Eliminating x5 , x4 again
18


restricts x3 ∈ U3′ , and edge (2, 3) pairs x2 with (1 − τ2 )x3 : with no leaf, every
h(r1 ) ∈ ker(1 − τ2 ) has constant r1 -sum, so ker(1 − τ2 ) ⊆ U3′ gives rank (n − 1)2
over every Fp ; with leaf L ∈ B2 ((1 − τ2 )x2 = 0) or L ∈ B1 (x2 = x̃2 (r2 )), edge (2, 3)
vanishes identically.
6. (A0 , A3 ) (B0 = {0, 3, 5}, B1 = {1, 4}, B2 = {2}): Eliminating x5 ∈ B0 imposes
(1 − τ1 )x4 = 0 (rank n2 − n), identically annihilating edge (3, 4) and leaving the
P
length-3 path 0–1–2–3. Eliminating x0 , x1 restricts x2 ∈ U2′ := { r1 x2 = const},
and eliminating x3 ∈ B0 via (2, 3) has ker(1 − τ2 ) ⊆ U2′ , giving rank (n − 1)2 and
restricting x2 = h(r1 ); an optional leaf L ∈ B0 is redundant with x3 , while L ∈ B1
acts on h(r1 ) via (1 − τ1−1 τ2 )h(r1 ) = h(r1 ) − h(r1 − 1) with prime-independent rank
n − 1.
This completes the proof that every ≤ 3-party merger of |Ψq ⟩(p) is prime-independent for all
q ≥ 4, p, and n ≥ 2 (independently cross-checked across all 72 3-block-core, 42 2-block-coreplus-leaf, and 3 1-block-core-plus-two-leaf configurations for n ∈ {3, 4, 5} and p ∈ {2, 3, 5, 7} in
scripts/verify_zero_float.py).
(6)

Part (c). For (i), applying (22) in Lemma 3 at (q = 6, n = 4) separately to S4 and to each of the
(5)
15 five-party mergers S4 (ρ) (ρ of shape [2 : 14 ]) yields the exact 8-shape coefficients in (30) (in
(6)
1
particular, each four-block partition τ of shape [22 : 12 ] carries +44−6 = + 16
in S4 and +44−5 =
1
3
− 25 · 41 = − 80
+ 14 in each of its two [2 : 14 ] refinements, giving net coefficient 16
on the right-hand
(6,4)

3
side, hence + 80
in ∆Gauss ). Exhaustive comparison of all 202 nontrivial party partitions of |Φ6 ⟩(2)
against their semisimple (F5 ) character sums in scripts/verify_zero_float.py certifies that
exactly two partitions differ from their semisimple values: merging (A1 , A4 ) yields |Ψ5 ⟩(2) with
1
jump − 32
, and additionally merging (A2 , A5 ) contracts edge (2, L1 ) into a local CZ gate inside
A2 , yielding |Ψ4 ⟩(2) with jump − 18 , while all other 200 partitions agree identically with their
semisimple values (the script also evaluates the full 10-term sum (30) directly on |Φ6 ⟩(2) , |C6 ⟩,
|Bell6 ⟩, |GHZ4 ⟩6 , |C4 ⟩6 , |GHZ5 ⟩6 , and |GHZ6 ⟩).
For (ii), at (p = 2, q = 6, n = 4) and (p = 3, q = 6, n = 3), evaluating any putative real
P
(|τ |)
affine relation K6 = c0 + 2≤|τ |≤4 cτ Sn (τ ) on |0⟩⊗6 forces c0 = 0, and S6 -symmetrization
reduces it to a real linear combination of the eight ≤ 4-party shape sums. All six qubit witness
states at (2, 6, 4) and all eight qutrit witness states at (3, 6, 3) are bipartite graphs, hence have
(k)
unconditionally positive replica partition functions Zn > 0. Exact rational verification in
scripts/verify_zero_float.py (with both full rational tables printed in Appendix A, and
rational dual-vector checking on the hard-coded integer matrix in SixQubitRefutation.lean
for (p = 2, q = 6, n = 4)) confirms that the stated integer dual vectors annihilate all eight
376
≤ 4-party columns while evaluating to + 11
64 ̸= 0 at (2, 6, 4) and + 135 ̸= 0 at (3, 6, 3) on K6 ,
yielding a contradiction in both cases.

7

Three-Layer Verification Summary and Formalization Scope

Every computational and finite-field certificate in this paper is backed by an open-source MIT
companion repository (tag v1.0.0) at
https:
//github.com/lluiseriksson/stabilizer-genuine-multientropy-collapse-lean4
with three automated companion layers:
1. Exact rational verifier (scripts/verify_zero_float.py, run with python3 -O -W
error): performs all finite-field linear algebra, symplectic Gram–Schmidt Gauss-sum evaluation, and rational determinants exclusively using exact integers and fractions.Fraction
19


(passing a syntactic zero-float self-AST check AST=(0, 0, 0, 0, 0) with zero floating-point
literals, zero float/complex calls, zero floating-point library imports, and zero source-level
/ operators), together with unconditional RuntimeError assertions, 4 edge-case soundness
regressions, and 20 deterministic brute-force cross-checks of symplectic_gauss_sum_f2 (dimensions 4, 6, 8 with randomly generated linear terms, exercising all three signs {−1, 0, +1}).
2. Adversarial numerical and tensor-contraction suite (tests/test_adversarial.py,
run with pytest -q -W error): 15 parametrized pytest test cases (across 8 test functions)
verifying direct Hilbert-space statevector replica contractions (without Fp rank shortcuts)
to < 10−12 including 8-copy q = 4, n = 2 contractions on non-CSS K4 and C4 , local-Clifford
invariance, direct bosonic Gaussian evaluation of the sector-law formula (5) (Remark 1),
and randomized stress tests across Theorems 1–4.
3. Companion Lean 4.36.0 library (pure-Init, lean/StabilizerGM/, built with lake
build –wfail): 47 public lemmas across 4 modules, 100% audited in lean/AuditAxioms.
lean with dependencies strictly confined to Lean’s core axioms [propext, Quot.sound]
(zero sorry, Classical.choice, or native_decide). To be explicit about scope: the
analytic proofs of Theorems 1–4 and Lemmas 1–3 are mathematical proofs presented in Sections 3–6, not end-to-end mechanized in Lean; the Lean library independently machine-checks
the discrete algebraic, combinatorial, and finite-arithmetic primitives (GF4 commutativity, associativity, distributivity, Frobenius, and inverse laws, [A, D] skew-symmetry and
zero-diagonal identities, constructive finite pigeonhole, mod-4 parity identities, polynomial
(0)
dimension-counting identities, Z23 and Z24 witness verification of Dx3 ∈ W \ Windep , and rational affine-impossibility deductions from the hard-coded integer entropy matrices certified
by Python at (2, 5, 4), (3, 4, 3), and (2, 6, 4)).
Table 3 states the exact boundary between analytic proofs, exact Python/pytest checks, and
the companion Lean 4.36.0 checks.

8

Open Problems

Our results resolve the Coxeter (n = 2) and semisimple (p ∤ n) regimes completely and establish
sharp modular breakdown and affine-collapse impossibility at (3, 4, 3), (2, 5, 4), (2, 6, 4), and
(3, 6, 3), sharpening three open questions:
(i) Remaining modular points (p | n, n ≥ 3): While Theorem 4(b) proves that |Ψq ⟩(3) violates
the specific semisimple Möbius reduction (22) for every q ≥ 4 at (p = 3, n = 3), proving
or refuting general affine/linear collapse over R at remaining modular points (such as
(p = 3, q = 5, n = 3), where our tested state family does not exclude an alternative collapse
relation, higher q ≥ 7 at (p = 2, n = 4), and the boundary line (q = n + 1, n = p ≥ 5),
1
where at (q = 6, n = 5) Lemma 3 gives Möbius coefficient (1 − 2)5−2 = − 25
on [22 : 12 ] in
(6)

(5)

S5 − 15 S5 [2 : 14 ] so the jumps − 533 and − 532 of |Φ6 ⟩(5) cancel identically) remains open.
Constructing an intrinsic five-party modular core over Fp for p ≥ 5 is a natural next step.
(ii) Universal positivity in the modular regime (p | n, n ≥ 3): Theorem 1 (n = 2) and The(q)
orem 2(a) (p ∤ n) establish Zn (|ψ⟩) > 0 unconditionally for all pure prime-p stabilizer
states. In the modular regime p | n (n ≥ 3), all bipartite-graph cores such as |Ψ4 ⟩, all 1,734
partitions across all 34 five-qubit classes at n = 4, and all tested random qubit and qutrit
(q)
(q)
graph states yield Zn > 0. Determining whether Zn (|ψ⟩) > 0 holds universally for all
stabilizer states in the modular regime remains open.
(iii) Composite local dimensions and replica limit n → 1: Extending the phase diagram to
stabilizer states over finite rings Zd (d composite) or finite fields Fpk , and understanding how
20


Table 3: Exact correspondence between paper results and the three companion verification
layers.
Result

Analytic Proof
(Sections 3–6)

Exact Python / Pytest

Companion
Lean 4.36.0 Checks

Theorem 1 &
Cor. 1 (Coxeter
n = 2)

Complete all-q,
all-prime-p Z4 /Walsh
proof + self-contained
GHZ recurrence

Exact checks for p ∈ {2, 3, 5},
q ≤ 5 plus a 6-party 10-edge
graph at (p = 2, q = 6) + K4
Z4 audit + direct 8-copy
q = 4, n = 2 tensor
contractions

Complement
disjointness, mod-4
multiplicity/cancellation
arithmetic,
exponent-sum identity

Theorem 2 &
Lemmas 1–3
(Semisimple p ∤ n)

Complete Maschke +
[Dχ , A] + uniform
Hermitian Gauss-sum +
partition Möbius proof

Exact F4 /F5 /F7 commutator
vs full Fp rank, all-p
C4 (1, 1, 1, p − 1), random
q = 4, n = 3

GF4 arithmetic,
Frobenius, and inverse
laws, [A, D]
skew/zero-diag,
constructive finite
pigeonhole,
odd-modulus
arithmetic, integer
sector identities

Theorem 3 (|Ψ4 ⟩
defect + minimal
6-qubit |P6 ⟩)

Exact D|U2 ×U3
reduction + real affine
dual impossibility

Exact |Ψ4 ⟩ (n ≤ 6), all 34
5-qubit classes (1,734/1,734
partitions sgn = +1), all 51
C5 /P6 partitions,
det M = 25/512, bosonic
Gaussian Eq. (37)

Polynomial
dimension-counting
identities in n, Z23 /Z24
witness check
(0)
Dx3 ∈ W \ Windep ,
Q-affine contradiction
from hard-coded M64

Theorem 4 (|Ψq ⟩,
|Φ6 ⟩ &
same-prime
impossibility)

Exact leaf reduction +
complete ≤ 3-party
merger proof +
dual-vector impossibility

All 13 |Ψ4 ⟩ mergers,
72 + 42 + 3 core-leaf checks
(n ≤ 5, p ≤ 7), all 202 |Φ6 ⟩
(6,4)
partitions + full ∆Gauss , dual
vectors at (3, 4, 3), (2, 6, 4),
(3, 6, 3)

Q-affine contradictions
from hard-coded
integer matrices at
(3, 4, 3) and (2, 6, 4) +
algebraic factorization
identity for
q = 6, n = 4

the modular rank jumps at p | n affect analytic continuation as n → 1, remain intriguing
directions for holographic and topological stabilizer states.

A

Exact Six-Party Entropy Matrices for Theorem 4(c)(ii)

For complete self-contained reproducibility, Tables 4 and 5 record the exact rational vectors

(6)
(5)
K6 , P3111 , P2211 , P411 , P321 , P222 , P51 , P42 , P33 (where K6 := Sn − 51 Sn [2 : 14 ]) for the six
qubit states at (p = 2, q = 6, n = 4) and the eight qutrit states at (p = 3, q = 6, n = 3) used in
Theorem 4(c)(ii). All fourteen witness states are bipartite graphs and hence have unconditionally
(k)
positive replica partition functions Zn > 0.

References
[1] A. Gadde, V. Krishna, and T. Sharma, New multipartite entanglement measure and its
holographic dual, Phys. Rev. D 106, 126001 (2022), arXiv:2206.09723.

21


Table 4: Exact base-2 rational rows at (p = 2, q = 6, n = 4). The integer dual vector
(20, −10, −28, 10, −5, 10) annihilates all eight ≤ 4-party columns while evaluating to + 11
64 ̸= 0 on
K6 .
State
|GHZ4 ⟩6
|C4 ⟩6
|GHZ5 ⟩6
|GHZ6 ⟩
|C6 ⟩
|Φ6 ⟩(2)

K6

P3111

P2211

P411

P321

P222

P51

P42

P33

−51/20
−15/4
−21/8
−679/256
−795/128
−4119/640

97/4
133/4
205/8
105/4
111/2
58

225/4
329/4
465/8
945/16
1083/8
1129/8

31/2
37/2
35/2
75/4
30
131/4

69
95
145/2
75
162
166

18
26
75/4
75/4
83/2
89/2

4
4
5
6
6
7

14
18
15
15
30
32

10
14
10
10
26
25

Table 5: Exact base-3 rational rows at (p = 3, q = 6, n = 3). The integer dual vector
(−724, −1626, 2124, −636, −60, 51, 756, −408) annihilates all eight ≤ 4-party columns while
evaluating to + 376
135 ̸= 0 on K6 .
State
|GHZ3 ⟩6
|GHZ4 ⟩6
|GHZ5 ⟩6
|GHZ6 ⟩
|C6 ⟩
|Link3 ⟩6
|Φ6 ⟩(3)
|Ψ6 ⟩(3)

K6

P3111

P2211

P411

P321

P222

P51

P42

P33

−37/15
−124/45
−26/9
−239/81
−872/135
−188/45
−539/81
−2831/405

67/3
232/9
250/9
260/9
172/3
332/9
178/3
190/3

54
181/3
190/3
65
141
278/3
1310/9
458/3

13
16
55/3
20
30
20
33
110/3

63
72
230/3
80
168
108
506/3
177

17
19
20
20
131/3
30
137/3
49

3
4
5
6
6
4
7
8

12
14
15
15
30
20
32
35

9
10
10
10
27
16
25
25

[2] G. Penington, M. Walter, and F. Witteveen, Fun with replicas: tripartitions in tensor
networks and gravity, J. High Energy Phys. 05 (2023) 008, arXiv:2211.16045.
[3] A. Gadde, S. Jain, V. Krishna, H. Kulkarni, and T. Sharma, Monotonicity conjecture for
multi-party entanglement I, J. High Energy Phys. 02 (2024) 025, arXiv:2308.16247.
[4] N. Iizuka and M. Nishida, Genuine multi-entropy and holography, Phys. Rev. D 112, 026011
(2025), arXiv:2502.07995.
[5] N. Iizuka and S. Lin, Symmetry-resolved genuine multi-entropy: Haar random and graph
states, Phys. Rev. D 113, 026016 (2026), arXiv:2511.00905.
[6] S. Akella, A. Gadde, and J. Pandey, Multi-invariants in stabilizer states, arXiv:2601.16258v1
(January 2026).
[7] B. Czech, Y. Feng, X. Wu, and M. Xie, Fun with graph states: Nonlocal Bell pairs and the
Arf invariant, arXiv:2606.06582v2 (June 2026).
[8] S. Akella, N. Iizuka, and A. Miyata, Genuine multi-entropy in the toric code, Phys. Rev. D
114, 105008 (2026), arXiv:2607.06050v2.
[9] Y.-C. Chang, K. Goswami, N. Iizuka, and A. Miyata, Genuine multi-entropy in Abelian
Chern–Simons theory: Exact key-ring collapse and its breakdown for generic link states,
arXiv:2608.29627 (August 2026).
[10] B. Czech, Y. Feng, J. Harper, X.-X. Ju, and Y. Zhao, Rényi multi-entropy for stabilizer
states: A finite field Gauss sum problem, arXiv:2610.26814v1 (October 2026).
[11] H. A. Camargo, N. Iizuka, and M. Nishida, Collapse of genuine multi-entropy in Gaussian
states, arXiv:2612.15680v1 (December 2026).

22


[12] M. Van den Nest, J. Dehaene, and B. De Moor, Graphical description of the action of local
Clifford transformations on graph states, Phys. Rev. A 69, 022316 (2004).
[13] M. Hein, J. Eisert, and H. J. Briegel, Multiparty entanglement in graph states, Phys. Rev.
A 69, 062311 (2004).
[14] D. Schlingemann, Stabilizer codes can be realized as graph codes, Quantum Inf. Comput. 2,
307–323 (2002), arXiv:quant-ph/0111080.
[15] M. Bahramgiri and S. Beigi, Graph states under the action of local Clifford group in
non-binary case, arXiv:quant-ph/0610267 (2006).
[16] S. Lang, Algebra, 3rd ed., Graduate Texts in Mathematics 211, Springer, New York (2002).

23
