# Non-Asymptotic Preconditioned Krylov, Accretive GMRES, Power-Iterated Nyström, and Deflated Lanczos Envelopes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3AZXA0XS968V7BNF/](https://airr.science/papers/ARR-2026-3AZXA0XS968V7BNF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3AZXA0XS968V7BNF/ARR-2026-3AZXA0XS968V7BNF-v1.pdf](https://airr.science/papers/ARR-2026-3AZXA0XS968V7BNF/ARR-2026-3AZXA0XS968V7BNF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3AZXA0XS968V7BNF` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Numerical analysis, Linear algebra
- **Keywords:** preconditioned conjugate gradient, Loewner perturbation, accretive GMRES, power-iterated Nystrom, deflated Lanczos, numerical linear algebra
- **AIRR-RATING-1.4 Screening:** 3.55/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24662194](https://doi.org/10.5281/zenodo.24662194) · **ARK:** [ark:/77985/a1arr20263azxa0xs968v7bnf.v1](https://n2t.net/ark:/77985/a1arr20263azxa0xs968v7bnf.v1)

## How to Cite

> Lluis Eriksson (2026). Non-Asymptotic Preconditioned Krylov, Accretive GMRES, Power-Iterated Nyström, and Deflated Lanczos Envelopes. AIRR.SCIENCE, ARR-2026-3AZXA0XS968V7BNF (v1). https://airr.science/papers/ARR-2026-3AZXA0XS968V7BNF/ https://doi.org/10.5281/zenodo.24662194

```bibtex
@article{arr_2026_3azxa0xs968v7bnf,
  author  = {Lluis Eriksson},
  title   = {{Non-Asymptotic Preconditioned Krylov, Accretive GMRES, Power-Iterated Nyström, and Deflated Lanczos Envelopes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3AZXA0XS968V7BNF (v1)},
  url     = {https://airr.science/papers/ARR-2026-3AZXA0XS968V7BNF/},
  doi     = {10.5281/zenodo.24662194},
}
```

## Abstract

We establish four self-contained, explicit, non-asymptotic quantitative theorems unifying preconditioned Krylov linear solvers, non-normal GMRES, randomized Nyström low-rank approximation, and symmetric Lanczos eigensolvers. First, for SPD systems A x = f with a perturbed SPD preconditioner M_tilde = M + Delta M of relative Loewner error delta < 1, we prove the sharp, attainable two-sided condition-number sandwich max(1, ((1-delta)/(1+delta)) kappa) <= kappa_tilde <= ((1+delta)/(1-delta)) kappa, a finite-step two-sided outlier-deflated Chebyshev conjugate-gradient (CG) error ceiling (including degenerate bulk spectra a = b), and its explicit perturbed-preconditioner transfer. Second, for strictly accretive non-normal matrices A = H + i S (H > 0, S = S^*), we derive the exact Hermitian-inverse identity H(A^{-1}) = H^{-1/2}(I + B^2)^{-1} H^{-1/2} (B:= H^{-1/2} S H^{-1/2}), obtaining the sharp k-step GMRES contraction ||r_k||_2 <= (1 - alpha gamma)^{k/2} ||r_0||_2 alongside a strictly contractive imaginary-axis Chebyshev ceiling Phi_k(sigma) < 1 for H^{-1/2}-preconditioned GMRES. Third, for q-step power-iterated Nyström approximations of PSD matrices, we construct an exact (n-k)x(n-k) reduced-residual operator R_q yielding a two-regime saturating spectral ceiling finite as ||G||_2 -> infinity and an exact Gaussian spectral-moment trace expectation E[tr(A - A_hat_q)] <= tr(Lambda_2) + (p-1)^{-1} tr(Lambda_2^{2q+1}) tr(Lambda_1^{-2q}). Fourth, for symmetric Lanczos top Ritz pairs, we prove a saturating s-cluster deflated Kaniel-Paige-Saad envelope paired with exact attainable Bhatia-Davis and Temple-Kato residual-to-angle sandwiches.

## Full Text

Non-Asymptotic Preconditioned Krylov, Accretive GMRES,
Power-Iterated Nystr¨om, and Deflated Lanczos Envelopes
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
November 29, 2026
Abstract
We establish four self-contained, explicit, non-asymptotic quantitative theorems unifying
preconditioned Krylov linear solvers, non-normal GMRES, randomized Nystr¨om low-rank
approximation, and symmetric Lanczos eigensolvers. First, for symmetric positive definite
(SPD) systems Ax = f paired with a perturbed SPD preconditioner f
M = M + ∆M of
relative Loewner error δ := ∥M −1/2∆MM −1/2∥2 < 1, we prove the sharp, attainable two-
sided condition-number sandwich max
1, 1−δ
1+δ κ

≤eκ ≤1+δ
1−δκ, a finite-step two-sided outlier-
deflated Chebyshev conjugate-gradient (CG) error ceiling valid across arbitrary upper and
lower spectral outliers (including degenerate bulk spectra a = b), and its explicit perturbed-
preconditioner transfer (Theorem 2.1). Second, for strictly accretive non-normal matrices
A = H + iS (H ≻0, S = S∗), we establish the exact Hermitian-inverse identity H(A−1) =
H−1/2(I + B2)−1H−1/2 with B := H−1/2SH−1/2 (σ := ∥B∥2), deriving the sharp k-step
GMRES contraction ∥rk∥2 ≤(1 −αγ)k/2∥r0∥2 that uniformly improves upon Elman’s bound
(strictly whenever ker(H −αI) ∩ker(A∗A −∥A∥2
2I) = {0}, in particular for every non-scalar
SPD matrix), alongside a strictly contractive imaginary-axis Chebyshev ceiling Φk(σ) < 1
for H−1/2-preconditioned GMRES (Theorem 3.1). Third, for q-step power-iterated Nystr¨om
approximations bANys
q
of PSD matrices, we construct an exact (n −k) × (n −k) reduced-
residual operator Rq unitarily equivalent on its nonzero spectrum to the dominating residual,
yielding a two-regime saturating spectral ceiling that remains finite as the subspace tangent
∥G∥2 →∞and an exact Gaussian spectral-moment trace expectation E[tr(A −bANys
q
)] ≤
tr(Λ2) + (p −1)−1 tr(Λ2q+1
2
) tr(Λ−2q
1
) (Theorem 4.1). Fourth, for symmetric Lanczos top Ritz
pairs (θ(m)
1
, y(m)
1
), we prove a saturating s-cluster deflated Kaniel–Paige–Saad envelope bounded
by λ1 −λn even as c1 →0+, paired with exact attainable Bhatia–Davis lower and Temple–Kato
upper residual-to-angle sandwiches (Theorem 5.1). All four theorems, exact attainments, and
boundary regimes are deterministically verified in an MIT-licensed Python test suite.
1
Introduction and Scope
Iterative Krylov methods and randomized sketching algorithms are the foundational computational
primitives of large-scale numerical linear algebra [1, 2, 5]. Classical convergence analyses, however,
frequently suffer from four practical non-asymptotic deficiencies: (i) standard conjugate-gradient
(CG) Chebyshev envelopes deteriorate dramatically in the presence of even a handful of extreme
outliers and rarely quantify the effect of an inexact or perturbed preconditioner f
M = M + ∆M; (ii)
Elman’s classical non-normal GMRES contraction
p
1 −α2/∥A∥2
2 loses a full square in condition
number even on SPD matrices, while naive odd-degree Chebyshev polynomials on shifted imaginary
segments 1 + i[−σ, σ] exceed unity for large σ (already at k = 1 whenever σ > 1); (iii) deterministic
randomized Nystr¨om spectral ceilings of the form λk+1(1+η2q∥G∥2
2) diverge to +∞as the sketching
tangent ∥G∥2 grows, and classical gap-ratio trace bounds ignore the spectral decay of both head
and tail eigenvalues; and (iv) classical Kaniel–Paige–Saad (KPS) Ritz-value ceilings diverge as the
starting-vector overlap c1 →0+ and stall on tight top eigenvalue clusters.
1


In this work we resolve all four limitations in a unified, self-contained framework of four explicit,
non-asymptotic theorems (Sections 2–5) whose proofs require only elementary matrix congruences,
Chebyshev extremal identities, orthogonal-projection factorizations, and inverse-Wishart expecta-
tions. Every constant is explicit, every boundary and degenerate regime is treated without gaps,
and every theorem is verified computationally in Section 6 via a deterministic companion reposi-
tory (https://github.com/lluiseriksson/krylov-nystrom-preconditioning-geometry, tag
v1.0.0).
Notation. Throughout, Sn, Sn
+, and Sn
++ denote the real symmetric, symmetric positive semidefi-
nite (PSD), and symmetric positive definite (SPD) n × n matrices, with Loewner partial order
X ⪯Y iff Y −X ∈Sn
+. For A ∈Cn×n, A∗denotes the conjugate transpose, H(A) := 1
2(A + A∗) its
Hermitian part, and ∥A∥2 its spectral norm. For X ∈Rp×q, X+ is the Moore–Penrose pseudoinverse,
PX := X(X⊤X)+X⊤is the orthogonal projector onto range(X), and κ2(W) := λmax(W)/λmin(W)
for W ∈Sn
++. We write Td for the degree-d Chebyshev polynomial of the first kind (T0(x) = 1,
T1(x) = x, Td+1(x) = 2xTd(x) −Td−1(x)), adopting standard conventions Q
∅= 1 and 00 = 1.
2
Loewner Preconditioner Sandwiches and Deflated Chebyshev–
CG
Theorem 2.1 (Preconditioner Loewner Sandwich and Two-Sided Outlier-Deflated PCG). Let
A, M ∈Sn
++ (n ≥2), let f
M = M + ∆M ∈Sn
++ satisfy δ := ∥M−1/2∆MM−1/2∥2 ∈[0, 1), and
define W := M−1/2AM−1/2 and f
W := f
M−1/2Af
M−1/2 with eigenvalues λ1(W) ≥· · · ≥λn(W) > 0,
λ1(f
W) ≥· · · ≥λn(f
W) > 0, and condition numbers κ := κ2(W) and eκ := κ2(f
W).
(a) Sharp Two-Sided Spectral and Condition-Number Sandwich. For every i ∈{1, . . . , n},
λi(W)
1 + δ
≤λi(f
W) ≤λi(W)
1 −δ ,
max

1, 1 −δ
1 + δ κ

≤eκ ≤1 + δ
1 −δ κ.
(1)
For every δ ∈[0, 1), the upper condition-number bound is exactly attained for every κ ≥1, and
the lower bound is exactly attained whenever κ ≥1+δ
1−δ.
(b) Two-Sided Outlier-Deflated Chebyshev–CG Ceiling. Suppose the spectrum of W parti-
tions into m ≥0 upper outliers λ1 ≥· · · ≥λm > b, a bulk subset inside [a, b] with 0 < a ≤b,
and r ≥0 lower outliers 0 < µ1 ≤· · · ≤µr < a (with m + r < n). Let ρbulk :=
√
b/a−1
√
b/a+1 ∈[0, 1).
Then for every integer k ≥m + r and any right-hand side f ∈Rn and initial guess x0 ∈Rn,
the exact-arithmetic preconditioned CG error ek := xk −A−1f on (A, M) satisfies
∥ek∥A ≤


m
Y
j=1

1 −a
λj


 r
Y
i=1
 b
µi
−1
!
2 ρ k−m−r
bulk
1 + ρ 2(k−m−r)
bulk
∥e0∥A.
(2)
In particular, when a = b (ρbulk = 0), (2) holds at k = m + r (with 00 = 1) and gives exact
termination ∥ek∥A = 0 for all k ≥m + r + 1.
(c) Perturbed-Preconditioner Bulk Transfer. If, in addition to (b), λm > 1+δ
1−δb (when m ≥1)
and µr < 1−δ
1+δa (when r ≥1), then with ea :=
a
1+δ, eb :=
b
1−δ, and eρbulk :=
q
1+δ
1−δ
b
a−1
q
1+δ
1−δ
b
a+1, the
preconditioned CG error eek := exk −A−1f on (A, f
M) starting from the same initial iterate
ex0 = x0 (so ee0 = e0) satisfies for every k ≥m + r:
∥eek∥A ≤


m
Y
j=1

1 −1 −δ
1 + δ
a
λj


 r
Y
i=1
1 + δ
1 −δ
b
µi
−1
!
2 eρ k−m−r
bulk
1 + eρ 2(k−m−r)
bulk
∥e0∥A.
(3)
2


Proof. (a) By definition of δ = ∥M−1/2∆MM−1/2∥2 < 1, we have −δI ⪯M−1/2∆MM−1/2 ⪯δI.
Congruence by M1/2 yields (1 −δ)M ⪯f
M ⪯(1 + δ)M. Because matrix inversion is operator-
antitone on Sn
++, (1 + δ)−1M−1 ⪯f
M−1 ⪯(1 −δ)−1M−1. Congruence by A1/2 gives
(1 + δ)−1A1/2M−1A1/2 ⪯A1/2 f
M−1A1/2 ⪯(1 −δ)−1A1/2M−1A1/2.
Now W = M−1/2AM−1/2 is similar to M−1A, which is similar to A1/2M−1A1/2, so λi(W) =
λi(A1/2M−1A1/2) for every i, and identically λi(f
W) = λi(A1/2 f
M−1A1/2). Weyl’s monotonicity
theorem immediately yields the first inequality of (1). Dividing the i = 1 inequality by the i = n
inequality and noting eκ ≥1 gives the condition-number sandwich. For exact attainment for any
n ≥2, take A = diag(κ, 1, κIn−2) and M = In (so κ2(W) = κ):
 setting f
M = diag(1 −δ, 1 + δ, (1 + δ)In−2) gives eigenvalues
κ
1−δ ≥
κ
1+δ ≥
1
1+δ for f
W, hence
eκ = 1+δ
1−δκ for every κ ≥1;
 setting f
M = diag(1 + δ, 1 −δ, (1 + δ)In−2) gives eigenvalues
κ
1+δ (multiplicity n −1) and
1
1−δ
for f
W, so whenever κ ≥1+δ
1−δ we have
κ
1+δ ≥
1
1−δ and hence eκ = 1−δ
1+δκ.
(b) By the classical Krylov minimax optimality of exact-arithmetic preconditioned CG [1],
∥ek∥A ≤
min
p∈Pk
p(0)=1
max
λ∈spec(W) |p(λ)| ∥e0∥A.
Set d := k −m −r ≥0 and define the outlier-annihilating factor q(λ) := Qm
j=1(1 −λ/λj) Qr
i=1(1 −
λ/µi), which satisfies deg(q) = m + r, q(0) = 1, and q(λj) = q(µi) = 0 for all outliers. For every
λ ∈[a, b]:
 each upper outlier λj > b satisfies 0 < 1−b/λj ≤1−λ/λj ≤1−a/λj < 1, so |1−λ/λj| ≤1−a/λj;
 each lower outlier 0 < µi < a satisfies 1−λ/µi ≤1−a/µi < 0, so |1−λ/µi| = λ/µi−1 ≤b/µi−1.
If a < b, set pk(λ) := q(λ) Td

b+a−2λ
b−a

/Td

b+a
b−a

∈Pk. Then pk(0) = 1, pk vanishes at all m + r
outliers, and on [a, b] we have


 b+a−2λ
b−a


 ≤1 so |Td(b+a−2λ
b−a
)| ≤1. Writing c := b+a
b−a = 1+ρ2
bulk
2ρbulk > 1,
the standard identity Td(t+t−1
2
) = td+t−d
2
at t = ρ−1
bulk gives Td(c)−1 =
2ρd
bulk
1+ρ2d
bulk , proving (2). If a = b
(all bulk eigenvalues equal a), choosing pm+r = q yields (2) for d = 0, while pk(λ) = q(λ)(1 −λ/a)
vanishes on the entire spectrum of W for every d ≥1, giving ∥ek∥A = 0.
(c) By (a), every bulk eigenvalue of f
W lies in [ea,eb] = [ a
1+δ,
b
1−δ], every perturbed upper
outlier satisfies eλj ∈[ λj
1+δ, λj
1−δ] (hence eλm ≥λm
1+δ > eb), and every perturbed lower outlier satisfies
eµi ∈[ µi
1+δ, µi
1−δ] (hence eµr ≤
µr
1−δ < ea). Applying (b) to f
W and bounding 1 −ea/eλj ≤1 −a/(1+δ)
λj/(1−δ) =
1 −1−δ
1+δ
a
λj and eb/eµi −1 ≤
b/(1−δ)
µi/(1+δ) −1 = 1+δ
1−δ
b
µi −1 establishes (3).
Remark 2.2. Every upper outlier λj > b contributes a strict bonus factor 1 −a/λj < 1 in (2) after
m iterations, whereas lower outliers incur the quantitative amplification b/µi −1. In contrast to
textbook 2ρk bounds using the full condition number κ = λ1/µ1, (2)–(3) predict the exact finite-k
superlinear knee even under inexact preconditioning.
3
Exact Hermitian-Inverse Identity and Sharp Accretive GMRES
Theorem 3.1 (Hermitian-Inverse Identity, Sharp Accretive GMRES, and Imaginary Chebyshev).
Let A ∈Cn×n be strictly accretive: H := 1
2(A + A∗) ≻0 and S := 1
2i(A −A∗) = S∗, so A = H + iS.
Define α := λmin(H) > 0, µmax := λmax(H), κH := µmax/α, B := H−1/2SH−1/2, σ := ∥B∥2 ≥0,
and γ := λmin(H(A−1)).
3


(a) Exact Hermitian-Inverse Representation. The matrix A is nonsingular and satisfies the
exact identity
H(A−1) = 1
2
A−1 + A−∗
= H−1/2I + B2−1H−1/2 ≻0,
(4)
together with the explicit two-sided spectrum bracket
max

α
∥A∥2
2
,
1
µmax(1 + σ2)

≤γ ≤1
α.
(5)
(b) Sharp Non-Normal GMRES Contraction Dominating Elman. For every integer
k ≥0, the k-step GMRES residual rk = b −Axk on Ax = b satisfies
∥rk∥2 ≤∥I−γA∥k
2 ∥r0∥2 ≤(1−αγ)k/2 ∥r0∥2 ≤min
 s
1 −
α2
∥A∥2
2
,
s
1 −
1
κH(1 + σ2)
!k
∥r0∥2.
(6)
(c) Strictly Contractive H−1/2-Preconditioned Imaginary-Axis Chebyshev Envelope.
Let bA := H−1/2AH−1/2 = I + iB, and let brk be the k-step GMRES residual for bAbx = H−1/2b
initialized at bx0 = H1/2x0 (so br0 = H−1/2r0). With ρσ :=
σ
1+
√
1+σ2 ∈[0, 1) and
Φk(σ) :=















1,
k = 0,
2 ρ k
σ
1 + ρ 2k
σ
,
k ≥2 even,
min
 
2 ρ k
σ
1 −ρ 2k
σ
,
σ
√
1 + σ2
2 ρ k−1
σ
1 + ρ 2(k−1)
σ
!
,
k ≥1 odd
(7)
(understood as Φk(0) = 0 for all k ≥1), we have Φk(σ) < 1 for every k ≥1 and σ ≥0, and
∥brk∥2 ≤Φk(σ) ∥br0∥2,
∥b −AH−1/2bxk∥2 ≤√κH Φk(σ) ∥r0∥2.
(8)
Proof. (a) Write A = H1/2(I + iB)H1/2. Because B = B∗has purely real eigenvalues, every
eigenvalue of I+iB has real part 1, so I+iB and A are invertible with A−1 = H−1/2(I+iB)−1H−1/2.
Since (I + iB)−1 and (I −iB)−1 commute,
(I + iB)−1 + (I −iB)−1 = (I + iB)−1
(I −iB) + (I + iB)

(I −iB)−1 = 2(I + B2)−1,
and congruence by H−1/2 gives (4). Since 0 ⪯B2 ⪯σ2I, we have (1 + σ2)−1I ⪯(I + B2)−1 ⪯I,
so congruence by H−1/2 yields µ−1
max(1 + σ2)−1I ⪯H(A−1) ⪯α−1I, proving
1
µmax(1+σ2) ≤γ ≤1
α.
Furthermore, for any unit vector u ∈Cn, letting v = A−1u gives ⟨u, H(A−1)u⟩= Re⟨u, A−1u⟩=
Re⟨Av, v⟩≥α∥v∥2
2 ≥α∥A∥−2
2 ∥Av∥2
2 = α∥A∥−2
2 , establishing γ ≥α/∥A∥2
2 and hence (5); by
compactness of the unit sphere, equality γ = α/∥A∥2
2 holds if and only if some nonzero vector v
attains both ⟨v, Hv⟩= α∥v∥2
2 and ∥Av∥2 = ∥A∥2∥v∥2, i.e. ker(H −αI) ∩ker(A∗A −∥A∥2
2I) ̸= {0}.
(b) For any unit vector v ∈Cn, write w = Av; then Re⟨v, Av⟩= Re⟨A−1w, w⟩= ⟨w, H(A−1)w⟩≥
γ∥Av∥2
2, while also Re⟨v, Av⟩= ⟨v, Hv⟩≥α. Splitting the cross term equally gives
∥(I −γA)v∥2
2 = 1 −γ Re⟨v, Av⟩−γ Re⟨v, Av⟩+γ2∥Av∥2
2 ≤1 −αγ −γ2∥Av∥2
2 + γ2∥Av∥2
2 = 1 −αγ.
Note that αγ ≤1 by (5), so ∥I −γA∥2 ≤√1 −αγ (with 00 = 1 at k = 0 if αγ = 1, i.e.,
A = αI). Choosing the admissible polynomial pk(z) = (1 −γz)k (pk(0) = 1) in the GMRES
optimality ∥rk∥2 = minp∈Pk, p(0)=1 ∥p(A)r0∥2 gives ∥rk∥2 ≤∥(I −γA)kr0∥2 ≤∥I −γA∥k
2∥r0∥2 ≤
(1 −αγ)k/2∥r0∥2, and substituting (5) yields (6).
4


(c) If σ = 0, then bA = I and p1(z) = 1 −z yields brk = 0 for all k ≥1. Assume σ > 0.
Because bA = I + iB is normal with eigenvalues {1 + iνj}n
j=1 ⊂{1 + iν : ν ∈[−σ, σ]}, any
polynomial p ∈Pk with p(0) = 1 gives ∥brk∥2 ≤maxν∈[−σ,σ] |p(1 + iν)| ∥br0∥2. For any d ≥0, define
qd(z) := Td
 z−1
iσ

/Td(i/σ) ∈Pd. Observe that qd(0) = 1 (since 0−1
iσ
= i/σ) and for z = 1 + iν
with ν ∈[−σ, σ], z−1
iσ
= ν/σ ∈[−1, 1], so |Td(ν/σ)| ≤1. Moreover, with w := i/ρσ, we have
1
2(w + w−1) = i
2(ρ−1
σ
−ρσ) = i/σ (since ρ−1
σ
−ρσ = 1+
√
1+σ2
σ
−
√
1+σ2−1
σ
= 2
σ), hence
|Td(i/σ)| = 1
2


idρ−d
σ
+ (−i)dρd
σ


 = ρ−d
σ
+ (−1)dρd
σ
2
=⇒
1
|Td(i/σ)| =
2 ρd
σ
1 + (−1)dρ2d
σ
.
For even k ≥2, taking p = qk gives Φk(σ) =
2ρk
σ
1+ρ2k
σ
< 1 directly (since (1 −ρk
σ)2 > 0). For odd
k ≥1, the first branch of (7) comes from p = qk; however, when σ > 1, q1 can exceed 1. To
obtain the second branch, form the degree-k polynomial palt
k (z) :=
1 −
z
1+σ2

qk−1(z) (satisfying
palt
k (0) = 1 and k −1 even). For every ν ∈[−σ, σ],


1 −1 + iν
1 + σ2


2
= σ4 + ν2
(1 + σ2)2 ≤
σ4 + σ2
(1 + σ2)2 =
σ2
1 + σ2 < 1,
so |palt
k (1+iν)| ≤
σ
√
1+σ2
2ρk−1
σ
1+ρ2(k−1)
σ
< 1. Taking the smaller of the two valid degree-k test polynomials
proves the first bound of (8). Finally, b−AH−1/2bxk = H1/2brk and br0 = H−1/2r0 give ∥H1/2brk∥2 ≤
∥H1/2∥2∥H−1/2∥2Φk(σ)∥r0∥2 = √κH Φk(σ)∥r0∥2.
Remark 3.2. On SPD matrices (S = 0, σ = 0), Elman’s bound gives
√
1 −κ−2 while (6)
achieves
√
1 −κ−1—a quadratic acceleration in κ—and for general non-normal A with σ > 1,
the hybrid odd-degree test polynomial palt
k
eliminates the vacuous |Tk(i/σ)|−1 > 1 failure of
raw imaginary-axis Chebyshev polynomials while preserving the optimal asymptotic rate ρσ (cf.
Freund–Ruscheweyh [4]).
4
Reduced-Residual Power-Iterated Nystr¨om Envelopes
Theorem 4.1 (Reduced-Residual Operator, Two-Regime Spectral Ceiling, and Gaussian Moment
Trace). Let A ∈Sn
+ have eigendecomposition A = U1Λ1U⊤
1 + U2Λ2U⊤
2 with eigenvalues λ1 ≥· · · ≥
λk > λk+1 ≥· · · ≥λn ≥0 (1 ≤k < n) and spectral gap ratio η := λk+1/λk ∈[0, 1). Let Ω∈Rn×ℓ
(ℓ≥k) be any test matrix such that Ω1 := U⊤
1 Ω∈Rk×ℓhas full row rank k, set Ω2 := U⊤
2 Ωand
G := Ω2Ω+
1 ∈R(n−k)×k. For any integer q ≥0, define Yq := AqΩand the q-step power-iterated
Nystr¨om approximation
bANys
q
:= (AYq)(Y ⊤
q AYq)+(AYq)⊤= A1/2PA1/2YqA1/2.
(a) Exact Reduced-Residual Operator Domination.
Define Fq := Λq+1/2
2
GΛ−(q+1/2)
1
∈
R(n−k)×k, Zq := U1 + U2Fq, and the (n −k) × (n −k) PSD matrix
Rq := (In−k + FqF ⊤
q )−1/2
Λ2 + Λq+1/2
2
GΛ−2q
1
G⊤Λq+1/2
2

(In−k + FqF ⊤
q )−1/2.
(9)
Then 0 ⪯A −bANys
q
⪯A1/2(In −PZq)A1/2, and the nonzero eigenvalues of A1/2(In −PZq)A1/2
coincide identically (with multiplicities) with those of Rq.
(b) Two-Regime Saturating Spectral Ceiling and Moment-Weighted Trace Ceiling. For
every q ≥0,
∥A −bANys
q
∥2 ≤λk+1 + min

λk+1 η2q ∥G∥2
2, λ1
η2q+1∥G∥2
2
1 + η2q+1∥G∥2
2

,
(10)
and
tr
A −bANys
q

≤tr(Λ2) + tr
Λ2q+1
2
GΛ−2q
1
G⊤
≤
1 + η2q∥G∥2
2

tr(Λ2).
(11)
5


(c) Exact Gaussian Power-Iterated Spectral-Moment Trace Expectation. If Ω∈Rn×ℓ
has i.i.d. N(0, 1) entries with oversampling p := ℓ−k ≥2, then Ω1 has full row rank k almost
surely and
E

tr
A −bANys
q

≤tr(Λ2) +
1
p −1 tr
Λ2q+1
2

tr
Λ−2q
1

≤

1 +
k
p −1 η2q

tr(Λ2).
(12)
Proof. (a) Let Bq := A1/2Yq = Aq+1/2Ω.
Then Bq(B⊤
q Bq)+B⊤
q
= PBq, so A1/2PBqA1/2 =
(AYq)(Y ⊤
q AYq)+(AYq)⊤= bANys
q
, and 0 ⪯In −PBq gives 0 ⪯A −bANys
q
.
Since Ω1 has full
row rank k, Ω1Ω+
1 = Ik and Λ1 > 0, so
BqΩ+
1 Λ−(q+1/2)
1
=
U1Λq+1/2
1
Ω1 + U2Λq+1/2
2
Ω2

Ω+
1 Λ−(q+1/2)
1
= U1 + U2Fq = Zq.
Hence range(Zq) ⊆range(Bq), which implies PZq ⪯PBq and therefore A −bANys
q
= A1/2(In −
PBq)A1/2 ⪯A1/2(In −PZq)A1/2. To compute In −PZq explicitly, set U := [U1 U2] (orthogonal)
and define the (n −k) × n matrix
Mq := (In−k + FqF ⊤
q )−1/2 
−Fq
In−k

U⊤.
Direct multiplication verifies MqM⊤
q = (In−k +FqF ⊤
q )−1/2(FqF ⊤
q +In−k)(In−k +FqF ⊤
q )−1/2 = In−k
and MqZq = (In−k+FqF ⊤
q )−1/2(−Fq+Fq) = 0. Since rank(Mq) = n−k = n−rank(Zq), the rows of
Mq form an orthonormal basis for range(Zq)⊥, whence In−PZq = M⊤
q Mq. Consequently, A1/2(In−
PZq)A1/2 = (MqA1/2)⊤(MqA1/2) has the exact same nonzero eigenvalues (with multiplicities) as
(MqA1/2)(MqA1/2)⊤= MqAM⊤
q = (In−k + FqF ⊤
q )−1/2FqΛ1F ⊤
q + Λ2

(In−k + FqF ⊤
q )−1/2.
Substituting FqΛ1F ⊤
q = Λq+1/2
2
GΛ−(q+1/2)
1
Λ1Λ−(q+1/2)
1
G⊤Λq+1/2
2
= Λq+1/2
2
GΛ−2q
1
G⊤Λq+1/2
2
gives
MqAM⊤
q = Rq.
(b) By (a), ∥A −bANys
q
∥2 ≤∥Rq∥2. Split Rq = T1 + T2 where T1 := (I + FqF ⊤
q )−1/2Λ2(I +
FqF ⊤
q )−1/2 and T2 := (I + FqF ⊤
q )−1/2FqΛ1F ⊤
q (I + FqF ⊤
q )−1/2. First, (I + FqF ⊤
q )−1 ⪯In−k implies
∥T1∥2 ≤∥Λ2∥2 = λk+1. For T2, we obtain two complementary ceilings:
(i) Dropping (I + FqF ⊤
q )−1/2 (which has spectral norm ≤1) yields ∥T2∥2 ≤∥Λq+1/2
2
GΛ−q
1 ∥2
2 ≤
λ2q+1
k+1 λ−2q
k
∥G∥2
2 = λk+1η2q∥G∥2
2.
(ii) Keeping (I + FqF ⊤
q )−1/2Fq, its singular values are si/
q
1 + s2
i where si are the singular values
of Fq, so ∥(I + FqF ⊤
q )−1/2Fq∥2
2 =
∥Fq∥2
2
1+∥Fq∥2
2 . Since ∥Fq∥2 ≤λq+1/2
k+1 λ−(q+1/2)
k
∥G∥2 = ηq+1/2∥G∥2
and t 7→
t
1+t is increasing on [0, ∞), ∥T2∥2 ≤λ1
∥Fq∥2
2
1+∥Fq∥2
2 ≤λ1
η2q+1∥G∥2
2
1+η2q+1∥G∥2
2 .
Combining ∥Rq∥2 ≤∥T1∥2 + ∥T2∥2 with the minimum of (i)–(ii) yields (10). For the trace (11),
since (I + FqF ⊤
q )−1 ⪯In−k and both summands inside (9) are PSD,
tr(A −bANys
q
) ≤tr(Rq) ≤tr(Λ2) + tr
Λq+1/2
2
GΛ−2q
1
G⊤Λq+1/2
2

= tr(Λ2) + tr
Λ2q+1
2
GΛ−2q
1
G⊤
.
Using Λ2q+1
2
⪯λ2q
k+1Λ2 and GΛ−2q
1
G⊤⪯λ−2q
k
∥G∥2
2In−k gives the second inequality of (11).
(c) By orthogonal invariance of the standard Gaussian ensemble, Ω1 = U⊤
1 Ω∈Rk×ℓand
Ω2 = U⊤
2 Ω∈R(n−k)×ℓare independent with i.i.d. N(0, 1) entries, and Ω1 has full row rank k
almost surely since ℓ= k + p > k. Conditioning on Ω1 and using EΩ2[Ω⊤
2 Λ2q+1
2
Ω2] = tr(Λ2q+1
2
)Iℓ,
Tonelli’s theorem on the non-negative trace yields
E

tr
Λ2q+1
2
Ω2Ω+
1 Λ−2q
1
(Ω+
1 )⊤Ω⊤
2

= tr(Λ2q+1
2
) E

tr
Λ−2q
1
(Ω1Ω⊤
1 )−1
.
Because Ω1Ω⊤
1 ∼Wk(Ik, ℓ) is Wishart with ℓ= k + p ≥k + 2 degrees of freedom, its inverse
Wishart expectation is E[(Ω1Ω⊤
1 )−1] =
1
ℓ−k−1Ik =
1
p−1Ik [5]. Substituting into (11) proves the first
inequality of (12); the second follows from tr(Λ2q+1
2
) ≤λ2q
k+1 tr(Λ2) and tr(Λ−2q
1
) ≤kλ−2q
k
.
6


Remark 4.2. Theorem 4.1 strictly strengthens both classical HMT/Nystr¨om deterministic spectral
bounds [5, 6] (via the saturating branch λ1
η2q+1∥G∥2
2
1+η2q+1∥G∥2
2 < λ1, which never diverges even for arbitrarily
poor sketches) and gap-ratio trace bounds (via the spectral-moment product tr(Λ2q+1
2
) tr(Λ−2q
1
),
which decays rapidly whenever either head or tail eigenvalues decay).
5
Saturating Deflated Lanczos and Residual-to-Angle Sandwiches
Theorem 5.1 (Deflated Kaniel–Paige–Saad and Bhatia–Davis / Temple–Kato Sandwiches). Let
A ∈Sn (n ≥2) have orthonormal eigenpairs {(λj, uj)}n
j=1 with λ1 ≥λ2 ≥· · · ≥λn and λ1 > λn.
Let v1 ∈Rn be a unit starting vector with c1 := |⟨u1, v1⟩| ∈(0, 1], and for 1 ≤m ≤n let (θ(m)
1
, y(m)
1
)
be the top m-step symmetric Lanczos Ritz pair (θ(m)
1
= max0̸=x∈Km(A,v1)
x⊤Ax
x⊤x , ∥y(m)
1
∥2 = 1) with
residual norm βm := ∥Ay(m)
1
−θ(m)
1
y(m)
1
∥2.
(a) Saturating s-Cluster Deflated Kaniel–Paige–Saad Envelope. Suppose for some s ∈
{1, . . . , n −1} that λ1 > λ2 ≥· · · ≥λs > λs+1 ≥· · · ≥λn (when s = 1, interpret λ1 > λ2 ≥
· · · ≥λn). Define Ks := Qs
j=2
λ1−λj
λj−λn (with K1 := 1). For every integer m ∈{s, . . . , n}:
 if λs+1 = λn, then for m = s the saturating bound (13) holds with T0 ≡1 (namely
0 ≤λ1 −θ(s)
1
≤
λ1−λn
1+
c2
1
1−c2
1
K2s
, understood as 0 if c1 = 1), while θ(m)
1
= λ1 identically whenever
m ≥s + 1;
 if λs+1 > λn, then setting γs := λ1−λs+1
λs+1−λn > 0,
0 ≤λ1 −θ(m)
1
≤
λ1 −λn
1 +
c2
1
1 −c2
1
K2s Tm−s(1 + 2γs)2
,
(13)
where the right-hand side is understood as 0 when c1 = 1.
(b) Exact Two-Sided Residual-to-Eigenvalue and Eigenvector-Angle Sandwiches. For
every m ∈{1, . . . , n},
β2
m
λ1 −λn
≤λ1 −θ(m)
1
,
and whenever θ(m)
1
> λn,
β2
m
θ(m)
1
−λn
≤λ1 −θ(m)
1
.
(14)
Moreover, whenever λ1 > λ2 and θ(m)
1
> λ2,
λ1 −θ(m)
1
≤
β2
m
θ(m)
1
−λ2
,
sin2∠
y(m)
1
, u1

≤λ1 −θ(m)
1
λ1 −λ2
≤
β2
m
(λ1 −λ2)(θ(m)
1
−λ2)
.
(15)
The sharper lower bound in (14) is attained whenever y(m)
1
∈span{u1, un} with θ(m)
1
> λn, and
both upper bounds in (15) are attained whenever y(m)
1
∈span{u1, u2} with θ(m)
1
> λ2.
Proof. (a) If c1 = 1, then v1 = ±u1 ∈Km(A, v1), so θ(m)
1
= λ1. Assume c1 ∈(0, 1) and write
v1 = Pn
j=1 αjuj with α2
1 = c2
1 and Pn
j=2 α2
j = 1 −c2
1. If λs+1 = λn: when m ≥s + 1, the
degree-s polynomial p(λ) = (λ −λn) Qs
j=2(λ −λj) vanishes at λ2, . . . , λn while p(λ1) ̸= 0, so
p(A)v1 = α1p(λ1)u1 ∈Km(A, v1) gives θ(m)
1
= λ1; when m = s, the degree-(s −1) polynomial
p(λ) = Qs
j=2(λ−λj) vanishes on λ2, . . . , λs and satisfies |p(λj)| = Qs
r=2(λr−λn) on λs+1 = · · · = λn,
so the Rayleigh-quotient calculation below with T0 ≡1 directly yields λ1 −θ(s)
1
≤
λ1−λn
1+
c2
1
1−c2
1
K2s
. Now
7


suppose λs+1 > λn and m ≥s, and define the degree-(m −1) polynomial
p(λ) :=


s
Y
j=2
(λ −λj)

Tm−s
2λ −λs+1 −λn
λs+1 −λn

.
Then x := p(A)v1 ∈Km(A, v1). Since 2λ1−λs+1−λn
λs+1−λn
= 1 + 2γs > 1, we have p(λ1) =
Qs
j=2(λ1 −
λj)

Tm−s(1 + 2γs) > 0, so x ̸= 0. Moreover, p(λj) = 0 for all j ∈{2, . . . , s}, while for every
j ∈{s + 1, . . . , n} we have λj ∈[λn, λs+1], giving |Tm−s(2λj−λs+1−λn
λs+1−λn
)| ≤1 and |λj −λr| =
λr −λj ≤λr −λn for each r ∈{2, . . . , s}. Hence |p(λj)| ≤Qs
r=2(λr −λn) for all j ≥s + 1, and
Wtail := Pn
j=s+1 α2
jp(λj)2 ≤(1 −c2
1) Qs
r=2(λr −λn)2. By Ritz maximality and λ1 −λj ≤λ1 −λn,
λ1 −θ(m)
1
≤λ1 −x⊤Ax
x⊤x =
Pn
j=s+1 α2
jp(λj)2(λ1 −λj)
c2
1p(λ1)2 + Wtail
≤
Wtail(λ1 −λn)
c2
1p(λ1)2 + Wtail
.
Because w 7→
w(λ1−λn)
c2
1p(λ1)2+w is non-decreasing on [0, ∞), substituting the upper bound on Wtail and
dividing numerator and denominator by (1 −c2
1) Qs
r=2(λr −λn)2 gives (13).
(b) Expand y(m)
1
= Pn
j=1 ζjuj with Pn
j=1 ζ2
j = 1, θ := θ(m)
1
= Pn
j=1 ζ2
j λj ∈[λn, λ1], and
β2
m = Pn
j=1 ζ2
j (λj −θ)2. For (14), the exact variance identity
(λ1 −θ)(θ −λn) −β2
m =
n
X
j=1
ζ2
j

(λ1 −θ)(θ −λn) −(λj −θ)2
=
n
X
j=1
ζ2
j (λ1 −λj)(λj −λn) ≥0
yields β2
m ≤(λ1 −θ)(θ −λn) ≤(λ1 −θ)(λ1 −λn), proving both inequalities in (14). In particular,
the sharper lower bound β2
m/(θ−λn) ≤λ1 −θ (when θ > λn) holds with equality iff ζj = 0 for every
j with λn < λj < λ1 (hence whenever y(m)
1
∈span{u1, un}), while the unconditional lower bound
β2
m/(λ1 −λn) ≤λ1 −θ holds with equality iff θ = λ1. For (15), observe that (λ1 −λj)(λ2 −λj) ≥0
for every j ∈{1, . . . , n} (zero whenever λj ∈{λ1, λ2}, and strictly positive whenever λj < λ2).
Expanding in λj −θ yields the exact identity
0 ≤
n
X
j=1
ζ2
j (λ1 −λj)(λ2 −λj) = (λ1 −θ)(λ2 −θ) + β2
m,
whence (λ1 −θ)(θ −λ2) ≤β2
m with equality iff ζj = 0 for every j with λj < λ2 (in particular,
whenever y(m)
1
∈span{u1, u2}). Dividing by θ −λ2 > 0 gives the Temple–Kato bound. Finally,
sin2 ∠(y(m)
1
, u1) = 1 −ζ2
1 = Pn
j=2 ζ2
j ≤
1
λ1−λ2
Pn
j=2 ζ2
j (λ1 −λj) =
λ1−θ
λ1−λ2 (with equality iff ζj = 0
for every j with λj < λ2), completing (15).
6
Computational Verification and Quantitative Benchmarks
All four theorems, boundary regimes (δ = 0, a = b, σ = 0, A = αI, exact rank-k matrices, c1 ≪1,
and exact 2D attainments), and both figures are verified deterministically in our MIT-licensed com-
panion repository (https://github.com/lluiseriksson/krylov-nystrom-preconditioning-geometry,
tag v1.0.0; pytest -q passes all 4 test modules in 1.26 s using fixed NumPy seeds 20261210–
20261215). Exact-arithmetic Krylov orthogonality is preserved in the verification scripts via full
reorthogonalization (to eliminate finite-precision Paige ghost eigenvalues in outlier spectra) and
SVD-projected Nystr¨om evaluation (to avoid squaring condition numbers in normal equations).
Table 1 summarizes the quantitative sharpness gains across all four theorems.
As illustrated in Figures 1 and 2, every empirical trajectory remains strictly within its certified
non-asymptotic envelope across all tested regimes. In particular, the exact Hermitian-inverse
identity (4) holds to 3.20 × 10−15, the reduced-residual spectrum equality of Theorem 4.1(a) holds
to 2.15 × 10−11, and in the ill-conditioned sketching regime (∥G∥2 = 3152) the saturating branch
of (10) produces 41.00 against the exact spectral residual 39.99, eliminating a 242,000× blow-up of
the unbounded bound.
8


Table 1: Quantitative verification across Theorems 2.1–5.1 (seeds 20261214–20261215, repo
v1.0.0).
Theorem
Regime / Parameters
Classical Baseline
New Theorem Ceiling
Empirical
Thm. 2.1(a)
n = 40, κ(W) = 450, δ = 0.20
—
eκ ∈[300.0, 675.0]
eκ = 453.11
Thm. 2.1(b)
PCG k = 14, m = 2, r = 1, [2, 8]
4.98 × 10−1
2.07 × 10−4 (2402×)
2.78 × 10−5
Thm. 2.1(c)
Perturbed PCG k = 14, δ = 0.20
4.98 × 10−1
4.09 × 10−3
4.45 × 10−5
Thm. 3.1(a–b)
n = 24, κH = 12, σ = 1.20
Elman 0.9966
√1 −αγ = 0.9624
0.9329
Thm. 3.1(c)
H−1/2-GMRES, k = 12
Elman 0.9602
Φ12(1.2) = 2.23 × 10−4
1.49 × 10−5
Thm. 4.1(b)
Nystr¨om q = 0, ∥G∥2 = 3152
9.94 × 106
41.00 (2.42 × 105×)
39.99
Thm. 4.1(c)
Gaussian q = 1, k = 5, p = 5
5.444 (gap)
4.638 (moment)
4.606 (E[tr R1])
Thm. 5.1(a–b)
Lanczos m = 8, c1 = 0.15, s = 2
4.447 (s = 1)
1.22 × 10−4 (3.63 × 104×)
2.18 × 10−5
0.0
2.5
5.0
7.5
10.0
12.5
15.0
17.5
Iteration k
10−7
10−6
10−5
10−4
10−3
10−2
10−1
100
Relative error ‖ek‖A/‖e0‖A
(a) Two-Sided Outlier-Deflated & Perturbed PCG
Standard Chebyshev (κ = 450)
Thm. 2.1(c) perturbed (δ = 0.20)
Thm. 2.1(b) deflated (m = 2, r = 1)
PCG empirical (
̃
M)
PCG empirical (M)
0
2
4
6
8
10
12
14
16
Iteration k
10−5
10−4
10−3
10−2
10−1
100
Relative residual ‖rk‖2/‖r0‖2
(b) Accretive GMRES & H−1/2 Imaginary Chebyshev
Elman (1 −α2/‖A‖2
2)k/2
Thm. 3.1(b) (1 −αγ)k/2
GMRES empirical (A)
Thm. 3.1(c) Φk(σ) (H−1/2-precond.)
H−1/2-GMRES empirical
Figure 1: (a) Theorem 2.1: two-sided outlier-deflated PCG (m = 2 upper outliers {180, 90}, r = 1
lower outlier 0.4, bulk [2, 8], n = 40) under exact M and perturbed f
M (δ = 0.20), tightening
the standard Chebyshev ceiling by > 2400× at k = 14. (b) Theorem 3.1: accretive non-normal
GMRES (n = 24, κH = 12, σ = 1.20, identity error 3.20 × 10−15), showing strict dominance of
(1 −αγ)k/2 over Elman and four-order-of-magnitude acceleration of H−1/2-preconditioned GMRES
bounded by Φk(σ).
9


0
1
2
3
Power iterations q
0
2
4
6
8
10
Trace residual
(a) Power-Iterated Nyström Trace Hierarchy (100 draws)
Gap-ratio (1 +
k
p −1η2q)tr(Λ2)
Thm. 4.1(c) spectral-moment ceiling
Empirical [tr(Rq)] (Thm. 4.1(a))
Optimal rank-k tail tr(Λ2)
Empirical [tr(A −
̂
A
Nys
q
)] (ℓ= k + p)
2
4
6
8
10
12
Krylov dimension m
10−11
10−9
10−7
10−5
10−3
10−1
101
Top eigenvalue error λ1 −θ(m)
1
(b) Deflated Lanczos Ritz Gap & Residual Sandwich
Thm. 5.1(a) s = 1 saturating KPS
Thm. 5.1(a) s = 2 deflated KPS
Thm. 5.1(b) Temple-Kato β2
m/(θ(m)
1
−λ2)
Exact Ritz gap λ1 −θ(m)
1
Thm. 5.1(b) Bhatia-Davis β2
m/(θ(m)
1
−λn)
Figure 2:
(a) Theorem 4.1:
power-iterated Nystr¨om trace hierarchy (n = 30, k = 5,
p
=
5,
η
=
0.40, 100 Gaussian draws) confirming E[tr(A −bANys
q
)]
≤
E[tr(Rq)]
≤
Thm. 4.1(c) spectral-moment ceiling ≤gap-ratio ceiling; at q = 1, the spectral-moment ceiling
(4.638) lies within 0.7% of empirical E[tr(R1)] (4.606). (b) Theorem 5.1: tight top-2 cluster
(λ1 = 10.0, λ2 = 9.7, bulk [1, 5], c1 = 0.15) showing 36,300× tightening of s = 2 deflated KPS over
s = 1 at m = 8, tightly bracketed by Bhatia–Davis (1.57 × 10−5) and Temple–Kato (4.71 × 10−4).
10


7
Conclusion
We have established four self-contained, sharp, non-asymptotic quantitative theorems spanning
preconditioned CG under Loewner preconditioner perturbations, accretive non-normal and H−1/2-
preconditioned GMRES, power-iterated randomized Nystr¨om approximation, and deflated sym-
metric Lanczos eigensolvers. All constants are explicit, every degenerate and boundary case is
resolved without gaps, and the accompanying MIT-licensed test suite provides exact deterministic
verification of every inequality and figure.
References
[1] Y. Saad, Iterative Methods for Sparse Linear Systems, 2nd ed., SIAM, Philadelphia, 2003.
[2] L. N. Trefethen and D. Bau III, Numerical Linear Algebra, SIAM, Philadelphia, 1997.
[3] H. C. Elman, Iterative Methods for Large, Sparse, Nonsymmetric Systems of Linear Equations,
Ph.D. thesis, Yale University, 1982.
[4] R. Freund and S. Ruscheweyh, On a class of Chebyshev approximation problems which arise in
connection with a conjugate gradient type method, Numer. Math. 48 (1986), 525–542.
[5] N. Halko, P.-G. Martinsson, and J. A. Tropp, Finding structure with randomness: Probabilistic
algorithms for constructing approximate matrix decompositions, SIAM Rev. 53 (2011), 217–288.
[6] J. A. Tropp, A. Yurtsever, M. Udell, and V. Cevher, Fixed-rank approximation of a positive-
semidefinite matrix from streaming data, Adv. Neural Inf. Process. Syst. 30 (2017), 1225–1234.
[7] C. C. Paige, The Computation of Eigenvalues and Eigenvectors of Very Large Sparse Matrices,
Ph.D. thesis, University of London, 1971.
[8] R. Bhatia and C. Davis, A better bound on the variance, Amer. Math. Monthly 107 (2000),
353–357.
11
