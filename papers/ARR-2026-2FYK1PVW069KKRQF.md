# Fibre-Resolved Skew-Bollobas Reset Bounds for Synchronizing Automata: Unconditional Reduction to Simple Automata Above 5/96, Sharpening of the 1/8 Barrier to 1/12, and Universal Monolith Realizability

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2FYK1PVW069KKRQF/](https://airr.science/papers/ARR-2026-2FYK1PVW069KKRQF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2FYK1PVW069KKRQF/ARR-2026-2FYK1PVW069KKRQF-v2.pdf](https://airr.science/papers/ARR-2026-2FYK1PVW069KKRQF/ARR-2026-2FYK1PVW069KKRQF-v2.pdf)
- **AIRR Identifier:** `ARR-2026-2FYK1PVW069KKRQF` (`v2`) · **Date:** `2026-12-04` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Mathematics, Synchronizing automata, Cerny conjecture, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.00/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262fyk1pvw069kkrqf.v2](https://n2t.net/ark:/77985/a1arr20262fyk1pvw069kkrqf.v2)

## How to Cite

> Lluis Eriksson (2026). Fibre-Resolved Skew-Bollobas Reset Bounds for Synchronizing Automata: Unconditional Reduction to Simple Automata Above 5/96, Sharpening of the 1/8 Barrier to 1/12, and Universal Monolith Realizability. AIRR.SCIENCE, ARR-2026-2FYK1PVW069KKRQF (v2). https://airr.science/papers/ARR-2026-2FYK1PVW069KKRQF/

```bibtex
@article{arr_2026_2fyk1pvw069kkrqf,
  author  = {Lluis Eriksson},
  title   = {{Fibre-Resolved Skew-Bollobas Reset Bounds for Synchronizing Automata: Unconditional Reduction to Simple Automata Above 5/96, Sharpening of the 1/8 Barrier to 1/12, and Universal Monolith Realizability}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2FYK1PVW069KKRQF (v2)},
  url     = {https://airr.science/papers/ARR-2026-2FYK1PVW069KKRQF/},
}
```

## Abstract

Let A = (Q, Sigma) be a strongly connected synchronizing deterministic finite automaton with n = |Q| states admitting a nontrivial congruence sigma with s = |Q/sigma| >= 2 classes of sizes c_1,..., c_s >= 1 and minimum class size b = min_j c_j. Applying Frankl's exterior-algebra skew-Bollobas theorem class-by-class to the congruence-preserving trajectory of a k-element subset inside sigma-classes and summing over k = 2..b, we prove the unconditional reset-threshold bound rt(A) <= rt(A/sigma) + (s - 1) + G(c_1,..., c_s), where G(c_1,..., c_s) = sum_{m=1}^s [C(c_m + 1, 3) - C(c_m - b + 2, 3)]. This holds for every nontrivial congruence without assuming monoliths, semisimplicity, or radical decompositions, and eliminates the O(n^{5/2}) radical suffix of prior reductions. Using exact mass-transfer convexity, an exact negative finite-size remainder identity, and an all-s sum-of-squares factorization of the continuous relaxation Phi_s(beta), we prove that G(c_1,..., c_s) < ((4s - 3)/(6*(3s - 2)^2)) n^3 <= (5/96) n^3 for every finite n and every s >= 2, attained uniquely at the rational interior maximizer beta_G*(s) = 1/(3s - 2). Three unconditional consequences follow: (i) for every finite n >= 5, every strongly connected synchronizing automaton admitting a congruence without singleton classes (b >= 2) satisfies rt(A) < (5/96) n^3 (approx. 0.05208 n^3, more than 3.17x below Shitov's general bound 0.1654 n^3); (ii) the asymptotic cubic constant satisfies c_all <= max{c_simple, 5/96}, reducing every cubic bound strictly above 5/96 unconditionally to simple strongly connected automata; and (iii) combining this with the simple-automaton bounds of Rodaro and Venturi (arXiv:2612.02285) sharpens their Theorem D unconditionally from c_all <= max{c_{E_2}, 1/8} to c_all <= max{c_{E_2}, 1/12}. We further resolve the non-singleton monolith realizability problem completely by constructing an explicit 4-letter strongly connected synchronizing automaton A(c_0,..., c_{s-1}) with exact congruence lattice {Delta_Q, sigma, Nabla_Q} and monolith class sizes (c_0,..., c_{s-1}) for every integer partition with s >= 2 and c_m >= 2. Finally, we contrast G against the weaker pair-sum budget F(c) = (b - 1) sum_m C(c_m, 2) from v1, proving discrete non-overtaking n_{0,F}^{mult}(s) = infinity for s in {2, 3, 4, 5} via exact integer SOS identities. All core algebraic identities, finite-n inequalities, and irrationality proofs are machine-verified in standalone zero-import Lean 4.36.0 (8 public theorems, 0 sorry, 0 warnings, 0 Classical.choice) paired with an AST-audited pure-Q Python verification suite.

## Full Text

AIRR.SCIENCE · ARR-2026-2FYK1PVW069KKRQF v2 [math.CO] 2026-12-04
Fibre-Resolved Skew-Bollobás Reset Bounds for
Synchronizing Automata: Unconditional Reduction
to Simple Automata Above 5/96, Sharpening of the
1/8 Barrier to 1/12, and Universal Monolith
Realizability
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 4, 2026
Abstract
Let A = (Q, Σ) be a strongly connected synchronizing deterministic ﬁnite automaton
with n = |Q| states admitting a nontrivial congruence σ with s = |Q/σ| ≥2 classes of sizes
c1, . . . , cs ≥1 and minimum class size b = minj cj. Applying Frankl’s exterior-algebra skew-
Bollobás theorem class-by-class to the congruence-preserving trajectory of a k-element subset
inside σ-classes and summing over k = 2, . . . , b, we prove the unconditional reset-threshold
bound
rt(A) ≤rt(A/σ) + (s −1) + G(c1, . . . , cs),
G(c1, . . . , cs) =
s
X
m=1
cm + 1
3

−
cm −b + 2
3

