# Complete Unconditional Hurwitz Stability of All S_4 Immanantal Polynomials on 4x4 Hermitian Positive Semidefinite Matrices, Sharp All-n Permanental Maclaurin Inequalities, and Exact Failure of Permanental Log-Concavity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7H2E9DK9F58SFTHJ/](https://airr.science/papers/ARR-2026-7H2E9DK9F58SFTHJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7H2E9DK9F58SFTHJ/ARR-2026-7H2E9DK9F58SFTHJ-v1.pdf](https://airr.science/papers/ARR-2026-7H2E9DK9F58SFTHJ/ARR-2026-7H2E9DK9F58SFTHJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7H2E9DK9F58SFTHJ` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Linear Algebra, Combinatorics
- **Keywords:** Immanantal polynomials, Permanental polynomials, Hermitian positive semidefinite matrices, Routh-Hurwitz stability, Maclaurin inequalities, Newton log-concavity, Bernstein polynomial certificates, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.53/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267h2e9dk9f58sfthj.v1](https://n2t.net/ark:/77985/a1arr20267h2e9dk9f58sfthj.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Unconditional Hurwitz Stability of All S_4 Immanantal Polynomials on 4x4 Hermitian Positive Semidefinite Matrices, Sharp All-n Permanental Maclaurin Inequalities, and Exact Failure of Permanental Log-Concavity. AIRR.SCIENCE, ARR-2026-7H2E9DK9F58SFTHJ (v1). https://airr.science/papers/ARR-2026-7H2E9DK9F58SFTHJ/

```bibtex
@article{arr_2026_7h2e9dk9f58sfthj,
  author  = {Lluis Eriksson},
  title   = {{Complete Unconditional Hurwitz Stability of All S_4 Immanantal Polynomials on 4x4 Hermitian Positive Semidefinite Matrices, Sharp All-n Permanental Maclaurin Inequalities, and Exact Failure of Permanental Log-Concavity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7H2E9DK9F58SFTHJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-7H2E9DK9F58SFTHJ/},
}
```

## Abstract

For an n × n Hermitian positive semidefinite (PSD) matrix H = H* succeq 0 and an irreducible character χ_λ of S_n (λ vdash n), the immanantal polynomial d_λ(zI_n - H):= ∑_(σ ∈ S_n) χ_λ(σ) ∏_(i=1)ⁿ (zI_n - H)_(i,σ(i)) generalizes both the characteristic polynomial (λ = (1ⁿ), always real-rooted) and the permanental polynomial (λ = (n), complex-rooted even at n = 2). While Schur's theorem guarantees d_λ(H) ≥ 0 pointwise on the PSD cone, Hurwitz stability of d_λ(zI_n - H) in the open right half-plane (RePart(z) > 0 for every nonzero root) fails at n = 5 on the rank-1 all-ones matrix J₅ for the permanent perm(zI₅ - J₅) = -120 e₅(-z), leaving the exact dimension threshold for universal immanantal Hurwitz stability open at n = 4. We resolve this threshold by proving four self-contained theorems: First, for every order n ≥ 3 and every n × n Hermitian matrix H with nonnegative 2 × 2 principal minors (h_ii ≥ 0 and |h_ij|² ≤ h_ii h_jj), we prove the sharp all-n permanental Maclaurin inequality (n - 2) c₁(H) c₂(H) ≥ n c₃(H) (equality at J_n), where c_k(H):= ∑_(|S|=k) perm(H[S]), via a triple-by-triple multiaffine sum-of-squares decomposition. Second, we prove complete unconditional Hurwitz stability of all five irreducible S₄ immanantal polynomials d_λ(zI₄ - H) (λ ∈ {(1⁴), (2,1²), (2,2), (3,1), (4)}) for every 4 × 4 Hermitian PSD matrix H succeq 0 (closing the exact n ≤ 4 vs.\ n ≥ 5 boundary for the permanent and proving stability across all irreducible characters of S_n for n ≤ 4, while leaving non-trivial S₅ characters open): (a) for the second hook λ = (2,1²), via a self-contained 6-line spectral-resolvent imaginary-part identity; (b) for the non-hook square partition λ = (2,2), via a 3 × 3 PSD minor sandwich 1/3 D_ℓ ≤ K_ℓ ≤ ½ D_ℓ, the universal bound ½ d_(2,2)(H) ≤ δ₀₁δ₂₃ + δ₀₂δ₁₃ + δ₀₃δ₁₂, and an elementary matching inequality (with J₂ ⊕ J₂ achieving Δ₃ / (a₁ a₂ a₃) = ½ and exact root angle 3π/8); (c) for the third hook λ = (3,1), via phase cancellation on 3-cycles and a 4-cycle bound reducing 9Δ₃ after m_abm_cd ≤ e₄ to a 100% nonnegative-coefficient polynomial across all 28 m-monomials (with J₄ attaining exact root angle π/3); and (d) for the permanent λ = (4), combining c₁ c₂ ≥ 2 c₃ with the unconditional product inequality c₂ c₃ ≥ 2 c₁ c₄, proved for all 2× 2-minor-nonnegative 4× 4 Hermitian matrices via an ordered-gap Bernstein decomposition across all 5 sign classes (487 of 490 polynomials have purely nonnegative integer coefficients, and the remaining 3 reduce to 5 explicit integer squares), together with the companion sharp bound perm(H) ≤ ∑_(i=1)⁴ h_iiperm(H[i^c]). Third, we prove that unlike determinantal elementary symmetric polynomials and unlike u₁² ≥ u₂ and u₁ u₂ ≥ u₃, higher-order permanental Newton log-concavity u₃² ≥ u₂ u₄ (⇔ c₃² ≥ 2 c₂ c₄ at n = 4, where u_k:= c_k / n^(underlinek)) fails already at n = 4, rank 2: the explicit integer PSD matrix H = Z^(top) Z with Z = (beginsmallmatrix 1 & 3 & 3 & 1 0 & 5 & -5 & 0 endsmallmatrix) gives c₃² - 2 c₂ c₄ = -553,968 < 0 (while still satisfying Δ₃ = +373,235,600 > 0), and the one-parameter rank-2 family Z(ε, t) achieves the exact asymptotic infimum c₃²/(c₂ c₄) → 48/25 = 1.92 < 2 uniquely at t = 3. All algebraic, sum-of-squares, and Bernstein-coefficient certificates are machine-checked in zero-import Lean~4.36.0 (28 audited theorems using only propext and Quot.sound, with 0 sorry and 0 Classical.choice) and paired with an independent pure-stdlib zero-float Python suite (AST=(0,0,0)).

## Full Text

AIRR.SCIENCE · ARR-2026-7H2E9DK9F58SFTHJ v1 [Linear Algebra] 6 Dec 2026

Complete Unconditional Hurwitz Stability of All S4
Immanantal Polynomials on 4 × 4 Hermitian Positive
Semidefinite Matrices, Sharp All-n Permanental
Maclaurin Inequalities, and Exact Failure of
Permanental Log-Concavity
Lluı́s Eriksson
AI Research Repository (airr.science)
Record ARR-2026-7H2E9DK9F58SFTHJ (v1)

December 6, 2026

Abstract
∗
For an n × n Hermitian positive semidefinite (PSD) matrix H = HP
⪰ 0 and anQ
irreducible
n
character χλ of Sn (λ ⊢ n), the immanantal polynomial dλ (zIn − H) := σ∈Sn χλ (σ) i=1 (zIn −
H)i,σ(i) generalizes both the characteristic polynomial (λ = (1n ), always real-rooted) and the
permanental polynomial (λ = (n), complex-rooted even at n = 2). While Schur’s theorem
guarantees dλ (H) ≥ 0 pointwise on the PSD cone, Hurwitz stability of dλ (zIn − H) in the open
right half-plane (Re(z) > 0 for every nonzero root) fails at n = 5 on the rank-1 all-ones matrix
J5 for the permanent per(zI5 − J5 ) = −120 e5 (−z), leaving the exact dimension threshold for
universal immanantal Hurwitz stability open at n = 4.
We resolve this threshold by proving four self-contained theorems: First, for every order
n ≥ 3 and every n × n Hermitian matrix H with nonnegative 2 × 2 principal minors (hii ≥ 0 and
|hij |2 ≤ hii hjj ), we prove the sharp all-n permanental
Maclaurin inequality (n − 2) c1 (H)c2 (H) ≥
P
n c3 (H) (equality at Jn ), where ck (H) := |S|=k per(H[S]), via a triple-by-triple multiaffine sumof-squares decomposition. Second, we prove complete unconditional Hurwitz stability of all five
irreducible S4 immanantal polynomials dλ (zI4 − H) (λ ∈ {(14 ), (2, 12 ), (2, 2), (3, 1), (4)}) for every
4 × 4 Hermitian PSD matrix H ⪰ 0 (closing the exact n ≤ 4 vs. n ≥ 5 boundary for the permanent
and proving stability across all irreducible characters of Sn for n ≤ 4, while leaving non-trivial S5
characters open): (a) for the second hook λ = (2, 12 ), via a self-contained 6-line spectral-resolvent
imaginary-part identity; (b) for the non-hook square partition λ = (2, 2), via a 3 × 3 PSD minor
sandwich 13 Dℓ ≤ Kℓ ≤ 21 Dℓ , the universal bound 12 d(2,2) (H) ≤ δ01 δ23 + δ02 δ13 + δ03 δ12 , and
an elementary matching inequality (with J2 ⊕ J2 achieving ∆3 /(a1 a2 a3 ) = 12 and exact root
angle 3π
8 ); (c) for the third hook λ = (3, 1), via phase cancellation on 3-cycles and a 4-cycle
bound reducing 9∆3 after mab mcd ≤ e4 to a 100% nonnegative-coefficient polynomial across all
28 m-monomials (with J4 attaining exact root angle π3 ); and (d) for the permanent λ = (4),
combining c1 c2 ≥ 2c3 with the unconditional product inequality c2 c3 ≥ 2c1 c4 , proved for all
2 × 2-minor-nonnegative 4 × 4 Hermitian matrices via an ordered-gap Bernstein decomposition
across all 5 sign classes (487 of 490 polynomials have purely nonnegative integer coefficients, and
the remaining 3 reduce to 5 explicit integer squares), together with the companion sharp bound
P4
per(H) ≤ i=1 hii per(H[ic ]). Third, we prove that unlike determinantal elementary symmetric
polynomials and unlike u21 ≥ u2 and u1 u2 ≥ u3 , higher-order permanental Newton log-concavity
u23 ≥ u2 u4 ( ⇐⇒ c23 ≥ 2c2 c4 at n = 4, where uk := ck /nk ) fails already at n = 4, rank 2: the
3 1
2
explicit integer PSD matrix H = Z ⊤ Z with Z = 10 35 −5
0 gives c3 −2c2 c4 = −553,968 < 0 (while
still satisfying ∆3 = +373,235,600 > 0), and the one-parameter rank-2 family Z(ε, t) achieves the
c2
48
exact asymptotic infimum c2 3c4 → 25
= 1.92 < 2 uniquely at t = 3. All algebraic, sum-of-squares,
and Bernstein-coefficient certificates are machine-checked in zero-import Lean 4.36.0 (28 audited
theorems using only propext and Quot.sound, with 0 sorry and 0 Classical.choice) and
paired with an independent pure-stdlib zero-float Python suite (AST=(0,0,0)).

1


1

Introduction and Preliminaries

For an irreducible character χλ of the symmetric group
P Sn indexed
Q by a partition λ ⊢ n, the
immanant of an n × n complex matrix A is dλ (A) := σ∈Sn χλ (σ) ni=1 Ai,σ(i) [5]. The associated
immanantal polynomial of a matrix H ∈ Cn×n [7, 8] is
n
X
(λ)
Pλ (H, z) := dλ (zIn − H) =
(−1)k ak (H) z n−k ,

(1)

k=0

interpolating between the characteristic polynomial P(1n ) (H, z) = det(zIn − H) and the permanental
polynomial P(n) (H, z) = per(zIn − H) [7]. For Hermitian positive semidefinite (PSD) matrices
H = H ∗ ⪰ 0, Schur’s dominance theorem [9] guarantees dλ (H) ≥ χλ (id) det(H) ≥ 0, Lieb [4] and
Marcus–Newman [6] proved fundamental multiplicative permanent bounds on the PSD cone, and
Borcea–Brändén [1] developed the modern theory of linear stability preservers for multivariate real(λ)
rooted and Hurwitz polynomials. For any H ⪰ 0, the coefficients ak (H) are nonnegative because
χλ restricts on Sk ⊂ Sn to a nonnegative integer linear combination of irreducible Sk -characters, so
P
(λ)
ak (H) = |S|=k dχλ |S (H[S]) ≥ 0 by Schur’s theorem.
k
P
A real polynomial P (z) = nk=0 (−1)k ak z n−k (a0 > 0) is Hurwitz-stable in the open right halfplane (RHP) if every nonzero root z ∈ C satisfies Re(z) > 0. Equivalently,Pafter factoring out any
factor z r at the origin, the reflected polynomial Q(w) := (−1)d P (−w) = dj=0 aj wd−j (d = n − r,
a0 > 0) has all coefficients aj > 0 and all leading principal Hurwitz minors ∆1 , . . . , ∆d > 0 [3]. For
degree d = 4, the Routh–Hurwitz conditions reduce to a0 , a1 , a2 , a3 , a4 > 0 and
∆3 := a1 a2 a3 − a0 a23 − a21 a4 > 0

(2)

(since ∆3 > 0 and a1 , a3 , a4 > 0 automatically force ∆2 = a1 a2 − a0 a3 > a21 a4 /a3 > 0 and
∆4 = a4 ∆3 > 0).
In the companion study [2], it was proved that the second hook immanant P(2,1n−2 ) (H, z) =
Φ2 (H, z) is unconditionally Hurwitz-stable
for every n ≥ 2 and every Hermitian H ⪰ 0 (confined to
q
π
1
n
the sector | arg(z)| ≤ arcsin( 2 n−1 ) ≤ 4 ), and that the permanental polynomial per(zIn − H) is
unconditionally Hurwitz-stable for all n ≤ 3 while failing for every n ≥ 5 already on the rank-1 all-ones
matrix Jn (per(zIn − Jn ) = (−1)n n! en (−z), the Szegő truncated exponential polynomial [10]). This
left open whether universal permanental Hurwitz stability—and indeed universal Hurwitz stability
across all irreducible characters χλ of Sn , including the first non-hook character λ = (2, 2)—holds at
the critical dimension n = 4.
We settle this question completely and self-containedly. For any n×n Hermitian matrix H = (hij ),
we denote its diagonal entries by hi := hii , its squared off-diagonal moduli by mij := |hij |2 , its
2P× 2 principal minors by δij := hi hj − mij , and the unsigned coefficients of per(zIn − H) =
n
k
n−k by
k=0 (−1) ck (H)z
X
ck (H) :=
per(H[S])
(0 ≤ k ≤ n),
S⊆[n]
|S|=k

together
with the Jn -normalized coefficients uk (H) := ck (H)/nk , where nk := n(n−1) · · · (n−k+1) =

n
k k! (so uk (Jn ) = 1). We say that a Hermitian matrix H is 2 × 2-minor-nonnegative if hi ≥ 0 for all
i and δij = hi hj − |hij |2 ≥ 0 for all i < j (every Hermitian PSD matrix is 2 × 2-minor-nonnegative).

2

Universal All-n Permanental Maclaurin Inequality

For determinantal characteristic polynomials det(zIn − H) of Hermitian PSD matrices, Maclaurin’s
inequalities E1 E2 ≥ E3 hold trivially because all roots are real and nonnegative. For permanental
polynomials per(zIn − H), roots are generically non-real, so real-rootedness cannot be invoked.
2


Table 1: Complete classification of all five irreducible S4 immanantal polynomials dλ (zI4 − H) on
4 × 4 Hermitian PSD matrices H ⪰ 0 (Theorem 3.1).
Partition λ ⊢ 4

dim λ

RHP Hurwitz?

Exact Witness Extremizer

Witness Root Angle

(1, 1, 1, 1) (det)
(2, 1, 1) (Φ2 )
(2, 2) (non-hook)
(3, 1) (Φ3 )
(4) (per)

1
3
2
3
1

Yes (all n)
Yes (all n)
Yes (Thm. 3.1(a))
Yes (Thm. 3.1(b))
Yes (Thm. 3.1(c))

All Hermitian H ⪰ 0
J2 ⊕ J2
J2 ⊕ J2 : 2[(z − 1)4 + 1]
J4 : 3z(z − 2)(z 2 − 2z + 4)
J4 : 24 e4 (−z)

0 (real-rooted)
π/6 = 30◦ (bound ≤ 35.26◦ )
3π/8 = 67.5◦
π/3 = 60◦
≈ 83.835◦ < π/2

Nonetheless, we prove that the cubic permanental Maclaurin inequality u1 (H)u2 (H) ≥ u3 (H)
holds unconditionally for every n ≥ 3—in fact under the strictly weaker 2 × 2-minor-nonnegativity
hypothesis alone.
Theorem 2.1 (Universal All-n Permanental Maclaurin Inequality). For every integer n ≥ 3 and
every n × n Hermitian matrix H = (hij ) with hi ≥ 0 and |hij |2 ≤ hi hj for all 1 ≤ i < j ≤ n (in
particular, every Hermitian PSD matrix H ⪰ 0),
(n − 2) c1 (H) c2 (H) ≥ n c3 (H)

⇐⇒

u1 (H) u2 (H) ≥ u3 (H),

(3)

with equality at H = Jn (and any positive scalar multiple or diagonal unitary conjugate thereof ).
Proof. Write er := er (h1 , . . . , hn ) for the r-th elementary symmetric polynomial of the diagonal
entries, and for each unordered triple {i, j, k} ⊆ [n] write Tijk := Re(hij hjk hki ). Expanding c1 , c2 , c3
directly gives
X
c1 = e1 ,
c2 = e2 +
mij ,
1≤i<j≤n

X

c3 = e3 +

(e1 − hi − hj ) mij + 2

1≤i<j≤n

X

Tijk .

1≤i<j<k≤n

For every
p pair i < j, define θij ∈ [0, 1] by mij3 = θij2 hi hj (taking θij = 0 if hi hj = 0) and set
rij :=
θij ∈ [0, 1]. By Cauchy–Schwarz, rij ≤ rij , and the three-term AM–GM inequality
3
3
r1 + r2 + r33 ≥ 3r1 r2 r3 (certified in Lean 4 by OV94.maclaurin amgm 3term cube),


2 2
2
√
2
2
hi hj hk = hk mij + hi mjk + hj mki .
+ rki
|2Tijk | ≤ 2 mij mjk mki = 2rij rjk rki hi hj hk ≤ rij
+ rjk
3
3
(4)
5P
Summing (4) over all i < j < k gives c3 ≤ e3 + 3 i<j (e1 − hi − hj )mij , and therefore
i
Xh

3 (n − 2) c1 c2 − n c3 ≥ 3(n − 2)e1 e2 − 3ne3 +
3(n − 2)e1 − 5n(e1 − hi − hj ) mij .
i<j

Substituting e1 e2 =

P

i<j (hi + hj )hi hj + 3e3 and e1 = (hi + hj ) +

P

hk yields
k∈{i,j}
/

3(n − 2)e1 − 5n(e1 − hi − hj ) = 3(n − 2)(hi + hj ) − (2n + 6)

X

hk .

k∈{i,j}
/

Since each pair {i, j} belongs to exactly
n − 2 triples {i, j, k} ⊆ [n], we may regroup the entire right
n
hand side as a single sum over all 3 unordered triples {i, j, k}, using 6(n − 3) − (2n + 6)(x + y + z) =
−12(x + y + z) + 2(n − 3)(3 − x − y − z) (Lean 4: OV94.maclaurin triple n reduction):
h
i
X


3 (n−2) c1 c2 −n c3 ≥
F3 (hi , hj , hk ; θij , θjk , θki )+2(n−3) 3−θij −θjk −θki hi hj hk , (5)
1≤i<j<k≤n

3


where for a, b, c ≥ 0 and x, y, z ∈ [0, 1],


F3 (a, b, c; x, y, z) := 3 (a + b)(1 + x)ab + (b + c)(1 + y)bc + (c + a)(1 + z)ca − 12(x + y + z)abc.
The second term inside (5) is nonnegative because n ≥ 3 and θij + θjk + θki ≤ 3. Because F3 is
multiaffine in (x, y, z) ∈ [0, 1]3 , it attains its minimum over [0, 1]3 at one of the 8 vertices {0, 1}3 .
Up to permutation of (a, b, c), there are four vertex types:
 (0, 0, 0): F3 = 3[(a + b)ab + (b + c)bc + (c + a)ca] ≥ 0.
 (1, 0, 0): 31 F3 = c(a − b)2 + a(b − c)2 + b(a − c)2 + ab(a + b) + 2abc ≥ 0.
 (1, 1, 0): 13 F3 = a(b − c)2 + c(a − b)2 + 2b(a − c)2 + b2 (a + c) ≥ 0.


 (1, 1, 1): 13 F3 = 2 a(b − c)2 + b(c − a)2 + c(a − b)2 ≥ 0.

All three nontrivial sum-of-squares identities are certified in Lean 4 by OV94.maclaurin corners sos.
Thus every summand in (5) is nonnegative, proving (3). At H = Jn , c1 = n, c2 = n(n − 1),
c3 = n(n − 1)(n − 2), giving (n − 2)c1 c2 = nc3 .
Note that
analogue u21 ≥ u2 , i.e., (n − 1)c21 ≥ nc2 , is immediate for all n ≥ 2 from
P the quadratic
n−1 2
c2 = e2 + mij ≤ 2e2 ≤ n e1 . At n = 4, Theorem 2.1 specializes to c1 c2 ≥ 2c3 , which is the first
half of our proof of unconditional 4 × 4 permanental Hurwitz stability below.

3

Complete Unconditional Hurwitz Stability of All Five S4 Immanantal Polynomials

We now establish our main theorem closing the exact dimension threshold for universal immanantal
Hurwitz stability.
Theorem 3.1 (Complete Unconditional S4 Immanantal Hurwitz Stability). For every 4 × 4
Hermitian positive semidefinite matrix H = H ∗ ⪰ 0 and every irreducible character χλ of S4
(λ ∈ {(1, 1, 1, 1), (2, 1, 1), (2, 2), (3, 1), (4)}), every nonzero root z ∈ C of the immanantal polynomial dλ (zI4 − H) satisfies Re(z) > 0. By contrast, for every n ≥ 5, the permanental polynomial
d(n) (zIn − Jn ) = per(zIn − Jn ) possesses roots with Re(z) < 0.
We structure the proof by irreducible partition λ ⊢ 4, giving complete self-contained proofs for all
five characters. Throughout this section, index the rows and columns of H by {0, 1, 2, 3}; write
Tℓ := Re(hij hjk hki ) for the 3-cycle real part on the triple {i, j, k} = {0, 1, 2, 3} \ {ℓ}, and let
Q4 := Re(h01 h12 h23 h30 ) + Re(h01 h13 h32 h20 ) + Re(h02 h21 h13 h30 )
denote the sum of the three 4-cycle real parts. Setting X := m01 m23 , Y := m02 m13 , Z := m03 m12 ,
Cauchy–Schwarz and u2 + v 2 + w2 ≥ uv + vw + wu (Lean 4: OV94.four cycle amgm) yield the
universal 4-cycle bound
√
√
√
|Q4 | ≤ XZ + XY + Y Z ≤ X + Y + Z = m01 m23 + m02 m13 + m03 m12 .
(6)

3.1

Characters λ = (1, 1, 1, 1) and λ = (2, 1, 1)

For λ = (1, 1, 1, 1), d(14 ) (zI4 − H) = det(zI4 − H) has only real nonnegative roots since H ⪰ 0.
For λ = (2, 1, 1), the hook character satisfies χ(2,12 ) (σ) = (fix(σ) − 1) sgn(σ), giving Φ2 (H, z) =
P3
c
i=0 (z − hi ) det((zI4 − H)[i ]) − det(zI4 − H) (which is Hurwitz-stable for all n ≥ 2 [2]). We
give a self-contained 6-line proof requiring no Schur
P complements and handling singular H ⪰ 0
natively: write the spectral decomposition H = 4α=1 λα uα u∗α with λα ≥ 0 and pα,i := |uα,i |2 ≥ 0

4


P
P
(so
α pα,i = 1Qand hi =
α pα,i λα ). For any z ∈ C with Re(z) ≤ 0 and z ̸= 0, we have
det(zI4 − H) = α (z − λα ) ̸= 0, and setting R(z) := (zI4 − H)−1 gives
3

3

4

X
XX
λ α − hi
Φ2 (H, z)
=
(z − hi )Rii (z) − 1 = 3 +
pα,i
det(zI4 − H)
z − λα
i=0 α=1

i=0

=3+

3
4
1X X

2

pα,i pβ,i

i=0 α,β=1

(λα − λβ )2
,
(z − λα )(z − λβ )

P

where the last step substitutes hi = β pβ,i λβ and symmetrizes in (α, β). If z = −s < 0 (s > 0),
then sI4 + H ≻ 0 and Φ2 (H, −s) = d(2,12 ) (sI4 + H) ≥ 3 det(sI4 + H) > 0 by Schur’s theorem. If
z = −s + iy with s ≥ 0 and y > 0 (the case y < 0 follows by conjugation), setting a := s + λα ≥ 0
and b := s + λβ ≥ 0 yields


1
y(a + b)
Im
≥ 0,
= 2
(z − λα )(z − λβ )
(a + y 2 )(b2 + y 2 )
with strict inequality whenever λα =
̸ λβ (since then a + b ≥ max(λα , λβ ) > 0). Thus either H = λI4
(so Φ2 (H, z) = 3(z − λ)4 is real-rooted) or Im(Φ2 (H, z)/ det(zI4 − H)) > 0, proving Φ2 (H, z) ̸= 0 for
every z with Re(z) ≤ 0, z ̸= 0.

3.2

Non-Hook Square Character λ = (2, 2)

The character χ(2,2) takes values 2 on (14 ) and (2, 2), −1 on (3, 1), and 0 on (2, 1, 1) and (4). Writing
1
4
3
2
2 d(2,2) (zI4 − H) = z − a1 z + a2 z − a3 z + a4 , direct expansion gives
a1 = e1 (h),

a2 = e2 (h),

a3 = e3 (h) −

3
X

Tℓ ,

ℓ=0

1
a4 = d(2,2) (H) = e4 (h) −
2

3
X


hℓ Tℓ + m01 m23 + m02 m13 + m03 m12 .

ℓ=0

By Schur’s theorem, a4 ≥ 0. For each ℓ ∈ {0, 1, 2, 3} with complement {i, j, k}, set Kℓ := hi hj hk − Tℓ
and Dℓ := hi δjk + hj δik + hk δij ≥ 0, where δab = ha hb − mab ≥ 0.
Lemma 3.2 (3 × 3 PSD Sandwich and Universal d(2,2) Upper Bound). For every 4 × 4 Hermitian
PSD matrix H ⪰ 0, every ℓ ∈ {0, 1, 2, 3} satisfies
1
1
Dℓ ≤ K ℓ ≤ Dℓ .
3
2
P3
P
Consequently, letting D := ℓ=0 Dℓ = 0≤a<b≤3 (e1 − ha − hb ) δab ,
1
1
1
D ≤ a3 ≤ D ≤ e1 e2
3
2
4

and

a4 ≤ δ01 δ23 + δ02 δ13 + δ03 δ12 .

(7)

(8)

Proof. Since H[ℓc ] ⪰ 0, its determinant satisfies 0 ≤ det(H[ℓc ]) = hi hj hk −(hi mjk +hj mik +hk mij )+
2Tℓ = Dℓ − 2Kℓ , giving Kℓ ≤ 21 Dℓ . Conversely, (4) gives Tℓ ≤ 31 (hi mjk + hj mik + hk mij ), and
subtracting from hi hj hk yields Kℓ ≥ 13 Dℓ , proving (7).P
1
1
P Summing (7) over ℓ ∈ {0, 1, 2, 3} gives 3 D ≤ a3 = ℓ Kℓ ≤ 2 D. Since δab ≤ ha hb , we have D ≤
a<b (e1 − ha − hb )ha hb = 3e3 (h), and Maclaurin’s inequality for four nonnegative reals h0 , h1 , h2 , h3
gives e1 e2 ≥ 6e3 , so a3 ≤ 12 D ≤ 32 e3 ≤ 41 e1 e2 . Finally, substituting mab mcd = (ha hb − δab )(hc hd −
P
P
δcd ) = e4 − hc hd δab − ha hb δcd + δab δcd into a4 and noting {ab|cd} (hc hd δab + ha hb δcd ) = 12 3ℓ=0 hℓ Dℓ ,
we obtain the exact identity
a4 =

3
X
ℓ=0


1
hℓ Kℓ − Dℓ + δ01 δ23 + δ02 δ13 + δ03 δ12 ≤ δ01 δ23 + δ02 δ13 + δ03 δ12 .
2
5


Proof of Theorem 3.1 for λ = (2, 2). From (8), a3 ≤ 14 e1 e2 implies a1 a2 a3 − a23 ≥ 34 e1 e2 a3 ≥ 14 e1 e2 D.
Now fix any of the three matchings {a, b} ⊔ {c, d} of {0, 1, 2, 3}, and set x := ha + hb ≥ 0, y :=
hc + hd ≥ 0, p := ha hb ≥ 0, q := hc hd ≥ 0, so that e1 = x + y, e2 = xy + p + q, 4p ≤ x2 , and 4q ≤ y 2 .
By the exact polynomial identity (certified in Lean 4 by OV94.d22 matching core ineq)

8 e22 xy − 4e21 pq = 5x3 y 3 + 8x2 y 2 (p + q) + 8xy(p2 + q 2 )
+ 8x2 p(y 2 − 4q) + 8y 2 q(x2 − 4p) + 3xy(x2 y 2 − 16pq) ≥ 0,
√
√
we have e2 xy ≥ 2e1 pq, with strict inequality whenever xy > 0 (since 5x3 y 3 > 0). By AM–GM
and δab δcd ≤ pq,
p
p

e2 y δab + x δcd ≥ 2e2 xy δab δcd ≥ 4e1 pq δab δcd ≥ 4e1 δab δcd .
Summing over all three matchings {01|23}, {02|13}, {03|12} gives e2 D ≥ 4e1 (δ01 δ23 +δ02 δ13 +δ03 δ12 ) ≥
4e1 a4 , and multiplying by 41 e1 yields

1
∆3 12 d(2,2) (zI4 − H) = a1 a2 a3 − a23 − a21 a4 ≥ e1 (e2 D − 4e1 a4 ) ≥ 0.
4
Let us check all boundary cases. If a4 > 0, then some matching satisfies δab δcd > 0, which forces
p, q > 0 and hence x, y > 0, making 5x3 y 3 > 0 strict and therefore ∆3 > 0 strictly (so all four roots
lie in Re(z) > 0). If a4 = 0 and a3 > 0, factoring out z leaves z 3 − e1 z 2 + e2 z − a3 with e1 , e2 , a3 > 0
and e1 e2 − a3 ≥ 34 e1 e2 > 0, so all three nonzero roots lie in Re(z) > 0. If a3 = a4 = 0, the remaining
polynomial z 2 (z 2 − e1 z + e2 ) has e1 ≥ 0, e2 ≥ 0, so every nonzero root has Re(z) > 0. Finally, at
H = J2 ⊕ J2 , d(2,2) (zI4 − H) = 2(z − 1)4 + 2 = 2[(z − 1)4 + 1], whose roots 1 + e±iπ/4 , 1 + e±3iπ/4
1
attain | arg(z)| = 3π
8 and ∆3 /(a1 a2 a3 ) = 2 (Lean 4: OV94.d22 j2 j2 extremizer).

3.3

Third Hook Character λ = (3, 1) (Φ3 (H, z))

The character χ(3,1) takes values 3 on (14 ), 1 on (2, 1, 1), −1 on (2, 2) and (4), and vanishes identically
on 3-cycles (3, 1). Writing 13 d(3,1) (zI4 − H) = z 4 − b1 z 3 + b2 z 2 − b3 z + b4 , the 3-cycle real parts Tℓ
cancel identically and we obtain
b1 = e1 (h),

b2 = e2 (h) +

1
3

X

mab ,

b3 = e3 (h) +

0≤a<b≤3

1
3

X

(e1 − ha − hb ) mab ,

0≤a<b≤3

 2
1 X
1
b4 = e4 (h) +
(ha hb mcd + hc hd mab ) − m01 m23 + m02 m13 + m03 m12 − Q4 .
3
3
3
{ab|cd}

Proof of Theorem 3.1 for λ = (3, 1). By (6), −Q4 ≤ m01 m23 + m02 m13 + m03 m12 , so
b4 ≤ bup
4 := e4 (h) +


1 X
1
(ha hb mcd + hc hd mab ) + m01 m23 + m02 m13 + m03 m12 .
3
3
{ab|cd}


Expanding the cleared Hurwitz minor 9 b1 b2 b3 − b23 − b21 bup
as a degree-2 polynomial in the six
4
edge variables (m01 , m02 , m03 , m12 , m13 , m23 ) with polynomial coefficients in (h0 , h1 , h2 , h3 ), exactly
three of its 28 m-monomials carry negative h-coefficients—namely the three matching products
m01 m23 , m02 m13 , m03 m12 , whose coefficients are

−2 e21 + (ha + hb )(hc + hd ) ≤ 0.
Using mab mcd ≤ ha hb hc hd = e4 (h) to replace these three nonpositive terms yields a polynomial lower
bound 9∆3 ≥ P(3,1) (h, m) in which every single one of the remaining 25 m-monomials—including
the constant term P(3,1) (h, 0) (which evaluates to 456 at h = (1, 1, 1, 1))—has purely nonnegative
integer coefficients in (h0 , h1 , h2 , h3 ) (formally certified in Lean 4 by OV94.phi3 all28 nonneg cert
and independently in verify ov94.py).
6


Consequently, ∆3 ( 13 d(3,1) (zI4 − H)) ≥ 0 for every 2 × 2-minor-nonnegative 4 × 4 Hermitian matrix!
If b4 > 0, then H ⪰ 0 has all four diagonal entries hi > 0 (if any hi = 0 then row/column i of H
vanishes and d(3,1) (H) = 0); since P(3,1) (h, 0) contains strictly positive monomials in h0 , h1 , h2 , h3
(evaluating to 456 on (1, 1, 1, 1)), ∆3 > 0 strictly and all four roots lie in Re(z) > 0. If b4 = 0 and
b3 >P
0, factoring out P
z leaves a cubic with b1 , b2 , b3 > 0 and b1 b2 − b3 ≥ 0 strictly (since
b1 b2 ≥ e1 e2 +
1
1
1P
mab ≥ 6e3 + 3 (e1 − ha − hb )mab > b3 whenever e3 > 0, and b1 b2 − b3 ≥ 3 (ha + hb )mab > 0
3 e1
if e3 = 0, b3 > 0). If b3 = b4 = 0, the remaining quadratic/linear factor has nonnegative coefficients
and hence open-RHP nonzero roots. At H = J4 , d(3,1) (zI4 − J4 ) = 3z(z − 2)(z 2 − 2z + 4) attains
| arg(z)| = π3 (Lean 4: OV94.phi3 j4 extremizer).

3.4

Permanental Character λ = (4) (per(zI4 − H))

We first record the companion sharp 4 × 4 permanent upper bound and the exact two-factor Hurwitz
reduction, before proving c2 c3 ≥ 2c1 c4 unconditionally.
Proposition 3.3 (Sharp 4 × 4 Permanent Diagonal-Minor Upper Bound). For every 4 × 4 Hermitian
matrix H with hi ≥ 0 and |hij |2 ≤ hi hj ,
per(H) ≤

3
X

hi per(H[ic ]),

(9)

i=0

with equality at H = J4 .
Proof. Expanding both sides, all four 3-cycle terms 2hℓ Tℓ cancel identically, and applying (6) gives
3
X

X

hi per(H[ic ]) − per(H) = 3e4 +

i=0

(ha hb mcd + hc hd mab )

{ab|cd}

− (m01 m23 + m02 m13 + m03 m12 ) − 2Q4
X h
≥
(ha hb hc hd − mab mcd )
{ab|cd}

i
+ mcd (ha hb − mab ) + mab (hc hd − mcd ) ≥ 0,
certified termwise in Lean 4 by OV94.perm4 upper bound matching core. Equality holds at J4
(24 = 4 · 6).
Theorem 3.4 (Unconditional 4 × 4 Permanental Product Inequality). For every 4 × 4 Hermitian
matrix H = (hij ) with hi ≥ 0 and |hij |2 ≤ hi hj (in particular, every 4 × 4 Hermitian PSD matrix
H ⪰ 0),
c2 (H) c3 (H) ≥ 2 c1 (H) c4 (H),
(10)
with strict inequality whenever all four diagonal entries hi are strictly positive.
Proof. By simultaneous permutation of rows and columns, assume h0 ≥ h1 ≥ h2 ≥ h3 ≥ 0, and
introduce the four nonnegative ordered gap variables
w := h3 ≥ 0,

x := h2 − h3 ≥ 0,

y := h1 − h2 ≥ 0,

z := h0 − h1 ≥ 0,

(11)

so that h3 = w, h2 = w + x, h1 = w + x + y, h0 = w + x + y + z. Write mab = tab ha hb
with tab ∈ [0, 1] for all 0 ≤ a < b ≤ 3. For each ℓ ∈ {0, 1, 2, 3} with complement {i, j, k}, set
Mℓ := hi mjk + hj mik + hk mij , and define the phase-free cores
(0)

c3 := e3 +

3
X
ℓ=0

Mℓ ,

(0)

c4 := e4 +

3

1X
hℓ Mℓ + 3 m01 m23 + m02 m13 + m03 m12 .
2
ℓ=0

7


(0)

By (6), c4 ≤ c4 + 2

P3
(0)
ℓ=0 hℓ Tℓ , while c3 = c3 + 2
ℓ=0 Tℓ . Hence

P3

3 c2 c3 − 2c1 c4


(0)

(0) 

≥ 3 c2 c3 − 2c1 c4

3
X
(c2 − 2c1 hℓ )(2Tℓ ).

+3

ℓ=0

By (4), |2Tℓ | ≤ 23 Mℓ for every ℓ. Setting sℓ := −1 if c2 ≥ 2c1 hℓ and sℓ := +1 if c2 < 2c1 hℓ , we
have 3(c2 − 2c1 hℓ )(2Tℓ ) ≥ 2sℓ (c2 − 2c1 hℓ )Mℓ . Crucially, because h0 ≥ h1 ≥ h2 ≥ h3 , the sequence
2c1 hℓ − c2 is nonincreasing in ℓ, so the sign vector s = (s0 , s1 , s2 , s3 ) must be one of exactly five
monotone sign classes:

s ∈ (+, +, +, +), (+, +, +, −), (+, +, −, −), (+, −, −, −), (−, −, −, −) .
For each of these five sign classes, write
(0)

(0) 

Ws (w, x, y, z; t) := 3 c2 c3 − 2c1 c4

+2

3
X

sℓ (c2 − 2c1 hℓ )Mℓ .

ℓ=0

As a degree-2 polynomial in the six edge variables t = (t01 , t02 , t03 , t12 , t13 , t23 ) ∈ [0, 1]6 , Ws splits
naturally into three parts relative to the matching m0 := {t01 , t23 } and the complementary pair of
matchings m12 := {t02 , t13 , t03 , t12 }:
X
X
(s)
Ws =
κij (w, x, y, z) ti tj
i∈{01,23} j∈{02,13,03,12}

{z

|

(12)

}

8 cross-terms
(s)

(s)

+ Q0 (w, x, y, z; t01 , t23 ) + Q12 (w, x, y, z; t02 , t13 , t03 , t12 ),
(s)

(s)

where the t-constant term Cfull := 3(e2 e3 − 2c1 e4 ) is partitioned as Cfull = C0 + C12 using the
matching constant Cnat,0 := 3(h0 h1 + h2 h3 )e3 − 2c1 e4 = 3h20 h21 (h2 + h3 ) + 3h22 h23 (h0 + h1 ) + c1 e4 :
(s)

(s)

 For s ∈ {(+, +, +, +), (+, +, +, −), (−, −, −, −)}: C0 := Cnat,0 , C12 := Cfull − Cnat,0 .
(s)

(s)

(s)

 For s = (+, −, −, −): C0 := 21 Cnat,0 + 16 Cfull , C12 := Cfull − C0 .
(s)

(s)

 For s = (+, +, −, −): C0 := 31 Cfull , C12 := 23 Cfull .
(s)

Expanding Q0 in the 32 = 9 degree-(2, 2) Bernstein basis polynomials

2
i

 2 i
2−i tj (1 −
23
j t01 (1 − t01 )

(s)

t23 )2−j on [0, 1]2 , and Q12 in the 34 = 81 degree-(2, 2, 2, 2) Bernstein basis polynomials on [0, 1]4 , yields
8+9+81 = 98 polynomials in (w, x, y, z) per sign class (490 polynomials in total across all five classes).
Exact symbolic expansion (certified in zero-import Lean 4 by OV94.perm4 all5 classes certified
and independently in verify ov94.py) establishes:
(s)

1. All 5 × 8 = 40 cross-term polynomials κij (w, x, y, z) and all 5 × 81 = 405 Bernstein coefficients
(s)

of Q12 have purely nonnegative integer coefficients in (w, x, y, z).
(s)

2. Of the 5 × 9 = 45 Bernstein coefficients of Q0 , 42 have purely nonnegative integer coefficients
in (w, x, y, z), and the remaining 3 become purely nonnegative integer polynomials upon
subtracting five explicit nonnegative squares:
s = (+, −, −, −), 2B22 :

4w3 (w − z)2 ,

s = (+, +, −, −), 2B12 :

2w(w2 − y 2 )2 + 2w(w2 − yz)2 ,

s = (+, +, −, −), B02 :

w(2w2 + 2wy + wz − y 2 − yz)2 + w(3wx − y 2 − yz)2 .
(s)

(s)

3. Every single Bernstein coefficient of Q0 and Q12 across all five classes carries a strictly positive
coefficient on w5 .
8


Because w, x, y, z ≥ 0 and all Bernstein basis polynomials are nonnegative on [0, 1]k and sum
identically to 1, we conclude Ws (w, x, y, z; t) ≥ 0 on the entire hypercube [0, 1]6 for each of the
five ordered sign classes s—and Ws > 0 strictly whenever w = h3 > 0. Since every 2 × 2-minornonnegative matrix falls into one of these five sign classes with t ∈ [0, 1]6 , this sufficient hypercube
certificate proves (10) without needing to parametrize the non-convex realization set of t.
Proof of Theorem 3.1 for λ = (4) and n ≥ 5 Contrast. By the exact algebraic identity (Lean 4:
OV94.perm4 hurwitz two factor decomp)


2 ∆3 per(zI4 − H) = 2 c1 c2 c3 − c23 − c21 c4 = c3 c1 c2 − 2c3 + c1 c2 c3 − 2c1 c4 ,
(13)
combining Theorem 2.1 at n = 4 (c1 c2 ≥ 2c3 ) with Theorem 3.4 (c2 c3 ≥ 2c1 c4 ) yields ∆3 (per(zI4 −
H)) ≥ 0 unconditionally for every 4 × 4 Hermitian PSD matrix H ⪰ 0 (since c1 , c2 , c3 , c4 ≥ 0 by
Schur’s theorem). If c4 > 0, then all four diagonal entries hi > 0 (for if h3 = 0, H ⪰ 0 forces
row/column 3 to vanish, whence c4 = per(H) = 0), so w = h3 > 0 and Theorem 3.4 yields
c2 c3 − 2c1 c4 > 0 strictly, hence ∆3 > 0 strictly and all four roots lie in Re(z) > 0. If c4 = 0 and
c3 > 0, factoring out z leaves z 3 − c1 z 2 + c2 z − c3 with c1 c2 − c3 ≥ 12 c1 c2 > 0, so all three nonzero
roots lie in Re(z) > 0. If c3 = c4 = 0, the remaining factor z 2 (z 2 − c1 z + c2 ) has c1 , c2 ≥ 0 and hence
open-RHP nonzero roots.
P
By contrast, for n ≥ 5, per(zIn − Jn ) = nr=0 (−1)r nr z n−r has reflected coefficients ar = nr ;
direct evaluation of its full 3 × 3 leading Hurwitz minor gives
∆3 = a1 a2 a3 − a23 − a21 a4 + a1 a5 = 2n2 (n − 1)(n − 2)(5 − n) ≤ 0
for all n ≥ 5 (vanishing at n = 5 where the 4 × 4 minor is ∆4 = −38,400 < 0, and strictly negative
for all n ≥ 6, e.g. ∆3 = −1,440 at n = 6; verified directly for 5 ≤ n ≤ 12 in verify ov94.py), so
Hurwitz stability fails for every n ≥ 5.

4

Exact Failure of Permanental Newton Log-Concavity at n = 4,
Rank 2

Because the Jn -normalized permanental coefficients uk (H) = ck (H)/nk satisfy u21 ≥ u2 (all n ≥ 2)
and u1 u2 ≥ u3 (Theorem 2.1, all n ≥ 3), it is natural to ask whether u0 , u1 , . . . , un is always logconcave (u2k ≥ uk−1 uk+1 , matching Newton’s inequalities for real-rooted characteristic polynomials
and rank-1 PSD permanents). We prove that this fails sharply already at n = 4, k = 3, rank 2.
Theorem 4.1 (Refutation of Permanental Newton Log-Concavity at n = 4, Rank 2). The
J4 -normalized permanental log-concavity inequality u3 (H)2 ≥ u2 (H)u4 (H) (⇐⇒ c3 (H)2 ≥
2c2 (H)c4 (H)) fails on 4 × 4 real PSD matrices of rank 2:
(a) For the exact integer rank-2 PSD Gram matrix H = Z ⊤ Z ⪰ 0 with


1
3
3
1


3 34 −16 3
1 3 3 1

Z :=
,
H=
3 −16 34 3 ⪰ 0,
0 5 −5 0
1
3
3
1
the exact permanental coefficients are c1 = 70, c2 = 1586, c3 = 3680, c4 = 4444, yielding
c23 − 2c2 c4 = 13,542,400 − 14,096,368 = −553,968 < 0

 c2
3

c2 c4


≈ 1.92140 < 2 ,

while Hurwitz stability still holds with ∆3 = c1 c2 c3 − c23 − c21 c4 = +373,235,600 > 0.

9


Table 2: Exact
zero-float ratios ⌊106 · c23 /(c2 c4 )⌋ along the integer rank-2 PSD sequence Zm =

1 4m 4m 1 (t = 49/16 = 3.0625, limiting ratio ≈ 1.920071 < 2; verify ov94.py).
0 7m −7m 0
m
6

⌊10

· c23 /(c2 c4 )⌋

1

2

5

10

50

1,921,532

1,920,255

1,920,092

1,920,076

1,920,072

(b) Along the rank-2 PSD family H(a, b, c) := Z(a, b, c)⊤ Z(a, b, c) with Z(a, b, c) :=
(b, c > 0, t := c2 /b2 ), as a → 0+ we have the exact rational limit

ab b a
0 c −c 0


c3 (H(a, b, c))2
2(t2 + 3)2
= 2
,
(14)
(t + 1)(t2 + 6)
a→0+ c2 (H(a, b, c)) c4 (H(a, b, c))
√
which is strictly less than 2 for every t > 3 and achieves its unique global minimum 48
25 = 1.92
√
at t = 3 (c = 3 b).
lim

Proof. (a) Direct evaluation of the 1, 6, 4, 1 principal permanents of H = Z ⊤ Z gives
(c1 , c2 , c3 , c4 ) = (70, 1586, 3680, 4444) and c23 − 2c2 c4 = −553,968 < 0 (certified in Lean 4 by
OV94.perm4 log concavity counterexample and independently in verify ov94.py).
(b) For H(a, b, c) = Z(a, b, c)⊤ Z(a, b, c), we have h0 = h3 = a2 , h1 = h2 = b2 + c2 , h03 = a2 ,
h12 = b2 − c2 , and h01 = h02 = h13 = h23 = ab. Expanding the leading powers of a as a → 0+ yields:
c2 = (b2 + c2 )2 + (b2 − c2 )2 + O(a2 ) = 2(b4 + c4 ) + O(a2 ),
c3 = 2 per(H[{0, 1, 2}]) + O(a4 ) = 4(3b4 + c4 ) a2 + O(a4 ),
c4 = per(H) = 4(6b4 + c4 ) a4 .
Dividing c23 by c2 c4 and setting t = c2 /b2 yields (14).
OV94.perm4 log concavity 48 25 opt)

