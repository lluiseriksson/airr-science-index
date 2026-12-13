# Universal Integral Smith Normal Forms of Combinatorial Hodge Laplacians on Cubical and Cell Complexes: Pascal-Boolean Triangularization, Exact Hypercube 2-Sylow and Codimension-4 Laws, Arbitrary-Torsion Gram Duality, and Non-Orientable Surfaces

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-42XBQG3FJH87AR56/](https://airr.science/papers/ARR-2026-42XBQG3FJH87AR56/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-42XBQG3FJH87AR56/ARR-2026-42XBQG3FJH87AR56-v2.pdf](https://airr.science/papers/ARR-2026-42XBQG3FJH87AR56/ARR-2026-42XBQG3FJH87AR56-v2.pdf)
- **AIRR Identifier:** `ARR-2026-42XBQG3FJH87AR56` (`v2`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** combinatorial Hodge Laplacian, Smith normal form, cubical complexes, hypercube 2-Sylow group, Pascal-Boolean triangularization, Walsh-Hadamard diagonalization, homological torsion, non-orientable pseudomanifolds, Klein bottle, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.43/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202642xbqg3fjh87ar56.v2](https://n2t.net/ark:/77985/a1arr202642xbqg3fjh87ar56.v2)

## How to Cite

> Lluis Eriksson (2026). Universal Integral Smith Normal Forms of Combinatorial Hodge Laplacians on Cubical and Cell Complexes: Pascal-Boolean Triangularization, Exact Hypercube 2-Sylow and Codimension-4 Laws, Arbitrary-Torsion Gram Duality, and Non-Orientable Surfaces. AIRR.SCIENCE, ARR-2026-42XBQG3FJH87AR56 (v2). https://airr.science/papers/ARR-2026-42XBQG3FJH87AR56/

```bibtex
@article{arr_2026_42xbqg3fjh87ar56,
  author  = {Lluis Eriksson},
  title   = {{Universal Integral Smith Normal Forms of Combinatorial Hodge Laplacians on Cubical and Cell Complexes: Pascal-Boolean Triangularization, Exact Hypercube 2-Sylow and Codimension-4 Laws, Arbitrary-Torsion Gram Duality, and Non-Orientable Surfaces}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-42XBQG3FJH87AR56 (v2)},
  url     = {https://airr.science/papers/ARR-2026-42XBQG3FJH87AR56/},
}
```

## Abstract

We develop a comprehensive, self-contained integral Smith normal form (SNF) theory over Z for the combinatorial Hodge Laplacians L_k(X) = d_k^T d_k + d_{k+1} d_{k+1}^T, up-Laplacians L_k^{up}(X) = d_{k+1} d_{k+1}^T, and down-Laplacians L_k^{down}(X) = d_k^T d_k of finite cubical and cellular chain complexes X. Substantially extending version 1 (which treated torsion-free boundary maps and only the top three hypercube layers r <= 2), we prove five main theorems: (1) Exact Integral Kunneth Splitting and Unimodular Shift Recursion: block-diagonal matrix equality L_k(X x Y) = bigoplus_{p+q=k} (L_p(X) tensor I + I tensor L_q(Y)), hypercube shift law L_k(Q_d) = (L(Q_{d-k}) + 2k I)^{oplus C(d,k)}, and unimodular step L(Q_{r+1}) + cI ~_Z I_{2^r} (+) (L(Q_r)+cI)(L(Q_r)+(c+2)I). (2) Pascal-Boolean Triangularization, Walsh-Hadamard Odd-Prime Law, and Universal Shift-Invariant 2-Sylow Multiplicity Laws: conjugating by the unimodular Pascal tensor P_r = [[1,0],[1,1]]^{tensor r} in SL_{2^r}(Z) triangularizes L(Q_r)+cI into the Boolean-poset matrix T_r(c); Walsh-Hadamard diagonalization gives SNF_p(L(Q_r)+cI) for every odd prime p >= 3 (closing full Z-SNF for every odd shift c); and at p = 2, for every r >= 1 and every even shift 2k (k in Z), the counts of odd (v_2=0) and 2-unit (v_2=1) invariant factors are strictly independent of k, equaling m_0(r,k) = 2^{r-1} by F_2-acyclicity of B_r and m_1(r,k) = 2^{r-2} - 2^{floor(r/2)-1} (r >= 2) via the exact mod-4 collapse (1/2)T_{r-1}(2k)T_{r-1}(2k+2) == e_2(N_1,...,N_{r-1}) (mod 2) and characteristic-2 quadratic decoupling e_2^{(n+2)} = e_2^{(n)} tensor 1 + 1 tensor uv'. (3) Complete Closed-Form Top Five Hypercube Hodge Layers L_d,...,L_{d-4}(Q_d): closed-form Z-SNF of L(Q_3)+2kI_8 with g = gcd(3,k) for all k >= 0 (L_{d-3}(Q_d)), and complete three-branch 2-Sylow law and full Z-SNF of L(Q_4)+2kI_{16} (L_{d-4}(Q_d)) via explicit unimodular decoupling W_4(k)/2 ~_Z B_2 (+) B_2 (+) R_4 and Z_{(2)} Schur complement S_2^{scaled}(m) = 4(m-1)m(m+1)N_2(m). (4) Arbitrary-Torsion Integral Gram-Duality, Hodge Torsion Factorization, and Non-Orientable Surfaces: for any integer boundary map B with arbitrary SNF(B) = diag(s_1,...,s_r,0,...) and T = prod s_i = |Tors(H_{k-1})|, |Tors(coker BB^T)| * |Tors(coker B^T B)| = T^2 prod lambda_j(BB^T), alongside universal total Hodge torsion factorization |Tors(coker L_k)| = det(W_k^T W_k)^{-1} prod_{lambda>0} lambda(L_k) and the universal non-orientable d-cell parity law SNF(L_{d-1}^{up}(M)) = (1^{f_d-1}, 4, 0^{...}) for odd f_d vs (1^{f_d-2}, 2, 2, 0^{...}) for even f_d, yielding exact torsion cancellation |Tors L_1(K_{m,n})| = |Tors L_0(K_{m,n})| * det(L_2(K_{m,n})) on cubical Klein bottles K_{m,n} and exact spectra on hemicube RP^2 and Moore spaces M(Z/tZ, 1). (5) Explicit zero-leakage SL_d(Z)/SL_4(Z) diagonalization of L_{d-1}(dQ_d), non-circular inductive tridiagonal SNF, and d-torus Hodge invariance. Verified by 926 exact zero-float integer assertions (13,877 AST nodes), 6/6 pytest suites, and 20/20 standalone Lean 4.36.0 theorems (0 sorryAx, 0 warnings).

## Full Text

=== PAGE 1 ===
Universal Integral Smith Normal Forms of
Combinatorial Hodge Laplacians on Cubical and Cell
Complexes: Pascal–Boolean Triangularization, Exact
Hypercube 2-Sylow and Codimension-4 Laws,
Arbitrary-Torsion Gram Duality, and Non-Orientable
Surfaces
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 7, 2026
Abstract
We develop a comprehensive, self-contained integral Smith normal form (SNF) theory
over Z for the combinatorial Hodge Laplacians Lk(X) = ∂T
k ∂k + ∂k+1∂T
k+1, up-Laplacians
Lup
k (X) = ∂k+1∂T
k+1, and down-Laplacians Ldown
k
(X) = ∂T
k ∂k of finite cubical and cellular
chain complexes X. Substantially extending version 1 (which treated torsion-free boundary
maps and only the top three hypercube layers r ≤2), we establish five main theorems:
1. Integral Künneth Splitting and Unimodular Shift Recursion (Theorem 2.1):
Exact block-diagonal equality Lk(X × Y ) = L
p+q=k(Lp(X) ⊗Ifq(Y ) + Ifp(X) ⊗Lq(Y )),
hypercube shift law Lk(Qd) = (L(Qd−k) + 2kI2d−k)⊕(
d
k) (0 ≤k ≤d), and unimodular step
L(Qr+1) + cI ∼Z I2r ⊕(L(Qr) + cI)(L(Qr) + (c + 2)I).
2. Pascal–Boolean Triangularization, Walsh–Hadamard Odd-Prime Law, and
Universal Shift-Invariant 2-Sylow Multiplicity Laws (Theorem 3.1): Conjugating
by the unimodular Pascal tensor Pr = ( 1 0
1 1 )⊗r ∈SL2r(Z) triangularizes L(Qr) + cI2r
identically into the Boolean-poset matrix Tr(c) (diagonal c + 2|S|, cover entries −1).
Over Z(p) for every odd prime p ≥3, Walsh–Hadamard diagonalization determines
SNFp(L(Qr) + cI) = Lr
j=0(2j + c)
⊕(
r
j)
p
(closing the full Z-SNF for every odd shift c). At
p = 2, for every r ≥1 and every even shift 2k (k ∈Z), the counts of odd (v2 = 0) and 2-unit
(v2 = 1) invariant factors are completely independent of k: F2-acyclicity of the Boolean
poset Br gives m0(r, k) = 2r−1, while the exact mod-4 identity 1
2Tr−1(2k)Tr−1(2k + 2) ≡
e2(N1, . . . , Nr−1) (mod 2) and characteristic-2 quadratic decoupling e(n+2)
2
∼= e(n)
2
⊗1 +
1 ⊗uv′ prove m1(r, k) = 2r−2 −2⌊r/2⌋−1 (∀r ≥2).
3. Complete Closed-Form Top Five Hypercube Hodge Layers Ld, . . . , Ld−4(Qd)
(Theorem 4.1): Beyond r ≤2, we resolve codimension r = 3 in closed form over Z
for all k ≥0, SNF(L(Q3) + 2kI8) =
14, 2, 4(k + 1)(k + 2), 4g(k + 1)(k + 2), 8k(k +
1)(k + 2)(k + 3)/g

with g = gcd(3, k) (determining Ld−3(Qd) for all d ≥3), and resolve
codimension r = 4 completely over Z via an explicit unimodular decoupling W4(k)/2 ∼Z
B2(k) ⊕B2(k) ⊕R4(k) and Z(2) Schur complement Sscaled
2
(m) = 4(m −1)m(m + 1)N2(m)
(m = k + 2), yielding the complete three-branch 2-Sylow law (k ≡0, 2, ±1 (mod 4)) and
full Z-SNF of Ld−4(Qd) for all d ≥4.
4. Arbitrary-Torsion
Integral
Gram-Duality,
Hodge
Torsion
Factorization,
and Non-Orientable Surfaces (Theorem 5.1):
Removing v1’s torsion-free hy-
pothesis, for any integer boundary matrix B = ∂k of rank r ≥1 with arbitrary
SNF(B) = diag(s1, . . . , sr, 0, . . . , 0) and T = Qr
i=1 si = | Tors(Hk−1(X; Z))|, we prove
| Tors(coker BBT )| · | Tors(coker BT B)| = T 2 Qr
j=1 λj(BBT ), together with the universal
1
AIRR.SCIENCE  ·  ARR-2026-42XBQG3FJH87AR56 v2  [math.CO]  7 Dec 2026

=== PAGE 2 ===
total Hodge torsion identity | Tors(coker Lk(X))| = det(W T
k Wk)−1 Q
λ>0 λ(Lk(X)). For
every closed connected non-orientable d-pseudomanifold M with fd top cells and SNF(∂d) =
(1fd−1, 2), we prove the universal d-cell parity law SNF(Lup
d−1(M)) = (1fd−1, 4, 0fd−1−fd) if
fd is odd and (1fd−2, 2, 2, 0fd−1−fd) if fd is even; on cubical Klein bottles Km,n (m, n ≥3),
this yields | Tors(coker L1(Km,n))| = | Tors(coker L0(Km,n))| · det(L2(Km,n)).
5. Explicit Boundary Sphere ∂Qd, Non-Circular Path Dirichlet Law, and d-Torus
Invariance (Theorem 6.3): We give an explicit zero-leakage SLd(Z) decoupling of
Ld−1(∂Qd) into (d−2) blocks

2d
0
1 2(d−1)

plus a single 4×4 block C4(d) diagonalized by ex-
plicit L(d), R(d) ∈SL4(Z), a non-circular inductive proof of SNF(tridiag(−1, 2, −1)m−1) =
(1m−2, m), and exact d-torus Hodge invariance.
All results are backed by 926 exact zero-float integer assertions in an AST-audited Python
verifier (13,877 AST nodes, 0 floats, 0 true divisions), 6/6 adversarial pytest suites, and 20/20
modular standalone Lean 4.36.0 theorems (0 sorryAx, 0 Lean.ofReduceBool, 0 warnings).
1
Introduction, Abstract Cubical Complexes, and Verification
Scope
Let X be a finite cellular chain complex over Z with finite free abelian chain groups Ck(X; Z) ∼=
Zfk(X) (0 ≤k ≤d, fk(X) ≥0) and integer boundary matrices ∂k : Ck(X; Z) →Ck−1(X; Z)
satisfying ∂k−1∂k = 0 (with ∂0 = 0 and ∂d+1 = 0). Following Eckmann [5] and Horak and Jost [7],
the k-th combinatorial Hodge Laplacian decomposes over Z as
Lk(X) = Ldown
k
(X) + Lup
k (X),
Ldown
k
(X) := ∂T
k ∂k,
Lup
k (X) := ∂k+1∂T
k+1.
(1)
For any integer matrix M ∈Zp×q of rank r, its Smith normal form SNF(M) = (s1, . . . , sr, 0, . . . , 0)
(with si ∈Z+, s1 | s2 | · · · | sr, and min(p, q) −r trailing zeros) is unique up to unimodular
equivalence M ∼Z N (PMQ = N, P ∈GLp(Z), Q ∈GLq(Z)) [11]. We write Tors(cokerZ M) ∼=
Lr
i=1 Z/siZ for the finite torsion subgroup of Zp/ imZ(M), of exact order | Tors(cokerZ M)| =
Qr
i=1 si (empty product = 1 when r = 0). For a prime p, SNFp(M) denotes the Smith normal
form over the localization Z(p), and vp(x) denotes the p-adic valuation of x ∈Z \ {0} (with
vp(0) = ∞).
Definition 1.1 (Abstract and Quotient Cubical Cell Complexes). A finite abstract cubical cell
complex X is a finite CW complex whose cells are homeomorphic to closed unit cubes [0, 1]k with
cellular attaching maps gluing each (k −1)-dimensional face homeomorphically onto a (k −1)-cell
(allowing quotient identifications of distinct boundary faces). This class includes:
• embedded cubical sets in RN in the sense of Kaczynski, Mischaikow, and Mrozek [9], such
as the 0-cube Q0 = {pt} (f0 = 1, L(Q0) = (0)), the d-dimensional hypercube Qd = [0, 1]d
(d ≥1), paths Pm (m ≥2), grids Pa × Pb, and boundary spheres ∂Qd ∼= Sd−1;
• quotient cubical manifolds and non-orientable surfaces, including abstract 1-cycles Cm (m ≥3),
discrete d-tori Td = Cm1 × · · · × Cmd (mj ≥3), cubical Klein bottles Km,n (m, n ≥3), and
the hemicube real projective plane RP2 = Q3/{±1} (4 vertices with 1-skeleton K4, 6 edges, 3
square 2-cells).
All chain-complex theorems in Section 5 hold more generally for arbitrary finite cellular complexes
over Z, including Moore spaces M(Z/tZ, 1) (t ≥2).
Relation to prior work and major upgrades over version 1.
At k = 0, Tors(cokerZ L0(X))
is the classical graph critical (Jacobian/sandpile) group K(X(1)) [10]; in higher dimensions,
Tors(cokerZ Lup
k (X)) is the higher-dimensional critical group introduced for simplicial complexes
by Duval, Klivans, and Martin [3, 4]. For graph incidence matrices, Grossman, Kulkarni, and
Schochetman [6] characterized minors and SNF via odd cycles; for complete multipartite graphs
Kn1,...,nt (in particular the cross-polytope 1-skeleton K2,...,2), critical groups were computed by
2

=== PAGE 3 ===
Jacobson, Niedermaier, and Reiner [8] (see also Brouwer and Haemers [2] for spectra). On
the d-dimensional hypercube graph Qd, Bai [1] determined all odd-prime Sylow subgroups of
K(Qd) = Tors(coker L(Qd)) while the 2-Sylow subgroup remained notoriously intricate; for shifted
hypercube Hodge Laplacians L(Qr) + 2kI2r (k ≥1), no general 2-Sylow or codimension-r ≥3
theory was previously available.
Version 1 of this record established Künneth splitting, torsion-free Gram duality, the top
three hypercube layers (r ≤2), and d-torus invariance, but left three major theoretical challenges
open and contained localized proof-exposition gaps: (i) the 2-Sylow structure and higher codi-
mensions r ≥3 of L(Qr) + 2kI2r; (ii) complexes with non-trivial integral homological torsion
Tors(Hk−1(X; Z))̸ = 0 (such as non-orientable surfaces); and (iii) compressed matrices in ∂Qd,
a circular internal reference on tridiag(−1, 2, −1), and a minimal scalar-only Lean 4 file. This
version 2 resolves all three challenges completely (Theorems 3.1, 4.1, and 5.1), repairs every
exposition defect of v1 (Theorem 6.3), and replaces the computational and formal layers with 926
zero-float assertions and 20 substantive modular Lean 4.36.0 theorems.
2
Integral Cubical Hodge Künneth Splitting and Unimodular
Recursion
Theorem 2.1 (Integral Cubical Hodge Künneth Splitting and Hypercube Shift Law).
(i)
Exact Integral Künneth Splitting: Let X and Y be finite cubical complexes equipped with
the cellular tensor product chain complex Ck(X × Y ; Z) = L
p+q=k Cp(X; Z) ⊗Cq(Y ; Z)
and boundary ∂⊗(x ⊗y) = (∂Xx) ⊗y + (−1)px ⊗(∂Y y) for x ∈Cp(X). Ordering k-cells
by (p, q)-blocks, the k-th cubical Hodge Laplacian satisfies the exact integral block-diagonal
equality
Lk(X × Y ) =
M
p+q=k

Lp(X) ⊗Ifq(Y ) + Ifp(X) ⊗Lq(Y )

(∀k ≥0).
(2)
(ii) Hypercube Hodge Shift Law: For every d ≥1 and every 0 ≤k ≤d, up to k-cell block
ordering (with L(Q0) := (0) ∈Z1×1),
Lk(Qd) =

L(Qd−k) + 2k I2d−k
⊕(d
k).
(3)
(iii) Recursive Shifted-Hypercube Unimodular Collapse: For every r ≥0 and every c ∈Z,
L(Qr+1) + cI2r+1 ∼Z I2r ⊕
L(Qr) + cI2rL(Qr) + (c + 2)I2r.
(4)
Proof. (i) Restricting ∂⊗
k and (∂⊗
k+1)T to the (p, q)-block (p + q = k) gives ∂⊗
k |(p,q) = ∂X
p ⊗Ifq(Y ) +
(−1)pIfp(X) ⊗∂Y
q and (∂⊗
k+1)T |(p,q) = (∂X
p+1)T ⊗Ifq(Y ) + (−1)pIfp(X) ⊗(∂Y
q+1)T . The diagonal
(p, q) →(p, q) block of (∂⊗
k )T ∂⊗
k + ∂⊗
k+1(∂⊗
k+1)T is Lp(X) ⊗Ifq(Y ) + Ifp(X) ⊗Lq(Y ). Whenever
p ≥1, the off-diagonal block (p, q) →(p −1, q + 1) receives (−1)p−1∂X
p ⊗(∂Y
q+1)T from Ldown
k
(through (p −1, q)) and (−1)p∂X
p ⊗(∂Y
q+1)T from Lup
k
(through (p, q + 1)), whose sum vanishes
identically over Z since (−1)p−1 + (−1)p = 0 (Lean 4 thm01); by transpose symmetry, the
(p, q) →(p + 1, q −1) block (for q ≥1) also vanishes identically, and all other blocks vanish by
bidegree.
(ii) For I = [0, 1] (f0 = 2, f1 = 1, ∂1 = (−1, 1)T ), L0(I) = L(Q1) =

1 −1
−1 1

and L1(I) =
(2). Iterating (2) across Qd = Id, each of the
d
k
 binary choices (p1, . . . , pd) ∈{0, 1}d with
P pj = k contributes k scalar summands +2I and d −k Kronecker summands L(Q1), yielding
L(Qd−k) + 2kI2d−k (with total face count Pd
k=0
d
k
2d−k = 3d, Lean 4 thm02).
(iii) Set M := L(Qr) + (c + 1)I2r. Since L(Qr+1) + cI2r+1 =

M
−I2r
−I2r
M

, multiplying on
the left by P =
 I 0
M I
 ∈SL2r+1(Z) and on the right by Q =
 0 I
I M
 ∈GL2r+1(Z) yields
diag(−I2r, M2 −I2r) with M2 −I2r = (M −I2r)(M + I2r) = (L(Qr) + cI2r)(L(Qr) + (c + 2)I2r)
(Lean 4 thm03), proving (4).
3

=== PAGE 4 ===
3
Pascal–Boolean Triangularization, Odd-Prime Diagonalization,
and Universal Shift-Invariant 2-Sylow Laws
Theorem 2.1(ii) reduces the integral SNF of every hypercube Hodge layer Lk(Qd) to the shifted
graph Laplacian L(Qr)+cI2r (r = d−k, c = 2k). We now reveal the exact arithmetic architecture
of L(Qr) + cI2r across all primes p and all dimensions r ≥1.
For r ≥0, define the Pascal tensor Pr ∈SL2r(Z) and Walsh–Hadamard matrix Hr ∈Z2r×2r
by
Pr :=
 
1
0
1
1
!⊗r
,
P −1
r
=
 
1
0
−1
1
!⊗r
,
Hr :=
 
1
1
1
−1
!⊗r
.
(5)
Indexing the 2r basis elements by subsets S ⊆{1, . . . , r}, let Dr ∈Z2r×2r be the Boolean-poset
coboundary matrix with (Dr)S,S∪{i} = −1 (i /∈S) and 0 elsewhere, and define the diagonal matrix
(∆c)S,S := c + 2|S|.
Theorem 3.1 (Pascal–Boolean Triangularization, Odd-Prime SNF, and Universal 2-Sylow
Low-Valuation Laws). Let r ≥1 and c ∈Z.
(i) Exact Unimodular Pascal–Boolean Triangularization: Over Z,
Tr(c) := P −1
r
L(Qr) + cI2rPr = Dr + ∆c,
(6)
which is upper-triangular with diagonal entries c + 2|S| and off-diagonal entries −1 along
the covering relations S ⋖S ∪{i} of the Boolean lattice Br.
(ii) Complete Odd-Prime Diagonalization and Odd-Shift Global SNF: For every r ≥0 and
c ∈Z,
Hr
L(Qr) + cI2rHr = 2r∆c
and
H2
r = 2rI2r.
(7)
Consequently, for every odd prime p ≥3, Hr ∈GL2r(Z(p)) and
SNFp
L(Qr) + cI2r =
r
M
j=0
(2j + c)p
⊕(r
j),
(8)
where (n)p := pvp(n) (and (0)p := 0). In particular, whenever c is odd, det(L(Qr) + cI2r) is
odd and (8) determines the full integral SNF of L(Qr) + cI2r over Z in closed form.
(iii) Universal Shift-Invariant 2-Sylow Multiplicity Laws: For every even shift c = 2k (k ∈Z),
let mj(r, k) := #{i ∈{1, . . . , 2r} : v2(si(L(Qr) + 2kI2r)) = j}. Then BOTH m0(r, k) and
m1(r, k) are strictly independent of k ∈Z and equal:
m0(r, k) = 2r−1
(∀r ≥1),
m1(r, k) = 2r−2 −2⌊r/2⌋−1
(∀r ≥2).
(9)
Equivalently, across every hypercube Hodge layer Lk(Qd) (0 ≤k ≤d −2, r = d −k), exactly
d
k
2r−1 invariant factors are odd, exactly
d
k
(2r−2 −2⌊r/2⌋−1) satisfy si ≡2 (mod 4), and
exactly
d
k
(2r−2 + 2⌊r/2⌋−1) are divisible by 4.
Proof. (i) For r = 1, direct 2 × 2 multiplication (Lean 4 thm06) gives
P −1
1 L(Q1)P1 =
 
1
0
−1
1
! 
1
−1
−1
1
! 
1
0
1
1
!
=
 
0
−1
0
2
!
.
Writing L(Qr) + cI2r = cI2r + Pr
i=1 I⊗(i−1)
2
⊗L(Q1) ⊗I⊗(r−i)
2
and conjugating term-by-term by
Pr = P ⊗r
1
yields Tr(c) = cI2r + Pr
i=1 I⊗(i−1)
2
⊗
 0 −1
0 2
 ⊗I⊗(r−i)
2
= Dr + ∆c.
(ii) For r = 1, H2
1 = 2I2 and H1(L(Q1)+cI2)H1 = 2 diag(c, c+2) (Lean 4 thm07); taking r-fold
Kronecker products proves (7). Since 2r is a unit in Z(p) for every odd prime p, Hr ∈GL2r(Z(p))
diagonalizes L(Qr) + cI2r over Z(p) to ∆c, whose diagonal entry 2j + c occurs with multiplicity
4

=== PAGE 5 ===
r
j
, proving (8). If c is odd, every 2j + c is odd, so SNF2(L(Qr) + cI2r) = (12r), and the Chinese
Remainder Theorem assembles the global Z-SNF uniquely from (8).
(iii) Proof of m0(r, k) = 2r−1. By (6), m0(r, k) = rankF2(Tr(2k) mod 2) = rankF2(Dr mod 2),
independent of k. Over F2, Dr = Pr
i=1 Ni where Ni maps eS 7→eS\{i} (or in dual basis eS 7→eS∪{i}
for i /∈S and 0 otherwise), satisfying N2
i = 0 and NiNj = NjNi, so D2
r = 2 P
i<j NiNj ≡0
(mod 2). Define the linear contracting homotopy h : F2r
2 →F2r
2 by h(eS) = eS\{1} if 1 ∈S and 0 if
1 /∈S (acting on the coboundary orientation d(eS) = P
i/∈S eS∪{i}). Then (dh + hd)(eS) = eS for
every S ⊆{1, . . . , r}: if 1 ∈S, dh(eS) = eS + P
i/∈S e(S\{1})∪{i} while hd(eS) = P
i/∈S e(S\{1})∪{i};
if 1 /∈S, dh(eS) = 0 while hd(eS) = eS. Hence kerF2(d) = imF2(d), forcing rankF2(Dr) = 2r/2 =
2r−1.
Proof of m1(r, k) = 2r−2 −2⌊r/2⌋−1 for r ≥2. Write n := r −1 ≥1. By Theorem 2.1(iii) and
Part (i),
L(Qn+1) + 2kI2n+1 ∼Z I2n ⊕Wn+1(k),
Wn+1(k) := Tn(2k) Tn(2k + 2).
Since Tn(2k) = Dn + 2 e∆k with ( e∆k)S,S = k + |S| and D2
n = 2 P
1≤i<j≤n NiNj (as each 2-step
interval S ⊂S ∪{i, j} has exactly two chains and (−1)2 = 1), expanding Wn+1(k) gives
Wn+1(k) = 2
X
1≤i<j≤n
NiNj + 2
Dn e∆k+1 + e∆kDn
 + 4 e∆k e∆k+1.
(10)
On every cover edge S ⋖S ∪{i} of Bn, the (S, S ∪{i})-entry of Dn e∆k+1 + e∆kDn equals
(−1)
k + 1 + (|S| + 1)
 + (k + |S|)(−1) = −2(k + |S| + 1) ≡0
(mod 2).
Thus every entry of Wn+1(k) is even (so Bn(k) := 1
2Wn+1(k) ∈Z2n×2n), and modulo 2 the middle
and last terms of (10) vanish identically for every k ∈Z (Lean 4 thm08 for n = 2):
1
2Wn+1(k) ≡En :=
X
1≤i<j≤n
NiNj
(mod 2).
(11)
Because I2n contributes all 2n = 2r−1 unit (v2 = 0) invariant factors and Wn+1(k) = 2Bn(k), the
invariant factors of L(Qr) + 2kI2r with v2 = 1 correspond bijectively to the odd (v2 = 0) invariant
factors of Bn(k), so m1(r, k) = rankF2(Bn(k) mod 2) = rankF2(En)—strictly independent of k.
Finally, identify F2n
2 with the commutative nilpotent algebra An := F2[N1, . . . , Nn]/(N2
1 , . . . , N2
n),
on which En acts as multiplication by the elementary symmetric element e2(N1, . . . , Nn). In charac-
teristic 2, E2
n = P
i<j N2
i N2
j +2 P · · · = 0. For n ≥1, split An+2 = An[Nn+1, Nn+2]/(N2
n+1, N2
n+2)
and set s := N1 + · · · + Nn ∈An (s2 = 0), u := Nn+1 + Nn+2 (u2 = 0), and v′ := Nn+1 + s
((v′)2 = 0). Since (N1, . . . , Nn, u, v′) is an invertible algebra change of generators of An+2 and
uv′ = (Nn+1 + Nn+2)Nn+1 + s(Nn+1 + Nn+2) = Nn+1Nn+2 + s(Nn+1 + Nn+2), we obtain the
exact characteristic-2 quadratic decoupling
En+2 = En +s(Nn+1 +Nn+2)+Nn+1Nn+2 = En ⊗1+1⊗(uv′) ∈An ⊗F2 F2[u, v′]/(u2, (v′)2).
Writing x = x00 + x10u + x01v′ + x11uv′ (xab ∈An), the kernel condition En+2x = 0 is equivalent
to
Enx00 = 0,
Enx10 = 0,
Enx01 = 0,
Enx11 + x00 = 0.
Since x00 = Enx11 automatically satisfies Enx00 = E2
nx11 = 0, the element x11 ∈An is completely
free (2n dimensions) while x10, x01 ∈kerF2(En) independently. Hence νn := dimF2 ker(En) satisfies
νn+2 = 2νn + 2n, so Rn := rankF2(En) = 2n −νn satisfies the two-step recurrence
Rn+2 = 2n+2 −(2(2n −Rn) + 2n) = 2Rn + 2n,
R1 = 0,
R2 = 1.
Two-step induction on n (Lean 4 thm09) yields Rn = 2n−1 −2⌊(n−1)/2⌋for all n ≥1. Setting
n = r −1 gives m1(r, k) = Rr−1 = 2r−2 −2⌊r/2⌋−1 for all r ≥2 (with balance check Lean 4 thm10),
completing the proof.
Remark 3.2 (Onset of shift-parity dependence at v2 = 2). The exact mod-4 cancellation in (10)
fails modulo 8, so v2 = 0 and v2 = 1 are precisely the two shift-invariant 2-adic levels: already
at v2 = 2, m2(r, k) depends on k mod 2 for even r (e.g., m2(4, k) = 0 for even k vs. 2 for odd k;
Theorem 4.1(v)).
5

=== PAGE 6 ===
4
Complete Closed-Form Top Five Hypercube Hodge Layers
Ld, . . . , Ld−4(Qd)
Combining Theorems 2.1 and 3.1 with explicit unimodular reductions of W3(k) and W4(k), we
determine the complete integral SNF of the top five Hodge layers of Qd for all dimensions d.
Theorem 4.1 (Closed-Form SNF of Ld, Ld−1, Ld−2, Ld−3, Ld−4(Qd)).
(i) Codimension 0 (d ≥
1): SNF(Ld(Qd)) = (2d).
(ii) Codimension 1 (d ≥2): SNF(Ld−1(Qd)) =
1d, (4d(d −1))d.
(iii) Codimension 2 (d ≥2): For every k ≥0, SNF(L(Q2)+2kI4) = (12, 4(k+1), 4k(k+1)(k+2)).
Hence SNF(L0(Q2)) = (12, 4, 0), and for all d ≥3,
SNF
Ld−2(Qd)
 =

12(d
2),
4(d −1)
(d
2),
4(d −2)(d −1)d
(d
2)
.
(12)
(iv) Codimension 3 (d ≥3): For every integer k ≥0, setting g := gcd(3, k) ∈{1, 3},
SNF
L(Q3)+2kI8
 =

14, 2, 4(k + 1)(k + 2), 4g(k + 1)(k + 2), 8k(k + 1)(k + 2)(k + 3)
g

.
(13)
In particular, SNF(L0(Q3)) = (14, 2, 8, 24, 0), and for all d ≥4 (with gd := gcd(3, d)),
SNF
Ld−3(Qd)
 =
 
14(d
3), 2(d
3),
4(d −2)(d −1)
(d
3),
4gd(d −2)(d −1)
(d
3),
8(d −3)(d −2)(d −1)d
gd
(d
3)!
.
(14)
(v) Codimension 4 (d ≥4): For every integer k ≥0, the exact 2-adic valuation profile v2(k) :=
v2(s1), . . . , v2(s16)
 of L(Q4) + 2kI16 is given in three closed branches:
v2(k) =









08, 12, 34, 5, 3 + v2(k(k + 4))

if k ≡0
(mod 4)
(last entry ∞if k = 0),
08, 12, (a + 2)4, (a + 4)2
if k ≡2
(mod 4),
a := v2(k + 2) ≥2,
08, 12, 22, (b + 2)2, (b + 3)2
if k is odd,
b := v2
(k + 1)(k + 3)
 ≥3.
(15)
Combined with the odd-prime formula (8) at r = 4, (15) determines the complete integral
Smith normal form of L(Q4) + 2kI16 for every k ≥0, and hence of Ld−4(Qd) = (L(Q4) +
2(d −4)I16)⊕(d
4) for every d ≥4 (recovering Bai’s SNF(L(Q4)) = (18, 22, 8, 243, 96, 0) at
k = 0).
Proof. (i)–(iii) follow from (3), (4), and the 2 × 2 identities det

2k+1
−1
−1
2k+1

= 4k(k + 1) and

2k+1
−1
−1
2k+1

2k+3
−1
−1
2k+3

= 4(k + 1)

k+1 −1
−1 k+1

(Lean 4 thm11).
(iv) By (4) at r = 2, L(Q3) + 2kI8 ∼Z I4 ⊕W3(k), where in cyclic vertex order (00, 01, 11, 10)
of Q2 ∼= C4, W3(k) = (L(C4) + 2kI4)(L(C4) + (2k + 2)I4) is the symmetric circulant
 A B
B A
 with
A =
 a b
b a
, B =
 2 b
b 2
, a = 4k2 + 12k + 10, and b = −(4k + 6). Applying P1 =

I2
0
−I2 I2

and
Q1 =

I2 0
I2 I2

in SL4(Z) gives P1W3(k)Q1 = 2Mhalf
1
(k) where
Mhalf
1
(k) =





2k2 + 6k + 6
−(4k + 6)
1
−(2k + 3)
−(4k + 6)
2k2 + 6k + 6
−(2k + 3)
1
0
0
2(k + 1)(k + 2)
0
0
0
0
2(k + 1)(k + 2)




.
6

=== PAGE 7 ===
Using the unit pivot 1 at (1, 3), left-multiplying by P2 = I4 + (2k + 3)E2,1 and right-multiplying
by Q2 = I4 −(2k2 + 6k + 6)E3,1 + (4k + 6)E3,2 + (2k + 3)E3,4 in SL4(Z) isolates (1) and leaves a
3 × 3 submatrix equal to 2(k + 1)(k + 2) eR3(k) (Lean 4 thm12), where
eR3(k) =



2k + 3
−3
−2
−(2k2 + 6k + 6)
4k + 6
2k + 3
0
0
1


.
Eliminating row 3 via the unit pivot 1 leaves the 2 × 2 block

2k+3
−3
−(2k2+6k+6) 4k+6

, whose entries
have greatest common divisor gcd(2k +3, 3, 2k2 +6k +6, 4k +6) = gcd(2k +3, 3) = gcd(3, k) = g
(since 2k2 + 6k + 6 ≡2k2 (mod 3) and 3 | (2k + 3)
⇐⇒
3 | k) and whose determinant
equals 2k(k + 3) (Lean 4 thm12). Therefore SNF( eR3(k)) = (1, g, 2k(k + 3)/g). Multiplying by
2 · 2(k + 1)(k + 2) = 4(k + 1)(k + 2), restoring the pivot 2 and I4, and verifying the divisibility
chain g2 | k(k + 3) (Lean 4 thm13) proves (13) and (14).
(v) By (4) at r = 3, L(Q4)+2kI16 ∼Z I8⊕W4(k) where W4(k) = (L(Q3)+2kI8)(L(Q3)+(2k+
2)I8). Set m := k+2 ≥2. Ordering the 8 vertices of Q3 as even-parity vertices {000, 011, 101, 110}
followed by their antipodes {111, 100, 010, 001} renders W4(k) = 2

A4 B4
B4 A4

with
A4 = 2m2I4 + J4,
B4 = 2m(I4 −J4).
Let U4 ∈SL4(Z) have rows e1 −e4, e2 −e4, e3 −e4, e4, so U4J4U−1
4
has zero top three rows
and bottom row (1, 1, 1, 4).
Conjugating
1
2W4(k) by diag(U4, U4) and pairing coordinates
(1, 5), (2, 6), (3, 7), (4, 8) couples the first three 2 × 2 blocks B2(m) := 2m( m 1
1 m ) identically into
the fourth block. Subtracting column-pair 1 from column-pairs 2, 3 and adding row-pairs 2, 3 to
row-pair 1 (a unimodular similarity in SL8(Z)) decouples two copies of B2(m) with zero leakage:
1
2W4(k) ∼Z B2(m) ⊕B2(m) ⊕R4(m),
R4(m) :=





2m2
2m
0
0
2m
2m2
0
0
1
−2m
2m2 + 4
−6m
−2m
1
−6m
2m2 + 4




.
(16)
Each 2B2(m) = 4m( m 1
1 m ) has unit pivot 1 and determinant 4m · 4m(m2 −1) (Lean 4 thm14), so
its Z-SNF is
4m, 4m(m −1)(m + 1)
, contributing 2-adic valuations
2 + v2(m), 2 + v2((m −
1)m(m + 1))
 twice.
For R4(m) over Z(2), eliminate the unit pivot 1 at (3, 1) by swapping rows 1, 3 and clearing
row/column 1, leaving a 3 × 3 matrix R3(m) whose (3, 1)-entry is u := 1 −4m2. Because u is
odd, it is a unit in Z(2). Eliminating u over Z(2) yields R4(m) ∼Z(2) I2 ⊕S2(m), where the scaled
Schur complement Sscaled
2
(m) := u · S2(m) simplifies identically over Z (verified symbolically and
in Module M3) to
Sscaled
2
(m) = 4(m −1)m(m + 1) N2(m),
N2(m) :=
 
−2(m2 −1)
3m
3m
−2(m2 −1)
!
.
(17)
Direct expansion (Lean 4 thm14) gives
det N2(m) = (m −2)(m + 2)(2m −1)(2m + 1) = k(k + 4)(2k + 3)(2k + 5).
Since (2k + 3)(2k + 5) is odd, v2(det N2(m)) = v2(k(k + 4)) (and ∞if k = 0), while the 2-adic gcd
of N2(m) is g2 := min
1+v2(m2 −1), v2(m)
. Thus 2R4(m) ∼Z(2) 2I2 ⊕8(m−1)m(m+1)N2(m),
contributing (1, 1) together with
3 + v2((m −1)m(m + 1)) + g2, 3 + v2((m −1)m(m + 1)) +
v2(k(k + 4)) −g2
:
• k ≡0 (mod 4) (m ≡2 (mod 4), v2(m) = 1, v2(m2 −1) = 0): g2 = 1, so 2B2 gives (3, 3)
twice and 2S2 gives (5, 3 + v2(k(k + 4))) (or (5, ∞) at k = 0).
7

=== PAGE 8 ===
• k ≡2 (mod 4) (m ≡0 (mod 4), a = v2(m) ≥2, v2(k(k + 4)) = 2): g2 = 1, so 2B2 gives
(a + 2, a + 2) twice and 2S2 gives (a + 4, a + 4).
• k odd (m odd, b = v2(m2 −1) ≥3, v2(k(k + 4)) = 0): g2 = 0, so 2B2 gives (2, b + 2) twice
and 2S2 gives (b + 3, b + 3).
Sorting the 16 valuations yields (15) (with total valuation sum verified against v2(det(L(Q4) +
2kI16)) in Lean 4 thm15).
5
Arbitrary-Torsion Gram Duality, Hodge Torsion Factorization,
and Non-Orientable Surfaces
Over R, Lup
k−1 = ∂k∂T
k and Ldown
k
= ∂T
k ∂k have identical nonzero eigenvalues, yet over Z their
Smith normal forms diverge sharply. Version 1 resolved this divergence only when SNF(∂k) =
(1r, 0, . . . , 0) (torsion-free Hk−1(X; Z)). We now establish the completely general theorem for
arbitrary homological torsion and apply it to non-orientable surfaces and Moore spaces.
Theorem 5.1 (Arbitrary-Torsion Gram-Duality, Hodge Factorization, and Non-Orientable Parity Law).
(i)
General Integral Gram-Duality with Arbitrary Torsion: Let B ∈Zp×q be any integer
matrix of rank r ≥1 with Smith normal form SNF(B) = (s1, . . . , sr, 0, . . . , 0), diagonal core
Sr := diag(s1, . . . , sr), and torsion product T := det Sr = Qr
i=1 si. Choose U ∈GLp(Z) and
V ∈GLq(Z) with UBV = Sr ⊕0, and let U1 ∈Zp×r (resp. V1 ∈Zr×q) be the first r columns
of U−1 (resp. first r rows of V −1), so B = U1SrV1. Then:
U(BBT )UT =
Sr(V1V T
1 )Sr
 ⊕0p−r,
V T (BT B)V =
Sr(UT
1 U1)Sr
 ⊕0q−r,
(18)
and the exact Arbitrary-Torsion Spectral-Torsion Reciprocity Law holds:


Tors(cokerZ BBT )


 ·


Tors(cokerZ BT B)


 = T 2 ·
r
Y
j=1
λj(BBT ).
(19)
When B = ∂k in a finite cellular complex X, T = | Tors(Hk−1(X; Z))| (provided ∂k̸ = 0),
and for every prime p ∤sr, Sr ∈GLr(Z(p)) reduces (18) p-locally to the torsion-free case.
(ii) Universal Total Hodge Torsion Factorization: Let X be any finite cellular complex and k ≥0
with Betti number βk = nullity(Lk(X)). Let Wk ∈Zfk×βk be any Z-basis of the saturated
harmonic lattice kerZ(Lk(X)) = kerZ(∂k) ∩kerZ(∂T
k+1) (with det(W T
k Wk) := 1 if βk = 0).
Then


Tors(cokerZ Lk(X))


 =
Q
λ>0 λ(Lk(X))
det(W T
k Wk)
.
(20)
In particular, whenever ∂k̸ = 0 and ∂k+1̸ = 0, writing τ(M) := | Tors(cokerZ M)| and
combining (19) and (20) gives
τ(Lk) =
τ(Lup
k−1) τ(Ldown
k
) τ(Lup
k ) τ(Ldown
k+1 )
det(W T
k Wk) · | Tors(Hk−1(X; Z))|2 · | Tors(Hk(X; Z))|2 .
(21)
(iii) Universal Non-Orientable d-Cell Parity Law: Let M be any closed connected non-orientable
d-pseudomanifold (a finite cellular d-complex with fd top d-cells in which every (d −1)-cell
is incident to exactly two d-cells with dual graph connected, so SNF(∂d) = (1fd−1, 2) and
| Tors(Hd−1(M; Z))| = 2). Then | Tors(cokerZ Lup
d−1(M))| = 4 universally, and its Smith
normal form is governed solely by the parity of fd:
SNF
Lup
d−1(M)
 =



1fd−1, 4, 0fd−1−fd
if fd is odd,
1fd−2, 2, 2, 0fd−1−fd
if fd is even.
(22)
8

=== PAGE 9 ===
(iv) Cubical Klein Bottles Km,n, Hemicube RP2, and Moore Spaces M(Z/tZ, 1):
• For every cubical Klein bottle Km,n (m, n ≥3), f0 = mn, f1 = 2mn, f2 = mn,
SNF(∂2) = (1mn−1, 2), Lup
1 (Km,n) obeys (22) according to the parity of mn, the unique
primitive harmonic 1-cycle w1 satisfies ∥w1∥2
2 = mn, and the exact torsion product law
holds:


Tors(cokerZ L1(Km,n))


 =


Tors(cokerZ L0(Km,n))


 · det
L2(Km,n)
.
(23)
• For the hemicube real projective plane RP2 = Q3/{±1} (f2 = 3 odd, β1 = 0), SNF(∂2) =
(1, 1, 2), SNF(L0) = (1, 4, 4, 0), SNF(Ldown
1
) = SNF(Lup
1 ) = (1, 1, 4, 03), SNF(L2) = (43),
and SNF(L1) = (46) with det(L1) = 4 · | Tors(coker L0)| · det(L2) = 4096.
• For the cellular Moore space M(Z/tZ, 1) (t ≥2) obtained by attaching a 2-cell wrapping
t times around Cm (m ≥3), SNF(∂2) = (t), SNF(Lup
1 ) = (t2, 0m−1), SNF(L2) = (mt2),
and | Tors(Lup
1 )| · | Tors(L2)| = t2 · (mt2) = t2λ1(Lup
1 ).
Proof. (i) Since B = U−1(Sr ⊕0)V −1 = U1SrV1 with UU1 =
 Ir
0
 and V1V =

Ir
0

, direct
multiplication gives U(BBT )UT = (UU1)Sr(V1V T
1 )Sr(UU1)T = Sr(V1V T
1 )Sr ⊕0p−r and sym-
metrically V T (BT B)V = Sr(UT
1 U1)Sr ⊕0q−r. Because Gcoim := V1V T
1
and Gim := UT
1 U1 are
symmetric positive definite,
| Tors(coker BBT )| = T 2 det(Gcoim),
| Tors(coker BT B)| = T 2 det(Gim).
By cyclic invariance of nonzero eigenvalues, the r nonzero eigenvalues of BBT = U1SrV1V T
1 SrUT
1
coincide with the eigenvalues of SrGcoimSrGim, whose product is det(Sr)2 det(Gcoim) det(Gim) =
T 2 det(Gcoim) det(Gim). Multiplying the two torsion orders gives (T 2 det Gcoim)(T 2 det Gim) =
T 2 Qr
j=1 λj(BBT ) (Lean 4 thm16).
(ii) Because kerZ(Lk) = kerR(Lk)∩Zfk is a saturated sublattice of Zfk, any Z-basis Wk ∈Zfk×βk
extends to a unimodular matrix Q = [Zk | Wk] ∈GLfk(Z).
Since LkWk = 0 and Lk is
symmetric, QT LkQ = (ZT
k LkZk) ⊕0βk, whence | Tors(coker Lk)| = det(ZT
k LkZk) (with det = 1
if rank Lk = 0). Choose an orthogonal matrix O = [P⊥| P0] ∈O(fk) whose columns form
orthonormal bases of (ker Lk)⊥and ker Lk. Then OT Q =
 A 0
C B
 with A = P T
⊥Zk and B = P T
0 Wk,
so | det A| · | det B| = | det(OT Q)| = 1. Since im Wk = im P0, BT B = W T
k P0P T
0 Wk = W T
k Wk,
giving (det A)2 = det(W T
k Wk)−1. Finally, ZT
k LkZk = AT (P T
⊥LkP⊥)A yields det(ZT
k LkZk) =
(det A)2 det(P T
⊥LkP⊥) = det(W T
k Wk)−1 Q
λ>0 λ(Lk), proving (20). Since im(Ldown
k
) ⊥im(Lup
k ),
Q
λ>0 λ(Lk) =
Q
λ>0 λ(Ldown
k
)
Q
λ>0 λ(Lup
k )
, and substituting (19) for ∂k and ∂k+1 gives (21).
(iii) Since ∂d ∈Zfd−1×fd has full column rank r = fd and SNF(∂d) = (1fd−1, 2), we have
V1 = V −1 ∈GLfd(Z), so G := V1V T
1
∈SLfd(Z) is unimodular and M := SfdGSfd (Sfd =
diag(1, . . . , 1, 2)) satisfies det M = (det Sfd)2 det G = 4. Write G =

A b
bT c

; then M ≡
 A 0
0 0

(mod 2). Since G is invertible over F2, rankF2(A) ∈{fd −2, fd −1}, with rankF2(A) = fd −1 ⇐⇒
det A ≡1 (mod 2) (Lean 4 thm17 for the 2 × 2 core). By Cramer’s rule, det A = (G−1)fd,fd =
(V T V )fd,fd = ∥vfd∥2
2, where vfd is the last column of V . From U∂dV = Sfd ⊕0, ∂dvfd ≡0 (mod 2)
with vfd̸ ≡0 (mod 2). Because every (d −1)-cell of the closed connected pseudomanifold M
lies in exactly two d-cells, kerF2(∂d) = spanF2{1fd} is 1-dimensional, forcing vfd ≡1fd (mod 2)
and hence det A ≡∥vfd∥2
2 ≡∥1fd∥2
2 = fd (mod 2). Therefore rankF2(M) = fd −1 when fd is
odd (SNF(M) = (1fd−1, 4)) and rankF2(M) = fd −2 when fd is even (SNF(M) = (1fd−2, 2, 2)),
proving (22).
(iv) On Km,n (vertices (i, j) ∈Zm × Zn, horizontal edges (i, j) →(i + 1, j) for i < m −1 and
(m −1, j) →(0, −j mod n) on the twisted seam, vertical edges (i, j) →(i, j + 1 mod n)), every
vertex has horizontal in-degree 1 and out-degree 1, and every square face contains one positively
oriented and one negatively oriented horizontal edge; hence the indicator vector w1 ∈{0, 1}2mn
of all mn horizontal edges satisfies ∂1w1 = 0, ∂T
2 w1 = 0, gcd(w1) = 1, and ∥w1∥2
2 = mn. Since
β1(Km,n) = 1, W1 = (w1) is a Z-basis of kerZ(L1(Km,n)), so det(W T
1 W1) = mn. By Corollary 6.2
below, | Tors(coker Ldown
1
)| = mn; by Part (iii), | Tors(coker Lup
1 )| = 4 = | Tors(H1(Km,n; Z))|2;
9

=== PAGE 10 ===
and H0(Km,n; Z) ∼= Z is torsion-free. Substituting into (21) cancels both mn and 4 identically
(Lean 4 thm18), yielding (23). The RP2 hemicube and Moore-space formulas follow directly from
Parts (i)–(iii) (verified in Modules M4–M5 and Lean 4 thm20).
6
Boundary Spheres ∂Qd, Non-Circular Path Dirichlet Law, and
d-Tori
We now present completely self-contained, non-circular proofs of the universal connected-graph
edge-down law, the 1D Dirichlet path law, the explicit zero-leakage cross-polytope reduction for
cubical boundary spheres ∂Qd, and d-torus Hodge invariance, resolving every proof-exposition
gap noted in version 1.
Lemma 6.1 (Non-Circular SNF of the 1D Dirichlet Tridiagonal Matrix). For every integer n ≥1,
the n × n Cartan/Dirichlet matrix Dn := tridiag(−1, 2, −1)n×n satisfies det(Dn) = n + 1 and
SNF(Dn) = (1n−1, n + 1).
Proof. Expanding det(Dn) along its last row gives the recurrence det(D1) = 2, det(D2) = 3,
det(Dn+2) = 2 det(Dn+1) −det(Dn), which yields det(Dn) = n + 1 by induction on n (Lean 4
thm04).
Deleting the first column and last row of Dn leaves an (n −1) × (n −1) upper-
triangular submatrix with all diagonal entries equal to −1, hence determinant (−1)n−1 = ±1.
Thus the (n −1)-st determinantal divisor is dn−1(Dn) = 1, forcing s1 = · · · = sn−1 = 1 and
sn = det(Dn) = n + 1.
Corollary 6.2 (Universal Connected-Graph Edge-Down Law). For every finite connected
simple graph G on n ≥2 vertices and m edges with oriented incidence matrix ∂1 ∈Zn×m,
SNF(Ldown
1
(G)) = (1n−2, n, 0m−n+1), and Theorem 5.1(i) with | Tors(coker L(G))| = τ(G) yields
τ(G) · n = Qn−1
j=1 λj(L(G)).
Proof. Since G is connected, ∂1 is totally unimodular of rank r = n −1 (SNF(∂1) = (1n−1, 0)) [6]
with imZ(∂1) = {x ∈Zn : P xi = 0}. Choosing the Z-basis uj = ej+1 −ej (1 ≤j ≤n −1)
for the columns of U1 gives UT
1 U1 = Dn−1, whose SNF is (1n−2, n) by Lemma 6.1. Applying
Theorem 5.1(i) (T = 1) completes the proof without circularity.
Theorem 6.3 (Boundary Sphere ∂Qd, Path Grids, and d-Torus Hodge Invariance).
(i)
Cubical Boundary Sphere ∂Qd ∼= Sd−1 (d ≥2): Deleting the unique top d-cell of Qd
leaves Lk(∂Qd) = Lk(Qd) for 0 ≤k ≤d −2, while Ld−1(∂Qd) = Ldown
d−1 (Qd) is diagonally
congruent over Z to the cross-polytope graph Laplacian L(Kd[K2]), yielding
SNF
Ld−1(∂Qd)
 =



(12, 4, 0)
if d = 2,
1d−1, d −1, 4(d −1), (4d(d −1))d−2, 0

if d ≥3.
(24)
(ii) 1D Paths and 2D Cubical Grids: For Pm (m ≥2), SNF(L0(Pm)) = (1m−1, 0) and
SNF(L1(Pm)) = (1m−2, m); for Pa ×Pb (a, b ≥2), L2(Pa ×Pb) = Da−1 ⊗Ib−1 +Ia−1 ⊗Db−1
is the exact 2D discrete Dirichlet Laplacian.
(iii) Exact d-Torus Hodge Invariance: For every abstract cubical d-torus Td = Cm1 × · · · × Cmd
(d ≥1, mj ≥3) and every 0 ≤k ≤d, up to cell ordering,
Lk(Td) = L
Cm1□· · · □Cmd
⊕(d
k),
(25)
so Tors(cokerZ Lk(Td)) ∼= K(Cm1□· · · □Cmd)⊕(d
k) and nullity(Lk(Td)) = βk(Td) =
d
k
 (with
Euler characteristic Pd
k=0(−1)kd
k
 = 0, Lean 4 thm05).
10

=== PAGE 11 ===
Proof. (i) Orienting each of the 2d facets of Qd coherently with ∂d(Qd) (a diagonal sign matrix
Σ ∈GL2d(Z)) maps Ldown
d−1 (Qd) to L(Kd[K2]) =
 2(d−1)Id−A(Kd)
−A(Kd)
−A(Kd)
2(d−1)Id−A(Kd)

in antipodal
slot-major order (its critical group is a special case of Jacobson, Niedermaier, and Reiner [8]; we
give a direct explicit unimodular diagonalization). Applying Pb =
 Id
0
−Id Id

and Qb =
 Id 0
Id Id

and
transposing gives T2 =
 2(dId−Jd)
0
Id−Jd
2(d−1)Id

. Define the explicit unimodular matrices Ua, Wc ∈
SLd(Z) by
Ua :=
 
1
0T
−1d−1
Id−1
!
,
U−1
a
=
 
1
0T
1d−1
Id−1
!
,
Wc :=



1
0
0T
0
1
−1T
d−2
0
0
Id−2



(with Wc = I2 at d = 2). Then UaJdU−1
a
has first row (d, 1, . . . , 1) and all other rows zero,
and W −1
c
(UaJdU−1
a )Wc has first row (d, 1, 0, . . . , 0) and all other rows zero. Conjugating T2 by
diag(W −1
c
Ua, W −1
c
Ua) decouples with zero leakage (verified in Module M6) into (d −2) identical
2×2 blocks

2d
0
1 2(d−1)

∼Z diag(1, 4d(d−1)) (coordinates {j, d+j} for j = 3, . . . , d) and a single
4 × 4 coupled block on coordinates {1, 2, d + 1, d + 2}:
C4(d) =





0
−2
0
0
0
2d
0
0
−(d −1)
−1
2(d −1)
0
0
1
0
2(d −1)




.
Setting the explicit unimodular matrices L(d), R(d) ∈SL4(Z) (with explicit integer inverses
L(d)−1, R(d)−1)
L(d) =





0
0
0
1
0
0
−1
−1
1
0
0
2
d
1
0
0




,
R(d) =





0
1
2
2
1
0
−2(d −1)
0
0
0
0
1
0
0
1
0




,
direct multiplication (Lean 4 thm19) yields L(d)C4(d)R(d) = diag
1, d −1, 4(d −1), 0
. Merging
the unit pivots proves (24) for both d = 2 and d ≥3.
(ii)–(iii) On Pm, L1(Pm) = Dm−1 has SNF = (1m−2, m) by Lemma 6.1, and SNF(L0(Pm)) =
(1m−1, 0) since Pm is a tree. On the abstract cycle Cm (m ≥3), L0(Cm) = L1(Cm) = L(Cm)
identically, so d-fold iteration of (2) yields (25).
Figure 1: (a) Exact shift-invariant 2-Sylow low-valuation partition of L(Qr) + 2kI2r (r = 1, . . . , 7,
∀k ∈Z; Theorem 3.1(iii)): m0(r) = 2r−1, m1(r) = 2r−2 −2⌊r/2⌋−1, m≥2(r) = 2r−2 + 2⌊r/2⌋−1. (b)
Exact three-branch 2-Sylow valuation spectrum of L(Q4) + 2kI16 (k = 1, . . . , 16, Theorem 4.1(v)).
(c) Homological torsion factor T 2 = | Tors(H1)|2 in Arbitrary-Torsion Gram-Duality Reciprocity
(Theorem 5.1(i)) across Q3, RP2, Klein bottles K3,3, K3,4, and Moore spaces M(Z/tZ, 1).
11

=== PAGE 12 ===
7
Modular Lean 4.36.0 Formalization and Pure-Z/Q Verification
7.1
Standalone modular Lean 4.36.0 formalization (20/20 theorems)
The
standalone
Lean
4.36.0
library
under
lean/CubicalHodge/
(ChainKunneth.lean,
PascalBooleanHypercube.lean, HypercubeLayers.lean, and TorsionGramAndSphere.lean,
zero Mathlib imports, compiled under -DwarningAsError=true) formally proves 20 substantive
theorems audited via lean/AuditAxioms.lean (saved in data/lean_axioms_audit.txt): 0
sorryAx, 0 Lean.ofReduceBool, 0 warnings (1 strictly zero-axiom kernel certificate thm20,
18 purely constructive [propext, Quot.sound] theorems thm01–thm14, thm16–thm19, and 1
[propext, Classical.choice, Quot.sound] theorem thm15). Table 1 lists every theorem and
delimits scope: Lean certifies the inductive combinatorial identities, two-step e2 rank recurrence,
exact 2 × 2 and 4 × 4 matrix conjugations/diagonalizations with explicit integer inverses,
codimension-3 gcd(3, k) divisibility chains, codimension-4 Schur-complement determinants and
valuation sums, and arbitrary-torsion reciprocity cores, while arbitrary-size Euclidean SNFs and
cellular complex assemblies are proved analytically in Sections 2–6 and verified computationally
in Python.
Table 1: Complete Lean 4.36.0 theorem and axiom audit (20/20 public theorems, 0 sorryAx, 0
Lean.ofReduceBool, 0 warnings).
# Module
Theorem Identifier
Formalized Mathematical Core
Axioms
1 ChainKunneth
thm01_kunneth_sign_cancellation
Exact (−1)p−1ab + (−1)pab = 0 (∀p ≥1)
[propext, Quot.sound]
2 ChainKunneth
thm02_hypercube_face_sum_eq_three_pow
Inductive Pd
k=0
d
k

2d−k = 3d (∀d)
[propext, Quot.sound]
3 ChainKunneth
thm03_unimodular_block_recursion_exact
Unimodular block step PAQ = diag(−1, (L + c)(L + c + 2))
[propext, Quot.sound]
4 ChainKunneth
thm04_tridiag_det_induction
Non-circular inductive det(Dn) = n + 1 (∀n)
[propext, Quot.sound]
5 ChainKunneth
thm05_torus_euler_char_zero
Inductive Pd
k=0(−1)kd
k

= 0 (∀d ≥1)
[propext, Quot.sound]
6 PascalBooleanHypercube thm06_pascal_triangularization_Q1
Exact P −1
1
(L(Q1) + cI)P1 =  c −1
0 c+2

[propext, Quot.sound]
7 PascalBooleanHypercube thm07_walsh_hadamard_Q1_and_Q2
Exact Walsh–Hadamard diagonalization on Q1, Q2
[propext, Quot.sound]
8 PascalBooleanHypercube thm08_pascal_mod4_shift_invariance
Shift-invariant T2(2k)T2(2k + 2) mod 4 = 2e2
[propext, Quot.sound]
9 PascalBooleanHypercube thm09_e2_rank_recurrence_closed_form
2-step inductive Rn+1 = 2n −2⌊n/2⌋
[propext, Quot.sound]
10 PascalBooleanHypercube thm10_low_valuation_partition_balance
Exact m0 + m1 + m≥2 = 2r (∀r ≥2)
[propext, Quot.sound]
11 HypercubeLayers
thm11_codim1_and_codim2_exact_blocks
Codim 1–2 matrix product & divisibility chain
[propext, Quot.sound]
12 HypercubeLayers
thm12_codim3_W3_explicit_unimodular_reduction
Explicit 4 × 4 reduction of W3(k) & det = 2k(k + 3)
[propext, Quot.sound]
13 HypercubeLayers
thm13_codim3_gcd_divisibility_and_det_product
Codim-3 gcd(3, k) chain & exact det product
[propext, Quot.sound]
14 HypercubeLayers
thm14_codim4_W4_schur_N2_factorization
Codim-4 det B2(m) & det N2(m) factorization
[propext, Quot.sound]
15 HypercubeLayers
thm15_codim4_2sylow_exponent_sum_balance
3-branch 2-adic valuation sum conservation (r = 4)
[propext, Choice, Quot.sound]
16 TorsionGramAndSphere
thm16_arbitrary_torsion_gram_reciprocity_law
Arbitrary-torsion tuptdn = T 2Λ & det(SGS)
[propext, Quot.sound]
17 TorsionGramAndSphere
thm17_nonorientable_2torsion_parity_determinant diag(1, 2) G diag(1, 2) det 4 & parity criterion
[propext, Quot.sound]
18 TorsionGramAndSphere
thm18_klein_hodge_torsion_cancellation
Klein Km,n cancellation & RP2 46 = 4 · 16 · 64
[propext, Quot.sound]
19 TorsionGramAndSphere
thm19_cross_polytope_C4_explicit_reduction
Explicit L(d)C4(d)R(d) = diag(1, d −1, 4(d −1), 0)
[propext, Quot.sound]
20 TorsionGramAndSphere
thm20_showcase_exact_certificates
Exact Q3, Q4, K3,3, K3,4, RP2, M(Z3) certs
none (0 axioms)
7.2
AST-audited pure-Z/Q Python verifier and showcase table
The
standalone
verifier
scripts/verify_cubical_hodge_v2.py
passes
a
self-AST
au-
dit (nodes=13877, floats=0, bad_imports=0, bad_calls=0, true_divs=0) and certifies
926 exact integer assertions across eight modules (M1–M8, canonical report SHA-256
57d77b69ba76b5691f746df3b5fd57791be55b285c03a616d7c48cc6691beda6),
complemented
by 6/6 passing adversarial suites in tests/test_cubical_hodge_v2.py:
• M1 (95 assertions): chain-complex checks ∂k∂k+1 = 0, literal Künneth equality across 5
products, hypercube shift law for d = 1, . . . , 4, and explicit Bareiss-certified PMQ = R
recursion for r = 0, . . . , 3, c ∈{0, 1, 2, 3, 4, 6}.
• M2 (199 assertions): exact Pascal conjugation P −1
r
(L(Qr) + cI)Pr = Tr(c) and Walsh–
Hadamard diagonalization for r = 1, . . . , 5, c = 0, . . . , 5; odd-shift global SNFs (c ∈{1, 3, 5, 7});
shift-invariant m0(r, k) and m1(r, k) for r = 1, . . . , 7, k = 0, . . . , 5; and 1
2Tr(2k)Tr(2k +2) ≡e2
(mod 2) for r = 1, . . . , 5.
• M3 (265 assertions): closed-form SNFs of L(Q2) + 2kI4 (k ≤24), L(Q3) + 2kI8 (k ≤40) plus
explicit W3(k) matrix reductions (k ≤15), and full Z-SNF of L(Q4) + 2kI16 (k ≤40) plus
explicit W4(k)/2 ∼Z B2 ⊕B2 ⊕R4 decoupling and Sscaled
2
(m) = 4(m −1)m(m + 1)N2(m)
checks (k ≤12).
• M4 (212 assertions): explicit Bareiss-certified unimodular factorizations B = U1SrV1 and
arbitrary-torsion Gram reciprocity across 17 complexes (Q2, Q3, P 2
3 , C2
3, seven Klein bottles
12

=== PAGE 13 ===
Km,n, hemicube RP2, and six Moore spaces M(Z/tZ, 1) for t ∈{2, 3, 4, 5, 6, 7}), plus universal
edge-down SNF across 8 connected graphs.
• M5 (50 assertions): non-orientable top-up parity law, explicit primitive harmonic 1-cycle
∥w1∥2
2 = mn, and Klein product identity (23) across 7 pairs (m, n), plus all five Laplacians of
hemicube RP2.
• M6–M8 (100 assertions): independent construction of ∂Qd (d = 2, 3, 4) and zero-leakage cross-
polytope decoupling (d = 2, . . . , 5), path Dirichlet SNFs (m = 2, . . . , 13), d-torus invariance
(C2
3, C3 × C4, C4 × C5, C3
3), and all 12 showcase rows of Table 2.
Table 2: Exact integral Hodge Smith normal forms verified in Module M8 across Theorems 2.1–6.3.
Hodge Operator
Theorem
Order N
Exact SNF(M) over Z
L1(Q3) [3-cube edges]
Thm. 2.1, 4.1(iii)
12
(16, 83, 243)
L0(Q3) = L(Q3)
Thm. 4.1(iv)
8
(14, 2, 8, 24, 0)
L1(Q4) = (L(Q3) + 2I)⊕4
Thm. 4.1(iv)
32
(116, 24, 248, 1924)
L0(Q4) = L(Q4)
Thm. 4.1(v)
16
(18, 22, 8, 243, 96, 0)
L(Q4) + 2I16 [block of L1(Q5)]
Thm. 4.1(v)
16
(18, 22, 122, 962, 192, 960)
L(Q3) + 4I8 [block of L2(Q5)]
Thm. 4.1(iv)
8
(14, 2, 482, 960)
L3(∂Q4) [3-sphere]
Thm. 6.3(i)
8
(13, 3, 12, 482, 0)
Lup
1 (K3,3) [odd f2 = 9]
Thm. 5.1(iii)–(iv)
18
(18, 4, 09)
Lup
1 (K3,4) [even f2 = 12]
Thm. 5.1(iii)–(iv)
24
(110, 22, 012)
L1(RP2) [hemicube edges]
Thm. 5.1(iv)
6
(46)
L2(RP2) [hemicube faces]
Thm. 5.1(iv)
3
(43)
L1(C3 × C4) [2-torus]
Thm. 6.3(iii)
24
(114, 54, 352, 4202, 02)
7.3
Open Problems and Reproducibility
Three natural problems remain open: (1) characterizing the complete 2-Sylow valuation profile
of L(Qr) + 2kI2r at higher levels v2 ≥2 for arbitrary r ≥5 (extending Theorem 3.1(iii) and
Theorem 4.1(v) beyond r = 4); (2) determining closed-form SNFs of the separated up/down
Laplacians Lup
k (Qd) and Ldown
k
(Qd) in intermediate dimensions 1 ≤k ≤d −2; and (3) extending
the non-orientable Z/2Z parity law (22) to higher-torsion p-pseudomanifolds and lens spaces
L(p, q) with SNF(∂d) = (1fd−1, p).
All code, Lean 4.36.0 sources, exact verification JSON, and figure generators are openly
archived under MIT / CC-BY-4.0 / CC0-1.0 at https://github.com/lluiseriksson/
cubical-hodge-snf-torsion-v2.
Research prototyping, symbolic verification, Lean 4 for-
malization, and manuscript preparation were assisted by Google Antigravity; all proofs and
certificates were audited by the author.
References
[1] Hua Bai. On the critical group of the n-cube. Linear Algebra and its Applications, 369:251–261,
2003.
[2] Andries E. Brouwer and Willem H. Haemers. Spectra of Graphs. Springer, New York, 2012.
[3] Art M. Duval, Caroline J. Klivans, and Jeremy L. Martin. Simplicial matrix-tree theorems.
Transactions of the American Mathematical Society, 361(11):6073–6114, 2009.
[4] Art M. Duval, Caroline J. Klivans, and Jeremy L. Martin. Critical groups of simplicial
complexes. Annals of Combinatorics, 17(1):53–70, 2013.
[5] Beno Eckmann. Harmonische Funktionen und Randwertaufgaben in einem Komplex. Com-
mentarii Mathematici Helvetici, 17:240–255, 1944.
13

=== PAGE 14 ===
[6] Jerrold W. Grossman, Devadatta M. Kulkarni, and Irwin E. Schochetman. On the minors
of an incidence matrix and its Smith normal form. Linear Algebra and its Applications,
218:213–224, 1995.
[7] Danijela Horak and Jürgen Jost. Spectra of combinatorial Laplace operators on simplicial
complexes. Advances in Mathematics, 244:303–336, 2013.
[8] Brian Jacobson, Andrew Niedermaier, and Victor Reiner. Critical groups for complete
multipartite graphs and Cartesian products of complete graphs. Journal of Graph Theory,
44(3):231–250, 2003.
[9] Tomasz Kaczynski, Konstantin Mischaikow, and Marian Mrozek. Computational Homology,
volume 157 of Applied Mathematical Sciences. Springer, New York, 2004.
[10] Dino Lorenzini. Smith normal form and Laplacians. Journal of Combinatorial Theory, Series
B, 98(6):1271–1300, 2008.
[11] Morris Newman. Integral Matrices. Academic Press, New York, 1972.
14
