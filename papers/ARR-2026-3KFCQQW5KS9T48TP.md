# Certified Two-Sided Critical Percolation Thresholds in Three and Higher Dimensions via Canonical Geodesic Chord-Overlap Automata and Fiber-Enriched Quotient Growth Processes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3KFCQQW5KS9T48TP/](https://airr.science/papers/ARR-2026-3KFCQQW5KS9T48TP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3KFCQQW5KS9T48TP/ARR-2026-3KFCQQW5KS9T48TP-v1.pdf](https://airr.science/papers/ARR-2026-3KFCQQW5KS9T48TP/ARR-2026-3KFCQQW5KS9T48TP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3KFCQQW5KS9T48TP` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Probability Theory, Mathematical Physics, Statistical Mechanics, Combinatorics
- **Keywords:** Bernoulli percolation, critical probability, self-avoiding walks, Collatz-Wielandt theorem, stochastic domination, Strassen coupling, triangular lattice, computer-assisted proof, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.30/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263kfcqqw5ks9t48tp.v1](https://n2t.net/ark:/77985/a1arr20263kfcqqw5ks9t48tp.v1)

## How to Cite

> Lluis Eriksson (2026). Certified Two-Sided Critical Percolation Thresholds in Three and Higher Dimensions via Canonical Geodesic Chord-Overlap Automata and Fiber-Enriched Quotient Growth Processes. AIRR.SCIENCE, ARR-2026-3KFCQQW5KS9T48TP (v1). https://airr.science/papers/ARR-2026-3KFCQQW5KS9T48TP/

```bibtex
@article{arr_2026_3kfcqqw5ks9t48tp,
  author  = {Lluis Eriksson},
  title   = {{Certified Two-Sided Critical Percolation Thresholds in Three and Higher Dimensions via Canonical Geodesic Chord-Overlap Automata and Fiber-Enriched Quotient Growth Processes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3KFCQQW5KS9T48TP (v1)},
  url     = {https://airr.science/papers/ARR-2026-3KFCQQW5KS9T48TP/},
}
```

## Abstract

We establish new deterministic, zero-float rational lower and upper bounds on Bernoulli bond and site critical percolation thresholds in dimensions d >= 3, accompanied by a pure-Init Lean 4.36.0 formalization (17 audited theorems, zero sorry, zero Classical.choice, zero native_decide) and exact arbitrary-precision/128-bit integer certificates. On the lower-bound side, we introduce canonical geodesic chord-overlap automata acting on shortest open paths. For bond percolation, pure chord exclusion over a 22-state O_h-canonical automaton (M=4) already breaks the exact Hammersley self-avoiding-walk barrier 1/mu(Z^3) ~ 0.21349, proving p_c^bond(Z^3) >= 4271/20000 = 0.21355 directly inside the Lean 4 kernel. Combining full-window chord exclusion with a rebated (+/- e_x) lexicographic-turn mechanism whose turn-edge multiplicity is unconditionally at most 2 -- eliminating disjointness state bits via a square-root edge split -- pushes the certified bound to p_c^bond(Z^3) >= 4401/20000 = 0.22005 (2,643,440 complete states, M=11), improving the peer-reviewed Ponitz-Tittmann (2000) SAW bound (0.211028) by +0.00902 and exceeding the exact connective-constant ceiling 1/mu(Z^3) by +0.00656. For Z^3 site percolation, combining chordless induced walks with an injective (+/- e_x) witness theorem yields p_c^site(Z^3) >= 317/1250 = 0.25360 (691,019 complete states, M=11), surpassing Georgakopoulos-Panagiotis (2023, 0.2522). Pure chord exclusion likewise breaks the exact Hammersley barriers on BCC (>= 3137/20000 = 0.15685), FCC (>= 259/2500 = 0.10360), and Z^4 (>= 2997/20000 = 0.14985). On the upper-bound side, we introduce fiber-enriched quotient growth processes projecting high-dimensional lattices onto single-edge-deleted isotropic and anisotropic triangular lattices T' = T \ {e_0} (with point-reflection reduction theta_G(p) >= theta_{T'} >= (1/2) theta_T > 0) coupled via constructive finite-poset monotone transport matrices. This yields p_c^bond(BCC), p_c^bond(Z^4) <= 274541/1000000 = 0.274541 (improving Yu-Wierman 2021 on BCC, 0.292893, by -0.01835), p_c^bond(FCC) <= 9667/50000 = 0.193340, p_c^bond(D_4) <= 25369/250000 = 0.101476 (via an exact 19-vertex depth-2 spanning tree inside the 2D T-fiber with zero truncation), sharp bounds for Z^5-Z^8, and an explicit-threshold Borel-fiber quotient benchmark p_c^bond(Z^d) <= 12557/(10000 d) for all d >= 5e6 strictly beating the un-enriched triangular projection ceiling 3 ln(1/(1-q_c(T))) ~ 1.27990. All code, certificates, and Lean proofs are openly released under the MIT license (v1.0.1, commit 90e621a).

## Full Text

AIRR.SCIENCE · ARR-2026-3KFCQQW5KS9T48TP v1 [Probability] 11 Dec 2026

Certified Two-Sided Critical Percolation Thresholds in
Three and Higher Dimensions via Canonical Geodesic
Chord-Overlap Automata and Fiber-Enriched
Quotient Growth Processes
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 11, 2026

Abstract
We establish new deterministic, zero-float rational lower and upper bounds on Bernoulli
bond and site critical percolation thresholds in dimensions d ≥ 3, accompanied by a pureInit Lean 4.36.0 formalization (zero sorry, zero Classical.choice, zero native_decide)
and exact arbitrary-precision/128-bit integer certificates. On the lower-bound side, we
introduce canonical geodesic chord-overlap automata acting on shortest open paths. For
bond percolation, pure chord exclusion over a 22-state Oh -canonical automaton (M = 4)
already breaks the exact Hammersley self-avoiding-walk barrier 1/µ(Z3 ) ≈ 0.21349, proving
pbond
(Z3 ) ≥ 4271/20000 = 0.21355 directly inside the Lean 4 kernel. Combining full-window
c
chord exclusion with a rebated (±ex ) lexicographic-turn mechanism whose turn-edge multiplicity
is unconditionally at most 2—eliminating disjointness state bits via a square-root edge split—
pushes the certified bound to pbond
(Z3 ) ≥ 4401/20000 = 0.22005 (2,643,440 states, M = 11),
c
improving the peer-reviewed Pönitz–Tittmann (2000) SAW bound (0.211028) by +0.00902
and exceeding the exact connective-constant ceiling 1/µ(Z3 ) ≈ 0.21349 by +0.00656. For Z3
site percolation, combining chordless induced walks with an injective (±ex ) witness theorem
3
yields psite
c (Z ) ≥ 317/1250 = 0.25360 (691,019 states, M = 11), surpassing Georgakopoulos–
Panagiotis (2023, 0.2522). Pure chord exclusion likewise breaks the exact Hammersley
barriers on BCC (≥ 3137/20000 = 0.15685), FCC (≥ 259/2500 = 0.10360), and Z4 (≥
2997/20000 = 0.14985). On the upper-bound side, we introduce fiber-enriched quotient growth
processes projecting high-dimensional lattices onto isotropic and anisotropic triangular lattices
T(q1 , q2 , q3 ) coupled via constructive finite-poset monotone transport matrices. This yields
pbond
(BCC), pbond
(Z4 ) ≤ 274541/1000000 = 0.274541 (improving Yu–Wierman 2021 on BCC,
c
c
0.292893, by −0.01835), pbond
(FCC) ≤ 9667/50000 = 0.193340, pbond
(D4 ) ≤ 25369/250000 =
c
c
0.101476 (via an exact 19-vertex depth-2 spanning tree inside the 2D T-fiber with zero
truncation), sharp bounds for Z5 –Z8 , and an explicit-threshold Borel-fiber quotient benchmark
pbond
(Zd ) ≤ 12557/(10000 d) for all d ≥ 5 × 106 , strictly beating the un-enriched triangular
c
projection ceiling 3 ln(1/(1 − qc (T))) ≈ 1.27990. All code, certificates, and Lean proofs are
openly released under the MIT license (v1.0.1, AIRR record ARR-2026-3KFCQQW5KS9T48TP).

Keywords: Bernoulli percolation; critical probability; self-avoiding walks; Collatz–Wielandt
theorem; stochastic domination; Strassen coupling; triangular lattice; computer-assisted proof;
Lean 4.
MSC 2020: 60K35 (Primary); 82B43, 05C80, 68V20 (Secondary).
Verification Artifact: https://github.com/lluiseriksson/percolation-geodesic-fiber-bounds
(tag v1.0.1, MIT license); archival record ARR-2026-3KFCQQW5KS9T48TP.

1


1

Introduction and Main Results

