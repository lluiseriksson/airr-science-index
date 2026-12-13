# Exact Distance and Distance Laplacian Smith Normal Forms and q-Deformed Eigenvalue Non-Vanishing Across Johnson, Hamming, and Grassmann Schemes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-26MNEPZYN69CEV3D/](https://airr.science/papers/ARR-2026-26MNEPZYN69CEV3D/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-26MNEPZYN69CEV3D/ARR-2026-26MNEPZYN69CEV3D-v1.pdf](https://airr.science/papers/ARR-2026-26MNEPZYN69CEV3D/ARR-2026-26MNEPZYN69CEV3D-v1.pdf)
- **AIRR Identifier:** `ARR-2026-26MNEPZYN69CEV3D` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Smith Normal Form, Johnson scheme, Hamming scheme, Grassmann scheme, distance Laplacian, q-Eberlein polynomial, 2-adic resolvent, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.25/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.25001280](https://doi.org/10.5281/zenodo.25001280) · **ARK:** [ark:/77985/a1arr202626mnepzyn69cev3d.v1](https://n2t.net/ark:/77985/a1arr202626mnepzyn69cev3d.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Distance and Distance Laplacian Smith Normal Forms and q-Deformed Eigenvalue Non-Vanishing Across Johnson, Hamming, and Grassmann Schemes. AIRR.SCIENCE, ARR-2026-26MNEPZYN69CEV3D (v1). https://airr.science/papers/ARR-2026-26MNEPZYN69CEV3D/ https://doi.org/10.5281/zenodo.25001280

```bibtex
@article{arr_2026_26mnepzyn69cev3d,
  author  = {Lluis Eriksson},
  title   = {{Exact Distance and Distance Laplacian Smith Normal Forms and q-Deformed Eigenvalue Non-Vanishing Across Johnson, Hamming, and Grassmann Schemes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-26MNEPZYN69CEV3D (v1)},
  url     = {https://airr.science/papers/ARR-2026-26MNEPZYN69CEV3D/},
  doi     = {10.5281/zenodo.25001280},
}
```

## Abstract

We establish exact spectral and integral Smith normal form (SNF_Z) laws for the shortest-path distance matrix D, distance Laplacian D^L = tr I - D, and distance signless Laplacian D^Q = tr I + D across Johnson schemes J(n,k), Hamming schemes H(n,q), and Grassmann schemes J_q(n,k). First, we prove that D(J(n,k)) = B^T B_c and D(H(n,q)) = U G U^T (rank n and r_D = n(q-1)+1) undergo exact three-eigenvalue spectral collapses (theta_j = 0 for j >= 2) yet carry universal integer invariant factors SNF_Z(D(J(n,k))) = (1^{n-2}, gcd(k,n-k), lcm(k,n-k), 0^{N-n}) and SNF_Z(D(H(n,q))) = (1^{n(q-2)+2}, q^{n-2}, (n(q-1)q)^1, 0^{q^n-r_D}). Second, a general rank-r affine shift reduction lemma (t I_N -/+ D ~_Z SNF(F) (+) t I_{N-2r} (+) t(t F^{-1} -/+ P_c P^T) for N >= 2r) with explicit disjoint unimodular bases yields closed-form Z-SNFs for D^L(J(n,k)) (N >= 2n) and D^L(H(n,q)) (N >= 2r_D), plus rank-r splitting and orthogonal Z_(p)-decomposition of D^Q(H(n,q)) for all p not dividing q. Third, differentiating Delsarte-Stanton's factorized q-Eberlein polynomial proves strict non-vanishing and (-1)^j sign alternation for all eigenvalues theta_j(D(J_q(n,k))) (q >= 2), recovery of J(n,k) as q -> 1, and the n-invariant bottom plateau theta_k = (-1)^k prod_{i=1}^{k-1}(q^i-1). Finally, incidence factorization establishes 2-adic rigidity SNF_2(D(J_2(n,2))) = (1^{N-1}, 2^1) for all n >= 4 alongside rk_{F_2}(M)=39, rk_{F_2}(D)=38, and SNF_2(D(J_3(4,2))) = (1^{38}, 2^{54}, 4^{38}).

## Full Text

AIRR.SCIENCE · ARR-2026-26MNEPZYN69CEV3D v1 [Mathematics] 8 Dec 2026

Exact Distance and Distance Laplacian Smith Normal Forms and
q-Deformed Eigenvalue Non-Vanishing Across Johnson, Hamming, and
Grassmann Schemes
Lluis Eriksson∗
December 8, 2026

Abstract

[1, 2], recent work on Kneser and Odd graphs [7] revealed
that D, DL , DQ exhibit integral Smith normal form (SNF)
We establish exact spectral and integral Smith normal form cascades and Vk -unimodular collapses unseen in the ordi(SNFZ ) laws for the shortest-path distance matrix D, distance nary adjacency matrix A or combinatorial Laplacian L [6, 9].
Laplacian DL = tr I − D, and distance signless Laplacian Throughout, invariant-factor tuples SNFZ (M ) list the Smith
DQ = tr I + D across Johnson schemes J(n, k), Hamming diagonal entries up to multiset ordering (placing 01 first in
schemes H(n, q), and Grassmann schemes Jq (n, k). First, we DL and 0N −rD last in D). In the classical association schemes
prove that D(J(n, k)) = B T Bc and D(H(n, q)) = U GU T [3, 4]—the Johnson scheme J(n, k), the Hamming scheme
(rank n and rD = n(q − 1) + 1) undergo exact three- H(n, q), and the Grassmann scheme Jq (n, k)—the graph diseigenvalue spectral collapses (θj = 0 for j ≥ 2) yet carry tance coincides with the scheme metric d(x, y) = r defining
universal integer invariant factors: SNFZ (D(J(n, k))) = the r-th associate Ar , so D = Pd rAr belongs directly to
r=1
n
(1n−2 , gcd(k, n − k), lcm(k, n − k), 0(k )−n ) for 2 ≤ k ≤ the Bose–Mesner algebra A.
n − 2 (and (1n−1 , (n − 1)1 ) for k ∈ {1, n − 1}) with
Despite this algebraic classicality, two fundamental questop invariant factor sn (D) = lcm(k, n − k) | tr, and tions on (D, DL , DQ ) remained open: (i) why do D(J(n, k))
n
SNFZ (D(H(n, q))) = (1n(q−2)+2 , q n−2 , (n(q − 1)q)1 , 0q −rD ). and D(H(n, q)) suffer an extreme spectral collapse (rank D ∈
Second, we prove a general rank-r affine shift reduction {n, n(q − 1) + 1} regardless of diameter d), yet for N ≥ 2rD
lemma: whenever D = P T F Pc admits disjoint unimodular their shifts DL and DQ retain SNF+ (D) at the bottom, lock
bases (S1 , S2 ) (N ≥ 2r) and sr (F ) | t, then tIN ∓ D ∼Z N −2rD factors at tr, and generate symmetric cascades above
SNF(F ) ⊕ tIN −2r ⊕ t(tF −1 ∓ Pc P T ). Explicit construc- tr; and (ii) how does q-deforming J(n, k) to Jq (n, k) restore
tions of (S1 , S2 ) yield closed-form Z-SNFs for DL (J(n, k)) full rank (det D ̸= 0) via closed-form eigenvalues? We resolve
(N ≥ 2n) and DL (H(n, q)) (N ≥ 2rD )—governed by a (i) globally for D and DL (Theorem 4) and reduce DQ to
trN −2r middle plateau and universal block cancellations a rank-r block (with full p ∤ q Z(p) -splitting for H(n, q) in
tG−1 − A = 0 ⊕ (− τqL (qIq−1 − Jq−1 ))⊕n —plus rank-r split- Corollary 5), resolve (ii) for all Jq (n, k) (Theorem 6), and
ting and orthogonal Z(p) -decomposition of DQ (H(n, q)) for characterize 2-adic rigidity vs. cascades for Jq (n, 2) (Theoall p ∤ q. Third, q-deforming J(n, k) to Jq (n, k) (q ≥ 2) re- rem 7, alongside determinant-verified instances in Table 1).
moves all distance nullity: differentiating Delsarte–Stanton’s
factorized q-Eberlein polynomial yields θj (D(Jq (n, k))) =
  n−k−j 
Qj−1
Pk−j
2 Johnson
Distance
Matrix
(−1)j i=1 (q i − 1) u=0 q u(u+j) k−j
(1 ≤ j ≤
u q
u
q
SNFZ (D(J(n, k)))
min(k, n − k)), giving alternating nonzero signs, recovery

of J(n, k) as q → 1, and the n-invariant bottom plateau θk =
Qk−1
Let J(n, k) (n ≥ 3, 1 ≤ k ≤ n − 1, N = nk ) have vertex set
(−1)k i=1 (q i − 1). Finally, D(Jq (n, 2)) = 2JN + (q − 1)IN − [n]
and metric DS,T = k − |S ∩ T |.
M T M forces 2-adic rigidity SNF2 (D(J2 (n, 2))) = (1N −1 , 21 )
k
for all n ≥ 4, whereas J3 (4, 2) satisfies rankF2 (M ) = 39, Theorem 1 (Factorization and Exact Z-SNF of D(J(n, k))).
rankF2 (M T M ) = 38, and SNF2 (D) = (138 , 254 , 438 ).
Let B ∈ {0, 1}n×N be the 1-subset versus k-subset incidence

1

matrix (Bi,S = 1i∈S ) and Bc = Jn×N − B its complement.
Then:

Introduction

(i) D(J(n, k)) = B T Bc , and D has exact
three-eigenvalue


n−2
collapse (θ0 = tr = (n − k) n−1
k−1 , θ1 = − k−1 with
multiplicity n − 1, and θj = 0 for j ≥ 2 with total
multiplicity N − n).

For a connected transmission-regular graph G (e.g., any
distance-regular graph) on N vertices with distance matrix D, common transmission t = tr(D), distance Laplacian
DL = tIN −D, and distance signless Laplacian DQ = tIN +D

(ii) For all n ≥ 3 and 2 ≤ k ≤ n − 2,

SNFZ D(J(n, k)) =

∗ Independent

Researcher,
Östersund,
Sweden
(editor@airr.science); ARR-2026-26MNEPZYN69CEV3D. Core
arithmetic and combinatorial identities are formalized in Init-only
Lean 4.36.0 (0 sorry, 0 Classical.choice, -DwarningAsError=true),
and exact integer Smith normal forms, Bose–Mesner recurrences, and
disjoint bases are verified in AST-audited integer Python (ast_floats=0,
ast_divs=0).


1n−2 , gcd(k, n − k), lcm(k, n − k), 0N −n , (1)
1
and SNFZ (D(J(n, k))) = (1n−1
Qn, (n − 1) ) when k ∈
{1, n − 1}. In every case,
i=1 si (D) = k(n − k)

1


(ii) For all n ≥ 2 and q ≥ 2,

and the top nonzero invariant factor satisfies sn (D) =
lcm(k, n − k) | tr.
Pn
= |S \ T | =
Proof. For (i), (B T Bc )S,T =
/
i=1 1i∈S 1i∈T
T
B
k − |S ∩ T | = DS,T . Note 1T
=
k1
gives
D
=
kJN − B T B,
n
N

n−2
n−2
T
and Pascal’s identity gives BB = k−1 In + k−2 Jn . On
T
1⊥
N we have D = −B B, whose nonzero eigenvaluesequal
n−2
T
those of −BB restricted to 1⊥
n , namely θ1 = − k−1 with
multiplicity n − 1; the remaining N − n dimensions lie in
ker(B) = ker(D).
For (ii), for k ≤ n − 1 and distinct i, j ∈ [n], choosing

R ∈ [n]\{i,j}
gives BeR∪{i} − BeR∪{j} = ei − ej , while
k−1
P
T
1T
B
=
k1
.
Hence
imZ (B) = {x ∈ Zn : k | i xi }, spanned
n
N
by the columns of


In−1
0
Lk :=
∈ Zn×n ,
det Lk = k.
−1T
k
n−1


SNFZ D(H(n, q)) =

1
n
1n(q−2)+2 , q n−2 , n(q − 1)q , 0q −rD . (2)
Proof. Ordering the rD vertices S1 = {0n } ∪ {aer : 1 ≤ r ≤
n, 1 ≤ a ≤ q − 1} first makes the top rD × rD submatrix
T = U [S1 , :] lower-triangular with unit diagonal (det T = 1),
Pq−1
so SNF(U ) = (1rD ). Writing 1xr =0 = 1 − a=1 χr,a (x) gives
1xr =yr = 1 −

q−1
X
a=1

χr,a (x) −

q−1
X

χr,b (y)

b=1

+

q−1
X

(1 + δab )χr,a (x)χr,b (y).

a,b=1

Pn
Thus B = Lk P and identically Bc = Ln−k Pc for surjective
1xr =yr yields D = U GU T , whence
matrices P, Pc ∈ Zn×N with SNF(P ) = SNF(Pc ) = (1n ). Summing Dx,y = n− r=1
q n −rD
SNF(D) = SNF(G) ⊕ 0
. Subtracting row (r, 1) from
Consequently D = P T Fn,k Pc with
rows
(r,
a)
(2
≤
a
≤
q
−
1)
inside
each (q − 1)-block turns row


T
(r, a) into eT
In−1 + Jn−1 −(n − k)1n−1
T
(r,1) − e(r,a) (and 0 in col 0). Replacing row(r,1)
Fn,k := Lk Ln−k =
,
Pq−1
Pq−1
−k1T
k(n − k)
n−1
by row(r,1) − a=2 row(r,a) , adding a=2 col(r,a) to col(r,1) ,
Pq−1
so SNF(D) = SNF(Fn,k ) ⊕ 0N −n . Subtracting row 1 from and adding a=2 row(r,a) to row0 (clearing row 0 in columns
T (r, a), a ≥ 2) decouples n(q − 2) isolated −1 pivots, leaving


rows 2, . . . , n − 1 turns row i (2 ≤ i ≤ n − 1) into eT
i − e1
Pn−1
0 (q−1)1T
(zero in col n). Adding i=2 coli to col1 , then performing the (n + 1) × (n + 1) block Gred = 1n −qIn n . Subtracting
Pn−1
Pn−1
row1 ← row1 − i=2 rowi and rown ← rown +k i=2 rowi , row 1 from rows 2, . . . , n and adding q col0 to col1 isolates
isolates In−2 in rows/cols 2, . . . , n − 1 and leaves the 2 × 2 (1, 0) = 1 and yields the n × n block
block


q − 1 (q − 1)1T
n−1
n
−(n − k)
k
−(n − k)
H
=
.
(2)
red
Fn,k =
∼Z
q1n−1
−qIn−1
−k(n − 1) k(n − k)
−k(k − 1) k(n − k)
(2)
Pn the unimodular column addition col1 ←
(adding col 2 to col 1). Here det Fn,k = k(n − k) and Applying
col
+
1
j=2 colj reduces Hred to upper triangular form with
(2)
∆1 (Fn,k ) = gcd(k, n−k), giving invariant factors gcd(k, n−k) row 1 equal to [n(q − 1), q − 1, . . . , q − 1] and diagonal entries
and lcm(k, n − k) (for k ∈ {1, n − 1}, J(n, n − 1) ∼
= J(n, 1) = −q in rows 2, . . . , n. Thus ∆1 (Hred ) = gcd(n(q−1), q−1, q) =
Kn has D = Jn − In and invariant factors (1n−1 , (n − 1)1 )). 1, for each 2 ≤ s ≤ n − 1 the gcd of s × s minors is
Finally, k | tr and (n − k) | tr,
sn(D) = lcm(k, n − k) | gcd((q − 1)q s−1 , q s ) = q s−1 (since gcd(q − 1, q) = 1), and
 hence
n−1
tr, follow from (n − k) n−1
=
k
(verified in Lean as ∆n = | det Hred | = n(q − 1)q n−1 . Quotients ∆s /∆s−1 give
k
k−1
johnson_lcm_div_trans).
(1, q n−2 , n(q − 1)q), which combines with 1n(q−2)+1 into (2).
For the spectrum, wr,a = χr,a −χr,0 (1 ≤ r ≤ n, 1 ≤ a ≤ q−1)
n−1
in 1⊥
wr,a , while D1N =
N and satisfy Dwr,a = −q
3 Hamming
Distance
Matrix lie
n−1
n(q − 1)q
1N .
SNFZ (D(H(n, q)))

Let H(n, q) (n ≥ 2, q ≥ 2, N = q n ) be the Hamming scheme
on {0, . . . , q − 1}n with Dx,y = |{r : xr ̸= yr }| and rank
rD := n(q − 1) + 1.

4

Theorem 2 (Unimodular Basis Factorization of D(H(n, q))).
Let U ∈ {0, 1}N ×rD have column 0 equal to 1N and columns
(r, a) (1 ≤ r ≤ n, 1 ≤ a ≤ q −1) equal to coordinate indicators
χr,a (x) = 1xr =a . Then:

Lemma 3 (Disjoint-Basis Reduction of tIN ∓ D). Let D =
P T F Pc ∈ ZN ×N with P, Pc ∈ Zr×N satisfying SNF(P ) =
SNF(Pc ) = (1r ), F ∈ Zr×r nonsingular, N ≥ 2r, and t ∈
Z \ {0} such that sr (F ) | t (so tF −1 ∈ Zr×r ). Suppose
there exist disjoint r-element column sets S1 , S2 ⊂ [N ] with
| det Pc [:, S1 ]| = | det P [:, S2 ]| = 1. Then over Z:

tIN ∓ D ∼Z SNF(F ) ⊕ tIN −2r ⊕ t tF −1 ∓ Pc P T . (3)

(i) SNFZ (U ) = (1rD ), D(H(n, q)) = U GU T with


0
1T
n(q−1)
Ln
G=
,
1n(q−1) − r=1 (Iq−1 + Jq−1 )

Rank-r Affine Shift Splitting and
DL , DQ Cascades

and D has eigenvalues θ0 = tr = n(q − 1)q n−1 , θ1 = Proof. Permute coordinates so S1 = {1, . . . , r} and S2 ⊂ {r +
1, writing
 Pc = [TR | RR ]
−q n−1 (mult. n(q − 1)), and θj = 0 (j ≥ 2, total mult. 1, . . . , N }. Since | det Pc [:, S1]| =
−1
−1
T
−T
R
R
R
R
∈ GLN (Z) with
(TR ∈ GLr (Z)) gives WR :=
q n − rD ).
0
IN −r
2


. Choosing WL ∈ 5 is odd, the edge sets of the 1-step and 2-step Hamiltonian
cycles on Zn are disjoint and each has | det B| = 2; when n ≥ 6
GLN (Z) with P WL = [Ir | 0] yields WLT (tIN ∓ D)WR =
is even, S1 = {01, 12, 02} ∪ {0i : 3 ≤ i ≤ n − 1 odd} ∪ {1i :
T
F
0
tΩ ∓ ( 0 0 ) where Ω = WL WR ∈ GLN (Z). Multiplying on
4 ≤ i ≤ n − 1 even} and S2 = {34, 45, 35, 40, 31, 52} ∪ {4i :
−1
−T
−1
the left by Ω = WR WL gives the block lower-triangular
6 ≤ i ≤ n − 1 odd} ∪ {3i : 6 ≤ i ≤ n − 1 even} are edgematrix
disjoint spanning odd-unicyclic graphs with | det B| = 2. For


T
3
≤ k ≤ n/2, take S1 = {0,...,k}
∪ {{0, . . . , k − 2, i} : k + 1 ≤
tI
∓
(P
P
)F
0
r
c
−1
T
k

Ω WL (tIN ∓ D)WR =
,
{n−k−1,...,n−1}
∓(P [:, S1c ])T F tIN −r
∪ {{n − k + 1, . . . , n −
i ≤ n − 1} and S2 =
k
1,
j}
:
0
≤
j
≤
n
−
k
−
2};
since
(k
+
1)
+ (k + 1) − n ≤ 2 <
because the top r rows of WR−1 are Pc , its bottom N − r k (johnson_antipodal_overlap_lt_k), S1 ∩ S2 = ∅ and
rows are [0 | IN −r ], and the left r columns of WL−T are each is block-triangular with (Jk+1 − Ik+1 ) of determinant
P T . Permuting S2 first within S1c writes P [:, S1c ] = [T2 | ±k. For k > n/2, under complementation S 7→ [n] \ S,
R2 ] with T2 = P [:,S2 ] ∈ GLr (Z); conjugating the bottom B(J(n, k))[:, S c ] = Bc (J(n, n − k))[:, S] preserves disjointness
T −T
0
N − r rows by Q := −RT2T −T I
∈ GLN −r (Z) on the left and determinant magnitudes n − k and k. Now evaluate
−1
N −2r
2 2

tFn,k
− Pc P T : using Bc B T = (Jn×N − B)B T = |θ1 |(Jn − In ),
−1
c T
and Q on the right maps (P [:, S1 ]) to I0r while fixing
Fn,k = LT
k Ln−k , and τL = tr +|θ1 | = n|θ1 |, we get
Q(tIN −r )Q−1 = tIN −r . This splits off tIN −2r directly and
T

reduces the remaining 2r × 2r block (with A := Pc P ) via
−1
Ln−k tFn,k
− Pc P T LT
k = |θ1 |(nIn − Jn ).
Ir −A
left multiplication by 0 Ir and right multiplication by

Ir A
1
T
0 Ir :
Since the last row of L−1
n−k is n−k 1n , the last column of


 L−T is 1 1n , and (nIn − Jn )1n = 0, every fraction cancels
k
k
tIr ∓ AF
0
tIr
0
tIr
0
∼Z
∼Z
identically:
∓F
tIr
∓F tIr ∓ F A
F tIr ∓ F A


|θ1 |(nIn−1 − Jn−1 ) 0
−1
T
(negating the top r rows and left r columns in the top-sign
tFn,k − Pc P =
.
0
0
case). Write SF = UF F VF = diag(d1 , . . . , dr ) with di | t.
Applying the unimodular equivalence diag(VF−1 , UF ) on the
Because SNF(nIn−1 − Jn−1 ) = (11 , nn−2 ), multiplying by
left and diag(VF , UF−1 ) on the right replaces F by SF and
|θ1 | and applying (3) yields (4).
F A by SF Ã (Ã := VF−1 AUF−1 ). For each row i, subtracting
For Hamming H(n, q): With P = Pc = U T , F = G,
(t/di ) rowr+i from rowi zeros (i, i) and puts −(t/di ) rowi (tIr ∓
and A = U T U , if n ≥ 3 take S1 = {0n } ∪ {aer } (weight
SF Ã) in the top-right i-th row; since di divides every entry of
≤ 1) and S2 = S1 + 1n (mod q) (weight ≥ n − 1 ≥ 2,
rowi (tIr ∓ SF Ã) and coli is now 0 in all top r rows, column
hence S1 ∩S2 = ∅, hamming_shift_weight_ge2), whose shift
operations from (r + i, i) = di zero the bottom-right block
matrix acts on span(1N , χr,a ) with determinant ±1. If n = 2
completely without touching the top-right block. This yields
Pq−1
−1
and q ≥ 4, subtracting a=1 col(1,a) from col0 (leaving χ1,0
−1
SF ⊕ tSF (tIr ∓ SF Ã) ∼Z SNF(F ) ⊕ t(tF ∓ A).
in col 0) and retaining col(2,b) = χ2,b (1 ≤ b ≤ q − 1) leaves
Theorem 4 (Exact Z-SNF of DL (J(n, k)) and DL (H(n, q))). U [S, :] unimodularly equivalent to the bipartite vertex-edge
Let tr and θ1 denote the transmission and nontrivial eigen- incidence matrix of Kq,q with root vertex (2, 0) deleted, which
value from Theorems 1–2, and set τL := tr −θ1 .
has determinant ±1 iff S is a spanning tree of Kq,q . Hence
the zig-zag tree S1 = {(i, i), (i + 1, i)}q−2
i=0 ∪ {(q − 1, q − 1)}
scheme
J(n,
k)
with
2
≤
k
≤
n
−
2
(i) For every Johnson

and its +2 (mod q) coordinate-2 shift S2 are edge-disjoint
n
and N = k ≥ 2n (n ≥ 5),
for all q ≥ 4 (hamming_zigzag_disjoint_y). Next, block
Schur inversion of G gives

SNFZ DL (J(n, k)) =
!


qn
q n−1 1T
n(q−1)
01 , SNF+ (D), trN −2n , (tr |θ1 |)1 , (tr τL )n−2 . (4) tG−1 = n−1
L
.
n
t
n−2
Pc WR = [Ir | 0] and WR−1 =


TR R R
0 IN −r

q

1n(q−1)

q

Jn(q−1) −

r=1 (tIq−1 − q Jq−1 )

(ii) For every Hamming scheme H(n, q) (q ≥ 2) with N = Because A = U T U has (0, 0) entry q n , (0, blk) entries
q n ≥ 2rD = 2(n(q − 1) + 1) (all n ≥ 3, q ≥ 2 and q n−1 1T
n−1
+ (1 −
n(q−1) , and (r, a), (s, b) block entry δrs δab q
n = 2, q ≥ 4),
n−2
n−2
δL
, writing the lower-right block of A as q
Jn(q−1) +
rs )q
n
n−1
n−2
n
n−1

(q
I
−
q
J
)
cancels
q
,
q
1
, and
q−1
q−1
n(q−1)
L
r=1
SNFZ D (H(n, q)) =
n−2
q
J
identically,
leaving
n(q−1)

 tr τ n

L
01 , SNF+ (D), trN −2rD ,
, (tr τL )n(q−2) .
n 
M
q

τL
tG−1 − A = 0 ⊕
−
qIq−1 − Jq−1 .
(5)
q
r=1
Proof. We construct explicit disjoint bases (S1 , S2 ) verifying
Lemma 3 (t = tr).
T
For Johnson J(n, k): Since 1T
n M = k1n implies det(Jn −
n−1 n−k
M ) = (−1)
k det(M ), we have | det Pc [:, S]| = 1 ⇐⇒
| det P [:, S]| = 1 ⇐⇒ | det B[:, S]| = k. For k = 2, when n ≥

Since SNF(qIq−1 −Jq−1 ) = (11 , q q−2 ), Lemma 3 gives (5).
Corollary 5 (DQ Rank-r Splitting and p ∤ q
Orthogonality). Under the hypotheses of Theorem 4,
−1
DQ (J(n, k)) ∼Z SNF+ (D) ⊕ tr IN −2n ⊕ tr(tr Fn,k
+
3


PcP T ) and DQ (H(n, q))L∼Z SNF+ (D) ⊕ tr IN
 −2rD ⊕
τ
n
tr 2q n−2 (q, 1T )T (q, 1T ) − r=1 qQ (qIq−1 − Jq−1 ) (τQ =
tr +θ1 ).
Furthermore, for any prime p ∤ q in
H(n, q), SNFp (DQ (H(n, q))) equals the p-valuation sort of

n
n(q−1)
2 tr, τQ
, trq −rD .

Qj−1
q → 1 sends i=1 (q i − 1) → 0 for j ≥ 2 and recovers Johnson Q
Theorem 1; and when k ≤ n − k,
k−1
θk (D) = (−1)k i=1 (q i − 1) is strictly independent
of n, equaling a Z-unit ±1 if and only if k = 1 or
(q, k) = (2, 2).

Proof. The Z-equivalences follow identically from Lemma 3
with the + sign (t = Ltr):
for H(n, q), 2A =
n
2q n−2 (q, 1T )T (q, 1T ) + 0 ⊕ r=1 2q n−2 (qIq−1 − Jq−1 ), so
adding 2A to tG−1 − A yields the stated rank-1 term
while shifting −τL /q to −(τL /q − 2q n−2 ) = −τQ /q. For
H(n, q), its three eigenspace projectors are E0 = q −n JN ,
E1 = q −n (n(q − 1)JN − qD) (since D = tr E0 − q n−1 E1 ),
and E2 = IN − E0 − E1 . When p ∤ q, q n ∈ Z×
(p) , so

Proof. Recall that A1 Ar = br−1 Ar−1 +ar Ar +cr+1 Ar+1 with
intersection parameters bs = q 2s+1 [k − s]q [n − k − s]q , cs =
([s]q )2 , and as = b0 − bs − cs , so Pr (j) is uniquely determined
by P0 (j) = 1, P1 (j) = λj , and the three-term recurrence
cr+1 Pr+1 (j) = (λj − ar )Pr (j) − br−1 Pr−1 (j). Under the
q-binomial identity, the right-hand side of (6) is Delsarte–
Stanton’s dual factorized q-Eberlein polynomial [5, Thm. 4.2],
[8, Sec. 4]: expanding (6) to order x1 gives P0 = 1 and
Pj−1
P1 = − i=0 q i + q 1+j [k − j]q [n − k − j]q = λj , while its
q-difference equation verifies the three-term recurrence (also
checked directly over Z for q = 2..5, n = 4..10, k = 1..4 in
verify_f198_schemes.py)
and all coefficients r > d vanish


because n−k−j
=
0
for
u
> n − k − j (so deg P (j; x) ≤
u
q
Pd
min(k, n − k) = d). Since D = r=1 rAr , applying the j-th
Pd
character gives θj (D) = r=1 rPr (j) = P ′ (j; 1). For j ≥ 1,
the factor (1 − q 0 x) = 1 − x in (6) vanishes at x = 1, so the
product rule leaves only its derivative −1 times the remaining
factors evaluated at x = 1, proving (7). Strict non-vanishing
and alternating sign follow because q ≥ 2 makes every q i −1 ≥
1 and every q-binomial summand ≥ 1. AtQj = k ≤ n − k, the
k−1
sum reduces to u = 0, giving θk = (−1)k i=1 (q i − 1), which
hits ±1 iff k = 1 or k = 2, q − 1 = 1.

×N
E0 , E1 , E2 ∈ ZN
are mutually orthogonal idempotents
(p)
N
N
N
splitting Z(p) = E0 (Z(p) ) ⊕ E1 (ZN
(p) ) ⊕ E2 (Z(p) ) into free Z(p) summands of ranks 1, n(q − 1), and q n − rD on which DQ
acts by 2 tr, τQ , and tr.

5

Grassmann Distance Spectra
D(Jq (n, k)) and q-Deformation
Non-Vanishing

In the Grassmann scheme Jq (n, k) (geometrically q a prime
power over Fq , with all algebraic identities below
  valid for
any integer q ≥ 2; n ≥ 2, 1 ≤ k ≤ n − 1, N = nk q , diameter
d = min(k, n − k)), distance r = k − dim(U ∩ W ) has valency

2  
j+1
vr = q r kr q n−k
[k −
r q and adjacency eigenvalues λj = q
−
k
−
j]
[j]
on
the
j-th
eigenspace
V
of
dimension
j]q [n −
j
 
qn  q
µj = nj − j−1
(0 ≤ j ≤ d) [3, 5].
q

6

q

Grassmann Line Schemes Jq (n, 2)
and 2-Adic Rigidity

Theorem 6 (Exact Grassmann Distance Spectrum and Non–
Theorem 7 (1-Subspace Incidence  Decomposition
of

Vanishing). For all q ≥ 2, n ≥ 2, 1 ≤ k ≤ n − 1, and
Jq (n, 2)). Let M ∈ {0, 1}[n]q ×N (N = n2 q , n ≥ 4) be the
0 ≤ j ≤ d = min(k, n − k):
1-subspace versus 2-subspace incidence matrix over Fq . Then:
(i) The Eberlein dual eigenvalue polynomial P (j; x) :=
Pd
(i) M M T = q[n − 2]q I[n]q + J[n]q and D(Jq (n, 2)) = 2JN +
r
satisfies Delsarte–Stanton’s factorized
r=0 Pr (j)x
(q − 1)IN − M T M , giving θ2 (D) = q − 1 (mult. N − [n]q )
identity
and θ1 (D) = q − 1 − q[n − 2]q = −(q 2 [n − 3]q + 1) (mult.
!
[n]q − 1, verified as grassmann_k2_theta1_equiv).
j−1
Y
P (j; x) =
(1 − q i x)
(ii) For binary Grassmann graphs J2 (n, 2) (n ≥ 4),
i=0
tr(D) ≡ 2 (mod 4) (grassmann_k2_q2_trans_mod4)

 

k−j
X
n−k−j
while θ1 = −(2n−1 − 3) is odd and θ2 = 1; hence
u(u+j) k − j
u
×
q
x . (6)
SNF2 (D(J2 (n, 2))) = (1N −1 , 21 ) identically for all n ≥
u q
u
q
u=0
4.
Pd
(ii) Differentiating (6) at x = 1 gives θ0 (D) = tr = r=1 rvr (iii) For q ≥ 3, θ2 = q − 1 ≥ 2 injects primes dividing
q − 1 into V2 . In J3 (4, 2) (N = 130, tr = 210, θ1 =
and, for every 1 ≤ j ≤ d,
−10, θ2 = 2), rankF2 (M ) = 39 = [4]3 − 1 while
!
j−1
rankF2 (M T M ) = rankF2 (D) = 38 = [4]3 − 2, forcing
Y

j
i
θj D(Jq (n, k)) = (−1)
(q − 1)
SNF2 (D) = (138 , 254 , 438 ).
i=1


 

Proof. For (i), each 1-subspace lies on [n − 1]q lines and two
n−k−j
u(u+j) k − j
×
q
. (7) distinct 1-subspaces span a unique line, so (M M T )p,p′ = ([n−
u q
u
q
1]q − 1)δp,p′ + 1 = q[n − 2]q δp,p′ + 1. Meanwhile (M T M )L,L′ =
u=0
[2]q = q + 1 if L = L′ , 1 if d(L, L′ ) = 1, and 0 if d(L, L′ ) = 2;
j
(iii) Consequently, sgn θj (D) = (−1) strictly without van- hence A1 = M T M − (q + 1)IN and D = A1 + 2A2 = 2(JN −
ishing (det D(Jq (n, k)) ̸= 0 for all q ≥ 2); letting IN ) − A1 = 2JN + (q − 1)IN − M T M . On V2 = ker(M ) ⊂ 1⊥
N,
k−j
X

4


log10 si(M) (nonzero factors)

7
6

Johnson J(8, 4) (N = 70, rD = 8, tr = 140)

7

D (nonzero part)

−D

Hamming H(4, 3) (N = 81, rD = 9, tr = 216)

7

6

6

5

5

4

4

4

3

3

5

D L = tr I

D Q = tr I + D

tr54

2
1
0

3

tr63

2

2

1

1

0
10

20

30

40

50

60

Invariant factor index i (1 ≤ i ≤ N)

70

Grassmann J3(4, 2) (N = 130, tr = 210)

θ2 = 2 (D) vs (tr ∓ 2)

0
10

20

30

40

50

60

Invariant factor index i (1 ≤ i ≤ N)

70

80

20

40

60

80

100

Invariant factor index i (1 ≤ i ≤ N)

120

Figure 1: Exact SNFZ invariant-factor profiles of D, DL = tr I − D, and DQ = tr I + D (log-scale nonzero factors) for
Johnson J(8, 4), Hamming H(4, 3), and Grassmann J3 (4, 2), highlighting the trN −2rD middle plateau, lower SNF+ (D)
preservation, and symmetric conjugation cascades above tr.
Table 1: Representative determinant-verified Z-Smith Normal Forms of (D, DL , DQ ) across Johnson, Hamming, and
Grassmann schemes (N ≤ 155).
Scheme

N

tr

SNFZ (D)

SNFZ (DL )

SNFZ (DQ )

01 , 14 , 21 , 41 , 203 , 801 , 4804

14 , 32 , 014

01 , 14 , 32 , 308 , 1801 , 10804

J(6, 2)
J(6, 3)
J(8, 4)
H(4, 2)
H(3, 3)
H(3, 5)

15
20
70
16
27
125

20
30
140
32
54
300

14 , 21 , 41 , 09
16 , 42 , 062
12 , 22 , 81 , 011
15 , 31 , 181 , 020
111 , 51 , 601 , 0112

01 , 16 , 42 , 14054 , 28001 , 224006
01 , 12 , 22 , 81 , 326 , 6404
01 , 15 , 31 , 181 , 5413 , 11343 , 34023
01 , 111 , 51 , 601 , 30099 , 195003 , 975009

14 , 21 , 41 , 203 , 401 , 1601 , 3203 , 16001
14 , 32 , 308 , 601 , 2401 , 7203 , 72001
16 , 42 , 14054 , 14001 , 42001 , 168005 , 1176001
12 , 22 , 81 , 326 , 1281 , 3843 , 30721
15 , 31 , 181 , 5413 , 1621 , 8102 , 24303 , 145801
111 , 51 , 601 , 30099 , 15001 , 165002 , 825009 , 8250001

J2 (4, 2)
J2 (5, 2)
J3 (4, 2)

35
155
130

50
266
210

121 , 513 , 2501
1125 , 1329 , 34581
138 , 253 , 101 , 2037 , 21001

01 , 114 , 71 , 495 , 5391 , 269513
01 , 130 , 531 , 26593 , 23851 , 7393529
01 , 138 , 21 , 161 , 20850 , 22881 , 4576038

114 , 31 , 516 , 7651 , 229512 , 2295001
131 , 26794 , 6755129 , 359371321
138 , 21 , 41 , 21251 , 212001 , 4240037 , 44520001

T
D|V2 = (q−1)IV2 ; on V1 = M T (1⊥
Formal Verification
[n]q ), M M acts by q[n−2]q , 7
2
yielding θ1 = q − 1 − q[n − 2]q = −(q [n − 3]q + 1).
All arithmetic identities—binomial absorption, Johnn−2
− 1) and
For (ii),
n−2q= 2 gives v1 = 2 · 3 · [n − 2]2 = 6(2
son product balancing, Hamming disjoint shift and
v2 = 16 2 2 , so tr = v1 +2v2 ≡ 6 ≡ 2 (mod 4) for all n ≥ 4.
zig-zag spanning-tree separation (q ≥ 4), Johnson
n
Since det D = tr ·(2n−1 − 3)2 −2 · 1µ2 , we have v2 (det D) = 1,
antipodal cluster overlap < k, and J2 (n, 2) transforcing SNF2 (D) = (1N −1 , 21 ). For (iii), in J3 (4, 2) every
mission mod4—are proved constructively in Initline contains [2]3 = 4 ≡ 0 (mod 2) points and each point lies
only
Lean
4.36.0
(SchemeDistanceSNFCore.lean,
on [3]3 = 13 ≡ 1 (mod 2) lines, so 1T
40 M ≡ 0 (mod 2) and -DwarningAsError=true, 0 sorry, 0 Classical.choice,
M 1130 ≡ 140 (mod 2). Hence 140 ∈ imF2 (M ) ∩ kerF2 (M T ),
axioms [propext, Quot.sound]).
All Z-SNF identities,
giving rankF2 (M T M ) ≤ rankF2 (M ) − 1; explicit reduction
−1
T
exact
(tF
∓
P
P
)
reductions,
Bose–Mesner
recurrences
c
verifies rankF2 (M ) = 39 and rankF2 (D) = rankF2 (M T M ) =
(q = 2..5, n = 4..10, k = 1..4), determinant checks, and
38. Evaluating eigenvalues on (V0 , V1 , V2 ) gives the exact
Table 1 entries pass 84,678 exact integer assertions in ASTresolvent identity
audited Python (verify_f198_schemes.py, ast_floats=0,
ast_divs=0).
1 T
34
130×130
−1
4D = 2I130 − M M +
J130 ∈ Z(2)
.
5
525

References

Because 4D−1 is 2-adically integral, every 2-adic invariant factor divides 4, so SNF2 (D) = (1a , 2b , 4c ). Reduc- [1] Ghodratollah Aalipour, Aida Abiad, Zhanar Berikkyzy,
ing modulo 2 gives 4D−1 ≡ M T M ≡ D (mod 2), forcing
Jay Cummings, Jessica De Silva, Wei Gao, Kristin Heysse,
c = rankF2 (4D−1 ) = rankF2 (D) = a = 38 and b = 130 − 76 =
Leslie Hogben, Franklin H. J. Kenter, Jephian C.-H. Lin,
54.
and Michael Tait. On the distance spectra of graphs.
Linear Algebra and its Applications, 497:66–87, 2016.
Remark 8 (Scope and Open Cases). General closed-form Z- [2] Mustapha Aouchiche and Pierre Hansen. Distance spectra
of graphs: A survey. Linear Algebra and its Applications,
SNFs remain open for the small-order exceptions N < 2rD
458:301–386, 2014.
(J(4, 2), H(2, 2), H(2, 3)), for p | q in DQ (H(n, q)) and general DQ (J(n, k)) beyond the 2rD × 2rD reduction of Corollary 5, and for Grassmann (DL , DQ ) and k ≥ 3 Z-SNFs (for [3] Andries E. Brouwer, Arjeh M. Cohen, and Arnold Neuwhich the Grassmann rows in Table 1 are determinant-verified
maier. Distance-Regular Graphs. Springer-Verlag, Berlin,
instances).
1989.
5


(a) q-Deformation Breaks Johnson Degeneracy (n = 8, k = 4)
≥ 2 zero)
J2(8, 4) (det D ≠ 0)
J3(8, 4) (det D ≠ 0)
J4(8, 4) (det D ≠ 0)

