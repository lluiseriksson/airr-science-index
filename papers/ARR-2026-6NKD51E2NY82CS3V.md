# Exact Non-Class Spectral Theory of Single-Plaquette Gross-Witten-Wadia Diffusions Across U(N), SU(N), SO(N), and Sp(n)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6NKD51E2NY82CS3V/](https://airr.science/papers/ARR-2026-6NKD51E2NY82CS3V/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6NKD51E2NY82CS3V/ARR-2026-6NKD51E2NY82CS3V-v1.pdf](https://airr.science/papers/ARR-2026-6NKD51E2NY82CS3V/ARR-2026-6NKD51E2NY82CS3V-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6NKD51E2NY82CS3V` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Spectral theory, Probability theory, Functional analysis
- **Keywords:** Gross-Witten-Wadia phase transition, non-class spectral theory, Langevin diffusion, Daleckii-Krein operator, Cayley-Chebyshev polynomials, negative-dimension duality, quasi-exactly solvable operators, U(N) SU(N) SO(N) Sp(n), spectral gap, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.10/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266nkd51e2ny82cs3v.v1](https://n2t.net/ark:/77985/a1arr20266nkd51e2ny82cs3v.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Class Spectral Theory of Single-Plaquette Gross-Witten-Wadia Diffusions Across U(N), SU(N), SO(N), and Sp(n). AIRR.SCIENCE, ARR-2026-6NKD51E2NY82CS3V (v1). https://airr.science/papers/ARR-2026-6NKD51E2NY82CS3V/

```bibtex
@article{arr_2026_6nkd51e2ny82cs3v,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Class Spectral Theory of Single-Plaquette Gross-Witten-Wadia Diffusions Across U(N), SU(N), SO(N), and Sp(n)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6NKD51E2NY82CS3V (v1)},
  url     = {https://airr.science/papers/ARR-2026-6NKD51E2NY82CS3V/},
}
```

## Abstract

We establish the non-class spectral theory of the reversible single-plaquette Gross-Witten-Wadia (GWW) Langevin/Glauber diffusion -L_{G,beta} across all five classical compact matrix groups G_N in {U(N), SU(N), SO(2n), SO(2n+1), Sp(n)} equipped with the uniform Hilbert-Schmidt metric <X, Y>_HS = Tr(X^dagger Y) and single-plaquette Wilson measure d mu_{G,beta}(U) proportional to exp(beta Re Tr U) d mu_Haar(U). Backed by a zero-WKB proof of all free-fermion class-sector spectral gaps across both strong (lambda < 1) and weak (lambda > 1) coupling—via exact n x n tridiagonal inner blocks T_in^G, D^n-intertwined outer Liouville potentials U_out^G, and the newly established exact finite-N identity lambda_1^class(U(N); 2 beta) = 2 lambda_1^class(SO(N+1); beta)—together with a self-contained subharmonic proof of exponential weak-coupling arc confinement (and Schur-positivity covering transfer Z_SU(beta) >= Z_U(beta)), four theorems determine the non-class spectrum across all coupling regimes: (1) Exact finite-N Cayley and Resolvent identities displaying exact negative-dimension duality SO(N) <-> Sp(n) (N -> -N) and continuous matching as lambda -> 1^-, proving universal non-class ceilings max(1, lambda) on U(N)/SU(N) and (1/2) max(1, lambda) on SO(N)/Sp(n) and unconditional weak-coupling non-class dominance on Sp(n) for every lambda > 4/3 (sharpening the linear-trace threshold lambda_x^Sp = 1.42742953...). (2) Complete closed-form spectrum of the nonlocal GWW Daleckii-Krein adjoint operator K_lambda on matrix-functional modes: discrete spectrum 1 + (k-1) sqrt(1 - lambda^2) (multiplicity 2, Blaschke eigenfunctions) for lambda < 1; at criticality lambda = 1, a simple embedded threshold eigenvalue mu = 1 with normalized odd eigenfunction tan(theta/2) plus pure absolutely continuous spectrum [1, infinity) of uniform multiplicity 2 on its orthogonal complement (via explicit Blaschke Hardy-space / Paley-Wiener Fourier unitary equivalence to 1 + xi, retaining positive mass gap 1); and simple discrete spectrum lambda + (k-1) sqrt(lambda(lambda-1)) with exact degree-k Cayley-Chebyshev polynomial eigenfunctions G_k(y) = U_k(y) + 2a U_{k-2}(y) + a^2 U_{k-4}(y) for lambda > 1, revealing a planar matrix-functional Casimir-ordering inversion on Sp(n) (odd adj branch lambda/2 strictly below even Lambda^2_0 branch (lambda + sqrt(lambda(lambda-1)))/2). (3) Unconditional arc-localized weak-coupling linear-in-lambda lower bounds lambda_1^{non-class} = Theta(lambda N) for all lambda >= 2 across U(N), SO(2n), SO(2n+1), and Sp(n) (and on SU(N) conditional on its class-gap floor). (4) Exact free-fermion QES solution, D^{n-1} Jacobi dual (with Frobenius entire-function and Fredholm-alternative bijective isospectrality), non-asymptotic Liouville lower bound lambda_min^{std}(SO(2n+1), beta) >= n(n-1)/2 + 1/4 > (N-2)/4 for all n >= 2 and beta >= 0, and exact Theta(n^2) scaling law (1+lambda^2)/2 vs. lambda of the B_n vector sector, doubling the SO(2n+1) non-class floor to (N-2)/4 and restoring the universal large-N B_n/D_n critical-window class dominance (sqrt(3)/2, (1+sqrt(2))/2). Accompanied by an AST=(0,0,0) 65-digit outward-rounded mpmath.iv Sylvester LDL^T inertia and Temple certificate (max half-width <= 2.42e-62), 53/53 pytest -W error tests, and 20 pure-Init Lean 4.36.0 algebraic helper theorems (zero sorry).

## Full Text

AIRR.SCIENCE · ARR-2026-6NKD51E2NY82CS3V v1 [Mathematical physics] 13 Dec 2026

Exact Non-Class Spectral Theory of Single-Plaquette
Gross–Witten–Wadia Diffusions Across U(N ), SU(N ),
SO(N ), and Sp(n)
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026
Abstract
We establish the non-class spectral theory of the reversible single-plaquette Gross–
Witten–Wadia (GWW) Langevin/Glauber diffusion −LG,β across all five classical compact
matrix groups GN ∈ {U(N ), SU(N ), SO(2n), SO(2n + 1), Sp(n)} equipped with the uniform Hilbert–Schmidt metric ⟨X, Y ⟩HS = Tr(X † Y ) and single-plaquette Wilson measure
dµG,β (U ) ∝ exp(β Re Tr U ) dµHaar (U ). Four theorems—backed by a self-contained zero-WKB
derivation of all free-fermion class-sector spectral gaps (including an exact finite-N identity
λclass
(U(N ); 2β) ≡ 2λclass
(SO(N + 1); β)) and a self-contained subharmonic arc-confinement
1
1
proof—determine the non-class spectrum across strong (λ < 1), critical (λ = 1), and weak
(λ > 1) ’t Hooft coupling:
1. Exact finite-N Cayley and Resolvent identities and the sharp Sp(n) crossing threshold. Explicit observables C(U ) = (U − I)(U + I)−1 (λ > 1, smoothly cut off away from θ = π) and
Fres,λ (U ) = 21 (U −U † )(I+ λ2 (U +U † ))−1 (λ ∈ [0, 1), globally C ∞ ) obey exact finite-N Dirichlet energy identities displaying exact negative-dimension duality SO(N ) ↔ Sp(n) (N 7→
−N ) and continuous finite-N matching as λ → 1− . Exact planar cancellations prove the
universal non-class ceilings max(1, λ) on U(N )/SU(N ) and 21 max(1, λ) on SO(N )/Sp(n),
establishing unconditional weak-coupling non-class dominance on Sp(n) for every λ > 34
(strictly sharpening the linear-trace threshold λSp
× = 1.42742953 . . .).
2. Complete exact spectrum of the nonlocal GWW Daleckii–Krein adjoint operator Kλ . On
g(U )
matrix-functional non-class modes Fg (U ) = g(U ) − Tr N
IN , we solve Kλ in closed form
√
2
across all couplings: discrete spectrum 1 + (k − 1) 1 − λ (multiplicity 2) with Blaschke
eigenfunctions for λ < 1; at criticality λ = 1, a simple embedded threshold eigenvalue
µ = 1 with normalized odd eigenfunction tan θ2 together with pure absolutely continuous
spectrum [1, ∞) of uniform multiplicity 2 on its orthogonal complement (retaining a strictly
positive non-class mass gap 1,
pcontrasting with class-function critical collapse); and simple
discrete spectrum λ + (k − 1) λ(λ − 1) with exact degree-k Cayley–Chebyshev polynomial
eigenfunctions Gk (y) = Uk (y) + 2aUk−2 (y) + a2 Uk−4 (y) for λ > 1. Within the planar
matrix-functional variational family on Sp(n), this reveals a Casimir-ordering
inversion:
p
the odd adj branch λ2 lies strictly below the even Λ20 branch 12 (λ + λ(λ − 1)) for all
λ > 1, reversing the Haar hierarchy C2 (Λ20 ) = 2n < 2n + 2 = C2 (adj).
3. Unconditional linear-in-λ lower bounds. Combining Minkowski’s radial-amplitude inequality on G/T , an exact 2 × 2 block spectral estimate, and weak-coupling arc confinement,
we prove unconditional linear weak-coupling stiffening λnon-class
= Θ(λN ) for every λ ≥ 2:
1
λ2
λ2
non-class
≤
lim
inf
λ
/N
≤
λ
on
U(N
)
and
≤
lim
inf λnon-class
/N ≤ λ2 on
1
1
8(λ−1)
16(λ−1)
SO(2n), SO(2n + 1), Sp(n) (with the same lower bound on SU(N ) conditional on its classgap floor).
4. Exact free-fermion QES solution, Dn−1 Jacobi dual, and Θ(N 2 ) super-gap of the Bn =
SO(2n + 1) vector sector. On L2std (SO(2n + 1)), −2LBn ,β decouples exactly into n noninteracting fermions with an (n − 1)-dimensional quasi-exactly solvable (QES) subspace,

1


std
exact trace cancellation Tr(Hin
) − EGS (Bn , β) = −β − 41 , and an exact (n − 1)-th order
n−1
std
differential intertwiner D
to a self-adjoint Jacobi–Schrödinger dual Jn,β
. Its exact
n(n−1)
Liouville normal form yields the non-asymptotic lower bound λstd
+ 14 =
min (Bn , β) ≥
2
(n−1)
N −2
4 +
2

2

2

2
> N 4−2 for every n ≥ 2 and β ≥ 0, and the exact quadratic scaling law 1+λ
2 n
2
(λ ≤ 1) vs. λn (λ ≥ 1). Eliminating std doubles the non-class floor of SO(2n + 1) from
N −1
to N 4−2 and restores the universal large-N Bn /Dn critical-window class dominance
8
√
√
3 1+ 2
( 2 , 2 ).

All 20 underlying integer/natural algebraic identities and inequalities are machine-verified
in Lean 4.36.0 (pure Init, zero sorry; analytic and spectral steps are proved in the text),
accompanied by a zero-float 65-digit outward-rounded mpmath.iv interval certificate (Sylvester
LDLT inertia + Temple enclosure half-widths ≤ 2.42 × 10−62 ) and 53 unit tests.

1

Introduction and Main Results

The single-plaquette Gross–Witten–Wadia (GWW) matrix model [6, 12] is the canonical solvable
benchmark for the large-N third-order phase transition in lattice gauge theory. Because the
single-plaquette Wilson action S(U ) = β Re Tr(U ) is a class function (invariant under conjugation
U 7→ V U V −1 ), the Hilbert space L2 (GN , µGN ,β ) of the reversible Langevin/Glauber generator
−LGN ,β splits orthogonally into class functions and conjugation-equivariant non-class sectors, so
the full Lie-group spectral gap is the competition


class
λfull
(GN , β), λ1non-class (GN , β) .
1 (GN , β) = min λ1

(1)

While the class-function sector reduces via Dyson’s Vandermonde conjugation [5] to n noninteracting one-dimensional fermions whose spectral gap collapses at the critical coupling λGWW =
1 [2, 9], the non-class spectrum on L2non-class (GN , µGN ,β ) has remained far less understood: global
Casimir bounds remain O(N ) constants independent of λ, linear matrix observables Tr(A(U −U † ))
miss the sharp weak-coupling threshold, and for Bn = SO(2n + 1) the vector representation
std ∼
= R2n+1 sits in the root lattice with half the Casimir of adj, creating an apparent Bn /Dn
discrepancy in the non-class floor.
Scope and physical context. All results in this paper concern the single-plaquette (0 + 1dimensional / single-link) GWW measure µGN ,β on a single compact classical Lie group GN
and its reversible Langevin diffusion −LGN ,β . Single-plaquette spectral gaps provide exact local
building blocks and decoupled-link benchmarks for lattice Monte Carlo and strong-coupling cluster
dynamics; we make no claim regarding the four-dimensional continuum Yang–Mills mass gap.
Unified normalization. Throughout the paper, GN denotes one of the five classical compact
matrix groups embedded in U(N ):
U(N ),
SO(2n) (Dn , N = 2n),

SU(N )

(N ≥ 2);

SO(2n + 1) (Bn , N = 2n + 1),

Sp(n) (Cn , N = 2n),

where Sp(n) = U(2n) ∩ Sp(2n, C) preserves the standard symplectic form J = −I0 n I0n . On every
Lie algebra g ⊂ u(N ) we fix the uniform bi-invariant Hilbert–Schmidt inner product


⟨X, Y ⟩HS := Tr(X † Y ) = − Tr(XY ),

X, Y ∈ g.

(2)

Let {Eα } be any ⟨·, ·⟩HS -orthonormal basis of g, with left-invariant derivations (LE f )(U ) :=
P
d
sE
2
α LEα . For β ≥ 0, the
ds s=0 f (U e ) and bi-invariant Laplace–Beltrami operator ∆G :=
single-plaquette Wilson probability measure and reversible Langevin generator are
dµG,β (U ) :=


1
exp β Re Tr(U ) dµHaar (U ),
ZG (β)

2

−LG,β f := −∆G f − ⟨∇(β Re Tr), ∇f ⟩HS ,
(3)


with Dirichlet form EG,β (f ) = G α |LEα f (U )|2 dµG,β (U ) and pointwise squared gradient
P
ΓG (F )(U ) := α ∥LEα F (U )∥2HS for matrix-valued observables F : G → CN ×N . The dimensionless ’t Hooft coupling λ ≥ 0 is fixed uniformly so that the GWW phase transition occurs at
λGWW = 1 in every family:
R P

β = λN

for U(N ), SU(N );

β = λn =

λ
N + O(1)
2

for SO(2n), SO(2n + 1), Sp(n). (4)

2n
(For SO(2n + 1) we take β = λn in the finite-n analysis, so 2β/N = λ 2n+1
→ λ as n → ∞.) In
all five families, the limiting GWW equilibrium eigenangle density on [−π, π] is


1 + λ cos θ


,

2π
r
ρλ (θ) =


 λ cos θ 1 − sin2 θ 1

2

π

1.1

|θ|≤θc ,

2

λ

0 ≤ λ ≤ 1, θ ∈ [−π, π],
θc
λ > 1, sin
= λ−1/2 .
2

(5)

Main Theorems

Theorem 1.1 (Exact finite-N Cayley and Resolvent identities, universal max(1, λ) ceiling, and
sharp Sp(n) crossing). Let GN ∈ {U(N ), SU(N ), SO(N ), Sp(n)}.
(a) Weak-coupling Cayley identity. On the dense open locus {U ∈ GN : det(U + I) ̸= 0}, set
C(U ) := (U − I)(U + I)−1 ∈ g, R := (U + I)−1 , T (U ) := Tr(R† R), Q(U ) := Tr((R† R)2 ), and
)
IN . Then ∥C(U )∥2HS = 4T (U ) − N , LE C(U ) = 2RU ER, and ΓG
C0 (U ) := C(U ) − Tr C(U
N
satisfies the exact finite-N identities
Q
,
ΓU(N ) (C0 ) = 4 T −
N
!
2Q
T2
2
ΓSU(N ) (C0 ) = 4 T −
+ 2 ,
N
N


ΓU(N ) (C) = 4T ,
2


ΓSU(N ) (C) = 4 T 2 −

Q
N


,

ΓSO(N ) (C) = 2(T 2 − Q),

2


ΓSp(n) (C) = 2(T 2 + Q).

(6)
(7)
(8)

(b) Strong-coupling Resolvent identity. For every λ ∈ [0, 1), the globally C ∞ observable
Fres,λ (U ) := 12 (U − U † )S −1 ∈ g, where S := I + λ2 (U + U † ) > 0, obeys
LE Fres,λ (U ) =


1 −1
(U + λI)E + (I + λU )EU † S −1 .
S
2

1
Setting CU := 12 (U + U † ), SU := 2i
(U − U † ), A := Tr(S −2 ), B := Tr(CU S −2 ), and D :=
−2
Tr(SU S ), we have the exact finite-N identities

1 + λ2 2
1 − λ2 2
(A + B 2 ) + 2λAB −
D ,
2
2
1 + λ2 2
1
ΓSO(N ) (Fres,λ ) =
(A + B 2 ) + λAB − A,
4
2
1 + λ2 2
1
ΓSp(n) (Fres,λ ) =
(A + B 2 ) + λAB + A,
4
2
ΓU(N ) (Fres,λ ) =

(9)
(10)
(11)

displaying exact negative-dimension duality SO(N ) ↔ Sp(n) [10, 3] in both (8) and (10)–
(11), and pointwise continuity Fres,λ (U ) → C(U ) and ΓG (Fres,λ )(U ) → ΓG (C)(U ) as λ → 1−
whenever det(U + I) ̸= 0.
(c) Universal planar ceiling. For every λ ≥ 0,
λnon-class
(U(N ), SU(N ); λN )
1
≤ max(1, λ),
N
N →∞
λnon-class (SO(N ), Sp(n); β)
1
lim sup 1
≤ max(1, λ).
N
2
N →∞

lim sup

3

(12)


(d) Sharp rational Sp(n) crossing threshold. For every λ > 43 , non-class modes strictly dominate
the full spectral gap of Sp(n) for all sufficiently large n:
non-class
λfull
(Sp(n); λn),
1 (Sp(n); λn) = λ1

lim sup
n→∞

λ
λfull
1 (Sp(n); λn)
≤ p
< 1.
class
λ1 (Sp(n); λn)
2 λ(λ − 1)
(13)

Theorem 1.2 (Complete exact spectrum of the nonlocal GWW Daleckii–Krein adjoint operator).
For smooth functions g ∈ C ∞ (S 1 ) and traceless matrix-functional non-class observables Fg (U ) :=
g(U )
g(U ) − Tr N
IN , the planar Dirichlet quotient on U(N )/SU(N ) is governed by the positive selfadjoint nonlocal operator Kλ on L2 (supp ρλ , ρλ dθ) given by
⟨g, Kλ g⟩L2 (ρλ ) =

|g(θ) − g(φ)|2

ZZ

4 sin2 θ−φ
2

ρλ (θ)ρλ (φ) dθ dφ,


(14)


(Kλ g)(θ) = 2π |Dθ |(ρλ g)(θ) − g(θ)(|Dθ |ρλ )(θ) ,
where |Dθ |eikθ = |k|eikθ is the circular Dirichlet-to-Neumann operator (and on SO(N )/Sp(n),
restricted to odd or even g, the planar operator is 12 Kλ ). On L2 (supp ρλ , ρλ dθ) ⊖ C1, Kλ is
explicitly diagonalizable across all coupling regimes:
(a) Strong coupling (λ ∈ [0, 1)). Kλ has pure discrete spectrum
p

µk (λ) = 1 + (k − 1) 1 − λ2 ,

k = 1, 2, 3, . . .

with complete orthogonal eigenbasis gk± (θ) =
√
1 − 1 − λ2
∈ [0, 1).
λ

(each of multiplicity 2),

(15)

e±iθ w(e±iθ )k−1
z+r
, where w(z) =
and r =
1 + λ cos θ
1 + rz

(b) Criticality (λ = 1). On L2 (S 1 , ρ1 dθ) ⊖ C1, K1 has a simple threshold eigenvalue µ = 1 with
normalized odd eigenfunction g0 (θ) = tan 2θ (∥g0 ∥L2 (ρ1 ) = 1), and on L2 (ρ1 )⊖span{1, tan 2θ }
it is unitarily equivalent to multiplication by 1 + ξ on L2 ((0, ∞), dξ) ⊕ L2 ((0, ∞), dξ) (pure
absolutely continuous spectrum [1, ∞) of uniform multiplicity 2, with generalized Cayley plane±iθ
tan(θ/2))
wave eigenfunctions gξ± (θ) = e exp(±iξ
, ξ > 0). In particular, K1 retains a strictly
1+cos θ
positive non-class mass gap µmin (1) = 1, and the odd Cayley mode tan 2θ connects the strongcoupling and weak-coupling ground states continuously across λ = 1.
√
√
(c) Weak coupling
(λ
>
1).
Let
a
:=
(
λ
−
λ − 1)2 ∈ (0, 1) and pass to the Cayley coordinate
√
y = cos φ = λ − 1 tan 2θ ∈ [−1, 1]. Then Kλ has pure simple discrete spectrum
q

µk (λ) = λ + (k − 1) λ(λ − 1),

k = 1, 2, 3, . . .

(simple, parity (−1)k ),

(16)

with complete orthogonal eigenbasis of exact degree-k Cayley–Chebyshev polynomials
Im ei(k−3)φ (e2iφ + a)2
Gk (y) = Uk (y) + 2a Uk−2 (y) + a Uk−4 (y) =
,
sin φ


2

(17)

where Um (cos φ) = sin((m+1)φ)
are Chebyshev polynomials of the second kind (U−1 = 0, U−m =
sin φ
−Um−2 ).
(d) Planar matrix-functional Casimir-ordering inversion on Sp(n). On Sp(n), odd functions
g(−θ) = −g(θ) span matrix-functional observables in adj (C2 (adj) = 2n + 2), while even
traceless functions span matrix-functional observables in Λ20 (C2 (Λ20 ) = 2n). Within this
planar matrix-functional variational family, for every λ > 1 the lowest
p odd adj eigenvalue
λ
2 eigenvalue µSp = 1 (λ +
µSp
=
lies
strictly
below
the
lowest
even
Λ
λ(λ − 1)) (reversing
0
1
2
2
2
Sp
2
the Haar Casimir hierarchy C2 (Λ0 ) < C2 (adj)), and µ2 strictly exceeds the Sp(n) class gap
p
λ(λ − 1) for every λ > 1.
4


Theorem 1.3 (Unconditional arc-localized weak-coupling linear lower bounds). For every λ ≥ 2,
the full non-class spectral gap grows linearly in λN across the four exact free-fermion families
U(N ), SO(2n), SO(2n + 1), Sp(n):
λ2
λnon-class (U(N ); λN )
λnon-class (U(N ); λN )
≤ lim inf 1
≤ lim sup 1
≤ λ,
N →∞
8(λ − 1)
N
N
N →∞
λ2
λnon-class (GN ; β)
λnon-class (GN ; β)
λ
≤ lim inf 1
≤ lim sup 1
≤ ,
N →∞
16(λ − 1)
N
N
2
N →∞

(18)
(19)

where (19) holds for every GN ∈ {SO(2n), SO(2n + 1), Sp(n)}. In particular, λ1non-class (GN , β) =
λ
Θ(λN ) unconditionally for λ ≥ 2, with lower-to-upper ratio 8(λ−1)
→ 81 as λ → ∞. On SU(N ),
2

λ
the same lower bound 8(λ−1)
holds for any λ ≥ 2 satisfying lim inf N →∞ λclass
(SU(N ); λN )/N ≥
1
λ2
1
8(λ−1) − 2 .

Theorem 1.4 (Exact free-fermion QES solution, Jacobi dual, and Θ(N 2 ) super-gap of
L2std (SO(2n + 1))). Let Bn = SO(2n + 1) (N = 2n + 1, n ≥ 1) with Wilson coupling β ≥ 0, and
let L2std (Bn , µBn ,β ) denote the Ad(Bn )-isotypic subspace transforming in the vector representation
std ∼
= R2n+1 .
(a) Exact free-fermion decoupling and (n−1)-dimensional QES structure. The restricted generator
−2LBn ,β L2 is unitarily equivalent to n non-interacting fermions governed by the one-body
std
operator
1
2
2
2
(20)
hstd
2β,2n (θ) = −∂θ + β sin θ − 2βn cos θ +
2 sin2 (θ/2)
on L2even,antiper (S 1 ) (even, 2π-antiperiodic functions), minus the class ground-state energy
2

EGS (Bn , β) = n(4n12−1) + βn. The (n − 1)-dimensional subspace


std
:= span eβ cos θ sin2
Vn−1

θ
θ
cos (cos θ)d : 0 ≤ d ≤ n − 2
2
2


is strictly invariant under hstd
2β,2n (a quasi-exactly solvable sector in the sense of Turbiner [11]),
1
with exact trace cancellation Tr(hstd
2β,2n V std ) − EGS (Bn , β) = −β − 4 , yielding for every n ≥ 1
n−1

and β ≥ 0:


λmin −LBn ,β L2

std


1
1
En−1 hstd
−
β
−
.
2β,2n
2
4

=

(21)

(b) Exact Dn−1 Jacobi dual and Liouville super-gap. The (n−1)-th derivative Dn−1 = (d/dx)n−1
std ⊥
(x = cos θ) intertwines hstd
2β,2n on (Vn−1 ) with the self-adjoint Jacobi–Schrödinger operator
std on L2 ([−1, 1], W (x) dx), W (x) = (1 − x)n+1/2 (1 + x)n−1/2 , defined by
Jn,β
n
n

1
n(n + 1) β 2
1
d
std
Jn,β
R = −
(1 − x2 )Wn (x)R′ (x) +
+ (1 − x2 ) − β x +
2Wn (x) dx
2
2
2
"


#

R(x),

(22)
std ) identically for all n ≥ 1 and β ≥ 0 (recovering
so that λmin (−LBn ,β L2 ) = λmin (Jn,β
std

std (θ)
at β = 0). Transforming to Liouville normal form − 12 ∂θ2 + Un,β
C2 (Λn (R2n+1 )) = n(n+1)
2

on (0, π) gives the exact non-asymptotic (non-sharp, cf. n(n+1)
at β = 0) lower bound
2


λmin −LBn ,β L2

std

≥

n(n − 1) 1
N − 2 (n − 1)2
N −2
+ =
+
>
2
4
4
2
4

(∀ n ≥ 2, ∀ β ≥ 0),

and the exact quadratic large-n scaling law with a second-order transition at λ = 1:


lim

n→∞


λmin −LBn ,λn L2

std

n2
5

=


2

1 + λ ,

0 ≤ λ ≤ 1,




λ ≥ 1.

2

λ,

(23)

(24)


Table 1: Global large-N spectral gap phase diagram of single-plaquette GWW diffusions (normalized by N , with β = λN on U/SU and β = λn = λ2 N + O(1) on SO/Sp).
Group (N )
U(N ), SU(N )
SO(2n) (Dn )
SO(2n + 1) (Bn )
Sp(n) (Cn )

λclass
/N (λ < 1)
1
√
1 − λ2
√
1
2
2 1−λ
√
1
2
1
−
λ
2
√
1
2
1
−
λ
2

λclass
/N (λ > 1)
1

Global floor

Floor (λ ≥ 2)

Ceiling (Thm. 1.1)

Dominance windows

λ(λ − 1)

1
2
1
4

λ2 *
8(λ−1)
λ2
16(λ−1)
λ2
16(λ−1)
λ2
16(λ−1)

max(1, λ)

Class: ( 23 , 1+2 2 )

1
2 max(1, λ)
1
2 max(1, λ)
1
2 max(1, λ)

Class: ( 23 , 1+2 2 )

p

1
2 λ(λ − 1)
p
1
2 λ(λ − 1)

p

p

λ(λ − 1)

1
4 (Thm. 1.4)
1
4

√

√

√

√

√

√

Class: ( 23 , 1+2 2 )

√

√

Cl.: ( 23 , 2+4 5 ); N-cl.: ( 43 , ∞)

λ2
* Unconditional on U(N ); on SU(N ), conditional on lim inf λclass (SU(N ); λN )/N ≥
− 12 .
1
8(λ−1)

(c) Doubling of the Bn non-class floor and restoration of Bn /Dn universality. For every finite
n ≥ 2 and every β ≥ 0, every active non-class sector of SO(2n + 1) obeys λnon-class
(SO(2n +
1
2n−1
N −2
N −1
1), β) ≥ C2 (adj)
=
=
(double
the
naive
std
Casimir
bound
).
In
the
large-N
4
4
4
8
√

√

limit, this restores the exact universal SO(N ) class-dominance critical window λ ∈ ( 23 , 1+2 2 )
across both SO(2n) and SO(2n + 1).
Table 1 summarizes the global spectral-gap phase diagram across all five classical groups.

2

Lie-Group Geometry, Free-Fermion Class Sector, and Preliminaries

2.1

Conjugation decomposition and radial–orbital Laplacian

Let T ⊂ GN be the standard diagonal maximal torus with eigenangle coordinates θ = (θ1 , . . . , θr )
P
+
(r = N for U(N ), r = N − 1 with N
a=1 θa ≡ 0 for SU(N ), and r = n for Bn , Cn , Dn ), and let R
denote the positive roots of (g, t):
• U(N ), SU(N ): R+ = {ea − eb : 1 ≤ a < b ≤ N };
• Dn = SO(2n): R+ = {ea ± eb : 1 ≤ a < b ≤ n};
• Bn = SO(2n + 1): R+ = {ea ± eb : 1 ≤ a < b ≤ n} ∪ {ea : 1 ≤ a ≤ n};
• Cn = Sp(n): R+ = {ea ± eb : 1 ≤ a < b ≤ n} ∪ {2ea : 1 ≤ a ≤ n}.
(1)

(2)

For each root α ∈ R+ , let {Eα , Eα } be a ⟨·, ·⟩HS -orthonormal basis of the real root plane gα ⊂ g,
so that Ad(D(θ)) acts on gα as a rotation by angle α(θ). On the regular locus U = V D(θ)V −1
(V ∈ GN /T ), the bi-invariant Laplacian splits orthogonally into radial and orbital parts:
−∆GN = −∆rad
G +

α∈R
d
where (RE f )(V ) := ds

s=0


1
2
2
−(R
,
(1) ) − (R (2) )
Eα
Eα
4 sin2 (α(θ)/2)
+

X

(25)

f (V esE ) denotes the right-invariant (body-frame) derivation along V ∈

GN . Indeed, writing D(θ)esE = esY D(θ)e−sY + O(s2 ) for E ∈ gα gives (Ad(D(θ)−1 ) − I)Y = E,
whose inverse scales norms by |e−iα(θ) − 1|−1 = (2| sin(α(θ)/2)|)−1 . The radial part of −LG,β is
PN
rad
2
−Lclass
a=1 ∂θa on U(N ) and
G,β = −∆G − ⟨∇(β Re Tr), ∇·⟩HS , with leading differential part −
P
− 12 na=1 ∂θ2a on Bn , Cn , Dn (since each ⟨·, ·⟩HS -orthonormal Cartan generator Ha rotates its 2 × 2
√
block by angle θa = s/ 2).
By Peter–Weyl and Ad(G)-invariance of µG,β , L2 (GN , µG,β ) decomposes orthogonally into
Ad(G)-isotypic components L2τ (GN , µG,β ). For any f ∈ L2τ , evaluating f (tDt−1 ) = f (D) for
t ∈ T forces f (D) ∈ VτT ; hence L2τ ̸= {0} if and only if VτT ̸= {0} (equivalently, τ lies in the
P
root lattice). Under ⟨·, ·⟩HS , the quadratic Casimir C2 (τ ) := − α dτ (Eα )2 takes the minimal
nontrivial root-lattice values:
6


• U(N ), SU(N ): ρmin = adj, C2 (adj) = 2N ;
• Dn = SO(2n) (n ≥ 2): ρmin = adj = Λ2 (R2n ), C2 (adj) = 2n − 2 = N − 2;
• Bn = SO(2n + 1) (n ≥ 2): τ = std has C2 (std) = n = N 2−1 , while the next lowest is
adj = Λ2 (R2n+1 ) with C2 (adj) = 2n − 1 = N − 2 (followed by Sym20 with C2 = 2n + 1 = N );
• Cn = Sp(n) (n ≥ 2): ρmin = Λ20 (highest weight (1, 1, 0, . . . , 0)) with C2 (Λ20 ) = 2n = N ,
followed by adj (highest weight (2, 0, . . . , 0)) with C2 (adj) = 2n + 2 = N + 2.
Since 4 sin2 (α(θ)/2) ≤ 4 everywhere on T , (25) immediately yields the global orbital floor
λnon-class
(GN , β) ≥ 41 C2 (ρmin ) ( N2 on U/SU, N 4−2 on SO(2n), N4 on Sp(n), and naively N 8−1 on
1
SO(2n + 1) before Theorem 1.4 eliminates std).

2.2

Self-contained free-fermion class sector: exact tridiagonal/Dn reduction
and rigorous class gaps

To ensure that Theorems 1.1(d), 1.3, and 1.4(c) rest on completely rigorous, zero-WKB classsector asymptotics across both strong (λ ∈ [0, 1)) and weak (λ > 1) coupling, we establish the
exact free-fermion reduction, an exact finite-N tridiagonal / Dn -Liouville splitting (yielding a
new finite-N U(N ) ↔ SO(N + 1) class-gap identity), and the complete strong- and weak-coupling
class-gap limits across all four free-fermion families U(N ), Dn , Bn , Cn .
Proposition 2.1 (Free-fermion class-sector reduction, exact U(N ) ↔ SO(N + 1) identity, and
rigorous class gaps).
(a) For U(N ) with β = λN , conjugating −Lclass
U(N ),β by
u(θ) = log

Y

2 sin

a<b

N
θa − θb
βX
cos θa
+
2
2 a=1
2

2
1
yields N non-interacting fermions governed by hU(N ) = −∂θ2 + β4 sin2 θ − βN
2 cos θ on L (S )
(periodic for odd N , antiperiodic for even N ).

(b) For G ∈ {Dn , Bn , Cn } with Wilson density ∝ e2β
∆Dn (θ) =

Y

(cos θa − cos θb ),

Pn

∆Bn (θ) = ∆Dn (θ)

cos θa

n
Y
a=1

a<b

conjugating −2Lclass
G,β by u(θ) = log |∆G (θ)| + β
dimensional fermions:
−u
eu (−2Lclass
=
G,β )e

a=1

n 
X

sin

∆G (θ)2 dθ, where

θa
,
2

a=1 cos θa

Pn

∆Cn (θ) = ∆Dn (θ)

n
Y

sin θa ,

a=1

yields n non-interacting one-


−∂θ2a + β 2 sin2 θa − 2β(n + sG ) cos θa − EGS (G, β),

(26)

a=1

with exact shifts sDn = − 12 , sBn = 0, sCn = + 21 , acting on n-fermion Slater determinants of
even 2π-periodic (Dn ), odd 2π-antiperiodic (Bn ), and odd 2π-periodic (Cn ) functions on [0, π],
2
with exact ground-state energies EGS (Dn , β) = n(n−1)(2n−1)
, EGS (Bn , β) = n(4n12−1) + βn, and
6
EGS (Cn , β) = n(n+1)(2n+1)
.
6
(c) Exact finite-N tridiagonal/Dn -Liouville splitting and U(N ) ↔ SO(N + 1) identity. For every
G ∈ {Cn , Dn , Bn }, n ≥ 1, and β ≥ 0, the top occupied level En−1 (hG ) equals the maximal
G ) of an explicit n × n real symmetric tridiagonal matrix T G , and the
eigenvalue λmax (Tin
in

7


G (θ)) on
lowest unoccupied level En (hG ) equals the ground-state eigenvalue λmin (−∂θ2 + Uout
2
L ((0, π), dθ) with exact Liouville potentials

n(n + 1)
+ β 2 sin2 θ − β cos θ,
sin2 θ
n2 + n cos θ
Bn
Uout
(θ) =
+ β 2 sin2 θ.
sin2 θ

Dn
Uout
(θ) =

Cn
Uout
(θ) =

n(n − 1)
+ β 2 sin2 θ + β cos θ,
sin2 θ
(27)

Moreover, for every finite N ≥ 1 and every β ≥ 0,
λclass
U(N ); 2β
1


≡ 2 λclass
SO(N + 1); β .
1


(28)

(d) Exact strong- and weak-coupling class-gap limits. Across all four free-fermion families,
(√
1 − λ2 ,
λ ∈ [0, 1),
λclass
(U(N ); λN )
1
= p
lim
(29)
N →∞
N
λ(λ − 1), λ > 1,
( √
1
1 − λ2 ,
λ ∈ [0, 1),
λclass
λclass
(SO(2n + 1); λn)
(SO(2n); λn)
1
1
= lim
= 21 p
(30)
lim
n→∞
n→∞
2n
2n + 1
2 λ(λ − 1), λ > 1,
( √
1
2
λ ∈ [0, 1),
λclass
(Sp(n);
λn)
2 1−λ ,
lim 1
= p
(31)
n→∞
2n
λ(λ − 1), λ > 1.
Proof. For part (a), the conjugation eu (−∆rad − 2∇u · ∇)e−u = a (−∂θ2a + u′′a + (u′a )2 ) evaluates
P
P
b
(sin θa − sin θb ) = a<b (cos θa + cos θb ) = (N −
the Vandermonde cross-term via a<b cot θa −θ
2
P
1) a cos θa ; combining − β2 (N − 1) cos θa with − β2 cos θa from u′′a gives − βN
2 cos θa .
P
P
2 θ −sin2 θ
a
b
For part (b), the cross-term of log ∆Dn with β a cos θa simplifies via a<b sin
cos θa −cos θb =
P
−(n − 1) a cos θa , giving −2β(n − 1) cos θa . Adding −β cos θa from u′′a yields −2β(n − 21 ) cos θa
Q
(sDn = − 12 ). For Bn , the short-root factor a sin θ2a adds 2 · 21 cot θ2a (−β sin θa ) = −β(1 + cos θa ),
shifting the cosine coefficient to −2βn (sBn = 0) and adding −βn to the constant (equivalently
Q
+βn in EGS (Bn , β)). For Cn , the long-root factor a sin θa adds 2 cot θa (−β sin θa ) = −2β cos θa ,
shifting the cosine coefficient to −2β(n + 21 ) (sCn = + 12 ).
For part (c), let G ∈ {Cn , Dn , Bn } and write ψ(θ) = eβ cos θ wG (θ)P (cos θ) with wCn = sin θ,
wDn = 1, wBn = sin 2θ . Conjugating hG in x = cos θ yields the polynomial differential operator
2
2
2
G
G
G
G G G
LG
P = (x −1)D +(2β(x −1)+c1 x+c0 )D+(−2β(n−1)x+d0 ), where (c1 , c0 , d0 ) equals (3, 0, 1)
1
d
for Cn , (1, 0, 0) for Dn , and (2, 1, β + 4 ) for Bn . On monomials x , the leading xd+1 term 2β(d −
(n − 1))xd+1 vanishes at d = n − 1, so the n-dimensional subspace VnG := eβ cos θ wG (θ)Pn−1 (cos θ)
is strictly hG -invariant. Every nonzero ψ ∈ VnG has at most n − 1 zeros in (0, π); by Sturm
oscillation, VnG = span{ψ0 , . . . , ψn−1 }, so En−1 (hG ) = λmax (hG |VnG ). Writing hG (eβ cos θ f ) =
eβ cos θ (−f ′′ + 2β sin θ f ′ + β(1 − 2n − 2sG ) cos θ f ) in the trigonometric bases fk (θ) = sin((k + 1)θ)
(Cn ), cos(kθ) (Dn ), sin((k + 12 )θ) (Bn ) (0 ≤ k ≤ n − 1) yields an exact tridiagonal matrix with
strictly positive off-diagonal products Mk+1,k Mk,k+1 > 0, hence diagonally similar to the real
G with entries:
symmetric tridiagonal matrix Tin
P

• Cn : ak = (k + 1)2 , bk = β (n − 1 − k)(n + k + 2) (0 ≤ k ≤ n − 2);
p

• Dn : ak = k 2 , b0 = β 2n(n − 1), bk = β (n − 1 − k)(n + k) (1 ≤ k ≤ n − 2);
p

p

1
θ
θ
1 2
• Bp
n : a0 = 4 + βn (folding sin(− 2 ) = − sin 2 ), ak = (k + 2 ) (k ≥ 1), and bk =
β (n − 1 − k)(n + k + 1) (0 ≤ k ≤ n − 2).

Meanwhile,
applying Dn = (d/dx)n to LG
P via the Leibniz rule has identically vanishing obstruction
n
G
G
2 (4β) + n(−2β(n − 1)) ≡ 0 in all three families, intertwining LP with Lout , which under Q =
−βx
G
2
e
R becomes a self-adjoint Jacobi–Schrödinger operator Jout on L ([−1, 1], (1−x)αG (1+x)γG dx)
with (αG , γG ) = (n + 21 , n + 21 ) (Cn ), (n − 12 , n − 21 ) (Dn ), and (n + 12 , n − 12 ) (Bn ). By the exact
8


Frobenius entire-function, Fredholm-alternative, and Sturm-simplicity argument proved in full
G
in Section 6 (the indicial exponents of LG
P and Jout at x = ±1 force all eigenfunctions to be
G ) = {E (h ) : j ≥ n} identically. Transforming J G to Liouville normal form
entire), spec(Jout
j G
out
via SG (θ) = sinαG +1/2 2θ cosγG +1/2 2θ produces the exact potentials (27), so En (hG ) = λmin (−∂θ2 +
G (θ)).
Uout
To prove the exact finite-N identity (28), observe that hU(N ) at coupling 2β is −∂θ2 +β 2 sin2 θ −
βN cos θ on S 1 , which commutes with θ 7→ −θ:
• If N = 2n is even (antiperiodic on S 1 ), hU(2n) splits into odd (hBn ) and even (hBneven , w =
B even

cos 2θ ) sectors, each with n occupied states. The Dn intertwiner for Bneven gives Uoutn (θ) =
Bn
n2 −n cos θ
+ β 2 sin2 θ = Uout
(π − θ), so Eneven ≡ Enodd identically. On the inner blocks, folding
sin2 θ
B even

Bn
even ≤ E odd by Weyl monotonicity.
cos(− 2θ ) = + cos 2θ gives Tin
− Tin n = 2βn e0 eT0 ≥ 0, so En−1
n−1
class
even
odd
even
odd ) = E (h
Hence λ1 (U(2n); 2β) = min(En , En ) − max(En−1 , En−1
n Bn ) − En−1 (hBn ) =
class
2λ1 (SO(2n + 1); β).

• If N = 2n + 1 is odd (periodic on S 1 ), hU(2n+1) splits into even (hDn+1 , n + 1 occupied states)
D
Cn
and odd (hCn , n occupied states) sectors. By (27), Uout
(θ) = Uoutn+1 (π − θ), so En+1 (hDn+1 ) ≡
D
Cn
En (hCn ) identically. Moreover, Tin
is the trailing n × n principal submatrix of Tin n+1 (indices
1 ≤ j ≤ n), so Cauchy interlacing gives En−1 (hCn ) ≤ En (hDn+1 ), yielding λclass
(U(2n +
1
1); 2β) = En+1 (hDn+1 ) − En (hDn+1 ) = 2λclass
(SO(2n
+
2);
β).
1
This establishes (28) for all N ≥ 1 and β ≥ 0.
For part (d), fix β = λn with λ > 0, λ ̸= 1 (at λ = 0, En − En−1 = 2n + 2sG directly). Both
G ) and M G − E
G
G
En (hG ) = λmin (Hout
n−1 (hG ) = λmin (M0 I − Tin ) are ground states of single-well
0
harmonic oscillators, yielding elementary two-sided O(n) bounds without WKB or tunnelling.
G (θ) = n2 V (θ)+nV G (θ) with V (θ) = sin−2 θ+λ2 sin2 θ.
Outer ground state En (hG ). Write Uout
0
0
1
• For λ ∈ (0, 1), V0 has a unique global minimum at θ∗ = π2 with V0 ( π2 ) = 1 + λ2 , V0′′ ( π2 ) = 2(1 −
1

√

2

2

λ2 ), and V1G ( π2 ) = 2sG . Testing with a smooth Gaussian wavepacket χ(θ)e− 2 1−λ n(θ−π/2)
gives the upper bound, while a two-term IMS partition χ21 + χ22 = 1 (χ1 = 1 on |θ − π2 | ≤ δ/2,
supported on |θ − π2 | ≤ δ, error |χ′1 |2 + |χ′2 |2 ≤ Cδ −2 = O(1)) combined with the exact 1D
√
√
π 2
′′ π
2
harmonic-oscillator ground state λmin (−∂θ2 + 1−ε
1 − ε 1 − λ2 n and
2 V0 ( 2 )n (θ − 2 ) ) =
letting n → ∞ then ε ↓ 0 yields
En (hG ) = (1 + λ2 )n2 + 2sG +

p

1 − λ2 n + o(n)


(λ ∈ (0, 1)).

• For λ > 1, V0 attains its global minimum 2λ at θ1 = arcsin(λ−1/2 ) ∈ (0, π2 ) and θ2 = π − θ1 ∈
q

( π2 , π), both with V0′′ (θ1,2 ) = 8λ(λ − 1) (zero-point energy 12 V0′′ (θ1,2 ) n = 2n λ(λ − 1)).
p
p
Evaluating V1G at θ1 (cos θ1 = + 1 − 1/λ)
vs.
θ
(cos
θ
=
−
1 − 1/λ) breaks the degeneracy
2
2
p
at order n: minj∈{1,2} V1G (θj ) = 2sG λ − λ(λ − 1) (attained strictly at θ1 for Cn and at θ2 for
Dn , Bn ). A three-term IMS partition around θ1 , θ2 , and the exterior (error O(δ −2 ) = O(1))
plus a Gaussian test function at the lower well yields
En (hG ) = 2λn2 + 2sG λ +

q

λ(λ − 1) n + o(n)


p

(λ > 1).

G ). Set M G := (1 + λ2 )n2 + 2s n for λ ∈ (0, 1) and
Inner top state En−1 (hG ) = λmax (Tin
G
0
G
2
G v⟩ identically as the discrete Schrödinger
M0 := 2λn + 2sG λn for λ > 1. Rewrite M0G − ⟨v, Tin

form

QG
n (w) =

X
k∈IG

b̃k (wk+1 −wk )2 +

X

WkG := M0G − ãk + b̃k + b̃k−1 ,

WkG wk2 ,


k∈JG

using the exact isometric unfoldings:
9

∥w∥ℓ2 (JG ) = 1,


2
• Cn : JCq
n = {0, . . . , n − 1}, wk = vk with Dirichlet boundary w−1 = wn = 0, ãk = (k + 1) ,

b̃k = β (n + 21 )2 − (k + 32 )2 (−1 ≤ k ≤ n − 2), b̃n−1 = 0;

• Dn : JDn = {−(n − 1), . . . , n − 1}, symmetric folding w0 = v0 , w±k = √12 vk (1 ≤ k ≤ n − 1),
q

w±n = 0, ãk = k 2 , b̃k = β (n − 12 )2 − (k + 12 )2 (−(n − 1) ≤ k ≤ n − 2), b̃n−1 = b̃−n = 0
√
(absorbing 2 identically);
• Bn : JBn = {−n, . . . , n − 1}, symmetric folding about − 21 via wk = w−1−k = √12 vk (0 ≤

k ≤ n − 1), wn = w−n−1 = 0, ãk = (k + 21 )2 , b̃k = β n2 − (k + 1)2 (−n ≤ k ≤ n − 2),
b̃n−1 = b̃−n−1 = 0 (since w−1 = w0 , the bond (w0 −w−1 )2 = 0 vanishes and 2b̃−1 w0 w−1 = βnv02
absorbs a0 = 41 + βn identically).
√
Let f (u) := u2 + 2λ 1 − u2 on u ∈ [0, 1]. We verify the explicit global potential lower bound and
exact O(n) cancellations in both phases:
√
(i) Strong coupling (λ √
∈ (0, 1)). On all of [0, 1], (1 + λ2 ) − f (u) = ( 1 − u2 − λ)2 ≥ 0 vanishes
uniquely at u∗ = 1 − λ2 ∈ (0, 1) (k∗ := u∗ n). Setting b̃n−1 = 0 at the boundary only
G , so for any fixed δ ∈ (0, 1 min(u , 1 − u )) there is c > 0 such that W G ≥
increases Wn−1
∗
∗
δ
k
2
2
cδ n − O(n) uniformly for all |k − k∗ | ≥ 2δ n (including the degenerate-hopping edge k ≈ n).
√
On the core |k − k∗ | ≤ δn, expanding b̃k + b̃k−1 around n2 − k 2 = λn + O(|k − k∗ |) (where
√ β
= 1 + O(|k − k∗ |/n)) displays the exact 2sG n cancellation in each family:
n2 −k2
p

√
Cn : ãk + b̃k + b̃k−1 = n2 f (k/n) + 2k + β(n−2k)
+ O(1) = n2 f (k/n) + n + O(|k − k∗ | + 1),
n2 −k2

Dn : ãk + b̃k + b̃k−1 = n2 f (k/n) − √nβn
+ O(1) = n2 f (k/n) − n + O(|k − k∗ | + 1),
2 −k 2
+ O(1) = n2 f (k/n) + O(|k − k∗ | + 1).
Bn : ãk + b̃k + b̃k−1 = n2 f (k/n) + k − √nβk
2 −k 2
C2

2

Since f ′′ (u∗ ) = −2 1−λ
and C1 |k − k∗ | ≤ ε(k − k∗ )2 + 4ε1 , for any ε ∈ (0, 12 ) choosing δ = δ(ε)
λ2
small enough yields uniformly on |k − k∗ | ≤ δn:
WkG ≥ γε (k − k∗ )2 − Cε ,

b̃k ≥ αε ,
√
2
√
with γε := (1 − ε) 1−λ
and αε := (1 − ε)λ2 n2 (note αγ = n 1 − λ2 ).
λ2
(ii) Weak coupling (λ > 1). On all of [0, 1], 2λ − f (u) = u2 1+√2λ
− 1 ≥ (λ − 1)u2 vanishes
1−u2


uniquely at u = 0, so WkG ≥ cδ n2 − O(n) uniformly on |k| ≥ 2δ n (including k ≈ n). On the
core |k| ≤ δn, expanding b̃k + b̃k−1 around k = 0 cancels 2λn2 + 2sG λn identically in every
family:
Cn : ãk + b̃k + b̃k−1 = 2λn2 + λn − (λ − 1)k 2 + O(|k| + k 4 /n2 ),
Dn : ãk + b̃k + b̃k−1 = 2λn2 − λn − (λ − 1)k 2 + O(|k| + k 4 /n2 ),
Bn : ãk + b̃k + b̃k−1 = 2λn2 − (λ − 1) k + 21

2

+ O(|k| + k 4 /n2 ).

Thus on |k| ≤ δn, WkG ≥ γε (k−s0 )2 −Cε and b̃k ≥pαε with γε := (1−ε)(λ−1), αε := (1−ε)λn2 ,
√
and s0 = 0 (Cn , Dn ) or − 21 (Bn ) (here αγ = n λ(λ − 1)).
To complete the quantified lower bound on QG
n (w) with uniform constant hopping αε on the
core, introduce a smooth cutoff χ21 +χ22 = 1 with χ1 ≡ 1 on |k −k∗ | ≤ 2δ n and supp χ1 ⊂ {|k −k∗ | ≤
δn} (where k∗ = s0 for λ > 1; for Dn , Bn at λ ∈ (0, 1), use symmetric cutoffs around ±k∗ ). The
exact discrete IMS identity
G
G
QG
n (w) = Qn (χ1 w) + Qn (χ2 w) −

2 X
X
r=1 k

10

2

b̃k χr (k + 1) − χr (k) wk wk+1


has localization error at most 2λn2 · C 2 (δn)−2 ∥w∥2ℓ2 = Oδ (1). On the exterior piece w(2) = χ2 w,
(2)
2
(2) 2
dropping the non-negative kinetic sum gives QG
n (w ) ≥ (cδ n − O(n))∥w ∥ℓ2 . On the core piece
(1)
w = χ1 w, bounding b̃k ≥ αε pointwise removes all spatial variation of the hopping:
(1)
QG
n (w ) ≥ αε

(1)

(1)

(wk+1 − wk )2 + γε

X
k

(1)

(k − k∗ )2 (wk )2 − Cε ∥w(1) ∥2ℓ2 .

X
k

e ∈ H 1 (R) be the piecewise-linear interpolant of w(1) (extended by 0 outside JG ). Direct
Let w
P
(1)
(1)
e ′ ∥2L2 = k (wk+1 − wk )2 , ∥w∥
e 2L2 = ∥w(1) ∥2ℓ2 −
integration on each unit interval [k, k + 1] gives ∥w
R k+1 2
(1)
(1)
1 e′ 2
2
2
−1
e ≤ 12 ((wk )2 + (wk+1 )2 ))
w
6 ∥w ∥L2 , and (via (s − k∗ ) ≤ (1 + ε)(k − k∗ ) + (1 + ε ) and k
Z
R

e 2 ds ≤ (1 + ε)
(s − k∗ )2 w(s)

X

(1)

(k − k∗ )2 (wk )2 + (1 + ε−1 )∥w(1) ∥2ℓ2 .

k

q
√
γε
Set γeε := 1+ε
and define E∗ ∈ (0, αε ) by E∗ = κG (αε − E6∗ )γeε = κG αε γeε (1 − O(n−1 )), where
κG = 1 on unconstrained R (all groups at λ < 1, and Dn , Bn at λ > 1) and κCn = 3 at λ > 1 (where
e
e in the odd subspace of L2 (R), whose lowest
w(−1)
= 0, so odd reflection aboutqs = −1 places w
e ′ ∥22 = (αε − E6∗ )∥w
e ′ ∥22 + E6∗ ∥w
e ′ ∥22
harmonic-oscillator eigenvalue is 3 (αε − E6∗ )γeε ). Splitting αε ∥w
absorbs the piecewise-linear norm defect identically:

E∗ ′ 2
e ∥L2 = E∗ ∥w(1) ∥2ℓ2 .
∥w
6
R
√
G ) ≥ E − C ′ , giving lim inf
G
G
Hence λmin (M0G I − Tin
≥ κG αγ/n upon
∗
n→∞ λmin (M0 I − Tin )/n
ε
√
− 1 γ/α(k−k∗ )2
letting n → ∞ then ε ↓ 0. Testing QG
(resp. first
n√with a sampled Gaussian wk ∝ e 2
eε
e ′ ∥2L2 + γ
αε ∥w

Z

e 2 ds ≥ E∗ ∥w∥
e 2L2 +
(s − k∗ )2 w(s)

1

2

odd Hermite function wk ∝ (k +1)e− 2 γ/α(k+1) for Cn at λ > 1) gives the matching upper bound
G )/n ≤ κ √αγ/n. Subtracting E
lim supn→∞ λmin (M0G I − Tin
n−1 (hG ) from En (hG ) and dividing
G
by 2 establishes (30) and (31) for all λ ∈ [0, 1) and λ > 1. Finally, (29) follows immediately
from (28) and (30) (since 2⌊(NλN
+1)/2⌋ → λ).

2.3

Weak-coupling arc confinement and exact SU(N ) Schur-positivity transfer

Lemma 2.2 (Weak-coupling arc confinement across all five families). Fix λ > 1 with
θc = 2 arcsin(λ−1/2 ) ∈ (0, π), and fix any η ∈ (0, π − θc ). For each classical group GN ∈
{U(N ), SU(N ), SO(2n), SO(2n + 1), Sp(n)} with β as in (4), there exist constants C, cη > 0
depending only on (λ, η) such that
pGN (η) := µGN ,β


max |θa | > θc + η

1≤a≤r

Moreover, the empirical spectral measure νN = N1
in (5) for all λ ≥ 0.


≤ Ce−cη N .

(32)

PN

a=1 δθa converges weakly in probability to ρλ

Proof. We give a self-contained proof of the exponential arc-confinement bound (32) across all
five classical families via the Christoffel–Darboux reproducing kernel and the subharmonic maximum principle on [−1, 1], avoiding any external hard-edge circular ensemble citation (only weak
empirical convergence νN → ρλ on compact support is imported from the standard log-gas LDP).
Step 1: Dn = SO(2n), Bn = SO(2n + 1), and Cn = Sp(n) on [−1, 1]. Under the change of
variables xa = cos θa ∈ [−1, 1] (dx = − sin θ dθ), the Weyl–Wilson marginal of G ∈ {Dn , Bn , Cn }
with β = λn (λ > 1) is the determinantal orthogonal-polynomial ensemble on [−1, 1]n with joint
density
∝

Y

(xa − xb )

1≤a<b≤n

2

n
Y

a=1

11

e2λnxa wG (xa ) dxa ,


where wDn (x) = (1−x2 )−1/2 , wBn (x) = (1−x)1/2 (1+x)−1/2 , and wCn (x) = (1−x2 )1/2 . Notice that
wG ∈ L1 ([−1, 1]) for all three groups and, setting xc := cos θc = 1− λ2 ∈ (−1, 1), there is a constant

1 √
c0 = min 2√
, 1 + xc > 0 such that wG (x) ≥ c0 (1 − x)1/2 for all x ∈ [xc , 1]. By the Gram–
2
Andréief identity and Cauchy–Schwarz over an orthonormal polynomial basis {p0 , . . . , pn−1 } of
P
2 2λnx w (x) satisfies
L2 ([−1, 1], e2λnx wG (x) dx), the 1-body density KnG (x, x) = n−1
G
j=0 |pj (x)| e
KnG (x, x) =

sup

deg p≤n−1
√
∥p eλn· wG ∥L2 ([−1,1]) =1

|p(x)|2 e2λnx wG (x),

pGn (η) ≤

Z cos(θc +η)
−1

KnG (x, x) dx.

(33)
Push forward the even GWW equilibrium density 2ρλ (θ) dθ on [0, θc ] to [xc , 1] via x = cos θ:
λ
dµeq (x) =
π

s

x − xc
1
(x) dx,
1 − x [xc ,1]

Z 1
xc

dµeq (x) = 1.

Its Stieltjes transform on C \ [xc , 1] is the explicit algebraic function (principal branch ∼ 1 at ∞)
G(z) :=

dµeq (t)
= λ
xc z − t

Z 1

s

!

z − xc
−1 ,
z−1

(34)

as verified immediately from its asymptotics z1 + O(z −2 ) at ∞, integrability of (z − 1)−1/2 at
1, and boundary jump − π1 Im G(x + i0+ ) = πλ

q

x−xc
1−x 1(xc ,1) (x). Consequently, the logarithmic
1
d
µ
eq
potential U (z) := xc log |z−t| dµeq (t) satisfies dx U µeq (x) = − Re G(x + i0+ ) = λ on (xc , 1), so
q

d
c −x
U µeq (x)−λx ≡ Fλ is constant on [xc , 1]. On [−1, xc ), G(x) = λ x1−x
−1 , so dx
(U µeq (x)−λx) =
q
c −x
−λ x1−x
< 0, yielding

R1

U

µeq

e (x),
(x) − λx = Fλ + Ψ
λ

e (x) := λ
Ψ
λ

Z xc s
x

xc − t
dt > 0
1−t

(∀ x ∈ [−1, xc )),

(35)

q
R |θ| √
which coincides under x = cos θ with Ψλ (θ) = 2 θc λ cos 2s λ sin2 2s − 1 ds > 0 and is strictly
decreasing on [−1, xc ).
√
Now fix any polynomial p of degree ≤ n − 1 with ∥p eλn· wG ∥L2 ([−1,1]) = 1, and set q(z) :=
p(z)eλnz and Mn := maxt∈[xc ,1] |q(t)| = |q(t0 )| (t0 ∈ [xc , 1]). The function v(z) := n1 log |p(z)| +
U µeq (z) is subharmonic on C \ [xc , 1], continuous on C, satisfies v(z) ≤ − n1 log |z| + O(1) → −∞
as |z| → ∞ (since deg p ≤ n − 1), and obeys v(t) ≤ n1 log Mn + Fλ on [xc , 1]. By the subharmonic
b \ [xc , 1],
maximum principle on C

|p(z)| enU

µeq

(z)

≤ Mn enFλ

(∀ z ∈ C).

(36)

e λ (x)
Combining (36) with (35) immediately gives |q(x)| = |p(x)|eλnx ≤ Mn e−nΨ
for every x ∈
√
[−1, xc ). To bound Mn by ∥q wG ∥√2 = 1, note from (34) that on |w−t0 | ≤ 1 we have |∇U µeq (w)| =
|G(w)| ≤ C0 |w − 1|−1/2 (C0 = 2 3 λ). Integrating along any line segment γ(s) = t0 + s(z −
R |z−t0 |
µeq (z) − U µeq (t )| ≤ C
t0 ) (s ∈ [0, 1],√approaching
endpoints
via
+iε
↓
0)
gives
|U
|u −
0
0
0
p
−2 therefore yields
s0 |−1/2 du ≤ 2 2 C0 |z − t√
(36)
on
the
disk
|z
−
t
|
≤
r
:=
n
0 |. Applying
0
n
√
√ 
|q(z)| ≤ Mn exp n(λrn + 2 2 C0 rn ) ≤ eC1 Mn (C1 := λ + 2 2 C0 ). By Cauchy’s derivative
estimate for the entire function q on |ζ − t| = 21 n−2 , we obtain |q ′ (t)| ≤ 2eC1 n2 Mn for all real
t with |t − t0 | ≤ 21 n−2 . Setting δn := 4eC11 n2 , the mean value theorem gives |q(t)| ≥ 12 Mn
on I0 := [xc , 1] ∩ [t0 − δn , t0 + δn ], which has length ≥ δn for all n with δn ≤ 1 − xc . Using
wG (t) ≥ c0 (1 − t)1/2 on [xc , 1] yields

1 =

Z 1
−1

|q(t)|2 wG (t) dt ≥

c0 Mn2
4

Z 1

12

1−δn

(1 − t)1/2 dt =

c0 3/2 2
δ Mn ,
6 n


whence Mn ≤ C2 n3/2 for a constant C2 depending only on λ. Inserting this into (33) gives
e λ (x)
KnG (x, x) ≤ C22 n3 wG (x)e−2nΨ
for all x ∈ [−1, xc ), and integrating over [−1, cos(θc + η)] (where
e
Ψλ (x) ≥ Ψλ (θc + η) > 0) proves (32) for Dn , Bn , Cn with any 0 < cη < Ψλ (θc + η).
Step 2: U(N ) (β = λN ). On U(N ), the 1-body density on TN := span{1, eiθ , . . . , ei(N −1)θ } is
U
KN
(θ, θ) =

sup

f ∈TN

|f (θ)|2 eλN cos θ .

∥f ∥L2 (eλN cos θ dθ) =1

Multiplying f ∈ TN by e−i⌊(N −1)/2⌋θ preserves |f (θ)|2 and maps TN into span{eijθ : |j| ≤ m}
(m := ⌊N/2⌋). Splitting orthogonally into even and odd parts f (θ) = pe (cos θ)+sin θ po (cos θ) with
deg pe ≤ m =: ne −1 and deg po ≤ m−1 =: no −1 gives |f (θ)|2 ≤ 2|pe (cos θ)|2 +2 sin2 θ|po (cos θ)|2 .
Because |2λne − λN | ≤ 2λ and |2λno − λN | ≤ λ uniformly in N , the weights eλN x wD (x) and
eλN x wC (x) agree with e2λne x wD (x) and e2λno x wC (x) up to N -independent factors e±2λ ; applying
Step 1 to pe and po immediately establishes (32) for U(N ).
Step 3: SU(N ) via Schur-positivity covering transfer and empirical convergence. Expanding
|κ| f κ
β
P
Tr U
2
= κ cκ sκ (U ) in Schur polynomials gives strictly positive coefficients cκ = (β/2)
>0
e
|κ|!
k
for every partition κ of length ≤ N . For each k ∈ Z, Schur orthogonality and (det U ) sκ (U ) =
sκ+kN (U ) (k ≥ 0) yield
ck (β) :=

Z
U(N )

(det U )−k eβ Re Tr U dµHaar (U ) =

cκ cκ+|k|N > 0.

κ

Hence the slice partition function fN (Θ) :=
obeys the exact non-asymptotic inequality
ZSU(N ) (β) = fN (0) =

X

X

R

P
β Re Tr(eiΘ/N V ) dµ
ikΘ
Haar (V ) =
k∈Z ck (β)e
SU(N ) e

ck (β) ≥ c0 (β) = ZU(N ) (β)

(∀ N ≥ 1, ∀ β ≥ 0).

(37)

k∈Z
iα , V ) 7→ eiα V from U(1) × SU(N ) onto U(N ) disintegrates
The N -to-1 covering
homomorphism (e
R
R π dΘ R
cη/2 
Haar measure as U(N ) F (U ) dU = −π 2π SU(N ) F (eiΘ/N V ) dV . Set ε := min π, 2λ
, where
cη/2 is the U(N ) decay exponent in (32) at margin η/2. For N > 2π/η and |Θ| ≤ ε, multiplying V by eiΘ/N shifts each eigenangle by at most Nε < η2 and changes the action by at most
c
|β Re Tr(eiΘ/N V ) − β Re Tr(V )| ≤ βN |eiΘ/N − 1| ≤ λεN ≤ η/2
2 N . Integrating over |Θ| ≤ ε and
applying (37) gives


µU(N ),λN

η
max |θa | > θc +
a
2


≥


ε − cη/2 N ZSU(N ) (λN )
e 2
µSU(N ),λN max |θa | > θc + η ,
a
π
ZU(N ) (λN )
cη/2

− 2 N
. Finally, weak convergence in probability νN → ρλ
so µSU(N ),λN (maxa |θa | > θc + η) ≤ πC
ε e
1
on compact S (resp. [−1, 1]) follows from the standard compact-support log-gas large deviation
principle [7, 2, 1] (as the boundary weights wG contribute O(n−1 log n) → 0 to the n−2 -normalized
energy) and transfers to SU(N ) by the same covering inequality.

3

Proof of Theorem 1.1: Exact Cayley and Resolvent Identities

3.1

Exact finite-N Cayley identities (Theorem 1.1(a))

Let U ∈ GN with det(U +I) ̸= 0 and R := (U +I)−1 . Since U is unitary, C(U ) = (U −I)R = I −2R
satisfies C(U )† = (U † − I)(U † + I)−1 = −C(U ), and for SO(N ) (real) and Sp(n) (JU J −1 = U ) we
have C(U ) ∈ g. Because (eiθa + 1)−1 + (e−iθa + 1)−1 = 1 on every eigenvalue, R + R† = I, whence
∥C(U )∥2HS = Tr (I − 2R† )(I − 2R) = N − 2 Tr(R + R† ) + 4 Tr(R† R) = 4T (U ) − N.


13


Differentiating C(U esE ) = (U esE − I)(U esE + I)−1 at s = 0 yields
LE C(U ) = U ER − (U − I)RU ER = I − (U − I)R U ER = 2RU ER.


Setting M := R† R = (2I + U + U † )−1 , unitarity of U and commutativity [U, R] = 0 give
∥LE C(U )∥2HS = 4 Tr(R† E † R† RER) = 4 Tr(M E † M E).
Summing over a ⟨·, ·⟩HS -orthonormal basis {Eα } of g uses the exact Lie-algebra completeness
contractions for Hermitian matrices X, Y :
Tr(XE † Y E) = Tr(X) Tr(Y ),

X
E∈u(N )

Tr(XE † Y E) = Tr(X) Tr(Y ) −

X
E∈su(N )

1
Tr(XY ),
N
(38)

X

Tr(XE † Y E) =

1
Tr(X) Tr(Y ) − Tr(XY ) ,
2

(39)

Tr(XE † Y E) =


1
Tr(X) Tr(Y ) + Tr(XJY T J −1 ) .
2

(40)

E∈so(N )

X
E∈sp(n)

T 

Setting X = Y = M immediately yields ΓU(N ) (C) = 4T 2 and ΓSU(N ) (C) = 4(T 2 − Q/N ). On
SO(N ), M = RT R is real symmetric (M T = M ), giving ΓSO(N ) (C) = 2(T 2 − Q); on Sp(n),
JU T J −1 = U −1 implies JM T J −1 = M , giving ΓSp(n) (C) = 2(T 2 + Q) and proving (8). For the
traceless projection C0 = C − TrNC IN on U(N ) and SU(N ), observe that Tr(LE C) = 2 Tr(R2 U E) =
2 Tr(M E) since R2 U = (U + 2I + U −1 )−1 = M . Therefore
ΓG (C0 ) = ΓG (C) −

4 X
| Tr(M E)|2 .
N E∈g

P
T2
2
2
2
E∈u(N ) | Tr(M E)| = Tr(M ) = Q and
E∈su(N ) | Tr(M E)| = Q− N establishes (6)–(7).

Using

P

3.2

Exact finite-N Resolvent identities (Theorem 1.1(b))

For λ ∈ [0, 1), S = I + λ2 (U + U † ) has eigenvalues 1 + λ cos θa ≥ 1 − λ > 0, so Fres,λ (U ) =
1
†
−1 is globally C ∞ on all of G
sE
N and takes values in g. Differentiating along U e
2 (U − U )S
(E † = −E) yields LE (U − U † ) = U E + EU † and LE S = λ2 (U E − EU † ). Because U − U †
commutes with S,
λ
(U − U † )(U E − EU † )
2


λ
λ
= SU − (U 2 − I) E + S + (U − U † ) EU † = (U + λI)E + (I + λU )EU † .
2
2

2S(LE Fres,λ )S = S(U E + EU † ) −

In an eigenbasis U = diag(eiθ1 , . . . , eiθN ), the (a, b) matrix entry of LE Fres,λ is Dab Eab , where
(Sa := 1 + λ cos θa )
(eiθa + λ) + (1 + λeiθa )e−iθb
ei(θa −θb )/2
θa + θ b
θa − θb
Dab =
=
cos
+ λ cos
.
2Sa Sb
Sa Sb
2
2


Expanding the squared modulus gives
1
1 + λ2
1 − λ2
|Dab | = 2 2
(1 + cos θa cos θb ) + λ(cos θa + cos θb ) −
sin θa sin θb .
2
2
Sa Sb
"

#

2

Summing |Dab |2 over 1 ≤ a, b ≤ N yields (9) on U(N ) in terms of A = Tr(S −2 ), B = Tr(CU S −2 ),
and D = Tr(SU S −2 ).
14


On SO(N ) and Sp(n), eigenvalues occur in conjugate pairs (θa , −θa ) (plus θ0 = 0 on SO(2n +
1)), so D ≡ 0. Comparing root multiplicities of so(N ) and sp(n) inside u(N ), every pair (a, b)
with θa ̸= −θb carries weight 12 , whereas conjugate-pair entries (θa , −θa ) (and (0, 0) on SO(2n+1))
carry weight 0 on SO(N ) and weight 1 on Sp(n). Hence
ΓSO/Sp (Fres,λ ) =

N
N
1 X
1X
|Dab |2 ∓
|Da,ā |2 ,
2 a,b=1
2 a=1

where θā = −θa . At θb = −θa , the numerator reduces identically to cos 0 + λ cos θa = Sa , so
P
2
−2
|Da,ā |2 = Sa−2 and N
a=1 |Da,ā | = Tr(S ) = A, establishing (10) and (11).
As λ → 1− at any U with det(U + I) ̸= 0: S → 12 U −1 (U + I)2 , so Fres,λ (U ) → (U 2 −
I)(U + I)−2 = C(U ), while A → 4Q and A + B = Tr((I + CU )S −2 ) = Tr(S −1 ) → 2T , whence
1+λ2
1
1
1
2
2
2
2
4 (A + B ) + λAB ∓ 2 A → 2 (A + B) ∓ 2 A = 2(T ∓ Q), confirming exact finite-N continuity
across λ = 1.

3.3

Planar cancellations and sharp Sp(n) crossing (Theorem 1.1(c)–(d))

Strong coupling (λ ∈ [0, 1)). Since Fres,λ ∈ g is globally C ∞ and transforms in the nontrivial
Ad(G)-representation g (taking its traceless part Fres,λ,0 on U(N )), every matrix entry lies in
L2non-class (G, µG,β ), and the trace subtraction on U(N )/SU(N ) shifts Γ by O(N ) relative to O(N 2 ).
By Lemma 2.2 (νN → ρλ ) and boundedness
of (1+λ cos θ)−2 , evaluating the exact contour integrals
√
1+λ cos θ
2
against ρλ (θ) =
(s := 1 − λ ) gives
2π
A
1
→ ,
N
s

B
s−1
→
,
N
λs

D
→ 0,
N

∥Fres,λ ∥2HS
→
N

sin2 θ dθ
1−s
=
λ2
−π 2π(1 + λ cos θ)

Z π

(equal to 12 at λ = 0). Substituting A/N = 1/s and B/N = (s − 1)/(λs) into (9) produces the
exact cancellation (verified in Lean 4 as resolvent_rayleigh_cancellation):
(s − 1)2
1 + λ2 1
+
2
s2
λ2 s2

!

+

2(s − 1)
(1 + λ2 )(λ2 + s2 − 2s + 1) + 4λ2 (s − 1)
=
s2
2λ2 s2
=

2s2 (1 − s)
1−s
=
.
2
2
2λ s
λ2

Thus EU/SU (Fres,λ,0 )/(N E∥Fres,λ,0 ∥2HS ) → 1, and by (10)–(11) the corresponding limit on
SO(N )/Sp(n) is 12 , proving (12) for λ ∈ [0, 1). At criticality λ = 1, fix any λ′ ∈ [ 12 , 1)
and test −LGN ,β (λ = 1) with Fres,λ′ ∈ C ∞ (GN , g). By νN → ρ1 and Rbounded converπ
1+cos θ
dθ
gence, EU/SU (Fres,λ′ ,0 )/(N E∥Fres,λ′ ,0 ∥2HS ) → Q1 (λ′ )/V1 (λ′ ), where A1 (λ′ ) := −π
,
(1+λ′ cos θ)2 2π
′ )2
(1+λ′ )2
′
(A1 + B1 )2 + (1−λ
(A1 − B1 )2 , and V1 (λ′ ) =
−π (1+λ′ cos θ)2 2π , Q1 (λ ) =
4
4
R π (1−cos θ)(1+cos θ)2 dθ
1+cos θ
1
′
−π
2π . Since 0 ≤ 1+λ′ cos θ ≤ λ′ ≤ 2 uniformly on [−π, π] while |A1 − B1 | ≤
θ)2
R π (1+λ cos
dθ
2 −π (1 + λ′ cos θ)−1 2π
= 2(1 − λ′2 )−1/2 , dominated convergence yields A1 + B1 → 1,
(1 − λ′ )2 (A1 − B1 )2 = O(1 − λ′ ) → 0, and V1 (λ′ ) → 1 as λ′ ↑ 1, so Q1 (λ′ )/V1 (λ′ ) → 1
(and 21 on SO/Sp), proving (12) at λ = 1.

B1 (λ′ ) :=

R π cos θ(1+cos θ) dθ

∞
1
c
Weak coupling (λ > 1). Fix η ∈ (0, π−θ
3 ) and choose a smooth even cutoff χ ∈ C (S , [0, 1])
θ
with χ ≡ 1 on |θ| ≤ θc + η and χ ≡ 0 on |θ| ≥ π − η. Set gχ (θ) := χ(θ) tan 2 (odd, globally
C ∞ on S 1 with ∥gχ ∥∞ , ∥gχ′ ∥∞ ≤ Cη < ∞) and define the globally smooth non-class observable
Tr Fg (U )

χ
Fgχ (U ) := i gχ (U ) ∈ g (and its traceless part Fgχ ,0 (U ) = Fgχ (U ) −
IN on U/SU). On
N
the arc event Ωη := {maxa |θa | ≤ θc + η}, we have Fgχ (U ) = C(U ) and ΓG (Fgχ )(U ) = ΓG (C)(U )
2
1
identically. On Ωcη , because |eiθ −eiφ | = 2| sin θ−φ
2 | ≥ π |θ−φ|arc on S , the Daleckii–Krein divided2
2
difference formula yields the uniform pointwise bound ΓG (Fgχ )(U ) ≤ π4 ∥gχ′ ∥2∞ dim g ≤ π4 Cη2 N 2

15


and ∥Fgχ (U )∥2HS /N ≤ Cη2 , so by Lemma 2.2 the contribution of Ωcη to both E(Fgχ )/N 2 and
E∥Fgχ ∥2HS /N is O(Cη2 pGN (η)) = O(e−cη N ) → 0.
On Ωη , the functions gχ (θ)2 and χ(θ) sec2 2θ are continuous and uniformly bounded on S 1 , with

R 2
R
R
(U )
1
2
2
U/SU), T N
1Ωη = 41 χ(θ) sec2 2θ dνN 1Ωη ,
N ∥Fgχ (U )∥HS = gχ dνN (minus | gχ dνN | → 0 on√
)
1
and Q(U
1Ωη ≤ 16N
sec4 θc2+η → 0. Substituting t = λ sin 2θ ∈ [−1, 1] evaluates the exact GWW
N2
Stieltjes integral
√
Z
Z
q
1 θc
1 1 1 − t2
2 θ
I1 (λ) :=
sec ρλ (θ) dθ =
λ(λ − 1).
(41)
dt
=
λ
−
2 −θc
2
π −1 1 − t2 /λ
By weak convergence νN → ρλ in probability (Lemma 2.2) and bounded convergence for these
uniformly bounded functionals on Ωη (with µGN ,β (Ωcη ) = pGN (η) → 0), we obtain E[(T /N )2 1Ωη ] →
R θc
1
2
2 θ
2
2
4 I1 (λ) , E[(Q/N )1Ωη ] → 0, and E[∥Fgχ ∥HS /N ] → −θc tan 2 ρλ (θ) dθ = 2I1 (λ) − 1, giving
EU/SU (Fgχ ,0 )/N 2 → I1 (λ)2 and ESO/Sp (Fgχ )/N 2 → 12 I1 (λ)2 . The exact square-root cancellation
(verified in Lean 4 as cayley_rayleigh_cancellation)
I1 (λ)2 = λ −

q

2

λ(λ − 1)

q

= λ 2λ − 2 λ(λ − 1) − 1 = λ 2I1 (λ) − 1


gives EU/SU (Fgχ ,0 )/(N E∥Fgχ ,0 ∥2HS ) → λ and ESO/Sp (Fgχ )/(N E∥Fgχ ∥2HS ) → λ2 , proving (12).
Proof
of (d).
p
λ(λ − 1)),

Combining (12) for Sp(n) with Proposition 2.1(d) (λclass
(Sp(n); λn)/(2n) →
1

q
λ
4
λ2
< λ(λ − 1) ⇐⇒
< λ2 − λ ⇐⇒ λ > ,
2
4
3
1
†
yielding (13). By comparison, the linear observable Flin (U ) = 2 (U −U ) has planar Sp(n) Rayleigh
p
2 −4λ+1
89
4
quotient 8λ8(2λ−1)
, which crosses λ(λ − 1) only at λSp
× = 1.42742953286 . . . (at λ = 3 , 120 >
80
2
□
120 = 3 , formalized in Lean 4 as sp_cayley_beats_linear_trace_at_four_thirds).

4

Proof of Theorem 1.2: Complete Spectrum of the Daleckii–
Krein Operator Kλ

4.1

Derivation of Kλ

g(U )
For any smooth g : S 1 → C and Fg (U ) = g(U ) − Tr N
IN on U(N ), the Daleckii–Krein divideddifference formula [4] gives

ΓU(N ) (Fg )(U ) =

N
X
g(θa ) − g(θb ) 2
a,b=1

eiθa − eiθb

−

N
1 X
|g ′ (θa )|2 ,
N a=1

with diagonal term |g ′ (θa )|2 . Dividing by N 2 and sending N → ∞ via νN → ρλ yields the
RR |g(θ)−g(φ)|2
planar Dirichlet form
ρ (θ)ρλ (φ) dθ dφ, while E∥Fg ∥2HS /N → Varρλ (g). Since
4 sin2 ((θ−φ)/2) λ
f (θ)−f (φ)
dφ = 12 |Dθ |f (θ) (check on eikθ :
4 sin2 ((θ−φ)/2)
RR |eikθ −eikφ |2 dθ dφ
= |k|), expanding |g(θ) − g(φ)|2 establishes (14) with Kλ 1 = 0. On SO(N )
4 sin2 ((θ−φ)/2) 2π 2π
and Sp(n), restricting to odd or even g halves the leading O(N 2 ) root multiplicity, giving 12 Kλ .
1
|Dθ | has Hadamard finite-part kernel 2π
P.V.

4.2

R

Strong coupling (λ ∈ [0, 1)) and criticality (λ = 1)

θ
For λ ∈ [0, 1), ρλ (θ) = 1+λ2πcos θ and |Dθ |ρλ (θ) = λ cos
2π . Setting u(θ) := (1 + λ cos θ)g(θ), the
eigenvalue equation Kλ g = µg simplifies identically to

|Dθ |u −


λ cos θ
µ
u =
u ⇐⇒ (1 + λ cos θ) |Dθ | − 1 u = (µ − 1) u.
1 + λ cos θ
1 + λ cos θ

16


2 (D), write u(eiθ ) = zf (z) (z = eiθ ) with f analytic on D, so (|D | −
On the Hardy space H+
θ
√
1− 1−λ2
λ −1
2
′
1)(zf (z)) = z f (z). Setting r :=
∈ [0, 1) gives 1 + λ cos θ = 2r z (z + r)(1 + rz),
λ
reducing the eigenvalue equation to the exact first-order separable ODE
λ
(z + r)(1 + rz) f ′ (z) = (µ − 1) f (z).
(42)
2r
√
2)
d
z+r
1−r2
Since dz
log 1+rz
= (z+r)(1+rz)
and λ(1−r
=
1 − λ2 , the general solution of (42) is f (z) =
2r

(µ−1)/√1−λ2

. Analyticity on D requires √µ−1
= k − 1 ∈ Z≥0 , giving fk (z) = w(z)k−1 ,
1−λ2
√
iθ w(eiθ )k−1
−1 gives
2
gk+ (θ) = e 1+λ
cos θ , and µk (λ) = 1 + (k − 1) 1 − λ (k ≥ 1). Conjugation z 7→ z

z+r
C 1+rz

2 (D) with the same eigenvalue. Because
the second independent eigenfunction gk− = gk+ on H−
k−1
w : D → D is a Blaschke automorphism, {zw(z) }k≥1 ∪ {z −1 w(z −1 )k−1 }k≥1 is complete in
L2 (S 1 )⊖C1; dividing by the strictly positive weight 1+λ cos θ proves completeness on L2 (ρλ )⊖C1
and establishes Theorem 1.2(a).
1+ix
At criticality λ = 1, pass to the Cayley coordinate x = tan 2θ ∈ R, so z = eiθ = 1−ix
1+cos θ
2 dx
2 dx
With u(θ) :=
(biholomorphism C+ → D), dθ = 1+x
dθ = π(1+x
2 , and ρ1 (θ) dθ =
2 )2 .
2π
2
(1 + cos θ)g(θ) = 1+x
2 g(2 arctan x), the map

1
(Φ1 g)(x) := √ u(2 arctan x) =
2π

r

2 g(2 arctan x)
π
1 + x2

∼

is an exact unitary isometry L2 (S 1 , ρ1 dθ) −
→ L2 (R, dx). Splitting h = Φ1 g = h+ +h
q − orthogonally
π
∞ h(x) dx
in L2 (R) = H 2 (C+ ) ⊕ H 2 (C− ), Cauchy’s integral formula gives −π
gρ1 dθ = π2 −∞
=
1+x2
√

2π h+ (i) + h− (−i) , so g ⊥ 1 iff h+ (i) + h− (−i) = 0.
R π 1−cos θ
First, observe that the odd function g0 (θ) := tan 2θ satisfies ∥g0 ∥2L2 (ρ1 ) = −π
dθ = 1,
2π

R

R

θ
g0 ⊥ 1, ρ1 g0 = sin
2π , and therefore

(K1 g0 )(θ) = sin θ −

sin θ
θ
cos θ = tan = 1 · g0 (θ),
1 + cos θ
2

2x
√ −i
so µ = 1 is an exact L2 (ρ1 )-normalizable eigenvalue. Its image is h0 (x) = √12π 1+x
+
2 =
2π(1−ix)
√

i
√
, and by Cauchy’s formula ⟨h0 , h⟩L2 (R) = i 2π h+ (i) − h− (−i) . Hence g ∈ H⊥ :=
2π(1+ix)

L2 (ρ1 )⊖span{1, tan 2θ } if and only if h+ (i) = 0 and h− (−i) = 0, which factors out the unimodular
x+i
−1 on C : the map
Blaschke inner functions x−i
−
x+i = −z(x) on C+ and x−i = −z(x)
∼

Ψ1 : H⊥ −−→ H (C+ ) ⊕ H (C− ),
2

Ψ1 (g) := (ψ+ , ψ− ) :=

2


x+i
x−i
h+ ,
h−
x−i
x+i


is an exact unitary isomorphism. Writing u = u≥1 + u≤−1 (u≥1 (z) = k≥1 û(k)z k , u≤−1 (z) =
P
−k ) and c := u (−1) = −u
≥1
≤−1 (−1) for smooth g ∈ H⊥ , we have h+ (x) =
k≥1 û(−k)z
1
√ (u≥1 (z(x)) − c) ∈ H 2 (C+ ) and h− (x) = √1 (u≤−1 (z(x)) + c) ∈ H 2 (C− ), with h′ =
±
2π
2π
P

√1 d u≥1/≤−1 (z(x)). Using 1 (z + 1)2 d = −i d and (1 + cos θ)(|Dθ | − 1)u = 1 (z + 1)2 (u′ −
≥1
2
dz
dx
2
2π dx
2
u′≤−1 ) − (1 + cos θ)u, direct product-rule differentiation cancels 1+x
h
identically:
2 ±

Φ1 (K1 − 1)g


=


−ih′+ −

2h+
1 + x2


+


ih′− −

2h−
1 + x2


=

x−i
x+i
′ 
′ 
−iψ+
+
iψ−
.
x+i
x−i

2
2
Thus Ψ1 K1 H Ψ−1
1 = (1 − i∂x ) ⊕ (1 + i∂x ) on H (C+ ) ⊕ H (C− ). By the Paley–Wiener theorem,
⊥
R
∞
the unitary Fourier transform Fψ(ξ) = √12π −∞
e−iξx ψ(x) dx maps H 2 (C+ ) onto L2 ((0, ∞), dξ)
and H 2 (C− ) onto L2 ((−∞, 0), dξ), turning −i∂x into multiplication by ξ > 0 on the first factor
and +i∂x into multiplication by −ξ = |ξ| > 0 on the second. Reflecting ξ 7→ −ξ on the second
factor conjugates K1 H unitarily to multiplication by 1 + ξ on L2 ((0, ∞), dξ) ⊕ L2 ((0, ∞), dξ),
⊥

with generalized plane waves ψξ± (x) = e±iξx corresponding to gξ± (θ) = e
This proves Theorem 1.2(b).
17

±iθ exp(±iξ tan(θ/2))

1+cos θ

(ξ > 0).


4.3

Weak coupling (λ > 1): Cayley–Chebyshev polynomials and Sp(n) inversion

√
For λ > 1, change variables from θ ∈ [−θc , θc ] to y = cos φ = λ − 1 tan 2θ ∈ [−1, 1] (φ ∈ [0, π]).
p
dy
dθ
√λ
h(y) 1 − y 2 dy, where
A direct trigonometric check gives
′ → y−y ′ and ρλ (θ) dθ =
π λ−1
2 sin θ−θ
2
√
−1
R1
1−y ′2 Um (y ′ )
2
dy ′ =
h(y) := 1 + y /(λ − 1) . Using the semicircle-Hilbert identity π1 P.V. −1
y−y ′
d
Tm+1 (y) and dy
Tm+1 (y) = (m + 1)Um (y), the operator N (Um ) := (m + 1)Um casts Kλ g = µg into
the exact algebraic equation on [−1, 1]:
q


λ(λ − 1) N (hG) − G N (h)


= µ hG.

(43)

√
√
p
2
2
Set r := λ − λ − 1 ∈ (0, 1) and a := r2 ∈ (0, 1), so λ = (1+a)
λ(λ − 1) = 1−a
4a ,
4a , and
1
4a
iφ (2i sin φ = z − z −1 ), direct factorization gives
λ−1 = (1−a)2 . Writing z = e
h(y) =

∞
X
(1 − a)2
=
(1
−
a)
(−a)m U2m (y),
(1 + az 2 )(1 + az −2 )
m=0


−1


z
z
since (2i sin φ)h(y) = (1 − a) 1+az
2 − 1+az −2 . Because N acts on

p≥1 cp (z

P

p − z −p ) by applying

d
z dz
to the positive-frequency branch minus its z 7→ z −1 image, we obtain

1 − a z(1 − az 2 ) z −1 (1 − az −2 )
−
N (h) =
z − z −1 (1 + az 2 )2
(1 + az −2 )2

!

(1 − a2 ) 1 − 4a + a2 − a(z 2 + z −2 )
. (44)
=
(1 + az 2 )2 (1 + az −2 )2


Now define the degree-k polynomial Gk (y) in (17) for every k ≥ 1:
(2i sin φ) Gk (y) = z k−3 (z 2 + a)2 − z −(k−3) (z −2 + a)2 .
Multiplying by h(y) cancels one factor of (1 + az −2 ) = z −2 (z 2 + a) cleanly:
"

(2i sin φ) h(y)Gk (y) = (1 − a)
k−1

2

z k−1 (z 2 + a) z −(k−1) (z −2 + a)
−
1 + az 2
1 + az −2
2

2

#

= P+ (z) − P+ (z −1 ),
2

)z
(z +a)
for k ≥ 2 (and P+ (z) = (1−a)2 (1−a
for k = 1, after cancelling
where P+ (z) = (1−a)2 z 1+az
2
1+az 2
2
the constant (1 − a) a between the two brackets) is analytic on D with P+ (0) = 0. Differentiating
explicitly:
d
2(1 − a)2 (1 − a2 )z k+1
z P+ (z) = (k − 1) P+ (z) +
(∀ k ≥ 1).
dz
(1 + az 2 )2

Meanwhile, in the z k−3 (z 2 + a)2 branch of −(2i sin φ)Gk (y)N (h), the identity (z 2 + a)2 /(1 +
az −2 )2 = z 4 collapses the denominator completely:
(1 − a2 )z k+1 1 − 4a + a2 − a(z 2 + z −2 )
(z + a) N (h) = −
.
(1 + az 2 )2


−z

k−3

2

2

Adding the two z k+1 /(1 + az 2 )2 numerators yields the exact three-line cancellation for all k ≥ 1
simultaneously:
2(1 − a)2 − 1 − 4a + a2 − a(z 2 + z −2 ) = 1 + a2 + a(z 2 + z −2 )


= (1 + az 2 )(1 + az −2 ) = z −2 (z 2 + a)(1 + az 2 ).
1+a
P+ (z) (at k = 1, the constant term
Hence the positive branch sums identically to (k − 1) + 1−a
2
−1
(1 − a )a cancels against the z 7→ z branch). Subtracting the z 7→ z −1 image proves


N (hGk ) − Gk N (h) =


1+a
+ (k − 1) hGk
1−a


18

(∀ k ≥ 1).


Multiplying by
µk (λ) =

p

2

λ(λ − 1) = 1−a
4a yields

1 − a2 1 + a
+ (k − 1)
4a
1−a


=

q
(1 + a)2
1 − a2
+ (k − 1)
= λ + (k − 1) λ(λ − 1).
4a
4a

By (14), Kλ is defined as the Friedrichs self-adjoint operator associated with the closed, densely deRR |g(θ)−g(φ)|2
fined non-negative quadratic form Qλ (g) =
ρ (θ)ρλ (φ) dθ dφ on L2 (supp ρλ , ρλ dθ).
4 sin2 ((θ−φ)/2) λ
For every k ≥ 1, the polynomial Gk (y) is smooth on [−θc , θc ], so Gk ∈ Dom(Qλ ) and integrating by parts against every smooth test function f gives Qλ (f, Gk ) = µk (λ)⟨f, Gk ⟩L2 (ρλ ) , whence
Gk ∈ Dom(Kλ ) and Kλ Gk = µk (λ)Gk . Since Kλ is self-adjoint and the eigenvalues {µk (λ)}k≥1 are
distinct, {1, G1 , G2 , . . . } is an orthogonal family of eigenvectors p
whose linear span is all polynomi2
als on [−1, 1] (as deg Gk = k), which is dense in L ([−1, 1], h(y) 1 − y 2 dy) by Weierstrass; hence
{Gk }k≥1 forms a complete orthogonal eigenbasis of the self-adjoint operator Kλ on L2 (ρλ ) ⊖ C1,
completely determining its simple discrete spectrum (16).
Proof of (d) (planar matrix-functional Sp(n) Casimir-ordering inversion). Since
Gk (−y) = (−1)k Gk (y), the odd eigenfunctions G1 (y) = (1 + 2a − a2 )y ∝ tan 2θ , G3 , G5 , . . . gener1
λ
ate skew-Hermitian matrix-functional observables in sp(n) = adj, starting at µSp
1 = 2 µ1 (λ) = 2 ,
whereas the even eigenfunctions G2 , G4 , . . . generate traceless Hermitian-symplectic
p matrix1
1
functional observables in Λ20 , starting strictly higher at µSp
µ
(λ)
=
(λ
+
λ(λ − 1)).
=
2 2
2
p
p2
Sp
Because λ > λ(λ − 1) > 0 for all λ > 1, we have µ2 > λ(λ − 1) strictly for every λ > 1 (formalized in Lean 4 as sp_casimir_ordering_inversion), reversing the Haar Casimir hierarchy
C2 (Λ20 ) = 2n < 2n + 2 = C2 (adj) within the planar matrix-functional variational family.
□

5

Proof of Theorem 1.3: Linear-in-λ Lower Bounds

Let f ∈ L2τ (GN , µG,β ) be any smooth function in a nontrivial active Ad(GN )-isotypic sector
τ (VτT ̸= {0}) with ∥f ∥L2 (µG,β ) = 1. For SO(2n + 1), Theorem 1.4 (proved independently in
Section 6) already shows λmin (−LBn ,β L2 ) = Θ(n2 ) ≫ λN , so we may restrict to τ ̸= std on Bn .
std

Consequently, in every family, C2 (τ ) ≥ C2 (ρeff
min ) where
C2 (ρeff
min )



2N,


GN = U(N ), SU(N ),
= N − 2, GN = SO(2n), SO(2n + 1) (n ≥ 2),


N,
GN = Sp(n).

Step 1: Minkowski radial-amplitude inequality. Write fθ (V ) := f (V D(θ)V −1 ) and define
1/2
R
the non-negative class function Rf (θ) := GN /T |fθ (V )|2 dV
. By the Minkowski (diamagnetic)
R
rad
2
rad
inequality on the radial derivatives, |∇ Rf (θ)| ≤ GN /T |∇ fθ (V )|2 dV almost everywhere. On
the orbital fiber GN /T at fixed θ, (25) gives
Z
GN /T

X |RE (1) fθ |2 + |RE (2) fθ |2
α

α∈R+

α

4 sin2 (α(θ)/2)
≥

dV

1
maxα∈R+ 4 sin2 (α(θ)/2)

Z
GN /T

⟨fθ , C2orb fθ ⟩ dV = Φ(θ) Rf (θ)2 ,

C2 (ρeff
min )
2 (α(θ)/2) (since fθ is right-T -invariant and transforms in τ , the
max
4
sin
+
α∈R
P
orbital Casimir − α∈R+ ((RE (1) )2 + (RE (2) )2 ) agrees with C2 (τ ) on fθ ). Integrating against the
α
α
Weyl–Wilson marginal yields

where Φ(θ) :=

EG,β (f ) ≥ Rf , −Lclass
G,β + Φ Rf L2


class

19

,

∥Rf ∥L2

class

= 1.

(45)


c
Step 2: Exact 2 × 2 block spectral lower bound. Fix λ ≥ 2 and η ∈ (0, π−θ
2 ), and let
Ωη := {maxa |θa | ≤ θc + η} with pN := µG,β (Ωcη ). Since λ ≥ 2, we have θc = 2 arcsin(λ−1/2 ) ≤ π2
and
θc
θc
16(λ − 1)
4 sin2 θc = 16 sin2 cos2
=
.
2
2
λ2
For every root α ∈ R+ in all five families (θa ± θb , θa , or 2θa ), on Ωη we have |α(θ)| ≤ 2(θc + η),
hence Φ(θ) ≥ Φη (θ) := Mη 1Ωη (θ) + m1Ωcη (θ), where

Mη :=

C2 (ρeff
C2 (ρeff
min )
min )

≥
m
:=
> 0.
π
4
4 sin2 min(θc + η, 2 )

Decompose any unit vector R ∈ L2class orthogonally as R = c0 1 + c1 u with u ⊥ 1, ∥u∥2 = 1,
c20 + c21 = 1. Then:
• aN := ⟨1, (−Lclass + Φη )1⟩ = Mη − (Mη − m)pN ;
√
• bN := |⟨1, Φη u⟩| = (Mη − m)|⟨1Ωcη , u⟩| ≤ (Mη − m) pN ;
• dN := ⟨u, (−Lclass + Φη )u⟩ ≥ λclass
(GN , β) + m.
1
Therefore ⟨R, (−Lclass + Φη )R⟩ ≥ aN c20 − 2bN |c0 ||c1 | + dN c21 . Setting τN := min(aN , dN ) −
bN satisfies (aN − τN )(dN − τN ) ≥ b2N , so the 2 × 2 block criterion (formalized in Lean 4 as
two_by_two_block_nonneg) gives
λmin −Lclass
G,β + Φη


√
≥ min Mη − (Mη − m)pN , λclass
(G
,
β)
+
m
− (Mη − m) pN .
N
1

(46)

√
Dividing (46) by N and letting N → ∞, Lemma 2.2 gives pN → 0, so (Mη − m) pN /N → 0
and (Mη − (Mη − m)pN )/N → Mη /N . For the four free-fermion families U(N ), SO(2n), SO(2n +
1), Sp(n), Proposition 2.1(d) guarantees for every λ ≥ 2 (using λ − 1 ≥ λ2 ):
• On U(N ): limN →∞

p
λclass
+m
λ2
0
1
= λ(λ − 1) + 12 ≥ √λ2 + 12 > λ4 ≥ 8(λ−1)
=M
N
N ;

• On SO(2n), SO(2n + 1), Sp(n): lim inf N →∞

λclass
+m
1
N

≥ 21

p

λ
λ(λ − 1) + 14 ≥ 2√
+ 14 > λ8 ≥
2

M0
λ2
16(λ−1) = N .

Hence for every η > 0, the minimum in (46) is achieved by the first term for all large N , giving
lim inf N →∞ λnon-class
/N ≥ Mη /N . Sending η → 0+ yields (18)–(19) (combined with the upper
1
bounds of Theorem 1.1(c)). On SU(N ), Lemma 2.2 still gives pSU(N ) (η) → 0, so (46) immediately
λ2
yields the stated conditional lower bound whenever lim inf λclass
(SU(N ); λN )/N ≥ 8(λ−1)
− 12 . □
1

6

Proof of Theorem 1.4: Exact Free-Fermion QES Solution and
Super-Gap of L2std (SO(2n + 1))

6.1

Representation theory, Weyl parity, and free-fermion decoupling

On Bn = SO(2n+1) (N = 2n+1),
embed the maximal torus T as D(θ) = diag(R(θ1 ), . . . , R(θn ), 1)
θa − sin θa 
where R(θa ) = cos
.
For
the vector representation std ∼
= R2n+1 , the torus-fixed subspace
sin θa cos θa
is one-dimensional:
T
Vstd
= span{e2n+1 }.
Any smooth function f ∈ L2std (Bn , µBn ,β ) is a linear combination of matrix-vector components
fi (V D(θ)V T ) = (V e2n+1 )i g(θ) (1 ≤ i ≤ 2n + 1), where v(U ) := V e2n+1 is the unique unit
+1-eigenvector of U (up to sign). For each a ∈ {1, . . . , n}, the Weyl reflection wa ∈ SO(2n +
1) that negates coordinates 2a and 2n + 1 satisfies det(wa ) = (−1)(−1) = +1, wa D(θ)waT =
D(. . . , −θa , . . . ), and wa e2n+1 = −e2n+1 . Well-definedness of fi (V D(θ)V T ) therefore enforces
20


that g(θ) is symmetric under permutations of (θ1 , . . . , θn ), 2π-periodic in each θa , and odd in
every θa : g(. . . , −θa , . . . ) = −g(. . . , θa , . . . ).
Now evaluate the orbital Laplacian in (25) on v(U ) = V e2n+1 . Every long-root vector Eea ±eb ∈
so(2n + 1) acts solely in the 4-dimensional subspace spanned by planes a and b, hence annihilates
e2n+1 identically. Only the n short-root planes gea = span{E2a−1,2n+1 , E2a,2n+1 } act nontrivially
on e2n+1 , and for each a ∈ {1, . . . , n},
1
(1 + 1) e2n+1 = e2n+1
2

2
2
− E2a−1,2n+1
+ E2a,2n+1
e2n+1 =


√
2
(since Ep,q = (ep,q − eq,p )/ 2 satisfies −Ep,2n+1
e2n+1 = 12 e2n+1 ). Substituting into (25) yields the
T :
exact, completely decoupled orbital potential on Vstd
−∆orb
Bn v(U )

n
X

1
v(U ).
2
4 sin (θa /2)
a=1

=

!

Multiplying by 2 and conjugating −2LBn ,β L2

std

(47)

yields an explicit unitary decoupling into

n non-interacting fermions. Write any f ∈ L2std (Bn , µBn ,β ) uniquely as f (V D(θ)V T ) =
P2n+1
i=1 (V e2n+1 )i gi (θ) with each gi symmetric in (θ1 , . . . , θn ), 2π-periodic, and odd in each θa . By

SO(2n + 1)-invariance of the normalized Haar measure dV on Bn /T , the unit vector V e2n+1 is
R
δij
. Combining this with the
uniformly distributed on S 2n , so Bn /T (V e2n+1 )i (V e2n+1 )j dV = 2n+1
Weyl integration formula on Bn (Zen (β) :=

R

[0,π]n

∆Bn (θ)2 e2β

∼

Ustd : L2std (Bn , µBn ,β ) −−→ C2n+1 ⊗
(Ustd f )i (θ) :=

∆Bn (θ) eβ
q

n
^

P
a

cos θa

dn θ) shows that

L2even,antiper ([0, π], dθ),

Pn
a=1

cos θa

(2n + 1)Zen (β)

gi (θ),

is an exact unitary isomorphism (because ∆Bn (θ) = a<b (cos θa − cos θb ) a sin θ2a is odd and 2πantiperiodic in each θa while gi (θ) is odd and 2π-periodic, each (Ustd f )i is totally antisymmetric in
(θ1 , . . . , θn ) and even, 2π-antiperiodic in each θa ). Since −∆orb
Bn acts diagonally on V e2n+1 via (47)
class
and −LBn ,β acts radially on each gi as in Proposition 2.1(b), we obtain identically
Q

Ustd −2LBn ,β L2

std

Q

!
n
X
 −1
std
Ustd = I2n+1 ⊗
h2β,2n (θa ) − EGS (Bn , β) ,
a=1

1
2
2
2
where hstd
2β,2n (θ) = −∂θ + β sin θ − 2βn cos θ + 2 sin2 (θ/2) is (20).

Remark 6.1 (Exact Peter–Weyl explanation at β = 0). At β = 0, the orthonormal eigenfunctions
(3/2,1/2)
of −∂θ2 + 2 sin21(θ/2) on L2even,antiper (S 1 ) are sin2 2θ cos 2θ Pk
(cos θ) with exact eigenvalues (k +
3 2
2 ) (k = 0, 1, 2, . . . ). Filling the lowest n levels k = 0, . . . , n − 1 gives ground-state energy
n(4n2 −1) 
1 Pn−1
3 2
= n(n+1)
, which is precisely C2 (Λn (R2n+1 )). Indeed, by Pieri’s rule
k=0 (k + 2 ) −
2
12
2
∗
for Bn , HomBn (Vstd , Vκ ⊗ Vκ ) ̸= {0} if and only if κn ≥ 1, so the minimal Peter–Weyl component
P
carrying L2std (Bn ) is κ = (1, . . . , 1) = Λn (R2n+1 ) of Casimir 21 na=1 (2n + 2 − 2a) = n(n+1)
2

(formalized in Lean 4 as bn_std_casimir_lambda_n).

6.2

Exact (n − 1)-dimensional QES subspace, trace cancellation, and Dn−1 Jacobi dual

Change variable to x = cos θ ∈ [−1, 1] (so√−∂θ2 = −(1 − x2 )∂x2 + x∂x ) and write ψ(θ) = w(x)P (x)
with Frobenius weight w(x) := eβx (1 − x) 1 + x ∝ eβ cos θ sin2 2θ cos 2θ . A direct differentiation (independently verified symbolically in SymPy) conjugates hstd
2β,2n to the exact polynomial differential
21


operator
Lstd
P P


 ′
9
P.
= (x − 1)P + 2β(x − 1) + 4x + 1 P + −2β(n − 2)x + β +
′′

2

(48)

2

4

On monomials xd , the leading xd+1 term is 2β(d + 2 − n)xd+1 , which vanishes at d = n − 2; thus
std ) is strictly
the (n − 1)-dimensional space Pn−2 = span{1, x, . . . , xn−2 } (corresponding to Vn−1
3 2
std
d
std
d
invariant under LP . Moreover, the diagonal x coefficient of LP (x ) is (d+ 2 ) +β (independent
of n). Summing over d = 0, . . . , n − 2 yields the exact trace identity (formalized in Lean 4 as
bn_std_qes_trace_cancellation):


Tr

hstd
2β,2n V std


n−1

=

n−2
X

"

d=0

3
d+
2

2

#

+β

=

n(4n2 − 1) 1
1
− + (n − 1)β = EGS (Bn , β) − β − .
12
4
4

std
std
Because hstd
2β,2n is self-adjoint and leaves the (n − 1)-dimensional subspace Vn−1 invariant, Vn−1 is
std
spanned by n − 1 orthogonal eigenfunctions of hstd
2β,2n . Every nonzero ψ(x) = w(x)P (x) ∈ Vn−1
has deg P ≤ n − 2 and w(x) > 0 on (−1, 1), hence at most n − 2 zeros in (−1, 1). By Sturm’s
oscillation theorem on (−1, 1), the j-th eigenfunction of hstd
2β,2n (j = 0, 1, 2, . . . ) has exactly j
std are necessarily the lowest n − 1
zeros in (−1, 1); therefore the n − 1 eigenfunctions spanning Vn−1
eigenfunctions j = 0, . . . , n − 2 for every β ≥ 0. Consequently, the n-fermion ground-state energy
P
std
std
std
is n−1
j=0 Ej (h2β,2n ) = Tr(h2β,2n V std ) + En−1 (h2β,2n ). Subtracting EGS (Bn , β) and dividing by 2
n−1

establishes (21) for all n ≥ 1 and β ≥ 0.
std = a (x)D 2 +
Now apply Dn−1 = (d/dx)n−1 to Lstd
2
P (P ) via the Leibniz rule. Writing LP
(n−2)
n−1
std
a1 (x)D + a0 (x) from (48), the coefficient of P
in D
LP (P ) is

n − 1 ′′
(n − 1)(n − 2)
(4β) + (n − 1) −2β(n − 2) ≡ 0
a1 (x) + (n − 1)a′0 (x) =
2
2
!

identically for all n and β (formalized in Lean 4 as bn_std_intertwiner_obstruction_zero).
n−1 P ) where
std
Thus Dn−1 Lstd
P (P ) = Lout (D
Lstd
out Q


= (x − 1)Q + 2β(x − 1) + (2n + 2)x + 1 Q′ +
2

′′

2

1
2βnx + β + n +
2


2 !

Q.

Substituting Q(x) = e−βx R(x) removes β from the first-order term completely and conjugates
1
1
std
std
2
2 (Lout − β − 4 ) to the pure Jacobi–Schrödinger operator Jn,β in (22) on L ([−1, 1], Wn (x) dx),
Wn (x) = (1 − x)n+1/2 (1 + x)n−1/2 (defined as the Friedrichs extension of its symmetric form on

C ∞ ([−1, 1])), where the β + 41 shift cancels identically: 12 (n+ 12 )2 + β − β − 14 = n(n+1)
.
2
std ) = 1 (E (hstd ) − β − 1 ) : j ≥ n − 1
To prove the exact bijective isospectrality spec(Jn,β
j 2β,2n
2
4
rigorously (including domain and endpoint conditions at x = ±1), observe that (Lstd
P − E)P = 0
is a Fuchsian ODE on C with regular singular points only at x = ±1:
• At x = +1, the indicial equation is 2ρ(ρ − 1) + 5ρ = 0, giving ρ ∈ {0, − 23 }; the singular branch
(1 − x)−3/2 yields ψ = wP ∼ (1 − x)−1/2 ∼ θ−1 ∈
/ L2 ((0, π), dθ), so every L2 -eigenfunction ψj
selects ρ = 0 (holomorphic at x = +1).
• At x = −1, the indicial equation is −2ρ(ρ−1)−3ρ = 0, giving ρ ∈ {0, − 12 }; the singular branch
(1 + x)−1/2 yields ψ = wP = O(1) ̸= 0 at θ = π, violating the even-2π-antiperiodic boundary
condition ψ(π) = 0, so every eigenfunction ψj ∈ Dom(hstd
2β,2n ) selects ρ = 0 (holomorphic at
x = −1).
Because Pj (x) := ψj (arccos x)/w(x) has no finite singularities outside {−1, +1} and is holomorphic
at both ±1, Pj is an entire function on C (in particular Pj ∈ C ∞ ([−1, 1])). Hence Rj (x) :=
eβx Dn−1 Pj (x) is also entire and smooth on [−1, 1]; since Wn (x) = (1−x)n+1/2 (1+x)n−1/2 vanishes
22


1
(1 − x2 )|R′ |2 Wn dx < ∞,
at x = ±1 for all n ≥ 1, every R ∈ C ∞ ([−1, 1]) satisfies R ∈ L2 (Wn ), −1
std ) and J std R = 1 (E − β − 1 )R . For
and (1 − x2 )Wn (x)R′ (x) x=±1 = 0, so Rj ∈ Dom(Jn,β
j
j
n,β j
2
4
std
j ≥ n − 1, ψj ∈
/ Vn−1 = wPn−2 implies Pj ∈
/ Pn−2 , hence Rj ̸≡ 0, proving the forward inclusion
1
1
std ) (which already implies λ
std
(E
−β
−
)
:
j
≥
n−1
⊆
spec(J
j
min (−LBn ,β |L2 ) ≥ λmin (Jn,β )).
n,β
2
4

R

std

std −µ)R = 0 has regular singular points only at x = ±1, with
Conversely, the Fuchsian ODE (Jn,β
1
/ L2 (Wn )) and {0, −(n− 12 )} at x = −1
indicial exponents {0, −(n+
2 )} at x = +1 (singular branch ∈
R
2
′
2
(singular branch fails (1 − x )|R | Wn dx < ∞ for every n ≥ 1). Thus every eigenfunction R ∈
std ) with eigenvalue µ is also entire on C. Integrating Q(x) := e−βx R(x) exactly n−1 times
Dom(Jn,β
std
produces an entire function P0 with Dn−1 P0 = Q, whence Dn−1 (Lstd
P − E)P0 = (Lout − E)Q = 0
(E := 2µ + β + 41 ), so (Lstd
P − E)P0 =: q ∈ Pn−2 . For every k ∈ {0, . . . , n − 2} with Ek = E,
self-adjointness of hstd
on
w · C ∞ ([−1, 1]) gives ⟨ψk , wq⟩L2 = ⟨(hstd
2β,2n
2β,2n − Ek )ψk , wP0 ⟩L2 = 0,
so by the Fredholm alternative on the finite-dimensional space Pn−2 there exists p ∈ Pn−2 with
n−1 P = Q ̸≡ 0, so P ∈
(Lstd
/ Pn−2 ) yields
P − E)p = q. Setting P := P0 − p (still entire, with D
std
std
an eigenfunction wP ∈ Dom(h2β,2n ) \ Vn−1 with eigenvalue E; by simplicity of Sturm–Liouville
eigenvalues on (0, π), E cannot equal any Ek (k ≤ n − 2), so E = Ej for some j ≥ n − 1. This
std ) identically for all
establishes exact bijective isospectrality and λmin (−LBn ,β L2 ) = λmin (Jn,β
std
n ≥ 1 and β ≥ 0.

6.3

Exact Liouville normal form, non-asymptotic floor, and sharp quadratic
asymptotics

std
Set x = cos θ (θ ∈ (0, π)), so Wn (cos θ) sin θ dθ = 22n+1 sin2n+2 2θ cos2n 2θ dθ. Conjugating Jn,β
std unitarily onto − 1 ∂ 2 + U std (θ) on L2 ((0, π), dθ), where
by S(θ) := sinn+1 2θ cosn 2θ maps Jn,β
n,β
2 θ
′′

std (θ) = 1 S (θ) + V std (cos θ). Direct differentiation of S(θ) gives
Un,β
n,β
2 S(θ)

n(n + 1)
(2n + 1)2
S ′′ (θ)
n(n − 1)
=
−
.
+
S(θ)
4
4 sin2 (θ/2) 4 cos2 (θ/2)
2

Adding n(n+1)
cancels the n2 and n constants identically ( n(n+1)
− (2n+1)
= − 18 , formalized in
2
2
8
n(n+1)
n(n−1)
Lean 4 as bn_std_liouville_constant_cancellation), and splitting 8 sin
2 (θ/2) + 8 cos2 (θ/2) =
n(n−1)
+ 4 sin2n(θ/2) (via sin−2 2θ + cos−2 2θ = 4 sin−2 θ) gives the exact finite-n Liouville potential
2 sin2 θ
std
Un,β
(θ)

n(n − 1) β 2
n
1
=
+
sin2 θ +
− β cos θ +
2
2
2
2
2 sin θ
4 sin (θ/2)


1
− .
8

(49)

Non-asymptotic floor (23). Fix θ ∈ (0, π) and write c = cos θ ∈ (−1, 1). As a convex quadratic
2
2
in β, sin2 θ β 2 − (c + 21 )β attains its global minimum over β ∈ R at − (c+1/2)
. Combining terms
2(1−c2 )
2
over 2(1 − c ) and applying the exact identity 4(n(n − 1) + n(1 + c)) − (2c + 1)2 = 4(n − 1)(n +
1 + c) + 4(1 − c2 ) − 1 (formalized in Lean 4 as bn_std_liouville_numerator_identity) gives,
for every n ≥ 2, β ∈ R, and c ∈ (−1, 1):
std
Un,β
(θ) ≥

n(n − 1) + n(1 + c) − (c + 21 )2 1
(n − 1)(n + 1 + c) − 14
3
−
=
+
2
2
2(1 − c )
8
2(1 − c )
8
1
n(n − 1) − 4
3
n(n − 1) 1
>
+ =
+ ,
2
8
2
4

since (n − 1)(n + 1 + c) − 14 > n(n − 1) − 41 > 0 and 0 < 1 − c2 ≤ 1. Because − 21 ∂θ2 ≥
0, this proves (23); subtracting 2n−1
= N 4−2 gives
4
(bn_std_exceeds_adj_floor_all_n_ge_2).

23

(n−1)2
2

≥

1
2

> 0 for every n ≥ 2


Sharp Θ(n2 ) asymptotics (24). At β = λn, (49) gives the lower bound (using 4 sin2n(θ/2) −
β(cos θ + 21 ) − 18 ≥ n4 − 23 λn − 18 = O(n)):
2 2

λ n
2
• For 0 ≤ λ ≤ 1: since s 7→ n(n−1)
2s + 2 s is decreasing on s = sin θ ∈ (0, 1] for λn ≤
2
π
2
its minimum is 1+λ
2 n + O(n) at θ∗ = 2 .
2 2

p

n(n − 1),

• For λ ≥ 1: by AM–GM, n(n−1)
+ λ 2n sin2 θ ≥ λn n(n − 1) = λn2 + O(n), with equality at
2 sin2 θ
√
n(n−1)
sin2 θ∗ =
∈ (0, 1].
λn
p

std (θ) with a smooth unit-norm Gaussian
For the matching upper bound, testing − 12 ∂θ2 + Un,λn
wavepacket of width n−1/2 centered at θ∗ = π2 (λ ≤ 1) or θ∗ = arcsin(λ−1/2 ) (λ ≥ 1) has kinetic
std (θ ) + O(n), proving (24).
energy O(n) and potential expectation Un,λn
∗

Proof of (c). By (23), L2std (SO(2n + 1)) lies strictly above N 4−2 for every n ≥ 2 and β ≥ 0.
Every remaining nontrivial root-lattice irrep τ ̸= triv, std of Bn satisfies C2 (τ ) ≥ C2 (adj) =
2n − 1 = N − 2, giving λnon-class
(SO(2n + 1), β) ≥ N 4−2 . Comparing 14 with the exact large-N
1
√
p
class-gap limits of Proposition 2.1(d) ( 21 1 − λ2 for λ < 1 and 12 λ(λ − 1) for λ > 1) yields
√

√

strict class dominance throughout λ ∈ ( 23 , 1+2 2 ) in the large-N limit, matching Dn = SO(2n)
identically.
□

7

Formal Verification, Zero-Float Certification, and Open Problems

7.1

Three-layer verification architecture

All results in this paper are backed by a three-layer verification suite:
1. Zero-float 65-digit outward-rounded interval certificate (scripts/verify_zero_float.py).
Verified by AST inspection to contain zero Python floating-point literals, zero float() calls,
and zero complex literals (AST=(0,0,0)), the script uses exact Fraction/SymPy arithmetic
together with 65-digit outward-rounded mpmath.iv interval arithmetic (with a read-only
–check verification mode) to certify: (i) the Cayley and Resolvent algebraic cancellations and
4
the Sp(n) threshold improvement λSp
× − 3 ∈ [0.094096199528116 . . .]; (ii) symbolic zero-residual
verification of the Daleckii–Krein Cayley–Chebyshev eigenfunctions Gk (y) for k = 1, . . . , 8 in
Q(a, z) and the Sp(n) Casimir-ordering inversion across λ ∈ {0, 21 , 54 , 1, 54 , 43 , 32 , 2, 3}; (iii) exact arc-localized brackets for λ ∈ {2, 52 , 3, 4, 6, 10} (enclosing arcsin(λ−1/2 ) via a posteriori
outward-rounded iv.sin monotonicity); and (iv) 16 rigorous Temple–Kato two-sided enclostd
sures of λstd
min (Bn , λn) = λmin (Jn,λn ) directly from the exact rational-recurrence pentadiagonal
Jacobi matrix in pure mpmath.iv. An untrusted mp.eigh oracle provides only a candidate
trial vector v0 and shift; the Rayleigh quotient, infinite-dimensional residual, Cauchy–Schwarz
tail decoupling, Sylvester LDLT pentadiagonal inertia check certifying λ1 (Hlb ) > λLB
1 , and
Temple lower bound are all computed strictly in outward-rounded mpmath.iv with zero ad-hoc
pads in the Temple enclosure, achieving true computed half-widths ≤ 2.42 × 10−62 across all
16 cases (Table 2).
2. Lean 4.36.0 formalization (lean/NonClassGWWSpectral.lean). Twenty standalone pure-Init
theorems compiled with -DwarningAsError=true, zero sorry, and standard core axioms only
([propext, Classical.choice, Quot.sound]), formally certifying the pure natural/integer
algebraic identities and inequalities underlying the paper: the Cayley and Resolvent cancellations, negative-dimension duality, the λ = 34 Sp(n) crossing threshold, Daleckii–Krein rational
parametrization and Casimir-ordering inversion, the 2 × 2 block criterion, the inductive Bn Λn
Casimir and QES trace cancellation, the vanishing of the Dn−1 intertwiner obstruction, the
24


Table 2: Selected 12 of 16 outward-rounded mpmath.iv Temple enclosures of λstd
min (SO(2n +
std ) (n = 3 omitted; all 16 cases with true computed half-widths ≤ 2.42 × 10−62
1), λn) = λmin (Jn,λn
+ 14 and doubled
are recorded in the JSON certificate), compared with the Liouville floor n(n−1)
2
N −2
adjoint floor 4 .
n (N = 2n + 1)

λ

β = λn

Certified λstd
min (12 digits)

Temple radius

Liouville floor

Adjoint floor

2 (5)
2 (5)
2 (5)
2 (5)
5 (11)
5 (11)
5 (11)
5 (11)
10 (21)
10 (21)
10 (21)
10 (21)

0
1/2
1
2
0
1/2
1
2
0
1/2
1
2

0
1
2
4
0
5/2
5
10
0
5
10
20

3.00000000000
3.04391069880
3.84305316056
7.26870627212
15.0000000000
16.7538025307
23.9825430954
48.4178651599
55.0000000000
64.5600481748
97.2884284362
196.968065012

≤ 2.42 × 10−62
≤ 2.42 × 10−62
≤ 2.42 × 10−62
≤ 2.42 × 10−62
≤ 2.42 × 10−62
≤ 2.42 × 10−62
≤ 2.42 × 10−62
≤ 2.42 × 10−62
≤ 2.42 × 10−62
≤ 2.42 × 10−62
≤ 2.42 × 10−62
≤ 2.42 × 10−62

1.25
1.25
1.25
1.25
10.25
10.25
10.25
10.25
45.25
45.25
45.25
45.25

0.75
0.75
0.75
0.75
2.25
2.25
2.25
2.25
4.75
4.75
4.75
4.75

Liouville constant and numerator identities, the unconditional elimination n(n−1)
+ 41 > 2n−1
2
4
√

√

√

for all n ≥ 2, and the critical-window ordering 23 < 1 < 2+4 5 < 1+2 2 < 43 . (All analytic, complex-analytic, and operator-theoretic steps are proved in Sections 2–6 and are not
formalized in Lean.)
3. Matrix and spectral test suite (tests/test_cycle46.py). Fifty-three tests passing under
pytest -W error verifying finite-N Cayley and Resolvent identities on random non-diagonal
matrices of U(N ), SU(N ), SO(N ), Sp(n) to < 10−11 , exact FFT/DST Daleckii–Krein spectra
across all phases (including the critical λ = 1 threshold eigenvalue K1 (tan 2θ ) = tan 2θ and
unitary conjugation on H⊥ ), the exact finite-N U(N ) ↔ SO(N + 1) class-gap identity (28)
and exact tridiagonal/Dn -Liouville reductions of Proposition 2.1, the exact Stieltjes transform
e > 0 of Lemma 2.2, orbital Laplacian normalizations, exact Toeplitz
and exterior barrier Ψ
λ
std
Schur-positivity ZSU(N ) (β) > ZU(N ) (β), and 12-digit isospectrality between hstd
2β,2n and Jn,β .

7.2

Open problems

1. Exact weak-coupling non-class limit and factor-of-8 gap. Theorem 1.3 pins λnon-class
/N to
1
λ2
λ2
λ
[ 8(λ−1) , λ] on U(N ) and [ 16(λ−1) , 2 ] on SO(N ), Sp(n) for λ ≥ 2. Does the true planar nonclass gap coincide with the Daleckii–Krein / Cayley ceiling max(1, λ) (resp. 12 max(1, λ)) across
all λ ≥ 0, or can multi-matrix (non-functional) adjoint modes dip below max(1, λ)?
2. Exact Sp(n) class/non-class crossing point. If limn→∞ λ1non-class (Sp(n); λn)/(2n) = λ2 for λ > 1,
√

2+ 5 4
4
4
Sp
then λSp
c = 3 is exact. Proving or disproving λc = 3 (currently bracketed in [ 4 , 3 ] ≈
[1.0590, 1.3333]) remains open.

3. Unconditional SU(N ) class-gap floor and multi-plaquette coupling. pEstablishing the weakcoupling class-gap lower bound lim inf N →∞ λclass
(SU(N ); λN )/N ≥ λ(λ − 1) directly from
1
the constrained det U = 1 log-gas would remove the mild class-gap condition in Theorem 1.3
for SU(N ). Extending the finite-N Cayley and Resolvent identities to coupled two-plaquette
and ladder lattice Yang–Mills models is a natural next frontier.

25


References
[1] G. W. Anderson, A. Guionnet, and O. Zeitouni, An Introduction to Random Matrices, Cambridge Studies in Advanced Mathematics 118, Cambridge University Press, 2010.
[2] J. Baik and E. M. Rains, Algebraic aspects of increasing subsequences, Duke Math. J. 109
(2001), 1–65.
[3] G. M. Cicuta, Topological expansion for SO(N ) and Sp(2n) gauge theories, Lett. Nuovo
Cimento 35 (1982), 87–92.
[4] Yu. L. Daleckii and S. G. Krein, Integration and differentiation of functions of Hermitian
operators and applications to the theory of perturbations, Voronezh. Gos. Univ. Trudy Sem.
Funkcional. Anal. 1 (1956), 81–105.
[5] F. J. Dyson, A Brownian-motion model for the eigenvalues of a random matrix, J. Math.
Phys. 3 (1962), 1191–1198.
[6] D. J. Gross and E. Witten, Possible third-order phase transition in the large-N lattice gauge
theory, Phys. Rev. D 21 (1980), 446–453.
[7] K. Johansson, On fluctuations of eigenvalues of random Hermitian matrices, Duke Math. J.
91 (1998), 151–204.
[8] T. Kato, Perturbation Theory for Linear Operators, Classics in Mathematics, Springer-Verlag,
Berlin, 1995.
[9] T. Lévy and M. Maïda, Central limit theorem for the heat kernel measure on the unitary
group, J. Funct. Anal. 259 (2010), 3163–3204.
[10] R. L. Mkrtchyan, The equivalence of Sp(2N ) and SO(−2N ) gauge theories, Phys. Lett. B
105 (1981), 174–176.
[11] A. V. Turbiner, Quasi-exactly-solvable problems and sl(2) algebra, Comm. Math. Phys. 118
(1988), 467–474.
[12] S. R. Wadia, N = ∞ phase transition in a class of exactly soluble model lattice gauge theories,
Phys. Lett. B 93 (1980), 403–410.

26