.
This applies to every nontrivial congruence σ without assuming monoliths, semisimplicity,
or radical decompositions, and removes the O(n5/2) radical suﬃx of prior reductions. Using
exact mass-transfer convexity, an exact negative ﬁnite-size remainder identity, and an all-s
sum-of-squares factorization of the continuous relaxation Φs(β), we prove that G(c1, . . . , cs) <
4s−3
6(3s−2)2 n3 ≤
5
96 n3 for every ﬁnite n and every s ≥2, with unique interior maximizer
β∗
G(s) =
1
3s−2.
Three unconditional consequences follow: (i) for every ﬁnite n ≥5, ev-
ery strongly connected synchronizing automaton admitting a congruence without singleton
classes (b ≥2) satisﬁes rt(A) <
5
96 n3 ≈0.05208 n3, more than 3.17× below the best general
bound of Shitov (≈0.1654 n3); (ii) the asymptotic cubic reset constant call for all synchroniz-
ing automata satisﬁes call ≤max{csimple, 5
96}, reducing every cubic bound strictly above 5/96
unconditionally to simple strongly connected automata; and (iii) combining this reduction
with the simple-automaton bounds of Rodaro and Venturi (arXiv:2612.02285) sharpens
their Theorem D unconditionally from call ≤max{cE2, 1
8} to call ≤max{cE2, 1
12}, eliminating
the entire non-simple 1/8 bottleneck. We further resolve the non-singleton monolith realizabil-
ity problem completely by constructing an explicit 4-letter strongly connected synchronizing
automaton A(c0, . . . , cs−1) whose congruence lattice is exactly {∆Q, σ, ∇Q} with monolith
class sizes (c0, . . . , cs−1) for every integer partition with s ≥2 and cm ≥2. Finally, we con-
trast G against the weaker pair-sum budget F(c) = (b −1) P
m
cm
2

studied in v1, closing
the discrete non-overtaking proof (nmult
0,F (s) = ∞for s ∈{2, 3, 4, 5}) via exact integer sum-of-
squares identities. All core algebraic identities, ﬁnite-n inequalities, and irrationality proofs
are machine-veriﬁed in standalone zero-import Lean 4.36.0 (8 public theorems, 0 sorry, 0
warnings, no Classical.choice) alongside an AST-audited pure-Q Python veriﬁcation suite.
1


1
Introduction and Main Results
The Černý conjecture [1] asserts that every synchronizing deterministic ﬁnite automaton A =
(Q, Σ) on n = |Q| states has reset threshold rt(A) ≤(n −1)2; see [8] for a comprehensive survey.
Unconditionally, the classical Pin–Frankl bound [2, 4] establishes rt(A) ≤n3−n
6
≈0.1667 n3, later
reﬁned to 114
685 n3 + O(n2) ≈0.1664 n3 by Szykuła [7] and to
 7
48 + 15625
798768
n3 + o(n3) ≈0.1654 n3
by Shitov [6].
Recently, Rodaro and Venturi [5] developed a structural theory of minimum-state counterex-
amples to the Černý conjecture and proved a cubic reduction (Theorem D / Theorem 7.7 of [5]):
letting call denote the asymptotic cubic constant lim supn→∞max|Q|=n rt(A)/n3 over all syn-
chronizing automata and cE2 the corresponding constant over the class E2 of strongly connected
simple synchronizing automata of former rank 2 with residual local groups isomorphic to C2,
they proved
call ≤max
cE2, 1
8
	.
In their proof, simple automata outside E2 already obey the sharper bound rt(A) ≤n(n−1)2
12
(Theorem 5.7 of [5], constant 1/12, or (n −1)2 when the local groups are trivial). The larger
bottleneck 1/8 = 0.125 arises exclusively from the non-simple (quasi-simple and radical) branches,
where synchronizing inside a class of the monolith σ of class sizes c1, . . . , cs (b = minj cj) is
bounded by the pair-sum budget (b −1)Pσ = (b −1) Ps
m=1
cm
2
 ≤n3/8, attained in the limit by
balanced 2-class congruences (s = 2, c1 = c2 = n/2).
The earlier version (v1) of this paper analyzed the s-resolved extremal behavior of the pair-
sum budget F(c) = (b −1)Pσ, isolating its 1/8 ceiling to s = 2 but leaving the s = 2 bottleneck
intact, leaving congruence realizability open, and proving no unconditional reset-threshold im-
provement. In this substantially revised v2, we resolve all three limitations at once by replacing
the pair-sum descent with a ﬁbre-resolved Skew-Bollobás descent:
1. Unconditional Fibre-Resolved Skew-Bollobás Bound (Theorem 2.2): For every
strongly connected synchronizing automaton A and every nontrivial congruence σ with class
sizes c1, . . . , cs ≥1 and b = minm cm,
rt(A) ≤rt(A/σ) + (s −1) + G(c1, . . . , cs),
G(c1, . . . , cs) =
s
X
m=1
" 
cm + 1
3
!
−
 
cm −b + 2
3
!#
.
No monolith, semisimplicity, or radical classiﬁcation is needed, and no O(n5/2) radical suﬃx
appears.
2. Exact All-s Extremal Ceiling for G (Theorem 3.1): Mass-transfer convexity, an exact
negative ﬁnite-size remainder identity, and a single all-s sum-of-squares (SOS) factorization
prove that for every ﬁnite n and every s ≥2,
G(c1, . . . , cs) <
4s −3
6(3s −2)2 n3 ≤
5
96 n3 ≈0.052083 n3,
lowering the non-simple ﬁbre ceiling from 1/8 to 5/96 (a 2.4× reduction overall and a 3×
reduction on balanced congruences).
3. Finite-n Non-Singleton Congruence Bound, Reduction to Simple Automata, and
Sharpening of Rodaro–Venturi Theorem D (Theorem 4.1 and Corollary 4.2): For
every ﬁnite n ≥5, every strongly connected synchronizing automaton admitting a congruence
without singleton classes (b ≥2) satisﬁes rt(A) < 5
96 n3. Moreover, unconditionally,
call ≤max
csimple,
5
96
	,
2


and combining with [5, Theorems 3.21 and 5.7, Corollary 5.11] unconditionally sharpens
Rodaro and Venturi’s Theorem D from max{cE2, 1
8} to
call ≤max
cE2,
1
12
	.
