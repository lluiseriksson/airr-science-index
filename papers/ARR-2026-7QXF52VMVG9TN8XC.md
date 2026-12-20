# Spectral Reflection-Positivity Trace-Ratio Bounds, Exact Kummer–Turán Decomposition, and Breaking the Theta(N^2) Fröhlich–Simon–Spencer Barrier to Linear O(alpha N) Scaling for Projective Spin Models FP^{N-1}

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7QXF52VMVG9TN8XC/](https://airr.science/papers/ARR-2026-7QXF52VMVG9TN8XC/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7QXF52VMVG9TN8XC/ARR-2026-7QXF52VMVG9TN8XC-v1.pdf](https://airr.science/papers/ARR-2026-7QXF52VMVG9TN8XC/ARR-2026-7QXF52VMVG9TN8XC-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7QXF52VMVG9TN8XC` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** projective spin model, Lebwohl-Lasher model, RP^{N-1} nematic liquid crystal, CP^{N-1} sigma model, HP^{N-1} sigma model, reflection positivity, infrared bound, Frohlich-Simon-Spencer bound, Angelescu-Zagrebnov bound, Kummer confluent hypergeometric function, Brascamp-Lieb inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 6.56/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267qxf52vmvg9tn8xc.v1](https://n2t.net/ark:/77985/a1arr20267qxf52vmvg9tn8xc.v1)

## How to Cite

> Lluis Eriksson (2026). Spectral Reflection-Positivity Trace-Ratio Bounds, Exact Kummer–Turán Decomposition, and Breaking the Theta(N^2) Fröhlich–Simon–Spencer Barrier to Linear O(alpha N) Scaling for Projective Spin Models FP^{N-1}. AIRR.SCIENCE, ARR-2026-7QXF52VMVG9TN8XC (v1). https://airr.science/papers/ARR-2026-7QXF52VMVG9TN8XC/

```bibtex
@article{arr_2026_7qxf52vmvg9tn8xc,
  author  = {Lluis Eriksson},
  title   = {{Spectral Reflection-Positivity Trace-Ratio Bounds, Exact Kummer–Turán Decomposition, and Breaking the Theta(N^2) Fröhlich–Simon–Spencer Barrier to Linear O(alpha N) Scaling for Projective Spin Models FP^{N-1}}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7QXF52VMVG9TN8XC (v1)},
  url     = {https://airr.science/papers/ARR-2026-7QXF52VMVG9TN8XC/},
}
```

## Abstract

For forty-four years, the sharpest universal rigorous upper bound on the inverse ordering temperature beta_c^{LRO}(FP^{N-1}, Z^d) of continuous-symmetry projective spin models—including real nematic liquid crystals RP^{N-1} (the Lebwohl-Lasher model at N=3), complex gauge-invariant CP^{N-1} sigma models, and quaternionic HP^{N-1} models on hypercubic lattices Z^d (d >= 3)—has been the matrix-order-parameter Fröhlich-Simon-Spencer (1976) / Angelescu-Zagrebnov (1982) infrared bound beta_c^{FSS}(FP^{N-1}, Z^d) = (1/2) N (alpha N + 1) I_d = Theta(alpha N^2), where alpha = (1/2) dim_R(F) in {1/2, 1, 2} and I_d is the d-dimensional Watson integral. Because linear Gaussian domination perturbs all D = (N-1)(alpha N + 1) = Theta(alpha N^2) ambient traceless-matrix directions rather than the dim_R(FP^{N-1}) = 2 alpha (N-1) intrinsic manifold directions, it overestimates the true Theta(alpha N) scaling in N by an entire factor of N. We resolve this barrier by combining a self-contained proof of Hilbert-space commutator-rotation infrared bounds with a new Spectral Reflection-Positivity Trace-Ratio Inequality (Theorem 1.1) valid for every compact multiplicity-free Gelfand pair Omega = G/H with real-valued symmetric positive kernel. On any even periodic torus Lambda_L = (Z/LZ)^d (L >= 4 even), bond-bisecting reflection positivity across the cut hyperplane of an edge e_0 = (0, e_1) forces the exterior two-site marginal operator Psi_{Lambda_L\{e_0\}} to be G-invariant and positive semidefinite (psi_m >= 0), converting the Gibbs expectation of the commutator-rotation kernel into an exact convex combination of its spherical-harmonic spectral multipliers Lambda_m(beta) <= sup_{m >= 0} Lambda_m(beta) and eliminating physical-space alternating-sign cancellations. Specializing to FP^{N-1} yields exact confluent hypergeometric eigenvalues c_m^{(alpha)}(beta) = beta^m ((alpha)_m / (alpha N)_{2m}) 1F1(m+alpha; 2m+alpha N; beta) governed by the strictly positive three-term identity p_m(r_m^{-1}-1) + q_m(1-r_{m+1}) = (alpha N + 2m - 1)/beta with exact monotonicity d r_{m+1}/d beta > 0, intrinsic-dimension Goldstone limit lim_{m->inf} Lambda_m(beta) = 2 alpha (N-1)/beta = dim_R(FP^{N-1})/beta, strictly decreasing tail envelope U_mon(m), and exact O(d^{-2}) FSS breaking for all N >= 3 (Theorem 1.2). From this structure we prove two scaling theorems (Theorem 1.3): (i) an explicit non-asymptotic linear-in-N upper bound beta_c^{LRO}(FP^{N-1}, Z^d) <= 4 alpha N for all d >= 3, N >= 3, and F in {R, C, H}; and (ii) via Euler-integral IBP and a 1D Brascamp-Lieb variance sandwich uniform on compact intervals [beta_tilde_0, 4], the division-algebra-universal large-N Spectral-RP constant limsup_{N->inf} beta_c^{LRO}/(alpha N) <= gamma_SRP(d):= (1 + sqrt(1+I_d^2))/(1 - I_d + sqrt(1+I_d^2)) (gamma_SRP(3) = 1.312975..., gamma_SRP(4) = 1.178388...). Using an AST-audited stdlib-only zero-float exact-Q verifier (4.86s total, certifying the full infinite half-line [beta_cert, infinity) via exact monotonicity dr_m/dbeta > 0) and 12 standalone pure-Init Lean 4.36.0 theorems, we certify 24 rational upper bounds paired with exact Dobrushin lower bounds (Theorem 1.4), including 3D Lebwohl-Lasher (RP^2) beta_c^{LRO} < 4041/2500 = 1.6164 (T_c* > 0.9279 vs FSS 0.7914 and MC 1.1225, closing 49.9% of the 44-year beta_c gap and 41.3% in T_c*), 3D RP^{39} < 27.749 (7.65x sharper than FSS 212.294), and 3D CP^{39} < 51.930 (7.98x sharper than FSS 414.479). Code: https://github.com/lluiseriksson/projective-spectral-rp-ir-bounds (v1.0.0).

## Full Text

AIRR.SCIENCE · ARR-2026-7QXF52VMVG9TN8XC v1 [Mathematical physics] 10 Dec 2026

Spectral Reflection-Positivity Trace-Ratio Bounds,
Exact Kummer–Turán Decomposition, and Breaking the
Θ(N 2) Fröhlich–Simon–Spencer Barrier to Linear O(αN )
Scaling for Projective Spin Models FP N −1
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 10, 2026
AIRR Record: ARR-2026-7QXF52VMVG9TN8XC | Code:
github.com/lluiseriksson/projective-spectral-rp-ir-bounds

Abstract
For forty-four years, the sharpest universal rigorous upper bound on the inverse ordering
temperature βcLRO (FP N −1 , Zd ) of continuous-symmetry projective spin models—including real
nematic liquid crystals RP N −1 (the Lebwohl–Lasher model at N = 3), complex gauge-invariant
CP N −1 sigma models, and quaternionic HP N −1 models on hypercubic lattices Zd (d ≥ 3)—has
been the matrix-order-parameter Fröhlich–Simon–Spencer (1976) / Angelescu–Zagrebnov (1982)
infrared bound βcFSS (FP N −1 , Zd ) = 12 N (αN + 1)Id = Θ(αN 2 ), where α := 12 dimR F ∈ { 12 , 1, 2}
and Id is the d-dimensional Watson integral. Because linear Gaussian domination perturbs
all D = (N − 1)(αN + 1) = Θ(αN 2 ) ambient traceless-matrix directions rather than the
dimR (FP N −1 ) = 2α(N − 1) intrinsic manifold directions, it overestimates the true Θ(αN )
ordering threshold by an entire factor of N .
We resolve this barrier by combining Hilbert-space commutator-rotation infrared bounds
with a new Spectral Reflection-Positivity Trace-Ratio Inequality (Theorem 1.1) valid for every
compact multiplicity-free Gelfand pair Ω = G/H. On any even periodic torus ΛL = (Z/LZ)d ,
bond-bisecting reflection positivity across the cut hyperplane of an edge e0 = (0, e1 ) forces
the exterior two-site marginal operator ΨΛL \{e0 } to be G-invariant and positive semidefinite
(ψm ≥ 0). Consequently, the Gibbs expectation of the commutator-rotation kernel is an exact
convex combination of its spherical-harmonic spectral multipliers Λm (β):

P∞

 Tr Ψ (CQ · K)
d ψ c (β)Λm (β)
P∞ m m m
= m=0
EΛL ,β CQ (u0 , ue1 ; β) =
≤ sup Λm (β),
Tr(ΨK)
m≥0
m=0 dm ψm cm (β)
eliminating alternating-sign physical-space cancellations completely. Specializing to FP N −1
with edge kernel K(u, v) = exp(β|⟨u, v⟩|2 ) yields exact confluent hypergeometric eigenvalues
(α)
(α)m
cm (β) = β m (αN
)2m 1 F1 (m + α; 2m + αN ; β) governed by a strictly positive three-term identity
−1
pm (rm
− 1) + qm (1 − rm+1 ) = (αN + 2m − 1)/β for rm := cm /cm−1 ∈ (0, 1) (Theorem 1.2). The
−1
−1
spectral multiplier Λm (β) = Gm (rm+1
−rm+1 )−Am (rm
−rm ) decays from Λ0 (β) = (1− N1 )(r1−1 −
N −1

)
r1 ) to the exact intrinsic-dimension Goldstone limit limm→∞ Λm (β) = 2α(Nβ −1) = dimR (FP
,
β
admits a strictly decreasing closed-form tail upper bound Umon (m), and strictly breaks FSS
−2)(αN +1)2
already at order O(d−2 ) for every N ≥ 3 by N (N
.
4(αN +2)d2
From this spectral structure we prove two main scaling theorems (Theorem 1.3): (i) an explicit,
non-asymptotic linear-in-N upper bound βcLRO (FP N −1 , Zd ) ≤ 4αN for all d ≥ 3, N ≥ 3, and
F ∈ {R, C, H}, breaking the Θ(αN 2 ) FSS bound by a full factor of N ; and (ii) via Euler-integral
integration-by-parts and a 1D Brascamp–Lieb variance sandwich uniform on compact intervals
[β̃0 , 4], the exact division-algebra-universal large-N Spectral-RP constant
p
1 + 1 + Id2
βcLRO (FP N −1 , Zd )
p
lim sup
≤ γSRP (d) :=
,
αN
1 − Id + 1 + Id2
N →∞

1


evaluating to γSRP (3) = 1.312975 . . . and γSRP (4) = 1.178388 . . . . Using an AST-audited,
stdlib-only zero-float exact-Q verifier (4.86 s total) and 12 standalone pure-Init Lean 4.36.0
theorems, we certify 24 exact rational upper bounds across d ∈ {3, 4, 5}, F ∈ {R, C, H}, and
d
N ∈ {3, . . . , 40} over the entire infinite half-line [βcert , ∞) (using exact monotonicity dβ
rm (β) > 0
FSS
to cover [βcert , min(βc , 4αN )] in exact rational interval arithmetic), paired with exact Dobrushin
uniqueness lower bounds (Theorem 1.4). Highlights include 3D Lebwohl–Lasher (RP 2 ) βcLRO <
4041/2500 = 1.6164 (Tc∗ > 0.9279 vs. FSS 0.7914 and Monte Carlo 1.1225, closing 49.9% of the
44-year Angelescu–Zagrebnov βc gap and 41.3% in Tc∗ ), 3D RP 39 βcLRO < 27.749 (7.65× sharper
than FSS 212.294), and 3D CP 39 βcLRO < 51.930 (7.98× sharper than FSS 414.479). All proofs
are self-contained and rely exclusively on peer-reviewed foundations.

1

Introduction and Main Results

1.1

The Θ(N 2 ) Ambient-Dimension Barrier in Projective Spin Models

Let F ∈ {R, C, H} be one of the three associative real division algebras with real dimension
κ := dimR F ∈ {1, 2, 4} and half-dimension parameter
α :=

o
κ n1
∈ 2 , 1, 2 .
2

(1)

For N ≥ 2, let S(FN ) = {u ∈ FN : ∥u∥ = 1} be the unit sphere equipped with normalized Haar
measure ρ, and let FP N −1 := S(FN )/S(F1 ) be the compact rank-one projective symmetric space of
real dimension
dimR (FP N −1 ) = κ(N − 1) = 2α(N − 1).
(2)
On the d-dimensional periodic hypercubic torus ΛL = (Z/LZ)d (L ≥ 4 even, d ≥ 3) with nearestneighbor edge set E(ΛL ), the ferromagnetic projective spin model at inverse temperature β > 0 is
defined by the Gibbs probability measure
dµΛL ,β (u) =

Y
Y
1
Kβ (ux , uy )
dρ(ux ),
ZΛL (β) {x,y}∈E(Λ )
x∈Λ

Kβ (u, v) := exp β |⟨u, v⟩|2 ,


(3)

L

L

where t(u, v) := |⟨u, v⟩|2 ∈ [0, 1] is the projective overlap invariant under u 7→ uζ (ζ ∈ S(F1 )). This
single family unifies three cornerstone models of mathematical physics:
• RP N −1 (α = 12 ): nematic liquid crystals with head-tail symmetry u ≡ −u, whose N = 3
P
case on Z3 is the classical Lebwohl–Lasher model [13, 8, 14] (with HLL = −ϵ P2 (ux · uy )
corresponding to β = 2T3 ∗ );
• CP N −1 (α = 1): gauge-invariant complex projective nonlinear sigma models and SU (N )
∼ S 2 recovers the classical
quantum-magnet / θ-vacuum lattice models (at N = 2, CP 1 =
Heisenberg O(3) model at βO(3) = β/2);
∼ S 4 recovers O(5) at
• HP N −1 (α = 2): quaternionic projective sigma models (at N = 2, HP 1 =
βO(5) = β/2).
The canonical traceless Hermitian/symmetric quadrupole order parameter is the matrix field
Q(u) := uu∗ −

1
IN ,
N

TrR (Q(u)Q(v)) := Re Tr(Q(u)Q(v)) = |⟨u, v⟩|2 −

1
,
N

(4)

taking values in the real vector space VF,N of traceless self-adjoint N × N matrices over F, which
has real dimension
Dα,N := dimR VF,N = (N − 1)(αN + 1),
(5)
and constant norm ∥Q(u)∥2F = 1 − N1 . Long-range orientational order (spontaneous breaking of
O(N )/U (N )/Sp(N ) symmetry) is detected by the Edwards–Anderson / thermodynamic quadrupole
2


condensate
m2Q (β) := lim sup
L→∞

X


1
E
Re
Tr(Q(u
)Q(u
))
,
x
y
Λ
,β
L
|ΛL |2 x,y∈Λ

(6)

L


βcLRO (FP N −1 , Zd ) := inf β > 0 : m2Q (β ′ ) > 0 ∀ β ′ > β

(7)

.

In 1976, Fröhlich, Simon, and Spencer (FSS) [9] introduced reflection-positivity Gaussian
domination for continuous-spin models, and in 1982 Angelescu and Zagrebnov [1] applied it
to the matrix order parameter Q(u) on RP N −1 to establish orientational long-range order in
d ≥ 3. Writing Kβ (u, v) = eβ(1−1/N ) exp(− β2 ∥Q(u) − Q(v)∥2F ) and applying linear shifts in an
D

PD

α,N
α,N b
orthonormal basis {Qγ }γ=1
of VF,N gives λ(k) γ=1
Gγ (k) ≤ Dα,N /β for all k ̸= 0, where
Pd
λ(k) := 2 j=1 (1 − cos kj ). Integrating over the Brillouin zone against 1/λ(k) with the d-dimensional
R
R ∞ −t
dk
2
d
Watson integral Id := [−π,π]d (2π)
d λ(k) =
0 (e I0 (t)) dt yields the classical FSS / Angelescu–
Zagrebnov bound

1−
=⇒

1
Dα,N
≤ m2Q (β) +
Id
N
2β

βcLRO (FP N −1 , Zd ) ≤ βcFSS (FP N −1 , Zd ) :=

N (αN + 1)
Id = Θ(αN 2 ).
2

(8)

For the 3D Lebwohl–Lasher model (RP 2 , N = 3, α = 12 , I3 = 0.5054620197 . . . ), (8) yields
FSS ≈ 0.7914), far from the high-precision Monte Carlo threshold β MC ≈
βcFSS = 15
c
4 I3 ≈ 1.8955 (Tc
∗
1.3363 (Tc = 1.1225 ± 0.0001 [14]). Worse still, as N → ∞ at fixed d ≥ 3, mean-field freeenergy analysis and large-N expansions [12, 4] show that the true ordering threshold scales linearly
in N , namely βc (FP N −1 , Zd ) = Θ(αN/d), whereas (8) grows quadratically as Θ(αN 2 ) because
linear Gaussian domination pays for all Dα,N = Θ(αN 2 ) ambient matrix directions instead of the
dimR (FP N −1 ) = 2α(N − 1) intrinsic tangent directions. While Biskup and Chayes [2] established
discontinuous first-order phase transitions in RP N −1 (N ≥ 3) in sufficiently high dimensions d ≫ 1
via mean-field chessboard bounds, for fixed physical dimensions d = 3, 4, 5 no rigorous infrared
bound has broken the Θ(αN 2 ) FSS / Angelescu–Zagrebnov barrier since 1982.

1.2

Summary of Main Theorems

In our recent work on continuous O(N ) spin models [7] (building on Qiu’s planar-rotation mechanism for 3D Ising [15] and our simplex-rotation bound for Potts models [6]), we introduced the
Hilbert-space commutator-rotation infrared bound via finite-rank skew-adjoint generators BM =
ΠM K −1/2 [Mf , K]K −1/2 ΠM on L2 (Ω, ρ). In physical space, however, applying that bound to projective spaces FP N −1 faces an immediate obstruction at large N : at orthogonal directors t = 0, the
spherical-harmonic expansion of CFP N −1 (0; β) alternates in sign with individual terms of size e+Ω(β) ,
obstructing naive pointwise bounding.
Our first theorem bypasses physical-space alternation completely by uncovering a structural
positivity property of the exterior two-site marginal on the periodic torus.
Theorem 1.1 (Spectral Reflection-Positivity Trace-Ratio Inequality). Let (Ω, ρ) be a compact
homogeneous space Ω = G/H forming a multiplicity-free Gelfand pair, with Peter–Weyl orthogonal
L
decomposition L2 (Ω, ρ) = ∞
H (dim Hm = dm , zonal spherical functions Rm normalized by
m=0
P m
Rm (u, u) = 1). Let K(u, v) = ∞
m=0 dm cm Rm (u, v) be a continuous, real-valued, pointwise strictly
positive (K(u, v) > 0), symmetric, G-invariant trace-class kernel with all eigenvalues cm > 0, and let
PD
∞
{Qγ }D
γ=1 Qγ (u)Qγ (v) = q(u, v)
γ=1 ⊂ L (Ω, R) be a real G-equivariant observable family such that
is G-invariant and the commutator-rotation kernel
CQ (u, v) :=

D
X
γ=1

(KMQγ K −1 MQγ K)(u, v)
− Qγ (u)Qγ (v)
K(u, v)

satisfies (CQ · K)|Hm = cm Λm IHm with
ΛL = (Z/LZ)d (L ≥ 4 even, d ≥ 3):

P∞

!

(9)

m=0 dm cm |Λm | < ∞. Then on every even periodic torus

3


(a) The exterior two-site marginal operator ΨΛL \{e0 } (u0 , ue1 ) :=
e̸=e0 K(ue , ve ) x̸=0,e1 dρ(ux )
across e0 = (0, e1 ) is G-invariant, trace-class, and positive semidefinite: its eigenvalues
P
satisfy ψm ≥ 0 for every m ≥ 0, with ∞
m=0 dm ψm cm = ZΛL > 0.
RQ

Q

(b) Consequently, the Gibbs expectation of CQ (u0 , ue1 ) is an exact convex combination of {Λm }m≥0 ,
Tr ΨΛL \{e0 } (CQ · K)

EΛL CQ (u0 , ue1 ) =
=
Tr ΨΛL \{e0 } K


P∞
m=0 dm ψm cm Λm
P
≤ sup Λm .
∞
m=0 dm ψm cm

m≥0

(10)

b
(c) If the commutator-rotation infrared bound λ(k) D
γ=1 GΛL ,γ (k) ≤ EΛL [CQ (u0 , ue1 )] holds for all
2 R P
∗
2
k ∈ ΛL \ {0} and supm≥0 Λm < Id Ω γ Qγ (u) dρ(u), then the model exhibits spontaneous
long-range order m2Q > 0.
P

Theorem 1.1 is completely general for compact multiplicity-free Gelfand pairs with real-valued
symmetric positive kernels (applying to spheres S N −1 and projective spaces FP N −1 , with natural
extensions to higher-rank Grassmannians and compact Lie groups subject to real-basis verification).
Specializing to all three projective families FP N −1 (F ∈ {R, C, H}) reveals an exact confluent
hypergeometric algebraic structure.
Theorem 1.2 (Unified Kummer–Turán Spectral Decomposition and Goldstone Limit for FP N −1 ).
Fix α ∈ { 12 , 1, 2}, N ≥ 2, b := αN , and β > 0, with Kβ (u, v) = exp(β|⟨u, v⟩|2 ) and Q(u) = uu∗ − N1 IN
on FP N −1 .
(a) Exact eigenvalues and positive three-term identity. The zonal eigenvalues of Kβ on Hm are
m
c(α)
m (β) = β

(α)m
1 F1 (m + α; 2m + b; β) > 0
(b)2m
(α)

(m ≥ 0),

(11)

(α)

and their consecutive ratios rm := cm (β)/cm−1 (β) ∈ (0, 1) satisfy the exact positive identity


pm


1
b + 2m − 1
− 1 + qm 1 − rm+1 =
rm
β


(∀ m ≥ 1),

(12)

m+α−1
where pm := b+2m−2
∈ (0, 1) and qm := b−α+m
b+2m ∈ (0, 1). Moreover, every ratio rm (β) (m ≥ 1) is
d
2m+b
strictly increasing in β > 0, with dβ rm+1 (β) = m+b−α
Varpm,β (s) > 0, whence Λ0 (β) is strictly
decreasing in β > 0.

(b) Exact spectral multiplier and intrinsic-dimension Goldstone limit. With Jacobi multiplication
m
b+m−1
weights Am = b+2m−1
pm and Gm = b+2m−1
qm (A0 = 0, G0 = 1 − N1 ), the eigenvalues Λm (β)
(α)

of CQ · Kβ divided by cm (β) are
1
− r1 (β) ,
rm+1
r1 (β)
(13)
P
−1
yielding the physical-space identity CFP N −1 (t; β)eβt = ∞
d
G
(r
−
r
)(c
R
(t)
−
m+1
m m
m=0 m m m+1
cm+1 Rm+1 (t)) and the exact high-mode intrinsic-dimension Goldstone limit
Λm (β) = Gm


1


− rm+1 − Am

lim Λm (β) =

m→∞

1
− rm ,
rm


Λ0 (β) = 1 −

1
N


2α(N − 1)
dimR (FP N −1 )
=
.
β
β


(14)

(c) Strictly decreasing closed-form tail upper bound. For every N ≥ 3 and every m ≥ 1 such that
b−2α
D(m) := b+2m−1
− b+2m−2
> 0 (hence D(m + 2) > 0),
β
Λm (β) < Umon (m; α, N, β)


2(b − α) b + 1 − 2α
(b − α)(b − 1)
2b − 2α − 1
:=
+
+
β
β
(α + m)(b + 2m − 1)
b + 2m − 1
b − 2α
Gm
1
+
+
+
,
2(b + 2m − 2) 2pm+1 D(m + 2) 4D(m)
4

(15)


where every term of Umon (m; α, N, β) is strictly decreasing in m and limm→∞ Umon (m) =
2α(N −1)
.
β
(d) Exact O(d−2 ) FSS breaking for all N ≥ 3. As β → 0,
Λ0 (β) =

(N − 1)(αN + 1) (N − 2)(N − 1)(αN + 1)
−
+ O(β),
β
N (αN + 2)

(16)

2

−2)(αN +1)
strictly improving βcFSS (FP N −1 , Zd ) at order O(d−2 ) by N (N
+O(d−3 ) for every N ≥ 3
4(αN +2)d2
(vanishing identically at N = 2, where O(N ) improvement begins at O(d−3 ) [7]).

Combining Theorems 1.1 and 1.2 breaks the 44-year Θ(αN 2 ) barrier to linear O(αN ) scaling
both non-asymptotically for all (d, N ) and asymptotically with an exact universal constant.
Theorem 1.3 (Breaking the Θ(αN 2 ) Barrier to Linear O(αN ) Scaling). Let F ∈ {R, C, H} (α ∈
{ 12 , 1, 2}) and d ≥ 3.
(a) Explicit non-asymptotic linear-N bound. For every d ≥ 3, every N ≥ 3, and every α ∈ { 12 , 1, 2},
βcLRO (FP N −1 , Zd ) ≤ 4 αN


i.e., 2N for RP N −1 , 4N for CP N −1 , 8N for HP N −1 ,
(17)
1
FSS
N
−1
d
2
improving over βc (FP
, Z ) = 2 N (αN + 1)Id = Θ(αN ) by an entire factor of N .
(b) Exact division-algebra-universal large-N Spectral-RP constant. For every compact interval
[β̃0 , 4] with β̃0 > 1, as N → ∞ with β = β̃αN , the spectral multipliers converge uniformly in
(m, β̃) ∈ Z≥0 × [β̃0 , 4] to the strictly decreasing master profile (w := 2m/(αN ) + 1 ≥ 1)
Eβ̃ (w) =

2
2
+ q
,
β̃ β̃
w2 + β̃(β̃ − 2) + (β̃ − 1)

2β̃ − 1
.
β̃(β̃ − 1)

(18)

1
+ O(d−2 ),
2d

(19)

sup Eβ̃ (w) = Eβ̃ (1) =

w≥1

Consequently, for every fixed d ≥ 3 and every F ∈ {R, C, H},
lim sup
N →∞

βcLRO (FP N −1 , Zd )
αN

≤ γSRP (d) :=

1+

q

1 − Id +

1 + Id2
q

1 + Id2

=1+

with γSRP (3) = 1.31297467 . . . (βcLRO ≲ 0.6565N for 3D RP N −1 ), γSRP (4) = 1.17838764 . . . ,
and γSRP (5) = 1.12882713 . . . .
Theorem 1.4 (Machine-Checked Zero-Float Exact-Q and Lean 4.36.0 Benchmark Bounds). All 24
rational upper bounds in Table 1—covering RP N −1 , CP N −1 , and HP N −1 across d ∈ {3, 4, 5} and
N ∈ {3, 4, 5, 10, 20, 40}—are rigorously certified over the entire infinite half-line [βcert , ∞) (matching
the strict all-β ′ > β definition of βcLRO ) with zero floating-point arithmetic by our AST-audited stdlibonly exact-Q verifier (sr c/ ve ri fy _z er o_ fl oa t. py ), paired with exact Dobrushin uniqueness
lower bounds βcLRO (FP N −1 , Zd ) ≥ log 2d+1
2d−1 (0.336472 in d = 3, 0.251314 in d = 4, 0.200670 in
d = 5). In particular:
∗
• 3D Lebwohl–Lasher (RP 2 ): 0.336472 < βcLRO (RP 2 , Z3 ) < 4041
2500 = 1.6164 (Tc > 0.9279 vs.
FSS
∗
FSS Tc < 0.7914 and MC Tc ≈ 1.1225), closing 49.9% of the 44-year Angelescu–Zagrebnov
βc gap (41.3% in Tc∗ );

• 3D RP 39 (N = 40): βcLRO (RP 39 , Z3 ) < 27749
1000 = 27.749 vs. FSS 212.294 (7.65× sharper);
• 3D CP 39 (N = 40): βcLRO (CP 39 , Z3 ) < 5193
100 = 51.930 vs. FSS 414.479 (7.98× sharper);
• 3D HP 19 (N = 20): βcLRO (HP 19 , Z3 ) < 23841
500 = 47.682 vs. FSS 207.239 (4.35× sharper).
All finite algebraic identities, the trace-ratio convex-combination ceiling, the Watson tail polynomial
positivity bound, the non-asymptotic 4αN margins, the high-d zero-mode dominance over Umon (1),
and all 24 cleared-integer Dobrushin–Spectral-RP–FSS chains linked to Watson Idlo are kernel-checked
in 12 standalone pure-Init Lean 4.36.0 theorems (in le an /P ro je ct iv eS pe ct ra lR PB ou nd s.
le an ).
5


2

Proof of Theorem 1.1: Spectral Reflection-Positivity Trace-Ratio
Inequality

To make the paper completely self-contained and independent of any unrefereed work, we first
give a complete proof of Lemma 2.1 (the Hilbert-space commutator-rotation infrared bound on
FP N −1 , introduced for O(N ) in [7]), explicitly resolving finite-rank signed edge weights, compactgroup maximizer attainment, and uniform M → ∞ residual convergence; we then establish the
positive-semidefinite exterior marginal theorem on ΛL .
Lemma 2.1 (Hilbert-Space Commutator-Rotation Infrared Bound on FP N −1 ). Let (Ω, ρ) =
2
Dα,N
(FP N −1 , ρ), K = Kβ with kernel eβ|⟨u,v⟩| , and {Qγ }γ=1
an orthonormal basis of VF,N . On
d
every even periodic torus ΛL = (Z/LZ) (L ≥ 4 even, d ≥ 3) and for every k ∈ Λ∗L \ {0},
Dα,N

λ(k)

X

b
G
ΛL ,γ (k) ≤ EΛL ,β CQ (u0 , ue1 ; β) ,


(20)

γ=1

b
where G
ΛL ,γ (k) :=

−ik·x E
ΛL ,β [Qγ (u0 )Qγ (ux )].
x∈ΛL e
Proof. Fix a single real component f = Qγ ∈ L∞ (FP N −1 , R) (∥f ∥∞ ≤ 1) and a truncation level
L
PM
2
N −1 , ρ; R) (finite real dimension D
M ≥ 2. Let VM := M
M :=
m=0 Hm ⊂ L (FP
m=0 dm ), with
M
orthogonal projection ΠM and real orthonormal basis {ej }D
.
Since
K
is
compact,
self-adjoint,
β
j=1
(α)
real-valued, and strictly positive on VM (cm (β) > 0 by (11)), the finite-rank real operator

P

−1/2

BM := ΠM Kβ

−1/2

[Mf , Kβ ]Kβ

ΠM : VM → VM

∗ = −B ) on the real Hilbert space V , generating a one-parameter
is bounded and skew-adjoint (BM
M
M
subgroup of orthogonal transformations RM (ϕ) := eϕBM ∈ SO(VM ). Let GM := {RM (ϕ) : ϕ ∈ R} ⊂
SO(VM ) be its closure in the compact Lie group SO(VM ); thus GM is a compact abelian subgroup
of SO(VM ).
Step 1: Global Gaussian domination via compact-group reflection maximization.
L
For any group-valued field g = (gx )x∈ΛL ∈ GΛ
M , define the continuous real-valued edge kernel and
partition function
1/2

1/2

fM (gx , gy ; ux , uy ) := gx ΠM K δu , gy ΠM K δu
K
x
y V
β
β

+
ZeM (g) :=

M

1/2
1/2
(I − ΠM )Kβ δux , (I − ΠM )Kβ δuy L2 ,

Z

Y

(FP N −1 )ΛL

fM (gx , gy ; ux , uy ) dρ⊗ΛL .
K

{x,y}∈E(ΛL )

fM (gx , gy ; ux , uy ) may take negative values for gx ̸= gy , and that K
fM (I, I; u, v) = Kβ (u, v)
Note that K
identically (so ZeM (I) = ZΛL (β) > 0). Fix any bond-bisecting reflection Θ : ΛL → ΛL partitioning
ΛL = Λ− ⊔ Λ+ with cut edges Ecut = {{e− , e+ } : e+ = Θ(e− )} and internal edge sets E± ⊂ Λ± × Λ± .
Q
fM (gx , gy ; ux , uy ) ∈ R (requiring no positivity of W± ). Expanding
Let W± (uΛ± ; g± ) := {x,y}∈E± K
fM (ge , ge ; ue , ue ) on each cut edge e ∈ Ecut in an orthonormal real eigenbasis {ϕν }ν≥1 of
K
−
−
+
+
⊥ (where g acts on V
⊥
L2 (FP N −1 , ρ; R) aligned with VM ⊕ VM
x
M and acts as I on VM ) yields an
absolutely convergent sum of real products

ZeM (g) =

X

F− (g− ; {νe }) F+ (g+ ; {νe }),

{νe }
1/2
⊗Λ± ∈ R (absolute convergence
e∈Ecut ⟨ge± Kβ δue± , ϕνe ⟩ dρ
P
1/2
follows from Mercer’s bound ν ⟨Kβ δu , ϕν ⟩2 = Kβ (u, u) = eβ and orthogonality of gx ∈ SO(VM )).
By Cauchy–Schwarz on ℓ2 (valid for arbitrary real signed F± ),

where F± (g± ; {νe }) :=

R

W± (uΛ± ; g± )



ZeM (g)

2

≤ 

Q


X

{νe }

F− (g− ; {νe })2 


X
{νe }

6

F+ (g+ ; {νe })2  = ZeM (g̃− ) ZeM (g̃+ ),

(21)


where g̃+ equals g+ on Λ+ and g+ ◦ Θ on Λ− (and symmetrically for g̃− ); indeed, on every cut
1/2
1/2
edge e = {e− , e+ }, g̃+ (e− ) = g̃+ (e+ ) = ge+ , so ⟨ge+ Kβ δue− , ge+ Kβ δue+ ⟩ = Kβ (ue− , ue+ ) by
orthogonality of ge+ , and on internal edges {x, y} ⊂ Λ− , relabeling ux 7→ uΘx matches W+ . In
particular, ZeM (g̃± ) ≥ 0 automatically.
L
e
e
Because GΛ
M is compact and ZM is continuous, M∗ := maxg∈GΛL |ZM (g)| is attained. Among
M

∗
L
e
all global maximizers {g ∈ GΛ
M : |ZM (g)| = M∗ }, choose g maximizing the finite integer N (g) :=
#{{x, y} ∈ E(ΛL ) : gx = gy } ∈ {0, 1, . . . , |E(ΛL )|}. Suppose for contradiction that N (g ∗ ) < |E(ΛL )|;
then there exists an edge e0 = {x0 , y0 } with gx∗0 ̸= gy∗0 . Reflecting across the bond-bisecting
∗ )Z
eM (g̃ ∗ ) ≤ M 2 , so both g̃ ∗ and g̃ ∗
hyperplane Θ cutting e0 , (21) forces M∗2 = |ZeM (g ∗ )|2 ≤ ZeM (g̃−
+
∗
−
+
∗
are also global maximizers. Writing N (g ) = N+ + N− + Ncut (with Ncut < |Ecut | since e0 ∈ Ecut
∗ ) = 2N + |E
has gx∗0 =
̸ gy∗0 ), every cut edge becomes constant under both reflections, so N (g̃±
±
cut |,
whence
∗
∗
N (g̃+
) + N (g̃−
) = 2(N+ + N− ) + 2|Ecut | = 2N (g ∗ ) + 2 |Ecut | − Ncut > 2N (g ∗ ).


∗ ), N (g̃ ∗ )) > N (g ∗ ), contradicting maximality of N (g ∗ ). Hence N (g ∗ ) = |E(Λ )|,
Thus max(N (g̃+
L
−
so gx∗ ≡ g0 is constant on the connected torus ΛL , and by SO(VM )-invariance ZeM (g ∗ ) = ZeM (I) =
ZΛL (β). Specializing to gx = RM (ax ) ∈ GM yields global Gaussian domination |ZM (a)| ≤ ZM (0) =
ZΛL (β) for all a ∈ RΛL , where ZM (a) := ZeM ((RM (ax ))x∈ΛL ).
Step 2: Second variation and uniform M → ∞ residual convergence. Since ZM (εa) ≤
d2
ZM (0) for all ε ∈ R and ZM (εa) is smooth in ε, we have dε
2 ε=0 ZM (εa) ≤ 0. Expanding
1/2

1/2

fM (RM (εax ), RM (εay ); u, v) = Kβ (u, v) + ε(ay − ax )⟨K δu , BM K δv ⟩
K
β
β
1/2

2

1/2

2
+ ε2 (ay − ax )2 ⟨Kβ δu , BM
Kβ δv ⟩ + O(ε3 )

gives exact operator identities on L2 (FP N −1 , ρ; R):
1/2

1/2

Kβ BM Kβ

1/2

= ΠM [Mf , Kβ ]ΠM ,

1/2

2
Kβ BM
Kβ

= ΠM [Mf , Kβ ]ΠM Kβ−1 ΠM [Mf , Kβ ]ΠM .

(1)

The first-order residual is exactly EM := [Mf , Kβ ] − ΠM [Mf , Kβ ]ΠM = (I − ΠM )[Mf , Kβ ] +
P
ΠM [Mf , Kβ ](I − ΠM ). Let Pm be the orthogonal projection onto Hm , so Kβ = ∞
m=0 cm Pm with
(α)
cm := cm (β) strictly decreasing (0 < cm+1 < cm by Theorem 1.2(a)) and ∥Pm δu ∥2L2 = Pm (u, u) =
dm Rm (1) = dm for all u ∈ FP N −1 . Because Mf maps Hn into Hn−1 ⊕ Hn ⊕ Hn+1 (by (25))
with ∥Pm Mf Pn ∥op ≤ ∥f ∥∞ ≤ 1 and Pm [Mf , Kβ ]Pm = 0 identically, every nonzero block satisfies
|m − n| = 1 and
⟨δu , Pm [Mf , Kβ ]Pn δv ⟩ = ⟨Pm δu , Pm Mf Pn (cn − cm )Pn δv ⟩ ≤

p

dm dn |cn − cm | 1|m−n|=1 .

Summing over all (m, n) with max(m, n) > M gives the explicit uniform sup-norm bound
(1)
∥EM ∥∞

≤ 2

∞ q
X

dm dm+1 (cm − cm+1 ) ≤ 2

m=M

∞
X

dm+1 cm .

m=M

Similarly, expanding the second-order operator difference
(2)

EM := [Mf , Kβ ]Kβ−1 [Mf , Kβ ] − ΠM [Mf , Kβ ]ΠM Kβ−1 ΠM [Mf , Kβ ]ΠM
as a sum over triples (m, k, n) ∈
/ {0, . . . , M }3 of Pm [Mf , Kβ ]Pk Kβ−1 Pk [Mf , Kβ ]Pn , every nonzero
triple satisfies |m − k| = |k − n| = 1 (hence m, n ∈ {k − 1, k + 1} and k ≥ M ) with operator
norm at
√
−1
2 /c = c
most |ck −cm | c−1
|c
−c
|
≤
c
r
.
Multiplying
by
∥P
δ
∥
∥P
δ
∥
=
d
d
2
2
n
m u L
n v L
m n ≤ dk+1
k
k−1 k
k−1 k
k
2
and summing over the four pairs (m, n) ∈ {k − 1, k + 1} yields the explicit uniform bound
(2)

∥EM ∥∞ ≤ 4

∞
X
k=M

7

dk+1 ck−1 rk−1 .


By (11) and (25),
(2m + b − 1)(b − α)m (b − 1)m m
β 1 F1 (m + α; 2m + b; β)
(b − 1) m! (b)2m


m
m
α(N −1)−1 β
α(N −1)−1 m! β
=O m
,
=Θ m
(2m)!
m!

dm c(α)
m (β) =

(1)

(2)

while dk+1 /dk−1 = O(1) and rk−1 = O(k/β). Thus the summands in both ∥EM ∥∞ and ∥EM ∥∞
(1)
are O(k α(N −1) β k−2 /(k − 1)!), proving super-exponential uniform convergence ∥EM ∥∞ → 0 and
(2)
∥EM ∥∞ → 0 on FP N −1 × FP N −1 as M → ∞. Because ΛL is finite and Kβ (u, v) ≥ 1 everywhere (so
every edge factor Kβ−1 (u, v) ≤ 1 is uniformly bounded), passing to M → ∞ inside the finite-volume
2

d
integral dε
2 ε=0 ZM (εa) ≤ 0 is justified directly by uniform convergence on the compact product
N
−1
Λ
L
(FP
) , yielding

(∆a)x (∆a)y EΛL ,β [f (ux )f (uy )]

X
x,y∈ΛL

(Kβ Mf Kβ−1 Mf Kβ )(ux , uy )

"

≤

(ax − ay ) EΛL ,β

X

2

Kβ (ux , uy )

{x,y}∈E(ΛL )

#

− f (ux )f (uy ) .

Testing against the real Fourier modes cos(k · x) and sin(k · x) (adding the two inequalities), using
translation invariance, and summing over γ = 1, . . . , Dα,N yields (20).
Proof of Theorem 1.1. Part (a): Positive semidefiniteness of ΨΛL \{e0 } . Fix the nearest-neighbor
edge e0 = (0, e1 ) on the even periodic torus ΛL = (Z/LZ)d , where we identify 0 ≡ (L, 0, . . . , 0) in
the first coordinate. Let Θ : ΛL → ΛL be the reflection across the pair of bond-bisecting hyperplanes
{x1 = 12 } and {x1 = L+1
2 }: explicitly, Θ(x1 , x⊥ ) := (L + 1 − x1 mod L, x⊥ ). Then ΛL partitions
disjointly into two mirror halves
Λ+ := {x ∈ ΛL : 1 ≤ x1 ≤ L/2},

Λ− := {x ∈ ΛL : L/2 + 1 ≤ x1 ≤ L} = Θ(Λ+ ),

with e1 = (1, 0, . . . , 0) ∈ Λ+ and 0 = (L, 0, . . . , 0) = Θ(e1 ) ∈ Λ− . The edge set E(ΛL ) partitions
into internal edges E+ ⊂ Λ+ × Λ+ , their mirror images E− = Θ(E+ ) ⊂ Λ− × Λ− , and cut edges
Ecut = {{y, Θ(y)} : y ∈ ∂Λ− } crossing the two reflection hyperplanes. Note that e0 = {0, e1 } ∈ Ecut ,
and every remaining cut edge e = {e− , e+ } ∈ Ecut \ {e0 } connects a boundary site e− ∈ Λ− to its
exact mirror image e+ = Θ(e− ) ∈ Λ+ .
Q
Q
Let W+ (uΛ+ ) := e∈E+ K(ue , ve ) ≥ 0 and W− (uΛ− ) := e∈E− K(ue , ve ) = W+ (ΘuΛ− ). By
Mercer’s theorem on the compact space Ω, the continuous symmetric strictly positive trace-class
P
kernel K admits the uniformly convergent spectral expansion K(u, v) = ν cν ϕν (u)ϕν (v) in an
orthonormal eigenbasisp
{ϕν } of L2 (Ω, ρ) with cν > 0, satisfying the pointwise Cauchy–Schwarz bound
P
K(u, u)K(v, v) ≤ ∥K∥∞ < ∞. Substituting this expansion on every edge
ν cν |ϕν (u)||ϕν (v)| ≤
e ∈ Ecut \ {e0 }, for any g ∈ L2 (Ω, ρ) we obtain by Fubini–Tonelli (justified by the uniform bound
|E |−1
∥K∥∞cut
and boundedness of W± ):
⟨g, ΨΛL \{e0 } g⟩ =

Z
ΩΛL

g(u0 ) g(ue1 ) W− (uΛ− ) W+ (uΛ+ )

e∈Ecut \{e0 }



=

X


Y


{νe }

K(ue− , ue+ ) dρ⊗ΛL

Y


Z

cνe  

ΩΛ−

e∈Ecut \{e0 }


Z
×

g(u0 ) W− (uΛ− )

Y

ϕνe (ue− ) dρ⊗Λ− 

e∈Ecut \{e0 }



ΩΛ+

g(ue1 ) W+ (uΛ+ )

8

Y
e∈Ecut \{e0 }

ϕνe (ue+ ) dρ⊗Λ+  .


Because W− (uΛ− ) = W+ (ΘuΛ− ) is real-valued, 0 = Θ(e1 ), and e− = Θ(e+ ) for every e ∈ Ecut \ {e0 },
relabeling variables by uΛ− 7→ ΘuΛ+ shows that the first parenthesized integral is the exact complex
conjugate of the second. Hence


⟨g, ΨΛL \{e0 } g⟩ =

X

Z

cνe 


{νe }

2


Y

e∈Ecut \{e0 }

ΩΛ+

g(ue1 ) W+ (uΛ+ )

⊗Λ+

ϕνe (ue+ ) dρ

Y

≥ 0.

e∈Ecut \{e0 }

(22)

Thus ΨΛL \{e0 } is positive semidefinite. Moreover, because K and ρ are G-invariant, ΨΛL \{e0 }
commutes with the left G-action on L2 (Ω, ρ). Since Ω = G/H is a multiplicity-free Gelfand pair, each
irreducible G-subspace Hm occurs with multiplicity 1, so by Schur’s lemma ΨΛL \{e0 } |Hm = ψm IHm
P
with ψm ≥ 0. Continuity of ΨΛL \{e0 } (u0 , ue1 ) ensures ΨΛL \{e0 } is trace-class, with ∞
m=0 dm ψm cm =
Tr(ΨΛL \{e0 } K) = ZΛL > 0.
Part (b): Trace-ratio convex combination. By definition of ΨΛL \{e0 } , integrating out all
spins except (u0 , ue1 ) yields
1
EΛL CQ (u0 , ue1 ) =
ZΛL


Z
Ω×Ω

ΨΛL \{e0 } (u0 , ue1 ) CQ (u0 , ue1 ) K(u0 , ue1 ) dρ(u0 ) dρ(ue1 )

Tr ΨΛL \{e0 } (CQ · K)

=
.
Tr ΨΛL \{e0 } K


Since ΨΛL \{e0 } , K, and CQ · K are simultaneously diagonal on ∞
with eigenvalues ψm ≥ 0,
m=0 Hm P
P
|
≤
cm > 0, and cm Λm respectively, and ∞
(sup
ψ
)
d
ψ
c
|Λ
m | < ∞, the
m m
m=0 m m m m
m dm cm |ΛP
trace evaluates to (10). Because the weights pm := dm ψm cm /ZΛL satisfy pm ≥ 0 and ∞
m=0 pm = 1,
P
we immediately obtain EΛL [CQ (u0 , ue1 )] = ∞
p
Λ
≤
sup
Λ
.
m
m
m
m≥0
m=0
∗
b
Part (c): Passage to long-range order. Summing G
ΛL ,γ (k) over k ∈ ΛL and applying the
infrared bound together with (10) gives
L

Z X
D
Ω γ=1

Qγ (u)2 dρ(u) =

D
D
X X
1 X
1
b
b
G
G
Λ ,γ (k)
ΛL ,γ (0) +
|ΛL | γ=1
|ΛL | k∈Λ∗ \{0} γ=1 L
L

D
X

1
b
≤
G
Λ ,γ (0) +
|ΛL | γ=1 L
As L → ∞, |Λ1L |

!

sup Λm

m≥0

1 X 1
.
|ΛL | k̸=0 λ(k)

Id
1
2 R P
2
γ Qγ (u) dρ(u), the therk̸=0 λ(k) → 2 . Hence whenever supm≥0 Λm < Id Ω
P
b
modynamic condensate m2Q = lim supL→∞ |Λ1L | γ G
ΛL ,γ (0) is strictly positive. By standard compactness and ergodic/extremal decomposition of translation-invariant Gibbs states [9, 10], m2Q > 0

P

implies spontaneous symmetry breaking (long-range orientational order).

3

Proof of Theorem 1.2: Exact Kummer–Turán Spectral Structure
on FP N −1

3.1

Jacobi Zonal Harmonics and Exact Kummer Eigenvalues

On the rank-one projective symmetric space FP N −1 (α = 12 dimR F ∈ { 12 , 1, 2}, b := αN ), the
pushforward of Haar measure ρ under t(u, v) = |⟨u, v⟩|2 ∈ [0, 1] is the Beta distribution
wα,N (t) dt :=

Γ(b)
tα−1 (1 − t)b−α−1 dt
Γ(α) Γ(b − α)

(t ∈ (0, 1)).

(23)

The normalized zonal spherical functions Rm (t) (Rm (1) = 1, m ≥ 0) are the shifted Jacobi
polynomials
(b−α−1, α−1)

Rm (t) =

Pm

(2t − 1)

(b−α−1, α−1)
Pm
(1)

,

dm = dim Hm =
9

(2m + b − 1) (b − α)m (b − 1)m
,
(b − 1) m! (α)m

(24)


satisfying

R1

0 Rm (t)Rn (t)wα,N (t) dt = δmn /dm and the three-term multiplication law

t Rm (t) = Am Rm−1 (t) + Bm Rm (t) + Gm Rm+1 (t)

(m ≥ 0),

(25)

with A0 = 0, B0 = N1 , G0 = 1 − N1 , and for all m ≥ 1:
m+α−1
,
b + 2m − 2

b+m−1
qm ,
b + 2m − 1
(26)
and Bm = 1 − Am − Gm (verified symbolically in Lean Theorem 1, jacobi_partition_of_unity).
Moreover, self-adjointness of Mt on L2 ([0, 1], wα,N ) gives the exact detailed-balance identity
pm :=

qm :=

b−α+m
,
b + 2m

Am =

dm Gm = dm+1 Am+1

m
pm ,
b + 2m − 1

Gm =

(∀ m ≥ 0).

(27)

Proof of Theorem 1.2(a). Exact eigenvalues (11). By Rodrigues’ formula for Jacobi polynomials
on [0, 1],
i
(−1)m 1−α
dm h
Rm (t) =
t
(1 − t)1+α−b m tm+α−1 (1 − t)m+b−α−1 .
(b − α)m
dt
(α)

Integrating cm (β) = 01 eβt Rm (t)wα,N (t) dt by parts m times (all boundary terms vanish because
tm+α−1 (1 − t)m+b−α−1 vanishes at t = 0, 1 to order ≥ m − 12 > m − 1, so all derivatives of order
≤ m − 1 vanish at t = 0, 1) yields the exact Euler integral representation
R

c(α)
m (β) =
Expanding eβs =

Γ(b)
βm
Γ(α)Γ(b − α) (b − α)m

Z 1
0

eβs sm+α−1 (1 − s)m+b−α−1 ds.

(28)

R 1 m+k+α−1
βk k
(1 − s)m+b−α−1 ds =
k=0 k! s and evaluating each Beta integral 0 s

P∞

Γ(m+k+α)Γ(m+b−α)
gives immediately
Γ(2m+k+b)

∞
X
(α)n
(α)m
F
(m
+
α;
2m
+
b;
β)
=
β n > 0.
1 1
(b)
k!
(b)
(b)
(n
−
m)!
2m
m+n
2m+k
n=m
k=0
(29)
(α)n
Exact positive three-term identity (12). Fix m ≥ 1 and write T (m, n) := (b)m+n (n−m)! for

c(α)
m (β) =

∞
X
(α)m+k

β m+k = β m

(α)

the coefficient of β n in cm (β) (with T (m, n) = 0 for n < m). For every integer n ≥ m − 1 we check
the coefficient of β n in the identity
(α)

(α)

pm cm−1 (β) − qm cm+1 (β) + (qm − pm ) c(α)
m (β) =

b + 2m − 1 (α)
cm (β).
β

(30)

First note the elementary algebraic identity (kernel-checked in Lean Theorem 2, kummer_positive_
recurrence_collapse):
qm − p m =

(b − α + m)(b + 2m − 2) − (m + α − 1)(b + 2m)
(b − 2α)(b + 2m − 1)
=
.
(b + 2m)(b + 2m − 2)
(b + 2m)(b + 2m − 2)

(31)

For n = m − 1, only the first term on the left of (30) and the right-hand side (which is (b +
m+α−1
2m − 1)T (m, m)) are nonzero; their ratio is pm T (m − 1, m − 1)/((b + 2m − 1)T (m, m)) = b+2m−2
·
(b)2m
n
(b)2m−2 (α+m−1)(b+2m−1) = 1. For every n ≥ m, dividing the β coefficient of (30) by T (m, n) reduces

it to the rational identity in n:
pm

n−m
α+n
b+m+n−1
− qm
+ (qm − pm ) = (b + 2m − 1)
.
n−m+1
b+m+n
(b + m + n)(n − m + 1)

10


m+α−1
Simplifying the left-hand side directly using pm = b+2m−2
and qm = b−α+m
b+2m :


pm

b + 2m − 2
n−m
b + 2m
b+m+n−1
= pm
− 1 + qm 1 −
+ qm
n−m+1
b+m+n
n−m+1
b+m+n
m+α−1 b−α+m
=
+
n−m+1 b+m+n
(m + α − 1)(b + m + n) + (b − α + m)(n − m + 1)
=
(n − m + 1)(b + m + n)
(b + 2m − 1)(α + n)
=
.
(n − m + 1)(b + m + n)


(α)

This verifies (30) identically for every n ≥ m − 1. Dividing (30) by cm (β) > 0 and rearranging
−1 − q r
−1
pm rm
m m+1 + (qm − pm ) = pm (rm − 1) + qm (1 − rm+1 ) yields (12). Finally, rm+1 > 0 follows
immediately from (28), and rm+1 < 1 holds unconditionally for every m ≥ 0 by the two-line
m −(m+α)
integration-by-parts identity rm+1 = (2m+b)µ
with µm = Epm [s] ∈ (0, 1) established in
m+b−α
Lemma 4.2(a) (Section 4, which uses only (28); see Remark 3.1).
Remark 3.1 (Direct Proof that 0 < rm < 1 for All m ≥ 1, α > 0, N ≥ 2, β > 0). In Lemma 4.2
d
(Section 4), integrating ds
[s(1 − s)pm (s)] on [0, 1] yields the exact identity (valid for every m ≥ 0):
rm+1 =

(2m + b) µm − (m + α)
,
m+b−α

µm := Epm [s] ∈ (0, 1).

Since µm < 1, we immediately obtain (2m + b)µm − (m + α) < (2m + b) − (m + α) = m + b − α,
hence rm+1 < 1 for every m ≥ 0. Combined with rm+1 > 0 from (28), this establishes 0 < rm < 1
unconditionally for all m ≥ 1, α > 0, N ≥ 2, and β > 0. Moreover, differentiating µm (β) = Epm,β [s]
d
with respect to β gives dβ
µm (β) = Varpm,β (s) > 0, whence
d
2m + b
rm+1 (β) =
Varpm,β (s) > 0
dβ
m+b−α

(∀ m ≥ 0, β > 0).

Thus every Kummer ratio rm (β) is strictly increasing in β > 0, Λ0 (β) is strictly decreasing in
β > 0, and for every m ≥ 1 and every interval [βL , βR ], Λm (β ′ ) ≤ Gm (rm+1 (βL )−1 − rm+1 (βL )) −
Am (rm (βR )−1 − rm (βR )) for all β ′ ∈ [βL , βR ].

3.2

Spectral Multipliers, Goldstone Limit, Tail Bound, and O(d−2 ) Breaking

Proof of Theorem 1.2(b)–(d). Part (b): Formula (13) and Goldstone limit (14). Because
PDα,N
1
γ=1 Qγ (u)Qγ (v) = t(u, v) − N and multiplication by Qγ maps Hm into Hm−1 ⊕ Hm ⊕ Hm+1
PD

α,N
(by (25)), the operator T := γ=1
MQγ Kβ−1 MQγ is well-defined on every Hm , commutes with G,
P
−1 P ∥Π M ϕ∥2 (for any unit vector
and acts diagonally on Hm with eigenvalue τm = m+1
n Qγ
γ
n=m−1 cn
L2
ϕ ∈ Hm ), which evaluates by (25) to

τm =

Am
Bm − 1/N
Gm
+
+
cm−1
cm
cm+1

(cm := c(α)
m (β)).

Meanwhile, (Mt − N1 )Kβ acts on Hm with eigenvalue Am cm−1 + (Bm − N1 )cm + Gm cm+1 . Subtracting
the two eigenvalues of CQ · Kβ = Kβ T Kβ − (t − N1 )Kβ , the diagonal (Bm − N1 )cm term cancels
identically, leaving
cm Λm (β) = Am

c2m
cm−1

!

− cm−1 + Gm

11

c2m
cm+1

!

− cm+1 .


Dividing by cm and recalling rm = cm /cm−1 yields (13). Substituting dm+1 Am+1 = dm Gm from (27)
P
into (CQ · Kβ )(t) = ∞
m=0 dm cm Λm (β)Rm (t) and shifting the index in the Am sum by m 7→ m + 1
produces the exact physical-space identity
CFP N −1 (t; β) e

βt

=

∞
X


dm Gm

m=0

1


rm+1

− rm+1

cm Rm (t) − cm+1 Rm+1 (t) .


To establish the high-mode Goldstone limit (14) and the monotone tail bound (15), rewrite

1
1
1
b+2m−1
− qm (1 − rm+1 )
r − r = ( r − 1) + (1 − r) in (13) for m ≥ 1 and substitute pm ( rm − 1) =
β
m
m
from (12). Using Am = b+2m−1 pm and the exact grouping Gm + b+2m−1 qm = qm (verified in Lean

Theorem 3, lambda_elimination_identity) gives Identity B:
Λm (β) = Gm

1


rm+1

− 1 + qm (1 − rm+1 ) − Am (1 − rm ) −

m
β

(∀ m ≥ 1).

(32)

For the limit m → ∞, rewrite (12) as pm /rm = b+2m−1
+ pm − qm + qm rm+1 and evaluate at m and
β
m + 1:
Gm b + 2m + 1
Λm (β) =
+ pm+1 − qm+1 + qm+1 rm+2
pm+1
β


Am b + 2m − 1
−
+ pm − qm + qm rm+1 + Am rm − Gm rm+1 .
pm
β


(33)

The coefficient of β −1 in (33) simplifies via the exact algebraic identity (kernel-checked in Lean
Theorem 4, tail_inv_beta_goldstone_decomposition):
(b + 1 − 2α) (b − α)(b − 1) + (2b − 2α − 1)m
Gm
(b + 2m + 1) − m = 2(b − α) +
.
pm+1
(α + m)(b + 2m − 1)


(34)

As m → ∞, the second term of (34) is O(1/m), while pm − qm = O(1/m) by (31) and rm =
N −1 )
O(β/m) → 0. Hence limm→∞ Λm (β) = 2(b−α)
= 2α(Nβ −1) = dimR (FP
, proving (14).
β
β
Part (c): Strictly decreasing tail bound (15). Assume N ≥ 3 and m ≥ 1, so b − 2α = α(N −

b−2α
2) > 0, b + 1 − 2α > 0, b − α > 0, and b ≥ 23 > 1. From (31), qk − pk = (b−2α)(b+2k−1)
(b+2k)(b+2k−2) ∈ 0, b+2k−2
m(m+α−1)
k+α−1
< 14
for every k ≥ 1. Moreover, pk = b+2k−2
< 12 (since 2α < b), qk < 1, and Am = (b+2m−2)(b+2m−1)
(since 4m(m + α − 1) < (2m + b − 2)(2m + b − 1) follows from b − 2α > 0 and b > 1). If
b−2α
D(m) := b+2m−1
− b+2m−2
> 0, then D(k) is strictly increasing for k ≥ m and (12) yields
β
b+2k−1
pk /rk >
− (qk − pk ) > D(k) > 0, whence
β

0 < rk <

pk
1
<
D(k)
2D(k)

(∀ k ≥ m).

Now upper-bound each term of (33):
m
(i) In (34), α+m
< 1 gives

Gm
(b − α)(b − 1)
2b − 2α − 1
(b + 2m + 1) − m < 2(b − α) + (b + 1 − 2α)
+
,
pm+1
(α + m)(b + 2m − 1)
b + 2m − 1


which is strictly decreasing in m.
m(b−2α)
m
m
(ii) Since pm+1 −qm+1 < 0, we drop pG
(pm+1 −qm+1 ) < 0, while − Apm
(pm −qm ) = (b+2m)(b+2m−2)
m+1
b−2α
is bounded above by 2(b+2m−2)
, which is strictly decreasing in m.
m
(iii) Dropping the negative terms − Apm
qm rm+1 − Gm rm+1 < 0 and applying qm+1 < 1, Am < 14 ,
1
1
1
m
m
m
and rk < 2D(k)
gives pG
qm+1 rm+2 + Am rm < 2pm+1GD(m+2)
+ 8D(m)
< 2pm+1GD(m+2)
+ 4D(m)
.
m+1

b−α+m b+m−1
m
Because pG
= (b−α+m)(b+m−1)
(α+m)(b+2m−1) = α+m · b+2m−1 is a product of two positive strictly decreasing
m+1
functions of m (as b−α > α and b−1 > 0 for N ≥ 3) and D(m), D(m+2) are strictly increasing,
this term is strictly decreasing in m.

12


Summing (i)–(iii) establishes (15) and its strict monotonicity in m.
Part (d): Exact O(d−2 ) FSS breaking. From (11), as β → 0,
r1 (β) =

2
1 + α+1
β
β
N −2
b+2 β + O(β )
=
1+
β + O(β 2 ) ,
α
2
N (b + 1) 1 + b β + O(β )
N (b + 1)
N (b + 2)


(α+1)N −(αN +2)
1
−2
where we used α+1
= NN(b+2)
(verified in Lean Theorem 5, high_d_o_d2_fss_
b+2 − N =
N (b+2)
breaking_identity). Inverting gives

1
Λ0 (β) = 1 −
N


1
(N − 1)(b + 1) (N − 2)(N − 1)(b + 1)
− r1 (β) =
−
+ O(β),
r1 (β)
β
N (b + 2)


−2
proving (16). Setting D0 := N (b + 1) and δ := NN(b+2)
, the Watson integral has the exact 1/d
)
expansion Id = d1 + 2d12 + O(d−3 ), so I2d = 2d − 1 + O(d−1 ). Solving Λ0 (βSRP ) = 2(1−1/N
gives
Id
D0
−1
βSRP − D0 δ = 2d − 1 + O(d ), whence

D0
1 − D0 δ
βSRP =
1+
+ O(d−2 ) ,
2d
2d
D2 δ
N (N − 2)(αN + 1)2
+ O(d−3 ).
βcFSS − βSRP = 02 + O(d−3 ) =
4d
4(αN + 2) d2


For N ≥ 3 this coefficient is strictly positive, whereas at N = 2 it vanishes identically. Finally, to
verify βcLRO (FP N −1 , Zd ) ≤ βSRP under the strict all-β ′ > β definition, observe that as β ′ → 0 the
leading β ′−1 coefficient of Umon (1; α, N, β ′ ) is
(b − α)(b − 1) 2b − 2α − 1
CU (1) := 2(b − α) + (b + 1 − 2α)
+
,
(α + 1)(b + 1)
b+1


which satisfies CU (1) < (N − 1)(b + 1) strictly for every N ≥ 3 and every α ∈ { 12 , 1, 2} (kernelchecked identically for all N = 3 + k, k ∈ Z≥0 , in Lean Theorem 12, high_d_tail_strictly_below_
zero_mode). Because every β ′ ∈ [βSRP , βcFSS ] satisfies β ′ = Θ(1/d) for fixed N ≥ 3, for sufficiently
large d we have D(1; β ′ ) > 0 and Umon (1; α, N, β ′ ) = CUβ(1)
+ O(1) < (N −1)(b+1)
+ O(1) = Λ0 (β ′ ) ≤
′
β′
Λ0 (βSRP ) (using strict decrease of Λ0 (β ′ ) from Remark 3.1) uniformly for all β ′ ∈ [βSRP , βcFSS ].
Together with classical FSS (8) covering all β ′ > βcFSS , this proves m2Q (β ′ ) > 0 for every β ′ > βSRP ,
establishing βcLRO (FP N −1 , Zd ) ≤ βSRP .

4

Proof of Theorem 1.3: Breaking Θ(αN 2 ) to Linear O(αN ) Scaling

4.1

Part (a): Explicit Four-Line Non-Asymptotic Bound βcLRO (FP N −1 , Zd ) ≤ 4αN

Lemma 4.1 (Two-Line Pochhammer Lower Bound on r1 (β)). For every α ∈ { 12 , 1, 2}, N ≥ 2,
b := αN , and β > 0,
cα b
r1 (β) > 1 −
,
β

(

cα :=

where

(α)

2
1

if α = 12 ,
if α ∈ {1, 2}.

(35)

Proof. Differentiating c0 (β) = 1 F1 (α; b; β) = 01 eβt wα,N (t) dt gives Eβ [t] := c′0 (β)/c0 (β) =
α 1 F1 (α+1;b+1;β)
, and by (25) at m = 0, Eβ [t] = N1 + (1 − N1 )r1 (β), so 1 − r1 (β) = NN−1 (1 − Eβ [t]). Apb
1 F1 (α;b;β)
plying the two elementary Kummer contiguous identities (b−α)1 F1 (α; b+1; β)+α1 F1 (α+1; b+1; β) =
b1 F1 (α; b; β) and β 1 F1 (α; b + 1; β) = b 1 F1 (α; b; β) − 1 F1 (α − 1; b; β) (both verified term-by-term on
power series) yields
1 − Eβ [t] =

R

b − α 1 F1 (α; b + 1; β)
b−α
1 F1 (α − 1; b; β)
=
1−
.
b
β
1 F1 (α; b; β)
1 F1 (α; b; β)


13


(36)


If α ∈ {1, 2}, then α − 1 ≥ 0, so every Taylor coefficient of 1 F1 (α − 1; b; β) is nonnegative and
b−α
N α(N −1)
= βb . If α = 12 , then
1 F1 (α − 1; b; β) ≥ 1 > 0; hence 1 − Eβ [t] < β , giving 1 − r1 (β) < N −1
β
k
for every k ≥ 1 the Pochhammer identity (− 12 )k = − (1/2)
2k−1 and 2k − 1 ≥ 1 (Lean Theorem 8) imply


−1 F1 − 12 ; b; β = −1 +

∞


X
(1/2)k β k
(1/2)k β k
1
<
< 1 F1 12 ; b; β .
2k − 1 (b)k k!
(b)k k!
k=1
k=1
∞
X

2(b−α)
Substituting − 11FF11(−1/2;b;β)
, hence 1 − r1 (β) < 2b
β
β.
(1/2;b;β) < 1 into (36) gives 1 − Eβ [t] <

Proof of Theorem 1.3(a). Since Id is strictly decreasing in d ≥ 3 (Id = 0∞ (e−t I0 (t))d dt with
0 < e−t I0 (t) < 1 for t > 0), it suffices to certify Id ≤ I3 ≤ I3hi := 5054621/107 (proved in Section 5).
Fix N ≥ 3, α ∈ { 12 , 1, 2}, b := αN ≥ 23 , and β := 4b. By Theorem 1.1(c), long-range order
)
m2Q (β ′ ) > 0 holds for every β ′ ≥ β as soon as we show Λm (β ′ ) < 2(1−1/N
for all m ≥ 0 (our bounds
I hi
R

3

below are strictly decreasing in β ′ , so verifying β ′ = β = 4b suffices for all β ′ ≥ 4b). We treat all
integers m ≥ 0 in three completely elementary cases:
Case 3 (m = 0). By Lemma 4.1, r1 (β) > 1 − c4α ≥ 12 . Since r 7→ r−1 − r is decreasing on (0, 1),


Λ0 (β) = 1 −

1
N


1
1
3
1−
− r1 (β) <
r1 (β)
2
N


<

2(1 − 1/N )
,
I3hi

because 32 I3hi < 2 (3 × 5054621 < 4 × 107 ; Lean Theorem 9).
−1 − 1) > 0,
Case 1 (1 ≤ m < b/5). Let u := m/b ∈ (0, 15 ). By (12) and pm (rm
1 − rm+1 <

b + 2m − 1
(1 + 2u)2
(b + 2m − 1)(b + 2m)
(1 + 2u)2

.
≤
=
<
β qm
4b (b − α + m)
4 1 − N1 + u
4 23 + u

2

Since u 7→ (1+2u)
is strictly increasing on [0, 51 ] (its derivative has numerator 4(1 + 2u)( 23 + u) −
2
+u
3

2

(7/5)
113
(1 + 2u)2 = (1 + 2u)( 53 + 2u) > 0), we obtain 1 − rm+1 < 4(13/15)
= 147
260 , hence rm+1 > 260 . Using
−1 − r ) > 0 in (13) gives
Gm < 1 and Am (rm
m

Λm (β) <

1
rm+1

− rm+1 <

260 113
54831
4
2(1 − 1/N )
−
=
< hi ≤
113 260
29380
3I3
I3hi

(∀ N ≥ 3),

verified in cleared integers (3 × 54831 × 5054621 < 4 × 29380 × 107 ; Lean Theorem 9).
Case 2 (m ≥ max(1, b/5)). Starting from Identity B (32), drop −Am (1 − rm ) < 0, bound
−1
qm (1 − rm+1 ) < qm , and apply pm+1 (rm+1
− 1) < b+2m+1
from (12) together with (34) (all holding
β
unconditionally with no denominator condition!):
Λm (β) <

(b − α)(b − 1)
2b − 2α − 1
1
2(b − α) + (b + 1 − 2α)
+
4b
(α + m)(b + 2m − 1)
b + 2m − 1


+ qm .

Now bound each of the four pieces for all N ≥ 3, α ∈ { 12 , 1, 2} (so b = αN ≥ 32 > 1 and 2α ≥ 1,
whence b + 1 − 2α ≤ b), and m ≥ b/5:
(i) 2(b−α)
< 12 ;
4b
b−1
b
(ii) since α + m > b/5, b − α < b, and b+2m−1
< b+2m
≤ 57 (as b > 1 and 2m > 0), we have
(b−α)(b−1)
b+1−2α
25
· (α+m)(b+2m−1)
< 14 · 5 · 75 = 28
;
4b

(iii) since 2α ≥ 1 implies 2b−2α−1 ≤ 2b−2 = 2(b−1) and b+2m−1− 75 (b−1) = 2m− 25 b+ 25 ≥ 25 > 0,
1 2(b−1)
5
we have b+1−2α
· 2b−2α−1
4b
b+2m−1 < 4 · 7 (b−1) = 14 ;
5

b+m
1
b
5
6
1
(iv) qm = b−α+m
b+2m < b+2m = 2 + 2(b+2m) ≤ 2 + 14 = 7 .

14


Summing (i)–(iv) yields, uniformly for all m ≥ max(1, b/5), N ≥ 3, and α ∈ { 12 , 1, 2},
Λm (4b) <

5
6
73
4
2(1 − 1/N )
1 25
+
+
+ =
< hi ≤
,
2 28 14 7
28
3I3
I3hi

verified in cleared integers (3 × 73 × 5054621 < 4 × 28 × 107 ; Lean Theorem 9). Combining Cases 1–3
)
for all β ′ ≥ 4αN , establishing βcLRO (FP N −1 , Zd ) ≤ 4αN .
proves supm≥0 Λm (β ′ ) < 2(1−1/N
Id

4.2

Part (b): Five-Line Brascamp–Lieb Sandwich and Exact Universal Constant
γSRP (d)

Lemma 4.2 (Exact Integration-by-Parts and Brascamp–Lieb Quadratic Sandwich). Fix α ∈ { 12 , 1, 2},
N ≥ 3, b := αN , β > 0, and m ≥ 0. Let pm (s) ∝ eβs sm+α−1 (1 − s)m+b−α−1 be the probability
density on (0, 1) appearing in (28), with mean µm := Epm [s] ∈ (0, 1) and variance vm := Varpm (s).
Then:
β
m −(m+α)
(a) rm+1 = m+b−α
Epm [s(1 − s)] = (2m+b)µ
, and µm satisfies the exact equation
m+b−α

β µ2m + (2m + b − β) µm − (m + α) = −β vm .

(37)

(b) For every m ≥ 1 (and also for m = 0 when α ∈ {1, 2}), pm is strictly log-concave on (0, 1) with
(− log pm )′′ (s) ≥ 2m + b − 2 > 0, so the 1D Brascamp–Lieb inequality [3] gives
0 ≤ vm ≤

1
.
2m + b − 2

(38)

d
[s(1−s)pm (s)]
Proof. For (a), the first formula for rm+1 follows immediately from (28). Integrating ds
over [0, 1] (boundary values vanish since m + α > 0 and m + b − α > 0) gives

0=

Z 1
0

βs(1 − s) + (m + α)(1 − s) − (m + b − α)s pm (s) ds = β Epm [s(1 − s)] − (2m + b)µm + (m + α).


m −(m+α)
Substituting Epm [s(1 − s)] = µm (1 − µm ) − vm yields both rm+1 = (2m+b)µ
and (37).
m+b−α
For (b), write Vm (s) := − log pm (s) = −βs − (m + α − 1) log s − (m + b − α − 1) log(1 − s) + const.
Whenever m ≥ 1 (or m = 0 and α ≥ 1), both m + α − 1 ≥ 0 and m + b − α − 1 > 0 (for N ≥ 3,
b − α − 1 ≥ 0, and strictly > 0 when m ≥ 1). Since s−2 > 1 and (1 − s)−2 > 1 on (0, 1),

Vm′′ (s) =

m+α−1 m+b−α−1
+
≥ (m + α − 1) + (m + b − α − 1) = 2m + b − 2 > 0.
s2
(1 − s)2

1
By the Brascamp–Lieb variance inequality [3], Varpm (s) ≤ Epm [1/Vm′′ (s)] ≤ 2m+b−2
.

Proof of Theorem 1.3(b). Fix any compact interval [β̃0 , 4] with β̃0 > 1, and let β̃ ∈ [β̃0 , 4], β = β̃b,
with b = αN → ∞. All constants below depend only on β̃0 (uniformly across β̃ ∈ [β̃0 , 4] and
α ∈ { 12 , 1, 2}).
Step 1: Zero mode m = 0 (all three division algebras). By (36), 1 − r1 (β) = β̃1 1 −
1 F1 (α−1;b;β)
1 F1 (α;b;β)


. For α ∈ {1, 2}, Lemma 4.1 gives r1 (β) > 1 − β̃1 , whence µ0 = (1 − αb )r1 + αb > 1 − β̃1 ;

substituting into (37) at m = 0 gives 0 < µ0 β̃µ0 − (β̃ − 1) = αb − β̃v0 ≤ αb , which immediately
α
2
yields 0 < µ0 − (1 − β̃1 ) < (β̃ −1)b
≤ (β̃ −1)b
(avoiding any quadratic branch ambiguity) and hence


0

0

P
(1/2)k (β̃b)k
r1 (β) = 1 − β̃1 + Oβ̃0 (1/b). For α = 12 , write 1 F1 ( 12 ; b; β) = ∞
k=0 Tk with Tk = (b)k
k! > 0. Set
1/4
1
k1 := ⌈
− 1 > 0, k0 := ⌊c1 b⌋, and kmid := ⌊k0 /2⌋ (for b large enough that
−1/4 ⌉, c1 := β̃0
2(1−β̃0
)

kmid > k1 ). For every k1 ≤ k ≤ k0 and every β̃ ∈ [β̃0 , 4],
k + 12
Tk+1
β̃
=
·
≥
Tk
k + 1 1 + k/b


1−

1
2(k1 + 1)
15


β̃0
−1/4
3/4
1/2
≥ β̃0
· β̃0 = β̃0 > 1.
1 + c1


−(k0 −k)/2

Hence for k1 ≤ k ≤ kmid , Tk ≤ β̃0
β̃ k ≤ 4k (giving
Summing gives
Pkmid

Pk1 −1
k=0

k

k
k b
Tk0 , while for 0 ≤ k < k1 and b ≥ k1 , Tk = (1/2)
k! (b)k β̃ ≤

Tk ≤ 4k1 ) whereas Tk1 ≥
k

(1/2)k1 β̃0 k1
=: c∗ (β̃0 ) > 0 (since (b)k1 ≤ (2b)k1 ).
k1 ! ( 2 )

1
4k1
+
c∗ (β̃0 ) 1 − β̃0−1/2

mid
1 X
k=0 Tk
Tk ≤
≤
1
Tk0 k=0
1 F1 ( 2 ; b; β)

!

−(k0 −kmid )/2

β̃0

≤ C0 (β̃0 ) e−c2 (β̃0 )b .

(1/2)k
1
1 F1 (−1/2;b;β)
−c2 (β̃0 )b +
k
Using |(− 12 )k | = (1/2)
2k−1 ≤ 2kmid +1 for all k > kmid yields | 1 F1 (1/2;b;β) | ≤ C0 (β̃0 )e
2kmid +1 =

Oβ̃0 (1/b). Thus uniformly on β̃ ∈ [β̃0 , 4] for all α ∈ { 12 , 1, 2},
r1 (β̃αN ) = 1 −

1
1
+ Oβ̃0
,
b
β̃
 

Λ0 (β̃αN ) =

1
2β̃ − 1
+ Oβ̃0
.
b
β̃(β̃ − 1)
 

(39)

Step 2: Regime A (1 < w ≤ b1/2 , where u := m/b > 0 and w := 2u + 1). First handle the
finitely many low modes 1 ≤ m ≤ 4 by at most four iterations of the exact positive recurrence (12),
−1 −1): since p = O(1/b), q = 1+O(1/b), and r = 1− 1 +O (1/b)
−pm (rm
qm (1−rm+1 ) = b+2m−1
m
m
1
β̃0
β̃b
β̃
by (39), induction on m = 1, 2, 3, 4 immediately yields rm+1 = 1 − β̃1 + Oβ̃0 (1/b) = r∗ (w) + Oβ̃0 (1/b)
uniformly on [β̃0 , 4].
Now consider all modes m ≥ 5 with w ≤ b1/2 (and b ≥ max(64, min(1,(320
)). Dividing (37) by
β̃0 −1)2 )
b yields
α
β̃ µ2m + (w − β̃) µm − (u + δm ) = 0,
δm := − β̃ vm .
b
β̃
2
1
≤ bw
≤ 10
By Lemma 4.2(b), 0 ≤ vm ≤ 2m+b−2
, so |δm | ≤ α+2
b
b . Moreover, since m ≥ 5 > 4 ≥ β̃
β̃
m
≥ 5+α−
> 0 strictly! Hence the
and vm ≤ 1b , the constant term satisfies u + δm = m+α−βv
b
b
perturbed quadratic has one strictly positive root and one strictly negative root, forcing µm ∈ (0, 1)
uniquely onto the + branch:

(β̃ − w) +

q

∆ + 4β̃δm

(β̃ − w) +
µm =
,
µ (w) :=
2β̃
2β̃
2
2
2
∆ := (w − β̃) + 4β̃u = (w − 1) + (β̃ − 1) .

√

∗

∆

,

η2

Let η0 := min(1, β̃0 − 1) > 0. For every w ≥ 1 and β̃ ∈ [β̃0 , 4], ∆ ≥ 20 w2 (trivially for w2 ≤ 2 from
2
1
(β̃ − 1)2 ≥ η02 , and for w2 > 2 from w2 − 1 > w2 ), so |4β̃δm | ≤ 160
b ≤ 2 ∆. Rationalizing gives the
explicit bound
√
2|δm |
20 2
∗
|µm − µ (w)| = q
√ ≤ η bw.
0
∆ + 4β̃δ + ∆
m

m −u−α/b
Substituting into rm+1 = wµ1+u−α/b
and comparing with

r∗ (w) :=

w µ∗ (w) − u
1+u

=

√
1 − w2 /β̃ + w
∆
β̃
w+1

(40)

w
α
w
1
α
w
α
4
w
using 1+u
= 2u+1
u+1 ∈ [1, 2], 1 + u − b = 2 + 2 − b > 2 (so b(1+u−α/b) < bw and 1+u−α/b < 2 for all
2β̃
b ≥ 64), and r∗ (w) ≤ w+1
≤ w8 gives explicitly

C1 (β̃0 )
|rm+1 − r (w)| ≤
,
bw
∗

√
40 2
C1 (β̃0 ) :=
+ 40
η0

for all m ≥ 5 with w ≤ b1/2 (and similarly for 1 ≤ m ≤ 4 from the four-step recurrence above, raising
C1 if needed). Likewise, differentiating (40) directly gives |(r∗ )′ (w)| ≤ η016w2 on [1, ∞), so the shift
16


w 7→ w − 2/b yields |rm − r∗ (w)| ≤ C2b(wβ̃0 ) with C2 (β̃0 ) := C1 (β̃0 ) + 64
η0 . Furthermore, on w ≥ 1 and
√
β̃ ∈ [β̃0 , 4], ∆ ≤ w + 3 gives the smooth exact reciprocal bound
1
1
=
r∗ (w)
β̃

w+1+

√

w+1
∆+ √
∆ + (β̃ − 1)

!

≤ Cinv (β̃0 ) w,

Cinv (β̃0 ) :=

2
1
6+
,
β̃0
β̃0 − 1


ensures r∗ (w) ≥ (Cinv w)−1 , whence for b ≥ 2C2 Cinv we also have rm , rm+1 ≥ 12 r∗ (w) ≥ (2Cinv w)−1 ,
giving the explicit inversion bound
1
rm+1

−

1
1
1
4C2 (β̃0 )Cinv (β̃0 )2 w
2
+
−
≤
≤ 4C2 Cinv
b−1/2
r∗ (w)
rm r∗ (w)
b
2

2

1
1
uniformly on 1 < w ≤ b1/2 . Since Gm = (w+1)
+ O( bw
), Am = (w−1)
+ O( bw
), and Gm − Am =
4w2
4w2
−1
1
1
−1
+
O(
),
substituting
into
Λ
(β)
=
G
(r
−
r
)
−
A
(r
−
r
)
yields
uniformly
on (m, β̃)
m m+1
m+1
m m
m
m
w
bw
1/2
with 1 < w ≤ b :


1
1
−1/2
∗
.
(41)
b
Λm (β̃αN ) =
−
r
(w)
+
O
β̃0
w r∗ (w)

Subtracting r∗ (w) from r∗ (w)−1 gives the exact rationalized profile
√


1
1
2 (w2 − β̃) + ∆
∗
Eβ̃ (w) :=
− r (w) =
w r∗ (w)
w2 − 1
β̃
!
√
2
2
∆ − (β̃ − 1)
2
,
=
1+
= + √
2
w −1
β̃
β̃ β̃ ∆ + (β̃ − 1)
using ∆ − (β̃ − 1)2 = w2 − 1 in the final step.
Step 3: Regime B (w > b1/2 ) and passage to γSRP (d). For b ≥ 64 and every m with
w
w = 1 + 2m/b > b1/2 ≥ 8, every β̃ ∈ [β̃0 , 4] satisfies D(m) = w−1/b
− 1−2α/b
w−2/b ≥ 8 > 0, whence
β̃
1
1
b+m−1
m
0 < rk < 2D(k)
≤ w4 for all k ≥ m. Moreover, pG
= b−α+m
α+m b+2m−1 ≤ 2 (as w > 8), Am < 4 ,
m+1
Am
1
1
2
pm < 2 , and 0 < qk −pk < w−2/b ≤ w . Itemizing every remainder term in the exact identity (33)–(34)
7
explicitly (using w > 8 =⇒ α + m > 16
wb and b + 2m − 1 ≥ 511
512 wb):
2

b
b
(i) the non-leading β −1 fraction in (34) is bounded by β̃b
+ 5112bwb ≤ w7 ;
( 7 wb)( 511 wb)
16

512


512

m
m
(ii) the (p − q) terms satisfy | pG
(pm+1 − qm+1 )| + | Apm
(pm − qm )| ≤ (2 + 12 ) w2 = w5 ;
m+1
m
m
(iii) the rk terms satisfy | pG
qm rm+1 | + Am rm + Gm rm+1 ≤ (2 + 12 + 14 + 1) w4 = 15
qm+1 rm+2 | + | Apm
w.
m+1

2α
4
Summing (i)–(iii) gives |Λm (β̃b) − 2(b−α)
| ≤ 27
w ; separating the finite-N Goldstone shift β̃b ≤ b ≤
β̃b
√
√
1 −1/2
−1/2 . Meanwhile, on w > 8 and β̃ > 1,
yields |Λm (β̃b) − β̃2 | ≤ 4b + 27
∆ > w2 − 1 >
2b
w ≤ 28b
2
2
3
−1/2 . Hence |Λ (β̃αN ) − E (w)| ≤ 31b−1/2 uniformly for all w > b1/2
m
β̃
3 w, so |Eβ̃ (w) − β̃ | < w ≤ 3b

and β̃ ∈ [β̃0 , 4].
Combining (39), Step 2, and Step 3 proves supβ̃∈[β̃0 ,4] supm≥0 |Λm (β̃αN ) − Eβ̃ (1 + 2m/(αN ))| =
Oβ̃0 (N −1/2 ) → 0. Since ∆ = (w2 − 1) + (β̃ − 1)2 is strictly increasing on w ≥ 1, supw≥1 Eβ̃ (w) =
√
1+ 1+Id2
√ 2 (with β̃0 < 4),
Eβ̃ (1) = β̃(2β̃−1
is
strictly
decreasing
in
β̃
>
1.
For
any
β̃
>
γ
(d)
:=
0
SRP
β̃−1)
1−Id +

1+Id

we have Eβ̃ (1) ≤ Eβ̃0 (1) < I2d uniformly for all β̃ ∈ [β̃0 , 4]. Therefore, for all sufficiently large N ,
)
supm≥0 Λm (β ′ ) < 2(1−1/N
holds for every β ′ ∈ [β̃0 αN, 4αN ], while Theorem 1.3(a) covers every
Id
β ′ ≥ 4αN . By Theorem 1.1(c), m2Q (β ′ ) > 0 for all β ′ ≥ β̃0 αN , hence βcLRO (FP N −1 , Zd ) ≤ β̃0 αN .
Letting β̃0 ↓ γSRP (d) establishes (19).

17


3D ℝP 2 (LL, β = 1.6164)
9 (β =(off-scale!)
6.5854)
FSS for3D
ℝPℝ9:P8.20
3D ℂP 9 (β = 11.5727)
Umon(m) tail (ℝP 9)

3.5
3.0
2.5
2.0
1.5
1.0

0.0

2.5

5.0

7.5

10.0

12.5

15.0

Spherical-harmonic mode index m

0.325
0.300
0.275
0.250
0.225
0.200

Goldstone limit Λ∞ = dimℝ (P N − 1)/β

0.5

Brascamp–Lieb sandwich [rmlo, rmhi]
Exact rm + 1 = cm + 1/cm (ℂP 39)
Large-N limit r * (u)

0.350

Eigenvalue ratio rm + 1(β)

4.0

Spectral multiplier Λm(β)

(b) Brascamp–Lieb quadratic sandwich (ℂP 39, β̃ = 1.5)

(a) Monotone decay Λ0 → dimℝ (P N − 1)/β

17.5

0.175

20.0

0.0

0.2

0.4

0.6

Rescaled mode u = m/(αN)

0.8

1.0

Figure 1: Spectral multiplier decay and Brascamp–Lieb sandwich. (a) Exact spectral
multipliers Λm (β) for 3D RP 2 (Lebwohl–Lasher), RP 9 , and CP 9 at their certified couplings, decaying
monotonically from Λ0 (β) to the intrinsic-dimension Goldstone limit Λ∞ = dimR (FP N −1 )/β far
below the ambient FSS ceiling (e.g., 8.20 for 3D RP 9 ), bounded above for m ≥ Mcut by the strictly
lo , r hi ]
decreasing closed-form envelope Umon (m). (b) Exact Brascamp–Lieb quadratic sandwich [rm
m
39
(Lemma 4.2) enclosing the true Kummer ratio rm+1 = cm+1 /cm on CP (β̃ = 1.5) and concentrating
uniformly onto r∗ (1 + 2m/(αN )).

5

Machine-Checked Zero-Float Exact-Q and Lean 4.36.0 Verification

5.1

Zero-Float Exact-Q Certification Architecture (src/verify_zero_float.py)

Every numerical bound in Table 1 is independently verified by a self-auditing, standard-library-only
Python verifier (src/verify_zero_float.py) that parses its own abstract syntax tree (AST) to
forbid all floating-point literals, references to float, and non-stdlib imports. All intermediate
computations use exact rational interval arithmetic (fractions.Fraction) with outward rounding:
1. Exact-Q Watson integrals I3 , I4 , I5 : For d = 3, we evaluate Watson’s exact elliptic-integral
formula [16, 11]
 q
−2
√
√ 
√
I3 = 18 + 12 2 − 10 3 − 7 6 · AGM 1, 1 − k32
,

k3 := (2 −

√

√
√
3)( 3 − 2),

via exact-Q Newton square roots and AGM iterations, certifying
I3 ∈ [0.5054620197, 0.5054620198]
R
(width 10−10 ). For d ∈ {4, 5}, since g(t) := e−t I0 (t) = π1 0π e−t(1−cos θ) dθ is completely monotone,
g(t)d is strictly
decreasing and strictly convex on [0, ∞), so the Hermite–Hadamard inequality
R 30
encloses 0 g(t)d dt between midpoint (lower) and trapezoidal (upper) sums on a 4-zone exact-Q
θ
grid (760 subintervals) with zero derivative estimates. On [30, ∞), substituting s = 1−cos
gives
2
p
R
1 1 −2ts
1
g(t) = π 0 e
/ s(1 − s) ds; splitting at s = 2 and using the Lean-certified inequality 1 + 2s +
2
3s
−1/2 ≤ 1 + s + 3s2 + s3 on [0, 1 ] (Lean Theorem 6, asymptotic_tail_polynomial_
8 ≤ (1 − s)
2
8
2
R1
−2ts
√e
positivity) together with the elementary e−t truncation bounds π1 1/2
ds ≤ 21 e−t ≤

s(1−s)
R ∞ −2ts −1/2
−8
−7
10
1
s
10
√
and π 1/2 e
s
(1 + 2 ) ds ≤ √2πt for t ≥ 30 yields an exact closed-form polynomial
2πt t2
tail enclosure, certifying I4 ∈ [0.3098630702, 0.3098740254] and I5 ∈ [0.2312576209, 0.2312696194].

2. Exact-Q Dobrushin uniqueness lower bounds: Changing a single neighbor ue1 7→ u′e1
changes the single-site Hamiltonian by β(|⟨u0 , ue1 ⟩|2 − |⟨u0 , u′e1 ⟩|2 ) ∈ [−β, β] (oscillation ≤ 2β).
By Dobrushin’s uniqueness theorem [5, 10] (using the standard total-variation bound ∥ν1 −
ν2 ∥TV ≤ tanh(osc(∆H)/4) for conditional Gibbs measures differing by ∆H), the single-site totalvariation interdependence coefficient satisfies αDob (β) ≤ tanh(2β/4) = tanh(β/2), so uniqueness
18


103

ℝP N − 1 (α = 12 ) (Spectral-RP)
ℂP N − 1 (α = 1) (Spectral-RP)
ℍP N − 1 (α = 2) (Spectral-RP)
Universal non-asymp. 2N (ℝP N − 1)

1.4

1976 FSS / 1982 AZ: Θ(αN 2)

102

101

Spectral-RP: O(αN) (8.0 × sharper at N = 40)

3 × 100 4 × 100

6 × 100

101

(b) Division-algebra-universal collapse to γSRP(d)
Normalized threshold βcert/(αN)

Certified critical upper bound βcLRO on ℤ 3

(a) Shattering Θ(αN 2) FSS to optimal linear O(αN)

2 × 101

Projective dimension parameter N

1.2
1.0
0.8

3D RPN − 1
4D RPN − 1
3D CPN − 1
4D CPN − 1

0.6
3 × 101 4 × 101

3 × 100 4 × 100

6 × 100

101

2 × 101

Projective dimension parameter N

3D HPN − 1

γSRP(3) = 1.3130
γSRP(4) = 1.1784

3 × 101 4 × 101

Figure 2: Breaking the 44-year Θ(αN 2 ) FSS / Angelescu–Zagrebnov barrier to linear
O(αN ) scaling. (a) Log-log comparison of classical FSS bounds (dashed, slope 2) against our certified
Spectral-RP upper bounds (solid, slope 1) on Z3 across all three division algebras RP N −1 , CP N −1 ,
and HP N −1 , reaching 7.65×–7.98× improvement by N = 40, alongside the explicit non-asymptotic
universal bound 4αN (Theorem 1.3(a)). (b) Division-algebra-universal collapse of βcert /(αN ) onto the
exact sharp large-N Spectral-RP constants γSRP (3) = 1.3130 and γSRP (4) = 1.1784 (Theorem 1.3(b)).
1
(absence of long-range order) holds whenever 2d tanh(β/2) < 1, i.e., β < 2 artanh( 2d
) =
P
2d+1
2d+1
1
2k+1
log( 2d−1 ). Evaluating the positive-term series log( 2d−1 ) = 2 k≥0 y
/(2k + 1) (y = 2d ) with
LRO
N
−1
3
LRO
N
−1
exact geometric tail certifies βc (FP
, Z ) ≥ 0.336472, βc (FP
, Z4 ) ≥ 0.251314, and
LRO
N
−1
5
βc (FP
, Z ) ≥ 0.200670 for all α, N .

3. Exact-Q full half-line [βcert , ∞) certification of all 24 benchmarks: For each rational
target β ∈ Q>0 and cutoff Mcut ≥ 1 in certificates/projective_certs.json, we enclose
1 F1 (m + α; 2m + αN ; β) for 0 ≤ m ≤ Mcut via its strictly positive Taylor series plus exact
geometric tail bound (stopping only once the consecutive ratio q < 12 and the monotonicity
guard (1 − a)b ≤ (k + 1)(k + 2a) holds for a < 1), compute outward intervals for rm (β)
(directly from unscaled 1 F1 ≥ 1 ratios to avoid underflow) and Λm (β), and assert Λhi
m (β) <
2(1−1/N )
Starget :=
for 0 ≤ m < Mcut alongside Umon (Mcut ; α, N, β) < Starget . To certify
I hi
d

the entire half-line [βcert , ∞) under the strict all-β ′ > β definition of βcLRO , we invoke the
d
exact monotonicity dβ
rm (β) > 0 (Remark 3.1): on any interval [βL , βR ], Λ0 (β ′ ) ≤ Λ0 (βL ),
Λm (β ′ ) ≤ Gm (rm+1 (βL )−1 − rm+1 (βL )) − Am (rm (βR )−1 − rm (βR )) for 1 ≤ m < M , and for all
m ≥ M (whenever D(M ; βR ) > 0, since 1/β ′ and D(m; β ′ ) are both decreasing in β ′ ) we have
the explicit uniform interval tail envelope
iv
Umon
(M ; βL , βR ) :=

(b − α)(b − 1)
2b − 2α − 1
2(b − α) b + 1 − 2α
+
+
βL
βL
(α + M )(b + 2M − 1) b + 2M − 1
b − 2α
GM
1
+
+
+
.
2(b + 2M − 2) 2pM +1 D(M + 2; βR ) 4D(M ; βR )


Covering [βcert , βcap ] with βcap := min(βcFSS,hi + 10−3 , 4αN ) succeeds in a single exact-Q interval
for all 24/24 benchmarks, while classical FSS (when βcap = βcFSS,hi + 10−3 ) or Theorem 1.3(a)
(when βcap = 4αN ) covers (βcap , ∞). The entire half-line suite certifies all 24/24 benchmarks in
4.86 s on OVH Limburgo.

5.2

Standalone Pure-Init Lean 4.36.0 Verification

To enforce an honest, transparent verification boundary (AIRR level L1), our standalone zero-import
Lean 4.36.0 module lean/ProjectiveSpectralRPBounds.lean compiles cleanly under lean
19


Table 1: Zero-float exact-Q certified critical-point upper bounds across 24 benchmark
projective spin models FP N −1 (d ∈ {3, 4, 5}, F ∈ {R, C, H}, N ∈ {3, . . . , 40}). Every decimal
entry is outwardly rounded from results/zero_float_report.json and automatically regressionchecked by pytest (tests/test_verify.py): βcert and ratio βcert /βcFSS are rounded up; βcFSS and
)
Starget = 2(1−1/N
are rounded down; Λ0 and Umon (Mcut ) are rounded up. Exact Dobrushin lower
I hi
d

bounds are 0.336472 (d = 3), 0.251314 (d = 4), and 0.200670 (d = 5).
Model

d

RP (LL)
RP 3
RP 4
RP 9
RP 19
RP 39
CP 2
CP 3
CP 4
CP 9
CP 19
CP 39
HP 2
HP 4
HP 9
HP 19
RP 2
RP 9
RP 39
CP 2
CP 9
HP 2
RP 2
CP 2

3
4041/2500 1.6164
1.8954
3
11453/5000 2.2906
3.0327
3 29873/10000 2.9873
4.4227
3
32927/5000 6.5854 15.1638
3
689/50 13.7800 55.6008
3
27749/1000 27.7490 212.2940
3
3209/1250 2.5672
3.0327
3
3751/1000 3.7510
5.0546
3 49939/10000 4.9939
7.5819
3 115727/10000 11.5727 27.8004
3
3136/125 25.0880 106.1470
3
5193/100 51.9300 414.4788
3
447/100 4.4700
5.3073
3
8997/1000 8.9970 13.9002
3
21517/1000 21.5170 53.0735
3
23841/500 47.6820 207.2394
4
5249/5000 1.0498
1.1619
4
6207/1250 4.9656
9.2958
4
11923/500 23.8460 130.1424
4 16671/10000 1.6671
1.8591
4
21929/2500 8.7716 17.0424
4 28999/10000 2.8999
3.2535
5
2007/2500 0.8028
0.8672
5 12761/10000 1.2761
1.3875

2

βcert ∈ Q

βcert

βcFSS ≥ Ratio ≤ Mcut
0.8528
0.7553
0.6755
0.4343
0.2479
0.1308
0.8465
0.7421
0.6587
0.4163
0.2364
0.1253
0.8423
0.6473
0.4055
0.2301
0.9035
0.5342
0.1833
0.8967
0.5147
0.8913
0.9258
0.9197

1
1
2
3
6
12
2
3
3
6
12
24
4
7
12
24
1
2
7
2
3
3
1
1

Λ0 ≤ Umon (Mcut ) ≤ Starget ≥
2.637642
2.967254
3.165155
3.560955
3.758060
3.857353
2.637699
2.967389
3.165279
3.561016
3.758431
3.857557
2.637759
3.165371
3.560756
3.758632
4.302021
5.808712
6.291556
4.302434
5.808760
4.302714
5.764660
5.764707

2.206730
2.933871
2.480033
3.232012
3.504910
3.702518
2.455197
2.636718
3.037558
3.409101
3.644158
3.801465
2.623183
3.011508
3.530661
3.730710
3.021474
4.726728
5.829599
3.514859
5.802360
4.064026
3.794327
5.441377

2.637850
2.967582
3.165420
3.561098
3.758937
3.857856
2.637850
2.967582
3.165420
3.561098
3.758937
3.857856
2.637850
3.165420
3.561098
3.758937
4.302823
5.808812
6.292879
4.302823
5.808812
4.302823
5.765276
5.765276

-DwarningAsError=true with zero imports, zero sorry, zero native_decide, and standard core
axioms only (zero axioms on Theorems 9–11). It machine-checks 12 theorems:
1. Theorems 1–5 (exact algebraic identities of Theorem 1.2): jacobi_partition_o
f_unity, kummer_positive_recurrence_collapse, lambda_elimination_identity,
tail_inv_beta_goldstone_decomposition, and high_d_o_d2_fss_breaking_identity;
2. asymptotic_tail_polynomial_positivity: the exact degree-7 polynomial inequality (1 + 2s +
3s2
1
3 2
8 + s ) (1 − s) ≥ 1 on [0, 2 ] powering the exact-Q Watson I4 , I5 tail enclosures;
3. spectral_convex_combination_ceiling: the finite-sum convex-combination bound
P
S wi powering Theorem 1.1(b);

P

wi Λi ≤

4. pochhammer_half_comparison and non_asymptotic_linear_N_margins: the Pochhammer
I3hi
2
inequality and all three cleared-integer margins (Cases 1–3, including 73
28 2 < 3 ) proving
Theorem 1.3(a);
5. all_24_benchmarks_certified and lebwohl_lasher_and_large_N_gains: zero-axiom kernel
verification of all 24 Dobrushin–Spectral-RP–FSS chains linked directly to (d, α, N ) and Watson
Idlo , the 3D Lebwohl–Lasher temperature Tc∗ > 0.9279 and > 49.8% βc (> 41.2% Tc∗ ) gap
closures, and the > 7.65× / > 7.98× speedups at N = 40;
6. high_d_tail_strictly_below_zero_mode: exact cleared-integer proof that CU (1) < (N −
1)(b + 1) for every N ≥ 3 and α ∈ { 12 , 1, 2}, certifying Theorem 1.2(d).
20


(a) Certified 3D N = 3 projective bounds & Lebwohl–Lasher
4.4700 / 5.3074

3D ℂP 2

2.5672 / 3.0328

50% of 44-yr LL gap closed!
(Tc* > 0.9280 vs FSS 0.7914)
3D LL Monte Carlo (βc ≈ 1.3363)
/ 1.8955
1976 FSS1.6164
/ 1982 AZ
(= 1.00)
Certified Spectral-RP upper bound
Certified Dobrushin lower bound

3D ℝP 2 (LL)
0.0

0.2

0.4

0.6

0.8

1.0

Inverse critical coupling normalized by FSS (β/βcFSS)

1.2

Rescaled FSS improvement d 2(βcFSS − βcSRP)

3D ℍP 2

7

(b) Exact O(d −2) FSS breaking for N ≥ 3 (vs. O(d −3) at N = 2)

6
5
ℝP 2 (N = 3, α = 12 ): → 75/56
ℂP 2 (N = 3, α = 1): → 12/5
ℝP 3 (N = 4, α = 12 ): → 9/2
O(3) = ℂP 1 (N = 2): → 0 (Cycle #24)

4
3
2
1
0
2.5

5.0

7.5

10.0

12.5

Lattice dimension d

15.0

17.5

20.0

Figure 3: 3D Lebwohl–Lasher breakthrough and exact O(d−2 ) high-dimensional FSS
breaking. (a) Comparison of certified Dobrushin lower bounds, certified Spectral-RP upper bounds,
and classical FSS / Angelescu–Zagrebnov bounds on 3D RP 2 (Lebwohl–Lasher), CP 2 , and HP 2 ;
on 3D Lebwohl–Lasher our bound closes 49.9% of the 44-year βc gap (41.3% in Tc∗ ) to Monte
Carlo (βcMC ≈ 1.3363, Tc∗ ≈ 1.1225). (b) Rescaled improvement d2 (βcFSS − βcSRP ) for d = 3, . . . , 20
12
9
2
2
3
converging to the exact rational O(d−2 ) limits 75
56 (RP ), 5 (CP ), and 2 (RP ), contrasting with
O(3) = CP 1 (N = 2) where the O(d−2 ) coefficient vanishes identically.
The analytical steps (reflection positivity on ΛL , Kummer integral representations, Brascamp–Lieb
variance inequality, and infinite-dimensional operator convergence) are proved in full in Sections 2–4,
while the numerical Kummer 1 F1 , Watson Id , and full half-line [βcert , ∞) enclosures are certified
by src/verify_zero_float.py and cross-checked against both Table 1 and Lean Theorem 10 by
pytest (6 passed).

6

Physical-Space Structure, Limitations, and Open Problems

Figure 4 highlights two structural insights of the Spectral-RP method. First (panel a), the physicalspace kernel CFP N −1 (t; β) peaks sharply at orthogonal directors t = 0 (for 3D RP 2 at β = 1.6164,
C(0) = 3.582 exceeds Λ0 = 2.638 by 36%). Applying Theorem 1.1 in harmonic space avoids
evaluating CFP N −1 (0; β) altogether, yielding a bound strictly sharper than any pointwise envelope on
[0, 1] while requiring zero DLR moment closures. Second (panel b), numerically at β = β̃αN (β̃ > 1),
the physical-space kernel CFP N −1 (t; β̃αN ) exhibits a sharp division-algebra-independent large-N
collapse onto β̃2 + β̃12 t for t ≥ tc (β̃) := (1 − 1/β̃)2 (the square of the single-bond order parameter
2β̃
r∗ (1) = 1 − 1/β̃) and saturates at β̃−1
at t = 0. We present panel (b) purely as a numerical
observation motivating future steepest-descent analysis; none of our Theorems 1.1–1.4 depends on it.
Three natural open directions emerge from this work:

1. Tightening the large-d slope in Theorem 1.3(b): As N → ∞ at fixed d ≥ 3, Theorem 1.3(b)
1
yields γSRP (d) = 1 + 2d
+ O(d−2 ) (so βcLRO ≲ αN as d → ∞), whereas the exact mean-field
first-order threshold scales as Θ(αN/d) [12, 2]. Bridging the factor of d between αN and αN/d
in fixed low dimensions d = 3, 4 requires incorporating multi-bond correlations into the exterior
marginal Ψ (beyond the worst-case single-mode ceiling supm Λm ).
2. Higher-rank symmetric spaces and non-Abelian principal chiral models: Theorem 1.1 extends naturally to higher-rank Grassmannians Gr(k, N ) and (after checking realbasis/conjugation properties for complex representations) to compact Lie groups U (N ), SU (N )
with heat or Wilson kernels, where the eigenvalues cλ (β) are Toeplitz–Bessel determinants
indexed by Young diagrams λ and Λλ (β) involves higher-rank Pieri–Turán ratios.
21


3.5
(t; 2αN)

5

N−1

Dashed lines: Spectral-RP ceiling Λ0(β)
(strictly beats pointwise C(0; β)!)

4
3

ℝP 39 (α = 12 , N = 40)
ℂP 39 (α = 1, N = 40)
ℍP 19 (α = 2, N = 20)

4.0

Kernel CP

Commutator-rotation kernel CP

(b) Large-N division-algebra collapse at β̃ = 2

3D ℝP 2 (β = 1.6164)
3D ℝP 9 (β = 6.5854)
3D ℂP 9 (β = 11.5727)

6

N−1

(t; β)

(a) Physical-space C(t; β) vs. Spectral-RP ceiling Λ0

Exact t ≥ tc: 2β + β1 t
̃

tc = (1 − 1/β)̃ 2 = 0.25

̃

2

Exact t = 0: β2β1 = 4
̃

̃−

3.0
2.5
2.0
1.5

2

1.0
0.0

0.2

0.4

0.6

Projective overlap t = |⟨u, v⟩|2

0.8

1.0

0.0

0.2

0.4

0.6

Projective overlap t = |⟨u, v⟩|2

0.8

1.0

Figure 4: Why Spectral-RP beats pointwise physical-space bounds and large-N physicalspace phenomenology. (a) Exact physical-space commutator-rotation kernel CFP N −1 (t; β) vs.
overlap t = |⟨u, v⟩|2 for 3D RP 2 , RP 9 , and CP 9 compared against the Spectral-RP ceiling Λ0 (β)
(dashed): because Λ0 (β) suppresses the orthogonal-director peak at t = 0, Spectral-RP strictly
beats even the best linear physical-space envelope. (b) Numerical illustration of the division-algebraindependent large-N physical-space collapse of CFP N −1 (t; 2αN ) onto the exact aligned branch β̃2 + β̃12 t
2β̃
= 4 at t = 0.
above the critical overlap tc (β̃) = (1 − 1/β̃)2 = 0.25 and onto β̃−1

3. Sharpening low-temperature / high-temperature enclosures on 3D Lebwohl–Lasher:
While Table 1 closes 49.9% of the 44-year βc upper-bound gap (41.3% in Tc∗ ) on 3D RP 2
(βcLRO < 1.6164 vs. MC 1.3363), replacing the elementary Dobrushin lower bound (0.3365) with
a high-temperature cluster-expansion or self-avoiding-walk bound for tensor interactions remains
an attractive challenge.

Reproducibility and Data Availability
All source code, exact rational certificates, zero-float verification logs, Lean 4.36.0 proofs, figures,
and pytest regression tests are publicly archived under the MIT license at https://github.com
/lluiseriksson/projective-spectral-rp-ir-bounds (v1.0.0) and deposited canonically at
https://airr.science/papers/ARR-2026-7QXF52VMVG9TN8XC/. Reproducing the full certification
suite requires only standard Python 3 (python3src/verify_zero_float.py and pytest -q) and
Lean 4.36.0 (lean -DwarningAsError=true lean/ProjectiveSpectralRPBounds.lean).

References
[1] N. Angelescu and V. A. Zagrebnov, A lattice model of liquid crystals with matrix order parameter,
J. Phys. A: Math. Gen. 15 (1982), L639–L642.
[2] M. Biskup and L. Chayes, Rigorous analysis of discontinuous phase transitions via mean-field
bounds, Commun. Math. Phys. 238 (2003), 53–93.
[3] H. J. Brascamp and E. H. Lieb, On extensions of the Brunn–Minkowski and Prékopa–Leindler
theorems, including inequalities for log concave functions, and with an application to the diffusion
equation, J. Funct. Anal. 22 (1976), 366–389.
[4] S. Caracciolo and A. Pelissetto, Lattice perturbation theory for O(N )-symmetric σ-models with
general nearest-neighbour action. I. Conventional perturbation theory, Nucl. Phys. B 420 (1994),
141–183.
22


[5] R. L. Dobrushin, The description of a random field by means of conditional probabilities and
conditions of its regularity, Theory Probab. Appl. 13 (1968), 197–224.
[6] L. Eriksson, Universal simplex-rotation infrared bounds, non-asymptotic O(log q) Potts scaling,
and machine-checked critical-point enclosures for d-dimensional Potts and Ising models, AIRR
Record ARR-2026-0G9FW07FZS93HBET (2026).
[7] L. Eriksson, Hilbert-space commutator-rotation infrared bounds, exact Bessel Turán-defect decomposition, and certified breaking of the 1976 Fröhlich–Simon–Spencer barrier for d-dimensional
O(N ) spin models, AIRR Record ARR-2026-48GFRR3CV681G88B (2026).
[8] U. Fabbri and C. Zannoni, A Monte Carlo investigation of the Lebwohl–Lasher lattice model in
the vicinity of its orientational phase transition, Mol. Phys. 58 (1986), 763–788.
[9] J. Fröhlich, B. Simon, and T. Spencer, Infrared bounds, phase transitions and continuous
symmetry breaking, Commun. Math. Phys. 50 (1976), 79–95.
[10] H.-O. Georgii, Gibbs Measures and Phase Transitions, 2nd ed., De Gruyter, Berlin (2011).
[11] G. S. Joyce, On the simple cubic lattice Green function, Phil. Trans. R. Soc. Lond. A 273
(1973), 583–610; and J. Phys. A 5 (1972), L65–L68.
[12] H. Kunz and G. Zumbach, First-order phase transition in the two- and three-dimensional RP n−1
models, Phys. Rev. B 46 (1992), 662–673.
[13] P. A. Lebwohl and G. Lasher, Nematic-liquid-crystal order—A Monte Carlo calculation, Phys.
Rev. A 6 (1972), 426–429.
[14] N. V. Priezjev and R. A. Pelcovits, Cluster Monte Carlo simulations of the nematic-isotropic
transition, Phys. Rev. E 63 (2001), 062702.
[15] Z. Qiu, Upper and lower bounds for the critical point of the three-dimensional Ising model,
preprint (2026).
[16] G. N. Watson, Three triple integrals, Q. J. Math. 10 (1939), 266–276.

23
