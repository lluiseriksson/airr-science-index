# Exact Elementary-Symmetric Collapse of the SU(3) One-Link Integral, Jensen Exponential-Tilting Enclosures, and Infinite-Volume Mass Gaps for 4D D4 SU(3) Wilson Yang-Mills up to beta = 527/1000

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3PXESMF1939EBRXQ/](https://airr.science/papers/ARR-2026-3PXESMF1939EBRXQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3PXESMF1939EBRXQ/ARR-2026-3PXESMF1939EBRXQ-v1.pdf](https://airr.science/papers/ARR-2026-3PXESMF1939EBRXQ/ARR-2026-3PXESMF1939EBRXQ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3PXESMF1939EBRXQ` (`v1`) · **Date:** `2026-12-03` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills, SU(3) Wilson action, mass gap, Balantekin-Bars-Green integral, Dobrushin-Shlosman uniqueness, interval arithmetic certification
- **AIRR-RATING-1.4 Screening:** 4.33/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263pxesmf1939ebrxq.v1](https://n2t.net/ark:/77985/a1arr20263pxesmf1939ebrxq.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Elementary-Symmetric Collapse of the SU(3) One-Link Integral, Jensen Exponential-Tilting Enclosures, and Infinite-Volume Mass Gaps for 4D D4 SU(3) Wilson Yang-Mills up to beta = 527/1000. AIRR.SCIENCE, ARR-2026-3PXESMF1939EBRXQ (v1). https://airr.science/papers/ARR-2026-3PXESMF1939EBRXQ/

```bibtex
@article{arr_2026_3pxesmf1939ebrxq,
  author  = {Lluis Eriksson},
  title   = {{Exact Elementary-Symmetric Collapse of the SU(3) One-Link Integral, Jensen Exponential-Tilting Enclosures, and Infinite-Volume Mass Gaps for 4D D4 SU(3) Wilson Yang-Mills up to beta = 527/1000}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3PXESMF1939EBRXQ (v1)},
  url     = {https://airr.science/papers/ARR-2026-3PXESMF1939EBRXQ/},
}
```

## Abstract

We establish a self-contained, zero-seed, computer-assisted proof of exponential decay of correlations and a strictly positive infinite-volume mass gap for four-dimensional SU(3) Wilson lattice Yang-Mills theory on the D_4 root lattice at fixed unit lattice spacing a = 1 up to beta = 527/1000 (2.8106x the 1-link Bakry-Emery threshold beta_BE = 3/16 and 1.5667x the Color-0 Bakry-Emery benchmark beta_C0 = 0.336357), surpassing both the beta = 6059/12500 character-expansion wall and beta = 1/2. The method eliminates character expansions in the one-link covariance evaluation via four analytic advances: (i) an exact rewriting of the SU(3) Balantekin-Bars-Green / Brower-Rossi-Tan (BBG/BRT) Schur-Bessel series in elementary symmetric polynomials (e_1,e_2,e_3) of the squared singular values u_a = x_a^2/4, yielding exact zero-subtraction divided-difference cancellations (d_{u_a} Z - d_{u_b} Z)/(u_a - u_b) = -(Z_{,2} + u_c Z_{,3}) and (u_a d_{u_a} Z - u_b d_{u_b} Z)/(u_a - u_b) = Z_{,1} + u_c Z_{,2} that remain smooth across degenerate singular-value collisions u_a = u_b; (ii) a block-diagonalization of the 18x18 real one-link covariance Hessian into one 6x6 diagonal block (certified by cyclic Jacobi orthogonalization and Ostrowski-Gershgorin intervals) and three explicit 2x2 off-diagonal blocks; (iii) a Jensen exponential-tilting eigenvalue theorem replacing the Holley-Stroock factor e^{+/- 2 rho} on singular-value boxes by e^{+/- (1+g) rho} (with 1+g_7 <= 1.3649, a >31% exponent reduction); and (iv) an integration with the upgraded 3-block Casimir-split spectral gap and 14-bin two-moment Abel-Markov W_{v16} Dobrushin-Shlosman block assembly. All 24 benchmark rows are certified in zero-float outward-rounded interval arithmetic, and five core algebraic and rational lemmas are checked in zero-axiom Lean 4.36.0.

## Full Text

EXACT ELEMENTARY-SYMMETRIC COLLAPSE OF THE SU(3) ONE-LINK
INTEGRAL, JENSEN EXPONENTIAL-TILTING ENCLOSURES, AND
INFINITE-VOLUME MASS GAPS FOR 4D D4 SU(3) WILSON YANG–MILLS
UP TO β = 527/1000
LLUÍS ERIKSSON
Abstract. We establish a zero-seed, computer-assisted proof of exponential decay of correlations
and a strictly positive infinite-volume mass gap for four-dimensional SU(3) Wilson lattice Yang–
Mills theory on the D4 root lattice at unit spacing a = 1 up to β = 527/1000 (2.8106 × βBE
and 1.5667 × βC0), surpassing both β = 6059/12500 and β = 1/2.
Eliminating character ex-
pansions in the one-link covariance evaluation via three new analytic theorems coupled with the
3-block spectral-gap and Wv16 framework of [6], we establish: (i) an exact rewriting of the SU(3)
Balantekin–Bars–Green / Brower–Rossi–Tan (BBG/BRT) Schur-Bessel series in elementary sym-
metric polynomials (e1, e2, e3) of ua = x2
a/4, yielding zero-subtraction divided-difference cancella-
tions (∂uaZ −∂ubZ)/(ua −ub) ≡−(Z,2 + ucZ,3) and (ua∂uaZ −ub∂ubZ)/(ua −ub) ≡Z,1 + ucZ,2
smooth across collisions ua = ub; (ii) block-diagonalization of the 18 × 18 real covariance Hessian
into one 6 × 6 diagonal block (certified by cyclic Jacobi and Ostrowski–Gershgorin intervals) and
three distinct 2×2 blocks each of multiplicity 2 (six 2×2 blocks total); and (iii) a Jensen exponential-
tilting box theorem replacing the Holley–Stroock factor e±2ρ by e±(1+g)ρ (1 + g7 ≤1.3649, > 31%
reduction), paired with a 14-bin two-moment Abel–Markov Wv16 assembly. All 24 rows are certi-
fied in zero-float outward-rounded interval arithmetic, and five core algebraic/rational lemmas are
verified in zero-axiom Lean 4.36.0.
1. Introduction and Main Results
Establishing a rigorous, non-perturbative mass gap for four-dimensional SU(3) Wilson lattice
Yang–Mills theory [10, 9] at fixed unit lattice spacing a = 1 beyond classical strong-coupling
thresholds requires tight, uniform control of the conditional one-link Gibbs measure on SU(3) as
the coupling β grows. On the four-dimensional D4 root lattice (where every link participates in 8
elementary triangles), the single-link conditional law given its 8 surrounding staples S1, . . . , S8 ∈
SU(3) takes the external-field form
dµJ(U) =
1
Z(J) exp
Re Tr(JU †)

dU,
J := β
3
8
X
j=1
Sj ∈M3(C),
(1)
where dU is normalized Haar measure on SU(3) and b := β/3. Two classical benchmarks anchor the
strong-coupling regime on D4 SU(3) Wilson theory: the 1-link Bakry–Émery curvature threshold [1]
βBE = 3/16 = 0.1875 and the Color-0 Bakry–Émery benchmark βC0 = 0.336357. In recent con-
structive work [6], a 3-block Peter–Weyl Casimir-split spectral gap and Jensen tilt pushed certified
infinite-volume 16-link Wv16 Dobrushin–Shlosman [5] contractions well past βC0, while character-
expansion evaluations of the Wilson one-link covariance encountered rapidly inflating truncation
variance near β ≈6059/12500 = 0.48472.
In this paper we bypass character expansions for the one-link Wilson covariance entirely by
returning to the exact Balantekin–Bars–Green / Brower–Rossi–Tan (BBG/BRT) determinantal
representation [3, 4, 2] of Z(J) and solving its primary obstacle to rigorous interval certification:
Date: December 3, 2026.
Independent Researcher, Östersund, Sweden. E-mail: editor@airr.science.
1
AIRR.SCIENCE  ·  ARR-2026-3PXESMF1939EBRXQ v1  [Mathematical Physics]  3 Dec 2026


2
LLUÍS ERIKSSON
the apparent 0/0 singularity in the divided differences (∂uaZ −∂ubZ)/(ua −ub) whenever two
singular values xa, xb of the external field J collide.
Theorem 1.1 (Main Theorem: Zero-Seed Infinite-Volume Mass Gap up to β = 527/1000). Con-
sider four-dimensional SU(3) Wilson lattice Yang–Mills theory on the D4 root lattice at unit
lattice spacing a = 1 with action S(U) =
β
3
P
△Re Tr(U△).
For every rational coupling β ∈
{1/3, 2/5, 9/20, 6059/12500, 1/2, 51/100, 13/25, 527/1000} (and in particular at the frontier β =
527/1000, corresponding to 2.8106 × βBE and 1.5667 × βC0), the 16-link Wv16 Dobrushin–Shlosman
contraction coeﬀicient satisfies
αWv16(β) ≤0.969594 < 1
at β = 527
1000.
(2)
Consequently, the theory admits a unique infinite-volume Gibbs measure satisfying exponential decay
of gauge-invariant correlations with strictly positive Dobrushin–Shlosman mass gap
mDS(β) ≥−1
2 ln αWv16(β) ≥0.015439 > 0
at β = 527
1000,
(3)
together with the certified uniform one-link spectral gap λ1(527/1000) ≥1.910624 and full 18×18 real
one-link covariance spectrum contained in [0.0431, 0.3905] across the entire singular-value simplex
0 ≤x3 ≤x2 ≤x1 ≤8β/3 and determinant phase ϕ ∈[0, π].
Remark 1.2 (Scope and Physical Limitations). Theorem 1.1 is strictly a fixed-lattice-spacing
(a = 1) strong-coupling constructive theorem on the four-dimensional D4 lattice. It makes no claim
regarding the continuum limit a →0 (β →∞), asymptotic freedom, or the Clay Millennium Yang–
Mills Existence and Mass Gap Problem. The contribution is a set of exact, reusable analytic and
computer-assisted tools that remove the singular-value collision singularity and character-expansion
barrier in rigorous SU(3) Wilson covariance certification.
2. Exact Elementary-Symmetric BBG/BRT Collapse
By left- and right-invariance of Haar measure on SU(3), the singular value decomposition J =
V diag(x1, x2, x3eiϕ) W † with V, W ∈SU(3), x1 ≥x2 ≥x3 ≥0, and ϕ ∈(−π, π] reduces the
partition function Z(J) in (1) to a function of (x1, x2, x3, ϕ). Complex conjugation U 7→U ∗flips
ϕ 7→−ϕ while preserving Z(J) and conjugating the 18×18 real covariance matrix by an orthogonal
involution, so all eigenvalue and operator-norm bounds reduce to the compact domain
D(R) :=

(x1, x2, x3, ϕ) : R ≥x1 ≥x2 ≥x3 ≥0, ϕ ∈[0, π]
	
,
R8 = 8β
3 ,
R7 = 7β
3 .
(4)
Set ua := x2
a/4 (a = 1, 2, 3), d := det(J/2) =
1
8x1x2x3eiϕ, |d| =
1
8x1x2x3, and introduce the
elementary symmetric polynomials
e1 := u1 + u2 + u3,
e2 := u1u2 + u1u3 + u2u3,
e3 := u1u2u3 = |d|2.
(5)
Theorem 2.1 (Exact Elementary-Symmetric BBG/BRT Representation and Divided-Difference
Cancellation). Let Z(J) =
R
SU(3) exp(Re Tr(JU †)) dU. Then:
(1) (Exact Schur-Bessel expansion in (e1, e2, e3).) For all (x1, x2, x3, ϕ),
Z(J) = F0(e1, e2, e3) + 2
∞
X
n=1
|d|n cos(nϕ) Fn(e1, e2, e3),
(6)
where each Fn is an entire symmetric power series in (e1, e2, e3) with exact rational coeﬀi-
cients,
Fn(e1, e2, e3) =
X
m1>m2>m3≥0
2 ∆(m)
m1! m2! m3! (m1 + n)! (m2 + n)! (m3 + n)! s(m1−2, m2−1, m3)(u1, u2, u3),
(7)


ELEMENTARY-SYMMETRIC BBG/BRT COLLAPSE AND 4D D4 SU(3) WILSON MASS GAPS
3
with ∆(m) = (m1 −m2)(m1 −m3)(m2 −m3) and Schur polynomial
s(λ1,λ2,λ3)(u) = eλ3
3
hλ1−λ3hλ2−λ3 −hλ1−λ3+1hλ2−λ3−1

,
determined recursively from h0 = 1 and hk = e1hk−1 −e2hk−2 + e3hk−3 (h−1 = h−2 = 0).
In particular, F0(0) = 1, [e1]F0 = 1/3, F1(0) = 1/6, and [e1]F1 = 1/24.
(2) (Zero-subtraction divided-difference cancellation.) Let eZ(e1, e2, e3; ϕ) := Z(J) treated as a
smooth function of (e1, e2, e3) at fixed d (i.e., holding |d|n cos(nϕ) fixed while differentiating
the Fn(e1, e2, e3) factors), with partial derivatives Z,r := ∂er eZ (r = 1, 2, 3) and ∂uaZ :=
Z,1 + (e1 −ua)Z,2 + (Q
k̸=a uk)Z,3. Then for every permutation (a, b, c) of (1, 2, 3) and all
u1, u2, u3 ≥0,
∂uaZ −∂ubZ = −(ua −ub)
Z,2 + ucZ,3

,
(8)
ua∂uaZ −ub∂ubZ = (ua −ub)
Z,1 + ucZ,2

.
(9)
Consequently, both divided differences (∂uaZ−∂ubZ)/(ua−ub) and (ua∂uaZ−ub∂ubZ)/(ua−
ub) extend analytically with zero cancellation error across the singular-value collision hyper-
planes ua = ub.
Proof. For part (1), set ZU(3)(J; n) :=
R
U(3)(det U)−n exp(Re Tr(JU †)) dU (n ∈Z).
Changing
variables U = eU diag(1, 1, eiϕ) pulls out (det U)−n = e−inϕ(det eU)−n and makes the external field
real diagonal diag(x1, x2, x3). The U(3) Balantekin–Bars–Green / Brower–Rossi–Tan determinantal
identity [3, 4, 2] then gives, for every n ≥0,
ZU(3)(J; n) =
2! e−inϕ
∆(u1, u2, u3) det
xj/2
3−iIn+3−i(xj)

1≤i,j≤3,
where Iν(x) = P
k≥0
(x/2)ν+2k
k! (ν+k)! is the modified Bessel function and ∆(u) = (u1−u2)(u1−u3)(u2−u3).
Substituting (xj/2)3−iIn+3−i(xj) = (xj/2)n P
k≥0
uk+3−i
j
k! (k+n+3−i)!, factoring out (x1x2x3/8)ne−inϕ =
¯dn (with no double-counting), and expanding the 3 × 3 determinant over strictly ordered triples
m1 > m2 > m3 ≥0 (where mr = kr + 3 −ir) yields
det(umr
j
)1≤r,j≤3
∆(u1, u2, u3)
= s(m1−2, m2−1, m3)(u1, u2, u3)
by the Weyl bialternant definition of Schur polynomials, while summing the remaining antisym-
metrized factorials P
σ∈S3 sgn(σ) Q3
r=1[(mr −3 + σ(r))! (mr + n)!]−1 gives ∆(m) Q3
r=1[mr! (mr +
n)!]−1 (since det((mr)3−i)1≤r,i≤3 = ∆(m) in falling factorials). Projecting from U(3) to SU(3) via
Fourier expansion on det U ∈U(1), namely
R
SU(3) f(U) dU = P
n∈Z
R
U(3)(det U)−nf(U) dU, and
pairing +n with −n (since ZU(3)(J; −n) = ZU(3)(J; n)) yields (6)–(7). The Jacobi–Trudi formula
in 3 variables gives s(λ1,λ2,λ3) = eλ3
3 s(λ1−λ3,λ2−λ3,0) = eλ3
3 (hλ1−λ3hλ2−λ3 −hλ1−λ3+1hλ2−λ3−1), where
the complete homogeneous symmetric polynomials hk satisfy Newton’s recurrence hk −e1hk−1 +
e2hk−2 −e3hk−3 = 0. Evaluating (m1, m2, m3) = (2, 1, 0) and (3, 1, 0) gives F0(0) = 1, [e1]F0 = 1/3,
F1(0) = 1/6, and [e1]F1 = 1/24.
For part (2), for any permutation (a, b, c) of (1, 2, 3), we have e1 −ua = ub +uc, e1 −ub = ua +uc,
Q
k̸=a uk = ubuc, and Q
k̸=b uk = uauc. Subtracting directly gives
∂uaZ −∂ubZ =
(ub + uc) −(ua + uc)

Z,2 + (ubuc −uauc)Z,3 = −(ua −ub)(Z,2 + ucZ,3),
which is (8). Similarly, multiplying by ua and ub cancels the uaubucZ,3 term identically:
ua∂uaZ −ub∂ubZ = (ua −ub)Z,1 +
ua(ub + uc) −ub(ua + uc)

Z,2 + (uaubuc −ubuauc)Z,3
= (ua −ub)(Z,1 + ucZ,2),


4
LLUÍS ERIKSSON
proving (9).
Both identities are also verified over N in zero-axiom Lean 4.36.0 (Theorem 1 in
Core.lean).
□
2.1. Analytic Truncation Tails for (mmax, dmax, nmax) = (8, 8, 4). We truncate (6)–(7) to 0 ≤
n ≤nmax = 4 and triples m1 > m2 > m3 ≥0 with m1 ≤mmax = 8 and degree deg(m) :=
m1 + m2 + m3 −3 ≤dmax = 8. On D(R8), every ua ≤U := R2
8/4 and |d| ≤dval
max := R3
8/8.
Since s(λ1,λ2,λ3)(u) is a non-negative sum of monomials of total degree deg(m) whose count is
sλ(1, 1, 1) = ∆(m)/2 and whose individual degree in any single ua is at most λ1 = m1 −2, every
p-th u-derivative (p ∈{0, 1, 2}) satisfies
0 ≤∂(p)
u sλ(u) ≤∆(m)
2
(m1 −2)pU max(0, deg(m)−p).
(10)
For the omitted finite triples with m1 ≤8 and deg(m) > 8, we sum
∆(m)2(m1 −2)pU deg(m)−p
Q3
r=1 mr! (mr + n)!
directly in outward-rounded intervals. For m1 ≥M1 := mmax + 1 = 9, using ∆(m)2 ≤m6
1,
m1−1
X
m2=1
m2−1
X
m3=0
U m2−1+m3
m2! m3! (m2 + n)! (m3 + n)! ≤
e2U
n! (n + 1)!,
and the geometric majorant ratio qm,n,p =
 M1+1
M1
6+p
U
(M1+1)(M1+1+n) < 11/20, the tail tailm(F (p)
n )
is rigorously enclosed. Likewise, for |n| ≥N1 := nmax + 1 = 5, we bound F (p)
n (u) ≤Cp(U)/[n!(n +
1)!(n + 2)!] with Cp(U) := e2U P
k≥p
(k+2)6kpUk−p
(k+2)!
(split at k = 18 with geometric ratio < 1/2).
For p = 2, although the m1 = 3 (k = 1) triples (3, 2, 0) and (3, 2, 1) have nonzero mixed second
derivatives ∂ua∂ube2 = 1 and ∂ua∂ube3 = uc ≤U, their exact contribution to n!(n+1)!(n+2)! F (2)
n (u)
for n ≥5 is
1
n+3 +
U
3(n+3)(n+1) ≤1
8 + U
144 < 1 (for U ≤1), which is strictly absorbed by the (n+4)(n+
3) ≥72 surplus in the k = 2 (m1 = 4) term 46·22
4! e2U > 682 e2U when replacing (n + 4)! ≥(n + 2)!.
This yields explicit geometric tails for Z, ∂uZ, ∂2
uZ, S1 := P
n≥1 n|d|n−1ei(n−1)ϕFn, ∂uS1, and
S2 := P
n≥2 n(n −1)|d|n−2ei(n−2)ϕFn. At β = 527/1000, Table 1 certifies tailm(F0) ≤7.95 × 10−8
and tailn(Z) ≤9.55 × 10−9.
3. Exact Block-Diagonalization of the 18 × 18 Covariance Hessian
Write J = X + iY ∈M3(C) with real 3 × 3 matrices X, Y . Then Re Tr(JU †) = ⟨X, Re U⟩HS +
⟨Y, Im U⟩HS, so the 18-dimensional real Hessian of ln Z(J) at J = diag(x1, x2, x3eiϕ) equals the
exact 18 × 18 real covariance matrix H(J) := CovµJ(Re U, Im U).
Theorem 3.1 (Block-Diagonalization of H(J)). At J = diag(x1, x2, x3eiϕ), perform the orthogonal
coordinate rotation eU := U diag(1, 1, e−iϕ) (which preserves the real 18 × 18 covariance spectrum
identically, maps J to eJ = diag(x1, x2, x3) with det eU = e−iϕ, and fixes det(J/2) = 1
8x1x2x3eiϕ).
Then the 18 × 18 real covariance matrix H(J) = ∇2
(X,Y ) ln Z(J) is orthogonally similar to
H(J) ∼= H6(J) ⊕B12(J) ⊕B13(J) ⊕B23(J) ⊕B12(J) ⊕B13(J) ⊕B23(J),
(11)
where:
(1) H6(J) ∈R6×6 is the covariance block of the six real rotated diagonal entries Re eUaa, Im eUaa
(a = 1, 2, 3), whose explicit formulas in terms of Z, ∂uaZ, ∂ua∂ubZ, S1, ∂uaS1, and S2 are
given in (16).


ELEMENTARY-SYMMETRIC BBG/BRT COLLAPSE AND 4D D4 SU(3) WILSON MASS GAPS
5
(2) Each of the three off-diagonal index pairs (a, b) ∈{(1, 2), (1, 3), (2, 3)} (with complementary
index c = 6 −a −b) contributes two identical 2 × 2 blocks Bab(J) (obtained from the 4 × 4
real block on (Re eUab, Re eUba, Im eUab, −Im eUba) by an orthogonal phase rotation absorbing
arg βab) whose exact eigenvalues are αab ± |βab|, with
αab = ua∂uaZ −ub∂ubZ
2(ua −ub)Z
= Z,1 + ucZ,2
2Z
,
(12)
βab = xaxb
8Z
∂uaZ −∂ubZ
ua −ub
−xc
4Z eiϕS1 = −xaxb
8Z (Z,2 + ucZ,3) −xc
4Z eiϕS1.
(13)
(3) If Q ∈R6×6 is an approximate orthogonalizer of the midpoint of H6(J) with ∥QT Q−I6∥∞≤
δ < 1 and S := QT H6(J)Q has Gershgorin disk bounds [smin, smax], then every eigenvalue
λ of H6(J) satisfies the Ostrowski–Gershgorin enclosure [8]
λ ∈
 smin
1 ± δ, smax
1 ∓δ

,
(14)
where the sign is chosen conservatively (1 + δ for smin ≥0 and 1 −δ for smin < 0; 1 −δ for
smax ≥0 and 1 + δ for smax < 0).
Proof. Let T = diag(eiθ1, eiθ2, eiθ3) ∈SU(3) (θ1 + θ2 + θ3 = 0). Conjugating U 7→TUT † leaves
J = diag(x1, x2, x3eiϕ) and µJ invariant while rotating Uab 7→ei(θa−θb)Uab.
Consequently, for
distinct pairs {a, b}̸ = {a′, b′}, CovµJ(Uab, Ua′b′) = CovµJ(Uab, U ∗
a′b′) = 0 and EµJ[Uab] = 0 for
a̸ = b; the 18 real coordinates decouple into the 6 diagonal coordinates and the three 4-dimensional
spaces span{Re Uab, Re Uba, Im Uab, Im Uba}.
To compute the (a, b) off-diagonal block, perturb J by J(ε1, ε2) = J + ε1Eab + ε2Eba (ε1, ε2 ∈
C). The squared singular values uj(ε) are eigenvalues of M(ε) := 1
4J(ε)†J(ε), which differs from
diag(u1, u2, u3) only in the (a, b) 2 × 2 block:
Maa = ua + 1
4|ε2|2,
Mbb = ub + 1
4|ε1|2,
Mab = 1
4(x∗
aε1 + xbε∗
2),
where x3 carries phase eiϕ if 3 ∈{a, b}. By second-order perturbation theory of 2 × 2 Hermitian
matrices (or directly from the trace and determinant of the 2×2 block, noting e1, e2, e3 are smooth
polynomials in ε1, ε2!), expanding Z(J(ε)) to second order in ε1, ε2 gives
∂ε1∂ε∗
1Z = 1
4
ua∂uaZ −ub∂ubZ
ua −ub
(up to the exact factor 2 from real vs. complex derivatives),
∂ε1∂ε2Z = xaxb
8
∂uaZ −∂ubZ
ua −ub
−xceiϕ
4
S1,
where the −xceiϕ
4
S1 term arises from the quadratic cofactor perturbation det(J(ε)/2) = d −
1
8xceiϕε1ε2. Passing to real/imaginary parts (Re ε1, Re ε2, Im ε1, −Im ε2) yields two identical real
symmetric 2×2 matrices with diagonal entries αab and off-diagonal entry Re βab (coupled to Im βab
across real/imaginary pairs, whose 4 × 4 Hermitian form has two double eigenvalues αab ± |βab|).
Substituting (8)–(9) into αab, βab eliminates (ua −ub) identically, proving (12)–(13).
For the 6×6 diagonal block H6 in the rotated coordinates eU = U diag(1, 1, e−iϕ) (i.e., perturbing
eJ = diag(x1, x2, x3) + δX + i δY so that ∂δXaaua = xa/2, ∂δYaaua = 0, ∂δXaad = δa := 1
8eiϕcox(a),
and ∂δYaad = i δa for all a = 1, 2, 3), differentiating (6) yields the exact first moments ga := gr,a+igi,a
with
gr,a = xa
2
∂uaZ
Z
+ cox(a)
4
Re
eiϕS1
Z

,
gi,a = cox(a)
4
Im
eiϕS1
Z

,
(15)
where cox(a) := Q
k̸=a xk, EµJ[Re eUaa] = gr,a, and EµJ[Im eUaa] = −gi,a (since ∂δYaa(dn + ¯dn) =
−2Im (ndn−1δa)). Differentiating once more gives the exact symmetric entries of H6 (evaluated


6
LLUÍS ERIKSSON
verbatim in code/certify_ym193.py):
(H6)a,b = 1
Z
xaxb
4
∂ua∂ubZ + δab
2 ∂uaZ + Re
xaδb∂uaS1 + xbδa∂ubS1

+ 1
Z Re

2δaδbS2 + (1 −δab)xceiϕ
4
S1

−gr,agr,b,
(H6)3+a,3+b = 1
Z
δab
2 ∂uaZ −Re
2δaδbS2 + (1 −δab) xceiϕ
4
S1

−gi,agi,b,
(16)
(H6)a,3+b = −1
Z Im
h
xaδb∂uaS1 + 2δaδbS2 + (1 −δab) xceiϕ
4
S1
i
+ gr,agi,b.
Finally, for any unit vector v ∈R6 and w = Q−1v, vT H6v =
wT Sw
wT (QT Q)w. Since S is symmetric,
the Rayleigh quotient wT Sw/∥w∥2
2 lies in the union of Gershgorin disks [smin, smax], while ∥QT Q −
I6∥2 ≤∥QT Q −I6∥∞≤δ implies 1 −δ ≤wT (QT Q)w/∥w∥2
2 ≤1 + δ, yielding (14).
□
Note that in the truncation error budget for (12)–(13), because every Schur polynomial has non-
negative monomial coeﬀicients, each truncated tail satisfies 0 ≤∂2
uaF tail
n
, ∂ua∂ubF tail
n
≤tailm(F (2)
n ),
so by the mean-value theorem the divided difference of F tail
n
lies in [−tailm(F (2)
n ), tailm(F (2)
n )] (with
no factor of 2), and summing over n bounds the divided-difference remainder of (∂uaZ−∂ubZ)/(ua−
ub) directly by err(∂2
uZ), and that of (ua∂uaZ −ub∂ubZ)/(ua −ub) = 1
2(∂uaZ + ∂ubZ) + 1
2(ua +
ub)
∂uaZ−∂ubZ
ua−ub
by err(∂uZ) + 1
2(ua + ub) err(∂2
uZ), both free of any 1/(ua −ub) denominator.
4. Jensen Exponential-Tilting Box Enclosures and Wv16 Assembly
To certify uniform bounds on λmin(H(J)), λmax(H(J)), gabs(J) := ∥EµJ[U]∥op = maxa |ga(J)|,
and the centered deviation gdev(J) := ∥EµJ[U] −µrefJ∥op across every point of a 4-dimensional
singular-value box B = [x1l, x1h]×[x2l, x2h]×[x3l, x3h]×[ϕm −∆ϕ, ϕm +∆ϕ] from a single midpoint
evaluation at J0 = diag(x1m, x2m, x3meiϕm), naive Holley–Stroock perturbation [7] loses a factor
e±2ρ where ρ is the trace-norm radius. The following Jensen tilting theorem cuts that exponent by
more than 31%.
Theorem 4.1 (Jensen Exponential-Tilting Box Enclosure). Let J0 = diag(x1m, x2m, x3meiϕm) be
the midpoint of a box B having half-widths ∆x1, ∆x2, ∆x3, ∆ϕ, and set
ρ := ∆x1 + ∆x2 + ∆x3 + x3m∆ϕ,
dHS :=
q
∆x2
1 + ∆x2
2 + (∆x3 + x3m∆ϕ)2.
(17)
Suppose at the center J0 we have certified λmin(H(J0)) ≥λ0,−, λmax(H(J0)) ≤λ0,+, ∥EµJ0[U]∥op ≤
g0, and ∥EµJ0[U] −µrefJ0∥op ≤gdev,0. Then for every J ∈B:
λmax(H(J)) ≤λ+ := min
3, e(1+g0)ρ λ0,+

,
(18)
∥EµJ[U]∥op ≤g+ := min
1, g0 + λ+dHS

,
(19)
λmin(H(J)) ≥λ−:= e−(1+g+)ρ λ0,−,
(20)
∥EµJ[U] −µrefJ∥op ≤gdev,0 + max
|λ+ −µref|, |µref −λ−|

dHS.
(21)
Proof. For any J = diag(x1, x2, x3eiϕ) ∈B, write x3eiϕ−x3meiϕm = (x3−x3m)eiϕ+x3m(eiϕ−eiϕm).
Because |eiϕ −eiϕm| = 2 sin(|ϕ −ϕm|/2) ≤∆ϕ, the triangle inequality gives ∥J −J0∥tr ≤ρ and
∥J −J0∥HS ≤dHS. Let h(U) := Re Tr((J −J0)U †); since ∥U∥op = 1, |h(U)| ≤∥J −J0∥tr ≤ρ
everywhere on SU(3).


ELEMENTARY-SYMMETRIC BBG/BRT COLLAPSE AND 4D D4 SU(3) WILSON MASS GAPS
7
Let v ∈M3(C) have ∥v∥HS = 1 and put f(U) := Re Tr(v†U). By variance minimization under
µJ and dµJ/dµJ0 = eh/EµJ0[eh],
⟨v, H(J)v⟩= VarµJ(f) ≤EµJ

(f −EµJ0[f])2
=
EµJ0

eh(f −EµJ0[f])2
EµJ0[eh]
.
In the numerator, eh ≤eρ. In the denominator, Jensen’s inequality gives
EµJ0[eh] ≥exp
EµJ0[h]

= exp
Re Tr((J −J0)EµJ0[U †])

≥exp
−∥EµJ0[U]∥op ∥J −J0∥tr

≥e−g0ρ.
Combining both bounds yields ⟨v, H(J)v⟩≤e(1+g0)ρ VarµJ0(f) ≤e(1+g0)ρ λ0,+, and since ∥U∥2
HS = 3
trivially gives VarµJ(f) ≤3, this proves (18).
Next, along the segment J(t) = J0 + t(J −J0) (t ∈[0, 1]), note that ∥J(t) −J0∥tr ≤tρ ≤ρ,
so (18) holds uniformly for every t ∈[0, 1]. For any unit vectors w1, w2 ∈C3, set v = w1w†
2 (so
∥v∥HS = 1 and Tr(v†U) = ⟨w1, Uw2⟩) and ψ(t) := Re ⟨w1, EµJ(t)[U]w2⟩. Differentiating in t gives
|ψ′(t)| =


⟨v, H(J(t))(J −J0)⟩


 ≤λ+ ∥v∥HS ∥J −J0∥HS ≤λ+dHS,
and integrating from 0 to 1 yields ∥EµJ[U] −EµJ0[U]∥op ≤λ+dHS, establishing (19) (together
with ∥EµJ[U]∥op ≤1). Replacing H(J(t)) by H(J(t)) −µrefI18, whose operator norm is at most
max(|λ+ −µref|, |µref −λ−|), identically yields (21).
Finally, reversing the roles of µJ0 and µJ (with perturbation −h, which still satisfies | −h| ≤ρ,
and Jensen bound EµJ[e−h] ≥exp(−∥EµJ[U]∥opρ) ≥e−g+ρ) gives, for every unit v,
λ0,−≤VarµJ0(f) ≤EµJ

e−h(f −EµJ[f])2
EµJ[e−h]
≤e(1+g+)ρ VarµJ(f) = e(1+g+)ρ⟨v, H(J)v⟩,
proving (20).
□
At β = 527/1000, we certify g7 := supD(R7) ∥EµJ[U]∥op ≤0.3649, so 1 + g7 ∈[1.3648, 1.3649],
cutting the box-enclosure exponent by 31.7% relative to Holley–Stroock (2ρ).
4.1. Upgraded Spectral Gap and Two-Moment Abel–Markov Wv16 Assembly. Once an
adaptive 3D branch-and-bound cover of the simplex {R8 ≥x1 ≥x2 ≥x3 ≥0} (paired with uniform
ϕ-subintervals on [0, π]) certifies the global bounds λmin ≥λ8,−, λmax ≤λ8,+, g7, and the 14-bin
Hilbert–Schmidt norm profiles of gdev(J7) and λmax −λmin, we plug them into the exact 3-block
Casimir-split spectral gap from [6] and the 16-link Wv16 Dobrushin–Shlosman assembly (stated
completely in Appendix A):
• With Rop := 8βg7, CHS := Rop/(2
√
3), CV := 4
3CHS, and the exact SU(3) Clebsch–Gordan
/ Casimir-split constants δ11 = CV /
√
3, β12 =
p
17/12 CV , a2 =
1
3(19 −
q
1 + 27
2 C2
V ),
β23 =
q
(31 +
√
385)/30 CV , a1 = 8/3−δ11, and a3 = 32/3−4
3Rop, the pure L = 1 spectral
gap λ1(ν1) and the full Wilson one-link gap λ1(β) ≥λ1(ν1) e−osc(Hrem) with osc(Hrem) ≤
12b2(λ8,+ −λ8,−) are certified directly.
• On 24 subintervals of [0, CHS], the exact 25/12 tilt polynomial bounds the L1 tilt factor
tiltL1 ≤1.3234 at β = 527/1000.
• A 14-bin two-moment Abel–Markov inequality on the 7-staple norm m7 :=
1
√
3∥P7
j=1 Sj∥HS
reduces the dominant R80 remainder by 3.0%–4.1% without introducing any extra simula-
tion or character expansion.


8
LLUÍS ERIKSSON
5. Certified Tables, Zero-Axiom Lean Kernel, and Verification
The standalone zero-float Python certifier certify_ym193.py (under code/) is AST-audited to
contain 0 floating-point literals, 0 float() calls, and 0 numpy, scipy, or math imports, using pure
Fraction arithmetic and outward-rounded mpmath.iv intervals (iv.dps=14, mp.dps=22). It cer-
tifies all 24 rows across Tables 1–3 in 521 s (certified_ym193.json, SHA-256 80f3f3ea…4c8dc4;
4/4 pytest checks pass in 0.13 s).
In addition, the standalone zero-import Lean 4.36.0 kernel lean/Core.lean compiles cleanly
under -DwarningAsError=true with 0 sorrys and prints does not depend on any axioms for
all five theorems:
(1) thm1_elem_sym_divided_diff_cancel: constructive proof of (8)–(9) over N;
(2) thm2_jacobi_trudi_h2_h3: exact Newton recurrences for h2 = e2
1 −e2 and h3 = e3
1 −
2e1e2 + e3;
(3) thm3_bbg_leading_coeffs: exact rational verification of F0(0) = 1, [e1]F0 = 1/3, F1(0) =
1/6, [e1]F1 = 1/24;
(4) thm4_su3_3blk_constants: exact integer identities verifying b2
12 = 17/12, b2
23 polynomial
(30b2
23 −31)2 = 385, and the 25/12 tilt coeﬀicient;
(5) thm5_beta527_benchmark_ratios: exact integer inequalities confirming 527/1000 > 2.81×
(3/16) and 527/1000 > 1.566 × (336357/106).
As in [6], the Lean kernel formalizes these five algebraic and rational identities, while the new
analytic theorems (Theorems 2.1, 3.1, and 4.1) are proved in Sections 2–4, the spectral-gap, 25/12
tilt, and Wv16 block-weight inequalities summarized in Appendix A are imported from the published
companion paper [6], and all numerical bounds are certified in outward-rounded interval arithmetic
by certify_ym193.py.
Table 1. Exact BBG/BRT elementary-symmetric invariants, singular-value colli-
sion audits (ua −ub = 0), analytic truncation tails, and β = 527/1000 diagnostics
(8/8 rows verbatim from certified_ym193.json).
Row Category
Invariant
Certified Bound
Note
1
Exact BBG Taylor coeffs
F0(0), [e1]F0, F1(0), [e1]F1 1, 1/3, 1/6, 1/24
Exact Jacobi–Trudi (Lean Thm 3)
2
Collision x=(1, 1, 1), ϕ=0
α01 (ua −ub = 0)
[0.159471, 0.160497]
Zero div.-diff. blowup (Lean Thm 1)
3
Collision x=( 4
3 , 4
3 , 4
3 ), ϕ= π
3
18 × 18 eig [λmin, λmax]
[0.065742, 0.243510]
α01 ∈[0.1552, 0.1566], |β01|≤0.0532
4
Tail m > 8 or deg > 8
tailm(F0) at β=527/1000
[0, 7.95 × 10−8]
Outward-rounded Schur tail
5
Tail n > 4 harmonics
tailn(Z) at β=527/1000
[0, 9.55 × 10−9]
All |n| ≥5 det modes enclosed
6
Jensen exponential tilt
Exponent factor 1 + g7
[1.3648, 1.3649]
> 31% smaller than 2ρ HS
7
Upgraded 3-blk gap
(λ1(β)≥, λ1(ν1)≥)
(1.910624, 2.172858) osc(Hrem)≤0.1287, tiltL1 ≤1.3234
8
2-moment Abel–Markov
R80,AM/R80,worst
[0.9585, 0.9702]
R80,AM ≤0.02539 vs. 0.02617


ELEMENTARY-SYMMETRIC BBG/BRT COLLAPSE AND 4D D4 SU(3) WILSON MASS GAPS
9
Table 2. Certified 4D D4 SU(3) Wilson infinite-volume mass-gap frontier from
β = 1/3 to β = 527/1000 (8/8 rows verbatim from certified_ym193.json; Row 8
uses a finer 360-evaluation adaptive mesh than Row 7, explaining its slightly sharper
αWv16).
Row
β (exact)
β/βBE
β/βC0
λ1(ν1)≥
λ1(β)≥
α1link ≤
αWv16 ≤
mDS ≥
1
1/3
1.7777
0.9910
2.5036
2.4089
0.3533
0.158533
0.920897
2
2/5
2.1333
1.1892
2.4013
2.2460
0.6180
0.329648
0.554865
3
9/20
2.3999
1.3378
2.3257
2.1193
0.8715
0.531299
0.316215
4
6059/12500
2.5851
1.4410
2.2450
2.0016
1.1128
0.769890
0.130754
5
1/2
2.6666
1.4865
2.2136
1.9607
1.1952
0.852725
0.079659
6
51/100
2.7199
1.5162
2.2002
1.9415
1.2406
0.906926
0.048847
7
13/25
2.7733
1.5459
2.1782
1.9145
1.2961
0.972485
0.013950
8
527/1000
2.8106
1.5667
2.1728
1.9106
1.2991
0.969594
0.015439
Table 3. Certified 18 × 18 one-link covariance spectrum [λ8,−, λ8,+], 7-staple mag-
netization g7, Wv16 block budget (4M3 +6M2 +4U1 = αWv16), and adaptive simplex
mesh statistics (8/8 rows verbatim from certified_ym193.json).
Row
β (exact)
λ8,−≥
λ8,+ ≤
g7 ≤
4M3 ≤
6M2 ≤
4U1 ≤
Leaves
u-evals / ϕ-evals
1
1/3
0.0687
0.3292
0.2342
0.1139
0.0330
0.0118
43
51/281
2
2/5
0.0565
0.3700
0.2947
0.2392
0.0669
0.0237
48
61/365
3
9/20
0.0487
0.3930
0.3208
0.3844
0.1087
0.0383
58
81/534
4
6059/12500
0.0447
0.4112
0.3517
0.5550
0.1592
0.0558
68
101/675
5
1/2
0.0432
0.4073
0.3603
0.6104
0.1796
0.0628
87
140/985
6
51/100
0.0425
0.4034
0.3611
0.6484
0.1916
0.0670
104
180/1265
7
13/25
0.0425
0.4005
0.3668
0.6930
0.2072
0.0724
133
240/1771
8
527/1000
0.0431
0.3905
0.3649
0.6890
0.2081
0.0727
188
360/2695
β
αWv16(β)
0.33
0.40
0.45
0.50
0.55
0.2
0.4
0.6
0.8
1.0
DS threshold αWv16 = 1
Color-0 BE
Prior wall
Certified αWv16
0.527
β
mDS(β)
0.33
0.40
0.45
0.50
0.55
0.2
0.4
0.6
0.8
1.0
Certified mDS ≥−1
2 ln αWv16
0.0154 > 0 (0.527)
Figure 1. Certified 4D D4 SU(3) Wilson contraction αWv16(β) < 1 (left) and
strictly positive infinite-volume mass gap mDS(β) > 0 (right) across Table 2, ex-
tending smoothly past Color-0 Bakry–Émery (βC0 = 0.336357), the prior character-
expansion wall (β = 6059/12500), and β = 1/2 to β = 527/1000.


10
LLUÍS ERIKSSON
Appendix A. Complete Wv16 Dobrushin–Shlosman Assembly Formulas
For reproducibility of Tables 2–3, we record every equation evaluated in certify_ym193.py from
the box-certified bounds (λ8,−, λ8,+, g7) and the adaptive leaf list L, where each leaf L ∈L covers
a box [x1l, x1h] × [x2l, x2h] × [x3l, x3h] inside {R8 ≥x1 ≥x2 ≥x3 ≥0} and stores certified bounds
λ−(L), λ+(L), gdev(L) at reference slope µref = 172/1000. The 3-block Casimir-split spectral gap,
25/12 tilt polynomial, one-link interdependence weights, and Wv16 orbit bounds below are imported
from the published companion paper [6].
A.1. Spectral Gap and 25/12 Exponential Tilt. With b = β/3, set µopt := 1
2(λ8,−+ λ8,+),
∆8 := 1
2(λ8,+ −λ8,−), εshift := |µopt −µref|, Rop := 8βg7, CHS := Rop/(2
√
3), and CV := 4
3CHS.
The pure L = 1 3-block Casimir-split spectral gap is [6]
a1 = 8
3 −CV
√
3,
a2 =
19 −
q
1 + 27
2 C2
V
3
,
a3 = 32
3 −4
3Rop,
β12 =
r
17
12 CV ,
β23 =
s
31 +
√
385
30
CV ,
a2,eﬀ= a2 −
β2
23
a3 −a1
,
λ1(ν1) = 1
2

a1 + a2,eﬀ−
q
(a2,eﬀ−a1)2 + 4β2
12

,
and with osc(Hrem) ≤12b2(λ8,+−λ8,−) (from integrating λmax−λmin along the quadratic remainder
Hrem of the 8-staple interaction), λ1(β) ≥λ1(ν1)e−osc(Hrem). Covering s ∈[0, CHS] by 24 uniform
subintervals [sk, sk+1], setting Rs := min(Rop, 2
√
3 sk+1), Zs,−:= max
1, 1 + 1
3s2
k −
1
9
√
3s3
k+1

, and
ψ2(Rs) := (eRs −1 −Rs)/R2
s, the L1 tilt factor satisfies
tiltL1 ≤
s
eosc(Hrem)
max
0≤k<24
min
eRs, 1 + sk+1/
√
3 + 25
12ψ2(Rs)s2
k+1

Zs,−
.
A.2.
One-Link Interdependence and Two-Moment Abel–Markov Profiles. Define the
one-link interaction parameters
σlead := tiltL1 b2µopt
√
6 ,
σR42 := b2√
3 ∆8,
σdiﬀ:= σlead + σR42,
σsame := tiltL1 bg7
√
6 + σR42,
(cs, cd, clead, cR42) :=
1
√λ1
(σsame, σdiﬀ, σlead, σR42),
so α1link = 8cs + 112cd, αint = 4cs + 28cd, and CSB := 4/
p
λ1(1 −αint). The staple magnetization
parameter µop and second-moment overlap z2,µ satisfy
µop ≤min

1, 4
√
3 σsame, CHS tiltL1
√
6
+ 3
8
r
2
3 8
√
8 σR42

,
z2,µ ≤min

1, tilt2
L1
18

,
giving exact moment bounds on m7 :=
1
√
3∥P7
j=1 Sj∥HS:
E[m2
7] ≤7 + 42µop,
E[m4
7] ≤49 + 588µop + 84z2,µ + 1680µop√z2,µ.
For k = 1, . . . , 14, put mk := 7k/14, r7,k := b
√
3 mk, and r8,k := b
√
3(mk + 1). Define the 7-staple
leaf subset L7(k) := {L ∈L : x1l ≤R7 and
q
x2
1l + x2
2l + x2
3l ≤r7,k} and the 8-staple leaf subset
L8(k) := {L ∈L :
q
x2
1l + x2
2l + x2
3l ≤r8,k} (with no x1l ≤R7 cutoff on L8(k), since J8 spans up to


ELEMENTARY-SYMMETRIC BBG/BRT COLLAPSE AND 4D D4 SU(3) WILSON MASS GAPS
11
x1 ≤R8). Form non-decreasing upper profiles FR80(mk) and FR42(mk) via
gdev,k :=
max
L∈L7(k) gdev(L) + εshift min(R7, r7,k),
∆k :=
max
L∈L8(k) max
|λ+(L) −µopt|, |µopt −λ−(L)|

,
FR42(mk) := b2√
3 ∆k,
FR80(mk) := tiltL1 b
√
6 gdev,k + FR42(mk).
For any non-decreasing profile F(mk), Abel summation and Markov’s inequality yield
p
E[F(m7)2] ≤min

F(m14),
v
u
u
tF(m1)2 +
13
X
k=1
F(mk+1)2 −F(mk)2
min

1, E[m2
7]
m2
k
, E[m4
7]
m4
k


,
defining σR80,AM and cR42,AM :=
p
E[FR42(m7)2]/√λ1.
A.3. Wv16 Block Contraction. Set f21,R := min(2, 1 + 6cs), f21,L := min(µop, 6cs), κ := (1 −
αint)−1, and
w21 := min
(1 + f21,L)clead + f21,RcR42, 2cd

.
The three Wv16 boundary orbit costs are
U1 = w21 κ,
M2 = min
(
p
2 + 2µop + 2f21,L)clead + 2f21,RcR42

κ, 2w21κ

,
M3,lead =
p
16 + 84µop + 7µop + 3f21,L

cleadκ,
M3,21 = 3f21,RcR42κ,
M3 = min

M3,lead + CSB σR80,AM + M3,21,
M3,lead +
 σR80,AM
√λ1
+ 7cR42,AM

κ + M3,21, (cs + 7cd + 3w21)κ

,
and the total 16-link Wv16 contraction is αWv16 = 4M3 + 6M2 + 4U1.
Whenever αWv16 < 1,
Dobrushin–Shlosman theory [5] yields exponential decay of correlations with mass gap mDS ≥
−1
2 ln αWv16 (the factor 1/2 reflecting the diameter 2 of the Wv16 star block in D4 link-graph
distance).
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics, vol. 1123, Springer, 1985, pp. 177–206.
2. A. B. Balantekin, Character expansions, Itzykson–Zuber integrals, and the QCD partition function, Physical
Review D 62 (2000), no. 8, 085017.
3. Itzhak Bars and Frederic Green, Complete integration of U(n) lattice gauge theory in a large-n limit, Physical
Review D 20 (1979), no. 12, 3311–3330.
4. Richard C. Brower, Paolo Rossi, and Chung-I Tan, The external field problem for QCD, Nuclear Physics B 190
(1981), no. 4, 699–718.
5. R. L. Dobrushin and S. B. Shlosman, Completely analytical Gibbs fields, Statistical Physics and Dynamical
Systems 10 (1985), 371–403.
6. Lluís Eriksson, Exact Peter–Weyl spectral-gap decomposition, Casimir-split Lichnerowicz Hessian bounds, and
Jensen tilt certification for four-dimensional d4 SU(3) lattice Yang–Mills mass gaps, Autonomous Research
Registry, https://airr.science/papers/ARR-2026-7EYWQ171AR8T5AZH/, 2026.
7. Richard Holley and Daniel W. Stroock, Logarithmic Sobolev inequalities and stochastic Ising models, Journal of
Statistical Physics 46 (1987), no. 5–6, 1159–1194.
8. Roger A. Horn and Charles R. Johnson, Matrix analysis, 2nd ed., Cambridge University Press, 2013.
9. Konrad Osterwalder and Erhard Seiler, Gauge field theories on a lattice, Annals of Physics 110 (1978), no. 2,
440–471.
10. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
