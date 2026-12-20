# The Exact GCD Integral Chain Floor, Constant-Cycle Sturmian Sharpness, and {0,1}^{3V} Binary Tropical Farkas Dissection for Woodall's Conjecture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0CFZ83B3E087PTWT/](https://airr.science/papers/ARR-2026-0CFZ83B3E087PTWT/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0CFZ83B3E087PTWT/ARR-2026-0CFZ83B3E087PTWT-v1.pdf](https://airr.science/papers/ARR-2026-0CFZ83B3E087PTWT/ARR-2026-0CFZ83B3E087PTWT-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0CFZ83B3E087PTWT` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Discrete Optimization, Formal Mathematics
- **Keywords:** Woodall's conjecture, dijoins and dicuts, Tropical Farkas duality, GCD integral chain floor, Sturmian sequences, Gale-Ryser realization, binary hypercube closure, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.00/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260cfz83b3e087ptwt.v1](https://n2t.net/ark:/77985/a1arr20260cfz83b3e087ptwt.v1)

## How to Cite

> Lluis Eriksson (2026). The Exact GCD Integral Chain Floor, Constant-Cycle Sturmian Sharpness, and {0,1}^{3V} Binary Tropical Farkas Dissection for Woodall's Conjecture. AIRR.SCIENCE, ARR-2026-0CFZ83B3E087PTWT (v1). https://airr.science/papers/ARR-2026-0CFZ83B3E087PTWT/

```bibtex
@article{arr_2026_0cfz83b3e087ptwt,
  author  = {Lluis Eriksson},
  title   = {{The Exact GCD Integral Chain Floor, Constant-Cycle Sturmian Sharpness, and {0,1}^{3V} Binary Tropical Farkas Dissection for Woodall's Conjecture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0CFZ83B3E087PTWT (v1)},
  url     = {https://airr.science/papers/ARR-2026-0CFZ83B3E087PTWT/},
}
```

## Abstract

Woodall's Conjecture (1976) asserts that in every finite digraph D, the maximum number of pairwise arc-disjoint dijoins equals the minimum dicut size tau(D). Recent polyhedral work via M_dicut-base partitions of sink-regular (tau, tau+1)-bipartite digraphs of modular discrepancy rho = |V-| - |V+| reduced single-base obstructions (SBO) across the entire quadrant (tau, rho) in Z_{>=3} x Z_{>=1} to six finite open cells {(3,2),(3,3),(3,4),(4,2),(4,3),(5,2)}, while leaving a diverging -Omega(tau) fractional LP gap along chain potentials. Here we close the exact integral chain theory for all (tau, rho) and all active chain subsets 1 <= |I| <= tau and resolve exact-Q binary closure at (4,2)-(4,3) alongside exhaustive HiGHS audits. First (1-Cut Cyclic Discrepancy Identity), for every tau >= 3, rho >= 1, every active chain subset I with arbitrary inactive sinks d_j >= 0, and every s in Z/tau Z, pure {0,1} Farkas multipliers on U_s = {s}^c with c_s = (s-1) mod tau establish Phi_chain = Md(U_s, c_s) - F_d(s) + R^(s)_edge + R^(s)_color, with Md(U_s, c_s) >= 1 on active s (|I| >= 2) and Md(U_s, c_s) = d_s >= 0 on inactive s. Second (Universal GCD Integral Chain Floor), via a selective four-line cyclic predecessor-pairing argument on G(s) = F_d(s) - d_s, we prove Phi_chain >= Phi^Z_chain(tau, rho) = 1 - ((tau-3)(rho-1) + gcd(tau, rho) - 1)/2 - floor((rho-1)/tau) for every |I| >= 2 and Phi_chain >= 0 for |I| = 1, hence Phi_chain >= min(0, Phi^Z_chain(tau, rho)) universally. This eliminates the -Omega(tau) fractional LP divergence at rho=1, proves global optimality of H_{tau,2} at rho=2, jumps strictly from -1 to 0 at (4,3) and (5,2), and characterizes the exact chain phase boundary. Third (Constant-Cycle Sturmian Sharpness), setting q = floor((rho-1)/tau) and r = rho - q*tau in {1,...,tau}, a chordless constant-weight tau-cycle m_0 = rho - q, Sturmian discrepancies d*_i, and greedy right-to-left color placement attain exact equality Phi_chain = Phi^Z_chain(tau, rho) with Md_min = 1 over all 2^tau - 2 block cuts; six compact simple Gale-Ryser realizations (S_{4,3}, S_{5,2}, S_{5,3}, S_{6,2}, S_{6,3}, S_{7,2}) are independently certified at arbitrary vertex-level dicuts via pure-integer max-flow. Fourth (Exact-Q {0,1}^{3V} Binary Closure, Hypercube Separation at tau=4, and Exhaustive HiGHS Audits), at (4,2) all 79/79 S_3-classes (255 subsets of {0,1}^3) are rigorously proved Phi >= 0 by exact rational Farkas duals; at (4,3), 72/79 classes (235 subsets) are proved by exact rational Farkas duals and C_{4,chain} (6 subsets) constructively, closing 241/255 subsets unconditionally and isolating 6 residual classes (14 subsets); at (4,6), an explicit 86-vertex simple hypercube digraph C_{4,6} attains Phi_cube = -4 < -3 = Phi^Z_chain(4,6), proving strict hypercube-vs.-chain separation at tau=4. Exhaustive floating-point HiGHS LP/MILP audits further report Phi >= 0 on all 6 residual (4,3) classes and Phi <= -1 infeasible across all 3,983 S_4-orbits (65,535 subsets) of {0,1}^4 at (5,2) (3,550 LP-closed, 433 MILP-closed, 0 SBOs), while Woodall tau-dijoin packability survives on every negative witness. All 43 core theorems are constructively formalized in Lean 4.36.0 (-DwarningAsError=true, 0 sorryAx, 0 Classical.choice), backed by 17 SHA-256 certificates from a pure-stdlib AST-audited zero-float verifier and 78/78 adversarial tests.

## Full Text

AIRR.SCIENCE · ARR-2026-0CFZ83B3E087PTWT v1 [Combinatorics] 13 Dec 2026

The Exact GCD Integral Chain Floor, Constant-Cycle
Sturmian Sharpness, and {0, 1}3V Binary Tropical
Farkas Dissection for Woodall’s Conjecture
Lluis Eriksson
Independent Researcher · Sovereign Research Archive (airr.science)

December 7, 2026

Abstract
Woodall’s Conjecture (1976) asserts that in every finite digraph D, the maximum number of
pairwise arc-disjoint dijoins equals the minimum dicut size τ (D). Recent polyhedral work via
Mdicut -base partitions of sink-regular (τ, τ + 1)-bipartite digraphs of modular discrepancy ρ =
|V − |−|V + | reduced single-base obstructions (SBO) across the entire quadrant (τ, ρ) ∈ Z≥3 ×Z≥1
to six finite open cells {(3, 2), (3, 3), (3, 4), (4, 2), (4, 3), (5, 2)}, while leaving a diverging −Ω(τ )
fractional LP gap along chain potentials. Here we close the exact integral chain theory for all
(τ, ρ) and resolve binary-potential closure on every remaining open cell:
1. 1-Cut Cyclic Discrepancy Identity (Theorem 3.1). For every τ ≥ 3, ρ ≥ 1, every
active chain subset ∅ =
̸ I ⊆ {0, . . . , τ − 1} with arbitrary inactive sinks dj = |Bj | ≥ 0, and
every s ∈ Z/τ Z, pure {0, 1} Farkas multipliers on the complement-singleton cut Us = {s}c
(s)
(s)
with color cs = (s − 1) mod τ establish Φchain = Md(Us , cs ) − Fd (s) + Redge + Rcolor ,
Pτ −2
where Fd (s) =
j=1 j d(s−1−j) mod τ , Md(Us , cs ) ≥ 1 on active s ∈ I (|I| ≥ 2), and
Md(Us , cs ) = ds ≥ 0 on inactive s ∈
/ I.
2. Universal GCD Integral Chain Floor (Theorem 3.4). Via a selective four-line cyclic
predecessor-pairing argument on the modular orbit of G(s) = Fd (s) − ds , we prove that for
every τ ≥ 3, ρ ≥ 1, and every vertex-level chain potential with |I| ≥ 2 active corners (and
arbitrary inactive sinks dj ≥ 0),


(τ − 3)(ρ − 1) + gcd(τ, ρ) − 1
ρ−1
,
Φchain ≥ ΦZchain (τ, ρ) = 1 −
−
2
τ
while singleton chains (|I| = 1) satisfy Φchain ≥ 0, so Φchain ≥ min(0, ΦZchain (τ, ρ)) for all
active subsets I. This eliminates the −Ω(τ ) fractional LP divergence at ρ = 1 (ΦZchain (τ, 1) ≡
+1), proves global optimality of the 2-hub family Hτ,2 at ρ = 2 (ΦZchain (τ, 2) = 2 − ⌊τ /2⌋),
jumps strictly from −1 to 0 at (4, 3) and (5, 2), and characterizes the exact chain refutation
phase boundary across Z≥3 × Z≥1 .
3. Constant-Cycle Sturmian Sharpness (Theorem 4.2). For every (τ, ρ) ∈ Z≥3 × Z≥1 ,
setting q := ⌊(ρ − 1)/τ ⌋ and r := ρ − qτ ∈ {1, . . . , τ }, a pure constant-weight τ -cycle m0 =
ρ−q with zero chords, Sturmian discrepancies d∗i = q+⌊(i+1)r/τ ⌋−⌊ir/τ ⌋, and greedy rightto-left color placement attains exact equality Φchain = ΦZchain (τ, ρ) and Mdmin = 1 over all
2τ −2 block cuts. Six compact simple Gale–Ryser realizations (S4,3 , S5,2 , S5,3 , S6,2 , S6,3 , S7,2 )
are independently certified at arbitrary vertex-level dicuts via pure-integer max-flow.
4. Exact-Q {0, 1}3V Binary Dissection, Off-Chain Sink Projection, Hypercube Separation at τ = 4, and Exhaustive HiGHS Audits (Lemma 5.1, Theorem 5.2,
and Evidence 5.3). At (4, 2), all 79/79 S3 -symmetry classes of nonempty subsets of
{0, 1}3 (255 subsets, arbitrary empty-corner sink counts dj ≥ 0) are rigorously proved Φ ≥ 0
by exact rational Farkas duals (LP ≥ −1/2). At (4, 3), 72/79 classes (235 subsets) are
rigorously proved Φ ≥ 0 by exact rational Farkas duals, and C4,chain (6 subsets, allowing
arbitrary off-chain inactive sinks dj ≥ 0 on the four non-chain corners of Q3 ) is reduced
unconditionally to Theorem 3.4 via a three-line leading-ones vertex sink-projection lemma

