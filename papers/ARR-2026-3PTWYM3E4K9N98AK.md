# Resolution of Nikiforov's Turan-Type Graph Energy Problems and an Erdos-Stone-Simonovits Theorem for Schatten p-Norms (1 <= p <= 2)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3PTWYM3E4K9N98AK/](https://airr.science/papers/ARR-2026-3PTWYM3E4K9N98AK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3PTWYM3E4K9N98AK/ARR-2026-3PTWYM3E4K9N98AK-v1.pdf](https://airr.science/papers/ARR-2026-3PTWYM3E4K9N98AK/ARR-2026-3PTWYM3E4K9N98AK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3PTWYM3E4K9N98AK` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem73
- **AIRR-RATING-1.4 Screening:** 8.05/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263ptwym3e4k9n98ak.v1](https://n2t.net/ark:/77985/a1arr20263ptwym3e4k9n98ak.v1)

## How to Cite

> Lluis Eriksson (2026). Resolution of Nikiforov's Turan-Type Graph Energy Problems and an Erdos-Stone-Simonovits Theorem for Schatten p-Norms (1 <= p <= 2). AIRR.SCIENCE, ARR-2026-3PTWYM3E4K9N98AK (v1). https://airr.science/papers/ARR-2026-3PTWYM3E4K9N98AK/

```bibtex
@article{arr_2026_3ptwym3e4k9n98ak,
  author  = {Lluis Eriksson},
  title   = {{Resolution of Nikiforov's Turan-Type Graph Energy Problems and an Erdos-Stone-Simonovits Theorem for Schatten p-Norms (1 <= p <= 2)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3PTWYM3E4K9N98AK (v1)},
  url     = {https://airr.science/papers/ARR-2026-3PTWYM3E4K9N98AK/},
}
```

## Abstract

In his 2016 survey on graph norms, Nikiforov posed two asymptotic problems for the trace norm (graph energy) \|G\|_* = _j=1^n | _j(A(G))|: determining _n f_r(n)\, n^-3/2 for r-partite graphs of order n (Problem~2.35), and deciding whether _r = _n g_r(n)\, n^-3/2 exists and finding its value for K_r+1-free graphs (Problem~2.37). Earlier lower bounds matched the upper bound 12 1 - 1/r only when r is the order of a real symmetric conference matrix (which forces r 2 4 and r - 1 to be a sum of two squares), while no nontrivial asymptotic upper bound was known for K_r+1-free graphs even at r = 2. We resolve both problems for every integer r 2 and establish an Erd os-Stone-Simonovits theorem for graph Schatten p-norms \|G\|_p over 1 p 2. First, using a 4 4 real \ 1\ triple (P_4, Q_4, C_4) satisfying canonical anticommutation relations (CAR), we build via Jordan-Wigner tensor products a block-circulant real symmetric r-partite \ 1\ matrix B^(r) of order N_r = r 4^ (r-1)/2 satisfying (B^(r))^2 = (1 - 1/r) N_r I_N_r for every r 2. This determines the matrix norm limits s_r,p = _r,p = h_r,p = c_r,p = 1 - 1/r for all r 2 and 1 p 2; tensoring B^(r) with symmetric Paley conference matrices over prime-square fields _p_0^2 and applying the Prime Number Theorem yields matching simple r-partite graphs for all n. Second, for any graph H with (H) = r + 1 3 and any p [1, 2), combining Szemer\'edi's Regularity Lemma, a self-contained Embedding Lemma, a low-rank mean and Bernoulli-variance decomposition, and Tur\'an's theorem proves \[ _n f_r,p(n)n^1/2+1/p = _n g_p(n, K_r+1)n^1/2+1/p = _n g_p(n, H)n^1/2+1/p = 12 1 - 1r, \] whereas for bipartite H K_s,t with at least one edge, g_p(n, H) = O(n^1/2+1/p-1/(2s)) = o(n^1/2+1/p). Third, for p 2, the normalized limit jumps by a factor of 2 to 1 - 1/r at p = 2, equals 2^1/p - 1 n asymptotically for every H with (H) = 3 and all p 2, and obeys sharp

## Full Text

AIRR.SCIENCE · ARR-2026-3PTWYM3E4K9N98AK v1 [Mathematics] 19 Dec 2026

Resolution of Nikiforov’s Turán-Type Graph Energy Problems and
an Erdős-Stone-Simonovits Theorem for Schatten p-Norms
(1 ≤ p ≤ 2)
Lluis Eriksson
December 2026

Abstract
In his 2016 survey on graph norms,
Pn Nikiforov posed two asymptotic problems for the
trace norm (graph energy) ∥G∥∗ = j=1 |λj (A(G))|: determining limn→∞ fr (n) n−3/2 for
r-partite graphs of order n (Problem 2.35), and deciding whether γr = limn→∞ gr (n) n−3/2
exists and finding its valuepfor Kr+1 -free graphs (Problem 2.37). Earlier lower bounds
matched the upper bound 12 1 − 1/r only when r is the order of a real symmetric conference
matrix (which forces r ≡ 2 (mod 4) and r − 1 to be a sum of two squares), while no nontrivial
asymptotic upper bound was known for Kr+1 -free graphs even at r = 2.
We resolve both problems for every integer r ≥ 2 and establish an Erdős-Stone-Simonovits
theorem for graph Schatten p-norms ∥G∥p over 1 ≤ p ≤ 2. First, using a 4 × 4 real
{±1} triple (P4 , Q4 , C4 ) satisfying canonical anticommutation relations (CAR), we build
via Jordan-Wigner tensor products a block-circulant real symmetric r-partite {±1} matrix
B (r) of order Nr = r · 4⌊(r−1)/2⌋ satisfying (B (r) )2 = (1 − 1/r)Np
r INr for every r ≥ 2. This
determines the matrix norm limits sr,p = ρr,p = hr,p = cr,p = 1 − 1/r for all r ≥ 2 and
1 ≤ p ≤ 2; tensoring B (r) with symmetric Paley conference matrices over prime-square fields
Fp20 and applying the Prime Number Theorem yields matching simple r-partite graphs for
all n → ∞. Second, for any graph H with χ(H) = r + 1 ≥ 3 and any p ∈ [1, 2), combining
Szemerédi’s Regularity Lemma, a self-contained Embedding Lemma, a low-rank mean and
Bernoulli-variance decomposition, and Turán’s theorem proves
r
gp (n, Kr+1 )
gp (n, H)
1
fr,p (n)
1
= lim
= lim 1/2+1/p =
lim
1− ,
n→∞ n1/2+1/p
n→∞ n
n→∞ n1/2+1/p
2
r
whereas for bipartite H ⊆ Ks,t with at least one edge, gp (n, H) = O(n1/2+1/p−1/(2s)
)=
p
o(n1/2+1/p ). Third, for p ≥ 2, the normalized limit jumps by a factor of 2 to 1 − 1/r at
p = 2, equals 21/p−1 n asymptotically for every H with χ(H) = 3 and all p ≥ 2, and obeys
sharp two-sided bounds for r ≥ 3 and p > 2. Finally, we establish quantitative structural
and L1 empirical singular-value stability for near-extremal H-free graphs (1 ≤ p < 2).
The algebraic core, including the all-r theorem for B (r) , is machine-checked in Init-only
Lean 4.36.0 alongside zero-float and 55-digit verification suites.

1

Introduction and Main Results

For a matrix A ∈ Cn×n with singular values σ1 (A) ≥ · · · ≥ σn (A) ≥ 0 and 1 ≤ p < ∞, the
Schatten p-norm is


∥A∥p := 

n
X

1/p

σj (A)p 

.

j=1

When G is a simple graph on n vertices with adjacency matrix A(G), we write ∥G∥p :=
P
∥A(G)∥p . The case p = 1 is the trace (nuclear) norm ∥G∥∗ := ∥G∥1 = nj=1 |λj (A(G))|,
1


introduced by Gutman [7] as graph energy E(G) and developed as a systematic extremal theory
by Nikiforov [14, 16, 17].
√
Koolen and Moulton [10, 11] established the upper bounds ∥G∥∗ ≤ n2 (1 + n) for general
1
graphs of order n and ∥G∥∗ ≤ 2√
n3/2 + 12 n for bipartite graphs, proving asymptotic tightness
2
1
of the constants 12 and 2√
via conference and Hadamard matrices. Extending this framework
2
to r-partite and H-free graphs, Nikiforov [16, 17] defined for integers r ≥ 2 and n ≥ 1:

fr,p (n) := max{∥G∥p : G is r-partite of order n},

fr (n) := fr,1 (n),

and for any fixed graph H,
gp (n, H) := max{∥G∥p : G is H-free of order n},

gr (n) := g1 (n, Kr+1 ).

In [17, Theorem 2.20, Corollary 2.21, Theorem 4.45], Nikiforov proved the non-asymptotic upper
bound
r


1
1 1/2+1/p
1
fr,p (n) ≤
1− n
n
(n ≥ r ≥ 2, 1 ≤ p ≤ 2),
(1)
+ 1−
2
r
r
and in [17, Theorem 2.22, Theorem 4.47] matched the leading constant 12 1 − 1/r when r is
the order of a real symmetric conference matrix (which requires r ≡ 2 (mod 4) and r − 1 to
be a sum of two squares by Belevitch’s theorem). For all other integers r, including every odd
r ≥ 3 and every r ≡ 0 (mod 4), the asymptotic value of fr (n) n−3/2 remained open, leading
Nikiforov [17, Section 2.3] to pose two explicit problems:
p

• Problem 2.35 [17]: Find limn→∞ fr (n) n−3/2 .
• Problem 2.37 [17]: Does the limit γr := limn→∞ gr (n) n−3/2 exist? If yes, find γr .
For Kr+1 -free graphs (Problems 2.36 and 2.37), Nikiforov remarked [17, Section 2.3] that “the
author knows nothing even for g2 (n)” (triangle-free graphs). Subsequent literature on Nikiforov’s
Schatten p-norm problems has focused primarily on Coulson-type integral formulas, trees,
and minimal p-energy over connected or bipartite graphs (see, for example, Arizmendi and
Guerrero [1] and references therein), leaving the maximal r-partite and Kr+1 -free asymptotics
of Problems 2.35 and 2.37 open for general r ≥ 2. Unlike the edge count ex(n, Kr+1 ), the trace
norm ∥G∥∗ is non-monotone under edge addition: approaching the Turán graph Tr (n) collapses
∥G∥∗ from Θ(n3/2 ) to 2(1 − 1/r)n = o(n3/2 ), while non-bipartite triangle-free graphs such as
blow-ups of C5 must be ruled out against bipartite graphs.

1.1

Statement of Main Results

Recall that a matrix B ∈ CN ×N is r-partite if its index set partitions into r disjoint blocks
V1 , . . . , Vr such that all diagonal blocks B[Va , Va ] (1 ≤ a ≤ r) are identically zero. For r ≥ 2
and 1 ≤ p ≤ 2, let sr,p (n), ρr,p (n), hr,p (n), and cr,p (n) denote the maximum of ∥X∥p /n1/2+1/p
over all r-partite n × n matrices X with ∥X∥max ≤ 1 that are, respectively, real symmetric, real,
Hermitian, or complex, and let sr,p := limn→∞ sr,p (n) (and analogously ρr,p , hr,p , cr,p ).
Theorem 1.1 (Fermionic Hadamard-CAR Construction for All r ≥ 2). For every integer r ≥ 2,
let t := ⌊(r − 1)/2⌋, m := 4t , and Nr := rm = r · 4⌊(r−1)/2⌋ . There exists an explicit real
symmetric r-partite matrix B (r) ∈ {−1, 0, 1}Nr ×Nr with r equal parts of size m, zero diagonal
m × m blocks, all off-diagonal entries in {−1, +1}, and flat singular spectrum:
B (r)

2


= (r − 1)4t INr = 1 −

1
Nr INr .
r


Moreover, for every r ≥ 3, every off-diagonal m × m block of B (r) has total entry sum zero.
2

(2)


Corollary 1.2 (Matrix Norm Limits for All r ≥ 2). For every integer r ≥ 2 and every p ∈ [1, 2],
sr,p = ρr,p = hr,p = cr,p =

1
1− .
r

r

In particular, sr,p (n) achieves this limit already over strictly real symmetric r-partite {±1}
matrices as n → ∞.
Remark 1.3 (Order growth of Nr ). The order Nr = r · 4⌊(r−1)/2⌋ = Θ(r · 2r ) in Theorem 1.1
grows exponentially in r. This suffices for all asymptotic limits at fixed r, but is not size-optimal
when conference matrices exist (e.g., r = 6 has a 6 × 6 conference matrix whereas N6 = 96).
Whether polynomial-order real symmetric r-partite {±1} flat-spectrum matrices exist for every
r ≥ 2 remains a natural open question.
Theorem 1.4 (Resolution of Nikiforov Problems 2.35 and 2.37; Erdős-Stone-Simonovits Theorem
for 1 ≤ p < 2). Let H be a fixed finite graph with at least one edge, and let 1 ≤ p < 2.
(a) If χ(H) = r + 1 ≥ 3, then the limits for r-partite, Kr+1 -free, and H-free graphs all exist
and coincide:
fr,p (n)
gp (n, Kr+1 )
gp (n, H)
1
lim
= lim
= lim 1/2+1/p =
n→∞ n1/2+1/p
n→∞ n1/2+1/p
n→∞ n
2

r

1
1− .
r

(3)

In particular, setting p = 1 resolves Nikiforov’s Problem 2.35 and Problem 2.37 for every
r ≥ 2:
r
fr (n)
1
gr (n)
1
lim
1− .
= γr = lim 3/2 =
n→∞ n3/2
n→∞ n
2
r
(b) If H is bipartite (χ(H) = 2), choose integers 1 ≤ s ≤ t with H ⊆ Ks,t . Then for every
n ≥ 1 and every p ∈ [1, 2],
gp (n, H) ≤

q

(t − 1)1/s + (s − 1)n1/s−1 n1/2+1/p−1/(2s) = o n1/2+1/p .

(4)


The regime p ≥ 2 behaves differently because the low-rank mean matrix is no longer negligible
relative to the bulk spectrum. The next proposition records the factor-of-2 jump at p = 2,
determines the exact asymptotic constant for every 3-chromatic forbidden graph across all p ≥ 2,
and gives sharp two-sided bounds for r ≥ 3 and p > 2.
Proposition 1.5 (Behavior for p ≥ 2: Jump at p = 2, Exact Limit for χ(H) = 3, and Bounds
for r ≥ 3). Let H be a fixed graph with χ(H) = r + 1 ≥ 3.
(a) (Jump at pp= 2) Defining γp (H) := limn→∞ gpp
(n, H) n−(1/2+1/p) for p ∈ [1, 2], we have
γp (H) = 12 1 − 1/r for 1 ≤ p < 2 and γ2 (H) = 1 − 1/r = 2 limp→2− γp (H).
(b) (Exact limit for χ(H) = 3 and all p ≥ 2) If χ(H) = 3 (r = 2), then for every p ≥ 2,
lim

n→∞

gp (n, H)
= 21/p−1 .
n

(5)

(c) (Two-sided bounds for r ≥ 3 and p > 2) If χ(H) = r + 1 ≥ 4 (r ≥ 3), then for every p > 2,


1
1−
r

p

r−1
+ p
r

1/p

gp (n, H)
n→∞
n

≤ lim inf

gp (n, H)
≤ lim sup
≤
n
n→∞
3

1
1−
r


p

+


r−1
r2

(6)

p/2 !1/p

.


Notice that the two sides of (6) coincide at p = 2 (both equal 1 − 1/r), coincide in the
limit p → ∞ (both equal 1 − 1/r), and coincide identically at r = 2 (yielding (5)); determining
whether the Turán lower bound in (6) is asymptotically exact for r ≥ 3 and finite p > 2 remains
open.
Finally, the Bernoulli variance defect inside our regularity proof yields a quantitative structural
and spectral stability theorem for 1 ≤ p < 2.
p

Theorem 1.6 (Quantitative Structural and Spectral
p Stability). Let H be a fixed graph with
χ(H) = r + 1 ≥ 3, let 1 ≤ p < 2, and set µr := 12 1 − 1/r. Let (Gn )n≥1 be any sequence of
H-free graphs with |V (Gn )| = n such that
∥Gn ∥p = (µr − o(1)) n1/2+1/p .
Then, as n → ∞:
(a) (Half-Turán edge density) e(Gn ) =

 
1
4


n)
1 − 1r + o(1) n2 , i.e., 2e(G
→ 12 1 − 1r .
n2

(b) (Balanced r-partite half-dense structure) V (Gn ) admits a balanced r-partition V (Gn ) =
P
U1 ⊔ · · · ⊔ Ur with |Ua | − n/r ≤ 1 (1 ≤ a ≤ r) such that ra=1 e(Gn [Ua ]) = o(n2 ) and
dGn (Ua , Ub ) = 12 + o(1) for all 1 ≤ a < b ≤ r.
(c) (L1 empirical singular-value concentration) Denoting the singular values of A(Gn ) by
σ1 (A(Gn )) ≥ · · · ≥ σn (A(Gn )) ≥ 0,
n
1X
σj (A(Gn )) 1
√
−
n j=1
n
2

r

1−

1
−→ 0.
r

(7)

Remark 1.7 (Sharpness of L1 concentration). In Theorem 1.6(c), L1 convergence cannot be
strengthened to L2 convergence: because Gn has average degree 12 (1 − 1/r)n + o(n), its largest
n)
singular value satisfies σ1 (A(Gn )) ≥ 2e(G
= ( 12 (1 − 1/r) + o(1))n, which alone contributes
n
√
1
1
2
2
2
n (σ1 / n − µr ) = 4 (1 − 1/r) + o(1) > 0 to the L distance.

1.2

Outline of the Paper

Section 2 constructs (P4 , Q4 , C4 ), builds the all-t Jordan-Wigner family, proves Theorem 1.1, and
explains how nilpotent CAR generators overcome the obstacle faced by classical Radon-Hurwitz
orthogonal designs. Section 3 combines B (r) with symmetric Paley conference matrices to
prove Corollary 1.2 and the matching simple-graph lower bound. Section 4 proves Theorem 1.4
and Proposition 1.5. Section 5 proves Theorem 1.6. Section 6 documents the Lean 4.36.0
specifications and computational verification suite.

2

Fermionic Hadamard-CAR Construction

The obstacle to solving Nikiforov’s Problem 2.35 was the nonexistence of real symmetric
conference matrices of order r whenever r ̸≡ 2 (mod 4) or r − 1 is not a sum of two squares.
Instead of placing scalars in an r × r conference matrix, we assemble a block-circulant matrix
over Zr whose off-diagonal blocks are 4t × 4t matrices (t = ⌊(r − 1)/2⌋) with entries in {−1, +1}
generated by a real representation of canonical anticommutation relations (CAR).

4


2.1

The Base 4 × 4 Fermionic Hadamard-CAR Triple

Define the two 2 × 2 real symmetric Hadamard matrices
!

A2 :=

!

1 1
,
1 −1

D2 :=

1 −1
.
−1 −1

Direct computation shows that AT2 = A2 , D2T = D2 , A22 = D22 = 2I2 , and A2 D2 + D2 A2 = 0.
Now define three 4 × 4 matrices with all entries in {−1, +1}:
!

P4 :=

!

D2 A2
,
A2 D2

!

A2 D2
,
D2 A2

Q4 :=

C4 :=

A2
A2
.
−A2 −A2

(8)

Lemma 2.1 (Base 4 × 4 CAR Triple). The matrices P4 , Q4 , C4 ∈ {−1, +1}4×4 satisfy all of the
following identities:
(i) P4T = P4 , QT4 = Q4 , and P42 = Q24 = 4I4 .
(ii) C42 = 0 and C4T C4 + C4 C4T = 8I4 .
(iii) P4 Q4 = Q4 P4 , Q4 C4 = C4 Q4 , and Q4 C4T = C4T Q4 .
(iv) C4 P4 + P4 C4 = 0 and C4T P4 + P4 C4T = 0.
(v) 1T4 P4 14 = 1T4 Q4 14 = 1T4 C4 14 = 0, where 14 = (1, 1, 1, 1)T .
Proof. All five properties follow directly from 2×2 block multiplication using AT2 = A2 , D2T = D2 ,
A22 = D22 = 2I2 , and A2 D2 + D2 A2 = 0:
• P42 =

D22 + A22
D2 A2 + A2 D2
A2 D2 + D2 A2
A22 + D22

• C42 =

A22 − A22
A22 − A22
2
2
−A2 + A2 −A22 + A22

!

4I2 0
0 4I2

=

!

= 4I4 , and identically Q24 = 4I4 .

!

= 0.

!

• Since C4T =
C4T C4 =

A2 −A2
, we have
A2 −A2
2A22 2A22
2A22 2A22

!

!

=

4I2 4I2
,
4I2 4I2

C4 C4T =

2A22 −2A22
−2A22 2A22

!

!

=

4I2 −4I2
,
−4I2 4I2

whose sum is C4T C4 + C4 C4T = 8I4 .
• P4 Q4 =

D 2 A2 + A2 D 2
D22 + A22
A22 + D22
A2 D2 + D2 A2

!

=

!

0 4I2
4I2 0

!

= Q4 P4 .
!

A22 − D2 A2 A22 − D2 A2
A22 + A2 D2
A2 D2 + A22
• Q4 C4 =
and
C
Q
=
; since
4
4
D2 A2 − A22 D2 A2 − A22
−A22 − A2 D2 −A2 D2 − A22
A2 D2 = −D2 A2 , these are identical. Taking transposes gives Q4 C4T = C4T Q4 .
!

!

A2 D2 + A22
A22 + A2 D2
D2 A2 − A22 D2 A2 − A22
• C4 P 4 =
and P4 C4 =
; using
2
2
−A2 D2 − A2 −A2 − A2 D2
A22 − D2 A2 A22 − D2 A2
A2 D2 + D2 A2 = 0, we obtain C4 P4 + P4 C4 = 0, and transposing gives C4T P4 + P4 C4T = 0.
• Finally, 1T2 A2 12 = 2 and 1T2 D2 12 = −2, so 1T4 P4 14 = 1T4 Q4 14 = 1T4 C4 14 = 2(2−2) = 0.
5


2.2

Jordan-Wigner Extension and Proof of Theorem 1.1

For any integer t ≥ 0, set m := 4t and define m × m matrices with all entries in {−1, +1} by
(0) = Q(0) = [1]), and for 1 ≤ k ≤ t,
P (t) := P4⊗t , Q(t) := Q⊗t
4 (with P
⊗(k−1)

(t)

Ck := P4

⊗(t−k)

⊗ C4 ⊗ Q4

t

t

∈ {−1, +1}4 ×4 .

(9)

Lemma 2.2 (All-t Jordan-Wigner CAR Algebra). For every integer t ≥ 0 and all 1 ≤ j, k ≤ t:
(i) (P (t) )T = P (t) and (P (t) )2 = 4t I4t .
(t)

(t)

(t)

(t)

(t)

(ii) (Ck )2 = 0 and (Ck )T Ck + Ck (Ck )T = 2 · 4t I4t .
(iii) If j ̸= k, then
(t)

(t)

(t)

(t)

(t)

Cj Ck + Ck Cj = 0,
(t)

(t)

(t)

(t)

(t)

(Cj )T Ck + Ck (Cj )T = 0.

(t)

(t)

(iv) Ck P (t) + P (t) Ck = 0 and (Ck )T P (t) + P (t) (Ck )T = 0.
(t)

(v) If t ≥ 1, then 1T4t Ck 14t = 1T4t P (t) 14t = 0.
Proof. We use the Kronecker mixed-product identity (X1 ⊗ Y1 )(X2 ⊗ Y2 ) = (X1 X2 ) ⊗ (Y1 Y2 )
and Lemma 2.1.
(i) Immediate from P4T = P4 and P42 = 4I4 .
(t)

(t)

(ii) In (Ck )2 , the k-th tensor slot is C42 = 0, so (Ck )2 = 0. Using P4T = P4 , QT4 = Q4 , and
P42 = Q24 = 4I4 ,
(t)

(t)

(t)

(t)

(Ck )T Ck + Ck (Ck )T = (4I4 )⊗(k−1) ⊗ (C4T C4 + C4 C4T ) ⊗ (4I4 )⊗(t−k)
= 4k−1 · 8 · 4t−k I4t = 2 · 4t I4t .
(t)

(t)

(t)

(t)

(iii) By symmetry, assume 1 ≤ j < k ≤ t. Comparing Cj Ck and Ck Cj slot by slot: slots
1, . . . , j − 1 have P42 ; slot j has C4 P4 = −P4 C4 ; slots j + 1, . . . , k − 1 have Q4 P4 = P4 Q4 ;
(t) (t)
(t) (t)
slot k has Q4 C4 = C4 Q4 ; and slots k + 1, . . . , t have Q24 . Thus Cj Ck = −Ck Cj . For
(t)

(t)

(t)

(t)

(Cj )T Ck + Ck (Cj )T : if j < k, slot j has C4T P4 = −P4 C4T while all other slots commute;
if j > k, slot k has P4 C4 = −C4 P4 and slot j has C4T Q4 = Q4 C4T while all other slots
commute.
(t)

(t)

(iv) Comparing Ck P (t) and P (t) Ck , slot k contributes C4 P4 = −P4 C4 , slots below k have P42 ,
(t)
(t)
and slots above k have Q4 P4 = P4 Q4 . Transposing yields (Ck )T P (t) + P (t) (Ck )T = 0.
(v) Since 1Tm1 m2 (X ⊗ Y )1m1 m2 = (1Tm1 X1m1 )(1Tm2 Y 1m2 ), the k-th slot (or first slot for P (t)
when t ≥ 1) contributes factor 0 by Lemma 2.1(v).
Proof of Theorem 1.1. Fix an integer r ≥ 2, set t := ⌊(r − 1)/2⌋ and m := 4t . Define m × m
blocks Au indexed by u ∈ Zr = {0, 1, . . . , r − 1} as follows:

Au :=



0m ,




C (t) ,
u
P (t) ,





 C (t) T ,
r−u

u = 0,
1 ≤ u ≤ t,
r = 2t + 2 and u = t + 1,

(10)

r − t ≤ u ≤ r − 1.

For r = 2, we have t = 0, m = 1, A0 = [0], and A1 = P (0) = [1]. For every r ≥ 2 and every
u ∈ Zr :
6


(1) Au ∈ {−1, +1}m×m for every u ̸= 0, and if r ≥ 3 then t ≥ 1 so 1Tm Au 1m = 0 by
Lemma 2.2(v).
(2) A−u mod r = ATu for every u ∈ Zr (using (P (t) )T = P (t) when 2u = r).
(3) Off-diagonal anticommutation: For all u, v ∈ Zr with u + v ̸≡ 0 (mod r),
Au Av + Av Au = 0m .

(11)

Indeed, if u = 0 or v = 0, this is trivial. If u, v ̸= 0 and u + v ̸≡ 0 (mod r), then u and v
cannot both equal the midpoint r/2, and cannot be conjugate (v ̸= r − u). If one of u, v is
the midpoint r/2, then (11) holds by Lemma 2.2(iv). Otherwise, Au and Av are each of
(t)
(t)
the form Cj or (Cj )T : if they share the same index j, then u + v ̸= r forces u = v, so
Au Av = A2u = 0 by Lemma 2.2(ii) (and its transpose); if their indices differ, then (11) holds
by Lemma 2.2(iii) and its transpose.
Now define the r-partite block-circulant matrix B (r) ∈ {−1, 0, 1}rm×rm by placing block
(B (r) )a,b := A(b−a) mod r in block position (a, b) ∈ Zr × Zr . Since A0 = 0m , all r diagonal m × m
blocks vanish; all off-diagonal entries lie in {−1, +1}. Symmetry holds because
(B (r) )T a,b = (B (r) )b,a


T

= AT(a−b) mod r = A(b−a) mod r = (B (r) )a,b .

To compute (B (r) )2 , fix (a, b) ∈ Z2r and set d := (b − a) mod r. Reindexing u := (c − a) mod r
gives
X
X

(B (r) )2 a,b =
A(c−a) mod r A(b−c) mod r =
Au A(d−u) mod r .
c∈Zr

u∈Zr

• Case d =
̸ 0: The map u 7→ (d − u) mod r is an involution on Zr , and for every u ∈ Zr the
pair (u, v) = (u, (d − u) mod r) satisfies u + v ≡ d ̸≡ 0 (mod r). By (11),
2

X

Au A(d−u) mod r =

u∈Zr

so (B

)


(r) 2
a,b

X

Au A(d−u) mod r + A(d−u) mod r Au = 0m ,


u∈Zr

= 0m .

• Case d = 0: Using the involution u 7→ (−u) mod r and A−u mod r = ATu ,
2

X

Au A−u mod r =

r−1
X

Au ATu + ATu Au .


u=1

u∈Zr

By Lemma 2.2(i) and (ii), each term u ∈ {1, . . . , r − 1} contributes 2 · 4t Im (for u =
̸ r/2 via
(t)
2
t
the CAR anticommutator, and for u = r/2 via 2(P ) = 2 · 4 Im ). Hence

1
1
(B (r) )2 a,a = (r − 1)(2 · 4t Im ) = (r − 1)4t Im = 1 −
Nr Im .
2
r


This proves (2) and completes the proof of Theorem 1.1.
Remark 2.3 (Why classical Radon-Hurwitz orthogonal designs do not directly yield B (r) ).
In design theory, Geramita and Seberry [6] construct amicable and Radon-Hurwitz families of
anticommuting {±1} matrices U1 , . . . , Us satisfying Uk2 = ±mIm (scaled orthogonal involutions
or skew-involutions). Such families cannot directly populate a symmetric Zr -block-circulant
matrix with (B (r) )2 = (r − 1)mIrm whenever d =
̸ 0 admits a fixed point 2u ≡ d (mod r) (which
happens for every d ̸= 0 when r is odd, and for every even d ̸= 0 when r is even): the fixed-point
term A2u would contribute ±mIm ̸= 0 rather than canceling. By contrast, our real {±1} CAR
(t)
(t)
(t)
(t)
(t)
(t)
generators Ck are nilpotent ((Ck )2 = 0) while still satisfying (Ck )T Ck + Ck (Ck )T = 2mIm ,
so fixed points (u = v) and 2-orbits (u =
̸ v) vanish simultaneously for every d ̸= 0 and every
r ≥ 2.
7


3

Simple r-Partite Graph Lower Bound via Paley Matrices

To upgrade Theorem 1.1 from fixed order Nr = r · 4⌊(r−1)/2⌋ to arbitrary large orders n → ∞,
we inflate B (r) by symmetric Paley conference matrices [18] of order q + 1 for odd prime powers
q ≡ 1 (mod 4). Specializing to prime squares q = p20 ≡ 1 (mod 4) (p0 an odd prime) avoids
both the Hadamard conjecture and Dirichlet’s theorem on primes in arithmetic progressions:
the ordinary Prime Number Theorem suffices.
Lemma 3.1 (Symmetric Paley Conference Matrices). For every odd prime power q ≡ 1 (mod 4)
(in particular, for q = p20 with any odd prime p0 ≥ 3), there exists a real symmetric conference
matrix Cq+1 ∈ {−1, 0, 1}(q+1)×(q+1) with zero diagonal, all off-diagonal entries in {−1, +1}, and
2
Cq+1
= qIq+1 . Consequently, the matrix Mq+1 := Cq+1 + Iq+1 is real symmetric with all entries
√
√
√
in {−1, +1}, and every eigenvalue λ of Mq+1 satisfies |λ| ∈ { q − 1, q + 1}, hence |λ| ≥ q − 1.
2
Proof. Let χ : Fq → {−1, 0, 1} be the quadratic character (χ(0) = 0, χ(x) = 1 if x ∈ (F×
q ) ,
×
and χ(x) = −1 otherwise). Since q ≡ 1 (mod 4), −1 is a square in Fq , so χ(−x) = χ(x) for all
x ∈ Fq . Indexing Cq+1 by {∞} ∪ Fq , set (Cq+1 )∞,∞ = 0, (Cq+1 )∞,x = (Cq+1 )x,∞ = 1 for x ∈ Fq ,
and (Cq+1 )x,y = χ(x − y) for x, y ∈ Fq . Then Cq+1 is real symmetric with zero diagonal and
off-diagonal entries in {−1, +1}.
2
To verify Cq+1
= qIq+1 :
2 )
• (Cq+1
∞,∞ =

x∈Fq 1

P

2 = q, and for x ∈ F , (C 2 )
2 P
2
q
q+1 x,x = 1 + y̸=x χ(x−y) = 1+(q−1) = q.

2 )
• For x ∈ Fq , (Cq+1
∞,x =
non-squares.

×
y∈Fq χ(y − x) = 0 because Fq has equal numbers of squares and

P

• For distinct x, z ∈ Fq , set a := z − x ̸= 0 and reindex u := y − x:
2
(Cq+1
)x,z = 1 +

X

χ(u)χ(u − a) = 1 +

u∈Fq \{0,a}

=1+

X


χ 1 − au−1

X


u∈Fq \{0,a}

χ(w) = 1 − χ(1) = 0,

w∈Fq \{0,1}

since u 7→ w = 1 − au−1 bijects Fq \ {0, a} onto Fq \ {0, 1} and

w∈Fq χ(w) = 0.

P

√
√
2
Because Cq+1 is symmetric and satisfies Cq+1
= qIq+1 , its eigenvalues lie in {− q, + q}. Adding
Iq+1 shifts every eigenvalue by +1, so Mq+1 = Cq+1 + Iq+1 is real symmetric with entries in
√
√
√
{−1, +1} and eigenvalues in {1 − q, 1 + q}, each of absolute value at least q − 1.
Proposition 3.2 (Matching Lower Bounds for Matrices and Simple r-Partite Graphs). Fix an
integer r ≥ 2 and p ∈ [1, 2].
(a) For every odd prime power q ≡ 1 (mod 4), setting N := Nr (q + 1) with Nr = r · 4⌊(r−1)/2⌋ ,
the real symmetric r-partite matrix Xr,q
:= B (r) ⊗ (Cq+1 + Iq+1 ) ∈ {−1, 0, 1}N ×N has all N
√
p
q−1
singular values at least (1 − 1/r)N √q+1 , and satisfies
r

∥Xr,q ∥p ≥

1−

√
1 q − 1 1/2+1/p
√
N
.
r q+1

(12)

(b) For every odd prime power q ≡ 1 (mod 4), defining the simple r-partite graph Gr,q of order
N = Nr (q + 1) by
A(Gr,q ) :=


1
JN,r + Xr,q ,
2

JN,r := (Jr − Ir ) ⊗ Jm(q+1) ,

8

(13)


we have for every p ∈ [1, 2]:
1
∥Gr,q ∥p ≥
2

r

√


1 q − 1 1/2+1/p
1
N.
1− √
N
− 1−
r q+1
r

(14)

Moreover, when r ≥ 3, Gr,q has exact half-Turán edge count e(Gr,q ) = 41 (1 − 1/r)N 2 .
(c) Consequently, for every r ≥ 2 and 1 ≤ p < 2,
1
fr,p (n)
lim inf 1/2+1/p ≥
n→∞ n
2

r

1
1− ,
r

and for every r ≥ 2 and 1 ≤ p ≤ 2, lim inf n→∞ sr,p (n) ≥

(15)

1 − 1/r.

p

Proof. Part (a). By Theorem 1.1, all Nr singular values of B (r) equal (1 − 1/r)Nr . By
√
Lemma 3.1, all q + 1 singular values of Mq+1 = Cq+1 + Iq+1 are at least q − 1. Since the
singular values of a Kronecker product are all pairwise products of the singular values of the
factors, every singular value of Xr,q = B (r) ⊗ Mq+1 is at least
p

s

1
√
1−
Nr ( q − 1) =
r


s

1−

 √
q−1
1
N√
.
r
q+1

Raising to the p-th power, summing over all N singular values, and taking the p-th root gives (12).
Note also that Xr,q is real symmetric and r-partite with r equal parts of size m(q + 1) (its
diagonal blocks are 0m ⊗ Mq+1 = 0m(q+1) , and its off-diagonal entries lie in {−1, +1}).
Part (b). On the r diagonal blocks of size m(q + 1), both JN,r and Xr,q are zero; on all
off-diagonal blocks, JN,r has entry +1 and Xr,q has entry in {−1, +1}. Thus A(Gr,q ) ∈ {0, 1}N ×N
is symmetric with zero diagonal and zero diagonal blocks, defining a simple r-partite graph Gr,q
of order N . When r ≥ 3, every off-diagonal block of B (r) has total entry sum zero (Theorem 1.1),
so the total entry sum of Xr,q is zero, yielding 2e(Gr,q ) = 21 1TN JN,r 1N = 12 (1 − 1/r)N 2 .
The eigenvalues of JN,r = (Jr − Ir ) ⊗ Jm(q+1) are (1 − 1/r)N (multiplicity 1), −N/r
(multiplicity r − 1), and 0 (multiplicity N − r). Hence
N
1
1
N + (r − 1) = 2 1 −
N.
∥JN,r ∥p ≤ ∥JN,r ∥1 = 1 −
r
r
r


By the reverse triangle inequality on A(Gr,q ) = 21 Xr,q + 21 JN,r and (12), we obtain (14).
Part (c). Let p1 < p2 < . . . be the odd primes. By the Prime Number Theorem, pj+1 /pj → 1,
so the prime squares qj := p2j ≡ 1 (mod 4) satisfy qj+1 /qj → 1. For any integer n ≥ 10Nr , let
q = p2j be the largest odd prime square such that N := Nr (q + 1) ≤ n. Then N/n → 1 and
√
√
( q − 1)/ q + 1 → 1 as n → ∞.
For simple r-partite graphs, append n − N isolated vertices to Gr,q to form a simple r-partite
graph Gn of order n with identical nonzero spectrum. When 1 ≤ p < 2, we have 1/2 − 1/p < 0,
so (14) yields
r
r
√
 


fr,p (n)
∥Gr,q ∥p
1
1 q − 1 N 1/2+1/p
1
1
1/2−1/p n→∞ 1
≥ 1/2+1/p ≥
1− √
− 1−
n
−−−→
1− .
2
r q+1 n
r
2
r
n1/2+1/p
n
For real symmetric r-partite {±1} matrices of arbitrary order n ≥ 10Nr and any p ∈ [1, 2],
distribute the remaining n − N indices across the r parts of Xr,q and set all newly created
off-block entries to +1 (leaving diagonal blocks zero). Writing the resulting n × n matrix as
e n + En , where X
e n is Xr,q padded with n − N zero rows and columns, the perturbation
Yn = X
En has atpmost 2N (n − N ) + (n − N )2 ≤ 2n(n − N ) nonzero entries, all in {−1, +1}. Thus
∥En ∥2 ≤ 2n(n − N ), and Hölder’s inequality for 1 ≤ p ≤ 2 gives
∥En ∥p ≤ n1/p−1/2 ∥En ∥2 ≤

q

2(1 − N/n) n1/2+1/p = o n1/2+1/p .


9


By the reverse triangle inequality and (12),
∥Yn ∥p
∥Xr,q ∥p − ∥En ∥p
≥
n1/2+1/p
n1/2+1/p
r
r
√
 1/2+1/p q
1 q−1 N
1
n→∞
≥ 1− √
− 2(1 − N/n) −−−→ 1 − .
r q+1 n
r

sr,p (n) ≥

Proof of Corollary 1.2. For any complex r-partite n × n matrix X with parts of sizes n1 , . . . , nr
P
P
( na = n) and ∥X∥max ≤ 1, Cauchy-Schwarz gives ra=1 n2a ≥ n2 /r, so
∥X∥22 =

X

2

2

|Xij | ≤ n −

r
X

n2a ≤

a=1

i,j


1
1−
n2 .
r


By Hölder’s inequality on the n singular values for 1 ≤ p ≤ 2,


∥X∥p = 

n
X

1/p

σj (X) · 1
p



≤

j=1

n
X

1/2

σj (X)

2

n

1/p−1/2

=n

1/p−1/2

r

∥X∥2 ≤

j=1

1−

1 1/2+1/p
n
.
r

Thus cr,p (n) ≤ 1 − 1/r for all n. Since sr,p (n) ≤ ρr,p (n) ≤ cr,pp
(n) and sr,p (n) ≤ hr,p (n) ≤
cr,p (n), Proposition 3.2(c) forces all four limits to exist and equal 1 − 1/r.
p

Remark 3.3 (Self-contained proof of Nikiforov’s non-asymptotic r-partite bound (1)). For
completeness, we note a short proof of (1) valid for arbitrary unbalanced partitions V1 , . . . , Vr
P
(|Va | = na ,
na = n). Write A(G) = 12 S + 12 K, where K is the adjacency matrix of the
complete r-partite graph Kn1 ,...,nr and
− K is r-partite with ∥S∥max ≤ 1. By
p S = 2A(G)
L
1/2+1/p
the proof of Corollary 1.2, ∥S∥p ≤ 1 − 1/r n
. For K = 1n 1Tn − ra=1 Jna , Weyl’s
inequality shows that K has at most one positive eigenvalue λ1 ≥ 0; since tr(K) = 0, we have
∥K∥p ≤ ∥K∥1 = 2λ1 . If λ1 > 0, a Perron eigenvector of K takes a constant value xa on each nonP
P
a
empty Va , satisfying λ1 xa = S0 − na xa (S0 := a na xa > 0), hence ra=1 λ1n+n
= 1. Because
a
t 7→ λ1t+t is concave on [0, ∞), Jensen’s inequality gives 1 ≤ r λ1n/r
+n/r , i.e., λ1 ≤ (1 − 1/r)n. Thus
∥A(G)∥p ≤ 12 ∥S∥p + 21 ∥K∥p ≤ 12

4

p

1 − 1/r n1/2+1/p + (1 − 1/r)n.

Upper Bound via Regularity and Bernoulli Variance; Proofs
of Theorem 1.4 and Proposition 1.5

We now prove the matching upper bound for H-free graphs. Recall that for disjoint nonempty
vertex sets X, Y in a graph G, the edge density is d(X, Y ) := eG (X, Y )/(|X||Y |), and the
pair (X, Y ) is ε-regular if |d(X ′ , Y ′ ) − d(X, Y )| ≤ ε for all subsets X ′ ⊆ X and Y ′ ⊆ Y with
|X ′ | ≥ ε|X| and |Y ′ | ≥ ε|Y |.
We use the standard equipartition variant of Szemerédi’s Regularity Lemma [20, 9] in which
the exceptional set V0 absorbs any integer-division remainder so that all clusters V1 , . . . , Vk have
common size m while |V0 | ≤ εn.
Theorem 4.1 (Szemerédi Regularity Lemma, equipartition variant [20, 9]). For every ε > 0
and every integer t0 ≥ 1, there exist integers M = M (ε, t0 ) ≥ t0 and n0 = n0 (ε, t0 ) ≥ 1 such that
every graph G of order n ≥ n0 admits a vertex partition V (G) = V0 ⊔ V1 ⊔ · · · ⊔ Vk satisfying:
(i) t0 ≤ k ≤ M ;
(ii) |V0 | ≤ εn and |V1 | = · · · = |Vk | = m, with km = n − |V0 | (so m = ⌊(n − |V0 |)/k⌋ when V0
absorbs remainders);
(iii) at most ε k2 unordered pairs {i, j} ⊂ {1, . . . , k} fail to be ε-regular.


10


Lemma 4.2 (Self-Contained Embedding Lemma). Let H be a graph on v := |V (H)| ≥ 3 vertices
with chromatic number χ(H) = r + 1 ≥ 3. Fix η ∈ (0, 1/4), and set
(η/2)v−1
ε :=
,
2v

4v
m0 :=
.
(η/2)v−1


(16)

If a graph G contains r + 1 pairwise disjoint vertex sets W1 , . . . , Wr+1 of common size m ≥ m0
such that every pair (Wa , Wb ) (1 ≤ a < b ≤ r + 1) is ε-regular with density d(Wa , Wb ) ≥ η, then
G contains a copy of H.
Proof. Enumerate V (H) = {w1 , . . . , wv } and fix a proper (r + 1)-coloring c : V (H) → {1, . . . , r +
1}. Since η ∈ (0, 1/4) and v ≥ 3, we have ε < η/2, hence η − ε > η/2, and therefore
(η − ε)v−1 > (η/2)v−1 = 2vε > ε,

(η − ε)v−1 m > 2vεm ≥ (v − 1)εm + (v − 1),

(17)

where the last step uses (η/2)v−1 m ≥ 4v, which implies 12 (η/2)v−1 m ≥ 2v > v − 1, together with
vεm = 12 (η/2)v−1 m.
We embed w1 , . . . , wv greedily as distinct vertices x1 , . . . , xv with xj ∈ Wc(wj ) . After embedding w1 , . . . , wj (0 ≤ j ≤ v), define for each unembedded k > j the candidate set
(j)

Sk :=

\

NG (xi ) ∩ Wc(wk ) ⊆ Wc(wk )


1≤i≤j
wi wk ∈E(H)
(0)

(with Sk = Wc(wk ) ), and let dj (k) := |{1 ≤ i ≤ j : wi wk ∈ E(H)}| ≤ v − 1. We maintain the
(j)

invariant |Sk | ≥ (η − ε)dj (k) m for all k > j. It holds trivially for j = 0.
Assume the invariant holds after step j < v. For every neighbor k > j + 1 of wj+1 in H, we
(j)
have c(wk ) ̸= c(wj+1 ) because c is a proper coloring, and |Sk | ≥ (η − ε)v−1 m ≥ εm by (17).
Let

(j)
(j)
Bk := u ∈ Wc(wj+1 ) : |NG (u) ∩ Sk | < (η − ε)|Sk | .
If |Bk | ≥ εm, then ε-regularity of (Wc(wj+1 ) , Wc(wk ) ) yields
(j)

d(Bk , Sk ) ≥ d(Wc(wj+1 ) , Wc(wk ) ) − ε ≥ η − ε,
contradicting the definition of Bk . Hence |Bk | < εm for each of the at most v − 1 neighbors
S
(j)
k > j + 1 of wj+1 . Removing k Bk and {x1 , . . . , xj } from Sj+1 leaves at least
(j)

|Sj+1 | − (v − 1)εm − j ≥ (η − ε)v−1 m − (v − 1)εm − (v − 1) > 0
(j)

valid choices by (17). Picking any such vertex xj+1 ∈ Sj+1 preserves the invariant for step j + 1.
After v steps, {x1 , . . . , xv } induces a copy of H in G.

4.1

The Bernoulli-Variance Regularity Decomposition

The following lemma extracts both the matching upper bound (Theorem 1.4) and the exact
defect terms needed for stability (Theorem 1.6).
Lemma 4.3 (Regularity Mean-Variance Decomposition). Let H be a graph on v = |V (H)| ≥ 3
vertices with χ(H) = r + 1 ≥ 3. Fix any η ∈ (0, 1/4), define ε and m0 by (16), and set
t0 := ⌈1/ε⌉. Let M = M (ε, t0 ) and n0 = n0 (ε, t0 ) be the constants from Theorem 4.1. Then
for every H-free graph G of order n ≥ max{n0 , 2M m0 }, there exists a regularity partition
V (G) = V0 ⊔ V1 ⊔ · · · ⊔ Vk (t0 ≤ k ≤ M , |V0 | ≤ εn, |V1 | = · · · = |Vk | = m ≥ m0 , km = n − |V0 |)
and an associated Kr+1 -free reduced graph R on {1, . . . , k} (where ij ∈ E(R) iff (Vi , Vj ) is
ε-regular with density dij := d(Vi , Vj ) ≥ η) such that the adjacency matrix A = A(G) decomposes
as A = A + Ae with:
11


(i) rank(A) ≤ k ≤ M and ∥A∥2 ≤ n, hence ∥A∥p ≤ M 1/p−1/2 n for every p ∈ [1, 2];
(ii) the centered residual Ae = A − A satisfies
e 2≤
∥A∥
2

1
1
1−
4
r

 


m2
+ η + 4ε n −
2


2

1
1−
r

 2
k

2

!

− e(R) − 2m


X

2

ij∈E(R)

1
dij −
2

2

,
(18)

where both subtracted defect terms are nonnegative.
Proof. Apply Theorem 4.1 to G with parameters ε and t0 . Since ε < 1/4 and n ≥ 2M m0 , we
have
n − |V0 |
(1 − ε)n
3
m=
≥
≥ m0 ≥ m0 .
k
M
2
Define the reduced graph R on {1, . . . , k} by putting ij ∈ E(R) iff (Vi , Vj ) is ε-regular and
dij ≥ η. By Lemma 4.2, if R contained a copy of Kr+1 , then G would contain a copy of H, a
contradiction. Therefore R is Kr+1 -free, and Turán’s theorem [21] gives
1
e(R) ≤ 1 −
r


 2
k

2

(19)

,

so the first subtracted term in (18) is nonnegative.
Now define the block-constant mean matrix A ∈ Rn×n by
(

Auv :=

dij , u ∈ Vi , v ∈ Vj , ij ∈ E(R),
0,
otherwise,

and set Ae := A − A. Because every row of A is constant on each of V1 , . . . , Vk and zero on V0 , we
have rank(A) ≤ k ≤ M . Moreover, 0 ≤ Auv ≤ 1 for all u, v, so ∥A∥2 ≤ n, and Hölder’s inequality
on the at most k nonzero singular values of A gives ∥A∥p ≤ k 1/p−1/2 ∥A∥2 ≤ M 1/p−1/2 n, proving
(i).
For (ii), partition the ordered vertex pairs V (G) × V (G) into five disjoint classes:
(1) Good cluster pairs (u ∈ Vi , v ∈ Vj with ij ∈ E(R), 2e(R) ordered pairs of clusters): since
Auv ∈ {0, 1} has mean dij on Vi × Vj , the Bernoulli variance identity gives
(Auv − dij ) = m dij (1 − dij ) = m

X

2

2

1
1
− dij −
4
2


2

u∈Vi , v∈Vj

2 !

.

Summing over all 2e(R) ordered edges of R and using k 2 m2 ≤ n2 together with (19),
X

X

i̸=j u∈Vi , v∈Vj
ij∈E(R)

Ae2uv =

X
m2
1
e(R) − 2m2
dij −
2
2
ij∈E(R)


1
1
m2
=
1−
k 2 m2 −
4
r
2


− 2m

X

2


ij∈E(R)

1
dij −
2

1
1
m2
≤
1−
n2 −
4
r
2


− 2m2

X
ij∈E(R)

12

1
1−
r


dij −

 2
k

2

!

− e(R)

2

1
1−
r
1
2

2

2

.

 2
k

2

!

− e(R)


(2) Low-density regular pairs (u ∈ Vi , v ∈ Vj , i =
̸ j, (Vi , Vj ) is ε-regular with dij < η): here
e
Auv = Auv ∈ {0, 1}, so each ordered pair contributes m2 dij < ηm2 , for a total of at most
ηk(k − 1)m2 ≤ ηn2 .
(3) Irregular cluster pairs (u ∈ Vi , v ∈ Vj , (Vi , Vj ) not ε-regular): at most ε k2 unordered pairs,
i.e., at most εk 2 ordered pairs, contributing at most εk 2 m2 ≤ εn2 .


(4) Intra-cluster pairs (u, v ∈ Vi for 1 ≤ i ≤ k): at most km2 = k1 (km)2 ≤ t10 n2 ≤ εn2 .
(5) Exceptional pairs (u ∈ V0 or v ∈ V0 ): at most 2|V0 |n ≤ 2εn2 .
Summing contributions (1) through (5) yields (18).

4.2

Proofs of Theorem 1.4 and Proposition 1.5

Proof of Theorem 1.4. Part (a). Because χ(H) = r + 1, every r-partite graph is both Kr+1 -free
and H-free. Consequently,
fr,p (n) ≤ gp (n, Kr+1 )

and

fr,p (n) ≤ gp (n, H)

(20)

for every n ≥ 1. By Proposition 3.2(c) and (20), the limit inferior
of each of fr,p (n) n−(1/2+1/p) ,
p
gp (n, Kr+1 ) n−(1/2+1/p) , and gp (n, H) n−(1/2+1/p) is at least 21 1 − 1/r.
For the upper bound, let F be any fixed graph with χ(F ) = r + 1 (covering both F = H and
F = Kr+1 ). Fix any η ∈ (0, 1/4), define ε, m0 , t0 , M, n0 as in Lemma 4.3 for F , and let G be any
F -free graph of order n ≥ max{n0 , 2M m0 }. Applying the triangle inequality, Hölder’s inequality
e p ≤ n1/p−1/2 ∥A∥
e 2 , and Lemma 4.3(i) and (ii) (dropping the two nonnegative defect terms
∥A∥
in (18)), we obtain
e p + ∥A∥p
∥A∥
≤
≤
n1/2+1/p
n1/2+1/p

∥G∥p

s 

1
1
1−
4
r


+ η + 4ε + M 1/p−1/2 n1/2−1/p .

Because 1 ≤ p < 2, the exponent 1/2 − 1/p is strictly negative, so letting n → ∞ gives
gp (n, F )
lim sup 1/2+1/p ≤
n→∞ n

s 

1
1
1−
4
r


+ η + 4ε.

Since ε ≤ η/2 and η ∈ (0, 1/4) is arbitrary, letting η → 0+ yields
gp (n, F )
1
lim sup 1/2+1/p ≤
2
n→∞ n

r

1
1− .
r

Combining this upper bound for F = H and F = Kr+1 with (20) establishes (3).
Part (b). Suppose χ(H) = 2 and H ⊆ Ks,t with 1 ≤ s ≤ t. Let G be any H-free (hence
Ks,t -free) graph of order n, with average degree d¯ := 2e(G)/n. By the Kővári-Sós-Turán [12]
double-counting argument, every s-subset of V (G) has at most t − 1 common neighbors, so
X
u∈V (G)

deg(u)
s

!

n
≤ (t − 1)
s

!

≤ (t − 1)

ns
.
s!

If d¯ ≤ s − 1, then 2e(G)
= nd¯ ≤ (s − 1)n. If d¯ > s − 1, Jensen’s inequality applied to the convex
x
extension of x 7→ s on [0, ∞) gives
(d¯ − (s − 1))s
d¯
ns
n
≤n
≤ (t − 1) ,
s!
s
s!
!

13


so d¯ ≤ (t − 1)1/s n1−1/s + (s − 1). In both cases,
∥G∥22 = 2e(G) ≤ (t − 1)1/s n2−1/s + (s − 1)n.
By Hölder’s inequality for 1 ≤ p ≤ 2,
∥G∥p ≤ n1/p−1/2 ∥G∥2 ≤

q

(t − 1)1/s + (s − 1)n1/s−1 n1/2+1/p−1/(2s) ,

which proves (4) (including s = 1, where (s − 1)n1/s−1 = 0 and the bound reduces to

√

t − 1 n1/p ).

Proof of Proposition 1.5. Part (a). For 1 ≤ p < 2, γp (H) = 12 1 − 1/r by Theorem 1.4(a).
p
p
At p = 2, n1/2+1/2 = n and ∥G∥2 = 2e(G), so g2 (n, H) = 2 ex(n, H). By the Erdősp
2
Stone-Simonovits theorem [4, 3], ex(n, H) = (1 − 1/r + o(1)) n2 , hence γ2 (H) = 1 − 1/r =
2 limp→2− γp (H).
Parts (b) and (c). For any r ≥ 2 and p ≥ 2, the Turán graph Tr (n) is r-partite (hence Hfree). When r | n, its nonzero eigenvalues are (1 − 1/r)n (multiplicity 1) and −n/r (multiplicity
1/p
r − 1), giving ∥Tr (n)∥p /n = (1 − 1/r)p + (r − 1)r−p
. For general n, deleting at most r − 1
vertices yields an r-partite subgraph Tr (r⌊n/r⌋), so by interlacing (or adding O(1) isolated
vertices),


gp (n, H)
1 p r − 1 1/p
≥
1−
+ p
.
(21)
lim inf
n→∞
n
r
r
For the upper bound, let G be any H-free graph of order n with singular values σ1 ≥ · · · ≥ σn ≥ 0.
Since A(G) is symmetric and nonnegative, Perron-Frobenius gives σ1 = λ1 (G). By Nikiforov’s
spectral Erdős-Stone-Bollobás theorem [15] and the Erdős-Stone-Simonovits theorem [4, 3], for
every fixed δ ∈ (0, 1/6) and all sufficiently large n:
p

n
X

1
σ1 ≤ 1 − + δ n =: M1 ,
r


σj2 = 2e(G) ≤


j=1

1
1 − + δ n2 =: B2 .
r


• Case r = 2 (part (b)): For all p ≥ 2,
∥G∥pp =

n
X
p

n
X

j=1

j=1

σj ≤ σ1p−2

σj2 ≤ M1p−2 B2 =


1
+δ
2

p−1

np .

Taking p-th roots, letting n → ∞, and then δ → 0+ yields lim supn→∞ gp (n, H)/n ≤ 21/p−1 ,
which matches (21) at r = 2 and proves (5).
1
• Case r ≥ 3 and p > 2 (part (c)): Choose δ ∈ (0, 2r
) and set a := 1 − 1/r + δ ∈ (2/3, 1), so
2
M1 = an and B2 = an . Because 1/2 < a < 1, we have M12 = a2 n2 < B2 < 2a2 n2 = 2M12 ,
hence 0 < B2 − M12 < M12 . Set xj := σj2 ∈ [0, M12 ] (1 ≤ j ≤ n). We claim
n
X
p/2

xj

≤ (M12 )p/2 + (B2 − M12 )p/2 .

j=1
p/2

Indeed, if x1 ≥ B2 −M12 , then x1 ∈ [B2 −M12 , M12 ], and because p/2 > 1 we have nj=2 xj ≤
P
( nj=2 xj )p/2 ≤ (B2 − x1 )p/2 ; since t 7→ tp/2 + (B2 − t)p/2 is convex on [B2 − M12 , M12 ] and
P

attains its maximum at both endpoints,
x1 < B2 − M12 , then
n
X
p/2

xj

j=1

p/2
≤ (M12 )p/2 + (B2 − M12 )p/2 . If instead
j=1 xj

Pn

n
p/2−1 X
≤ x1
xj ≤ (B2 − M12 )p/2−1 B2 ,
j=1

14


and the difference from the desired upper bound is


(M12 )p/2 + (B2 − M12 )p/2 − (B2 − M12 )p/2−1 B2 = M12 (M12 )p/2−1 − (B2 − M12 )p/2−1 ≥ 0.
Taking p-th roots, dividing by n, letting n → ∞, and then δ → 0+ yields (6).

5

Quantitative Structural and Spectral Stability

We now prove Theorem 1.6. We first derive the balanced-partition form of Erdős-Simonovits
stability from its standard edit-distance formulation [2, 19, 5].
Lemma 5.1 (Balanced-Partition Stability). For every integer r ≥ 2 and every ζ > 0, there
exists
β = β(ζ,r) ∈ (0, ζ] such that every Kr+1 -free graph R on k vertices with e(R) ≥

1
2
2 (1 − 1/r) − β k admits a balanced r-partition V (R) = C1 ⊔ · · · ⊔ Cr satisfying
k
≤1
|Ca | −
r

r
X

(1 ≤ a ≤ r),

eR (Ca ) ≤ ζk 2 ,

a=1

X

|Ca ||Cb | − eR (Ca , Cb ) ≤ 2ζk 2 .


1≤a<b≤r

(22)

Proof. By the Erdős-Simonovits stability theorem [2, 19] (see also Füredi [5]), for every ζ > 0
and
r ≥ 2 thereexists β ∈ (0, ζ] such that any Kr+1 -free graph R on k vertices with e(R) ≥

1
(1
− 1/r) − β k 2 can be transformed into the Turán graph Tr (k) by adding or deleting at
2
most ζk 2 edges. Let V (R) = C1 ⊔ · · · ⊔ Cr be the balanced r-partition of that target copy of
P
Tr (k), so |Ca | − k/r ≤ 1 and e(Tr (k)) = 1≤a<b≤r |Ca ||Cb | ≤ 12 (1 − 1/r)k 2 . Every intra-part
Pr
edge of R must be deleted, so a=1 eR (Ca ) ≤ ζk 2 . Counting all edges of R gives
X

|Ca ||Cb | − eR (Ca , Cb ) = e(Tr (k)) − e(R) +


r
X

eR (Ca ) ≤ βk 2 + ζk 2 ≤ 2ζk 2 .

a=1

1≤a<b≤r

We also use Mirsky’s singular-value inequality [13] (see [8, Theorem 7.4.51]): for any two
n × n matrices A, B,
n
X

σj (A) − σj (B) ≤ ∥A − B∥1 .

(23)

j=1

Proof ofpTheorem 1.6. Fix H with χ(H) = r + 1 ≥ 3 and v = |V (H)|, fix p ∈ [1, 2), and let
1
µr := 12 1 − 1/r ≥ 2√
> 0. Let (Gn )n≥1 be a sequence of H-free graphs with |V (Gn )| = n
2
and ∥Gn ∥p = (µr − o(1))n1/2+1/p .
Fix an arbitrary tolerance α ∈ (0, 1). We show that for all sufficiently large n:
(1)

2e(Gn )
− 12 (1 − 1/r)
n2

≤ α;

(2) V (Gn ) admits a balanced r-partition U1 ⊔ · · · ⊔ Ur ( |Ua | − n/r ≤ 1) with
αn2 and dGn (Ua , Ub ) − 21 ≤ α for all 1 ≤ a < b ≤ r;
√
P
(3) n1 nj=1 σj (A(Gn ))/ n − µr ≤ α.

a=1 e(Gn [Ua ]) ≤

Pr

Step 1: Parameter selection and regularity defects. Choose ζ > 0 small enough
that 6r2 ζ ≤ α/3, and let β = β(ζ, r) ∈ (0, ζ] be given by Lemma 5.1. Next choose η ∈
(0, min{1/16, µr /8}) sufficiently small that:
• 20η ≤ β;

√
• 2r2 5η + (2r + 4)η ≤ α/3;
15


• the spectral variance bound Cp (η) defined in Step 3 below satisfies

q

Cp (η) ≤ α/2.

With this η, define ε := (η/2)v−1 /(2v) ≤ η/2, m0 := ⌈4v/(η/2)v−1 ⌉, and t0 := ⌈1/ε⌉, and let
M = M (ε, t0 ) and n0 = n0 (ε, t0 ) be as in Lemma 4.3.
Choose N1 ≥ max{n0 , 2M m0 , ⌈M/ε⌉, 4r, ⌈r/ε⌉, ⌈3r/(2α)⌉} large enough that for all n ≥ N1 :
(C1) ∥Gn ∥p n−(1/2+1/p) ≥ µr − η;
(C2) M 1/p−1/2 n1/2−1/p ≤ η and

p

M/n ≤ α/2.

Note that because k ≤ M ≤ εn, ε < 1/16, and km = n − |V0 | ≥ (1 − ε)n, we also have
automatically for every n ≥ N1 :
(C3) km ≥ (1 − ε)n ≥ √12 n and m ≤ n/t0 ≤ εn.
For any n ≥ N1 , let V (Gn ) = V0 ⊔ V1 ⊔ · · · ⊔ Vk , R, and An = An + Aen be the decomposition
given by Lemma 4.3. By Hölder’s inequality, Lemma 4.3(i), (C1), and (C2),
∥Aen ∥2
∥Aen ∥p
∥Gn ∥p − ∥An ∥p
≥ 1/2+1/p ≥
≥ µr − 2η.
n
n
n1/2+1/p

(24)

Since µr − 2η > 0 and µr < 21 , squaring (24) gives
∥Aen ∥22
1
1
≥ µ2r − 4µr η ≥
1−
2
n
4
r


− 2η.

Comparing this with (18) (divided by n2 ) and noting η + 4ε ≤ 3η, both nonnegative defect terms
are simultaneously bounded by 5η:
m2
2n2


1
1−
r

 2
k

2

!

− e(R) +

1
2m2 X
dij −
n2 ij∈E(R)
2


2

≤ 5η.

By (C3), m2 /n2 ≥ 2k12 , so we obtain the two quantitative defect bounds


1
1−
r

 2
k

2

− e(R) ≤ 20ηk ≤ βk ,
2

2

1 X
1
dij −
2
k ij∈E(R)
2


2

≤ 5η.

(25)

Step 2: Structural stability and half-Turán density (parts (a) and (b)). Since R is
Kr+1 -free and satisfies the first inequality of (25), Lemma 5.1 furnishes a balanced r-partition
S
V (R) = C1 ⊔ · · · ⊔ Cr satisfying (22). Set Wa := i∈Ca Vi for 1 ≤ a ≤ r. Because |Ca | − k/r ≤ 1,
m ≤ εn, and n − km = |V0 | ≤ εn, we have
|Wa | −

n
k
n − km
εn
≤ |Ca | − m +
≤m+
≤ 2εn.
r
r
r
r

Keep within each Wa at most the target balanced size ua ∈ {⌊n/r⌋, ⌈n/r⌉} ( ra=1 ua = n) and
reassign the excess vertices together with V0 to underfilled parts to obtain an exact balanced
r-partition V (Gn ) = U1 ⊔ · · · ⊔ Ur ( |Ua | − n/r ≤ 1). Since ua ≥ n/r − 1 and r ≤ εn, the total
number of vertices whose part assignment changes is at most
P

|V0 | +

r
X

2εn + 1 ≤ (2r + 2)εn =: ∆n,


∆ := (2r + 2)ε ≤ (r + 1)η.

a=1

Every intra-part edge of Gn inside ra=1 Ua is either: (i) incident to one of the at most ∆n
reassigned vertices (at most ∆n2 edges), (ii) inside an intra-part R-edge (at most ζk 2 m2 ≤ ζn2
S

16


edges by (22)), or (iii) in a non-E(R) cluster pair or intra-cluster pair (at most (η + 2ε)n2 ≤ 2ηn2
edges, as counted in Lemma 4.3). Hence
r
X

e(Gn [Ua ]) ≤ (∆ + ζ + 2η)n2 ≤ ζ + (r + 3)η n2 ≤ αn2 .

(26)


a=1

Next, fix any 1 ≤ a < b ≤ r. Let ER (Ca , Cb ) denote the edges of R between Ca and Cb .
By (22), |Ca ||Cb | − |ER (Ca , Cb )| ≤ 2ζk 2 , and each missing pair (i, j) ∈ (Ca × Cb ) \ ER (Ca , Cb )
satisfies eGn (Vi , Vj ) − 21 m2 ≤ 21 m2 . On ER (Ca , Cb ), Cauchy-Schwarz and (25) give
v
u

q
1
1
u X
dij −
≤ |ER (Ca , Cb )|t
dij −
2
2
ij∈E (C ,C )
ij∈E(R)
X

R

a


2

≤k·

p

5η k =

p

5η k 2 .

b

√
Hence eGn (Wa , Wb ) − 12 |Wa ||Wb | ≤ ( 5η + ζ)n2 . Since reassigning at most ∆n vertices changes
e(Wa , Wb ) by at most ∆n2 and changes 12 |Wa ||Wb | by at most 12 (|Wa | + |Ub |)∆n ≤ ∆n2 , the
triangle inequality yields
p

1
eGn (Ua , Ub ) − |Ua ||Ub | ≤
5η + ζ + 2∆ n2 .
2

(27)
2

9
n
2
Because n ≥ 4r, we have |Ua | ≥ n/r − 1 ≥ 34 n/r, so |Ua ||Ub | ≥ 16r
2 n ≥ 2r 2 . Dividing (27) by
|Ua ||Ub | and using ∆ ≤ (r + 1)η gives

dGn (Ua , Ub ) −
Finally, since

p
p


1
α α
≤ 2r2 5η + ζ + 2(r + 1)η ≤ 2r2 ζ + 2r2 5η + (2r + 4)η ≤ + < α.
2
3
3
Pr
n2
n2
2
2
a=1 |Ua | = r +
a=1 (|Ua | − n/r) ≤ r + r, we have

Pr

0≤

X
1
1
r
1−
n2 −
|Ua ||Ub | ≤ .
2
r
2
1≤a<b≤r


Summing (26) and (27) over all
we check explicitly:
2e(Gn ) 1
1
−
1−
2
n
2
r


r
3r
2
2 < r /2 cross pairs, using ∆ ≤ (r + 1)η, r ≥ 2, and n ≥ 2α ,

r
2n2
p
r
= (r2 + 2)ζ + r2 5η + (2r3 + 2r2 + 2r + 6)η + 2
2n
p

r
α α α
≤ 6r2 ζ + 2r2 5η + (2r + 4)η +
≤ + + = α,
2n
3
3
3
≤ 2 ζ + (r + 3)η + r2

p


5η + ζ + 2(r + 1)η +


where the last inequality uses r2 + 2 ≤ 6r2 and 2r3 + 2r2 + 2r + 6 ≤ 4r3 + 8r2 = 2r2 (2r + 4) for
every r ≥ 2. This establishes (a) and (b).
Step 3: L1 empirical singular-value concentration (part (c)). Let Xn be a random
√
variable uniformly distributed over the n rescaled singular values {σj (Aen )/ n : 1 ≤ j ≤ n}.
From (18) and (24) (noting η + 4ε ≤ 3η), we have
E[Xn2 ] =

∥Aen ∥22
≤ µ2r + 3η,
n2

1/p

E[Xnp ]

=

We lower-bound E[Xn ] uniformly for 1 ≤ p < 2:
• If p = 1, then E[Xn ] ≥ µr − 2η immediately from (28).

17

∥Aen ∥p
≥ µr − 2η.
n1/2+1/p

(28)


• If 1 < p < 2, write p = θ · 1 + (1 − θ) · 2 with θ := 2 − p ∈ (0, 1). Hölder’s inequality gives
θ

E[Xnp ] = E Xnθ · Xn2(1−θ) ≤ E[Xn ]


1−θ

E[Xn2 ]

,

and therefore by (28),
E[Xn ] ≥

(µr − 2η)p/θ
(E[Xnp ])1/θ
≥
=: Lp (η).
(E[Xn2 ])(1−θ)/θ
(µ2r + 3η)(1−θ)/θ

Since p/θ − 2(1 − θ)/θ = (p − 2 + 2θ)/θ = (2 − p)/θ = 1, we have limη→0+ Lp (η) = µr .
Setting L1 (η) := µr − 2η, we obtain for every p ∈ [1, 2):
E (Xn − µr )2 = E[Xn2 ] − 2µr E[Xn ] + µ2r ≤ (µ2r + 3η) − 2µr Lp (η) + µ2r =: Cp (η),


where limη→0+ Cp (η) = 0. By Cauchy-Schwarz and our choice

q

Cp (η) ≤ α/2,

n

 q 
 q
σj (Aen )
α
1X
√
− µr = E |Xn − µr | ≤ E (Xn − µr )2 ≤ Cp (η) ≤ .
n j=1
n
2

Finally, by Mirsky’s inequality (23), Lemma 4.3(i) with p = 1, and (C2),
n
σj (An ) σj (Aen )
∥An − Aen ∥1
1X
∥An ∥1
√
− √
≤
= 3/2 ≤
3/2
n j=1
n
n
n
n

s

α
M
≤ .
n
2

Applying the triangle inequality completes Step 3:
n
1X
σj (An )
α α
√
− µr ≤ + = α.
n j=1
n
2
2

Since α ∈ (0, 1) was arbitrary, all three claims of Theorem 1.6 follow.

6

Formal and Computational Verification

All algebraic constructions, rational bounds, and spectral predictions in this paper are independently verified across four automated layers hosted in the companion MIT-licensed repository
https://github.com/lluiseriksson/nikiforov-turan-graph-energy:
(1) Lean 4.36.0 Init-only Formalization (lean/NikiforovTuranEnergy.lean and lean/
AuditAxioms.lean): Builds under -DwarningAsError=true with zero Mathlib dependencies, zero sorry, zero admit, and zero native_decide. Matrices of size n are encoded
as abbrev Mat (n : Nat) := Fin n -> Fin n -> Int, with exact integer multiplication matMul, Kronecker product kron, recursive power pow4 t = 4ˆt, and block-circulant
matrix B_r (r : Nat) (hr : 2 <= r) : Mat (r * pow4 ((r - 1) / 2)) indexing
block (a, b) = (⌊i/m⌋, ⌊j/m⌋) by blockA r ((b + r - a) % r). The headline formal
theorems are:
• B_r_zero_diag_blocks: i / m = j / m -> B_r r hr i j = 0;
• B_r_off_diag_isPM1: i / m != j / m -> B_r r hr i j * B_r r hr i j = 1;
• B_r_symm: matTranspose (B_r r hr) = B_r r hr;
• B_r_sq_flat: matMul (B_r r hr) (B_r r hr) =
matScale ((r - 1) * pow4 t) (matId (r * pow4 t)), with t = ⌊(r − 1)/2⌋.

18


All 29 audited theorems (also covering Lemma 2.1, Lemma 2.2, the integer Bernoulli
variance identity bernoulli_variance_identity, and Paley conference matrices C6 and
C10 ) depend strictly on axioms within {propext, Quot.sound} (zero Classical.choice).
(2) Zero-Float Exact Rational Verification (verify/verify_zero_float.py): Self-checks
via Python’s ast module that the script contains zero floating-point literals, zero float or
complex calls, and zero floating-point module imports (AST count (0, 0, 0)). Verifies in
exact integer and fractions.Fraction arithmetic: (P4 , Q4 , C4 ); direct matrix squaring of
B (r) for r ∈ {2, 3, 4, 5, 6}; block autocorrelation for r ∈ {7, 8}; Paley conference matrices
for primes q ∈ {5, 13, 17, 29} and prime squares q ∈ {9, 25}; edge counts and half-Turán
densities for Gr,q ; the Embedding Lemma thresholds (16); primality of p0 = 1000003 by
trial division; and the p = 4 rational bounds of Proposition 1.5(c).
(3) 55-Digit
Arbitrary-Precision
Verification (verify/hp_check.py): Evaluates γr =
p
p
1
1
−
1/r
and
γ
(K
)
=
1
−
1/r
to 55 decimal digits via mpmath for r = 2, . . . , 8, con2
r+1
2
√

firms that the balanced Hadamard C5 blow-up energy limit 5+25 5 = 0.2894427190999916 . . .
1
lies strictly below γ2 = 2√
= 0.3535533905932738 . . . , verifies (1) and (14) for Gr,q across
2
p ∈ {1, 5/4, 3/2, 7/4}, and checks large-q convergence at q = 10000032 .
(4) Adversarial Test Suite (tests/test_verification.py): Runs under pytest -W error
with 29 automated tests, including negative controls (single sign flips in C4 and P4 breaking
flat spectrum, Paley q ≡ 3 (mod 4) skew-symmetry failure, Turán graph vanishing energy
density, balanced C5 blow-up falling strictly below γ2 , and automated digit-for-digit constant
verification against this manuscript).
Table 1 summarizes the algebraic orders Nr = r · 4⌊(r−1)/2⌋ , simple-graph half-Turán densities
2e(Gr,5 )
(for prime q = 5 ≡ 1 (mod 4), covered by Proposition 3.2(b)), and 16-digit values of γr
N2
and γ2 (Kr+1 ) verified across all layers.
Table 1: Algebraic orders Nr = r·4⌊(r−1)/2⌋ of p
B (r) , squared eigenvalue (r−1)4⌊(r−1)/2⌋ , exact
halfp
1
Turán edge density of Gr,5 , and limits γr = 2 1 − 1/r (1 ≤ p < 2) versus γ2 (Kr+1 ) = 1 − 1/r
(p = 2).
r m = 4t Nr = rm (B (r) )2 /INr
2
3
4
5
6
7
8

1
4
4
16
16
64
64

2
12
16
80
96
448
512

1
8
12
64
80
384
448

2e(Gr,5 )/N 2 γr = 12
13/36
1/3
3/8
2/5
5/12
3/7
7/16

p
1 − 1/r

0.3535533905932738
0.4082482904638630
0.4330127018922193
0.4472135954999579
0.4564354645876384
0.4629100498862757
0.4677071733467427

γ2 (Kr+1 ) =

p

1 − 1/r

0.7071067811865475
0.8164965809277260
0.8660254037844386
0.8944271909999159
0.9128709291752769
0.9258200997725515
0.9354143466934853

References
[1] O. Arizmendi and J. Guerrero, On the p-Schatten energy of bipartite graphs, Acta Math.
Hungar. 169 (2023), 503-509.
[2] P. Erdős, Some recent results on extremal problems in graph theory (Results), in: Theory of
Graphs (Internat. Sympos., Rome, 1966), Gordon and Breach, New York, 1967, pp. 117-123.
[3] P. Erdős and M. Simonovits, A limit theorem in graph theory, Studia Sci. Math. Hungar. 1
(1966), 51-57.
19


[4] P. Erdős and A. H. Stone, On the structure of linear graphs, Bull. Amer. Math. Soc. 52
(1946), 1087-1091.
[5] Z. Füredi, A proof of the stability of extremal graphs, Simonovits’ stability from Szemerédi’s
regularity, J. Combin. Theory Ser. B 115 (2015), 66-71.
[6] A. V. Geramita and J. Seberry, Orthogonal Designs: Quadratic Forms and Hadamard
Matrices, Lecture Notes in Pure and Applied Mathematics 45, Marcel Dekker, New York,
1979.
[7] I. Gutman, The energy of a graph, Ber. Math.-Statist. Sekt. Forsch. Graz 103 (1978), 1-22.
[8] R. A. Horn and C. R. Johnson, Matrix Analysis, 2nd ed., Cambridge University Press,
Cambridge, 2013.
[9] J. Komlós and M. Simonovits, Szemerédi’s Regularity Lemma and its applications in graph
theory, in: Combinatorics, Paul Erdős is Eighty, Vol. 2, Bolyai Soc. Math. Stud., Budapest,
1996, pp. 295-352.
[10] J. H. Koolen and V. Moulton, Maximal energy graphs, Adv. in Appl. Math. 26 (2001),
47-52.
[11] J. H. Koolen and V. Moulton, Maximal energy bipartite graphs, Graphs Combin. 19 (2003),
131-135.
[12] T. Kővári, V. T. Sós, and P. Turán, On a problem of K. Zarankiewicz, Colloq. Math. 3
(1954), 50-57.
[13] L. Mirsky, Symmetric gauge functions and unitarily invariant norms, Quart. J. Math.
Oxford Ser. (2) 11 (1960), 50-59.
[14] V. Nikiforov, The energy of graphs and matrices, J. Math. Anal. Appl. 326 (2007), 1472-1475.
[15] V. Nikiforov, A spectral Erdős-Stone-Bollobás theorem, Combin. Probab. Comput. 18 (2009),
455-458.
[16] V. Nikiforov, The trace norm of r-partite graphs and matrices, C. R. Math. Acad. Sci. Paris
353 (2015), 471-475 (extended version: arXiv:1502.04342).
[17] V. Nikiforov, Beyond graph energy: norms of graphs and matrices, Linear Algebra Appl.
506 (2016), 82-138 (arXiv:1510.02850).
[18] R. E. A. C. Paley, On orthogonal matrices, J. Math. Phys. 12 (1933), 311-320.
[19] M. Simonovits, A method for solving extremal problems in graph theory, stability problems,
in: Theory of Graphs (Proc. Colloq., Tihany, 1966), Academic Press, New York, 1968,
pp. 279-319.
[20] E. Szemerédi, Regular partitions of graphs, in: Problèmes Combinatoires et Théorie des
Graphes (Colloq. Internat. CNRS, Orsay, 1976), CNRS, Paris, 1978, pp. 399-401.
[21] P. Turán, On an extremal problem in graph theory (Hungarian), Mat. Fiz. Lapok 48 (1941),
436-452.

20