4. Universal Monolith Realizability (Theorem 5.1): Every integer partition (c0, . . . , cs−1)
with s ≥2 and cm ≥2 is realized as the exact unique nontrivial congruence (monolith)
Cong(A) = {∆Q, σ, ∇Q} of an explicit 4-letter strongly connected synchronizing automaton.
5. Complete Comparison with the Pair-Sum Budget F (Theorem 6.1): We contrast
the all-s rational interior regime of G against the s = 5 phase transition and all-s ≥6
quadratic irrationality of F, supplying the exact integer SOS proof of discrete non-overtaking
(nmult
0,F (s) = ∞for s ∈{2, 3, 4, 5}) that was missing in v1.
2
Fibre-Resolved Skew-Bollobás Reset Bound
We work with deterministic ﬁnite automata A = (Q, Σ) acting on the right on a ﬁnite state set
Q of size n = |Q|. A congruence σ ∈Cong(A) is an equivalence relation on Q preserved by every
letter a ∈Σ (i.e. p ≡σ q =⇒pa ≡σ qa). A congruence is nontrivial if ∆Q ⊊σ ⊊∇Q, where ∆Q
is equality and ∇Q = Q × Q; A is simple if Cong(A) = {∆Q, ∇Q}.
For completeness, we include the short exterior-algebra proof of Frankl’s skew version [2] of
Bollobás’s set-pair theorem (following Lovász’s wedge-product method [3]) in the exact b = 2
form needed below.
Lemma 2.1 (Frankl’s Skew Bollobás Theorem for Pairs [2]). Let U be a ﬁnite set, let a ≥0 be
an integer, and let (X1, E1), . . . , (Xr, Er) be pairs of subsets of U with |Xt| = a and |Et| = 2 for
all 1 ≤t ≤r. Assume that:
(i) Xt ∩Et = ∅for all 1 ≤t ≤r; and
(ii) Xu ∩Et ̸= ∅for all 1 ≤u < t ≤r.
Then r ≤
a+2
2
.
Proof. If a = 0, then Xu = ∅for all u, so (ii) forbids any pair u < t, giving r ≤1 =
2
2
. Assume
a ≥1 and put N = a + 2. Assign distinct real numbers {τx : x ∈U} to the elements of U and
map each x ∈U to the moment-curve vector vx = (1, τx, τ 2
x, . . . , τ N−1
x
) ∈RN. Any N distinct
vectors among {vx : x ∈U} have nonzero Vandermonde determinant and are therefore linearly
independent.
Fix an arbitrary total order on U.
For each t ∈{1, . . . , r}, form the exterior
products
xt =
^
y∈Xt
vy ∈
a^
RN,
et =
^
z∈Et
vz ∈
2^
RN,
taking factors in the ﬁxed order on U. Identify VN RN ∼= R via the determinant in the standard
basis, and deﬁne linear functionals φu ∈
V2 RN∗by φu(w) = det(xu ∧w). By (i), |Xt ∪Et| =
a + 2 = N, so φt(et) = det(xt ∧et) ̸= 0 for every t.
By (ii), whenever u < t there exists
y ∈Xu ∩Et, so vy occurs twice in xu ∧et and hence φu(et) = 0.
Now suppose Pr
t=1 λtet = 0 with not all λt = 0, and let t0 = min{t : λt ̸= 0}. Applying φt0
annihilates every term with t > t0, leaving 0 = φt0
Pr
t=1 λtet
 = λt0 φt0(et0) ̸= 0, a contradiction.
Therefore e1, . . . , er are linearly independent in V2 RN, whence r ≤dim V2 RN =
N
2
 =
a+2
2
.
We now apply Lemma 2.1 class-by-class inside the equivalence classes of an arbitrary nontriv-
ial congruence σ. Here and throughout we adopt the standard convention
x
3
 = 0 for integers
x < 3.
3


Theorem 2.2 (Fibre-Resolved Skew-Bollobás Reset Bound). Let A = (Q, Σ) be a strongly
connected synchronizing automaton with n = |Q| states, and let σ ∈Cong(A) be any nontrivial
congruence with s = |Q/σ| ≥2 equivalence classes C1, . . . , Cs of sizes c1, . . . , cs ≥1 (Ps
m=1 cm =
n) and minimum class size b = min1≤m≤s cm. Deﬁne
G(c1, . . . , cs) =
s
X
m=1
" 
cm + 1
3
!
−
 
cm −b + 2
3
!#
.
(1)
Then
rt(A) ≤rt(A/σ) + (s −1) + G(c1, . . . , cs).
(2)
Proof. Since σ is a congruence and A is strongly connected and synchronizing, the quotient
automaton A/σ is strongly connected and synchronizing on s states. Let u0 be a shortest reset
word of A/σ (|u0| = rt(A/σ)); then Qu0 is contained in a single σ-class. Following u0 by a
shortest path p of length at most s −1 in A/σ to a σ-class Cm0 of minimum size b produces
a word u = u0p of length at most rt(A/σ) + s −1 such that S0 := Qu ⊆Cm0 has cardinality
1 ≤|S0| ≤b.
If b = 1, then |S0| = 1, G(c1, . . . , cs) = 0, and u already resets A. Assume b ≥2. We claim
that for any subset S ⊆Q of cardinality k = |S| ≥2 contained in a single σ-class, there exists a
word w ∈Σ∗with |Sw| < k and
|w| ≤
X
1≤m≤s
cm≥k
 
cm −k + 2
2
!
.
(3)
To prove (3), note that since A is synchronizing, there exists a word mapping S to a singleton;
let w = a1a2 · · · aℓ(ℓ≥1) be a shortest word such that |Sw| < k. For each j ∈{0, 1, . . . , ℓ−1},
put Tj := Sa1 · · · aj (with T0 = S) and let wj := aj+1 · · · aℓbe the suﬃx of length ℓ−j. By
minimality of ℓ, every Tj has size |Tj| = k, so a1 · · · aj is injective on S. Moreover, because
T0 = S lies inside a single σ-class and σ is a congruence, induction on j shows that each Tj lies
inside a unique σ-class Cm(j) (which necessarily satisﬁes cm(j) ≥|Tj| = k).
Since |Sw| < |S|, there exist distinct states p, q ∈S with pw = qw =: z. For each 0 ≤j ≤ℓ−1,
set pj := pa1 · · · aj and qj := qa1 · · · aj. Because a1 · · · aj is injective on S, Ej := {pj, qj} is
a 2-element subset of Tj ⊆Cm(j) satisfying pjwj = qjwj = z.
We observe that for every
0 ≤i < j ≤ℓ−1,
Ej ̸⊆Ti.
Indeed, if Ej ⊆Ti, then wj maps two distinct elements of Ti to z, so |Tiwj| < |Ti| = k, and
the shorter word a1 · · · aiwj of length i + (ℓ−j) < ℓwould already satisfy |Sa1 · · · aiwj| < k,
contradicting the minimality of ℓ.
Now partition {0, 1, . . . , ℓ−1} into the sets Jm := {j : Tj ⊆Cm} for 1 ≤m ≤s, so that
ℓ= Ps
m=1 |Jm|. Whenever cm < k, we have Jm = ∅. Fix any m with cm ≥k and enumerate Jm in
increasing order as j1 < j2 < · · · < jr (r = |Jm|). For each t ∈{1, . . . , r}, set Xt := Cm \Tjt (size
cm −k) and eEt := Ejt ⊆Tjt ⊆Cm (size 2). Then Xt ∩eEt = ∅for all t, and for all 1 ≤u < t ≤r
the condition Ejt ̸⊆Tju implies Xu ∩eEt = (Cm \ Tju) ∩Ejt ̸= ∅. Applying Lemma 2.1 on the
universe U = Cm with a = cm −k yields |Jm| = r ≤
cm−k+2
2
. Summing over all m with cm ≥k
establishes (3).
Finally, starting from S0 = Qu (which lies in a single σ-class and has size |S0| ≤b), we
repeatedly apply (3). Each step strictly decreases the image size while keeping the image inside
a single σ-class (since σ is a congruence), so each cardinality k ∈{2, . . . , b} occurs at most once.
Note that cm ≥b ≥k holds for every m ∈{1, . . . , s} and every k ∈{2, . . . , b}. Summing (3) over
k = 2, . . . , b and evaluating each class sum by the hockey-stick identity gives
b
X
k=2
s
X
m=1
 
