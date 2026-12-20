# Diameter-2 Super-Contractivity Failure on Complete Bipartite Graphs, Certified Exact Variational Constants, Breakdown of Binary and Uniform-Ternary Extremizers at Seven Vertices, and an Independent Formalized Proof for Star Graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2T3XER46658EMBCR/](https://airr.science/papers/ARR-2026-2T3XER46658EMBCR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2T3XER46658EMBCR/ARR-2026-2T3XER46658EMBCR-v1.pdf](https://airr.science/papers/ARR-2026-2T3XER46658EMBCR/ARR-2026-2T3XER46658EMBCR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2T3XER46658EMBCR` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Harmonic Analysis, Discrete Mathematics, Mathematical Analysis
- **Keywords:** Hardy-Littlewood maximal operator, discrete p-variation, finite graphs, complete bipartite graphs, star graphs, Farkas duality, exact rational linear programming, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.30/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262t3xer46658embcr.v1](https://n2t.net/ark:/77985/a1arr20262t3xer46658embcr.v1)

## How to Cite

> Lluis Eriksson (2026). Diameter-2 Super-Contractivity Failure on Complete Bipartite Graphs, Certified Exact Variational Constants, Breakdown of Binary and Uniform-Ternary Extremizers at Seven Vertices, and an Independent Formalized Proof for Star Graphs. AIRR.SCIENCE, ARR-2026-2T3XER46658EMBCR (v1). https://airr.science/papers/ARR-2026-2T3XER46658EMBCR/

```bibtex
@article{arr_2026_2t3xer46658embcr,
  author  = {Lluis Eriksson},
  title   = {{Diameter-2 Super-Contractivity Failure on Complete Bipartite Graphs, Certified Exact Variational Constants, Breakdown of Binary and Uniform-Ternary Extremizers at Seven Vertices, and an Independent Formalized Proof for Star Graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2T3XER46658EMBCR (v1)},
  url     = {https://airr.science/papers/ARR-2026-2T3XER46658EMBCR/},
}
```

## Abstract

Let G=(V,E) be a finite connected undirected graph, let M_G denote the centered Hardy-Littlewood maximal operator on G, and let C_{G,p} = sup_{f non-constant} Var_p(M_G f)/Var_p(f) be the sharp p-variation constant for p in (0, infinity), with C_G:= C_{G,1}. We establish four main results advancing the sharp variational program of Liu-Xue (2021), Gonzalez-Riquelme-Madrid (2021, 2022), and Gonzalez-Riquelme-Kovac-Madrid (2026). First, on complete bipartite graphs K_{a,b} (diameter 2), we prove exact closed-form single-vertex Dirac-spike identities governed by the discriminant Delta(a,b) = (a-2)(b-2)-3, yielding an exact side-flip and contractivity threshold for single-vertex spikes at K_{3,5} (Delta=0), explicit diameter-2 super-contractivity failure already on 8 vertices via C_{K_{4,4}} >= 41/40 > 1 and C_{K_{3,6}} >= 37/36 > 1 (with sup_{a,b} C_{K_{a,b}} >= 2), a sharp phase transition at p=2 for single-vertex spikes on K_{a,b}, and an elementary diameter-2 proof of unbounded p-variation divergence sup_m C_{K_{m,m},p} = infinity for every p in (0,1). Second, we provide independent exact-Q Farkas-dual polyhedral LP certificates confirming all 6 connected 4-vertex graphs (C_G = 3/4, matching Theorem 2 of arXiv:2603.12462), upgrading Observation 3 of arXiv:2603.12462 across all 21 connected 5-vertex graphs to an unconditional theorem (C_G in {4/5, 49/60, 33/40, 5/6, 17/20} with exact multiplicities 10, 1, 4, 1, 5), and certifying the 6-vertex benchmarks C_{K_{3,3}} = 11/12, C_{K_{2,4}} = 9/10, and C_{C_6} = 5/6; every certified constant is attained by a single-vertex Dirac spike. Third, we prove that binary {0,1}^7 and equally spaced ternary {0,1,2}^7 extremizer sufficiency both fail at n=7 via explicit 7-vertex graphs H_1 (f_1=(0,1,0,1,2,0,0) giving 17/21 > 45/56 over all non-constant {0,1}^7 inputs) and H_2 (non-equally-spaced three-valued f_2=(1,1,0,1,1,0,3) in {0,1,3}^7 giving 29/30 > 20/21 over all non-constant {0,1,2}^7 inputs). Fourth, for star graphs S_n (n >= 3, p in (0,1])--where the Liu-Xue conjecture and real-valued extremizer classification were resolved in November 2026 by Liu-Lian-Wang (arXiv:2611.15377) and Lu-Zhao (arXiv:2611.24180)--we contribute a short, self-contained independent proof reducing directly to Lemma 7 of arXiv:2603.12462, together with a standalone pure-Init Lean 4.36.0 formalization of the universal integer p=1 star inequality and discrete algebraic cores. All 30 exact-Q Farkas certificates and both 7-vertex counterexamples are verified by an AST-audited zero-float Python verifier (11/11 pytest -W error tests), and 35 audited declarations pass Lean 4.36.0 (-DwarningAsError=true, 0 sorryAx, 0 Classical.choice, 0 native_decide).

## Full Text

AIRR.SCIENCE · ARR-2026-2T3XER46658EMBCR v1 [Harmonic Analysis] 13 Dec 2026

Diameter-2 Super-Contractivity Failure on Complete Bipartite
Graphs, Certified Exact Variational Constants, Breakdown of
Binary and Uniform-Ternary Extremizers at Seven Vertices, and
an Independent Formalized Proof for Star Graphs
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 13, 2026
· License: CC-BY-4.0 (manuscript), MIT (code &
Lean 4)
Companion Repository:
https://github.com/lluiseriksson/hl-maximal-star-bipartite-variation

AIRR Record: ARR-2026-2T3XER46658EMBCR

Abstract
Let G = (V, E) be a finite connected undirected graph, let MG denote the centered Hardy–
Littlewood maximal operator on G, and let CG,p = supf non-constant Varp (MG f )/ Varp (f ) be
the sharp p-variation constant for p ∈ (0, ∞), with CG := CG,1 . We establish four main
results advancing the sharp variational program of Liu–Xue (2021), González-Riquelme–
Madrid (2021, 2022), and González-Riquelme–Kovač–Madrid (2026). First, we analyze the
centered operator on complete bipartite graphs Ka,b (diameter 2), proving exact closed-form
single-vertex Dirac-spike identities governed by the discriminant ∆(a, b) = (a − 2)(b − 2) − 3.
This yields an exact side-flip and contractivity threshold for single-vertex Dirac spikes at K3,5
(∆ = 0), explicit diameter-2 super-contractivity failure already on 8 vertices via CK4,4 ≥
41/40 > 1 and CK3,6 ≥ 37/36 > 1 (with supa,b CKa,b ≥ 2), a sharp phase transition at p = 2
for single-vertex spikes on Ka,b , and an elementary diameter-2 proof of unbounded p-variation
divergence supm CKm,m ,p = ∞ for every p ∈ (0, 1). Second, we provide independent exact-Q
Farkas-dual polyhedral LP certificates confirming all 6 connected 4-vertex graphs (CG = 3/4,
matching Theorem 2 of arXiv:2603.12462), upgrading Observation 3 of arXiv:2603.12462
across all 21 connected 5-vertex graphs from computational evidence to an unconditional
theorem (CG ∈ {4/5, 49/60, 33/40, 5/6, 17/20} with exact multiplicities 10, 1, 4, 1, 5), and
certifying the 6-vertex benchmarks CK3,3 = 11/12, CK2,4 = 9/10, and CC6 = 5/6; every
certified constant on n ∈ {4, 5} and these three 6-vertex benchmarks is attained by a singlevertex Dirac spike. Third, we prove that binary {0, 1}7 and equally spaced ternary {0, 1, 2}7
extremizer sufficiency both fail at n = 7: we exhibit explicit 7-vertex graphs H1 and H2
on which f1 = (0, 1, 0, 1, 2, 0, 0) attains 17/21 > 45/56 = max{Var1 (MH1 g)/ Var1 (g) : g ∈
{0, 1}7 non-constant} and the non-equally-spaced three-valued input f2 = (1, 1, 0, 1, 1, 0, 3) ∈
{0, 1, 3}7 attains 29/30 > 20/21 = max{Var1 (MH2 g)/ Var1 (g) : g ∈ {0, 1, 2}7 non-constant}.
Fourth, for star graphs Sn (n ≥ 3, p ∈ (0, 1])—where the Liu–Xue conjecture CSn ,p = 1 − 1/n
and real-valued extremizer classification were resolved in November 2026 by Liu–Lian–
Wang (arXiv:2611.15377) and Lu–Zhao (arXiv:2611.24180)—we contribute a short, selfcontained independent proof reducing directly to Lemma 7 of arXiv:2603.12462, together
with a pure-Init Lean 4.36.0 formalization of the universal integer p = 1 star inequality and
discrete algebraic cores. All 30 exact-Q Farkas certificates and both 7-vertex counterexamples
are verified by an AST-audited zero-float Python verifier (11/11 pytest -W error tests),
while the integer p = 1 star inequality, Ka,b spike identities, integer Farkas soundness lemmas,
all 30 witness evaluations, all 6 complete 4-vertex Farkas Boolean checks, and both 7-vertex
alphabet bounds are kernel-verified across 35 audited declarations in standalone Init-only
Lean 4.36.0 (0 sorryAx, 0 Classical.choice, 0 native_decide).

1


1

Introduction and Main Results

The study of the smoothing and variational regularity of Hardy–Littlewood maximal operators
began with Kinnunen’s boundedness theorem in Sobolev spaces [7], Tanaka’s 1-variation bound
with constant 2 for the uncentered operator on R [13], and Aldaz–Pérez Lázaro’s sharp constant 1 [1], followed by Bober–Carneiro–Hughes–Pierce [2], Temur [14], and Kurka’s boundedness
theorem for the centered operator [8]; see Carneiro’s survey [3] for an overview. Soria and
Tradacete [12] initiated the systematic investigation of best constants for maximal operators on
finite graphs, and Liu–Xue [10] introduced the p-variation problem on finite undirected graphs,
further developed by González-Riquelme–Madrid [5, 6], González-Riquelme–Kovač–Madrid [4],
and in November 2026 by Liu–Lian–Wang [9] and Lu–Zhao [11].
Let G = (V, E) be a finite, simple, connected, undirected graph with vertex set V of
cardinality n = |V | ≥ 2 and edge set E, equipped with its shortest-path graph metric dG . For
v ∈ V and r ∈ Z≥0 , let BG (v, r) = {w ∈ V : dG (v, w) ≤ r} be the closed ball of radius r centered
at v. The centered Hardy–Littlewood maximal operator on G acts on functions f : V → R by
X
1
|f (w)|,
r≥0 |BG (v, r)|
w∈B (v,r)

MG f (v) := max

v ∈ V.

G

For any exponent p ∈ (0, ∞), the p-variation of f : V → R is defined as
1/p



Varp (f ) := 

|f (u) − f (v)|p 

X

,

{u,v}∈E

and the sharp p-variation constant of MG is
CG,p :=

sup

f : V →R
f non-constant

Varp (MG f )
,
Varp (f )

CG := CG,1 .

Note that for p ∈ (0, 1), Varp is a quasi-seminorm rather than a seminorm, and Varp (f )p =
P
p
{u,v}∈E |f (u) − f (v)| is subadditive.
Liu and Xue [10, Conjecture 1.1] posed two benchmark conjectures for the centered maximal
operator: (i) CKn ,p = 1 − 1/n on complete graphs Kn (n ≥ 3, p > 0), proved for p ≥ log6 4 in [5,
Theorem 1(iii)] and completely resolved for all p > 0 in [4, Theorem 1]; and (ii) CSn√
,p = 1 − 1/n
on star graphs Sn = K1,n−1 , disproved for p > 1 in [5, Theorem 2(i)] (with CSn ,2 = n1 n2 − n − 1
in [6, Theorem 14]), proved for p ∈ [1/2, 1] or n = 4 in [5, Theorem 2(ii)–(iii)], and resolved for the
remaining range n ≥ 4, p ∈ (0, 1) in November 2026 by Liu–Lian–Wang [9, Theorem 1.3], with
the full real-valued extremizer classification for all n ≥ 3 and p > 0 established by Lu–Zhao [11,
Theorems 4.2–4.3].
Beyond complete and star graphs, González-Riquelme–Kovač–Madrid [4] proved CG = 3/4
for all 6 connected 4-vertex graphs using linear programming and Mathematica ([4, Theorem 2]),
reported Mathematica optimization evidence for all 21 connected 5-vertex graphs ([4, Observation 3]: CG ∈ {4/5, 49/60, 33/40, 5/6, 17/20}), showed supG CG,p = ∞ for every p ∈ (0, ∞) via
an explicit family of large graphs ([4, Theorem 4]), and conjectured CPn = 1 − 1/n for all path
graphs Pn ([4, Conjecture 5]).
The present paper investigates three natural structural questions left open by [4, 9, 11]: (1)
how small in diameter and vertex count non-contractive graphs (CG > 1) can be, exhibiting
explicit diameter-2 examples already on 8 vertices via complete bipartite graphs Ka,b ; (2)
unconditional exact-Q Farkas-dual polyhedral certification upgrading [4, Observation 3] on 5
vertices, providing an independent mechanized certificate suite for [4, Theorem 2] on 4 vertices,
and certifying three 6-vertex benchmarks (K3,3 , K2,4 , C6 ); and (3) whether single-vertex Diracspike or small-alphabet extremizer sufficiency persists at larger orders, proving unconditionally
2


that both binary {0, 1}7 and equally spaced ternary {0, 1, 2}7 sufficiency fail on connected
7-vertex graphs. We also include a short, self-contained independent proof and pure-Init
Lean 4.36.0 formalization of the integer p = 1 star inequality and discrete algebraic cores for Sn
(p ∈ (0, 1]).

1.1

Main Theorems

Theorem 1.1 (Complete Bipartite Graphs Ka,b : Exact Spike Identities, Phase Transitions, and
Diameter-2 Super-Contractivity Failure). Let Ka,b be the complete bipartite graph with bipartition
A ⊔ B, |A| = a ≥ 1, |B| = b ≥ 1, and define the single-vertex Dirac-spike variational ratio on
side A for p ∈ (0, ∞) by
fa,p (a, b) :=

Varp (MKa,b 1{u1 } )
,
Varp (1{u1 } )

u1 ∈ A.

Then:
(a) Exact closed form. For all a, b ≥ 1 and all p ∈ (0, ∞),
fa,p (a, b) =


a
a+1

p

+ (a − 1)


b−1
(a + 1)(a + b)

p 1/p

.

(1)

(b) Exact p = 1 discriminant and side-flip phase transition. Letting ∆(a, b) :=
(a − 2)(b − 2) − 3, for all a, b ≥ 1 one has
fa,1 (a, b) = 1 +

∆(a, b)
,
(a + 1)(a + b)

fa,1 (a, b) − fb,1 (b, a) =

(b − a)∆(a, b)
,
(a + 1)(b + 1)(a + b)

(2)

where fb,1 (b, a) denotes the spike ratio on side B. In particular:
• ∆(a, b) = 0 occurs uniquely (up to symmetry) at K3,5 , where fa,1 (3, 5) = fb,1 (5, 3) = 1.
• If a < b, the optimal Dirac spike lies on the larger side B when ∆(a, b) < 0 (subcritical), ties at ∆(a, b) = 0, and flips to the smaller side A when ∆(a, b) > 0
(super-critical).
• Whenever ∆(a, b) > 0 (in particular, for every a, b ≥ 4 and for a = 3, b ≥ 6),
Ka,b is non-contractive (CKa,b > 1). On 8 vertices, CK4,4 ≥ 41/40 = 1.025 > 1,
while on 9 vertices CK3,6 ≥ 37/36 > 1. Moreover, lima→∞ limb→∞ fa,1 (a, b) = 2, so
supa,b CKa,b ≥ 2.
(c) Diameter-2 unbounded divergence for p ∈ (0, 1). For every p ∈ (0, 1) and every
m ≥ 2,
(m − 1)1+1/p
CKm,m ,p ≥ fm,p (m, m) >
−−−−→ ∞,
2m(m + 1) m→∞
yielding an elementary diameter-2 proof of supG CG,p = ∞ for all p ∈ (0, 1) (compare [4,
Theorem 4]).
(d) Sharp p = 2 transition for single-vertex spikes. For each p ∈ (0, 2) we have
supa,b≥1 fa,p (a, b) > 1 (for instance, f20,3/2 (20, 200) > 1.065 at p = 3/2). Conversely, for
every p ≥ 2 and all a, b ≥ 1, fa,p (a, b) < 1 with supa,b≥1 fa,p (a, b) = 1.
Theorem 1.2 (Exact-Q Farkas-Dual Polyhedral Certification on n ∈ {4, 5, 6}). Using exact-Q
Farkas-dual polyhedral linear programming certificates over full automorphism orbits:

3


(a) Every connected graph G on n = 4 vertices (6 isomorphism classes, 38 total representative
vertex orderings) satisfies CG = 3/4 (providing independent exact-Q Farkas certificates
and Lean 4.36.0 Boolean certificate checks for [4, Theorem 2]).
(b) Across all 21 connected isomorphism classes on n = 5 vertices (728 total representative
orderings, 43,380 Farkas infeasibility certificates, and 16,814 feasible sign-branch Farkas
upper-bound certificates), the exact sharp constants CG take precisely the five values


CG ∈

4 49 33 5 17
,
,
, ,
5 60 40 6 20


with exact isomorphism-class multiplicities (10, 1, 4, 1, 5), upgrading [4, Observation 3]
from computational evidence to a theorem.
(c) For the 6-vertex benchmark graphs K3,3 , K2,4 , and C6 , exact-Q Farkas-dual certificates
prove
11
9
5
CK3,3 = ,
CK2,4 = ,
CC6 = .
12
10
6
Corollary 1.3 (Dirac-Spike Attainment on Certified Classes). For every connected graph G on
n ∈ {3, 4, 5} vertices, as well as for G ∈ {K3,3 , K2,4 , C6 }, the exact sharp 1-variation constant
CG is attained by a single-vertex Dirac spike f = 1{v} for a suitable vertex v ∈ V (G).
Theorem 1.4 (Breakdown of Binary and Uniform-Ternary Alphabet Sufficiency at n = 7).
Single-vertex Dirac spikes, binary functions g ∈ {0, 1}V , and equally spaced ternary functions
g ∈ {0, 1, 2}V (together with their nonnegative affine images) fail in general to attain CG on
connected 7-vertex graphs:
(a) Let H1 be the 7-vertex, 8-edge connected graph on {0, . . . , 6} with edge set
E(H1 ) = {0, 2}, {0, 5}, {0, 6}, {1, 3}, {1, 4}, {1, 6}, {2, 5}, {3, 4} .


Then f1 = (0, 1, 0, 1, 2, 0, 0) ∈ {0, 1, 2}7 satisfies Var1 (MH1 f1 )/ Var1 (f1 ) = 17/21 ≈
0.809524, whereas every non-constant binary input g ∈ {0, 1}7 satisfies
Var1 (MH1 g)
45
17
≤
≈ 0.803571 <
≤ CH1 .
Var1 (g)
56
21
(b) Let H2 be the 7-vertex, 9-edge connected graph on {0, . . . , 6} with edge set
E(H2 ) = {0, 3}, {0, 4}, {0, 6}, {1, 3}, {1, 4}, {1, 6}, {2, 3}, {2, 5}, {3, 4} .


Then the non-equally-spaced three-valued input f2 = (1, 1, 0, 1, 1, 0, 3) ∈ {0, 1, 3}7 (whose
consecutive value gaps have ratio 1 : 2) satisfies Var1 (MH2 f2 )/ Var1 (f2 ) = 29/30 ≈
0.966667, whereas every non-constant equally spaced ternary input g ∈ {0, 1, 2}7 (and hence
every binary input and every Dirac spike, as well as every nonnegative affine image of
{0, 1, 2}7 ) satisfies
Var1 (MH2 g)
20
29
≤
≈ 0.952381 <
≤ CH2 .
Var1 (g)
21
30
Note that f2 itself takes three distinct values {0, 1, 3}, so part (b) rules out the equally spaced
alphabet {0, 1, 2}7 (modulo nonnegative affine transformations), not arbitrary three-valued
functions. Both parts are verified in exact-Q Python and via Lean 4.36.0 decide checks in
HLMaximal/CertsExact.lean.
4


Theorem 1.5 (Independent Proof for Star Graphs Sn , p ∈ (0, 1]). Let Sn = K1,n−1 be the star
graph on n ≥ 3 vertices. For every exponent p ∈ (0, 1] and every function f : V (Sn ) → R,
1
Varp (f ),
Varp (MSn f ) ≤ 1 −
n


(3)

so CSn ,p = 1 − 1/n, with equality for non-constant f if and only if f = ±(c + α1{v} ) for a unique
leaf v of Sn and constants c ≥ 0, α > 0.
Remark 1.6 (Priority Attribution and Scope Boundaries). Priority for the full range n ≥ 4,
p ∈ (0, 1) of Theorem 1.5 belongs to Liu–Lian–Wang [9, Theorem 1.3] (November 2026), and
priority for the full real-valued extremizer classification across all n ≥ 3 and p > 0 belongs to Lu–
Zhao [11, Theorems 4.2–4.3] (November 2026). Our Section 5 contributes a short, self-contained
independent proof reducing the harder regime c ≥ m via Karamata/Möbius/perspective convexity
directly to Lemma 7 of [4], together with a standalone pure-Init Lean 4.36.0 proof of the universal
integer p = 1 star inequality and four discrete algebraic core lemmas.
We also record three explicit open boundaries: (1) Conjecture 5 of [4] (CPn = 1 − 1/n) is
certified here by exact-Q Farkas duals for n ∈ {4, 5} and remains open in general for n ≥ 6; (2)
our 6-vertex Farkas certificates cover the three benchmarks K3,3 , K2,4 , C6 rather than all 112
connected 6-vertex isomorphism classes, so whether single-vertex Dirac spikes attain CG across
all 112 six-vertex graphs is not established by our archive; and (3) our binary exploration of all
853 connected 7-vertex graphs (Section 4) motivates Conjecture 4.1 (n = 8 as the minimal order
of a non-contractive graph), while exhaustive unrestricted certification on n = 7 remains open.

Proof of Theorem 1.1: Complete Bipartite Graphs Ka,b

2

Let G = Ka,b with bipartition A = {u1 , . . . , ua } and B = {v1 , . . . , vb } (a, b ≥ 1), and consider
the single-vertex Dirac spike f = 1{u1 } supported at u1 ∈ A. Every edge of Ka,b joins A and B,
and u1 has degree b, so Varp (f )p = b.

2.1

Exact Maximal Averages and Proof of Parts (a)–(c)

The closed balls of Ka,b have radius at most 2 (diameter 2 whenever max(a, b) ≥ 2, and diameter 1
for K1,1 ):
• At u1 ∈ A: B(u1 , 0) = {u1 } gives average 1, so MKa,b f (u1 ) = 1.
• At any vj ∈ B (b vertices): B(vj , 0) = {vj } gives 0; B(vj , 1) = {vj } ∪ A has size a + 1 and
1
1
1
1
contains u1 , giving average a+1
; B(vj , 2) = V gives a+b
≤ a+1
. Thus MKa,b f (vj ) = a+1
.
• At any ui ∈ A \ {u1 } (a − 1 vertices): B(ui , 0) = {ui } gives 0; B(ui , 1) = {ui } ∪ B does
1
1
not contain u1 and gives 0; B(ui , 2) = V gives a+b
. Thus MKa,b f (ui ) = a+b
.
1
a
There are b edges {u1 , vj } with jump 1 − a+1
= a+1
, and (a − 1)b edges {ui , vj } (i ≥ 2) with
1
1
b−1
jump a+1 − a+b = (a+1)(a+b) . Dividing Varp (MKa,b f )p by Varp (f )p = b yields

fa,p (a, b)p =


a
a+1

p

+ (a − 1)


b−1
(a + 1)(a + b)

p

,

proving part (a) for all a, b ≥ 1 and p ∈ (0, ∞).
For part (b) (p = 1), direct algebra gives
fa,1 (a, b) − 1 =

ab − 2a − 2b + 1
∆(a, b)
a(a + b) + (a − 1)(b − 1) − (a + 1)(a + b)
=
=
,
(a + 1)(a + b)
(a + 1)(a + b)
(a + 1)(a + b)
5


where ∆(a, b) := (a − 2)(b − 2) − 3. Since ∆(a, b) = ∆(b, a) is symmetric, subtracting the side-B
∆(a,b)
ratio fb,1 (b, a) = 1 + (b+1)(a+b)
yields
1
1
−
fa,1 (a, b) − fb,1 (b, a) = ∆(a, b)
a+1 b+1


1
(b − a)∆(a, b)
=
,
a+b
(a + 1)(b + 1)(a + b)

establishing (2). Since (a − 2)(b − 2) = 3 has the unique integer solution {a − 2, b − 2} = {1, 3}
among a, b ≥ 1, the exact contractivity threshold ∆ = 0 for single-vertex spikes occurs uniquely
at K3,5 (fa,1 (3, 5) = fb,1 (5, 3) = 1). For a < b, the sign of fa,1 (a, b) − fb,1 (b, a) coincides with
the sign of ∆(a, b): sub-critical graphs (∆ < 0, e.g. K2,3 with ∆ = −3, where fa,1 (2, 3) = 4/5 <
17/20 = fb,1 (3, 2)) favor the larger side, while super-critical graphs (∆ > 0, e.g. K3,6 with ∆ = 1,
where fa,1 (3, 6) = 37/36 > 64/63 = fb,1 (6, 3)) flip to the smaller side. In particular,
CK4,4 ≥ f4,1 (4, 4) =

41
= 1.025 > 1,
40

CK3,6 ≥ f3,1 (3, 6) =

37
> 1,
36

a→∞

and limb→∞ fa,1 (a, b) = 2a−1
a+1 −−−→ 2, giving supa,b CKa,b ≥ 2 on diameter-2 graphs.
For part (c), setting a = b = m ≥ 2 in (1) and retaining only the second term gives
fm,p (m, m) > (m − 1)1/p

m−1
(m − 1)1+1/p
=
.
2m(m + 1)
2m(m + 1)

For every p ∈ (0, 1), the exponent 1 + 1/p > 2 strictly exceeds the quadratic denominator
2m(m + 1), so fm,p (m, m) → ∞ as m → ∞. (In Lean 4, diameter2_unbounded_p_divergence
proves the corresponding integer growth inequality: for every integer k ≥ 2 and C ∈ Z≥0 ,
m = 4C + 5 satisfies C · 2m(m + 1) < (m − 1)k+1 .)

2.2

Proof of Part (d): Sharp p = 2 Transition for Single-Vertex Spikes

For any a, b ≥ 1 and p ∈ (0, ∞), taking b → ∞ in (1) gives the exact limiting profile
Lp (a) := lim fa,p (a, b)p =
b→∞

ap + a − 1
.
(a + 1)p

b−1
Because 0 ≤ a+b
< 1 is strictly increasing in b, we have fa,p (a, b)p ≤ Lp (a) for all finite a, b ≥ 1,
with equality when a = 1 (where f1,p (1, b)p = 2−p = Lp (1)) and strict inequality for every a ≥ 2.

• If p ≥ 2, then for every integer a ≥ 1,
(a + 1)p − ap =

Z a+1
a

pxp−1 dx > pap−1 ≥ 2a > a − 1.

Hence Lp (a) < 1 for every a ≥ 1, so fa,p (a, b) ≤ Lp (a)1/p < 1 for all a, b ≥ 1, while
a
= 1, proving supa,b fa,p (a, b) = 1 for all p ≥ 2.
lima→∞ fa,p (a, 1) = lima→∞ a+1
• If p ∈ (0, 2), then as a → ∞,
(a + 1)p − ap = pap−1 + O(ap−2 ) = o(a),
whereas a − 1 ∼ a. Thus ap + a − 1 > (a + 1)p , i.e., Lp (a) > 1, for all sufficiently large a,
and choosing b sufficiently large makes fa,p (a, b) > 1. For example, at p = 3/2, a = 20,
b = 200, direct evaluation gives
f20,3/2 (20, 200)3/2 =


20
21

3/2

+ 19


199
4620

3/2

≈ 1.0992805 > 1.0992,

whence f20,3/2 (20, 200) ≈ 1.0651375 > 1.065 > 1.
This completes the proof of Theorem 1.1.

□

Remark 2.1. Part (d) applies specifically to single-vertex Dirac spikes on Ka,b . By [4, Theorem 4], general graphs of higher diameter still have supG CG,p = ∞ for all p ≥ 2. Whether
multi-vertex functions on Ka,b can exceed 1 for p ≥ 2 remains open.
6


3

Proof of Theorem 1.2: Exact-Q Farkas-Dual Polyhedral Certification

3.1

Polyhedral Decomposition and Exact-Q Farkas Duality

Fix a connected graph G = (V, E) with V = {0, . . . , n − 1} and a rational target C ⋆ =
Cnum /Cden ∈ Q>0 . Replacing f by |f | preserves MG f = MG |f | and cannot increase Var1 (f )
(and if |f | were constant then Var1 (MG f ) = 0), so we may restrict to non-constant f : V → [0, ∞).
By shift invariance (MG (f + c) = MG f + c for c ≥ 0, leaving both Var1 (f ) and Var1 (MG f )
invariant), we may subtract minv f (v) and assume minv f (v) = 0.
The nonnegative cone is partitioned into n! descending ordering cones indexed by permutations
π = (π0 , . . . , πn−1 ) ∈ Sn :
Cπ := {f ∈ Rn : fπ0 ≥ fπ1 ≥ · · · ≥ fπn−1 = 0}.
Because MG commutes with graph automorphisms σ ∈ Aut(G), it suffices to certify one
representative permutation π per Aut(G)-orbit in Sn . For each representative π, drop the zero
coordinate fπn−1 = 0 and work in the (n−1)-dimensional coordinate vector x = (fπ0 , . . . , fπn−2 ) ∈
Rn−1 . On Cπ , Var1 (f ) = cvar (π) · x is an exact linear functional with integer coefficients.
Next, subdivide Cπ according to the maximizing ball radius rv ∈ {0, . . . , ecc(v)} at each
vertex v ∈ V . Two exact pruning rules are lossless on every connected graph with n ≥ 2:
1. At the global maximum vertex v = π0 , B(v, 0) = {v} attains maxw f (w), so rπ0 = 0 is
always optimal.
2. At the global minimum vertex v = πn−1 where fπn−1 = 0, the radius-0 average is 0, which
is ≤ every larger ball average, so rπn−1 ≥ 1 is always optimal.
For each admissible radius tuple r = (r0 , . . . , rn−1 ), let bv,r ∈ Qn−1 be the exact rational ballaverage row vector of BG (v, rv ) in x-coordinates. The cell Pπ,r ⊆ Cπ where MG f (v) = bv,r · x
for all v is the polyhedral cone
Pπ,r = x ∈ Rn−1 : Gi · x ≥ 0 for all i ∈ Iπ,r ,


where the rows Gi ∈ Qn−1 consist of the n−1 ordering inequalities (x0 −x1 ≥ 0, . . . , xn−3 −xn−2 ≥
0, xn−2 ≥ 0) together with all nonzero ball-dominance inequalities (bv,rv − bv,r′ ) · x ≥ 0 (r′ =
̸ rv ).
Every cell Pπ,r is certified by exact rational Farkas multipliers y ≥ 0 (whose cleared-integer
algebraic implications are proved in HLMaximal/FarkasSoundness.lean):
• Infeasibility certificate: If y ≥ 0 satisfies i yi Gi = −cvar (π), then for every x ∈ Pπ,r ,
P
0 ≤ i yi (Gi · x) = −cvar (π) · x, so Var1 (f ) = cvar (π) · x ≤ 0; by connectedness, Pπ,r
contains no non-constant function.
P

• Feasible cell certificate: For each edge e = {u, v} ∈ E, let de := bu,ru − bv,rv ∈ Qn−1 .
1. If de = 0, the edge contributes 0.
(e)

2. If y (e) ≥ 0 satisfies i yi Gi = σe de with σe ∈ {+1, −1}, then |de · x| = σe (de · x)
holds identically on Pπ,r (farkas_sign_sound).
P

3. Let Efree ⊆ E be the remaining edges of undetermined sign. For every sign vector
P
P
(σ) ≥ 0 satisσ ∈ {+1, −1}|Efree | , let objσ :=
e fixed σe de +
e∈Efree σe de . If y
(σ)

fies i yi Gi = C ⋆ cvar (π) − objσ , then objσ · x ≤ C ⋆ cvar (π) · x for all x ∈ Pπ,r
P
P
(farkas_upper_sound). Since e∈Efree |de · x| = maxσ∈{±1}|Efree | e∈Efree σe (de · x),
this certifies Var1 (MG f ) ≤ C ⋆ Var1 (f ) on all of Pπ,r (farkas_branch_abs_sound).
P

7


Floating-point LP solvers (SciPy HiGHS) are used solely as an untrusted oracle to locate candidate
dual bases, which are then solved in exact rational arithmetic via fractions.Fraction Gaussian
elimination. The standalone verifier verify_zero_float.py uses exact Fraction arithmetic
S
throughout and independently checks orbit completeness ( π Aut(G) · π = Sn ), radius-tuple
completeness, nonnegativity of every dual weight, exact rational linear-combination identities,
and witness attainment.

3.2

Complete Certified Tables for n = 4, n = 5, and n = 6 Benchmarks

Tables 1, 2, and 3 summarize the complete exact-Q Farkas-dual certificates establishing Theorem 1.2 and Corollary 1.3. In every case, the witness attaining CG is a single-vertex Dirac spike
1
f = deg(v)
1{v} (normalized to Var1 (f ) = 1).
Table 1: Exact-Q Farkas-dual certificates for all 6 connected 4-vertex graphs (Theorem 1.2(a);
Boolean certificate checks also kernel-verified in Lean 4.36.0 HLMaximal/CertsExact.lean).
Here m = |E|, | Aut | is the automorphism group order, Reps = 24/| Aut |, Inf is the number of
Farkas infeasibility cells, FBr is the number of feasible sign-branch upper-bound certificates, and
v ⋆ is an extremal Dirac-spike vertex.
ID (Name)

m

Degree seq.

| Aut |

Reps

Inf

FBr

CG (v ⋆ )

G4_0 (P4 )
G4_1 (C4 )
G4_2 (S4 )
G4_3 (Paw)
G4_4 (Diamond)
G4_5 (K4 )

3
4
3
4
5
6

(1, 1, 2, 2)
(2, 2, 2, 2)
(1, 1, 1, 3)
(1, 2, 2, 3)
(2, 2, 3, 3)
(3, 3, 3, 3)

2
8
6
2
4
24

12
3
4
12
6
1

260
34
23
75
21
0

100
24
28
80
36
4

3/4 (v ⋆ = 0, deg 1)
3/4 (v ⋆ = 0, deg 2)
3/4 (v ⋆ = 0, deg 1)
3/4 (v ⋆ = 0, deg 1)
3/4 (v ⋆ = 0, deg 2)
3/4 (v ⋆ = 0, deg 3)

Total (6 graphs)

–

–

–

38

413

272

all 3/4

4

Seven-Vertex Non-Binary Extremizers and Minimal NonContractivity

4.1

Proof of Theorem 1.4

In light of Corollary 1.3, it is natural to ask whether CG is always attained by a single-vertex
Dirac spike, a binary function g ∈ {0, 1}V , or an equally spaced ternary function g ∈ {0, 1, 2}V .
Theorem 1.4 proves unconditionally that all three alphabets fail at n = 7:
• Part (a) (Graph H1 ): The 7-vertex graph H1 consists of two triangles {0, 2, 5} and
{1, 3, 4} joined through a bridge vertex 6 adjacent to 0 and 1. For f1 = (0, 1, 0, 1, 2, 0, 0),
the edge differences give Var1 (f1 ) = 0 + 0 + 0 + 0 + 1 + 1 + 0 + 1 = 3. Computing the
closed balls of H1 yields the exact maximal vector
MH1 f1 =


4
4 4
4 4
, 1, , , 2, ,
,
7
7 3
7 7


whose edge variation is Var1 (MH1 f1 ) = 0 + 0 + 0 + 13 + 1 + 37 + 0 + 23 = 17
7 , giving
7
Var1 (MH1 f1 )/ Var1 (f1 ) = 17/21. Exhaustive exact evaluation over all 2 − 2 = 126 nonconstant binary vectors g ∈ {0, 1}7 (verified both in verify_zero_float.py and via H1_
all_binary_le_45_56 in Lean 4.36.0) proves Var1 (MH1 g)/ Var1 (g) ≤ 45/56 < 17/21 for
every non-constant binary input (a strict gap of 1/168).

8


Table 2: Exact-Q Farkas-dual certificates for all 21 connected 5-vertex graphs (Theorem 1.2(b),
upgrading [4, Observation 3]). Multiplicities: 4/5 (10 graphs), 49/60 (1 graph), 33/40 (4 graphs),
5/6 (1 graph), 17/20 (5 graphs). All 21 witness evaluations are also checked in Lean 4.36.0.
ID (Structure)

m

Degree seq.

| Aut |

Reps

Inf

FBr

CG (deg v ⋆ )

G5_0 (P5 )
G5_1 (C5 )
G5_2 (Fork tree)
G5_3 (Banner)
G5_4 (K2,3 )
G5_5 (S5 )
G5_6 (Tadpole T3,2 )
G5_7 (Bull)
G5_8 (House)
G5_9 (Cricket)
G5_10 (Butterfly)
G5_11 (Diamond+leaf, deg 2)
G5_12 (K5 \ (P3 ⊔ K2 ))
G5_13 (Dart)
G5_14 (Gem K1 ∨ P4 )
G5_15 (Wheel W5 )
G5_16 (K2,3 + e)
G5_17 (K4 +leaf)
G5_18 (K5 \ P3 )
G5_19 (K5 − e)
G5_20 (K5 )

4
5
4
5
6
4
5
5
6
5
6
6
7
6
7
8
7
7
8
9
10

(1, 1, 2, 2, 2)
(2, 2, 2, 2, 2)
(1, 1, 1, 2, 3)
(1, 2, 2, 2, 3)
(2, 2, 2, 3, 3)
(1, 1, 1, 1, 4)
(1, 2, 2, 2, 3)
(1, 1, 2, 3, 3)
(2, 2, 2, 3, 3)
(1, 1, 2, 2, 4)
(2, 2, 2, 2, 4)
(1, 2, 3, 3, 3)
(2, 3, 3, 3, 3)
(1, 2, 2, 3, 4)
(2, 2, 3, 3, 4)
(3, 3, 3, 3, 4)
(2, 2, 2, 4, 4)
(1, 3, 3, 3, 4)
(2, 3, 3, 4, 4)
(3, 3, 4, 4, 4)
(4, 4, 4, 4, 4)

2
10
2
2
12
24
2
2
2
4
8
2
4
2
2
8
12
6
4
12
120

60
12
60
60
10
5
60
60
60
30
15
60
30
60
60
15
10
20
30
10
1

11632
479
5307
4192
361
107
5230
3989
2246
651
329
3812
1037
1366
1391
330
134
359
367
61
0

1834
195
1746
1404
230
82
1828
1525
1211
496
247
1718
731
997
1055
327
146
408
477
149
8

4/5 (deg 1)
4/5 (deg 2)
4/5 (deg 1)
17/20 (deg 1)
17/20 (deg 2)
4/5 (deg 1)
4/5 (deg 1)
17/20 (deg 1)
33/40 (deg 2)
4/5 (deg 1)
4/5 (deg 2)
17/20 (deg 1)
17/20 (deg 2)
33/40 (deg 2)
33/40 (deg 2)
5/6 (deg 3)
4/5 (deg 2)
4/5 (deg 1)
49/60 (deg 3)
33/40 (deg 4)
4/5 (deg 4)

Total (21 graphs)

–

–

–

728

43380

16814

5 values

Table 3: Exact-Q Farkas-dual certificates for 6-vertex benchmark graphs (Theorem 1.2(c); all 3
witness evaluations are also checked in Lean 4.36.0).
Graph

m

Degree seq.

| Aut |

Reps

Inf

FBr

CG (deg v ⋆ )

K3,3
K2,4
C6

9
8
6

(3, 3, 3, 3, 3, 3)
(2, 2, 2, 2, 4, 4)
(2, 2, 2, 2, 2, 2)

72
48
12

10
15
60

1160
1623
42515

697
1042
4452

11/12 (deg 3)
9/10 (deg 2)
5/6 (deg 2)

• Part (b) (Graph H2 ): On H2 , the input f2 = (1, 1, 0, 1, 1, 0, 3) ∈ {0, 1, 3}7 (three distinct
values, consecutive gap ratio 1 : 2) has Var1 (f2 ) = 0 + 0 + 2 + 0 + 0 + 2 + 1 + 0 + 0 = 5.
Computing the exact closed-ball averages yields
MH2 f2 =


3 3
7
, , 1, 1, , 1, 3 ,
2 2
6


29/6
29
giving Var1 (MH2 f2 ) = 12 + 13 + 32 + 12 + 13 + 32 + 0 + 0 + 16 = 29
6 and ratio 5 = 30 . By nonnegative scale and shift invariance of Var1 (MH2 g)/ Var1 (g), any non-constant nonnegative
affine image of {0, 1, 2}7 yields the same ratio as a non-constant g ∈ {0, 1, 2}7 . Exhaustive
exact evaluation over all 37 − 3 = 2,184 non-constant vectors g ∈ {0, 1, 2}7 (verified both
in verify_zero_float.py and via H2_all_ternary_le_20_21 in Lean 4.36.0) proves
Var1 (MH2 g)/ Var1 (g) ≤ 20/21 < 29/30 (a strict gap of 1/70).
□

4.2

Computational Exploration of 7-Vertex Contractivity

Because Theorem 1.1(b) produces an 8-vertex non-contractive graph (K4,4 , CK4,4 ≥ 41/40 > 1)
and an 8-vertex graph with CK3,5 ≥ 1, a natural question is whether every connected graph on
n ≤ 7 vertices is contractive (CG < 1).
9


As an exploratory probe, scan7.cpp enumerates all 853 non-isomorphic connected undirected
graphs on n = 7 vertices and evaluates Var1 (MG f )/ Var1 (f ) exhaustively over all 126 nonconstant binary vectors f ∈ {0, 1}7 . Across all 853 graphs, the maximum binary ratio is strictly
below 1, namely 209/210 ≈ 0.99523810 < 1 (whereas K3,4 itself has fa,1 (3, 4) = 27/28 ≈ 0.9643
and fb,1 (4, 3) = 34/35 ≈ 0.9714). While Theorem 1.4 shows that binary scans do not certify
unrestricted upper bounds at n = 7, this evidence together with Theorem 1.1(b) motivates:
Conjecture 4.1 (Minimal Order of Non-Contractivity). Every connected undirected graph G
on n ≤ 7 vertices satisfies CG < 1. Consequently, n = 8 is the minimal order of a connected
finite graph with CG ≥ 1 (attained at K3,5 with CK3,5 ≥ 1, and strictly exceeded at K4,4 with
CK4,4 ≥ 41/40).

5

Independent Proof of Theorem 1.5 (Star Graphs Sn )

As noted in Remark 1.6, Theorem 1.5 was proved in November 2026 in [9, 11]. We present here
an independent, concise proof reducing the entire inequality directly to Lemma 7 of [4] and
elementary one-variable inequalities. Label V (Sn ) = {0, 1, . . . , n − 1} with center 0 and leaves
1, . . . , n − 1.

5.1

Reduction to Nonnegative Functions and Preliminaries

For any f : V (Sn ) → R, we have MSn f = MSn |f | and |f (i)| − |f (0)| ≤ |f (i) − f (0)| for
every leaf i, with equality if and only if f (0)f (i) ≥ 0. Hence Varp (|f |) ≤ Varp (f ). Moreover,
if f is non-constant and |f | were constant, then MSn f = MSn |f | would be constant, giving
Varp (MSn f ) = 0 < (1 − 1/n) Varp (f ), so f could not be an extremizer. It therefore suffices to
prove (3) for non-constant nonnegative functions f ≥ 0 and show that equality holds if and
only if f = c + α1{v} (c ≥ 0, α > 0, v ∈ {1, . . . , n − 1}): if f is any real-valued non-constant
extremizer, then |f | is non-constant and extremal, hence |f | = c + α1{v} , and the equality
condition f (0)f (i) ≥ 0 forces f = ±(c + α1{v} ) (when c = 0, f is supported at the single leaf v,
so f = ±α1{v} automatically). Conversely, for f = ±(c + α1{v} ) with c ≥ 0, α > 0, direct
evaluation gives Varp (f ) = α, MSn f (v) = c + α, and MSn f (0) = MSn f (j) = c + α/n for all
j ̸= v, so Varp (MSn f ) = (1 − 1/n)α = (1 − 1/n) Varp (f ).
Fix n ≥ 3, p ∈ (0, 1], and a non-constant nonnegative function f : V (Sn ) → [0, ∞). Write
n−1
X
1
m :=
ai .
c+
n
i=1

!

c := f (0) ≥ 0,

ai := f (i) ≥ 0 (1 ≤ i ≤ n − 1),

The closed balls of Sn yield
MSn f (0) = max(c, m),

ai + c
,m
MSn f (i) = max ai ,
2


(1 ≤ i ≤ n − 1).

Set θ := (1 − 1/n)p ∈ (0, 1) and q := θ−1 = (n/(n − 1))p > 1. Raising (3) to the p-th power, we
prove
n−1
X

|MSn f (i) − MSn f (0)| ≤ θ
p

i=1

n−1
X

|ai − c|p ,

(4)

i=1

with equality if and only if av > c for a unique leaf v and aj = c for all j ̸= v. Note the
elementary integral bound
n − (n − 1) =
p

p

Z n
n−1

pxp−1 dx ≤

p
,
(n − 1)1−p

q−1=

np − (n − 1)p
p
≤
,
(n − 1)p
n−1

(5)

strict for p ∈ (0, 1). We recall Lemma 7 of [4] (strict for n ≥ 3) with its short proof for
self-containment.
10


Lemma 5.1 (González-Riquelme–Kovač–Madrid [4, Lemma 7]). For every integer n ≥ 3 and
every p ∈ (0, 1),
1/(1−p)
(n − 2) np − (n − 1)p
+ 1 < (n − 1)p/(1−p) ,
(6)
equivalently (n − 2)(q − 1)1/(1−p) + (n − 1)−p/(1−p) < 1.
Proof. By (5), it suffices to show Fp (n) > 0 where Fp (x) := (x−1)1/(1−p) −p1/(1−p) (x−2)−(x−1)
on [2, ∞). We have Fp (2) = 0, and for every x > 2,
Fp′ (x) =

1
p
(x − 1)p/(1−p) − p1/(1−p) − 1 >
− p1/(1−p) > 0,
1−p
1−p

since p/(1 − p) > p1/(1−p) ⇐⇒ −(1 − p) log(1 − p) − p log p > 0 (the positive Shannon entropy
of Bernoulli(p)). Thus Fp (n) > Fp (2) = 0 for all n ≥ 3.

5.2

Case 1: c < m

Set u := m − c > 0. Then MSn f (0) = m. Partition the leaves into I+ := {i : ai > m} (size
k := |I+ | ∈ {1, . . . , n − 1}) and I− := {j : aj ≤ m}. For i ∈ I+ , xi := ai − m > 0 gives
|MSn f (i) − m| = xi and |ai − c| = xi + u; for j ∈ I− , MSn f (j) = m gives 0. Thus (4) becomes




xpi ≤ θ 
(xi + u)p +
|aj − c|p  .
i∈I+
i∈I+
j∈I−
X

Setting S :=

X

(7)

X

i∈I+ xi > 0, the mean identity gives

P

S =u+

X

(m − aj ) = u +

j∈I−

X

u + (c − aj ) ≤ (n − k)u +


j∈I−

X

|aj − c|.

j∈I−

With Z := max 0, S − (n − k)u , subadditivity of z 7→ z p yields j∈I− |aj − c|p ≥ Z p . Because
ψ(x) := xp −θ(x+u)p is concave on (0, ∞) (affine for p = 1; ψ ′′ (x) = p(p−1)(xp−2 −θ(x+u)p−2 ) <
P
0 for p < 1), Jensen’s inequality gives I+ ψ(xi ) ≤ kψ(S/k). With t := S/(ku) > 0, it suffices
to prove

p 
ktp ≤ θ k(t + 1)p + max 0, kt − (n − k) .
(8)


P

t
1
• If t ≤ (n − k)/k: t+1
≤ n−k
n ≤ 1 − n , proving (8). Equality in (7) holds iff k = 1, t = n − 1,
P
and I− |aj − c|p = 0, i.e., aj = c for all j ̸= v and av = c + nu > c.

• If t > (n − k)/k: set s := 1/t ∈ (0, k/(n − k)). Dividing by ktp , we require


p 

Φ(s) := θ (1 + s)p + k −1 k − (n − k)s

> 1.

Here Φ is concave on [0, s1 ] (s1 = k/(n − k)), with Φ(s1 ) = θ(n/(n − k))p ≥ 1 and
Φ(0) = θ 1 + k p−1 ≥ θ 1 + (n − 1)p−1 =


(n − 1)p + (n − 1)2p−1
> 1,
np

because np − (n − 1)p ≤ p(n − 1)p−1 ≤ (n − 1)p−1 < 2p (n − 1)p−1 ≤ (n − 1)2p−1 for all
n ≥ 3, p ∈ (0, 1]. Concavity gives Φ(s) > 1 strictly on (0, s1 ).

5.3

Case 2: c ≥ m

We prove strict inequality in (4). Set u := c − m ≥ 0, so MSn f (0) = c.

11


Subcase 2.0: u = 0 (c = m, non-constant)
Let I+ = {i : ai > c} (k = |I+ | ∈ {1, . . . , n − 2}) and I− = {j : aj < c}, with xi := ai − c > 0,
P
P
yj := c − aj > 0, and S := I+ xi = I− yj > 0. Leaves in I− satisfy MSn f (j) = c. Jensen on
I+ and subadditivity on I− give
Varp (MSn f )p
k 1−p
(n − 2)1−p
≤
≤
< θ,
Varp (f )p
k 1−p + 1
(n − 2)1−p + 1
p
≤ n−2
because (n − 2)1−p (q − 1) ≤ (n − 2)1−p n−1
n−1 < 1 by (5).

Subcase 2.1: u > 0
Normalize u = c − m = 1. Partition leaves into I+ := {i : ai > c}, J1 := {j : c − 2 ≤ aj ≤ c},
J2 := {j : aj < c − 2} of sizes k, ℓ1 , ℓ2 (k + ℓ1 + ℓ2 = n − 1). Let xi := ai − c > 0, yj := c − aj ≥ 0,
P
P
P
X := I+ xi , Y1 := J1 yj ∈ [0, 2ℓ1 ], Y2 := J2 yj ≥ 2ℓ2 , so Y1 +Y2 = X +n. Since |MSn f (i)−c|
equals xi on I+ , yj /2 on J1 , and 1 on J2 , strict inequality in (4) reads
(1 − θ)

X

xpi + ℓ2 < (θ − 2−p )

i∈I+

X p

X p

j∈J1

j∈J2

yj + θ

(9)

yj ,

where θ − 2−p = (1 − 1/n)p − 2−p > 0.
First treat the empty-positive case k = 0 (so I+ = ∅, X = 0, Y1 + Y2 = n): on J1 ,
P
p
p−1 Y ; on J , each y > 2 gives y p > 2p . If ℓ = 0, the right-hand side of (9) is
2
j
2
1
J1 y j ≥ 2
j
at least (θ − 2−p )2p−1 n > 0 = LHS. If ℓ2 ≥ 1, the right-hand side is strictly greater than
θℓ2 2p = ℓ2 (2 − 2/n)p > ℓ2 = LHS since n ≥ 3.
P
Assume now k ≥ 1 (so X > 0 and 1 ≤ k ≤ n − 2). Applying Jensen on I+ ( xpi ≤ k 1−p X p ),
P
P
concavity on [0, 2] for J1 ( yjp ≥ 2p−1 Y1 ), and Karamata on yj ≥ 2 for J2 ( yjp ≥ (Y2 − 2(ℓ2 −
1))p + (ℓ2 − 1)2p when ℓ2 ≥ 1), we split into two sub-regimes.
Subcase 2A (ℓ2 = 0, or boundary Y2 = 2ℓ2 of Subcase 2B). In both cases 2k + X ≤ n − 2
(forcing n ≥ 4 since k ≥ 1), and when ℓ2 ≥ 1, Y2 = 2ℓ2 , −2ℓ2 (θ − 2−p )2p−1 + θℓ2 2p = ℓ2 cancels
ℓ2 identically. Writing k = αn, X = βn (2α + β < 1) and cancelling 2p−1 n reduces (9) to
1−p β p
1−p β p
(1 − θ) (1−β)
< θ − 2−p . The Möbius map w = (1 − β)/(1 + β) ∈ (0, 1) yields (1−β)
=
1+β
1+β
−p
1−p
p
−p
p
p
p
p/2
2 w (1 − w) ≤ 2 , while AM–GM for n ≥ 4 gives 2 θ + θ ≥ (3/2) + (3/4) ≥ 2(9/8) > 2,
i.e., θ − 2−p > 2−p (1 − θ).
Subcase 2B (ℓ2 ≥ 1). The lower bound g(Y1 ) := (θ − 2−p )2p−1 Y1 + θ((X + n − Y1 − 2(ℓ2 −
1))p + (ℓ2 − 1)2p ) is concave in Y1 ∈ [0, min(2ℓ1 , X + n − 2ℓ2 )]. The endpoint Y1 = X + n − 2ℓ2
(Y2 = 2ℓ2 ) is Subcase 2A. Both remaining endpoints Y1 = 0 (set L := ℓ2 ) and Y1 = 2ℓ1 (set
L := ℓ1 + ℓ2 , using θ(ℓ2 − 1)2p − ℓ2 = (ℓ2 − 1)(θ2p − 1) − 1) collapse to the single master inequality
for L ∈ {1, . . . , n − 1 − k} (so L ≤ n − 2) and X ≥ max(0, 2L − n):
p

(1 − θ)k 1−p X p + 1 < (L − 1)(θ2p − 1) + θ X + n − 2(L − 1) .

(10)

If p = 1, (10) becomes n1 X + 1 < (1 − n1 )X + n − L, true since n − L ≥ 2 > 1. Assume now
p ∈ (0, 1). Multiplying by q = θ−1 and setting BL := qL − (L − 1)2p and βL := n − 2(L − 1), we
need
(q − 1)k 1−p X p + BL < (X + βL )p .
(11)
Regime (i): βL = n − 2(L − 1) ≥ 1 (1 ≤ L ≤ Lmax := min(n − 2, ⌊(n + 1)/2⌋)). If BL ≤ 0,
then (q − 1)k 1−p X p + BL ≤ (q − 1)(n − 2)1−p X p ≤ X p < (X + βL )p (since βL ≥ 1 and

12


(q − 1)(n − 2)1−p < 1). If BL > 0, Hölder’s inequality with exponents 1/p, 1/(1 − p) gives
(q − 1)k

1−p

X +

BL
βLp

≤ k(q − 1)1/(1−p) +

BL
βLp

X + BL = (q − 1)k
p

1−p 

p



!

βLp

!1/(1−p) 1−p


(X + βL )p .

Replacing k ≤ n − 1 − L, it suffices that φ(L) < 1 on {L ∈ [1, Lmax ] : BL > 0}, where
φ(L) := (n − 1 − L)(q − 1)

1/(1−p)

BL
+
βLp

!1/(1−p)

= (n − 1 − L)(q − 1)1/(1−p) + βL


BL
βL

1/(1−p)

.

With α := 1/(1 − p) > 1, h(L) := BLα βL1−α satisfies h′′ (L) = α(α − 1)BLα−2 βL−1−α (BL′ βL −
BL βL′ )2 ≥ 0, so φ is convex. At L = 1, φ(1) = (n − 2)(q − 1)1/(1−p) + (n − 1)−p/(1−p) < 1 by
Lemma 5.1. At the right endpoint (if BLmax > 0 and n ≥ 4; if BL∗ = 0, φ(L∗ ) < φ(1) < 1):
m
m
2
p . Since
• Even n = 2m ≥ 4 (Lmax = m, βm = 2): B2m
p = 1 − m 1 − ( 2m−1 )
2m−1 ≤ 3
and (2/3)p ≤ 1 − 13 p by convexity in p, 0 < Bm /2p ≤ 1 − 32 p < 1, whence φ(m) <
p
(m − 1) 2m−1
+ 1 − 32 p < 1 − 16 p < 1.


• Odd n = 2m + 1 ≥ 5 (Lmax = m + 1, βm+1 = 1): by the mean value theorem on x 7→ xp
n
over [ n−1
, 2],
n−2
3
2p − q ≥ p · 2p−1
> p
(n ≥ 5).
(12)
n−1
8
p
− 3m
Thus 0 < Bm+1 = 1 + (q − 1) − m(2p − q) < 1 + 2m
8 p < 1 for m ≥ 2, whence
p
p
3m
1
3m
φ(m + 1) < (m − 1) 2m + 1 + 2m − 8 p = 1 + ( 2 − 8 )p < 1.
Regime (ii): 2(L − 1) ≥ n. Let d := 2(L − 1) − n ≥ 0. Since L ≤ n − 2, we have n ≥ 6,
k ≤ n − 1 − L ≤ L − 3 < L, and d ≤ L − 4 < L. Writing X = Z + d (Z ≥ 2), subadditivity
(Z + d)p ≤ Z p + dp and monotonicity in Z ≥ 2 (since 1 − (q − 1)k 1−p > 0) reduce (11) to
p
> 0, this follows from
(q − 1)k 1−p (2p + dp ) < L(2p − q) at Z = 2. By (5) and (12), cancelling n−1
k 1−p (2p + dp ) < L1−p 2p + L1−p Lp < L(2p + 1) < 4L · 2p−1 ≤ (n − 2)L · 2p−1 ,
since n ≥ 6. This completes the proof of Theorem 1.5.

6

□

Exact Verification Stack and Lean 4.36.0 Formalization Scope

The computational certificates and formalized algebraic components are archived in the MIT
companion repository across three layers, with explicit disclosure of what each layer proves and
which semantic bridges remain in the paper:
1. Zero-float exact Python verifier (verify_zero_float.py): Uses exact fractions.
Fraction arithmetic throughout and runs a syntactic AST self-check AST_AUDIT =
(0, 0, 0) verifying zero float literals, zero float() calls, and zero floating-point/numerical
library imports. It independently checks:
• 340 exact rational checks for Theorem 1.1 across 1 ≤ a ≤ 9, a ≤ b ≤ 11, plus explicit
landmark assertions for K2,3 , K3,3 , K3,5 , K4,4 , and K3,6 ;
• All 30 archived exact-Q Farkas-dual polyhedral LP certificates (6 on n = 4, 21 on n =
5, and K3,3 , K2,4 , C6 on n = 6) from certificates/exact_farkas_certificates.
json.gz (1.12 MB): exact BFS ball reconstruction, orbit coverage of Sn , admissible
radius-tuple coverage, nonnegativity of all Farkas multipliers, exact rational linearcombination identities, and witness attainment;
13


• Theorem 1.4 on H1 (17/21 > 45/56 over all 126 non-constant binary vectors) and H2
(29/30 > 20/21 over all 2,184 non-constant {0, 1, 2}7 vectors);
• 1,135 exact rational checks of finite star configurations and discrete algebraic cores
from Section 5.
2. Adversarial test suite (tests/test_verify.py): Eleven pytest -W error tests covering all verification routines plus negative controls confirming rejection of altered C ⋆ ,
negative Farkas weights, dropped cells, perturbed weights, dropped permutation orbits,
dropped sign branches, and star center spikes.
3. Standalone Init-only Lean 4.36.0 formalization (lean/HLMaximal/): Built with zero
Mathlib dependencies and -DwarningAsError=true (14/14 Lake jobs, 0 warnings). The
axiom audit HLMaximal/AuditAxioms.lean checks 35 audited declarations and confirms
zero sorryAx, zero Classical.choice, and zero Lean.ofReduceBool / native_decide
(every audited declaration depends only on a subset of {propext, Quot.sound}, with the
11 witness/Farkas/counterexample certificate declarations depending solely on [propext]
and four concrete arithmetic declarations depending on no axioms). Its exact mechanized
scope is:
• BipartiteTheorem.lean: closed-form rational arithmetic identities for the explicitly
assigned p = 1 single-vertex spike maximal values (bipartite_spike_variation_exact,
bipartite_spike_minus_one, bipartite_side_flip_identity, bipartite_exceeds_
one_of_ge_four), five concrete rational landmarks, and the existential integer growth
inequality diameter2_unbounded_p_divergence (k ≥ 2). The general real-p graph operator
and part (d) are proved analytically in Section 2.
• FarkasSoundness.lean: universal cleared-integer Farkas soundness implications (dotZ_
sparseCombZ_nonneg, farkas_infeas_sound, farkas_sign_sound, farkas_upper_sound,
farkas_branch_abs_sound).
• CertsExact.lean: kernel-verified decide checks of Boolean predicates over explicit
integer-scaled BFS ball tables: all 30 exact witness evaluations (all_30_witnesses_
verified), all 6 complete 4-vertex Farkas-dual certificate checks (farkas_n4_G4_0_
verified–farkas_n4_G4_5_verified), and Theorem 1.4’s witness evaluations and
exhaustive alphabet bounds (H1_nonbinary_witness_17_21, H1_all_binary_le_45_56,
H2_nonternary_witness_29_30, H2_all_ternary_le_20_21, H1_gap_strict, H2_gap_
strict). The end-to-end semantic bridge connecting the Boolean checkers and ball tables to
the real-valued graph operator on RV is given in Section 3; the 5- and 6-vertex Farkas
upper-bound archives (60,194 and 51,489 dual systems) are verified in
verify_zero_float.py.
• StarTheorem.lean: star_var1_sharp_universal proves the universal p = 1 star inequality
on integer vectors using scaled maxima of signed averages (connecting to real-valued inputs
via Section 5’s absolute-value reduction, rational scaling, and continuity), together with
concrete attainment on S3 , S5 and four discrete algebraic cores (subcase1a_amgm_core,
subcase1b_l2_cancellation, subcase1b_odd_endpoint_core, subcase1b_case2_
bounds). The real-analytic steps for p ∈ (0, 1) and the equality classification are proved
analytically in Section 5.

References
[1] J. M. Aldaz and J. Pérez Lázaro. Functions of bounded variation, the derivative of the one
dimensional maximal function, and applications to inequalities. Trans. Amer. Math. Soc.,
359(5):2443–2461, 2007.
[2] Jonathan Bober, Emanuel Carneiro, Kevin Hughes, and Lillian B. Pierce. On a discrete
version of Tanaka’s theorem for maximal functions. Proc. Amer. Math. Soc., 140(5):1669–
1680, 2012.
14


[3] Emanuel Carneiro. Regularity of maximal operators: recent progress and some open
problems. In New Trends in Applied Harmonic Analysis, Volume 2, pages 69–92. Birkhäuser,
2019.
[4] Cristian González-Riquelme, Vjekoslav Kovač, and José Madrid. Sharp variational inequalities for the Hardy–Littlewood maximal operator on finite undirected graphs, 2026.
arXiv:2603.12462.
[5] Cristian González-Riquelme and José Madrid. Sharp inequalities for maximal operators on
finite graphs. J. Geom. Anal., 31(10):9708–9744, 2021.
[6] Cristian González-Riquelme and José Madrid. Sharp inequalities for maximal operators on
finite graphs, II. J. Math. Anal. Appl., 506(2):125647, 2022.
[7] Juha Kinnunen. The Hardy–Littlewood maximal function of a Sobolev function. Israel J.
Math., 100:117–124, 1997.
[8] Ondřej Kurka. On the variation of the Hardy–Littlewood maximal function. Ann. Acad.
Sci. Fenn. Math., 40(1):109–133, 2015.
[9] Feng Liu, Yongzhi Lian, and Yanzhen Wang. Sharp Lp and variation inequalities for
maximal operators on finite connected graphs, 2026. arXiv:2611.15377 (November 2026).
[10] Feng Liu and Qingying Xue. On the variation of the Hardy–Littlewood maximal functions
on finite graphs. Collect. Math., 72(2):333–349, 2021.
[11] Shengzhe Lu and Fayou Zhao. Variational estimates for the Hardy–Littlewood maximal
operator on finite graphs, 2026. arXiv:2611.24180 (November 2026).
[12] Javier Soria and Pedro Tradacete. Best constants for the Hardy–Littlewood maximal
operator on finite graphs. J. Math. Anal. Appl., 436(2):661–682, 2016.
[13] Hitoshi Tanaka. A remark on the derivative of the one-dimensional Hardy–Littlewood
maximal function. Bull. Austral. Math. Soc., 65(2):253–258, 2002.
[14] Faruk Temur. On regularity of the discrete Hardy–Littlewood maximal function, 2013.
arXiv:1303.3993.

15
