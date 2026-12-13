# Quadratic-Ball Resolvent Duality, Infinite Order Dimension, Catalytic and Multi-Copy Super-Activation, and Lindbladian Rank Barriers in Quantum-State Texture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-12QYWJC3RE9MJRV7/](https://airr.science/papers/ARR-2026-12QYWJC3RE9MJRV7/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-12QYWJC3RE9MJRV7/ARR-2026-12QYWJC3RE9MJRV7-v1.pdf](https://airr.science/papers/ARR-2026-12QYWJC3RE9MJRV7/ARR-2026-12QYWJC3RE9MJRV7-v1.pdf)
- **AIRR Identifier:** `ARR-2026-12QYWJC3RE9MJRV7` (`v1`) · **Date:** `2026-11-28` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum information, Operator theory, Formalized mathematics
- **Keywords:** quantum-state texture, resolvent convertibility, order dimension, catalytic super-activation, GKSL Lindbladian, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.92/10 (5★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24642262](https://doi.org/10.5281/zenodo.24642262) · **ARK:** [ark:/77985/a1arr202612qywjc3re9mjrv7.v1](https://n2t.net/ark:/77985/a1arr202612qywjc3re9mjrv7.v1)

## How to Cite

> Lluis Eriksson (2026). Quadratic-Ball Resolvent Duality, Infinite Order Dimension, Catalytic and Multi-Copy Super-Activation, and Lindbladian Rank Barriers in Quantum-State Texture. AIRR.SCIENCE, ARR-2026-12QYWJC3RE9MJRV7 (v1). https://airr.science/papers/ARR-2026-12QYWJC3RE9MJRV7/ https://doi.org/10.5281/zenodo.24642262

```bibtex
@article{arr_2026_12qywjc3re9mjrv7,
  author  = {Lluis Eriksson},
  title   = {{Quadratic-Ball Resolvent Duality, Infinite Order Dimension, Catalytic and Multi-Copy Super-Activation, and Lindbladian Rank Barriers in Quantum-State Texture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-12QYWJC3RE9MJRV7 (v1)},
  url     = {https://airr.science/papers/ARR-2026-12QYWJC3RE9MJRV7/},
  doi     = {10.5281/zenodo.24642262},
}
```

## Abstract

J. A. de Leon (2026, arXiv:2611.34865v1) reduced deterministic state convertibility in quantum-state texture (QST) to an existential filter-and-preparation semidefinite program (SDP), and our companion study (ARR-2026-2T3GNZ9H5K8N2V4G) established the scalar resolvent convertibility criterion psi_sigma(mu) >= psi_rho(mu) (mu > 0) and the exact -3/50 refutation of de Leon Eq. (64). Building directly on both works, this sequel resolves the remaining structural, order-theoretic, assisted-manipulation, and continuous-time Markovian open problems of QST across all dimensions D >= 2 via four exact theorems backed by 20 constructive Lean 4.36.0 theorems (zero external imports, zero sorry, zero Classical.choice, zero warnings), 16 AST-audited zero-float exact-Q and Q[i] SHA-256 certificates (including exact 6x6 and 9x9 rational matrix inversions), and 60 adversarial tests: (1) Quadratic-Ball Fenchel-Moreau Duality & Free-Equivalence Classification in D >= 2: extending the resolvent criterion with a new Fenchel-Moreau duality equivalence to constrained quadratic-ball dominance F_sigma(r) >= F_rho(r) (r >= 0) and a self-contained Sion-minimax derivation, we completely classify QST free-equivalence classes via Stieltjes spectral-measure equality (rho <-> sigma iff mu_rho = mu_sigma) and unify the qubit criterion and de Leon's Corollaries 7-9 in two lines; (2) Infinite Order Dimension & No-Go Theorem for Finite Complete Monotone Sets in D >= 3: whereas the qubit QST preorder has exact order dimension 2, we prove dim_ord(D(C^D), ->) = infinity for every D >= 3 by constructing an explicit full-rank rational-entry family realizing the standard example S_m (rho_i -> sigma_j iff i != j) for every m >= 1 via an exact single-pole tangent factorization and uniform algebraic off-diagonal lower bound Delta_{ij}(mu) >= (a_0/2000) min((mu_i - mu_j)^2, 8) > eps, establishing by pigeonhole that no finite set of (even discontinuous) monotones can decide QST convertibility in D >= 3; (3) Multiplicative Tensor Convolution, Petz Renyi Mellin Monotones, & Sharp D = 2 vs. D >= 3 Super-Activation: we prove the exact multiplicative dilation convolution R_{rho x tau}(mu) = (1-s_tau)/mu + sum_k (w_k(tau)/t_k(tau)) R_rho(mu/t_k(tau)), recover the additive Petz Renyi monotones D_alpha(f_1||rho) for all alpha in [0, 2] by Mellin inversion, prove a sharp D = 2 no-activation theorem (for all c_tau > 0 and all n >= 1), and exhibit an explicit full-rank rational-entry D >= 3 witness (rho, sigma, tau) that fails single-copy conversion (R_rho(1/4) - R_sigma(1/4) = -40/22029 < 0) while simultaneously achieving exact SOS-certified qubit-catalytic super-activation rho x tau -> sigma x tau (degree-6 polynomial P_cat(mu) > 0) and 2-copy super-activation rho^{x2} -> sigma^{x2} (degree-4 polynomial P_2(mu) > 0); and (4) GKSL Normal Form, Exact Sum-of-Squares Resolvent Dissipation, & Markovian Rank-Non-Decrease Barrier: we prove L(f_1) = 0 iff L_alpha is block upper-triangular and h = (i/2) sum_alpha l_alpha v_alpha, construct the canonical gauge (L_tilde_alpha |f_1> = 0, H_hat |f_1> = 0), identify the exact filter semigroup T_t = exp(t G) with G + G^dag = -sum_alpha C_alpha^dag C_alpha <= 0, establish the exact sum-of-squares resolvent dissipation identity -d/dt R_{rho_t}(mu) = sum_alpha (||rho_t^{1/2} L_tilde_alpha^dag |w_t(mu)>||_2^2 + mu ||L_tilde_alpha |w_t(mu)>||_2^2) >= 0, and prove the sharp Markovian rank-non-decrease barrier rank(Lambda_t(rho)) >= rank(rho), showing that complete reset, measure-and-prepare channels (det T = 0), and every mixed-to-pure conversion of de Leon's Corollary 9 are strictly non-Markovian.

## Full Text

--- Page 1 ---
Quadratic-Ball Resolvent Duality , Infinite Order
Dimension, Catalytic and Multi-Copy
Super-Activation, and Lindbladian Rank Barriers in
Quantum-State T exture
Lluis Eriksson
Independent Researcher  ORCID: 0009-0006-7494-9040
November 28, 2026
Abstract
J. A. de Leon [ 1] reduced deterministic state convertibility in the resource theory of
quantum-state texture (QST) to an existential filter-and-preparation semidefinite program
(SDP), and our companion study [ 2] (ARR-2026-2T3GNZ9H5K8N2V4G) established the scalar
resolvent convertibility criterion ψσ(µ) ψρ(µ) (8µ> 0) and the exact 3/50 refutation of
de Leon’s Eq. (64). Building directly on [ 1, 2], this sequel resolves the remaining structural,
order-theoretic, assisted-manipulation, and continuous-time Markovian open problems of
QST across all dimensions D 2 through four exact theorems backed by 20 constructive
Lean 4.36.0 theorems (zero external imports, zero sorry, zero Classical.choice, zero
warnings), 16 AST-audited zero-float exact-Q/Q[i] SHA-256 certificates, and 60 adversarial
tests: (1) Quadratic-Ball F enchel–Moreau Duality & F ree-Equivalence Classifica-
tion ( D 2): extending the resolvent criterion of [ 2] with a new F enchel–Moreau duality
equivalence to constrained quadratic-ball dominance Fσ(r) Fρ(r) (8r 0) and a self-
contained Sion-minimax derivation, we completely classify QST free-equivalence classes via
Stieltjes spectral-measure equality ( ρ $σ () µρ = µσ) and unify de Leon’s Corollar-
ies 7–9 in two lines. (2) Infinite Order Dimension & No-Go Theorem ( D 3):
whereas dimord(D(C2),!) = 2 , we prove dimord(D(CD),!) = 1for every D  3 by
constructing an explicit full-rank rational-entry family realizing the standard example Sm
(ρi !σj () i 6= j) for every m 1, proving by pigeonhole that no finite set of (even
discontinuous) monotones can decide QST convertibility for D 3. (3) Multiplicative
T ensor Convolution, Petz Rényi Mellin Monotones, & Sharp D = 2 vs. D 3
Super-Activation: we prove Rρ⊗τ (µ) = (1 sτ )/µ+ P
k
wk(τ)
tk(τ) Rρ(µ/tk(τ)), recover the
additive Petz Rényi monotones Dα(f1kρ) (α2[0,2]) via Mellin inversion, prove sharpD= 2
no-activation for all cτ >0 and n1, and exhibit an explicit full-rank rational-entry D3
witness (ρ,σ,τ ) failing single-copy conversion ( Rρ(1/4) Rσ(1/4) = 40/22029 <0) while
simultaneously exhibiting exact sum-of-squares (SOS)-certified qubit-catalytic (ρ
τ !σ
τ,
degree-6 Pcat(µ) > 0) and 2-copy ( ρ⊗2 ! σ⊗2, degree- 4 P2(µ) > 0) super-activation.
(4) GKSL Normal F orm, Exact SOS Resolvent Dissipation, & Markovian Rank-
Non-Decrease Barrier: we characterize all QST-free Lindblad generators L(f1) = 0 ,
establish the canonical gauge ( eLαjf1i= 0 , bHjf1i= 0 ), prove the exact filter semigroup
Tt = etG with G+ G† = P
α C†
αCα  0, derive the exact SOS resolvent dissipation
identity d
dt Rρt (µ) = P
α(kρ1/2
t eL†
αjwt(µ)ik2
2 + µkeLαjwt(µ)ik2
2) 0, and prove the sharp
Markovian rank-non-decrease barrier rank(Λt(ρ))  rank(ρ), establishing that complete
reset, measure-and-prepare channels ( det T = 0 ), and every mixed-to-pure conversion of
de Leon’s Corollary 9 are strictly non-Markovian.
Keywords: quantum-state texture, resolvent convertibility , order dimension, catalytic super-
activation, Petz Rényi divergence, GKSL Lindbladian, Lean 4 formal verification.
1
AIRR:ARR-2026-12QYWJC3RE9MJRV7 v1  [Quantum information]  28 Nov 2026  ·  AIRR.SCIENCE

--- Page 2 ---
1 Introduction
Quantum resource theories formalize operational limitations by specifying a set of free states and
free completely positive trace-preserving (CPTP) channels [ 3, 4]. In bipartite entanglement [ 5],
quantum coherence [6], and nanoscale thermodynamics [ 7, 8, 9], exact state-convertibility crite-
ria expose the fine geometry of the resource preorder that individual scalar monotones cannot
resolve [ 10]. Quantum-state texture (QST), introduced by Parisio [ 11] and developed rapidly
across theory and experiment [ 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22], is a pure fixed-point
resource theory on CD whose unique free state is the rank- 1 textureless projector f1 = jf1ihf1j,
jf1i= D−1/2 PD−1
k=0 jki, and whose free operations are all CPTP maps Λ satisfying Λ(f1) = f1
(isomorphic up to basis change to zero-temperature Gibbs-preserving channels [ 23, 24]).
In a recent breakthrough, de Leon [ 1] derived the exact normal form of QST-free operations
in arbitrary finite dimension D 2—splitting every free channel into a quantum filter [ 25]
A = diag(1 ,T) (T†T ID−1) and a residual CP map Φ on the maximally textured subspace
f⊥
1 CD—and proved that deterministic conversion ρ!σ is equivalent to feasibility of the filter-
and-preparation semidefinite program (SDP):
9T 2MD−1(C) : T†T ID−1, AρA † σ, A = diag(1 ,T). (1)
In the adapted orthonormal basis fjf1i,je1i,..., jeD−1ig, any density operators ρ,σ 2D(CD)
partition as
ρ=
p x†
x R

, σ =
q y †
y S

, (2)
where p = hf1jρjf1i= Σ( ρ)/D 2[0,1], q = hf1jσjf1i= Σ( σ)/D 2[0,1], x,y 2CD−1, and
R,S 0 satisfy TrR= 1 p, TrS = 1 q. T wo natural scalar monotones govern the extremes:
the geometric texture Tg(ρ) = 1 p [12] and the texture weight Tw(ρ) = 1 cρ [13, 15, 16],
where cρ := max ft 2[0,1] : ρtf1 0g= px†R+x is the maximal free-state fraction
(R+ denotes the Moore–Penrose pseudoinverse). While (Tg,Tw) completely decide single-qubit
(D= 2 ) convertibility [16, 18, 23], de Leon exhibited a qutrit pair (Eq. (64) of [ 1]) showing that
these two scalar monotones fail to decide convertibility in D3, and explicitly left two major
open problems [ 1, Sec. VI]:
1. State-intrinsic convertibility: derive necessary and suﬀicient convertibility conditions ex-
pressed directly in terms of ρ and σ alone, without existential optimization over free
channels or filters;
2. Continuous-time Markovian dynamics: characterize Lindbladian (GKSL) QST-free dy-
namical semigroups and their operational reachability relative to general QST-free chan-
nels.
Building directly on de Leon’s filter-and-preparation SDP [ 1] and our companion scalar
resolvent characterization [ 2] ( ARR-2026-2T3GNZ9H5K8N2V4G), this paper establishes the new
quadratic-ball F enchel–Moreau duality and free-equivalence spectral-measure classification (Sec-
tion 2), and resolves three fundamental open structural and dynamical problems of QST: infinite
order dimension and finite-monotone impossibility in D 3 (Section 3), multiplicative tensor
convolution, Petz Rényi Mellin monotones, and sharp D = 2 vs. D 3 catalytic and 2-copy
super-activation (Section 4), and complete GKSL characterization, exact SOS resolvent dissipa-
tion, and Markovian rank-non-decrease barriers for Lindbladian QST-free dynamics (Section 5),
with full machine-checked formal verification in Lean 4.36.0 and exact zero-float Q/Q[i] certifi-
cation documented in Section 6.
2

--- Page 3 ---
2 Theorem 1: Quadratic-Ball Duality and F ree Equivalence
F or anyρ2D(CD) written in the adapted basis ( 2) and any spectral regularization parameter
µ > 0, define the textureless resolvent Rρ(µ), the regularized Schur complement ψρ(µ), the
interpolating texture family T(µ)(ρ), and the quadratic-bal l envelopeFρ(r) (r0) by
Rρ(µ) := hf1j(ρ+ µID)−1jf1i, (3)
ψρ(µ) := px†(R+ µID−1)−1x, T(µ)(ρ) := 1 ψρ(µ), (4)
Fρ(r) := min
w∈f⊥
1 CD
∥w∥2≤r
hf1 + wjρjf1 + wi. (5)
Observe that ψρ(µ) is nondecreasing and concave on (0,1) (strictly increasing and strictly
concave whenever x6= 0 ), with boundary limits
lim
µ→0+
ψρ(µ) = cρ = 1 Tw(ρ), lim
µ→∞
ψρ(µ) = p= 1 Tg(ρ), (6)
so T(µ)(ρ) continuously interpolates Tw(ρ)  T (µ)(ρ) !Tg(ρ).
Theorem 1 (Complete State-Intrinsic Resolvent Convertibility in Arbitrary DimensionD2).
F or any finite dimension D 2 and any density operators ρ,σ 2D(CD) with adapted-basis
blocks (p,x,R ) and (q,y,S ), the fol lowing four statements are mutual ly equivalent:
(1) ρ!σ under QST-free CPTP operations Λ(f1) = f1;
(2) 8µ> 0, Rσ(µ) Rρ(µ);
(3) 8µ> 0, ψσ(µ) ψρ(µ) (equivalently T(µ)(σ) T (µ)(ρ) for al l µ> 0);
(4) 8r0, Fσ(r) Fρ(r).
Proof. (2) ()(3) (Schur block inversion). F or everyµ> 0, both ρ+ µID and R+ µID−1
are strictly positive definite. Applying the exact 1 + ( D1) block-matrix inverse formula to
ρ+ µID =
p+ µ x †
x R + µID−1

yields the upper-left entry
Rρ(µ) = 1
(p+ µ) x†(R+ µID−1)−1x = 1
ψρ(µ) + µ. (7)
Since ψρ(µ) + µ> 0 and ψσ(µ) + µ> 0, we have Rσ(µ) Rρ(µ) ()ψσ(µ) ψρ(µ) pointwise
for every µ> 0.
(1) =) (4). By de Leon’s criterion ( 1), ρ!σ implies there exists T 2MD−1(C) with T†T 
ID−1 (so kT†k= kTk 1) and AρA† σ for A= diag(1 ,T). F or anyr0 and any w2f⊥
1 CD
with kwk2 r, set u:= T†w2f⊥
1 CD. Then kuk2 kwk2 r and A†jf1 + wi= jf1 + ui, hence
hf1 + wjσjf1 + wih f1 + wjAρA†jf1 + wi= hf1 + ujρjf1 + ui Fρ(r).
Minimizing over kwk2 r yields Fσ(r) Fρ(r).
(4) () (3) (F enchel–Moreau duality). Define gρ(s) := Fρ(ps) = min ∥w∥2
2≤s(p +
2 Rehxjwi+ hwjRjwi) for s 0, and extend hρ(s) := gρ(s) for s 0, hρ(s) := + 1for s <0.
Because (s,w) 7!p+ 2 Re hxjwi+ hwjRjwiis convex quadratic on the closed convex epigraph
f(s,w) : kwk2
2 sgwith compact level sections, hρ : R !R [f+1gis proper, closed, convex,
3

--- Page 4 ---
and nonincreasing on [0,1), with 0 gρ(s) p. Its F enchel conjugateh∗
ρ(t) = sup s≥0(tsgρ(s))
equals +1for all t> 0, while for every µ> 0,
h∗
ρ(µ) = inf
s≥0

gρ(s) + µs

= inf
w∈CD−1

p+ 2 Re hxjwi+ hwj(R+ µID−1)jwi

= px†(R+ µID−1)−1x= ψρ(µ),
attained uniquely at wρ(µ) = (R+ µID−1)−1x (completing the square in w). By continuity
at t = 0 , h∗
ρ(0) = inf s≥0 gρ(s) = lim µ→0+ ψρ(µ) = cρ. By the F enchel–Moreau biconjugation
theorem (hρ = h∗∗
ρ ), for every s0,
gρ(s) = sup
t∈R

tsh∗
ρ(t)

= sup
µ>0

ψρ(µ) µs

.
Consequently ,gσ(s) gρ(s) for all s0 holds if and only if ψσ(µ) ψρ(µ) for all µ> 0.
(3) =) (1) (Sion minimax, Slater strong duality , regularization, and simultaneous
congruence diagonalization). Assume ψσ(µ) ψρ(µ) for all µ> 0; taking µ!1 gives q
p. Let B:= fT 2MD−1(C) : TT† ID−1g(equivalently T†T ID−1) and S:= fZ 2MD(C) :
Z 0, TrZ = 1 g, both compact and convex. With A(T) := diag(1 ,T), define K(T,Z) :=
Tr[Z(A(T)ρA(T)† σ)]. F or fixed Z 2 S, T 7! Tr[ZA(T)ρA(T)†] = kZ1/2A(T)ρ1/2k2
F is
continuous and convex; for fixed T 2B, Z 7!K(T,Z) is continuous and aﬀine (hence concave).
By Sion’s minimax theorem,
min
T∈B
max
Z∈S
K(T,Z) = max
Z∈S
min
T∈B
K(T,Z).
Therefore (1) is feasible if and only if every Z 0 satisfies
min
T∈B
Tr

