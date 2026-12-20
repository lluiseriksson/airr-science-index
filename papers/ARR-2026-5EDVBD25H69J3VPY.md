# Catalytic Copy-Lemma Coupling, Goldilocks Conditioning-Set Pruning, and a Universal 53/47 Secret-Sharing Lower Bound for Non-Ingleton Sparse Paving Matroids

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5EDVBD25H69J3VPY/](https://airr.science/papers/ARR-2026-5EDVBD25H69J3VPY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5EDVBD25H69J3VPY/ARR-2026-5EDVBD25H69J3VPY-v1.pdf](https://airr.science/papers/ARR-2026-5EDVBD25H69J3VPY/ARR-2026-5EDVBD25H69J3VPY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5EDVBD25H69J3VPY` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Information theory, Combinatorics, Cryptography and Security
- **Keywords:** secret sharing, matroid ports, sparse paving matroids, information ratio, non-Shannon information inequalities, Copy Lemma, catalytic synergy, Dual Vamos matroid, Lean 4, zero-float certificate
- **AIRR-RATING-1.4 Screening:** 8.13/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265edvbd25h69j3vpy.v1](https://n2t.net/ark:/77985/a1arr20265edvbd25h69j3vpy.v1)

## How to Cite

> Lluis Eriksson (2026). Catalytic Copy-Lemma Coupling, Goldilocks Conditioning-Set Pruning, and a Universal 53/47 Secret-Sharing Lower Bound for Non-Ingleton Sparse Paving Matroids. AIRR.SCIENCE, ARR-2026-5EDVBD25H69J3VPY (v1). https://airr.science/papers/ARR-2026-5EDVBD25H69J3VPY/

```bibtex
@article{arr_2026_5edvbd25h69j3vpy,
  author  = {Lluis Eriksson},
  title   = {{Catalytic Copy-Lemma Coupling, Goldilocks Conditioning-Set Pruning, and a Universal 53/47 Secret-Sharing Lower Bound for Non-Ingleton Sparse Paving Matroids}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5EDVBD25H69J3VPY (v1)},
  url     = {https://airr.science/papers/ARR-2026-5EDVBD25H69J3VPY/},
}
```

## Abstract

We establish three interconnected breakthroughs in non-Shannon secret-sharing complexity for non-representable sparse paving matroids, all backed by exact integer strong-duality certificates and standalone pure-Init Lean 4.36.0 kernel proofs. First, we universally improve the general secret-sharing lower bound of Bamiloshin, Ben-Efraim, Farras, and Padro (Designs, Codes and Cryptography, 2021, Theorem 5.1) from sigma(Gamma) >= 9/8 = 1.125 to sigma(Gamma) >= 53/47 = 1.12765957... on at least eight ports of every non-Ingleton-compliant sparse paving matroid M = (Q, r) of arbitrary ground-set size |Q| >= 8 and rank r >= 4. Our proof kernel-certifies the exhaustive combinatorial covering 70 -> 16 -> 743 -> 39 minimal non-Ingleton 8-point sparse paving matroids and consistent port reduction 312 -> 142 into 142 distinct canonical ports in Lean 4.36.0 (with exact S_8-non-isomorphism and Aut(M)-orbit minimality independently verified in Layers 1-2), and certifies exact zero-slack integer Farkas duals (|S|=0) for all 142/142 canonical ports (78 via 12-variable two-copy blocks, 3 via 12-variable single-copy blocks, and 61 including V* via a new 12v+10v pruned catalytic coupling at 53/47). Second, we resolve the sole explicit open failure among the nine classic 8-point matroid ports reported by Gurpinar (extended preprint arXiv:2310.09232v2, Section 6): the dual Vamos port V* = V_0* = V_1, establishing sigma(V*) >= 53/47 via Pure Catalytic Synergy (coupling B_uncond at 9/8 with a 10v pruned block B_cond = copy(6,7|1,2,4) whose solo optimum is the trivial Shannon bound 1, while RM-Duality saturates at 9/8) and the Goldilocks Conditioning-Set Pruning Theorem (all 13 nonempty comparable subsets/supersets of Z*={1,2,4} collapse identically back to 9/8, certified by 21 exact integer certificates). Third, via Cross-Violation Coupling on Fhat, we establish sigma(Fhat) >= 144/125 = 1.152000, strictly improving both Gurpinar's 23/20 (+1/500) and Bamiloshin and Farras's standing 2025 world record 38/33 (+2/4125, J. Algebraic Combinatorics 2025, Table 3), with both targeted Ingleton violations equalizing identically to -68/125 at our archived optimal primal witness (6 exact integer certificates). All 169 exact integer certificates pass our pure-stdlib zero-float verifier (AST=(0,0,0,0), 28/28 mutated-JSON negative controls), code-independent pytest/SymPy suite (4/4), and standalone pure-Init Lean 4.36.0 kernel proofs (29/29 audited theorems, -DwarningAsError=true, 0 sorryAx, 0 native_decide).

## Full Text

AIRR.SCIENCE · ARR-2026-5EDVBD25H69J3VPY v1 [Information theory] 13 Dec 2026

Catalytic Copy-Lemma Coupling, Goldilocks
Conditioning-Set Pruning,
and a Universal 53/47 Secret-Sharing Lower Bound for
Non-Ingleton
Sparse Paving Matroids
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 13, 2026

Abstract
We establish three interconnected breakthroughs in non-Shannon secret-sharing complexity for non-representable sparse paving matroids, all backed by exact integer strong-duality
certificates and standalone pure-Init Lean 4.36.0 kernel proofs.
First, we universally improve the general secret-sharing lower bound of Bamiloshin, BenEfraim, Farràs, and Padró (Designs, Codes and Cryptography, 2021, Theorem 5.1) from σ(Γ) ≥
9/8 = 1.125 to
53
= 1.12765957 . . .
σ(Γ) ≥
47
on at least eight ports of every non-Ingleton-compliant sparse paving matroid M = (Q, r) of
arbitrary ground-set size |Q| ≥ 8 and rank r ≥ 4. Our proof kernel-certifies the exhaustive
combinatorial covering 70 → 16 → 743 ↠ 39 minimal non-Ingleton 8-point sparse paving
matroids and consistent port reduction 312 ↠ 142 into 142 distinct canonical ports in Lean 4.36.0
(with exact S8 -non-isomorphism and Aut(M )-orbit minimality independently verified in Layers 1–
2), and certifies exact zero-slack integer Farkas duals (|S| = 0) for all 142/142 canonical ports
(78 via 12-variable two-copy blocks, 3 via 12-variable single-copy blocks, and 61—including
V ∗ —via a new 12v+10v pruned catalytic coupling at 53/47).
Second, we resolve the sole explicit open failure among the nine classic 8-point matroid ports
reported by Gürpınar (extended preprint arXiv:2310.09232v2, Section 6, accompanying [12]):
the dual Vámos port V ∗ ∼
= V0∗ ∼
= V1 , establishing the certified world record σ(V ∗ ) ≥ 53/47
(strictly improving 9/8, ∆ = +1/376). We prove two structural phenomena explaining both how
the 9/8 barrier is broken and why standard Copy-Lemma schemes fail on V ∗ : (i) Pure Catalytic
Synergy: coupling the 12-variable unconditional block Buncond (opt = 9/8) with a 10-variable
pruned conditional block Bcond = copy(6, 7 | 1, 2, 4) whose solo optimum is the trivial Shannon
bound opt(PBcond ) = 1 yields exact coupled optimum opt(PBuncond ∩ PBcond ) = 53/47, whereas
Resolution–Multiplicity Duality saturates identically at 9/8; (ii) the Goldilocks Conditioning-Set
Pruning Theorem: over all 13 nontrivial comparable conditioning sets around Z ∗ = {1, 2, 4}
inside {0, . . . , 5} (all 6 nonempty proper subsets and all 7 proper supersets; the empty set Z = ∅
trivially imposes no non-Shannon cut and also sits at 9/8), the coupled LP optimum collapses
identically back to 9/8, certified by 13 exact integer primal polymatroids.
Third, via Cross-Violation Coupling on the 8-point matroid port F̂ , we establish the new
certified world record
144
σ(F̂ ) ≥
= 1.152000,
125
strictly improving both Gürpınar’s 12-variable Copy-Lemma bound 23/20 = 1.15 (ISIT 2022,
Theorem 2; Kybernetika 2024, Theorem 4.2 and Table 2; extended preprint arXiv:2310.09232v2,
Theorem 4.6; ∆ = +1/500) and the standing world record 38/33 = 1.151515 . . . established via
4-AK extensions by Bamiloshin and Farràs (Journal of Algebraic Combinatorics, 2025, Table 3;

1


∆ = +2/4125). At our archived exact rational coupled primal optimum (L = 124,500), the two
distinct coupled Ingleton violations equalize identically to −68/125.
Every certificate uses only bare-minimum Copy-Lemma marginal identity and conditional
independence (zero exchangeability axioms) and is audited within a three-layer verification
architecture (with exact layer scopes delineated in Section 6): (i) a pure-stdlib zero-float Python
verifier (AST=(0,0,0,0)) checking all 169 exact integer certificates (21 for V ∗ , 6 for F̂ , 142
universal duals), the exhaustive 743 → 39 → 142 classification (including S8 -distinctness and
orbit minimality), and 28/28 planted negative controls; (ii) a code-independent pytest/SymPy
rational suite with explicit subgroup closure checks; and (iii) standalone pure-Init Lean 4.36.0
kernel proofs of the headline dual inequalities for V ∗ and F̂ , symmetry-group validity, and
the exhaustive combinatorial covering (29/29 audited theorems, -DwarningAsError=true, zero
sorryAx, zero native_decide). All verification code, certificates, and Lean proofs are archived
at https://github.com/lluiseriksson/universal-matroid-secret-sharing (MIT
license).

