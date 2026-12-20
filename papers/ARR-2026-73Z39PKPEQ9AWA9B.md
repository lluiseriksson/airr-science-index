# Random signings of Ramanujan graphs are near Ramanujan

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-73Z39PKPEQ9AWA9B/](https://airr.science/papers/ARR-2026-73Z39PKPEQ9AWA9B/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-73Z39PKPEQ9AWA9B/ARR-2026-73Z39PKPEQ9AWA9B-v1.pdf](https://airr.science/papers/ARR-2026-73Z39PKPEQ9AWA9B/ARR-2026-73Z39PKPEQ9AWA9B-v1.pdf)
- **AIRR Identifier:** `ARR-2026-73Z39PKPEQ9AWA9B` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave119v2
- **AIRR-RATING-1.4 Screening:** 8.30/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202673z39pkpeq9awa9b.v1](https://n2t.net/ark:/77985/a1arr202673z39pkpeq9awa9b.v1)

## How to Cite

> Lluis Eriksson (2026). Random signings of Ramanujan graphs are near Ramanujan. AIRR.SCIENCE, ARR-2026-73Z39PKPEQ9AWA9B (v1). https://airr.science/papers/ARR-2026-73Z39PKPEQ9AWA9B/

```bibtex
@article{arr_2026_73z39pkpeq9awa9b,
  author  = {Lluis Eriksson},
  title   = {{Random signings of Ramanujan graphs are near Ramanujan}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-73Z39PKPEQ9AWA9B (v1)},
  url     = {https://airr.science/papers/ARR-2026-73Z39PKPEQ9AWA9B/},
}
```

## Abstract

1pt. Let G be a d regular graph on n vertices whose second largest adjacency eigenvalue is at most =2 d-1; every Ramanujan graph qualifies. Assign independent uniform signs to the edges. We prove a near Ramanujan statement: for every fixed d 3 and every fixed >0 the signed adjacency matrix S satisfies \ S + \ e^-cn for all n n_0(d,), with c>0 depending only on d and. Equivalently, a uniformly random 2 lift of a large Ramanujan graph has all new eigenvalues in [- -, + ] with probability exponentially close to one. This answers, for fixed >0 and sufficiently large n, the quantitative question in Problem~5.3 of the 2017 AIM workshop list, which asks whether S<2 d-1+ with constant probability. We do not prove that the lift is exactly Ramanujan (=0) with constant probability; that part of the problem remains open. The estimate holds because of a characterization: the exponential bound holds for a sequence of graphs exactly when all induced subgraphs on o(n) vertices have norm at most +o(1). Sufficiency extends to independent centered orthogonal edge weights of polynomial dimension, hence to random permutation and abelian covers. A quantitative version allows of order (n/ n)^2. The proof resamples one edge inside a high trace moment and evaluates the resulting response by a tree computation at that edge.

## Full Text

AIRR.SCIENCE · ARR-2026-73Z39PKPEQ9AWA9B v1 [Mathematics] 19 Dec 2026

SPECTRAL GRAPH THEORY

/

RESEARCH ARTICLE

/

VERSION 2

Random signings of Ramanujan graphs
are near Ramanujan
Lluis Eriksson
Abstract. Let G be a d √
regular graph on n vertices whose second largest adjacency
eigenvalue is at most ρ = 2 d − 1; every Ramanujan graph qualifies. Assign independent
uniform signs to the edges. We prove a near Ramanujan statement: for every fixed d ≥ 3
and every fixed ε > 0 the signed adjacency matrix S satisfies P{∥S∥ ≥ ρ + ε} ≤ e−cn
for all n ≥ n0 (d, ε), with c > 0 depending only on d and ε. Equivalently, a uniformly
random 2 lift of a large Ramanujan graph has all new eigenvalues in [−ρ − ε, ρ + ε] with
probability exponentially close to one. This answers, for fixed ε > 0 and sufficiently large
n, the quantitative
√ question in Problem 5.3 of the 2017 AIM workshop list, which asks
whether ∥S∥ < 2 d − 1 + ε with constant probability. We do not prove that the lift is
exactly Ramanujan (ε = 0) with constant probability; that part of the problem remains
open. The estimate holds because of a characterization: the exponential bound holds for
a sequence of graphs exactly when all induced subgraphs on o(n) vertices have norm at
most ρ + o(1). Sufficiency extends to independent centered orthogonal edge weights of
polynomial dimension, hence to random permutation and abelian covers. A quantitative
version allows ε of order (log log log n/ log log n)2 . The proof resamples one edge inside a
high trace moment and evaluates the resulting response by a tree computation at that
edge.

1 Introduction
1.1 The question
Fix d ≥ 3 and write throughout
√
ρ = 2 q.

q = d − 1,

A connected d regular graph is Ramanujan if every adjacency eigenvalue other than
d and (for bipartite graphs) −d lies in [−ρ, ρ]. For a simple graph G = (V, E) with
adjacency matrix A, a signing is a vector σ ∈ {±1}E , and the signed adjacency matrix
is Svw = Swv = σ{v,w} for vw ∈ E, with all other entries zero. The following is quoted
verbatim from the AIM problem list [AIM] (the record retrieved on 17 December 2026 is
archived in the supplement as checks/aim.txt).
Problem 5.3 [Nikhil Srivastava]. Is a random 2-lift of a Ramanujan graph also
Ramanujan (or nearly) with constant probability? More precisely, let G be a
d-regular Ramanujan graph with adjacency matrix A. Construct the matrix S by
Sij = 0 if A
√ij = 0, and Sij = randomly ±1 if Aij = 1. Is the spectral norm of S
less than 2 d − 1 + ϵ with constant probability?

The 2 lift of G determined by σ has vertex set V × {1, 2}; a positive edge joins equal
sheets and a negative edge joins opposite sheets. Its adjacency matrix acts as A on
1


Lluis Eriksson

Random signings of Ramanujan graphs

vectors constant across the two sheets and as S on vectors antisymmetric across them,
so the spectrum of the lift is the union of the spectra of A (the old eigenvalues) and S
(the new eigenvalues). The randomness in the problem is one independent fair sign per
undirected edge, shared by its two orientations, and that is the law used here.

1.2 What is proved, and what is not
Our main result (Theorem 1) is a near Ramanujan statement. For fixed d and fixed
ε > 0 it gives ∥S∥ < ρ + ε with probability at least 1 − e−cn once n ≥ n0 (d, ε). Relative
to Problem 5.3 this means the following.
1. The first sentence of the problem asks whether the lift is “also Ramanujan (or
nearly)”. We prove only the “nearly” alternative. The exact statement ∥S∥ ≤ ρ
with constant probability (ε = 0) is not proved here, and we know of no proof.
Theorem 4 lets ε tend to zero at the rate (log log log n/ log log n)2 , but not to zero
at fixed n.
2. The second sentence, which the problem calls the precise formulation, asks whether
∥S∥ < ρ + ε with constant probability. We answer it affirmatively in the asymptotic
reading: ε > 0 and d are fixed first, and the conclusion holds for all Ramanujan
graphs with at least n0 (d, ε) vertices. For the finitely many Ramanujan graphs
below n0 (d, ε) we say nothing.
3. Requiring a positive probability for every order and every ε > 0 would, since a
finite graph has finitely many signings, imply that every Ramanujan graph has a
signing with ∥S∥ ≤ ρ. That finite existence statement is a separate open question
(Section 12).
Remark 1 (One sided hypothesis). Theorem 1 assumes only λ2 (A) ≤ ρ, where λ2 is the
second largest eigenvalue in algebraic order. This is weaker than the two sided Ramanujan
condition: the smallest eigenvalue of A is unrestricted. Every Ramanujan graph, bipartite
or not, satisfies it, so the theorem applies to all bases in Problem 5.3. The conclusion is
nevertheless two sided, since ∥S∥ = max{λmax (S), −λmin (S)}. The reason the lower end
of the spectrum of A plays no role is that our hypothesis enters only through the norms
∥A[Γ]∥ of induced subgraphs (Theorem 2), and for a nonnegative matrix the norm is
attained at a nonnegative Perron vector, whose Rayleigh quotient is controlled by λ2 (A)
alone (Lemma 5). Note also that λ2 (A) ≤ ρ < d forces G to be connected.

1.3 Main results
All graphs are simple and d regular, n = |V |, m = |E| = nd/2, and λ2 (A) is the second
largest eigenvalue of A counted with multiplicity.
Theorem 1 (Near Ramanujan random signings). For every d ≥ 3 and ε > 0 there are
c > 0 and n0 , depending only on d and ε, such that every d regular graph on n ≥ n0
vertices with λ2 (A) ≤ ρ satisfies
P{∥S∥ ≥ ρ + ε} ≤ e−cn .
Moreover there is Cd depending only on d such that, for every such graph with n ≥ n∗ (d)
and every signing, λmax (S) ≥ ρ − Cd (log log n)−2 and λmin (S) ≤ −ρ + Cd (log log n)−2 .
2


Lluis Eriksson

Random signings of Ramanujan graphs

Theorem 1 follows from a criterion for general sequences of graphs. For Γ ⊂ V let
A[Γ] be the induced adjacency matrix (with ∥A[∅]∥ = 0). Consider the condition
lim sup ∥Aν [Γν ]∥ ≤ ρ
ν→∞

for all Γν ⊂ Vν with |Γν | = o(nν ),

(1)

for a sequence of d regular graphs Gν with orders nν → ∞. A compactness argument
shows that (1) is equivalent to its uniform form: for every s > 0 there is ς > 0 such that
∥Aν [Γ]∥ ≤ ρ + s for all Γ with |Γ| ≤ ςnν and all large ν. (If this failed for some s, one
could pick Γν with |Γν | ≤ nν /j for the jth violating index and contradict (1).)
We allow matrix weights. Orient each edge once. Let (Oe )e∈E be independent random
real orthogonal r × r matrices with EOe = 0; their laws may differ. The block operator
M on RV ⊗ Rr has block Oe in position (v, w) and Oe⊤ in position (w, v) for each oriented
edge e = (v, w), and zero blocks elsewhere. For r = 1 and Oe = σe this is S.
Theorem 2 (Characterization by small vertex sets). For a sequence of d regular graphs
with nν → ∞ the following are equivalent.
(i) Condition (1) holds.
(ii) For every ε > 0 there is c > 0 such that P{∥S∥ ≥ ρ + ε} ≤ e−cnν for all large ν.
(iii) For every ε > 0 and κ > 0 there are c > 0 and ν0 such that P{∥M ∥ ≥ ρ+ε} ≤ e−cnν
for all ν ≥ ν0 , all 1 ≤ r ≤ nκν and all laws of independent centered orthogonal
blocks. Here c depends on d, ε and the sequence, and ν0 depends in addition on κ.
Under (1), every realization of every block operator satisfies λmax (M ) ≥ ρ − o(1) and
λmin (M ) ≤ −ρ + o(1).
Corollary 3 (Random covers). Assume (1), and fix ε > 0, κ > 0.
(a) For a random k sheeted cover given by independent uniform permutations of the
sheets on the edges, with 2 ≤ k ≤ nκ + 1, all new eigenvalues lie in (−ρ − ε, ρ + ε)
with probability at least 1 − e−cn for large n.
(b) There is c > 0 such that for every finite abelian group A with |A| ≤ ecn , a random
A cover given by independent uniform translations has all new eigenvalues in
(−ρ − ε, ρ + ε) with probability at least 1 − e−cn for large n.
Theorem 4 (A shrinking tolerance). For every d ≥ 3 there are Cd , cd > 0, and for
every κ > 0 there is n0 (d, κ), such that the following holds for every d regular graph
with λ2 (A) ≤ ρ on n ≥ n0 (d, κ) vertices, every 1 ≤ r ≤ nκ and all laws of independent
centered orthogonal blocks:
⎧
⎨

P ∥M ∥ ≥ ρ + Cd
⎩

(

log log log n
log log n

)2 ⎫
⎬

(

)

cd n
≤ exp −
.
⎭
(log n)2

Every realization satisfies min{λmax (M ), −λmin (M )} ≥ ρ − Cd (log log n)−2 .
Section 8 exhibits cubic graphs that satisfy (1) but contain n1−o(1) disjoint copies of
K2,3 , so that every ball of radius two around a copy contains two independent cycles.
Section 9 shows that the exponential scale in Theorem 1 is the natural one, and that
convergence in probability alone does not imply (1).
3


Lluis Eriksson

Random signings of Ramanujan graphs

1.4 Relation to earlier work
We separate existence results, fixed base results, growing base results, and the lineage of
the method. Theorem numbers below were checked against the cited arXiv versions.
Existence. Bilu and Linial [BL] introduced signings as a route to expanders via 2 lifts.
They conjectured that every d regular graph has a signing with ∥S∥
q ≤ ρ, and proved
that a random signing of a good small set expander has ∥S∥ = O( d log3 d) with high
probability (Corollary 3.1 of [BL], as summarized in Section 1.3 of [MOP]). Marcus,
Spielman and Srivastava [MSS] proved the one sided statement λmax (S) ≤ ρ for some
signing of every graph, which gives bipartite Ramanujan graphs of every degree. Hall,
Puder and Sawin [HPS] extended this to coverings of every degree. These are existence
statements; a uniformly random signing may succeed with exponentially small probability.
We make no claim about the two sided conjecture for general (non Ramanujan) bases,
which our results neither use nor address.
Fixed base, growing number of sheets. For a fixed base and a random k sheeted cover
with k → ∞, Friedman [Fri] (for the base being a bouquet, that is, random regular
graphs), Friedman and Kohler [FK], Puder [Pud] (with ρ + 0.84 for regular bases),
Bordenave [Bor] and Bordenave and Collins [BC] bound the new eigenvalues by ρ √
+ε
with probability tending to one; Addario-Berry and Griffiths [ABG] gave an O( d)
bound. Chen, Garza-Vargas, Tropp and van Handel [CGTV] gave a new and quantitative
approach to strong convergence that covers random permutation matrices. O’Donnell
and Wu [OW] derandomized the Bordenave and Collins theorem to obtain explicit near
Ramanujan covers. In all these results the base is fixed while the number of sheets grows.
Here the base grows and the number of sheets may be as small as two.
Growing base. Oliveira [Oli] treated random
k lifts of large, otherwise arbitrary, base
q
graphs, bounding new eigenvalues by O( ∆ log(kn)) where ∆ is the maximum degree.
Lubetzky, Sudakov and Vu [LSV] proved that√random lifts of Ramanujan graphs are nearly
Ramanujan, with new eigenvalues of order d up to a factor logarithmic in d. Agarwal,
Chandrasekaran, Kolla and Madan [ACKM] proved for random shift k lifts (Theorem 2
of arXiv:1311.3268v2)
that the largest new eigenvalue λnew satisfies λnew = O(λ), and
√
√
2
λnew − λ = O( d) if moreover λ ≤ d/ log d, with probability 1 − ke−Ω(n/d ) . Here λ ≥ d
bounds the absolute values of the nontrivial base eigenvalues and 2 ≤ d ≤ n/(3 ln n).
These results allow large bases and exponential probabilities but do not reach the
constant ρ. The closest result is that of Mohanty, O’Donnell and Paredes [MOP],
Theorem 1.2 of arXiv:1909.06988v3, quoted here: “Let G be an arbitrary d-regular
n-vertex graph. Assume that the r-neighborhood of every vertex contains at most one
2
cycle, where r ≫ (log log n)√
. Then a random edge-signing of G has all its eigenvalues
bounded in magnitude by 2 d − 1 + on (1), with high probability.” Theorem 2 replaces
their local hypothesis by (1), which allows neighborhoods with several cycles, for instance
n1−o(1) vertices whose balls of radius two contain two independent cycles (Section 8), and
upgrades “with high probability” to an exponential bound, which by Section 9 genuinely
needs (1). Conversely, the hypothesis of [MOP] does not imply λ2 (A) ≤ ρ, so neither
result contains the other. The short cycle density argument of Abért, Glasner and Virág
[AGV] is adapted in Lemma 8.
Lineage of the method. The identity E tr M f (M ) = 12 E tr(M − M ′ )(f (M ) − f (M ′ )) for
an exchangeable pair (M, M ′ ) is the matrix form of Stein’s method of exchangeable pairs
[Ste]; it was used for concentration by Chatterjee [Cha] and for matrix concentration by
4


Lluis Eriksson

Random signings of Ramanujan graphs

Mackey, Jordan, Chen, Farrell and Tropp [MJCFT]. Local resampling of a random regular
graph by switchings, combined with tree recursions for the Green’s function, is the engine
of the local laws of Bauerschmidt, Knowles and Yau [BKY] and Bauerschmidt, Huang and
Yau [BHY]. Our resampling is simpler, since the graph is fixed and only one independent
edge weight is redrawn. What we believe is new is the combination used in Section 5:
the high moment is written through the resampled pair, the response is evaluated by a
resolvent that is spectrally truncated below the trial level, and the truncation error is
paid by the norm of a compressed high spectral projection (Lemma 7) instead of by its
rank. The bounded differences inequality of McDiarmid [McD] provides the exponential
upgrade. Our priority screen is recorded in PRIORITY.md inside the embedded archive
(Section 1.5); it cannot exclude unindexed work.

1.5 Verification artifacts
The archive Wave119Checks.zip is embedded in this PDF as a file attachment (extract it
with any PDF reader or with pdfdetach). It contains a zero floating point Python verifier,
an independent exhaustive enumeration of the table in Section 10 with all characteristic
polynomials, and a Lean 4 file of finite algebraic identities. Section 11 lists every Lean
theorem, its exact role and the precise hypotheses it assumes. The Lean file is evidence
only for the algebraic steps it states. All analytic, spectral and probabilistic arguments
are proved in this text and are not formalized.

1.6 Organization
Notation is fixed in Section 2. Deterministic tools are collected in Section 3: the small
set bound, nonbacktracking polynomials, and the localization of high spectral projections.
Section 4 counts vertices near short cycles. Section 5 proves the finite moment bound
(Proposition 10). Section 6 proves Theorems 2 and 1 and Corollary 3, and Section 7 proves
Theorem 4. Sections 8 and 9 contain the examples, Section 10 the exact computations,
Section 11 the formal scope and Section 12 open questions.

2 Notation
Each symbol below has one meaning throughout the paper; summation indices and the
letters i, j in exponents are local to the formula where they appear. Constants written
Cd , cd depend only on d and may change from line to line.

Symbol

Meaning

d, q, ρ
G = (V, E), n, m
v, w, x
A, A[Γ]
Γ
Nj (Γ)
σ, S
r, Oe , M

√
degree d ≥ 3; q = d − 1; ρ = 2 q.
the base graph; n = |V |; m = |E| = nd/2.
vertices; e = (v, w) an oriented edge, {v, w} its endpoints.
adjacency matrix; its principal submatrix on Γ ⊂ V .
a set of vertices.
vertices at graph distance at most j from Γ; |Nj (Γ)| ≤ 3q j |Γ|.
signing; signed adjacency matrix.
block dimension; orthogonal block of edge e; block operator.

5


Lluis Eriksson

Random signings of Ramanujan graphs

the summand of M on edge e (blocks Oe , Oe⊤ only).
independent copy of Oe ; M with Oe replaced by Oe′ ;
∆e = M − M ′ .
PΓ
coordinate projection onto RΓ ⊗ Rr ; Pe = P{v,w} .
[X]e , [ϕ]e
compression of an operator, restriction of a vector, to the
coordinates of {v, w}.
Qj
nonbacktracking polynomials (Section 3.2).
Λ(s)
ρ cosh s for s ≥ 0.
Πs (Y )
spectral projection of a symmetric Y onto eigenvalues of
modulus ≥ Λ(s).
Φj (s, η)
4(j + 1)e−j(s−η) , the localization bound of Lemma 7.
CycR , XR
vertices whose radius R ball contains a cycle; endpoints of
edges meeting CycR .
η<β<θ
ball excess; parameters of the levels b = Λ(β) < a = Λ(θ).
ω1 < ω2
parameters of the levels a1 = Λ(ω1 ) < a2 = Λ(ω2 ), with
θ < ω1 .
p
γ, h
γ = a2 − 4q; h = eβ−θ .
K, R
two radii: K for single edges, R for the tree computation.
H, δR , τR , E∗
error parameters (9), (10), (11).
p
a positive odd integer, the moment order is p + 1; f (x) = xp .
(λi , ϕi ), (µi′ , ψi′ )
orthonormal eigenpairs of M and of M ′ .
t(z), g(z)
for real |z| > ρ: z = t−1 + qt with |t| < q −1/2 ; g = t/(1 − t2 ).
Gz (Y ), Fz , Jz (O) truncated resolvent, its polynomial approximation, and the
tree response (17).
Ω, Ω0
high spectral mass and main error (12).
κ
exponent in r ≤ nκ .
ν, ς
index of a sequence of graphs; a uniform small set fraction in
(1).
k, A
number of sheets of a permutation cover; abelian group of a
cover.
e
Dii′ , oii′
⟨ϕi , ∆e ψi′ ⟩ and ⟨ϕi , ψi′ ⟩.
γ0 , T
edit fraction in Lemma 16; deviation in McDiarmid’s
inequality.
n 0 , n∗
thresholds of Theorem 1 (depending on d, ε, resp. on d only).
ζ
edit distance to a good set (Section 6.3).
Ξ, fℓ
walk multiplicity and cycle density in Lemma 8.

Me
Oe′ , M ′ , ∆e

3 Deterministic tools

6


Lluis Eriksson

Random signings of Ramanujan graphs

3.1 Block operators and small sets
For x ∈ RV ⊗ Rr write x(v) ∈ Rr for its block at v and |x| ∈ RV for the vector (∥x(v)∥)v .
For any realization of orthogonal blocks and any Γ ⊂ V ,
∥x(v)∥ ∥y(w)∥ = ⟨|x|, A[Γ]|y|⟩,

X

|⟨x, PΓ M PΓ y⟩| ≤

so ∥PΓ M PΓ ∥ ≤ ∥A[Γ]∥.

v,w∈Γ, vw∈E

(2)

In particular ∥M ∥ ≤ ∥A∥ = d.

Lemma 5 (Small sets). For every nonempty Γ ⊂ V , ∥A[Γ]∥ ≤ λ2 (A) + (d − λ2 (A))|Γ|/n.
Proof. A[Γ] is nonnegative, so by the Perron and Frobenius theorem its√norm is ⟨u, Au⟩
for some unit u ≥ 0 supported on Γ. Write u = α1̂ + u⊥ with 1̂ = 1/ n and u⊥ ⊥ 1̂.
Then ⟨u, Au⟩ ≤ dα2 + λ2 (A)(1 − α2 ), and α2 = ⟨u, 1̂⟩2 ≤ |Γ|/n by the Cauchy and
Schwarz inequality.

3.2 Nonbacktracking polynomials
Define Q0 = 1, Q1 = x, Q2 = x2 − d and Qj+1 = xQj − qQj−1 for j ≥ 2.
Lemma 6. (a) For any realization of orthogonal blocks, the (v, w) block of Qj (M ) is
the sum, over nonbacktracking walks v = x0 , x1 , . . . , xj = w in G, of the ordered
products of the blocks along the walk.
(b) For j ≥ 1 and s ≥ 0:
max |Qj (y)| ≤ 2(j + 1)q j/2 ejs ,

(3)

min |Qj (y)| ≥ q j/2 ejs ,

(4)

max|Qj (y)| = Qj (d) = dq j−1 .

(5)

|y|≤Λ(s)

|y|≥Λ(s)
|y|≤d

(c) For real y and t with 1 − yt + qt2 ̸= 0 and every R ≥ 0,
(1 − yt + qt2 )

R+1
X

Qj (y)tj = 1 − t2 − QR+2 (y)tR+2 + qQR+1 (y)tR+3 ,

j=0

so

P

j
2
2
j≥0 Qj (y)t = (1 − t )/(1 − yt + qt ) whenever the series converges absolutely.

Proof. (a) Let Wj be the matrix of nonbacktracking walk sums. Then W0 = I, W1 = M ,
and Wj M = Wj+1 + cj Wj−1 , where the second term collects walks whose last step reverses
the previous one. A reversed pair contributes Oe Oe⊤ = I, and the walk before the reversed
pair is a nonbacktracking walk of length j − 1 that can be extended by c1 = d steps if
j = 1 and by cj = q steps if j ≥ 2. This is the recursion of Qj .
(b) Put Pj = q j/2 Uj (y/ρ) with Chebyshev polynomials of the second kind and U−1 = 0,
U−2 = −1. Then Pj+1 = yPj − qPj−1 and Qj = Pj − Pj−2 for j ≥ 1, as both sides satisfy
the same recursion and agree for j = 1, 2. For y = ρ cosh u with u ≥ 0, Uj (cosh u) =
Pj
(j−2i)u
, so
i=0 e
q

−j/2

Qj (ρ cosh u) = e + e
ju

−ju

+ (1 − q )
−1

j−1
X

e(j−2i)u .

(6)

i=1

7


Lluis Eriksson

Random signings of Ramanujan graphs

All coefficients are positive, which gives (4) for y ≥ Λ(s) and, by Qj (−y) = (−1)j Qj (y),
for y ≤ −Λ(s). Replacing u by iφ in (6) expresses q −j/2 Qj (ρ cos φ) as a sum of j + 1
terms of modulus at most one with nonnegative coefficients summing to at most 2(j + 1);
together with (6) for 0 ≤ u ≤ s this gives (3). The same comparison shows that |Qj (y)|
for |y| ≤ d is at most the value of (6) at ρ cosh u = d, which is Qj (d); and Qj (d) counts
nonbacktracking walks of length j from a vertex of the d regular tree, namely dq j−1 .
(c) Multiply out and use the recursion: the coefficients of t0 , t1 , t2 on the left are 1,
Q1 − y = 0 and Q2 − yQ1 + q = −1, and those of tj+1 vanish for 2 ≤ j ≤ R. The two
boundary terms remain.
For ρ ≤ x ≤ d there is also a direct form of growth: writing x = ξ+ + ξ− with ξ+ ξ− = q
j
2
and ξ+ ≥ ξ− ≥ 1, the recursion gives Qj+2 (x) − ξ+ Qj+1 (x) = ξ−
(ξ−
− 1) for j ≥ 0, hence
j
Qj (x) ≥ ξ+ . This identity is formalized (Section 11).

3.3 Localization of high spectral projections
Lemma 7 (Localization). Let Y be any realization of a block operator with orthogonal
blocks on G. Let Γ ⊂ V , j ≥ 1 and s > η ≥ 0 satisfy ∥A[Nj (Γ)]∥ ≤ Λ(η). Then
∥Πs (Y )PΓ ∥ = ∥PΓ Πs (Y )∥ ≤ Φj (s, η) = 4(j + 1)e−j(s−η) .

(7)

Since Φj (s, η) decreases in s, (7) at level s implies the same bound with any s′ ∈ (η, s] in
place of s on the right.
Proof. Let u = PΓ u and N = Nj (Γ). For i ≤ j the vector Y i u is supported in
Ni (Γ) ⊂ N , and Y maps vectors supported in Nj−1 (Γ) to vectors supported in N .
Hence Y i u = (PN Y PN )i u for i ≤ j and Qj (Y )u = Qj (PN Y PN )u. By (2) and the
hypothesis, ∥PN Y PN ∥ ≤ Λ(η), so (3) gives ∥Qj (Y )u∥ ≤ 2(j + 1)q j/2 ejη ∥u∥. On the
other hand Πs (Y ) commutes with Qj (Y ), and by (4) applied on the spectral subspace,
∥Qj (Y )u∥ ≥ ∥Qj (Y )Πs (Y )u∥ ≥ q j/2 ejs ∥Πs (Y )u∥ ≥ 12 q j/2 ejs ∥Πs (Y )u∥. Dividing gives
(7), where we keep the factor 12 so that the constant matches the exact budget check of
Section 10; the adjoint has the same norm.
We use Lemma 7 in three ways. With Γ the two endpoints of an edge and j = K of
order log n, it shows that the whole high spectral subspace has small mass at that edge,
however large its dimension. With Γ = XR , a union of many exceptional vertices, it
bounds their total mass in any high eigenvector, which a sum of separate vertex estimates
could not do. With Γ the endpoints of a set of edited edges, it shows that a few edits
cannot destroy a high eigenvalue (Lemma 16).

4 How many vertices see a short cycle
Let CycR be the set of vertices v such that the subgraph induced on NR ({v}) contains a
cycle. Call an edge bad if at least one endpoint lies in CycR , and good otherwise, and let
XR be the set of endpoints of bad edges, so CycR ⊂ XR ⊂ N1 (CycR ).
Lemma 8 (Short cycles). Suppose ∥A[NK ({x})]∥ ≤ Λ(η) for every vertex x. For R ≥ 1
and K ≥ 2(2R + 3),
|NR (XR )|
log(K + 1)
≤ Cd (R + 1)2 q 4R
+η .
n
K
(

)

8


Lluis Eriksson

Random signings of Ramanujan graphs

Proof. Walk multiplicity. Choose a uniformly random nonbacktracking walk of length K:
a uniform vertex, a uniform first step, then each step uniform among the q nonreversing
ones. There are ndq K−1 such walks, and the oriented edge traversed at each time is
uniform, since the uniform measure on oriented edges is stationary for the nonbacktracking
chain. Let Ξ be the number of nonbacktracking walks of length K with the same ordered
pair of endpoints as the sampled walk. By Lemma 6(a) with r = 1 and all weights one,
QK (A)xy counts walks from x to y, so
EΞ =

P
2
2
x,y QK (A)xy
x ∥QK (A)1x ∥
=
≤ 4(K + 1)2 e2Kη ,
K−1
K−1
ndq
ndq

P

because QK (A)1x = QK (A[NK ({x})])1x as in the proof of Lemma 7, and (3) bounds its
norm by 2(K + 1)q K/2 eKη .
Cycle hits. Fix 3 ≤ ℓ ≤ 2R + 1. For each vertex x lying on a simple cycle of length ℓ,
fix one such cycle, an orientation of it, and an edge x′ x at x not on the cycle (it exists as
d ≥ 3). Let fℓ n be the number of such x. Divide the times 1, . . . , K into ⌊K/(ℓ + 2)⌋
disjoint blocks of ℓ + 2 consecutive steps. A block is a hit if its steps are x′ → x, then
the chosen oriented cycle from x back to x, then x → x′ , for some such x. These ℓ + 2
steps form a legal nonbacktracking segment. By stationarity and the Markov property,
P 1 −(ℓ+1)
q
a given block is a hit with probability x nd
= fℓ /(dq ℓ+1 ). If J blocks are hits,
reversing the orientation of the cycle inside any subset of the hit blocks yields distinct
nonbacktracking walks with the same endpoints, because the entry and exit steps are
unchanged and x′ is not on the cycle. Thus Ξ ≥ 2J , and by Jensen’s inequality
⌊

K
fℓ log 2
= EJ log 2 ≤ E log Ξ ≤ log EΞ ≤ log 4 + 2 log(K + 1) + 2Kη.
ℓ + 2 dq ℓ+1
⌋

(

Since ℓ + 2 ≤ K/2, ⌊K/(ℓ + 2)⌋ ≥ K/(2(ℓ + 2)), and therefore fℓ ≤ Cd (R + 1)q ℓ log(K +
)

1)/K + η .
Covering NR (XR ). If v ∈ CycR , a breadth first spanning tree of the ball of radius R
at v misses some edge of that ball, and that edge together with the two tree paths to
their last common vertex forms a simple cycle of length at most 2R + 1 inside the ball.
Hence every vertex of CycR is within distance R of a vertex on a simple cycle of length
at most 2R + 1, and NR (XR ) ⊂ NR+1 (CycR ) ⊂ N2R+1 (Z) with Z the set of vertices on
P
such cycles. Using |Z| ≤ n ℓ≤2R+1 fℓ and |N2R+1 (Z)| ≤ 3q 2R+1 |Z| gives the claim.
Corollary 9 (Tree balls and the deterministic lower bound). If some vertex lies outside
CycR , then every realization of every block operator satisfies λmax (M ) ≥ ρ cos(π/(R + 2))
and λmin (M ) ≤ −ρ cos(π/(R + 2)).
Proof. Let v ∈
/ CycR . The ball of radius R at v induces a tree. Delete one neighbor of v
together with its descendants; the remaining rooted tree T has depth R and q children
at every internal vertex, and it is still an induced subgraph. Since T has no cycles,
conjugating M by a block diagonal orthogonal matrix, defined from the root outwards,
makes every block on T equal to I. Fix a unit ξ ∈ Rr and let κk be the normalized
√
indicator of level k of T tensored with ξ. Then ⟨κk+1 , M κk ⟩ = q, and on the span
√
of κ0 , . . . , κR the compression of M is the path with R + 1 vertices and weights q,
whose extreme eigenvalues are ±ρ cos(π/(R + 2)). The variational principle completes
the proof.
9


Lluis Eriksson

Random signings of Ramanujan graphs

5 The finite moment bound
5.1 Statement
Throughout this section G is fixed and the blocks are independent with EOe√
= 0. Fix
integers K, R ≥ 1, reals 0 ≤ η < β < θ, and put b = Λ(β), a = Λ(θ), γ = a2 − 4q,
h = eβ−θ . The hypotheses are
(H1) ∥A[NK ({v, w})]∥ ≤ Λ(η) for every edge vw,

(H2) ∥A[NR (XR )]∥ ≤ Λ(η). (8)

Set
H = ΦK (β, η),

δR = ΦR (θ, η),

(9)

4(R + 2)hR+1
+ 4(R + 1)q R/2 H 2 ,
2
(1 − h)
)
(
(
)
p
1
δR2 + H 2 .
E∗ = 4d τR + 4 +
a−b
a
τR =

(10)
(11)

Proposition 10. If (8) holds, p is a positive odd integer and 2E∗ ≤ γ, then
8d2
1
1+
p+
aγ
a−b

[

E tr M

p+1

≤ nra

p+1

(

)]

.

The proof occupies the rest of this section. We set f (x) = xp , write f [x, y] =
P
k p−1−k
(f (x) − f (y))/(x − y) for x ̸= y and f [x, x] = f ′ (x), so that f [x, y] = p−1
and
k=0 x y
p−1
|f [x, y]| ≤ p max{|x|, |y|} , and we define
Ω=E

X

(

Ω0 = 4dnr p +

|λi |p ,

i: |λi |≥a

1
ap .
a−b
)

(12)

√
Since a > ρ ≥ 2 2 > 1 we freely use ap−1 ≤ ap .

5.2 The exchangeable pair
Fix an oriented edge e = (v, w) and let Oe′ be independent of all blocks with the law of
Oe . Let M ′ be M with Oe replaced by Oe′ , let Me and Me′ be the summands of M and
M ′ on e, and ∆e = M − M ′ = Me − Me′ .
Lemma 11. E tr Me f (M ) =
1P
′
e E tr ∆e (f (M ) − f (M )).
2

1
E tr ∆e
2

(

)

f (M ) − f (M ′ ) , and hence E tr M p+1 =

Proof. Expand the right side into four terms. The pair (M, M ′ ) is exchangeable, so
E tr Me′ f (M ′ ) = E tr Me f (M ) and E tr Me′ f (M ) = E tr Me f (M ′ ). Since M ′ is independent
of Oe and tr Me f (M ′ ) is linear in Oe , centering gives E tr Me f (M ′ ) = 0. The second
P
claim follows from tr M p+1 = e tr Me f (M ).
Lemma 12 (Spectral expansion). Let X, Y be real symmetric with orthonormal eigenpairs
(λi , ϕi ) and (µi′ , ψi′ ), and let ∆ = X − Y . Then
(

)

tr ∆ f (X) − f (Y ) =

X

f [λi , µi′ ] ⟨ϕi , ∆ψi′ ⟩2 .

i,i′

10


Lluis Eriksson

Random signings of Ramanujan graphs

Proof. Put oii′ = ⟨ϕi , ψi′ ⟩ and Dii′ = ⟨ϕi , ∆ψi′ ⟩. The eigenvalue equations give Dii′ =
P
(λi − µi′ )oii′ , and Parseval’s identity in the two bases gives ⟨ϕi , ∆ϕi ⟩ = i′ Dii′ oii′
P
P
P
and ⟨ψi′ , ∆ψi′ ⟩ = i Dii′ oii′ . Hence i,i′ f [λi , µi′ ]Dii2 ′ = i,i′ (f (λi ) − f (µi′ ))Dii′ oii′ =
P
P
i f (λi )⟨ϕi , ∆ϕi ⟩ −
i′ f (µi′ )⟨ψi′ , ∆ψi′ ⟩, which is the left side. The middle step uses
f [x, y](x − y) = f (x) − f (y), including x = y. Both sides are independent of the choice
of eigenbases within eigenspaces.

5.3 Three regions of eigenvalue pairs
Apply Lemma 12 to X = M , Y = M ′ and ∆ = ∆e , and write Diie ′ = ⟨ϕi , ∆e ψi′ ⟩. Split
the pairs (i, i′ ) into
R1 : |λi | < a and |µi′ | < a;
R2 : |λi | ≥ a and |µi′ | ≤ b;

R′2 : |µi′ | ≥ a and |λi | ≤ b;

R3 : all other pairs, namely max{|λi |, |µi′ |} ≥ a and min{|λi |, |µi′ |} > b.
Exchanging M and M ′ maps ∆e to −∆e , leaves (Diie ′ )2 and f [·, ·] invariant and maps
R′2 to R2 , so the two contribute equally in expectation. On R2 we have λi ̸= µi′ and
split f [λi , µi′ ] = λpi /(λi − µi′ ) − µpi′ /(λi − µi′ ). For real z and a symmetric Y define the
truncated resolvent
X Eµ (Y )
Gz (Y ) =
,
z−µ
|µ|≤b
where Eµ (Y ) is the eigenprojection of Y at µ; it is well defined whenever |z| > b. Since ∆e
P
is symmetric, i′ :|µi′ |≤b (Diie ′ )2 /(λi − µi′ ) = ⟨∆e ϕi , Gλi (M ′ )∆e ϕi ⟩. By Lemma 11, therefore,
E tr M p+1 =

X

X

E

e

λpi ⟨∆e ϕi , Gλi (M ′ )∆e ϕi ⟩ + E1 + E2 + E3 ,

(13)

i:|λi |≥a

where E1 = − e E R2 µpi′ (Diie ′ )2 /(λi − µi′ ), E2 = 12 e E R1 f [λi , µi′ ](Diie ′ )2 and E3 =
P
1P
e 2
eE
R3 f [λi , µi′ ](Dii′ ) .
2
Bounds for E1 and E2 . The matrix ∆e has the blocks ±(Oe − Oe′ ) and their transposes
P
only, so i,i′ (Diie ′ )2 = tr ∆2e = 2∥Oe − Oe′ ∥2F ≤ 8r. On R2 , |µpi′ /(λi − µi′ )| ≤ bp /(a − b);
on R1 , |f [λi , µi′ ]| ≤ pap−1 . With m = nd/2 edges,
P

P

P

nd
bp
pap−1
|E1 | + |E2 | ≤
8r
+
2
a−b
2
(

P

)

≤ Ω0 .

(14)

Bound for E3 . Every pair in R3 has |λi | ≥ max{a, |µi′ |} and |µi′ | > b, or the same with
the roles exchanged; by exchangeability the second family contributes in expectation at
most what the first does. On the first family, |f [λi , µi′ ]| ≤ p|λi |p−1 . Since ∆e = Pe ∆e Pe
and ∥∆e ∥ ≤ 2, Lemma 7 applied to Y = M ′ with Γ = {v, w}, j = K, s = β and (H1)
gives
X
(Diie ′ )2 ≤ ∥Πβ (M ′ )Pe ∥2 ∥∆e Pe ϕi ∥2 ≤ 4H 2 ∥Pe ϕi ∥2 .
(15)
i′ :|µi′ |>b

As

e ∥Pe ϕi ∥

P

2

=

e (∥ϕi (v)∥

P

2

+ ∥ϕi (w)∥2 ) = d, we obtain

|E3 | ≤ E

X
i:|λi |≥a

p|λi |p−1 4dH 2 ≤

4dpH 2
Ω.
a

(16)

No factor for the dimension of the high spectral subspace appears: (15) uses only the
norm of the projection.
11


Lluis Eriksson

Random signings of Ramanujan graphs

5.4 The truncated resolvent at one edge
For real z with |z| ≥ a let t = t(z) solve z = t−1 + qt with |t| < q −1/2 . Writing z = ±Λ(u)
√
√
√
with u ≥ θ, t = ±e−u / q, so q|t| ≤ e−θ and |t| ≤ 2−1/2 . Put g = t/(1 − t2 ), so |g| ≤ 2.
For an orthogonal r × r matrix O define
Fz (y) = g

R
X

(

)

I
tO
Jz (O) = g
.
tO⊤ I

Qj (y)t ,
j

j=0

(17)

Lemma 13 (Tree response). Assume (H1). Let Y be a realization of the block operator
with block O on the oriented edge e = (v, w), and let |z| ≥ a be real. Then
⎧
⎨τ

∥[Gz (Y )]e − Jz (O)∥ ≤ ⎩

R

4 + 1/(a − b)

if e is good,
if e is bad.

The bad case follows from ∥Gz (Y )∥ ≤ 1/(a − b) and ∥Jz (O)∥ = |g|(1 + |t|) ≤
Proof.
√
2 + 1 < 4.
Let e be good. Step 1: series. For |y| ≤ b, (3) with s = β gives |Qj (y)tj | ≤ 2(j + 1)hj ,
so the series of Lemma 6(c) converges absolutely, and since 1 − yt + qt2 = (z − y)t by the
definition of t,
X
1
g(1 − t2 )
=
.
g
Qj (y)tj =
(z − y)t
z−y
j≥0
√ P
Hence |1/(z − y) − Fz (y)| ≤ 2 2 j>R (j + 1)hj ≤ 4(R + 2)hR+1 /(1 − h)2 for |y| ≤ b,
P
using j>R (j + 1)hj ≤ (R + 2)hR+1 /(1 − h)2 .
√ (
Step 2: the spectrum above b. By (5) and |t| ≤ q −1/2 , for |y| ≤ d, |Fz (y)| ≤ 2 1 +
PR

j=1 dq

j−1 −j/2

q

)

≤ 4(R + 1)q R/2 . Now

Gz (Y ) = Fz (Y ) −

X

Fz (µ)Eµ (Y ) +

|µ|>b

X(
|µ|≤b

1
− Fz (µ) Eµ (Y ).
z−µ
)

The compression of the middle term to {v, w} equals
Pe Πβ (Y )

(X

)

Fz (µ)Eµ (Y ) Πβ (Y )Pe ,

|µ|>b

of norm at most H 2 · 4(R + 1)q R/2 by Lemma 7 and (H1). The last term has norm at
most the bound of Step 1.
Step 3: the tree. By Lemma 6(a), [Qj (Y )]e is a sum over nonbacktracking walks of
length j ≤ R between endpoints of e. Such a walk stays within distance R of its starting
point, and the ball of radius R around either endpoint induces a tree because e is good. In
a tree a nonbacktracking walk is a geodesic, so the only contributing walks are the empty
walks at v and at w and the single steps v → w, w → v. Therefore [Fz (Y )]e = Jz (O),
and the three steps give the bound τR .
Remark 2 (Why the resolvent is truncated to |µ| ≤ b). The restriction is essential, for
three reasons.

12


Lluis Eriksson

Random signings of Ramanujan graphs

1. Locality fails above a. Step 3 identifies a degree R polynomial of Y at a good edge
with the tree response Jz (O); this is a purely local fact. To replace 1/(z − µ) by
√
such a polynomial one needs the expansion of Step 1, whose ratio is q|t| eu at
µ = ±Λ(u) and which therefore diverges once |µ| ≥ |z|. The untruncated resolvent
(z − Y )−1 at z = λi is moreover undefined when λi is also an eigenvalue of Y = M ′ ,
which can happen, and is huge when M ′ has an eigenvalue near λi . Those are
exactly the outliers whose absence is to be proved, so using the full resolvent would
be circular.
2. The gap [b, a] gives uniformity. With b < a fixed, Step 1 converges geometrically
with ratio h = eβ−θ < 1 uniformly in |z| ≥ a, so the truncation degree R can
be fixed independently of n. Without the gap, R would have to grow with the
unknown distance between z and the spectrum of M ′ .
3. The excluded part costs only H 2 . The eigenvalues of M ′ above b are not discarded but
moved to E3 and to Step 2, where they are paid by ∥Pe Πβ (M ′ )∥2 ≤ H 2 . Lemma 7
bounds this norm for the whole high subspace at once, so a possibly large number
of eigenvalues of M ′ above b costs nothing extra. A bound through individual
eigenvectors would lose a factor of the dimension, which can be of order nr.

5.5 Conditional averaging and the deficit
Lemma 14 (Averaging over the resampled block). Let O be (
a fixed orthogonal matrix
)
0
O − O′
′
′
and O a random orthogonal matrix with EO = 0. With ∆ =
,
(O − O′ )⊤
0
(

)

I
−tO
E ∆Jz (O′ )∆ = 2g
.
⊤
−tO
I
Write D = O )− O′ . Multiplying the block matrices gives ∆Jz (O′ )∆ =
Proof.
(
DD⊤
tDO′⊤ D
g
. Orthogonality gives DD⊤ = D⊤ D = 2I − OO′⊤ − O′ O⊤
⊤ ′ ⊤
tD O D
D⊤ D
in the first case and its transpose analogue in the second, with mean 2I. Also
DO′⊤ D = OO′⊤ O − 2O + O′ , with mean −2O, and D⊤ O′ D⊤ = O⊤ O′ O⊤ − 2O⊤ + O′⊤ ,
with mean −2O⊤ .
Lemma 15 (Deficit). For real |z| > ρ, with t = t(z) and g = g(z),
q

z − 2g(d − tz) = t−1 − qt = sgn(z) z 2 − 4q.
Proof. d − tz = q + 1 − 1 − qt2 = q(1 − t2 ), so 2g(d − tz) = 2qt and z − 2qt = t−1 − qt.
Further (t−1 − qt)2 = (t−1 + qt)2 − 4q = z 2 − 4q, and t−1 − qt has the sign of t, that is of
z, because qt2 < 1.

5.6 Proof of Proposition 10
Replacing the resolvent. For i with |λi | ≥ a we have ∆e ϕi = Pe ∆e Pe ϕi , so the main term
in (13) is ⟨[∆e ]e [ϕi ]e , [Gλi (M ′ )]e [∆e ]e [ϕi ]e ⟩. Replace [Gλi (M ′ )]e by Jλi (Oe′ ) using Lemma 13
(with Y = M ′ , whose block on e is Oe′ ). Since ∥[∆e ]e [ϕi ]e ∥2 ≤ 4∥Pe ϕi ∥2 , the error for
fixed i is at most 4|λi |p times
1
τR
∥Pe ϕi ∥ + 4 +
a−b
e good
X

2

(

1
∥Pe ϕi ∥ ≤ dτR + d 4 +
δR2 .
a
−
b
e bad

) X

2

(

)

13


Lluis Eriksson

Random signings of Ramanujan graphs

Here both endpoints of a bad edge lie in XR , each vertex lies in at most d edges, and
∥PXR ϕi ∥ = ∥PXR Πθ (M )ϕi ∥ ≤ δR by Lemma 7 with Γ = XR , j = R, s = θ and (H2).
Summing over i the total replacement error is at most 4d(τR + (4 + 1/(a − b))δR2 )Ω.
Averaging. The eigenpairs (λi , ϕi ) are functions of M , which is independent of Oe′ .
Conditionally on M , Lemma 14 gives
EOe′ ⟨[ϕi ]e , [∆e ]e Jλi (Oe′ )[∆e ]e [ϕi ]e ⟩ = 2g(λi )

(

)

∥ϕi (v)∥ +∥ϕi (w)∥ −2t(λi )⟨ϕi (v), Oe ϕi (w)⟩ .
2

2

Summing over the edges, e (∥ϕi (v)∥2 + ∥ϕi (w)∥2 ) = d and e 2⟨ϕi (v), Oe ϕi (w)⟩ =
⟨ϕi , M ϕi ⟩ = λi . The sum over i with |λi | ≥ a is a function of the spectral projections
of M and does not depend on the choice of eigenbasis. More generally, every sum over
′
eigenpairs in this section can be written
) functions of M and M ;
( as a trace of Borel
P
for instance |λi |≥a h(λi )⟨ϕi , Kϕi ⟩ = tr K h(M )1{|M |≥a} (M ) . Hence all quantities are
measurable, and no measurable selection of eigenvectors is needed.
Conclusion. Inserting this into (13) and using (14), (16),
P

E

X
|λi |<a

λp+1
+E
i

X

P

(

)

λpi λi − 2g(λi )(d − t(λi )λi ) ≤ Ω0 + E∗ Ω.

|λi |≥a

q

By Lemma 15 and since p is odd, the second summand equals E |λi |≥a |λi |p λ2i − 4q ≥ γΩ.
The first summand is nonnegative because p+1 is even. Hence γΩ ≤ Ω0 +E∗ Ω ≤ Ω0 +γΩ/2,
that is Ω ≤ 2Ω0 /γ. Finally
P

E tr M p+1 ≤ nrap+1 + d Ω ≤ nrap+1 +

8d2 nr
1
p+
ap ,
γ
a−b
(

)

which is the claim.

6 Proofs of Theorems 2 and 1
6.1 The easy implications
(iii) implies (ii) by taking r = 1 and Oe = σe . Suppose (i) fails. Then there are
ε > 0, a subsequence and sets Γν with |Γν | = o(nν ) and ∥Aν [Γν ]∥ ≥ ρ + ε. With
probability 2−|E(Γν )| ≥ 2−d|Γν |/2 = e−o(nν ) all edges inside Γν are positive, and then
∥S∥ ≥ ∥S[Γν ]∥ = ∥Aν [Γν ]∥ ≥ ρ + ε. This contradicts (ii). It remains to prove that (i)
implies (iii).

6.2 Proof that (i) implies (iii)
Fix ε > 0 and κ > 0. If ρ + ε > d there is nothing to prove since ∥M ∥ ≤ d, so assume
ρ + ε ≤ d. Choose
0 < β < θ < ω1 < ω2

with a2 = Λ(ω2 ) < ρ + ε,

η = β/2,

and let b, a, a1 = Λ(ω1 ), γ, h be as before. All these depend only on d and ε. Let
K = ⌊logq (n)/4⌋.
Step 1: hypotheses (8). Edge neighborhoods satisfy |NK ({v, w})| ≤ 6q K ≤ 6n1/4 =
o(n), so by the uniform form of (1), (H1) holds for all large ν. Moreover (1) provides
14


Lluis Eriksson

Random signings of Ramanujan graphs

ην → 0 with ∥Aν [NK ({x})]∥ ≤ Λ(ην ) for all x. For each fixed R, Lemma 8 with ην and
K → ∞ gives |NR (XR )| = o(n), hence (H2) for all large ν by (1) again. In particular
CycR ̸= V for large ν, and Corollary 9 with R → ∞ slowly proves the final assertion of
Theorem 2.
Step 2: polynomial tail. Let p be an odd integer with |p − B0 log n| ≤ 2, where
B0 = (κ + 3)/ log(a1 /a). Choose R = R(d, ε) so large that
4(R + 2)hR+1
1
γ
2
,
+
4
+
δ
≤
4d
R
(1 − h)2
a−b
4
(

(

)

)

′

possible since h < 1 and δR = 4(R + 1)e−R(θ−η) → 0. Now H = 4(K + 1)e−K(β−η) ≤ n−c
for some c′ = c′ (d, ε) > 0 and large n, so the remaining terms 4d(4(R + 1)q R/2 H 2 + pH 2 /a)
of E∗ are at most γ/4 for large n. Thus 2E∗ ≤ γ, and Proposition 10 with Markov’s
inequality applied to tr M p+1 ≥ ∥M ∥p+1 gives
8d2
1
P{∥M ∥ ≥ a1 } ≤ nr 1 +
p+
aγ
a−b
[

(

)] (

a
a1

)p+1

≤ Cn1+κ (log n) n−κ−3 ≤

1
2

(18)

for all ν ≥ ν1 (d, ε, κ), uniformly in r ≤ nκ and in the laws. The dependence of k1 on κ
enters only through B0 and the factor r ≤ nκ .
Remark 3. The expectation E tr M p+1 is a sum over closed walks of length p + 1 of
expectations of products of at most p + 1 blocks. Hence (18) holds verbatim for (p + 1)
wise independent blocks with the same marginal laws, as noted for signs in [MOP]. Steps
3 and 4 below use full independence.
Step 3: few edits preserve a high eigenvalue.
Lemma 16. Fix j ≥ 1 with 2d Φj (ω2 , η)2 < a2 − a1 , and let ς > 0 be such that
∥A[Γ]∥ ≤ Λ(η) whenever |Γ| ≤ ςn (it exists for large ν by (1)). Put γ0 = ς/(6q j ). If two
f differ on at most γ n edges and ∥M ∥ ≥ a , then ∥M
f∥ > a .
realizations M, M
0
2
1
Proof. Let F be the set of edges where the blocks differ and Γ′ its set of endpoints, so
|Nj (Γ′ )| ≤ 3q j · 2γ0 n = ςn and ∥A[Nj (Γ′ )]∥ ≤ Λ(η). Let x be a unit eigenvector of M
with eigenvalue λ, |λ| = ∥M ∥ ≥ a2 . Then x lies in the range of Πω2 (M ), and Lemma 7
f − M )x⟩| ≤
at level ω2 gives ∥PΓ′ x∥ ≤ Φj (ω2 , η). For each e = (v, w) ∈ F , |⟨x, (M
e
e
2
2
4∥x(v)∥∥x(w)∥ ≤ 2(∥x(v)∥ + ∥x(w)∥ ), and each vertex lies in at most d edges of F .
Hence
f ∥ ≥ |⟨x, M
f x⟩| ≥ a − 2d∥P ′ x∥2 ≥ a − 2d Φ (ω , η)2 > a .
∥M
2
Γ
2
j
2
1

6.3 Concentration
Step 4. Let C = e O(r) carry the product law of the blocks, and let A = {∥M ∥ ≤ a1 } ⊂ C.
This set is closed, hence compact. For ω ∈ C let ζ(ω) be the least number of coordinates
that must be changed to move ω into A. The event {ζ ≤ N ′ } is the finite union over
edge sets F with |F | = N ′ of the cylinders over the (compact) projections of A onto
the coordinates outside F , so ζ is measurable. Changing one coordinate changes ζ by
at most one. By McDiarmid’s bounded differences inequality [McD] over the m = nd/2
independent coordinates,
Q

2

P{ζ − Eζ ≥ T } ≤ e−2T /m ,

2

P{ζ − Eζ ≤ −T } ≤ e−2T /m

(T ≥ 0).
15


Lluis Eriksson

Random signings of Ramanujan graphs

By (18),q
P{ζ = 0} = P(A) ≥ 12 , and the lower tail with T = Eζ gives 12 ≤ e−2(Eζ) /m , that
is Eζ ≤ m log(2)/2. By Lemma 16, ∥M ∥ ≥ a2 implies ζ > γ0 n. Therefore, for large ν,
2

(

P{∥M ∥ ≥ ρ + ε} ≤ P{ζ > γ0 n} ≤ exp (−

2(γ0 n −

q

nd log(2)/4)2

nd/2

)
) ≤ e−cn ,

with c = γ02 /d. Here γ0 depends on d, ε and, through ς, on the sequence, but not on κ, r
or the laws. This proves Theorem 2.

6.4 Proof of Theorem 1
If λ2 (A) ≤ ρ, Lemma 5 gives ∥A[Γ]∥ ≤ ρ + d|Γ|/n, so every sequence of such graphs
satisfies (1). Suppose the first assertion failed for some ε > 0. Then for every j there
is a graph Gj with λ2 ≤ ρ, nj ≥ j vertices and P{∥S∥ ≥ ρ + ε} > e−nj /j . The sequence
(Gj ) satisfies (1), so Theorem 2(ii) gives c > 0 with P{∥S∥ ≥ ρ + ε} ≤ e−cnj for large j,
a contradiction once 1/j < c. The deterministic assertion is the last part of Theorem 4
with r = 1, proved in Section 7.

6.5 Proof of Corollary 3
(a) Let the edge e carry an independent uniform permutation πe of {1, . . . , k}. The
adjacency matrix of the cover acts on RV ⊗ Rk with block Pπe at (v, w). Each Pπe
preserves the constant vectors and their orthogonal complement W ∼
= Rk−1 . On constants
V
the cover acts as A; on R ⊗ W it acts as a block operator with blocks Oe = Pπe |W ,
which are orthogonal in an orthonormal basis of W , with EOe = (k −1 11⊤ )|W = 0. The
new eigenvalues are the eigenvalues of this operator, and Theorem 2(iii) applies with
r = k − 1 ≤ nκ .
(b) Let e carry an independent uniform element ae ∈ A. Fourier analysis on A
decomposes the cover into the matrices Mχ , one for each character χ, with entries χ(ae )
on oriented edges. The trivial character gives A. For nontrivial χ, Eχ(ae ) = 0, and
identifying C with R2 turns Mχ into a real block operator with rotation blocks of size r = 2
and the same norm. Theorem 2(iii) with r = 2 gives c0 > 0 with P{∥Mχ ∥ ≥ ρ+ε} ≤ e−c0 n
for each χ, and a union bound over at most ec0 n/2 characters gives (b) with c = c0 /2. No
independence between characters is needed.

7 Proof of Theorem 4
Fix d and κ, let G satisfy λ2 (A) ≤ ρ, and set
log n
K=
,
4 log q
⌊

⌋

log log n
R=
,
20 log q
⌊

⌋

η = (log n)−1/5 ,

θ=

20 log R
,
R

θ
β= ,
2

and ω1 = 2θ, ω2 = 3θ, so a1 = Λ(2θ), a2 = Λ(3θ). Asymptotic statements below are as
n → ∞ with d fixed; implicit constants depend only on d. Note that q R ≤ (log n)1/20 ,
η ≪ β and Rη → 0.
Hypotheses. By Lemma 5, every set of at most 6q K ≤ 6n1/4 vertices induces norm at
most ρ + 6dn−3/4 ≤ Λ(n−1/4 ), using Λ(s) ≥ ρ(1 + s2 /2). Hence all balls of radius K and
all edge neighborhoods NK ({v, w}) have norm at most Λ(n−1/4 ) ≤ Λ(η), which is (H1).
16


Lluis Eriksson

Random signings of Ramanujan graphs

Lemma 8 with excess n−1/4 gives
(
)
log(K + 1)
|NR (XR )|
≤ Cd (R + 1)2 q 4R
+ n−1/4 = O (log log n)3 (log n)−4/5 ,
n
K
(

)

and Lemma 5 turns this into ∥A[NR (XR )]∥ ≤ ρ+O((log log n)3 (log n)−4/5 ) ≤ ρ(1+η 2 /2) ≤
Λ(η), which is (H2). In particular XR ̸= V , and Corollary 9 gives the deterministic lower
bound ρ cos(π/(R + 2)) ≥ ρ − Cd (log log n)−2 .
Size of the parameters. We have γ = ρ sinh θ ≍ θ, a − b = ρ(cosh θ − cosh(θ/2)) ≍ θ2 ,
1 − h ≍ θ and hR = e−Rθ/2 = R−10 . Next δR = 4(R + 1)R−20 eRη = O(R−19 ). Finally
K(β − η) ≍ log n · log R/R ≫ log log n, so H = 4(K + 1)e−K(β−η) is smaller than any
fixed power of 1/ log n. Take p odd with |p − (log n)2 | ≤ 2. Then
4(R + 2)hR+1
R−9
,
=
O
(1 − h)2
θ2
)