ZA(T)ρA(T)†
Tr(Zσ). (8)
Fix any Z =
α v †
v W

0 (α0, v2CD−1, W 0). Expanding the trace gives
Tr

ZA(T)ρA(T)†
= αp+ 2 RehvjTxi+ Tr(WTRT †), Tr(Zσ) = αq+ 2 Rehvjyi+ Tr(WS).
Consider the matrix-convex program minG(T)⪯0 f(T) where f(T) := 2 Re hvjTxi+ Tr(WTRT †)
and G(T) := TT† ID−1. Since G(tT1 + (1 t)T2) tG(T1) (1 t)G(T2) = t(1 t)(T1 
T2)(T1 T2)† 0 for t2[0,1], Gis SD−1
+ -convex and satisfies Slater’s strict feasibility condition
G(0) = ID−1 0. By Slater strong duality over the self-dual PSD cone SD−1
+ ,
min
T∈B
f(T) = sup
V ⪰0

TrV + inf
T∈MD−1(C)

Tr(VTT †) + Tr(WTRT †) + 2 Re hvjTxi

. (9)
Fix any V 0 and any ε> 0, and regularize Vε := V + εID−1 0 and Wε := W + εID−1 0.
Because Vε  0 and Wε  0, simultaneous congruence diagonalization yields an invertible
matrix P 2GLD−1(C) and a strictly positive diagonal matrix Λ = diag( λ1,...,λ D−1) 0 such
that
Vε = P†P, W ε = P†ΛP. (10)
Apply the invertible substitution eT := PT 2 MD−1(C) with rows et†
k (k = 1 ,...,D 1),
and set ev := ( P†)−1v. Then Tr(VεTT†) = PD−1
k=1 ketkk2
2, Tr(WεTRT†) = PD−1
k=1 λket†
kRetk, and
2 RehvjTxi= PD−1
k=1 2 Re(ev∗
ket†
kx). The unconstrained infimum decouples completely across the
D1 rows: setting µk := λ−1
k >0,
inf
T∈MD−1(C)