1

Introduction

In secret sharing, a dealer p0 distributes a random secret X0 among a finite set of participants
P = {1, . . . , n} as shares (X1 , . . . , Xn ) according to a monotone access structure Γ ⊆ 2P so that
every authorized coalition A ∈ Γ recovers X0 without error (H(X0 | XA ) = 0) while every
unauthorized coalition B ∈
/ Γ learns zero information about X0 (H(X0 | XB ) = H(X0 )). The
optimal information ratio of Γ is
H(Xi )
,
i∈P H(X0 )

σ(Γ) = inf max
Σ

taken over all finite discrete secret-sharing schemes Σ realizing Γ with H(X0 ) > 0 [4, 14]. By the
classic Brickell–Davenport theorem [5] and Matúš’s characterization [15], every ideal access structure
(σ(Γ) = 1) must be the port of a matroid, whereas ports of non-representable matroids—beginning
with the Vámos matroid V8 on 8 elements [3, 17]—separate general secret sharing from linear secret
sharing and expose the gap between Shannon and entropic cones.
Because every matroid rank function satisfies all Shannon information inequalities, Shannon
inequalities alone yield only the trivial bound σ(Γ) ≥ 1 on every matroid port. Any non-trivial
bound σ(Γ) > 1 therefore requires non-Shannon information inequalities, initiated by Zhang and
Yeung [20] and operationalized systematically through the Copy Lemma [6, 10] and Ahlswede–Körner
(AK) lemma [8, 9]. Over the past decade, two complementary research fronts have crystallized
around rank-4 8-element non-representable sparse paving matroids:
1. Universal lower bounds across all non-Ingleton sparse paving matroids. Mayhew
and Royle [16] proved that up to isomorphism there are exactly 44 non-linear 8-point
matroids, all rank-4 sparse paving, of which exactly 39 violate the Ingleton inequality [13].
Combining the forbidden-configuration characterization of Ingleton compliance for sparse
paving matroids due to Nelson and van der Pol [18] (Corollary 3.2; established in their
proof that doubly exponentially many sparse paving matroids are Ingleton-compliant) with
minor monotonicity, Bamiloshin, Ben-Efraim, Farràs, and Padró [1] proved (DCC 2021,
Proposition 3.12, Corollary 3.13, and Theorem 5.1) that every non-Ingleton-compliant sparse
paving matroid has at least eight ports satisfying λ(Γ) ≥ 4/3 (linear schemes) and σ(Γ) ≥
9/8 = 1.125 (general schemes). While stronger individual bounds were obtained for a subset
of the 39 matroids (BBFP Table 2 [1]), the universal floor σ(Γ) ≥ 9/8 remained unimproved
because a large fraction of the 142 canonical ports of the 39 matroids—archetypally the dual
Vámos port V ∗ —appeared rigidly pinned at 9/8.
2. Benchmark lower bounds on the nine classic 8-point matroid ports. Farràs, Kaced,
Martín, and Padró [8, 9] introduced nine benchmark 8-point non-representable matroid ports:
the two non-isomorphic Vámos ports V0 and V ∗ ∼
= V0∗ ∼
= V1 , together with the seven ports
2


A, A∗ , F, F ∗ , F̂ , Q, Q∗ derived from AG(3, 2)′ , F8 , and Q8 . Gürpınar and Romashchenko [10]
and Gürpınar [11, 12] advanced eight of these nine ports via 12-variable symmetry-reduced
Copy-Lemma linear programs, explicitly reporting in Section 6 of the extended preprint
arXiv:2310.09232v2 [12] that the method failed on the ninth port V ∗ (which remained at
9/8). Bamiloshin and Farràs [2] (Table 3) subsequently advanced F̂ further from 23/20 to
38/33 ≈ 1.15152 via optimized 4-AK extensions while matching Gürpınar’s 52/45 on A∗
and 8/7 on Q∗ . Recently, Eriksson [7] introduced Resolution–Multiplicity Duality in coupled
12-variable Copy-Lemma projections, breaking Gürpınar’s records on A (57/50 → 202/177),
F (17/15 → 25/22), and Q (17/15 → 67/59), while leaving V ∗ (still pinned at 9/8 even under
RM-Duality) and F̂ (38/33) open.

1.1

Main Results

In this paper we resolve all three open challenges simultaneously.
Theorem 1 (Universal Improvement of BBFP Theorem 5.1). Let M = (Q, r) be any sparse paving
matroid of rank r ≥ 4 on |Q| ≥ 8 elements that is not Ingleton-compliant. Then at least eight ports
Γ = portp0 (M ) (p0 ∈ Q) satisfy
σ(Γ) ≥

53
= 1.1276595744 . . .
47


strictly improving

9
1 
= 1.125, ∆ = +
.
8
376

(1)

More precisely, up to isomorphism there are exactly 39 minimal non-Ingleton 8-point rank-4 sparse
paving matroids yielding 312 vertex-ports partitioned into exactly 142 automorphism-canonical ports,
and every single one of these 142 canonical ports admits an exact zero-slack integer Farkas dual
certificate (|S| = 0) proving σ(Γ) ≥ 53/47 (61 ports certified at 53/47, 1 at 59/52, 1 at 33/29, 1 at
57/50, 56 at 561/491, 21 at 8/7, and 1 at 52/45).
Theorem 2 (Dual Vámos V ∗ World Record, Catalytic Synergy, and Goldilocks Pruning). For
the dual Vámos matroid port V ∗ ∼
= V0∗ ∼
= V1 (explicitly defined in Section 2), every finite discrete
secret-sharing scheme satisfies
σ(V ∗ ) ≥

53
= 1.1276595744 . . .
47


∆=+

1
9
over
,
376
8

(2)

resolving the sole explicit open failure among the nine classic 8-point matroid ports reported by Gürpınar (extended preprint arXiv:2310.09232v2 [12], Section 6). Furthermore, let PBuncond , PB2c , PBZ ⊂
Γ8 /G8 denote the G8 -symmetrized 8-variable projections of the 12-variable single-copy block
Buncond = copy(2, 3, 6, 7 | 0, 1, 4, 5), the 12-variable two-copy block B2c , and the 10-variable conditional block BZ = copy(6, 7 | Z) for any nonempty conditioning subset Z ⊆ {0, 1, 2, 3, 4, 5}, and
write Bcond := B{1,2,4} . Then:
1. Exact Coupled Optimum & Pure Catalytic Synergy:
opt(PBuncond ∩ PBcond ) =

9
53
> opt(PBuncond ) = ,
47
8

while

opt(PBcond ) = 1.

In contrast, Resolution–Multiplicity Duality saturates identically at the standing barrier:
opt(PBuncond ∩ PB2c ) = opt(PB2c ) =

9
.
8

2. Goldilocks Conditioning-Set Pruning Theorem: Among all 14 strict comparable subsets/supersets of Z ∗ = {1, 2, 4} inside {0, . . . , 5}, excluding Z = ∅ (which trivially adds no
non-Shannon constraint and retains opt = 9/8) leaves 13 nonempty comparable conditioning
sets: all 6 nonempty proper subsets Z ⊊ {1, 2, 4} ({1, 2}, {1, 4}, {2, 4}, {1}, {2}, {4}) and all 7
proper supersets {1, 2, 4} ⊊ Z ⊆ {0, . . . , 5} (including the full complement {0, . . . , 5}). For
every such Z,
9
opt(PBuncond ∩ PBZ ) = .
8
3