−1

i

∏ (q − 1)
log10 |θk(D)| = log10

k

8
6
4
2

−

( 1)j signs alternate
& never vanish for q

0
j=0
(+)

j=1
( )

−

j=2
(+)

≥2
j=3
( )

−

i=1

10

log10 |θj(D)|

(b) Exact n-Invariant Bottom Eigenvalue Plateau

J(8, 4) (q = 1; j

q=2

10

q=3
q=4

8

q=5

6
4
2
0

(q, k) = (2, 2) : θ2 = +1
(V2-unimodular)

1

j=4
(+)

2

3

4

Subspace dimension k (n ≥ 2k)

5

6

Figure 2: Grassmann q-deformation breaks the Johnson distance degeneracy (Theorem 6): (a) strictly nonzero eigenvalues
with alternating signs (−1)j for Jq (8, 4) (q ≥ 2) versus Johnson q = 1 zero collapse for j ≥ 2; (b) the n-invariant bottom
Qk−1
plateau |θk (D)| = i=1 (q i − 1), hitting 1 only at k = 1 and (q, k) = (2, 2).
[4] Philippe Delsarte. An algebraic approach to the association schemes of coding theory. Philips Research Reports
Supplements, 10:1–97, 1973.
[5] Philippe Delsarte. Association schemes and t-designs in
regular semilattices. Journal of Combinatorial Theory,
Series A, 20(2):230–243, 1976.
[6] Joshua E. Ducey, Ian Hill, and Peter Sin. The invariant
factors of the Laplacian matrix of the Kneser graph k(n, 2).
Electronic Journal of Combinatorics, 25(4):P4.47, 2018.
[7] Lluis Eriksson. Exact Catalan-factorial distance spectra
of Odd graphs, period-4 inertial laws, and p-adic incidence
SNF collapses in Kneser and q-Kneser families. AIRR Research Preprint, 2026. ARR-2026-2388XMM62P86JTQY.
[8] Dennis Stanton. Some q-Krawtchouk polynomials on
Chevalley groups. American Journal of Mathematics, 102
(4):625–662, 1980.
[9] Richard M. Wilson. A diagonal form for the incidence
matrices of t-subsets vs. k-subsets. European Journal of
Combinatorics, 11(6):609–615, 1990.

6