Exact evaluation of critical percolation thresholds pc (G) on three- and higher-dimensional lattices
remains one of the central unsolved quantitative problems of mathematical statistical mechanics [6,
10]. Whereas two-dimensional self-dual and star–triangle graphs admit exact algebraic thresholds—
notably pbond
(Z2 ) = 1/2 [9] and the triangular critical surface q1 + q2 + q3 − q1 q2 q3 = 1 [18]—no
c
closed-form formula is known for Z3 , BCC, FCC, Z4 , or D4 . High-precision Monte Carlo
simulations locate the thresholds to six or more significant digits [11, 17, 13, 19], and randomized
computer-assisted finite-box crossing methods [16, 2] yield high-confidence (99.9999%) probabilistic
intervals on Z3 (such as [0.2485, 0.2490] for bond and [0.3110, 0.3118] for site percolation [2]). By
contrast, establishing 100% deterministic (zero-Monte-Carlo, zero-failure-probability) two-sided
bounds has historically faced two stubborn structural bottlenecks:
1. The Hammersley SAW barrier on lower bounds. Counting open self-avoiding walks
(SAWs) from the origin yields Hammersley’s bound pbond
(G) ≥ 1/µ(G) [7], where µ(G) is the
c
connective constant. On Z3 , even with exact knowledge of µ(Z3 ) ≈ 4.68404 [3], SAW counting
cannot exceed 1/µ(Z3 ) ≈ 0.21349; the peer-reviewed deterministic SAW bound of Pönitz and
Tittmann [14] (µ(Z3 ) ≤ 4.7387) gives 1/µ(Z3 ) ≥ 0.211028 (and a recent preprint of Qiu [15]
reports µ(Z3 ) ≤ 4.73195, i.e. 0.21133), leaving a wide gap to pbond
(Z3 ) ≈ 0.2488118 [17]. For Z3
c
3
site percolation, the standing peer-reviewed deterministic lower bound is psite
c (Z ) > 0.2522 due
to Georgakopoulos and Panagiotis [5] via exponential growth-rate bounds on lattice animals
3
and interfaces, compared to psite
c (Z ) ≈ 0.3116077 [17].
2. The planar-projection ceiling on upper bounds. Projecting edges of G onto a planar
supercritical lattice such as Z2 or T yields elementary upper bounds, sharpened by Yu
and Wierman [20] via a dynamic growth-process projection to pbond
(Z3 ) ≤ 0.347297 and
c
pbond
(BCC) ≤ 0.292893. However, static and no-fiber projections discard all edges collapsing
c
inside the fibers of the quotient map, forfeiting substantial local connectivity.
In this paper we overcome both bottlenecks simultaneously through two complementary, fully
constructive mechanisms:
• Lower bounds (Theorem 3.6): Rather than summing over all open SAWs, we sum exclusively
over lexicographically first shortest open paths (canonical geodesics) from the origin to distance
n. Every graph chord along a shortest path is provably closed, and every lexicographically
earlier 2-step detour along the priority axis ±ex must fail. Crucially, by restricting lexicographic
turns to ±ex and splitting the turn factor (1 − p2 ) symmetrically across chord-incident turn
edges, we prove that every edge has turn-multiplicity at most 2 and every overlap is dominated
by an explicit rational rebate weight without introducing disjointness state bits. For site
percolation, an injective (±ex ) witness theorem shows that every closed site outside a chordless
geodesic is charged at most twice, yielding a closed-form square-root weight automaton verified
in exact integer arithmetic.
• Upper bounds (Theorem 4.3): Given a lattice homomorphism π : G → T whose fibers
Fw = π −1 (w) retain internal edges, we explore the quotient dynamically by revealing the
internal open cluster Cw ⊂ Fw upon first arrival at w, amplifying every outgoing quotient
edge by the random cluster size Kw = |Cw | ≥ 1. Because distinct fibers have disjoint internal
edge sets, one-step conditional domination over an isotropic or anisotropic triangular lattice
T(q1 , q2 , q3 ) reduces to an explicit finite-poset monotone transport matrix (Strassen coupling),
verified constructively in exact rational arithmetic.
Table 1 and Figure 1 summarize our main certified bounds. To ensure total scientific clarity,
we distinguish sharply among three tiers of comparisons: (i) improvements over published peerreviewed deterministic records (Z3 bond lower bound 0.22005 > 0.211028 [14], Z3 site lower bound
0.25360 > 0.2522 [5], and BCC bond upper bound 0.274541 < 0.292893 [20]); (ii) certified crossings
2


Table 1: Summary of new certified deterministic rational bounds (exact Z/Q, zero floating-point
trust) compared against published deterministic records, theoretical SAW / no-fiber projection
ceilings, and Monte Carlo estimates. Lean 4 kernel-checked bounds are marked with †.
Lattice

Model New Lower Bound

3

Z
Bond
Z3 (M =4)†
Bond
Z3
Site
BCC
Bond
FCC
Bond
Z4
Bond
D4 (4D FCC) Bond
Z5
Bond
Z6
Bond
Z7
Bond
Z8
Bond
Zd (d≥5·106 ) Bond

4401/20000 = 0.22005
4271/20000 = 0.21355†
317/1250 = 0.25360
3137/20000 = 0.15685
259/2500 = 0.10360
2997/20000 = 0.14985
—
—
—
—
—
—

New Upper Bound

Published Record / Method Ceiling MC Ref.

0.347297 [20]
0.347297 [20]
—
†
274541/106 = 0.274541
9667/50000 = 0.193340
†
274541/106 = 0.274541
25369/250000 = 0.101476†
114163/500000 = 0.228326†
1921/10000 = 0.192100†
166659/106 = 0.166659
29649/200000 = 0.148245
d pc ≤ 1.2557

0.211028 [14] (1/µ ≈ 0.21349∗ )
Beats exact 1/µ(Z3 )∗ (22 states)
0.2522 [5] (published)
[0.15313∗ , 0.292893] [20]
[0.09963∗ , 0.228325∗∗ ]
[0.14762∗ , 0.278744∗∗ ]
0.132562∗∗ (un-enriched T)
Anisotropic T(1, 2, 2)
Isotropic T(2, 2, 2)
0.168115∗∗ (un-enriched T)
0.148513∗∗ (un-enriched T)
1.27990∗∗ (Hara–Slade 1/2 [8])

0.248812 [17]
0.248812 [17]
0.311608 [17]
0.180288 [11]
0.120164 [11]
0.160131 [13]
0.049517 [19]
0.118172 [13]
0.094202 [13]
0.078675 [13]
0.067708 [13]
∼ 1/(2d)

∗

Exact Hammersley SAW ceiling 1/µ(G) from numerical connective-constant estimates (no pure-SAW bound can
exceed 1/µ(G)). ∗∗ Self-computed un-enriched triangular projection ceiling onto T(m1 , m2 , m3 ) (ignoring all
internal fiber edges); published peer-reviewed deterministic records are explicitly cited.
New certified bracket

Hammersley 1/µ(G)

Prior deterministic

MC estimate

0.22005MC

Z3 Bond
0.25360

Z3 Site
GP23 0.2522
0.274541

0.15685

BCC Bond
YW21 0.2929
0.274541

0.14985
4

Z Bond
0.10360

0.193340

FCC Bond
p
0.10

0.15

0.20

0.25

0.30

0.35

Figure 1: Certified two-sided deterministic brackets for Z3 bond, Z3 site, BCC, Z4 , and FCC
compared against exact Hammersley SAW barriers 1/µ(G), prior deterministic benchmarks
(Qiu [15], Georgakopoulos–Panagiotis [5], Yu–Wierman [20]), and Monte Carlo reference values.
of the exact Hammersley SAW ceiling 1/µ(G) (BCC, FCC, Z4 lower bounds) and quantitative
improvements over un-enriched triangular projections (FCC, Z4 , D4 , Z7 , Z8 upper bounds); and
(iii) our explicit-threshold Borel-fiber quotient benchmark d pbond
(Zd ) ≤ 1.2557 for d ≥ 5 × 106 .
c
In high dimensions (d ≥ 11 and d → ∞), the lace expansion of Hara–Slade [8] and Fitzner–van
der Hofstad [4] proves mean-field behavior and the exact leading asymptotic d pbond
(Zd ) → 1/2.
c
∗
Our constant c = 1.2557 is not a lace-expansion bound; rather, it quantifies the exact asymptotic
gain of fiber-enriched quotient projections over un-enriched planar projections (whose sharp
triangular-lattice ceiling is 3 ln(1/(1 − qc (T))) ≈ 1.27990, compared with 2 ln 2 ≈ 1.38629 for Z2 ).

2

Preliminaries and Exact Sub-Eigenvector Contraction

Let G = (V, E) be a locally finite, vertex-transitive, connected infinite graph with distinguished
origin 0 ∈ V and graph distance dG (·, ·). In Bernoulli bond percolation at parameter p ∈ [0, 1],
each edge e ∈ E is independently declared open with probability p and closed with probability
1−p under the product measure Pp . In Bernoulli site percolation, vertices v ∈ V are independently
open with probability p. Let C0 denote the open connected component containing 0, and let
3


θ(p) = Pp (|C0 | = ∞). The critical probability is pc (G) = inf{p ∈ [0, 1] : θ(p) > 0}. For any n ≥ 1,
let Sn = {v ∈ V : dG (0, v) = n} and denote by {0 ↔ Sn } the event that there exists an open
path from 0 to Sn . Clearly θ(p) ≤ lim inf n→∞ Pp (0 ↔ Sn ); in particular, if Pp (0 ↔ Sn ) → 0 as
n → ∞, then θ(p) = 0 and hence p ≤ pc (G) (indeed p < pc (G) whenever the decay is exponential,
by the sharp phase transition theorem of Menshikov [12] and Aizenman–Barsky [1]).
To certify exponential decay without any floating-point rounding trust, we use the following
exact integer version of the Collatz–Wielandt sub-eigenvector inequality, formalized constructively
in PercolationBounds/CollatzWielandt.lean.
Lemma 2.1 (Exact Integer Collatz–Wielandt Contraction). Let A = (Σ, E, w) be a finite directed
multigraph on vertex set Σ = {0, . . . , N − 1} with nonnegative integer edge weights w(e) ∈ N. For
P Q
n ∈ N and u ∈ Σ, let Wn (u) = π nk=1 w(ek ) be the sum of products of edge weights over all
directed walks π = (e1 , . . . , en ) of length n starting at u (with W0 (u) = 1). Suppose there exist
V : Σ → N and integers mmin ≥ 1, 0 ≤ R < S such that
∀u ∈ Σ :

mmin ≤ V (u)

and

w(e) V (v) ≤ R V (u).

X

(1)

e=(u→v)∈E

Then for every n ∈ N and every u ∈ Σ,
Wn (u) mmin ≤ R V (u),
n

so that

Wn (u)
V (u)
≤
Sn
mmin


R
S

n

−−−→ 0.
n→∞

(2)

Proof. We proceed by induction on n. For n = 0, W0 (u) mmin = mmin ≤ V (u) = R0 V (u).
Assuming the bound for n, we compute
Wn+1 (u) mmin =

w(e) Wn (v) mmin ≤

X
e=(u→v)

=R

n

X

X

w(e) Rn V (v)

e=(u→v)

w(e) V (v) ≤ R · R V (u) = Rn+1 V (u).
n

