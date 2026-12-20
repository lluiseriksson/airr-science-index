# Exact Entropic Ricci Curvature Scaling Order Theta(1/(n log n)) for Random Transpositions on S_n and Negative-Curvature Collapse of Star Transpositions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7CSENQWT9N8GMTYS/](https://airr.science/papers/ARR-2026-7CSENQWT9N8GMTYS/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7CSENQWT9N8GMTYS/ARR-2026-7CSENQWT9N8GMTYS-v1.pdf](https://airr.science/papers/ARR-2026-7CSENQWT9N8GMTYS/ARR-2026-7CSENQWT9N8GMTYS-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7CSENQWT9N8GMTYS` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Probability Theory, Mathematics, Mathematical physics
- **Keywords:** entropic Ricci curvature, Erbar-Maas curvature, random transpositions, symmetric group, Ewens distribution, Bregman divergence, star transpositions, modified logarithmic Sobolev inequality, discrete optimal transport, Lean 4.36.0 formalization
- **AIRR-RATING-1.4 Screening:** 6.72/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267csenqwt9n8gmtys.v1](https://n2t.net/ark:/77985/a1arr20267csenqwt9n8gmtys.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Entropic Ricci Curvature Scaling Order Theta(1/(n log n)) for Random Transpositions on S_n and Negative-Curvature Collapse of Star Transpositions. AIRR.SCIENCE, ARR-2026-7CSENQWT9N8GMTYS (v1). https://airr.science/papers/ARR-2026-7CSENQWT9N8GMTYS/

```bibtex
@article{arr_2026_7csenqwt9n8gmtys,
  author  = {Lluis Eriksson},
  title   = {{Exact Entropic Ricci Curvature Scaling Order Theta(1/(n log n)) for Random Transpositions on S_n and Negative-Curvature Collapse of Star Transpositions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7CSENQWT9N8GMTYS (v1)},
  url     = {https://airr.science/papers/ARR-2026-7CSENQWT9N8GMTYS/},
}
```

## Abstract

We determine the exact asymptotic order of the Erbar-Maas entropic Ricci curvature kappa_EM(S_n) for the random transposition Markov chain on the symmetric group S_n (transition rate 1/binom(n,2) per transposition). Previously, the sharpest known bounds 4/(n(n-1)) <= kappa_EM(S_n) <= 2/(n-1) (Erbar-Maas-Tetali 2015; Fathi-Maas 2016) left a multiplicative gap of order Theta(n) between O(1/n^2) and the spectral-gap / modified log-Sobolev scale Theta(1/n). We prove that kappa_EM(S_n) = Theta(1/(n log n)), establishing that entropic Ricci curvature on S_n matches the Lee-Yau standard logarithmic Sobolev scale rather than the spectral gap lambda_1(S_n) = 2/(n-1) or the Gao-Quastel modified log-Sobolev constant rho_MLSI(S_n) = Theta(1/n), while improving the Erbar-Maas-Tetali lower bound by a factor of Theta(n/log n). First (Theorem 1.1), evaluating the discrete Bochner-Bakry-Emery forms on the Ewens density rho_theta(sigma) = theta^{c(sigma)} and cycle-count potential psi(sigma) = c(sigma) yields the exact closed form B_{S_n}(rho_theta, c)/A_{S_n}(rho_theta, c) = (1/(n(n-1))) * ((n+theta)(n+theta+1)/((theta+2)(theta+3))) * ((theta - theta^{-1})/log(theta) + 2) for all n >= 2 and theta in (0,inf)\{1}; setting theta = n proves kappa_EM(S_n) <= (4/(n log n))(1 + O(1/log n)) and super-constant separation kappa_EM(S_n)/rho_MLSI(S_n) = O(1/log n) -> 0. Second (Theorem 1.2), decomposing the S_n Bochner form into binom(n,3) copies of S_3 = K_{3,3} plus nonnegative commuting 4-cycles, we derive an exact 9-square Bregman identity B_cross^{(S_3)} = Q_sq + R_Breg (giving an immediate four-line proof of EMT's 4/(n(n-1)) bound); zero-overcounting Z/3Z-equivariant Cauchy-Schwarz elimination and an elementary six-variable scalar inequality prove B_cross^{(S_3)} >= c_1 sum_e (1/(1+s_e)) A_e with explicit constant c_1 = 1/2800, yielding unconditionally for all n >= 3 kappa_EM(S_n) >= max(4/(n(n-1)), (n-2)/(1400 n(n-1)(2 + log(n-2)))) = Omega(1/(n log n)). Third (Theorem 1.4), on S_3 = K_{3,3}, an exact one-parameter radial peak family rho_R = (R^2, 1, 1; R, R, R) with psi_rad = (2, 0, 0; 1, 1, 1) kills six of nine squares and six of twelve Bregman terms identically, yielding c(epsilon) <= (1+o(1))/log(1/epsilon) and proving that the S_3-reduction captures the exact asymptotic order, with certified integer witnesses demonstrating an edge-dipole to radial-peak crossover between epsilon = 1/4 and 1/10. Fourth (Theorem 1.5), for Star Transpositions on S_n (rate 1/(n-1) per swap (0,j)), kappa_EM^{star}(S_3) = kappa_EM(C_6) >= 0 whereas kappa_EM^{star}(S_n) < 0 strictly for every n >= 4: an exact 7-state lumpable quotient yields closed-form analytical negativity for all n >= 5, including kappa_EM^{star}(S_n) <= -(n-6)/(2(n-1)) for all n >= 7 (limsup <= -1/2 despite rho_MLSI^{star}(S_n) = Theta(1/n)) and explicit closed-form bounds at c = e^4 for n = 5 (-0.072756) and n = 6 (-0.196599), complemented by an explicit 24-vertex integer witness on full S_4 (kappa_EM^{star}(S_4) <= -0.064904). All analytic proofs are self-contained; 32 core theorems are formalized in standalone Init-only Lean 4.36.0 (0 sorryAx, 0 Classical.choice) and all numerical certificates are verified in AST-audited zero-float 60-digit interval arithmetic.

## Full Text

AIRR.SCIENCE · ARR-2026-7CSENQWT9N8GMTYS v1 [Probability Theory] 13 Dec 2026


1
n log n

Exact Entropic Ricci Curvature Scaling Order Θ
for Random Transpositions on Sn and
Negative-Curvature Collapse of Star Transpositions
Lluís Eriksson
Independent Researcher, Östersund, Sweden

December 10, 2026

Abstract
We determine the exact asymptotic order of the Erbar–Maas entropic Ricci curvature
κEM (Sn ) for the random transposition Markov chain on the symmetric group Sn (transition
4
2
≤ κEM (Sn ) ≤ n−1
rate 1/ n2 per transposition). Previously, the sharpest known bounds n(n−1)
(Erbar–Maas–Tetali [7]; Fathi–Maas [8]) left a multiplicative gap of order Θ(n) between O(1/n2 )
and the spectral-gap / modified log-Sobolev scale Θ(1/n). We prove that


1
,
κEM (Sn ) = Θ
n log n
establishing that entropic Ricci curvature on Sn matches the Lee–Yau standard logarithmic
2
Sobolev scale rather than the spectral gap λ1 (Sn ) = n−1
or the Gao–Quastel modified logSobolev constant ρMLSI (Sn ) = Θ(1/n), while improving the Erbar–Maas–Tetali lower bound
by a factor of Θ(n/ log n). Specifically, we establish four main results:
1. Exact Ewens upper bound and refutation of Θ(1/n) scaling (Theorem 1.1): Evaluating
the discrete Bochner–Bakry–Émery forms on the Ewens density ρθ (σ) = θc(σ) and cyclecount potential ψ(σ) = c(σ) yields the exact closed form, valid for every n ≥ 2 and
θ ∈ (0, ∞) \ {1},


1
(n + θ)(n + θ + 1) θ − θ−1
BSn (ρθ , c)
=
·
+2 .
ASn (ρθ , c)
n(n − 1)
(θ + 2)(θ + 3)
log θ

4
Setting θ = n proves κEM (Sn ) ≤ n log
n 1 + O(1/ log n) and establishes super-constant
separation κEM (Sn )/ρMLSI (Sn ) = O(1/ log n) → 0.
1
2. Exact 9-square S3 -Bregman identity and matching Ω( n log
n ) lower bound (Theorem 1.2):

n
∼
Decomposing the Sn Bochner form into 3 copies of S3 = K3,3 plus nonnegative commut(S3 )
ing 4-cycles, we derive an exact 9-square Bregman decomposition Bcross
= Qsq +RBreg (giv4
ing an immediate four-line proof of Erbar–Maas–Tetali’s n(n−1) bound). Zero-overcounting
Cauchy–Schwarz elimination of ψ and an elementary six-variable scalar inequality prove
P 1
(S3 )
1
Bcross
≥ c1 e 1+s
Ae with explicit constant c1 = 2,800
, yielding unconditionally for all
e
n≥3


4
n−2
1
κEM (Sn ) ≥ max
,
= Ω
.
n(n − 1) 1400 n(n − 1)(2 + log(n − 2))
n log n

3. S3 edge-to-radial phase transition and tightness of the S3 -reduction (Theorem 1.4): On
S3 ∼
= K3,3 , the weighted curvature constant c(ϵ) = inf Φϵ /AS3 obeys c(ϵ) = Θ(1/ log(1/ϵ))
as ϵ → 0+ . An exact one-parameter radial peak family ρR = (R2 , 1, 1; R, R, R) with
ψrad = (2, 0, 0; 1, 1, 1) kills six of nine squares and six of twelve Bregman terms identically,
1+o(1)
yielding c(ϵ) ≤ log(1/ϵ)
and proving that the S3 -reduction already captures the sharp
asymptotic order on Sn . Certified integer witnesses locate a sharp crossover from edge1
dipole to radial-peak dominance between ϵ = 41 and ϵ = 10
.

1


4. Negative-curvature collapse of Star Transpositions and complete structural trichotomy
1
(Theorem 1.5): For the Star Transposition chain on Sn (rate n−1
per swap (0, j)),
star
star
κEM (S3 ) = κEM (C6 ) ≥ 0, whereas κEM (Sn ) < 0 strictly for every n ≥ 4. On an
exact 7-state lumpable quotient, complete cancellation of logarithms yields closed-form
n−6
analytical proofs of negativity for all n ≥ 5: κstar
EM (Sn ) ≤ − 2(n−1) for all n ≥ 7 (hence
1
star
lim supn→∞ κstar
EM (Sn ) ≤ − 2 despite ρMLSI (Sn ) = Θ(1/n)) together with explicit closedstar
4
form bounds κEM (S5 ) ≤ −0.072756 and κstar
EM (S6 ) ≤ −0.196599 at c = e , complemented
star
by an explicit 24-vertex integer witness on full S4 (κEM (S4 ) ≤ −0.064904). Together with
Bernoulli–Laplace J(n, k) (κEM = Θ(λ1 )), this completes a sharp three-regime geometric
trichotomy governed by local Cayley-graph closure.
All analytic proofs are completely self-contained; 32 core algebraic and inequality theorems
are formalized in standalone Init-only Lean 4.36.0 (0 sorryAx, 0 Classical.choice), and
all numerical certificates are verified in AST-audited zero-float 60-digit interval arithmetic.

1

Introduction and Main Results

In their foundational framework for discrete Ricci curvature via optimal transport, Maas [13], Erbar
and Maas [6], and Mielke [14] defined the entropic Ricci curvature κEM (X, Q, π) of an irreducible,
reversible, finite-state continuous-time Markov chain (X, Q, π) as the largest constant κ ∈ R
P
for which the relative entropy Entπ (ρ) := x∈X ρ(x) log ρ(x) π(x) is κ-geodesically convex along
constant-speed geodesics in the discrete Benamou–Brenier Wasserstein metric W. By the discrete
Bochner–Bakry–Émery characterization [6, Theorem 4.5], κEM (X, Q, π) admits the equivalent
variational representation
κEM (X, Q, π) =

inf

ρ∈P+ (X)
ψ:X→R nonconst.

B(ρ, ψ)
,
A(ρ, ψ)

(1)

where P+ (X) := {ρ : X → (0, ∞) : x∈X ρ(x)π(x) = 1} (since both A and B are positively
homogeneous of degree 1 in ρ, the infimum over P+ (X) coincides with that over all positive
functions ρ : X → (0, ∞)), and the quadratic forms A and B are recalled precisely in Section 2.
A central motivation for establishing lower bounds κEM ≥ κ > 0 is their hierarchy of functionalinequality consequences [6, Section 1]: positive entropic curvature implies the modified logarithmic
Sobolev inequality (MLSI) with constant 2κ, the discrete Talagrand transportation inequality, and
the Poincaré spectral gap inequality:
P

2 κEM (X, Q, π) ≤ ρMLSI (X, Q, π) ≤ 2 λ1 (X, Q, π),

(2)

ρ)
where ρMLSI := inf ρ̸=1 E(ρ,log
Entπ (ρ) is the Bobkov–Tetali modified log-Sobolev constant [1] and λ1 is
the spectral gap of −L. For product chains such as the discrete hypercube Qd (with jump rate
1/d per coordinate), all three quantities coincide: κEM (Qd ) = 21 ρMLSI (Qd ) = λ1 (Qd ) = d2 [6].

1.1

The Eleven-Year Open Problem on Random Transpositions

To probe entropic curvature beyond product spaces, Erbar, Maas, and Tetali [7] (see also Fathi and
Maas [8]) introduced a general Bochner-type curvature criterion for interacting particle systems and
applied it to two flagship models of card shuffling and discrete concentration: the Bernoulli–Laplace
model on the Johnson graph J(n, k) and the random transposition model on the symmetric group
Sn .
For random transpositions on Sn (n ≥ 2), the chain jumps from σ ∈ Sn to στ at rate

1
Q(σ, στ ) = m
for each of the m := n2 = n(n−1)
transpositions τ = (ij) (1 ≤ i < j ≤ n), with
2
1
uniform stationary measure π(σ) = n!
and generator
(LSn f )(σ) =


1 X
f (στij ) − f (σ) .
m 1≤i<j≤n

2

(3)


The spectral and functional-analytic constants of (3) are classical benchmarks of Markov chain
theory:
2
• Spectral gap: λ1 (Sn ) = n−1
(Diaconis–Shahshahani [5]).

• Modified log-Sobolev constant: ρMLSI (Sn ) = Θ(1/n) (Gao–Quastel [10]; Goel [11]; Bobkov–
Tetali [1]; see also Bristiel–Caputo [2]).


1
• Standard log-Sobolev constant: ρLSI (Sn ) = Θ n log
n (Lee–Yau [12], matching the Diaconis–
Saloff-Coste [4] upper bound).
n
For the Bernoulli–Laplace model J(n, k) (normalized to total jump rate 1, so λ1 = k(n−k)
), Erbar–
n+2
Maas–Tetali [7, Theorem 1.1] proved the sharp-order bound κEM (J(n, k)) ≥ 2k(n−k) = Θ(λ1 ). By
contrast, for random transpositions on Sn , the absence of triangles in the Cayley graph prevented
their commutator scheme from extracting a factor of n, yielding [7, Theorem 1.2] (recovered within
the systematic framework of Fathi–Maas [8])

4
2
≤ κEM (Sn ) ≤ λ1 (Sn ) =
.
n(n − 1)
n−1

(4)

This left an order-Θ(n) gap between the lower bound O(1/n2 ) and the upper bound Θ(1/n),
raising the natural question whether κEM (Sn ) scales like Θ(1/n) (which would give an entropiccurvature proof of the Gao–Quastel MLSI via (2)) or decays strictly faster. (For comparison, the
2
Ollivier–Ricci curvature of random transpositions is κOR (Sn ) = n−1
= λ1 (Sn ) via the canonical
transposition coupling; in the complementary direction of comparing Ollivier curvature with MLSI
on general graphs, Caputo–Münch–Salez [3] recently disproved the Peres–Tetali conjecture.)

1.2

Statement of Main Results

We completely resolve the asymptotic order of κEM (Sn ) in both directions: neither endpoint of (4)
is the truth.
Instead, κEM (Sn ) lives at the exact intermediate Lee–Yau logarithmic Sobolev scale

1
Θ n log
.
n
Theorem 1.1 (Exact Ewens Bochner Identity and Upper Bound on κEM (Sn )). For every integer
n ≥ 2 and every θ ∈ (0, ∞) \ {1}, let ρθ (σ) := θc(σ) be the unnormalized Ewens density and
ψ(σ) := c(σ) be the cycle-count functional on Sn . Then the Erbar–Maas Bochner Rayleigh quotient
of the random transposition chain (3) satisfies the exact identity
BSn (ρθ , c)
1
(n + θ)(n + θ + 1)
=
·
ASn (ρθ , c)
n(n − 1)
(θ + 2)(θ + 3)

!

θ − θ−1
+2 .
log θ

(5)

In particular, setting θ = n yields for every n ≥ 3 the explicit upper bound
2(2n + 1)
κEM (Sn ) ≤
(n − 1)(n + 2)(n + 3)

n − n−1
+2
log n

!

4
2
1
=
1+
+O
n log n
log n
n


 

.

(6)

Consequently, κEM (Sn )/λ1 (Sn ) = O(1/ log n) → 0 and κEM (Sn )/ρMLSI (Sn ) = O(1/ log n) → 0,
proving that no uniform constant factor relates κEM (Sn ) to the Gao–Quastel modified log-Sobolev
constant ρMLSI (Sn ).
The matching lower bound requires a genuinely nonlinear discrete Bochner mechanism that
exploits the logarithmic-mean Bregman divergence across non-commuting pairs of transpositions.
Every pair of incident transpositions generates an S3 ∼
= K3,3 subgroup, and decomposing LSn over
the n3 copies of S3 plus commuting 4-cycles isolates a 6-vertex weighted curvature functional
(S )

(S )

3
3
1
Φϵ := ϵ Bdiag
+ Bcross
at ϵ = n−2
.

3


Theorem 1.2 (Exact 9-Square S3 -Bregman Identity and Matching Lower Bound). Let S3 carry
the unnormalized transposition graph K3,3 with bipartition A = {a1 , a2 , a3 } (even permutations),
B = {b1 , b2 , b3 } (odd permutations), density values ρ|A = (a1 , a2 , a3 ) ∈ (0, ∞)3 , ρ|B = (b1 , b2 , b3 ) ∈
(0, ∞)3 , and potential values ψ|A = (u1 , u2 , u3 ), ψ|B = (v1 , v2 , v3 ).
(S )

3
(a) Exact 9-square Bregman identity: The cross-interaction Bochner form Bcross
:= BK3,3 −
P3
r=1 BMr (where M1 , M2 , M3 are the three perfect matchings corresponding to the three
transpositions in S3 ) satisfies identically

(S3 )
Bcross
(ρ, ψ) =

3
X
1 X
Dij (ρ) (ui − vj )2 ,
Wiℓ;jk (ui + uℓ − vj − vk )2 +
4 1≤i<ℓ≤3
i,j=1
1≤j<k≤3

|
{z

|

{z

Qsq (ρ,ψ)

}

RBreg (ρ,ψ)

}

(7)

where Wiℓ;jk := θ(ai , bj ) + θ(ai , bk ) + θ(aℓ , bj ) + θ(aℓ , bk ) > 0 and
Dij (ρ) :=


1 XX
Bregθ (bk , aℓ ) (ai , bj ) ≥ 0,
4 ℓ̸=i k̸=j

(8)

with Bregθ ((x′ , y ′ )∥(x, y)) := θ1 (x, y)x′ + θ2 (x, y)y ′ − θ(x′ , y ′ ) ≥ 0.
1
(b) Log-ratio coercivity on S3 : With the explicit constant c1 := 2,800
, for every ρ ∈ (0, ∞)6 and
ψ ∈ R6 ,
X
1
(S3 )
Bcross
(ρ, ψ) ≥ c1
Ae (ρ, ψ).
(9)
1 + | log(ρx /ρy )|
e=(x,y)∈E(K )
3,3

(c) Unconditional all-n lower bound: Consequently, for every ϵ ∈ (0, 1] the weighted S3 curvature
(S )

constant c(ϵ) := inf ρ,ψ
every integer n ≥ 3,

(S )

3 (ρ,ψ)+B 3 (ρ,ψ)
ϵBdiag
cross
c1
satisfies c(ϵ) ≥ 2+log(1/ϵ)
, and unconditionally for
AS3 (ρ,ψ)

4
n−2

κEM (Sn ) ≥ max
,
n(n − 1) 1400 n(n − 1) 2 + log(n − 2)

!


= Ω

1
.
n log n


(10)

Corollary 1.3 (Resolution of the Erbar–Maas–Tetali Scaling Problem). For the random transposition Markov chain (3) on Sn ,
1
κEM (Sn ) = Θ
n log n


= Θ ρLSI (Sn ) ≪ ρMLSI (Sn ) = Θ


1
.
n

 

A natural question is whether the S3 -subgroup reduction in Theorem 1.2 loses a factor of log n,
or whether c(ϵ) itself decays at the exact rate Θ(1/ log(1/ϵ)). Our third theorem proves that the
S3 -reduction is asymptotically tight in order and uncovers a sharp phase transition in the extremal
geometry of S3 ∼
= K3,3 .
(S )

(S )

3
3
Theorem 1.4 (S3 Edge-to-Radial Phase Transition and Tightness of c(ϵ)). Let Φϵ := ϵ Bdiag
+Bcross
and c(ϵ) := inf ρ,ψ Φϵ (ρ, ψ)/AS3 (ρ, ψ) on S3 ∼
= K3,3 .

(a) Exact radial-peak identity and tight asymptotic order: On the one-parameter radial family ρR = (a1 , a2 , a3 ; b1 , b2 , b3 ) = (R2 , 1, 1; R, R, R) (R > 1) with integer potential ψrad =
(2, 0, 0; 1, 1, 1), six of the nine squares in Qsq and six of the twelve Bregman summands in
RBreg vanish identically, giving for all R > 1 and ϵ > 0
Φϵ (ρR , ψrad )
R − R−1
= ϵ 1+
AS3 (ρR , ψrad )
2 log R

!

+

R − R−1 + 2 log R
.
(R + 2) log R

(11)

1+o(1)
2
Setting R = ϵ log(1/ϵ)
yields c(ϵ) ≤ log(1/ϵ)
as ϵ → 0+ . Combined with Theorem 1.2(c),


1
c(ϵ) = Θ log(1/ϵ)


as ϵ → 0+ .
4


(b) Certified edge-to-radial crossover: Certified 60-digit interval upper bounds from explicit integer
witnesses (Table 3) prove that the localized edge-dipole family outperforms the radial-peak
family for ϵ ∈ {1, 21 , 41 }, whereas the radial-peak family strictly outperforms the edge-dipole
1 1
1
1
family for ϵ ∈ { 10
, 20 , 100
, 1000
} (the edge-dipole quotient saturates near 0.49 as ϵ → 0+ ,
while the radial quotient decays to 0 like 1/ log(1/ϵ)).
Finally, Theorem 1.2 raises a sharp structural question: what happens if we remove the
S3 ∼
= K3,3 local closure while preserving both triangle-freeness and ρMLSI = Θ(1/n)? The canonical
testbed is the Star Transposition Markov chain on Sn (n ≥ 3), which jumps from σ to στ0j at
1
rate n−1
for each j ∈ {1, . . . , n − 1} (indexing elements by {0, 1, . . . , n − 1}). Its spectral gap is
1
star
λ1 (Sn ) = n−1
[9] and its modified log-Sobolev constant satisfies ρstar
MLSI (Sn ) = Θ(1/n) [10, 11], yet
no pair of star transpositions (0, j), (0, k) closes into a third star transposition (j, k). Remarkably,
the entropic Ricci curvature does not merely lose a log n factor—it collapses to a strictly negative
−Ω(1) constant for every n ≥ 4.
Theorem 1.5 (Negative-Curvature Collapse of Star Transpositions for All n ≥ 4). Let κstar
EM (Sn )
1
denote the entropic Ricci curvature of the Star Transposition chain on Sn (rate n−1
per star swap
(0, j), 1 ≤ j ≤ n − 1).
(a) Nonnegativity at n = 3: The Cayley graph of Star Transpositions on S3 is isomorphic to the
6-cycle C6 with edge rate 12 , hence κstar
EM (S3 ) = κEM (C6 ) ≥ 0 [6, Theorem 1.3].
(b) Exact rational negative bound for all n ≥ 7: On the exact 7-state reversible Markov quotient
induced by the pair (σ(0), σ(1)), the density ρε = (1, 1, ε, ε, c−1 , c−1 , ε2 ) (c > 1) and integer
potential ψ = (1, −1, −1, 1, −1, 1, 0) achieve exact cancellation of all logarithmic terms in the
ε ↓ 0 limit, yielding for every n ≥ 4 and c > 1
κstar
EM (Sn ) ≤ lim

BSstar
(ρ̃ε , ψ̃)
n

ε↓0 Astar (ρ̃ε , ψ̃)
Sn

= −

cn − 6c − 2n + 4
.
2c(n − 1)

(12)

Letting c → ∞ gives unconditionally for every n ≥ 7
κstar
EM (Sn ) ≤ −

n−6
< 0,
2(n − 1)

whence

1
lim sup κstar
EM (Sn ) ≤ − .
2
n→∞

(13)

n−6
star
star
In particular, κstar
EM (Sn )/λ1 (Sn ) ≤ − 2 → −∞ despite ρMLSI (Sn ) = Θ(1/n).

(c) Closed-form analytical negative bounds for n ∈ {5, 6}: Setting c = e4 (log c = 4) and
ψ3/4 = ( 34 , − 34 , −1, 1, −1, 1, 0) in the same ε ↓ 0 quotient limit eliminates all logarithms and
yields explicit closed-form bounds verifiable by hand from 54 < e4 < 55:
κstar
EM (S5 ) ≤ −0.072756 < 0,

κstar
EM (S6 ) ≤ −0.196599 < 0.

Hence κstar
EM (Sn ) < 0 is proved purely analytically for every n ≥ 5.
(d) Explicit 24-vertex integer witness on S4 : An explicit positive integer density ρ ∈ Z24
>0 and
integer potential ψ ∈ Z24 on the full Cayley graph of S4 (Table 4) certify κstar
(S
4) ≤
EM
−0.064904 < 0.
Consequently, κstar
EM (Sn ) < 0 strictly for every integer n ≥ 4, with a sharp sign-change transition at
nc = 4.
Combining Theorems 1.1–1.5 with Erbar–Maas–Tetali’s theorem for Bernoulli–Laplace yields a
complete three-regime structural trichotomy for transposition-type Markov chains (Table 1): local
Cayley-graph closure governs whether entropic curvature matches the spectral gap, incurs a log n
entropic penalty, or collapses to −Ω(1).
5


Table 1: Complete structural trichotomy of Erbar–Maas entropic Ricci curvature across classical
transposition-type Markov chains (all normalized to total jump rate 1).
Markov Chain

Local Closure

λ1

ρMLSI

Bernoulli–Laplace J(n, k)

Triangles (K3 )

n
k(n−k)
2
n−1
1
n−1

Θ(λ1 )

Random Transp. Sn
Star Transp. Sn

2

△-free, S3 -closed
△-free, S3 -free

Θ( n1 )
Θ( n1 )

Entropic Ricci Curvature κEM
n+2
≥ 2k(n−k)
= Θ(λ1 ) [7]
1
n log n


Θ
= Θ(ρLSI ) (Thms. 1.1–1.2)
≥ 0 (n=3), < 0 ∀n≥4, lim sup ≤ − 12 (Thm. 1.5)

Preliminaries on the Discrete Bochner Calculus

Let (X, Q, π) be a finite, irreducible, reversible Markov chain: Q(x, y) ≥ 0 for x ̸= y, π(x) > 0, and
P
π(x)Q(x, y) = π(y)Q(y, x) for all x, y ∈ X, with generator (Lf )(x) = y∈X Q(x, y)(f (y) − f (x)).
Definition 2.1 (Logarithmic mean, partial derivatives, and Bregman divergence). The logarithmic
mean θ : (0, ∞)2 → (0, ∞) is defined by
a−b
θ(a, b) := log a − log b

a




if a ̸= b,
if a = b.

Its partial derivatives θ1 (a, b) := ∂a θ(a, b) and θ2 (a, b) := ∂b θ(a, b) are scale-invariant functions
θ1 (a, b) = g(a/b) and θ2 (a, b) = g(b/a), where g : (0, ∞) → (0, ∞) is given by

g(r) :=


log r − (1 − r−1 )




if r ̸= 1,


1



if r = 1.

(log r)2

2

(14)

Since
θ is C ∞ , symmetric, positively 1-homogeneous, and jointly concave on (0, ∞)2 (as θ(a, b) =
R 1 1−s s
b ds is an integral of jointly concave functions), Euler’s identity θ1 (a, b)a + θ2 (a, b)b = θ(a, b)
0 a
holds identically, and the associated Bregman divergence
Bregθ (x′ , y ′ ) (x, y) := θ1 (x, y) x′ + θ2 (x, y) y ′ − θ(x′ , y ′ )


(15)

is nonnegative for all x, y, x′ , y ′ > 0, vanishing if and only if (x′ , y ′ ) = λ(x, y) for some λ > 0.
For ρ : X → (0, ∞) and ψ, ϕ : X → R, the Erbar–Maas [6] bilinear and Bochner forms are
A(ρ, ψ, ϕ) :=
B(ρ, ψ) :=

1 X
Q(x, y)π(x) θ(ρx , ρy ) (ψy − ψx )(ϕy − ϕx ),
2 x,y∈X

A(ρ, ψ) := A(ρ, ψ, ψ), (16)


1 X
Q(x, y)π(x) θ1 (ρx , ρy )(Lρ)x + θ2 (ρx , ρy )(Lρ)y (ψy − ψx )2 − A(ρ, ψ, Lψ).
4 x,y∈X

(17)
By [6, Theorem 4.5], κEM (X, Q, π) ≥ κ if and only if B(ρ, ψ) ≥ κ A(ρ, ψ) for all ρ ∈ (0, ∞)X and
ψ ∈ RX . Moreover, B is bilinear in the transition kernel Q (regarding Q as appearing once in
P
the outer edge sum and once inside Lρ and Lψ): if L = α Lα is a decomposition into reversible
generators sharing the same stationary measure π, then
BL (ρ, ψ) =

X

Bα,α (ρ, ψ) +

α

X

Bcross (α, β; ρ, ψ),

α<β

where Bcross (α, β) := BLα +Lβ − BLα − BLβ .
We collect three elementary lemmas used throughout the paper.
6

(18)


Lemma 2.2 (Exact invariance under reversible Markov lumping). Let Φ : X → Y be a surjection
onto a finite state space Y that is a Markov lumping of (X, Q, π): for all u, v ∈ Y (u ̸= v), the total
P
P
jump rate Q̄(u, v) := y∈Φ−1 (v) Q(x, y) is independent of x ∈ Φ−1 (u). Set π̄(u) := x∈Φ−1 (u) π(x).
Then (Y, Q̄, π̄) is reversible, and for every ρ ∈ (0, ∞)Y and ψ ∈ RY with lifts ρ̃ := ρ ◦ Φ, ψ̃ := ψ ◦ Φ,
AX (ρ̃, ψ̃) = AY (ρ, ψ),

BX (ρ̃, ψ̃) = BY (ρ, ψ).

Consequently, κEM (X, Q, π) ≤ κEM (Y, Q̄, π̄).
Proof. For every f : Y → R and x ∈ Φ−1 (u),
(LX (f ◦ Φ))(x) =

X

Q(x, y) f (v) − f (u) =

X


v̸=u y∈Φ−1 (v)

X

Q̄(u, v) f (v) − f (u) = (LY f )(u).


v̸=u

Reversibility π̄(u)Q̄(u, v) = x∈Φ−1 (u), y∈Φ−1 (v) π(x)Q(x, y) = π̄(v)Q̄(v, u) follows immediately.
Grouping the sums in (16)–(17) by fibers (Φ(x), Φ(y)) = (u, v) (intra-fiber terms with u = v vanish
because ψ̃y − ψ̃x = 0) gives AX (ρ̃, ψ̃) = AY (ρ, ψ) and BX (ρ̃, ψ̃) = BY (ρ, ψ) identically.
P

Lemma 2.3 (Exact single-edge Bochner identity). For a single undirected unit-weight edge
e = {x, y} with Qe (x, y) = Qe (y, x) = 1, π ≡ 1, and log-ratio se := | log(ρx /ρy )| ≥ 0,
Be,e (ρ, ψ) =


1+

sinh se
Ae (ρ, ψ),
se


(19)

0
:= 1. In particular, Be,e (ρ, ψ) ≥ 2 Ae (ρ, ψ), with equality iff ρx = ρy .
where sinh
0

Proof. Set a = ρx , b = ρy , and ∆ = ψy − ψx . For the single edge e, (Le ρ)x = b − a, (Le ρ)y = a − b,
and (Le ψ)y − (Le ψ)x = −2∆. Summing both directions (x, y) and (y, x) in (16)–(17) gives
Ae = θ(a, b)∆2 and
Be,e =


1
(b − a) θ1 (a, b) − θ2 (a, b) + 2θ(a, b) ∆2 .
2


For a = b this equals 2a∆2 = 2Ae . For a ̸= b, write r = a/b = es (s =
̸ 0). Using (14),
2 log r−(r−r−1 )
log r
2s−2 sinh s
b−a
s
=
, while 2θ(a,b) = − 2 = − 2 . Hence
θ1 (a, b) − θ2 (a, b) =
(log r)2
s2
Be,e
s 2s − 2 sinh s
sinh s
= 1+
.
= 2− ·
Ae
2
s2
s
Lemma 2.4 (Elementary two-sided bounds on g(e±t )). For every t ≥ 0, the function g in (14)
satisfies:
(G1)

1
1
≤ g(et ) ≤
,
2+t
1+t

P
t
(G2) t 7→ g(e−t ) = ∞
k=2

k−2

k!

is strictly increasing on [0, ∞), with g(e−t ) ≥ max

for all t ≥ 0 and g(e−t ) ≥

et
1
,
2 (2 + t)2

!

et
for all t ≥ 3.
2t2

Proof. At t = 0, g(1) = 12 satisfies (G1)–(G2) directly. Let t > 0. For the upper bound in (G1),
−t
1
g(et ) = t−1+e
≤ 1+t
is equivalent to (1 + t)(t − 1 + e−t ) ≤ t2 , i.e., e−t (1 + t) ≤ 1, which holds
t2
1
since et ≥ 1 + t. For the lower bound in (G1), g(et ) ≥ 2+t
is equivalent to (2 + t)(t − 1 + e−t ) ≥ t2 ,
−t
i.e., e (2 + t) ≥ 2 − t; for t ≥ 2 this is immediate since the right-hand side is ≤ 0, while for
t2
t3
t ∈ (0, 2) multiplying by et gives 2 + t ≥ (2 − t)et , equivalently et ≤ 2+t
2−t = 1 + t + 2 + 4 + · · · ,
t

1
1
which holds termwise since k!
≤ 2k−1
for all k ≥ 1. For (G2), g(e−t ) = e −1−t
=
t2

7

P∞

k=2

tk−2
k!

has


strictly positive coefficients, so it is strictly increasing on [0, ∞) with g(e−t ) ≥ g(1) = 12 . Moreover,
2
3
(2 + t)2 (et − 1 − t) − t2 et = (4 + 4t)et − (2 + t)2 (1 + t). Using et ≥ 1 + t + t2 + t6 ,
t2 (2t2 + 5t + 3)
t2 (2t + 3)(t + 1)
t2 t3
−(2+t)2 (1+t) =
=
> 0
(4+4t) 1 + t + +
2
6
3
3
!

(t > 0),

t

e
t
3 > 20 > 8, and
proving g(e−t ) ≥ (2+t)
2 . Finally, for t ≥ 3, e − 2(1 + t) > 0 (at t = 3, e
d
1 t
et
t
t
t
−t
dt (e − 2 − 2t) = e − 2 > 0), so e − 1 − t ≥ 2 e , proving g(e ) ≥ 2t2 .

3

Proof of Theorem 1.1: Exact Ewens Bochner Identity

For σ ∈ Sn , let c(σ) be the number of cycles of σ and let Ck (σ) be the number of k-cycles
(1 ≤ k ≤ n). Multiplying σ by a transposition τ = (ij) either splits a single cycle of length
L = a + b into two cycles of lengths a, b ≥ 1 (c(στ ) = c(σ) + 1) or merges two distinct cycles
(c(στ ) = c(σ) − 1). Thus the numbers of splitting and merging transpositions at σ are
S(σ) =

n
X
k=1

!

k
Ck (σ),
2

M (σ) = m − S(σ),

m =

n
2

!

=

n(n − 1)
.
2

Under the Ewens probability measure Pθ (σ) := θc(σ) /Zn (θ) (θ > 0), the partition function is the
P
Q
rising factorial Zn (θ) := σ∈Sn θc(σ) = θ(n) := n−1
j=0 (θ + j), with exponential generating function
P∞

n=0

Zn (θ) n
−θ
n! z = (1 − z) .

Lemma 3.1 (Exact Ewens moments via generating functions). For every n ≥ 2 and θ > 0, define
P P
the split-product statistic A(σ) := γ τ splits γ aτ bτ , where a transposition τ splits a cycle γ of
length L into two cycles of lengths aτ , bτ (aτ + bτ = L). Then:
m
,
θ+1
θ(n + θ)(n + θ + 1)
Varθ (S)
=
,
Eθ [S]
(θ + 1)(θ + 2)(θ + 3)
Eθ [A]
(n + θ)(n + θ + 1)
=
.
Eθ [S]
(θ + 2)(θ + 3)
Eθ [S] =

(20)
(21)
(22)

Proof. By the exponential formula for permutations, for any formal weights (wk )k≥1 ,
∞
X
zn X Y
n=0

(θwk )
n! σ∈S k≥1

Ck (σ)

n

∞
X

zk
= exp θ
wk
k
k=1

!

.

Consequently, for any linear cycle functional X(σ) = k≥1 fk Ck (σ) with Gf (z) :=
P
k
Gf 2 (z) := k≥1 fk2 zk , differentiating once and twice at w ≡ 1 yields
P

∞
X
Zn (θ)
n=0
∞
X

n!

zk
k≥1 fk k and

P

Eθ [X] z n = θ Gf (z) (1 − z)−θ ,

(23)


Zn (θ)
Eθ [X 2 ] z n = θ2 Gf (z)2 + θGf 2 (z) (1 − z)−θ .
n!
n=0

(24)

We also record the elementary coefficient-extraction ratio for r ∈ {2, 3, 4} and q ∈ {2, 4}:
nr
[z n ] z r (1 − z)−(θ+q)
nr (θ + q)(n−r)
=
=
[z n ] (1 − z)−θ
θ(n)
8

Qq−r−1
j=0

Qq−1

(n + θ + j)

j=0 (θ + j)

(25)


(where an empty product equals 1, and nr = n(n − 1) · · · (n − r + 1)).

For S(σ) (fk = k2 = k(k−1)
):
2
Gf (z) =

∞
z2
1X
(k − 1)z k =
.
2 k=2
2(1 − z)2

m
Applying (23) and (25) with r = q = 2 immediately yields Eθ [S] = 2θ n(n−1)
θ(θ+1) = θ+1 , proving (20).
Next,

Gf 2 (z) =
=

∞
∞

1X
1X
k(k − 1)2 z k =
k(k − 1)(k − 2) + k(k − 1) z k
4 k=2
4 k=2

2z 2
z 2 (1 + 2z)
6z 3
+
=
.
4(1 − z)4 4(1 − z)3
2(1 − z)4
2

Zn (θ)
θ 4
θ 2
2 n
3
−(θ+4) .
Substituting Gf and Gf 2 into (24) gives
n! Eθ [S ] z =
4 z + θz + 2 z (1 − z)
Extracting [z n ] via (25) (q = 4, r ∈ {2, 3, 4}) and dividing by Eθ [S] = n(n−1)
2(θ+1) gives

P

Eθ [S 2 ]
=
Eθ [S]


θ
2 (n − 2)(n − 3) + 2(n − 2)(n + θ) + (n + θ)(n + θ + 1)

(θ + 2)(θ + 3)

.

Subtracting Eθ [S] = n(n−1)
2(θ+1) over the common denominator 2(θ + 1)(θ + 2)(θ + 3) yields the exact
polynomial identity


(θ + 1) θ(n − 2)(n − 3) + 4(n − 2)(n + θ) + 2(n + θ)(n + θ + 1) − n(n − 1)(θ + 2)(θ + 3)
= 2θ(n + θ)(n + θ + 1),
which holds identically in Z[n, θ] (and is formalized in Lean 4.36.0 in Section 7), proving (21).
Finally, for a cycle of length k, summing ab over all k2 unordered pairs of positions on the
cycle equals
!
!
!
X
k
k
k 2 (k 2 − 1)
k
1 k−1
+3
+
.
k a(k − a) =
= 2
3
2
4
2 a=1
12
Hence A(σ) =

P

k≥2

k2 (k2 −1)
Ck (σ) has generating function
12

GA (z) =
=

∞
∞

1 X
1 X
k(k 2 − 1)z k =
k(k − 1)(k − 2) + 3k(k − 1) z k
12 k=2
12 k=2

6z 3
6z 2
z2
+
=
.
12(1 − z)4 12(1 − z)3
2(1 − z)4

Applying (23) and (25) (r = 2, q = 4) gives Eθ [A] = 2θ n(n−1)(n+θ)(n+θ+1)
= Eθ [S] (n+θ)(n+θ+1)
θ(θ+1)(θ+2)(θ+3)
(θ+2)(θ+3) ,
proving (22).
Proof of Theorem 1.1. Fix n ≥ 2 and θ ∈ (0, ∞) \ {1}, and set ρ(σ) = θc(σ) and ψ(σ) = c(σ). For
every σ ∈ Sn ,
(LSn ρ)(σ) =

ρ(σ)
M (σ)
(θ − 1) S(σ) −
,
m
θ


(LSn ψ)(σ) =

S(σ) − M (σ)
2S(σ) − m
=
.
m
m

−1
Notice from (20) that S(σ) − Mθ(σ) = (1 + θ−1 )S(σ) − m
θ = (1 + θ )(S(σ) − Eθ [S]).
Partition the directed edges of the Cayley graph of Sn into unordered split/merge pairs {σ, σ ′ },
where σ ′ = στ satisfies c(σ ′ ) = c(σ) + 1 (so ρ(σ ′ ) = θρ(σ) and ψ(σ ′ ) − ψ(σ) = 1). Every pair {σ, σ ′ }

9


1
contributes two directed edges (σ → σ ′ ) and (σ ′ → σ) of equal weight mn!
and equal logarithmic
′
mean θ(ρ(σ), ρ(σ )) = ρ(σ)θ(1, θ). Summing over both directions of every pair {σ, σ ′ } in (16) gives

ASn (ρθ , c) =

1 X
Zn (θ)
S(σ) ρ(σ) θ(1, θ) =
θ(1, θ) Eθ [S].
mn! σ∈S
mn!

(26)

n

Decompose BSn (ρθ , c) = B1 − B2 according to the two terms in (17). For B1 , summing both
directions of each pair {σ, σ ′ } multiplies the factor 14 by 2:
B1 =


X 
1
θ1 (1, θ)(LSn ρ)(σ) + θ2 (1, θ)(LSn ρ)(σ ′ ) .
2mn! {σ,σ′ }

Every σ appears as the lower-cycle endpoint of S(σ) pairs, while every σ ′ appears as the upper-cycle
endpoint of M (σ ′ ) pairs. Therefore,


1 X
Zn (θ)
Zn (θ) θ2 − 1
(θ − 1)(1 + θ−1 ) Eθ S(S − Eθ [S]) =
Varθ (S),
(LSn ρ)(σ) =
n! {σ,σ′ }
mn!
mn!
θ


1 X
Zn (θ)
Zn (θ) θ2 − 1
(LSn ρ)(σ ′ ) =
(θ − 1)(1 + θ−1 ) Eθ M (S − Eθ [S]) = −
Varθ (S),
n! {σ,σ′ }
mn!
mn!
θ
θ−1
since M = m − S implies Covθ (M, S) = − Varθ (S). Using θ(1, θ) = log
θ and θ1 (1, θ) − θ2 (1, θ) =
−1

log θ
g(θ−1 ) − g(θ) = θ−θ(log−2
, dividing B1 by (26) and substituting (21) gives
θ)2

B1
1 θ+1
=
·
ASn (ρθ , c)
2m
θ

θ(n + θ)(n + θ + 1)
θ − θ−1
−2
log θ
(θ + 1)(θ + 2)(θ + 3)
!

1 (n + θ)(n + θ + 1)
=
·
2m
(θ + 2)(θ + 3)

!

θ − θ−1
−2 .
log θ

(27)

For −B2 = −ASn (ρθ , c, LSn c), on each split pair
(σ, σ′ ) where a cycle of length a+b splits into cycles
a
′
of lengths a and b, we have S(σ ) − S(σ) = 2 + 2b − a+b
= −ab, so (LSn ψ)(σ ′ ) − (LSn ψ)(σ) =
2
2
2ab
′
′
m (S(σ ) − S(σ)) = − m . Summing both directions of every pair {σ, σ } yields
1 X
2ab
−B2 = −
ρ(σ) θ(1, θ) −
mn! {σ,σ′ }
m


=

2Zn (θ)
θ(1, θ) Eθ [A].
m2 n!

Dividing by (26) and substituting (22) gives
−B2
2 Eθ [A]
1 (n + θ)(n + θ + 1)
=
·
=
·
· 4.
ASn (ρθ , c)
m Eθ [S]
2m
(θ + 2)(θ + 3)

(28)

Adding (27) and (28) and substituting 2m = n(n − 1) produces (5).
To obtain (6), note that for θ = cn (c > 0 fixed, n → ∞), the right-hand side of (5) is
2
1
2
asymptotically (1+c)
c
n log n , which is uniquely minimized over c > 0 at c = 1 (since (1 + c) /c =
4 + (c − 1)2 /c ≥ 4). Setting θ = n in (5) yields (6).
Remark 3.2 (Exponential cycle potentials). Replacing ψ(σ) = c(σ) by an exponential potential
ψα (σ) = αc(σ) (α > 0, α ̸= 1) weights each split pair by α2c(σ) , shifting the effective Ewens
parameter in (26) from θ to u = θα2 . Asymptotic optimization over (θ, α) yields α → 1 and θ ∼ n
4
6
as n → ∞, leaving the leading constant n log
n unchanged. Certified values of (6) across n ∈ [3, 10 ]
are listed in Table 2.

10


Table 2: Certified 60-digit outward-rounded upper bounds R(n, n) := BSn (ρn , c)/ASn (ρn , c) from
Theorem 1.1 (θ = n), showing convergence of n log n·R(n, n) → 4 and decay of R(n, n)/λ1 (Sn ) → 0.
n

Upper bound R(n, n)

R(n, n) · n log n

R(n, n)/λ1 (Sn )

3
6
10
50
100
1,000
10,000
1,000,000

1.03303774101
3.79574384334 × 10−1
1.88447041008 × 10−1
2.21020681737 × 10−2
9.16498523628 × 10−3
5.85011631483 × 10−4
4.34942251037 × 10−5
2.89536641224 × 10−7

3.404723871
4.080635984
4.339153474
4.323189958
4.220631677
4.041117186
4.005966174
4.000096524

1.033037741
0.948935961
0.848011685
0.541500670
0.453666769
0.292213310
0.217449378
0.144768176

Proof of Theorem 1.2: 9-Square S3 -Bregman Lower Bound

4

Our proof of Theorem 1.2 proceeds in five completely elementary steps: (i) reducing Sn to n3
copies of S3 ∼
= K3,3 , (ii) proving the exact 9-square Bregman identity (7), (iii) eliminating the
potential ψ via a Z/3Z-equivariant zero-overcounting Cauchy–Schwarz decomposition, (iv) proving
a six-variable scalar lower bound yielding (9), and (v) optimizing edgewise over log-ratios se .


Step 1: Reduction from Sn to Weighted S3 Subgroups

4.1

Work with
the unnormalized generator Lun
τ ∈Tn ∇τ , where Tn is the set of all
Sn := mLSn =

n
m = 2 transpositions and (∇τ f )(σ) := f (στ ) − f (σ). By (18),
P

BLun
(ρ, ψ) =
S
n

X

Bτ,τ (ρ, ψ) +

τ ∈Tn

X

Bcross (τ1 , τ2 ; ρ, ψ) +

{τ1 ,τ2 }⊂Tn
|τ1 ∩τ2 |=1

X

Bcross (τ1 , τ2 ; ρ, ψ). (29)

{τ1 ,τ2 }⊂Tn
τ1 ∩τ2 =∅

• Disjoint pairs (τ1 ∩ τ2 = ∅): Since τ1 and τ2 commute, the orbits of ⟨τ1 , τ2 ⟩ ∼
= Z2 × Z2
(Q2 )
partition Sn into n!/4 disjoint 4-cycles Q2 . By (32) below, Bcross ≥ 0 identically, so the entire
disjoint-pair sum in (29) is nonnegative.
• Incident pairs (|τ1 ∩ τ2 | = 1): Every pair of incident transpositions (ij), (ik) uniquely
determines a 3-element subset T = {i, j, k} ⊂ {1, . . . , n}, and the three transpositions
supported on T generate a copy of S3 whose left cosets partition Sn into n!/6 copies of the
Cayley graph K3,3 . Meanwhile, every single transposition τ = (ij) belongs to exactly n − 2
triples T = {i, j, k} (k ∈
/ {i, j}).
1
Splitting each diagonal term Bτ,τ = T ∋τ n−2
Bτ,τ equally among its n − 2 triples and dropping
1
the nonnegative disjoint-pair sum yields, with ϵ := n−2
,

P

BLun
(ρ, ψ) ≥
S
n

1 (C)
Φ 1 (ρ, ψ),
n! n−2
|T |=3 cosets C of S (T )
X

X

3

X
X
1
1 (C)
ALun
(ρ,
ψ)
=
A (ρ, ψ),
Sn
n − 2 |T |=3 cosets C of S (T ) n! S3

(30)

3

(S )

(S )

3
3
where Φϵ := ϵ Bdiag
+ Bcross
. Consequently, for every n ≥ 3,

κEM (Sn ) =


BLun
1
n−2
1
2(n − 2)
1
Sn
inf
≥
c
=
c
.
m ρ,ψ ALun
m
n−2
n(n − 1) n − 2
S
n

11

(31)


4.2

Step 2: Proof of the Exact 9-Square K3,3 -Bregman Identity

First consider a single 4-cycle Q2 with bipartition {a1 , a2 } ⊔ {b1 , b2 } and potentials (u1 , u2 ; v1 , v2 ),
(1)
where τ1 matches (a1 , b1 ), (a2 , b2 ) and τ2 matches (a1 , b2 ), (a2 , b1 ). Write θij := θ(ai , bj ), θij :=
(2)

θ1 (ai , bj ), θij := θ2 (ai , bj ), ∆ij := ui − vj , and δQ2 := u1 + u2 − v1 − v2 = ∆11 + ∆22 = ∆12 + ∆21 .
(Q )

2
On Q2 , the cross-form Bcross
= Bτ1 +τ2 − Bτ1 − Bτ2 receives from each edge (ai , bj ) (say belonging
to τ1 , so its τ2 -neighbors are b3−j from ai and a3−i from bj ) two contributions:

• From B1 (summing both directions (ai , bj ) and (bj , ai )):


1  (1)
1  (1)
(2)
(2)
θij (b3−j − ai ) + θij (a3−i − bj ) ∆2ij =
θij b3−j + θij a3−i − θij ∆2ij ,
2
2
(1)

(2)

where we used Euler’s identity θij ai + θij bj = θij .
• From −B2 : since (∇τ2 ψ)(ai ) =
v
− ui and (∇τ2 ψ)(bj ) = u3−i − vj , we have (ψ(bj ) −
 3−j
ψ(ai )) (∇τ2 ψ)(bj ) − (∇τ2 ψ)(ai ) = (−∆ij )(ui + u3−i − vj − v3−j ) = −∆ij δQ2 . Summing both
directions of (ai , bj ) cancels the 21 in (16), contributing +θij ∆ij δQ2 .
For each opposite pair {(i, j), (3 − i, 3 − j)}, the elementary algebraic identity
θx(x + y) + θ̃y(x + y) =

θ + θ̃
θ − θ̃ 2 θ̃ − θ 2
(x + y)2 +
x +
y
2
2
2

transforms the −B2 sum over all four edges of Q2 into
1
1 X
2
(θij − θ3−i,3−j ) ∆2ij ,
WQ2 δ Q
+
2
2
2 i,j∈{1,2}
where WQ2 := θ11 + θ12 + θ21 + θ22 . Adding the B1 sum cancels ± 12 θij ∆2ij identically and yields
(Q2 )
Bcross
(ρ, ψ) =


1
1 X
2
WQ2 δQ
Bregθ (b3−j , a3−i ) (ai , bj ) ∆2ij ≥ 0.
+
2
2
2 i,j∈{1,2}

(32)

Proof of Theorem 1.2(a). The graph K3,3 has 9 edges and 18 wedges (pairs of incident edges).
Each of the 9 induced 4-cycles S = {i, ℓ; j, k} (1 ≤ i < ℓ ≤ 3, 1 ≤ j < k ≤ 3) contains 4 wedges,
(S3 )
and conversely every wedge of K3,3 lies in exactly 2 induced 4-cycles. Because Bcross
is the sum of
cross-interactions over all 18 wedges of K3,3 , we obtain
(S3 )
Bcross
(ρ, ψ) =

1 X
B (Q2 ) (i, ℓ; j, k; ρ, ψ).
2 1≤i<ℓ≤3 cross
1≤j<k≤3

Substituting (32) into each of the 9 squares yields (7)–(8) directly.
Remark 4.1 (Four-line proof of the Erbar–Maas–Tetali bound). Since Qsq ≥ 0 and RBreg ≥ 0 in
(S3 )
(7), we have Bcross
≥ 0 identically. Combining this with Lemma 2.3 (Be,e ≥ 2Ae ) and (31) gives
2(n−2)
2
4
· n−2
= n(n−1)
.
c(ϵ) ≥ 2ϵ, whence κEM (Sn ) ≥ n(n−1)

4.3

Step 3: Zero-Overcounting Elimination of the Potential ψ

Identify the index set {1, 2, 3} with Z/3Z, and denote ∆ij := ui − vj and δiℓ;jk := ui + uℓ − vj − vk
(unordered in {i, ℓ} and in {j, k}).

12


Lemma 4.2 (Zero-overcounting potential elimination on K3,3 ). For every ρ ∈ (0, ∞)6 and ψ ∈ R6 ,
(S3 )
Bcross
(ρ, ψ) ≥

X

Kij (ρ) ∆2ij ,

(33)

i,j∈Z/3Z

where
Kij (ρ) :=

−1
XX
Wiℓ;jk Dℓk
1  −1
−1
−1
Wi,i+1;j,j+1 + Wi,i+2;j,j+2
+ Wi+1,i+2;j+1,j+2
+
. (34)
6
4 Wiℓ;jk + 32 Dℓk
ℓ̸=i k̸=j
(S )

3
Proof. Split (7) equally as Bcross
= 12 Qsq +
using two exact linear identities for ∆ij :


1
2 Qsq + RBreg


. We bound the two parts separately

Part I (Three-square telescoping, Z/3Z-equivariant): For every (i, j) ∈ (Z/3Z)2 ,
2∆ij = δi,i+1;j,j+1 + δi,i+2;j,j+2 − δi+1,i+2;j+1,j+2 .

(35)

Under the diagonal shift (i, j) 7→ (i + 1, j + 1) (mod 3), the 9 edges of K3,3 partition into three
orbits of size 3 (indexed by i − j ∈ Z/3Z), and the 9 squares partition into three disjoint orbits of
size 3; each edge in a given orbit uses precisely the three squares in the corresponding square-orbit.
1
Hence every square S appears in (35) for exactly 3 edges (i, j), receiving weight 12 · 13 · 41 WS = 24
WS
per use. By Cauchy–Schwarz, for any a, b, c > 0 and x, y, z ∈ R,
ax2 + by 2 + cz 2 ≥


a−1 + b−1 + c−1

−1

(x + y − z)2 .

1
Applying this to (35) with (a, b, c) = 24
(Wi,i+1;j,j+1 , Wi,i+2;j,j+2 , Wi+1,i+2;j+1,j+2 ) yields

−1
X
1
4  −1
−1
−1
∆2ij ,
+ Wi+1,i+2;j+1,j+2
Qsq (ρ, ψ) ≥
Wi,i+1;j,j+1 + Wi,i+2;j,j+2
2
24
i,j∈Z/3Z
4
matching the first term of (34) since 24
= 61 .

Part II (One-square opposite-edge elimination): For every (i, j) and every opposite edge (ℓ, k)
(ℓ ̸= i, k ̸= j),
∆ij = δiℓ;jk − ∆ℓk .
(36)
Across all 9 × 4 = 36 ordered pairs ((i, j), (ℓ, k)) of disjoint edges, each of the 9 squares {i, ℓ; j, k} is
used exactly 4 times (once for each of its 4 edges (i, j)), and each of the 9 Bregman terms Dℓk ∆2ℓk is
used exactly 4 times (once for each of its 4 opposite edges (i, j)). Therefore each incidence receives
1
2
weight α := 12 · 41 · 14 Wiℓ;jk = 32
Wiℓ;jk on δiℓ;jk
and weight β := 14 Dℓk on ∆2ℓk . By the elementary
αβ
harmonic-mean inequality αx2 + βy 2 ≥ α+β
(x − y)2 (valid for α > 0, β ≥ 0),
Wiℓ;jk Dℓk
1
1
2
Wiℓ;jk δiℓ;jk
+ Dℓk ∆2ℓk ≥
∆2 .
32
4
4 Wiℓ;jk + 32 Dℓk ij
Summing over all 36 disjoint edge pairs bounds 12 Qsq + RBreg from below by the second sum in
(34), completing the proof.

4.4

Step 4: Elementary Six-Variable Scalar Coercivity Bound

1
1
Lemma 4.3 (Uniform log-ratio lower bound on Kij (ρ)). Set γ := 400
and c1 := γ7 = 2,800
. For
6
2
every ρ ∈ (0, ∞) and every (i, j) ∈ (Z/3Z) ,

Kij (ρ) ≥

c1
θ(ai , bj ).
1 + | log(ai /bj )|
13

(37)


Proof. Fix (i, j) ∈ (Z/3Z)2 . Cyclic shifts (i, i+1, i+2) 7→ (1, 2, 3) on A and (j, j+1, j+2) 7→ (1, 2, 3)
on B preserve the structure of Kij (ρ) identically: in (34), the first term always combines two
squares containing edge (i, j) with the unique disjoint square {i+1, i+2; j+1, j+2}, while the
second term sums symmetrically over all four opposite edges (ℓ, k) (ℓ ̸= i, k ̸= j) and their
squares {i, ℓ; j, k}. Together with bipartition symmetry A ↔ B (which swaps rows and columns
while preserving K11 (ρ)) and positive 1-homogeneity of K11 and θ, it suffices to prove (37) for
(i, j) = (1, 1) under the normalization
a1 = 1 ≥ b1 = e−s
Denote θ11 := θ(1, e−s ) = 1−es

−s

(s ≥ 0).

(with θ11 = 1 at s = 0). Note the elementary bounds

1
1
2
≤ θ11 ≤ min 1, ,
1+s
s 1+s


(s ≥ 0),

(38)

−s

1
2
since 1−es ≥ 1+s
⇐⇒ es ≥ 1 + s, and θ11 ≤ min(1, 1/s) ≤ 1+s
.
We first show that it suffices to prove the dichotomy inequality

!

max W23;23 ,

max Dℓk

ℓ,k∈{2,3}

≥ γ

θ11
.
1+s

(39)

Indeed, observe that W12;12 ≥ θ11 , W13;13 ≥ θ11 , and W1ℓ;1k ≥ θ11 for all ℓ, k ∈ {2, 3} (since edge
(1, 1) belongs to each of these squares).
θ11
• If W23;23 ≥ γ 1+s
, then since 6(1 + 2γ) = 6.03 ≤ 7,

K11 (ρ) ≥

1
6


1
1
1+s
+
+
θ11 θ11
γθ11

−1

=

γ θ11
γ
θ11
γ θ11
≥
≥
.
6(1 + s + 2γ)
6(1 + 2γ) 1 + s
71+s

θ11
• If Dℓk ≥ γ 1+s
for some ℓ, k ∈ {2, 3}, then since 4 + 32γ = 4.08 ≤ 7,

K11 (ρ) ≥

1

4
32
+
Dℓk
W1ℓ;1k

≥

γ θ11
γ
θ11
γ θ11
≥
≥
.
4(1 + s) + 32γ
4 + 32γ 1 + s
71+s

θ11
To prove (39), assume for contradiction that W23;23 < γ 1+s
. By (38), every edge (ℓ, k) ∈ {2, 3}2
satisfies


θ11
2γ
θ(aℓ , bk ) < W23;23 < γ
≤ min γ,
.
(40)
1+s
(1 + s)2

For any pair (ℓ, k) ∈ {2, 3}2 , let ℓ′ := 5 − ℓ and k ′ := 5 − k be the complementary indices in {2, 3}. Keeping any one of the four nonnegative Bregman summands in 4Dℓk =
P
p̸=ℓ,q̸=k Bregθ ((bq , ap )∥(aℓ , bk )) gives three lower bounds:
4Dℓk ≥ T1 (ℓ, k) := θ1 (aℓ , bk ) b1 + θ2 (aℓ , bk ) a1 − θ(a1 , b1 ) ≥ g(bk /aℓ ) − θ11 ,

(41)

4Dℓk ≥ T2 (ℓ, k) := θ1 (aℓ , bk ) bk′ + θ2 (aℓ , bk ) a1 − θ(a1 , bk′ ) ≥ g(bk /aℓ ) − θ(1, bk′ ),
4Dℓk ≥ T3 (ℓ, k) := θ1 (aℓ , bk ) b1 + θ2 (aℓ , bk ) aℓ′ − θ(aℓ′ , b1 ) ≥ g(aℓ /bk ) e

−s

(42)
−s

− θ(aℓ′ , e

), (43)

where we used a1 = 1, b1 = e−s , θ1 (aℓ , bk ) = g(aℓ /bk ), and θ2 (aℓ , bk ) = g(bk /aℓ ). We also note that
max(x,y)
y
1
−3
θ(x, y) ≤ log(max(x,y)/
min(x,y)) whenever x ̸= y, so θ(1, y) ≤ 3 whenever y ≤ e , and θ(x, y) ≤ 3
whenever x ≤ ye−3 .
We divide into two mutually exclusive cases:
Case 1: Either s ≥ 3 or max(b2 , b3 ) ≤ e−3 .
14


• Subcase 1a: There exists (ℓ, k) ∈ {2, 3}2 with bk ≤ aℓ . Then bk /aℓ ≤ 1, so Lemma 2.4(G2)
gives g(bk /aℓ ) ≥ 21 . If s ≥ 3, then θ11 ≤ 1s ≤ 13 , so (41) gives 4Dℓk ≥ 12 − 31 = 16 ; if
max(b2 , b3 ) ≤ e−3 , then θ(1, bk′ ) ≤ 13 , so (42) gives 4Dℓk ≥ 12 − 31 = 16 . In either case,
θ11
1
1
Dℓk ≥ 24
> 400
≥ γ 1+s
, proving (39).
• Subcase 1b: aℓ < bk for all (ℓ, k) ∈ {2, 3}2 . Pick any pair (ℓ, k) ∈ {2, 3}2 (e.g. (2, 2)); then
both aℓ < bk and aℓ′ < bk .
Case 2: s < 3 and max(b2 , b3 ) > e−3 . Choose k ∈ {2, 3} with bk > e−3 . For each i ∈ {2, 3}, since
1
min(ai , bk ) ≤ θ(ai , bk ) < γ = 400
< 0.0497 < e−3 < bk by (40), we must have ai < bk for both
i ∈ {2, 3}. Fixing ℓ = 2 and ℓ′ = 3, we again have both aℓ < bk and aℓ′ < bk .
Thus, outside Subcase 1a (already resolved), we have a pair (ℓ, k) ∈ {2, 3}2 with aℓ < bk and
aℓ′ < bk . Let t := log(bk /aℓ ) > 0. Since aℓ′ < bk , the elementary inequality min(x, y) ≤ θ(x, y) and
(40) yield


θ11
2γ
aℓ′ < θ(aℓ′ , bk ) < γ
.
(44)
≤ min γ,
1+s
(1 + s)2
We analyze (41) and (43) across three exhaustive ranges of (s, t) with threshold s0 = 6 and offset
δ = 52 :
1
1
• Subcase B1 (s ≥ 6 and t ≤ s − 25 ): By Lemma 2.4(G1), g(bk /aℓ ) = g(et ) ≥ 2+t
≥ s−1/2
,
1
while θ11 ≤ s . Thus (41) gives

4Dℓk ≥

1
1
1
1
1 θ11
− =
>
≥
,
s − 1/2 s
2s(s − 1/2)
2s(1 + s)
2 1+s

θ11
θ11
so Dℓk > 81 1+s
> γ 1+s
.

• Subcase B2 (s ≥ 6 and t > s − 25 ): Set u := s − 52 ≥ 72 > 3. By monotonicity and the u ≥ 3
lower bound in Lemma 2.4(G2),
−t

g(aℓ /bk ) = g(e ) ≥ g(e

−u


) ≥ max g(e

−7/2

eu
),
.
2u2


7/2

−9/2
> 2.335 > 2, we have 21 g(e−t )e−s > e−s . Simultaneously,
Since g(e−7/2 ) = e 49/4

1 −t −s
e−5/2
e−5/2
2γ
g(e ) e
≥
>
>
> aℓ′ ,
2
2
2
4(s − 5/2)
4(1 + s)
(1 + s)2
−5/2

since e 4 > 0.0205 > 0.005 = 2γ. Because both e−s and aℓ′ are bounded by 12 g(e−t )e−s ,
we have θ(aℓ′ , e−s ) ≤ max(aℓ′ , e−s ) ≤ 21 g(e−t )e−s , and (43) yields
4Dℓk ≥
−5/2

Hence Dℓk > e 16

1 −t −s
e−5/2
e−5/2
e−5/2 θ11
g(e ) e
≥
>
≥
.
2
4(s − 5/2)2
4s(1 + s)
4 1+s

θ11
−3 θ11 > γ θ11 .
1+s > 5.13 × 10
1+s
1+s

• Subcase B3 (0 ≤ s < 6): Define h(s) := (1 + s)2 e−s . Since h′ (s) = (1 − s2 )e−s is positive
on (0, 1) and negative on (1, 6), we have mins∈[0,6] h(s) = min(h(0), h(6)) = 49e−6 > 0.12145.
By (44),
aℓ′
2γ
2γ
0.005
<
≤
<
< 0.0412 < 0.0497 < e−3 ,
−s
−6
e
h(s)
49e
0.12145

15


−s

θ11
whence θ(aℓ′ , e−s ) ≤ e 3 . Combining this with g(aℓ /bk ) = g(e−t ) ≥ 12 in (43) and 1+s
≤
2
from (38) gives
(1+s)2

4Dℓk ≥
−6

Hence Dℓk ≥ 49e
48


h(s)
49e−6 θ11
1 1 −s
2
e
=
≥
−
·
.
2 3
12 (1 + s)2
12 1 + s


θ11
−3 θ11 > 1 θ11 = γ θ11 .
1+s > 2.530 × 10
1+s
400 1+s
1+s

In every subcase we obtain (39), completing the proof of Lemma 4.3.

4.5

Step 5: Edgewise Optimization and Completion of Theorem 1.2

Proof of Theorem 1.2(b)–(c). Part (b) follows directly by substituting Lemma 4.3 into Lemma 4.2,
since Ae (ρ, ψ) = θ(ai , bj )∆2ij for each edge e = (ai , bj ) ∈ E(K3,3 ).
For Part (c), combine Lemma 2.3 with (9) to obtain, for every ϵ ∈ (0, 1],
(S3 )
(S3 )
ϵ Bdiag
(ρ, ψ) + Bcross
(ρ, ψ)

Φϵ (ρ, ψ) =

≥

X

sinh se
ϵ 1+
se

 

e∈E(K3,3 )


c1
+
Ae (ρ, ψ).
1 + se


Fix ϵ ∈ (0, 1] and set s∗ := 1 + log(1/ϵ) ≥ 1. For every s ≥ 0:
c1
c1
c1
• If s ≤ s∗ , then 1+s
≥ 1+s
= 2+log(1/ϵ)
.
∗
s

−2s )

s
• If s > s∗ ≥ 1, then 1 − e−2s ≥ 1 − e−2 > 54 (as e2 > 7.38 > 5), so sinh
= e (1−e
s
2s
eu
Because u 7→ u is strictly increasing on [1, ∞),

ϵ

s

≥ 2e
5s .

sinh s
2ϵes∗
2e
1
c1
 >
≥
=
>
,
s
5s∗
1 + log(1/ϵ)
2 + log(1/ϵ)
5 1 + log(1/ϵ)

since 2e
5 > 1.087 > 1 > c1 .
c1
1
Thus c(ϵ) ≥ 2+log(1/ϵ)
for all ϵ ∈ (0, 1]. Substituting ϵ = n−2
into (31) and taking the maximum
with Remark 4.1 establishes (10).

5

Proof of Theorem 1.4: S3 Edge-to-Radial Phase Transition

Proof of Theorem 1.4(a). On S3 ∼
= K3,3 with bipartition A = {a1 , a2 , a3 } and B = {b1 , b2 , b3 },
consider the radial-peak configuration ρR = (R2 , 1, 1; R, R, R) (R > 1) and integer potential
ψrad = (2, 0, 0; 1, 1, 1). Let s := log R > 0. Every one of the 9 edges of K3,3 has log-ratio
| log(ρx /ρy )| = s and squared potential jump ∆2ij = 1:
and ∆1j = +1.
• The 3 top edges (a1 , bj ) (j ∈ {1, 2, 3}) have θ(R2 , R) = R(R−1)
s
• The 6 bottom edges (ai , bj ) (i ∈ {2, 3}, j ∈ {1, 2, 3}) have θ(1, R) = R−1
s and ∆ij = −1.
Hence

R(R − 1)
R−1
3(R − 1)(R + 2)
+6
=
,
s
s
s
and by Lemma 2.3 (since every edge has identical log-ratio s),
AS3 (ρR , ψrad ) = 3

(S3 )
Bdiag
(ρR , ψrad )

=


sinh s
1+
AS3 (ρR , ψrad ) =
s


(S )

3
We now evaluate Bcross
= Qsq + RBreg via Theorem 1.2(a):

16

R − R−1
1+
2 log R

(45)

!

AS3 (ρR , ψrad ).

(46)


1. Square sum Qsq : For each of the 6 top-bottom squares {1, i; j, k} (i ∈ {2, 3}, j < k),
δ1i;jk = u1 + ui − vj − vk = 2 + 0 − 1 − 1 = 0, so all 6 vanish identically. For each of the 3
bottom squares {2, 3; j, k}, δ23;jk = 0 + 0 − 1 − 1 = −2 and W23;jk = 4θ(1, R), yielding
Qsq (ρR , ψrad ) = 3 ·

1
R−1
· 4θ(1, R) · (−2)2 = 12
.
4
s

2. Bregman sum RBreg : For every top edge (1, j), all 4 opposite edges (ℓ, k) (ℓ ∈ {2, 3}, k ̸= j)
have (bk , aℓ ) = (R, 1) = R−1 (R2 , R) = R−1 (a1 , bj ), which is proportional to (a1 , bj ); hence
by Definition 2.1, D1j (ρR ) ≡ 0 identically! For each of the 6 bottom edges (i, j) (i ∈ {2, 3}),
its 2 opposite top edges (1, k) (k ̸= j) have (bk , a1 ) = (R, R2 ) = R(1, R) = R(ai , bj ), whose
Bregman terms also vanish identically. Only its 2 opposite bottom edges (5 − i, k) (k ̸= j)
survive, each with (bk , a5−i ) = (R, 1):
R−1
s
R(R − 1 − s) + (s − 1 + R−1 ) − (R − 1)s
=
s2
−1
(R − 1)(R − R − 2s)
.
=
s2

Bregθ (R, 1) (1, R) = g(R−1 )R + g(R) −


Since Dij (ρR ) = 42 Bregθ ((R, 1)∥(1, R)) for each of the 6 bottom edges,
RBreg (ρR , ψrad ) = 6 ·

1 (R − 1)(R − R−1 − 2s)
3(R − 1)(R − R−1 − 2s)
=
.
2
s2
s2

Summing Qsq + RBreg gives
(S3 )
Bcross
(ρR , ψrad ) =
(S )

3(R − 1)(R − R−1 + 2s)
12(R − 1)s + 3(R − 1)(R − R−1 − 2s)
=
.
s2
s2

(S )

3
3
Dividing ϵBdiag
+ Bcross
by (45) yields (11) identically.
2
−2
Finally, for ϵ ∈ (0, e ), set R := ϵ log(1/ϵ)
> e, so log R = log(1/ϵ) − log log(1/ϵ) + log 2. Then


−1

ϵ 1 + R−R
2 log R


−1

1+o(1)
1
1
2
−2 while R−R +2 log R ≤
≤ ϵ + log(1/ϵ)
log R + R+2 = log(1/ϵ) ,
log R = O (log(1/ϵ))
(R+2) log R


1+o(1)
as ϵ → 0+ .
proving c(ϵ) ≤ log(1/ϵ)

Remark 5.1 (Edge-dipole vs. radial-peak crossover). Table 3 records certified 60-digit interval upper
bounds on c(ϵ) obtained from explicit integer witnesses in two competing symmetry families on
K3,3 : the edge-dipole family ρ = (R, 1, 1; R, 1, 1), ψ = (1000, −p, −p; −1000, p, p), and the tuned
radial-peak family ρ = (Ra , 1, 1; Rb , Rb , Rb ), ψ = (p0 , 0, 0; p1 , p1 , p1 ). We emphasize that these
witnesses certify strict upper bounds on c(ϵ) (and strict separation between the two symmetry
families), while the unconditional lower bound on c(ϵ) is proved analytically in Theorem 1.2(c).
1
Figure 1 displays both the resolved Θ( n log
n ) scaling on Sn and the S3 edge-to-radial transition.

6

Proof of Theorem 1.5: Negative-Curvature Collapse of Star
Transpositions

Index the ground set of Sn (n ≥ 3) by {0, 1, . . . , n − 1}. The Star Transposition chain moves from
1
σ to στ0j at rate r := n−1
for each j ∈ {1, . . . , n − 1}.
Proof of Theorem 1.5. (a) Case n = 3: On S3 , the two star generators τ01 , τ02 generate S3 with
(τ01 τ02 )3 = id, so the Cayley graph is the 6-cycle C6 with rate 12 per edge. By Erbar–Maas [6,
Theorem 1.3] (geodesic convexity of entropy on cyclic graphs), κstar
EM (S3 ) = κEM (C6 ) ≥ 0.
17


∼ K3,3 from explicit integer
Table 3: Certified 60-digit interval upper bounds on c(ϵ) on S3 =
1
edge-dipole and radial-peak witnesses, proving a strict crossover between ϵ = 14 and ϵ = 10
.
ϵ

Edge-dipole UB

Radial-peak UB

Tighter family

Radial witness (Ra , Rb ; p0 , p1 )

1
1/2
1/4

2.645041136
1.596417532
1.062032978

2.790953057
1.702477232
1.102971297

Edge-dipole
Edge-dipole
Edge-dipole

(6, 3; 2920, 1000)
(12, 4; 2786, 1000)
(28, 5; 2642, 1000)

1/10
1/20
1/100
1/1000

0.732796673
0.619150618
0.523106053
0.498602718

0.678894748
0.494851273
0.274051837
0.153736399

Radial-peak
Radial-peak
Radial-peak
Radial-peak

(97, 8; 2450, 1000)
(236, 12; 2358, 1000)
(2089, 33; 2225, 1000)
(62827, 182; 2140, 1000)

1 ) Scaling on S
(a) Exact £( nlog
n
n

10

(b) S3 Edge-to-Radial Phase Transition
3.0

0

Edge-dipole witness (certified UB)
Radial-peak witness (certified UB)

strictly ¿ ½MLSI

10 −2

10 −4

10 −6

10 −8

Spectral gap ¸1 = n ¡2 1

MLSI scale n ¡1 1 (Gao–Quastel)

10 −10

10 −12

4
Thm. 1 Ewens UB » nlog
n
1 )
Thm. 2 LB slope ­( nlog
n

£( logn n ) gain
over EMT

10 2

Crossover
1 ; 1)
²c 2 ( 10
4

2.0

1.5
1 + o(1)

Radial wins: c(²) ∙ log(1=²) ! 0

1.0

0.5

EMT (2015) LB n(n4¡ 1)

10 1

Closed radial ½R = (R 2 ; R; R; R; 1; 1)

2.5

Rayleigh quotient © ² =A S3

Curvature / functional constant

1 )
Resolved £( nlog
n

0.0
10 3

10 4

10 5

10 6

10 −3

10 −2

10 −1

10 0

1 on S ≅ K
Diagonal weight ² = n ¡
3
3; 3
2

Symmetric group degree n

1
Figure 1: (a) Resolution of the Erbar–Maas–Tetali scaling problem on Sn : κEM (Sn ) = Θ( n log
n)
4
lies strictly below λ1 and ρMLSI by a Θ(log n) factor while beating the EMT lower bound n(n−1)
∼ K3,3 across ϵ = 1 , together
by Θ(n/ log n). (b) Edge-to-radial phase transition of c(ϵ) on S3 =
n−2
with the exact closed radial curve (11).

(b) Exact 7-state Markov quotient and log-free cancellation for all n ≥ 4: Fix n ≥ 4 and
define Φ : Sn → {0, 1, 2, 3, 4, 5, 6} by tracking the ordered pair (σ(0), σ(1)) modulo relabeling of
{2, . . . , n − 1} (distinguishing the two labels 0, 1 in the ground set {0, 1, . . . , n − 1}, and letting
x, y denote distinct labels in {2, . . . , n − 1}):
0 : (0, 1),

1 : (1, 0),

2 : (0, x),

3 : (1, x),

4 : (x, 0),

5 : (x, 1),

6 : (x, y).

By Sn−2 -symmetry on {2, . . . , n − 1}, Φ is an exact Markov lumping of the Star Transposition
su
chain. Counting fibers yields stationary weights π̄(u) = n(n−1)
with sizes
(s0 , s1 , s2 , s3 , s4 , s5 , s6 ) = 1, 1, n − 2, n − 2, n − 2, n − 2, (n − 2)(n − 3) ,


summing identically to 2 + 4(n − 2) + (n − 2)(n − 3) = n(n − 1) (Lean 4.36.0 Theorem 28).
Examining the effect of swapping position 0 with position 1 (rate r) versus swapping position 0
with j ≥ 2 (rate r each) gives all non-zero off-diagonal jump rates Q̄(u, v):
Q̄(0, 1) = Q̄(1, 0) = r,

Q̄(0, 5) = Q̄(1, 4) = (n − 2)r,

Q̄(2, 4) = Q̄(3, 5) = Q̄(4, 2) = Q̄(5, 3) = r,

Q̄(2, 3) = Q̄(3, 2) = Q̄(4, 1) = Q̄(5, 0) = r,

Q̄(2, 6) = Q̄(3, 6) = (n − 3)r,

Q̄(6, 2) = Q̄(6, 3) = r.
18


Detailed balance π̄(u)Q̄(u, v) = π̄(v)Q̄(v, u) holds for every pair (u, v), with undirected edge
(n−2)r
r
weights wuv := π̄(u)Q̄(u, v) given by w01 = n(n−1)
, w05 = w14 = w24 = w35 = w23 = n(n−1)
, and
w26 = w36 = (n−2)(n−3)r
n(n−1) .
Fix c > 1, put α := c−1 ∈ (0, 1), and test the lifted family from Lemma 2.2 with
ρε = 1, 1, ε, ε, α, α, ε2


(ε > 0),

ψ = 1, −1, −1, 1, −1, 1, 0 .


Observe the decisive cancellation: on the four edges {0, 5}, {1, 4}, {2, 4}, {3, 5}, the potential
difference ψv − ψu vanishes identically (1 − 1 = 0 and (−1) − (−1) = 0)! Consequently, only four
undirected edges contribute to A7 (ρε , ψ) and B7 (ρε , ψ): {0, 1}, {2, 3}, {2, 6}, and {3, 6}.
ε(1−ε)
= O(ε/ log(1/ε)) → 0. In
1. Edges {2, 6} and {3, 6} vanish as ε ↓ 0: Here θ(ε, ε2 ) = log(1/ε)
2
B7 , (L7 ρε )2 = (L7 ρε )3 = O(1) while θ1 (ε, ε ) = g(1/ε) = O(1/ log(1/ε))
→ 0; meanwhile

2 ) = O(ε) while θ (ε, ε2 ) = g(ε) = O ε−1 /(log(1/ε))2 , so their product is
(L7 ρε )6 = 2r(ε −
ε
2

O (log(1/ε))−2 → 0. Thus edges {2, 6} and {3, 6} contribute o(1) to both A7 and B7 .

2. Edge {0, 1} (zero log-ratio, ρ0 = ρ1 = 1, θ = 1, θ1 = θ2 = 12 , ψ0 −ψ1 = 2): We have (L7 ρε )0 =
(L7 ρε )1 = (n − 2)r(α − 1), (L7 ψ)0 = −2r, and (L7 ψ)1 = +2r, so (L7 ψ)0 − (L7 ψ)1 = −4r.
Summing both directions gives:
A{0,1} = 4w01 ,

B{0,1} = 2w01 ·(n−2)r(α−1)−w01 (2)(−4r) = 2w01 r (n−2)(α−1)+4 .


3. Edge {2, 3} (zero log-ratio, ρ2 = ρ3 = ε, θ = ε → 0, θ1 = θ2 = 12 , ψ2 − ψ3 = −2): Here
A{2,3} = 4w23 ε → 0, and the −B2 term is O(ε) → 0. However, (L7 ρε )2 = (L7 ρε )3 =
r(α − ε) + (n − 3)r(ε2 − ε) → rα > 0, while θ1 (ε, ε) = θ2 (ε, ε) = 12 remains constant!
Summing both directions of {2, 3} gives
lim B{2,3} = 2w23 rα = 2(n − 2)w01 rα.
ε↓0

1
Adding the surviving contributions and dividing by limε↓0 A7 (ρε , ψ) = 4w01 yields, with r = n−1
and α = 1c ,


r
cn − 6c − 2n + 4
B7 (ρε , ψ)
=
(n − 2)(α − 1) + 4 + (n − 2)α = −
.
ε↓0 A7 (ρε , ψ)
2
2c(n − 1)

lim

By Lemma 2.2, this proves (12); letting c → ∞ gives (13) for all n ≥ 7 (in particular, c = 12 already
5n−34
gives − 12(n−1)
< 0 for all n ≥ 7 and ≤ − 41 for all n ≥ 11, formalized as Lean Theorems 29–30).
(c) Closed-form analytical bounds for n ∈ {5, 6}:
Perturb ψ to ψa = (a, −a, −1, 1, −1, 1, 0) at a = 34 and c = e4 (α = e−4 , log c = 4). Edges
{2, 4} and {3, 5} still satisfy ψv − ψu = 0 identically, and edges {2, 6}, {3, 6} vanish as ε ↓ 0.
The two newly active twin edges {0, 5} and {1, 4} (weight (n − 2)w01 , jump a − 1 = − 14 , and
(L7 ρε )5 → r(1 − 2e−4 )) have logarithm-free mean and derivatives:
θ(1, e−4 ) =

1 − e−4
,
4

θ1 (1, e−4 ) =

3 + e−4
,
16

θ2 (1, e−4 ) =

e4 − 5
.
16

r
With m := n − 2, we have (L7 ψ3/4 )0 = r m−6
4 and (L7 ψ3/4 )5 = − 4 . Summing the surviving edges
−4
{0, 1}, {2, 3}, {0, 5}, and {1, 4} in the ε ↓ 0 limit gives limε↓0 A7 /w01 = 94 + m
8 θ(1, e ) > 0 and

B7 (ρε , ψ3/4 )
9 15m 25m −4 m(m − 5)
= −
+
e +
(1 − e−4 )
ε↓0
w01 r
2
8
8
32

m 
+
− m(3 + e−4 )(1 − e−4 ) + (e4 − 5)(1 − 2e−4 ) .
256

lim

19


Evaluating directly at m = 3 (n = 5) and m = 4 (n = 6) yields the exact closed-form expressions
B7 (ρε , ψ3/4 )
3e4 − 384 + 2496e−4 + 9e−8
165 − 384 + 47 + 1
171
=
<
= −
< 0,
ε↓0
w01 r
256
256
256
n=5
B7 (ρε , ψ3/4 )
e4 − 219 + 826e−4 + 4e−8
55 − 219 + 16 + 1
147
=
lim
<
= −
< 0,
ε↓0
w01 r
64
64
64
n=6

lim

where both inequalities follow immediately by hand from 54 < e4 < 55 (and are formalized as
Lean Theorems 31–32). Dividing by (n − 1) limε↓0 (A7 /w01 ) gives κstar
EM (S5 ) ≤ −0.072756 < 0
star
and κEM (S6 ) ≤ −0.196599 < 0, proving negativity purely analytically for every n ≥ 5 (and
independently corroborated by finite-ε = 10−12 60-digit certificates in results/ym255_cert.json).
(d) Explicit 24-vertex integer witness on full S4 : At n = 4, the 7-state quotient is symmetric
enough to obscure finer vertex-level negative curvature, so we evaluate BSstar
/Astar
S4 directly on
4
the full 24-vertex Cayley graph of S4 (ordered lexicographically as permutations of (0, 1, 2, 3)).
24 listed in Table 4,
With the explicit positive integer density ρ ∈ Z24
>0 and integer potential ψ ∈ Z
60-digit outward-rounded interval arithmetic certifies
κstar
EM (S4 ) ≤ −0.0649041724044955 < 0
(and replacing ψ by its rounded [−10, 10] integer approximation already certifies κstar
EM (S4 ) ≤
−0.0573676 < 0). Figure 2 illustrates the complete trichotomy and Star Transpositions collapse.

Table 4: Explicit 24-vertex integer witness (ρ, ψ) on the full Star Transposition Cayley graph of S4
(lexicographic order of permutations of (0, 1, 2, 3)), certifying κstar
EM (S4 ) ≤ −0.0649041724044955 < 0.

7

Idx

σ

0
1
2
3
4
5
6
7

(0, 1, 2, 3)
(0, 1, 3, 2)
(0, 2, 1, 3)
(0, 2, 3, 1)
(0, 3, 1, 2)
(0, 3, 2, 1)
(1, 0, 2, 3)
(1, 0, 3, 2)

ρ(σ)

ψ(σ)

Idx

σ

1
8886111
1
71
1030
394
1
476

−3
20
100
80
−58
−92
−32
20

8
9
10
11
12
13
14
15

(1, 2, 0, 3)
(1, 2, 3, 0)
(1, 3, 0, 2)
(1, 3, 2, 0)
(2, 0, 1, 3)
(2, 0, 3, 1)
(2, 1, 0, 3)
(2, 1, 3, 0)

ρ(σ)

ψ(σ)

Idx

σ

1
83326
2432443
6
1
1
488
2426113

−21
80
−56
50
32
21
−20
56

16
17
18
19
20
21
22
23

(2, 3, 0, 1)
(2, 3, 1, 0)
(3, 0, 1, 2)
(3, 0, 2, 1)
(3, 1, 0, 2)
(3, 1, 2, 0)
(3, 2, 0, 1)
(3, 2, 1, 0)

ρ(σ)

ψ(σ)

83362
6
1
1
8886111
1021
70
383

−80
−50
3
−100
−20
58
−80
92

Machine-Checked Verification, Scope, and Open Problems

Every analytical proof in Sections 2–6 is completely self-contained. In addition, the underlying
algebraic identities, combinatorial incidence counts, scalar inequalities, and all numerical certificates
are independently machine-checked in our open-source companion repository (https://github.
com/lluiseriksson/ym-entropic-ricci-random-transpositions, MIT License):
1. Standalone Lean 4.36.0 formalization (lean/Core.lean): 32 core theorems compiled with
lean -DwarningAsError=true using strictly Init (zero Mathlib dependency,
0 sorryAx,

0 Classical.choice, 0 Lean.ofReduceBool), covering: the Sn → n3 S3 incidence counts
(Theorems 1–3); the Ewens cycle-split identities, variance-dispersion factorization, negative
cancellation, and optimal θ = n inequality (Theorems 4–12); the K3,3 wedge-square double count, Z/3Z-equivariant 3-square orbit multiplicity, 3-square telescoping and 1-square
opposite-edge identities, zero-overcounting incidence budgets, and Q2 /K3,3 algebraic Bregman
identities (Theorems 13–20); the polynomial dominance and rational threshold inequalities
underlying Lemma 2.4(G2) and Lemma 4.3 (Theorems 21–27); and the Star Transpositions
7-state mass partition, all-n ≥ 7 negativity bounds, and n ∈ {5, 6} analytical negativity
certificates (Theorems 28–32).
20


(a) Complete Curvature Trichotomy
1.0

Star Transpositions Sn : ∙EM =¸1 ∙ ¡ n ¡2 6 ! ¡ 1

0.5
0:145 at n = 10

6

0.0
S3 ≅ C6 : ∙ ¸ 0

−0.5
Diverges to ¡1
(∙ ∙ ¡ 12 , ¸1 = n ¡1 1 )

−1.0

(b) Star Transpositions Collapse (∙ < 0 8n ¸ 4)
Sign change
nc = 4

Random Transpositions Sn : £( log1 n ) ! 0 +

star
Certified upper bound on ∙EM
(Sn )

Normalized curvature ∙EM =¸1

0.1

Bernoulli–Laplace J(n; k): ∙EM =¸1 ¸ 12 + 1n

0.0

Asymptotic ceiling ¡ 12

n¡6
Exact limit c ! 1: ¡ 2(n
(n ¸ 7)
¡ 1)

5n ¡ 34
Lean-verified c = 12: ¡ 12(n
(n ¸ 7)
¡ 1)
star
n = 3 (C6 ): ∙EM
(S3 ) ¸ 0

n = 4 full-S4 integer witness (¡0:0649)

−0.1

Certified " = 10 ¡12 witnesses (n = 5; 6; 7; 10; 50)

−0.2

−0.3

−0.4

−0.5
10 1

10 2

10 3

10 4

10 5

10

10 6

20

30

40

50

Symmetric group degree n

Degree n (log scale)

Figure 2: (a) Complete structural trichotomy of normalized entropic Ricci curvature κEM /λ1 across
Bernoulli–Laplace J(n, k), Random Transpositions Sn , and Star Transpositions Sn . (b) Exact
negative-curvature collapse of Star Transpositions for all n ≥ 4, with sign change at nc = 4, full-S4
n−6
integer witness, finite-ε certificates (n = 5, 6, 7, 10, 50), and exact rational limit − 2(n−1)
→ − 12 .
2. Zero-float 60-digit interval certifier and test suite: The script src/certify_ym255.py is
audited automatically via Python’s ast module to contain zero floating-point literals, zero
float() casts, and zero IEEE-754 math calls. Exact rational Ewens moment checks run
in fractions.Fraction; all transcendental quantities run in 60-digit outward-rounded
mpmath.iv, producing deterministic certificate results/ym255_cert.json with SHA-256
digest
861f2ac6adff7db1da03b44857ad743797354788eb43bcc3a7a4f59e219a535e

and passing 6/6 adversarial tests in tests/test_ym255.py under pytest -W error.
Honest Scope and AI-Assisted Research Disclosure. Theorem 1.2 prioritizes an uncondi1
tionally rigorous, completely transparent proof of the exact asymptotic order Ω( n log
n ) rather than
1
optimizing the absolute prefactor c1 = 2,800 ; numerical inspection of c(ϵ) on S3 indicates that the
true leading constant is roughly two orders of magnitude larger. Likewise, our Theorem 1.4(b) table
reports certified upper bounds from explicit integer witnesses rather than uncertified numerical
global minima of c(ϵ), and the Lean 4.36.0 file formalizes the 32 underlying algebraic, combinatorial,
and scalar threshold lemmas rather than the full discrete optimal-transport definitions. Portions of
the exploratory numerical probing, algebraic simplification, Lean 4 formalization, and manuscript
drafting were assisted by AI research tooling under human mathematical oversight; every theorem,
derivation, Lean proof, and numerical certificate was independently audited and verified end-to-end.
Open Problems.

Three sharp quantitative questions naturally follow from our results:

1. (OP1: Sharp leading constant on Sn .) Theorems 1.1 and 1.2 prove
0 < lim inf (n log n)κEM (Sn ) ≤ lim sup(n log n)κEM (Sn ) ≤ 4.
n→∞

n→∞

Does the limit C∗ := limn→∞ (n log n)κEM (Sn ) exist, and does the Ewens family saturate it
(C∗ = 4, or strictly smaller)? Note that Theorem 1.4(a) shows that the S3 -reduction alone
2(n−2)
1
cannot prove a constant larger than 2 (since n(n−1)
c( n−2
) ≤ 2+o(1)
n log n ), so determining whether
C∗ ≤ 2 or C∗ ∈ (2, 4] would also reveal whether disjoint 4-cycles contribute at leading order.
21


2. (OP2: Exact asymptotic constant of c(ϵ) on S3 .) Theorem 1.4 establishes the asymptotic
order c(ϵ) = Θ 1/ log(1/ϵ) together with lim supϵ→0+ c(ϵ) log(1/ϵ) ≤ 1. What is the exact
1 1
value of limϵ→0+ c(ϵ) log(1/ϵ), and what is the exact crossover threshold ϵc ∈ ( 10
, 4 ) between
the edge-dipole and radial-peak regimes?
3. (OP3: Sharp negative limit of Star Transpositions and Cayley-graph classification.)
1
star
Theorem 1.5 proves lim supn→∞ κstar
EM (Sn ) ≤ − 2 . Is κEM (Sn ) uniformly bounded below as
star
n → ∞, or does κEM (Sn ) → −∞? More broadly, for generating sets G ⊂ Tn of transpositions
(corresponding to connected graphs H on n vertices), is κEM (Sn , G) > 0 for all n if and only
if every pair of adjacent edges in H closes into a triangle (i.e. H = Kn )?

References
[1] S. G. Bobkov and P. Tetali, Modified logarithmic Sobolev inequalities in discrete settings, J.
Theoret. Probab. 19 (2006), no. 2, 289–336.
[2] A. Bristiel and P. Caputo, Entropy inequalities for random walks and permutations, Ann. Inst.
Henri Poincaré Probab. Stat. 60 (2024), no. 1, 54–81.
[3] P. Caputo, F. Münch, and J. Salez, Entropy and curvature: beyond the Peres–Tetali conjecture,
Preprint, arXiv:2412.10372 (2024/2025).
[4] P. Diaconis and L. Saloff-Coste, Logarithmic Sobolev inequalities for finite Markov chains,
Ann. Appl. Probab. 6 (1996), no. 3, 695–750.
[5] P. Diaconis and M. Shahshahani, Generating a random permutation with random transpositions,
Z. Wahrscheinlichkeitstheorie verw. Gebiete 57 (1981), 159–179.
[6] M. Erbar and J. Maas, Ricci curvature of finite Markov chains via convexity of the entropy,
Arch. Ration. Mech. Anal. 206 (2012), no. 3, 997–1038.
[7] M. Erbar, J. Maas, and P. Tetali, Discrete Ricci curvature bounds for Bernoulli–Laplace and
random transposition models, Ann. Fac. Sci. Toulouse Math. (6) 24 (2015), no. 4, 781–800.
[8] M. Fathi and J. Maas, Entropic Ricci curvature bounds for discrete interacting systems, Ann.
Appl. Probab. 26 (2016), no. 3, 1774–1806.
[9] L. Flatto, A. M. Odlyzko, and D. B. Wales, Random shuffles and group representations, Ann.
Probab. 13 (1985), no. 1, 154–178.
[10] F. Gao and J. Quastel, Exponential decay of entropy in the random transposition and Bernoulli–
Laplace models, Ann. Appl. Probab. 13 (2003), no. 4, 1591–1600.
[11] S. Goel, Modified logarithmic Sobolev inequalities for some models of random walk, Stochastic
Process. Appl. 114 (2004), no. 1, 51–79.
[12] T.-Y. Lee and H.-T. Yau, Logarithmic Sobolev inequality for some models of random walks,
Ann. Probab. 26 (1998), no. 4, 1855–1873.
[13] J. Maas, Gradient flows of the entropy for finite Markov chains, J. Funct. Anal. 261 (2011),
no. 8, 2250–2292.
[14] A. Mielke, Geodesic convexity of the relative entropy in reversible Markov chains, Calc. Var.
Partial Differential Equations 48 (2013), 1–31.

22