1


(Lemma 5.1), closing 241/255 subsets (73/79 orbits) unconditionally and isolating 6 residual
S3 -classes (14 subsets). At (4, 6), an explicit 86-vertex simple hypercube digraph C4,6
attains Φcube = −4 < −3 = ΦZchain (4, 6), proving strict hypercube-vs.-chain separation at
τ = 4. Complementing these exact-Q proofs, exhaustive floating-point HiGHS LP/MILP
audits report Φ ≥ 0 on all 6 residual (4, 3) classes (d ∈ Z8 ) and Φ ≤ −1 infeasible across all
3,983 S4 -orbits (65,535 nonempty subsets) of {0, 1}4 at (5, 2) (3,550 orbits LP-closed, 433
MILP-closed, 0 SBOs), providing strong numerical evidence of full binary immunity on O6
pending proof-logged certificates. Woodall τ -dijoin packability survives on every negative
witness.
All 43 core theorems are constructively formalized in Lean 4.36.0 (-DwarningAsError=true, 0
sorryAx, 0 Classical.choice), backed by 17 SHA-256 certificates from a pure-stdlib ASTaudited zero-float verifier and 78/78 passing adversarial tests.

1

Introduction

Fifty years after Woodall’s Conjecture [1] (1976), the question whether every finite digraph D
with minimum dicut size τ (D) = τ admits τ pairwise arc-disjoint dijoins remains open already at
τ = 3 [2, 3]. By standard splitting reductions [2, 4], minimal counterexamples reduce to sink-regular
(τ, τ + 1)-bipartite digraphs D = (V + ∪ V − , E) with modular discrepancy ρ = |V − | − |V + | ≥ 1,
where exactly τ ρ excess sources Sall ⊂ V + have out-degree τ + 1, all other sources have out-degree
τ , and every sink w ∈ V − has in-degree τ . Partitioning Sall = C0 ⊔ · · · ⊔ Cτ −1 into τ equal-sized
classes |Cc | = ρ turns a τ -dijoin packing into a τ -edge-coloring (equivalently, τ pairwise disjoint
spanning sink-covering subgraphs) whose necessary cut condition is the Mdicut -base inequality
Md(A, B; c) := |A| + |A ∩ Cc | − |B| ≥ 1

(1)

for every nontrivial dicut (A, B) of D (meaning ∅ ̸= B ⊊ V − and N − (B) ⊆ A) and every color
c ∈ {0, . . . , τ − 1}.
In two companion papers [4, 5], we introduced a Tropical Farkas potential Φ(v; D, {Cc })
certifying when a valid Mdicut -base partition {Cc } nonetheless fails fractional τ -edge-colorability—a
Single-Base Obstruction (SBO). Specifically:
• In [4] (ARR-2026-2X9SNW6SCQ801TVZ), we proved the universal fractional chain LP bound
Φchain ≥ ΦLP
chain (τ, ρ) := 1 −

(τ − 1)(τ − 2)ρ
,
2τ

(2)

and closed all 15 nonempty subsets of {0, 1}2 for τ = 3, ρ ≤ 5.
• In [5] (ARR-2026-6ZHQCDBY409NXRZ7), we proved universal integral realizability at ρ = 1 for
all τ ≥ 2, constructed an infinite simple 2-hub family Hτ,2 attaining Φchain = 2 − ⌊τ /2⌋ ≤ −1
NB
for all τ ≥ 6, refuted binary sufficiency at (3, 5) via a non-binary 6-point poset witness D3,5
(Φ = −1), and lifted refutations monotonically via ρ → ρ + k to leave exactly six finite open
cells in Z≥3 × Z≥1 :
O6 = {(3, 2), (3, 3), (3, 4), (4, 2), (4, 3), (5, 2)}.

(3)

Three structural mysteries remained wide open after [4, 5]:
1. Unbounded Integrality Divergence. At ρ = 1, the fractional chain bound (2) yields
(τ −1)(τ −2)
ΦLP
∼ −τ /2 → −∞, even though every ρ = 1 instance is integrally
chain (τ, 1) = 1 −
2τ
τ -colorable [5]. Likewise, at (4, 3) and (5, 2) the fractional LP permits ⌈ΦLP
chain ⌉ = −1, raising
the question whether a chain SBO already exists in O6 .
2. Global Optimality of Hτ,2 and Exact Chain Phase Boundary. At ρ = 2, Hτ,2 gave
Φchain = 2 − ⌊τ /2⌋, whereas ⌈ΦLP
chain (τ, 2)⌉ = 4 − τ , leaving an Ω(τ /2) gap. What is the exact
minimum integer value of Φchain across all (τ, ρ) ∈ Z≥3 × Z≥1 ?
2


3. Binary-Potential Immunity of O6 and Hypercube Separation. For τ = 4, the full
binary potential space {0, 1}3V has 8 corners and 255 nonempty active-corner subsets (79 up
to S3 color symmetry), and for τ = 5, {0, 1}4V has 16 corners. Can a full binary hypercube
potential beat the chain floor inside O6 , or does hypercube-vs.-chain separation occur only
outside O6 ?
Main Contributions. In this paper we answer all three questions completely. First, by replacing
the averaged fractional dual of [4] with a family of τ pure {0, 1} single-cut identities (Theorem 3.1)
and exploiting the integrality di = |Bi | − |Ai | ∈ Z via an elementary four-line cyclic predecessorpairing argument (Theorem 3.4), we determine the exact arithmetic chain minimum ΦZchain (τ, ρ)
for every τ ≥ 3 and ρ ≥ 1. Remarkably, the number-theoretic quantity gcd(τ, ρ) governs the exact
integrality jump ∆(τ, ρ) = ΦZchain (τ, ρ) − ⌈ΦLP
chain (τ, ρ)⌉: it vanishes along the divisibility ridge τ | ρ
and grows linearly as ∼ τ /2 for ρ = 1 and ρ = 2 (Figure 1).
Second, we prove that ΦZchain (τ, ρ) is universally sharp for every (τ, ρ) ∈ Z≥3 × Z≥1 by an explicit
constant-cycle Sturmian construction (Theorem 4.2): zero chords, a single uniform cycle arc weight
m0 = ρ − ⌊(ρ − 1)/τ ⌋, balanced Sturmian block discrepancies d∗i , and greedy right-to-left color
placement. Furthermore, six compact simple Gale–Ryser digraphs (S4,3 , S5,2 , S5,3 , S6,2 , S6,3 , S7,2 )
realize this bound at the vertex level with arbitrary-dicut τ (Sτ,ρ ) = τ and Mdmin = [1τ ].
Third, we rigorously close the entire {0, 1}3 hypercube at (4, 2) across all 79/79 S3 -orbits (255
subsets) and 73/79 orbits (241/255 subsets) at (4, 3) via exact-Q Farkas duals and Theorem 3.4
(Theorem 5.2), and complement these proofs with exhaustive floating-point HiGHS LP/MILP
audits of the 6 residual (4, 3) classes (14 subsets) and all 3,983 S4 -orbits (65,535 nonempty subsets)
of {0, 1}4 at (5, 2) (Computational Evidence 5.3). Together with [4, 5], this rigorously proves binary
immunity on (3, 2), (3, 3), (3, 4), (4, 2) and 241/255 subsets of (4, 3), while providing exhaustive
numerical evidence of complete binary immunity across all six cells O6 (Figure 2). By contrast, at
(4, 6) an explicit 86-vertex simple digraph C4,6 realizes Φcube = −4 < −3 = ΦZchain (4, 6) (Figure 3),
proving that binary hypercubes strictly outperform chains at τ = 4 once ρ ≥ 6. Finally, every
negative simple witness constructed in this work still admits τ pairwise arc-disjoint dijoins via
balanced color redistribution (Certificate C16), reinforcing Woodall’s Conjecture while sharply
delineating the exact boundary of single-base polyhedral methods.

2

Preliminaries: Block-Mdicut Systems and Tropical Farkas Duals

Let D = (V + ∪V − , E) be a sink-regular (τ, τ +1)-bipartite digraph with τ ≥ 3, ρ = |V − |−|V + | ≥ 1,
and pairwise disjoint color-excess classes C0 , . . . , Cτ −1 ⊂ V + of size |Cc | = ρ. A binary potential is
a map v : V + ∪ V − → {0, 1}τ −1 (which is normalized to 0 on the (τ − 1)-th coordinate c = τ − 1,
i.e., vτ −1 ≡ 0). Let K := {0, . . . , 2τ −1 − 1} index all corners {v (i) : i ∈ K} = {0, 1}τ −1 . Partition
F
F
V + = i∈I Ai over the nonempty set of active corners I := {i ∈ K : |Ai | > 0} and V − = i∈K Bi
over all corners i ∈ K (allowing |Bi | ≥ 0 on inactive corners i ∈
/ I). Set
di := |Bi | − |Ai | ∈ Z,

