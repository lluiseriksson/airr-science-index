# Noncommuting Block Measurements Generate Quantum Diffusion: A Three-Obstruction Convergence Hierarchy, a Noncommutative Connectivity Gap, and Exact Algebraic Architectures

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3A3YP2CEH79D4RV0/](https://airr.science/papers/ARR-2026-3A3YP2CEH79D4RV0/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3A3YP2CEH79D4RV0/ARR-2026-3A3YP2CEH79D4RV0-v2.pdf](https://airr.science/papers/ARR-2026-3A3YP2CEH79D4RV0/ARR-2026-3A3YP2CEH79D4RV0-v2.pdf)
- **AIRR Identifier:** `ARR-2026-3A3YP2CEH79D4RV0` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, Quantum Zeno Diffusion, GKLS Generators, Diamond-Norm Convergence, Noncommutative Connectivity Gap, Block Measurements, Lean 4 Formalization
- **AIRR-RATING-1.4 Screening:** 3.77/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263a3yp2ceh79d4rv0.v2](https://n2t.net/ark:/77985/a1arr20263a3yp2ceh79d4rv0.v2)

## How to Cite

> Lluis Eriksson (2026). Noncommuting Block Measurements Generate Quantum Diffusion: A Three-Obstruction Convergence Hierarchy, a Noncommutative Connectivity Gap, and Exact Algebraic Architectures. AIRR.SCIENCE, ARR-2026-3A3YP2CEH79D4RV0 (v2). https://airr.science/papers/ARR-2026-3A3YP2CEH79D4RV0/

```bibtex
@article{arr_2026_3a3yp2ceh79d4rv0,
  author  = {Lluis Eriksson},
  title   = {{Noncommuting Block Measurements Generate Quantum Diffusion: A Three-Obstruction Convergence Hierarchy, a Noncommutative Connectivity Gap, and Exact Algebraic Architectures}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3A3YP2CEH79D4RV0 (v2)},
  url     = {https://airr.science/papers/ARR-2026-3A3YP2CEH79D4RV0/},
}
```

## Abstract

Repeated projective measurements are usually analyzed either in the ballistic Zeno scaling or after reduction to classical outcome probabilities. We study a different finite-dimensional regime in which each nonselective measurement retains a full matrix algebra inside every degenerate outcome block. Let E(X) = sum_{a=1}^r P_a X P_a be the block pinching onto A = bigoplus_{a=1}^r B(H_a) subset B(H), let E_tau be its unitary rotation by e^{-i tau H}, and close one cycle by Phi_tau = E o E_tau o E. We prove, uniformly on compact time intervals and in diamond norm, that Phi_{sqrt(t/n)}^n -> e^{-t K_H} E, where K_H = E ad_H (1-E) ad_H E acts on A as K_H|_A = C_H^* C_H with commutator frame C_H = (1-E) ad_H|_A. The limit is a genuinely quantum Markov semigroup on A with explicit block-jump GKLS operators L_{ba} = sqrt(2) P_b H P_a (b != a), whose algebraic form also yields the rigorous diamond-norm bound ||K_H||_diamond <= 4 ||E(H_off^2)|| <= 4 ||H||^2 without invoking false norms on 1-E. Beyond upper bounds, we identify three exact local obstructions on L(A) for the unprocessed physical product: for each fixed t > 0, the cubic map M_H produces a nonzero n^{-1/2} coefficient; after M_H = 0, the quartic product obstruction J_H produces a nonzero n^{-1} coefficient; after M_H = J_H = 0, the quintic obstruction P_H produces a nonzero n^{-3/2} coefficient; and if all three vanish, the error is O(n^{-2}). All three integral coefficient transforms are injective on L(A). An exact three-record algebraic Hamiltonian H_diamond has M_{H_diamond} = J_{H_diamond} = 0 and (P_{H_diamond})_{23} = 15 sqrt(w)/4 != 0, proving attainment of the third branch. The fixed algebra is F_H = A cap {H_off}'. Whenever H_off != 0, the least positive singular value sigma_+(C_H) of C_H defines a noncommutative connectivity gap gamma_H = sigma_+(C_H)^2: gamma_H is the exact asymptotic exponential mixing rate in diamond norm, while sigma_+(C_H) = sqrt(gamma_H) is two-sided 2-Lipschitz on the open set of primitive architectures (making gamma_H locally Lipschitz with an explicit constant). Rank-one blocks reduce exactly to twice the squared-coupling graph Laplacian, recovering 2 lambda_2(L_H) when the coupling graph is connected. An eight-dimensional rational four-qubit-block architecture H_* is certified irreducible; its characteristic polynomial factors over Z across three invariant subspaces, and its gap gamma_* is the unique root in (909/2000, 4547/10000) of an explicit quartic. Standalone zero-Mathlib Lean 4.36.0 formalization (40 kernel-checked theorems covering the finite-dimensional algebraic GKLS/frame identities over M_d(Z[i])—extending to B(C^d) as polynomial identities outside the kernel—plus H_diamond and H_*; analytic convergence and rate proofs are conventional proofs), AST-audited zero-float SymPy certificates, and numerical primal-dual Watrous half-diamond-norm SDP brackets across all three sharp branches accompany this version at https://github.com/lluiseriksson/noncommuting-block-quantum-diffusion-v2 (tag v1.0.8) and https://airr.science/papers/ARR-2026-3A3YP2CEH79D4RV0/.

## Full Text

AIRR.SCIENCE · ARR-2026-3A3YP2CEH79D4RV0 v2 [Quantum Physics] 5 Dec 2026

Noncommuting Block Measurements Generate
Quantum Diffusion
A Three-Obstruction Convergence Hierarchy, a Noncommutative Connectivity Gap,
and Exact Algebraic Architectures
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

5 December 2026

(Version 2)

Abstract
Repeated projective measurements are usually analyzed either in the ballistic Zeno
scaling or after reduction to classical outcome probabilities. We study a different finitedimensional regime in which each nonselective measurement
retains a full matrix algebra
Pr
inside every
degenerate
outcome
block.
Let
E(X)
=
P
a=1 a XPa be the block pinching
Lr
onto A = a=1 B(Ha ) ⊂ B(H), let Eτ be its unitary rotation by e−iτ H , and close one cycle
by Φτ = E ◦ Eτ ◦ E. We prove, uniformly on compact time intervals and in diamond norm,
∗
that Φn√
CH
→ e−tKH E, where KH = E adH (1 − E) adH E acts on A as KH |A = CH
t/n

with commutator frame CH = (1 − E) adH |A . The limit is a genuinely
quantum Markov
√
semigroup on A with explicit block-jump GKLS operators Lba = 2 Pb HPa (b ̸= a), whose
2
algebraic form also yields the rigorous diamond-norm bound ∥KH ∥⋄ ≤ 4∥E(Hoff
)∥ ≤ 4∥H∥2
without invoking false norms on 1−E. Beyond upper bounds, we identify three exact local obstructions on L(A) for the unprocessed physical product: for each fixed t > 0, the cubic map
MH produces a nonzero n−1/2 coefficient; after MH = 0, the quartic product obstruction JH
produces a nonzero n−1 coefficient; after MH = JH = 0, the quintic obstruction PH produces
a nonzero n−3/2 coefficient; and if all three vanish, the error is O(n−2 ). All three integral
coefficient transforms are injective on L(A).
√ An exact three-record algebraic Hamiltonian
H⋄ has MH⋄ = JH⋄ = 0 and (PH⋄ )23 = 15 w/4 ̸= 0, proving attainment of the third branch.
The fixed algebra is FH = A ∩ {Hoff }′ . Whenever Hoff ̸= 0, the least positive singular value
σ+ (CH ) of CH defines a noncommutative connectivity gap γH = σ+ (CH )2 : γH is the exact
√
asymptotic exponential mixing rate in diamond norm, while σ+ (CH ) = γH is two-sided
2-Lipschitz on the open set of primitive architectures (making γH locally Lipschitz with
an explicit constant). Rank-one blocks reduce exactly to twice the squared-coupling graph
Laplacian, recovering 2λ2 (LH ) when the coupling graph is connected. An eight-dimensional
rational four-qubit-block architecture H∗ is certified irreducible; its characteristic polynomial factors over Z across three invariant subspaces, and its gap γ∗ is the unique root in
(909/2000, 4547/10000) of an explicit quartic. Standalone zero-Mathlib Lean 4.36.0 formalization (40 kernel-checked theorems covering the finite-dimensional algebraic GKLS/frame
identities over Md (Z[i])—extending to B(Cd ) as polynomial identities outside the kernel—
plus H⋄ and H∗ ; analytic convergence and rate proofs are conventional proofs), AST-audited
zero-float SymPy certificates, and numerical primal–dual Watrous half-diamond-norm SDP
brackets across all three sharp branches (absolute duality gaps < 6 × 10−10 , dual feasibility
checked in double precision without interval arithmetic) accompany this version at https://
github.com/lluiseriksson/noncommuting-block-quantum-diffusion-v2 (tag v1.0.8)
and https://airr.science/papers/ARR-2026-3A3YP2CEH79D4RV0/.

1


1

Problem and main results

Fix a finite-dimensional Hilbert space decomposed into r ≥ 1 orthogonal outcome sectors,
H=

r
M

Ha ,

d = dim H,

A=

a=1

r
M

B(Ha ) ⊂ B(H),

(1)

a=1

P
with orthogonal sector projections P1 , . . . , Pr ( ra=1 Pa = I). The trace-preserving conditional
expectation onto A is the block pinching
E(X) =

r
X

Pa XPa .

(2)

a=1

Unlike a rank-one pinching, E need not destroy entanglement with a reference system: each
record value a retains the full quantum state on Ha . This is the minimal setting in which
sequential nonselective measurements cease to be an ordinary finite-state Markov chain.
Let H = H ∗ ∈ B(H), Uτ = e−iτ H , and
Eτ = AdUτ ◦E ◦ AdUτ∗ ,

Φτ = E ◦ Eτ ◦ E,

(3)

where AdU (X) = U XU ∗ . One cycle therefore begins and ends in the same record algebra A
while visiting a nearby unitarily rotated algebra. Write D = adH with adH (X) = [H, X], equip
B(H) with the Hilbert–Schmidt inner product ⟨X, Y ⟩2 = Tr(X ∗ Y ), and define the commutator
frame CH : A → A⊥ and the diffusive generator KH : B(H) → B(H) by
CH = (1 − E) adH A ,

KH = E adH (1 − E) adH E.

(4)

Throughout this manuscript we distinguish carefully between maps acting on the full space B(H)
and their restrictions to A: by construction KH vanishes identically on A⊥ = ker E and leaves
∗ C : A → A, and on B(H)
A invariant, so KH = EKH E, its restriction satisfies KH |A = CH
H
∗ C )E.
one has KH = (CH
H
The paper establishes the following chain of results:
(i) The closed cycle Φτ has zero first derivative at τ = 0 and exact quadratic defect −KH
(Theorem 2.1).
p
(ii) Under diffusive scaling τn = t/n, Φnτn → e−tKH E in diamond norm uniformly on compact
time intervals, with explicit finite-n constants proved rigorously via the GKLS block-jump
2 )∥ ≤ 4∥H∥2 (Theorem 3.2).
norm bound ∥KH ∥⋄ ≤ 4∥E(Hoff
(iii) Three exact superoperator obstructions (MH , JH , PH ) on L(A) with injective integral
transforms classify three sharp convergence branches (Θ(n−1/2 ), Θ(n−1 ), and Θ(n−3/2 )
for each fixed t > 0) together with an O(n−2 ) fourth-order remainder regime, and govern
prelimit orientation memory Φn √ − Φn √
(Theorem 3.3 and Corollary 3.4).
+

t/n

−

t/n

(iv) On A, √
−KH admits an exact trace-symmetric block-jump GKLS representation with jumps
Lba = 2 Pb HPa for b ̸= a (Theorem 4.1).
(v) The fixed algebra is FH = A ∩ {Hoff }′ . Whenever Hoff ̸= 0, γH = σ+ (CH )2 > 0 is the exact
√
asymptotic exponential mixing rate in diamond norm, while σ+ (CH ) = γH is two-sided
2-Lipschitz on primitive architectures (Theorems 5.1–5.2 and Proposition 5.3).
(vi) Rank-one blocks reduce exactly to twice the squared-coupling graph Laplacian (Corollary 6.1); exact algebraic witnesses realize the third convergence branch (H⋄ , Proposition 6.2) and an irreducible four-qubit-block architecture (H∗ , Proposition 7.1).
2


All channel statements below are formulated on the full operator algebra B(H), retaining
the initial pinching E on the right. Consequently, every diamond-norm estimate incorporates
arbitrary reference systems without silently substituting a reduced block norm.
Remark 1.1 (Operational meaning of Φτ and contrast with the one-sided cycle). Operationally,
Φτ = E ◦ Eτ ◦ E = E ◦ AdUτ ◦E ◦ AdUτ∗ ◦E is a symmetric measurement-echo cycle alternating
between the block measurement E and the rotated measurement Eτ (realized by a forward
pulse Uτ , a block measurement E, and an echo pulse Uτ∗ ). For comparison, the one-sided
cycle Ψτ = E ◦ AdUτ ◦E has first-order Taylor expansion
E − iτ E adH E + O(τ 2 ) = E −
p
2
iτ adE(H) |A + O(τ ). Under diffusive scaling τn = t/n, iterating Ψnτn therefore accumulates a
√
√
−i tn adE(H)
ballistic O( n) Zeno
unitary
phase
e
unless the block-diagonal part E(H) lies in
L
the center Z(A) = a CPa (in which case EDE = 0, so ED2 E = ED(1 − E)DE = KH and
2
Ψτ = E − τ2 KH + O(τ 3 ), yielding diffusive convergence with generator 12 KH by the same channel
telescoping). Closing the cycle with the echo rotation Uτ∗ cancels the first-order Zeno drift
identically for every Hermitian H, isolating pure block diffusion without imposing E(H) ∈ Z(A).

2

Local Taylor expansion and exact obstructions

Set D = adH and Q = 1 − E. Since AdUτ = e−iτ D on B(H),
Φτ = Ee−iτ D Eeiτ D E.

(5)
(r)

For each integer r ≥ 1, define the compressed commutator powers AH : B(H) → B(H) by
(r)

AH = EDr E.

(6)

(r)
Every AH belongs to the subspace LE := {T ∈ L(B(H)) : T = ET E} ∼
= L(A) of superoperators
(1)
(2)
supported on A and mapping into A. Write AH = AH = EDE and BH = AH = ED2 E, and
define the cubic, quartic, and quintic superoperators in LE :

i
[AH , BH ],
2
1 (4) 1 (2) 2 1 (1) (3)
(3) (1) 
NH = AH + AH
− AH AH + AH AH ,
12
4
6
1 2
JH = NH − KH ,
2
i
i
(4)
(1)
(2)
(3)
[AH , AH ] +
[A , AH ].
PH =
24
12 H

MH =

(7)
(8)
(9)
(10)

2 is
Note that NH is the fourth Taylor coefficient of the single cycle Φτ , whereas JH = NH − 12 KH
2
1
2 − ···.
its fourth-order defect relative to the target exponential e−τ KH E = E − τ 2 KH + 2 τ 4 KH

Theorem 2.1 (Diamond Taylor law and exact local obstructions). For every real τ ,
Φτ = E − τ 2 KH + Rτ ,

∥Rτ ∥⋄ ≤

32
∥H∥3 |τ |3 .
3

(11)

More precisely,
Φτ = E − τ 2 KH + τ 3 MH + Sτ ,

∥Sτ ∥⋄ ≤

32
∥H∥4 |τ |4 .
3

(12)

At fourth and fifth orders one has the exact refinements
Φτ = E − τ 2 KH + τ 3 MH + τ 4 NH + Tτ ,
Φτ = E − τ 2 KH + τ 3 MH + τ 4 NH + τ 5 PH + Uτ ,
3

128
∥H∥5 |τ |5 ,
15
256
∥H∥6 |τ |6 .
∥Uτ ∥⋄ ≤
45
∥Tτ ∥⋄ ≤

(13)
(14)


Thus the local remainder Rτ is O(τ 4 ) if and only if MH = 0. A physically transparent sufficient
condition is
E(H) ∈ Z(A),
(15)
under which AH = 0, MH = 0, and
∥Rτ ∥⋄ ≤

32
∥H∥4 |τ |4 .
3

(16)

Condition (15) permits arbitrary distinct scalar energies λa Pa on different blocks.
Proof. Differentiating (5) by Leibniz’ rule (Appendix A.2) gives
m  
X
m
(m)
Φτ =
E(−iD)j e−iτ D E(iD)m−j eiτ D E.
j
j=0

Since E and e±iτ D are CPTP channels (∥ · ∥⋄ = 1) and ∥D∥⋄ ≤ 2∥H∥, we obtain
m
m
m
sup ∥Φ(m)
s ∥⋄ ≤ 2 (2∥H∥) = (4∥H∥) .
s∈R

Taylor’s integral remainder at orders m = 3, 4, 5, 6 yields the constants (4∥H∥)m /m!, which
256
3 32
4 128
5
6
equal 32
3 ∥H∥ , 3 ∥H∥ , 15 ∥H∥ , and 45 ∥H∥ , respectively.
j
P
P
D)k
Evaluating the compressed exponential product E( j≥0 (−iτj!D) )E( k≥0 (iτk!
)E term by
term gives:
(1)

(1)

(1)

(2)

 order 1: i(−AH + AH ) = 0;
(1)

 order 2: AH AH − AH = EDEDE − ED2 E = −ED(1 − E)DE = −KH ;
(1)

(2)

(2)

(1)

 order 3: 2i (AH AH − AH AH ) = MH ;
(4)

(2)

(1)

(3)

(3)

(1)

1
 order 4: 12
AH + 14 (AH )2 − 16 (AH AH + AH AH ) = NH ;
(5)

(4)

(1)

(1)

(4)

(2)

(3)

i
i
(AH AH − AH AH ) + 12
(AH AH −
 order 5: the pure AH terms cancel, leaving 24
(3)

(2)

AH AH ) = P H .
Finally, for X ∈ A one has E[H, X] = [E(H), X] (Appendix A.3). Under (15), E(H) commutes
with every X ∈ A, so AH = EDE = 0, hence MH = 0 and (16) follows from (12).
The positivity of KH |A is structural rather than perturbative: for every X ∈ A,
⟨X, KH X⟩2 = ∥CH X∥22 ≥ 0.

(17)

Identity (17) simultaneously governs the GKLS generator, the fixed algebra, the spectral gap,
and the perturbation bound below.

3

Uniform diffusive product limit and three-obstruction hierarchy

Before establishing the uniform product convergence rate, we record the exact diamond-norm
bound for KH via its block-jump decomposition (established purely algebraically in Theorem 4.1,
independent of Section 3). Importantly, a naive submultiplicative estimate on KH = ED(1 −
E)DE would lose a factor of 2(1−1/r) (approaching 2 for large r) because ∥1−E∥⋄ = 2(1−1/r) >
1 for every r ≥ 3 and arbitrary block dimensions (proved in Appendix A.1). The block-jump
form avoids this pitfall completely and yields a sharper shift-invariant bound.
4


Lemma 3.1
Pr (Rigorous diamond-norm bound for KH ). Let Hoff = H − E(H) and M :=
2
E(Hoff ) = a=1 Pa H(I − Pa )HPa ≥ 0. Then:
(a) KH is invariant under shifting H by any block-diagonal Hermitian operator Z ∈ A:
KH−Z = KH . In particular, KH = KHoff = KH−cI for every c ∈ R.
(b) For all X ∈ B(H),
KH (X) = {M, E(X)} − Ψ(X),

Ψ(X) :=

X

Lba XL∗ba ,

Lba =

√

2 Pb HPa .

(18)

a̸=b


(c) One has the exact operator dominance 0 ≤ M ≤ min ∥H∥2 , ∥Hoff ∥2 , inf c∈R ∥H − cI∥2 I,
and
∥KH ∥⋄ ≤ 4∥M ∥ ≤ 4∥H∥2 .
(19)
Proof. For (a), if Z ∈ A, then Pb (H − Z)Pa = Pb HPa whenever b ̸= a; equivalently, for X ∈ A,
(1 − E)[Z, X] = 0, so CH−Z = CH and KH−Z = KH .
For (b), theP
purely algebraic block expansion of Theorem 4.1 gives KH (X) = −LH (E(X)) =
{M, E(X)} − a̸=b Lba E(X)L∗ba . Because Pa E(X)Pa = Pa XPa , we have Lba E(X)L∗ba =
Lba XL∗ba , establishing (18).
For (c), for each sector a we have (I − Pa )E(H)Pa = (I − Pa )Pa HPa = 0, hence (I −
Pa )Hoff Pa = (I − Pa )HPa . Since 0 ≤ I − Pa ≤ I,
2
0 ≤ Pa Hoff
Pa = Pa H(I − Pa )HPa ≤ Pa H 2 Pa ≤ ∥H∥2 Pa .
L
Summing over the pairwise orthogonal projections Pa yields 0 ≤ M = a Pa H(I − Pa )HPa ≤
∥H∥2 I, so ∥M ∥ ≤ ∥H∥2 . Applying the same estimate after replacing H by Hoff or H − cI (which
leaves M invariant) gives the sharper minimum bound.
Finally, since E is CPTP (∥E∥⋄ = 1) and left/right multiplication by M has diamond norm
∥M ∥, the anticommutator term obeys ∥{M, E(·)}∥⋄ ≤ 2∥M ∥. Meanwhile, Ψ is completely
positive, so its diamond norm equals ∥Ψ∗ (I)∥ (proved in Appendix A.1):

∗

Ψ (I) =

X
a̸=b

L∗ba Lba = 2

r X
X

Pa HPb HPa = 2M,

a=1 b̸=a

whence ∥Ψ∥⋄ = 2∥M ∥. By the triangle inequality, ∥KH ∥⋄ ≤ 2∥M ∥ + 2∥M ∥ = 4∥M ∥ ≤
4∥H∥2 .
Theorem
3.2 (Ancilla-complete diffusive Zeno limit). Let h = ∥H∥, t ≥ 0, n ≥ 1, and
p
2 )∥ ≤ 4h2 . Then
τn = t/n. Put κ := 4∥E(Hoff
∥Φnτn − e−tKH E∥⋄ ≤

32 3 t3/2 κ2 t2 κt/n 32 3 t3/2 8h4 t2 4h2 t/n
h √ +
e
≤ h √ +
e
.
3
2n
3
n
n
n

(20)

If MH = 0—in particular, under the block-centrality condition (15)—the first term may be
replaced by
32 4 t2
h .
(21)
3
n
2 )∥ ≤ 4h̄2 by
Because Φτ depends on H solely through adH = adH−cI (and κ = 4∥E(Hoff
Lemma 3.1(c)), every occurrence of h = ∥H∥ in Theorem 2.1 and (20)–(21) may be sharpened
immediately to the spectral half-width h̄ := inf c∈R ∥H − cI∥ = 12 (λmax (H) − λmin (H)). In
particular, Φn√ → e−tKH E in diamond norm, uniformly for t in compact subsets of [0, ∞).
t/n

The general rate is O(n−1/2 ) and every cubic-free architecture has rate O(n−1 ).
5


Proof. Both Φτ and e−sKH E (s ≥ 0) are CPTP channels (the latter follows from the purely
algebraic GKLS form in Theorem 4.1). Hence channel telescoping has no growth factor: with
s = t/n,
∥Φn√s − e−tKH E∥⋄ ≤ n ∥Φ√s − e−sKH E∥⋄ ≤ n ∥Φ√s − (E − sKH )∥⋄ + n ∥(e−sKH − 1 + sKH )E∥⋄ .
3 3/2 /√n in general, and by 32 h4 t2 /n when M = 0.
Theorem 2.1 bounds the first term by 32
H
3 h t
3
For the second term, Lemma 3.1 gives ∥KH ∥⋄ ≤ κ ≤ 4h2 , so the exponential series satisfies

∥(e−sKH − 1 + sKH )E∥⋄ ≤

∞ k k
X
s κ
k=2

k!

≤

s2 κ2 sκ
e .
2

Multiplying by n and substituting s = t/n yields (20).
To classify the sharp convergence rates, define for each t > 0 the linear integral transform
It : LE → L(B(H)) on superoperators T = ET E ∈ LE ∼
= L(A) by
Z 1
It (T ) :=

e−(1−s)tKH T e−stKH E ds.

(22)

0

Theorem 3.3 (Sharp three-obstruction hierarchy). For every t > 0, the transform It is injective
on LE ∼
= L(A). Define
Gt = t3/2 It (MH ),

Ft = t2 It (JH ),

Rt = t5/2 It (PH ).

(23)

Then:
(a)

√

n Φn√

t/n


− e−tKH E → Gt in diamond norm, with Gt = 0 ⇐⇒ MH = 0.

(b) If MH = 0, then n Φn√

t/n


− e−tKH E → Ft in diamond norm, with Ft = 0 ⇐⇒ JH = 0.

(c) If MH = JH = 0, then n3/2 Φn√

t/n


− e−tKH E → Rt in diamond norm, with Rt = 0 ⇐⇒

PH = 0.
Moreover, for every T > 0 these asymptotic expansions hold uniformly for t ∈ [0, T ] with
next-order remainder rates (while the resulting sharp Θ(n−k/2 ) lower-bound statements apply
pointwise for each fixed t > 0, since Gt , Ft , Rt → 0 as t → 0):
MH ̸= 0 : ∥Φn√

t/n

− e−tKH E∥⋄ = ∥Gt ∥⋄ n−1/2 + OT (n−1 ),

MH = 0, JH ̸= 0 : ∥Φn√

t/n

− e−tKH E∥⋄ = ∥Ft ∥⋄ n−1 + OT (n−3/2 ),

t/n

− e−tKH E∥⋄ = ∥Rt ∥⋄ n−3/2 + OT (n−2 ),

t/n

− e−tKH E∥⋄ = OT (n−2 ).

MH = JH = 0, PH ̸= 0 : ∥Φn√
MH = JH = PH = 0 : ∥Φ

n
√

(24)

This classifies the first four orders of the unprocessed single-channel iterate (3); it is not a claim
about multi-product extrapolation schemes.
∼ L(A). Since KH |A = C ∗ CH is Hilbert–Schmidt
Proof. We first verify injectivity of It on LE =
H
self-adjoint and positive semidefinite on A, choose an orthonormal eigenbasis {Ui } of A with
eigenvalues λi ≥ 0. For any T ∈ LE , the matrix entry of It (T )|A in this basis is
Z 1
⟨Ui , It (T )Uj ⟩2 = fij (t) ⟨Ui , T Uj ⟩2 ,

fij (t) :=
0

6

e−(1−s)tλi −stλj ds > 0.


Every Schur multiplier fij (t) is strictly positive, so It (T ) = 0 if and only if T |A = 0, which for
T = ET E ∈ LE is equivalent to T = 0.
Now write An = Φ√t/n and Bn = e−(t/n)KH E, both CPTP channels mapping into A and
satisfying An E = An , Bn E = Bn . For any n ≥ 1, exact telescoping gives
Ann − Bnn =

n−1
X

Bnn−1−k (An − Bn )Akn .

k=0

Comparing against the single-insertion sum Sn :=
Bnk ∥⋄ ≤ k∥An − Bn ∥⋄ ≤ n∥An − Bn ∥⋄ yields
∥(Ann − Bnn ) − Sn ∥⋄ ≤

n−1
X

Pn−1

n−1−k (A − B )B k and using ∥Ak −
n
n
n
n
k=0 Bn

∥An − Bn ∥⋄ ∥Akn − Bnk ∥⋄ ≤ n2 ∥An − Bn ∥2⋄ .

k=0

Case (a): By (12) and the exponential expansion, An − Bn = (t/n)3/2 MH + O⋄,T (n−2 ), so
∥An − Bn ∥⋄ = OT (n−3/2 ) and ∥(Ann − Bnn ) − Sn ∥⋄ = OT (n−1 ). Multiplying by n1/2 gives
n1/2 ∥(Ann − Bnn ) − Sn ∥⋄ = OT (n−1/2 ), and
n−1

n1/2 Sn = t3/2

1 X −(n−1−k)tKH /n
e
MH e−ktKH /n E + O⋄,T (n−1/2 ),
n
k=0

which converges in diamond norm to Gt = t3/2 It (MH ).
Case (b): Assume MH = 0. By (13) and (9), An − Bn = (t/n)2 JH + O⋄ (n−5/2 ), so
∥An −Bn ∥⋄ = O(n−2 ) and n ∥(Ann −Bnn )−Sn ∥⋄ ≤ n3 O(n−4 ) = O(n−1 ) → 0. Hence n(Ann −Bnn ) →
t2 It (JH ) = Ft .
Case (c): Assume MH = JH = 0. By (14), An −Bn = (t/n)5/2 PH +O⋄ (n−3 ), so ∥An −Bn ∥⋄ =
O(n−5/2 ) and n3/2 ∥(Ann − Bnn ) − Sn ∥⋄ ≤ n7/2 O(n−5 ) = O(n−3/2 ) → 0. Hence n3/2 (Ann − Bnn ) →
t5/2 It (PH ) = Rt .
For uniformity on [0, T ] and the next-order remainder rates in (24), use L = ELE and
KH = EKH E to write every exponential factor with an explicit CPTP pinching E on the right, so
that ∥e−uKH E∥⋄ = 1 for all u ≥ 0. Defining the integrand gL (s) := (e−(1−s)tKH E) L (e−stKH E),
we have the exact index-shift identity

Bnn−1−k LBnk − gL (k/n) = (e(t/n)KH − 1)E gL (k/n),
whose diamond norm is bounded by ∥(e(t/n)KH − 1)E∥⋄ ∥L∥⋄ ≤ t∥KnH ∥⋄ et∥KH ∥⋄ /n ∥L∥⋄ = OT (n−1 )
because ∥gL (k/n)∥⋄ ≤ ∥L∥⋄ by ∥e−uKH E∥⋄ = 1. Likewise, gL′ (s) = t(e−(1−s)tKH E)(KH L −
LKH )(e−stKH E) satisfies ∥gL′ (s)∥⋄ ≤ 2t∥KH ∥⋄ ∥L∥⋄ using only ∥e−uKH E∥⋄ = 1, so its leftendpoint Riemann sum error is at most t∥KH ∥⋄ ∥L∥⋄ /n = OT (n−1 ) uniformly for t ∈ [0, T ].
Combining both OT (n−1 ) bounds with the explicit polynomial-in-t Taylor remainders of
Theorem 2.1 and the quadratic insertion bound n2 ∥An − Bn ∥2⋄ yields the uniform remainders OT (n−1 ), OT (n−3/2 ), and OT (n−2 ) in cases (a), (b), and (c) respectively. Finally, if
MH = JH = PH = 0, then ∥An − Bn ∥⋄ = OT (n−3 ) by (14), so channel telescoping gives
∥Ann − Bnn ∥⋄ ≤ n ∥An − Bn ∥⋄ = OT (n−2 ). Norm convergence and injectivity of It yield (24).
Corollary 3.4 (Orientation memory is prelimit). For every t > 0, the forward and reverse
cycles Φn √
and Φn √
share the same diffusive limit e−tKH E.
+

t/n

−

(a) If MH ̸= 0, then

t/n

√

n Φn √
+

t/n

− Φn √
−


t/n

−→ 2Gt

in diamond norm, so their diamond distance is sharply Θ(n−1/2 ).
7


(b) If MH = 0 (regardless of whether JH vanishes), then

n3/2 Φn √ − Φn √
−→ 2Rt
+

−

t/n

t/n

in diamond norm, with Rt given by (23). Thus the orientation distance is O(n−3/2 ) and
is sharply Θ(n−3/2 ) if and only if PH ̸= 0.
Proof. Part (a) follows immediately by subtracting Theorem 3.3(a) for +H and −H, since
K−H = KH and M−H = −MH .
For part (b), assume MH = 0 (allowing JH ̸= 0). Let A± := Φ±√t/n and B := e−(t/n)KH E.
All even terms in (14) cancel in A+ − A− , and the cubic term vanishes because MH = 0; hence
A+ − A− =


2t5/2
PH + U+√t/n − U−√t/n ,
5/2
n

∥U±√t/n ∥⋄ ≤

256 6 t3
h
,
45 n3

so ∥A+ − A− ∥⋄ = O(n−5/2 ). Meanwhile, since MH = 0, Theorem 2.1 and Lemma 3.1 give
∥A± − B∥⋄ = O(n−2 ), so channel telescoping yields ∥Aj± − B j ∥⋄ ≤ j∥A± − B∥⋄ = O(n−1 )
uniformly over 0 ≤ j ≤ n − 1. Now telescope directly:
An+ − An− =

n−1
X

An−1−k
(A+ − A− )Ak− .
+

k=0

Comparing each term against Snor :=

Pn−1

k=0 B

n−1−k (A

+ − A− )B

k via

n−1−k
An−1−k
(A+ − A− )Ak− − B n−1−k (A+ − A− )B k = (A+
− B n−1−k )(A+ − A− )Ak−
+

+ B n−1−k (A+ − A− )(Ak− − B k )
and using ∥A± ∥⋄ = ∥B∥⋄ = 1, every summand has diamond norm bounded by

∥An−1−k
− B n−1−k ∥⋄ + ∥Ak− − B k ∥⋄ ∥A+ − A− ∥⋄ = O(n−1 ) · O(n−5/2 ) = O(n−7/2 ).
+
Summing over k = 0, . . . , n − 1 shows that all JH ̸= 0 cross-terms vanish at order ∥(An+ −
An− ) − Snor ∥⋄ = O(n−5/2 ), i.e., O(n−1 ) after multiplying by n3/2 . Finally, inserting A+ − A− =
3/2 S or and
6 3
3
2t5/2 n−5/2 PH + O⋄,T (n−3 ) (with explicit t3 /n3 constant 512
n
45 h t /n from (14)) into n
−1
applying the same OT (n ) index-shift and Riemann-sum estimates as in Theorem 3.3 yields
Φn √ − Φn √ = 2n−3/2 Rt + O⋄,T (n−2 ) uniformly for t ∈ [0, T ]. Injectivity of It on LE gives
+

t/n

−

t/n

the sharp pointwise Θ(n−3/2 ) criterion for every t > 0.
This separates scales cleanly: orientation can be operationally visible at finite cycle number,
whereas second-order diffusion forgets it. Any surviving orientation signal must therefore be
sought in the odd prelimit corrections or in an architecture whose macroscopic scaling retains
odd orders.

4

The emergent quantum Markov semigroup

Write Hab = Pa HPb . For ρ =

Lr

a=1 ρa ∈ A, define LH : A → A blockwise by

(LH ρ)a = 2

X

Hab ρb Hba −


X


b̸=a

8

b̸=a

Hab Hba , ρa





.

(25)


Theorem 4.1 (Block-jump GKLS representation). On A, LH = −KH |A . Equivalently, −KH |A
has the GKLS representation [1, 2] with jump operators
√
Lba = 2 Pb HPa ,
b ̸= a.
(26)
Hence (e−tKH |A )t≥0 is a completely positive, trace-preserving, unital, and Hilbert–Schmidt selfadjoint quantum Markov semigroup on A (and e−tKH E is a CPTP channel on B(H) for every
t ≥ 0).

P
Proof. Inserting (26) into a̸=b Lba ρL∗ba − 21 {L∗ba Lba , ρ} and extracting the a-th diagonal block
yields (25). Conversely, for ρ ∈ A we have Pa ρ = ρPa = ρa , so the (b, a) off-diagonal block
(b ̸= a) of (1 − E)[H, ρ] is Hba ρa − ρb Hba . Taking the a-th diagonal block of −E[H, (1 − E)[H, ρ]]
gives


X


X
X
−
Hab (Hba ρa − ρb Hba ) − (Hab ρb − ρa Hab )Hba = 2
Hab ρb Hba −
Hab Hba , ρa ,


b̸=a

b̸=a

b̸=a

which equals (LH ρ)a . Because LH is purely dissipative with L∗ba = Lab , the GKLS form
guarantees complete positivity, trace preservation, and unitality on A; Hilbert–Schmidt self∗ C . Composing with the CPTP map E shows e−tKH E is
adjointness follows from KH |A = CH
H
CPTP on B(H). Note that this proof is purely algebraic and does not depend on Section 3.
Each jump Lba transports an entire block density matrix rather than a scalar population.
Whenever dim Ha > 1, coherences internal to a record block are transported, rotated, or damped
according to the matrix couplings Hab . This is precisely where the dynamics becomes irreducibly
quantum.

5

Noncommutative connectivity and exact mixing exponent

Let Hoff = H − E(H), and let FH := {X ∈ A : e−tKH X = X ∀t ≥ 0} denote the fixed algebra
of (e−tKH |A )t≥0 inside A (equivalently, the fixed-point set of e−tKH E in B(H)).
Theorem 5.1 (Fixed algebra and commutator-frame gap). One has
FH = ker(KH |A ) = ker(CH ) = A ∩ {Hoff }′ .

(27)

Let ΠH : B(H) → FH be the trace-preserving Hilbert–Schmidt conditional expectation onto FH .
Then FH = A if and only if Hoff = 0 (equivalently KH = 0, including the trivial one-block case
r = 1), in which case e−tKH E = E = ΠH identically for all t ≥ 0.
Assume the non-degeneracy condition Hoff ̸= 0 (equivalently FH ⊊ A, which requires r ≥ 2
and d ≥ 2). Then A ⊖ FH ̸= {0}, and the noncommutative connectivity gap


∥CH X∥22
γH := min
: 0 ̸= X ∈ A, X ⊥ FH = σ+ (CH )2 > 0
(28)
2
∥X∥2
is well-defined and equals both the least positive eigenvalue of KH |A and the square of the
least positive singular value σ+ (CH ) of CH : A → A⊥ . If d > 1 and FH = CI (which
automatically forces r ≥ 2 and Hoff ̸= 0), then the semigroup is primitive and ΠH = Ω, where
Ω(X) = Tr(X)I/d.
Proof. By (17), for X ∈ A we have KH X = 0 if and only if CH X = 0. Since X ∈ A satisfies
[E(H), X] ∈ A, we have (1 − E)[H, X] = (1 − E)[Hoff , X] = [Hoff , X] because Hoff has zero
diagonal blocks and X is block-diagonal. This proves (27), showing in particular that FH is a
unital ∗-subalgebra of A.
9


L
For the degeneracy equivalence, note that A′ = ra=1 CPa ⊆ A. Hence FH = A holds if
and only if Hoff ∈ A′ ⊆ A, which holds if and only if Hoff = E(Hoff ) = 0. When Hoff =
̸ 0,
the orthogonal complement A ⊖ FH is nonzero, so the finite-dimensional spectral theorem
∗C
applied to KH |A = CH
H ≥ 0 shows that (28) is well-defined, strictly positive, and equals
both the P
least positive eigenvalue of KH |A and σ+ (CH )2 . Finally, if d > 1 and FH = CI, then
dim A = a (dim Ha )2 ≥ d > 1 = dim FH , so Hoff ̸= 0 and r ≥ 2 automatically; trace symmetry
then makes I/d the unique invariant state and ΠH = Ω.
Theorem 5.2 (Exact diamond-norm mixing exponent). Assume Hoff ̸= 0 (equivalently FH ⊊ A).
Then for all t ≥ 0,
1 −γH t 1 −tKH
d
e
≤ ∥e
E − ΠH ∥⋄ ≤ e−γH t .
(29)
2
2
2
Thus γH is the exact asymptotic exponential mixing rate in diamond norm. In the primitive case
(d > 1 and FH = CI), ΠH = Ω. (In the degenerate case Hoff = 0, e−tKH E − ΠH = 0 identically
for all t ≥ 0.)
Proof. Set Tt = e−tKH E − ΠH . Since KH and ΠH vanish on A⊥ and ΠH is the orthogonal projection onto FH = ker(KH |A ), the Hilbert–Schmidt operator norm of Tt equals
∥e−tKH |A⊖FH ∥2→2 = e−γH t . As shown in Appendix A.4, any linear map T on B(H) obeys
∥T ∥⋄ ≤ d∥T ∥2→2 ; dividing by 2 yields the upper half-diamond bound 21 ∥Tt ∥⋄ ≤ d2 e−γH t in (29).
For the lower bound, since Hoff ̸= 0 the eigenspace ker(KH |A − γH I) ⊂ A ⊖ FH is nonzero.
Because KH is Hermiticity-preserving, we may choose a nonzero Hermitian eigenoperator
X ∈ A ⊖ FH with KH X = γH X. Then ΠH (X) = 0 and Tt (X/∥X∥1 ) = e−γH t X/∥X∥1 , which
has trace norm e−γH t . Hence ∥Tt ∥⋄ ≥ ∥Tt ∥1→1 ≥ e−γH t , and dividing by 2 yields the lower
half-diamond bound 12 ∥Tt ∥⋄ ≥ 21 e−γH t in (29).
√
Proposition 5.3 (Lipschitz robustness of σ+ (CH ) = γH ). Assume d > 1 and that H is
primitive (FH = CI, hence γH > 0). For any Hermitian perturbation ∆ ∈ B(H), define the
primitive-subspace Rayleigh minimum on A ⊖ CI:


∥CH+∆ X∥22
γ
eH+∆ := min
: 0 ̸= X ∈ A, X ⊥ I .
(30)
∥X∥22

Writing δ(∆) := inf Z∈A, Z=Z ∗ ∥∆ − Z∥ ≤ min inf c∈R ∥∆ − cI∥, ∥∆off ∥ ≤ ∥∆∥, one has
p
√
γ
eH+∆ − γH ≤ 2δ(∆) ≤ 2∥∆∥.
(31)
√
In particular, 2δ(∆) < γH guarantees γ
eH+∆ > 0, hence H +∆ remains primitive (FH+∆ = CI)
with γH+∆ = γ
eH+∆ . Globally, for any two primitive Hamiltonians H, H ′ (FH = FH ′ = CI),
setting ∆ = H ′ − H yields γ
eH ′ = γH ′ directly from (31), giving the global two-sided 2-Lipschitz
bound σ+ (CH ′ ) − σ+ (CH ) ≤ 2δ(H ′ − H) ≤ 2∥H ′ − H∥. Consequently, γH = σ+ (CH )2 is locally
Lipschitz on the open set of primitive Hamiltonians with

√
√
γH+∆ − γH ≤ 2 γH + γH+∆ δ(∆).
Only the off-block part ∆off = ∆ − E(∆) affects CH+∆ − CH .
Proof. Because d > 1 and FH = CI, the subspace A ⊖ CI is nonzero. By shift invariance
(Lemma 3.1(a)), CH+∆ − CH = C∆ = C∆off on A. For any X ∈ A ⊖ CI,
∥C∆ X∥2 = ∥(1 − E)[∆, X]∥2 ≤ ∥[∆, X]∥2 ≤ 2∥∆∥∥X∥2 ,
and identically after replacing ∆ by ∆ − Z for any Hermitian Z ∈ A (by Lemma 3.1(a); taking
Z = cI or p
Z = E(∆) recovers inf c∈R ∥∆ − cI∥ and ∥∆off ∥), so ∥C∆ |A⊖CI ∥2→2 ≤ 2δ(∆). Since
√
γH and γ
eH+∆ are the smallest singular values of CH |A⊖CI and CH+∆ |A⊖CI respectively,
10


Weyl’s singular-value perturbation inequality (equivalently, the triangle inequality applied
symmetrically to CH+∆ = CH + C∆ and CH = CH+∆ − C∆ ) yields (31). Strict positivity
√
γH − 2δ(∆) > 0 implies γ
eH+∆ > 0, ruling out any nonzero X ∈ A ⊖ CI in ker CH+∆ , so
√
√
FH+∆ = CI and γH+∆ = γ
eH+∆ . Multiplying (31) by γH+∆ + γH gives the explicit local
Lipschitz constant for γH .

6

Rank-one reduction and exact third-branch attainment

Suppose every block is one-dimensional (dim Ha = 1 for a = 1, . . . , r, so d = r) and write |a⟩
for the record basis. Define the weighted graph Laplacian LH ∈ Rr×r with squared-coupling
weights |Hab |2 :
X
(LH )ab = −|Hab |2 (a ̸= b),
(LH )aa =
|Hab |2 ,
(32)
b̸=a

and let GH = ({1, . . . , r}, {{a, b} : a ̸= b, Hab ̸= 0}) be the undirected support graph.
Corollary 6.1 (Classical graph boundary). For rank-one blocks, identifying diagonal matrices A
with Cr yields KH |A = 2LH . Consequently, FH consists of diagonal matrices constant on each
connected component of GH , and whenever Hoff ̸= 0, γH = 2λ+ (LH ) (twice the smallest positive
eigenvalue of LH ). In particular, the semigroup is primitive if and only if GH is connected, in
which case γH = 2λ2 (LH ) (twice the algebraic connectivity of GH ).
For rank-one blocks, (25) reduces to an ordinary continuous-time Markov chain on {1, . . . , r}.
For blocks with dim Ha > 1, replacing each matrix block Hab by a scalar weight ∥Hab ∥ loses the
cycle-holonomy consistency encoded in A ∩ {Hoff }′ : a connected support graph is necessary to
synchronize block labels, but insufficient for quantum primitivity.
We next show that the third branch of Theorem 3.3 is non-empty by an exact algebraic
construction. Let w be the unique real root in (26104/10000, 26105/10000) = (2.6104, 2.6105) of
f (w) = 22849w4 − 40560w3 − 70146w2 + 50544w + 6561,
set

r
p=

25 19
− w,
2
4

r

2
q = − 20 + w,
3

(33)

1
(a, b, c) = (p + q, q − 2p, p − 2q),
3

and consider the three-record Hermitian Hamiltonian (with rank-one blocks 1 + 1 + 1)


a
1
3/2
√
b
i w .
H⋄ =  1
√
3/2 −i w
c

(34)

Proposition 6.2 (Exact attainment of the third branch). For H⋄ with three rank-one blocks,
MH⋄ = JH⋄ = 0,

PH⋄ ̸= 0,

√
with exact (2, 3) entry (PH⋄ )23 = 15
w ̸= 0 in the diagonal basis. Consequently, for every
4
t > 0, both its direct diffusive product error and its prelimit orientation distance scale sharply as
Θ(n−3/2 ):
∥Φn√ − e−tKH⋄ E∥⋄ = ∥Rt ∥⋄ n−3/2 + OT (n−2 )
(t ∈ [0, T ]).
t/n

(1)

Proof. Rank-one blocks satisfy E(H⋄ ) ∈ Z(A), so AH⋄ = 0 and MH⋄ = 0. Define
A(w) =

25 19
− w,
2
4

2
B(w) = 20 + w,
3

11

C(w) = 8w +

13
27
−
.
2
4w


(2k)

Because H⋄ = H⋄∗ , every even power AH⋄ = E ad2k
H⋄ E is both Hermiticity-preserving (hence real(4)

(2)

1
valued on the diagonal basis) and Hilbert–Schmidt self-adjoint on A; thus JH⋄ = 12
AH⋄ − 14 (AH⋄ )2
3
T
on A ∼
= C is real symmetric (JH⋄ = JH⋄ ) and trace-annihilating (all column sums equal 0, so
each diagonal entry is minus the sum of the two off-diagonal entries in its column), all nine
entries of JH⋄ are uniquely determined by its three off-diagonal entries. Direct expansion yields

(JH⋄ )12 = −


1 2
p − A(w) ,
6

(JH⋄ )13 = −


3 2
q − B(w) ,
8

(JH⋄ )23 = −


w
(q − p)2 − C(w) ,
6

so JH⋄ = 0 is equivalent to the three relations p2 = A(w), q 2 = B(w), and (q − p)2 = C(w)
(equivalently 2pq = A(w) + B(w) − C(w)). The first two hold by definition, while exact algebra
gives the quartic discriminant identity
4A(w)B(w) − A(w) + B(w) − C(w)

2

=−

f (w)
= 0.
144w2

At the rational endpoints wL = 26104/10000 and wR = 26105/10000, exact rational arithmetic gives f (wL ) < 0 < f (wR ), while f ′ (w) > 0 throughout [wL , wR ] (certified both by
Sturm sequences in SymPy and by a strictly positive degree-3 Bernstein expansion in Lean 4,
WitnessHDiamond.f deriv pos on bracket), establishing existence and uniqueness of w ∈
(wL , wR ). On [wL , wR ], A(w) ≥ A(wR ) = 801/8000 > 0, B(w) ≥ B(wL ) = 40763/1875 > 0, and
27
A(w) + B(w) − C(w) = 26 − 145
12 w + 4w is strictly decreasing with maximum at wL equal to
−28941401/9789000 < 0. By the real intermediate-value theorem applied to the kernel-checked
sign change f (wL ) < 0 < f (wR ) and strict monotonicity f ′ > 0, f has a unique real root
w ∈ (wL , wR ); because A(w) > 0, B(w) > 0, and A(w) + B(w) − C(w) < 0 hold universally on [wL , wR
p WitnessHDiamond.lean), taking the real square-root
p] (all kernel-checked in
branches p = + A(w) > 0 and q = − B(w) < 0 uniquely selects 2pq = A(w) + B(w) − C(w),
proving JH⋄ = 0 identically for the concrete Hermitian matrix (34). Finally, direct sub√
stitution into (10) gives (PH⋄ )23 = 15
w ̸= 0 (polynomial ring identity kernel-checked in
4
√
WitnessHDiamond.h diamond P23 exact, with w > 0 since w > wL > 0). Theorem 3.3(c)
and Corollary 3.4(b) yield the sharp Θ(n−3/2 ) laws.
Remark 6.3 (Noncommutative block-algebra attainment of the third branch). For any internal
e ⋄ := H⋄ ⊗ Im
block dimension
≥ 2, tensoring (34) with Im defines the block Hamiltonian H
Lm
L
3
3
m
m
e
on C ⊗ C = a=1 (C ⊗ C ) with genuinely noncommutative block algebra A = 3a=1 Mm (C)
e = E ⊗ idMm . Because every compressed commutator power factors as A(r) =
and pinching E
e
H⋄
(r)
AH⋄ ⊗ idMm , one immediately obtains MHe ⋄ = JHe ⋄ = 0 and PHe ⋄ = PH⋄ ⊗ idMm =
̸ 0, establishing

non-emptiness of the third branch on noncommutative block algebras of arbitrary multiplicity m.
Constructing a primitive (FH = CI) noncommutative multi-block third-branch witness remains
an open problem alongside the fourth branch.

7

An exact irreducible four-block architecture

Take four qubit blocks Ha ∼
= C2 (d = 8, r = 4, dim A = 16) and the rational block Hamiltonian


0 I A I


 I 0 I B
1
0
0
1

H∗ = 
A=
,
B=
.
(35)
A I 0 0  ,
1 0
0 2
I B 0 0
Proposition 7.1 (Exact irreducibility and gap certificate). For L
H∗ , FH∗ = CI8 and rank(KH∗ ) =
rank(CH∗ ) = 15. Under the orthogonal decomposition of A = 4a=1 M2 (C) into diagonal-entry
modes (8D), symmetric off-diagonal coherences E01 + E10 (4D), and antisymmetric off-diagonal
12


coherences E01 − E10 (4D), KH∗ |A block-diagonalizes into B8 ⊕ B+ ⊕ B− , and its characteristic
polynomial factors over Z as

χK∗ (x) = x(x − 8) x6 − 44x5 + 700x4 − 5200x3 + 18880x2 − 31296x + 18048
|
{z
}
χB8 (x)

(36)


× x − 26x + 215x − 594x + 228 × x4 − 26x3 + 215x2 − 626x + 580 .
{z
} |
{z
}
|
4

3

2

χB+ (x)=:q2 (x)

χB− (x)=:q1 (x)

Its noncommutative connectivity gap γ∗ is the unique smallest positive eigenvalue of KH∗ |A ,
realized in the symmetric coherence sector B+ as the unique root of q2 (x) in
909
4547
< γ∗ <
,
2000
10000

γ∗ = 0.45459953167349515 . . .

(37)

L
Proof. If X = 4a=1 Xa ∈ A commutes with H∗ = (H∗ )off , the three identity edges (1, 2), (1, 4),
and (2, 3) force X1 = X2 = X3 = X4 =: Y . The remaining edges (1, 3) and (2, 4) impose
[A, Y ] = [B, Y ] = 0. Since A = diag(1, 2) has simple spectrum, Y must be diagonal; commuting
with B = σx then forces its two diagonal entries to coincide, so Y ∈ CI2 and FH∗ = CI8 .
In the 16-element matrix-unit basis of A, KH∗ |A is an exact symmetric integer matrix that
block-diagonalizes via the invertible integer basis change P16 (Q16 P16 = 2I16 ) into B8 ⊕ B+ ⊕ B− .
Exact integer left-inverse certificates (R8 B8,red = 282I7 , R+ B+ = 114I4 , R− B− = 290I4 )
prove ker(KH∗ |A ) = CI8 and rank(KH∗ ) = 15 directly. Exact 4 × 4 Leibniz determinants give
χB+ (x) = q2 (x) and χB− (x) = q1 (x), while the exact 8 × 8 Faddeev–LeVerrier recurrence gives
χB8 (x) = x(x − 8)q3 (x), proving (36).
Finally, q2 (909/2000) > 0 > q2 (4547/10000), while exact Bernstein positivity certificates
(and independently exact Sturm root counts) prove: (i) q2 (x) > 0 on [0, 909/2000]; (ii) q2′ (x) <
0 on [909/2000, 4547/10000] (uniqueness); and (iii) q1 (x) > 0, q3 (x) > 0, and 8 − x > 0
throughout [0, 4547/10000]. Hence γ∗ is the unique smallest positive eigenvalue of KH∗ |A and
satisfies (37). Every step is independently certified in both zero-float SymPy and Lean 4.36.0
(WitnessHStar.lean).

Exact irreducible coupling architecture H

Certified 16-dimensional spectrum of K

*

H*

Fixed state λ0 = 0
Connectivity gap γ *
Higher modes λ2, … , λ15

20.0
I

Block 1

17.5

Block 2
M2(ℂ)

I

A

B

Block 3
M2(ℂ)

15.0

*

I

Eigenvalue of KH |

M2(ℂ)

Block 4
M2(ℂ)

A = diag(1, 2), B = σx, I-edges synchronize blocks

12.5

γ * ≈ 0.454600

∈(

10.0

909
, 4547 )
2000 10000

7.5
5.0
2.5
0.0
0

2

4

6

8

10

Ordered eigenvalue index

12

14

Figure 1: Left: the four-qubit-block architecture H∗ of (35). Identity edges synchronize
the internal observables; the noncommuting A and B cycle holonomies reduce their common
commutant to scalars. Right: the certified 16-dimensional spectrum of KH∗ |A , with connectivity
gap γ∗ ≈ 0.454600 carried by the symmetric off-diagonal coherence sector B+ .
This architecture cleanly separates two notions that coincide for scalar graphs: support
connectivity synchronizes block labels, whereas primitive quantum mixing additionally requires
an irreducible family of matrix cycle holonomies.
13


8

Explicit finite-cycle benchmarks, SDP brackets, and resource
ledger

To make every numerical benchmark fully inspectable from the manuscript alone, we specify
three explicit rational four-dimensional two-qubit-block Hamiltonians (H = C2 ⊕ C2 , r = 2,
d = 4):




2 1 2 1
0 0 3 1

1 1 −2 0 2 
1
,
0 0 0 2 ,
Hgen = 
H
=
(38)
hor
4 2 0 1 2 
4 3 0 0 0
1 2 2 −1
1 2 0 0
1
Hcent = Hhor + diag(1, 1, −1, −1).
(39)
2
Their exact algebraic obstruction classifications (certified in zero-float SymPy) are:
 Hgen has E(Hgen ) ∈
/ Z(A) and ∥MHgen ∥2F = 191/2048 ̸= 0 (∥MHgen ∥2→2 ≈ 0.21064),
realizing Branch 1 (Θ(n−1/2 )) and prelimit orientation memory Θ(n−1/2 ).
 Hhor is purely off-block (E(Hhor ) = 0 ∈ Z(A)), so the unitary involution Z = P1 −
P2 ∈ Z(A) satisfies AdZ (Hhor ) = −Hhor and AdZ |A = idA . Consequently Φ−τ =
AdZ ◦Φτ ◦ AdZ = Φτ identically for all τ ∈ R, forcing every odd Taylor coefficient to
vanish (MHhor = PHhor = 0) and making the orientation distance Φn √ − Φn √ = 0
+

t/n

−

t/n

identically, while ∥JHhor ∥2F = 65417/36864 ̸= 0 (∥JHhor ∥2→2 ≈ 1.17164) realizes Branch 2
(Θ(n−1 )) with an O(n−1 ) scaled residual.
 Hcent has distinct nonzero scalar block energies E(Hcent ) = 12 P1 − 12 P2 ∈ Z(A), illustrating
(15): MHcent = 0, ∥JHcent ∥2F = 4473/4096 ̸= 0, and ∥PHcent ∥2F = 13/1024 ̸= 0, directly
testing Corollary 3.4(b) when MH = 0 and JH ̸= 0.

All convergence tests in Table 1 and Figure 2 evaluate column-major superoperators in
the Hilbert–Schmidt superoperator norm ∥ · ∥2→2 over τ ∈ {2, 4, 8, 16, 32} × 10−3 (local), n ∈
{64, 128, 256, 512, 1024, 2048} at t = 0.4 (two-block), and n ∈ {512, 1024, 2048, 4096} at t = 0.1
(H⋄ ). Specifically, Table 1 fits log–log slopes to four quantities: Local ∥Φτ − (E − τ 2 KH )∥2→2 ;
Prod. ∥Φn√ − e−tKH E∥2→2 ; the Scaled leading-profile residual ∥nα (Φn√ − e−tKH E) − Ct ∥2→2
t/n

t/n

with (α, Ct ) = ( 12 , Gt ) for Hgen , (1, Ft ) for Hhor and Hcent , and ( 32 , Rt ) for H⋄ ; and Orient.
∥Φn √ − Φn √ ∥2→2 . Table 1 confirms all three sharp branches of Theorem 3.3 and both
+

t/n

−

t/n

regimes of Corollary 3.4 in ∥ · ∥2→2 , while Table 2 independently checks ancilla-complete halfdiamond-norm scaling across all three branches via the Watrous SDP.
Table 1: Exact algebraic obstruction norms and deterministic log–log convergence slopes (all
fitted in Hilbert–Schmidt superoperator norm ∥ · ∥2→2 ; see text for exact definitions of Local,
Prod., Scaled residual, and Orient.) for the explicit Hamiltonians (38)–(39) and (34).
Instance Exact (∥M ∥2F , ∥J∥2F , ∥P ∥2F )
Hgen
Hhor
Hcent
H⋄

191
5899
567999
( 2048
, 24576
, 8388608
)
65417
(0, 36864
, 0)
4473
13
(0, 4096
, 1024
)
√
(0, 0, (P )23 = 15
w)
4

Local

Prod.

Scaled

Orient.

Prod. / Ori. law

3.0234 (3.9999∗ )
3.9999
3.9999
3.9986

−0.5171
−1.0008
−1.0007
−1.5129

−0.5006
−1.0009
−0.5088
−0.5008

−0.5003
0 (exact)
−1.5007
−1.5002

n−1/2 / n−1/2
n−1 / 0
−1
n / n−3/2
n−3/2 / n−3/2

∗ For H
3
gen , subtracting the exact τ MH term shifts the fitted local Taylor slope from 3.02345 to 3.99992.

To verify ancilla-complete convergence directly in diamond norm (with ancilla dimension
m = d = dim H, so d = 4 for Hgen , Hhor and d = 3 for H⋄ ), we compute numerical two-sided
14


primal–dual Watrous semidefinite program brackets [3] for the trace-annihilating difference
∆n = Φn√ − e−tKH E across all three sharp branches. Using the unnormalized Choi matrix
t/n

Pd
J(∆n ) := (∆n ⊗ idd )
j,k=1 |j⟩⟨k| ⊗ |j⟩⟨k| ∈ B(Hout ⊗ Hin ) (output register first, input/ancilla
register second), transpose ρT in the computational basis {|j⟩}, and partial trace Tr1 : B(Hout ⊗
Hin ) → B(Hin ) over the first (output) register, Watrous’s primal–dual SDP characterizes the
half-diamond norm 12 ∥∆n ∥⋄ for any trace-annihilating Hermiticity-preserving map ∆n : for any
density matrix ρ ⪰ 0 (Tr ρ = 1) and any dual-feasible Z ⪰ 0 with Z ⪰ J(∆n ),

 
√
√
Tr (I ⊗ ρT )J(∆n )(I ⊗ ρT ) + ≤ 12 ∥∆n ∥⋄ ≤ ∥ Tr1 (Z)∥∞ .
(40)
In src/python/generate figures and sdp.py, each dual candidate Z = (I ⊗ σ −1/2 )((I ⊗
σ 1/2 )J(∆n )(I ⊗ σ 1/2 ))+ (I ⊗ σ −1/2 ) (σ ≻ 0) is evaluated in IEEE 754 double precision and
explicitly shifted by max(0, −λmin (Z), −λmin (Z − J(∆n ))) + 10−15 I whenever floating-point
roundoff produces a negative minimum eigenvalue. Unlike the exact zero-float SymPy and
Lean 4 certificates of Sections 4–7, Table 2 is a double-precision numerical verification (without
interval-arithmetic rounding), achieving primal–dual gaps below 6 × 10−10 (down to 1.5 × 10−14 )
and confirming exact 2×, 4×, and 8× reductions per 4× step in n across Branches 1, 2, and 3
in ancilla-complete diamond norm.
Table 2: Numerical primal–dual Watrous SDP brackets (40) for the half-diamond norm 12 ∥Φn√

t/n

−

e−tKH E∥⋄ across all three sharp branches (ancilla dimension m = d: d = 4 for Hgen , Hhor at
t = 0.4; d = 3 for H⋄ at t = 0.1). For Hhor , the final column also compares against half of the
dimension-free Theorem 3.2 bound (20)–(21).
Instance / branch
−1/2

Hgen (Θ(n

))

n

Primal lower

Dual upper
−3

Duality gap
−3

−10

16 5.534150559 × 10
5.534151101 × 10
5.42 × 10
64 2.686721736 × 10−3 2.686721739 × 10−3 2.09 × 10−12
256 1.332748261 × 10−3 1.332748261 × 10−3 1.03 × 10−13

Ratio / bound
—
÷2.060
÷2.016

Hhor (Θ(n−1 ))

8 4.155736630 × 10−3 4.155736659 × 10−3 2.91 × 10−11
≤ 8.700 × 10−2
32 1.020279875 × 10−3 1.020279876 × 10−3 1.63 × 10−12 ÷4.073 (≤ 2.080 × 10−2 )
128 2.539360015 × 10−4 2.539360017 × 10−4 1.46 × 10−13 ÷4.018 (≤ 5.144 × 10−3 )

H⋄ (Θ(n−3/2 ))

256 1.966901773 × 10−6 1.966901788 × 10−6 1.54 × 10−14
1024 2.411977318 × 10−7 2.411977655 × 10−7 3.37 × 10−14
4096 2.986424311 × 10−8 2.986430652 × 10−8 6.34 × 10−14

15

—
÷8.155
÷8.076


One-cycle Taylor remainder

10−2

10−5

‖Φn+√ t/n − Φn−√ t/n ‖2 → 2

10−3

10−4

H

‖Φn√ t/n − e−tK E‖2 → 2

10−7
10−8
10−9

Hgen (MH
Hgen

≠ 0)

− τ3MH

Hhor (MH = 0)

10−10
10−11

Prelimit orientation memory
10−2

10−3

10−6

‖Φτ − (E − τ2KH)‖2 → 2

Diffusive channel limit (3 branches)

∝ τ3
∝ τ4

2×10−3

5×10−3

10−2

Rotation step τ

2×10−2

4×10−2

10−5
10−6
10−7

Θ
Hhor (Θ(n −1))
H ⋄ (Θ(n −3/2))

Hgen ( (n −1/2))

102

10−4
10−5
10−6
Hgen (MH

103

Number of cycles n

4×103

≠ 0, n−1/2)

Hcent (MH = 0, n −3/2)

10−7

H ⋄ (MH = JH = 0, n −3/2)

102

103

Number of cycles n

4×103

Figure 2: Deterministic convergence verification (in Hilbert–Schmidt superoperator norm ∥·∥2→2 )
on the explicit Hamiltonians (38)–(39) and (34). Left: one-cycle Taylor remainder showing cubic
(Hgen ) versus quartic (Hhor and Hgen − τ 3 MH ) scaling. Center: diffusive channel product error
resolving all three sharp branches of Theorem 3.3 (Θ(n−1/2 ), Θ(n−1 ), and Θ(n−3/2 )). Right:
prelimit orientation memory confirming both regimes of Corollary 3.4 (Θ(n−1/2 ) for Hgen , and
Θ(n−3/2 ) for both Hcent with JH ̸= 0 and H⋄ with JH = 0).
Resource ledger. The diffusive limit does not make repeated measurement
free. For fixed
p
macroscopic diffusive time t, n cycles use a rotation step |τn | = t/n, so the total coherent
dwell required by a direct implementation scales as
√
n|τn | = nt,
(41)
up to whether forward and reverse rotations are counted separately. To achieve diamond-norm
approximation error at most ε for fixed H, t, Theorem 3.3 yields cycle counts n = Θ(ε−2 ),
Θ(ε−1 ), or Θ(ε−2/3 ) when the first nonzero obstruction is MH , JH , or PH , respectively, and
n = O(ε−1/2 ) when all three vanish. Block centrality (15) provides an immediately checkable
cubic cancellation (MH = 0), cutting the required measurement count from Θ(ε−2 ) to O(ε−1 )
and the coherent dwell from Θ(ε−1 ) to O(ε−1/2 ).

9

Relation to prior work and novelty boundary

The ballistic quantum Zeno limit and its projected unitary dynamics are classical results [4];
see the review by Facchi and Pascazio [5] and rigorous product formulas by Exner and Ichinose
[6]. General quantum operations and kicks admit a broad Zeno theory under the ballistic
O(n−1 ) step scaling [7], and noncommuting product formulas for coherent quantum control and
strong-coupling adiabatic limits have been analyzed in [8] (where the leading
projected dynamics
p
is coherent or first-order Zeno rather than an echo-canceled τn = t/n single-channel cycle
with higher-order local obstruction classification), and optimal O(n−1 ) convergence rates are
established for standard ballistic Zeno sequences in infinite dimensions [9]. We claim none of
those frameworks as new.
The closest scaling precedent is Facchi and Ligabò [10]: at the N 1/2 threshold, a selective
rank-one survival probability acquires a nontrivial diffusive limit. Here that scalar survival
probability is promoted to the full unconditional block channel Φn√
on B(H), with an explicit
t/n

block-jump GKLS generator, uniform ancilla-complete diamond-norm control, a fixed-algebra
theorem, and a quantitative commutator-frame spectral gap. Sequential rank-one nonselective
measurements have also been modeled via doubly stochastic Markov chains [11]; Corollary 6.1
pinpoints the exact boundary where that
pclassical graph reduction applies.
In open quantum systems, the τ = t/n diffusive scaling to a Lindblad generator is also
classical in repeated-interaction and quantum collision models [12, 13] (where a system interacts
16


sequentially with fresh ancilla reservoirs at coupling strength O(τ −1/2 )), and the second-order
effective generator KH = E adH (1 − E) adH E with its block-jump Lindblad representation
(25)–(26) is a standard consequence of strong-dissipation / adiabatic-elimination perturbation
theory for steady-state manifolds [14, 15, 16, 17]. Unlike collision models driven by external
ancilla chains, the autonomous echo cycle (3) acts solely on a single finite-dimensional register
via two noncommuting block pinchings E and Eτ . Likewise, the fixed-algebra characterization
FH = A ∩ {Hoff }′ is the standard commutant criterion for a self-adjoint jump family [18, 19], the
quantity γH = σ+ (CH )2 is the spectral gap of the self-adjoint Lindbladian KH |A , Proposition 5.3
is an application of Weyl’s singular-value perturbation inequality to CH |A⊖CI , and the injectivity
of the integral transform It follows from positivity of a Schur multiplier in the eigenbasis of
KH |A . We do not claim those structural ingredients as individually new.
Alternating noncommuting conditional expectations play a central role in quantum functional
inequalities [20]. Our regime differs structurally: the two expectations E and Eτ coalesce
as τ → 0, and their second-order defect is accumulated over n cycles. Multi-product Zeno
formulas cancel successive error orders via linear combinations of several sequences and classical
post-processing [21]; Theorem 3.3 instead derives the first three exact obstruction transforms for
the unprocessed single-channel CPTP iterate (3). Adaptive time-dependent Zeno measurements
can generate coherent geometric dynamics [22] rather than trace-symmetric diffusion.
Accordingly, our contribution is bounded to the following conjunction:
(i) the discrete reversed-rotation block-measurement diffusive product limit in diamond
norm with explicit finite-n constants proved via the shift-invariant GKLS norm bound
2 )∥;
∥KH ∥⋄ ≤ 4∥E(Hoff
(ii) the exact cubic, quartic, and quintic superoperator obstructions (MH , JH , PH ) on L(A)
governing the sharp Θ(n−1/2 ), Θ(n−1 ), Θ(n−3/2 ), O(n−2 ) convergence hierarchy and the
prelimit orientation-memory law of Corollary 3.4;
(iii) the self-contained synthesis linking the block-jump generator, fixed algebra A ∩ {Hoff }′ ,
√
asymptotic diamond mixing rate γH = σ+ (CH )2 , two-sided 2-Lipschitz continuity of γH
on primitive architectures, and the rank-one squared-coupling graph Laplacian boundary;
(iv) the exact algebraic third-branch witness H⋄ (M = J = 0, P ̸= 0) and the explicit
rational irreducible four-qubit-block witness H∗ (separating support-graph connectivity
from noncommutative primitivity, with integer-factored characteristic polynomial and
isolated gap), accompanied by standalone zero-Mathlib Lean 4.36.0 and AST-audited
zero-float SymPy certificates.

10

Limitations and open problems

All results are finite-dimensional and assume bounded Hamiltonians and ideal projective block
measurements. Instrument-level outcome records, finite measurement durations, readout errors,
and correlated environmental noise lie outside the present theorems. The numerical constants in
Theorem 3.2 are dimension-free and unoptimized, and the non-emptiness of the fourth branch
(MH = JH = PH = 0 with Hoff =
̸ 0) remains open. Higher-order multi-product or post-processed
schemes lie outside the unprocessed single-channel cycle (3). The dimension factor d in (29)
converts a Hilbert–Schmidt gap into a worst-case ancilla-assisted diamond bound and can likely
be tightened for structured block geometries.
Three concrete next problems stand out: (1) determine whether nontrivial architectures exist
on the joint zero set MH = JH = PH = 0 with Hoff =
̸ 0 and classify the sixth-order obstruction;
(2) extend the commutator-frame and block-jump representation to general trace-preserving
conditional expectations onto finite-dimensional von Neumann subalgebras with non-trivial

17


multiplicity structures; and (3) compute modified logarithmic Sobolev constants for (25) to
control relative entropy convergence without dimension factors.

11

Reproducibility, formal verification, and disclosure

All code, Lean 4 proofs, exact symbolic certificates, numerical benchmarks, and figure-generation
scripts for Version 2 are publicly archived under the MIT license at:
https://github.com/lluiseriksson/noncommuting-block-quantum-diffusion-v2
v1.0.8)
https://airr.science/papers/ARR-2026-3A3YP2CEH79D4RV0/