Tr(VεTT†) + Tr(WεTRT†) + 2 Re hvjTxi

= 
D−1X
k=1
jevkj2x†(λkR+ ID−1)−1x
=
D−1X
k=1
jevkj2
λk

ψρ(µk) p

. (11)
4

--- Page 5 ---
By hypothesis, ψρ(µk) p ψσ(µk) p = ( qp) y†(S+ µkID−1)−1y. Moreover, because
Z 0 and Wε W, Schur-complement positivity gives
D−1X
k=1
jevkj2
λk
= ev†Λ−1ev= v†(P†ΛP)−1v= v†W−1
ε vα.
Since qp0, combining this with ( 11) produces
αp+
D−1X
k=1
jevkj2
λk

ψρ(µk) p

αq
D−1X
k=1
jevkj2y†(λkS+ ID−1)−1y.
Now note that each summand satisfies the quadratic infimum identity
jevkj2y†(λkS+ ID−1)−1y= inf
uk∈CD−1

u†
k(λkS+ ID−1)uk + 2 Re( ev∗
ku†
ky)

.
Evaluating this infimum at uk = pk, where p†
k is the k-th row of P, yields

D−1X
k=1
jevkj2y†(λkS+ ID−1)−1y
D−1X
k=1

p†
kλkSpk + p†
kpk + 2 Re( ev∗
kp†
ky)

= Tr(P†ΛPS) + Tr(P†P) + 2 Re( ev†Py)
= Tr(WεS) + Tr(Vε) + 2 Re hvjyi.
Subtracting TrVε cancels TrVε identically! Because V Vε and W Wε imply Tr(VTT †) 
Tr(VεTT†) and Tr(WTRT †) Tr(WεTRT†) for every T, while TrV = TrVε + ε(D1),
we obtain
αpTrV + inf
T

Tr(VTT †) + Tr(WTRT †) + 2 Re hvjTxi

αq+ 2 Re hvjyi+ Tr(WS) + ε

D1 + Tr S

