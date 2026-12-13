# Schur-Gram Realizability Barriers, Exact Householder Spectral Thresholds (p_c^O(3)=1, p_c^O(inf)=2), Parity Sign-Alternating Dual Polar Graphs 2A_{2d-1}(s), and Exact Algebraic n_twin<=7 Closure for Vector-Chromatic p-Energy Bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-57KTSAGX2V8QKBGF/](https://airr.science/papers/ARR-2026-57KTSAGX2V8QKBGF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-57KTSAGX2V8QKBGF/ARR-2026-57KTSAGX2V8QKBGF-v1.pdf](https://airr.science/papers/ARR-2026-57KTSAGX2V8QKBGF/ARR-2026-57KTSAGX2V8QKBGF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-57KTSAGX2V8QKBGF` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics
- **Keywords:** vector chromatic number, Lovasz theta function, spectral p-energy, involutive orthostochastic matrices, Householder reflections, Schur-Gram realizability, Hermitian dual polar graphs, doubly nonnegative matrices, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.40/10 (4★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202657ktsagx2v8qkbgf.v1](https://n2t.net/ark:/77985/a1arr202657ktsagx2v8qkbgf.v1)

## How to Cite

> Lluis Eriksson (2026). Schur-Gram Realizability Barriers, Exact Householder Spectral Thresholds (p_c^O(3)=1, p_c^O(inf)=2), Parity Sign-Alternating Dual Polar Graphs 2A_{2d-1}(s), and Exact Algebraic n_twin<=7 Closure for Vector-Chromatic p-Energy Bounds. AIRR.SCIENCE, ARR-2026-57KTSAGX2V8QKBGF (v1). https://airr.science/papers/ARR-2026-57KTSAGX2V8QKBGF/

```bibtex
@article{arr_2026_57ktsagx2v8qkbgf,
  author  = {Lluis Eriksson},
  title   = {{Schur-Gram Realizability Barriers, Exact Householder Spectral Thresholds (p_c^O(3)=1, p_c^O(inf)=2), Parity Sign-Alternating Dual Polar Graphs 2A_{2d-1}(s), and Exact Algebraic n_twin<=7 Closure for Vector-Chromatic p-Energy Bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-57KTSAGX2V8QKBGF (v1)},
  url     = {https://airr.science/papers/ARR-2026-57KTSAGX2V8QKBGF/},
}
```

## Abstract

We investigate the sharp spectral p-energy landscape for the strict vector chromatic number chi_sv(G) = theta(G_bar) and the vector chromatic number chi_v(G) = theta'(G_bar) (Conjecture 6.3 of Elphick-Tang-Zhang), directly addressing the realizability barrier and open problems posed in ARR-2026-0B4GB0TJ28908RN5 following Elphick-Jayarajan-Kannan (arXiv:2611.41700v1). Our four main theorems are backed by a standalone zero-import Lean 4.36.0 kernel (21 headline theorems, 9 literally zero-axiom, 0 sorry, 0 Classical.choice, -DwarningAsError=true) and an AST-audited zero-float exact-Q verifier (0/0/0 float audit, 6/6 pytest). First, we establish the Commutative Schur-Gram Wedge-Commutator Obstruction: every Schur-realizable doubly-stochastic matrix P in S_n satisfies |P_ii - P_kk| sqrt(P_ik) <= sqrt(2(P_ii + P_kk)) sqrt(L_i L_k), proving diagonal rigidity when L_i=0 and showing that neither the 3x3 extremal family nor any bridge matrix P_{k,y} (k>=3) of ARR-2026-0B4GB0TJ28908RN5 lies in S_n. Second, we solve the Householder involutive orthostochastic class O_n subset S_n via (I - 2ww^T)^{o 2} = diag(1-4p) + 4pp^T, yielding the universal secular law 4/(1+alpha) = 1/(1-tau) + sum y_j/(tau+y_j) and a 2-line Cauchy-Schwarz proof at p=2. In dimension n=3, exact cancellation, a 3-term cubic AM-GM identity with discriminant margin 473-460=13, and Topsoe's entropy bound establish p_c^O(3) = 1 (collapsing from p_c^{DS}(3) = 3/2). Conversely, in dimension n=k+1>=4, explicit Householder orthostochastic witnesses with 100% rational entries (and rank-k simplex-rotation matrices in S_{k+1}) refute Lemma 2.1 for every p < 2 - 2/k (zero-axiom Lean 4 certificates up to p=19/10=1.90), proving p_c^O(inf) = p_c^S(inf) = 2: closing [3/2, 2) for chi_sv(G) necessarily requires off-diagonal constraints of A o M = -alpha A. Third, across all diameters d>=2 and prime powers s>=2, we prove the Parity Sign-Alternation Law for the Hermitian Dual Polar distance-regular graphs 2A_{2d-1}(s) (classical parameters (d,s^2,0,s), omega=chi_v=chi_sv=s+1): for p in (1, 3/2], even d violates Direction 2 while odd d>=3 violates Direction 1 as s->inf (zero-axiom Lean 4 refutation on 2A_5(2) at p=11/10, implying chi(2A_5(2))>=4 and non-existence of 3-ovoid partitions), contrasting with connected SRGs (proved self-containedly to satisfy Direction 1 for all p>1); at p=3/2 every fixed d>=2 closes with leading logarithmic safety gap s^{-1} + O_d(s^{-2}). Fourth, we prove the exact DNN decomposition (1-1/chi_v)J - A = (1-1/chi_v)M + N and give a 100% exact, self-contained combinatorial and algebraic primal-dual proof (with full n-eigenbasis det(W)!=0 and exact positive-weight Gram factorizations of tI_n - Y* in pure Fraction arithmetic, printed in full in Appendix A) that chi_v(H) = chi_sv(H) for all n<=7, upgrading twin-reduced Conjecture 6.3 closure to n_twin(G)<=7 for all real p>=2, complemented by a reproducible 3,722-graph association-scheme LP audit.

## Full Text

Schur–Gram Realizability Barriers, Exact Householder
O
Spectral Thresholds (pO
c (3) = 1, pc (∞) = 2), Parity
Sign-Alternating Dual Polar Graphs 2A2d−1(s), and Exact
Algebraic ntwin ≤ 7 Closure for Vector-Chromatic
p-Energy Bounds
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 8, 2026
Abstract
We investigate the sharp spectral p-energy landscape for the strict vector chromatic number
χsv (G) = ϑ(G) and the vector chromatic number χv (G) = ϑ′ (G) (where G denotes the complement
of G) (Conjecture 6.3 of Elphick–Tang–Zhang), directly addressing the realizability barrier
and both open problems posed in ARR-2026-0B4GB0TJ28908RN5 following Elphick–Jayarajan–
Kannan (arXiv:2611.41700v1). Our four main theorems are backed by a standalone zero-import
Lean 4.36.0 kernel (21 headline theorems, 9 literally zero-axiom, 0 sorry, 0 Classical.choice,
-DwarningAsError=true) and an AST-audited zero-float exact-Q verifier (0/0/0 float audit,
6/6 pytest).
First, we establish the Commutative Schur–Gram Wedge-Commutator Obstruction:
Pm every
Schur-realizable doubly-stochastic matrix P ∈ Sn (Pij = (ui ◦ uj )⊤ M (ui ◦ uj ) = r=1 (Qr )2ij
p
√
√
P
with commuting
symmetric Qr and r Q2r = I) satisfies |Pii − Pkk | Pik ≤ 2(Pii + Pkk ) Li Lk
P
(Li := j ∈{i,k}
Pij ). Consequently, Li = 0 and Pik > 0 force Pii = Pkk , proving that nei/
ther the 3 × 3 extremal family nor a single member of the bridge family Pk,y (k ≥ 3) of
ARR-2026-0B4GB0TJ28908RN5 is realizable in Sn .
Second, we solve the Householder involutive orthostochastic class inside On ⊂ Sn via the
exact decompositionP(I − 2ww⊤ )◦2 = diag(1 − 4p) + 4pp⊤ (pi = wi2 ), yielding the universal secular
yj
n
4
1
law 1+α
= 1−τ
+ j=2 τ +y
(τ := p⊤ x ∈ (−ymin , 1)) and an instant 2-line Cauchy–Schwarz
j
3

4
+z
proof at p = 2. In dimension n = 3, exact algebraic cancellation 1+α
− 2 = (1−τ2τ
)(τ 2 +τ +z)
(z = y(1 − y) = u3 /4), a 3-term cubic AM–GM identity with discriminant margin 473 − 460 = 13,
2
y
1−y
and Topsøe’s binary entropy bound prove α ≤ 3−u
= e−H(y) for all y ∈ (0, 1/2),
3+u2 < y (1 − y)
DS
establishing the sharp dimensional collapse pO
c (3) = 1 (dropping from pc (3) = 3/2 to the von
Neumann entropy limit). Conversely, in general dimension n = k + 1 ≥ 4, explicit Householder
(k)
involutive orthostochastic witnesses H (k) ∈ Ok+1 with 100% rational entries Hij ∈ Q and rational
eigenvalue −α ∈ Q (and rank-k simplex-rotation matrices P (k) (t) ∈ Sk+1 ) refute Lemma 2.1
for every p < 2 − 2/k (zero-axiom Lean 4 certificates with embedded secular equations at
S
p ∈ {1.30, 1.45, 1.55, 1.60, 1.75, 1.90}), proving pO
c (∞) = pc (∞) = 2. Thus even full Schur–Gram
realizability P ∈ Sn cannot push diagonal pinching below p = 2; closing [3/2, 2) for χsv (G)
necessarily requires off-diagonal constraints of A ◦ M = −αA.
Third, across all diameters d ≥ 2 and prime powers s ≥ 2, we prove the Parity Sign-Alternation
Law for the Hermitian Dual Polar distance-regular graphs 2 A2d−1 (s) (classical parameters
(d, s2 , 0, s), d + 1 distinct eigenvalues, ω = χv = χsv = s + 1): for p ∈ (1, 3/2], even d violates
Direction 2 (Ep− /Ep+ > sp−1 ) while odd d ≥ 3 violates Direction 1 (Ep+ /Ep− > sp−1 ) as s → ∞—
furnishing an infinite distance-regular family breaking Direction 1 all the way to p → 3/2− (zeroaxiom Lean 4 refutation on 2 A5 (2) at p = 11/10), contrasted with every connected strongly regular
graph (proved self-containedly to obey Direction 1 for all p > 1). For each fixed d ≥ 2 as s → ∞,
+
−
the exact p = 3/2 logarithmic safety gap obeys log s − 2| log(E3/2
/E3/2
)| = s−1 + Od (s−2 ) > 0.

1


Fourth, we prove the exact doubly nonnegative decomposition (1 − 1/χv )J − A = (1 −
1/χv )M + N (M ⪰ 0, N ≥ 0), and give a 100% exact, zero-float combinatorial and algebraic proof
that χv (H) = χsv (H) for every graph H on n ≤ 7 vertices—reducing all 136 connected imperfect
graphs on n ∈ {6, 7} via ω = χ (100), dominated-vertex retractions (25), universal-vertex joins (2),
and C5 -homomorphisms (1) to just 8 irreducible 7-vertex graphs closed
√ by 4 exact primal–dual
certificates in Q(u) (G878 ⊂ G998 ⊂ G1104 ), Q(4 cos 2π
)
(G
),
Q(
5) (G1002 ⊂ G1101 → W5 ),
1005
9
and Q(cos π7 ) (C7 , C7 ). This rigorously upgrades twin-reduced Conjecture 6.3 closure from
ntwin ≤ 5 to ntwin (G) ≤ 7 for all real p ≥ 2. A reproducible HiGHS LP audit across 3,722
Hamming, Johnson, and circulant association-scheme graphs (gaps up to χsv − χv = 10,166 on
J(20, 7)) finds zero violations.

Keywords: vector chromatic number; Lovász theta function; spectral p-energy; involutive orthostochastic matrices; Householder reflections; Schur–Gram realizability; Hermitian dual polar graphs;
doubly nonnegative matrices; Lean 4 formalization.
MSC 2020: 05C50, 05C15, 05E30, 15B51, 15A42, 90C22.

1

Introduction and Main Results

Let G = (V, E) be a finite simple graph on n = |V | ≥ 2 vertices with at least one edge, adjacency
matrix A = A(G), and eigenvalues λ1 ≥ λ2 ≥ · · · ≥ λn . For any real exponent p ≥ 0, the positive
and negative spectral p-energies of G are defined by
X p
X
Ep+ (G) :=
λi ,
Ep− (G) :=
|λi |p .
λi >0

λi <0

Elphick, Tang, and Zhang [5] established the unified spectral lower bound
) 1
(
Ep+ (G) Ep− (G) |p−1|
χ(G) ≥ χf (G) ≥ ξf (G) ≥ 1 + max
,
Ep− (G) Ep+ (G)

(1)

for all real p ≥ 0 (interpreting p = 1 as the von Neumann entropy limit and p → ∞ as Hoffman’s
bound 1 − λ1 /λn ), and conjectured (Conjecture 6.3 of [5]) that for every real p ≥ 2 the left-hand side
of (1) can be sharpened to the vector chromatic number χv (G) = ϑ′ (G) of Karger–Motwani–Sudan [9]
and Schrijver [10]. Following Coutinho–Spier [2] and Coutinho–Spier–Zhang [3] at p = 2, Elphick,
Jayarajan, and Kannan [4] proved (1) for the strict vector chromatic number χsv (G) = ϑ(G) for
all real p ≥ 2 via a symmetric doubly-stochastic eigenvector inequality (Lemma 2.1 of [4]), verified
Conjecture 6.3 for χv (G) at all integers p ≥ 2 and all real p ≥ n − 1 via Guillot–Khare–Rajaratnam’s
Hadamard-power theorem [8], and exhibited generalized quadrangles GQ(q, q 2 ) violating (1) for χsv
on 1 < p < 3/2.
In our predecessor study [6], we proved four sharp refinements: (i) every connected strongly
2 ≥ 0; (ii) over general
regular graph (SRG) satisfies (1) for all p ≥ 3/2 via the Krein condition q22
n × n symmetric doubly-stochastic matrices DSn , Lemma 2.1 of [4] has exact finite-dimension
DS
threshold pDS
c (3) = 3/2 and unimprovable global barrier pc (∞) = 2 via an explicit bridge family
Pk,y establishing pDS
c (k + 1) ≥ 2 − 1/k; (iii) single-negative-scale graphs (including Ramanujan line
graphs L(H) for d ≥ 7) obey (1) for all p > 1, while twin-class reduction closes Conjecture 6.3 for
ntwin (G) ≤ 5; and (iv) an exact Kantorovich–Specht factor controls χv (G) on every non-integer
interval (m, m + 1).
Two sharp structural questions and a key methodological barrier remained open in [6]:
1. Schur–Gram realizability barrier (Remark 3.2 of [6]): In the proof of [4], the doubly-stochastic
matrix P is not arbitrary in DSn : it arises from an optimal strict vector coloring Gram matrix
M ⪰ 0 (Maa = 1) and the orthogonal eigenbasis U = [u1 , . . . , un ] of A(G) via the Schur–Gram
pinching formula
Pij = (ui ◦ uj )⊤ M (ui ◦ uj ) =

m
X
(Qr )2ij ,
r=1

2

Qr := U ⊤ Dcr U,

(2)


P
Pm
⊤
2
where M = m
r=1 cr cr and
r=1 Dcr = In . Let Sn ⊂ DSn denote the set of all commutative
Schur–Gram doubly-stochastic matrices (2), and let On ⊂ Sn denote the rank-1-Gram (m = 1)
symmetric involutive orthostochastic subclass P = Q ◦ Q (Q = Q⊤ , Q2 = In , arising from rank-1
correlation matrices M = vv ⊤ with v ∈ {±1}n ). Does restricting Lemma 2.1 from DSn to Sn
(or even On ) lower the global barrier below p = 2?
2. Non-SRG χsv behavior in (1, 2) (Open Problem 1 of [6]): For SRGs, Direction 1 (Ep+ /Ep− ≤
(χsv − 1)p−1 ) holds unconditionally for all p > 1, while Direction 2 reaches pSRG
= 3/2. How do
c
higher-diameter distance-regular graphs with ≥ 4 distinct eigenvalues behave across (1, 3/2] and
[3/2, 2)?
3. Non-integer Conjecture 6.3 (Open Problem 2 of [6]): Can twin-reduced closure be pushed
rigorously beyond ntwin ≤ 5, and does Conjecture 6.3 survive on large-gap graphs where
χv (G) ≪ χsv (G)?
Main Results. We resolve the Schur–Gram realizability question completely, uncover an exact
parity sign-alternation phenomenon across all diameters d ≥ 2, and prove exact algebraic closure up
to ntwin (G) ≤ 7:
 Theorem 2.1 (Commutative Schur–Gram Wedge-Commutator
Obstruction):
p
√
√Every
P ∈ Sn obeysPthe sharp wedge-commutator inequality |Pii − Pkk | Pik ≤ 2(Pii + Pkk ) Li Lk ,
where Li := j ∈{i,k}
Pij . Whenever Li = 0 and Pik > 0, necessarily Pii = Pkk . Hence neither
/
the 3 × 3 extremal matrix nor any member of the bridge family Pk,y (k ≥ 3) of [6] lies in Sn .
 Theorem 3.1 (Householder Master Law, Dimension-3 Collapse pO
c (3) = 1, and Global
S (∞) = 2): Every Householder involutive orthostochastic matrix
Rank-1 Barrier pO
(∞)
=
p
c
c
2
⊤ , reducing P x = −αx on
P = (I − 2ww⊤ )◦2 ∈ O
(p
n
P i = wi ) equals diag(1 − 4p) + 4pp
P
yj
4
1
x = (1, −y2 , . . . , −yn ) ( yj = 1) to the exact secular law 1+α = 1−τ
+ nj=2 τ +y
(τ :=
j
2/3

3−(4y(1−y))
p⊤ x ∈ (−ymin , 1)). At n = 3, this yields a completely elementary proof of α ≤ 3+(4y(1−y))
2/3 <

y y (1 − y)1−y = e−H(y) , proving pO
c (3) = 1 (collapsing 3/2 → 1). For every n = k + 1 ≥ 4,
explicit Householder orthostochastic matrices H (k) ∈ Ok+1 with 100% rational entries and
rational −α ∈ Q (and rank-k simplex-rotation matrices P (k) (t) ∈ Sk+1 ) refute Lemma 2.1 for
S
every p < 2 − 2/k, proving pO
c (∞) = pc (∞) = 2 (certified with zero axioms in Lean 4 up to
p = 19/10 = 1.90, crossing 3/2 at n = 6, p = 31/20 = 1.55). Consequently, no diagonal-only
refinement of Lemma 2.1—even exploiting full Schur–Gram realizability P ∈ Sn —can penetrate
[3/2, 2).
 Theorem 4.1 (Parity Sign-Alternation and Universal 1/s Closure of Hermitian
Dual Polar Graphs 2 A2d−1 (s)): For every diameter d ≥ 2 and prime power s ≥ 2, the
Hermitian dual polar graph 2 A2d−1 (s) (classical parameters (d, s2 , 0, s), d + 1 distinct eigenvalues,
ω = χv = χsv = s + 1) obeys, for every fixed p ∈ (1, 3/2],

max{Ep+ , Ep− }

= sp−1 1 + (p − 1)s−1 − s2p−4 + O(s−2 )
min{Ep+ , Ep− }


(s → ∞),

with the dominant ratio alternating strictly by diameter parity: Direction 2 (Ep− /Ep+ ) for even
d and Direction 1 (Ep+ /Ep− ) for odd d (while on p ∈ (3/2, 2) the exact expansion is sp−1 (1 −
s2p−4 + O(s4p−8 + s−1 ))). Odd diameters d = 3, 5, 7, . . . thus give an infinite distance-regular
family refuting Direction 1 all the way up to p → 3/2− (zero-axiom Lean 4 witness on 2 A5 (2)
at p = 11/10, contrasting with connected SRGs which obey Direction 1 unconditionally for all
p > 1), while at p = 3/2 each fixed diameter d ≥ 2 closes as s → ∞ with leading safety margin
+
−
log s − 2| log(E3/2
/E3/2
)| = s−1 + Od (s−2 ) > 0.
 Theorem 5.1 (Exact DNN Decomposition and Exact Algebraic ntwin (G) ≤ 7 Closure):
Every graph G admits (1 − 1/χv )J − A = (1 − 1/χv )M + N (M ⪰ 0, N ≥ 0), yielding ⟨A, B⟩ ≤

3


(1 − 1/χv )⟨J, B⟩ for all B ∈ DNNn . By an exact combinatorial reduction of all 136 connected
imperfect graphs on n ∈ {6, 7} plus 4 zero-float algebraic primal–dual certificates (covering the 8
irreducible 7-vertex graphs), every graph H on n ≤ 7 vertices satisfies χv (H) = χsv (H) identically.
This rigorously upgrades twin-reduced Conjecture 6.3 closure from ntwin ≤ 5 to ntwin (G) ≤ 7 for
all real p ≥ 2. A reproducible HiGHS LP audit across 3,722 Hamming, Johnson, and circulant
association-scheme graphs (gaps up to χsv − χv = 10,166) finds zero violations.

2

Commutative Schur–Gram Wedge-Commutator Obstruction

P
⊤
2
Let P ∈ Sn be realized as in (2): Pij = m
r=1 (Qr )ij , where Qr = U Dcr U (r = 1, . . . , m) are real
symmetric matrices satisfying the two structural laws
Qr Qs = Qs Qr

(∀r, s ∈ {1, . . . , m}),

m
X

Q2r = In .

(3)

r=1


For each pair (a, b) ∈ {1, . . . , n}2 , set ⃗qab := (Q1 )ab , . . . , (Qm )ab ∈ Rm , so that ⃗qab = ⃗qba and
∥⃗qab ∥22 = Pab .
Theorem 2.1 (Commutative Schur–Gram Wedge-Commutator Obstruction).PLet P ∈ Sn satisfy (2)–
Pij and Lk :=
(3),
j ∈{i,k}
/
P and fix distinct indices i ̸= k. Set the off-support leakages Li :=
Pjk . Then:
j ∈{i,k}
/
(a) Exact vector Lagrange identity:
X 

(Pii − Pkk ) ⃗qik = ⟨⃗qik , ⃗qii + ⃗qkk ⟩(⃗qii − ⃗qkk ) −


⟨⃗qij , ⃗qii + ⃗qkk ⟩ ⃗qjk − ⟨⃗qjk , ⃗qii + ⃗qkk ⟩ ⃗qij . (4)

j ∈{i,k}
/

(b) Sharp universal leakage inequality:
|Pii − Pkk |

p
p
p
Pik ≤ 2(Pii + Pkk ) Li Lk .

(5)

(c) Diagonal rigidity and total non-realizability of Pk,y : If Li = 0 (or Lk = 0) and Pik > 0, then
Pii = Pkk identically. Consequently, neither the 3 × 3 extremal family (P11 = 0 < P22 , P23 = 0,
P12 > 0) nor any bridge matrix Pk,y (k ≥ 3, P00 = 1 − ε > 0 = Pkk , L0 = 0, P0k = ε > 0) of [6]
belongs to Sn .
P
2
Proof. Since i ̸= k, the (i, k)-entry of m
r=1 Qr = In yields
X
⟨⃗qii + ⃗qkk , ⃗qik ⟩ = −
⟨⃗qij , ⃗qjk ⟩.
(6)
j ∈{i,k}
/

Similarly, for every pair r, s ∈ {1, . . . , m}, the (i, k)-entry of Qr Qs − Qs Qr = 0 expands as
X


(Qr )ij (Qs )jk − (Qs )ij (Qr )jk .
(Qr )ii − (Qr )kk (Qs )ik − (Qr )ik (Qs )ii − (Qs )kk = −
j ∈{i,k}
/

P
Multiply by (Qr )ii +(Qr )kk and sum over r = 1, . . . , m. Since r ((Qr )ii +(Qr )kk )((Qr )ii −(Qr )kk ) =
∥⃗qii ∥22 −∥⃗qkk ∥22 = Pii −Pkk , the left-hand side becomes (Pii −Pkk )(Qs )ik −⟨⃗qii +⃗qkk , ⃗qik ⟩((Qs )ii −(Qs )kk ),
while the right-hand side is the s-th coordinate of the sum in (4). This proves (a) (its commutative-ring
coordinate contraction core is formalized over Z in Lean 4 as thm1 wedge lagrange coord).
the second term on the right-hand side of (4) as W (⃗qii + ⃗qkk ), where W :=
P For (b), rewrite
⊤ − ⃗
⊤ ). Let θ ∈ [0, π] be the angle between ⃗
(⃗
q
⃗
q
q
qij
qij and ⃗qjk (so |⟨⃗qij , ⃗qjk ⟩| =
ij jk
j
jk ⃗
j ∈{i,k}
/
⊤
⊤ has operator norm
∥⃗qij ∥2 ∥⃗qjk ∥2 | cos θj | and the rank-2 skew-symmetric operator ⃗qij ⃗qjk − ⃗qjk ⃗qij
∥⃗qij ∥2 ∥⃗qjk ∥2 sin θj ). Taking Euclidean norms in (4), substituting (6), and applying Cauchy–Schwarz
4


to (| cos θj |, sin θj ) together with the parallelogram identity ∥⃗qii − ⃗qkk ∥22 + ∥⃗qii + ⃗qkk ∥22 = 2(Pii + Pkk )
gives


X
p
∥⃗qij ∥2 ∥⃗qjk ∥2 | cos θj | ∥⃗qii − ⃗qkk ∥2 + sin θj ∥⃗qii + ⃗qkk ∥2
|Pii − Pkk | Pik ≤
j ∈{i,k}
/

≤

X

∥⃗qij ∥2 ∥⃗qjk ∥2

p

2(Pii + Pkk ) ≤

p
p
2(Pii + Pkk ) Li Lk ,

j ∈{i,k}
/

proving (5).
Part (c) follows immediately from (5) (its zero-leakage integer-ring core is formalized as thm1
commutator diagonal
rigidity and thm1 pky bridge nonrealizable in Lean 4): setting Li = 0
√
forces (Pii − Pkk ) Pik = 0. In the 3 × 3 extremal family of [6, Theorem 3.1(a)], P23 = 0 gives L2 = 0
while P12 = a > 0 and P11 = 0 < 1 − a = P22 . In Pk,y (k ≥ 3) of [6, Theorem 3.1(b)], P0,j = 0 for all
j∈
/ {0, k} gives L0 = 0 while P0k = ε > 0 and P00 = 1 − ε > 0 = Pkk . Both contradict Pii = Pkk .

3

Exact Householder Master Law, Dimension-3 Collapse (pO
c (3) =
O
S
1), and Global Rank-1 Barrier (pc (∞) = pc (∞) = 2)

Define the n-dimensional critical thresholds over symmetric doubly-stochastic matrices DSn , commutative Schur–Gram matrices Sn , and symmetric involutive orthostochastic matrices On = {Q ◦ Q :
Q = Q⊤ , Q2 = In }:
n
o
pCc (n) := inf p0 ≥ 1 : ∀P ∈ Cn , P x = −αx (α ∈ (0, 1), x ̸= 0) =⇒ αp−1 ∥x± ∥pp ≤ ∥x∓ ∥pp ∀p ≥ p0
S
DS
for C ∈ {O, S, DS}. Since On ⊂ Sn ⊂ DSn , we have pO
c (n) ≤ pc (n) ≤ pc (n) ≤ 2. A Householder
⊤
⊤
reflection Q = In − 2ww (∥w∥2 = 1) is a symmetric involution (Q = Q, Q2 = In ) corresponding to
a rank-1 correlation matrix M = vv ⊤ (v ∈ {±1}n with a single −1 entry) conjugated by U ∈ O(n).
O
S
Theorem 3.1 (Householder Master Equation, pO
c (3) = 1, and Global Barrier pc (∞) = pc (∞) = 2).
Let P = (In − 2ww⊤P
)◦2 ∈ On be a Householder involutive orthostochastic matrix with probability
2
vector pi := wi ≥ 0 ( ni=1 pi = 1).

(a) Universal Householder secular law and 2-line p = 2 proof: Identically,
P = diag(1 − 4p1 , . . . , 1 − 4pn ) + 4 pp⊤ .
(7)
P
For any eigenvector x = (1, −y2 , . . . , −yn ) (yj > 0, nj=2 yj = 1) with P x = −αx (α ∈ (0, 1)),
the scalar τ := p⊤ x satisfies τ ∈ (−ymin , 1) (where ymin := minj≥2 yj > 0) and
p1 =

1+α
,
4(1 − τ )

pj =

(1 + α)yj
(2 ≤ j ≤ n),
4(τ + yj )

n

X yj
4
1
=
+
.
1+α
1−τ
τ + yj

(8)

j=2

P
|xj |
xi
xi >0 xi −τ +
xj <0 τ +|xj | .) In
P
4
4
particular, Cauchy–Schwarz yields 1+α
≥ 1+P
, proving α ≤ nj=2 yj2 (p = 2) in two lines.
y2