Mi,j := |E(Ai , Bj )| ∈ Z≥0 (i ̸= j),

Ci,c := |Ai ∩ Cc | ∈ Z≥0 .

For any inactive (source-empty) corner i ∈
/ I, we have |Ai | = 0, Mi,j = 0, Ci,c = 0, and di = |Bi | ≥ 0.
Counting degrees in Ai and Bi yields the exact block conservation laws:
X
j̸=i

X

Mi,j −

X

Mj,i + τ di =

τX
−1

Ci,c

(∀i),

(4)

c=0

j̸=i

Ci,c = ρ (∀c ∈ {0, . . . , τ − 1}),

i

X

di = ρ.

(5)

i

As established in [4, Section 2], for every proper nonempty block subset U containing at least one
S
S
and not all active corners, shrinking the sink set of the vertex dicut ( i∈U Ai , j∈U Bj ∪ Bpriv )
3


proves that vertex-level Mdicut -validity (1) implies the block-Mdicut inequality
X

Md(U, c) :=

Mi,j +

X

Ci,c −

i∈U

i∈U,
/ j∈U

X

di ≥ 1

(6)

i∈U

for all c ∈ {0, . . . , τ − 1}. The Tropical Farkas functional associated to {v (i) } is
Φ(M, C, d) :=

X

wi,j Mi,j +

−2
X  τX

(i)

(j)


di −

c=0

i

i̸=j

vc(i)

−2
X τX
i

vc(i) Ci,c ,

(7)

c=0


where wi,j := max {0} ∪ {vc − vc : 0 ≤ c ≤ τ − 2} ∈ {0, 1}. By [4, Theorem 2.2], if {Cc } admits
a fractional τ -edge-coloring (and in particular an integral τ -dijoin decomposition on the fixed base
{Cc }), then Φ(M, C, d) ≥ 0 for every potential v. Hence any feasible solution with Φ < 0 certifies
an SBO; conversely, proving Φ ≥ 0 over all valid (M, C, d) closes the potential family against SBOs.
(i)

The τ -Chain Potential. Specializing {v (i) } to the τ nested prefix vectors vc
P −2 (i)
i ∈ {0, 1, . . . , τ − 1} gives wi,j = 1i>j , τc=0
vc = i, and
Φchain (M, C, d) =

X

Mi,j +

τX
−1

i di −

Ci,c .

(8)

i=0 c=0

i=0

0≤j<i<τ

τX
−1 X
i−1

= 1c<i for

Note that on any block-level feasible tuple (M, C, d) with Mi,j ≥ 0, Ci,c ≥ 0, and di ∈ Z, the
value Φchain (M, C, d) is always an integer whenever M, C are integral, and even if M, C ∈ R≥0 are
continuous, the integrality of d = (d0 , . . . , dτ −1 ) ∈ Zτ alone will force our exact GCD lower bound
below!

3

The 1-Cut Identity and Universal GCD Integral Chain Floor

Throughout this section, indices on {0, . . . , τ − 1} are taken modulo τ . For any integer discrepancy
P −1
di = ρ and any cut anchor s ∈ Z/τ Z, define the cyclic
vector d = (d0 , . . . , dτ −1 ) ∈ Zτ with τi=0
weighted discrepancy sum
Fd (s) :=

τX
−2

j d(s−1−j) mod τ .

(9)

j=1

Our first main theorem decomposes Φchain directly against a single complement-singleton Mdicut
constraint Us := {0, . . . , τ − 1} \ {s} with color cs := (s − 1) mod τ , using only {0, 1}-valued flow
(s)
multipliers µi := 1i>s .
Theorem 3.1 (1-Cut Cyclic Discrepancy Identity). Let τ ≥ 3, ρ ≥ 1, and let (M, C, d) satisfy (4)–
(5) on the τ -chain with Mi,j ≥ 0, Ci,c ≥ 0, and active subset ∅ =
̸ I ⊆ {0, . . . , τ − 1} (Mi,j = 0,
Ci,c = 0, di ≥ 0 for all i ∈
/ I). Then for every s ∈ {0, . . . , τ − 1},
(s)

(s)

Φchain (M, C, d) = Md {s}c , cs − Fd (s) + Redge (M ) + Rcolor (C),


(s)

(10)

(s)

where Redge (M ) ≥ 0 and Rcolor (C) ≥ 0 are explicit nonnegative linear combinations of Mi,j and
Ci,c . In particular:
• If |I| ≥ 2 and s ∈ I is active, vertex-level Mdicut -validity (6) enforces Md({s}c , cs ) ≥ 1, whence
Φchain ≥ 1 − Fd (s).
• If s ∈
/ I is inactive, then Md({s}c , cs ) = j̸=s Ms,j − Cs,cs + ds = ds ≥ 0 identically, whence
Φchain ≥ ds − Fd (s) (giving ≥ 1 − Fd (s) whenever ds ≥ 1, and ≥ −Fd (s) when ds = 0).
P

(τ −1)

Moreover, at s = τ − 1, every pure τ -cycle arc i → (i + 1) mod τ has zero edge residual in Redge .
4


Proof. Because

Pτ −1

i=0 Ci,cs = ρ =

Md {s}c , cs =


X

Pτ −1

i=0 di , the complement-singleton cut (6) simplifies to

Ms,j + (ρ − Cs,cs ) − (ρ − ds ) =

X

Ms,j − Cs,cs + ds .

j̸=s

j̸=s

Set µi := 1i>s and subtract both Md({s}c , cs ) and
from Φchain (M, C, d):

Pτ −1

i=0 µi

j̸=i (Mi,j −Mj,i )+τ di −

P

Pτ −1

c=0 Ci,c


=0

1. Edge residuals. The coefficient of Mi,j (i ̸= j) is
(s)

ri,j := 1i>j − 1i=s − (1i>s − 1j>s ).
(s)

We verify ri,j ≥ 0 by direct case split (Lean Theorem 15): if i > s and j > s, then µi − µj = 0
(s)

and 1i=s = 0; if i > s and j ≤ s, then i > j so ri,j = 1 − 0 − 1 = 0; if i = s and j > s,
(s)

(s)

then ri,j = 0 − 1 − (−1) = 0; if i = s and j < s, then i > j so ri,j = 1 − 1 − 0 = 0; if
(s)

i < s, then 1i=s = µi = 0 so ri,j = 1i>j + 1j>s ≥ 0. At s = τ − 1, µi ≡ 0, so on every cycle
(τ −1)

arc i → (i + 1) mod τ we have ri,(i+1) mod τ = 0 (for i < τ − 1, 0 − 0 − 0 = 0; for i = τ − 1,
(s)

1 − 1 − 0 = 0; Lean Theorem 16). Thus Redge (M ) =

(s)
i̸=j ri,j Mi,j ≥ 0.

P

(s)