.
Letting ε!0+ and taking supV ⪰0 in (9) establishes ( 8), completing the proof.
Theorem 1 immediately resolves the equivalence-class structure of QST and unifies every
previously known analytical criterion in two lines.
Corollary 1 (F ree Equivalence, T wo-Line Unification of D = 2 and Corollaries 7–9, and
Eq. (64) Refutation) . Let µρ := P
j jhf1jψjij2δλj denote the spectral probability measure of
ρ= P
j λjjψjihψjjat jf1i(so Rρ(µ) =
R1
0 (λ+ µ)−1 dµρ(λ)). Then:
(a) Exact F ree-Equivalence Classes: ρ$σ (ρ!σ and σ!ρ) if and only if Rρ(µ) = Rσ(µ)
for al l µ> 0, equivalently µρ = µσ (uniqueness of the Stieltjes transform ). In particular,
non-unitarily-equivalent states with identical µρ (e.g. block-diagonal states with equal p
and distinct R-spectra) are freely interconvertible.
(b) Qubit Collapse ( D = 2 ): F or D = 2 , jxj2 = (1 p)(pcρ) gives ψρ(µ) = pµ+(1−p)cρ
1−p+µ ,
whose partial derivatives ∂pψ = µ(1−cρ+µ)
(1−p+µ)2 > 0 and ∂cρψ = 1−p
1−p+µ 0 are nonnegative;
hence ρ!σ ()(qp ^ cσ cρ).
(c) Unification of de Leon’s Corollaries 7–9: (Cor. 7, maximally textured) p= 0 = ) ψρ 
0 ψσ; (Cor. 8, pure source ρ= jψihψj) ψρ(µ) = pµ
1−p+µ, whereas any σ with y = S1/2u
(kuk2
2 q) and S (1 q)I obeys y†(S+ µI)−1yq(1−q)
1−q+µ, so ψσ(µ)  qµ
1−q+µ ψρ(µ) iff
qp; (Cor. 9, pure target σ= jϕihϕj) Rσ(µ) = 1−q
µ + q
1+µ and Rρ(µ) = 1−s
µ +P
λj>0
wj
λj+µ
with s = hf1jPρjf1i, so limµ→0+ µRρ(µ) limµ→0+ µRσ(µ) forces s q, and conversely
sq gives Rρ(µ) 1−s
µ + s
1+µ = Rσ(µ) + ( qs)(µ−1 (1 + µ)−1) Rσ(µ).
5

--- Page 6 ---
Figure 1: (a) Exact closed-form state-intrinsic refutation of de Leon’s Eq. (64) [ 1]: although
q > pand cρ = cσ = 1 /10, the Schur-complement gap ψσ(µ) ψρ(µ) is strictly negative
throughout µ 2(0,9/10), with exact rational witness ∆ψ(3/20) = 3/50. (b) Constructive
tangent realization of the standard example S5 in D = 3 (Theorem 2): target curves ψσj h0
(solid, above) and source curves ψρi h0 (dashed, below) meet h0 tangentially at distinct points
µk = k/5, so an infinitesimal downward shift ε breaks exclusively the diagonal conversions
ρi 6!σi while preserving all off-diagonal conversions ρi !σj (i6= j).
(d) Exact Closed-F orm Refutation of de Leon Eq. (64): F or de Leon ’s qutrit pair [1, Eq. (64)]
with p= 3 /10, x= (1 /(5
p
2), 0)T , R= diag(1 /10,6/10) and q= 4 /10, y= (3 /(5
p
2), 0)T ,
S = diag(6 /10,0), we have q >pand cρ = cσ = 1 /10, yet
ψσ(µ) ψρ(µ) = µ(10µ9)
2(1 + 10 µ)(3 + 5 µ) <0 8µ2

0, 9
10

, (12)
yielding exact rational inconvertibility certificates ψσ(3/20) ψρ(3/20) = 3/50 <0 and
Rρ(1/5) Rσ(1/5) = 30 /13 8/3 = 14/39 <0 (Figure 1(a)).
3 Theorem 2: Infinite Order Dimension and No-Go Theorem
for Finite Monotone Sets in D 3
Recall that the order dimension dimord(P,) of a preorder (or its antisymmetric quotient poset)
is the minimum cardinality of a family of linear orders whose intersection equals (and any
finite complete set of N real-valued monotones fM1,...,M N gsatisfying ρ !σ () 8k 2
f1,...,N g, Mk(σ)  Mk(ρ) implies dimord(P,)  N). The standard example Sm is the
bipartite poset on 2m elements fρ1,...,ρ m,σ1,...,σ mgwith ρi !σj () i 6= j; it is the
canonical witness of order dimension m.
Theorem 2 (Sharp Dimensional Jump: dimord = 2 for D= 2 vs. dimord = 1for D3). The
QST convertibility preorder (D(CD),!) satisfies:
(1) F orD= 2 , dimord(D(C2),!) = 2 , witnessed completely by (Tg,Tw).
(2) F or every D 3 and every integer m 1, there exists an explicit family of ful l-rank
density operators ρ1,...,ρ m,σ1,...,σ m 2 D(CD) with rational entries in the adapted
basis realizing the standard example Sm:
ρi !σj () i6= j (1 i,j m),
6

--- Page 7 ---
while σj 6!ρi for al l i,j, and al l ρi (resp. σj) are pairwise incomparable. Consequently,
dimord(D(CD),!) = 1for every D3.
Proof. Part (1) follows immediately from Corollary 1(b) together with any pair of incomparable
mixed qubit states (e.g. ρ=
1/2 2 /5
2/5 1 /2

and σ=
2/5 0
0 3 /5

).
F or Part (2), fix any D 3 and m1. First observe the exact single-pole tangent factor-
ization: for any m0 >0, 0 <r <s, and µ0 >0, setting qp= m0(sr), jxj2 = m0(r+ µ0)2,
and jyj2 = m0(s+ µ0)2 gives identically

q jyj2
s+ µ


p jxj2
r+ µ

= m0(sr)(µµ0)2
(r+ µ)(s+ µ) 0, (13)
with unique zero at µ = µ0 (proved by clearing denominators: (sr)(r+ µ)(s+ µ) + ( r+
µ0)2(s+ µ) (s+ µ0)2(r+ µ) = ( sr)(µµ0)2).
Now fix the base curve h0(µ) := p0  a0
r0+µ with rational parameters
r= 1
10, r 0 = 1
5, s = 3
10, p 0 = 1
2, a 0 = 1
100 (pa0 = 1
10 ),
choose mdistinct rational points µk := k/m2(0,1] (k= 1 ,...,m ), and set mk := a0/(r0 +µk)2
and ε := a0/(4000m2) > 0. Define the 2m full-rank rational-entry states in D(CD) in the
adapted basis by
ρi :=
pi xi
xi r

1 pi r
D2 ID−2, p i := p0 mi(r0 r), x i := pa0
r+ µi
r0 + µi
, (14)
σj :=
qj yj
yj s

1 qj s
D2 ID−2, q j := p0 + mj(sr0) ε, y j := pa0
s+ µj
r0 + µj
. (15)
F ul l-rank positivity and unit trace: Since r0 + µk > 1/5, we have mk < 25a0 = 1 /4, so pi 2
(19/40,1/2), 1 pi r> 2/5 >0, qj + s< 33/40 <1 (hence 1 qj s> 7/40 >0). Moreover,
applying (13) at µ= 0 gives
ψρi(0) = h0(0) a0(r0 r)µ2
i
rr0(r0 + µi)2 >p0 a0
r = 2
5 >0,
ψσj (0) = h0(0) +
a0(sr0)µ2
j
sr0(r0 + µj)2 ε>p 0 a0
r0
ε> 4
9 >0,
so pirx2
i = rψρi(0) > 0 and qjsy2
j = sψσj (0) > 0. Thus every ρi,σj 0 has unit trace
and exact rational entries (the third diagonal block absorbs the trace, which is precisely what
is impossible in D= 2 ).
Exact Schur-complement gap: Applying (13) twice—once between ψσj + εand h0, and once
between h0 and ψρi—yields, for every i,j 2f1,...,m gand every µ> 0,
ψσj (µ) ψρi(µ) = ∆ ij(µ) ε,
∆ij(µ) := a0
10(r0 + µ)
 (µµj)2
