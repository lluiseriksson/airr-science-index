# Exact Analytic, Geometric, Partition, and Slice Rank Separations over Finite Fields: All-n Odd-Prime K_n^(3) Kloosterman Formulas and the Complete Lambda^3(F_2^n) Orbit Atlas (n <= 7)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-70GZWAHVTB8FKB8C/](https://airr.science/papers/ARR-2026-70GZWAHVTB8FKB8C/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-70GZWAHVTB8FKB8C/ARR-2026-70GZWAHVTB8FKB8C-v2.pdf](https://airr.science/papers/ARR-2026-70GZWAHVTB8FKB8C/ARR-2026-70GZWAHVTB8FKB8C-v2.pdf)
- **AIRR Identifier:** `ARR-2026-70GZWAHVTB8FKB8C` (`v2`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** analytic rank, slice rank, partition rank, geometric rank, matrix multiplication tensor, alternating 3-forms, complete 3-hypergraph, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.23/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202670gzwahvtb8fkb8c.v2](https://n2t.net/ark:/77985/a1arr202670gzwahvtb8fkb8c.v2)

## How to Cite

> Lluis Eriksson (2026). Exact Analytic, Geometric, Partition, and Slice Rank Separations over Finite Fields: All-n Odd-Prime K_n^(3) Kloosterman Formulas and the Complete Lambda^3(F_2^n) Orbit Atlas (n <= 7). AIRR.SCIENCE, ARR-2026-70GZWAHVTB8FKB8C (v2). https://airr.science/papers/ARR-2026-70GZWAHVTB8FKB8C/

```bibtex
@article{arr_2026_70gzwahvtb8fkb8c,
  author  = {Lluis Eriksson},
  title   = {{Exact Analytic, Geometric, Partition, and Slice Rank Separations over Finite Fields: All-n Odd-Prime K_n^(3) Kloosterman Formulas and the Complete Lambda^3(F_2^n) Orbit Atlas (n <= 7)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-70GZWAHVTB8FKB8C (v2)},
  url     = {https://airr.science/papers/ARR-2026-70GZWAHVTB8FKB8C/},
}
```

## Abstract

Upgrades ARR-2026-70GZWAHVTB8FKB8C v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/TensorRankSeparationsV2.lean, 52/52 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_tensor_ranks_v2.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-70GZWAHVTB8FKB8C v2 · arr:version:b655530b-f9ea-4492-8fd2-2ca53fb58393

Exact Analytic, Geometric, Partition, and Slice Rank
Separations over Finite Fields: All-n Odd-Prime Kn(3)
Kloosterman Formulas and the Complete Λ3(Fn2 ) Orbit
Atlas (n ≤ 7)
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

13 December 2026

Abstract
We establish four exact, non-asymptotic theorems quantifying analytic rank (ar), geometric rank (gr), partition rank (pr), and slice rank (sr) across structured multilinear tensors
over finite prime fields Fp , accompanied by 52 publicly audited pure Init-only Lean 4.36.0
theorems (zero sorryAx, zero Classical.choice, zero ofReduceBool; exact formalization
scope delineated in the Trust Boundary, Table 3), 8 zero-float exact-Q/Z cryptographic certificates (AST_AUDIT = (0, 0, 0), manifest SHA-256 d5f42d487d24f29e457ce3e4c8fc36df
b04aea627fda7a1fcf3937d3f74aa79f), and 161 adversarial pytest checks.
P
(3)
First, on the complete 3-uniform hypergraph tensor Kn (x, y, z) = i,j,k distinct xi yj zk (n ≥
(3) ∼
(3)
3), we prove a universal radical reduction Kn =
Kn−1 ⊕ 0 whenever n ≡ 2 (mod p) (every
prime p ≥ 2) and establish an unbounded characteristic-2 versus odd-prime analytic-rank phase
(3)
(3)
transition. Over F2 , srF2 (Kn ) = 3, grF2 (Kn ) = min(3, 2⌊(n − 1)/2⌋) (2 for n ∈ {3, 4}, 3
for n ≥ 5), contraction matrices take ranks strictly in {0, 2, 2⌊(n − 1)/2⌋} (two distinct values
(3)
for n ∈ {3, 4}, three for n ≥ 5), and biasF2 (Kn ) = 18 + 7 · 2−(2⌊(n−1)/2⌋+3) > 18 , forcing
(3)
arF2 (Kn ) < 3 uniformly. Over every odd prime p ≥ 3, writing n0 := n − 1n≡2 (mod p) and
decomposing Mu = diag(d) − 12 (d1⊤ + 1d⊤ ) (di = 2ui − S(u)), we classify rankFp (Mu ) completely
and derive the exact closed-form bias
(2p − 1)n0 +1 + 2(p − 1)n0 +2 − (p − 1)2 (−1)n0 + p2 (p − 1) Nsing (n0 , p)
,
p2n0 +2
P
P
n0
2
where Nsing (n0 , p) = #{d ∈ (F×
: ( di )( d−1
p)
i ) = (n0 − 2) } is an explicit twisted Kloosterman moment. For p = 3, this collapses to the elementary closed form (5n0 +1 + 20 · 2n0 −
16(−1)n0 )/32n0 +2 for all n ≥ 3; for every odd prime p ≥ 3 and every n ≥ 3, it yields the
(3)
unconditional two-sided linear growth bounds (n0 − 1) cp < arFp (Kn ) < (n0 + 1) cp with exact
(3)
slope cp := 2 − logp (2p − 1) > 0, alongside max(3, n − 3) ≤ srFp (Kn ) ≤ n.
Second, we derive universal prime-field bias formulas for det3 (biasFp (det3 ) = p−2 + p−3 − p−5 ,
certifying arFp (det3 ) < 2 = grFp (det3 ) < 3 = srFp (det3 )) and n × n matrix multiplication Mn via
q-binomial rank counts, proving the strict finite-field deficit arFp (Mn ) < ⌈3n2 /4⌉ = grFp (Mn ) for
all n ≥ 2 and all primes p ≥ 2 with limp→∞ arFp (Mn ) = ⌈3n2 /4⌉.
Third, retracting an erroneous maximality claim from v1 and crediting an anonymous referee’s
counterexample ω0 (bias = 37/1024), we establish the complete GLn (F2 )-orbit atlas of Λ3 (Fn2 )
for all n ≤ 7 (1, 1, 2, 5, and 11 nonzero orbits for n = 3, 4, 5, 6, 7, certified arithmetically by exact
Orbit–Stabilizer sums equaling 21 , 24 , 210 , 220 , and 235 = 34,359,738,368 with zero remainder).
We prove that the contraction-rank histogram is a complete GLn (F2 )-orbit invariant for all n ≤ 7,
identify the unique global bias minimizer / analytic-rank maximizer in Λ3 (F72 ) as the sparse
(1.29%) non-split orbit O11 represented by ωopt = e012 +TrF4 /F2 (detF4 ) (proved purely analytically
to have histogram {0 : 1, 2 : 1, 4 : 30, 6 : 96} and bias = 37/1024, ar ≈ 4.7905), and reveal three
biasFp (Kn(3) ) =

1


characteristic-2 phenomena: v1’s ωmax is the 39.42% Zariski-open G2 (2) orbit (bias = 95/2048),
the naive 7-line Fano sum ωFano degenerates into a 0.69% parabolic orbit (|Stab| = 212 |GL3 (F2 )|,
bias = 29/512), and the 51.74% majority orbit O9 collides with ωFano at exact bias 29/512.
Qm
(2m)
Fourth, on the balanced 2m-tensor Td
= j=1 ⟨x(j) , y (j) ⟩ (d, m ≥ 2), complementing the
folklore pr = 1 < d = sr separation, we prove the exact closed-form bias 1 − ((p − 1)/p)m−1 (1 −
p−d )m > 1/p and exponential decay of the asymptotic analytic-rank ceiling with m.

Contents
1 Introduction, Definitions, and Version 2 Revision Notice
1.1 Version 2 Scientific Upgrade, Retraction, and Erratum Notice . . . . . . . . . . . . .

2
3

(3)

2 Complete 3-Hypergraph Kn : Radical Reduction, Odd-Prime Kloosterman Formula, and Unbounded Analytic-Rank Phase Transition
4
3 Universal Prime-Field Bias Formulas and Strict Finite-Field Deficits for det3 and
Mn
8
4 Complete GLn (F2 )-Orbit Atlas of Λ3 (Fn2 ) for n ≤ 7 and Unique Global AnalyticRank Maximizer
10
5 Unbounded 2m-Tensor Separation Between Analytic, Partition, and Slice Rank 13
6 Unified Summary Table, Verification Architecture, and Trust Boundary

1

14

Introduction, Definitions, and Version 2 Revision Notice

Higher-order Fourier analysis and the polynomial method rely on four tensor rank invariants governing
the “structure versus randomness” dichotomy for multilinear forms T : V1 × · · · × Vk → F over a
field F (with F = Fp a finite prime field for analytic rank):
Definition 1.1 (Multilinear Tensor Rank Invariants). Let T : Fn1 × · · · × Fnk → F be a k-linear
form (k ≥ 3).
1. Analytic rank [6, 9]: over F = Fp with ωp := e2πi/p ,
biasFp (T ) := Ex(1) ,...,x(k) ωpT (x


(1) ,...,x(k) )


> 0,

arFp (T ) := − logp biasFp (T ).

For a 3-tensor T (x, y, z) = y ⊤ Mx z with contraction matrices Mx ∈ Fnp 2 ×n3 , character orthogonality
in (y, z) yields the exact contraction formula
biasFp (T ) = p−n1

X

p−rankFp (Mx ) .

(1)

n
x∈Fp 1

