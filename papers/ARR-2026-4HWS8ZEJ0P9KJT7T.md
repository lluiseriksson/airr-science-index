# Morgenstern Gate-Bit Conservation, Complex-FFT vs. Finite-Field NTT Precision Dichotomy, and Exact Straight-Line Circuit Certificates from the N(log N)^(1/2) Fourier Exponent

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4HWS8ZEJ0P9KJT7T/](https://airr.science/papers/ARR-2026-4HWS8ZEJ0P9KJT7T/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4HWS8ZEJ0P9KJT7T/versions/v1/paper.pdf](https://airr.science/papers/ARR-2026-4HWS8ZEJ0P9KJT7T/versions/v1/paper.pdf)
- **AIRR Identifier:** `ARR-2026-4HWS8ZEJ0P9KJT7T` (`v1`) · **Date:** `2026-11-25` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Quantum physics, Quantum information
- **Keywords:** Finite Fourier transform linear complexity, Morgenstern gate-bit conservation, post-quantum ML-KEM Kyber NTT, Pythagorean rectangular rank-support separation, straight-line circuit DAG certification, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 2.58/10 (3★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24643146](https://doi.org/10.5281/zenodo.24643146) · **ARK:** [ark:/77985/a1arr20264hws8zej0p9kjt7t.v1](https://n2t.net/ark:/77985/a1arr20264hws8zej0p9kjt7t.v1)

## How to Cite

> Lluis Eriksson (2026). Morgenstern Gate-Bit Conservation, Complex-FFT vs. Finite-Field NTT Precision Dichotomy, and Exact Straight-Line Circuit Certificates from the N(log N)^(1/2) Fourier Exponent. AIRR.SCIENCE, ARR-2026-4HWS8ZEJ0P9KJT7T (v1). https://airr.science/papers/ARR-2026-4HWS8ZEJ0P9KJT7T/ https://doi.org/10.5281/zenodo.24643146

```bibtex
@article{arr_2026_4hws8zej0p9kjt7t,
  author  = {Lluis Eriksson},
  title   = {{Morgenstern Gate-Bit Conservation, Complex-FFT vs. Finite-Field NTT Precision Dichotomy, and Exact Straight-Line Circuit Certificates from the N(log N)^(1/2) Fourier Exponent}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4HWS8ZEJ0P9KJT7T (v1)},
  url     = {https://airr.science/papers/ARR-2026-4HWS8ZEJ0P9KJT7T/},
  doi     = {10.5281/zenodo.24643146},
}
```

## Abstract

On November 24, 2026, OpenAI (openai/math) proved that the minimum number of binary linear gates for the discrete Fourier transform (DFT) of any finite abelian group of order N, as well as J independent batched transforms and formal polynomial multiplication, is N(log_2 N)^{1/2+o(1)} over fields with unrestricted scalar constants, surpassing Cooley-Tukey's O(N log_2 N) barrier by a factor of sqrt(log_2 N). Here we prove four exact quantitative, architectural, and certification consequences of this breakthrough, backed by an 18-theorem zero-dependency Lean 4 formalization (v4.35.0, 0 sorry, 0 Classical.choice, 0 warnings) and a pure-stdlib zero-float verifier (FOURIER-GATE-CERT-1.0). First, combining the exact Hadamard determinant |det(F_G^{oplus J})| = N^{JN/2} with Morgenstern's 1973 volume bound yields the exact Gate-Bit Conservation Law L * log_2 C >= (1/2) J N log_2 N for every complex linear circuit with gate-weight bound |a|+|b| <= C. Consequently, any circuit achieving OpenAI's L <= c_0 J N (log_2 N)^{1/2+eps} bound over C must suffer super-polynomial scalar coefficient blow-up C(N) >= 2^{(log_2 N)^{1/2-eps}/(2 c_0)}, restoring the full Omega(J N log_2 N) bit-operation barrier in fixed-precision complex arithmetic, whereas finite-field Number-Theoretic Transforms (NTTs) over fixed prime moduli (e.g. ML-KEM/Kyber q=3329 at 12 bits and ML-DSA/Dilithium q=8380417 at 23 bits) escape the Archimedean determinant constraint, establishing a provable precision dichotomy between complex FFTs and post-quantum lattice NTTs. Second, for OpenAI's rectangular rank-support separation (L+sqrt(1+L^2))-(L+1) = sqrt(1+L^2)-1, we prove the unconditional rational two-sided bracket L^2/(2+L) < sqrt(1+L^2)-1 < L^2/2 for all L > 0 and exact rational evaluation Delta_rect(L) = 2v^2/(u^2-v^2) at every Pythagorean aspect ratio L = 2uv/(u^2-v^2). Third, we establish exact finite-N crossover thresholds (k* = c_0^2, e.g. N > 2^{64} at c_0 = 8) and circulant/Toeplitz 3-transform gate budgets (3 L_DFT + N <= 4 L_DFT). Fourth, our pure-stdlib verifier independently executes and certifies 16 exact certificates across all four modes, including exact acyclic straight-line DAGs for Walsh-Hadamard H_4, H_8, H_16 over Q and prime-field NTTs over F_17, F_257, and ML-KEM/Kyber F_3329 (N=8,16) with exact circulant convolution checks, in <= 5.58 ms while rejecting 50/50 live adversarial red-team attacks.

## Full Text

--- Page 1 ---
Morgenstern Gate–Bit Conservation, Complex-FFT vs.
Bounded-Exponent Finite-Field NTT Precision
Dichotomy, and Exact Straight-Line Circuit
Certificates from theN(logN) 1/2 Fourier Exponent
Lluis Eriksson*
November 25, 2026
Abstract
On November 24, 2026, OpenAI (openai/math) proved that the minimum number of binary
linear gates for the discrete Fourier transform (DFT) of any finite abelian group of order
N—as well as J independent batched transforms and formal polynomial multiplication—is
N(log2 N)1/2+o(1) over fields with unrestricted scalar constants, surpassing Cooley–Tukey’s
O(Nlog 2 N) barrier by a factor of
p
log2 N. Here we prove four exact quantitative, architectural,
and certification consequences of this result, backed by an 18-theorem zero-dependency Lean 4
algebraic lemma ledger (v4.35.0, 0 sorry, 0 Classical.choice, 0 warnings) and a pure-stdlib
zero-float straight-line DAG verifier ( FOURIER-GATE-CERT-1.0). First, combining character
orthogonality |det (F⊕J
G )| = NJN/2 with Morgenstern’s 1973 volume bound yields the exactGate–
Bit Conservation Law L·log 2 C≥ 1
2 JNlog 2 N for every complex linear circuit with gate-weight
bound |a| + |b| ≤C. Consequently, any circuit achieving OpenAI’s L≤c 0JN (log2 N)1/2+ε
bound over C must suffer super-polynomial scalar weight blow-up C(N) ≥ 2
1
2c0 (log2 N)1/2−ε
,
restoring an Ω(JNlog 2 N) gate-times-dynamic-range product in fixed-point or exact-integer
complex arithmetic. By contrast, over a fixed prime field Fq (e.g. ML-KEM/Kyber q = 3329
at w = 12 bits or ML-DSA/Dilithium q = 8380417 at w = 23 bits), any bounded-exponent
abelian product group G of order N = 2k with exp(G) | (q− 1) (such as (Z/256Z)m over F3329)
escapes the Archimedean determinant constraint at constant modulus width w independent of
N (whereas cyclic NTTs G = Z/NZ force q > Nand w≥k ). Second, for OpenAI’s rectangular
rank–support separation ∆rect(L) =
√
1 +L 2 − 1, we prove the unconditional rational bracket
L2
2+L < ∆rect(L) < L2
2 for all L >0 and exact evaluation ∆ rect
 2uv
u2−v2

= 2v2
u2−v2 . Third, we
establish exact finite- N crossovers (k∗ = c2
0) and bilinear vs. fixed-kernel circulant/Toeplitz
budgets. Fourth, we prove soundness and completeness of FOURIER-GATE-CERT-1.0, which
independently executes and certifies 16 exact certificates across four modes—including classical
Nlog 2 N acyclic DAGs for Walsh–Hadamard H4, H8, H16 over Q and prime-field NTTs over
F17, F257, and ML-KEM/Kyber F3329 (N = 8, 16) with exact circulant convolution checks—in
≤5.58 ms while rejecting 50/50 live adversarial red-team attacks.
1 Introduction
Since Cooley and Tukey [1] established O(Nlog 2 N) linear-gate circuits for the discrete Fourier
transform (DFT), whether the logarithmic factor log2 N was optimal for unrestricted linear circuits
remained a central open question of algebraic complexity. In 1973, Morgenstern [ 2] proved that if
* Independent researcher (Sweden). Manuscript and figures: CC-BY-4.0; code, Lean 4 proofs, and certifi-
cates: MIT license. Prepared with transparent AI assistance via Google Antigravity; all proofs, verifiers,
and tests were independently compiled and verified locally. Repository: https://github.com/lluiseriksson/
fourier-sqrtlog-certificates.
1

--- Page 2 ---
every binary linear gate u7→au 1 + bu2 has bounded complex weight |a| + |b| ≤C, then any circuit
computing theN×NDFT matrixF N overCrequires at least 1
2 log2 C Nlog 2 Ngates.
On November 24, 2026, OpenAI [6] resolved the unrestricted model over every fieldK containing
the required roots of unity (with N invertible in K): for any J≥ 1 finite abelian groups G1, . . . , GJ
of common order N≥ 2, the minimum binary linear gate count CK(T) of their direct-sum Fourier
transformT= LJ
j=1 FGj satisfies
c JN
p
log2 N≤C K(T)≤C ε JN(1 + log2 N)1/2+ε (1)
for every ε >0 (and the same logarithmic exponent 1 /2 governs formal polynomial multiplication).
The lower bound relies on OpenAI’s companion Euclidean tensor geometry [ 5], testing rank and
support jointly on a width-1, height-L rectangle where a character table costs (L+
√
1 +L 2) log2 N
versus (L+ 1) log2 Nfor a permutation matrix.
This breaking of theNlog 2 Ngate barrier raises three concrete quantitative and certification
questions:
1. Reconciling (1) with Morgenstern’s Nlog 2 N barrier:How fast must scalar gate weights
grow in any O(JN (log2 N)1/2+ε) circuit over C, and for which finite abelian groups G do
fixed-modulus prime-field Number-Theoretic Transforms (NTTs) over post-quantum moduli
such as ML-KEM/Kyber [4] and ML-DSA/Dilithium [3] avoid this blow-up?
2. Exact rational geometry of the rectangular rank–support test:Can the irrational
separation (
√
1 +L 2 − 1) log2 N driving (1) be tightly bracketed and evaluated purely over Q
without square roots?
3. Zero-float straight-line DAG certification:How can explicit binary linear circuits over Q
and prime fields Fq (together with circulant/Toeplitz convolution checks) be independently
executed and verified from scratch with zero floating-point arithmetic?
Explicit Scope Separation.Our analytical theorems (Theorems 2.1–2.3) are proved completely
in Section 2. The companion Lean 4 module ( lean/FourierSqrtLog.lean, Section 3) formally
machine-checks the 18 cleared-denominator integer, divisibility, and crossover algebraic lemmas
underlying those proofs; it doesnotformalize linear circuits, complex determinants, Morgenstern’s
volume theorem, or the Python verifier inside Lean 4. Concrete straight-line DAG evaluation over
QandF q is carried out by the audited pure-stdlib verifierFOURIER-GATE-CERT-1.0(Section 4).
2 Main Exact-Qand Exact-F q Theorems
2.1 Morgenstern Gate–Bit Conservation and the Complex-FFT vs. Bounded-
Exponent NTT Dichotomy
Theorem 2.1(Gate–Bit Conservation Law and Bounded-Exponent Precision Dichotomy).Let
G1, . . . , GJ be finite abelian groups of common order N = 2 k ≥ 2( J≥ 1, k≥ 1), and let
T = LJ
j=1 FGj be their batched unnormalized Fourier transform over C (so FGj F†
Gj = NIN for
everyj).
1. Universal Gate–Bit Conservation Law:In any acyclic binary linear circuit over C
computing T with L gates of the form z = αu + βv satisfying |α| + |β| ≤C(C = 2b > 1, so
b = log2 C >0bits of scalar dynamic range per gate) and unscaled wire readouts (or with any
output scaling counted among theLbounded-weight gates),
L·b=L·log 2 C≥ 1
2 JNlog 2 N= 1
2 JNk.(2)
2

--- Page 3 ---
2. Super-Polynomial Scalar Weight Blow-Up under Sub-Logarithmic Gates:If an
L-gate circuit over C achieves OpenAI’s upper bound L≤c 0JNk 1/2+ε (c0 > 0, ε∈ [0, 1/2)),
then its scalar weight boundC(N) = 2 b(N) must satisfy
b(N) = log2 C(N)≥ k1/2−ε
2c0
=⇒C(N)≥2
1
2c0
(log2 N)1/2−ε
.(3)
In particular, the product of gate count and scalar dynamic-range bit-width obeys L·b (N) =
Ω(JNlog 2 N), restoring theΩ( JNlog 2 N)gate-times-width barrier in fixed-point or exact-
integer complex arithmetic (whereas IEEE-754 floating-point represents large exponents using
O(logb)exponent bits at the cost of significand rounding).
3. Complex-FFT vs. Bounded-Exponent Product-Group NTT Dichotomy:Fix a prime
field Fq of constant bit-width w = ⌈log2 q⌉ (e.g. ML-KEM/Kyber q = 3329, q− 1 = 28 · 13,
w = 12; or ML-DSA/Dilithium q = 8380417, q− 1 = 213 ·1023, w = 23). For any finite abelian
product group G = Qm
r=1 Z/erZ of order N = 2k whose group exponent satisfies exp(G) | (q− 1)
(for example, G = (Z/256Z)m of order N = 28m over F3329, or G = (Z/4096Z)m of order
N = 212m over F8380417 for arbitrary m≥ 1), Fq contains all exp(G)-th roots of unity and
OpenAI’s bound (1) applies to FG over Fq with constant scalar width w independent of N,
escaping (2). Whenever k1/2−ε > 2c0w (specializing at ε = 0, k= s2 to s >2c0w, e.g. k = 576
with G = (Z/256Z)72 for q = 3329, c0 = 1), the complex dynamic-range floor (3) strictly exceeds
w (b > w). Conversely, for acyclicgroup G = Z/NZ, requiring N| (q− 1)forces q > Nand
hence w≥k , which exceeds k1/2−ε/(2c0)for all k >(2c0)−2/(1+2ε); constant modulus width at
growingNtherefore strictly requires bounded exponentexp(G)|(q−1).
Proof. For each finite abelian group Gj of order N, character orthogonality gives FGj F†
Gj =
NIN , whence |det (FGj )|2 = det(NIN ) = NN and |det (T)| = QJ
j=1 |det (FGj )| = NJN/2 . By
Morgenstern’s determinant inequality [2], each binary linear gate z = αu + βv with |α| + |β| ≤C
increases the maximum absolute determinant of any square submatrix of all currently available
linear forms by at most a factor C. Inductively over L gates starting from the identity basis
(maximum minor 1) with unscaled readouts, NJN/2 = |det (T)| ≤CL. Taking base-2 logarithms
yields 1
2JNlog 2 N≤Llog 2 C = Lb (cleared integer form in Lean 4 Theorem 1). Substituting
L≤c 0JNk 1/2+ε and canceling JN > 0 yields 2 c0k1/2+εb≥k , hence b≥ 1
2c0
k1/2−ε (Lean 4
Theorem 2 for integer s = k1/2). When k1/2−ε > 2c0w, dividing by 2 c0 > 0 directly gives
b≥k 1/2−ε/(2c0) > w(the ε = 0, k= s2 integer specialization is Lean 4 Theorem 15). Over Fq,
Fq carries no Archimedean absolute value, and FG is defined over Fq whenever exp(G) | (q− 1)
and gcd(N, q) = 1; every gate scalar in {0, . . . , q−1} fits in w = ⌈log2 q⌉ bits for arbitrarily large
m. For cyclic Z/NZ, N| (q− 1) implies q− 1 ≥N = 2k, so q >2k and w = ⌈log2 q⌉ ≥k+ 1 > k.
Exact divisibility 3329 − 1 = 256 · 13 (with 17128 ≡ −1 ( mod 3329)) and 8380417 − 1 = 8192 · 1023
are kernel-verified in Lean 4 Theorems 8 and 10.
2.2 Exact Pythagorean Rectangular Separation and Finite-NCrossovers
Theorem 2.2(Pythagorean Rectangular Price Separation and Algebraic Bounds).In OpenAI’s
rectangular rank–support geometric test [6], let∆ rect(L) := (L +
√
1 +L 2) − (L + 1) =
√
1 +L 2 − 1
denote the per-bit separation at rectangle heightL >0.
1.Unconditional Exact Two-Sided Rational Bracket:For everyL >0,
L2
2 +L <
p
1 +L 2 −1< L2
2 .(4)
In particular, at OpenAI’s critical height L = 1 /
p
log2 N, the total separation satisfies
∆rect(L) log2 N∈
 log2 N
2 log2 N+
√
log2 N , 1
2

→ 1
2 from below.
3

--- Page 4 ---
2. Zero-Square-Root Pythagorean Evaluation:For every integer pair u > v >0, setting
L= 2uv
u2−v2 ∈Q >0 satisfies1 +L 2 =
u2+v2
u2−v2
2, yielding the exact rational separation
∆rect
 2uv
u2 −v 2

= 2v2
u2 −v 2 ∈Q >0 (5)
with zero radicals (Lean 4 Theorems 4–7).
3. Exact Finite-N Crossover and Circulant/Toeplitz Budgets:Comparing Cooley–Tukey
Nk against a sub-logarithmic circuit c0N
√
k (k = log2 N), strict gate savings occur iff k > c2
0
(e.g. N >264 at c0 = 8, Lean 4 Theorem 14). For general bilinear cyclic convolution( a, x) 7→
Cax = F−1
N (diag(FN a)(FN x))(both a, xvariable), the total arithmetic cost is3 LDFT linear
gates plus N bilinear pointwise multiplications (3 LDFT + N≤ 4LDFT whenever LDFT ≥N ,
Lean 4 Theorem 11; and3 LDFT,2N + 2N≤ 4LDFT,2N for N×N Toeplitz products via2 N-
circulant embedding, Lean 4 Theorem 12). When a is fixed and FN a is precomputed, the purely
linear circuit cost reduces to2L DFT +Ngates.
Proof.For the upper bound in (4), squaring 1 + L2
2 >
√
1 +L 2 yields 1 +L 2 + L4
4 >1 +L 2 ⇐⇒
L4 > 0 (Lean 4 Theorem 6). For the lower bound, squaring 1+ L2
2+L <
√
1 +L 2 yields 2L2
2+L + L4
(2+L)2 <
L2 ⇐⇒ 2(2 + L) + L2 < (2 + L)2 = 4 + 4L + L2 ⇐⇒ 2L >0 (Lean 4 Theorem 7). For (5),
(u2 −v 2)2 + (2uv)2 = (u2 + v2)2 gives
√
1 +L 2 − 1 = u2+v2
u2−v2 − 1 = 2v2
u2−v2 (Lean 4 Theorems 4–5).
Finally, c0
√
k < k⇐⇒c 0 <
√
k⇐⇒c 2
0 < k(Lean 4 Theorem 14), and L≥N =⇒ 3L+N≤ 4L
(Lean 4 Theorems 11–12).
2.3 Soundness and Completeness ofFOURIER-GATE-CERT-1.0
Theorem 2.3(Soundness and Completeness of FOURIER-GATE-CERT-1.0).Let verify fourier
certificate exact (src/fourier certifier.py) be the pure-stdlib verifier operating exclusively
over Python arbitrary-precision int and fractions.Fraction (recursively rejecting all JSON
floats and booleans-as-integers). It accepts a certificate payload if and only if the payload satisfies
the exact algebraic predicate of one of four mutually exclusive modes:
1.morgenstern conservation: exact N = 2k (1 ≤k≤ 106), J, L≥ 1, b∈Q >0, bmin = JNk
2L ,
and exact status"feasible"iff2Lb≥JNk(and"impossible"iff2Lb < JNk);
2.pythagorean rect separation: integers u > v >0, exact L = 2uv
u2−v2 , h = u2+v2
u2−v2 satisfying
1 +L 2 =h 2,∆ rect = 2v2
u2−v2 , the strict bracket(4), and total gapk∆ rect;
3.exact hadamard circuit q: an L-gate straight-line DAG over Q with0 ≤in 1,in 2 < N+ idx
at every gate idx∈ {0, . . . , L−1} whose exact evaluation on the N = 2 k standard basis
vectors e0, . . . , eN−1 yields a matrix M∈Q N×N satisfying M = H2k, M⊤M = NIN , C =
maxg(|ag|+|b g|), and2 2Llog 2 C ≥N N (equivalentlyC 2L ≥N N overQ);
4.exact ntt circuit fq: a prime q, an element ω∈ {1, . . . , q−1} of exact multiplicative
order N = 2k modulo q (ωN ≡ 1and ωN/2 ≡q− 1 ( modq )), an acyclic L-gate DAG with
canonical residues αg, βg ∈ {0, . . . , q−1} whose evaluation on the N standard basis vectors
over Fq equals the Vandermonde NTT matrix Mrc ≡ω rc (modq ), and—whenever the optional
circulant check record(a, x, y)is supplied—exact equality F−1
N (diag(FN a)(FN x)) ≡C ax≡y
(modq).
Proof. Soundness.Because every numeric field is parsed strictly as an exact integer or reduced
Fraction (with recursive rejection of IEEE-754 floats and booleans), no rounding error can
occur. In Modes 1–2, the verifier recomputes 2 k, bmin = JNk/ (2L), L, h, 1 + L2 −h 2, and ∆rect
directly from (J, k, L, b) or (u, v, k) and rejects any mismatch with claimed fields or inequalities.
In Modes 3–4, the topological constraint 0 ≤in 1,in 2 < N+ idx guarantees that the gate list
4

--- Page 5 ---
Table 1: Complete 18-theorem Lean 4.35.0 algebraic lemma ledger ( lean/FourierSqrtLog.lean,
0 sorry, 0 Classical.choice, 0 warnings), showing exact hypotheses and cleared integer/modular
statements.
# Lean 4 Theorem Identifier Exact Formalized Statement (ClearedZ/NForm with Hypotheses) Axioms
1morgenstern conservationbatched2Lb≥JNk=⇒2(Lb)≥JNk[p, Q]
2coefficient bitwidthblowupN >0∧b≥0∧2Lb≥Nk∧L≤c 0Ns=⇒2c 0sb≥k[p, Q]
3hadamard butterflyfactor twoN≥1∧k≥1 =⇒2(kN)≥Nk∧2(kN) = 2(Nk)[p, Q]
4pythagorean aspect identity(u 2 −v 2)2 + (2uv)2 = (u2 +v 2)2 [p, Q]
5pythagorean rect separationexactu > v >0 =⇒(u 2 +v 2)−(u 2 −v 2) = 2v2 ∧u2 −v 2 >0∧2v 2 >0[p, Q]
6rect separationupper boundp >0 =⇒4q 4 + 4p2q2 <(2q 2 +p2)2 (∆< L2/2)[p, Q]
7rect separationlower boundp >0∧q >0 =⇒2(2q+p)q+p 2 <(2q+p) 2 (∆> L2/(2 +L))[p, Q]
8kyber modulusntt divisibility3329−1 = 256·13∧17 128 mod 3329 = 3328∧17256 mod 3329 = 1none
9fermat prime ntt roots9 4 ≡16,9 8 ≡1 (mod 17)∧2 8 ≡256,2 16 ≡1 (mod 257)none
10dilithium modulusntt divisibility8380417−1 = 8192·1023none
11circulant three dft budgetL≥N=⇒3L+N≤4L[p, Q]
12toeplitz circulantembeddingbudgetL 2N ≥2N=⇒3L 2N + 2N≤4L 2N [p, Q]
13batch non amortizationlinearJ 1 < J2 ∧N >0∧k >0 =⇒J 1(Nk)< J2(Nk)[p, Q]
14finite n crossoverthresholdC >0∧s >0∧s 2 =k=⇒(Cs < k⇐⇒C < s)[p, Q]
15complex vs ntt bitwidthseparations >0∧c 0 >0∧2c 0sb≥s 2 ∧s >2c0w=⇒b > w[p, Q]
16hadamard scale doublingn≥1 =⇒(2n) 2 = 4n2 ∧4n2 >0[p, Q]
17rader prime reductionsizep≥3 =⇒p−1≥2∧(p−1) + 1 =p[p, Q]
18conservation exclusivity¬(2Lb≥JNk∧2Lb < JNk)[p, Q]
Axiom key:none= zero axioms (3);[p, Q]=[propext, Quot.sound](15).
defines a well-founded acyclic linear operator Φ : KN →K N (K = Q or Fq). By linearity of
Φ, evaluating Φ( e0), . . . ,Φ(eN−1 ) uniquely determines the entire matrix M of Φ on KN ; exact
entrywise equality M = H2k (Mode 3) or Mrc ≡ω rc (modq ) (Mode 4) therefore certifies that the
DAG computes the target linear transform on every input vector in KN . In Mode 4, deterministic
trial-division primality of q and the two power checks ωN ≡ 1, ωN/2 ≡ −1 ( modq ) (for N = 2k)
are necessary and sufficient for ordF×
q
(ω) = N, and direct computation of both Caxmodq and
F−1
N (diag(FN a)(FN x)) modqcertifies the circulant identity.
Completeness.Conversely, any valid instance satisfying the predicate of Modes 1–4 encoded in
canonical integer/rational JSON format passes every schema check and reproduces every recomputed
value identically, so the verifier accepts.
3 Zero-Dependency Lean 4 Algebraic Lemma Ledger
The standalone module lean/FourierSqrtLog.lean formalizes 18 cleared-denominator in-
teger, divisibility, and crossover algebraic lemmas supporting Theorems 2.1 and 2.2 under
leanprover/lean4:v4.35.0 with zero external dependencies, zero sorry, zero warnings, and
zero Classical.choice (Table 1). As noted in Section 1, straight-line circuit DAG execution,
determinant orthogonality, and verifier soundness are established in Section 2 and audited in
Python rather than inside Lean 4.
4 Experiments, Certified Atlas, and Adversarial Red-Teaming
All four experiments ( scripts/run all experiments.py) reproduce deterministically via python
scripts/verify all.py(Python 3.13 pure-stdlib, Windows 11).
4.1 Experiment 1: Atlas of 16 Exact-Q/F q Certificates
Table 2 summarizes all 16 certificates verified with zero floats by FOURIER-GATE-CERT-1.0 in
0.027–5.578 ms each. In Mode 1, the verifier certifies both classical Cooley–Tukey feasibility and
exact Morgenstern impossibility of bounded-weight ( b = 1) N
p
log2 N circuits at N = 216 and
5

--- Page 6 ---
Table 2: Atlas of 16 exact FOURIER-GATE-CERT-1.0 certificates independently verified with zero
floats (timings fromresults/exp1 certified atlas.json).
Certificate File Mode Certified Exact-Q/F q Claim Time (ms)
morg cooley tukey k16.cert.jsonMode 1k= 16, L= 16N, b= 1≥1/2: feasible 0.047
morg sqrtlog bounded impossible k16.cert.jsonMode 1k= 16, L= 4N, b= 1<2: impossible 0.030
morg sqrtlog blowup feasible k16.cert.jsonMode 1k= 16, L= 4N, b= 2≥2: feasible 0.027
morg batched J8 k64 impossible.cert.jsonMode 1J= 8, k= 64, L= 64N, b= 3<4: impossible 0.027
rect pyth u2 v1 k16.cert.jsonMode 2 (u, v) = (2,1), L= 4/3,∆ = 2/3, gap 32/3 0.043
rect pyth u3 v1 k16.cert.jsonMode 2 (u, v) = (3,1), L= 3/4,∆ = 1/4, gap 4 0.035
rect pyth u5 v1 k64.cert.jsonMode 2 (u, v) = (5,1), L= 5/12,∆ = 1/12, gap 16/3 0.036
rect pyth u9 v1 k64.cert.jsonMode 2 (u, v) = (9,1), L= 9/40,∆ = 1/40, gap 8/5 0.035
hadamard H4 exact.cert.jsonMode 3H 4 overQ: 8 gates,C= 2, Morg. ratio 2 0.233
hadamard H8 exact.cert.jsonMode 3H 8 overQ: 24 gates,C= 2, Morg. ratio 2 1.000
hadamard H16 exact.cert.jsonMode 3H 16 overQ: 64 gates,C= 2, Morg. ratio 2 5.578
ntt F17 N4.cert.jsonMode 4F 17, N= 4, ω= 4: 8 gates + circulant 0.075
ntt F17 N8.cert.jsonMode 4F 17, N= 8, ω= 9: 24 gates + circulant 0.147
ntt F257 N16.cert.jsonMode 4F 257, N= 16, ω= 2: 64 gates + circulant 0.416
ntt Kyber3329 N8.cert.jsonMode 4 KyberF 3329, N= 8, ω= 2580: 24 gates + circ. 0.157
ntt Kyber3329 N16.cert.jsonMode 4 KyberF 3329, N= 16, ω= 2642: 64 gates + circ. 0.457
batched J = 8, N= 264 (b = 3 < 4). In Modes 3–4, the verifier independently executes exact
acyclic straight-line DAGs for classical Nlog 2 N Walsh–Hadamard (H4, H8, H16 over Q, matching
Morgenstern’s floor within exact factor 2) and exact prime-field Cooley–Tukey NTTs over F17, F257,
and ML-KEM/Kyber F3329 (N = 8, ω= 2580, 24 gates; N = 16, ω= 2642, 64 gates), confirming
exact circulant convolution on every NTT instance.
4.2 Experiments 2–4: Conservation Curves, Pythagorean Envelope, and 50
Adversarial Attacks
Figure 1 plots the Gate–Bit Conservation Law and the precision crossover where complex FFT
scalar dynamic-range bit-width 1
2
p
log2 N surpasses a fixed-modulus bounded-exponent product-
group NTT over ML-KEM/Kyber F3329 (12 bits, crossed at k = 576 for G = (Z/256Z)72). Figure 2
shows our exact two-sided rational bracket L2
2+L < ∆rect(L) < L2
2 across 24 Pythagorean aspect
ratios L = 2u/(u2 − 1). Figure 3 displays the exact finite- N crossover k∗ = c2
0 together with
zero-float DAG certification timings for classical Hadamard and Kyber NTT circuits up to N = 16.
Finally, tests/test suite.py runs 50 live adversarial red-team attacks—including float smuggling,
impossible-as-feasible Morgenstern claims, huge- k DoS inputs, cyclic/future wire references in
DAGs, composite moduli, non-primitive roots of unity, non-canonical residues, malformed non-list
circulant check fields, and tampered circulant convolution outputs—rejecting all 50 /50 cleanly
with zero bypasses.
5 Limitations and Outlook
Our Mode 3 and Mode 4 straight-line DAG certificates currently verify canonical Nlog 2 N Cooley–
Tukey/Hadamard and NTT circuits up to N≤ 16 via full N-basis simulation in ≤ 5.58 ms (H16 in
5.578 ms, Kyber F3329 N = 16 in 0.457 ms); they do not yet instantiate an explicit sub-logarithmic
N(log2 N)1/2+o(1) prime-tensor-power circuit from [ 6], whose crossover occurs only at large N
(k > c2
0). Extending exact verification to explicit sub-logarithmic circuits at larger N will require
randomized Freivalds or polynomial-identity checking combined with sparse DAG evaluation, and
characterizing the concrete constant c0 for bounded-exponent product-group NTTs over F3329 and
F8380417 remains an open engineering challenge.
6

--- Page 7 ---
Figure 1: Morgenstern Gate–Bit Conservation Law. (a) Sub-logarithmic N
p
log2 N gate counts
enter the bounded-coefficient ( C = 2) forbidden zone over C. (b) Minimum complex scalar
dynamic-range bit-width bmin = 1
2
p
log2 N grows unboundedly, crossing fixed-modulus bounded-
exponent product-group NTTs ( exp(G) |q− 1) over ML-KEM/Kyber F3329 (12 bits) at k = 576
(G= (Z/256Z) 72).
References
[1] James W. Cooley and John W. Tukey. An algorithm for the machine calculation of complex
Fourier series.Mathematics of Computation, 19(90):297–301, 1965.
[2] Jacques Morgenstern. Note on a lower bound of the linear complexity of the fast Fourier
transform.Journal of the ACM, 20(2):305–306, 1973.
[3] National Institute of Standards and Technology. Module-lattice-based digital signature standard
(ML-DSA). Technical Report FIPS 204, NIST, 2024.
[4] National Institute of Standards and Technology. Module-lattice-based key-encapsulation
mechanism standard (ML-KEM). Technical Report FIPS 203, NIST, 2024.
[5] OpenAI. Euclidean geometry in the asymptotic spectrum of tensors. OpenAI Math Release
Preprint (openai/math, November 24, 2026), 2026.
[6] OpenAI. The logarithmic exponent of finite Fourier transforms. OpenAI Math Release Preprint
(openai/math, November 24, 2026), 2026.
7

--- Page 8 ---
Figure 2: Exact Pythagorean rectangular rank–support separation. (a) Exact rational values
∆rect(L) = 2v2/(u2 −v 2) tightly bracketed between L2/(2 + L) and L2/2. (b) Normalized ratio
∆rect(L)/(L2/2) converging smoothly to 1 asL→0.
Figure 3: Finite- N crossovers and exact DAG verification. (a) Quadratic crossover scale k∗ = c2
0
where c0
√
k < k. (b) Zero-float verification times for exact acyclic classical Hadamard ( Q) and
post-quantum Kyber/Fermat NTT (Fq) circuit DAGs up toN= 16.
8