e=(u→v)

Dividing by mmin S n > 0 gives (2), which decays geometrically since R < S.
Remark 2.2 (Complete Canonical State Space Sall vs. BFS Reachability). When constructing a
finite-memory automaton whose states are symmetry equivalence classes of valid M -step windows
(d0 , . . . , dM −1 ), a subtle soundness pitfall arises if the state set is generated solely by breadth-first
search (BFS) from the straight walk (0, . . . , 0). At sufficiently large memory M , there exist valid
M -step self-avoiding (or chordless) cul-de-sac walks whose initial endpoint v0 is trapped inside
the walk so that no valid prefix can precede them; consequently, they are unreachable by BFS
from (0, . . . , 0), even though they can legally appear as the initial M steps of a finite path starting
at the origin! Indeed, exhaustive enumeration reveals 12 such cul-de-sac states at M = 10 and 36
at M = 11 in Z3 site percolation (691,019 complete states vs. 690,983 BFS-reachable states), and
15 cul-de-sac states at M = 11 in Z3 bond percolation (2,643,440 vs. 2,643,425). To guarantee
100% state-space coverage with zero gaps, every automaton in our C++17 certifier and Python
verifier is enumerated over the complete canonical space Sall via exhaustive depth-first search
(DFS), and every shift transition is asserted to land inside Sall . Because cul-de-sac states have
no incoming edges from the recurrent core, including them leaves the spectral radius unchanged
while ensuring Lemma 2.1 bounds every valid initial window.

3

Lower Bounds: Canonical Geodesic Chord-Overlap Automata

Whenever 0 ↔ Sn in a percolation configuration ω, there exists at least one open path from
0 to Sn of minimum graph length L ≥ n. Fix a total ordering ≺ on the finite step-direction
set D of a Cayley lattice G, and extend ≺ lexicographically to all paths of equal length. Let
4


γ ∗ (ω) = (v0 , v1 , . . . , vL ) be the unique lexicographically first shortest open path from 0 = v0 to Sn .
Because γ ∗ is a shortest open path, it is necessarily a self-avoiding walk (SAW) of length L ≥ n,
and by the union bound,
Pp (0 ↔ Sn ) ≤

X

X

Pp γ ∗ (ω) = γ .

(3)


L≥n γ∈SAWL (0)

If

∗
L
γ∈SAWL (0) Pp (γ (ω) = γ) ≤ C ρ for constants C
C
n
1−ρ ρ → 0, proving p < pc (G).

P

3.1

> 0 and ρ < 1, then Pp (0 ↔ Sn ) ≤

Pure Geodesic Chord Exclusion and Breaking 1/µ(Z3 ) in 22 States

For a SAW γ = (v0 , . . . , vL ) in G, define its set of chords as
C(γ) = {va , vb } ∈ E(G) : 0 ≤ a < b ≤ L, b ≥ a + 2 .


Lemma 3.1 (Geodesic Chord Exclusion). In Bernoulli bond percolation, if γ = (v0 , . . . , vL ) is a
shortest open path between v0 and vL , then every path edge {vi , vi+1 } (0 ≤ i < L) is open and
every chord e ∈ C(γ) is closed. Since E(γ) ∩ C(γ) = ∅,
Pp (γ is a shortest open path) ≤ pL (1 − p)|C(γ)| .

(4)

Proof. If any chord {va , vb } ∈ C(γ) (b ≥ a + 2) were open, replacing the subpath (va , va+1 , . . . , vb )
of length b − a ≥ 2 by the single open edge {va , vb } would produce an open path from v0 to vL of
strictly smaller length L − (b − a) + 1 ≤ L − 1, contradicting minimality. Because E(γ) and C(γ)
are disjoint edge sets, edge independence gives (4).
Each chord {va , vb } ∈ C(γ) is uniquely indexed by its larger endpoint b ∈ {2, . . . , L}. Fixing
a memory window M ≥ 2, every chord of span b − a ≤ M + 1 is detected at step b by counting
cM (b) = |{a ∈ [b − M − 1, b − 2] : {va , vb } ∈ E(G)}|. Dropping longer chords (b − a > M + 1)
only increases the right-hand side of (4). Moreover, both self-avoidance and the short-chord
count cM (b) are invariant under the full lattice point group Γ (Oh of order 48 on Z3 , BCC, FCC;
hyperoctahedral group B4 of order 384 on Z4 ). Modding the complete M -step SAW window set
Sall by Γ produces a compact directed multigraph Achord
(G) with transition weight p(1 − p)cM
M
per step.
Remarkably, on Z3 already M = 4 suffices to break the exact Hammersley barrier 1/µ(Z3 ) ≈
0.21349: the complete Oh -canonical automaton has only N = 22 states, maximum chord count
cmax = 2, and at p = 4271/20000 = 0.21355 admits an explicit 22-entry positive integer subeigenvector V verified directly inside the Lean 4.36.0 kernel by decide (Table 2 and Theorem
z3_bond_m4_exponential_decay).

3.2

Full-Window Chords and Rebated (±ex ) Lexicographic Turns on Z3 Bond

Pure chord exclusion already improves every lattice, yet leaves unused a major source of local
obstruction on Z3 : whenever a lexicographically first shortest path γ turns from a y- or z-step into
an x-step, the alternative corner making the x-step first must be blocked. Naïvely multiplying by
(1 − p2 ) for every such turn risks double-counting edges that overlap with chords or with other
turns. We now prove that restricting turns to the single priority axis ±ex completely solves the
overlap problem with zero extra disjointness state bits.
Fix the step-direction priority on Z3 with +ex ≺ −ex ≺ +ey ≺ −ey ≺ +ez ≺ −ez , which is
preserved (as a partition into {±ex } vs. {±ey , ±ez }) by the order-16 subgroup Γ16 = Z32 ⋊ ⟨y ↔
z⟩ ⊂ Oh . For a SAW γ = (v0 , . . . , vL ) with step vectors di = vi − vi−1 (1 ≤ i ≤ L), define the set
of active (±ex ) turn indices
n

o

S(γ) = i ∈ {1, . . . , L − 1} : di ∈ {±ey , ±ez }, di+1 ∈ {±ex }, wi ∈
/ {vi−2 , vi+2 } ,
5

(5)


Table 2: Complete 22-state Oh -canonical geodesic chord automaton on Z3 (M = 4) certifying
pbond
(Z3 ) ≥ 4271/20000 = 0.21355 > 1/µ(Z3 ) ≈ 0.21349 inside the Lean 4.36.0 kernel (decide,
c
denominator S = 200003 = 8 × 1012 , contraction bound R = 7.9998 × 1012 < S).
u

V (u) Transitions (v, c4 )

u

0 1000000 (0, 0), (1, 0)4
1
920650 (2, 0), (3, 1), (4, 0), (5, 0)2
2
927954 (6, 0), (7, 0), (8, 1), (9, 0)2
3
729511 (10, 1), (11, 0), (12, 0)2
4
994412 (13, 0), (14, 0), (15, 0), (16, 0)2
5
907473 (17, 0), (18, 0), (19, 0), (20, 1), (21, 0)
6
994412 (15, 0), (13, 0), (14, 0), (16, 0)2
7
927954 (7, 0), (8, 1), (6, 0), (9, 0)2
8
773001 (11, 0), (10, 0), (12, 0)2
9
907473 (19, 0), (20, 1), (17, 0), (18, 0), (21, 0)
10
953619 (15, 0), (13, 0), (14, 1), (16, 0)2

11
12
13
14
15
16
17
18
19
20
21

V (u) Transitions (v, c4 )
927954
869040
920650
894485
1000000
920650
907473
842737
927954
733368
994412

(8, 1), (7, 0), (6, 0), (9, 0)2
(20, 1), (19, 0), (17, 0), (18, 1), (21, 0)
(4, 0), (2, 0), (3, 1), (5, 0)2
(4, 0), (2, 0), (3, 2), (5, 0)2
(1, 0)4 , (0, 0)
(5, 0)2 , (2, 0), (3, 1), (4, 0)
(21, 0), (17, 0), (18, 0), (19, 0), (20, 1)
(21, 0), (17, 0), (18, 1), (19, 0), (20, 2)
(9, 0)2 , (6, 0), (7, 0), (8, 1)
(12, 0), (12, 1), (10, 0), (11, 0)
(16, 0)2 , (13, 0), (14, 0), (15, 0)

where wi = vi−1 + di+1 is the alternative corner (understanding the exclusion wi ̸= vi−2
vacuously
when i = 1 and wi ̸= vi+2 vacuously when i = L − 1). For each i ∈ S(γ), let

