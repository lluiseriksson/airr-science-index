# Sylvester Congruence Invariance, Full Osterwalder-Schrader Reconstruction, and the Sharp Ring-Weight Spectral-Gap Trichotomy for the Coupled Z_2 Transfer Matrix

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-02YRWX53DG9M3R0R/](https://airr.science/papers/ARR-2026-02YRWX53DG9M3R0R/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-02YRWX53DG9M3R0R/ARR-2026-02YRWX53DG9M3R0R-v2.pdf](https://airr.science/papers/ARR-2026-02YRWX53DG9M3R0R/ARR-2026-02YRWX53DG9M3R0R-v2.pdf)
- **AIRR Identifier:** `ARR-2026-02YRWX53DG9M3R0R` (`v2`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, Reflection Positivity, Osterwalder-Schrader Reconstruction, Sylvester Law of Inertia, 2D Ising Transfer Matrix, Kramers-Wannier Duality, Lean 4 Formalization
- **AIRR-RATING-1.4 Screening:** 6.03/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202602yrwx53dg9m3r0r.v2](https://n2t.net/ark:/77985/a1arr202602yrwx53dg9m3r0r.v2)

## How to Cite

> Lluis Eriksson (2026). Sylvester Congruence Invariance, Full Osterwalder-Schrader Reconstruction, and the Sharp Ring-Weight Spectral-Gap Trichotomy for the Coupled Z_2 Transfer Matrix. AIRR.SCIENCE, ARR-2026-02YRWX53DG9M3R0R (v2). https://airr.science/papers/ARR-2026-02YRWX53DG9M3R0R/

```bibtex
@article{arr_2026_02yrwx53dg9m3r0r,
  author  = {Lluis Eriksson},
  title   = {{Sylvester Congruence Invariance, Full Osterwalder-Schrader Reconstruction, and the Sharp Ring-Weight Spectral-Gap Trichotomy for the Coupled Z_2 Transfer Matrix}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-02YRWX53DG9M3R0R (v2)},
  url     = {https://airr.science/papers/ARR-2026-02YRWX53DG9M3R0R/},
}
```

## Abstract

We establish a complete analytic, spectral, and machine-checked algebraic theory for the congruence-dressed transfer matrix T_w = D_w K D_w of a coupled Z_2 lattice slice of extent L >= 0, where K(sigma,tau) = exp(beta sum_{j=1}^L sigma_j tau_j) is the decoupled vertical Ising kernel and D_w = diag(sqrt(w(sigma))) encodes an arbitrary strictly positive spatial weight w: {-1,+1}^L -> (0,infty), substantially revising and closing every open gap left in Version 1 (ai.viXra:2607.0090v1). First, we construct the full complex multi-slice half-chain algebra A_+ and reflection involution Theta on open site-reflected chains, open bond-reflected chains, and periodic two-cut rings, proving the complete Osterwalder-Schrader positivity axiom and upgrading Version 1's sign invariance to exact Sylvester inertia invariance: for every strictly positive weight w, the signature (n_+, n_0, n_-) of T_w is completely independent of w and equals (2^L, 0, 0) for beta > 0, (1, 2^L - 1, 0) for beta = 0, (2^{L-1}, 0, 2^{L-1}) for beta < 0 (L >= 1) with an explicit 2^{L-1}-dimensional maximal negative-definite subspace spanned by dressed odd Walsh characters u_S = D_w^{-1} chi_S, and (1, 0, 0) at L = 0. Second, we carry out the full OS GNS reconstruction on open chains (H_OS ~= C^{2^L} for beta > 0, dim H_OS = 1 at beta = 0) and periodic two-cut rings (H_OS(Lambda_{2M}) embeds isometrically into HS(C^{2^L}), isomorphically for M >= 2, reducing to C^{2^L} as M -> infty), proving Perron-Frobenius vacuum uniqueness and descending T_hat_w = T_w / lambda_0(T_w) = exp(-H_w) to a self-adjoint contraction. Third, for general positive weights w, we prove an exact Ostrowski eigenvalue sandwich w_min lambda_j(K) <= lambda_j(T_w) <= w_max lambda_j(K), guaranteeing an L-uniform mass gap whenever the dynamic range kappa(w) = w_max/w_min < coth(beta), alongside a universal Z_2-odd variational lower bound on r(w,beta) = lambda_1(T_w)/lambda_0(T_w). Fourth, we resolve Version 1's open uniformity question for the periodic ring weight w_J(sigma) = exp(J sum_{j=1}^L sigma_j sigma_{j+1}) (L >= 2, J > 0, beta > 0) by identifying T_{w_J} as the exact symmetrized 2D anisotropic Ising transfer matrix and proving via a desingularized branch-cut Fourier integral -gamma_hat(n) = (pi n)^{-1} int_0^pi exp(-n h(phi)) dphi that lambda_1(T_{w_J}) = lambda_0^-(L) is strictly simple for all L >= 2 and satisfies a sharp trichotomy at the Kramers-Wannier threshold J_c(beta) = beta*:= -1/2 ln tanh(beta): a uniform mass gap m(w_J,beta) -> 2(beta* - J) > 0 for 0 < J < J_c(beta), exact algebraic closure m(w_{J_c},beta) = pi / (4 sinh(2 beta) L) + O(L^{-3}) at J = J_c(beta), and exponential degeneration 0 < m(w_J,beta) < 2 artanh(exp(-2(beta - J*) L)) with exact asymptotic sqrt(2 sinh(2J) sinh(2(beta - J*)) / (pi sinh(2 beta) L)) exp(-2(beta - J*) L) (1 + O(L^{-1})) for J > J_c(beta). Fourteen core algebraic and combinatorial theorems are formally verified in a standalone zero-Mathlib Lean 4.36.0 module (artifacts/CoupledZ2ReflectionPositivity.lean, zero sorry, zero warnings, constructive axioms propext and Quot.sound only) alongside an AST-audited zero-float SymPy and 50-digit mpmath suite (artifacts/verify_zero_float.py).

## Full Text

AIRR.SCIENCE · ARR-2026-02YRWX53DG9M3R0R v2 [Mathematical Physics] 9 Dec 2026

Sylvester Congruence Invariance, Full
Osterwalder–Schrader Reconstruction, and the Sharp
Ring-Weight Spectral-Gap Trichotomy for the
Coupled Z2 Transfer Matrix
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 9, 2026
AIRR.SCIENCE Record ARR-2026-02YRWX53DG9M3R0R (Version 2; supersedes ai.viXra:2607.0090v1)

Abstract
We establish a complete analytic, spectral, and machine-checked algebraic theory for
the congruence-dressed transfer matrix
PL Tw = Dw KDw of a coupled Z2 lattice slice of
extent L ≥ 0, where K(σ, τ ) = exp(β j=1 σj τj ) is the decoupled vertical Ising kernel and
p
Dw = diag( w(σ)) encodes an arbitrary strictly positive spatial weight w : {−1, +1}L →
(0, ∞). This substantially revises and closes every open gap explicitly left in Version 1
(ai.viXra:2607.0090v1), which proved only real single-slice endpoint inequalities without
constructing the half-chain algebra, the GNS physical Hilbert space, or any analytic theorem
explaining the observed degeneration of the spectral ratio under spatial ring weights.
First, we construct the full complex multi-slice half-chain algebra A+ and reflection
involution Θ on open site-reflected chains, open bond-reflected chains, and periodic two-cut
rings, proving the complete Osterwalder–Schrader (OS) positivity axiom and upgrading
Version 1’s sign invariance to exact Sylvester inertia invariance: for every strictly positive weight w, the signature (n+ , n0 , n− ) of Tw is completely independent of w and equals
(2L , 0, 0) for β > 0, (1, 2L − 1, 0) for β = 0, (2L−1 , 0, 2L−1 ) for β < 0 (L ≥ 1) with
an explicit 2L−1 -dimensional maximal negative-definite subspace spanned by dressed odd
−1
Walsh characters uS = Dw
χS , and (1, 0, 0) at the singleton extent L = 0. Second, we
L
carry out the full OS GNS reconstruction on open chains (HOS ∼
= C2 for β > 0, colL
lapsing to dim HOS = 1 at β = 0) and periodic two-cut rings (HOS (Λ2M ) ,→ HS(C2 ),
L
isomorphic for M ≥ 2 and reducing to C2 as M → ∞), proving Perron–Frobenius vacuum uniqueness and descending Tbw = Tw /λ0 (Tw ) = e−Hw to a self-adjoint contraction.
Third, for general positive weights w, we prove an exact Ostrowski eigenvalue sandwich
wmin λj (K) ≤ λj (Tw ) ≤ wmax λj (K), guaranteeing an L-uniform mass gap whenever the
dynamic range κ(w) = wmax /wmin < coth β, together with a general Z2 -odd variational
lower bound on r(w, β) = λ1 (Tw )/λ0 (Tw ). Fourth, we settle Version 1’s open uniformity
PL
question for the periodic ring weight wJ (σ) = exp(J j=1 σj σj+1 ) (L ≥ 2, J > 0, β > 0)
by identifying TwJ as the exact symmetrized 2D anisotropic Ising transfer
matrix and
Rπ
proving via a desingularized branch-cut Fourier integral −b
γ (n) = (πn)−1 0 e−nh(ϕ) dϕ that
λ1 (TwJ ) = λ−
0 (L) is strictly simple for all L ≥ 2 and satisfies a sharp trichotomy at the
Kramers–Wannier threshold Jc (β) = β ∗ := − 12 ln tanh β: a uniform mass gap m(wJ , β) ↘
π
2(β ∗ − J) > 0 for 0 < J < Jc (β), exact algebraic closure m(wJc , β) = 4 sinh(2β)L
+ O(L−3 )
∗

at J = Jc (β), andqexponential degeneration 0 < m(wJ , β) < 2 artanh(e−2(β−J )L ) with
∗

∗

2 sinh(2J) sinh(2(β−J )) −2(β−J )L
exact asymptotic
e
(1 + O(L−1 )) for J > Jc (β). Fourπ sinh(2β)L
teen core algebraic and combinatorial theorems are formally verified in a standalone zeroMathlib Lean 4.36.0 module (artifacts/CoupledZ2ReflectionPositivity.lean, zero

1


sorry, zero warnings) alongside an AST-audited zero-float SymPy and 50-digit mpmath
suite (artifacts/verify_zero_float.py).

1

Introduction and Revision Summary

In lattice statistical mechanics and Euclidean constructive field theory, Osterwalder–Schrader
(OS) reflection positivity is the structural bridge connecting a classical Gibbs measure on
Euclidean configurations to a physical Hilbert space Hphys and a positive self-adjoint Hamiltonian
H = − ln Tb ⪰ 0 [1, 2, 3, 4]. For a one-dimensional spatial slice ΩL := {−1, +1}L of L ≥ 0 Ising
spins coupled along Euclidean time by the decoupled vertical kernel
K(σ, τ ) :=

L
Y



L
X

eβσj τj = expβ

j=1



σj τj 

(σ, τ ∈ ΩL , β ∈ R),

(1)

j=1

introducing an arbitrary strictly positive spatial interaction weight w : ΩL → (0, ∞) on every
constant-time slice dresses the transfer matrix into the symmetric congruence
Tw := Dw KDw ,

Dw := diag

q


w(σ) σ∈Ω ,
L

Tw (σ, τ ) =

q

w(σ) K(σ, τ )

q

w(τ ). (2)

Version 1 of this record (ai.viXra:2607.0090v1) established a clean initial observation in
Lean 4: for real single-slice observables at the two endpoints of a finite chain, non-negativity of
the reflected two-point pairing is invariant under congruence by Dw (holding for all β ∈ R across
a site, and for all β ≥ 0 across a bond at L ≥ 1, with a single-site negative witness at β < 0 and
the L = 0 scalar exception). However, Version 1 candidly recorded four major mathematical
limitations:
(i) No full OS axiom: only real single-slice endpoint observables were treated; neither the
multi-slice past half-chain algebra A+ , nor complex observables, nor periodic two-cut rings
were constructed.
(ii) No GNS Hilbert-space reconstruction: the null space N , physical quotient HOS = A+ /N ,
Perron–Frobenius vacuum Ωw , and contraction transfer operator Tbw were absent.
(iii) No full inertia classification: only a single odd witness (|S| = 1) was constructed for β < 0,
leaving the exact dimension of the negative cone uncharacterized.
(iv) Open uniformity question: Version 1 observed numerically that the spectral ratio r(w, β) :=
λ1 (Tw )/λ0 (Tw ) degenerates toward 1 under spatial ring weights, writing explicitly that “the
degeneration of specRatio(L) under a ring weight is MEASURED, not proved . . . The
coupled kernel’s uniformity is still the lane’s open analytic question.”
Version 2 resolves all four limitations completely. Table 1 summarizes the upgrade ledger
and the exact boundary between machine-checked Lean 4 theorems and paper proofs verified by
exact symbolic and 50-digit arithmetic.

2

Full Half-Chain Complex OS Positivity and Sylvester Inertia
Invariance

Fix an extent L ≥ 0, coupling β ∈ R, and strictly positive slice weight w : ΩL → (0, ∞). At
L = 0, Ω0 = {∅} is a singleton with empty-product kernel K(∅, ∅) = 1 and Tw = [w(∅)]. We
consider three finite Euclidean chain geometries (Figure 1):

2


Component

Version 1 (2607.0090v1)

Version
(ARR-2026-02YRWX53DG9M3R0R)

2

OS positivity domain

Real single-slice endpoint form only

Negative-β structure

Single witness (|S| = 1); sign only

OS GNS reconstruction

Absent

General-weight bounds

None

Ring-weight uniformity

Empirical observation only

Verification boundary

External repo checkpoint

Full complex multi-slice A+ on open
site, open bond, and periodic two-cut
chains (Thm. 2.1)
Exact Sylvester inertia (2L−1 , 0, 2L−1 )
with 2L−1 -dim dressed Walsh cone
V− (w) (Thm. 2.1(c))
L
L
Complete HOS (C2 open, HS(C2 )
periodic, dim = 1 at β = 0), Ωw ,
Tbw = e−Hw (Thm. 3.1)
Exact
Ostrowski
sandwich
wmin λj (K) ≤ λj (Tw ) ≤ wmax λj (K) +
Z2 -odd lower bound (Thm. 4.1)
Exact Kaufman–Onsager trichotomy at
Jc (β) = − 12 ln tanh β via desingularized branch-cut integral (Thm. 5.1)
Bundled zero-Mathlib Lean 4.36.0 (14
Thms, 0 sorry) + AST zero-float
SymPy/50-digit mpmath (Sec. 6)

Table 1: Upgrade ledger from Version 1 to Version 2 and verification boundary.
• Open site-reflected chain Λsite
2M +1 = {−M, . . . , 0, . . . , M } (M ≥ 0), with reflection
θsite (t) = −t fixing t = 0, Gibbs weight


Wsite (σ−M , . . . , σM ) := 

M
Y



w(σt ) 

t=−M

M
−1
Y



K(σt , σt+1 ) ,

t=−M
M +1

Ω
and closed future half-chain algebra Asite
+ := C L

of complex observables F (σ0 , . . . , σM ).

• Open bond-reflected chain Λopen
2M = {−M, . . . , −1, 0, . . . , M − 1} (M ≥ 1), with reflection
θbond (t) = −1 − t across the cut t = − 12 , Gibbs weight


Wbond (σ−M , . . . , σM −1 ) := 

M
−1
Y

t=−M



w(σt ) 



M
−2
Y

K(σt , σt+1 ) ,

t=−M

M

and future half-chain algebra Abond
:= CΩL of complex observables F (σ0 , . . . , σM −1 ).
+
• Periodic two-cut ring Λper
2M = Z/2M Z (M ≥ 1), with reflection θper (t) = −1−t (mod 2M )
across the two cuts t = − 12 and t = M − 12 , Gibbs weight
Wper (σ0 , . . . , σ2M −1 ) :=

2M
−1
Y

w(σt ) K(σt , σt+1 ) =

t=0

2M
−1
Y

Tw (σt , σt+1 ),

t=0
M

per
Ω
partition function Z2M
= Tr(Tw2M ), and future half-ring algebra Aper
+ := C L of observables
supported on {0, . . . , M − 1}.

In each geometry, define the linear reflection action (ΘF )(σ) := F (Θσ), where (Θσ)t := σθ(t) ,
and the sesquilinear Osterwalder–Schrader form (conjugate-linear in the first slot, linear in the
second):


1 X
⟨F, G⟩OS := E (ΘF ) G =
W (σ) F (Θσ) G(σ).
(3)
Z σ
3


(a) Open site chain (∀β (b)
∈ R)Open bond chain (c)
(β ≥Periodic
0)
two-cut ring (β ≥ 0)
1
bond
cut
t
=
−
site cut t = 0
2
M − 12
−2

0

−1

1

2

−2

0

−1

− 12

1

Figure 1: The three Euclidean chain geometries analyzed in Theorem 2.1: (a) open site-reflected
open
per
chain Λsite
2M +1 ; (b) open bond-reflected chain Λ2M ; (c) periodic two-cut ring Λ2M whose OS form
L
lifts to a Hilbert–Schmidt inner product on HS(C2 ).
Theorem 2.1 (Full Complex Half-Chain OS Positivity and Sylvester Inertia Invariance). Let
L ≥ 0, β ∈ R, and w : ΩL → (0, ∞) be strictly positive.
site
(a) (Site-reflection positivity for all β ∈ R) On Λsite
2M +1 (M ≥ 0), every F ∈ A+ collapses by
summing over interior slices (σ1 , . . . , σM ) to the boundary vector

X

M
−1
Y

σ1 ,...,σM ∈ΩL

t=0

vF (σ0 ) :=

!

K(σt , σt+1 ) w(σt+1 ) F (σ0 , . . . , σM )

(vF = F at M = 0),

satisfying
⟨F, G⟩site
OS =

1

w(σ0 ) vF (σ0 ) vG (σ0 ),

X

Zsite σ ∈Ω
0

⟨F, F ⟩site
OS ≥ 0,

(4)

L

unconditionally for every β ∈ R, every L ≥ 0, and every w > 0.
(b) (Bond-reflection positivity on open and periodic chains) On Λopen
2M (M ≥ 1), collapsing
(σ1 , . . . , σM −1 ) into
ṽF (σ0 ) :=
(with ṽF (σ0 ) =

X

M
−2
Y

σ1 ,...,σM −1 ∈ΩL

t=0

q

p

w(σ0 )

!

K(σt , σt+1 ) w(σt+1 ) F (σ0 , . . . , σM −1 )

w(σ0 )F (σ0 ) at M = 1) gives
⟨F, G⟩bond
OS =

1
Zbond

(5)

⟨ṽF , Tw ṽG ⟩C2L ,

which is positive semidefinite on Abond
if and only if Tw ⪰ 0. On Λper
+
2M (M ≥ 1), every
L
per
2
F ∈ A+ defines a half-ring transfer operator AF ∈ End(C ), with AF = MF := diag(F )
at M = 1 and matrix elements
(AF )σ0 ,σM −1 :=

X

M
−2
Y

σ1 ,...,σM −2 ∈ΩL

t=0

!

Tw (σt , σt+1 ) F (σ0 , . . . , σM −1 )

satisfying
⟨F, G⟩per
OS =

(M ≥ 2),

Tr(A∗F Tw AG Tw )
.
Tr(Tw2M )

1/2

1/2

1/2

(6)

1/2

−1
Whenever Tw ⪰ 0, this equals Z2M
⟨Tw AF Tw , Tw AG Tw ⟩HS ≥ 0 for all F ∈ Aper
+ .

(c) (Exact Sylvester Inertia Invariance) For every strictly positive weight w : ΩL → (0, ∞), the
real symmetric matrix Tw = Dw KDw has exact Sylvester inertia (n+ (Tw ), n0 (Tw ), n− (Tw ))

4


completely independent of w:

n+ (Tw ), n0 (Tw ), n− (Tw ) =




(1, 0, 0),




(2L , 0, 0),

(1, 2L − 1, 0),




L−1
 L−1

(2

, 0, 2

),

L = 0, ∀β ∈ R,
L ≥ 1, β > 0,
L ≥ 1, β = 0,
L ≥ 1, β < 0.

(7)

In particular, for every L ≥ 1, bond reflection positivity holds if and only if β ≥ 0, and for
Q
every β < 0 the canonical dressed Walsh vectors uS (σ) := w(σ)−1/2 χS (σ) (χS (σ) := j∈S σj ,
S ⊆ {1, . . . , L}) satisfy the exact w-independent orthogonality identity
L
L−|S|
u⊤
(2 sinh β)|S| δS,T .
S Tw uT = 2 (2 cosh β)

(8)

Hence V− (w) := span{uS : |S| odd} is an explicit 2L−1 -dimensional maximal negativedefinite subspace for Tw , and V+ (w) := span{uS : |S| even} is an explicit 2L−1 -dimensional
maximal positive-definite subspace.
Proof. (a) Factor the Gibbs weight on Λsite
2M +1 across the fixed slice σ0 as
Wsite (σ) = w(σ0 ) Φ+ (σ0 , . . . , σM ) Φ+ (σ0 , σ−1 , . . . , σ−M ),
−1
where Φ+ (σ0 , . . . , σM ) = M
t=0 K(σt , σt+1 ) w(σt+1 ) (using symmetry K(σ, τ ) = K(τ, σ)). Summing independently over the past interior (σ−M , . . . , σ−1 ) and future interior (σ1 , . . . , σM )
yields (4), which is non-negative for G = F because w(σ0 ) > 0.
(b) On Λopen
2M , factor Wbond (σ) = Ψ+ (σ−1 , . . . , σ−M ) Tw (σ−1 , σ0 ) Ψ+ (σ0 , . . . , σM −1 ), where

Q

Ψ+ (σ0 , . . . , σM −1 ) :=

q

w(σ0 )

M
−2
Y

K(σt , σt+1 ) w(σt+1 ).

t=0

Summing over the past interior (σ−M , . . . , σ−2 ) and future interior (σ1 , . . . , σM −1 ) produces (5).
L
Since F 7→ ṽF is surjective onto C2 (already on single-slice observables F (σ0 ) = w(σ0 )−1/2 u(σ0 )
at M = 1, and for M ≥ 2 via observables depending only on σ0 rescaled by the strictly positive
row sum of the remaining M −1 factors), positive semidefiniteness of (5) on Abond
is equivalent to
+
L
2
Tw ⪰ 0 on C , which by Theorem 6.1 (via complex_hermitian_from_real_symm) is equivalent
L
to Tw ⪰ 0 on R2 .
On Λper
2M , under θper (t) = −1 − t (mod 2M ) the future half {0, . . . , M − 1} maps onto
{−1, −2, . . . , −M } ≡ {2M − 1, . . . , M } in reverse order, so F (Θσ) couples to the reflected
half-ring weight via (A∗F )σ−M ,σ−1 = (AF )σ−1 ,σ−M . Connecting slice −1 to slice 0 and slice M − 1
to slice M ≡ −M by the two cut factors Tw (σ−1 , σ0 ) and Tw (σM −1 , σ−M ) yields
X
σ

Wper (σ) F (Θσ) G(σ) =

X

(A∗F )σ−M ,σ−1 Tw (σ−1 , σ0 )(AG )σ0 ,σM −1 Tw (σM −1 , σ−M )

σ−M ,σ−1 ,σ0 ,σM −1

= Tr(A∗F Tw AG Tw ).
1/2

When Tw ⪰ 0, its unique positive semidefinite square root Tw satisfies Tr(A∗F Tw AG Tw ) =
1/2
1/2
1/2
1/2 
1/2
1/2
1/2
1/2
Tr (Tw AF Tw )∗ (Tw AG Tw ) = ⟨Tw AF Tw , Tw AG Tw ⟩HS , proving ⟨F, F ⟩per
OS ≥ 0.
(c) For L = 0, Tw = [w(∅)]
is a 1 × 1 strictly positive scalar for every β ∈ R. For L ≥ 1, K =
β
−β 
Kβ⊗L where Kβ = ee−β eeβ has orthonormal eigenvectors √12 (1, 1)⊤ and √12 (1, −1)⊤ with eigenvalues 2 cosh β and 2 sinh β. Taking L-fold tensor products yields the complete Walsh–Hadamard
eigenbasis {2−L/2 χS }S⊆{1,...,L} of K with eigenvalues µS (β) = (2 cosh β)L−|S| (2 sinh β)|S| (Theorem 6.1, walsh_char_orthogonality and decoupled_kernel_walsh_eigenvalue). Since Dw
⊤
⊤
L
is real, diagonal, and invertible, u⊤
S Tw uT = (Dw uS ) K(Dw uT ) = χS KχT = 2 µS (β)δS,T ,
5


proving (8). By Sylvester’s Law of Inertia, (n+ , n0 , n− ) of Tw = Dw KDw equals the sign
counts of {µS (β)}: all 2L are strictly positive when β > 0; only S = ∅ is nonzero (µ∅ (0) = 2L )
when β = 0; and when β < 0, µS (β) > 0 for |S| even and µS (β) < 0 for |S| odd. Since
there are exactly 2L−1 subsets of odd cardinality and 2L−1 of even cardinality for every L ≥ 1
(odd_subset_count_half), (7) follows.

3

Complete Osterwalder–Schrader GNS Reconstruction

For β ≥ 0, Theorem 2.1(b)–(c) equips A+ with a positive semidefinite sesquilinear form
⟨·, ·⟩OS . Forming the null space N := {F ∈ A+ : ⟨F, F ⟩OS = 0} and quotient HOS := A+ /N
(automatically complete since dim A+ < ∞) yields the exact OS reconstruction below.
Theorem 3.1 (Osterwalder–Schrader GNS Reconstruction and Contraction Semigroup). Let
L ≥ 1, β ≥ 0, and w : ΩL → (0, ∞) be strictly positive.
(a) (Perron–Frobenius vacuum and spectrum) For β > 0, Tw is real symmetric, strictly positive
definite, and entrywise strictly positive. Hence Tw has a unique strictly positive unit
L
eigenvector Ωw ∈ R2>0 with simple top eigenvalue λ0 (Tw ) > λ1 (Tw ) ≥ · · · ≥ λ2L −1 (Tw ) > 0.
√
√
P
At β = 0, Tw = | w⟩⟨ w| has rank 1 with λ0 (Tw ) = σ w(σ) and λ1 (Tw ) = · · · =
λ2L −1 (Tw ) = 0.
(b) (Open and periodic GNS spaces) On the open bond-reflected chain Λopen
2M (M ≥ 1), the
−1/2 1/2
open
∼ C2L whenever
map [F ] 7→ Z
Tw ṽF induces a unitary isomorphism H
(Λ2M ) =
bond

OS

β > 0, and collapses to the 1-dimensional vacuum space C Ωw at β = 0. On the periodic
−1/2 1/2
1/2
two-cut ring Λper
induces an isometry ι2M :
2M (M ≥ 1), the map [F ] 7→ Z2M Tw AF Tw
L
L
L
L
per
2
2
2
∼
HOS (Λ2M ) ,→ HS(C ) which is surjective onto HS(C ) = C ⊗ (C2 )∗ for every M ≥ 2
and β > 0. In the thermodynamic time limit M → ∞ (for fixed-support observables in
{0, . . . , T0 }), the far cut at t = M − 12 projects onto |Ωw ⟩⟨Ωw |, reducing HOS isometrically
L
to Hphys := C2 .

(c) (Physical Hamiltonian, Euclidean correlators, and mass gap) For β > 0, the normalized
transfer operator Tbw := Tw /λ0 (Tw ) is a strictly positive self-adjoint contraction on Hphys =
L
C2 with unique invariant vacuum Tbw Ωw = Ωw and physical Hamiltonian Hw := − ln Tbw ⪰ 0
satisfying Hw Ωw = 0. For single-slice observables A, B : ΩL → C (multiplication operators
MA , MB ) and every 0 ≤ t ≤ 2M ,


Tr Tw2M −t MA∗ Twt MB
Eper
A(σ
)
B(σ
)
=
0
t
2M
Tr(Tw2M )


M →∞

−−−−−→ MA Ωw , e−tHw MB Ωw H

phys

.

(9)

The spectral ratio r(w, β) := λ1 (Tw )/λ0 (Tw ) ∈ (0, 1) determines the exact positive mass gap
m(w, β) :=

inf

⟨ψ, Hw ψ⟩ = − ln r(w, β) > 0.

(10)

ψ⊥Ωw , ∥ψ∥=1

Proof. (a) For β > 0, Tw ≻ 0 by Theorem 2.1(c), and every entry Tw (σ, τ ) = w(σ)w(τ )eβσ·τ is
strictly positive. Perron–Frobenius yields a unique strictly positive unit eigenvector Ωw with
simple top eigenvalue
(Tw ) > λ1 (Tw ) (where λ1 exists because 2L ≥ 2). At β = 0, K(σ, τ ) ≡ 1
p λ0p
gives Tw (σ, τ ) = w(σ) w(τ ).
1/2
1/2
−1
bond
(b) On Λopen
2M , equation (5) reads ⟨F, G⟩OS = Zbond ⟨Tw ṽF , Tw ṽG ⟩. Surjectivity of F 7→ ṽF
L
L
1/2
1/2
onto C2 implies that the image of F 7→ Tw ṽF is ran(Tw ), which equals C2 for β > 0 and
√
2L
C w = CΩw for β = 0. On Λper
2M , (6) directly shows that ι2M is isometric into HS(C ). For
M ≥ 2 and β > 0, two-slice observables F (σ0 , σM −1 ) = α(σ0 )γ(σM −1 ) yield AF = Mα∗ TwM −1 Mγ ;
choosing α = δσ and γ = δτ produces TwM −1 (σ, τ ) |σ⟩⟨τ | with TwM −1 (σ, τ ) > 0, spanning
p

6


1/2

L

End(C2 ), and left/right multiplication by the invertible operator Tw preserves surjectivity
L
onto HS(C2 ). For fixed support in {0, . . . , T0 } and M > T0 + 1, AF = AeF TwM −1−T0 , and
TbwM −1−T0 → |Ωw ⟩⟨Ωw | in operator norm as M → ∞ by simplicity of λ0 (Tw ), collapsing the right
1/2
1/2
per
factor of Tw AF Tw to rank one (|Ωw ⟩) and identifying limM →∞ HOS
(Λ2M ) ∼
= Hphys .
Q2M −1
(c) Equation (9) follows immediately from Wper = t=0 Tw (σt , σt+1 ) and Tbw2M −t →
|Ωw ⟩⟨Ωw | as M → ∞; equation (10) is immediate from the spectral theorem applied to
Hw = − ln Tbw .

4

General-Weight Spectral Preservation and Variational Collapse

While Theorem 2.1(c) proves that w can never change the sign or inertia of Tw , it does change
the quantitative spectral ratio r(w, β). Before solving the exact ring-weight model in Section 5,
we establish two sharp model-independent criteria valid for arbitrary positive slice weights w.
Theorem 4.1 (Universal Ostrowski Spectral Sandwich and Z2 -Odd Variational Bound). Let
L ≥ 1, β > 0, and w : ΩL → (0, ∞) be strictly positive with wmin := minσ w(σ), wmax :=
maxσ w(σ), and dynamic range κ(w) := wmax /wmin ≥ 1.
(a) (Ostrowski eigenvalue sandwich and uniform-gap preservation) Every eigenvalue λj (Tw )
(0 ≤ j ≤ 2L − 1, arranged in non-increasing order) satisfies
wmin λj (K) ≤ λj (Tw ) ≤ wmax λj (K).

(11)

Consequently, since λ0 (K) = (2 cosh β)L and λ1 (K) = (2 cosh β)L−1 (2 sinh β),
κ(w)−1 tanh β ≤ r(w, β) ≤ κ(w) tanh β,

m(w, β) ≥ − ln tanh β − ln κ(w).

(12)

In particular, any family of positive weights {wL }L≥1 with bounded dynamic range supL κ(wL ) <
coth β preserves a strictly positive L-uniform mass gap.
(b) (Universal Z2 -odd variational lower bound) Suppose w is spin-flip invariant: w(−σ) = w(σ)
L
for all σ ∈ ΩL . Let (Sψ)(σ) := ψ(−σ) be the spin-flip involution, splitting C2 = H+ ⊕ H−
into even (Sψ = ψ) and odd (Sψ = −ψ) orthogonal eigenspaces. Then [Tw , S] = 0, the
Perron–Frobenius ground state satisfies Ωw ∈ H+ , and for every nonzero odd trial vector
ψ ∈ H− ,
⟨ψ, Tw ψ⟩
r(w, β) ≥
.
(13)
∥ψ∥2 λ0 (Tw )
In particular, testing ψ0 := √12 (e1 − e−1 ) (supported on the antipodal configurations ±1)
yields

w(1) eβL − e−βL
r(w, β) ≥
.
(14)
λ0 (Tw )
√
Proof. (a) Because K ≻ 0 and Dw = diag( w) is invertible, Tw = Dw KDw = (Dw K 1/2 )(K 1/2 Dw )
2 K 1/2 = K 1/2 W K 1/2 , where W = diag(w)
is similar to the Hermitian matrix Mw := K 1/2 Dw
L
1/2
1/2
−1
(explicitly, Tw = (Dw K )Mw (Dw K ) ). Thus spec(Tw ) = spec(Mw ). For every x ∈ C2 ,
letting y := K 1/2 x, the diagonal sandwich wmin ∥y∥2 ≤ ⟨y, W y⟩ ≤ wmax ∥y∥2 (Theorem 6.1,
ostrowski_rayleigh_sandwich) gives the Loewner operator inequality wmin K ⪯ Mw ⪯ wmax K.
Applying the Courant–Fischer min-max theorem yields (11), and dividing λ1 (Tw ) by λ0 (Tw )
gives (12).
(b) Both K(σ, τ ) = eβσ·τ and w(σ) are invariant under (σ, τ ) 7→ (−σ, −τ ), so STw S = Tw .
Since Ωw is entrywise strictly positive and unique up to phase, SΩw is also a positive unit
7


eigenvector for λ0 (Tw ), forcing SΩw = Ωw , i.e. Ωw ∈ H+ . Hence every ψ ∈ H− is orthogonal to Ωw , and the variational characterization λ1 (Tw ) = maxψ⊥Ωw ,∥ψ∥=1 ⟨ψ, Tw ψ⟩ yields (13).
Evaluating at ψ0 = √12 (e1 − e−1 ) gives ⟨ψ0 , Tw ψ0 ⟩ = Tw (1, 1) − Tw (1, −1) = w(1)(eβL − e−βL ),
proving (14).
Remark 4.2 (Why local-interaction weights evade Ostrowski). For a spatially extensive interacP
2JL
tion weight such as the periodic ring weight wJ (σ) = exp(J L
j=1 σj σj+1 ) (J > 0), κ(wJ ) = e
(even L) or e2J(L−1) (odd L) grows exponentially in L, so (12) becomes trivial for large L. Yet,
as we prove next, wJ does not destroy uniformity for small J > 0: uniformity survives intact
all the way up to the sharp critical coupling Jc (β) = − 21 ln tanh β, and collapses exponentially
immediately above Jc (β).

5

Exact Kaufman–Onsager Ring-Weight Spectral-Gap Trichotomy

We now resolve Version 1’s open uniformity question completely for the ferromagnetic periodic
ring weight


wJ (σ) := expJ

L
X

(L ≥ 2, J > 0, σL+1 ≡ σ1 ).

σj σj+1 

(15)

j=1

Given β > 0 and J > 0, define the Kramers–Wannier dual couplings
1
β ∗ := − ln tanh β > 0,
2

1
J ∗ := − ln tanh J > 0,
2

(16)

which satisfy the exact duality identities sinh(2β) sinh(2β ∗ ) = 1, cosh(2β ∗ ) = coth(2β), and
sinh(2J) sinh(2J ∗ ) = 1. Set the critical ring coupling Jc (β) := β ∗ , and define the positive
dispersion parameters
A := cosh(2J) cosh(2β ∗ ),

B := sinh(2J) sinh(2β ∗ ) =

sinh(2J)
> 0,
sinh(2β)

(17)

and the even, 2π-periodic Onsager dispersion function
γ(q) := arcosh(A − B cos q) ≥ 0

(q ∈ [−π, π]).

(18)

Observe that A − B = cosh(2J − 2β ∗ ) ≥ 1, so γ(0) = 2|β ∗ − J| ≥ 0 (vanishing if and only if
J = Jc (β)), and γ(q) is strictly increasing on [0, π]. Define the anti-periodic (even-sector) and
periodic (odd-sector) momentum grids
Q+ :=


(2k + 1)π
: k = 0, 1, . . . , L − 1 ,
L


Q− :=


2kπ
: k = 0, 1, . . . , L − 1 .
L


Theorem 5.1 (Exact Ring-Weight Spectral-Gap Trichotomy). Let L ≥ 2, β > 0, and J > 0,
and let TwJ = DwJ KDwJ be the coupled transfer matrix for the periodic ring weight (15).
(a) (Exact finite-L top eigenvalues) In the even (H+ ) and odd (H− ) spin-flip sectors, the unique
largest eigenvalues of TwJ are

L/2
λ+
exp
0 (L) = (2 sinh(2β))


L/2
λ−
exp
0 (L) = (2 sinh(2β))

1 X
2 q∈Q

(19)

γ(q) ,

+



1
γ(q) + (J − β ∗ ) .
2 q∈Q \{0}
X
−

8



(20)


(b) (Desingularized branch-cut Fourier integral and simplicity of λ1 ) Define
the smooth, strictly

increasing branch-cut phase function h(ϕ) := arcosh (A − cos ϕ)/B on [0, π], with minimum
value


A−1
= 2|β − J ∗ | = |2β + ln tanh J| ≥ 0.
(21)
α− (J, β) := h(0) = arcosh
B
1
Then every positive Fourier cosine coefficient cn := −γb (n) = − 2π
satisfies the exact nonsingular representation

cn =

1
πn

Z π
0

Rπ

−π γ(q) cos(nq) dq (n ≥ 1)

e−n h(ϕ) dϕ > 0,

(22)

which is strictly decreasing in n. Consequently, the midpoint–trapezoid quadrature excess




∞
X
X
1 X
2
∆L (J, β) := 
γ(q) −
γ(q) = 2L
c(2m+1)L =
2 q∈Q
π
m=0
q∈Q
−

+

Z π
0

artanh e−L h(ϕ) dϕ > 0


(23)

L
satisfies ∆L (J, β) < L+1
γ(π/L) − γ(0) for every L ≥ 2. Therefore,


λ+
π
0 (L)
modd (L) := ln −
= max 0, 2(β ∗ − J) + ∆L (J, β) < γ
L
λ0 (L)

λ+
0 (L)
,
λ+
1 (L)
(24)
proving that λ1 (TwJ ) = λ−
(L)
is
the
unique
simple
second-largest
eigenvalue
of
T
w
0
J and
m(wJ , β) = modd (L) for every L ≥ 2, J > 0, and β > 0.
 

< 2γ

π
L

 

= ln

(c) (Sharp three-regime phase-transition trichotomy at Jc (β) = β ∗ = − 21 ln tanh β)
(i) Subcritical uniform-gap regime (0 < J < Jc (β)): For every L ≥ 2,
∗

2(β ∗ − J) < m(wJ , β) < 2(β ∗ − J) + 2 artanh e−2(J −β)L ,


(25)

with limL→∞ m(wJ , β) = 2(β ∗ − J) = − ln tanh β − 2J > 0 (limL→∞ r(wJ , β) =
e2J tanh β < 1) and exact finite-size correction
s
∗

m(wJ , β) − 2(β − J) =


2 sinh(2J) sinh(2(J ∗ − β)) −2(J ∗ −β)L
1 + O(L−1 ) .
e
π sinh(2β) L

(ii) Critical algebraic-closure regime (J = Jc (β)): α− (Jc , β) = 0 and
m(wJc , β) =

π
+ O(L−3 ),
4 sinh(2β) L

1 − r(wJc , β) =

π
+ O(L−2 ). (26)
4 sinh(2β) L

(iii) Supercritical exponential-degeneration regime (J > Jc (β)): For every L ≥ 2,
∗

0 < m(wJ , β) < 2 artanh e−2(β−J )L ,


(27)

with exact steepest-descent collapse
s

m(wJ , β) =

 L→∞
2 sinh(2J) sinh(2(β − J ∗ )) −2(β−J ∗ )L
e
1 + O(L−1 ) −−−−−→ 0,
π sinh(2β) L

(28)

and hence r(wJ , β) = 1 − m(wJ , β) + O(m2 ) → 1 exponentially fast at the exact dual
surface-tension rate 2(β − J ∗ ) = 2β + ln tanh J > 0.

9


Proof. (a) Writing Pauli operators Xj , Zj on (C2 )⊗L , the
single-site vertical factor Kβ = eβ I +
p
∗
e−β X obeys the exact Kramers–Wannier identity Kβ = 2 sinh(2β) eβ X (since tanh β ∗ = e−2β
and cosh2 β ∗ − sinh2 β ∗ = 1). Hence












L
L
L
X
JX
JX
TwJ = (2 sinh(2β))L/2 exp
Zj Zj+1  expβ ∗
Xj  exp
Zj Zj+1  ,
2 j=1
2
j=1
j=1

which is the exact symmetrized transfer matrix of the 2D anisotropic Ising model on a ring of cirQ
Z −iY
cumference L [5, 6, 7]. Under the Jordan–Wigner fermion transformation (cj = ( k<j Xk ) j 2 j ),
QL
S = j=1 Xj = (−1)NF is the fermion parity operator, so H+ (even NF ) carries anti-periodic
boundary conditions (q ∈ Q+ ) and H− (odd NF ) carries periodic boundary conditions (q ∈ Q− ).
Fourier transforming pairs each (q, −q) mode (q ∈ (0, π)) into an independent 2 × 2 Bogoliubov block whose eigenvalues are e±γ(q) (with γ(q) satisfying (18)), while the unpaired modes

q = 0 and q = π (when L
is even) act as diagonal exponentials exp −2(β ∗ − J)(n0 − 12 ) and

exp −2(β ∗ + J)(nπ − 12 ) with occupation numbers nq ∈ {0, 1} (matching exp( 12 (−1)nq γq ) with
γ0 := 2(β ∗ − J) and γπ := 2(β ∗ + J) = γ(π)). In the even sector (H+ ), the vacuum has all modes
+
−2γ(π/L)
nq = 0 (even total fermion number), yielding (19) and first excited state λ+
1 (L) = λ0 (L)e
(exciting the lowest pair q = ±π/L). In the odd sector (H− ), parity requires odd total occupation:
P
maximizing 12 q∈Q− (−1)nq γq places nq = 0 for all q =
̸ 0 (since γ(q) > 0) and forces n0 = 1,
contributing − 12 γ0 = J − β ∗ in both regimes J < β ∗ and J > β ∗ (equivalently, when J > β ∗ ,
γ0 < 0 so n0 = 1 yields the positive contribution +(J − β ∗ ) = + 12 γ(0)). This proves (20). Every
other odd-sector state differs by flipping at
least two modes, strictly reducing the eigenvalue by

at least min γ(π) − γ(0), γ(2π/L) + γ(0) > 0 (when J < β ∗ , moving the single occupied mode
from q = 0 to q = ±2π/L costs γ(2π/L) − γ(0) > 0, or γ(π) − γ(0) > 0 at L = 2; when J ≥ β ∗ ,
flipping q = 0 and one mode q ̸= 0 costs γ(q) + γ(0) > 0).
(b) We first verify (21) algebraically: using cosh(2β ∗ ) = coth(2β), sinh(2β ∗ ) = sinh(2β)−1 ,
cosh(2J ∗ ) = coth(2J), and sinh(2J ∗ ) = sinh(2J)−1 (see Theorem 6.1, Item 14),
A−1
cosh(2J) coth(2β) − 1
cosh(2J) cosh(2β) − sinh(2β)
=
=
B
sinh(2J)/ sinh(2β)
sinh(2J)
∗
= cosh(2β) cosh(2J ) − sinh(2β) sinh(2J ∗ ) = cosh(2β − 2J ∗ ).
Since α− ≥ 0, α− = 2|β − J ∗ | = |2β + ln tanh J|.
Next we prove (22). Because γ(q) is even and 2π-periodic, for every n ≥ 1,
1
γb (n) =
2π

Z π

γ(q) einq dq.

−π

The holomorphic extension γ(z) = arcosh(A − B cos z) into the upper strip S = {|Re z| <
π, Im z > 0} has branch points on the imaginary axis at z = iα− (where A − B cosh α− = 1)
and z = iα+ (where A − B cosh α+ = −1, with α+ = arcosh((A + 1)/B) > α− ). On the
boundary of the slit strip S \ i[α− , ∞), the vertical segments Re z = ±π cancel by 2π-periodicity
and the top segment vanishes as Im z → +∞ since |einz | = e−n Im z while |γ(z)| = O(Im z).
Across the cut z = it (t > α− ), u(t) := A − B cosh t drops from 1 to −1 on [α− , α+ ] (where
γ(it ± 0+ ) = ±i arccos(u(t))) and satisfies u(t) < −1 on (α+ , ∞) (where Im γ(it ± 0+ ) = ±π).
Cauchy’s theorem therefore yields
−γb (n) =

1
π

Z α+
α−

arccos(A − B cosh t) e−nt dt +

Z ∞

e−nt dt.

α+

Integrating the first term by parts (the boundary term at t =R α− vanishes since arccos(1) = 0,
and the boundary term at t = α+ is − n1 e−nα+ , which cancels α∞+ e−nt dt = n1 e−nα+ identically!)
gives
Z α+
1
B sinh t
p
b
cn = −γ (n) =
e−nt dt.
2
πn α−
1 − (A − B cosh t)
10


Making the desingularizing
substitution A − B cosh t = cos ϕ (ϕ ∈ [0, π]) gives B sinh t dt =
p
2
sin ϕ dϕ and 1 − cos ϕ = sin ϕ, cancelling the square-root singularity identically and yielding (22). Since h(ϕ) > 0 on (0, π], cn > 0 is strictly decreasing in n.
P
By Poisson summation on the 2π-periodic continuous function γ(q) = γb (0)−2 ∞
n cos(nq)
n=1 cP
P
−2
(absolutely convergent since cn = O(n ) even at α− = 0), q∈Q− γ(q) = Lγb (0) − 2L ∞
r=1 crL
P
P
r c . Subtracting and dividing by 2 yields the series
and q∈Q+ γ(q) = Lγb (0) − 2L ∞
(−1)
rL
r=1
2m+1

x
in (23); substituting (22) and applying Tonelli’s theorem to ∞
m=0 2m+1 = artanh(x) (x =
e−Lh(ϕ) ∈ (0, 1) for ϕ > 0) gives the integral in (23).

P
2 nπ
To prove the strict spectral ordering (24), expand γ(π/L) − γ(0) = 4 ∞
n=1 cn sin 2L .
Partition the positive integers in the odd half-periods into pairwise disjoint blocks Bm :=
{2mL + r : r = 1, . . . , L} (m ≥ 0). Since cn is strictly decreasing in n, every n ∈ Bm satisfies
P
L+1
2 rπ
cn ≥ c(2m+1)L (with strict inequality for r < L). Using the exact identity L
r=1 sin 2L = 2
L−1
(pairing r with L − r for 1 ≤ r ≤ L − 1 gives 2 , plus r = L giving 1), we obtain

P

π
L

 

γ

− γ(0) ≥ 4

∞ X
L
X
m=0 r=1

c2mL+r sin2


rπ
2L


>4·

∞
L+1 X
L+1
c
=
∆L (J, β).
2 m=0 (2m+1)L
L

Hence ∆L (J, β) < γ(π/L) − γ(0). From (19)–(20), since γ(0) = 2|β ∗ − J|,
modd (L) =

1 X
1 X
γ(q) − (J − β ∗ )
γ(q) −
2 q∈Q
2 q∈Q \{0}
+

−


1
= ∆L (J, β) + γ(0) + (β ∗ − J) = max 0, 2(β ∗ − J) + ∆L (J, β).
2

When J ≥ β ∗ , modd (L) = ∆L < γ(π/L) − γ(0) ≤ γ(π/L); when 0 < J < β ∗ , modd (L) =
+
γ(0) + ∆L < γ(π/L). In both cases modd (L) < γ(π/L) < 2γ(π/L) = ln(λ+
0 (L)/λ1 (L)),
proving that λ−
0 (L) is strictly greater than every excited eigenvalue in both sectors and hence
λ1 (TwJ ) = λ−
(L)
is simple for every L ≥ 2, J > 0, β > 0.
0
(c) For J ̸= Jc (β), we have α− = 2|β − J ∗ | > 0. Since h(ϕ) > α− on (0, π], the integral in (23)
immediately satisfies the exact non-asymptotic bound 0 < ∆L (J, β) < π2 · π artanh(e−α− L ) =
ϕ
ϕ2
2 artanh(e−α− L ), proving (25) and (27). Near ϕ = 0, A−cos
= cosh α− + 2B
+ O(ϕ4 ), so
B
2
ϕ
4
h(ϕ) = α− + 2B sinh
α− + O(ϕ ) with strictly positive second derivative. Laplace’s method applied
to (22) gives
e−nα−
cn =
πn
In ∆L = 2L
q

s


πB sinh α−
1 + O(n−1 ) =
2n

s


B sinh α− e−nα−
1 + O(n−1 ) .
3/2
2π
n

P∞

−3α− L ), so the m = 0 term 2L c gives
L
m=0 c(2m+1)L , the m ≥ 1 tail is O(e
2B sinh α− −α− L
−1
e
(1 + O(L )), establishing both the subcritical finite-size correction and (28)
πL

(since B = sinh(2J)/ sinh(2β)).
Finally, at criticality J = Jc (β) = β ∗ , we have α− = 0 and A − 1 =B = sinh2 (2β ∗ ) =
ϕ
B+1
3
sinh(2β)−2 , so A−cos
= 1 + B2 sin2 (ϕ/2) and h(ϕ) = 2 arsinh B −1/2 sin(ϕ/2) = √ϕB − 24B
3/2 ϕ +
B
O(ϕ5 ) (an odd power series in ϕ!). Applying Watson’s lemma to (22) gives
!
√
1
B
1
−3
cn =
+ O(n ) =
+ O(n−4 ),
πn
n
π sinh(2β) n2
with no n−3 term because h′′ (0) = 0. Summing over odd multiples n = (2m + 1)L yields
m(wJc , β) = ∆L (Jc , β) =
using

P∞

m=0 (2m + 1)

∞
X
2L
1
π
+ O(L−3 ) =
+ O(L−3 ),
2
2
π sinh(2β) L m=0 (2m + 1)
4 sinh(2β) L

−2 = π 2 /8. This proves (26) and completes the trichotomy.

11


Remark 5.2 (Isotropic
√ CFT universality and physical interpretation). At the isotropic critical
1
point β = J = 2 ln(1+ 2), we have sinh(2β) = 1, and (26) recovers the universal Ising conformal
π
−3
−3
σ
field theory finite-size gap m(wJc , βc ) = 2π∆
L +O(L ) = 4L +O(L ) with spin scaling dimension
∆σ = 18 . For general anisotropic β > 0, the exact factor sinh(2β)−1 = sinh(2β ∗ ) is the lattice
anisotropy sound velocity. Above criticality (J > Jc (β)), the exponential degeneration rate
2(β − J ∗ ) = 2β + ln tanh J is the exact Onsager surface tension of a horizontal domain wall
tunneling between the two broken-symmetry phases ±1 along the cylinder.

6

Formal Verification and Zero-Float Computational Audit

All finite algebraic and combinatorial cores of Theorems 2.1–5.1 are machine-checked in a standalone, zero-Mathlib Lean 4.36.0 module (artifacts/CoupledZ2ReflectionPositivity.lean),
compiled via lean -DwarningAsError=true with zero sorry, zero warnings, and standard Lean
axioms only (propext, Quot.sound; without even Classical.choice).
Theorem 6.1 (Formal Verification Inventory). The bundled Lean 4.36.0 module verifies the
following 14 public theorems inside the kernel:
1. congruence_quadForm_eq: exact identity v ⊤ (DKD)v = (Dv)⊤ K(Dv);
2. congruence_psd_iff: PSD equivalence DKD ⪰ 0 ⇐⇒ K ⪰ 0 for invertible diagonal D;
3. site_reflection_halfchain_nonneg: complex site-RP

2
σ w(σ)|vF (σ)| ≥ 0;
4. complex_hermitian_from_real_symm: Re(z ∗ Kz) = x⊤ Kx + y ⊤ Ky and Im(z ∗ Kz) = 0;

P

5. bond_reflection_halfchain_nonneg: complex half-chain bond-RP z ∗ (DKD)z ≥ 0 when
K ⪰ 0;
6. periodic_twocut_hs_nonneg: exact identity Tr(A⊤ T AT ) = ∥BAB ⊤ ∥2HS ≥ 0 for T =
B ⊤ B;
7. walsh_char_orthogonality: exact orthogonality

L
σ χS (σ)χT (σ) = 2 δS,T ;
)(σ) = (a + b)L−|S| (a − b)|S| χ

P

8. decoupled_kernel_walsh_eigenvalue: (K(a, b)χS

S (σ);

9. odd_subset_count_half: |{S ⊆ {1, . . . , L} : |S| odd}| = 2L−1 for all L ≥ 1;
L
L−|S| (a−
10. dressed_walsh_negative_witness: exact quadratic form χ⊤
S K(a, b)χS = 2 (a+b)
|S|
b) ;

11. zero_extent_positive_scalar: L = 0 singleton positivity w(∅)u2 ≥ 0 for w(∅) > 0;
12. ostrowski_rayleigh_sandwich: Loewner sandwich wmin ∥y∥2 ≤

2
2
i wi yi ≤ wmax ∥y∥ ;

P

13. spin_flip_commutes_ring_transfer: spin-flip invariance of ring energy and K(a, b) for
L ≥ 1;
14. kramers_wannier_hyperbolic_identity: exact algebraic Kramers–Wannier and branchpoint identity.
Exact Symbolic and 50-Digit Verification. The bundled script verify_zero_float.py
(in artifacts/) enforces an AST zero-float audit (zero IEEE-754 float literals or float() calls)
and verifies: (i) exact SymPy proofs of the Kramers–Wannier relation, the branch-point identity
P
2
(A − 1)/B = cosh(2(β − J ∗ )), the critical dispersion identity, L
r=1 sin (rπ/(2L)) = (L + 1)/2
(L = 1, . . . , 12), and symbolic dressed Walsh witnesses for L = 1, 2, 3 with symbolic positive
weights; (ii) 50-digit mpmath checks of exact (2L−1 , 0, 2L−1 ) Sylvester inertia for asymmetric
weights at β = −0.35 (L = 1, . . . , 4), the Ostrowski sandwich (L = 2, 3, 4), exact 2L × 2L matrix
diagonalization of TwJ matching (19)–(20) to < 10−38 relative error across all three regimes
(L = 2, . . . , 5), the desingularized branch-cut integral (22) to < 10−35 , the non-asymptotic
bound (27), and convergence of (26) and (28).
12


Transparent Scope and Open Problems. Theorem 6.1 machine-checks the finite algebraic
and combinatorial core over Z, whereas transcendental and analytic steps (Jordan–Wigner diagonalization, Perron–Frobenius, Cauchy contour deformation, and Watson/Laplace asymptotics)
rest on the paper proofs in Sections 3–5 corroborated to 50 decimal digits. Extending the
sharp phase-boundary analysis from 1D rings to (2 + 1)D spatial tori (where exact free-fermion
solvability ceases) and to non-abelian SU(N ) spatial weights remains open.

References
[1] K. Osterwalder and R. Schrader, Axioms for Euclidean Green’s functions, Commun. Math.
Phys. 31 (1973), 83–112.
[2] K. Osterwalder and R. Schrader, Axioms for Euclidean Green’s functions II, Commun. Math.
Phys. 42 (1975), 281–305.
[3] K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Ann. Phys. 110 (1978),
440–471.
[4] J. Glimm and A. Jaffe, Quantum Physics: A Functional Integral Point of View, 2nd ed.,
Springer, New York, 1987.
[5] L. Onsager, Crystal statistics. I. A two-dimensional model with an order-disorder transition,
Phys. Rev. 65 (1944), 117–149.
[6] B. Kaufman, Crystal statistics. II. Partition function evaluated by spinor analysis, Phys.
Rev. 76 (1949), 1232–1243.
[7] T. D. Schultz, D. C. Mattis, and E. H. Lieb, Two-dimensional Ising model as a soluble
problem of many fermions, Rev. Mod. Phys. 36 (1964), 856–871.
[8] R. A. Horn and C. R. Johnson, Matrix Analysis, 2nd ed., Cambridge University Press,
Cambridge, 2013.
[9] L. Eriksson, The Weight That Could Not Break It: Machine-Checked Endpoint Reflection Positivity for the Coupled Z2 Slice, Version 1, ai.viXra:2607.0090v1 /
ARR-2026-02YRWX53DG9M3R0R, July 2026.

13
