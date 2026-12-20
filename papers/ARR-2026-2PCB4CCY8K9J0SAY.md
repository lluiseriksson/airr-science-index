# Breaking 2/3 for Quantum Max-3-Cut, Exact SU(d) Complete Bipartite Spectra, and the Local-Block Barrier for liminf alpha_d > 1/2

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2PCB4CCY8K9J0SAY/](https://airr.science/papers/ARR-2026-2PCB4CCY8K9J0SAY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2PCB4CCY8K9J0SAY/ARR-2026-2PCB4CCY8K9J0SAY-v1.pdf](https://airr.science/papers/ARR-2026-2PCB4CCY8K9J0SAY/ARR-2026-2PCB4CCY8K9J0SAY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2PCB4CCY8K9J0SAY` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Information, Mathematics, Optimization, Mathematical Physics
- **Keywords:** Quantum Max-d-Cut, SU(d) Heisenberg antiferromagnet, Specht module, Frieze-Jerrum rounding, Plackett identity, Complete bipartite spectrum, Local-block barrier, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.10/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262pcb4ccy8k9j0say.v1](https://n2t.net/ark:/77985/a1arr20262pcb4ccy8k9j0say.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking 2/3 for Quantum Max-3-Cut, Exact SU(d) Complete Bipartite Spectra, and the Local-Block Barrier for liminf alpha_d > 1/2. AIRR.SCIENCE, ARR-2026-2PCB4CCY8K9J0SAY (v1). https://airr.science/papers/ARR-2026-2PCB4CCY8K9J0SAY/

```bibtex
@article{arr_2026_2pcb4ccy8k9j0say,
  author  = {Lluis Eriksson},
  title   = {{Breaking 2/3 for Quantum Max-3-Cut, Exact SU(d) Complete Bipartite Spectra, and the Local-Block Barrier for liminf alpha_d > 1/2}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2PCB4CCY8K9J0SAY (v1)},
  url     = {https://airr.science/papers/ARR-2026-2PCB4CCY8K9J0SAY/},
}
```

## Abstract

We advance the approximation and spectral theory of the Quantum Max-d-Cut problem — the maximum eigenvalue of the SU(d) antiferromagnetic swap Hamiltonian H^(d)(G) = sum_e w_e (I - SWAP_e)/2 on (C^d)^{tensor V} — whose published polynomial-time baselines stand at approximately 0.373 for d=3 and (1 - 1/d)/2 + 1/(2d^3) < 1/2 in general (Carlson et al. 2023), and 17/27 (d=3), (d^3 - 1)/(2d(d^2 - d + 1)) (d >= 4) in ARR-2026-4367SFRYCS9TP9SF. First, we establish an unconditional randomized polynomial-time approximation ratio alpha_3 >= 67079/100000 = 0.67079 > 2/3 for Quantum Max-3-Cut by coupling the level-1 SU(3) Gram SDP with self-contained Jucys-Murphy fractional star-monogamy constraints (SDP_Star^(3)), evaluating the Frieze-Jerrum 3-cut rounding probability via an integral-free closed-form Plackett identity with strict concavity proved via exact derivative bounds over six dyadic subintervals, and hybridizing with chord-safe SU(d)-invariant blocks in the hook Specht module S^{(2,1^{d-1})} = sgn tensor std(S_{d+1}) over a half-integral fractional 2-matching decomposition (M_A/M_B). Second, the same S^{(2,1^{d-1})} construction yields a purely combinatorial O(n^3) approximation ratio alpha_4 >= 5/8 = 0.625 for Quantum Max-4-Cut (with explicit comparison to the concurrent AIRR working paper ARR-2026-48JMDXQT4H8J0B0T). Third, we establish a Local-Block Barrier for certifying liminf_{d->infty} alpha_d > 1/2 via block-factorized states against SDP_Star^(d): on any (d-1)-regular graph of girth > k, SDP_Star^(d)(G) = |E| (witnessed by X = I - (d-1)^{-1} A_G >= 0), whereas every block-factorized state with block sizes <= k attains at most (1/2 + 1/(d-1))|E| and every size-<=d Slater-block state attains at most (1/2 + 1/(2d) + 1/d^2)|E|; conversely, on graphs of bounded arboricity a (with arbitrary maximum degree), size-<=d Slater blocks achieve liminf_{d->infty} alpha_d(G) >= 1/2 + 1/(4a) > 1/2 (and >= 3/4 - 1/(4d) on all forests). Fourth, we determine exact complete bipartite SU(d) spectra beyond stars: we prove GL(3) rigidity OPT^(3)(K_{a,b}) <= (ab + max(a,b))/2 and OPT^(3)(K_{m,m}) = OPT^(2)(K_{m,m}) = m(m+1)/2 for all a,b,m >= 1, together with the exact all-d balanced law OPT^(d)(K_{d-1,d-1}) = ceil(3(d-1)^2/4) for all d >= 2. All rational density matrices, Machin pi enclosures, exact derivative concavity intervals, cycle decompositions, and algebraic identities are dual-certified by an AST-audited zero-float stdlib Python verifier and a standalone Init-only Lean 4.36.0 library (0 sorry, 0 Lean.ofReduceBool, public MIT repository with passing CI).

## Full Text

AIRR.SCIENCE · ARR-2026-2PCB4CCY8K9J0SAY v1 [Quantum Information] 10 Dec 2026

Breaking 2/3 for Quantum Max-3-Cut, Exact SU (d)
Complete Bipartite Spectra, and the Local-Block
Barrier for lim inf d→∞ αd > 1/2
Lluis Eriksson
Independent Researcher, Östersund, Sweden
https://airr.science
December 10, 2026

Abstract
We advance the approximation and spectral theory of the Quantum Max-d-CutP
problem—the
maximum eigenvalue of the SU (d) antiferromagnetic swap Hamiltonian H (d) (G) = e=(u,v)∈E we (I−
SWAPe )/2 on (Cd )⊗V —whose published polynomial-time baselines stand at ≈ 0.373 for d = 3
and (1 − 1/d)/2 + 1/(2d3 ) < 1/2 in general [2] (and 17/27 ≈ 0.6296, (d3 − 1)/(2d(d2 − d + 1))
in the recent AIRR preprint [4], which posed three open problems). First, we break the natural
2/3 barrier for Quantum Max-3-Cut, establishing an unconditional randomized polynomial-time
approximation ratio
2
67079
= 0.67079 >
α3 ≥
100000
3
for all positively weighted graphs (improving [2] by +0.298 and [4] by +0.04116, and absorbing
SDP solver tolerance within the certified positive margin). The algorithm couples the level-1
SU (d) Lie-algebra Gram SDP with a self-contained Jucys–Murphy fractional star-monogamy
(d)
constraint (SDPStar ), evaluates the Frieze–Jerrum 3-cut rounding probability via an integral-free
closed-form Plackett identity
(3)
Psame
(t) =


1 3
3
+
arcsin(t)+arcsin(t/2) +
arcsin(t)·arcsin(t)−arcsin(t/2)·arcsin(t/2) ,
3 4π
4π · π
(3)

proves strict concavity of EFJ across the entire SDP domain via exact derivative bounds over
six dyadic subintervals, and hybridizes it with a universal chord-safe SU (d)-invariant block
d−1
construction in the hook Specht module S (2,1 ) = sgn ⊗ std(Sd+1 ) applied to a half-integral
d−1
fractional 2-matching decomposition (MA /MB ). Second, the same S (2,1 ) construction yields
a purely combinatorial O(n3 ) approximation ratio α4 ≥ 5/8 = 0.625 for Quantum Max-4Cut (improving [2] at 0.383 and [4] at 63/104 ≈ 0.6058; see Section 1 for comparison with
the concurrent working paper [5]). Third, we establish a Local-Block Barrier for certifying
(d)
lim inf d→∞ αd > 1/2 via block-factorized states against SDPStar : on any (d − 1)-regular graph
(d)
of girth > k, SDPStar (G) = |E| (witnessed by X = I − (d − 1)−1 AG ⪰ 0), whereas every
1
block-factorized state with block sizes ≤ k attains energy at most ( 12 + d−1
)|E|, and every
1
1
1
size-≤ d Slater-block state attains at most ( 2 + 2d + d2 )|E|; conversely, on graphs of bounded
arboricity a (with arbitrary vertex degrees), size-≤ d Slater blocks unconditionally achieve
1
1
lim inf d→∞ αd (G) ≥ 12 + 4a
> 21 (and ≥ 43 − 4d
on all forests). Fourth, we determine exact
complete bipartite SU (d) spectra beyond stars: we prove GL(3) rigidity OPT(3) (Ka,b ) ≤
(ab + max(a, b))/2 and OPT(3) (Km,m ) = OPT(2) (Km,m ) = m(m + 1)/2 for all m ≥ 1, together
with the exact all-d balanced law OPT(d) (Kd−1,d−1 ) = ⌈ 34 (d − 1)2 ⌉ for all d ≥ 2. All rational
density matrices, Machin π enclosures, exact derivative concavity intervals, cycle decompositions,
and algebraic identities are dual-certified by an AST-audited zero-float stdlib Python verifier
and a standalone Init-only Lean 4.36.0 library (0 sorry, 0 Lean.ofReduceBool, public MIT
repository with passing CI), with all explicit rational certificates printed in Appendix A.

1


Table 1: Summary of approximation ratios for Quantum Max-d-Cut across dimensions and graph
classes.
Regime

Previous Best

This Work

Method / Mechanism

17
≈ 0.6296 [4]
27
63
≈ 0.6058 [4]
104
1
1
+
− O(d−3 )
2
2d
1
1
+ 2d − O(d−3 )
2

67079
= 0.6708 > 32
100000
5
= 0.6250
8
1
1
+
− O(d−1 )
2
4a
3
1
− 4d → 34
4
1
1
(Slater ≤ 21 + 2d
+ d12 )
≤ 12 + d−1

SDPStar + Plackett FJ + S (2,1,1)
O(n3 ) MA /MB + S (2,1,1,1) C5
Forest b-matching + parity stars
Integral (d − 1)-matching
Local-Block Barrier (Thm. 1.3)

d = 3, all graphs
d = 4, all graphs
d ≥ 3, arboricity a
d ≥ 3, forests (a = 1)
(d)
Girth > k vs. SDPStar Open (OP1)

1

(3)

Introduction and Summary of Main Results

Let G = (V, E, w) be an undirected
graph on n = |V | vertices with nonnegative edge weights we ≥ 0
P
and total weight W (G) = e∈E we > 0. For local Hilbert-space dimension d ≥ 2, the Quantum
Max-d-Cut Hamiltonian is the SU (d)-invariant antiferromagnetic swap operator on (Cd )⊗V ,
H (d) (G) =

X

we he ,

he :=

e=(u,v)∈E

I − SWAPe
,
2

(1)

where SWAPe (|a⟩u ⊗ |b⟩v ) = |b⟩u ⊗ |a⟩v . Its maximum eigenvalue is OPT(d) (G) := λmax (H (d) (G)).
For d = 2, he = |ψ − ⟩⟨ψ − | is the two-qubit singlet projector (Quantum Max-Cut), for which
polynomial-time approximation algorithms have advanced from product states (0.498 [9]) through
matching/SDP hybrids and local circuits to 0.582–0.595 [1, 14, 15, 10, 12]. For general qudits
d ≥ 3, Carlson, Jorquera, Kolla, Kordonowy, and Wayland [2] obtained ratios strictly below
1/2 approaching 1/2 from below as d → ∞, and Klep, Štrekelj, and Volčič [11] formulated
noncommutative polynomial optimization hierarchies for swap Hamiltonians. Recently, [4] broke
the 1/2 barrier for all d ≥ 3 using Jucys–Murphy star monogamy and chord-safe Slater blocks
3 −1
σΛk (Cd ) (k ≤ 3) on simple 2-matchings, achieving α3 ≥ 17/27 ≈ 0.62963 and αd ≥ 2d(dd2 −d+1)
=
1
1
−3
2 + 2d − O(d ) for d ≥ 4, and posed three open problems:

(OP1) Can higher b-matchings (b = Θ(d)) or Slater-block packings push lim inf d→∞ αd strictly above
1/2?
(OP2) Can hybridizing Frieze–Jerrum rounding with entangled blocks push α3 past 2/3?
(OP3) What are the exact SU (d) monogamy laws and ground-state spectra beyond stars?
We address all three questions: we break the 2/3 threshold for d = 3 (improving both the
published 0.373 bound of [2] and 17/27 of [4], and exceeding the 0.595 d = 2 QMC benchmark
[12]), determine exact complete bipartite SU (d) spectra beyond stars, and prove a local-block
(d)
barrier ruling out certification of lim inf d→∞ αd > 1/2 by block-factorized states against SDPStar
(while proving a positive arboricity dichotomy). Note why 2/3 is an exact structural barrier for
SU (3)-invariant block algorithms without product-state rounding: on dense complete bipartite
graphs Kn/2,n/2 , OPT(3) (Kn/2,n/2 ) = ( 12 + o(1))W , whereas any state whose single-site marginals
are maximally mixed (I/3) achieves only ( 13 + o(1))W on cross-block edges, capping the ratio at
1/3
1/2 = 2/3. Breaking 2/3 therefore requires both (i) a coupled SDP capturing product-state cuts
and star monogamy simultaneously, and (ii) entangled chord-safe blocks of size d + 1 overcoming
the C4 and C7 bottlenecks of Λk (C3 ) (k ≤ 3).
Concurrent independent work. Concurrently with this work, the independent AIRR working
d−1
paper [5] also derived the hook-irrep graph-Laplacian duality for S (2,1 ) , achieved α3 ≥ 2/3
(zero-SDP) and α3 ≥ 0.671 (hybrid SDP) by incorporating an additional (2, 2, 1)-irrep C5 state,
established all-d ≥ 4 hook-block ratios including 197/312 ≈ 0.6314 for d = 4, and determined
2


OPT(d) (Kd,d ). The present paper independently proves α3 ≥ 67079/100000 > 2/3 (with axiomfree Lean 4 certification of the exact six-subinterval Plackett derivative concavity proof and
minimax vertices) and contributes three disjoint structural results not contained in [5]: (i) complete
GL(3) bipartite rigidity OPT(3) (Ka,b ) ≤ (ab + max(a, b))/2 and OPT(3) (Km,m ) = m(m + 1)/2
for all a, b, m ≥ 1 (Theorem 1.4(a)), (ii) the exact all-d law OPT(d) (Kd−1,d−1 ) = ⌈ 34 (d − 1)2 ⌉
(d)

(Theorem 1.4(b)), and (iii) the high-girth Local-Block Barrier against SDPStar paired with the
positive Arboricity Dichotomy (Theorem 1.3).
Theorem 1.1 (Breaking 2/3 for Quantum Max-3-Cut). There is a randomized polynomial-time
algorithm that, given any positively weighted graph G = (V, E, w), outputs a classical description of
a quantum state ρ on (C3 )⊗V (either a classical product state or a tensor product of SU (3)-invariant
blocks of size ≤ 4) satisfying


67079
67079
2
(3)
E Tr(H (3) (G)ρ) ≥
SDPStar (G) ≥
OPT(3) (G) >
OPT(3) (G).
100000
100000
3
Theorem 1.2 (Purely Combinatorial 5/8 Approximation for Quantum Max-4-Cut). There is a
randomized O(n3 )-time combinatorial algorithm (requiring no SDP) that outputs a tensor product
of SU (4)-invariant blocks of size ≤ 5 satisfying


5
E Tr(H (4) (G)ρ) ≥
OPT(4) (G) = 0.625 OPT(4) (G).
8
Theorem 1.3 (Local-Block Barrier and Arboricity Dichotomy). Let d ≥ 3.
(a) (High-Girth Barrier). For every k ≥ 2 and every (d − 1)-regular graph G with girth(G) > k,
N
(d)
(d)
we have SDP1 (G) = SDPStar (G) = |E|. Yet every quantum state ρ = a ρCa factorized
over disjoint blocks of size |Ca | ≤ k satisfies


1
1
(d)
Tr H (G)ρ ≤
+
|E|,
2 d−1
N
and every Slater-block state a σΛ|Ca | (Cd ) with |Ca | ≤ d satisfies


1
1
1
(d)
Tr H (G)ρ ≤
+
+
|E|.
2 2d d2
In particular, no local-block packing of size < girth(G) (including arbitrary b-matching Slater
(d)
packings) can certify lim inf d→∞ αd > 1/2 against SDPStar or star monogamy.
(b) (Arboricity Dichotomy). Conversely, for every positively weighted graph G of arboricity a ≥ 1
and arbitrary maximum degree, size-≤ d Slater blocks achieve in polynomial time


Tr(H (d) (G)ρ)
1 1
1
2a − 1
1
1
d→∞ 1
≥
min
1
−
,
+
−
−−−→ +
> ,
(d)
d
2
4a
4ad
2
4a
2
OPT (G)
1
and in particular ≥ 34 − 4d
on every weighted forest (a = 1).

Theorem 1.4 (Exact Complete Bipartite SU (d) Spectra). For unweighted complete bipartite
graphs:
(a) (GL(3) Rigidity). For all integers a, b ≥ 1, OPT(3) (Ka,b ) ≤ ab+max(a,b)
; in particular, for
2
every integer m ≥ 1,
OPT(3) (Km,m ) = OPT(2) (Km,m ) =

m(m + 1)
.
2

Thus enlarging local dimension from qubits (d = 2) to qutrits (d = 3) produces zero gain on
Km,m for all m ≥ 1.
3


(b) (Exact All-d Balanced Law). For every integer d ≥ 2,


3
(d)
2
OPT (Kd−1,d−1 ) =
(d − 1) .
4
Hence Jucys–Murphy star monogamy (≤ (d − 1)2 ) strictly overestimates OPT(d) (Kd−1,d−1 )
by an asymptotic factor of 4/3 as d → ∞.

2

Coupled SU (d) Gram–Star SDP and Closed-Form Plackett Identity

2.1

The SDPStar (G) Relaxation

(d)

2

−1
Let {Tα }dα=1
be an orthonormal basis of traceless Hermitian d × d matrices with Tr(Tα Tβ ) = δαβ .
The SU (d) completeness relation gives
d2 −1

X
1
SWAPuv = I +
Tα(u) ⊗ Tα(v) ,
d
α=1

2 −1
dX

Tα(u)

α=1

2

=

d2 − 1
I.
d

(2)

For any quantum state ρ on (Cd )⊗V , define the n × n matrix
(
2 −1
dX

1,
u = v,
d

Tr ρ Tα(u) Tα(v) =
Xuv := 2
d
1
d −1
Tr(ρ SWAPuv ) − d , u =
̸ v.
d2 −1
α=1
P
(u)
(v)
Because Xuv = d2d−1 α ⟨Tα , Tα ⟩ρ is a Gram matrix, X ⪰ 0 with Xuu = 1. Since the eigenvalues
1
1
of SWAPuv are ±1, every off-diagonal entry satisfies − d−1
≤ Xuv ≤ d+1
. Substituting (2) into (1),
the edge energy huv := Tr(ρ huv ) ∈ [0, 1] is the exact affine function
huv =

d − 1 d2 − 1
−
Xuv
2d
2d

⇐⇒

Xuv =

d − 1 − 2d huv
.
d2 − 1

(3)

In addition, we recall and prove self-containedly the exact Jucys–Murphy star-monogamy
law: on
P
an unweighted star K1,m with center 0 and leaves 1, . . . , m, the sum of swaps m
SWAP
is the
0,i
i=1
(m + 1)-st Jucys–Murphy element Jm+1 ∈ C[Sm+1 ]. By Young’s orthogonal form, the eigenvalues
of Jm+1 on (Cd )⊗(m+1) are precisely the contents col(□) − row(□) of boxes □ added to a Young
diagram µ ⊢ m (ℓ(µ) ≤ d) to form λ ⊢ m + 1 (ℓ(λ) ≤ d). Since every added box lies in column ≥ 1
and row ≤ min(m + 1, d), the minimum possible content is 1 − min(m + 1, d) = − min(m, d − 1),
attained by adding to row min(m + 1, d), column 1. Consequently,
λmax H (d) (K1,m )


=

m+d−1
m + min(m, d − 1)
≤
.
2
2

(4)

P
Applying (4) to every vertex v ∈ V and every subset A ⊆ δ(v) of incident edges gives e∈A he ≤
P
P
|A|+d−1
, i.e. e∈A (2he −1) ≤ d−1 for all A ⊆ δ(v), which is equivalent to e∈δ(v) max(0, 2he −1) ≤
2
d − 1. Introducing auxiliary variables ye ∈ [0, 1] with ye ≥ 2he − 1, we obtain the polynomial-time
semidefinite relaxation
(
)
1
1
X
X
⪰
0,
X
=
1,
−
≤
X
≤
(u
=
̸
v),
uu
uv
(d)
d−1
d+1
P
SDPStar (G) := max
we he :
.
d2 −1
he = d−1
−
X
,
0
≤
y
≤
1,
y
e
e
e ≥ 2he − 1,
e∋v ye ≤ d − 1
2d
2d
e∈E
(5)
Lemma 2.1 (Feasibility Coupling). Every quantum state ρ on (Cd )⊗V induces a feasible solution
(d)
(X, h, y) of (5), so OPT(d) (G) ≤ SDPStar (G). Moreover, for any optimal solution (X ∗ , h∗ , y ∗ ) of
(5):
4


∗ = 1, X ∗ ≥ − 1 );
(i) X ∗ is feasible for the Frieze–Jerrum Max-d-Cut SDP (X ∗ ⪰ 0, Xuu
uv
d−1
P
∗
(ii) y ∗ is a feasible fractional simple (d − 1)-matching (ye∗ ∈ [0, 1],
e∋v ye ≤ d − 1), so the
frac
maximum-weight fractional simple (d − 1)-matching value Wd−1 (G) satisfies
X
X
frac
Wd−1
(G) ≥
we ye∗ ≥
we max(0, 2h∗e − 1).
e∈E

e∈E

Proof. Immediate from (3), h∗e ≤ 1 =⇒ max(0, 2h∗e − 1) ≤ 1, and the linear constraints of (5).

2.2

(3)

Exact Integral-Free Plackett Formula and Concavity of EFJ

∗ = ⟨v , v ⟩ (∥v ∥ = 1), Frieze–Jerrum rounding [6] draws d
Given a Cholesky factorization Xuv
u
v
u
i.i.d. standard Gaussian vectors g1 , . . . , gd ∼ N (0, In ) and assigns vertex u the classical state |cu ⟩
where cu = arg max1≤j≤d ⟨gj , vu ⟩. Because ⟨cu cv |huv |cu cv ⟩ = 12 1cu ̸=cv , an edge with inner product
∗ obtains expected energy
t = Xuv
(d)

(d)

EFJ (t) =

1 − Psame (t)
,
2

(d)
Psame
(t) := Pr[cu = cv ].

Proposition 2.2 (Closed-Form Plackett Evaluation and Strict Concavity for d = 3). For all
t ∈ [−1, 1],


1
3
3
+
arcsin(t) + arcsin(t/2) +
arcsin(t) · arcsin(t) − arcsin(t/2) · arcsin(t/2) .
3 4π
4π · π
(6)
Here both squared arcsines carry unit coefficient inside the parentheses (with overall prefactor
(3)
(3)
3 π
3/(4π · π)). As immediate consistency checks, Psame (0) = 13 and Psame (1) = 13 + 4π
( 2 + π6 ) +
3
π2
π2
1
1
1
4π·π ( 4 − 36 ) = 3 + 2 + 6 = 1. At t = −1/2, the Frieze–Jerrum 3-cut constant admits the closed
form
 
 

37 3
1
3
1
(3)
=
+ arcsin
+
arcsin(1/4)·arcsin(1/4) ≈ 0.8360081146.
αFJ (3) = 1−Psame −
2
48 4π
4
4π · π

(3)
(3)
Furthermore, Psame (t) is strictly convex on [−1/2, 1/4]; consequently, h 7→ EFJ 1−3h
is strictly
4
concave on [0, 1].
(3)
Psame
(t) =

Proof. Let (Zj , Wj ) = (⟨gj , vu ⟩, ⟨gj , vv ⟩) for j = 1, 2, 3; these are i.i.d. bivariate standard Gaussians
(3)
with correlation
t. By symmetry,√Psame (t) = 3 Pr[X1 >√0, X2 > 0, Y1 > 0, Y2 >
√
√ 0] where X1 =
(Z1 − Z2 )/ 2, X2 = (Z1 − Z3 )/ 2, Y1 = (W1 − W2 )/ 2, Y2 = (W1 − W3 )/ 2. Their 4 × 4
covariance matrix is

 

1 1/2
1 t
Σ(t) =
⊗
.
1/2 1
t 1
Applying Plackett’s differentiation identity [16] to the Gaussian orthant probability with respect to
t:
 The two diagonal pairs (X1 , Y1 ) and (X2 , Y2 ) each have covariance ρ = t, dρ
dt = 1, and
Schur-complement
conditional covariance of the remaining pair given (X1 , Y1 ) = (0, 0) equal


1
t
to 34
, i.e. conditional correlation ρdiag = t.
t 1
 The two off-diagonal pairs (X1 , Y2 ) and (X2 , Y1 ) each have covariance ρ = t/2, dρ
dt = 1/2, and
Schur-complement conditional covariance given (X1 , Y2 ) = (0, 0) equal to


1
3(1 − t2 )
1 t/2
1/2 t
1
−t/2
1/2 t
1
−t/2
−
=
,
t/2 1
t 1/2
−t/2
1
t 1/2
−t/2
1
1 − t2 /4
4 − t2

whose conditional correlation is identically ρoff = −t/2 for all |t| < 1.
5


1
Using Sheppard’s orthant formula Pr[U > 0, V > 0] = 14 + 2π
arcsin ρ and ϕ2 (0, 0; ρ) =

we obtain
d (3)
3
Psame (t) =
dt
2π

"

1
1
1
arcsin t
− 1 arcsin(t/2)
2 +
√π
+ 2 π√
1 − t2
4 − t2

√1

1−ρ2

2π

,

#
.

(7)

R t ds
Rt
(3)
s
√
ds = 12 arcsin2 t, and
Integrating (7) from 0 to t using Psame (0) = 1/3, 0 √1−s
= arcsin t, 0 arcsin
2
1−s2
the rescaled integrals for s/2 yields (6).
(3) ′
To prove strict convexity on [−1/2, 1/4], write 2π
3 (Psame ) (t) = g1 (t) + g2 (t) with g1 (t) =
1
+ π1 arcsin(t)
2 √
1−t2

1
− π1 arcsin(t/2)
2
√
4−t2

and g2 (t) =

d
1
. Differentiating directly via dt
arcsin(t) = √1−t
and
2

d
√ 1
dt arcsin(t/2) = 4−t2 yields the exact derivatives

g1′ (t)


t 21 + π1 arcsin(t)
1
=
,
+
π(1 − t2 )
(1 − t2 )3/2

g2′ (t)


t 21 − π1 arcsin(t/2)
1
+
.
= −
π(4 − t2 )
(4 − t2 )3/2

1
1
3
Combining the rational terms π(1−t
2 ) − π(4−t2 ) = π(1−t2 )(4−t2 ) gives
"
#
1
1
1
1
+
arcsin(t)
−
arcsin(t/2)
3
g1′ (t) + g2′ (t) =
+ t 2 π 2 3/2 + 2 π
.
π(1 − t2 )(4 − t2 )
(1 − t )
(4 − t2 )3/2

(8)

 For t ∈ [0, 1/4], both bracketed numerators are nonnegative (since arcsin(t) ≥ 0 and
3
23
arcsin(t/2) < π/2), and (1 − t2 )(4 − t2 ) ≤ 4, hence g1′ (t) + g2′ (t) ≥ 4π
> 100
> 0.
 For t = −u with u ∈ [0, 1/2], (8) becomes

g1′ (−u) + g2′ (−u)

3
=
−u
π(1 − u2 )(4 − u2 )

"

1
1
1
1
2 − π arcsin(u)
2 + π arcsin(u/2)
+
(1 − u2 )3/2
(4 − u2 )3/2

#
.

On any subinterval u ∈ [uL , uR ] ⊆ [0, 1/2], the first term is strictly increasing in u and
hence bounded below by π (1−u23 )(4−u2 ) , while the subtracted term is bounded above by
hi
L
L
1
1

−a
/π
+a
/π
L,lo
hi
R2,hi
lo
uR 2 d1,lo
+ 2 d2,lo
whenever aL,lo ≤ arcsin(uL ), aR2,hi ≥ arcsin(uR /2), d21,lo ≤

(1−u2R )3 , and d22,lo ≤ (4−u2R )3 . Partitioning [0, 1/2] into six dyadic subintervals (Table 2 in Appendix A), exact integer arithmetic (verified axiom-free in Lean 4, su3 exact derivative six subintervals
271
proves g1′ (−u) + g2′ (−u) > 10000
> 0 on every subinterval.
(3)

(3)

is affine, EFJ (t(h)) = 12 (1 − Psame (t(h))) is strictly concave on [0, 1].
Since h 7→ t(h) = 1−3h
4
d−1

3

Universal S (2,1
5/8 (d = 4)

)

3.1

The Universal S (2,1

Chord-Safe Blocks and Breaking 2/3 (d = 3) &
d−1 )

Specht-Block Construction

Earlier Slater blocks σΛk (Cd ) are restricted to k ≤ d vertices because Λd+1 (Cd ) = {0}. To overcome
the C4 (d = 3) and C5 (d = 4) bottlenecks while preserving chord-safety and maximally mixed
single-site marginals, we work in the hook Schur–Weyl sector λ = (2, 1d−1 ) ⊢ d + 1, which has
ℓ(λ) = d rows and SU (d) multiplicity dim V(2,1d−1 ) = d (the defining fundamental representation of
SU (d) tensored with det).
d−1

Theorem 3.1 (Universal S (2,1 ) Density-Matrix Formula). Let d ≥ 3 and let R ∈ R(d+1)×(d+1)
be any real symmetric positive semidefinite matrix satisfying R1 = 0 and Tr(R) = 1. Then there
exists an explicit SU (d)-invariant density matrix ρR on (Cd )⊗(d+1) such that:
6


(i) Every single-site reduced density matrix is maximally mixed: Tr−u (ρR ) = d1 Id for all u ∈
{0, . . . , d}. Consequently, any external edge linking u to a vertex in another independent block
has exact energy d−1
2d .
(ii) For every pair of distinct vertices u, v ∈ {0, . . . , d},
Tr(ρR huv ) = 1 −

Ruu + Rvv − 2Ruv
.
2

(9)

L
Proof. By Schur–Weyl duality, (Cd )⊗(d+1) ∼
= λ⊢d+1, ℓ(λ)≤d S λ ⊗ Vλ , where Sd+1 acts on the Specht
modules S λ and SU (d) acts on the irreducible modules Vλ . For λ = (2, 1d−1 ), the Specht module is
Pd
d−1
S (2,1 ) ∼
= sgn ⊗Hstd , where Hstd = {x ∈ Rd+1 : i=0 xi = 0} carries the standard permutation
representation of Sd+1 by coordinate permutation matrices Pσ . Since R1 = 0, R restricts to a
positive semidefinite operator of trace 1 on Hstd . Define ρR on the (2, 1d−1 )-isotypic component by
ρR := R|Hstd ⊗

IV(2,1d−1 )
d

,

and zero on all other Schur–Weyl sectors. Then ρR ⪰ 0, Tr(ρR ) = Tr(R)·1 = 1, and U ⊗(d+1) ρR (U † )⊗(d+1) =
ρR for all U ∈ SU (d). By Schur’s lemma, every single-site marginal Tr−u (ρR ) commutes with
SU (d) and has trace 1, so Tr−u (ρR ) = d1 Id . For any transposition τuv = (u v), SWAPuv acts
d−1
on S (2,1 ) ⊗ V(2,1d−1 ) as −Puv |Hstd ⊗ I. Since R1 = 0 implies TrHstd (RPuv ) = TrRd+1 (RPuv ) =
Tr(R) − Ruu − Rvv + 2Ruv = 1 − (Ruu + Rvv − 2Ruv ), we obtain
Tr(ρR huv ) =

1 + TrHstd (RPuv )
Ruu + Rvv − 2Ruv
= 1−
.
2
2

Proposition 3.2 (Three Exact Rational Chord-Safe Blocks). Applying Theorem 3.1 to the following
exact rational PSD matrices (full Gram-SOS certificates printed in Appendix A and verified in
Lean 4) yields:
(a) (C4 block in SU (3)). RC4 = 14 (v1 v1⊤ + v2 v2⊤ ) with v1 = (1, 0, −1, 0)⊤ , v2 = (0, 1, 0, −1)⊤ gives
5
Tr(ρRC4 he ) = 34 on all 4 cycle edges (total energy 3, surplus 12
per edge) and 12 > 13 on both
chords (0, 2), (1, 3).
1
(b) (P4 block in SU (3)). RP4 = 148
vv ⊤ with v = (7, 5, −5, −7)⊤ gives path-edge energies
1
73 49 73
195
121
19 19 25
74 , 74 , 74 (total 74 , surplus 74 across the 3 path edges) and chord energies 37 , 37 , 74 > 3 on
(0, 2), (1, 3), (0, 3).
(4)

3
4
4 3
(c) (C5 block in SU (4)). The circulant matrix RC5 = circ( 15 , 50
, − 25
, − 25
, 50 ) (strictly PD on
⊤
Hstd via exact integer rank-4 LDL with scale L5 = 819000) gives Tr(ρR(4) he ) = 43
50 on all 5
C5

97
2
16
3
cycle edges (total 43
10 , equivalent Slater capture 125 = 0.776 > 3 ) and 25 = 0.64 > 8 on all 5

chords.
Remark 3.3. Within the S (2,1,1,1) √
sector of SU (4), the optimal circulant
state for C5 is Ruv =
√
2π(u−v)
15+ 5
15− 5
1
), attaining energy 4 ≈ 4.30902 with chords 20 ≈ 0.63820 (matching exact
5 cos(
5
(4)

diagonalization of H (4) (C5 )); our rational certificate RC5 achieves 4.30000 in pure Q. Similarly,
√

2
the exact chord-safe optimum for P4 in S (2,1,1) is 13
6 + 3 ≈ 2.63807, closely approximated by our
rank-1 rational state RP4 at 195
74 ≈ 2.63514.

3.2

Half-Integral 2-Matching Decomposition (MA /MB ) and Proofs of Theorems 1.1 and 1.2

Consider the fractional simple 2-matching linear program
nX
o
X
W2frac (G) := max
we xe : 0 ≤ xe ≤ 1,
xe ≤ 2 ∀v ∈ V .
e∋v

e∈E

7


By Balinski’s theorem for capacitated fractional
b-matchings ([17, Theorem 30.2], applied to the
P
capacitated polytope {x : 0 ≤ xe ≤ 1,
x
≤ 2}), every extreme point x∗ is half-integral,
e
e∋v
1
∗
3
xe ∈ {0, 2 , 1}, and can be found in O(n ) time. Indeed, let Efrac := {e : 0 < x∗e < 1}. Because
every edge in E1 := {e : x∗e = 1} is fixed at its upper capacity 1, the residual degree capacities
b′ (v) := 2 − degE1 (v) ∈ {0, 1, 2} are integers; any even cycle or maximal fractional path between
two degree-1 (or non-tight) endpoints in Efrac would admit an alternating ±ε feasible perturbation
contradicting extremality, and a degree-≥ 3 vertex in Efrac would leave two odd cycles connected
by a path admitting a ±ε/ ± 2ε perturbation. Thus every connected component of Efrac is a
single vertex-disjoint odd cycle Oj of length Lj = 2kj + 1 ≥ 3 with x∗e = 1/2 on all e ∈ Oj (so
1
Efrac = E1/2
S), every vertex v ∈ V (Oj ) has degE1 (v) ≤ 1 (since 2 · 2 + degE1 (v) ≤ 2), and every
vertex v ∈
/ j V (Oj ) has degE1 (v) ≤ 2.
Lemma 3.4 (MA /MB Decomposition and 6/7 Simple 2-Matching Integrality). Given any halfintegral extreme point x∗ = (E1 , E1/2 ):
 Let MA be the random simple 2-matching formed by taking all of E1 together with an
independent uniform random 1-matching of size kj inside each odd cycle Oj (so each edge of
k
Oj is included with probability 2kjj+1 ). Every vertex has degree ≤ 2 in MA .
 Let MB be the deterministic simple 2-matching formed
by taking all edges of every odd cycle
S
Oj together with all edges of E1 not incident to j V (Oj ).

In particular, 67 E[w(MA )] + 17 w(MB ) ≥ 67 W2frac (G), proving W2simple (G) ≥ 67 W2frac (G) for every
weighted graph G.
Proof. Every edge e ∈ E1 (x∗e = 1) has total weight ≥ 76 · 1 + 17 · 0 = 67 x∗e . Every edge e ∈ Oj
k
(x∗e = 21 , kj ≥ 1) has total weight 76 · 2kjj+1 + 17 · 1 ≥ 76 · 13 + 17 = 37 = 67 x∗e .
Lemma 3.5 (All-Cycle Chord-Safe Partition Bounds for d = 3 and d = 4). Let M be any simple
2-matching (a disjoint union of paths and cycles).
(a) (d = 3). Using chord-safe blocks from {Λ1 , Λ2 , Λ3 , ρRC4 , ρRP4 } with a uniform random shift
on each component of M , every edge e ∈ M achieves expected energy surplus E[⟨he ⟩] − 31 ≥ 25
(and ≥ 23 on C3 , ≥ 49 on every path), while every edge e ∈
/ M achieves ≥ 13 .
(b) (d = 4). Using chord-safe blocks from {Λ1 , Λ2 , Λ3 , Λ4 , ρR(4) } with a uniform random shift on
C5

5
each component of M , every edge e ∈ M achieves expected surplus E[⟨he ⟩] − 83 ≥ 58 · 32 = 12
5
5
97
3
(and 8 · 1 on C3 , C4 ; 8 · 125 on C5 ), while every edge e ∈
/ M achieves ≥ 8 .

Proof. For any path P with edges (v0 , v1 ), . . . , (vL−1 , vL ), choosing an offset r ∈ {0, . . . , d − 1}
uniformly at random and partitioning P at indices ≡ r (mod d) puts each edge inside a Λk (k ≤ d)
2 2
4
2
3
2
block with probability exactly d−1
d , yielding surplus 3 · 3 = 9 > 5 for d = 3 and capture 4 > 3 for
d = 4.
For any cycle CL (L ≥ 3) with d = 3, averaging over all L cyclic rotations gives every edge the
mean cycle surplus:
 L = 3: one Λ3 block gives surplus 23 > 52 .
5
 L = 4: one ρRC4 block gives surplus (3 − 43 )/4 = 12
> 52 .
2
4
2
 L = 3q (q ≥ 2): q blocks of Λ3 give 2q
3q · 3 = 9 > 5 .
2q+1 2
 L = 3q + 2 (q ≥ 1): q blocks of Λ3 plus one Λ2 give 3q+2
· 3 ≥ 35 · 23 = 25 .

 L = 3q + 4 (q ≥ 1, i.e. L = 7, 10, . . . ): q blocks of Λ3 plus one ρRP4 block give mean surplus
4
q+ 121
3
74

3q+4

659
≥ 1554
= 0.42407 > 25 (strictly increasing in q since 34 > 65 ).

8


For d = 4 and any cycle CL (L ≥ 3), the equivalent Slater capture (surplus divided by 58 ) is 1 for
97
L ∈ {3, 4} (Λ3 , Λ4 ); 125
= 0.776 > 23 for L = 5 (ρR(4) ); and for L = 4q + r ≥ 6, using q blocks of Λ4
C5

plus one Λr (r ∈ {0, 1, 2, 3}) captures 3q+max(0,r−1)
≥ 23 (tight at L = 6 and L = 9). Chord-safety
4q+r
of every block follows from Proposition 3.2 and Λk antisymmetry, and external edges achieve exact
d−1
2d by Theorem 3.1(i).
Proof of Theorem 1.2. Solve the fractional 2-matching LP to get a half-integral extreme point x∗ .
Applying Lemma 3.5(b) to MA with probability p = 9/10 and to MB with probability 1 − p = 1/10,
every edge e achieves expected surplus at least (5/8) · (3/5) x∗e :
 e ∈ E1 (x∗e = 1): ≥ (9/10) · (2/3) = 18/30 = 3/5.


 e ∈ O3 = K3 (x∗e = 1/2): ≥ 2 (9/10) · (1/3) · (2/3) + (1/10) · 1 = 2(2/10 + 1/10) = 3/5.

 e ∈ O5 = C5 (x∗e = 1/2): ≥ 2 (9/10) · (2/5) · (2/3) + (1/10) · (97/125) = 794/1250 > 3/5.

 e ∈ O2k+1 (k ≥ 3, x∗e = 1/2): ≥ 2 (9/10) · (3/7) · (2/3) + (1/10) · (2/3) = 68/105 > 3/5.
Thus E[Tr(H (4) (G)ρ)] ≥ (3/8)W (G) + (5/8) · (3/5)W2frac (G) = (3/8)W (G) + (3/8)W2frac (G). Since
scaling any fractional 3-matching by 2/3 gives a fractional 2-matching, W2frac (G) ≥ (2/3)W3frac (G),
whence E[Tr(H (4) (G)ρ)] ≥ (3/8)W (G)+(1/4)W3frac (G). Comparing with star monogamy OPT(4) (G) ≤
+(1/4)X
(1/2)W (G) + (1/2)W3frac (G) and 0 ≤ W3frac (G) ≤ W (G) yields (3/8)W
(1/2)W +(1/2)X ≥ min(3/4, 5/8) =
5/8.
Proof of Theorem 1.1. Applying Lemma 3.5(a) to MA with probability p = 10
11 and to MB with
1
probability 11
gives expected surplus per unit of x∗e :
10 2
4
 e ∈ E1 (x∗e = 1): ≥ 11
· 5 = 11
.


1 2
1
2
4
2
6
4
 e ∈ O3 = K3 (x∗e = 12 ): ≥ 2 10
11 · 3 · 5 + 11 · 3 = 2 33 + 33 = 2 · 33 = 11 .

k
1 2
 e ∈ O2k+1 (k ≥ 2, x∗e = 12 ): since 2k+1
≥ 25 , the surplus per unit of x∗e is ≥ 2 10
· 25 · 52 + 11
·5 =
11

8
2
4
2 55
+ 55
= 2 · 10
55 = 11 .
Hence our d = 3 block algorithm produces a random state ρblk with

X 1


4 frac
4
1
∗
(3)
we
+
max(0, 2he − 1) ,
E Tr(H (G)ρblk ) ≥ W (G) + W2 (G) ≥
3
11
3 11
e∈E

(3)

where (X ∗ , h∗ , y ∗ ) is an optimal solution of SDPStar (G) (by Lemma 2.1(ii)). Simultaneously, Frieze–
∗
P
(3)
e
Jerrum rounding of X ∗ produces a classical state ρFJ with E[Tr(H (3) (G)ρFJ )] = e∈E we EFJ 1−3h
.
4
9384
Our hybrid algorithm outputs ρFJ with probability λ = 100000 and ρblk with probability 1 − λ. Its
edgewise guarantee at h ∈ [0, 1] is governed by


1
4
67079
(3) 1 − 3h
F (h) := λ EFJ
+ (1 − λ)
+
max(0, 2h − 1) − α3 h,
α3 :=
.
4
3 11
100000

(3)
By Proposition 2.2, EFJ 1−3h
is strictly concave on [0, 1], while max(0, 2h − 1) is affine on [0, 12 ]
4
1
and affine on [ 2 , 1]. Therefore F (h) is strictly concave on [0, 12 ] and strictly concave on [ 12 , 1], so
F (h) ≥ 0 on all h ∈ [0, 1] iff F (0) ≥ 0, F ( 12 ) ≥ 0, and F (1) ≥ 0. Using the zero-float Machin–
(3)

(3)

Maclaurin rational lower bounds certified in Appendix A (EFJ (1/4) ≥ 286382
, EFJ (−1/8) ≥ 355310
,
106
106
(3)

EFJ (−1/2) ≥ 418004
), exact integer arithmetic verifies F (0) > 0.3289, F ( 12 ) > 6.2 × 10−7 > 0,
106
and F (1) > 1.5 × 10−6 > 0. Summing we F (h∗e ) ≥ 0 over e ∈ E yields E[Tr(H (3) (G)ρ)] ≥
(3)
(3)
(α3 + 6.2 × 10−7 ) SDPStar (G) at an exact SDP optimum (since SDPStar (G) ≤ W (G)). Because
the maximally mixed state (I/3)⊗n is strictly interior feasible for (5) (with X = In ≻ 0, he = 1/3,
9


(a) Concave Minimax Certification (λ = 0.09384)

0.6
0.5

0.78

(1, 0.6708)

(3) (h) = 1 + 4 (2h − 1)
Eblock
+
3 11

Pointwise approximation ratio

Expected edge energy

0.7

EFJ(3)(h) (Plackett closed form)
(3)
Hybrid λEFJ(3) + (1 − λ)Eblock
Certified α3h (α3 = 0.67079)
Barrier 23 h

0.4
0.3

(1/2, 0.3354)

0.2
0.1
0.0
0.0

(b) Breaking the 2/3 Barrier Across All h
Our Hybrid (min = 0.67079 > 2/3)
Our d = 3 Blocks alone (c3 = 4/11)
Prior 2-Matching Slater (17/27 ≈ 0.6296)
2/3 = 0.66667 barrier

0.76
0.74
0.72
0.70
0.68
0.66
0.64
0.62

0.2

0.4

0.6

SDP edge value h ∈ [0, 1]

0.8

1.0

0.4

0.5

0.6

0.7

0.8

SDP edge value h ∈ [0.4, 1]

0.9

1.0

Figure 1: Exact minimax certification of Theorem 1.1 (α3 ≥ 67079/100000 > 2/3). (a) The strictly
(3)
(3)
concave hybrid curve λEFJ (h) + (1 − λ)Eblock (h) lies strictly above α3 h across all h ∈ [0, 1], certified
solely at the three vertices h ∈ {0, 12 , 1}. (b) Pointwise ratio comparison breaking the 2/3 barrier
uniformly over [0, 1].
(3)

ye = 0, satisfying all box and star inequalities with strict slack), we have SDPStar (G) ≥ 13 W (G),
and standard polynomial-time interior-point methods (taking poly(n, log(1/δ)) iterations) return a
strictly feasible iterate (X̃, h̃, ỹ) with X̃ ≻ 0 (admitting an exact Cholesky factorization), exact
unit diagonal X̃uu = 1, exact box/star feasibility, and objective within additive error δW (G) of
(3)
SDPStar (G) (equivalently, any δ-approximately feasible iterate is restored to exact strict feasibility
via convex combination (1 − η)(X̃, h̃, ỹ) + η(In , 13 1, 0) with η = O(nδ), perturbing the objective
by O(nδ)W (G)). Choosing δ so that the total additive objective loss is at most 10−7 W (G) ≤
(3)
3 × 10−7 SDPStar (G) absorbs all solver and feasibility-restoration tolerances inside the 6.2 × 10−7
67079
relative slack, preserving the exact unconditional guarantee E[Tr(H (3) (G)ρ)] ≥ 100000
OPT(3) (G)
(Figure 1). Note that for any sampled state, its exact energy is computable in O(|E|) time via
Theorem 3.1, so standard repetition achieves (α3 − ε) OPT(3) (G) with high probability.
4
Remark 3.6 (Limits of the Hybrid SDP Method and Integrality Gap). For c3 = 11
, the exact
1
minimax optimum over h ∈ [0, 1] is 0.67079134 (tight simultaneously at h = 2 and h = 1),
so our certified rational bound 0.67079 is within 1.4 × 10−6 of the method’s exact limit. Even
5
if the C4 surplus ceiling c3 = 12
were achieved uniformly across all half-integral flowers, the
(3)

same hybrid against SDPStar reaches 0.67646, bounded above by the h = 12 Frieze–Jerrum ratio
(3)

(3)

EFJ (−1/8)/(1/2) ≈ 0.71062. Meanwhile, on K2,2 = C4 and K3,3 at d = 3, SDPStar gives 4 and 7.5
whereas OPT(3) equals 3 and 6 (Theorem 1.4(a)), illustrating an integrality gap of at most 0.75
already on 4-cycles.

4

The Local-Block Barrier and Arboricity Dichotomy (Proof of
Theorem 1.3)

Proof of Theorem 1.3. Part (a) (High-Girth Barrier). Let G = (V, E) be an unweighted
(d − 1)-regular graph (2|E| = (d − 1)n) with girth(G) > k (which exists for all d ≥ 3 and k ≥ 2 by
1
Erdős–Sachs [3] and explicit Ramanujan constructions [13]). Consider X := In − d−1
AG , where AG
is the adjacency matrix of G. Since G is (d − 1)-regular, λmax (AG ) = d − 1, so X ⪰ 0. Its entries
1
1
1
satisfy Xuu = 1, Xuv = − d−1
for (u, v) ∈ E, and XuvP= 0 ∈ [− d−1
, d+1
] for non-edges. By (3),
every edge has he = 1 and ye = 2he − 1 = 1, satisfying e∋v ye = deg(v) = d − 1. Thus (X, 1, 1) is
(d)

(d)

(d)

feasible for SDPStar (G), proving SDP1 (G) = SDPStar (G) = |E|.
10


Now
Nr let V = C1 ⊔ · · · ⊔ Cr be any partition into disjoint blocks of size |Ca | ≤ k, and let
ρ =
a=1 ρCa be any block-factorized quantum state. Because girth(G) > k, every induced
subgraph G[Ca ] is acyclic,
Pr hence has at most
Pr |Ca | − 1 edges. Therefore the number of internal
edges satisfies Ein = a=1 |E(G[Ca ])| ≤ a=1 (|Ca | − 1) = n − r < n. Every internal edge has
Tr(ρhe ) ≤ 1, whereas every cross-block edge (u, v) ∈ Ca × Cb (a ̸= b) has separable marginal ρu ⊗ ρv ,
so Tr((ρu ⊗ ρv ) SWAP) = Tr(ρu ρv ) ≥ 0 and Tr(ρhe ) ≤ 12 . Combining with 2|E| = (d − 1)n gives


1
|E| + Ein
|E| + n
1
1
|E|.
Tr(H (d) (G)ρ) ≤ Ein · 1 + (|E| − Ein ) · =
≤
=
+
2
2
2
2 d−1
If moreover |Ca | ≤ d and each ρCa = σΛ|Ca | (Cd ) (so cross-block edges have exact energy d−1
2d ), then
d−1
d−1
2
|Ca | − 1 ≤ d |Ca | implies Ein ≤ d n = d |E|, yielding


d−1
d+1 2
1
1
1
(d)
|E|.
Tr(H (G)ρ) ≤
|E| +
· |E| =
+
+
2d
2d
d
2 2d d2
Part (b) (Arboricity Dichotomy). Let G = (V, E, w) have arboricity a ≥ 1, so E =
T1 ⊔ · · · ⊔ Ta is a partition into a forests (computable in polynomial time via matroid union [17]).
frac (G). Restricting x∗ to each
Let x∗ be an optimal fractional (d − 1)-matching of G of weight Wd−1
forest Ti produces a feasible fractional (d − 1)-matching on Ti . Because every forest is bipartite, its
simple (d − 1)-matching polytope is integral; hence
P each Ti ∗contains an integral subforest Fi ⊆ Ti
of maximum degree ∆(Fi ) ≤ d − 1 with w(Fi ) ≥ e∈Ti we xe . By averaging, the heaviest subforest
frac (G). Root each tree of F ∗ arbitrarily and partition its edges by the
Fi∗ satisfies w(Fi∗ ) ≥ a1 Wd−1
i
depth parity of the parent endpoint: edges whose parent is at even depth form vertex-disjoint stars
of size ≤ ∆(Fi∗ ) + 1 ≤ d, and similarly for odd depth. Taking the heavier parity class places at
1
frac (G) weight inside vertex-disjoint Slater blocks of size ≤ d. The resulting
least 12 w(Fi∗ ) ≥ 2a
Wd−1
state ρ achieves
d−1
d + 1 frac
Tr(H (d) (G)ρ) ≥
W (G) +
W (G).
2d
4ad d−1
frac (G) and minimizing over W frac (G)/W (G) ∈ [0, 1] yields
Dividing by OPT(d) (G) ≤ 12 W (G) + 12 Wd−1
d−1


1 1
1
2a − 1
Tr(H (d) (G)ρ)
(d − 1)/(2d) d − 1 d + 1
,
+
= min 1 − , +
−
.
≥ min
1/2
2d
4ad
d 2 4a
4ad
OPT(d) (G)
Remark 4.1 (Open Thermodynamic Question). Theorem 1.3(a) proves an unconditional 12 +O(1/d)
(d)

barrier for all local-block states of size < girth(G) against SDPStar (Figure 2(b)). Determining
whether the true ground-state energy density limd→∞ limn→∞ OPT(d) (G(n, d − 1))/|E| of random
(d − 1)-regular graphs converges to 1/2 or remains strictly above 1/2 is an open problem connecting
quantum approximation algorithms to large-N SU (N ) spin liquids.

5

Exact SU (d) Complete Bipartite Spectra (Proof of Theorem 1.4)

P
For Ka,b with bipartition L⊔R (|L| = a, |R| = b), let CS := {i,j}⊂S SWAPij denote the symmetric1
group Casimir on S. Then H (d) (Ka,b ) = ab
2 I − 2 (CL∪R − CL − CR ). By Schur–Weyl duality, CS
acts on any Specht module S λ (λ ⊢ |S|) as the content scalar
d
X λi  X λ′ 
1X
j
c(λ) =
−
λi (λi − 2i + 1),
(10)
=
2
2
2
i≥1

i=1

j≥1

S

where λ′ denotes the conjugate partition (column lengths). Because S µ ⊗ S ν occurs in ResSa+b
(S λ )
a ×Sb
iff the Littlewood–Richardson coefficient cλµ,ν > 0 and S λ occurs in (Cd )⊗(a+b) iff ℓ(λ) ≤ d, we have
OPT(d) (Ka,b ) =


ab 1
+
max
c(µ) + c(ν) − c(λ) .
2
2 µ⊢a, ν⊢b, λ⊢a+b
ℓ(λ)≤d, cλ
µ,ν >0

11

(11)


Proof of Theorem 1.4(a) (GL(3) Rigidity on Ka,b and Km,m ). Let u = (u1 , u2 , u3 ) ⊢ a, v = (v1 , v2 , v3 ) ⊢
b, and λ = (λ1 , λ2 , λ3 ) ⊢ a + b satisfy cλu,v > 0. Tensoring with det−u3 ⊗ det−v3 in GL(3)
replaces (u, v, λ) by the 2-row partitions u′ = (u1 − u3 , u2 − u3 , 0) ⊢ mu := a − 3u3 and
v ′ = (v1 − v3 , v2 − v3 , 0) ⊢ mv := b − 3v3 , and λ′ = λ − (u3 + v3 , u3 + v3 , u3 + v3 ) ⊢ mu + mv , with
′
cλu′ ,v′ = cλu,v > 0. To evaluate the shift explicitly from (10), observe that shifting any 3-row partition
P
µ = (µ′1 + k, µ′2 + k, k) by a constant k changes c(µ) = 12 3i=1 µi (µi − 2i + 1) by
3

1X
3
c(µ) − c(µ ) =
2kµ′i + k 2 + k(1 − 2i) = k|µ′ | + k 2 − 3k.
2
2
′

i=1

Applying this identity with (ku , |µ′ |) = (u3 , mu ), (kv , |ν ′ |) = (v3 , mv ), and (kλ , |λ′ |) = (u3 + v3 , mu +
mv ), the linear −3k terms cancel identically (−3u3 − 3v3 + 3(u3 + v3 ) = 0) and we obtain
c(u) + c(v) − c(λ) = c(u′ ) + c(v ′ ) − c(λ′ ) − u3 mv − v3 mu − 3u3 v3 ≤ c(u′ ) + c(v ′ ) − c(λ′ ).
It therefore suffices to prove c(u′ ) + c(v ′ ) − c(λ′ ) ≤ max(mu , mv ) for any 2-row partitions u′ =
′
(u′1 , x, 0) ⊢ mu and v ′ = (v1′ , y, 0) ⊢ mv with cλu′ ,v′ > 0. By symmetry between u′ and v ′ , assume
without loss of generality that v1′ ≥ u′1 (making no assumption on the order of mu and mv ). Set
′
q1 := v1′ − u′1 ≥ 0 and r1 := u′1 − x ≥ 0. By Weyl’s eigenvalue inequalities for GL(3) [8], cλu′ ,v′ > 0
implies λ′1 ≥ v1′ and λ′3 ≤ min(x + y, u′1 ). We split into three exhaustive cases on x and y:
 Case I (x ≥ y). Set d := x − y ≥ 0, s := λ′1 − v1′ ≥ 0, and t := (x + y) − λ′3 ≥ 0; then
u′1 = y + d + r1 , v1′ = y + d + r1 + q1 , λ′1 = y + d + r1 + q1 + s, λ′2 = y + d + r1 − s + t, and
λ′3 = 2y+d−t. Direct expansion of c(u′ )+c(v ′ )−c(λ′ ) via (10) gives mu −(c(u′ )+c(v ′ )−c(λ′ )) =
s2 − st + t2 + s(q1 + 1) + t(r1 − y + 1) + y(y + d − 1), and multiplying by 4 completes the
square identically (Lean 4: gl3 unequal case1 nonneg):

4∆I = (2s − t)2 + (2y − t − 1)2 + (2t2 + 2t − 1) + 4(tr1 + q1 s + s + yd).
If t ≥ 1 (an integer), 2t2 + 2t − 1 ≥ 3 > 0; if t = 0, then (2y − 1)2 − 1 = 4y(y − 1) ≥ 0 for
every integer y ≥ 0. Hence ∆I ≥ 0, so c(u′ ) + c(v ′ ) − c(λ′ ) ≤ mu ≤ max(mu , mv ).
 Case IIa (y > x and y − x ≤ r1 ). Set d := y − x ≥ 1, p̃1 := r1 − d ≥ 0, s := λ′1 − v1′ ≥ 0,
and t := (x + y) − λ′3 ≥ 0; then u′1 = x + d + p̃1 , v1′ = x + d + p̃1 + q1 , λ′1 = v1′ + s,
λ′2 = u′1 −s+t, λ′3 = 2x+d−t, and direct expansion via (10) gives mv −(c(u′ )+c(v ′ )−c(λ′ )) =
s2 − st + t2 + s(q1 + 1) + t(p̃1 − x + 1) + x(x + d − 1) + q1 , whence multiplying by 4 yields

4∆IIa = (2s − t)2 + (2x − t − 1)2 + (2t2 + 2t − 1) + 4(tp̃1 + q1 s + s + q1 + xd) ≥ 0
by the exact same argument on t = 0 vs. t ≥ 1. Hence c(u′ ) + c(v ′ ) − c(λ′ ) ≤ mv ≤
max(mu , mv ).
 Case IIb (y > x and y − x > r1 ). Write y − x = r1 + δ with δ ≥ 1. Since v1′ ≥ y = u′1 + δ,
we have q1 = v1′ − u′1 = δ + p2 with p2 ≥ 0. Using the sharper Weyl inequality λ′3 ≤ u′1 ,
set s := λ′1 − v1′ ≥ 0 and τ := u′1 − λ′3 ≥ 0; then λ′2 = x + y − s + τ . Direct expansion of
∆IIb := mv − (c(u′ ) + c(v ′ ) − c(λ′ )) via (10) gives s2 − sτ − sx + τ 2 + τ x + x2 + δτ + δx + 2δ +
p2 s + p2 + r1 x + s + τ , and writing the quadratic form as 12 [(s − τ )2 + (s − x)2 + (τ + x)2 ]
yields (Lean 4: gl3 unequal case2b nonneg)

∆IIb =

1
1
1
(s − τ )2 + (s − x)2 + (τ + x)2 + δτ + δx + 2δ + p2 s + p2 + r1 x + s + τ ≥ 0.
2
2
2

Hence c(u′ ) + c(v ′ ) − c(λ′ ) ≤ mv ≤ max(mu , mv ).
In all three exhaustive cases c(u)+c(v)−c(λ) ≤ max(mu , mv ) ≤ max(a, b), proving OPT(3) (Ka,b ) ≤
ab+max(a,b)
. For a = b = m, equality OPT(3) (Km,m ) = m(m+1)
is attained by u = v = (m, 0, 0) and
2
2
2
⊗2m
λ = (m, m, 0) (which already lives in (C )
).
12


Proof of Theorem 1.4(b) (Exact All-d Law on Kd−1,d−1 ). Let m := d − 1 ≥ 1.
Constructive lower bound. If m = 2r is even, take µ = ν = (2r ) and λ = (22r ) (which has
2r = m < d rows and cλµ,ν = 1 by vertical stacking): c(µ) = c(ν) = r(2 − r), c(λ) = 2r(2 − 2r),
2

2

2

/2
giving c(µ) + c(ν) − c(λ) = 2r2 = m2 and OPT(d) (Km,m ) ≥ m +m
= 34 m2 . If m = 2r + 1 is
2
r
2r
2
odd, take µ = ν = (2 , 1) and λ = (2 , 1 ) (which has 2r + 2 = m + 1 = d rows and cλµ,ν = 1):
2
c(µ) = c(ν) = r − r2 , c(λ) = −4r2 − 1, giving c(µ) + c(ν) − c(λ) = 2r2 + 2r + 1 = m 2+1 and
2

2

OPT(d) (Km,m ) ≥ m +(m2 +1)/2 = ⌈ 43 m2 ⌉.
Upper bound via column conjugation and Karamata truncation. Let µ, ν ⊢ m and λ ⊢ 2m satisfy
ℓ(λ) ≤ d = m + 1 and cλµ,ν > 0. Passing to conjugate partitions µ′ , ν ′ ⊢ m and λ′ ⊢ 2m (where
′
λ′1 = ℓ(λ) ≤ m + 1 and cλµ′ ,ν ′ = cλµ,ν > 0), (10) becomes
c(µ) + c(ν) − c(λ) = c(λ′ ) − c(µ′ ) − c(ν ′ ) =

X
∥λ′ ∥2 − ∥µ′ ∥2 − ∥ν ′ ∥2
(j − 1)(λ′j − µ′j − νj′ ).
−
2
j≥1

By the standard Littlewood–Richardson
dominance inequality [7], λ′ ⪯ z := µ′ + ν ′ , meaning every
Pk
partial
sum Sk := j=1 (µ′j + P
νj′ − λ′j ) ≥ 0 for all k ≥ 1 (with S∞ = 0). Summation by parts gives
P
′
′
′
j≥1 (j − 1)(λj − µj − νj ) =
k≥1 Sk ≥ 0, so

2 c(µ) + c(ν) − c(λ) ≤ ∥λ′ ∥2 − ∥µ′ ∥2 − ∥ν ′ ∥2 .

(12)

Let a := µ′1 ∈ [0, m] and b := ν1′ ∈ [0, m], assuming WLOG b ≤ a. We split into two regimes:
 Regime 1 (a + b ≤ m + 1). Since λ′ ⪯ z = µ′ + ν ′ and x 7→ x2 is convex, Karamata’s
inequality gives ∥λ′ ∥2 ≤ ∥z∥2 , so (12) yields
+ c(ν) − c(λ)) ≤ 2⟨µ′ , ν ′ ⟩. For every j ≥ 2,
P 2(c(µ)
′
′
′
′
′
µj ≤ min(a, m − a), so ⟨µ , ν ⟩ = ab + j≥2 µj νj ≤ ab + min(a, m − a)(m − b). If 2a ≤ m,
then 2(ab + a(m − b)) = 2am ≤ m2 . If 2a ≥ m, then we have the exact identity (Lean 4:
kdd regime1 large a)

2 ab + (m − a)(m − b) = m2 + (m − a − b)2 − (a − b)2 .

When a + b ≤ m, 0 ≤ m − a − b ≤ a − b (as 2a ≥ m), so (m − a − b)2 − (a − b)2 ≤ 0.
When a + b = m + 1, (m − a − b)2 = 1; if m is even, a + b is odd so a − b ≥ 1 and
1 − (a − b)2 ≤ 0 = m mod 2; if m is odd, 1 − (a − b)2 ≤ 1 = m mod 2.
 Regime 2 (a+b ≥ m+1). Define the truncated vector z̃ := (m+1, z1 +z2 −m−1, z3 , z4 , . . . ).
Because z1 + z2 ≤ 2m, we have z̃2 ≤ m − 1 < m + 1 = z̃1 , and because z1 = a + b ≥ m + 1,
we have
z2 P
≥ z3 ≥ . . . ; P
thus z̃ is a valid partition of 2m. Moreover, λ′1 ≤ m + 1 = z̃1
Pk z̃2 ≥
k
′
and j=1 λj ≤ j=1 zj = kj=1 z̃j for all k ≥ 2, so λ′ ⪯ z̃. By Karamata’s inequality,
∥λ′ ∥2 ≤ ∥z̃∥2 = ∥z∥2 −2(z1 −m−1)(m+1−z2 ). Since z2 = µ′2 +ν2′ ≤ (m−a)+(m−b) = 2m−z1 ,
we have m + 1 − z2 ≥ z1 − m + 1 > 0, and also ⟨µ′ , ν ′ ⟩ ≤ ab + (m − a)(m − b). Substituting
into (12) yields the exact identity (Lean 4: kdd regime2 karamata truncation)

∥λ′ ∥2 −∥µ′ ∥2 −∥ν ′ ∥2 ≤ 2 ab+(m−a)(m−b)−(z1 −m−1)(z1 −m+1) = m2 +2−(z1 −m)2 −(a−b)2 .

If z1 ≥ m + 2, then (z1 − m)2 ≥ 4, so RHS ≤ m2 − 2 < m2 . If z1 = m + 1, then (z1 − m)2 = 1,
and by the same parity argument as Regime 1, 1 − (a − b)2 ≤ m mod 2.
In both regimes 2(c(µ) + c(ν) − c(λ)) ≤ m2 + (m mod 2) = 2⌈m2 /2⌉, hence OPT(d) (Km,m ) ≤
m2 +⌈m2 /2⌉
= ⌈ 43 m2 ⌉ (Figure 2(a)).
2

13


(b) Local-Block Barrier vs. Arboricity Dichotomy
0.90

1.00

0.85

0.95

0.80

0.90
0.85
0.80
Star monogamy upper bound (1.000)
Exact OPT(H (d)(Kd − 1, d − 1))/(d − 1)2
Asymptotic limit 3/4 = 0.750

0.75
0.70
2

4

6

8

10

Local dimension d

12

Approximation ratio αd

Normalized ground-state energy OPT/|E|

(a) Exact Kd − 1, d − 1 Law: ⌈ 34 (d − 1)2⌉ vs Star Bound

1.05

Any size-k < girth block barrier 12 + d −1 1
Size- ≤ d Slater barrier 12 + 21d + d1
Prior 2-matching Slater (αdprev)
Forests (a = 1): 34 − 41d → 0.75
Arboricity a = 2: 58 − 83d → 0.625
New records (α3 ≥ 0.6708, α4 ≥ 0.625)
2

0.75
0.70
0.65
0.60
0.55
0.50

14

4

6

8

10

Local dimension d

12

14

16

Figure 2: (a) Exact ground-state energy density OPT(d) (Kd−1,d−1 )/(d−1)2 = ⌈ 34 (d−1)2 ⌉/(d−1)2 →
3
4 vs. Jucys–Murphy star monogamy (1.000). (b) High-girth (d − 1)-regular local-block barriers
1
1
( 12 + d−1
for any size-k < girth block state; 12 + 2d
+ d12 for size-≤ d Slater blocks) contrasted with
our new records (α3 ≥ 0.6708, α4 ≥ 0.625) and the positive arboricity dichotomy (a = 1, 2).

6

Dual Zero-Float and Lean 4.36.0 Formal Verification

Every numerical inequality, rational density matrix, concavity bound, cycle decomposition, and bipartite identity in this paper is independently certified by two machine-checked artifacts archived in the
public MIT companion repository https://github.com/lluiseriksson/quantum-max-d-cut-breaking-two-t
(tag v1.0.0, GitHub Actions CI passing):
1. AST-Audited Zero-Float Python Verifier (verify zero float.py): Uses strictly
standard-library fractions.Fraction and math.isqrt arithmetic (ast, fractions, math.isqrt,
sys only; self-audited via Python’s AST for zero float literals and zero float() calls). It
derives a 10+-digit rational enclosure for π from Machin’s alternating Gregory–Leibniz series,
bounds arcsin(x) and arcsin2 (x) via exact geometric tails on |x| ≤ 1/2, certifies the exact
derivative g1′ (t) + g2′ (t) > 0 on [0, 1/4] and across all six dyadic subintervals of [−1/2, 0]
(4)
(min margin > 271/10000), verifies all three Specht Gram-SOS certificates (RC4 , RP4 , RC5 ),
verifies the d = 3 and d = 4 MA /MB bounds, and confirms F (h) > 0 at h ∈ {0, 12 , 1} for
67079
α3 = 100000
> 32 .
2. Standalone Init-Only Lean 4.36.0 Library (QMaxDCutCert): Compiles with -DwarningAsError=true
across 12/12 Lake build jobs with 0 sorry and 0 Lean.ofReduceBool, formally verifying all
25 audited theorems across SpechtBlocks.lean, MatchingAndRatios.lean, BipartiteSpectra.lean,
and LocalBlockBarrier.lean. In particular, su3 exact derivative six subintervals cert
and su3 minimax three vertices cert are completely axiom-free.

A

Complete Printed Rational Certificates

For complete standalone reproducibility, we print every rational matrix, Gram-SOS factorization,
and interval enclosure used in Theorems 1.1 and 1.2.

14


A.1

d−1 )

Specht S (2,1

Chord-Safe Density Matrices

1. C4 block in SU (3) (L = 4).


1
0 −1 0
0
1
0 −1
 = v1 v1⊤ + v2 v2⊤ ,
4RC4 = 
−1 0
1
0
0 −1 0
1

v1 = (1, 0, −1, 0)⊤ , v2 = (0, 1, 0, −1)⊤ .

Row sums equal 0, Tr(4RC4 ) = 4. By (9): ⟨h01 ⟩ = ⟨h12 ⟩ = ⟨h23 ⟩ = ⟨h03 ⟩ = 34 (sum 3), and both
chords ⟨h02 ⟩ = ⟨h13 ⟩ = 21 > 13 .
2. P4 block in SU (3) (L = 148).



49
35 −35 −49
 35
25 −25 −35
,
148RP4 = vv ⊤ = 
−35 −25 25
35 
−49 −35 35
49

v = (7, 5, −5, −7)⊤ .

49
195
Row sums equal 0, Tr(148RP4 ) = 148. By (9): path edges ⟨h01 ⟩ = ⟨h23 ⟩ = 73
74 , ⟨h12 ⟩ = 74 (sum 74 ,
19
1
25
1
surplus 121
74 ); chords ⟨h02 ⟩ = ⟨h13 ⟩ = 37 > 3 and ⟨h03 ⟩ = 74 > 3 .

3. C5 block in SU (4) (L5 = 819000).
integer rank-4 Gram-SOS factorization

(4)

3
4
4 3
, − 25
, − 25
, 50 ), we have the exact
With RC5 = circ( 15 , 50

(4)

819000 RC5 =

3
X

Wk uk u⊤
k,

k=0

with positive integer weights W = (1638, 18, 5, 2275) and primitive integer vectors
u0 = (10, 3, −8, −8, 3)⊤ ,

u1 = (0, 91, 54, −56, −89)⊤ ,

u2 = (0, 0, 36, −7, −29)⊤ ,

u3 = (0, 0, 0, 1, −1)⊤ .

(4)

43
Each uk sums to 0, Tr(819000RC5 ) = 819000, all 5 cycle edges satisfy ⟨hi,i+1 ⟩ = 43
50 (sum 10 ,
97
16
equivalent Slater capture 125
), and all 5 chords satisfy ⟨hi,i+2 ⟩ = 25
> 38 .

A.2

Zero-Float Machin and Plackett Minimax Bounds for α3 ≥ 67079/100000

1
Using 18 alternating terms of Machin’s identity π = 16 arctan( 15 ) − 4 arctan( 239
) in pure Q, we
certify
31415926535
31415926536
< πlo < π < πhi <
.
10
10
1010
P
Using M = 22 terms of the nonnegative Maclaurin series arcsin x = k≥0 ck x2k+1 and arcsin2 x =
P
2k (whose tails on |x| ≤ 1 are bounded by c |x|2M +1 /(1 − x2 ) and d x2M /(1 − x2 ) since
M
M
k≥1 dk x
2
ck+1 < ck and dk+1 < dk ), we obtain certified rational lower bounds at the three concavity vertices
h ∈ {0, 12 , 1}:
 
 
 
286382
1
355310
1
418004
(3) 1
(3)
(3)
EFJ
≥
,
EFJ −
≥
,
EFJ −
≥
.
6
6
4
10
8
10
2
106
9384
67079
With λ = 100000
and α3 = 100000
> 23 , exact integer verification in Lean 4 (su3 minimax three vertices cert)
certifies F (0) > 0, F ( 12 ) > 0, and F (1) > 0:

h = 21 :

6(9384)(355310) + 2(90616)(106 ) = 201237374240 > 201237000000 = 3(67079)(106 ),

h=1:

33(9384)(418004) + 23(90616)(106 ) = 2213612134688 > 2213607000000 = 33(67079)(106 ).
15


A.3

Six-Subinterval Exact Derivative Certificate for Strict Concavity

Table 2 prints the complete six-subinterval rational certificate proving g1′ (−u)+g2′ (−u) > 0 on all u =
−t ∈ [0, 1/2] (Proposition 2.2, verified axiom-free in Lean 4 by su3 exact derivative six subintervals cert).
On every row, d21,lo ≤ (1 − u2R )3 , d22,lo ≤ (4 − u2R )3 , aL,lo ≤ arcsin(uL ), and aR2,hi ≥ arcsin(uR /2).
Table 2: Exact dyadic subinterval certificate for g1′ (−u) + g2′ (−u) > 0 on u ∈ [0, 1/2] (all fractions
exact).
k

[uL , uR ]

aL,lo · 106

aR2,hi · 106

d1,lo · 104

d2,lo · 104

Certified margin

0
1
2
3
4
5

[0, 1/4]
[1/4, 3/8]
[3/8, 7/16]
[7/16, 15/32]
[15/32, 31/64]
[31/64, 1/2]

0
252680
384396
452816
487875
505648

125328
188617
220534
236576
244620
252681

9077
7966
7271
6892
6696
6495

78132
75818
74327
73499
73065
72618

> 837/104
> 334/104
> 271/104
> 313/104
> 360/104
> 303/104

References
[1] A. Anshu, D. Gosset, and K. Morenz, Beyond product state approximations for a quantum
analogue of Max Cut, TQC 2020, LIPIcs 158, 7:1–7:15 (2020).
[2] C. Carlson, Z. Jorquera, A. Kolla, S. Kordonowy, and S. Wayland, Approximation algorithms
for Quantum Max-d-Cut, arXiv:2309.10957 (2023).
[3] P. Erdős and H. Sachs, Reguläre Graphen gegebener Taillenweite mit minimaler Knotenzahl,
Wiss. Z. Martin-Luther-Univ. Halle-Wittenberg Math.-Natur. Reihe 12 (1963), 251–257.
[4] L. Eriksson, Breaking the 1/2 Barrier for Quantum Max-d-Cut for All d ≥ 3
via Jucys–Murphy Star Monogamy and SU (d)-Invariant Slater-Block Packings, AIRR record ARR-2026-4367SFRYCS9TP9SF, https://airr.science/papers/
ARR-2026-4367SFRYCS9TP9SF/ (2026).
[5] L. Eriksson, Hook-Irrep Graph-Laplacian Duality for Quantum Max-d-Cut: Breaking 2/3
for Qutrits, Universal All-d ≥ 3 Improvements, and the High-Girth b-Matching Barrier, AIRR working paper ARR-2026-48JMDXQT4H8J0B0T, https://airr.science/papers/
ARR-2026-48JMDXQT4H8J0B0T/ (2026).
[6] A. Frieze and M. Jerrum, Improved approximation algorithms for MAX k-CUT and MAX
BISECTION, Algorithmica 18 (1997), 67–81.
[7] W. Fulton, Young Tableaux: With Applications to Representation Theory and Geometry,
Cambridge University Press (1997).
[8] W. Fulton, Eigenvalues, invariant factors, highest weights, and Schubert calculus, Bull. Amer.
Math. Soc. 37 (2000), 209–249.
[9] S. Gharibian and O. Parekh, Almost optimal classical approximation algorithms for a quantum
generalization of Max-Cut, APPROX/RANDOM 2019, LIPIcs 145, 31:1–31:17 (2019).
[10] R. King, An improved approximation algorithm for Quantum Max-Cut on triangle-free graphs,
Quantum 7 (2023), 1180.
[11] I. Klep, S. Štrekelj, and J. Volčič, Optimization over swap operators and Quantum Max-d-Cut,
Quantum (2026), arXiv:2503.20942.

16


[12] E. Lee and O. Parekh, An improved Quantum Max-Cut approximation via maximum matching,
ICALP 2024, LIPIcs 297, 105:1–105:11 (2024).
[13] A. Lubotzky, R. Phillips, and P. Sarnak, Ramanujan graphs, Combinatorica 8 (1988), 261–277.
[14] O. Parekh and K. Thompson, Application of the Level-2 Quantum Lasserre Hierarchy in
Quantum Approximation Algorithms, ICALP 2021, LIPIcs 198, 102:1–102:20 (2021).
[15] O. Parekh and K. Thompson, An optimal product-state approximation for 2-local quantum
Hamiltonians with positive terms, ICALP 2022, LIPIcs 229, 100:1–100:18 (2022).
[16] R. L. Plackett, A reduction formula for normal multivariate integrals, Biometrika 41 (1954),
351–360.
[17] A. Schrijver, Combinatorial Optimization: Polyhedra and Efficiency, Springer (2003).

17