cm −k + 2
2
!
=
s
X
m=1
cm
X
j=cm−b+2
 
j
2
!
=
s
X
m=1
" 
cm + 1
3
!
−
 
cm −b + 2
3
!#
= G(c1, . . . , cs).
4


Appending these words to u yields a reset word of A of length at most rt(A/σ) + (s −1) +
G(c1, . . . , cs).
Remark 2.3 (Sanity Checks at b = 1 and b = 2). When b = 1, G(c1, . . . , cs) = 0 and (2)
recovers rt(A) ≤rt(A/σ)+s−1. When b = 2,
cm+1
3
−
cm
3
 =
cm
2
, so G(c1, . . . , cs) = Pσ ≤
n
2
,
sharpening [5, Proposition 7.1(13)].
3
Exact s-Resolved Extremal Theory and the 5/96 Ceiling
For ﬁxed b ≥1 and c ≥b, deﬁne gb(c) :=
c+1
3
 −
c−b+2
3
. Since c ≥b ≥1 ensures c + 1 ≥2
and c −b + 2 ≥2, the polynomial identity
x
3
 = x(x−1)(x−2)
6
holds identically for both terms
(including at x = 2, where 2·1·0
6
= 0 =
2
3
), giving the exact closed form
6 gb(c) = (b −1)
b2 −3bc −2b + 3c2 + 3c
.
(4)
Deﬁne the continuous relaxation Φs : (0, 1/s] →R for every integer s ≥2 by
Φs(β) = 1
6

(s −1)β3 +
1 −(s −1)β
3 −(1 −sβ)3
,
MG(s) =
max
β∈(0,1/s] Φs(β).
(5)
Theorem 3.1 (Exact All-s Extremal Ceiling and Negative Finite-Size Remainder for G). Let s ≥
2 and let c = (c1, . . . , cs) be any s-part integer partition of n = Ps
m=1 cm with b = min1≤m≤s cm ≥
1. Then:
(a) Mass-transfer convexity: For all integers x, y ≥b ≥1,
gb(x + y −b) + gb(b)
 −
gb(x) + gb(y)
 = (b −1)(x −b)(y −b) ≥0.
(6)
Consequently, G(c1, . . . , cs) ≤G
bs−1, n −(s −1)b
.
(b) Exact negative ﬁnite-size remainder: Writing r = n −sb ≥0,
n3 Φs
 b
n

−G
bs−1, n −(s −1)b
 = 3r2 + 3r + sb
6
> 0.
(7)
(c) Universal all-s exact SOS maximization: For every s ≥2 and every β ∈(0, 1/s],
4s −3
6(3s −2)2 −Φs(β) =
(3s −2)β −1
2(4s −3) −s(3s −2)β

6(3s −2)2
≥0.
(8)
Hence Φs attains its unique global maximum on (0, 1/s] strictly in the interior at the rational
point β∗
G(s) =
1
3s−2 ∈(0, 1/s), with exact rational value
MG(s) =
4s −3
6(3s −2)2 ,
MG(s)
Φs(1/s) = s2(4s −3)
(3s −2)2
= 4
9 s + 7
27 + O(s−1).
(9)
(d) Strict monotonicity and global 5/96 ﬁnite-n ceiling: For every integer s ≥2,
5
96 −MG(s) = (s −2)(45s −34)
96(3s −2)2
≥0,
(10)
with equality if and only if s = 2. In particular, for every ﬁnite n and every s-part partition
of n with s ≥2 and b ≥1,
G(c1, . . . , cs) <
4s −3
6(3s −2)2 n3 ≤
5
96 n3.
(11)
5


s
Fibre ceiling
1/12
1/8
5/96
2
4
6
8
10
MF (s) (pair-sum)
MG(s) (Skew-Bollobás)
Simple r ≥3 bound (1/12)
(a) Fibre ceilings MF (s) vs. MG(s)
sβ
Φs(β)/Φs(1/s)
1.0
2.0
0
0.5
1.0
s = 4 (2.08× at sβ = 0.40)
s = 3 (1.65× at sβ = 3/7)
s = 2 (1.25× at sβ = 0.5)
(b) Universal interior peaks of Φs
Figure 1: Eliminating the 1/8 non-simple bottleneck via the Skew-Bollobás ﬁbre func-
tional G. (a) Comparison of the pair-sum ceiling MF (s) (peaking at 1/8 > 1/12 at s = 2) against
the Skew-Bollobás ceiling MG(s) =
4s−3
6(3s−2)2 , which stays strictly below the simple former-rank-
3 bound 1/12 for every s ≥2 (peaking at 5/96 ≈0.0521 at s = 2). (b) Normalized proﬁle
Φs(β)/Φs(1/s) versus sβ ∈[0, 1]: unlike ψs, the Skew-Bollobás functional attains a strictly inte-
rior rational maximum at β∗
G(s) =
1
3s−2 for every s ≥2.
Proof. For (a), expanding (4) directly gives (6) (machine-veriﬁed over Z in Lean as skew_bollobas_
mass_transfer). Starting from any s-part partition c = (c1, . . . , cs) with b = minm cm, as long as
at least two coordinates ci, cj strictly exceed b, replacing (ci, cj) by (b, ci + cj −b) preserves n, s,
and minm cm = b, increases the count of coordinates equal to b by 1, and does not decrease G(c)
by (6). After at most s −2 transfers we reach the extreme partition (bs−1, n −(s −1)b).
For (b), substituting 6 gb(b) = b(b2 −1) and 6 gb(n −(s −1)b) from (4) into 6
n3Φs(b/n) −
G(bs−1, n−(s−1)b)
 yields 3(n−sb)2+3(n−sb)+sb > 0 identically (skew_bollobas_discrete_negative_
remainder).
For (c), expanding both sides of (8) veriﬁes the algebraic identity identically for all s, β (and
in integer cleared form as skew_bollobas_all_s_sos_ceiling). For β ∈(0, 1/s] and s ≥2, we
have sβ ≤1, so the linear factor satisﬁes
(4s −3) −s(3s −2)β ≥(4s −3) −(3s −2) = s −1 ≥1 > 0.
Hence the right-hand side of (8) is nonnegative and vanishes on (0, 1/s] if and only if β =
1
3s−2.
Since 3s −2 > s for all s ≥2, β∗
G(s) =
1
3s−2 lies strictly in (0, 1/s). Note also that Φs(1/s) =
1
6s2 ,
yielding (9).
For (d), clearing denominators gives 5(3s−2)2 −16(4s−3) = 45s2 −124s+68 = (s−2)(45s−
34) ≥0 for all s ≥2, with equality only at s = 2. Combining (a), (b), (c), and (d) proves (11)
for every ﬁnite n (skew_bollobas_all_s_sos_ceiling).
4
Unconditional Finite-n Bound, Reduction Above 5/96, and
Sharpening to 1/12
Combining Theorems 2.2 and 3.1 yields an explicit ﬁnite-n bound with zero lower-order error
term for every automaton admitting a non-singleton congruence, together with an unconditional
cubic reduction to simple automata strictly above 5/96.
Theorem 4.1 (Finite-n Bound and Reduction Above 5/96). (a) Explicit ﬁnite-n bound (b ≥
2): Let A be any strongly connected synchronizing automaton with n ≥5 states admitting a
nontrivial congruence σ whose classes all have size at least 2 (bσ ≥2). Then
rt(A) <
5
96 n3.
(12)
6


