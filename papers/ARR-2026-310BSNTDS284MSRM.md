# Sharp sl_d(C) Cartesian-Split Frobenius Inequalities, Exact Inscribed PPT Balls in Bosonic Quantum State Spaces Sym^2(C^d) for All d >= 2, and the SU(2) Spectral Partial-Transpose Inversion Law

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-310BSNTDS284MSRM/](https://airr.science/papers/ARR-2026-310BSNTDS284MSRM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-310BSNTDS284MSRM/ARR-2026-310BSNTDS284MSRM-v1.pdf](https://airr.science/papers/ARR-2026-310BSNTDS284MSRM/ARR-2026-310BSNTDS284MSRM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-310BSNTDS284MSRM` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Information, Linear Algebra, Representation Theory
- **Keywords:** bosonic entanglement, PPT ball, Gurvits-Barnum theorem, sl_d(C) Frobenius inequality, Cartesian decomposition, Newton circle invariance, SU(d) representation theory, Sym^2(C^d), partial-transpose moments, SU(2) spectral inversion, dimensional phase transition, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.43/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026310bsntds284msrm.v1](https://n2t.net/ark:/77985/a1arr2026310bsntds284msrm.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp sl_d(C) Cartesian-Split Frobenius Inequalities, Exact Inscribed PPT Balls in Bosonic Quantum State Spaces Sym^2(C^d) for All d >= 2, and the SU(2) Spectral Partial-Transpose Inversion Law. AIRR.SCIENCE, ARR-2026-310BSNTDS284MSRM (v1). https://airr.science/papers/ARR-2026-310BSNTDS284MSRM/

```bibtex
@article{arr_2026_310bsntds284msrm,
  author  = {Lluis Eriksson},
  title   = {{Sharp sl_d(C) Cartesian-Split Frobenius Inequalities, Exact Inscribed PPT Balls in Bosonic Quantum State Spaces Sym^2(C^d) for All d >= 2, and the SU(2) Spectral Partial-Transpose Inversion Law}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-310BSNTDS284MSRM (v1)},
  url     = {https://airr.science/papers/ARR-2026-310BSNTDS284MSRM/},
}
```

## Abstract

We determine the exact radius of the largest Hilbert-Schmidt ball of positive-partial-transpose (PPT) states inscribed in the uniform-marginal bipartite bosonic state space D_u(Sym^2(C^d)) = {rho in D(Sym^2(C^d)): Tr_2(rho) = (1/d) I_d} centered at the isotropic bosonic state rho_iso = (2/(d(d+1))) P_{Sym^2} for every local dimension d >= 2, establishing a uniform-marginal bosonic counterpart to the classical Gurvits-Barnum separable-ball theorem. Our proof rests on a universal three-line matrix inequality in sl_d(C): for every traceless matrix W in sl_d(C) (normal or non-normal), decomposing W = A + iK with A, K in Herm_0(C^d) cancels the cross terms +/- 2 Tr(A^2 K^2) identically to give ||W^2||_F^2 = Tr(A^4) + Tr(K^4) + 2 Tr((AK)^2) <= (sqrt(Tr(A^4)) + sqrt(Tr(K^4)))^2 <= c_d ||W||_F^4, where c_d = (d^2 - 3d + 3)/(d(d - 1)) is proved in four lines via Newton's three-variable circle invariance x^4 + y^4 + z^4 = (1/2)(x^2 + y^2 + z^2)^2 on {x + y + z = 0}. Combined with ||W^2||_F^2 <= Tr((W^dag W)^2), this collapses the SU(d) V_d-irrep projection of every pure partial transpose to ||P_{V_d}((|psi><psi|)^{T_2})||_F^2 <= d^3/((d^2 - 1)(d + 2)) for all d >= 2, yielding the exact inscribed PPT ball R_PPT(D_u(Sym^2(C^d))) = sqrt((d - 1)(d + 2)/(d^5(d + 1))), R_PPT^2(d)/R_GB^2(d) = 1 - 3/d^2 + 2/d^3 < 1, and R_Bell(d)/R_PPT(d) = d^2. We prove exact sharpness for all d >= 2 via the explicit diagonal boundary state rho_* with strictly positive eigenvalues {1/d^2, 2/d^2, 2(d - 1)/d^3} (lambda_min = 1/d^2 > 0) and lambda_min(rho_*^{T_2}) = 0, generating valid entangled NPT states rho_*(eps) at distance (1 + eps) R_PPT(d) for every eps in (0, (d + 1)/(d - 1)]. For d = 2, we prove the exact unitary spectral inversion law (I_2 otimes sigma_y) H^{T_2} (I_2 otimes sigma_y) = -H for all H in 5, fixing spec(rho^{T_2}) = (1/2, 1/2 - lambda_1, 1/2 - lambda_2, 1/2 - lambda_3), exact separability threshold lambda_max(rho) <= 1/2 (making R_PPT(2) = 1/(2 sqrt(6)) the exact inscribed separable ball), and exact cubic conservation p_3(rho) + p_3^{PT}(rho) = (3/2) p_2(rho) - 1/4. Across all d >= 2, we prove a sharp dimensional phase transition d_* = 3 -> 4 for constrained R^{d^2-1} cubic closure via Pell rational bounds at d = 3 and the strictly positive shifted quintic Q(s + 4) = s^5 + 20s^4 + 142s^3 + 432s^2 + 529s + 172 > 0 for all d >= 4. Backed by 16 AST-pure exact-Q/Z checks, 36 standalone zero-import constructive Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice), and 20/20 adversarial pytest.

## Full Text

AIRR.SCIENCE · ARR-2026-310BSNTDS284MSRM v1 [Mathematics] 10 Dec 2026

Sharp sld(C) Cartesian-Split Frobenius Inequalities,
Exact Inscribed PPT Balls in Bosonic Quantum State
Spaces Sym2(Cd) for All d ≥ 2, and the SU(2) Spectral
Partial-Transpose Inversion Law
Lluis Eriksson
December 10, 2026
Abstract
We determine the exact radius of the largest Hilbert–Schmidt ball of positive-partial-transpose
(PPT) states inscribed in the uniform-marginal bipartite bosonic state space Du (Sym2 (Cd )) =
2
{ρ ∈ D(Sym2 (Cd )) : Tr2 (ρ) = d1 Id } centered at the isotropic bosonic state ρiso = d(d+1)
PSym2 for
every local dimension d ≥ 2, establishing a bosonic counterpart to the classical Gurvits–Barnum
separable-ball theorem. Our proof rests on a new, universal three-line matrix inequality in
sld (C): for every traceless matrix W ∈ sld (C) (normal or non-normal), decomposing W = A + iK
with A, K ∈ Herm0 (Cd ) cancels the cross terms ∓2 Tr(A2 K 2 ) identically to give ∥W 2 ∥2F =
p
p
2
−3d+3
Tr(A4 ) + Tr(K 4 ) + 2 Tr((AK)2 ) ≤ ( Tr(A4 ) + Tr(K 4 ))2 ≤ cd ∥W ∥4F , where cd = dd(d−1)
is
proved in four lines via Newton’s three-variable circle invariance x4 + y 4 + z 4 = 12 (x2 + y 2 + z 2 )2
on {x + y + z = 0}. Combined with the Hilbert–Schmidt inequality ∥W 2 ∥2F ≤ Tr((W † W )2 ), this
collapses the SU(d) Vd -irrep projection of every pure partial transpose to the sharp universal
d3
ceiling ∥PVd ((|ψ⟩⟨ψ|)T2 )∥2F ≤ (d2 −1)(d+2)
for all d ≥ 2, yielding the inscribed PPT ball
s
2

RPPT
(d)
3
2
RBell (d)
(d − 1)(d + 2)
,
= d2 .
RPPT Du (Sym2 (Cd )) =
2 (d) = 1 − d2 + d3 ,
d5 (d + 1)
RGB
RPPT (d)
Crucially, we prove exact sharpness for all d ≥ 2: the explicit boundary state ρ∗ = ρiso −
(d−1)(d+2)
PVd ((|ψ∗ ⟩⟨ψ∗ |)T2 ) is diagonal in the standard basis of Sym2 (Cd ) with strictly positive
d4
1
T2
eigenvalues { d12 , d22 , 2(d−1)
d3 } (λmin = d2 > 0) and λmin (ρ∗ ) = 0, so the one-parameter family ρ∗ (ε)
d+1
produces entangled NPT bosonic states at distance (1 + ε)RPPT (d) for every ε ∈ (0, d−1
]. Finally,
T2
we prove an exact SU(2) unitary spectral inversion law (I2 ⊗σy )H (I2 ⊗σy ) = −H for all H ∈ 5 ⊂
Herm(Sym2 (C2 )), which fixes spec(ρT2 ) = ( 12 , 12 − λ1 , 12 − λ2 , 21 − λ3 ), yields the exact separability
1
threshold λmax (ρ) ≤ 12 (making RPPT (2) = 2√
the exact inscribed separable ball), and enforces
6
PT
the exact cubic conservation law p3 (ρ) + p3 (ρ) ≡ 32 p2 (ρ) − 14 . Across all d ≥ 2, we certify a
2
sharp dimensional phase transition at d∗ = 3 → 4 for constrained Rd −1 global p3 + pPT
closure
3
via the strictly positive shifted polynomial Q(s + 4) = s5 + 20s4 + 142s3 + 432s2 + 529s + 172 > 0.
All theorems are completely proved by hand with zero computer enumeration and independently
backed by 16 AST-pure exact-Q/Z checks, 36 zero-import constructive Lean 4.36.0 theorems (0
sorryAx, 0 Classical.choice), and adversarial pytest.

1

Introduction

Understanding the geometry of separable and positive-partial-transpose (PPT) quantum states
[1, 2] around the maximally mixed state is a foundational problem of quantum information theory.
Following Życzkowski, Horodecki, Sanpera, and Lewenstein [3], Gurvits and Barnum [4, 5] established
the exact radius of the largest Hilbert–Schmidt ball of separable states inscribed around the maximally
mixed state d12 Id2 in D(Cd ⊗ Cd ):
RGB (d) =

1
√
,
d d2 − 1

2
RGB
(d) =

1

1
d2 (d2 − 1)

,

(1)


a benchmark central to asymptotic volume estimates of separable states [6]. In parallel, entanglement
in symmetric (bosonic) two-particle systems Sym2 (Cd ) [7, 8] and its experimental detection via
T2 n
partial-transpose moments pPT
n (ρ) = Tr((ρ ) ) [9, 10, 11] have attracted sustained interest. Recently,
p
[12] used an sl3 (C) adjugate identity specific to d = 3 to prove the universal PPT ball r ≤ 5/6
5
(equivalently ∥ρ − ρiso ∥2F ≤ 486
) and close global non-PPT stability on the uniform-marginal two2
qutrit bosonic slice Du (Sym (C3 )), leaving open how these bounds extend to general d ≥ 2 and
whether the inscribed PPT ball radius is sharp.
In this paper we resolve all of these questions completely and purely analytically for every local
dimension d ≥ 2, without any d = 3 adjugate specialization or computer-assisted enumeration:
1. Universal sld (C) Cartesian-Split Frobenius Inequality (Section 2, Theorem 2.2): For
every d ≥ 2 and every traceless matrix W ∈ sld (C) (normal or non-normal), ∥W 2 ∥2F ≤ cd ∥W ∥4F
2 −3d+3
with sharp constant cd = dd(d−1)
, proved in three lines via the Cartesian split W = A + iK
d
(A, K ∈ Herm0 (C )) and Newton’s three-variable circle invariance x4 +y 4 +z 4 = 12 (x2 +y 2 +z 2 )2
on {x + y + z = 0}. This generalizes the d = 3 inequality ∥W 2 ∥2F ≤ 12 ∥W ∥4F of [12] (where
c2 = c3 = 12 is a unique coincidence!) to all d ≥ 2 with a far shorter proof and exact equality
characterization.
2. Universal SU(d) Vd -Irrep Projection Ceiling (Section 2, Theorem 2.3): Combining
Theorem 2.2 with the elementary Hilbert–Schmidt inequality ∥W 2 ∥2F ≤ Tr((W † W )2 ) collapses
the Vd -irrep projection of every pure partial transpose on Sym2 (Cd ) to ∥PVd ((|ψ⟩⟨ψ|)T2 )∥2F ≤
d3
for all d ≥ 2.
(d2 −1)(d+2)
3. Exact Inscribed Bosonic PPT Ball for All d ≥ 2 (Section 3, Theorem 3.1): On
Du (Sym2 (Cd )) = {ρ ∈ D(Sym2 (Cd )) : Tr2 (ρ) = d1 Id }, we prove that the exact radius of the
2
PSym2 is
largest inscribed PPT ball centered at ρiso = d(d+1)
s

RPPT (d) =

(d − 1)(d + 2)
d5 (d + 1)

(∀ d ≥ 2),

2
2 (d) = 1− 3 + 2 < 1 and R
satisfying the exact universal ratios RPPT
(d)/RGB
Bell (d)/RPPT (d) =
d2
d3
2
d . Sharpness is proved constructively by computing the exact closed-form diagonal spectrum
{ d12 , d22 , 2(d−1)
} of the boundary state ρ∗ on Sym2 (Cd ), showing λmin (ρ∗ |Sym2 ) = d12 > 0 so that
d3
ρ∗ (ε) produces valid entangled NPT states at distance (1 + ε)RPPT (d) for every ε ∈ (0, d+1
d−1 ].

4. Exact SU(2) Spectral Inversion and Dimensional Phase Transition d∗ = 3 → 4
(Section 4, Theorems 4.1 and 4.2): For two bosonic qubits (d = 2), (I2 ⊗σy )H T2 (I2 ⊗σy ) =
−H for all H ∈ 5, yielding spec(ρT2 ) = ( 12 , 12 −λ1 , 21 −λ2 , 12 −λ3 ), the exact separability criterion
1
λmax (ρ) ≤ 12 , exactness of the separable ball Rsep (2) = 2√
, and the exact conservation law
6
2

3
1
d −1 cubic
p3 (ρ) + pPT
3 (ρ) ≡ 2 p2 (ρ) − 4 . For general d ≥ 2, we prove that the constrained R
certificate closes global p3 + pPT
stability if and only if d ∈ {2, 3}, failing for every integer
3
d ≥ 4 via an explicit feasible q = 2 obstruction certified by Q(s + 4) = s5 + 20s4 + 142s3 +
432s2 + 529s + 172 > 0.

2

Universal sld (C) Cartesian-Split Frobenius Inequality and SU(d)
Projection Ceiling

†
Let Herm0 (Cd ) = {A ∈ Cd×d
q : A = A, Tr A = 0} denote the real space of traceless Hermitian

matrices, and let ∥M ∥F = Tr(M † M ) denote the Frobenius (Hilbert–Schmidt) norm [13, 14]. We
begin with a sharp quartic bound on Rd whose proof exploits an elementary three-variable invariance
of Newton’s power sums.

2


Lemma 2.1 (Sharp Real Traceless Quartic Bound via Newton Circle Invariance). For every integer
P
d ≥ 2 and every vector λ = (λ1 , . . . , λd ) ∈ Rd with di=1 λi = 0,
d
X

λ4i ≤ cd

i=1

d
X

λ2i

2

cd :=

,

i=1

d2 − 3d + 3
.
d(d − 1)

(2)

For d ∈ {2, 3}, c2 = c3 = 12 and equality holds identically for every λ ∈ Rd with λi = 0. For d ≥ 4,
equality holds for λ ̸= 0 if and only if λ is proportional (up to permutation) to the (1, d − 1)-split
vector (d − 1, −1, . . . , −1).
P

Proof. For d = 2, λ2 = −λ1 gives λ41 + λ42 = 2λ41 = 12 (2λ21 )2 = c2 (
obeys the exact Newton identity
λ41 + λ42 + (λ1 + λ2 )4 =

P 2 2
λi ) . For d = 3, λ3 = −(λ1 + λ2 )

2
1 2
λ1 + λ22 + (λ1 + λ2 )2 ,
2

(3)

so equality holds identically with c3 = 12 .
P
Now assume d ≥ 4 and, by homogeneity, maximize f (λ) = di=1 λ4i on the compact unit sphere
P
P
2
λi = 0, λ2i = 1} (note that d cd = d −3d+3
S = {λ ∈ Rd :
is equivalent to the classical
d−1
maximum sample kurtosis bound). At every point of S, the constraint gradients 1 and 2λ are linearly
independent (λ ⊥ 1 and ∥λ∥2 = 1), so any global maximizer λ∗ ∈ S satisfies the Lagrange equations
4λ3i − 2µλi − ν = 0 (i = 1, . . . , d). Because a degree-three polynomial has at most three real roots,
the entries of λ∗ take at most three distinct values.
We claim that no global maximizer λ∗ ∈ S for d ≥ 4 can take three distinct values. Suppose
for contradiction that λ∗ takes three distinct values α < β < γ with multiplicities n1 , n2 , n3 ≥ 1
(n1 + n2 + n3 = d ≥ 4). Since α, β, γ are the three distinct roots of 4t3 − 2µt − ν = 0, Vieta’s
formula forces α + β + γ = 0. Pick one coordinate index from each value class, say (i1 , i2 , i3 ) with
(λ∗i1 , λ∗i2 , λ∗i3 ) = (α, β, γ), and rotate only those three coordinates continuously along the circle
C =


(x, y, z) ∈ R3 : x + y + z = 0, x2 + y 2 + z 2 = α2 + β 2 + γ 2 ,

keeping all remaining d − 3 ≥ 1 coordinates fixed. By (3), x4 + y 4 + z 4 ≡ 12 (α2 + β 2 + γ 2 )2 is
identically constant on C, so every point λ̃(θ) along this continuous circle lies in S and attains the
same global maximum f (λ̃(θ)) = f (λ∗ ). At (α, β, γ), the tangent vector to C is proportional to
(1 × (α, β, γ)) = (γ − β, α − γ, β − α), whose three entries are all strictly nonzero because α < β < γ.
Choosing a sufficiently small nonzero rotation θ therefore moves all three entries (x(θ), y(θ), z(θ))
simultaneously to three distinct values disjoint from the finite set {α, β, γ}. Since at least one fixed
coordinate (d − 3 ≥ 1) remains in {α, β, γ}, the global maximizer λ̃(θ) exhibits at least four distinct
coordinate values, contradicting the cubic Lagrange condition.
Therefore every global maximizer λ∗ ∈ S for d ≥ 4 takes exactly two distinct values: p copies of
a > 0qand q = d −q
p copies of −b < 0 (1 ≤ p ≤ d − 1). The constraints pa = qb and pa2 + qb2 = 1 fix
q
p
a = dp and b = dq
, giving
(p + q) (p + q)2 − 3pq
p3 + q 3
f (λ ) = pa + qb =
=
d2 pq
d2 pq
∗

4

4


=

d
3
− .
pq d

Since p(d − p) − (d − 1) = (p − 1)(d − 1 − p) ≥ 0 for all 1 ≤ p ≤ d − 1, with strict inequality
whenever 2 ≤ p ≤ d − 2, pq is uniquely minimized at p ∈ {1, d − 1} (pq = d − 1), yielding
2 −3d+3
d
f (λ∗ ) ≤ d−1
− d3 = dd(d−1)
= cd with equality if and only if p ∈ {1, d − 1}.
Theorem 2.2 (Universal sld (C) Cartesian-Split Frobenius Inequality). For every integer d ≥ 2 and
every traceless matrix W ∈ sld (C) (normal or non-normal),
∥W 2 ∥2F ≤

d2 − 3d + 3
∥W ∥4F .
d(d − 1)

(4)

For W ̸= 0, equality holds if and only if W = eiθ K for some θ ∈ R and K ∈ Herm0 (Cd ) (where for
d ≥ 4, K is furthermore unitarily similar to a nonzero real multiple of diag(d − 1, −1, . . . , −1)).
3


1
Proof. Write the Cartesian decomposition W = A+iK, where A = 12 (W +W † ) and K = 2i
(W −W † )
d
2
2
2
2
2
2
both belong to Herm0 (C ) and satisfy ∥W ∥F = ∥A∥F + ∥K∥F . Then W = (A − K ) + i(AK + KA)
is an orthogonal sum of a Hermitian and a skew-Hermitian matrix, so the cross terms ∓2 Tr(A2 K 2 )
cancel identically:

∥W 2 ∥2F = ∥A2 − K 2 ∥2F + ∥AK + KA∥2F
= Tr(A4 ) + Tr(K 4 ) − 2 Tr(A2 K 2 ) + 2 Tr(A2 K 2 ) + 2 Tr (AK)2


= Tr(A4 ) + Tr(K 4 ) + 2 Tr (AK)2 .

(5)


Applying the Cauchy–Schwarz inequality twice in the Hilbert–Schmidt inner product ⟨X, Y ⟩ =
Tr(X † Y ) gives first
Tr (AK)2


= ⟨KA, AK⟩ ≤ ∥KA∥F ∥AK∥F = Tr(A2 K 2 ),

and second Tr(A2 K 2 ) = ⟨A2 , K 2 ⟩ ≤ ∥A2 ∥F ∥K 2 ∥F = Tr(A4 ) Tr(K 4 ). Substituting both bounds
into (5) and applying Lemma 2.1 to the real traceless spectra of A, K ∈ Herm0 (Cd ) yields in one line
p

q

∥W 2 ∥2F ≤ Tr(A4 ) + Tr(K 4 ) + 2 Tr(A4 ) Tr(K 4 ) =
≤

√

cd ∥A∥2F +

√

cd ∥K∥2F

2

q

Tr(A4 ) +

= cd ∥A∥2F + ∥K∥2F

2

=

q

2

Tr(K 4 )

d2 − 3d + 3
∥W ∥4F .
d(d − 1)

For equality when W ̸= 0, the first Cauchy–Schwarz step forces AK = KA (since ∥AK − KA∥2F =
2 Tr(A2 K 2 ) − 2 Tr((AK)2 ) = 0), so A and K are simultaneously unitarily diagonalizable with real
eigenvalues (ai ) and (ki ) summing to 0. If A = 0 or K = 0, W = eiθ K ′ immediately. If both
A, K ̸= 0, the second Cauchy–Schwarz step forces K 2 = α2 A2 (α > 0), so ki = εi αai with εi ∈ {±1}.
For d ≥ 4, Lemma 2.1 forces both a and k to be proportional to permutations of (d − 1, −1, . . . , −1),
and (d − 1)2 > 1 aligns their unique large entry, forcing ε1 = · · · = εd and hence K = ±αA. For
P
P
d ∈ {2, 3}, if the signs εi are not all equal on {i : ai ̸= 0}, then summing ai = 0 and εi ai = 0
forces a = 0 (for d = 2, a1 + a2 = 0 and a1 − a2 = 0; for d = 3, one sign differs, say ε1 = ε2 = −ε3 ,
giving a3 = 0 and then a1 + a2 = 0 with equal signs ε1 = ε2 on the nonzero entries!). Thus
in all dimensions d ≥ 2, equality holds iff W = eiθ K with K ∈ Herm0 (Cd ) attaining equality in
Lemma 2.1.
We now connect Theorem 2.2 to the representation theory of SU(d) on the symmetric subspace
Sym2 (Cd ) ⊂ Cd ⊗ Cd (dim Sym2 (Cd ) = d(d+1)
, projector PSym2 = 12 (Id2 + F ) where F |ab⟩ = |ba⟩).
2
Under M 7→ (U ⊗U )M (U ⊗U )† (U ∈ SU(d)), the real space Herm(Sym2 (Cd )) of dimension
decomposes orthogonally into three irreducible representations:
Herm(Sym2 (Cd )) = 1 ⊕ su(d) ⊕ Vd ,

dim Vd =

d2 (d + 3)(d − 1)
,
4

d(d+1) 2
2

(6)

where 1 = RPSym2 , su(d) = {L(B) := PSym2 (B ⊗ Id + Id ⊗ B)PSym2 : B ∈ Herm0 (Cd )}, and
Vd = {H ∈ Herm(Sym2 (Cd )) : Tr2 (H) = 0}.
Theorem 2.3 (Universal SU(d) Vd -Irrep Projection Ceiling for All d ≥ 2). Let d ≥ 2, let |ψ⟩ =
Pd
Tr Z
d
d
2
a,b=1 Zab |ab⟩ ∈ C ⊗ C be any unit vector (∥Z∥F = 1), and set W = Z − d Id ∈ sld (C) (∥W ∥F =
1 − d1 | Tr Z|2 ≤ 1). Then the orthogonal projection of (|ψ⟩⟨ψ|)T2 onto Vd ⊂ Herm(Sym2 (Cd )) obeys
the exact identity and sharp universal ceiling
1

 2
1
1
2
PVd (|ψ⟩⟨ψ|)T2 F =
+
∥W ∥4F + Tr(W 2 )
4 2(d + 1)(d + 2)
4

1
d+1
+
∥W 2 ∥2F −
Tr (W † W )2
2(d + 2)
2(d + 2)
3
d
d3
4
∥W
∥
≤
,
(7)
≤
F
(d2 − 1)(d + 2)
(d2 − 1)(d + 2)
√
attained when Tr Z = 0 and W is unitarily similar to eiθ W∗ , where W∗ = diag(d−1,−1,...,−1)
.
d(d−1)

4


Proof. Let |Ω⟩ = √1d

T2
a=1 |aa⟩. Under (H )ab,cd = Had,cb , bosonic symmetry HF = H gives
P
Hab,bc = Hab,cb and hence (H T2 |Ω⟩)ac = √1d db=1 Hab,bc = √1d (Tr2 H)ac = 0 for every H ∈ Vd .
P
T2
√ Z |Ω⟩+|ψ⊥ ⟩ with |ψ⊥ ⟩ =
Writing |ψ⟩ = Tr
a,b Wab |ab⟩ ⊥ |Ω⟩, we obtain PVd ((|ψ⟩⟨ψ|) ) = PVd (XS ),
d
where X = (|ψ⊥ ⟩⟨ψ⊥ |)T2 (Xab,cd = Wad Wcb ) and XS = PSym2 XPSym2 .
2 Tr A
2
For any A ∈ Herm(Sym2 (Cd )), its 1-component is A1 = d(d+1)
(Tr A)2 ).
PSym2 (∥A1 ∥2F = d(d+1)
2
For B ∈ Herm0 (Cd ), Tr2 (L(B)) = 12 (dB + 2B) = d+2
2 B and ∥L(B)∥F = 2 Tr(Tr2 (L(B))B) =
2
Tr A
2
(d + 2)∥B∥F . Setting B = d+2 (Tr2 (A) − d Id ) gives Tr2 (A − A1 − L(B)) = 0, so ∥Asu(d) ∥2F =
Tr A
4
2
4
4
4
2
2
2
2
d+2 ∥ Tr2 (A) − d Id ∥F = d+2 ∥ Tr2 (A)∥F − d(d+2) (Tr A) . Since d(d+2) − d(d+1) = (d+1)(d+2) , or-

Pd

thogonality of (6) yields

∥PVd (A)∥2F = ∥A∥2F −

2
4
∥ Tr2 (A)∥2F +
(Tr A)2 .
d+2
(d + 1)(d + 2)

(8)

Direct index contraction of XS = 14 (X +F X +XF +F XF ) using Tr(W ) = 0 gives the d-independent
formulas (cf. [12]):
• Tr(XS ) = 12 (Tr(X) + Tr(F X)) = 21 ∥W ∥2F ;
• ∥XS ∥2F = 14 (∥W ∥4F + 2∥W 2 ∥2F + | Tr(W 2 )|2 );
• T = Tr2 (XS ) = 14 (W W † + W † W ) and, by trace cyclicity Tr(W W † W † W ) = ∥W 2 ∥2F , ∥T ∥2F =
1
†
2
2 2
8 (Tr((W W ) ) + ∥W ∥F ).
Inserting these into (8) yields the exact identity in (7). Now apply three elementary bounds:
1. Hilbert–Schmidt Cauchy–Schwarz: ∥W 2 ∥2F = Tr((W † W )(W W † )) ≤ ∥W † W ∥F ∥W W † ∥F =
Tr((W † W )2 ), so

d+1
d
1
∥W 2 ∥2F −
Tr (W † W )2 ≤
∥W 2 ∥2F ;
2(d + 2)
2(d + 2)
2(d + 2)

2. Cauchy–Schwarz on Tr(W 2 ) = ⟨W † , W ⟩: | Tr(W 2 )|2 ≤ ∥W ∥4F ;
2

−3d+3
3. Theorem 2.2: ∥W 2 ∥2F ≤ dd(d−1)
∥W ∥4F .

Combining all three produces the exact algebraic collapse
2

1
d2 − 3d + 3 i
+
∥W ∥4F
2 2(d + 1)(d + 2) 2(d − 1)(d + 2)
(d − 1)(d + 1)(d + 2) + (d − 1) + (d + 1)(d2 − 3d + 3)
=
∥W ∥4F
2(d − 1)(d + 1)(d + 2)
d3
=
∥W ∥4F ,
(d2 − 1)(d + 2)

PVd (XS ) F ≤

h1

+

proving (7). At W = eiθ W∗ , W is normal with W † = e−2iθ W , so all three inequalities saturate
d3
simultaneously and ∥PVd (XS )∥2F = (d2 −1)(d+2)
.

3

Exact Inscribed PPT Ball in Du (Sym2 (Cd )) for All d ≥ 2

Consider the uniform-marginal bipartite bosonic density-matrix slice
Du (Sym2 (Cd )) =

n

ρ ∈ Herm+ (Sym2 (Cd )) : Tr(ρ) = 1, Tr2 (ρ) =

5

1 o
Id ,
d

(9)


2

−3d+3
Figure 1: (a) Universal sld (C) Frobenius constant cd = dd(d−1)
(Theorem 2.2, with the unique coin3

d
cidence c2 = c3 = 12 ) and exact SU(d) Vd -irrep ceiling (d2 −1)(d+2)
(Theorem 2.3) across d = 2, . . . , 12.
(b) Verification cloud of 1,500
traceless
matrices
W
∈
sl
(C)
(∥W
∥F = 1) confirming the Cartesian4
√
√
√
7
2
2
2
4
4
split envelope ∥W ∥F ≤ ( Tr A + Tr K ) ≤ 12 and unique summit at diag(3, −1, −1, −1)/ 12.
2
PSym2 ∈ Du (Sym2 (Cd )). Every ρ ∈ Du (Sym2 (Cd ))
centered at the isotropic bosonic state ρiso = d(d+1)
has the unique decomposition ρ = ρiso +H with H ∈ Vd , Hilbert–Schmidt distance rρ = ∥ρ−ρiso ∥F =
2
∥H∥F , purity p2 (ρ) = Tr(ρ2 ) = d(d+1)
+ rρ2 , and partial transpose

ρT2 =


1
Id2 + d|Ω⟩⟨Ω| + H T2 ,
d(d + 1)

(10)

1
which acts as d1 on |Ω⟩ and as d(d+1)
Id2 −1 + H T2 ||Ω⟩⊥ on |Ω⟩⊥ .

Theorem 3.1 (Exact Inscribed Bosonic PPT Ball for All d ≥ 2 — Uniform-Marginal Bosonic
Gurvits–Barnum Theorem). For every integer d ≥ 2, the exact Hilbert–Schmidt radius of the largest
PPT ball centered at ρiso inscribed in Du (Sym2 (Cd )) is
s

RPPT Du (Sym2 (Cd )) =

(d − 1)(d + 2)
.
d5 (d + 1)

(11)

Equivalently:
1. Universal PPT sufficiency: Every ρ ∈ Du (Sym2 (Cd )) with ∥ρ − ρiso ∥F ≤ RPPT (d) — or
4
2 +d−2
equivalently purity p2 (ρ) ≤ pPPT
(d) := 2d d+d
— satisfies ρT2 ≥ 0.
5 (d+1)
2
√
2. Analytic sharpness via explicit NPT boundary states: Setting W∗ = diag(d−1,−1,...,−1)
,
d(d−1)

(d−1)(d+2)
T2
|ψ∗ ⟩ = d−1
, the operator ρ∗ =
a=0 (W∗ )aa |aa⟩, H0 = PVd ((|ψ∗ ⟩⟨ψ∗ |) ), and κPPT =
d4
ρiso − κPPT H0 is diagonal in the standard orthonormal basis {|00⟩, |ψ0i ⟩, |ii⟩, |ψij ⟩} of Sym2 (Cd )
√
for a < b) with exact eigenvalues
(|ψab ⟩ = |ab⟩+|ba⟩
2

P

spec ρ∗ |Sym2 (Cd )


=

n

1
,
d2
|{z}

mult 1

2
2(d − 1) o
,
,
3
d2
|{z}
| d{z }

mult d−1

mult

λmin ρ∗ |Sym2 (Cd )


=

1
> 0, (12)
d2

d(d−1)
2

while λmin (ρT∗ 2 ) = ⟨ψ∗ |ρT∗ 2 |ψ∗ ⟩ = 0 and ∥ρ∗ − ρiso ∥F = RPPT (d). Consequently, for every
ε ∈ (0, d+1
d−1 ],
ρ∗ (ε) := ρiso − (1 + ε)κPPT H0 ∈ Du (Sym2 (Cd ))
is a valid bosonic quantum state at distance (1 + ε)RPPT (d) that is strictly NPT (entangled),
ε
with ⟨ψ∗ |ρ∗ (ε)T2 |ψ∗ ⟩ = − d(d+1)
< 0.
6


3. Universal geometric ratios: Compared against the full-space Gurvits–Barnum ball RGB (d) =
√1
[4] and the maximally entangled Bell vertex |Ω⟩⟨Ω| at radius RBell (d) = ∥|Ω⟩⟨Ω| −
d d2 −1
ρiso ∥F =

r

(d−1)(d+2)
d(d+1) ,

2
(d − 1)2 (d + 2)
3
2
RPPT
(d)
=
= 1 − 2 + 3 < 1,
2
3
d
d
d
RGB (d)

RBell (d)
= d2
RPPT (d)

(∀ d ≥ 2). (13)

Proof. (1) For any ρ = ρiso + H ∈ Du (Sym2 (Cd )) (H ∈ Vd ) and any unit vector |ψ⟩ ∈ Cd ⊗ Cd ,
Cauchy–Schwarz and Theorem 2.3 give
s

⟨ψ|H |ψ⟩ = Tr HPVd ((|ψ⟩⟨ψ|) )
T2

T2 

≤ ∥H∥F

d3
.
(d2 − 1)(d + 2)

1
Since ρT2 ||Ω⟩⊥ = d(d+1)
Id2 −1 + H T2 ||Ω⟩⊥ and ρT2 |Ω⟩ = d1 |Ω⟩, we have ρT2 ≥ 0 whenever ∥H∥2F ≤
1/(d(d+1))2
2
= (d−1)(d+2)
= RPPT
(d).
d3 /((d2 −1)(d+2))
d5 (d+1)
d−1
(2) Write w0 = √
and wi =
d(d−1)

√ −1

d(d−1)

(1 ≤ i ≤ d − 1). For X = (|ψ∗ ⟩⟨ψ∗ |)T2 , direct

evaluation gives Xab,cd = (W∗ )ad (W∗ )cb = wa wb δa,d δb,c , i.e., X maps |ab⟩ to wa wb |ba⟩. Therefore
XS = PSym2 XPSym2 is strictly diagonal in the standard orthonormal basis of Sym2 (Cd ), with
1
1
2
eigenvalues w02 = d−1
d on |00⟩, w0 w1 = − d on |ψ0i ⟩ (1 ≤ i ≤ d − 1), and w1 = d(d−1) on |ii⟩ (i ≥ 1)
and |ψij ⟩ (1 ≤ i < j ≤ d − 1). Moreover, Tr(XS ) = 12 and T = Tr2 (XS ) = 12 W∗2 is diagonal with
2
1
1
entries T00 = d−1
2d and Tii = 2d(d−1) (i ≥ 1). Hence B = d+2 (T − 2d Id ) is diagonal with entries
b0 =

1
d−2
2 d − 1
−
=
,
d + 2 2d
2d
d(d + 2)

b1 =

2 
1
1
d−2
−
= −
,
d + 2 2d(d − 1) 2d
d(d − 1)(d + 2)

and L(B) = PSym2 (B ⊗ Id + Id ⊗ B)PSym2 is likewise diagonal in the standard basis of Sym2 (Cd )
1
with eigenvalue ba + bb on |aa⟩ or |ψab ⟩. Subtracting A1 = d(d+1)
PSym2 and L(B) from XS gives the
exact diagonal eigenvalues of H0 = PVd (XS ):
1
2(d − 2)
d2
d−1
−
−
=
,
d
d(d + 1) d(d + 2)
(d + 1)(d + 2)
1
1
(d − 2)2
2d2
λ|ψ0i ⟩ (H0 ) = − −
−
= −
,
d d(d + 1) d(d − 1)(d + 2)
(d − 1)(d + 1)(d + 2)
1
1
2(d − 2)
2d
λ|ii⟩,|ψij ⟩ (H0 ) =
−
+
=
.
d(d − 1) d(d + 1) d(d − 1)(d + 2)
(d − 1)(d + 1)(d + 2)
λ|00⟩ (H0 ) =

Summing squared eigenvalues with multiplicities (1, d − 1, d(d−1)
) confirms
2
d3 d(d − 1) + 4d + 2
d3
=
=
.
(d − 1)(d + 1)2 (d + 2)2
(d2 − 1)(d + 2)


∥H0 ∥2F

2
Substituting κPPT = 1/(d(d+1))
= (d−1)(d+2)
into ρ∗ = d(d+1)
PSym2 − κPPT H0 immediately yields the
d4
∥H ∥2

three eigenvalues in (12):

0 F

2
d−1
1
−
= 2,
d(d + 1) d2 (d + 1)
d

2
2
2
+
= 2,
d(d + 1) d2 (d + 1)
d

2
2
2(d − 1)
−
=
.
d(d + 1) d3 (d + 1)
d3

Since d ≤ 2(d − 1) < 2d for all d ≥ 2, we have 0 < d12 ≤ 2(d−1)
< d22 , proving ρ∗ > 0 on
d3
2
1
1
d
T
Sym (C ). Moreover, ⟨ψ∗ |ρ∗ 2 |ψ∗ ⟩ = d(d+1) − κPPT Tr(H0 XS ) = d(d+1) − κPPT ∥H0 ∥2F = 0, and

7


Table 1: Exact universal constants across dimensions d = 2, . . . , 7: irrep dimension dim Vd , sld (C)
2
Frobenius constant cd , SU(d) Vd -irrep ceiling, exact inscribed bosonic PPT ball RPPT
(d) and
PPT
2
2
RPPT (d), critical PPT purity p2 (d), Gurvits–Barnum ratio RPPT /RGB , and minimal eigenvalue
λmin (ρ∗ ) = d12 of the sharp boundary state ρ∗ .
d

dim Vd

cd

Vd ceiling

2
Exact RPPT
(d)

RPPT (d)

pPPT
(d)
2

2
2
RPPT
/RGB

λmin (ρ∗ )

2
3
4
5
6
7

5
27
84
200
405
735

1/2
1/2
7/12
13/20
7/10
31/42

2/3
27/40
32/45
125/168
27/35
343/432

1/24
5/486
9/2560
14/9375
5/6804
27/67228

0.20412
0.10143
0.05929
0.03864
0.02711
0.02004

3/8
43/243
53/512
213/3125
47/972
607/16807

1/2
20/27
27/32
112/125
25/27
324/343

1/4
1/9
1/16
1/25
1/36
1/49

Figure 2: Exact inscribed bosonic PPT ball (Theorem 3.1). (a) Log-scale radii across d = 2, . . . , 12:
exact bosonic PPT ball RPPT (d), full-space Gurvits–Barnum ball RGB (d), and maximally entangled
2
2 (d) = 1 − 3 +
Bell vertex RBell (d) = d2 RPPT (d). (b) Universal Gurvits–Barnum ratio RPPT
(d)/RGB
d2
2
2
2λ
approaching
1,
alongside
the
scaled
eigenvalues
d
λ(ρ
)
showing
strict
positivity
d
(ρ
∗
min ∗ ) =
d3
1 > 0 for all d ≥ 2.
∥ρ∗ − ρiso ∥F = κPPT ∥H0 ∥F = RPPT (d). For ρ∗ (ε) = ρiso − (1 + ε)κPPT H0 (ε > 0), its three
eigenvalue branches on Sym2 (Cd ) are
(d + 1) − (d − 1)ε
,
d2 (d + 1)

2(d + 1 + ε)
,
d2 (d + 1)

2(d − 1)
2ε
− 3
.
3
d
d (d + 1)

d+1
For every ε ∈ (0, d−1
], the first branch is ≥ 0 (vanishing at ε = d+1
d−1 ), the second is > 0, and the
2
third is at least 2(d−1)
− d3 (d−1)
= d2(d−2)
2 (d−1) ≥ 0 (strictly positive for d ≥ 3, and equal to 0 at d = 2
d3
ε
where ρ∗ (3) = |ψ01 ⟩⟨ψ01 | is pure). Meanwhile ⟨ψ∗ |ρ∗ (ε)T2 |ψ∗ ⟩ = − d(d+1)
< 0, so ρ∗ (ε) is a valid
entangled NPT state at distance (1 + ε)RPPT (d), proving that no ball of radius strictly larger than
RPPT (d) consists solely of PPT states.
2
1
2
2 (d) =
(3) Dividing RPPT
(d) = (d−1)(d+2)
by RGB
yields (d−1)d3(d+2) = 1− d32 + d23 < 1 (since
d5 (d+1)
d2 (d2 −1)
(d−1)(d+2)
2
2 (d) = 1 −
2
3d − 2 > 0). Finally, RBell
= d4 RPPT
(d), so RBell (d)/RPPT (d) = d2 .
d(d+1) =
d(d+1)

Remark 3.2 (Universal Negativity Ceiling 1/d on Du (Sym2 (Cd ))). Writing any ρ ∈ Du (Sym2 (Cd ))
P
P
P
as ρ = s |ϕs ⟩⟨ϕs | with symmetric matrices Φs = ΦTs ∈ Cd×d ( s Φs Φ†s = s Φ†s Φs = d1 Id ),
P
P
T2
†
T †
any unit vector |v⟩ =
a,b Vab |ab⟩ (∥V ∥F = 1) satisfies |⟨v|ρ |v⟩| = |
s Tr(V Φs V Φs )| ≤
q

q

P
†
1
1
2
2
T † 2
s ∥Φs V ∥F
s ∥V Φs ∥F = d ∥V ∥F = d ,
transpose d1 F has d(d−1)
eigenvalues − d1 ).
2
P