4
(More generally, for any sign-split eigenvector x, 1+α
=

P

j

(b) Exact dimension-3 collapse (pO
c (3) = 1): Every 3 × 3 symmetric involutive orthostochastic matrix
P ∈ O3 with P x = −αx (x = (1, −y, −(1 − y)), y ∈ (0, 1/2]) satisfies
α ≤

3 − (4y(1 − y))2/3
≤ y y (1 − y)1−y = e−H(y) ,
3 + (4y(1 − y))2/3

(9)

with equality if and only if y = 1/2 (α = 1/2). Consequently, Lemma 2.1 holds on O3 for every
DS
real p > 1, so pO
c (3) = 1 (dropping from pc (3) = 3/2).
5


S
(c) Global rank-1 and Schur–Gram barrier (pO
c (∞) = pc (∞) = 2): For every integer k ≥ 3
1−y
k−2
(dimension n = k + 1), setting y2 = · · · = yk = k−1 , yk+1 = y ∈ (0, 1/k), and τ = τ0 := 2(k−1)

in (8) produces an explicit Householder orthostochastic matrix H (k) (y) = (I −2ww⊤ )◦2 ∈ Ok+1 ⊂
√
(k)
Sk+1 with rational entries Hij ∈ Q (while wi = pi is in general irrational) with α(k, y) ∈ (0, 1)
and p⊤ x = τ0 satisfying

(2k − 2) − kp
y + O(y min(2,p) ) > 0
αp−1 − (k − 1)z p + y p = (k − 1)1−p
k−2

2
∀ p < 2 − . (10)
k

2
O
S
Hence pSc (k + 1) ≥ pO
c (k + 1) ≥ 2 − k for every k ≥ 3, and pc (∞) = pc (∞) = 2 is unimprovable.
The same lower-bound staircase 2 − 2/k is attained independently
by the rank-k simplex-rotation

k
1
(k)
family P (t) ∈ Sk+1 arising from M = k−1 Ik − k−1 Jk ⊕ [1].

Proof. Part (a). For Q = In − 2ww⊤ , off-diagonal entries of P = Q ◦ Q are 4wi2 wj2 = 4pi pj ,
while diagonal entries satisfy (1 − 2pi )2 = (1 − 4pi ) + 4p2i (thm2 householder entrywise decomp),
proving (7). Writing P x = −αx coordinatewise gives (1 − 4pi )xi + 4pi (p⊤ x) = −αxi , i.e., (1 + α)xi =
4pi (xi − τ ) with τ := p⊤ x. Since 1 + α > 0, x1 = 1 > 0, and p1 ≥ 0, the first coordinate forces
1+α
p1 > 0 and 1 − τ > 0 (τ < 1), giving p1 = 4(1−τ
) . Similarly, for each j ≥ 2, xj = −yj < 0 gives
(1+α)y

(1 + α)yj = 4pj (τ + yj ), forcing pj > 0 and τ + yj > 0 (τ > −ymin ), giving pj = 4(τ +yj j) . Summing
Pn
i=1 pi = 1 yields (8) (and the identical coordinate derivation gives the general sign-split secular law
when multiple coordinates are positive). Since 1 − τ > 0 and τ + yj > 0 for all j ≥ 2, Cauchy–Schwarz
P
P
Pn
P 2
P
yj2
yj
( yj )2
1
P 2 =
≥
gives nj=2 τ +y
=
(S
:=
y
,
with
τ
+
S
=
yj (τ + yj ) > 0),
2
2
j
j=2
τ
+S
y
(τ
+y
)
τ
+
y
2
j
j
j
j

1
1
4
and (1 − τ ) + (τ + S2 ) = 1 + S2 gives 1−τ
+ τ +S
(thm2 householder cauchy schwarz p2),
≥ 1+S
2
2
whence α ≤ S2 .

Part (b). Every 3 × 3 symmetric involution Q =
̸ ±I3 has spectrum either {+1, +1, −1} or
{−1, −1, +1}; since (−Q) ◦ (−Q) = Q ◦ Q, every non-identity matrix in O3 is a Householder
involutive orthostochastic matrix P = (I3 − 2ww⊤ )◦2 . If P x = −αx has a zero coordinate, then
x is proportional to (1, −1, 0), where αp−1 · 1 < 1 holds trivially for all p > 1 since α ∈ (0, 1).
Otherwise, scaling so that x = (1, −y, −(1 − y)) with y ∈ (0, 1/2], set z := y(1 − y) ∈ (0, 1/4] and
u := (4z)1/3 ∈ (0, 1]. Equation (8) reads
4
1
τ + 2z
2τ 3 + z
−2=
+ 2
−2=
,
1+α
1−τ
τ +τ +z
(1 − τ )(τ 2 + τ + z)
where all six quadratic and cross terms cancel identically (thm2 dim3 miracle cancel).
We claim that for all u ∈ (0, 1] and all admissible τ ∈ (−y, 1),
2τ 3 + u3 /4
2
≥ u2 .
2
3
(1 − τ )(τ + τ + u /4)
3

(11)

First, if τ ∈ (−y, 0], then 0 < τ + y ≤ y, 0 < τ + 1 − y ≤ 1 − y, and 0 < 1 − τ < 1 + y ≤ 3/2, so
directly from (8),
4
1
y
1−y
2
2
2
−2=
+
+
− 2 > + 1 + 1 − 2 = ≥ u2 .
1+α
1−τ
τ +y τ +1−y
3
3
3
It therefore remains to prove (11) for τ ∈ (0, 1). Clearing positive denominators, (11) is equivalent
to 3(8τ 3 + u3 ) ≥ 2u2 (1 − τ )(4τ 2 + 4τ + u3 ), which rearranges to the depressed cubic inequality
Aτ 3 + C ≥ Bτ with
A := 8(u2 + 3) > 0,

B := 2u2 (4 − u3 ) > 0,

C := u3 (3 − 2u2 ) > 0.

By the exact 3-term weighted AM–GM identity 4(X + Y )3 − 27XY 2 = (2X − Y )2 (X + 4Y ) ≥ 0
(thm2 cubic amgm identity) applied to X = Aτ 3 ≥ 0 and Y = C ≥ 0, we obtain
4(Aτ 3 + C)3 − 4(Bτ )3 = (2Aτ 3 − C)2 (Aτ 3 + 4C) + τ 3 (27AC 2 − 4B 3 ).
6


Direct expansion factors out 8u6 (1 − u) identically (thm2 bridge discriminant nonneg):
27AC 2 − 4B 3
= 27(u2 + 3)(3 − 2u2 )2 − 4(4 − u3 )3
8u6


= (1 − u) 473 + 473u − 256u2 − 64(u3 + u4 + u5 ) − 4(u6 + u7 + u8 ) .

Since uj ≤ u2 ≤ 1 on [0, 1] for all j ≥ 2, the negative terms sum to at most (256 + 192 + 12)u2 =
460u2 ≤ 460 < 473, leaving a strict positive margin ≥ 13(1 − u) ≥ 0. Hence (Aτ 3 + C)3 ≥ (Bτ )3 ,
4
proving Aτ 3 + C ≥ Bτ and (11) (thm2 dim3 bridge polynomial). Solving 1+α
− 2 ≥ 23 u2 for α
2

gives the left inequality of (9): α ≤ 3−u
.
3+u2
For the right inequality of (9), taking − ln reduces it to

 2

u
3 + u2
= 2 artanh
.
H(y) = −y ln y − (1 − y) ln(1 − y) ≤ ln
2
3−u
3

(12)

By Topsøe’s sharp binary entropy inequality [11, Theorem 1.2], H(y) ≤ (ln 2) (4y(1 − y))1/(2 ln 2)
3
for all y ∈ [0, 1]. Writing v := u2 = (4y(1 − y))2/3 ∈ (0, 1] and γ := 4 ln
2 ≈ 1.08202 > 1, we have
1/(2
ln
2)
γ
γ
(4y(1 − y))
= v . Consider ϕ(v) := 2 artanh(v/3)/v on (0, 1]. Its derivative is

 v 
3v
′
−γ−1
=: 2v −γ−1 q(v).
ϕ (v) = 2v
− γ artanh
9 − v2
3
3
ln 2
Here q(0) = 0 and q(1) = 83 − 4 ln
2 · 2 = 0, while


3 (1 + γ)v 2 − 9(γ − 1)
q (v) =
(9 − v 2 )2
′

changes sign exactly once on (0, 1) from negative (q ′ (0) < 0) to positive (q ′ (1) = 3(10−8γ)
> 0
64
since 8γ = 6/ ln 2 < 10). Therefore q(v) < 0 throughout (0, 1), so ϕ is strictly decreasing on (0, 1]
and ϕ(v) > ϕ(1) = ln 2 for all v ∈ (0, 1). This proves H(y) ≤ (ln 2)v γ < 2 artanh(v/3) for all
y ∈ (0, 1/2), establishing (12) and (9). Finally, weighted power-mean monotonicity (Mp−1 ≥ M0 )
with weights (y, 1 − y) gives (y p + (1 − y)p )1/(p−1) ≥ y y (1 − y)1−y ≥ α for every real p > 1, while
αp−1 (y p + (1 − y)p ) ≤ 1 is immediate. Thus pO
c (3) = 1.
1−y
k−2
1
Part (c). Fix k ≥ 3, y ∈ (0, 1/k), z = k−1
, and τ0 = 2(k−1)
∈ (0, 1/2). Note that 1 − τ0 = τ0 + k−1
=
k
2(k−1) . Prescribing p1 , pj via (8) with τ = τ0 automatically satisfies the converse consistency check
P
p⊤ x = τ0 : indeed, using k+1
j=2 yj = 1,
k+1

k+1

j=2

j=2

X
 1 − τ0 X yj (τ0 + yj )
4
p⊤ x − τ0 =
−
=1−
yj = 0,
1+α
1 − τ0
τ0 + yj
so H (k) (y)x = −αx holds identically. Moreover, u 7→ τ0u+u is strictly concave on (0, ∞), so Jensen’s
2

−1)
4
1
4
1
1
inequality gives 1+α
≤ 1−τ
+ τk·(1/k)
= 4(k−1)(k
< 4 and 1+α
> 1−τ
+ τ0 +1/(k−1)
= 4(k−1)
≥
k
k(k2 −2)
0
0
0 +1/k
8
3 > 2 for all k ≥ 3 and y ∈ (0, 1/k), ensuring α(k, y) ∈ (0, 1) and pi > 0.

4
Differentiating 1+α
at

y = 0 gives
d
dy


4
1+α


=
y=0

−τ0
1
2(k − 1)(k − 2) 2(k − 1)
8(k − 1)2
=
−
+
=
.
+
1 2
τ0
k2
k−2
k 2 (k − 2)
(τ0 + k−1
)


2
2(k−1)
1
k2
1
2) .
Since α(k, 0) = k−1
and (1+α(k,0))
=
,
we
obtain
α(k,
y)
=
1
−
y
+
O(y
2
4
k−1
k−2
4(k−1)
Expanding αp−1 − ((k − 1)z p + y p ) using the exact identity p(k − 2) − 2(k − 1)(p − 1) = (2k − 2) − kp
(thm3 householder slope identity) yields (10), which is strictly positive for small y > 0 whenever
p < 2 − 2/k.
7


Table 1: Exact zero-axiom Lean 4.36.0 and exact-Q power-sandwich refutations of Lemma 2.1 inside
the Householder involutive orthostochastic class Ok+1 ⊂ Sk+1 across n = k + 1 ∈ {4, 5, 6, 7, 11, 26},
S
crossing p = 3/2 at n = 6 (p = 1.55) and approaching pO
c (∞) = pc (∞) = 2.
Dim n

2 − k2

4
5
6
7
11
26

4/3 ≈ 1.333
3/2 = 1.500
8/5 = 1.600
5/3 ≈ 1.667
9/5 = 1.800
48/25 = 1.920

Test p

τ0

y

13/10 = 1.30 1/4
1/5000
29/20 = 1.45 1/3
1/1000
31/20 = 1.55 3/8
1/1000
8/5 = 1.60
2/5
1/1000
7/4 = 1.75
4/9
1/2000
19/10 = 1.90 23/48 1/10000

Exact α ∈ Q

Integer Margin

12501667/25023329
8120570 < 8120576
4001009/12038967
609114 < 609131
1250171/5013989
465819 < 465835
2400211/12030977
380141 < 380162
17778039/160181941
1922840 < 1922882
1026786317/24648008283 57243698 < 57243794

Lean 4 Axioms
none (0 ax.)
none (0 ax.)
none (0 ax.)
none (0 ax.)
none (0 ax.)
none (0 ax.)


k
1
Independently, let M = k−1
Ik − k−1
Jk ⊕ [1] ⪰ 0 (rank k), fix an orthonormal basis u0 =
√1 (1k , 0)⊤ , u1 , . . . , uk−1 ⊥ {u0 , uk } supported on {1, . . . , k}, and uk = (0, . . . , 0, 1)⊤ , and rotate
k
(u0 , uk ) by angle θ (c := cos θ, s := sin θ, t := s2 ∈ (0, 1)) into ũ0 = cu0 + suk , ũk = −su0 + cuk .
Forming P (k) (t) ∈ Sk+1 via (2) yields the equitable partition {{0}, {1, . . . , k − 1}, {k}} with 3 × 3
orbit quotient


t2
1 − t t(1 − t)
1−t
k−2
t
,
Rk (t) =  k−1
k−1
k−1
t(1 − t)
t
(1 − t)2
whose determinant is −(1 − 2t)2 /(k − 1) and whose reduced characteristic polynomial (factoring
out λ = 1) is (k − 1)λ2 − (k − 2 − 2(k − 1)u)λ − (1 − 4u) = 0 (u = t(1 − t)). Solving for the unique
negative root −α(t) and its normalized eigenvector (1, b(t), c(t)) (with (k − 1)b(t) + c(t) = −1) gives


1
2(k − 1)
1
k−2
2
2
α(t) =
1−
t + O(t ) ,
b(t) = −
1−
t + O(t ) ,
k−1
k
k−1
k
k−2
t + O(t2 ) < 0.
c(t) = −
k
Hence (−c(t))p = O(tp ) = o(t) for p > 1 and α(t)p−1 /((k − 1)|b(t)|p + |c(t)|p ) = 1 + 2k−2−kp
t+
k
min(2,p)
O(t
) > 1 for every p < 2 − 2/k. Table 1 records six Householder orthostochastic witnesses
(with 100% rational entries Pij ∈ Q and rational α ∈ Q) certified with zero axioms in Lean 4
(each embedding the exact cleared-denominator secular equation and (k − 1)z + y = 1) up to
p = 19/10 = 1.90.
Remark 3.2 (Methodological Resolution of Remark 3.2 of [6]). Remark 3.2 of [6] noted that pushing
the χsv (G) bound into [3/2, 2) cannot pass through arbitrary matrices in DSn and asked whether
exploiting the Schur–Gram structure Pij = (ui ◦ uj )⊤ M (ui ◦ uj ) suffices. Theorem 3.1(c) settles this
decisively in the negative: even within the much smaller rank-1-Gram involutive orthostochastic
S
class On ⊂ Sn , the global threshold remains pO
c (∞) = pc (∞) = 2. Indeed, reconstructing B :=
U diag(x)U ⊤ from P (k) (t) yields nonzero diagonal entry Bk+1,k+1 = s2 · 1 + c2 c(t) = k2 t + O(t2 ) and
off-diagonal mismatch (B ◦ M )a,k+1 = 0 ̸= −αBa,k+1 . Any proof of pc (χsv ) < 2 must therefore
exploit the off-diagonal matrix equation A ◦ M = −αA (and/or the zero-diagonal condition Aii = 0)
rather than the diagonal pinching equation P λ = −αλ alone.
Remark 3.3 (Empirical Extension to S3 ). Monte Carlo sampling of 50,000 random pairs (U, M ) of
Gram ranks 1, 2, 3 in S3 yielded max α/e−H(y) = 0.999572 < 1 (attained near y = 1/2 by Householder
matrices), and unconstrained exact-feasible optimization on S3 at p ∈ {1.01, 1.05, 1.10, 1.15} returned
max ratio = 1.0000000, motivating the conjecture (Open Problem 2) that pSc (3) = pO
c (3) = 1 extends
across all Gram ranks m ≤ 3.

8


(a) Exact d = 3, ∞ Thresholds & Lower Bounds: d ⊂ d ⊂ DSd

(b) Dimension-3 Collapse pc(3) = 1 via Exact Bridge
1.0

Critical exponent p

1.8
1.6
1.4

Crosses 3/2 at d = 6

DSd: exact pc(3) = 3/2, LB 2 − d −1 1
d ⊂ d: exact pc(3) = 1, LB 2 − d −2 1
Lean 4 (0-axiom) d refutations
SRG & Dual Polar threshold p = 3/2
Global barrier pc(∞) = 2

1.2
Collapse: 3/2 → 1

1.0
5

10

15

Dimension d = k + 1

20

Maximum negative eigenvalue α

2.0

DS3 (y) = 1 − y + y (p = 3/2)
αmax
1 + 2y − 2y 2 c
2

Entropy ceiling e−H(y) = yy(1 − y)1 − y
Algebraic bridge 33 −+ (4(4yy(1(1 −− yy))))2/32/3

0.9

3
Exact αmax
(y) (pc(3) = 1)

0.8
0.7
0.6
0.5

25

0.0

0.1

0.2

0.3

Eigenvector asymmetry y ∈ (0, 1/2]

0.4

0.5

Figure 1: (a) Exact d = 3, ∞ thresholds and proven lower-bound staircases comparing general
doubly-stochastic matrices DSd (exact pDS
c (3) = 3/2, lower bound 2 − 1/(d − 1)) with involutive
orthostochastic and Schur–Gram matrices Od ⊂ Sd (exact pO
c (3) = 1, lower bound 2 − 2/(d − 1)),
showing our six zero-axiom Lean 4 refutations crossing p = 3/2 at d = 6 (p = 1.55) and reaching
2/3

O3 (y) ≤ 3−(4y(1−y))
p = 1.90 at d = 26. (b) Exact dimension-3 separation αmax
< e−H(y) , proving
3+(4y(1−y))2/3
DS3
−H(y) .
pO
c (3) = 1 in contrast with αmax (y) which crosses above e

4

Parity Sign-Alternating Dual Polar Graphs 2 A2d−1 (s)

For every integer diameter d ≥ 2 and every prime power s ≥ 2, let G = 2 A2d−1 (s) denote
the Hermitian dual polar distance-regular graph on maximal totally isotropic subspaces of a 2d2
2
dimensional Hermitian space F2d
s2 (PG(2d − 1, s ), classical parameters (d, b, α, β) = (d, s , 0, s) and
dual Q
polar parameter e = 1/2 in Brouwer–Cohen–Neumaier [1, Section 9.4, Theorem 9.4.3]). It has
2i+1 + 1) vertices, d + 1 distinct eigenvalues, maximum clique size ω(G) = s + 1, and
v = d−1
i=0 (s
exact eigenvalues and multiplicities (0 ≤ j ≤ d)
s2(d−j)+1 − s − s2j + 1
θj =
,
s2 − 1

  2d+1−2j
j
d
s
+ s2j Y s2d+1−2i + 1
mj =
,
j s2 s2d+1−2j + 1
s2i−1 + 1

(13)

i=1

d
s2d −1
s2d −1
j q is the Gaussian q-binomial coefficient. In particular, k = θ0 = s s2 −1 and θd = − s2 −1 =
−k/s. Because 2 A2d−1 (s) is distance-regular, the minimal idempotent Ed ⪰ 0 of its Bose–Mesner

where


algebra associated with θd has constant diagonal (Ed )ii = md /v and constant edge entry (Ed )ij = η1
(ij ∈ E); taking the diagonal entry of AEd = θd Ed gives θ0 η1 = θd (md /v), so the normalized Gram
matrix M := mvd Ed ⪰ 0 satisfies Mii = 1 and Mij = θd /θ0 = −1/s on every edge ij ∈ E, providing
an explicit strict vector (s + 1)-coloring. Combining this with ω(2 A2d−1 (s)) = s + 1 (the maximal
cliques are the s + 1 maximal totally isotropic subspaces through a fixed (d − 1)-dimensional isotropic
subspace) and Lovász’s sandwich yields
s + 1 = ω(2 A2d−1 (s)) ≤ χv (2 A2d−1 (s)) ≤ χsv (2 A2d−1 (s)) ≤ 1 −

θ0
= s + 1.
θd

At d = 2, 2 A3 (s) is precisely the collinearity SRG of GQ(s, s2 ) from [4, 6]. For d ≥ 3, 2 A2d−1 (s) is
non-SRG (d + 1 ≥ 4 distinct eigenvalues) and exhibits a striking parity alternation.
Theorem 4.1 (Parity Sign-Alternation and Universal 1/s Closure of 2 A2d−1 (s)). Fix any diameter
d ≥ 2 and let s ≥ 2 be a prime power.
(a) Exact sign split: θj > 0 if and only if 0 ≤ j ≤ ⌊d/2⌋, and θj < 0 if and only if ⌊d/2⌋ + 1 ≤ j ≤ d.
9


(b) Parity Sign-Alternation Law: For each fixed d ≥ 2 and fixed real p ∈ (1, 3/2], as s → ∞ (with
implicit constants depending on d),
(
)

Ep− (2 A2d−1 (s))/Ep+ (2 A2d−1 (s)) if d is even,
= sp−1 1 + (p − 1)s−1 − s2p−4 + O(s−2 )
Ep+ (2 A2d−1 (s))/Ep− (2 A2d−1 (s)) if d is odd
(14)
(while for p ∈ (3/2, 2) the ratio equals sp−1 (1 − s2p−4 + O(s4p−8 + s−1 )) < sp−1 ). Consequently,
for every p ∈ (1, 3/2) and sufficiently large s, even-diameter graphs 2 A4r−1 (s) violate Direction 2
(Ep− /Ep+ > sp−1 ), whereas odd-diameter graphs 2 A4r+1 (s) (d = 2r + 1 ≥ 3) violate Direction 1
(Ep+ /Ep− > sp−1 )—furnishing an infinite distance-regular graph family refuting Direction 1 all
the way up to p → 3/2− .
(c) Diameter-independent leading p = 3/2 safety margin: For each fixed diameter d ≥ 2, evaluating (14) at p = 3/2 as s → ∞ gives
+ 2
E3/2
( A2d−1 (s))

log s − 2 log

− 2
E3/2
( A2d−1 (s))

=

1
+ Od (s−2 ) > 0,
s

(15)

with leading coefficient 1/s independent of d (and implicit Od (s−2 ) constant depending on d), so
both directions hold for all sufficiently large s ≥ s0 (d). Exact integer power-sandwiches verify
both directions at p = 3/2 for all d ∈ {2, . . . , 6}, s ∈ {2, 3, 4, 5}, and a zero-axiom Lean 4 proof
certifies both the Direction-1 refutation at p = 11/10 and both-direction p = 3/2 closure on
2 A (2) (v = 891, χ = 3).
5
sv
Proof. Part (a) follows from s2(d−j)+1 − s2j > 0 ⇐⇒ 4j < 2d + 1 ⇐⇒ j ≤ ⌊d/2⌋ (the remaining
term 1 − s cannot flip the sign since s≥ 2 and |2(d − j) +P
1 − 2j| ≥ 1).
d
For (b), from (13) we have degs j 2 = 2j(d − j) and ji=1 (2d + 1 − 2i − (2i − 1)) = 2j(d − j),
2d+1−2j

s

2j

while ss2d+1−2j+s
= smax(0,4j−2d−1) (1 + O(s−1 )). Tracking exact O(s−1 ) terms:
+1

 dj 2 = s2j(d−j) (1 + O(s−2 )) (only even powers of s−1 );
s
Qj s2d+1−2i +1
 in i=1 s2i−1 +1 , the unique O(s−1 ) factor arises at i = 1 from (s+1)−1 = s−1 (1−s−1 +O(s−2 ))
(whenever j ≥ 1; for j = 0 the product is 1).
Case 1: Even d = 2r (r ≥ 1). The positive indices are 0 ≤ j ≤ r with θj = s2(2r−j)−1 (1 − s4j−4r−1 +
O(s−2 )) and mj = s4j(2r−j) (1 − s−1 1j≥1 + s4j−4r−1 + O(s−2 )). The leading positive term is j = r,
where 4j − 4r − 1 = −1, giving
θr = s2r−1 (1 − s−1 + O(s−2 )),

2

2

mr = s4r (1 − s−1 + s−1 + O(s−2 )) = s4r (1 + O(s−2 )),

2

so mr θrp = s4r +(2r−1)p (1 − ps−1 + O(s−2 )). Notice the exact cancellation of −s−1 and +s−1 in mr .
2
p
The runner-up positive term is j = r − 1, with mr−1 θr−1
= s4r +(2r−1)p · s2p−4 (1 + O(s−1 )); for r ≥ 2,
all j ≤ r − 2 carry relative weight at most s4p−16 = o(s−2 ) for p < 2 (and are absent when r = 1).
Hence

2
Ep+ = s4r +(2r−1)p 1 − ps−1 + s2p−4 + O(s2p−5 + s−2 ) .
On the negative side (j ≥ r + 1), the leading term is j = r + 1, where 4j − 4r − 1 = +3:
|θr+1 | = s2r (1 + O(s−2 )),

2

2

mr+1 = s4(r −1)+3 (1 − s−1 + O(s−2 )) = s4r −1 (1 − s−1 + O(s−2 )),

while for r ≥ 2 the runner-up j = r + 2 carries relative weight s2p−8 = o(s−2 ) for p < 2 (and is
2
absent when r = 1). Thus Ep− = s4r −1+2rp (1 − s−1 + O(s−2 )).
Case 2: Odd d = 2r + 1 (r ≥ 1). The positive side (0 ≤ j ≤ r) is dominated by j = r, where
4j − 2d − 1 = −3:
θr = s2r+1 (1 + O(s−2 )),

mr = s4r(r+1) (1 − s−1 + O(s−2 )),
10


Table 2: Exact integer power-sandwich parity-alternating refutations in (1, 3/2) and exact bothdirection p = 3/2 closure for Hermitian Dual Polar graphs 2 A2d−1 (s) ((d, s2 , 0, s), ω = χv = χsv =
s + 1).
Graph

d

2

A3 (2) 2 (even)
A5 (2) 3 (odd)
2
A5 (3) 3 (odd)
2
A5 (5) 3 (odd)
2
A7 (2) 4 (even)
2
A9 (2) 5 (odd)
2

s χsv Test p

Violated Dir.

Exact Integer Certificate (scale = 104 ) p = 3/2 Closure

2
2
3
5
2
2

Dir 2 (Ep− /Ep+ )
Dir 1 (Ep+ /Ep− )
Dir 1 (Ep+ /Ep− )
Dir 1 (Ep+ /Ep− )
Dir 2 (Ep− /Ep+ )
Dir 1 (Ep+ /Ep− )

413916 > 411797
28863323 > 28820176 (Lean 4, 0 ax.)
3268694153 > 3266739588
1486104128614 > 1485239637665
7571708492 > 7539163971
8586136903428 > 8562814291182

3
3
4
6
3
3

6/5
11/10
6/5
5/4
11/10
11/10

Verified (both dir.)
Both dir. (Lean 4, 0 ax.)
Verified (both dir.)
Verified (both dir.)
Verified (both dir.)
Verified (both dir.)

2

with j = r − 1 carrying relative weight s2p−8 = o(s−2 ) for p < 2. Thus Ep+ = s4r +4r+(2r+1)p (1 − s−1 +
O(s−2 )). On the negative side (j ≥ r + 1), the leading term is j = r + 1, where 4j − 2d − 1 = +1:
|θr+1 | = s2r (1−s−1 +O(s−2 )),

2

2

mr+1 = s4r +4r+1 (1−s−1 +s−1 +O(s−2 )) = s4r +4r+1 (1+O(s−2 )),

again with exact cancellation of O(s−1 ) in mr+1 , while the runner-up j = r + 2 contributes
2
mr+2 |θr+2 |p = s4r +4r+1+2rp · s2p−4 (1 + O(s−1 )). Hence

2
Ep− = s4r +4r+1+2rp 1 − ps−1 + s2p−4 + O(s2p−5 + s−2 ) .
−1

−2

1−s +O(s )
Dividing Ep− /Ep+ (even d) or Ep+ /Ep− (odd d) gives sp−1 1−ps−1 +s
2p−4 +O(s2p−5 +s−2 ) . When p ∈ (1, 3/2],
4p−8
−2
2p−5
−2
we have 2p − 4 ≤ −1, so s
≤ s and s
≤ s , yielding (14) with exact remainder O(s−2 );
when p ∈ (3/2, 2), 2p − 4 ∈ (−1, 0) dominates s−1 and expanding (1 + s2p−4 + · · · )−1 yields
sp−1 (1 − s2p−4 + O(s4p−8 + s−1 )) < sp−1 .
Finally, for p ∈ (1, 3/2) we have 2p − 4 < −1, so +(p − 1)s−1 dominates −s2p−4 , violating (1) for
+
−
−
+
large s. At p = 3/2, 2p − 4 = −1 and (p − 1) − 1 = −1/2, so max(E3/2
/E3/2
, E3/2
/E3/2
) = s1/2 (1 −
1 −1
+ O(s−2 )); taking 2 log gives (15). For 2 A5 (2) (v = 891, spec = {421 , 9252 , (−3)616 , (−21)22 }),
2s
√
√
√
√
√

Direction 1 at p = 3/2 reduces to 6804 + 42 42 ≤ 1848 6 + 462 42 ⇐⇒ √
81 ≤ 22
42,
√ 6+5 √
certified by 532 < 2904, 322 < 1050, 81 < 53 + 32 = 85; Direction 2 reduces to 44 3 + 9 21 ≤ 162 2
−
+
(and also holds immediately from E3/2
< E3/2
), certified by 442 · 3 < 772 , 92 · 21 < 422 , 77 + 42 < 229,
2292 < 1622 · 2 (thm4 dual polar 2A5 p32 closure). Direction 1 at p = 11/10 is refuted by
616 · 35887 + 22 · 305172 = 28820176 < 28863323 = 610343 + 252 · 112115 (thm4 dual polar 2A5
dir1 refutes 11 10).
Remark 4.2 (Self-Contained SRG Contrast and Ovoid-Partition Consequence). The Direction-1
violation on odd-diameter 2 A2d−1 (s) contrasts sharply with every connected non-complete strongly
regular graph G: an SRG has eigenvalues k > r ≥ 0 > θmin with multiplicities 1, f, g, so tr(A) = 0
gives g|θmin | = k + f r and hence, for every real p > 1,
Ep+ (G)
Ep− (G)

=

kp + f rp
k p−1 (k + f r)
≤
=
g|θmin |p
g|θmin |p


k
|θmin |

p−1

≤ (χv (G) − 1)p−1 ≤ (χsv (G) − 1)p−1 ,

so every connected SRG satisfies Direction 1 unconditionally for all p > 1. Moreover, because the
Elphick–Tang–Zhang bound (1) holds unconditionally for the fractional chromatic number χf (G)
(and hence χ(G)) for all p > 1, our zero-axiom Lean 4 Direction-1 refutation on 2 A5 (2) at p = 11/10
immediately implies χf (2 A5 (2)) > χsv (2 A5 (2)) = ω(2 A5 (2)) = 3, and therefore χ(2 A5 (2)) ≥ 4 > 3.
Geometrically, this provides a one-line spectral proof that the Hermitian dual polar space 2 A5 (2)
admits no partition into 3 ovoids (maximal independent sets of Hoffman size v/(s + 1) = 297),
consistent with classical non-existence results for ovoid partitions in Hermitian polar spaces [1].

11


(a) Parity Sign-Alternation in Dual Polar 2A2d − 1(s)

2
2
2

−1.0

A3(s) (d = 2, even (Dir 2))

101

102

A5(s) (d = 3, odd (Dir 1))

A7(s) (d = 4, even (Dir 2))
A9(s) (d = 5, odd (Dir 1))

Dir-2 crossing (< -1)
−1.00
−1.01
101

101

+
− )|
Strict safety gap log s − 2|log(3/2
/3/2

p

+
p

1.00
2

−0.5

d = 2 (2A3(s))

1.01

0.5

−

/ )
Signed ratio (plog(−1)log
at p = 5/4
s

1.0

0.0

(b) Universal 1/s Closure Gap at p = 3/2 Across All d

Dir-1 crossing (> +1)

d = 3 (2A5(s))
d = 4 (2A7(s))

10−1

d = 5 (2A9(s))

d = 10 (2A19(s))

Universal asymptote 1/s

10−2

10−3

10−4

102

102

101

Field parameter s (prime power, χsv = s + 1)

102

Field parameter s

103

104

log(E + /E − )

p
p
2
Figure 2: (a) Signed normalized ratio (p−1)
log s at p = 5/4 for A2d−1 (s) (d = 2, 3, 4, 5) with
zoomed insets showing the strict crossings into the Direction-1 (> +1, odd d) and Direction-2 (< −1,
even d) violation zones. (b) Universal 1/s collapse of the strict p = 3/2 logarithmic safety gap
+
−
log s − 2| log(E3/2
/E3/2
)| across d ∈ {2, 3, 4, 5, 10} up to s = 104 .

5

DNN Decomposition, Exact Algebraic ntwin (G) ≤ 7 Closure, and
Association-Scheme Audit

We now turn to Conjecture 6.3 of [5] (χv (G) for non-integer p > 2). Recall that B ∈ DNNn means
B = B ⊤ ⪰ 0 and Bij ≥ 0 entrywise.
Theorem 5.1 (Exact DNN Decomposition and Exact Algebraic ntwin (G) ≤ 7 Closure). Let
G = (V, E) be any simple graph on n vertices with at least one edge.
1
(a) Exact DNN decomposition: Let t := χv (G) > 1 and let M ⪰ 0 (Mii = 1, Mij ≤ − t−1
on E) be
an optimal vector t-coloring Gram matrix. Then


1
1
1−
J − A(G) = 1 −
M + N,
Nij ≥ 0 ∀i, j.
(16)
t
t

Consequently, ⟨A(G), B⟩ ≤ 1 − χv 1(G) ⟨J, B⟩ for every B ∈ DNNn , recovering the p = 2 bound
of Coutinho–Spier [2] and Coutinho–Spier–Zhang [3] in three lines via B = A± ◦ A± ∈ DNNn .

(b) Exact algebraic n ≤ 7 identity and twin-reduced closure upgrade (ntwin (G) ≤ 7): Every graph
H on at most 7 vertices satisfies χv (H) = χsv (H) identically. Consequently, every graph G (of
arbitrary order n) with at most ntwin (G) ≤ 7 non-adjacent twin classes satisfies χv (G) = χsv (G)
and therefore obeys Conjecture 6.3 for all real p ≥ 2.
Proof. For (a), define N := (1 − 1/t)J − A(G) − (1 − 1/t)M . On the diagonal (i = j), Nii =
(1 − 1/t) − 0 − (1 − 1/t) = 0. On every edge ij ∈ E, Mij ≤ −1/(t − 1) gives −(1 − 1/t)Mij =
1
1
t−1
− t−1
/ E, Mij ≤ 1 (since M ⪰ 0
t Mij ≥ t , so Nij = − t − t Mij ≥ 0. On every non-edge ij ∈
and Mii = 1) gives Nij = (1 − 1/t)(1 − Mij ) ≥ 0 (homogenized over rational scales t = N/D,
Mij = mij /Q in Lean 4 as thm4 dnn vector coloring decomp). Taking inner products with any
B ∈ DNNn yields ⟨(1 − 1/t)J − A(G), B⟩ = (1 − 1/t)⟨M, B⟩ + ⟨N, B⟩ ≥ 0. Applying this to
B = A+ ◦ A+ ∈ DNNn : since A is a {0, 1}-adjacency matrix (A2ij = Aij ), entrywise Cauchy–Schwarz
2
P
P
over edges gives (E2+ )2 = ⟨A, A+ ⟩2 =
≤ |2E| ij∈E (A+ )2ij = ∥A∥2F ⟨A, A+ ◦ A+ ⟩,
ij∈E 1 · (A+ )ij
while ⟨J, A+ ◦ A+ ⟩ = ∥A+ ∥2F = E2+ and ∥A∥2F = E2+ + E2− . Thus (E2+ )2 ≤ (E2+ + E2− )(1 − 1/t)E2+ ,
giving χv (G) ≥ 1 + E2+ /E2− (and symmetrically for A− ).
12


For (b), we proceed by induction on n = |V (H)| ≤ 7 using exact primal–dual formulations
χsv (H) = min{λmax (Y ) : Yii = 1, Yij = 1 for ij ∈ E}
= max{⟨J, B⟩ : B ⪰ 0, tr(B) = 1, Bij = 0 for i ̸= j, ij ∈
/ E},
with χv (H) given by the identical primal program subject to the extra constraint B ∈ DNNn (Bij ≥ 0).
∗ = 0 on non-edges ij ∈
Thus exhibiting B ∗ ∈ DNNn (tr(B ∗ ) = 1, Bij
/ E, i =
̸ j) and Y ∗ (Yii∗ = 1,
∗
∗
∗
Yij = 1 on edges ij ∈ E) with ⟨J, B ⟩ = λmax (Y ) proves χv (H) = χsv (H) identically. Disconnected
graphs reduce to connected components; perfect graphs satisfy ω(H) = χv (H) √
= χsv (H) = χ(H);
and for n ≤ 5 the unique connected imperfect graph is C5 (χv (C5 ) = χsv (C5 ) = 5).
For n ∈ {6, 7}, exhaustive exact enumeration of the Graph Atlas yields precisely 7 connected
imperfect graphs on n = 6 vertices and 129 on n = 7 vertices (136 total, verified in src/audit
association schemes and n7 atlas.py). Four elementary exact reductions eliminate 128 of them
immediately:
1. Sandwich equality (ω(H) = χ(H)): 100 graphs satisfy ω(H) = χ(H), forcing χv (H) = χsv (H) =
ω(H).
̸ v with N (u) ⊆ N (v). Then
2. Dominated-vertex retraction: 25 graphs admit non-adjacent u =
H − u ⊆ind H and u 7→ v defines a graph homomorphism H → H − u, so monotonicity of
both χv and χsv under homomorphisms forces χv (H) = χv (H − u) = χsv (H − u) = χsv (H) by
induction.
3. Universal-vertex join: 2 graphs have a universal vertex (H = H ′ ∨ K1 ). Since H = H ′ ⊔ K1 and
both ϑ and ϑ′ are strictly additive on disjoint unions, χv (H) = χv (H ′ )+1 = χsv (H ′ )+1 = χsv (H)
by induction.
4. C5 -homomorphism
sandwich: 1 graph contains an induced
√
√ C5 and maps homomorphically to
C5 , giving 5 = χv (C5 ) ≤ χv (H) ≤ χsv (H) ≤ χsv (C5 ) = 5.
Exactly 8 irreducible 7-vertex graphs remain (all with ω = 3, χ = 4 except C7 ), and they collapse into
four exact algebraic primal–dual certificates (Table 3), every single identity and strict inequality
of which is verified in 100% pure Fraction number-field arithmetic (verify n7 exact primal dual)
with root brackets certified with zero axioms in Lean 4 (thm4 n7 exact root brackets):
 Chain G878 ⊂ G998 ⊂ G1104 (3 graphs): Explicit spanning subgraph inclusions hold (G878 has
m = 11, | Aut | = 8; adding (1, 4) gives G998 and adding (2, 3) gives G1104 ). Over Q(u) where
2
4u3 + 7u2 − 4u − 8 = 0 (u ∈ (1.04378, 1.04379)), setting t1 = 4−u
= −8u2 − 2u + 14 (root of
2−u2
t3 − 5t2 − 8t + 44 = 0, ≈ 3.196558), x1 = −u/(2 − u2 ), y1 = (t1 − 2 − t14−1 )/2, z1 = u − 1 yields a
dual matrix YG∗1104 (Yij∗ = 1 on E(G1104 ), non-edges x1 , z1 , 2y1 − 1) whose complete 7-eigenvalue
spectrum over Q(u) is {t31 , (5 + 2y1 − 2t1 )1 , (2 − 2y1 − t1 )1 , (2 − 2y1 )1 , (2y1 − 2)1 } (all four non-top
eigenvalues strictly < t1 , certified by an explicit 7-vector
eigenbasis with det W =
̸ 0 and the exact
P
positive-weight Gram identity t1 I7 − YG∗1104 = 4s=1 cs qs qs⊤ , cs > 0), together with a strictly
∗
∗
∗
positive primal BG
∈ DNN7 supported on E(G878 ) with tr(BG
) = 1 and ⟨J, BG
⟩ = t1 .
878
878
878
Monotonicity under spanning subgraphs closes all three graphs simultaneously:
∗
t1 = ⟨J, BG
⟩ ≤ χv (G878 ) ≤ χv (G998 ) ≤ χv (G1104 ) ≤ χsv (G1104 ) ≤ λmax (YG∗1104 ) = t1 .
878

 Graph G1005 (1 graph, | Aut | = 6): Over Q(t2 ) where t32 − 12t2 + 8 = 0 (t2 = 4 cos 2π
9 ∈
t2 −2t −2

2
(3.06417, 3.06418)), setting a2 = 22(t2 −1)
, b2 = a2 − 2, c2 = − a2 (t32 −1) gives YG∗1005 whose
complete 7-eigenvalue spectrum over Q(t2 ) is {t42 , (5 + 2a2 − 2t2 )1 , (1 − a2 − t2 )2 } (remaining
three eigenvalues strictly < t2 , certified
by a full 7-vector eigenbasis with det W ̸= 0 and the exact
P
∗
Gram identity t2 I7 − YG∗1005 = 3s=1 cs qs qs⊤ , cs > 0) and an S3 -invariant primal BG
∈ DNN7
1005
∗
with ⟨J, BG1005 ⟩ = t2 .

13


Table 3: Exact zero-float algebraic primal–dual certificates (B ∗ ∈ DNN7 , ⟨J, B ∗ ⟩ = λmax (Y ∗ )) closing
all 8 irreducible 7-vertex imperfect graphs (completing the exact proof of χv (H) = χsv (H) for all
n ≤ 7).
Irreducible Family

Graphs Covered

Number Field

Exact Common Value χv = χsv

G878 ⊂ G998 ⊂ G1104
G1005
G1002 ⊂ G1101 → W5
C7 , C7

3 (Atlas 878, 998, 1104)
1 (Atlas 1005)
2 (Atlas 1002, 1101)
2 (C7 , C7 )

Q(u), 4u3 + 7u2 − 4u − 8 = 0
Q(t√2 ), t32 − 12t2 + 8 = 0
Q( 5)
Q(c), 8c3 − 4c2 − 4c + 1 = 0

t1 = −8u2 − 2u + 14 (t3 − 5t2 − 8t + 44 = 0)
3.196558
t2 =√4 cos(2π/9)
3.064178
1+ 5
3.236068
1 + 1/c and 7c/(1 + c) (c = cos π7 )
2.109916, 3.317667

Approx. Value

 Chain G1002 ⊂ G1101 → W5 (2 graphs): Explicit spanning inclusion G1002 √
⊂ G1101 and explicit
homomorphism G1101 → W5 = C5 ∨ K1 give χsv (G1101 ) ≤ χsv (W5 ) = 1 + 5 (certified directly
∗ with +1 on diagonal/edges and −1 on non-edges, full spectrum
by the ±1 dual matrix YW
5
√ 3
√ 3
√
∗ ), while over
{(1 + 5) , (1 − 5) } and exact rank-3 Gram factorization of (1 + 5)I6 − YW
5
√
∗
Q( 5) a rank-3 primal BG1002 ∈ DNN7 (verified PSD by Sylvester’s criterion on all three leading
√
∗
principal minors > 0) achieves ⟨J, BG
⟩ = 1 + 5, closing both graphs identically.
1002
 Circulants C7 and C7 (2 graphs): Over Q(c) where c = cos π7 (8c3 − 4c2 − 4c + 1 = 0, c ∈
1
(0.90096, 0.90097)), explicit circulant primal–dual pairs B ∗ (C7 ) = 17 I + 14c
A1 ∈ DNN7 (y2 =
1
2c−1
2
2
∗
−8c + 2c + 4, y3 = 4c − 3, value 1 + 1/c) and B (C7 ) = 7 I + 7 A2 + 4c(1−c)
A3 ∈ DNN7
7
7c
(y1 = −4c2 + 6c − 3, value 1+c
) certify χv = χsv identically (with full 7 × 7 eigenbasis det W ̸= 0
and exact positive-weight Gram factorizations of tI7 − Y ∗ and B ∗ verified over Q(c)).

Full edge lists, explicit eigenvectors, and closed-form primal–dual weights for all four families
are printed in Appendix A so every identity can be verified directly from the text. This proves
χv (H) = χsv (H) for all n ≤ 7 (confirming the minimum vertex order for χv < χsv is ≥ 8, consistent
with [7]). Finally, if G has ntwin (G) ≤ 7 non-adjacent twin classes (vertices with identical open
neighborhoods, each class forming an independent set), collapsing each class to a single representative
yields an induced subgraph Hred ⊆ind G on |V (Hred )| = ntwin (G) ≤ 7 vertices together with a graph
homomorphism G → Hred . Because both χv and χsv are monotone under homomorphisms and
induced subgraphs, χv (G) = χv (Hred ) = χsv (Hred ) = χsv (G); applying [4, Theorem 2.2] (which
proves (1) for χsv (G) at every real p ≥ 2) immediately closes Conjecture 6.3 for G at every real
p ≥ 2 (upgrading the ntwin ≤ 5 closure of [6]).
Reproducible Large-Gap Association-Scheme LP Audit. To probe Open Problems 1 and 2
on graphs with massive separation χv (G) ≪ χsv (G) (n ≫ 8), we leveraged the exact SDP collapse
in the Bose–Mesner algebra of any commutative association scheme to linear programs:
χsv (GS ) =

min
y0 =1, yi =1 (i∈S)

max(P y)j ,
j

χv (GS ) =

min

y0 =1, yi ≥1 (i∈S)

max(P y)j ,
j

where P is the first eigenmatrix of the scheme. Solved numerically via SciPy HiGHS LP in
our reproducible script src/audit association schemes and n7 atlas.py across all nonempty
proper relation-union graphs in the Hamming schemes H(d, 2) (d = 5 . . . 10), Johnson schemes
J(n, k) ((n, k) ∈ {(10, 4), (12, 5), (14, 6), (16, 7), (18, 6), (20, 7), (24, 6)}), and circulant schemes Zn
(n ∈ {11, 13, 15, 16, 17, 19})—totaling 3,722 graphs evaluated at p ∈ {1.5, 2.0, 2.5}, together with
targeted sweeps at p ∈ {2.0, 2.1, 2.25, 2.5, 2.75} on the maximal-gap champions H(10, 2) (S =
{1, 2, 3, 4, 5, 6, 9, 10}, χv = 207.36 vs χsv = 320.00) and J(20, 7) (S = {1, 2, 3, 4, 5, 7}, χv = 8,568
vs χsv = 18,734, gap 10,166)—we observed zero violations of Conjecture 6.3 for p ≥ 2 and zero
violations of either χsv or χv at p = 3/2.

6

Lean 4.36.0 Formalization and Zero-Float Verification

All exact algebraic cores, integer power-sandwich certificates, and exact n ≤ 7 number-field primal–
dual certificates are machine-checked in two independent, self-contained artifacts:
14


Table 4: Complete Lean 4.36.0 axiom audit for lean/SchurGramHouseholderPEnergy.lean
(-DwarningAsError=true, 21/21 theorems, 0 sorry, 0 Classical.choice, 9 literally zero-axiom).
#

Lean 4 Theorem

Axioms

1–4

thm1 commutator zero leakage coord, thm1 commutator diagonal
rigidity, thm1 pky bridge nonrealizable, thm1 wedge lagrange coord
thm2 householder entrywise decomp, thm2 dim3 miracle cancel, thm2
cubic amgm identity, thm2 bridge discriminant nonneg, thm2 dim3
bridge polynomial, thm2 householder cauchy schwarz p2
thm3 householder O4 refutes 13 10, thm3 householder O5 refutes
29 20, thm3 householder O6 refutes 31 20, thm3 householder O7
refutes 8 5, thm3 householder O11 refutes 7 4, thm3 householder O26
refutes 19 10
thm3 householder slope identity
thm4 dual polar 2A5 dir1 refutes 11 10, thm4 dual polar 2A5 p32
closure
thm4 dnn vector coloring decomp
thm4 n7 exact root brackets

[propext, Quot.sound]

5–10

11–16

17
18–19
20
21

[propext, Quot.sound]

none (0 axioms)

[propext, Quot.sound]
none (0 axioms)
[propext, Quot.sound]
none (0 axioms)

1. Standalone Lean 4.36.0 Kernel (lean/SchurGramHouseholderPEnergy.lean, 21 headline
theorems, zero external imports, zero sorry, zero Classical.choice, compiling cleanly under lean -DwarningAsError=true). Nine headline theorems depend on literally zero axioms
(Table 4), including all six rational Ok+1 refutations with embedded secular equations, both
the Direction-1 refutation and both-direction p = 3/2 closure of 2 A5 (2), and all four exact
root-isolation brackets for Theorem 5.1(b).
2. AST-Audited Zero-Float Python Suite (src/verify schur householder p energy.py,
pytest 6/6 PASS): self-audited via Python ast with 0 float/complex literals, 0 float/complex/
eval/exec calls, and 0 float-library imports (using only pure Python int and Fraction),
verifying all 6 rational Householder Ok+1 refutations (k ∈ {3, 4, 5, 6, 10, 25}), 32 simplex-rotation
identities, 441 grid evaluations of F (u, S) ≥ 13(S − u)S 8 , 24 exact spectrum checks + 6 parityalternating refutations + 20 both-direction p = 3/2 closures on 2 A2d−1 (s), and all 4 exact
number-field primal–dual certificates for n ≤ 7, producing deterministic LF-normalized JSON
(data/certificates.json) with SHA-256:
f589163ed5d1c4b18c9de38531ac5cd0dc8a1818762fc109f9264aefb9b1fd23.

3. Separated Reproducible Atlas & Association-Scheme Script (src/audit association
schemes and n7 atlas.py): reproduces the exact 136-graph combinatorial partition on n ∈
{6, 7} and the HiGHS association-scheme LP sweep, saving data/scheme and atlas audit.json.

Honest Formalization Boundary. The Lean 4 kernel constructively formalizes over Z/N: (i) the
commutative-ring coordinate contraction and zero-leakage rigidity cores of Theorem 2.1 (holding in
any commutative ring, hence R, while the matrix-level deduction and operator-norm/Cauchy–Schwarz
bound of Theorem 2.1(b) are proved in prose); (ii) the Householder decomposition, dimension-3
miracle cancellation, cubic AM–GM, discriminant factorization, polynomial bridge g(τ, u3 /4) ≥ 32 u2 ,
and p = 2 Cauchy–Schwarz inequality; (iii) all six rational Ok+1 power-sandwich refutations together
with their cleared-denominator secular equations and normalization; (iv) the 2 A5 (2) Direction-1
refutation, both-direction p = 3/2 closure, and spectral moments; (v) the fully homogenized DNN
decomposition; and (vi) the exact rational root-isolation brackets for all four n = 7 algebraic fields.
The pure-Fraction Python verifier additionally executes the complete exact number-field linear
algebra, full n-eigenvalue
basis verification (det W ̸= 0) and exact positive-weight Gram factorizaP
∗
tions tIn − Y = s cs qs qs⊤ (cs > 0), Sylvester positivity, and spanning-subgraph/homomorphism
verification for Theorem 5.1(b). Real-analytic steps—Topsøe’s entropy bound, monotonicity of
ϕ(v) = 2 artanh(v/3)/v γ , weighted power-mean monotonicity, and the s → ∞ asymptotic expansions
15


in Theorem 4.1(b)–(c)—are proved in full prose in Sections 2–4; the association-scheme LP sweep is
a separate numerical audit using SciPy HiGHS.

7

Conclusion and Open Problems

We have mapped the exact algebraic boundary between doubly-stochastic pinching and true graphspectral realizability for vector-chromatic p-energy √
bounds: (1) commuting Schur–Gram structure
kills the zero-leakage bridge family Pk,y via the sharp 2 wedge-commutator obstruction and collapses
the 3 × 3 threshold from 3/2 down to pO
c (3) = 1; (2) nonetheless, explicit Householder reflections
S
H (k) ∈ Ok+1 ⊂ Sk+1 rebuild the global barrier pO
c (∞) = pc (∞) = 2, proving that off-diagonal
constraints of A ◦ M = −αA are strictly necessary to penetrate [3/2, 2); (3) Hermitian dual polar
graphs 2 A2d−1 (s) reveal parity sign-alternation with an infinite family of Direction-1 refutations
reaching p → 3/2− while closing for every fixed d ≥ 2 at p = 3/2 as s → ∞ with leading safety margin
s−1 + Od (s−2 ); and (4) an exact zero-float combinatorial and algebraic primal–dual proof establishes
χv (H) = χsv (H) for all n ≤ 7, upgrading twin-reduced Conjecture 6.3 closure to ntwin (G) ≤ 7.
Three crisp problems remain open:
1. Off-diagonal Schur channel in [3/2, 2): Does the full matrix equation B ◦ M = −αB (M ⪰ 0,
Mii = 1, B = B ⊤ , Bii = 0) satisfy (1) for all p ≥ 3/2 across all dimensions n, or does an
off-diagonal-feasible counterexample exist in [3/2, 2)?
2. Full rank-2, 3 collapse in S3 : Prove analytically that pSc (3) = pO
c (3) = 1 across all 3 × 3
Schur–Gram matrices (including Gram ranks 2 and 3).
3. Conjecture 6.3 for ntwin (G) ≥ 8: Resolve Conjecture 6.3 for non-integer p ∈ (m, m + 1) on graphs
with χv (G) < χsv (G) (ntwin (G) ≥ 8).

A

Explicit n = 7 Edge Sets and Algebraic Primal–Dual Certificates

To make Theorem 5.1(b) completely self-contained and verifiable directly from the text, we record
the exact vertex-labeled edge sets (V = {0, 1, . . . , 6}) and closed-form primal–dual certificates for all
three non-circulant irreducible families (the circulants C7 and C7 are given in full in Section 5).
1. Chain G878 ⊂ G998 ⊂ G1104 over Q(u), 4u3 + 7u2 − 4u − 8 = 0 (u ∈ (1.04378, 1.04379)).
sets:

Edge

E(G878 ) = {01, 02, 03, 04, 12, 16, 26, 34, 35, 45, 56},
E(G998 ) = E(G878 ) ∪ {14},

E(G1104 ) = E(G878 ) ∪ {14, 23}.

∗ = 1 on E(G
∗
∗
The dual matrix YG∗1104 has Yii∗ = 1, Yab
1104 ), and non-edge values Y05 = Y06 = x1 ,
∗
∗
∗
∗
∗
∗
2
Y15 = Y25 = Y36 = Y46 = z1 , Y13 = Y24 = 2y1 − 1, where in the basis {1, u, u } of Q(u):

t1 = 14 − 2u − 8u2 ,

x1 = 8 − 25 u − 6u2 ,

y1 = 4 − u − 3u2 ,

z1 = u − 1.

Its t1 -eigenspace is spanned by
v1 = (2(2 − u2 ), 1, 1, 1, 1, 0, 0)⊤ ,

v2 = (−u, 0, 0, 0, 0, 1, 1)⊤ ,

v3 = (0, t1 , t1 , −t1 , −t1 , −2(2 − u), 2(2 − u))⊤ ,
and its remaining four eigenvalues are 5 + 2y1 − 2t1 , 2 − 2y1 − t1 , and ±(2 − 2y1 ) (eigenvectors
∗
(0, 1, −1, ∓1, ±1, 0, 0)⊤ ). The primal BG
= w11 v1 v1⊤ + w12 (v1 v2⊤ + v2 v1⊤ ) + w22 v2 v2⊤ + w33 v3 v3⊤ ∈
878
DNN7 has exact weights
1764 − 117u − 524u2
,
13904
−131 + 155u + 100u2
w22 =
,
1738

2616 − 475u − 1652u2
,
6952
18676 + 14155u + 15860u2
w33 =
,
6729536

w11 =

w12 =

16


2 > 0, w
∗
∗
satisfying w11 > 0, w11 w22 −w12
33 > 0, (BG878 )ab > 0 on E(G878 ) and diagonal, (BG878 )ab = 0
∗
∗
on all non-edges of G878 , tr(BG878 ) = 1, and ⟨J, BG878 ⟩ = t1 .

2. Graph G1005 over Q(t2 ), t32 − 12t2 + 8 = 0 (t2 = 4 cos 2π
9 ∈ (3.06417, 3.06418)).

Edge set:

E(G1005 ) = {03, 04, 06, 13, 15, 16, 24, 25, 26, 34, 35, 45}.
1 2
∗ = 1 on E(G
The dual matrix YG∗1005 has Yii∗ = 1, Yab
1005 ), and non-edge values a2 = 5 − 2 t2 on
{01, 02, 12}, b2 = 3 − 12 t22 on {05, 14, 23}, and c2 = 16 (2 + 2t2 − t22 ) on {36, 46, 56}. Its 4-dimensional
t2 -eigenspace is spanned by

u0 = (t2 − 1, t2 − 1, t2 − 1, 0, 0, 0, 3)⊤ ,

u1 = (t2 , −t2 , 0, 0, 1 − b2 , b2 − 1, 0)⊤ ,

u2 = (t2 , t2 , −2t2 , 2 − 2b2 , b2 − 1, b2 − 1, 0)⊤ ,

u3 = (0, 0, 0, 1, 1, 1, −a2 )⊤ ,

with remaining three eigenvalues 5 + 2a2 − 2t2 (mult. 1) and 1 − a2 − t2 (mult. 2). The primal
∗
⊤
⊤
⊤
⊤
⊤
BG
= p00 u0 u⊤
0 + p03 (u0 u3 + u3 u0 ) + p33 u3 u3 + q2 (3u1 u1 + u2 u2 ) ∈ DNN7 has exact weights
1005
p00 =

−124 + 8t2 + 11t22
,
648

p03 =

−32 + 2t2 + 3t22
,
108

p33 =

−8 + 2t2 + t22
,
36

q2 =

−32 + 2t2 + 3t22
,
1728

∗
∗
satisfying p00 > 0, p00 p33 − p203 > 0, q2 > 0, tr(BG
) = 1, and ⟨J, BG
⟩ = t2 .
1005
1005

√
√
3. Chain G1002 ⊂ G1101 → W5 over Q( 5) (t3 = 1 + 5).

Edge sets:

E(G1002 ) = {01, 03, 04, 13, 14, 23, 24, 25, 26, 36, 45, 56},
E(G1101 ) = {04, 05, 06, 12, 13, 16, 23, 25, 26, 34, 35, 45, 46}.
The bijection π = (0, 4, 2, 5, 6, 1, 3) embeds E(G1002 ) ⊂ E(G1101 ), and φ = (1, 3, 0, 4, 0, 5, 2) defines
∗ (+1 on diagonal and
a graph homomorphism G1101 → W5 (0 = hub, 1–5 = C5 ). The dual YW
5
√ 3
√ 3
∗
E(W5 ), −1 on non-edges) has spectrum {(1 + 5) , (1 − 5) }. The rank-3 primal BG
∈ DNN7
1002
has exact closed-form entries
 √
5− 5

ab ∈ {01, 25, 26},

20√

( √


6 5−10
5−2 5
i = 2,
ab ∈ {23, 24},
∗
∗
20
(BG
) = 5−√
(BG
) = 3√10
1002 ii
1002 ab
5
5−5

i ̸= 2,
ab ∈ {03, 04, 13, 14, 36, 45, 56},

20
20


0
otherwise,
√
∗
∗
∗
giving immediately tr(BG
) = 1, ⟨J, BG
⟩ = 1 + 5, and BG
∈ DNN7 (rank-3 Gram
1002
1002
1002
factorization certified by Sylvester’s criterion in verify schur householder p energy.py).

References
[1] A. E. Brouwer, A. M. Cohen, and A. Neumaier, Distance-Regular Graphs, Springer, Berlin,
1989.
[2] G. Coutinho and T. J. Spier, Sums of squares of eigenvalues and the vector chromatic number,
arXiv:2308.04475, 2023.
[3] G. Coutinho, T. J. Spier, and S. Zhang, Conic programming to understand sums of squares of
eigenvalues of graphs, Linear Algebra Appl. 690 (2024), 1–18.
[4] C. Elphick, A. Jayarajan, and M. R. Kannan, p-energy lower bounds for vector chromatic
numbers, arXiv:2611.41700v1, November 2026.

17


[5] C. Elphick, Q. Tang, and S. Zhang, Spectral lower bounds on the quantum chromatic number
of a graph, J. Combin. Theory Ser. A 205 (2024), 105875.
[6] L. Eriksson, Sharp p-energy lower bounds for vector chromatic numbers: Universal SRG
Krein 3/2 theorem, exact finite-dimension barriers (pc (3) = 3/2, pc (∞) = 2), regular line-graph closure, and exact all-θ Kantorovich–Specht interpolation, AIRR.SCIENCE
ARR-2026-0B4GB0TJ28908RN5 v1, December 2026.
[7] L. Galli and A. N. Letchford, On the Lovász theta function and some variants, Discrete Optim.
25 (2017), 159–174.
[8] D. Guillot, A. Khare, and B. Rajaratnam, Complete characterization of Hadamard powers
preserving Loewner positivity, monotonicity, and convexity, J. Math. Anal. Appl. 425 (2015),
489–507.
[9] D. Karger, R. Motwani, and M. Sudan, Approximate graph coloring by semidefinite programming,
J. ACM 45 (1998), 246–265.
[10] A. Schrijver, A comparison of the Delsarte and Lovász bounds, IEEE Trans. Inform. Theory 25
(1979), 425–429.
[11] F. Topsøe, Bounds for entropy and divergence for distributions over a two-element set, J. Inequal.
Pure Appl. Math. 2 (2001), Article 25.

18
