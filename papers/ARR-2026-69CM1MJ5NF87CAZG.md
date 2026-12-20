# An Exact-Rational Dual Barrier for Order-8 Flag Algebras on the Petersen Inducibility Conjectures

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-69CM1MJ5NF87CAZG/](https://airr.science/papers/ARR-2026-69CM1MJ5NF87CAZG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-69CM1MJ5NF87CAZG/ARR-2026-69CM1MJ5NF87CAZG-v1.pdf](https://airr.science/papers/ARR-2026-69CM1MJ5NF87CAZG/ARR-2026-69CM1MJ5NF87CAZG-v1.pdf)
- **AIRR Identifier:** `ARR-2026-69CM1MJ5NF87CAZG` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics
- **Keywords:** inducibility, Flag Algebras, Petersen graph, iterated blow-up, semidefinite programming duality, bull-free house-free graphs, exact rational certification, Schur complement, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.60/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202669cm1mj5nf87cazg.v1](https://n2t.net/ark:/77985/a1arr202669cm1mj5nf87cazg.v1)

## How to Cite

> Lluis Eriksson (2026). An Exact-Rational Dual Barrier for Order-8 Flag Algebras on the Petersen Inducibility Conjectures. AIRR.SCIENCE, ARR-2026-69CM1MJ5NF87CAZG (v1). https://airr.science/papers/ARR-2026-69CM1MJ5NF87CAZG/

```bibtex
@article{arr_2026_69cm1mj5nf87cazg,
  author  = {Lluis Eriksson},
  title   = {{An Exact-Rational Dual Barrier for Order-8 Flag Algebras on the Petersen Inducibility Conjectures}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-69CM1MJ5NF87CAZG (v1)},
  url     = {https://airr.science/papers/ARR-2026-69CM1MJ5NF87CAZG/},
}
```

## Abstract

Two prominent open cases in the inducibility classification of 6-vertex graphs are the tree F_26 (edge set {01,02,05,13,45}, Kyzlasov's Petersen conjecture) and the unicyclic graph F_47 (C_5 with a pendant leaf, edge set {02,03,04,13,15,45}). The iterated blow-up Pet^{odot infty} of the Petersen graph achieves exact induced density 480/11111 ~ 0.0432004320 for both graphs, and Kyzlasov (2026) proved that lambda_bh(F_26) = 480/11111 within the hereditary class G^bh of bull-free and house-free graphs. In Bodnar, Gao, Leon, Liu, Pikhurko, and Sun (2026, arXiv:2606.00290, Table 3), standard order-8 CSDP produced upper bounds 0.0432004682 for F_26 (gap 3.62e-8) and 0.0432004546 for F_47 (gap 2.26e-8), leaving open whether order-8 Flag Algebras certify 480/11111 up to solver rounding. We resolve this question negatively and unconditionally. Constructing a single explicit rational probability distribution x*_bh supported exclusively on 2,230 bull-free and house-free 8-vertex graphs, and certifying positive semidefiniteness of its moment matrix M_sigma(x*_bh) >= 0 in exact integer arithmetic across all 170 order-8 Flag Algebra types (k in {0,2,4,6}), we prove simultaneously that SDP_8(F_26) >= SDP_8^bh(F_26) > 480/11111 = lambda_bh(F_26) and SDP_8(F_47) >= SDP_8^bh(F_47) > 480/11111. In particular, no order-8 Flag Algebra PSD certificate—even over all 170 types and even restricted to bull-free, house-free graphs—can prove either conjecture or recover Kyzlasov's theorem. We further explain the numerical '10^-8 mirage' through the exact rational kernel geometry of Pet^{odot infty}: the moment matrices P_sigma = M_sigma(x_Pet) exhibit fractal positive eigenvalues descending to 5.3694e-17 (k=4) and 1.6464e-17 (k=6, 50-digit verified), below IEEE-754 float64 epsilon (2.22e-16), whereas restricting to the exact rational nullspace ker_Q(P_sigma) exposes a rigid +1.45e-4 dual excess shared by both graphs (cos = 0.9983). All checks are independently verified by a zero-float, zero-dependency Python 3 verifier (AST = (0,0,0), 0 true divisions, exact integer LDL^T + strict Gershgorin dominance >= 1.28e24x across all 170 types) and backed by a standalone Init-only Lean 4.36.0 formalization (-DwarningAsError=true, 0 sorry, 10 exported theorems).

## Full Text

AIRR.SCIENCE · ARR-2026-69CM1MJ5NF87CAZG v1 [Mathematics] 13 Dec 2026

An Exact-Rational Dual Barrier for Order-8 Flag
Algebras
on the Petersen Inducibility Conjectures
Lluis Eriksson∗
December 2026

Abstract
Two prominent open cases in the inducibility classification of 6-vertex graphs are the tree
F26 (edge set {01, 02, 05, 13, 45}, Kyzlasov’s Petersen conjecture) and the unicyclic graph F47
(C5 with a pendant leaf, edge set {02, 03, 04, 13, 15, 45}). The iterated blow-up Pet⊙∞ of the
Petersen graph achieves exact induced density 480/11111 ≈ 0.0432004320 for both graphs, and
Kyzlasov (2026) proved that λbh (F26 ) = 480/11111 within the hereditary class G bh of bull-free
and house-free graphs. In the comprehensive 6-vertex Flag Algebra survey of Bodnár, Gao,
León, Liu, Pikhurko, and Sun (2026, Table 3), standard order-8 semidefinite programming
(CSDP) produced upper bounds 0.0432004682 for F26 (gap 3.62 × 10−8 ) and 0.0432004546
for F47 (gap 2.26 × 10−8 ), leaving open whether order-8 Flag Algebras actually certify the
conjectured value 480/11111 up to solver rounding.
We resolve this question negatively and unconditionally. Constructing a single explicit
rational probability distribution x∗bh ∈ ∆(G8bh ) ∩ Q12346
supported exclusively on 2,230 bull≥0
free and house-free 8-vertex graphs, and certifying positive semidefiniteness of its moment
matrix Mσ (x∗bh ) ⪰ 0 in exact integer arithmetic across all 170 even-size order-8 Flag Algebra
types (k ∈ {0, 2, 4, 6})—which we prove by root-extension congruence dominates all odd-size
types (k ∈ {1, 3, 5}) and all lower-order Flag Algebra products (2ℓ − k ≤ 8)—we establish
simultaneously:
480
= λbh (F26 ),
11111
480
SDP8 (F47 ) ≥ SDPbh
.
8 (F47 ) >
11111

SDP8 (F26 ) ≥ SDPbh
8 (F26 ) >

In particular, no order-8 Flag Algebra sum-of-squares certificate—using any combination
of even or odd types of order ≤ 8, and even restricted to bull-free, house-free graphs—can
establish either conjecture or reproduce Kyzlasov’s theorem. While the unconditional certified
lower bound on the order-8 SDP gap is +3.58 × 10−43 > 0 (whereas Table 3 of [2] bounds the
gap above by 3.62 × 10−8 ), we explain the numerical “10−8 mirage” through the exact rational
kernel geometry of Pet⊙∞ : the moment matrices Pσ = Mσ (xPet ) exhibit fractal positive
eigenvalues reaching down to 1.646 × 10−17 (verified to 50-digit precision), below IEEE-754
float64 precision (2.22 × 10−16 ), allowing floating-point solvers to leak O(102 ) weight into
im(Pσ ) at O(10−10 ) objective cost, whereas an auxiliary α-penalized problem over the exact
rational nullspace kerQ (Pσ ) exposes a rigid +1.45 × 10−4 kernel-level obstruction shared by
both graphs (cos = 0.9983). Every concrete witness check across all 2,230 graphs and 170
types is audited by a zero-float, zero-dependency pure-integer Python verifier (AST = (0, 0, 0))
implementing exact LDL⊤ plus strict Gershgorin diagonal dominance, complemented by
a standalone Init-only Lean 4.36.0 formalization (-DwarningAsError=true, 0 sorry, 12
theorems) of the Petersen subgraph census and the generic algebraic soundness, root-extension
congruence, and dual-barrier impossibility principles.
∗
Independent researcher, Eriksson Lab (airr.science). All exact rational certificates, pure-integer zerofloat verifier, and standalone Lean 4.36.0 formalization are publicly archived under the MIT license at https:
//github.com/lluiseriksson/petersen-n8-flag-barrier.

1


1

Introduction and Main Results

The inducibility λ(F ) of a k-vertex graph F , introduced by Pippenger and Golumbic [5], is the
asymptotic maximum density of induced copies of F in large n-vertex graphs:
∼ F}
#{S ⊆ V (G) : G[S] =
λ(F ) := lim max
.
n
n→∞ |V (G)|=n

k

For a hereditary graph class F, we analogously denote by λF (F ) the asymptotic maximum
induced density of F restricted to graphs G ∈ F. Since Razborov’s invention of Flag Algebras [6],
semidefinite programming (SDP) relaxations SDPN (F ) of finite order N ≥ k have resolved
numerous inducibility problems, including all 4-vertex graphs, nearly all 5-vertex graphs, and a
large fraction of 6-vertex graphs [1, 3, 2].
Among the remaining open 6-vertex cases highlighted in the recent systematic study of Bodnár,
Gao, León, Liu, Pikhurko, and Sun [2], two graphs stand out because both are conjectured to be
uniquely maximized by the same fractal limit object—the iterated blow-up Pet⊙∞ of the 10-vertex
Petersen graph Pet(10):
• F26 : the 6-vertex tree on {0, 1, 2, 3, 4, 5} with edge set {01, 02, 05, 13, 45} (degree sequence
(1, 1, 1, 2, 2, 3) with arm lengths (1, 2, 2) from the unique degree-3 vertex), the subject of
Kyzlasov’s Petersen inducibility conjecture [4];
• F47 : the 6-vertex unicyclic graph obtained by attaching a pendant leaf to C5 , with edge set
{02, 03, 04, 13, 15, 45} (degree sequence (1, 2, 2, 2, 2, 3)).
Both F26 and F47 occur exactly 60 times among the 10
6 = 210 induced 6-vertex subgraphs of
Pet(10), yielding the common iterated blow-up density


d(F26 , Pet⊙∞ ) = d(F47 , Pet⊙∞ ) =

60 · 6!
43200
480
=
=
≈ 0.043200432004320.
6
10 − 10
999990
11111

Remarkably, F26 and F47 are the only two connected 6-vertex graphs attaining this maximum
count of 60 in Pet(10) (whereas P6 does not occur in Pet(10) at all). Kyzlasov [4] proved the
restricted theorem that within the hereditary class G bh of bull-free and house-free graphs,
480
.
(1)
11111
On the computational side, Table 3 of [2] reports that standard order-8 Flag Algebra SDPs
solved with CSDP deliver upper bounds 0.0432004682 for F26 and 0.0432004546 for F47 —within
3.62 × 10−8 and 2.26 × 10−8 of 480/11111, respectively. Because such tiny gaps lie squarely at the
default interior-point stopping tolerance of double-precision SDP solvers, it remained completely
open whether SDP8 (F26 ) and SDP8 (F47 ) actually equal 480/11111 (awaiting only exact rational
rounding) or strictly exceed 480/11111.
λbh (F26 ) =

1.1

Main Theorems

Let G8 denote the set of all 12,346 isomorphism classes of 8-vertex graphs, let G8bh ⊂ G8 denote
the subset of 2,347 bull-free and house-free 8-vertex graphs, and let SPet ⊂ G8 denote the support
of Pet⊙∞ on 8-vertex graphs (|SPet | = 1,875). Let T8 denote the set of 170 even-size types σ of
order k ∈ {0, 2, 4, 6} (1 type for k = 0, 2 for k = 2, 11 for k = 4, and 156 for k = 6) with flag
size ℓ = (8 + k)/2, and let T≤8 denote the set of all pairs (σ, ℓ) with k = |V (σ)| ≥ 0, ℓ > k, and
2ℓ − k ≤ 8 (including all odd-size types k ∈ {1, 3, 5} and all lower-order flag products lifted to
order 8). For any hereditary class F ⊆ G8 , we define
n

SDPF
8 (F ) := inf c ∈ R : ∃{Qσ,ℓ ⪰ 0}(σ,ℓ)∈T≤8 s.t. ∀G ∈ F,
dF (G) +

X
(σ,ℓ)∈T≤8

2

(2ℓ−k→8)

tr Qσ,ℓ Mσ,ℓ

o

(G) ≤ c ,


(2)


G bh

bh
8
writing SDP8 (F ) := SDPG8 8 (F ) and SDPbh
8 (F ) := SDP8 (F ). Note that SDP8 (F ) ≥ SDP8 (F )
trivially, since imposing fewer constraints in (2) can only decrease the infimum. In Proposition 2.1
(2ℓ−k→8)
below we prove that every lifted moment matrix Mσ,ℓ
(G) with (σ, ℓ) ∈ T≤8 is a positive
conic combination of congruences of the 170 even-size matrices {Mσ (G)}σ∈T8 ; hence certifying
(2ℓ−k→8) ∗
Mσ (x∗bh ) ⪰ 0 on T8 automatically certifies Mσ,ℓ
(xbh ) ⪰ 0 across all of T≤8 (including all
odd-size types k ∈ {1, 3, 5} and all mixed-size SOS terms lifted via the chain rule).
Our main result proves a strict, unconditional separation simultaneously for both F26 and F47 ,
using a single exact rational dual witness supported inside G8bh .

Theorem 1.1 (Simultaneous Exact-Rational Dual Barrier at Order N = 8). There exists an
explicit rational probability distribution x∗bh ∈ ∆(G8 ) ∩ Q12346
≥0 , supported on 2,230 graphs all lying
in G8bh (bull-free and house-free), such that:
(i) For every one of the 170 order-8 Flag Algebra types σ ∈ T8 (k ∈ {0, 2, 4, 6}), the averaged
P
moment matrix Mσ (x∗bh ) = G∈G8 x∗bh (G) Mσ (G) is positive semidefinite over Q (vanishing
identically on flags containing an induced bull or house, and strictly positive definite on the
active bull-free, house-free flag subspace).
(ii) Simultaneously for both F26 and F47 ,
X
G∈G8

x∗bh (G) dF26 (G) >

480
11111

and

X

x∗bh (G) dF47 (G) >

G∈G8

480
.
11111

Consequently, by exact Flag Algebra weak duality,
480
= λbh (F26 ),
11111
480
SDP8 (F47 ) ≥ SDPbh
.
8 (F47 ) >
11111

SDP8 (F26 ) ≥ SDPbh
8 (F26 ) >

(3)
(4)

In particular, no order-8 Flag Algebra PSD certificate—over any combination of even or odd types
in T≤8 and even restricted to bull-free, house-free graphs—can prove either Petersen inducibility
conjecture or recover Kyzlasov’s theorem (1).
Remark 1.2 (Unconditional Strict Separation from the Graphon Cone). Because (1) is already
a proven theorem, inequality (3) is not conditional on the full Petersen conjecture: it provides
an unconditionally certified strict gap SDPbh
8 (F26 ) > λbh (F26 ) between the order-8 Flag Algebra
relaxation and the true graphon density cone on G bh .
Theorem 1.3 (Exact Rational Kernel Obstruction and the Fractal Spectral Mirage). Let Pσ :=
Mσ (xPet ) denote the exact rational moment matrices of Pet⊙∞ across all 170 order-8 types.
(i) Under the exact Wedderburn–Artin isotypic decomposition of the 14 types with k ∈ {0, 2, 4}
into 43 orbit-sparse symmetry blocks, the weighted exact rational rank of Pσ is 350 (nullity
2,893/3,243), and 15 antisymmetric blocks vanish identically (Pb ≡ 0) by arc-transitivity of
Pet(10). Across the 156 types with k = 6, exactly 39 types satisfy Pσ ≡ 0 and the remaining
117 have total exact rational rank 1,850 (nullity 5,638/7,488).
(ii) High-precision (50-digit) spectral computation on the exact rational matrices Pσ shows that
70 of the 350 nonzero eigenvalues for k ∈ {0, 2, 4} and 176 of the 1,850 nonzero eigenvalues
for k = 6 lie below 10−12 , descending to 5.3694 × 10−17 (isotypic block b = 9, k = 4) and
1.6464 × 10−17 (type t = 93, k = 6), both more than an order of magnitude below IEEE-754
float64 machine epsilon (2.22 × 10−16 ).

3


Target F
F26 (tree)
F47 (C5 +leaf)

Pet⊙∞ density

Table 3 UB [2]

Aux. excess (α=1)

Certified N = 8 separation

480/11111
480/11111

0.0432004682 (+3.6×10−8 )

+1.450×10−4

0.0432004546 (+2.3×10−8 )

+1.428×10−4

SDP8 (F26 ) ≥ SDPbh
8 (F26 ) > 480/11111
SDP8 (F47 ) ≥ SDPbh
8 (F47 ) > 480/11111

Table 1: Summary of order-8 Flag Algebra results on the two Petersen inducibility conjectures.
Column 4 reports the α=1 auxiliary kernel-penalized excess of (6) (not a lower bound on SDP8 −
480/11111); our exact-rational dual witness x∗bh ∈ ∆(G8bh ) certifies unconditionally that SDP8 (F ) ≥
−43 ).
SDPbh
8 (F ) > 480/11111 (with certified gap ≥ 3.57 × 10
(iii) Over the exact rational kernel kerQ (Pσ ) (the necessary complementary-slackness subspace of
any exact certificate attaining 480/11111), the auxiliary α-penalized dual problem (6) with
α = 1 attains objective 0.04334541 (auxiliary excess +1.450 × 10−4 ) for F26 and 0.04334320
(auxiliary excess +1.428 × 10−4 ) for F47 , driven by a nearly identical obstruction direction
(cos = 0.9983) that shifts probability mass from the 204 triangle-free graphs in SPet to the 1,671
triangle-containing modular-depth ≥ 2 graphs in SPet . (We emphasize that +1.450 × 10−4
is the α-dependent value of the auxiliary kernel problem (6) used to locate the obstruction
direction, not a quantitative lower bound on SDP8 (F ) − 480/11111, which Table 3 of [2]
bounds above by 3.62 × 10−8 .)
Theorem 1.4 (Formal Verification in Lean 4.36.0 and Pure-Integer Audit). The exact Petersen
subgraph census and the generic algebraic inference principles underlying Theorems 1.1–1.3 are formally verified in a standalone, Init-only Lean 4.36.0 file (PetersenInducibility.lean, compiled
with -DwarningAsError=true, 0 sorry, standard Lean 4 axioms only, zero Lean.ofReduceBool),
establishing:
(i) the exact 6-vertex subgraph census of Pet(10) (60 induced copies of F26 and 60 induced copies
of F47 , with constructive isomorphism witnesses on every copy) and the reduced fraction
60 · 6!/(106 − 10) = 480/11111;
(ii) the exact integer LDL⊤ plus Gershgorin diagonal-dominance PSD soundness theorem (ld lt
_p lu s_ ge rs hg or in _p sd ), trace inner-product nonnegativity (ps d_ tr ac e_ in ne r_ no
nn eg ), and conic congruence preservation (co ng ru en ce _p sd , co ni c_ co ng ru en ce _p
sd );
(iii) the general Flag Algebra dual-barrier impossibility theorem (du al _b ar ri er _i mp os si bi
li ty ) for both unrestricted and hereditary-restricted classes.
The concrete enumeration of Mσ (G) and every data hypothesis of ld lt _p lu s_ ge rs hg or
in _p sd and du al _b ar ri er _i mp os si bi li ty for our explicit 2,230-graph witness x∗bh
across all 170 types are independently verified by a zero-float, zero-dependency Python 3 script
(ve ri fy _p et er se n_ n8 _b ar ri er _e xa ct _q .p y , AST audit: 0 float literals, 0 float() calls,
0 true divisions /, 0 scientific imports).

2

Preliminaries: Order-8 Flag Algebras, Pet⊙∞ , and Bull/HouseFree Closure

2.1

Order-8 Flag Algebras and Exact Moment Matrices

Let Gm denote the set of unlabeled simple graphs on m vertices; for m = 1, . . . , 8, we have
|Gm | = 1, 2, 4, 11, 34, 156, 1,044, 12,346. A type σ of size k is a labeled graph on [k] := {1, . . . , k}.
A σ-flag of size ℓ is a graph on ℓ vertices equipped with an injective embedding θ : [k] → V (F )
whose image induces σ. At verification order N = 8, the relevant Flag Algebra types satisfy
k ≡ N (mod 2) and k ≤ N − 2, giving k ∈ {0, 2, 4, 6} with flag size ℓ = (N + k)/2 ∈ {4, 5, 6, 7}:
4


• k = 0 (1 type, ℓ = 4): nf = 11 flags, normalization denominator den0 = 84 = 70.


• k = 2 (2 types: E2 , K2 , ℓ = 5): nf = 120 flags per type, den2 =
ordered 2-tuples and unordered 3-subsets).

