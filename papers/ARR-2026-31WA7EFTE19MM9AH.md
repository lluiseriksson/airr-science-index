# S3 Exterior-Wedge Duality, Seniority-Zero Optimality, and Exact Bounds for Fermionic Reduced Density Matrices

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-31WA7EFTE19MM9AH/](https://airr.science/papers/ARR-2026-31WA7EFTE19MM9AH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-31WA7EFTE19MM9AH/ARR-2026-31WA7EFTE19MM9AH-v1.pdf](https://airr.science/papers/ARR-2026-31WA7EFTE19MM9AH/ARR-2026-31WA7EFTE19MM9AH-v1.pdf)
- **AIRR Identifier:** `ARR-2026-31WA7EFTE19MM9AH` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, ymgenioc88
- **AIRR-RATING-1.4 Screening:** 5.40/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202631wa7efte19mm9ah.v1](https://n2t.net/ark:/77985/a1arr202631wa7efte19mm9ah.v1)

## How to Cite

> Lluis Eriksson (2026). S3 Exterior-Wedge Duality, Seniority-Zero Optimality, and Exact Bounds for Fermionic Reduced Density Matrices. AIRR.SCIENCE, ARR-2026-31WA7EFTE19MM9AH (v1). https://airr.science/papers/ARR-2026-31WA7EFTE19MM9AH/

```bibtex
@article{arr_2026_31wa7efte19mm9ah,
  author  = {Lluis Eriksson},
  title   = {{S3 Exterior-Wedge Duality, Seniority-Zero Optimality, and Exact Bounds for Fermionic Reduced Density Matrices}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-31WA7EFTE19MM9AH (v1)},
  url     = {https://airr.science/papers/ARR-2026-31WA7EFTE19MM9AH/},
}
```

## Abstract

Let _M,N^(K) denote the supremum of the largest eigenvalue of the K-particle fermionic reduced density matrix _ ^(K) (normalized so that _ ^(K) = NK) over all unit N-fermion states ^N(^M). Building on the classical dualities and AGP calculations of Carlson and Keller (1961), Yang (1962), Coleman (1963, 1965), and Sasaki (1965), and motivated by recent leading-order progress of Reuvers (2026), we strictly separate classical reformulations from new results and provide exact computational certificates. First, we package the classical Carlson-Keller and Coleman dualities into the S_3-symmetric exterior-wedge functional W_ (K, N-K, M-N) (Proposition~ thm:s3), obtaining parameter monotonicity, trivial boundaries, and exact identification of fixed-hole-count regimes M - N = r with fixed-particle regimes _M,K+r^(K) = _M,K+r^(r). Second, we give an elementary two-coordinate Cauchy-Schwarz proof of the seniority-zero disjoint-partition maximum P_ (k,p,q) = Y(k,p,q):= (k+p)!(k+q)!(p+q)!k!p!q!(k+p+q)! (recovering the classical AGP spectrum of Coleman 1965) together with full complex gauge rigidity for k,p,q 1 via Johnson-graph connectivity (Theorem~ thm:sen0), plus the multi-factor value formula (Remark~ rem:multifactor). Third, we give a unified self-contained derivation of _M,N^(2) = Y(1, (N-2)/2, (M-N)/2) (recovering Sasaki's 1965 _M = N/2 limit), isolating the explicit rational deficit m^2+(m-2n)^2-m-14m(m-1) 1/8 (approaching 1/4 at half-filling, with _m 1/4) below Yang's 1962 bound for even M = 2m and odd N = 2n+1, and recording the two-hole and reduced K=3 consequences (Theorem~ thm:k2). Fourth, we prove the exact three-phase maximum of _ (_ ^(3)) over all grand-canonical pairing BCS states on M = 2m modes (m 3) and all mean pair counts = N /2 [0, m]: ^2/4 on [0,2], 1 on [2, 2 + 1m-2], and (-1)(m-)m-1 + (-1)^2(m-1)^2 on (2 + 1m-2, m) (and 1 at = m), establishing an

## Full Text

AIRR.SCIENCE · ARR-2026-31WA7EFTE19MM9AH v1 [Mathematics] 20 Dec 2026

S3 Exterior-Wedge Symmetry, Seniority-Zero Optimality,
and Exact Bounds for Fermionic Reduced Density
Matrices
Lluis Eriksson
December 2026

Abstract
(K)

Let ΛM,N denote the supremum of the largest eigenvalue of the K-particle fermionic reduced

(K)
(K)
N
density matrix γψ (normalized so that Tr γψ = K
) over all unit N -fermion states ψ ∈
ΛN (CM ). Building on the classical dualities and AGP calculations of Carlson and Keller (1961),
Yang (1962), Coleman (1963, 1965), and Sasaki (1965), and motivated by recent leading-order
progress of Reuvers (2026), we strictly separate classical reformulations from new results and
provide exact computational certificates. First, we package the classical Carlson-Keller and
Coleman dualities into the S3 -symmetric exterior-wedge functional WC (K, N − K, M − N )
(Proposition 2), obtaining parameter monotonicity, trivial boundaries, and exact identification of
(K)
(r)
fixed-hole-count regimes M − N = r with fixed-particle regimes ΛM,K+r = ΛM,K+r . Second, we
give an elementary two-coordinate Cauchy-Schwarz proof of the seniority-zero disjoint-partition
maximum PC (k, p, q) = Y (k, p, q) := (k+p)!(k+q)!(p+q)!
(recovering the classical AGP spectrum
k!p!q!(k+p+q)!
of Coleman 1965) together with full complex gauge rigidity for k, p, q ≥ 1 via Johnson-graph
connectivity (Theorem 4), plus the multi-factor value formula (Remark 5). Third, we give a unified
(2)
self-contained derivation of ΛM,N = Y (1, ⌊(N − 2)/2⌋, ⌊(M − N )/2⌋) (recovering Sasaki’s 1965
2

2

−m−1
supM = ⌊N/2⌋ limit), isolating the explicit rational deficit m +(m−2n)
≥ 1/8 (approaching
4m(m−1)
1/4 at half-filling, with lim inf m→∞ ≥ 1/4) below Yang’s 1962 bound for even M = 2m and
odd N = 2n + 1, and recording the two-hole and reduced K = 3 consequences (Theorem 6).
(3)
Fourth, we prove the exact three-phase maximum of λmax (γBCS ) over all grand-canonical pairing
BCS states on M = 2m modes (m ≥ 3) and all mean pair counts µ = ⟨N̂ ⟩/2 ∈ [0, m]: µ2 /4
(µ−1)2
1
1
on [0, 2], 1 on [2, 2 + m−2
], and (µ−1)(m−µ)
+ (m−1)
2 on (2 + m−2 , m) (and 1 at µ = m),
m−1
establishing an asymptotic 1/ρ enhancement (2× at half-filling) of the Phase III frozen-pair
state over the uniform BCS state (Theorem 7). Fifth, we prove a hyperplane-splitting reduction
(Theorem 8) yielding unconditionally that WC (k, k, k) ≤ 34 WC (k − 1, k, k) for all k ≥ 1 (improving
(3)
the standard recursive contraction factor 2 to 4/3), that 43 ≤ WC (3, 3, 3) = Λ9,6 ≤ 16
9 , and that
2
3
9
∥Tα ∥op ≤ 4/3 for every 3-form α ∈ Λ (C ) of 1-RDM rank at most 8. Sixth, we construct
zero-float pure-integer Bott-Morse local Hessian certificates at candidate AGP points for (3, 3, 3)
(value 4/3, Afull ∈ M252 (Z)) and (4, 4, 4) (value 12/5, M0 ∈ M495 (Z)), verifying exact minimal
polynomials, Vandermonde multiplicities, Lie-algebra orbit nullities, and strict local spectral
gaps over both R and C (Theorem 10). We conclude with the open conjecture WC (a, b, c) =
Y (⌊a/2⌋, ⌊b/2⌋, ⌊c/2⌋) (Conjecture 11), tested numerically on 5 genuinely open triples (min ≥ 3)
alongside 10 base/reduced checks and 7 exact rational Rayleigh witnesses.

1

Introduction

In his foundational 1962 paper on off-diagonal long-range order (ODLRO), C. N. Yang [2] characterized superconductivity and superfluidity by the appearance of macroscopically large eigenvalues
in fermionic K-particle reduced density matrices (RDMs). For a system of N identical fermions
occupying a single-particle Hilbert space H ∼
= CM with orthonormal basis {e1 , . . . , eM } and canonical
†
N
M
creation and annihilation operators {ci , ci }M
i=1 , normalize the K-RDM of a unit state ψ ∈ Λ (C )
1


by

[M ]
,
K
!

(K) 
γψ I,J := ⟨ψ | c†I cJ | ψ⟩,

I, J ∈

(1)

where for I = (i1 < · · · < iK ) we set c†I := c†i1 · · · c†iK and cJ := cjK · · · cj1 . Under this normalization,
(K)

γψ

(K)

is positive semidefinite with Tr γψ

N
= K
. The central extremal quantity is

(K)

ΛM,N :=
(K)

The unnormalized convention Γψ


sup

ψ∈ΛN (CM )
∥ψ∥=1

(K) 

λmax γψ

(2)

.

with trace N !/(N − K)! simply multiplies (2) by K!.
(K)

Classical structural results underpin this problem. Carlson and Keller [1] proved that γψ

and

(N −K)
γψ
share identical nonzero eigenvalues with multiplicities. Coleman [3] developed particle-hole

duality (relating N fermions to M − N holes) and analyzed K = 2 via the canonical skew-normal
(2)
−N +2)
(geminal) form of a 2-form. Yang [2] proved the universal upper bound ΛM,N ≤ N (M2M
(in our

N
trace- 2 normalization), attained whenever both M = 2m and N = 2n are even by the uniform
antisymmetrized geminal power (AGP) state. Coleman [4] computed the reduced density matrix
eigenvalue spectrum of general AGP wavefunctions (including the uniform case yielding Y (k, p, q)).
(2)
Sasaki [5] established supM ≥N ΛM,N = ⌊N/2⌋ for every N ≥ 2 (both even and odd). For general
K ≥ 3, Yang conjectured that the leading-order scaling is Θ(N ⌊K/2⌋ ) attained by paired condensates.
Recently, Reuvers [6] proved a quantitative de Finetti theorem for fermion pairs with optimal O(1/N )
error, resolving Yang’s conjecture to leading
√ order in N for every K away from the nearly-filled
regime 1 − N/M ≲ N −1/2 (i.e., M − N ≲ N ). Exact finite-size values and global maximizers for
K ≥ 3 remain open.
To ensure strict priority calibration, Table 1 separates classical ingredients from new contributions
in this manuscript:
Table 1: Explicit separation between classical prior art and new contributions.
Result

Classical ingredient

New contribution

Prop. 2 (S3 symmetry)
Thm. 4 (seniority-zero)
Thm. 6 (exact K = 2)
Thm. 7 (K = 3 BCS)
Thm. 8 (hyperplane)
Thm. 10 (Bott-Morse)

Carlson-Keller [1], Coleman [3]
Uniform AGP spectrum [4]
Geminal form [3], Sasaki [5]
Wick pairing decomposition
(a−1)
Contraction Na ΛM −1,N −1
Local AGP candidate points

Exterior-wedge packaging, (c), (e)
Elementary 2-coord CS proof + C rigidity
Explicit deficit (16), K = 3 reduction (d)
Exact 3-phase max + transition µ∗ (m)
Factor 2 → 4/3, W (3, 3, 3) ≤ 16/9, rank ≤ 8
Exact Z-matrix local Hessian certificates

We summarize the six results in order:
1. Exterior-wedge reformulation of classical dualities (Proposition 2). Combining
(K)
Carlson-Keller [1] and Coleman [3] in exterior-algebra form yields ΛM,N = WC (K, N − K, M −
N ), which is S3 -symmetric in (a, b, c) = (K, N − K, M − N ), monotone in each argument,
identically 1 when min(a, b, c) ≤ 1, and maps fixed-hole-count regimes M − N = r identically
(K)
(r)
to fixed-particle regimes ΛM,K+r = ΛM,K+r .
2. Seniority-zero optimality and rigidity (Theorem 4). For all integers k, p, q ≥ 0 with
m = k + p + q, we give an elementary two-coordinate Cauchy-Schwarz symmetrization proof
that the complex disjoint-partition maximum equals
(k + p)!(k + q)!(p + q)!
Y (k, p, q) :=
=
k! p! q! (k + p + q)!

k+p k+q 
k
k
,
k+p+q 
k

(3)

establishing full complex gauge rigidity for k, p, q ≥ 1 via Johnson-graph connectivity (and
recording the multi-factor value formula in Remark 5).
2


3. Unified K = 2, two-hole, and reduced K = 3 formulas (Theorem 6). Building on
Coleman’s canonical geminal decomposition [3] and Theorem 4, we give a self-contained proof of
(2)
ΛM,N = Y (1, ⌊(N − 2)/2⌋, ⌊(M − N )/2⌋) for all 2 ≤ N ≤ M (recovering Sasaki’s [5] supremum
⌊N/2⌋). Whenever M = 2m is even and N = 2n + 1 is odd (m ≥ 2, 1 ≤ n ≤ m − 1),
2
2 −m−1
we isolate the explicit deficit m +(m−2n)
≥ 18 (approaching 1/4 at half-filling, with
4m(m−1)
(K)

lim inf m→∞ ≥ 1/4) below Yang’s 1962 bound, settle the two-hole regime ΛM,M −2 , and record
(3)

(2)

the exact K = 3 reduction ΛM,N = ΛM −1,N −1 whenever min(N − 3, M − N ) ≤ 2.
4. Exact three-phase K = 3 BCS maximum (Theorem 7). For every grand-canonical
pairing BCS state on M = 2m modes (m ≥ 3) with mean pair count µ = ⟨N̂ ⟩/2 ∈ [0, m], we
(3)
prove the exact maximum of λmax (γBCS ) across all three phases: µ2 /4 for 0 ≤ µ ≤ 2, 1 for
(µ−1)2
1
∗
2 ≤ µ ≤ µ∗ (m) := 2 + m−2
, and (µ−1)(m−µ)
+ (m−1)
2 for µ (m) < µ < m (with value 1 at
m−1
µ = m). At fixed filling ρ = µ/m ∈ (0, 1), the Phase III frozen-pair state (p1 = 1) exceeds the
uniform unpolarized BCS state by an asymptotic factor 1/ρ (2× at half-filling).
5. Hyperplane reduction and universal equal-degree contraction (Theorem 8). Splitting
any unit form along the lowest-eigenvalue mode of its 1-RDM yields a 2 × 2 matrix reduction
in terms of (M − 1)-mode constants. Consequently, WC (a, b, c) ≤ 34 max(L0 , L1 , L2 ) whenever
1 ≤ a ≤ b ≤ c (in particular WC (k, k, k) ≤ 34 WC (k − 1, k, k) for every k ≥ 1, improving
the standard recursive contraction factor 2 to 4/3). For (3, 3, 3), this proves unconditionally
that ∥Tα ∥2op ≤ 4/3 for every 3-form α ∈ Λ3 (C9 ) of 1-RDM rank at most 8, and that 43 ≤
(3)

WC (3, 3, 3) = Λ9,6 ≤ 16
9 ≈ 1.7778.
6. Exact integer Bott-Morse local Hessian certificates (Theorem 10). For two representative open triples outside K = 2 reduction, (3, 3, 3) (M = 9, N = 6, K = 3) and (4, 4, 4)
(M = 12, N = 8, K = 4), we certify by pure-integer arithmetic that the candidate AGP
points attaining values 4/3 and 12/5 are strict Bott-Morse local maxima over both R and C,
with exact minimal polynomials, Vandermonde-certified multiplicities, exact Lie-algebra orbit
nullities (27 real and 29 imaginary for (3, 3, 3); 30 real and 35 imaginary for (4, 4, 4)), and
explicit local spectral gaps.
The arithmetic certificates are reproducible with zero floating-point operations, cross-checked
by independent numerical optimization and unit tests, and accompanied by pure-Init Lean 4.36.0
proofs verifying the underlying integer and natural-number polynomial identities.

2

S3 Exterior-Wedge Symmetry

Equip Λr (CM ) with the standard Hermitian inner product making the ordered wedge products
P
]
{eI : I ∈ [M
ΛM (CM ). For any α = |I|=K αI eI ∈
r } orthonormal, and write volM := e1 ∧· · ·∧eM ∈
P
ΛK (CM ), define the smeared annihilation operator cα := |I|=K αI cI : ΛN (CM ) → ΛN −K (CM ),
whose adjoint is the exterior-multiplication operator c†α (β) = α ∧ β.
Definition 1. For integers a, b, c ≥ 0 with M = a + b + c, define
WC (a, b, c) :=

2

max

α∈Λa (CM ), ∥α∥=1
β∈Λb (CM ), ∥β∥=1
γ∈Λc (CM ), ∥γ∥=1

⟨α ∧ β ∧ γ, volM ⟩ ,

(4)

and define WR (a, b, c) identically over RM . (When M = 0, WC (0, 0, 0) := 1.)
Proposition 2 (Exterior-Wedge Reformulation of Classical Dualities). For all integers M ≥ 0 and
0 ≤ K ≤ N ≤ M , set (a, b, c) = (K, N − K, M − N ). Then:
(K)

(a) ΛM,N = WC (K, N − K, M − N ) = max∥α∥ΛK =1 ∥α ∧ (·) : ΛN −K (CM ) → ΛN (CM )∥2op .
3


(b) WC (a, b, c) and WR (a, b, c) are completely S3 -symmetric in (a, b, c), and are invariant under
U (M ) and O(M ), respectively. (The b ↔ c swap recovers the spectral equality of Carlson and
Keller [1], and swaps involving c = M − N encode Coleman’s particle-hole duality [3].)
(c) Monotonicity: WC (a, b, c) ≤ WC (a + 1, b, c) for all a, b, c ≥ 0 (and hence monotone nondecreasing in each of a, b, c by (b)).
(d) Trivial boundary: WC (a, b, c) = WR (a, b, c) = 1 whenever min(a, b, c) ≤ 1.
(e) Nearly-filled hole duality: For all r, K ≥ 0 and M ≥ K + r,
(K)

(K)

(r)

ΛM,M −r = ΛM,K+r = ΛM,K+r .
(K)

Proof. (a) Because γψ

(K)

(K)

is Hermitian, its transpose (γψ )T = γψ

(5)
shares the exact same real

(K)
spectrum and maximum eigenvalue as γψ . For any unit ψ ∈ ΛN (CM ) and unit α ∈ ΛK (CM ), using
P
P
c†α = I αI c†I and cα = J αJ cJ ,
(K)

⟨α | (γψ )T | α⟩ =

X

2

αI αJ ⟨ψ | c†I cJ | ψ⟩ = cα ψ ΛN −K

I,J

=

max

∥β∥ΛN −K =1

⟨β, cα ψ⟩

2

=

max

∥β∥ΛN −K =1

2

⟨α ∧ β, ψ⟩ .

Taking the supremum over unit ψ ∈ ΛN (CM ) and identifying ψ with a unit c-form γ ∈ Λc (CM ) via the
antilinear Hodge star ⋆ : ΛN (CM ) → ΛM −N (CM ) (an isometry satisfying |⟨η, ⋆−1 γ⟩| = |⟨η ∧γ, volM ⟩|)
yields
2
(K)
max
⟨α ∧ β ∧ γ, volM ⟩ = WC (K, N − K, M − N ).
ΛM,N =
∥α∥=∥β∥=∥γ∥=1

Interchanging the order of maximization over ψ and α gives max∥α∥=1 ∥α ∧ (·)∥2op . Compactness of
the unit spheres and continuity ensure every maximum is attained.
(b) Permuting homogeneous factors inside α ∧ β ∧ γ multiplies the wedge product only by ±1,
leaving |⟨α ∧ β ∧ γ, volM ⟩|2 unchanged. Any U ∈ U (M ) acts isometrically on each Λr (CM ), preserves
the wedge product, and multiplies volM by det(U ) with | det(U )| = 1. The real proof uses O(M )
and | det(O)| = 1.
(c) Embed CM ,→ CM +1 = CM ⊕ CeM +1 isometrically. Given optimal unit forms α ∈ Λa (CM ),
β ∈ Λb (CM ), γ ∈ Λc (CM ), set α̃ := α ∧ eM +1 ∈ Λa+1 (CM +1 ). Then ∥α̃∥ = ∥α∥ = 1, and
⟨α̃ ∧ β ∧ γ, volM +1 ⟩

2

= ⟨(α ∧ β ∧ γ) ∧ eM +1 , volM ∧ eM +1 ⟩

2

= WC (a, b, c).

Hence WC (a, b, c) ≤ WC (a + 1, b, c).
(d) By (b), assume a ≤ 1. If a = 0, α is a unit scalar and |⟨β ∧γ, volM ⟩|2 = |⟨β, ⋆γ⟩|2 ≤ 1, attained
for β = ⋆γ. If a = 1, choose an orthonormal basis with α = e1 ; then α ∧ (·) : Λb (CM ) → Λb+1 (CM )
annihilates every basis element containing e1 and maps the remaining basis elements isometrically
onto distinct basis elements containing e1 , so its operator norm is 1.
(e) Apply (a) and (b) to the permutations of (K, M − r − K, r):
(K)

(K)

(r)

ΛM,M −r = WC (K, M −r−K, r) = WC (K, r, M −r−K) = ΛM,K+r = WC (r, K, M −r−K) = ΛM,K+r .
−1/2
Remark 3. Reuvers
√ [6] establishes leading-order scaling away from the regime 1 − N/M ≲ N
(i.e., M − N ≲ N ). Proposition 2(e) applies at every finite (M, N,
√K) and, in particular, maps
the extreme fixed-hole-count subregime M − N = r (where r ≪ N ) identically to the dilute
fixed-particle regime N ′ = K + r.

4


3

Exact Seniority-Zero Optimality and Rigidity

Given integers k, p, q ≥ 0 with m := k + p + q, consider the complex disjoint-partition trilinear
maximum
2

PC (k, p, q) :=

max
cI vJ wL .
∥c∥ 2 [m] =1
I⊔J⊔L=[m]
ℓ ((
)
k )
∥v∥ 2 [m] =1 |I|=k, |J|=p, |L|=q
ℓ ( ( p ))
∥w∥ 2 [m] =1
ℓ ( ( q ))

(6)

X

On M = 2m modes partitioned into m pairs (2j − 1, 2j) with commuting hard-core pair creators

b†j := c†2j−1 c†2j , the seniority-zero subspace of Λ2r (C2m ) has orthonormal basis {b†S |0⟩ : S ∈ [m]
r },

and wedge products of seniority-zero forms carry no sign factors because every b†j has even degree.
(2k)

Thus PC (k, n − k, m − n) is the exact maximum of ⟨α | (γψ )T | α⟩ over all unit seniority-zero states
ψ ∈ Λ2n (C2m ) and all unit seniority-zero 2k-forms α ∈ Λ2k (C2m ).
Theorem 4 (Seniority-Zero Optimality and Rigidity). For all integers k, p, q ≥ 0 with m = k + p + q,
k+p k+q 
k
k
.
k+p+q 
k

(k + p)!(k + q)!(p + q)!
PC (k, p, q) = Y (k, p, q) :=
=
k! p! q! (k + p + q)!

(7)

Furthermore, if k, p, q ≥ 1, a triple (c, v, w) achieves equality in (7) if and only if
!−1/2

|cI | =

m
k

!−1/2

,

|vJ | =

m
p

!−1/2

,

m
q

|wL | =

(8)

,
P

and therePexist phases θ0 , ϕ0 , ψ0 , α1 , . .P
. , αm ∈ R/2πZ such that cI = |cI |ei(θ0 + r∈I αr ) , vJ =
|vJ |ei(ϕ0 + r∈J αr ) , and wL = |wL |ei(ψ0 + r∈L αr ) (i.e., uniform AGP states up to a diagonal unitary
gauge).
Proof. By the triangle inequality, replacing (cI , vJ , wL ) by (|cI |, |vJ |, |wL |) preserves the ℓ2 unit norms
P
and does not decrease the objective, so it suffices to maximize F (c, v, w) := I⊔J⊔L=[m] cI vJ wL over
nonnegative unit vectors c, v, w ≥ 0.
Fix any distinct indices i, j ∈ [m] and define the two-coordinate symmetrization Sij (c, v, w) =

(c̃, ṽ, w̃) by setting c̃I := cI whenever |I ∩ {i, j}| ∈ {0, 2}, and for every R ∈ [m]\{i,j}
setting
k−1
s

c̃R∪{i} = c̃R∪{j} :=

c2R∪{i} + c2R∪{j}
2

,

with the exact same definition for ṽ and w̃. Clearly c̃, ṽ, w̃ ≥ 0 and ∥c̃∥2 = ∥ṽ∥2 = ∥w̃∥2 = 1.
Compare F (c̃, ṽ, w̃) with F (c, v, w) term by term across all partitions I ⊔ J ⊔ L = [m]:
• If i and j lie in the same block (both in I, both in J, or both in L), then c̃I ṽJ w̃L = cI vJ wL .
• If i and j lie in different blocks, say (i ∈ I, j ∈ J) paired with (j ∈ I, i ∈ J) for fixed
disjoint RI , RJ , L partitioning [m] \ {i, j}, set a1 = cRI ∪{i} , a2 = cRI ∪{j} , b1 = vRJ ∪{j} , and
b2 = vRJ ∪{i} . The two-coordinate Lagrange identity gives
(a21 + a22 )(b21 + b22 ) − (a1 b1 + a2 b2 )2 = (a1 b2 − a2 b1 )2 ≥ 0,
and therefore
q

2
2
wL cRI ∪{i} vRJ ∪{j} + cRI ∪{j} vRJ ∪{i} ≤ wL (c2RI ∪{i} + c2RI ∪{j} )(vR
+ vR
)
J ∪{i}
J ∪{j}


= w̃L c̃RI ∪{i} ṽRJ ∪{j} + c̃RI ∪{j} ṽRJ ∪{i} .


The identical bound holds for (I, L) and (J, L) pairs.
5

(9)


Hence F (c̃, ṽ, w̃) ≥ F (c, v, w) for every pair (i, j).
2 in the standard simplices,
Consider the squared-amplitude vectors xI := c2I , yJ := vJ2 , zL := wL
P 2 P 2
P 2
and the strictly convex potential Φ(x, y, z) := I xI + J yJ + L zL . Under Sij , each swapped
u+v
pair (u, v) = (c2R∪{i} , c2R∪{j} ) is replaced by ( u+v
2 , 2 ), satisfying
2

 u + v 2

2

= u2 + v 2 −

(u − v)2
.
2

(10)

Thus Φ strictly decreases under Sij whenever Sij changes (x, y, z). Pick a global maximizer (c∗ , v ∗ , w∗ )
of F that minimizes Φ among all global maximizers (possible by compactness and continuity). For
every pair (i, j), Sij (c∗ , v ∗ , w∗ ) is also a global maximizer, so by minimality of Φ it must leave

(x∗ , y ∗ , z ∗ ) invariant. Because Sm is generated by transpositions and acts transitively on [m]
for
r
every r, invariance under all Sij forces x∗ , y ∗ , z ∗ to be constant, which evaluates the maximum as
2
m!
(k + p)!(k + q)!(p + q)!
k!p!q!
2
Funif
=  q m m m  =
= Y (k, p, q),
k! p! q! (k + p + q)!
k
p
q


proving (7).
For
p rigidity when k, p, q ≥ 1, let (c, v, w) ≥ 0 be any nonnegative unit triple attaining F (c, v, w) =
λ := Y (k, p, q) > 0. Because replacing coordinates by their absolute values never decreases |F |
and preserves unit norms, (c, v, w) is also a global maximizer of F on the full (unconstrained-sign)
product of unit spheres. Therefore the smooth Lagrange multiplier (KKT) equations hold with
equality at every coordinate, including boundary coordinates where cI = 0:
X
J⊔L=[m]\I

vJ wL = λcI ,

X

cI wL = λvJ ,

I⊔L=[m]\J

cI vJ = λwL .

X

(11)

I⊔J=[m]\L

For any pair (i, j), applying Sij yields another global maximizer, so equality holds in every single
term of (9):

wL cRI ∪{i} vRJ ∪{i} − cRI ∪{j} vRJ ∪{j} = 0
(12)
for all disjoint RI , RJ , L partitioning
[m] \ {i, j}, together with the analogous (I, L) and (J, L)

identities (using RL ∈ [m]\{i,j}
for
the
latter).
q−1
First, any strictly positive global maximizer (c∗ , v ∗ , w∗ ) > 0 is uniform. Fix distinct i, j ∈ [m] and
∗
∗
set S := [m] \ {i, j}. Taking logarithms in (12) gives log(c∗RI ∪{i} /c∗RI ∪{j} ) = log(vR
/vR
)
J ∪{j}
J ∪{i}
S
S
across every edge of the bipartite disjointness graph Gij between k−1
and p−1
. By the exact same
Johnson-graph connectivity argument detailed below for the phase cocycle (using |S \ (RI ∪ RI′ )| =
p + q − 2 ≥ p − 1 for q ≥ 1, |S \ RJ | = k + q − 1 ≥ k − 1, and |S \ RL | = k + p − 1 ≥ k − 1 for p ≥ 1),
the ratios
∗
∗
c∗RI ∪{i}
vR
wR
J ∪{j}
L ∪{j}
=
=
=: κij > 0
∗
∗
c∗RI ∪{j}
vR
w
RL ∪{i}
J ∪{i}


S
S
are independent of (RI , RJ , RL ). Choosing any pairwise disjoint RJ ∈ p−1
and RL ∈ q−1
(feasible
−1
since |S| = k + p + q − 2 ≥ p + q − 1 as k ≥ 1) and applying the (J, L) identity gives κij = κij . Hence
κij = 1 for every (i, j), and transitivity of transpositions forces (c∗ , v ∗ , w∗ ) = (cunif , vunif , wunif ).
Second, for any global maximizer (c′ , v ′ , w′ ) ≥ 0 and any pair (i, j), we claim that Sij (c′ , v ′ , w′ ) =
(cunif , vunif , wunif ) forces (c′ , v ′ , w′ ) = (cunif , vunif , wunif ). Every entry on a subset containing both
or neither of {i, j} already takes its uniform value. Suppose for contradiction that some pair
satisfies c′RI ∪{i} ̸= c′RI ∪{j} (the v ′ , w′ cases are symmetric). If both entries are positive, then using
′
′
2
2
wunif
, vunif
> 0 in (12) (with (v1′ )2 + (v2′ )2 = 2vunif
> 0 and (w1′ )2 + (w2′ )2 = 2wunif
> 0) forces all
−1
′
′
paired v , w entries to be positive as well, yielding κij = κij = 1, a contradiction. Thus, swapping i
√
S 
and j if needed, c′RI ∪{i} = 2 cunif and c′RI ∪{j} = 0 for some RI ∈ k−1
. Then (12) and its (I, L)
′
′
analogue force vRJ ∪{i} = 0 for all RJ ⊆ [m] \ (RI ∪ {i, j}) of size p − 1, and wR
= 0 for all
L ∪{i}


6


RL ⊆ [m] \ (RI ∪ {i, j}) of size q − 1. Let T := [m] \ (RI ∪ {i, j}). Since |T | = p + q − 1 ≥ 1, pick
any x ∈ T , set I0 := RI ∪ {x} (so i, j ∈
/ I0 and c′I0 = cunif ), and partition T \ {x} into RJ of size
p − 1 and RL of size q − 1. In the KKT equation (11) at I0 , every unsplit partition (with i, j both
in J or both in L) contributes vunif wunif , every split pair contributes at most 2vunif wunif by (9), and
the distinguished split pair (RJ ∪ {i}, RL ∪ {j}) and (RJ ∪ {j}, RL ∪ {i}) contributes 0 < 2vunif wunif .
Hence λc′I0 < λcunif = λc′I0 , a contradiction.
Now start from an arbitrary global maximizer (c, v, w) ≥ 0 and apply a finite sequence of
transpositions Sit jt (t = 1, . . . , T ) cycling through all pairs max(k, p, q) times. Every entry of Sij (c)
is positive whenever either source entry is positive, and transpositions connect every pair of subsets
at Johnson distance at most max(k, p, q), so the final iterate is strictly positive and therefore equals
(cunif , vunif , wunif ). Stepping backward t = T, . . . , 1 using the preimage claim proves (8) for moduli.
P
P
Finally, over C, equality in
cI vJ wL = |cI ||vJ ||wL | (with all moduli strictly positive) forces
θI + ϕJ + ψL ≡ Φ0 (mod 2π) across all partitions I ⊔ J ⊔ L = [m], where cI = |cI |eiθI , vJ = |vJ |eiϕJ ,
and wL = |wL |eiψL . Fix distinct i, j ∈ [m] and set S := [m] \ {i, j}, so |S| = k + p + q − 2. For any
S
S
disjoint RI ∈ k−1
and RJ ∈ p−1
, putting L := S \ (RI ∪ RJ ) and comparing (RI ∪ {i}, RJ ∪ {j}, L)
with (RI ∪ {j}, RJ ∪ {i}, L) gives
θRI ∪{i} − θRI ∪{j} ≡ ϕRJ ∪{i} − ϕRJ ∪{j}
We verify via the bipartite disjointness graph Gij between
is independent of (RI , RJ ):

S 
k−1

(mod 2π).

(13)

S 

that this common value

and

p−1

S
differ by a single element
• If k = 1, then S0 = {∅} is a singleton. If k ≥ 2 and RI , RI′ ∈ k−1
′
swap (an edge of the Johnson graph J(S, k − 1)), then |RI ∪ RI | = k, so |S \ (RI ∪ RI′ )| =
′ 
I ∪RI )
p + q − 2 ≥ p − 1 because q ≥ 1. Hence there exists RJ ∈ S\(Rp−1
adjacent to both RI and
RI′ in Gij . Applying (13) twice gives θRI ∪{i} − θRI ∪{j} ≡ θRI′ ∪{i} − θRI′ ∪{j} (mod 2π). Since


S
J(S, k − 1) is connected, θRI ∪{i} − θRI ∪{j} takes a single value δij (mod 2π) for all RI ∈ k−1
.


S 
p−1 satisfies |S \ RJ | = k + q − 1 ≥ k − 1 (since q ≥ 1), so it has at least
S 
one disjoint neighbor RI ∈ k−1
; hence (13) forces ϕRJ ∪{i} − ϕRJ ∪{j} ≡ δij (mod 2π) for all
S 
RJ ∈ p−1 .

• Every RJ ∈

S
L
• For every RL ∈ q−1
, we have |S \RL | = k+p−1 ≥ k−1 (since p ≥ 1), so choosing RI ∈ S\R
k−1
and J := S \ (RI ∪ RL ) and comparing (RI ∪ {i}, J, RL ∪ {j}) with (RI ∪ {j}, J, RL ∪ {i})
yields ψRL ∪{i} − ψRL ∪{j} ≡ θRI ∪{i} − θRI ∪{j} ≡ δij (mod 2π).


Because p+q ≥ 2 implies k −1 ≤ m−3, for any three distinct i, j, l ∈ [m] there exists RI ∈ [m]\{i,j,l}
,
k−1
yielding the cocycle identity δij + δjl ≡ δil (mod 2π) (with δii := 0 and δji ≡ −δij ). Setting α1 := 0
P
and αr := δr1 for r ≥ 2, every single-element swap I 7→ (I \ {i}) ∪ {j} changes θI − r∈I αr by
P
δji − (αj − αi ) ≡ 0 (mod 2π). Connectivity of the Johnson graph J([m], k) implies θI ≡ θ0 + r∈I αr
(mod 2π) for a single constant θ0 , and the identical argument holds for ϕJ and ψL .


Remark 5 (Multi-factor value generalization). The identical two-coordinate Cauchy-Schwarz symP
metrization proof applies to any s ≥ 2 nonnegative integers k1 , . . . , ks with m = st=1 kt , yielding
the exact value
Q
m 2
(m!)2−s st=1 (m − kt )!
k1 ,...,ks
Qs
PC (k1 , . . . , ks ) = Qs
.
m =
t=1 kt
t=1 kt !
(Rigidity is proved above for s = 3.)

4

Exact All-(M, N ) K = 2, Two-Hole, and Reduced K = 3 Formulas

Theorem 6 (Complete K = 2, Two-Hole, and Reduced K = 3 Solution). For all integers b, c ≥ 0,


WC (2, b, c) = Y 1,

b
c
,
2
2

   

7

=

(⌊b/2⌋ + 1)(⌊c/2⌋ + 1)
.
⌊b/2⌋ + ⌊c/2⌋ + 1

(14)


Consequently:
(a) For all 2 ≤ N ≤ M ,
(2)

ΛM,N =

⌊N/2⌋ (⌊(M − N )/2⌋ + 1)
.
⌊N/2⌋ + ⌊(M − N )/2⌋

(15)
(2)

(b) Whenever M = 2m is even and N = 2n + 1 is odd (m ≥ 2, 1 ≤ n ≤ m − 1), Λ2m,2n+1 = n(m−n)
m−1
−N +2)
sits strictly below Yang’s 1962 bound N (M2M
by the exact rational deficit

(2n + 1)(2m − 2n + 1) n(m − n)
m2 + (m − 2n)2 − m − 1
1
−
=
≥ ,
4m
m−1
4m(m − 1)
8

(16)

with equality at (M, N ) = (4, 3), strict inequality > 1/8 for all m ≥ 3, limit 1/4 at half-filling
(n = ⌊m/2⌋), and lim inf m→∞ ≥ 1/4 uniformly over all 1 ≤ n ≤ m − 1.
(c) Two-hole nearly-filled regime: For all M ≥ 2 and all 0 ≤ K ≤ M − 2,
(K)

(2)

ΛM,M −2 = ΛM,K+2 =

(⌊K/2⌋ + 1)(⌊(M − K − 2)/2⌋ + 1)
.
⌊K/2⌋ + ⌊(M − K − 2)/2⌋ + 1

(17)

(d) Reduced K = 3 regime: Since ⌊3/2⌋ = ⌊2/2⌋ = 1, for all 3 ≤ N ≤ M with min(N − 3, M −
N ) ≤ 2,
(3)
(2)
ΛM,N = WC (2, N − 3, M − N ) = ΛM −1,N −1 .
(18)
(e) Universal lower bound: For all integers a, b, c ≥ 0,
WC (a, b, c) ≥ Y

b
c
a
,
,
2
2
2

     

.

(19)

Proof. Let M = 2+b+c, N = 2+b, and m := ⌊M/2⌋. Following Coleman’s canonical geminal form [3],
any unit 2-form α ∈ Λ2 (CM ) can be brought by a unitary U ∈ U (M ) into the Autonne-Takagi
skew-normal form
m
m
α=

X

sj ≥ 0,

sj e2j−1 ∧ e2j ,

j=1

X

s2j = 1,

j=1

leaving eM unpaired when M is odd. The operator Tα (β) = α ∧ β : Λb (CM ) → Λb+2 (CM ) preserves
the set H ⊆ [m] of half-filled pairs, the vector σ ∈ {0, 1}H recording which of the two modes
{2j − 1, 2j} is occupied in each pair j ∈ H, and the occupation q ∈ {0, 1} of eM (with q = 0 forced
when M is even). Thus Tα decomposes into orthogonal blocks indexed by (H, σ, q) with h := |H|
and filled-pair count f := (b − h − q)/2 ≥ 0 on the remaining m′ := m − h active pairs.
P
On each block (H, σ, q), Tα acts as j∈[m]\H sj b†j from degree f to degree f + 1 on m′ hard-core
boson pairs. If m′ = 0, f = m′ (all active pairs already occupied), or sj = 0 for all j ∈ [m] \ H,
then Tα |(H,σ,q) = 0 and its operator norm is trivially 0 ≤ Y (1, p, r). Otherwise 1 ≤ f + 1 ≤ m′ , so
qempty = m′ − 1 − f ≥ 0; rescaling the active weights sj to unit ℓ2 norm (which can only increase
the operator norm) and applying Theorem 4 with k = 1, p = f , and qempty = m′ − 1 − f yields
2

Tα (H,σ,q) op ≤ Y (1, f, m′ − 1 − f ) =

(f + 1)(m′ − f )
.
m′

ad
Setting a := f + 1 ≥ 1 and d := m′ − f ≥ 1, the bound reads a+d−1
. Writing p := ⌊b/2⌋ and
r := ⌊c/2⌋, we compare all valid (h, q) satisfying 2f + h + q = b across the four parity cases:

• Case 1: b = 2p, c = 2r (M = 2p + 2r + 2, q = 0). Then h = 2t is even, giving (a, d) =
(p + 1 − t, r + 1 − t).
• Case 2: b = 2p, c = 2r+1 (M = 2p+2r+3). If q = 0, then h = 2t gives (a, d) = (p+1−t, r+1−t).
If q = 1, then h = 2t + 1 gives (a, d) = (p − t, r + 1 − t), never larger than (p + 1 − t, r + 1 − t)
d(d−1)
ad
since a+d−1
− (a−1)d
a+d−2 = (a+d−1)(a+d−2) ≥ 0.
8


• Case 3: b = 2p + 1, c = 2r (M = 2p + 2r + 3). Swapping q = 0 and q = 1, q = 1, h = 2t gives
(a, d) = (p + 1 − t, r + 1 − t) and dominates q = 0, h = 2t + 1 which gives (a, d) = (p + 1 − t, r − t).
• Case 4: b = 2p + 1, c = 2r + 1 (M = 2p + 2r + 4, q = 0). Then h = 2t + 1 is odd, forcing
m′ ≤ m − 1 = p + r + 1, giving (a, d) = (p + 1 − t, r + 1 − t).
For all a, d ≥ 2, the exact identity
ad(a + d − 3) − (a − 1)(d − 1)(a + d − 1) = (a − 1)2 + (d − 1)2 − 1 ≥ 1 > 0

(20)

ad
shows that a+d−1
strictly decreases whenever t increases by 1 (and if a = 1 or d = 1, t+1 is infeasible).
Therefore t = 0 uniquely maximizes the upper bound in all four cases, giving WC (2, b, c) ≤ Y (1, p, r).
Attainment follows by freezing b mod 2 modes into β, c mod 2 modes into γ, and placing the uniform
AGP state on the remaining 2(1 + p + r) modes.
Parts (a), (c), and (d) follow from Proposition 2(a),(b),(e) and (14) (in (d), writing (3, N − 3, M −
N ) with min(N − 3, M − N ) ≤ 2 reduces via Proposition 2(b) and (14) to Y (1, ⌊(N − 3)/2⌋, ⌊(M −
(2)
N )/2⌋) = WC (2, N − 3, M − N ) = ΛM −1,N −1 because ⌊3/2⌋ = ⌊2/2⌋ = 1). For part (b), clearing
denominators gives

(m − 1)(2n + 1)(2m − 2n + 1) − 4mn(m − n) = m2 + (m − 2n)2 − m − 1,
and since (m − 2n)2 ≥ 0 and 8(m2 − m − 1) − 4m(m − 1) = 4(m − 2)(m + 1) ≥ 0 for m ≥ 2
(strict for m ≥ 3), the deficit is at least 1/8 everywhere, satisfies lim inf m→∞ ≥ 1/4 uniformly over
m2 −m−1
m2 −m
→ 41 for even m and n = m/2 (and similarly 4m(m−1)
1 ≤ n ≤ m − 1, and equals 4m(m−1)
= 14 for
odd m and n = (m − 1)/2). Part (e) follows from Proposition 2(c) and Theorem 4.

(2)

Figure 1: (a) Exact odd-N , even-M eigenvalue Λ2m,2n+1 = n(m−n)
m−1 compared with Yang’s 1962
2

2

−m−1
upper bound (2n+1)(2m−2n+1)
for n = ⌊m/2⌋. (b) Exact parity deficit m +(m−2n)
, bounded
4m
4m(m−1)
below by 1/8 for all m ≥ 2 and approaching 1/4 at half-filling.

5

Exact Three-Phase K = 3 Maximum on Pairing BCS States

Consider any grand-canonical pairing BCS state on M = 2m modes. By the Bloch-Messiah (AutonneTakagi) decomposition of a fermionic Gaussian pairing state and phase invariance of the eigenvalues of
γ (3) under single-mode diagonal unitaries c†2r−1 7→ eiϕr c†2r−1 , we may write without loss of generality
|BCS(p)⟩ :=

m p
Y

1 − pr +

√


pr c†2r−1 c†2r |0⟩,

r=1

pr ∈ [0, 1],

m
X
r=1

9

pr = µ =

⟨N̂ ⟩
.
2

(21)


(2)

Table 2: Sample exact rational comparisons from certificate C01: (a) even-M , odd-N values of ΛM,N
versus Yang’s 1962 upper bound; (b) exact K = 3 values reduced to K = 2 by Theorem 6(d).
(a) Exact K = 2 deficit below Yang (1962)
(2)
M N ΛM,N Yang (1962)
Deficit

(b) Reduced K = 3
(3)
M N Exact ΛM,N

4
6
8
10
12

6
7
8
8
9

3
3
5
5
7

1
1
4/3
3/2
9/5

9/8
5/4
25/16
7/4
49/24

1/8
1/4
11/48
1/4
29/120
(3)

4
5
5
6
7

1
4/3
4/3
4/3
3/2

Here µ denotes half the mean particle number (so Tr γBCS(p) = E N̂3 , rather than N3 ). Because
|BCS(p)⟩ is a product over pairs (2r − 1, 2r) with definite parity inside each pair, the matrix element
⟨BCS(p)|c†I cJ |BCS(p)⟩ vanishes unless I and J share the exact same set of half-filled pairs and the
(3)
exact same occupied mode in every half-filled pair. Thus γBCS(p) is completely block-diagonal in the


standard 3-fermion basis {eI : I ∈ [2m]
3 }:


• Each triple whose three modes lie in three distinct pairs forces I = J, forming a 1 × 1 block
Q
with eigenvalue 3t=1 ⟨nit ⟩ = pr1 pr2 pr3 .
̸ r(j))
• For each mode j ∈ [2m] belonging to pair r(j), the m − 1 triples {j} ∪ {2s − 1, 2s} (s =
†
†
†
†
†
†
factorize as ⟨nj ⟩⟨bs bt ⟩ = pr(j) ⟨bs bt ⟩, where bs = c2s−1 c2s . For s ̸= t, we have ⟨bs bt ⟩ = us ut with
p
us := qs (1 − qs ); for s = t, we have ⟨b†s bs ⟩ = qs = qs (1 − qs ) + qs2 = u2s + qs2 . Hence these
m − 1 triples form an (m − 1) × (m − 1) block equal to pr(j) M (q), where q = (ps )s̸=r(j) and
M (q) := uuT + diag(qs2 )s̸=r(j) .
2m
(Basis count check: 8 m
3 + 2m(m − 1) = 3 .)


Theorem 7 (Exact Three-Phase K = 3 BCS Maximum). For every m ≥ 3 and every µ ∈ [0, m],
1
define µ∗ (m) := 2 + m−2
and
hm (1) :=

(µ − 1)2
(µ − 1)(m − µ)
+
.
m−1
(m − 1)2

(3)

Then the exact maximum of λmax (γBCS(p) ) over all p ∈ [0, 1]m with
phases:

(3)

maxm λmax γBCS(p) =

p∈[0,1]
P
pr =µ


 2
µ



,


4




1,



hm (1),








1,

0≤µ≤2

r=1 pr = µ is given by three

Pm

(Phase I),

2 ≤ µ ≤ µ∗ (m)

(Phase II, Slater plateau),

µ∗ (m) < µ < m

(Phase III, frozen-pair condensate),

µ=m

(22)

(filled Fermi sea).

The exact Phase II/III transition satisfies
(m − µ) (µ − 2)(m − 2) − 1
hm (1) − 1 =
.
(m − 1)2


(23)

In Phase I, (22) is attained by p1 = p2 = µ/2, pr≥3 = 0; in Phase II, by p1 = p2 = 1 with any feasible
P
µ−1
completion m
r=3 pr = µ − 2; and in Phase III, by the frozen-pair state p1 = 1, p2 = · · · = pm = m−1 .
At fixed filling ρ = µ/m ∈ (0, 1), Phase III holds for all sufficiently large m, and the ratio of (22) to
the uniform unpolarized BCS state pr ≡ ρ approaches 1/ρ as m → ∞ (2× at half-filling ρ = 1/2).
10


Proof. Fix any j ∈ [2m] and set x := pr(j) ∈ [0, 1], m′ := m − 1 ≥ 2, and Sq := µ − x = s̸=r(j) qs ∈
[0, m′ ].
Phase I (0 ≤ µ ≤ 2). Every 1 × 1 block satisfies pr1 pr2 pr3 ≤ (µ/3)3 = µ3 /27 ≤ µ2 /4 since
µ ≤ 2 < 27/4. For every (m − 1) × (m − 1) block, M (q) is positive semidefinite, so
P

x λmax (M (q)) ≤ x Tr M (q) = x

X


µ 2 µ2
µ2
2
≤
− x−
.
qs (1 − qs ) + qs = x(µ − x) =

4

s̸=r(j)

2

4

Setting p1 = p2 =
µ/2 ∈ [0, 1] and p3 = · · · = pm = 0 gives the single nonzero block entry

p1 p2 (1 − p2 ) + p22 = p1 p2 = µ2 /4, proving exactness on [0, 2].
Phases II and III (2 ≤ µ ≤ m). Every 1×1 block satisfies pr1 pr2 pr3 ≤ 1. For the (m−1)×(m−1)
blocks, fix any λ > 1. Then λI − diag(qs2 ) ≻ 0, so by the matrix determinant lemma λI − M (q) ≻ 0
holds if and only if
X
q(1 − q)
gλ (qs ) < 1,
gλ (q) :=
.
λ − q2
s̸=r(j)
Setting t := λ − 1 > 0, differentiating twice gives
2 λ
gλ′′ (q) = −

2 + 3λq 2 − 3λq − q 3

(λ − q 2 )3


,

and multiplying the parenthesized factor by 4 yields the manifestly positive identity
4 (1 + t)2 + 3(1 + t)q 2 − 3(1 + t)q − q 3 = 4(1 − q)3 + t 3(2q − 1)2 + 5 + 4t2 > 0


(24)


for all q ∈ [0, 1] and t > 0. Thus gλ is strictly concave on [0, 1]. By Jensen’s inequality with
q̄ := Sq /m′ ∈ [0, 1],
X
m′ q̄(1 − q̄)
gλ (qs ) ≤ m′ gλ (q̄) =
<1
λ − q̄ 2
s̸=r(j)
whenever λ > max 1, m′ q̄(1 − q̄) + q̄ 2 . Letting λ ↓ max(1, . . . ) proves


x λmax (M (q)) ≤ max x, hm (x) ≤ max 1, hm (x) ,


Writing
hm (1) − hm (x) =


hm (x) := x Sq −

m−2 2
S .
(m − 1)2 q


1−x
Q(m, µ, x),
(m − 1)2

the polynomial Q(m, µ, x) is quadratic in x with leading coefficient 2 − m < 0 for all m ≥ 3, so it is
strictly concave in x and achieves its minimum on any interval at the endpoints:
• For 2 ≤ µ ≤ m − 1 (set b := µ − 2 ≥ 0, c := m − µ − 1 ≥ 0), x ∈ [0, 1] and
Q(3 + b + c, 2 + b, 0) = b2 c + 2b2 + bc2 + 4bc + 5b + c2 + 3c + 3 > 0,
Q(3 + b + c, 2 + b, 1) = b2 c + 3b2 + bc2 + 4bc + 5b + c + 1 > 0.
• For m − 1 < µ ≤ m (set b := µ − 2 ≥ 0, d := m − µ ∈ [0, 1) with b + d = m − 2 ≥ 1), feasibility
Sq = µ − x ≤ m − 1 forces x ∈ [1 − d, 1] and
Q(2 + b + d, 2 + b, 1 − d) = 2b2 + 3bd + 2b + d2 + 2d > 0,
Q(2 + b + d, 2 + b, 1) = b2 d + 2b2 + bd2 + 2bd + 2b + d > 0.
(3)

Thus λmax (γBCS(p) ) ≤ max(1, hm (1)) for all µ ∈ [2, m]. Direct expansion gives (23), showing that
hm (1) ≤ 1 on [2, µ∗ (m)], hm (1) > 1 on (µ∗ (m), m), and hm (1) = 1 at µ = m. For attainment
P
in Phase II, choose p1 = p2 = 1 and any feasible completion m
r=3 pr = µ − 2 (possible since
11


1
µ − 2 ≤ m−2
≤ m − 2 for m ≥ 3); then u2 = 0, so e2 is an eigenvector of M (q) for j = 1 with
µ−1
2
eigenvalue p2 = 1, giving p1 M (q) eigenvalue 1. In Phase III, p1 = 1 and p2 = · · · = pm = m−1
∈ (0, 1)
yields eigenvector 1 of M (q) for j = 1 with eigenvalue hm (1). At µ = m, p = (1, . . . , 1) uniquely
achieves 1. Finally, for fixed ρ = µ/m ∈ (0, 1), the uniform state has maximum eigenvalue
ρ((m − 1)ρ(1 − ρ) + ρ2 ) ∼ ρ2 (1 − ρ)m whereas hm (1) ∼ ρ(1 − ρ)m, giving asymptotic ratio 1/ρ.

Figure 2: (a) Exact three-phase K = 3 BCS maximum versus the uniform unpolarized BCS state at
M = 100 (m = 50). (b) Enhancement ratio of the exact maximum over the uniform state, showing
the asymptotic 1/ρ scaling (2× at half-filling).

Table 3: Sample exact rational evaluations across all three phases of Theorem 7 from certificate C05
(µ∗ (4) = 5/2, µ∗ (5) = 7/3).

6

m

µ

Phase

hm (1)

Exact max

Uniform BCS

Ratio

4
4
4
4
5
5
100

3/2
2
5/2
4
19/10
3
50

I
I/II
II
Bdry
I
III
III

4/9
7/9
1
1
1197/1600
5/4
244951/9801

9/16
1
1
1
361/400
5/4
244951/9801

81/256
1/2
175/256
1
51623/125000
99/125
25/2

16/9
2
256/175
1
625/286
625/396
489902/245025

Hyperplane Reduction and Unconditional Bound WC (3, 3, 3) ≤
16/9

For any unit a-form α ∈ Λa (CM ) (a ≥ 1), let ρα ∈ MM (C) be its normalized 1-RDM with entries
(ρα )ij := a1 ⟨α | c†i cj | α⟩ (Hermitian positive semidefinite, Tr ρα = 1). Therefore its minimum
eigenvalue satisfies µmin (ρα ) ≤ 1/M .
Theorem 8 (Hyperplane Reduction and Universal Equal-Degree Contraction). Let a, b, c ≥ 1,
M = a + b + c, and set L0 := WC (a, b, c − 1), L1 := WC (a, b − 1, c), and L2 := WC (a − 1, b, c). For
any unit α ∈ Λa (CM ), let t := a µmin (ρα ) ∈ [0, a/M ]. Then
∥α ∧ (·) : Λb (CM ) → Λa+b (CM )∥2op ≤ λmax
Consequently:
12

(1
p − t)L0 + tL2
t(1 − t)L1 L2

p

!

t(1 − t)L1 L2
.
(1 − t)L1

(25)


(a) Rank-deficient optimality: If rank(ρα ) ≤ M − 1 (so t = 0), then ∥α ∧ (·)∥2op ≤ max(L0 , L1 ).
In particular, for every unit 3-form α ∈ Λ3 (C9 ) with rank(ρα ) ≤ 8, we have ∥α ∧ (·) : Λ3 (C9 ) →
Λ6 (C9 )∥2op ≤ 4/3 unconditionally (and by S3 symmetry, |⟨α ∧ β ∧ γ, vol9 ⟩|2 ≤ 4/3 whenever at
least one of α, β, γ has 1-RDM rank at most 8).
(b) Universal 4/3 contraction step: Whenever 1 ≤ a ≤ b ≤ c, setting L := max(L0 , L1 , L2 )
gives
4
WC (a, b, c) ≤ L.
3
In particular, for every integer k ≥ 1,
WC (k, k, k) ≤

4
WC (k − 1, k, k),
3

(26)

improving the standard recursive contraction factor 2 universally to 4/3 (a factor 3/2 reduction).
(c) Unconditional (3, 3, 3) bound:
4
16
(3)
≤ WC (3, 3, 3) = Λ9,6 ≤
≈ 1.7778.
3
9

(27)

Proof. Pass to an orthonormal eigenbasis {e1 , . . . , eM } of ρα in which eM corresponds to µmin (ρα ),
and let H := span{e1 , . . . , eM −1 } ∼
= CM −1 . Decompose α = αH + eM ∧ ω with αH ∈ Λa (H) and
ω ∈ Λa−1 (H). The two terms are orthogonal, ∥ω∥2 = ⟨α | c†M cM | α⟩ = a µmin (ρα ) = t, and
∥αH ∥2 = 1 − t.
For any unit β ∈ Λb (CM ), decompose β = β0 + eM ∧ β1 with β0 ∈ Λb (H) and β1 ∈ Λb−1 (H),
setting x := ∥β0 ∥ and y := ∥β1 ∥ so that x2 + y 2 = 1. Then
α ∧ β = (αH ∧ β0 ) + eM ∧ ω ∧ β0 + (−1)a αH ∧ β1 .


By orthogonality of Λa+b (H) and eM ∧ Λa+b−1 (H), followed by the triangle inequality,
2

∥α ∧ β∥2 ≤ ∥αH ∧ β0 ∥2 + ∥ω ∧ β0 ∥ + ∥αH ∧ β1 ∥ .
Bounding each term inside the (M − 1)-dimensional space H using L0 , L1 , L2 gives ∥αH ∧ β0 ∥2 ≤
L0 (1 − t)x2 , ∥ω ∧ β0 ∥2 ≤ L2 tx2 , and ∥αH ∧ β1 ∥2 ≤ L1 (1 − t)y 2 . Expanding yields
q

∥α ∧ β∥2 ≤ (1 − t)L0 + tL2 x2 + 2 t(1 − t)L1 L2 xy + (1 − t)L1 y 2 ,


and maximizing over x2 + y 2 = 1 proves (25).
Part (a) is immediate from t = 0. For part (b), when 1 ≤ a ≤ b ≤ c we have t ∈ [0, a/(a+b+c)] ⊆
[0, 1/3]. Replacing L0 , L1 , L2 entrywise by L = max(L0 , L1 , L2 ) can only increase the largest
eigenvalue of the nonnegative symmetric
2 × 2 matrix in (25), giving the upper bound L · λmax (B(t))
!
p
1
t(1
−
t)
with B(t) = p
. This matrix has trace 2 − t, determinant (1 − t)2 , and largest
t(1 − t)
1−t
eigenvalue
√
4t − 3t2
t
f (t) := λmax (B(t)) = 1 − +
.
2
2
The one-line sum-of-squares identity
(2 + 3t)2 − 9(4t − 3t2 ) = 4(3t − 1)2 ≥ 0

(28)

√
implies 4t − 3t2 ≤ 32 + t for all t ∈ [0, 1/3], so f (t) ≤ 1 − 2t + 13 + 2t = 43 , attained at t = 1/3 (where
9λ2 − 15λ + 4 = (3λ − 4)(3λ − 1) = 0). For (a, b, c) = (k, k, k), Proposition 2(b) gives L0 = L1 = L2 =
WC (k − 1, k, k), proving (26). Part (c) specializes (26) to k = 3 using WC (2, 3, 3) = Y (1, 1, 1) = 4/3
(Theorem 6) for the upper bound 16/9, and Theorem 6(e) for the lower bound 4/3.
13


Remark 9 (Comparison with baseline bounds). For any a ≥ 1 and N = a + b, the identity
P
P
P
2
2
cα = a1 M
i=1 cci α ci combined with Cauchy-Schwarz,
i ∥ci α∥ = a, and
i ∥ci ψ∥ = N yields the
standard recursive contraction bound
(a)
ΛM,N ≤

M
X
1 (a−1)
Λ
∥ci α∥2
a2 M −1,N −1 i=1
(3)

!

M
X

!

∥ci ψ∥

i=1

2

=

N (a−1)
Λ
.
a M −1,N −1

(2)

For (M, N, K) = (9, 6, 3), this gives Λ9,6 ≤ 2Λ8,5 = 8/3 ≈ 2.6667 (and the trivial trace bound is
6
3 = 20). Theorem 8(b),(c) improves strictly on the recursive contraction bound by a factor of 3/2
at every equal-degree triple (k, k, k), narrowing the window for WC (3, 3, 3) to [4/3, 16/9].

7

Exact Integer Bott-Morse Local Hessian Certificates

Two representative triples (a, b, c) not reduced to K = 2 by Theorem 6 are (3, 3, 3) (M = 9, N =
6, K = 3) and (4, 4, 4) (M = 12, N = 8, K = 4). For any critical point (α0 , β0 , γ0 ) of F (α, β, γ) =
⟨α ∧ β ∧ γ, volM ⟩ with F0 := F (α0 , β0 , γ0 ) > 0, decompose tangent perturbations on the product of
three unit spheres as δα = iθa α0 + ξa with θa ∈ R and ξa ⊥C α0 (similarly for β, γ). A second-order
expansion shows that the phase cross-terms (θa + θb + θc )2 cancel identically in |F |2 :
h

i

|F (α, β, γ)|2 = F02 − F0 F0 ∥ξa ∥2 + ∥ξb ∥2 + ∥ξc ∥2 − 2 Re Q(ξa , ξb , ξc ) + O(3),


(29)

where Q(ξa , ξb , ξc ) := ⟨ξa ∧ξb ∧γ0 +ξa ∧β0 ∧ξc +α0 ∧ξb ∧ξc , volM ⟩. Writing ξ = x+iy with x, y ∈ R3d ,
the quadratic form 2 Re Q decouples into xT HR x − y T HR y, where HR is the real symmetric Hessian
block. Thus (α0 , β0 , γ0 ) is a strict Bott-Morse local maximizer of WR (a, b, c) (resp. WC (a, b, c)) if
HR ⪯ F0 I (resp. ±HR ⪯ F0 I) on the product tangent space α0⊥ ⊕ β0⊥ ⊕ γ0⊥ with nullspace equal to
the symmetry orbit tangent space.
Theorem 10 (Exact Bott-Morse Local Maximality for (3, 3, 3) and (4, 4, 4)). Let ω6 := e34 + e56 +
P
e78 ∈ Λ2 (R9 ) and ω12 := 5j=0 e2j,2j+1 ∈ Λ2 (R12 ) (zero-indexed basis e0 , . . . , eM −1 ).
(a) Local maximality at value 4/3 for (3, 3, 3): At α0 = √13 e0 ∧ ω6 , β0 = √13 e1 ∧ ω6 , γ0 =
√
√
√1 e2 ∧ ω6 , we have F0 = 2/ 3 (F 2 = 4/3). The scaled Hessian Afull :=
3 HR ∈ M252 (Z) has
0
3
entries in {−1, 0, 1} (360 nonzeros), satisfies
(Afull + 2I)(Afull + I)Afull (Afull − I)(Afull − 2I)(Afull − 4I) = 0,
and has exact eigenvalue multiplicities


−2(31) , −1(54) , 0(81) , 1(58) , 2(27) , 4(1) .

The unique +4 eigenvector is (a0 , b0 , c0 ), and the two remaining −2 eigenvectors lie in
span{(a0 , 0, 0), (0, b0 , 0), (0, 0, c0 )}. On the real tangent space α0⊥ ⊕β0⊥ ⊕γ0⊥ , max spec(Afull ) = 2
has exact multiplicity 27 = dim(SO(9)/U(3)), matched by a rank-27 integer basis of so(9) derivations. On the complex tangent space, the pure-imaginary u(9) derivations (projected orthogonal
to a0 , b0 , c0 in their respective factors) lie in ker(2I + Afull ) with exact rank
√ 29 = 31 − 2, giving
total nullity 27 + 29 = 56 and a strict unscaled local spectral gap of 1/ 3 over both R and C.
ω2

(b) Local maximality at value 12/5 for (4, 4, 4): At α0 = β0 = γ0 = √115 212 , we have
√
√
F0 = 6/ 15 (F02 = 12/5). By S3 symmetry, 15 HR ∈ M1485 (Z) splits into 2M0 (symmetric
tangent) and −M0 with multiplicity 2 (antisymmetric tangent), where M0 ∈ M495 (Z) has
entries in {−1, 0, 1} (1050 nonzeros), satisfies
(M0 + 3I)(M0 + I)(M0 − I)(M0 − 3I)(M0 − 6I) = 0,
14


and has exact eigenvalue multiplicities


−3(35) , −1(210) , 1(219) , 3(30) , 6(1) ,

with unique +6 eigenvector a0 . On the real tangent space, max spec(2M0 ) = 6 has exact
multiplicity 30 = dim(SO(12)/U(6)), matched by a rank-30 basis√of so(12) derivations, while
max spec(−M
0 ) = 3 < 6, giving a strict local spectral gap of 4/ 15 on the symmetric block
√
and 3/ 15 overall. On the complex tangent space, max spec(−2M0 ) = 6 has exact multiplicity
35, matched by a rank-35 basis of pure-imaginary u(12) derivations in ker(3I + M0 ), giving
total orbit nullity 30 + 35 = 65 = dim(SU(12)/USp(12)),
while max spec(+M0 ) = 3 < 6 on a⊥
0,
√
p
leaving a strict complex local gap of 3/ 15 = 3/5.
Proof. Because every entry of Afull and M0 belongs to {−1, 0, 1}, exact integer matrix-vector
multiplication on all standard basis vectors certifies both minimal polynomials identically (certificates
C03 and C04). Since the Vandermonde matrices on the distinct integer root sets {−2, −1, 0, 1, 2, 4} and
P
{−3, −1, 1, 3, 6} are invertible, solving r mr rp = Tr(Ap ) (p = 0, . . . , d − 1) yields the multiplicities
uniquely: traces are [252, 0, 360, 36, 1296, 900] for Afull and [495, 0, 1050, 90, 6990] for M0 . Direct
T
exact integer checks verify all six off-diagonal block relations (Mc b0 = 2a
0 , Mc a0= 2b0 , Ma c0 = 2b0 ,
0 2 2


T
T
Ma b0 = 2c0 , Mb a0 = 2c0 , Mb c0 = 2a0 ), showing that Afull acts as 2 0 2 with eigenvalues
2 2 0
{4, −2, −2} on span{(a0 , 0, 0), (0, b0 , 0), (0, 0, c0 )}, together with M0 a0 = 6a0 . Exact Gaussian
elimination over Q verifies the claimed ranks 27, 29 for (3, 3, 3) and 30, 35 for (4, 4, 4) of the
explicit integer Lie-algebra derivation columns inside the corresponding eigenspaces. Note that
∼ Sp(6)).
dim SU(12) − dim USp(12) = 143 − 78 = 65 (using the compact convention USp(12) =
Combining with (29) yields all stated local Bott-Morse conclusions.

Figure 3: Exact integer Bott-Morse local Hessian eigenvalue spectra certified via minimal polynomials
and Vandermonde trace inversion: (a) Afull ∈ M252 (Z) at value 4/3 for W (3, 3, 3) and (b) M0 ∈
M495 (Z) at value 12/5 for W (4, 4, 4).

8

Non-AGP Benchmarks and Open Global Conjecture

Theorem 6(e) establishes the universal lower bound WC (a, b, c) ≥ Y (⌊a/2⌋, ⌊b/2⌋, ⌊c/2⌋), Theorem 6
proves equality whenever min(a, b, c) ≤ 2, Theorem 8(c) proves unconditionally that WC (3, 3, 3) ≤
16/9, and Theorem 10 proves strict Bott-Morse local maximality at the candidate AGP points
for (3, 3, 3) and (4, 4, 4). We also benchmarked non-AGP forms; all seven exact rational Rayleigh
witnesses are verified in certificate C06, and all seven deterministic dense-Gram operator norms are
computed independently in certs/numerical_check.json (max absolute deviation 5.55 × 10−16 ):
15


Table 4: Benchmark non-AGP and AGP exterior forms in Λ3 (R9 ) (b = 3) and Λ4 (R12 ) (b = 4).
Exact optimal Rayleigh witnesses are verified with zero floats in certificate C06; operator norms are
verified by deterministic dense Hermitian eigendecomposition in certs/numerical_check.json.
Form α

Space (M, a, b)

Exact Rayleigh (C06)

Exact ∥α ∧ (·)∥2op

G2 associative 3-form
SLAG6 3-form
12-line AG(2, 3) 3-form
√1 e0 ∧ ω6 (AGP)
3

(9, 3, 3)
(9, 3, 3)
(9, 3, 3)
(9, 3, 3)

4/7 (on e0 ∧ e7 ∧ e8 )
1 (on e6 ∧ e7 ∧ e8 )
3/4 (on i + j + k ≡ 1)
4/3 (on e1 ∧ ω6 )

4/7 ≈ 0.5714
1.0000
3/4 = 0.7500
4/3 ≈ 1.3333

3 disjoint quartets
Spin(7) Cayley 4-form
√1 ω 2 /2 (AGP)
15 12

(12, 4, 4)
(12, 4, 4)
(12, 4, 4)

4/3 (on sum of quartets)
1 (on e8,9,10,11 )
12/5 (on itself)

4/3 ≈ 1.3333
1.0000
12/5 = 2.4000

Global optimality beyond min(a, b, c) ≤ 2 remains open:
Conjecture 11. For all integers a, b, c ≥ 0,
WC (a, b, c) = Y
(3)

b
c
a
,
,
2
2
2

     

.

(2)

In particular, ΛM,N = ΛM −1,N −1 for all 3 ≤ N ≤ M , WC (3, 3, 3) = 4/3, and WC (4, 4, 4) = 12/5.
We tested Conjecture 11 numerically via multi-start complex alternating SVD optimization
in certs/numerical_check.json on 15 triples: 6 known K = 2 base cases, 4 cases reduced by
Theorem 6(d) ((3, 2, 2), (3, 3, 2), (3, 4, 2), (4, 4, 2)), and 5 genuinely open triples with min(a, b, c) ≥ 3
((3, 3, 3), (3, 4, 3), (3, 4, 4), (3, 5, 3), and (4, 3, 3)). Every run matched Y (⌊a/2⌋, ⌊b/2⌋, ⌊c/2⌋) with
maximum discrepancy 3.15 × 10−14 . If true, Conjecture 11 would also imply every fixed-hole-count

(2k)
nearly-filled limit limM →∞ ΛM,M −2q = k+q
via Proposition 2(e).
k

9

Four-Layer Verification Summary

All computational artifacts are verified across four independent layers:
1. Layer 1 (Exact zero-float arithmetic): scripts/verify_zero_float.py passes an AST
audit forbidding float/complex literals, float/complex references, assertions, and true division
(AST=(0, 0, 0)) under both standard execution and -O. It generates and byte-identically
replays certs/manifest.json (13,051 bytes, SHA-256 prefix 1cde0948df3fbf34, full hash
in SHA256SUMS) covering certificates C01 to C06 (all six block relations in C03, the threephase BCS checks and transition identity in C05, all seven exact optimal Rayleigh witnesses
including the 3/4 AG(2, 3) witness and Cayley, and the sum-of-squares check for WC (k, k, k) ≤
4
3 WC (k − 1, k, k) and WC (3, 3, 3) ≤ 16/9 in C06).
2. Layer 2 (Independent tests and deterministic numerical cross-check): The script
scripts/check_numerical.py uses single-threaded BLAS and dense Hermitian eigendecomposition (no random starting vectors in Table 4) to replay certs/numerical_check.json
byte-identically. It verifies all 15 complex WC (a, b, c) triples (max diff 3.15 × 10−14 ), all 7
Table 4 operator norms (max err 5.55 × 10−16 ), random three-phase K = 3 BCS feasibility
margins (worst margin 0.00), and floating-point eigendecompositions of Afull and M0 (max
integer deviation < 10−13 ). Running pytest with warnings as errors and no cache provider on
tests/test_all.py passes all 10 unit tests.
3. Layer 3 (Lean 4.36.0 pure-Init polynomial and arithmetic checks): The module lean/YM88YangRDM.lean builds with zero warnings under warningAsError=true and
autoImplicit=false, with no Mathlib dependency, containing 51 theorems (14 multiplicationexpansion helpers and 37 audited statements in lean/AuditAxioms.lean). These check
16


selected exact integer and natural-number polynomial identities, cleared-denominator inequalities, and Vandermonde trace sums: two-coordinate Lagrange and Cauchy-Schwarz identity and
equality iff, L4 potential drop, S3 symmetry and k = 1 reduction of Y (k, p, q), all-(m, n) Yang
deficit ≥ 1/8, monotonicity in half-filled pair count, cleared-denominator nonnegativity of the
−gλ′′ numerator over Z, endpoint factorizations and midpoint concavity of bcsNumQ over Z
(note that for d ∈ [0, 1) an integer variable covers only d = 0, and Lean does not link bcsNumQ
to the rational function hm ), Phase I quadratic bound and Phase II/III transition identity,
the WC (k, k, k) ≤ 43 WC (k − 1, k, k) sum-of-squares and characteristic-polynomial root check,
Vandermonde trace sums for Afull and M0 , and three small numeral-check theorems (the orbitdimension, benchmark-value, and nearly-filled sample checks). These are algebraic/arithmetic
kernel checks over Z and N, not real-analytic formalizations of Proposition 2 through Theorem 10 over R or C. Axiom auditing confirms zero sorry, zero Classical.choice, zero
native_decide, and zero Lean.ofReduceBool, followed by a clean fresh leanchecker pass
on YM88YangRDM.
4. Layer 4 (Deterministic manuscript build and hygiene): This A4 PDF compiles twice
byte-identically with SOURCE_DATE_EPOCH=0, zero LaTeX warnings, zero overfull or underfull
boxes, zero em/en/double dashes in sources or rendered text, and verified SHA256SUMS across
the sealed repository.

References
[1] B. C. Carlson and J. M. Keller, Eigenvalues of density matrices, Phys. Rev. 121, 659 (1961).
[2] C. N. Yang, Concept of off-diagonal long-range order and the quantum phases of liquid He and
of superconductors, Rev. Mod. Phys. 34, 694 (1962).
[3] A. J. Coleman, Structure of fermion density matrices, Rev. Mod. Phys. 35, 668 (1963).
[4] A. J. Coleman, Structure of fermion density matrices. II. Antisymmetrized geminal powers, J.
Math. Phys. 6, 1425 (1965).
[5] F. Sasaki, Eigenvalues of fermion density matrices, Phys. Rev. 138, B1338 (1965).
[6] R. Reuvers, A quantitative de Finetti theorem for fermion pairs, arXiv:2612.22877 (2026).

17