Every LP optimum above is certified with exact zero duality gap by matching exact integer primal polymatroids and zero-slack Farkas duals (21 certificates total), and (2) is kernel-verified in
Lean 4.36.0.
Theorem 3 (Certified World Record and Exact Ingleton Equalization on F̂ ). For the nonrepresentable rank-4 8-element matroid port F̂ (defined in Section 2), every finite discrete secretsharing scheme satisfies
σ(F̂ ) ≥

144
= 1.152000
125


beating

38
2
23
1 
by +
and
by +
,
33
4125
20
500

(3)

strictly improving both the standing world record 38/33 ≈ 1.15152 of Bamiloshin and Farràs [2]
(Table 3) and Gürpınar’s 12-variable Copy-Lemma bound 23/20 = 1.15 [11, 12]. Specifically,
coupling Gürpınar’s 12-variable two-step Copy-Lemma block BG (Step 1: copy(0, 4 | 1, 3, 5, 7);
Step 2: copy(1, 4 | 2, 3, 6, 7); opt(PBG ) = 23/20, targeting Ing(04, 37; 15, 26)) with a second 12variable block Bsec = copy(0, 5, 3, 6 | 1, 4, 2, 7) (opt(PBsec ) = 8/7, targeting the distinct violation
Ing(14, 27; 05, 36)) achieves exact strong duality:
opt(PBG ∩ PBsec ) =

 23 8 
144
.
> max
,
125
20 7

Moreover, our archived exact integer coupled primal optimal polymatroid (L = 124,500) realizes
exact equalization of both distinct Ingleton expressions:
Ing(04, 37; 15, 26) = Ing(14, 27; 05, 36) = −

68
= −0.544.
125

(We note that this exact equalization is a certified property of our archived optimal witness rather
than a uniqueness claim over the entire optimal face.) All six strong-duality certificates are verified
in zero-float Python and SymPy, and (3) is kernel-verified in Lean 4.36.0.
Remark 4 (Combined Progress Across the Nine Classic 8-Point Matroid Ports). Taken together
with Eriksson [7] (which broke A, F, Q via Resolution–Multiplicity Duality), coupled multi-block
Copy-Lemma projections have now strictly improved the standing world records on five of the nine
classic 8-point non-representable matroid ports (A, F, Q, V ∗ , F̂ ; see Table 4 and Figure 3) while
raising the universal floor of BBFP [1] across all non-Ingleton sparse paving matroids of every size
and rank.

2

Preliminaries, Coupled Projections, and Minor Monotonicity

2.1

Sparse Paving Matroids, Ports, and Access Structures

A rank-r matroid M = (Q, rk) on a finite ground set Q is sparse paving if every r-subset of Q is
either a basis (rk(X) = r) or a circuit-hyperplane (rk(X)
= r − 1 and every proper subset of X

is independent) [19]. Equivalently, a family H ⊆ Qr is the set of circuit-hyperplanes of a rank-r
sparse paving matroid if and only if |H1 ∩ H2 | ≤ r − 2 for all distinct H1 , H2 ∈ H (i.e., no two
circuit-hyperplanes share r − 1 elements). For a distinguished dealer element p0 ∈ Q, the port
Γ = portp0 (M ) on participant set P = Q \ {p0 } has minimal authorized coalitions
min(Γ) = { C \ {p0 } : C is a circuit of M containing p0 }.
For a rank-4 8-point sparse paving matroid on Q = {0, 1, . . . , 7} with dealer p0 = 0 and circuithyperplane family H, the minimal authorized coalitions of port0 (M ) consist of: (i) all 3-subsets
T ⊂ {1, . . . , 7} such that T ∪ {0} ∈ H, and (ii) all 4-subsets F ⊂ {1, . . . , 7} such that F ∈
/ H and
F contains no authorized 3-subset from (i).

4


A matroid M is Ingleton-compliant if its rank function satisfies the Ingleton inequality [13]
Ing(A, B; C, D) := h(AB) + h(AC) + h(AD) + h(BC) + h(BD)
− h(A) − h(B) − h(CD) − h(ABC) − h(ABD) ≥ 0
(equivalently I(A; B) ≤ I(A; B | C) + I(A; B | D) + I(C; D)) for all four subsets A, B, C, D ⊆
Q. Throughout, for a tuple of random variables (X0 , . . . , Xm−1 ) with Shannon entropy vector
h(S) = H(XS ) normalized to h({0}) = 1, a secret-sharing scheme for Γ with max share ratio
R = maxi∈{1,...,7} h({i}) satisfies:
h({i}) ≤ R

(1 ≤ i ≤ 7),

(4)

h(A ∪ {0}) = h(A)

(A ∈ min(Γ)),

(5)

h(B ∪ {0}) = h(B) + h({0})

(B maximal unauthorized in Γ).

(6)

By monotonicity and submodularity of h, (5) propagates to all supersets of A ∈ min(Γ) and (6)
propagates to all subsets of maximal unauthorized sets, while every valid entropy vector lies in the
Shannon polymatroid cone Γm defined by h(∅) = 0 and the elemental inequalities h(S ∪{i})−h(S) ≥
0 and h(S ∪ {i}) + h(S ∪ {j}) − h(S ∪ {i, j}) − h(S) ≥ 0.
Explicit Specifications of V ∗ and F̂ . The Vámos matroid V8 on {0, . . . , 7} is the rank-4 sparse
paving matroid with the five circuit-hyperplanes
H(V8 ) =

{0, 1, 2, 3}, {0, 1, 4, 5}, {2, 3, 4, 5}, {2, 3, 6, 7}, {4, 5, 6, 7} .


Its automorphism group partitions {0, . . . , 7} into two vertex orbits: {0, 1, 6, 7} (yielding the classic
Vámos port V0 with 26 minimal authorized coalitions) and {2, 3, 4, 5} (yielding V1 with 24 minimal
authorized coalitions). In the dual access structure Γ∗ of an access structure Γ on P = {1, . . . , 7},
a subset B ⊆ P is authorized iff P \ B ∈
/ Γ. Direct verification confirms that V0∗ ∼
= V1 (explicitly,
∗
∗
(4 6)(5 7) on {1, . . . , 7} maps V0 onto our canonical labeling V , while the full ground-set bijection
2 7→ 0, 0 7→ 2, 1 7→ 3, 3 7→ 1, 4 7→ 4, 5 7→ 5, 6 7→ 6, 7 7→ 7 maps port2 (V8 ) = V1 with dealer 2 onto V ∗
with dealer 0). We work with the canonical labelings matching Gürpınar [12] (Table 2):
• Dual Vámos V ∗ (24 minimal authorized coalitions, |G8 | = | Aut(V ∗ )| = 16):
min(V ∗ ) = {123, 145, 167, 1246, 1247, 1256, 1257, 1346, 1347, 1356, 1357,
2346, 2347, 2356, 2357, 2367, 2456, 2457, 2467, 2567, 3456, 3457, 3467, 3567}.
• Port F̂ (11 minimal authorized coalitions, |G8 | = | Aut(F̂ )| = 4):
min(F̂ ) = {123, 145, 167, 246, 257, 347, 1256, 1356, 2356, 3456, 3567}.
Here G8 = {π ∈ S8 : π(0) = 0, π(min(Γ)) = min(Γ)} acts on 2{0,...,7} and reduces the 255
non-empty base entropy coordinates to 71 orbits for V ∗ and 111 orbits for F̂ .

2.2

Zero-Exchangeability Copy Lemma and Multi-Block Projection Coupling

Lemma 5 (Distributional Copy Lemma [6, 10]). Let (X0 , . . . , Xm−1 ) be jointly distributed finite
discrete random variables, let Z ⊆ {0, . . . , m − 1} be a conditioning set, and let S1 , . . . , Sk ⊆
{0, . . . , m − 1} be source blocks. There exists a joint distribution on (X0 , . . . , Xm−1 , Y1 , . . . , Yk )
whose (X0 , . . . , Xm−1 )-marginal matches the original distribution and satisfies:
d

1. Marginal identity: (XZ , Y1 , . . . , Yk ) = (XZ , XS1 , . . . , XSk ), hence
H(XA , YB ) = H XA , XS


S
j∈B j

5

∀ A ⊆ Z, B ⊆ {1, . . . , k};