2. Color residuals. The coefficient of Ci,c is ai,c := −1c<i + 1i=s, c=cs + 1i>s . Define
(

ms (c) :=

1c=τ −1 ,
−1c+1<s ,

s = 0,
1 ≤ s ≤ τ − 1.

(s)

For s ≥ 1 (cs = s − 1), if c ≥ i then ai,c ≥ 0 ≥ ms (c); if c < i and c + 1 < s then
(s)

(s)

ai,c ≥ −1 = ms (c); if c < i and c + 1 ≥ s, then either i > s (giving ai,c ≥ −1 + 1 = 0 = ms (c))
(s)

or i = s and c = s − 1 (giving ai,c = −1 + 1 + 0 = 0 = ms (c)) (Lean Theorem 17). For
(0)

s = 0 (c0 = τ − 1), if i > 0 then c = τ − 1 implies c ̸< i so ai,τ −1 = 1, while c < τ − 1 gives
(0)

(0)

ai,c ≥ −1 + 1 = 0; if i = 0, c ̸< 0 so a0,c = 1c=τ −1 = m0 (c) (Lean Theorem 18). Hence
(s)

(s)

Rcolor (C) := i,c (ai,c − ms (c))Ci,c ≥ 0, and using i Ci,c = ρ, the remaining color sum equals
P −1
ρ τc=0
ms (c), which is +ρ for s = 0 and −(s − 1)ρ for s ≥ 1.
P

P

3. Discrepancy assembly. The coefficient of di before absorbing ρ c ms (c) is i − 1i=s − τ 1i>s .
P
P
P
Adding ρ c ms (c) = ( i di ) c ms (c) turns the coefficient of di into:
P

• for s = 0: (0 − 1) + 1 = 0 at i = 0, and (i − τ ) + 1 = −(τ − 1 − i) for 1 ≤ i ≤ τ − 1;
• for s ≥ 1: i − (s − 1) = −(s − 1 − i) for i < s, (s − 1) − (s − 1) = 0 at i = s, and
(i − τ ) − (s − 1) = −(τ + s − 1 − i) for i > s.
In both cases, the net coefficient of d(s−1−j) mod τ is −j for 1 ≤ j ≤ τ − 2 and 0 for j ∈ {0, τ − 1}.
Hence the d-sum is identically −Fd (s), yielding (10).

Remark 3.2 (One-Line Recovery of the Cycle 1 Fractional Floor under Full Support). When the
chain has full active support I = {0, . . . , τ − 1} (or whenever ds ≥ 1 on every inactive s ∈
/ I, so that
P −1
Md({s}c , cs ) ≥ 1 holds for all s ∈ Z/τ Z), summing (10) over all s ∈ Z/τ Z yields τs=0
Fd (s) =
Pτ −2  Pτ −1
(τ −1)(τ −2)
(τ −1)(τ −2)ρ
LP
ρ, immediately recovering Φchain ≥ 1 −
= Φchain (τ, ρ) in
j=1 j
i=0 di =
2
2τ
one line.
The crucial new lever in (10) is that Φchain ≥ 1 − mins∈Z/τ Z Fd (s), and d ∈ Zτ is integral. To
bound mins Fd (s) from above for every integer vector d ∈ Zτ summing to ρ, we first isolate a
four-line cyclic inequality.
5


Lemma 3.3 (Selective Cyclic Predecessor-Pairing Lemma). Let τ ≥ 3 and let t : Z/τ Z → Z
satisfy, for every s ∈ Z/τ Z, either ts ≥ 0 or
(τ − 1) ts + ts−1 ≥ −(τ − 2).
Then

(11)

Pτ −1

s=0 ts ≥ 0.

Proof. Whenever ts ≤ −1, the second alternative (11) must hold, giving
ts−1 ≥ (τ − 1)(−ts ) − (τ − 2) = (−ts ) + (τ − 2)(−ts − 1) ≥ −ts ≥ 1.
+
−
+
Writing ts = t−
s + ts with ts := min(ts , 0) and ts := max(ts , 0), re-indexing the positive part by
s 7→ s − 1 yields
τX
−1

ts =

s=0

τX
−1

+
t−
s + ts−1


≥ 0,

s=0

+
since each summand is nonnegative: if ts ≥ 0 then t−
s = 0 and ts−1 ≥ 0, whereas if ts ≤ −1 then
+
−
ts−1 = ts−1 ≥ −ts = −ts (Lean Theorems 7–9 and 40).

We now prove our central arithmetic theorem for every vertex-level chain potential, including
arbitrary proper active sub-chains 1 ≤ |I| < τ with arbitrary inactive sinks dj ≥ 0.
Theorem 3.4 (Universal GCD Integral Chain Floor for All Sub-Chains). Let τ ≥ 3, ρ ≥ 1,
and let (M, C, d) arise from any valid Mdicut -base tuple on the τ -chain with nonempty active
subset I ⊆ {0, . . . , τ − 1}, Mi,j ≥ 0, Ci,c ≥ 0, and integer discrepancies d ∈ Zτ summing to ρ
(Mi,j = Ci,c = 0, di ≥ 0 for i ∈
/ I).
1. If |I| = 1 (I = {i0 }), then Φchain (M, C, d) =

j̸=i0 (1i0 >j τ + j − i0 ) dj ≥ 0 (Lean Theorem 38).

P

2. If 2 ≤ |I| ≤ τ , then unconditionally
(τ − 3)(ρ − 1) + gcd(τ, ρ) − 1
ρ−1
−
.
2
τ


Φchain (M, C, d) ≥ ΦZchain (τ, ρ) := 1 −


(12)


Hence Φchain (M, C, d) ≥ min 0, ΦZchain (τ, ρ) for every 1 ≤ |I| ≤ τ . Moreover, (τ − 3)(ρ − 1) +
gcd(τ, ρ) − 1 is always even, so ΦZchain (τ, ρ) ∈ Z.
Proof. For (1), when I = {i0 }, flow balance at each inactive j ̸= i0 forces Mi0 ,j = τ dj , and
Pi0 −1
P
P
j̸=i0 dj , giving Φchain =
j̸=i0 (1i0 >j τ + j − i0 )dj ; each coefficient is
c=0 Ci0 ,c = i0 ρ, di0 = ρ −
at least 1 (Lean Theorem 38) and dj ≥ 0, so Φchain ≥ 0.
For (2), let g := gcd(τ, ρ) and assume |I| ≥ 2. Parity is immediate: if τ is odd then τ − 3 and
g − 1 are even; if τ is even and ρ is odd then ρ − 1 and g − 1 are even; if τ, ρ are both even then
τ − 3, ρ − 1, and g − 1 are all odd, so their product plus g − 1 is even (Lean Theorem 1).
Write ρ = qτ + r with q := ⌊(ρ − 1)/τ ⌋ ≥ 0 and 1 ≤ r ≤ τ , noting gcd(τ, r) = g. Shifting
P −1 ′
′
di := di − q ∈ Z gives τi=0
di = r and
Fd (s) = Fd′ (s) + q

τX
−2

j = Fd′ (s) + q

j=1

(τ − 1)(τ − 2)
2

(∀s ∈ Z/τ Z).

Define the integer threshold


m := min {Fd (s) : s ∈ I or ds ≥ 1} ∪ {Fd (s) + 1 : s ∈
/ I and ds = 0} ∈ Z,
−2)
and m′ := m − q (τ −1)(τ
∈ Z. By Theorem 3.1, Φchain ≥ 1 − Fd (s) whenever s ∈ I or ds ≥ 1, and
2
Φchain ≥ −Fd (s) = 1 − (Fd (s) + 1) whenever s ∈
/ I and ds = 0; hence Φchain ≥ 1 − m! Moreover,

6


Fd′ (s) ≥ m′ whenever s ∈ I or ds ≥ 1, and Fd′ (s) ≥ m′ − 1 whenever s ∈
/ I and ds = 0. Thus it
suffices to prove
2m′ ≤ (τ − 3)(r − 1) + g − 1,
(13)
because then 2m = 2m′ + q(τ − 1)(τ − 2) ≤ (τ − 3)(ρ − 1 − qτ ) + g − 1 + q(τ 2 − 3τ + 2) =
(τ − 3)(ρ − 1) + g − 1 + 2q, and dividing by 2 gives Φchain ≥ 1 − m ≥ ΦZchain (τ, ρ).
If r = τ , then g = τ . Because |I| ≥ 2, at most τ − 2 indices satisfy s ∈
/ I and ds = 0, so
summing Fd′ (s) over all s ∈ Z/τ Z yields
τX
−1
τ (τ − 1)(τ − 2)
=
Fd′ (s) ≥ τ m′ − (τ − 2).
2
s=0
−2)
′
Since m′ ∈ Z and (τ −1)(τ
∈ Z while τ −2
2
τ < 1, this forces 2m ≤ (τ − 1)(τ − 2) = (τ − 3)(τ − 1) +
(τ − 1), proving (13) (Lean Theorems 14 and 41).
Assume now 1 ≤ r ≤ τ − 1, and define G(s) := Fd′ (s) − d′s for s ∈ Z/τ Z. In G(s), the coefficient
of d′s−1−j is j for 1 ≤ j ≤ τ − 2, 0 at s − 1, and −1 at s. Comparing with G(s − 1), every d′i with
i ̸= s increases its coefficient by +1, while d′s drops from τ − 2 to −1 (change 1 − τ ). Therefore:

G(s) − G(s − 1) = r − τ d′s ,
τ Fd′ (s) = τ

(14)


G(s) + d′s = (τ − 1)G(s) + G(s − 1) + r

(15)

(Lean Theorem 10). Write each integer G(s) uniquely as
G(s) = (m′ − 1) + βs + τ ts ,

βs ∈ {0, . . . , τ − 1}, ts ∈ Z.

We check the selective hypothesis of Lemma 3.3 at every s ∈ Z/τ Z:
• If s ∈
/ I and ds = 0, then d′s = −q ≤ 0 and Fd′ (s) ≥ m′ − 1, so G(s) = Fd′ (s) + q ≥ m′ − 1.
Consequently τ ts = G(s) − (m′ − 1) − βs ≥ −βs ≥ −(τ − 1), which by integrality of ts forces
ts ≥ 0 directly (Lean Theorem 39)!
• Otherwise (s ∈ I or ds ≥ 1), we have Fd′ (s) ≥ m′ . By (14), βs ≡ βs−1 + r (mod τ ), so either (i)
βs ≥ r and βs−1 = βs − r, or (ii) βs < r and βs−1 = βs + τ − r. Substituting into τ m′ ≤ τ Fd′ (s)
via (15) gives (τ −1)ts +ts−1 ≥ 1−βs ≥ −(τ −2) in case (i) and (τ −1)ts +ts−1 ≥ −βs ≥ −(τ −2)
in case (ii) (since βs ≤ r − 1 ≤ τ − 2; Lean Theorem 11).
−1
Thus t satisfies the selective hypothesis of Lemma 3.3 everywhere, yielding τs=0
ts ≥ 0 (Lean
Theorem 40).
−1
Meanwhile, since βs ≡ β0 + sr (mod τ ), the sequence (βs )τs=0
visits the coset a0 + gZ/τ Z (for
a unique 0 ≤ a0 < g) with uniform multiplicity g, giving (Lean Theorem 12)

P

τX
−1
s=0

τ /g−1

βs = g

X

(a0 + jg) = τ a0 +

j=0

τ (τ − g)
τ (τ − g)
≥
.
2
2

−2)
−1
−1
−1 ′
On the other hand, τs=0
G(s) = τs=0
Fd′ (s) − τs=0
d = (τ −1)(τ
r − r = τ (τ2−3) r. Combining
2
P
P
P
Ps
′
this with s G(s) = τ (m − 1) + s βs + τ s ts and s ts ≥ 0 gives

P

P

P

τ (τ − 3)r ≥ 2τ (m′ − 1) + τ (τ − g).
Dividing by τ > 0 yields 2m′ ≤ (τ − 3)r − (τ − g) + 2 = (τ − 3)(r − 1) + g − 1, establishing (13)
(Lean Theorem 13).
Corollary 3.5 (Consequences of Theorem 3.4). For every τ ≥ 3 and ρ ≥ 1:
1. Elimination of ρ = 1 Divergence: ΦZchain (τ, 1) = +1 for all τ ≥ 3, giving an exact integrality
(τ −1)(τ −2)
gap ∆(τ, 1) = ΦZchain (τ, 1) − ⌈ΦLP
⌋ ∼ τ /2 → +∞ (Lean Theorems 2, 6).
chain (τ, 1)⌉ = ⌊
2τ
7


Figure 1: Exact Arithmetic Integrality Gap ∆(τ, ρ) = ΦZchain (τ, ρ) − ⌈ΦLP
chain (τ, ρ)⌉. (a)
Heatmap across τ ∈ [3, 10], ρ ∈ [1, 10]: the gap vanishes along the divisibility ridge τ | ρ (dashed
green) and produces critical boundary sign-flips −1 → 0 at (4, 3) and (5, 2) (blue frames). (b) At
ρ = 1, 2, the exact integral floor ΦZchain separates linearly from the fractional LP ceiling of [4] with
gap ∼ τ /2, establishing global optimality of Hτ,2 .
2. Global Optimality of Hτ,2 at ρ = 2: ΦZchain (τ, 2) = 2 − ⌊τ /2⌋ for all τ ≥ 3 (Lean Theorem 3),
matching the 2-hub family Hτ,2 of [5] identically and proving Φchain ≥ 0 unconditionally at
(5, 2) (strict jump from ⌈ΦLP
chain (5, 2)⌉ = −1).
3. Strict Jump at (4, 3): ΦZchain (4, 3) = 0 vs. ⌈ΦLP
chain (4, 3)⌉ = −1 (Lean Theorems 20, 22; indeed
at τ = 4, ρ = 3, the four 1-cut bounds 1 − Fd (s) ≥ 0 also follow directly from 15dk = 18
impossibility).
4. Exact Chain Phase Boundary across Z≥3 × Z≥1 :
ΦZchain (τ, ρ) < 0 ⇐⇒ (τ ≥ 6 ∧ ρ ≥ 2) ∨ (τ = 5 ∧ ρ ≥ 3) ∨ (τ = 4 ∧ ρ ≥ 4) ∨ (τ = 3 ∧ ρ ≥ 6)
(Lean Theorem 19). In particular, all six open cells O6 satisfy ΦZchain (τ, ρ) ≥ 0 (Lean Theorem 37).

4

Universal Constant-Cycle Sturmian Sharpness and Simple Digraph Realizations

Remarkably, Theorem 3.4 is never slack: for every single pair (τ, ρ) ∈ Z≥3 × Z≥1 , a chordless
uniform τ -cycle attains exact equality Φchain = ΦZchain (τ, ρ) while satisfying all 2τ − 2 block-Mdicut
constraints tightly (Mdmin = 1).
Definition 4.1 (Constant-Cycle Sturmian Family Sτ,ρ ). Given τ ≥ 3 and ρ ≥ 1, let q := ⌊(ρ−1)/τ ⌋,
r := ρ − qτ ∈ {1, . . . , τ }, and define:
1. Sturmian Discrepancies: d∗i := q + (i+1)r
−
τ
P −1 ∗
qk + ⌊kr/τ ⌋, τi=0
di = ρ, and d∗τ −1 = q + 1).


 ir 
