# Resolution-Multiplicity Duality in Coupled Copy-Lemma Projections: Certified World-Record Information Ratio Lower Bounds for Non-Representable Rank-4 Matroid Secret-Sharing Ports

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6YGBRBBXC194FR8Y/](https://airr.science/papers/ARR-2026-6YGBRBBXC194FR8Y/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6YGBRBBXC194FR8Y/ARR-2026-6YGBRBBXC194FR8Y-v1.pdf](https://airr.science/papers/ARR-2026-6YGBRBBXC194FR8Y/ARR-2026-6YGBRBBXC194FR8Y-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6YGBRBBXC194FR8Y` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Information theory, Combinatorics, Cryptography and Security
- **Keywords:** secret sharing, matroid ports, information ratio, non-Shannon information inequalities, Copy Lemma, multi-block projection, Lean 4, zero-float certificate
- **AIRR-RATING-1.4 Screening:** 8.90/10 (9★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266ygbrbbxc194fr8y.v1](https://n2t.net/ark:/77985/a1arr20266ygbrbbxc194fr8y.v1)

## How to Cite

> Lluis Eriksson (2026). Resolution-Multiplicity Duality in Coupled Copy-Lemma Projections: Certified World-Record Information Ratio Lower Bounds for Non-Representable Rank-4 Matroid Secret-Sharing Ports. AIRR.SCIENCE, ARR-2026-6YGBRBBXC194FR8Y (v1). https://airr.science/papers/ARR-2026-6YGBRBBXC194FR8Y/

```bibtex
@article{arr_2026_6ygbrbbxc194fr8y,
  author  = {Lluis Eriksson},
  title   = {{Resolution-Multiplicity Duality in Coupled Copy-Lemma Projections: Certified World-Record Information Ratio Lower Bounds for Non-Representable Rank-4 Matroid Secret-Sharing Ports}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6YGBRBBXC194FR8Y (v1)},
  url     = {https://airr.science/papers/ARR-2026-6YGBRBBXC194FR8Y/},
}
```

## Abstract

We establish three simultaneous strict improvements over the standing lower bounds on the optimal secret-sharing information ratio sigma(Gamma) for the classic non-representable rank-4 8-element matroid ports A = port(AG(3,2)'), F = port(F_8), and Q = port(Q_8): sigma(A) >= 202/177 (~1.14124), sigma(F) >= 25/22 (~1.13636), and sigma(Q) >= 67/59 (~1.13559), improving the standing records of Gurpinar (ISIT 2022, Theorem 2; Kybernetika 2024, Theorem 4.2; extended preprint arXiv:2310.09232, Theorem 4.6) of 57/50, 17/15, and 17/15, respectively. All three improvements stem from Resolution-Multiplicity Duality in Coupled Copy-Lemma Projections: coupling the projected 12-variable single-copy unlumped relaxation P_{B_1} and two-copy lumped-pair relaxation P_{B_2} on the shared G_8-symmetrized base polymatroid cone Gamma_8 / G_8 (requiring 2,698, 4,938, and 6,766 symmetry-reduced LP variables rather than a 14-variable explicit joint or 16-variable naive joint distribution). We prove a Strict Coupling Synergy (Max-Separation) Theorem: on every port Gamma in {A, F, Q}, opt(P_{B_1} intersect P_{B_2}) > max(opt(P_{B_1}), opt(P_{B_2})), with all nine LP optima certified with exact zero duality gap by 18 matching exact integer primal and zero-slack dual certificates (|S|=0) using only bare-minimum Copy-Lemma marginal identity and conditional independence (no exchangeability axioms). All artifacts are audited across three layers: a pure-stdlib zero-float Python verifier (AST=(0,0,0,0), 18/18 certificates, 36/36 negative controls), a code-independent pytest/SymPy suite (6/6), and standalone pure-Init Lean 4.36.0 kernel proofs (-DwarningAsError=true, 22/22 audited theorems, zero sorryAx, zero native_decide, standard Lean core axioms only).

## Full Text

AIRR.SCIENCE · ARR-2026-6YGBRBBXC194FR8Y v1 [Information theory] 13 Dec 2026

Resolution–Multiplicity Duality in Coupled
Copy-Lemma Projections:
Certified World-Record Information Ratio Lower
Bounds for Non-Representable Rank-4 Matroid
Secret-Sharing Ports
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 13, 2026
Abstract
We establish three simultaneous strict improvements over the standing lower bounds on the
optimal secret-sharing information ratio σ(Γ) for the classic non-representable rank-4 8-element
matroid ports A = port(AG(3, 2)′ ), F = port(F8 ), and Q = port(Q8 ):
202
25
67
≈ 1.14124,
σ(F ) ≥
≈ 1.13636,
σ(Q) ≥
≈ 1.13559,
177
22
59
improving the standing records of Gürpınar (ISIT 2022, Theorem 2; Kybernetika 2024, Theorem 4.2; extended preprint arXiv:2310.09232, Theorem 4.6) of 57/50, 17/15, and 17/15,
respectively. All three improvements stem from a single structural mechanism that we term
Resolution–Multiplicity Duality in Coupled Copy-Lemma Projections. Previous non-Shannon
linear-programming bounds at 12 variables faced an architectural dilemma: allocate the four
auxiliary variables to a single unlumped 4-variable copy (high coordinate resolution, multiplicity
m = 1, block B1 ) or to two conditionally independent copies of lumped variable pairs (coarse
pair resolution, multiplicity m = 2, block B2 ). Combining both mechanisms in a single explicit
coordinate-level joint distribution requires 14 variables (214 − 1 = 16,383 coordinates by regrouping the fine copy into pairs and adjoining one additional lumped pair, or 16 variables and 65,535
coordinates naively). Adapting the coupled multi-block projection idea introduced by Gürpınar
for hat-guessing games to secret-sharing matroid ports, we couple the projected 12-variable
Shannon–Copy-Lemma relaxations PB1 and PB2 on the shared G8 -symmetrized base polymatroid cone Γ8 /G8 (which outer-approximates Γ̄∗8 /G8 ), requiring only 2,698 (A), 4,938 (F ), and
6,766 (Q) symmetry-reduced LP variables. We prove a Strict Coupling Synergy (Max-Separation)
Theorem: on every port Γ ∈ {A, F, Q}, the coupled relaxation strictly outperforms both individual 12-variable relaxations, opt(PB1 ∩ PB2 ) > max(opt(PB1 ), opt(PB2 )), with all nine exact LP
optima (202/177, 57/50, 17/15 on A; 25/22, 17/15, 17/15 on F ; 67/59, 26/23, 17/15 on Q) unconditionally certified by 18 matching exact integer primal and zero-slack dual certificates (|S| = 0,
zero duality gap). Every certificate uses only bare-minimum Copy-Lemma marginal identity and
conditional independence (no exchangeability axioms), and is audited across three layers: (i) a
pure-stdlib zero-float Python verifier (AST=(0,0,0,0)) checking all 18 certificates and rejecting
36/36 planted negative controls across A, F, Q, (ii) a code-independent pytest/SymPy rational
suite, and (iii) standalone pure-Init Lean 4.36.0 kernel proofs of the three world-record dual
inequalities with zero sorry, zero native_decide, and only the standard Lean core axioms
[propext, Classical.choice, Quot.sound].
σ(A) ≥

1

Introduction

A secret-sharing scheme for an access structure Γ ⊆ 2P on a finite set of participants P distributes
a random secret S0 (with H(S0 ) > 0) into shares (Sp )p∈P so that every authorized coalition
1


V ∈ Γ uniquely reconstructs S0 (H(S0 | SV ) = 0), whereas every unauthorized coalition V ∈
/Γ
learns no information about S0 (H(S0 | SV ) = H(S0 )). The information ratio of a scheme is
maxp∈P H(Sp )/H(S0 ), and the optimal information ratio σ(Γ) is the infimum of this ratio over all
finite discrete secret-sharing schemes realizing Γ [4].
A foundational theorem of Brickell and Davenport [5] and Matúš [14] links ideal secret sharing
(σ(Γ) = 1) to matroid ports: if σ(Γ) = 1, then Γ must be the port of a matroid M on ground set
E = {0} ∪ P (where minimal authorized sets are C \ {0} for circuits C ∋ 0 of M ), whereas every
non-matroid access structure satisfies σ(Γ) ≥ 3/2 [13]. Every matroid on at most 7 elements is
linearly representable over some field and therefore admits an ideal linear scheme (σ(Γ) = 1). The
smallest non-trivial frontier occurs at 8 elements (7 participants plus the secret), where the classic
non-representable rank-4 matroids from Oxley’s catalogue [16] (the Vámos matroid V8 , the relaxed
affine geometry AG(3, 2)′ , F8 , and Q8 ) produce nine non-isomorphic access structures (the two
non-isomorphic Vámos ports V0 , V1 together with the seven non-Vámos ports A, A∗ , F, F ∗ , F̂ , Q, Q∗ )
whose exact optimal information ratios remain open [8, 9, 10, 11].
Because all Shannon information inequalities hold for every matroid rank function, Shannon
inequalities alone yield only the trivial bound σ(Γ) ≥ 1 on every matroid port. Proving any
non-trivial lower bound σ(Γ) > 1 therefore requires non-Shannon information inequalities, initiated
by Zhang and Yeung [17] and generalized via the Copy Lemma [6, 9]. Following Beimel, Livne,
and Padró [3] and Metcalf-Burton [15] on the Vámos ports, Farràs, Kaced, Martín, and Padró [8]
used the Ahlswede–Körner (AK) lemma to prove the first non-trivial general lower bounds for
the seven non-Vámos 8-element matroid ports A, A∗ , F, F ∗ , F̂ , Q, Q∗ (obtaining 9/8 = 1.125 on
A, F, Q). Gürpınar [10, 11] subsequently advanced all seven records using 12-variable CopyLemma linear programs combined with automorphism-group symmetry reductions, establishing
σ(A) ≥ 57/50 = 1.14 and σ(F ), σ(Q) ≥ 17/15 = 1.1333 . . . (ISIT 2022 [10], Theorem 2; Kybernetika
2024 [11], Theorem 4.2 and Table 2; extended preprint arXiv:2310.09232, Theorem 4.6). For
linear schemes, the Ingleton inequality [12] gives the polymatroid lower bound 5/4 = 1.25 [8], while
stronger linear bounds yield σlin (Γ) ≥ 4/3 on A, F, Q (established via linear-rank inequalities in
Farràs et al. [7], Table 4, and via common-information methods in Bamiloshin, Ben-Efraim, Farràs,
and Padró [1], Theorem 5.1), leaving a substantial gap between general non-Shannon lower bounds
and the linear regime.

1.1

Contributions

In this paper, we adapt the coupled multi-block projection technique (introduced by Gürpınar [11],
Theorems 5.2–5.3 and Remark 5.4 for hat-guessing games) to matroid secret-sharing ports via
a complementary Resolution–Multiplicity pairing, simultaneously breaking the standing general
information-ratio lower bounds on A, F , and Q with full strong-duality and Lean 4.36.0 certification.
Theorem 1 (Certified World-Record Lower Bounds for A, F , and Q). For the non-representable
rank-4 8-element matroid ports A = port(AG(3, 2)′ ), F = port(F8 ), and Q = port(Q8 ) (defined
explicitly in Section 2), every finite discrete secret-sharing scheme satisfies:

202
57
11 
= 1.1412429378 . . .
strictly improving
= 1.14000, ∆ = +
,
177
50
8850

25
17
1 
σ(F ) ≥
= 1.1363636363 . . .
strictly improving
= 1.13333 . . . , ∆ = +
,
22
15
330


67
17
2
σ(Q) ≥
= 1.1355932203 . . .
strictly improving
= 1.13333 . . . , ∆ = +
.
59
15
885

σ(A) ≥

(1)
(2)
(3)

Theorem 2 (Strict Coupling Synergy (Max-Separation) of Projected Shannon Relaxations). For
each Γ ∈ {A, F, Q}, let PB1 , PB2 ⊂ Γ8 /G8 denote the projections onto the G8 -symmetrized 8variable Shannon polymatroid cone of the 12-variable single-copy unlumped Copy-Lemma relaxation
(B1 : fine coordinate resolution, multiplicity m = 1) and the 12-variable two-copy lumped-pair
relaxation (B2 : coarse pair resolution, multiplicity m = 2) defined in Section 3, and let opt(P)
2


Table 1: Historical progression of general lower bounds on the optimal secret-sharing information
ratio σ(Γ) for A, F , and Q, compared with individual 12-variable Copy-Lemma relaxations
PB1 , PB2 , the Ingleton polymatroid bound 5/4, and the linear secret-sharing bound 4/3 [1].
FKMP 2020 Gürpınar 22/24 Solo PB1 Solo PB2 Coupled PB1 ∩ PB2 Ingleton Linear
(AK [8])
(Thm 4.2 [11]) (1-copy) (2-copy)
(This Work)
[8]
[1]

Port
Γ
A = port(AG(3, 2)′ )
F = port(F8 )
Q = port(Q8 )

9/8
9/8
9/8

57/50 = 1.14000
17/15 ≈ 1.13333
17/15 ≈ 1.13333

57/50
17/15
26/23

17/15
17/15
17/15

202/177 ≈ 1.14124
25/22 ≈ 1.13636
67/59 ≈ 1.13559

5/4
5/4
5/4

4/3
4/3
4/3

Strict Coupling Synergy and World-Record Lower Bounds (Ingleton = 5/4; Linear = 4/3)

Certified lower bound on ¾(¡)

Port A = port(AG(3; 2) 0 )
1.145

¢ = +11=8850
57=50
(1.14000)

1.140

Port F = port(F8 )
202=177
(1.14124)

1.1400

¢ = +1=330

1.1400

25=22

1.1375

(1.13636)

1.1350

17=15

1.135

Port Q = port(Q8 )

1.1425

17=15

17=15

(1.13333)

(1.13333)

1.1275

9=8
1.125

(1.12500)

1.1250

1.1275

9=8
(1.12500)

1.1250

FKMP
2020

Solo P B2
(2-copy)

PB1 \PB2
Solo P B1
(Gürpınar) (This Work)

9=8
(1.12500)

1.1225

1.1225
1.120

(1.13333)

26=23
(1.13043)

1.1300

1.1300
1.130

67=59
(1.13559)

17=15

1.1350
1.1325

1.1325

(1.13333)

¢ = +2=885

1.1375

1.1200
FKMP
2020

Solo P B2
(2-copy)

PB1 \PB2
Solo P B1
(Gürpınar) (This Work)

1.1200
FKMP
2020

Solo P B1
(1-copy)

PB1 \PB2
Solo P B2
(Gürpınar) (This Work)

Figure 1: Progression of certified lower bounds on σ(Γ) for A, F , and Q, illustrating the strict
coupling synergy of PB1 ∩ PB2 over both individual 12-variable relaxations PB1 and PB2 (dashed
horizontal line).
denote the minimum achievable share bound R over P subject to h0 ({0}) = 1 and (6)–(8). Then the
coupled intersection PB1 ∩ PB2 strictly outperforms both individual 12-variable relaxations (strict
improvement over their maximum):
A:
F :
Q:


202
57
17 
> max opt(PB1 ) = , opt(PB2 ) =
,
177
50
15

17
17 
25
opt(PB1 ∩ PB2 ) =
> max opt(PB1 ) = , opt(PB2 ) =
,
22
15
15

67
26
17 
opt(PB1 ∩ PB2 ) =
> max opt(PB1 ) = , opt(PB2 ) =
.
59
23
15

opt(PB1 ∩ PB2 ) =

Every one of these nine LP optima is certified with zero duality gap by matching exact integer primal
polymatroid witnesses and zero-slack exact integer Farkas dual certificates (18 exact certificates in
total).
Table 1 and Figure 1 place our bounds in their exact historical context. Strikingly, Gürpınar [10,
11] had already used block B1 for A and F and block B2 for Q, but treated each port with a single
12-variable copy construction. On A and F , solo PB1 gave 57/50 and 17/15, while on Q, solo PB1
only yielded 26/23 < 17/15, forcing the switch to lumped 2-copy PB2 . Theorem 2 proves that
PB1 and PB2 carve out complementary, non-redundant polyhedral outer approximations of Γ̄∗8 /G8
inside Γ8 /G8 : their intersection strictly beats both single-block optima on all three ports without
ever forming a 14- or 16-variable joint distribution.

2

Preliminaries and Matroid Port Definitions

Throughout, random variables are finite and discrete, and H(·) denotes Shannon entropy in bits.
For a ground set of n variables {0, 1, . . . , n−1}, we identify each nonempty subset X ⊆ {0, . . . , n−1}
3


with its n-bit integer mask i∈X 2i ∈ {1, . . . , 2n − 1}, and set h(∅) = 0. The Shannon polymatroid
n
cone Γn ⊂ R2≥0−1 consists of all functions h satisfying the elementary Shannon inequalities:
P

∀i ∈ Ω = {0, . . . , n − 1}

h(Ω \ {i}) ≤ h(Ω)

(monotonicity), (4)

h(A) + h(A ∪ {i, j}) ≤ h(A ∪ {i}) + h(A ∪ {j}) ∀i < j, A ⊆ Ω \ {i, j} (submodularity).

(5)

Every entropic vector lies in Γ∗n ⊆ Γn , and its closure is the almost-entropic convex cone Γ̄∗n ⊆ Γn .

2.1

The Three Access Structures A, F , and Q

We use the exact participant numbering {1, 2, 3, 4, 5, 6, 7} (with secret S0 at index 0) of Farràs et
al. [8] and Gürpınar [10, 11]. Writing ijk for {i, j, k}, the minimal authorized sets min(Γ) and
automorphism groups G8 = Aut(Γ) ≤ S7 (extended by fixing 0) are:
• Port A = port(AG(3, 2)′ ) (8 minimal authorized sets, |G8 | = 24, 43 base orbits):
min(A) = {123, 145, 167, 246, 257, 347, 356, 1247}.
• Port F = port(F8 ) (9 minimal authorized sets, |G8 | = 8, 75 base orbits):
min(F ) = {123, 145, 167, 246, 257, 347, 356, 1247, 1256}.
• Port Q = port(Q8 ) (12 minimal authorized sets, |G8 | = 4, 111 base orbits):
min(Q) = {123, 145, 167, 246, 257, 347, 1247, 1256, 1356, 2356, 3456, 3567}.
A coalition V ⊆ {1, . . . , 7} is authorized (V ∈ Γ) iff it contains some M ∈ min(Γ). For any
secret-sharing scheme (S0 , S1 , . . . , S7 ) realizing Γ with max-share bound R ≥ max1≤k≤7 H(Sk ),
the entropy vector h(X) = H(SX ) satisfies:
∀k ∈ {1, . . . , 7},

(6)

h(V ∪ {0}) − h(V ) = 0

∀V ∈ Γ,

(7)

h(V ∪ {0}) − h(V ) − h({0}) = 0

∀V ∈
/ Γ.

(8)

h({k}) ≤ R

2.2

The Copy Lemma (Bare-Minimum Form)

Let O be a finite tuple of discrete random variables, let Z ⊆ O be a conditioning subset, and
let X = (X1 , . . . , Xb ) be a tuple of composite random variables where each Xr = SBr is a
subset (possibly a lumped pair) of variables in O. By the Copy Lemma [17, 6], there exists a
tuple F = (F1 , . . . , Fb ) defined on a joint probability space with O such that F is conditionally
independent of O given Z and (F, Z) has the same joint distribution as (X, Z). Its entropy vector
satisfies the bare-minimum linear constraints:
H(FI , W ) = H(XI , W )

∀∅ =
̸ I ⊆ {1, . . . , b}, ∀W ⊆ Z

(marginal identity), (9)

H(O, F ) + H(Z) = H(O) + H(F, Z) (conditional independence I(F ; O \ Z | Z) = 0).

(10)

We verified empirically and proved via our exact dual certificates that exchangeability equalities
H(FI , XJ , W ) = H(XI , FJ , W ) are completely unnecessary for all three world records ((1)–(3)):
equations (9)–(10) alone suffice.

4


Block B1 : Fine Resolution (m = 1)

12 variables (¡12 + Copy Lemma)
1 unlumped 4-var copy
© over Zª:
A: (S00 ; S30 ; S40 ; S70 ) over ©1; 2; 5; 6 ª
F; Q: (S00 ; S20 ; S40 ; S60 ) over 1; 3; 5; 7
Solo optima: 57=50; 17=15; 26=23

Block B2 : High Multiplicity (m = 2)

¤

¹ 8 =G8 )
Shared Base Cone ¡ 8 =G8 ( ¶ ¡

¼8

8 variables: secret S0 + shares S1 ; … ; S7
Direct-sum G8 -symmetrization:
jG8 j = 24 (A); 8 (F); 4 (Q)

Access equalities + H(Sk ) ∙ R
43 (A), 75 (F), 111 (Q) base orbits

¼8

12 variables (¡12 + 2-Step Copy)
2 conditionally indep. copies
© overªZ:
A: ((0; 3); (4; 7))(1); (2) over ©1; 2; 5; 6 ª
F; Q: ((0; 4); (2; 6))(1); (2) over 1; 3; 5; 7
¿-swap invariant; Solo: 17=15 on A; F; Q

Coupled Projection P B1 \ P B2 vs. Explicit Joint 14-Variable (or Naive 16-Variable) Distribution

Explicit joint construction needs 14 vars (16;383 coords; 16 vars / 65;535 coords naively). Coupling B1 ; B2 on 0; … ; 7 needs only
2,698 (A), 4,938 (F), 6,766 (Q) LP vars, yielding 18 exact strong-duality integer certificates (jSj = 0) strictly breaking both ceilings.
©

ª

Figure 2: Schematic of Resolution–Multiplicity Duality in Coupled Multi-Block Copy-Lemma
Projections. Two separate 12-variable Copy-Lemma relaxations (B1 : fine coordinate resolution,
multiplicity 1; B2 : coarse pair resolution, multiplicity 2) are projected onto the shared G8 symmetrized base polymatroid cone Γ8 /G8 (outer-approximating Γ̄∗8 /G8 ), bypassing a 14-variable
minimal joint (or 16-variable naive joint) distribution.

3

Resolution–Multiplicity Duality and Soundness of Multi-Block
Coupling

Figure 2 illustrates our coupled projection architecture. On each port Γ ∈ {A, F, Q}, we partition
the 8 base variables into a 4-variable conditioning set Z and its 4-variable complement U =
{0, . . . , 7} \ Z:
• For A: Z = {1, 2, 5, 6}, U = {0, 3, 4, 7}, with lumped pairs P1 = {0, 3} and P2 = {4, 7}.
• For F and Q: Z = {1, 3, 5, 7}, U = {0, 2, 4, 6}, with lumped pairs P1 = {0, 4} and P2 = {2, 6}.
We define two 12-variable Copy-Lemma blocks over the same base variables {0, . . . , 7}:
1. Block B1 (Fine Resolution, Multiplicity m = 1): Introduce 4 auxiliary variables
(F8 , F9 , F10 , F11 ) as a single unlumped copy of the four individual variables of U over Z (1
copy step, 12 variables total).
2. Block B2 (Coarse Pair Resolution, Multiplicity m = 2): Introduce two sequential
(1)
(1)
copies of the lumped pair (P1 , P2 ) over Z: first (Y8 , Y9 ) copying (P1 , P2 ) over Z, and then
(2)
(2)
(Y10 , Y11 ) copying (P1 , P2 ) over Z conditionally independently of {0, . . . , 9} (2 identical
copy steps, 12 variables total).
12

Let CBi ⊂ R2 −1 be the linear subspace cut out by the bare-minimum Copy-Lemma equalities (9)–
12
8
(10) of block Bi , and let π8 : R2 −1 → R2 −1 be coordinate projection onto {0, . . . , 7}. The
projected Shannon relaxations PBi := π8 (Γ12 ∩ CBi ) ∩ (Γ8 /G8 ) are polyhedral outer approximations
of the symmetrized almost-entropic cone Γ̄∗8 /G8 : every G8 -invariant entropic vector lies in PB1 ∩PB2 ,
whereas non-entropic polymatroids in Γ8 /G8 can lie in PB1 \ PB2 or PB2 \ PB1 , making strict
separation opt(PB1 ∩ PB2 ) > max(opt(PB1 ), opt(PB2 )) possible.

3.1

Direct-Sum Symmetrization and Subgroup Stabilization

A subtle technical point arises when combining symmetry reduction with multi-block coupling: the
stabilizer subgroup GBi preserving block Bi restricts to a proper subgroup of G8 = Aut(Γ) (for
5


instance, on A, |G8 | = 24 while |GB1 | = 4 and |GB2 | = 8; on F , |G8 | = 8 while |GB1 | = |GB2 | = 2;
on Q, |G8 | = 4 while |GB1 | = 1 and |GB2 | = 2). If one averaged an un-symmetrized extension
h(1) over GB1 directly, its base marginal on {0, . . . , 7} would be the GB1 -average rather than the
G8 -average. We eliminate this potential gap completely via finite direct-sum symmetrization before
applying the Copy Lemma.
Lemma 3 (Direct-Sum G8 -Symmetrization). Let S = (S0 , S1 , . . . , S7 ) be any finite discrete secretsharing scheme realizing Γ with s0 := H(S0 ) > 0 and max1≤k≤7 H(Sk ) ≤ R. Let {S (g) : g ∈ G8 } be
|G8 | mutually independent copies of S, and define the product random vector Se = (Se0 , . . . , Se7 ) by
(g) 

Sei := Sg(i) g∈G8 ,

i ∈ {0, 1, . . . , 7}.

Then Se is a finite discrete secret-sharing scheme realizing Γ whose entropy function h0 (X) := H(SeX )
is identically G8 -invariant (h0 (g(X)) = h0 (X) for all g ∈ G8 ), with h0 ({0}) = |G8 | s0 and
max1≤k≤7 h0 ({k}) ≤ |G8 | R.
Proof. By mutual independence of the |G8 | copies, H(SeX ) = g∈G8 H(Sg(X) ) for every X ⊆
{0, . . . , 7}. Since G8 is a group fixing 0 and mapping authorized sets to authorized sets (and
P
e
unauthorized sets to unauthorized sets), H(Seg′ (X) ) =
g∈G8 H(S(g◦g ′ )(X) ) = H(SX ) for all
′
g ∈ G8 . Equations (7)–(8) hold term-by-term for every g ∈ G8 , so they hold for the sum, and
P
H(Sek ) = g∈G8 H(Sg(k) ) ≤ |G8 | R.
P

Lemma 4 (Pure-Shannon τ -Swap Invariance for Two Sequential Copies). Let h be any polymatroid
on (X, Y (1) , Y (2) , Z) satisfying the two sequential conditional independence equalities I(Y (1) ; X |
Z) = 0 and I(Y (2) ; X, Y (1) | Z) = 0. Then h automatically satisfies the swapped equalities
I(Y (2) ; X | Z) = 0 and I(Y (1) ; X, Y (2) | Z) = 0.
Proof. Adding the two hypotheses cancels h(XY (1) Z) and yields the manifestly (Y (1) , Y (2) )symmetric identity
h(XY (1) Y (2) Z) + 2h(Z) = h(XZ) + h(Y (1) Z) + h(Y (2) Z).
Rearranging gives I(Y (2) ; X | Z)+I(Y (1) ; X, Y (2) | Z) = 0. By submodularity (5), both conditional
mutual informations are nonnegative, so both vanish identically. (Formally proved in Lean 4 as
MatroidSS.two_copy_ci_swap_invariant.)
Proposition 5 (Soundness of Coupled Multi-Block Symmetry Reduction). Let Se be the G8 invariant finite discrete scheme of Lemma 3. Applying the Copy Lemma independently to Se
produces 12-variable discrete extensions realizing B1 and B2 whose restrictions to {0, . . . , 7} both
equal h0 . Let GB1 be the group of permutations of {0, . . . , 11} induced by elements of G8 stabilizing
Z and permuting U , and let GB2 be the group generated by elements of G8 stabilizing Z and {P1 , P2 }
together with the copy-swap involution τ = (8 10)(9 11) fixing {0, . . . , 7}. Averaging the entropy
vector of B1 over GB1 and the entropy vector of B2 over GB2 yields a valid symmetry-invariant
coupled triple (h0 , h̄(1) , h̄(2) ) satisfying all Shannon inequalities (4)–(5), all bare-minimum CopyLemma equalities (9)–(10), and exact base coupling h̄(1) |{0..7} = h̄(2) |{0..7} = h0 , with unchanged
ratio R/s0 .
Proof. Every g ∈ GB1 preserves monotonicity, submodularity, and (9)–(10) for B1 . Every g ∈ GB2
preserves monotonicity, submodularity, marginal identity (9), and, by Lemma 4, the pair of
conditional independence equalities (10) for B2 . Crucially, for any X ⊆ {0, . . . , 7} and any g ∈ GBi ,
the restriction g|{0..7} lies in G8 (with τ |{0..7} = id). Because h0 is already G8 -invariant, h(i) (g(X)) =
P
h0 (g(X)) = h0 (X) for every g ∈ GBi , whence the average h̄(i) (X) = |G1B | g∈GB h(i) (g(X)) equals
i
i
h0 (X) identically.

6


Table 2: Exact integer Farkas dual certificate metrics for the coupled relaxations PB1 ∩ PB2 across
A, F , and Q, together with exact primal witness denominators Lc , L1 , L2 (coupled, solo B1 , solo
B2 ). Here LP Vars counts all base and block orbits plus the scalar variable R; total inequalities
are orbit-deduplicated; all dual certificates have zero non-negativity slack (|S| = 0).
Port

Bound |G8 | LP Vars |GB1 |, |GB2 |

A
F
Q

202/177
25/22
67/59

24
8
4

2,698
4,938
6,766

Scale |W | (active/total) |U |

4, 8
16
2, 2 28,600
1, 2 221,156

max |W | Primal Lc , L1 , L2

1,156/33,185 280
10,127
2,505/73,046 446
2,399,688
3,313/105,498 620 331,079,986

3,894, 8,200, 30
308, 60, 15
2,832, 276, 45

Remark 6 (No Joint 14- or 16-Variable Distribution Assumed). Proposition 5 never assumes that
B1 and B2 exist simultaneously on a single joint probability space (14 variables by regrouping the
fine copy into pairs and adjoining one second pair-copy, or 16 variables naively) with cross-block
Shannon inequalities between B1 ’s copies and B2 ’s copies. Only the two separate 12-variable
extensions of the same 8-variable distribution Se are used, which is unconditionally guaranteed by
two independent applications of the Copy Lemma.

4

Exact Integer Strong-Duality Certificates (18 Exact Witnesses)

For each port Γ ∈ {A, F, Q}, Proposition 5 yields an orbit-reduced linear program minimizing R
subject to h0 ({0}) = 1, share bounds (6), access equalities (7)–(8), and the coupled Shannon +
Copy-Lemma constraints of B1 and B2 . We solved each primal LP with HiGHS interior-point plus
crossover, applied a dual ℓ1 -sparsification simplex pass to isolate a compact active support, and
reconstructed 100% exact integer dual multipliers using exact rational arithmetic (direct exact
reconstruction on A, F , and the smaller solo blocks, and full-rank exact rational RREF via FLINT
fmpq_mat on the larger active systems such as the 4,326 × 3,933 system of Q).
In every dual certificate (all 3 coupled world-record duals and all 6 solo-block duals), all
non-negativity slacks vanished identically (|S| = 0), producing a homogeneous exact integer
identity:
X
X
D · R − N · h0 ({0}) =
Wi · (−a⊤
Uj · (e⊤
(11)
i h) +
j h),
i∈I

j∈E

where D, N ∈ Z>0 , every inequality weight satisfies Wi ∈ Z>0 on a valid share bound, monotonicity,
or submodularity constraint (−a⊤
i h ≥ 0), every equality weight Uj ∈ Z \ {0} multiplies a valid
access-structure, Copy-Lemma marginal/CI, or base-coupling equality (e⊤
j h = 0), and every orbit
column cancels to exact integer 0 (except R to +D and h0 ({0}) to −N ). Because (11) is a finite
exact integer linear identity, it holds identically for any real-valued (or integer-valued) entropy
vector (R, h0 , h̄(1) , h̄(2) ), immediately yielding R ≥ (N/D) h0 ({0}).
Table 2 and Figure 3 summarize the exact coupled certificate anatomy. Only 3.1%–3.5% of
the orbit-deduplicated elementary Shannon inequalities are active in each coupled dual proof,
and submodularity mass is distributed substantially across both blocks: 686 (B1 ) vs. 461 (B2 ) on
A; 1,092 (B1 ) vs. 1,400 (B2 ) on F ; and 1,855 (B1 ) vs. 1,443 (B2 ) on Q. Deleting either block
immediately destroys dual feasibility.
To certify Theorem 2 with exact zero-gap strong duality on all nine LP optima without any
floating-point solver tolerance, each JSON archive certificates/cert_{A,F,Q}.json contains
six complete exact integer certificates (18 certificates total):
• Port A: coupled B1 ∩ B2 dual (3232/2832) and primal (4444/3894 = 202/177); solo B1 dual
(684/600, |W | = 700, |U | = 190) and primal (9348/8200 = 57/50); solo B2 dual (170/150,
|W | = 594, |U | = 125) and primal (34/30 = 17/15).
• Port F : coupled B1 ∩ B2 dual (715000/629200) and primal (350/308 = 25/22); solo
B1 dual (1071/945, |W | = 1014, |U | = 273) and primal (68/60 = 17/15); solo B2 dual
(14351162/12662790, |W | = 1579, |U | = 245) and primal (17/15, L = 15).
7


(a) Active Inequality Rows by Block ( S = 0)
2000
1750

700
1855

1500

1443

1400

1250

(b) Active Equality Rows by Semantic Class

j

Active equality multipliers (Uj ≠ 0)

Active positive dual multipliers (Wi > 0)

j

Submodularity (B1 )
Submodularity (B2 )
Mono + Share bounds

1092

1000
750
500

686
461

250
0

A (202=177)

15

13

9
F (25=22)

600
500

Total: 620

Total: 446

400
300

Total: 280

200
100
0

Q (67=59)

Access structure (auth + unauth)
Copy Lemma (B1 : marg + CI)
Copy Lemma (B2 : marg + CI)
Base coupling (¼8 to B1 )
Base coupling (¼8 to B2 )

A (202=177)

F (25=22)

Q (67=59)

Figure 3: Exact coupled dual certificate anatomy across A, F , and Q. (a) Active positive inequality
multipliers split cleanly across submodularity in B1 and B2 , confirming both blocks carry substantial
load. (b) Active equality rows by semantic class (access structure, Copy-Lemma marginal/CI, and
base coupling).
• Port Q: coupled B1 ∩ B2 dual (14817452/13048204) and primal (3216/2832 = 67/59); solo
B1 dual (315276/278898, |W | = 1928, |U | = 452) and primal (312/276 = 26/23); solo B2
dual (95567472/84324240, |W | = 1399, |U | = 255) and primal (51/45 = 17/15).
Every primal witness is checked in exact integer arithmetic against all elementary 12-variable
monotonicity and submodularity inequalities, all access-structure equalities, all Copy-Lemma
marginal and CI equalities, and all base-coupling equalities of its block(s).

5

Three-Layer Verification and Lean 4.36.0 Formalization

All artifacts are released under the MIT license in the companion repository https://github.c
om/lluiseriksson/matroid-secret-sharing-world-records (tag v1.2.0) and verified across
three layers.

5.1

Layer 1: Pure-Stdlib Zero-Float Verifier and 36 Planted Negative Controls

The standalone script verify_matroid_ss_zero_float.py uses strictly Python standard-library
modules (ast, copy, fractions, hashlib, itertools, json, os, sys) and runs an internal
AST audit confirming AST=(0,0,0,0) (zero float literals, zero float() calls, zero numericallibrary imports, zero / true-division operators). The exact SHA-256 prefixes of the 18-certificate
JSON archives are a9842d30b00a40f2 (cert_A.json, 267 KB), 78188405b336bf14 (cert_F.json,
526 KB), and 2de3a6fb7f22a167 (cert_Q.json, 718 KB). Crucially, the verifier never trusts
opaque matrix row indices: it re-derives Aut(Γ), GB1 , GB2 , and all orbit maps from scratch from
the minimal authorized sets, semantically validates every rule tag (share_bound, mono, submod,
auth, unauth, copy_marg, copy_ci, couple), verifies all 9 exact integer dual cancellations and
all 9 exact integer primal polymatroid witnesses (18/18 strong-duality certificates), and executes
12 planted negative controls on each of A, F, Q directly in main() (36/36 mutations caught and
rejected).

5.2

Layer 2: Code-Independent pytest and SymPy Cross-Verification

The test suite test_matroid_ss.py (pytest -q -W error, 6/6 passing) implements its own
completely separate automorphism-group, subgroup-closure, and orbit reconstruction without
importing any group or orbit helpers from Layer 1, independently re-verifies all 18 exact dual
8


and primal certificates using sympy.Rational, verifies the antichain, connectivity, and τ -swap
structural preconditions (B2 ’s two copy steps are identical), and re-checks all 36 negative controls.

5.3

Layer 3: Standalone Pure-Init Lean 4.36.0 Kernel Formalization

We formalized the coupled multi-block Farkas dual soundness engine and all three world-record
inequalities of Theorem 1 in standalone Lean 4.36.0 (lean/, zero Mathlib imports, compiled with
-DwarningAsError=true):
• MatroidSSCore.lean defines the Int-valued BlockPolymatroid and SymMultiBlockScheme
records, proves the τ -swap theorem (two_copy_ci_swap_invariant), implements an O(d)
depth-13 binary coefficient tree (CoeffTree) and representative tree (NatTree) with exact structural-induction soundness proofs (eval_add, eval_of_isAllZero), and proves
verifyDualCert_sound: whenever verifyDualCert c = true, any coupled scheme satisfies c.N · h0 (1) ≤ c.D · R. Every mask in every rule carries an explicit group-element witness
(o, gidx ) checked via applyPerm, ensuring zero trusted orbit tables.
• CertA.lean (43.3 s), CertF.lean (106.0 s), and CertQ.lean (129.9 s) prove verifyDualCert
cert = true via pure kernel reduction (by decide, zero native_decide) and deduce:
– PortA.matroid_A_world_record: 202 · h0 (1) ≤ 177 · R (plus beats_standing and
superadditive),
– PortF.matroid_F_world_record: 25 · h0 (1) ≤ 22 · R (plus beats_standing and
superadditive),
– PortQ.matroid_Q_world_record: 67 · h0 (1) ≤ 59 · R (plus beats_standing and
superadditive).
• MatroidSSWorldRecords.lean (1.7 s) additionally kernel-verifies elementwise symmetry validity for all nine groups (G8 , GB1 , GB2 for A, F, Q; note that B2 ’s two copy steps are identical)
via groups_A_valid, groups_F_valid, and groups_Q_valid.
• AuditAxioms.lean runs #print axioms on all 22 exported theorems across MatroidSSCore,
CertA, CertF, CertQ, and MatroidSSWorldRecords, confirming strictly the standard Lean
core axioms [propext, Classical.choice, Quot.sound] (or [propext] / empty for pure
decidability and tree lemmas), with zero sorryAx, zero Lean.ofReduceBool, and zero
Lean.trustCompiler.
For full formal transparency, we note the exact boundary of Layer 3: Lean 4.36.0 kernel-certifies the
exact integer Farkas dual identities (11) on abstract Int-valued SymMultiBlockScheme structures,
the τ -swap Shannon identity, and the rational cross-products; the distributional Copy Lemma,
finite direct-sum symmetrization (Lemma 3 and Proposition 5), and transfer of the finite exact
integer linear identity (11) to real-valued Shannon entropies are established mathematically in
Sections 3–4, while subgroup closure and all 18 exact strong-duality primal/dual certificates of
Theorem 2 are verified in Layers 1 and 2.

6

Exploratory Numerical Observations and Open Problems

In addition to the certified theorems in Sections 1–5, we record two exploratory numerical
observations (obtained via floating-point HiGHS interior-point scans without archived formal
certificates; they serve solely to contextualize future search directions and are not required for
Theorems 1 or 2):
1. Numerical Plateau on A∗ , F ∗ , F̂ , Q∗ , and V0 : Across exploratory 2-block and 3-block
12-variable Resolution–Multiplicity LP scans (over 40 tested pairings, including nested twostep unlumped/lumped hybrids), all four remaining non-Vámos ports numerically plateaued
9


at Gürpınar’s [11] 12-variable bounds (52/45, 8/7, 23/20, 8/7; note that recent 2025 work
by Bamiloshin and Farràs [2], Table 3, has separately improved F̂ to 38/33 via extension techniques), and Vámos V0 plateaued at Gürpınar and Romashchenko’s 561/491 [9].
Structurally, Gürpınar’s Theorem 4.2 [11] already used two-step sequential copy trees for
A∗ , F ∗ , F̂ , Q∗ , whereas A, F, Q used single-mode B1 or B2 blocks, leaving the complementary
Resolution–Multiplicity axis unexploited.
2. Exploratory Base-8 Zhang–Yeung Cut Check on A, F, Q: In numerical scans over the
36 singleton and pair subsets of {0, . . . , 7}, the tested primal optima of A (202/177) and F
(25/22) showed no Zhang–Yeung violations; on Q (67/59), while particular degenerate primal
vertices (including the archived exact coupled primal witness) exhibit base-8 Zhang–Yeung
violations, numerically adjoining the violated base-8 Zhang–Yeung inequalities in HiGHS left
the LP objective unchanged at 67/59 (within solver tolerance).
Two natural open directions emerge directly from our results: (i) extending multi-block coupling
to 13- or 14-variable blocks (e.g., coupling B1 with a 3-copy lumped 14-variable block B3 on
A, F, Q, or coupling distinct sequential copy trees on A∗ , F ∗ , F̂ , Q∗ , V0 ), and (ii) systematically
characterizing which pairs of Copy-Lemma projections exhibit strict coupling synergy on general
network coding and hat-guessing linear programs.
AI-Assisted Research Disclosure. Computational search, dual and primal certificate extraction, zero-float verification tooling, and Lean 4 proof engineering were carried out with AI
assistance under human direction. No heuristic search step is trusted in our proofs: all 18 exact
strong-duality integer certificates backing Theorems 1 and 2 are independently verified in zero-float
Python and SymPy (Layers 1–2), the three world-record integer Farkas dual inequalities, τ -swap
Shannon identity, and symmetry-group checks are kernel-verified in Lean 4.36.0 (Layer 3), and
the distributional Copy-Lemma, direct-sum symmetrization, and real-entropy transfer steps are
proved analytically in Sections 3–4.

References
[1] M. Bamiloshin, A. Ben-Efraim, O. Farràs, and C. Padró, “Common information, matroid
representation, and secret sharing for matroid ports,” Designs, Codes and Cryptography,
vol. 89, pp. 143–166, 2021; DOI: 10.1007/s10623-020-00811-1; arXiv:2002.08108.
[2] M. Bamiloshin and O. Farràs, “Optimizing extension techniques for discovering nonalgebraic matroids,” Journal of Algebraic Combinatorics, vol. 62, no. 3, 2025; DOI:
10.1007/s10801-025-01462-y.
[3] A. Beimel, N. Livne, and C. Padró, “Matroids can be far from ideal secret sharing,” in Proc.
5th Theory of Cryptography Conference (TCC 2008), LNCS 4948, pp. 194–212, Springer, 2008.
[4] A. Beimel, “Secret-sharing schemes: A survey,” in Proc. 3rd Int. Workshop on Coding and
Cryptology (IWCC 2011), LNCS 6639, pp. 11–46, Springer, 2011.
[5] E. F. Brickell and D. M. Davenport, “On the classification of ideal secret sharing schemes,”
Journal of Cryptology, vol. 4, no. 2, pp. 123–134, 1991.
[6] R. Dougherty, C. Freiling, and K. Zeger, “Non-Shannon information inequalities in four
random variables,” arXiv:1104.3602, 2011.
[7] O. Farràs, T. Kaced, S. Martín, and C. Padró, “Improving the linear programming technique
in the search for lower bounds in secret sharing,” in Advances in Cryptology – EUROCRYPT
2018, LNCS 10822, pp. 597–621, Springer, 2018.
10


[8] O. Farràs, T. Kaced, S. Martín, and C. Padró, “Improving the linear programming technique
in the search for lower bounds in secret sharing,” IEEE Transactions on Information Theory,
vol. 66, no. 11, pp. 7088–7100, 2020.
[9] E. Gürpınar and A. Romashchenko, “How to use undiscovered information inequalities: Direct
applications of the copy lemma,” in Proc. IEEE Int. Symp. on Information Theory (ISIT
2019), pp. 1377–1381, 2019; arXiv:1901.07476.
[10] E. Gürpınar, “Symmetries in linear programming for information inequalities,” in Proc. IEEE
Int. Symp. on Information Theory (ISIT 2022), pp. 760–765, 2022; arXiv:2201.11656.
[11] E. Gürpınar, “Bounds on guessing numbers and secret sharing combining information theory
methods,” Kybernetika, vol. 60, no. 5, pp. 553–575, 2024; DOI: 10.14736/kyb-2024-5-0553;
extended preprint arXiv:2310.09232.
[12] A. W. Ingleton, “Representation of matroids,” in Combinatorial Mathematics and its Applications, D. J. A. Welsh, Ed., pp. 149–167, Academic Press, 1971.
[13] J. Martí-Farré and C. Padró, “On secret sharing schemes, matroids and polymatroids,” Journal
of Mathematical Cryptology, vol. 4, no. 2, pp. 95–120, 2010.
[14] F. Matúš, “Matroid representations by partitions,” Discrete Mathematics, vol. 203, no. 1–3,
pp. 169–194, 1999.
[15] J. R. Metcalf-Burton, “Improved upper bounds for the information rates of the secret sharing
schemes induced by the Vámos matroid,” Discrete Mathematics, vol. 311, no. 8–9, pp. 651–662,
2011.
[16] J. Oxley, Matroid Theory, 2nd ed., Oxford University Press, 2011.
[17] Z. Zhang and R. W. Yeung, “On characterization of entropy function via information inequalities,” IEEE Transactions on Information Theory, vol. 44, no. 4, pp. 1440–1452, 1998.

11
