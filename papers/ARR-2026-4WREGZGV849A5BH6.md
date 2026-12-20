# Meeting times on Eulerian digraphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4WREGZGV849A5BH6/](https://airr.science/papers/ARR-2026-4WREGZGV849A5BH6/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4WREGZGV849A5BH6/ARR-2026-4WREGZGV849A5BH6-v1.pdf](https://airr.science/papers/ARR-2026-4WREGZGV849A5BH6/ARR-2026-4WREGZGV849A5BH6-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4WREGZGV849A5BH6` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave83v2
- **AIRR-RATING-1.4 Screening:** 7.90/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264wregzgv849a5bh6.v1](https://n2t.net/ark:/77985/a1arr20264wregzgv849a5bh6.v1)

## How to Cite

> Lluis Eriksson (2026). Meeting times on Eulerian digraphs. AIRR.SCIENCE, ARR-2026-4WREGZGV849A5BH6 (v1). https://airr.science/papers/ARR-2026-4WREGZGV849A5BH6/

```bibtex
@article{arr_2026_4wregzgv849a5bh6,
  author  = {Lluis Eriksson},
  title   = {{Meeting times on Eulerian digraphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4WREGZGV849A5BH6 (v1)},
  url     = {https://airr.science/papers/ARR-2026-4WREGZGV849A5BH6/},
}
```

## Abstract

Sousi asked on the 2016 AIM problem list for the bound mn on the expected time for a walk on a connected Eulerian digraph with m arcs and n vertices to hit a moving target. The problem text admits two readings, and we answer it under both. If the target is an independent copy of the walk, two half lazy walks meet in expected time at most 15mn/16 from any pair of initial vertices, for every mixture of forward and reversed arcs, and at most 12321mn/12544 when the move probability lies in [1/2,2/3]. The directed cycle gives the lower bound mn/2 for even n; the optimal coefficient in [1/2,15/16] is left open. If the target follows a trajectory fixed in advance, the coefficient one fails, already for a fixed target on a simple digraph with 25 vertices and 59 arcs. For this reading we prove the bound 3mn from any start and 2mn from stationarity, the latter sharp. This removes the logarithm from the bound of Boczkowski, Peres and Sousi with explicit constants, answering their question; an O(mn) bound has also been claimed, by a different method, in an unrefereed preprint of Ferudun. On regular digraphs we determine the largest survival probability at every time. Without holding, two independent walks can need cubic time.

## Full Text

AIRR.SCIENCE · ARR-2026-4WREGZGV849A5BH6 v1 [Mathematics] 19 Dec 2026

Meeting times on Eulerian digraphs
Lluis Eriksson
Abstract
Sousi asked on the 2016 AIM problem list for the bound mn on the expected time for a
walk on a connected Eulerian digraph with m arcs and n vertices to hit a moving target.
The problem text admits two readings, and we answer it under both. If the target is an
independent copy of the walk, two half lazy walks meet in expected time at most 15mn/16
from any pair of initial vertices, for every mixture of forward and reversed arcs, and at most
12321mn/12544 when the move probability lies in [1/2, 2/3]. The directed cycle gives the
lower bound mn/2 for even n; the optimal coefficient in [1/2, 15/16] is left open. If the
target follows a trajectory fixed in advance, the coefficient one fails, already for a fixed target
on a simple digraph with 25 vertices and 59 arcs. For this reading we prove the bound 3mn
from any start and 2mn from stationarity, the latter sharp. This removes the logarithm
from the bound of Boczkowski, Peres and Sousi with explicit constants, answering their
question; an O(mn) bound has also been claimed, by a different method, in an unrefereed
preprint of Ferudun. On regular digraphs we determine the largest survival probability at
every time. Without holding, two independent walks can need cubic time.

1

The problem and its two readings

The question. Problem 3.1 of the AIM problem list on Markov chain mixing times [2],
attributed to Perla Sousi, reads as follows. We reproduce the live text, retrieved on 18 December
2026; only the dash between the two fractions is rendered as a slash.
Hitting time of trajectory. Consider a nonreversible (say 23 / 13 ) random walk on an
Eulerian digraph (V, E). Prove that the first time, τ(X (y) ) the random walk hits a moving
t

(y)

target Xt with X0 = y satisfies the following: maxx,y Ex [τ(X (y) ) ] ≤ |E| |V |. Such an upper
t
bound is known for the mixing time. The current best bound on the hitting time of a
|E|
trajectory is |E||V |(1 + log |V
| ).

The quoted bound is Corollary 2.3 of Boczkowski, Peres and Sousi [3], proved for a lazy simple
random walk and an arbitrary deterministic trajectory u = (ut ). Their paper ends Section 2.1
(page 8 of arXiv version 1) with the question whether the logarithmic term can be removed,
that is, whether the expected collision time is O(mn) for all Eulerian digraphs.
The problem text leaves three things open. First, the target law: the notation X (y) with
X0 = y suggests the walk itself started at y and run independently, while the title and the
quoted bound concern a deterministic trajectory. Second, the meaning of a 23 / 13 walk. Third,
laziness. We do not select one reading. Both are answered below, and Table 1 records the
outcome for each.
The model. Let G be a finite connected Eulerian digraph on n ≥ 2 vertices; at each vertex x
the incoming and outgoing degrees both equal dx . Loops and multiple arcs are permitted. Put
P
m = x dx (the number of arcs) and N = mn. Let D be the transition matrix that follows a
uniform outgoing arc and D∗ the one that follows a uniform incoming arc backwards. With
πx = dx /m they are adjoint in L2 (π), and both are irreducible because every cut carries equal
flow in the two directions. For 0 ≤ b ≤ 1 and 0 ≤ p ≤ 1 put
A = bD + (1 − b)D∗ .

P = (1 − p)I + pA,

1

(1)


Thus a walker attempts to move with probability p, and then uses an outgoing arc with
probability b and a reversed incoming arc with probability 1 − b. The lazy simple random walk
of [3] is p = 1/2, b = 1. The 23 / 13 walk of the problem is b = 2/3. Time is discrete and starts
at zero, and in the two walk setting both walkers update simultaneously. A meeting requires
equality at an integer time.
The two readings. For independent copies X, Y of (1) put τ = inf{t ≥ 0 : Xt = Yt }. For a
walk X and a deterministic sequence u = (ut )t≥0 put σ = inf{t ≥ 0 : Xt = ut }. Bounds for σ
that hold uniformly in u also hold for every target process independent of X, by conditioning
on the target. In particular a bound for σ implies the same bound for τ . The converse fails, as
the directed cycle already shows: with p = 1/2, b = 1 and n even, an independent copy started
opposite the walker gives mean n2 /2; a target that starts opposite and advances by one on each
odd step gives mean n(n − 1) (Theorem 4).
Reading

Setting

Result

Status

independent copy
independent copy
independent copy
independent copy
trajectory
trajectory
trajectory
trajectory

p = 1/2, any b
1/2 ≤ p ≤ 2/3, any b
lower bound, cycle
no holding, b = 1
p = 1/2, any b, any start
p = 1/2, any b, stationary start
fixed target, n = 25, m = 59
p = 1/2, d regular

Eτ ≤ 15N/16
Eτ ≤ 12321N/12544
N/(8p(1 − p))
cubic in N possible
Eσ < 3N
Eσ < 2N , sharp
Eσ = 1476 > N
Eσ ≤ m(n − 1), exact

Theorem 1, new
Theorem 1, new
optimal constant open
Proposition 6
Theorem 5
Theorem 5
Theorem 5
Theorem 4

Table 1: Outcome under each reading. For trajectories the coefficient one fails in general, so
under that reading the answer to the problem is negative; the correct order is mn, with best
constant in [2, 3] for arbitrary starts.
Theorem 1. Let X, Y be independent copies of (1), updated simultaneously, with any 0 ≤ b ≤ 1.
For all starting vertices x, y,
15
N
Ex,y τ ≤ 16

(p = 1/2),

63
Ex,y τ ≤ 12321
12544 N < 64 N

(1/2 ≤ p ≤ 2/3).

On the directed cycle with b = 1 the mean at offset j is j(n − j)/(2p(1 − p)), so the best coefficient
for p = 1/2 lies in [1/2, 15/16], and for p = 2/3 in [9/16, 12321/12544]. We do not know the
optimal coefficients.
Exhaustive exact computation over all 125 connected simple Eulerian digraphs with n ≤ 4
(Section 8) gives maximal ratio exactly 1/2 for p = 1/2, b = 1, which suggests that 1/2 may be
the truth. We have no proof.

Prior work and what is new
Prescribed trajectories. Boczkowski, Peres and Sousi [3, Corollary 2.3] prove Eσ ≤ c mn(1+
log(m/n)) with an unspecified absolute constant c for the lazy simple random walk (p = 1/2,
b = 1), and Eσ ≤ cn2 on regular digraphs. Their argument goes through the uniform mixing
time estimate of their Theorem 1.2. Theorem 5 below proves supx Ex σ < 3mn and Eπ σ < 2mn
for every trajectory and every b. It therefore answers their question affirmatively, removes the
factor 1 + log(m/n), and makes the constant explicit. The proof is half a page. It uses only the
resistance bound (6) of Section 3 and the decrease of an L2 energy, and no mixing estimate.
The constant 2 from stationarity is optimal, even for a fixed target (second part of Theorem 5).
2


In October 2026, A. Ferudun posted on Zenodo an unrefereed preprint [7] claiming the bound
tunif (1/4) + 10m(n − 1) = O(mn) for deterministic and independent random targets, for loopless
Eulerian digraphs, by a method based on killed operators and the mixing time bound of [3].
We have not checked that argument, and nothing in this paper depends on it. If it is correct,
the removal of the logarithm, as a statement about order of magnitude, appeared there first.
Theorem 5 is then an independent proof with explicit constants and a sharp stationary constant,
valid for every b and with loops allowed. The preprint also reports a fixed target example with
mean 936 > 918 = mn. We do not use it: the fixed target example in Table 1 is constructed
and verified here.
Independent copies. For independent copies we know of no earlier bound of the form cmn
with c ≤ 1 on Eulerian digraphs. Meeting and coalescence times of reversible walks are studied
by Coppersmith, Tetali and Winkler [5], in Chapter 14 of Aldous and Fill [1], by Oliveira [11],
by Cooper, Elsässer, Ono and Radzik [4], and by Kanade, Mallmann-Trenn and Sauerwald [9].
Those works compare meeting times with hitting times or mixing times of reversible chains.
Our walk is nonreversible unless b = 1/2, and the argument below is different: it uses the
trace of the centered meeting kernel and a resistance estimate averaged against an arbitrary
probability measure. A bound for trajectories implies one for independent copies. The constants
available that way are 3, or tunif (1/4)/(mn) + 10 from [7], both above one. Theorem 1 is the
first coefficient below one that we know of.
Regular digraphs. Pymar and Sousi [12, Theorem 1.4] prove that on a strongly connected
digraph with n vertices whose in and out degrees all equal d ≥ 2, loops and multiple arcs
allowed, a simple random walk hits a fixed target in mean at most d2 n(n − 1), with equality only
for a path with loops. Half laziness doubles this to m(n − 1). Theorem 4 extends the bound to
every prescribed trajectory and to every time horizon, as a stochastic domination, and finds
a moving extremizer in degree one. Sousi and Winkler [13, Theorem 1.3] prove a comparison
of the same type within one graph, the lazy walk on the torus Zdn , where no moving target
survives longer than the fixed antipodal point. On dense simple regular digraphs the bound
cn2 of [3, Corollary 2.3] is better in order than m(n − 1); Theorem 4 is exact over the class of
multigraphs with loops.
Literature search. The search for prior work was limited to the references above and to
searches of arXiv and general web indices for the problem wording, moving targets on Eulerian
digraphs, and nonreversible meeting and coalescence times. Individual steps may well appear
elsewhere; in particular a heavy core with a long path is a classical mechanism for slow hitting.
Notation. To avoid overloading, symbols have one meaning throughout: b is the forward
probability and p the move probability in (1); Γ is an undirected network and RΓ , VΓ its
resistance and resistance average; W = (I + D)/2; Q1 , Q2 , Q are the operators of Section 3,
and K denotes any one of them; EK (f ) = ⟨f, Kf ⟩; M is the meeting time matrix, r, µ, h, H its
averages and centered parts; θ denotes mean hitting times in examples; ζ is the absorption time
of the comparison walk in Theorem 4. All function spaces are real. A kernel F (x, y) acts by
P
P
f 7→ y F (x, y)f (y)πy , so its trace is x πx F (x, x); transition matrices act in the usual way.
Inner products use π or π ⊗ π as appropriate.
Why a trace appears. In the orthogonal decomposition of M (x, y) = Ex,y τ into a constant,
two functions of one variable and a centered kernel H, the constant equals − tr H, because M
3


vanishes on the diagonal. The first step equation for M bounds the energies of the nonconstant
terms. To control the trace and a point evaluation at the same time, we estimate a resistance
average at a mixture of the invariant law and a point mass (Lemma 2 and (7)).

2

A resistance bound for every probability measure

Use unit conductances, counting parallel edges separately. For a connected finite network Γ put
(f (i) − f (j))2
,
2
uv∈E(Γ) (f (u) − f (v))

VΓ (ν) =

RΓ (i, j) = sup P
f

X

νi νj RΓ (i, j),

i,j

where the supremum is over nonconstant f and each undirected edge is counted once. The
ordered pair average VΓ (ν) is twice the variance of ν in the sense of Devriendt, Martin-Gutierrez
and Lambiotte [6]. We need an estimate uniform in ν, including laws supported on a small part
of Γ.
Lemma 2. Suppose Γ has v ≥ 3 vertices and remains connected upon deletion of any one
vertex. Let c be the length of a longest simple cycle. Then for every probability measure ν,
c
max RΓ (i, j) ≤ ,
i,j
4

VΓ (ν) ≤ min

nc

4

,

c v − c o 3v
+
≤
.
6
4
16

Proof. Pointwise bound. Any two distinct vertices lie on a common simple cycle, by the vertex
form of Menger’s theorem. If that cycle has length s ≤ c and splits into arcs of lengths a and
s − a, the two arcs in parallel have resistance a(s − a)/s ≤ s/4. Deleting the other edges can
only increase resistance (Rayleigh monotonicity). Hence RΓ ≤ c/4 and VΓ (ν) ≤ c/4.
Hilbert space form. Let HΓ be the space of functions modulo constants with norm ∥f ∥2 equal
to the energy. For a vertex i let zi ∈ HΓ∗ be evaluation at i minus evaluation at a fixed base
vertex. Then RΓ (i, j) = ∥zi − zj ∥2∗ , and expanding the square,
VΓ (ν) = 2

X

νi ∥zi ∥2∗ − 2

i

X

2

νi zi .

i

∗

(2)

This is concave in ν. Write Φ(Γ) = maxν VΓ (ν).
Cycles. On a cycle Cs of length s ≥ 2 (for s = 2, two parallel edges) the rotations preserve
V, so by concavity the average of the rotations of a maximizer, which is the uniform law, is
again a maximizer. This also follows from [6, Proposition G.4] for node transitive graphs. Since
RCs (0, a) = a(s − a)/s,
X
1 X
1 s−1
s2 − 1
Φ(Cs ) = 2
RCs (i, j) = 2
a(s − a) =
.
s i,j
s a=0
6s

(3)

Ears. By Rayleigh monotonicity VΓ ≤ VΓ′ for every spanning subgraph Γ′ . Start from a
longest cycle Γ0 . While vertices remain outside the current subgraph Γk , pick a component of
the outside vertices. It has at least two distinct neighbours in Γk , since otherwise deleting the
single neighbour would disconnect Γ. Hence there is a path of s ≥ 2 edges whose endpoints
α ̸= β lie in Γk and whose s − 1 interior vertices are new. Let Γk+1 be Γk plus this path. When
no vertex remains outside, Γk is a spanning subgraph. We claim
Φ(Γk+1 ) ≤ Φ(Γk ) +

4

s2 − 1
.
6s

(4)


Number the path 0, 1, . . . , s with 0 = α and s = β. A function f on Γk+1 splits as f = f1 + f2 ,
where f1 agrees with f on Γk and interpolates linearly along the path, and f2 vanishes on Γk .
Since the increments of f1 along the path are constant and those of f2 sum to zero, the energy
splits without cross term:
[

EΓk+1 (f ) = EΓk (f |Γk ) +

s
(
)2
(f (β) − f (α))2 ] X
+
f2 (j) − f2 (j − 1) .
s
j=1

So HΓk+1 = H1 ⊕ H2 orthogonally, and for every functional ℓ, ∥ℓ∥2∗ = ∥ℓ|H1 ∥2∗ + ∥ℓ|H2 ∥2∗ . Fix ν
on Γk+1 and treat the two parts of (2) separately.
On H1 , evaluation at an old vertex i is zi , and at path position j it is (1 − j/s)zα + (j/s)zβ ;
here the z are the old functionals. The norm of H1 dominates EΓk , so dual norms in H1 are
at most those of HΓ∗ k . Let Λ be the random vector obtained by drawing a vertex from ν,
keeping zi for an old vertex and, for path position j, choosing zα or zβ independently with
probabilities 1 − j/s and j/s. Then EΛ equals the ν average of the interpolated functionals,
while by convexity of the squared norm E∥Λ∥2∗ is at least their average squared norm. With ν̃
the law of the vertex selected by Λ,
X

νi νj ∥(ℓi − ℓj )|H1 ∥2∗ ≤ 2 E∥Λ∥2∗ − 2∥EΛ∥2∗ = VΓk (ν̃) ≤ Φ(Γk ).

i,j

On H2 , every old vertex evaluates to zero, and H2 is isometric to the functions on the cycle Cs
obtained by identifying 0 and s, normalized to vanish there. Hence the H2 part equals VCs (ν̂),
where ν̂ moves all old mass to the identified point, and it is at most (s2 − 1)/(6s) by (3). Adding
the two parts proves (4).
Summation. For s ≥ 2, (s2 − 1)/(6s) ≤ (s − 1)/4, since this is 2(s + 1) ≤ 3s. Each ear adds
s − 1 vertices, so summing (4) from Φ(Γ0 ) ≤ c/6 gives VΓ (ν) ≤ c/6 + (v − c)/4. The bounds
c/4 and c/6 + (v − c)/4 are increasing and decreasing in c and cross at c = 3v/4, where both
equal 3v/16.

3

The two copies of each vertex

Let W = (I + D)/2, so W ∗ = (I + D∗ )/2, and set
Q1 = I − W ∗ W,

Q2 = I − W W ∗ ,

Q = (Q1 + Q2 )/2.

Build an undirected bipartite multigraph ΓG on two copies x and x′ of each original vertex: put
dx edges between x′ and x, and one edge between x′ and y for every arc xy of G (Figure 1).

1

2

1′

0

3′

3

3

1

0′

2

2′

0

Figure 1. Two directed circuits share vertex zero. In the network ΓG on the right, each primed
vertex makes one connection for every outgoing arc. The additional edges shown in brown
represent holding. Vertex 0′ has two of them.

Two connectivity. ΓG stays connected after deletion of any one vertex. After deleting x′ ,
every unprimed vertex z reaches x: lift a simple directed path z = z0 , z1 , . . . , zk = x of G to
z0 , z0′ , z1 , z1′ , . . . , zk ; it does not use x′ because the path stops on reaching x. Every remaining
primed vertex w′ is joined to its own w. Reversing G and exchanging the two classes handles
the deletion of an unprimed vertex.
5


The energy identity. For f prescribed on the unprimed class, the 2dx edges at x′ lead to
the neighbours distributed according to the row W (x, ·), so the energy is minimized by the
value W f (x) at x′ , and
min
′

f (x ), x∈V

EΓG (f ) =

X

2dx W (f 2 )(x) − (W f (x))2 = 2m ∥f ∥2 − ∥W f ∥2 = 2m EQ1 (f ),
(

)

(

)

(5)

x

using x πx W (f 2 )(x) = ∥f ∥2 by stationarity. The same holds for Q2 with the reversed digraph.
Hence Q1 , Q2 , Q are positive definite on centered functions.
P

A joint bound on trace and evaluation
For K ∈ {Q1 , Q2 , Q} let GK be the inverse of K on centered functions, extended by zero on
constants. Put ex = 1{x} /πx − 1, so that ⟨ex , f ⟩ = f (x) for centered f , and define
RK (x, y) = ⟨ex − ey , GK (ex − ey )⟩,

SK (x) = ⟨ex , GK ex ⟩,

TK = tr GK .

By Cauchy and Schwarz, RK (x, y) = supf (f (x) − f (y))2 /EK (f ) over nonconstant f . By (5),
RQ1 (x, y) = 2m RΓG (x, y) for unprimed x, y. Lemma 2 applies to ΓG with v = 2n ≥ 4, and a
probability measure ν on V is one on ΓG . Therefore
RK (x, y) ≤ 2m ·

2n
= N,
4

X

νx νy RK (x, y) ≤ 2m ·

x,y

3 · 2n
3N
=
16
4

(6)

for K = Q1 , Q2 . The same bounds hold for Q: for each f , 2/(EQ1 (f ) + EQ2 (f )) ≤ 21 (1/EQ1 (f ) +
1/EQ2 (f )), so RQ ≤ (RQ1 + RQ2 )/2 pointwise.
P
P
Abbreviate T = TQ and Sx = SQ (x). We have x πx ex = 0, and x πx ex ⟨ex , ·⟩ is the
P
identity on centered functions, so x πx Sx = T . In (6) take ν = (1 − q)π + qδx with 0 ≤ q ≤ 1.
P
Since RQ (i, j) = Si + Sj − 2⟨ei , GQ ej ⟩ and i νi ei = qex ,
X

νi νj RQ (i, j) = 2 (1 − q)T + qSx − 2q 2 Sx = 2(1 − q)(T + qSx ).
(

)

i,j

We have proved
(1 − q)(T + qSx ) ≤

3N
8

(0 ≤ q ≤ 1, x ∈ V ),

(7)

56T + 7Sx ≤ 24N.

(8)

and at q = 1/6 and q = 1/8 respectively,
60T + 10Sx ≤ 27N,

4

The energy of a meeting time

Write M (x, y) = Ex,y τ and assume p < 1. The mean is finite: P is irreducible with positive
holding, hence aperiodic, so for some k both walkers are at a chosen vertex at time k with
probability bounded below from any pair of states, and repetition gives a geometric tail. (For
p = 1 finiteness can fail; see Section 7.) The first step equations are
M (x, x) = 0,
where (P ⊗ P )M (x, y) =
r(x) =

)