2. Conditional independence: (Y1 , . . . , Yk ) ⊥⊥ X{0,...,m−1} | XZ , hence
H(X{0,...,m−1} , Y1 , . . . , Yk ) + H(XZ ) = H(X{0,...,m−1} ) + H(XZ , Y1 , . . . , Yk ).
Every certificate in this paper uses only the bare-minimum marginal identity and conditional
independence equalities of Lemma 5—never adding unverified multi-step exchangeability axioms.
When a block applies two identical independent copies of the same lumped source blocks over the
same conditioning set Z, the auxiliary copy-swap permutation τ swapping the two copy tuples is a
pure Shannon symmetry of the joint distribution (verified directly in our Lean 4.36.0 core lemma
two_copy_ci_swap_invariant).
Lemma 6 (Direct-Sum G8 -Symmetrization and Multi-Block Projection Coupling). Let Γ be
an access structure on {1, . . . , 7} with automorphism group G8 = Aut(Γ) (fixing dealer 0), and
let B1 , . . . , Bt be finite Copy-Lemma extension specifications built on top of {0, . . . , 7}, with block
symmetry groups GBℓ ≤ Snℓ whose restrictions to {0, . . . , 7} lie in G8 and preserve the Copy-Lemma
steps of Bℓ . Let PBℓ ⊂ Γ8 /G8 denote the coordinate projection onto the G8 -orbit base coordinates
of the GBℓ -invariant nℓ -variable Shannon–Copy-Lemma polyhedron for Bℓ subject to (4)–(6) and
h0 ({0}) = 1. Then for every finite discrete secret-sharing scheme Σ realizing Γ with information
ratio R:
t
\

R ≥ opt


(7)

PBℓ .

ℓ=1

Proof. Let X = (X0 , . . . , X7 ) realize Γ with H(X0 ) > 0 and maxi≥1 H(Xi )/H(X0 ) = R. For
each g ∈ G8 , let X(g) be an independent copy of X with participants relabeled by g, and form
(g)
the direct-sum scheme X̃ = (X̃0 , . . . , X̃7 ) with X̃i = (Xg−1 (i) )g∈G8 . By independence of the |G8 |
summands, X̃ is a valid finite discrete secret-sharing scheme realizing Γ whose normalized entropy
vector h̃0 (S) = H(X̃S )/H(X̃0 ) is strictly G8 -invariant (h̃0 (g(S)) = h̃0 (S) for all g ∈ G8 ) and
achieves a non-increasing share ratio maxi≥1 h̃0 ({i}) ≤ R.
Now, separately for each block ℓ ∈ {1, . . . , t}, apply Lemma 5 inductively along the copy steps of
Bℓ to the common base tuple X̃, obtaining a finite discrete joint distribution W(ℓ) on nℓ variables
whose {0, . . . , 7}-marginal is identically X̃ and whose normalized entropy vector h(ℓ) ∈ Γnℓ satisfies
every Copy-Lemma equality of Bℓ . Because each π ∈ GBℓ preserves the Copy-Lemma steps of Bℓ
and restricts on {0, . . . , 7} to an element of G8 , the GBℓ -averaged vector
h̄(ℓ) (S) :=

X
1
h(ℓ) (π(S))
|GBℓ | π∈G
Bℓ

remains in Γnℓ , satisfies all linear Copy-Lemma equalities of Bℓ , is GBℓ -invariant, and—crucially—
has the exact same {0, . . . , 7}-marginal as h̃0 : for every S ⊆ {0, . . . , 7},
h̄(ℓ) (S) =

X
1
h̃0 (π|{0,...,7} (S)) = h̃0 (S)
|GBℓ | π∈G
Bℓ

because h̃0 is already G8 -invariant. Hence h̃0 ∈ PBℓ for every ℓ ∈ {1, . . . , t}, i.e., h̃0 ∈
with share bound R, yielding (7).

Tt

ℓ=1 PBℓ

Crucially, Lemma 6 requires no common joint distribution spanning auxiliary variables from
distinct blocks B1 , B2 : the blocks interact solely through the shared G8 -symmetrized 8-variable
marginal h̃0 , reducing exponential joint LPs (214 –216 variables) to compact coupled LPs (1,370
variables for V ∗ and 5,742 variables for F̂ ).

6


2.3

Reduction of All Non-Ingleton Sparse Paving Matroids to 142 Canonical
Ports

Lemma 7 (BBFP [1], Prop. 3.12 & Cor. 3.13; Minor Monotonicity). Let M = (Q, r) be a nonIngleton-compliant sparse paving matroid of rank r ≥ 4 on |Q| ≥ 8 elements. Then M contains a
rank-4 8-element non-Ingleton-compliant sparse paving minor M ′ = (Q′ , r′ ) with Q′ ⊆ Q, |Q′ | = 8.
For every element p0 ∈ Q′ , the port Γ′ = portp0 (M ′ ) is a minor of Γ = portp0 (M ), and therefore
σ(Γ) ≥ σ(Γ′ ).
Proof. By Nelson and van der Pol [18] (Corollary 3.2) as formulated in Bamiloshin et al. [1]
(Proposition 3.12 and Corollary 3.13), a rank-r sparse paving matroid M = (Q, r) fails the
Ingleton inequality if and only if there exist five pairwise disjoint subsets B, A1 , A2 , A3 , A4 ⊆
Q with |B| = r − 4 and |Ai | = 2 such that B ∪ A1 ∪ A4 is a basis while the other five rsubsets B ∪ Ai ∪ Aj (1 ≤ i < j ≤ 4, (i, j) ̸= (1, 4)) are circuit-hyperplanes. Contracting B
and deleting Q \ (B ∪ A1 ∪ A2 ∪ A3 ∪ A4 ) produces a rank-4 sparse paving minor M ′ = (Q′ , r′ )
on Q′ = A1 ∪ A2 ∪ A3 ∪ A4 (|Q′ | = 8) whose circuit-hyperplanes contain the five Vámos sets
V5 and avoid A1 ∪ A4 , hence M ′ is non-Ingleton-compliant. For any p0 ∈ Q′ and any finite
discrete secret-sharing scheme Σ for portp0 (M ) with information ratio R = maxi̸=p0 H(Xi )/H(Xp0 ),
contracting B and deleting Q \ (B ∪ Q′ ) defines, for each outcome b in the support of XB , a
conditional secret-sharing scheme Σb for portp0 (M ′ ) with conditional entropies H(Xi | XB = b)
and H(Xp0 | XB = b) = H(Xp0 ) (since B ∪ {p0 } is independent in M , so B is unauthorized in
portp0 (M ) and Xp0 ⊥
⊥ XB ). Given any ε > 0, approximate the distribution p(b) = Pr[XB = b] by
P
positive rationals qb = mb /N with b mb = N and form the independent direct-sum scheme Σ̃
consisting of mb independent copies of Σb for each b. By independence of the N summands, Σ̃ is a
valid finite discrete scheme for portp0 (M ′ ) whose normalized share entropies equal
P

b qb H(Xi | XB = b)

H(Xp0 )

qb →p(b)

−−−−−→

H(Xi | XB )
H(Xi )
≤
≤ R
H(Xp0 )
H(Xp0 )

simultaneously for all i ∈ Q′ \ {p0 }. Taking ε → 0 yields σ(portp0 (M ′ )) ≤ R, and taking the
infimum over Σ proves σ(portp0 (M )) ≥ σ(portp0 (M ′ )) [14, 1].

3

Dual Vámos V ∗ : Catalytic Synergy and Goldilocks Pruning

Why did Gürpınar’s 12-variable symmetry-reduced Copy-Lemma framework [12] succeed on
V0 , A, A∗ , F, F ∗ , F̂ , Q, Q∗ yet explicitly fail on V ∗ (Section 6 of arXiv:2310.09232v2 [12]), and
why does even Resolution–Multiplicity Duality [7] remain trapped at 9/8 on V ∗ ?
The obstruction is structural. In V0 , dealer 0 lies in one of the two end-pairs {0, 1}, {6, 7}
of the Vámos configuration, so the complement-conditioned copy copy(0, 1, 6, 7 | 2, 3, 4, 5) directly replicates dealer 0, enabling both single-copy (33/29) and two-copy (561/491) bounds. In
V∗ ∼
= V1 , by contrast, dealer 0 lies in a central pair {0, 1} belonging to three circuit-hyperplanes
({0, 1, 2, 3}, {0, 1, 4, 5}, {0, 1, 6, 7}), while the unique non-circuit-hyperplane pair-union {2, 3, 6, 7}
avoids 0. Thus:
• Copying {2, 3, 6, 7} conditioned on its full complement Z = {0, 1, 4, 5} gives the 12-variable
block Buncond = copy(2, 3, 6, 7 | 0, 1, 4, 5) (|GB1 | = 16, 659 orbits), whose solo optimum is
exactly 9/8.
• Replacing Buncond by two lumped copies B2c = copy({2, 3}, {6, 7} | 0, 1, 4, 5)2 (|GB2 | = 32)
also saturates at 9/8, and even their RM-Duality coupling PBuncond ∩ PB2c saturates identically
at 9/8 (certified by an exact integer primal polymatroid with denominator L = 32).
Breaking the Barrier via Pruned Catalytic Coupling. Examine the conditional Ingleton
expression Ing(2, 4; 6, 7 | 1) evaluated on the primal 9/8 extremal polymatroid of Buncond : it equals
7


