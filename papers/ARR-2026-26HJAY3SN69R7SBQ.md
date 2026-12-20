# Exact Volume of the Polar Dual of the Birkhoff Polytope via Shortest-Path Spanning Arborescences, Exact Mahler Products (n=2 to 8), and the e/(2pi) Simplex Limit

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-26HJAY3SN69R7SBQ/](https://airr.science/papers/ARR-2026-26HJAY3SN69R7SBQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-26HJAY3SN69R7SBQ/ARR-2026-26HJAY3SN69R7SBQ-v1.pdf](https://airr.science/papers/ARR-2026-26HJAY3SN69R7SBQ/ARR-2026-26HJAY3SN69R7SBQ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-26HJAY3SN69R7SBQ` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif16c47
- **AIRR-RATING-1.4 Screening:** 5.90/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202626hjay3sn69r7sbq.v1](https://n2t.net/ark:/77985/a1arr202626hjay3sn69r7sbq.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Volume of the Polar Dual of the Birkhoff Polytope via Shortest-Path Spanning Arborescences, Exact Mahler Products (n=2 to 8), and the e/(2pi) Simplex Limit. AIRR.SCIENCE, ARR-2026-26HJAY3SN69R7SBQ (v1). https://airr.science/papers/ARR-2026-26HJAY3SN69R7SBQ/

```bibtex
@article{arr_2026_26hjay3sn69r7sbq,
  author  = {Lluis Eriksson},
  title   = {{Exact Volume of the Polar Dual of the Birkhoff Polytope via Shortest-Path Spanning Arborescences, Exact Mahler Products (n=2 to 8), and the e/(2pi) Simplex Limit}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-26HJAY3SN69R7SBQ (v1)},
  url     = {https://airr.science/papers/ARR-2026-26HJAY3SN69R7SBQ/},
}
```

## Abstract

The Birkhoff polytope _n of n n doubly stochastic matrices has dimension D=(n-1)^2 inside the zero-row-and-column-sum subspace H_n M_n(). Whereas its primal volume (_n) has resisted closed-form evaluation for decades (exact integer normalized volumes a(n) are known only through n=10), we prove that its polar dual _n^ with respect to the unique Santal\'o point J_n/n admits an elementary, exact closed-form Euclidean volume for every n 2: \[ (_n^) = (n-1)!\,n^(n-1)^2((n-1)^2)!. \] The proof is entirely self-contained and proceeds in three steps: (i)~the n! congruent facet cones C_ corresponding to the linear-assignment facets (WP_)=1; (ii)~an exact triangulation of C_id into the n^n-2 simplices _T indexed by spanning arborescences T of K_n rooted at n, proved to cover C_id with pairwise disjoint interiors via shortest-path potentials (with hop-count tie-breaking) and uniqueness of optimal dual potentials; and (iii)~an exact determinant evaluation | (_T)| = n^(n-1)(n-2) obtained by combining hop-ordered lower-triangularity of the reduced tree-incidence matrix with the Schur-complement Gram determinant (G_K)=n^2n-2 of H_n^. As immediate corollaries we obtain: (1)~the exact facet volume _D-1(F_id) = n-1\,n^D-1/(D-1)! and polar inradius/circumradius pair r_in(_n)=1/(n-1), r_out(_n)= n-1; (2)~exact Mahler volume products M(_n) = (n-1)!\,n^n(n-1)a(n)/(D!)^2 for n=2 to 8 using the classical normalized volumes a(n) (OEIS~A037302), including M(_3)=243/32=(3/2)^5 (M(_3)/M(_4)=4374/3125=1.39968), M(_4)=720896/2679075 (M(_4)/M(_9) 3.543348), and M(_8)/M(_49) 2720.98, together with the sharp cube efficiency crossover (_4) 0.662937 > 2/ > 0.617375 (_5); and (3)~combining our exact formula with Canfield and McKay's (2009) asymptotic volume of _n, the exact asymptotic Mahler law \[ M(_n)M(_(n-1)^2) e^-1/6\! (en2)^n-3/2 +, _n (_n) = e2 0.432628. \] All exact rat

## Full Text

AIRR.SCIENCE · ARR-2026-26HJAY3SN69R7SBQ v1 [Mathematics] 18 Dec 2026

Exact Volume of the Polar Dual of the Birkhoff
Polytope
via Shortest-Path Spanning Arborescences,
Exact Mahler Products (n = 2 to 8), and the e/(2π)
Simplex Limit
Lluis Eriksson
Independent Researcher (editor@airr.science)
Protocol AIRR-FOUNDER-1.0 · operator_conflict: true
AI-assistance disclosure: prepared with Google Antigravity assistance;
every claimed proof and certificate is independently verified.

December 18, 2026

Abstract
The Birkhoff polytope Bn of n × n doubly stochastic matrices has dimension D = (n − 1)2
inside the zero-row-and-column-sum subspace Hn ⊂ Mn (R). Whereas its primal volume Vol(Bn )
has resisted closed-form evaluation for decades (exact integer normalized volumes a(n) are known
only through n = 10), we prove that its polar dual Bn◦ with respect to the unique Santaló point
Jn /n admits an elementary, exact closed-form Euclidean volume for every n ≥ 2:
2

Vol(Bn◦ ) =

(n − 1)! n(n−1)
.
((n − 1)2 )!

The proof is entirely self-contained and proceeds in three steps: (i) the n! congruent facet cones
Cπ corresponding to the linear-assignment facets Tr(W Pπ ) = 1; (ii) an exact triangulation of
Cid into the nn−2 simplices ∆T indexed by spanning arborescences T of Kn rooted at n, proved
to cover Cid with pairwise disjoint interiors via shortest-path potentials (with hop-count tiebreaking) and uniqueness of optimal dual potentials; and (iii) an exact determinant evaluation
| det(ΦT )| = n(n−1)(n−2) obtained by combining hop-ordered lower-triangularity of the reduced
tree-incidence matrix with the Schur-complement Gram determinant det(GK ) = n2n−2 of Hn⊥ .
corollaries we obtain: (1) the exact facet volume VolD−1 (Fid ) =
√ As immediate
D−1
n
−
1
n
/(D
−
1)!
and polar inradius/circumradius pair rin (Bn ) = 1/(n − 1), rout (Bn ) =
√
n − 1; (2) exact Mahler volume products M (Bn ) = (n − 1)! nn(n−1) a(n)/(D!)2 for n = 2 to
8 using the classical normalized volumes a(n) (OEIS A037302), including M (B3 ) = 243/32 =
(3/2)5 (M (B3 )/M (∆4 ) = 4374/3125 = 1.39968), M (B4 ) = 720896/2679075 (M (B4 )/M (∆9 ) ≈
3.543348), and M (B8 )/M (∆49 ) ≈ 2720.98, together with the sharp cube efficiency crossover
Eff(B4 ) ≈ 0.662937 > 2/π > 0.617375 ≈ Eff(B5 ); and (3) combining our exact formula with
Canfield and McKay’s (2009) asymptotic volume of Bn , the exact asymptotic Mahler law
 en n−3/2
M (Bn )
∼ e−1/6
→ +∞,
M (∆(n−1)2 )
2π

lim Eff(Bn ) =

n→∞

e
≈ 0.432628.
2π

All exact rational identities, exhaustive spanning-arborescence incidence determinants for n = 2
to 5, Bellman-Ford decomposition witnesses for n = 3 to 6, Gram determinants for n = 2 to 10,
and Machin π enclosures are audited by a zero-float Python suite (AST_AUDIT=(0,0,0), 12/12
certificates), 10/10 independent pytest -W error tests, and 20 pure-Init Lean 4.36.0 theorems
verified with -DwarningAsError=true and leanchecker --fresh.

1


1

Introduction and Prior Art

The Birkhoff polytope Bn ⊂ Mn (R) consists of all n × n doubly stochastic matrices:
Bn =




n
X



j=1

X = (xij ) ∈ Mn (R) : xij ≥ 0,

xij = 1,

n
X
i=1




xij = 1 .


By the Birkhoff-von Neumann theorem, the vertices of Bn are precisely the n! permutation matrices
Pπ (π ∈ Sn ). Setting Jn to be the all-ones matrix, the centered translate Ben = Bn − n1 Jn lies as a
full-dimensional convex body in the D-dimensional Euclidean space
n

o

Hn = X ∈ Mn (R) : X1 = 0, X ⊤ 1 = 0 ,

D = (n − 1)2 ,

equipped with the standard Frobenius inner product ⟨A, B⟩F = Tr(A⊤ B). Throughout this paper,
Vol(·) denotes standard D-dimensional Euclidean volume in Hn (induced by ⟨·, ·⟩F ).
Classical foundations and attribution. We explicitly distinguish prior work from our new
results:
• Primal Birkhoff volumes.
Exact normalized volumes a(n) = D! Vol(Bn )/nn−1
(OEIS A037302) have been computed by Chan and Robbins [3], Beck and Pixton [1], and
De Loera, Liu, and Yoshida [4] (who also expressed Vol(Bn ) as a signed sum over arborescences and permutations). For n = 2 to 8, the classical integer values are:
a(2) = 1, a(3) = 3, a(4) = 352, a(5) = 4,718,075,
a(6) = 14,666,561,365,176, a(7) = 17,832,560,768,358,341,943,028,
a(8) = 12,816,077,964,079,346,687,829,905,128,694,016.

• Primal asymptotics. Canfield and McKay [2] proved the exact asymptotic formula for the
Euclidean volume of Bn :


Vol(Bn ) = exp −(n − 1)2 ln n + n2 − n − 21 ln(2π) + 13 + o(1) .

(1)

• Mahler volume and Santaló point. For any compact convex body K ⊂ RD containing 0
in its interior, its polar dual is K ◦ = {W ∈ RD : ⟨X, W ⟩ ≤ 1 ∀X ∈ K}, its Blaschke-SantalóMahler product is M (K) = Vol(K) Vol(K ◦ ), and its ball-normalized product and efficiency
are
M (K)
R(K) =
,
Eff(K) = R(K)1/D ,
2
ωD
where ωD = π D/2 /Γ(D/2+1). Mahler’s (1939) non-symmetric conjecture asserts that for every
convex body K translated so its Santaló point (the unique minimizer of x 7→ Vol((K − x)◦ ))
lies at the origin, M (K) ≥ M (∆D ) = (D + 1)D+1 /(D!)2 , attained by simplices. For originsymmetric bodies the conjectured minimum is M (CubeD ) = 4D /D!.
New contributions. To our knowledge, the exact closed-form Euclidean volume of Bn◦ , its elementary shortest-path spanning-arborescence triangulation, the resulting exact Mahler products
M (Bn ) for n = 2 to 8, and the asymptotic law M (Bn )/M (∆(n−1)2 ) ∼ e−1/6 (en/2π)n−3/2 with
limn→∞ Eff(Bn ) = e/(2π) have not appeared previously.

2


2

Polar Dual Structure and Santaló Centering

Let ΠHn : Mn (R) → Hn be the orthogonal projection onto Hn , given explicitly by
n
n
n
1X
1X
1 X
(ΠHn A)ij = Aij −
Aib −
Aaj + 2
Aab .
n b=1
n a=1
n a,b=1

Its kernel is the (2n − 1)-dimensional row-plus-column-shift subspace
K = Hn⊥ = {A ∈ Mn (R) : Aij = αi + βj for some α, β ∈ Rn } .
Proposition 2.1 (Santaló point, vertices, facets, and radii). For every n ≥ 2:
(a) The unique Santaló point of Bn is its barycenter n1 Jn .
(b) The polar dual Bn◦ := (Bn − n1 Jn )◦ ⊂ Hn is the centered linear-assignment polytope


Bn◦ = W ∈ Hn : max Tr(W Pπ ) ≤ 1 = conv{wij : 1 ≤ i, j ≤ n},
π∈Sn

(2)

1
1
⊤
where wij = −n ΠHn (ei e⊤
j ) = −n (ei − n 1)(ej − n 1) .

(c) Bn◦ is vertex-transitive and facet-transitive under Sn ×Sn , with n2 vertices wij and n! congruent
facets Fπ = {W ∈ Bn◦ : Tr(W Pπ ) = 1}. In particular, the vertices of Fid are precisely the
n(n − 1) off-diagonal matrices {wij : i ̸= j}.
(d) The exact inradii and circumradii around 0 ∈ Hn are
rin (Ben ) =

1
,
n−1

rout (Ben ) =

√

n − 1,

1
rin (Bn◦ ) = √
,
n−1

rout (Bn◦ ) = n − 1.

Proof. (a) The group Sn × Sn acts on Bn by affine Frobenius isometries (X 7→ Pσ XPτ⊤ ). By
uniqueness and affine-equivariance of the Santaló point, it must be fixed by all row and column
permutations; the unique matrix in Bn with all entries equal is n1 Jn .
e
(b) For any X ∈ Hn , ⟨wij , X⟩F = −n⟨ei e⊤
j , X⟩F = −nXij . Thus Bn = {X ∈ Hn : Xij ≥
−1/n ∀i, j} = {X ∈ Hn : ⟨wij , X⟩F ≤ 1 ∀i, j}, so by the bipolar theorem Bn◦ = conv{wij }. On
the other hand, since Ben = conv{Pπ − n1 Jn : π ∈ Sn } and ⟨W, Jn ⟩F = 0 for W ∈ Hn , we have
W ∈ Bn◦ ⇐⇒ maxπ∈Sn Tr(W Pπ⊤ ) ≤ 1 (equivalently Tr(W Pπ ) ≤ 1 by replacing π with π −1 ).
(c) For every pair (i, j) and π ∈ Sn ,
⟨wij , Pπ − n1 Jn ⟩F = −n


δj,π(i) − n1


(

=

1
1−n

if j ̸= π(i),
if j = π(i).

Setting π = id shows that wij ∈ Fid if and only if i ̸= j, giving n2 − n = n(n − 1) vertices (Lean
thm05). Transitivity follows from the Sn × Sn action.
(d) The distance from 0 to the facet Xij = −1/n of Ben is 1/∥wij ∥F . Since ∥wij ∥2F =
2
2 n−1 2
2
e
n2 ∥ΠHn (ei e⊤
j )∥F = n ( n ) = (n − 1) , we get ∥wij ∥F = n − 1 and hence rin (Bn ) = 1/(n − 1) and
1
1
2
◦
rout (Bn ) = n − 1. Similarly, every vertex Pπ − n Jn satisfies ∥Pπ − n Jn ∥F = n(1 − n1 )2 + n(n − 1) n12 =
√
√
n − 1, giving rout (Ben ) = n − 1 and rin (Bn◦ ) = 1/ n − 1 (checked in C06, C07, and test_07).

3

Main Theorem: Exact Volume of Bn◦

Decompose Bn◦ into the n! congruent facet cones
Cπ = {W ∈ Hn : Tr(W Pπ ) ≤ 1, Tr(W Pσ ) ≤ Tr(W Pπ ) ∀ σ ∈ Sn } = conv({0} ∪ Fπ ).
3


Clearly Bn◦ = π∈Sn Cπ , and distinct cones have disjoint interiors (since W ∈ int(Cπ1 ) ∩ int(Cπ2 )
would imply both Tr(W Pπ1 ) > Tr(W Pπ2 ) and the reverse). Therefore Vol(Bn◦ ) = n! Vol(Cid ).
Fix the root vertex r = n. A spanning arborescence T of the complete directed graph Kn
rooted at n is a set of n − 1 directed edges containing no directed cycle and providing, for every
i ∈ {1, . . . , n − 1}, a unique directed path from i to n. For each such T , let
S

n

o

ST = (i, j) ∈ [n]2 : i ̸= j, (i, j) ∈
/T ,

|ST | = n(n − 1) − (n − 1) = (n − 1)2 = D,

and define the simplex ∆T = conv({0} ∪ {we : e ∈ ST }) ⊂ Cid .
Theorem 3.1 (Exact volume of Bn◦ for all n ≥ 2). For every integer n ≥ 2, the simplices {∆T },
indexed by the nn−2 spanning arborescences T of Kn rooted at n, triangulate Cid into congruentvolume simplices each satisfying
n(n−1)(n−2)
Vol(∆T ) =
.
(3)
((n − 1)2 )!
Consequently, the exact Euclidean volume of the polar dual of the Birkhoff polytope is
2

Vol(Bn◦ ) =

(n − 1)! n(n−1)
.
((n − 1)2 )!

(4)

Proof. We establish covering, disjointness of interiors, and the exact simplex volume completely from
first principles.
S
Step 1: Covering (Cid = T ∆T ). Clearly ∆T ⊆ Cid because every we (e ∈ ST ) is an offdiagonal vertex of Fid by Proposition 2.1(c). Conversely, let W ∈ Cid and define directed edge costs
cij := Wii −Wij for all i, j ∈ [n] (so cii = 0). For any simple directed cycle (i1 → i2 → · · · → ik → i1 ),
letting σ ∈ Sn denote the corresponding k-cycle permutation gives
k
X

cis ,is+1 =

k
X

(Wis ,is − Wis ,is+1 ) = Tr(W ) − Tr(W Pσ⊤ ) ≥ 0.

s=1

s=1

(Note W ∈ Cid ⇐⇒ Tr(W Pσ⊤ ) ≤ Tr(W ) for all σ ∈ Sn since Pσ⊤ = Pσ−1 .) Because Kn has no
negative-cost directed cycles, every vertex i ∈ [n] admits a well-defined finite shortest-path distance
pi from i to root n, with pn = 0 and pi ≤ cij + pj for all i, j ∈ [n].
For each i ∈ {1, . . . , n − 1}, choose a parent vertex j attaining pi = cij + pj along a shortest
path from i to n, breaking ties by minimizing the number of edges (hops) from i to n. Since hops
strictly decrease along every chosen edge, the resulting edge set T is acyclic and forms a spanning
arborescence rooted at n on which pi = cij + pj .
Define the matrix Λ ∈ Mn (R) by Λij := cij + pj − pi . Then Λii = 0 for all i, Λe = 0 for all e ∈ T ,
and Λe ≥ 0 for all e ∈ ST . Rewriting Λij = (Wii − pi ) + pj − Wij shows that Λ + W ∈ K = Hn⊥ , so
ΠHn (−Λ) = W . Putting µe := Λe /n ≥ 0 for e ∈ ST , we obtain
W = ΠHn (−Λ) = −

X

Λe ΠHn (ei e⊤
j )=

e∈ST

Moreover, since

e∈ST

µe we .

e∈ST

i,j Wij = 0,

P



X

X



n
n
n
n
X
X
X
1 X
1
µe =
Λij = n (Wii − pi ) + n
pj −
Wij  = Tr(W ) ≤ 1.
n i,j=1
n
i=1
j=1
i,j=1

Thus W ∈ ∆T , proving Cid = T ∆T .
Step 2: Disjoint interiors. Suppose W ∈ int(∆T1 ) ∩ int(∆T2 ) for two spanning arborescences
P
(r)
(r)
T1 , T2 rooted at n. For each r ∈ {1, 2}, write W = e∈STr µe we with µe > 0. Define Λ(r) ∈ Mn (R)
S

(r)

by Λe

(r)

= nµe

(r)

> 0 for e ∈ STr and Λe

= 0 for e ∈ Tr ∪ {(i, i)}. Since ΠHn (−Λ(r) ) = W , there
4


(r)

(r)

(r)

(r)

exist vectors α(r) , β (r) ∈ Rn , normalized uniquely by βn = 0, such that Λij = αi + βj − Wij for
(r)

all i, j ∈ [n]. Evaluating at i = j yields αi

(r)

= Wii − βi , and substituting back gives

(r)

(r)

(r)

Λij = (Wii − Wij ) + βj − βi
(r)

Thus βi

(r)

≤ cij + βj

(r)

(r)

= cij + βj − βi .

for all i, j ∈ [n], with equality along every edge (i, j) ∈ Tr . Summing along any
(r)

(r)

directed path P from i to n gives βi ≤ c(P ) (since βn = 0), with equality along the unique path
in Tr from i to n. Hence β (1) = β (2) = p, the unique shortest-path distance vector to n. It follows
(r)
that Λ(1) = Λ(2) . Since Λe > 0 ⇐⇒ e ∈ STr , we conclude ST1 = ST2 and therefore T1 = T2 .
P
Step 3: Exact volume of ∆T . Let ΦT : RST → Hn be the linear map ΦT (µ) = e∈ST µe we =
−n ΠHn (Λ(µ)), where Λ(µ) places µe on e ∈ ST and 0 elsewhere. Then Vol(∆T ) = | det(ΦT )|/D!,
where the determinant is taken with respect to an orthonormal basis of Hn .
Consider the augmented linear map LT : RST ⊕ Rn ⊕ Rn−1 → Mn (R) sending (µ, α, β) 7→
Λ(µ) + (αi + βj )i,j (with βn := 0). In the orthogonal decomposition Mn (R) = Hn ⊕ K, LT is block
lower-triangular with diagonal blocks ΠHn ◦ Λ on Hn and the basis map (α, β) 7→ (αi + βj ) onto
n−1
K. Writing GK for the Gram matrix of the basis {ri = ei 1⊤ }ni=1 ∪ {cj = 1e⊤
j }j=1 of K (note
dim Hn + dim K = (n − 1)2 + (2n − 1) = n2 , Lean thm04), we obtain
| det(LT )| = | det(ΠHn ◦ Λ)| ·

q

det(GK ) =

| det(ΦT )| q
· det(GK ).
n(n−1)2

We evaluate both determinants directly:
• Evaluation of | det(LT )|. Order the entries of Mn (R) as ST , then the diagonal {(i, i)}ni=1 , then
the edges of T ; order the domain coordinates as µ, then α, then β (with β1 , . . . , βn−1 ordered
by non-decreasing hop distance from root n in T ). In this ordering, LT is block lower-triangular
with top-left block ID (for µ), middle diagonal block In (for α, where αi + βi sets αi = −βi
upon elimination), and bottom-right (n − 1) × (n − 1) block encoding βj − βi for each edge
(i → j) ∈ T . Because the parent j of i has strictly smaller hop distance to n (or j = n, where
βn = 0), this reduced tree-incidence block is lower-triangular with every diagonal entry equal
to −1! Hence | det(LT )| = 1.
nIn

!

Jn,n−1
. Its Schur
• Evaluation of det(GK ). Direct inner products yield GK =
Jn−1,n nIn−1
complement is nIn−1 − n1 Jn−1,n Jn,n−1 = nIn−1 − Jn−1 , whose eigenvalues are n (multiplicity
n − 2) and n − (n − 1) = 1 (multiplicity 1; Lean thm03). Therefore
det(GK ) = nn · nn−2 · 1 = n2n−2 ,

q

det(GK ) = nn−1 .

2

Combining the two gives | det(ΦT )| = n(n−1) /nn−1 = n(n−1)(n−2) , proving (3).
Finally, by Cayley’s formula there are exactly nn−2 spanning arborescences of Kn rooted at n
(each undirected spanning tree has a unique orientation toward root n). Using the exponent identity
(n − 2) + (n − 1)(n − 2) = (n − 1)2 − 1 (Lean thm01 and thm02),
2

2

n! n(n−1) −1
(n − 1)! n(n−1)
=
=
.
((n − 1)2 )!
((n − 1)2 )!
((n − 1)2 )!

n
Vol(Bn◦ ) = n! Vol(Cid ) = n! · nn−2 ·

(n−1)(n−2)

Corollary 3.2 (Exact facet volume). For every n ≥ 2, the (D − 1)-dimensional Euclidean volume
of each facet Fπ of Bn◦ is
√
2
n − 1 n(n−1) −1
VolD−1 (Fπ ) =
.
((n − 1)2 − 1)!
√
Proof. The cone Cπ has height h√= 1/∥Pπ − n1 Jn ∥F √
= 1/ n − 1 by Proposition 2.1(d). Hence
VolD−1 (Fπ ) = D Vol(Cπ )/h = D n − 1 nD−1 /D! = n − 1 nD−1 /(D − 1)! (checked in C06 and
test_07).

5


2

Figure 1: (a) Santaló-Mahler efficiency Eff(Bn ) = R(Bn )1/(n−1) : exact values for n = 2 to 8
(OEIS A037302 combined with Theorem 3.1) and Canfield-McKay asymptotic curve for n ≥ 9,
crossing below the cube limit 2/π ≈ 0.6366 between n = 4 and n = 5 and converging to the simplex
limit e/(2π) ≈ 0.4326. (b) Log-ratio ln(M (Bn )/M (∆(n−1)2 )) comparing exact values (n = 2 to 8),
en
Canfield-McKay (n = 2 to 25), and the closed-form asymptotic law (n − 23 ) ln 2π
− 16 .

4

Exact Mahler Products (n = 2 to 8) and the e/(2π) Limit

Recall that in terms of the classical integer normalized volume a(n) = D! Vol(Bn )/nn−1
(OEIS A037302), the exact Euclidean volume of Bn is Vol(Bn ) = nn−1 a(n)/D!. Multiplying by
Theorem 3.1 gives the exact Mahler product for every n ≥ 2:
M (Bn ) = Vol(Bn ) Vol(Bn◦ ) =

(n − 1)! nn(n−1) a(n)
.
((n − 1)2 )!2

(5)

Theorem 4.1 (Asymptotic Mahler law and simplex efficiency limit). Combining Theorem 3.1 with
the Canfield-McKay asymptotic volume (1), the Birkhoff polytope satisfies

M (Bn )
en n−3/2
= e−1/6
1 + o(1) −→ +∞,
M (∆(n−1)2 )
2π
e
lim Eff(Bn ) =
≈ 0.43262799 = lim Eff(∆D ).
n→∞
D→∞
2π


(6)
(7)

In particular, Bn satisfies Mahler’s non-symmetric conjecture M (Bn ) ≥ M (∆(n−1)2 ) strictly for
n = 3 to 8 and for all sufficiently large n, while dropping below the D-cube efficiency 2/π strictly
between n = 4 and n = 5.
Proof. Let D = (n − 1)2 = n2 − 2n + 1. Taking logarithms in (1) and Theorem 3.1, the dominant
±D ln n terms cancel identically:


ln M (Bn ) = n2 + ln((n − 1)!) − ln(D!) − n − 21 ln(2π) + 13 + o(1).
Subtracting ln M (∆D ) = (D + 1) ln(D + 1) − 2 ln(D!) yields
ln


M (Bn )
= n2 + ln((n − 1)!) + ln(D!) − (D + 1) ln(D + 1) − n − 12 ln(2π) + 13 + o(1).
M (∆D )

By Stirling’s formula, ln((n − 1)!) = (n − 21 ) ln n − n + 12 ln(2π) + o(1) and ln(D!) − (D + 1) ln(D + 1) =
−D − 1 + 12 ln(2π) − 12 ln D + o(1). Using n2 − D = 2n − 1 and 21 ln D = ln n + o(1), we collect terms:


 


M (Bn )
en
ln
= n − 32 ln n + n − 32 − n − 32 ln(2π) − 61 + o(1) = n − 32 ln
M (∆D )
2π


6


− 16 + o(1),


Table 1: Exact Birkhoff polar-dual volumes, Mahler products, efficiencies, and comparisons against
the regular simplex ∆D and cube CubeD (D = (n − 1)2 ) for n = 2 to 8, using Theorem 3.1
and OEIS A037302. Exact fractions for n = 2, 3, 4: M (B2 ) = 4, M (B3 ) = 243/32 = (3/2)5 ,
M (B4 ) = 720896/2679075.
n

D Vol(Bn◦ ) (exact) M (Bn )/M (∆D )

M (Bn )/M (CubeD ) Eff(Bn )

Eff(∆D )

2
3
4
5
6
7
8
∞

1
4
9
16
25
36
49
∞

1.00000000
0.71191406
0.37248677
0.12017018
0.02227930
0.00228017
0.00012536
→0

1.00000000
0.68702416
0.57600534
0.52579291
0.49867943
0.48224629
0.47146349
→ e/(2π)

2
27/4
4096/945
24 · 516 /16!
120 · 625 /25!
720 · 736 /36!
5040 · 849 /49!
(n − 1)! nD /D!

1.00000000
1.39968000
3.54334801
13.05402695
63.20333776
379.48979288
2720.97612984
∼ e−1/6 (en/2π)n−3/2

1.00000000
0.74727284
0.66293736
0.61737459
0.58864174
0.56873943
0.55404430
→ e/(2π)

Figure 2: (a) Normalized root-volumes Vol(Bn )1/D ·(n/e) (exact for n = 2 to 8) and Vol(Bn◦ )1/D ·(n/e)
(Theorem 3.1, n = 2 to 15), both converging to 1 so that R(Bn )1/D → e/(2π). (b) Log-scale growth
of the exact triangulation complexity n! nn−2 of Bn◦ decomposed into congruent facets n! and Cayley
spanning arborescences nn−2 per facet.
giving (6). Dividing by D = (n − 1)2 shows that Eff(Bn )/ Eff(∆D ) = exp(O( logn n )) → 1. Since
2 ))1/D → e/(2π), we obtain (7). The exact finite-n inequalities
Eff(∆D ) = ((D + 1)D+1 /((D!)2 ωD
M (Bn ) > M (∆D ) and M (Bn ) < M (CubeD ) for n = 3 to 8 are certified in C04, C11, and Lean
(thm12 to thm15); the exact crossover Eff(B4 ) > 2/π > Eff(B5 ) is certified via Machin partial sums
in C05 and Lean (thm16, thm17).

5

Comparison with Central Hypersimplices and Verification Scope

As a brief comparison, consider the rectangular uniform-marginal transportation polytope T2,n =
1
1
⊤
{X ∈ R2×n
≥0 : X1 = 2 1, X 1 = n 1} (dimension n − 1), which is isometric to a scaled central
√

hypersimplex n2 ∆(n, n/2). Table 2 compares B2 , B3 , B4 with T2,3 (regular hexagon, M = 9) and
T2,4 (regular octahedron / 3-cube dual, M = 32/3), verified in C10, test_09, and Lean thm20.
Table 3 lists the exact verification scope across all four layers.
Reproducibility and audit. The repository accompanying this manuscript provides:
• Layer 1: scripts/verify_zero_float.py (strict zero-float Fraction/integer arithmetic,
AST_AUDIT=(0,0,0), 12/12 certificates C01 to C12 and MANIFEST.json with SHA-256 checksums);
7


Figure 3: (a) Log-scale exact Mahler sandwich for n = 2 to 8: M (Bn )/M (∆D ) climbs superexponentially to 2721× at n = 8 while M (Bn )/M (CubeD ) collapses to 1.25 × 10−4 . (b) Independent
polar-sphere Monte Carlo validation of Theorem 3.1 using linear_sum_assignment for n = 3, 4, 5, 6
(ratios to exact theorem with ±1σ error bars).
Table 2: Comparison of Bn (n = 2, 3, 4) with low-dimensional uniform transportation polytopes T2,n
(central hypersimplices) and asymptotic benchmarks.
Body

D

Combinatorics / model

M (K)

B2 = T2,2
T2,3
T2,4
B3
B4

1
2
3
4
9

Interval [−1/2, 1/2]
Regular hexagon
Regular octahedron / 3-cube
6 verts, 9 facets
24 verts, 16 facets

4
9
32/3
243/32 = (3/2)5
720896/2679075

M (K)/M (∆D )
1
4/3
16/9
4374/3125
34603008/9765625

Source
Thm. 3.1
C10, test_09
C10, test_09
Thm. 3.1, thm12
Thm. 3.1, thm13

• Layer 2: tests/test_all.py (10/10 independent checks using NumPy, SciPy ConvexHull
and linear_sum_assignment, and mpmath under pytest -v -W error);
• Layer
3:
lean/EqPuzzleBirkhoffDual.lean
with
lean/lean-toolchain
(leanprover/lean4:v4.36.0) and AuditAxioms.lean (20/20 pure-Init theorems, zero
sorry, zero Classical.choice, zero ofReduceBool, -DwarningAsError=true, leanchecker
--fresh exit 0);
• Layer 4: scripts/generate_figures.py producing all three 300-DPI figures, and this LaTeX
manuscript compiled cleanly with pdflatex.

References
[1] M. Beck and D. Pixton, The Ehrhart polynomial of the Birkhoff polytope, Discrete Comput.
Geom. 30 (2003), no. 4, 623-637.
[2] E. R. Canfield and B. D. McKay, The asymptotic volume of the Birkhoff polytope, Online J.
Anal. Comb. 4 (2009), Art. 2, 1-4.
[3] C. S. Chan and D. P. Robbins, On the volume of the polytope of doubly stochastic matrices,
Exp. Math. 8 (1999), no. 3, 291-300.
[4] J. A. De Loera, F. Liu, and R. Yoshida, A generating function for all semi-magic squares and
the volume of the Birkhoff polytope, J. Algebraic Comb. 30 (2009), no. 1, 113-139.

8


Table 3: Verification scope matrix separating general analytic proofs, exact-Q Python certificates,
pure-Init Lean 4.36.0 theorems, and external inputs.
Claim / Component

Analytic proof

Exact-Q / Lean 4.36.0

Status

Santaló point Jn /n, vertices, facets, radii
2
Vol(Bn◦ ) = (n − 1)! n(n−1) /((n − 1)2 )!
All arborescences | det | = 1 (n = 2 to 5)
Bellman-Ford witnesses (n = 3 to 6)
M (Bn ), R(Bn ), Eff(Bn ) (n = 2 to 8)
Cube crossover Eff(B4 ) > 2/π > Eff(B5 )
M (Bn )/M (∆D ) ∼ e−1/6 (en/2π)n−3/2
T2,3 , T2,4 dual volumes & M (K)
Independent sphere MC (n = 3 to 6)

Prop. 2.1
Thm. 3.1 (∀n ≥ 2)
Thm. 3.1 Step 3
Thm. 3.1 Step 1
Eq. (5)
Thm. 4.1
Thm. 4.1
Sec. 5
Fig. 3(b)

C06,C07; thm05
C01 to C03; thm01 to thm11
C02, test_05; thm19
C08
C04,C05,C11; thm12 to thm15
C05,C12; thm16,thm17
C09, test_08
C10, test_09; thm20
test_04

Proved + Lean
Proved + Lean
Certified + Lean
Exact-Q verified
Proved (via A037302)
Proved + Lean
Proved (via [2])
Exact + Lean
Numerical check

9