(For n = 4 with bσ ≥2, the unique partition is (2, 2) and rt(A) ≤4.)
(b) Unconditional cubic reduction to simple automata: Let call = lim supn→∞max|Q|=n rt(A)/n3
over all synchronizing automata, and let csimple be the corresponding lim sup over all strongly
connected simple synchronizing automata. Then
call ≤max
csimple,
5
96
	.
(13)
Proof. For (a), let s = |Q/σ| ≥2 and b = bσ ≥2, so sb ≤n. Applying the Pin–Frankl bound
rt(A/σ) ≤s3−s
6
[2, 4] (valid for every synchronizing automaton on s ≥1 states) together with
Theorem 2.2 and Theorem 3.1(a) yields
rt(A) ≤s3 −s
6
+ (s −1) + G
bs−1, n −(s −1)b
.
We verify that the right-hand side is strictly less than
5
96n3 for all n ≥5, s ≥2, b ≥2, sb ≤n
(machine-veriﬁed over Z in Lean as non_singleton_congruence_finite_n_bound):
• Case s = 2: Here s3−s
6
+ (s −1) = 2. Combining (7) and (8) at s = 2 gives
5
96n3 −G(b, n −b) = (4b −n)2(5n −8b)
96
+ 3(n −2b)2 + 3(n −2b) + 2b
6
.
If n = 2b, then b ≥3 (as n ≥5), so the ﬁrst term is b3
12 ≥9
4 > 2. If n = 2b + 1, then b ≥2,
so the sum is at least 9·9
96 + 3+3+4
6
= 241
96 > 2. If n ≥2b + 2, the second term alone is at least
12+6+4
6
= 11
3 > 2.
• Case s = 3: Here s3−s
6
+ (s −1) = 6. For n = 6 (b = 2), 6 + G(2, 2, 2) = 9 < 45
4 = 5
96 · 63. For
n ≥7, Theorem 3.1(d) gives G < MG(3)n3 =
3
98n3, and
 5
96 −3
98
n3 =
101
4704n3 ≥101·343
4704
>
7.36 > 6.
• Case s ≥4: Since b ≥2, we have 2s ≤n and n ≥8. Hence s3
6 ≤n3
48, 5s−6
6
< 5n
12 ≤
5
768n3,
and MG(s) ≤MG(4) =
13
600 (because 13(3s −2)2 −100(4s −3) = (s −4)(117s −88) ≥0).
Summing gives
s3 + 5s −6
6
+ G <
 1
48 +
5
768 + 13
600

n3 =
941
19200 n3 <
1000
19200 n3 =
5
96 n3.
This proves (a). For n = 4 and (2, 2), 23−2
6
+ 1 + G(2, 2) = 1 + 1 + 2 = 4.
For (b), ﬁx any c′ > max{csimple, 5
96} and set ε = c′ −5
96 > 0. Choose an integer B0 ≥2
such that c′/B3
0 < ε/2. By deﬁnition of csimple, there exists n1 ≥5 such that every strongly
connected simple synchronizing automaton with n ≥n1 states satisﬁes rt(A) ≤c′n3. Choose
n∗≥n1 large enough that 7
8c′n > B0
2 + 1 for all n ≥n∗. Finally, pick C ≥1 large enough that
f(x) := c′x3 + Cx2 satisﬁes rt(A) ≤f(n) for every strongly connected synchronizing automaton
with n < n∗states (possible since rt(A) ≤(n3 −n)/6).
We claim rt(A) ≤f(n) for every strongly connected synchronizing automaton A on n states.
Suppose not, and let A be a counterexample with minimum n; then n ≥n∗≥n1, so A cannot
be simple. Let σ be any nontrivial congruence of A with s = |Q/σ| ∈{2, . . . , n −1} classes of
sizes c1, . . . , cs and b = minm cm. Since A/σ is strongly connected and synchronizing on s < n
states, minimality of n gives rt(A/σ) ≤f(s), and Theorem 2.2 yields
rt(A) ≤f(s) + (s −1) + G(c1, . . . , cs).
Consider three cases for b:
• b = 1: Then G = 0 and s ≤n −1, so f(s) + (s −1) ≤f(n −1) + n −2 < f(n) since
f(n) −f(n −1) = c′(3n2 −3n + 1) + C(2n −1) > n −2 for all n ≥2 and C ≥1.
7


• 2 ≤b < B0: Then s ≤n/2, so c′s3 ≤c′
8 n3 and Cs2 ≤C
4 n2. Moreover, G(c1, . . . , cs) ≤
(b −1) Ps
m=1
cm
2
 ≤(B0 −1)
n
2
 < B0
2 n2. Hence
f(n) −
f(s) + (s −1) + G
 > 7
8c′n3 + 3
4Cn2 −B0
2 n2 −n > 0
by our choice of n∗.
• b ≥B0: Then s ≤n/B0 ≤n/2, so c′s3 ≤
c′
B3
0 n3 < ε
2n3 and Cn2 −Cs2 ≥3
4Cn2 ≥3
4n2. By
Theorem 3.1(d), G(c1, . . . , cs) < 5
96n3. Thus
f(n) −
f(s) + (s −1) + G
 >