(r0 + µj)2(s+ µ) + (µµi)2
(r0 + µi)2(r+ µ)

. (16)
• Diagonal failure ( i = j): At µ = µi > 0, both squares vanish, so ψσi(µi) ψρi(µi) =
ε< 0. By Theorem 1, ρi 6!σi.
• Off-diagonal uniform lower bound ( i6= j): W e prove that for every µ> 0,
∆ij(µ)  a0
2000 min

(µi µj)2, 8

. (17)
7

--- Page 8 ---
Indeed, for µk 2(0,1] we have (r0 + µk)2 (6/5)2 = 36 /25. Case 1 ( 0 < µ2): Here
(r0 + µ)(s+ µ) (11/5)(23/10) = 253 /50 and (r0 + µ)(r+ µ) (11/5)(21/10) = 231 /50,
so both denominators in ( 16) are bounded above by (36/25)(253/50) = 9108 /1250 < 10.
Using the parallelogram identity (µµi)2 + (µµj)2 1
2 (µi µj)2, we obtain
∆ij(µ)  a0
10 10 (µi µj)2
2 = a0
200(µi µj)2 > a0
2000(µi µj)2.
Case 2 ( µ> 2): Here µµk µ1 >µ/2, so (µµk)2 >µ2/4, while r0 + µ< 6
5 µ and
s+ µ< 6
5 µ (in particular (r0 + µ)(s+ µ) < 36
25 µ2). Hence each of the two positive terms
in (16) is at least a0
10  µ2/4
(36/25)(36/25)µ2 > a0
100 , so ∆ij(µ) > a0
50 > 8a0
2000 . Since jµi µjj 1/m
for i6= j, (17) yields ∆ij(µ)  a0
2000m2 = 2 ε>ε for all µ> 0, whence ψσj (µ) >ψρi(µ) for
all µ> 0 and therefore ρi !σj by Theorem 1.
Finally ,qj > p0 ε > pi rules out σj !ρi for all i,j, while pi increases and ψρi(0) decreases
strictly with i (and conversely for σj), so all sources (resp. targets) are pairwise incomparable
(Figure 1(b)).
Corollary 2 (No-Go Theorem for Finite Complete Monotone Sets in D3). F or everyD3,
there exists no finite family fM1,...,M N gof (even discontinuous) real-valued QST monotones
such that ρ!σ () 8k2f1,...,N g, Mk(σ) Mk(ρ).
Proof. Suppose such a finite set fM1,...,M N gexisted, and take the family Sm of Theorem 2
with m= N+ 1. F or each i2f1,...,m g, since ρi 6!σi, there exists an index k(i) 2f1,...,N g
with Mk(i)(ρi) < Mk(i)(σi). By the pigeonhole principle, there exist distinct i6= j with k(i) =
k(j) = k. Since ρi !σj and ρj !σi, monotonicity of Mk gives
Mk(σj) Mk(ρi) <Mk(σi) Mk(ρj) <Mk(σj),
a contradiction.
4 Theorem 3: Multiplicative T ensor Convolution, Petz Rényi
Mellin Monotones, and Catalytic / 2-Copy Super-Activation
Composite QST systems CD1 
CD2 have tensor-product free state f(D1D2)
1 = f(D1)
1 
f(D2)
1 .
W e say that ρ !σ exhibits catalytic super-activation if ρ 6!σ while ρ
τ !σ
τ for some
finite-dimensional catalyst τ 2D(CdC ), and n-copy super-activation if ρ6!σ while ρ⊗n !σ⊗n.
Theorem 3 (T ensor Convolution, Mellin Monotones, and Sharp D = 2 vs. D 3 Super-Acti-
vation).
(1) Multiplicative Dilation Convolution: F or any ρ 2 D(CD1 ) and τ = P
k tkjϕkihϕkj 2
D(CD2 ) with spectral weights wk(τ) := jhf1jϕkij2 and support overlap sτ := P
tk>0 wk(τ),
every µ> 0 satisfies
Rρ⊗τ (µ) = 1 sτ
µ +
X
k: tk>0
wk(τ)
tk
Rρ
µ
tk

. (18)
(2) Petz Rényi Mellin Monotones: F or everyα2[0,2], the Petz Rényi divergence Dα(f1kρ) :=
1
α−1 loghf1jρ1−αjf1i(with α2f0,1,2gby continuity) is an exact additive QST monotone
recovered from Rρ(µ) via Mel lin transforms:
hf1jρ1−αjf1i= sin(πα)
π
Z ∞
0
µ−α
1 µRρ(µ)

dµ (α2(0,1)), (19)
hf1jρ1−αjf1i= sin(π(α1))
π
Z ∞
0
µ1−αRρ(µ) dµ (α2(1,2), sρ = 1) , (20)
8

--- Page 9 ---
T able 1: Exact primitive integer coeﬀicients and sum-of-squares (SOS) positivity discriminants
of the catalytic ( Pcat(µ) = P6
k=0 dkµk) and 2-copy (P2(µ) = P4
k=0 ckµk) resolvent numerators
for the D 3 witness ( 21), verified by exact 6 6 and 9 9 rational matrix inversions and
Lean 4 theorems thm13–thm14.
Qubit-Catalytic Pcat(µ) (deg 6) 2-Copy P2(µ) (deg 4)
Coeff. Exact Integer V alue Coeff. Exact Integer V alue
d6 1 267 200 000 000 000 000 c4 810 501 120 000 000 000
d5 −233 637 248 000 000 000 c3 −178 111 501 696 000 000
d4 37 216 712 000 000 000 c2 15 904 231 279 840 000
d3 6 619 236 940 800 000 c1 75 058 893 958 400
d2 161 688 512 880 000 c0 874 305 522 519
d1 925 789 662 000
d0 55 045 230 669
4d6d4 − d2
5 = 134 057 706 132 586 496 × 1018 >0 4 c4c2 − c2
3 = 19 837 882 023 793 202 806 784 × 1012 >0
with Dα(f1kρ) = + 1for α 2[1,2] whenever sρ < 1 (both sides of (20) diverging), and
D0(f1kρ) = log(1 Tg(ρ)), D1(f1kρ) = hf1jlog ρjf1i, D2(f1kρ) = log(1 Tw(ρ)).
(3) Sharp D = 2 No-Activation: F or any qubit states ρ,σ 2D(C2), any integer n 1, and
any catalyst τ with cτ >0 (more general ly pτ >0),
ρ!σ () ρ⊗n !σ⊗n () ρ
τ !σ
τ.
(4) Explicit F ull-Rank RationalD3 Witness of Simultaneous Qubit-Catalytic and 2-Copy
Super-Activation: F or everyD3, define the ful l-rank rational-entry states in the adapted
basis:
ρ:=
3/8 1 /5
1/5 3 /20

 19
40(D2)ID−2, σ :=
849/2000 3 /10
3/10 7 /20

 451
2000(D2)ID−2,
τ :=
1/2 2 /5
2/5 1 /2

2D(C2). (21)
Then ρ,σ 0 satisfy q= 849 /2000 >3/8 = p and cσ = 2343 /14000 >13/120 = cρ, yet:
(i) Single-copy fails: Rρ(1/4) Rσ(1/4) = 40 /21 2000/1049 = 40/22029 < 0, so
ρ6!σ;
(ii) Qubit-catalytic super-activation: ρ
τ ! σ 
τ, certified for al l µ > 0 by the
exact positive-denominator factorization Rρ⊗τ (µ) Rσ⊗τ (µ) = Pcat(µ)/Qcat(µ) with
primitive degree-6 numerator Pcat(µ) = P6
k=0 dkµk >0 (T able1);
(iii) 2-copy super-activation: ρ⊗2 !σ⊗2, certified for al l µ> 0 by Rρ⊗2 (µ) Rσ⊗2 (µ) =
P2(µ)/Q2(µ) with primitive degree-4 numerator P2(µ) = P4
k=0 ckµk >0 (T able1).
Proof. (1) Using the spectral resolution τ = P
k tkjϕkihϕkj, the operator ρ
τ + µI is block-
diagonal across fjϕkig, with blocks tkρ+ µID1 . Hence
Rρ⊗τ (µ) =
X
k
wk(τ)hf1j(tkρ+ µID1 )−1jf1i= 1 sτ
µ +
X
k: tk>0
wk(τ)
tk
Rρ
µ
tk

