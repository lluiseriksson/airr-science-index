# An Improved Upper Bound B <= 121/200 for the Erdos Maximum-Term Constant via Coupled Multi-Jump Duality and Directed Transition-Graph Contraction

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4NTVARGKZC8BJR9C/](https://airr.science/papers/ARR-2026-4NTVARGKZC8BJR9C/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4NTVARGKZC8BJR9C/ARR-2026-4NTVARGKZC8BJR9C-v7.pdf](https://airr.science/papers/ARR-2026-4NTVARGKZC8BJR9C/ARR-2026-4NTVARGKZC8BJR9C-v7.pdf)
- **AIRR Identifier:** `ARR-2026-4NTVARGKZC8BJR9C` (`v7`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** math.CV, Mathematical Analysis, Combinatorics
- **Keywords:** Erdos Problem 513, Clunie-Hayman constant, maximum term of entire functions, Tao C_51, multi-jump trigonometric duality, polar-grouped four-jump duality, directed transition-graph contraction, exact rational certificates, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** Open Access
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264ntvargkzc8bjr9c.v7](https://n2t.net/ark:/77985/a1arr20264ntvargkzc8bjr9c.v7)

## How to Cite

> Lluis Eriksson (2026). An Improved Upper Bound B <= 121/200 for the Erdos Maximum-Term Constant via Coupled Multi-Jump Duality and Directed Transition-Graph Contraction. AIRR.SCIENCE, ARR-2026-4NTVARGKZC8BJR9C (v7). https://airr.science/papers/ARR-2026-4NTVARGKZC8BJR9C/

```bibtex
@article{arr_2026_4ntvargkzc8bjr9c,
  author  = {Lluis Eriksson},
  title   = {{An Improved Upper Bound B <= 121/200 for the Erdos Maximum-Term Constant via Coupled Multi-Jump Duality and Directed Transition-Graph Contraction}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4NTVARGKZC8BJR9C (v7)},
  url     = {https://airr.science/papers/ARR-2026-4NTVARGKZC8BJR9C/},
}
```

## Abstract

Let f(z) = sum_{n=0}^infty a_n z^n be a transcendental entire function, with maximum modulus M(r,f) = max_{|z|=r} |f(z)| and maximum term mu(r,f) = max_{n>=0} |a_n| r^n. The Erdos maximum-term constant (Erdos Problem #513; Tao Optimization Problem C_51) is B:= sup_f liminf_{r->infty} mu(r,f)/M(r,f). We prove the strict rational upper bound B <= 121/200 = 0.60500 (gamma_0 = 200/121 ~ 1.65289256), reducing the remaining gap above 0.58508 by 43.0% relative to 31/50 = 0.62000 and by 61.3% relative to Clunie-Hayman's 2/pi. The proof is self-contained from Clunie-Hayman's jump-radius framework and rests on five structural pillars: (i) a mutually exclusive jump-step trichotomy reducing all non-monotone sequences via liminf q_k to unilateral p < q boundaries and all monotone unbounded sequences q_k -> infty (including mixed-ratio sequences) to the same boundary caps via reverse-Q_5 duality and an exact |w| <= 564/1000 cap with fine (-1,2) bound beta_(-1,2)^fine <= 0.505891; (ii) uniform-in-phase-invariant Q_4/Q_5 algebraic duality over T^2 coupled with an exact resonant remainder Delta_res(p,q) (resolving 109 of 147 resonant coprime pairs algebraically, including all q_red = 1 integer multiples s = mq with sharp certified bounds beta_(2,1) <= 0.734193, beta_(3,1) <= 0.612636, beta_(4,1) <= 0.559555) and exact Pythagorean sectorization with direct single-polynomial Re(b(3)) bounds for tripling transitions; (iii) an exact doubling transition identity (b(2) = uv, b(3) = u^2, |b(4)| <= beta_{(3,2)} |u|^3) with 4D box-to-disc elimination closing all length-1 chains; (iv) a polynomial two-jump coupled duality identity <G_{k_0+1}, T_1> + <G_{k_0}, T_2> (860 witnesses) augmented in the hardest doubling-doubling core near w ~ -1/3 by a polar-grouped scale-invariant three-jump (496 witnesses, 11,004 leaves) and four-jump (18,814 witnesses, 451,030 leaves) coupled duality over (G_{k_0-1}, G_{k_0}, G_{k_0+1}, G_{k_0+2}) under the exact certified beta_(2,1) cap eliminating all 4D (u,v) grids via an exact AM-GM polar unit-vector bound; and (v) a three-stage adaptive directed transition-graph Disc-8 contraction (999 polynomials) collapsing all chains of length L >= 3 and all infinite chains to zero surviving edges. Every numerical inequality is certified in exact rational arithmetic (Q) and independently verified across four engines (release tag v7.0.0, verification commit ea5ab88): an AST-(0,0,0,0) zero-float Python verifier, an independent 35-digit mpmath.iv interval verifier, a 19-test adversarial pytest suite (17 negative controls M01-M17), and a standalone choice-free Init-only Lean 4.36.0 kernel formalization (-DwarningAsError=true, 16/16 audited theorems with zero sorryAx, zero Classical.choice, and zero native_decide).

## Full Text

An Improved Upper Bound B ≤ 121/200 for the Erdős
Maximum-Term Constant via Coupled Multi-Jump
Duality and Directed Transition-Graph Contraction
Lluis Eriksson
December 12, 2026

Abstract
P∞

Let f (z) =
be a transcendental entire function, with maximum modulus
n=0 an z
M (r, f ) = max|z|=r |f (z)| and maximum term µ(r, f ) = maxn≥0 |an |rn . The Erdős maximumterm constant (Erdős Problem #513; Tao Optimization Problem C51 ) is
n

B := sup lim inf
f

r→∞

µ(r, f )
,
M (r, f )

taken over all transcendental entire functions. Following Clunie and Hayman (1964, B ≤ 2/π ≈
0.63662), Tomar (2026, B ≤ 0.63005), and Uma (December 2026, B ≤ 31/50 = 0.62000), the
open gap above the best known lower bound 0.5850788 . . . was [0.58508, 0.62000].
We prove the strict rational upper bound


121
200
B ≤
= 0.60500
γ0 :=
≈ 1.65289256 ,
200
121
reducing the remaining gap above 0.58508 by 43.0% relative to 31/50 = 0.62000 (and by
61.3% relative to Clunie–Hayman’s 2/π). The proof is self-contained from Clunie–Hayman’s
jump-radius framework and rests on five structural pillars: (i) a mutually exclusive jump-step
trichotomy reducing all non-monotone sequences via lim inf qk to unilateral p < q boundaries
and all monotone unbounded sequences qk → ∞ (including mixed-ratio sequences) to the same
boundary caps via reverse-Q5 duality and an exact |w| ≤ 564/1000 cap on eventually puredoubling chains; (ii) uniform-in-phase-invariant Q4 /Q5 algebraic duality over T2 coupled with
an exact resonant remainder ∆res (p, q) and exact Pythagorean sectorization (including a direct
single-polynomial Re(b(3)) bound for tripling transitions); (iii) an exact doubling transition
identity (b(2) = uv, b(3) = u2 , |b(4)| ≤ β(3,2) |u|3 ) with 4D box-to-disc elimination closing all
length-1 chains; (iv) a polynomial two-jump coupled duality identity ⟨Gk0 +1 , T1 ⟩ + ⟨Gk0 , T2 ⟩
augmented in the hardest doubling–doubling core near w ≈ −1/3 by a polar-grouped scaleinvariant four-jump coupled duality over (Gk0 −1 , Gk0 , Gk0 +1 , Gk0 +2 ) that eliminates all fourdimensional (u, v) grids via an exact AM–GM polar unit-vector bound; and (v) a three-stage
adaptive directed transition-graph Disc-8 contraction collapsing all chains of length L ≥ 3 and
all infinite chains to zero surviving edges.
Every numerical inequality is certified in exact rational arithmetic (Q) via Machin’s formula, outward-rounded integer trigonometric tables (D = 220 ), AM–GM L1 upper bounds,
and piecewise Bernstein positivity, and independently verified by (a) a zero-float Python
standard-library verifier (AST-audited (0, 0, 0, 0)), (b) an independent 35-digit mpmath.iv
interval verifier, (c) an adversarial mutation suite (pytest -W error, 19 tests including 17
negative controls), and (d) a standalone choice-free Init-only Lean 4.36.0 kernel formalization
(-DwarningAsError=true, 16/16 audited theorems with zero sorry, zero Classical.choice,
and zero native_decide) verifying the core algebraic inequalities, graph-pruning soundness,
and kernel-decided certificate artifacts. All artifacts and green CI logs are archived under MIT
license at https://github.com/lluiseriksson/erdos513-maxterm-transition-duality.

1


1

Introduction

n
For a transcendental entire function f (z) = ∞
n=0 an z , the ratio µ(r, f )/M (r, f ) compares the
largest single Taylor term on |z| = r to the maximum modulus on the same circle. Whenever
two distinct Taylor indices√tie for the maximum term at a jump√radius rk , Parseval’s identity
yields M (rk , f )/µ(rk , f ) ≥ 2, so lim inf r→∞ µ(r, f )/M (r, f ) ≤ 1/ 2 ≈ 0.70711. Erdős posed the
problem of determining the sharp constant

P

B =

sup

lim inf

f transcendental entire r→∞

µ(r, f )
M (r, f )

(Problem #513 in Bloom’s Erdős Problems [3]; Constant C51 in Tao’s Optimization Problems [4]).
Clunie and Hayman [2] proved 1/2 < B ≤ 2/π ≈ 0.63662 using a single-radius Fourier test
polynomial at a jump radius, refining earlier work of Gray and Shah [1]. Explicit constructions of
structured power series [1, 2, 4] yield the best known lower bound B ≥ 0.5850788196744. Recent
preprints recorded in [3, 4] report improvements to B ≤ 0.63005 [5] and B ≤ 31/50 = 0.62000 [6].
Our proof of B ≤ 121/200 = 0.60500 is completely self-contained from Clunie–Hayman’s jumpradius framework and does not rely on any 2026 preprint. Table 1 summarizes the progression.
Table 1: Historical upper bounds on the Erdős maximum-term constant B (best lower bound
0.5850788 . . . ).
Reference

Year

Parseval (trivial)
Clunie–Hayman [2]
Tomar [5]
Uma [6]
Present work

—
1964
2026
Dec 2026
Dec 2026

Upper Bound on B
√
1/ 2 ≈ 0.70711
2/π ≈ 0.63662
0.63005
31/50 = 0.62000
121/200 = 0.60500

γ0 = 1/B

Gap to 0.58508

1.41421
1.57080
1.58718
1.61290
1.65289

0.12203
0.05154
0.04497
0.03492
0.01992

Theorem 1.1 (Main Theorem). For every transcendental entire function f ,
lim inf
r→∞

µ(r, f )
121
≤
= 0.60500.
M (r, f )
200

Equivalently, setting γ0 := 200/121, there is no transcendental entire function f and radius R0 > 0
such that M (r, f )/µ(r, f ) ≤ γ0 for all r ≥ R0 .

1.1

Conceptual Barriers and Architecture of the Proof

Assume for contradiction that a transcendental entire function f (z) =
M (r, f ) ≤ γ0 µ(r, f )

for all r ≥ R0 ,

γ0 =

P∞

n=0 an z

n satisfies

200
.
121

(1)

At each jump radius rk ≥ R0 , two Taylor indices nk < nk+1 tie for µ(rk , f ). Rescaling and rotating
P
yields a periodic function Gk (θ) = j∈Z ck (j)eijθ with ck (0) = ck (qk ) = 1 (qk := nk+1 − nk ),
|ck (j)| ≤ 1, and ∥Gk ∥L∞ (T) ≤ γ0 . Throughout this paper we adopt the uniform bilinear pairing
P
P
convention: for any trigonometric polynomial T (θ) = j∈Z tj eijθ (or T (θ) = j t(j)eijθ ),
1
|⟨Gk , T ⟩| :=
2π

Z 2π
0

Gk (θ) T (−θ) dθ =

X

ck (j) tj ≤ γ0 ∥T ∥L1 (T)

(2)

j∈Z

2π
1
(and in particular Re⟨Gk , T ⟩ ≤ γ0 ∥T ∥L1 (T) ), where ∥T ∥L1 (T) := 2π
0 |T (θ)| dθ = ∥T (−·)∥L1 (T) .
Single-jump duality plateaus near B ≈ 0.620 because near the real-negative transition ratio

R

2


w ≈ −5/16, a length-2 chain 1 + eiθ + we−iθ + bR (2)e2iθ + . . . balances its harmonics unless adjacent
jump radii are coupled directly.
Our proof refutes (1) for every possible jump-step sequence (qk ) through five pillars:
1. Pillar 1 (Complete Jump-Step Trichotomy, Section 2): Every sequence qk ∈ Z≥1
is either (a) not eventually non-decreasing, (b) eventually constant, or (c) eventually nondecreasing and unbounded. In (a), taking the tail minimum m∗ after a strict drop qk1 −1 > qk1
produces a maximal m∗ -run flanked on both sides by strictly larger steps q > m∗ . In (c),
reverse-Q5 duality and an exact |w| ≤ 564/1000 monotone doubling cap prove that every late
run satisfies the exact same boundary caps as (a).
2. Pillar 2 (Universal Q4 /Q5 Algebraic Duality & Tripling Sectorization, Section 3):
For all single-term and non-doubling boundaries, degree-4 and degree-5 even polynomials
Qd (s2 ) ≥ s integrated algebraically over T2 uniformly in the phase invariant ψ, together with
an exact resonant remainder ∆res (p, q), close 109 of 147 resonant coprime pairs (including all
qred = 1 integer multiples s = mq) with zero trigonometric grids. The remaining 38 small-q
hard pairs, plus (2, 3) joint bounds, a fine (−1, 2) cap, and direct single-polynomial Re(b(3))
bounds on 8 exact Pythagorean tripling sectors, are certified in exact Q.
3. Pillar 3 (Doubling 4D Elimination & L = 1 Closure, Section 4): For doubling
transitions (q = 2p), b(2) = uv, b(3) = u2 , |u| ≤ β(−1,2) = 0.51371, and |b(4)| ≤ β(3,2) |u|3 .
Eliminating infeasible 4D boxes in Q1 × [−1, 1]2 down to 5,762 surviving h = 1/32 boxes and
enclosing them in 463 fine and 149 coarse exact disc clusters closes all length-1 chains.
4. Pillar 4 (Coupled Two-Jump & Polar-Grouped Four-Jump Duality for L = 2
Closure, Section 5): Pairing T1 , T2 directly against Gk0 +1 , Gk0 yields a pure polynomial
inequality in w (no |w| division, no square roots); in the hardest doubling–doubling core
near w ≈ −1/3, coupling all four consecutive jumps (Gk0 −1 , Gk0 , Gk0 +1 , Gk0 +2 ) with exact
AM–GM polar sign-grouping eliminates the intermediate vR , vL harmonics identically without
any 4D (u, v) grid, closing all 213 alive h = 1/32 boxes across an exact upper half-plane dyadic
quadtree (area = 2).
5. Pillar 5 (Three-Stage Directed Transition-Graph Disc-8 Contraction, Section 6):
All chains of length L ≥ 3 and all infinite chains correspond to valid paths in a finite
directed transition graph over a full-plane quadtree (area = 4). Three adaptive stages
(423 → 74 → 296 → 4 → 16 → 0 boxes) collapse the graph to zero surviving edges.

2

Pillar 1: Normalized Jump Systems and Complete Step-Size
Trichotomy

Let 0 ≤ n0 < n1 < n2 < . . . be the central indices of f , with jump radii 0 < r0 < r1 < · · · → ∞
and step sizes qk := nk+1 − nk ∈ Z≥1 . At each rk ≥ R0 , pick αk ∈ R so that ank (rk eiαk )nk and
ank+1 (rk eiαk )nk+1 have equal argument, and define
ck (j) :=

ank +j (rk eiαk )nk +j
,
ank (rk eiαk )nk

Gk (θ) :=

X

ck (j)eijθ .

j∈Z

Then ck (0) = ck (qk ) = 1, |ck (j)| ≤ 1 for all j, ∥Gk ∥L∞ (T) ≤ γ0 , and Parseval’s identity yields
X

|ck (j)|2 ≤ γ02 − 2 =

j ∈{0,q
/
k}

10718
=: Plim .
14641

(3)

Notice also an exact coefficient-level reflection symmetry: for any normalized jump Gk with step
qk , the reflected series
e k (θ) := eiqk θ Gk (−θ) =
G

X
j∈Z

3

ck (qk − j) eijθ

(4)


ek∥ ∞
satisfies ∥G
L (T) = ∥Gk ∥L∞ (T) ≤ γ0 , c̃k (0) = ck (qk ) = 1, and c̃k (qk ) = ck (0) = 1. Applied
simultaneously to a finite chain (Ga , . . . , Gb ) of consecutive normalized jumps, (4) reverses the
chain order (L ↔ R) while preserving all transition ratios and ∥Gk ∥L∞ ≤ γ0 , without altering the
underlying entire function f .

Lemma 2.1 (Exact Transition Shift Identity and Newton-Tail Recurrence). Let rk−1 < rk be
consecutive jump radii with steps p = qk−1 and q = qk , ratio ρ := rk−1 /rk ∈ (0, 1), and relative
rotation ω := ei(αk−1 −αk ) . Then for every j ∈ Z,
ck−1 (p + j) = ck (j) (ρω)j ,

ck (−p − j) = ck−1 (−j) (ρω)p+j .

(5)

In particular:
(a) Evaluating (5) at j = −p gives 1 = ck−1 (0) = ck−1 (p − p) = ck (−p)(ρω)−p , so (ρω)p = ck (−p).
Rescaling the index lattice by p (so p = 1 in lattice units) and writing u := ck (−1) gives
bR (m) := ck−1 (m) = um−1 ck (m − 1) for all m ≥ 2 (specifically bR (2) = uv, bR (3) = u2 y,
bR (4) = u3 w4 where v = ck (1), y = ck (2), w4 = ck (3)). Symmetrically, at a left boundary
qk−1 = q > p = 1 = qk , bL (m) := ck (−(m − 1)) satisfies bL (m) = ũm−1 ck−1 (q − (m − 1)) with
ũ = ck−1 (q + 1) (which maps to ck−1 (−1) under the exact coefficient reflection (4)).
(b) Along two consecutive 1-step jumps (qk−1 = qk = 1), setting zk−1 := ck−1 (2) = ck (−1) yields
the exact Newton-tail recurrence
m
ck (−m) = ck−1 (−(m − 1)) zk−1
,

m
ck−1 (m + 1) = ck (m) zk−1

(m ≥ 2).

(6)

(c) At a reverse-ordered step increase p = qk−1 < q = qk , setting r := q−p ≥ 1 gives |ck−1 (p+q)| =
ρq and
|ck (−mq)| = |ck−1 (−(mq − p))| ρmq = |ck−1 (−(mq − p))| |ck−1 (p + q)|m

(m ≥ 1). (7)

nk +j
nk
Proof. Directly from ank +j rk−1
/(ank rk−1
) = (ank +j rknk +j /(ank rknk ))(rk−1 /rk )j and nk = nk−1 + p,
inserting the unit-modulus phase normalizations yields (5). Evaluating (5) at j = −p gives
1 = ck−1 (0) = ck (−p)(ρω)−p , so (ρω)p = ck (−p); substituting p = 1 yields (a) and (b). For (c),
evaluating (5) at j = q gives |ck−1 (p + q)| = |ck (q)|ρq = ρq , and evaluating at j = −mq gives
|ck (−mq)| = |ck−1 (p − mq)|ρmq .

Theorem 2.2 (Pillar 1: Complete Jump-Step Trichotomy). Let (qk )k≥k0 ⊂ Z≥1 be the jump-step
sequence of f for all jump radii rk ≥ R0 (with rk0 ≥ R0 ). Then exactly one of the following three
mutually exclusive cases holds:
(i) Non-monotone tail: There exists k1 > k0 with qk1 −1 > qk1 . Setting m∗ := minj≥k1 qj ≤
qk1 < qk1 −1 and a := min{j ≥ k1 : qj = m∗ }, the maximal contiguous m∗ -run [a, b] starting at
a has length L ∈ Z≥1 ∪ {∞}, satisfies qa−1 > m∗ , and (if L < ∞) satisfies qb+1 > m∗ .
(ii) Non-decreasing, eventually constant tail: qk ≤ qk+1 for all k ≥ k0 , and (qk )k≥k0 is
bounded. Hence there exist K0 ≥ k0 and m∗ ∈ Z≥1 such that qk = m∗ for all k ≥ K0 (a
right-infinite m∗ -chain, whose tail requires no left-boundary hypothesis in Pillar 5 because
every vertex along k > K0 has an in-chain predecessor and successor).
(iii) Non-decreasing, unbounded tail: qk ≤ qk+1 for all k ≥ k0 and qk → ∞. Decompose
{k ≥ k0 } into maximal constant runs Rm = [am , bm ] of step size Qm (Q1 < Q2 < · · · → ∞)
and finite length Lm ≥ 1. Every run Rm (m ≥ 2) has a unilateral right boundary Qm+1 > Qm ,
and one of the following two exhaustive subcases occurs:

4


• Subcase (iii-a) (Infinitely many non-doubling jumps): There exist infinitely many
m ≥ 2 with Qm /Qm−1 ̸= 2. For any such m ≥ 2, the left boundary of Rm obeys
|cam (−Qm )| ≤ Mnon2,gen = 0.148930, |cam (−2Qm )| ≤ b3,main = 0.069556, |cam (−3Qm )| ≤
4
b4,std = 0.045912, and |cam (−4Qm )| ≤ βmax
= 0.104112, and moreover satisfies the exact
terminal-leaf split of G_std into GenA and GenB (Table 3).
• Subcase (iii-b) (Eventually pure doubling): There exists M0 ≥ 1 such that Qm =
2Qm−1 for all m > M0 (covering both globally doubling and mixed sequences with finitely
many non-doubling ratios). Then for every m ≥ M0 + 2, Rm has doubling right boundary
564
fine )2 = 0.144342 <
Qm+1 = 2Qm and its left boundary obeys |cam (−Qm )| ≤ 1000
(β(−1,2)
fine )4 = 0.065498 <
uG (Suv,gen − uG ) = 0.144823 < Mnon2,gen , |cam (−2Qm )| ≤ (β(−1,2)
fine )6 = 0.016763 < b
b3,main = 0.069556, |cam (−3Qm )| ≤ (β(−1,2)
4,std = 0.045912, and
fine
8
4
4
|cam (−4Qm )| ≤ (β(−1,2) ) = 0.004290 < uG := (9/20) = 0.041006, placing it strictly
inside GenA, GenB, G_std, ANY_ND, and ANY_ALL.
Consequently, in every case, rescaling the lattice by m∗ (or Qm ) produces a maximal 1-step run of
length L ∈ {1, 2, 3, . . . , ∞} whose boundaries satisfy the hypotheses of Pillars 2–5.
Proof. Because (qk )k≥k0 ⊂ Z≥1 , either there exists k1 > k0 with qk1 −1 > qk1 (Case (i)), or qk ≤ qk+1
for all k ≥ k0 , in which case (qk ) is either bounded and hence eventually constant (Case (ii)) or
unbounded (Case (iii)). Thus (i)–(iii) are mutually exclusive and exhaustive. In (i), well-ordering
of Z≥1 guarantees m∗ = minj≥k1 qj is attained; minimality of a gives qa−1 > m∗ , and maximality
of [a, b] gives qb+1 > m∗ when L < ∞.
In (iii), the dichotomy between infinitely many indices m ≥ 2 with Qm /Qm−1 ̸= 2 (Subcase (iiia)) and finitely many such indices (Subcase (iii-b), giving M0 such that Qm = 2Qm−1 for all
m > M0 ) is exhaustive. Consider any run Rm = [am , bm ] (m ≥ 2) preceded by step p′ = Qm−1 <
Qm = q ′ . Let g = gcd(p′ , q ′ ), p = p′ /g, q = q ′ /g (1 ≤ p < q, gcd(p, q) = 1). By (7), with
′
ρ := ram −1 /ram we have ρq = |cam −1 (p′ + q ′ )| and
|cam (−q ′ )| = |cam −1 (−(q ′ − p′ ))| |cam −1 (p′ + q ′ )|,
|cam (−rq ′ )| = |cam −1 (−(rq ′ − p′ ))| |cam −1 (p′ + q ′ )|r

(r ≥ 1).

In particular, for any (p, q) ∈
/ {(1, 2), (1, 3)} with 1 ≤ p < q and gcd(p, q) = 1, the reduced pair
of (p′ + q ′ , p′ ) is (p + q, p): if p ≥ 2 then qred = p ≥ 2 and p + q ∈
/ {0, p, p/2}, while if p = 1 then
q ≥ 4 yields (q + 1, 1) with q + 1 ≥ 5 (specifically (5, 1), (6, 1), (7, 1) certified algebraically with
∆res = 0 in Pillar 2, and q + 1 ≥ 8 non-resonant in Q4 ). Hence Pillar 2’s single-term bound gives
|cam −1 (p′ + q ′ )| ≤ βmax = 0.568035 unconditionally, yielding the b(5)-level left-boundary bound
′

4
|cam (−4q ′ )| ≤ ρ4q = |cam −1 (p′ + q ′ )|4 ≤ βmax
= 0.104112.

In Subcase (iii-a), pick any m ≥ 2 with (p, q) ̸= (1, 2). If (p, q) = (1, 3), then |cam (−p′ )| ≤
′
u13 = 0.52400 by Pillar 2 (tripling_13_u), so ρq = |cam (−p′ )|3 ≤ u313 = 0.14388 < Mnon2,gen ,
|cam (−2q ′ )| ≤ u613 = 0.02070 < b3,main , |cam (−3q ′ )| ≤ u913 = 0.00298 < b4,std , and |cam (−4q ′ )| ≤
4
u12
13 = 0.00043 < βmax .
′
′
′
′
′
If (p, q) ∈
/ {(1, 2), (1, 3)}, let Tr (θ) = a(1+eip θ )+u1 ei(p +q )θ +u2 e−i(rq −p )θ (r ∈ {1, 2, 3}) paired
against Gam −1 via (2), where u1 , u2 ∈ T align phases with cam −1 (p′ + q ′ ) and cam −1 (−(rq ′ − p′ )),
yielding 2a + |cam −1 (p′ + q ′ )| + |cam −1 (−(rq ′ − p′ ))| ≤ γ0 ∥Tr ∥L1 (T) . Multiplying by the unimodular
′
factor e−ip θ leaves |Tr (θ)| invariant and gives
|Tr (θ)| = a(1 + e−ipϕ ) + u1 eiqϕ + u2 e−irqϕ

(ϕ := gθ).

Setting (z1 , z2 ) := (e−ipϕ , eiqϕ ), this coincides identically with Pillar 2’s Q5 test polynomial
under the swap p ↔ q (and hence has the identical T2 moments MQ (cos ψ)). By AM–GM,
Sr := γ0 ∥Tr ∥L1 (T) − 2a ≥ |cam −1 (p′ + q ′ )| + |cam −1 (−(rq ′ − p′ ))| directly controls |cam (−rq ′ )| =
5


4 3
27 4
|cam −1 (−(rq ′ − p′ ))| |cam −1 (p′ + q ′ )|r via (S1 /2)2 (r = 1), 27
S2 (r = 2), and 256
S3 (r = 3). Because
every monomial in Q5 with mq =
̸ 0 satisfies |mq | ≤ 5, the resonance condition mq p − mp q = 0
with gcd(p, q) = 1 implies q | mq , hence q ≤ |mq | ≤ 5. Thus all q ≥ 6 have zero resonant
terms, while all 7 remaining coprime pairs (2, 3), (1, 4), (3, 4), (1, 5), (2, 5), (3, 5), (4, 5) are certified
in exact Q in cert/pillar1_monotone.json (using the exact (−2, 3) cap ρ3g ≤ 0.37230 on
(2, 3) and the 64-vector Pythagorean circle cfine = 1997/2000 on (2, 3) Buv and (1, 4) Cuy ),
giving |cam (−q ′ )| ≤ 0.148816 < Mnon2,gen , |cam (−2q ′ )| ≤ 0.069456 < b3,main , and all 7 pairs
of Duw closing purely algebraically below b4,std . Moreover, writing u′ := cam −1 (p′ + q ′ ) and
v ′ := cam −1 (−(q ′ −p′ )), reverse-Q5 Buv certifies |u′ |+|v ′ | ≤ Suv,gen = 0.771829 for every Subcase (iiia) pair (p, q) ̸= (2, 3) (explicitly asserted in verify_pillar1_monotone): if |u′ | ≤ uG = 9/20, then
|cam (−4q ′ )| ≤ |u′ |4 ≤ u4G = 0.041006, placing the left boundary inside the terminal leaf GenA; if
|u′ | > 9/20, then |cam (−q ′ )| = |u′ v ′ | ≤ uG (Suv,gen − uG ) = 0.144823, placing it inside the terminal
leaf GenB. For (p, q) = (2, 3), reverse-Buv has pmax = 0.772019, but the certified (−2, 3) cap |u′ | =
ρ3g ≤ y23,cap = 0.37230 < uG = 9/20 = 0.45 (explicitly asserted in verify_pillar1_monotone)
4
forces |cam (−4q ′ )| ≤ y23,cap
< u4G and routes (2, 3) directly into GenA (never GenB). (When
(p, q) = (1, 3), the caps (0.14388, 0.02070, 0.00298, 0.00043) lie inside both GenA and GenB.) Thus
every Subcase (iii-a) left boundary satisfies the complete terminal-leaf partition of G_std in Pillar 4.
In Subcase (iii-b), fix any m ≥ M0 + 2, so Qm−1 = 2Qm−2 , Qm = 2Qm−1 , and Qm+1 = 2Qm .
Pillar 2’s fine (−1, 2) certificate (hard_2A_m12_fine, 17 cells on pyth_fine at M = 192) gives
fine
|um | := |cam (−Qm−1 )| ≤ β(−1,2)
= 0.505891, so ρQm = ρ2Qm−1 = |um |2 ≤ 0.255926. Since
|cam (−rQm )| ≤ ρrQm = |um |2r , we immediately obtain |cam (−2Qm )| ≤ |um |4 ≤ 0.065498 <
b3,main = 0.069556, |cam (−3Qm )| ≤ |um |6 ≤ 0.016763 < b4,std = 0.045912, and |cam (−4Qm )| ≤
|um |8 ≤ 0.004290 < u4G = 0.041006. For |cam (−Qm )| = |cbm−1 (−Qm−1 )| |um |2 :

• If Lm−1 = 1, then am−1 = bm−1 and Qm−1 = 2Qm−2 yield |cbm−1 (−Qm−1 )| ≤ |um−1 |2 ≤
0.255926, hence |cam (−Qm )| ≤ 0.2559262 = 0.065498 < uG (Suv,gen − uG ) < Mnon2,gen .
• If Lm−1 ≥ 2, the last two jumps of Rm−1 share transition ratio w := cbm−1 (−Qm−1 ) =
cbm−1 −1 (2Qm−1 ). Because Qm = 2Qm−1 , they have a doubling right boundary obeying the
coarse-cluster cap |bR (2)| ≤ 0.33830 (derived in Section 4 from coarse_q1) and |bR (3)| ≤
2
= 0.263896, together with Parseval-bounded left coefficients satisfying |bL (2)|, |bL (3)| ≤
β(−1,2)
(Plim −|w|2 )1/2 . In cert/pillar1_monotone.json, 18 exact-Q K = 3 two-jump witnesses refute
every point of the upper half-plane (and by conjugation the full plane) with |w| > 564/1000.
564
fine )2 = 0.144342 < u (S
Thus |w| ≤ 564/1000, yielding |cam (−Qm )| ≤ 1000
(β(−1,2)
G uv,gen − uG ) =
0.144823 < Mnon2,gen .
Because Rm (m ≥ M0 + 2) always has doubling right boundary Qm+1 = 2Qm , it enters only
the ANY-LEFT + DOUBLING-RIGHT branch of Pillars 3–5 (never ND+ND). Its certified left-boundary
caps (0.144342, 0.065498, 0.016763, 0.004290) lie strictly inside ANY_ND, G_std, GenA, GenB, and
ANY_ALL simultaneously (all asserted explicitly in verify_pillar1_monotone), so every node of
Pillar 4’s doub_box_certs (including nd_3jump_tree leaves after refining ANY_ND into G_std and
its terminal leaves) covers Subcase (iii-b) unconditionally.

3

Pillar 2: Uniform-in-Phase-Invariant Q4 /Q5 Algebraic Duality
and Tripling Sectorization

Let rk ≥ R0 be a boundary jump with step q flanked by a smaller step p (0 < p < q; by ϕ = gθ
we reduce to gcd(p, q) = 1). Writing u = ck (−p), v = ck (p), y = ck (2p), w4 = ck (3p), we have
b(2) = uv, b(3) = u2 y, b(4) = u3 w4 (with w4 = 1 in tripling (1, 3)).

6


Uniform-in-Phase-Invariant Q4 /Q5 Universal Bounds and Exact ∆res (p, q)

3.1

Theorem 3.1 (Algebraic Qd Duality with Exact Resonant Remainder). Let T (θ; ϕ1 , ϕ2 ) =
a(1 + eiqθ ) + e−iϕ1 e−ipθ + e−iϕ2 eirpθ (r ∈ {1, 2, 3}, or the 3-term polynomial TA (θ; ϕ1 ) = a(1 +
eiqθ ) + e−iϕ1 eisθ for single-term bounds), with Smax := sup |T | ≤ 2a + 2 (resp. 2a + 1). Suppose
P
2 )m satisfies Q (s2 ) ≥ s for all s ∈ [0, S
an even rational polynomial Qd (y) = dm=0 q̃m (y/Smax
max ].
d
2
−iqθ
ipθ
−iϕ
−iϕ
1
Expand Qd (|T | ) as a multivariate Laurent polynomial in (z1 , z2 , u1 , u2 ) = (e
,e ,e
, e 2)
−isθ
(with z2 = e
for TA ):
Qd (|T |2 ) =

m

m

b q , mp , k1 , k2 ) z q z p uk1 uk2 .
Q(m
1
2
1 2

X
(mq ,mp ,k1 ,k2 )

Then:
(a) Every (mq , mp ) = (0, 0) term obeys k1 = rk2 , so the T2 average depends solely on the
single phase invariant eiψ := ur1 u2 , forming an explicit cosine polynomial MQ (cos ψ) =
P
univ ≥ max M (cos ψ) is certified by piecewise
Q
ψ
m≥0 µm Tm (cos ψ) whose global supremum L1
Bernstein positivity of Luniv
− MQ (t) on t ∈ [−1, 1].
1
(b) For any coprime pair (p, q) (resp. (|s|, q)), the true circle average satisfies
∥T ∥L1 (T) ≤

1
2π

Z 2π
0

Qd (|T (θ)|2 ) dθ ≤ Luniv
+ ∆res (p, q),
1

(8)

where the exact resonant remainder is

∆res (p, q) :=

X

X

(k1 ,k2 )

mq ̸=0
mq q−mp p=0

b q , mp , k1 , k2 )
Q(m

(with mq q + mp s = 0 for TA ).
(c) Whenever |s| + q > 8 (for TA with Q4 , d = 4) or rp + q > 10r (for T with Q5 , d = 5,
r ∈ {1, 2, 3}), the resonant set is empty (∆res = 0), so ∥T ∥L1 (T) ≤ Luniv
holds universally
1
across infinitely many coprime pairs simultaneously.
2π
1
2
Proof. Since |T (θ)| ∈ [0, Smax ], pointwise Qd (|T |2 ) ≥ |T | gives ∥T ∥L1 ≤ 2π
0 Qd (|T | ) dθ. A
mq mp
i(m
p−m
q)θ
q
monomial z1 z2 = e p
integrates to 1 iff mq q = mp p, and 0 otherwise. Terms with
mq = mp = 0 have zero net z2 -exponent, hence −k1 + rk2 = 0, so uk11 uk22 = (ur1 u2 )k2 = eik2 ψ and
conjugate symmetry forces a real polynomial in cos ψ. Terms with mq ̸= 0 and mq q = mp p are
bounded by the triangle inequality by ∆res (p, q).
For (c), observe that in |TA |2 every monomial satisfies |mq | ≤ 1 and |mp | ≤ 1, so in Q4 (|TA |2 )
every monomial satisfies |mq |+|mp | ≤ 8. Any nonzero resonance mq q +mp s = 0 with gcd(|s|, q) = 1
forces |s| | mq and q | mp , hence |s| + q ≤ |mq | + |mp | ≤ 8. Similarly, for T with r ∈ {1, 2, 3},
define the weighted degree wr (mq , mp ) := r|mq | + |mp |. Every monomial of |T |2 has (|mq |, |mp |) ∈
{(0, 0), (1, 0), (0, 1), (0, r), (1, 1), (1, r), (0, r+1)}, all of which obey wr (mq , mp ) ≤ 2r (since r+1 ≤ 2r
for r ≥ 1). Therefore every monomial of Q5 (|T |2 ) obeys r|mq | + |mp | ≤ 2dr = 10r. Any nonzero
resonance mq q = mp p with gcd(p, q) = 1 forces p | mq and q | mp , whence p ≤ |mq |, q ≤ |mp |, and
therefore rp + q ≤ r|mq | + |mp | ≤ 10r.

R

Certifying Q4 (a = 8/5, 24 Bernstein subintervals) for (2A) and Q5 (a = 5/2, 32 subintervals)
for (2B)–(2D) yields exactly 147 resonant coprime pairs in total across the four families:
• (2A) Single term (1 ≤ q ≤ 7, s ∈
/ {0, q}, (s, q) ̸= (1, 2), gcd(|s|, q) = 1, |s| + q ≤ 8): 29 pairs
in total, split cleanly into q ≥ 2 and q = 1:
7


– q ≥ 2 (−(q − 1) ≤ s ≤ 8 − q): 23 pairs (17 closed algebraically by ∆res , 6 hard pairs
(−1, 2), (−1, 3), (1, 3), (2, 3), (3, 2), (4, 3)), all ≤ βmax = 0.568035. Every remaining coprime
q ≥ 2 pair with |s| + q ≤ 8 has s ≤ −q (namely (−3, 2), (−5, 2), (−4, 3), (−5, 3), (−5, 4)),
and the exact coefficient reflection (4) (s 7→ q − s) maps (−3, 2) to (5, 2) (already among
the 23 pairs) and the other four to |s′ | + q ≥ 9 > 8 (∆res = 0).
– q = 1 (integer multiples s = mq, m ∈
/ {0, 1}, reduced via reflection m 7→ 1 − m to
2 ≤ m ≤ 7): 6 pairs (2, 1), (3, 1), (4, 1), (5, 1), (6, 1), (7, 1). Because every monomial of
Q4 (|TA |2 ) obeys |mq | ≤ 4, the three pairs (5, 1), (6, 1), (7, 1) have ∆res = 0 and close purely
algebraically at ≤ 0.563421 < βmax . On pyth_fine (64 unit vectors, cfine = 1997/2000,
M = 192), (4, 1) certifies β(4,1) ≤ 0.559555 < βmax , whereas the two low-order integer
multiples obey their own sharp certified bounds β(2,1) ≤ 0.734193 (for s ∈ {2q, −q}) and
β(3,1) ≤ 0.612636 (for s ∈ {3q, −2q}). Consequently, |ck (s)| ≤ βmax = 0.568035 holds
unconditionally for every s ∈
/ {0, q, q/2, 2q, −q, 3q, −2q}.
• (2B) Buv (1 ≤ p < q, gcd(p, q) = 1, q ∈
/ {2p, 3p}, p + q ≤ 10): 13 pairs (3 algebraic, 10 hard).
• (2C) Cuy (1 ≤ p < q, gcd(p, q) = 1, q ∈
/ {2p, 3p}, 2p + q ≤ 20): 39 pairs (29 algebraic, 8
standard hard, plus (2, 3), (1, 4) weighted).
/ {2p, 3p}, 3p + q ≤ 30): 66 pairs (57 algebraic, 7
• (2D) Duw (1 ≤ p < q, gcd(p, q) = 1, q ∈
standard hard, plus (2, 3), (1, 4) weighted).
Thus 109 of the 147 resonant coprime pairs close purely algebraically via Theorem 3.1. Choosing
phases ϕ1 , ϕ2 to align with u, v, y, w4 , each linear functional bound Suv ≥ |u| + |v|, Suy ≥ |u| + |y|,
S2uy ≥ 2|u| + |y|, Suw ≥ |u| + |w4 |, and S3uw ≥ 3|u| + |w4 | converts directly into product caps via
elementary AM–GM:


|uv| ≤

Suv
2

2

,

4 3
|u y| ≤ Suy
,
27
2

2

|u y| ≤


S2uy
3

3

,

27 4
|u w4 | ≤
S ,
256 uw
3

3


|u w4 | ≤

S3uw
4

4

.

The remaining 38 small-q hard pairs (q ≤ 7, including (2, 1), (3, 1), (4, 1)) plus a fine (−1, 2) cap
fine
(hard_2A_m12_fine, 17 cells on pyth_fine at M = 192 giving β(−1,2)
≤ 0.505891) are certified on
exact rational Pythagorean unit-circle coverings pyth_fine (64 unit vectors, cfine = 1997/2000),
pyth28 (28 unit vectors, c28 = 4961/5000), and pyth16 (16 unit vectors, c16 = 49/50) using
θ 7→ θ + 2π/q and conjugation symmetries to restrict arg(u) to [0, π/q]. Table 2 summarizes all
certified Pillar 2 bounds in cert/pillar2.json.
Table 2: Exact-Q certified Pillar 2 boundary bounds (γ0 = 200/121).
Quantity

Scope

Alg. Hard

βmax ≥ |ck (s)|
β(2,1) , β(3,1) , β(4,1)
fine
β(−1,2)
, β(−1,2) , β(3,2)
Mnon2,gen ≥ |uv|
M2314 ≥ |uv|
b3,main ≥ |u2 y|
b3,14 , b3,2314
b4,std , b4,2314
Rjoint,23
u13 , M13 , b3,13 , b4,13
Rjoint,13

s∈
/ {0, q, q/2, 2q, −q, 3q, −2q}
qred = 1: {2q, −q}, {3q, −2q}, {4q, −3q}
Doubling (1, 2)
Non-doubling (p, q)
(2, 3) and (1, 4)
Non-doub. ∈
/ {(1, 3), (2, 3), (1, 4)}
(1, 4) & (2, 3) (wt. 2|u| + |y|)
Non-doub. ̸= (1, 3)
(2, 3): |u| + |v| + 21 |y|
Tripling (1, 3)
Tripling (1, 3): |u| + |v| + 21 |y|

20
—
—
3
—
29
—
57
—
—
—

3.2

7
3
2
10
2
10
2
9
1
1
1

Certified Bound
≤ 0.568035
0.734193, 0.612636, 0.559555
0.505891, 0.513709, 0.516504
≤ 0.148930
≤ 0.138499
≤ 0.069556
≤ 0.071283, 0.083270
≤ 0.045912, 0.047908
≤ 0.847930
0.52400, 0.14021, 0.10493, 0.14388
≤ 0.954580

Tripling (1, 3) Eight-Sector Algebra and Direct Re(b(3)) Bound

Near w ≈ −5/16 in Pillar 4 (L = 2), tripling (1, 3) has the largest b(4) = u3 cap (0.14388). We
partition arg(u3 ) ∈ [−π, π) into 8 exact Pythagorean sectors centered at vk ∈ Q2 (|vk | = 1), where
8


vk = e3k for k ∈ {0, 1, 2} with exact Pythagorean cube roots
e0 = (1, 0),

e1 =


260 69
,
,
269 269


e2 =


209 120
,
,
241 241


v3 = (−119/169, 120/169), v4 = (−1, 0), and v5 = v3 , v6 = v2 , v7 = v1 . Every consecutive pair
satisfies Re(vk vk+1 ) ≥ 2c2sec − 1 with csec = 92/100.
Lemma 3.2 (Algebraic Annulus-Sector, Triple-Angle, and Truncated-Disc Covers). Let (p, q) =
(1, 3) with |u| ∈ [a, b] and |b(3)| = |u2 y| ≤ R3 .
(a) Annulus-sector disc: If Re(u3 vk ) ≥ csec |u|3 , then for any c0 ≥ 0, convexity of the quadratic
in r ∈ [a3 , b3 ] yields

|u3 − c0 vk |2 ≤ max r2 − 2c0 csec r + c20 .
r∈{a3 ,b3 }

(b) Direct Re(b(3)) half-space: For k ∈ {0, 1, 2} (and k ∈ {6, 7} by conjugation), invariance of
(c(0), c(3)) = (1, 1) and (b(2), b(3), b(4), b(5)) under θ 7→ θ + 2πm/3 allows choosing arg(u) so
that u = |u| ek eiδ with cos(3δ) ≥ csec = 92/100. Since 4c3 − 3c is strictly increasing on [1/2, 1]
991 3
991
92
991
266
and 4( 1000
) − 3( 1000
) < 100
, we obtain cos δ ≥ 1000
and | sin 2δ| ≤ 1000
purely algebraically.
3iθ
Applying (2) to the single exact rational polynomial Tk (θ) = a0 (1 + e ) + cu ek e−iθ + e2k e2iθ
yields cu Re(ek u) + Re(e2k y) ≤ Rk , whence
Re(b(3)) = Re(u2 y) ≤ (266/1000) R3 + b2 max(0, Rk − (991/1000) cu a) =: Xreal .

(9)

(c) Algebraic 2-disc cover of {|z| ≤ R3 , Re(z) ≤ X}: For any center (cx , cy ) with cy ≥ 0
and any (x, y) satisfying x2 + y 2 ≤ R32 , x ≤ X, y ≥ 0, the polynomial
secant identity
√
R2 −X 2

3
(R3 − x)(R3 + X) − (R3 − X)(R3 + x) = 2R3 (X − x) ≥ 0 implies y ≥ X+R
(x + R3 ) on the
3
2
circular arc, so |(x, y)q− (cx , cy )| is bounded above by the maximum over the finite vertices

(−R3 , 0), (X, 0), (X,

R32 − X 2 ), and (0, R3 ) (and symmetrically for y ≤ 0).

The three single polynomials (k = 0, 1, 2, certified at M = 192 in pillar2.json) give
R0 = 0.650684 (a0 = 31/10, cu = 3/2), R1 = 0.930303 (a0 = 4, cu = 2), and R2 = 0.868378
(a0 = 18/5, cu = 3/2). All three identities in Lemma 3.2 are proved inside Lean 4’s kernel in
Erdos513/RatArith.lean.

4

Pillar 3: Exact Doubling Transition Identity, 4D Feasibility,
and L = 1 Closure

At a doubling boundary (q = 2p, reduced to p = 1, q = 2), c(0) = c(2) = 1, u = c(−1), v = c(1),
and Lemma 2.1(a) yields the exact doubling transition identity:
b(2) = uv,

b(3) = u2 · c(2) = u2 ,

b(4) = u3 c(3).

(10)

From Pillar 2’s hard_2A bounds at (−1, 2) and (3, 2), we immediately obtain
|u| ≤ β(−1,2) = 0.513709,

2
|b(3)| ≤ β(−1,2)
= 0.263896,

3
|b(4)| ≤ β(−1,2)
β(3,2) = 0.070022. (11)

Under θ 7→ θ + π, (u, v) 7→ (−u, −v) leaves (uv, u2 ) invariant; under conjugation, (u, v) 7→ (u, v)
conjugates (uv, u2 ). Hence every doubling boundary (b(2), b(3)) (up to conjugation) arises from
(u, v) ∈ Q1 × [−1, 1]2 where Q1 = [0, 1]2 .
In cert/pillar3_L1.json, we cover Q1 × [−1, 1]2 with exact dyadic grids (h = 1/16 → h =
1/32), eliminating dead boxes via Parseval |u|2 + |v|2 ≤ Plim and four shared polynomial banks
(2 + 9 + 24 + 46 = 81 polynomials), leaving exactly 5,762 surviving h = 1/32 4D boxes. For each
9


surviving box we compute exact rational disc enclosures (z = uv, Rz ) and (u2 , Ru2 ), and prove
exact geometric disc containment of all 5,762 boxes inside 463 fine clusters (fine_q1, 926 with
conjugates) and 149 coarse clusters (coarse_q1, 298 with conjugates). Taking the maximum of
|z| + Rz over these exact enclosures yields two certified doubling |b(2)| caps:
max

(|z| + Rz ) ≤

5,762 raw boxes

15,908,071
= 0.318161,
50,000,000

max (|z| + Rz ) = 0.338217 < 0.33830. (12)

coarse_q1

The sharper raw-box cap 0.318161 is used in Pillar 4’s ANY_DOUB and ANY_ALL bounds, whereas the
conservative coarse-cluster cap 0.33830 suffices for Pillar 1’s monotone doubling |w| ≤ 564/1000
proof.
Theorem 4.1 (Pillar 3: Complete L = 1 Closure). No maximal 1-step run of length L = 1 can
satisfy (1).
Proof. All three boundary combinations at the single 1-step jump Gk (ck (0) = ck (1) = 1) are
refuted in cert/pillar3_L1.json:
(a) Non-doubling + Non-doubling: With Mnon2 := max(Mnon2,gen , M13 ) = 0.148930, the
−iθ + 1 + eiθ + 23 e2iθ has exact M = 96 AM–GM
single symmetric polynomial Tsym (θ) = 23
64 e
64
bound ∥Tsym ∥L1 ≤ Usym ≈ 1.123878, yielding
Re⟨Gk , Tsym ⟩ ≥ 2 −

23
Mnon2 ≈ 1.892956 > 1.857649 ≈ γ0 Usym
32

(strict rational margin +0.035307; verified inside Lean 4’s kernel in l1_non2_exact_
certified).
(b) Non-doubling + Doubling: By the exact coefficient reflection (4) and conjugation, assume
the right boundary lies in fine_q1. Every polynomial in this branch is supported exclusively
on keys {−1, 0, 1, 2, 3} and therefore uses only the single left-boundary radial cap |ck (−1)| ≤
Mnon2 = 0.148930 (never ck (−2)), which strictly contains both Pillar 1 Subcases (iii-a)
(0.148816) and (iii-b) (0.148838). A shared bank of 4 five-term polynomials kills 460/463
clusters, and 1 polynomial kills all 10 raw h = 1/32 boxes in the remaining 3 clusters.
(c) Doubling + Doubling: All 463 × 926 = 428,738 pairs in fine_q1 × fine_full are refuted:
414,218 by 24 four-term polynomials, 14,520 surviving pairs by 20 six-term polynomials (with
7,199 raw sub-pairs closed by 1 six-term polynomial).

5

Pillar 4: Coupled Two-Jump and Polar-Grouped Four-Jump
Duality for L = 2 Closure

Consider a maximal 1-step run of length L = 2, consisting of two consecutive 1-step jumps Gk0
and Gk0 +1 linked by the transition ratio w := ck0 (2) = ck0 +1 (−1) ∈ C. By conjugation symmetry
(w 7→ w), we may assume Im(w) ≥ 0, so w ∈ [−1, 1] × [0, 1].
Theorem 5.1 (Polynomial Two-Jump Coupled Duality). Let K ∈ {2, 3, 4, 5}, and let T1 (θ) =
PK
ikθ and T (θ) = PK+1
ikθ be any two trigonometric polynomials with
2
k=−K t1 (k)e
k=−(K−1) t2 (k)e
exact L1 upper bounds U1 , U2 . Write bR (k) := ck0 +1 (k) and bL (k) := ck0 (−(k − 1)) for k ≥ 2.
By (6), ck0 (k + 1) = wk bR (k) and ck0 +1 (−k) = wk bL (k), yielding the exact polynomial identity

10


(free of |w| division and square roots):
Re⟨Gk0 +1 , T1 ⟩ + Re⟨Gk0 , T2 ⟩ = Re t1 (0) + t1 (1) + t2 (0) + t2 (1) + Re (t1 (−1) + t2 (2)) w


+
+

K
X
k=2
K
X


Re t1 (k) + t2 (k + 1) wk bR (k)


Re t1 (−k) wk + t2 (−(k − 1)) bL (k) ,


(13)

k=2

under the uniform pairing convention (2). Whenever w ∈ D(wc , rw ), bR (k) ∈ D(cR (k), rR (k)),
and bL (k) ∈ D(cL (k), rL (k)), expanding wk ∈ D(wck , Rk ) yields an exact rational lower bound
LB ≤ Re⟨Gk0 +1 , T1 ⟩ + Re⟨Gk0 , T2 ⟩. If LB > γ0 (U1 + U2 ), then (1) is impossible on that region.
Proof. Follows directly from (2), (6), and triangle-inequality propagation on discs D(wck , Rk ) with
R1 = rw and Rk = |wck−1 |rw + |wc |Rk−1 + rw Rk−1 . Moreover, the exact coefficient reflection (4)
swaps Left ↔ Right while fixing w, and transforms any witness (T1 , T2 ) into its exact twin
t′1 (k) = t2 (1 − k), t′2 (k) = t1 (1 − k) with identical L1 norms.
Theorem 5.2 (Polar-Grouped Scale-Invariant Four-Jump Coupled Duality). Suppose a maximal
L = 2 chain (Gk0 , Gk0 +1 ) is flanked on both sides by doubling transitions Gk0 −1 (left, step 2) and
Gk0 +2 (right, step 2), with central transition ratio w := ck0 (2) = ck0 +1 (−1) and flanking doubling
ratios uR := ck0 +2 (−1) and uL := ck0 −1 (3). By Pillar 2’s hard_2A bound at (−1, 2) we have
|uR | ≤ β(−1,2) = 0.513709, and applying the exact coefficient reflection (4) (j 7→ 2−j) to Gk0 −1 maps
uL = ck0 −1 (3) to c̃k0 −1 (−1), yielding the identical sharp bound |uL | ≤ β(−1,2) = 0.513709. Shift all
four series to a common Taylor-index coordinate n ∈ Z where (nk0 −1 , nk0 , nk0 +1 , nk0 +2 ) = (0, 2, 3, 4)
and nk0 +3 = 6. Then every harmonic n ∈ Z obeys the exact polynomial shift identities (with
non-negative integer exponents and zero division):
• Fixed harmonics n ∈ {0, 2, 3, 4, 6}: ck0 +1 (n − 3) = an , ck0 (n − 2) = an wn−3 , ck0 +2 (n − 4) =
n−3 un−2 , where
an u4−n
R , and ck0 −1 (n) = an w
L
a3 = 1,

a4 = 1,

a2 = w,

a6 = u2R ,

a0 = w3 u2L .

• Right unknowns (n ≥ 5, n ̸= 6): writing cR := ck0 +2 (n − 4), we have ck0 +1 (n − 3) = un−4
R cR ,
n−3 un−4 un−2 c . In particular, for n = 5
ck0 (n − 2) = wn−3 un−4
c
,
and
c
(n)
=
w
R
R
k
−1
0
R
R
L
(cR = vR = ck0 +2 (1)), every occurrence carries the exact common factor uR , leaving a uR -free
coefficient multiplying uR vR ; for n = 7, |ck0 +2 (3)| ≤ β(3,2) = 0.516504; and for n = 8, (4, 2)
reduces to the qred = 1 pair (2, 1), so |ck0 +2 (4)| ≤ β(2,1) = 0.734193.
• Left unknowns (n ≤ 1, n ̸= 0): symmetrically, writing cL := ck0 −1 (n), every occurrence of
vL = ck0 −1 (1) carries the exact common factor uL , |ck0 −1 (−1)| ≤ β(−1,2) ≤ β(3,2) , and for
n = −2 the harmonic (−2, 2) reduces to (−1, 1) ≡ (2, 1), so |ck0 −1 (−2)| ≤ β(2,1) = 0.734193.
For any four trigonometric polynomials T0 , T1 , T2 , T3 (with supports [−5, 5], [−4, 6], [−4, 4], [−2, 6]
and exact L1 upper bounds U0 , U1 , U2 , U3 ), multiplying (2) at Gk0 +2 by |uR | (absorbing the phase
into uR ) and at Gk0 −1 by |uL | gives


Re ⟨Gk0 +1 , T0 ⟩+⟨Gk0 , T1 ⟩+uR ⟨Gk0 +2 , T2 ⟩+uL ⟨Gk0 −1 , T3 ⟩


≤ γ0 U0 +U1 +|uR |U2 +|uL |U3 . (14)


Moreover, phase symmetry uR 7→ −uR and uL 7→ −uL restricts both (uR , uL ) to the half-disc
{|u| ≤ β(−1,2) , Re(u) ≥ 0} ⊂ [0, 1] × [−1, 1], and L ↔ R inversion fixes w while swapping
(uR , uL ) ↔ (uL , uR ).
To evaluate (14) over dyadic boxes B(uc , hu ) with zero radial error on the leading |uR | and
|uL | terms, we use two elementary rational inequalities (both formally proved in Erdos513/
RatArith.lean):
11


Lemma 5.3 (Exact AM–GM Polar Unit-Vector
and Sign-Grouping Inequalities). Let B(uc , hu )
√
be a dyadic box with circumradius ru ≥ 2 hu , radial bounds rmin ≤ |u| ≤ rmax for all u ∈ B, and
slo ≤ |uc | ≤ shi .
(a) Zero-trig unit-vector bound: Whenever rmin > 0, define ec := uc /shi ∈ Q2 . By AM–GM
(|u|2 + |uc |2 ≥ 2|u||uc |),
u
2|u||uc | − 2 Re(uuc )
uc 2
|u − uc |2
ru2
=
.
−
≤
≤
|u| |uc |
|u||uc |
|u||uc |
rmin slo
Since |uc /|uc | − uc /shi | = 1 − |uc |/shi ≤ (shi − slo )/shi , the triangle inequality gives
u
ru
shi − slo
+
=: de
− ec ≤ √
|u|
rmin slo
shi
for all u ∈ B. When rmin = 0, setting ec = 0 and de = 1 yields the trivial bound.
(b) Polar sign grouping: For r ∈ {2, 3} and Sr := tr (0) + tr (2), if Re(ec Sr ) + |Sr |de ≤ γ0 Ur ,
u
Sr ) − γ0 Ur ≤ 0 for all u ∈ B \ {0}, so for every u ∈ B (including u = 0),
then X(u) := Re( |u|
Re(uSr ) − γ0 |u|Ur ≥ rmax Re(ec Sr ) − |Sr |de − γ0 Ur .


In cert/pillar4_L2.json.gz, we partition [−1, 1] × [0, 1] via an exact dyadic quadtree (area
= 2): 89 boxes are eliminated by Parseval or a 48-polynomial midpoint 3-term bank (mid3_bank),
leaving 213 alive h = 1/32 boxes. Table 3 specifies the complete top-level boundary profile
hierarchy (ANY_ND, ANY_DOUB, ANY_ALL) and its exact rational partition cuts, enabling direct audit
of partition completeness.
Table 3: Complete boundary profile hierarchy in Pillar 4 (cert/pillar4_L2.json.gz). Each row
lists the exact partition condition and certified radial caps rk ≥ |b(k)| (k = 2, 3, 4, 5). The tripling
tiers T_loA1, T_loB1, T_loB2, T_h2a–T_h4 further subdivide into the 8 Pythagorean sectors of
Lemma 3.2 and algebraic 2-disc covers of b(3).
r2

r3

r4

r5

All non-doubling (q ̸= 2p)
(p, q) ∈
/ {(1, 3), (2, 3), (1, 4)}
|u| ≤ uG := 9/20 = 0.45
|u| > 9/20 (|uv| ≤ uG (Suv − uG ))
(p, q) ∈ {(2, 3), (1, 4)}
(1, 4)
(2, 3), |b(2)| ≤ 0.115
(2, 3), |b(2)| > 0.115 (cubic Bern.)
(1, 3), |b(2)| ≤ 0.12
|u| ≤ 0.34
|u| cuts 0.40, 0.46, u13
(1, 3), |b(2)| > 0.12
|u| ≤ 0.36 (cubic Bern.)
|u| cuts 0.395, 0.43, 0.47, u13

0.148930
0.148930
0.148930
0.144823
0.138499
0.138499
0.115000
0.138499
0.120000
0.120000
0.120000
0.140206
0.140206
0.140206

0.104931
0.069556
0.069556
0.069556
0.083269
0.071283
0.083269
0.061850
0.104931
0.084966
0.104931
0.104931
0.067770
0.104931

0.143876
0.045912
0.045912
0.045912
0.047908
0.047908
0.047908
0.047908
0.143876
0.039304
0.143876
0.143876
0.046656
0.143876

0.104112
0.104112
0.041006
0.104112
0.104112
0.104112
0.104112
0.104112
0.042824
0.007591
0.042824
0.042824
0.009541
0.042824

Doubling (1, 2) ((11), (12))
max(ANY_ND, ANY_DOUB) (K ≤ 4)

0.318161 0.263896 0.070022
0.318161 0.263896 0.143876

Profile

Parent Exact Partition Condition

ANY_ND
G_std
GenA
GenB
G_2314
P14
P23_lo
P23_hi
T_lo
T_loA0
T_loA1/B1/B2
T_hi
T_h1
T_h2a/2b/3/4

root
ANY_ND
G_std
G_std
ANY_ND
G_2314
G_2314
G_2314
ANY_ND
T_lo
T_lo
ANY_ND
T_hi
T_hi

ANY_DOUB
ANY_ALL

root
root

—
—

On every alive box we refute both cases:
(a) Non-doubling + Non-doubling (nd_box_certs, K = 5): Using the exact partition tree of
Table 3 (with exact cubic Bernstein positivity certifying 2(Ru2 − u3 − zu) ≤ B on each tier:
b3,23,hi ≤ 0.06185, b3,Th1 ≤ 0.06777, b3,Th2a ≤ 0.07987, b3,Th2b ≤ 0.09085, b3,Th3 ≤ 0.10134),
and in the hot zone near w ≈ −5/16 refining into the 8 exact Pythagorean tripling sectors
and algebraic 2-disc covers of Lemma 3.2, 205/213 boxes close at h = 1/32 as a single ANY_ND
leaf, and all 213/213 boxes close completely using 116 unique M = 192 two-jump witnesses.
12


(b) Any-Left + Doubling-Right (doub_box_certs): By the exact coefficient reflection (4)
(L ↔ R fixing w), any L = 2 chain with at least one doubling boundary may be oriented
with Doubling on the right. Using the tight Pillar 3 doubling caps (11)–(12) (ANY_DOUB and
ANY_ALL in Table 3), and bounding the qred = 1 doubling harmonics ck0 +2 (4) and ck0 −1 (−2) by
the exact certified Pillar 2 cap β(2,1) ≤ 0.734193 across all K = 5 two-jump, three-jump, and
four-jump witnesses, each of the 213 boxes closes either as a single ANY_DOUB × ANY_ALL twojump leaf (all_doub_leaf) or by splitting into (4A) ND-Left + Doubling-Right (nd_doub)
and (4B) Doubling-Left + Doubling-Right (doub_doub). In (4A), every node closes either
as a single nd_doub_leaf against ANY_ND or via the T3 ≡ 0 three-jump specialization of
Theorem 5.2 and Lemma 5.3 over the 2-root uR quadtree (nd_3jump_tree, refining ANY_ND
into G_std, G_2314, T_lo, T_hi; Pillar 1 Subcase (iii-b)’s fine caps lie strictly inside G_std,
GenA, and GenB simultaneously). Outside the central core, (4B) closes via two-jump duality
with symmetric elimination (dd_sym_elim / dd_sym_elim_c); across the hardest core near
w ≈ −1/3, (4B) closes completely via the full Polar-Grouped Four-Jump Coupled Duality over
the 2-root upper-triangular (uR , uL ) quadtree (dd_4jump_tree), requiring zero 4D (u, v) grids.
Across both (a) and (b), all 213/213 boxes close using 860 unique two-jump witnesses, 496
unique three-jump witnesses (11,004 leaves), and 18,814 unique four-jump witnesses (451,030
leaves), all certified at M = 192 (40,278 ND leaves and 492,569 Doubling leaves; 532,847 leaves
in total).

6

Pillar 5: Multi-Stage Directed Transition-Graph Disc-8 Contraction (L ≥ 3 and Infinite Chains)

Any maximal 1-step chain of length L ≥ 3 (or any bi-infinite, right-infinite, or left-infinite 1-step
chain) yields a sequence of transition ratios zt = ct (2) = ct+1 (−1) ∈ [−1, 1]2 with at least two
consecutive transition ratios (zt , zt+1 ) linked by the Newton-tail recurrence (6).
We partition [−1, 1]2 via an exact full-plane dyadic quadtree (area = 4): 175 boxes are pruned
by Parseval or mid3_bank, leaving 423 alive h = 1/32 boxes (the slight asymmetry relative to
2 × 213 = 426 arises because mid3_bank uses an asymmetric finite set of directions, pruning
three extra boxes in Im(w) > 0). Define a finite directed transition graph G = (V, E, sok,
√eok)
whose vertices i ∈ V are the alive boxes Bi = B(zi , h) enclosed in discs D(zi , rF ) (rF ≥ 2 h),
directed edges (i, j) ∈ E encode feasible consecutive transitions (zt , zt+1 ) ∈ Bi × Bj (initialized
to rmin (Bi )2 + rmin (Bj )2 ≤ Plim and pruned in Round 0 by 4-term polynomials bank_r0), and
boundary predicates are defined explicitly by
sok(i) := soknt (i) ∨

298
_

doubL (c, i),

eok(i) := eoknt (i) ∨

c=1

298
_

doubR (c, i),

c=1

where soknt (i) (resp. eoknt (i)) is true unless Bi is refuted after (resp. before) a non-doubling
boundary with unified Pillar 2 caps Rz = 0.148930, Rb3 = 0.104931, Rb4 = 0.143876, and
doubL (c, i) (resp. doubR (c, i)) is true unless Bi is refuted when coupled to the c-th coarse doubling
cluster (zc , Rz,c , u2c , Ru2 ,c ) ∈ coarse_full (298 clusters from Pillar 3).
(k)

In each Disc-8 round, writing Di := D(zi , rF )k (k = 2, 3) for exact interval disc powers, we
certify four rational disc enclosures c−2 (i), c+3 (i), c−3 (i), c+4 (i) for every i ∈ V satisfying the exact

13


Newton-tail containment inclusions:
c−2 (i) ⊇

[

(2)

Bp Di

(2) 

∪ 1soknt (i) D(0, Rz ) Di

∪

(p,i)∈E

c+3 (i) ⊇

[

doubL (c,i)
(2)
Bq Di

∪

(2) 
1eoknt (i) D(0, Rz ) Di
∪

(i,q)∈E

c−3 (i) ⊇

[

c+4 (i) ⊇

(2)

D(zc , Rz,c ) Di ,

[
doubR (c,i)

(3)
c−2 (p) Di

∪

(3) 
1soknt (i) D(0, Rb3 ) Di
∪

∪

(3) 
1eoknt (i) D(0, Rb3 ) Di
∪

(p,i)∈E

[

(2)

D(zc , Rz,c ) Di ,

[

[

(3)

D(u2c , Ru2 ,c ) Di ,

doubL (c,i)
(3)
c+3 (q) Di

(i,q)∈E

[

(3)

D(u2c , Ru2 ,c ) Di .

(15)

doubR (c,i)

By (6), every valid chain passing through edge (i, j) has ct (−2) ∈ c−2 (i), ct (−3) ∈ c−3 (i), ct (3) ∈
c+3 (j), and ct (4) ∈ c+4 (j), enabling exact 8-term elimination over keys {−3, −2, −1, 0, 1, 2, 3, 4}.
Theorem 6.1 (Directed Transition-Graph Contraction Soundness). Suppose a directed transition
graph G(0) over-approximates all feasible transitions and boundaries. Iteratively apply:
(a) Degree pruning: Keep (i, j) ∈ E iff ((∃p, (p, i) ∈ E) ∨ sok(i)) and ((∃q, (j, q) ∈ E) ∨ eok(j)).
(b) Exact Disc-8 Newton-tail propagation: Certify rational discs c−2 (i), c+3 (i), c−3 (i), c+4 (i)
obeying (15).
(c) 8-term elimination: Remove any edge (i, j) or boundary coupling refuted by an exact-Q
8-term trigonometric polynomial (keys {−3, −2, −1, 0, 1, 2, 3, 4}) over the propagated discs.
(d) Adaptive subdivision: Replace surviving vertices by their 4 dyadic sub-boxes of half-width
h/2 and repeat.
Every valid finite chain of length L ≥ 3 (at least 1 edge in G) and every infinite or half-infinite
chain maps to a surviving path at every round and every stage. Consequently, if the final stage
reaches 0 surviving edges, no L ≥ 3 or infinite chain exists.
Proof. Along any valid finite chain (v0 , . . . , vL ) (L ≥ 1 edges), every edge (vt , vt+1 ) has an inchain predecessor vt−1 (if t ≥ 1) or satisfies sok(v0 ) (if t = 0), and an in-chain successor vt+2
(if t ≤ L − 2) or satisfies eok(vL ) (if t = L − 1). Along a bi-infinite chain (vt )t∈Z , every edge
has both an in-chain predecessor and an in-chain successor; along a right-infinite chain (vt )t≥0 ,
every tail edge (vt , vt+1 ) (t ≥ 1) has both an in-chain predecessor vt−1 and an in-chain successor
vt+2 (requiring neither sok nor eok on the tail t ≥ 1), and symmetrically for left-infinite chains.
Hence degree pruning, sound Disc-8 elimination, and exact dyadic subdivision preserve every
valid finite (L ≥ 3), bi-infinite, right-infinite, and left-infinite chain. This argument is formalized
in full generality in Erdos513/AnalyticReductions.lean via the four preservation theorems
pruneStep_preserves_finite, pruneStep_preserves_inf, pruneStep_preserves_right_inf,
and pruneStep_preserves_left_inf, together with empty_graph_no_chains.
Table 4 records the stage-by-stage and round-by-round contraction in cert/pillar5_
graph.json (999 unique rational polynomials in total). After Stage 2, only the four h = 1/64
boxes centered at (−15/64, −13/64), (−19/64, −11/64), (−17/64, −13/64), and (−21/64, −13/64)
survive (with 7 edges and 0 non-doubling boundary nodes); subdividing them into 16 boxes of
half-width h = 1/128 in Stage 3 eliminates all remaining edges in two Disc-8 rounds (233 + 23
edge kills).
Proof of Theorem 1.1. Combine Theorems 2.2, 3.1, 4.1, 5.1, 5.2, and 6.1. Every jump-step sequence
of a transcendental entire function obeying (1) must produce a maximal 1-step run of length
L ∈ {1, 2, 3, . . . , ∞} with certified boundaries; L = 1 is refuted by Pillar 3, L = 2 by Pillar 4, and
L ≥ 3 or L = ∞ by Pillar 5. Contradiction.
14


Table 4: Three-stage adaptive Disc-8 contraction in Pillar 5 (cert/pillar5_graph.json, 999
unique polynomials).
Stage
1
2
3

7

h

N

1/32 423
1/64 296
1/128 16

R0 Edge Kills R0 ND Kills R0 Doub Kills Disc-8 Edge Kills by Round Surv. Nodes
129,186
49,353
0

339
151
8

111,905
65,845
3,930

5633, 956, 344, 118, 5, 59, 0
35859, 1987, 267, 56, 20, 7, 0
233, 23

74
4
0

Exact-Q Verification, Pure-Kernel Lean 4.36.0 Formalization,
and Adversarial Controls

All L1 bounds in our certificates use the exact AM–GM integral inequality: partitioning [0, 2π)
into M ∈ {96, 192} equal arcs Ij centered at θj = 2πj/M and choosing strictly positive rational
weights wj ∈ Q>0 , Cauchy–Schwarz and AM–GM yield
−1
1 MX
1
∥T ∥L1 (T) =
M j=0 |Ij |

−1 q
−1
1 MX
1 MX
Aj (T )
Aj (T ) ≤
,
|T (θ)| dθ ≤
wj +
M j=0
2M j=0
wj
Ij

!

Z

(16)

where the exact arc-average of |T (θ)|2 is
Aj (T ) :=

1
|Ij |

Z
Ij

|T (θ)|2 dθ = a0 +

N
X
sin(nπ/M )
n=1

nπ/M

an cos(nθj ) + bn sin(nθj ) .


We enclose π to width < 3 × 10−21 via Machin’s identity π/4 = 4 arctan(1/5) − arctan(1/239) (12
alternating terms), evaluate cos, sin, sinc via alternating Taylor
enclosures, and outward-round all
q
−1
−20
tables to integer multiples of D = 2 . Selecting wj ≈ Aj (T ) recovers sharp L1 bounds while
keeping all arithmetic strictly inside Q.
Every certificate is verified independently by four distinct engines (Tables 5 and 6), all archived
and reproducibly tested under continuous integration at https://github.com/lluiseriksson/
erdos513-maxterm-transition-duality (verification commit ea5ab88, release tag v7.0.0, all
four CI jobs green):
1. Zero-Float Stdlib Verifier (verify_zero_float.py): Uses exclusively gzip, json, sys,
os, hashlib, fractions.Fraction, and integer math.{gcd,lcm,isqrt}. Passes a strict
AST audit of (0, 0, 0, 0) (zero float literals, zero float()/complex() calls, zero floating-point
imports/attributes) and re-checks every inequality, Bernstein polynomial, Pythagorean circle,
all 147 resonant Pillar 2 pairs (including all qred = 1 pairs (2, 1)–(7, 1) and fine (−1, 2)),
quadtree area/disjointness, disc enclosure, L = 1/L = 2 leaf (including all 2-, 3-, and 4-jump
witnesses under β(2,1) and polar sign-grouping bounds), Pillar 5 round, and Pillar 1 reverse-Q5
/ Subcase (iii-b) caps from raw definitions.
2. Independent 35-dps Interval Verifier (verify_mpmath_iv.py): Independently re-verifies
all Q4 /Q5 positivity via Mean-Value centered-form intervals with adaptive bisection, all unique
polynomial L1 norms (including all 99 qred = 1 cells, 17 fine (−1, 2) cells, 860 two-jump, 496
three-jump, and 18,814 four-jump witnesses), and all L = 1, L = 2, and Pillar 5 inequalities
using 35-digit mpmath.iv interval arithmetic with zero shared trigonometric code.
3. Adversarial Mutation Suite (tests/test_adversarial.py): Passes pytest -W error
with 19 tests: AST (0, 0, 0, 0) audit, full positive verification, and 17 negative mutation
controls (M01–M17: tampered β0 , perturbed Q5 Bernstein coefficient, dropped pyth28 vector,
tampered tripling Re(b(3)) bound, tampered L = 1 L1 bound, shrunk doubling cluster radius,
dropped L = 1 pair, dropped L = 2 quadtree box, tampered cubic Bernstein cap, tampered
2-jump L1 bound, dropped ND profile child, dropped Pillar 5 Stage 3 kills, tampered Pillar 1
15


monotone |w| cap, tampered 4-jump L1 bound, qred = 1 (2, 1)/(3, 1) counterexample coverage
and tampered β(2,1) / dropped (5, 1) pair, tampered reverse (2, 3) y23,cap > uG routing, and
tampered 3-jump L1 bound)—every mutation is rejected.
4. Pure-Kernel Lean 4.36.0 Formalization (lean_verify/, CI 31s): Standalone Init-only
Lean 4.36.0 library built with -DwarningAsError=true, zero sorry, zero Classical.choice,
and zero native_decide (AuditAxioms.lean confirms 16/16 audited theorems depend only
on [propext] or [propext, Quot.sound], with zero sorryAx, zero Classical.choice, zero
Lean.ofReduceBool, and zero Lean.trustCompiler). Because lean_verify/ is Init-only
(zero Mathlib dependency), it does not formalize the classical complex-analytic reduction from
entire functions (L1 –L∞ duality, Parseval, Cauchy integrals), which is proved conventionally
in Sections 2–6; instead, it formally machine-checks the algebraic inequalities, combinatorial
graph-pruning soundness theorems, and kernel-decide certificates summarized in Table 5.
Table 5: Explicit verification and formalization scope across all proof components.
Proof Component

Conventional Exact-Q + mpmath.iv

Lean 4.36.0 (Init-only)

Entire-function reduction, Parseval, L1 –L∞ duality

Sec. 2
Thm. 2.2
Sec. 3, 5, 7
Sec. 3, 5
Sec. 3
Sec. 4
Sec. 5
Sec. 6

—
Unilateral step lemma
Proved (RatArith.lean)
Kernel decide
Sector cubes & circles
non2+non2 M = 96 decide
Area = 2 & 2-jump id.
Proved + Stage 3 decide

Jump-step trichotomy & mixed monotone closure
AM–GM, Bernstein, secant, triple-angle, Lem. 5.3
Pythagorean circles, Q4 /Q5 & cubic Bernstein
Pillar 2 hard pairs (38 incl. qred = 1), Tripling sectors
Pillar 3 doubling 4D (5,762 boxes) & L = 1
Pillar 4 L = 2 quadtree & 2/3/4-jump (532,847 leaves)
Pillar 5 Disc-8 graph soundness & Stage 3 (0 edges)

—
Pillar 1 cert
Used throughout
Full check
Full check
Full check
Full check
Full 3-stage check

Table 6: Cryptographic SHA-256 manifest of the five exact-Q certificate artifacts.

7.1

Artifact

Role

Full SHA-256 Digest

pillar1_monotone.json
pillar2.json
pillar3_L1.json
pillar4_L2.json.gz
pillar5_graph.json

Pillar 1 (qk → ∞)
Pillar 2 (Q4 /Q5 , 147 pairs)
Pillar 3 (Doub. 4D, L = 1)
Pillar 4 (L = 2 2/3/4-jump)
Pillar 5 (L ≥ 3 + INF)

ad112814f2578d99fba515c91dd0ce05b6417f36f8f8ab0674cd29870cd23728
1a1b12ae820987bca768f21821502d615100c3c9b011f9c9fe58015965949b64
4617beb52665f8eec1a2dd956c3c319fb75b8ceb6ff2106e874f7b270f26bc3b
8270e1d4ac70b27b044abf5070a35f3fbc3b6833e5b679a69a4b1561aaca63ce
1ae62b4b7d7c723460a6925eef65531de6f88efa9893d07f39d641451779c232

Scope, Limitations, and Path Toward 0.600 and 0.58508

While our framework closes B ≤ 121/200 = 0.60500 cleanly without quadruples, diagnostic sweeps
at B = 3/5 = 0.60000 (γ0 = 5/3) show that single-radius 8-term Disc-8 elimination stalls at 48
surviving nodes near w ≈ −5/16 (minimum ratio 1.6524 < 1.6667). Crossing 0.600 will likely
require coupling two adjacent radii inside the Pillar 5 transition graph itself (i.e., applying the
Polynomial Two-Jump Coupled Duality of Section 5 directly to graph edges rather than only to
L = 2 chains). Closing the remaining gap [0.58508, 0.60500] remains a compelling open problem.

A

Worked Hand-Verifiable Examples

A.1

Explicit L = 1 (non2+non2) Single-Polynomial Proof

−iθ + 1 + eiθ + 23 e2iθ . Under the pairing convention (2), using
Let c = 23/64 and Tsym (θ) = 23
64 e
64
ck (0) = ck (1) = 1 and |ck (−1)|, |ck (2)| ≤ Mnon2 ≤ 0.148930,

Re⟨Gk , Tsym ⟩ ≥ 2 − 2 ·

23
· 0.148930 = 2 − 0.1070434375 = 1.8929565625.
64

Expanding |Tsym (θ)|2 = (2 + 2c2 ) + (2 + 4c) cos θ + 4c cos 2θ + 2c2 cos 3θ gives the exact rational
Fourier expansion
|Tsym (θ)|2 =

4625 55
23
529
+
cos θ +
cos 2θ +
cos 3θ.
2048 16
16
2048
16


Evaluating (16) at M = 96 with outward-rounded D = 220 tables and the 96 rational weights in
cert/pillar3_L1.json yields Usym ≤ 1.123878, so γ0 Usym ≤ 200
121 ·1.123878 = 1.857649 < 1.892956,
giving a strict positive margin of +0.035307 (and verified inside Lean 4’s kernel by decide).

A.2

Pythagorean Tripling Triple-Angle and Secant Identities

For e1 = (260/269, 69/269), 2602 + 692 = 67600 + 4761 = 72361 = 2692 , so |e1 | = 1 exactly, and
v1 =

e31

=

2603 − 3 · 260 · 692 3 · 2602 · 69 − 693
,
2693
2693

!


=

13,862,420 13,664,691
,
19,465,109 19,465,109


has arg(v1 ) ≈ 44.588◦ (matching cert/pillar2.json and Lean’s tripling_cubes_certified
92
identically). If cos(3δ) ≥ 100
with |δ| ≤ π/6, evaluating 4c3 − 3c at c = 991/1000 yields
4


991
1000

3

−3


991
1000


=

919969084
92
<
,
1000000000
100

991
991 2
whence monotonicity on [1/2, 1] forces cos δ ≥ 1000
, and sin2 (2δ) = 4 cos2 δ(1−cos2 δ) ≤ 4( 1000
) (1−
991 2
266 2
( 1000
) ) = 0.070390 < ( 1000
) = 0.070756. Likewise, for any (x, y) in the truncated upper half-disc
x2 + y 2 ≤ R2 , x ≤ X, y ≥ 0, the identity (R − x)(R + X) − (R − X)(R + x) = 2R(X − x) ≥ 0
R2 −X 2
2
immediately gives R2 −x2 ≥ (X+R)
2 (x+R) , certifying the 2-disc enclosure with zero transcendental
operations.

A.3

Exact T2 Moments of Q4 for Single-Term Bounds (2A)

With a = 8/5, TA (z1 , z2 ) = 85 (1 + z1−1 ) + u1 z2−1 satisfies Smax = 21
5 . Because z2 appears only once
in TA , every constant term of |TA |2r on T2 is strictly independent of u1 , yielding the exact rational
moments
Z
T2

|TA |2r = 1,

153 38001 2301621 771381549
,
,
,
25
625
3125
78125

(r = 0, 1, 2, 3, 4).

Contracting against the Bernstein-certified rational coefficients q̃0 , . . . , q̃4 of Q4 gives Luniv
≤
1
univ
univ
2.276870, whence βmax ≤ (200/121) L1 − 16/5 = 0.563421 for all infinitely many pairs with
|s| + q > 8.

A.4

Worked Expansion of Polynomial Two-Jump Coupled Duality

At K = 2, T1 (θ) = 2k=−2 t1 (k)eikθ and T2 (θ) = 3k=−1 t2 (k)eikθ . Using ck0 +1 (−1) = w = ck0 (2),
ck0 +1 (2) = bR (2), ck0 (3) = w2 bR (2), ck0 (−1) = bL (2), and ck0 +1 (−2) = w2 bL (2), equation (13)
reads
P

P

Re⟨Gk0 +1 , T1 ⟩ + Re⟨Gk0 , T2 ⟩ = Re t1 (0) + t1 (1) + t2 (0) + t2 (1) + Re (t1 (−1) + t2 (2))w


+ Re (t1 (2) + t2 (3)w2 )bR (2) + Re (t1 (−2)w2 + t2 (−1))bL (2) .


Choosing t1 (2) ≈ −t2 (3)wc2 and t2 (−1) ≈ −t1 (−2)wc2 near wc = −5/16 cancels the leading bR (2)
and bL (2) error terms to order O(|w − wc |), explaining why two-jump coupling breaks cleanly past
the single-jump barrier 0.620 to 0.605.

A.5

Worked Cancellation in Polar-Grouped Four-Jump Duality

In the doubling–doubling core near wc = −1/3, two-jump coupling leaves vR = ck0 +2 (1) and
vL = ck0 −1 (1) coupled through bR (2) = uR vR and bL (2) = uL vL . In (14), collecting all four
contributions to harmonic n = 5 gives
t0 (2) + t2 (1) + t1 (3) w2 + t3 (5) w2 u4L uR vR ,


17


where the bracket is completely independent of uR , and the n = 1 bracket multiplying uL vL is
completely independent of uL . Choosing t2 (1) ≈ −t0 (2)−t1 (3)wc2 annihilates vR identically without
branching on vR at all, while Lemma 5.3(b) collapses the leading (t2 (0) + t2 (2))uR − γ0 |uR |U2
bracket to |uR | = rmax with zero radial error. Consequently, the entire 4D doubling–doubling
product collapses to a compact 2D symmetric (uR , uL ) quadtree.

A.6

Explicit Certified Pillar 4 Two-Jump Closure (wid=0)

To illustrate a concrete Pillar 4 leaf checkable directly from (13), consider the alive h = 1/32 box
9
centered at wc = 32
+ 19
32 i (rw ≤ 0.044195) under ANY_ND × ANY_ND (r2 = 0.148930, r3 = 0.104931,
r4 = 0.143876, r5 = 0.104112). Witness bank_2j[0] (K = 5) in cert/pillar4_L2.json.gz has
exact rational coefficients
T1 :

51
11
191
1
65
43
t1 (0) = 1 − 256
i, t1 (1) = 113
128 + 64 i, t1 (−1) = 256 − 2 i, t1 (2) = 128 + 128 i,
87
11
1
1
75
3
25
t1 (−2) = 256
− 129
256 i, t1 (3) = 64 + 4 i, t1 (−3) = 16 − 256 i, t1 (4) = 128 + 256 i,
25
1
1
1
1
− 256
i, t1 (5) = 64
i, t1 (−5) = − 128
− 64
i,
t1 (−4) = − 64

T2 :

3
5
13
15
5
7
1
39
− 256
i, t2 (1) = 32
− 256
i, t2 (2) = 128
− 64
i, t2 (−1) = 64
+ 64
i,
t2 (0) = 256
1
19
15
5
5
11
5
3
t2 (3) = 16
− 256
i, t2 (−2) = 256
+ 256
i, t2 (4) = 256
− 256
i, t2 (−3) = 256
+ 256
i,
5
1
1
1
t2 (5) = − 256
i, t2 (−4) = 256
+ 256
i, t2 (6) = − 256
i,

with M = 192 certified L1 upper bounds U1 ≤ 1.024570 and U2 ≤ 0.168740. Evaluating (13) over
D(wc , rw ) yields the exact lower bound LB = 2.516817 > 1.972412 = γ0 (U1 + U2 ) (strict margin
+0.544405), refuting ANY_ND × ANY_ND on the entire box in a single leaf.

References
[1] A. Gray and S. M. Shah, A note on entire functions and a conjecture of Erdős, Bull. Amer.
Math. Soc. 69 (1963), 573–577.
[2] J. Clunie and W. K. Hayman, The maximum term of a power series, J. Analyse Math. 12
(1964), 143–186.
[3] T. F. Bloom, Erdős Problems: Problem #513, https://www.erdosproblems.com/513, accessed December 2026.
[4] T. Tao et al., Optimization Problems Repository: Constant C51 , https://github.com/teorth/
optimizationproblems, accessed December 2026.
[5] A. Tomar, An improved upper bound on the Clunie–Hayman / Erdős maximum-term constant
(B ≤ 0.63005), 2026.
[6] Uma, An upper bound B ≤ 31/50 for the Erdős maximum-term constant with Lean 4 formalization, Palomar preprint PALOMAR-2026-12-05-000047 v1, December 5, 2026.

18
