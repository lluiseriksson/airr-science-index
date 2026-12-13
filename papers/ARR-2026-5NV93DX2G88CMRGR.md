# Exact Finite-N Borodin-Okounkov Discrete Bessel Enclosures, Winding-Sector SU(N)-U(N) Splitting, and Constructive Non-Asymptotic Bounds for the Gross-Witten-Wadia Third-Order Phase Transition in 2D Lattice Yang-Mills Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5NV93DX2G88CMRGR/](https://airr.science/papers/ARR-2026-5NV93DX2G88CMRGR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5NV93DX2G88CMRGR/ARR-2026-5NV93DX2G88CMRGR-v1.pdf](https://airr.science/papers/ARR-2026-5NV93DX2G88CMRGR/ARR-2026-5NV93DX2G88CMRGR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5NV93DX2G88CMRGR` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills theory, Gross-Witten-Wadia transition, Borodin-Okounkov identity, Toeplitz determinants, discrete Bessel kernel, winding sectors, string tension, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.70/10 (4★, n=5 models)
- **DataCite DOI:** [10.5281/zenodo.24646265](https://doi.org/10.5281/zenodo.24646265) · **ARK:** [ark:/77985/a1arr20265nv93dx2g88cmrgr.v1](https://n2t.net/ark:/77985/a1arr20265nv93dx2g88cmrgr.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Finite-N Borodin-Okounkov Discrete Bessel Enclosures, Winding-Sector SU(N)-U(N) Splitting, and Constructive Non-Asymptotic Bounds for the Gross-Witten-Wadia Third-Order Phase Transition in 2D Lattice Yang-Mills Theory. AIRR.SCIENCE, ARR-2026-5NV93DX2G88CMRGR (v1). https://airr.science/papers/ARR-2026-5NV93DX2G88CMRGR/ https://doi.org/10.5281/zenodo.24646265

```bibtex
@article{arr_2026_5nv93dx2g88cmrgr,
  author  = {Lluis Eriksson},
  title   = {{Exact Finite-N Borodin-Okounkov Discrete Bessel Enclosures, Winding-Sector SU(N)-U(N) Splitting, and Constructive Non-Asymptotic Bounds for the Gross-Witten-Wadia Third-Order Phase Transition in 2D Lattice Yang-Mills Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5NV93DX2G88CMRGR (v1)},
  url     = {https://airr.science/papers/ARR-2026-5NV93DX2G88CMRGR/},
  doi     = {10.5281/zenodo.24646265},
}
```

## Abstract

We establish explicit, non-asymptotic, finite-N constructive enclosures for the free-energy density f_N^G(lambda) and exact string tension sigma_N^G(lambda) of 2D U(N) and SU(N) Wilson lattice Yang-Mills theory on Z^2 across both phases of the Gross-Witten-Wadia (GWW) third-order transition at lambda_c = 2 (s = beta/N = 2N/lambda). First, in comb axial gauge on any box Lambda subset Z^2, sigma_N^G(lambda) = -ln u_N^G(2N/lambda), and the shifted Bessel Toeplitz determinant Z_{U(N)}^{(q)}(s) = det_{1<=j,k<=N} I_{j-k+q}(s) satisfies the exact two-term telescoping derivative identity d/ds Z_{U(N)}^{(q)} = (1/2)(det M_top^{(q)} + det M_bot^{(q)}). At q = 0, the Borodin-Okounkov identity Z_{U(N)}(s) = e^{s^2/4} det_{ell^2({N,...})}(I - H_N(s)) with 0 <= H_N(s) <= I and exact trace T_N(s) = sum_{k>=N+1} (k-N) J_k(s)^2 yields T_N(s)/N^2 <= lambda^{-2} - f_N^{U(N)}(lambda) <= -N^{-2} ln(1 - T_N(s)) whenever T_N(s) < 1. Second, a five-line Riccati barrier proof via z u' = k^2 - z^2 - u^2 proves 0 < J_k(kx) < exp(-k Phi(x)) for all k >= 1 and x in (0, 1), establishing exponential finite-N convergence O(N^{-2} exp(-2N Phi(2/lambda))) for every lambda > 2. Third, Fourier projection and Schur orthogonality on U(N) prove strict positivity of every winding sector Z_{U(N)}^{(q)}(s) > 0, giving f_N^{SU(N)}(lambda) > f_N^{U(N)}(lambda) unconditionally and certified Hadamard tail enclosures on SU(N)-U(N) free-energy and string-tension splitting. Fourth, Mehta's GUE integral gives an all-N weak-coupling upper bound, while 120-digit zero-quadrature interval arithmetic and a standalone zero-import Lean 4.36.0 kernel verify all algebraic lemmas (including Delta f'''(2) = -1/8) and 26 finite-N certificates across N in {2,3,4,6,8} and lambda in [1.0, 4.0].

## Full Text

AIRR.SCIENCE · ARR-2026-5NV93DX2G88CMRGR v1 [Mathematical Physics] 29 Nov 2026
EXACT FINITE-N BORODIN–OKOUNKOV DISCRETE BESSEL
ENCLOSURES, WINDING-SECTOR SU(N)–U(N) SPLITTING, AND
CONSTRUCTIVE NON-ASYMPTOTIC BOUNDS FOR THE
GROSS–WITTEN–WADIA THIRD-ORDER PHASE TRANSITION IN 2D
LATTICE YANG–MILLS THEORY
LLUIS ERIKSSON
Abstract. We establish explicit, non-asymptotic, finite-N constructive enclosures for the free-
energy density f G
N (λ) and exact string tension σG
N(λ) of 2D U(N) and SU(N) Wilson lattice Yang–
Mills theory on Z2 across both phases of the Gross–Witten–Wadia (GWW) third-order transition
at λc = 2 (s = β/N = 2N/λ):
(1) Axial-gauge reduction, telescoping Jacobi derivative, and Borodin–Okounkov identity: In comb
axial gauge on any box Λ ⊂Z2, σG
N(λ) = −ln uG
N(2N/λ), and Z(q)
U(N)(s) = det1≤j,k≤N Ij−k+q(s)
satisfies the exact two-term identity
d
dsZ(q)
U(N) =
1
2(det M (q)
top + det M (q)
bot) (all interior row
derivatives vanishing identically).
At q = 0, the Borodin–Okounkov identity ZU(N)(s) =
es2/4 detℓ2({N,... })(I −HN(s)) with 0 ≤HN(s) ≤I and exact trace TN(s) = ∑∞
k=N+1(k −
N)Jk(s)2 yields TN(s)/N 2 ≤λ−2 −f U(N)
N
(λ) ≤−N −2 ln(1 −TN(s)) whenever TN(s) < 1.
(2) Five-line Riccati barrier proof of the Gross–Matytsin instanton tail:
Comparing u(z) =
zJ′
k(z)/Jk(z) against b(z) =
√
k2 −z2 via zu′ = k2 −z2 −u2 proves 0 < Jk(kx) < e−kΦ(x)
for all k ≥1 and x ∈(0, 1), where Φ(x) = ln((1 +
√
1 −x2)/x) −
√
1 −x2 > 0, establishing
λ−2 −f U(N)
N
(λ) = O(N −2e−2NΦ(2/λ)) for every λ > 2.
(3) Exact winding-sector SU(N)–U(N) splitting and strict positivity: Fourier projection gives
ZSU(N)(s) = ∑
q∈Z Z(q)
U(N)(s). By Schur orthogonality on U(N), every sector Z(q)
U(N)(s) > 0,
proving f SU(N)
N
(λ) > f U(N)
N
(λ) for all N ≥2, λ > 0. Combining Im(s) ≤
(s/2)m
m!
I0(s) with
Hadamard’s inequality yields certified enclosures on ∆f SU/U
N
and σU(N)
N
−σSU(N)
N
.
(4) All-N Mehta–Selberg bound and 26 verified certificates: Using cos θ ≤1 −
2
π2 θ2 and Mehta’s
GUE integral gives a closed-form all-N weak-coupling upper bound, while 120-digit zero-
quadrature interval arithmetic and a standalone zero-import, zero-sorry Lean 4.36.0 kernel
(without Classical.choice) verify all algebraic lemmas (including ∆f ′′′
∞(2) = −1/8) and 26
certificates across N ∈{2, 3, 4, 6, 8} and λ ∈[1.0, 4.0].
1. Introduction and Honest Scope
In two spacetime dimensions, pure U(N) Wilson lattice Yang–Mills theory on Z2 is exactly
solvable at every finite rank N and undergoes the celebrated Gross–Witten–Wadia (GWW) third-
order phase transition in the large-N ’t Hooft limit β = 2N2/λ (s := β/N = 2N/λ) at λc =
2 [10, 14, 13]:
f∞(λ) := lim
N→∞
1
N2 ln ZU(N)
2N
λ

=







1
λ2 ,
λ ≥2,
2
λ −3
4 + 1
2 ln
λ
2

,
0 < λ ≤2,
(1)
Date: November 29, 2026.
Independent Researcher, Östersund, Sweden | editor@airr.science | CC-BY-4.0 / MIT | ARR-2026-5NV93DX2G88CMRGR


2
LLUIS ERIKSSON
with exact C2-continuity across λ = 2 (f∞(2) =
1
4, f′
∞(2) = −1
4, f′′
∞(2) =
3
8) and a non-zero
third-derivative jump ∆f′′′
∞(2) = f′′′
strong(2+) −f′′′
weak(2−) = −3
4 −(−5
8) = −1
8.
While the as-
ymptotic large-N saddle-point analysis [10, 14], instanton corrections [9], and Toeplitz Fredholm-
determinant identities [1, 11] are classic pillars of mathematical physics, explicit non-asymptotic,
finite-N, machine-certified two-sided enclosures tracking simultaneously (i) the exact Borodin–
Okounkov instanton gap λ−2 −fU(N)
N
(λ), (ii) the exact finite-N winding-sector splitting between
SU(N) and U(N) free energies and string tensions, and (iii) exact finite-N Toeplitz convergence
across the weak-coupling and critical regimes 0 < λ ≤2—with zero black-box special functions and
zero numerical quadrature—provide a sharp constructive benchmark for large-N gauge theory.
The present paper—the seventh installment of our constructive lattice Yang–Mills series follow-
ing [7, 6, 5, 4, 2, 3]—supplies a self-contained, dual-verified treatment of all three aspects.
Honest Scope and Explicit Disclaimers. To state the exact mathematical boundary of our
results clearly:
• Two-dimensional lattice gauge theory (d = 2, fixed a = 1): All theorems govern 2D U(N)
and SU(N) Wilson lattice Yang–Mills theory on free-boundary boxes Λ ⊂Z2 (where axial
gauge decouples plaquettes exactly). This paper does not treat d ≥3 plaquette-coupled
Yang–Mills theory, does not construct the 4D continuum limit a →0, and makes no claim
toward the Clay Millennium Yang–Mills Existence and Mass Gap problem.
• Separation of analytical and mechanized proofs: Comb axial-gauge reduction, Weyl–Andréief
determinant formulas, the Borodin–Okounkov identity, the five-line Riccati barrier proof,
Schur-orthogonality positivity of winding sectors, Hadamard tail bounds, and the Mehta–
Selberg weak-coupling bound are proved analytically in Sections 2–5.
The standalone
Lean 4.36.0 kernel (src/lean/GWWPhaseCerts.lean) mechanically verifies all five alge-
braic lemmas (including gww_third_order_jump and bessel_factorial_dominance) and
exact integer cross-consistency of all 26 finite-N certificates in Tables 1–3 (zero imports,
zero sorry, zero Classical.choice, zero axioms on all certificates), backed by 120-digit
mpmath.iv interval arithmetic (src/python/certify_gww.py) using solely certified power
series with explicit remainders.
2. Axial-Gauge Reduction, Telescoping Jacobi Derivative, and Borodin–Okounkov
Identity
Let G ∈{U(N), SU(N)} (N ≥2) with normalized Haar measure dU, and let Λ = ([0, L0] ×
[0, L1]) ∩Z2 be a finite 2D box with free boundary conditions, link set E(Λ), and plaquette set
P(Λ). Assign the single-plaquette Wilson Boltzmann weight ws(U) := exp(s Re Tr U) with s :=
β/N = 2N/λ > 0, single-plaquette partition function ZG(s) :=
R
G ws(U) dU, free-energy density
fG
N(λ) := N−2 ln ZG(2N/λ), and normalized mean plaquette uG
N(s) := N−1Z′
G(s)/ZG(s). For every
q ∈Z, define the q-th winding-sector integral
Z(q)
U(N)(s) :=
Z
U(N)
(det U)q exp(s Re Tr U) dU.
(2)
Theorem 2.1 (Axial-Gauge String Tension and Borodin–Okounkov Bounds). Let N ≥2, s =
2N/λ > 0, and q ∈Z.
(1) (Exact 2D axial-gauge factorization and string tension) On every free-boundary box Λ =
([0, L0] × [0, L1]) ∩Z2 with L0 ≥R ≥1 and L1 ≥T ≥1 containing the rectangular R × T
Wilson loop γR,T , the partition function factors as ZG
Λ (s) = ZG(s)|P(Λ)|, the fundamental
Wilson loop obeys N−1⟨Re Tr W(γR,T )⟩Λ,G,s = (uG
N(s))RT , and the exact 2D fundamental
string tension is σG
N(λ) = −ln uG
N(2N/λ) > 0.


FINITE-N GROSS–WITTEN–WADIA ENCLOSURES AND SU(N)–U(N) SPLITTING
3
(2) (Weyl–Andréief determinant and telescoping Jacobi derivative) Let M(q)(s) be the N × N
matrix with entries M(q)
j,k (s) := Ij−k+q(s) (1 ≤j, k ≤N), where Im(s) = P∞
r=0
(s/2)|m|+2r
r!(|m|+r)! is
the modified Bessel function. Then
Z(q)
U(N)(s) = det M(q)(s),
d
dsZ(q)
U(N)(s) = 1
2 det M(q)
top(s) + 1
2 det M(q)
bot(s),
(3)
where M(q)
top(s) replaces row 1 of M(q)(s) with (Iq−k(s))N
k=1 and M(q)
bot(s) replaces row N with
(IN+1−k+q(s))N
k=1.
(3) (Exact finite-N Borodin–Okounkov discrete Bessel bounds) For q = 0,
ZU(N)(s) = es2/4
det
ℓ2({N,N+1,... })
I −HN(s)

,
HN(s)m,n :=
∞
X
r=1
Jm+r(s) Jn+r(s)
(m, n ≥N),
(4)
where 0 ≤HN(s) ≤I is trace-class with exact trace
TN(s) := Tr HN(s) =
∞
X
k=N+1
(k −N) Jk(s)2 > 0.
(5)
Consequently, whenever TN(s) < 1 (with s = 2N/λ),
TN(s)
N2
≤
1
λ2 −fU(N)
N
(λ) ≤
1
N2 ln

1
1 −TN(s)

.
(6)
Proof. (1) Fixing a comb spanning tree T ⊂E(Λ) (all horizontal links plus the left vertical col-
umn) sets Ue = I on T by Haar invariance, turning the |P(Λ)| plaquette holonomies into mutually
independent Haar variables in G (each weighted by ws(Up)/ZG(s)), whence ZG
Λ (s) = ZG(s)|P(Λ)|.
In this gauge, W(γR,T ) is an ordered product of RT mutually independent plaquette variables
˜Up1, . . . , ˜UpRT , each conjugated by an independent product of links and thus having identical
conjugation-invariant law ws(U) dU/ZG(s).
By Schur’s lemma on the irreducible fundamental
representation of G, E[ ˜Up] = cpIN; taking traces and using E[Im Tr U] = 0 (under U 7→U −1)
gives cp = N−1E[Re Tr U] = uG
N(s).
Independence gives E[W(γR,T )] = (uG
N(s))RT IN, whence
N−1⟨Re Tr W(γR,T )⟩= (uG
N(s))RT and σG
N(λ) = −ln uG
N(2N/λ). Strict positivity 0 < uG
N(s) < 1
follows from ZG(s) =
R
G es Re Tr U dU being strictly convex with Z′
G(0) = 0 and | Re Tr U| ≤N
(with strict inequality on a set of full Haar measure).
(2) By Weyl’s integration formula on U(N) and the Andréief identity [12],
Z(q)
U(N)(s) = 1
N!
Z
[0,2π]N


det
1≤j,k≤N(ei(j−1)θk)


2 N
Y
k=1
eiqθk+s cos θk dθk
2π
=
det
1≤j,k≤N
Z 2π
0
ei(j−k+q)θes cos θ dθ
2π

= det M(q)(s).
By Jacobi’s multilinearity rule, d
ds det M(q)(s) = PN
j=1 det M(q,j)(s), where M(q,j) differentiates row
j. Using the Bessel identity I′
m(s) = 1
2(Im−1(s) + Im+1(s)), for every interior row 2 ≤j ≤N −1
the j-th row of M(q,j) equals 1
2 times the sum of rows j −1 and j + 1 of M(q), so det M(q,j)(s) = 0
identically! At row j = 1 the I2−k+q term is row 2 and cancels, leaving 1
2 det M(q)
top(s); at row j = N
the IN−1−k+q term is row N −1 and cancels, leaving 1
2 det M(q)
bot(s). This proves (3).
(3) Write ϕ(z) := e
s
2 (z+z−1) = ϕ+(z)ϕ−(z) on T = {|z| = 1}, with Wiener–Hopf factors ϕ+(z) =
esz/2 and ϕ−(z) = esz−1/2, Szegő constant E(ϕ) = exp(P∞
k=1 k(ln ϕ)k(ln ϕ)−k) = es2/4, and unimod-
ular ratio b(z) := ϕ−(z)/ϕ+(z) = e
s
2 (z−1−z) = P
k∈Z Jk(s)z−k. Then bk := [zk]b(z) = (−1)kJk(s)


4
LLUIS ERIKSSON
and ˜c(z) := ϕ+(z)/ϕ−(z) = b(z−1) obeys ˜c−m = bm. By the Borodin–Okounkov identity [1, 11],
ZU(N)(s) = es2/4
det
ℓ2({N,N+1,... })
I −QNKQN

,
Km,n =
∞
X
r=1
bm+r ˜c−(n+r) = (−1)m−n
∞
X
r=1
Jm+r(s) Jn+r(s).
Conjugating by the diagonal unitary matrix Dm,m = (−1)m removes (−1)m−n and yields (4), with
HN(s) = QNDH(b)H(b)∗DQN ≥0. Because |b(eiθ)| = |e−is sin θ| = 1 everywhere on T, the Hankel
operator H(b) obeys ∥H(b)∥≤∥b∥L∞(T) = 1, whence 0 ≤HN(s) ≤I.
Since ZU(N)(s) > 0,
det(I −HN(s)) > 0, so every eigenvalue µj of HN(s) lies in [0, 1).
Summing diagonal entries
HN(s)m,m = P∞
r=1 Jm+r(s)2 over m ≥N and grouping by k = m + r ≥N + 1 (multiplicity
k −N, checked in bo_trace_multiplicity_sum) yields (5). Finally, the elementary inequalities
1−P
j µj ≤Q
j(1−µj) ≤exp(−P
j µj) on [0, 1) give 1−TN(s) ≤e−s2/4ZU(N)(s) ≤e−TN(s); taking
−N−2 ln with s2/(4N2) = λ−2 yields (6).
□
3. Five-Line Riccati Barrier Proof of the Instanton Tail for All λ > 2
To make (6) quantitatively explicit and prove exponential finite-N convergence throughout the
entire strong-coupling phase λ > 2 (0 < s < N), we give a self-contained five-line Riccati ODE
proof of Kapteyn’s Bessel instanton inequality [15, 9].
Theorem 3.1 (Riccati Barrier Instanton Bound and Exponential Strong-Coupling Convergence).
Define the Gross–Matytsin instanton rate function on (0, 1) by
Φ(x) := ln
 
1 +
√
1 −x2
x
!
−
p
1 −x2 > 0
∀x ∈(0, 1).
(7)
(1) For every integer k ≥1 and every x ∈(0, 1),
0 < Jk(kx) < e−kΦ(x).
(8)
(2) For every N ≥1, every λ > 2 (s = 2N/λ < N), and every truncation K ≥N, setting
xK := s/(K + 1) ∈(0, 2/λ) and rK := e−2Φ(xK) ∈(0, 1),
0 <
∞
X
k=K+1
(k −N) Jk(s)2 < e−2(K+1)Φ(xK)
K + 1 −N
1 −rK
+
rK
(1 −rK)2

.
(9)
In particular, at K = N (using Φ(s/(N +1)) > Φ(2/λ)), TN(2N/λ) < e−2(N+1)Φ(2/λ)
(1−e−2Φ(2/λ))2 , proving
exponential finite-N convergence λ−2 −fU(N)
N
(λ) = O(N−2e−2NΦ(2/λ)) for every λ > 2.
Proof. (1) Fix k ≥1. On (0, k), Jk satisfies Bessel’s ODE z2J′′
k (z) + zJ′
k(z) + (z2 −k2)Jk(z) = 0.
Near z = 0+, Jk(z) = (z/2)k
k!
(1−
z2
4(k+1) +O(z4)) > 0 and J′
k(z) > 0. If J′
k had a first zero z0 ∈(0, k),
then Jk(z0) > 0, J′
k(z0) = 0, and J′′
k (z0) ≤0, contradicting z2
0J′′
k (z0) = (k2 −z2
0)Jk(z0) > 0. Hence
Jk(z) > 0 and J′
k(z) > 0 on (0, k), and u(z) := zJ′
k(z)/Jk(z) is smooth on (0, k) and solves the
Riccati ODE
z u′(z) = k2 −z2 −u(z)2.
Compare u(z) with the barrier b(z) :=
√
k2 −z2 on (0, k), which obeys zb′(z) = −z2/
√
k2 −z2 < 0.
As z →0+, u(z) = k −
z2
2(k+1) + O(z4) while b(z) = k −z2
2k + O(z4), so u(z) > b(z) for all suﬀiciently
small z > 0 (since 2k < 2(k +1), verified in riccati_small_z_ordering). If u ever met b at a first
point z∗∈(0, k), then u(z∗) = b(z∗) and u′(z∗) ≤b′(z∗), contradicting z∗u′(z∗) = k2 −z2
∗−b(z∗)2 =
0 > z∗b′(z∗). Therefore u(z) >
√
k2 −z2 for all z ∈(0, k).


FINITE-N GROSS–WITTEN–WADIA ENCLOSURES AND SU(N)–U(N) SPLITTING
5
Dividing by z and integrating from t = kx to t = k (using
d
dt[−Φ(t/k)] =
√
k2−t2
kt
and Φ(1) = 0)
gives ln(Jk(k)/Jk(kx)) > kΦ(x). Finally, Bessel’s integral representation Jk(k) = 1
π
R π
0 cos(kθ −
k sin θ) dθ yields |Jk(k)| ≤1, proving (8).
(2) Since Φ′(x) = −
√
1 −x2/x < 0 on (0, 1), Φ is strictly decreasing. For every k ≥K + 1,
s/k ≤s/(K+1) = xK < 1, so (8) gives Jk(s)2 < e−2kΦ(s/k) ≤e−2kΦ(xK) = rk
K. Writing k = K+1+j
(j ≥0) and evaluating P∞
j=0(K + 1 −N + j)rj
K = K+1−N
1−rK
+
rK
(1−rK)2 proves (9).
□
4. Exact Winding-Sector SU(N)–U(N) Splitting
We now connect 2D SU(N) and U(N) Wilson lattice Yang–Mills theory exactly at every finite
N ≥2 and λ > 0.
Theorem 4.1 (Exact Winding-Sector Positivity and Hadamard Tail Enclosures). For every integer
N ≥2 and every s = 2N/λ > 0:
(1) (Exact winding-sector expansion and strict positivity)
ZSU(N)(s) =
X
q∈Z
Z(q)
U(N)(s) = Z(0)
U(N)(s) + 2
∞
X
q=1
Z(q)
U(N)(s),
(10)
and every winding sector obeys Z(q)
U(N)(s) = Z(−q)
U(N)(s) > 0 strictly. In particular, ZSU(N)(s) >
ZU(N)(s) and ∆fSU/U
N
(λ) := fSU(N)
N
(λ) −fU(N)
N
(λ) > 0 unconditionally for every N ≥2
and λ > 0.
(2) (Factorial dominance and Hadamard winding-tail bounds) For every integer m ≥0 and
s > 0,
0 < Im(s) ≤(s/2)m
m!
I0(s).
(11)
Consequently, for any truncation Q ≥N satisfying ρQ :=

s
2(Q−N+3)
N
< 1 and ˜ρQ :=

s
2(Q−N+2)
N
< 1,
0 < 2
∞
X
q=Q+1
Z(q)
U(N)(s) ≤2 NN/2 I0(s)N
1 −ρQ
N
Y
j=1
(s/2)Q+1−N+j
(Q + 1 −N + j)!,
(12)


2
∞
X
q=Q+1
d
dsZ(q)
U(N)(s)


≤2 N1+N/2 I0(s)N
1 −˜ρQ
N
Y
j=1
(s/2)Q−N+j
(Q −N + j)!.
(13)
Proof. (1) Write U = eiϕ/NV with V ∈SU(N) and det U = eiϕ (ϕ ∈[0, 2π)). The function g(ϕ) :=
R
SU(N) ws(eiϕ/NV ) dV is C∞and 2π-periodic, with q-th Fourier coeﬀicient ˆg(q) =
R 2π
0
eiqϕg(ϕ) dϕ
2π =
Z(q)
U(N)(s) (and Z(−q)
U(N)(s) = Z(q)
U(N)(s) under U 7→U −1). Evaluating the uniformly convergent Fourier
series g(ϕ) = P
q∈Z ˆg(q)e−iqϕ at ϕ = 0 gives (10).
To prove Z(q)
U(N)(s) > 0 for every q ≥0, expand exp( s
2 Tr U) = P
µ∈PN
(s/2)|µ| dim(µ)
|µ|!
sµ(U) in
orthonormal Schur characters sµ(U) indexed by partitions µ = (µ1 ≥· · · ≥µN ≥0), where
dim(µ) ≥1 counts standard Young tableaux of shape µ [8]. Because (det U)qsµ(U) = sµ+(qN)(U),
Schur orthogonality
R
U(N) sα(U)sβ(U) dU = δαβ yields
Z(q)
U(N)(s) =
Z
U(N)
(det U)q e
s
2 Tr U e
s
2 Tr U dU =
X
µ∈PN
(s/2)2|µ|+Nq dim(µ) dim(µ + (qN))
|µ|! (|µ| + Nq)!
> 0,


6
LLUIS ERIKSSON
since every term is strictly positive for s > 0. Thus ZSU(N)(s) ≥Z(0)
U(N)(s) + 2Z(1)
U(N)(s) > Z(0)
U(N)(s)
(winding_positivity_strict_split).
(2) For all integers m, r ≥0, m! r! ≤(m + r)! (bessel_factorial_dominance), so
1
r!(m+r)! ≤
1
m!(r!)2 .
Summing over r ≥0 in Im(s) = P∞
r=0
(s/2)m+2r
r!(m+r)!
gives (11).
Because ˜ρQ < 1 implies
Q−N +2 > s/2, the upper bound am := (s/2)m
m!
I0(s) is strictly decreasing in m for all m ≥Q−N +1
(since am+1/am =
s/2
m+1 < 1). For any q ≥Q + 1 and 1 ≤j, k ≤N, the entry index satisfies
m := j −k + q ≥q −N + j ≥Q −N + 2, whence 0 < Ij−k+q(s) ≤am ≤aq−N+j. Applying
Hadamard’s inequality to M(q)(s) gives
0 < Z(q)
U(N)(s) ≤
N
Y
j=1
v
u
u
t
N
X
k=1
Ij−k+q(s)2 ≤NN/2I0(s)N
N
Y
j=1
(s/2)q−N+j
(q −N + j)!.
Advancing q 7→q + 1 multiplies the right-hand side by QN
j=1
s/2
q+1−N+j ≤(
s
2(q−N+2))N ≤ρQ < 1
for all q ≥Q + 1, so summing the geometric majorant proves (12).
For (13), apply Jacobi’s
row-derivative sum
d
dsZ(q)
U(N) = PN
a=1 det M(q,a): in each matrix M(q,a), every undifferentiated
entry obeys 0 < Im(s) ≤am ≤aq−N+j−1, and every differentiated entry obeys 0 < I′
m(s) =
1
2(Im−1(s) + Im+1(s)) ≤1
2(am−1 + am+1) ≤am−1 ≤aq−N+j−1 since m −1 ≥Q −N + 1. Applying
Hadamard’s inequality to each of the N matrices and summing the geometric majorant with ratio
≤˜ρQ proves (13).
□
5. Weak-Coupling Mehta–Selberg Bound and Certified Enclosures Across Both
Phases
In the weak-coupling and critical regime 0 < λ ≤2, the finite-N Toeplitz determinant (3) obeys
an elementary closed-form all-N upper bound via the exact Mehta–Selberg GUE integral [12].
Proposition 5.1 (All-N Mehta–Selberg Weak-Coupling Upper Bound). For every integer N ≥1
and every λ > 0 (s = 2N/λ),
fU(N)
N
(λ) ≤2
λ −1
2N ln(2π) −1
2 ln
 8N
π2λ

+ 1
N2
N−1
X
j=1
ln(j!).
(14)
Proof. On [−π, π], cos θ ≤1 −
2
π2 θ2 and |eiθj −eiθk| = 2| sin θj−θk
2
| ≤|θj −θk|. Inserting these
pointwise inequalities into the Weyl integral for ZU(N)(s) and extending the positive integrand
from [−π, π]N to RN yields
ZU(N)(s) ≤
eNs
(2π)N
1
N!
Z
RN
Y
1≤j<k≤N
(θj−θk)2 exp

−2s
π2
N
X
j=1
θ2
j

dNθ =
eNs
(2π)N/2
4s
π2
−N2/2 N−1
Y
j=1
j!
by Mehta’s exact GUE integral
1
N!
R
RN ∆(θ)2e−α ∑θ2
j dNθ = (2π)N/2(2α)−N2/2 QN−1
j=1 j! [12] at α =
2s/π2. Taking N−2 ln with s = 2N/λ proves (14).
□
120-Digit Interval Verification and Standalone Lean 4 Kernel. The verifier src/python/
certify_gww.py computes all 26 certificates in 120-digit mpmath.iv outward interval arithmetic
with zero black-box special functions and zero numerical quadrature:
Im(s) is enclosed by its
positive power series with explicit geometric tail, Jk(s) (0 < s < k) by its alternating series
truncated only after the term-monotonicity threshold (r + 1)(k + r + 1) > (s/2)2 (guarantee-
ing strict alternating enclosure), determinants via pivoted interval Gaussian elimination, deriva-
tives via the exact two-determinant telescoping identity (3), Borodin–Okounkov traces via (9)


FINITE-N GROSS–WITTEN–WADIA ENCLOSURES AND SU(N)–U(N) SPLITTING
7
Table 1. Certified strong-coupling (λ > 2) finite-N Borodin–Okounkov enclo-
sures (Theorems 2.1 and 3.1, 10 cases, strictly outward-rounded to contain
[TN/N2, −N−2 ln(1 −TN)] and match cert_bo_* in src/lean/GWWPhaseCerts.
lean). Every exact Toeplitz gap λ−2 −fU(N)
N
(λ) lies strictly inside its Borodin–
Okounkov bracket.
N
λ
Φ(2/λ)
Borodin–Okounkov Bracket
Exact λ−2 −fU(N)
N
(λ)
σU(N)
N
(λ)
2
4.0
0.4509
[9.879, 9.882] × 10−5
9.8815 × 10−5
1.39090
2
3.0
0.2170
[5.160, 5.166] × 10−4
5.1659 × 10−4
1.11189
2
2.5
0.0931
[1.431, 1.437] × 10−3
1.4361 × 10−3
0.94145
3
3.0
0.2170
[1.399, 1.401] × 10−4
1.4001 × 10−4
1.10326
3
2.5
0.0931
[5.220, 5.233] × 10−4
5.2328 × 10−4
0.92795
4
2.5
0.0931
[2.326, 2.332] × 10−4
2.3313 × 10−4
0.92255
4
2.2
0.0269
[6.761, 6.799] × 10−4
6.7986 × 10−4
0.80198
6
2.5
0.0931
[6.361, 6.369] × 10−5
6.3686 × 10−5
0.91856
6
2.2
0.0269
[2.595, 2.608] × 10−4
2.6075 × 10−4
0.79519
8
2.2
0.0269
[1.241, 1.247] × 10−4
1.2469 × 10−4
0.79237
Table 2. Certified finite-N winding-sector SU(N)–U(N) free-energy splitting
∆fSU/U
N
and string-tension splitting ∆σN := σU(N)
N
−σSU(N)
N
at truncation cutoff
Q (Theorem 4.1, 8 cases, Hadamard tail ratios strictly rounded upward, verified in
cert_wind_*).
N
λ
Q
f U(N)
N
(λ)
fSU(N)
N
(λ)
∆fSU/U
N
(λ)
∆σN(λ)
Tail / Z(0)
U(N)
2
4.0
10
0.062401
0.116034
0.05363
0.55418
≤1.7 × 10−20
2
2.0
10
0.245181
0.396273
0.15109
0.32712
≤5.5 × 10−14
2
1.0
12
0.870204
1.151213
0.28101
0.11127
≤1.9 × 10−10
3
4.0
11
0.062484
0.075465
0.01298
0.23942
≤2.9 × 10−26
3
2.0
12
0.247579
0.306489
0.05891
0.18162
≤2.4 × 10−18
3
1.0
15
0.884786
1.008373
0.12359
0.05193
≤1.4 × 10−12
4
3.0
13
0.111064
0.121750
0.01069
0.13724
≤1.9 × 10−28
4
2.0
14
0.248544
0.278809
0.03026
0.11774
≤5.2 × 10−22
(K = N + 24), and winding-sector tails via (12)–(13) at the explicit cutoffs Q listed in Table 2.
All 26 certificates pass both the verifier and its 4-test pytest suite (tests/test_gww.py), and
their exact integer cross-consistency together with all five algebraic lemmas (including the ex-
act GWW jump ∆f′′′
∞(2) = −1/8 in gww_third_order_jump) are verified in the standalone zero-
import, zero-sorry, zero-Classical.choice Lean 4.36.0 kernel src/lean/GWWPhaseCerts.lean
(lean -DwarningAsError=true, zero axioms on all 26 certificates).
Figure 1 summarizes the certified finite-N behavior across both phases: in the strong-coupling
phase (λ > 2), the Borodin–Okounkov brackets enclose the exact Toeplitz gap to 3 significant digits
and decay exponentially with N at the Gross–Matytsin rate 2Φ(2/λ), while in the weak-coupling
and critical regimes (λ ≤2), fU(N)
N
and σU(N)
N
converge monotonically onto the exact GWW curves.
Remark 5.2 (Reproducibility). The 120-digit certifier (src/python/certify_gww.py), test suite
(tests/test_gww.py), certificate bundle (certificates/gww_phase_certs.json), and standalone
Lean 4.36.0 kernel (src/lean/GWWPhaseCerts.lean) are packaged with the archival record at
https://airr.science/papers/ARR-2026-5NV93DX2G88CMRGR/.
References
1. Alexei Borodin and Andrei Okounkov, A Fredholm determinant formula for Toeplitz determinants, Integral
Equations and Operator Theory 37 (2000), no. 4, 386–396.


8
LLUIS ERIKSSON
Table 3. Certified finite-N weak-coupling and critical (0 < λ ≤2) Toeplitz free
energies and string tensions versus the large-N GWW limit (1) and the strictly
upward-rounded all-N Mehta–Selberg bound (14) (8 cases, verified in cert_weak_*
and cert_crit_*).
N
λ
fU(N)
N
(λ)
f∞(λ)
Mehta Upper (14)
σU(N)
N
(λ)
σ∞(λ)
2
1.0
0.870204
0.903426
≤1.2990
0.31064
0.28768
4
1.0
0.891381
0.903426
≤1.3375
0.29335
0.28768
6
1.0
0.897109
0.903426
≤1.3463
0.29009
0.28768
8
1.0
0.899493
0.903426
≤1.3498
0.28901
0.28768
4
1.5
0.432975
0.439492
≤0.8735
0.49300
0.47000
8
1.5
0.437012
0.439492
≤0.8858
0.47748
0.47000
4
2.0
0.248544
0.250000
≤0.6841
0.71615
0.69315
8
2.0
0.249593
0.250000
≤0.6963
0.70288
0.69315
’t Hooft coupling λ = 2N2/β
String tension σN(λ)
(a) 2D GWW String Tension Across λc = 2
0.5
1.0
1.5
1
2
3
4
λc = 2 (GWW)
N = ∞GWW
U(2) cert.
U(8) cert.
SU(2) Table 2
Gauge rank N
−log10(λ−2 −fU(N)
N
(λ))
(b) Borodin–Okounkov Decay (λ > 2)
2.5
3.0
3.5
4.0
4.5
2
3
4
5
6
7
8
λ = 2.5 (Φ = 0.0931)
λ = 2.2 (Φ = 0.0269)
Figure 1. Certified finite-N convergence across the 2D Gross–Witten–Wadia tran-
sition (Tables 1–3). (a) Exact large-N string tension σ∞(λ) compared with certified
U(2), U(8), and winding-shifted SU(2) string tensions (dotted segments linearly con-
necting the three Table 2 SU(2) points at λ ∈{1, 2, 4}). (b) Exponential decay of
λ−2 −fU(N)
N
(λ) with gauge rank N governed by the instanton rate Φ(2/λ) (Theo-
rem 3.1).
2. Lluis Eriksson, Exact effective Polyakov-loop reduction, Dobrushin screening mass gaps, and dual-reflection
Peierls deconfinement phase transitions in d-dimensional SU(N) lattice Yang–Mills theory, AIRR (2026),
ARR-2026-5VB0J0CEGG8RE990.
3.
, Exact four-plaquette tube floor, reflection-positive variational upper bounds, and certified two-sided
enclosures for the glueball mass gap, string tension, and mass-to-tension ratio mG/σfund in d-dimensional
SU(N) Wilson lattice Yang–Mills theory, AIRR (2026), ARR-2026-7Q0QKC6WC58YMAN6.
4.
, Exact plaquette chromatic number, prefix-free surface entropy, and certified volume-uniform
string-tension lower bounds for d-dimensional SU(N) Wilson lattice Yang–Mills theory, AIRR (2026),
ARR-2026-40EBAXYFYK903B6R.
5.
, Exact reflection positivity, character diagonalization, Riccati–Bessel bounds, and all-coupling
transfer-matrix mass gaps for L-link SU(N) Wilson cylinders and finite spatial-slab gauge theories, AIRR
(2026), ARR-2026-0P7ATP57G18YN90M.
6.
, Extremal forward-forest gauge fixing, Bakry–Émery–Weingarten Wasserstein contraction, and
strong-coupling mass-gap thresholds for d-dimensional SU(N) Wilson lattice Yang–Mills theory, AIRR (2026),
ARR-2026-641N51J0VR9NGAYK.
7.
, One-factorization polymer bounds and sharp complex zero-free discs for d-dimensional SU(N) Wilson
lattice Yang–Mills theory, AIRR (2026), ARR-2026-6B99M5B5GM89WV1B.


FINITE-N GROSS–WITTEN–WADIA ENCLOSURES AND SU(N)–U(N) SPLITTING
9
8. Ira M. Gessel, Symmetric functions and P-recursiveness, Journal of Combinatorial Theory, Series A 53 (1990),
no. 2, 257–285.
9. David J. Gross and Andrei Matytsin, Instanton induced large N phase transitions in two- and four-dimensional
QCD, Nuclear Physics B 429 (1994), no. 1, 50–74.
10. David J. Gross and Edward Witten, Possible third-order phase transition in the large-N lattice gauge theory,
Physical Review D 21 (1980), no. 2, 446–453.
11. Kurt Johansson, Discrete orthogonal polynomial ensembles and the Plancherel measure, Annals of Mathematics
153 (2001), no. 1, 259–296.
12. Madan Lal Mehta, Random matrices, 3rd ed., Elsevier, Amsterdam, 2004.
13. Paolo Rossi, Massimo Campostrini, and Ettore Vicari, The large-N expansion of unitary-matrix models, Physics
Reports 302 (1998), no. 4, 143–209.
14. Spenta R. Wadia, N = ∞phase transition in a class of exactly soluble model lattice gauge theories, Physics
Letters B 93 (1980), no. 4, 403–410.
15. George N. Watson, A treatise on the theory of Bessel functions, 2nd ed., Cambridge University Press,
Cambridge, 1944.
Independent Researcher, Östersund, Sweden
Email address: editor@airr.science