(

δR2
R−38
=O
,
a−b
θ2
(

)

(R + 1)q R/2 H 2 + pH 2 = o(θ),

and all three are o(θ) = o(γ) because θ ≥ R−1 . Hence 2E∗ ≤ γ for n ≥ n1 (d), and
Proposition 10 applies.
Polynomial tail. The bracket in Proposition 10 is O(p θ−3 ) ≤ (log n)3 for large
n. Since log(a1 /a) = log(cosh 2θ/ cosh θ) ≥ θ2 for small θ, p + 1 ≥ (log n)2 − 1 and
θ ≥ R−1 ≥ 20 log q/ log log n,
P{∥M ∥ ≥ a1 } ≤ n

1+κ

3 −(p+1)θ2

(log n) e

1+κ

≤n

(log n)2
(log n) exp −
(log log n)2
(

3

)

≤

1
2

for n ≥ n2 (d, κ). This is the only place where κ enters, so n0 depends on d and κ while
Cd and cd do not.
Edits. Apply the argument of Lemma 16 with j = R and γ0 = 1/ log n. The endpoints
Γ′ of at most n/ log n edited edges satisfy |NR (Γ′ )| ≤ 6q R n/ log n ≤ 6n(log n)−19/20 ,
so Lemma 5 gives ∥A[NR (Γ′ )]∥ ≤ ρ + O((log n)−19/20 ) ≤ Λ(η). For an eigenvector at
level at least a2 = Λ(3θ), Lemma 7 gives ∥PΓ′ x∥ ≤ ΦR (3θ, η) ≤ ΦR (θ, η) = δR . Since
2dδR2 = O(R−38 ) and a2 − a1 = ρ(cosh 3θ − cosh 2θ) ≍ θ2 ≫ R−2 , an edit of at most
n/ log n edges cannot bring the norm from a2 down to a1 .
Concentration. As in Section 6.3, Eζ ≤
n
P{∥M ∥ ≥ a2 } ≤ P ζ >
log n
{

}

q

nd log(2)/4 and
(

≤ exp (−

4(n/ log n −

(

n
≤ exp −
d(log n)2

q

nd log(2)/4)2

nd

)
)

)

for large n. Finally a2 − ρ = ρ(cosh 3θ − 1) ≤ 5ρθ2 and θ = 20 log R/R ≤
Cd log log log n/ log log n, which gives the stated threshold with cd = 1/d.

8 Bases with many short cycles
The hypothesis of [MOP] that every ball of growing radius contains at most one cycle
plays a different√role from (1). We construct connected cubic graphs that satisfy (1)
and have λ2 ≤ 2 2 + o(1), but contain n1−o(1) disjoint copies of K2,3 , a graph with two
independent cycles. The construction guarantees λ2 ≤ ρ only up to a vanishing error, so
Theorem 2, not Theorem 1, applies.
17


Lluis Eriksson

Random signings of Ramanujan graphs

=⇒

Port

1

Hub

√
3/(2 2)

Neighbor

√
1/ 2

Figure 1. Replacement of one cubic vertex by K2,3 , and the weights of the local norm bound.

Construction. Start from connected cubic bipartite Ramanujan graphs of growing
order N [MSS]. Let s = ⌊log2 (log N )/200⌋. By Lemma 8 as applied in Section 7 with
radius 4s, all but o(N ) vertices lie outside Cyc4s . Greedily choose ⌊N/210s ⌋ such vertices
at pairwise distances greater than 8s; each choice excludes at most 3 · 28s vertices, so
this is possible for large N . Replace each chosen vertex as in Figure 1: delete it, add
a copy of K2,3 , and join its three former neighbors to the three ports (the vertices of
degree two in K2,3 ). The result is a simple connected cubic bipartite graph of order
n = N + 4⌊N/210s ⌋ ∼ N , and 210s ≤ (log N )1/20 , so there are n1−o(1) copies. Every ball
of radius two around a port contains both cycles of its copy.
Local norm bound. Within distance 2s of a copy, the graph consists of the copy and
three binary trees hanging from the former neighbors,√because the replaced
vertex had
√
a tree ball of radius 4s. Give weight
1 to ports, 3/(2 2) to hubs, 1/ 2 to the former
√
neighbors, and multiply by 1/ 2 at each further step away.
√ At every vertex the sum
of the weights√of its neighbors
in this region √
is at most√2 2 times
√
√ its own weight: at a
hub 3 · 1 = 2√ 2 · 3/(2 2); at a port 2 · 3/(2 2) + 1/ 2 = 2 √
2; at a former neighbor
1 + 2 · 12 = 2 2 · √12 ; deeper vertices have one parent of weight 2 times theirs and two
√
children of weight 1/ 2 times theirs; at the boundary some neighbors are missing. For a
nonnegative symmetric matrix and a positive vector u with Bu ≤ λu entrywise, ∥B∥ ≤ λ
(pair with
√ the Perron vector). Hence the induced subgraph on the region has norm at
most 2 2.
The global bound. Let l(x) be the distance from x to the union of the copies, αx =
min{π/2, πl(x)/(2s)}, χx = cos αx and ψx = sin αx . Write A′ for the adjacency matrix
of the new graph. For a unit vector y,
⟨y, A′ y⟩ = ⟨χy, A′ χy⟩ + ⟨ψy, A′ ψy⟩ +

X

(

)

2yx yx′ 1 − cos(αx − αx′ ) ,

xx′ ∈E ′

and the
is at most 3π 2 /(8s2 ) since |αx − αx′ | ≤ π/(2s). The first form is at
√ last sum
2
most 2 2∥χy∥ by the local bound, since χy is supported within distance s of the copies.
The vector ψy vanishes on the copies, and edges between vertices outside the copies
are edges of the original graph, so the second form equals ⟨ψy, Aψy⟩ after extending by
P
zero at the deleted
vertices. Under the single linear constraint x ψx yx = 0 this is at
√
most ρ∥ψy∥2 = 2 2∥ψy∥2 , because the original graph is bipartite Ramanujan
and its
√
eigenvalue −3 only lowers the form. By the variational principle λ2 (A′ ) ≤ 2 2 + O(s−2 ),
and Lemma 5 applied to A′ gives (1).

9 What the probability scale detects

18


Lluis Eriksson

Random signings of Ramanujan graphs

9.1 The far end of the upper tail
For a sequence of connected d regular graphs with d − λ2 (A) ≥ ϖ > 0, set In (δ) =
− n1 log P{∥S∥ ≥ d − δ}. Then
d
lim lim inf In (δ) = lim lim sup In (δ) =
− 1 log 2.
n
δ↓0
δ↓0
2
n
(

)

(19)

Upper bound on the rate. The 2n−1 distinct balanced signings σvw = sv sw all have ∥S∥ = d,
and there are 2m equally likely signings.
Lower bound on the rate. Changing all signs if necessary, which preserves √
the law,
⊤
choose a unit x with x Sx ≥ d − δ, and put u = |x| (entrywise) and 1̂ = 1/ n. As
2
2
u⊤ Au ≥ d − δ, the proof of Lemma 5 gives 1 −
√ ⟨u, 1̂⟩ ≤ δ/ϖ, hence ∥u − 1̂∥ ≤ 2δ/ϖ,
and fewer than 8nδ/ϖ vertices have ux < 1/(2 n). Switch by the signs of x (either sign
where x vanishes) to obtain σ ′ . Then
u⊤ Au − x⊤ Sx = 4

X

ux ux′ ≤ δ,

′
σxx
′ =−1

and each negative edge of σ ′ avoiding the small vertices contributes at least 1/n. So σ ′
has at most Bδ n negative edges, where Bδ = (1 + 8d/ϖ)δ, and σ is within Bδ n edge
changes of one of at most 2n balanced or antibalanced signings. With υ = 2Bδ /d < 21 ,
(

P{∥S∥ ≥ d − δ} ≤ 2n−m

X
i≤υm

)

{
}
m
≤ 2n−m exp m(−υ log υ − (1 − υ) log(1 − υ)) ,
i

where the binomial bound follows by weighting the sum with υ i (1 − υ)m−i ≥ υ υm (1 −
υ)(1−υ)m for i ≤ υm. Letting n → ∞ and then δ → 0 proves (19). We do not determine
In (δ) for 0 < δ < d − ρ.

9.2 Convergence in probability does not imply (1)
Let G be the disjoint union of connected Ramanujan graphs of the same degree on n1 and
n2 vertices, with n2 → ∞ and n2 = o(n1 ). Theorem 1 applied to each component shows
∥S∥ → ρ in probability. But the smaller component violates (1), and its all positive
event has probability 2−dn2 /2 = e−o(n) and forces ∥S∥ = d. So no exponential bound in
n = n1 + n2 holds at any threshold in (ρ, d). Thus convergence in probability of ∥S∥ to ρ,
which is the type of conclusion in [MOP], does not imply (1); condition (1) characterizes
the exponential scale, a different question.

10 Exact computations
10.1 Switching classes of small cubic graphs
Switching by a vertex sign vector s replaces σvw by sv σvw sw and conjugates S by a
diagonal sign matrix, so it preserves the spectrum. On a connected graph each switching
class has 2n−1 members, and the classes are in bijection with the 2m−n+1 signings that
are positive on a fixed spanning tree. For cubic graphs, 2m−n+1 = 2n/2+1 . The following
table counts classes.
19


Lluis Eriksson

Random signings of Ramanujan graphs

Base
K4
K3,3
Cube
Petersen
Heawood

Vertices
4
6
8
10
14

√
√
Orbits ∥S∥ ≤ 2 2 ∥S∥ < 2 2
8
16
32
64
256

6
15
31
62
234

6
15
31
62
234

Two independent computations. The table was computed twice, by programs that
share no code and use only integer and rational arithmetic.
1. verify.py enumerates the 2m−n+1 tree positive representatives. It decides 8I −S 2 ⪰
0 by integer Schur complements, and independently computes the characteristic
polynomial√of S by Newton’s identities
and tests the signs of the coefficients of
√
det((x + 2 2)I ± S) in the ring Z[ 2]; the two tests must agree on every class.
2. enumerate_signings.py enumerates all 2m raw signings (for the Heawood graph,
221 = 2,097,152), maps each to its switching class by the products of signs along
the fundamental cycles of a breadth first spanning tree, and checks that there are
exactly 2m−n+1 classes each of size 2n−1 . For each class it computes the characteristic
polynomials of S and of S 2 by the Faddeev and LeVerrier recursion over the integers,
removes all factors y − 8 from the latter, and counts its distinct roots in (8, 10] by
a Sturm sequence over the rationals. It also certifies that each base is Ramanujan
in the same way.
Consequently, among the 215 √
= 32,768 raw signings of the Petersen graph exactly
62 · 29 = 31,744 satisfy ∥S∥ ≤ 2 2, and among the raw signings of the Heawood graph
exactly 234 · 213 = 1,916,928 do. For the Petersen graph the two failing classes are the
balanced class and the antibalanced class, with eigenvalues 3 and −3 respectively. The
file checks/enumeration.json lists, for every class of every graph, the negative non
tree edges of its representative, its characteristic polynomial and both verdicts, so that
√
each row can be rechecked with any computer algebra system. No class has ∥S∥ = 2 2
exactly, which is why the last two columns agree.
As an unrelated check of the walk expansion, E tr S 10 equals the number of closed
walks of length ten using every edge an even number of times; this count is 19452, 22698
and 29304 for the first three graphs, and verify.py confirms it against the average over
all representatives.

10.2 Resampling and the constants
The rational checks use a centered law on orthogonal 2 × 2 matrices containing
noncommuting elements. They confirm Lemma 14 exactly and the identity of Lemma 11
for a fixed noncommuting background at powers 1, 3, 5, 7. As an arithmetic check on the
constants, for q = 4, η = 0, eβ = 5/4, eθ = 3/2, R = 120, K = 1200 and p = 1000001,
one has a = 13/3, b = 41/10, γ = 5/3 and E∗ < 1/5000, so 2E∗ ≤ γ. This checks the
numerical implication in Proposition 10 conditional on (8).

20


Lluis Eriksson

Random signings of Ramanujan graphs

11 Formal scope
Artifact. The following files are in the archive Wave119Checks.zip embedded in this
PDF, together with SHA256SUMS and REPLAY.txt.
• Signing.lean, the 27 theorems, with SHA256

066266fe03efbd031c52d9aeee3e3d8e10ce9d13ba14051e039997043a2d1c58;

• Audit.lean, which prints #print axioms for each theorem;
• lakefile.toml, lake-manifest.json (no packages) and lean-toolchain, which
pins leanprover/lean4:v4.36.0.
There is no Mathlib dependency and no other package; the only import is Lean’s
core library Init. There is no public repository or commit; the embedded archive is
the artifact, and integrity is by its SHA256SUMS. The replay is lake build --wfail
followed by lake env lean Audit.lean. Each of the 27 theorems depends on a subset
of propext, Classical.choice and Quot.sound, and no sorry occurs. The kernel
checker leanchecker replays the file, also with the option --fresh.
Generality. Init has no real numbers. The algebraic theorems are therefore proved for
an arbitrary commutative ring (named R in the Lean file, unrelated to the radius R) (and
the two edge lemmas for an arbitrary, possibly noncommutative, ring), and the inequality
theorems for an arbitrary linearly ordered commutative ring. They specialize to R, but
the specialization is not carried out in the artifact. Finite sums are total s f over a list
s.
Coordinate hypotheses. spectralTrace is Lemma 12 with the inner products replaced
by indeterminates. Its index lists s, t enumerate the eigenvectors of X and Y ; x i, y j
are the eigenvalues λi , µi′ ; u i j stands for ⟨ϕi , ψi′ ⟩ and w i j for ⟨ϕi , ∆ψi′ ⟩; f i, g j
stand for ⟨ϕi , ∆ϕi ⟩ and ⟨ψi′ , ∆ψi′ ⟩. The Lean index j plays the role of i′ ; w and u are the
paper’s D and o, and f, g are local names unrelated to f (x) = xp and g(z). The three
coordinate hypotheses are exactly
hw : Dii′ = (λi − µi′ )oii′ ,

hf :

i′ Dii′ oii′ = fi ,

P

hg :

i Dii′ oii′ = gi′ ,

P

which are the eigenvalue equations and Parseval’s identity. Lean proves the conclusion
P
P p
P
p
2
i,i′ f [λi , µi′ ]Dii′ =
i λi fi −
i′ µi′ gi′ from them; it does not construct eigenbases.

Lean theorem

Statement and role in the paper

pointwise, totalZero,
totalSub, totalAdd,
totalScale, totalSwap
totalMono
telescoping

Linearity and exchange of finite sums over lists
(infrastructure).

spectralPair,
spectralTrace

Monotonicity of finite sums (infrastructure).
P
(x − y)f [x, y] = xp − y p with f [x, y] = k xk y p−1−k ,
including x = y.
Lemma 12 under the coordinate hypotheses above.

21


Lluis Eriksson

centerPair

aggregate
diagonalBlock,
crossBlock

response,
deficitSquare, treeRoot
directGap
nbGenerating
criticalDet
liftSplit
nbDifference, nbGrowth
projectionMass
absorb
highPairs
editBound

Random signings of Ramanujan graphs

P

For a finite law (pi ) with pi xi = 0:
P
P
pi xi yi , the scalar core of
i,j pi pj (xi − xj )(yi − yj ) = 2
Lemma 11.
P
P
P
me = d, ce = z:
e 2g(me − tce ) = 2g(d − tz) given
the edge sum after Lemma 14.
In any ring: (U − X)(V − W ) = 2 − U W − XV if U V = 1
and XW = 1 (diagonalBlock);
(U − X)W (U − X) = U W U − 2U + X if XW = W X = 1
(crossBlock). These are the expansions in Lemma 14.
Lemma 15: z − 2g(q + 1 − tz) = t−1 − qt and its square is
z 2 − 4q.
t > 0, qt2 < 1 imply t−1 − qt > 0: the sign in Lemma 15
for z > 0; the case z < 0 follows by t 7→ −t on paper.
Lemma 6(c), the generating function with remainder.
1 − yt + qt2 = (z − y)t when zt = 1 + qt2 : Step 1 of
Lemma 13.
The symmetric and antisymmetric decomposition of a 2 lift
(Section 1.1).
j
2 − 1) and Q ≥ ξ j (Section 3.2).
Qj+2 − ξ+ Qj+1 = ξ−
(ξ−
j
+
The finite spectral mass inequality behind Lemma 7, in
coordinates.
P
P
P
P
γ w ≤ 2 low from wz ≤ w main + err w + low
and 2 err ≤ γ ≤ z − main: the final step of Proposition 10.
The scalar step from (15) to (16).
The scalar step in Lemma 16.

Not formalized. The construction of M and its spectral calculus, Lemma 5, the
bounds (3) to (5), Lemmas 7 and 8, the probability space, Lemma 11 as an identity
of expectations, McDiarmid’s inequality, and all asymptotic arguments. The finite
computations of Section 10 are diagnostics and do not enter the proofs.

12 Open questions
1. Exact Ramanujan signings. Does every finite connected Ramanujan graph have a
signing with ∥S∥ ≤ ρ? Is P{∥S∥ ≤ ρ} bounded below by a constant for Ramanujan
bases, as the first sentence of Problem 5.3 asks? Neither follows from our results.
2. The optimal rate. What is the optimal uniform εn in Theorem 4? Part of our loss
comes from controlling all exceptional vertices at once through XR .
3. The rate function. Does In (δ) have a limit independent of the Ramanujan base
sequence for fixed 0 < δ < d − ρ?

References
[ABG]

L. Addario-Berry and S. Griffiths. The spectrum of random lifts. Preprint,
2010. arXiv:1012.4097.
22


Lluis Eriksson

Random signings of Ramanujan graphs

[ACKM] N. Agarwal, K. Chandrasekaran, A. Kolla and V. Madan. On the expansion of
group based lifts. APPROX/RANDOM 2017. arXiv:1311.3268, version 2,
Theorem 2.
[AGV]

M. Abért, Y. Glasner and B. Virág. The measurable Kesten theorem. Annals
of Probability 44 (2016). arXiv:1111.2080.

[AIM]

N. Srivastava. Problem 5.3 in Connecting communities via the block model,
AIM workshop, May 22 to 26, 2017. aimpl.org/blockmodel/5, problem record
ed2f7227f2b11f99ac79c437093c6bc4.

[BC]

C. Bordenave and B. Collins. Eigenvalues of random lifts and polynomials of
random permutation matrices. Annals of Mathematics 190 (2019).
arXiv:1801.00876.

[BHY]

R. Bauerschmidt, J. Huang and H.-T. Yau. Local Kesten-McKay law for
random regular graphs. Communications in Mathematical Physics 369 (2019).
arXiv:1609.09052.

[BKY]

R. Bauerschmidt, A. Knowles and H.-T. Yau. Local semicircle law for random
regular graphs. Communications on Pure and Applied Mathematics 70 (2017).
arXiv:1503.08702.

[BL]

Y. Bilu and N. Linial. Lifts, discrepancy and nearly optimal spectral gap.
Combinatorica 26 (2006). arXiv:math/0312022.

[Bor]

C. Bordenave. A new proof of Friedman’s second eigenvalue theorem and its
extension to random lifts. Annales Scientifiques de l’École Normale Supérieure
53 (2020). arXiv:1502.04482.

[CGTV] C.-F. Chen, J. Garza-Vargas, J. A. Tropp and R. van Handel. A new approach
to strong convergence. Annals of Mathematics 203 (2026). arXiv:2405.16026.
[Cha]

S. Chatterjee. Stein’s method for concentration inequalities. Probability Theory
and Related Fields 138 (2007). arXiv:math/0604352.

[FK]

J. Friedman and D.-E. Kohler. The relativized second eigenvalue conjecture of
Alon. Preprint, 2014. arXiv:1403.3462.

[Fri]

J. Friedman. A proof of Alon’s second eigenvalue conjecture and related
problems. Memoirs of the American Mathematical Society 195 (2008).
arXiv:cs/0405020.

[HPS]

C. Hall, D. Puder and W. F. Sawin. Ramanujan coverings of graphs. Advances
in Mathematics 323 (2018). arXiv:1506.02335.

[LSV]

E. Lubetzky, B. Sudakov and V. Vu. Spectra of lifted Ramanujan graphs.
Advances in Mathematics 227 (2011). arXiv:0911.4148.

[McD]

C. McDiarmid. On the method of bounded differences. Surveys in
Combinatorics 1989, London Mathematical Society Lecture Note Series 141,
Cambridge University Press, 1989.

[MJCFT] L. Mackey, M. I. Jordan, R. Y. Chen, B. Farrell and J. A. Tropp. Matrix
concentration inequalities via the method of exchangeable pairs. Annals of
Probability 42 (2014). arXiv:1201.6002.
[MOP]

S. Mohanty, R. O’Donnell and P. Paredes. Explicit near Ramanujan graphs of
every degree. STOC 2020. arXiv:1909.06988, version 3, Theorem 1.2.
23


Lluis Eriksson

Random signings of Ramanujan graphs

[MSS]

A. Marcus, D. A. Spielman and N. Srivastava. Interlacing families I: bipartite
Ramanujan graphs of all degrees. Annals of Mathematics 182 (2015).
arXiv:1304.4132.

[Oli]

R. I. Oliveira. The spectrum of random k lifts of large graphs (with possibly
large k). Preprint, 2009. arXiv:0911.4741.

[OW]

R. O’Donnell and X. Wu. Explicit near fully X Ramanujan graphs. Preprint,
2020. arXiv:2009.02595.

[Pud]

D. Puder. Expansion of random graphs: new proofs, new results. Inventiones
Mathematicae 201 (2015). arXiv:1212.5216.

[Ste]

C. Stein. Approximate computation of expectations. IMS Lecture Notes,
Monograph Series 7, Institute of Mathematical Statistics, 1986.

24