.
(2) If sρ = hf1jPρjf1i< 1, then jf1i /2supp(ρ), so Dα(f1kρ) = + 1for all α 2[1,2]
and Dα(f1kσ) Dα(f1kρ) holds trivially; assume sρ = 1 when α 2(1,2). F or α 2(1,2),
substituting µ= λu in the Euler beta integral
R∞
0 u1−α(1 + u)−1 du= π/sin(π(α1)) gives
Z ∞
0
µ1−αRρ(µ) dµ=
Z 1
0
λ1−α π
sin(π(α1)) dµρ(λ) = π
sin(π(α1))hf1jρ1−αjf1i.
9

--- Page 10 ---
Similarly , for α 2(0,1), 1 µRρ(µ) =
R1
0
λ
λ+µ dµρ(λ), and
R∞
0 u−α(1 + u)−1 du = π/sin(πα)
gives (19). By Theorem 1, ρ!σimplies Rσ(µ) Rρ(µ) and 1µRσ(µ) 1µRρ(µ) for all µ>
0, whence hf1jσ1−αjf1ih f1jρ1−αjf1ifor α2(0,1) (where (α1)−1 <0) and hf1jσ1−αjf1i
hf1jρ1−αjf1ifor α 2(1,2) (where (α1)−1 > 0). In both ranges, Dα(f1kσ) Dα(f1kρ),
extending by continuity to α2f0,1,2g. Additivity Dα(f⊗2
1 kρ
τ) = Dα(f1kρ) + Dα(f1kτ) is
immediate from (ρ
τ)1−α = ρ1−α 
τ1−α.
(3) If ρ !σ via Λ, then Λ⊗n achieves ρ⊗n !σ⊗n and Λ 
id achieves ρ
τ !σ
τ.
Conversely , if ρ
τ !σ
τ with cτ > 0 (so pτ cτ > 0), additivity of D0 and D2 yields
ppτ qpτ =) q p and cρcτ cσcτ =) cσ cρ. (If pτ > 0 and cτ = 0 , subtracting
(1 sτ )/µ in ( 18) and taking µ ! 0+ still yields cσ  cρ.) Similarly , ρ⊗n ! σ⊗n yields
pn qn =) q p and cn
ρ cn
σ =) cσ cρ. By Corollary 1(b), q p and cσ cρ imply
ρ!σ for D= 2 .
(4) F or (21), the decoupled (D2)-dimensional blocks have zero overlap with jf1iand drop
out of Rρ(µ),Rσ(µ), so the 2 2 leading blocks yield
Rρ(µ) = µ+ 3
20
µ2 + 21
40 µ+ 13
800
, R σ(µ) = µ+ 7
20
µ2 + 1549
2000 µ+ 2343
40000
.
Evaluating at µ = 1 /4 gives Rρ(1/4) = 2/5
21/100 = 40
21 and Rσ(1/4) = 3/5
3147/10000 = 2000
1049 , hence
Rρ(1/4) Rσ(1/4) =  40
22029 <0, proving ρ6!σ by Theorem 1 (Figure 2(a)).
F or the qubit catalyst τ, its eigenvalues are t1 = 9 /10 and t2 = 1 /10 with equal weights
w1(τ) = w2(τ) = 1 /2. Applying ( 18), clearing denominators over the strictly positive degree-
8 denominator Qcat(µ) (a product of monic quadratics with strictly positive coeﬀicients), the
leading µ7 term cancels identically and leaves the exact primitive degree-6 polynomial Pcat(µ) =P6
k=0 dkµk in T able 1. Since d6,d4,d3,d2,d1,d0 > 0 and 4d6d4 d2
5 > 0, the exact SOS
decomposition
Pcat(µ) = µ4
4d6

(2d6µ+ d5)2 + (4d6d4 d2
5)

+ d3µ3 + d2µ2 + d1µ+ d0 >0 (22)
certifies Rρ⊗τ (µ) >Rσ⊗τ (µ) for all µ> 0, hence ρ
τ !σ
τ by Theorem 1.
F or the 2-copy conversion ρ⊗2 !σ⊗2, any 2 2 block with trace s1 = p+ r, determinant
s2 = prjxj2 >0, and discriminant δ= s2
1 4s2 >0 satisfies 2w1w2 = 2 jxj2/δ, giving the exact
degree-3 resolvent
Rρ⊗2 (µ) = 2w1w2
s2 + µ + (1 2w1w2)µ+ r2 2w1w2s2
µ2 + (s2
1 2s2)µ+ s2
2
.
Subtracting Rσ⊗2 (µ) over the strictly positive degree- 6 denominator Q2(µ) cancels the µ5
term and yields the primitive degree- 4 polynomial P2(µ) = P4
k=0 ckµk in T able 1. Because
c4,c2,c1,c0 >0 and 4c4c2 c2
3 >0, the exact SOS decomposition
P2(µ) = µ2
4c4

(2c4µ+ c3)2 + (4c4c2 c2
3)

+ c1µ+ c0 >0 (23)
certifies Rρ⊗2 (µ) >Rσ⊗2 (µ) for all µ> 0, hence ρ⊗2 !σ⊗2 by Theorem 1 (Figure 2(b)).
5 Theorem 4: GKSL Normal F orm, Exact SOS Resolvent Dis-
sipation, and Markovian Rank-Non-Decrease Barrier
W e now completely resolve de Leon’s second open problem [ 1, Sec. VI] by characterizing all
continuous-time QST-free Markovian semigroups Λt = etL (t  0) generated by a Gorini–
10

--- Page 11 ---
Figure 2: (a) Single-copy obstruction for the full-rank rational-entry D  3 witness ( 21):
despite q > pand cσ > cρ, Rρ(µ) Rσ(µ) dips strictly below zero at µ = 1 /4 (40/22029).
(b) Simultaneous qubit-catalytic ( ρ
τ !σ
τ) and 2-copy ( ρ⊗2 !σ⊗2) super-activation:
both resolvent gaps remain strictly positive for every µ> 0, certified algebraically by the exact
SOS decompositions ( 22)–(23).
Kossakowski–Sudarshan–Lindblad (GKSL) master equation
˙ρt = L(ρt) = i[H,ρt] +
X
α

LαρtL†
α 1
2fL†
αLα,ρtg

, H = H†. (24)
Theorem 4 (GKSL Normal F orm, Exact SOS Resolvent Dissipation, and Markovian Rank
Barrier). Let Lbe a GKSL generator (24) on MD(C), with adapted-basis blocks H =
h0 h†
h H ⊥

and Lα =

ℓα v†
α
uα Mα

. Then:
(1) Exact Fixed-Point Characterization & Canonical Gauge: The semigroup Λt = etL is
QST-free (Λt(f1) = f1 for al l t0, equivalently L(f1) = 0 ) if and only if
uα = 0 ( 8α), h = i
2
X
α
ℓαvα. (25)
Under (25), the canonical gauge transformation
eLα := Lα ℓαID =

0 Cα

, Cα :=

v†
α
Mα ℓαID−1

2MD,D−1(C),
eH := H+ i
2
X
α
(ℓ∗
αLα ℓαL†
α), bH := eHhf1jeHjf1iID = diag(0 , bH⊥)
leaves Lidentical ly invariant and satisfies eLαjf1i= 0 and bHjf1i= 0 .
(2) Exact Filter Semigroup & Grand-Sum Preservation: F or every t 0, the unique filter
block Tt of Λt = etL in de Leon ’s normal form [1, Theorem 1] is given by
Tt = etG, G := ibH⊥ 1
2
X
α
C†
αCα 2MD−1(C), (26)
satisfying G+ G† = P
α C†
αCα 0. Moreover, Λt is grand-sum-preserving for al l t0
if and only if vα = 0 for every α.
11