c′ −5
96 −ε
2

n3 + 3
4n2 −n = ε
2n3 + 3
4n2 −n > 0
for all n ≥2.
All three cases contradict rt(A) > f(n), proving rt(A) ≤c′n3 +Cn2 for every strongly connected
synchronizing automaton. Finally, every (not necessarily strongly connected) synchronizing au-
tomaton A on n states has a unique sink strongly connected component A0 on n0 ≤n states,
and iteratively mapping states outside Q0 into Q0 via paths of length at most n −1 gives
rt(A) ≤rt(A0) + n(n −1) ≤c′n3 + (C + 1)n2 (cf. [5, Lemma 7.6]). Dividing by n3 and letting
n →∞gives call ≤c′. Since c′ > max{csimple, 5
96} was arbitrary, (13) follows.
Corollary 4.2 (Unconditional Sharpening of Rodaro–Venturi Theorem D to 1/12). Let E2 be
the class of strongly connected simple synchronizing automata of former rank 2 with residual local
groups isomorphic to C2 [5, Deﬁnition 5.12]. Then
call ≤max
cE2,
1
12
	,
(14)
improving the reduction threshold max{cE2, 1
8} of [5, Theorem D / Theorem 7.7] by a factor of
1.5×.
Proof. By [5, Theorem 3.21, Theorem 5.7, and Corollary 5.11], every strongly connected simple
synchronizing automaton A on n states either has former rank r ≥3 (giving rt(A) ≤n(n−1)2
12
),
has former rank 2 with trivial residual local groups (giving rt(A) ≤(n −1)2), or belongs to E2.
Hence csimple ≤max{cE2, 1
12}. Substituting this into Theorem 4.1(b) and noting that
5
96 <
1
12
yields (14).
5
Universal Monolith Realizability for Arbitrary Partitions
Version 1 of this manuscript left open which unbalanced partitions (c1, . . . , cs) can actually occur
as monolith congruences of strongly connected synchronizing automata.
We now prove that
every partition with s ≥2 classes of size at least 2 is realizable—even by an explicit 4-letter
automaton whose congruence lattice is minimal ({∆Q, σ, ∇Q}).
Theorem 5.1 (Universal Monolith Realizability). Let s ≥2 and let 2 ≤c0 ≤c1 ≤· · · ≤cs−1
be arbitrary integers with n = Ps−1
m=0 cm.
Deﬁne the 4-letter deterministic ﬁnite automaton
A(c0, . . . , cs−1) = (Q, {α, ρ, µ, ι}) on the state set
Q =
(m, j) : 0 ≤m < s, 0 ≤j < cm
	
