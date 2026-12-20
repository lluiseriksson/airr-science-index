# Unbiased Decompositions of Quantum States: Disproof of the Pusey-Rudolph Minimal-Rank Conjecture and All-Dimension Resolution for Commuting and Projector-Coupled States

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4FXMNY3ZZ38YH813/](https://airr.science/papers/ARR-2026-4FXMNY3ZZ38YH813/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4FXMNY3ZZ38YH813/ARR-2026-4FXMNY3ZZ38YH813-v1.pdf](https://airr.science/papers/ARR-2026-4FXMNY3ZZ38YH813/ARR-2026-4FXMNY3ZZ38YH813-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4FXMNY3ZZ38YH813` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem124
- **AIRR-RATING-1.4 Screening:** 7.50/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264fxmny3zz38yh813.v1](https://n2t.net/ark:/77985/a1arr20264fxmny3zz38yh813.v1)

## How to Cite

> Lluis Eriksson (2026). Unbiased Decompositions of Quantum States: Disproof of the Pusey-Rudolph Minimal-Rank Conjecture and All-Dimension Resolution for Commuting and Projector-Coupled States. AIRR.SCIENCE, ARR-2026-4FXMNY3ZZ38YH813 (v1). https://airr.science/papers/ARR-2026-4FXMNY3ZZ38YH813/

```bibtex
@article{arr_2026_4fxmny3zz38yh813,
  author  = {Lluis Eriksson},
  title   = {{Unbiased Decompositions of Quantum States: Disproof of the Pusey-Rudolph Minimal-Rank Conjecture and All-Dimension Resolution for Commuting and Projector-Coupled States}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4FXMNY3ZZ38YH813 (v1)},
  url     = {https://airr.science/papers/ARR-2026-4FXMNY3ZZ38YH813/},
}
```

## Abstract

In 2012, Pusey and Rudolph (Phys.\ Rev.\ A 86, 044301) studied minimum-error quantum state discrimination between two mixed states and aided by classical side information specifying pure-state preparations, proving the upper bound 1 - () on the average trace distance and showing that equality holds if and only if = _i=1^m p_i _i and = _j=1^n q_j _j admit unbiased decompositions satisfying _i _j ^2 = () for all i,j. They posed two conjectures: (i) every pair (,) admits unbiased decompositions, highlighting the commuting case as a notable open problem; and (ii) a stronger conjecture that minimal-rank unbiased decompositions (m =, n =) always exist. We resolve the stronger minimal-rank conjecture in the negative across every dimension d 4, and we resolve the main conjecture affirmatively across every dimension d 2 for all commuting states and all projector-coupled states. Specifically, we prove four unconditional results: (1) whenever [, ^1/2 ^1/2] = 0 on C^d (d 2), which unconditionally covers every commuting pair [, ]=0 and every non-commuting pair where = P/r_2 is any normalized orthogonal projector of arbitrary rank r_2 1 and is arbitrary, explicit unbiased decompositions exist with linear sizes m (r_1, 2r_1 - 2) and n 2^ _2 r_2 < 2r_2 via northwest-corner bipartite forest transport, acyclic phase lifting, and Sylvester-Hadamard averaging; (2) for commuting normalized projectors P_1 = 13 _a=0^2 a and P_2^(r) = 1r _a=1^r a in C^r+1 (r 3, embedded in any C^d with d r+1), minimal (3,r) unbiased decompositions exist if and only if r is even, disproving the minimal-rank conjecture in every dimension d 4 with open spectral stability (r-3) _ < (r-1) _ for the complementary block D in (P_1, s2 I_W D) (s (0,1)) for every odd r 3; (3) for the family of rank-3 normalized projectors (Q_1, Q_2()) in C^4 with principal angles (0,0,) and [0, /2] (non-commuting for 0 < < /

## Full Text

AIRR.SCIENCE · ARR-2026-4FXMNY3ZZ38YH813 v1 [Mathematics] 19 Dec 2026

Unbiased Decompositions of Quantum States: Disproof of the
Pusey-Rudolph Minimal-Rank Conjecture and All-Dimension
Resolution for Commuting and Projector-Coupled States
Lluis Eriksson
December 17, 2026
Abstract
In 2012, Pusey and Rudolph (Phys. Rev. A 86, 044301) studied minimum-error quantum
state discrimination between two mixed states ρ and σ aided by classical
p side information
specifying pure-state preparations, proving the upper bound ∆ ≤ 1 −P
Tr(ρσ) on the
m
average trace
distance
and
showing
that
equality
holds
if
and
only
if
ρ
=
i=1 pi |ψi ⟩⟨ψi |
Pn
2
and σ = j=1 qj |ϕj ⟩⟨ϕj | admit unbiased decompositions satisfying |⟨ψi | ϕj ⟩| = Tr(ρσ) for
all i, j. They posed two conjectures: (i) every pair (ρ, σ) admits unbiased decompositions,
highlighting the commuting case as a notable open problem; and (ii) a stronger conjecture that
minimal-rank unbiased decompositions (m = rank ρ, n = rank σ) always exist. We resolve
the stronger minimal-rank conjecture in the negative across every dimension d ≥ 4, and we
resolve the main conjecture affirmatively across every dimension d ≥ 2 for all commuting
states and all projector-coupled states. Specifically, we prove four unconditional results: (1)
whenever [σ, σ 1/2 ρσ 1/2 ] = 0 on Cd (d ≥ 2), which unconditionally covers every commuting
pair [ρ, σ] = 0 and every non-commuting pair where σ = P/r2 is any normalized orthogonal
projector of arbitrary rank r2 ≥ 1 and ρ is arbitrary, explicit unbiased decompositions exist
with linear sizes m ≤ max(r1 , 2r1 − 2) and n ≤ 2⌈log2 r2 ⌉ < 2r2 via northwest-corner bipartite
forest transport, acyclic phase lifting, and Sylvester-Hadamard averaging; (2) for commuting
P2
Pr
(r)
normalized projectors P1 = 13 a=0 |a⟩⟨a| and P2 = 1r a=1 |a⟩⟨a| in Cr+1 (r ≥ 3, embedded
in any Cd with d ≥ r +1), minimal (3, r) unbiased decompositions exist if and only if r is even,
disproving the minimal-rank conjecture in every dimension d ≥ 4 with open spectral stability
(r − 3)λmax < (r − 1)λmin for the complementary block D in (P1 , 2s IW ⊕ D) (s ∈ (0, 1)) for
every odd r ≥ 3; (3) for the family of rank-3 normalized projectors (Q1 , Q2 (θ)) in C4 with
principal angles (0, 0, θ) and θ ∈ [0, π/2] (non-commuting for 0 < θ < π/2), minimal (3, 3)
unbiased decompositions exist if and only if θ ∈ [0, π/3] (cos θ ≥ 1/2, Tr(Q1 Q2 (θ)) ≥ 1/4);
(3)
and (4) for (P1 , P2 ) in C4 , every minimal (3, 3) decomposition incurs overlap variance
2 4
1/3
at least 27 ( 3 − 2 ) ≈ 0.00543795 and an unconditional operational trace-distance gap
√
√
(3)
(3)
1 4
∆(3,3) (P1 , P2 ) ≤ 37 − 108
( 3 − 21/3 ) ≈ 0.88123736 < 37 ≈ 0.88191710 = ∆max (P1 , P2 ).
The general main conjecture for arbitrary non-commuting, non-projector pairs remains open.

1

Introduction

Let H = Cd (d ≥ 2) be a finite-dimensional complex Hilbert space, and let ρ, σ be density
operators on H with ranks r1 = rank(ρ) and r2 = rank(σ). In the “quantum lost property”
protocol introduced by Pusey and Rudolph [1], an agent attempts to discriminate between ρ
and σ (with equal prior probabilities) while receiving classical side information
Pmspecifying which
pure P
states ρi = |ψi ⟩⟨ψi | and σj =P|ϕj ⟩⟨ϕj P
| from given convex ensembles ρ = i=1 pi |ψi ⟩⟨ψi | and
σ = nj=1 qj |ϕj ⟩⟨ϕj | (pi , qj > 0, i pi = j qj = 1) were independently prepared in each run.
The optimal average success probability is (1 + ∆)/2, where the average trace distance is
m X
n
m X
n
q
X
 X
∆ {pi , ψi }, {qj , ϕj } =
pi qj δ(|ψi ⟩⟨ψi |, |ϕj ⟩⟨ϕj |) =
pi qj 1 − |⟨ψi | ϕj ⟩|2 , (1)
i=1 j=1

i=1 j=1

1


√
and δ(τ1 , τ2 ) = 12 Tr|τ1 − τ2 | denotes the trace distance [2]. By strict concavity of t 7→ 1 − t on
[0, 1] and linearity of the trace, Pusey and Rudolph established the universal upper bound
p
(2)
∆ ≤ 1 − Tr(ρσ),
with equality if and only if the ensembles are unbiased, meaning that
|⟨ψi | ϕj ⟩|2 = Tr(ρσ)
for all 1 ≤ i ≤ m, 1 ≤ j ≤ n.
(3)
p
When (3) is achievable, ∆max (ρ, σ) = 1 − Tr(ρσ) confers a direct operational meaning on the
Hilbert-Schmidt inner product Tr(ρσ), and for ρ = σ = I/d witnesses preparation contextuality
in the sense of Spekkens [5, 1].
Pusey and Rudolph [1] proved the existence of minimal-rank unbiased decompositions
(m = r1 , n = r2 ) in four regimes: qubits (d = 2), maximally mixed σ = I/d, pure σ (r2 = 1),
and arbitrary rank-2 σ (r2 = 2, any ρ). Supported by numerical evidence, they formulated two
conjectures:
(i) Main Conjecture (Pusey and Rudolph [1]): Every pair of finite-dimensional density
operators (ρ, σ) admits a pair of finite unbiased pure-state decompositions. In their
conclusions, they explicitly singled out the commuting case ([ρ, σ] = 0) as a notable open
special case.
(ii) Stronger Minimal-Rank Conjecture (Pusey and Rudolph [1]): Every pair (ρ, σ)
admits a pair of unbiased pure-state decompositions with both decompositions minimal
(m = rank ρ and n = rank σ).

1.1

Main Results

We settle the stronger minimal-rank conjecture completely in the negative for every ambient
dimension d ≥ 4, and we prove the main conjecture affirmatively across all dimensions d ≥ 2
for every commuting pair and every projector-coupled pair (including arbitrary non-commuting
pairs in which one state is a normalized orthogonal projector).
Theorem 1 (All-Dimension Affirmative Resolution for Commuting and Projector-Coupled
States). Let ρ and σ be density operators on Cd (d ≥ 2) of ranks r1 = rank(ρ) ≥ 1 and
r2 = rank(σ) ≥ 1, and assume that


σ, σ 1/2 ρσ 1/2 = 0
(4)
(equivalently, Πµ ρΠµ′ = 0 for every pair of distinct nonzero eigenvalues µ ̸= µ′ of σ, where Πµ
is the spectral projector onto the µ-eigenspace of σ; arbitrary non-commuting coupling between
supp(σ) and ker(σ)P
is permitted). Then (ρ,P
σ) admits an explicit pair of unbiased pure-state
n
2
decompositions ρ = m
p
|ψ
⟩⟨ψ
|
and
σ
=
i
i
i
i=1
j=1 qj |ϕj ⟩⟨ϕj | satisfying |⟨ψi | ϕj ⟩| = Tr(ρσ) for
all i, j, with linear ensemble sizes
m ≤ max(r1 , 2r1 − 2),
n ≤ 2⌈log2 r2 ⌉ < 2r2 ,
(5)
p
and hence ∆max (ρ, σ) =
1 − Tr(ρσ). In particular, the main conjecture of Pusey and
Rudolph [1] holds unconditionally in every finite dimension d ≥ 2 for:
(a) every commuting pair of density operators ([ρ, σ] = 0); and
(b) every non-commuting pair in which σ = P/r2 is a normalized orthogonal projector of
arbitrary rank r2 ∈ {1, . . . , d} and ρ is completely arbitrary (or symmetrically with ρ and σ
interchanged).
2


Theorem 2 (Disproof of the Minimal-Rank Conjecture and Even-Odd Parity Dichotomy in All
d ≥ 4). For every integer r ≥ 3, let d ≥ r + 1 and consider the commuting normalized projectors
on Cd given by
r

1X
1
(r)
P2 =
|a⟩⟨a|,
(6)
P1 = |0⟩⟨0| + |1⟩⟨1| + |2⟩⟨2| ,
3
r
a=1

which have ranks (3, r), two-dimensional support intersection W = span{|1⟩, |2⟩}, and Hilbert(r)
2
Schmidt product Tr(P1 P2 ) = 3r
. Then:
(r)

(a) Odd-rank impossibility: Whenever r = 2k + 1 ≥ 3 is odd, the pair (P1 , P2 ) admits no
minimal (3, r) unbiased pure-state decomposition. In particular, the stronger minimal-rank
conjecture of Pusey and Rudolph [1] fails in every ambient dimension d ≥ 4, even for
commuting normalized projectors.
(b) Open spectral stability: For every odd r = 2k + 1 ≥ 3, every s ∈ (0, 1), and every positive
definite diagonal matrix D = diag(λ1 , . . . , λr−2 ) on span{|3⟩, . . . , |r⟩} with Tr(D) = 1 − s
satisfying (r − 3)λmax < (r − 1)λmin (vacuously satisfied for all λ1 = 1 − s > 0 when
r = 3), the commuting pair (P1 , 2s IW ⊕ D) admits no minimal (3, r) unbiased pure-state
decomposition.
(r)

(c) Even-rank sufficiency: Whenever r = 2k ≥ 4 is even, (P1 , P2 ) admits an explicit
minimal (3, 2k) unbiased pure-state decomposition constructed from the equilateral trine
frame on W and two order-k discrete Fourier bases on orthogonal k-dimensional subspaces.
(d) Minimal versus general separation: For every r ≥ 3 (odd or q
even), Theorem 1
(r)

guarantees finite unbiased decompositions achieving ∆max (P1 , P2 ) =
(3)

an explicit (3, 4) unbiased decomposition saturates ∆max (P1 , P2 ) =

√

2
1 − 3r
; for r = 3,

7
3 .

Theorem 3 (Exact Critical-Angle Phase Transition in C4 ). For θ ∈ [0, π/2], define the pair of
rank-3 normalized projectors in C4 with principal angles (0, 0, θ) by
Q1 =


1
|0⟩⟨0| + |1⟩⟨1| + |2⟩⟨2| ,
3

Q2 (θ) =


1
|0⟩⟨0| + |1⟩⟨1| + |2θ ⟩⟨2θ | ,
3

(7)

2

θ
where |2θ ⟩ = cos θ |2⟩ + sin θ |3⟩ and Tr(Q1 Q2 (θ)) = 2+cos
. Then (Q1 , Q2 (θ)) admits a pair of
9
minimal (3, 3) unbiased pure-state decompositions if and only if
h πi
 1
1
θ ∈ 0,
⇐⇒ cos θ ≥
⇐⇒ Tr Q1 Q2 (θ) ≥ .
(8)
3
2
4

Theorem 4 (Unconditional Quantitative Variance and Operational Trace-Distance Gap). For
(3)
(3)
the canonical commuting rank-3 pair (P1 , P2 ) in C4 from (6) (with Tr(P1 P2 ) = 29 and
√
P
(3)
∆max (P1 , P2 ) = 37 ), every minimal (3, 3) pure-state decomposition P1 = 3i=1 pi |ψi ⟩⟨ψi | and
P
(3)
P2 = 3j=1 qj |ϕj ⟩⟨ϕj | has pi = qj = 31 and satisfies the unconditional variance lower bound
3

1 X
Var(3,3) {ψi }, {ϕj } :=
9

i,j=1


2 2
2 4
≥
|⟨ψi | ϕj ⟩|2 −
− 21/3 ≈ 0.00543795,
9
27 3

and consequently the unconditional operational trace-distance upper bound
√


7
1
4
1/3
∆(3,3) {ψi }, {ϕj } ≤
−
−2
≈ 0.88123736
3
108 3
√
7
(3) 
< 0.88191710 ≈
= ∆max P1 , P2 .
3
3

(9)

(10)


1
Furthermore, an explicit minimal (3, 3) witness achieves Var = 162
≈ 0.00617284 and ∆ =
√ √
6+ 30
≈ 0.88074615.
9

Remark 5 (Scope and Remaining Open Problem). By Pusey and Rudolph [1], minimal unbiased
decompositions always exist when min(r1 , r2 ) ≤ 2 (hence for all d ≤ 2). Theorem 2 shows that
(r1 , r2 ) = (3, 3) in d = 4 is the exact minimal rank pair at which minimal unbiasedness breaks
down. The general non-commuting, non-projector main conjecture for arbitrary finite (m, n)
when both [σ, σ 1/2 ρσ 1/2 ] ̸= 0 and [ρ, ρ1/2 σρ1/2 ] ̸= 0 remains open, as does whether minimal (3, 3)
decompositions always exist for full-rank pairs in d = 3.

2

Proof of Theorem 1: Bipartite Forest Transport and Phase
Lifting

1/2 σ 1/2 = 0, so supp(ρ) ⊥ supp(σ).
0. If c = 0, then ρP
Proof of Theorem 1. Let c := Tr(ρσ)
Pr≥
1
2
Taking spectral decompositions ρ = i=1 pi |ψi ⟩⟨ψi | and σ = rj=1
qj |ϕj ⟩⟨ϕj | yields |⟨ψi | ϕj ⟩|2 =
0 = c with m = r1 ≤ max(r1 , 2r1 − 2) and n = r2 ≤ 2⌈log2 r2 ⌉ .
Assume now that c > 0. Restricting to supp(σ) (of dimension r2 ), the Hermitian operators
σ and M := σ 1/2 ρσ 1/2 commute by (4). Therefore they share an orthonormal eigenbasis
{|z1 ⟩, . . . , |zr2 ⟩} of supp(σ) with eigenvalues

σ 1/2 ρσ 1/2 |zl ⟩ = λl |zl ⟩
(1 ≤ l ≤ r2 ),
(11)
P2
P2
where µl > 0, rl=1
µl = 1, λl ≥ 0, and rl=1
λl = Tr(σ 1/2 ρσ 1/2 ) = c. By relabeling indices if
needed, assume λ1 , . . . , λL > 0 and λL+1 = · · · = λr2 = 0, where 1 ≤ L ≤ min(r1 , r2 ).
For 1 ≤ l ≤ L, define
−1/2 1/2 1/2
|el ⟩ := λl
ρ σ |zl ⟩ ∈ supp(ρ).
(12)
σ|zl ⟩ = µl |zl ⟩,

These vectors are orthonormal, since
⟨el | el′ ⟩ = (λl λl′ )−1/2 ⟨zl |σ 1/2 ρσ 1/2 |zl′ ⟩ = δll′ .
Extend {|e1 ⟩, . . . , |eL ⟩} to an orthonormal basis {|e1 ⟩, . . . , |er√
1 ⟩} of supp(ρ). For every k > L
and every l ∈ {1, . . . , r2 }: if l ≤ L, then ⟨ek |ρ1/2 σ 1/2 |zl ⟩ = λl ⟨ek | el ⟩ = 0; if l > L, then
∥ρ1/2 σ 1/2 |zl ⟩∥2 = λl = 0, so ρ1/2 σ 1/2 |zl ⟩ = 0. Setting λk := 0 for L < k ≤ r1 , we define
|wk ⟩ := ρ1/2 |ek ⟩ P
for 1 ≤ k ≤ r1 . Because P
|ek ⟩ ∈ supp(ρ), every νk := ∥|wk ⟩∥2 = ⟨ek |ρ|ek ⟩ is
r1
1
strictly positive, k=1 νk = Tr(ρ) = 1, and rk=1
|wk ⟩⟨wk | = ρ1/2 Psupp(ρ) ρ1/2 = ρ. Moreover, for
all 1 ≤ k ≤ r1 and 1 ≤ l ≤ r2 ,
(p
λk /µk if k = l ≤ L,
−1/2
⟨wk | zl ⟩ = µl
⟨ek |ρ1/2 σ 1/2 |zl ⟩ =
(13)
0
otherwise.
P1
P1
Define sk := λk /νk ≥ 0 for 1 ≤ k ≤ r1 , so rk=1
νk sk = rk=1
λk = c. Partition {1, . . . , r1 } =
I+ ⊔ I0 ⊔ I− into
I+ = {k : sk > c},

I− = {k : sk < c}.
P1
νk (sk − c) = 0, the
Note that every a ∈ I+ has sa > c > 0, hence λa > 0 and a ≤ L. Since rk=1
sets I+ and I− are either both empty or both nonempty, and
X
X
νa (sa − c) =
νb (c − sb ) ≥ 0.
(14)
a∈I+

I0 = {k : sk = c},

b∈I−

Step 1: Northwest-corner bipartite forest transport. If I+ = ∅, then I− = ∅ and I0 =
{1, . . . , r1 }; we set E = ∅ and ηl = 1 for all 1 ≤ l ≤ r2 . If I+ ̸= ∅, treat ua := νa (sa − c) > 0
4


(a ∈ I+ ) as supplies and vb := νb (c − sb ) > 0 (b ∈ I− ) as demands of equal total mass (14). Run
the standard northwest-corner greedy allocation: order I+ and I− arbitrarily, maintain current
indices (a, b), assign flow mab = min(ua , vb ) > 0 to edge (a, b), subtract mab from both ua and
vb , and advance whichever index reaches zero (or both on a tie). At each step at least one vertex
is exhausted and permanently removed, so no cycle can ever be formed and the resulting support
graph G = (I+ ∪ I− , E) is an acyclic bipartite forest with at most |I+ | + |I− | − 1 edges.
b
For each (a, b) ∈ E, define the convex weight tab := sc−s
∈ (0, 1) and pair weight
a −sb
wab := mab

sa − sb
> 0.
(sa − c)(c − sb )

mab
ab
Directly by algebra, tab sa + (1 − tab )sb = c, wab tab = sma −c
, and wab (1 − tab ) = c−s
. Summing
b
over incident edges recovers the exact marginals
X
X
wab tab = νa (∀a ∈ I+ ),
wab (1 − tab ) = νb (∀b ∈ I− ),
(15)
b:(a,b)∈E

P

a:(a,b)∈E

Pr1

P

and therefore k∈I0 νk + (a,b)∈E wab = k=1 νk = 1.
Step 2: Edge phase orthogonalization and forest phase lifting. For each edge (a, b) ∈ E,
pick a unit complex number eiθab ∈ S 1 such that Re(eiθab ⟨wa | wb ⟩) = 0 (explicitly, eiθab = 1
if ⟨wa | wb ⟩ = 0, and eiθab = i ⟨wa | wb ⟩/|⟨wa | wb ⟩| otherwise). Because G = (I+ ∪ I− , E) is a
forest (zero cycles), breadth-first traversal of each connected component from an arbitrary root
(with ηroot = 1) uniquely assigns a phase ηu ∈ S 1 to every u ∈ I+ ∪ I− such that
ηa ηb = i eiθab

⇐⇒

e−iθab ηa ηb = i

for every (a, b) ∈ E.

(16)

For any index l ∈ {1, . . . , r2 } \ (I+ ∪ I− ), set ηl = 1.
Step 3: Explicit pure-state ensembles and unbiasedness verification. Define the pure-state
ensemble for ρ by:
−1/2

 for each k ∈ I0 : |ψk ⟩ := νk

|wk ⟩ with probability pk := νk ;

 for each (a, b) ∈ E and α ∈ {+1, −1}:
r
r
tab
1 − tab
iθab
|ψa,b,α ⟩ :=
|wb ⟩,
|wa ⟩ + αe
νa
νb

pa,b,α :=

wab
.
2

(17)

Because Re(eiθab ⟨wa | wb ⟩) = 0, each vector (17) has unit norm:
s

tab (1 − tab )
t
1
−
t
ab
ab
∥|ψa,b,α ⟩∥2 =
νa +
νb + 2α
Re eiθab ⟨wa | wb ⟩ = 1.
νa
νb
νa νb
Summing α = ±1 cancels cross terms, and (15) gives
X
k∈I0

pk |ψk ⟩⟨ψk | +

X

X wab

(a,b)∈E α=±1

2

|ψa,b,α ⟩⟨ψa,b,α | =

r1
X
|wk ⟩⟨wk | = ρ.
k=1

The cardinality of this ensemble is m = |I0 | + 2|E|. If I+ = ∅, then m = r1 ; if I+ ̸= ∅, then
|I+ |, |I− | ≥ 1 and |E| ≤ |I+ | + |I− | − 1, giving m ≤ |I0 | + 2(|I+ | + |I− | − 1) ≤ 2r1 − 2, so
m ≤ max(r1 , 2r1 − 2) in all cases.
For σ, let N := 2⌈log2 r2 ⌉ (so r2 ≤ N < 2r2 ), and let H ∈ {±1}N ×N be the order-N SylvesterHadamard matrix satisfying H T H = N IN . Define n = N pure states with uniform weights
qj = 1/N (1 ≤ j ≤ N ) by
r2
X
√
|ϕj ⟩ :=
Hjl ηl µl |zl ⟩.
(18)
l=1

5


P2
µl = 1, and by H T H = N IN ,
Since {|zl ⟩} is orthonormal and |Hjl ηl | = 1, ∥|ϕj ⟩∥2 = rl=1


r2
r2
N
N
X
X
X
X
1
1
√


|ϕj ⟩⟨ϕj | =
Hjl Hjl′ ηl ηl′ µl µl′ |zl ⟩⟨zl′ | =
µl |zl ⟩⟨zl | = σ.
N
N
′
j=1

l,l =1

j=1

l=1

Finally, compute every cross-overlap using (13). For every 1 ≤ k ≤ r1 and 1 ≤ j ≤ N ,
(
p
√
√
Hjk ηk µk · λk /µk = Hjk ηk λk if k ≤ L,
⟨wk | ϕj ⟩ =
0
if k > L.
For k ∈ I0 , |⟨ψk | ϕj ⟩|2 = λk /νk = sk = c. For (a, b) ∈ E and α ∈ {±1}: recall a ≤ L; if b > L,
then λb = sb = 0 and ⟨wb | ϕj ⟩ = 0, so
|⟨ψa,b,α | ϕj ⟩|2 =

tab
λa = tab sa + (1 − tab ) · 0 = c.
νa

If b ≤ L, then factoring out ηa ∈ S 1 and applying (16) yields
2
p
√
|⟨ψa,b,α | ϕj ⟩|2 = Hja tab sa + αHjb e−iθab ηa ηb
(1 − tab )sb
p
2
√
= Hja tab sa + i αHjb (1 − tab )sb = tab sa + (1 − tab )sb = c.

Thus every pair has overlap c = Tr(ρσ). Both special cases (a) and (b) immediately satisfy (4):
if [ρ, σ] = 0, then σ and σ 1/2 ρσ 1/2 = σρ commute; if σ = P/r2 is a normalized projector, then σ
has only one nonzero eigenvalue µ = 1/r2 , so [σ, σ 1/2 ρσ 1/2 ] = r2−2 [P, P ρP ] = 0 for every ρ.

3

Proof of Theorem 2: Parity Obstruction and Even-Rank
Construction

We first record two elementary rigidity lemmas for minimal decompositions of normalized
projectors.
1
Lemma 6 (Minimal-Decomposition
Pr Rigidity of Projectors). Let P = r Π be a rank-r normalized
orthogonal projector. If P = i=1 pi |ψi ⟩⟨ψi | with pi > 0 and ∥|ψi ⟩∥ = 1, then pi = 1r for all i
and {|ψ1 ⟩, . . . , |ψr ⟩} is an orthonormal basis of supp(P ).
√
√
Proof. Identify supp(P ) ∼
= Cr and form the r × r matrix V = [ p1 |ψ1 ⟩, . . . , pr |ψr ⟩]. By the
Schrödinger-HJW ensemble classification [4, 3] (directly, the decomposition reads V V ∗ = 1r Ir ),
√
√
rV is unitary. Hence its columns rpi |ψi ⟩ form an orthonormal basis of Cr . Taking norms
gives rpi ∥|ψi ⟩∥2 = rpi = 1, so pi = 1r and ⟨ψi | ψi′ ⟩ = δii′ .

Lemma 7 (Mercedes-Benz Trine Uniqueness). Let W ⊂ Cd be a two-dimensional subspace, let
|e0 ⟩ ⊥ W be a unit vector, and let {|ψ1 ⟩, |ψ2 ⟩, |ψ3 ⟩} be an orthonormal basis of span{|e0 ⟩} ⊕ W
satisfying |⟨e0 | ψi ⟩|2 = 13 for i = 1, 2, 3. Adjust global phases so ⟨e0 | ψi ⟩ = √13 , and write
q
|ψi ⟩ = √13 |e0 ⟩ + 23 |ûi ⟩ with unit vectors |ûi ⟩ ∈ W . Then:
(i) ⟨ûi | ûi′ ⟩ = − 12 for all i ̸= i′ , so there is an orthonormal basis {|w1 ⟩, |w2 ⟩} of W in which


|ûk ⟩ = cos 2π(k−1)
|w1 ⟩ + sin 2π(k−1)
|w2 ⟩ (k = 1, 2, 3);
3
3
(ii) the Bloch vectors ⃗a1 , ⃗a2 , ⃗a3 ∈ S 2 of |ûi ⟩⟨ûi | on W form an equilateral triangle in a twodimensional plane AW ⊂ R3 (dim AW = 2); and

6


(iii) a unit vector |v̂⟩ ∈ W satisfies |⟨ûi | v̂⟩|2 = 12 for all i = 1, 2, 3 if and only if |v̂⟩ equals
|±i⟩W := √12 (|w1 ⟩ ± i|w2 ⟩) up to a global phase.
Proof. For i ̸= i′ , 0 = ⟨ψi | ψi′ ⟩ = 13 + 23 ⟨ûi | ûi′ ⟩, which yields ⟨ûi | ûi′ ⟩ = − 12 . Because the 3 × 3
Gram matrix (⟨ûi | ûi′ ⟩) equals that of the real trine vectors (cos 2π(k−1)
, sin 2π(k−1)
)T ∈ C2
3
3
(which span C2 ), there exists a unitary mapping the trine vectors onto {|ûk ⟩}, proving (i). In
the basis {|w1 ⟩, |w2 ⟩}, |ûk ⟩⟨ûk | = 12 (IW + cos 4π(k−1)
σz + sin 4π(k−1)
σx ), whose Bloch vectors lie
3
3
◦
at 120 intervals in the x-z plane AW = span{⃗ex , ⃗ez }, proving (ii). For any unit vector |v̂⟩ ∈ W
with Bloch vector ⃗b ∈ S 2 , |⟨ûi | v̂⟩|2 = 12 (1 + ⃗ai · ⃗b) = 12 for i = 1, 2, 3 holds if and only if ⃗b ⊥ AW ,
i.e., ⃗b = ±⃗ey , which corresponds precisely to |±i⟩W up to a global phase.
Proof of Theorem 2. We prove (a) and (b) simultaneously. Let r = 2k + 1 ≥ 3 be odd, s ∈ (0, 1),
and P2 = 2s IW ⊕ D where D = diag(λ1 , . . . , λr−2 ) > 0 on W ′ := span{|3⟩, . . . , |r⟩} with
(r)

Tr(D) = 1 − s. (The projector P2 is the special case s = 2r and λ1 = · · · = λr−2 = 1r .) Notice
that Tr(P1 P2 ) = 3s .
P
P
Suppose for contradiction that P1 = 3i=1 pi |ψi ⟩⟨ψi | and P2 = rj=1 qj |ϕj ⟩⟨ϕj | form minimal
(3, r) unbiased decompositions. By Lemma 6, pi = 13 and {|ψ1 ⟩, |ψ2 ⟩, |ψ3 ⟩} is an orthonormal
basis of supp(P1 ) = span{|0⟩} ⊕ W . Write |ψi ⟩ = αi |0⟩ + ui with ui ∈ W and |αi |2 + ∥ui ∥2 = 1.
Unbiasedness implies ⟨ψi |P2 |ψi ⟩ = Tr(P1 P2 ) = 3s for each i. On the other hand, ⟨ψi |P2 |ψi ⟩ =
s
2
2
2
and |αi |2 = 13 for i = 1, 2, 3. By Lemma 7, after fixing
2 ∥ui ∥ . Since s > 0, we obtain ∥ui ∥ =
q3
global phases we have |ψi ⟩ = √13 |0⟩ + 23 |ûi ⟩, where {|ûi ⟩} is the trine frame in an orthonormal
basis {|w1 ⟩, |w2 ⟩} of W .
Next, write each |ϕj ⟩ ∈ supp(P2 ) = W ⊕ W ′ as |ϕj ⟩ = vj + βj (vj ∈ W , βj ∈ W ′ ,
∥vj ∥2 + ∥βj ∥2 = 1). Unbiasedness gives 13 ∥vj ∥2 = ⟨ϕj |P1 |ϕj ⟩ = Tr(P1 P2 ) = 3s , forcing ∥vj ∥2 = s
and ∥βj ∥2 = 1 − s > 0 for every j = 1, . . . , r. Setting |v̂j ⟩ := s−1/2 vj ∈ W , the cross-overlap
condition becomes
s
2s
1
= |⟨ψi | ϕj ⟩|2 = |⟨ûi | v̂j ⟩|2 =⇒ |⟨ûi | v̂j ⟩|2 =
(∀i ∈ {1, 2, 3}, ∀j ∈ {1, . . . , r}).
3
3
2
By Lemma 7(iii), each |v̂j ⟩ equals either |+i⟩W or |−i⟩W up to a global phase. Partition
√
{1, . . . , r} = J+ ⊔ J− accordingly, and absorb global phases so that vj = s|+i⟩W for j ∈ J+
√
and vj = s|−i⟩W for j ∈ J− .
P
Inspecting the blocks of P2 = rj=1 qj (vj + βj )(vj∗ + βj∗ ) = 2s |+i⟩⟨+i|W + 2s |−i⟩⟨−i|W + D:
P
P
(1) The |+i⟩⟨+i|W and |−i⟩⟨−i|W diagonal blocks give j∈J+ qj s = 2s and j∈J− qj s = 2s , so
P
P
1
j∈J+ qj =
j∈J− qj = 2 . In particular J+ and J− are nonempty.
(2) The off-diagonal |+i⟩W ⟨W ′ | and |−i⟩W ⟨W ′ | blocks vanish, giving
X
X
qj βj = 0,
qj βj = 0.
j∈J+

j∈J−

If |J+ | = 1, then qj βj = 0 contradicts ∥βj ∥2 = 1P− s > 0; thus |J+ | ≥ 2 P
and |J− | ≥ 2.
∗
Moreover, these linear relations imply that M+ := j∈J+ qj βj βj and M− := j∈J− qj βj βj∗
satisfy
rank(M+ ) ≤ |J+ | − 1,
rank(M− ) ≤ |J− | − 1.
(3) The W ′ × W ′ block gives M+ + M− = D, which has rank r − 2. Since rank(M+ ) +
rank(M− ) ≤ (|J+ | − 1) + (|J− | − 1) = r − 2 = rank(D), equality must hold throughout:
k+ := rank(M+ ) = |J+ | − 1, k− := rank(M− ) = |J− | − 1, and k+ + k− = r − 2. Conjugating
by D−1/2 yields D−1/2 M+ D−1/2 + D−1/2 M− D−1/2 = Ir−2 with rank(D−1/2 M+ D−1/2 ) +
rank(D−1/2 M− D−1/2 ) = r − 2. Thus Π+ := D−1/2 M+ D−1/2 and Π− := D−1/2 M− D−1/2
are complementary orthogonal projectors of ranks k+ and k− , so M+ = D1/2 Π+ D1/2 and
M− = D1/2 Π− D1/2 .
7


(4) Evaluating traces directly from ∥βj ∥2 = 1 − s and
Tr(DΠ+ ) = Tr(M+ ) =

X

qj ∥βj ∥2 =

j∈J+

1
j∈J± qj = 2 yields

P

1−s
1
= Tr(D),
2
2

Tr(DΠ− ) =

1
Tr(D). (19)
2

Now r = 2k + 1 is odd, so k+ + k− = r − 2 = 2k − 1 is odd. Therefore one of k+ , k− is at most
r−3
r−1
k − 1 = r−3
2 while the other is at least k = 2 . Without loss of generality assume k+ ≤ 2 (so
r−1
k− ≥ 2 ). Because λmin Ir−2 ⪯ D ⪯ λmax Ir−2 and Π± are orthogonal projectors of ranks k± ,
r−3
λmax ,
2
r−1
λmin .
Tr(DΠ− ) ≥ λmin Tr(Π− ) = k− λmin ≥
2
Tr(DΠ+ ) ≤ λmax Tr(Π+ ) = k+ λmax ≤

1−s
Under the hypothesis (r − 3)λmax < (r − 1)λmin (which holds automatically for D = r−2
Ir−2
because (r − 3) < (r − 1), and holds vacuously for r = 3 since 0 < 2λ1 ), we obtain Tr(DΠ+ ) <
Tr(DΠ− ), contradicting Tr(DΠ+ ) = Tr(DΠ− ) = 21 Tr(D) in (19). This proves (a) and (b).
To prove (c), let r = 2k ≥ 4 be even and set ωk := e2πi/k . Take the orthonormal trine
decomposition of P1 with pl = 31 (l = 0, 1, 2):
r 

2πl
2πl
2
1
cos
|1⟩ + sin
|2⟩ .
|ψl ⟩ := √ |0⟩ +
3
3
3
3

Split W ′ = span{|3⟩, . . . , |2k⟩} = V+ ⊕ V− with V+ = span{|3⟩, . . . , |k + 1⟩} and V− = span{|k +
1
2⟩, . . . , |2k⟩} (each of dimension k − 1), and define 2k vectors with uniform weights qj = 2k
(j = 0, . . . , k − 1):
k−1

1 X jt
1
√
√
|+i⟩
+
|ϕ+
⟩
:=
ω |2 + t⟩,
W
j
k
k t=1 k
k−1

1
|ϕ−
j ⟩ := √

1 X jt
|−i⟩W + √
ω |k + 1 + t⟩,
k
k t=1 k

k−1
− k−1
where |±i⟩W = √12 (|1⟩ ± i|2⟩). Because {|ϕ+
j ⟩}j=0 and {|ϕj ⟩}j=0 are the order-k discrete Fourier
transforms of the orthonormal bases {|+i⟩W , |3⟩, . . . , |k + 1⟩} and {|−i⟩W , |k + 2⟩, . . . , |2k⟩} of
(2k)
two orthogonal k-dimensional subspaces, their union is an orthonormal basis of supp(P2 )
(2k)
reconstructing P2 . For every l ∈ {0, 1, 2}, j ∈ {0, . . . , k − 1}, and sign ±,
2
|⟨ψl | ϕ±
j ⟩| =

2 cos(2πl/3) ± i sin(2πl/3) 2
1
2
(2k) 
√
=
=
= Tr P1 P2
.
3k
3k
3(2k)
2
(r)

For (d),
q Theorem 1 applies to every (P1 , P2 ), and for r = 3 the explicit 4-state ensemble

(3)
2
α
1
√
and satisfies |⟨ψl | ϕ±,α ⟩|2 =
3 |±i⟩W + 3 |3⟩ (α ∈ {±1}, q±,α = 4 ) reconstructs P2
2 2 1
2
3 · 3 · 2 = 9 for all l, ±, α.

|ϕ±,α ⟩ =

4

Proof of Theorem 3: Exact Critical Angle θ∗ = π/3
2

θ
Proof of Theorem 3. Let c(θ) := Tr(Q1 Q2 (θ)) = 2+cos
.
9
1
Sufficiency (θ ∈ [0, π/3]). Since cos θ ≥ 2 , we have 4 cos2 θ − 1 ≥ 0, so
√
−1 + i 4 cos2 θ − 1
1
iγ
e :=
∈ S1
(i.e., cos γ = −
)
2 cos θ
2 cos θ

8


2πk
is well defined. Let |ûk ⟩ = cos 2πk
3 |0⟩ + sin 3 |1⟩ (k = 0, 1, 2) be the real trine vectors in W :=
span{|0⟩, |1⟩}, and define orthonormal bases of supp(Q1 ) and supp(Q2 (θ)) (with pk = ql = 13 ) by

r
|ψk ⟩ :=

2
1
|ûk ⟩ + √ |2⟩,
3
3

r
|ϕl ⟩ :=

2 iγ
1
e |ûl ⟩ + √ |2θ ⟩
3
3

(k, l ∈ {0, 1, 2}).

Then ⟨ûk | ûl ⟩ = 1 if k = l and − 12 if k ̸= l. Hence:
 if k = l:

1
1
2 + cos2 θ
|⟨ψk | ϕl ⟩|2 = |2eiγ + cos θ|2 = (4 + 4 cos θ cos γ + cos2 θ) =
;
9
9
9
 if k ̸= l:

1
2 + cos2 θ
1
.
|⟨ψk | ϕl ⟩|2 = |−eiγ + cos θ|2 = (1 − 2 cos θ cos γ + cos2 θ) =
9
9
9
Thus every (Q1 , Q2 (θ)) with θ ∈ [0, π/3] admits minimal (3, 3) unbiased decompositions.
Necessity (θ ∈ (0, π/2]). Suppose (Q1 , Q2 (θ)) admits minimal (3, 3) unbiased decompositions.
By Lemma 6, {|ψj ⟩}2j=0 and {|ϕk ⟩}2k=0 are orthonormal bases of supp(Q1 ) and supp(Q2 (θ)).
Write |ψj ⟩ = uj + αj |2⟩ (uj ∈ W , ∥uj ∥2 + |αj |2 = 1). Then
 1

1
2 + cos2 θ
= ⟨ψj |Q2 (θ)|ψj ⟩ = ∥uj ∥2 + |αj |2 cos2 θ = 1 − |αj |2 sin2 θ .
9
3
3
Since sin θ > 0 on (0, π/2], this forces |αj |2 = 13 and ∥uj ∥2 = 23 for all j = 0, 1, 2. Symmetrically,
writing |ϕk ⟩ = vk + βk |2θ ⟩ gives |βk |2 = 31 and ∥vk ∥2 = 23 for all k = 0, 1, 2.
Adjust global phases so αj = βk = √13 . By Lemma 7(i), after choosing the trine orthonormal
basis of W for {|ûj ⟩}, there exists a unitary U ∈ U (2) on W such that |v̂k ⟩ = U |ûk ⟩ (k = 0, 1, 2),
where |ûk ⟩ = (cos φk , sin φk )T with φk = 2πk
3 . Parameterize U ∈ U (2) in the Pauli basis as

U = eiγ w0 I2 + i(w1 σx + w2 σy + w3 σz ) ,

w0 , w1 , w2 , w3 ∈ R,

3
X

wµ2 = 1.

µ=0

Using ⟨ûj |I2 |ûk ⟩ = cos(φk − φj ), ⟨ûj |(iσy )|ûk ⟩ = sin(φk − φj ), ⟨ûj |σz |ûk ⟩ = cos(φk + φj ), and
⟨ûj |σx |ûk ⟩ = sin(φk + φj ), we obtain


Mjk := ⟨ûj |U |ûk ⟩ = eiγ r1 cos(φk − φj − ξ) + i r2 cos(φk + φj − ζ) ,
p
p
where r1 = w02 + w22 , r2 = w12 + w32 satisfy r12 + r22 = 1, and ξ, ζ ∈ R.
Because gcd(2, 3) = 1, the map (j, k) 7→ (u, v) := (k − j mod 3, k + j mod 3) is a bijection
on Z3 × Z3 . Define xu := r1 cos( 2πu
− ξ) and yv := r2 cos( 2πv
3 − ζ) for u, v ∈ {0, 1, 2}; note that
P2
P2
P2 32
P2
3 2
2 = 3 r 2 . The unbiasedness condition
x
=
y
=
0,
x
=
r
,
and
y
u=0 u
v=0 v
u=0 u
v=0 v
2 1
2 2
9|⟨ψj | ϕk ⟩|2 = 2 + cos2 θ reads |2eiγ (xu + iyv ) + cos θ|2 = 2 + cos2 θ for all (u, v) ∈ Z3 × Z3 .
Multiplying inside the modulus by e−iγ , expanding, canceling cos2 θ, and dividing by 4 yields
the separated system

 1
x2u + xu cos θ cos γ + yv2 − yv cos θ sin γ =
2

(∀u, v ∈ {0, 1, 2}).

(20)

Since the two bracketed expressions depend independently on u and v, there exist real constants
C1 , C2 with C1 + C2 = 12 such that x2u + Axu = C1 for all u ∈ {0, 1, 2} (with A := cos θ cos γ)
and yv2 + Byv = C2 for all v ∈ {0, 1, 2} (with B := − cos θ sin γ).
9


We claim C1 ≤ 2A2 . Indeed, the quadratic equation t2 + At − C1 = 0 has at most two
distinct real roots, so at least two of x0 , x1 , x2 coincide. Since x0 + x1 + x2 = 0, the multiset
{x0 , x1 , x2 } must equal {t, t, −2t} for some t ∈ R. Equating t2 + At = C1 = 4t2 − 2At gives
3t(t − A) = 0, so either t = 0 (hence C1 = 0 ≤ 2A2 ) or t = A (hence C1 = 2A2 ). Identically,
C2 ≤ 2B 2 . Summing the two inequalities gives
1
= C1 + C2 ≤ 2(A2 + B 2 ) = 2 cos2 θ(cos2 γ + sin2 γ) = 2 cos2 θ,
2
and therefore cos2 θ ≥ 14 , i.e., θ ∈ [0, π/3].

5

Proof of Theorem 4: Bloch Light-Cone Lower Bound

P
P
(3)
Proof of Theorem 4. Let P1 = 3i=1 pi |ψi ⟩⟨ψi | and P2 = 3j=1 qj |ϕj ⟩⟨ϕj | be arbitrary minimal
(3, 3) pure-state decompositions. By Lemma 6, pi = qj = 13 , and {|ψi ⟩}3i=1 , {|ϕj ⟩}3j=1 are
orthonormal bases of span{|0⟩, |1⟩, |2⟩} and span{|1⟩, |2⟩, |3⟩}, respectively. Let ui ∈ W =
∼ 2
span{|1⟩,
W -projection of |ψi ⟩, and vj ∈ W be the W -projection
P3 |2⟩} =∗ C bePthe
P of |ϕj ⟩.
Then i=1 ui ui = I2 , 3j=1 vj vj∗ = I2 , ri := ∥ui ∥2 ∈ [0, 1], sj := ∥vj ∥2 ∈ [0, 1], and 3i=1 ri =
P3
j=1 sj = 2. Moreover, ⟨ψi | ϕj ⟩ = ⟨ui | vj ⟩.
Write each 2 × 2 positive semidefinite matrix of rank at most 1 in the Pauli basis as

1
ri I2 + ⃗xi · ⃗σ ,
2


1
sj I2 + ⃗yj · ⃗σ ,
2
P
P
where ⃗xi , ⃗yj ∈ R3 satisfy ∥⃗xi ∥ = ri , ∥⃗yj ∥ = sj , and 3i=1 ⃗xi = 3j=1 ⃗yj = ⃗0. Form the futurelight-cone vectors ai := (ri , ⃗xi )T ∈ R4 and bj := (sj , ⃗yj )T ∈ R4 , together with the 4 × 4 positive
semidefinite matrices
!


3
3
X
X
T ⃗aT
T ′ ⃗bT
T
T
A :=
ai ai =
,
B :=
bj bj = ⃗
,
⃗a X
b
Y
i=1
j=1
ui u∗i =

vj vj∗ =

P
P
P
where T = 3i=1 ri2 = Tr(X), ⃗a = 3i=1 ri ⃗xi , X = P3i=1 ⃗xi ⃗xTi (and analogously T ′ , ⃗b, Y ). Because
|⟨ui | vj ⟩|2 = Tr(ui u∗i vj vj∗ ) = 12 (ai · bj ), we have 3i,j=1 |⟨ψi | ϕj ⟩|4 = 14 Tr(AB), and since the
mean overlap is 29 ,
3

1 X
4
1
Var(3,3) =
|⟨ψi | ϕj ⟩|4 −
=
9
81
36
i,j=1


16
Tr(AB) −
.
9

(21)

P3 Step 1: Exact triangle invariants and Schur-complement splitting. Since ri ∈ [0, 1] and
i=1 ri = 2, the variables u := 1 − r1 , v := 1 − r2 , w := 1 − r3 satisfy u, v, w ≥ 0 and
1
u + v + w = 1. Set p := uv + vw + wu ∈ [0, 13 ] and q := uvw ∈ [0, 27
] (and similarly p′ , q ′ for
s1 , s2 , s3 ). By direct expansion,
T = Tr(X) = (v + w)2 + (u + w)2 + (u + v)2 = 2 − 2p.
P
Since 3i=1 ⃗xi = ⃗0, the three vectors ⃗x1 , ⃗x2 , ⃗x3 form a triangle of side lengths r1 , r2 , r3 and
semiperimeter 1 lying in a two-dimensional plane PX ⊂ R3 (chosen arbitrarily containing
⃗x1 , ⃗x2 , ⃗x3 if they are collinear). By Heron’s formula, the squared triangle area is Area2 =
1 · (1 − r1 )(1 − r2 )(1 − r3 ) = uvw = q, so the 2 × 2 determinant of X restricted to PX is
det2 (X) = ∥⃗x1 × ⃗x2 ∥2 + ∥⃗x2 × ⃗x3 ∥2 + ∥⃗x3 × ⃗x1 ∥2 = 3(2 Area)2 = 12q,

10


2
and the 3×3 determinant of A restricted to span{e0 }⊕PX is det3 (A) = (r1 +r2 +r3 )(2 Area) =
P
16q. Writing e0 = (1, 0, 0, 0)T , notice that 3i=1 ai = 2e0 ; therefore, setting ãi := ai − 32 e0 gives
the exact positive semidefinite splitting
4
A = e0 eT0 + Ã,
3

Ã :=

3
X
i=1

ãi ãTi =


c1 ⃗aT
⃗a X


⪰ 0,

(22)

where c1 := T − 43 = 23 (1 − 3p) ≥ 0 (and symmetrically B = 43 e0 eT0 + B̃ with c2 = 23 (1 − 3p′ ) ≥ 0).
Substituting (22) into Tr(AB) yields
Tr(AB) =


16 4
+ (c1 + c2 ) + Tr ÃB̃ .
9
3

(23)

Step 2: Two-case lower bound on Tr(AB). If c1 + c2 ≥ 16 , then Tr(ÃB̃) ≥ 0 immediately
gives

16 4 1
8
Tr(AB) ≥
+ · = 2 > 2 − 21/3 .
9
3 6
3
Assume now that c1 + c2 < 61 . Then c1 < 61 and c2 < 16 , so p > 41 and p′ > 14 . This
forces u, v, w > 0 strictly (since if any of u, v, w vanished, then p = uv ≤ 41 (u + v)2 = 14 ), so
q = uvw > 0 and det2 (X) = 12q > 0; thus X is strictly positive definite on PX (and Y on PY ).
By the determinant Schur-complement formula on span{e0 } ⊕ PX ,


16q = det3 (A) = det2 (X) T − ⃗aT X −1⃗a = 12q T − ⃗aT X −1⃗a ,
so T − ⃗aT X −1⃗a = 43 , which means ⃗aT X −1⃗a = T − 43 = c1 (and symmetrically ⃗bT Y −1⃗b = c2 ).
Setting z1 := X −1/2⃗a ∈ PX (∥z1 ∥2 = c1 ), z2 := Y −1/2⃗b ∈ PY (∥z2 ∥2 = c2 ), and K := X 1/2 Y 1/2 ,
we obtain the exact Frobenius-norm identity

2
Tr ÃB̃ = c1 c2 + 2z1T Kz2 + ∥K∥2F = K + z1 z2T F .
Let λ1 ≥ λ2 > 0 and µ1 ≥ µ2 > 0 be the positive eigenvalues of X and Y . Because PX and PY
are two-dimensional subspaces of R3 , their intersection PX ∩PY contains a unit vector n̂. Because
Y is strictly positive definite on PY , the vector h := (Y |PY )−1/2 n̂ ∈ PY is well defined and
satisfies Kh = X 1/2 Y 1/2 h = X 1/2√
n̂, ∥Kh∥2 = n̂T X n̂ ≥ λ2 , and ∥h∥2 = n̂T (Y |PY )−1 n̂ ≤ µ−1
2 .
Therefore ∥K∥op ≥ ∥Kh∥/∥h∥ ≥ λ2 µ2 . By the reverse triangle inequality for the operator
norm (and ∥M ∥F ≥ ∥M ∥op ),

Tr ÃB̃ = K + z1 z2T

2
≥
F

p
2
2
√
∥K∥op − ∥z1 ∥∥z2 ∥ + ≥
λ2 µ2 − c1 c2 + .
2

(24)

Step 3: Exact boundary eigenvalue lower bound. Write p = 1−x
with x ∈ [0, 12 ), so c1 = 23 x2
3
2
2 2
1
1
2
2
(and similarly p′ = 1−y
3 , c2 = 3 y , y ∈ [0, 2 )). If x = 0, then p = 3 and (u − v) + (v − w) +
1
1
2
2
2
(w − u) = 2(1 − 3p) = 0, so u = v = w = 3 , q = 27 , and λ2 = 3 = 3 (1 − 2 · 0). For x ∈ (0, 12 ),
2
the cubic g(t) = (t − u)(t − v)(t − w) = t3 − t2 + pt − q has three real roots, g ′ (t) = 3(t − 31 )2 − x3 ,
and g ′′ (t+ ) = 2x > 0 at t+ = 1+x
3 , so t+ is a strict local minimum of g and therefore g(t+ ) ≤ 0.
This gives
(1 + x)2 (1 − 2x)
q ≥ t3+ − t2+ + pt+ =
,
27
p
which also holds with equality at x = 0. Because λ2 = (1 − p) − (1 − p)2 − 12q is strictly
increasing in q, substituting this lower bound for all x ∈ [0, 12 ) yields the perfect-square discriminant

2


2 + x2
4(1 + x)2 (1 − 2x)
x(x + 4) 2
2
(1 − p) − 12q ≤
−
=
,
3
9
3
11


2

2

x +4x
and therefore λ2 ≥ 2+x
= 23 (1 − 2x) for all x ∈ [0, 12 ) (and identically µ2 ≥ 23 (1 − 2y)
3 −
3
for all y ∈ [0, 21 )). Substituting into (23) and (24) gives

Tr(AB) ≥ F (x, y) :=

2
16 8 2
4 p
+ (x + y 2 ) +
(1 − 2x)(1 − 2y) − xy .
9
9
9
+

(25)

Step 4: Exact minimization of F (x, y) via 4t-cancellation. If x2 + y 2 ≥ 29 , then F (x, y) ≥
16
16
160
8
1/3 ) ≈ 1.9735439. Assume therefore that x2 + y 2 < 2 , and
9 + 81 = 81 ≈ 1.9753086 > 3 (2 − 2
9
x−y
1
2 ∈ [0, m2 ] and
by symmetry take x ≥ y ≥ 0. Set m := x+y
[0,
)
and
δ
:=
,
with
t
:=
δ
∈
2
3
2
A := (1 − 2m)2 > 19 . Then x2 + y 2 = 2m2 + 2t, (1 − 2x)(1 − 2y) = A − 4t, and xy = m2 − t.
√
√
1
Moreover, y ≤ m < 13 implies 1 − 2y > 13 ; x < 32 implies 1 − 2x > 1 − 2 3 2 > 18
(since
2
2
x +y
17 2
289
288
8
1
( 18 ) = 324 > 324 = 9 ); and xy ≤ 2 < 9 . Hence
(1 − 2x)(1 − 2y) >

1
1
1 1
· =
>
> (xy)2 ,
18 3
54
81

√
so B(t) := A − 4t − (m2 − t) > 0 unconditionally.
Expanding 4t + B(t)2 , the +4t and −4t cancel identically:
√
√
4t + B(t)2 = 4t + (A − 4t) − 2(m2 − t) A − 4t + (m2 − t)2 = A − 2(m2 − t) A − 4t + (m2 − t)2 .
√
√
√
Comparing with B(0)2 = A − 2m2 A + m4 and using A − 4t ≤ A = 1 − 2m together with
m2 − t ≥ 0 gives
 √

√
4t + B(t)2 − B(0)2 = 2 m2 A − (m2 − t) A − 4t − 2m2 t + t2

≥ 2t(1 − 2m) − 2m2 t + t2 = t 2(1 − 2m − m2 ) + t ≥ 0,
since 1 − 2m − m2 > 1 − 23 − 91 = 29 > 0 for m ∈ [0, 31 ). Thus
F (x, y) ≥ F (m, m) =

 4

4
4 + 4m2 + (1 − 2m − m2 )2 =
(m + 1)4 − 8(m + 1) + 12 .
9
9

The convex quartic h(U ) = U 4 − 8U + 12 (h′′ (U ) = 12U 2 > 0) attains its unique global minimum
on (0, ∞) at U ∗ = 21/3 (m∗ = 21/3 − 1 ≈ 0.259921), with value h(21/3 ) = 6(2 − 21/3 ). Therefore
Tr(AB) ≥ 83 (2 − 21/3 ) universally. Plugging into (21) yields (9):


16
2 4
1 8
Var(3,3) ≥
(2 − 21/3 ) −
=
− 21/3 .
36 3
9
27 3
√
Step 5: Strong concavity operational gap and achieved witness. For f (t) = 1 − t on
1
1
[0, 1), f ′′ (t) = − 4(1−t)
3/2 ≤ − 4 , so by Taylor’s theorem (extending by continuity to t = 1),
f (t) ≤ f (c) + f ′ (c)(t − c) − 18 (t − c)2 for all t ∈ [0, 1] and c ∈ [0, 1). Averaging over the nine
overlap values tij = |⟨ψi | ϕj ⟩|2 (whose mean is c = 92 ) yields
3

1 Xp
∆(3,3) =
1 − tij ≤
9
i,j=1

√


2 1
7
1
4
1/3
−
−2
,
1 − − Var(3,3) ≤
9 8
3
108 3

r

establishing (10). Finally, taking the trine orthonormal basis {|ψl ⟩}3l=1 for P1 and the orthonormal
(3)
basis |ϕ1 ⟩ = |+i⟩W , |ϕ2,3 ⟩ = √12 (|−i⟩W ± |3⟩) for P2 gives overlaps ( 13 , 16 , 16 ) for each l = 1, 2, 3,
q
q
√ √
1
achieving Var = 13 ( 13 − 29 )2 + 32 ( 16 − 29 )2 = 162
and ∆ = 13 23 + 23 56 = 6+9 30 .

12


6

Formal and Computational Verification Scope

To provide independent machine-checked assurance alongside the hand-auditable analytic proofs,
the companion repository implements four complementary verification layers whose exact scopes
are summarized in Table 1:
(1) Zero-float exact arithmetic (verify/verify zero float.py): Syntactically audited
by AST inspection to contain zero floating-point literals, zero float/evalf/n calls, and
zero floating-point library imports (AST AUDIT=(0,0,0)). Using fractions.Fraction and
exact symbolic algebra (SymPy), it verifies Theorem 1 on rational commuting families
(d = 3, 4, 5) and a non-commuting projector-arbitrary witness (d = 3), Theorem 2 evenrank minimal witnesses (r = 4, 6) and (3, 4) witness for r = 3, Theorem 3 symbolic
trine family on [0, π/3] and the Z3 × Z3 bijection, and Theorem 4 symbolic triangle
frame-matrix determinants (det2 (X) = 12q, det3 (A) = 16q, adjugate Schur complement
T − ⃗aT X −1⃗a = 4/3), boundary discriminant, 4t-cancellation, quartic minimization, rational
11009
cube-root bracket (62996/50000 < 21/3 < 62997/50000, yielding 2025000
), and achieved
(3, 3) witness.
(2) 50-digit high-precision check (verify/hp check.py): Evaluates all 10 closed-form
numerical constants in Table 2 at 60-digit working precision in mpmath, asserting 50-digit
algebraic self-consistency checks and exact rounding to all 10 reported 12-decimal-place
values, alongside 50-digit checks of the Theorem 3 family, the Theorem 2 even-rank DFT
family (k = 2, 3, 4, 5), and the Taylor strong-concavity inequality at 101 grid points for
c = 2/9 (HP ALL PASS).
(3) Adversarial test suite (tests/test unbiased decompositions.py): Runs 18 pytest
-W error tests covering random commuting states (d = 2, 3, 4, 5, 7, 10), random genuinely
non-commuting projector-arbitrary pairs (d = 3, 4, 5, 6, 8), rank-deficient ρ and neardegenerate σ regression cases, a genuinely non-commuting non-projector block-coupled pair
satisfying (4), zero-overlap boundary states, adversarial negative controls (rejection of a
hypothesis-violating non-commuting pair in C2 and a numerical check that 4 cos2 (61◦ ) < 1),
and a 5000-trial random U (3) × U (3) check of (9) and (10).
(4) Pure-Init Lean 4.36.0 (lean/PuseyRudolph/Basic.lean): Formally proves 14 core
algebraic theorems over Nat, Int, and Fin with cleared denominators, compiled using -DwarningAsError=true, with zero Mathlib dependencies, zero sorry, admit, or
native decide occurrences, and audited standard axiom dependencies contained in
{propext, Quot.sound} (no Classical.choice, sorryAx, or compiler-trust axioms).
Universal analytic steps over R and C (spectral theorem, elementary spectral trace bounds,
real-root cubic calculus, and Taylor’s theorem) are proved analytically in Sections 2 through
5 and supplemented by finite-instance and sampled numerical checks in Layers (1) through
(3).

A

Self-Contained Exact Parameters, Witnesses, and Constants

All closed forms in Table 2 are verified symbolically by verify/verify zero float.py
(AST AUDIT=(0,0,0)), and all 10 reported 12-decimal-place values are verified at 60-digit
working precision (50-digit self-consistency checks and exact 12-decimal-place rounding) by
verify/hp check.py (HP ALL PASS).

13


Table 1: Exact correspondence between paper theorems and formal/computational verification
artifacts. All Lean 4.36.0 declarations are pure-Init proofs over Nat/Int/Fin with audited
axioms ⊆ {propext, Quot.sound}.
Paper Result

Lean 4.36.0 Declarations (Nat/Int/Fin)

Exact / High-Precision Python Checks

Theorem 1
(Commuting &
projectorcoupled)

thm1 bipartite convex identity,
thm1 phase orthogonality sq,
thm1 sylvester h4 orth,
thm1 linear forest size bound

verify zero float.py (exact
d = 3, 4, 5 commuting + d = 3
non-commuting projector); pytest
(d ≤ 10 random, rank-deficient,
near-degenerate, block-coupled +
negative control)

Theorem 2
(Even-odd parity
dichotomy)

thm2 odd parity obstruction,
thm2 odd spectral gap,
thm2 trine vs y eigenstates exact

verify zero float.py (r = 3 (3, 4)
witness; r = 4, 6 even minimal
witnesses); hp check.py (k = 2, 3, 4, 5
at 50 digits)

Theorem 3
(Critical angle
θ∗ = π/3)

thm3 z3 bijection injective,
thm3 quadratic root bound,
thm3 critical angle ineq

verify zero float.py (symbolic
family on [0, π/3] + bijection);
hp check.py (50-digit check); pytest
(boundary + θ = 61◦ check)

Theorem 4
(Quantitative
variance & ∆ gap)

thm4 boundary perfect square,
thm4 quartic identity,
thm4 cbrt2 bracket and gap,
thm4 achieved variance 1 162

verify zero float.py (symbolic
frame determinants, 4t-cancellation,
quartic, rational bracket + (3, 3)
witness); hp check.py (all 10 Table 2
values); pytest (5000 random
U (3) × U (3) pairs)

(3)

Explicit (3, 4) unbiased witness for (P1 , P2 ) (Theorem 2(d)).
and q+,+ = q+,− = q−,+ = q−,− = 14 :
√
1
|ψ0 ⟩ = √ (1, 2, 0, 0)T ,
3
!T
r
1
1
3
|ψ2 ⟩ = √ 1, − √ , −
,0
,
2
3
2

1
1
|ψ1 ⟩ = √ 1, − √ ,
3
2

r

1
|ϕ±,α ⟩ = √ (0, 1, ±i, α)T
3

With p0 = p1 = p2 = 13

3
,0
2

!T
,

(α ∈ {+1, −1}).

(3)

(3)

Every pair satisfies |⟨ψl | ϕ±,α ⟩|2 = 29 = Tr(P1 P2 ) (l ∈ {0, 1, 2}), saturating ∆max (P1 , P2 ) =
√
7
3 .

Explicit non-commuting projector-arbitrary witness in
C3 (Theorem 1(b)). √
Take
√
3
1 1
1
1
1 T
1
σ = diag( 2 , 2 , 0) and ρ = 2 |u1 ⟩⟨u1 | + 2 |u2 ⟩⟨u2 | with |u1 ⟩ = ( 2 , 0, 2 ) and |u2 ⟩ = (0, 2 , 23 )T .
Then [ρ, σ] ̸= 0, Tr(ρσ) = 14 , and the exact (2, 2) ensembles |ψ± ⟩ = √12 (|u1 ⟩ ± i|u2 ⟩) (p± = 12 )
and |ϕ± ⟩ = √12 (1, ±1, 0)T (q± = 21 ) satisfy |⟨ψα | ϕβ ⟩|2 = 14 for all α, β ∈ {±}.

References
[1] M. F. Pusey and T. Rudolph, Quantum lost property: A possible operational meaning for the
Hilbert-Schmidt product, Phys. Rev. A 86, 044301 (2012), arXiv:1208.2550.
[2] M. A. Nielsen and I. L. Chuang, Quantum Computation and Quantum Information, 10th
Anniversary Edition, Cambridge University Press, Cambridge (2010).
[3] L. P. Hughston, R. Jozsa, and W. K. Wootters, A complete classification of quantum ensembles
having a given density matrix, Phys. Lett. A 183, 14 (1993).
14


Table 2: Exact closed-form expressions and 12-decimal-place evaluations for the witnesses and
bounds of Theorems 2, 3, and 4.
Quantity

Exact Closed Form
∗

Critical angle θ (Theorem 3)
Quartic minimizer x∗ = m∗ (Theorem 4)
Light-cone trace lower bound on Tr(AB)
Unconditional variance lower bound on
Var(3,3)
Certified rational variance lower bound
62997
)
(21/3 < 50000
Explicit (3, 3) witness variance
(3)
Unconstrained max ∆max (P1 , P2 ) (at
(3, 4))
Unconditional operational gap lower
bound
Unconditional upper bound on
(3)
∆(3,3) (P1 , P2 )
Explicit (3, 3) witness trace distance

∗

12-Decimal-Place Value

π/3 (cos θ = 1/2, Tr = 1/4)
21/3 − 1
8
(2 − 21/3 )
3
2 4
( − 21/3 )
27 3

1.047197551197 rad
0.259921049895
1.973543866947
0.005437946921

11009
2025000

0.005436543210

1
162
√
7
3

0.006172839506
0.881917103688

1
( 4 − 21/3 )
108 3

0.000679743365

√

7
1
− 108
( 34 − 21/3 )
3

√

√
6+ 30
9

0.881237360323
0.880746146426

[4] E. Schrödinger, Probability relations between separated systems, Math. Proc. Cambridge
Philos. Soc. 32, 446 (1936).
[5] R. W. Spekkens, Contextuality for preparations, transformations, and unsharp measurements,
Phys. Rev. A 71, 052108 (2005).

15