Fi = {vi−1 , wi }, {wi , vi+1 } be the pair of edges forming the lexicographically earlier 2-step
detour (vi−1 , wi , vi+1 ). Notice that {vi−1 , wi } is an x-edge (parallel to ex ) and {wi , vi+1 } is a
y/z-edge (parallel to di ∈ {±ey , ±ez }).
For any edge e ∈ E(Z3 ) \ E(γ), define its turn multiplicity
k(e) = {i ∈ S(γ) : e ∈ Fi } .
Lemma 3.2 (Strict Axis Separation and Turn Multiplicity ≤ 2). Let γ = (v0 , . . . , vL ) be any
SAW in Z3 .
(i) For every i ∈ S(γ), Fi ∩ E(γ) = ∅.
(ii) If i ∈ S(γ) satisfies wi ∈
/ V (γ), then Fi is disjoint from C(γ) and from Fj for every
j ∈ S(γ) \ {i}.
(iii) If i ∈ S(γ) satisfies wi ∈ V (γ), then both edges of Fi lie in C(γ).
(iv) For every edge e ∈ E(Z3 ) \ E(γ), we have k(e) ≤ 2.
Proof. (i) Since di ∈ {±ey , ±ez } and di+1 ∈ {±ex }, we have wi = vi−1 + di+1 ̸= vi−1 + di = vi ,
and also wi ∈
/ {vi−1 , vi+1 }. If {vi−1 , wi } ∈ E(γ), then wi must be adjacent to vi−1 along γ,
forcing wi ∈ {vi−2 , vi }, impossible by wi =
̸ vi and (5). Similarly {wi , vi+1 } ∈ E(γ) would force
wi ∈ {vi , vi+2 }, impossible.
(ii) Suppose wi ∈
/ V (γ). Neither edge of Fi has both endpoints in V (γ), so Fi ∩ C(γ) = ∅.
Suppose toward contradiction that e ∈ Fi ∩ Fj for some j ∈ S(γ) with j =
̸ i. Because every Fm
consists of one x-edge {vm−1 , wm } and one y/z-edge {wm , vm+1 }, an x-edge can never equal a
y/z-edge. Thus either {vi−1 , wi } = {vj−1 , wj } or {wi , vi+1 } = {wj , vj+1 }. In the first case, since
i ̸= j and γ is self-avoiding, vi−1 ̸= vj−1 , forcing wi = vj−1 ∈ V (γ), a contradiction. In the second
case, vi+1 ̸= vj+1 forces wi = vj+1 ∈ V (γ), again a contradiction.
(iii) If wi ∈ V (γ), then both edges of Fi join two vertices of V (γ) and by (i) neither lies in
E(γ), so Fi ⊂ C(γ).
(iv) For any x-edge e = {u, u′ }, if e ∈ Fi then e = {vi−1 , wi }, so vi−1 ∈ {u, u′ }. By
self-avoidance of γ and the two-endpoint pigeonhole principle (formalized in edge_endpoint_
pigeonhole_two with zero axioms), at most two indices i can satisfy vi−1 ∈ {u, u′ }, giving
k(e) ≤ 2. Likewise, for any y/z-edge e = {u, u′ }, e ∈ Fi implies vi+1 ∈ {u, u′ }, again giving
k(e) ≤ 2.
Now fix any subset Cshort (γ) ⊆ C(γ) of chords (in our automaton, chords of span 2 ≤ b − a ≤
M − 3).
6


Proposition 3.3 (Rebated Turn–Chord Weight Dominance). For any SAW γ = (v0 , . . . , vL ) in
Z3 , any subset Cshort (γ) ⊆ C(γ), and any p ∈ (0, 1),









Pp γ ∗ (ω) = γ ≤ pL 

Y






(1 − p2 ) 

i∈S(γ)





(1 − p) 

Y
e∈Cshort (γ)
k(e)=0

Y

1 

.
1 + p
(γ)

(6)

e∈Cshort
k(e)=1

Proof. Whenever γ ∗ (ω) = γ: (a) all L edges of E(γ) are open; (b) every chord e ∈ C(γ) is closed
(Lemma 3.1); and (c) for every i ∈ S(γ) with wi ∈
/ V (γ), the two edges of Fi cannot both be open,
for otherwise replacing (vi−1 , vi , vi+1 ) by (vi−1 , wi , vi+1 ) yields an open path of equal length L
that strictly precedes γ lexicographically at step i (since di+1 ∈ {±ex } ≺ di ∈ {±ey , ±ez }). By
Lemma 3.2(i)–(ii), the edge sets E(γ), {e} (e ∈ C(γ)), and Fi (i ∈ S(γ), wi ∈
/ V (γ)) are pairwise
disjoint. Edge independence therefore yields



Pp γ ∗ (ω) = γ ≤ pL 





Y





(1 − p) 

e∈C(γ)

Y





(1 − p2 ) .

i∈S(γ)
wi ∈V
/ (γ)

(7)

Now compare (7) with the right-hand side of (6). Split the product over i ∈ S(γ) into wi ∈
/ V (γ)
(which cancels identically against (7)) and wi ∈ V (γ). For each i ∈ S(γ) p
with wi p
∈ V (γ),
Lemma 3.2(iii) ensuresp
that both edges of Fi belong to C(γ); we factor (1−p2 ) = 1 − p2 · 1 − p2
and assign one factor 1 − p2 to each of the two chords in Fi . Collecting all factors assigned to
each chord e ∈ C(γ) in the right-hand side of (6), we obtain a per-chord factor g(e) satisfying:
• If e ∈ Cshort (γ) and k(e) = 0: g(e) = 1 − p.
• If e ∈ Cshort (γ) and k(e) = 1:
1 − p2
=
1+p

p

g(e) =

s

1−p
≥ 1 − p,
1+p

2
2
since 1−p
1+p ≥ (1 − p) ⇐⇒ 1 ≥ 1 − p (formalized in rebated_single_overlap_bound).

• If e ∈ Cshort (γ) and k(e) = 2: g(e) = ( 1 − p2 )2 = 1 − p2 ≥ 1 − p (formalized in
double_overlap_bound).
p

• If e ∈ C(γ) \ Cshort (γ): by Lemma 3.2(iv), k(e) ∈ {0, 1, 2}, so g(e) = ( 1 − p2 )k(e) ≥ 1 − p2 ≥
1 − p.
p

In every case g(e) ≥ 1 − p, so (7) implies (6).
Lemma 3.4 (Exact Window-to-Global Bookkeeping and Explicit Boundary Constant). Fix
M ≥ 5, and let γ = (v0 , v1 , . . . , vL ) be any SAW in Z3 of length L ≥ M + 1. Define the interior
turn set Sint (γ) = S(γ) ∩ {M − 1, . . . , L − 2} and the interior short-chord set
Cshort (γ) = {vr , vb } ∈ C(γ) : M − 1 ≤ b ≤ L − 2, 2 ≤ b − r ≤ M − 3 .


For each sliding shift t ∈ {0, 1, . . . , L − M − 1}, consider the (M + 1)-step local window γt =
(vt , vt+1 , . . . , vt+M +1 ) with shifted local indices a ∈ {0, . . . , M + 1} corresponding to global index
t + a. Then:
(i) Every chord e = {vr , vb } ∈ Cshort (γ) is assigned to a unique shift t = b − (M − 1) ∈
{0, . . . , L − M − 1} with local index a = r − t ∈ {2, . . . , M − 3} (since 2 ≤ b − r =
(M − 1) − a ≤ M − 3).
7


(ii) At shift t, the global active-turn indicator 1t+M −1∈S(γ) is determined exactly by γt , and for
every chord e = {vt+a , vt+M −1 } (2 ≤ a ≤ M − 3), its global turn multiplicity k(e) equals the
count of active turns in the four local candidate indices j ∈ {t+a−1, t+a+1, t+M −2, t+M }
that contain e, determined solely by γt .
(iii) Letting wstep (γt ) = p (1 − p2 )1t+M −1∈S(γ) (1 − p)k0 (γt ) (1 + p)−k1 (γt ) denote the step transition
weight at shift t (where k0 , k1 count chords {vt+a , vt+M −1 } with k(e) = 0, 1), we have the
exact, explicit-constant bound
Pp γ ∗ (ω) = γ ≤ pM


L−M
Y−1

wstep (γt ).

(8)

t=0

Consequently, if the complete-Sall automaton AM satisfies Lemma 2.1 with mmin ≤ V (u) ≤
Vmax and R < S, then for every L ≥ M + 1,
X

∗

M M Vmax

Pp γ (ω) = γ ≤ 6 p


γ∈SAWL (0)

mmin


R
S

L−M

.

(9)

Proof. (i) Every chord {vr , vb } ∈ Cshort (γ) has a unique larger endpoint b ∈ {M − 1, . . . , L − 2},
which uniquely determines t = b − (M − 1) ∈ {0, . . . , L − M − 1} and a = r − t ∈ {2, . . . , M − 3}.
(ii) At shift t, the global index b = t + M − 1 has both exclusion indices b − 2 = t + M − 3 ≥ t
and b + 2 = t + M + 1 inside [t, t + M + 1], so 1t+M −1∈S(γ) depends only on γt . For e =
{vt+a , vt+M −1 } (2 ≤ a ≤ M − 3), if e ∈ Fj = {{vj−1 , wj }, {wj , vj+1 }} then self-avoidance of γ
forces vj−1 ∈ {vt+a , vt+M −1 } (giving j ∈ {t + a + 1, t + M }) or vj+1 ∈ {vt+a , vt+M −1 } (giving
j ∈ {t + a − 1, t + M − 2}), so no global turn outside these four indices can touch e. For
j ∈ {t + a + 1, t + M − 2}, both j − 2 and j + 2 lie inside [t, t + M + 1]. At the left window
boundary a = 2, j = t + 1, having e ∈ Ft+1 forces wt+1 = vt+M −1 ; since t + M − 1 > t − 1 and γ is
self-avoiding, the global exclusion wt+1 ̸= vt−1 (if t ≥ 1) holds automatically. At the right window
boundary j = t + M , having e ∈ Ft+M forces wt+M = vt+a ; since t + a ≤ t + M − 3 < t + M + 2,
the global exclusion wt+M ̸= vt+M +2 (if t + M + 2 ≤ L) likewise holds automatically. Hence the
local count over γt equals the exact global k(e).
(iii) Since 1 − p2 < 1, dropping the boundary turns i ∈ S(γ) \ Sint (γ) strictly increases the
right-hand side of (6). Factoring pL = pM · pL−M and grouping the L − M transitions by shift
t = 0, . . . , L − M − 1 yields (8) identically. Moreover, every element g ∈ Γ16 = Z32 ⋊ ⟨y ↔ z⟩
preserves ℓ1 -distance 1, maps {±ex } onto {±ex }, and maps {±ey , ±ez } onto {±ey , ±ez }; hence
wstep (g · γt ) = wstep (γt ) identically, making the transition weights well-defined on the quotient
automaton Sall /Γ16 . Summing (8) over all initial M -step SAWs w0 ∈ SAWM (0) (at most 6M
choices, each mapping to its canonical class w0 ∈ Sall /Γ16 ) and applying Lemma 2.1 to the
remaining L − M transitions yields (9).

3.3

Chordless Induced Walks and the Injective (±ex ) Site-Witness Theorem