with equivalence partition σ = {C0, . . . , Cs−1}, Cm = {(m, j) : 0 ≤j < cm}, and transition
letters:
(m, j)α =
(m + 1) mod s, min(j, c(m+1) mod s −1)
,
(m, j)ρ =
m, (j + 1) mod cm
,
(m, j)µ =
(
(1, j)
if m = 0,
(m, j)
if m ≥1,
(m, j)ι =
(
(0, 1)
if (m, j) = (0, 0),
(m, j)
otherwise.
8


Then A(c0, . . . , cs−1) is strongly connected, synchronizing (with explicit reset word of length (s −
1)2 + (s −1) + (c0 −1)2), and has exact congruence lattice
Cong
A(c0, . . . , cs−1)
 = {∆Q, σ, ∇Q}.
In particular, σ is the unique nontrivial congruence (monolith) of A(c0, . . . , cs−1).
Proof. Since c0 ≤c1 and c0 ≥2, the letters µ and ι are well-deﬁned. Every letter maps each block
Cm into a single block (α : Cm →C(m+1) mod s, ρ, ι : Cm →Cm, µ : C0 →C1 and Cm →Cm for
m ≥1), so σ ∈Cong(A).
Strong connectivity.
From any (m, j) ∈Cm, applying α(m′−m) mod s reaches some state
(m′, j′) ∈Cm′, and subsequent powers of ρ traverse all of Cm′.
Synchronization. On the quotient A/σ, α acts as the s-cycle 0 7→1 7→· · · 7→s −1 7→0
and µ merges 0 7→1 while ﬁxing 1, . . . , s −1. Thus A/σ contains the Černý automaton Cs, so
wquot = (µαs−1)s−2µ (length (s−1)2) maps Q into C1, and wquotαs−1 maps Q into C0. Restricted
to C0, ρ acts as the c0-cycle and ι merges (0, 0) 7→(0, 1) while ﬁxing all other states of C0, forming
Cc0. Applying wﬁb = (ιρc0−1)c0−2ι (length (c0 −1)2) collapses C0 to {(0, 1)}. Thus wquotαs−1wﬁb
resets A in length (s −1)2 + (s −1) + (c0 −1)2.
Exact congruence lattice. Let θ ∈Cong(A) satisfy θ ̸= ∆Q, and pick distinct states u =
(m1, j1) ̸= v = (m2, j2) with u ≡θ v.
(1) Existence of a distinct θ-pair in C0: If m1 = m2 = m, applying ρcm−j1 yields (m, 0) ≡θ (m, j′)
with 1 ≤j′ ≤cm −1. If m = 0 we are done. If m ≥1, applying αs−1−m preserves oﬀsets
(because cm ≤cm+1 ≤· · · ≤cs−1), giving (s −1, 0) ≡θ (s −1, j′); one further application of
α yields (0, 0) ≡θ (0, min(j′, c0 −1)) with min(j′, c0 −1) ≥1, two distinct states in C0. If
instead m1 ̸= m2, applying α(s−m1) mod s gives (0, a) ≡θ (m′, b′) with m′ ̸= 0, and applying
ρc0−a gives (0, 0) ≡θ (m′, b′′) with m′ ̸= 0. Applying ι maps (0, 0) 7→(0, 1) while ﬁxing
(m′, b′′), so (0, 1) ≡θ (m′, b′′), and transitivity yields (0, 0) ≡θ (0, 1) in C0.
(2) Collapse of C0 and all blocks (σ ⊆θ): Given (0, a) ≡θ (0, b′) with 0 ≤a < b′ < c0, applying
ρc0−a yields (0, 0) ≡θ (0, d) with 1 ≤d ≤c0 −1. Applying ι gives (0, 1) ≡θ (0, d), hence
(0, 0) ≡θ (0, 1) by transitivity. Repeated application of ρ collapses all of C0 into one θ-class.
For each m ∈{1, . . . , s −1}, since c0 ≤c1 ≤· · · ≤cm, applying αm to (0, 0) ≡θ (0, 1) yields
(m, 0) ≡θ (m, 1), and powers of ρ collapse all of Cm. Therefore σ ⊆θ.
(3) Simplicity of A/σ (θ = σ or θ = ∇Q): If θ ̸= σ, then θ induces a nontrivial congruence ¯θ on
A/σ, so m1 ≡¯θ m2 for some m1 ̸= m2. Applying α(s−m1) mod s gives 0 ≡¯θ m′ (1 ≤m′ ≤s−1);
applying µ sends 0 7→1 and ﬁxes m′, giving 0 ≡¯θ 1; powers of α then yield ¯θ = ∇Q/σ, hence
θ = ∇Q.
We computationally audited 18 concrete instances of A(c0, . . . , cs−1) across s = 2, . . . , 8—
including the near-optimal Φs partitions (2, 6), (3, 9), (4, 8), (2, 2, 5), (23, 6), (24, 8), (25, 8) and the
extreme F-overtaking witnesses (45, 22) (n = 42), (36, 17) (n = 35), and (27, 10) (n = 24)—
conﬁrming strong connectivity, synchronization, exact congruence lattice {∆Q, σ, ∇Q}, and exact
subset-BFS reset thresholds for all n ≤12 in verify_cerny_v2.py.
6
Comparison with the Pair-Sum Budget F and Discrete Non-
Overtaking
It is illuminating to contrast the Skew-Bollobás functional G(c1, . . . , cs) against the weaker pair-
sum functional F(c1, . . . , cs) = (b −1) Ps
m=1
cm
2
 and its continuous relaxation ψs(β) = β
2
(s −
1)β2 + (1 −(s −1)β)2 studied in v1. Whereas G attains a strictly interior rational maximum
MG(s) =
4s−3
6(3s−2)2 at β∗
G(s) =
1
3s−2 for every s ≥2, the pair-sum functional F exhibits a balanced-
to-interior transition at s = 5 and strictly quadratic-irrational maxima for all s ≥6. Moreover,
9


we close the rigor gap noted in v1 by proving discrete non-overtaking on uniform grids n = sk
for every s ∈{2, 3, 4, 5}.
Theorem 6.1 (Complete Classiﬁcation of F(c) = (b −1)Pσ and Discrete Non-Overtaking). Let
s ≥2, MF (s) = maxβ∈(0,1/s] ψs(β), and nmult
0,F (s) be the smallest multiple n = sk ∈sZ (k ≥2)
at which an unbalanced s-part partition with b ≥2 strictly overtakes the uniform partition (ks)
under F (or ∞if none exists). Then:
(a) Continuous classiﬁcation: For s ∈{2, 3, 4}, exact SOS factorizations prove MF (s) =
1
2s2
uniquely at β = 1/s. At s = 5,
1
50 −ψ5(β) = 1
50(1 −5β)(1 −10β)2 ≥0 gives an exact double
maximizer ψ5(1/10) = ψ5(1/5) = 1/50. For every s ≥6, the unique interior maximizer
β∗
F (s) = 2(s−1)−√
(s−1)(s−4)
3s(s−1)
∈(0, 1/s) yields
MF (s) = (s −1)(s + 8) + (s −4)
p
(s −1)(s −4)
27 s2(s −1)
<
1
6(s −1),
MF (s)
1/(2s2) =
4
27 s + 5
27 + 1
4s + O(s−2).
(b) Irrationality for all s ≥6: Writing Ds = (s −1)(s −4), the consecutive-square sandwich
(s −3)2 < Ds < (s −2)2 implies Dsq2 ̸= p2 for all p, q ∈N>0 (proved constructively
via Dedekind’s descent without prime factorization). Hence MF (s) ∈Q if and only if s ∈
{2, 3, 4, 5}, and for every s ≥6 both β∗
F (s) and MF (s) lie in Q(√Ds) \ Q.
(c) Exact discrete non-overtaking for s ∈{2, 3, 4, 5}: For every k ≥2 and every 2 ≤b < k,
4 · 2
F(k2) −F(b, 2k −b)
 = 2(k −b)
(2b −k −1)2 + (3k + 1)(k −1)
 > 0,
2 · 2
F(k3) −F(b2, 3k −2b)
 = 3(k −b)
(2b −k −1)2 + (k + 1)(k −1)
 > 0,
4 · 2
F(k4) −F(b3, 4k −3b)
 = 4(k −b)
3(2b −k −1)2 + (k + 3)(k −1)
 > 0,
2
F(k5) −F(b4, 5k −4b)
 = 5(k −b)
(2b −k −1)2 + (k −1)
 > 0.
Combined with mass-transfer convexity for F, this proves nmult
0,F (s) = ∞for all s ∈{2, 3, 4, 5}
(even at the critical index s = 5, where ﬁnite-size terms break the continuous double-peak tie
strictly in favor of the balanced partition!).
(d) Discrete uniform-grid thresholds for s ≥6: At n = 3s, F(2s−1, s+2)−F(3s) = s(s−7)
2
,
giving an exact discrete tie at s = 7 (F(26, 9) = F(37) = 42) and exact ﬁrst uniform-grid
overtaking thresholds nmult
0,F (6) = 42, nmult
0,F (7) = 35, and nmult
0,F (s) = 3s for all s ≥8.
Proof. Parts (a), (b), and (d) follow by the SOS identities, Euclidean division of 2ψs(β) by
qs(β) = 2ψ′
s(β), consecutive-square sandwich (s −3)2 < Ds < (s −2)2, and Dedekind de-
scent Ds(p −aq)2 −(Dsq −ap)2 = (Ds −a2)(p2 −Dsq2) (all integer cores veriﬁed in Lean as
pair_sum_convexity_and_s2_to_s5_sos, discriminant_sandwich_and_irrationality_s_ge_6, and
discrete_uniform_grid_transitions). In particular, for (d), mass-transfer convexity restricts the
discrete maximum at n = sk to extreme partitions (bs−1, sk −(s−1)b) with 2 ≤b ≤k: for s = 6,
direct integer evaluation conﬁrms F(b5, 6k−5b) ≤F(k6) for every k ∈{2, 3, 4, 5, 6} and 2 ≤b ≤k,
while F(45, 22) = 783 > 756 = F(76) at n = 42; for s = 7, F(26, 9) = 42 = F(37) at n = 21
and F(b6, 28 −6b) ≤F(47) for b ∈{2, 3} at n = 28, while F(36, 17) = 308 > 280 = F(57) at
n = 35 (every case machine-checked in discrete_uniform_grid_transitions). For (c), direct poly-
nomial expansion veriﬁes all four SOS identities over Z (machine-veriﬁed as pair_sum_discrete_
non_overtaking_s2_to_s5); since k−b ≥1 and k−1 ≥1, every right-hand side is strictly positive,
and mass-transfer convexity F(c) ≤F(bs−1, sk −(s−1)b) completes the proof that F(c) < F(ks)
for every unbalanced s-part partition of sk when s ∈{2, 3, 4, 5}.
10


Table 1: Side-by-side exact s-resolved comparison of the Skew-Bollobás functional
G and the pair-sum functional F (s = 2, . . . , 10). Numerical columns report exact pure-Q
truncations; quadratic ﬁelds use squarefree-reduced radicands.
s
MG(s)
MG (dec.)
β∗
G
nmult
0,G
MF (s) (dec.)
MF ﬁeld
nmult
0,F
Gain MF /MG
2
5/96
0.05208333
1/4
10
0.12500000
Q
∞
2.400×
3
3/98
0.03061224
1/7
12
0.05555555
Q
∞
1.815×
4
13/600
0.02166666
1/10
12
0.03125000
Q
∞
1.442×
5
17/1014
0.01676528
1/13
15
0.02000000
Q
∞
1.193×
6
7/512
0.01367187
1/16
18
0.01570464
Q(
√
10) \ Q
42
1.149×
7
25/2166
0.01154201
1/19
21
0.01294128
Q(
√
2) \ Q
35
1.121×
8
29/2904
0.00998622
1/22
24
0.01100909
Q(
√
7) \ Q
24
1.102×
9
11/1250
0.00880000
1/25
27
0.00958063
Q(
√
10) \ Q
27
1.089×
10
37/4704
0.00786564
1/28
30
0.00848110
Q(
√
6) \ Q
30
1.078×
7
Formal Veriﬁcation and Reproducibility Manifest
We separate veriﬁcation coverage explicitly into three layers with exact 1:1 alignment between
manuscript claims and artifacts:
1. Standalone Lean 4.36.0 (lean/CernyFibreSkewBollobas.lean): 8 public theorems (every
public theorem in the ﬁle is audited via #print axioms, compiled with lean -DwarningAsError=true
-j 1, 0 sorry, 0 warnings, no Classical.choice). These machine-verify: Theorem 3.1(a,b,c,d)
(mass-transfer convexity of G, exact negative discrete remainder, all-s SOS factorization of Φs,
and strict 5/96 ﬁnite-n ceiling), the complete case-split inequality of Theorem 4.1(a) for all
n ≥5, s ≥2, b ≥2, the pair-sum SOS bounds and s ≥6 overtaking of Theorem 6.1(a), the ex-
act discrete non-overtaking SOS proofs of Theorem 6.1(c) for s ∈{2, 3, 4, 5}, the consecutive-
square sandwich and Dedekind descent of Theorem 6.1(b), and the discrete n = 3s identity
and ﬁnite thresholds of Theorem 6.1(d).
2. Pure-Q Python (src/verify_cerny_v2.py and tests/test_cerny_v2.py): passes a strict
zero-ﬂoat AST audit (0 ﬂoat literals, 0 ﬂoat/non-constant power calls, 0 non-allowlisted
imports) and 4/4 tests under pytest -W error. It checks all SOS factorizations on dense
rational grids, exhaustive integer-partition enumeration for both G and F across all n ≤30
and all s ∈{2, . . . , 7}, the ﬁnite-n non-singleton congruence bound across n = 5, . . . , 120, all
18 concrete monolith-realizability automata of Theorem 5.1 across s = 2, . . . , 8 (including
exact subset-BFS reset thresholds for n ≤12), discrete non-overtaking for s = 2, . . . , 5
up to k = 60, squarefree-reduced quadratic ﬁelds for MF (s), and asymptotic brackets at
s ∈{100, 1000, 10000}.
3. Analytic prose proofs: Lemma 2.1 (exterior-algebra proof of Frankl’s skew-Bollobás the-
orem), Theorem 2.2 (trajectory partitioning and hockey-stick summation), ﬁnite-step it-
eration of mass-transfer convexity, the minimum-state counterexample induction of Theo-
rem 4.1(b) and Corollary 4.2, the general all-(c0, . . . , cs−1) proof of Theorem 5.1, and the
calculus/asymptotic steps of Theorem 6.1(a).
Table 2 pins the exact byte sizes and SHA-256 digests of all archived veriﬁcation artifacts, pub-
licly released at https://github.com/arr-research/arr-research.github.io/releases/tag/
ARR-2026-2FYK1PVW069KKRQF-v2.
References
[1] Ján Černý. Poznámka k homogénnym experimentom s konečnými automatmi. Matematicko-
fyzikálny časopis, 14(3):208–216, 1964.
11


Table 2: Pinned artifact veriﬁcation manifest (v2).
Every artifact is archived in the
immutable AIRR v2 release bundle (ARR-2026-2FYK1PVW069KKRQF-v2).
Artifact Path
Bytes
SHA-256 Preﬁx (16 hex)
lean/CernyFibreSkewBollobas.lean
44 282
b4f2a52cccf140f9
lean/lean-toolchain
25
582a63f8f9c51280
src/verify_cerny_v2.py
26 206
54ff6decdccd5a64
tests/test_cerny_v2.py
1 843
d6f46ee0e8ab3590
data/verification_report.json
14 259
9d2f479b55a858ae
data/lean_axioms_audit.txt
1 025
4b33502d66176202
[2] Peter Frankl. An extremal problem for two families of sets. European Journal of Combina-
torics, 3(2):125–127, 1982.
[3] László Lovász. Flats in matroids and geometric graphs. Combinatorial Surveys (Proceedings
of the Sixth British Combinatorial Conference), pages 45–86, 1977.
[4] Jean-Éric Pin. On two combinatorial problems arising from automata theory. Annals of
Discrete Mathematics, 17:535–548, 1983.
[5] Emanuele Rodaro and Riccardo Venturi. On the structure of possible minimal counterexam-
ples to the Černý conjecture. arXiv:2612.02285 [math.CO], 2026.
[6] Yaroslav Shitov. An improvement to a recent upper bound for synchronizing words of ﬁnite
automata. Journal of Automata, Languages and Combinatorics, 24(2–4):367–373, 2019.
[7] Marek Szykuła. Improving the upper bound on the length of the shortest reset word. 35th
Symposium on Theoretical Aspects of Computer Science (STACS 2018), 96:56:1–56:13, 2018.
[8] Mikhail V. Volkov.
Synchronization of ﬁnite automata.
Russian Mathematical Surveys,
77(5):819–891, 2022.
12
