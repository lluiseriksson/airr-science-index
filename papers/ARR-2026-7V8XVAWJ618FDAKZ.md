# Exact Real-Rootedness, Jacobi Christoffel-Darboux Duality, and Universal Weingarten Structure of the Finite Free Anticommutator

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7V8XVAWJ618FDAKZ/](https://airr.science/papers/ARR-2026-7V8XVAWJ618FDAKZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7V8XVAWJ618FDAKZ/ARR-2026-7V8XVAWJ618FDAKZ-v1.pdf](https://airr.science/papers/ARR-2026-7V8XVAWJ618FDAKZ/ARR-2026-7V8XVAWJ618FDAKZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7V8XVAWJ618FDAKZ` (`v1`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability, Combinatorics, Operator Algebras
- **Keywords:** finite free probability, finite free anticommutator, real-rooted polynomials, Weingarten calculus, Jacobi orthogonal polynomials, Christoffel-Darboux kernel, Obrechkoff interlacing, Bernstein polynomials, Halmos two projections, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.58/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267v8xvawj618fdakz.v1](https://n2t.net/ark:/77985/a1arr20267v8xvawj618fdakz.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Real-Rootedness, Jacobi Christoffel-Darboux Duality, and Universal Weingarten Structure of the Finite Free Anticommutator. AIRR.SCIENCE, ARR-2026-7V8XVAWJ618FDAKZ (v1). https://airr.science/papers/ARR-2026-7V8XVAWJ618FDAKZ/

```bibtex
@article{arr_2026_7v8xvawj618fdakz,
  author  = {Lluis Eriksson},
  title   = {{Exact Real-Rootedness, Jacobi Christoffel-Darboux Duality, and Universal Weingarten Structure of the Finite Free Anticommutator}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7V8XVAWJ618FDAKZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-7V8XVAWJ618FDAKZ/},
}
```

## Abstract

For monic real-rooted degree-d polynomials p(x) = det(x I_d - A) and q(x) = det(x I_d - B) and a compact classical group Gamma in {U(d), O(d)}, we introduce and analyze the finite free anticommutator (p diamond_d^Gamma q)(x):= E_{U ~ Haar(Gamma)}[det(x I_d - (A U B U^* + U B U^* A))]. Unlike the finite free additive (boxplus_d) and multiplicative (boxtimes_d) convolutions of Marcus, Spielman, and Srivastava, the map (p, q) -> p diamond_d^Gamma q is nonlinear in the coefficients of q and fails Borcea-Branden multivariate real stability already at d = 2, placing it outside linear preserver theory. We prove four exact structural theorems: (1) Universal Weingarten structure (Theorem 2.1): via exact matrix commutator identities e_2(C) - 4 e_2(A B_U) = (1/2) tr([A, B_U]^2) and e_3(C) - 8 e_3(A B_U) = (1/2) tr(C) tr([A, B_U]^2) - tr(C [A, B_U]^2) and symbolic Q(d) Weingarten contractions, we derive exact closed forms for e_1^Gamma, e_2^Gamma, e_3^Gamma for all d >= 2 with universal orthogonal-to-unitary defect ratio c_k(O(d))/c_k(U(d)) = (d+1)/(d+2) at k = 2, 3, prove unconditional real-rootedness for all rank-1 matrices B (even indefinite A), and exhibit Gaussian-integer witnesses (2i, 35i, 11i) and (2i, 29i, 5i) in H_+^3 certifying failure of multivariate real stability at d = 2. (2) Complete d = 2 dichotomy and unconditional d = 3 Bernstein-Obrechkoff theorem (Theorem 3.1): at d = 2, real-rootedness holds whenever A or B is semidefinite and fails iff both are indefinite with Delta_2^Gamma < 0; at d = 3, for every A >= 0 and arbitrary real symmetric B (even indefinite), the entire one-parameter ray F_lambda(x) (lambda >= 0) covering S_3 (lambda = 0), O(3) (lambda = 4/5), and U(3) (lambda = 1) is unconditionally real-rooted via an elementary Bernstein positivity certificate on the Obrechkoff pivot. (3) All-dimensions unitary projection theorem via Jacobi Christoffel-Darboux duality (Theorem 4.1): for arbitrary orthogonal projections P_r, P_s (1 <= r, s <= d - 1, all d >= 2), Halmos's theorem and the Brezin-Hikami / Baik-Deift-Strahov Jacobi Unitary Ensemble kernel yield an exact monic Jacobi polynomial formula under x = t(t - 1) proving unconditional real-rootedness with exactly m = min(r, s, d-r, d-s) simple roots in (-1/4, 0), m simple roots in (0, 2), n_0 roots at 0, n_2 roots at 2, and an exact Christoffel-Darboux SOS edge certificate at x = -1/4. (4) Quartic U(4) formula, non-proportional O(4)/U(4) splitting, and linear-interpolation failure at d = 4 (Theorem 5.1): we derive the exact 8-variable U(4) quartic formula, prove a quartic SOS invariant and indefinite biquadratic counterexample (0/4 real roots), show O(4)/U(4) breaks proportionality at k = 4 (5/6 vs 2/3 on (P_2, P_2)), and prove that the exact linear midpoint F_{1/2}(x) = (1/2)[2^4(P_2 boxtimes_4 P_2)(x/2) + (P_2 diamond_4^{U(4)} P_2)(x)] loses real-rootedness (Delta_4(120 F_{1/2}) = -37,704,499,200 < 0, only 2/4 real roots). Certified by standalone Lean 4.36.0 (28 theorems, 0 sorry) and an AST-audited zero-float SymPy suite (5/5 pytest). Repository: https://github.com/lluiseriksson/finite-free-anticommutator-chasm (v1.0.2).

## Full Text

Exact Real-Rootedness, Jacobi Christoffel–Darboux
Duality, and Universal Weingarten Structure of the
Finite Free Anticommutator
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 2026
Abstract
For monic real-rooted degree-d polynomials p(x) = det(xId −A) and q(x) = det(xId −B)
and a compact classical groupΓ ∈{U(d),O(d)}, we introduce and analyze thefinite free
anticommutator
(p⋄Γ
d q)(x) := EU∼Haar(Γ)
[
det
(
xId −(AUBU∗ + UBU∗A)
)]
.
Unlike the finite free additive (⊞d) and multiplicative (⊠d) convolutions of Marcus, Spielman,
and Srivastava, the map(p,q) ↦→p⋄Γ
dqis nonlinear in the coefficients ofqand fails multivariate
real stability already atd= 2, placing it outside Borcea–Brändén linear preserver theory. We
prove four exact structural theorems:
1. Universal Weingarten structure (Theorem 2.1):Exact commutator defect identities
and symbolic Q(d) Weingarten contractions yield closed forms foreΓ
1 ,eΓ
2 ,eΓ
3 (∀d ≥2)
with the universal ratiock(O(d))/ck(U(d)) = (d+ 1)/(d+ 2) (k = 2,3), unconditional
real-rootedness for all rank-1 B (even indefinite A), and Gaussian-integer witnesses
certifying failure of multivariate real stability atd= 2.
2. d = 2 dichotomy andd = 3 Bernstein–Obrechkoff theorem (Theorem 3.1):
At d= 2, real-rootedness holds wheneverA or B is semidefinite and fails iff both are
indefinite with ∆Γ
2 < 0. At d = 3, for everyA ⪰0 and arbitrary real symmetricB,
the entire rayFλ(x) (λ≥0) coveringS3 (λ= 0), O(3) (λ= 4/5), andU(3) (λ= 1) is
unconditionally real-rooted via an elementary Bernstein positivity certificate.
3. All-dimensions unitary projection theorem (Theorem 4.1):For arbitrary or-
thogonal projectionsPr,Ps (1 ≤r,s ≤d−1, ∀d≥2), Halmos’s theorem and the Jacobi
Christoffel–Darboux kernel yield an exact monic Jacobi formula underx = t(t−1)
proving unconditional real-rootedness with exactlym= min(r,s,d −r,d−s) simple roots
in (−1/4,0), m simple roots in(0,2), n0 at 0, n2 at 2, and an exact SOS edge certificate
at x= −1/4.
4. Quartic U(4) formula, O(4)/U(4) splitting, and linear failure (Theorem 5.1):
We derive the exactU(4) quartic formula, prove a quartic SOS invariant and indefinite
counterexample (0/4 real roots), showO(4)/U(4) breaks proportionality atk= 4 (5/6
vs. 2/3), and prove that even on(P2,P2), the exact midpoint1
2 [24(P2 ⊠4 P2)(x/2) +
(P2 ⋄U(4)
4 P2)(x)] loses real-rootedness (∆4 <0, only2/4 real roots).
Core identities, Bernstein bounds, and counterexamples are formally verified in standalone
Lean 4.36.0 (28 theorems, zerosorry, core axioms only) and an AST-audited zero-float SymPy
suite.
1 Introduction
In their landmark work on interlacing families and Ramanujan graphs, Marcus, Spielman, and
Srivastava [10, 11] introduced thefinite free additive convolutionp⊞dqand finite free multiplicative
1
AIRR.SCIENCE  ·  ARR-2026-7V8XVAWJ618FDAKZ v1  [Mathematics]  5 Dec 2026

convolution p⊠d q as Haar-averaged expected characteristic polynomials of randomly conjugated
Hermitian matrices:
(p⊞d q)(x) := EU∼Γ
[
det(xId −(A+ UBU∗))
]
, (p⊠d q)(x) := EU∼Γ
[
det(xId −AUBU∗)
]
,
where p(x) = det(xId −A), q(x) = det(xId −B), and Γ ∈{U(d),O(d)}(with the remarkable
coincidence that bothU(d) and O(d) yield identical expected characteristic polynomials for⊞d
and ⊠d; see [11, Theorems 1.2, 1.5, and Section 2]). A central pillar of finite free probability is
that ⊞d preserves real-rootedness unconditionally [11] and⊠d preserves real-rootedness whenever
one factor is supported on[0,∞) (by Szegő’s composition theorem [13]; see also [2, 11]). Crucially,
both proofs rely on the fact thatp⊞d q and p⊠d q are bilinear in the coefficients ofp and q,
enabling an application of the Borcea–Brändén characterization of linear stability-preserving
operators [2].
When one moves to genuinely non-commutative matrix polynomials beyond sums and products,
bilinear preserver theory breaks down. Recently, Campbell [4] and Campbell, Morales, and Perales
[5] initiated the study of thefinite free commutatorEU[det(xId−i(AUBU∗−UBU∗A))], revealing
deep connections to free commutators [12] while leaving general real-rootedness open. In this
paper, we investigate the companion Jordan-algebraic operation—thefinite free anticommutator:
Definition 1.1(Finite Free Anticommutator). Let p(x) = det(xId−A) = ∑d
k=0(−1)kskxd−k and
q(x) = det(xId −B) = ∑d
k=0(−1)ktkxd−k be monic real-rooted polynomials of degreed≥2 with
real diagonal realizationsA= diag(a1,...,a d) and B = diag(b1,...,b d). For Γ ∈{U(d),O(d)},
the finite free anticommutatoris
(p⋄Γ
d q)(x) := EU∼Haar(Γ)
[
det
(
xId −(AUBU∗+ UBU∗A)
)]
=
d∑
k=0
(−1)keΓ
k(A,B) xd−k. (1)
Three fundamental phenomena distinguishp⋄Γ
d q sharply fromp⊞d q and p⊠d q:
1. Group dependence (U(d) ̸= O( d)): Unlike ⊞d and ⊠d, the anticommutator already
distinguishes O(d) from U(d) at d= 2 (and at everyk≥2), with a universal ratiod+1
d+2 at
k= 2,3 that breaks down into genuine multi-sector splitting atk= 4.
2. Failure of bilinearity and real stability: Because ABU + BUA involves products
UBU∗paired non-linearly withA, eΓ
k(A,B) is a symmetric polynomial of degreek in the
eigenvalues ofA and B that isnot linear in the coefficients(t1,...,t d) of q. Worse, even at
d= 2, the sign-flipped Borcea–Brändén characteristic polynomial˜QΓ
A(x; w1,w2) defined in
Theorem 2.1(c) fails to be real stable onH3
+ (Theorem 2.1(c)). Thus Borcea–Brändén linear
preserver theory cannot be applied.
3. Unexpected survival of real-rootedness:Even thoughAUBU∗+ UBU∗Ais Hermitian
(so every individual realization has real eigenvalues, and the question is whether theexpected
characteristic polynomial retains all real roots—which fails for general indefinite(A,B)
already atd= 2), requiringA⪰0 (all roots ofp in [0,∞)) while leavingB completely arbi-
trary (even indefinite!) restores real-rootedness across every regime we can solve analytically:
all rank-1 matrices B in all dimensions (Theorem 2.1(d)), alld= 2 and d= 3 pairs for both
U(d) and O(d) (Theorem 3.1), and all unitary orthogonal projection pairs(Pr,Ps) in every
dimension d≥2 (Theorem 4.1)!
Table 1 summarizes the exact scope and formal/computational verification status of every
result established in this paper.
2

Table 1: Summary of results, proved scope, and verification artifacts in this work.
Result Scope Method Machine Verification
Theorem 2.1 All d≥2, U(d) & O(d) Commutator +Q(d) Weingarten Lean 4 (7 thms) + SymPy all-d
Theorem 3.1(a) All d= 2, U(2) & O(2) Exact ∆Γ
2 SOS decomp. Lean 4 (3 thms) + SymPy
Theorem 3.1(b) All d= 3, λ≥0 (S3,O(3),U(3)) Bernstein–Obrechkoff pivot Lean 4 (9 thms) + SymPy + O(3)
Theorem 4.1 All d≥2, 1 ≤r,s ≤d−1, U(d) Halmos + Jacobi CD + IVT Lean 4 (3 thms) + SymPy (84 triples)
Theorem 5.1 Exact d= 4, U(4) & O(4) S4 Weingarten + CS integral Lean 4 (6 thms) + SymPy 24×24
Conjecture 7.1 d≥4, A⪰0, arb.B Open problem (separate) 200k Sturm + 150 L-BFGS-B + 4 DE
2 Universal Weingarten Structure, Commutator Defects, and
Failure of Real Stability
Writep(x) = ∑d
k=0(−1)kskxd−k and q(x) = ∑d
k=0(−1)ktkxd−k. The rescaled finite free multiplica-
tive convolution is
P⊠(x) := 2d(p⊠d q)(x/2) =
d∑
k=0
(−1)k2ksktk(d
k
) xd−k = EU∼Γ
[
det(xId −2AUBU∗)
]
. (2)
Define the shift-invariant spectral variance and cubic skewness invariants of a degree-d spectrum
A= diag(a1,...,a d) by
Vd(A) := (d−1)s2
1 −2ds2 =
∑
1≤i<j≤d
(ai −aj)2 = dtr(A2
0) ≥0, (3)
W3(A) := (d−2)s1s2 −3ds3 = d
(
(d−2)µAtr(A2
0) −tr(A3
0)
)
, (4)
where µA = s1/d and A0 = A−µAId is the traceless part ofA.
Theorem 2.1(Universal Weingarten Structure, Rank-1 Universality, and Failure of Real Stability).
Letd≥2 and Γ ∈{U(d),O(d)}. LetA,B bed×dreal diagonal matrices with elementary symmetric
invariants (sk) and (tk).
(a) Exact commutator defect identities:For every pair of Hermitian (resp. real symmetric)
matrices A,BU = UBU∗, writingC = ABU + BUA,
e2(C) −4e2(ABU) = 1
2 tr
(
[A,BU]2)
= −1
2 ∥[A,BU]∥2
F ≤0, (5)
e3(C) −8e3(ABU) = 1
2 tr(C) tr
(
[A,BU]2)
−tr
(
C[A,BU]2)
. (6)
(b) Universal closed forms fork= 1,2,3: For alld≥2 (with eΓ
3 valid ford≥3),
eΓ
1 (A,B) = 2
ds1t1, (7)
eΓ
2 (A,B) = 4
(d
2
)s2t2 −c2(Γ) Vd(A) Vd(B), (8)
eΓ
3 (A,B) = 8
(d
3
)s3t3 −c3(Γ) W3(A) W3(B), (9)
where the universal Weingarten constants are
c2(U(d)) = 1
d(d2 −1), c 2(O(d)) = 1
d(d−1)(d+ 2),
c3(U(d)) = 2
d(d−2)(d2 −1), c 3(O(d)) = 2
d(d−2)(d−1)(d+ 2).
In particular, at bothk = 2 and k = 3 and for everyd ≥3, the orthogonal and unitary
anticommutator defects satisfy the exact universal ratio
c2(O(d))
c2(U(d)) = c3(O(d))
c3(U(d)) = d+ 1
d+ 2. (10)
3

(c) Failure of multivariate real stability atd= 2: ForA= diag(1,0) and W = diag(w1,w2),
the sign-flipped Borcea–Brändén characteristic polynomial
˜QΓ
A(x; w1,w2) := EU∼Γ
[
det
(
xI2 + AUWU ∗+ UWU ∗A
)]
= x2 + (w1 + w2)x−αΓ(w1 −w2)2
(αU(2) = 1/6, αO(2) = 1/8) is real stable onH3
+ := {z∈C : Im(z) >0}3 at the multiplicative
baseline α= 0, butfails multivariate real stability onH3
+ for bothU(2) and O(2): it vanishes
at (x,w1,w2) = (2i,35i,11i) ∈H3
+ for U(2) and at(2i,29i,5i) ∈H3
+ for O(2) (equivalently,
eigenvalues yj = −wj in the open lower half-plane produce a rootx= 2i in the open upper
half-plane).
(d) Rank-1 universality:If rank(B) ≤1, sayB = diag(σ,0,..., 0) with σ∈R, then forevery
real diagonalA (even indefinite!), alld≥2, and bothΓ ∈{U(d),O(d)},
(p⋄Γ
d q)(x) = xd−2
(
x2 −2σs1
d x−σ2(d−1) c2(Γ) Vd(A)
)
is unconditionally real-rooted.
Proof. Part (a). Let pk(X) = tr(Xk). By cyclicity of trace alone (for arbitraryd×d matrices
A,BU, without assuming real symmetry),p1(C) = 2 tr(ABU) = p1(2ABU), p2(C) = 2 tr(A2B2
U) +
2 tr((ABU)2), and
p3(C) = 2 tr((ABU)3) + 3 tr(A2BUAB2
U) + 3 tr(A2B2
UABU).
Comparing againstp2(2ABU) = 4 tr((ABU)2) and p3(2ABU) = 8 tr((ABU)3) via Newton’s identi-
ties e2 = 1
2 (p2
1 −p2) and e3 = 1
6 (p3
1 −3p1p2 + 2p3) gives
e2(C) −4e2(ABU) = tr((ABU)2) −tr(A2B2
U) = 1
2 tr([A,BU]2),
and since A,BU are Hermitian, [A,BU]∗ = −[A,BU] is skew-Hermitian, so tr([A,BU]2) =
−tr([A,BU]∗[A,BU]) = −∥[A,BU]∥2
F ≤0. Similarly,
e3(C) −8e3(ABU) = −2 tr(ABU)
(
tr(A2B2
U) −tr((ABU)2)
)
+ tr(A2BUAB2
U) + tr(A2B2
UABU) −2 tr((ABU)3).
Expanding tr(C[A,BU]2) = 2 tr((ABU)3) −tr(A2BUAB2
U) −tr(A2B2
UABU) immediately yields
(6) for all square matrices (verified symbolically on generic non-symmetric3 ×3 matrices in
scripts/verify_anticommutator.py).
Part (b). Write A = µAI + A0 and B = µBI + B0 with tr(A0) = tr(B0) = 0 . Since
[A,BU] = [ A0,B0,U] is shift-invariant ande1(C) = 2 tr(ABU), EΓ[e1(C)] = 2
ds1t1. For k = 2,
taking expectations in (5) gives
EΓ[e2(C) −4e2(ABU)] = EΓ
[
tr(A0B0,UA0B0,U) −tr(A2
0B2
0,U)
]
.
By invariance,EΓ[tr(A2
0B2
0,U)] = 1
d tr(A2
0) tr(B2
0). By exact degree-2 Weingarten calculus [7]:
• ForU(d): WgU(d)(id) = 1
d2−1 andWgU(d)((12)) = − 1
d(d2−1) ; tracelessnesskillsallcontractions
except σ = id,τ = (12) , yielding EU(d)[tr((A0B0,U)2)] = − 1
d(d2−1) tr(A2
0) tr(B2
0). Hence
EU(d)[e2(C) −4e2(ABU)] = − d
d2−1 tr(A2
0) tr(B2
0) = − 1
d(d2−1) Vd(A)Vd(B).
• For O(d): the 3 ×3 Brauer Gram matrix on pair partitions of{1,2,3,4}has inverse entries
WgO(d)(diag) = d+1
d(d−1)(d+2) and WgO(d)(off) = − 1
d(d−1)(d+2) . Tracelessness leaves1 diagonal
and 3 off-diagonal surviving pairs, soEO(d)[tr((A0B0,U)2)] = d−2
d(d−1)(d+2) tr(A2
0) tr(B2
0), giving
− d
(d−1)(d+2) tr(A2
0) tr(B2
0) = − 1
d(d−1)(d+2) Vd(A)Vd(B).
4

Fork= 3, substitutingC = 2µAµBI+ 2µBA0 + 2µAB0,U + C0 (with C0 = A0B0,U + B0,UA0) into
(6) decomposesEΓ[e3(C) −8e3(ABU)] into four homogeneous pieces in(µA,µB):
EΓ[e3(C) −8e3(ABU)] = (d−2)µAµBEΓ[tr([A0,B0,U]2)] −2µBEΓ[tr(A0[A0,B0,U]2)]
−2µAEΓ[tr(B0,U[A0,B0,U]2)]
+ EΓ
[1
2 tr(C0) tr([A0,B0,U]2) −tr(C0[A0,B0,U]2)
]
.
Using tr(A0[A0,B0,U]2) = tr(A2
0B0,UA0B0,U)−tr(A3
0B2
0,U), noting that invariance of Haar measure
under U ↦→¯U (for real diagonalA0,B0) equatesEΓ[tr(A2
0B0,UA0B2
0,U)] = EΓ[tr(A2
0B2
0,UA0B0,U)],
and solving the exact symbolic6 ×6 unitary and15 ×15 orthogonal Weingarten linear systems
GΓ(d) x= b over the rational function fieldQ(d) (certified symbolically for alld≥3 in scripts/
verify_anticommutator.py) yields, withpk(X) = tr(Xk):
EU(d)
[
−2 tr(A0[A0,B0,U]2)
]
= 2d
d2 −1p3(A0)p2(B0),
EO(d)
[
−2 tr(A0[A0,B0,U]2)
]
= 2d
(d−1)(d+ 2)p3(A0)p2(B0),
EU(d)[e3(C0) −8e3(A0B0,U)] = − 2d
(d−2)(d2 −1)p3(A0)p3(B0),
EO(d)[e3(C0) −8e3(A0B0,U)] = − 2d
(d−2)(d−1)(d+ 2)p3(A0)p3(B0).
Combining all four pieces with(4)—namely W3(A) = d
(
(d−2)µAp2(A0) −p3(A0)
)
—reproduces
−c3(Γ)W3(A)W3(B) identically for alld≥3.
Part (c). At α= 0, ˜QA(x; w1,w2) = x(x+ w1 + w2) is manifestly real stable onH3
+ because
Im(x) >0 and Im(w1),Im(w2) >0 imply Im(x+ w1 + w2) >0. By contrast, direct substitution
into ˜QΓ
A(x; w1,w2) = x2 +(w1 +w2)x−αΓ(w1 −w2)2 gives, forU(2) (α= 1/6) at(2i,35i,11i) ∈H3
+,
(2i)2 + (46i)(2i) −1
6 (24i)2 = −4 −92 + 96 = 0 , and forO(2) (α = 1/8) at (2i,29i,5i) ∈H3
+,
(2i)2 + (34i)(2i) −1
8 (24i)2 = −4 −68 + 72 = 0 (Lean theoremsreal_stability_failure_U2 ,
real_stability_failure_O2).
Part (d).If B = σe1e∗
1, thenBU = σvv∗for a unit vectorv= Ue1, soC = σ(Avv∗+vv∗A) has
image contained inspan{v,Av}and hencerank(C) ≤2 deterministically for everyU ∈Γ. Thus
ek(C) ≡0 for allk≥3, whilet1 = σ, t2 = 0, Vd(B) = (d−1)σ2. Substituting into(7)–(8) gives
(p⋄Γ
d q)(x) = xd−2(
x2 −2σs1
d x−σ2(d−1)c2(Γ)Vd(A)
)
, whose quadratic factor has discriminant
4σ2s2
1
d2 + 4σ2(d−1)c2(Γ)Vd(A) ≥0 because Vd(A) ≥0 and c2(Γ) >0.
3 Complete d = 2Dichotomy and Unconditionald = 3Bernstein–
Obrechkoff Theorem
At d= 2 and d= 3, Theorem 2.1(b) completely determines the entire characteristic polynomial
(p⋄Γ
d q)(x)! Even better, at d = 3 , the universal ratio (10) implies that S3 (multiplicative
convolution), O(3), andU(3) all lie on a single one-parameter pencil
Fλ(x) := 23(p⊠3 q)(x/2) −λ(s2
1 −3s2)(t2
1 −3t2)
6
(
x−2µ∗(A)µ∗(B)
)
, µ ∗(A) := s1s2 −9s3
2(s2
1 −3s2),
(11)
with λ= 0 giving 23(p⊠3 q)(x/2), λ= 4/5 giving p⋄O(3)
3 q, andλ= 1 giving p⋄U(3)
3 q (whenever
A,B are non-scalar; if either is scalar,Fλ ≡P⊠).
Theorem 3.1(d= 2 Dichotomy andd= 3 Real-Rootedness for Allλ≥0).
5

(a) Dimension d= 2: For Γ ∈{U(2),O(2)}(αU(2) = 1/6, αO(2) = 1/8),
(p⋄Γ
2 q)(x) = x2 −s1t1x+ 4s2t2 −αΓ(a1 −a2)2(b1 −b2)2
has discriminant∆Γ
2 = (a1 −a2)2t2
1 +4a1a2(b1 −b2)2 +4αΓ(a1 −a2)2(b1 −b2)2. Consequently,
p⋄Γ
2 q is unconditionally real-rooted whenevera1a2 ≥0 or b1b2 ≥0 (i.e. Aor B is positive or
negative semidefinite), and fails real-rootedness if and only if bothA,B are strictly indefinite
with ∆Γ
2 <0. In particular,A= B = diag(1,−1) gives x2 + 4/3 for U(2) and x2 + 2 for
O(2) (zero real roots).
(b) Dimension d= 3: Suppose A⪰0 (all roots ofp lie in[0,∞)) andB is an arbitrary real
symmetric 3 ×3 matrix (possibly indefinite). Then the entire pencilFλ(x) in (11) is real-
rooted forevery λ≥0. In particular, both(p⋄U(3)
3 q)(x) and (p⋄O(3)
3 q)(x) are unconditionally
real-rooted. Conversely, the semidefinite hypothesis is sharp: for the indefinite pairA= B =
diag(1,1,−1), (p⋄U(3)
3 q)(x) = x3 −2
3 x2 −4
3 x−8
3 has discriminant∆3(3P) = −18432 <0
and only1 real root.
Proof. Part (a). Expanding (s1t1)2 −16s2t2 = (a1 −a2)2t2
1 + 4a1a2(b1 −b2)2 (Lean theorem
d2_discriminant_identity) immediately yields∆Γ
2 ≥0 whenever a1a2 ≥0, and by(A,B)-
symmetry also wheneverb1b2 ≥0. At A = B = diag(1,−1), s1 = t1 = 0, s2 = t2 = −1, and
(a1 −a2)2 = (b1 −b2)2 = 4, givingx2 + 4 −16αΓ, which equalsx2 + 4/3 for U(2) and x2 + 2 for
O(2).
Part (b).If Aor Bis a scalar multiple ofI3, thens2
1 −3s2 = 0 or t2
1 −3t2 = 0, soFλ(x) = P⊠(x),
which is real-rooted forA⪰0 and arbitrary real symmetricB by Szegő’s composition theorem [13]
(see also [2]). Assume henceforth that neitherA nor B is scalar, soc:= 1
6 (s2
1 −3s2)(t2
1 −3t2) >0.
Again by Szegő’s composition theorem [13], the monic cubicP(x) := P⊠(x) = (x−r1)(x−r2)(x−r3)
has real rootsr1 ≤r2 ≤r3. Set x0 := 2µ∗(A)µ∗(B).
Step 1 (Elementary Obrechkoff reduction).We claim that ifr1 ≤x0 ≤r3, thenFλ(x) =
P(x) −λc(x−x0) is real-rooted for everyλ≥0. The caseλ= 0 is triviallyF0 = P; assumeλ> 0.
If x0 = rj coincides with a root ofP, factoring(x−rj) leaves the quadratic(x−ra)(x−rb) −λc,
whose discriminant (ra −rb)2 + 4λc >0 guarantees two additional real roots. Otherwise, if
x0 ∈(r1,r2), thenFλ(r1) = −λc(r1 −x0) >0, Fλ(x0) = P(x0) >0, Fλ(r2) = −λc(r2 −x0) <0,
and Fλ(r3) = −λc(r3 −x0) <0; sinceFλ(−∞) = −∞and Fλ(+∞) = +∞, the Intermediate Value
Theorem produces three real roots in(−∞,r1), (x0,r2), and(r3,+∞). The casex0 ∈(r2,r3) is
symmetric (Fλ(r1),Fλ(r2) >0, Fλ(x0) = P(x0) <0, Fλ(r3) <0, giving roots in(−∞,r1), (r2,x0),
(r3,+∞)). Thus it suffices to prover1 ≤x0 ≤r3.
Step 2 (Normalization and reduction tox0 >r3). Rescaling A and B by positive constants
does not change the sign ofA or the inclusionx0 ∈[r1,r3]. Writeai = τa + ˜ai and bi = τb + ˜bi
with ∑ ˜ai = ∑ ˜bi = 0 , and rescale so that∑ ˜a2
i = ∑ ˜b2
i = 6 , i.e., e2(˜a) = e2(˜b) = −3. By
Cardano’s cubic discriminant4(3)3 −27e3(˜a)2 ≥0, we may writee3(˜a) = 2u and e3(˜b) = 2v with
u,v ∈[−1,1]. Then
s1 = 3τa, s 2 = 3(τ2
a−1), s 3 = τ3
a−3τa+2u, t 1 = 3τb, t 2 = 3(τ2
b −1), t 3 = τ3
b −3τb+2v.
Let ˜amin = min(˜a1,˜a2,˜a3). Since the other two eigenvalues satisfy(˜aj −˜amin)(˜ak −˜amin) ≥0
and ˜aj + ˜ak = −˜amin, ˜aj˜ak = −3 + ˜a2
min, we obtain3˜a2
min −3 ≥0, hence ˜amin ≤−1. Because
A⪰0, we haveτa ≥−˜amin ≥1 and s3 = τ3
a −3τa + 2u≥0. Furthermore,µ∗(A) = τa −u and
µ∗(B) = τb −v. Setting w:= τb −v∈R (so τb = v+ w), the pivot becomesx0 = 2(τa −u)w.
Suppose for contradiction thatx0 /∈[r1,r3]. By negating B ↦→−B (which maps P(x) ↦→
−P(−x), ri ↦→−r4−i, x0 ↦→−x0, and preservesA⪰0), we may assume without loss of generality
that x0 >r3. Because P(x) = (x−r1)(x−r2)(x−r3) is monic and real-rooted,x0 >r3 implies
P(x0) >0, P ′(x0) >0, P ′′(x0) >0. (12)
6

Step 3 (Sign determinationv <0 and strict interiorityτa >1,|u|<1). Direct expansion
of P′(x0) and P′′(x0) (Lean theoremd3_pivot_derivatives) yields
P′(x0) = −12(1 −u2)w2 + 24v(τau−1)w−12(τ2
a −1)(1 −v2), (13)
P′′(x0) = −12(τav+ uw). (14)
Completing the square inw (Lean theoremd3_dP_discriminant_identity) gives
(1 −u2) P′(x0)
12 +
(
(1 −u2)w−v(τau−1)
)2 = D:= v2(τa −u)2 −(τ2
a −1)(1 −u2). (15)
First, we rule out the boundary values|u|= 1. If u = +1, then (13)–(14) become P′(x0) =
24v(τa−1)w−12(τ2
a−1)(1−v2) >0 andP′′(x0) = −12(τav+w) >0. This forcesτa >1 andvw> 0;
if v >0, thenw> 0 contradicts τav+ w< 0, whereas ifv <0, thenw< 0, and direct evaluation
yields P(x0) = 8(τa−1)2(1−v2)
(
3w+v(τa+2)
)
≤0, contradicting(12). Similarly, ifu= −1, then
s3 = (τa−2)(τa+1)2 ≥0 forces τa ≥2, whileP′(x0) = −24v(τa+1)w−12(τ2
a −1)(1−v2) >0 and
P′′(x0) = −12(τav−w) >0 force vw< 0; ifv >0, thenw< 0 contradicts τav−w< 0, whereas if
v <0, thenw> 0, and direct evaluation yieldsP(x0) = 8(τa + 1)2(1 −v2)
(
−3w+ v(τa −2)
)
≤0,
again contradicting (12).
Hence |u|< 1. If τa = 1, then s3 = 2(u−1) < 0, contradicting A ⪰0. Therefore τa > 1
and |u|< 1, so 1 −u2 > 0 and τ2
a −1 > 0. By (15) and P′(x0) > 0, we havez2 < Dwhere
z= (1 −u2)w−v(τau−1), andD> 0 forces v̸= 0. Now use the exact algebraic identities (Lean
theorem d3_sign_preservation_identities):
(1−u2)(τav+uw) = v(τa−u)+ uz, v 2(τa−u)2 −u2D= (1−u2)
(
v2(τa−u)2 +u2(τ2
a−1)
)
>0.
Hence |uz|≤| u|
√
D <|v(τa −u)|, soτav+ uw has the exact same sign asv(τa −u) (and since
τa >1 >u, the same sign asv). Therefore P′′(x0) = −12(τav+ uw) >0 forces v <0.
Step 4 (Affine reduction inY = 1 −V2 and Bernstein positivity certificate). Set
V := −v∈(0,1] and Y := 1 −V2 ∈[0,1). By Lean theoremd3_P_affine_in_Y, P(x0) is affine
in Y:
P(x0) = A0(w) + B0(w) Y,
where
A0(w) = 8(1 −u2)w2(uw−3τaV), B 0(w) = 8s3(3w−V) −24(τ2
a −1)(τa −u)w.
Moreover, P′(x0) >0 is equivalent to0 ≤Y <Ymax(w), where
Ymax(w) := −(1 −u2)w2 −2V(τau−1)w
τ2a −1 >0.
Positivity ofYmax(w) forces τau−1 ̸= 0 (so z∗ := −2(τau−1)
1−u2 ̸= 0) and restrictsw to the open
interval between0 and Vz∗; parameterizew = Vz∗s with s∈(0,1). Because P(x0) is affine in
Y ∈[0,Ymax(w)) ⊂[0,Ymax(w)], provingP(x0) ≤0 at both endpointsY = 0 and Y = Ymax(w)
yields P(x0) ≤0, contradicting (12)!
• Endpoint Y = 0: Since uw−3τaV = V(uz∗s−3τa) is linear ins∈[0,1], ats= 0 it equals
−3τaV <0, and ats= 1 it equals
V
(−2u(τau−1)
1 −u2 −3τa
)
= − V
1 −u2
(
τa(3 −u2) −2u
)
.
By Lean theoremd3_endpoint_Y0_factor_pos, τa(3 −u2) −2u= (τa −1)(3 −u2) + (1−
u)(3 + u) >0 for τa >1,|u|<1. Hence A0(w) ≤0 for alls∈(0,1).
7

−2 0 2 4−20
−10
0
10
x
Fλ(x)
(a) d= 3 Obrechkoff flow (A= diag(2,1,0))
λ= 0 (S3)
λ= 4/5 (O(3))
λ= 1 (U(3))
λ= 2
Pivot (x0,P(x0))
0 0.5 1 1.5 2
1
2
3
4
5
SOS edgex= −1/4
Root locationx
Half-dimension m (d= 2m)
(b) Exact(m,m) root split ofPU(2m)
Pm,Pm(x)
m roots in (−1/4,0)
m roots in (0,2)
Figure 1: (a) The d = 3 Obrechkoff interlacing pencil Fλ(x) for A = diag(2,1,0), B =
diag(2,0,−1), pivoting through (x0,P(x0)) = ( −2/7,1376/1029) and remaining strictly real-
rooted for allλ ≥0 (Theorem 3.1(b)). (b) Exact root distribution of the unitary projection
anticommutatorPU(2m)
Pm,Pm(x) form= 1,..., 5, illustrating the exact(m,m) partition across(−1/4,0)
and (0,2) bounded strictly away from the SOS edgex= −1/4 (Theorem 4.1).
• Endpoint Y = Ymax(w): By exact algebraic expansion (certified in Lean theoremd3_end
point_Ymax_bernstein),
(τ2
a −1)
(
A0 + B0Ymax
)
= 32V3s(τau−1)2
(1 −u2)2
[
Q0(1 −s)2 + 2Ms(1 −s) + Q1s2
]
,
where all three Bernstein coefficients are nonpositive:
Q0 = −(1 −u2)s3 ≤0,
Q1 = −(τ2
a −1)
(
τa(3 −u2) −2u
)
<0,
−M = τ3
a(u2 + 2) −9τ2
au+ τa(6u2 + 3) −u3 −2u.
Setting x:= τa −1 >0 and y:= 1 −u∈(0,2), Lean theoremsd3_bernstein_M_identity
and d3_bernstein_M_nonneg give the exact manifest positivity identity
−M =
(
2 + (1−y)2)
x3 + 3y(1 + y)x2 + 9y2x+ y2(4 + y) >0.
Hence Q0(1 −s)2 + 2Ms(1 −s) + Q1s2 <0 for alls∈(0,1), soP(x0)|Y=Ymax <0.
By affinity inY, P(x0) ≤0, contradicting(12). Thusr1 ≤x0 ≤r3 and Fλ is real-rooted for all
λ ≥0. Finally, forA = B = diag(1,1,−1) (s1 = t1 = 1, s2 = t2 = −1, s3 = t3 = −1), (11) at
λ= 1 gives x3 −2
3 x2 −4
3 x−8
3 ; clearing denominators gives3x3 −2x2 −4x−8 with discriminant
−18432 <0 (Lean theoremd3_indefinite_counterexample_U3).
4 All-Dimensions Unitary Projection Anticommutator via Jacobi
Christoffel–Darboux Duality
To break beyondd= 3 into arbitrary dimensiond≥2, we consider the canonical semidefinite
testbed of two orthogonal projectionsPr,Ps of ranks 1 ≤r,s ≤d−1. Here a hidden bridge
emerges between Halmos’s two-projections geometry [9], the Jacobi Unitary Ensemble [6, 8], and
the Christoffel–Darboux kernel of classical orthogonal polynomials [14, 3, 1].
For integers α,β ≥ 0, let π(α,β)
n (u) denote the monic Jacobi polynomial of degree n on
[0,1] orthogonal with respect to the weightwα,β(u) = uα(1 −u)β, with squaredL2-norm hn =∫1
0 π(α,β)
n (u)2wα,β(u) du> 0.
8

Theorem 4.1(All-Dimensions Unitary Projection Anticommutator Theorem). Let d≥2 and
1 ≤r,s ≤d−1, and letPr,Ps be rank-r and rank-s orthogonal projections inCd. Set
m:= min(r,s,d −r,d −s), α := |r−s|, β := |d−r−s|,
and
(n0,n2) :=
{
(d−2m,0) if r+ s≤d,
(|r−s|,r + s−d) if r+ s>d.
(a) Exact Jacobi Christoffel–Darboux formula:Under the quadratic parameterization
x= t(t−1),
PU(d)
Pr,Ps
(
t(t−1)
)
=
(
t(t−1)
)n0(
t(t−1) −2
)n2
×π(α,β)
m+1 (t2) π(α,β)
m ((1 −t)2) −π(α,β)
m (t2) π(α,β)
m+1 ((1 −t)2)
2t−1 .
(16)
(b) Unconditional real-rootedness and exact(m,m) spectral partition:For everyd≥2
and every1 ≤r,s ≤d−1, PU(d)
Pr,Ps(x) is 100% real-rooted. Itsd= 2m+ n0 + n2 roots consist
of:
• n0 roots atx= 0 and n2 roots atx= 2;
• exactly m simple rootsin the negative interval(−1/4,0);
• exactly m simple rootsin the positive interval(0,2).
(c) Exact Christoffel–Darboux sum-of-squares edge certificate atx= −1/4:
(−1)n0+n2 PU(d)
Pr,Ps(−1/4) =
(1
4
)n0 (9
4
)n2
hm
m∑
j=0
π(α,β)
j (1/4)2
hj
>0. (17)
Proof. Part (a). By Halmos’s two-projections theorem [9], for almost everyU ∈U(d) the pair
(Pr,QU) with QU = UPsU∗ decomposes Cd orthogonally into: (i) then0-dimensional subspace
(ker Pr ∩kerQU) ⊕(ran Pr ∩kerQU) ⊕(kerPr ∩ran QU) on whichPrQU + QUPr = 0, (ii) the
n2-dimensional subspaceran Pr∩ran QU on whichPrQU+QUPr = 2I, and (iii)morthogonal 2×2
blocks on whichPr = ( 1 0
0 0 ) and QU =
(
c2
j cjsj
cjsj s2
j
)
with principal anglesθj ∈(0,π/2), cj = cos θj,
sj = sin θj, anduj := c2
j ∈(0,1). On thej-th block,
PrQU + QUPr =
(
2c2
j cjsj
cjsj 0
)
,
whose characteristic polynomial isx2 −2ujx−uj(1 −uj). Substituting x= t(t−1) factors this
quadratic cleanly as
(
t(t−1)
)2 −2ujt(t−1) −uj(1 −uj) = (t2 −uj)
(
(1 −t)2 −uj
)
.
For Haar-distributed U ∈ U(d), the squared cosines (u1,...,u m) follow the Jacobi Unitary
Ensemble on[0,1]m with joint density proportional to∏
1≤i<j≤m(ui−uj)2 ∏m
j=1 uα
j(1 −uj)β [6, 8].
By the Brézin–Hikami / Baik–Deift–Strahov two-point characteristic polynomial identity [3, 1] for
unitary ensembles,
EJUE


m∏
j=1
(z1 −uj)(z2 −uj)

= π(α,β)
m+1 (z1) π(α,β)
m (z2) −π(α,β)
m (z1) π(α,β)
m+1 (z2)
z1 −z2
.
9

Setting z1 = t2 and z2 = (1 −t)2 gives z1 −z2 = 2t−1 and yields(16). Note that the numerator
is antisymmetric undert↦→1 −t with leading term2t4m+1, so dividing by2t−1 yields a monic
polynomial F(t) of degree4min tsymmetric undert↦→1 −t, hence a monic polynomial of degree
2m in x= t(t−1).
Part (c).Applying L’Hôpital’s rule to(16) as t→1/2 (where d
dt[t2]|1/2 = +1, d
dt[(1 −t)2]|1/2 =
−1, and d
dt[2t−1] = 2) gives
F(1/2) = π′
m+1(1/4) πm(1/4) −π′
m(1/4) πm+1(1/4) = hm
m∑
j=0
π(α,β)
j (1/4)2
hj
>0
by the confluent Christoffel–Darboux identity [14, Theorem 3.2.2] (the j = 0 term alone is
hm/h0 >0). Multiplying by(−1/4)n0(−9/4)n2 proves (17).
Part (b). Let 0 <ξ1 <··· <ξm <1 be them simple roots ofπm := π(α,β)
m , interlaced by the
m+ 1 simple roots0 < η1 < ξ1 < η2 <··· < ξm < ηm+1 <1 of πm+1 [14]. Define the rational
function Rm(u) := πm+1(u)/πm(u). By the confluent Christoffel–Darboux identity,
R′
m(u) = π′
m+1(u)πm(u) −π′
m(u)πm+1(u)
πm(u)2 = hm
πm(u)2
m∑
j=0
πj(u)2
hj
>0 (18)
at every u /∈{ξ1,...,ξ m}. In particular, Rm is strictly increasing on every pole-free interval,
jumping from+∞to −∞as u increases across each poleξj (so πm+1(ξj)/π′
m(ξj) <0 at every
j). Moreover,Rm(1) >0 (since 1 >ηm+1 >ξm) andRm(0) <0 (since πm(0) and πm+1(0) have
opposite signs(−1)m and (−1)m+1), whenceRm(1) −Rm(0) >0.
Notice thatt↦→x= t(t−1) maps (1/2,1) bijectively onto(−1/4,0) and (1,2) bijectively onto
(0,2). Since F(t) has degree2m in x, it suffices to show thatF(t) has at leastm distinct roots in
(1,2) and at leastm distinct roots in(1/2,1):
• Positive intervalt∈(1,2) (x∈(0,2)): Here t2 >1 >ξm, soπm(t2) >0 and Rm(t2) is
continuous and finite, while(t−1)2 increases strictly from0 to 1, crossing allm simple
poles ξ1 <··· <ξm at t+
j := 1 +
√
ξj ∈(1,2). On (1,t+
1 ), Rm(t2) −Rm((t−1)2) starts at
Rm(1)−Rm(0) >0 at t= 1 and tends to−∞as t→(t+
1 )−, giving a root in(1,t+
1 ). On each
of them−1 intervals(t+
j ,t+
j+1) (1 ≤j ≤m−1), Rm(t2) −Rm((t−1)2) sweeps from+∞
to −∞, giving at least one root per interval. Together this yields at least1 + (m−1) = m
distinct roots in(1,2).
• Negative intervalt∈(1/2,1) (x∈(−1/4,0)): Write H(t) := Rm(t2) −Rm((1 −t)2). On
every pole-free subinterval of(1/2,1), (18) implies
H′(t) = 2tR′
m(t2) + 2(1−t) R′
m
(
(1 −t)2)
>0.
Each rootξj ∈(0,1) \{1/4}creates exactly one pole ofH in (1/2,1): att=
√
ξj if ξj >1/4,
or at t = 1 −
√
ξj if ξj < 1/4. Let 1/2 < τ1 < ··· < τk < 1 be the distinct poles ofH
in (1/2,1), let c ≥0 be the number of pole coincidences (τi =
√
ξj = 1 −√ξℓ for some
ξj >1/4 >ξℓ), and letϵ∈{0,1}indicate whetherπm(1/4) = 0. By counting themdistinct
roots ofπm, we havek+ c+ ϵ= m.
Crucially, ast increases acrossany pole τi (whether fromt2 = ξj, (1 −t)2 = ξℓ, or both),
both Rm(t2) and −Rm((1 −t)2) jump from+∞to −∞(the latter because(1 −t)2 decreases
across ξℓ). Thus:
1. If k ≥1, then H increases strictly from−∞to +∞on each of thek−1 intervals
(τi,τi+1) (1 ≤i≤k−1), givingk−1 roots, and increases strictly from−∞at τ+
k to
H(1) = Rm(1) −Rm(0) >0 at t= 1, giving1 root in(τk,1).
10

2. At each of thec coincidences τi =
√
ξj = 1 −√ξℓ, πm(τ2
i ) = πm((1 −τi)2) = 0 so
F(τi) = 0 directly; moreover,F′(τi) is proportional toπ′
m(ξj)π′
m(ξℓ)
[πm+1(ξj)
π′m(ξj) (−2(1 −
τi)) −πm+1(ξℓ)
π′m(ξℓ) (2τi)
]
̸= 0 because both terms inside the bracket are strictly positive
(Lean theoremproj_coincidence_simple_root), yieldingcsimple roots distinct from
the open-interval roots.
3. If ϵ = 1 (πm(1/4) = 0), then ast →(1/2)+, t2 →(1/4)+ sends Rm(t2) →−∞ and
(1 −t)2 →(1/4)−sends −Rm((1 −t)2) →−∞, soH(t) increases from−∞to +∞on
(1/2,τ1) (or toH(1) >0 on (1/2,1) if k= 0), yielding1 additional root.
Summing all cases (includingk= 0,c = 0,ϵ = 1, which gives1 = mroot in(1/2,1)) produces
at leastk+ c+ ϵ= m distinct roots ofF(t) in (1/2,1).
Since degxF = 2m, both(−1/4,0) and (0,2) contain exact counts ofm simple roots, completing
the proof.
5 Exact QuarticU(4) Formula, Orthogonal Splitting, and Failure
of Linear Interpolation atd = 4
At d= 4, two genuinely new structural phenomena emerge: the degree-4 Weingarten expansion
acquires atwo-transposition (2,2)-cycle sector that breaks the universalO(d)/U(d) single-scalar
proportionality (10), and linear interpolation from24(p⊠4 q)(x/2) to p⋄U(4)
4 q fails real-rootedness
even on the canonical projection pair(P2,P2)!
Theorem 5.1(Quartic U(4) Formula,O(4)/U(4) Splitting, and Linear Failure).
(a) Exact U(4) closed form: For d = 4 , the coefficients eU(4)
1 ,eU(4)
2 ,eU(4)
3 are given by
Theorem 2.1(b) withc2(U(4)) = 1 /60 and c3(U(4)) = 1 /60 (so e2 = 2
3 s2t2 − 1
60 (3s2
1 −
8s2)(3t2
1 −8t2) and e3 = 2s3t3 − 1
15 (s1s2 −6s3)(t1t2 −6t3)), and the exact quartic constant
term is
eU(4)
4 (A,B) = 16s4t4 + 1
60
(
5s1s3t1t3 −3s1s3t2
2 + 28s1s3t4 −3s2
2t1t3 + s2
2t2
2
+ 12s2
2t4 + 28s4t1t3 + 12s4t2
2 −880s4t4
)
.
(19)
(b) Quartic SOS invariant and indefinite counterexample:For B = diag(1,0,0,−1),
eU(4)
4 (A,B) = 1
60
(
s2
2 −3s1s3 + 12s4
)
= 1
120
[(
(a1 −a2)(a3 −a4)
)2 +
(
(a1 −a3)(a2 −a4)
)2
+
(
(a1 −a4)(a2 −a3)
)2]
≥0.
For the indefinite pairA = diag(1,1,−1,−1) and B = diag(1,0,0,−1), (p⋄U(4)
4 q)(x) =
x4 −4
5 x2 + 4
15 has biquadratic discriminant−32
75 <0 and zero real roots.
(c) Non-proportionalO(4)/U(4) splitting on(P2,P2): For the rank-2 projection pair(P2,P2)
in d= 4,
24(P2 ⊠4 P2)(x/2) = x4 −2x3 + 2
3 x2,
(P2 ⋄O(4)
4 P2)(x) = x4 −2x3 + 4
9 x2 + 2
9 x+ 1
90 ,
(P2 ⋄U(4)
4 P2)(x) = x4 −2x3 + 2
5 x2 + 4
15 x+ 1
60 .
11

Both O(4) and U(4) polynomials have4 distinct real roots. Relative to24(P2 ⊠4 P2)(x/2), the
O(4)/U(4) defect ratio equals5/6 = (d+ 1)/(d+ 2) at k= 2,3, but drops to(1/90)/(1/60) =
2/3 ̸= 5/6 at k= 4.
(d) Failure of linear interpolation atd= 4: In sharp contrast to Theorem 3.1(b) atd= 3,
the exact linear midpoint between24(P2 ⊠4 P2)(x/2) and (P2 ⋄U(4)
4 P2)(x),
F1/2(x) := 1
2
(
24(P2 ⊠4 P2)(x/2) + (P2 ⋄U(4)
4 P2)(x)
)
= x4 −2x3 + 8
15 x2 + 2
15 x+ 1
120 ,
has strictly negative quartic discriminant∆4(120F1/2) <0 and therefore possesses only2
real roots and1 non-real complex conjugate pair (approximately−0.0857 ±0.0443i).
Proof. Part (a). Expanding det(ABU + BUA) by Leibniz’s formula with(ABU + BUA)i,j =
(ai + aj) ∑d
k=1 UikbkUjk and taking the Haar expectation via the unitary Weingarten formula [7]
(where distinct row indices forceσ= π−1) gives the exact all-d determinant identity
EU(d)
[
det(ABU + BUA)
]
=
∑
π∈Sd
sgn(π)
( d∏
r=1
(ar + aπ(r))
) ∑
τ∈Sd
WgU(d)(π−1τ−1) pλ(τ)(B),
where pλ(τ)(B) = ∏
c∈cycles(τ) tr(B|c|). Evaluating this exact 24 ×24 U(4) Weingarten sum
symbolically over the eight-variable polynomial ringQ[a1,a2,a3,a4,b1,b2,b3,b4] reproduces (19)
identically (certified symbolically inscripts/verify_anticommutator.py , and additionally
cross-checked against Theorem 4.1 on all6 projection pairs(Pr,Ps) with 1 ≤r≤s≤3).
Part (b). For B = diag(1,0,0,−1), t1 = t3 = t4 = 0 and t2 = −1; substituting into(19)
gives e4 = 1
60 (s2
2 −3s1s3 + 12s4). The sum-of-squares identity and the biquadratic discriminant
(−12)2 −4(15)(4) = −96 <0 for 15(x4 −4
5 x2 + 4
15 ) are certified in Lean theoremsd4_quartic_i
nvariant_sos and d4_indefinite_biquadratic_counterexample.
Part (c). For O(4) on (P2,P2), Halmos’s theorem yields m = 2 principal angles 0 ≤
θ1 ≤ θ2 ≤ π/2 whose squared cosines (u1,u2) follow the real orthogonal (βDyson = 1 ) Ja-
cobi ensemble with exponents (|r−s|−1
2 ,|d−r−s|−1
2 ) = ( −1/2,−1/2), i.e. joint density propor-
tional to |u1 −u2|∏2
j=1 u−1/2
j (1 −uj)−1/2 on [0,1]2 [6, 8] (see [8, Ch. 3]). Under uj = cos2 θj,
duj/
√
uj(1 −uj) = 2 dθj, so the joint density on0 ≤θ1 ≤θ2 ≤π/2 is simply proportional
to cos2 θ1 −cos2 θ2. Exact trigonometric integration of ∏2
j=1
(
x2 −2 cos2 θj x−cos2 θj sin2 θj
)
against (cos2 θ1 −cos2 θ2) dθ1 dθ2 yields x4 −2x3 + 4
9 x2 + 2
9 x + 1
90 (verified symbolically in
scripts/verify_anticommutator.py). The standard quartic four-real-roots criterion (∆4 >0,
8ac−3b2 <0, 64a3e−16a2c2 + 16ab2c−16a2bd−3b4 <0) for bothO(4) and U(4) and the ratio
inequality 2/3 ̸= 5/6 are certified in Lean theoremsd4_U4_O4_P2_P2_four_real_roots and
d4_O4_vs_U4_nonproportional_splitting.
Part (d). Clearing denominators gives 120F1/2(x) = 120 x4 −240x3 + 64x2 + 16x + 1,
whose exact quartic discriminant is ∆4(120F1/2) = −37,704,499,200 < 0 (certified in Lean
theorem d4_linear_interpolation_failure_discriminant and exact Sturm root count= 2
in scripts/verify_anticommutator.py). Since any real degree-4 polynomial with∆4 <0 has
exactly 2 distinct real roots and1 complex conjugate pair,F1/2 is not real-rooted.
6 Formal Verification and Reproducibility
To ensure complete reproducibility and zero floating-point artifacts, our proofs are backed by two
complementary machine-checked verification layers inlluiseriksson/finite-free-anticommu
tator-chasm (mirrored in the archival package undersrc/lean/ and src/python/, summarized
in Table 1):
12

−1 −0.8 −0.6 −0.4 −0.2 0−1
−0.8
−0.6
−0.4
−0.2
0
Non-real
(∆U(2)
2 <0)
All real
(incl. PSD)
ρA = a2/a1 ∈[−1,0]
ρB = b2/b1 ∈[−1,0]
(a) d= 2 indefinite failure boundary (∆Γ
2 = 0)
S2 (α= 0)
O(2) (α= 1/8)
U(2) (α= 1/6)
−0.2 −0.1 0 0.1
0
2
4
x
100 ·P(x)
(b) d= 4 (P2,P2): linear midpoint lifts offR
24(P2 ⊠4 P2)(x/2)
O(4) (4 real)
U(4) (4 real)
F1/2 (2 real!)
Figure 2: (a) Exact d = 2 phase boundaries ∆Γ
2 = 0 for indefinite spectra A = diag(1,ρA),
B = diag(1,ρB) (ρA,ρB ∈[−1,0]), showing that non-commuting Haar averaging strictly shrinks
the failure corner asα increases from0 (S2) to1/8 (O(2)) and1/6 (U(2)). (b) Canonical d= 4
projection pair(P2,P2) near (−1/4,0): both O(4) and U(4) dip cleanly below0 to create two
negative real roots, whereas the linear midpointF1/2 remains strictly positive on[−0.28,0.18] and
loses two real roots (Theorem 5.1(d)).
1. Standalone Lean 4.36.0 formalization: Files lean/FiniteFreeAnticommutato
r.lean and lean/AuditAxioms.lean provide 28 zero-Mathlib theorems over Z (lift-
ing to R by polynomial identity and manifest sum-of-squares positivity) compiled with
-DwarningAsError=true, zero sorry, depending solely on core Lean axioms (propext,
Classical.choice, Quot.sound, or zero axioms fordecide-certified witnesses). In particu-
lar, Lean formally certifies all seven algebraic and Bernstein positivity steps of thed= 3
proof, the spectral variance and quartic SOS decompositions, the Gaussian-integer real-
stability failure witnesses onH3
+, the completed= 2 dichotomy, the coincidence simple-root
sign lemma and edge evaluation for Theorem 4.1, and the exact quartic discriminant proofs
of 4/4 real roots forU(4) and O(4) versus 2/4 real roots forF1/2.
2. AST-audited zero-float SymPy verifier:Files scripts/verify_anticommutator.py
and tests/test_anticommutator.py enforce an AST self-audit guaranteeing zero floating-
pointliterals, float() casts, orfloating-pointlibraries. Theyverifythecommutatoridentities
(5)–(6) on generic non-symmetric3 ×3 matrices, symbolically solve the6 ×6 unitary and
15 ×15 orthogonal Weingarten linear systems overQ(d) to certify Theorem 2.1(b) for
all d ≥3, verify O(3) via exact ZYZ Euler-angle trigonometric integration, check all84
projection triples(d,r,s) for 2 ≤d≤8 (1 ≤r≤s≤d−1) via exact Sturm root counting
and the edge SOS identity(17), prove(19) identically overQ[a1,...,b 4] directly from the
24 ×24 U(4) Weingarten matrix, evaluate the exactO(4) CS-angle integral on(P2,P2), and
certify ∆4 <0 and Sturm count2/4 for F1/2.
7 Open Problems
In addition to Theorems 2.1–5.1, in a separate exploratory numerical search (distinct from the
strictly zero-float proof verifierscripts/verify_anticommutator.py), we stress-tested the exact
quartic U(4) formula (19) on 200,000 random semidefinite/indefinite pairs (A ⪰0, arbitrary
indefinite B) with exact Sturm root counting, followed by150 L-BFGS-B runs and4 multi-scale
(10[−6,6]) differential-evolution adversarial attacks maximizingmaxj |Im(λj)|, encounteringzero
non-real-rooted instances. Together with Theorems 2.1(d), 3.1, and 4.1, this motivates three
concrete open problems:
13

Conjecture 7.1(Semidefinite Finite Free Anticommutator Conjecture). For every dimension
d ≥4, both Γ ∈{U(d),O(d)}, every positive semidefiniteA ⪰0, and every real symmetricB
(even indefinite), the finite free anticommutator(p⋄Γ
d q)(x) is unconditionally real-rooted.
Open Problem 7.2(Orthogonal Projection Anticommutator and Pfaffian Jacobi Duality). For
Γ = O(d) (βDyson = 1), the squared principal cosines of two Haar-random projections(Pr,UPsU⊤)
follow the Jacobi Orthogonal Ensemble. DoesPO(d)
Pr,Ps(x) admit an exact skew-orthogonal / Pfaffian
analogue of (16) proving unconditional real-rootedness and the exact(m,m) root partition across
(−1/4,0) and (0,2) for alld,r,s?
Open Problem 7.3(Free Anticommutator Limit and Nonlinear Real-Rooted Preservers). As
d→∞ with empirical spectral distributionsµAd →µ and µBd →ν, does the root distribution
of (pd ⋄Γ
d qd)(x) converge weakly to the free anticommutatorµ⋄ν studied by Nica–Speicher [12]
and Vasilchuk [15]? More broadly, because Theorem 2.1(c) and Theorem 5.1(d) rule out both
Borcea–Brändén linear stability and linear interpolation from⊠d, what nonlinear structural
principle (such as curved multi-sector interlacing families or determinantal/Pfaffian polynomial
kernels) governs real-rootedness of Haar-averaged matrix polynomials?
AI Assistance and Verification Disclosure.This research was conducted by the author using
Google Antigravity as an interactive symbolic-exploration, drafting, and formalization assistant.
All mathematical proofs were independently audited line by line and verified across three layers:
standalone Lean 4.36.0 machine proofs, AST-audited zero-float SymPy symbolic verification, and
independent blind referee screening.
References
[1] J. Baik, P. Deift, and E. Strahov,Products and ratios of characteristic polynomials of random
Hermitian matrices, J. Math. Phys.44 (2003), 3657–3670.
[2] J. Borcea and P. Brändén,The Lee–Yang and Pólya–Schur programs. I. Linear operators
preserving stability, Invent. Math.177 (2009), 541–569.
[3] E. Brézin and S. Hikami,Characteristic polynomials of random matrices, Comm. Math. Phys.
214 (2000), 111–135.
[4] J. Campbell,Commutators in finite free probability, I, arXiv:2209.00523 (2022).
[5] J. Campbell, R. Morales, and D. Perales,Even Hypergeometric Polynomials and Finite Free
Commutators, SIGMA21 (2025), 108, arXiv:2502.00254.
[6] B. Collins,Product of random projections, Jacobi ensembles and universality problems arising
from free probability, Probab. Theory Related Fields133 (2005), 315–344.
[7] B. Collins and P. Śniady,Integration with respect to the Haar measure on unitary, orthogonal
and symplectic group, Comm. Math. Phys.264 (2006), 773–795.
[8] P. J. Forrester,Log-Gases and Random Matrices, London Mathematical Society Monographs
Series, Vol. 34, Princeton University Press, 2010.
[9] P. R. Halmos,Two subspaces, Trans. Amer. Math. Soc.144 (1969), 381–389.
[10] A. W. Marcus, D. A. Spielman, and N. Srivastava,Interlacing families I: Bipartite Ramanujan
graphs of all degrees, Ann. of Math.182 (2015), 307–325.
[11] A. W. Marcus, D. A. Spielman, and N. Srivastava,Finite free convolutions of polynomials,
Probab. Theory Related Fields182 (2022), 807–848.
14

[12] A. Nica and R. Speicher,Commutators of free random variables, Duke Math. J.92 (1998),
553–592.
[13] G. Szegő, Bemerkungen zu einem Satz von J. H. Grace über die Wurzeln algebraischer
Gleichungen, Math. Z.13 (1922), 28–55.
[14] G. Szegő,Orthogonal Polynomials, Amer. Math. Soc. Colloq. Publ., Vol. 23, Providence, RI,
1939.
[15] V. Vasilchuk,On the asymptotic distribution of the commutator and anticommutator of
random matrices, J. Math. Phys.44 (2003), 1882–1908.
15