2. Partition rank [11]: prF (T ) is the minimum integer r such that T is a sum of r multilinear
rank-1 partitioned tensors g(xS ) h(xS̄ ), where each summand uses a nontrivial bipartition ∅ ̸=
S ⊊ {1, . . . , k} and g, h are multilinear forms on the respective coordinate blocks.
3. Slice rank [14, 12, 5, 1]: srF (T ) restricts partition rank to multilinear 1-vs-(k − 1) slices (|S| = 1),
(j) , . . . , x(k) ) with ℓ linear and B (k − 1)-linear. For k = 3,
i.e., products ℓ(x(j) ) B(x(1) , . . . , xd
prF (T ) = srF (T ); for k ≥ 4, prF (T ) ≤ srF (T ).
4. Geometric rank [8]: for a 3-tensor T over F, defined over the algebraic closure F,
n

n

grF (T ) := codimF (x, y) ∈ F 1 × F 2 : T (x, y, ·) ≡ 0 .


2


Lovett [9] proved the fundamental inequality arFp (T ) ≤ prFp (T ) ≤ srFp (T ) for every k-tensor over
Fp (so for every 3-tensor, srFp (T ) = prFp (T ) ≥ ⌈arFp (T )⌉). Subsequent breakthroughs established
polynomial upper bounds on pr in terms of ar [10, 7], linear equivalence of ar, gr, sr for 3-tensors [2],
and equivalence of pr and ar over sufficiently large fields [3]. Despite these asymptotic equivalences,
exact non-asymptotic closed-form evaluations of biasFp (T ) across infinite tensor families and complete
finite-field orbit classifications remain sparse.

1.1

Version 2 Scientific Upgrade, Retraction, and Erratum Notice

This Version 2 supersedes ARR-2026-70GZWAHVTB8FKB8C v1 (version identifier arr:version:
478f4851-693d-4de4-959f-038e2284f582) following rigorous independent blind refereeing. Every
material objection and technical defect raised against v1 has been resolved, and two major new
theorems have been proved in full:
1. Retraction of v1’s false ωmax maximality claim & credit to referee counterexample:
Version 1 erroneously described ωmax = e012 + e345 + e036 + e146 + e256 + e013 ∈ Λ3 (F72 ) (bias =
95/2048, ar ≈ 4.4301) as “the rank-2-free maximal 7-dimensional 3-form.” That maximality claim
is retracted: as pointed out by an anonymous referee (Google/Helium) in v1 review, the explicit
alternating 3-form
ω0 = e012 + e034 + e056 + e134 + e135 + e146 + e234
+ e236 + e245 + e356 + e456 + e125 + e126
has contraction-rank histogram {0 : 1, 2 : 1, 4 : 30, 6 : 96} and strictly lower bias 37/1024 =
74/2048 < 95/2048 (ar ≈ 4.7905 > 4.4301). In Section 4 (Theorem 4.1), we replace v1’s
two-example summary with the complete GLn (F2 )-orbit atlas of Λ3 (Fn2 ) for all n ≤
7 (all 1, 1, 2, 5, 11 nonzero orbits, verified arithmetically by Orbit–Stabilizer sums equaling
21 , 24 , 210 , 220 , 235 ), prove analytically via an explicit congruence that ωopt = e012 + TrF4 /F2 (detF4 )
shares ω0 ’s exact orbit O11 and is the unique global bias minimizer in Λ3 (F72 ), and correct a
second subtle v1 misidentification: over F2 , ωmax (NOT the naive 7-line Fano sum ωFano ) is the
G2 (2) open orbit (|Stab| = 12,096), whereas ωFano degenerates into a parabolic orbit of stabilizer
212 |GL3 (F2 )| = 688,128.
(3)
2. Major New Theorem on Odd-Prime Kn (Theorem 2.1(a),(c)): Version 1 established
(3)
(3)
srFp (Kn ) ≥ max(3, n − 3) and cited an external Python script for biasF3 (K6 ) = 8821/531441,
leaving the general odd-prime analytic rank open. Version 2 proves the universal radical reduction
(3)
(3)
Kn ∼
= Kn−1 ⊕ 0 (n ≡ 2 (mod p)), classifies rankFp (Mu ) for all n ≥ 3 and all odd primes p ≥ 3,
derives the exact all-n, all-odd-p twisted Kloosterman bias formula (collapsing to an elementary
closed form for p = 3 with zero computational delegation), and proves unconditional linear
(3)
analytic-rank growth arFp (Kn ) = (2 − logp (2p − 1))n + Op (1).
3. Technical, Expository, and Reproducibility Corrections: Repaired the case split in the
(3)
proof of srFp (K3 ) = 3 (replacing “u1 u2 u3 =
̸ 0” by “u3 ̸= 0” and explicitly noting S3 -symmetry);
added explicit multilinearity to Definition 1.1; clarified that {0, 2, 2⌊(n − 1)/2⌋} has two distinct
(3)
values for n ∈ {3, 4} and three for n ≥ 5; proved grF2 (Kn ) = min(3, 2⌊(n − 1)/2⌋) cleanly
(including n = 4); eliminated notation clash by writing Id(3)
n for the diagonal unit tensor; invoked
Lovett’s ar ≤ pr = sr explicitly wherever pr/sr lower bounds are deduced; acknowledged prior art
(4)
(4)
for sr(det3 ) = 3, gr(Mn ) = ⌈3n2 /4⌉ [8], and folklore pr(Td ) = 1 < d = sr(Td ) [11, 9, 12]; fixed
(3)
Figure 1(b)’s mislabeled panel title to “Contraction-Rank Spectrum of K8 over F2 ”; removed v1’s
phantom mention of undefined cyclic tensors C3 , . . . , C7 ; fixed the lean -DwarningAsError=true
CLI spacing; bundled all Lean 4.36.0 (52 audited theorems) and zero-float Python artifacts directly
inside the deposit with verbatim SHA-256 digests and an explicit Trust Boundary Table (Table 3).

3


2

Complete 3-Hypergraph Kn(3) : Radical Reduction, Odd-Prime
Kloosterman Formula, and Unbounded Analytic-Rank Phase
Transition
(3)

For n ≥ 3 and any field F, define the complete 3-uniform hypergraph trilinear form Kn : Fn × Fn ×
Fn → F by
X
Kn(3) (x, y, z) :=
xi yj zk .
(2)
1≤i,j,k≤n
i,j,k distinct

Writing S(u) := ni=1 ui , ⟨u, v⟩ := ni=1 ui vi , and Id(3)
n (x, y, z) :=
3-tensor, inclusion–exclusion gives the universal Z-identity
P

P

i=1 xi yi zi for the diagonal unit

Pn

Kn(3) (x, y, z) = S(x)S(y)S(z) − S(x)⟨y, z⟩ − S(y)⟨x, z⟩ − S(z)⟨x, y⟩ + 2 Id(3)
n (x, y, z).

(3)

(3)

For any u ∈ Fn , the contraction matrix Mu ∈ Fn×n defined by y ⊤ Mu z = Kn (u, y, z) has entries
(

(Mu )i,j =

S(u) − ui − uj , i ̸= j,
0,
i = j.

(4)

For any prime p ≥ 2 and n ≥ 3, define the effective order
n0 = neff (n, p) := n − 1n≡2

(mod p) ≥ 3,

(5)

and for an odd prime p ≥ 3, recall the classical Kloosterman sum Kp (a, b) :=

−1
ωpat+bt .
t∈F×
p

P

(3)

Theorem 2.1 (Complete Kn Radical Reduction, Characteristic-2 Collapse, and All-n Odd-Prime
Kloosterman Formula). Let n ≥ 3 be an integer.
(a) Universal radical reduction at n ≡ 2 (mod p): For every prime p ≥ 2 and every n ≥ 4
(3)
with n ≡ 2 (mod p), the all-ones vector 1 ∈ Fnp lies in the radical of Kn in all three modes,
(3)
(3)
inducing an explicit linear isomorphism Kn ∼
⊕ 0 over Fp (and over Fp ). Consequently,
=K
n−1

(3)

(3)

biasFp (Kn(3) ) = biasFp (Kn−1 ),

arFp (Kn(3) ) = arFp (Kn−1 ),

(3)

(3)

srFp (Kn(3) ) = srFp (Kn−1 ),

grFp (Kn(3) ) = grFp (Kn−1 ).
(3)

(3)

1
7
1
+
> ,
8 22⌊(n−1)/2⌋+3
8

arF2 (Kn(3) ) < 3

(b) Characteristic-2 collapse: Over F2 , srF2 (Kn ) = 3 and grF2 (Kn ) = min(3, 2⌊(n − 1)/2⌋)
(equal to 2 for n ∈ {3, 4} and 3 for n ≥ 5). Every contraction matrix Mx (x ∈ Fn2 ) has rank
in {0, 2, 2⌊(n − 1)/2⌋} (two distinct values {0, 2} for n ∈ {3, 4} and three distinct values for
n ≥ 5), with exact counts:
• for even n = 2m: rank 0 for x ∈ {0, 1} (2 vectors), rank 2 for the remaining 22m−1 − 2
even-weight vectors, and rank 2m − 2 for all 22m−1 odd-weight vectors (merging into 14
rank-2 vectors at n = 4);
• for odd n = 2m + 1: rank 0 for x = 0 (1 vector), rank 2 for the 22m − 1 nonzero even-weight
vectors, and rank 2m for all 22m odd-weight vectors (merging into 7 rank-2 vectors at n = 3).
Both parities unify into the exact closed form
biasF2 (Kn(3) ) =
(3)

(∀ n ≥ 3),

(6)

with limn→∞ arF2 (Kn ) = 3.
(c) All-n, all-odd-prime contraction-rank classification, Kloosterman bias formula, and
linear analytic-rank growth: Let p ≥ 3 be an odd prime, let n0 := neff (n, p) ̸≡ 2 (mod p),
and for u ∈ Fnp 0 set di := 2ui − S(u) and m(u) := |{i : di = 0}|. Then:
4


(i) If m(u) ≥ 1, then rankFp (Mu ) = n0 − m(u) if S(u) = 0 and rankFp (Mu ) = n0 − m(u) + 1 if
S(u) ̸= 0.
 Pn0 −1 
Pn0
(ii) If m(u) = 0, then rankFp (Mu ) = n0 − 1 if
= (n0 − 2)2 , and
i=1 di
i=1 di
rankFp (Mu ) = n0 otherwise.
Consequently, for every odd prime p ≥ 3 and every n ≥ 3,
biasFp (Kn(3) ) =

(2p − 1)n0 +1 + 2(p − 1)n0 +2 − (p − 1)2 (−1)n0 + p2 (p − 1) Nsing (n0 , p)
,
p2n0 +2

n0 : (
where Nsing (n0 , p) := # d ∈ (F×
p)
man moment identity


P

di )(

P −1
di ) = (n0 − 2)2

satisfies the twisted Klooster-



Nsing (n0 , p) =

p − 1
n
n +1
(p − 1) 0 + 2(−1) 0 +
p2


X
c∈F×
p

Kp (1, c)n0 Kp 1, (n0 − 2)2 c  .


n0 −2(−1)n0

In particular, for p = 3 and every n ≥ 3, Nsing (n0 , 3) = 2·2
purely elementary closed form
biasF3 (Kn(3) ) =

5n0 +1 + 20 · 2n0 − 16(−1)n0
32n0 +2
2

(7)

3

(8)

and (7) collapses to the

n0 = n − 1n≡2


(mod 3) .

(9)

p
∈ (log3 (9/5), 1), every odd prime p ≥ 3
Moreover, setting cp := 2 − logp (2p − 1) = logp 2p−1
and every n ≥ 3 satisfy the unconditional non-asymptotic bounds


(3)

arFp (Kn )
lim
= 2 − logp (2p − 1) > 0,
n→∞
n

(n0 − 1) cp < arFp (Kn(3) ) < (n0 + 1) cp ,

(10)

(3)

together with max(3, n − 3) ≤ srFp (Kn ) ≤ n.
Proof. Proof of (a). Suppose n ≡ 2 (mod p) (n ≥ 4). By (4), (M1 )i,j = n − 2 ≡ 0 (mod p) for all
(3)
i=
̸ j and (M1 )i,i = 0, so Kn (1, y, z) ≡ 0. By S3 -symmetry across the three modes, 1 lies in the
n
(3)
radical of Kn in every mode. Hence, for any x, y, z ∈ Fnp (or Fp ), shifting each vector by its n-th
(3)

coordinate times 1 leaves Kn invariant:
(3)

n−1
n−1
Kn(3) (x, y, z) = Kn(3) (x − xn 1, y − yn 1, z − zn 1) = Kn−1 (xi − xn )n−1
i=1 , (yi − yn )i=1 , (zi − zn )i=1 .


(3) ∼
(3)
The invertible map (x1 , . . . , xn ) 7→ (x1 − xn , . . . , xn−1 − xn , xn ) therefore identifies Kn =
Kn−1 ⊕ 0.
Adding a trivial zero coordinate preserves contraction-rank distributions (multiplying every rank
count by p), preserves bias, ar, and sr, and adds 2 to both the zero-locus dimension and ambient
dimension of {(x, y) : T (x, y, ·) ≡ 0}, preserving grFp .

Proof of (b). Over F2 , 2 = 0, so (3) collapses to
Kn(3) (x, y, z) = S(x) S(y)S(z) + ⟨y, z⟩ + S(y)⟨x, z⟩ + S(z)⟨x, y⟩,


(3)

(3)

exhibiting 3 multilinear slices and proving srF2 (Kn ) ≤ 3. Restricting to {1, 2, 3} yields K3 ,
which over F2 coincides with det3 (x, y, z) = ⟨x × y, z⟩. We verify srF (det3 ) = 3 over every field
F: if det3 had slice rank ≤ 2, then by S3 -symmetry across modes either both slices lie in one
mode (impossible since Me1 , Me2 , Me3 are linearly independent, so dim span{Mx } = 3 > 2) or
det3 (x, y, z) = ℓ(x)B(y, z) + m(y)C(x, z). In the latter case, U := ker(ℓ) and V := ker(m) have
dimension ≥ 2 in F3 ; picking any nonzero u ∈ U , since dim V ≥ 2 > dim span(u), some v ∈ V is
linearly independent of u, whence u × v ̸= 0 and det3 (u, v, ·) ̸≡ 0, contradicting ℓ(u) = m(v) = 0.
(3)
Monotonicity of slice rank under coordinate restriction yields srF2 (Kn ) = 3 for all n ≥ 3.
For the contraction spectrum over F2 , part (a) reduces even n = 2m directly to odd n′ = 2m − 1
(doubling every rank count), and for odd n = 2m + 1 the decomposition F2m+1
= F2 1 ⊕ H
2
5


(3)

with H := ker(S) (dim H = 2m) diagonalizes K2m+1 cleanly: on H, ⟨h, h⟩ = S(h) = 0, so
ωH (u, v) := ⟨u, v⟩ is a nondegenerate alternating bilinear form on H (since 1 ∈
/ H is the sole
orthogonal complement of H). Writing x = a1 + u, y = b1 + v, z = c1 + w (u, v, w ∈ H), (3)
simplifies directly to the symplectic cone
(3)

K2m+1 (x, y, z) = a ωH (v, w) + b ωH (u, w) + c ωH (u, v).

(11)

Thus: (i) if a = 0, u = 0 (1 vector), Mx = 0 (rank 0); (ii) if a = 0, u ̸= 0 (22m − 1 nonzero even-weight
vectors), Mx (b1 + v, c1 + w) = b ωH (u, w) + c ωH (u, v) has rank 2; (iii) if a = 1 (22m odd-weight
vectors), replacing v 7→ v + bu and w 7→ w + cu (congruence) transforms Mx into ωH (v, w) on H,
which has rank 2m (note 2m = 2 when m = 1, merging cases (ii) and (iii) into {0, 2} for n ∈ {3, 4}).
Substituting into (1) gives
(3)

biasF2 (K2m+1 ) = 2−(2m+1) 1 + (22m − 1)2−2 + 22m 2−2m =


1
7
+ 2m+3 ,
8 2

(3)

(3)

and by (a), biasF2 (K2m+2 ) = biasF2 (K2m+1 ), unifying both parities into (6).
(3)

2m+1

(3)

For grF2 (Kn ), by (a) it suffices to compute grF2 (K2m+1 ) via (11) on F2

= F2 1 ⊕ H. The
(3)
condition K2m+1 (a1 + u, b1 + v, ·) ≡ 0 is equivalent to ωH (u, v) = 0 and av + bu = 0 (since ωH is
2m+1 2
nondegenerate on H). Its zero locus in (F2
) (dimension 4m+2) decomposes into two components:

{a = b = 0, ωH (u, v) = 0} of dimension 4m − 1 (codimension 3), and {(a, b) ̸= (0, 0), av + bu = 0}
(which automatically satisfies ωH (u, v) = 0 as ωH is alternating) of dimension 2 + 2m (codimension
(3)
2m). Hence grF2 (K2m+1 ) = min(3, 2m), giving 2 for n ∈ {3, 4} and 3 for n ≥ 5.
(3)

(3)

Proof of (c). Let p ≥ 3 be an odd prime, so 2 ∈ F×
p . By part (a), biasFp (Kn ) = biasFp (Kn0 )
with n0 = neff (n, p) ̸≡ 2 (mod p) and n0 ≥ 3. For u ∈ Fnp 0 , set S := S(u) and di := 2ui − S.
P 0
i
Then ui = S+d
and ni=1
di = (2 − n0 )S. Because n0 ̸≡ 2 (mod p), the linear map u 7→ d is a
2
P 0
∼
n
n
0
0
bijection Fp −
→ Fp with inverse S = (2 − n0 )−1 ni=1
di , ui = (S + di )/2. Moreover, for i ̸= j,
d +d

i
− i 2 j = S − ui − uj = (Mu )i,j , while for i = j, di − di +d
= 0 = (Mu )i,i . Thus Mu is a rank-≤ 2
2
symmetric perturbation of diag(d):

Mu = diag(d1 , . . . , dn0 ) −


1
d1⊤ + 1d⊤ .
2

(12)

For any v ∈ Fnp 0 , define α := 12 1⊤ v and β := 12 d⊤ v. By (12), Mu v = 0 holds if and only if
di (vi − α) = β

(∀ i = 1, . . . , n0 ).

(13)

Let Z := {i : di = 0} and m := |Z| = m(u).
Case 1: m ≥ 1. Picking i0 ∈ Z, (13) gives 0 = β, and then for every i ∈
/ Z we have vi = α.
Conversely, any pair (α, (vi )i∈Z ) determines v uniquely and lies in ker(Mu ) if and only if the two
P
P
P
consistency equations 2β = i di vi = α i di = α(2 − n0 )S = 0 and 2α = i∈Z vi + (n0 − m)α ⇐⇒
P
i∈Z vi = (2 − n0 + m)α hold. Since m ≥ 1, the second equation cuts an (m − 1)-dimensional
affine subspace in FZ
p for every fixed α. Since 2 − n0 ̸≡ 0 (mod p): if S = 0, α ∈ Fp is free, so
dim ker(Mu ) = m and rank(Mu ) = n0 − m; if S ̸= 0, α = 0 is forced, so dim ker(Mu ) = m − 1 and
rank(Mu ) = n0 − m + 1. This proves (i).
−1
Case 2: m = 0. Every di ∈ F×
for all i. Substituting
p , so (13) solves uniquely as vi = α + βdi
P
P
into 2α = vi and 2β = di vi yields the 2 × 2 homogeneous system
α
A(u)
β

!

!

=

0
,
0

!

A(u) :=

n0 − 2
H(d)
,
(2 − n0 )S n0 − 2

H(d) :=

n0
X

d−1
i .

i=1

The linear map ker A(u) → ker(Mu ), (α, β) 7→ α1 + βd(−1) , is surjective by (13) and injective
because any (α, β) ∈ ker A(u) satisfies 2α = 1⊤ v and 2β = d⊤ v (so v = 0 =⇒ α = β = 0
as p is odd). Since n0 − 2 ̸≡ 0 (mod p), the diagonal of A(u) is nonzero, so rankA(u) ∈ {1, 2};
6


hence dim ker(Mu ) = dim ker A(u) equals 1 if det A(u) = (n0 − 2)2 + (n0 − 2)SH(d) = 0 and 0
P 0
di , the condition det A(u) = 0 becomes
otherwise. Substituting (n0 − 2)S = −D1 where D1 := ni=1
2
D1 H(d) = (n0 − 2) , proving (ii).
r Pr
Exact summation. Let Z0 (r) := #{(t1 , . . . , tr ) ∈ (F×
p) :
j=1 tj = 0}. By additive-character
orthogonality,
1 X  X xt r
(p − 1)r + (p − 1)(−1)r
Z0 (r) =
ωp
=
.
p x∈F
p
×
p

