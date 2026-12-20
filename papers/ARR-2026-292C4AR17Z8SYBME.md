# Explicit Decompositions, Binary Rank-Three Classification, and Analytic-Spread Obstructions for Seyed Fakhari's Stanley Depth Conjecture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-292C4AR17Z8SYBME/](https://airr.science/papers/ARR-2026-292C4AR17Z8SYBME/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-292C4AR17Z8SYBME/ARR-2026-292C4AR17Z8SYBME-v1.pdf](https://airr.science/papers/ARR-2026-292C4AR17Z8SYBME/ARR-2026-292C4AR17Z8SYBME-v1.pdf)
- **AIRR Identifier:** `ARR-2026-292C4AR17Z8SYBME` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem196
- **AIRR-RATING-1.4 Screening:** 4.70/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026292c4ar17z8sybme.v1](https://n2t.net/ark:/77985/a1arr2026292c4ar17z8sybme.v1)

## How to Cite

> Lluis Eriksson (2026). Explicit Decompositions, Binary Rank-Three Classification, and Analytic-Spread Obstructions for Seyed Fakhari's Stanley Depth Conjecture. AIRR.SCIENCE, ARR-2026-292C4AR17Z8SYBME (v1). https://airr.science/papers/ARR-2026-292C4AR17Z8SYBME/

```bibtex
@article{arr_2026_292c4ar17z8sybme,
  author  = {Lluis Eriksson},
  title   = {{Explicit Decompositions, Binary Rank-Three Classification, and Analytic-Spread Obstructions for Seyed Fakhari's Stanley Depth Conjecture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-292C4AR17Z8SYBME (v1)},
  url     = {https://airr.science/papers/ARR-2026-292C4AR17Z8SYBME/},
}
```

## Abstract

In 2013, S.~A.~Seyed Fakhari conjectured (Collect.\ Math.\ 64, 351-362, Conjecture~2.6) that for every nonzero proper integrally closed monomial ideal I in S = K[x_1,,x_n] over a field K, one has _S(S/I) n - (I) and _S(I) n - (I) + 1, where (I) is the analytic spread of I. The conjecture remains open in general. Combining the depth inequality _S(S/I) n - (I) of Hoa and Trung (Acta Math.\ Vietnam.\ 43 (2018), Lemma~1.5) with known partial cases of Stanley's conjecture immediately yields Conjecture~2.6 for every nonzero proper integrally closed monomial ideal satisfying n 4, (I) 2, (I) n - 1, or (I) 6 (via theorems of Apel, Katth\"an and Seyed Fakhari, Ichim, Katth\"an and Moyano Fern\'andez, and Katth\"an). Building on this baseline, our original contributions are fourfold: (1) an explicit, self-contained Stanley decomposition in all dimensions for every integrally closed monomial ideal admitting a 2-generator monomial reduction (x^a, x^b), using an exact ceiling parametrization and principal successive colons; (2) a complete elementary hand proof classifying all \0,1\-antichains of row-rank 3 (maximal size 4, unique maximal class corresponding to x_E(x_A, x_B)(x_C, x_D), admitting no 5th minimal generator at spread 3), together with an explicit tensor-product derivation of the spread-3 bounds and an analytic-spread equality proof for squarefree ideals with private variables; (3) a self-contained affine-algebra proof of universal saturation monotonicity _S'((I: x_i^) S') _S(I) (hence _S'((I: x_i) S') _S(I) for squarefree ideals) alongside explicit counterexamples showing that single-colon monotonicity fails even for 3-variable integrally closed monomial ideals with _S(I) = (G(I)) (namely I = (z^3, x^2 y^2), with _S(I) = 2 and _S(I: x) = 3) and also for 4-variable 2-reduction ideals (I = (y^3, x^3 z^3 w)); and (4) an explicit 4-variable integrally closed monomial i

## Full Text

AIRR.SCIENCE · ARR-2026-292C4AR17Z8SYBME v1 [Mathematics] 19 Dec 2026

Explicit Decompositions, Binary Rank-Three Classification, and
Analytic-Spread Obstructions for Seyed Fakhari’s Stanley Depth
Conjecture
Lluis Eriksson
December 19, 2026

Abstract
In 2013, S. A. Seyed Fakhari conjectured (Collect. Math. 64, 351-362, Conjecture 2.6) that for
every nonzero proper integrally closed monomial ideal I in S = K[x1 , . . . , xn ] over a field K, one has
sdepthS (S/I) ≥ n − ℓ(I) and sdepthS (I) ≥ n − ℓ(I) + 1, where ℓ(I) is the analytic spread of I. The
conjecture remains open in general.
Combining the depth inequality depthS (S/I) ≥ n − ℓ(I) of Hoa and Trung (Acta Math. Vietnam. 43 (2018), Lemma 1.5) with known partial cases of Stanley’s conjecture immediately yields
Conjecture 2.6 for every nonzero proper integrally closed monomial ideal satisfying n ≤ 4, ℓ(I) ≤ 2,
ℓ(I) ≥ n − 1, or µ(I) ≤ 6 (via theorems of Apel, Katthän and Seyed Fakhari, Ichim, Katthän
and Moyano Fernández, and Katthän). Building on this baseline, our original contributions are
fourfold: (1) an explicit, self-contained Stanley decomposition in all dimensions for every integrally
closed monomial ideal admitting a 2-generator monomial reduction (xa , xb ), using an exact ceiling
parametrization and principal successive colons; (2) a complete elementary hand proof classifying all {0, 1}-antichains of row-rank 3 (maximal size 4, unique maximal class corresponding to
xE (xA , xB )(xC , xD ), admitting no 5th minimal generator at spread 3), together with an explicit
tensor-product derivation of the spread-3 bounds and an analytic-spread equality proof for squarefree ideals with private variables; (3) a self-contained affine-algebra proof of universal saturation
′
′
monotonicity ℓS ′ ((I : x∞
i ) ∩ S ) ≤ ℓS (I) (hence ℓS ′ ((I : xi ) ∩ S ) ≤ ℓS (I) for squarefree ideals)
alongside explicit counterexamples showing that single-colon monotonicity fails even for 3-variable
integrally closed monomial ideals with ℓS (I) = rank(G(I)) (namely I = (z 3 , x2 y 2 ), with ℓS (I) = 2
and ℓS (I : x) = 3) and also for 4-variable 2-reduction ideals (I = (y 3 , x3 z 3 w)); and (4) an explicit
4-variable integrally closed monomial ideal I = (xv : v ∈ V (P (D))) (with 15 integral vertices obtained
via a 29-digit exact scaling D) satisfying ℓS (I) = 3 and ℓSi (I ∩ Si ) = 3 for every i ∈ {0, 1, 2, 3},
disproving universal coordinate-restriction drop beyond the full-rank case.
Principal analytical proofs are presented completely in the text, citing standard theorems explicitly.
Selected finite identities, integer-scaled combinatorial lemmas, and fixed-instance certificates are
corroborated by exact Python scripts (verify zero float.py), 50-digit checks of Theorems 6.1(c)
and 6.2(b) (hp check.py), and a pure-Init Lean 4.36.0 file of 42 audited declarations replayed with
leanchecker (fresh mode) using only subsets of {propext, Classical.choice, Quot.sound}.

1

Introduction, Literature Baseline, and Conventions

Let K be a field, let S = K[x1 , . . . , xn ] (n ≥ 1) be the polynomial ring with standard Zn -grading
and maximal homogeneous ideal m = (x1 , . . . , xn ). A Stanley decomposition of a finitely generated
Zn -graded S-module M is a finite direct sum decomposition as a Zn -graded K-vector space,
M=

s
M

uj K[Zj ],

j=1

1


where each uj ∈ M is homogeneous and each Zj ⊆ {x1 , . . . , xn } is a subset of variables such that
uj K[Zj ] is a free K[Zj ]-submodule of M . The Stanley depth of the decomposition is min1≤j≤s |Zj |, and
sdepthS (M ) is the maximum Stanley depth over all Stanley decompositions of M (with sdepthS (0) = ∞).
Throughout, when decomposing monomial quotients S/J, we identify S/J as a Zn -graded K-vector
space with the span of its standard monomials {xu : xu ∈
/ J}, so degree-shifted expressions such as
g(S/J) denote the K-span of {gxu : xu ∈
/ J}. L
For a nonzero proper ideal I ⊊ S, let R(I) = k≥0 I k tk be its Rees algebra and F(I) = R(I)/mR(I)
its special fiber ring. The analytic spread of I is ℓS (I) = dim F(I) (written ℓ(I) when S is clear from
context), satisfying 1 ≤ ℓS (I) ≤ min(n, µ(I)), where µ(I) = |G(I)| is the minimal number of generators
of I. For bookkeeping in ideal-theoretic intersections and saturations, we adopt globally the auxiliary
conventions
ℓR (0) = 0,
G(0) = ∅,
rank(∅) = 0,
ℓR (R) = 0
for any polynomial ring R (note that literally dim F(R) = 1, since F(R) ∼
= K[t]; this auxiliary value 0
is used solely when an intersection or saturation becomes trivial, and every inequality below also holds
under the literal value 1 whenever the original ideal is nonzero).
Stanley’s 1982 conjecture predicted sdepthS (M ) ≥ depthS (M ) for all finitely generated Zn -graded
S-modules. For quotients S/I arising from non-partitionable Cohen-Macaulay simplicial complexes, the
general conjecture was disproved by Duval, Goeckner, Klivans, and Martin [5]. Earlier, observing that
normal monomial ideals satisfy limk→∞ depthS (S/I k ) = n − ℓ(I) (see [6, 17]), S. A. Seyed Fakhari [12]
proposed the following weaker conjecture for integrally closed monomial ideals (note that without integral
closure both inequalities fail: by Example 2.5 of [12], I = (x21 , x22 , x1 x2 x3 , x1 x2 x4 ) ⊂ K[x1 , x2 , x3 , x4 ]
has ℓ(I) = 2, sdepthS (S/I) = 0 < 2 = n − ℓ(I), and sdepthS (I) ≤ 2 < 3 = n − ℓ(I) + 1):
Conjecture 1.1 (Seyed Fakhari [12], Conjecture 2.6). Let I ⊊ S = K[x1 , . . . , xn ] be a nonzero proper
integrally closed monomial ideal with analytic spread ℓ(I). Then
sdepthS (S/I) ≥ n − ℓ(I)

and

sdepthS (I) ≥ n − ℓ(I) + 1.

(1)

Previously established classes include weakly polymatroidal ideals generated in a single degree
[12, 13], squarefree monomial ideals generated in a single degree [13, Theorem 3.3], and powers of edge
ideals of forests with at least one edge ([12] for the quotient inequality and [14, Corollary 3.5] for the
ideal inequality).
Literature synthesis (baseline resolved cases). A foundational inequality due to Hoa and Trung
[8, Lemma 1.5] states that for every nonzero proper monomial ideal I ⊊ S and all integers m, k ≥ 1,
depthS (S/I m ) ≥ depthS (S/I mk )

and

lim depthS (S/I k ) = n − ℓ(I).

k→∞

Setting m = 1 for an integrally closed monomial ideal I = I and applying Auslander-Buchsbaum
immediately yields:
depthS (S/I) ≥ n − ℓ(I)
and
pdS (S/I) ≤ ℓ(I).
(2)
Note that Stanley depth depends only on the monomial structure (not on K), and depthS (S/I) is
unchanged under field extension K ,→ K, so (2) and the cited Stanley-depth bounds hold over every field
K. Combining (2) (and the depth lemma depthS (I) = depthS (S/I) + 1 for 0 ̸= I ⊊ S) with published
results immediately establishes Conjecture 1.1 in all of the following cases (Theorem 3.2):
 ℓ(I) = n: sdepthS (S/I) ≥ 0 and sdepthS (I) ≥ 1 (Proposition 3.1(i)).
 ℓ(I) = n − 1: depthS (S/I) ≥ 1 and depthS (I) ≥ 2, whence sdepthS (S/I) ≥ 1 (Bruns-KrattenthalerUliczka [3, Proposition 2.13]; also Proposition 3.1(ii)) and sdepthS (I) ≥ 2 (Apel [2, Part I,
Corollary 3]).

2


 ℓ(I) ≤ 2: depthS (S/I) ≥ n − 2, so both inequalities follow from Katthän and Seyed Fakhari [11,
Lemma 4.3].
 n ≤ 4: every integer ℓ(I) ∈ {1, 2, 3, 4} falls into one of the three bullets above!
 µ(I) ≤ 6: Stanley’s conjecture holds for both S/I and I when µ(I) ≤ 5 by Ichim, Katthän,
and Moyano Fernández [9, Theorem 1.2 of arXiv:1408.4255], and when µ(I) = 6 by Katthän
[10, Theorem 7.4]. Combining with (2) yields sdepthS (S/I) ≥ depthS (S/I) ≥ n − ℓ(I) and
sdepthS (I) ≥ depthS (I) = depthS (S/I) + 1 ≥ n − ℓ(I) + 1.

Conventions and verification boundaries. Throughout, G(I) denotes the minimal set of monomial
generators of a monomial ideal I, identified when convenient with
of exponent vectors in Nn
Qnits set
ui
n
u
u
(N = {0, 1, 2, . . . }), and E(I) := {u ∈ N : x ∈ I}. We write x = i=1 xi , supp(I) := {i ∈ [n] : ∃ g ∈
G(I), gi > 0} (a set of indices, where [n] = {1, . . . , n}), and rank(G(I)) = dim spanR (G(I)). For vectors
k
u, v ∈ N
Q , u ≤ v denotes coordinatewise inequality and u ⪇ v denotes u ≤ v with u ̸= v. For X ⊆ [n],
xX := i∈X xi (with x∅ = 1). Only in Theorem 6.2(b) and Appendix A are coordinates indexed by
{0, 1, 2, 3} to match the Lean and JSON certificates verbatim.
We also note the standard tensor-product property of Stanley decompositions (e.g., [3, Proposition 2.10]): if S1 , S2 are polynomial rings in disjoint variable sets and Mi is a finitely generated
multigraded Si -module, then pairwise tensoring Stanley spaces yields sdepthS1 ⊗K S2 (M1 ⊗K M2 ) ≥
sdepthS1 (M1 ) + sdepthS2 (M2 ).
Principal results and selected supporting calculations carry explicit labels:
1. Analytical : proved in the text (for all n ≥ 1 and all fields K), citing standard or explicitly named
results (integral closure, Gordan’s lemma, polyhedral face theory, integral extensions, Taylor
resolution, Krull’s principal ideal theorem, Auslander-Buchsbaum, Stiemke’s theorem, and the cited
papers in the bibliography).
2. Exact script certificate: finite exact rational/integer checks in
scripts/verify zero float.py (Python 3.12; accompanied by a syntactic AST check flagging
float literals/calls/true-divisions, which is not a general runtime proof of floating-point absence).
3. High-precision check : 50-digit mpmath checks in scripts/hp check.py covering specifically the
arithmetic of the two examples in Theorems 6.1(c) and 6.2(b) (reading the same data/results.json
input; it does not re-run the 256-mask enumeration or the 24 reduction cases).
4. Lean 4.36.0 file: pure-Init Lean 4.36.0 (lean/IntegrallyClosedSdepth.lean, warningAsError
= true), replayed with the same Lean 4.36.0 kernel via leanchecker in fresh mode (not an independent kernel implementation). Its 42 audited declarations check selected general integer/combinatorial
lemmas and specified fixed-instance identities; they do not formalize the full 70-tuple rational vertex
enumeration, LCM computation, completeness of the 15 vertices, or classification uniqueness.

2

Newton Polyhedron and Analytic Spread

All faces of polyhedra in this paper are assumed nonempty unless stated otherwise. For a nonzero
proper monomial ideal I ⊊ S, its Newton polyhedron is
NP(I) = conv(E(I)) + Rn≥0 = conv(G(I)) + Rn≥0 ⊆ Rn≥0 .
Its integral closure I is a monomial ideal ([16, Proposition 1.4.2]) satisfying I = (xu : u ∈ NP(I)∩Nn ) ([16,
Proposition 1.4.6]). A nonempty face F of NP(I) is compact (bounded) if and only if its recession cone
rec(F ) = {r ∈ Rn≥0 : F +r ⊆ F } is {0}. Equivalently, a nonempty face F ⊊ NP(I) is compact if and only
3


if there exist w ∈ Rn>0 and c > 0 such that w · x ≥ c for all x ∈ NP(I) and F = {x ∈ NP(I) : w · x = c}.
(Necessity: take a supporting vector w ∈ Rn≥0 exposing F ; if wi = 0 then ei ∈ rec(F ), contradicting
compactness; since 0 ∈
/ NP(I), c > 0. Sufficiency: w · r > 0 for all r ∈ Rn≥0 \ {0}, so rec(F ) = {0}.)
If F is a compact face supported by w ∈ Rn>0 with w · x = c > 0, then 0 ∈
/ aff(F ), so its vertex set
V (F ) satisfies
dim(F ) + 1 = dim aff(V (F )) + 1 = dim spanR (V (F )) = rank(V (F )).

(3)

The following polyhedral formula for the analytic spread is classical (see Singla [15, Corollary 4.10]); we
include a short proof valid over every field K.
Proposition 2.1 (Analytical; cf. [15], Corollary 4.10). For every nonzero proper monomial ideal
I ⊊ S = K[x1 , . . . , xn ],
ℓS (I) = ℓS (I) = max{dim F + 1 : F is a compact face of NP(I)}.
In particular, ℓS (I) ≤ rank(G(I)) ≤ min(n, µ(I)).
Proof. Let C = cone({(g, 1) : g ∈ G(I)}) + (Rn≥0 × {0}) ⊂ Rn+1 , a closed rational polyhedral cone
whose slice at height t = 1 is NP(I). By Gordan’s lemma, the affine semigroup H = C ∩ Zn+1 is
L
finitely generated, and B = K[H] = k≥0 I k tk satisfies R(I) ⊆ R(I) ⊆ B. Every lattice point of C
is a nonnegative rational combination of its listed integral generators {(g, 1) : g ∈ G(I)} and {(ei , 0)}
(because the corresponding feasible linear system has rational coefficients and therefore admits a rational
solution). Clearing denominators shows every monomial generator of B has a positive integer power in
R(I), so both inclusions are integral extensions. By lying-over, going-up, and incomparability, for any
integral extension A ⊆ A′ and ideal a ⊂ √
A one has dim(A/a) = dim(A′ /aA′ ). Taking a = mR(I) yields
ℓS (I) = ℓS (I) = dim(B/mB) = dim(B/ mB).
For each inclusion-maximal compact face F of NP(I), let GF = cone({(v, 1) : v ∈ F }) and let
pF ⊂ B be the monomial ideal generated by all monomials xu tk with (u, k) ∈
/ GF . Since GF is a face of
C, pF is a monomial prime ideal of B. We claim that
\
√
mB =
pF .
(4)
F maximal compact

First, if xu tk ∈ mB, then (u − ei , k) ∈ C for some i. If (u, k) lay in GF for a compact face F supported
by (w, −c) with w ∈ Rn>0 and c > 0, then w · (u − ei ) − ck = −wi < 0, contradicting (u − ei , k) ∈ C.
Hence mB ⊆ pF for every maximal compact face F ; since pF is radical, the left-hand side of (4) is
contained in the right-hand side.
Conversely, the right-hand side of (4) is a monomial ideal. Let xu tk be a monomial belonging to
it. If k = 0, then u ̸= 0 (as (0, 0) ∈ GF ), so xu ∈ m ⊆ mB. If k ≥ 1, let G be the unique face of C
(possibly G = C) containing (u, k) in its relative interior, and let F = {v ∈ Rn : (v, 1) ∈ G} be the
corresponding nonempty face of NP(I). Since xu tk ∈ pF for every maximal compact face, F cannot be
compact. Pick a nonzero r ∈ rec(F ) ⊆ Rn≥0 ; then (r, 0) ∈ rec(G)
Pn ⊆ G (as G is a face of C containing
(u, k) + m(r, 0) for all m ≥ 0 and is closed). Write (r, 0) = j=1 rj (ej , 0) with rj ≥ 0 and pick i with
ri > 0. Since each (ej , 0) ∈ C and G is a face of C, we obtain (ei , 0) ∈ G. Because (u, k) ∈ relint(G),
there exists an integer N ≥ 1 such that N (u, k) − (ei , 0) ∈ G ⊂ C, hence (xu tk )N ∈ xi B ⊆ mB. This
proves (4) over every field K.
√
Consequently, the minimal primes of mB are precisely the primes pF for maximal compact faces
F . Each quotient B/pF ∼
= K[GF ∩ Zn+1 ] is an affine semigroup ring whose Krull dimension equals
n+1
rankZ (Z(GF ∩ Z
)) = dim GF = dim F + 1 (since GF is a rational cone, its lattice points span its
real linear hull; see [6, Chapter 6]). Thus ℓS (I) = maxF (dim F + 1). Since every vertex of NP(I) lies in
G(I), (3) gives ℓS (I) ≤ rank(G(I)) ≤ min(n, µ(I)).
4


3

Baseline Resolved Cases and Elementary Positivity

For completeness, we include an elementary finite cell proof that m ∈
/ Ass(S/I) =⇒ sdepthS (S/I) ≥ 1
(a special case of [3, Proposition 2.13]; see also [7]) together with the top-spread criterion (now also an
immediate corollary of (2)) and the consolidated literature baseline.
Proposition 3.1 (Analytical; cf. [3], Proposition 2.13). Let I ⊊ S = K[x1 , . . . , xn ] be a nonzero proper
monomial ideal.
(i) sdepthS (I) ≥ 1.
(ii) If m ∈
/ Ass(S/I) (equivalently depthS (S/I) ≥ 1), then sdepthS (S/I) ≥ 1.
Proof. For each k ∈ [n], set dk = max{gk : g ∈ G(I)}. Use standard empty-set conventions: {0, . . . , dk −
1} = ∅ when dk = 0, and an empty Cartesian product (for n = 1) is a singleton. For u ∈ Nn , set
F (u) = {k ∈ [n] : uk ≥ dk } and π(u)k = min(uk , dk ). Because no generator exceeds dk in coordinate k,
we have u ∈ E(I) ⇐⇒ π(u) ∈ E(I). Thus Nn partitions into finitely many disjoint cells
n

Cv = {u ∈ N : uk = vk for vk < dk , uk ≥ dk for vk = dk },

v ∈ B :=

n
Y

{0, . . . , dk },

k=1

each contained entirely in E(I) or entirely in Nn \ E(I).
v K[x : k ∈ F (v)] of
For (i): every cell Cv with v ∈ E(I) and F (v) ̸= ∅ gives the Stanley space xQ
k
dimension |F (v)| ≥ 1.Q
Group the remaining points v ∈ B0 ∩ E(I) (where B0 := nk=1 {0, . . . , dk − 1})
by v̄ = (v2 , . . . , vn ) ∈ nk=2 {0, . . . , dk − 1}. For each v̄, the set {t ∈ {0, . . . , d1 − 1} : (t, v̄) ∈ E(I)} is
upward-closed, so if nonempty it is [t0 , d1 − 1]; gluing it with C(d1 ,v̄) (note F (d1 , v̄) = {1}) yields the
single Stanley space xt10 xv̄ K[x1 ] of dimension 1 (if empty and (d1 , v̄) ∈ E(I), retain C(d1 ,v̄) = xd11 xv̄ K[x1 ]).
For (ii): assume m ∈
/ Ass(S/I). For u ∈ Nn and k ∈ [n], let clk (u) replace uk by max(uk , dk ). If
max(0,dk −uk )
u∈
/ E(I) satisfied clk (u) ∈ E(I) for all k, then xk
∈ (I : xu ) for all k, so mN ⊆ (I : xu ) for large
N , forcing m ∈ Ass(S/I), a contradiction. Thus every v ∈ B0 \ E(I) admits a smallest index k(v) ∈ [n]
with clk(v) (v) ∈
/ E(I). Keep all cells Cv with v ∈ B \ E(I) and |F (v)| ≥ 2 intact (dimension ≥ 2). Assign
each v ∈ B0 \ E(I) with k = k(v) to the unique 1-dimensional cell Cclk (v) (where F (clk (v)) = {k}). For
fixed k and v̄ = (vj )j̸=k with vj < dj and (dk , v̄) ∈
/ E(I), the condition clj (v(t)) ∈ E(I) (where v(t) sets
coordinate k to t) is upward-closed in t for every j < k. Hence {t ∈ {0, . . . , dk − 1} : k(v(t)) = k} is
either empty or an interval [t0 , dk − 1]; gluing it to C(dk ,v̄) gives xv(t0 ) K[xk ] (or x(dk ,v̄) K[xk ] if empty) of
dimension 1. This partitions Nn \ E(I) into finitely many Stanley spaces of dimension ≥ 1.
Theorem 3.2 (Top-Spread Criterion and Baseline Resolution). Let I ⊊ S = K[x1 , . . . , xn ] be a nonzero
proper integrally closed monomial ideal.
(a) (Direct polyhedral proof + Lean; also follows from (2).) If m ∈ Ass(S/I), then ℓ(I) = n.
(b) (Synthesis of [8, 2, 3, 11, 9, 10].) Conjecture 1.1 holds unconditionally over every field K whenever
any of the following conditions holds:
ℓ(I) ≥ n − 1,

ℓ(I) ≤ 2,

n ≤ 4,

or

µ(I) ≤ 6.

Proof. (a) Since m ∈ Ass(S/I), pick a nonzero socle element f + I ∈ S/I annihilated by m. Because I is
a monomial ideal, every surviving monomial term xu of f satisfies xu ∈
/ I and xu+ek ∈ I for all k ∈ [n],
i.e., (I : xu ) = m. Since I is integrally closed, u ∈
/ NP(I), while u + ek ∈ NP(I) for all k. Choose an
irredundant facet representation of the full-dimensional polyhedron NP(I). Since u ∈
/ NP(I), it strictly
violates at least one facet-defining inequality w · x ≥ c: we have w · u < c and w · (u + ek ) ≥ c for all
5


k ∈ [n]. Hence wk = w · (u + ek ) − w · u > 0 for every k (integer-scaled version formalized in Lean as
dotInt add basis and top spread strict pos). The facet F = NP(I) ∩ {w · x = c} has dimension
n − 1 and is compact since w ∈ Rn>0 . Proposition 2.1 gives ℓ(I) ≥ n, hence ℓ(I) = n.
(b) By Hoa and Trung [8, Lemma 1.5], depthS (S/I) ≥ n − ℓ(I) holds for every nonzero proper
integrally closed monomial ideal. Since 0 ̸= I ⊊ S, the depth lemma on 0 → I → S → S/I → 0
gives depthS (I) = depthS (S/I) + 1 ≥ n − ℓ(I) + 1 (because depthS (S/I) ≤ dim(S/I) ≤ n − 1 < n =
depthS (S)).
 If ℓ(I) = n: sdepthS (S/I) ≥ 0 and sdepthS (I) ≥ 1 by Proposition 3.1(i).
 If ℓ(I) = n − 1: depthS (S/I) ≥ 1 and depthS (I) ≥ 2, so sdepthS (S/I) ≥ 1 by [3, Proposition 2.13]
(or Proposition 3.1(ii)) and sdepthS (I) ≥ 2 by Apel [2, Part I, Corollary 3].
 If ℓ(I) ≤ 2: depthS (S/I) ≥ n − 2, so both inequalities follow from Katthän and Seyed Fakhari [11,
Lemma 4.3].
 If n ≤ 4: every ℓ(I) ∈ {1, 2, 3, 4} satisfies either ℓ(I) ≤ 2 or ℓ(I) ≥ n − 1.
 If µ(I) ≤ 6: Stanley’s conjecture holds for both S/I and I by [9, Theorem 1.2 of arXiv:1408.4255]
(for µ(I) ≤ 5) and [10, Theorem 7.4] (for µ(I) = 6), so sdepthS (S/I) ≥ depthS (S/I) ≥ n − ℓ(I) and
sdepthS (I) ≥ depthS (I) ≥ n − ℓ(I) + 1.

4

Explicit Decomposition for 2-Generator Monomial Reductions

Recall that an ideal J ⊆ I is a reduction of I if JI k = I k+1 for some k ≥ 0; for integrally closed I, this
holds iff I = J (see [16, Section 1.2 and Corollary 1.2.5]). Note that a 2-generator reduction need not
be monomial: for instance, I = (x3 , xy, y 3 ) ⊂ K[x, y] is integrally closed and admits the non-monomial
2-generator reduction J = (xy, x3 + y 3 ) (JI = I 2 ), yet has three Newton vertices and therefore admits
no 2-generator monomial reduction.
While Conjecture 1.1 for all integrally closed monomial ideals with ℓ(I) ≤ 2 already follows nonconstructively from [8, Lemma 1.5] and [11, Lemma 4.3] (Theorem 3.2(b)), the theorem below provides
a completely explicit, self-contained Stanley decomposition whenever I admits a 2-generator monomial
reduction.
Theorem 4.1 (Explicit 2-Monomial-Reduction Decomposition; Analytical + Lean). Let I ⊊ S =
K[x1 , . . . , xn ] be a nonzero proper integrally closed monomial ideal admitting a 2-generator monomial
reduction J = (xa , xb ) (a, b ∈ Nn ). Then I and S/I admit explicit finite Stanley decompositions of
depths ≥ n − ℓ(I) + 1 and ≥ n − ℓ(I), respectively, in every dimension n ≥ 1 and over every field K.
Proof. If xa | xb or xb | xa , then I = J is principal, so ℓ(I) = 1, sdepthS (I) = n, and sdepthS (S/I) ≥
n − 1 by the principal-quotient decomposition in Theorem 5.1(e) below. Assume now that xa and xb
are incomparable. Partition [n] = A ⊔ B ⊔ E where
A = {i : ai > bi },

B = {i : bi > ai },
E = {i : ai = bi }.
P
P
Incomparability forces A ̸= ∅ and B =
̸ ∅. Setting P = i∈A (ai − bi ) > 0 and Q = i∈B (bi − ai ) > 0,
the strictly positive weight vector w ∈ Rn>0 defined by wi = Q (i ∈ A), wi = P (i ∈ B), and
wi = 1 (i ∈ E) satisfies w · (a − b) = QP − P Q = 0, so [a, b] is the unique maximal compact face of
NP(I) = conv(a, b) + Rn≥0 , giving ℓ(I) = 2 by Proposition 2.1.
For any u ∈ Nn , we have u ∈ E((xa , xb )) iff there exists t ∈ [0, 1] with ui ≥ tai + (1 − t)bi for all i,
equivalently ui ≥ m(t)i := ⌈tai + (1 − t)bi ⌉ for all i. As t increases on [0, 1], m(t)i is nondecreasing on A,
nonincreasing on B, and constant equal to ai on E (discrete integer-scaled version t = k/D formalized
in Lean as ceilDiv mono and ceiling param monotone). Because m(t) is integer-valued and piecewise
6


constant with finitely many jumps, {m(t) : t ∈ [0, 1]} is finite. Let m1 , . . . , mr be its minimal elements
under coordinatewise ≤, ordered by parameter values 0 ≤ t1 < · · · < tr ≤ 1 with mj = m(tj ). Then
G(I) = {xm1 , . . . , xmr } is an antichain containing m1 = b (t = 0) and mr = a (t = 1), so r ≥ 2, and
m1 |A ⪇ m2 |A ⪇ · · · ⪇ mr |A ,

m1 |B ⪈ m2 |B ⪈ · · · ⪈ mr |B ,

mj |E = a|E (1 ≤ j ≤ r),

(5)

where strictness holds because equality on A (say mj |A = mj+1 |A ) would yield mj+1 ≤ mj , contradicting
minimality; similarly on B.
Set SA = K[xi : i ∈ A], SB = K[xi : i ∈ B], SE = K[xi : i ∈ E] (SE = K if E = ∅), and
SAB = SA ⊗K SB . Factor xmj = xe αj βj with e = a|E , αj = xmj |A ∈ SA , βj = xmj |B ∈ SB , and set
I0 = (α1 β1 , . . . , αr βr ) ⊂ SAB , so I = xe I0 S. Then α1 | α2 | · · · | αr strictly and βr | βr−1 | · · · | β1
strictly.
Decomposition of I. Partition E(I0 ) by the smallest index j ∈ {1, . . . , r} such that αj βj | u:
I0 = α1 β1 SAB ⊕

r
M


αj βj SAB (α1 β1 , . . . , αj−1 βj−1 ) : αj βj .

j=2

For 1 ≤ i < j, since A ∩ B = ∅, αi | αj , and βj | βi , the generating monomial of ((αi βi ) : αj βj ) is
βi /βj , whose exponent vanishes on A ∪ E and is divisible by βj−1 /βj (Lean: principal colon div,
principal colon zero on AE). Thus ((α1 β1 , . . . , αj−1 βj−1 ) : αj βj ) = (βj−1 /βj ), which is proper and
nonzero by (5). Applying the principal-quotient decomposition of Theorem 5.1(e) (r = 1) to each
summand j ≥ 2 yields Stanley spaces of dimension |A| + |B| − 1; the j = 1 summand has dimension
|A| + |B|. Tensoring with xe SE gives sdepthS (I) ≥ |E| + |A| + |B| − 1 = n − 1 = n − ℓ(I) + 1.
Decomposition of S/I. As a Zn -graded K-vector space,


S/I = (SE /(xe )) ⊗K SAB ⊕ xe SE ⊗K (SAB /I0 ) .
The first summand is 0 if e = 0; otherwise the principal-quotient decomposition gives Stanley depth
≥ (|E| − 1) + |A| + |B| = n − 1 ≥ n − 2. For the second summand, let u = uA uB be any monomial in
SAB and define

s := max {j ∈ {1, . . . , r} : αj | uA } ∪ {0} .
By the divisibility chain α1 | · · · | αr , the indices satisfying αj | uA are precisely 1, . . . , s. If s = 0, then
u∈
/ I0 . If s ≥ 1, then by the reverse chain βr | · · · | β1 ,
u ∈ I0 ⇐⇒ (∃ j ≤ s, βj | uB ) ⇐⇒ βs | uB .
Hence u ∈
/ I0 holds if and only if exactly one of the following mutually exclusive cases occurs (uniqueness
immediate from the definition of s; also formalized in Lean as two reduction quotient equiv and
two reduction piece unique):
(1) s = 0: α1 ∤ uA , giving (SA /(α1 )) ⊗K SB (empty if α1 = 1, else Stanley depth ≥ |A| + |B| − 1).
(2) 1 ≤ s < r: αs | uA , αs+1 ∤ uA , and βs ∤ uB , giving αs (SA /(αs+1 /αs )) ⊗K (SB /(βs )). By (5), both
αs+1 /αs ̸= 1 and βs ̸= 1 (since βr | βs strictly for s < r). Decomposing each principal quotient
separately and tensoring yields Stanley spaces of dimension (|A| − 1) + (|B| − 1) = |A| + |B| − 2.
(3) s = r: αr | uA and βr ∤ uB , giving αr SA ⊗K (SB /(βr )) (empty if βr = 1, else Stanley depth
≥ |A| + |B| − 1).
Tensoring with xe SE yields a finite Stanley decomposition of S/I of depth ≥ |E| + |A| + |B| − 2 =
n − 2 = n − ℓ(I).
Script corroboration: scripts/verify zero float.py verifies the exact ceiling chain and principalcolon property on 24 small 2-generator examples (up to µ = 5) plus an 8-variable example with
µ = 13.
7


5

Squarefree Classification and Generator Bounds

Recall Stiemke’s theorem of alternatives (a standard consequence of Farkas’ lemma): for any real matrix
M ∈ Rm×n , there exists u ∈ Rn>0 with M u = 0 if and only if there is no y ∈ Rm with M T y ≥ 0
and M T y√=
̸ 0. Note also that every squarefree monomial ideal is radical and hence integrally
closed
P
(I ⊆ I ⊆ I P
= I), and every minimal generator gk ∈ G(I) is a vertex of NP(I): if gk ≥ j̸=k λj gj with
λj ≥ 0 and
λj = 1, then at every coordinate i where gk (i) = 0 we must have gj (i) = 0 whenever
λj > 0, forcing gj ≤ gk and contradicting minimality.
Theorem 5.1 (Low-Spread Classification, Rank-3 Antichains, and Generator Bounds). Let I ⊊ S =
K[x1 , . . . , xn ] be a nonzero proper monomial ideal.
(a) (Analytical, all monomial ideals.) ℓ(I) = 1 ⇐⇒ µ(I) = 1.
(b) (Analytical + Lean Z-scaled lemma, squarefree.) If I is squarefree, then ℓ(I) = 2 ⇐⇒ µ(I) = 2.
(c) (Analytical + script/Lean corroboration, squarefree.) Every {0, 1}-antichain of row-rank 3 (in
any number of variables n) has cardinality at most 4. Equality holds if and only if, up to row
and coordinate permutations, duplicating nonzero columns, adjoining or deleting zero columns,
and adjoining or deleting common all-one columns, its column patterns are {(0, 0, 1, 1), (0, 1, 0, 1),
(1, 0, 1, 0), (1, 1, 0, 0)}; as a squarefree monomial ideal, this is precisely
I0 = xE (xA , xB )(xC , xD )
for pairwise disjoint sets A, B, C, D, E ⊆ [n] with A, B, C, D =
̸ ∅. Moreover, if a squarefree
monomial ideal I contains these four generators as a compact 2-face of NP(I) and satisfies ℓ(I) = 3,
then µ(I) = 4 (no 5th minimal generator can coexist). Finally, every such I0 satisfies ℓ(I0 ) = 3,
sdepthS (S/I0 ) ≥ n − 3, and sdepthS (I0 ) ≥ n − 2 (recovering [13, Theorem 3.3] by an explicit
decomposition).
(d) (Analytical + Lean Z-indep. lemma, squarefree; cf. [1], Corollary 4.9.) If I is squarefree with
µ(I) = r, then pdS (S/I) = r if and only if every minimal generator possesses a private variable.
In that case, ℓ(I) = r.
(e) (Analytical, all monomial ideals; cf. [7], Prop. 3.4 and [4], Prop. 1.2.) sdepthS (S/I) ≥ n − µ(I)
and sdepthS (I) ≥ n − µ(I) + 1.
Proof. (a) If µ(I) = 1, NP(I) = a + Rn≥0 has unique compact face {a}, so ℓ(I) = 1. Conversely, if
ℓ(I) = 1, suppose for contradiction that NP(I) has two distinct vertices a ̸= b. Choose strictly positive
weights wa , wb ∈ Rn>0 exposing {a} and {b} individually (normalized so wa · a = 1 and wb · b = 1).
Consider the interpolation wt = (1 − t)wa + twb ∈ Rn>0 for t ∈ [0, 1], and let t∗ = sup{t ∈ [0, 1] : wt · a ≤
wt · v ∀ v ∈ V (NP(I))}. Since V (NP(I)) is finite, at t = t∗ the minimizing set of wt∗ on NP(I) is a
compact face containing a and at least one other vertex v ̸= a, hence has dimension ≥ 1, contradicting
ℓ(I) = 1. Therefore NP(I) has a unique vertex a, so I ⊆ I ⊆ (xa ) ⊆ I, giving I = (xa ) and µ(I) = 1.
(b) If µ(I) = 2, ℓ(I) = 2 by the explicit weight in Theorem 4.1. Conversely, assume I is squarefree with
µ(I) ≥ 3 and ℓ(I) = 2. By (a), NP(I) has a compact edge F = [g1 , g2 ] (g1 , g2 ∈ G(I)) supported by
w0 ∈ Rn>0 with w0 · g1 = w0 · g2 = c < w0 · gk for all k ≥ 3.
We claim that for any g3 ∈ G(I) \ {g1 , g2 }, there exists u ∈ Rn>0 with u · g1 = u · g2 = u · g3 . Otherwise,
by Stiemke’s theorem applied to rows g1 − g3 and g2 − g3 , there exist α, β ∈ R with αg1 + βg2 ≥ µg3
(µ := α + β) and strict inequality in some coordinate.
 If µ = 0, α = −β ̸= 0 gives g1 ≥ g2 or g2 ≥ g1 , contradicting that G(I) is an antichain.

8


 If µ < 0, set a = −α, b = −β, µ′ = −µ > 0, obtaining ag1 + bg2 ≤ µ′ g3 with a + b = µ′ > 0. Either
a > 0 (forcing g1 ≤ g3 : when g1 (i) = 1, g2 (i) = 0 we have a ≤ µ′ g3 (i), and when g1 (i) = g2 (i) = 1
we have µ′ ≤ µ′ g3 (i)) or b > 0 (forcing g2 ≤ g3 ), a contradiction. (By scaling a strict inequality to a
positive rational lower bound and clearing denominators, the negated µ′ > 0 inequality transfers
from R to Z, where Lean formalizes it as sqf no motzkin 2 exclusion.)
 If µ > 0, at least one of α, β is positive; say α > 0. For any i with g3 (i) = 1, if g1 (i) = 0 then
αg1 (i) + βg2 (i) = βg2 (i) ≤ max(0, β) < α + β = µ, contradiction; thus g3 ≤ g1 (symmetrically
g3 ≤ g2 if β > 0), a contradiction.

Choose g3 ∈ G(I)\{g1 , g2 } and rescale u ∈ Rn>0 so u·g1 = u·g2 = u·g3 = c. Set wt = (1−t)w0 +tu ∈ Rn>0
(t ∈ [0, 1]) and let t∗ = min{t ∈ (0, 1] : ∃ k ≥ 3, wt · gk = c} ∈ (0, 1], attained at some gk∗ . Then
F ′ = NP(I) ∩ {wt∗ · x = c} is a compact face containing {g1 , g2 , gk∗ }. Setting L = w0 − wt∗ , we have
L · g1 = L · g2 = 0 while L · gk∗ = w0 · gk∗ − c > 0, so gk∗ ∈
/ spanR {g1 , g2 }. Thus rank(V (F ′ )) ≥ 3, so
ℓ(I) ≥ 3 by (3), contradicting ℓ(I) = 2.
(c) Elementary classification of rank-3 {0, 1}-antichains. First observe that any three distinct incomparable nonzero nonnegative vectors in Rn are linearly independent: a nontrivial dependence among them
would place a positive multiple of one equal to a nonnegative combination of the others (a 1-vs-2 sign
split), contradicting incomparability of supports.
Now suppose r1 , r2 , r3 , r4 ∈ {0, 1}n are four distinct incomparable vectors of row-rank 3. By the
preceding observation, any nontrivial linear dependence among them must have all four coefficients
nonzero, and its signs must split 2-vs-2 (a 1-vs-3 split would again force support containment). After
relabeling, write
ar1 + br2 = cr3 + dr4 ,
a, b, c, d > 0.
Since r1 ≰ r4 , some coordinate satisfies r1 = 1, r4 = 0; because the entries are binary and a, b, c, d > 0,
this forces r3 = 1 and a ≤ c. Symmetrically, r3 ≰ r2 yields a coordinate with r3 = 1, r2 = 0, forcing
r1 = 1 and c ≤ a. Hence a = c. Applying the same pair of comparisons to (r2 , r3 ) and (r4 , r1 ) gives
b = d, and comparing (r1 , r3 ) with (r4 , r2 ) gives a = d. Therefore a = b = c = d, and dividing out yields
the unique relation
r1 + r2 = r3 + r4 .
A column (z1 , z2 , z3 , z4 )T ∈ {0, 1}4 satisfies z1 +z2 = z3 +z4 if and only if it is the zero column (0, 0, 0, 0)T ,
the all-one column (1, 1, 1, 1)T (giving the common factor xE ), or one of the four nonconstant patterns
(1, 0, 1, 0)T ,

(1, 0, 0, 1)T ,

(0, 1, 1, 0)T ,

(0, 1, 0, 1)T ,

corresponding to the four blocks A, B, C, D (up to row permutation this is precisely {(0, 0, 1, 1),
(0, 1, 0, 1), (1, 0, 1, 0), (1, 1, 0, 0)}). Incomparability forces each of the four nonconstant patterns to
occur at least once: if, say, (1, 0, 1, 0)T were absent, then r1 = 1 =⇒ r4 = 1, forcing r1 ≤ r4 ,
contradiction; symmetrically for the other three. Thus A, B, C, D are nonempty and pairwise disjoint,
yielding I0 = xE (xA , xB )(xC , xD ) (up to unused variables).
Suppose a fifth binary vector r5 ∈ {0, 1}n lies in spanR {r1 , r2 , r3 , r4 }. Then r5 is constant on each of
the four blocks A, B, C, D and on E, and vanishes on unused coordinates. Writing zA , zB , zC , zD , zE ∈
{0, 1} for its block values, the relation r1 + r2 = r3 + r4 forces zA + zB = zC + zD =: s ∈ {0, 1, 2} (with
zE = s whenever E =
̸ ∅). If s = 0, r5 = 0; if s = 2, r5 ≥ r1 (and if E =
̸ ∅, zE = 2 is nonbinary); if
s = 1, r5 equals one of r1 , r2 , r3 , r4 . Hence no fifth incomparable binary row lies in the row space, so
any {0, 1}-antichain of row-rank 3 has cardinality at most 4 (given five such rows, select a 3-row basis,
apply the classification above to those three rows plus a fourth row, and observe that the fifth lies in
the same span).
Corroboration: scripts/verify zero float.py and the pure-Init Lean 4.36.0 kernel declaration
rank3 no antichain of size 5 independently corroborate the nonexistence of a 5-row antichain by
9


checking all 256 masks of column patterns in {0, 1}3 on a 3-row basis via exact Cramer’s rule over
Z (checking the full binary row space for each mask; Lean additionally certifies the canonical 4-row
example via c4 rank3 check, c4 is antichain, c4 row relation).
No 5th generator at spread 3: Suppose a squarefree ideal I contains gAC = xA xC xE , gAD = xA xD xE ,
gBC = xB xC xE , gBD = xB xD xE as a compact 2-face of NP(I) supported by w0 ∈ Rn>0 (w0 · gXY =
c < w0 · gk for k ≥ 5), and suppose there exists a 5th minimal generator g5 ∈ G(I). We claim there
exists u ∈ Rn>0 taking a common value on all five vectors. Otherwise, by Stiemke’s theorem, there exist
l1 , l2 , l3 , l4 ∈ R with
l1 gAC + l2 gAD + l3 gBC + l4 gBD ≥ µg5

(µ := l1 + l2 + l3 + l4 ),

strict in at least one coordinate.
 If µ = 0: evaluating on A, B gives l1 + l2 ≥ 0, l3 + l4 ≥ 0 summing to 0, so l1 + l2 = l3 + l4 = 0;
similarly on C, D, l1 + l3 = l2 + l4 = 0; on E, µ = 0; elsewhere 0. Thus the left-hand side is
identically 0, contradicting strictness.
P ′
P ′
 If µ < 0: set lk′ = −lk and µ′ = −µ > 0, obtaining
lk gk ≤ µ′ g5 with
lk = µ′ > 0. Evaluating
′
′
′
′
′
on E forces g5 |E = 1. Since (l1 + l2 ) + (l3 + l4 ) = µ > 0, at least one summand is positive
(forcing g5 |A = 1 or g5 |B = 1); similarly g5 |C = 1 or g5 |D = 1. Thus gXY ≤ g5 for some
X ∈ {A, B}, Y ∈ {C, D}, contradiction. (Negated µ′ > 0 integer-scaled version formalized in Lean
as sqf product no 5th exclusion, transferable from R by rational scaling.)
 If µ > 0: evaluating outside A ∪ B ∪ C ∪ D ∪ E forces supp(g5 ) ⊆ A ∪ B ∪ C ∪ D ∪ E. Since
(l1 + l2 ) + (l3 + l4 ) = µ > 0, not both sums can be ≥ µ; pick X ∈ {A, B} such that the opposite
block has sum < µ, forcing g5 to vanish on that opposite block. Symmetrically pick Y ∈ {C, D}
such that g5 vanishes on the opposite block in {C, D}. Then supp(g5 ) ⊆ X ∪ Y ∪ E, so g5 ≤ gXY ,
contradiction.

Rescaling u ∈ Rn>0 so u · gXY = u · g5 = c, tilting wt = (1 − t)w0 + tu > 0 to the first hit t∗ ∈ (0, 1] at
some gk∗ (k ∗ ≥ 5) yields a compact face F ′ containing {gAC , gAD , gBC , gBD , gk∗ }. Letting L = w0 − wt∗ ,
we have L · gXY = 0 on all four original generators while L · gk∗ = w0 · gk∗ − c > 0. Hence gk∗ ∈
/
spanR {gAC , gAD , gBC , gBD }, so rank(V (F ′ )) ≥ 4 and ℓ(I) ≥ 4 by (3), contradicting ℓ(I) = 3.
Spread and explicit Stanley depth of I0 : Set U := [n] \ (A ∪ B ∪ C ∪ D ∪ E) (possibly empty) and
SU := K[xi : i ∈ U ] (SU = K if U = ∅). Define w ∈ Rn>0 by wi = 1/|X| for i ∈ X ∈ {A, B, C, D}
and wi = 1 for i ∈ E ∪ U . Then w · gXY = |E| + 2 for all four generators, and rank(G(I0 )) = 3,
giving ℓ(I0 ) = 3. Writing SAB = K[xi : i ∈ A ∪ B], SCD = K[xi : i ∈ C ∪ D], SE = K[xi :
i ∈ E], S0 = SAB ⊗K SCD , and J = (xA , xB )(xC , xD ) = (xA , xB ) ∩ (xC , xD ) ⊂ S0 , part (e) gives
sdepthSAB ((xA , xB )) ≥ |A| + |B| − 1 and sdepthSAB (SAB /(xA , xB )) ≥ |A| + |B| − 2, and analogously for
SCD . Using n = |A| + |B| + |C| + |D| + |E| + |U | and the tensor-product property ([3, Proposition 2.10]):
I0 = SU ⊗K xE SE ⊗K (xA , xB ) ⊗K (xC , xD )
=⇒ sdepthS (I0 ) ≥ |U | + |E| + (|A| + |B| − 1) + (|C| + |D| − 1) = n − 2,


S0 /J = (SAB /(xA , xB )) ⊗K SCD ⊕ (xA , xB ) ⊗K (SCD /(xC , xD ))
=⇒ sdepthS0 (S0 /J) ≥ |A| + |B| + |C| + |D| − 3.

Since S/I0 = SU ⊗K ((SE /(xE )) ⊗K S0 ) ⊕ (xE SE ⊗K (S0 /J)) (the first inner summand 0 if E = ∅,
else of depth ≥ n − |U | − 1), we obtain sdepthS (S/I0 ) ≥ n − 3 = n − ℓ(I0 ).
(d) Let G(I) =L
{g1 , . . . , gr } and consider the Taylor resolution T• of S/I of length r, with Tr = S(−m[r] )
r
and Tr−1 =
i=1 S(−m[r]\{i} ), where mV = lcm{gk : k ∈ V } (with m∅ = 1). The entries of
dr : Tr → Tr−1 are ±m[r] /m[r]\{i} . If every gi has a private variable xpi , then for each i, m[r]\{i}
10


strictly divides m[r] (i.e., m[r]\{i} | m[r] and m[r]\{i} ̸= m[r] ), so im(dr ) ⊆ mTr−1 and TorSr (S/I, K) =
Hr (T• ⊗S K) = K ̸= 0, giving pdS (S/I) = r. Conversely, if some gi0 has no private variable, then (since
I is squarefree) m[r]\{i0 } = m[r] , so the corresponding entry of dr is ±1, which cancels a contractible
two-term summand in the Taylor resolution (equivalently dr ⊗S K is injective, so TorSr (S/I, K) = 0)
and gives pdS (S/I) ≤ r − 1. (See also Alesandroni [1, Corollary 4.9].)
When every gi has a private variable pi , linear independence of g1 , . . . , gr holds directly
(Lean: private
var lin indep). Define w ∈ Rn>0
/ {p1 , . . . , pr }, M = 1 +
P
P by wj = 1 for j ∈
max1≤i≤r j ∈{p
g
(j)
≥
1,
and
w
=
M
−
g
(j)
≥
1.
Then w · gi = M > 0
pi
/ 1 ,...,pr } i
j ∈{p
/ 1 ,...,pr } i
for all i, so conv(G(I)) is a compact (r − 1)-simplex of NP(I). Proposition 2.1 gives r ≤ ℓ(I) ≤ µ(I) = r,
so ℓ(I) = r.
Q
(e) We induct on r = µ(I) ≥ 1. For r = 1, I = (xa ) (a ̸= 0) has sdepthS (I) = n. Writing xa = pl=1 xcill
(p ≥ 1, cl ≥ 1, distinct il ), a monomial u fails to lie in (xa ) iff there is a unique smallest l with uil < cl ,
yielding the finite Stanley decomposition


p cM
l−1
l −1
M
Y
c

S/(xa ) =
xiqq  xdil K[xk : k ̸= il ],
l=1 d=0

q=1

every summand of dimension n − 1.
L
For r ≥ 2, write G(I) = {g1 , . . . , gr } and set I ′ = (g1 , . . . , gr−1 ). By induction, S/I ′ = j uj K[Zj ]
with |Zj | ≥ n − r + 1. Intersecting a single summand uj K[Zj ] with K[x1 , . . . , xn ] \ (gr ) gives 0 (if
gr | uj ), the intact space uj K[Zj ] (if some xk ∈
/ Zj has (gr )k > (uj )k ), or uj (K[Zj ]/(hj )) where
Q
max(0,(gr )k −(uj )k )
hj = xk ∈Zj xk
=
̸ 1 (note Zj ̸= ∅ in this case since gr ∤ uj ). Applying the r = 1
decomposition in K[Zj ] yields finitely many Stanley spaces of dimension |Zj | − 1 ≥ n − r (single-step
cardinality bound recorded in Lean as elem step card bound). Thus sdepthS (S/I) ≥ n − r.
Finally, I = I ′ ⊕ gr (S/(I ′ : gr )) as a graded K-vector space (using standard monomials of S/(I ′ : gr )).
By induction, sdepthS (I ′ ) ≥ n − r + 2. Since (I ′ : gr ) = (gi / gcd(gi , gr ) : 1 ≤ i < r) is a nonzero
proper monomial ideal with at most r − 1 generators, the first inequality yields sdepthS (S/(I ′ : gr )) ≥
n − (r − 1) = n − r + 1, giving sdepthS (I) ≥ n − r + 1.
Remark 5.2 (Rank-4 squarefree ideal with ℓ(I) = 3). Theorem 5.1(c) classifies rank-3 {0, 1}-antichains,
not all squarefree ideals with ℓ(I) = 3. For example, G4 = (x1 x2 , x2 x3 , x3 x4 , x1 x4 x5 ) ⊂ K[x1 , . . . , x5 ]
has µ(G4 ) = 4, rank(G(G4 )) = 4, and ℓ(G4 ) = 3: the weight w = (1, 1, 1, 1, 1) takes values (2, 2, 2, 3),
exposing a compact triangle face (so ℓ(G4 ) ≥ 3), whereas any u ∈ R5 equalizing all four generators
satisfies u1 + u2 = u2 + u3 = u3 + u4 = u1 + u4 + u5 , forcing u5 = 0, impossible for u ∈ R5>0 . (By
Theorem 3.2(b), G4 satisfies Conjecture 1.1.)

6

Analytic-Spread Monotonicity and Exact Obstructions

Proposed variable-by-variable reductions for Conjecture 1.1 commonly ask whether passing to a variable
colon (I : xi ) ∩ Si does not increase analytic spread, or whether some coordinate restriction I ∩ Si strictly
decreases analytic spread (where Si = K[xj : j ̸= i]). These two properties obey different hypotheses:
saturation monotonicity holds universally (hence single-colon monotonicity holds for squarefree ideals),
while coordinate-restriction drop holds under rank equality ℓS (I) = rank(G(I)). We show that singlecolon monotonicity fails even for a 3-variable integrally closed ideal satisfying ℓS (I) = rank(G(I))
(and also in our 4-variable 2-reduction example), while coordinate-restriction drop fails for an explicit
4-variable integrally closed monomial ideal with ℓS (I) = 3.
Theorem 6.1 (Saturation Monotonicity and Single-Colon Failure). Let I ⊊ S = K[x1 , . . . , xn ] be a
′
nonzero proper monomial ideal, fix i ∈ [n], write S ′ = K[xj : j ̸= i], and set J = (I : x∞
i )∩S .
11


(a) (Analytical; cf. [8], Theorem 1.7.) ℓS ′ (J) ≤ ℓS (I) always holds (under either ℓS ′ (S ′ ) = 0 or
dim F(S ′ ) = 1). In particular, if I is squarefree, then (I : xi ) ∩ S ′ = J, so ℓS ′ ((I : xi ) ∩ S ′ ) ≤ ℓS (I).
(b) (Analytical, 3-variable rank-equality counterexample.) In S = K[x, y, z], the ideal
I3 = (z 3 , x2 y 2 ) = (z 3 , xyz 2 , x2 y 2 )
is integrally closed with ℓS (I3 ) = rank(G(I3 )) = 2, yet its colon I3 : x = (z 3 , yz 2 , xy 2 ) is integrally
closed with ℓS (I3 : x) = 3 > 2 = ℓS (I3 ), while ℓK[y,z] ((I3 : x∞ ) ∩ K[y, z]) = 2.
(c) (Analytical + script + Lean, 4-variable counterexample.) In S = K[x, y, z, w], the ideal
I4 = (y 3 , x3 z 3 w) = (y 3 , xy 2 zw, x2 yz 2 w, x3 z 3 w)
is integrally closed with ℓS (I4 ) = 2, its colon I4 : x = (y 3 , y 2 zw, xyz 2 w, x2 z 3 w) is integrally closed
with ℓS (I4 : x) = 3 > 2 = ℓS (I4 ), and ℓK[y,z,w] ((I4 : x∞ ) ∩ K[y, z, w]) = 2.
Proof. (a) (Whereas [8, Theorem 1.7] uses monomial localization with a reduction argument, the
affine-algebra proof below requires no infinite residue field.) If J = S ′ , then ℓS ′ (J) ≤ 1 ≤ ℓS (I). Assume
′
′
′
J ⊊ S ′ ; note J ̸= 0 (since I =
̸ 0) and I : x∞
i = JS. Set m = (xj : j ̸= i) ⊂ S , p = m S ⊂ S,
n+1
and A = R(I)/pR(I). Then A is a finitely generated K-algebra, Z
-graded by the S-multigrading
and Rees degree t, with Rees-degree-0 component A0 = S/p = K[xi ]. Because ISxi = JSxi inside
−1
−1
′
Sxi = S ′ [xi , x−1
i ], we have R(I)xi = R(J)[xi , xi ], and modding out by pR(I)xi = m R(J)[xi , xi ]
yields

A xi ∼
= R(J)/m′ R(J) [xi , x−1
i ],
whence dim(Axi ) = ℓS ′ (J) + 1.
Pick a minimal prime P of A not containing xi with dim((A/P )xi ) = dim(Axi ) = ℓS ′ (J)+1 (minimal
primes of A avoiding xi correspond bijectively to minimal primes of Axi ). Because Zn+1 is a torsion-free
ordered abelian group, every minimal prime of the Zn+1 -graded Noetherian ring A is homogeneous.
Thus P0 ⊂ A0 = K[xi ] is a monomial prime ideal avoiding xi , forcing P0 = (0). If 1 ∈ P + xi A, taking
Rees-degree 0 gives 1 ∈ P0 + xi K[xi ] = xi K[xi ], impossible. Thus xi is a nonzero nonunit in the finitely
generated K-domain D := A/P .
Hence dim D = dim(Dxi ) = ℓS ′ (J) + 1. Let q ∈ Spec D be minimal over xi D. Since D is a domain
and xi is a nonzero nonunit, Krull’s principal ideal theorem gives htD (q) = 1; since D is a finitely
generated K-domain, dim(D/q) = dim D − htD (q) = ℓS ′ (J). Because A/xi A = R(I)/mR(I) surjects
onto D/xi D and onto D/q, we obtain ℓS (I) ≥ dim(D/q) = ℓS ′ (J). When I is squarefree, no minimal
generator is divisible by x2i , so (I : xi ) ∩ S ′ = J.
(b) For a = (2, 2, 0) and b = (0, 0, 3), the ceiling parametrization of Theorem 4.1 yields (0, 0, 3) at
t = 0, (1, 1, 3) on (0, 1/3), (1, 1, 2) on [1/3, 1/2], (2, 2, 2) on (1/2, 2/3], (2, 2, 1) on (2/3, 1), and (2, 2, 0)
at t = 1. Its minimal elements are (0, 0, 3), (1, 1, 2), (2, 2, 0), so I3 = (z 3 , xyz 2 , x2 y 2 ). Every generator
satisfies ux = uy , so rank(G(I3 )) = 2 = ℓS (I3 ) by Theorem 4.1. The
colon I3 : x = (z 3 , yz 2 , xy 2 ) is
P
m
integrally closed (for any integrally closed I and any x ∈ S, if rm + j=1 aj rm−j = 0 with aj ∈ (I : x)j ,
P
multiplying by xm yields (rx)m + (xj aj )(rx)m−j = 0 with xj aj ∈ I j , so rx ∈ I = I, i.e., r ∈ I : x). Its
three exponent vectors (0, 0, 3), (0, 1, 2), (1, 2, 0) all have total degree 3 (exposed by w = (1, 1, 1) ∈ R3>0 )
and have determinant −3 ̸= 0, so ℓS (I3 : x) = 3. In (y, z)-coordinates, (I3 : x∞ ) ∩ K[y, z] = (z 3 , yz 2 , y 2 )
satisfies 12 (0, 3) + 12 (2, 0) = (1, 23 ) ≤ (1, 2), so its Newton polygon is conv{(0, 3), (2, 0)} + R2≥0 and its
spread is 2.
(c) For a = (3, 0, 3, 1) and b = (0, 3, 0, 0), the ceiling parametrization yields (0, 3, 0, 0) (t = 0), (1, 2, 1, 1)
(t = 1/3), (2, 1, 2, 1) (t = 2/3), (3, 0, 3, 1) (t = 1), and on (0, 1/3), (1/3, 2/3), (2/3, 1) gives (1, 3, 1, 1),
(2, 2, 2, 1), (3, 1, 3, 1), each dominated by one of those four. Thus I4 has those exact four minimal
12


generators and ℓS (I4 ) = 2 (Lean: t4a wI pos, t4a I edge values, giving wI · g = (9, 11, 10, 9) for
wI = (1, 3, 1, 3)). Its colon I4 : x is integrally closed and minimally generated by c0 = (0, 3, 0, 0),
c1 = (0, 2, 1, 1), c2 = (1, 1, 2, 1), c3 = (2, 0, 3, 1). Observe the exact midpoint relation
2c2 = c1 + c3 ,

so

NP(I4 : x) = conv(c0 , c1 , c3 ) + R4≥0 .

The positive weight wcol = (1, 3, 2, 1) satisfies wcol · ck = 9 for all k ∈ {0, 1, 2, 3} (Lean: t4a wCol pos,
t4a colon face values), exposing the compact triangle conv(c0 , c1 , c3 ). The 3 × 3 minor of (c0 , c1 , c3 )
on columns (x, y, z) is 6 ̸= 0 (Lean: t4a colon rank3 det), so rank(V (F )) = 3 identically and
ℓS (I4 : x) = 3. For J4 = (I4 : x∞ ) ∩ K[y, z, w], generators (3, 0, 0), (2, 1, 1), (1, 2, 1), (0, 3, 1) satisfy
2
1
1
2
1
2
3 (3, 0, 0) + 3 (0, 3, 1) = (2, 1, 3 ) ≤ (2, 1, 1) and 3 (3, 0, 0) + 3 (0, 3, 1) = (1, 2, 3 ) ≤ (1, 2, 1) (Lean:
t4a sat domination), so ℓK[y,z,w] (J4 ) = 2.
Theorem 6.2 (Coordinate-Restriction Drop and 4-Variable Obstruction). For any variable index i, let
Si = K[xj : j ̸= i].
(a) (Analytical, full-rank case, arbitrary n ≥ 1.) If I ⊊ S = K[x1 , . . . , xn ] is a nonzero proper monomial
ideal satisfying ℓS (I) = rank(G(I)), then for every i ∈ supp(I) we have ℓSi (I ∩ Si ) ≤ ℓS (I) − 1.
(b) (Exact script + Lean certificates, 4-variable integrally closed obstruction; coordinates indexed
0, 1, 2, 3.) Let


0
1
10
300
1
0 10000 20 
,
M =
D = 71892823101405632449618560000 (29 digits).
30 30
0
1 
5 100
1
0
Define P (1) = {x ∈ R4≥0 : M x ≥ 1} and P (D) = D · P (1) = {x ∈ R4≥0 : M x ≥ D1}. Then
P (D) has exactly 15 vertices, all in Z4≥0 (Appendix A). Setting I = (xv : v ∈ V (P (D))) ⊂ S =
K[x0 , x1 , x2 , x3 ] yields a nonzero proper integrally closed monomial ideal with NP(I) = P (D),
supp(I) = {0, 1, 2, 3}, ℓS (I) = 3, and
ℓSi (I ∩ Si ) = 3 = ℓS (I)

for every i ∈ {0, 1, 2, 3}.

Proof. (a) Fix i ∈ supp(I). If I ∩ Si = 0 (which always happens when n = 1), then ℓSi (I ∩ Si ) =
0 ≤ ℓS (I) − 1 since ℓS (I) ≥ 1. Otherwise I ∩ Si is a nonzero proper monomial ideal in Si . Some
g0 ∈ G(I) has g0 (i) > 0, so the linear functional x 7→ xi is nonzero on spanR (G(I)), and its kernel has
dimension rank(G(I)) − 1 = ℓS (I) − 1. Because G(I ∩ Si ) ⊆ G(I) ∩ {xi = 0}, Proposition 2.1 yields
ℓSi (I ∩ Si ) ≤ rank(G(I ∩ Si )) ≤ ℓS (I) − 1.
(b) Since P (1) ⊆ R4≥0 is pointed, every vertex of P (1) is the unique solution of a nonsingular 4-equation
subsystem drawn from the 8 defining
inequalities {xi ≥ 0, Mi · x ≥ 1 : i = 0, 1, 2, 3}. Exhaustive

8
exact rational enumeration of all 4 = 70 four-tuples in scripts/verify zero float.py finds exactly
15 vertices of P (1), and D is the least common multiple of all their denominators; hence all 15
vertices of P (D) lie in Z4≥0 (their nonnegativity and feasibility are additionally checked in Lean by
t4b all verts nonneg and t4b all verts feasible, which do not certify completeness of the 70-tuple
search).
Because every entry of M is nonnegative, the recession cone of P (D) is rec P (D) = {r ∈ R4≥0 :
M r ≥ 0} = R4≥0 . By the Minkowski-Weyl theorem, P (D) = conv(V (P (D))) + R4≥0 . Setting I =
(xv : v ∈ V (P (D))) therefore yields a nonzero proper integrally closed monomial ideal (0 ∈
/ P (D) since
D > 0, and V (P (D)) ̸= ∅) with NP(I) = P (D) identically. Every vertex of NP(I) is a minimal generator
of I, and vertex v0 (Appendix A) has all four coordinates strictly positive, so supp(I) = {0, 1, 2, 3}.
To establish ℓS (I) ≤ 3, note that Mii = 0 and Mkj > 0 for all k ̸= j (Lean: t4b M diag zero,
t4b M offdiag pos, t4b all 8 hyperplanes unbounded):
13


 For every i ∈ {0, 1, 2, 3} and every feasible point p ∈ P (D) ∩ {Mi · x = D}, the translated ray
p + R≥0 ei lies in P (D) ∩ {Mi · x = D} (as Mi · ei = 0 and Mk · ei > 0 for k ̸= i).
 For every i ∈ {0, 1, 2, 3} and every feasible point p ∈ P (D) ∩ {xi = 0}, the translated ray
p + R≥0 e(i+1) mod 4 lies in P (D) ∩ {xi = 0} (as its i-th coordinate is 0 and M e(i+1) mod 4 ≥ 0).

Thus no 3-dimensional facet of P (D) is compact; every compact face has dimension ≤ 2, giving ℓS (I) ≤ 3
by Proposition 2.1.
For each i ∈ {0, 1, 2, 3}, the vector w(i) = Mi + ei lies in R4>0 (Mii + 1 = 1 > 0, Mij > 0 for
j ̸= i). For all x ∈ P (D), w(i) · x = Mi · x + xi ≥ D, with equality iff xi = 0 and Mi · x = D. Thus
Fi := P (D)∩{xi = 0}∩{Mi ·x = D} is a compact exposed face of P (D). Moreover, a convex combination
of points in R4≥0 has i-th coordinate 0 iff every positively weighted vertex has i-th coordinate 0, so
deleting coordinate i from P (D)∩{xi = 0} yields NP(I ∩Si ) identically, and the image of Fi is a compact
exposed face of NP(I ∩ Si ). Among the 15 vertices of P (D), precisely 3 lie on Fi ; Lean verifies their
plane equalities, nonzero 3 × 3 minor omitting coordinate i, and strict centroid positivity for the other six
inequalities (Appendix A). By (3) and Proposition 2.1, 3 = rank(V (Fi )) = dim(Fi ) + 1 ≤ ℓSi (I ∩ Si ) ≤ 3
and 3 ≤ ℓS (I) ≤ 3.

7

Discussion and Open Problems

By combining Hoa and Trung [8, Lemma 1.5] with known cases of Stanley’s conjecture, Conjecture 1.1 is
already settled for all nonzero proper integrally closed monomial ideals with n ≤ 4, ℓ(I) ≤ 2, ℓ(I) ≥ n−1,
or µ(I) ≤ 6 (Theorem 3.2). Theorems 4.1 and 5.1 supply explicit decompositions for 2-monomialreduction ideals and an elementary complete classification of rank-3 {0, 1}-antichains. Theorems 6.1
and 6.2 refute two specific universal monotonicity inequalities: single-colon non-increase ℓS (I : xi ) ≤
ℓS (I) (even under rank equality in n = 3) and coordinate-restriction drop ∃ i ∈ supp(I), ℓSi (I ∩ Si ) ≤
ℓS (I) − 1 (in n = 4, ℓ = 3). They do not rule out adaptive variable choices or combined colon-andrestriction strategies.
Two concrete open problems stand out:
1. Squarefree coordinate-restriction drop: Does every nonzero proper squarefree monomial ideal I ⊊ S
with ℓS (I) < rank(G(I)) admit an index i ∈ supp(I) such that ℓSi (I ∩ Si ) ≤ ℓS (I) − 1?
2. Spread-3 ideals from 3 monomial generators: For nonzero proper integrally closed monomial ideals
of the form I = (xa , xb , xc ) assuming additionally that ℓS (I) = 3 (recall that (xa , xb , xc ) can also
have spread 2), can one construct explicit Stanley decompositions of depths ≥ n − 3 and ≥ n − 2
in all dimensions?

A

Exact Finite Certificates for Theorem 6.2(b)

All exact integer values below are reproduced verbatim from data/results.json (generated by
scripts/verify zero float.py). Coordinates are indexed 0, 1, 2, 3.
Exact scaling denominator: D = 71892823101405632449618560000 (29 decimal digits).
All 15 integral vertices of P (D):

14


Vertex x0
v0
v1
v2
v3
v4
v5
v6
v7
v8
v9
v10
v11
v12
v13
v14

1757530398028590627039360000
0
14377510100817285674443776000
0
67099968227978590286310656000
71892823101405632449618560000
1840880507233042011091392000
0
12940708158253013840931340800
1642542531315067173717120000
0
14378564620281126489923712000
0
0
2396427436713521081653952000

x1

x2

x3

630986322249784503672960000
2388712231472412583950414150
0
71820930278304226817168941440
0
71892823101405632449618560000
555546929480479070562560000
2396427436713521081653952000
0
636801104448302965810329600
2276606064877845027571254400
0
0
718928231014056324496185600
0

6538886284228947125760000
6726369995674053382749585
5272597319204077399680000
7189282310140563244961856
0
0
7133727617192515337905600000
6949639566469211136796460800
7189282310140563244961856000
0
0
0
71892823101405632449618560000
0
59910685917838027041348800000

237321493054378528248960000
231456157233254931106135500
239466990427378638918739200
0
239642743671352108165395200
0
0
0
0
3512514028504528263795072000
3594641155070281622480928000
2875712924056225297984742400
71892823101405632449618560000
50324976170983942714732992000
0

Compact exposed 2-faces Fi = P (D) ∩ {xi = 0} ∩ {Mi · x = D}:
Face

Vertices

F0 (x0 = 0, M0 · x = D) v1 , v3 , v7
F1 (x1 = 0, M1 · x = D) v2 , v4 , v11
F2 (x2 = 0, M2 · x = D) v9 , v10 , v13
F3 (x3 = 0, M3 · x = D) v6 , v8 , v14

3 × 3 minor det3 omitting xi
84 digits (listed verbatim below)
81 digits (listed verbatim below)
84 digits (listed verbatim below)
84 digits (listed verbatim below)

Exact normalized centroid slacks. For each face Fi with listed vertices va , vb , vc , let qi := (va + vb +
vc )/(3D) ∈ P (1) be its normalized centroid, and define separately the minimum remaining matrix slack
and minimum remaining coordinate slack:
σM (i) := min(Mk qi − 1),
k̸=i

σx (i) := min(qi )j .
j̸=i

All six inequalities are strictly positive on every face (checked over Z in Lean on va + vb + vc , and
numerically corroborated to 50 digits by scripts/hp check.py):
Face

Exact σM (i)

Decimal σM (i)

Exact σx (i)

Decimal σx (i)

F0
F1
F2
F3

2897
300
11
9
13
18
22
15

9.65666666667
1.22222222222
0.722222222222
1.46666666667

2897
2699520
11
449961
13
1707
22
8541

0.00107315374585
2.44465631466e − 5
0.00761570005858
0.00257581079499

Full exact integer determinants det3 omitting coordinate i:
 i = 0: 115522626597856774045303073384071254423988424557007330779948029226938007326720000000
 i = 1: -999233787860899345927336916611147878113577896738496342418185696651509760000000000
 i = 2: 183941532960840883842866188883548083619885431536273205157930504844952207360000000000
 i = 3: -421136854625620541475527873865138705429213088860180824475662572767600967680000000000

B

Pure-Init Lean 4.36.0 Audited Declarations

File: lean/IntegrallyClosedSdepth.lean (pure-Init Lean 4.36.0, compiled with warningAsError
= true, replayed with the Lean 4.36.0 kernel via leanchecker in fresh mode, zero sorry, zero custom
axioms, zero native decide). Every declaration audited in lean/AuditAxioms.lean (42 declarations
total) depends only on a subset of {propext, Classical.choice, Quot.sound}.

15


Normalized sign convention for the two exclusion lemmas. After negating the µ < 0 branch
of Stiemke’s theorem and clearing denominators to Z, the formalized statements take a positive sum
µ > 0 directly:
 sqf no motzkin 2 exclusion: for binary g1 , g2 , g3 : Fin n → N with g1 ≰ g3 , g2 ≰ g3 , and
a, b, µ ∈ Z with µ > 0 and a + b = µ, assuming ag1 (i) + bg2 (i) ≤ µg3 (i) for all i derives False.
 sqf product no 5th exclusion: for pairwise disjoint indicator predicates on A, B, C, D, E, binary
g5 : Fin
any of the four product generators, and l1 , l2 , l3 , l4 , µ ∈ Z with µ > 0
P n → N not dominating
P
and
lk = µ, assuming
lk gk (i) ≤ µg5 (i) for all i derives False.
Declaration (IntegrallyClosedSdepth.*)

Exact statement / role

Reported axioms

dotInt add basis

Identity: w · (a + ek ) = w · a + wk over Z (all
n)
Lemma:
w · u < c ≤ w · (u + ek ) ∀k =⇒ wk > 0 over
Z (all n)
Lemma: colon exponent diff divisibility along
monotone chain (all n)

propext, Quot.sound

top spread strict pos

principal colon div

principal colon zero on AE
ceilDiv mono
ceiling param monotone
two reduction quotient equiv

two reduction piece unique
sqf no motzkin 2 exclusion
sqf product no 5th exclusion
sumFin zero
sumFin single
private var lin indep
elem step card bound
t4a wI pos
t4a wCol pos
t4a I edge values
t4a colon face values
t4a colon rank3 det
t4a sat domination
t4b M diag zero
t4b M offdiag pos
t4b all verts nonneg
t4b all verts feasible

Lemma: generating exponent diff vanishes on
A ∪ E (all n)
Lemma: integer ceiling division is monotone
in numerator
Lemma: discrete t/D ceiling parametrization
monotone on A, B, E
Thm 4.1: exact chain-quotient partition
equivalence (all r, n)
Thm 4.1: uniqueness of maximal index s (all
r, n)
Thm 5.1(b): Z-scaled ag1 + bg2 ≤ µg3
(a + b = µ > 0) refutedP(all n)
Thm
lk gk ≤ µg5
P 5.1(c): Z-scaled
( lk = µ > 0) refuted (all n)
Helper: finite sum of identically zero
function equals 0
Helper: finite sum of single-support function
equals its value
Thm 5.1(d): private coordinates imply
Z-linear independence (all r, n)
Helper: single branch step decreases
free-variable count by at most 1
4-var colon ex.: 4 scalar checks wI (i) > 0
4-var colon ex.: 4 scalar checks wcol (i) > 0
4-var colon ex.: 4 equations wI · g0 =
9, wI · g1 = 11, wI · g2 = 10, wI · g3 = 9
4-var colon ex.: 4 equations wcol · ck = 9
(k = 0, 1, 2, 3)
4-var colon ex.: 3 × 3 minor of (c0 , c1 , c3 ) on
(x, y, z) equals 6
4-var colon ex.: scaled domination of c1 , c2 in
I : x∞
Thm 6.2(b): Mii = 0 for i = 0, 1, 2, 3
Thm 6.2(b): Mij > 0 for i ̸= j
Thm 6.2(b): 15 supplied tuples lie in Z4≥0
Thm 6.2(b): 15 supplied tuples satisfy
M v ≥ D1

16

propext, Quot.sound

propext,
Classical.choice,
Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext,
Classical.choice,
Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext
propext
propext
propext
propext
propext
propext
propext
none
propext


Declaration (IntegrallyClosedSdepth.*)

Exact statement / role

Reported axioms

t4b face0 on plane

Thm 6.2(b): 3 listed tuples lie on
x0 = 0, M0 · x = D
Thm 6.2(b): 3 × 3 minor (omitting x0 ) is
nonzero
Thm 6.2(b): 3-tuple sum satisfies other 6
strict inequalities
Thm 6.2(b): 3 listed tuples lie on
x1 = 0, M1 · x = D
Thm 6.2(b): 3 × 3 minor (omitting x1 ) is
nonzero
Thm 6.2(b): 3-tuple sum satisfies other 6
strict inequalities
Thm 6.2(b): 3 listed tuples lie on
x2 = 0, M2 · x = D
Thm 6.2(b): 3 × 3 minor (omitting x2 ) is
nonzero
Thm 6.2(b): 3-tuple sum satisfies other 6
strict inequalities
Thm 6.2(b): 3 listed tuples lie on
x3 = 0, M3 · x = D
Thm 6.2(b): 3 × 3 minor (omitting x3 ) is
nonzero
Thm 6.2(b): 3-tuple sum satisfies other 6
strict inequalities
Thm 6.2(b): recession-direction identities for
all 8 hyperplanes
Thm 5.1(c): canonical 4-row example has
three nonzero 3 × 3 minors
Thm 5.1(c): canonical 4 rows are pairwise
incomparable
Thm 5.1(c): canonical 4 rows satisfy
r0 + r3 = r1 + r2
Helper: soundness of Boolean range predicate
Thm 5.1(c): all 256 basis-pattern masks
exclude 5-row antichains

propext

t4b face0 det3 nonzero
t4b face0 centroid strict
t4b face1 on plane
t4b face1 det3 nonzero
t4b face1 centroid strict
t4b face2 on plane
t4b face2 det3 nonzero
t4b face2 centroid strict
t4b face3 on plane
t4b face3 det3 nonzero
t4b face3 centroid strict
t4b all 8 hyperplanes unbounded
c4 rank3 check
c4 is antichain
c4 row relation
rangeAll mem
rank3 no antichain of size 5

propext
propext
propext
propext
propext
propext
propext
propext
propext
propext
propext
propext
none
none
propext
propext, Quot.sound
propext,
Classical.choice,
Quot.sound

Explicit scope boundary of Lean formalization. The Lean file covers only the 42 declarations
listed above. It does not formalize Rees algebras, Krull’s principal ideal theorem, Stiemke’s theorem
over R, the 70-tuple rational vertex enumeration of P (1), the LCM computation of D, completeness of
the 15 vertices, uniqueness of the rank-3 classification, or any external reference.

C

Reproducibility and Companion Artifacts

The MIT-licensed companion repository at
https://github.com/lluiseriksson/integrally-closed-sdepth-spread
contains the following files (tested with Python 3.12, sympy, mpmath, pytest, Lean 4.36.0, and LFnormalized SHA256SUMS):
 scripts/verify zero float.py: exact rational/integer script generating data/results.json (24
small plus 1 eight-variable reduction check, 255-subset binary rank-3 check, 4-variable colon check,
and 70-tuple enumeration of P (1)).
 scripts/hp check.py: 50-digit mpmath check of Theorems 6.1(c) and 6.2(b) arithmetic and slack
margins σM , σx .

17


 tests/test certificates.py: pytest -W error regression tests including the syntactic AST
check.
 lean/IntegrallyClosedSdepth.lean, lean/AuditAxioms.lean: pure-Init Lean 4.36.0 formalization and 42-declaration axiom audit.
 scripts/check tex parity.py: checks verbatim parity of declaration names/count, vertex table
cells, D, determinants, column patterns, zero forbidden dashes, and zero hardcoded commit SHAs
in paper/main.tex.
 SHA256SUMS: LF-normalized checksum manifest verified in continuous integration.

Exact reproduction commands:
python3 scripts/verify_zero_float.py
python3 scripts/hp_check.py
pytest -W error -q
python3 scripts/check_tex_parity.py
lake build && lake env lean lean/AuditAxioms.lean
lake env leanchecker --fresh IntegrallyClosedSdepth
sha256sum -c SHA256SUMS
(Note: all results reported about repository execution, continuous integration, and Lean replay are
author-reported relative to the companion repository release accompanying this manuscript.)

References
[1] G. C. Alesandroni, Minimal resolutions of dominant and semidominant ideals, preprint,
arXiv:1409.6687.
[2] J. Apel, On a conjecture of R. P. Stanley; Part I, Monomial ideals, J. Algebraic Combin. 17 (2003),
39-56.
[3] W. Bruns, C. Krattenthaler, and J. Uliczka, Stanley decompositions and Hilbert depth in the
Koszul complex, J. Commut. Algebra 2 (2010), 327-357, arXiv:0909.0686.
[4] M. Cimpoeaş, Stanley depth of monomial ideals with small number of generators, preprint,
arXiv:0906.1105.
[5] A. M. Duval, B. Goeckner, C. J. Klivans, and J. L. Martin, A non-partitionable Cohen-Macaulay
simplicial complex, Adv. Math. 299 (2016), 381-395.
[6] J. Herzog and T. Hibi, Monomial Ideals, Graduate Texts in Mathematics, vol. 260, Springer,
London, 2011.
[7] J. Herzog, M. Vladoiu, and X. Zheng, How to compute the Stanley depth of a monomial ideal, J.
Algebra 322 (2009), no. 9, 3151-3169, arXiv:0712.2308.
[8] L. T. Hoa and T. N. Trung, Stability of depth and Cohen-Macaulayness of integral closures of
powers of monomial ideals, Acta Math. Vietnam. 43 (2018), 67-81, arXiv:1706.07603.
[9] B. Ichim, L. Katthän, and J. J. Moyano Fernández, Lcm-lattices and Stanley depth: a first
computational approach, Exp. Math. 25 (2016), no. 1, 46-53, arXiv:1408.4255.
[10] L. Katthän, Stanley depth and simplicial spanning trees, preprint, arXiv:1410.3666.
18


[11] L. Katthän and S. A. Seyed Fakhari, Two lower bounds for the Stanley depth of monomial ideals,
preprint, arXiv:1405.5450.
[12] S. A. Seyed Fakhari, Stanley depth of the integral closure of monomial ideals, Collect. Math. 64
(2013), 351-362, arXiv:1205.6971.
[13] S. A. Seyed Fakhari, Stanley depth of weakly polymatroidal ideals and squarefree monomial ideals,
preprint, arXiv:1302.5837.
[14] S. A. Seyed Fakhari, On the Stanley depth of powers of edge ideals, preprint, arXiv:1509.04988.
[15] P. Singla, Minimal monomial reductions and the reduced fiber ring of an extremal ideal, preprint,
arXiv:math/0512456.
[16] I. Swanson and C. Huneke, Integral Closure of Ideals, Rings, and Modules, London Mathematical
Society Lecture Note Series, vol. 336, Cambridge University Press, Cambridge, 2006.
[17] R. H. Villarreal, Monomial Algebras, Monographs and Textbooks in Pure and Applied Mathematics,
vol. 238, Marcel Dekker, New York, 2001.

19
