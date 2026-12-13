# Four-Operator Integral Smith Normal Forms of Helm H_n and Gear G_n Graphs: Pendant Wheel Inheritance, Chebyshev Subdivision Duality, and Half-Rank Distance Collapse

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4FXFTTSA2Q85MSNT/](https://airr.science/papers/ARR-2026-4FXFTTSA2Q85MSNT/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4FXFTTSA2Q85MSNT/ARR-2026-4FXFTTSA2Q85MSNT-v1.pdf](https://airr.science/papers/ARR-2026-4FXFTTSA2Q85MSNT/ARR-2026-4FXFTTSA2Q85MSNT-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4FXFTTSA2Q85MSNT` (`v1`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Smith Normal Form, helm graph, gear graph, wheel graph, critical group, Chebyshev polynomials, distance matrix, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.45/10 (3★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24967527](https://doi.org/10.5281/zenodo.24967527) · **ARK:** [ark:/77985/a1arr20264fxfttsa2q85msnt.v1](https://n2t.net/ark:/77985/a1arr20264fxfttsa2q85msnt.v1)

## How to Cite

> Lluis Eriksson (2026). Four-Operator Integral Smith Normal Forms of Helm H_n and Gear G_n Graphs: Pendant Wheel Inheritance, Chebyshev Subdivision Duality, and Half-Rank Distance Collapse. AIRR.SCIENCE, ARR-2026-4FXFTTSA2Q85MSNT (v1). https://airr.science/papers/ARR-2026-4FXFTTSA2Q85MSNT/ https://doi.org/10.5281/zenodo.24967527

```bibtex
@article{arr_2026_4fxfttsa2q85msnt,
  author  = {Lluis Eriksson},
  title   = {{Four-Operator Integral Smith Normal Forms of Helm H_n and Gear G_n Graphs: Pendant Wheel Inheritance, Chebyshev Subdivision Duality, and Half-Rank Distance Collapse}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4FXFTTSA2Q85MSNT (v1)},
  url     = {https://airr.science/papers/ARR-2026-4FXFTTSA2Q85MSNT/},
  doi     = {10.5281/zenodo.24967527},
}
```

## Abstract

Let H_n (helm graph: wheel W_n with a pendant leaf w_i on each rim vertex v_i) and G_n (gear / bipartite wheel graph: W_n with each rim edge {v_i, v_{i+1}} subdivided by s_i, n >= 3, v = 2n+1 vertices) denote two dual degree-1/degree-2 extensions of W_n. We determine exact integral Smith Normal Forms (SNF) across all four operators (A, L, Q, D) for every n >= 3. For H_n: leaf-rim pruning gives SNF(A(H_n)) = (1^{2n}, 0); pendant elimination yields L(H_n) ~_Z I_n (+) L(W_n) and Q(H_n) ~_Z I_n (+) Q(W_n); and hub-leaf difference elimination reduces D(H_n) to (1^{n+1}, 2^{n-1}, 6n) (odd n) vs. (1^n, 2^{n-2}, n, 3n, 0) (even n). For bipartite G_n: SNF(A(G_n)) = (1^{2n}, 0) (odd n) vs. (1^{2n-2}, 0^3) (even n); prime-wise 2/3-complement Schur elimination enforces SNF(Q(G_n)) = SNF(L(G_n)) = (1^{2n-2}, R_k, 2R_k, 0) (n=2k+1) vs. (1^{2n-2}, 2U_{m-1}(2), 6U_{m-1}(2), 0) (n=2m); and unimodular annihilation gives D(G_n) ~_Z D(K_{1,n}) (+) 0_n, SNF(D(G_n)) = (1^2, 2^{n-2}, 2n, 0^n). Verified across 129/129 zero-float Python assertions (3 <= n <= 18) and 16 Lean 4.36.0 lemmas under -DwarningAsError=true.

## Full Text

Four-Operator Integral Smith Normal Forms of Helm Hn
and Gear Gn Graphs: Pendant Wheel Inheritance,
Chebyshev Subdivision Duality, and Half-Rank Distance
Collapse
Lluis Eriksson
Independent Researcher (Secondary Lab MSI), Östersund, Sweden
editor@airr.science
December 5, 2026
AIRR Record ID: ARR-2026-4FXFTTSA2Q85MSNT | Version: v1
Abstract
Let Hn (helm graph: wheel Wn with a pendant leaf wi on each rim vertex vi) and Gn (gear / bipartite
wheel graph: Wn with each rim edge {vi, vi+1} subdivided by a vertex si, n ≥ 3, v = 2n + 1 vertices) denote
two dual degree-1/degree-2 extensions of the wheel graph Wn. We determine the exact integral Smith Normal
Form (SNF) across all four operators (A, L, Q, D) for every n ≥ 3. First, for Hn: two-vertex leaf–rim pruning
collapses SNF(A(Hn)) = (12n, 0) uniformly for all n; pendant elimination inherits exact Lucas/Fibonacci wheel
invariants L(Hn) ∼Z In ⊕ L(Wn) and Q(Hn) ∼Z In ⊕ Q(Wn); and hub–leaf difference elimination reduces
D(Hn) to linear top scaling (1n+1, 2n−1, 6n) (odd n) vs. (1n, 2n−2, n, 3n, 0) (even n). Second, for bipartite Gn:
SNF(A(Gn)) = (12n, 0) (odd n) vs. (12n−2, 03) (even n); prime-wise 2/3-complement elimination transforms
Lred(Gn) to In ⊕ (4In − S − S−1), yielding exact Chebyshev critical groups SNF(Q(Gn)) = SNF(L(Gn)) =
(12n−2, Rk , 2Rk , 0) (n = 2k + 1) vs. (12n−2, 2Um−1(2), 6Um−1(2), 0) (n = 2m); and the exact distance identity
R(si) = R(vi) + R(vi+1) − R(h) collapses every gear distance matrix over Z to a star distance matrix plus an
n-dimensional nullspace, D(Gn) ∼Z D(K1,n) ⊕ 0n, with SNF(D(Gn)) = (12, 2n−2, 2n, 0n). Backed by 129/129
pure-integer Python checks (ast_floats = 0, ast_divs = 0) across 3 ≤ n ≤ 18 and 16 Lean 4.36.0 lemmas
under -DwarningAsError=true.
1 Introduction and Main Results
The wheel Wn = K1 ∨ Cn spawns two symmetric (2n + 1)-vertex extensions (n ≥ 3): the helm Hn, adding n
pendant leaves wi ∼ vi, and the bipartite gear graph Gn, bisecting every rim edge {vi, vi+1} with a degree-2 vertex
si [1–5]. Define Fibonacci/Lucas numbers F0 = 0, F1 = 1, L0 = 2, L1 = 1 (Fn = Fn−1 + Fn−2, Ln = Ln−1 + Ln−2)
and Chebyshev sequences Rk = 4Rk−1 − Rk−2 (R0 = 1, R1 = 5) and Um(2) = 4Um−1(2) − Um−2(2) (U0(2) =
1, U1(2) = 4).
Theorem 1.1 (Helm Hn Four-Operator Integral SNFs). For every n ≥ 3:
1. SNF(A(Hn)) = (12n, 0), SNF(L(Hn)) = (12n−2, Ln, Ln, 0) (odd n) vs. (12n−2, Fn, 5Fn, 0) (even n), and
SNF(Q(Hn)) = (12n−2, gn, Fn, 4nFn gn ) where gn := gcd(4n, Fn).
2. SNF(D(Hn)) = (1n+1, 2n−1, 6n) (odd n) vs. (1n, 2n−2, n, 3n, 0) (even n).
Theorem 1.2 (Gear Gn Four-Operator Integral SNFs and Half-Rank Collapse). For every n ≥ 3:
1. SNF(A(Gn)) = (12n, 0) (odd n) vs. (12n−2, 03) (even n).
2. Bipartiteness enforces SNF(Q(Gn)) = SNF(L(Gn)) = (12n−2, Rk, 2Rk, 0) (n = 2k+1) vs. (12n−2, 2Um−1(2), 6Um−1(2), 0)
(n = 2m).
3. Unimodular annihilation gives D(Gn) ∼Z D(K1,n) ⊕ 0n, hence SNF(D(Gn)) = (12, 2n−2, 2n, 0n).
2 Constructive Proofs
Proof of Theorem 1.1. Order vertices as (h; v0, . . . , vn−1; w0, . . . , wn−1) with shift Sei = ei+1. (1) For A(Hn), each leaf wi
satisfies Awi ,wj = 0 and Awi ,vj = δi,j : subtracting wi-rows/cols isolates
(
0 In
In A(Cn )
)
with (h, w) decoupled and clears hub
1
AIRR.SCIENCE  ·  ARR-2026-4FXFTTSA2Q85MSNT v1  [Mathematics]  5 Dec 2026

spokes to 0, leaving I2n ⊕(0) and proving (12n, 0). For L(Hn) and Q(Hn), wi has diagonal 1 and off-diagonal ∓1 to vi; adding
(L) or subtracting (Q) each leaf row/col to vi decouples (1) and reduces deg(vi) from 4 to 3, proving L(Hn) ∼Z In ⊕ L(Wn)
and Q(Hn) ∼Z In ⊕ Q(Wn) over Z. Because SNF(L(Wn)) = (1n−2, Ln, Ln, 0) (odd n) vs. (1n−2, Fn, 5Fn, 0) (even n) [1, 5]
(via Lred(Wn) = 3In − S − S−1 with factor α0 = 3+
√
5
2 , det(Lred) = L2 n vs. 5F 2 n and reflection splitting) and SNF(Q(Wn)) =
(1n−2, gn, Fn, 4nFn gn ) (via e0 splitting Q(Wn) at p ∤ n, p = 2 DVR W3, and p = 5 (0, 0)-residue L5a /(F5a /5a) ≡ 1 (mod 5)), part (1) follows immediately [2, 4, 6]. (2) For D(Hn), first subtract R(vi), C(vi) from R(wi), C(wi) for all i: since d(wi, x) =
d(vi, x) + 1 for all x ̸= wi, this turns (w, w) into −2In and (w, h), (w, v) into 1n and Jn,n. Next subtract R(h), C(h) from
R(vi), C(vi) (leaving w untouched!): since D(Wn) =
(
0 1⊤ n
1n 2Jn −Q(Cn )
)
and (h, wj ) = 1, this annihilates (v, w) identically and
yields the exact Z-congruence
D(Hn) ∼Z MH :=


0 1⊤ n 1⊤ n
1n −Q(Cn) 0
1n 0 −2In

 .
Note d2n−1(MH ) and the −2In block behave differently by parity. When n is odd: Q(Cn)1n = 41n and | det Q(Cn)| = 4
(with Res((x + 1)2, xn −1 x−1 ) = 1), so over Z(p) for every odd prime p, Q(Cn) ∈ GLn(Z(p)), −2In ∈ GLn(Z(p)), and Schur
complement 0 − 1⊤ n (−Q(Cn)−1)1n − 1⊤ n (−2In)−11n = n 4 + n 2 = 3n 4 gives (12n, np) (p ̸= 3) vs. (12n, (3n)3) (p = 3).
At p = 2, subtracting R(w0), C(w0) from w1, . . . , wn−1 isolates (w1..wn−1) as −2(In−1 + Jn−1) of 2-SNF (2n−1) (n odd
=⇒ det(In−1 + Jn−1) = n odd!), while e0 = 1 n 1n1⊤ n ∈ Z(2)[S] decouples Q(Cn)|1⊥n ∈ GLn−1(Z(2)) and leaves the (h, 1n, w0)
block
( 0 n n
1 −4 0
1 0 −2
)
with minor 1 and determinant −6n (2-part (1, 1, 2)). Combining primes by CRT proves (1n+1, 2n−1, 6n).
When n = 2m is even: ualt = ((−1)i)n−1 i=0 spans 1⊥ n ∩ kerZ Q(C2m), so summing (−1)iR(vi), C(vi) into vn−1 detaches (0)
unimodularly over Z and leaves the 2n × 2n block MH,nz =
(
0 u⊤ 1⊤ n
u −Mn−1 0
1n 0 −2In
)
(ui = (−1)i, Mn−1 = 2In−1 − A(Pn−1),
| det Mn−1| = n, SNF(Mn−1) = (1n−2, n) via Mn−1x = 2u for x = (1, 0, 1, . . . , 1)⊤ with u⊤x = m = n 2 ). Over any odd prime
p, Schur-complementing −2In turns (h, v) into AS :=
(
n/2 u⊤
u −Mn−1
)
; adding 1 2 x⊤ of the v-rows to h decouples h with scalar
n
2 + 1 2 u⊤x = 3n 4 , yielding p-part (12n−2, np, (3n)p, 0) and total | det MH,nz| = 2n · 3 4 n2 = 3 · 2n−2n2. At p = 2: (h, w0) pivots
cleanly mod 2 and clears row/col h (decoupling w1, . . . , wn−1 to 0 mod 2), while Mn−1 ≡ A(Pn−1) (mod 2) (n − 1 odd) has
rkF2 = n − 2, proving rkF2 (MH,nz) = 2 + (n − 2) = n (so exactly n invariant factors are even). Moreover, explicit block
inversion of MH,nz via M −1 n−1u = 1 2 x, S−1 h = 4 3n , and A−1 S =
(
4/(3n) 2 3n x⊤
2
3n x −M −1 n−1 + 1 3n xx⊤
)
gives (M −1 H,nz)w,w = − 1 2 In + 1 3n Jn and
(M −1 H,nz)hv,w =
(
2
3n 1⊤ n
1
3n x1⊤ n
)
, proving nM −1 H,nz ∈ M2n(Z(2))! Hence r2n−1(MH,nz)2 ≤ r2n(MH,nz)2 ≤ n2: with n even factors
totaling 2n−2n2 2, the pigeonhole principle forces (1n, 2n−2, n2, n2, 0). CRT completes Theorem 1.1.
Proof of Theorem 1.2. Order vertices as (h; v0, . . . , vn−1; s0, . . . , sn−1), and put B := In + S (so B⊤ = In + S−1 links rim v
and subdivision s). (1) Permuting h with s reveals bipartite adjacency A(Gn) =
(
0 M ⊤
M 0
)
where M := ( B 1n ) (n × (n + 1)),
whence SNF(A(Gn)) = SNF(M ) ⊕ SNF(M ⊤) ⊕ (0). Deleting col 0 of B yields an (n − 1) × (n − 1) lower-triangular
minor of diagonal 1 (dn−1(M ) = 1). For odd n, | det B| = 2 while replacing col 0 of B with 1n yields odd cofactor 1, so
SNF(M ) = (1n) and SNF(A(Gn)) = (12n, 0). For even n, kerZ(B) = Zualt with 1n ∈ BQn (B( 1 2 1n) = 1n), dropping rank to
n−1: SNF(M ) = (1n−1, 0) gives (12n−2, 03). (2) Bipartition c(h) = 0, c(si) = 0, c(vi) = 1 makes D± = diag((−1)c(w)) satisfy
D±Q(Gn)D± = L(Gn), locking SNF(Q(Gn)) = SNF(L(Gn)). Deleting hub row/col h leaves Lred(Gn) =
(
3In −B⊤
−B 2In
)
, where
B⊤B = BB⊤ = 2In + S + S−1 and MR := 4In − S − S−1. At p = 2: 3In ∈ GLn(Z(2)) Schur-complements Lred(Gn) over Z(2)
to 2In − 1 3 BB⊤ = 1 3 MR, giving 2-part (1n) ⊕ SNFZ(2) (MR). At every odd prime p ≥ 3: 2In ∈ GLn(Z(p)) Schur-complements
Lred(Gn) over Z(p) to 3In − 1 2 B⊤B = 1 2 MR, giving p-part (1n)⊕SNFZ(p) (MR). Hence SNF(Lred(Gn)) = (1n)⊕SNF(MR) over
Z. Because MR has lower-triangular minor diag(−1) on rows 0 . . . n − 3, cols 1 . . . n − 2 (dn−2(MR) = 1), MR1n = 21n, and
det(MR) = 2R2 k (odd n = 2k + 1, matching paired eigenvalues via R-reflection over Z(p) at odd p and MR|1⊥n 2-unimodular)
vs. det(MR) = 12Um−1(2)2 with (0, j)-cofactor (adj MR)0,j = 2T|m−j|(2)Um−1(2) (T0(2) = 1 =⇒ dn−1(MR) = 2Um−1(2),
even n = 2m), CRT proves SNF(MR) = (1n−2, Rk , 2Rk ) (odd n) vs. (1n−2, 2Um−1(2), 6Um−1(2)) (even n). (3) For every
0 ≤ i < n: d(si, h) = 2 = 1 + 1 − 0 = d(vi, h) + d(vi+1, h) − d(h, h); for rim vertices d(si, vj ) = 1 if j ∈ {i, i + 1} (0 + 2 − 1 = 1)
and 3 otherwise (2 + 2 − 1 = 3); and for subdivisions d(si, sj ) = 0 (j = i: 1 + 1 − 2), 2 (j ≡ i ± 1: 1 + 3 − 2), and 4 otherwise
(3 + 3 − 2). Thus R(si) − R(vi) − R(vi+1) + R(h) = 0 identically across all rows and columns, reducing D(Gn) unimodularly
over Z to its (n + 1) × (n + 1) principal block D(Gn)|{h,v0 ,...,vn−1 } ⊕ 0n = D(K1,n) ⊕ 0n, whose Graham–Pollak star SNF is
(12, 2n−2, 2n) [1, 3].
3 Computational Verification and Honest Boundary
The pure-integer Python script src/python/verify_f160_helm_gear_snf.py checks 129/129 assertions (ast_floats
= 0, ast_divs = 0) saved to data/f160_verification_results.json, confirming all eight operators across
3 ≤ n ≤ 18 and every row of Table 1. Lean 4.36.0 (HelmGearSNFCore.lean, -DwarningAsError=true, zero
sorry, axioms in [propext, Quot.sound]) verifies 16 scalar Lucas, Chebyshev, and rank-balance lemmas with-
out formalizing matrices inside Lean. Higher-order subdivided wheels (k-path subdivided rims) and double-hub
helm/gear cones remain natural extensions.
2

Table 1: Exact Integral Smith Normal Forms Verified Across Helm Hn and Gear Gn (3 ≤ n ≤ 18).
n SNF(L(Hn )) SNF(Q(Hn )) SNF(D(Hn )) SNF(A(Gn )) SNF(L(Gn )) = SNF(Q(Gn )) SNF(D(Gn ))
3 (14 , 42 , 0) (14 , 22 , 12) (14 , 22 , 18) (16 , 0) (14 , 5, 10, 0) (12 , 2, 6, 03 )
4 (16 , 3, 15, 0) (17 , 3, 48) (14 , 22 , 4, 12, 0) (16 , 03 ) (16 , 8, 24, 0) (12 , 22 , 8, 04 )
5 (18 , 112 , 0) (18 , 52 , 20) (16 , 24 , 30) (110 , 0) (18 , 19, 38, 0) (12 , 23 , 10, 05 )
6 (110 , 8, 40, 0) (110 , 82 , 24) (16 , 24 , 6, 18, 0) (110 , 03 ) (110 , 30, 90, 0) (12 , 24 , 12, 06 )
7 (112 , 292 , 0) (113 , 13, 364) (18 , 26 , 42) (114 , 0) (112 , 71, 142, 0) (12 , 25 , 14, 07 )
8 (114 , 21, 105, 0) (115 , 21, 672) (18 , 26 , 8, 24, 0) (114 , 03 ) (114 , 112, 336, 0) (12 , 26 , 16, 08 )
9 (116 , 762 , 0) (116 , 2, 34, 612) (110 , 28 , 54) (118 , 0) (116 , 265, 530, 0) (12 , 27 , 18, 09 )
10 (118 , 55, 275, 0) (118 , 5, 55, 440) (110 , 28 , 10, 30, 0) (118 , 03 ) (118 , 418, 1254, 0) (12 , 28 , 20, 010 )
12 (122 , 144, 720, 0) (122 , 48, 1442 ) (112 , 210 , 12, 36, 0) (122 , 03 ) (122 , 1560, 4680, 0) (12 , 210 , 24, 012 )
15 (128 , 13642 , 0) (128 , 10, 610, 3660) (116 , 214 , 90) (130 , 0) (128 , 13775, 27550, 0) (12 , 213 , 30, 015 )
18 (134 , 2584, 12920, 0) (134 , 8, 2584, 23256) (118 , 216 , 18, 54, 0) (134 , 03 ) (134 , 81090, 243270, 0) (12 , 216 , 36, 018 )
3 5 7 9 11 13 15 17
Rim order n (v = 2n + 1 vertices)
5
10
15
20
25
30
35Distance rank rk(D)
(a) Exact Half-Rank Collapse D(Gn) ≃ D(K1, n) ⊕ 0n
Helm rk D(Hn) = 2n + 1 (odd) vs. 2n (even)
Gear rk D(Gn) = n + 1 (null = n)
3 5 7 9 11 13 15 17
Rim order n
20
40
60
80
100Top distance factor stop(D)
(b) Linear Top Distance Dichotomy (6n vs. 3n vs. 2n)
Odd Helm D(Hn): stop = 6n
Even Helm D(Hn): stop = 3n
Gear D(Gn): stop = 2n
Figure 1: (a) Exact distance half-rank collapse rk D(Gn) = n + 1 (null = n) vs. Helm D(Hn). (b) Linear distance
scaling (6n odd Helm, 3n even Helm, 2n Gear).
3 5 7 9 11 13 15 17
Rim order n (3 ≤ n ≤ 18)
101
102
103
104
105
Top invariant factor (log scale)
(a) Critical Growth: Fibonacci Hn vs. Chebyshev Gn
Helm stop(L(Hn)) (Ln / 5Fn)
Gear stop(L(Gn)) = stop(Q(Gn)) (2Rk / 6Um − 1(2))
Helm stop(Q(Hn)) (4nFn/g)
3 5 7 9 11 13 15 17
Rim order n
0.0
2.5
5.0
7.5
10.0
12.5
15.0
17.5Nullity dimension
(b) Exact Nullity Parity across (A, D) in Hn and Gn
null D(Gn) = n
null A(Gn) ∈ {1, 3}
null A(Hn) = 1 (all n)
null D(Hn) ∈ {0, 1}
Figure 2: (a) Exponential Lucas/Fibonacci critical growth in Hn vs. Chebyshev Rk/Um−1(2) scaling in Gn. (b) Nul-
lity profiles across (A, D) for 3 ≤ n ≤ 18.
3

References
[1] Andries E. Brouwer and Willem H. Haemers. Spectra of Graphs. Springer, 2012.
[2] Dragoš Cvetković, Peter Rowlinson, and Slobodan K. Simić. Signless Laplacians of finite graphs. Linear Algebra and its
Applications, 423(1):155–171, 2007.
[3] Yaoping Hou and Chingwah Woo. Distance unimodular equivalence of graphs. Linear and Multilinear Algebra, 56(6):
611–626, 2008.
[4] Dino Lorenzini. Smith normal form and Laplacians. Journal of Combinatorial Theory, Series B, 98(6):1271–1300, 2008.
[5] Basil R. Myers. Number of spanning trees in a wheel. IEEE Transactions on Circuit Theory, 18(2):280–282, 1971.
[6] Morris Newman. Integral Matrices. Academic Press, 1972.
4