t∈Fp

Under the bijection u ↔
d, for each r := n0 − m ∈ {0, . . . , n0 − 1} there are nr0 Z0 (r) vectors with

S = 0 (rank r) and nr0 ((p − 1)r − Z0 (r)) vectors with S ̸= 0 (rank r + 1). Their contribution to


(3)

pn0 biasFp (Kn0 ) is
Σm≥1 =
=

nX
0 −1
r=0
nX
0 −1
r=0

=

!

i

n0 h
Z0 (r)p−r + (p − 1)r − Z0 (r) p−r−1
r
!

i
n0 −r−2 h
p
(2p − 1)(p − 1)r + (p − 1)2 (−1)r
r

(2p − 1) 2p−1
p

n0

+ (p − 1)2 p−1
p

n0

−

p2

(2p − 1)(p − 1)n0 + (p − 1)2 (−1)n0
,
pn0 +2

0
where the last line evaluates nr=0
by the binomial theorem and subtracts the r = n0 term. Meanwhile,
by (ii), the m = 0 stratum contributes

P

Σm=0 = Nsing (n0 , p) p−(n0 −1) + (p − 1)n0 − Nsing (n0 , p) p−n0 =


(p − 1)n0 + (p − 1)Nsing (n0 , p)
.
pn0

Dividing Σm≥1 +Σm=0 by pn0 over the common denominator p2n0 +2 and using p2 −(2p−1) = (p−1)2
gives (7).
Twisted Kloosterman moment (8) and p = 3 collapse (9). Set c0 := (n0 − 2)2 ∈ F×
. By
P
P −1 p
×
n
0
character orthogonality on Fp × Fp , the number of d ∈ (Fp ) with
di = a and
di = b is
P
−2
−ax−by
n
×
−1
0
p
Kp (x, y) . Summing over a ∈ Fp with b = c0 a gives
x,y∈Fp ωp
Nsing (n0 , p) =