Table 1: Complete strong-duality and Goldilocks barrier audit for Dual Vámos V ∗ (21 exact integer
certificates in cert_Vstar.json, all zero-slack |S| = 0).
Relaxation / Conditioning Set Z

Vars

Dual Opt

Primal Opt

Dual (|W |, |U |, |S|)

Primal L

Coupled Buncond ∩ B{1,2,4}
Solo Buncond (12v, m = 1)
Solo B2c (12v, m = 2)
RM-Duality Buncond ∩ B2c
Solo B{1,2,4} (10v, catalytic)

1,370
731
683
1,342
711

53/47
9/8
9/8
9/8†
1 (Shannon)

53/47
9/8
9/8
9/8
1

(480, 191, 0)
(271, 110, 0)
(239, 93, 0)
(inherited)
(trivial)

282
32
32
32
2

World Record + Lean 4
Standing barrier
Standing barrier
RM saturates at 9/8
Pure catalyst (opt = 1)

6 Subsets: {1, 2}, {1, 4}, {2, 4}
{1}, {2}, {4}
7 Supersets: {0, 1, 2, 4}, {1, 2, 3, 4}, {1, 2, 4, 5}
{0, 1, 2, 3, 4}, {0, 1, 2, 4, 5}, {1, 2, 3, 4, 5}
{0, 1, 2, 3, 4, 5} (full compl.)

1,210–1,370
1,090–1,210
1,210–1,370
1,090–1,210
1,090

9/8†
9/8†
9/8†
9/8†
9/8†

9/8
9/8
9/8
9/8
9/8

(inherited)
(inherited)
(inherited)
(inherited)
(inherited)

32, 32, 8
32, 80, 16
64, 32, 64
128, 32, 128
96

Under-conditioned collapse
Under-conditioned collapse
Over-conditioned collapse
Over-conditioned collapse
Complement Copy collapses

†

Role

Every relaxation containing Buncond inherits the exact dual lower bound 9/8 directly from Solo Buncond ; the exact
integer primal polymatroid proves opt = 9/8 with zero duality gap.

−1/8 < 0, whereas dealer 0 is absent from {1, 2, 4, 6, 7}. To target this secondary conditional
violation without introducing redundant constraints involving 0, 3, 5, we introduce the 10-variable
pruned conditional block
Bcond := copy(6, 7 | 1, 2, 4),
which copies only the two variables (6, 7) conditioned on the exact 3-element set Z ∗ = {1, 2, 4}
(leaving variables {0, 3, 5} outside the conditioning set). Remarkably, Bcond has |GB2 | = 2 (639
orbits) and yields a purely trivial solo bound:
opt(PBcond ) = 1

(exact integer primal witness with L = 2).

In isolation, Bcond provides zero non-Shannon tightening over Shannon inequalities! Yet when
coupled with Buncond on the shared 71-orbit base cone Γ8 /G8 (1,370 total LP variables, 13,721
inequalities, 376 equalities), Bcond acts as a pure information-theoretic catalyst, driving the
exact LP optimum strictly past 9/8 to
opt(PBuncond ∩ PBcond ) =

53
= 1.1276595744 . . . ,
47

certified with exact zero duality gap by a sparse zero-slack Farkas dual (scale = 376, |W | = 480,
|U | = 191, |S| = 0) and a matching exact integer primal polymatroid (L = 282, R = 318/282 =
53/47).
The Goldilocks Conditioning-Set Pruning Theorem. Why did standard Copy-Lemma
heuristics (which condition on the full complement Z = {0, 1, 2, 3, 4, 5}) miss this catalyst? Because
conditioning on too many variables kills the coupling just as surely as conditioning on too few. Over
all 13 nonempty proper subsets Z ⊊ {1, 2, 4} and proper supersets {1, 2, 4} ⊊ Z ⊆ {0, 1, 2, 3, 4, 5}
(with Z = ∅ trivially adding no constraint and preserving 9/8), Table 1 and Figure 1 record our
complete exact integer primal certification proving that every single one of the 6 nonempty proper
subsets and 7 proper supersets collapses identically back to 9/8. Under-conditioning (|Z| ≤ 2) loses
the marginal identities needed to constrain Ing(2, 4; 6, 7 | 1); over-conditioning (|Z| ≥ 4) enforces
conditional independence (6′ , 7′ ) ⊥
⊥ {0, . . . , 7} | Z over an enlarged conditioning set Z, which
weakens the Copy-Lemma cut on the remaining base variables {0, 3, 5} and allows the 9/8 extremal
polymatroid of Buncond to survive intact. Thus Z ∗ = {1, 2, 4} is a sharp Goldilocks conditioning set.

4

Exhaustive 39-Matroid / 142-Port Classification and Proof of
Theorem 1

To lift the 53/47 breakthrough on V ∗ to a universal theorem valid for every non-Ingleton sparse
paving matroid of arbitrary size |Q| ≥ 8 and rank r ≥ 4, we perform a completely rigorous,
8


(a) Catalytic Synergy & Barrier Collapse on V ¤

(b) Goldilocks Conditioning-Set Pruning Theorem
1.129

ª

53/47 (record)

Coupled Buncond \ Bcond (Z ¤ = 1; 2; 4 )
©
ª
All 7 supersets Z ⊋ 1; 2; 4

9/8 (all 7)

©
ª
All 6 subsets Z ⊊ 1; 2; 4

9/8 (all 6)

RM-Duality Buncond \ B2c

9/8

Solo B2c (12v, m = 2)

9/8

Solo Buncond (12v, m = 1)

9/8

Solo Bcond (10v, catalytic)
0.98

Exact Coupled LP Optimum opt(Buncond \ BZ )

©

Under-conditioned (6 subsets)
Over-conditioned (7 supersets)

©
ª
Z ¤ = 1; 2; 4
53=47 ¼ 1:12766

1.128

1.127

1.126

Standing barrier 9=8 = 1:125

1 (trivial)

1.00

1.02

New record 53=47 ¼ 1:12766

1.04

1.06

1.08

1.10

1.12

1.14

Exact Certified LP Optimum opt(P) on Dual Vámos V ¤

1.125

1.124

9/8
(3 sets)

9/8
(3 sets)

jZj = 1

jZj = 2

jZj = 3

9/8
(3 sets)

9/8
(3 sets)

9/8
(1 set)

jZj = 4

jZj = 5

jZj = 6

©
ª
Conditioning Set Cardinality jZj around Z ¤ = 1; 2; 4