By the exact identities (Lean 4:

2(t2 + 3)2 − 2(t2 + 1)(t2 + 6) = 2(3 − t2 ),

50(t2 + 3)2 − 48(t2 + 1)(t2 + 6) = 2(t2 − 9)2 ≥ 0,
√
the limiting ratio is strictly below 2 for all t > 3 and attains its unique minimum 48
25 at t = 3
(Table 2).

5

Formal Verification, Reproducibility, and Honest Scope

All algebraic, sum-of-squares, and Bernstein certificates of this paper are verified by two independent
artifact suites included in the repository:
1. Zero-Import Lean 4.36.0 (lean/OV94CompleteS4ImmanantHurwitz.lean): Compiles under lean -DwarningAsError=true with zero imports, 0 sorry, and 0 Classical.choice
across all 28 audited theorems (depending only on propext and Quot.sound, with two theorems axiom-free; data/lean axioms audit.txt), covering the 5-variable polynomial reflection
and nonnegative-coefficient soundness engine (15 theorems), the all-n permanental Maclaurin
3-term AM–GM, n-reduction, and corner SOS identities (Theorem 2.1), the d(2,2) matching
core inequality and J2 ⊕ J2 extremizer (Theorem 3.1(a)), the 4-cycle AM–GM bound, full
28-monomial
and J4 extremizer (Theorem 3.1(b)), the 2∆3 two-factor identity,
P Φ3 certification,
c
per(H) ≤
hi per(H[i ]) core, and the complete 490/490 Bernstein certification across all 5
ordered sign classes (Theorem 3.1(c)), and the rank-2 log-concavity counterexample arithmetic
and 48
25 optimality identity (Theorem 4.1).
2. Pure-Stdlib Zero-Float Python Suite (src/verify ov94.py, tests/test ov94.py):
Passes AST self-audit AST=(0,0,0) (zero float literals, zero float() calls, zero / divisions) and runs cleanly under pytest -B -p no:cacheprovider -W error matching
10


data/ov94 results.json (SHA-256 prefix 085f4c4f9cfa33a0), independently computing
and certifying Theorem 2.1 on 8 exact matrices (n = 3..6), all 60 matrix-immanant pairs (12
exact integer and Gaussian-integer Hermitian PSD matrices across all 5 irreducible characters
of S4 ), all 28 Φ3 monomials, all 490 Bernstein/cross polynomials (including strict w5 > 0
positivity), direct permanent evaluation of Theorem 4.1 and Table 2 from H = Z ⊤ Z, and
exact Hurwitz failure of per(zIn − Jn ) for 5 ≤ n ≤ 12.
Remark 5.1 (Honest Scope). The Lean 4 module machine-checks the integer polynomial,
sum-of-squares, and Bernstein-coefficient identities and Boolean polynomial-builder certificates
(phi3 all28 nonneg cert, perm4 all5 classes certified) by kernel reduction over Z, rather
than formalizing complex analysis, Schur’s immanant dominance theorem dλ (H) ≥ 0, the Routh–
Hurwitz criterion, the symbolic map from dλ (zI4 − H) to the polynomial builders, or the analytic
Bernstein-basis positivity theorem. Those analytic and matrix-level steps are proved in standard form
in Section 3 and independently verified directly from exact matrices H over Z[i] in verify ov94.py.

6

Open Problems for the Distributed Frontier

Open Problem 6.1 (Sharp Relative Hurwitz Floor ∆3 (per(zI4 − H)) ≥ 16 c1 c2 c3 and c2 c3 ≥ 3c1 c4 ).
Theorem 3.4 proves c2 c3 ≥ 2c1 c4 even for all 2 × 2-minor-nonnegative 4 × 4 Hermitian matrices,
which suffices for ∆3 (per(zI4 − H)) ≥ 0. At H = J4 , c2 c3 = 3c1 c4 and ∆3 = 16 c1 c2 c3 . Does the
sharper inequality c2 c3 ≥ 3c1 c4 (and hence ∆3 ≥ 16 c1 c2 c3 ) hold for every 4 × 4 Hermitian PSD matrix
H ⪰ 0, and more generally does (n − 3)c2 c3 ≥ (n − 1)c1 c4 hold for all n ≥ 4?
Open Problem 6.2 (Complete S5 Irreducible Immanantal Hurwitz Classification). Theorem 3.1
proves that all five irreducible characters of S4 produce unconditionally Hurwitz-stable polynomials
on 4 × 4 PSD matrices, whereas at n = 5 the trivial character λ = (5) fails on J5 . Do all six remaining irreducible characters of S5 —namely (15 ), (2, 13 ), (2, 2, 1), (3, 12 ), (3, 2), and (4, 1)—produce
unconditionally Hurwitz-stable polynomials on every 5 × 5 Hermitian PSD matrix H ⪰ 0?
Open Problem 6.3 (Sharp Infimum of c23 /(c2 c4 ) Over All 4 × 4 Hermitian PSD Matrices).
48
Theorem 4.1 proves inf H⪰0, c4 >0 c3 (H)2 /(c2 (H)c4 (H)) ≤ 48
25 = 1.92. Is 25 the exact global infimum
over all 4 × 4 complex Hermitian PSD matrices H ⪰ 0?

References
[1] J. Borcea and P. Brändén, The Lee–Yang and Pólya–Schur programs. I. Linear operators
preserving stability, Invent. Math. 177 (2009), 541–569.
[2] L. Eriksson, The universal complex spectral diamond of the second hook immanant
for Hermitian matrices, exact π/6 asymptotic sector limit, complete rank-1 Routh–
Hurwitz phase transitions, and sharp permanental stability thresholds, AI Research
Repository, Record ARR-2026-3NPC652CWC97SV17 (2026), https://airr.science/papers/
ARR-2026-3NPC652CWC97SV17/.
[3] F. R. Gantmacher, The Theory of Matrices, Vol. 2, Chelsea Publishing, New York, 1959.
[4] E. H. Lieb, Proofs of some conjectures on permanents, J. Math. Mech. 16 (1966), 127–134.
[5] D. E. Littlewood, The Theory of Group Characters and Matrix Representations of Groups,
Oxford University Press, 1940.
[6] M. Marcus and M. Newman, Inequalities for the permanent function, Ann. of Math. 75 (1962),
47–62.
[7] R. Merris, K. R. Rebman, and W. Watkins, Permanental polynomials of graphs, Linear Algebra
Appl. 38 (1981), 273–288.
11


[8] R. Merris and W. Watkins, Inequalities and identities for generalized matrix functions, Linear
Algebra Appl. 64 (1985), 223–242.
[9] I. Schur, Über endliche Gruppen und Hermitesche Formen, Math. Z. 1 (1918), 184–207.
[10] G. Szegő, Über eine Eigenschaft der Exponentialreihe, Sitzungsber. Berl. Math. Ges. 23 (1924),
50–64.

12