--- Page 12 ---
(3) Exact Sum-of-Squares Resolvent Dissipation Identity: Along any trajectory ρt = etL(ρ0)
and for every µ> 0, setting jwt(µ)i:= ( ρt + µID)−1jf1i,
d
dtRρt(µ) =
X
α


ρ1/2
t eL†
αjwt(µ)i


2
2 + µ


eLαjwt(µ)i


2
2

0. (27)
(4) Sharp Markovian Rank-Non-Decrease Barrier: F or every t 0 and every ρ 2D(CD),
det(Tt) = et TrG 6= 0 , hence the filter At = diag(1 ,Tt) is invertible and
rank

Λt(ρ)

rank(ρ). (28)
Consequently, the complete reset Λ0(X) = Tr( X)f1, every measure-and-prepare channel
Λω (which has T = 0 , det T = 0 ), and every mixed-to-pure conversion of de Leon ’s
Corol lary 9 (rank ρ 2 > 1 = rank σ) are strictly non-Markovian (unreachable by any
finite-time QST-free GKSL semigroup, and even by any integrable time-dependent CP-
divisible Lindbladian ).
Proof. (1) Evaluating L(f1) in the adapted basis gives lower-right blockf⊥
1 L(f1)f⊥
1 = P
α uαu†
α,
which vanishes iff uα = 0 for all α. With uα = 0 , Lαjf1i= ℓαjf1iand L†
αLα has lower-left block
ℓαvα, so the lower-left block of L(f1) is ih1
2
P
α ℓαvα, which vanishes iff h= i
2
P
α ℓαvα. The
upper-left entry hf1jL(f1)jf1i= P
α(jℓαj2 jℓαj2) = 0 vanishes automatically . F or the canonical
gauge, expanding eLαXeL†
α 1
2 feL†
α eLα,Xgwith eLα = Lα ℓαID shows that the cross terms equal
1
2 ℓ∗
α[Lα,X] + 1
2 ℓα[L†
α,X] = i[ i
2 (ℓ∗
αLα ℓαL†
α),X], so shifting H 7! eH = H + i
2
P
α(ℓ∗
αLα 
ℓαL†
α) leaves L(X) identically invariant for every X 2MD(C). The lower-left block of eH is
h+ i
2
P
α(0 ℓαvα) = 0 , and subtracting hf1jeHjf1iID leaves [ bH,X ] unchanged while ensuring
bHjf1i= 0 and eLαjf1i= 0 .
(2) By de Leon’s uniqueness proof [ 1, Sec. III], Ttjvi= Λ t(jvihf1j)jf1ifor every jvi2 f⊥
1 CD.
Because eLαjf1i= 0 and bHjf1i= 0 , applying Lin the canonical gauge to X = jvihf1jgives
eLαXeL†
α = 0 , XbH = 0 , and XeL†
α eLα = 0 , leaving
L(jvihf1j) =
 
ibH⊥ 1
2
X
α
C†
αCα
!
jvihf1j= jGvihf1j.
Thus Lleaves fjvihf1j: jvi 2f⊥
1 CDginvariant and acts on it as G; exponentiating yields
Λt(jvihf1j) = jetGvihf1j, hence Tt = etG. Immediately G + G† = P
α C†
αCα  0 (since
bH⊥ = bH†
⊥). Moreover, d
dthf1jρtjf1i= hf1jL(ρt)jf1i= P
α v†
αRtvα = Tr[( P
α vαv†
α)Rt], which
vanishes identically for all inputs ρ0 iff vα = 0 for every α.
(3) Differentiating Rρt(µ) = hf1j(ρt + µID)−1jf1igives
d
dtRρt(µ) = hf1j(ρt + µID)−1 ˙ρt(ρt + µID)−1jf1i= hwt(µ)jL(ρt)jwt(µ)i.
By definition of jwti:= jwt(µ)i, we have ρtjwti= jf1i µjwtiand hwtjρt = hf1j µhwtj. In
the canonical gauge, bHjf1i= 0 and hf1jbH = 0 force the Hamiltonian contribution to vanish
identically:
hwtji[ bH,ρt]jwti= ihwtjbH(jf1iµjwti)ji+ ih(hf1jµhwtj)jbHjwti
= iµhwtjbHjwtiiµhwtjbHjwti= 0 .
F or each jump operator eLα, hwtjeLαρt eL†
αjwti= kρ1/2
t eL†
αjwtik2
2, while eLαjf1i= 0 gives
1
2hwtjfeL†
α eLα,ρtgjwti= RehwtjeL†
α eLα(jf1iµjwti)ji= µkeLαjwtik2
2.
12

--- Page 13 ---
Figure 3: (a) Exact Sum-of-Squares resolvent dissipation d
dtRρt(µ)  0 along a coherent
D= 3 QST-free GKSL trajectory ρt = etL(ρ0) across four values of µ, matching (27) identically .
(b) Sharp Markovian rank-non-decrease barrier: jdet Ttj= et Re TrG > 0 enforces λmin(ρt) > 0
(rank ρt = 3 ) for all finite t 0, separating Markovian dynamics strictly from complete reset,
measure-and-prepare channels ( det T = 0 ), and every mixed-to-pure conversion of de Leon’s
Corollary 9.
Summing over α yields (27) (Figure 3(a)).
(4) Since Tt = etG satisfies det(Tt) = et TrG 6= 0 for every finite t 0, the filter At =
diag(1,Tt) is invertible. By de Leon’s normal form [ 1, Theorem 1], Λt(ρ) = AtρA†
t + Φt(R) with
both summands positive semidefinite. Therefore ker(Λt(ρ))  ker(AtρA†
t ), and invertibility
of A†
t injects ker(AtρA†
t ) onto ker(ρ), giving dim ker(Λt(ρ)) dim ker(ρ), i.e. rank(Λt(ρ)) 
rank(ρ). (The same Liouville determinant argument det T(t) = exp
Rt
0 TrG(s) ds 6= 0 extends
verbatim to any integrable time-dependent CP-divisible Lindbladian Lt.) Because complete
reset drops rank(ID/D) = D to rank(f1) = 1 , every QST-free measure-and-prepare channel
Λ(X) = P
k Tr(EkX)σk (Ek 0, P
k Ek = ID) satisfies Λ(f1) = P
khf1jEkjf1iσk = f1; by
extremality of the pure state f1, every index khas either σk = f1 or hf1jEkjf1i= 0 (which forces
Ekjf1i= 0 since Ek 0 and thus Tr(Ekjvihf1j) = hf1jEkjvi= 0 ), so Λ(jvihf1j) 2spanff1gand
Tjvi= f⊥
1 Λ(jvihf1j)jf1i= 0 for every jvi?j f1i(giving T = 0 , det T = 0 6= et TrG), and every
mixed-to-pure conversion of de Leon’s Corollary 9 drops rank(ρ) 2 to rank(σ) = 1 , none can
be realized by a finite-time QST-free GKSL semigroup (Figure 3(b)).
6 Machine-Checked F ormalization and Zero-Float Certification
The algebraic, SOS, combinatorial, and finite-dimensional cores of Theorems 1–4 (complement-
ing the arbitrary- D analytic proofs in Sections 2–5) are backed by a three-layer reproducible
verification pipeline archived at tag v1.0.3 of
https://github.com/lluiseriksson/paper146-quantum-texture-barriers
comprising:
1. Constructive Lean 4.36.0 F ormalization ( lean/QuantumTextureBarriers.lean):
20 machine-checked theorems (thm01–thm20) covering all four main theorems—including
the Schur-complement identity , F enchel–Moreau quadratic completion, exact Eq. (64) refu-
tation, universal D= 2 monotonicity collapse, single-pole tangent factorization, universal
small-µ and large- µ Sm bounds, constructive Fin-pigeonhole no-go theorem, universal
13