Figure 1: (a) Catalytic synergy on Dual Vámos V ∗ : solo Bcond achieves only the trivial Shannon
bound 1, while solo Buncond , solo B2c , RM-Duality [7], and all 13 Goldilocks neighbor relaxations
collapse identically to 9/8; only the exact 12v+10v coupling Buncond ∩ B{1,2,4} breaks through
to 53/47. (b) The Goldilocks Conditioning-Set Pruning Lattice across |Z| ∈ {1, . . . , 6} around
Z ∗ = {1, 2, 4}.
kernel-verified exhaustive classification of all minimal non-Ingleton 8-point rank-4 sparse paving
matroids and certify an exact zero-slack integer Farkas dual for every single canonical port.
Proposition 8 (Exhaustive 70 → 16 → 743 → 39 → 312 → 142 Classification). Up to S8 isomorphism, there are exactly 39 rank-4 sparse paving matroids on {0, . . . , 7} failing the Ingleton
inequality, and their 39 × 8 = 312 vertex-ports partition under matroid automorphisms into exactly
142 canonical secret-sharing ports.
Proof. By BBFP [1] Proposition 3.12 (for r = 4, B = ∅), any non-Ingleton rank-4 sparse paving
matroid on 8 elements admits a labeling in which its circuit-hyperplane family H ⊆ {0,...,7}
4
contains the five Vámos sets V5 =
{{0,
1,
2,
3},
{0,
1,
4,
5},
{2,
3,
4,
5},
{2,
3,
6,
7},
{4,
5,
6,
7}}
and
8
avoids {0, 1, 6, 7}. Among all 4 = 70 four-subsets of {0, . . . , 7}, exactly 16 subsets outside
V5 ∪ {{0, 1, 6, 7}} satisfy the sparse paving compatibility condition |H ∩ H ′ | ≤ 2 with every H ′ ∈ V5 .
Exhaustive clique enumeration over pairwise-compatible subsets of these 16 candidates generates
exactly 743 labeled non-Ingleton sparse paving extensions of V5 avoiding {0, 1, 6, 7}. Canonicalizing
under S8 partitions these 743 labeled matroids into exactly 39 pairwise non-isomorphic classes (recovering Mayhew and Royle [16]), with |H| ∈ [5, 13] (unique minimum V8 with 5 circuit-hyperplanes;
unique maximum AG(3, 2)′ with 13). For each canonical matroid Mi (0 ≤ i ≤ 38), computing
Aut(Mi ) ≤ S8 partitions its 8 vertices into dealer orbits; summing across all 39 matroids partitions
all 312 vertex-ports into exactly 142 canonical ports. In Classification39.lean (Lean 4.36.0, zero
sorry, zero native_decide), we formally kernel-certify every covering statement required by Theorem 1: exact generator counts (70, 16, 743), sparse-paving validity of all 39 representatives, explicit
S8 -isomorphism witnesses covering all 743 ↠ 39 labeled extensions, distinctness of the 142 canonical
(matroid, dealer) pairs canonPorts142, and explicit Aut(Mi )-orbit witnesses mapping every one of
the 312 vertex-ports consistently onto its bound canonical representative canonPorts142[pid]. Exact pairwise S8 -non-isomorphism of the 39 classes and exact Aut(Mi )-orbit minimality (142 orbits)
are additionally verified exhaustively over all |S8 | = 40,320 permutations in Layers 1 and 2.
Proof of Theorem 1. Let M = (Q, r) be any non-Ingleton sparse paving matroid with |Q| ≥ 8 and
r ≥ 4. By Lemma 7, M contains a rank-4 8-element non-Ingleton sparse paving minor M ′ = (Q′ , r′ )
with Q′ ⊆ Q, and every p0 ∈ Q′ satisfies σ(portp0 (M )) ≥ σ(portp0 (M ′ )). By Proposition 8, M ′
is isomorphic to one of the 39 canonical matroids Mi , and for each of the 8 choices of p0 ∈ Q′ ,
portp0 (M ′ ) is isomorphic to one of the 142 canonical ports Γj (0 ≤ j ≤ 141).
9


Table 2: Exact certified zero-slack integer Farkas dual distribution across all 142 canonical ports of all
39 minimal non-Ingleton 8-point sparse paving matroids (universal_142_duals.json, max |S| =
0).
Certified Lower Bound

Decimal Value

Gain over 9/8

Port Count

53/47 (Universal Floor)
59/52
33/29
57/50
561/491
8/7
52/45

1.127660
1.134615
1.137931
1.140000
1.142566
1.142857
1.155556

+1/376
+1/104
+3/232
+3/200
+69/3928
+1/56
+11/360

61
1
1
1
56
21
1

12v+10v Pruned Catalytic Coupling
12v Single-Copy Block
12v Single-Copy Block
12v Single-Copy Block (A)
12v Two-Copy Block (V0 , etc.)
12v Two-Copy Block (F ∗ , Q∗ , etc.)
12v Two-Copy Block (A∗ )

min = 53/47

All > 9/8

142

151,748 ineqs, 38,448 eqs, |S| = 0

Total

Proof Family

For every canonical port Γj (0 ≤ j ≤ 141), we construct an explicit symmetry-reduced CopyLemma relaxation from one of three zero-exchangeability block families and extract an exact zeroslack integer Farkas dual certificate (|S| = 0) stored in certificates/universal_142_duals.json
(10.95 MiB, 151,748 positive inequality weights, 38,448 equality weights):
1. 12v Two-Copy Lumped-Pair Block (78 ports): certifies 56 ports at 561/491, 21 ports
at 8/7, and 1 port (A∗ ) at 52/45.
2. 12v Single-Copy Unlumped Block (3 ports): certifies 1 port at 59/52, 1 port at 33/29,
and 1 port (A) at 57/50.
3. 12v+10v Pruned Catalytic Coupling (61 ports): selected by our pipeline on 61 ports
(including Dual Vámos V ∗ , where solo two-copy and single-copy blocks saturate at 9/8, as well
as ports such as F and Q whose higher known bounds [12, 7] arise from distinct single-copy
or RM-coupled relaxations), uniformly certifying σ(Γj ) ≥ 53/47 across all 61 ports without
claiming single-copy saturation on the cohort.
By Lemma 6 and exact Farkas duality (independently audited for all 142/142 certificates in Layers 1
and 2), every canonical port satisfies σ(Γj ) ≥ 53/47. Hence all eight ports portp0 (M ) (p0 ∈ Q′ )
satisfy σ(portp0 (M )) ≥ 53/47.
Table 2 and Figure 2 summarize the exact certified bound spectrum across all 142 canonical
ports and all 39 matroids. Across the entire 39-matroid universe, the 12v+10v pruned catalytic
coupling mechanism discovered on V ∗ is not an isolated curiosity—it provides a uniform certificate
family lifting all 61 selected ports in this cohort strictly above 9/8 to 53/47.

5

Matroid Port F̂ : Cross-Violation Coupling and Exact Ingleton
Equalization

On the benchmark matroid port F̂ (11 minimal authorized coalitions, |G8 | = 4, 111 base orbits),
Gürpınar [11, 12] established the 12-variable Copy-Lemma bound σ(F̂ ) ≥ 23/20 = 1.15 using a
two-step Copy-Lemma block BG (matching Table I of [11]) targeting the primary Ingleton violation
Ing(04, 37; 15, 26):
• Step 1: copy individual variables (0, 4) conditioned on {1, 3, 5, 7}, creating auxiliary variables
(8, 9);
• Step 2: copy individual variables (1, 4) conditioned on {2, 3, 6, 7}, creating auxiliary variables
(10, 11).

10


(b) All 39 Minimal Non-Ingleton Matroids Strictly Beat 9=8

(a) Exact Certified Bounds Across All 142 Ports

70

12v Two-Copy Block (78 ports)
12v+10v Pruned Catalytic Coupling (61 ports)
12v Single-Copy Block (3 ports)

1.160

Min port bound of Mi

New universal floor 53=47 ¼ 1:1277

Max port bound of Mi

Vámos V0 bound 561=491 ¼ 1:1426

1.155
61

60

BBFP (2021) Thm. 5.1 floor 9=8 = 1:1250

AG(3; 2) 0 (A; A ¤ )

Exact Certified Bound ¾(¡) ¸ ¢

Number of Canonical Ports (Total = 142)

80

56

1.150

50

1.145

40

1.140

30

1.135

21
20

1.130
10
1

1

1

59=52
(1.1346)

33=29
(1.1379)

57=50
(1.1400)

1

0
53=47
(1.1277)

561=491
(1.1426)

8=7
(1.1429)

V8 (V ¤ ; V0 )

1.125

52=45
(1.1556)

0

5

10

15

20

25

30

35

Canonical Minimal Non-Ingleton 8-Point Matroid Index M0 ; … ; M38 (sorted by jHj)

Figure 2: (a) Complete certified bound distribution across all 142 canonical ports of the 39 minimal
non-Ingleton 8-point sparse paving matroids, color-coded by proof family (78 two-copy, 61 pruned
catalytic coupled, 3 single-copy). (b) Minimum and maximum certified port bounds for each of the
39 matroids (ordered by |H|), showing every single matroid strictly above BBFP’s 9/8 floor and at
or above our universal 53/47 theorem line.
(Bamiloshin and Farràs [2], Table 3, subsequently raised the standing world record on F̂ to
38/33 ≈ 1.15152 via 4-AK extensions.) Because these two copy steps break the G8 -symmetry
(|GB1 | = 1, 4,095 orbits), BG extracts the full 23/20 bound along Ing(04, 37; 15, 26). However,
inspecting the exact integer primal optimum of PBG (L = 213,360) reveals that F̂ harbors a second,
distinct Ingleton violation Ing(14, 27; 05, 36) that BG leaves insufficiently constrained.
We therefore couple BG on the shared 111-orbit base cone Γ8 /G8 with a second 12-variable
block targeting this complementary violation:
Bsec := copy(0, 5, 3, 6 | 1, 4, 2, 7)

(|GB2 | = 4, 1,535 orbits).

Alone, Bsec achieves only opt(PBsec ) = 8/7 ≈ 1.14286 < 23/20. Yet coupling PBG ∩ PBsec (5,742
variables, 87,896 inequalities, 624 equalities) constrains both distinct Ingleton violations jointly
on the shared base cone and lifts the exact LP optimum strictly past both 23/20 and the 2025
standing record 38/33 to
opt(PBG ∩ PBsec ) =