(tag

 Standalone zero-Mathlib Lean 4.36.0 formalization (src/lean/): compiled with
lean -DwarningAsError=true, zero sorry, zero warnings, zero native decide, and audited via AuditAxioms.lean (40 theorems depending exclusively on standard Lean core
axioms). BlockDiffusionCore.lean proves universally over all finite dimensions d, block
partitions b, and exact Gaussian-integer matrices H, X ∈ Md (Z[i]) (because every identity
is a polynomial identity in the real and imaginary matrix entries, passage from Md (Z[i])
to B(Cd ) follows by standard polynomial density, which is an external mathematical
step outside the Lean kernel): pinching idempotence, shift invariance KH−Z = KH , the
(1)
GKLS block-jump identity KH = −LH ◦ E (Theorem 4.1), centrality =⇒ AH = 0
(eq. (15)), Hilbert–Schmidt positivity ⟨X, KH X⟩2 = ∥CH X∥22 ≥ 0 (eq. (17)), and rank-one
graph Laplacian reduction (Corollary 6.1). WitnessHDiamond.lean kernel-checks the
exact polynomial/rational certificates of Proposition 6.2 (quartic discriminant identity,
sign change, Bernstein strict monotonicity on [26104/10000, 26105/10000], universal sign
conditions on A, B, A + B − C, A(1) = 0, JH⋄ = 0 modulo the ideal, and (PH⋄ )23 = 15
4 s
over the quotient ring; the final √
step invoking the
real
intermediate-value
theorem
and
√
real square-root branches p = + A > 0, q = − B < 0 is a standard real-analysis step
in the proof). WitnessHStar.lean certifies Proposition 7.1 (exact match K∗ = KH∗ |A ,
invertible block-diagonalization B8 ⊕ B+ ⊕ B− , universal irreducibility kerZ (K∗ ) = ZvI
(hence kerC (K∗ ) = CI8 ) via exact integer left-inverses, exact 4×4 Leibniz determinants and
8 × 8 Faddeev–LeVerrier recurrence for (36), and universal Bernstein positivity isolating
γ∗ ∈ (909/2000, 4547/10000)). The analytic diamond-norm bounds, infinite-series Taylor
remainders, and Riemann-sum limit theorems remain conventional mathematical proofs
presented in full above and in Appendix A.
 AST-audited zero-float SymPy verifier (src/python/verify noncommuting v2.py,
tested via pytest -W error): self-audits its Python AST to exclude all floating-point literals, numeric calls, and float libraries, and independently replays all exact algebraic identities,
Sturm root counts, and explicit rational matrix checks for Hgen , Hhor , Hcent , H⋄ , H∗ .
 Numerical convergence, SDP, and figures: deterministic NumPy/SciPy script
src/python/generate figures and sdp.py reproducing Tables 1–2 (double-precision
primal–dual Watrous half-diamond-norm SDP brackets across all three sharp branches
with explicit feasibility-margin shifts and duality gaps < 6 × 10−10 ) and Figures 1–2.

AI assistance disclosure. AI tools (Google Antigravity) assisted with formal Lean 4 proof engineering, symbolic/numerical verification code, and Version 2 manuscript preparation under the
direction of Lluis Eriksson, who takes full responsibility for all mathematical and computational
claims.

18


A

Proof details and norm bookkeeping

A.1

Channel conventions and diamond norm of CP maps

For a linear superoperator T : B(H) → B(H),
∥T ∥⋄ = sup ∥T ⊗ idm ∥1→1 ;
m≥1

in dimension d the supremum is attained at m = d. Every CPTP channel has diamond norm
1. Left or right multiplication by M ∈ B(H) has diamond norm ∥M ∥ (spectral norm), so
∥ adH ∥⋄ ≤ 2∥H∥. The conditional expectations E and ΠH are CPTP channels and Hilbert–
Schmidt orthogonal projections.
P
For any completely positive map Ψ(X) = k Vk XVk∗ on B(H), we recall the elementary
proof that ∥Ψ∥⋄ = ∥Ψ∗ (I)∥. By convexity of the trace-norm unit ball of B(H ⊗ Cd ), ∥Ψ∥⋄ =
∥Ψ ⊗ idd ∥1→1 is attained on a rank-one operator |u⟩⟨v| with ∥u∥2 = ∥v∥2 = 1. Since ∥|x⟩⟨y|∥1 =
∥x∥2 ∥y∥2 , the triangle inequality and Cauchy–Schwarz give
X
∥(Ψ ⊗ idd )(|u⟩⟨v|)∥1 ≤
∥(Vk ⊗ I)|u⟩∥2 ∥(Vk ⊗ I)|v⟩∥2
k

!1/2
≤

X
⟨u|(Vk∗ Vk ⊗ I)|u⟩
k

!1/2
X
⟨v|(Vk∗ Vk ⊗ I)|v⟩
k

∗

= ⟨u|(Ψ (I) ⊗ I)|u⟩

1/2

∗

⟨v|(Ψ (I) ⊗ I)|v⟩1/2 ≤ ∥Ψ∗ (I)∥.

Taking u = v = |w⟩ ⊗ |e1 ⟩ where |w⟩ is a top unit eigenvector of Ψ∗ (I) ≥ 0 attains equality,
proving ∥Ψ∥⋄ = ∥Ψ∗ (I)∥.
We also
Pr verify the exact diamond norm ∥1 − E∥⋄ = 2(1 − 1/r) for any r-block pinching
E(X) = a=1 Pa XPa (with arbitrary block
dim Ha ≥ 1). For the upper bound,
Prdimensions
2πika/r P (k = 0, . . . , r − 1); discrete Fourier
define the unitary phase operators
Z
:=
e
a
k
a=1
P
r−1
1 Pr−1
orthogonality gives E = 1r r−1
k=0 AdZk , hence 1 − E = r id − r
k=1 AdZk and ∥1 − E∥⋄ ≤
r−1
r−1
+
=
2(1
−
1/r).
For
the
lower
bound,
pick
one
unit
vector
|ea ⟩ ∈ Ha per block and
r
r
Pr
Pr
−1/2
−1
set |ψ⟩ := r
a=1 |ea ⟩ ⊗ |a⟩; then ((1 − E) ⊗ id)(|ψ⟩⟨ψ|) = |ψ⟩⟨ψ| − r
a=1 |ea , a⟩⟨ea , a|
has eigenvalues 1 − 1/r (multiplicity 1) and −1/r (multiplicity r − 1), so its trace norm equals
(1 − 1/r) + (r − 1)/r = 2(1 − 1/r).

A.2

Taylor derivatives

Writing F (τ ) = Ee−iτ D Eeiτ D E, Leibniz’ rule yields
m  
X
m
(m)
F (τ ) =
E(−iD)j e−iτ D E(iD)m−j eiτ D E.
j
j=0

Using submultiplicativity of ∥ · ∥⋄ and ∥E∥⋄ = ∥e±iτ D ∥⋄ = 1,
m  
X
m
(m)
m
m
m
∥F (τ )∥⋄ ≤
∥D∥m
⋄ = 2 ∥D∥⋄ ≤ (4∥H∥) .
j
j=0

3 32
4 128
5
Dividing by m! for m = 3, 4, 5, 6 produces the remainder constants 32
3 ∥H∥ , 3 ∥H∥ , 15 ∥H∥ ,
6
and 256
45 ∥H∥ in Theorem 2.1.

A.3

Why block centrality implies MH = 0

L
For any X = a Xa ∈ A, the a-th diagonal block ofLE[H, X] is Pa (HX − XH)Pa = Haa Xa −
Xa Haa = [E(H), X]a . The center Z(A) consists of a λa Pa (λa ∈ C), allowing distinct scalar
energies on distinct blocks. If E(H) ∈ Z(A), then AH = EDE = 0, so both monomials in
MH = 2i (AH BH − BH AH ) vanish identically.
19


A.4

Spectrum-to-diamond conversion

Let Tt = e−tKH E − ΠH with Hoff ̸= 0. Its Hilbert–Schmidt operator norm is ∥Tt ∥2→2 = e−γH t .
Since ∥Tt ⊗ idd ∥2→2 = ∥Tt ∥2→2 and any Z ∈ B(H ⊗ Cd ) (rank at most d2 ) obeys ∥W ∥1 ≤ d∥W ∥2
and ∥Z∥2 ≤ ∥Z∥1 , we obtain
∥(Tt ⊗ idd )(Z)∥1 ≤ d∥(Tt ⊗ idd )(Z)∥2 ≤ d e−γH t ∥Z∥2 ≤ d e−γH t ∥Z∥1 .
Taking the supremum over ∥Z∥1 ≤ 1 proves the upper bound in (29).

B

Exact invariant blocks and spectral data for H∗

L
In the orthogonal basis of A = 4a=1 M2 (C) decomposing into the eight diagonal-entry modes
(a)
(a)
(a)
(a)
{E00 , E11 }4a=1 , the four symmetric off-diagonal coherences {E01 + E10 }4a=1 , and the four
(a)
(a)
antisymmetric off-diagonal coherences {E01 − E10 }4a=1 , the generator KH∗ |A block-diagonalizes
exactly as B8 ⊕ B+ ⊕ B− with explicit integer blocks

6
0 −2 0 −2 0 −2 0
 0 12 0 −2 0 −8 0 −2


−2 0
6
0 −2 0
0 −2


 0 −2 0

6
0
−2
−2
0
,
B8 = 
−2 0 −2 0
4
0
0
0


 0 −8 0 −2 0 10 0
0


−2 0
0 −2 0
0
4
0
0 −2 −2 0
0
0
0
4





9 −2 −4 −2
−2 6 −2 ∓2
.
B± = 
−4 −2 7
0
−2 ∓2 0
4

Direct inspection confirms Tr(B8 ) = 52, Tr(B+ ) = Tr(B− ) = 26 (total trace 104 = 4∥(H∗ )off ∥2F ),
B8 18 = 0, det(B+ ) = 228, and det(B− ) = 580, matching (36).
The 16 ordered eigenvalues of KH∗ |A , rounded to nine decimal places for display, are:
0,

0.454599532,

1.209862210,

1.923717458,

2.614380960,

2.731408082,

4.371410896,

4.925803281,

7.366074024,

8,

8.194862754,

8.796685623,

9.220870692,

12.424734434,

12.548188836,

19.217401218.

In the exact invariant block decomposition of Proposition 7.1:
 B8 (diagonal-entry modes, χB8 (x) = x(x − 8)q3 (x)) carries 0, 8, and the six roots of q3
(≈ 1.209862, 2.614381, 4.371411, 7.366074, 9.220871, 19.217401);
 B+ (symmetric off-diagonal coherences, χB+ (x) = q2 (x)) carries the connectivity gap
γ∗ ≈ 0.454600 together with ≈ 4.925803, 8.194863, 12.424734;
 B− (antisymmetric off-diagonal coherences, χB− (x) = q1 (x)) carries the four roots of q1
(≈ 1.923717, 2.731408, 8.796686, 12.548189).

References
[1] G. Lindblad. On the generators of quantum dynamical semigroups. Communications in
Mathematical Physics, 48(2):119–130, 1976.
[2] V. Gorini, A. Kossakowski, and E. C. G. Sudarshan. Completely positive dynamical
semigroups of N -level systems. Journal of Mathematical Physics, 17(5):821–825, 1976.
20


[3] J. Watrous. Semidefinite programs for completely bounded norms. Theory of Computing,
5:217–238, 2009.
[4] B. Misra and E. C. G. Sudarshan. The Zeno’s paradox in quantum theory. Journal of
Mathematical Physics, 18(4):756–763, 1977.
[5] P. Facchi and S. Pascazio. Quantum Zeno dynamics: mathematical and physical aspects.
Journal of Physics A: Mathematical and Theoretical, 41(49):493001, 2008.
[6] P. Exner and T. Ichinose. A product formula related to quantum Zeno dynamics. Annales
Henri Poincaré, 6(2):195–215, 2005.
[7] D. Burgarth, P. Facchi, H. Nakazato, S. Pascazio, and K. Yuasa. Quantum Zeno dynamics
from general quantum operations. Quantum, 4:289, 2020.
[8] D. Burgarth, P. Facchi, G. Gramegna, and S. Pascazio. Generalized product formulas and
quantum control. Journal of Physics A: Mathematical and Theoretical, 52(43):435301, 2019.
[9] T. Möbus and C. Rouzé. Optimal convergence rate in the quantum Zeno effect for open
quantum systems in infinite dimensions. Annales Henri Poincaré, 24(5):1617–1659, 2023.
[10] P. Facchi and M. Ligabò. Large-time limit of the quantum Zeno effect. Journal of
Mathematical Physics, 58(3):032103, 2017.
[11] A. Vourdas. Markov chains with doubly stochastic transition matrices and application to a
sequence of non-selective quantum measurements. Physica A: Statistical Mechanics and its
Applications, 593:126911, 2022.
[12] S. Attal and Y. Pautrat. From repeated to continuous quantum interactions. Annales Henri
Poincaré, 7(1):59–104, 2006.
[13] F. Ciccarello, S. Lorenzo, V. Giovannetti, and G. M. Palma. Quantum collision models:
open system dynamics from repeated interactions. Physics Reports, 954:1–70, 2022.
[14] P. Zanardi and L. Campos Venuti. Coherent quantum dynamics in steady-state manifolds
of strongly dissipative systems. Physical Review Letters, 113(24):240406, 2014.
[15] P. Zanardi and L. Campos Venuti. Geometry, robustness, and emerging unitarity in
dissipation-projected dynamics. Physical Review A, 91(5):052324, 2015.
[16] R. Azouit, A. Sarlette, and P. Rouchon. Adiabatic elimination for open quantum systems
with effective Lindblad master equations. In Proceedings of the 2016 IEEE 55th Conference
on Decision and Control (CDC), pages 4559–4565, 2016.
[17] R. Azouit, F. Chittaro, A. Sarlette, and P. Rouchon. Towards generic adiabatic elimination
for bipartite open quantum systems. Quantum Science and Technology, 2(4):044011, 2017.
[18] Y. Zhang and T. Barthel. Criteria for Davies irreducibility of Markovian quantum dynamics.
Journal of Physics A: Mathematical and Theoretical, 57(11):115301, 2024.
[19] F. Fagnola and F. Girotti. Irreducibility of quantum Markov semigroups, uniqueness of
invariant states and related properties, 2025.
[20] I. Bardet, A. Capel, and C. Rouzé. Approximate tensorization of the relative entropy for
noncommuting conditional expectations. Annales Henri Poincaré, 23(1):101–140, 2022.
[21] T. Möbus. Multi-product Zeno effect achieving higher order convergence rates. Quantum,
10:2148, 2026.
[22] A. del Campo. Shortcuts to adiabaticity via adaptive quantum Zeno measurements, 2026.
21