--- Page 14 ---
T able 2: Summary of the 16 AST-audited zero-float exact- Q/Q[i] SHA-256 certificates ( C01–
C16) and their corresponding Lean 4.36.0 theorems ( thm01–thm20).
Certs. Lean 4 Theorem / V erification Scope Key Exact Output
C01–C04 thm01 –thm05 Thm. 1: Schur–resolvent, Eq. (64), Cors. 7–9 ∆ψ( 3
20 ) = − 3
50 , ∆R( 1
5 ) = −14
39
C05–C08 thm06 –thm10 Thm. 2: T angent Sm (D= 3 ,4,5), pigeonhole S4,S5,S6 global ∀µ> 0
C09–C12 thm11 –thm15 Thm. 3: 6 × 6 & 9 × 9 inversions, SOS ∆R1( 1
4 ) = − 40
22029 ; Pcat,P2 >0
C13–C16 thm16 –thm20 Thm. 4: Q[i] GKSL gauge, SOS rate, rank 9-basis gauge; rank(Λtρ) ≥ rank ρ
degree-6 catalytic and degree- 4 2 -copy SOS positivity for all rational µ= a/b0, sharp
D = 2 no-activation, exact Z[i] (D = 2 ) GKSL fixed-point characterization, canonical
gauge invariance, filter dissipativity , and operator-algebraic SOS resolvent dissipation
identity (complemented by full D = 3 Q[i] verification in C13–C15 and the arbitrary-
D proofs in Section 5), and the kernel-injection rank barrier. The file compiles under
lean -DwarningAsError=true with zero external imports, zero sorry, zero grind,
zero Classical.choice (#print axioms verified on all 20 theorems: only [propext,
Quot.sound] or empty), and zero warnings .
2. AST-Audited Zero-Float Exact- Q/Q[i] V erifier: The pure Python standard-library
script verification/verify_quantum_texture.py uses exact int/Fraction and exact
Gaussian rational pairs Q[i], performing a mandatory AST self-audit (0 float violations)
before emitting 16 canonical SHA-256 certificates (C01–C16, including exact 66 and 99
rational Gauss–Jordan matrix inversions and full 9-element basis verification of GKSL
gauge invariance) summarized in T able 2, with deterministic manifest digest
MANIFEST_SHA256 = 4d1e4c7477c8ee2503d318e9b7870d49716218b914d13a78f653ab6b08b7658b .
3. Adversarial T est Suite (tests/test_adversarial.py): 60/60 passing pytest checks
covering positive certificates, AST tamper injection, invalid contraction/remainder fil-
ters, zero- ε/excessive-ε Sm tampering, non-activating trivial/maximally-mixed/weakly-
coherent catalysts, D = 2 no-activation counterexamples, and GKSL fixed-point tamper-
ing (uα 6= 0 and wrong h).
7 Conclusions
W e have established a complete state-intrinsic, order-theoretic, multi-copy , catalytic, and dy-
namical theory of quantum-state texture in arbitrary finite dimension D 2. The transition
from qubits ( D = 2 ) to qutrits and higher dimensions ( D 3) is not merely a quantitative
increase in the number of monotones: it is a sharp phase transition at which order dimension
jumps from 2 to 1(ruling out any finite complete monotone set), single-copy inconvertibil-
ity becomes simultaneously super-activated by a single qubit catalyst or a second copy , and
Markovian GKSL dynamics separate strictly from general QST-free channels by an exact rank-
non-decrease barrier. Because our proofs rely solely on the rank- 1 fixed-point projector f1,
Theorems 1–4 apply verbatim to every pure fixed-point quantum resource theory , including
zero-temperature Gibbs-preserving thermodynamics [ 23, 19].
License. The manuscript and figures are released under CC-BY-4.0; all Lean 4 formalizations,
exact-Q verifiers, test suites, and figure scripts are released under the MIT license.
14

--- Page 15 ---
References
[1] Jose Alfredo de Leon. State convertibility in quantum-state texture from a general form of
free operations, 2026.
[2] Lluis Eriksson. Resolvent characterization of free state convertibility in quantum-state
texture. AIRR Record ARR-2026-2T3GNZ9H5K8N2V4G, 2026.
[3] Eric Chitambar and Gilad Gour. Quantum resource theories. Reviews of Modern Physics ,
91:025001, 2019.
[4] T omáš Gonda and Robert W. Spekkens. Monotones in general resource theories. Compo-
sitionality, 5:7, 2023.
[5] Michael A. Nielsen. Conditions for a class of entanglement transformations. Physical
Review Letters, 83:436, 1999.
[6] Tillmann Baumgratz, Marcus Cramer, and Martin B. Plenio. Quantifying coherence. Phys-
ical Review Letters, 113:140401, 2014.
[7] Michał Horodecki and Jonathan Oppenheim. F undamental limitations for quantum and
nanoscale thermodynamics. Nature Communications, 4:2059, 2013.
[8] Gilad Gour, Markus P . Müller, V arun Narasimhachar, Robert W. Spekkens, and
Nicole Y unger Halpern. The resource theory of informational nonequilibrium in thermody-
namics. Physics Reports, 583:1–58, 2015.
[9] Gilad Gour, David Jennings, F rancesco Buscemi, Runyao Duan, and Iman Marvian. Quan-
tum majorization and a complete set of entropic conditions for quantum thermodynamics.
Nature Communications, 9:5352, 2018.
[10] Chandrashekar Datta, Ray Ganardi, T ulja V arun Kondra, and Alexander Streltsov. Is
there a finite complete set of monotones in any quantum resource theory? Physical Review
Letters, 130:240204, 2023.
[11] F ernando Parisio. Quantum-state texture and gate identification. Physical Review Letters,
133:260801, 2024.
[12] Y. W ang, H. Liu, and T. Zhang. Quantifying quantum-state texture. Physical Review A ,
111:042427, 2025.
[13] C. Zhang, Z. Guo, B. Zheng, and H. Cao. Quantum-state texture measures via weight and
T sallis relative entropy .Physics Letters A , 563:131056, 2025.
[14] Y. Cui, Z. F an, and S. Kim. Quantum-state texture as a resource: Measures and nonclas-
sical interdependencies, 2025.
[15] X. Chen and Q. Lei. Quantifying and detecting quantum-state texture. Journal of Physics
A: Mathematical and Theoretical, 59:275301, 2026.
[16] Y. Lin, Y. Guo, F. He, and S. Du. Quantum-state texture measure and texture transfor-
mation, 2026.
[17] J. A. de Leon, P . Vielman, and M. Gonzalez. Reachability constraints and monotones for
quantum-state texture, 2026.
[18] J. A. de Leon, M. Gonzalez, A. F onseca, P . C. Azado, and F. Parisio. Advances in the
quantum-state texture theory , 2026.
15

--- Page 16 ---
[19] A. C. B. Greenwood, J. M. Lukens, L. Qian, and B. T. Kirby . Reexamining the role of
state texture in gate identification and fixed-point resource theories. Physical Review A ,
114:032411, 2026.
[20] C. H. S. Vieira, X. Nie, D. Lu, and F. Parisio. Quantum-state texture dynamics: Theory
and experiment, 2026.
[21] S. Ma, Y. W ang, X. Huang, and T. Zhang. Quantum state texture of maximal-resource
F ourier states under Hawking radiation, 2026.
[22] A. Summer, M. Moroder, L. P . Bettmann, X. T urkeshi, I. Marvian, and J. Goold. Resource-
theoretical unification of Mpemba effects: Classical and quantum. Physical Review X ,
16:011065, 2026.
[23] V arun Narasimhachar and Gilad Gour. Low-temperature thermodynamics with quantum
coherence. Nature Communications, 6:7689, 2015.
[24] Giuseppe I. Cirillo and F rancesco Ticozzi. Decompositions of Hilbert spaces, stability
analysis and convergence probabilities for discrete-time quantum dynamical semigroups.
Journal of Physics A: Mathematical and Theoretical , 48:085302, 2015.
[25] F rank V erstraete, Jeroen Dehaene, and Bart De Moor. Local filtering operations on two
qubits. Physical Review A, 64:010101, 2001.
16
