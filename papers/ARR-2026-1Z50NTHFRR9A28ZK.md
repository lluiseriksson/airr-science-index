# Universal Quantum Circuit Synthesis with at Most (7/16)4^n - (3/2)2^n + 2 CNOT Gates via Rank-1 Block-ZXZ Spectral Pairing

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1Z50NTHFRR9A28ZK/](https://airr.science/papers/ARR-2026-1Z50NTHFRR9A28ZK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1Z50NTHFRR9A28ZK/ARR-2026-1Z50NTHFRR9A28ZK-v1.pdf](https://airr.science/papers/ARR-2026-1Z50NTHFRR9A28ZK/ARR-2026-1Z50NTHFRR9A28ZK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1Z50NTHFRR9A28ZK` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, polymathc112v4
- **AIRR-RATING-1.4 Screening:** 7.23/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261z50nthfrr9a28zk.v1](https://n2t.net/ark:/77985/a1arr20261z50nthfrr9a28zk.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Quantum Circuit Synthesis with at Most (7/16)4^n - (3/2)2^n + 2 CNOT Gates via Rank-1 Block-ZXZ Spectral Pairing. AIRR.SCIENCE, ARR-2026-1Z50NTHFRR9A28ZK (v1). https://airr.science/papers/ARR-2026-1Z50NTHFRR9A28ZK/

```bibtex
@article{arr_2026_1z50nthfrr9a28zk,
  author  = {Lluis Eriksson},
  title   = {{Universal Quantum Circuit Synthesis with at Most (7/16)4^n - (3/2)2^n + 2 CNOT Gates via Rank-1 Block-ZXZ Spectral Pairing}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1Z50NTHFRR9A28ZK (v1)},
  url     = {https://airr.science/papers/ARR-2026-1Z50NTHFRR9A28ZK/},
}
```

## Abstract

Determining the worst-case number c_n of CNOT gates needed to synthesize an arbitrary n-qubit unitary U U(2^n) from CNOTs and single-qubit gates is a foundational problem in quantum compilation. We prove, by an explicit analytic construction valid for every n 3, the universal bound \[ c_n 7164^n - 322^n + 2, \] giving 90 CNOTs for n = 4, 402 for n = 5, and 18 in the smallest nontrivial case n = 3. For every n 3 this improves the constructive bounds of the Quantum Shannon Decomposition of Shende, Bullock, and Markov by 2(4^n-2-1)/3 CNOTs, of the Block-ZXZ synthesis of Krol and Al-Ars by (4^n-2-1)/3, and of the concurrent analytic construction of Kang and Oh by (4^n-3+2)/3; at n = 3 these give 20, 19, and 19. We do not claim that 18 is the three-qubit optimum: numerical studies found 15-CNOT (Rakyta and Zimbor\'as) and 14-CNOT (Ashhab et al.) decompositions, Madden and Simonetto conjectured that 14 CNOTs suffice, and the concurrent preprint of Dong and Fan claims a computer-assisted existence proof that 14 CNOTs suffice for every U U(8), which would also imply smaller existence bounds for n 4 through our recursion. The proof combines a zero-CNOT single-qubit pre-rotation that forces a vanishing cosine-sine angle, a rank-1 gauge symmetry of the Block-ZXZ factorization, an intermediate-value spectral-pairing theorem that annihilates the leading Walsh-Hadamard coefficient of the left multiplexor, and a Gray-code identity whose trailing CNOT pair is absorbed into the central multiplexor. The base case uses the known 2-CNOT synthesis up to a diagonal of Shende, Markov, and Bullock. The proofs are supported by exact certificates over (i, 2), a gate-level compiler tested on Haar-random and adversarial inputs for n 5, and a narrowly scoped Lean~4.36.0 formalization of the recurrence and combinatorics. We also report an empirical, unproven 16-CNOT observation for generic three-q

## Full Text

AIRR.SCIENCE · ARR-2026-1Z50NTHFRR9A28ZK v1 [Mathematics] 18 Dec 2026

Universal Quantum Circuit Synthesis with at Most
7 n
3 n
16 4 − 2 2 + 2 CNOT Gates via Rank-1 Block-ZXZ
Spectral Pairing
Lluis Eriksson∗
December 18, 2026

Abstract
Determining the worst-case number cn of CNOT gates needed to synthesize an arbitrary
n-qubit unitary U ∈ U (2n ) from CNOTs and single-qubit gates is a foundational problem in
quantum compilation. We prove, by an explicit analytic construction valid for every n ≥ 3,
the universal bound
7 n 3 n
cn ≤
4 − 2 + 2,
16
2
giving 90 CNOTs for n = 4, 402 for n = 5, and 18 in the smallest nontrivial case n = 3. For
every n ≥ 3 this improves the constructive bounds of the Quantum Shannon Decomposition
of Shende, Bullock, and Markov by 2(4n−2 − 1)/3 CNOTs, of the Block-ZXZ synthesis of
Krol and Al-Ars by (4n−2 − 1)/3, and of the concurrent analytic construction of Kang and
Oh by (4n−3 + 2)/3; at n = 3 these give 20, 19, and 19. We do not claim that 18 is the
three-qubit optimum: numerical studies found 15-CNOT (Rakyta and Zimborás) and 14-CNOT
(Ashhab et al.) decompositions, Madden and Simonetto conjectured that 14 CNOTs suffice,
and the concurrent preprint of Dong and Fan claims a computer-assisted existence proof that
14 CNOTs suffice for every U ∈ U (8), which would also imply smaller existence bounds for
n ≥ 4 through our recursion. The proof combines a zero-CNOT single-qubit pre-rotation that
forces a vanishing cosine-sine angle, a rank-1 gauge symmetry of the Block-ZXZ factorization,
an intermediate-value spectral-pairing theorem that annihilates the leading Walsh-Hadamard
coefficient of the left multiplexor, and a Gray-code identity whose trailing CNOT pair is
absorbed into the central multiplexor. The base case uses the known 2-CNOT synthesis up to
a diagonal√of Shende, Markov, and Bullock. The proofs are supported by exact certificates
over Q(i, 2), a gate-level compiler tested on Haar-random and adversarial inputs for n ≤ 5,
and a narrowly scoped Lean 4.36.0 formalization of the recurrence and combinatorics. We also
report an empirical, unproven 16-CNOT observation for generic three-qubit unitaries within
our circuit family.

1

Introduction and Summary of Results

Exact synthesis of an arbitrary n-qubit unitary operator U ∈ U (2n ) into single-qubit gates and
CNOT gates is a central benchmark of quantum circuit complexity. Because two-qubit entangling
gates dominate error rates and execution times on physical quantum processors, minimizing
the worst-case CNOT count cn has been studied intensively for three decades. Barenco et
al. [2] initiated exact universal synthesis with O(n3 4n ) CNOTs. Using two-qubit Cartan (KAK)
∗

Independent Researcher, Östersund, Sweden. Contact: editor@airr.science. Manuscript licensed under
CC-BY-4.0; accompanying code, exact certificates, and Lean 4.36.0 formalization licensed under MIT. AI assistance
disclosure: Google Antigravity assisted with symbolic exploration, certificate generation, Lean 4.36.0 mechanization,
and manuscript preparation under human direction and independent verification.

1


decompositions [8, 18, 20], Shende, Bullock, and Markov [15] established two landmark results:
an information-theoretic parameter-counting lower bound
4 − 3n − 1
cn ≥
4
 n


(1)

(proved by Shende, Markov, and Bullock [17] for almost all U , hence also valid in the worst case;
yielding c2 ≥ 3, c3 ≥ 14, c4 ≥ 61, and c5 ≥ 252), and the Quantum Shannon Decomposition
3 n
4
n
(QSD), which achieves cn ≤ 23
48 4 − 2 2 + 3 CNOTs (matching c2 = 3 and giving c3 ≤ 20).
For nearly two decades, 20 CNOTs remained the best-known general bound for n = 3 (earlier
dedicated three-qubit constructions, such as that of Vatan and Williams [19], used 40 CNOTs). De
Vos and De Baerdemacker [3] introduced Block-ZXZ synthesis of quantum circuits; the underlying
block factorization of unitary matrices was also studied by Führ and Rzeszotnik [5]. In 2024, Krol
and Al-Ars [9] optimized this Block-ZXZ synthesis and showed that one trailing CNOT from each
of the two outer uniformly controlled Rz multiplexors can be pushed through adjacent Hadamard
gates as CZ gates into the central multiplexor. This lowered the unconditional upper bound to
c3 ≤ 19 and
22 n 3 n 5
cKA
4 − 2 +
(n ≥ 2),
(2)
n =
48
2
3
saving (4n−2 − 1)/3 CNOTs over QSD. For real three-qubit gates, Wei and Di [21] gave a 16-CNOT
decomposition of SO(8), and Pawlowski [12] recently improved this to at most 14 CNOTs using the
triality symmetry of PSO(8). Numerically, the three-qubit count has long been believed to equal
the lower bound 14. Madden and Simonetto [10] conjectured that their sequential and alternating
CNOT layouts become surjective at the parameter-counting bound (1), that is, with 14 CNOTs
for n = 3; Rakyta and Zimborás [13] reported 15-CNOT decompositions of general three-qubit
unitaries (and 63-CNOT decompositions of four-qubit unitaries) with high numerical accuracy;
and Ashhab, Yamamoto, Yoshihara, and Semba [1], optimizing over all 314 CNOT configurations,
obtained numerical evidence that 14 CNOTs suffice for random three-qubit unitaries. These
numerical results do not provide an exact universal guarantee. For the complex unitary case
U ∈ U (8), closing the gap between the lower bound 14 and the best proven exact universal upper
bound was listed as an open problem (QIQCOP problem op_8cd24cb9148d9dab [14]). For three
qubits, the flag decomposition of Kottmann, Wierichs, Alonso-Linaje, and Killoran [7] also gives
19 CNOTs.
Concurrent work. Kang and Oh [6] (arXiv:2611.37362, first version 27 November 2026, second
version 4 December 2026) independently improve the Block-ZXZ count. They introduce the
quantum multiplicative inverse eigenvalue problem (QMIEP): given U , find a permutation matrix
P and a diagonal unitary D such that DP U has an antipodal spectrum, and exploit this spectral
structure to save CNOTs. Their fully analytic construction applies to every unitary and gives
cKO
n =

85 n 3 n 8
4 − 2 +
192
2
3

(n ≥ 3),

(3)

that is, 19 CNOTs for n = 3 and 92 for n = 4. A second construction, which relies on a numerical
heuristic to solve the required QMIEP instances and on their conjecture that the QMIEP is always
9 n
2
n
solvable, gives the conditional rate 41
96 4 − 8 2 + 3 (19, 92, 402, 1678 CNOTs for n = 3, 4, 5, 6).
Our bound (4) below satisfies
cKO
n − cn =

4n−3 + 2
≥1
3

(n ≥ 3),

so it is strictly smaller than their analytic bound at every n ≥ 3 (18 versus 19, 90 versus 92, 402
84
85
versus 408, 1698 versus 1720), with leading rate 192
< 192
. Against their conditional rate, our
proven bound is smaller by 1 and 2 CNOTs at n = 3 and n = 4, ties at n = 5, and is larger
82
84
for n ≥ 6 since 41
96 = 192 < 192 ; whether that rate holds unconditionally depends on their open
2


conjecture. The two methods also differ in mechanism. Kang and Oh search over permutations
and diagonal unitaries of the whole operator to reach an antipodal spectrum. We instead use a
single-qubit left pre-rotation that forces one cosine-sine angle to vanish (Lemma 3.1), the resulting
rank-1 gauge freedom of the Block-ZXZ factors (Lemma 3.3), and an intermediate-value argument
on the eigenphase curves of the rank-1 family (Theorem 3.5) to obtain a balanced eigenphase
pairing that removes one further CNOT from the left outer multiplexor at every recursion level, on
top of the Krol and Al-Ars absorption. Every step of our construction is proved, so no conjecture
is needed for any n.
Dong and Fan [4] (Zenodo preprint posted 17 December 2026, one day before the date of this
manuscript) claim the exact three-qubit value 14: every U ∈ U (8) admits an exact circuit with 14
CNOTs, matching the lower bound (1). Their argument is a computer-assisted existence proof
specific to n = 3. For two fixed 14-CNOT layouts, which up to relabeling and reversal are the
three-qubit instances of the sequential and alternating layouts of Madden and Simonetto [10],
they show that the induced map between two closed 63-dimensional manifolds has mod-two
degree one, using an exact computer calculation, and is therefore surjective. As they state, their
proof does not provide a practical algorithm for computing the rotation angles. We have not
independently verified their computer calculation. If their claim is correct, then 18 is not the
three-qubit optimum, and the case n = 3 of Theorem 1.1 below should be read as the first step
(n = 3) of our general-n recursion and as an explicit analytic 18-CNOT construction that improves
the previous constructive count of 19, not as the three-qubit frontier. Their claim also bears on
n ≥ 4: substituting their 14-CNOT three-qubit circuits as black boxes into our recursion would
give a non-constructive existence bound with a smaller leading constant (77 CNOTs at n = 4; see
Remark 4.4). Our contribution is therefore the explicit general-n construction: to our knowledge,
Theorem 1.1 is the best proven general-n bound obtained by a construction in which every step is
proved analytically and is implemented by an explicit algorithm.
85 n
In this work, we prove that the 192
4 proven asymptotic rate, and at n = 3 the constructive
19-CNOT count (shared by Krol and Al-Ars, by Kottmann et al., and by both bounds of Kang
and Oh), can be improved unconditionally and constructively for every n ≥ 3 by exploiting a
hidden rank-1 gauge symmetry of the Block-ZXZ decomposition whenever a single cosine-sine
angle vanishes.
Theorem 1.1 (Universal n-Qubit CNOT Upper Bound). Every n-qubit unitary operator U ∈ U (2n )
(n ≥ 2) can be synthesized exactly using arbitrary single-qubit gates and at most
cn ≤

7 n 3 n
21
3
4 − 2 + 2 = 4n − 2n + 2
16
2
48
2

(4)

CNOT gates. In particular, every three-qubit unitary U ∈ U (8) can be synthesized using at most
18 CNOT gates, every four-qubit unitary U ∈ U (16) using at most 90 CNOTs, and every five-qubit
unitary U ∈ U (32) using at most 402 CNOTs. For every n ≥ 3, this improves Krol and Al-Ars [9]
by (4n−2 − 1)/3 CNOTs, Shende, Bullock, and Markov [15] by 2(4n−2 − 1)/3 CNOTs, and the
concurrent analytic bound (3) of Kang and Oh [6] by (4n−3 + 2)/3 CNOTs.
Table 1 summarizes the exact CNOT bounds across qubit counts n = 2, 3, 4, 5, 6 and general
n. We list the Kang and Oh closed forms only for n ≥ 3, where they are compared with Krol and
Al-Ars; at n = 2 every method uses the optimal 3-CNOT two-qubit synthesis.
Paper organization. Section 2 fixes exact gate conventions, proves the SU (4) conjugate-pair
criterion (Lemma 2.1), and restates the known closed-form 2-CNOT diagonal absorption in
U (4) of Shende, Markov, and Bullock [17, Prop. V.2] in Makhlin-matrix form (Theorem 2.2).
Section 3 establishes the FTA left pre-rotation (Lemma 3.1), the rank-1 Block-ZXZ gauge symmetry
(Lemma 3.3), the elementary SU (4) trace proof for n = 3 (Proposition 3.4), and the general
Krylov-aware balanced eigenphase pairing theorem for all n ≥ 3 (Theorem 3.5). Section 4 proves
3


Table 1: Worst-case exact CNOT counts for arbitrary U ∈ U (2n ) using CNOT and single-qubit
gates. The row marked ∗ is conditional on the conjecture of Kang and Oh that their QMIEP
is always solvable. The row marked † is the concurrent claim of Dong and Fan for n = 3 only:
a computer-assisted existence proof that we have not independently verified and that gives no
practical algorithm for the angles (see Remark 4.4 for its consequence for n ≥ 4). All other
upper bounds are proved by explicit constructions. Numerical 15- and 14-CNOT three-qubit
decompositions [13, 1] are not listed, since they are not exact universal guarantees.
Method

n=2 n=3 n=4 n=5 n=6

QSD (Shende et al. [15])

3

20

100

444

1868

Block-ZXZ (Krol & Al-Ars [9])

3

19

95

423

1783

QMIEP analytic (Kang & Oh [6])

19

92

408

1720

QMIEP heuristic (Kang & Oh [6])

19

92

402

1678

18

90

402 1698

∗

This work (Theorem 1.1)

3

Mod-2 degree† (Dong & Fan [4])

14

Lower bound (Shende et al. [17])

3

14

General n ≥ 2
23 n
3 n
4
48 4 − 2 2 + 3
22 n
3 n
5
48 4 − 2 2 + 3
85 n
3 n
8
192 4 − 2 2 + 3
9 n
2
41 n
96 4 − 8 2 + 3
7 n
3 n
16 4 − 2 2 + 2

n = 3 only
61

252

1020 ⌈ 14 (4n − 3n − 1)⌉

the universal Gray-code penultimate mask identity g2m −2 = 2m−1 + 1 (Lemma 4.1), the (2n−1 − 2)CNOT plus dual-CZ multiplexer synthesis (Theorem 4.2), diagonal commutation with the left
pre-rotation (Lemma 4.3), Theorem 1.1, and a restricted-class parity observation (Proposition 4.5).
Section 5 presents all four verification layers, gate-level benchmarks for n ∈ {2, 3, 4, 5}, the exact
mapping of our pure-Init Lean 4.36.0 proofs, and our honestly scoped empirical 16-CNOT
observation for generic three-qubit unitaries within our circuit family, together with its relation to
numerical and concurrent three-qubit results.

2

Conventions and Analytical Two-Qubit Diagonal Absorption

We index n qubits as 0, 1, . . . , n − 1, where qubit 0 is the most significant bit of computational
basis states |q0 , x⟩ with q0 ∈ {0, 1} and x ∈ {0, . . . , N − 1}, N := 2n−1 . Single-qubit Pauli and
rotation gates are
!

X=

0 1
,
1 0
θ

Rx (θ) = e−i 2 X ,

!

Y =

0 −i
,
i 0

1 1 1
H=√
,
2 1 −1

!

Z=

θ

!

1 0
,
0 −1
θ

Ry (θ) = e−i 2 Y ,

Rz (θ) = e−i 2 Z = diag e−iθ/2 , eiθ/2 .


For c ̸= t, CXc→t denotes the CNOT gate with control c and target t, and CZc,t = Ht CXc→t Ht
denotes the controlled-Z gate. A uniformly controlled (multiplexed) Rz gate targeting qubit 0
with real angles d0 , . . . , dN −1 ∈ R is the 2N × 2N diagonal unitary
F0n−1 (Rz )(d) := diag(D, D† ) = exp iZ0 ⊗ diag(d0 , . . . , dN −1 ) ,


D = diag(eid0 , . . . , eidN −1 ). (5)

Notice that shifting any angle dx 7→ dx + 2πkx (kx ∈ Z) leaves diag(D, D† ) identically unchanged,
whereas flipping the sign of a square root Dxx 7→ −Dxx shifts dx 7→ dx + π.
Lemma 2.1 (SU (4) Conjugate-Pair Criterion; cf. [16]). Let M ∈ U (4) satisfy det(M ) = 1 (so
M ∈ SU (4)) and Im Tr(M ) = 0. Then the characteristic polynomial of M has real palindromic
coefficients, and the four eigenvalues of M can be paired as {eiϕ , e−iϕ , eiψ , e−iψ } for some ϕ, ψ ∈ R.
In particular, there exists a partition of the eigenvalues into two pairs satisfying λ0 λ1 = λ2 λ3 = 1.
4


Proof. Let λ0 , λ1 , λ2 , λ3 be the eigenvalues of M , so |λk | = 1 (λ̄k = λ−1
k ) and λ0 λ1 λ2 λ3 =
det(M ) = 1. The characteristic polynomial is
P (z) =

3
Y

(z − λk ) = z 4 − e1 z 3 + e2 z 2 − e3 z + 1,

k=0

where e1 = Tr(M ). Using λ−1
k = λ̄k and
e3 =

3
X

λ−1
j = ē1 ,

k=0 λk = 1, we obtain

Q3

ē2 =

j=0

λj−1 λ−1
k =

X
0≤j<k≤3

X

λl λm = e2 ,

0≤j<k≤3

where {j, k, l, m} = {0, 1, 2, 3}. Thus e2 ∈ R always holds for every M ∈ SU (4). Because
Im(e1 ) = Im Tr(M ) = 0, we have e3 = ē1 = e1 ∈ R, so every coefficient of P (z) is real.
Consequently, non-real roots of P occur in complex-conjugate pairs {eiϕ , e−iϕ }. Any remaining
real roots lie in {+1, −1} and their product must equal +1 (since each non-real conjugate pair has
product +1 and det(M ) = 1). Therefore the number of −1 roots is even, and the number of +1
roots is even, so all real roots also pair up as {1, 1} or {−1, −1} (i.e., ei·0 , e−i·0 or eiπ , e−iπ ).
We now restate, in the Makhlin-matrix language of Lemma 2.1, the known closed-form 2-CNOT
synthesis of two-qubit gates up to a diagonal gate. This result is due to Shende, Markov, and
Bullock [17, Prop. V.2] (see also [15, Theorem 14]), whose diagonal ∆ = CX(I ⊗ Rz (ψ))CX has
the same antipodal Z ⊗ Z form, with an explicit angle chosen so that the relevant trace becomes
real; the same construction is implemented in open-source compilers. The underlying real-trace
criterion for 2-CNOT circuits is due to Shende, Bullock, and Markov [16]. In [17] the statement is
given with a diagonal on the right and in invariant form; the left-diagonal version below follows
by applying it to GT (or G† ) and transposing (or inverting) the resulting circuit. We include a
self-contained proof because the base case of Theorem 1.1 relies on it; no novelty is claimed for
Theorem 2.2. Let


1 0 0
i
1 
1
0

0 i
Mmag = √ 



0
i
−1
0
2
1 0 0 −i
be the magic basis matrix, which satisfies
†
Mmag
(SU (2) ⊗ SU (2))Mmag = SO(4),

T
∗
†
Mmag Mmag
= Mmag
Mmag
= −(Y ⊗ Y ).

† G M
Consequently, for any Gs ∈ SU (4) with Gm := Mmag
s mag , the Makhlin matrix m(Gs ) :=
T
Gs (Y ⊗ Y )Gs (Y ⊗ Y ) satisfies
T
∗
†
†
m(Gs ) = Gs (−Mmag Mmag
)GTs (−Mmag
Mmag
) = Mmag (Gm GTm )Mmag
.

Theorem 2.2 (Closed-Form 2-CNOT Diagonal Absorption in U (4); Shende, Markov, and
Bullock [17]). Let G ∈ U (4), choose any fourth root g = (det G)1/4 , set Gs = g −1 G ∈ SU (4), and
define the Makhlin matrix M := Gs (Y ⊗ Y )GTs (Y ⊗ Y ) ∈ SU (4). Define the real angle
0

if Im Tr(M ) = 0 and Re Tr((Z ⊗ Z)M ) = 0,
− Im Tr(M ), Re Tr((Z ⊗ Z)M ) otherwise.
(6)
Then Dϕ := exp(−iϕZ ⊗ Z) is a diagonal two-qubit unitary such that G′ := Dϕ† G = exp(iϕZ ⊗ Z)G
admits an exact two-qubit circuit with at most 2 CNOT gates (and hence G = Dϕ G′ ).
(

ϕ :=

1
2 atan2


Proof. Since det(eiϕZ⊗Z ) = 1, G′s := eiϕZ⊗Z Gs ∈ SU (4). Because (Z ⊗ Z)T = Z ⊗ Z and
(Z ⊗ Z)(Y ⊗ Y ) = (Y ⊗ Y )(Z ⊗ Z), we compute
m(G′s ) = eiϕZ⊗Z Gs (Y ⊗ Y )GTs eiϕZ⊗Z (Y ⊗ Y ) = eiϕZ⊗Z M eiϕZ⊗Z .
5


By cyclic invariance of the trace, Tr(m(G′s )) = Tr(e2iϕZ⊗Z M ). Using (Z ⊗ Z)2 = I4 , we have
e2iϕZ⊗Z = cos(2ϕ)I4 + i sin(2ϕ)(Z ⊗ Z), and therefore
Tr(m(G′s )) = cos(2ϕ) Tr(M ) + i sin(2ϕ) Tr((Z ⊗ Z)M ).

(7)

Taking the imaginary part gives
Im Tr(m(G′s )) = cos(2ϕ) Im Tr(M ) + sin(2ϕ) Re Tr((Z ⊗ Z)M ).
With ϕ given by (6), Im Tr(m(G′s )) = 0 identically in both branches. Because m(G′s ) is unitarily
similar to G′m (G′m )T and satisfies det(m(G′s )) = det(G′s )2 = 1, Lemma 2.1 implies that the four
eigenvalues of m(G′s ) form two conjugate pairs {eiα , e−iα , eiβ , e−iβ }.
In the KAK decomposition G′s = (u1 ⊗ u2 ) exp(i(cx X ⊗ X + cy Y ⊗ Y + cz Z ⊗ Z))(v1 ⊗ v2 ) with
uj , vj ∈ SU (2), the standard magic-basis computation [8, 18, 15] (the magic-basis images of u1 ⊗u2
and v1 ⊗ v2 are real orthogonal and the KAK core becomes a diagonal ∆, so G′m (G′m )T = O∆2 OT
with O ∈ SO(4)) gives eigenvalues e2id0 , e2id1 , e2id2 , e2id3 of m(G′s ), one for each column of Mmag ,
where
d0 = cx − cy + cz ,

d1 = cx + cy − cz ,

d2 = −cx − cy − cz ,

d3 = −cx + cy + cz .

The three possible conjugate-pairings of {e2idk } give:
• 2(d0 + d1 ) ≡ 0 (mod 2π) =⇒ 4cx ≡ 0 (mod 2π) =⇒ cx ∈ π2 Z,
• 2(d0 + d2 ) ≡ 0 (mod 2π) =⇒ −4cy ≡ 0 (mod 2π) =⇒ cy ∈ π2 Z,
• 2(d0 + d3 ) ≡ 0 (mod 2π) =⇒ 4cz ≡ 0 (mod 2π) =⇒ cz ∈ π2 Z.
Thus at least one Weyl coordinate lies in π2 Z. Conjugating the KAK core by (L ⊗ L) with
L ∈ {I2 , H, Rx (π/2)} (zero CNOTs) moves this coordinate to cz = k π2 (k ∈ Z), where exp(ik π2 Z ⊗
Z) = ik (Z k ⊗ Z k ) is a single-qubit gate. The remaining core exp(i(aX ⊗ X + bY ⊗ Y )) satisfies
the exact 2-CNOT identity
(Rx (π/2)⊗I2 ) CX0→1 (Rx (−2a)⊗Ry (2b)) CX0→1 (Rx (−π/2)⊗I2 ) = exp i(aX⊗X+bY ⊗Y ) , (8)


completing the synthesis of G′ = Dϕ† G with at most 2 CNOT gates.

3

Rank-1 Block-ZXZ Spectral-Pairing Gauge Theory

Let n ≥ 3 and N = 2n−1 ≥ 4. Write any U ∈ U (2n ) in N × N blocks:
!

U=

X1 X2
.
Y1 Y2

Lemma 3.1 (FTA Left Pre-Rotation). For every U ∈ U (2n ), there exists u1 ∈ SU (2) such that
the bottom-left N × N block Y1′ of U ′ := (u1 ⊗ IN )U is singular (det Y1′ = 0). Consequently, the
cosine-sine (CS) decomposition of U ′ has its smallest angle t0 = 0 (sin t0 = 0, cos t0 = 1).
!

ā −b̄
Proof. For u1 =
∈ SU (2) with |a|2 + |b|2 = 1, the bottom-left block of U ′ is Y1′ =
b a
bX1 + aY1 . The homogeneous polynomial P (a, b) := det(bX1 + aY1 ) of degree N over C has a
nontrivial root (a, b) ∈ C2 \ {(0, 0)} by the
! Fundamental Theorem of Algebra (explicitly, take
0 −1
u1 = I2 if det Y1 = 0, take u1 =
if det X1 = 0, or pick any eigenvalue λ of −Y1−1 X1
1 0
p
and normalize (a, b) = (λ, 1)/ 1 + |λ|2 ). Rescaling so |a|2 + |b|2 = 1 yields u1 ∈ SU (2) with
det Y1′ = 0. Since the singular values of Y1′ are sin t0 ≤ · · · ≤ sin tN −1 with tk ∈ [0, π/2], det Y1′ = 0
forces sin t0 = 0 and cos t0 = 1.
6


Remark 3.2 (Numerical Conditioning Near I2n ). When implementing Lemma 3.1 in floating
point, checking det(Y1 ) ≈ 0 is ill-conditioned near U = I2n (for U = eiϵH , σmin (Y1 ) ∼ ϵ while
| det(Y1 )| ∼ ϵN ). Testing σmin (Y1 ) and σmin (X1 ) directly, and solving X1−1 Y1 when σmin (X1 ) ≥
σmin (Y1 ) (or −Y1−1 X1 otherwise), keeps the pre-rotation well conditioned even for ϵ = 10−13 . The
later eigendecompositions of nearly degenerate operators still lose some accuracy for such inputs:
for n = 4 near-identity inputs with ϵ down to 10−14 , reconstruction errors of order 10−9 to 10−8
can occur, which is a floating-point conditioning effect and not a defect of the exact construction.
Lemma 3.3 (Rank-1 Gauge Symmetry of CS and Block-ZXZ). Let U ′ ∈ U (2n ) have CS decomposition
!
!
!
†
W
0
cos
t
−
sin
t
W
0
L
R
U′ =
,
(9)
0 VL
sin t cos t
0 VR†
with 0 = t0 ≤ t1 ≤ · · · ≤ tN −1 ≤ π/2 (sin t0 = 0, cos t0 = 1). For every α ∈ R, let Dα :=
diag(eiα , 1, . . . , 1) ∈ U (N ), VL (α) := VL Dα , and VR (α) := VR Dα . Then:
1. Replacing (VL , VR ) by (VL (α), VR (α)) leaves U ′ identically invariant.
2. Setting
B := WR e2it WR† ,

A1 := WL e−it WR† ,

A2 (α) := iVL (α)e−it WR† ,

C(α) := −iWR VR (α)† ,
(10)

we have the exact Block-ZXZ factorization
U ′ = diag(A1 , A2 (α)) (H ⊗ IN ) diag(IN , B) (H ⊗ IN ) diag(IN , C(α)).

(11)

3. The demultiplexing operator MA (α) := A1 A2 (α)† ∈ U (N ) is the rank-1 unitary family
MA (α) = −iWL Dα† VL† = U0 IN + (e−iα − 1)vv † ,


(12)

where U0 := −iWL VL† ∈ U (N ) and v := VL e0 is the first column of VL (∥v∥ = 1).
Proof. (1) Since sin t0 = 0, Dα (sin t) = sin t and (sin t)Dα† = sin t, while Dα (cos t)Dα† = cos t
because both matrices are diagonal and eiα e−iα = 1. Hence all four blocks of (9) are identically
invariant under (VL , VR ) 7→ (VL Dα , VR Dα ).
!
I
+
B
I
−
B
N
N
(2) Using (H ⊗ IN ) diag(IN , B)(H ⊗ IN ) = 12
together with 12 (IN + e2it ) =
IN − B I N + B
eit cos t and 12 (IN − e2it ) = −ieit sin t, direct block multiplication of (11) gives:
top-left = A1 WR (eit cos t)WR† = WL (cos t)WR† ,
top-right = A1 WR (−ieit sin t)WR† C(α) = −WL (sin t)VR (α)† ,
bottom-left = A2 (α)WR (−ieit sin t)WR† = VL (α)(sin t)WR† ,
bottom-right = A2 (α)WR (eit cos t)WR† C(α) = VL (α)(cos t)VR (α)† ,
matching (9) identically.
(3) From (10), A1 A2 (α)† = (WL e−it WR† )(−iWR eit Dα† VL† ) = −iWL Dα† VL† . Since VL† v = e0 , we
have Dα† VL† = VL† (IN + (e−iα − 1)vv † ), yielding (12).
Before proving the general-n spectral-pairing theorem, we record an especially short, eigenvaluetracking-free proof for the landmark three-qubit case n = 3 (N = 4).
Proposition 3.4 (Elementary SU (4) Trace Proof for n = 3). For n = 3 (N = 4) and any
WL , VL ∈ U (4), there exists α∗ ∈ [0, 4π] such that the eigenvalues λ0 , λ1 , λ2 , λ3 of MA (α∗ ) =
−iWL Dα† ∗ VL† admit a balanced ordering with λ0 λ1 = λ2 λ3 .
7


Proof. Choose any fourth root d0 := (det MA (0))−1/4 and define the continuous SU (4)-valued
path
Ms (α) := eiα/4 d0 MA (α),
α ∈ [0, 4π].
†
Since det MA (α) = e−iα det MA (0), we have det Ms (α) = 1 for all α. At α = 4π, D4π
= I4 whereas
i(4π)/4
e
= −1, so Ms (4π) = −Ms (0). Therefore the continuous real function f (α) := Im Tr(Ms (α))
satisfies f (4π) = −f (0). By the Intermediate Value Theorem, there exists α∗ ∈ [0, 4π] with
Im Tr(Ms (α∗ )) = 0. By Lemma 2.1, the eigenvalues of Ms (α∗ ) pair as µ0 µ1 = µ2 µ3 = 1, and
∗
∗
rescaling back by e−iα /4 d−1
0 gives λ0 λ1 = λ2 λ3 for MA (α ).

We now generalize Proposition 3.4 unconditionally to every n ≥ 3 (N = 2n−1 ≥ 4) and every
possible eigenvalue degeneracy.
Theorem 3.5 (Universal Krylov-Aware Balanced Eigenphase Pairing for All n ≥ 3). Let N =
2n−1 ≥ 4 (n ≥ 3) and let MA (α) = U0 (IN + (e−iα − 1)vv † ) be as in (12) with U0 ∈ U (N ) and
∥v∥ = 1. Then there exist α∗ ∈ R, a unitary eigenbasis VA ∈ U (N ) diagonalizing MA (α∗ ) =
VA diag(e2id0 , . . . , e2idN −1 )VA† , and unwrapped real half-angles d0 , . . . , dN −1 ∈ R such that the
most-significant Walsh-Hadamard coefficient vanishes identically:




N/2−1

N
−1
X
1  X
aN/2 :=
dk −
dk  = 0.
N
k=0
k=N/2

(13)

Proof. Let K := span{v, U0 v, U02 v, . . . } ⊆ CN be the cyclic Krylov subspace generated by (U0 , v),
and let r := dim K ∈ {1, . . . , N }. Because U0 is unitary, both K and K⊥ are U0 -invariant, and
since v ∈ K, MA (α) is block-diagonal with respect to CN = K ⊕ K⊥ :
MA (α)|K⊥ = U0 |K⊥

(constant in α),

UK (α) := MA (α)|K = UK (0) Ir + (e−iα − 1)vv † .


Hence the N −r eigenvalues on K⊥ are completely frozen; let their fixed phases be η0 , . . . , ηN −r−1 ∈
[0, 2π).
On K, UK (0) is a unitary operator with a cyclic vector v, so its minimal polynomial equals
its characteristic polynomial. Therefore UK (0) has r strictly distinct eigenvalues eiγ0 , . . . , eiγr−1
(ordered 0 ≤ γ0 < γ1 < · · · < γr−1 < 2π, with γr := γ0 + 2π) and orthonormal eigenvectors
P
w0 , . . . , wr−1 with strictly positive weights cj := |⟨wj , v⟩|2 > 0 satisfying r−1
j=0 cj = 1.
iθ
iγ
j
By the matrix determinant lemma, for α ∈ (0, 2π) and e ∈
/ {e },


det UK (α) − eiθ Ir


r−1
X



cj eiγj 
.
= det UK (0) − eiθ Ir 1 + (e−iα − 1)
eiγj − eiθ
j=0


P
γ −θ
eiγj
= 12 1 − i cot j2 , j cj = 1, and e−iα1 −1 + 12 =
eiγj −eiθ
i
α
iθ
2 cot 2 reduces the characteristic equation det(UK (α) − e Ir ) = 0 to the exact Cayley-transform

Substituting the elementary identities
secular equation

r−1
X


γj − θ
g(θ) :=
cj cot
2
j=0


α
.
2

 

= cot

(14)

γ −θ 

2 j
On each open interval (γk , γk+1 ), we have g ′ (θ) = 12 r−1
> 0, with limθ→γ + g(θ) =
j=0 cj csc
2
k
−∞ and limθ→γ − g(θ) = +∞. By the Implicit Function Theorem, (14) has a unique C ∞ root

P

k+1

in each interval (γk , γk+1 ) with derivative − 12 csc2 (α/2)/g ′ (θ) < 0; for α ∈ (0, 2π), the root in
(γk , γk+1 ) tracks ϕk+1 (α) for 0 ≤ k ≤ r − 2 and ϕ0 (α) + 2π for k = r − 1. Near α ∈ 2πZ,
rewriting (14) in the regular form tan(α/2) g(θ) = 1 (with (θ − γk )g(θ) → −2ck as θ → γk ) shows
that each curve extends C ∞ smoothly across α ∈ 2πZ with ϕ′k (0) = −ck < 0. This yields r strictly

8


decreasing C ∞ eigenphase curves ϕ0 (α) < ϕ1 (α) < · · · < ϕr−1 (α) < ϕ0 (α) + 2π with ϕk (0) = γk
that never collide and satisfy the exact cyclic shift identity
ϕ0 (α + 2π) = ϕr−1 (α) − 2π,

ϕk (α + 2π) = ϕk−1 (α)

(1 ≤ k ≤ r − 1).

(15)

The cyclic shift (15) also follows directly, without the local analysis near α ∈ 2πZ, from three facts:
UK (α) is 2π-periodic in α, so {eiϕk (α+2π) } = {eiϕk (α) }; the curves never collide and keep their cyclic
P
P
order; and the determinant identity det UK (α) = e−iα det UK (0) forces k ϕk (α) = k γk − α
P
Pr−1
by continuity, which fixes the shift to one index. In particular, r−1
k=0 ϕk (α) =
k=0 γk − α and
ϕk (2πr) = ϕk (0) − 2π for every k = 0, . . . , r − 1.
We now split into two exhaustive cases to obtain a balanced partition P ⊔ Q = {0, . . . , N − 1}
P
P
(|P | = |Q| = N/2) and an angle α∗ whose eigenphases satisfy j∈P θj (α∗ ) − j∈Q θj (α∗ ) ∈ 2πZ.
Case 1: 1 ≤ r < N . Set h := N/2 ≥ 2. Since r ≥ 1 and r < 2h, we can choose an integer p
satisfying 0 ≤ p ≤ h, 0 ≤ r − p ≤ h, and r ̸= 2p (explicitly, p = r if r ≤ h, and p = h if r > h).
Assign the first p moving curves ϕ0 , . . . , ϕp−1 together with h − p frozen phases η0 , . . . , ηh−p−1 to
P , and the remaining r − p moving curves and N − r − (h − p) = h − (r − p) frozen phases to Q.
The continuous real function
q(α) :=

p−1
X

r−1
X

ϕj (α) −

j=0

ϕj (α) +

j=p

h−p−1
X
j=0

ηj −

NX
−r−1

ηj

j=h−p

satisfies q(2πr) − q(0) = −2πp − (−2π)(r − p) = 2π(r − 2p). Since |r − 2p| ≥ 1, the image q([0, 2πr])
is a closed interval of length at least 2π, so by the Intermediate Value Theorem there exists
α∗ ∈ [0, 2πr] with q(α∗ ) ∈ 2πZ.
Case 2: r = N . Since N = 2n−1 is a multiple of 4 for all n ≥ 3, group the N moving curves into
N/2 consecutive pairs and define the alternating-pair sum
N/2−1

S2 (α) :=

X

(−1)j ϕ2j (α) + ϕ2j+1 (α) .


j=0

Applying (15) twice (from α = 0 to α = 4π) shifts every index downward by 2 with period wrap
−2π on the first pair: ϕ0 (4π) = ϕN −2 (0) − 2π, ϕ1 (4π) = ϕN −1 (0) − 2π, and ϕk (4π) = ϕk−2 (0) for
2 ≤ k ≤ N − 1. Because N/2 is even, the final pair (ϕN −2 , ϕN −1 ) carries sign −1 in S2 (0) and +1
in S2 (4π), while every earlier pair flips sign:
N/2−2

S2 (4π) = (ϕN −2 (0) + ϕN −1 (0) − 4π) −

X

(−1)j ϕ2j (0) + ϕ2j+1 (0) = −S2 (0) − 4π.


j=0

Hence the continuous function F2 (α) := S2 (α)+2π satisfies F2 (4π) = −F2 (0). By the Intermediate
Value Theorem, there exists α∗ ∈ [0, 4π] with F2 (α∗ ) = 0, i.e., S2 (α∗ ) = −2π ∈ 2πZ. Assigning
pairs with even j to P and odd j to Q gives |P | = |Q| = N/2.
Unwrapped half-angle construction. In both cases, order the eigenvectors of MA (α∗ ) so that
the N/2 eigenvalues in P occupy indices 0, . . . , N/2−1 and those in Q occupy indices N/2, . . . , N −1,
PN/2−1
P −1
with unwrapped eigenphases θ0 , . . . , θN −1 ∈ R satisfying k=0 θk − N
k=N/2 θk = 2πm for some
integer m ∈ Z. Set d0 := θ0 /2 − mπ and dk := θk /2 for 1 ≤ k ≤ N − 1. Then e2id0 = eiθ0 −2imπ =
eiθ0 , so MA (α∗ ) = VA diag(e2id0 , . . . , e2idN −1 )VA† holds identically, and
N/2−1

X
k=0

dk −

N
−1
X

1
dk = (2πm) − mπ = 0,
2
k=N/2

proving (13).
9


Remark 3.6 (Implementation Heuristic: Closed-Form Eigenphase Unwrapping). This remark
concerns only the numerical implementation and is not used in any proof. In numerical compilation,
the continuous curves ϕk (α) on K need not be tracked by step-marching. Letting 0 ≤ ψ0 (α) < · · · <
ψr−1 (α) < 2π denote the sorted eigenphases of UK (α) measured from a branch cut ϕcut placed at
P
P
the midpoint of the largest spectral gap of UK (0), strict monotonicity and k ϕk (α) = k ϕk (0)−α
suggest the following one-line estimate of the integer wrap count, which we use in the compiler
but do not prove correct in general (the compiler verifies every output circuit by direct matrix
multiplication, so an incorrect wrap count would be detected rather than silently accepted):
j=0 ψj (α) −

Pr−1

m(α) = round

j=0 ψj (0) + α

Pr−1

!

,

2π

k − m(α)
+ ϕcut .
ϕk (α) = ψ(k−m(α)) mod r (α) + 2π
r


4

Gray-Code Dual-CZ Absorption and Recursive Synthesis

Let m = n − 1 ≥ 2 and N = 2m . Define the Walsh-Hadamard transform of the angle vector
d = (d0 , . . . , dN −1 ) ∈ RN by
ak :=

−1
1 NX
(−1)⟨k,x⟩ dx
N x=0

(0 ≤ k < N ),

so

dx =

N
−1
X

ak (−1)⟨k,x⟩ ,

k=0

where ⟨k, x⟩ := popcount(k & x) mod 2. Note that for k = 2m−1 = N/2 (the MSB mask),
(−1)⟨N/2,x⟩ equals +1 for 0 ≤ x < N/2 and −1 for N/2 ≤ x < N , so aN/2 matches (13) exactly.
Let gi := i ⊕ ⌊i/2⌋ (0 ≤ i < N ) be the binary reflected Gray code.
Lemma 4.1 (Universal Gray-Code Penultimate Mask). For every m ≥ 2 and N = 2m :
1. gN −1 = 2m−1 (Hamming weight 1: only bit m − 1 is set).
2. gN −2 = 2m−1 + 1 (Hamming weight 2: precisely bits m − 1 and 0 are set).
Proof. In m-bit binary, N − 1 = (11 · · · 11)2 and ⌊(N − 1)/2⌋ = (011 · · · 1)2 , so their bitwise XOR
is (100 · · · 00)2 = 2m−1 . Similarly, N − 2 = (11 · · · 10)2 and ⌊(N − 2)/2⌋ = (011 · · · 1)2 , so their
bitwise XOR is (100 · · · 01)2 = 2m−1 + 1.
Theorem 4.2 ((2n−1 −2)-CNOT + Dual-CZ Multiplexer Identity). Let n ≥ 3, m = n−1, N = 2m ,
and let d ∈ RN satisfy aN/2 = 0. Let q(b) := m − b ∈ {1, . . . , m} denote the qubit corresponding to
bit b of x (so bit m − 1 is qubit 1, and bit 0 is qubit n − 1). Define the (N − 2)-CNOT circuit
Ucore := Rz (−2ag0 )0 CXc0 →0 Rz (−2ag1 )0 CXc1 →0 · · · CXcN −3 →0 Rz (−2agN −2 )0 ,

(16)

where ci := q(log2 (gi ⊕ gi+1 )) is the control qubit where gi and gi+1 differ. Then:
F0n−1 (Rz )(d) = Ucore · CX1→0 CX(n−1)→0 ,

(17)

and conjugating the trailing dual-CNOT pair through H0 = H ⊗ IN yields the exact block-diagonal
gate

(H ⊗ IN ) CX1→0 CX(n−1)→0 (H ⊗ IN ) = CZ1,0 CZ(n−1),0 = diag IN , Z1 Zn−1 ,
(18)
where Z1 Zn−1 acts on qubits 1 and n − 1 of the (n − 1)-qubit register.
Proof. In the standard Gray-code synthesis of F0n−1 (Rz )(d) [11, 15],
F0n−1 (Rz )(d) =

NY
−2

!

Rz (−2agi )0 CXci →0 Rz (−2agN −1 )0 CXcN −1 →0 ,

i=0

10


where the parity of qubit 0 upon reaching step i (acting from left to right on a computational
basis state on the left, or equivalently reading right-to-left) tracks q0 ⊕ ⟨gi , x⟩. By Lemma 4.1(1),
gN −1 = 2m−1 = N/2. Since aN/2 = 0, the final rotation Rz (−2agN −1 )0 = I2N drops out identically.
The two remaining trailing CNOTs CXcN −2 →0 and CXcN −1 →0 correspond to the two bit flips
from gN −2 to gN −1 and from gN −1 back to g0 = 0; because CNOTs with the same target qubit
0 commute and square to I, their product flips qubit 0 according to the mask gN −2 = 2m−1 + 1
(Lemma 4.1(2)), which is precisely CX1→0 CX(n−1)→0 . Thus (17) holds, with Ucore containing
exactly N − 2 CNOT gates. Finally, since H0 CXc→0 H0 = CZc,0 = diag(IN , Zc ) and H02 = I2N ,
H0 CX1→0 CX(n−1)→0 H0 = (H0 CX1→0 H0 )(H0 CX(n−1)→0 H0 )
= diag(IN , Z1 ) diag(IN , Zn−1 ) = diag(IN , Z1 Zn−1 ),
establishing (18).
Lemma 4.3 (Commutation of Left Pre-Rotation with Migrating Diagonals). For every n ≥ 3,
every u1 ∈ SU (2), and every diagonal (n − 1)-qubit unitary Dn−1 ∈ U (2n−1 ),
(u†1 ⊗ I2n−1 )(I2 ⊗ Dn−1 ) = (I2 ⊗ Dn−1 )(u†1 ⊗ I2n−1 ),

(19)

and I2 ⊗ Dn−1 is a diagonal n-qubit unitary.
Proof. Both sides equal u†1 ⊗Dn−1 by the mixed-product property of tensor products, and I2 ⊗Dn−1
is diagonal because both tensor factors are diagonal.
Proof of Theorem 1.1. We prove by induction on n ≥ 2 that every U ∈ U (2n ) admits:
1. an exact synthesis using at most cn CNOT gates, and
e using at most cn − 1 CNOT gates,
2. an exact synthesis up to a left diagonal factor U = Dleft U

where c2 = 3 and cn = 4cn−1 + 3 · 2n−1 − 6 for n ≥ 3.
Base case n = 2. Every U ∈ U (4) can be synthesized with at most 3 CNOTs [18, 20], and up to
a left diagonal Dϕ = exp(−iϕZ ⊗ Z) with at most 2 = c2 − 1 CNOTs by Theorem 2.2.
Inductive step (n − 1 → n, n ≥ 3). Let U ∈ U (2n ) and N = 2n−1 . By Lemma 3.1, choose
u1 ∈ SU (2) so that U ′ = (u1 ⊗IN )U has sin t0 = 0. By Lemma 3.3 and Theorem 3.5, choose α∗ ∈ R
2V†
so that U ′ admits the exact Block-ZXZ factorization (11) with MA (α∗ ) = A1 A2 (α∗ )† = VA DA
A
N
and unwrapped half-angles dA ∈ R satisfying aN/2 (dA ) = 0. Demultiplexing diag(A1 , A2 (α∗ ))
and diag(IN , C(α∗ )) yields
diag(A1 , A2 (α∗ )) = (I2 ⊗ VA )F0n−1 (Rz )(dA )(I2 ⊗ WA ),
diag(IN , C(α∗ )) = (I2 ⊗ VC )F0n−1 (Rz )(dC )(I2 ⊗ WC ),
† †
† †
where WA = DA
VA A1 ∈ U (N ) and WC = DC
VC ∈ U (N ).
n−1
Applying Theorem 4.2 to F0 (Rz )(dA ) gives F0n−1 (Rz )(dA ) = UMA CXtrail , where UMA uses
N −2 CNOTs and CXtrail = CX1→0 CX(n−1)→0 . Because (I2 ⊗WA ) acts only on qubits 1, . . . , n−1,
it commutes identically with H0 = H ⊗ IN , yielding

F0n−1 (Rz )(dA )(I2 ⊗ WA )H0 = UMA CXtrail H0 (I2 ⊗ WA ) = UMA H0 diag(IN , Z1 Zn−1 )(I2 ⊗ WA ).
Symmetrically, on the right multiplexor MC , reversing the standard Gray-code synthesis (as in
Krol and Al-Ars [9]) writes F0n−1 (Rz )(dC ) = CX1→0 UMC with N − 1 CNOTs in UMC ; commuting
(I2 ⊗ VC ) leftward past H0 gives
H0 (I2 ⊗ VC )F0n−1 (Rz )(dC ) = (I2 ⊗ VC )H0 CX1→0 UMC = (I2 ⊗ VC ) diag(IN , Z1 )H0 UMC .
11


Merging all central factors between the two H0 gates yields a single multiplexed (n − 1)-qubit
e0 , B
e1 ) with
operator diag(B
e0 := WA VC ,
B

e1 := (Z1 Zn−1 ) WA BVC Z1 .
B

e0 , B
e1 ) = (I2 ⊗ VB )F n−1 (Rz )(dB )(I2 ⊗ WB ) uses N CNOTs for the central
Demultiplexing diag(B
0
multiplexer MB . Thus U decomposes as

U = (u†1 ⊗ IN )(I2 ⊗ VA ) UMA H0 (I2 ⊗ VB ) UMB (I2 ⊗ WB ) H0 UMC (I2 ⊗ WC ),

(20)

where UMA , UMB , and UMC use N −2, N , and N −1 CNOTs respectively (total 3N −3 = 3·2n−1 −3
CNOTs for the three multiplexors).
Now invoke the inductive hypothesis on the four (n − 1)-qubit unitaries from right to left,
migrating left diagonals:
fC using at most cn−1 − 1 CNOTs. Since I2 ⊗ D1 acts only on qubits
• Synthesize WC = D1 W
1, . . . , n − 1 and is diagonal, it commutes identically with UMC (whose gates are Rz on qubit
0 and CNOTs controlled by qubits 1, . . . , n − 1 targeting qubit 0) and with H0 , merging into
WB D1 .
fB using at most cn−1 − 1 CNOTs; I2 ⊗ D2 commutes identically
• Synthesize WB D1 = D2 W
across UMB and merges into VB D2 .

• Synthesize VB D2 = D3 VeB using at most cn−1 − 1 CNOTs; I2 ⊗ D3 commutes identically
across H0 and UMA and merges into VA D3 .
• Finally, synthesize VA D3 using at most cn−1 CNOTs (for full synthesis of U ), OR synthesize
VA D3 = D4 VeA using at most cn−1 − 1 CNOTs (for synthesis of U up to a left diagonal). In
the latter case, by Lemma 4.3, (u†1 ⊗ IN )(I2 ⊗ D4 ) = (I2 ⊗ D4 )(u†1 ⊗ IN ), so Dleft := I2 ⊗ D4
exits cleanly as a diagonal n-qubit unitary on the far left of U .
Summing CNOT counts gives
cn ≤ cn−1 + 3(cn−1 − 1) + (N − 2) + N + (N − 1) = 4cn−1 + 3 · 2n−1 − 6
(and cn − 1 up to a left diagonal). Unrolling cn = 4cn−1 + 3 · 2n−1 − 6 from c2 = 3 yields
cn = 4n−2 c2 + 3 · 2n−1

n−3
X
j=0

2j − 6

n−3
X
j=0

4j =

3 n 3 n 3 n
7
3
4 + 4 − 2 − 2(4n−2 − 1) = 4n − 2n + 2.
16
8
2
16
2
n−2 −1

22
21 n
5
4
Subtracting from (2) gives cKA
n − cn = ( 48 − 48 )4 + ( 3 − 2) =
for all n ≥ 3.

3

, which is strictly positive

Remark 4.4 (Conditional Consequence of the Dong and Fan Claim for n ≥ 4). The inductive
step uses the four (n − 1)-qubit unitaries VA , VB , WB , and WC only as black boxes, and the
three multiplexors in (20) cost 3 · 2n−1 − 3 CNOTs regardless of how these blocks are synthesized.
Hence any exact synthesis of every element of U (2n−1 ) with bn−1 CNOTs gives, without diagonal
migration, bn ≤ 4bn−1 + 3 · 2n−1 − 3. If the claim of Dong and Fan [4] that b3 = 14 suffices is
3 n
n
correct, iterating from n = 3 gives the existence bound bn ≤ 25
64 4 − 2 2 + 1 for n ≥ 3 (77, 353,
75
84
and 1505 CNOTs for n = 4, 5, 6), whose leading constant 192
is below our 192
. This bound inherits
the computer-assisted existence character of its three-qubit input, so it does not come with a
practical algorithm for the three-qubit angles. We record it only as a conditional consequence and
do not claim it as a result of this paper.
We also record a restricted-class observation on the central multiplexor MB (which is not
adjacent to H0 ) for n = 3. It applies only to circuits built from Rz rotations on qubit 0 and
CNOTs targeting qubit 0 that use both controls, and is not a general lower bound on the cost of
MB .
12


Proposition 4.5 (Restricted-Class Parity Observation). Any circuit realizing a three-qubit multiplexed Rz gate F02 (Rz )(d) using only Rz rotations on qubit 0 and CNOTs from {CX1→0 , CX2→0 }
that uses at least one CX1→0 and at least one CX2→0 requires at least 4 CNOT gates.
Proof. To restore qubit 0 from q0 ⊕ c1 q1 ⊕ c2 q2 back to q0 for all (q1 , q2 ) ∈ {0, 1}2 , both the count
c1 of CX1→0 gates and the count c2 of CX2→0 gates must be even. Since c1 ≥ 1 and c2 ≥ 1, we
have c1 ≥ 2 and c2 ≥ 2, hence c1 + c2 ≥ 4.

5

Four-Layer Verification and Empirical 16-CNOT Observation

The proofs in Sections 2 through 4 are complete as written. To guard against sign-convention slips,
indexing errors, and degenerate-spectrum loopholes, we added three complementary checks (exact
certificates, a gate-level compiler with pytest, and a deliberately narrow Lean development), plus
reproducible packaging. These checks support the analytic proofs but do not replace them; in
particular, the Lean development does not formalize the continuous synthesis theorem.

5.1

Layer 1: Exact Zero-Float Certificates over Q(i,

√

2)

The self-auditing Python verifier scripts/verify_zero_float.py contains strictly zero floatingpoint literals, zero float()/complex() calls, and zero floating-point
module imports (verified by
√
AST inspection: AST=(0,0,0)). Using exact arithmetic in Q(i, 2), it generates and verifies nine
SHA-256-indexed certificates (C01 through C09):
• C01: Exact matrix-level verification of Theorem 4.2 for n = 3 (8 × 8, 2 CNOTs), n = 4
(16 × 16, 6 CNOTs), and n = 5 (32 × 32, 14 CNOTs) using Pythagorean rational unit-circle
angles, plus g2m −2 = 2m−1 + 1 for 2 ≤ m ≤ 12.
• C02 and C03: Exact verification of Lemma 2.1 and the trace-shift identity (7) of Theorem 2.2
over exact rational SU (4) matrices.
• C04: Exact 8 × 8 matrix verification of the CS rank-1 gauge invariance (Lemma 3.3) and
exact 8 × 8 and 16 × 16 diagonal commutation (Lemma 4.3).
• C05: Exact rational verification of the Cayley-transform identity in (14), Krylov parity
existence (r ̸= 2p) for all N ∈ {4, 8, 16, 32, 64, 128} and 1 ≤ r < N , and the S2 sign-flip
identity for N ∈ {4, 8, 16, 32}.
• C06 and C07:
√ Exact rational recurrence and closed-form verification for 2 ≤ n ≤ 20, and
exact Q(i, 2) verification of the 2-CNOT KAK core (8) and 3-CNOT Vatan-Williams core.
√
• C08 and C09: Exact Q(i, 2) gate-level compilations of Toffoli (6 CNOTs), CCZ (6 CNOTs),
Fredkin (8 CNOTs; an exhibit only, since 7 CNOTs is known to suffice), and the 2-CNOT
dual-CZ core, plus negative controls (obstruction when aN/2 ∈
/ π2 Z, Proposition 4.5, and
SBM lower bounds (1)).

5.2

Layer 2: Literal Gate-Level Recursive Compiler Benchmarks

The standalone compiler scripts/compiler_nqubit.py implements Theorem 1.1 directly and
emits an explicit sequence of elementary ("U1", q, U) and ("CX", c, t) gates together with
the global phase, verified by direct 2n × 2n matrix multiplication (with strict unitarity checks
on every single-qubit gate). Table 2 reports reproducible benchmark results executed via
scripts/run_benchmarks.py and pytest -v -W error tests/test_suite.py (8/8 tests passing, zero warnings).

13


Table 2: Literal gate-level 2n × 2n verification of Theorem 1.1 (scripts/run_benchmarks.py
−4
and tests/test_suite.py). Adversarial U (8) covers I8 , e10 iH , Toffoli, Fredkin, QFT3 , CCZ,
SWAP01 , I2 ⊗ V4 , diagonal, and SO(8); adversarial U (16) covers I16 , CCCZ, C3 X, QFT4 , and
SO(16). Adversarial error entries are the pytest assertion thresholds for these specific inputs;
harder near-identity inputs can incur larger floating-point errors, e.g. of order 3 × 10−9 for n = 4
and ϵ = 10−7 (Remark 3.2).

5.3

Benchmark Suite

n

Cases

Max CNOTs

Bound cn

Max ∥Ucirc − U ∥F

Haar-random U (8)
Adversarial U (8) (10 edge cases)
Haar-random U (16)
Adversarial U (16) (5 edge cases)
Haar-random U (32)

3
3
4
4
5

100
10
20
5
3

18
18
90
90
402

18
18
90
90
402

3.92 × 10−13
< 1.00 × 10−11
5.46 × 10−13
< 1.00 × 10−10
1.27 × 10−12

Layer 3: Pure-Init Lean 4.36.0 Development and Its Scope

We state the scope of the Lean development precisely, because it is much narrower than the
analytic content of the paper. The development (lean/UniversalCNOT/) uses only the Lean
core library (no Mathlib), builds under lake build --wfail, and passes independent kernel
re-checking with lake env leanchecker --fresh UniversalCNOT. AuditAxioms.lean confirms
zero sorry, zero admit, zero custom axioms, and zero Classical.choice: each of the 24 audited
theorems depends only on (a subset of) propext and Quot.sound.
What Lean mechanizes. (i) The discrete CNOT-count recurrence cn = 4cn−1 + 3 · 2n−1 − 6
7 n
with c2 = 3 and its closed form 16
4 − 32 2n + 2 for all n ≥ 2 (stated as 16cn + 24 · 2n = 7 · 4n + 32
over N), the analogous recurrences for Krol and Al-Ars and for QSD, the exact saving (4n−2 − 1)/3,
strict improvement for all n ≥ 3, and the arithmetic comparison with the Kang and Oh closed
n
forms (the gap identity 192(cKO
n − cn ) = 4 + 128, together with the values 19, 92, and the
n = 5 tie with their conditional rate). (ii) The Gray-code mask combinatorics g2m −1 = 2m−1
and g2m −2 = 2m−1 + 1 for all m (Lemma 4.1). (iii) The dual-CX identities of Theorem 4.2
for n = 3 and n = 4 only, as phase-exponent identities on every computational basis state
with integer Walsh-Hadamard coefficients, plus the exact 8 × 8 integer-scaled matrix identity
H0 CX1→0 CX2→0 H0 = diag(I4 , Z1 Z2 ). (iv) The parity count behind Proposition 4.5, the two
finite combinatorial facts used in the proof of Theorem 3.5 (existence of p with p ≤ r, p ≤ N/2,
r ≤ p + N/2, and r =
̸ 2p for 1 ≤ r < N , and the alternating-pair sign flip of S2 for integer
phase lists), and the SBM lower-bound arithmetic. (v) Finite algebraic sanity identities over Z
and the Gaussian integers Z[i]: diagonal commutation of u ⊗ IN with I2 ⊗ diag(d) for 2 × 2 and
diagonal matrices with entries in Z[i]; termwise CS gauge invariance over Z[i]; the trace-shift
identity behind (7) for integer (cos 2ϕ, sin 2ϕ) placeholders; and the palindromic identities e3 = ē1 ,
Im e2 = 0 for unit-modulus Gaussian integers, which only covers eigenvalues in {±1, ±i}.
What Lean does not mechanize. The continuous and matrix-analytic parts of the argument
are proved analytically in Sections 2 through 4 and are checked numerically and with exact
certificates (Layers 1 and 2), but are not formalized in Lean. These include the CS decomposition,
the FTA pre-rotation (Lemma 3.1), the Block-ZXZ factorization (11) and the rank-1 formula (12),
the Makhlin conjugation and the 2-CNOT KAK core (Theorem 2.2), Lemma 2.1 over C, the IVT
and Krylov secular-equation analysis (Proposition 3.4 and Theorem 3.5), the dual-CX identity
for general n, and the synthesis theorem (Theorem 1.1) itself. The bundled Lean theorem
master_universal_cnot_theorem collects only the arithmetic and combinatorial items (i) to (iv).
Table 3 lists each Lean theorem with its exact formal scope.

14


Table 3: Pure-Init Lean 4.36.0 theorems (0 sorry, 0 Classical.choice) and the exact scope
of each. “Supports” means the Lean statement checks a discrete or finite ingredient of the cited
result, not the result itself.
Module

Theorem

Supports

Recurrence to closed form over N, ∀n ≥ 2
(count only)
exact_saving_vs_krol
Thm. 1.1
Saving (4n−2 − 1)/3 over Krol and Al-Ars,
∀n ≥ 2
cNew_lt_cKrol
Thm. 1.1
Strict inequality cn < cKA
n , ∀n ≥ 3
exact_saving_vs_qsd
Thm. 1.1
Saving 2(4n−2 − 1)/3 over QSD, ∀n ≥ 2
n
Closed-form gap 192(cKO
gap_vs_kang_oh_analytic
Eq. (3)
n − cn ) = 4 + 128
(arithmetic only)
cNew_lt_kang_oh_analytic, kang_oh_values Eq. (3)
Strict inequality; values 19, 92; n = 5 tie
gray_last_exact, gray_penultimate_exact Lem. 4.1
g2m −1 = 2m−1 , g2m −2 = 2m−1 + 1 (full
lemma)
phase_identity_3qubit_2cnot
Thm. 4.2
n = 3 only: phase exponents, integer
coefficients
phase_identity_4qubit_6cnot
Thm. 4.2
n = 4 only: phase exponents, integer
coefficients
hadamard_dual_cx_to_dual_cz
Eq. (18)
n = 3 only: 8 × 8 integer-scaled matrix
identity
parity_lower_bound_no_absorption
Prop. 4.5
Parity count on CX sequences
left_prerotation_commutes_with_diagonal Lem. 4.3
Entries in Z[i], any N (sanity identity)
cs_rank1_gauge_invariance_*
Lem. 3.3(1) Termwise identities over Z[i] at s0 = 0; not
the ZXZ factorization
su4_e3_eq_e1_conj, su4_e2_is_real
Lem. 2.1
Unit-modulus Gaussian integers only, i.e.
eigenvalues in {±1, ±i}
zz_absorption_trace_im_identity
Eq. (7)
Diagonal entries in Z[i], integer (c, s)
placeholders
(Z ⊗ Z)(Y ⊗ Y ) = (Y ⊗ Y )(Z ⊗ Z) over Z[i]
zz_commutes_yy
Thm. 2.2
krylov_valid_p_exists
Thm. 3.5
Integer p with p ≤ r, p ≤ N/2,
r ≤ p + N/2, r ̸= 2p (1 ≤ r < N )
s2Pairs_shift_sign_flip
Thm. 3.5
S2 sign flip for integer phase lists (r = N )
Thm. 1.1

RecurrenceBounds closed_form_cNew
RecurrenceBounds
RecurrenceBounds
RecurrenceBounds
RecurrenceBounds
RecurrenceBounds
GrayCodeDualCZ
GrayCodeDualCZ
GrayCodeDualCZ
GrayCodeDualCZ
GrayCodeDualCZ
BlockZXZGauge
BlockZXZGauge
SU4ConjugatePair
SU4ConjugatePair
SU4ConjugatePair
SU4ConjugatePair
SU4ConjugatePair

5.4

Exact formal scope in Lean

Empirical 16-CNOT Observation and Open Problems

In the three-qubit circuit (20), the 18 CNOTs are distributed across the seven blocks VA , MA ,
VB , MB , WB , MC , and WC with counts 3, 2, 2, 4, 2, 3, and 2, respectively. Our unconditional
theorem uses only the left single-qubit pre-rotation u1 ∈ SU (2) (zero CNOTs) to reduce MA
from 3 to 2 CNOTs. Adding a zero-CNOT single-qubit post-rotation (v1 ⊗ I4 ) on the right gives
additional single-qubit freedom. Heuristically, (u1 , v1 ) modulo the irrelevant phases spans four
real parameters, although the condition det Y1′ = 0 of Lemma 3.1 already constrains u1 , so this
count is only a motivation for the experiment below and not part of any argument. Meanwhile,
reducing both MC from 3 to 2 CNOTs (via dual-CZ absorption when C has conjugate-paired
eigenvalues) and the leftmost two-qubit gate VA D3 from 3 to 2 CNOTs (via a vanishing KAK
coordinate mod π/2) imposes only three real scalar equations (for MA , MC , and VA D3 ).
Using our empirical Nelder-Mead probe (routine probe_16_cnot_empirical inside the compiler module scripts/compiler_nqubit.py), optimizing over these four single-qubit angles
simultaneously drove all three scalar residuals to zero on 20/20 Haar-random U ∈ U (8) matrices
(maximum combined residual 7.01×10−13 ), corresponding to a (2, 2, 2, 4, 2, 2, 2) breakdown totaling
16 CNOT gates within our structured Block-ZXZ circuit family.
This observation should be read against existing real-gate, numerical, and concurrent results.
For real gates, Wei and Di [21] proved a 16-CNOT bound for SO(8), which Pawlowski [12]
improved to 14 CNOTs. For general complex U (8), Madden and Simonetto [10] conjectured that
14-CNOT sequential and alternating layouts are universal; Rakyta and Zimborás [13] reported
numerical decompositions with 15 CNOTs (and 63 CNOTs for four qubits) at high numerical
accuracy, using sequential optimization over a pre-designed circuit template; and Ashhab et
al. [1], optimizing over all 314 CNOT configurations, obtained numerical evidence that 14 CNOTs
suffice for random three-qubit unitaries. The numerical state of the art for U (8) is therefore 14
15


CNOTs, equal to the lower bound, and the concurrent preprint of Dong and Fan [4] claims a
computer-assisted existence proof of the same count for every U ∈ U (8). Our 16-CNOT probe
thus improves neither the numerical state of the art nor the claimed exact three-qubit count. Its
interest is structural: it suggests that the specific gauge freedom of Section 3, extended by one
right single-qubit rotation, might suffice for an explicit constructive 16-CNOT synthesis within
the Block-ZXZ family.
We emphasize that this 16-CNOT (and intermediate 17-CNOT) reduction is reported strictly
as an empirical generic phenomenon, not an unconditional theorem: at highly symmetric points
with multiple vanishing CS angles such as CCZ (which itself needs only 6 CNOTs), fixed-gauge
CS decompositions without exploiting the extra degenerate gauge phases stall at nonzero pairing
gap, and a global topological proof covering all of U (8) without exceptions remains open.
Conjecture 5.1 (17-CNOT and 16-CNOT Universal Three-Qubit Synthesis within the Block-ZXZ
Family). Every U ∈ U (8) admits an exact circuit of the Block-ZXZ form (20), with one additional
right single-qubit rotation (v1 ⊗ I4 ), using at most 16 CNOT gates (and in particular at most
17 CNOTs via simultaneous dual-CZ absorption on both MA and MC ). If the 17-CNOT dualouter-multiplexor reduction holds recursively for all n ≥ 3 (cn ≤ 4cn−1 + 3 · 2n−1 − 7), it would
5 n
further lower the best explicitly constructive asymptotic upper bound to 12
4 − 32 2n + 73 , which
41
would also improve on the conditional 96 rate of Kang and Oh [6]. Kang and Oh also describe a
5
further optimized heuristic variant whose cost estimate has the same leading constant 12
(their
5 n
3 n
4
bound ≥ 12 4 − 4 2 − n + 3 , with Haar-random average counts such as 399.13 at n = 5); like our
conjecture, it is not a proven worst-case bound. Since 14 < 16, the claim of Dong and Fan [4], if
correct, already implies that 16 CNOTs suffice for U (8) in general; the content of the conjecture is
that the explicit Block-ZXZ family achieves this count.

References
[1] S. Ashhab, N. Yamamoto, F. Yoshihara, and K. Semba, Numerical analysis of quantum
circuits for state preparation and unitary operator synthesis, Physical Review A 106 (2022),
022426; arXiv:2204.13524.
[2] A. Barenco, C. H. Bennett, R. Cleve, D. P. DiVincenzo, N. Margolus, P. Shor, T. Sleator,
J. A. Smolin, and H. Weinfurter, Elementary gates for quantum computation, Physical Review
A 52 (1995), 3457.
[3] A. De Vos and S. De Baerdemacker, Block-ZXZ synthesis of an arbitrary quantum circuit,
Physical Review A 94 (2016), 052317; arXiv:1512.07240.
[4] Z. Dong and X. Fan, The exact CNOT count for three-qubit unitaries, preprint, Zenodo (17
December 2026), doi:10.5281/zenodo.25332391.
[5] H. Führ and Z. Rzeszotnik, A note on factoring unitary matrices, Linear Algebra and its
Applications 547 (2018), 32.
[6] C.-G. Kang and H. Oh, Quantum circuit synthesis for unitaries via the quantum multiplicative
inverse eigenvalue problem, arXiv:2611.37362v2 (v1 27 November 2026; v2 4 December 2026).
[7] K. Kottmann, D. Wierichs, G. Alonso-Linaje, and N. Killoran, Parameter-optimal unitary
synthesis with flag decompositions, arXiv:2603.20376 (2026).
[8] B. Kraus and J. I. Cirac, Optimal creation of entanglement using a two-qubit gate, Physical
Review A 63 (2001), 062309.
[9] A. M. Krol and Z. Al-Ars, Beyond quantum Shannon decomposition: Circuit construction
for n-qubit gates based on block-ZXZ decomposition, Physical Review Applied 22 (2024),
034019; arXiv:2403.13692.
16


[10] L. Madden and A. Simonetto, Best approximate quantum compiling problems, ACM Transactions on Quantum Computing 3(2) (2022), Article 7; arXiv:2106.05649.
[11] M. Möttönen, J. J. Vartiainen, V. Bergholm, and M. M. Salomaa, Quantum circuits for
general multiqubit gates, Physical Review Letters 93 (2004), 130502.
[12] B. Pawlowski, Real 3-qubit gate decompositions via triality, arXiv:2512.18049 (2025).
[13] P. Rakyta and Z. Zimborás, Approaching the theoretical limit in quantum gate decomposition,
Quantum 6 (2022), 710; arXiv:2109.06770.
[14] N. Guo et al., Quantum Information and Quantum Computation Open Problems (QIQCOP),
Problem op_8cd24cb9148d9dab: Exact CNOT count for arbitrary three-qubit unitaries,
https://github.com/Naixu-Guo/quantum-open-problems (accessed December 2026).
[15] V. V. Shende, S. S. Bullock, and I. L. Markov, Synthesis of quantum-logic circuits, IEEE
Transactions on Computer-Aided Design of Integrated Circuits and Systems 25 (2006), 1000.
[16] V. V. Shende, S. S. Bullock, and I. L. Markov, Recognizing small-circuit structure in two-qubit
operators, Physical Review A 70 (2004), 012310.
[17] V. V. Shende, I. L. Markov, and S. S. Bullock, Minimal universal two-qubit controlled-NOTbased circuits, Physical Review A 69 (2004), 062321.
[18] F. Vatan and C. Williams, Optimal quantum circuits for general two-qubit gates, Physical
Review A 69 (2004), 032315.
[19] F. Vatan and C. Williams, Realization of a general three-qubit quantum gate, arXiv:quantph/0401178 (2004).
[20] G. Vidal and C. M. Dawson, Universal quantum circuit for two-qubit transformations with
three controlled-NOT gates, Physical Review A 69 (2004), 010301(R).
[21] H.-R. Wei and Y.-M. Di, Decomposition of orthogonal matrix and synthesis of two-qubit
and three-qubit orthogonal gates, Quantum Information and Computation 12 (2012), 262;
arXiv:1203.0722.

17