144
= 1.152000
125


∆=+

2
38
1
23 
over
, +
over
,
4125
33
500
20

certified with exact zero duality gap by a sparse zero-slack integer Farkas dual (scale = 30,000,
|W | = 1,866, |U | = 440, |S| = 0) and a matching exact integer primal polymatroid (L = 124,500,
R = 143,424/124,500 = 144/125; see Table 3).
Exact Ingleton-Violation Equalization (Certified Optimal Witness). Evaluating both
Ingleton expressions on our archived exact integer coupled primal optimum (L = 124,500) realizes
an exact balance between the two distinct coupled violations:
Ing(04, 37; 15, 26) = −

67,728
68
= −
,
124,500
125

Ing(14, 27; 05, 36) = −

67,728
68
= −
.
124,500
125

(This exact equalization is a certified property of our archived optimal polymatroid rather than a
uniqueness claim over the full optimal face of the coupled LP.) Table 4 and Figure 3 place both
new records (V ∗ : 53/47, F̂ : 144/125) in the complete 2026 landscape across all nine classic 8-point
matroid ports.

11


Table 3: Exact strong-duality certification for F̂ (6 exact integer certificates in cert_Fhat.json,
all zero-slack |S| = 0).
Relaxation on F̂

Vars

Dual Opt

Primal Opt

Dual (|W |, |U |, |S|)

Scale / Primal L

Target Violation

Coupled BG ∩ Bsec
Solo BG (Gürpınar)
Solo Bsec (12v)

5,742
4,207
1,647

144/125
23/20
8/7

144/125
23/20
8/7

(1,866, 440, 0)
(1,129, 278, 0)
(753, 224, 0)

30,000 / 124,500
40 / 213,360
16,590 / 28

Both equalized at −68/125
Ing(04, 37; 15, 26)
Ing(14, 27; 05, 36)

Table 4: Complete 2026 state of the art for general secret-sharing lower bounds σ(Γ) across all nine
classic 8-point non-representable matroid ports.
Port

FKMP (2020) [9]

Gürpınar (2019–24) [10, 11, 12]

BF (2025) [2]

Eriksson (2026) [7]

This Work

Decimal

Mechanism

V∗
Q
F
A
V0
F∗
Q∗
F̂
A∗

9/8
9/8
9/8
9/8
33/29
42/37
33/29
42/37
33/29

9/8 (arXiv Sec. 6)
17/15
17/15
57/50
561/491
8/7
8/7
23/20
52/45

—
—
—
—
—
—
8/7
38/33
52/45

9/8 (RM sat.)
67/59
25/22
202/177
—
—
—
—
—

53/47
—
—
—
—
—
—
144/125
—

1.12766
1.13559
1.13636
1.14124
1.14257
1.14286
1.14286
1.15200
1.15556

Pruned Catalytic Coupling
RM-Duality [7]
RM-Duality [7]
RM-Duality [7]
2-Copy Lumped [10]
2-Copy Lumped [12]
2-Copy / 2-AK [12, 2]
Cross-Violation Coupling
2-Copy / 4-AK [12, 2]

6

Three-Layer Verification Architecture and Formal Scope

No floating-point LP solver output is trusted in any theorem of this paper: HiGHS interior-point
and simplex solvers are used purely as untrusted certificate-discovery oracles, followed by exact
rational reconstruction via python-flint (fmpq_mat.rref()) and integer scaling. All artifacts in
https://github.com/lluiseriksson/universal-matroid-secret-sharing are audited across
three complementary layers (with the exact scope of each layer specified below):
1. Layer 1 — Pure-Stdlib Zero-Float Verifier (verify_universal_zero_float.py): Executes a self-AST audit confirming AST=(0,0,0,0) (zero float literals, zero float() calls,
zero / true-division operators, zero third-party imports). Reconstructs every symmetry
group and semantic constraint row from scratch in arbitrary-precision Python int arithmetic
against independently hardcoded access structures and block specifications, verifying: (i)
the exhaustive 70 → 16 → 743 → 39 → 312 → 142 classification, including exact pairwise S8 -non-isomorphism of all 39 classes, exact Aut(Mi )-orbit minimality (142 orbits), and
strict pid 7→ (mid, rep) uniqueness; (ii) all 21 exact integer certificates for V ∗ against hardcoded expected rational targets (53/47, 9/8, 1), hardcoded block specs (Buncond , Bcond , B2c ),
and the exact set of 13 nonempty comparable Goldilocks subsets/supersets; (iii) all 6 exact integer certificates for F̂ against hardcoded block specs (BG , Bsec ), hardcoded targets
(144/125 > 38/33 > 23/20, 8/7), and exact Ingleton equalization −68/125 = −68/125; (iv)
all 142/142 universal integer Farkas duals (binding each advertised bound to its dual target,
min = 53/47, max |S| = 0); and (v) 28/28 planted adversarial mutations exercised directly
through the production validation functions and rejected as expected.
2. Layer 2 — Code-Independent pytest + SymPy Suite (test_universal_matroid_ss.py):
Passes pytest -W error -v (4/4 tests, zero warnings) without importing Layer 1 orbit
helpers, independently enumerating all 70 → 16 → 743 labeled V5 -extensions, reconstructing
all 142 canonical port access structures and base/block symmetry groups (with explicit
pairwise subgroup-closure assertions), binding all hardcoded headline access structures, block
specs, and targets, and verifying all 169 certificates in exact sympy.Rational arithmetic.
3. Layer 3 — Standalone Pure-Init Lean 4.36.0 Kernel Proofs (lean/, compiled
with -DwarningAsError=true): Zero Mathlib, zero external dependencies, zero sorry, zero
native_decide. Six modules compile cleanly:

12


^
(a) Cross-Violation Coupling on F

1.1525

Exact Primal Equalization
at R = 144=125:
68
Ing(04; 37; 15; 26) = ¡ 125
68
Ing(14; 27; 05; 36) = ¡ 125

FKMP (2020) / BBFP (2021)

1.17

38=33

144=125

Best Certified Lower Bound ¾(¡)

Exact Certified LP Optimum on F^

1.1550

(b) State-of-the-Art Lower Bounds Across All 9 Classic 8-Point Ports

23=20

1.1500
1.1475
1.1450
8=7

1.1425
1.1400

Gürpınar (2019–2024) / BF (2025)
Eriksson (2026, RM-Duality: A; F; Q)

1.16