1 X
1 X
Kp (x, y)n0 Kp (−x, −c0 y) = 2
Kp (x, y)n0 Kp (x, c0 y),
2
p x,y∈F
p x,y∈F
p

p

using Kp (−x, −y) = Kp (x, y) (via t 7→ −t). Splitting (x, y) = (0, 0) (contributing (p − 1)n0 +1 ),
x = 0 ̸= y and y = 0 ̸= x (each p − 1 terms of value (−1)n0 +1 ), and x, y ̸= 0 (where Kp (x, y) =
−1 = t on F× = {±1} and
Kp (1, xy) and each c = xy ∈ F×
p occurs p − 1 times) yields (8). For p = 3, t
3
2
c0 = 1, so D1 H(d) = D1 ≡ 1 (mod 3) ⇐⇒ D1 ̸≡ 0 (mod 3), giving Nsing (n0 , 3) = 2n0 − Z0 (n0 ) =
2·2n0 −2(−1)n0
; substituting into (7) yields (9).
3
Unconditional non-asymptotic bounds (10) and slice-rank bounds. Because p ≥ 3, n0 ≥ 3, and
0 ≤ Nsing (n0 , p) ≤ (p − 1)n0 , we have 2(p − 1)n0 +2 − (p − 1)2 (−1)n0 + p2 (p − 1)Nsing (n0 , p) > 0,
(3)
(3)
immediately giving biasFp (Kn ) > ((2p−1)/p2 )n0 +1 and hence arFp (Kn ) < (n0 +1)cp . For the upper
n
+2
2
n
2
bound on bias, 2(p−1) 0 −(p−1) (−1) 0 +p (p−1)Nsing (n0 , p) ≤ (p2 +2p−2)(p−1)n0 +1 +(p−1)2 .
Since 2p − 1 > 2(p − 1) and k := n0 − 1 ≥ 2, we have 4(p − 1)k ≤ 2k (p − 1)k ≤ (2p − 1)k
and
4(p − 1)2 ≤ (2p − 1)k . Multiplying
the numerator of (7) by 4 therefore yields at most


2
2
2
4(2p − 1) + (p + 2p − 2)(p − 1) + 1 (2p − 1)k . Writing p = q + 3 (q ≥ 0),
4p4 − 4(2p−1)2 +(p2 +2p−2)(p−1)2 +1 = 3p4 −13p2 +12p−3 = 3q 4 +36q 3 +149q 2 +258q+159 > 0,


4

n0 −1

2p−1 n0 −1
strictly for all odd p ≥ 3 and all n ≥ 3, proving
p2
(3)
(3)
(n0 − 1)cp < arFp (Kn ) and limn→∞ arFp (Kn )/n = cp (formalized universally in Lean 4 as thm11–
(3)

so biasFp (Kn ) < p (2p−1)
p2n0 +2

=

thm15).
7


(b) Contraction-Rank Spectrum of K8 over 2
(3)

(a) Char-2 Collapse vs. Odd-Prime Linear ar Growth
(3)

140

ar2 (Kn ) < 3

8

(3)

sr2 (Kn ) = 3

Number of vectors x ∈ 82

(3)

ar5 (Kn ) (slope c5 ≈0.63)

(3)

Analytic rank arp (Kn )

7

(3)

ar7 (Kn ) (slope c7 ≈0.68)

6

126

128

2

6

120

(3)

ar3 (Kn ) (slope c3 ≈0.54)

5
4
3

100
80
60
40
20

2

2
1

0
3

4

5

6

7

8

9

10

11

12

0

Contraction matrix rank rank2 (Mx)

Hypergraph order n

(3)

Figure 1: Characteristic-2 collapse versus odd-prime linear analytic-rank explosion on Kn . (a) Exact
(3)
(3)
(3)
arF2 (Kn ) < 3 = srF2 (Kn ) versus linear growth arFp (Kn ) ∼ (2 − logp (2p − 1))n over F3 , F5 , F7
with radical plateaus at n ≡ 2 (mod p) (Theorem 2.1(a),(c)). (b) Exact contraction-rank spectrum
(3)
of K8 over F2 ({0 : 2, 2 : 126, 6 : 128}; Theorem 2.1(b)).
Finally, for slice rank over odd p ≥ 3: 2 ∈ F×
p , so by Tao’s diagonal slice-rank lemma [14],
(3)

srFp (2 Id(3)
n ) = n. Rearranging (3) and applying subadditivity gives n ≤ srFp (Kn ) + 3, while
(3)

(3)

expanding along x1 , . . . , xn gives srFp (Kn ) ≤ n. For the uniform floor srFp (Kn ) ≥ 3, restrict
(3)

(3)

to {1, 2, 3} to get K3 with (Mu )i,j = uk ({i, j, k} = {1, 2, 3}) and zero diagonal. If srFp (K3 ) ≤
2, then by S3 -symmetry across the three modes either both slices lie in one mode (impossible
(3)
since Me1 , Me2 , Me3 are linearly independent) or K3 (x, y, z) = ℓ(x)B(y, z) + m(y)C(x, z). The
2-dimensional subspace U = ker(ℓ) ⊂ F3p contains a vector u = (u1 , u2 , u3 ) with at least two
nonzero coordinates. Every such u satisfies rankFp (Mu ) ≥ 2: if u3 ̸= 0 (regardless of whether
u1 = 0 or u2 = 0), the top-left 2 × 2 minor of Mu is −u23 ̸= 0; if u3 = 0, then necessarily
u1 , u2 ̸= 0, and rows 1 and 3 of Mu are (0, 0, u2 ) and (u2 , u1 , 0), which are linearly independent.
Hence dim ker(Mu ) ≤ 1 < 2 ≤ dim ker(m), so some v ∈ ker(m) satisfies Mu v ̸= 0, contradicting
(3)
(3)
K3 (u, v, ·) ≡ 0. Thus max(3, n − 3) ≤ srFp (Kn ) ≤ n.
Remark 2.2 (Hand Verification of F3 Values and Exact Plateaus). Formula (9) reproduces every
F3 value directly by hand without external computation: n = 3 (n0 = 3): (625 + 160 + 16)/38 =
(3) ∼
801/6561 = 89/729 (ar ≈ 1.9143); n ∈ {4, 5} (n0 = 4, illustrating the radical plateau K5 =
(3)
K4 ⊕ 0): (3125 + 320 − 16)/310 = 3429/59049 = 127/2187 (ar ≈ 2.5906); n = 6 (n0 = 6):
(78125 + 1280 − 16)/314 = 79389/4782969 = 8821/531441 < 1/27 (ar ≈ 3.7306 > 3, forcing
(3)
srF3 (K6 ) ≥ 4 by Lovett’s ar ≤ pr = sr [9]); n ∈ {7, 8} (n0 = 7): (390625 + 2560 + 16)/316 =
393201/43046721 = 14563/1594323 < 1/81 (ar ≈ 4.2742 > 4, forcing srF3 ≥ 5). Over F5 and
(3)
F7 , the crossing ar > 3 already occurs at n = 4: biasF5 (K4 ) = 589/78125 (ar ≈ 3.0369) and
(3)
biasF7 (K4 ) = 10705/5764801 (ar ≈ 3.2318). See Figure 1.

3

Universal Prime-Field Bias Formulas and Strict Finite-Field
Deficits for det3 and Mn

We next evaluate the exact analytic rank of the two canonical benchmark 3-tensors in algebraic
complexity—the 3 × 3 determinant det3 (x, y, z) = ⟨x × y, z⟩ and n × n matrix multiplication
Mn (X, Y, Z) = Tr(XY Z)—across every prime field Fp . Here srF (det3 ) = 3, grF (det3 ) = 2, srF (Mn ) =
n2 , and grF (Mn ) = ⌈3n2 /4⌉ are classical benchmarks in the slice/geometric-rank literature [1, 8];
8