(x ̸= y),

(9)

′
′
′ ′
x′ ,y ′ P (x, x )P (y, y )M (x , y ). Write

P

X
y

(

M (x, y) = 1 + (P ⊗ P )M (x, y)

πy M (x, y),

µ=

X

πx r(x),

h(x) = r(x) − µ,

x

and H(x, y) = M (x, y) − µ − h(x) − h(y). Then H is symmetric, both its marginals vanish, h
P
is centered, and tr H = x πx (0 − µ − 2h(x)) = −µ.
6


Lemma 3. Assume 1/2 ≤ p < 1 in (1), and any 0 ≤ b ≤ 1. Let U = EQ (h) and V =
P
y πy EQ (H(·, y)). Then for every x
h(x)2 ≤ U Sx ,

µ2 ≤ V T,

(10)

2pU + 4p(1 − p)V ≤ µ.

(11)

1/2

Proof. Evaluation. h(x) = ⟨ex , h⟩ = ⟨GQ ex , Q1/2 h⟩, so h(x)2 ≤ Sx U by Cauchy and Schwarz.
Trace. Let ϕi be an orthonormal eigenbasis of Q on the centered functions, with eigenvalues
P
λi > 0, and Hij = ⟨ϕi , Hϕj ⟩. Then T = i λ−1
i and, by symmetry of H, ⟨ϕi , H(·, y)⟩ = (Hϕi )(y),
P
P
so V = i λi ∥Hϕi ∥2 = i,j λi Hij2 . Hence
µ2 = (tr H)2 =

(X

Hii

)2

≤

(X

i

i

λ−1
i

)( X

)

λi Hii2 ≤ T V.

i

Decomposition. Multiply (9) by M (x, y)πx πy and sum. Diagonal terms vanish, so ⟨M, (I −
P ⊗ P )M ⟩ = ⟨M, 1⟩ = µ. The four components µ1, h ⊗ 1, 1 ⊗ h, H of M are mutually
orthogonal, and P ⊗ P preserves each of the four subspaces (constants; centered functions of x;
of y; kernels with zero marginals) because π is stationary for P . Since (I − P ⊗ P )1 = 0,
µ = 2⟨h, (I − P )h⟩ + ⟨H, (I − P ⊗ P )H⟩.

(12)

The one variable term. ⟨h, (I − P )h⟩ = p⟨h, (I − A)h⟩ = p⟨h, (I − D)h⟩, because ⟨h, D∗ h⟩ =
⟨Dh, h⟩. Expanding ∥W f ∥2 ,
⟨f, (I − D)f ⟩ − EQ1 (f ) = 14 ∥(I − D)f ∥2 ≥ 0,
and likewise with D∗ , Q2 ; averaging, ⟨h, (I − D)h⟩ ≥ EQ (h) = U . So the first term of (12) is at
least 2pU .
The kernel term. Here both adjoints appear. Writing P ⊗ P = (P ⊗ I)(I ⊗ P ) and using
2ab ≤ a2 + b2 ,
⟨H, (P ⊗ P )H⟩ = ⟨(P ∗ ⊗ I)H, (I ⊗ P )H⟩ ≤ 12 ∥(P ∗ ⊗ I)H∥2 + 21 ∥(I ⊗ P )H∥2 .
By symmetry of H, ∥(I ⊗ P )H∥2 = ∥(P ⊗ I)H∥2 . With fy = H(·, y), which is centered,
⟨H, (I − P ⊗ P )H⟩ ≥

X

(

)

πy ∥fy ∥2 − 21 ∥P fy ∥2 − 21 ∥P ∗ fy ∥2 .

(13)

y

Let PD = (1 − p)I + pD and PD∗ = (1 − p)I + pD∗ . Then P = bPD + (1 − b)PD∗ and
P ∗ = bPD∗ + (1 − b)PD , so by convexity of the squared norm
2
∗
2
2
2
1
1
1
1
∗
2 ∥P f ∥ + 2 ∥P f ∥ ≤ 2 ∥PD f ∥ + 2 ∥PD f ∥ .

For a contraction Φ and PΦ = (1 − p)I + pΦ, direct expansion gives
∥f ∥2 − ∥PΦ f ∥2 = p(1 − p) a + p c,

a = ∥f − Φf ∥2 ≥ 0,

c = ∥f ∥2 − ∥Φf ∥2 ≥ 0.

At p = 1/2 this is a/4 + c/2. Because p ≥ 1/2,
p(1 − p) a + p c − 4p(1 − p)

(a

4

+

c)
= p(2p − 1) c ≥ 0.
2

(14)

Apply this to Φ = D and Φ = D∗ , which are contractions of L2 (π) by Jensen’s inequality and
stationarity. Since ∥f ∥2 − ∥W f ∥2 = EQ1 (f ) and ∥f ∥2 − ∥W ∗ f ∥2 = EQ2 (f ), we get
∥f ∥2 − 12 ∥PD f ∥2 − 12 ∥PD∗ f ∥2 ≥ 4p(1 − p) EQ (f ).
With (13), the kernel term of (12) is at least 4p(1 − p)V , which proves (11).
7


A metric inequality. We use the coupling of Gaudio and Polyanskiy [8, proof of Lemma 6].
Run three walks from x, y, z; walks at distinct vertices take independent steps according to P ,
and two walks that have met move identically from then on. Each pair then has the law of two
independent copies up to its meeting time. If the walks from x and z have met by time s and
those from z and y by time s′ , all three coincide from time max(s, s′ ). Hence τxy ≤ τxz + τzy ,
so M (x, y) ≤ M (x, z) + M (z, y), and averaging over z ∼ π gives
M (x, y) ≤ r(x) + r(y) = (µ + h(x)) + (µ + h(y)).

(15)

Proof of Theorem 1
Fix x. For real α, β, (10) and 2st ≤ s2 + t2 give
2αh(x) ≤ U + α2 Sx ,

2βµ ≤ V + β 2 T.

(16)

Let λ, κ > 0 satisfy λU + κV ≤ µ, and choose β with 2κβ = 1 + 2λα. Multiply the two
inequalities in (16) by λ and κ and add:
2λαh(x) + (1 + 2λα)µ ≤ λU + κV + λα2 Sx + κβ 2 T ≤ µ + λα2 Sx + κβ 2 T.
Cancelling µ and using r(x) = µ + h(x),
2λα r(x) ≤ λα2 Sx + κβ 2 T.

(17)

We use two rational choices.
row

λ

κ

α

β

λα2 /(κβ 2 )

bound for 2r(x)/N

1
2

1
4/3

1
8/9

1/3
2/7

5/6
111/112

4/25 ≤ 1/6
512/4107 ≤ 1/8

15/16
12321/12544

4
2
25 9
15
Row 1. By (8), T + 25
Sx ≤ T + 16 Sx ≤ 27
60 N , so (17) gives 3 r(x) ≤ 36 · 20 N , that is 2r(x) ≤ 16 N .
512
8 12321 3
Sx ≤ T + 18 Sx ≤ 73 N , so (17) gives 16
Row 2. By (8), T + 4107
21 r(x) ≤ 9 · 12544 · 7 N , that is
2r(x) ≤ 12321
12544 N .
Row 1 needs U + V ≤ µ and row 2 needs 43 U + 89 V ≤ µ; these are (11) at p = 1/2 and
p = 2/3. For p = 1/2 use row 1. For 1/2 ≤ p ≤ 2/3, put ϑ = 6p − 3 ∈ [0, 1]; a direct expansion
gives

2pU + 4p(1 − p)V − (1 − ϑ)(U + V ) − ϑ 43 U + 89 V = 4 p − 12
(

)

(

)( 2

)

3 − p V ≥ 0,

so by (11) at least one of the two endpoint inequalities holds. It involves only U, V, µ, so the same
row applies to every x. By (15), M (x, y) ≤ 12 (2r(x) + 2r(y)), which is at most 15
16 N , respectively
12321
12544 N , since 15/16 < 12321/12544. Finally 12321 · 64 = 788544 < 790272 = 63 · 12544. For the
cycle, the difference of the two walks is a lazy walk on Zn moving ±1 with probability p(1 − p)
each, and gambler’s ruin gives the mean j(n − j)/(2p(1 − p)); at j = n/2 this is N/(8p(1 − p)),
equal to N/2 at p = 1/2 and 9N/16 at p = 2/3.
□
A computation by hand. In Figure 1 take p = 1/2 and b = 1, and order the vertices
0, 1, 2, 3. Then π = (2, 1, 1, 1)/5 and N = 20, and

(2 1 1 0)

4P =

2200
0022
2002

( 8 −4 −2 −2 )

( 0 34 46 38 )

,

9M =

34 0 52 36
46 52 0 40
38 36 40 0

8

,

16Q =

−8 10 −1 −1
−4 −1 9 −4
−4 −1 −4 9

.


Each off diagonal entry of 16(9M ) − (4P )(9M )(4P )T is 144, which is (9). The mean is
µ = 728/225, with U = 802/3375 and V = 27304/10125. The kernel of GQ is

( 377 −78 −338 −338 )
−78 1092 −468 −468
−338 −468 1172 −28
−338 −468 −28 1172

195 GQ =

,

which one checks from QGQ = I − Π, where Π has every row equal to π; here (GQ f )(x) =
P
y GQ (x, y)f (y)πy . Its diagonal gives
(S0 , S1 , S2 , S3 ) = (29/15, 28/5, 1172/195, 1172/195),

T =

X

πx Sx = 838/195.

x

The largest mean is M (1, 2) = 52/9 = 13N/45.
What is lost, and the open gap. On the directed cycle RQ (0, j) = 4j(n − j), from the
cycle of length 2n in ΓG , and T = (n2 − 1)/3, which approaches N/3 against 3N/8 in (7). Even
a sharp bound on T would not make the triangle inequality (15) and the energy estimate sharp
simultaneously. We expect the optimal coefficient for p = 1/2 to be closer to the lower bound
1/2 than to 15/16, but this remains open.

5

Prescribed targets on regular digraphs

Theorem 4. Let G be d regular, p = 1/2 and 0 ≤ b ≤ 1 in (1). Let Z be the walk on
{0, . . . , 2n − 1} started at n − 1 that steps ±1 with probability 1/(2d) each and stays with
probability 1 − 1/d in the interior, absorbed at 0 and 2n − 1; let ζ be its absorption time. For
every prescribed trajectory, initial law and integer t ≥ 0,
P(σ > t) ≤ P(ζ > t),

Eσ ≤ Eζ = dn(n − 1) = m(n − 1).

For each n ≥ 2 and d ≥ 1 one example with b = 1 gives equality at all times. For d ≥ 2 it is a
path with loops and a fixed target; for d = 1 it is the directed cycle with a moving target.
Proof. Setup. Let ft (i) = P(Xt = i, σ > t) and let Ft (k) be the sum of its k largest values,
with ft,(1) ≥ ft,(2) ≥ · · · the decreasing rearrangement. Then Ft (0) = 0, and Ft (n) = Ft (n − 1)
because ft (ut ) = 0. Since G is regular, P is doubly stochastic. The update is ft+1 = (ft P ) with
the entry at ut+1 set to zero. We claim, for 1 ≤ k < n,
2dFt+1 (k) ≤ Ft (k − 1) + (2d − 2)Ft (k) + Ft (k + 1),
(

(18)

)

which is the same as Ft+1 (k) ≤ Ft (k) − ft,(k) − ft,(k+1) /(2d).
Proof of (18). Let I ′ be a set of k largest entries of ft+1 and I a set of k largest entries of
P
ft . Put wi = P (i, I ′ ) ∈ [0, 1], so i wi = k by double stochasticity. Killing only lowers mass, so
Ft+1 (k) ≤

X

ft (i)wi = Ft (k) −

i

X

ft (i)(1 − wi ) +

i∈I

X

(

)

ft (i)wi ≤ Ft (k) − ℓ ft,(k) − ft,(k+1) ,

i∈I
/

where ℓ = i∈I (1 − wi ) = i∈I
/ wi ; we used ft (i) ≥ ft,(k) on I and( ft (i) ≤ ft,(k+1) off it. It
)
P
1
remains to show ℓ ≥ 1/(2d). If I ′ = I, then ℓ = i∈I P (i, I c ) = 2d
b out(I) + (1 − b) in(I) ,
where out and in count arcs leaving and entering I. These are equal and at least one, since I is
a nonempty proper subset and G is strongly connected. If I ′ ̸= I, pick i ∈ I \ I ′ ; holding gives
P (i, i) ≥ 1/2, so 1 − wi ≥ 1/2 ≥ 1/(2d).
P

P

9


Comparison. Let gt (k) = Pk (ζ > t) for 0 ≤ k ≤ n, with Z started at k. By the first
step equation, g satisfies (18) with equality for 1 ≤ k ≤ n − 1; moreover gt (0) = 0, and
gt (n) = gt (n − 1) by the reflection k 7→ 2n − 1 − k. At time zero F0 (k) ≤ 1 = g0 (k) for k ≥ 1.
The coefficients in (18) are nonnegative, so induction on t gives Ft (k) ≤ gt (k) for all t, k. At
k = n − 1 this is P(σ > t) ≤ P(ζ > t). The mean from k is dk(2n − 1 − k), which solves the first
step equations 2dg(k) = 2d + g(k − 1) + (2d − 2)g(k) + g(k + 1) with zero boundary values; at
k = n − 1 it equals dn(n − 1). The argument allows a different regular digraph and a different b
at every step, with the same n and d. This is a prefix sum argument of the type used by Lovász
and Simonovits [10].
Equality for d ≥ 2. Take the path on 0, . . . , n − 1 with both arc directions, d − 2 loops at
each interior vertex and d − 1 loops at the two ends, as in [12], and the fixed target 0. Folding
{0, . . . , 2n − 1} by j 7→ min(j, 2n − 1 − j) maps Z to the half lazy walk on this path up to
hitting 0; the step from n − 1 to n folds onto a loop at n − 1.
Equality for d = 1. On the directed cycle modulo n take
X0 = ⌈n/2⌉,

ut = ⌈t/2⌉ (mod n).

The process 2Xt − t modulo 2n takes symmetric unit steps, with probability 1/2 each. It has
the parity of t, and Xt = ut exactly when 2Xt − t ∈ {0, 1} modulo 2n. Unfolded, the surviving
range is {2, . . . , 2n − 1} with absorbing states 1 and 2n, and the start is 2⌈n/2⌉. Subtracting
one gives the interval {0, . . . , 2n − 1}, absorbed at both ends, with start n or n − 1, which have
the same law by reflection.

6

Survival on arbitrary Eulerian digraphs

Theorem 5. Take p = 1/2 and any 0 ≤ b ≤ 1 in (1). For every prescribed trajectory, with
p
ρ = 1 − 1/N and every integer t ≥ 0,
Pπ (σ > t) ≤ ρt ,

sup Px (σ > N + t) ≤ ρt .
x

In particular Eπ σ < 2N and supx Ex σ < 3N . The constant two for stationary starts is
optimal, even for a fixed target on simple nonreversible digraphs: on one sequence σ/(2N ) from
stationarity converges in law to an exponential law of mean one. For a fixed target the coefficient
one fails already with n = 25 and m = 59.
Proof. Energy decrease. Let gt (i) = P(Xt = i, σ > t)/πi and Et = ∥gt ∥2 . Densities with respect
to π evolve by P ∗ , so gt+1 is P ∗ gt with the coordinate ut+1 set to zero, and Et+1 ≤ ∥P ∗ gt ∥2 .
Now P ∗ = bW ∗ + (1 − b)W , so by convexity of the squared norm
Et − Et+1 ≥ b ∥gt ∥2 − ∥W ∗ gt ∥2 + (1 − b) ∥gt ∥2 − ∥W gt ∥2 = b EQ2 (gt ) + (1 − b) EQ1 (gt ).
(

)

(

)

Since gt (ut ) = 0, (6) gives gt (i)2 = (gt (i) − gt (ut ))2 ≤ N EQj (gt ) for j = 1, 2 and every i.
Moreover Et ≤ ∥gt ∥2∞ , and Et ≤ ∥gt ∥∞ ⟨gt , 1⟩ ≤ ∥gt ∥∞ because ⟨gt , 1⟩ = P(σ > t) ≤ 1. Hence
Et − Et+1 ≥

∥gt ∥2∞
max(Et , Et2 )
≥
.
N
N

(19)

Consequences. The linear bound gives Et+1 ≤ ρ2 Et . From stationarity g0 ≤ 1, so E0 ≤ 1.
From any start the quadratic bound gives N Et+1 ≤ N Et − Et2 , hence Et+1 (N + Et ) ≤ N Et , that
is 1/Et+1 ≥ 1/Et + 1/N while Et+1 > 0. By induction Et (N + tE0 ) ≤ N E0 , so EN ≤ 1. The

10


√
surviving mass is ⟨gt , 1⟩ ≤ Et . Therefore Pπ (σ > t) ≤ ρt and Px (σ > N + t) ≤ ρt . Summing,
with 1/(1 − ρ) = (1 + ρ)/(1 − ρ2 ) = N (1 + ρ) < 2N ,
Eπ σ =

X

Pπ (σ > t) ≤ N (1 + ρ) < 2N,

Ex σ ≤ N + N (1 + ρ) < 3N.

t≥0

Sharpness. Take the complete bidirected digraph on k ≥ 2 vertices with base o. Attach at
o a directed triangle o → a → a′ → o and a bidirected path o = v0 , v1 , . . . , vl of length l ≥ 1,
all other vertices distinct. Use b = 1 and the fixed target vl . The core, clique and triangle,
has m0 = k(k − 1) + 3 arcs, so n = k + 2 + l and m = m0 + 2l. The graph is simple, and
nonreversible because of the triangle. The mean hitting times from o and from vj are
θ0 = 2l(m0 + l),

θvj = θ0 − 2j(m0 + j),

(20)

and from the other clique vertices, from a and from a′ they are θ0 +2(k −1), θ0 +4 and θ0 +2. To
P
check, recall that for the half lazy walk the first step equation at x reads xy (θx − θy ) = 2dx over
(
)
outgoing arcs. At o the left side is −(k −1)·2(k −1)−4+ θ0 −θv1 = −2(k −1)2 −4+2(m0 +1) =
2(k + 1) = 2do . At a clique vertex the left side is 2(k − 1), at a and a′ it is 2, and along the
path it is 4; and θvl = 0.
Take l = ⌊k 3/2 ⌋. The stationary mass of the core vertices is (m0 + 1)/m → 1, every core
vertex has mean at least θ0 , and θ0 /(2N ) → 1. So the stationary mean is at least (1 − o(1))2N ;
with the upper bound it is (1 + o(1))2N . For k = 14, l = 32 one has N = 11952 and
stationary mean 3039920/249 > N . For the point start o, the condition θ0 > mn reduces to
l(m0 − 2k − 4) > m0 (k + 2); the least value of mn in the family is attained at k = 5, l = 18,
where n = 25, m = 59 and θ0 = 1476 > 1475 = mn.
Limit law. From stationarity the survival functions of σ/(2N ) are bounded by s 7→ ρ⌊2N s⌋ ,
which tend to e−s uniformly and in L1 ([0, ∞)), by domination by 2e−s . Their integrals are
the means, which tend to one. A nonnegative difference of functions with integrals tending to
zero tends to zero in L1 , so the survival functions converge in L1 to e−s . Monotone functions
converging in L1 to a continuous limit converge at every point s > 0, by comparison with
averages over neighbouring intervals.

7

Without holding

Proposition 6. For each l ≥ 2 there is a simple aperiodic Eulerian digraph with n = 2l and
m = 2l + 1 on which two independent outgoing walks without holding (p = 1, b = 1) have
expected meeting time (1 + o(1))l3 /2 from a suitable start. Already for l = 7 one mean is
212 > 210 = mn.
Proof. Join two directed cycles of lengths l and l + 1 at a single hub. Coprimality gives
aperiodicity. Let φj be the mean with one walk at the hub and the other j steps before
returning to it, 1 ≤ j ≤ l, and φ0 = 0. Before the latter returns, the walks cannot meet, since
on any shared part they move at the same speed with a nonzero offset. When it returns, j steps
later, the first walk has entered either circuit with probability 1/2, and its remaining distance
to the hub is l − j or l + 1 − j. Thus
2φj = 2j + φl−j + φl+1−j ,

φj = j 2l2 + 2l + 1 − (2l + 1)j ,
(

)

and substitution verifies the formula. The solution is unique: from j < l two successive choices
can reach l − j and then j + 1, and from l one reaches 0, so the offset chain is absorbed with a
geometric tail. Taking j = ⌈l/2⌉ gives both claims.
11


The outgoing walk without holding thus admits no absolute coefficient. With directional bias,
b = 2/3 and p = 1, the parity obstruction is simpler: on an even directed cycle, walkers in
opposite parity classes never meet.

8

Reproducibility and the scope of the formal check

The proofs above are complete on paper and do not depend on computation. The review bundle
contains the following files; all arithmetic in Python is exact (rational) and an AST audit
confirms that no floating point literal, complex literal or true division occurs.
exact.py and verify.py. exact.py solves (9) over the rationals on unordered pairs, checks
the solution against the full matrix equation and the metric inequality, computes GQ , Sx and T ,
and independently computes the network resistances of ΓG by grounding a vertex and inverting
the reduced Laplacian, which checks (5) for both orientations. It then checks every inequality
of Section 4 exactly. verify.py regenerates certificate.json and compares it byte for byte.
It covers the example of Figure 1, the census below, the prefix inequality (18) for all regular
digraphs in the census at b = 1 through time six from every point start and every target choice,
equality in Theorem 4 through time 48 for d ∈ {1, 2, 5} and 2 ≤ n ≤ 17, the examples of
Theorem 5 and Proposition 6.
n

graphs

(p, b) = (1/2, 1)

(3/5, 2/3)

(2/3, 1)

2
3
4

1
6
118

1/2
4/9
1/2

25/48
25/72
5/16

9/16
1/2
9/16

Maxima of M (x, y)/N over vertices and over all labelled strongly connected Eulerian digraphs
without loops or parallel arcs (opposite arcs allowed).

crosscheck.py. An independent recomputation that does not import exact.py. It
enumerates the graphs afresh, solves (9) with sympy on all n2 ordered pairs, obtains Sx by
solving Qg = ex with the constraint ⟨g, 1⟩ = 0, and verifies Theorem 4 by brute force over all
target sequences (not via (18)) through time six on every regular graph of the census, and by
direct simulation of the killed chains of the extremal examples through time 48. It reproduces
the four values Sx , T = 838/195, the matrix M of Figure 1 and every entry of the census table,
including 5/16.
Meeting.lean. The file imports only Init and builds with Lean 4.36.0 under lake build
with warnings treated as errors. It has 35 theorems, no sorry, and depends only on the axioms
propext, Classical.choice and Quot.sound. Its scope is limited to scalar and combinatorial
bookkeeping. It does not formalize networks, operators, Markov chains, the coupling, or limits;
the inequalities that encode them ((10), (11), (7), (15), (18), (19)) are proved in this paper and
enter the Lean statements as hypotheses.
The section Meeting.Field is stated for an arbitrary linearly ordered field R, given by the
core classes Lean.Grind.Field and Lean.Grind.OrderedRing. It therefore covers the real
values of p, U , V , Sx , T , h(x), µ and N directly, without clearing denominators. As a separate
check, realcheck/RealInstance.lean imports the compiled module together with Mathlib
(toolchain 4.34.1, the version of the local Mathlib build) and instantiates the main statements
at R. The key signatures, in ASCII notation, are:

12


structure Data (N mu h U V S T : R) : Prop (fields)
0 <= U, 0 <= V, 0 <= S, 0 <= T, h*h <= U*S, mu*mu <= V*T,
60*T + 10*S <= 27*N, 56*T + 7*S <= 24*N
theorem mixtures {N S T : R}
(joint : forall q, 0 <= q -> q <= 1 -> (1-q)*(T+q*S) <= 3/8*N) :
60*T + 10*S <= 27*N /\ 56*T + 7*S <= 24*N
theorem endpoint {p U V mu : R} (hp : 1/2 <= p) (hq : p <= 2/3) (hV : 0 <= V)
(e : 2*p*U + 4*p*(1-p)*V <= mu) : U+V <= mu \/ 4/3*U + 8/9*V <= mu
theorem meeting_bound {N mu hx hy U V Sx Sy T M p : R}
(x : Data N mu hx U V Sx T) (y : Data N mu hy U V Sy T)
(hp : 1/2 <= p) (hq : p <= 2/3) (energy : 2*p*U + 4*p*(1-p)*V <= mu)
(triangle : M <= (mu+hx) + (mu+hy)) :
M <= 12321/12544*N /\ (p = 1/2 -> M <= 15/16*N)
theorem lazy_compare (p a c : R) (hp : 1/2 <= p) (hc : 0 <= c) :
4*p*(1-p)*(a/4 + c/2) <= p*(1-p)*a + p*c
theorem ear_increment (s : R) (hs : 2 <= s) : (s*s-1) <= 6*s*((s-1)/4)
theorem energy_after_N (N : R) (n : Nat) (hn : (n:R) = N) (E : Nat -> R)
(hN : 0 < N) (pos : forall t, 0 <= E t)
(step : forall t, N*E (t+1) <= N*E t - E t * E t) : E n <= 1
theorem all_horizons {n : Int} {d : R} (hn : 2 <= n) (hd : 1 <= d)
(f g : Nat -> Int -> R) (init : ...) (zero : ...) (upper : ...)
(sub : forall t i, 0 < i -> i < n -> 2*d*f (t+1) i <= update d (f t) i)
(rec : forall t i, 0 < i -> i < n -> 2*d*g (t+1) i = update d (g t) i)
(t : Nat) : forall i, 0 <= i -> i <= n -> f t i <= g t i

Here update d f i is f (i − 1) + (2d − 2)f (i) + f (i + 1), and the three elided hypotheses
of all_horizons are the initial, zero and reflection conditions of the proof of Theorem 4.
The field section also contains tangent ((16)), lazy_identity, energy_concave, ear_budget,
geometric_constant, quadratic_decay, mean_formula and mixture_average. The integer
section Meeting contains the ear summation ear_induction for integer ear lengths, the
polynomial identity delay_rec of Proposition 6 with no_hold (φ4 = 212 > 210 at l = 7), the
sixteen equations of the four state example (example_matrix, on the integer matrix 9M and
transitions in quarters), and triangle_from_updates, a discrete maximum principle proof
of the metric inequality for an integer valued M whose update laws are given as finite lists
of equally likely triples. That last statement applies to rational transition probabilities after
scaling and is a check of an alternative argument only; the proof of (15) used in this paper is
the coupling.

References
[1] D. Aldous and J. A. Fill. Reversible Markov Chains and Random Walks on Graphs. Unfinished
monograph, 2002, recompiled 2014. Chapter 14, Interacting particles on finite graphs.
[2] P. Sousi. Hitting time of trajectory. Problem 3.1 in AIM Problem List, Markov chain mixing times,
American Institute of Mathematics, workshop of June 2016. Retrieved 18 December 2026.
[3] L. Boczkowski, Y. Peres and P. Sousi. Sensitivity of mixing times in Eulerian digraphs. SIAM J.
Discrete Math. 32 (2018), 624 to 655. arXiv 1603.05639v1; numbering and pages cited from arXiv
version 1.
[4] C. Cooper, R. Elsässer, H. Ono and T. Radzik. Coalescing random walks and voting on connected
graphs. SIAM J. Discrete Math. 27 (2013), 1748 to 1758.
[5] D. Coppersmith, P. Tetali and P. Winkler. Collisions among random walks on a graph. SIAM J.
Discrete Math. 6 (1993), 363 to 374.
[6] K. Devriendt, S. Martin-Gutierrez and R. Lambiotte. Variance and covariance of distributions on
graphs. SIAM Review 64 (2022), 343 to 359. arXiv 2008.09155v2; numbering from arXiv version 2.

13


[7] A. Ferudun. Hitting moving targets on Eulerian digraphs in O(mn) expected time. Unrefereed
preprint, Zenodo, 6 October 2026. Not used in any proof here.
[8] J. Gaudio and Y. Polyanskiy. Attracting random walks. arXiv 1903.00427, version 2.
[9] V. Kanade, F. Mallmann-Trenn and T. Sauerwald. On coalescence time in graphs: when is coalescing
as fast as meeting? ACM Trans. Algorithms 19 (2023), no. 2, 1 to 46.
[10] L. Lovász and M. Simonovits. Random walks in a convex body and an improved volume algorithm.
Random Structures Algorithms 4 (1993), 359 to 412.
[11] R. I. Oliveira. On the coalescence time of reversible random walks. Trans. Amer. Math. Soc. 364
(2012), 2109 to 2128.
[12] R. Pymar and P. Sousi. A permuted random walk exits faster. ALEA Lat. Am. J. Probab. Math.
Stat. 11 (2014), 185 to 195. arXiv 1304.6704.
[13] P. Sousi and P. Winkler. Mixing times and moving targets. Combin. Probab. Comput. 23 (2014),
460 to 476. arXiv 1210.5236.

14
