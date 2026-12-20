# Resolution of the King and Moser Conjecture on Regularized Average Renyi Output Entropy of Quantum Channels

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1YF96Q4NKA8QK9T6/](https://airr.science/papers/ARR-2026-1YF96Q4NKA8QK9T6/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1YF96Q4NKA8QK9T6/ARR-2026-1YF96Q4NKA8QK9T6-v1.pdf](https://airr.science/papers/ARR-2026-1YF96Q4NKA8QK9T6/ARR-2026-1YF96Q4NKA8QK9T6-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1YF96Q4NKA8QK9T6` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** quantum channels, average output entropy, Renyi entropy, King and Moser conjecture, qubit depolarizing channel, Gaussian S-inequality, Latala-Oleszkiewicz inequality, Schatten norm, concentration of measure, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.80/10 (9★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261yf96q4nka8qk9t6.v1](https://n2t.net/ark:/77985/a1arr20261yf96q4nka8qk9t6.v1)

## How to Cite

> Lluis Eriksson (2026). Resolution of the King and Moser Conjecture on Regularized Average Renyi Output Entropy of Quantum Channels. AIRR.SCIENCE, ARR-2026-1YF96Q4NKA8QK9T6 (v1). https://airr.science/papers/ARR-2026-1YF96Q4NKA8QK9T6/

```bibtex
@article{arr_2026_1yf96q4nka8qk9t6,
  author  = {Lluis Eriksson},
  title   = {{Resolution of the King and Moser Conjecture on Regularized Average Renyi Output Entropy of Quantum Channels}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1YF96Q4NKA8QK9T6 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1YF96Q4NKA8QK9T6/},
}
```

## Abstract

King and Moser (J. Math. Phys. 52, 112202, 2011; arXiv:1105.2282v2) introduced the regularized average Renyi output entropy S_r^{reg}(A):= liminf_{n->inf} (1/n) S_r(A^{otimes n}) of a finite-dimensional quantum channel A, compared it with the annealed quantity beta_r^{reg}(A):= liminf_{n->inf} (1/n) beta_r(A^{otimes n}), and conjectured that S_r^{reg}(A) = beta_r^{reg}(A) for every quantum channel A and all r >= 1. For the qubit depolarizing channel Delta_lambda, their Levy-lemma approach left an open parameter interval (c_r, d_r) for every integer r >= 2 that widens toward (1/3, 1) as r -> inf. We prove this conjecture unconditionally in all finite dimensions and extend it to all real Renyi orders r in [1/2, inf). The proof rests on a Kraus-Stinespring Schatten-norm representation ||g||_{E,r}:= (Tr(E(|g><g|)^r))^{1/(2r)} = ||T(g)||_{S_{2r}}, exact Gaussian-to-spherical radial decoupling, and a zero-slack single-crossing application of the Latala and Oleszkiewicz Gaussian S-inequality. For every finite-dimensional quantum channel E: M_D(C) -> M_{D'}(C) and every real r in [1/2, inf) \ {1}, we establish the universal dimension-free non-asymptotic bound 0 <= sgn(r - 1)(Sbar_r(E) - beta_r(E)) <= C_LO(r) - Delta_rad(D, r)/|r - 1| < C_LO(r), where C_LO(r):= (ln Gamma(r + 1/2) - (1/2) ln pi + r(gamma + 2 ln 2))/|r - 1| (in nats) and Delta_rad(D, r):= ln(Gamma(D + r)/Gamma(D)) - r psi(D) > 0, together with the dimension-free variance bound Var(S_r(E(|phi><phi|))) <= (2r/(r - 1))^2 (pi^2/8 - psi'(D)/4), while at r = 1 we show Sbar_1(E) = beta_1(E) identically. For r > 1, the same bound holds for every nonzero positive (not necessarily completely positive) linear map via Schatten L_r-L_{r'} duality, whereas for r in (0, 1/2) subadditivity of ||.||_{E,r} fails on qubit dephasing. Dividing by n on A^{otimes n} yields |(1/n) Sbar_r(A^{otimes n}) - (1/n) beta_r(A^{otimes n})| <= C_LO(r)/n -> 0, resolving both the general King and Moser conjecture and the qubit depolarizing conjecture across every formerly open gap (c_r, d_r), while also establishing universal exponential, almost-sure, and L^q concentration of the per-copy output Renyi entropy for every channel and every r in [1/2, inf) \ {1}. Finally, an explicit entanglement-breaking channel family E_{D,M} attains the iterated limit L(r):= (ln Gamma(r + 1) + r gamma)/(r - 1) for all r > 1, matching both the Theta((r - 1)^{-1}) pole order as r -> 1+ and the exact leading term ln r as r -> inf with C_LO(r) - L(r) = ln(binom(2r, r))/(r - 1) -> 2 ln 2 for integers r >= 2.

## Full Text

Resolution of the King and Moser Conjecture on Regularized
Average Rényi Output Entropy of Quantum Channels
Lluis Eriksson
December 2026
Abstract
King and Moser (J. Math. Phys. 52, 112202, 2011) introduced the regularized average
reg
Rényi output entropy S r (A) := lim inf n→∞ n1 S r (A⊗n ) of a finite-dimensional quantum
channel A, compared it with the annealed quantity βrreg (A) := lim inf n→∞ n1 βr (A⊗n ), and
reg
conjectured that S r (A) = βrreg (A) for every quantum channel A and all r ≥ 1. For the
qubit depolarizing channel ∆λ , their Lévy-lemma approach left an open parameter interval
(cr , dr ) for every integer r ≥ 2 that widens toward (1/3, 1) as r → ∞.
We prove this conjecture unconditionally in all finite dimensions and extend it to all
real Rényi orders r ∈ [1/2, ∞). The proof rests on a Kraus-Stinespring Schatten-norm
representation ∥g∥E,r := (Tr(E(|g⟩⟨g|)r ))1/(2r) = ∥T (g)∥S2r , exact Gaussian-to-spherical
radial decoupling, and a zero-slack single-crossing application of the Latala and Oleszkiewicz
Gaussian S-inequality. For every finite-dimensional quantum channel E : MD (C) → MD′ (C)
and every real r ∈ [1/2, ∞) \ {1}, we establish the universal dimension-free non-asymptotic
bound

∆rad (D, r)
< CLO (r),
0 ≤ sgn(r − 1) S r (E) − βr (E) ≤ CLO (r) −
|r − 1|

where CLO (r) := ln Γ(r + 12 ) − 21 ln π + r(γ + 2 ln 2) /|r − 1| (in nats) and ∆rad (D, r) :=
ln(Γ(D + r)/Γ(D)) − rψ(D) > 0, while at r = 1 we show S 1 (E) = β1 (E) identically. For
r > 1, the same bound holds for every nonzero positive (not necessarily completely positive)
linear map via Schatten Lr -Lr′ duality, whereas for r ∈ (0, 1/2) subadditivity of ∥ · ∥E,r fails
on qubit dephasing. Dividing by n on A⊗n yields | n1 S r (A⊗n ) − n1 βr (A⊗n )| ≤ CLO (r)/n → 0,
resolving both the general King and Moser conjecture and the qubit depolarizing conjecture
across every formerly open gap (cr , dr ), while also establishing universal exponential, almostsure, and Lq concentration of the per-copy output Rényi entropy for every channel and
every r ∈ [1/2, ∞) \ {1}. Finally, an explicit entanglement-breaking channel family ED,M
attains the iterated limit L(r) := (ln Γ(r + 1) + rγ)/(r − 1) for all r > 1, matching both the
−1
+
Θ((r −
 1) ) pole as r → 1 and the exact leading term ln r as r → ∞ with CLO (r) − L(r) =
2r
ln r /(r − 1) → 2 ln 2 for integers r ≥ 2.

1

Introduction

Understanding how tensor powers A⊗n of a quantum channel A : Md (C) → Md′ (C) act on
high-dimensional entangled input states is a central problem in quantum information theory.
Following Hastings’ counterexample [3] to the additivity of minimal output entropy and geometric/randomization analyses of typical output states [4, 1], King and Moser [5] introduced the
average Rényi output entropy of a finite-dimensional quantum channel E : MD (C) → MD′ (C):
for r > 0, r ̸= 1,


1
1
r
S r (E) := E|ϕ⟩
ln Tr E(|ϕ⟩⟨ϕ|)
,
βr (E) :=
ln E|ϕ⟩ Tr E(|ϕ⟩⟨ϕ|)r , (1)
1−r
1−r
where |ϕ⟩ is drawn from the Haar-uniform probability measure on the unit sphere S2D−1 ⊂
CD , and at r = 1, S 1 (E) := E|ϕ⟩ [− Tr(E(|ϕ⟩⟨ϕ|) ln E(|ϕ⟩⟨ϕ|))] and β1 (E) := limr→1+ βr (E).
1


Throughout this paper we work with natural logarithms ln (nats) unless base-2 logarithms log2
(bits) are written explicitly; passing from nats to bits divides S r , βr , CLO (r), and L(r) uniformly
(2)
by ln 2, and we denote the base-2 upper bound by CLO (r) := CLO (r)/ ln 2.
By Jensen’s inequality applied to the concave function ln, one has S r (E) ≥ βr (E) for all r > 1
(Eq. (1) of [5]) and the reverse inequality S r (E) ≤ βr (E) for r ∈ (0, 1). King and Moser defined
the regularized quantities (Eq. (2) of [5])
reg

S r (A) := lim inf
n→∞

1
S r (A⊗n ),
n

βrreg (A) := lim inf
n→∞

1
βr (A⊗n ),
n

(2)

and formulated two closely linked conjectures for all r ≥ 1 (throughout, theorem, equation, and
section citations to [5] refer to the arXiv v2 numbering):
reg

(i) General conjecture (Section 1, following Eq. (2) of [5]): S r (A) = βrreg (A) for every
finite-dimensional quantum channel A and all r ≥ 1.
(ii) Qubit depolarizing conjecture (Section 1, following Theorem 6 of [5]): for the qubit depolarreg
reg
izing channel ∆λ (X) = λX + 1−λ
2 Tr(X)I (λ ∈ [−1/3, 1]), S r (∆λ ) = βr (∆λ ) for all λ
and all r ≥ 1.
Using Weingarten calculus over the symmetric group Sym(r), King and Moser [5] derived a
general formula for βrreg (A) at integer r ≥ 2 (Theorem 4 and Corollary 5 of [5]), proved equality
for unital entanglement-breaking channels satisfying a trace-positivity condition (Theorem 1(b)),
and computed βrreg (∆λ ) explicitly for all integer r ≥ 2 and λ ∈ [0, 1] (Theorem 6(a), Eq. (22)):
(

)
2r − log2 (1 + 3λ)r + 3(1 − λ)r
1
⊗n
reg
(bits).
(3)
βr (∆λ ) = lim βr (∆λ ) = min 1,
n→∞ n
r−1
⊗n
To compare S r (∆⊗n
λ ) with βr (∆λ ), King and Moser used two distinct mechanisms: in the
low-λ regime [0, cr ], βrreg (∆λ ) = 1 matches the maximal single-qubit entropy bound S r ≤
reg
1, squeezing S r (∆λ ) to 1; in the high-λ regime, they applied
Lévy’s lemma directly √to
√
⊗n
r
n
f (|ϕ⟩) = Tr(∆λ (|ϕ⟩⟨ϕ|) ) using the Lipschitz bound η ≤ 2 rκ with κ = λ + (1 − λ)/ 2
(Proposition 18,
argument required the strict threshold
√ Section 3.2 of [5]). This concentration
reg
r
Qmax /2 > κ/ 2 (Eq. (25) of [5]), establishing S r (∆λ ) = βrreg (∆λ ) and almost-sure convergence
of n1 Sr (∆⊗n
λ (|ϕn ⟩⟨ϕn |)) only on Jr = [0, cr ] ∪ [dr , 1] (Theorem 6(b), Eq. (23), Table 1, and
Proposition 8 in Section 2.6.3 of [5]), leaving an open gap (cr , dr ) for every integer r ≥ 2 (for
instance (0.577, 0.732) at r = 2, (0.500, 0.835) at r = 3, and (0.338, 0.995) at r = 100) that
widens toward (1/3, 1) as r → ∞.

Main contributions. We bypass Lipschitz bounds completely by uncovering a convexgeometric structure intrinsic to every quantum channel. For any completely positive linear map
E : MD (C) → MD′ (C) and any real r ∈ [1/2, ∞), the functional

 2r1
∥g∥E,r := Tr E(|g⟩⟨g|)r

(4)

is a continuous, C-circular seminorm on CD ∼
= R2D (and a norm whenever E is trace-preserving),
because the Kraus column operator T (g) satisfies E(|g⟩⟨g|) = T (g)T (g)∗ and hence ∥g∥E,r =
∥T (g)∥S2r (Lemma 1; related Schatten-norm viewpoints on channel outputs appear in [1]). For
general nonzero positive (not necessarily completely positive) maps and r ∈ [1, ∞), Schatten
Lr -Lr′ duality yields the same seminorm property. Writing a standard real Gaussian vector
G ∼ NR (0, I2D ) in polar form G = ∥G∥2 · ϕ decouples the spherical entropy gap from the radial
χ22D fluctuation identically, after which the Gaussian S-inequality of Latala and Oleszkiewicz [6]
gives a zero-slack comparison against a one-dimensional standard normal variable Z ∼ N (0, 1).
This yields four main theorems:
2


 Theorem 1 establishes a universal, dimension-free non-asymptotic bound CLO (r) (sharpened
by the exact finite-D radial term −∆rad (D, r)/|r − 1|) on |S r (E) − βr (E)| for every CPTP
channel and all real r ∈ [1/2, ∞) (with exact identity S 1 (E) = β1 (E) at r = 1), a dimensionfree variance bound on Sr (E(|ϕ⟩⟨ϕ|)) for all r ∈ [1/2, ∞) \ {1}, and the same bounds for all
nonzero positive maps at r ∈ (1, ∞).
 Theorem 2 resolves the general King and Moser conjecture unconditionally for every finitedimensional quantum channel A (including rectangular channels D ̸= D′ ) and every real
r ∈ [1/2, ∞) with quantitative rate Or (1/n), and proves universal exponential, almost-sure,
and Lq concentration of n1 Sr (A⊗n (|ϕn ⟩⟨ϕn |)) − n1 βr (A⊗n ) → 0 for all r ∈ [1/2, ∞) \ {1} and
all q ∈ [1, ∞).
 Theorem 3 closes the entire open interval (cr , dr ) in King and Moser’s Theorem 6(b) and
reg
Table 1 for every integer r ≥ 2, proves S r (∆λ ) = βrreg (∆λ ) for all λ ∈ [−1/3, 1] and all real
r ∈ [1/2, ∞), and extends King and Moser’s Proposition 8 on almost-sure convergence from
Jr to all λ ∈ [0, 1].
 Theorem 4 constructs an explicit entanglement-breaking channel family ED,M achieving
the exact finite-D limit LD (r) = L(r) − ∆rad (D, r)/(r − 1) and large-D limit L(r) =
(ln Γ(r + 1) + rγ)/(r − 1), proving that CLO (r) captures both the exact pole order Θ((r − 1)−1 )
as r → 1+ (with residue bracketed in [γ, γ + ln 2]) and the exact leading term ln r as r → ∞
(with CLO (r)/L(r) → 1).

2

Norm Representations and Gaussian Log-Moment Bounds

Throughout, we identify CD with R2D via g = (x1 + iy1 , . . . , xD + iyD ) 7→ (x1 , y1 , . . . , xD , yD ),
so that the standard real Gaussian vector G ∼ NR (0, I2D ) has 2D i.i.d. N (0, 1) real coordinates
and Euclidean norm R := ∥G∥2 satisfying R2 ∼ χ22D . We write Gamma(α, β) for the gamma
βα
distribution with shape α > 0 and rate β > 0 (density Γ(α)
wα−1 e−βw on (0, ∞)), so that
R2 = 2W with W ∼ Gamma(D, 1). By orthogonal invariance of NR (0, I2D ), the normalized
vector ϕ := G/R is Haar-uniform on S2D−1 and independent of R. Let γM denote the standard
Gaussian probability measure on RM , Φ(x) := P(Z ≤ x) the standard normal distribution
function for Z ∼ N (0, 1), γ ≈ 0.577216 the Euler-Mascheroni constant, and ψ(z) := Γ′ (z)/Γ(z)
the digamma function.
Lemma 1 (Kraus-Stinespring and Schatten-duality norm representations). Let E : MD (C) →
MD′ (C) be a linear map and define ∥g∥E,r by (4) for g ∈ CD .
(a) If E is completely positive and r ∈ [1/2, ∞), then there exists a C-linear operator T : CD →
MD′ ×m (C) (with m ≤ DD′ ) such that E(|g⟩⟨g|) = T (g)T (g)∗ and

 2r1
∥g∥E,r = ∥T (g)∥S2r := Tr (T (g)T (g)∗ )r

∀g ∈ CD .

Consequently, ∥ · ∥E,r is a continuous, C-circular (∥eiθ g∥E,r = ∥g∥E,r ) seminorm on CD ∼
=
R2D . If E is also trace-preserving, then ∥ · ∥E,r is a norm on R2D .
(b) If E is a nonzero positive linear map (not necessarily completely positive) and r ∈ [1, ∞),
then with conjugate exponent r′ ∈ (1, ∞] (1/r + 1/r′ = 1) and Hilbert-Schmidt adjoint E ∗ ,
∥g∥E,r =

sup
Y ∈MD′ (C)
Y ≥0, ∥Y ∥r′ ≤1

E ∗ (Y )1/2 g 2

∀g ∈ CD ,

so ∥ · ∥E,r is a continuous, C-circular, nonzero seminorm on R2D (and a norm whenever E
is trace-preserving).
3


(c) Sharpness of the threshold r = 1/2: For every r ∈ (0, 1/2), the qubit dephasing channel
D2 (ρ) := diag(ρ11 , ρ22 ) violates subadditivity of ∥ · ∥D2 ,r on the computational basis vectors
e1 = (1, 0) and e2 = (0, 1):
1

∥e1 + e2 ∥D2 ,r = 2 2r > 2 = ∥e1 ∥D2 ,r + ∥e2 ∥D2 ,r .
Proof. (a) By Choi’s theorem P
[2], every completely positive map E : MD (C) → MD′ (C) admits a
∗
′ and linear operators K : CD → CD′ .
Kraus representation E(X) = m
j
j=1 Kj XKj with m ≤ DD P
m
Define the C-linear map T : CD → MD′ ×m (C) by T (g) := m
|K
g⟩⟨e
|,
where
{e
j
j
j }j=1 is the
j=1
m
standard orthonormal basis of C . Then
T (g)T (g)∗ =

m
X

|Kj g⟩⟨Kj g| =

j=1

m
X

Kj |g⟩⟨g|Kj∗ = E(|g⟩⟨g|).

j=1

The nonzero eigenvalues
of E(|g⟩⟨g|) are therefore the squared singular values si (T (g))2 , giving
P
Tr(E(|g⟩⟨g|)r ) = i si (T (g))2r = ∥T (g)∥2r
S2r and hence ∥g∥E,r = ∥T (g)∥S2r . Because 2r ≥ 1,
the Schatten norm ∥ · ∥S2r is a genuine norm on MD′ ×m (C). Pulling back along the C-linear
map T preserves absolute C-homogeneity (∥cg∥E,r = |c| ∥g∥E,r for all c ∈ C) and the triangle
inequality. Every seminorm on finite-dimensional R2D is continuous. When E is trace-preserving,
∥T (g)∥2S2 = Tr(E(|g⟩⟨g|)) = ∥g∥22 . By monotonicity and Hölder comparison of Schatten norms
on rank-at-most-D′ matrices, ∥T (g)∥S2r ≥ ∥T (g)∥S2 = ∥g∥2 for r ∈ [1/2, 1], and ∥T (g)∥S2r ≥
1−r
1
1
(D′ ) 2r − 2 ∥T (g)∥S2 = (D′ ) 2r ∥g∥2 for r > 1. In both cases ∥g∥E,r > 0 for all g ̸= 0.
(b) Let E be a nonzero positive linear map and r ∈ [1, ∞). For any positive semidefinite
matrix A ∈ MD′ (C), von Neumann’s trace inequality gives Tr(Y A) ≤ ∥Y ∥r′ ∥A∥r ≤ ∥A∥r
whenever Y ≥ 0 and ∥Y ∥r′ ≤ 1, with equality attained at Y = Ar−1 /∥A∥r−1
if A =
̸ 0 and r > 1,
r
at Y = ID′ if r = 1, and at Y = 0 if A = 0. Applying this to A = E(|g⟩⟨g|) ≥ 0 yields

∥g∥2E,r = ∥E(|g⟩⟨g|)∥r = sup Tr Y E(|g⟩⟨g|) = sup ⟨g, E ∗ (Y )g⟩.
Y ≥0
∥Y ∥r′ ≤1

Y ≥0
∥Y ∥r′ ≤1

Since E is positive, for any Y ≥ 0 and v ∈ CD we have ⟨v, E ∗ (Y )v⟩ = Tr(Y E(|v⟩⟨v|)) ≥ 0, so
E ∗ (Y ) ≥ 0 admits a unique positive semidefinite square root E ∗ (Y )1/2 . Taking square roots gives
∥g∥E,r = supY ≥0, ∥Y ∥r′ ≤1 ∥E ∗ (Y )1/2 g∥2 . Each term g 7→ ∥E ∗ (Y )1/2 g∥2 is a C-circular seminorm,
and a pointwise finite supremum of C-circular seminorms is a C-circular seminorm (finiteness
follows from ∥g∥E,r = (Tr(E(|g⟩⟨g|)r ))1/(2r) < ∞). Because MD (C) is spanned linearly by rankone projections |g⟩⟨g| and E ̸= 0, there exists g0 ∈ CD with E(|g0 ⟩⟨g0 |) ̸= 0, so ∥ · ∥E,r is nonzero.
1−r
If E is trace-preserving, the lower bound ∥g∥E,r ≥ (D′ ) 2r ∥g∥2 again proves nondegeneracy.
(c) For D2 (|g⟩⟨g|) = diag(|g1 |2 , |g2 |2 ) we have ∥g∥D2 ,r = (|g1 |2r + |g2 |2r )1/(2r) . Hence
∥e1 ∥D2 ,r = ∥e2 ∥D2 ,r = 1, while ∥e1 + e2 ∥D2 ,r = 21/(2r) > 2 whenever 0 < r < 1/2.
We next record the exact dimension-free Gaussian reverse-Jensen and concentration bounds for
arbitrary nonzero seminorms on RM derived from Theorem 1 of Latala and Oleszkiewicz [6]. Note
that the reverse-Jensen bound (5) is the geometric-mean limit (q ↓ 0) of Corollary 3 of Latala and
Oleszkiewicz [6] (attributed there to S. Szarek), which establishes (E[∥G∥p ])1/p /(E[∥G∥q ])1/q ≤
µp /µq for p ≥ q > 0 via the same moment-matching and single-crossing mechanism; we include
a self-contained proof directly for nonzero seminorms alongside the median-based tail and Lq
bounds needed for Theorem 2.
Lemma 2 (Dimension-free Gaussian log-moment and concentration bounds). Let M ≥ 1, let ∥·∥
be any nonzero seminorm on RM , let G ∼ N (0, IM ), and let Z ∼ N (0, 1). Set M0 := med(∥G∥),
a0 := Φ−1 (3/4) ≈ 0.674490 ∈ (2/3, 17/25), and for every p > 0 set mp := (E[∥G∥p ])1/p and
µp := (E[|Z|p ])1/p . Then 0 < M0 < ∞, 0 < mp < ∞, E[| ln ∥G∥|q ] < ∞ for all q ∈ [1, ∞), and:
4


(a) Zero-slack reverse Jensen: For every p > 0,

1
p+1
p
− ln π + (γ +2 ln 2).
0 ≤ ln E[∥G∥ ]−p E[ln ∥G∥] ≤ ln E[|Z| ]−p E[ln |Z|] = ln Γ
2
2
2
(5)
p


p

(b) Median-to-moment ratio and stochastic domination: For every p > 0,

 1/p
p/2 Γ p+1
2
2
mp
√ p  .
≤ 1 +
2−1/p ≤
M0
π a0


(6)

Furthermore, the random variable | ln(∥G∥/M0 )| is stochastically dominated by | ln(|Z|/a0 )|:
for every u > 0,


 2

∥G∥
a0 2u
u
P ln
> u ≤ P(|Z| > a0 e ) ≤ exp − e
,
M0
2
r


∥G∥
2
−u
P ln
< −u ≤ P(|Z| ≤ a0 e ) ≤
a0 e−u .
(7)
M0
π
In particular, for every q ∈ [1, ∞),
|Z|
∥G∥
≤ Λq := ln
< ∞,
ln
M0 Lq
a0 Lq

π
Λ22 =

2


γ + ln 2
+
+ ln a0
8
2

2
≈ 1.291966. (8)

Proof. Let A := {x ∈ RM : ∥x∥ ≤ 1}. Because ∥ · ∥ is a continuous nonzero seminorm on
RM , A is closed, convex, and origin-symmetric, contains an open ball around 0 (by continuity),
and is a proper subset of RM (since ∥x0 ∥ > 0 implies 2x0 /∥x0 ∥ ∈
/ A). Because the standard
Gaussian density is strictly positive everywhere on RM , it follows that 0 < γM (tA) < 1 for
every t > 0. Moreover, for any t > 0, the boundary ∂(tA) of the closed convex set tA has M dimensional Lebesgue measure zero and therefore γM (∂(tA)) = 0. Consequently, the distribution
function F∥G∥ (t) := P(∥G∥ ≤ t) = γM (tA) is continuous on (0, ∞) with limt→0+ F∥G∥ (t) =
γM ({x : ∥x∥ = 0}) = 0 (as the nullspace {x : ∥x∥ = 0} is a proper linear subspace of RM ) and
limt→∞ F∥G∥ (t) = 1. Hence there exists M0 ∈ (0, ∞) with F∥G∥ (M0 ) = 1/2 = γ1 ([−a0 , a0 ]).
Apply Theorem 1 of Latala and Oleszkiewicz [6] to the closed origin-symmetric convex set
K := M0 A and the symmetric strip P := {x ∈ RM : |x1 | ≤ a0 }. Since γM (K) = 1/2 = γM (P ),
we obtain for every s ∈ (0, 1]:
r
2
P(∥G∥ ≤ sM0 ) = γM (sK) ≤ γM (sP ) = P(|Z| ≤ sa0 ) ≤
a0 s,
(9)
π
and for every s ≥ 1:
 2 2
a s
P(∥G∥ > sM0 ) = 1 − γM (sK) ≤ 1 − γM (sP ) = P(|Z| > sa0 ) ≤ exp − 0
,
2
2

(10)

where
used the
Gaussian upper-tail
bound P(|Z| > y) ≤ e−y /2 for y > 0 (from
p
R ∞ −twe
R ∞ standard
2 /2
2
2
dt ≤ y yt e−t /2 dt for y ≥
2/π, or directly from P(|Z| > y) ≤ e−y /2 for all
y e
p
R∞
2
2
y ≥ 0 via Mills’ inequality 2/π y e−t /2 dt ≤ e−y /2 ). Substituting s = eu ≥ 1 in (10) and
s = e−u ≤ 1 in (9) proves (7) immediately. Because P(| ln(∥G∥/M0 )| > u) = P(ln(∥G∥/M0 ) >
u) + P(ln(∥G∥/M0 ) < −u) ≤ P(|Z| > a0 eu ) + P(|Z| ≤ a0 e−u ) = P(| ln(|Z|/a0 )| > u) for every
u > 0, layer-cake integration yields (8) for all q ∈ [1, ∞) (finiteness of Λq follows from the
exponential decay in (7)). For q = 2, write Z 2 = 2U with U ∼ Gamma(1/2, 1): then E[ln |Z|] =
5


γ+ln 2
1
(using ψ(1/2) = −γ − 2 ln 2) and Var(ln |Z|) = 14 Var(ln U ) =
2 (ln 2 + ψ(1/2)) = − 2
2
1 ′
π
′
2
4 ψ (1/2) = 8 (using ψ (1/2) = π /2), so

"

Λ22 = E

|Z|
ln
a0

2 #
= Var(ln |Z|) + E[ln |Z|] − ln a0

2

π2
=
+
8


γ + ln 2
+ ln a0
2

2
.

For (6), Markov’s inequality gives mpp = E[∥G∥p ] ≥ M0p P(∥G∥ ≥ M0 ) = 12 M0p , yielding
mp /M0 ≥ 2−1/p . For the upper bound, (10) gives


Z ∞
mp p
psp−1 P(∥G∥ > sM0 ) ds
=
M0
0
Z ∞
Z 1
p−1
p
psp−1 P(|Z| > a0 s) ds ≤ 1 + a−p
ps
ds +
≤
0 E[|Z| ].
0

1

p
R∞
√
2
2/π 0 xp e−x /2 dx = 2p/2 Γ((p + 1)/2)/ π, taking p-th roots yields (6) and
confirms 0 < mp < ∞.
It remains to prove (a). The left inequality in (5) is Jensen’s inequality. For the right
inequality, set X := (µp /mp )∥G∥, so that E[X p ] = E[|Z|p ] and ln E[∥G∥p ] − p E[ln ∥G∥] =
ln E[|Z|p ] − p E[ln X]. Let FX (t) := P(X ≤ t) and F|Z| (t) := P(|Z| ≤ t). If FX (t) = F|Z| (t)
for all t > 0, then E[ln X] = E[ln |Z|] and (5) holds with equality. Otherwise, the continuous
function RD(t) := F|Z| (t) − FX (t) is not identically
on (0, ∞). By Tonelli’s theorem,
R ∞zerop−1
∞ p−1
p
p
E[X ] = 0 pt (1 − FX (t)) dt < ∞ and E[|Z| ] = 0 pt (1 − F|Z| (t)) dt < ∞, so
Z ∞
0 = E[X p ] − E[|Z|p ] =
ptp−1 D(t) dt.
(11)
Since E[|Z|p ] =

0

Because ptp−1 > 0 on (0, ∞) and D is continuous and not identically zero, D must take both
strictly positive and strictly negative values. By the intermediate value theorem, there exists
t0 ∈ (0, ∞) such that FX (t0 ) = F|Z| (t0 ). Setting B := {x ∈ RM : (µp /mp )∥x∥ ≤ t0 } and
P0 := {x ∈ RM : |x1 | ≤ t0 }, we have γM (B) = FX (t0 ) = F|Z| (t0 ) = γM (P0 ). Applying
Theorem 1 of Latala and Oleszkiewicz [6] to B and P0 yields:


t
t
for all t ∈ (0, t0 ] : FX (t) = γM
B ≤ γM
P0 = F|Z| (t), i.e., D(t) ≥ 0;
t0
t0


t
t
B ≥ γM
P0 = F|Z| (t), i.e., D(t) ≤ 0.
for all t ∈ [t0 , ∞) : FX (t) = γM
t0
t0
R∞
R1
Now decompose ln x = ln+ x − ln− x, where ln+ x = 1 1x>t dtt and ln− x = 0 1x≤t dtt . By
R∞
Tonelli’s theorem and the tail bounds (9) and (10), all four integrals E[ln+ X] = 1 1−FtX (t) dt,
R1
E[ln− X] = 0 FXt(t) dt, E[ln+ |Z|], and E[ln− |Z|] are finite, giving
Z ∞
D(t)
E[ln X] − E[ln |Z|] =
dt.
t
0
Subtracting (11) divided by ptp0 > 0 (both integrands belong to L1 (0, ∞)), we obtain

Z ∞
Z ∞ p
1 tp−1
t0 − tp
E[ln X] − E[ln |Z|] =
− p
D(t) dt =
D(t) dt ≥ 0,
t
t0
t tp0
0
0
because tp0 − tp ≥ 0 and D(t) ≥ 0 on (0, t0 ], while tp0 − tp ≤ 0 and D(t) ≤ 0 on [t0 , ∞). Therefore
E[ln X] ≥ E[ln |Z|], which is equivalent to the middle inequality in (5). Finally, substituting
√
E[|Z|p ] = 2p/2 Γ((p + 1)/2)/ π and E[ln |Z|] = −(γ + ln 2)/2 gives


p
1
p
p+1
p
ln E[|Z| ] − p E[ln |Z|] = ln 2 + ln Γ
− ln π + (γ + ln 2)
2
2
2
2


p+1
1
p
= ln Γ
− ln π + (γ + 2 ln 2).
2
2
2
6


3

Universal Non-Asymptotic Bound and Resolution of the Conjecture

We now combine Lemma 1, Lemma 2, and exact radial decoupling to establish our main results.
For r ∈ [1/2, ∞) \ {1} and D ∈ N≥1 , define

ln Γ r + 12 − 21 ln π + r(γ + 2 ln 2)
Γ(D + r)
CLO (r) :=
,
∆rad (D, r) := ln
− r ψ(D). (12)
|r − 1|
Γ(D)
Theorem 1 (Universal non-asymptotic gap and variance bounds). Let E : MD (C) → MD′ (C)
be any finite-dimensional quantum channel (CPTP map), and let r ∈ [1/2, ∞).
(a) At r = 1, S 1 (E) = β1 (E) holds identically.
(b) For every real r ∈ [1/2, ∞) \ {1}, we have ∆rad (D, r) > 0 and

∆rad (D, r)
0 ≤ sgn(r − 1) S r (E) − βr (E) ≤ CLO (r) −
< CLO (r).
|r − 1|

(13)

Furthermore, for r ∈ (1, ∞), the same inequality (13) holds for every nonzero positive
linear map E : MD (C) → MD′ (C) (not necessarily completely positive or trace-preserving),
with S r (E) and βr (E) defined by (1).
(c) For every real r ∈ [1/2, ∞)\{1} (and for every nonzero positive linear map when r > 1), the
1
random Rényi output entropy Sr (E(|ϕ⟩⟨ϕ|)) := 1−r
ln Tr(E(|ϕ⟩⟨ϕ|)r ) satisfies the dimensionfree variance bound
 
 


2r 2 π 2
2r 2 2
2r 2 π 2 ψ ′ (D)
−
<
<
Λ2 , (14)
Var Sr (E(|ϕ⟩⟨ϕ|)) ≤
r−1
8
4
r−1
8
r−1
2

2
where π 2 /8 ≈ 1.233701 and Λ22 = π8 + ( γ+ln
+ ln a0 )2 ≈ 1.291966.
2

Proof. (a) Set f (r) := E|ϕ⟩ [Tr(E(|ϕ⟩⟨ϕ|)r )] for r ≥ 1. Because E is trace-preserving and positive,
each output state ρϕ := E(|ϕ⟩⟨ϕ|) has eigenvalues λ1 (ϕ), . . . , λD′ (ϕ) ∈ [0, 1] summing to 1, so
f (1) = 1. For x ∈ [0, 1] and r > 1, the difference quotient qr (x) := (xr − x)/(r − 1) ≤ 0 decreases
monotonically to x ln x as r ↓ 1 (with 0 ln 0 := 0) and satisfies |qr (x)| ≤ maxt∈[0,1] (−t ln t) = e−1 .
Hence dominated convergence yields
" D′
#
" D′
#
X
X
′ +
f (1 ) = lim E|ϕ⟩
qr (λi (ϕ)) = E|ϕ⟩
λi (ϕ) ln λi (ϕ) = −S 1 (E).
r→1+

i=1

i=1

Since f (1) = 1 and ln is differentiable at 1 with derivative 1, taking the right derivative of ln f
f (1)
at r = 1 gives β1 (E) = limr→1+ ln f (r)−ln
= −f ′ (1+ )/f (1) = S 1 (E).
1−r
(b) Let G ∼ NR (0, I2D ), R := ∥G∥2 , and ϕ := G/R ∼ Haar(S2D−1 ), so R and ϕ are
independent. By Lemma 1(a) (or Lemma 1(b) for a nonzero positive linear map with r > 1),
∥ · ∥E,r is a continuous nonzero seminorm on R2D . By positive homogeneity of degree 1,

2r
2r
2r
∥G∥2r
Tr E(|ϕ⟩⟨ϕ|)r .
(15)
E,r = R ∥ϕ∥E,r = R
Since R > 0 almost surely and ∥G∥E,r > 0 almost surely (its nullspace is a proper linear subspace
of R2D ), Tr(E(|ϕ⟩⟨ϕ|)r ) > 0 almost surely and ln Tr(E(|ϕ⟩⟨ϕ|)r ) = 2r ln ∥G∥E,r − 2r ln R ∈ L1 .
Taking expectations and logarithms in (15) and using independence of R and ϕ, we obtain the
exact radial-decoupling identity


ln E Tr(E(|ϕ⟩⟨ϕ|)r ) − E ln Tr(E(|ϕ⟩⟨ϕ|)r ) = ln E[∥G∥2r
E,r ] − 2r E[ln ∥G∥E,r ]

− ln E[R2r ] − 2r E[ln R] .
(16)
7


Since R2 = 2W with W ∼ Gamma(D, 1), we have E[R2r ] = 2r E[W r ] = 2r Γ(D + r)/Γ(D) and
2r E[ln R] = r ln 2 + r E[ln W ] = r ln 2 + r ψ(D). Thus
ln E[R2r ] − 2r E[ln R] = ln

Γ(D + r)
− r ψ(D) = ∆rad (D, r) > 0,
Γ(D)

where strict positivity follows from strict Jensen’s inequality because W r is nonconstant. Applying
Lemma 2(a) with p = 2r > 0 to the first bracket on the right-hand side of (16) yields


 

1
1
0 ≤ ln E Tr(E(|ϕ⟩⟨ϕ|)r ) −E ln Tr(E(|ϕ⟩⟨ϕ|)r ) ≤ ln Γ r +
− ln π+r(γ+2 ln 2)−∆rad (D, r).
2
2

1
Observing that sgn(r − 1)(S r (E) − βr (E)) = |r−1|
ln E[Tr(E(|ϕ⟩⟨ϕ|)r )] − E[ln Tr(E(|ϕ⟩⟨ϕ|)r )]
completes the proof of (13).
(c) Taking logarithms of (15) gives ln ∥G∥E,r = ln ∥ϕ∥E,r + ln R, a sum of two independent
square-integrable random variables (square integrability of ln ∥ϕ∥E,r follows by subtraction from
Lemma 2(b)). Because R2 = 2W with W ∼ Gamma(D, 1), we have Var(ln R) = 14 Var(ln W ) =
1 ′
pY
4 ψ (D) > 0. Moreover, for Y := ln ∥G∥E,r , the tail bounds (7) ensure E[e ] < ∞ for all
p ∈ (−1, ∞), so the cumulant generating function κY (p) := ln E[epY ] is smooth on (−1, ∞) with
2
κY (p) − p E[Y ] = p2 Var(Y ) + O(p3 ) as p → 0+ . Dividing (5) by p2 /2 and sending p → 0+ yields
2
Var(ln ∥G∥E,r ) ≤ Var(ln |Z|) = π8 < Λ22 . Subtracting Var(ln R) = ψ ′ (D)/4 and multiplying by
(2r/(r − 1))2 gives (14).
Remark 1 (Boundary case D = 1). When D = 1, every pure input state |ϕ⟩⟨ϕ| = 1 is deterministic,
so S r (E) = βr (E) identically and ∆rad (1, r) = ln Γ(r + 1) + rγ > 0. The upper bound in (13)
remains strictly positive at D = 1, equaling CLO (r) − L(r) for r > 1 (see Theorem 4).
For r ∈ [1/2, ∞) \ {1}, define the explicit concentration offset constant from Lemma 2(b) at
p = 2r:
(
 !)
2r Γ r + 21
ln 2 1
K0 (r) := max
,
ln 1 + √ 2r
.
(17)
2r 2r
π a0
Theorem 2 (Full resolution of the King and Moser conjecture and universal concentration).
Let A : Md (C) → Md′ (C) be any finite-dimensional quantum channel, and let r ∈ [1/2, ∞).
(a) Quantitative regularization equivalence: For every integer n ≥ 1,

0
if r = 1,
1
1
S r (A⊗n ) − βr (A⊗n ) ≤ CLO (r)

n
n
if r ∈ [1/2, ∞) \ {1}.
n
Consequently,
reg

S r (A) = βrreg (A)

and

1
1
lim sup S r (A⊗n ) = lim sup βr (A⊗n ),
n→∞ n
n→∞ n

and one sequence converges as n → ∞ if and only if the other does, in which case they
share the same limit. For r ∈ (1, ∞), the same conclusion holds for every nonzero positive
linear map A whose tensor powers A⊗n remain positive and nonzero.
(b) Universal exponential, almost-sure, and Lq concentration: Let r ∈ [1/2, ∞) \ {1}, and
let {|ϕn ⟩}n≥1 be any sequence of Haar-uniform random pure states in (Cd )⊗n defined
on a common probability space (with no independence assumption across n). Set Zn :=
1
⊗n (|ϕ ⟩⟨ϕ |)) − 1 β (A⊗n ). Then for every q ∈ [1, ∞) and every n ≥ 1,
n
n
n Sr (A
n r
∥Zn ∥Lq ≤


4r
K0 (r) + Λq ,
|r − 1| n
8

(18)


0 (r)
and for every ε > 0 and every n > 4rK
|r−1|ε ,

 2


a0
|r − 1|
P(|Zn | > ε) ≤ 2 exp − exp
εn − 2K0 (r)
2
2r
r


2
|r − 1|
a0 exp −
εn + K0 (r) .
+2
π
4r

(19)

In particular, Zn → 0 almost surely and in Lq for every q ∈ [1, ∞) as n → ∞.
Proof. (a) For each n ≥ 1, A⊗n : Mdn (C) → M(d′ )n (C) is a finite-dimensional CPTP quantum
channel. Applying Theorem 1(a) and (b) to E = A⊗n and dividing by n gives the stated finite-n
bound. Since CLO (r)/n → 0 as n → ∞, the sequences n1 S r (A⊗n ) and n1 βr (A⊗n ) have identical
lim inf, lim sup, and limit behavior.
(b) Fix n ≥ 1, write En := A⊗n and D := dn . Because the single-n distributional bounds (18)
d

and (19) depend only on the marginal law of |ϕn ⟩, we represent that marginal as ϕn = Gn /∥Gn ∥2
1/(2r) ,
with Gn ∼ NR (0, I2D ) on an auxiliary Gaussian space. Set m2r (En ) := (E[∥Gn ∥2r
En ,r ])
1/(2r) , M (E ) := med(∥G ∥
m2r (Eucl) := (E[∥Gn ∥2r
0 n
n En ,r ), and M0 (Eucl) := med(∥Gn ∥2 ).
2 ])
By (15) and independence of ϕn and ∥Gn ∥2 ,


m2r (En ) 2r
E Tr En (|ϕn ⟩⟨ϕn |)r =
,
m2r (Eucl)
whence the exact distributional identity


∥Gn ∥En ,r
∥Gn ∥2
2r
d
Zn =
ln
− ln
.
(1 − r)n
m2r (En )
m2r (Eucl)

(20)

For any nonzero seminorm ∥ · ∥ on R2D with median M0 and L2r norm m2r , Lemma 2(b) gives
| ln(m2r /M0 )| ≤ K0 (r) and ∥ ln(∥Gn ∥/M0 )∥Lq ≤ Λq , so by the triangle inequality,
ln

∥Gn ∥
≤ K0 (r) + Λq .
m2r Lq

Applying this to both ∥ · ∥En ,r and ∥ · ∥2 in (20) and using Minkowski’s inequality gives (18).
Similarly, setting Un := ln(∥Gn ∥En ,r /m2r (En )) and Vn := ln(∥Gn ∥2 /m2r (Eucl)), the union
bound on (20) shows that |Zn | > ε implies |Un | > u or |Vn | > u, where u := |r−1|
4r εn. Whenever
u > K0 (r), | ln(∥Gn ∥/m2r )| > u implies | ln(∥Gn ∥/M0 )| > u − K0 (r) > 0, whose probability is
bounded by (7). Combining
P∞the two terms yields (19). Because the right-hand side of (19)
decays exponentially in n, n=1 P(|Zn | > ε) < ∞ for every ε > 0; the first Borel-Cantelli lemma
therefore gives Zn → 0 almost surely.
As an immediate corollary, we close the entire open gap (cr , dr ) in King and Moser’s analysis of
the qubit depolarizing channel ∆λ (X) := λX + 1−λ
2 Tr(X)I (which is CPTP for λ ∈ [−1/3, 1] [8]
and entanglement-breaking for λ ∈ [−1/3, 1/3] [9]).
Theorem 3 (Full closure of the King and Moser qubit depolarizing gap). Let ∆λ (X) =
λX + 1−λ
2 Tr(X)I be the qubit depolarizing channel.
reg

(a) For all λ ∈ [−1/3, 1] and all real r ∈ [1/2, ∞), S r (∆λ ) = βrreg (∆λ ).
(b) For all λ ∈ [0, 1] and all integers r ≥ 2, the regularized average Rényi output entropy (in
bits, base-2 logarithm) exists as a genuine limit and equals
(

)
r + 3(1 − λ)r
2r
−
log
(1
+
3λ)
1
2
reg
lim S r (∆⊗n
,
λ ) = βr (∆λ ) = min 1,
n→∞ n
r−1
9


(a) Exact Regularized Entropy Across All λ ∈ [0, 1]

(b) Closure of King and Moser Table 1 Gaps (cr, dr)

reg

reg

Sr (Δλ) = βr (Δλ) (bits)

1.0

r = 100

0.8

r = 10

0.6
r=4

0.4
0.2

r = 2 (λ2 = 1/√ 3 )

r=3

r = 3 (λ3 = 1/2)

r = 4 (λ4 ≈ 0.458)

r = 10 (λ10 ≈ 0.381)

0.0
0.0

r=2

r → ∞ (λ∞ = 1/3)

0.2

0.4

0.6

Depolarizing parameter λ

0.8

1.0

0.0

EB threshold λ = 1/3
King and Moser [0, cr] ∪ [dr, 1]
Formerly open gap (cr, dr) (now closed)

0.2

0.4

0.6

Depolarizing parameter λ

0.8

1.0

Figure 1: Resolution of the King and Moser qubit depolarizing conjecture (Theorem 3). (a) Exact
reg
regularized output entropy S r (∆λ ) = βrreg (∆λ ) in bits across all λ ∈ [0, 1] for r = 2, 3, 4, 10 and
r → ∞. (b) The formerly open King and Moser gaps (cr , dr ) from Table 1 of [5] (red), which
grow toward (1/3, 1) as r → ∞, are now completely closed.
and for any sequence of Haar-random pure states |ϕn ⟩ ∈ (C2 )⊗n ,

1
Sr ∆⊗n
(|ϕn ⟩⟨ϕn |) −→ βrreg (∆λ )
λ
n

almost surely and in Lq for all q ∈ [1, ∞).

In particular, for every integer r ≥ 2, equality holds across the entire formerly open interval
(cr , dr ) of King and Moser’s Theorem 6(b) and Table 1 (where cr solves hr (cr ) = 2 with
(1+3dr )r +3(1−dr )r
dr
1−λ r
r
r
√
hr (λ) := ( 1+3λ
= 1−d
2 ) + 3( 2 ) and dr ∈ (cr , 1) solves
4r
2 + 2 ), and the
√
reg
unique non-analytic
√ transition point of λ 7→ S r (∆λ ) on [0, 1] is λr = cr ∈ (1/3, 1/ 3] (for
example, λ2 = 1/ 3 and λ3 = 1/2).
Proof. Part (a) follows immediately from Theorem 2(a) because ∆λ is CPTP for all λ ∈ [−1/3, 1].
For part (b), King and Moser’s Theorem 6(a) [5] proves that limn→∞ n1 βr (∆⊗n
λ ) exists and
equals (3) for all integers r ≥ 2 and all λ ∈ [0, 1]. Theorem 2(a) and (b) immediately transfer this
⊗n
1
q
limit to n1 S r (∆⊗n
λ ) and to the random variables n Sr (∆λ (|ϕn ⟩⟨ϕn |)) almost surely and in L . On
1−λ r
3r 1+3λ r−1
r
′
r−1 >
[0, 1], the function hr (λ) := ( 1+3λ
−( 1−λ
2 ) +3( 2 ) has derivative hr (λ) = 2 ( 2 )
2 )
r
r
0 for λ ∈ (0, 1], with hr (1/3) = 1 + 3(1/3) ≤ 4/3 < 2 (for r ≥ 2)
√ and hr (1) = 2 ≥ 4 > 2; hence
there is a unique root λr = cr ∈ (1/3, 1). Moreover, at λ∗ := 1/ 3 we have h1 (λ∗ ) = h2 (λ∗ ) = 2,
and s 7→ hs (λ∗ ) is convex on√[1, ∞), so hr (λ∗ ) ≥ 2 for every r ≥ 2; strict monotonicity of hr
in λ therefore yields λr ≤ 1/ 3. Because the branch above λr has strictly negative derivative
−h′r (λr )/((r − 1)(ln 2) hr (λr )) < 0 while the constant branch has derivative 0, λr is the unique
reg
point of non-differentiability of λ 7→ S r (∆λ ) on [0, 1].

4

Sharpness of the Universal Bound and Non-Commuting Limits

We now show that the universal non-asymptotic upper bound CLO (r) in Theorem 1 is asymptotically sharp as r → ∞ and has the exact pole order as r → 1+ .
Theorem 4 (Explicit sharpness witness and asymptotic optimality). For integers D ≥ 2 and
M ≥ 1, define the entanglement-breaking CPTP channel ED,M : MD (C) → MM +1 (C) by
ED,M (ρ) := ⟨e1 |ρ|e1 ⟩ |0⟩⟨0| + Tr (ID − |e1 ⟩⟨e1 |)ρ

M
 1 X
|j⟩⟨j|,
M
j=1

10

(21)


where |e1 ⟩ is the first standard basis vector of CD and {|0⟩, |1⟩, . . . , |M ⟩} is an orthonormal basis
of CM +1 . For every real r ∈ (1, ∞):
P
ln Γ(r+1)+rγ
1
(a) Exact finite-D and large-D limits: With HD−1 := D−1
,
k=1 k and L(r) :=
r−1

ln Γ(r + 1) + ln Γ(D) − ln Γ(D + r) + rHD−1
lim S r (ED,M ) − βr (ED,M ) = LD (r) :=
M →∞
r−1
∆rad (D, r)
= L(r) −
,
(22)
r−1
and limD→∞ LD (r) = L(r).
(b) Exact difference and asymptotic optimality as r → ∞: For every D ≥ 2, the gap between
the finite-D upper bound CLO,D (r) := CLO (r) − ∆rad (D, r)/(r − 1) of Theorem 1 and the
witness limit LD (r) is independent of D:
ln √Γ(r+1/2)
+ 2r ln 2
π Γ(r+1)

!

ln 2r
r
CLO,D (r) − LD (r) = CLO (r) − L(r) =
=
for r ∈ N≥2 .
r−1
r−1
(23)
As r → ∞, CLO (r) = ln r + (γ + 2 ln 2 − 1) + o(1) and L(r) = ln r + (γ − 1) + o(1), so
CLO (r) − L(r) → 2 ln 2 ≈ 1.386294 and CLO (r)/L(r) → 1.
(c) Exact pole order as r → 1+ : As r → 1+ ,
lim (r − 1) CLO (r) = γ + ln 2 ≈ 1.270363,

r→1+

lim (r − 1) L(r) = γ ≈ 0.577216,

r→1+

with residue ratio (γ + ln 2)/γ ≈ 2.2008. Consequently, no dimension-free upper bound on
S r (E) − βr (E) can remain bounded as r → 1+ .
P
Proof. The map ED,M has the measure-and-prepare form 1k=0 σk Tr(Ek ρ) with POVM E0 =
1 PM
|e1 ⟩⟨e1 |, E1 = ID − |e1 ⟩⟨e1 | and output density matrices σ0 = |0⟩⟨0|, σ1 = M
j=1 |j⟩⟨j|, so it
is CPTP and entanglement-breaking.
(a) For |ϕ⟩ ∼ Haar(S2D−1 ),P
set T := |⟨e1 |ϕ⟩|2 . Writing ϕ = G/∥G∥2 with G ∼ NR (0, I2D ),
D
2
|G1 |2 ∼ Gamma(1, 1/2) and
j=2 |Gj | ∼ Gamma(D − 1, 1/2) are independent, so T ∼
Beta(1, D − 1) with density (D − 1)(1 − t)D−2 on (0, 1). For each M ≥ 1,

fM (T ) := Tr ED,M (|ϕ⟩⟨ϕ|)r = T r + (1 − T )r M 1−r .
Because r > 1, as M → ∞ we have M 1−r ↓ 0 and 0 < T r ≤ fM (T ) ≤ 1 on T ∈ (0, 1]. Hence
fM (T ) ↓ T r monotonically and boundedly, so dominated convergence yields
Z 1
lim E[fM (T )] = E[T r ] = (D − 1)
tr (1 − t)D−2 dt
M →∞

0

Γ(r + 1)Γ(D − 1)
Γ(r + 1)Γ(D)
= (D − 1)
=
.
Γ(D + r)
Γ(D + r)
d
Similarly, r ln T ≤ ln fM (T ) ≤ 0 on (0, 1] with E[| ln T |] = −E[ln T ] = − ds
E[T s ] = −(ψ(1) −
s=0
ψ(D)) = HD−1 < ∞ (since ψ(1) = −γ and ψ(D) = −γ + HD−1 ). By dominated convergence,
limM →∞ E[ln fM (T )] = r E[ln T ] = −rHD−1 . Therefore

 ln E[T r ] − r E[ln T ]
lim S r (ED,M ) − βr (ED,M ) =
M →∞
r−1
ln Γ(r + 1) + ln Γ(D) − ln Γ(D + r) + rHD−1
.
=
r−1
11


(b) Sharpness Across All r ∈ (1, ∞)

(a) Universal Bound CLO(r) vs. Witness L(r)
Universal upper bound CLO(r)
Explicit witness L(r) (D, M)
Gap → 2ln 2 as r → ∞

12
10
8
6
4
2
0

Ratio CLO(r)/L(r)
Asymptotic optimum 1 (r → ∞)
Pole residue ratio (γ + ln 2)/γ ≈ 2.201

2.2

Tightness ratio CLO(r)/L(r)

Non-asymptotic gap bound (nats)

14

2.0
1.8
1.6
1.4
1.2
1.0

101

R\'enyi order r (log scale)

102

101

102

R\'enyi order r (log scale)

103

Figure 2: Comparison between the universal non-asymptotic upper bound CLO (r) (Theorem 1)
and the explicit entanglement-breaking witness limit L(r) (Theorem 4). (a) Both bounds in
nats across r ∈ (1.12, 100], with CLO (r) − L(r) → 2 ln 2 as r → ∞. (b) The tightness ratio
CLO (r)/L(r) decreases from the pole residue ratio (γ + ln 2)/γ ≈ 2.2008 as r → 1+ toward the
asymptotic optimum 1 as r → ∞.
Substituting HD−1 = ψ(D) + γ yields the second equality in (22). By Stirling’s asymptotic
ln Γ(D+r)−ln Γ(D) = r ln D+Or (D−1 ) and the harmonic asymptotic HD−1 = ln D+γ+O(D−1 ),
we have ∆rad (D, r) = Or (D−1 ) → 0 as D → ∞, whence limD→∞ LD (r) = L(r).
(b) Subtracting (22) from CLO,D (r) cancels both −∆rad (D, r)/(r − 1) and rγ/(r − 1), leaving
√
the first equality in (23). For any integer r ≥ 2, using Γ(r +1/2)/ π = (2r −1)!!/2r , Γ(r +1) = r!,


Γ(r+1/2)
2r
r
√
and the identity (2r − 1)!! 2r = 2r
r r! gives πΓ(r+1) · 4 = r , proving the parenthetical identity
in (23). Stirling’s formula ln Γ(z+1) = z ln z−z+O(ln z) gives CLO (r) = ln r+(γ+2 ln 2−1)+o(1),
L(r) = ln r + (γ − 1) + o(1), CLO (r) − L(r) → 2 ln 2, and CLO (r)/L(r) → 1.
(c) As r → 1+ , the numerators of CLO (r) and L(r) converge respectively to ln Γ(3/2) −
1
2 ln π + γ + 2 ln 2 = − ln 2 + γ + 2 ln 2 = γ + ln 2 and ln Γ(2) + γ = γ.
Remark 2 (Non-commuting limits at r → 1+ and Tkocz’s complex S-inequality). Theorem 1(a)
shows S 1 (E) − β1 (E) = 0 identically for every fixed finite-dimensional channel E, whereas
Theorem 4(c) shows supE (S r (E) − βr (E)) ≥ L(r) ∼ γ/(r − 1) → ∞ as r → 1+ (leaving the
optimal residue bracketed in [γ, γ + ln 2] and the optimal r → ∞ additive constant bracketed
in [γ − 1, γ + 2 ln 2 − 1]). Even at fixed D ≥ 2, (r − 1)LD (r) → HD−1 − ln D > 0 as r → 1+ ,
yielding the stark non-commuting limits


lim lim S r (ED,M ) − βr (ED,M ) = 0.
lim lim S r (ED,M ) − βr (ED,M ) = +∞,
r→1+ M →∞

M →∞ r→1+

On ED,M , taking r → 1+ first preserves M 1−r → 1 and sends fM (T ) → 1, whereas taking
M → ∞ first suppresses (1 − T )r M 1−r → 0 and leaves T r whose expectation approaches
1/D ̸= 1.
Furthermore, Lemma 1 shows that every unit ball {g ∈ CD : ∥g∥E,r ≤ 1} is not merely
R-symmetric but C-circular. Replacing the real strip {|x1 | ≤ a} of Latala and Oleszkiewicz [6] by
the complex cylinder {|z1 | ≤ a} in CD (whose radial norm |z1 | satisfies ln E[|z1 |2r ]−2r E[ln |z1 |] =
ln Γ(r + 1) + rγ = (r − 1)L(r)) would improve CLO (r) all the way to L(r), which Theorem 4 shows
is sharp. Thus, if the unrestricted complex S-inequality conjecture of Tkocz [10] (established for
unconditional sets by Nayar and Tkocz [7]) holds for all closed C-circular convex sets in CD ,
then L(r) is the exact dimension-free supremum of S r (E) − βr (E) over all finite-dimensional
quantum channels for every r > 1.
12


5

Certified Numerical Constants and Verification Scope

All numerical constants, rational interval bounds, high-precision cross-checks, adversarial negative
controls, and discrete algebraic proofs are archived in the accompanying MIT-licensed repository
at https://github.com/lluiseriksson/king-moser-average-output-entropy (tagged re(2)
lease v1.1.0). Table 1 records zero-float rational-interval certified values of CLO (r), CLO (r),
L(r), and CLO (r)/L(r); Table 2 certifies the King and Moser Table 1 gap endpoints (cr , dr ) and
concentration offsets K0 (r) to six decimal places; and Table 3 summarizes the exact supporting
scope of the pure Init-only Lean 4.36.0 formalization (verified with -DwarningAsError=true,
zero sorry/admit/native decide, and strict axiom whitelist ⊆ {propext, Quot.sound}). Every numerical cell in Tables 1, 2, and 4 is verified by row- and column-indexed parsing in the
TeX parity check of verify/verify zero float.py.
Table 1: Zero-float exact rational-interval certified values of CLO (r) (nats and bits), witness limit
L(r) (nats), and ratio CLO (r)/L(r), verified cell-by-cell against verify/verify zero float.py
(L(1/2) is marked n/a because Theorem 4 applies to r > 1).
(2)

r

CLO (r) (nats)

CLO (r) (bits)

L(r) (nats)

CLO (r)/L(r)

1/2
3/2
2
3
4
5
10
100

0.818780
4.745800
3.639338
3.259569
3.245137
3.300750
3.667040
5.628426

1.181250
6.846742
5.250455
4.702565
4.681743
4.761975
5.290421
8.120102

n/a
2.301013
1.847579
1.761703
1.828972
1.918393
2.319619
4.257181

n/a
2.062483
1.969788
1.850237
1.774296
1.720581
1.580880
1.322102

Table 2: Zero-float certified endpoints (cr , dr ) of the formerly open gap in King and Moser [5],
Table 1, now closed unconditionally by Theorem 3, alongside certified values of K0 (r) from (17).

A

r

cr = λr

dr

Closed gap width dr − cr

K0 (r)

2
3
4
10
100

0.577350
0.500000
0.457861
0.381181
0.337970

0.731702
0.834952
0.878293
0.952790
0.995369

0.154351
0.334952
0.420431
0.571608
0.657399

0.685130
0.846183
0.975595
1.408785
2.544688

Certified Finite-D Witness Constants

For reproducibility of Theorem 1 and Theorem 4, Table 4 lists certified six-decimal values of the
radial correction ∆rad (D, r), the finite-D upper bound CLO,D (r) = CLO (r) − ∆rad (D, r)/(r − 1),
and the finite-D witness limit LD (r) = L(r) − ∆rad (D, r)/(r − 1). Note the exact rational
cancellations CLO,3 (2) = 3 and CLO,4 (3) = 11/4 = 2.75, which arise directly from ln 12−ln 12 = 0
and ln 120 − ln 120 = 0 in (12).

References
[1] G. Aubrun, S. J. Szarek, and E. M. Werner, Hastings’s additivity counterexample via
Dvoretzky’s theorem, Commun. Math. Phys. 305 (2011), 85-97.
13


Table 3: Supporting discrete and algebraic propositions machine-checked in pure Init-only
Lean 4.36.0 (standard axioms ⊆ {propext, Quot.sound}). Neither Lemmas 1 and 2 nor Theorems 1, 2, 3, and 4 are formalized in full analytic form in Lean 4; all real-variable, measuretheoretic, and Gaussian S-inequality [6] steps are proved analytically in the text.
Supports

Lean 4 declaration (KingMoser.*)

Formal Lean statement (domain &
external link)

Lemma 1(c)

dephasing triangle fails below half

Lemma 2(a)

single crossing kernel nonneg

Lemma 2(a)

weightedCrossingSum nonneg

Theorem 3

depol r2 identity, depol r3 exact root

Theorem 3

depol eb boundary all r,
depol derivative nonneg

Theorem 3

depol r2 gap witness *,
depol r3 gap witness upper
beta moment numerator

∀k ∈ N, k ≥ 2 ⇒ 2 < 2k (discrete
r = 1/(2k) arithmetic; channel map
external)
(tp0 − tp )d ≥ 0 for t, t0 , d ∈ Z, p ∈ N
under crossing sign hypotheses (real
integral external)
Nonnegativity of finite Z-weighted
crossing sums
Z identity depolNum 2 a b = 4(b2 + 3a2 )
and depolNum 3 1 2 = 128 (real roots
external)
∀r ≥ 1, depolNum r 1 3 ≤ 2 · 6r and
(b − a)r ≤ (b + 3a)r over Z (calculus
external)
Closed integer inequalities bracketing
c2 , d2 , d3 (root definitions external)
∀D ≥ 2, r ∈ N, (D − 1) r! (D − 2)! =
r! (D − 1)! (Beta integration
 external)
∀r ∈ N, (2r − 1)!! 2r = 2r
r!
r
(Stirling/Gamma step external)

Theorem 4(a)
Theorem 4(b)

oddDoubleFact mul pow2 eq
centralBinom mul fact

Table 4: Zero-float certified finite-D
 radial corrections and witness limits (in nats). For each
2r
fixed r, CLO,D (r) − LD (r) = ln r /(r − 1) is independent of D.
D

r

∆rad (D, r)

LD (r) (nats)

CLO,D (r) (nats)

2
3
4
10
100
100

2
2
3
2
2
4

0.946191
0.639338
1.019139
0.196975
0.019967
0.079345

0.901388
1.208241
1.252134
1.650603
1.827612
1.802524

2.693147
3.000000
2.750000
3.442363
3.619371
3.218689

14


[2] M.-D. Choi, Completely positive linear maps on complex matrices, Linear Algebra Appl. 10
(1975), 285-290.
[3] M. B. Hastings, Superadditivity of communication capacity using entangled inputs, Nat.
Phys. 5 (2009), 255-257.
[4] P. Hayden, D. W. Leung, and A. Winter, Aspects of generic entanglement, Commun. Math.
Phys. 265 (2006), 95-117.
[5] C. King and D. K. Moser, Average output entropy for quantum channels, J. Math. Phys. 52
(2011), 112202 (arXiv:1105.2282v2).
[6] R. Latala and K. Oleszkiewicz, Gaussian measures of dilatations of convex symmetric sets,
Ann. Probab. 27 (1999), 1922-1938.
[7] P. Nayar and T. Tkocz, The unconditional case of the complex S-inequality, Israel J.
Math. 197 (2013), 99-106 (arXiv:1202.2142).
[8] M. B. Ruskai, S. Szarek, and E. Werner, An analysis of completely-positive trace-preserving
maps on M2 , Linear Algebra Appl. 347 (2002), 159-187.
[9] M. B. Ruskai, Qubit entanglement breaking channels, Rev. Math. Phys. 15 (2003), 643-662
(arXiv:quant-ph/0302032).
[10] T. Tkocz, Gaussian measures of dilations of convex rotationally symmetric sets in Cn ,
Electron. Commun. Probab. 16 (2011), 38-49.

15