our contribution is the exact finite-field bias law and unconditional strict deficit arFp < grFp across
all primes p and all n ≥ 2.
Theorem 3.1 (Universal det3 and Mn Biases and Strict Finite-Field Deficits). Let p ≥ 2 be any
prime.
(a) Universal det3 three-way separation: For every prime p ≥ 2,
biasFp (det) =
3

1
1
1
1
+ 3 − 5 > 2,
2
p
p
p
p

(14)

certifying the strict three-way hierarchy arFp (det3 ) < 2 = grFp (det3 ) < 3 = srFp (det3 ) for every
prime p (at p = 2: arF2 (det3 ) = log2 (32/11) ≈ 1.5406).
(b) Universal q-binomial bias for Mn and strict finite-field deficit: For every n ≥ 1, let
Q
(pn −pi )2
Np (n, r) := r−1
i=0 pr −pi be the number of n × n matrices over Fp of rank r. Then
2

biasFp (Mn ) = p−n

n
X

Np (n, r) p−nr .

(15)

r=0

For n = 2, this simplifies to the exact rational function
biasFp (M2 ) =

p4 + 3p3 − 2p2 − 2p + 1
1
> 3
7
p
p

(∀ p ≥ 2)

(16)

(at p = 2: biasF2 (M2 ) = 29/128, giving arF2 (M2 ) = log2 (128/29) ≈ 2.1420 < 3 = grF2 (M2 ) <
4 = srF2 (M2 )). For every n ≥ 2 and every prime p ≥ 2,
3n2
arFp (Mn ) <
4
&

3n2
lim arFp (Mn ) =
.
p→∞
4
&

'

= grFp (Mn )

and

'

(17)

Proof. Proof of (a). For det3 (x, y, z) = ⟨x × y, z⟩, the contraction matrix Mx is the 3 × 3 skewsymmetric cross-product operator y 7→ x × y, which has rank 0 for x = 0 (1 vector) and rank 2 for all
p3 −1 nonzero x ∈ F3p . Formula (1) gives biasFp (det3 ) = p−3 (1+(p3 −1)p−2 ) = p−2 +p−3 −p−5 > p−2 ,
whence arFp (det3 ) < 2. Over Fp , {(x, y) : x × y = 0} = {x = 0} ∪ {y = 0} ∪ {y = λx} has dimension
4, so grFp (det3 ) = 6 − 4 = 2 (recovering [8]), and srFp (det3 ) = 3 was proved in Theorem 2.1(b).
Proof of (b). Fixing X ∈ Fn×n
in Mn (X, Y, Z) = Tr((XY )Z), left multiplication Y 7→ XY acts
p
independently on each of the n columns of Y , so its matrix rank is n · rankFp (X). Since (A, Z) 7→
Tr(AZ) is nondegenerate, the contraction matrix BX has rankFp (BX ) = n · rankFp (X). Summing (1)
over rank strata r = 0, . . . , n yields (15). For n = 2, Np (2, 0) = 1, Np (2, 1) = (p2 − 1)(p + 1), and
Np (2, 2) = (p2 − 1)(p2 − p), yielding
biasFp (M2 ) = p−8 p4 + (p2 − 1)(p + 1)p2 + (p2 − 1)(p2 − p) =


p4 + 3p3 − 2p2 − 2p + 1
1
> 3
p7
p

2
for all p ≥ 2 since 3p3 − 2p2 − 2p + 1 > 0. For general n ≥ 2, degp Np (n, r) = r−1
i=0 (2n − r) = 2nr − r
2
2
with leading coefficient 1, so the r-th term of (15) scales as p−(n −nr+r ) . Completing the square gives
4(n2 − nr + r2 ) = 3n2 + (2r − n)2 ≥ 3n2 , minimized over integers r ∈ {0, . . . , n} at r∗ := ⌊n/2⌋ (and
also ⌈n/2⌉ when n is odd), with minimum exponent e(n) = n2 −nr∗ +(r∗ )2 = ⌈3n2 /4⌉ = grFp (Mn ) [8].

P

∗

Because n ≥ 2r∗ and r∗ ≥ 1, every index 0 ≤ i ≤ r∗ −1 satisfies P := pn−i ≥ 2Q where Q := pr −i ≥ 2,
whence
(P − 1)2 Q − P 2 (Q − 1) = P (P − 2Q) + Q > 0 =⇒
∗

(1 − pi−n )2
(P − 1)2 Q
=
> 1.
∗
1 − pi−r
P 2 (Q − 1)

∗ 2

Multiplying over 0 ≤ i ≤ r∗ − 1 gives Np (n, r∗ ) > p2nr −(r ) . Since all remaining terms in (15) are
strictly positive,
2

∗

2

∗

∗ 2

2

biasFp (Mn ) > p−n Np (n, r∗ )p−nr > p−(n −nr +(r ) ) = p−⌈3n /4⌉ ,
9


(b) Convergence lim arp (Mn) = ⌈3n 2/4⌉

(a) Strict Finite-Field Deficit gr(T) − arp (T) > 0
1.75

p→∞

det3 (gr = 2)
M2 (gr = 3)
M3 (gr = 7)

1.50

Analytic rank arp (Mn)

M4 (gr = 12)

Deficit gr(T) − arp (T)

gr(M4) = 12

12

1.25
1.00
0.75
0.50

10

8
gr(M3) = 7

6

4

arp (M2)

0.25

gr(M2ar
) =p 3
(M3)
arp (M4)

2

0.00
2

3

5

7

11

2

Prime p

3

5

7

11

Prime p

Figure 2: Universal finite-field deficits on det3 and Mn (Theorem 3.1). (a) Exact strict deficit
grFp (T ) − arFp (T ) > 0 across p ∈ {2, 3, 5, 7, 11}. (b) Convergence limp→∞ arFp (Mn ) = ⌈3n2 /4⌉ =
grFp (Mn ) for n = 2, 3, 4.
proving arFp (Mn ) < ⌈3n2 /4⌉ unconditionally for all n ≥ 2 and all primes p ≥ 2. Finally, limp→∞ pe(n) biasFp (Mn ) equals 1 for even n and 2 for odd n, so taking − logp gives
limp→∞ arFp (Mn ) = ⌈3n2 /4⌉. See Figure 2.

4

Complete GLn (F2 )-Orbit Atlas of Λ3 (Fn2 ) for n ≤ 7 and Unique
Global Analytic-Rank Maximizer

The classification of alternating 3-forms Λ3 (V ) for dim V ≤ 7 dates back to Schouten [13] over C,
7
Westwick [15] over R, and Cohen–Helminck [4] over arbitrary fields. Over F2 , Λ3 (F2 ) has 9 nonzero
GL7 -orbits; over the finite field F2 , the unique quadratic extension F4 /F2 splits two geometric orbits,
yielding 5 nonzero orbits in Λ3 (F62 ) and 11 nonzero orbits in Λ3 (F72 ). Here we determine the exact
contraction-rank histogram, exact rational bias, exact stabilizer order, and exact orbit size of every
single GLn (F2 )-orbit for all n ≤ 7, certify completeness unconditionally via the Orbit–Stabilizer sum
n
= 2( 3 ) , and prove analytically which orbit attains the global minimum bias (maximum analytic
rank).
Write eijk := e∗i ∧ e∗j ∧ e∗k on Fn2 with basis e0 , . . . , en−1 . Identifying F62 ∼
= F34 via F4 = F2 [ζ]/(ζ 2 +
ζ + 1) with basis e0 = (1, 0, 0), e1 = (ζ, 0, 0), e2 = (0, 1, 0), e3 = (0, ζ, 0), e4 = (0, 0, 1), e5 = (0, 0, ζ),
define the 6-dimensional F4 -trace 3-form
ηF4 (u, v, w) := TrF4 /F2 det(u, v, w) = e025 + e034 + e124 + e035 + e125 + e134 ∈ Λ3 (F62 ),


F4

(18)

and, shifting indices +1 onto {e1 , . . . , e6 } ∼
= F34 inside F72 = F2 e0 ⊕ F34 , define the 7-term alternating
3-form
(1..6)

ωopt := e012 + ηF4

= e012 + e136 + e145 + e235 + e146 + e236 + e245 ∈ Λ3 (F72 ).

(19)

For the explicit Fano plane PG(2, 2) on {0, . . . , 6} with 7 lines {012, 034, 056, 135, 146, 236, 245}, let
ωFano := e012 + e034 + e056 + e135 + e146 + e236 + e245 .
Theorem 4.1 (Complete GLn (F2 )-Orbit Atlas for n ≤ 7). (a) Complete orbit counts and
Orbit–Stabilizer certification (n ≤ 7): The space Λ3 (Fn2 ) partitions into exactly 1, 1, 2, 5,
and 11 nonzero GLn (F2 )-orbits for n = 3, 4, 5, 6, 7 respectively. For n = 7, the 12 orbits

10


Table 1: Complete GL7 (F2 )-orbit atlas of Λ3 (F72 ) (Theorem 4.1, Certificate cert07). Every orbit has
P
35 = 34,359,738,368 with zero remainder.
a distinct contraction-rank histogram, and 11
k=0 |Ok | = 2
Effective dimension deff = 7 − dim Rad(ω). Slice-rank lower bounds sr ≥ ⌈ar⌉ follow from Lovett [9].
Orbit Canonical representative

