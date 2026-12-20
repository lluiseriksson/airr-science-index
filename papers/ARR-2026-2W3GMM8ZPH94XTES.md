# Sharp Balanced-Weight Hall Thresholds, Constructive Lean 4 Graph Certificates, and Exact-Rational Auditing for Five-Agent Contiguous Envy-Free Cake Cutting

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2W3GMM8ZPH94XTES/](https://airr.science/papers/ARR-2026-2W3GMM8ZPH94XTES/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2W3GMM8ZPH94XTES/ARR-2026-2W3GMM8ZPH94XTES-v2.pdf](https://airr.science/papers/ARR-2026-2W3GMM8ZPH94XTES/ARR-2026-2W3GMM8ZPH94XTES-v2.pdf)
- **AIRR Identifier:** `ARR-2026-2W3GMM8ZPH94XTES` (`v2`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** envy-free cake cutting, fair division, five agents, Hall's marriage theorem, contiguous allocation, Lean 4 formal verification, exact rational certificates
- **AIRR-RATING-1.4 Screening:** 5.67/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262w3gmm8zph94xtes.v2](https://n2t.net/ark:/77985/a1arr20262w3gmm8zph94xtes.v2)

## How to Cite

> Lluis Eriksson (2026). Sharp Balanced-Weight Hall Thresholds, Constructive Lean 4 Graph Certificates, and Exact-Rational Auditing for Five-Agent Contiguous Envy-Free Cake Cutting. AIRR.SCIENCE, ARR-2026-2W3GMM8ZPH94XTES (v2). https://airr.science/papers/ARR-2026-2W3GMM8ZPH94XTES/

```bibtex
@article{arr_2026_2w3gmm8zph94xtes,
  author  = {Lluis Eriksson},
  title   = {{Sharp Balanced-Weight Hall Thresholds, Constructive Lean 4 Graph Certificates, and Exact-Rational Auditing for Five-Agent Contiguous Envy-Free Cake Cutting}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2W3GMM8ZPH94XTES (v2)},
  url     = {https://airr.science/papers/ARR-2026-2W3GMM8ZPH94XTES/},
}
```

## Abstract

Upgrades ARR-2026-2W3GMM8ZPH94XTES v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/AuditAxioms.lean, 50/50 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_cake_exact.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-2W3GMM8ZPH94XTES v2 · arr:version:d438248f-15b3-4095-aa4f-5a762a9aaba3

Sharp Balanced-Weight Hall Thresholds, Constructive
Lean 4 Graph Certificates, and Exact-Rational Auditing
for Five-Agent Contiguous Envy-Free Cake Cutting
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

11 December 2026

Abstract
Filos-Ratsikas, Hollender, Latifian, and Tyrovolas [4] recently resolved five-agent contiguous ε-envy-free cake cutting in O(log3 (1/ε)) value queries by combining a four-piece anchor
decomposition on [0, 1], δ-robust Hall matchings on the bipartite favourite graph Gδ ⊆ [5] × [4],
balanced-weight Hall certificates with off-edge weight bound η = 2−5 = 1/32, spanning-tree
bisection, and a γ-strongly-hungry reduction. We advance the combinatorial, formal-verification,
and exact-auditing foundations of this framework in four directions. First, for arbitrary bipartite
graphs G ⊆ [n] × [m] (n ≥ m ≥ 1, m + d ≤ n) and nonnegative balanced weight matrices
W ∈ Qn×m
(row sums 1, column sums n/m) with off-edge bound Wij ≤ η for all (i, j) ∈
/ G,
≥0
we establish the exact sharp threshold η ∗ (n, m, d) = min1≤p≤m (n−m)p+m(1−d)
mp(n+1−p−d) guaranteeing the
d-redundant Hall condition |NG (S)| ≥ |S| + d for all nonempty S ⊆ [m] (Theorem 2.1). We prove
universal sharpness for all n > m ≥ 1, d ∈ {0, 1}, and every subset size p ∈ {1, . . . , m} via an explicit four-block rational matrix, together with a fault-tolerance dichotomy showing d-redundancy
fails even at η = 0 whenever d ≥ n/m (in particular d = 2 on Kn,n−1 for all n ≥ 3). On K5,4 , this
∗
yields exact sharp thresholds ηrob
(5) = 1/16 for departing-agent robust Hall (d = 1, relaxing 1/32
∗
by a strict factor of 2×) and ηHall
(5) = 3/16 for standard Hall (d = 0, relaxing 1/32 by a strict
factor of 6×), alongside an explicit uniform-matrix Wij = 1/4 Hall-failure counterexample proving
that balance alone without off-edge binding to Gδ is unsound. Second, on Kn,n−1
we derive the
√
exact discrete forward difference, closed-form minimizer p∗ (n) = ⌈(−(2n−1)+ 8n2 − 8n + 1)/2⌉,
2
exact negative Pell tie equation (2p + 2n − 1)2 − 2(2n − 1)
double minimizers iff
√ =2 −12 (producing
∗
n ∈ {3, 15, 85, 493, . . . }), asymptotic law ηHall (n) = (1+ 2) /n +O(n−3 ), and exact logistic softmax bound Wij ≤ (eβδ + 1)−1 , cutting the required softmax scale βδ at n = 5 by 21.1%–21.9% for
robust Hall (ln 15 vs. ln 31 / ln 32) and 57.3%–57.7% for standard Hall (ln(13/3)) (Theorem 2.2).
Third, we build a standalone, zero-import Lean 4.36.0 library (lean/EnvyFreeFiveAgents.lean,
3,125 lines, 50 audited theorems, 0 sorry, 0 Classical.choice, 0 Lean.ofReduceBool, 0
warnings under -DwarningAsError=true) that formalizes all combinatorial theorems above,
gives a constructive Halmos–Vaughan proof of Hall’s Marriage Theorem for arbitrary (n, m),
certifies Lemma 3.5 bipartite connectivity and rooted spanning-tree connectivity/acyclicity,
defines normalized piecewise-constant cake valuations (vi ([0, 1]) = 1) with ε-proportionality
5vi (Ai ) + 4ε ≥ 1, γ-hungry (δ + 2γ) transfer, Lemmas 4.2 and 4.4, and replays four concrete
benchmark certificates directly inside the Lean kernel via sound Boolean checkers. Fourth, we
specify ENVY-FREE-5-CERT-2.0 and a pure integer/rational Python verifier (AST_AUDIT = (0,
0, 0)) covering all five audit modes on five strictly unit-normalized benchmarks (24 canonical
certificates replayed in 0.141–8.061 ms, including live relaxed balanced-weight certificates at
η ∈ {3/64, 1/20, 1/8} and nonzero-δ transfers; 78 pytest checks rejecting 73 adversarial forgery
and AST attacks). Continuous black-box IVT root existence and query-model termination remain
explicitly outside our formal scope.

1


1

Introduction

Fairly dividing a heterogeneous cake [0, 1] among n agents into contiguous intervals so that no
agent prefers another agent’s piece by more than ε ≥ 0 is a foundational problem of mathematical
economics and theoretical computer science [8, 2, 10]. While exact contiguous envy-free divisions
exist for all n by topological fixed-point arguments [8, 10], Stromquist [9] proved that no finite
query protocol can compute an exact contiguous envy-free division for n ≥ 3 (even though bounded
discrete protocols exist when pieces may be disconnected [1]). In the Robertson–Webb query model
for contiguous ε-envy-free allocations, Hollender and Rubinstein [7] obtained an O(log(1/ε)) protocol
for n = 4 agents, leaving n = 5 as a prominent open barrier.
Filos-Ratsikas, Hollender, Latifian, and Tyrovolas [4] resolved five-agent contiguous ε-envy-free
cake cutting in O(log3 (1/ε)) value queries. Their protocol constructs a four-piece anchor configuration
(m; ℓ1 , ℓ2 , ℓ3 , ℓ4 ) on [0, 1] defining four anchor intervals
P1 = [0, ℓ1 ],

P2 = [m − ℓ2 , m],

P3 = [m, m + ℓ3 ],

P4 = [1 − ℓ4 , 1],

leaving a left gap GL = [ℓ1 , m − ℓ2 ] and a right gap GR = [m + ℓ3 , 1 − ℓ4 ] (at least one of which is
closed to zero length). Agents’ near-favourite anchor pieces define the bipartite δ-favourite graph
Gδ ⊆ [5] × [4]:
(i, j) ∈ Gδ ⇐⇒ vi (Pj ) + δ ≥ max vi (Pk ).
k∈[4]

A crucial combinatorial ingredient in [4] (Lemmas 3.5, 3.7, and 3.9) is that if one constructs a
P
nonnegative balanced weight matrix W ∈ [0, 1]5×4 with row sums 3j=0 Wij = 1, column sums
P4
−5 = 1/32 for every (i, j) ∈
/ Gδ , then Gδ
i=0 Wij = 5/4, and off-favourite upper bound Wij ≤ 2
satisfies the departing-agent robust Hall condition |NGδ (S)| ≥ |S| + 1 for every nonempty S ⊆ [4].
This guarantees both that every single-agent removal Gδ \ {idep } admits a perfect matching onto the
four anchor pieces (leaving idep to take the remaining active gap) and that Gδ is connected, enabling
a spanning-tree bisection to close the gap advantage and reach a complete contiguous ε-envy-free
allocation (Lemmas 4.2 and 4.4), while a γ-strongly-hungry reduction vi′ = (1 − γ)vi + γ Leb removes
strict positivity assumptions on vi .
Questions and contributions. Converting this combinatorial engine into a sharp mathematical
theory and a trustworthy machine-checked auditing architecture raises four concrete questions:
(1) Sharp Balanced-Weight Hall Thresholds: Is the off-edge threshold η = 1/32 in [4] tight, or what
is the exact sharp threshold η ∗ (n, m, d) for general bipartite G ⊆ [n] × [m] and d-redundant
Hall conditions |NG (S)| ≥ |S| + d? Which d admit positive thresholds, and what happens
asymptotically as n → ∞?
(2) Constructive Machine-Checked Graph & Valuation Theory: Can the entire combinatorial chain—
balanced weights =⇒ d-redundant Hall =⇒ constructive Hall matchings =⇒ bipartite
connectivity and rooted spanning-tree acyclicity—together with normalized piecewise-constant
cake valuations, ε-proportionality, γ-hungry transfer, and Lemmas 4.2/4.4 be formalized in
standalone zero-import Lean 4 with zero Classical.choice, and directly connected to concrete
benchmark certificates?
(3) Sound Zero-Float Auditing: How must an exact-rational certificate format bind balanced weight
matrices W to the favourite graph Gδ of a strictly unit-normalized valuation (vi ([0, 1]) = 1),
test genuine nonzero-δ transfers, and reject structural forgeries (such as the uniform matrix
Wij = 1/4 on Hall-violating graphs or cyclic spanning-tree claims)?
(4) Transparent Trust Boundary: Which statements are proved unconditionally inside the Lean 4
kernel, which are independently replayed by a zero-float Python verifier, and which continuous
analytical steps of [4] lie outside our formal scope?
Sections 2–5 answer all four questions completely:
2


• Exact Sharp Thresholds & Universal Sharpness (Section 2, Theorem 2.1): We prove
that η < η ∗ (n, m, d) := min1≤p≤m (n−m)p+m(1−d)
mp(n+1−p−d) is sufficient for |NG (S)| ≥ |S| + d whenever
m + d ≤ n, universally sharp for all n > m ≥ 1, d ∈ {0, 1}, and every p ∈ {1, . . . , m}, and
∗ (5) = 1/16
impossible even at η = 0 for d ≥ n/m (e.g. d = 2 on Kn,n−1 , n ≥ 3). On K5,4 , ηrob
∗
(2× sharper than 1/32) and ηHall (5) = 3/16 (6× sharper than 1/32).
• Minimizer Law, Negative Pell Ties, and Softmax Savings (Section 2, Theorem 2.2):
On Kn,n−1 (d = 0), we prove that ties fn (p + 1) = fn (p) are governed identically by the
2
2
negative Pell equation
√ 2 2(2p + 2n−3− 1) − 2(2n − 1) = −1, yield the exact asymptotic constant
∗
ηHall (n) = (1 + 2) /n + O(n ), and reduce required logistic softmax scale βδ at n = 5 by
21.1%–21.9% (robust Hall) or 57.3%–57.7% (standard Hall).
• Standalone Lean 4.36.0 Library (Section 3): Zero-import lean/EnvyFreeFiveAgents.lean
(3,125 lines, 50 audited theorems, 0 sorry, 0 Classical.choice, 0 Lean.ofReduceBool, 0
warnings with -DwarningAsError=true) proves all theorems above, gives a constructive Halmos–
Vaughan Hall’s Marriage Theorem for arbitrary (n, m), certifies spanning-tree connectivity and
acyclicity, formalizes normalized cake valuations and ε-proportionality 5vi (Ai ) + 4ε ≥ 1, and
replays four benchmark certificates directly in the Lean kernel.
• Zero-Float Verifier & Benchmark Atlas (Section 4): src/verify_cake_exact.py
(AST_AUDIT = (0, 0, 0)) audits 24 canonical ENVY-FREE-5-CERT-2.0 certificates across five
strictly unit-normalized benchmarks (including a 20-band stress benchmark, live relaxed Mode 4
witnesses at η ∈ {3/64, 1/20, 1/8}, and three nonzero-δ, nonzero-final-envy Mode 3 transfers) in
0.141–8.061 ms, with 78 pytest tests rejecting 73 adversarial forgery and AST attacks.
Remark 1.1 (Revision Provenance and Companion Record Disclosure). This v2 release supersedes
ARR-2026-2W3GMM8ZPH94XTES v1 by replacing its arithmetic-only Lean checks with real graph,
matching, spanning-tree, and normalized-valuation proofs; deriving the sharp combinatorial threshold
and Pell-tie theorems (Theorems 2.1–2.2); binding Mode 4 strictly to Gδ with off-edge verification;
normalizing every benchmark to vi ([0, 1]) = 1; correcting ε-proportionality to 5vi (Ai ) + 4ε ≥ 1;
adding nonzero-δ Mode 3 transfers and a 20-band stress benchmark; removing an earlier overclaimed
query-complexity separation; and printing all formal Lean signatures and numeric benchmark tables
verbatim in Appendices A and B. As disclosed in metadata.json, this record is cross-linked as
a companion to ARR-2026-1MTAKEP0F086AS8D, an independent track targeting the same source
preprint [4].

2

Sharp Off-Edge Weight Thresholds for Balanced Hall Certificates

We write [k] := {0, 1, . . . , k − 1}. A bipartite graph on n agents (rows) and m pieces (columns) is a
subset G ⊆ [n] × [m]. For any piece subset S ⊆ [m], its open neighbourhood is NG (S) := {i ∈ [n] :
∃j ∈ S, (i, j) ∈ G}.
Definition 2.1 (d-Redundant Hall Condition and Balanced Weight Matrix). Let n ≥ m ≥ 1 and
d ∈ N.
(a) G ⊆ [n] × [m] satisfies the d-redundant Hall condition if |NG (S)| ≥ |S| + d for every nonempty
subset S ⊆ [m]. The case d = 0 is the standard Hall condition [5]; the case d = 1 is the
departing-agent robust Hall condition, equivalent to Hall’s condition holding after removing any
single agent idep ∈ [n].
(b) A matrix W ∈ Qn×m
≥0 is (n, m)-balanced if
for every j ∈ [m].

j∈[m] Wij = 1 for every i ∈ [n] and

P

P

i∈[n] Wij = n/m

(c) Given η ∈ Q≥0 , W satisfies the η off-edge bound for G if Wij ≤ η for all (i, j) ∈
/ G.

3


For integers n, m, d, p with 1 ≤ p ≤ m and p + d ≤ n, define the rational threshold function
fn,m,d (p) :=

(n − m)p + m(1 − d)
,
m p (n + 1 − p − d)

η ∗ (n, m, d) :=

min fn,m,d (p).

1≤p≤m

(1)

Note that the denominator mp(n + 1 − p − d) is strictly positive whenever 1 ≤ p ≤ m and m + d ≤ n.
Theorem 2.1 (Sharp Off-Edge Threshold, Universal Sharpness, and Fault-Tolerance Dichotomy).
Let n ≥ m ≥ 1 and d ∈ N satisfy m + d ≤ n.
(i) Sufficiency. If W ∈ Qn×m
is (n, m)-balanced and satisfies the η off-edge bound for G ⊆ [n]×[m]
≥0
with η < η ∗ (n, m, d), then G satisfies the d-redundant Hall condition |NG (S)| ≥ |S| + d for every
nonempty S ⊆ [m].
(ii) Universal Sharpness (d ∈ {0, 1}). For every n > m ≥ 1, every d ∈ {0, 1}, and every
p ∈ {1, . . . , m}, there exist an explicit bipartite graph G∗ ⊆ [n] × [m] and an explicit nonnegative
(n, m)-balanced matrix W ∗ ∈ Qn×m
satisfying the off-edge bound with η = fn,m,d (p) such that
≥0
S = [p] violates the d-redundant Hall condition with |NG∗ (S)| = p + d − 1. In particular, strict
inequality η < η ∗ (n, m, d) cannot be relaxed to η ≤ η ∗ (n, m, d) for any (n, m) with n > m ≥ 1
and d ∈ {0, 1}.
(iii) Fault-Tolerance Dichotomy. A strictly positive threshold η ∗ (n, m, d) > 0 exists if and only
if d < n/m (equivalently (n − m) + m(1 − d) > 0, since the numerator (n − m)p + m(1 − d)
is nondecreasing in p ≥ 1 and minimized at p = 1). In particular, on Kn,n−1 with n ≥ 3,
although d = 2 already exceeds the global cardinality bound m + d ≤ n on S = [m], the failure is
non-trivial already for single pieces (|S| = 1) even at zero off-edge weight (η = 0): an explicit
G(2) ⊆ [n] × [n − 1] and balanced W (2) supported strictly on G(2) achieve |NG(2) ({0})| = 2 < 1 + 2.
Proof. Part (i). Suppose for contradiction that some nonempty S ⊆ [m] with |S| = p ∈ {1, . . . , m}
P
P
violates d-redundant Hall, so r := |NG (S)| ≤ p + d − 1. Double-counting i∈[n] j∈S Wij by columns
n
p. Splitting the row sum over i ∈ NG (S) and i ∈
/ NG (S) yields
gives m
X X
X X
X
X
X X
n
p=
Wij +
Wij ≤
Wij +
η = r + (n − r) p η,
m
i∈N (S) j∈S
i∈N
/
(S) j∈S
i∈N (S) j∈[m]
i∈N
/
(S) j∈S
G

G

G

G

because W ≥ 0 implies j∈S Wij ≤ j∈[m] Wij = 1, and every (i, j) with i ∈
/ NG (S) and j ∈ S is a
non-edge of G, hence satisfies Wij ≤ η. Moreover, pfn,m,d (p) ≤ 1 unconditionally:
P

P

m(n + 1 − p − d) − (n − m)p + m(1 − d) = m(n − p) − (n − m)p = n(m − p) ≥ 0,


with equality if and only if p = m. Therefore η < fn,m,d (p) implies pη < 1, so 1 − pη > 0.
Consequently r ≤ p + d − 1 implies
n
p ≤ r(1 − pη) + npη ≤ (p + d − 1)(1 − pη) + npη = (p + d − 1) + (n + 1 − p − d) p η.
m
Rearranging gives
(n + 1 − p − d) p η ≥

n
(n − m)p + m(1 − d)
p − (p + d − 1) =
,
m
m

and dividing by p(n + 1 − p − d) > 0 yields η ≥ fn,m,d (p) ≥ η ∗ (n, m, d), contradicting η < η ∗ (n, m, d).
Part (ii). Fix n > m ≥ 1, d ∈ {0, 1}, and p ∈ {1, . . . , m}. Set r := p + d − 1 ∈ {0, . . . , m}
(so r < n because m < n), and define G∗ := {(i, j) ∈ [n] × [m] : i < r or j ≥ p}. Then S = [p]
has NG∗ (S) = [r], so |NG∗ (S)| = r = p + d − 1 < |S| + d, violating d-redundant Hall. Define the
four-block matrix W ∗ ∈ Qn×m by:
n−m+1−d
1
• If p = m: set Wij∗ = 1/m for i < r and Wij∗ = 1/m for i ≥ r (note fn,m,d (m) = m(n+1−m−d)
=m
for all d). Every row sums to 1, every column sums to n/m, and every non-edge (i, j) (i ≥ r)
has Wij∗ = 1/m = fn,m,d (m).

4


• If p < m: set

Wij∗ :=


1


,


p





0,

i < r, j < p,
i < r, j ≥ p,


fn,m,d (p),






1 − p fn,m,d (p)


=


m−p

i ≥ r, j < p,
n
,
m(n − r)

i ≥ r, j ≥ p.

Let us verify all constraints in the case p < m. First, since r = p + d − 1 ≥ 0 and n > m > p, we
have n − r = n + 1 − p − d ≥ 2 and fn,m,d (p) = (n−m)p+m(1−d)
> 0 (as n − m ≥ 1, p ≥ 1, 1 − d ≥ 0).
mp(n−r)
Moreover, as computed above,
1 − p fn,m,d (p) =

n(m − p)
> 0,
m(n − r)

n
so the lower-right block equals m(n−r)
> 0. Thus Wij∗ ≥ 0 everywhere. Row sums for i < r equal
1−pfn,m,d (p)
= 1. Column sums
m−p
(n−m)p+m(1−d)
m(p+d−1)+np−mp+m−md
r
n
1
for j < p equal r · p + (n − r)fn,m,d (p) = p +
=
=m
; column
mp
mp
n
n
∗
sums for j ≥ p equal r · 0 + (n − r) · m(n−r) = m . Every non-edge of G lies in the lower-left block
i ≥ r, j < p, where Wij∗ = fn,m,d (p).

p · p1 + (m − p) · 0 = 1; row sums for i ≥ r equal pfn,m,d (p) + (m − p)

Part (iii). Because n ≥ m, the numerator (n − m)p + m(1 − d) is nondecreasing in p ≥ 1, so
⇐⇒ fn,m,d (1) > 0 ⇐⇒ n − m + m(1 − d) > 0 ⇐⇒ n > md ⇐⇒ d < n/m. For
Kn,n−1 with n ≥ 3 and d = 2, n/(n − 1) ≤ 3/2 < 2; define G(2) := {(i, j) : i < 2 or j ≥ 1} and
η ∗ (n, m, d) > 0

(2)

Wij :=


n

,



2(n − 1)



n−2




2(n − 1)(n − 2)


0,






 1 ,

n−2

i < 2, j = 0,
=

1
,
2(n − 1)

i < 2, j ≥ 1,
i ≥ 2, j = 0,
i ≥ 2, j ≥ 1.

n
1
1
All entries are nonnegative; row sums are 2(n−1)
+ (n − 2) 2(n−1)
= 1 (for i < 2) and (n − 2) n−2
=1
n
n
1
1
1
n
(for i ≥ 2); column sums are 2 · 2(n−1) = n−1 (for j = 0) and 2 · 2(n−1) + (n − 2) n−2 = n−1 + 1 = n−1
(2)

(for j ≥ 1). Every non-edge (i ≥ 2, j = 0) has Wij = 0, yet |NG(2) ({0})| = 2 < 1 + 2.
Corollary 2.1 (Exact K5,4 Thresholds and Necessity of Off-Edge Control). Specializing Theorem 2.1
to five agents and four anchor pieces (n = 5, m = 4):
1
1 1 1 1
(i) Departing-agent robust Hall (d = 1): f5,4,1 (p) = 4(5−p)
evaluates to 16
, 12 , 8 , 4 for
∗
p ∈ {1, 2, 3, 4}. Thus ηrob (5) = 1/16 = 0.0625 (attained uniquely at p = 1), strictly relaxing
the Filos-Ratsikas et al. [4] bound η = 2−5 = 1/32 by a factor of 2×. Sharpness at η = 1/16 is
∗ with row 0 equal to (1, 0, 0, 0) and rows 1–4
achieved by G∗rob = {(i, j) : i = 0 or j ≥ 1} and Wrob
1 5 5 5
equal to ( 16 , 16 , 16 , 16 ), where |NG∗rob ({0})| = 1 < 2.


p+4
3 7 1
(ii) Standard Hall (d = 0): f5,4,0 (p) = 4p(6−p)
evaluates to 14 , 16
, 36 , 4 for p ∈ {1, 2, 3, 4}. Thus
∗
ηHall (5) = 3/16 = 0.1875 (attained uniquely at p = 2), strictly relaxing 1/32 by a factor of 6×.
∗
Sharpness at η = 3/16 is achieved by G∗Hall = {(i, j) : i = 0 or j ≥ 2} and WHall
with row 0
1 1
3 3 5 5
equal to ( 2 , 2 , 0, 0) and rows 1–4 equal to ( 16 , 16 , 16 , 16 ), where |NG∗Hall ({0, 1})| = 1 < 2.


(iii) Necessity of off-edge binding (uniform-matrix failure): The uniform matrix Uij = 1/4 is
(5, 4)-balanced, yet for the graph Giso = {(i, j) : j ≥ 1} with isolated piece 0, |NGiso ({0})| = 0 < 1
violates Hall’s condition. Consequently, checking row/column balance of W without enforcing
Wij ≤ η < η ∗ on all non-edges (i, j) ∈
/ Gδ provides zero Hall guarantee.
5


Remark 2.1 (Exact Clarification of the Lemma 3.9 Ceiling Inequality). At η = 1/32 on K5,4 ,
1
the coarse off-edge estimate r ≥ 45 p − 4 · 32
p = 98 p used in [4] (where at most 4 non-neighbours
per column are bounded, or even 5 non-neighbours giving 35
32 p) yields the strict real inequality
9
p
−
1
>
p
−
1
for
every
p
∈
{1,
2,
3,
4},
which
implies
the
weak
integer ceiling inequality ⌈ 98 p − 1⌉ ≥ p
8
(tight with equality for all p ∈ {1, 2, 3, 4}), and simultaneously 98 p > p implies the integer inequality
|NG (S)| ≥ ⌈ 98 p⌉ ≥ p + 1. Retaining the exact factor (n − r) = (5 − r) instead of replacing it by 4 or
5 is what recovers the exact sharp denominator p(n + 1 − p − d) in Theorem 2.1.
We now characterize the exact minimizer p∗ (n), tie structure, asymptotics, and softmax temperature savings for the anchor family Kn,n−1 (n agents, n − 1 anchor pieces).
√
Theorem 2.2 (Minimizer Law, Negative Pell Ties, (1 + 2)2 /n2 Asymptotics, and Softmax Savings).
Consider Kn,n−1 (m = n − 1) for integers n ≥ 2.
1
(i) Robust Hall (d = 1): For all 1 ≤ p ≤ n − 1, fn,n−1,1 (p) = (n−1)(n−p)
is strictly increasing in
∗
p, so its unique minimizer is prob (n) = 1 with exact sharp threshold
∗
ηrob
(n) =

1
.
(n − 1)2

(ii) Standard Hall (d = 0) Discrete Minimizer and Negative Pell Ties: Write fn (p) :=
p+n−1
. For every 1 ≤ p ≤ n − 2,
fn,n−1,0 (p) = (n−1)p(n+1−p)
fn (p + 1) ≥ fn (p) ⇐⇒ p2 + (2n − 1)p ≥ n(n − 1),

(2)

with strict inequality iff p2 + (2n − 1)p > n(n − 1). Hence fn (p) is unimodal on {1, . . . , n − 1}
and attains its minimum at
&
'
√
2 − 8n + 1
8n
−(2n
−
1)
+
p∗ (n) =
.
(3)
2
Moreover, a double minimizer fn (p+1) = fn (p) occurs if and only if (x, y) := (2p+2n−1, 2n−1)
satisfies the negative Pell equation
x2 − 2y 2 = −1

⇐⇒

(2p + 2n − 1)2 + 1 = 2(2n − 1)2 ,

(4)

whose positive solutions yield ties precisely at n ∈ {3, 15, 85, 493, 2871, . . . } (with (n, p) =
(3, 1), (15, 6), (85, 35), (493, 204), . . . ).
√
(iii) Exact Asymptotic Law: As n → ∞, p∗ (n) = ( 2 − 1)n + O(1) and
√
√
3+2 2
(1 + 2)2
∗
−3
ηHall (n) =
+ O(n ) =
+ O(n−3 ),
(5)
n2
n2
√
∗ (n)/η ∗ (n) = (1 + 2)2 ≈ 5.8284.
so limn→∞ ηHall
rob
(iv) Exact Logistic Softmax Temperature Reduction: For any nonnegative unnormalized
weights e0 , . . . , em−1 ≥ 0 and indices j =
̸ k ∗ with ek∗ ≥ R ej (R ≥ 0), the normalized softmax
Pm−1
weight satisfies (R + 1) ej ≤ k=0 ek , i.e. Wij ≤ (R + 1)−1 . Under exponential softmax
ek = exp(βvi (Pk )), every non-edge (i, j) ∈
/ Gδ has vi (Pk∗ ) − vi (Pj ) > δ for a favourite k ∗ ̸= j, so
βδ
R = e guarantees Wij < η whenever βδ ≥ ln(η −1 − 1) (exact logistic bound) or βδ ≥ ln(η −1 )
(coarse e−βδ ≤ η bound). At n = 5, relaxing η = 1/32 (βδ ≥ ln 31 ≈ 3.4340 exact, ln 32 ≈ 3.4657
coarse) to η < 1/16 reduces the exact threshold to ln 15 ≈ 2.7081 (a 21.1% reduction vs. ln 31,
21.9% vs. ln 32), and to ln(13/3) ≈ 1.4663 for standard Hall η < 3/16 (57.3% vs. ln 31, 57.7%
vs. ln 32).

6


(1)·p+0
1
Proof. Part (i). For m = n − 1 and d = 1, fn,n−1,1 (p) = (n−1)p(n−p)
= (n−1)(n−p)
, which strictly
2
increases with p ∈ {1, . . . , n − 1}, giving unique minimum 1/(n − 1) at p = 1.
Part (ii). Clearing positive denominators in fn (p + 1) − fn (p) gives

(n − 1)p(p + 1)(n + 1 − p)(n − p) fn (p + 1) − fn (p)


= (p + n) p(n + 1 − p) − (p + n − 1)(p + 1)(n − p).
Expanding both cubic products directly,
(p + n) p(n + 1 − p) = −p3 + p2 + (n2 + n)p,
(p + n − 1)(p + 1)(n − p) = p2 + np + n − 1 (n − p)


= −p3 + (n2 − n + 1)p + n(n − 1),
2
whose difference is identically p2 +(2n−1)p−n(n−1). Since
√ qn (p) := p +(2n−1)p−n(n−1) is strictly
−(2n−1)+

(2n−1)2 +4n(n−1)

√

2

increasing for p ≥ 1 with positive root rn =
= −(2n−1)+ 2 8n −8n+1 , we
2
have fn (p + 1) ≥ fn (p) iff p ≥ rn , proving unimodality and (3). Multiplying p2 + (2n − 1)p = n(n − 1)
by 4 and completing the square yields
4p2 + 4(2n − 1)p + (2n − 1)2 = 4n(n − 1) + (2n − 1)2 = 8n2 − 8n + 1 = 2(2n − 1)2 − 1,
which is identically (2p + 2n − 1)2 + 1 = 2(2n − 1)2 , establishing (4). Since every positive solution
(xk , yk ) of x2 − 2y 2 = −1 has xk , yk both odd (as x2k ≡ −1 ≡ 1 (mod 2) and yk odd since x2k + 1 ≡ 2
(mod 4)), nk = (yk + 1)/2 and pk√= (xk − y√
k )/2 are positive integers for every solution (xk , yk )
with yk ≥ 5, generated by xk + yk 2 = (1 + 2)2k+1 : (y1 , x1 ) = (5, 7) ⇒ (n, p) = (3, 1); (y2 , x2 ) =
(29, 41) ⇒ (15, 6); (y3 , x3 ) = (169, 239)
√ ⇒ (85, 35); (y4 , x4 ) = (985, 1393) ⇒ (493, 204). √
∗
Part (iii). From (3), p (n) = ( 2 − 1)n + O(1). Substituting p = αn + c with α = 2 − 1 into
p+n−1
fn (p) = (n−1)p(n+1−p)
yields
1+α
+ O(n−1 ).
α(1 − α)
√
√
√
√ √
√ √
Since
α
=
2
−
1,
we
have
1
+
α
=
2,
1
−
α
=
2
−
2
=
2(
2
−
1),
and
α(1
−
α)
=
2( 2 − 1)2 =
√
√
2(3 − 2 2), so
√
√
1+α
1
√ = 3 + 2 2 = (1 + 2)2 .
=
α(1 − α)
3−2 2
n2 fn (p∗ (n)) =

The O(n−1 ) error in n2 fn (p∗ (n)) yields (5).
P
Part (iv). Since j ̸= k ∗ and ek ≥ 0 for all k ∈ [m], m−1
k=0 ek ≥ ek∗ + ej ≥ (R + 1)ej . Dividing by
P
−1
βδ
yields (eβδ +1)−1 ≤ η ⇐⇒ βδ ≥ ln(η −1 −1),
k ek > 0 gives Wij ≤ (R+1) . Substituting R = e
from which the numerical reductions at n = 5 follow immediately.
Figure 1 visualizes both the global Kn,n−1 scaling law (with the negative Pell ties at n = 3, 15)
and the concrete K5,4 threshold profiles, including our live certified Mode 4 witnesses inside the
newly unlocked intervals (1/32, 1/16) and (1/16, 3/16).

3

Constructive Zero-Import Lean 4.36.0 Formalization

To eliminate the structural gap between combinatorial theory and machine-checked verification,
we constructed lean/EnvyFreeFiveAgents.lean (3,125 lines, Lean 4.36.0 [3]), a completely selfcontained formalization with zero external imports beyond Lean 4’s built-in Init (no Mathlib, no Std
extensions). Every theorem is compiled under lean -DwarningAsError=true with 0 warnings and
0 sorry, and all 50 audited declarations are checked by lean/AuditAxioms.lean (logged verbatim
in data/lean_axioms_audit.txt):
• 4 theorems depend solely on [propext];
7


(b) Exact K5, 4 Thresholds & Relaxed Certification Window

10

0.30

Exact off-edge weight threshold f5, 4, d(p)

Sharp off-edge threshold η * (n, n − 1, d)

(a) Sharp Hall Thresholds & Negative Pell Ties
0

n = 5: 3/16 (6 × )

10−1

10−2

n = 5: 1/16 (2 × )

*
Standard Hall ηHall
(n) (d = 0)
√

Asymptotic (3 + 2 2 )/n 2
*
Departing-robust ηrob
(n) = 1/(n − 1)2 (d = 1)

Negative Pell ties (n = 3, 15)
Filos-Ratsikas et al. (n = 5, η = 1/32)

0.25

New robust-Hall window (1/32, 1/16)
Filos-Ratsikas η = 1/32 (βδ ≥ 3.47)
1/4Certified live certs (3/64, 1/20)

1/4

1/4

Certified std-Hall cert (1/8)
f5, 4, 0(p) (min 3/16 at p = 2)
f5, 4, 1(p) (min 1/16 at p = 1)
3/16*

0.20

0.15

7/36

1/8

0.10

1/12
1/16*

0.05

0.00
5

10

15

20

p=1

25

Number of agents n (m = n − 1 anchor pieces)

p=2

p=3

p=4

Piece subset cardinality p = |S| (n = 5, m = 4)

Figure 1: Exact sharp balanced-weight Hall thresholds and K5,4 relaxation profile. (a) Log∗ (n) (d = 0) and η ∗ (n) = 1/(n − 1)2 (d = 1) on K
scale scaling of ηHall
n,n−1 for n ∈ [2, 25], tracking
rob
√
2
the exact asymptotic law (3 + 2 2)/n and marking the first two negative Pell double-minimizer ties
at n = 3 and n = 15 (Theorem 2.2). (b) Exact K5,4 threshold values f5,4,d (p) across p ∈ {1, 2, 3, 4}
for d = 0 (minimum 3/16 at p = 2) and d = 1 (minimum 1/16 at p = 1), highlighting the newly
unlocked relaxed robust-Hall window (1/32, 1/16) populated by live exact-rational Mode 4 certificates
at η = 3/64 and η = 1/20, plus the relaxed standard-Hall witness at η = 1/8.
• 46 theorems depend solely on [propext, Quot.sound];
• 0 theorems depend on Classical.choice, 0 depend on sorryAx, and 0 depend on
Lean.ofReduceBool (no native_decide).

3.1

Architecture of the Five Formalized Layers

Layer 1: Exact Rational Arithmetic and Finite-Sum Algebra (9 audited theorems).
We define reduced-free exact rationals RatQ (num : Int, den : Nat, den_pos : 0 < den) with
cross-multiplied equivalence RatQ.eqv, order RatQ.le/lt, lattice operations minQ/maxQ, and finite
list/index sums RatQ.sumList/sumFin, proving order transitivity, monotonicity, additivity, filter
splitting (sumList_filter_add_not), and Fubini summation exchange (sumList_swap).
Layer 2: Sharp Balanced-Weight d-Hall Theory (13 audited theorems). Representing bipartite graphs directly as functions BipGraph n m := Fin n -> Fin m -> Bool, we define
open neighbourhoods nbrCount, HallCondition, RobustHallCondition G d, BalancedMatrix,
and OffEdgeBound, and formalize every part of Theorems 2.1–2.2 and Corollary 2.1:
• balanced_weights_imply_d_hall_general (Theorem 2.1(i) for arbitrary n, m, d with m + d ≤
n);
• balanced_weights_imply_hall_5x4 (η < 3/16), balanced_weights_imply_robust_hall_
5x4 (η < 1/16), and filos_ratsikas_1_32_implies_robust_hall_5x4 (η = 1/32);
• sharpness_d_hall_general (Theorem 2.1(ii) universal four-block sharpness for all n > m ≥
1, d ∈ {0, 1}, 1 ≤ p ≤ m), plus explicit K5,4 counterexamples sharpness_hall_5x4_at_3_
16, sharpness_robust_hall_5x4_at_1_16, uniform_matrix_fails_hall_5x4, and the d = 2
impossibility two_fault_robust_impossible_at_eta_zero (all n ≥ 3);
• hall_minimizer_discrete_diff, negative_pell_tie_characterization,
threshold_min_at_p1, and softmax_logistic_off_edge_bound.

8

robust_hall_


Layer 3: Constructive Hall’s Marriage Theorem, Connectivity, and Rooted Spanning
Trees (7 audited theorems). Rather than postulating matchings or invoking Classical.choice,
we implement a fully constructive Halmos–Vaughan [6] matching builder buildHallMatching by
fuel-bounded structural recursion on the piece list length, searching all canonical sublists for a
critical tight subset 0 < |T | < |L| with |NG (T )| = |T | and splitting into two smaller Hall instances,
or else greedily matching a piece and deleting one neighbour when every proper nonempty subset
has surplus ≥ 1. This yields:
• hall_marriage_general: constructive Hall’s Marriage Theorem for arbitrary (n, m), zero
Classical.choice;
• hall_implies_matching_5x4, robust_hall_implies_departing_matchings, and end-to-end
balanced_weights_imply_all_departing_matchings_5x4 (balanced W with η < 1/16 directly
produces all five departing-agent injective matchings on K5,4 );
• robust_hall_implies_connected: general Lemma 3.5 bipartite connectivity for all n ≥ 2
(every nontrivial 2-coloring of V (Kn,n−1 ) has a bichromatic edge of G);
• spanning_tree_connected and spanning_tree_acyclic: given an 8-edge subset E ⊆ G and a
rooted parent/depth certificate RootedSpanningTree5x4 G E par dep on the 9 vertices of K5,4 ,
proves that every vertex reaches root 0 along edges of E (ReachableIn) AND that E contains
no simple cycle of any length k ≥ 3 (by extracting a vertex of strictly maximal depth in any
putative cycle and showing its two distinct cycle neighbours must both equal its unique parent).
Layer 4: Normalized Cake Valuations, ε-Proportionality, γ-Transfer, and Protocol
Lemmas (14 audited theorems). We define piecewise-constant valuations NormalizedVal as
lists of bands Band (lo, hi, dens ≥ 0) summing to unit total mass evalBands bands 0 1 = 1
(RatQ.eqv), with exact overlap evaluation evalBand. We prove nonnegativity, exact vanishing on
degenerate zero-length cuts ck = ck+1 (evalBands_empty), exact interval additivity (evalBands_
add_adjacent), and vi ([a, b]) ≤ 1 (evalBands_le_one). On top of ContigAlloc5 (monotone
cuts 0 = c0 ≤ c1 ≤ · · · ≤ c5 = 1 allowing degenerate cuts, bijective piece assignment) and
IsContiguousEpsEF, we prove:
• eps_ef_implies_eps_prop_5: every contiguous ε-EF allocation on five normalized valuations
satisfies 1 ≤ 5 vi (Ai ) + 4ε for every agent i ∈ [5];
• gamma_hungry_formula_general, gamma_hungry_pointwise_bound, and gamma_hungry_
envy_transfer: for vi′ = (1 − γ)vi + γ Leb, |vi′ (I) − vi (I)| ≤ γ and δ-EF under v ′ implies
(δ + 2γ)-EF under v;
• anchor_length_conservation, lemma42_3delta_robust_extension (3δ-robustness under δperturbation of anchor piece values), and lemma44_complete_eps_ef (assembling a departing
agent’s gap allocation with the matched remaining four agents yields complete ε-EF).
Layer 5: Sound Executable Checkers and Direct Kernel Certificate Replays (7 audited theorems). To close the trust gap between formal theory and external Python auditing, we define executable Boolean checkers checkCompleteEF, checkBalancedRobustHall5x4, and
checkRootedSpanningTree5x4, prove their mathematical soundness (checkCompleteEF_sound,
checkBalancedRobustHall5x4_sound, checkRootedSpanningTree5x4_sound), and execute four
concrete benchmark certificates directly inside Lean’s kernel via by decide (zero native_decide):
(a) replay_asym_peaks_complete_ef: certifies exact 0-EF and exact 1/5-proportionality of m2_
complete_ef_asym_peaks_5band.json;
(b) replay_asym_mode4_balanced_relaxed_3_64: certifies robust Hall and all five departing-agent
matchings of m4_balanced_robust_relaxed_3_64_asym.json at the relaxed off-edge bound
η = 3/64 ∈ (1/32, 1/16);
9


Table 1: Selected audited theorems in lean/EnvyFreeFiveAgents.lean (Lean 4.36.0, Initonly). All 50 audited declarations compile with 0 warnings under -DwarningAsError=true, 0 sorry,
0 Classical.choice, and 0 Lean.ofReduceBool. Complete verbatim Lean signatures appear in
Appendix A.
Lean Theorem Name

Mathematical Statement Formalized

balanced_weights_imply_d_hall_
general
balanced_weights_imply_robust_
hall_5x4
balanced_weights_imply_hall_5x4

Thm. 2.1(i): η < η ∗ (n, m, d) ⇒ |NG (S)| ≥ |S|+d [propext, Quot.sound]
(m + d ≤ n)
Cor. 2.1(i): K5,4 sharp robust Hall for η < 1/16 [propext, Quot.sound]

sharpness_d_hall_general
two_fault_robust_impossible_at_
eta_zero
uniform_matrix_fails_hall_5x4
hall_minimizer_discrete_diff
negative_pell_tie_
characterization
softmax_logistic_off_edge_bound
hall_marriage_general
balanced_weights_imply_all_
departing_matchings_5x4
robust_hall_implies_connected
spanning_tree_connected /
_acyclic
eps_ef_implies_eps_prop_5
gamma_hungry_envy_transfer
lemma42_3delta_robust_extension
lemma44_complete_eps_ef
check*_sound (3) & replay_* (4)

Cor. 2.1(ii): K5,4 sharp standard Hall for η <
3/16
Thm. 2.1(ii): 4-block sharpness for all n > m ≥
1, d ∈ {0, 1}, p
Thm. 2.1(iii): d = 2 impossible on Kn,n−1
(n ≥ 3) at η = 0
Cor. 2.1(iii): Wij = 1/4 fails Hall on isolatedpiece graph
Thm. 2.2(ii): fn (p + 1) ≥ fn (p) ⇐⇒ p2 + (2n −
1)p ≥ n(n − 1)
Thm. 2.2(ii): ties ⇐⇒ (2p + 2n − 1)2 + 1 =
2(2n − 1)2
P
Thm. 2.2(iv): ek∗ ≥ Rej ⇒ (R + 1)ej ≤ k ek
Constructive Halmos–Vaughan Hall’s Marriage
Thm. (all n, m)
End-to-end η < 1/16 ⇒ all 5 departing matchings on K5,4
General Lemma 3.5 bipartite connectivity for
all n ≥ 2
Rooted parent/depth tree ⇒ all 9 vertices reach
0 & no k-cycle
Contiguous ε-EF on normalized vi ⇒ 5vi (Ai ) +
4ε ≥ 1
Unit-mass (1 − γ)vi + γ Leb: δ-EF ⇒ (δ + 2γ)-EF
δ-perturbation of anchor values ⇒ 3δ-robust
Hall
Departing gap + matched anchors ⇒ complete
ε-EF
Sound Boolean checkers + 4 direct Lean-kernel
benchmark replays

Axiom Footprint

[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]

(c) replay_asym_spanning_tree_connected_acyclic: certifies connectivity and acyclicity of the
8-edge spanning tree of m1_anchor_robust_asym_peaks_5band.json;
(d) replay_nonhungry_nonzero_gamma_transfer:
certifies m3_gamma_transfer_nonzero_
nonhungry_g1_50.json (γ = 1/50, δ = 79/3750, ε = 229/3750) by routing through gamma_
hungry_envy_transfer and eps_ef_implies_eps_prop_5, certifying exact ε-proportionality
at ε = 229/3750 and strict nonzero final envy v0 (P1 ) − v0 (P0 ) > 0 under the base valuation v.

3.2

Formal-vs.-Analytic Trust Boundary

Table 2 makes explicit where the Lean 4 kernel proof, the zero-float Python verifier, and prose
analysis begin and end.

10


Table 2: Explicit trust boundary across Lean 4.36.0, zero-float Python auditing, and
prose proofs.
Component

Verification Tier

Scope and Exact Guarantees

Thm. 2.1, Cor. 2.1,
Thm. 2.2(i,ii,iv), Hall’s Marriage, connectivity, spanning
trees, normalized valuations,
ε-prop, γ-transfer, Lemmas 4.2
& 4.4
Thm. 2.2(iii)
asymptotic expan√
sion (1+ 2)2 /n2 and ln(η −1 −1)
numerical values
All 24 canonical benchmark
certificates (5 modes)

Lean 4.36.0 kernel
(Init-only, 0 sorry,
0 Classical.choice)

Machine-checked universally over exact RatQ, Nat,
and Fin types; 4 concrete benchmark certificates
replayed directly in the kernel via decide.

Prose proof

Untrusted witness finder
(generate_certificates.py)

Untrusted heuristic

Continuous black-box IVT
existence & Robertson–Webb
query complexity O(log3 (1/ε))

Outside formal
scope

Elementary real-analytic expansion from exact
Lean-verified discrete difference (2) and logistic
bound.
Pure int/Fraction replay, strict JSON rational
AST parser, independent midpoint-integration
cross-check, 78 pytest tests (73 forged rejections).
Uses floating-point softmax/bisection only to propose rational candidate anchors; every output is
discarded unless independently certified over Q.
Established in Filos-Ratsikas et al. [4]; not formalized in Lean 4.

Zero-float Python
(AST_AUDIT=(0,0,0))

4

Exact-Rational Auditing (ENVY-FREE-5-CERT-2.0) and Benchmarks

4.1

Normalized Piecewise-Constant Valuations and Five Audit Modes

Every cake valuation in ENVY-FREE-5-CERT-2.0 specifies strictly increasing rational breakpoints
0 = t0 < t1 < · · · < tK = 1 and nonnegative rational band densities di,k ∈ Q≥0 (i ∈ [5], k ∈ [K])
satisfying the exact unit-normalization invariant
vi ([0, 1]) =

K−1
X

di,k (tk+1 − tk ) = 1

(∀i ∈ [5]),

(6)

k=0

with explicit Lipschitz constant Li = max0≤k<K di,k . Enforcing (6) ensures that every envy tolerance
ε, δ, every γ-hungry mixture vi′ (I) = (1 − γ)vi (I) + γ Leb(I) (which mixes two unit-mass probability
measures), and the five-agent ε-proportionality law
5 vi (Ai ) + 4ε ≥ 1

(∀i ∈ [5])

(7)

are calibrated identically to unit total cake value.
The pure-stdlib verifier src/verify_cake_exact.py contains zero floating-point literals, zero
float calls, and zero float division operators: its built-in AST self-auditor certifies AST_AUDIT = (0,
0, 0) (counting float constants, float()/math calls, and ast.Div nodes). Every rational field in
JSON is parsed strictly as an exact integer or reduced-form fraction string "p/q" via regex validation
(rejecting decimals, scientific notation, booleans, and non-positive denominators), and every interval
valuation is cross-checked against an independent midpoint-subdivision integrator over the union of
cutpoints and breakpoints. Five audit modes are supported:
Mode 1: (anchor_delta_robust_hall_exact) Validates strict normalization (6), anchor geometry
(0 < m < 1, ℓj ≥ 0, ℓ1 + ℓ2 ≤ m, ℓ3 + ℓ4 ≤ 1 − m, at least one gap closed to zero), exact
δ-favourite graph Gδ , all five departing-agent injective matchings in Gδ , exhaustive robust
Hall verification across all 15 nonempty S ⊆ [4], and the rooted 8-edge spanning-tree
certificate (parent/depth acyclicity + reachability of all 9 vertices).
Mode 2: (complete_contiguous_5agent_ef_exact) Validates anchor consistency, monotone cuts
0 = c0 ≤ c1 ≤ · · · ≤ c5 = 1 (permitting degenerate zero-length cuts), bijective assignment,
exact maximum envy ≤ ε matching claimed_max_envy, and ε-proportionality (7).
11


Mode 3: (gamma_hungry_envy_transfer_exact) Constructs the exact unit-mass γ-hungry densities
d′i,k = (1 − γ)di,k + γ, checks |vi′ (Pj ) − vi (Pj )| ≤ γ across all 25 agent-piece pairs, verifies
δ-EF under v ′ , (δ + 2γ)-EF under v, exact claimed envies under both v ′ and v, and
proportionality under both valuations. Crucially, our atlas includes three certificates
with strictly positive δ > 0, strictly positive envyv′ > 0, and strictly positive envyv > 0,
exercising the real (δ + 2γ) slack rather than only 0-EF cases.
Mode 4: (balanced_weight_hall_exact) Strictly binds W ∈ Q5×4
≥0 to a concrete normalized cake
valuation and anchor configuration: computes Gδ directly from the valuation, checks exact
row sums 1 and column sums 5/4, checks Wij ≤ η on every non-edge (i, j) ∈
/ Gδ , verifies
η < 1/16 (for robust_hall) or η < 3/16 (for standard_hall), checks the logistic softmax
lower bound (R + 1)η ≤ 1 and R > η ∗−1 − 1 whenever softmax_ratio_lb is supplied, and
verifies the explicit matching(s) in Gδ . Any uniform matrix Wij = 1/4 on a Hall-violating
Gδ is rejected immediately.
Mode 4b: (sharp_threshold_counterexample_exact) Independently verifies exact rational (n, m)balanced matrices W ∗ attaining equality at sharp thresholds (η = 1/16, η = 3/16, η = 0
for d = 2, and uniform η = 1/4) together with the explicit failing subset S ⊆ [m] with
|NG∗ (S)| < |S| + d.

4.2

Anchor IVT Regimes and Five Strictly Normalized Benchmarks

We evaluate the auditing pipeline across five heterogeneous strictly unit-normalized benchmarks
whose complete breakpoint (tk ), density (di,k ), and Lipschitz constant (Li ) tables are printed verbatim
in Appendix B:
(1) asym_peaks_5band (K = 5 uniform bands, Lmax = 13/5): asymmetric unimodal agent peaks;
admits an exact 0-EF contiguous division via a Right-gap anchor at m = 63/128.
(2) bimodal_conflict_6band (K = 6 uniform bands, Lmax = 5/2): mirror-symmetric (x 7→ 1 − x)
high-conflict central preferences; demonstrates both Left-gap (m ≥ 1/2) and Right-gap (m ≤ 1/2)
anchor branches with symmetric zero-crossings m∗R ≈ 0.456 and m∗L = 1 − m∗R ≈ 0.544 (Figure 2).
(3) skewed_nonuniform_4band (K = 4 non-uniform breakpoints [0, 1/8, 3/8, 3/4, 1], Lmax = 3):
tests non-uniform interval geometry (m = 27/64, δ = ε = 1/384).
(4) nonhungry_zeros_5band (K = 5 uniform bands, Lmax = 3): genuinely non-hungry valuations
where every agent assigns zero density to 2 or 3 of the 5 bands; exercises both Mode 2 and
nonzero-δ / 0-EF Mode 3 transfers.
(5) highband_stress_20band (K = 20 uniform bands, Lmax = 5): high-resolution multi-modal
oscillatory stress benchmark with disjoint zero regions, testing scaling of exact-rational evaluation
and nonzero-δ Mode 3 transfer.

4.3

Canonical Certificate Atlas and Adversarial Forgery Suite

All 24 canonical certificates generated deterministically by scripts/generate_certificates.py
pass exact zero-float replay via src/verify_cake_exact.py in 0.141–8.061 ms on OVH Limburgo (Ubuntu 24.04, AMD Ryzen 7 5800X, Python 3.12.3). Table 3 lists every certificate
with its exact rational witness parameters, replay latency, and verbatim SHA-256 digest from
data/verification_report.json; Figure 3 plots all 24 replay latencies alongside the exact Mode 3
nonzero-δ vs. 0-EF envy budget decomposition.
Adversarial forgery testing (tests/test_cake_exact.py). Our automated suite executes 78
pytest checks (78 passed in 0.20 s on Limburgo), consisting of 5 core verification tests (AST zero-float
audit, all 24 canonical certificates, sharp-threshold verification across n ≤ 25, degenerate zero-length
12


(b) Exact-ℚ Dyadic Refinement Convergence

1.0

10−1

Right-gap regime (m ≤ 1/2)

asym_peaks_5band (Lmax = 13/5)

Active gap
R
Active gap L
Left-gap
regime (m ≥ 1/2)

0.6
0.4
0.2
0.0
−0.2

mL* = 1 − mR* ≈ 0.544
(cert. 139/256)

mR* ≈ 0.456

0.2

0.4

0.6

skewed_nonuniform_4band (Lmax = 3)

Exact rational max envy ε(D)

0.8

i

k

Max gap advantage max (vi(gap) − max vi(Pk))

(a) Symmetric Double-Root IVT Sweep (bimodal_conflict_6band)

10

Reference O(1/D) decay (1.5/D)

−2

10−3

10−4
0
−10−4

−10−3

0.8

16

Anchor position m ∈ (0, 1)

32

64

128

256

512

1024

Dyadic grid denominator D = 2b

Figure 2: Anchor gap-advantage IVT curves and dyadic rational convergence. (a) Exact
gap-advantage profile ∆(m) = maxi vi (Gactive )−maxj∈[4] vi (Pj ) on the mirror-symmetric benchmark
bimodal_conflict_6band, explicitly separating the Right-gap regime (m ≤ 1/2, closed left half)
and the Left-gap regime (m ≥ 1/2, closed right half) and marking both symmetric roots m∗R ≈ 0.456
and m∗L = 1 − m∗R ≈ 0.544. (b) Dyadic rational snapping convergence of certified envy ε(D) across
D = 2b ∈ {16, 32, 64, 128, 256, 512, 1024} for asym_peaks_5band and skewed_nonuniform_4band.
cut replay, and exact proportionality) plus 73 individual named adversarial forgery and input-parser
attacks. Key rejected forgery classes include:
• JSON/AST rational-parser and normalization attacks (17 + 8 = 25 attacks): decimal float
strings ("0.25"), scientific notation ("1e-3"), zero/negative denominators, booleans, unknown
schemas/modes, sub-normalized v1-style densities (vi ([0, 1]) < 1), super-normalized densities
(vi ([0, 1]) > 1), negative densities, and non-monotone breakpoints.
• Mode 1 graph and spanning-tree attacks (14 attacks): duplicate edges, 7-edge or 9-edge trees,
8-edge graphs containing a 4-cycle with a disconnected component, corrupted parent/depth
witnesses, non-edge in spanning tree, missing departing agent, duplicate piece in matching, and
both gaps open simultaneously.
• Mode 2 and Mode 3 allocation/transfer attacks (10+8 = 18 attacks): falsified claimed_max_envy,
envy exceeding ε, non-bijective piece assignment, cut mismatch with anchor bounds, violated
ε = δ + 2γ transfer, corrupted γ ∈
/ (0, 1), and mismatched base/hungry claimed envies.
• Mode 4 and Mode 4b balanced-weight soundness attacks (12 + 4 = 16 attacks): uniform matrix
Wij = 1/4 submitted against a Hall-violating Gδ , sharp boundary submissions at η = 1/16 (robust
Hall) and η = 3/16 (standard Hall), single off-edge violation Wij > η, perturbed row/column
sums, negative weight, false softmax ratio bound, non-edge in claimed matching, and counterfeit
counterexamples whose graph actually satisfies Hall.

5

Discussion, Scope, and Limitations

Our sharp combinatorial analysis shows that the off-edge weight threshold in balanced-weight Hall
certification for five-agent contiguous cake cutting is governed by exact, tightly characterized rational
∗ (5) = 1/16 for departing-agent robust Hall and η ∗ (5) = 3/16 for standard Hall,
extrema: ηrob
Hall
relaxing the 2−5 = 1/32 constant of [4] by factors of 2× and 6×, respectively. In logistic softmax
balancing subroutines, this sharp relaxation translates directly into a 21.1%–21.9% reduction in
required inverse temperature βδ for robust Hall (and 57.3%–57.7% for standard Hall), reducing
13


(b) Mode 3 Nonzero-δ vs. 0-EF Transfer Budgets

M1: peaks_5band
M1: conflict_6band
M1: stress_20band
M1: zeros_5band
M1: nonuniform_4band
M2: peaks_5band
M2: conflict_6band
M2: stress_20band
M2: zeros_5band
M2: nonuniform_4band
M3: g1_100
M3: g1_100
M3: g1_50
M3: g1_20
M3: g1_250
M4: 32_skewed
M4: 20_bimodal
M4: 64_asym
M4: 64_highband20
M4: 8_nonhungry
M4B: 1_4
M4B: 3_16
M4B: 1_16
M4B: eta_0

M1: Anchor+Hall+Tree
M2: Complete 5-EF
M3: γ-Transfer
M4: Balanced Hall
M4b: Sharp Counterex.

Exact rational value (unit-normalized cake)

(a) Zero-Float Replay Across 24 Canonical Certificates

0.10

Envy under v 0 ( ≤ δ)
Envy under v ( ≤ δ + 2γ)
Transfer budget ε = δ + 2γ

0.08

0.06

0.04

0.02

0.00
0

1

2

3

4

5

6

7

8

highband20 nonhungry nonhungry
nonhungry 0-EF
nonhungry 0-EF
(γ = 1/100) (γ = 1/100) (γ = 1/50) (γ = 1/20) (γ = 1/250)

Exact-ℚ replay latency (ms)

Figure 3: Zero-float replay latencies and Mode 3 transfer budget decomposition. (a) Exact
replay latency (ms) across all 24 canonical ENVY-FREE-5-CERT-2.0 certificates spanning Modes 1, 2,
3, 4, and 4b (0.141–8.061 ms, AST_AUDIT = (0, 0, 0)). (b) Exact Mode 3 envy budgets comparing
realized base envy envyv , hungry envy envyv′ , and theoretical transfer bound ε = δ + 2γ, highlighting
the three strictly nonzero-δ, nonzero-final-envy transfers alongside the two 0-EF baselines.
numerical stiffness and query-precision overhead without sacrificing a single bit of combinatorial
soundness. At general n, the sharp threshold for standard Hall exhibits an unexpected arithmetic
link to
negative Pell equation x2 − 2y 2 = −1 governing
√ the
√ exact subset-size ties, and approaches
2
(1 + 2) /n2 asymptotically—a universal factor (1 + 2)2 ≈ 5.8284 above the robust threshold
1/(n − 1)2 .
At the verification level, two strict scope boundaries should be emphasized:
(1) No continuous IVT or query-complexity formalization: Our Lean 4.36.0 library certifies the
discrete combinatorial, graph-theoretic, valuation-algebraic, and certificate-auditing core over
exact rationals. Continuous intermediate-value existence of balanced anchors on black-box
Robertson–Webb oracles and worst-case O(log3 (1/ε)) query-complexity termination remain
proved in [4] and outside our formal scope.
(2) Piecewise-constant exact valuations: The formal valuation type NormalizedVal and
ENVY-FREE-5-CERT-2.0 cover nonnegative piecewise-constant rational densities normalized to vi ([0, 1]) = 1 (with arbitrary finite band count K and non-uniform rational breakpoints).
Extending exact certification to piecewise-polynomial or black-box Lipschitz oracle valuations
via outward-directed rational interval arithmetic is a natural next step, as is investigating
whether (n, n − 1)-balanced weights with η < 1/(n − 1)2 can support higher-agent (n ≥ 6)
contiguous cake-cutting protocols.

References
[1] Haris Aziz and Simon Mackenzie. A discrete and bounded envy-free cake cutting protocol for
any number of agents. In Proceedings of the 57th IEEE Annual Symposium on Foundations of
Computer Science (FOCS), pages 416–427, 2016.
[2] Steven J. Brams and Alan D. Taylor. Fair Division: From Cake-Cutting to Dispute Resolution.
Cambridge University Press, 1996.
[3] Leonardo de Moura and Sebastian Ullrich. The Lean 4 theorem prover and programming
language. In Automated Deduction – CADE 28, volume 12699 of Lecture Notes in Computer
Science, pages 625–635. Springer, 2021.
14


Table 3: Complete atlas of 24 canonical ENVY-FREE-5-CERT-2.0 certificates. Every certificate
is strictly unit-normalized (vi ([0, 1]) = 1) and audited over pure Q (AST_AUDIT=(0,0,0)). SHA256 prefixes match data/verification_report.json and MANIFEST.sha256 verbatim (full 64-hex
digests stored in both files).
Certificate Filename

Mode Exact Rational Witness Summary

m1_anchor_robust_asym_peaks_5band.json

M1

63
31
m = 128
, δ = 3200
, |E| = 8, T = 8, Lmax =

1.202 4c4d8f9c4a978e28

ms SHA-256 (16 hex)

m1_anchor_robust_bimodal_conflict_6band.json
m1_anchor_robust_highband_stress_20band.json
m1_anchor_robust_nonhungry_zeros_5band.json
m1_anchor_robust_skewed_nonuniform_4band.json

M1
M1
M1
M1

1
5
m = 139
256 , δ = 128 , |E| = 8, T = 8, Lmax = 2
1
41
m = 128
, δ = 80
, |E| = 8, T = 8, Lmax = 5
63
1
m = 128
, δ = 64
, |E| = 8, T = 8, Lmax = 3
1
m = 27
64 , δ = 384 , |E| = 8, T = 8, Lmax = 3

1.194
3.657
1.020
0.896

630da933574f467e
c2d1dd8bba2b3834
7835db003fa95084
c8908f87cc9e48f2

m2_complete_ef_asym_peaks_5band.json
m2_complete_ef_bimodal_conflict_6band.json
m2_complete_ef_highband_stress_20band.json
m2_complete_ef_nonhungry_zeros_5band.json
m2_complete_ef_skewed_nonuniform_4band.json

M2
M2
M2
M2
M2

31
, envy = 0, gap = R, idep = 3
ε = 3200
1
3
ε = 128
, envy = 512
, gap = L, idep = 1
1
3
ε = 80 , envy = 320
, gap = R, idep = 3
3
1
ε = 64 , envy = 320 , gap = R, idep = 3
1
1
ε = 384
, envy = 384
, gap = R, idep = 2

1.674
1.826
5.721
1.624
1.363

1bf7344c6f497490
de19132e08933103
d751f63c5dab6cce
490a64e5a54630fb
662e9d415437693f

8.061 cd6d11dff29d4ee8

1.891 68e7530ef554bb2c
1.944 652e9fb85ac7f018

13
5

m3_gamma_transfer_nonzero_nonhungry_g1_100.json

M3

m3_gamma_transfer_nonzero_nonhungry_g1_50.json

M3

m3_gamma_transfer_zeroef_nonhungry_g1_20.json
m3_gamma_transfer_zeroef_nonhungry_g1_250.json

M3
M3

1
1
3
′
100 , δ = 100 , ε = 100 , envv =
151
3
,
env
=
v
16000
320
1
53
153
γ = 100 , δ = 5000 , ε = 5000 , envv′ =
53
1
5000 , envv = 100
1
79
229
, δ = 3750
, ε = 3750
, envv′ =
γ = 50
79
1
3750 , envv = 50
1
1
γ = 20 , δ = 0, ε = 10 , envv′ = 0, envv = 0
1
1
γ = 250
, δ = 0, ε = 125
, envv′ = 0, envv = 0

m4_balanced_robust_fr_1_32_skewed.json
m4_balanced_robust_relaxed_1_20_bimodal.json
m4_balanced_robust_relaxed_3_64_asym.json
m4_balanced_robust_tight_1_64_highband20.json
m4_balanced_standard_relaxed_1_8_nonhungry.json

M4
M4
M4
M4
M4

1
1
d = 1, η = 32
< 16
, Rlb = 31, 12 off-edges
1
1
1
∈ ( 32
, 16
), Rlb = 19
d = 1, η = 20
3
1
1
d = 1, η = 64
∈ ( 32
, 16
), Rlb = 61
3
1
1
d = 1, η = 64
< 16
, Rlb = 63, Lmax = 5
1
3
, 16
), Rlb = 7
d = 0, η = 18 ∈ ( 16

0.956
1.237
1.106
3.670
1.049

m4b_necessity_uniform_1_4.json

M4b

0.157 afebb7733c0fbff1

m4b_sharp_5x4_d0_eta_3_16.json

M4b

m4b_sharp_5x4_d1_eta_1_16.json

M4b

m4b_sharp_5x4_d2_eta_0.json

M4b

K5,4 , d = 0, η = 14 , |S| = 1, |NG (S)| = 0 (unif.
fails)
3
K5,4 , d = 0, η = 16
, |S| = 2, |NG (S)| = 1
(sharp)
1
K5,4 , d = 1, η = 16 , |S| = 1, |NG (S)| = 1
(sharp)
K5,4 , d = 2, η = 0, |S| = 1, |NG (S)| = 2 (d = 2
imposs.)

m3_gamma_transfer_nonzero_highband20_g1_100.json M3

γ =

2.206 6ad4c547b4b61ec6
2.216 a42008159c61e6c6

81e553eb3554ec48
e04b36a945eea5ba
bdc81a61db0c5dd2
495b18a1bd58d73f
5d2ba1d8c592f935

0.152 8e04e5bea75d1495
0.143 0a794d1f4a0e3edb
0.141 982076554b10ac8c

[4] Aris Filos-Ratsikas, Alexandros Hollender, Mohamad Latifian, and Giannis Tyrovolas. Envy-free
cake-cutting for five agents. arXiv preprint arXiv:2611.33149, November 2026. Imperial College
London, Technical University of Munich, University of Edinburgh, and University of Oxford.
[5] Philip Hall. On representatives of subsets. Journal of the London Mathematical Society,
s1-10(1):26–30, 1935.
[6] Paul R. Halmos and Herbert E. Vaughan. The marriage problem. American Journal of
Mathematics, 72(1):214–215, 1950.
[7] Alexandros Hollender and Aviad Rubinstein. Envy-free cake-cutting for four agents. In
Proceedings of the 64th IEEE Annual Symposium on Foundations of Computer Science (FOCS),
pages 113–122, 2023.
[8] Walter Stromquist. How to cut a cake fairly. American Mathematical Monthly, 87(8):640–644,
1980.
[9] Walter Stromquist. Envy-free cake divisions cannot be found by finite protocols. Electronic
Journal of Combinatorics, 15(1):R11, 2008.
[10] Francis Edward Su. Rental harmony: Sperner’s lemma in fair division. American Mathematical
Monthly, 106(10):930–942, 1999.

15


A

Verbatim Formal Lean 4.36.0 Theorem Signatures

Below are the verbatim Lean 4.36.0 theorem signatures from lean/EnvyFreeFiveAgents.lean
(3,125 lines, zero imports beyond Init, compiled under -DwarningAsError=true, audited
by lean/AuditAxioms.lean with 50/50 theorems free of sorry, Classical.choice, and
Lean.ofReduceBool).
-- Section 2: Sharp Off-Edge Thresholds, Universal Sharpness, Pell Ties & Softmax
theorem balanced_weights_imply_d_hall_general
{n m d : Nat} (hm : 0 < m) (hmd : m + d <= n)
(G : BipGraph n m) (W : Fin n -> Fin m -> RatQ) (eta : RatQ)
(hbal : BalancedMatrix n m hm W) (hoff : OffEdgeBound G W eta)
(heta : forall (p : Nat) (hp : 0 < p) (hpm : p <= m),
RatQ.lt eta (hallThreshold n m d p hm hp (by omega))) :
RobustHallCondition G d
theorem balanced_weights_imply_hall_5x4
(G : BipGraph 5 4) (W : Fin 5 -> Fin 4 -> RatQ) (eta : RatQ)
(hbal : BalancedMatrix 5 4 (by omega) W) (hoff : OffEdgeBound G W eta)
(heta : RatQ.lt eta <3, 16, by omega>) : HallCondition G
theorem balanced_weights_imply_robust_hall_5x4
(G : BipGraph 5 4) (W : Fin 5 -> Fin 4 -> RatQ) (eta : RatQ)
(hbal : BalancedMatrix 5 4 (by omega) W) (hoff : OffEdgeBound G W eta)
(heta : RatQ.lt eta <1, 16, by omega>) : RobustHallCondition G 1
theorem filos_ratsikas_1_32_implies_robust_hall_5x4
(G : BipGraph 5 4) (W : Fin 5 -> Fin 4 -> RatQ)
(hbal : BalancedMatrix 5 4 (by omega) W)
(hoff : OffEdgeBound G W <1, 32, by omega>) : RobustHallCondition G 1
theorem sharpness_hall_5x4_at_3_16 :
BalancedMatrix 5 4 (by omega) sharpMatrixHall5x4 /\
OffEdgeBound sharpGraphHall5x4 sharpMatrixHall5x4 <3, 16, by omega> /\
Not (HallCondition sharpGraphHall5x4)
theorem sharpness_robust_hall_5x4_at_1_16 :
BalancedMatrix 5 4 (by omega) sharpMatrixRobust5x4 /\
OffEdgeBound sharpGraphRobust5x4 sharpMatrixRobust5x4 <1, 16, by omega> /\
Not (RobustHallCondition sharpGraphRobust5x4 1)
theorem uniform_matrix_fails_hall_5x4 :
BalancedMatrix 5 4 (by omega) uniformMatrix5x4 /\
Not (HallCondition isolatedPieceGraph5x4)
theorem sharpness_d_hall_general
(n m d p : Nat) (hm : 0 < m) (hmn : m < n) (hd : d <= 1)
(hp : 0 < p) (hpm : p <= m) :
BalancedMatrix n m hm (blockSharpMatrix n m d p hm hp (by omega)) /\
OffEdgeBound (blockSharpGraph n m d p)
(blockSharpMatrix n m d p hm hp (by omega))
(hallThreshold n m d p hm hp (by omega)) /\
Not (RobustHallCondition (blockSharpGraph n m d p) d)
theorem two_fault_robust_impossible_at_eta_zero (n : Nat) (hn : 3 <= n) :
BalancedMatrix n (n - 1) (by omega) (twoFaultMatrix n hn) /\
OffEdgeBound (twoFaultGraph n) (twoFaultMatrix n hn) RatQ.zero /\
Not (RobustHallCondition (twoFaultGraph n) 2)
theorem hall_minimizer_discrete_diff
(n p : Nat) (hn : 2 <= n) (hp : 1 <= p) (hpn : p + 1 <= n - 1) :
RatQ.le (hallThreshold n (n - 1) 0 p ..)
(hallThreshold n (n - 1) 0 (p + 1) ..) <->
n * (n - 1) <= p * p + (2 * n - 1) * p

16


theorem negative_pell_tie_characterization (n p : Nat) (hn : 2 <= n) :
p * p + (2 * n - 1) * p = n * (n - 1) <->
(2 * p + 2 * n - 1) * (2 * p + 2 * n - 1) + 1 =
2 * (2 * n - 1) * (2 * n - 1)
theorem robust_hall_threshold_min_at_p1
(n p : Nat) (hn : 2 <= n) (hp : 1 <= p) (hpm : p <= n - 1) :
RatQ.le <1, (n - 1) * (n - 1), ..> (hallThreshold n (n - 1) 1 p ..)
theorem softmax_logistic_off_edge_bound
{m : Nat} (e : Fin m -> RatQ) (j kstar : Fin m) (R : RatQ)
(hne : j != kstar) (hnn : forall k, RatQ.le RatQ.zero (e k))
(hfav : RatQ.le (RatQ.mul R (e j)) (e kstar)) :
RatQ.le (RatQ.mul (RatQ.add R RatQ.one) (e j)) (RatQ.sumFin e)
-- Section 3: Constructive Hall’s Marriage, Connectivity & Spanning Trees
theorem hall_marriage_general {n m : Nat} (G : BipGraph n m)
(hHall : HallCondition G) :
exists M : Fin m -> Fin n,
(forall j1 j2, M j1 = M j2 -> j1 = j2) /\ (forall j, G (M j) j = true)
theorem robust_hall_implies_departing_matchings {n m : Nat}
(G : BipGraph n m) (hRob : RobustHallCondition G 1) (i_dep : Fin n) :
exists M : Fin m -> Fin n,
(forall j1 j2, M j1 = M j2 -> j1 = j2) /\
(forall j, M j != i_dep) /\ (forall j, G (M j) j = true)
theorem balanced_weights_imply_all_departing_matchings_5x4
(G : BipGraph 5 4) (W : Fin 5 -> Fin 4 -> RatQ) (eta : RatQ)
(hbal : BalancedMatrix 5 4 (by omega) W) (hoff : OffEdgeBound G W eta)
(heta : RatQ.lt eta <1, 16, by omega>) (i_dep : Fin 5) :
exists M : Fin 4 -> Fin 5,
(forall j1 j2, M j1 = M j2 -> j1 = j2) /\
(forall j, M j != i_dep) /\ (forall j, G (M j) j = true)
theorem robust_hall_implies_connected {n : Nat} (hn : 2 <= n)
(G : BipGraph n (n - 1)) (hRob : RobustHallCondition G 1)
(hdeg : forall i : Fin n, exists j : Fin (n - 1), G i j = true)
(inA : Fin n -> Bool) (inB : Fin (n - 1) -> Bool)
(htrue : (exists i, inA i = true) \/ (exists j, inB j = true))
(hfalse : (exists i, inA i = false) \/ (exists j, inB j = false)) :
exists (i : Fin n) (j : Fin (n - 1)), G i j = true /\ inA i != inB j
theorem spanning_tree_connected {G : BipGraph 5 4}
{E : List (Fin 5 x Fin 4)} {par : Fin 9 -> Fin 9} {dep : Fin 9 -> Nat}
(hT : RootedSpanningTree5x4 G E par dep) (v : Fin 9) :
ReachableIn E v <0, by omega>
theorem spanning_tree_acyclic {G : BipGraph 5 4}
{E : List (Fin 5 x Fin 4)} {par : Fin 9 -> Fin 9} {dep : Fin 9 -> Nat}
(hT : RootedSpanningTree5x4 G E par dep) {k : Nat} (hk : 3 <= k)
(cyc : Fin k -> Fin 9) (hinj : forall a b, cyc a = cyc b -> a = b)
(hedges : forall a, isUndirEdge E (cyc a) (cyc <(a+1) % k, ..>) = true) :
False
-- Section 4: Normalized Valuations, eps-Proportionality & Protocol Lemmas
theorem eps_ef_implies_eps_prop_5 (V : Fin 5 -> NormalizedVal)
(alloc : ContigAlloc5) (eps : RatQ) (hef : IsContiguousEpsEF V alloc eps)
(i : Fin 5) :
RatQ.le RatQ.one (RatQ.add
(RatQ.mul (RatQ.ofNat 5) (pieceVal (V i) alloc (alloc.assign i)))
(RatQ.mul (RatQ.ofNat 4) eps))
theorem gamma_hungry_envy_transfer (V V’ : Fin 5 -> NormalizedVal)

17


(alloc : ContigAlloc5) (delta gamma : RatQ)
(hpert : forall i j,
RatQ.le (RatQ.sub (pieceVal (V i) alloc j) gamma) (pieceVal (V’ i) alloc j) /\
RatQ.le (pieceVal (V’ i) alloc j) (RatQ.add (pieceVal (V i) alloc j) gamma))
(hef’ : IsContiguousEpsEF V’ alloc delta) :
IsContiguousEpsEF V alloc (RatQ.add delta (RatQ.add gamma gamma))
theorem lemma42_3delta_robust_extension (V : Fin 5 -> NormalizedVal)
(A A’ : AnchorTuple) (delta : RatQ)
(hpert : forall (i : Fin 5) (j : Fin 4),
RatQ.le (RatQ.sub vA delta) vA’ /\ RatQ.le vA’ (RatQ.add vA delta))
(hRob : RobustHallCondition (anchorFavGraph V A delta) 1) :
RobustHallCondition (anchorFavGraph V A’ (delta + delta + delta)) 1
theorem lemma44_complete_eps_ef (V : Fin 5 -> NormalizedVal)
(alloc : ContigAlloc5) (delta eps : RatQ) (dep_agent g_idx : Fin 5)
(hde : RatQ.le delta eps) (hdep_assign : alloc.assign dep_agent = g_idx)
(hdep_ef : ...) (hmatch_anchor : ...) (hmatch_gap : ...) :
IsContiguousEpsEF V alloc eps
-- Section 5: Sound Executable Checkers & Direct Kernel Replays (decide)
theorem checkCompleteEF_sound (V : Fin 5 -> NormalizedVal)
(alloc : ContigAlloc5) (eps : RatQ)
(hok : checkCompleteEF V alloc eps = true) : IsContiguousEpsEF V alloc eps
theorem checkBalancedRobustHall5x4_sound (G : BipGraph 5 4)
(W : Fin 5 -> Fin 4 -> RatQ) (eta : RatQ)
(hok : checkBalancedRobustHall5x4 G W eta = true) :
RobustHallCondition G 1 /\ (forall i_dep : Fin 5, exists M : Fin 4 -> Fin 5, ...)
theorem checkRootedSpanningTree5x4_sound (G : BipGraph 5 4)
(E : List (Fin 5 x Fin 4)) (par : Fin 9 -> Fin 9) (dep : Fin 9 -> Nat)
(hok : checkRootedSpanningTree5x4 G E par dep = true) :
RootedSpanningTree5x4 G E par dep
theorem replay_asym_peaks_complete_ef :
IsContiguousEpsEF asymPeaksVals asymPeaksAlloc RatQ.zero /\ (forall i, 5*v_i >= 1)
theorem replay_asym_mode4_balanced_relaxed_3_64 :
RobustHallCondition asymGDelta 1 /\ (forall i_dep, exists M, ...)
theorem replay_asym_spanning_tree_connected_acyclic :
RootedSpanningTree5x4 asymGDelta asymTreeEdges asymTreePar asymTreeDep /\
(forall v : Fin 9, ReachableIn asymTreeEdges v <0, by omega>)
theorem replay_nonhungry_nonzero_gamma_transfer :
IsContiguousEpsEF nonhungryHungryVals nonhungryTransferAlloc (mkQ 79 3750) /\
IsContiguousEpsEF nonhungryBaseVals nonhungryTransferAlloc (mkQ 229 3750) /\
(forall i : Fin 5, 1 <= 5*v_i(A_i) + 4*(229/3750)) /\
RatQ.lt RatQ.zero (v_0(P_1) - v_0(P_0))

(Note: ASCII arrows ->, angle brackets <...>, and shorthand .. are used only to avoid
Unicode/line-wrap artifacts in the verbatim display; exact UTF-8 source declarations reside
in lean/EnvyFreeFiveAgents.lean. The remaining 9 audited RatQ algebra lemmas, 7 bandevaluation lemmas, anchor_length_conservation, and hall_implies_matching_5x4 are listed in
lean/AuditAxioms.lean.)

B

Complete Verbatim Benchmark Valuation Tables

For full self-containment, Tables 4 and 5 record every breakpoint tk , normalized band density di,k ,
and Lipschitz constant Li = maxk di,k for all five strictly unit-normalized benchmarks (vi ([0, 1]) =
P
k di,k (tk+1 − tk ) = 1 for every agent i ∈ {0, 1, 2, 3, 4}).
18


Table 4: Exact normalized valuation densities for Benchmarks 1–4. Every agent row satisfies
PK−1
k=0 di,k (tk+1 − tk ) = 1 identically.
Benchmark & Breakpoints t0 , . . . , tK

Agent

Band Densities di,0 , . . . , di,K−1

1. asym_peaks_5band
t = [0, 1/5, 2/5, 3/5, 4/5, 1]
(K = 5, uniform width 1/5)

i=0
i=1
i=2
i=3
i=4

12/5, 6/5, 4/5, 2/5, 1/5
3/5, 13/5, 1, 3/5, 1/5
2/5, 4/5, 13/5, 4/5, 2/5
1/5, 3/5, 1, 12/5, 4/5
2/5, 2/5, 3/5, 6/5, 12/5

12/5
13/5
13/5
12/5
12/5

2. bimodal_conflict_6band
t = [0, 1/6, 1/3, 1/2, 2/3, 5/6, 1]
(K = 6, uniform width 1/6,
mirror-symmetric under x 7→ 1 − x)

i=0
i=1
i=2
i=3
i=4

5/2, 3/2, 1/2, 1/2, 1/2, 1/2
1/2, 1/2, 5/2, 3/2, 1/2, 1/2
1/4, 3/4, 2, 2, 3/4, 1/4
1/2, 1/2, 3/2, 5/2, 1/2, 1/2
1/2, 1/2, 1/2, 1/2, 3/2, 5/2

5/2
5/2
2
5/2
5/2

3. skewed_nonuniform_4band
t = [0, 1/8, 3/8, 3/4, 1]
(K = 4, widths 1/8, 1/4, 3/8, 1/4)

i=0
i=1
i=2
i=3
i=4

3, 1, 2/3, 1/2
1, 2, 2/3, 1/2
1/2, 1, 4/3, 3/4
1/2, 1/2, 5/3, 3/4
1/2, 1/2, 1/3, 11/4

3
2
4/3
5/3
11/4

4. nonhungry_zeros_5band
t = [0, 1/5, 2/5, 3/5, 4/5, 1]
(K = 5, uniform width 1/5,
non-hungry zero-density blocks)

i=0
i=1
i=2
i=3
i=4

3, 2, 0, 0, 0
0, 3, 2, 0, 0
0, 1, 3, 1, 0
0, 0, 2, 3, 0
0, 0, 0, 2, 3

Li

3
3
3
3
3

Table 5: Exact normalized valuation densities for Benchmark 5 (highband_stress_20band).
Breakpoints are uniform tk = k/20 (k = 0, . . . , 20, width 1/20). Every row sums to 20, so
P19
1
k=0 di,k · 20 = 1 identically.
Agent d0 d1 d2 d3 d4 d5 d6 d7 d8 d9 d10 d11 d12 d13 d14 d15 d16 d17 d18 d19 Li
i=0
i=1
i=2
i=3
i=4

5
1
0
0
0

4
2
0
0
0

3
4
1
0
0

2
5
1
0
0

1
3
2
0
0

0
2
3
1
0

0
1
4
1
0

1
0
3
2
0

2
0
2
3
0

1
1
1
4
0

0
1
1
3
1

19

0
0
1
2
1

0
0
1
2
2

0
0
0
1
2

1
0
0
1
3

0
0
0
0
4

0
0
0
0
3

0
0
0
0
2

0
0
0
0
1

0
0
0
0
1

5
5
4
4
4
