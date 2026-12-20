# Complete Global Non-PPT Stability on Herm^+(Sym^2(C^3)) via the sl_3(C) Adjugate Identity, Universal Rank-2 Prime-3 Exterior QFT Law, and Quintic Prime-{2,3,5,7,11} Arithmetic

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0RAB1GY65P9YJBQ8/](https://airr.science/papers/ARR-2026-0RAB1GY65P9YJBQ8/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0RAB1GY65P9YJBQ8/ARR-2026-0RAB1GY65P9YJBQ8-v1.pdf](https://airr.science/papers/ARR-2026-0RAB1GY65P9YJBQ8/ARR-2026-0RAB1GY65P9YJBQ8-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0RAB1GY65P9YJBQ8` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Information, Linear Algebra, Combinatorics
- **Keywords:** Quantum Fourier Transform, Smith Normal Form, sl_3(C) adjugate identity, non-PPT entanglement, partial-transpose moments, SU(3) 27-irrep, PPT ball, Sym^2(C^3), rank-2 SNF classification, prime-7 and prime-11 arithmetic, zero-resurgence parity drops, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.35/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260rab1gy65p9yjbq8.v1](https://n2t.net/ark:/77985/a1arr20260rab1gy65p9yjbq8.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Global Non-PPT Stability on Herm^+(Sym^2(C^3)) via the sl_3(C) Adjugate Identity, Universal Rank-2 Prime-3 Exterior QFT Law, and Quintic Prime-{2,3,5,7,11} Arithmetic. AIRR.SCIENCE, ARR-2026-0RAB1GY65P9YJBQ8 (v1). https://airr.science/papers/ARR-2026-0RAB1GY65P9YJBQ8/

```bibtex
@article{arr_2026_0rab1gy65p9yjbq8,
  author  = {Lluis Eriksson},
  title   = {{Complete Global Non-PPT Stability on Herm^+(Sym^2(C^3)) via the sl_3(C) Adjugate Identity, Universal Rank-2 Prime-3 Exterior QFT Law, and Quintic Prime-{2,3,5,7,11} Arithmetic}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0RAB1GY65P9YJBQ8 (v1)},
  url     = {https://airr.science/papers/ARR-2026-0RAB1GY65P9YJBQ8/},
}
```

## Abstract

We resolve three fundamental open problems linking bipartite bosonic quantum entanglement geometry to the arithmetic of exterior powers of the discrete Quantum Fourier Transform (QFT) F_m/sqrt(m). First, we close completely -- with zero remaining open annulus -- the global non-PPT stability problem for the symmetrized cubic functional Phi_C(M) = 81 - 9 Tr(M^2) + 2 Tr(M^3) + 2 Tr((M^{T_2})^3) on the full 27-dimensional convex body A_+ = {M in Herm^+(Sym^2(C^3)): Tr_2(M) = 3 I_3}. The key breakthrough is an exact sl_3(C) adjugate Frobenius identity Tr((W^dag W)^2) + 2 ||W^2||_F^2 = ||W||_F^4 + (1/2) |Tr(W^2)|^2 paired with a four-line Schur-Heron-AM-GM proof that ||W^2||_F^2 <= (1/2) ||W||_F^4 for every traceless W in sl_3(C). Together they collapse the SU(3) 27-irrep projection of every pure partial transpose to ||P_27((|psi><psi|)^{T_2})||_F^2 = (7/40)||W||_F^4 + (1/5)|Tr(W^2)|^2 + (3/5)||W^2||_F^2 <= 27/40, yielding both a universal PPT ball r <= sqrt(5/6) and a constrained R^8 cubic bound Tr((H^{T_2})^3) >= -gamma_27 r^3 > -(11/20) r^3 (rationally certified via 8812/16065 < 11/20). Completing the square closes the entire non-PPT cone in one line: Phi_C(M) - 243/4 >= r^2[(2/9)(r - 99/40)^2 + 111/800] >= (111/800) r^2 >= 0, with equality iff M = (3/2) P_{Sym^2}, translating directly into an unconditional global p_3-moment inequality p_3(rho) + p_3^{PT}(rho) >= (1/2) p_2(rho) - 1/72 + (37/4800)(p_2(rho) - 1/6) for all maximally-marginal bosonic two-qutrit states. Second, for all exterior powers k >= 3, we classify every rank-2 Smith Normal Form (SNF) class of W = P_{sigma_1}+P_{sigma_2}-P_{sigma_3}-P_{sigma_4}: every 2x2 minor satisfies |det| <= 4, and a Type I/II divisibility obstruction rules out SNF=(1,4), proving SNF(W) in {(1,1),(1,2),(1,3),(2,2)}, odd-prime >= 5 immunity at order 1/m^2, and the exact all-k prime-3 law G_{(1,3)}(x) = 2x^3 e^{-x}/(3(1-x)^2), C_3^(2)(k) = (4/3) L_{k-3}^{QFT} > 0. Third, we compute the complete 32-class SNF histogram of S_5^4 (207,360,000 quadruples; 1,728,000 S_5-reduced triples), discovering the simultaneous first entry of primes 7 (-12 e_7(m)/m^4) and 11 (+8 e_11(m)/m^4) in ||Lambda^5(F_m/sqrt(m))||_4^4, and prove by hand that parity drops Lambda^5(2t) > Lambda^5(2t+1) hold without resurgence for every even m = 2t >= 16 via direct checks at t=8,9 and the strictly positive shifted degree-7 polynomial P_7(s+10) > 0 (for all s >= 0). Backed by 16 AST-pure exact-Q/Z checks, 36 standalone zero-import constructive Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice), an exact 64-bit integer C census, and 12/12 adversarial pytest.

## Full Text

AIRR.SCIENCE · ARR-2026-0RAB1GY65P9YJBQ8 v1 [Mathematics] 10 Dec 2026

Complete Global Non-PPT Stability on Herm+(Sym2(C3))
via the sl3(C) Adjugate Identity, Universal Rank-2
Prime-3 Exterior QFT Law, and Quintic
Prime-{2, 3, 5, 7, 11} Arithmetic
Lluis Eriksson
December 10, 2026

Abstract
We resolve three fundamental open problems linking bipartite bosonic quantum entanglement
geometry
to the arithmetic of exterior powers of the discrete Quantum Fourier Transform (QFT)
√
Fm / m. First, we close completely—with zero remaining open annulus—the global non-PPT
stability problem for the symmetrized cubic functional ΦC (M ) = 81 − 9 Tr(M 2 ) + 2 Tr(M 3 ) +
2 Tr((M T2 )3 ) on the full 27-dimensional convex body A+ = {M ∈ Herm+ (Sym2 (C3 )) : Tr2 (M ) =
3I3 }. The key breakthrough is an exact sl3 (C) adjugate Frobenius identity Tr((W † W )2 ) +
2∥W 2 ∥2F = ∥W ∥4F + 12 | Tr(W 2 )|2 paired with a four-line Schur–Heron–AM–GM proof that
∥W 2 ∥2F ≤ 12 ∥W ∥4F for every traceless W ∈ sl3 (C). Together they collapse the SU(3) 27-irrep
7
projection of every pure partial transpose to ∥P27 ((|ψ⟩⟨ψ|)T2 )∥2F = 40
∥W ∥4F + 15 | Tr(W 2 )|2 +
p
27
3
2 2
5/6 and a constrained R8 cubic bound
5 ∥W ∥F ≤ 40 , yielding both a universal PPT ball r ≤
11 3
8812
T2 3
3
Tr((H ) ) ≥ −γ27 r > − 20 r (rationally certified via 16065 < 11
20 ). Completing the square closes
99 2
111
111 2
2 2
≥
r
the entire non-PPT cone in one line: ΦC (M ) − 243
[
(r
−
4
9
40 ) + 800 ] ≥ 800 r ≥ 0, with
3
equality if and only if M = 2 PSym2 , translating directly into an unconditional global p3 -moment
1
1
1
37
inequality p3 (ρ) + pPT
3 (ρ) ≥ 2 p2 (ρ) − 72 + 4800 (p2 (ρ) − 6 ) for all maximally-marginal bosonic twoqutrit states. Second, for all exterior powers k ≥ 3, we classify every rank-2 Smith Normal Form
(SNF) class of W = Pσ1 + Pσ2 − Pσ3 − Pσ4 : every 2 × 2 minor satisfies | det | ≤ 4, and a Type I/II
divisibility obstruction rules out SNF = (1, 4), proving SNF(W ) ∈ {(1, 1), (1, 2), (1, 3), (2, 2)},
2x3 e−x
odd-prime-≥ 5 immunity at order 1/m2 , and the exact all-k prime-3 law G(1,3) (x) = 3(1−x)
2,
(2)