deff Histogram {r : #}

O0
O1
O2
O6
O3
O4
O5
O7
O8
O9
O10
O11

0
3
5
7
6
6
6
7
7
7
7
7

0
(3)
e012 (= K3 )
(3)
e012 + e034 (∼ K5 )
(3)
e012 + e034 + e056 (∼ K7 )
e012 + e345 (6D split)
e015 + e024 + e123 (6D nilp.)
ηF4 (6D non-split, eq. (18))
e012 + e345 + e036
e012 + e034 + e056 + e135 (∼ ωFano )
e012 + e034 + e135 + e246 (Maj.)
e012 + e345 + e036 + e146 + e256 (G2 )
(1..6)
ωopt = e012 + ηF
(∼ ω0 )
4

Exact biasF2

{0 : 128}
{0 : 16, 2 : 112}
{0 : 4, 2 : 60, 4 : 64}
{0 : 1, 2 : 63, 6 : 64}
{0 : 2, 2 : 28, 4 : 98}
{0 : 2, 2 : 14, 4 : 112}
{0 : 2, 4 : 126}
{0 : 1, 2 : 13, 4 : 82, 6 : 32}
{0 : 1, 2 : 7, 4 : 56, 6 : 64}
{0 : 1, 2 : 3, 4 : 76, 6 : 48}
{0 : 1, 4 : 63, 6 : 64}
{0 : 1, 2 : 1, 4 : 30, 6 : 96}

1
11/32
23/128
71/512
121/1024
25/256
79/1024
79/1024
29/512
29/512
95/2048
37/1024

|O| (% of 235 ) srF2

|StabGL7 |

arF2

0.0000 163,849,992,929,280
1 (0.00%) 0
1.5406
13,872,660,480
11,811 (0.00%) 3
2.4764
70,778,880
2,314,956 (0.01%) 3
2.8503
92,897,280
1,763,776 (0.01%) 3
3.0812
3,612,672
45,354,240 (0.13%) [4, 6]
3.3561
2,752,512
59,527,440 (0.17%) [4, 6]
3.6962
7,741,440
21,165,312 (0.06%) [4, 6]
3.6962
73,728
2,222,357,760 (6.47%) [4, 6]
4.1420
688,128
238,109,760 (0.69%) [5, 6]
4.1420
9,216 17,778,862,080 (51.74%) [5, 7]
4.4301
12,096 13,545,799,680 (39.42%) [5, 7]
4.7905
368,640
444,471,552 (1.29%) [5, 7]

O0 , . . . , O11 (zero plus 11 nonzero) have the exact canonical representatives, contractionrank histograms, rational biases, stabilizer orders, and orbit sizes listed in Table 1, with
Orbit–Stabilizer sum
11
X

|Ok | =

k=0

11
X

|GL7 (F2 )|
= 34,359,738,368 = 235 = |Λ3 (F72 )|
|Stab
(ω
)|
k
GL
(F
)
7
2
k=0

(and similarly 21 , 24 , 210 , 220 for n = 3, 4, 5, 6). Because all 12 contraction-rank histograms are
pairwise distinct, the contraction-rank histogram is a complete GLn (F2 )-orbit invariant for all
n ≤ 7.
(b) Purely analytic spectrum of ηF4 and ωopt , and unique global optimum: Over F2 ,
ηF4 ∈ Λ3 (F62 ) has exact contraction-rank histogram {0 : 1, 4 : 63} and bias 79/1024 (ar ≈ 3.6962,
(1..6)
the unique global bias minimizer in Λ3 (F62 )), and ωopt = e012 + ηF4
∈ Λ3 (F72 ) has exact
contraction-rank histogram {0 : 1, 2 : 1, 4 : 30, 6 : 96} and bias 37/1024 (ar = log2 (1024/37) ≈
4.7905, forcing srF2 (ωopt ) ∈ {5, 6, 7} via Lovett [9]). By part (a), O11 is the strictly unique
global bias minimizer (analytic-rank maximizer) across all 235 forms in Λ3 (F72 ):
min

ω∈Λ3 (F72 )

biasF2 (ω) =

37
,
1024

max arF2 (ω) = log2

ω∈Λ3 (F72 )


1024
37


≈ 4.7905.

In particular, the anonymous referee’s 13-term counterexample ω0 has histogram {0 : 1, 2 : 1, 4 :
30, 6 : 96} and therefore lies in O11 (ω0 ∼GL7 (F2 ) ωopt ).
(c) Characteristic-2 orbit inversions and bias collisions: Across Λ3 (F72 ), three non-classical
phenomena arise:
(i) G2 (2) vs. Fano-sum inversion: The 5-term form e012 +e345 +e036 +e146 +e256 (and v1’s ωmax )
has stabilizer order 12,096 = |G2 (2)|, histogram {0 : 1, 4 : 63, 6 : 64}, and bias 95/2048 (ar ≈
4.4301), constituting the 39.42% Zariski-open G2 (2) orbit O10 . By contrast, the unsigned
7-line Fano sum ωFano lies in the 0.69% parabolic orbit O8 (|Stab| = 212 |GL3 (F2 )| = 688,128,
sparse representative e012 + e034 + e056 + e135 , histogram {0 : 1, 2 : 7, 4 : 56, 6 : 64}, bias
29/512, srF2 ∈ {5, 6}).
(ii) Majority orbit beats G2 (2) in size: Because Gm (F2 ) = {1}, the codimension-1 orbit O9
(e012 + e034 + e135 + e246 ) has smaller finite stabilizer (|Stab| = 9,216 < 12,096) than G2 (2)
and comprises 51.74% of Λ3 (F72 )—yet attains strictly smaller analytic rank than both O10
and O11 .
(iii) Exact non-equivalent bias collisions: Distinct orbits collide in analytic rank despite distinct
contraction histograms: bias(O8 ) = bias(O9 ) = 29/512, and bias(O5 ) = bias(O7 ) = 79/1024.
Proof. Proof of (b) (Purely analytic spectrum of ηF4 and ωopt ). First consider ηF4 (u, v, w) =
TrF4 /F2 (detF4 (u, v, w)) on F34 ∼
= F62 . For any nonzero u ∈ F34 , the F4 -bilinear form (v, w) 7→
11


detF4 (u, v, w) has kernel F4 u (of F4 -dimension 1, i.e., F2 -dimension 2) and is nondegenerate on
the quotient F34 /F4 u (F4 -dimension 2). Since TrF4 /F2 : F4 → F2 is a nonzero F2 -linear functional,
(v, w) 7→ TrF4 /F2 (detF4 (u, v, w)) has the exact same kernel F4 u (if v ∈
/ F4 u, pick w ∈ F34 with
ηF4
detF4 (u, v, w) = ζ, giving Tr(ζ) = 1). Hence rankF2 (Mu ) = 6 − 2 = 4 for all 63 nonzero u ∈ F62 ,
proving histogram {0 : 1, 4 : 63} and biasF2 (ηF4 ) = (1 + 63/16)/64 = 79/1024.
(1..6)
Now consider ωopt = e012 + ηF4 on F72 = F2 e0 ⊕ F34 , where L1 := spanF2 (e1 , e2 ) = F4 × {0} × {0}.
Write any x ∈ F72 as x = ae0 + u with a ∈ F2 and u = (u1 , u2 , u3 ) ∈ F34 .
• If u = 0 and a = 0 (1 vector): M0 = 0 (rank 0).
• If u = 0 and a = 1 (1 vector): Me0 = e1 ∧ e2 , which has rank 2.
• For u ̸= 0, write ℓu (v) := (e1 ∧ e2 )(u, v) for the e0 -contraction row/column of Mx ; writing
u1 = α + βζ (α, β ∈ F2 ), ℓu vanishes iff u1 = 0. The 7 × 7 contraction matrix Mae0 +u in block
form on F2 e0 ⊕ F34 is
!
0
ℓ⊤
u
Mae0 +u =
.
ℓu Muη + a(e1 ∧ e2 )
Subcase 1: u1 = 0 and (u2 , u3 ) ̸= (0, 0) (15 choices of u × 2 choices of a = 30 vectors). Then
ℓu = 0, so the e0 -row and column vanish. The 2-dimensional F2 -subspace F4 u ⊂ {0} × F24 lies
in ker(Muη ) ∩ ker(e1 ∧ e2 ), giving rank(Mae0 +u ) ≤ 4. Conversely, choosing w ∈ {0} × F24 with
2 R
detF4 (e1 , u, w) = 1, the restriction of Muη + a(e1 ∧ e2 ) to L1 ⊕ F4 w has 4 × 4 block matrix aJ
R⊤ 0
with R ∈ GL2 (F2 ) invertible (representing (v1 , vw ) 7→ TrF4 /F2 (v1 vw )), which has rank 4 for both
a = 0 and a = 1. Hence all 30 vectors have rank 4.
Subcase 2: u1 ̸= 0 (3 · 16 = 48 choices of u × 2 choices of a = 96 vectors). Since u1 ̸= 0, {u1 , ζu1 }
is an F2 -basis of L1 with ℓu (ζu) = (e1 ∧ e2 )(u1 , ζu1 ) = α2 + αβ + β 2 = 1 (as (α, β) ̸= (0, 0) in
⊤
F2 ). Thus e1 ∧ e2 = ℓu ℓ⊤
ζu + ℓζu ℓu , giving the exact matrix congruence
1
0
a ℓζu I6

Mae0 +u =

!

0 ℓ⊤
u
ℓu Muη

!

1 a ℓ⊤
ζu
0 I6

!

= P ⊤ Mu P.

(20)

Hence rankF2 (Me0 +u ) = rankF2 (Mu ) for every u with u1 ̸= 0. Moreover, ζu ∈ F4 u = ker(Muη )
while ℓu (ζu) = 1 ̸= 0; bordering the rank-4 alternating matrix Muη by a vector ℓu that does not
vanish on ker(Muη ) increases the rank by exactly 2, so rankF2 (Mu ) = 6. Thus all 96 vectors have
rank 6.
Summing via (1) gives biasF2 (ωopt ) = (1 + 1/4 + 30/16 + 96/64)/128 = 37/1024.
Proof of (a) and (c). Every alternating 3-form ω ∈ Λ3 (Fn2 ) with radical R := {x : Mx = 0} of
dimension n−d descends uniquely to a nondegenerate alternating 3-form on the d-dimensional quotient
Fn2 /R. The stabilizer of ω in GLn (F2 ) acts on R as GLn−d (F2 ), on Fn2 /R as StabGLd (F2 ) (ω̄), and
∼ Fd(n−d) unipotent radical; thus |StabGL (F ) (ω)| = |StabGL (F ) (ω̄)| ·
freely on the Hom(Fn /R, R) =
2

2

n

2

d

2

2d(n−d) |GLn−d (F2 )|, and the corresponding orbit size is nd 2 |OGLd (ω̄)|. For d = 3 (e012 ), |StabGL3 | =
|GL3 (F2 )| = 168 (|O| = 1). For d = 5 (e012 + e034 ), e0 is unique up to ker(e∗0 ) with 24 translations
and Sp4 (F2 ) on the quotient: |StabGL5 | = 24 |Sp4 (F2 )| = 11,520 (|O| = 868). For d = 6, the three
nondegenerate orbits O3 (|StabGL6 | = 2|GL3 (F2 )|2 = 56,448, |O| = 357,120), O4 (28 |GL3 (F2 )| =
43,008, |O| = 468,720), and O5 = ηF4 (|SL3 (F4 ) ⋊ Gal(F
/F )| = 120,960, |O| = 166,656) have
4 2
pairwise distinct histograms and satisfy 1 + 63 2 · 1 + 65 2 · 868 + 357,120 + 468,720 + 166,656 =
1,048,576 = 220 (and 1 + 1 = 21 , 1 + 15 = 24 , 1 + 155 + 868 = 210 for n = 3, 4, 5).
(3)
For d = 7: in O6 (e012 + e034 + e056 ∼ K7 by (11)), the 63 rank-2 vectors form the unique
hyperplane H = span(e1 , . . . , e6 ) preserved by every g ∈ Stab, forcing g|H ∈ Sp6 (F2 ) (since BH
has rank 6 ≥ 4, no e0 -component can appear in g(H)) and g(e0 ) = e0 + h (h ∈ H, 26 choices), so
|StabGL7 (O6 )| = 26 |Sp6 (F2 )| = 92,897,280 (|O6 | = 1,763,776). For the remaining five nondegenerate
7-dimensional orbits O7 , O8 , O9 , O10 , O11 , exact bitset-pruned backtracking in Certificate cert07
(src/verify_tensor_ranks_v2.py) certifies exact stabilizer orders 73,728, 688,128, 9,216, 12,096 =
|G2 (2)|, and 368,640 = 26 · 120,960
(the stabilizer in SL3 (F4 ) ⋊ C2 of one of the 21 F4 -lines in P2 (F4 ),
21
6
times 2 shifts of e0 ). All 12 histograms in Table 1 are pairwise distinct, so the 12 orbits are pairwise
disjoint; their orbit sizes sum identically to 235 (verified in Lean 4 as thm36–thm37). Hence no


12


(a) Complete 11-Orbit Spectrum of Λ3(72) (Sum = 235)

(b) Contraction-Rank Histograms of Key 7D Orbits
8 (ωFano)

5.0

7
4 (6D nilp.)

3.5
3.0

Vector count (sum = 128)

Analytic rank ar2 (ω)

9 (Maj., 51.74%)

5 (η4 )

3 (6D split)

6 (K7 )
(3)

2 (5D)

2.5

96

10 (G2(2))

8 (ωFano, 0.69%)

4.0

9 (Majority)

100

11 (Opt., 1.29%, 37/1024)
10 (G2(2), 39.42%)

4.5

2.0

11 (Global Opt.)

80

76
64

63

60

64

56
48

40
30

20
1 (3D)

1.5

7
1

1

1

3

1

1

0
4

5

6

7

8

9

10

0

2

4

6

Contraction matrix rank rank2 (Mx)

log10 || (orbit size in Λ3(72))

Figure 3: Complete GL7 (F2 )-orbit atlas of Λ3 (F72 ) (Theorem 4.1, Table 1). (a) All 11 nonzero orbits
(1..6)
plotted by log10 |O| versus arF2 (ω), showing that the unique global optimum O11 (ωopt = e012 +ηF4 ,
1.29%, bias = 37/1024) strictly outperforms both the 39.42% Zariski-open G2 (2) orbit O10 (95/2048)
and the 51.74% majority orbit O9 (29/512). (b) Exact contraction-rank histograms of the four key
7-dimensional orbits O8 , O9 , O10 , O11 .
other orbit exists, the contraction-rank histogram is a complete GL7 (F2 )-orbit invariant, ωFano ∈ O8 ,
ωmax ∈ O10 , ω0 ∈ O11 , and O11 is the unique global bias minimizer (ordering proved in Lean 4 as
thm43–thm45). Finally, srF2 (O8 ) ≤ 6 because e012 + e034 + e056 and e135 each have slice rank 3, and
similarly srF2 (O7 ) ≤ 6 via (e012 + e036 ) + e345 . See Figure 3.

5

Unbounded 2m-Tensor Separation Between Analytic, Partition,
and Slice Rank

For tensors of order k ≥ 4, partition rank and slice rank diverge arbitrarily. Consider the balanced
(2m)
2m-tensor Td
: (Fd )2m → F defined by
(2m)

Td

m
Y

x(1) , y (1) , . . . , x(m) , y (m) :=


(21)

⟨x(j) , y (j) ⟩.

j=1
(4)

(4)

The order-4 separation prF (Td ) = 1 < d = srF (Td ) is a standard motivating example in the
slice/partition-rank literature [12, 9, 11]; Theorem 5.1 packages the general-m Idm -flattening argument
together with the exact closed-form bias across all primes p ≥ 2 and all d, m ≥ 2.
(2m)

Theorem 5.1 (Exact Closed-Form Bias and Unbounded Separation on Td ). Let d ≥ 2 and m ≥ 2
be integers.
(2m)
(a) Field-independent partition vs. slice rank gap: Over every field F, prF (Td ) = 1 and
(2m)
srF (Td ) = d.
(b) Exact closed-form analytic rank over every prime field Fp : For every prime p ≥ 2,
(2m) 
biasFp Td
=1−
(2m)

so arFp (Td

(2m)

) < 1 = prFp (Td


p−1
p

m−1

(2m)

) < d = srFp (Td

1 − p−d

m

>

1
,
p

(22)

) strictly for all d, m ≥ 2 and all primes


(2m)
p ≥ 2, with asymptotic ceiling limd→∞ arFp (Td ) = − logp 1 − ((p − 1)/p)m−1 (which equals

1 at m = 2 and decays exponentially in m for m ≥ 3).
13


(2m)

(4)

(b) Decay of lim arp (Td

(a) Unbounded 4-Tensor Separation on Td

d→∞

(4)
sr(Td ) = d

10

) with m
p=2

1.0

p=3
p=5

(4)

(4)
ar2 (Td ) < 1

8

Asymptotic arp ceiling

Tensor rank invariant

pr(Td ) = 1
(4)

ar3 (Td ) < 1

6

4

2

p=7

0.8

0.6

0.4

0.2

0

0.0
2

3

4

5

6

7

8

9

10

2

Dimension d

3

4

5

6

7

8

9

10

Number of inner-product factors m

(2m)

Figure 4: Unbounded 2m-tensor separation arFp < pr = 1 < d = sr on Td

(Theorem 5.1). (a) Exact

(4)
(2m)
rank hierarchy on Td . (b) Exponential decay of limd→∞ arFp (Td ) = − logp (1 − ((p − 1)/p)m−1 )

with factor count m.

(2m)

factors as the product of the bilinear form ⟨x(1) , y (1) ⟩ and
Proof. Proof of (a). Since m ≥ 2, Td
Qm
P
(1) (1)
(2m)
the (2m − 2)-linear form j=2 ⟨x(j) , y (j) ⟩, so prF (Td ) = 1. Expanding ⟨x(1) , y (1) ⟩ = di=1 xi yi
(2m)

(2m)

(2m)

writes Td
as a sum of d multilinear slices, so srF (Td ) ≤ d. Conversely, flattening Td
across
(1)
(m)
(1)
(m)
m
m
the bipartition A := (x , . . . , x ) versus B := (y , . . . , y ) produces the d × d Kroneckerproduct matrix Id⊗m = Idm , of rank dm over every field F. Every multilinear slice separating a single
mode x(r) (or symmetrically y (r) ) from the remaining 2m − 1 modes flattens across A-vs-B (up to
mode permutation) to the Kronecker product of a vector f ∈ Fd with a dm−1 × dm matrix, which
(2m)
(2m)
has rank at most dm−1 . By rank subadditivity, dm ≤ srF (Td ) · dm−1 , giving srF (Td ) ≥ d.
Proof of (b). Let Zj := ⟨x(j) , y (j) ⟩ ∈ Fp for independent uniform (x(j) , y (j) ) ∈ Fdp × Fdp . If
x(j) = 0 (probability p−d ), then Zj = 0; if x(j) =
̸ 0 (probability 1 − p−d ), then Zj is uniform over Fp .
p−1
Hence Zj =
̸ 0 with probability qnz := p (1 − p−d ), and conditioned on Zj ̸= 0, Zj is uniform on
Qm
m
F×
p . By independence, Z :=
j=1 Zj is nonzero with probability qnz , and conditioned on Z ̸= 0, Z is
1
uniform on F×
p (where p−1

(2m)
1
ωpa = − p−1
). Evaluating biasFp (Td ) = E[ωpZ ] gives
a∈F×
p

P

(2m) 
m
m
= (1 − qnz
) · 1 + qnz
biasFp Td

1
−
p−1


p m
=1−
q =1−
p − 1 nz


p−1
p

m−1

(2m)

Since m ≥ 2 and d ≥ 1, ((p−1)/p)m−1 ≤ (p−1)/p and (1−p−d )m < 1, so biasFp (Td
(2m)

strictly, proving arFp (Td

6

1 − p−d

m

.

1
) > 1− p−1
p = p

) < 1. See Figure 4.

Unified Summary Table, Verification Architecture, and Trust
Boundary

Table 2 compiles the exact rank-separation hierarchy across all four theorem families. All formal
proofs and exact rational certificates are bundled directly inside this deposit and reproduce cleanly
from source:
lean -DwarningAsError=true lean/TensorRankSeparationsV2.lean
python src/verify_tensor_ranks_v2.py .
pytest -q -W error tests/test_tensor_ranks_v2.py

14


Table 2: Exact zero-float bias and rank-hierarchy census across Theorems 2.1–5.1. Analytic rank
arFp , partition rank prFp , and slice rank srFp are over Fp ; geometric rank grFp is over the algebraic
closure Fp . All sr/pr lower bounds deduced from ar invoke Lovett’s arFp ≤ prFp = srFp (k = 3) [9].
Tensor family
(3)

Kn (n ∈ {3, 4})
(3)
Kn (n ∈ {5, 6})
(3)
Kn (n ∈ {7, 8})
(3)
K6
(3)
Kn (n ≥ 3, odd p ≥ 3)
det3
M2
Mn (n ≥ 2)
ωFano ∈ O8 ⊂ Λ3 (F72 )
ωG2 ∈ O10 ⊂ Λ3 (F72 )
ωopt ∈ O11 ⊂ Λ3 (F72 )
(2m)
Td
(d, m ≥ 2)

Field Exact biasFp
F2
F2
F2
F3
Fp
Fp
Fp
Fp
F2
F2
F2
Fp

11/32
23/128
71/512
8821/531441
Eq. (7)
p−2 + p−3 − p−5
(p4 + 3p3 − 2p2 − 2p + 1)/p7
2 P
p−n
N (n, r)p−nr
r p
29/512
95/2048
37/1024 (unique min)
1 − ((p − 1)/p)m−1 (1 − p−d )m

arFp

grF / prFp

srFp

1.5406
2.4764
2.8503
3.7306
∈ ((n0 − 1)cp , (n0 + 1)cp )
< 2 (1.5406 at p = 2)
< 3 (2.1420 at p = 2)
< ⌈3n2 /4⌉ (lim ⌈3n2 /4⌉)
4.1420
4.4301
4.7905 (unique max)
<1

gr = 2
gr = 3
gr = 3
pr ≥ 4
pr = sr
gr = 2
gr = 3
gr = ⌈3n2 /4⌉
pr = sr ≥ 5
pr = sr ≥ 5
pr = sr ≥ 5
pr = 1

3
3
3
∈ [4, 6]
∈ [max(3, n − 3), n]
3
4
n2
∈ {5, 6}
∈ [5, 7]
∈ [5, 7]
d

p

References
[1] Jonah Blasiak, Thomas Church, Henry Cohn, Joshua A. Grochow, Eric Naslund, William F.
Sawin, and Chris Umans. On cap sets and the group-theoretic approach to matrix multiplication.
Discrete Analysis, 2017:3:1–27, 2017.
[2] Alex Cohen and Guy Moshkovitz. Structure vs. randomness for bilinear maps. Discrete Analysis,
2022:12:1–21, 2022.
[3] Alex Cohen and Guy Moshkovitz. Partition and analytic rank are equivalent over large fields.
Duke Mathematical Journal, 172(13):2433–2470, 2023.
[4] Arjeh M. Cohen and Aloysius G. Helminck. Trilinear alternating forms on a vector space of
dimension 7. Communications in Algebra, 16(1):1–25, 1988.
[5] Jordan S. Ellenberg and Dion Gijswijt. On large subsets of Fnq with no three-term arithmetic
progression. Annals of Mathematics, 185(1):339–343, 2017.
[6] W. Timothy Gowers and Julia Wolf. Linear forms and higher-degree uniformity for functions
on Fnp . Geometric and Functional Analysis, 21(1):36–69, 2011.
[7] Oliver Janzer. Polynomial bound for the partition rank vs. the analytic rank of tensors. Discrete
Analysis, 2020:7:1–18, 2020.
[8] Swastik Kopparty, Guy Moshkovitz, and Jeroen Zuiddam. Geometric rank of tensors and
subrank of matrix multiplication. Discrete Analysis, 2023:1:1–25, 2023.
[9] Shachar Lovett. The analytic rank of tensors and its applications. Discrete Analysis, 2019:7:1–10,
2019.
[10] Luka Milićević. Polynomial bound for partition rank in terms of analytic rank. Geometric and
Functional Analysis, 29(5):1503–1530, 2019.
[11] Eric Naslund. The partition rank of a tensor and k-right corners in Fnq . Journal of Combinatorial
Theory, Series A, 174:105190, 2020.
[12] Will Sawin and Terence Tao. Notes on the slice rank of tensors. Blog post, https://terrytao
.wordpress.com/2016/08/24/notes-on-the-slice-rank-of-tensors/, August 2016.
[13] Jan Arnoldus Schouten. Klassifizierung der alternierenden größen dritten grades in 7 dimensionen.
Rendiconti del Circolo Matematico di Palermo, 55:137–156, 1931.
15


Table 3: Formal Verification Trust Boundary for ARR-2026-70GZWAHVTB8FKB8C v2, cleanly delineating Layer 1 (Lean 4.36.0 pure Init-only kernel), Layer 2 (zero-float exact-Q/Z Python certificates
and pytest), and analytic proofs in Sections 2–5.
Layer

Formally machine-checked / exact-computed
scope

Explicitly outside this layer (proved
analytically in text)

Layer 1: Lean 4.36.0
(lean/TensorRank
SeparationsV2.lean, 52
audited theorems, 0
imports, 0 sorryAx, 0
Classical.choice, 0
ofReduceBool)

Universally quantified cleared-denominator
(3)
bias identities and strict bounds for F2 Kn
(thm01–thm08); odd-p Z0 (r) recurrence,
summand algebra, universal lower/upper bias
bounds for all p ≥ 3, n0 ≥ 3 proving
(n0 − 1)cp < ar < (n0 + 1)cp , F3 substitution,
and exact F3 /F5 /F7 crossings (thm09–thm22);
universal det3 , M2 , Mn square-completion and
q-binomial factor > 1 proofs (thm23–thm32);
complete n ≤ 7 Orbit–Stabilizer products, sum
= 235 , histogram-to-bias checks, collisions, and
unique global minimum ordering
(2m)
(thm33–thm46); universal Td
flattening
implication and strict ar < 1 / monotonicity
bounds (thm47–thm52).

Linear-algebraic definitions of rankFp (Mu ), srF ,
prF , grF , additive character orthogonality,
Kloosterman-sum derivation of (8), Kronecker
flattening rank Id⊗m , and GL7 (F2 ) stabilizer
group enumeration (all proved analytically in
Sections 2–5 and cross-verified in Layer 2).

Layer 2: Zero-Float
Python
(src/verify_tensor_
ranks_v2.py, AST_AUDIT =
(0,0,0), 8 certificates, 161
pytest -W error tests)

Exhaustive exact Gaussian elimination over Fp
(3)
for Kn (F2 n ≤ 9, F3 n ≤ 7, F5 n ≤ 5, F7
n ≤ 4), det3 (p ∈ {2, 3, 5, 7}) + hyperplane
sr = 3 checks, M2 (p ∈ {2, 3, 5}), Mn
q-binomial tables (n ≤ 5, p ≤ 11); exact
stabilizer backtracking for all nondegenerate
orbits of Λ3 (Fn
2 ) (n ≤ 7) verifying
Orbit–Stabilizer sum = 235 and placing
ωFano , ωmax , ω0 , ωopt ; exact brute-force
(4)
character sums for Td .

Asymptotic limits (n → ∞, p → ∞, d → ∞)
and infinite-family universality beyond finite
test grids (proved analytically in Sections 2–5
and checked symbolically in Layer 1).

[14] Terence Tao. A symmetric formulation of the Croot–Lev–Pach–Ellenberg–Gijswijt capset bound.
Blog post, https://terrytao.wordpress.com/2016/05/18/a-symmetric-formulation-o
f-the-croot-lev-pach-ellenberg-gijswijt-capset-bound/, May 2016.
[15] Roy Westwick. Real trivectors of rank seven. Linear and Multilinear Algebra, 10(3):183–204,
1981.

16


Table 4: Verbatim SHA-256 cryptographic digest registry for all Lean 4.36.0, zero-float Python, test,
and certificate artifacts bundled in ARR-2026-70GZWAHVTB8FKB8C v2.
Bundle path

Verbatim SHA-256 digest

lean/TensorRankSeparationsV2.lean
data/lean_axioms_audit.txt
src/verify_tensor_ranks_v2.py
tests/test_tensor_ranks_v2.py
data/verification_report.json
data/certificates/MANIFEST.json
data/certificates/cert01_kn3_f2.json
data/certificates/cert02_kn3_f3.json
data/certificates/cert03_kn3_f5_f7.json
data/certificates/cert04_kn3_odd_table.json
data/certificates/cert05_det3.json
data/certificates/cert06_mn_qbinom.json
data/certificates/cert07_lambda3_f2_atlas.json
data/certificates/cert08_t2m_separation.json

c887278e602e9c748fd41bdc80fc204bc70ec8086d981208a2c3cecc8ec93a00
87448bc2967598747c5a405e35bb7cd5e0bdcbec7c9020126ad05cca9772dcd6
8fde2bdefe3a1947deb2b44c3a31ec11976ba73146ecd0aef9291ac3e209c7e3
66e9ba4233683aa56053bf5b587140ec7179c5c6ccf22401da99864998fedfc3
f1d74031a30adc34b287424a8e2a5475898790bf85456f961f8374be4a3729f8
d5f42d487d24f29e457ce3e4c8fc36dfb04aea627fda7a1fcf3937d3f74aa79f
081702b864b249ac086cb3b18395c12318827f24233d6703503608eacd845c97
ddb7b72dda0532c2cf52127fb53ec48e3179d4512050685295df5770622637c9
394ee71a86b5fb00401bce70f638343d1cdfbb8d3dda5bdb958e8e52afae5f05
3fbb96e2a20051e19d4e306dc3bbc8bd75f3f6e1528c50a0a07534303c7cdaca
a1c25aadde765aaddf6647eab9713aaa2a75ca4055ac53fa8527fa84f0ce494c
b5f73a395f0e27caac53d860a3f4705660b79e1b340ceab2bf9ddeab6a6861f8
8feb4575fd728bb4cacf08a170191271bfc3cb6d607b47a8870edf825fadaeb0
4da75cc03789b1d9b45922070b8a07671254bd96289ccc83faa3a54346f05a47

17
