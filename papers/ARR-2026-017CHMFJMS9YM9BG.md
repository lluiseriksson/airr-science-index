# Universal Rank-2 Bilinear Sign-Refinement of Elliptic Quadric Graphons and a New Upper Bound for the Ramsey Multiplicity Constant of K_6 (C_89c)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-017CHMFJMS9YM9BG/](https://airr.science/papers/ARR-2026-017CHMFJMS9YM9BG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-017CHMFJMS9YM9BG/ARR-2026-017CHMFJMS9YM9BG-v1.pdf](https://airr.science/papers/ARR-2026-017CHMFJMS9YM9BG/ARR-2026-017CHMFJMS9YM9BG-v1.pdf)
- **AIRR Identifier:** `ARR-2026-017CHMFJMS9YM9BG` (`v1`) · **Date:** `2026-12-04` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics
- **Keywords:** Ramsey multiplicity, K_6 clique density, Erdos problem C_89c, elliptic quadric graphon, VO^-(2m,2), rank-2 bilinear sign-refinement, Eulerian parity annihilation, K_{3,3} cocycle frustration, Bernstein positivity certificate, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 5.72/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026017chmfjms9ym9bg.v1](https://n2t.net/ark:/77985/a1arr2026017chmfjms9ym9bg.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Rank-2 Bilinear Sign-Refinement of Elliptic Quadric Graphons and a New Upper Bound for the Ramsey Multiplicity Constant of K_6 (C_89c). AIRR.SCIENCE, ARR-2026-017CHMFJMS9YM9BG (v1). https://airr.science/papers/ARR-2026-017CHMFJMS9YM9BG/

```bibtex
@article{arr_2026_017chmfjms9ym9bg,
  author  = {Lluis Eriksson},
  title   = {{Universal Rank-2 Bilinear Sign-Refinement of Elliptic Quadric Graphons and a New Upper Bound for the Ramsey Multiplicity Constant of K_6 (C_89c)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-017CHMFJMS9YM9BG (v1)},
  url     = {https://airr.science/papers/ARR-2026-017CHMFJMS9YM9BG/},
}
```

## Abstract

Erdos (1962) conjectured that the Ramsey multiplicity constant c_t of K_t is attained by the uniform random 2-colouring 2^(1 - C(t,2)). While disproved for all t >= 4, pinning down sharp upper bounds for small cliques remains an active frontier; for K_6 (problem C_89c), the current record [Jac2026] uses a 1024-part weighted Cayley graphon on the elliptic quadric VO^-(10,2) with a 32-offset bipartite cut F_5, yielding c_6 <= 4757458776713226325231370030032091 / 105233402846062332139835966609296457728 = 0.74069831906596113724... * 2^-14. We prove a universal algebraic theorem for the entire elliptic quadric family VO^-(2m,2) (m >= 3): on the (m+1)-dimensional difference subspace U_m = span_{F_2}(F_m + F_m), the elliptic quadratic form degenerates identically to a rank-2 Boolean disjunction Q_m(u) = l_1(u) OR l_2(u). Consequently, the canonical rank-2 bilinear form B_m(x,y) = l_1(x)l_1(y) + l_2(x)l_2'(y) (whose four masks span only a 3-dimensional subspace for all m >= 3) assigns sign -1 to 100% of all N_red(m) = 3 * 2^(3m-5) anchored red 4-cycles in E_{F_m} and sign +1 to 100% of all N_blue(m) = (2^(m-2)-1)^2 * 2^(m-1) anchored blue 4-cycles. Lifting to a 2^(2m+1)-part non-Cayley vertex-split graphon W_{2^(2m+1)}^(p,a) preserves exact vertex-transitivity via gauge-covariant F_2-translations and annihilates all non-Eulerian powers of a (a^1, a^2, a^3, a^5, a^7, a^9), unifying [Nutz2026]'s K_5 record at m=4 and yielding for K_6 (m=5, 2048 blocks) the exact closed-form polynomial 2^34 * c_6(p,a) = f_0(p) - 45(4p^5 - 24p^4 + 56p^3 - 108p^2 + 135p - 18) a^4 + 120(1-p)^3 a^6 + 30 a^8. Evaluating at p = 2339/3263 and a = 924/3263 (exact 3-value entries {0, 1415/3263, 1}) proves the new upper bound C_89c = c_6 <= 4070978043149182603560907829388105217 / 90049961126183721681780983369039771336704 = 0.74068776293521625451... * 2^-14 < 0.740687762936 * 2^-14, beating [Jac2026] by 1.055613074488... * 10^-5 * 2^-14 and dominating f_0(p) uniformly for every real p in [0,1] via a positive homogeneous degree-7 Bernstein certificate. We also prove an exact rank-1 impossibility wall over all 1,048,576 rank-1 bilinear forms and a K_{3,3} cocycle frustration law (192 frustrated grids per blue C_4, 196 per red C_4). Verified by 36 standalone zero-Mathlib Lean 4.36.0 theorems (-DwarningAsError=true, 0 sorry, 0 native_decide, standard axioms only, 0 axioms on the strict world record), two AST-audited zero-float Python verifiers (master_sha256: a7d6b9f9fd41eadcc1d44cbd471993621a24889af22718974e0619cf72456dd6, crosscheck_sha256: 0c76771b5c23be00ae166f7cfdfc32b3068e1b36ed860d12bb60a83d8b239f76), and an exact integer 14-orbit f_0(p) and literal 2048x2048 verifier (f0_2048_exact_sha256: 63fbb6ec67c416a389a49e508a00c349d59d7f3f8017b83d658cdd030e03b94f). Public MIT repository: https://github.com/lluiseriksson/c89c-ramsey-k6-bilinear-refinement (v1.0.0).

## Full Text

Universal Rank-2 Bilinear Sign-Refinement of
Elliptic Quadric Graphons
and a New Upper Bound for the Ramsey
Multiplicity Constant of K6 (C89c)
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 4, 2026
Abstract
We establish a universal algebraic mechanism for balanced non-Cayley sign-refinements
of elliptic quadric step graphons VO−(2m, 2) for all m ≥3, and use it to strictly im-
prove the standing upper bound on Erdős’s (1962) Ramsey multiplicity constant c6 = C89c
for K6.
For every m ≥3, let Qm(z) =
Pm−2
i=0 z2iz2i+1 + (z2m−2 ∨z2m−1)

mod 2 be
the elliptic quadratic form on F2m
2
and let Fm ⊂Q−1
m (1) be its canonical 2m-element
bipartite fractional cut.
We prove that on the (m + 1)-dimensional difference subspace
Um = spanF2(Fm ⊕Fm), the quadratic form degenerates identically to the rank-2 Boolean
disjunction Qm(u) = ℓ1(u) ∨ℓ2(u).
Consequently, the canonical rank-2 bilinear form
Bm(x, y) = ℓ1(x)ℓ1(y)⊕ℓ2(x)ℓ′
2(y)—whose mask span span(βm, ℓ1, ℓ2, ℓ′
2) has dimension 3 in-
dependently of m—assigns sign −1 to 100% of all 3·23m−5 anchored red 4-cycles in EFm and
sign +1 to 100% of all (2m−2 −1)22m−1 anchored blue 4-cycles. Furthermore, every 22m+1-
part vertex-split graphon W22m+1((x, b), (y, c)) = W0(x⊕y)+a 1Fm(x⊕y)(−1)b⊕c⊕Bm(xA,yB)
is strictly vertex-transitive via gauge-covariant F2-translations, and satisfies an exact Eule-
rian parity annihilation law eliminating all odd powers and all quadratic (a2) perturbations,
including degenerate block coincidences.
Specializing to m = 5 (2048 equal-weight blocks) yields the exact two-variable integer
polynomial
234 c6(p, a) = f0(p) −45
4p5 −24p4 + 56p3 −108p2 + 135p −18

a4 + 120(1 −p)3a6 + 30a8,
where f0(p) is the degree-9 polynomial of the 1024-part Cayley construction of [Jac2026].
Evaluating at p = 2339/3263 and a = 924/3263 = 1 −p (exact 3-value edge weights
{0, 1415/3263, 1}) gives the new exact upper bound
c6 ≤
4070978043149182603560907829388105217
90049961126183721681780983369039771336704
= 0.74068776293521625451 . . . · 2−14 < 0.740687762936 · 2−14,
strictly improving [Jac2026]’s 0.740698319065961137 . . .·2−14 by 1.05561307 . . .×10−5·2−14
and provably beating every real parameter p ∈[0, 1] in the 1024-part Cayley family. We
also prove an exact rank-1 impossibility wall over all 1,048,576 rank-1 bilinear forms on F10
2 ,
identify the K3,3 cocycle frustration law (192 frustrated grids per blue C4, 196 per red C4),
and unify [Nutz2026]’s 512-part K5 record as the exact m = 4 specialization of our theorem.
The universal algebraic theorems, Boolean gauge-transitivity identities, parity-annihilation
law, K3,3 cocycle identity, finite-N blow-up collision bound, exact boundary identity, and
strict world-record and global Bernstein inequalities are machine-checked in 36/36 stan-
dalone Mathlib-free Lean 4.36.0 theorems (0 sorry, 0 warnings, 0 native_decide), com-
plemented by two AST-audited zero-float Python verifiers and an exact integer verifier
1
AIRR.SCIENCE  ·  ARR-2026-017CHMFJMS9YM9BG v1  [Mathematics]  4 Dec 2026


independently recomputing all 10 coeﬀicients of f0(p) directly from VO−(10, 2) and cross-
checking the literal 2048 × 2048 matrix.
Keywords: Ramsey multiplicity, Erdős conjecture, K6, elliptic quadric graphon, bilinear sign-
refinement, Eulerian annihilation, Lean 4 formal verification.
1
Introduction
For an integer t ≥3 and a 2-colouring of the edges of the complete graph Kn, let kt denote
the number of monochromatic copies of Kt. The Ramsey multiplicity constant of Kt is the
asymptotic minimum density
ct =
lim
n→∞
min kt
n
t

=
inf
W:[0,1]2→[0,1]

t(Kt, W) + t(Kt, 1 −W)

,
(1)
where the infimum ranges over all measurable symmetric kernels (graphons) W : [0, 1]2 →[0, 1],
and t(Kt, W) =
R
[0,1]t
Q
1≤i<j≤t W(xi, xj) dx1 · · · dxt. In 1962, Erdős [1] conjectured that the
uniformly random 2-colouring (W ≡1
2) is asymptotically optimal for every t ≥4, i.e., ct =
21−(t
2). Goodman [2] proved c3 = 1
4, confirming the case t = 3, while Thomason [3] dramatically
disproved Erdős’s conjecture for all t ≥4 using blow-ups of Cayley graphs built from elliptic
quadratic forms VO−(2m, 2) over F2m
2
(obtaining in particular c4 < 1/33 and c6 < 0.7794·2−14).
For t = 6 (indexed as constant C89c in Terence Tao’s repository teorth/optimizationproblems,
following the modern computational survey [6]), steady improvements over four decades came
from increasingly refined binary Cayley constructions (Figure 3): Franek [4] (0.7448 · 2−14 on
Z10
2 ), Deza–Franek–Liu [5] (0.74444 · 2−14 on Z11
2 ), and in late 2026 a surge of weighted step-
graphon refinements on F10
2
culminating in Pullagurla [7] (0.7411769017 · 2−14) and Jacob [8]
(0.7406983190659611 . . .·2−14). Jacob’s construction [8] returns to Thomason’s elliptic quadratic
form Q5(z) = (n2(z)+(z8∨z9)) mod 2 on F10
2 (1024 equal-weight blocks, blue diagonal q(0) = 0)
and replaces the value 1 by a single fractional weight p = 1105/1541 on a symmetric 32-element
subset F5 ⊂Q−1
5 (1). Exploratory numerical diagnostics (Section 5) indicate that within the
60-orbit Cayley symmetry space on F10
2
(and even under Van Horn’s degree-4 bent-function
switching Q′ = Q5 ⊕1F5∪G5 [11]), [Jac2026] behaves as a strict Karush–Kuhn–Tucker local
minimum with all 53 pinned {0, 1} orbits blocked by first-order gradients.
For t = 5 (C89b), an analogous 256-part binary Cayley barrier on VO−(8, 2) ([Pin2026r4] [9],
with 16 fractional offsets F4) was recently broken by Nutz [10] via a 512-part non-Cayley bal-
anced sign-refinement using an empirically discovered rank-2 bilinear rule on F8
2. However, three
fundamental questions remained open:
1. Why does a rank-2 bilinear sign-refinement succeed on elliptic quadric cuts, whereas rank-1
fails, and is there a canonical closed-form construction valid in every dimension m ≥3?
2. Does the exact same structural phenomenon shatter the standing K6 world record C89c
([Jac2026]), and what is its exact closed-form polynomial and symmetry group?
3. Can higher-rank bilinear or arbitrary non-bilinear sign matrices S ∈{−1, +1}64×64 improve
the 4-cycle coeﬀicient c4 still further, or is there an exact topological obstruction?
1.1
Main Contributions
We answer all three questions completely:
1. Universal All-m Rank-2 Elliptic Cut Degeneration & Exact Red/Blue C4 Sep-
aration (Theorems 2.2 and 2.3).
For every m ≥3, the canonical 2m-element cut
Fm ⊂VO−(2m, 2) is strictly bipartite across βm(z) = z0 ⊕z1 ⊕z2m−2 = 1, partitioning the
2


22m-vertex Cayley graph on Fm into 2m−2 disjoint 2m-regular bipartite components of size
2m+1 × 2m+1. On the (m + 1)-dimensional difference space Um = spanF2(Fm ⊕Fm), the
elliptic quadratic form collapses identically to the rank-2 disjunction Qm(u) = ℓ1(u) ∨ℓ2(u)
where ℓ1(u) = u2m−2 and ℓ2(u) = u2m−1 ⊕Lm−2
i=0 u2i. The canonical rank-2 bilinear form
Bm(x, y) = ℓ1(x)ℓ1(y) ⊕ℓ2(x)ℓ′
2(y)
(mod 2),
ℓ′
2(y) = ℓ2(y) ⊕y0 ⊕y1,
(2)
has dim span(βm, ℓ1, ℓ2, ℓ′
2) = 3 for every m ≥3, assigns sign (−1)Bm(∆x,∆y) = −1 to
every non-degenerate red C4 in EFm (Nred(m) = 3 · 23m−5 anchored copies) and sign +1 to
every non-degenerate blue C4 (Nblue(m) = (2m−2 −1)22m−1 anchored copies). At m = 4
(B4(x, y) = x6y6 ⊕⟨149, x⟩⟨150, y⟩), this explains and reproduces [Nutz2026]’s 512-part K5
record 62996970773869175491/38208246329257435856896 verbatim from first principles.
2. Gauge-Covariant Vertex Transitivity & Universal Eulerian Parity Annihilation
(Theorems 3.1 and 3.2). Despite breaking Cayley symmetry on EFm, the 22m+1-part
vertex-split graphon W22m+1 is strictly vertex-transitive for every m ≥3 via gauge-covariant
F2-translations (x, b) 7→(x ⊕t, b ⊕gt(x)) combined with the A ↔B bit-0/1 swap. More-
over, averaging over the vertex-split bits (b0, . . . , bt−1) ∈Ft
2 annihilates every non-Eulerian
simple subgraph M ⊆Kt—including degenerate homomorphisms with repeated base blocks
vi = vj. For K6 on any bipartite cut, only |M| ∈{0, 4, 6, 8} (∅, C4, C6, K2,4) survive, so
a1, a2, a3, a5, a7, a9 vanish identically.
3. New Exact World Record for C89c (K6) and Global Domination of [Jac2026]
(Theorems 4.1 and 4.2).
At m = 5 (2048 equal-weight blocks; B5(x, y) = x8y8 ⊕
⟨597, x⟩⟨598, y⟩), we derive the exact closed-form two-variable integer polynomial over 234:
234 c6(p, a) = f0(p) −45
4p5−24p4+56p3−108p2+135p−18

a4 + 120(1−p)3a6 + 30a8.
(3)
At p = 2339/3263 and a = 924/3263 = 1 −p (exact 3-value entries {0, 1415/3263, 1}), we
establish
c6 ≤
4070978043149182603560907829388105217
90049961126183721681780983369039771336704 = 0.74068776293521625451 . . .·2−14,
(4)
beating [Jac2026]’s 0.740698319065961137 . . . · 2−14 by 1.05561307 . . . × 10−5 · 2−14, lying
within 6.87 × 10−16 · 2−14 of the exact irrational optimum of (3), and proved via a positive
homogeneous Bernstein certificate to beat f0(p) for every real p ∈[0, 1].
4. Rank-1 Impossibility Wall, K3,3 Cocycle Frustration, and Layered Verification
(Sections 5–6). Exhaustive zero-float evaluation over all 1,048,576 rank-1 bilinear forms on
F10
2 proves that rank 2 is the exact threshold (minrk(B)=1 cnd
4 (p) > 0 at both p = 1105/1541
and p = 2339/3263). Every blue C4 sits in exactly 192 frustrated K3,3 cocycle grids (784 ·
192 · 4 = 3072 · 196) forcing Q
4 red C4 sgn = sgn(blue C4). All formal certificates are layered
cleanly across 36/36 standalone Lean 4.36.0 theorems, two AST-audited zero-float Python
verifiers, and an exact integer verifier independently recomputing all 10 coeﬀicients of f0(p)
and cross-checking the literal 2048 × 2048 matrix.
2
Universal Rank-2 Elliptic Cut Geometry
Let m ≥3 and write z ∈F2m
2
as m −1 bit-pairs (z2i, z2i+1) (0 ≤i ≤m −2) followed by two tail
bits (z2m−2, z2m−1). Define the pair-weight counters
n1(z) =


{0 ≤i ≤m −2 : z2i ⊕z2i+1 = 1}


,
n2(z) =


{0 ≤i ≤m −2 : z2i = z2i+1 = 1}


,
3


and the canonical elliptic quadratic form of Witt index m −1 on F2m
2 :
Qm(z) =
n2(z) + (z2m−2 ∨z2m−1)

mod 2.
(5)
It is classical that |Q−1
m (0)| = 22m−1 −2m−1 (including 0) and |Q−1
m (1)| = 22m−1 + 2m−1.
Definition 2.1 (Canonical Elliptic Cut and Rank-2 Bilinear Form). For m ≥3, define the
fractional cut Fm = Fm,1 ∪Fm,2 ⊂F2m
2
by
Fm,1 = {z ∈F2m
2
: z2m−2 = 1, n1(z) = 0, n2(z) ≡0
(mod 2)},
Fm,2 = {z ∈F2m
2
: z2m−2 = 0, z2m−1 = 1, n1(z) = m −1},
so that |Fm,1| = 2 · 2m−2 = 2m−1, |Fm,2| = 2m−1, and |Fm| = 2m.
Define the four linear
functionals on F2m
2 :
βm(z) = z2m−2 ⊕z0 ⊕z1,
ℓ1(z) = z2m−2,
ℓ2(z) = z2m−1 ⊕
m−2
M
i=0
z2i,
ℓ′
2(z) = ℓ2(z) ⊕z0 ⊕z1 = z2m−1 ⊕z1 ⊕
m−2
M
i=1
z2i,
and the canonical rank-2 bilinear form Bm : F2m
2
× F2m
2
→F2 by
Bm(x, y) = ℓ1(x) ℓ1(y) ⊕ℓ2(x) ℓ′
2(y)
(mod 2).
(6)
Note immediately that ℓ2 ⊕ℓ′
2 = βm ⊕ℓ1 = z0 ⊕z1, so dim spanF2(βm, ℓ1, ℓ2, ℓ′
2) = 3 for every
m ≥3. Let Um = {u ∈F2m
2
: u2i ⊕u2i+1 = u2m−2 for all 0 ≤i ≤m −2}.
Theorem 2.2 (Universal Rank-2 Elliptic Cut Degeneration). For every integer m ≥3:
(i) Fm ⊆Q−1
m (1) and βm(z) = 1 for all z ∈Fm. Thus the Cayley graph EFm = {{x, y} :
x ⊕y ∈Fm} is strictly bipartite between A = β−1
m (0) and B = β−1
m (1).
(ii) Um is an (m+1)-dimensional linear subspace of F2m
2 , and Fm⊕Fm ⊆Um (with spanF2(Fm⊕
Fm) = Um). Thus EFm decomposes into 2m−2 disjoint 2m-regular bipartite components of
size 2m+1 × 2m+1.
(iii) Restricted to Um, the elliptic quadratic form Qm degenerates identically to the rank-2
Boolean disjunction:
Qm(u) = ℓ1(u) ∨ℓ2(u)
for all u ∈Um.
(7)
Proof. (i) On Fm,1, z2m−2 = 1 and n2(z) is even, so Qm(z) = (0 + 1) mod 2 = 1; also n1(z) = 0
gives z0 ⊕z1 = 0, hence βm(z) = 1⊕0 = 1. On Fm,2, n1(z) = m−1 forces every pair (z2i, z2i+1)
to be (0, 1) or (1, 0), so n2(z) = 0, z0 ⊕z1 = 1, z2m−2 = 0, z2m−1 = 1; hence Qm(z) = 1 and
βm(z) = 0 ⊕1 = 1.
(ii) On Fm,1, z2i ⊕z2i+1 = 0 = 1 ⊕z2m−2; on Fm,2, z2i ⊕z2i+1 = 1 = 1 ⊕z2m−2. Thus every
z ∈Fm satisfies z2i ⊕z2i+1 = 1 ⊕z2m−2 for all 0 ≤i ≤m −2. Taking the XOR of any two
elements z, z′ ∈Fm cancels the constant 1 and yields (z ⊕z′)2i ⊕(z ⊕z′)2i+1 = (z ⊕z′)2m−2, so
Fm ⊕Fm ⊆Um. The m −1 independent equations u2i ⊕u2i+1 = u2m−2 cut out a subspace of
dimension 2m −(m −1) = m + 1, and every u ∈Um satisfies βm(u) = u2m−2 ⊕(u0 ⊕u1) = 0, so
Um ⊆A. For the reverse inclusion spanF2(Fm⊕Fm) ⊇Um, note first that for every 0 ≤i ≤m−2,
flipping pair i between (0, 1) and (1, 0) stays inside Fm,2, so e2i⊕e2i+1 ∈Fm,2⊕Fm,2; these m−1
vectors span the (m−1)-dimensional subspace {u ∈Um : u2m−2 = u2m−1 = 0}. Second, flipping
bit 2m −1 stays inside Fm,1, giving e2m−1 ∈Fm,1 ⊕Fm,1. Third, any element of Fm,1 ⊕Fm,2
has u2m−2 = 1. Together these yield m+1 linearly independent vectors in spanF2(Fm ⊕Fm), so
spanF2(Fm ⊕Fm) = Um. Since βm|Um = 0 and βm(z0) = 1 for any z0 ∈Fm, the cosets Um and
4


Um ⊕z0 are disjoint, and the 22m/2m+2 = 2m−2 cosets of Um ∪(Um ⊕z0) form the connected
bipartite components of EFm, each 2m-regular of size 2m+1 × 2m+1.
(iii) Let u ∈Um.
If ℓ1(u) = u2m−2 = 0, then u2i = u2i+1 for all 0 ≤i ≤m −2, so
u2iu2i+1 = u2i and n2(u) ≡Lm−2
i=0 u2i (mod 2), while u2m−2 ∨u2m−1 = u2m−1. Hence Qm(u) =
u2m−1 ⊕Lm−2
i=0 u2i = ℓ2(u) = 0 ∨ℓ2(u). If ℓ1(u) = u2m−2 = 1, then u2i̸ = u2i+1 for every i, so
n2(u) = 0 and u2m−2 ∨u2m−1 = 1. Hence Qm(u) = 1 = 1 ∨ℓ2(u).
Theorem 2.3 (Universal Exact Red/Blue C4 Sign-Separation). Let m ≥3 and let (x1, y1, x2, y2)
be any 4-cycle in EFm with x1, x2 ∈A, y1, y2 ∈B, ∆x = x1 ⊕x2 ∈Um, and ∆y = y1 ⊕y2 ∈Um.
Set sB(x, y) = (−1)Bm(x,y) for (x, y) ∈A × B, so that the 4-cycle sign product is Q
e∈C4 sB(e) =
(−1)Bm(∆x,∆y). Then:
(i) If Qm(∆x) = Qm(∆y) = 1 (a monochromatic red C4), then Bm(∆x, ∆y) = 1, i.e.,
Q
e∈C4 sB(e) = −1.
(ii) If Qm(∆x) = Qm(∆y) = 0 (a monochromatic blue C4), then Bm(∆x, ∆y) = 0, i.e.,
Q
e∈C4 sB(e) = +1.
Proof. Translate by x1 so x1 = 0, x2 = ∆x, and write the four Fm-edges of the 4-cycle as
y1, y2, z1, z2 ∈Fm where z1 = ∆x ⊕y1 and z2 = ∆x ⊕y2, so ∆x = y1 ⊕z1 = y2 ⊕z2 and
∆y = y1 ⊕y2 = z1 ⊕z2. Since ∆y ∈Um, we have (∆y)0 ⊕(∆y)1 = ℓ1(∆y), and therefore
ℓ′
2(∆y) = ℓ2(∆y) ⊕ℓ1(∆y).
Proof of (ii): If Qm(∆x) = Qm(∆y) = 0, then Theorem 2.2(iii) yields ℓ1(∆x) = ℓ2(∆x) =
ℓ1(∆y) = ℓ2(∆y) = 0, hence ℓ′
2(∆y) = 0 and Bm(∆x, ∆y) = 0 · 0 ⊕0 · 0 = 0.
Proof of (i): Suppose Qm(∆x) = Qm(∆y) = 1. Consider the pair (ℓ1(∆x), ℓ1(∆y)) ∈F2
2:
• Case (0, 0): By Theorem 2.2(iii), Qm(∆x) = ℓ2(∆x) = 1 and Qm(∆y) = ℓ2(∆y) = 1, with
ℓ′
2(∆y) = ℓ2(∆y) = 1. Thus Bm(∆x, ∆y) = 0 ⊕1 · 1 = 1.
• Case (1, 1): Since ℓ1(∆x) = ℓ1(∆y) = 1, we have (y1)2m−2̸ = (z1)2m−2 and (y1)2m−2̸ =
(y2)2m−2. Because y1 ⊕z1 = y2 ⊕z2, one of the two unordered pairs {y1, z2} and {y2, z1} lies
entirely in Fm,1 while the other lies entirely in Fm,2. Let w = ∆x ⊕∆y = y2 ⊕z1 = y1 ⊕z2.
For the pair in Fm,2, both elements have bit (2m −1) equal to 1, so w2m−1 = 1 ⊕1 = 0. For
the pair in Fm,1, both elements u ∈Fm,1 have n1 = 0 and even n2, hence Lm−2
i=0 u2i = 0,
so Lm−2
i=0 w2i = 0 ⊕0 = 0. Therefore ℓ2(∆x) ⊕ℓ2(∆y) = ℓ2(w) = 0 ⊕0 = 0, i.e., ℓ2(∆x) =
ℓ2(∆y). Since ℓ1(∆y) = 1, we obtain ℓ′
2(∆y) = ℓ2(∆y) ⊕1 = ℓ2(∆x) ⊕1, which implies
ℓ2(∆x)ℓ′
2(∆y) = 0. Hence Bm(∆x, ∆y) = 1 · 1 ⊕0 = 1.
• Cases (1, 0) and (0, 1) (impossible for Qm(∆x) = Qm(∆y) = 1): Suppose ℓ1(∆x) = 1 and
ℓ1(∆y) = 0. Then y1, y2 lie in the same half (Fm,1 or Fm,2) while z1, z2 lie in the opposite half.
Since ∆y = y1 ⊕y2 = z1 ⊕z2, the Fm,2 pair forces (∆y)2m−1 = 1 ⊕1 = 0 and the Fm,1 pair
forces Lm−2
i=0 (∆y)2i = 0, giving ℓ2(∆y) = 0 and hence Qm(∆y) = 0 ∨0 = 0, contradiction.
The case (0, 1) is symmetric.
Proposition 2.4 (Exact All-m Anchored C4 Counts). For every integer m ≥3, the number
of anchored non-degenerate 4-cycles (0, x2; {y1, y2}) in EFm (with unordered {y1, y2} ⊂Fm,
y1̸ = y2, and x2̸ = 0) is
Nred(m) = 3 · 23m−5
and
Nblue(m) = (2m−2 −1)2 · 2m−1.
Proof. Define the (m −2)-dimensional subspace
W0 :=
n
u ∈F2m
2
: u2i = u2i+1 ∀i, u2m−2 = u2m−1 = 0,
m−2
M
i=0
u2i = 0
o
⊂Um,
5


Table 1: Universal VO−(2m, 2) Rank-2 cut parameters and exact anchored non-degenerate C4
sign separation verified in zero-float arithmetic for m = 3, 4, 5, 6.
m
N = 22m
|Fm|
|Um|
Masks (βm, ℓ1, ℓ2, ℓ′
2)
Red C4 (−1)
Red (+1)
Blue C4 (+1)
Blue (−1)
3
64
8
16
(19, 16, 37, 38)
48
0
4
0
4
256
16
32
(67, 64, 149, 150)
384
0
72
0
5
1024
32
64
(259, 256, 597, 598)
3072
0
784
0
6
4096
64
128
(1027, 1024, 2389, 2390)
24576
0
7200
0
which has size s := 2m−2 and is a codimension-1 subspace of ker(ℓ1|Um) ∩ker(ℓ2|Um). Then Fm
partitions into four disjoint W0-cosets of size s: Fm,1 = C1,0 ⊔C1,1 (indexed by z2m−1 ∈{0, 1})
and Fm,2 = C2,0 ⊔C2,1 (indexed by Lm−2
i=0 z2i ∈{0, 1}). We claim that for any u, v ∈Fm,
Qm(u ⊕v) = 0 if and only if u ⊕v ∈W0 (i.e., u and v lie in the same coset Ca,b). Indeed, by
Theorem 2.2(iii), Qm(u ⊕v) = 0 ⇐⇒ℓ1(u ⊕v) = ℓ2(u ⊕v) = 0. Here ℓ1(u ⊕v) = 0 places u
and v in the same half (Fm,1 or Fm,2); on Fm,1⊕Fm,1 we automatically have Lm−2
i=0 (u⊕v)2i = 0,
whereas on Fm,2 ⊕Fm,2 we automatically have (u ⊕v)2m−1 = 0, so in either half ℓ2(u ⊕v) = 0
forces both bits to vanish, i.e., u ⊕v ∈W0.
Blue C4’s (Qm(∆x) = Qm(∆y) = 0): Both y1 ⊕y2 and y1 ⊕z1 lie in W0 \ {0}, so all four
elements y1, y2, z1, z2 lie in a single coset Ca,b (4 choices). Choosing unordered {y1, y2} ⊂Ca,b
(
s
2

ways) and z1 ∈Ca,b \ {y1} (s −1 ways) uniquely determines z2 = y1 ⊕y2 ⊕z1 ∈Ca,b. Thus
Nblue(m) = 4
s
2

(s −1) = 2s(s −1)2 = (2m−2 −1)22m−1.
Red C4’s (Qm(∆x) = Qm(∆y) = 1): By Theorem 2.3, (ℓ1(∆x), ℓ1(∆y)) ∈{(0, 0), (1, 1)}. In
case (0, 0), y1, y2 lie in opposite W0-cosets within the same half Fm,a (a ∈{1, 2}, 2s2 unordered
pairs), and z1 must lie in the coset of y2 (s choices, automatically forcing z2 into the coset of
y1 and z1̸ = y1), giving 2s3 cycles. In case (1, 1), one of {y1, y2} lies in Fm,1 and the other
in Fm,2 (4s2 unordered pairs, say y1 ∈C1,a and y2 ∈C2,b); then z1 must lie in Fm,2 with
z2 = y1 ⊕y2 ⊕z1 ∈Fm,1, which holds if and only if y2 ⊕z1 ∈W0, i.e., z1 ∈C2,b (s choices),
giving 4s3 cycles. Hence Nred(m) = 2s3 + 4s3 = 6s3 = 3 · 23m−5.
Exact zero-float enumeration for m ∈{3, 4, 5, 6} independently confirms Theorem 2.3 and
Proposition 2.4 across all N = 64, 256, 1024, 4096 (Table 1, Figure 2(b)), with Nred(m)/Nblue(m) →
3 as m →∞.
3
Gauge-Covariant Vertex Transitivity and Eulerian Annihila-
tion
For any m ≥3, p ∈[0, 1], and a ∈[0, min(p, 1 −p)], define the 22m+1-part symmetric step
graphon W (p,a)
22m+1 on V = F2m
2
× F2 by
W (p,a)
22m+1
(x, b), (y, c)

=
(
Qm(x ⊕y)
if x ⊕y /∈Fm,
p + a(−1)b⊕c⊕Bm(xA,yB)
if x ⊕y ∈Fm,
(8)
where (xA, yB) = (x, y) if βm(x) = 0 and (xA, yB) = (y, x) if βm(x) = 1. Since βm(x ⊕y) = 1
on Fm, the orientation is uniquely defined and W (p,a)
22m+1 is symmetric with all entries in [0, 1].
Theorem 3.1 (Gauge-Covariant Vertex Transitivity for All m ≥3). For every m ≥3, the
non-Cayley step graphon W (p,a)
22m+1 is vertex-transitive. Specifically:
(i) The global bit-flip τ(x, b) = (x, b ⊕1) preserves W (p,a)
22m+1.
6


(ii) For every t ∈F2m
2
with βm(t) = 0, the gauge-covariant translation Φt(x, b) = (x ⊕t, b ⊕
gt(x)), with
gt(x) =
(
ℓ1(x)ℓ1(t) ⊕ℓ2(x)ℓ′
2(t)
if βm(x) = 0,
ℓ1(t)ℓ1(x) ⊕ℓ2(t)ℓ′
2(x) ⊕ℓ1(t) ⊕ℓ2(t)ℓ′
2(t)
if βm(x) = 1,
preserves W (p,a)
22m+1.
(iii) Let σ01 swap bits z0 ↔z1, and let t = e0 (so βm(e0) = 1). The twisted swap Ψ(x, b) =
(σ01(x) ⊕e0, b ⊕h(x)), with h(x) = ℓ2(x) on A and h(x) = 0 on B, preserves W (p,a)
22m+1 and
maps A ↔B.
Proof. All three maps preserve Qm(x⊕y) and membership in Fm (as σ01 preserves n1, n2, z2m−2, z2m−1).
On any edge (x, y) ∈A × B with x ⊕y ∈Fm: (i) (b ⊕1) ⊕(c ⊕1) = b ⊕c. (ii) Expanding
Bm(x ⊕t, y ⊕t) ⊕Bm(x, y) over F2 yields
ℓ1(x)ℓ1(t) ⊕ℓ2(x)ℓ′
2(t)

⊕
ℓ1(t)ℓ1(y) ⊕ℓ2(t)ℓ′
2(y) ⊕ℓ1(t)2 ⊕ℓ2(t)ℓ′
2(t)

= gt(x) ⊕gt(y),
cancelling identically against the gauge shift (b ⊕gt(x)) ⊕(c ⊕gt(y)). (iii) Since σ01 swaps
ℓ2 ↔ℓ′
2 while fixing ℓ1, and ℓ1(e0) = 0, ℓ2(e0) = 1, ℓ′
2(e0) = 0, for x ∈A and y ∈B we have
σ01(y) ⊕e0 ∈A, σ01(x) ⊕e0 ∈B, and
Bm(σ01(y) ⊕e0, σ01(x) ⊕e0) = ℓ1(y)ℓ1(x) ⊕(ℓ′
2(y) ⊕1)ℓ2(x)
= Bm(x, y) ⊕ℓ2(x) = Bm(x, y) ⊕h(x) ⊕h(y).
Together, τ, {Φt : βm(t) = 0}, and Ψ act transitively on all 22m+1 vertices.
Theorem 3.2 (Universal Eulerian Parity Annihilation and K6 Four-Term Reduction). Let
W2N((x, b), (y, c)) = W0(x, y) + a 1EF (x, y)(−1)b⊕c s(x, y) be any 2N-part balanced vertex-split
perturbation of a symmetric N-part step graphon W0 along a bipartite edge set EF . For any
t ≥2, expand
t(Kt, W2N) + t(Kt, 1 −W2N) =
(t
2)
X
k=0
ck(W0, s) ak.
Then:
(i) For every k, only simple subgraphs M ⊆E(Kt) of size |M| = k in which every vertex has
even degree (Eulerian subgraphs) contribute to ck, even for degenerate tuples with repeated
base vertices vi = vj ∈[N].
(ii) For t = 6, because EF is bipartite, the only surviving nonempty subgraphs M ⊆E(K6) are
4-cycles C4 (45 copies), 6-cycles C6 (60 copies), and complete bipartite graphs K2,4 (15
copies). In particular,
c1 = c2 = c3 = c5 = c7 = c9 = 0,
and t(K6, W2N) + t(K6, 1 −W2N) = f0 + c4a4 + c6a6 + c8a8.
Proof. Fix any t-tuple of base vertices (v0, . . . , vt−1) ∈[N]t (repetitions allowed!). In the ho-
momorphism integral t(Kt, W2N), the t split bits (b0, . . . , bt−1) ∈Ft
2 are independent uniform
random bits. Expanding the product over all
t
2

edges of Kt, a subset M ⊆E(Kt) contributes
the factor
1
2t
X
b∈Ft
2
Y
{i,j}∈M
(−1)bi⊕bj =
1
2t
X
b∈Ft
2
(−1)
∑t−1
i=0 degM(i) bi =
t−1
Y
i=0
1 + (−1)degM(i)
2
,
7


which equals 1 if every degM(i) is even and 0 otherwise. Because Kt is simple, even if vi = vj for
some i̸ = j, the bits bi and bj remain independent; thus 2-edge subsets (cherries P3 or matchings
2K2) always contain degree-1 vertices and vanish identically!
For t = 6, if a subgraph M ⊆E(K6) maps into the bipartite set EF , then M is itself a
simple bipartite graph on 6 vertices with all even degrees. Let the bipartition sizes be (r, 6 −r)
with 0 ≤r ≤3.
• r = 0: |M| = 0 (∅, 1 copy).
• r = 1: every vertex on the 5-side has even degree ≤1, hence 0, so |M| = 0.
• r = 2: each vertex on the 2-side has even degree in {0, 2, 4} and each vertex on the 4-side
has even degree in {0, 2}. Since every 4-side vertex of degree 2 is adjacent to both 2-side
vertices (and every degree-0 vertex to neither), the two 2-side vertices have equal degree,
ruling out (4, 2); moreover |M| = 2 is impossible in a simple bipartite graph (a 2-side vertex
of degree 2 forces two 4-side vertices of degree 2, giving |M| ≥4). Hence the only nonempty
solutions are (2, 2; 2, 2, 0, 0) (C4, |M| = 4) and (4, 4; 2, 2, 2, 2) (K2,4, |M| = 8).
• r = 3: every vertex has even degree ≤3, hence in {0, 2}, giving |M| ∈{0, 4, 6} (C4 or C6).
Counting labeled copies inside K6 gives
6
4

· 3 = 45 copies of C4, 5!/2 = 60 copies of C6, and
6
2

= 15 copies of K2,4 (and since |M| is even, (+a)|M| = (−a)|M| = +a|M| for both colours).
Remark 3.3 (Unification with [Nutz2026] at m = 4). For t = 5 on VO−(8, 2) (m = 4), the
only nonempty bipartite Eulerian subgraph of K5 is C4 (
5
4

· 3 = 15 copies), so t(K5, W512) +
t(K5, 1 −W512) = f(5)
0 (p) + c(5)
4 (p)a4.
Evaluating our canonical m = 4 matrix M512 for
B4(x, y) = x6y6⊕⟨149, x⟩⟨150, y⟩directly at p = 299/457, a = 158/457 (without using any Eule-
rian expansion) yields the exact K5 density 62996970773869175491/38208246329257435856896,
matching [Nutz2026] [10] to the last digit.
4
Exact K6 Polynomial and New Upper Bound for C89c
We now specialize to m = 5 (N = 1024, 2N = 2048 blocks) with canonical masks (β5, ℓ1, ℓ2, ℓ′
2) =
(259, 256, 597, 598) and rank-2 bilinear form
B5(x, y) = x8y8 ⊕⟨597, x⟩⟨598, y⟩
(mod 2).
(9)
Theorem 4.1 (Exact Closed-Form Two-Variable Polynomial for W (p,a)
2048 ). For all p ∈[0, 1] and
a ∈[0, min(p, 1 −p)], the monochromatic K6 density of the 2048-part step graphon W (p,a)
2048 is
given identically by
t
K6, W (p,a)
2048

+ t
K6, 1 −W (p,a)
2048

= f0(p) + c4(p) a4 + c6(p) a6 + c8(p) a8
234
,
(10)
where
f0(p) = 931698 −439335p + 332640p2 −48990p3 + 31500p4
−8667p5 + 3180p6 −960p7 + 210p8 −20p9,
c4(p) = 810 −6075p + 4860p2 −2520p3 + 1080p4 −180p5
= −45
4p5 −24p4 + 56p3 −108p2 + 135p −18

,
c6(p) = 120(1 −p)3 = 120 −360p + 360p2 −120p3,
c8(p) = 30.
8


0.7100
0.7125
0.7150
0.7175
0.7200
0.7225
0.7250
Fractional cut density p
0
1
2
3
4
(c6 ⋅214 −0.74068) × 105
[Jac2026]: 0.74069832
(p = 1105/1541)
New Record: 0.74068776
(p = 2339/3263, a = 924/3263)
(a) Exact K6 Density Along a = 1 −p
[Jac2026] Cayley f0(p) (1024 parts)
Rank-2 bilinear g(p) = c6(p, 1 −p) (2048 parts)
Lean global lower bound 776675/220 on f0
0.00
0.05
0.10
0.15
0.20
0.25
0.30
Balanced sign-refinement amplitude a ∈[0, 1 −p * ]
−4
−3
−2
−1
0
1
2
3
Δc6 ⋅214 × 105
Boundary a * = 1 −p *
Δ = −1.056 × 10−5
Zero a1, a2, a3 terms
(Eulerian parity annihilation)
(b) Quartic a4 Descent & Red/Blue C4 Balance
Red C4 shift (100% sign −1)
Blue C4 shift (non-deg + deg, +1)
Net Δc6(p * , a) = c4a4 + c6a6 + c8a8
Figure 1: (a) Exact K6 density along the 3-value boundary a = 1−p compared with [Jac2026]’s
1024-part Cayley polynomial f0(p) and the Lean-certified global lower bound 776675/220 (in
units of 2−14, matching 776675/234 in (13)) on f0. (b) Quartic descent ∆c6(p∗, a) = c4a4 +
c6a6 + c8a8 at p∗= 2339/3263 showing zero a1, a2, a3 terms and the net red (−1) versus blue
(+1) C4 balance.
Along the boundary a = 1 −p (where W (p,1−p)
2048
takes only the three values {0, 2p −1, 1}),
234 g(p) := 234t(K6, W (p,1−p)
2048
) + t(K6, 1 −W (p,1−p)
2048
)

= 932658 −449970p + 371820p2 −122400p3 + 114150p4 −70602p5
+ 36240p6 −13440p7 + 3120p8 −320p9.
(11)
Proof. By Theorem 3.2(ii), the monochromatic K6 density is 2−34(f0(p) + c4(p)a4 + c6(p)a6 +
c8(p)a8), where f0(p) is the a = 0 Cayley density of [Jac2026] [8], whose ten exact integer
coeﬀicients we also independently recompute directly from (Q5, F5) via 14 verified Aut(Q5, F5)
orbits in verify_f0_and_2048_literal_crt.py. Because C4, C6, and K2,4 contain 4, 6, 8 edges
in EF5 respectively, and every 6-vertex bipartite subgraph of K6 has at most 9 edges in EF5,
the degrees of c4(p), c6(p), and c8(p) in p are at most 5, 3, and 1 respectively; in fact deg c8 = 0
immediately because all 7 edges of K6 \ K2,4 lie inside the bipartition parts (A–A or B–B)
and are therefore disjoint from F5. Exact zero-float integer evaluation of the anchored C4, C6,
and K2,4 sums (including all degenerate block coincidences in blue, where Wblue(x, x) = 1) at
the six rational points p ∈{0, 1, 1
2, 1
3, 2
3, 1
4}, followed by exact rational Lagrange interpolation
and an independent seventh-point check at p = 3
4, determines all coeﬀicients uniquely as the
exact integers stated above (Figure 1). In particular, both unsigned and signed red K2,4 and
C6 contributions vanish identically: degenerate red copies vanish because Q5(0) = 0; non-
degenerate red K2,4 copies are forbidden by the four-coset structure of F5 in Proposition 2.4
(for any x2 ∈U5 \{0} with Q5(x2) = 1, the common F5-neighborhood NF5(0)∩NF5(x2) consists
of two W0-cosets, capping its red clique number at 2 < 4); and exact zero-float enumeration
confirms that no 6-cycle (0, y1, x2, y3, x4, y5) in EF5 has all nine remaining edges in Q−1
5 (1)
(specifically, even when both bipartition sides form red triangles, at least one of the three
antipodal cross-edges (0, y3), (x2, y5), (x4, y1) always satisfies Q5 = 0). This leaves purely blue
contributions c6(p) = 120(1 −p)3 and c8(p) = 30.
Theorem 4.2 (New Upper Bound for C89c and Global Domination of [Jac2026]). Setting
9


p = 2339/3263 and a = 924/3263 in W (p,a)
2048 (exact entries {0, 1415/3263, 1}) yields
C89c = c6 ≤
4070978043149182603560907829388105217
90049961126183721681780983369039771336704
= 0.74068776293521625451 . . . · 2−14 < 0.740687762936 · 2−14.
(12)
This strictly improves [Jac2026]’s bound
cJac
6
=
4757458776713226325231370030032091
105233402846062332139835966609296457728 = 0.74069831906596113724 . . . · 2−14
by 1.055613074488 . . . × 10−5 · 2−14. Moreover, for every real p ∈[0, 1],
f0(p)
234
> 776675
234
>
4070978043149182603560907829388105217
90049961126183721681780983369039771336704,
(13)
so our single rational 2048-part witness beats the entire 1024-part Cayley family of [Jac2026]
uniformly on [0, 1].
Proof. To bridge the step-graphon density to the finite-graph limit (1), take an equal-weight
blow-up of W (p,a)
2048 on N = 2048M vertices (M ≥1) with independent random edge colours of
probability W (p,a)
2048 (u, v) between parts u, v. The expected number of monochromatic ordered 6-
tuples with distinct vertices is at most the unrestricted homomorphism sum N6t(K6, W (p,a)
2048 )+
t(K6, 1 −W (p,a)
2048 )

. For all N ≥6 (k = N −6), the exact polynomial identity
N(N −1)(N −2)(N −3)(N −4)(N −5) + 15N5 −N6
= 85k4 + 1815k3 + 14584k2 + 52308k + 70704 > 0
shows N6/(N)6 ≤1 + 15/(N −15) →1 for N > 15 as M →∞(proved in Lean as thm_
finite_N_k6_collision_bound). By the first-moment method and monotonicity of min k6/
n
6

,
c6 ≤t(K6, W (p,a)
2048 ) + t(K6, 1 −W (p,a)
2048 ).
Direct exact rational substitution of p = 2339/3263, a = 924/3263 into (10) yields (12)
(verified by integer kernel arithmetic in thm_P_hom_boundary_eq_g_hom, thm_witness_exact_
evaluation, and thm_C89c_strict_world_record; the exact real minimizer of g(p) is p∗≈
0.716825056544, yielding 0.740687762935215568 · 2−14, within 6.87 × 10−16 · 2−14 of our rational
witness).
Finally, to prove (13) for all p ∈[0, 1], set D = 1266243888736368738432 > 0.
Exact
polynomial division at p0 = 185/258 yields the homogeneous identity in Z[r, d] (and hence in
R[p] upon setting r = p, d = 1):
D
d9f0(r/d) −776675 d9
= (258r −185d)2
7
X
k=0
Bk rk(d −r)7−k
+ L0 d9 + L1(d −r)d8,
where all eight Bernstein coeﬀicients B0, . . . , B7 and both linear remainders L0 = 1688579800411200009791
and L1 = 9608857943562168052770 are strictly positive integers (verified over Z in thm_beats_
entire_jac2026_family_all_p). Because this polynomial identity holds over R with L0 > 0,
every real p ∈[0, 1] satisfies f0(p) ≥776675 + L0/D > 776675 strictly (in fact f0(p) ≥
776678.48 > 776675).
5
Rank-1 Impossibility Wall, K3,3 Cocycle Frustration, and Re-
lated Obstructions
Why is rank 2 necessary, and why does our canonical rank-2 form B5 appear unbeatable even
among arbitrary non-bilinear sign matrices on EF5? We establish three sharp structural results.
10


5.1
Exact C4 Weight Decomposition and Rank-1 Impossibility
At p = 1105/1541, the a4 coeﬀicient (c4(p)/234) · 214 = c4(p)/220 decomposes into four disjoint
geometric classes of 4-cycles (0, x2; y1, y3) in EF5:
• Red non-degenerate (x2̸ = 0, y1̸ = y3): 3072 anchored cycles (2688 with x2̸ = y1 ⊕y3,
weight 1792 each; 384 diagonal x2 = y1 ⊕y3, weight 0), contributing +0.0063085556 at
B = 0 and −0.0063085556 (−100%) under B5. All degenerate red C4’s have weight 0 since
Q5(0) = 0.
• Blue non-degenerate (x2̸ = 0, y1̸ = y3): 784 anchored cycles (672 off-diagonal with
x2̸ = y1 ⊕y3 and 112 diagonal x2 = y1 ⊕y3), contributing +0.0021161403 at both B = 0
and B5.
• Blue degenerate (x2 = 0 or y1 = y3): three classes (Case A: x2 = 0, y1 = y3, +0.0006164610;
Cases B and C: one coincidence, +0.0009654488 each), totalling +0.0025473587, invariant
under every sign function s(x, y) ∈{−1, +1} because every repeated edge enters with an
even exponent.
Thus c4(p)/234 = (−0.00630856 + 0.00211614 + 0.00254736) · 2−14 = −0.00164506 · 2−14 < 0.
Theorem 5.1 (Exact Rank-1 Impossibility Wall on K6). For every rank-1 bilinear form
B(x, y) = ⟨u, x⟩⟨v, y⟩with (u, v) ∈(F10
2 )2 (all 1,048,576 pairs), the non-degenerate C4 con-
tribution is strictly positive at both [Jac2026]’s optimum p = 1105/1541 and our witness
p = 2339/3263:
cnd
4
 1105
1541; uvT 
≥
1937342709908636625
139037892505019216 · 234 ≈+0.00001329 · 2−14 > 0,
cnd
4
 2339
3263; uvT 
≥
83962687390416175635
5918414140361800688 · 234 ≈+0.00001353 · 2−14 > 0,
both attained at (u, v) = (3, 3) (and its 16 × 16 coset modulo Ann(U5)). Including the strictly
positive blue degenerate term +0.002547 · 2−14, no rank-1 bilinear sign-refinement can improve
[Jac2026] for any small a > 0.
Proof. Since U5 = span(F5 ⊕F5) has dimension 6, the 1024 linear functionals on F10
2
induce
exactly 64 distinct parity patterns on the 55 nonzero elements of F5 ⊕F5. Exhaustive zero-
float integer evaluation of all 64 × 64 = 4096 quotient pairs at both rational values of p in
verify_c89c_exact_eulerian.py certifies the exact positive minima above (Figure 2(a)).
5.2
K3,3 Cocycle Frustration and Exploratory Computational Diagnostics
Why did our exploratory greedy descent over arbitrary non-bilinear sign matrices S ∈{−1, +1}64×64
on the 64 × 64 bipartite component (as well as simulated annealing over 6 × 6 F2 bilinear forms
of ranks 2 through 6) converge to the exact same value cnd
4 = −0.0041924153 · 2−14 achieved by
B5?
The topological reason is the K3,3 cocycle frustration law (thm_K33_cocycle_frustration):
for any sign assignment S : A×B →{−1, +1} and any K3,3 grid {x1, x2, x3}×{y1, y2, y3} ⊆EF5
in which Q5(x1 ⊕x2) = Q5(x2 ⊕x3) = Q5(y1 ⊕y2) = Q5(y2 ⊕y3) = 1 and Q5(x1 ⊕x3) =
Q5(y1 ⊕y3) = 0, multiplying the four inner red 4-cycle signs cancels all internal edges modulo 2
and yields identically
sgnS
Cred,11
4

· sgnS
Cred,12
4

· sgnS
Cred,21
4

· sgnS
Cred,22
4

= sgnS
Cblue
4

.
(14)
Whenever all four red C4’s carry sign −1, their product (−1)4 = +1 forces the outer blue C4
to carry sign +1. Exact zero-float enumeration in verify_c89c_independent_crosscheck.py
11


Trivial
(B = 0)
Best Rank-1
(1,048,576
exhaustive)
Canonical
Rank-2 B5
(This Work)
64x64 Non-
Bilinear SA
(Frust. Wall)
−5.0
−2.5
0.0
2.5
5.0
7.5
10.0
12.5
C4 coefficient c4 ⋅214 × 103
+8.42
+0.01
-4.19
-4.19
+10.97
+2.56
-1.65
-1.65
(a) Exact Rank-1 Wall vs. Rank-2 Breakthrough (K6)
Non-degenerate cnd
4 × 103
Total c4 (incl. blue deg. +2.55 × 10−3)
m = 3
(N = 26)
m = 4
(N = 28)
m = 5
(N = 210)
m = 6
(N = 212)
m = 7
(N = 214)
101
102
103
104
105
106
Non-degenerate C4 count (anchored at x1 = 0)
48
4
384
72
3,072
784
24,576
7,200
(b) Universal VO −(2m, 2) Rank-2 Separation Law
Nred(m) = 3 ⋅23m −5 (100% sign −1)
Nblue(m) = (2m −2 −1)22m −1 (100% sign +1)
Ratio Nred/Nblue →3
0
2
4
6
8
10
12
14
Red/Blue C4 ratio Nred/Nblue
Figure 2: (a) Exact rank-1 impossibility wall across all 1,048,576 rank-1 bilinear forms (eval-
uated at p = 1105/1541, cnd
4
≥+1.33 × 10−5 · 2−14 > 0) versus the sharp transition to
cnd
4 = −4.192 × 10−3 · 2−14 (total c4/234 = −1.645 × 10−3 · 2−14 < 0) at canonical rank 2, match-
ing our exploratory 64 × 64 non-bilinear local-search wall. (b) Exact anchored non-degenerate
C4 counts Nred(m) = 3 · 23m−5 (100% sign −1) and Nblue(m) = (2m−2 −1)22m−1 (100% sign
+1) for m = 3, . . . , 7, approaching ratio 3.
proves that every one of the 784 anchored blue C4’s sits in exactly 192 such frustrated K3,3
grids, and every one of the 3072 anchored red C4’s sits in exactly 196 such grids, satisfying the
exact double-counting identity 784 × 192 × 4 = 3072 × 196 = 602,112.
Finally, as exploratory computational diagnostics (distinct from our archived machine-checked
proofs in Section 6), we recorded three negative observations delineating the empirical boundary
of this construction:
1. 60-orbit KKT rigidity: All 53 pinned {0, 1} orbits of [Jac2026] have strictly blocking gra-
dients (minimum magnitude |∂c6/∂qoid| = 6.24 × 10−4 · 2−14 on (n1, n2, z8, z9) = (0, 0, 0, 1),
over 59× larger than our entire c4a4 shift), so no non-F5 Cayley orbit opens a descent
direction at a = 924/3263.
2. Bent-function K6 invariance: Van Horn’s degree-4 bent switching Q′ = Q5 ⊕1F5∪G5 [11]
(which reduces K7 by 3.08%) has identical K6 density to Q5 (both pure and with p =
1105/1541 on G5, agreeing to 10−16), and standard Maiorana–McFarland/APN/Partial-
Spread bent functions on F10
2 yield much worse K6 densities (≥1.187 · 2−14).
3. Higher-clique limitation on K7 PR #519: On the 256-offset odd-parity bipartite cut of
K7 PR #519 [12], Q does not degenerate to a rank-2 disjunction; higher-rank bilinear
forms achieve only −5.6% non-degenerate C4 cancellation on held-out samples, which is
outweighed by the +15.3% degenerate red C4 overhead (because PR #519 uses a red di-
agonal). This highlights that the rank-2 OR-degeneration of Theorem 2.2 is the decisive
structural ingredient behind negative total c4.
6
Formal Verification and Layered Epistemic Boundary
To keep the exact scope of each proof layer completely transparent, Table 2 separates what is
proved inside the Lean 4.36.0 kernel, what is certified by AST-audited zero-float Python verifiers,
what is certified by exact integer matrix recomputation, and what rests on the self-contained
mathematical proofs in Sections 2–4 (such as the reverse span span(Fm ⊕Fm) = Um, the all-
m counts in Proposition 2.4, and the bridge from the graphon homomorphism integral to the
12


Erdos
(1962)
Thomason
(1989)
Franek
(2002)
DFL
(2012)
Pul
(2026)
Jac
(2026)
This Work
(2026)
0.75
0.80
0.85
0.90
0.95
1.00
1.05
Upper bound on c6 ⋅214
1.0000
0.7794
0.7448
0.7444
0.7412
0.7407
0.7407
(a) Historical Progression of C89c (K6, 1962–2026)
0
1
2
3
4
5
6
7
(c6 ⋅214 −0.74065) × 104
[Pul2026]
(1024 Cayley)
[Jac2026]
(1024 VO(10))
This Work
(2048 Rank-2)
0.7411769017
0.7406983191
0.7406877629
(b) 2026 Frontier Zoom (Exact Gap −1.056 × 10−5)
Figure 3:
(a) Historical progression of upper bounds on Erdős’s K6 Ramsey multiplic-
ity constant C89c from 1962 to 2026.
(b) High-precision zoom on the 2026 frontier
comparing [Pul2026], [Jac2026], and our new 2048-part rank-2 bilinear upper bound
0.7406877629352 . . . · 2−14.
Eulerian polynomial coeﬀicients). All three JSON certificate digests reproduce deterministically
on reload.
7
Discussion and Open Problems
We have uncovered the algebraic mechanism behind balanced rank-2 bilinear sign-refinements
of elliptic quadric graphons VO−(2m, 2): the collapse of Qm to a rank-2 Boolean disjunction
Qm = ℓ1 ∨ℓ2 on the difference space Um = span(Fm ⊕Fm) enables exact 100% separation
of red (−1) and blue (+1) 4-cycles across all dimensions m ≥3, while gauge-covariant vertex
transitivity and Eulerian parity annihilation preserve complete analytic tractability. For K6, this
produces the new exact upper bound C89c ≤0.74068776293521625451 . . .·2−14 via a remarkably
compact 3-value 2048-part step graphon with entries {0, 1415/3263, 1}.
Two natural open problems emerge immediately from this work:
1. Diagonal-coincidence elimination via continuous or higher-order splitting: Roughly
60.8% of our −0.004192 · 2−14 non-degenerate C4 gain is offset by the +0.002547 · 2−14 blue
degenerate C4 term coming from the blue diagonal Q5(0) = 0. Finding a coupled non-
factorable sign kernel on U5×[0, 1] that suppresses degenerate coincidences without diluting
non-degenerate red C4 cancellation would immediately push C89c below 0.740672 · 2−14.
2. Multi-cut and higher-m non-Cayley refinements:
Determining whether m = 6
(VO−(12, 2), 4096 →8192 blocks) or multi-flat bent-function switchings admit bipartite
cuts with rank-2 or rank-3 OR-degeneration could extend this algebraic framework to new
world records on K7 (C89d) and K8.
Acknowledgments and Transparency Disclosure
This research was conducted by Lluis Eriksson (Independent Researcher, Östersund, Sweden)
with AI assistance from Google Antigravity for exploratory computation, exact symbolic/zero-
float verification scripts, Lean 4.36.0 formalization, and manuscript preparation under human
direction and review. All source code, zero-float verifiers, exact certificates, and the standalone
Lean 4.36.0 formalization are publicly archived under the MIT license at https://github.com/
lluiseriksson/c89c-ramsey-k6-bilinear-refinement. The manuscript is licensed under
CC-BY-4.0, metadata under CC0-1.0, and governed by AIRR-FOUNDER-1.0.
13


Table 2: Summary of independent machine-checked verification artifacts and their exact scope.
Artifact
Exact Scope Certified
Status / Digest
C89cBilinearRefinement.lean
(Pure Lean 4.36.0 Init)
36/36 theorems: all-m Thm. 2.2(i),(iii),
Fm ⊕Fm ⊆Um, all-m Thm. 2.3; Boolean
gauge identities & swapPair0 invariance of
Thm. 3.1; universal parity-sum
annihilation & K6 degree-sum arithmetic
(assuming m̸ = 2) of Thm. 3.2; K3,3
cocycle; finite-N collision bound; universal
Phom(r, d −r, d) = ghom(r, d), witness
evaluation, strict record vs. [Jac2026],
and global Bernstein domination on [0, 1]
(on the declared polynomials).
-DwarningAsError=true,
0 sorry, 0 native_decide,
standard axioms only (0
axioms on record).
verify_c89c_exact_
eulerian.py (AST-audited
zero-float)
Thms. 2.2–2.3 (m = 3, 4, 5, 6), Thm. 3.2
(all 32,768 K6 subgraphs ×64 bits), exact
integer c4, c6, c8 via 6+1 points, exhaustive
1,048,576 rank-1 wall at both
p = 1105/1541 and 2339/3263, exhaustive
2048 × 2048 transitivity (11 gens), exact
record fraction.
ZERO_FLOAT_AST_CLEAN;
master_sha256:
a7d6b9f9...72456dd6.
verify_c89c_independent_
crosscheck.py (AST-audited
zero-float)
Literal 128 × 128 (K4) matrix = Eulerian
formula; full literal 512 × 512 (K5) exact
integer count (exhaustive 512 × 512
transitivity) matching [Nutz2026]
verbatim; exact K3,3 counts (192/blue,
196/red, 784 · 192 · 4 = 3072 · 196).
ZERO_FLOAT_AST_CLEAN;
crosscheck_sha256:
0c76771b...8b239f76.
verify_f0_and_2048_
literal_crt.py (Exact
integer verifier)
Independently recomputes all 10 exact
integer coeﬀicients of f0(p) directly from
(Q5, F5) via 55 verified Aut(Q5, F5)
generators (14 orbits) at 10 integer points;
evaluates literal 2048 × 2048 integer
matrix (p = 3/4, d = 8) on F-edge
(0, 256) + (0, 1280) for a ∈{0, 1/8, 2/8}
confirming strict drop and quartic ratio
3675232/229759 ≈15.9960 ≈24.
Bit-exact integer assertions
passed;
f0_2048_exact_sha256:
63fbb6ec...0e03b94f.
References
[1] P. Erdős, On the number of complete subgraphs contained in certain graphs, Magyar Tud.
Akad. Mat. Kutató Int. Közl. 7 (1962), 459–474.
[2] A. W. Goodman, On sets of acquaintances and strangers at any party, Amer. Math.
Monthly 66 (1959), 778–783.
[3] A. Thomason, A disproof of a conjecture of Erdős in Ramsey theory, J. London Math. Soc.
(2) 39 (1989), 246–255.
[4] F. Franek, On Erdős’s conjecture on multiplicities of complete subgraphs: lower upper bound
for cliques of size 6, Combinatorica 22 (2002), 451–454.
[5] A. Deza, F. Franek, and M. Liu, A computational approach to Erdős’s conjecture on mul-
tiplicities of complete subgraphs, J. Combin. Math. Combin. Comput. 82 (2012), 185–197.
[6] O. Parczyk, S. Pokutta, C. Spiegel, and T. Szabó, New Ramsey multiplicity bounds and
search heuristics, Found. Comput. Math. (2024), doi:10.1007/s10208-024-09675-6.
14


[7] A. R. Pullagurla, Certified S4 ×S4 ×S2 Cayley step graphon for the Ramsey multiplicity of
K6: c6 < 0.7411769017·2−14, Zenodo archive doi:10.5281/zenodo.24571557 (Nov 2026).
[8] Jacob (@Jac0xb), Certified VO−(10, 2) step graphon for the Ramsey multiplicity of K6:
c6 ≤0.7406983191 · 2−14, teorth/optimizationproblems constant C89c, GitHub reposi-
tory Jac0xb/c89c-ramsey-k6-lean, commit 7fbd2cd (Nov 2026).
[9] R. Pinho, 256-part binary Cayley step graphon for the Ramsey multiplicity of K5 (C89b <
0.001648970526), teorth/optimizationproblems constant C89b (2026).
[10] M. Nutz, 512-part non-Cayley balanced rank-2 bilinear sign-refinement for the Ramsey
multiplicity of K5 (C89b < 0.001648779435), teorth/optimizationproblems constant C89b
(2026).
[11] M. Van Horn, Upper bound C89d ≤0.6614986139 · 2−20 via a degree-4 bent function on F10
2 ,
teorth/optimizationproblems PR #495 (2026).
[12] R. Pinho, Candidate upper bound C89d ≤0.661372438711·2−20 refining Van Horn’s switch-
ing, teorth/optimizationproblems PR #519 (2026).
15