attained at the Bell state |Ω⟩⟨Ω| (whose partial

8


4

Exact SU(2) Partial-Transpose Spectral Inversion and the Dimensional Phase Transition d∗ = 3 → 4

We now examine partial-transpose moments across d ≥ 2, uncovering an exact spectral duality at
d = 2 and a sharp dimensional phase transition at d∗ = 3 → 4.
Theorem 4.1 (Exact SU(2) Spectral
Inversion, Separability Criterion, and Cubic Conservation

0
−i
Law). Let d = 2 and let σy = i 0 be the Pauli-Y matrix. Then:
1. Unitary partial-transpose sign flip: Every traceless uniform-marginal bosonic operator
H ∈ 5 ⊂ Herm(Sym2 (C2 )) satisfies the exact unitary operator identity
(I2 ⊗ σy ) H T2 (I2 ⊗ σy ) = −H.

(14)

2. Exact dual spectrum and separability threshold: For every ρ ∈ Du (Sym2 (C2 )) with
P
eigenvalues (λ1 , λ2 , λ3 ) on the triplet subspace Sym2 (C2 ) ( 3i=1 λi = 1), the complete spectrum
of its partial transpose is
spec(ρT2 ) =

1

2

,


1
1
1
− λ1 ,
− λ2 ,
− λ3 .
2
2
2

(15)

1
Hence ρ is separable (equivalently PPT [1, 2]) if and only if λmax (ρ) ≤ 12 , and RPPT (2) = 2√
6

(p2 (ρ) ≤ 83 ) is the exact radius of the largest inscribed separable ball in Du (Sym2 (C2 )).

3. Exact all-moment and cubic conservation laws: For every ρ ∈ Du (Sym2 (C2 )) (separable
or entangled), Tr((H T2 )m ) = (−1)m Tr(H m ) for all m ≥ 1, and the third-order moments obey
the exact identity
1
3
p2 (ρ) − .
(16)
p3 (ρ) + pPT
3 (ρ) =
2
4
Proof. (1) In the two-qubit Pauli basis {I2 , σ1 , σ2 , σ3 }, any Hermitian operator H ∈ Herm(Sym2 (C2 ))
with Tr1 (H) = Tr2 (H) = 0 and H = F HF has zero I2 ⊗ I2 , σα ⊗ I2 , and I2 ⊗ σβ components,
and antisymmetric σα ⊗ σβ coefficients vanish by F H = HF ; moreover, since PSym2 = 14 (3I4 +
P
P3
α σαP⊗ σα ) and Tr(H(I4 − F )) = 0 forces
α=1 Tαα = 0, every H ∈ 5 expands uniquely as
3
H = α,β=1 Tαβ σα ⊗ σβ with real symmetric traceless T = (Tαβ ). Since σy σβT σy = −σβ for all
β ∈ {1, 2, 3},
(I2 ⊗ σy ) H T2 (I2 ⊗ σy ) =

3
X

Tαβ σα ⊗ (σy σβT σy ) = −

α,β=1

3
X

Tαβ σα ⊗ σβ = −H.

α,β=1

(2) Write ρ = 13 PSym2 + H (H ∈ 5), so ρT2 = 16 (I4 + 2|Ω⟩⟨Ω|) + H T2 . Notice that (I2 ⊗ σy )|Ω⟩ =
√i (|01⟩ − |10⟩) = i|ψ − ⟩, the antisymmetric singlet orthogonal to Sym2 (C2 )! Conjugating ρT2 by
2
the unitary U = I2 ⊗ σy maps |Ω⟩⟨Ω| to I4 − PSym2 = |ψ − ⟩⟨ψ − | and maps H T2 to −H (which is
supported on Sym2 (C2 )):
U ρT2 U † =

1

1

1 −
1
|ψ ⟩⟨ψ − | + PSym2 − H = |ψ − ⟩⟨ψ − | + PSym2 − ρ .
2
6
2
2

Because |ψ − ⟩ ⊥ Sym2 (C2 ), reading off the eigenvalues on C|ψ − ⟩ ⊕ Sym2 (C2 ) establishes (15). For
two qubits, PPT is necessary and sufficient for separability [2], so ρ is separable iff 12 − λi ≥ 0 for
i = 1, 2, 3, i.e., λmax (ρ) ≤ 12 (mirroring the classical Bell-diagonal separability criterion once T is
diagonalized by a symmetric SU(2) rotation U ⊗ U ).
P
(3) By (15) and 3i=1 λi = 1,
p3 (ρ) + pPT
3 (ρ) =

3
X
i=1

λ3i +

3 
3
3
3
1 3 3X
3X
3
1
1 X
1
+
− λi
= + −
λi +
λ2 = p2 (ρ) − .
8 i=1 2
8 8 4 i=1
2 i=1 i
2
4

9


Finally, consider the natural generalization of the d = 3 symmetrized cubic stability functional [12]
(d)
2d
to arbitrary d ≥ 2 on A+ = {M = d2 ρ : ρ ∈ Du (Sym2 (Cd ))}, with isotropic center Miso = d+1
PSym2
2
e
e
and rescaled traceless perturbation H := M − Miso = d (ρ − ρiso ) ∈ Vd (∥H∥F = r):
Φd (M ) := d4 −


12d
Tr(M 2 ) + 2 Tr(M 3 ) + 2 Tr (M T2 )3 .
d+1

(17)

e and M T2 = M T2 + H
e T2 (using Tr(H)
e = 0, P
e e T2
e
Expanding M = Miso + H
iso
Sym2 H = H, H |Ω⟩ = 0,
e T2 )2 ) = r 2 ) yields
and Tr((H

Φd (M ) − Φd (Miso ) =


6d 2
e 3 ) + 2 Tr (H
e T2 )3 .
r + 2 Tr(H
d+1

(18)
2

2

))
Since M ≥ 0 on Sym2 (Cd ) and Tr(M ) = d2 , Cauchy–Schwarz yields Tr(M 3 ) ≥ (Tr(M
Tr(M )
2d3

1
+r
d2 d+1


2 2

=

e 3 ) ≥ − 4d r 2 + 22 r 4 , giving
and hence 2 Tr(H
d+1
d

Φd (M ) − Φd (Miso ) ≥


2d 2
2
e T2 )3 .
r + 2 r4 + 2 Tr (H
d+1
d

(19)

q

d3
), so for r > 0
(d2 −1)(d+2)
P
P
2
e T2 | ⊥ )/r ∈ Rd −1 satisfies
yj = 0,
yj2 = 1, and yj ≥ −ad .
the unit-norm spectrum y = λ(H
|Ω⟩
2
e T2 )3 ) ≥ −γd r 3 via the constrained Rd −1 spherical minimum under yj ≥ −ad , the
Bounding Tr((H
2d
resulting quadratic envelope d+1
− 2γd r + d22 r2 stays strictly positive for all r > 0 if and only if its
q
4
discriminant is negative, i.e., γd < d(d+1)
.

e T2 | ⊥ obeys λj ≥ −ad r (ad =
By Theorem 2.3, every eigenvalue λj of H
|Ω⟩

Theorem 4.2 (Sharp Dimensional Phase Transition d∗ = 3 → 4 for Constrained Cubic Closure).
P
PD
PD
3
2
2
Let γd := − min{ D
j=1 yj :
j=1 yj = 0,
j=1 yj = 1, yj ≥ −ad }, where D = d − 1 and ad =
q

2
d3
. Then the constrained Rd −1 cubic closure condition γd <
(d2 −1)(d+2)

q

4
d(d+1) holds if and only

if d ∈ {2, 3}:

1. For d = 2, γ2 = √16 <

q

2
2
3 (and indeed Φ2 (M ) − Φ2 (Miso ) ≡ 4r by Theorem 4.1); for d = 3,
√
√
30
16 15
176941
11
√1
γ3 ≤ 207
2450 + 735 < 323400 < 20 < 3 .

q

2. For every integer d ≥ 4, the two-value vector y ∈ RD with q = 2 entries equal to −
D − 2 entries equal to

q

D−2
2D and

2
D(D−2) is feasible (yj ≥ −ad ) and satisfies

γd2 ≥

(D − 4)2
4
>
2D(D − 2)
d(d + 1)

(∀ d ≥ 4),

(20)

certified by the strictly positive shifted degree-5 polynomial Q(s + 4) = s5 + 20s4 + 142s3 +
432s2 + 529s + 172 > 0 (∀s ≥ 0).
Proof. (1) For d = 2 (D = 3), a2 = 2/3 matches the unconstrained R3 p
spherical minimum attained
4
at q = 1, giving γ2 = √16 and γ22 = 16 < 32 = 2·3
. For d = 3 (D = 8, a3 = 27/40), let y ∗ ∈ R8 attain
the constrained minimum and let m be the number of active coordinates with yj∗ = −a3 . Since
P
ma23 ≤ (yj∗ )2 = 1 and 2a23 = 27
20 > 1, only m ∈ {0, 1} is possible. If m = 0, the interior Lagrange
equation 3(yj∗ )2 − 2µyj∗ − ν = 0 permits at most two distinct values (q negative, 8 − q positive); q = 1
p
p
P
11
is infeasible since 7/8 > 27/40, so q ≥ 2 and − (yj∗ )3 = √ 8−2q ≤ √496 = √16 < 20
. If m = 1
p

8q(8−q)

(say y1∗ = −a3 ), writing the remaining seven entries as yk∗ = a73 + wk (k = 2, . . . , 8) gives wk = 0
P
P
8
and v 2 := wk2 = 1 − 87 a23 = 35
. Expanding 8k=2 ( a73 + wk )3 and applying the unconstrained R7
P 3
7−2 3
cubic spherical bound − wk ≤ √
v = √542 v 3 yields
7·6
√
√
48 3 3
5 3
207 30 16 15
2
γ3 ≤
a − a3 v + √ v =
+
.
49 3 7
2450
735
42
P

10


3
1
Figure 3: (a) Exact SU(2) cubic moment conservation p3 (ρ) + pPT
3 (ρ) = 2 p2 (ρ) − 4 (Theorem 4.1)
2
1
2
over 400 random states in Du (Sym (C )), contrasting separable states (λmax ≤ 2 , exact inscribed
ball p2 ≤ 38 ) with entangled states (λmax > 12 ). (b) Sharp
dimensional phase transition d∗ = 3 → 4
p
(Theorem 4.2): γd stays below the closure threshold 4/(d(d + 1)) iff d ∈ {2, 3} and exceeds it for
every d ≥ 4 via the feasible q = 2 obstruction.

√
√
2
2
2
Using the Pell inequalities 30 < 241
15 < 31
44 (241 = 58081 > 58080 = 30 · 44 ) and
8 (31 = 961 >
49887
62
176941
177870
11
121
1
4
2
960 = 15 · 8 ) gives γ3 < 107800 + 735 = 323400 < 323400 = 20 , and 400 < 3 = 3·4 .
q

(2) Let d ≥ 4 and D = d2 − 1. The vector y ∈ RD with 2 entries u = −
q

2
v = D(D−2)
satisfies
simplifies to

P

D−2
2D and D − 2 entries

P
d2 −3
d3
yj = 0 and yj2 = 1. Feasibility u2 ≤ a2d reads 2(d
2 −1) ≤ (d2 −1)(d+2) , which

2d3 − (d2 − 3)(d + 2) = d3 − 2d2 + 3d + 6 = (d − 2)3 + 4(d − 2)2 + 7(d − 2) + 12 > 0
Its cubic sum equals − √ D−4

2D(D−2)

2

2

(∀ d ≥ 2).

2

(D−4)
−5)
4
, so γd2 ≥ 2D(D−2)
= 2(d2(d−1)(d
2 −3) . Comparing against d(d+1) ,

multiplying by 2d(d − 1)(d + 1)(d2 − 3) > 0 and cancelling the common factor (d + 1) yields the
exact quintic numerator
Q(d) := d(d2 − 5)2 − 8(d − 1)(d2 − 3) = d5 − 18d3 + 8d2 + 49d − 24.
While Q(3) = −48 < 0, substituting d = s + 4 (s ≥ 0) gives all six coefficients strictly positive:
Q(s + 4) = s5 + 20s4 + 142s3 + 432s2 + 529s + 172 > 0

(∀ s ≥ 0),

proving (20) for every integer d ≥ 4.

5

Five-Layer Verification Architecture and Reproducibility

Although every theorem in this paper is proved completely by hand with zero computer-assisted
enumeration, every identity, rational certificate, spectral formula, and adversarial stress test is
independently certified across five layers in the companion MIT repository (https://github.com/
lluiseriksson/exact-bosonic-ppt-ball-sld-cartesian-frobenius):
• Layer 1 (AST-Pure Exact-Q/Z Verifier): The script verify_bosonic_ppt_ball_sld.py
executes 16/16 exact rational/integer checks (C01–C16) with zero floating-point literals, zero
complex literals, and zero ast.Div nodes (self-audited in C01), writing SHA-256 digests to
MANIFEST.json.

11


• Layer 2 (Zero-Import Constructive Lean 4.36.0): lean/ExactBosonicPPTBallSLd.lean
proves 36 standalone theorems (t01–t36) under -DwarningAsError=true with 0 sorryAx and
0 Classical.choice (audited via #print axioms on all 36 theorems), formalizing Newton’s
circle invariance, (p, d−p)-split uniqueness, the SU(d) Vd algebraic collapse, the exact spectrum
and strict positivity of ρ∗ , the Gurvits–Barnum ratio 1 − d32 + d23 , the RBell /RPPT = d2 law,
the SU(2) cubic conservation identity, and the all-d ≥ 4 shifted quintic Q(s + 4) > 0.
• Layer 3 (Adversarial pytest): tests/test_adversarial.py tests 1,000 random sld (C)
matrices per dimension (d = 2, . . . , 6), exact-gradient L-BFGS-B adversarial maximization of
∥PVd (XS )∥2F (d = 2, . . . , 5), explicit NPT boundary states ρ∗ (ε) for d = 2, . . . , 8, SU(2) unitary
inversion across 200 random states, all table/figure decimals, and Lean source integrity.
• Layer 4 & Layer 5: scripts/generate_figures.py produces Figures 1–3 at 300 DPI;
four-pass pdflatex and bibtex compile this manuscript with 0 overfull boxes and 0 warnings.

6

Open Problems

2
Open Problem 6.1 (Full Bosonic Space D(Sym
(Cd )) and Exact Separable vs. PPT Balls for
r

d ≥ 3). Theorem 3.1 proves that RPPT (d) =

(d−1)(d+2)
is the exact inscribed PPT ball radius on
d5 (d+1)

the uniform-marginal slice Du (Sym2 (Cd )) for all d ≥ 2, and equals the exact separable ball radius for
d = 2. First, what is the exact inscribed PPT ball radius in the full bosonic state space D(Sym2 (Cd ))
once su(d) marginal perturbations are allowed? Second, for d ≥ 3 where PPT entangled bosonic
states can exist [8], does every state inside ∥ρ − ρiso ∥F ≤ RPPT (d) remain separable, or is there a
strict gap Rsep (d) < RPPT (d)?
Open Problem 6.2 (True Global Positivity of Φd (M ) ≥ Φd (Miso ) for d ≥ 4). Theorem 4.2 proves
that the single-eigenvalue Vd floor fails to close Φd (M ) ≥ Φd (Miso ) for d ≥ 4. Does the true bosonic
(d)
functional Φd (M ) ≥ Φd (Miso ) nevertheless hold globally on A+ for all d ≥ 4 once coupled SU(d)
spectral constraints on (H, H T2 ) are enforced, or does global positivity itself break down above a
finite critical dimension?
Open Problem 6.3 (Exact Inscribed PPT Balls on Antisymmetric (Λ2 (Cd )) and Multipartite
Bosonic (Symk (Cd )) Slices). Can the Cartesian-split inequality of Theorem 2.2 and SU(d) irrep
projection method be adapted to determine the exact inscribed PPT ball radii for fermionic twoparticle states Du (Λ2 (Cd )) (d ≥ 4) and k-boson symmetric states Du (Symk (Cd )) (k ≥ 3)?

References
[1] Asher Peres. Separability criterion for density matrices. Physical Review Letters, 77(8):1413–1415,
1996.
[2] Michał Horodecki, Paweł Horodecki, and Ryszard Horodecki. Separability of mixed states:
Necessary and sufficient conditions. Physics Letters A, 223(1–2):1–8, 1996.
[3] Karol Życzkowski, Paweł Horodecki, Anna Sanpera, and Maciej Lewenstein. Volume of the set
of separable states. Physical Review A, 58(2):883–892, 1998.
[4] Leonid Gurvits and Howard Barnum. Largest separable balls around the maximally mixed
bipartite quantum state. Physical Review A, 66(6):062311, 2002.
[5] Leonid Gurvits and Howard Barnum. Separable balls around the maximally mixed multipartite
quantum states. Physical Review A, 68(4):042312, 2003.
[6] Guillaume Aubrun and Stanisław J. Szarek. Tensor products of convex sets and the volume of
separable states on n qudits. Physical Review A, 73(2):022109, 2006.
12


[7] Kai Eckert, John Schliemann, Dagmar Bruß, and Maciej Lewenstein. Quantum correlations in
systems of indistinguishable particles. Annals of Physics, 299(1):88–127, 2002.
[8] Jordi Tura, Remigiusz Augusiak, Philipp Hyllus, Marek Kuś, Jan Samsonowicz, and Maciej
Lewenstein. Four-qubit entangled symmetric states with positive partial transpositions. Physical
Review A, 85(6):060302(R), 2012.
[9] Andreas Elben, Richard Kueng, Hsin-Yuan Huang, Rick van Bijnen, Christian Kokail, Marcello
Dalmonte, Pasquale Calabrese, Barbara Kraus, John Preskill, Peter Zoller, and Benoît Vermersch.
Mixed-state entanglement from local randomized measurements. Physical Review Letters,
125(20):200501, 2020.
[10] Xiao-Dong Yu, Satoya Imai, and Otfried Gühne. Optimal entanglement certification from
moments of the partial transpose. Physical Review Letters, 127(6):060504, 2021.
[11] Antoine Neven, Jose Carrasco, Vittorio Vitale, Christian Kokail, Andreas Elben, Marcello
Dalmonte, Pasquale Calabrese, Peter Zoller, Benoît Vermersch, Richard Kueng, and Barbara
Kraus. Symmetry-resolved entanglement detection using partial transpose moments. npj
Quantum Information, 7:152, 2021.
[12] Lluis Eriksson. Complete global non-ppt stability on Herm+ (Sym2 (C3 )) via the sl3 (C) adjugate
identity, universal rank-2 prime-3 exterior QFT law, and quintic prime-{2, 3, 5, 7, 11} arithmetic.
AI Research Repository (AIRR), Record ARR-2026-0RAB1GY65P9YJBQ8, 2026.
[13] Roger A. Horn and Charles R. Johnson. Matrix Analysis. Cambridge University Press,
Cambridge, 2nd edition, 2012.
[14] Rajendra Bhatia. Matrix Analysis. Springer, New York, 1997.

13