4
C3 (k) = 43 LQFT
k−3 > 0. Third, we compute the complete 32-class SNF histogram of S5 (207,360,000
quadruples; 1,728,000 S5 -reduced triples), discovering√the simultaneous first entry of primes
7 (−12e7 (m)/m4 ) and 11 (+8e11 (m)/m4 ) in ∥Λ5 (Fm / m)∥44 , and prove by hand that parity
drops Λ5 (2t) > Λ5 (2t + 1) hold without resurgence for every even m = 2t ≥ 16 via direct checks
at t = 8, 9 and the strictly positive shifted degree-7 polynomial P7 (s + 10) > 0 (∀s ≥ 0). All
results are backed by a five-layer verification suite including 16 AST-pure exact-Q/Z checks, 36
standalone zero-import constructive Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice), an
exact 64-bit integer C census, and adversarial pytest cross-checks.

1

Introduction

Recent work [1, 2, 3, 4] established an unexpected bridge between two seemingly distant problems:
(i) the global stability of the symmetrized cubic frame potential ΦC (M ) on the 27-dimensional convex
body A+ = {M ∈ Herm+ (Sym2 (C3 )) : Tr2 (M ) = 3I3 } of bosonic two-qutrit operators with uniform
√
marginals, and (ii) the exact divisibility arithmetic of exterior-power 4-norms ∥Λk (Fm / m)∥44 of the
discrete Quantum Fourier Transform (QFT) via Smith Normal Forms (SNF) of permutation-matrix
differences W = Pσ1 + Pσ2 − Pσ3 − Pσ4 .
T2 n
On the quantum-information side, partial-transpose moments pPT
n (ρ) = Tr((ρ ) ) have become
a central experimental and theoretical tool for certifying mixed-state entanglement from local
randomized measurements [5, 6, 7, 8, 9], alongside geometric characterizations of the largest separable
1