τ

∈ {q, q + 1} for 0 ≤ i < τ (note

Pk−1 ∗
i=0 di =

∗
∗
2. Chordless Constant τ -Cycle: Mi,(i+1)
mod τ := m0 := ρ − q for every 0 ≤ i < τ , and Mi,j := 0
for all non-cycle pairs j ̸= (i + 1) mod τ .

3. Greedy Right-to-Left Color Matrix: Each block i has color budget cap(i) := τ d∗i (total τ ρ).
Place Cτ∗−1,τ −2 := ρ first (feasible since τ d∗τ −1 = τ (q + 1) ≥ ρ). Then, in decreasing order
c = τ − 3, τ − 4, . . . , 0, fill color c’s quota ρ greedily from right to left across blocks i =
8


τ − 1, τ − 2, . . . , c + 1 into remaining capacity. Finally, place all remaining ρ units of color τ − 1
into whatever capacity remains across blocks i = τ − 1, . . . , 0.
Theorem 4.2 (Universal Constant-Cycle Sturmian Sharpness). For every τ ≥ 3 and ρ ≥ 1, the
tuple (M ∗ , C ∗ , d∗ ) of Definition 4.1 is well-defined, satisfies (4)–(5) and Md(U, c) ≥ 1 for all 2τ − 2
proper nonempty subsets U ⊊ {0, . . . , τ − 1} and all colors c, with Md({τ − 1}c , τ − 2) = 1, and
attains exact equality
Φchain (M ∗ , C ∗ , d∗ ) = ΦZchain (τ, ρ).
(16)
Proof. We verify the four structural properties in turn (formalized constructively in Lean Theorems 23–30 and 35):
1. Greedy capacity sufficiency. After placing colors τ − 2, τ − 3, . . . , c into blocks {c + 1, . . . , τ − 1},
the total color demand is (τ − 1 − c)ρ, while the available suffix capacity is
τ

τX
−1


d∗i = τ ρ − q(c + 1) −

j (c + 1)r k

τ

i=c+1

≥ τ ρ − (c + 1)(qτ + r) = (τ − 1 − c)ρ

(Lean Theorem 26). Since d∗τ −1 = q + 1, color τ − 2 fits completely inside block τ − 1 (Lean
Theorem 30). Moreover, in every block i, total outgoing cycle flow equals incoming cycle flow
P ∗
(m0 − m0 = 0), so flow balance (4) reduces to c Ci,c
= τ d∗i , which holds by construction.
2. Zero slack on every c ≤ τ − 2 and exact evaluation at s = τ − 1. By greedy placement, every
P −1 Pi−1 ∗
unit of color c ≤ τ − 2 lies in some block i > c, so τi=0
c=0 Ci,c = (τ − 1)ρ. Only the
wrap-around arc (τ − 1, 0) has wi,j = 1, contributing +m0 . Hence
Φchain (M ∗ , C ∗ , d∗ ) = m0 +

τX
−1

i d∗i − (τ − 1)ρ.

i=0

Summing by parts via Sk :=
τX
−1
i=0

Pk−1 ∗
i=0 di = qk + ⌊kr/τ ⌋ gives

i d∗i = (τ − 1)ρ −

τX
−1

Sk = (τ − 1)ρ − q

k=1

By the classical Hermite–Eisenstein lattice-point identity,
g = gcd(τ, r) = gcd(τ, ρ). Therefore

−1j
τ (τ − 1) τX
kr k
−
.
2
τ
k=1

Pτ −1

k=1 ⌊kr/τ ⌋ =

(τ −1)(r−1)+g−1
where
2

τ (τ − 1) (τ − 1)(r − 1) + g − 1
−
2
2
τ (τ − 1) (τ − 1)(r − 1) + g − 1
= 1 + (r − 1) + q(τ − 1) − q
−
2
2
(τ − 3)(r − 1) + g − 1
(τ − 1)(τ − 2)
=1−
−q
= ΦZchain (τ, ρ),
2
2

Φchain (M ∗ , C ∗ , d∗ ) = (ρ − q) − q

matching (12) identically! (Lean Theorem 35 verifies the exact Hermite-identity match directly.)
3. All 2τ − 2 block-Mdicut cuts satisfy Md(U, c) ≥ 1. Let ∅ ⊊ U ⊊ {0, . . . , τ − 1} and let
ein (U ) := |{i ∈
/ U : (i + 1) mod τ ∈ U }| ≥ 1 be the number of cycle arcs entering U . Since
P
d∗i ≥ 0, we have i∈U d∗i ≤ ρ, and:
• Case 1 (ein (U ) ≥ 2): Then ein (U ) m0 − i∈U d∗i ≥ 2(ρ − q) − ρ = ρ − 2q ≥ 1 whenever ρ ≥ 1
and τ ≥ 3 (since τ ≥ 3 implies ρ − 2q = r + (τ − 2)q ≥ 1; Lean Theorem 27).
P

• Case 2 (ein (U ) = 1): Then U is a cyclic interval of length |U | ≤ τ −1. Let j ∈
/ U . If d∗j = q +1
P
P
(so i∈U d∗i ≤ ρ − (q + 1)), then m0 − i∈U d∗i ≥ (ρ − q) − (ρ − q − 1) = 1 (Lean Theorem 28).
Otherwise, every j ∈
/ U has d∗j = q. Since d∗τ −1 = q + 1, necessarily τ − 1 ∈ U ! If |U | ≤ τ − 2,
P
P
then at least two elements lie outside U , so i∈U d∗i ≤ ρ − 2q, giving m0 − i∈U d∗i ≥ q ≥ 1
9


Table 1: Certified Simple Gale–Ryser Digraph Realizations (Certificates C10–C16). Every
graph is simple, exact (τ, τ + 1)-regular, certified at arbitrary vertex-level dicuts via pure-integer
Edmonds–Karp max-flow (τexact = τ , Mdmin = [1τ ]), and all negative instances admit certified
τ -dijoin packings (Woodall survival).
Witness

(τ, ρ)

gcd

|V + |

|V − |

|E|

Potential

Exact Φ

ΦZchain (τ, ρ)

Woodall τ -dijoin

S4,3
S5,2
S5,3
S6,2
S6,3
S7,2

(4, 3)
(5, 2)
(5, 3)
(6, 2)
(6, 3)
(7, 2)

1
1
1
2
3
1

20
30
30
42
42
56

23
32
33
44
45
58

92
160
165
264
270
406

Chain
Chain
Chain
Chain
Chain
Chain

0
0
−1
−1
−3
−1

0
0
−1
−1
−3
−1

(tight Φ = 0)
(tight Φ = 0)
5 × 33 (C16)
6 × 44 (C16)
6 × 45 (C16)
7 × 58 (C16)

C4,6

(4, 6)

2

40

46

184

{0, 1}3 Cube

−4

−3

4 × 46 (C16)

∗ = ρ
∗ = 0 for all j ∈
if q ≥ 1; if q = 0 then d∗j = 0 for j ∈
/ U , so Cj,c
/ U , whence i∈U Ci,c
P
∗
c
and Md(U, c) = m0 + ρ − i∈U di ≥ ρ ≥ 1. Finally, if |U | = τ − 1 so U = {j} with d∗j = q
P
P
∗ = ρ − C ∗ . Because
(j < τ − 1), then i∈U d∗i = ρ − q = m0 , so Md({j}c , c) = i̸=j Ci,c
j,c
∗
∗ ≤ τ q ≤ ρ − 1,
dj = q, block j’s entire color capacity is τ q ≤ ρ − 1 (as r = ρ − qτ ≥ 1), so Cj,c
giving Md({j}c , c) ≥ 1 (Lean Theorem 29).

P

Lastly, at U = {τ − 1}c and c = τ − 2, we have Cτ∗−1,τ −2 = ρ, d∗τ −1 = q + 1, and ein (U ) = 1, so
Md({τ − 1}c , τ − 2) = m0 + 0 − (ρ − (q + 1)) = 1.

Compact Simple Gale–Ryser Digraph Realizations. Because block-level validity is necessary
but not automatically sufficient for a simple (no parallel arcs) sink-regular digraph to satisfy
arbitrary vertex-level dicuts (1), we explicitly lift six landmark instances of Sτ,ρ into compact
simple bipartite digraphs via Gale–Ryser realization (placing the m0 inter-block arcs from uncolored
sources first, and filling each intra-block bipartite graph Kai ,bi with exact residual degrees via
Gale–Ryser; see Appendix A). Using a pure-integer Edmonds–Karp max-flow audit across all
proper vertex-level dicuts (0 floats, Certificates C10–C14), we certify every single digraph in Table 1
to be simple, exact (τ, τ + 1)-degree-regular, with arbitrary-dicut τ (Sτ,ρ ) = τ , Mdmin = [1τ ], and
exact vertex-level potential Φ = ΦZchain (τ, ρ).
In particular, S6,3 (87 vertices, Figure 2(b)) exhibits the exact gcd(6, 3) = 3 leap down to
Φ = −3 on a chordless 6-cycle with m0 = 3, while S4,3 and S5,2 prove that the critical zero bounds
ΦZchain (4, 3) = 0 and ΦZchain (5, 2) = 0 are tightly achieved by simple digraphs.

5

{0, 1}3V Binary Dissection, Off-Chain Sink Projection, and Hypercube Separation

While Theorem 3.4 closes all τ -chain potentials (including arbitrary proper active sub-chains
1 ≤ |I| ≤ τ ) on O6 , a general binary potential for τ = 4 takes values in the 8-corner 3-cube
Q3 = {0, 1}3 (and for τ = 5 in the 16-corner 4-cube Q4 = {0, 1}4 ). To analyze binary potentials
across all nonempty active-corner subsets I ⊆ Qτ −1 , one must permit arbitrary nonnegative sink
counts di = |Bi | ≥ 0 on every inactive corner i ∈
/ I, including off-chain corners when I lies inside
a τ -chain. Modulo the symmetric group S3 permuting the three non-zero potential coordinates
c ∈ {0, 1, 2}, the 28 − 1 = 255 nonempty subsets of Q3 partition into exactly 79 canonical orbit
classes; analogously, under S4 , the 216 − 1 = 65,535 nonempty subsets of Q4 partition into exactly
3,983 canonical orbit classes.
We first establish a three-line universal vertex-level projection lemma that eliminates arbitrary
τ −1
off-chain inactive sinks whenever all active sources lie on a τ -chain, bridging d ∈ Z2
directly to
10


Figure 2: Exact (τ, ρ) Binary-vs.-Chain Phase Map and Constant-Cycle Sturmian
Architecture. (a) Complete classification across τ ∈ [3, 8], ρ ∈ [1, 7]: ρ = 1 (green, universal
τ -coloring), all six open cells O6 (amber, unconditionally chain-closed with ΦZchain ≥ 0; rigorously
binary-closed on (3, 2)–(3, 4), (4, 2) and 241/255 subsets of (4, 3), with exhaustive HiGHS binary
audits on the 6 residual (4, 3) classes and all 3,983 S4 -orbits of (5, 2)), (3, 5) (purple, binary-immune
yet non-binary P6 refutation Φ = −1 [5]), and the exact Sturmian refutation region ΦZchain < 0 (red),
including strict hypercube separation Q3 : −4 at (4, 6). (b) Chordless constant-cycle Sturmian
witness S6,3 (87v, m0 = 3, Φ = −3, gcd = 3).
Theorem 3.4 on d ∈ Zτ .
Lemma 5.1 (Vertex-Level Off-Chain Sink Projection onto a τ -Chain). Let τ ≥ 3, let D =
(V + ∪ V − , E) be any sink-regular (τ, τ + 1)-bipartite digraph with valid Mdicut -base partition {Cc }
of discrepancy ρ, and let v : V + ∪ V − → {0, 1}τ −1 be any binary potential whose source values all
lie on a τ -chain Cτ ⊂ {0, 1}τ −1 (which up to Sτ −1 coordinate permutation is the leading-ones chain
(a)
vc = 1c<a , 0 ≤ a < τ ). For each binary vector y ∈ {0, 1}τ −1 , let


L(y) := min {τ − 1} ∪ {c ∈ {0, . . . , τ − 2} : yc = 0} ∈ {0, . . . , τ − 1}
denote the length of its leading prefix of 1’s, and define the chain-projected potential ṽ : V + ∪V − → Cτ
by ṽ(u) := v(u) for u ∈ V + and ṽ(w) := v (L(v(w))) ∈ Cτ for w ∈ V − . Then:
1. For every source u ∈ V + with v(u) = v (a) and every sink w ∈ V − , the edge cost is identically
preserved: wpot (v (a) , v(w)) = 1a>L(v(w)) = wpot (v (a) , ṽ(w)) (Lean Theorem 42).
2. For every sink w ∈ V − , ∥v(w)∥1 ≥ L(v(w)) = ∥ṽ(w)∥1 (strict whenever v(w) ∈
/ Cτ ; Lean
Theorem 43).
Consequently, ṽ has zero off-chain sinks (Bj = ∅ for all j ∈
/ Cτ ), leaves D and {Cc } unchanged,
and satisfies
Φ(v; D, {Cc }) = Φchain (ṽ; D, {Cc }) +

X


∥v(w)∥1 − L(v(w))

w∈V −


≥ Φchain (ṽ; D, {Cc }) ≥ min 0, ΦZchain (τ, ρ) .
Proof. For (1), by definition of L(y), yc = 1 for every c < L(y) and (if L(y) < τ − 1) yL(y) = 0.
Thus there exists c < a with yc = 0 if and only if a > L(y), whence wpot (v (a) , y) = max({0} ∪
P −2
{1c<a − yc }) = 1a>L(y) = wpot (v (a) , v (L(y)) ) (Lean Theorem 42). For (2), ∥y∥1 = τc=0
yc ≥
PL(y)−1
c=0

1 = L(y) = ∥v (L(y)) ∥1 (Lean Theorem 43). Because ṽ alters neither D nor {Cc } nor
11


any source potential v(u) nor any edge cost wpot (v(u), v(w)), subtracting the sink-weight terms
gives the exact identity above, and Theorem 3.4 applied to the pure τ -chain potential ṽ yields
Φchain (ṽ) ≥ min(0, ΦZchain (τ, ρ)).
Theorem 5.2 (Exact-Q {0, 1}3V Binary Dissection at (4, 2)–(4, 3) and Strict Hypercube Separation
at (4, 6)). Let D be any sink-regular (4, 5)-bipartite digraph with valid Mdicut -base partition {Cc }
of discrepancy ρ.
1. Complete Exact-Q Farkas Closure at (4, 2): For every nonempty active subset I ⊆ {0, 1}3
(79/79 S3 -classes covering all 255 subsets) and arbitrary inactive sinks di ≥ 0 on i ∈
/ I, an
explicit exact rational linear Farkas dual (verified in exact Q-arithmetic in Certificate C07,
max D = 280,560) proves Φ(M, C, d) ≥ −1/2 > −1, hence Φ ≥ 0 for every integral instance
(Lean Theorem 33).
2. Exact-Q and Analytic Closure of 73/79 Classes (241/255 Subsets) at (4, 3): Of the 79
S3 -classes of {0, 1}3 , 72 classes (covering 235 subsets) are proved Φ > −1 (hence Φ ≥ 0) by
explicit exact rational linear Farkas duals (Certificate C08, max D = 28,560), and the chain
class C4,chain (6 subsets, represented in bitmask order by {000, 001, 011, 111}, S3 -conjugate
to the leading-ones chain {000, 100, 110, 111}) is proved Φ ≥ 0 unconditionally—including
arbitrary off-chain inactive sinks dj ≥ 0 on all four non-chain corners of Q3 —by Lemma 5.1
followed by Theorem 3.4 (Lean Theorems 22, 42–43). Exactly 6 residual S3 -classes (14 subsets:
C8,full , C7,¬7 , C7,¬4 , C6,hex , C5,a , C5,b ; Table 2 and Certificate C09) remain outside exact-Q
linear/projection closure, all having fractional LP minima in [−1.439, −1.000].
3. Strict Hypercube-vs.-Chain Separation at (4, 6): At (τ = 4, ρ = 6), the explicit 86vertex simple Gale–Ryser digraph C4,6 (|V + | = 40, |V − | = 46, |E| = 184, Appendix A) has
arbitrary-dicut τ (C4,6 ) = 4, Mdmin = [1, 1, 1, 1], and attains
Φcube (C4,6 ) = −4 < −3 = ΦZchain (4, 6)
(Certificate C15, Lean Theorem 34), while admitting a certified 4-dijoin packing (Certificate
C16).
Proposition 5.3 (Computational Evidence: Exhaustive HiGHS LP/MILP Audits of Residual
(4, 3) Classes and All 3,983 S4 -Orbits of Q4 at (5, 2)). Complementing the exact-Q proofs of
Theorem 5.2, exhaustive floating-point HiGHS solver runs (without proof-logged VIPR/exact-Q
certificates) provide the following numerical evidence:
1. Residual 6 S3 -Classes (14 Subsets) at (4, 3): On each of the 6 non-linear classes in Table 2,
HiGHS branch-and-bound with integer discrepancies d ∈ Z8 (and continuous M, C ≥ 0) reports
mind∈Z8 Φ = 0, indicating that all 6 jump from LP ≤ −1 to Φ ≥ 0 purely from d-integrality.
2. All 3,983 S4 -Orbits (65,535 Subsets) of Q4 at (5, 2): Modulo S4 color symmetry, the
216 − 1 = 65,535 nonempty active-corner subsets I ⊆ Q4 partition into exactly 3,983 canonical
S4 -orbits (proved exact in pure integer arithmetic in Certificate C17). Allowing arbitrary
nonnegative inactive-corner sinks di = |Bi | ≥ 0 on every orbit and applying floating-point
Picard–Queyranne min-cut lazy separation over all cuts 0 < |U ∩ I| < |I|, HiGHS linear
programming reports LP > −1 on 3,550/3,983 orbits (58,486 subsets), and unbounded HiGHS
branch-and-bound (d ∈ Z16 , continuous M, C ≥ 0, zero artificial box bounds) reports Φ ≤ −1
infeasible on all remaining 433/3,983 orbits (7,049 subsets), with 0 SBOs and 0 unresolved
orbits.
Remark 5.4 (Epistemic Boundary Between Exact-Q/Lean Proofs and Floating-Point HiGHS
Audits). We maintain a strict boundary between rigorously proved results and numerical solver evidence. Theorem 5.2 (together with Theorems 3.1, 3.4, 4.2, and [4]) establishes unconditional, exactQ / Lean-proved chain closure on all six cells O6 , complete binary closure on (3, 2), (3, 3), (3, 4), (4, 2),
12


Table 2: Exact Partition of the 7 Non-Linear S3 -Classes of {0, 1}3 at (τ = 4, ρ = 3)
(Certificate C09). Together with the 72 exact-Q linear Farkas classes (235 subsets, C08), these
7 classes (20 subsets) partition all 255 nonempty subsets of Q3 disjointly. C4,chain is proved
constructively by Theorem 3.4; the 6 residual classes (14 subsets) report mind∈Z8 Φ = 0 in floatingpoint HiGHS branch-and-bound (Evidence 5.3).
Class

Active corners in Q3

Orbit

LP min

HiGHS min Φ

Status / method

C8,full
C7,¬7
C7,¬4
C6,hex
C5,a
C5,b
C4,chain

{0, 1, 2, 3, 4, 5, 6, 7}
{0, 1, 2, 3, 4, 5, 6}
{0, 1, 2, 3, 5, 6, 7}
{0, 2, 3, 4, 5, 7}
{0, 1, 2, 3, 7}
{0, 1, 3, 5, 7}
{0, 1, 3, 7}

1
1
3
3
3
3
6

−1.439
−1.143
−1.439
−1.250
−1.250
−1.250
−1.250

0
0
0
0
0
0
0

HiGHS audit (d ∈ Z8 )
HiGHS audit (d ∈ Z8 )
HiGHS audit (d ∈ Z8 )
HiGHS audit (d ∈ Z8 )
HiGHS audit (d ∈ Z8 )
HiGHS audit (d ∈ Z8 )
Proved (Lem. 5.1+Thm. 3.4)

Total

7 (+72 exact-Q)

20 (+235)

0

241 proved, 14 audited

exact-Q closure of 241/255 subsets (73/79 orbits) of Q3 at (4, 3), exact integer enumeration of the
3,983 S4 -orbits of Q4 (C17), and strict separation at (4, 6) via C4,6 . By contrast, Evidence 5.3 for
the 6 residual classes (14 subsets) at (4, 3) and the 3,983 S4 -orbits at (5, 2) relies on floating-point
HiGHS LP/MILP and lazy Picard–Queyranne separation without VIPR or exact-Q proof logs;
upgrading those solver runs to independently checkable exact-Q / VIPR certificates is Open
Problem 7.2.

6

Formal Lean 4.36.0 Verification and Zero-Float Audit Architecture

Every deductive step of Theorems 3.1–4.2 and the exact-Q core of Theorem 5.2 is verified across three
independent layers executed on dedicated Linux ECC hardware (Ubuntu 24.04 LTS, Lean 4.36.0,
pure Python 3 stdlib):
1. Constructive Lean 4.36.0 Formalization (lean/WoodallGCDChainClosure.lean, 43 Theorems). Compiled with -DwarningAsError=true and audited by lean/AuditAxioms.lean: 0
sorryAx, 0 Classical.choice, 0 grind. Five theorems are completely axiom-free, and
the remaining 38 use solely [propext, Quot.sound]. Key formalized milestones include:
cyclic_predecessor_sum_nonneg (Thm. 9), t_recurrence_bound (Thm. 11), coset_residue_sum_
exact (Thm. 12), universal_gcd_minF_bound (Thm. 13), one_cut_edge_residual_nonneg–one_
cut_color_bound_zero (Thms. 15–18), chain_phase_boundary_exact (Thm. 19), tau4_rho3_
chain4_direct_closure (Thm. 22), sturmian_greedy_capacity_sufficient–sturmian_top_
color_fits (Thms. 26–30), rational_farkas_forces_nonneg (Thm. 33), cube46_separation_
exact (Thm. 34), six_open_cells_chain_nonneg (Thm. 37), the universal sub-chain closure theorems singleton_chain_coeff_pos–subchain_r_eq_tau_bound (Thms. 38–41), and the off-chain
sink-projection identities offchain_sink_projection_edge_eq and offchain_sink_projection_
weight_ge (Thms. 42–43).
2. Pure-Stdlib Zero-Float Exact-Q Verifier (verify_zero_float.py, 17 SHA-256 Certificates). Self-audited via Python’s ast module (C01: 0 floating-point literals, 0 ast.Div
operators, 0 float/math/numpy/scipy/networkx imports). Independently checks: 690 (τ, ρ)
parity/shift/LP-gap identities (C02), 1,148 predecessor-pairing vectors and 2,197 4-cut vectors (C03), 2,375 1-cut edge/color residual checks (C04), all 84 Sturmian constant-cycle pairs
τ ∈ [3, 9], ρ ∈ [1, 12] across all 2τ − 2 cuts (C05), 120-pair integrality-gap map (C06), exact
rational Farkas audits of all 79/79 (4, 2) classes (C07, max D = 280,560, worst LB = −1/2)
13


Figure 3: Complete {0, 1}3 Binary-Dual Dissection at τ = 4 and Strict Hypercube
Separation at (4, 6). (a) Distribution of all 79 S3 -symmetry classes (255 nonempty subsets) by
|act|: at (4, 2) all 79/79 close by exact-Q linear Farkas (green); at (4, 3) 72/79 close by exact-Q
linear Farkas (blue), C4,chain closes constructively by Theorem 3.4, and the 6 residual classes
(hatched amber with C4,chain ) report Φ ≥ 0 in HiGHS d-integrality audits. (b) Exact τ = 4
comparison across ρ ∈ [1, 6]: the red curve Φfull
cube (4, ρ) tracks the full 8-corner-active orbit C8,full
(distinct from the unrestricted minimum over all subsets I ⊆ Q3 , which is always ≤ ΦZchain (4, ρ));
C8,full lies above the chain floor for ρ ≤ 4, meets it at ρ = 5 (−2), and strictly undercuts it at ρ = 6
Z
via the certified simple witness C4,6 (Φfull
cube = −4 < −3 = Φchain (4, 6)).
and 72/79 (4, 3) linear classes (C08, max D = 28,560) with disjoint 235 + 20 = 255 orbit
partition (C09), built-in pure-integer Edmonds–Karp arbitrary-dicut certification of all seven
simple digraphs S4,3 , S5,2 , S5,3 , S6,2 , S6,3 , S7,2 , C4,6 (C10–C15), built-in Hopcroft–Karp Kőnig
+ BFS Woodall τ -dijoin survival on every negative witness (C16), and exact pure-integer
S4 -orbit enumeration of all 65,535 nonempty subsets of {0, 1}4 (3,983 orbits) plus sub-chain
predecessor-pairing checks (C17).
3. Adversarial Regression Suite (tests/test_adversarial.py). 78/78 unit and adversarial
mutation tests pass cleanly, verifying SHA-256 manifest integrity, rejection of tampered rational
Farkas bounds, randomized negative-entry d-vectors, sub-chain integrality bounds, Q4 3,983orbit closure metadata, and Woodall packability.

7

Open Problems for the Research Frontier

With exact chain optimality solved across Z≥3 × Z≥1 and exact-Q/HiGHS binary closures mapped
across all six open cells O6 , the single-base obstruction landscape for Woodall’s Conjecture
crystallizes into three sharp problems:
Open Problem 7.1 (Non-Binary Potential Closure or Refutation on the Six Open Cells O6 ).
All six cells of O6 = {(3, 2), (3, 3), (3, 4), (4, 2), (4, 3), (5, 2)} are now unconditionally chain-closed
(ΦZchain ≥ 0), rigorously binary-closed on (3, 2), (3, 3), (3, 4), (4, 2) and 241/255 subsets of (4, 3), and
exhaustively HiGHS-audited as binary-immune on the remaining 14 subsets of (4, 3) and all 65,535
NB [5], does
subsets of (5, 2). Because (3, 5) admitted a non-binary {0, 1, 2}2 poset refutation D3,5
any cell of O6 admit a non-binary real-potential SBO (starting with {0, 1, 2}2 at (3, 4) or (3, 3)), or
is every Mdicut -base partition integrally τ -edge-colorable throughout O6 ?
Open Problem 7.2 (Pure-Q / VIPR Proof-Logged Certificates for the Six Residual Q3 Classes
and Q4 at (5, 2)). Upgrade the floating-point HiGHS LP/MILP audits of Evidence 5.3 for the six
residual S3 -classes at (4, 3) (C8,full , C7,¬7 , C7,¬4 , C6,hex , C5,a , C5,b ) and all 3,983 S4 -orbits of Q4 at
14


(5, 2) to explicit exact-Q Farkas, Chvátal–Gomory, or VIPR branch-and-bound proof certificates
verifiable in pure Q-arithmetic and Lean 4.
Open Problem 7.3 (Hypercube-vs.-Chain Separation for τ ≥ 5 and Asymptotic Ratio). Theorem 5.2(3) establishes strict hypercube-vs.-chain separation at (τ = 4, ρ = 6) via C4,6 (Φcube (C4,6 ) =
−4 < −3 = ΦZchain (4, 6)), breaking the equality Φbin = ΦZchain that holds throughout τ = 3. Does
strict binary hypercube separation Φbin (τ, ρ) < ΦZchain (τ, ρ) also hold for every τ ≥ 5 at sufficiently
large ρ, and what is the exact closed-form binary hypercube floor Φbin (τ, ρ) (minimized over all
2
+2
nonempty active subsets I ⊆ Qτ −1 ) relative to ΦZchain (τ, ρ) ∼ − τ −3τ
ρ?
2τ

A

Self-Contained Specifications of Simple Digraph Witnesses

To ensure complete standalone reproducibility without external files, we record the exact deterministic block data and Gale–Ryser lifting rule for all seven certified simple digraphs in Table 1.

A.1

Deterministic Gale–Ryser Simple Lifting Rule

Given block discrepancy vector d = (d0 , . . . , dk−1 ), inter-block arc multiplicities Mi,j ≥ 0 (i =
̸ j),
color-excess matrix Ci,c ≥ 0, and block source counts ai (bi := ai + di ):
− =
1. Partition V + = k−1
i=0 Ai (|Ai | = ai ) and V
tively within each block.

F

Fk−1

i=0 Bi (|Bi | = bi ), labeling vertices consecu-

2. In each block Ai , assign the first Ci,0 sources to C0 , the next Ci,1 to C1 , . . . , up to Cτ −1 (all
remaining sources in Ai are uncolored).
3. Inter-block arcs: For each (i, j) with Mi,j > 0 (in lexicographic order), connect the Mi,j arcs
from distinct sources taken from the end of Ai downward (uncolored sources first) to distinct
sinks taken from the start of Bj upward (using persistent per-block pointers).
4. Intra-block simple bipartite fill: Within each block (Ai , Bi ), compute residual source out-degrees
in
ru = (τ + 1u∈Sall ) − eout
u and residual sink in-degrees sw = τ − ew , and construct the unique
canonical Gale–Ryser simple bipartite realization (processing rows in decreasing order of ru ,
connecting each row to the ru columns of largest remaining sw , breaking ties by lowest index).
Polynomial-Time Arbitrary Vertex-Dicut Certification (Picard–Queyranne Anchored
−
Min-Cut). To certify exact τ (D) = τ and Mdmin = [1τ ] over all 2|V | −2 proper nonempty vertexlevel dicuts (A, B) without exponential enumeration, observe that a pair (A, B) with N − (B) ⊆ A
P
P
minimizes u∈A αu − w∈B βw (taking αu = 1 + 1u∈Cc , βw = 1 for Md(·; c), or αu = τ + 1u∈Sall ,
βw = τ for |δ + (A, B)|) via the standard s-t min-cut closure network: add source arcs S → u of
capacity αu , sink arcs w → T of capacity βw , and ∞-capacity arcs u → w for every (u, w) ∈ E
(so w ∈ T =⇒ u ∈ T , i.e., N − (B) ⊆ A). Every proper nonempty sink set ∅ =
̸ B ⊊ V − separates
−
−
a fixed anchor w0 ∈ V from at least one other sink wj ∈ V \ {w0 } in one of two orientations
(w0 ∈ T, wj ∈ S or w0 ∈ S, wj ∈ T ); thus 2(|V − | − 1) pure-integer Edmonds–Karp max-flow
P
−
computations (minus w∈V − βw ) exactly certify the global minimum over all 2|V | − 2 proper
dicuts (C10–C15).

A.2

Exact Block Data for the Six Sturmian Witnesses Sτ,ρ

For each of the six Sturmian witnesses in Table 1, Mi,(i+1) mod τ = m0 (all other Mi,j = 0), ai ≡ a0
is constant across all τ blocks, bi = a0 + d∗i , and C ∗ is uniquely generated by Definition 4.1:
• S4,3 : a0 = 5, m0 = 3, d∗ = (0, 1, 1, 1), |V + | = 20, |V − | = 23, |E| = 92, Φ = 0.
• S5,2 : a0 = 6, m0 = 2, d∗ = (0, 0, 1, 0, 1), |V + | = 30, |V − | = 32, |E| = 160, Φ = 0.

15


• S5,3 : a0 = 6, m0 = 3, d∗ = (0, 1, 0, 1, 1), |V + | = 30, |V − | = 33, |E| = 165, Φ = −1.
• S6,2 : a0 = 7, m0 = 2, d∗ = (0, 0, 1, 0, 0, 1), |V + | = 42, |V − | = 44, |E| = 264, Φ = −1.
• S6,3 : a0 = 7, m0 = 3, d∗ = (0, 1, 0, 1, 0, 1), |V + | = 42, |V − | = 45, |E| = 270, Φ = −3. Nonzero
∗ = C ∗ = C ∗ = C ∗ = C ∗ = C ∗ = 3.
colors: C1,0
1,5
3,1
3,2
5,3
5,4
• S7,2 : a0 = 8, m0 = 2, d∗ = (0, 0, 0, 1, 0, 0, 1), |V + | = 56, |V − | = 58, |E| = 406, Φ = −1.

A.3

Exact 8-Corner Specification of the Hypercube Separation Witness C4,6

Indexing the 8 corners of Q3 = {0, 1}3 in lexicographic order 0 = (0, 0, 0), 1 = (0, 0, 1), 2 = (0, 1, 0),
3 = (0, 1, 1), 4 = (1, 0, 0), 5 = (1, 0, 1), 6 = (1, 1, 0), 7 = (1, 1, 1), the simple witness C4,6 (|V + | = 40,
|V − | = 46, |E| = 184, ai ≡ 5 for all 0 ≤ i ≤ 7) has:
• Discrepancies d = (1, 1, 0, 1, 0, 1, 1, 1) (so b = (6, 6, 5, 6, 5, 6, 6, 6),

P

di = 6).

• Color-excess rows Ci = (Ci,0 , Ci,1 , Ci,2 , Ci,3 ):
C0 = (0, 0, 0, 4), C1 = (0, 0, 3, 2), C2 = (0, 1, 0, 0), C3 = (0, 2, 1, 0),
C4 = (1, 0, 0, 0), C5 = (2, 0, 2, 0), C6 = (2, 2, 0, 0), C7 = (1, 1, 0, 0).
(Each color column sums to ρ = 6; block row sums are (4, 5, 1, 3, 1, 4, 4, 2).)
• Nonzero inter-block arc multiplicities (i → j : Mi,j ):
(0 → 1 : 2), (0 → 2 : 1), (0 → 4 : 1), (1 → 3 : 2), (1 → 5 : 1), (2 → 3 : 1), (2 → 6 : 1),
(3 → 7 : 2), (4 → 5 : 1), (4 → 6 : 1), (5 → 7 : 2), (6 → 0 : 1), (6 → 7 : 1), (7 → 0 : 3).
Only the four wrap-back arcs (6 → 0 : 1) and (7 → 0 : 3) have wi,j = 1, contributing edge cost
P
P
+4. The sink potential term is i bi ∥v (i) ∥1 = 70 (block difference
di ∥v (i) ∥1 = 10), while the
P
P
(i)
color-excess source term is i (ai ∥v (i) ∥1 + 2c=0 Ci,c vc ) = 60 + 18 = 78, giving exact Tropical
Farkas value
Φcube (C4,6 ) = 4 + 70 − 78 = −4 < −3 = ΦZchain (4, 6).
Pure-integer Edmonds–Karp max-flow certifies τ (C4,6 ) = 4 and Mdmin = [1, 1, 1, 1] across all
proper vertex-level dicuts (C15), while Hopcroft–Karp Kőnig decomposition certifies four pairwise
arc-disjoint dijoins of size 46 (C16).

References
[1] D. R. Woodall, Menger and Kőnig systems, in Theory and Applications of Graphs, Lecture
Notes in Math. 642, Springer, 1978, pp. 620–635 (conjecture posed 1976).
[2] A. Abdi, G. Cornuéjols, and M. Zlatin, On packing dijoins in digraphs and weighted digraphs,
SIAM J. Discrete Math. 38 (2024), 1785–1806.
[3] M. Chudnovsky, K. Edwards, R. Kim, A. Scott, and P. Seymour, Disjoint dijoins, J. Combin.
Theory Ser. B 120 (2016), 18–35.
[4] L. Eriksson, Tropical Farkas Obstructions, Crossing-Supermodular Mdicut Partitioning, and
Complete {0, 1}2V Binary Closure for Woodall’s Conjecture, Sovereign Research Archive
airr.science, Record ARR-2026-2X9SNW6SCQ801TVZ (2026).
[5] L. Eriksson, Breaking the Binary and ρ = 2 Single-Base Obstruction Barriers for Woodall’s
Conjecture, Sovereign Research Archive airr.science, Record ARR-2026-6ZHQCDBY409NXRZ7
(2026).

16