In Bernoulli site percolation on Z3 , a shortest open path γ = (v0 , . . . , vL ) must be a chordless
(induced) SAW: ∥va − vb ∥1 ≥ 2 for all |a − b| ≥ 2 (otherwise {va , vb } would shortcut γ). Fix again
the priority x < y < z (preserved by Γ16 ). For each t ∈ {0, . . . , L} and s ∈ {+1, −1}, define the
(s)
shifted vertex wt = vt + sex , and define the local indicator fs (t) ∈ {0, 1} to equal 1 if and only
if at least one of the following holds:
(A) Lexicographically earlier turn: t + 2 ≤ L, dt+1 ∈ {±ey , ±ez }, and dt+2 = sex ;
(s)

(B) Two-step shortcut: there exists u ∈ {0, . . . , L} with |u − t| ≥ 3 and ∥wt − vu ∥1 = 1.
Theorem 3.5 (Injective (±ex ) Site-Witness Theorem). Let γ = (v0 , . . . , vL ) be any chordless
SAW in Z3 .
8


(s)

(i) Whenever fs (t) = 1, we have wt
must be closed.
(s)

(ii) Let Wclosed (γ) = {wt

(s)

∈
/ V (γ), and on the event {γ ∗ (ω) = γ} the vertex wt

: 0 ≤ t ≤ L, s ∈ {±1}, fs (t) = 1}. Then
L
X

f+ (t) + f− (t) ≤ 2 Wclosed (γ) ,

(10)


t=0

and therefore, in Bernoulli site percolation on Z3 ,
1

Pp γ ∗ (ω) = γ ≤ pL+1 (1 − p) 2


PL
t=0

(f+ (t)+f− (t))

.

(11)

(s)

Proof. (i) First we prove w = wt ∈
/ V (γ) whenever fs (t) = 1. Suppose w = vr ∈ V (γ). Because
∥vt − w∥1 = 1 and γ is chordless, we must have r ∈ {t − 1, t + 1}.
• If r = t − 1, then Condition (A) cannot hold because vt+2 = vt + dt+1 + sex = vt−1 + dt+1
would give ∥vt+2 − vt−1 ∥1 = 1, contradicting chordlessness of γ (since (t + 2) − (t − 1) = 3 ≥ 2).
Condition (B) cannot hold because ∥vt−1 − vu ∥1 = 1 forces u ∈ {t − 2, t} by chordlessness, so
|u − t| ≤ 2 < 3.
/ {±ey , ±ez }, ruling out Condition (A). Condition (B)
• If r = t + 1, then dt+1 = vt+1 − vt = sex ∈
fails because ∥vt+1 − vu ∥1 = 1 forces u ∈ {t, t + 2}, so |u − t| ≤ 2 < 3.
(s)

(s)

Thus wt ∈
/ V (γ). Now assume γ ∗ (ω) = γ. If wt were open under Condition (A), then
(s)
(vt , wt , vt+2 ) would form an open path of equal length strictly preceding γ lexicographically; if
(s)
open under Condition (B), then (vt , wt , vu ) would replace a subpath of length |u − t| ≥ 3 by
(s)
length 2, contradicting minimality. Hence wt is closed.
(ii) For fixed s ∈ {+1, −1}, the translation map t 7→ vt + sex is injective on {0, . . . , L}
because γ is self-avoiding (formalized in shift_x_injective). Hence every vertex w ∈ Wclosed (γ)
appears at most once with s = +1 and at most once with s = −1, giving (10). Because
Wclosed (γ) ∩ V (γ) = ∅, site independence gives Pp (γ ∗ (ω) = γ) ≤ pL+1 (1 − p)|Wclosed (γ)| , and (10)
implies (11).
In a sliding window of length M , evaluating f+ (K) + f− (K) ∈ {0, 1, 2} at the midpoint
K = ⌊M/2⌋ (restricting Condition (B) to u ∈ [0, M + 1]) yields a Γ16 -invariant automaton with
√
three transition weights p, p 1 − p, and p(1 − p). For rational p = A/B and integer scaling
√
S = 1010 , replacing p 1 − p by the exact integer ceiling W1 ∈ N satisfying W12 B 3 ≥ S 2 A2 (B − A)
(formalized in site_sqrt_ceiling_sound) removes square roots completely while preserving
exactness.
Theorem 3.6 (Certified Lower Bounds). Applying Lemma 2.1 over the complete canonical state
spaces Sall with exact 128-bit integer verification (0 row violations across all 3,605,878 states)
establishes:
4401
= 0.22005 (M = 11, N = 2,643,440),
20000
4271
pbond
(Z3 ) ≥
= 0.21355 (M = 4, N = 22; Lean 4 kernel decide),
c
20000
317
3
psite
= 0.25360 (M = 11, N = 691,019),
c (Z ) ≥
1250
3137
pbond
(BCC) ≥
= 0.15685 (M = 8, N = 112,234),
c
20000
259
pbond
(FCC) ≥
= 0.10360 (M = 6, N = 32,835),
c
2500
2997
pbond
(Z4 ) ≥
= 0.14985 (M = 9, N = 126,348).
c
20000
pbond
(Z3 ) ≥
c

9


Table 3: Verification statistics for all six complete-Sall exact integer lower-bound certificates.
Certificate ID

M Complete |Sall | Certified p = A/B Decimal p Max Row Ratio Violations

Z3_bond_M4_lean 4
BCC_bond_M8
8
FCC_bond_M6
6
Z4_bond_M9
9
Z3_site_M11
11
Z3_bond_M11
11

22
112,234
32,835
126,348
691,019
2,643,440

4271/20000
3137/20000
259/2500
2997/20000
317/1250
4401/20000

0.2135500
0.1568500
0.1036000
0.1498500
0.2536000
0.2200500

0.999969641
0.999517091
0.999502234
0.999688445
0.999663489
0.999725734

0
0
0
0
0
0

Proof. Each bound follows from (3), Lemma 2.1, Remark 2.2, and Lemma 3.1 (for Z3 M =4,
BCC, FCC, Z4 ), Proposition 3.3 and Lemma 3.4 (for Z3 bond M =11), or Theorem 3.5 (for Z3
site M =11), together with the exact Z-certificates in certificates/lower_bounds_exact.json
and z3_bond_m4_lean.json (maximum row ratios ≤ 0.99997 < 1; see Table 3).

4

Upper Bounds: Fiber-Enriched Quotient Growth Processes

We now turn to the dual problem of certifying upper bounds pbond
(G) ≤ p∗ . Let T denote the twoc
dimensional triangular lattice realized on Z2 with the six step directions NT = {±e1 , ±e2 , ±(e1 +
e2 )}, partitioned into three parallel edge classes E1 , E2 , E3 . By the star–triangle theorem of
Kesten [9] and Wierman [18] (see [6]), inhomogeneous independent bond percolation on T with
class parameters (q1 , q2 , q3 ) ∈ (0, 1)3 is supercritical (θT (q1 , q2 , q3 ) > 0) whenever
q1 + q2 + q3 − q1 q2 q3 > 1.

(12)

In the isotropic case q1 = q2 = q3 = q, this reduces to 3q − q 3 > 1 with critical root qc (T) =
2 sin(π/18) ≈ 0.3472963553; we fix the rational supercritical value qT = 8682409/25000000 =
0.34729636, certified in Lean 4 by kw_isotropic_T.

4.1

Dynamic Fiber-Cluster Exploration and Stochastic Domination

Let π : V (G) → V (T) be a surjective lattice homomorphism (so π(u + s) = π(u) + π(s) for all
step vectors s ∈ D(G)) such that:
(1) Every step s ∈ D(G) maps either to (0, 0) (forming the fiber step set DF ) or to one of the six
vectors in NT ;
(2) For each axis class c ∈ {1, 2, 3} of T, every vertex v ∈ Fw = π −1 (w) has mc ≥ 1 edges to
Fw+ec (and mc edges to Fw−ec ).
The internal subgraph induced on each fiber Fw is vertex-transitive, and the connected component
of any vertex v ∈ Fw inside Fw is isomorphic to a fixed transitive graph F (for example Z on
BCC, Z4 , FCC, Z7 , Z8 , or T on D4 ; on Z4 , Z7 , Z8 , Fw is a disjoint union of copies of Z). Crucially,
the internal edge sets E(Fw ) are pairwise disjoint across distinct w ∈ V (T) and disjoint from all
inter-fiber edges E(Fw , Fw′ ) (w ∼T w′ ).
Theorem 4.1 (Fiber-Enriched Quotient Growth Coupling). Let π : G → T be a fibered quotient
homomorphism with fiber-component graph F and edge multiplicities (m1 , m2 , m3 ). Let K = |C0F |
be the open cluster size of a fixed vertex in Bernoulli(p) bond percolation on F , or any random
variable K̃ ⪯st |C0F | supported on N≥1 . For any non-empty subset U ⊂ NT of size |U | ≤ 5, let
(p)
µU be the joint distribution on {0, 1}U generated by first sampling K̃ and then, conditionally on
K̃ = k, setting each coordinate u ∈ U (of class c(u) ∈ {1, 2, 3}) independently to 1 with probability

10


(q ,q ,q )

1 − (1 − p)mc(u) k . Let νU 1 2 3 be the product distribution on {0, 1}U with independent marginals
Bernoulli(qc(u) ). If (q1 , q2 , q3 ) satisfies (12) and
(p)

(q ,q ,q )

µU ⪰st νU 1 2 3

for every U ⊂ NT with |U | = 5,

(13)

then for any fixed edge e0 = {0, u0 } incident to 0 in T,
θG (p) ≥ θT\{e0 } (q1 , q2 , q3 ) ≥

1
θT (q1 , q2 , q3 ) > 0,
2

(14)