8 6
2 3 · 2 = 1,120 (counting

• k = 4 (11 types, ℓ = 6): nf = 272 flags per type, den4 = 8 · 7 · 6 · 5 · 42 = 10,080.


• k = 6 (156 types, ℓ = 7): nf = 26 = 64 flags per type, den6 = 8!/| Aut(σ)| = 40,320/| Aut(σ)|.
In total there are 1 + 2 + 11 + 156 = 170 types. For each type σ, each pair of σ-flags (Fa , Fb ) of
size ℓ, and each G ∈ G8 , let p(Fa , Fb ; G) denote the probability that a uniformly random choice
of labeled copy θ([k]) inducing σ (with 0 if σ does not embed) together with a uniform split of
the remaining 8 − k vertices into two disjoint sets A, B of size ℓ − k yields σ-flags isomorphic to
(Fa , Fb ). The symmetrized moment matrix Mσ (G) ∈ Qnf ×nf has entries
Mσ (G)a,b =


1
p(Fa , Fb ; G) + p(Fb , Fa ; G) .
2

For any probability vector x ∈ ∆(G8 ), we write Mσ (x) := G∈G8 x(G) Mσ (G). By Razborov’s
averaging operator [6], for every graphon W its 8-vertex subgraph distribution xW ∈ ∆(G8 ) satisfies
(2ℓ−k→8)
Mσ (xW ) ⪰ 0 for every σ ∈ T8 . Conversely, any dual vector x ∈ ∆(F) with Mσ,ℓ
(x) ⪰ 0 for
F
all (σ, ℓ) ∈ T≤8 satisfies SDP8 (F ) ≥ ⟨x, dF ⟩, since for any feasible primal certificate (c, {Qσ,ℓ ⪰ 0}),
P

c =

X

x(G) c ≥

G∈F

X

x(G) dF (G) +

G∈F

X

(2ℓ−k→8)

tr Qσ,ℓ Mσ,ℓ

(x) ≥ ⟨x, dF ⟩.


(σ,ℓ)∈T≤8

Proposition 2.1 (Root-Extension Domination of All Odd-Size and Lower-Order Types). Let
x ∈ ∆(G8 ) be any probability distribution such that Mσ (x) ⪰ 0 for all 170 even-size types σ ∈ T8
(k ∈ {0, 2, 4, 6}, ℓ = (8 + k)/2). Then for every pair (σ, ℓ) ∈ T≤8 (including all odd-size types
k ∈ {1, 3, 5} with N ′ = 2ℓ − k = 7 and all lower-order flag products with N ′ ≤ 6), the lifted order-8
(N ′ →8)
moment matrix Mσ,ℓ
(x) is positive semidefinite. Moreover, any mixed-size sum-of-squares
P
2
term [[( i ci Fi ) ]]σ whose constituent σ-flags satisfy maxi |V (Fi )| = ℓ with 2ℓ − k ≤ 8 evaluates
nonnegatively on x.
Proof. We proceed by induction on 8 − N ′ ∈ {0, 1, . . . , 6}, where N ′ := 2ℓ − k ≤ 8. For the base
case N ′ = 8, parity forces k = 2ℓ − 8 ∈ {0, 2, 4, 6}, so (σ, ℓ) ∈ T8 and Mσ (x) ⪰ 0 by assumption.
For the inductive step, suppose N ′ < 8 and set N := N ′ + 1 ≤ 8. For any N -vertex graph
H ∈ GN , the lifted moment matrix at order N is the uniform average over deleting one vertex
w ∈ V (H):
1 X
(N ′ →N )
(N ′ )
Mσ,ℓ
(H)a,b =
Mσ,ℓ (H − w)a,b .
N w∈V (H)
In the labeled formulation (counting injective type embeddings θ : [k] ,→ V (H) \ {w} and ordered
splits (A, B) of the remaining N ′ − k = 2(ℓ − k) vertices into sets of size ℓ − k, with normalization
denlab (σ, N ′ ) = N ′ !/((ℓ − k)!)2 ), the pair (θ, w) bijectively specifies an extended embedding
θ′ : [k + 1] ,→ V (H) with θ′ (k + 1) := w, inducing one of the 2k labeled (k + 1)-vertex extensions
σ ′ ∈ Ext(σ) of σ. The total denominator N ·denlab (σ, N ′ ) = N !/((ℓ+1−(k +1))!)2 = denlab (σ ′ , N )
matches identically. For each σ ′ ∈ Ext(σ), forgetting the (k+1)-st labeled vertex maps every (ℓ+1)′
vertex σ ′ -flag Fa′ ′ to a unique ℓ-vertex σ-flag πσ′ (Fa′ ′ ); letting Rσ′ →σ ∈ {0, 1}nf (σ ,ℓ+1)×nf (σ,ℓ) denote
the indicator matrix (Rσ′ →σ )a′ ,a := 1[πσ′ (Fa′ ′ ) ∼
=σ Fa ], and letting Pσ′ denote the flag-relabeling
permutation sending σ ′ to its canonical representative [σ ′ ] ∈ Tk+1 (with positive automorphism
ratio cσ′ > 0 when converting to unlabeled-type normalizations), we obtain the exact congruence
identity valid for every H ∈ GN :
(N ′ →N )

Mσ,ℓ

(H) =

X

(N )

cσ′ (Pσ′ Rσ′ →σ )⊤ M[σ′ ],ℓ+1 (H) (Pσ′ Rσ′ →σ ).

σ ′ ∈Ext(σ)

5


Lifting both sides linearly from N to 8 vertices (chain rule) and averaging over G ∼ x yields
(N ′ →8)

Mσ,ℓ

(x) =

(N →8)

cσ′ (Pσ′ Rσ′ →σ )⊤ M[σ′ ],ℓ+1 (x) (Pσ′ Rσ′ →σ ).

X
σ ′ ∈Ext(σ)

(N →8)

By the inductive hypothesis, each M[σ′ ],ℓ+1 (x) ⪰ 0, so conic congruence preservation (formalized
(N ′ →8)

in Lean 4 as conic_congruence_psd) yields Mσ,ℓ
(x) ⪰ 0. Finally, for any mixed-size SOS
P
2
expression [[( i ci Fi ) ]]σ with maxi |V (Fi )| = ℓ (2ℓ − k ≤ 8), each smaller flag Fi of size ℓi < ℓ lifts
P
linearly to ℓ-vertex σ-flags via the Flag Algebra chain rule Fi = F ′ ∈F σ p(Fi ; F ′ )F ′ , reducing the
ℓ

(2ℓ−k→8)

expression to a quadratic form v ⊤ Mσ,ℓ

2.2

(x) v ≥ 0.

The Iterated Petersen Graphon Pet⊙∞ and Exact N = 8 Densities

Let Pet(10) be the Petersen graph on {0, . . . , 9} (outer 5-cycle 0–1–2–3–4–0, inner 5-star 5–7–9–
6–8–5, spokes i ↔ i + 5). Its iterated blow-up Pet⊙∞ is the unique limit graphon obtained by
recursively replacing every vertex with an equal-weight copy of Pet(10).
For any m-vertex graph G, its exact density xPet (G) = d(G, Pet⊙∞ ) satisfies the finite rational
recurrence over vertex partitions of V (G) into r ≤ 10 nonempty parts mapped into V (Pet(10)):
X
1
xPet (G) =
10m − 10 P={V ,...,V }
1

2≤r≤m

r

X

r
Y

xPet G[Vj ] ,


(5)

ϕ:[r],→V (Pet(10)) j=1
compatible with G/P

where ϕ is compatible with G/P if for all distinct i, j ∈ [r], every vertex in Vi is adjacent to every
vertex in Vj whenever ϕ(i)ϕ(j) ∈ E(Pet(10)) and non-adjacent otherwise. Solving (5) bottom-up
in exact Q-arithmetic for m = 1, . . . , 8 yields exact rational densities for all 12,346 graphs in G8 :
• Exactly |SPet | = 1,875 graphs have xPet (G) > 0, with minG∈SPet xPet (G) ≈ 8.2555 × 10−12 .
• The exact least common multiple of all 1,875 denominators in xPet is the 23-digit integer
LPet = 64,595,997,262,902,737,749,689.
• Exact inner products satisfy

2.3

G∈SPet xPet (G) = 1 and ⟨xPet , dF26 ⟩ = ⟨xPet , dF47 ⟩ = 480/11111.

P

Closure of Bull-Free and House-Free Graphs Under Blow-Ups

Recall that the bull is the unique 5-vertex graph with degree sequence (1, 1, 2, 3, 3) (5 edges: a
triangle with two pendant leaves attached to distinct vertices), and the house is the complement
P5 of the 5-vertex path P5 (6 edges, degree sequence (2, 2, 2, 3, 3) with the two degree-3 vertices
adjacent, which uniquely distinguishes it from K3 ⊔ K2 ).
Lemma 2.2 (Hereditary Twin-Blow-Up Closure of G bh ). (i) Neither the bull nor the house contains a pair of true twins or false twins. Consequently, the hereditary class G bh is closed
under substituting any vertex by an arbitrary clique Kr or independent set Er ; in particular,
every uniform open or closed blow-up of a graph H ∈ G bh belongs to G bh .
(ii) Moreover, G bh is closed under modular substitution of any H ∈ G bh into Pet(10), hence
SPet ⊆ G8bh .
Proof. (i) Two distinct vertices u, v in a graph B are twins (true if uv ∈ E(B), false if uv ∈
/ E(B))
iff NB (u) \ {v} = NB (v) \ {u}. In the bull (triangle {a,b, c} with leaves d ∼ a, e ∼ b), the
neighborhoods outside {u, v} are pairwise distinct for all 52 = 10 pairs (e.g. N (d) = {a} =
̸ {b} =
N (e), N (a) \ {b} = {c, d} ̸= {c, e} = N (b) \ {a}, and c has degree 2 with N (c) = {a, b}). In
6


the house (5-cycle 0–1–2–3–4–0 with chord 14), the two degree-3 vertices satisfy N (1) \ {4} =
{0, 2} ̸= {0, 3} = N (4) \ {1}, and the three degree-2 vertices have neighborhoods {1, 4}, {1, 3},
{2, 4}, all pairwise distinct even after deleting any shared endpoint. If an induced bull or house B
appeared in a clique/independent-set blow-up of H ∈ G bh , it could contain at most one vertex
from each twin class (otherwise B would inherit twins), forcing B to be an induced subgraph of
H, a contradiction.
(ii) Since Pet(10) has girth 5, it contains no triangles (K3 ) and no 4-cycles (C4 ), whereas both
the bull and the house are 2-connected or contain a triangle, and every nontrivial module of a bull
or house is trivial (both graphs are prime with respect to modular decomposition). Indeed, any
proper module M (2 ≤ |M | ≤ 4) in a graph without twins must induce a connected or co-connected
graph on ≥ 3 vertices with uniform adjacency to V \ M ; direct inspection of all subsets of size
3, 4 in the bull and house shows no such module exists. Hence any induced bull or house in a
modular substitution H1 [H2 ] must lie entirely inside one module or project isomorphically to
an induced subgraph of the quotient Pet(10). Since Pet(10) is triangle-free (hence bull-free and
house-free), induction on substitution depth yields SPet ⊆ G8bh . Direct exhaustive enumeration
over canonical G7 and G8 (reproducible via build_interior_u_bh.c and x_pet_exact_n8.json
in the companion repository) confirms |G7bh | = 495 out of 1,044, |G8bh | = 2,347 out of 12,346, and
all 1,875/1,875 graphs of SPet lie in G8bh .
Remark 2.3. By contrast, SPet is not triangle-free: only 204 of the 1,875 graphs in SPet are
K3 -free, whereas the remaining 1,671 graphs acquire triangles by combining an edge inside a
substituted child copy of Pet(10) with a neighbor in a parent copy. This distinction turns out to
be the exact structural engine of the dual barrier in Section 4.

3

Exact Rational Kernel Geometry and the Fractal Nullspace
Mirage

3.1

Wedderburn–Artin Isotypic Reduction and Exact Rational Ranks

Each type σ carries a natural action of its automorphism group Aut(σ) by permuting labeled
vertices, commuting with Mσ (G) for every G ∈ G8 . For the 14 types with k ∈ {0, 2, 4} (total
dimension 3,243), decomposing Qnf into Aut(σ)-isotypic components yields 43 orbit-sparse blocks
(reducing matrix multiplication work by a factor of 8.18×), each admitting an exact primitive
integer basis Ub ∈ Znf ×mb with max |Ub | ≤ 3.
To determine the exact nullspace kerQ (Pσ ) without floating-point rank errors, we first ran
dual-modular Gaussian elimination modulo two distinct primes (109 + 7 and 109 + 9) and then
computed exact rational RREF over Q on every one of the 43 isotypic blocks (k ∈ {0, 2, 4}) and
all 156 types for k = 6:
• For k ∈ {0, 2, 4} (43 isotypic blocks, weighted total dimension 3,243): exact weighted rank is
350 and exact weighted nullity is 2,893. Remarkably, 15 antisymmetric isotypic blocks satisfy
Pb ≡ 0 identically, forced by the arc-transitivity and symmetry of Pet(10) (which reverses
odd-parity orientations within Aut(σ)).
• For k = 6 (156 types, total dimension 9,984): 39 types vanish identically on SPet (Pσ ≡ 0),
and the remaining 117 active types have total exact rational rank 1,850 (nullity 5,638/7,488
on active types).

3.2

The Fractal Spectral Scale and Why Floating-Point Solvers See a Mirage

Because xPet is generated by recursive powers of 10−1 down to 10−12 , the positive spectrum of
Pσ = Mσ (xPet ) spans more than 15 orders of magnitude. Table 2 summarizes the distribution

7


Eigenvalue magnitude band
[10−2 , 101 )
[10−4 , 10−2 )
[10−6 , 10−4 )
[10−8 , 10−6 )
[10−10 , 10−8 )
[10−12 , 10−10 )
[10−15 , 10−12 )
(0, 10−15 )
Max positive eigenvalue
Min positive eigenvalue (50-digit)

k ∈ {0, 2, 4} (weighted, rk 350)

k = 6 (rk 1,850)

2
25
53
80
48
72
62
8

0
1
297
430
513
433
168
8

1.659 × 10−1
5.36940 × 10−17 (b = 9, k = 4)

4.056 × 10−4
1.64643 × 10−17 (t = 93, k = 6)

Table 2: Exact-rank positive eigenvalue distribution of Pσ = Mσ (xPet ) across all 170 order-8 types.
The 50-digit mpmath checks confirm trace error < 1.4 × 10−54 and a > 40-order spectral gap
between the smallest positive eigenvalue (1.64643 × 10−17 ) and the exact zero kernel eigenvalues
(∼ 10−58 ).
of the 350 (weighted, k ∈ {0, 2, 4}) and 1,850 (k = 6) positive eigenvalues of Pσ , together with
50-digit mpmath verification of the smallest positive eigenvalues on the exact rational matrices.
This multiscale spectrum explains the “10−8 mirage” observed in double-precision Flag Algebra
solvers [2]. By complementary slackness, any exact order-8 certificate {Qσ ⪰ 0} attaining
c = 480/11111 must satisfy tr(Qσ Pσ ) = 0 for every σ, hence im(Qσ ) ⊆ kerQ (Pσ ). However,
when an unconstrained floating-point SDP solver optimizes c directly, it can place O(102 ) weight
in Qσ along eigenvectors of Pσ whose true eigenvalues are ∼ 10−14 to 10−17 . This leaks only
102 × 10−14 = 10−12 into the objective c—well below CSDP’s 10−8 stopping tolerance. In our own
diagnostic CSDP run with k ∈ {0, 2, 4} and sharp equalities on SPet , this spectral leakage drove
the numerical bound for F47 down to 0.0432004326 (within 6 × 10−10 of 480/11111, even closer
than the general Table 3 CSDP bounds 0.0432004682 and 0.0432004546 of [2]), while violating
exact complementary slackness by O(102 )!
To eliminate this spectral leakage cleanly, we formulate the auxiliary α-penalized kernel problem
on SPet (m = 1,875 sharp equalities):
min c + α

c, Qσ ⪰0

X

tr Qσ Πim(Pσ )


subject to dF (G) +

σ∈T8

X

tr Qσ Mσ (G) = c (∀G ∈ SPet ), (6)


σ∈T8

where α = 1 and Πim(Pσ ) is the orthogonal projector onto im(Pσ ) constructed from the exact rational
RREF kernel basis (so every nonzero eigenvalue of Pσ , even 10−17 , is promoted to eigenvalue 1.0
in Πim(Pσ ) ). Any exact order-8 certificate attaining c = 480/11111 must satisfy tr(Qσ Πim(Pσ ) ) = 0,
hence must achieve objective value 480/11111 in (6) for every α > 0. Conversely, note that the
optimal value of (6) depends on α and is not a direct lower bound on SDP8 (F ): its role is strictly
to isolate an obstruction direction y ∈ RSPet on kerQ (Pσ ) cleanly above floating-point noise, which
we then lift to an unconditional positive witness x∗bh in Section 4.
Solving (6) across all 170 types (43 isotypic k ∈ {0, 2, 4} blocks + 156 blocks for k = 6) with a
P
tiny stabilizing trace regularization τ = 10−9 (whose total objective contribution τ σ tr(Qσ ) ≈
2.7 × 10−7 is three orders of magnitude smaller than the dual excess) yields a sharp dual optimum
strictly exceeding 480/11111 by more than 1.4 × 10−4 :
• For F26 : dual objective 0.043345412 (excess +1.4498 × 10−4 , relative dual infeasibility 4.38 ×
10−17 ).
• For F47 : dual objective 0.043343200 (excess +1.4277 × 10−4 , relative dual infeasibility 4.59 ×
10−17 , relative primal-dual gap 9.45 × 10−10 ).
Crucially, the dual of (6) produces a vector y ∈ RSPet with G∈SPet y(G) = 1, ⟨y, dF ⟩ ≈ 0.043343,
and Mσ (y) + αΠim(Pσ ) + τσ I ⪰ 0, where after dividing by type normalizations the residual shift
P

8


on kerQ (Pσ ) is at most −6.25 × 10−11 for k ∈ {0, 2, 4} and −1.74 × 10−12 for k = 6—orders of
magnitude smaller than the strict positivity margins of ubh below.

4

The Schur-Complement Dual Barrier Construction

4.1

Lifting a Kernel Obstruction to an Unconditional Positive Distribution

The dual vector y ∈ RSPet from (6) has two defects that prevent it from serving directly as an
unconditional Flag Algebra dual barrier: (a) it has negative entries on some graphs in SPet (since
the constraints in (6) are equalities), and (b) Mσ (y) is only positive semidefinite on kerQ (Pσ ) (up
to O(10−13 ) solver rounding), while having negative eigenvalues of order O(1) on im(Pσ ).
Both defects are eliminated simultaneously by a three-component convex-like perturbation
using the Schur complement. First, we construct an exact rational canonical interior bull-free,
house-free graphon mixture ubh ∈ ∆(G8bh ):
Definition 4.1 (Canonical Bull/House-Free Interior Mixture ubh ). Let G7bh be the set of all 495
bull-free and house-free 7-vertex graphs. For each H ∈ G7bh and each diagonal type δ ∈ {0, 1}, let
WH,δ be the uniform 7-part step graphon with off-diagonal adjacency H and diagonal block density
δ (false twins for δ = 0, true twins for δ = 1). Define ubh ∈ ∆(G8bh ) as the exact uniform mixture
of all 2 × 495 = 990 graphons WH,δ , with exact common denominator 990 · 78 = 5,707,152,990.
By Lemma 2.2(i), every WH,δ is supported exclusively on G8bh , so Mσ (ubh ) ⪰ 0 for every σ ∈ T8
and vanishes identically on flags containing a bull or house. Direct computation shows that ubh
is supported on 2,192/2,347 graphs in G8bh and is strictly positive definite on the entire active
bull-free, house-free flag subspace across all 170 types (2,209 active flags for k ∈ {0, 2, 4} with
λmin = +4.161 × 10−8 ; 4,130 active flags across 121 active k = 6 types with λmin = +2.806 × 10−10 ,
and 0 zero eigenvalues on the active subspace).
Lemma 4.2 (Schur-Complement Lifting Lemma). Let yq ∈ QSPet satisfy
suppose ρ ∈ Q>0 is chosen such that:

G∈SPet yq (G) = 1, and

P

(a) (Mσ (yq ) + ρ Mσ (ubh )) ker (Pσ )bh ≻ 0 strictly on the active bull/house-free kernel subspace for
Q
every σ ∈ T8 , and
480
(b) ⟨yq + ρubh , dF ⟩ > (1 + ρ) · 11111
for both F ∈ {F26 , F47 }.

Then for all sufficiently small ε1 ∈ Q>0 , setting ε2 := ρε1 and
x∗bh := (1 − ε1 − ε2 ) xPet + ε1 yq + ε2 ubh

(7)

yields a rational probability distribution x∗bh ∈ ∆(G8bh ) ∩ Q12346
satisfying both hypotheses (i)
≥0
and (ii) of Theorem 1.1.
Proof. Since supp(xPet ) = SPet ⊆ G8bh , supp(yq ) ⊆ SPet , and supp(ubh ) ⊆ G8bh , we have
P
supp(x∗bh ) ⊆ G8bh and G x∗bh (G) = (1−ε1 −ε2 )+ε1 +ε2 = 1. For G ∈
/ SPet , x∗bh (G) = ε2 ubh (G) ≥ 0.
1
For G ∈ SPet , since xPet (G) > 0, choosing ε1 < 2 minyq (G)<0 xPet (G)/|yq (G)| ensures x∗bh (G) > 0.
For the objective excess, since ⟨xPet , dF ⟩ = 480/11111,
⟨x∗bh , dF ⟩ −


480
480 
= ε1 ⟨yq + ρubh , dF ⟩ − (1 + ρ)
> 0.
11111
11111

Finally, for each type σ ∈ T8 , restrict Mσ (x∗bh ) to its active bull/house-free flag subspace and split
orthogonally into im(Pσ ) ⊕ ker(Pσ )bh . Setting Y := Mσ (yq ) and U := Mσ (ubh ), the block matrix
reads
!
(1 − ε1 − ε2 )P11 + ε1 (Y11 + ρU11 ) ε1 (Y12 + ρU12 )
∗
Mσ (xbh ) =
.
ε1 (Y21 + ρU21 )
ε1 (Y22 + ρU22 )
9


+
Because P11 ⪰ λ+
min (Pσ )I ≻ 0, the (1, 1)-block is strictly positive definite for ε1 ≪ λmin (Pσ ), with
+
inverse bounded by O(1/λmin (Pσ )). Its Schur complement in the (2, 2)-block is

−1

S22 = ε1 (Y22 + ρU22 ) − ε21 (Y21 + ρU21 ) (1 − ε1 − ε2 )P11 + O(ε1 )

(Y12 + ρU12 ).

By hypothesis (a), the leading term is ⪰ cσ ε1 I with cσ > 0, while the subtracted term is
∗
O(ε21 /λ+
min (Pσ )). Hence S22 ≻ 0 for all sufficiently small ε1 > 0, proving Mσ (xbh ) ≻ 0 on the
active bull/house-free subspace.
Remark 4.3 (Blockwise Reconciliation of Margins and Independence from Floating-Point Diagnostics). Comparing global worst-case numbers across different k = 6 types might appear
tight at first glance, since the global minimum kernel residual of Mσ (yq ) is −1.736 × 10−12
1
whereas ρ · minσ λmin (Mσ (ubh )) = 400
· 2.806 × 10−10 ≈ 7.0 × 10−13 . In fact, these two global
extrema occur on different types: the worst Mσ (yq ) residual occurs at k = 6 type t = 146
1
where λmin (M146 (ubh )) = +1.071 × 10−8 (so 400
λmin (M146 (ubh )) = +2.68 × 10−11 ≫ 1.74 × 10−12 ),
whereas the worst Mσ (ubh ) minimum occurs at type t = 10 where M10 (yq ) ≡ 0. Evaluated block by
1
block across all 170 types for ρ = 1/400, the combined matrix (Mσ (yq ) + 400
Mσ (ubh )) ker (Pσ )bh is
Q

strictly positive definite on every type, with blockwise minimum +1.074 × 10−10 across k ∈ {0, 2, 4}
(block b = 17, type t = 6) and +1.603 × 10−14 across k = 6 (type t = 135, where the negative
eigenvalue −1.736 × 10−12 of Y135 and the +6.750 × 10−10 floor of U135 combine positively). Most
importantly, Lemma 4.2 and these numerical diagnostics serve purely as a design guide: the
unconditional proof of Theorem 1.1 does not rely on Lemma 4.2 or any floating-point error
bound, as Section 5 certifies Mσ (x∗bh ) ⪰ 0 directly in exact integer arithmetic across all 170 types
(including any 10−12 rationalization error of yq ).

4.2

Structural Anatomy of the Simultaneous Obstruction

A striking feature of the dual barrier is that the optimal obstruction vectors y26 and y47 of (6) are
nearly collinear:
cos(y26 − xPet , y47 − xPet ) = 0.998339.
Indeed, y47 alone achieves excess +1.4274 × 10−4 on F26 and +1.4277 × 10−4 on F47 , while y26
achieves +1.4498 × 10−4 on F26 and +1.2803 × 10−4 on F47 . Thus a single rational mixture x∗bh
breaks both conjectures simultaneously.
Decomposing y − xPet across the 204 triangle-free graphs in SPet versus the 1,671 trianglecontaining graphs in SPet reveals the exact combinatorial mechanism of the obstruction:
• The 204 triangle-free graphs lose total weight −0.428244 (for y26 ; −0.397586 for y47 ), contributing −0.034783 to ⟨y26 − xPet , dF26 ⟩.
• The 1,671 triangle-containing graphs (modular depth ≥ 2, possessing twins) gain the exact
opposite weight +0.428244, contributing +0.034928 to ⟨y26 − xPet , dF26 ⟩—a net positive gain
of +1.450 × 10−4 .
• The top five positive contributors to ⟨y − xPet , dF26 ⟩ are identical for both F26 and F47 (graph
IDs 6475, 9199, 5107, 139, 333, all containing triangles and twins, with 3 to 6 induced copies of
F26 and 0 to 7 induced copies of F47 ) and enter in the rigid exact ratio 2 : 2 : 2 : 1 : 2.
Intuitively, order-8 Flag Algebras cannot distinguish a true iterated Petersen blow-up from a
pseudo-distribution that slightly reweights modular-depth ≥ 2 substitutions relative to the trianglefree base scale, because enforcing full recursive consistency across depth 2 and 3 requires 9-vertex
(or higher) flag correlations.

10


5

Exact Integer Certification and Lean 4.36.0 Formal Kernel

5.1

Exact LDL⊤ + Gershgorin Certification in Z

While Lemma 4.2 guarantees the existence of x∗bh qualitatively, proving Theorem 1.1 unconditionally
requires an exact arithmetic verification of Mσ (x∗bh ) ⪰ 0 for all 170 types with concrete rational
parameters, free of floating-point error.
Scaling x∗bh by its exact common integer denominator W ∈ Z>0 yields exact integer weights
P
Xint (G) ∈ Z≥0 with G Xint (G) = W . For each type σ ∈ T8 , the scaled moment matrix
Mσint := 2 · denσ · W · Mσ (x∗bh )
has exact integer entries without any division (diagonal entries accumulate 2 Xint (G) cntσ (G, a, a)
and off-diagonal entries accumulate Xint (G) cntσ (G, a, b)).
To avoid exponential bit-length blow-up during exact Gaussian elimination on matrices of size
up to 242 × 242, we certify positive definiteness of Mσint on its active bull/house-free flag subspace
via the following exact integer decomposition:
Proposition 5.1 (Exact Integer LDL⊤ + Gershgorin Soundness). Let M ∈ Zn×n be symmetric,
and suppose there exist a scale SL ∈ Z>0 , a matrix L ∈ Zn×n , and a vector D ∈ Zn>0 such that the
exact integer residual
Eij :=

SL2 Mij −

n
X

Dk Lik Ljk

k=1

satisfies strict Gershgorin diagonal dominance: Eii > j̸=i |Eij | for all i ∈ {1, . . . , n}. Then
v ⊤ M v ≥ 0 for every v ∈ Zn (indeed v ⊤ M v > 0 for v ̸= 0).
P

Proof. Multiplying by 2SL2 > 0, we obtain the exact sum-of-squares identity
2SL2 v ⊤ M v = 2

n
X
k=1

Dk

n
X

Lik vi

2

+2

n 
X

i=1

i=1

Eii −

X
j̸=i


|Eij | vi2 +

X

|Eij | vi +sgn(Eij )vj

2

≥ 0.

i̸=j

Crucially, (L, D) is computed directly from Mσint − ησ I by fixed-point integer LDL⊤ with
scale SL = 10sσ (zero floats!), so the entire published certificate petersen_n8_bh_barrier_exa
ct_q.json requires only the 2,230 nonzero integers Xint (G) plus the per-block pairs (ησ , sσ )—a
human-readable file of 187.1 KB!
Concrete Certified Parameters and Quantitative Summary. Rationalizing the simultaP
neous dual witness y47 to denominator Dy = 1012 (preserving G∈SPet yq (G) = 1 exactly) and
setting
25
1
=
,
ε1 = 10−38 ,
ε2 = ρ ε1 = 2.5 × 10−41
ρ =
4
10
400
in (7) produces an explicit distribution x∗bh ∈ ∆(G8bh ) ∩ Q12346
with exact common integer
≥0
denominator W (80 decimal digits) supported on 2,230 bull-free, house-free graphs:
• Simultaneous strict excess in Z: For both F ∈ {F26 , F47 }, the exact integer inequality
P
11111 G Xint (G) cntF (G) > 480 · 28 · W holds strictly with a 43-digit positive integer margin,
corresponding to
480
≈ +3.5789 × 10−43 > 0,
11111
480
⟨x∗bh , dF47 ⟩ −
≈ +3.5756 × 10−43 > 0.
11111
⟨x∗bh , dF26 ⟩ −

(The tiny magnitude O(10−43 ) is purely an artifact of the Schur-complement scaling ε1 = 10−38
required to clear the 1.65 × 10−17 fractal eigenvalues of Pσ ; the separation itself is exact and
unconditional.)
11


Lean 4.36.0 Theorem

Role in Proof

Axioms

petersen_f26_exact_count
petersen_f47_exact_count
petersen_iterated_density_exact
ldlt_quadratic_nonneg
gershgorin_quadratic_nonneg
ldlt_plus_gershgorin_psd
psd_trace_inner_nonneg
dual_barrier_impossibility
congruence_psd
conic_congruence_psd
flag_algebra_bound_and_slack
positive_slack_exclusion

Exact count of F26 in Pet(10) is 60 (explicit iso)
Exact count of F47 in Pet(10) is 60 (explicit iso)
60 · 6! · 11111 = 480(106 − 10) ∧ gcd(480, 11111) = 1
⊤
Q = LDL⊤ , D ≥ 0 =⇒
P v Qv ≥ 0
Symm. E with Eii ≥
|Eij | =⇒ v ⊤ Ev ≥ 0
j̸=i
Prop.P
5.1 (M = LDL⊤ + E =⇒ M ⪰ 0)
Q=
wr ur u⊤
0), M ⪰ 0 =⇒ tr(QM ) ≥ 0
r (wr ≥P
x ≥ 0 on F , ⟨x, d⟩ > c
x, Mt (x) ⪰ 0 =⇒ SDPF > c
M ⪰ 0 =⇒ R⊤ M R P
⪰ 0 (no Classical.choice)
Me ⪰ 0, ce ≥ 0 =⇒
c R ⊤ Me Re ⪰ 0
e e e
Exact primal Flag Algebra upper bound & slack identity
Positive slack forces vanishing limit density on forbidden set

standard
standard
none
standard
standard
standard
standard
standard
propext, Quot
standard
standard
standard

Table 3: All twelve exported formal theorems in PetersenInducibility.lean (Lean 4.36.0,
Init-only, -DwarningAsError=true, 0 sorry).
• All 170/170 types certified in Z: Across all 170 order-8 types, 35 types (k = 6 types
containing an induced bull or house) vanish identically on supp(x∗bh ), and all 135 active blocks
(14 for k ∈ {0, 2, 4} of active dimensions 11 to 242, plus 121 for k = 6 of active dimensions up
to 64; total active dimension 6,339) pass Proposition 5.1 with SL = 1080 , Dk > 0, and strict
P
Gershgorin dominance ratio Eii / j̸=i |Eij | ≥ 1.28 × 1024 on every single row of every single
block. The independent zero-float verifier (verify_petersen_n8_barrier_exact_q.py,
AST audit (0, 0, 0) with 0 true divisions) re-verifies all 2,230 adjacency graphs, exact F26 /F47
counts, exact Z-excesses, and all 170/170 blocks in 185.2 s on 6 CPU threads.

5.2

Standalone Lean 4.36.0 Formalization

The exact Petersen 6-vertex subgraph census and the generic algebraic inference theorems underlying Theorem 1.1 and Proposition 2.1 are machine-checked in PetersenInducibility.lean
(Lean 4.36.0, Init-only, zero Mathlib, compiled cleanly with -DwarningAsError=true, 0 sorry,
standard Lean 4 axioms propext, Classical.choice, Quot.sound only, zero Lean.ofReduceBool
or trustCompiler). We note explicitly the division of labor: Lean 4 certifies the abstract soundness
theorems and the Petersen subgraph census, whereas the enumeration of Mσ (G) and the concrete
integer matrix checks on the 2,230-graph witness x∗bh across all 170 types are independently audited
by the zero-float, zero-dependency Python verifier (verify_petersen_n8_barrier_exact_q.py).
Table 3 lists all twelve exported Lean 4 theorems.

6

Implications and Open Problems

Our exact-rational barrier establishes definitively that resolving either Petersen inducibility
conjecture (F26 or F47 ) via Flag Algebras requires moving strictly beyond plain order-8 SDP
relaxations, even after restricting to bull-free and house-free graphs. Three natural directions
emerge:
1. Order-9 Symmetry-Reduced Flag Algebras. At N = 9, the active types have k ∈
{1, 3, 5, 7}. Determining whether SDPbh
9 (F26 ) = 480/11111 or whether a higher-order fractal
barrier persists at N = 9 is the immediate computational frontier; the exact-kernel penalty
method (6) restricted to SPet provides a fast Phase-B gate before attempting full N = 9 solves.
2. Hybrid Stability + Order-8 Arguments. Kyzlasov’s proof of (1) bypasses order-8 Flag
Algebras via structural stability in G bh . Can one combine an order-8 Flag Algebra stability
bound excluding non-G bh structures (using positive_slack_exclusion) with an analytic
local stability theorem around Pet⊙∞ for F47 ?

12


3. Generalizing the Fractal Nullspace Mirage. Other tight Table 3 entries in [2] with
O(10−8 ) gaps around iterated blow-ups (such as F46 and the iterated L(K8 ) / C5 constructions)
may exhibit the same fractal spectral leakage; applying exact rational RREF kernel projection
+ Schur-complement lifting provides a systematic test to separate true exactness from numerical
mirages across the entire 6-vertex inducibility table.

References
[1] J. Balogh, P. Hu, B. Lidický, and F. Pfender, Maximum density of induced 5-cycle is achieved
by an iterated blow-up of 5-cycle, European J. Combin. 52 (2016), 47–58.
[2] L. Bodnár, J. Gao, M. León, X. Liu, O. Pikhurko, and Z. Sun, Inducibility of 6-vertex graphs
via Flag Algebras, arXiv:2606.00290 (2026).
[3] D. Hefetz and M. Tyomkyn, On the inducibility of cycles, J. Combin. Theory Ser. B 133
(2018), 243–258.
[4] A. Kyzlasov, The Petersen graph maximizes the induced density of F26 in bull-free and
house-free graphs, preprint (2026).
[5] N. Pippenger and M. C. Golumbic, The inducibility of graphs, J. Combin. Theory Ser. B 19
(1975), 189–203.
[6] A. A. Razborov, Flag algebras, J. Symbolic Logic 72 (2007), no. 4, 1239–1282.

13