and positive-partial-transpose (PPT) Hilbert–Schmidt balls [10] and complex projective 2-designs
3
[11, 12]. In [3], global minimality of ΦC (M ) ≥ 243
4 at the isotropic bosonic state Miso = 2 PSym2 was
proved for all PPT states (M T2 ≥ 0), whereas for general non-PPT (entangled) states in A+ , the
unconstrained R8 spherical bound left an open radial annulus (r− , r+ ) ⊂ (1.11, 6.10), subsequently
narrowed in [4] to a non-PPT slab c ≤ 3/10 and radial exterior r ≥ 5.66 while leaving the core
entangled annulus (1.47, 5.66) open. On the combinatorial–arithmetic side, [3, 4] solved the rank-1
SNF enumeration for all k via second-order Euler generating functions (proving universal all-k parity
inversion at order 1/m) and completely resolved the quartic case k = 4 (prime spectrum {2, 3, 5}),
leaving open (a) the exact all-k rank-2 SNF arithmetic at order 1/m2 , and (b) the quintic case k = 5,
including which new primes enter at k = 5 and whether parity drops become permanent without
arithmetic resurgence.
In this paper we resolve all three open problems completely:
1. Complete Global Non-PPT Closure on A+ (Section 2, Lemmas 2.1–2.3 and Theorem 2.4): By discovering an exact sl3 (C) adjugate Frobenius identity (Lemma 2.1) and a
four-line Schur–Heron–AM–GM inequality ∥W 2 ∥2F ≤ 12 ∥W ∥4F , we prove the sharp SU(3) 27T2 )∥2 ≤ 27 (Lemma 2.2). This simultaneously establishes
irrep projection ceiling ∥P27 ((|ψ⟩⟨ψ|)
F
40
p
the universal PPT ball r ≤ 5/6 ≈ 0.91287 and cuts the worst-case partial-transpose cubic
8812
invariant from √314 ≈ 0.80178 down to γ27 ≈ 0.547080 < 16065
< 11
20 (Lemma 2.3), closing the
entire 27-dimensional non-PPT cone A+ in a single square completion with zero remaining
open annulus (Theorem 2.4) and yielding an unconditional global p3 -moment inequality for all
maximally-marginal bosonic two-qutrit density matrices (Corollary 2.5).
2. Universal Rank-2 SNF Classification & All-k Prime-3 Law (Section 3, Theorem 3.1):
We prove by hand that every 2 × 2 minor of W = Pσ1 + Pσ2 − Pσ3 − Pσ4 satisfies | det(M )| ≤ 4
and rule out SNF = (1, 4) via a Type I/II divisibility obstruction. Consequently, SNF(W ) ∈
{(1, 1), (1, 2), (1, 3), (2, 2)} for every k ≥ 3—establishing exact odd-prime-≥ 5 immunity at order
1/m2 —and the unique prime-3 class (1, 3) obeys the exact exponential generating function
(2)
4(k−1)
2x3 e−x
4 QFT
G(1,3) (x) = 3(1−x)
+ O(1/(k − 1)!) > 0 for all k ≥ 3.
2 , giving C3 (k) = 3 Lk−3 =
3e
3. Complete 32-Class Quintic S54 SNF Law & Zero-Resurgence Parity Drops for Every
Even m = 2t ≥ 16 (Section 4, Theorem 4.1 & Corollary 4.2): An exact 64-bit integer C
census (src/s5_snf_census.c) over all 1204 = 207,360,000 quadruples (1,728,000 S5 -reduced
triples) classifies all 32 SNF invariant-factor profiles of S54 (printed in full in Table 2). Its
Möbius divisor reduction reveals the exact surviving prime spectrum {2, 3, 5, 7, 11}—with
primes 7 (−12e7 (m)/m4 ) and 11 (+8e11 (m)/m4 ) entering simultaneously for the first time—
and passes 4 vanishing checks (m = 1, . . . , 4), 5 Hodge dualities (m = 5, . . . , 9), and direct
complex DFT evaluations
= 5, . . . , 10) √to < 10−14 . We then prove by hand that strict
√ (m
4
5
parity drops ∥Λ (F2t / 2t)∥4 > ∥Λ5 (F2t+1 / 2t + 1)∥44 hold for every even m = 2t ≥ 16 with
zero resurgence.

2

Complete Global Non-PPT Stability on Herm+ (Sym2 (C3 )) via the
sl3 (C) Adjugate Identity

Let PSym2 = 12 (I9 + F ) denote the orthogonal projector onto the 6-dimensional symmetric subspace
P
Sym2 (C3 ) ⊂ C3 ⊗ C3 , where F |ab⟩ = |ba⟩ is the swap operator, and let |Ω⟩ = √13 3a=1 |aa⟩ be the
maximally entangled two-qutrit state. Define the 27-dimensional affine slice of positive semidefinite
bosonic operators with uniform marginals
A+ =


M ∈ Herm+ (Sym2 (C3 )) : Tr2 (M ) = 3I3 ,

(1)

centered at the isotropic state Miso = 32 PSym2 ∈ A+ . Under the diagonal action U 7→ (U ⊗ U )M (U ⊗
U )† of SU(3), the real 36-dimensional space Herm(Sym2 (C3 )) decomposes orthogonally into three
2


irreducible representations of dimensions 1, 8, and 27:
Herm(Sym2 (C3 )) = 1 ⊕ 8 ⊕ 27,

(2)

where 1 = RPSym2 , 8 = {PSym2 (B ⊗ I3 + I3 ⊗ B)PSym2 : B ∈ Herm(C3 ), Tr B = 0}, and 27 = {H ∈
Herm(Sym2 (C3 )) : Tr2 (H) = 0}. Every M ∈ A+ has the unique representation M = Miso + H
with H ∈ 27, Hilbert–Schmidt radius r = ∥H∥F = ∥M − 32 PSym2 ∥F , and partial transpose M T2 =
3
T2
4 (I9 + 3|Ω⟩⟨Ω|) + H .
We study the symmetrized cubic functional from [2, 3, 4],
ΦC (M ) = 81 − 9 Tr(M 2 ) + 2 Tr(M 3 ) + 2 Tr (M T2 )3 .

(3)


T2
Since Miso has six eigenvalues 32 on Sym2 (C3 ) and Miso
has eigenvalue 3 on |Ω⟩ and 34 (multiplicity
8) on |Ω⟩⊥ , while every H ∈ 27 satisfies H T2 |Ω⟩ = 0 (verified directly below in Lemma 2.2),
∥H T2 ∥2F = ∥H∥2F = r2 , and Tr(H) = Tr(H T2 ) = 0, expanding M = Miso + H gives the exact identity

ΦC (M ) −


243
9
= r2 + 2 Tr(H 3 ) + 2 Tr (H T2 )3 .
4
2

Moreover, letting µ1 , . . . , µ6 ≥ 0 be the eigenvalues of M |Sym2 (C3 ) (so
P 1/2 3/2

P

µi = 9 and

(4)
P 2
2
µi = 27
2 + r ),

Cauchy–Schwarz gives ( µ2i )2 = ( µi µi )2 ≤ ( µi )( µ3i ) = 9 Tr(M 3 ), which rearranges via
9 2
3
Tr(M 3 ) = 81
4 + 2 r + Tr(H ) to the exact positive-cone lower bound [3, 4]
P

2
2 Tr(H 3 ) ≥ −3r2 + r4
9

P

P

9 2
3
2
r + 2 Tr(H 3 ) ≥ r2 + r4 .
2
2
9

=⇒

(5)

Closing ΦC (M ) ≥ 243
4 globally across all entangled states therefore reduces to proving a sharp
lower bound on the partial-transpose cubic invariant Tr((H T2 )3 ) for H ∈ 27. The unconstrained R8
spherical minimum − √314 r3 fails because it ignores the representation-theoretic constraint H ∈ 27.
We now unlock that constraint completely via sl3 (C) matrix algebra.
Lemma 2.1 (sl3 (C) Adjugate Identity and Schur–Heron Frobenius Inequality). For every traceless
matrix W ∈ sl3 (C) (Tr W = 0), the classical adjugate satisfies adj(W ) = W 2 − 21 Tr(W 2 )I3 , and the
Frobenius invariants obey the exact identity
Tr (W † W )2 + 2∥W 2 ∥2F = ∥W ∥4F +


1
2
Tr(W 2 )
2

(6)

as well as the sharp quadratic Frobenius inequality
∥W 2 ∥2F ≤

1
∥W ∥4F ,
2

(7)

with equality in (7) if and only if W is normal with collinear eigenvalues in C (equivalently W = eiθ K
for some θ ∈ R and traceless Hermitian K).
Proof. Because Tr(W ) = 0, the second elementary symmetric polynomial of the eigenvalues of W
is e2 (W ) = 12 ((Tr W )2 − Tr(W 2 )) = − 12 Tr(W 2 ), so the characteristic polynomial of W is pW (λ) =
λ3 − 12 Tr(W 2 )λ − det(W ). By the Cayley–Hamilton theorem [13], W (W 2 − 21 Tr(W 2 )I3 ) = det(W )I3 ,
whence adj(W ) = W 2 − 12 Tr(W 2 )I3 on GL3 (C) ∩ sl3 (C) and by polynomial continuity on all of
sl3 (C).
Let σ1 , σ2 , σ3 ≥ 0 be the singular values of W , with singular value decomposition W = U ΣV † .
Since adj(W ) = (det U )(det V † )V adj(Σ)U † , the singular values of adj(W ) are σ1 σ2 , σ2 σ3 , σ3 σ1 .
Therefore
∥ adj(W )∥2F = σ12 σ22 + σ22 σ32 + σ32 σ12
2


1 2
1
=
σ1 + σ22 + σ32 − σ14 + σ24 + σ34
=
∥W ∥4F − Tr (W † W )2 .
2
2
3


On the other hand, expanding the Frobenius norm of adj(W ) = W 2 − 12 Tr(W 2 )I3 yields
∥ adj(W )∥2F = ∥W 2 ∥2F − ℜ Tr(W 2 ) Tr(W 2 ) +


1
1
2
2
Tr(W 2 ) Tr(I3 ) = ∥W 2 ∥2F − Tr(W 2 ) .
4
4

Equating the two expressions for ∥ adj(W )∥2F and multiplying by 2 establishes (6).
To prove (7), apply Schur unitary triangularization [13]: W = U T U † with U ∈ U(3) and




λ1 a c


T =  0 λ2 b  ,
0 0 λ3

λ1 + λ2 + λ3 = 0.

Since λ1 + λ2 = −λ3 , λ2 + λ3 = −λ1 , and λ1 + λ3 = −λ2 , the upper-triangular square T 2 has
diagonal (λ21 , λ22 , λ23 ) and strictly upper entries (1, 2) : − aλ3 , (2, 3) : − bλ1 , and (1, 3) : − cλ2 + ab.
Put ri = |λi |, xi = ri2 , p = |a|2 , q = |b|2 , r = |c|2 , D = xp
1 + x2 + x3 , and N = p + q + r, so
2
∥W ∥F = D + N . By the triangle inequality and AM–GM (2 (x2 p)(qr) ≤ x2 p + qr),
2

| − cλ2 + ab|2 ≤ r2 |c| + |a||b|

√
= x2 r + pq + 2 x2 rpq ≤ x2 r + pq + x2 p + qr.

Hence ∥W 2 ∥2F = ∥T 2 ∥2F ≤ x21 + x22 + x23 + x3 p + x1 q + x2 r + pq + x2 p + qr. Subtracting from
1
1 2
1 2
2
2 (D + N ) = 2 D + DN + 2 N produces the exact sum-of-nonnegative-terms identity
1

1
∥W ∥4F − ∥W 2 ∥2F ≥
D2 − x21 − x22 − x23 + x1 p + (x2 + x3 )q + (x1 + x3 )r
2
2
1
+ (p2 + q 2 + r2 ) + pr.
2

By λ1 + λ2 + λ3 = 0, the moduli (r1 , r2 , r3 ) obey the triangle inequalities ri + rj ≥ rk , so Heron’s
factorization
1 2
1
D − x21 − x22 − x23 = (r1 + r2 + r3 )(r1 + r2 − r3 )(r2 + r3 − r1 )(r3 + r1 − r2 ) ≥ 0
2
2
guarantees every term on the right-hand side is nonnegative, proving (7). Equality forces 12 (p2 +
q 2 + r2 ) + pr = 0, hence p = q = r = 0 (W is normal), and simultaneously forces one Heron factor
ri + rj − rk to vanish, which with λ1 + λ2 + λ3 = 0 holds if and only if λ1 , λ2 , λ3 lie on a single line
through the origin in C.
Lemma 2.2 (Exact SU(3) 27-Irrep Projection Ceiling 27
40 and Universal PPT Ball). Let |ψ⟩ =
P3
3 ⊗ C3 be any unit vector (∥Z∥2 = 1), and write W = Z − Tr Z I ∈ sl (C)
Z
|ab⟩
∈
C
3
3
a,b=1 ab
F
3
(∥W ∥2F = 1− 13 | Tr Z|2 ≤ 1). Then the orthogonal projection of (|ψ⟩⟨ψ|)T2 onto 27 ⊂ Herm(Sym2 (C3 ))
satisfies the exact identity and sharp bound
P27 (|ψ⟩⟨ψ|)T2

 2
F

=

7
1
3
27
27
2
∥W ∥4F +
Tr(W 2 ) + ∥W 2 ∥2F ≤
∥W ∥4F ≤
,
40
5
5
40
40

(8)

√
attained when Tr Z = 0 and W is normal with collinear eigenvalues (e.g., W = diag(1, −1, 0)/ 2).
Consequently, every H ∈ 27 satisfies
r

λmin (H ) ≥ −
T2

27
∥H∥F ,
40

λmax (H ) ≤
T2

r

27
∥H∥F ,
40

and every state M = Miso + H ∈ A+ with Hilbert–Schmidt radius r = ∥H∥F ≤
PPT (M T2 ≥ 0).

(9)
p

5/6 ≈ 0.91287 is

Proof. First verify that H T2 |Ω⟩ = 0 for all H ∈ 27: under the partial-transpose convention
(H T2 )ab,cd = Had,cb , bosonic symmetry HF = H gives Hab,bc = Hab,cb , so
3
3
3
1 X
1 X
1 X
1
(H T2 |Ω⟩)ac = √
(H T2 )ac,bb = √
Hab,bc = √
Hab,cb = √ (Tr2 H)ac = 0.
3 b=1
3 b=1
3 b=1
3

4


√ Z |Ω⟩ + |ψ⊥ ⟩ with |ψ⊥ ⟩ =
Decomposing |ψ⟩ = Tr
3

T2
a,b Wab |ab⟩ ⊥ |Ω⟩, we get Tr(H(|ψ⟩⟨ψ|) ) =
Tr(H T2 |ψ⟩⟨ψ|) = Tr(H T2 |ψ⊥ ⟩⟨ψ⊥ |) = Tr(HX) for every H ∈ 27, where X = (|ψ⊥ ⟩⟨ψ⊥ |)T2 has entries
Xab,cd = Wad Wcb . Thus P27 ((|ψ⟩⟨ψ|)T2 ) = P27 (XS ) with XS = PSym2 XPSym2 ∈ Herm(Sym2 (C3 )).
We compute the orthogonal projection formula on Herm(Sym2 (C3 )) = 1 ⊕ 8 ⊕ 27. For any

P

A ∈ Herm(Sym2 (C3 )), its 1-component is A1 = Tr6A PSym2 with ∥A1 ∥2F = 16 (Tr A)2 . For any traceless
B ∈ Herm(C3 ), the operator L(B) = PSym2 (B ⊗ I3 + I3 ⊗ B)PSym2 ∈ 8 satisfies Tr2 (L(B)) = 12 ((3B +
(Tr B)I3 ) + 2B) = 52 B and ∥L(B)∥2F = 2 Tr(Tr2 (L(B))B) = 5∥B∥2F . Setting B = 25 (Tr2 (A) − Tr3A I3 )
4
yields Tr2 (A − A1 − L(B)) = 0, so A8 = L(B) has ∥A8 ∥2F = 5∥B∥2F = 45 ∥ Tr2 (A)∥2F − 15
(Tr A)2 . By
1
4
1
1 ⊥ 8 ⊥ 27 and 6 − 15 = − 10 ,
∥P27 (A)∥2F = ∥A∥2F −

4
1
∥ Tr2 (A)∥2F +
(Tr A)2 .
5
10

(10)

Now evaluate the three invariants of XS = 14 (X + F X + XF + F XF ) using Xab,cd = Wad Wcb and
Tr(W ) = 0:
• Tr(X) =
1
2
2 ∥W ∥F .

P

2
2
a,b |Wab | = ∥W ∥F

and Tr(F X) =

a,b Wbb Waa = | Tr W |

P

2 = 0, so Tr(X ) =
S

• ∥XS ∥2F = 14 (Tr(X 2 ) + 2 Tr(XF X) + Tr((F X)2 )). Direct index contraction gives Tr(X 2 ) =
P
∥W ∥4F , Tr(XF X) = a,b,c,d Wad Wdb Wac Wcb = ∥W 2 ∥2F , and
Tr (F X)2


=

X

Wbd Wdb

X

Wca Wac


2

= Tr(W 2 ) ,

a,c

b,d

whence ∥XS ∥2F = 41 (∥W ∥4F + 2∥W 2 ∥2F + | Tr(W 2 )|2 ).
• For T = Tr2 (XS ), (Tr2 X)ac = (W W † )ac , (Tr2 (F X))ac = Tr(W )Wca = 0, (Tr2 (XF ))ac =
P
Tr(W )Wac = 0, and (Tr2 (F XF ))ac = b Wbc Wba = (W † W )ac , giving T = 14 (W W † + W † W ).
By trace cyclicity Tr(W W † W † W ) = Tr(W 2 (W 2 )† ) = ∥W 2 ∥2F , so
∥T ∥2F =


1
1
1
2
Tr (W † W )2 + ∥W 2 ∥2F =
∥W ∥4F + Tr(W 2 ) − ∥W 2 ∥2F ,
8
8
2

where the second equality substitutes the adjugate identity (6).
Inserting Tr(XS ), ∥XS ∥2F , and ∥T ∥2F into (10) gives
∥P27 (XS )∥2F =

1

4

−

1
1
1
1
1
1
2
Tr(W 2 ) +
+
∥W ∥4F +
−
+
∥W 2 ∥2F ,
10 40
4 20
2 10

which is precisely the identity in (8). By Cauchy–Schwarz | Tr(W 2 )|2 ≤ ∥W ∥4F and Lemma 2.1
7
3
27
4
∥W 2 ∥2F ≤ 12 ∥W ∥4F , we obtain ∥P27 (XS )∥2F ≤ ( 40
+ 51 + 10
)∥W ∥4F = 27
40 ∥W ∥F ≤ 40 .
Finally, for any H ∈ 27 and unit |ψ⟩ ∈ C9 , Cauchy–Schwarz
yields |⟨ψ|H T2 |ψ⟩| =
q
| Tr(HP27 ((|ψ⟩⟨ψ|)T2 ))| ≤ ∥H∥F ∥P27 ((|ψ⟩⟨ψ|)T2 )∥F
M T2 ||Ω⟩⊥ =

3
T2
4 I8 + H ||Ω⟩⊥
9/16
i.e., r2 ≤ 27/40
= 56 .

27
40 ∥H∥F ,
have M T2 ≥

≤

and M T2 |Ω⟩ = 3|Ω⟩, we

proving (9).

0 whenever

q

Because

27
40 r

≤

3
4,

Lemma 2.3 (Constrained R8 Cubic Lower Bound and Exact Rational Certificate). Let y =
P
P
(y1 , . . . , y8 ) ∈ R8 satisfy 8j=1 yj = 0, 8j=1 yj2 = r2 with r > 0, and yj ≥ −ar for all j, where
a=

q

27
40 . Then
8
X

yj3 ≥ −γ27 r3 > −

j=1

where γ27 = 138
245

q

8812 3
11
r > − r3 ,
16065
20

27
16
√
40 + 49 15 ≈ 0.547080 (for r = 0 all expressions vanish).
T
3
H ∈ 27 satisfies 2 Tr((H 2 )3 ) ≥ − 11
10 ∥H∥F .

5

(11)
In particular, every


Proof. Since r > 0, assume by homogeneity that r = 1. On the compact constraint set K = {y ∈
P
P
R8 : yj = 0, yj2 = 1, yj ≥ −a}, linear independence constraint qualification (LICQ) holds at
every point: for p = 0 active inequality constraints the gradients 1 and 2y are linearly independent
since y ⊥ 1 and ∥y∥2 = 1; for p = 1 (say y8 = −a), linear dependence of 1, 2y, e8 would force
y1 = · · · = y7 = a/7 and thus 1 = ∥y∥22 = 87 a2 = 27
, impossible; and p ≥ 2 is infeasible because
P8 353
27
2
2a = 20 > 1. Hence the minimum of f (y) = j=1 yj on K is attained at a Karush–Kuhn–Tucker
(KKT) point with p ∈ {0, 1} boundary coordinates yj = −a, while the remaining 8 − p interior
coordinates satisfy 3yj2 + 2µyj + λ = 0 and take at most two distinct values.
Case p = 0: All 8 coordinates are interior and take at most two values: q ∈ {1, . . . , 7} copies
of u <q
0 and 8 − q copies of v > 0, uniquely fixed by qu + (8 − q)v = 0 and qu2 + (8 − q)v 2 = 1 to
q
p
p
q
√ 2q−8 . For q = 1, u = − 7/8 < − 27/40 = −a
u = − 8−q
8q , v =
8(8−q) , with cubic sum f =
8q(8−q)

(since 78 > 27
40 ), so q = 1 is infeasible in K. For q ≥ 2, f is strictly increasing in q, so its minimum is
11
(since 61 < 121
at q = 2: f = − √496 = − √16 > − 20
400 ).
Case p = 1: Without loss of generality y8 = −a, so the remaining 7 coordinates satisfy
P7
P7
a
2
2
j=1 yj = a and
j=1 yj = 1 − a . Shift to centered variables zj = yj − 7 (j = 1, . . . , 7), which
P7
obey j=1 zj = 0 and
7
X

v 2 :=

zj2 = (1 − a2 ) −

j=1

Expanding j=1 yj3 = −a3 +
8
gives
v 2 = 35
P8

8
X

a2
8 27
8
= 1− ·
=
.
7
7 40
35

P7
a 3
a3
3a 2
27
3
3
2
j=1 (zj + 7 ) = −a + 49 + 7 v +
j=1 zj and substituting a = 40 ,

P7

yj3 =

7
7
X
X
27
24 
138
+
a+
zj3 = −
a+
zj3 .
49 40 245
245
j=1
j=1

 48

−

j=1

·

P
P
On the R7 sphere { 7j=1 zj = 0, 7j=1 zj2 = v 2 }, the unconstrained cubic minimum is attained at
(1, 6) split and equals − √542 v 3 . Squaring the coefficient confirms

25
42
yielding


8
35

3

=

25 · 512
256
=
=
42 · 42875
492 · 15

138
3
j=1 yj ≥ −γ27 with γ27 = 245

P8

q

27

q40


16
√
49 15

2

,

√ . Finally, since 27 · 172 = 7803 < 7840 = 40 · 142
+ 4916
15

14
7
√1
and 272 = 729 < 735 = 15 · 72 , we have 27
40 < 17 and 15 < 27 , giving the purely rational upper
bound
8812
11
138 14 16 7
γ27 <
·
+
·
=
<
(as 8812 · 20 = 176240 < 176715 = 11 · 16065).
245 17 49 27
16065
20
11
Comparing √16 < γ27 < 20
completes the proof of (11). Applying (11) to the 8 eigenvalues of
11
H T2 ||Ω⟩⊥ (which satisfy Lemma 2.2) yields 2 Tr((H T2 )3 ) ≥ − 10
∥H∥3F .

Theorem 2.4 (Complete Global Non-PPT Stability on A+ — Zero Open Annulus). For every
operator M = Miso + H ∈ A+ (PPT or entangled, without restriction on radius r = ∥H∥F or
partial-transpose negativity),
3 11
2
243
ΦC (M ) −
≥ r2
− r + r2
4
2 10
9


= r

2

2
99
r−
9
40

" 

2

111
+
800

#

≥

111 2
r ≥ 0,
800

(12)

with equality if and only if M = Miso = 32 PSym2 .
Proof. Substitute the exact expansion (4), the Cauchy–Schwarz positive-cone bound (5), and
Lemma 2.3:
243
3
2
11
2
99
ΦC (M ) −
≥ r2 + r4 − r3 = r2
r−
4
2
9
10
9
40
" 

6

2

111
+
800

#

≥

111 2
r ≥ 0.
800


Figure 1: Complete global non-PPT closure on A+ (Theorem 2.4). (a) Normalized excess (ΦC (M ) −
243
2
8
4 )/r : the prior unconstrained R bound [3] dipped negative on the open annulus, whereas the
3
2 2
99 2
27-irrep bound 2 − 2γ27 r + 9 r and its rational certificate 29 (r − 40
) + 111
800 stay strictly above
111
≈
0.1388
>
0
for
all
r
>
0.
(b)
Complete
certified
(r,
c)
phase
diagram
showing the universal
800
p
p
PPT ball r ≤ 5/6 ≈ 0.913, the 27-irrep negativity cap c ≤ 27/40 r − 3/4, and key boundary
states MΩ⊥ , Moff , and 9|Ω⟩⟨Ω|.
(The quadratic discriminant is (11/10)2 − 4(2/9)(3/2) = −37/300 < 0.) Equality requires r = 0, i.e.,
M = Miso .
Corollary 2.5 (Unconditional Global Bosonic p3 -Moment Inequality). Let ρ ∈ D(Sym2 (C3 )) be
any bosonic two-qutrit density matrix with maximally mixed single-qutrit marginals Tr2 (ρ) = 13 I3
(PPT or entangled), with purity p2 (ρ) = Tr(ρ2 ) ∈ [ 16 , 1] and cubic moments p3 (ρ) = Tr(ρ3 ),
T2 3
pPT
3 (ρ) = Tr((ρ ) ). Then
p3 (ρ) + pPT
3 (ρ)

1
1
37
1
≥ p2 (ρ) −
+
p2 (ρ) −
,
2
72
4800
6


(13)

with equality if and only if ρ = 16 PSym2 . Moreover, ρ is guaranteed to be PPT whenever p2 (ρ) ≤
5
43
1
6 + 486 = 243 .
1
3
Proof. Set M = 9ρ ∈ A+ . Then r2 = ∥M ∥2F − 27
2 = 81(p2 (ρ) − 6 ), Tr(M ) = 729p3 (ρ), and
81/4
1
111
37
Tr((M T2 )3 ) = 729pPT
3 (ρ). Dividing (12) by 1458 = 18 · 81 gives (13) since 1458 = 72 and 800·18 = 4800 .
5
The PPT purity threshold follows from Lemma 2.2: r2 = 81(p2 (ρ) − 16 ) ≤ 56 ⇐⇒ p2 (ρ) ≤ 16 + 486
=
43
.
243

Remark 2.6 (Contrast with p3 -PPT Entanglement Criteria and Empirical Sharp Ratio 32 ). In the
randomized-measurement framework of Elben et al. [7] and Yu–Imai–Gühne [8], PPT states obey
2
pPT
3 (ρ) ≥ p2 (ρ) , whereas entangled states can violate this inequality substantially. Corollary 2.5
proves that adding the direct cubic purity p3 (ρ) restores an unconditional linear-in-p2 global lower
bound across all maximally-marginal bosonic two-qutrit states regardless of entanglement. Note
also that the universal negativity ceiling c ≤ 3 shown in Figure 1(b) follows immediately on A+
P
from Tr1 (M ) = Tr2 (M ) = 3I3 : writing M = s |ϕs ⟩⟨ϕs | with symmetric coefficient matrices
P
P
P
Φs = ΦTs ∈ C3×3 (so Φ∗s = Φ†s and s Φs Φ†s = s Φ†s Φs = 3I3 ), any unit vector |v⟩ = a,b Vab |ab⟩
q
P

q
P

†
2
2
T † 2
(∥V ∥F = 1) satisfies |⟨v|M T2 |v⟩| = | s Tr(V † Φs V T Φ†s )| ≤
s ∥Φs V ∥F
s ∥V Φs ∥F = 3∥V ∥F =
3. Furthermore, adversarial sampling across 500 random convex combinations of SU(3)-rotated
extremal states in A+ (tests/test_adversarial.py) indicates that the exact global infimum of
P
3
2
(ΦC (M ) − 243
at the off-diagonal bosonic state Moff = 3 1≤i<j≤3 |ψij ⟩⟨ψij |, where
4 )/r is √
2 , attained
p
|ψij ⟩ = (|ij⟩ + |ji⟩)/ 2 (r = 27/2, c = 3/2; Open Problem 6.1).

P

7


3

Universal Rank-2 SNF Classification and All-k Prime-3 Exterior
QFT Law

ab )
2πi/m
For integers m ≥ k ≥ 1, let Fm = (ωm
As
0≤a,b<m (ωm = e √ ) be the discrete Fourier matrix.
√
P
k
4
established in [3, 4], the exterior-power 4-norm ∥Λ (Fm / m)∥4 = |I|=|J|=k | det((Fm / m)I,J )|4
reduces by character orthogonality over Zkm to the exact Smith Normal Form master formula

√
4
Λk (Fm / m) 4 =

1
(k!)2 mk

sgn(σ1 σ2 σ3 σ4 )

X
(σ1 ,σ2 ,σ3 ,σ4 )∈Sk4

k
Y

gcd m, di (W ) ,


(14)

i=1

where W = Pσ1 + Pσ2 − Pσ3 − Pσ4 ∈ Zk×k has Smith Normal Form SNF(W ) = (d1 , . . . , dr , 0, . . . , 0)
with d1 | d2 | · · · | dr [14] (r = rank(W ) ≤ k − 1, since every row and column of W sums to 0) and
P
gcd(m, 0) := m. Expanding gcd(m, d) = u|d φ(u) eu (m) where eu (m) := 1u|m yields a finite divisor
expansion in powers m−r (0 ≤ r ≤ k − 1).
P
At rank 0 (m0 ), the constant term is LQFT
= kj=0 (−1)j (k − j + 1)/j! [3]. At rank 1 (m−1 ), [4]
k
proved via second-order Euler generating functions that only SNF ∈ {(1), (2)} occur for all k. We
now completely classify the rank-2 (m−2 ) invariant factors for every k ≥ 3 and derive the exact all-k
prime-3 law.
Theorem 3.1 (Universal Rank-2 SNF Classification, Odd-Prime-≥ 5 Immunity, and All-k Prime-3
Law). Let k ≥ 3 and W = Pσ1 + Pσ2 − Pσ3 − Pσ4 with rank(W ) = 2. Then:
1. Universal 2 × 2 minor ceiling, (1, 4) exclusion, & odd-prime-≥ 5 immunity: Every
2 × 2 submatrix M of W satisfies | det(M )| ≤ 4, and SNF(W ) ̸= (1, 4) for every k ≥ 3.
Consequently,

SNF(W ) ∈ (1, 1), (1, 2), (1, 3), (2, 2)
(15)
√
for every k ≥ 3, and no prime p ≥ 5 ever enters the O(1/m2 ) coefficient of ∥Λk (Fm / m)∥44 .
2. Exact all-k prime-3 generating function and coefficient: The unique rank-2 class
divisible by 3, namely SNF(W ) = (1, 3), arises exclusively from a saturated 3 × 3 block of
permutation-matrix type ±W3 = ±(2Pτ − Pπ1 − Pπ2 ) (three disjoint permutations on 3 indices,
all 24 realizations having sgn = +1) paired with a rank-0 configuration on the remaining k − 3
1 P
indices. Its normalized signed count S(1,3) (k) = (k!)
2
SNF=(1,3) sgn has the exact generating
function [15]
∞
X
2x3 e−x
,
(16)
G(1,3) (x) =
S(1,3) (k) xk =
3(1 − x)2
k=3
√
so for every k ≥ 3 the exact coefficient of e3 (m)/m2 in ∥Λk (Fm / m)∥44 is strictly positive and
given by
(2)
C3 (k)

X (−1)j (k − 2 − j)
4 QFT
4 k−3
= 2 S(1,3) (k) = Lk−3 =
3
3 j=0
j!

=

4(k − 1)
1
+O
3e
(k − 1)!


> 0.

(17)

Proof. (1) Every row (and column) of W = Pσ1 + Pσ2 − Pσ3 − Pσ4 is the sum of two +1’s and two
−1’s, so its entries lie in {−2, −1, 0, 1, 2}, its positive mass is at most +2, its negative mass is at
least −2, its ℓ1 -norm is at most 4, and its total sum is 0. Therefore any two entries (u, v) in the
same row (or same column) satisfy |u| + |v| + |u + v| ≤ 4 (because the remaining entries in that line
sum to −(u + v) with ℓ1 -mass at most 4 − (|u|
+ |v|)). In particular, if u = 2 then v ∈ {−2, −1, 0}.

a
b
Consider any 2 × 2 submatrix M = c d of W . If max(|a|, |b|, |c|, |d|) ≤ 1, then | det M | ≤ 2.
Otherwise, up to permuting rows/columns and negating W , assume a = 2, so b, c ∈ {−2, −1, 0}.
Testing the five possibilities for d ∈ {−2, −1, 0, 1, 2} under |b|+|d|+|b+d| ≤ 4 and |c|+|d|+|c+d| ≤ 4:
8


• d = 2: bc ∈ [0, 4], so 2d − bc = 4 − bc ∈ [0, 4], with | det M | = 4
| det M | = 3 ⇐⇒ b = c = −1;

⇐⇒

bc = 0 and

• d = −2: |b| + 2 + |b − 2| ≤ 4 and b ≤ 0 force b = 0, similarly c = 0, giving det M = −4;
• d = 1: bc ∈ {0, 1, 2, 4}, so 2d − bc = 2 − bc ∈ {−2, 0, 1, 2};
• d = −1: |b| + 1 + |b − 1| ≤ 4 forces b, c ∈ {−1, 0}, so 2d − bc = −2 − bc ∈ {−3, −2} (reaching
−3 iff b = c = −1);
• d = 0: det M = −bc ∈ {−4, −2, −1, 0} (reaching −4 iff b = c = −2).
Thus | det M | ≤ 4 unconditionally, so the determinantal divisor d1 d2 = gcd{det M : M is 2 × 2} ∈
{1, 2, 3, 4} [14]. Since d1 | d2 , the only remaining candidate to exclude is (d1 , d2 ) = (1, 4).
Suppose for contradiction that SNF(W ) = (1, 4), so 4 | det M for every 2 × 2 submatrix M while
W has at least one odd entry (±1) and at least one 2 × 2 submatrix M0 with | det M0 | = 4. From
2 −2 
2 0
the classification above,
M
(up
to
symmetries)
is
either
Type
I
(all
entries
even:
or
0
0
±2
−2
0 )

2
0
or Type II ( −1 2 ).
2 0 in rows {1, 2} and columns {1, 2}. Because row 2 sums
• Type II obstruction: Place M0 = −1
2
to 0 with positive mass +2 already used and negative entry −1, there is a column
j ≥ 3 with
2 W1,j 
W2,j = −1. The 2×2 minor on rows {1, 2} and columns {1, j} is det −1
=
W
−2. Since
1,j
−1
W1,j ∈ {−2, −1, 0} (as W1,1 = 2) and 4 | (W1,j − 2), we are forced to W1,j = −2. But then
column j contains both W1,j = −2 and W2,j = −1, giving negative column mass ≤ −3 < −2,
a contradiction.


• Type I obstruction: Suppose M0 lies in rows {1, 2} and columns {1, 2} and has all even entries
(W1,1 = 2). If any entry in rows {1, 2} (or symmetrically in columns {1, 2}) is odd, then for
0 , an odd W
M0 = 20 ±2
j} and an odd
1,j yields minor ∓2W1,j ≡ 2 (mod 4) on columns {2,
2 −2 
W2,j yields minor 2W2,j ≡ 2 (mod 4) on columns {1, j}; for M0 = −2
,
the minors on
0
columns {2, j} and {1, j} are −2W2,j and 2(W1,j + W2,j ), which cannot both be 0 (mod 4)
unless both W1,j and W2,j are even. Thus every entry in rows {1, 2} and columns {1, 2} is
even. Finally, for any odd entry Wi,j with i, j ≥ 3, the minor on rows {1, i} and columns {1, j}
satisfies 2Wi,j − W1,j Wi,1 ≡ 2Wi,j ≡ 2 (mod 4), again contradicting 4 | d1 d2 .
Hence SNF(W ) ∈ {(1, 1), (1, 2), (1, 3), (2, 2)} for every k ≥ 3, and no prime p ≥ 5 divides any rank-2
invariant factor.
(2) Suppose SNF(W ) = (1, 3), so 3 | det M for all 2 × 2 minors M and some 2 × 2 minor has
| det M | = 3. By the five-case
check above,
up to row/column permutations and negation of W , M
2 −1 
2 −1 
is either MA = −1 2 or MB = −1 −1 in rows {1, 2} and columns {1, 2}. In case MB , row 2 has
negative mass −2 exhausted and positive mass +2 in columns ≥ 3; choose j ≥ 3 with W2,j ∈ {1, 2}.
−1 W 
Requiring 3 | det −1 W1,j
= W1,j − W2,j with W1,j ∈ {−1, 0} forces W2,j = 2 and W1,j = −1,
2,j
reducing to MA on rows {1, 2} and columns {1, j}. In case MA , row 1 has a unique further nonzero
entry W1,j = −1 (j ≥ 3) and row 2 has a unique further nonzero
entry W2,j ′ = −1 (j ′ ≥ 3). If j ̸= j ′ ,

2 0
the minor on rows {1, 2} and columns {1, j ′ } is det −1
−1 = −2 ̸≡ 0 (mod 3), contradiction; hence
′
j = j (say j = 3). Symmetrically, columns 1 and 2 have their unique remaining −1 entries in a
common row i = 3. Because rank(W ) = 2 and rows 1, 2 are supported on columns {1, 2, 3}, row 3
must equal −(row 1 + row 2) = (−1, −1, 2, 0, . . . ), exhausting both positive (+2) and negative (−2)
masses of columns {1, 2, 3}. Every remaining row r ≥ 4 therefore vanishes on {1, 2, 3} and, being a
linear combination of rows 1, 2, vanishes identically. Thus W decomposes as a direct sum of ±W3
on a 3 × 3 block I × J (W3 = 2Pτ − Pπ1 − Pπ2 with τ, π1 , π2 the three mutually disjoint bijections
I → J) and 0(k−3)×(k−3) on ([k] \ I) × ([k] \ J).
2

We count the signed realizations of SNF(W ) = (1, 3). There are k3 choices of (I, J). When the
3 × 3 block is +W3 (and symmetrically for −W3 ), its three +2 entries fix σ1 (i) = σ2 (i) = τ (i) ∈ J
for all i ∈ I, forcing σ1 , σ2 to preserve the partition I ⊔ ([k] \ I) → J ⊔ ([k] \ J); simultaneously, the
9


√
(2)
k
2
4
Table 1: Exact all-k rank-2 prime-3 coefficient C3 (k) = 43 LQFT
k−3 of e3 (m)/m in ∥Λ (Fm / m)∥4
(Theorem 3.1) versus the Euler asymptote 4(k−1)
3e . Values for k = 3, 4, 5 match the exhaustive SNF
censuses of [3, 4] and Theorem 4.1 identically.
(2)

(2)

k

LQFT
k−3

Exact S(1,3) (k)

Exact C3 (k)

Decimal C3 (k)

Asymptote 4(k−1)
3e

3
4
5
6
7
8

1
1
3/2
11/6
53/24
103/40

2/3
2/3
1
11/9
53/36
103/60

4/3
4/3
2
22/9
53/18
103/30

1.3333
1.3333
2.0000
2.4444
2.9444
3.4333

0.9810
1.4715
1.9620
2.4525
2.9430
3.4335

(2)

Figure 2: (a) Exact all-k rank-2 prime-3 coefficient C3 (k) = 43 LQFT
k−3 > 0 (Theorem 3.1) rapidly
locking onto the Euler asymptote 4(k−1)
3e . (b) Monte Carlo cloud of 1,500 unit-norm traceless
matrices W ∈ sl3 (C) in the (∥W 2 ∥2F , | Tr(W 2 )|2 ) invariant plane, colored by ∥P27 ((|ψ⟩⟨ψ|)T2 )∥2F =
7
1
3
27
2 2
2 2
40 + 5 | Tr(W )| + 5 ∥W ∥F (Lemma 2.2), attaining the sharp 40 summit at normal collinear W
7
and the 40 floor at nilpotent E12 .
six −1 entries in I × J exhaust the two negative units in every row of I, forcing σ3 (I) = σ4 (I) = J
(so no permutation mixes I with [k] \ I) and requiring σ3 |I , σ4 |I to be disjoint derangements of τ on
I → J. Because 3 elements admit exactly D3 = 2 derangements—namely τ ◦ (123) and τ ◦ (132)—the
unordered pair {σ3 |I , σ4 |I } is uniquely determined. Thus choosing the global sign ±1 (2 choices),
τ : I → J (3! = 6 choices), and the ordering of (σ3 |I , σ4 |I ) (2 choices) gives 2 · 6 · 2 = 24 blocks, each
having sign +1 since (123), (132) are even 3-cycles (sgn(τ )2 sgn(π1 ) sgn(π2 ) = +1). On the decoupled
4 , whose
(k − 3) × (k − 3) zero block, the restrictions form an arbitrary rank-0 configuration in Sk−3
signed sum is ((k − 3)!)2 LQFT
k−3 (reordering I, J multiplies all four permutations by identical factors
p, q ∈ Sk , preserving sgn(σ1 σ2 σ3 σ4 )). Hence
1
k
S(1,3) (k) =
2
(k!) 3

!2

· 24 · ((k − 3)!)2 LQFT
k−3 =

24 QFT
2
Lk−3 = LQFT
.
2
(3!)
3 k−3

j
QFT xn = (P∞ (−x) )(P∞ (r + 1)xr ) = e−x , multiplying by 2 x3 gives (16), and
n=0 Ln
j=0 j!
r=0
3
(1−x)2
(2)
4 QFT
n+2
QFT
gcd(m, 3) = 1 + 2e3 (m) yields C3 (k) = 2S(1,3) (k) = 3 Lk−3 . Because Ln
= e + O(1/(n + 2)!)
and LQFT
≥
1
for
all
n
≥
0
[4],
(17)
holds
with
strict
positivity
for
all
k
≥
3.
n

Since

P∞

10


Table 2: Complete 32-class Smith Normal Form histogram of S54 (207,360,000 = 1204 quadruples;
signed sum identically 0; certified by src/s5_snf_census.c and verified against m = 1, . . . , 4 zeros,
m = 5, . . . , 9 Hodge dualities, and direct DFT minors m = 5, . . . , 10 to < 10−14 ). Primes 7 and 11
enter simultaneously at rank 4.
SNF(W )

r

Raw count

Signed sum

SNF(W )

r

Raw count

Signed sum

(0, 0, 0, 0, 0)
(1, 0, 0, 0, 0)
(2, 0, 0, 0, 0)
(1, 1, 0, 0, 0)
(1, 2, 0, 0, 0)
(1, 3, 0, 0, 0)
(2, 2, 0, 0, 0)
(1, 1, 1, 0, 0)
(1, 1, 2, 0, 0)
(1, 1, 3, 0, 0)
(1, 1, 4, 0, 0)
(1, 1, 5, 0, 0)
(1, 1, 6, 0, 0)
(1, 2, 2, 0, 0)
(2, 2, 2, 0, 0)
(1, 1, 1, 1, 0)

0
1
1
2
2
2
2
3
3
3
3
3
3
3
3
4

37,080
1,456,800
13,200
20,275,200
698,400
14,400
9,000
88,132,800
11,467,200
652,800
72,000
14,400
33,600
412,800
6,000
48,283,200

+37,080
−146,400
+13,200
0
−79,200
+14,400
+9,000
+1,262,400
−456,000
−192,000
+72,000
−14,400
+33,600
−67,200
+6,000
−1,598,400

(1, 1, 1, 2, 0)
(1, 1, 1, 3, 0)
(1, 1, 1, 4, 0)
(1, 1, 1, 5, 0)
(1, 1, 1, 6, 0)
(1, 1, 1, 7, 0)
(1, 1, 1, 8, 0)
(1, 1, 1, 9, 0)
(1, 1, 1, 10, 0)
(1, 1, 1, 11, 0)
(1, 1, 2, 2, 0)
(1, 1, 2, 4, 0)
(1, 1, 2, 6, 0)
(1, 1, 3, 3, 0)
(1, 2, 2, 2, 0)
(2, 2, 2, 2, 0)

4
4
4
4
4
4
4
4
4
4
4
4
4
4
4
4

24,940,800
4,291,200
2,073,600
414,720
806,400
86,400
172,800
28,800
57,600
11,520
2,592,000
115,200
57,600
14,400
115,200
2,880

+1,094,400
+604,800
−1,152,000
+414,720
−576,000
−28,800
+57,600
+28,800
−57,600
+11,520
+633,600
+115,200
+57,600
+14,400
−115,200
+2,880

Total across all 32 classes: Raw = 207,360,000 = 1204 , Signed = 0, Prime spectrum = {2, 3, 5, 7, 11}.

4

Complete 32-Class Quintic S54 SNF Law, Prime-{2, 3, 5, 7, 11} Arithmetic, and Zero-Resurgence Parity Drops

We now resolve the quintic exterior power k = 5. By left S5 -invariance of SNF(Pσ1 + Pσ2 − Pσ3 − Pσ4 )
and sgn(σ1 σ2 σ3 σ4 ), setting σ4 = id reduces the 1204 = 207,360,000 quadruples of S54 to 1203 =
1,728,000 triples (each multiplied by 120). Using exact 64-bit integer unimodular Smith Normal
Form reduction (src/s5_snf_census.c, executing in < 0.3 s with zero floating-point operations
and compiled/verified inside tests/test_adversarial.py), we obtain the complete 32-class SNF
census reported in full in Table 2.
Theorem 4.1 (Exact Prime-{2, 3, 5, 7, 11} Quintic Exterior QFT Law). For every integer m ≥ 1
(including exact vanishing for m ∈ {1, 2, 3, 4}), writing ed = ed (m) = 1d|m , the quintic exterior-power
√
4-norm of the m-dimensional QFT Fm / m is given identically by
11
29
√
− 37
− 31
103
4
4 + 12 e2
8 − 8 e2 + 2e3
Λ5 (Fm / m) 4 =
+
+
40
m
m2
179
425
− 12 e2 − 22e3 + 10e4 − 4e5 + 14
3 e6
+ 4
m3
496
1  171
+ 4 −
+ 71e2 + 24e3 − 120e4 +
e5 − 56e6
m
5
5 

− 12e7 + 16e8 + 12e9 − 16e10 + 8e11 .

(18)

In particular: (i) primes 7 and 11 enter the exterior QFT hierarchy simultaneously at k = 5
via (1, 1, 1, 7, 0) (−28,800 · φ(7)/14,400 = −12e7 /m4 ) and (1, 1, 1, 11, 0) (+11,520 · φ(11)/14,400 =
+8e11 /m4 ); (ii) (18) satisfies the four vanishing identities m = 1, 2, 3, 4 and all five Hodge dualities
√
√
14
421
∥Λ5 (Fm / m)∥44 = ∥Λm−5 (Fm / m)∥44 at m = 5, 6, 7, 8, 9 (1, 1, 97 , 23
16 , 9 ), as well as m = 10 : 250 ,
−14
agreeing with direct complex DFT minor sums to < 10 .
Proof. Substitute the 32 signed class totals of Table 2 into (14) (with denominator (5!)2 = 14,400),
Q
Q
P
expand each product ri=1 gcd(m, di ) = ri=1 ui |di φ(ui )eui (m) using ea eb = elcm(a,b) , and collect
coefficients of eu (m)/mr for each rank r ∈ {0, 1, 2, 3, 4}. The exact Möbius reduction is verified
independently in Layer 1 (C10) and Lean 4 (t24–t26). Specifically:
• Rank 0: 37,080/14,400 = 103/40 = LQFT
.
5
11


11
• Rank 1: (−146,400 + 13,200(1 + e2 ))/14,400 = − 37
4 + 12 e2 , matching the universal all-k rank-1
QFT
law of [4] (∆1 (5) = 12 L3
= 11
12 ).
29
• Rank 2: (−79,200(1 + e2 ) + 14,400(1 + 2e3 ) + 9,000(1 + 3e2 ))/14,400 = − 31
8 − 8 e2 + 2e3 ,
(2)

matching Theorem 3.1 (C3 (5) = 2).
• Rank 3 and Rank 4: Collecting all 8 rank-3 classes and 17 rank-4 classes yields the exact m−3 and
m−4 numerators of (18); note that gcd(m, 7) = 1+6e7 on (1, 1, 1, 7, 0) gives −28,800·6/14,400 =
−12e7 , while gcd(m, 11) = 1 + 10e11 on (1, 1, 1, 11, 0) gives +11,520 · 10/14,400 = +8e11 .
Independent verification of the C census against direct complex DFT minor sums for m = 5, . . . , 10
(test_direct_dft_lambda5_matches_closed_form) confirms agreement to < 10−14 across all six
dimensions, including m = 7 (7 | m, value 97 ).
Corollary 4.2 (Permanent Zero-Resurgence Parity Drops for Every Even m = 2t ≥ 16). Write
√
Λ5 (m) := ∥Λ5 (Fm / m)∥44 . For m = 2t with t ∈ {3, 4, 5, 6, 7}, the sequence rises strictly (Λ5 (2t) <
Λ5 (2t + 1)). For every integer t ≥ 8 (i.e., every even dimension m = 2t ≥ 16), Λ5 experiences a
permanent strict parity drop with zero resurgence:
Λ5 (2t) > Λ5 (2t + 1)

(∀ t ≥ 8).

(19)

14
Proof. For t ∈ {3, 4, 5, 6, 7}, direct rational evaluation of (18) gives Λ5 (6) = 1 < 97 = Λ5 (7), 23
16 < 9 ,
421
18685
25386 397
53115
99089
250 < 14641 , 216 < 28561 , and 9604 < 50625 . At t = 8 (16 → 17) and t = 9 (18 → 19), exact
evaluation gives strict drops:

818101
8309 169228
−
=
> 0,
4096
83521
342102016
18317 14292
609887
Λ5 (18) − Λ5 (19) =
−
=
> 0.
8748
6859
60002532
Λ5 (16) − Λ5 (17) =

For all t ≥ 10, we construct uniform residue-free envelopes from (18). For any even m = 2t (e2 = 1),
dropping positive divisor indicators and setting negative indicators to 1 yields
Λ5 (2t) ≥ LBeven (t) :=

25
15
50
836
103
−
−
−
−
,
2
3
40
3(2t) 2(2t)
3(2t)
5(2t)4

11
25
31
29
15 179
425
50
171
since − 37
4 + 12 = − 3 , − 8 − 8 = − 2 , 4 − 12 −22−4 = − 3 , and − 5 +71−120−56−12−16 =
836
− 5 . For any odd u = 2t + 1 (e2 = e4 = e6 = e8 = e10 = 0), setting positive odd-divisor indicators
to 1 and negative ones to 0 yields

Λ5 (2t + 1) ≤ UBodd (2t + 1) :=

103 37
15
179 109
−
− 2+ 3+ 4 ,
40
4u 8u
4u
u

15
171
496
4
4
since − 31
8 + 2 = − 8 and − 5 + 24 + 5 + 12 + 8 = 109. Clearing denominators by 120 t (2t + 1) > 0
gives the exact degree-7 polynomial numerator

P7 (t) := 120 t4 (2t + 1)4 LBeven (t) − UBodd (2t + 1)


= 880t7 − 5380t6 − 26380t5 − 54579t4 − 48428t3 − 32321t2 − 10282t − 1254.
Substituting t = s + 10 (s ≥ 0) produces an exact polynomial with all eight coefficients strictly
positive:
P7 (s + 10) = 880s7 + 56220s6 + 1498820s5 + 21356421s4
+ 171788412s3 + 742967439s2 + 1379498898s + 184445826 > 0

(∀ s ≥ 0).

Therefore Λ5 (2t) ≥ LBeven (t) > UBodd (2t + 1) ≥ Λ5 (2t + 1) for all t ≥ 10, completing the proof of
(19).
12


√
Figure 3: (a) Exact quintic exterior QFT 4-norm ∥Λ5 (Fm / m)∥44 for m = 5, . . . , 22 (Theorem 4.1),
highlighting multiples of 7 and 11, the limit LQFT
= 103
5
40 = 2.5750, the column-wise 2-design
benchmark, and the onset of permanent parity drops at 16 → 17. (b) Exact parity drops ∆5 (t) =
11
Λ5 (2t) − Λ5 (2t + 1) for t = 8, . . . , 24 compared against the leading asymptote 24t
and the residue-free
lower bound P7 (t)/(120t4 (2t + 1)4 ) > 0 (∀t ≥ 10, Corollary 4.2).
Remark 4.3 (Strict Dominance Over the Column-Wise Complex 2-Design Benchmark). Let
CkC /k! = (k + 1)/(1 + 1/k)k denote the universal complex projective 2-design normalization constant
from [2, 11, 12]; for k = 5, C5C /5! = 55 · 6/65 = 3125
1296 ≈ 2.4113. By exact rational verification (C16,
3125 Q4
Lean t29), Λ5 (m) > 1296
(1
−
j/m)
for
all
m ≥ 5, approaching the exact asymptotic excess
j=0
103/40
16686
≈ 1.0679 > 1 (Figure 3(a)).
= 15625
ratio LQFT
/(C5C /5!) = 3125/1296
5

5

Five-Layer Verification Architecture and Reproducibility

Every algebraic identity, rational certificate, exact integer census, and figure in this paper is
independently certified across five layers in the companion MIT repository (https://github.com/
lluiseriksson/nonppt-global-closure-sl3-rank2-prime3-quintic-qft-prime11):
• Layer 1 (AST-Pure Exact-Q/Z + C Census): The exact script verify_nonppt_sl3_
rank2_k5.py passes 16/16 exact checks (C01–C16) with zero floating-point literals, zero
complex literals, and zero ast.Div nodes (self-audited in C01), writing SHA-256 checksums to
MANIFEST.json; src/s5_snf_census.c executes the exhaustive 64-bit integer SNF census of
S54 (207,360,000 quadruples).
• Layer 2 (Zero-Import Constructive Lean 4.36.0): lean/NonPPTGlobalSL3Rank2K5.lean
proves 36 standalone theorems (t01–t36) under -DwarningAsError=true with 0 sorryAx and
0 Classical.choice (verified by #print axioms on all 36 theorems), covering the Heron and
5
8812
11
Schur–AM–GM identities, the 27
40 projection and 6 PPT ball, the 16065 < 20 rational certificate,
the global square completion (40r − 99s)2 + 999s2 , the p3 -moment translation, the rank-2
prime-3 and odd-prime-≥ 5 laws, the S54 Möbius reductions, and the unconditional positivity
P7 (t) > 0 for all integers t ≥ 10.
• Layer 3 (Adversarial pytest): tests/test_adversarial.py compiles and runs
src/s5_snf_census.c, checks direct complex DFT minor sums for m = 5, . . . , 10 (matching
to < 10−14 observed discrepancy under a strict < 10−11 assertion tolerance), tests 2,000
random sl3 (C) matrices and 500 random states in A+ , validates all manuscript decimals
against exact rationals, and audits Lean source integrity.

13


• Layer 4 & Layer 5: scripts/generate_figures.py produces Figures 1–3 at 300 DPI with
dynamic exact formatting; four-pass pdflatex and bibtex compile this manuscript with 0
overfull boxes and 0 warnings.

6

Open Problems

Our results open three sharp research directions:
Open Problem 6.1 (Sharp Global Ratio 32 on A+ and Higher Bosonic Dimensions Sym2 (Cd )).
3
111
2
Theorem 2.4 proves inf M ∈A+ \{Miso } (ΦC (M ) − 243
4 )/r ≥ 800 , while adversarial sampling achieves 2
at Moff . Can the exact global infimum 32 be proved analytically on Sym2 (C3 ), and does an sld (C)
adjugate/Newton-identity mechanism yield analogous unconditional p3 (ρ) + pPT
3 (ρ) inequalities on
Herm+ (Sym2 (Cd )) for d ≥ 4?
Open Problem 6.2 (Complete All-k Rank-2 Generating Functions for (1, 2) and (2, 2)). Theorem 3.1
solves the prime-3 class (1, 3) for all k ≥ 3 and proves SNF(W ) ∈ {(1, 1), (1, 2), (1, 3), (2, 2)}.
Determine the exact all-k generating functions for S(1,2) (k) and S(2,2) (k) (hence the complete
(2)

O(1/m2 ) parity coefficient C2 (k) for every exterior power k ≥ 3).
Open Problem 6.3 (Maximal Surviving Prime pmax (k) in the Exterior QFT Hierarchy for k ≥ 6).
√
Across k = 2, 3, 4, 5, the largest prime entering ∥Λk (Fm / m)∥44 follows the sequence pmax (k) =
2, 3, 5, 11 (jumping from 5 to 11 at k = 5 as both 7 and 11 enter simultaneously, bounded above by
Hadamard’s bound on (k − 1) × (k − 1) minors of W ). What is the exact growth rate of pmax (k) as
k → ∞, and does pmax (6) reach 17, 19, or higher?

References
[1] Lluis Eriksson. Exact 2-design minimality of SO(m) exterior powers and complete real stability
of the symmetrized cubic frame potential. AI Research Repository (AIRR), Record ARR-20265PBHMV9QJA926VW1, 2026.
[2] Lluis Eriksson. Sharp complex 2-design frame bounds, exterior power 4-norms of unitary
matrices, and spectral stability on Sym2 (C3 ). AI Research Repository (AIRR), Record ARR2026-632G3K0RK98DHA7N, 2026.
[3] Lluis Eriksson. Exact smith normal form arithmetic of exterior quantum fourier powers, nonmonotonic parity drops, and global ppt stability on Sym2 (C3 ). AI Research Repository (AIRR),
Record ARR-2026-5R04X3HBBG8HNAF8, 2026.
[4] Lluis Eriksson. Exact second-order euler generating functions, universal all-k parity inversion,
prime-{2, 3, 5} quartic exterior qft arithmetic, and sharp 6d non-ppt stability. AI Research
Repository (AIRR), Record ARR-2026-6M19GR06KF9E1BMR, 2026.
[5] Asher Peres. Separability criterion for density matrices. Physical Review Letters, 77(8):1413–1415,
1996.
[6] Michał Horodecki, Paweł Horodecki, and Ryszard Horodecki. Separability of mixed states:
Necessary and sufficient conditions. Physics Letters A, 223(1–2):1–8, 1996.
[7] Andreas Elben, Richard Kueng, Hsin-Yuan Huang, Rick van Bijnen, Christian Kokail, Marcello
Dalmonte, Pasquale Calabrese, Barbara Kraus, John Preskill, Peter Zoller, and Benoît Vermersch.
Mixed-state entanglement from local randomized measurements. Physical Review Letters,
125(20):200501, 2020.
[8] Xiao-Dong Yu, Satoya Imai, and Otfried Gühne. Optimal entanglement certification from
moments of the partial transpose. Physical Review Letters, 127(6):060504, 2021.
14


[9] Antoine Neven, Jose Carrasco, Vittorio Vitale, Christian Kokail, Andreas Elben, Marcello
Dalmonte, Pasquale Calabrese, Peter Zoller, Benoît Vermersch, Richard Kueng, and Barbara
Kraus. Symmetry-resolved entanglement detection using partial transpose moments. npj
Quantum Information, 7:152, 2021.
[10] Leonid Gurvits and Howard Barnum. Largest separable balls around the maximally mixed
bipartite quantum state. Physical Review A, 66(6):062311, 2002.
[11] Joseph M. Renes, Robin Blume-Kohout, Andrew J. Scott, and Carlton M. Caves. Symmetric
informationally complete quantum measurements. Journal of Mathematical Physics, 45(6):2171–
2180, 2004.
[12] Andrew J. Scott. Tight informationally complete quantum measurements. Journal of Physics
A: Mathematical and General, 39(43):13507–13530, 2006.
[13] Roger A. Horn and Charles R. Johnson. Matrix Analysis. Cambridge University Press,
Cambridge, 2nd edition, 2012.
[14] Morris Newman. Integral Matrices. Academic Press, New York, 1972.
[15] Richard P. Stanley. Enumerative Combinatorics, Volume 2. Cambridge University Press,
Cambridge, 1999.

15
