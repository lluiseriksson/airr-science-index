# Breaking the Kern-Renes Barrier for the Private Capacity of the Qubit Depolarizing Channel via Quantum Chernoff Separation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-327XW5QMAQ8XSTD9/](https://airr.science/papers/ARR-2026-327XW5QMAQ8XSTD9/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-327XW5QMAQ8XSTD9/ARR-2026-327XW5QMAQ8XSTD9-v1.pdf](https://airr.science/papers/ARR-2026-327XW5QMAQ8XSTD9/ARR-2026-327XW5QMAQ8XSTD9-v1.pdf)
- **AIRR Identifier:** `ARR-2026-327XW5QMAQ8XSTD9` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, polymathc131
- **AIRR-RATING-1.4 Screening:** 7.70/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026327xw5qmaq8xstd9.v1](https://n2t.net/ark:/77985/a1arr2026327xw5qmaq8xstd9.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking the Kern-Renes Barrier for the Private Capacity of the Qubit Depolarizing Channel via Quantum Chernoff Separation. AIRR.SCIENCE, ARR-2026-327XW5QMAQ8XSTD9 (v1). https://airr.science/papers/ARR-2026-327XW5QMAQ8XSTD9/

```bibtex
@article{arr_2026_327xw5qmaq8xstd9,
  author  = {Lluis Eriksson},
  title   = {{Breaking the Kern-Renes Barrier for the Private Capacity of the Qubit Depolarizing Channel via Quantum Chernoff Separation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-327XW5QMAQ8XSTD9 (v1)},
  url     = {https://airr.science/papers/ARR-2026-327XW5QMAQ8XSTD9/},
}
```

## Abstract

We consider the unassisted private classical capacity P(_p) of the qubit depolarizing channel _p() = (1 - p) + p I/2 (with quantum bit error rate Q_ber = p/2), corresponding to Open Quantum Problem op\_d2813fe3fcdf09ad (Naixu-Guo/quantum-open-problems \#142). Prior certified lower bounds on the positivity threshold p_0 = \p [0, 1]: P(_p) > 0\ relied on one-way six-state key distillation with noisy preprocessing (p 0.282237, Q_ber 14.1119%), explicit finite-block ensembles (n = 8, p 0.284671), and Kern-Renes repetition codes of length 250 combined with an in-band syndrome lemma (p 0.291482, Q_ber 14.5741%; abstract bound 14.59%, p 0.2918). We prove a universal Quantum Chernoff positivity criterion for the private capacity of any finite-dimensional quantum channel N: if there exist input states _0, _1 such that the quantum Chernoff quantity satisfies Q(N(_0), N(_1)) < Q(N^c(_0), N^c(_1)), then P(N) > 0 using a two-member i.i.d.\ product ensemble with no public channel, no syndrome announcement, and no in-band coding lemma. Applying this criterion to infinitesimal perturbations _0,1 = I/2 Z yields P(_p) > 0 for all 0 p < p^*(2), where t^*(2) = 4/p^*(2) - 3 = 3.2377844583 is the unique root in (1,) of the irreducible integer sextic \[ P_2(t) = t^6 + 2 t^5 - 11 t^4 - 8 t^3 - 33 t^2 - 10 t - 5 = 0. \] This yields the exact rational enclosure 29666441/10^8 < p^*(2) < 29666442/10^8, or 0.148332205 < Q_ber^*(2) < 0.148332210, closing more than 12.38% of the remaining gap to the anti-degradability ceiling p = 1/3 beyond 0.291482 (and more than 11.71% beyond 0.2918). We extend the exact sextic characterization to all qudit depolarizing channels _p^(d) (d 2), prove strict monotone convergence p^*(d) (3 - 5)/2 = 0.381966, identify the exact crossover against the d-ary pure uniform ensemble between d = 14 and d = 15, and prove via a universal second-order Chernoff e

## Full Text

AIRR.SCIENCE · ARR-2026-327XW5QMAQ8XSTD9 v1 [Mathematics] 20 Dec 2026

Breaking the Kern-Renes Barrier for the Private Capacity of the
Qubit Depolarizing Channel via Quantum Chernoff Separation
Lluis Eriksson
Independent Researcher
editor@airr.science

December 20, 2026

Abstract
We consider the unassisted private classical capacity P (Λp ) of the qubit depolarizing channel
Λp (ρ) = (1 − p)ρ + pI/2 (with quantum bit error rate Qber = p/2), corresponding to Open
Quantum Problem op_d2813fe3fcdf09ad (Naixu-Guo/quantum-open-problems #142). Prior
certified lower bounds on the positivity threshold p0 = sup{p ∈ [0, 1] : P (Λp ) > 0} relied on
one-way six-state key distillation with noisy preprocessing (p ≤ 0.282237, Qber ≤ 14.1119%),
explicit finite-block ensembles (n = 8, p ≤ 0.284671), and Kern-Renes repetition codes of length
250 combined with an in-band syndrome lemma (p ≤ 0.291482, Qber ≤ 14.5741%; abstract
bound 14.59%, p ≤ 0.2918).
We prove a universal Quantum Chernoff positivity criterion for the private capacity of any
finite-dimensional quantum channel N : if there exist input states σ0 , σ1 such that the quantum
Chernoff quantity satisfies Q(N (σ0 ), N (σ1 )) < Q(N c (σ0 ), N c (σ1 )), then P (N ) > 0 using a
two-member i.i.d. product ensemble with no public channel, no syndrome announcement, and
no in-band coding lemma. Applying this criterion to infinitesimal
perturbations σ0,1 = I/2 ± δZ
p
yields P (Λp ) > 0 for all 0 ≤ p < p∗ (2), where t∗ (2) = 4/p∗ (2) − 3 = 3.2377844583 . . . is the
unique root in (1, ∞) of the irreducible integer sextic
P2 (t) = t6 + 2t5 − 11t4 − 8t3 − 33t2 − 10t − 5 = 0.
This yields the exact rational enclosure 29666441/108 < p∗ (2) < 29666442/108 , or 0.148332205 <
Q∗ber (2) < 0.148332210, closing more than 12.38% of the remaining gap to the anti-degradability
ceiling p = 1/3 beyond 0.291482 (and more than 11.71% beyond 0.2918). We extend the exact
(d)
sextic characterization to√all qudit depolarizing channels Λp (d ≥ 2), prove strict monotone
convergence p∗ (d) ↑ (3 − 5)/2 = 0.381966 . . ., identify the exact crossover against the d-ary
pure uniform ensemble between d = 14 and d = 15, and prove via a universal second-order
Chernoff expansion lemma (without symmetry assumptions) and a one-line harmonic-mean
sum-of-squares inequality that p∗ (d) is globally optimal among all m-qudit infinitesimal binary
pairs around I/dm . All integer-cleared algebraic identities, Descartes coefficient signs, root
enclosures, gap closures, and integer harmonic-mean identities are verified by zero-float rational
scripts, independent test suites, and pure-Init Lean 4.36.0 proofs (16 axiom-free and 6 using
only propext and Quot.sound; zero Classical.choice, Lean.ofReduceBool, or sorryAx).

AI Disclosure. Research exploration, symbolic and numerical verification scripts, Lean 4.36.0
formalization of the algebraic certificates, and manuscript drafting were assisted by Google Antigravity (gemini-helium-high). All mathematical proofs and verification layers were independently
audited before freezing.

1

Introduction

Determining the exact noise threshold above which a depolarizing channel loses its unassisted private
classical capacity is a central open problem in quantum Shannon theory. For a finite-dimensional

1


system HA ∼
= Cd and p ∈ [0, 1], define the d-dimensional depolarizing channel
Λ(d)
p (ρ) = (1 − p)ρ + p

Id
.
d

(1)

For qubits (d = 2), the Pauli representation reads


Λ(2)
p (ρ) = 1 −


p
3p
ρ + XρX + Y ρY + ZρZ ,
4
4


so the computational-basis quantum bit error rate (QBER) is Qber = p/2. By the optimal symmetric
1 → 2 universal quantum cloner [4, 16], the marginal shrinking factor is η(2) = 2/3, which shows
(2)
(2)
(2)
that Λp is anti-degradable and hence has P (Λp ) = Q(Λp ) = 0 for all p ≥ 1/3 (i.e., Qber ≥ 1/6),
where Q denotes the unassisted quantum capacity [14].
By the Cai-Winter-Yeung and Devetak private capacity theorem [5, 6], the unassisted private
capacity of any finite-dimensional quantum channel N : L(HA ) → L(HB ) with Stinespring isometry
VN : HA → HB ⊗ HE and complementary channel N c (ρ) = TrB (VN ρVN† ) is
P (N ) = lim

1

n→∞ n

P (1) N ⊗n ,


P (1) (N ) = max I(X; B)ω − I(X; E)ω ,


{px ,ρx }


(2)

where the maximum ranges over all finite ensembles {px , ρx } of (possibly mixed) density operators
P
on HA , and ωXBE = x px |x⟩⟨x|X ⊗ VN ρx VN† . Here mutual information is measured in bits (log2 ).
Operational realization of mixed states ρx uses private local randomness discarded by Alice, so Eve
holds only N c (ρx ) and never receives the decomposition label.
In the open-problem tracker entry op_d2813fe3fcdf09ad (Naixu-Guo/quantum-open-problems
(2)
#142), the certified positivity threshold for P (Λp ) > 0 is listed as p ≤ 0.259824 prior to the
October 2026 note of Ganesan [7]. Ganesan observed that one-way six-state key distillation
(2)
yields lower bounds on P (Λp ): single-use noisy preprocessing [10, 13] reaches Qber ≈ 14.1119%
(p ≤ 0.282237), explicit classical ensembles on n = 4, . . . , 8 qubits reach p ≤ 0.284671, and
combining Kern-Renes repetition codes of length 250 [8] with an in-band syndrome lemma yields
(2)
P (Λp ) > 0 for all p ≤ 0.291482 (Qber ≤ 14.5741%). The abstract of Kern and Renes [8] states the
bound 14.59% (corresponding to p ≤ 0.2918). All historical baselines in Table 1 are quoted from
op_d2813fe3fcdf09ad, Ganesan [7], and Kern-Renes [8].

Main Results and Structure
Our results proceed in four self-contained theorems:
1. Theorem 3 (Universal QCB Positivity Criterion): For any finite-dimensional channel
N and any pair of states σ0 , σ1 , if the quantum Chernoff quantity satisfies Q(N (σ0 ), N (σ1 )) <
Q(N c (σ0 ), N c (σ1 )), then P (N ) > 0 via the two-member i.i.d. ensemble { 12 , σ0⊗n }, { 12 , σ1⊗n }.
No public channel, syndrome announcement, or in-band coding lemma is required. Proposition 5 explains why the infinitesimal limit strictly outperforms the single-use q → 1/2 criterion
whenever Eve’s states fail to commute with the perturbation.
(2)

∗
2. Theorem
where
p 7 (Qubit Depolarizing Threshold): P (Λp ) > 0 for all 0 ≤ p < p (2),
∗
t (2) = 4/p∗ (2) − 3 is the unique root in (1, ∞) of the irreducible sextic P2 (t) = t6 + 2t5 −
11t4 −8t3 −33t2 −10t−5. Certified rational brackets give 29666441/108 < p∗ (2) < 29666442/108
(0.148332205 < Q∗ber (2) < 0.148332210), strictly improving upon Kern-Renes [8] by more
than 0.005182 over 0.291482 (closing > 12.38% of the gap to 1/3) and more than 0.004864
over 0.2918 (closing > 11.71%). Explicit zero-float finite-(p, q) witnesses certify QE > QB at
p ∈ {0.292, 0.294, 0.295, 0.296, 0.29666}.

2


(d)

3. Theorem 8 (All-Dimension Qudit Extension):
For every integer d ≥ 2, P (Λp ) > 0
p
for all 0 ≤ p < p∗ (d), where t∗ (d) = d2 /p∗ (d) − (d2 − 1) is the unique root in (1, ∞)
of the
√ integer sextic Nd (t) = 0. The sequence increases strictly to the golden-ratio limit
(3 − 5)/2 = 0.381966 . . . as d → ∞, beats the binary single-use threshold pKM (d) for every
d ≥ 2, and exhibits an exact crossover against the d-ary pure uniform ensemble between
d = 14 and d = 15.
4. Theorem 9 (Optimality over Multiqudit Infinitesimal Pairs): For every d ≥ 2 and
every block size m ≥ 1, p∗ (d) is the exact supremum of noise parameters certified by symmetric
binary infinitesimal perturbations σ0,1 = I/dm ± δH around the maximally mixed state across
all nonzero traceless Hermitian operators H on (Cd )⊗m .
Remark 1 (Non-explicit block length). Unlike Ganesan’s explicit n = 8 witness up to p = 0.284671
[7] and the length-250 repetition code of Kern and Renes [8], Theorem 3 establishes existence
of a sufficiently large finite block length n via the asymptotic Quantum Chernoff lower bound
(2)
of Nussbaum and Szkola [11]. It therefore establishes strict positivity P (Λp ) > 0 on [0, p∗ (2))
without claiming a small explicit n or a quantitative capacity value.

2

Universal Quantum Chernoff Positivity Criterion

For two density operators ρ0 , ρ1 on a finite-dimensional Hilbert space, define their minimum
equal-prior error probability (Helstrom error) and their quantum Chernoff quantity [1, 11] by
1
1
1 − ∥ρ0 − ρ1 ∥1 ,
pe (ρ0 , ρ1 ) =
2
2


Q(ρ0 , ρ1 ) = inf Tr ρs0 ρ11−s ,


0≤s≤1

(3)

with the standard convention that ρs is defined on the support of ρ for s = 0. The optimal
guessing

probability is pguess (ρ0 , ρ1 ) = 1 − pe (ρ0 , ρ1 ) = max{M0 ,M1 } 12 Tr(M0 ρ0 ) + Tr(M1 ρ1 ) .
Lemma 2 (Binary conditional entropy bounds). Let ρXB = 12 |0⟩⟨0| ⊗ ρ0 + 12 |1⟩⟨1| ⊗ ρ1 be any
uniform binary classical-quantum state on a finite-dimensional system, and let H2 (t) = −t log2 t −
(1 − t) log2 (1 − t) be the binary entropy function (in bits). Then


pe (ρ0 , ρ1 )
≤ − log2 1 − pe (ρ0 , ρ1 ) = Hmin (X | B)ρ ≤ H(X | B)ρ ≤ H2 pe (ρ0 , ρ1 ) .
ln 2
Moreover, for all t ∈ (0, 1/2], H2 (t) ≤ t log2 (e/t).

(4)

Proof. For the upper bound, let {M0 , M1 } be a Helstrom-optimal two-outcome measurement
achieving error probability pe = pe (ρ0 , ρ1 ), producing classical output X̂. By data processing for
conditional entropy and classical binary Fano’s inequality, H(X | B)ρ ≤ H(X | X̂) ≤ H2 (pe ).
For the lower bound, recall the operational identity of König, Renner, and Schaffner [9]
(Theorem 1):
Hmin (X | B)ρ := −

inf

σB ⪰0, Tr σB =1

Dmax ρXB ∥ IX ⊗ σB = − log2 pguess (ρ0 , ρ1 ) = − log2 (1 − pe ).


For any density operator σB attaining ρXB ≤ 2−λ (IX ⊗ σB ) with λ = Hmin (X | B)ρ , Klein’s
inequality gives D(ρB ∥σB ) ≥ 0, whence
H(X | B)ρ = −D(ρXB ∥IX ⊗ ρB ) = −D(ρXB ∥IX ⊗ σB ) + D(ρB ∥σB ) ≥ −D(ρXB ∥IX ⊗ σB ).
By operator monotonicity of log2 on positive operators (restricting to supp(ρXB )), ρXB ≤ 2−λ (IX ⊗
σB ) implies log2 ρXB ≤ −λI + log2 (IX ⊗ σB ), so D(ρXB ∥IX ⊗ σB ) ≤ −λ, establishing H(X | B)ρ ≥
Hmin (X | B)ρ . (Equivalently, this is monotonicity of the sandwiched Rényi conditional entropy
e α (X | B)ρ in α between α = 1 and α = ∞ [15].)
H
The scalar bound − log2 (1 − pe ) ≥ pe / ln 2 follows immediately from ln(1 − u) ≤ −u for
u ∈ [0, 1). Finally, for t ∈ (0, 1/2], applying ln(1 + v) ≤ v to v = t/(1 − t) > 0 gives − ln(1 − t) =
ln(1 + v) ≤ t/(1 − t), so −(1 − t) ln(1 − t) ≤ t and hence H2 (t) = t log2 (1/t) − (1 − t) log2 (1 − t) ≤
t log2 (1/t) + t/ ln 2 = t log2 (e/t).
3


Theorem 3 (Universal Quantum Chernoff Positivity Criterion). Let N : L(HA ) → L(HB ) be a
finite-dimensional quantum channel with complementary channel N c . Suppose there exist density
operators σ0 , σ1 on HA such that
Q N (σ0 ), N (σ1 ) < Q N c (σ0 ), N c (σ1 ) .


(5)


Then
there exists N ∈ N such that for every integer n ≥ N0 , the two-member i.i.d. ensemble
 1 ⊗n  1 ⊗n 0
achieves strictly positive private information over N ⊗n , and in particular
,
σ
, 2 , σ1
0
2
P (N ) > 0.
Proof. Write Bx = N (σx ) and Ex = N c (σx ) for x ∈ {0, 1}, and set QB = Q(B0 , B1 ) and
QE = Q(E0 , E1 ). By assumption, 0 ≤ QB < QE ≤ 1. For any n ≥ 1, the channel outputs on σx⊗n
are Bx⊗n and Ex⊗n (since a tensor product of Stinespring isometries is a Stinespring isometry of
N ⊗n ). With uniform prior X ∈ {0, 1}, we have H(X) = 1, so
I(X; B n ) − I(X; E n ) = 1 − H(X | B n ) − 1 − H(X | E n ) = H(X | E n ) − H(X | B n ).


(6)

By the Quantum Chernoff upper bound of Audenaert et al. [1] (Theorem 1), for every n ≥ 1 and
every s ∈ [0, 1],
pe (B0⊗n , B1⊗n ) ≤

 n

1
1
Tr (B0⊗n )s (B1⊗n )1−s =
Tr B0s B11−s
.
2
2

Taking the infimum over s ∈ [0, 1] yields pe (B0⊗n , B1⊗n ) ≤ 12 QnB . Since QB < 1, we have 12 QnB < 12 ,
where H2 is strictly increasing. Combining with Lemma 2 gives
H(X | B n ) ≤ H2 pe (B0⊗n , B1⊗n ) ≤ H2


1 n
2 QB


,

H(X | E n ) ≥

pe (E0⊗n , E1⊗n )
.
ln 2

Note two degenerate boundary cases first: if QE = 1, then E0 = E1 so H(X | E n ) = 1 while
H(X | B n ) → 0 (since QB < 1). If QB = 0, then B0 ⊥ B1 so H(X | B n ) = 0, while QE > 0 implies
E0 and E1 do not have orthogonal supports, hence pe (E0⊗n , E1⊗n ) > 0 and H(X | E n ) > 0 for every
n ≥ 1.
Now assume 0 < QB < QE < 1. By the lower bound of Nussbaum and Szkola [11] (see also [2]),
1
ln pe (E0⊗n , E1⊗n ) ≥ ln QE .
n→∞ n

lim inf

Choose ε = (QE − QB )/2 > 0, so that QB < QE − ε < QE . There exists N1 ∈ N such that
pe (E0⊗n , E1⊗n ) ≥ (QE − ε)n for all n ≥ N1 . Using H2 (t) ≤ t log2 (e/t) from Lemma 2, for all n ≥ N1 ,
1 n

H(X | B n )
ln 2
QB
2 QB n log2 (1/QB ) + log2 (2e)
≤
(ln
2)
·
=
n log2 (1/QB ) + log2 (2e)
n
n
H(X | E )
(QE − ε)
2
QE − ε


n

.

Since 0 < QB /(QE − ε) < 1, the right-hand side tends to 0 as n → ∞. Hence there exists N0 ≥ N1
such that H(X | B n ) < H(X
| E n ) for all n ≥ N0 . By (2) and (6), P (N ) ≥ n1 P (1) (N ⊗n ) ≥

1
n
n
n H(X | E ) − H(X | B ) > 0.
Remark 4 (Why Theorem 3 strictly beats the single-use Kubo-Mori criterion). Consider a oneparameter symmetric family σδ = ω + δH, σ−δ = ω − δH around a faithful state ω, with
σ−δ = U σδ U † for a unitary U preserving N covariantly (so τ−δ = Ũ τδ Ũ † for τδ = N c (σδ )). For
P
any state τ0 = i λi |i⟩⟨i| (λi > 0) and traceless Hermitian M , define the Petz Wigner-Yanase and
Kubo-Mori monotone Fisher informations [12] by
JWY (τ0 , M ) =

X
i,j

|Mij |2
√
2 ,
p
( λi + λj )/2
4

JKM (τ0 , M ) =

X |Mij |2
i,j

L(λi , λj )

,

(7)


where L(x, y) = (x − y)/(ln x − ln y) for x ̸= y and L(x, x) = x is the logarithmic mean. As δ → 0,
under the symmetry σ−δ = U σδ U † , the single-use private information expands as


δ2 
JKM N (ω), N (H) − JKM N c (ω), N c (H) + O(δ 4 ),
2 ln 2

I(X; B) − I(X; E) =

whereas by Lemma 6 (proved directly below, without requiring symmetry s∗ = 1/2), the Chernoff
quantities expand as
Q N c (σδ ), N c (σ−δ ) − Q N (σδ ), N (σ−δ )


=


δ2 
JWY N (ω), N (H) − JWY N c (ω), N c (H) + O(δ 3 ).
2

Proposition 5 (Strict Wigner-Yanase vs. Kubo-Mori dominance). For all x, y > 0 with x ̸= y,
√
√ !2
x+ y
x−y
>
.
2
ln x − ln y
Consequently, for every faithful τ0 and Hermitian M , JWY (τ0 , M ) ≤ JKM (τ0 , M ), with strict
inequality whenever [M, τ0 ] ̸= 0.
Proof. Set x = e2u y with u > 0 (by symmetry, assume x > y). Dividing both sides by yeu turns
the desired inequality into
cosh2 (u/2) >

sinh u
2 sinh(u/2) cosh(u/2)
tanh(u/2)
=
⇐⇒ 1 >
,
u
u
u/2

which holds for all u > 0 since tanh v < v for all v > 0. Applying this termwise to (7) gives strict
inequality whenever some off-diagonal entry Mij ̸= 0 has λi ̸= λj , i.e., [M, τ0 ] ̸= 0.
Lemma 6 (Universal second-order QCB expansion). Let ω be a faithful density operator on a finitedimensional Hilbert space and let M ̸= 0 be any traceless Hermitian operator. Put ρδ = ω + δM
and ρ−δ = ω − δM . Then, without assuming any unitary symmetry relating ρδ and ρ−δ ,
1
1 − Q(ρδ , ρ−δ ) = JWY (ω, M ) δ 2 + O(δ 3 )
2

(δ → 0+ ).

(8)

Proof. Fix δ0 ∈ 0, λmin (ω)/(2∥M ∥op ) , so that ρ±δ ⪰ 12 λmin (ω)I ≻ 0 for all δ ∈ [−δ0 , δ0 ]. Since
(A, s) 7→ As = exp(s ln A) is C ∞ on positive definite operators times [0, 1], the function f (δ, s) =
∞ on the compact rectangle [−δ , δ ] × [0, 1]. By Taylor’s theorem with Lagrange
Tr(ρsδ ρ1−s
0 0
−δ ) is C
remainder, there exists C < ∞ independent of (δ, s) ∈ [−δ0 , δ0 ] × [0, 1] such that


f (δ, s) − f (0, s) − δ ∂δ f (0, s) −

δ2 2
∂ f (0, s) ≤ C|δ|3 .
2 δ

(9)

d
Work in an eigenbasis ω = i λi |i⟩⟨i| (λi > 0), and write Y (s) = dδ
ρs . By the Daleckii-Krein
δ=0 δ
divided-difference formula [3],

P

Y (s)ij =

λsi − λsj
Mij
λi − λj

(with limit sλs−1
Mii when λi = λj ).
i

We have f (0, s) = Tr(ω) = 1, and
∂δ f (0, s) = Tr Y (s)ω 1−s − ω s Y (1 − s) =


X

s − (1 − s) Mii = (2s − 1) Tr(M ) = 0.


i
1−s
s
s
Moreover, f (δ, 1 − s) = Tr(ρ1−s
δ ρ−δ ) = Tr(ρ−δ ρδ ) = f (−δ, s), so differentiating twice in δ at δ = 0
2
2
yields ∂δ f (0, s) = ∂δ f (0, 1 − s). Using the identity

Tr (ρsδ − ρs−δ )(ρ1−s
− ρ1−s
δ
−δ ) = 2 − f (δ, s) − f (δ, 1 − s)


5


and dividing by 2δ 2 as δ → 0 gives
X

1
− ∂δ2 f (0, s) = 2 Tr Y (s)Y (1 − s) = 2
Ks (λi , λj ) |Mij |2 ,
2
i,j

Ks (x, y) :=

(xs − y s )(x1−s − y 1−s )
(x − y)2

√
√
(with continuous extension Ks (x, x) = s(1 − s)/x). We claim Ks (x, y) ≤ K1/2 (x, y) = ( x + y)−2
for all x, y > 0 and all s ∈ [0, 1]:
√
• For x = y: s(1 − s) = 14 − (s − 12 )2 ≤ 14 = (2 x)−2 x.
• For x ̸= y: write x = eu y (u ̸= 0). Then


(xs − y s )(x1−s − y 1−s ) = y eu + 1 − esu − e(1−s)u = y eu + 1 − 2eu/2 cosh (s − 21 )u ,


which is uniquely and strictly maximized at s = 1/2 because cosh v ≥ 1 with equality iff
v = 0.
√

p
P
Therefore sups∈[0,1] − 12 ∂δ2 f (0, s) = 2 i,j |Mij |2 /( λi + λj )2 = 12 JWY (ω, M ), attained at s = 1/2.
Taking sups∈[0,1] in (9) yields (8).
When N (ω) commutes with N (H) (as for depolarizing channels with diagonal H), Bob has
JWY = JKM while Eve has strictly smaller JWY < JKM , explaining structurally why Theorem 3
strictly enlarges the certified positivity region.

3

The Qubit Depolarizing Channel

Let Λp (ρ) = (1 − p)ρ + pI/2 with p ∈ [0, 1], and write p0 = 1 − 3p/4, p1 = p/4, and Qber = p/2.
√
√
√
√
Use the standard Pauli Kraus operators K0 = p0 I, K1 = p1 X, K2 = p1 Y , K3 = p1 Z. For
q ∈ (0, 1/2), set δ = 1 − 2q ∈ (0, 1) and define the two commuting qubit inputs
σ0 = (1 − q)|0⟩⟨0| + q|1⟩⟨1| =

I + δZ
,
2

σ1 = q|0⟩⟨0| + (1 − q)|1⟩⟨1| =

I − δZ
.
2

Exact Channel Outputs and Symmetry
On Bob’s side, Λp (σ0 ) = diag(1 − Qeff , Qeff ) and Λp (σ1 ) = diag(Qeff , 1 − Qeff ), where Qeff =
Q(1 − q) + (1 − Q)q = 12 (1 − (1 − p)δ). The Chernoff quantity is attained at s = 1/2 by symmetry:
q

QB (p, q) = 2 Qeff (1 − Qeff ) =

q

1 − (1 − p)2 δ 2 .

(10)

On Eve’s side, [τx ]ij = Tr(Ki σx Kj† ) in the ordered basis {|0⟩, |3⟩, |1⟩, |2⟩} (corresponding to
I, Z, X, Y ) splits into two 2 × 2 blocks:
!
!
√
p0
δ p0 p1
p1 −iδp1
√
⊕
,
δ p0 p1
p1
iδp1
p1

!
!
√
p0
−δ p0 p1
p1
iδp1
√
τ0 =
τ1 =
⊕
.
−δ p0 p1
p1
−iδp1 p1
(11)
†
Notice τ1 = U τ0 U where U = diag(1, −1, 1, −1) is unitary (reflecting X-covariance: Xσ0 X = σ1 ).
Hence the function f (s) = Tr(τ0s τ11−s ) satisfies

f (1 − s) = Tr(τ01−s U τ0s U † ) = Tr(U † τ01−s U τ0s ) = Tr(τ11−s τ0s ) = f (s).
Since f is convex on [0, 1] (its second derivative is
minimum on [0, 1] is achieved at s = 1/2:

P

1/2 1/2 

QE (p, q) = Tr τ0 τ1

6

s 1−s
2
2
a,b λa λb (ln(λa /λb )) |⟨ua |vb ⟩| ≥ 0), its global

= Qu (p, q) + Qv (p, q).


For the first block A0 in (11), tr = p0 +p1 = 1−Qber and det = p0 p1 (1−δ 2 ) = 4q(1−q)p0 p1 . Writing
√
p
√
1/2
s0 = det = 2 q(1 − q)p0 p1 , the Cayley-Hamilton formula gives A0 = (A0 + s0 I)/ tr + 2s0 ,
and therefore
tr2 − 4δ 2 p0 p1 + 2 tr s0
.
(12)
Qu (p, q) =
tr + 2s0
For the second block B0 , its eigenvalues are p1 (1 ± δ) = Qber (1 − q), Qber q, swapped by U , so
q

p

Qv (p, q) = 2Qber q(1 − q) = Qber 1 − δ 2 .

(13)

2

8δ p0 p1
u
Notice that Qu (p, q) is strictly increasing in s0 because ∂Q
∂s0 = (tr+2s0 )2 > 0, making zero-float
rational interval enclosure immediate from integer square roots.

Theorem 7 (Qubit Depolarizing Private Capacity Threshold). For the qubit depolarizing channel
∗
Λp (ρ) = (1 − p)ρ
p + pI/2, the unassisted private capacity satisfies P (Λp ) > 0 for every p ∈ [0, p (2)),
∗
∗
where t (2) = 4/p (2) − 3 is the unique root in (1, ∞) of the irreducible integer sextic
P2 (t) = t6 + 2t5 − 11t4 − 8t3 − 33t2 − 10t − 5 = 0.

(14)

In particular, we have the certified rational enclosures
29666442
29666441
< p∗ (2) <
,
8
10
108

148332205
p∗ (2)
148332210
∗
<
Q
(2)
=
<
.
ber
9
10
2
109

(15)

Proof. At p = 0, Λ0 = id has P (id) = 1 > 0. Fix any p ∈ (0, 1). Expand (10), (12), and (13) as
δ → 0+ :
1
QB (p, q) = 1 − (1 − p)2 δ 2 + O(δ 4 ),
2
Qber 2
p p
Qv (p, q) = Qber −
δ + O(δ 4 ) = − δ 2 + O(δ 3 ).
2
2 4

√
For Qu (p, q), note s0 = p0 p1 1 − 12 δ 2 + O(δ 4 ) . Using the exact identity
tr − Qu (p, q) =

4δ 2 p0 p1
tr + 2s0

√
(verified directly from (12): tr(tr+2s0 )−(tr2 −4δ 2 p0 p1 +2tr s0 ) = 4δ 2 p0 p1 ), and noting tr+2 p0 p1 =
√
√
√
p0 + p1 + 2 p0 p1 = ( p0 + p1 )2 , we obtain immediately
4p0 p1
Qu (p, q) = (1 − Qber ) − √
δ 2 + O(δ 4 ).
√
( p0 + p1 )2
Adding Qu and Qv yields
1
4p0 p1
p 2
(1 − p)2 − √
δ + O(δ 4 ).
QE (p, q) − QB (p, q) =
√ 2−
2
( p0 + p1 )
4
#

"

(16)

Substitute t = p0 /p1 = 4/p − 3 ∈ (1, ∞), so that p = 4/(t2 + 3), 1 − p = (t2 − 1)/(t2 + 3),
p0 = t2 /(t2 + 3), and p1 = 1/(t2 + 3). Multiplying the bracket in (16) by 2(t2 + 3)2 > 0 gives
p

p

4t2
(t − 1) − 2(t + 3)
+1
(t + 1)2
2

2

2

!

=

(t2 − 1)2 (t + 1)2 − 2(t2 + 3)(5t2 + 2t + 1)
P2 (t)
=
.
(t + 1)2
(t + 1)2

Expanding confirms (14) (Lean 4 theorem P2_expanded_eq). Shifting by t = 1 + u yields
P2 (1 + u) = u6 + 8u5 + 14u4 − 12u3 − 88u2 − 128u − 64,
7


(2)

Table 1: Lower bounds on the positivity threshold p0 = sup{p : P (Λp ) > 0} for the qubit
depolarizing channel Λp (ρ) = (1 − p)ρ + pI/2 (QBER Qber = p/2; anti-degradability ceiling
p = 1/3). Gap closure denotes (pnew − pprev )/(1/3 − pprev ).
Method / Reference

Public?

p bound

QBER (%)

Gap closed

QOP #142 pre-Oct. 2026 baseline
Single-use noisy preproc. [10, 13]
Explicit n = 8 ensemble [7]
Kern-Renes n = 250 + in-band [8, 7]
Kern-Renes abstract bound [8]
Theorem 7 (this work)

No
No
No
In-band
In-band
No

0.259824
0.282237
0.284671
0.291482
0.291800
> 0.29666441

12.9912%
14.1119%
14.2336%
14.5741%
14.5900%
> 14.83322%

> 50.11%
> 28.23%
> 24.64%
> 12.38%
> 11.71%
Reference

whose coefficient sequence has strictly one sign change (Lean 4 theorems N_d_shift_identity
and descartes_signs_all_d). By Descartes’ rule of signs and P2 (1) = −64 < 0 < limt→+∞ P2 (t),
P2 (t) has a unique real root t∗ (2) ∈ (1, ∞),
0 for all t > t∗ (2).
p and P2 (t) >
∗
∗
For every p ∈ (0, p (2)), we have t = 4/p − 3 > t (2), so P2 (t) > 0. By (16), choosing δ > 0
sufficiently small yields QE (p, q) > QB (p, q), and Theorem 3 implies P (Λp ) > 0.
Exact integer evaluation of the homogeneous form s6 P2 (n/s) gives P2 (3237784458/109 ) < 0 <
P2 (3237784459/109 ) (Lean 4 theorems qubit_t_bracket_lo, qubit_t_bracket_hi). Since p(t) =
4/(t2 + 3) is strictly decreasing on (0, ∞), exact cleared-denominator arithmetic establishes (15)
(Lean 4 theorems qubit_p_bracket_lo, qubit_p_bracket_hi, qubit_Q_bracket). Irreducibility
of P2 (t) over Q is verified independently in SymPy.
Table 1 compares Theorem 7 against all prior bounds, with every gap-closure inequality formally
proved in Lean 4 (gap_closure_kr250 through gap_closure_baseline). In addition, our zerofloat verifier certifies finite-(p, q) separations directly from (10), (12), and (13) (without invoking
the δ → 0 limit):

4

p = n/m (QBER)

q = 1/2 − δ/2

Certified lower bound on QE − QB

73/250 = 0.29200 (14.60%)
147/500 = 0.29400 (14.70%)
59/200 = 0.29500 (14.75%)
37/125 = 0.29600 (14.80%)
14833/50000 = 0.29666 (14.833%)

49/100
49/100
49/100
49/100
499/1000

> 2.542654 × 10−6
> 1.449097 × 10−6
> 9.03448 × 10−7
> 3.58553 × 10−7
> 2.3 × 10−11

Extension to All Qudit Dimensions d ≥ 2

Fix an integer d ≥ 2, and let {W0 , W1 , . . . , Wd2 −1 } be the discrete Weyl-Heisenberg operators
Wa,b = X a Z b (a, b ∈ Zd , W0 = Id ), where X|k⟩ = |k + 1 mod d⟩ and Z|k⟩ = ω k |k⟩ with ω = e2πi/d .
They satisfy Tr(Wi† Wj ) = d δij and form an orthonormal basis of L(Cd ) under the rescaled
Hilbert-Schmidt inner product ⟨A, B⟩ = d1 Tr(A† B).
√
The depolarizing channel (1) has Kraus operators Ki = qi Wi with q0 = 1 − p + p/d2 and
qi = p/d2 for all i =
̸ 0. Let H = |0⟩⟨0| − |1⟩⟨1| (any nonzero traceless Hermitian H produces the
same threshold), and for 0 < δ < 1/d set
σ0 =

Id
+ δH,
d

σ1 =

Id
− δH.
d

Note σ1 = U σ0 U † where U swaps |0⟩ ↔ |1⟩ and fixes |k⟩ for k ≥ 2. For p ∈ (0, 1), all qi > 0, so the
(d)
Weyl-Heisenberg Stinespring dilation is minimal and unitary covariance of Λp implies τ1 = Ũ τ0 Ũ †
2
c,(d)
for a unitary Ũ on Cd , where τx = Λp (σx ). Hence s∗ = 1/2 minimizes f (s) = Tr(τ0s τ11−s ) (and
8


for generic traceless Hermitian H without unitary symmetry, Lemma 6 directly yields the same
leading term with O(δ 3 ) remainder), and
1 1/2
1/2 2
τ
− τ1 F = 2δ 2 ∥Y ∥2F + O(δ 4 ),
2 0

1/2 1/2

1 − QE (d, p, δ) = 1 − Tr(τ0 τ1 ) =
1/2

(17)

1/2 1/2

d
τ . Differentiating τδ τδ = τδ at δ = 0, with τ0 |δ=0 = D = diag(q0 , q1 , . . . , q1 )
where Y = dδ
δ=0 δ
√
d
and M = dδ 0 τδ given by Mij = qi qj Tr(Wi† HWj ), yields the Sylvester equation D1/2 Y +Y D1/2 =
√
√
M . Hence Yij = Mij /( qi + qj ) and

∥Y ∥2F =

2 −1
dX

qi qj | Tr(Wi† HWj )|2
.
√
√
( qi + qj )2
i,j=0

(18)

√
Since {Wj / d} is an orthonormal Hilbert-Schmidt basis and Tr(H) = 0:
• For i = 0 (and identically for j = 0):
• Over all (i, j):

Pd2 −1
j=1

| Tr(HWj )|2 =

Pd2 −1
j=0

| Tr(HWj )|2 = d Tr(H 2 ).

Pd2 −1


Pd2 −1
†
†
†
2
†
3
2
i,j=0 | Tr(Wi HWj )| =
i=0 d Tr (Wi H) (Wi H) = d Tr(H ).

• Subtracting the (0, j) and (i, 0) terms (and (0, 0), which vanishes because Tr(H) = 0) leaves
√
(d3 − 2d) Tr(H 2 ) across pairs with i, j =
̸ 0, each carrying factor q12 /(2 q1 )2 = q1 /4 = p/(4d2 ).
Since Tr(H 2 ) = 2, multiplying (18) by 2 gives
2∥Y ∥2F =

8dq0 q1
2
+ d−
p.
√
√
( q0 + q1 )2
d


(d)

On Bob’s side, Λp (σ0,1 ) = diag d1 ± (1 − p)δ, d1 ∓ (1 − p)δ, d1 , . . . , d1 , so


QB (d, p, δ) =

d − 2 2q
+
1 − d2 (1 − p)2 δ 2 = 1 − d(1 − p)2 δ 2 + O(δ 4 ).
d
d

Notice that dividing by d yields the normalized comparison function
2
8q0 q1
− 1 − 2 p.
gd (p) = (1 − p)2 − √
√
( q0 + q1 )2
d


(19)

Theorem 8 (All-Dimension Qudit Depolarizing Threshold and Limit). For every integer d ≥ 2:
(d)

1. P (Λp ) > 0 for all p ∈ [0, p∗ (d)), where t∗ (d) =
(1, ∞) of the integer sextic

p

d2 /p∗ (d) − (d2 − 1) is the unique root in

Nd (t) = (t2 − 1)2 (t + 1)2 − (t2 + d2 − 1) 8t2 + (d2 − 2)(t + 1)2 = 0.


(20)

2. For every d ≥ 2, p∗ (d) strictly exceeds the single-use binary noisy-preprocessing threshold
pKM (d) determined by JKM .
3. The sequence is strictly increasing in d and converges to the golden-ratio limit:
√
3− 5
∗
∗
∗
p (2) < p (3) < p (4) < · · · ↑ p∞ =
= 0.38196601125 . . .
2
Proof. (1) Substituting t = q0 /q1 = d2 /p − (d2 − 1) ∈ (1, ∞) into (19) gives q0 = t2 /S,
q1 = 1/S, p = d2 /S, 1 − p = (t2 − 1)/S with S = t2 + d2 − 1, and
p

p

gd (p) =

Nd (t)
.
S 2 (t + 1)2
9


Table 2: Exact thresholds across qudit dimensions d: binary single-use pKM (d), binary QCB p∗ (d)
(Theorem 8), the d-ary pure uniform ensemble solving log2 d = H(q0 , q1 , . . . , q1 ), and the 1 → 2
universal-cloning ceiling pclone (d) = d/(2(d + 1)). Numerically across d ∈ {2, . . . , 300}, binary QCB
beats both baselines for d ≤ 14, and the d-ary pure uniform ensemble overtakes p∗ (d) at d = 15
(tending to 1/2 as d → ∞).
d

d-ary pure uniform

Binary pKM (d)

Binary QCB p∗ (d)

pclone (d)

2
3
4
5
6
10
14
15
20
100
∞

0.2523862
0.2870867
0.3089806
0.3242637
0.3356522
0.3626451
0.3769438
0.3795807
0.3896213
0.4259851
0.5000000

0.2822375
0.3156733
0.3343520
0.3459277
0.3536335
0.3682789
0.3737832
0.3746230
0.3773319
0.3816693
0.3819660

0.2966644
0.3290781
0.3461988
0.3562652
0.3626531
0.3738101
0.3775127
0.3780431
0.3796721
0.3818657
0.3819660

0.3333333
0.3750000
0.4000000
0.4166667
0.4285714
0.4545455
0.4666667
0.4687500
0.4761905
0.4950495
0.5000000

Expanding Nd (1 + u) (Lean 4 theorem N_d_shift_identity) gives
Nd (1 + u) = u6 + 8u5 + (18 − d2 )u4 − 6(d2 − 2)u3 − d2 (d2 + 18)u2 − 4d2 (d2 + 4)u − 4d4 .
For every integer d ≥ 2, the coefficients of u6 , u5 are strictly positive and those of u3 , u2 , u1 , u0 are
strictly negative (Lean 4 theorem descartes_signs_all_d). Regardless of the sign of 18−d2 , there
is strictly one sign change. By Descartes’ rule of signs and Nd (1) = −4d4 < 0 < limt→+∞ Nd (t),
there is a unique root t∗ (d) ∈ (1, ∞), and gd (p) > 0 for all p ∈ (0, p∗ (d)). Applying Theorem 3 for
sufficiently small δ > 0 completes (1) (with p = 0 giving P (idd ) = log2 d > 0).
0 /q1 )
(2) The single-use Kubo-Mori threshold pKM (d) solves (1 − p)2 = 2q0 q1q0ln(q
+ (1 − 2/d2 )p.
−q1
2q0 q1 ln(q0 /q1 )
q1
0√
By Proposition 5, (√q8q
whenever q0 ̸= q1 (i.e., p ∈ (0, 1)). At p = pKM (d) we
2 <
q0 −q1
0 + q1 )
∗
therefore have gd (pKM (d)) > 0, forcing p (d) > pKM (d).
(3) Write (19) as gd (p) = (1 − p)2 − p − h(p, d) where

8q0 q1
h(p, d) = √
− 2q1 = 2q1
√
( q0 + q1 ) 2

4r2
−1 ,
(r + 1)2
!

r=

r

q0
=
q1

s

1+

d2 (1 − p)
> 1.
p

Using q1 = (1 − p)/(r2 − 1), the fraction simplifies identically to
h(p, d)
3r2 − 2r − 1
3r + 1
=
=
.
3
2(1 − p)
(r − 1)(r + 1)
(r + 1)3
Its derivative in r is −6r/(r + 1)4 < 0 for all r > 1. Since r is strictly increasing in d for fixed
p ∈ (0, 1), h(p, d) is strictly decreasing in d and gd (p) is strictly increasing in d. Moreover, as
d → ∞ for fixed p ∈ (0, 1), r → ∞ so h(p,√
d) → 0 and gd (p) ↑ g∞ (p) = (1 − p)2 − p√= p2 − 3p + 1,
whose unique root in (0, 1) is p∞ = (3 − 5)/2 (note α2 = (1 − p∞ )/p∞ = (1 + 5)/2 satisfies
α4 − α2 − 1 = 0; Lean 4 theorems golden_ratio_limit_bracket and golden_ratio_algebraic).
Because gd (p) < g∞ (p) for all d and gd (p) increases strictly to g∞ (p), we conclude p∗ (d) < p∗ (d+1) <
p∞ and limd→∞ p∗ (d) = p∞ .
Table 2 highlights an honest scope boundary for higher dimensions: while Theorem 8 beats
both pKM (d) and the d-ary pure uniform ensemble for 2 ≤ d ≤ 14, numerical evaluation across
d ≤ 300 shows the d-ary pure uniform ensemble surpassing p∗ (d) beginning at d = 15 (because
10


log2 d − H(q0 , q1 , . . . , q1 ) = (1 − 2p) log2 d − H2 (p) + o(1) stays positive up to p → 1/2 as d → ∞).
Certified Lean 4 rational enclosures for d = 3, 4, 5, 6 are given in theorems qutrit_p_bracket,
ququart_p_bracket, d5_p_bracket, and d6_p_bracket.

5

Optimality Over Multiqudit Infinitesimal Pairs

One might ask whether applying the infinitesimal binary Chernoff criterion of Theorem 3 to a
correlated m-qudit perturbation σ0,1 = I/dm ± δH around the maximally mixed state can push
the threshold above p∗ (d). We show the answer is strictly negative for all d ≥ 2 and all m ≥ 1.
Theorem 9 (Harmonic-Mean Super-Multiplicativity and Block Optimality). Fix any integer d ≥ 2
and any block size m ≥ 1. Let H =
̸ 0 be any traceless Hermitian operator on (Cd )⊗m , and set
σ0,1 = I/dm ± δH (for small δ > 0). Then:
1. Expanding H = a∈(Z2 )m \{0} ca Wa in the tensor-product Weyl-Heisenberg basis, the normald
ized Wigner-Yanase Fisher informations decompose orthogonally as
P

1


d2m

JWY

1

X
I
(d) ⊗m
,
Λ
(H)
=
|ca |2 (1 − p)2 wt(a) ,
p
dm
a̸=0


JWY D⊗m , Λc,(d)
p
d2m

⊗m


(H) =

X

|ca |2 Swt(a) (d, p),

a̸=0

where wt(a) is the number of non-identity tensor factors of Wa , and
Sw (d, p) =

X
4qi qj
√ √ 2
HM qi , qj
√ 2 =
( qi + qj )
(i,j): j =i +a ∀r
(i,j): j =i +a ∀r
X

r

with qi =

r=1 qir , qj =

Qw

r

√

r

r

r

r

r=1 qjr , and HM(α, β) = 2αβ/(α + β).

Qw

2. For every p ∈ (0, 1) and every integer w ≥ 1, Sw+1 (d, p) > S1 (d, p) Sw (d, p), hence Sw (d, p) >
S1 (d, p)w for all w ≥ 2.
3. Consequently, for every p ∈ [p∗ (d), 1) and every nonzero traceless Hermitian H on (Cd )⊗m ,


JWY


⊗m
⊗m
I
, Λ(d)
(H) ≤ JWY D⊗m , Λc,(d)
(H) ,
p
p
m
d


with strict inequality unless p = p∗ (d) and H is purely of weight 1. In particular, by
Lemma 6, for every p ∈ (p∗ (d), 1) and every such H (no unitary symmetry required), the
B − J E < 0 is strict, so by Lemma 6 there exists δ (p, H) > 0 such that
normalized gap JWY
0
WY


c,(d)
c,(d)
(d)
(d)
Q (Λp )⊗m (σ0 ), (Λp )⊗m (σ1 ) < Q (Λp )⊗m (σ0 ), (Λp )⊗m (σ1 ) for all 0 < δ < δ0 (p, H).
Hence p∗ (d) is the exact supremum of noise parameters in [0, 1) certifiable by infinitesimal
binary pairs around I/dm across all m ≥ 1.
(d)

(d)

(d)

Proof. (1) Since Λp (War ) = (1 − p)War for ar ̸= 0 and Λp (I) = I, we have (Λp )⊗m (Wa ) =
(1 − p)wt(a) Wa . Orthogonality Tr(Wa† Wb ) = dm δab gives the Bob formula immediately.
√
c,(d)
On Eve’s side, the (i, j) matrix entry of (Λp )⊗m (Wa ) is qi qj Tr(Wi† Wa Wj ), which is nonzero
if and only if j = i + a in (Z2d )m (in which case | Tr(Wi† Wa Wj )|2 = d2m ). For distinct a ̸= b, the
supports {(i, i + a)} and {(i, i + b)} are completely disjoint, so the terms decouple orthogonally in
the diagonal weight matrix D⊗m . Each coordinate r with ar = 0 forces jr = ir and contributes
P 2
ir qir /qir = 1. Factoring out the active coordinates yields Swt(a) (d, p).
√
√
(2) Fix an active index pair (i, j) on w coordinates and write α = qi > 0, β = qj > 0. On the
(w + 1)-st active coordinate (with aw+1 ̸= 0), as iw+1 ranges over Z2d , the pair (qiw+1 , qiw+1 +aw+1 )
takes the values (q0 , q1 ) once (at iw+1 = 0), (q1 , q0 ) once (at iw+1 = −aw+1 ), and (q1 , q1 ) exactly
√
√
d2 − 2 times. Setting s0 = q0 and s1 = q1 :
11


• The d2 −2 terms (q1 , q1 ) multiply both α and β by s1 , contributing exactly (d2 −2)q1 HM(α, β)2 .
• The symmetric pair (q0 , q1 ) and (q1 , q0 ) contributes
4q0 q1 α2 β 2


1
1
+
.
2
(s0 α + s1 β)
(s1 α + s0 β)2


Put x = s0 α + s1 β > 0 and y = s1 α + s0 β > 0, so x + y = (s0 + s1 )(α + β). By the exact
polynomial identity (Lean 4 theorems jensen_sos_identity and jensen_sos_pos_of_ne)
(x2 + y 2 )(x + y)2 − 8x2 y 2 = (x − y)2 (x2 + 4xy + y 2 ) ≥ 0,
dividing by x2 y 2 (x + y)2 > 0 gives
1
1
8
8
+ 2 ≥
=
,
2
2
x
y
(x + y)
(s0 + s1 )2 (α + β)2
with strict inequality whenever x ̸= y, i.e., s0 ̸= s1 and α ̸= β.
For every p ∈ (0, 1), we have q0 > q1 so s0 > s1 , and the specific index ir = 0 for all r = 1, . . . , w
w
has α = sw
0 > s1 = β, giving strict inequality on that term. Summing over all w-coordinate pairs
yields


8q0 q1
2
Sw+1 (d, p) >
+ (d − 2)q1 Sw (d, p) = S1 (d, p) Sw (d, p).
(s0 + s1 )2
Induction on w yields Sw (d, p) > S1 (d, p)w for all w ≥ 2.
(3) For any p ∈ [p∗ (d), 1), we have gd (p) ≤ 0, i.e., S1 (d, p) ≥ (1 − p)2 . By (2), for every w ≥ 2,
Sw (d, p) > S1 (d, p)w ≥ (1 − p)2w . Since Tr(H) = 0 forces c0 = 0, summing over a ̸= 0 in (1)
completes the proof.

6

Formal Verification and Reproducibility

All computational and algebraic certificates are organized in three independent verification layers
plus deterministic manuscript build hygiene:
• Layer 1 (verify_zero_float.py): Pure Python standard library (fractions.Fraction,
math.isqrt) with zero floating-point arithmetic, zero true-division operators, and zero transcendental calls (self-audited AST count (0, 0, 0, 0)). Enforces all checks via require()
so execution is identical under python3, -O, -I, and -I -O. Verifies the shifted polynomial identity and single sign change for d = 2, . . . , 17, rational enclosures of p∗ (d) for
d ∈ {2, 3, 4, 5, 6, 8, 10, 14, 15, 20, 100}, explicit finite-(p, q) qubit witnesses, the golden-ratio
bracket, the Jensen identity, and strict w = 2, . . . , 6 dominance.
• Layer 2 (tests/test_verification.py): Independent pytest -W error suite (7/7 passed
in 0.49 s) checking direct Weyl-Heisenberg Kraus operators and CPTP completeness, symmetry
s∗ = 1/2, finite-difference Daleckii-Krein derivatives for d = 2, 3, 4, 50-digit mpmath roots
and the d = 14/15 crossover, SymPy irreducibility of P2 (t) over Q, random-state checks of
H(X | E) ≥ Hmin (X | E) ≥ pe / ln 2, negative controls at p ∈ {0.297, 0.30, 1/3}, and Lemma 6
on the asymmetric operator H = diag(2, −1, −1).
• Layer 3 (lean/DepolarizingPrivate.lean): Pure-Init Lean 4.36.0 module (zero Mathlib) passing lake build --wfail and leanchecker --fresh DepolarizingPrivate. Real
#print axioms output across all 22 theorems confirms 16 axiom-free theorems and 6 theorems depending solely on [propext, Quot.sound], with zero Classical.choice, zero
Lean.ofReduceBool, and zero sorryAx (full output in axioms.log). Scope boundary: Lean
formally verifies the integer-cleared algebraic identities, the coefficient signs of Nd (1 + u)
for all d ≥ 2 (not Descartes’ rule itself), the cleared-denominator sign changes and rational
12


enclosures of t∗ (d) and p∗ (d) for d = 2, . . . , 6 (not real monotonicity of p(t)), the Q∗ber (2)
bracket, the gap-closure inequalities, the golden-ratio limit bracket, and the harmonic-mean
sum-of-squares identity and strict positivity over Z (the identity carries over to R as a polynomial identity, while the strict real inequality is proved in Theorem 9(2)). The Hilbert-space,
entropic (Lemma 2), Daleckii-Krein (Lemma 6), and Nussbaum-Szkola asymptotic arguments
are proved analytically in Sections 2 to 5.
• Manuscript Build and Hygiene (paper/main.pdf): Separately from the three verification
layers above, the A4 LaTeX manuscript builds deterministically with zero warnings, zero
overfull boxes, zero em-dashes or en-dashes in prose, and zero local filesystem path leaks.

References
[1] K. M. R. Audenaert, J. Calsamiglia, R. Muñoz-Tapia, E. Bagan, Ll. Masanes, A. Acín, and
F. Verstraete, Discriminating States: The Quantum Chernoff Bound, Phys. Rev. Lett. 98,
160501 (2007).
[2] K. M. R. Audenaert, M. Nussbaum, A. Szkoła, and F. Verstraete, Asymptotic Error Rates in
Quantum Hypothesis Testing, Commun. Math. Phys. 279, 251-283 (2008).
[3] R. Bhatia, Matrix Analysis, Graduate Texts in Mathematics, Vol. 169, Springer (1997).
[4] V. Bužek and M. Hillery, Quantum copying: Beyond the no-cloning theorem, Phys. Rev. A 54,
1844-1852 (1996).
[5] N. Cai, A. Winter, and R. W. Yeung, Quantum privacy and quantum wiretap channels, Probl.
Inf. Transm. 40, 318-336 (2004).
[6] I. Devetak, The private classical capacity and quantum capacity of a quantum channel, IEEE
Trans. Inf. Theory 51, 44-55 (2005).
[7] H. S. Ganesan, Private information of the qubit depolarizing channel beyond the single-use
threshold: explicit finite-n witnesses up to p = 0.28467, and what one-way key distillation
already implies, Zenodo preprint v1.0 (20 October 2026), https://doi.org/10.5281/zenodo.
23516558.
[8] O. Kern and J. M. Renes, Improved one-way rates for BB84 and 6-state protocols, Quantum
Inf. Comput. 8, 756-772 (2008), arXiv:0712.1494.
[9] R. König, R. Renner, and C. Schaffner, The operational meaning of min- and max-entropy,
IEEE Trans. Inf. Theory 55, 4337-4347 (2009).
[10] B. Kraus, N. Gisin, and R. Renner, Lower and upper bounds on the secret-key rate for quantum
key distribution protocols using one-way classical communication, Phys. Rev. Lett. 95, 080501
(2005).
[11] M. Nussbaum and A. Szkoła, The Chernoff lower bound for symmetric quantum hypothesis
testing, Ann. Statist. 37, 1040-1057 (2009).
[12] D. Petz, Monotone metrics on matrix spaces, Linear Algebra Appl. 244, 81-96 (1996).
[13] J. M. Renes and G. Smith, Noisy processing and distillation of private quantum states, Phys.
Rev. Lett. 98, 020502 (2007).
[14] G. Smith and J. A. Smolin, Additive extensions of a quantum channel, Proc. IEEE Information
Theory Workshop (2008), arXiv:0712.2471.

13


[15] M. Tomamichel, Quantum Information Processing with Finite Resources, SpringerBriefs in
Mathematical Physics, Vol. 5 (2016).
[16] R. F. Werner, Optimal cloning of pure states, Phys. Rev. A 58, 1827-1832 (1998).

14