and in particular pbond
(G) ≤ p.
c
Proof. Fix a single edge e0 = {0, u0 } incident to the origin in T, and let T′ = T \ {e0 } be
the triangular lattice with e0 removed. We first verify the second inequality in (14). Let
A = {0 ↔ ∞ in T′ } and B = {u0 ↔ ∞ in T′ }. Any infinite self-avoiding open path starting at 0
in T either avoids e0 (so A occurs) or traverses e0 as its first step and then continues to ∞ from u0
without reusing e0 (so B occurs); hence {0 ↔ ∞ in T} ⊆ A ∪ B. Moreover, the point reflection
w 7→ u0 − w is an automorphism of T′ exchanging 0 and u0 while preserving all three parallel
edge classes E1 , E2 , E3 , so P(A) = P(B). By the union bound, θT (q1 , q2 , q3 ) ≤ P(A) + P(B) =
2 P(A) = 2 θT′ (q1 , q2 , q3 ), proving θT′ (q1 , q2 , q3 ) ≥ 12 θT (q1 , q2 , q3 ) > 0.
We now construct a simultaneous breadth-first exploration of the open cluster C0 (G) projected
onto T′ and a coupled T′ (q1 , q2 , q3 ) cluster C0 (T′ ) such that C0 (T′ ) ⊆ π(C0 (G)) almost surely.
Maintain a queue of discovered active vertices Q ⊂ V (T) (initially Q = {0}, with chosen
representative v0 = 0 ∈ F0 ), a set of explored vertices D ⊂ V (T) (initially ∅), and a set of
reached vertices R = Q ∪ D. At each step, pop the earliest w ∈ Q with its discovered vertex
vw ∈ Fw ∩ C0 (G) and move w into D. Let Uw = {u ∈ NT : {w, w + u} ∈ E(T′ ) and w + u ∈
/ R}
be the set of as-yet-unreached neighbors of w in T′ . Crucially, because e0 = {0, u0 } is absent
from T′ , at the root step w = 0 we have |U0 | = 5 (exactly five incident edges in T′ ), and at every
subsequent step w =
̸ 0 its parent in the BFS tree is already in R, so |Uw | ≤ 5 at every step
without exception.
1. Reveal all internal edges of E(Fw ). None of these edges has been examined at any prior step
because w is explored at most once and the sets E(Fw′ ) are pairwise disjoint. Let Cw ⊂ Fw be
the open cluster of vw inside Fw , so Kw = |Cw | is independent of all previously revealed edges
and distributed as |C0F | ⪰st K̃.
2. For each u ∈ Uw , reveal all inter-fiber edges between Cw ⊂ Fw and Fw+u . Again, none of these
edges has been examined previously (since w + u ∈
/ R). Because every vertex in Cw has mc(u)
distinct edges to Fw+u and distinct vertices of Cw have disjoint incident edge sets, there are
exactly mc(u) Kw fresh independent edges to Fw+u . The indicator Xu ∈ {0, 1} that at least one
such edge is open is therefore conditionally independent across u ∈ Uw given Kw = k, with
success probability 1 − (1 − p)mc(u) k .
3. Since |Uw | ≤ 5 for every w (including w = 0), choose any 5-element superset U ⊇ Uw in NT .
(p)
(q)
Marginalizing (13) from U onto Uw preserves stochastic domination, so µUw ⪰st νUw . By
Strassen’s theorem (implemented constructively below by an explicit finite-poset monotone
(q)
coupling matrix), we couple (Xu )u∈Uw with independent variables (Yu )u∈Uw ∼ νUw so that
Xu ≥ Yu for all u ∈ Uw almost surely. Whenever Yu = 1, we have Xu = 1, so we pick any open
edge from Cw to some vertex vw+u ∈ Fw+u ∩ C0 (G) and enqueue w + u into Q.
By induction on the exploration step, the set of vertices reached via Yu = 1 has the exact law of
the open cluster C0 (T′ ) in T′ (q1 , q2 , q3 ) (since edges between two already-reached vertices cannot
enlarge the cluster), and every vertex of C0 (T′ ) lies in π(C0 (G)). Because each fiber Fw contains
at least one vertex of C0 (G) whenever w ∈ C0 (T′ ), |C0 (G)| ≥ |C0 (T′ )|, yielding (14).

11


4.2

Constructive Finite-Poset Monotone Couplings

To certify (13) without non-constructive max-flow or Hahn–Banach arguments, we exploit
permutation symmetry inside each multiplicity class. In the isotropic case (m1 = m2 = m3 = m
(p)
(q)
and q1 = q2 = q3 = q), both µU and νU on {0, 1}5 are exchangeable, so stochastic domination
P
on {0, 1}5 is equivalent to 1D stochastic domination of the Hamming weights H = u∈U Xu
over Bin(5, q) on {0, 1, 2, 3, 4, 5} (certified by an explicit 6 × 6 lower-triangular rational transport
matrix Ta,b ≥ 0).
In the two-class anisotropic case (m2 = m3 ̸= m1 , q2 = q3 ̸= q1 , used for FCC and Z8 ),
removing one neighbor from NT leaves either (n1 , n2 ) = (2, 3) unvisited neighbors (product
poset {0, 1, 2} × {0, 1, 2, 3} of 12 states) or (n1 , n2 ) = (1, 4) unvisited neighbors (product poset
(p)
(q)
{0, 1} × {0, 1, 2, 3, 4} of 10 states). Because both µU and νU are exchangeable within each class,
coupling on {0, 1}5 reduces equivalently to coupling the class-count pair (H1 , H2 ) on the product
poset {0, . . . , n1 } × {0, . . . , n2 } ordered componentwise: (r1 , r2 ) ≥ (s1 , s2 ) ⇐⇒ r1 ≥ s1 ∧ r2 ≥ s2 .
Lemma 4.2 (Constructive Finite-Poset Domination). Let (P, ≤) be a finite poset and let µ, ν
be probability distributions on P . If there exists a matrix T : P × P → Q≥0 such that T (a, b) >
P
P
P
P
0 =⇒ b ≤ a, b∈P T (a, b) = µ(a), and a∈P T (a, b) = ν(b), then b∈U ν(b) ≤ a∈U µ(a) for
every upper set U ⊆ P .
Proof. For any upper set U, b ∈ U and T (a, b) > 0 imply b ≤ a and hence a ∈ U. Therefore
X
b∈U

ν(b) =

XX
b∈U a∈P

T (a, b) =

XX

T (a, b) ≤

a∈P b∈U

XX
a∈U b∈P

T (a, b) =

X

µ(a).

a∈U

This lemma is formalized constructively in PercolationBounds/PosetCoupling.lean with zero
axioms.
For each 2D-poset certificate (FCC and Z8 ), our exact transport matrix T is supported on
a bipartite spanning tree (23 arcs on 12 + 12 vertices for (2, 3), 19 arcs on 10 + 10 vertices for
(1, 4)), so the unique exact rational flow T (a, b) ∈ Q≥0 is reconstructed in linear time by exact
leaf-peeling in verify_zero_float.py with zero linear-programming trust.

4.3

Explicit Quotient Projections and Certified Upper Bounds

We now instantiate Theorem 4.1 on eight lattice families. Every coordinate projection below is
independently verified in tests/test_percolation_bounds.py:
1. BCC and Z4 (p = 274541/1000000 = 0.274541): For BCC (vertices in Z3 with all-even or
x+z
all-odd coordinates, steps {±1}3 ), set π(x, y, z) = ( x+y
2 , 2 ). The steps ±(1, −1, −1) map to
(0, 0), giving a 1D fiber F ∼
= Z, while the remaining six steps map bijectively onto NT with
multiplicities (1, 1, 1). For Z4 , set π(x1 , x2 , x3 , x4 ) = (x1 + x3 , x2 + x3 ): ±e4 forms the 1D
fiber F ∼
= Z and the remaining six steps map onto NT with multiplicities (1, 1, 1). On F ∼
= Z,
K = 1 + U + D with U, D ∼ Geom(1 − p) i.i.d. has P(K = k) = kpk−1 (1 − p)2 . Truncating at
Kmax = 20 and placing all tail mass P(K > 20) conservatively at k = 1 gives K̃ ⪯st K. The
exact 6 × 6 monotone coupling onto qT = 8682409/25000000 holds with strict positive tail
margin 2.945 × 10−7 and is kernel-verified in Lean 4 (bcc_z4_dominates_tri).
2. FCC (p = 9667/50000 = 0.193340): Realize FCC = {(x, y, z) ∈ Z3 : x + y + z ≡ 0 (mod 2)}
with 12 steps (±1, ±1, 0) and permutations, and set π(x, y, z) = ( x−y+z
, x−y−z
). The steps
2
2
±(1, 1, 0) form a 1D fiber F ∼
= Z; the remaining 10 steps map onto NT with multiplicities (m1 , m2 , m2 ) = (1, 2, 2) (multiplicity 1 along ±(1, 1), multiplicity 2 along ±(1, 0) and
±(0, 1)). With Kmax = 20 and supercritical anisotropic parameters q1 = 243057/1000000,
q2 = 3977/10000 (kw_aniso_FCC), exact 2D-poset spanning-tree flows verify both (2, 3) and
(1, 4) cases in pure Fraction arithmetic.
12


3. D4 (4D FCC, p = 25369/250000 = 0.101476): Realize D4 = {x ∈ Z4 : 4i=1 xi ≡ 0
(mod 2)} with 24 steps (±1, ±1, 0, 0) and coordinate permutations, and set π(x1 , x2 , x3 , x4 ) =
3 +x4 x1 +x2 +x3 −x4
( x1 +x2 +x
,
). The six steps with x4 = 0 and x1 + x2 + x3 = 0 form a two2
2
dimensional triangular fiber F ∼
= T, while the remaining 18 steps map onto NT with uniform
multiplicities (3, 3, 3)! Inside F ∼
= T, the ball B2 (0) of radius 2 around the origin contains
1+6+12 = 19 distinct vertices and admits an edge-disjoint depth-2 spanning tree T19 ⊂ F whose
root has 6 children, each child ui having 2 distinct grandchildren (2ui and ui + ui+1 mod 6 ).
The open cluster size |C0T19 | ≤ |C0F | is an exact degree-18 polynomial convolution (zero
truncation!) of six i.i.d. subtrees Si ∈ {0, 1, 2, 3} with P(Si = 0) = 1 − p, P(Si = 1) = p(1 − p)2 ,
P(Si = 2) = 2p2 (1−p), P(Si = 3) = p3 . Its exact 6×6 coupling onto qT has margin 2.925×10−6
and is kernel-verified in Lean 4 (d4_dominates_tri).
P