^ 144=125)
This Work (V ¤ : 53=47, F:

⋆

1.15
1.14

⋆

1.13
1.12
1.11
1.10

1.1375
1.1350

1.09
Solo Bsec
(12v)

Solo BG
(Gürp. 2024)

BF (2025)
4-AK

V¤

BG \ Bsec
(This Work)

Q

F

A

V0

F¤

Q¤

F^

A¤

Figure 3: (a) Cross-violation coupling on F̂ breaking both Gürpınar’s 23/20 = 1.1500 and
Bamiloshin–Farràs (2025) 38/33 ≈ 1.1515 to 144/125 = 1.1520, with exact Ingleton-violation
equalization at −68/125 on the archived optimal witness. (b) Complete progression of general
lower bounds across all nine classic 8-point non-representable matroid ports from FKMP (2020)
through Gürpınar (2019–2024), Bamiloshin–Farràs (2025), Eriksson (2026), and this work.
• MatroidSSCore.lean: generalized multi-block integer Farkas soundness engine
verifyDualCert_sound for arbitrary variable counts (n1 , n2 ) (handling both (12, 10)
for V ∗ and (12, 12) for F̂ ), pure-Shannon τ -swap invariance, and NatTree dense index
verification.
• CertVstar.lean: kernel-proves PortVstar.world_record (53 · h0 (1) ≤ 47 · R),
beats_standing (53/47 > 9/8), and strict_synergy (53/47 > max(9/8, 1)).
• CertFhat.lean: kernel-proves PortFhat.world_record (144 · h0 (1) ≤ 125 · R),
beats_standing (144/125 > 23/20), beats_standing_2025 (144/125 > 38/33), and
strict_synergy (144/125 > max(23/20, 8/7)).
• Classification39.lean: kernel-proves the complete covering chain 70 → 16 → 743 ↠
39 and consistent canonical-port surjection 312 ↠ 142 into canonPorts142 via 11
kernel theorems (count_all4 through all_312_ports_covered_by_142) using only
[propext] or zero axioms.
• UniversalMatroidSS.lean:
kernel-verifies
all
six
symmetry
groups
(groups_Vstar_valid, groups_Fhat_valid) and exports headline_world_records.
• AuditAxioms.lean: runs #print axioms on all 29 exported theorems, confirming
strictly the standard Lean core axioms [propext, Classical.choice, Quot.sound]
for the Int/omega-based soundness theorems, [propext] or empty for all classification, group-validity, and rational cross-product theorems, and zero sorryAx, zero
Lean.ofReduceBool, zero Lean.trustCompiler.
Transparent Formal Scope. For complete formal precision, we delineate the exact trust
boundary of each verification layer: Layer 3 (Lean 4.36.0) kernel-certifies (a) the exact integer
Farkas dual identities on abstract Int-valued SymMultiBlockScheme structures for V ∗ (53/47) and
F̂ (144/125), (b) the pure-Shannon τ -swap identity, (c) elementwise symmetry-group validity for
V ∗ and F̂ , and (d) the complete exhaustive covering chain 70 → 16 → 743 ↠ 39 and consistent
canonical-port surjection 312 ↠ 142 into the 142 distinct canonical pairs canonPorts142 (which is
strictly all that Theorem 1’s covering argument requires). The distributional Copy Lemma, directsum G8 -symmetrization, real-entropy transfer of finite integer identities, and minor monotonicity
(Lemmas 5–7) are proved analytically in Section 2; exact S8 -non-isomorphism of the 39 classes,
exact Aut(Mi )-orbit minimality (142 orbits), all 142 universal integer Farkas duals, and all 21 + 6
13


strong-duality/Goldilocks primal-dual certificates are independently verified in exact zero-float
Python and SymPy (Layers 1 and 2).

7

Discussion and Open Problems

Our results reveal two broadly applicable structural principles for non-Shannon information-theoretic
linear programming:
1. Catalytic Copy-Lemma Blocks and Conditioning-Set Pruning: A Copy-Lemma block
that yields zero non-Shannon improvement in isolation (opt = 1) can strictly break a standing
barrier when coupled with a primary block, provided its conditioning set Z is pruned to the
exact Goldilocks subset rather than taken as the full complement.
2. Cross-Violation Coupling and Violation Equalization: When a matroid port admits
multiple distinct Ingleton violations, coupling separate low-dimensional Copy-Lemma blocks
targeting distinct violations on the shared G8 -invariant base cone can strictly improve upon
single-violation copy trees—as demonstrated on F̂ (23/20 → 144/125, also surpassing the
38/33 4-AK bound), where our archived coupled primal witness achieves exact numerical
equalization of both targeted Ingleton violations at −68/125.
Several natural open problems follow directly from this work: (i) Can 3-block couplings or pruned
conditional blocks push the universal bound of Theorem 1 beyond 53/47, or is 53/47 a natural
12v+10v fixed point on V ∗ ? (ii) Do higher-order cross-violation couplings improve the remaining
four classic 8-point ports (V0 at 561/491, F ∗ and Q∗ at 8/7, A∗ at 52/45), where exploratory scans
with 13v/14v blocks have not yet broken the standing barriers? (iii) Can the pruned catalytic
coupling principle be extended to the remaining Ingleton-compliant non-CI-compliant 9-point
matroids tabulated by Bamiloshin et al. [1] (Table 1), beyond the five (5, 9) matroids lifted to 89/88
by Bamiloshin and Farràs [2] (Table 4)?
AI-Assisted Research Disclosure. Exploratory LP search, exact rational certificate extraction,
zero-float Python/SymPy verification tooling, Lean 4.36.0 proof engineering, and manuscript drafting
were carried out with Google Antigravity AI assistance under human scientific direction. No heuristic
or floating-point step is trusted in any proof: all 169 exact integer certificates and the exhaustive
743 → 39 → 142 classification are independently verified in zero-float Python and SymPy (Layers 1–2),
the two headline world records (V ∗ : 53/47, F̂ : 144/125) and the complete combinatorial classification
are kernel-verified in pure-Init Lean 4.36.0 (Layer 3), and all distributional, symmetrization, and
minor-monotonicity arguments are proved analytically in Sections 2–5.

References
[1] M. Bamiloshin, A. Ben-Efraim, O. Farràs, and C. Padró, “Common information, matroid
representation, and secret sharing for matroid ports,” Designs, Codes and Cryptography, vol. 89,
pp. 143–166, 2021; DOI: 10.1007/s10623-020-00811-1; arXiv:2002.08108.
[2] M. Bamiloshin and O. Farràs, “Optimizing extension techniques for discovering nonalgebraic matroids,” Journal of Algebraic Combinatorics, vol. 62, art. 50, 2025; DOI:
10.1007/s10801-025-01462-y; arXiv:2406.18359.
[3] A. Beimel, N. Livne, and C. Padró, “Matroids can be far from ideal secret sharing,” in Proc.
5th Theory of Cryptography Conference (TCC 2008), LNCS 4948, pp. 194–212, Springer, 2008.
[4] A. Beimel, “Secret-sharing schemes: A survey,” in Proc. 3rd Int. Workshop on Coding and
Cryptology (IWCC 2011), LNCS 6639, pp. 11–46, Springer, 2011.

14


[5] E. F. Brickell and D. M. Davenport, “On the classification of ideal secret sharing schemes,”
Journal of Cryptology, vol. 4, no. 2, pp. 123–134, 1991.
[6] R. Dougherty, C. Freiling, and K. Zeger, “Non-Shannon information inequalities in four random
variables,” arXiv:1104.3602, 2011.
[7] L. Eriksson, “Resolution–Multiplicity Duality in Coupled Copy-Lemma Projections: Certified
World-Record Information Ratio Lower Bounds for Non-Representable Rank-4 Matroid SecretSharing Ports,” AIRR.SCIENCE, Record ARR-2026-6YGBRBBXC194FR8Y, Dec. 2026; https:
//airr.science/papers/ARR-2026-6YGBRBBXC194FR8Y/.
[8] O. Farràs, T. Kaced, S. Martín, and C. Padró, “Improving the linear programming technique
in the search for lower bounds in secret sharing,” in Advances in Cryptology – EUROCRYPT
2018, LNCS 10820, pp. 597–621, Springer, 2018.
[9] O. Farràs, T. Kaced, S. Martín, and C. Padró, “Improving the linear programming technique
in the search for lower bounds in secret sharing,” IEEE Transactions on Information Theory,
vol. 66, no. 11, pp. 7088–7100, 2020.
[10] E. Gürpınar and A. Romashchenko, “How to use undiscovered information inequalities: Direct
applications of the copy lemma,” in Proc. IEEE Int. Symp. on Information Theory (ISIT
2019), pp. 1377–1381, 2019; arXiv:1901.07476.
[11] E. Gürpınar, “Symmetries in linear programming for information inequalities,” in Proc. IEEE
Int. Symp. on Information Theory (ISIT 2022), pp. 760–765, 2022; arXiv:2201.11656.
[12] E. Gürpınar, “Bounds on guessing numbers and secret sharing combining information theory
methods,” Kybernetika, vol. 60, no. 5, pp. 553–575, 2024; DOI: 10.14736/kyb-2024-5-0553;
extended preprint arXiv:2310.09232.
[13] A. W. Ingleton, “Representation of matroids,” in Combinatorial Mathematics and its Applications, D. J. A. Welsh, Ed., pp. 149–167, Academic Press, 1971.
[14] J. Martí-Farré and C. Padró, “On secret sharing schemes, matroids and polymatroids,” Journal
of Mathematical Cryptology, vol. 4, no. 2, pp. 95–120, 2010.
[15] F. Matúš, “Matroid representations by partitions,” Discrete Mathematics, vol. 203, no. 1–3,
pp. 169–194, 1999.
[16] D. Mayhew and G. F. Royle, “Matroids with nine elements,” Journal of Combinatorial Theory,
Series B, vol. 98, no. 2, pp. 415–431, 2008.
[17] J. R. Metcalf-Burton, “Improved upper bounds for the information rates of the secret sharing
schemes induced by the Vámos matroid,” Discrete Mathematics, vol. 311, no. 8–9, pp. 651–662,
2011.
[18] P. Nelson and J. van der Pol, “Doubly exponentially many Ingleton matroids,” SIAM Journal
on Discrete Mathematics, vol. 32, no. 2, pp. 1145–1153, 2018.
[19] J. Oxley, Matroid Theory, 2nd ed., Oxford University Press, 2011.
[20] Z. Zhang and R. W. Yeung, “On characterization of entropy function via information inequalities,” IEEE Transactions on Information Theory, vol. 44, no. 4, pp. 1440–1452, 1998.

15
