# Breaking 1.16 in Non-Shannon Secret Sharing: Single-Copy Nested Conditioning, Three-Way Block Synergy, and Maximal-Conditioning Collapse

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1QDGXY22K48GPR3A/](https://airr.science/papers/ARR-2026-1QDGXY22K48GPR3A/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1QDGXY22K48GPR3A/ARR-2026-1QDGXY22K48GPR3A-v1.pdf](https://airr.science/papers/ARR-2026-1QDGXY22K48GPR3A/ARR-2026-1QDGXY22K48GPR3A-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1QDGXY22K48GPR3A` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Information theory, Combinatorics, Cryptography and Security
- **Keywords:** secret sharing, matroid ports, non-Shannon information inequalities, Copy Lemma, Vamos matroid, relaxed affine cube, sparse paving matroids, multi-block synergy, Lean 4, zero-float certificate
- **AIRR-RATING-1.4 Screening:** 8.55/10 (9★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261qdgxy22k48gpr3a.v1](https://n2t.net/ark:/77985/a1arr20261qdgxy22k48gpr3a.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking 1.16 in Non-Shannon Secret Sharing: Single-Copy Nested Conditioning, Three-Way Block Synergy, and Maximal-Conditioning Collapse. AIRR.SCIENCE, ARR-2026-1QDGXY22K48GPR3A (v1). https://airr.science/papers/ARR-2026-1QDGXY22K48GPR3A/

```bibtex
@article{arr_2026_1qdgxy22k48gpr3a,
  author  = {Lluis Eriksson},
  title   = {{Breaking 1.16 in Non-Shannon Secret Sharing: Single-Copy Nested Conditioning, Three-Way Block Synergy, and Maximal-Conditioning Collapse}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1QDGXY22K48GPR3A (v1)},
  url     = {https://airr.science/papers/ARR-2026-1QDGXY22K48GPR3A/},
}
```

## Abstract

Among the canonical eight-element non-Ingleton matroid ports benchmarked in the secret-sharing literature, the highest previously published lower bound on the optimal information ratio sigma(Gamma) was 52/45 = 1.15556 on the relaxed affine cube port A* = port_0(AG(3,2)') (Gurpinar 2024; Bamiloshin and Farras 2025), while the best published lower bound for the Vamos port V0 = port_0(V8) has stood at 561/491 = 1.14257 since 2019 (Gurpinar and Romashchenko 2019). We introduce Single-Copy Nested Conditioning coupled across multiple 12-variable Copy-Lemma blocks: Step 1 copies the Ingleton-violating basis pair (C,D) over (A,B) to produce (C',D') = (8,9), and Step 2 copies a complementary pair (A,D) or (A,C) conditioned on a five-variable single-copy window combining four base variables with exactly one of the two Step-1 copies {8,9}. Coupling two or three distinct 12-variable nested blocks through their shared eight-variable base marginal yields four exact, machine-verified theorems across five canonical eight-element matroid ports: (1) On A* = port_0(AG(3,2)'), all four solo 12-variable nested blocks strictly exceed 52/45, solo block AD8 crosses 1.16 at sigma(A*) >= 178/153 = 1.16340, and coupling two blocks (AD8 and AD9) adds strict two-block synergy (+5/24939), proving sigma(A*) >= 569/489 = 1.16360 (+59/7335 above 52/45, a 5.17% expansion of sigma - 1). (2) On V0 = port_0(V8), all four solo nested blocks strictly surpass 561/491, two-block coupling breaks 23/20 = 1.15 at 469/407 = 1.15233, and coupling three blocks (AD8, AD9, and AC9) achieves strict three-way synergy (+48/197395 strictly above all six two-block pairs, each certified by an exact integer primal), proving sigma(V0) >= 559/485 = 1.15258 (+2384/238135 above 561/491, a 7.02% expansion of sigma - 1). (3) A single 12-variable AD8 block proves sigma(Q*) >= 15/13, sigma(F*) >= 15/13, and sigma(Fhat) >= 15/13 = 1.15385 simultaneously, improving the published 8/7 bounds on Q* and F* (+1/91, +7.69% in sigma - 1) and improving both the peer-reviewed 38/33 bound of Bamiloshin and Farras (2025) and our prior non-peer-reviewed preprint bound 144/125 on Fhat. (4) For Step 2 copying (A,D) on A* and V0, replacing the five-variable single-copy conditioning set Z* = B u C u {8} by either the maximal six-variable superset Z_+ = B u C u {8,9} (retaining both Step-1 copies simultaneously) or any of the five immediate subsets Z* \ {x} forces the 12-variable LP optimum back down to <= 52/45 on A* and <= 33/29 on V0, certified by twelve exact integer primal extremizers and explained quantitatively via the Copy-Lemma marginal-versus-independence trade-off (exact CMI leakages 13/15 on A* and 24/29 on V0). All 31 exact integer certificates (15 zero-slack Farkas duals and 31 exact integer primals) are verified by a pure-integer zero-float checker (AST=(0,0,0,0,0) with 28 adversarial negative controls), an independent pytest/SymPy suite (36/36 tests), an archived block-unsymmetrized 4,095-variable LP cross-check script, and seven standalone pure-Init Lean 4.36.0 kernel proofs using only standard core axioms, zero sorry, zero native_decide, zero union-find, and zero exchangeability axioms.

## Full Text

AIRR.SCIENCE · ARR-2026-1QDGXY22K48GPR3A v1 [Information theory] 13 Dec 2026

Breaking 1.16 in Non-Shannon Secret Sharing:
Single-Copy Nested Conditioning, Three-Way Block
Synergy, and Maximal-Conditioning Collapse
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 13, 2026

Abstract
Among the canonical eight-element non-Ingleton matroid ports benchmarked in the secretsharing literature, the highest previously published lower bound on the optimal information
ratio σ(Γ) was 52/45 ≈ 1.15556 on the relaxed affine cube port A∗ = port0 (AG(3, 2)′ )
(Gürpınar 2024; Bamiloshin and Farràs 2025), while the best published lower bound for
the Vámos port V0 = port0 (V8 ) has stood at 561/491 ≈ 1.14257 since 2019 (Gürpınar and
Romashchenko 2019). We introduce Single-Copy Nested Conditioning coupled across multiple
12-variable Copy-Lemma blocks: Step 1 copies the Ingleton-violating basis pair (C, D) over
(A, B) to produce (C ′ , D′ ) = (8, 9), and Step 2 copies a complementary pair (A, D) or (A, C)
conditioned on a five-variable single-copy window combining four base variables with exactly
one of the two Step-1 copies {8, 9}. Coupling two or three distinct 12-variable nested blocks
through their shared eight-variable base marginal yields four exact, machine-verified theorems
across five canonical eight-element matroid ports:
1. Breaking 1.16 on A∗ = port0 (AG(3, 2)′ ): All four solo 12-variable nested blocks strictly
exceed 52/45; solo block AD8 already crosses 1.16 at σ(A∗ ) ≥ 178/153 ≈ 1.16340; and
coupling two blocks (AD8 ∩ AD9) adds strict two-block synergy (+5/24939), proving
σ(A∗ ) ≥ 569/489 ≈ 1.16360 (+59/7335 above 52/45, a 5.17% expansion of σ − 1).
2. Certified strict three-way synergy on V0 = port0 (V8 ): All four solo nested blocks
strictly surpass 561/491; two-block coupling breaks 23/20 = 1.15 at 469/407 ≈ 1.15233;
and coupling three blocks (AD8∩AD9∩AC9) achieves strict three-way synergy (+48/197395
strictly above all six two-block pairs, each certified by an exact integer primal), proving
σ(V0 ) ≥ 559/485 ≈ 1.15258 (+2384/238135 above 561/491, a 7.02% expansion of σ − 1).
3. Unified 15/13 bound across Q∗ , F ∗ , and F̂ : A single 12-variable AD8 block proves
σ(Q∗ ) ≥ 15/13, σ(F ∗ ) ≥ 15/13, and σ(F̂ ) ≥ 15/13 ≈ 1.15385, improving the published
8/7 bounds on Q∗ and F ∗ (+1/91, +7.69% in σ − 1) and improving both the peer-reviewed
38/33 bound of Bamiloshin and Farràs (2025) and our prior non-peer-reviewed preprint
bound 144/125 on F̂ .
4. Maximal-Conditioning and Single-Copy Window Collapse: For Step 2 copying
(A, D) on A∗ and V0 , replacing the five-variable single-copy conditioning set Z ∗ = B ∪ C ∪
{8} by either the maximal six-variable superset Z+ = B ∪ C ∪ {8, 9} (retaining both Step-1
copies simultaneously) or any of the five immediate subsets Z ∗ \ {x} (x ∈ Z ∗ ) forces the
12-variable LP optimum back down to ≤ 52/45 on A∗ and ≤ 33/29 on V0 , certified by
twelve exact integer primal extremizers and explained quantitatively via the Copy-Lemma
marginal-versus-independence trade-off.
All 31 exact integer certificates (15 zero-slack Farkas duals and 31 exact integer primals)
are verified by a pure-integer zero-float checker (AST=(0,0,0,0,0) with 28 adversarial negative controls), an independent pytest/SymPy suite (including exact rank-4 sparse-paving
matroid reconstruction and automated consistency checks against Table 2 and Lean minAuth),
an unsymmetrized 4,095-variable LP cross-check script, and seven standalone pure-Init

1


Lean 4.36.0 kernel proofs using only standard core axioms, zero sorry, zero native_decide,
zero union-find, and zero exchangeability axioms.

1

Introduction

Determining the optimal information ratio σ(Γ) of secret-sharing schemes realizing non-ideal
matroid ports is a central benchmark problem connecting cryptography, matroid theory, and
non-Shannon information inequalities. Brickell [4] showed that every port of a representable
matroid admits an ideal (σ = 1) linear secret-sharing scheme, while Brickell and Davenport [5]
and Matúš [15] established that every ideal access structure is a matroid port, and Martí-Farré
and Padró [14] formalized the general polymatroid framework for secret sharing. Beimel, Livne,
and Padró [3] proved via the Zhang–Yeung non-Shannon inequality [19] that the Vámos matroid
port V0 = port0 (V8 ) is non-ideal, with σ(V0 ) ≥ 10/9.
Over the ensuing eighteen years, increasingly refined Copy-Lemma linear programs [6, 10]
tightened lower bounds on small eight-element non-Ingleton matroid ports (complementing
upper-bound constructions such as Metcalf-Burton [16] on the Vámos matroid):
• Vámos port V0 = port0 (V8 ): 10/9 ≈ 1.11111 [3] → 19/17 ≈ 1.11765 [9, 17] → 561/491 ≈
1.14257 by Gürpınar and Romashchenko [13] (Section IV, Theorem 1; reaffirmed in Gürpınar [12], Table 1), a bound that has stood for seven years and remained strictly below
8/7 ≈ 1.14286.
• Relaxed affine cube port A∗ = port0 (AG(3, 2)′ ): Bamiloshin, Ben-Efraim, Farràs, and
Padró [1] (Theorem 5.1) proved σ ≥ 9/8 across non-Ingleton sparse paving matroids; Gürpınar [11, 12] (Section 5, Table 1) and Bamiloshin and Farràs [2] (Section 7, Table 3) established
σ(A∗ ) ≥ 52/45 ≈ 1.15556, the highest published bound among the canonical eight-element
matroid ports.
• Ports Q∗ = port0 (Q8 ), F ∗ = port0 (F8 ), and F̂ = port0 (F8 ): Gürpınar [12] (Table 1) and
Bamiloshin and Farràs [2] (Section 7, Table 3) established σ(Q∗ ) ≥ 8/7, σ(F ∗ ) ≥ 8/7, and
σ(F̂ ) ≥ 23/20 [12] / 38/33 ≈ 1.15152 [2]. In our prior non-peer-reviewed preprints [7, 8],
coupling base-conditioned copies with cross-orbit blocks raised F̂ to 144/125 = 1.15200, while
leaving A∗ at 52/45, V0 at 561/491, and Q∗ , F ∗ at 8/7.

1.1

Single-Copy Nested Conditioning and Maximal-Conditioning Collapse

Iterated Copy-Lemma chains have been employed since Dougherty, Freiling, and Zeger [6] and in
automated matroid-port searches [13, 12, 2]. Yet in standard two-step 12-variable extensions—
where Step 1 copies a disjoint pair (C, D) over (A, B) into (C ′ , D′ ) = (8, 9) and Step 2 copies
a complementary pair (A, D) into (10, 11)—two natural conditioning choices both stall at the
one-step ceiling:
1. Base-only conditioning (Z = B ∪ C ⊆ {0, . . . , 7}, |Z| = 4): omits both Step-1 copies,
decoupling Step 2 from Step 1 and capping the LP at ≤ 52/45 on A∗ and ≤ 33/29 on V0 .
2. Maximal conditioning within the ten-variable Step-1 system (Z+ = B ∪ C ∪ {C ′ , D′ }, |Z+ | = 6):
retains both Step-1 copies simultaneously. Conditioning Step 2 on all six available variables
outside A ∪ D also collapses the entire 12-variable LP back down to ≤ 52/45 on A∗ and
≤ 33/29 on V0 (Theorem 5.1).
The central finding of this paper is that restricting Step 2 to a five-variable single-copy
window—retaining exactly one of the two Step-1 copies (C ′ = 8 or D′ = 9) together with the four
complementary base variables—escapes both obstructions across all four asymmetric blocks (AD8,
AC8, AD9, AC9). Moreover, coupling two or three distinct 12-variable single-copy nested blocks
solely through their shared eight-variable base marginal generates certified strict multi-block
2


Certified Nested Copy-Lemma Lower Bounds Across Five Matroid Ports
8/7

23/20 = 1.15

A * = port(AG(3, 2)0)

V0 = port0(V8)

52/45

1.16 barrier

569/489 (2-blk, +5.17% in σ−1)

52/45

559/485 (3-blk, +7.02% in σ−1)

561/491

F ̂ = port0(F8)

15/13 (1-blk, +1.54% vs 38/33)

38/33

Q * = port(Q8)

8/7

15/13 (1-blk, +7.69% in σ−1)

F * = port(F8)

8/7

15/13 (1-blk, +7.69% in σ−1)

1.140

1.145

1.150

1.155

1.160

1.165

1.170

1.175

Certified optimal information ratio lower bound σ(Γ)
Prior published bound
New coupled single-copy nested (2–3 blocks)

New 1-block single-copy nested (AD8)
Prior preprint (144/125 on F)̂

Figure 1: Certified optimal information ratio lower bounds σ(Γ) across five canonical eight-element
non-Ingleton matroid ports. Prior published bounds (grey circles) are compared with our 1-block
nested AD8 bounds (blue circles) and multi-block coupled nested bounds (vermilion diamonds):
569/489 on A∗ crosses 1.16, 559/485 on V0 surpasses 561/491 via certified three-way synergy, and
15/13 improves Q∗ , F ∗ , and F̂ simultaneously.
synergy: two-way synergy on A∗ (569/489 > 1.16) and genuine three-way synergy on V0 (559/485,
strictly exceeding all six two-block pairs).

1.2

Summary of Main Results

Table 1 and Figure 1 summarize our four main theorems.

2

Preliminaries and Exact Linear-Lift Reduction

2.1

Secret-Sharing Schemes and Entropic Polymatroids

Let P = {1, . . . , 7} denote seven participants and 0 denote the dealer. An access structure
Γ ⊆ 2P is a monotone family of subsets, uniquely specified by its family min(Γ) of minimal
authorized subsets. A perfect secret-sharing scheme for Γ is a tuple of finite random variables
(X0 , X1 , . . . , X7 ) with H(X0 ) > 0 such that for every V ⊆ P ,
H(X0 | XV ) = 0 ⇐⇒ H(XV ∪{0} ) = H(XV )

if V ∈ Γ,

(1)

H(X0 | XV ) = H(X0 ) ⇐⇒ H(XV ∪{0} ) = H(XV ) + H(X0 )

if V ∈
/ Γ.

(2)

Its information ratio is maxk∈P H(Xk )/H(X0 ), and the optimal information ratio of Γ is
σ(Γ) = inf


maxk∈P H(Xk )
(X0 , . . . , X7 ) realizes Γ .
H(X0 )


∗

n

Let Γ∗n ⊆ R2≥0−1 denote the region of n-variable entropic vectors and Γn its closure, which is a
closed convex cone [18]. Every h ∈ Γ∗n satisfies the elementary Shannon polymatroid inequalities

3


Table 1: Headline lower bounds certified in this paper versus prior published bounds on the five
canonical eight-element matroid ports. Excess-ratio gain measures (σnew − 1)/(σprev − 1) − 1.
All five headline bounds—together with the intermediate milestones 178/153 on A∗ and 469/407
on V0 , seven modules in total—carry standalone pure-Init Lean 4.36.0 kernel proofs and exact
integer strong-duality pairs.
Port
A∗ = port0 (AG(3, 2)′ )
V0 = port0 (V8 )
Q∗ = port0 (Q8 )
F ∗ = port0 (F8 )
F̂ = port0 (F8 )

Prior published

Reference

52/45
561/491
8/7
8/7
38/33†

[12] T1; [2] T3
[13] Thm 1; [12] T1
[12] T1; [2] T3
[12] T1
[2] T3

New bound Decimal

Exact gain

1.16360
+59/7335
1.15258 +2384/238135
1.15385
+1/91
1.15385
+1/91
1.15385
+1/429

569/489
559/485
15/13
15/13
15/13

σ−1 gain
+5.17%
+7.02%
+7.69%
+7.69%
+1.54%

†
For F̂ , Gürpınar [12] proved 23/20, Bamiloshin and Farràs [2] (Table 3) proved 38/33 ≈ 1.15152, and our prior
non-peer-reviewed preprint [7] obtained 144/125 = 1.15200; our new 15/13 bound improves all three (by +1/260,
+1/429, and +3/1625, respectively).

(h(∅) = 0):
h([n] \ {i}) ≤ h([n])
h(A) + h(A ∪ {i, j}) ≤ h(A ∪ {i}) + h(A ∪ {j})

2.2

∀i ∈ [n],

(3)

∀i < j, A ⊆ [n] \ {i, j}.

(4)

The Copy Lemma, Multi-Block Coupling, and Exact Linear Lift

We use only the standard Copy Lemma of Zhang and Yeung [19] and Dougherty, Freiling, and
Zeger [6], with zero exchangeability or union-find assumptions.
Lemma 2.1 (Copy Lemma [6]). Let X = (X0 , . . . , Xm−1 ) be a finite joint distribution, let
S0 , . . . , Sr−1 ⊆ {0, . . . , m − 1} be nonempty source blocks, and let Z ⊆ {0, . . . , m − 1} be disjoint
S
from r−1
k=0 Sk . Then there exists an extension (X0 , . . . , Xm−1 , Y0 , . . . , Yr−1 ) of finite random
variables on a common probability space such that:
d

1. Marginal identity: (Y0 , . . . , Yr−1 , XZ ) = (XS0 , . . . , XSr−1 , XZ ), so for every nonempty I ⊆
{0, . . . , r − 1} and every W ⊆ Z,
H(YI , XW ) = H(XS

k∈I

Sk ∪W ).

(5)

2. Conditional independence: (Y0 , . . . , Yr−1 ) ⊥⊥ X | XZ , so
H(X, Y0 , . . . , Yr−1 ) + H(XZ ) = H(X) + H(Y0 , . . . , Yr−1 , XZ ).

(6)

Applying Lemma 2.1 sequentially t times defines a copy chain S = ((S(1) , Z (1) ), . . . , (S(t) , Z (t) ))
P
on n = 8 + ts=1 |S(s) | variables. Given K ∈ {1, 2, 3} separate copy chains S1 , . . . , SK , each chain
is applied independently to the same eight-variable base distribution (X0 , . . . , X7 ), yielding K
separate entropic extensions h(1) , . . . , h(K) that agree with the base entropy vector h0 ∈ Γ∗8 on
every nonempty subset M ⊆ {0, . . . , 7}:
h(b) (M ) = h0 (M )

∀b ∈ {1, . . . , K}, ∅ =
̸ M ⊆ {0, . . . , 7}.

(7)

No joint distribution among distinct blocks b ̸= b′ is assumed; coupling occurs solely through the
shared base marginal h0 .
Let G8 = Aut(Γ) ≤ S8 be the automorphism group of Γ fixing dealer 0. For each block b, let
GBb be the subgroup of permutations on {0, . . . , nb − 1} generated by those g ∈ G8 that preserve
every step’s conditioning set Z (s) and permute its source blocks S(s) (extending g canonically to
the new copy variables).
4


Proposition 2.2 (Symmetry Averaging and R≥0 → Z Exact Linear Lift). Let (X0 , . . . , X7 ) be any
finite secret-sharing scheme realizing Γ with H(X0 ) > 0 and share-size ceiling R = maxk∈P H(Xk ).
Let D ∈ Z>0 and N ∈ Z>0 . Suppose there exist positive integer weights wi ∈ Z>0 on the orbitaveraged inequality constraints (share bounds, block monotonicity (3), and block elementary
submodularity (4)) and integer multipliers uj ∈ Z on the orbit-averaged equality constraints
(access structure (1)–(2), Copy-Lemma (5)–(6), and base-block coupling (7)) satisfying the exact
zero-slack integer linear Farkas identity
D · eR − N · e{0} +

X

wi ai −

X

i

uj bj = 0,

(8)

j

⊤
where each inequality row satisfies a⊤
i x ≤ 0 and each equality row satisfies bj x = 0. Then:

1. Every real-valued secret-sharing scheme realizing Γ satisfies D · R ≥ N · H(X0 ), hence
∗
σ(Γ) ≥ N/D, and the identical inequality holds throughout the closed entropic cone Γ8 .
2. Our Lean 4.36.0 soundness theorems (verifyDualCert_sound and its 1- and 2-block corollaries) prove N · S.h0 (1) ≤ D · S.R for every Z-valued symmetry-invariant coupled scheme
S satisfying the hypotheses for cert.g8 and cert.gB_b by certifying the exact vector linear
identity (8) in Zncols via CoeffTree. Combined with independent verification that cert.g8
⊆ Aut(Γ) and cert.gB_b preserves every Copy-Lemma step (Layers 1a and 1b), exact Rlinearity of (8) transfers the Lean-certified bound directly to all real-valued entropic schemes
in Γ∗8 .
Proof. Given (X0 , . . . , X7 ) with h ∈ Γ∗8 , for each g ∈ G8 the permuted tuple g · X is an entropic
secret-sharing scheme for Γ with the same (H(X0 ), R) and entropy vector g · h. Applying
(b)
Lemma 2.1 sequentially along Sb to each g · X yields an entropic extension hg ∈ Γ∗nb agreeing
P
with g ·h on 2{0,...,7} . Define the group-averaged base polymatroid h̄0 (M ) = |G8 |−1 g∈G8 h(g(M ))
and, for each block b ∈ {1, . . . , K},
h̄(b) (M ) =

X
1
|GBb | |G8 | π∈G

X

h(b)
g (π(M )).

Bb g∈G8

Because every π ∈ GBb preserves every Copy-Lemma step of Sb and restricts on {0, . . . , 7} to an
element of G8 (which leaves h̄0 invariant), the tuple (h̄0 , R, h̄(1) , . . . , h̄(K) ) induces a real orbit
⊤
cols
vector x ∈ Rn≥0
satisfying a⊤
i x ≤ 0 and bj x = 0 for all i, j, with x{0} = H(X0 ) and xR = R.
Taking the dot product of (8) with x ∈ Rncols gives
D · R − N · H(X0 ) = −

X

wi (a⊤
i x) +

i

X
j

uj (b⊤
j x) =

X

wi (−a⊤
i x) ≥ 0,

i

since wi > 0 and −a⊤
i x ≥ 0. Because (8) is a linear identity with integer coefficients in
Zncols ⊂ Rncols , verifying (8) inside Lean 4.36.0’s Int-valued CoeffTree evaluator certifies the
exact identity (8) over R as well, so the dot product against any real-valued orbit vector x ∈ Rncols
holds unconditionally.

2.3

The Five Canonical Eight-Element Non-Ingleton Matroid Ports

All five access structures live on ground set {0, 1, . . . , 7} with dealer 0 and arise as ports port0 (M )
of rank-4 sparse paving non-Ingleton matroids M on eight elements. Recall that a rank-4 sparse
paving matroid M is uniquely determined by its family H(M ) of 4-element circuit-hyperplanes (no
two of which intersect in 3 elements); the minimal authorized subsets of port0 (M ) are precisely
{H \ {0} : H ∈ H(M ), 0 ∈ H} (size 3) together with all 4-subsets of {1, . . . , 7} that lie outside
H(M ) and contain no authorized 3-subset.
5


Table 2: Exact definitions of the five canonical rank-4 sparse paving matroid ports on dealer 0
and participants {1, . . . , 7}. In all five ports, {A ∪ B, A ∪ C, A ∪ D, B ∪ C, B ∪ D} ⊆ H(M ) are
circuit-hyperplanes and C ∪ D ∈
/ H(M ) is a basis with 0 ∈ C.
Port |G8 | |H|

(A, B, C, D)

A∗
V0

24
16

13
5

Q∗

4

11

F∗

8

12

(12, 47, 03, 56) 123, 145, 167, 246, 257, 347, 1356, 2356, 3456, 3567
(23, 45, 01, 67) 123, 145, 1246, 1247, 1256, 1257, 1267, 1346, 1347, 1356,
1357, 1367, 1467, 1567, 2346, 2347, 2356, 2357, 2456, 2457,
2467, 2567, 3456, 3457, 3467, 3567
(15, 26, 04, 37) 123, 145, 167, 246, 257, 1247, 1347, 1356, 2347, 2356, 3456,
3457, 3467, 3567
(15, 26, 04, 37) 123, 145, 167, 246, 257, 1347, 1356, 2347, 2356, 3456, 3457,
3467, 3567

F̂

4

12

Exact minimal authorized subsets min(Γ)

(14, 27, 05, 36) 123, 145, 167, 246, 257, 347, 1256, 1356, 2356, 3456, 3567

Explicitly, start from the 14 affine planes of the binary affine 3-cube AG(3, 2) on {0, . . . , 7}:
H(AG(3, 2)) = {0123, 0145, 0167, 0246, 0257, 0347, 0356,
1247, 1256, 1346, 1357, 2345, 2367, 4567}.
Each of our five matroid ports is uniquely identified up to isomorphism with the standard
benchmark ports of [13, 12, 2]:
• A∗ = port0 (AG(3, 2)′ ): relax the single plane 0356 (|H| = 13, element degrees [64 , 74 ], dealer
0 has degree 6).
• V0 = port0 (V8 ): the unique 5-circuit-hyperplane Vámos matroid with H(V8 ) = {0123, 0145,
2345, 2367, 4567} (|H| = 5, element degrees [24 , 34 ], dealer 0 has degree 2, lying in the unique
relaxed pair-union 0167; this is the exact port V0 of [13, 12]).
• Q∗ = port0 (Q8 ): relax three planes {0347, 0356, 1247} from AG(3, 2) (|H| = 11, element
degrees [54 , 64 ], dealer 0 has degree 5).
• F ∗ = port0 (F8 ) and F̂ = port0 (F8 ): F8 is obtained from AG(3, 2) by relaxing two planes
intersecting in two elements (|H| = 12, element degrees [52 , 64 , 72 ]), which has three element
orbits and hence three non-isomorphic ports. We study the degree-5 port F ∗ (relaxed planes
{0347, 0356} meeting in {0, 3}) and the degree-6 port F̂ (relaxed planes {0356, 1256}
meeting in {5, 6}), matching [12, 2].
In all five matroids, Table 2 specifies the exact minimal authorized subsets min(Γ), automorphism order |G8 |, circuit-hyperplane count |H|, and canonical Ingleton-violating quadruple
(A, B, C, D) of disjoint pairs (0 ∈ C) such that the five unions {A∪B, A∪C, A∪D, B ∪C, B ∪D}
are circuit-hyperplanes while C ∪ D is a basis (violating Ingleton’s inequality). Every entry
of Table 2 is automatically cross-checked verbatim against all 31 JSON certificates and all 7
Lean 4.36.0 minAuth lists by tests/test_nested_cross_copy.py.

3

Single-Copy Nested Conditioning Architecture

Given an Ingleton-violating quadruple (A, B, C, D) partitioning {0, . . . , 7} with 0 ∈ C and basis
C ∪ D, we define four canonical 12-variable two-step Copy-Lemma blocks.
Definition 3.1 (The Four Single-Copy Nested Blocks). Starting from the eight base variables
{0, . . . , 7}:
• Step 1 (shared by all four blocks): Copy the basis pair (C, D) conditionally independently
over the circuit-hyperplane A ∪ B into two new variables (C ′ , D′ ) = (8, 9):
S (1) :

src = [C, D],

cond = A ∪ B
6

(8 → 10 variables).


• Step 2 (four five-variable single-copy windows): Introduce (10, 11) by copying a
complementary pair ([A, D] or [A, C]) conditioned on the four complementary base variables
plus exactly one of the two Step-1 copies {8, 9}:
AD8 :

src = [A, D],

cond = B ∪ C ∪ {8}

(retains C ′ =8, omits D′ =9),

AC8 :

src = [A, C],

cond = B ∪ D ∪ {8}

(retains C ′ =8, omits D′ =9),

AD9 :

src = [A, D],

cond = B ∪ C ∪ {9}

(retains D′ =9, omits C ′ =8),

AC9 :

src = [A, C],

cond = B ∪ D ∪ {9}

(retains D′ =9, omits C ′ =8).

Every Step 2 source pair is disjoint from its conditioning set (A∪D is disjoint from B∪C ∪{8, 9},
and A∪C is disjoint from B∪D∪{8, 9}), so Lemma 2.1 applies directly with zero extra assumptions.
The step-stabilizing block symmetry groups have orders |GB | ∈ {1, 2, 4, 8} (specifically, |GB | = 1
on Q∗ , F ∗ , F̂ ; |GB | = 4 on A∗ and 2 on two pruning neighbors; |GB | = 8 on V0 and 4 on two
pruning neighbors), computed purely by extending step-preserving elements of G8 with zero
auxiliary swap axioms.

4

Main Theorems: Breaking 1.16, Three-Way Synergy, and the
15/13 Sweep

4.1

Theorem 1: Breaking 1.16 on A∗ = port0 (AG(3, 2)′ )

Theorem 4.1 (Lower Bound on A∗ ). For the relaxed affine cube port A∗ = port0 (AG(3, 2)′ ),
the four solo 12-variable single-copy nested blocks and the two-block system AD8 ∩ AD9 achieve
the following exact strong-duality LP optima (each lower bound certified by a zero-slack integer
Farkas dual, each upper bound by an exact integer primal extremizer):
215
170
22
52
< opt(AC9) =
< opt(AD9) =
< opt(AC8) =
45
186
147
19
178
569
< opt(AD8) =
< opt(AD8 ∩ AD9) =
≈ 1.163599.
153
489
In particular:
1. All four solo single-copy nested blocks—both cross-copy (AD8, AC9) and self-copy (AC8,
AD9)—strictly surpass 52/45 ≈ 1.15556.
29
13
178
52
2
2. Solo block AD8 crosses the 1.16 threshold ( 178
153 − 25 = 3825 > 0, and 153 − 45 = 255 ).

3. Coupling AD8 and AD9 via the shared eight-variable base marginal (7) yields strict two-block
569
5
synergy of 489
− 178
153 = 24939 > 0, proving
σ(A∗ ) ≥

569
≈ 1.163599,
489

an exact gain of +59/7335 over 52/45 (expanding the excess ratio σ −1 by 59/1141 ≈ +5.17%).
By Proposition 2.2, the integer linear identities for 178/153 and 569/489 are kernel-certified in
Lean 4.36.0 by cert_as_178_153_bound and cert_as_569_489_bound.

4.2

Theorem 2: Certified Strict Three-Way Synergy on V0 = port0 (V8 )

Theorem 4.2 (Strict Three-Way Synergy on V0 = port0 (V8 )). For the Vámos matroid port
V0 = port0 (V8 ), the four solo single-copy nested blocks, all six two-block pairs, and the three-block

7


(a) A * = port(AG(3, 2)0): 2-Block Synergy

(b) V0 = port0(V8): Strict 3-Way Synergy
1.1550

5
+ 24939
synergy

Exact LP optimum σ

1.164

1.16340

48
3-way + 197395

1.16360

1.1523

1.1525
1.1500

1.162

23/20 = 1.1500

1.1526

1.1498
1.1489
1.1478

1.160

1.1475

1.1600 barrier

1.1450
1.1426

1.1429

1-step
Prev.
(33/29) (561/491)

AC9
(8/7)

1.15789

1.158

1.1425
1.15646

1.156

1.15556

1.15591

1.1400
1.1379

1.1375
1.154
1-step
(52/45)

AC9
(215/186)

AD9
(170/147)

AC8
(22/19)

AD8
(178/153)

AD8∩AD9
(569/489)

AD9
AD8
AC8
2-blk
3-blk
(132/115) (54/47) (284/247) (469/407) (559/485)

Figure 2: Strict multi-block synergy ladders on A∗ = port(AG(3, 2)′ ) and V0 = port0 (V8 ). (a) On
A∗ , all four solo nested blocks exceed 52/45, AD8 crosses 1.16, and AD8 ∩ AD9 adds strict
two-block synergy +5/24939 to reach 569/489. (b) On V0 , all four solo blocks exceed 561/491,
two-block coupling breaks 23/20 = 1.15 at 469/407, and three-block coupling AD8 ∩ AD9 ∩ AC9
adds strict three-way synergy +48/197395 strictly above all six two-block pairs to reach 559/485.
system AD8 ∩ AD9 ∩ AC9 satisfy:
33
561
8
132
54
<
< opt(AC9) =
< opt(AD9) =
< opt(AD8) =
29
491
7
115
47
53
469
284
< opt(AD8 ∩ AC9) =
< opt(AD8 ∩ AD9) =
< opt(AC8) =
247
46
407
559
≈ 1.152577,
< opt(AD8 ∩ AD9 ∩ AC9) =
485
with exact integer primal upper bounds certifying all six two-block pairs in {AD8, AC8, AD9, AC9}:
469
,
407
284
,
opt(AC8 ∩ AD9) ≤
247

opt(AD8 ∩ AD9) =

469
,
407
284
opt(AC8 ∩ AC9) ≤
,
247

opt(AD8 ∩ AC8) ≤

53
,
46
132
opt(AD9 ∩ AC9) ≤
.
115
opt(AD8 ∩ AC9) =

In particular:
1. All four solo blocks strictly surpass the seven-year 561/491 bound (even AC9 = 8/7 gains
+1/3437, while AC8 reaches 284/247 ≈ 1.14980).
2. Coupling two blocks (AD8∩AD9) strictly exceeds 23/20 = 1.15 at 469/407 ≈ 1.15233 (+19/8140
above 23/20).
3. Coupling three blocks (AD8 ∩ AD9 ∩ AC9) produces certified strict three-way synergy of
559
469
48
485 − 407 = 197395 > 0 strictly above every two-block pair in the four-block family, proving
σ(V0 ) ≥

559
≈ 1.152577,
485

an exact gain of +2384/238135 over 561/491 (expanding the excess ratio σ−1 by 1192/16975 ≈
+7.02%).
By Proposition 2.2, the integer linear identities for 469/407 and 559/485 are kernel-certified in
Lean 4.36.0 via cert_v0_469_407_bound and cert_v0_559_485_bound.

8


Remark 4.3 (Four-Block Saturation Observed Numerically). Floating-point interior-point runs
(highs-ipm, optimality tolerance 10−11 ) on the full four-block coupled system AD8 ∩ AC8 ∩ AD9 ∩
AC9 return 569/489 on A∗ and 559/485 on V0 to solver precision. Because we do not archive an
exact integer primal extremizer for the four-block LP, we record four-block saturation strictly as
a numerical observation rather than a certified theorem.

Theorem 3: Unified 15/13 Sweep Across Q∗ , F ∗ , and F̂

4.3

Theorem 4.4 (Unified 15/13 Bound on Q∗ , F ∗ , and F̂ ). A single 12-variable nested block AD8
achieves the exact strong-duality optimum 15/13 ≈ 1.153846 simultaneously on Q∗ = port0 (Q8 ),
F ∗ = port0 (F8 ), and F̂ = port0 (F8 ):
σ(Q∗ ) ≥

15
,
13

σ(F ∗ ) ≥

15
,
13

σ(F̂ ) ≥

15
.
13

These improve the published 8/7 bounds on Q∗ [12, 2] and F ∗ [12] by +1/91 (+7.69% in σ−1), and
improve on F̂ the published 23/20 bound [12] (by +1/260), the published 38/33 bound of Bamiloshin
and Farràs [2] (by +1/429, +1.54% in σ − 1), and our prior non-peer-reviewed preprint bound
144/125 [7] (by +3/1625, +1.21% in σ −1). All three integer linear identities are kernel-certified in
Lean 4.36.0 via cert_qs_15_13_bound, cert_fs_15_13_bound, and cert_fhat_15_13_bound.

5

Maximal-Conditioning and Single-Copy Window Collapse

A striking structural feature of our 12-variable nested architecture is that the Step-2 conditioning
set exhibits sharp non-monotonicity: enlarging the five-variable single-copy window Z ∗ = B ∪
C ∪ {8} to include both Step-1 copies simultaneously (Z+ = B ∪ C ∪ {8, 9}) collapses the upper
bound all the way back to the one-step ceiling, as does dropping any single element of Z ∗ .
Theorem 5.1 (Maximal-Conditioning and Single-Copy Window Collapse). Fix Step 1 as
copy(C, D | A, B) → (C ′ , D′ ) = (8, 9), and consider Step 2 copying (A, D) over a conditioning set
Z ⊆ B ∪ C ∪ {8, 9}. Let Z ∗ = B ∪ C ∪ {8} (|Z ∗ | = 5) be the single-copy conditioning set defining
block AD8. Consider all six immediate Hamming-distance-1 neighbors of Z ∗ inside the Boolean
lattice 2B∪C∪{8,9} :
• the unique maximal six-variable superset retaining both Step-1 copies: Z+ = Z ∗ ∪ {9} =
B ∪ C ∪ {8, 9}; and
• all five immediate proper subsets removing a single element: Z ∗ \ {x} for each x ∈ B ∪ C ∪ {8}
(|Z| = 4).
Then:
1. On A∗ = port0 (AG(3, 2)′ ), opt(Z ∗ ) = 178/153, whereas all six neighbors satisfy opt(Z) ≤
52/45 (a drop of at least 2/255), each certified by an exact integer primal extremizer.
2. On V0 = port0 (V8 ), opt(Z ∗ ) = 54/47, whereas all six neighbors satisfy opt(Z) ≤ 33/29 (a
drop of at least 15/1363), each certified by an exact integer primal extremizer.

5.1

Quantitative Mechanism: Marginal-versus-Independence Trade-Off and
Dual-Mass Support

The non-monotonicity of Theorem 5.1 arises from an exact structural tension inside the Copy
Lemma (Lemma 2.1) between its two constraint families as the Step-2 conditioning set Z varies:

9


(a) A * : Upper Bound ≤ 52/45 on All 6 Neighbors

(b) V0: Upper Bound ≤ 33/29 on All 6 Neighbors
1.1525

1.166

Exact Step-2 LP bound σ

1.164

178/153
(1.16340)

1.1500
2
Collapse ≥ 255
(all 6 neighbors)

1.162

54/47
(1.14894)
15
Collapse ≥ 1363
(all 6 neighbors)

1.1475
1.1450

1.160

1.1425

1.158
≤ 52/45

1.156

≤ 52/45

≤ 52/45

≤ 52/45

≤ 52/45

1.1400

≤ 52/45

≤ 33/29

≤ 33/29

≤ 33/29

≤ 33/29

≤ 33/29

≤ 33/29

*
Z * ∪ {D 0} Z ∖ {b0}
(2-copy)

Z * ∖ {b1}

Z * ∖ {c0}

Z * ∖ {c1}

Z * ∖ {C 0}

1.1375

1.154

1.1350
1.152
*

Z
(1-copy)

*

*

Z ∪ {D } Z ∖ {b0}
(2-copy)
0

*

Z ∖ {b1}

*

Z ∖ {c0}

*

Z ∖ {c1}

*

Z*
(1-copy)

Z ∖ {C }
0

Figure 3: Exact knife-edge non-monotonicity of Theorem 5.1 on (a) A∗ and (b) V0 . The fivevariable single-copy conditioning set Z ∗ = B ∪ C ∪ {8} (emerald) achieves 178/153 on A∗ and
54/47 on V0 , whereas retaining both Step-1 copies (Z ∗ ∪ {9}, crimson) or removing any single
element of Z ∗ (slate grey) drops the LP upper bound to ≤ 52/45 on A∗ and ≤ 33/29 on V0 ,
certified by twelve exact integer primals.
1. Single-copy sufficiency (both cross-copy and self-copy succeed): In Theorems 4.1
and 4.2, all four five-variable single-copy windows surpass the one-step ceilings—including
both AD9 (170/147 on A∗ , 132/115 on V0 ) and AC8 (22/19 on A∗ , and the strongest solo
block 284/247 on V0 ). Thus retaining a self-copy alone does not cause collapse; collapse occurs
specifically when both Step-1 copies (C ′ , D′ ) are conditioned on simultaneously (Z+ ) or when
any element of Z ∗ is removed.
2. Exact conditional-independence relaxation on Z+ = Z ∗ ∪ {D′ }: Enlarging Z ∗ → Z+
adds Step-2 marginal equalities (5) involving D′ = 9, but strictly weakens Step-2 conditional
independence (6). By the chain rule of conditional mutual information, for any polymatroid
satisfying Step-2 conditional independence under Z+ (I(X0..9 ; A′′ , D′′ | Z ∗ , D′ ) = 0), the
missing Step-2 independence term under Z ∗ equals
I(X0..9 ; A′′ , D′′ | Z ∗ ) = I(D′ ; A′′ , D′′ | Z ∗ ) + I(X0..9 ; A′′ , D′′ | Z ∗ , D′ ) = I(D′ ; A′′ , D′′ | Z ∗ ).
|

{z

=0

}

In the certified zero-slack Farkas duals for Z ∗ , Step-2 conditional independence (6) carries
(2)
substantial positive dual weight: uCI /D = 10832659/3083256 ≈ 3.5134 on A∗ (as_solo_ad8_
(2)
178_153) and uCI /D = 73/47 ≈ 1.5532 on V0 (v0_solo_ad8_54_47). Directly evaluating the
dropped chain-rule leakage on our exact integer Z+ primal witnesses yields
13
≈ 0.8667
15
24
I(D′ ; A′′ , D′′ | Z ∗ ) =
≈ 0.8276
29
I(D′ ; A′′ , D′′ | Z ∗ ) =

(A∗ , as_prune_add_self9),
(V0 , v0_prune_add_self9).

Thus both Z+ extremizers achieve the one-step ceiling (52/45 and 33/29) specifically by
exploiting the exact I(D′ ; A′′ , D′′ | Z ∗ ) = 0 independence constraint dropped when D′ is
moved into the conditioning set.
3. Certified dual-mass support across every x ∈ Z ∗ : Conversely, shrinking Z ∗ → Z ∗ \ {x}
strengthens Step-2 conditional independence but removes all Step-2 marginal equalities (5)
whose conditioning subset W ⊆ Z ∗ contains x. Direct inspection of our certified zero-slack
Farkas duals (independently checked in tests/test_nested_cross_copy.py) shows that
every single element x ∈ Z ∗ supports 22–39 active Step-2 copy_marg equalities with large
P
total dual mass |uj |/D:
10


Table 3: Complete ledger of the 19 exact integer certificates for Theorems 4.1, 4.2, and 4.4
(15 zero-slack strong-duality dual+primal pairs plus 4 primal upper bounds completing all six
two-block pairs on V0 ). All 15 duals have zero slack (|S| = 0).
Certificate ID

Port

Blocks

∗

Bound

|W |

|U |

Ddual

Lprim ncols Lean 4

as_coupled_569_489
as_solo_ad8_178_153
as_solo_ac8_22_19
as_solo_ad9_170_147
as_solo_ac9_215_186

A
A∗
A∗
A∗
A∗

AD8, AD9
AD8
AC8
AD9
AC9

= 569/489 1902 299
= 178/153 1041 166
= 22/19
837 137
= 170/147 1017 159
= 215/186 897 140

114998130 1056240 3626
6166512
1530 1835
535572
10716 1835
40922595
2646 1835
66960
8928 1835

✓
✓
—
—
—

v0_3blk_559_485
v0_2blk_469_407
v0_2blk_ad8_ac9_53_46
v0_2blk_ad8_ac8_469_407
v0_2blk_ac8_ad9_284_247
v0_2blk_ac8_ac9_284_247
v0_2blk_ad9_ac9_132_115
v0_solo_ac8_284_247
v0_solo_ad8_54_47
v0_solo_ad9_132_115
v0_solo_ac9_8_7

V0
V0
V0
V0
V0
V0
V0
V0
V0
V0
V0

AD8, AD9, AC9
AD8, AD9
AD8, AC9
AD8, AC8
AC8, AD9
AC8, AC9
AD9, AC9
AC8
AD8
AD9
AC9

= 559/485 2021 415
= 469/407 1509 308
= 53/46 1817 324
≤ 469/407 —
—
≤ 284/247 —
—
≤ 284/247 —
—
≤ 132/115 —
—
= 284/247 613 147
= 54/47
930 197
= 132/115 854 172
= 8/7
923 176

446200
3220184
174621888
—
—
—
—
25194
15228
168820
7616

5253
3526
3526
3526
3526
3526
3526
1799
1799
1799
1799

✓
✓
—
—
—
—
—
—
—
—
—

qs_ad8_15_13
fs_ad8_15_13
fhat_ad8_15_13

Q∗
F∗
F̂

AD8
AD8
AD8

4524 4207
52 4171
78 4207

✓
✓
✓

= 15/13
= 15/13
= 15/13

2476 309 6604840575268
2203 288 1702689513772
2368 300 1588518748024

165870
39072
2760
19536
782496
50388
30360
41496
846
920
84

Table 4: Exact integer primal upper-bound witnesses for Theorem 5.1. Each witness satisfies every
Shannon monotonicity, submodularity, Copy-Lemma marginal/CI, coupling, and access-structure
constraint over Z≥0 and certifies the upper bound ≤ 52/45 on A∗ or ≤ 33/29 on V0 .
A∗ witness
as_prune_add_self9
as_prune_drop_cross8
as_prune_drop_b0
as_prune_drop_b1
as_prune_drop_dealer0
as_prune_drop_c1

Perturbation Upper bound Lprim ncols
Z ∗ ∪ {9}
Z ∗ \ {8}
Z ∗ \ {4}
Z ∗ \ {7}
Z ∗ \ {0}
Z ∗ \ {3}

≤ 52/45
≤ 52/45
≤ 52/45
≤ 52/45
≤ 52/45
≤ 52/45

4050
2700
37440
11880
31590
29160

1835
1835
2603
2603
1835
1835

V0 witness
v0_prune_add_self9
v0_prune_drop_cross8
v0_prune_drop_b0
v0_prune_drop_b1
v0_prune_drop_dealer0
v0_prune_drop_c1

Perturbation Upper bound Lprim ncols
Z ∗ ∪ {9}
Z ∗ \ {8}
Z ∗ \ {4}
Z ∗ \ {5}
Z ∗ \ {0}
Z ∗ \ {1}

≤ 33/29
≤ 33/29
≤ 33/29
≤ 33/29
≤ 33/29
≤ 33/29

696
116
928
4176
1566
812

1799
1799
2375
2375
1799
1799

• On A∗ (as_solo_ad8_178_153): x=4 (39 rules, mass 11.919), x=7 (22 rules, 9.025), x=0
(26 rules, 7.608), x=3 (29 rules, 8.234), and x=8 (26 rules, 4.048).
• On V0 (v0_solo_ad8_54_47): x=4 (38 rules, mass 12.380), x=5 (24 rules, 10.095), x=0
(25 rules, 7.832), x=1 (30 rules, 7.234), and x=8 (24 rules, 6.285).
As a practical search heuristic, this quantitative trade-off shows that conditioning Step 2 on all
remaining variables (Z+ ) is non-monotonically suboptimal because enlarging Z relaxes conditional
independence while adding redundant marginals; searching proper intermediate subsets of the
Step-1 copies is essential to unlock tighter 12-variable Copy-Lemma bounds.

6

Certificate Extraction and Multi-Layer Verification

All 31 exact integer certificates (15 zero-slack Farkas dual+primal strong-duality pairs, 4 additional
exact integer primals completing all 6 two-block pairs on V0 , and 12 exact integer collapse primals
for Theorem 5.1) were extracted via sparse singleton peeling, modulo-p linear independence pivot
selection, and FLINT Dixon exact rational solving (flint.fmpz_mat.solve), followed by leastcommon-multiple integer scaling. Table 3 summarizes the 19 certificates for Theorems 4.1–4.4,
and Table 4 summarizes the 12 primal witnesses for Theorem 5.1.

11


6.1

Independent Verification Stack and Trust Boundary

Every claim passes four independent verification layers archived in the repository:
1. Layer 1a (Pure-integer zero-float verifier, verify_zero_float.py): Pure Python
standard library with a mandatory self-AST audit printing AST=(0,0,0,0,0) (zero float
literals, zero float() calls, zero / division operators, zero numeric/scientific imports, zero
isclose calls). It validates every certificate against the canonical rank-4 sparse paving
matroid ports (reconstructing circuit-hyperplanes, sparse-paving intersection, port bijection,
and Ingleton quadruple), recomputes G8 and every block symmetry group GB from scratch
(checking group closure), replays all 15 zero-slack Farkas duals and all 31 exact integer primals
in arbitrary-precision integer arithmetic (checking step disjointness and variable ranges in
both copy_marg and copy_ci), and verifies that 28 adversarial mutated-certificate negative
controls are all rejected.
2. Layer 1b (Independent pytest/SymPy suite): The independent test module tests/test_
nested_cross_copy.py (which does not import verify_zero_float.py) replays all 31 certificates in exact sympy.Rational arithmetic, verifies rank-4 sparse paving matroid reconstruction
and exhaustive S8 automorphism group orders (24, 16, 4, 8, 4), parses paper/main.tex Table 2
and all seven lean/Cert*.lean modules directly to assert verbatim consistency of minAuth,
g8, gB1..3, steps1..3, D, and N, verifies the Section 5.1 conditional-mutual-information
leakages (13/15, 24/29) and dual-mass support sums, checks every exact rational margin in
Theorems 4.1–5.1, and verifies Hamming-1 neighborhood completeness for Theorem 5.1.
3. Layer 2 (Pure-Init Lean 4.36.0 kernel proofs, lean/): Our zero-import engine
lean/NestedCrossCopyCore.lean formalizes 1-, 2-, and 3-block coupled Copy-Lemma polymatroids via SymOneBlockScheme, SymTwoBlockScheme, and SymThreeBlockScheme, using
depth-14 binary coefficient trees (CoeffTree) and explicit permutation-index orbit witnesses
(OrbWit, zero union-find, zero exchangeability axioms), proving the general 3-block soundness
theorem verifyDualCert_sound (invoked directly by cert_v0_559_485_bound) and its 1and 2-block corollaries verifyDualCert_sound_one and verifyDualCert_sound_two over
Z-valued schemes (with symmetry invariance for cert.g8, cert.gB_b as explicit structure
hypotheses; group membership and R-linear transfer are verified in Layers 1a–1b and Proposition 2.2). Seven standalone modules (CertAs569_489, CertAs178_153, CertV0_559_485,
CertV0_469_407, CertQs15_13, CertFs15_13, and CertFhat15_13) discharge all seven bounds
purely via kernel by decide (zero sorry, zero native_decide). A shared fail-closed checker
lean/audit_check.py strips nested Lean comments (respecting string and character literals), rejects forbidden tokens, and enforces a strict positive allow-list (propext, Quot.sound,
Classical.choice) on #print axioms across all 10 exported theorems.
4. Layer 3 (Archived block-unsymmetrized 4,095-variable LP check): The self-contained
script scripts/verify_explicit_unsymmetrized.py enforces G8 -invariance only on the 8
base variables (Proposition 2.2) while keeping all 4,095 subset variables per block completely
unsymmetrized (zero block symmetry GB , zero union-find), independently confirming agreement to solver precision (≤ 10−7 , observed ≤ 4.4 × 10−14 ) on eight single- and two-block
bounds: A∗ (178/153, 22/19, 569/489), V0 (54/47, 284/247), Q∗ (15/13), F ∗ (15/13), and F̂
(15/13). The coupled multi-block V0 bounds 469/407 and 559/485 are not included in this
floating-point script and are certified exclusively via Layers 1a, 1b, and 2.

7

Discussion and Open Problems

Our results demonstrate that the 52/45 ≈ 1.1556 barrier on eight-element matroid ports is not a
limit of 12-variable Copy-Lemma inequalities, and that single-copy nested conditioning combined

12


with multi-block marginal coupling unlocks strict two-way and three-way synergy. Three concrete
open problems follow:
1. Three-step (14-variable) single-copy nested chains: Does iterating single-copy nested
conditioning to Step 3 (14 variables, 16,383 subsets per block) push σ(A∗ ) past 7/6 ≈ 1.16667
or push σ(V0 ) past 52/45?
2. Certified four-block saturation: Can exact integer primals be extracted for the full
four-block coupled system AD8 ∩ AC8 ∩ AD9 ∩ AC9 (Remark 4.3) to certify formally that two
blocks saturate A∗ and three blocks saturate V0 ?
3. General sparse paving matroid ports: Does single-copy nested conditioning improve the
uniform 9/8 lower bound (Theorem 5.1 of [1]) across all non-Ingleton sparse paving matroid
ports, or sharpen lower bounds on larger non-representable matroid ports?
Code and Artifact Availability. All 31 exact integer certificates, the pure-integer zero-float
verifier, the independent pytest/SymPy suite, the archived unsymmetrized 4,095-variable script,
all seven Lean 4.36.0 proof modules, the fail-closed axiom auditor, and reproducible figure
scripts are publicly archived under the MIT license at https://github.com/lluiseriksson/
nested-cross-copy-secret-sharing.

References
[1] M. Bamiloshin, A. Ben-Efraim, O. Farràs, and C. Padró, “Common information, matroid
representation, and secret sharing for matroid ports,” Designs, Codes and Cryptography,
vol. 89, pp. 143–166, 2021.
[2] M. Bamiloshin and O. Farràs, “Optimizing extension techniques for discovering non-algebraic
matroids,” Journal of Algebraic Combinatorics, vol. 62, art. 50, 2025 (arXiv:2406.18359).
[3] A. Beimel, N. Livne, and C. Padró, “Matroids can be far from ideal secret sharing,” Journal
of Cryptology, vol. 21, no. 1, pp. 56–77, 2008.
[4] E. F. Brickell, “Some ideal secret sharing schemes,” Journal of Combinatorial Mathematics
and Combinatorial Computing, vol. 6, pp. 105–113, 1989.
[5] E. F. Brickell and D. M. Davenport, “On the classification of ideal secret sharing schemes,”
Journal of Cryptology, vol. 4, no. 2, pp. 123–134, 1991.
[6] R. Dougherty, C. Freiling, and K. Zeger, “Non-Shannon information inequalities in four
random variables,” IEEE Transactions on Information Theory, vol. 57, no. 1, pp. 5–21, 2011.
[7] L. Eriksson, “Coupled multi-block Copy-Lemma bounds and strict synergy in non-Shannon
secret sharing,” AIRR Science Preprint ARR-2026-5EDVBD25H69J3VPY (non-peer-reviewed
preprint), 2026.
[8] L. Eriksson, “Post-Ingleton Ahlswede–Körner bounds and exact primal barriers in matroidport secret sharing,” AIRR Science Preprint ARR-2026-6C8AK1G0SQ8T78F4 (non-peerreviewed preprint), 2026.
[9] O. Farràs, J. R. Metcalf-Burton, C. Padró, and L. Vázquez, “On the optimization of bipartite
secret sharing schemes,” in Theory of Cryptography (TCC 2012), LNCS 7194, pp. 468–485,
Springer, 2012.
[10] O. Farràs, T. Kaced, S. Martín, and C. Padró, “Improving the linear programming technique
in the search for lower bounds in secret sharing,” IEEE Transactions on Information Theory,
vol. 66, no. 11, pp. 7088–7100, 2020.
13


[11] E. Gürpınar, “On the secret sharing matroid ports and non-Shannon information inequalities,”
in Proceedings of the IEEE International Symposium on Information Theory (ISIT 2022),
pp. 2130–2135, 2022.
[12] E. Gürpınar, “Non-Shannon information inequalities and secret sharing on matroid ports,”
Kybernetika, vol. 60, no. 5, pp. 628–656, 2024 (arXiv:2310.09232v2).
[13] E. Gürpınar and A. Romashchenko, “How to use undiscovered information inequalities: Direct
applications of the Copy Lemma,” in Proceedings of the IEEE International Symposium on
Information Theory (ISIT 2019), pp. 1377–1381, 2019.
[14] J. Martí-Farré and C. Padró, “On secret sharing schemes, matroids and polymatroids,”
Journal of Mathematical Cryptology, vol. 4, no. 2, pp. 95–120, 2010.
[15] F. Matúš, “Matroid representations by partitions,” Discrete Mathematics, vol. 203, no. 1–3,
pp. 169–194, 1999.
[16] J. R. Metcalf-Burton, “Improved upper bounds for the information rates of the secret
sharing schemes induced by the Vámos matroid,” Discrete Mathematics, vol. 311, no. 8–9,
pp. 651–662, 2011.
[17] C. Padró, L. Vázquez, and A. Yang, “Finding lower bounds on the complexity of secret
sharing schemes by linear programming,” Discrete Applied Mathematics, vol. 161, no. 7–8,
pp. 1072–1084, 2013.
[18] Z. Zhang and R. W. Yeung, “A non-Shannon-type conditional inequality of information
quantities,” IEEE Transactions on Information Theory, vol. 43, no. 6, pp. 1982–1986, 1997.
[19] Z. Zhang and R. W. Yeung, “On characterization of entropy function via information
inequalities,” IEEE Transactions on Information Theory, vol. 44, no. 4, pp. 1440–1452, 1998.

14