4. Z5 , Z6 , Z7 , Z8 : No-fiber projections onto T(1, 2, 2) (Z5 , π(x) = (x1 + x4 + x5 , x2 + x3 + x4 + x5 ))
and T(2, 2, 2) (Z6 , π(x) = (x1 +x2 +x5 +x6 , x3 +x4 +x5 +x6 )) are kernel-verified directly via (12)
(kw_nofiber_Z5, kw_nofiber_Z6), giving 114163/500000 = 0.228326 and 1921/10000 =
0.192100. Adding a 1D fiber x7 on Z7 → T(2, 2, 2) (π(x) = (x1 + x2 + x5 + x6 , x3 + x4 + x5 + x6 ),
Kmax = 14) improves the un-enriched ceiling 0.168115 to 166659/1000000 = 0.166659. Adding
a 1D fiber x8 on Z8 → T(3, 2, 2) (π(x) = (x1 + x2 + x3 + x6 + x7 , x4 + x5 + x6 + x7 ), Kmax = 14,
q1 = 418477/1000000, q2 = 311/1000, exact 2D-poset flows) improves the un-enriched ceiling
0.148513 to 29649/200000 = 0.148245.
Theorem 4.3 (Certified Upper Bounds and Explicit Finite-d0 Borel-Fiber Benchmark). All finitedimensional upper bounds in Table 1 hold deterministically. Moreover, passing to the spanning
subgraph of Zd obtained by retaining dF = ⌊αd⌋ fiber coordinates (α = 214/625 = 0.3424),
partitioning 3mQ of the remaining coordinates into three equal groups of size mQ = ⌊(d − dF )/3⌋
projected onto the three axis classes of T, and ignoring the at most two leftover coordinates yields
the explicit-threshold elementary quotient-projection bound
12557
1.2557
=
for every d ≥ d0 = 5 × 106 ,
(15)
10000 d
d
strictly beating the un-enriched triangular projection ceiling 3 ln(1/(1 − qc (T))) ≈ 1.27990.
pbond
(Zd ) ≤
c

Proof. The finite-dimensional bounds follow immediately from Theorem 4.1, Lemma 4.2, and the
exact rational certificates verified by verify_zero_float.py and KernelCertificates.lean
(printed in full in Appendix A for BCC/Z4 , D4 , and FCC). For (15), set c∗ = 12557/10000,
α = 214/625, Kmax = 18, dF = ⌊αd⌋, and p = c∗ /d, with λ = 2αc∗ = 0.85990336 < 1 and
∗
dF stopped upon
β = 1−α
3 c . During breadth-first exploration of the origin’s open cluster C0 in Z
reaching Kmax + 1 = 19 vertices, at each exploration step j ≤ Kmax the popped vertex has 2dF
neighbors in ZdF , of which at most Kmax − 1 = 17 have been discovered so far; hence the number
Nj of fresh unvisited neighbors (measurable with respect to the exploration history before step j)
satisfies Nj ≥ Nfresh := 2dF − 17 ≥ 2αd − 19 almost surely. Thinning the Nj fresh edges to an
arbitrary subset of Nfresh fresh edges at every step j ≤ 18 couples min(|C0 |, 19) above the truncated
fd of a fixed-offspring Bin(Nfresh , c∗ /d) Galton–Watson tree (min(|C0 |, 19) ⪰st K
fd ).
total progeny K
2
∗
∗
∗
∗
By Le Cam’s inequality, dTV (Bin(Nfresh , c /d), Poisson(Nfresh c /d)) ≤ Nfresh (c /d) ≤ 2α(c )2 /d,
while dTV (Poisson(Nfresh c∗ /d), Poisson(λ)) ≤ |λ − Nfresh c∗ /d| ≤ 19c∗ /d. Summing over at most
fd and the truncated Borel(λ)
Kmax = 18 explored vertices, the total variation distance between K
k−1
law wk = (λk)k! e−λk (1 ≤ k ≤ 18, tail at 19) is at most
18 19c∗ + 2α(c∗ )2
449
εK (d) ≤
<
.
d
d


(d)

Meanwhile, for every k ≤ 19 and d ≥ 5 × 106 , the inter-fiber failure probability rk
c∗ /d)k⌊(d−dF )/3⌋ satisfies


(d)
rk ≤ exp

c∗ k
−
d


(1 − α)d
−1
3


∗

= e−βk ec k/d ≤ e−βk +
13

2c∗ k
38c∗
≤ e−βk +
.
d
d

= (1 −


By subadditivity of total variation for 5-fold product measures, conditional on K = k the joint law
(d)
of 5 independent Bernoulli(1 − rk ) edges stochastically dominates Bernoulli(1 − min(1, e−βk +
∗
⊗5
38c /d)) , which lies within total variation distance at most εE (d) ≤ 5 · 38c∗ /d < 239/d of
P55 j −1
Bernoulli(1 − e−βk )⊗5 . Using the unconditional rational inequality e−x <
for
j=0 x /j!
P18
ub
all x > 0, we compute exact rational upper bounds wk > wk (1 ≤ k ≤ 18, tail 1 − k=1 wkub
at k = 19, strictly stochastically decreasing K) and rkub > e−βk (decreasing open probabilities
1−rkub ). The resulting exact 6×6 rational coupling onto qT holds with verified minimum upper-tail
margin δ = 1.4814 × 10−4 > 1.48 × 10−4 . Because εK (d) + εE (d) < 688/d < 1.48 × 10−4 < δ
for every d ≥ 5 × 106 (688/(1.48 × 10−4 ) ≈ 4.65 × 106 ), every finite-d upper-tail sum satisfies
P5
P5
(d)
6
j=t µj >
j=t νj (qT ) for all t ∈ {1, . . . , 5} and all d ≥ 5 × 10 , proving (15).

5

Formal Verification in Lean 4.36.0 and Zero-Float Audit Architecture

Every quantitative claim in this paper rests on a three-tier verification chain eliminating floatingpoint rounding trust completely:
1. Pure-Init Lean 4.36.0 Formalization (lean/PercolationBounds/): Built with zero external dependencies (no Mathlib), zero sorry, zero Classical.choice, and zero native_decide
(Lean.ofReduceBool).
• CollatzWielandt.lean: proves Lemma 2.1 (subeigen_contraction, strict_power_lt).
• RebatedChords.lean:
proves
the
single-overlap
rebate
inequality
(rebated_single_overlap_bound), double-overlap dominance (double_overlap_bound),
site square-root ceiling soundness (site_sqrt_ceiling_sound), injectivity of (±ex )
shifts (shift_x_injective), and the two-endpoint pigeonhole core of Lemma 3.2(iv)
(edge_endpoint_pigeonhole_two, zero axioms).
• PosetCoupling.lean: proves Lemma 4.2 (monotone_coupling_upper_set_domination,
zero axioms) and kernel-checks all five Kesten–Wierman cubics (kw_isotropic_T,
kw_aniso_FCC, kw_aniso_Z8, kw_nofiber_Z5, kw_nofiber_Z6).
• KernelCertificates.lean: kernel-checks by decide the 22-state Z3 bond M = 4
certificate (z3_bond_m4_exponential_decay, p = 4271/20000) and the exact 1012 scaled 6 × 6 integer coupling matrices for BCC/Z4 (bcc_z4_dominates_tri) and D4
(d4_dominates_tri), together with triNuUB_valid_upper_bound.
• AuditAxioms.lean: compiles under lean -DwarningAsError=true, printing axioms for
all 17 exported theorems; every theorem depends solely on ∅ (11 theorems), {propext}, or
{propext, Quot.sound}.
2. Standalone Zero-Float Python Verifier (scripts/verify_zero_float.py): Audited
via Python AST inspection to contain exactly 0 floating-point literals, 0 float() calls, and
0 imports of math, numpy, scipy, or decimal. Independently verifies all 8 upper-bound
certificates in exact fractions.Fraction (including linear-time leaf-peeling reconstruction
of the 2D-poset flows for FCC and Z8 and 55-term rational Taylor bounds for the Borel
theorem), independently rebuilds the complete 22-state M = 4 Oh automaton from scratch
and checks bit-for-bit equality, and executes adversarial negative controls (corrupting p, V , and
poset monotonicity). A 9-test pytest -W error suite (tests/test_percolation_bounds.py)
additionally verifies all eight coordinate projections, the 19-vertex D4 fiber tree, and Γ16 invariance.
3. Exact 128-Bit Integer C++17 Certifier (cpp/certify_lower_bounds.cpp): Compiles
cleanly under -O3 -fopenmp -Wall -Wextra -Werror. Floating-point power iteration is used
exclusively as an untrusted oracle to locate a candidate rational p = A/B and integer vector
14


V ∈ NN
weight via exact integer ceilings (or exact
>0 ; final certification evaluates every transitionP
3
integer square-root ceiling for Z site) and checks e=(u→v) w(e)V (v) < S · V (u) for every
state u ∈ Sall in exact 128-bit integer arithmetic (__int128), reporting 0 violations across all
six automata.

6

Discussion and Open Frontiers

Our two-sided methodology exposes three natural directions for further quantitative sharpening:
1. Higher-memory geodesic automata and 2-step site witnesses: Scaling the rebated
(±ex ) automaton on Z3 bond from M = 11 (2.64 × 106 states, 0.22005) to M = 13–14 via
distributed out-of-core power iteration, or incorporating rebated (±ex ) turns on BCC and Z4
(which currently use pure chords only), should push pbond
(Z3 ) past 0.223 and tighten BCC,
c
4
FCC, and Z lower bounds substantially.
2. Two-dimensional slab fibers for upper bounds: Replacing our 1D fiber F ∼
= Z on BCC,
4
2
FCC, and Z by finite-width 2D ladders or Z subgraphs (analogous to our 19-vertex depth-2
T-fiber tree on D4 ) would further lower upper bounds on BCC and Z4 toward 0.24, while on
Z3 itself improving Yu–Wierman’s 0.347297 remains a challenging open problem because T is
the unique 6-regular planar lattice.
3. Transfer to Fortuin–Kasteleyn random-cluster and Potts models: For Fortuin–
Kasteleyn random-cluster measures FK(p, q) with q ≥ 1, the Holley/FKG stochastic comparison
inequalities bound every conditional edge-open probability between peff = p/(p + q(1 − p)) and
p, so our Bernoulli lower and upper bounds transfer immediately as conservative envelopes via
pcond ≤ p and peff respectively. Because Step 2 of Theorem 4.1 relies essentially on conditional
independence of fresh inter-fiber edges, sharpening beyond the Bernoulli envelope for q > 1
remains an open problem requiring conditional Holley domination across correlated fibers.
Computational and AI Assistance Disclosure. All mathematical proofs, exact rational/integer certificates, and formal Lean 4.36.0 derivations were developed and audited with
automated computer-algebra and AI-assisted research tooling running on dedicated Linux hardware; every theorem and numerical certificate is independently verifiable from first principles via
the open-source MIT repository cited on page 1 without relying on any unverified heuristic or
floating-point output.

A

Hand-Checkable Exact Upper-Bound Coupling Certificates

To enable direct hand verification of our upper bounds solely from this manuscript (complementing
Table 2 on the lower-bound side), Table 4 prints the complete 1012 -scaled integer marginals and
bidiagonal 6 × 6 monotone coupling matrices verified in Lean 4 (bccCouplingT and d4CouplingT),
and Table 5 prints the complete 2D-poset spanning-tree transport plans for FCC (p = 9667/50000).

References
[1] M. Aizenman and D. J. Barsky, Sharpness of the phase transition in percolation models,
Comm. Math. Phys. 108 (1987), 489–526.
[2] N. Ball, Rigorous confidence intervals on critical thresholds in 3 dimensions, J. Stat. Phys.
156 (2014), 574–585.
[3] N. Clisby, Calculation of the connective constant for self-avoiding walks via the pivot algorithm,
J. Phys. A: Math. Theor. 46 (2013), 245001.
15


Table 4: Exact 1012 -scaled integer marginals ( = 1012 ) and all 11 nonzero entries of the
lower-triangular monotone coupling matrices T (a, b) (a ≥ b) certifying pbond
(BCC), pbond
(Z4 ) ≤
c
c
6
bond
274541/10 (bccCouplingT) and pc (D4 ) ≤ 25369/250000 (d4CouplingT) against νub (T) at
qT = 8682409/25000000. Every row sum equals µlb (a) and every column sum equals νub (b)
identically.
P

j
0
1
2
3
4
5

νub (j) (T) µlb (j) (BCC/Z4 )
118,462,303,537
315,162,382,245
335,388,808,809
178,456,661,410
47,477,404,083
5,052,439,916

118,462,009,048
261,465,346,311
277,036,271,155
199,902,060,583
107,553,798,530
35,580,514,373

µlb (j) (D4 )

(a, b) : TBCC (a, b)

(a, b) : TD4 (a, b)

118,459,378,910
(0, 0) : 118,462,009,048
(0, 0) : 118,459,378,910
261,893,544,472
(1, 0) : 294,489; (1, 1) : 261,465,051,822
(1, 0) : 2,924,627; (1, 1) : 261,890,619,845
278,613,303,261 (2, 1) : 53,697,330,423; (2, 2) : 223,338,940,732 (2, 1) : 53,271,762,400; (2, 2) : 225,341,540,861
201,689,998,409 (3, 2) : 112,049,868,077; (3, 3) : 87,852,192,506 (3, 2) : 110,047,267,948; (3, 3) : 91,642,730,461
106,688,681,088 (4, 3) : 90,604,468,904; (4, 4) : 16,949,329,626 (4, 3) : 86,813,930,949; (4, 4) : 19,874,750,139
32,655,093,860
(5, 4) : 30,528,074,457; (5, 5) : 5,052,439,916
(5, 4) : 27,602,653,944; (5, 5) : 5,052,439,916

Table 5: Complete 2D-poset spanning-tree monotone transport plans for FCC (p = 9667/50000 =
0.193340, q1 = 243057/106 , q2 = 3977/104 , Kmax = 20). Every arc (r1 , r2 ) → (s1 , s2 ) satisfies
r1 ≥ s1 ∧ r2 ≥ s2 ; exact arbitrary-precision Fraction values (shown to 8 decimals) are uniquely
recovered from these 23 and 19 tree arcs by leaf-peeling in verify_zero_float.py (minimum
arc flows 5.50 × 10−6 and 2.00 × 10−5 ).
Case (n1 , n2 ) = (2, 3) (23 arcs on 12 + 12 states)
Arc
Flow Arc
Flow

Case (n1 , n2 ) = (1, 4) (19 arcs on 10 + 10 states)
Arc
Flow Arc
Flow

(0, 0) → (0, 0) 0.12518315
(0, 1) → (0, 1) 0.22450568
(0, 2) → (0, 2) 0.15594174
(0, 3) → (0, 0) 0.00000550
(0, 3) → (0, 1) 0.02348133
(0, 3) → (0, 2) 0.00780462
(0, 3) → (0, 3) 0.01712530
(1, 0) → (1, 0) 0.06541958
(1, 1) → (1, 0) 0.00571640
(1, 1) → (1, 1) 0.12661976
(1, 2) → (1, 1) 0.01125342
(1, 2) → (1, 2) 0.10515904

(0, 0) → (0, 0)
(0, 1) → (0, 0)
(0, 1) → (0, 1)
(0, 2) → (0, 1)
(0, 2) → (0, 2)
(0, 3) → (0, 2)
(0, 3) → (0, 3)
(0, 4) → (0, 3)
(0, 4) → (0, 4)
(1, 0) → (1, 0)

(1, 3) → (0, 3)
(1, 3) → (1, 0)
(1, 3) → (1, 3)
(2, 0) → (2, 0)
(2, 1) → (1, 1)
(2, 1) → (2, 0)
(2, 2) → (2, 0)
(2, 2) → (2, 1)
(2, 2) → (2, 2)
(2, 3) → (2, 1)
(2, 3) → (2, 3)

0.01891540
0.00926104
0.02314558
0.00941565
0.02138579
0.00221980
0.00127243
0.01068188
0.01688346
0.01488742
0.00371606

0.09959268
0.00002000
0.23318102
0.00976627
0.22177972
0.03880643
0.09236019
0.02235021
0.01893588
0.02559046

(1, 1) → (1, 0)
(1, 1) → (1, 1)
(1, 2) → (0, 1)
(1, 2) → (1, 1)
(1, 2) → (1, 2)
(1, 3) → (1, 2)
(1, 3) → (1, 3)
(1, 4) → (1, 2)
(1, 4) → (1, 4)

0.00639551
0.05974438
0.02015059
0.02473725
0.03544964
0.02566645
0.03683390
0.02255902
0.00608038

[4] R. Fitzner and R. van der Hofstad, Mean-field behavior for nearest-neighbor percolation in
d > 10, Electron. J. Probab. 22 (2017), 1–65.
[5] A. Georgakopoulos and C. Panagiotis, On the exponential growth rates of lattice animals and
3
interfaces, Combin. Probab. Comput. 32 (2023), 912–955 (establishing psite
c (Z ) > 0.2522).
[6] G. Grimmett, Percolation, 2nd ed., Grundlehren der mathematischen Wissenschaften 321,
Springer-Verlag, Berlin, 1999.
[7] J. M. Hammersley, Percolation processes: Lower bounds for the critical probability, Ann.
Math. Statist. 28 (1957), 790–795.
[8] T. Hara and G. Slade, Mean-field critical behaviour for percolation in high dimensions, Comm.
Math. Phys. 128 (1990), 333–391; see also The self-avoiding-walk and percolation critical
points in high dimensions, Combin. Probab. Comput. 4 (1995), 197–215.
[9] H. Kesten, The critical probability of bond percolation on the square lattice equals 1/2, Comm.
Math. Phys. 74 (1980), 41–59.
[10] H. Kesten, Percolation Theory for Mathematicians, Birkhäuser, Boston, 1982.
[11] C. D. Lorenz and R. M. Ziff, Precise determination of the bond percolation thresholds and
finite-size scaling corrections for the sc, fcc, and bcc lattices, Phys. Rev. E 57 (1998), 230–236.
[12] M. V. Menshikov, Coincidence of critical points in percolation problems, Soviet Math. Dokl.
33 (1986), 856–859.
16


[13] S. Mertens and C. Moore, Percolation thresholds and Fisher exponents in hypercubic lattices,
Phys. Rev. E 98 (2018), 022120 (arXiv:1806.08067).
[14] A. Pönitz and P. Tittmann, Improved upper bounds for self-avoiding walks in Zd , Electron.
J. Combin. 7 (2000), R21 (proving µ(Z3 ) ≤ 4.7387, hence 1/µ(Z3 ) ≥ 0.211028).
[15] Z. Qiu, Upper and lower bounds for the critical point of the three-dimensional Ising model,
preprint (November 2026); refines Fisher’s self-avoiding-walk argument and obtains µ(Z3 ) ≤
4.73195 (1/µ(Z3 ) ≥ 0.21133) as a by-product.
[16] O. Riordan and M. Walters, Rigorous confidence intervals for critical probabilities, Phys.
Rev. E 76 (2007), 011110.
[17] J. Wang, Z. Zhou, W. Zhang, T. M. Garoni, and Y. Deng, Bond and site percolation in three
dimensions, Phys. Rev. E 87 (2013), 052107.
[18] J. C. Wierman, Bond percolation on honeycomb and triangular lattices, Adv. in Appl. Probab.
13 (1981), 298–313.
[19] Z. Xun and R. M. Ziff, Precise bond percolation thresholds on several four-dimensional
lattices, Phys. Rev. Research 2 (2020), 013067 (arXiv:1910.11408).
[20] G. Yu and J. C. Wierman, An upper bound for the bond percolation threshold of the cubic
lattice by a growth process approach, J. Appl. Probab. 58 (2021), 677–692.

17
