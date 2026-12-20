# Exact Birman-Krein Vertex Spectral Zeta Function, Catalan-Algebraic Moments, and Universal All-Graph Kirchhoff Laurent Asymptotics for Metric Graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1EFAR77BXS8PK95F/](https://airr.science/papers/ARR-2026-1EFAR77BXS8PK95F/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1EFAR77BXS8PK95F/ARR-2026-1EFAR77BXS8PK95F-v2.pdf](https://airr.science/papers/ARR-2026-1EFAR77BXS8PK95F/ARR-2026-1EFAR77BXS8PK95F-v2.pdf)
- **AIRR Identifier:** `ARR-2026-1EFAR77BXS8PK95F` (`v2`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** math.SP
- **Keywords:** metric graphs, combinatorial Laplacian, spectral zeta function, Birman-Krein spectral shift, Catalan generating function, Kirchhoff index, Laurent asymptotics, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.25/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261efar77bxs8pk95f.v2](https://n2t.net/ark:/77985/a1arr20261efar77bxs8pk95f.v2)

## How to Cite

> Lluis Eriksson (2026). Exact Birman-Krein Vertex Spectral Zeta Function, Catalan-Algebraic Moments, and Universal All-Graph Kirchhoff Laurent Asymptotics for Metric Graphs. AIRR.SCIENCE, ARR-2026-1EFAR77BXS8PK95F (v2). https://airr.science/papers/ARR-2026-1EFAR77BXS8PK95F/

```bibtex
@article{arr_2026_1efar77bxs8pk95f,
  author  = {Lluis Eriksson},
  title   = {{Exact Birman-Krein Vertex Spectral Zeta Function, Catalan-Algebraic Moments, and Universal All-Graph Kirchhoff Laurent Asymptotics for Metric Graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1EFAR77BXS8PK95F (v2)},
  url     = {https://airr.science/papers/ARR-2026-1EFAR77BXS8PK95F/},
}
```

## Abstract

Upgrades ARR-2026-1EFAR77BXS8PK95F v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/MetricGraphVertexZetaV2.lean, 49/49 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_metric_graph_zeta_v2.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-1EFAR77BXS8PK95F v2 [math.SP] 2026-12-12 arr:version:7e640fdf-e104-4d66-b07b-335a764f30b4

Exact Birman–Krein Vertex Spectral Zeta Function,
Catalan-Algebraic Moments, and Universal All-Graph
Kirchhoff Laurent Asymptotics for Metric Graphs
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

12 December 2026 (Version 2)

Abstract
Motivated by the discrete-to-metric spectral zeta problem posed on page 8 of Jorgenson,
Karlsson, and Smajlović (arXiv:2611.37890v1), we establish three rigorous, machine-checked
results for the combinatorial spectral zeta function ζGk (s) of the k-subdivision Gk of a compact
connected metric P
graph Γ = (V0 , E0 , {ℓe }e∈E0 ) with positive integer edge lengths ℓe ∈ Z≥1 ,
total length L = e ℓe , vertex degrees {dv }, Euler characteristic χ = |V0 | − |E0 |, and first
Betti number β1 = 1 − χ.
First (Section 2), decomposing the combinatorial Laplacian ∆Sd∞ on the infinite d-star
(d)

Sd∞ into (d − 1) Dirichlet half-lines and a symmetric half-line Jacobi operator ∆sym , we rule
out embedded eigenvalues in [0, 4] for all d ≥ 1, prove existence of a unique discrete bound
state λ∗ (d) = d2 /(d − 1) > 4 for d ≥ 3, and compute the exact rank-2 Krein perturbation
(d)
determinant Dd (z) = det(I + (∆sym − H0 )(H0 − z)−1 ) = (1 − ζ)(1 + (d − 1)ζ) (z = 2 − ζ − ζ −1 ).
This yields a self-contained relative spectral-shift derivation of the local vertex trace functional
Td (φ) without half-integer operator copies, cleanly separating d = 2 (c2 (s) ≡ 0) from d ̸= 2,
where the vertex spectral zeta function cd (s) admits the globally meromorphic representation
cd (s) = 1d≥3


d2
d−1

−s


r
∞
d −s 2 − d 4−s X Γ(r + 12 − s) 4(d − 1)
√
− 4 +
4
2d
d2
π r=0 Γ(r + 1 − s)

(d ̸= 2),

convergent locally uniformly on C \ ( 12 + Z≥0 ). From this formula we derive all special values
and half-integer residues, give a rigorous dominated-convergence Poisson-integral proof of
−c′d (0) = log d− d2 log 2 (recovering the vertex logarithm term of JKS Theorem 2(5)), and prove
the universal all-positive-integer closed form cd (n) = 12 ((d − 1)/d2 )n − d/4n+1 (∀ d ≥ 1, n ≥ 1),
strictly negative for every d ̸= 2.
Second (Section 3), finite propagation
speed establishes the zero-remainder trace identity
 P
2m
ζGk (−m) = tr(∆m
whenever
Gk ) = kL m +
v∈V0 cdv (−m) for every integer-length multigraph
P
1 ≤ m < k mine ℓe ; under z = t(1 − t), the generating function Gd (z) = m≥0 cd (−m)z m
2

d(d−2)t (1−t)
collapses to 2−d
4 + (1−dt)(1−2t)2 for all d ≥ 1, yielding the monic positive-integer polynomial
Pm−k−2 j 2m−k−3−j 
factorization cd (−m) = d(d − 2)Qm (d) with [dk ]Qm (d) = j=0
2
∈ Z>0 and
m−1
universal sign trichotomy.
Third (Section 4), we prove the Universal All-Graph Kirchhoff Laurent Theorem
at s = 1: for every finite connected integer-length multigraph Γ and everyP
k ≥ 1, the
Pexact
electrical Green’s function decomposition, signed trapezoidal measure µGk = e τe,k + v (1 −
dv /2)δv , and Foster’s First Theorem yield the exact closed-form rational identity

ζGk (1) = ζΓ (1) k 2 + c1 (Γ) k + c0 (Γ) +

1

c−1 (Γ)
,
kL + χ


with explicit universal formulas for ζΓ (1), c1 (Γ), c0 (Γ), and c−1 (Γ) in terms of the branch-vertex
resistance matrix RΓ and edge lengths {ℓe }. As corollaries we prove: (i) for every finite metric
2
tree (χ = +1), W (Gk ) = LζΓ (1)k 3 + L2 k 2 + L3 k, ζΓ (1) ≤ L2 /6, c1 (Γ) = L2 − ζΓL(1) ≥ L3 > 0,
and c0 (Γ) ≤ 0 (equality iff Γ is a path); (ii) for every d-regular equilateral graph (d ≥ 3),
ℓ2
c1 (Γ) < 0 strictly; (iii) even at χ = 0, any tadpole has c1 = 2(ℓℓ11+ℓ
> 0; and (iv) χ ̸= 0 does
2)
not imply c1 (Γ) ̸= 0, refuted by the explicit χ = −1, L = 57 graph Γ(4,14;39) having c1 ≡ 0. We
also exhibit the exact O(1/k) discrete Kirchhoff boundary wavenumber shift on Pk+1 and Dd,k ,
explaining why naive dispersion expansions fail when dv ̸= 2. Non-integer Re(s) ≤ 0, general
s > 1, and non-commensurable edge lengths remain open. All 49 algebraic, combinatorial,
quadrature, and Laurent theorems are machine-checked in standalone Init-only Lean 4.36.0 (0
sorry, 0 Classical.choice, 0 native_decide) and an AST-audited zero-float Python suite
(63/63 pytest -W error).

Keywords: Metric graphs; combinatorial Laplacian; spectral zeta function; Krein perturbation
determinant; Catalan generating function; Kirchhoff index; Foster’s theorem; Laurent asymptotics;
Lean 4 formalization.

1

Introduction and Version 2 Revision Notice

Let Γ = (V0 , E0 , {ℓe }e∈E0 ) be a compact connected metric graph modeled on a finite connected
multigraph with |E0 | ≥ 1 (allowing parallel edges and self-loops, excluding the degenerate edgeless
P
singleton) and positive integer edge lengths ℓe ∈ Z≥1 , total length L = e∈E0 ℓe ≥ 1, vertex degrees
P
{dv }v∈V0 (each self-loop at v contributing 2 to dv , so v∈V0 dv = 2|E0 |), Euler characteristic
χ = |V0 |−|E0 |, and first Betti number (cycle rank) β1 = |E0 |−|V0 |+1 = 1−χ ≥ 0. For each integer
k ≥ 1, subdividing every edge e ∈ E0 into kℓe unit combinatorial edges produces a finite connected
P
multigraph Gk on Vk = |V0 | + e∈E0 (kℓe − 1) = kL + χ vertices (which is a simple graph whenever
kℓe ≥ 2 on parallel edges and kℓe ≥ 3 on self-loops; all Laplacian and resistance identities proved
P
below hold verbatim on multigraphs for every k ≥ 1). Let (∆Gk f )(x) = e=(x,y) (f (x) − f (y)) be
the unnormalized combinatorial Laplacian (where self-loops contribute f (x) − f (x) = 0), with
spectral zeta function
X
ζGk (s) :=
λ−s ,
λ∈σ(∆Gk )\{0}

and let ζΓ (s) denote the spectral zeta function of the continuous Kirchhoff–Neumann Laplacian
d2
− dx
2 on Γ [1, 5].
Extending the discrete-to-continuous torus program of Chinta, Jorgenson, and Karlsson [3],
Jorgenson, Karlsson, and Smajlović [6, Section 1.2, p. 8] recently evaluated ζΓ (s) at every integer
argument and posed the open problem of determining the discrete-to-metric asymptotic expansion
of ζGk (s) as k → ∞ and identifying the local vertex functions cd (s) in the heuristic ansatz
ζGk (s) ∼ kL ζZ (s) +

X

cdv (s) + k 2s ζΓ (s) + · · · ,

(1)

v∈V0

where ζZ (s) := π1

−s
2
−s dθ = 4√ Γ(1/2−s) is the spectral zeta function per vertex of Z.
0 (4 sin (θ/2))
π Γ(1−s)

Rπ

Exact Scope of What Is Proved vs. What Remains Open. Rather than claiming a
complete resolution of (1) across all s ∈ C, we state the exact scope established in this paper:
(1) Local vertex function cd (s) for all d ≥ 1 and s ∈ C (Section 2): Rigorous rank-2
Krein perturbation-determinant derivation of the relative trace functional Td (φ), exact global
meromorphic series for cd (s), all half-integer residues, dominated-convergence Poisson proof of
−c′d (0) = log d− d2 log 2, and the universal negative closed form cd (n) = 12 ((d−1)/d2 )n −d/4n+1
for all d ≥ 1, n ≥ 1.

2


(2) Exact negative-integer traces s = −m for all integer-length multigraphs (Section 3):
Zero-remainder finite-mesh trace identity for 1 ≤ m < k mine ℓe , Catalan rational collapse of
Gd (z), and monic positive-integer polynomial factorization cd (−m) = d(d − 2)Qm (d).
(3) Universal all-graph Kirchhoff Laurent expansion at s = 1 (Section 4): Exact all-k
rational formula and Laurent expansion ζGk (1) = ζΓ (1)k 2 + c1 (Γ)k + c0 (Γ) + c−1 (Γ)/(kL + χ)
for every finite connected integer-length multigraph Γ, together with unconditional signdefiniteness theorems for all metric trees (χ = +1) and all regular equilateral graphs (χ < 0),
exact non-vanishing on χ = 0 tadpoles, an explicit χ = −1 graph Γ(4,14;39) with c1 ≡ 0, and
an exact analysis of the O(1/k) discrete Kirchhoff boundary wavenumber shift when dv ̸= 2.
′ (0)
The remaining open regimes—non-integer Re(s) ≤ 0 (and the full asymptotic proof of ζG
k
beyond the vertex-degree logarithm), general Re(s) > 0 with s =
̸ 1 (in particular s ≥ 2), and
non-commensurable real edge lengths—are explicitly delineated in Section 6.

Remark 1.1 (Version 2 Revision and Erratum Notice). This Version 2 manuscript (arr:version:
7e640fdf-e104-4d66-b07b-335a764f30b4) supersedes Version 1 (arr:version:a1b48e67ae16-4392-b435-19c3b2ff7429), repairing every Version 1 referee finding and adding a generalgraph theorem:
(a) Separation of d = 2 in Theorem 2.3 and Theorem 3.1(ii): Version 1 stated its trace identity
for all d ≥ 1, where d = 2 created a 0 · ∞ integrand singularity leaving − 21 φ(4) ̸= 0. Version 2
separates d = 2 (S2∞ = Z, Ξ2 ≡ 0, c2 ≡ 0) and d = 1 cleanly, eliminating all formal zero
denominators before cancellation.
(b) Self-contained spectral theory: Lemma 2.1 now explicitly rules out embedded eigenvalues
in [0, 4]; Lemma 2.2 derives the rank-2 Krein determinant Dd (z) = (1 − ζ)(1 + (d − 1)ζ)
on ℓ2 (Z≥0 ) without half-integer operator copies or Levinson sketches; Theorem 2.3 writes
cd (s) via its locally uniformly convergent meromorphic series and justifies the boundary L1
Poisson integral via Dominated Convergence.
(c) General-graph Kirchhoff theorem, Faulhaber erratum, and dispersion repair: Version 1’s
P
page 10 misprinted 1≤x<y≤k−1 (y − x)2 as k 2 (k − 1)(k − 2)/12 instead of the true k(k −
1)2 (k − 2)/12 (now proved in Lemma 4.2 and Lean 4), stated a false general-graph dispersion
√
formula λj,k = 4 sin2 ( µj /(2k)) when dv ̸= 2 (replaced by Proposition 4.5), and treated only
four equilateral families at s = 1. Version 2 proves the exact all-graph Kirchhoff Laurent
expansion for every connected integer-length multigraph (Theorem 4.3), proves universal
sign theorems for all trees and regular equilateral graphs, and refutes Version 1’s informal
“χ =
̸ 0 =⇒ c1 ̸= 0” heuristic via the explicit χ = −1 counterexample Γ(4,14;39) (Theorem 4.4).
(d) Expanded machine verification and Trust Boundary: The standalone Init-only Lean 4.36.0
kernel grows from 20 to 49 audited theorems (0 sorry, 0 Classical.choice, 0 native_
decide), paired with an explicit Trust Boundary Table (Table 4) and 63/63 exact-Q pytest
-W error checks.

2

Infinite d-Star Scattering, Rank-2 Krein Determinant, and
Exact cd (s)

Let Sd∞ (d ≥ 1) be the infinite combinatorial d-star with central hub 0 of degree d joined to d
infinite rays {(r, n) : 1 ≤ r ≤ d, n ∈ Z≥1 }. The bounded self-adjoint combinatorial Laplacian
∆Sd∞ ≥ 0 preserves the orthogonal decomposition
ℓ2 (Sd∞ ) = ℓ2sym (Sd∞ ) ⊕ ℓ2anti (Sd∞ ),
where ℓ2anti consists of functions vanishing at 0 with dr=1 f (r, n) = 0 for every n ≥ 1 (unitarily
equivalent to (d − 1) copies of the Dirichlet half-line Laplacian H0 on ℓ2 (Z≥0 ), given by (H0 g)(0) =
P

3


2g(0) − g(1) and (H0 g)(n) = 2g(n) − g(n − 1) − g(n + 1) for n ≥ 1), and ℓ2sym consists of radial
√
states f (0) = g(0), f (r, n) = g(n)/ d (n ≥ 1), on which ∆Sd∞ acts as the half-line Jacobi operator
(d)

∆sym on ℓ2 (Z≥0 ):
(∆(d)
sym g)(0) = d g(0) −

√
d g(1),

(∆(d)
sym g)(1) = 2g(1) −

(∆(d)
sym g)(n) = 2g(n) − g(n − 1) − g(n + 1)

√

d g(0) − g(2),

(n ≥ 2).

(2)

Notice that for d = 2, S2∞ ∼
= Z identically, and splitting ℓ2 (Z) into even and odd functions about
(2)
site 0 gives the unitary equivalence ∆Z ∼
= ∆sym ⊕ H0 .
Lemma 2.1 (Complete Point Spectrum of ∆Sd∞ ). For every integer d ≥ 1, ∆Sd∞ has no eigenvalues
in (−∞, 4] (in particular, no embedded eigenvalues in [0, 4]). For d ∈ {1, 2}, σp (∆Sd∞ ) = ∅ and
σ(∆Sd∞ ) = [0, 4] is purely absolutely continuous. For every d ≥ 3, ∆Sd∞ has a unique discrete
eigenvalue, namely
d2
(d − 2)2
λ∗ (d) =
= 4+
> 4,
d−1
d−1
which is simple and realized by f∗ (0) = 1, f∗ (r, n) = (−1)n (d − 1)−n (n ≥ 1), of exact ℓ2 -norm
d−1
.
squared ∥f∗ ∥2ℓ2 = d−2
Proof. Since ⟨∆Sd∞ f, f ⟩ = x∼y |f (x) − f (y)|2 ≥ 0, there are no eigenvalues λ < 0. Suppose
∆Sd∞ f = λf with f ∈ ℓ2 (Sd∞ ) and λ ∈ [0, 4]. On each ray r ∈ {1, . . . , d} and every n ≥ 2, f obeys
the constant-coefficient recurrence f (r, n + 1) − (2 − λ)f (r, n) + f (r, n − 1) = 0.
P

• If λ = 4 sin2 (θ/2) ∈ (0, 4) (θ ∈ (0, π)), the general ray solution for n ≥ 1 is f (r, n) =
Ar einθ + Br e−inθ . Then
N
N
X
2
1 X
e2inθ
|f (r, n)|2 = |Ar |2 + |Br |2 +
Re Ar Br
N n=1
N
n=1

!

−→ |Ar |2 + |Br |2

(N → ∞)

since e2iθ ̸= 1. Because f ∈ ℓ2 implies f (r, n) → 0, its Cesàro mean vanishes, forcing
Ar = Br = 0.
• If λ = 0 (resp. λ = 4), the general ray solution for n ≥ 1 is f (r, n) = Ar + Br n (resp.
(−1)n (Ar + Br n)); square-summability again forces Ar = Br = 0.
In all cases f (r, 1) = f (r, 2) = 0, so the ray-1 eigenvalue equation 2f (r, 1)−f (0)−f (r, 2) = λf (r, 1)
forces f (0) = 0, hence f ≡ 0. Thus σp (∆Sd∞ ) ∩ (−∞, 4] = ∅.
P
For λ > 4, since H0 ≤ 4 (as ⟨H0 g, g⟩ = |g(0)|2 + n≥0 |g(n + 1) − g(n)|2 ≤ 4∥g∥2ℓ2 ), any
eigenfunction must lie in ℓ2sym with decaying ray tail g(n) = c(−ρ)n (n ≥ 1), ρ ∈ (0, 1), and
√
λ = 2 + ρ + ρ−1 . Normalizing g(0) = 1, the n = 1 equation in (2) fixes c = d (since
(2 − λ)(−ρ) − (−ρ)2 = 1), and the n = 0 hub equation d(1 + ρ) = 2 + ρ + ρ−1 rearranges to
((d − 1)ρ − 1)(ρ + 1) = 0. For d ∈ {1, 2} this has no root in (0, 1); for every d ≥ 3 it has the
unique root ρ = (d − 1)−1 ∈ (0, 1), yielding λ∗ (d) = d2 /(d − 1) = 4 + (d − 2)2 /(d − 1) > 4 and
P
d
−2n = 1 +
∥f∗ ∥2ℓ2 = 1 + d ∞
= d−1
n=1 (d − 1)
d−2 (Lean 4: bound_state_above_continuum,
(d−1)2 −1
bound_state_hub_and_ray_eigenvalue, bound_state_l2_norm_sq).
Lemma 2.2 (Exact Rank-2 Krein Perturbation Determinant and Spectral Shift Function).
(d)
On ℓ2 (Z≥0 ), the difference Vd := ∆sym − H0 is a self-adjoint rank-≤ 2 operator supported on
span{e0 , e1 } with matrix
√ !
d −√2 1 − d
Vd span{e0 ,e1 } =
.
1− d
0

4


For every z ∈ C \ [0, 4] parametrized by z = 2 − (ζ + ζ −1 ) with |ζ| < 1, the exact Krein perturbation
determinant is


Dd (z) := det I + Vd (H0 − z)−1


= (1 − ζ) 1 + (d − 1)ζ .


(3)

(d)

Consequently, for every φ ∈ C 2 ([0, ∞)), the trace-class difference φ(∆sym ) − φ(H0 ) obeys Krein’s
R
(d)
trace formula tr(φ(∆sym ) − φ(H0 )) = R φ′ (λ) ξdDir (λ) dλ, where ξdDir (λ) = π1 limε↓0 arg Dd (λ + iε)
(with branch arg Dd (λ) = 0 for λ > max(4, λ∗ (d))) is given explicitly by

ξdDir (λ) =



0,



1d≥3 ,




θ−π
1


+ arg 1 + (d − 1)eiθ ,

2π

π

λ < 0 or λ > max(4, λ∗ (d)),
4 < λ < λ∗ (d),
λ = 4 sin2 (θ/2) ∈ (0, 4), θ ∈ (0, π).

In particular, ξ2Dir (4 sin2 (θ/2)) = πθ − 12 on (0, 4), and the relative spectral shift Ξd (λ) := ξdDir (λ) −
d Dir
2 ξ2 (λ) satisfies Ξ2 (λ) ≡ 0 identically, while for every d ̸= 2:
d−2
,
4

d
Ξd (4− ) = 1d≥3 − ,
4

d
d(2
−
d)
2−d
.
− Ξd 4 sin2 (θ/2) =
2π
dθ
2π d2 − 4(d − 1) sin2 (θ/2)
Ξd (0+ ) =

(4)

Proof. For z = 2 − (ζ + ζ −1 ) with |ζ| < 1, direct verification shows that the Dirichlet half-line
|m−n|+1 −ζ m+n+3
resolvent G(z) := (H0 − z)−1 has matrix entries Gm,n (z) = ζ
; in particular, its
1−ζ 2
upper-left 2 × 2 block is
!

G2 (z) =

ζ
ζ2
,
2
ζ ζ + ζ3

det G2 (z) = ζ 2 .

√
√
Hence tr(Vd G2√
(z)) = (d − √
2)ζ + 2(1 − d)ζ 2 and det(Vd ) det(G2 (z)) = −(1 − d)2 ζ 2 . Using the
identity 2(1 − d) − (1 − d)2 = 1 − d (krein_matrix_trace_det_collapse), we obtain
Dd (z) = 1 + tr(Vd G2 (z)) + det(Vd ) det(G2 (z)) = 1 + (d − 2)ζ + (1 − d)ζ 2 = (1 − ζ) 1 + (d − 1)ζ


(krein_det_factorization_all_d_z). Since Vd is finite-rank (hence trace-class), Krein’s theo(d)
rem [2, 8] guarantees that φ(∆sym ) − φ(H0 ) is trace-class for every φ ∈ C 2 ([0, ∞)) with spectral
shift function ξdDir (λ) = π1 limε↓0 arg Dd (λ + iε).
For z = λ + iε (ε > 0 small), note that ζ = reiθ (0 < r < 1) gives Im(2 − ζ − ζ −1 ) =
(r−1 − r) sin θ > 0 precisely when θ ∈ (0, π) (approaching ζ = eiθ on (0, 4)), while for λ > 4 we
have ζ = −r + iδ with r ∈ (0, 1) and δ > 0. As λ decreases from +∞ to 4, r increases from 0 to
1; for d ≥ 3, 1 + (d − 1)ζ = (1 − (d − 1)r) + i(d − 1)δ crosses the origin in the upper half-plane
at r = (d − 1)−1 (λ = λ∗ (d)), jumping arg Dd from 0 to +π on (4, λ∗ (d)), whereas for d ∈ {1, 2}
no crossing occurs. On λ = 4 sin2 (θ/2) ∈ (0, 4), 1 − eiθ = 2 sin(θ/2) ei(θ−π)/2 has argument
θ−π
π
Dir
iθ
iθ/2 gives
2 ∈ (− 2 , 0), yielding the displayed formula for ξd (λ). At d = 2, 1 + e = 2 cos(θ/2) e
ξ2Dir = πθ − 12 , so Ξ2 ≡ 0.
(d−1)θ
1
iθ
+
iθ
For d ̸= 2, Ξd (4 sin2 (θ/2)) = d−2
4 − 2π + π arg(1 + (d − 1)e ). As θ → 0 , 1 + (d − 1)e →
1
−
iθ
−
d > 0 gives Ξd (0+ ) = d−2
4 . As θ → π , 1 + (d − 1)e equals 1 for d = 1 (argument 0, Ξ1 (4 ) = − 4 )
d
−
and approaches 2 − d < 0 from the upper half-plane for d ≥ 3 (argument +π, Ξd (4 ) = 1 − 4 ).
Finally, differentiating on θ ∈ (0, π) gives

d
(d − 1) cos θ + (d − 1)2
(d − 1) cos θ + (d − 1)2
arg 1 + (d − 1)eiθ =
=
,
dθ
1 + 2(d − 1) cos θ + (d − 1)2
d2 − 4(d − 1) sin2 (θ/2)

5


(a) Exact Krein Spectral Shift Ξd(λ) and Bound States

(b) All-Positive-Integer Closed Form cd(n)

0.1

c2(n) = 0 (∀ n ≥ 1)

cd(n) = 12 ((d − 1)/d 2)n − d/4n + 1

Relative spectral shift Ξd(λ)

1.0
0.8
0.6
0.4
0.2
d = 1 (leaf)

0.0

d = 2 (Ξ2 ≡ 0)
d = 3 (λ * = 9/2)

−0.2
band edge λ = 4

−0.4
0

1

2

3

4

5

0.0

−0.1

−0.2

−0.3
n=1

−0.4

d = 4 (λ * = 16/3)

n=2
n=3

d = 6 (λ * = 36/5)

6

7

1

2

Spectral parameter λ

3

4

5

6

7

8

Vertex degree d

Figure 1: Left: Exact relative Krein spectral shift function Ξd (λ) = ξdDir (λ) − d2 ξ2Dir (λ) (Lemma 2.2)
for d ∈ {1, 2, 3, 4, 6}, illustrating the band-edge jumps at λ = 0, 4, the trivial d = 2 line Ξ2 ≡ 0,
and the bound-state plateau Ξd ≡ 1 on (4, λ∗ (d)) for d ≥ 3. Right: Universal all-positive-integer
vertex zeta values cd (n) (Theorem 2.3(iv)), showing c2 (n) = 0 and strict negativity cd (n) < 0 for
every d ̸= 2 and n ≥ 1.
so

2−d
d
1 (d − 1) cos θ + (d − 1)2
d(2 − d)
,
− (πΞd ) = − 2
=
2
2
2
dθ
2 d − 4(d − 1) sin (θ/2)
2 d − 4(d − 1) sin2 (θ/2)

where cos θ cancels identically (Lean 4: krein_shift_cos_cancellation, krein_denominator_
trig_identity).
Now define the local vertex trace functional Td (φ) on C 2 ([0, ∞)) as the rigorous linear
combination of two rank-2 trace-class
differences on ℓ2 (Z≥0 ) plus the site-count normalization
R
π
(1 − d2 )µZ (φ), where µZ (φ) := π1 0 φ(4 sin2 (θ/2)) dθ:
Td (φ) := tr φ(∆(d)
sym ) − φ(H0 ) −


d
d
tr φ(∆(2)
µZ (φ).
sym ) − φ(H0 ) + 1 −
2
2


(5)

Notice that (5) requires no half-integer copies of ∆Z for odd d, vanishes identically at d = 2,
2m
and matches the finite-graph local vertex trace excess tr(∆m
Gk ) − kL m identically on every
polynomial φ(λ) = λm (proved directly in Theorem 3.1(i) below).
Theorem 2.3 (Exact Birman–Krein Vertex Spectral Zeta Function cd (s) and All-Integer Values).
For every φ ∈ C 2 ([0, ∞)):
(a) At d = 2, T2 (φ) = 0 identically, and hence c2 (s) ≡ 0 on C.
(b) For every integer d ≥ 1 with d ̸= 2,
d2
Td (φ) = 1d≥3 φ
d−1
d(2 − d)
+
2π

!

Z π
0

−

d−2
d
φ(0) − φ(4)
4
4

φ(4 sin2 (θ/2))
dθ.
d2 − 4(d − 1) sin2 (θ/2)

(6)

Consequently, for every d ̸= 2, the local vertex spectral zeta function cd (s) (defined for Re(s) < 12
by applying (6) to φ(λ) = λ−s with the zero-mode edge mass − d−2
4 δ0 omitted) admits the globally

6


meromorphic representation on C \ ( 12 + Z≥0 ):
cd (s) = 1d≥3

d2
d−1

!−s

−

d −s 2 − d
4 +
Fd (s),
4
2d

(7)

∞
Γ(r + 21 − s) r
4−s X
Fd (s) := √
x ,
π r=0 Γ(r + 1 − s) d
2

where xd := 4(d−1)
= 1 − (d−2)
∈ [0, 1), and Fd (s) = ζZ (s) 2 F1 (1, 12 − s; 1 − s; xd ) away from
d2
d2
1
Z≥1 ∪ ( 2 + Z≥0 ). Moreover, for every d ≥ 1:
(i) cd (0) = 2−d
4 and cd (−1) = 0;
(ii) (First-principles recovery of JKS Theorem 2(5)) −c′d (0) = log d − d2 log 2, so on every finite
P
P
multigraph v∈V0 (−c′dv (0)) = v∈V0 log dv − |E0 | log 2;
(iii) cd (s) is holomorphic on C \ ( 12 + Z≥0 ) with at most simple poles at s = m + 12 (m ∈ Z≥0 ) of
exact residue
m
d − 2 −(m+1/2) X
(−1)m−r
√
Ress=m+ 1 cd (s) =
4
xrd
1
2
2d π
r=0 (m − r)! Γ(r + 2 − m)

(d ̸= 2),

and in particular Ress=1/2 cd (s) = d−2
4πd for all d ≥ 1;
(iv) (Universal all-positive-integer closed form) cd (s) is holomorphic at every s = n ∈ Z≥1 , with
cd (n) =

1 d−1
2
d2


n

−

d
4n+1

(∀ d ≥ 1, ∀ n ∈ Z≥1 ).

(8)

In particular, cd (n) = 0 ⇐⇒ d = 2, and cd (n) < 0 strictly for all d ̸= 2 and all n ≥ 1.
Proof. Part (a) is immediate from (5) and Ξ2 ≡ 0. For (b) (d ̸= 2), by Lemma 2.2 we have
Td (φ) =

Z

φ′ (λ) Ξd (λ) dλ +

R

2−d
2π

Z π
0

φ(4 sin2 (θ/2)) dθ.

Splitting the first integral over (0, 4) and (4, λ∗ (d)) (when d ≥ 3) and integrating by parts on (0, 4)
using the boundary values and derivative in (4) yields
Td (φ) = 1d≥3 φ(λ∗ (d)) − φ(4) + φ(4) Ξd (4− ) − φ(0) Ξd (0+ )


Z π
2−d
d
2
2
+
φ(4 sin (θ/2))
− Ξd (4 sin (θ/2)) dθ,
2π
dθ
0


which simplifies identically to (6) since −1d≥3 + Ξd (4− ) = − d4 for both d = 1 and d ≥ 3. (At
d = 2, the integrand denominator 4 cos2 (θ/2) vanishes at θ = π while the prefactor vanishes; the
distributional jump in Ξd (4− ) reflects the jump of the symmetric reflection phase at θ = π from
Rd (π) = −1 (d ̸= 2) to R2 (π) = +1.)
2
For d =
̸ 2, xd = 4(d−1)
= 1 − (d−2)
∈ [0, 1) strictly (hypergeom_arg_perfect_square). For
d2
d2
P
r
2r
Re(s) < 21 , expanding (1 − xd sin2 (θ/2))−1 = ∞
r=0 xd sin (θ/2) (absolutely and uniformly conR
−s
vergent on [0, π]) and integrating termwise via π1 0π (4 sin2 (θ/2))−s sin2r (θ/2) dθ = 4√π Γ(r+1/2−s)
Γ(r+1−s)
−1/2 (1 + O(r −1 )) uniformly on compact subsets
yields (7). By Stirling’s asymptotic Γ(r+1/2−s)
Γ(r+1−s) = r
of C \ ( 12 + Z≥0 ) (interpreting 1/Γ(r + 1 − s) as an entire function of s), and geometric decay
0 ≤ xd < 1, the series defining Fd (s) converges locally uniformly on C \ ( 12 + Z≥0 ), establishing
the global meromorphic continuation directly without any spurious singularity at s ∈ Z≥1 .
We now verify (i)–(iv):

7


P∞

• (i) At s = 0 (d ̸= 2), Fd (0) =

r=0

−1/2
(−xd )r
r

d
= (1 − xd )−1/2 = |d−2|
, so cd (0) =

2−d
1d≥3 − d4 + 2|d−2|
= 2−d
4 for both d = 1 and d ≥ 3 (and c2 (0) = 0). At s = −1, directly from (5)
at φ(λ) = λ,

d
d
cd (−1) = Td (λ) = tr(Vd ) − tr(V2 ) + 1 −
2
2


· 2 = (d − 2) − 0 + (2 − d) = 0.

• (ii) Differentiating (6) at s = 0 for d ̸= 2 (justified by dominated convergence on Re(s) < 14
since | log(4 sin2 (θ/2))| ∈ L1 (0, π)) gives
−c′d (0)

d2
= 1d≥3 log
d−1

Id :=

1
π

Z π
0

!

−

d
d(2 − d)
log 2 +
Id ,
2
2

log(4 sin2 (θ/2))
dθ.
d2 − 4(d − 1) sin2 (θ/2)

At d = 1, I1 = π1 0π log(4 sin2 (θ/2)) dθ = 0, giving −c′1 (0) = − 12 log 2 = log 1 − 12 log 2. For
d ≥ 3, set r := (d − 1)−1 ∈ (0, 1). Using d2 − 4(d − 1) sin2 (θ/2) = (d − 1)2 |1 + reiθ |2 and
(d − 1)2 − 1 = d(d − 2) (poisson_kernel_numerator_identity), we identify the exact Poisson
d(d−2)
1−r2
1
2 =
kernel d2 −4(d−1)
= |1+re
iθ |2 . For every ρ ∈ [ 2 , 1), the function z 7→ log |1 − ρz|
sin2 (θ/2)
R

2 Re log(1 − ρz) is harmonic on a neighborhood of D, so the Poisson integral formula at z = −r
gives
Z
1 π 1 − r2
log |1 − ρeiθ |2 dθ = log |1 + ρr|2 .
2π −π |1 + reiθ |2
2

1−r
1+r
Since 2 sin2 (θ/2) ≤ (1 − ρ)2 + 4ρ sin2 (θ/2) = |1 − ρeiθ |2 ≤ 4 for all ρ ∈ [ 12 , 1] and |1+re
iθ |2 ≤ 1−r ,

the integrand is uniformly dominated by an L1 ([−π, π]) function. Letting ρ ↑ 1 by Dominated
d
Convergence yields d(d − 2)Id = log |1 + r|2 = 2 log d−1
, whence
−c′d (0)

d2
= log
d−1

!

d
d
log 2 − log
2
d−1


−

Summing over v ∈ V0 gives v log dv − 12 ( v dv ) log 2 =
vertex-degree logarithm in [6, Theorem 2(5)].
P

P


= log d −

d
log 2.
2

v log dv − |E0 | log 2, recovering the

P

• (iii) In (7), the r-th summand of Fd (s) has a pole at s = m + 12 (m ∈ Z≥0 ) if and only if
m−r+1

r ≤ m, where Γ(r + 12 − s) has a simple pole of residue (−1)
(m−r)!

(note the minus sign from

−s). Summing 0 ≤ r ≤ m and multiplying by 2−d
2d yields the stated residue formula; at m = 0,
d−2
Ress=1/2 cd (s) = 4πd (also holding at d = 2).
• (iv) Evaluating the entire-denominator series Fd (s) directly at s = n ∈ Z≥1 (d ̸= 2), the terms
0 ≤ r ≤ n − 1 vanish because 1/Γ(r + 1 − n) = 0. Shifting r = n + j (j ≥ 0) leaves
Fd (n) =

∞
4−n xnd X
Γ(j + 1/2) j
4−n xnd
d
d−1
√
xd = √
=
π j=0 Γ(j + 1)
|d − 2|
d2
1 − xd


n

.

1
2 n
2 n
n+1
Multiplying by 2−d
2d gives − 2 sgn(d − 2)((d − 1)/d ) ; adding 1d≥3 ((d − 1)/d ) − d/4
yields (8) for both d = 1 (where (d − 1)n = 0) and d ≥ 3, and (8) also vanishes identically
at d = 2. Clearing denominators gives 2 · 4n+1 d2n cd (n) = 2(4(d − 1))n − d(d2 )n , which is 0
iff d = 2 and strictly negative for d = 1 and all d ≥ 3 since 4(d − 1) < d2 and 2 < d (Lean 4:
cdn_sign_classification_all_d_n).

8


Table 1: Exact all-positive-integer vertex spectral zeta values cd (n) = 12 ((d − 1)/d2 )n − d/4n+1
(Theorem 2.3(iv)), strictly negative for every d ̸= 2 and n ≥ 1. Machine-verified in Lean 4 and
exact-Q Python across 1 ≤ d ≤ 10, 1 ≤ n ≤ 8.

3

d

cd (1)

cd (2)

cd (3)

cd (4)

1
2
3
4
5

−1/16
0
−11/144
−5/32
−93/400

−1/64
0
−115/5184
−23/512
−2613/40000

−1/256
0
−1163/186624
−101/8192
−69933/4000000

−1/1024
0
−11491/6718464
−431/131072
−1822053/400000000

Catalan-Algebraic Moments and Positive Integer Polynomials
Qm (d)

At negative integers s = −m (m ∈ Z≥1 ), ζGk (−m) = tr(∆m
Gk ) is a finite polynomial trace. Because
m
∆Gk is a nearest-neighbor operator, (∆Gk )xx depends only on the combinatorial ball of radius
R = ⌊m/2⌋ centered at x.
Theorem 3.1 (Zero-Error Finite-Mesh Moments, Catalan Collapse, and Positive Polynomials
Qm (d)). Let Γ = (V0 , E0 , {ℓe }) be any finite connected multigraph with ℓe ∈ Z≥1 and k-subdivision
Gk .
(i) (Zero-error finite-mesh trace identity) For every integer m ≥ 1 and every k ≥ 1 satisfying
k mine∈E0 ℓe > m,
X
2m
= kL
+
cdv (−m)
m
v∈V
!

ζGk (−m) =

tr(∆m
Gk )

0

holds identically with zero O(k −1 ) remainder.
(ii) (Catalan generating-function
collapse) Under the Catalan substitution z = t(1 − t), with
√
P
1− 1−4z
t(z) =
= n≥1 Cn−1 z n , for every integer d ≥ 1 the moment generating function
P2∞
Gd (z) := m=0 cd (−m) z m collapses identically to the rational function
2 − d d(d − 2) t2 (1 − t)
+
.
4
(1 − dt)(1 − 2t)2

Gd t(1 − t) =


(9)

(iii) (Exact monic positive-integer factorization and sign trichotomy) For every m ≥ 2 and every
d ≥ 1,
cd (−m) = d(d − 2) Qm (d),

Qm (d) =

m−2
X

am,k dk ,

k=0

where
am,k =

m−k−2
X
j=0

2

j

2m − k − 3 − j
m−1

!

∈ Z>0 .

(10)

Every Qm (d) is monic (am,m−2 = 1), has universal subleading coefficient am,m−3 = m + 2
(m ≥ 3), satisfies the leaf identity Qm (1) = −c1 (−m) = 4m−1 − 12 2m
m , and obeys the
universal sign trichotomy c1 (−m) < 0 = c2 (−m) < cd (−m) (d ≥ 3, m ≥ 2).
Proof. For (i), let R = ⌊m/2⌋. Since k mine ℓe > m ≥ 2R, the balls BR (v) around distinct vertices
v ∈ V0 are pairwise disjoint and each BR (v) is isometric to the R-ball around the hub in Sd∞v (even

9


if Γ has parallel edges or self-loops, as every loop
has length kℓe ≥ m + 1 > 2R). Every vertex
P
S
2m
m
m
x∈
/ v∈V0 BR (v) has (∆Gk )xx = (∆Z )00 = m . Using Vk − kL = χ = v∈V0 (1 − d2v ), we obtain
2m
tr(∆m
Gk ) − kL
m



!

=

X

X


v∈V0 dist(x,0)≤R

2m
(∆m
Sd∞ )xx −
v
m

!!

dv
+ 1−
2


!

2m 
.
m


(d)
⊕(d−1)
By the orthogonal decomposition ∆Sd∞ ∼
, we have (H0m )nn = 2m
= ∆sym ⊕ H0
m for all n ≥ R
(reaching the Dirichlet boundary −1 from site n and returning takes 2(n + 1) ≥ 2(R + 1) > m

(d)
steps) and ((∆sym )m )nn = 2m
m for all n > R (reaching the hub 0 from site n and returning takes
2n ≥ 2(R + 1) > m steps; at n = R for even m = 2R, the site R is included inside the R-ball).
Hence the inner sum equals
R
X

2m
m

!!

m
((∆(d)
sym ) )nn −

n=0

+ (d − 1)

R
X

(H0m )nn −

n=0

2m
m

!!

,

where the n = R term in the H0 sum vanishes identically. At d = 2, S2∞ = Z forces this sum to
vanish identically, so
R
X
n=0

2m
m
((∆(2)
sym ) )nn −
m

!!

+

R
X
n=0

2m
(H0m )nn −
m

!!

= 0.

(d) m
2m
m
m and reduces the bracket to tr((∆sym ) − H0 ) −

(2)
d
d 2m
m
m
m
m
2 tr((∆sym ) − H0 ) + (1 − 2 ) m = Td (λ ) = cd (−m) (since λ vanishes at λ = 0 for m ≥ 1).

Subtracting d2 times this identity eliminates

For (ii), we treat d = 2, d = 1, and d ≥ 3 separately so that no denominator ever vanishes:

• d = 2: c2 (−m) = 0 for all m ≥ 0, so G2 (z) ≡ 0, matching the right-hand side of (9) identically
(catalan_gf_d2_vanishes).
1 m
• d = 1: From (6) with d = 1, c1 (0) = 14 and c1 (−m) = 12 2m
for √
m ≥ 1. Summing
m − 44
1
1
1
m
against z (|z| < 4 ) gives G1 (z) = 2√1−4z − 4(1−4z) . Under z = t(1 − t) ( 1 − 4z = 1 − 2t),


G1 t(1 − t) =


1
1
t2
2 − 1 1(1 − 2)t2 (1 − t)
1
−
=
−
=
+
2(1 − 2t) 4(1 − 2t)2
4 (1 − 2t)2
4
(1 − t)(1 − 2t)2

(catalan_gf_d1_direct), matching (9) with no division by d − 1.
• d ≥ 3: Here d − 1 ≥ 2 and d − 2 ≥ 1 are strictly positive. Summing
(6) against z m for
R
π
dθ
1
|z| < d−1
< 14 and applying partial fractions in u = 4 sin2 (θ/2) with π1 0 1−zu
= √1−4z
and
d2
1
1 Rπ
dθ
π 0 d2 −(d−1)u = d(d−2) gives

1

Gd (z) =

d
d(2 − d)
z
d−1
 √
+
−
2
4(1 − 4z) 2 d z − (d − 1)
1 − 4z d(d − 2)


2

−


d
1 − d−1
z
√
(d − 1) 1 − 4z + d(d − 2)z
d
√
=
−
.
2
4(1 − 4z)
2 (d − 1) − d z 1 − 4z

Substituting z = t(1 − t) gives (d − 1) − d2 t(1 − t) = (dt − 1)(dt − (d − 1)) and (d − 1)(1 −
2t) + d(d − 2)t(1 − t) = (dt − (d − 1))(−(d − 2)t − 1) (catalan_denominator_factorization,
catalan_numerator_cancellation). Cancelling the common factor (dt − (d − 1)) yields
Gd t(1 − t) =


1 + (d − 2)t
d
2 − d d(d − 2)t2 (1 − t)
−
=
+
2
2(1 − dt)(1 − 2t) 4(1 − 2t)
4
(1 − dt)(1 − 2t)2

(catalan_gf_master_identity).
10


m−2

(b) Coefficient Profiles of Qm(d) = ∑ am, kd k

(a) Exact Growth of Monic Positive Polynomials Qm(d)
107

Qm(d) (log scale)

Normalized coefficient am, k/am, 0

d = 3: Qm(3) = c3(−m)/3

106

d = 4: Qm(4) = c4(−m)/8
d = 5: Qm(5) = c5(−m)/15

105
104
10

k=0

d = 1: Qm(1) = 4m − 1 − 12 C(2m, m)

3

102
101
100

1.0

m=4

0.8

m=6
m=8
m = 10

0.6

0.4

0.2

0.0
2

3

4

5

6

7

8

9

10

0.0

0.2

Moment order m (s = −m)

0.4

0.6

0.8

1.0

Normalized degree k/(m − 2)

Figure 2: Left: Exponential growth of the monic positive-integer polynomials Qm (d) =
cd (−m)/(d(d − 2)) (Theorem 3.1(iii)) for d ∈ {1, 3, 4, 5} across 2 ≤ m ≤ 10. Right: Normalized
coefficient profiles am,k /am,0 of Qm (d), demonstrating strict positivity, monicity (am,m−2 = 1),
and universal subleading slope am,m−3 = m + 2.
Table 2: Exact monic positive-integer polynomials
Qm (d) = cd (−m)/(d(d − 2)) for m = 2, . . . , 7,

1 2m
m−1
with leaf values Qm (1) = 4
− 2 m and degree-3/4 vertex moments.
m

Qm (d)

Qm (1)

c3 (−m)

c4 (−m)

2
3
4
5
6
7

1
d+5
d2 + 6d + 22
d3 + 7d2 + 29d + 93
d4 + 8d3 + 37d2 + 130d + 386
d5 + 9d4 + 46d3 + 176d2 + 562d + 1,586

1
6
29
130
562
2,380

3
24
147
810
4,218
21,210

8
72
496
3,080
18,128
103,376

For (iii), for every m ≥ 2, changing variables z = t(1 − t) (dz = (1 − 2t) dt) in Cauchy’s
coefficient integral cancels one factor of (1 − 2t):
1
cd (−m) =
2πi

I

d(d − 2)t2 (1 − t)
(1 − 2t) dt
1
= d(d − 2) [tm−2 ]
.
2
m+1
m+1
(1 − dt)(1 − 2t) t
(1 − t)
(1 − dt)(1 − 2t)(1 − t)m

Expanding (1 − dt)−1 (1 − 2t)−1 (1 − t)−m gives [dk ]Qm (d) = m−k−2
2j 2m−k−3−j
= am,k ∈ Z>0 .
j=0
m−1
Strict positivity, monicity am,m−2 = 1, subleading coefficient am,m−3 = m + 2, and the universal
sign trichotomy c1 (−m) < 0 = c2 (−m) < cd (−m) (d ≥ 3) are certified for all m ≥ 2 in
Lean 4 (coeffQm_pos, coeffQm_monic, coeffQm_subleading, evalQm_strict_pos, cm_sign_
trichotomy_all_d_m).
P

4


Universal All-Graph Kirchhoff Laurent Asymptotics at s = 1

We now establish the central new theorem of Version 2: the exact all-k rational formula and Laurent
expansion of ζGk (1) for every finite connected integer-length metric graph Γ = (V0 , E0 , {ℓe }).
By the Klein–Randić Kirchhoff index identity [7], for every finite connected multigraph G on
V vertices with pairwise effective resistances RG (p, q),
ζG (1) =

X 1
λi >0

λi

=

X
1
W (G)
RG (p, q) =:
.
2V p,q∈V (G)
V

11

(11)


Let LΓ be the conductance-weighted combinatorial Laplacian on V0 in which each non-loop edge
+
e = (ae , be ) ∈ E0 carries conductance 1/ℓe (i.e. resistance ℓe ), and let RΓ (u, v) = (L+
Γ )uu +(LΓ )vv −
+
2(LΓ )uv be the effective resistance between u, v ∈ V0 . Set re := RΓ (ae , be ) (with re = 0 on a
self-loop and re = ℓe on a bridge). By Foster’s First Theorem [4],
X re
e∈E0

ℓe

1/2

1/2

= tr(LΓ L+
Γ LΓ ) = |V0 | − 1,

X ℓe − re
e∈E0

ℓe

= |E0 | − |V0 | + 1 = β1 (Γ).

(12)

Lemma 4.1 (Exact Four-Term Metric-Graph Resistance Decomposition). Let RΓmet (p, q) denote
the continuous electrical effective resistance between points p, q ∈ Γ (wire of unit resistance per
unit length), so that for any grid vertices p, q ∈ V (Gk ) (with p at integer step x ∈ {0, . . . , kℓe }
along edge e, corresponding to metric coordinate t = x/k ∈ [0, ℓe ] and α = t/ℓe ∈ [0, 1]), series
resistance scaling gives RGk (p, q) = k RΓmet (p, q) identically. Define:
• Rbilin (p, q), the unique continuous function on Γ × Γ that is bilinear in (α, α′ ) on every edge
product e × e′ and coincides with RΓ (u, v) on V0 × V0 ;
• Φ(p) := (ℓe − re ) α(1 − α) for p at coordinate α ∈ [0, 1] on edge e (note Φ|V0 ≡ 0);
• Ke (p, q) := min(α, α′ ) − αα′ when p, q ∈ e and 0 otherwise (note Ke (p, q) = 0 whenever p ∈ V0
or q ∈ V0 ).
Then for all p, q ∈ Γ,
RΓmet (p, q) = Rbilin (p, q) + Φ(p) + Φ(q) − 2

X

ℓe Ke (p, q).

(13)

e∈E0

In particular, on a single edge e = (ae , be ) with 0 ≤ α ≤ α′ ≤ 1, RΓmet (p, q) = ℓe (α′ − α) − (ℓe −
re )(α′ − α)2 .
Proof. Fix a ground vertex v0 ∈ V0 and let g(p, q) be the grounded Green’s function of the
metric graph Γ (satisfying −∂t2 g(·, q) = δq on each open edge, continuity and Kirchhoff current
conservation at V0 , and g(v0 , q) = 0), so g|V0 ×V0 is the grounded inverse of LΓ and RΓmet (p, q) =
g(p, p) + g(q, q) − 2g(p, q). For fixed q ∈ Γ, p 7→ g(p, q) is harmonic (hence affine) on every open
edge not containing q, and equals its affine interpolation plus ℓe Ke (p, q) on the edge containing q
(checking boundary continuity, −∂t2 (ℓe Ke ) = δq , and Kirchhoff current balance at ae , be , where
the extra outgoing current (1 − α′ ) at ae and α′ at be cancels the interpolated boundary currents
P
−(1 − α′ )(LΓ g(·, ae ))(ae ) − α′ (LΓ g(·, be ))(ae )). Thus g(p, q) = gbilin (p, q) + e∈E0 ℓe Ke (p, q). On
the diagonal p = p(α) ∈ e = (a, b),
g(p, p) = (1 − α)2 g(a, a) + 2α(1 − α)g(a, b) + α2 g(b, b) + ℓe α(1 − α)
= (1 − α)g(a, a) + αg(b, b) + (ℓe − re )α(1 − α).
Forming g(p, p) + g(q, q) − 2g(p, q) and using (1 − α′ ) + α′ = 1 collapses the linear terms into
Rbilin (p, q), yielding (13). The single-edge specialization is algebraically certified in Lean 4 (same_
edge_resistance_decomposition).
Lemma 4.2 (Signed Trapezoidal Measure and Exact Discrete Quadrature). For every k ≥ 1, the
P
counting measure µGk := p∈V (Gk ) δp decomposes identically as
µGk =

X
e∈E0

τe,k +

X

wv := 1 −

wv δv ,

v∈V0

dv
= 2cdv (0),
2

(14)

1
e −1
where τe,k := 12 δae + kℓ
x=1 δpe (x/k) + 2 δbe is the trapezoidal quadrature measure on edge e (mass
me = kℓe ). For every integer m ≥ 1, the exact discrete quadrature and pairwise Faulhaber sums

P

12


are
m
1
−
,
(15)
6
6m
e
X
k(k − 1)2 (k − 2)
(y − x)2 =
. (16)
12
1≤x<y≤k−1

m
(1 − α) dτe,k = α dτe,k = ,
2
e
e
ZZ
m2 − 1
,
Ke (p, q) dτe,k (p) dτe,k (q) =
12
e×e
Z

Z

Z

α(1 − α) dτe,k =

Proof. Every interior vertex of edge e has weight 1 in τe,k and 0 elsewhere; each branch vertex
v ∈ V0 receives weight 12 from each of its dv incident half-edges (two per self-loop), so adding
P
P
wv = 1 − d2v restores weight 1 identically (with e me + v wv = kL + χ = Vk ). The exact
P
m(m−1) Pm−1 2
sums (15)–(16) follow from the elementary Faulhaber identities m−1
, x=0 x =
x=0 x =
2
P
m(m−1)(2m−1)
m2 (m−1)2
3
, and m−1
, and are proved by induction for all m, k ∈ Z≥1 in
x=0 x =
6
4

Lean 4 (trapezoidal_quadratic_exact, green_kernel_double_sum_exact, faulhaber_diff_
sq_corrected, correcting the misprinted factor k 2 (k − 1)(k − 2)/12 on page 10 of Version 1).
Theorem 4.3 (Universal All-Graph Kirchhoff Laurent Expansion at s = 1). Let Γ = (V0 , E0 , {ℓe })
be any finite connected multigraph with |E0 | ≥ 1 and positive integer edge lengths ℓe ∈ Z≥1 , total
P
length L = e ℓe ≥ 1, Euler characteristic χ = |V0 | − |E0 |, and first Betti number β1 = 1 − χ.
P
Assign each branch vertex v ∈ V0 its half-incident length Lv := 12 e∋v ℓe (counting each self-loop
P
P
with both half-edges, so v Lv = L) and degree weight wv := 1 − d2v ( v wv = χ), and define the
six pure metric-graph invariants
ILL :=

1 X
Lu Lv RΓ (u, v),
2 u,v∈V

ILw :=

0

S1 :=

X

X

Lu wv RΓ (u, v),

Iww :=

u,v∈V0

ℓe (ℓe − re ),

1 X
wu wv RΓ (u, v),
2 u,v∈V
0

S3 :=

e∈E0

X

S3
A := ILL − .
12

ℓ3e ,

e∈E0

Then for every integer k ≥ 1 (with Vk = kL + χ ≥ 1), the discrete Kirchhoff spectral zeta function
ζGk (1) obeys the exact all-k rational formula and Laurent expansion
S1 2 β1
k
L
k −
+
A k 2 + ILw k + Iww +
6
6
kL + χ
12
c−1 (Γ)
= ζΓ (1) k 2 + c1 (Γ) k + c0 (Γ) +
,
kL + χ


ζGk (1) =


(17)

where every coefficient is invariant under subdividing edges by degree-2 vertices and is given
explicitly by
1
A S1
+
=
Rmet (p, q) dp dq,
L
6
2L Γ×Γ Γ


ILw
χ
ILw
χ
S1
c1 (Γ) =
− 2A =
−
ζΓ (1) −
,
L
L
L
L
6
2χ − 1 Iww
χ
c0 (Γ) =
+
− c1 (Γ),
12
L
L


1−χ
c−1 (Γ) = −χ c0 (Γ) +
.
6
ZZ

ζΓ (1) =

(18)
(19)
(20)
(21)

In particular, the O(k) shift vanishes if and only if L ILw (Γ) = χ (ILL (Γ) − S3 (Γ)/12).
Proof. Insert (13) and (14) into W (Gk ) = k2

RR

RΓmet (p, q) dµGk (p) dµGk (q):

1. Because Rbilin is affine on each edge and e (1 − α) dτe,k = e α dτe,k = kℓ2e , integrating against
P
τe,k
acts identically to kℓ2e (δae + δbe ). Summing over e ∈ E0 and adding v wv δv yields
RR
1
2
Rbilin dµ⊗2
Gk = k ILL + kILw + Iww .
2
R

R

13


2. Since Φ|V0 ≡ 0, (15) and Foster’s First Theorem (12) give
1
2

ZZ

(Φ(p) + Φ(q)) dµ⊗2
Gk

kℓe
1
= Vk
(ℓe − re )
−
6
6kℓe
e∈E


X


= Vk

0

3. Since Ke vanishes on V0 , (16) gives −
L
12 .

P

e∈E0 ℓe


S1
β1
.
k−
6
6k


P
k2 ℓ2e −1
⊗2
= − S123 k 2 +
e∈E0 ℓe 12
e×e Ke dτe,k = −

RR

Multiplying the sum of these three exact terms by k and dividing by Vk = kL + χ yields the first
equality in (17) (notice that the factor Vk cancels identically out of Term 2!). Performing exact
L
polynomial division of k(Ak 2 + ILw k + Iww + 12
) by (kL + χ) produces (18)–(21) (certified for all
integer invariants in Lean 4: universal_kirchhoff_laurent_identity). To verify the second
equality in (18), let GΓ (p, q) be theR zero-mean Green’s kernel
of the continuous Kirchhoff–Neumann
R
Laplacian −∆Γ on Γ (satisfying Γ GΓ (p, q) dq = 0 and Γ GΓ (p, p) dp = tr((−∆Γ )+ ) = ζΓ (1) by
Mercer’s
theorem); since RΓmet (p,Rq) = GΓ (p, p) + GΓ (q, q) − 2GΓ (p, q), integrating over Γ × Γ
RR
gives Γ×Γ RΓmet (p, q) dp dq = 2L Γ GΓ (p, p) dp = 2L ζΓ (1), matching the leading k 2 coefficient
A S1
1 RR
met
Γ×Γ RΓ (p, q) dp dq. Since inserting a degree-2 vertex leaves the graph Gk unchanged
L + 6 = 2L
for every k ≥ 1, the Laurent coefficients (18)–(21) are intrinsic metric-graph invariants.
Theorem 4.4 (Universal Sign Theorems for Trees and Regular Graphs, χ = 0 Tadpoles, and
χ = −1 Counterexample). Theorem 4.3 implies the following exact structural dichotomy for the
O(k) coefficient c1 (Γ):
(i) Every finite metric tree (χ = +1, β1 = 0, |E0 | ≥ 1): For every integer-length tree Γ
2
2
of total length L ≥ 1, ILw = L2 , Iww = L4 , S1 = 0, and W (Gk ) = L ζΓ (1) k 3 + L2 k 2 + L3 k,
whence
ζGk (1) = ζΓ (1) k +
2


L ζΓ (1)
−
k+
2
L


ζΓ (1) 1
−
L2
6


+

ζΓ (1)
1
6 − L2

kL + 1

(∀ k ≥ 1).

(22)

2

Moreover, ζΓ (1) ≤ L6 , c1 (Γ) ≥ L3 > 0, and c0 (Γ) ≤ 0 universally, with equality in each bound
if and only if Γ is isometric to the path [0, L].
χ
(ii) Every d-regular equilateral graph (d ≥ 3, ℓe ≡ ℓ, χ = |V0 |(1 − d/2) < 0): wv = L
Lv
2χ
implies ILw = L ILL , whence

χ
|E0 |ℓ3
c1 (Γ) = 2 ILL (Γ) +
L
12

!

< 0

strictly.

(iii) Exact specializations (Ckℓ , Pkℓ+1 , Dd,k , Sd,k , and χ = 0 Tadpole):
2

ℓ 2
1
• Cycle Ckℓ (χ = 0): ζCkℓ (1) = 12
k − 12
.
2

• Path Pkℓ+1 (χ = +1): ζPkℓ+1 (1) = ℓ6 k 2 + 3ℓ k.
• d-Dipole Dd,k (χ = 2 − d ≤ 0, L = d, ℓe = 1):
ζDd,k (1) =

d 2 d−2
(d − 1)(d2 − 2)
(d − 1)(d − 2)
k −
k−
+ 2
.
2
6
3d
6d
3d (dk − (d − 2))

• Subdivided d-Star Sd,k (χ = +1, L = d, ℓe = 1):
ζSd,k (1) =

3d − 2 2 3d2 − 3d + 2
(d − 1)(d − 2) (d − 1)(d − 2)
k +
k−
.
+
6
6d
6d2
6d2 (dk + 1)

14


• Tadpole Tad(ℓ1 , ℓ2 ) (loop of length ℓ1 , tail of length ℓ2 , χ = 0, L = ℓ1 + ℓ2 ):
ζTad(ℓ1 ,ℓ2 ),k (1) =

ℓ31 + 2ℓ21 ℓ2 + 6ℓ1 ℓ22 + 2ℓ32 2
ℓ1 ℓ2
ℓ1 + 4ℓ2
k +
k−
,
12(ℓ1 + ℓ2 )
2(ℓ1 + ℓ2 )
12(ℓ1 + ℓ2 )

exhibiting c1 > 0 strictly despite χ = 0.
(iv) Explicit χ = −1 graph with c1 (Γ) = 0 identically: Let Γ(4,14;39) consist of a degree-5 hub
incident to two loops of lengths 4 and 14 and a leaf edge of length 39 (equivalently, a simple
6-vertex, 7-edge graph with triangles (1, 1, 2) and (4, 5, 5) joined at a hub with a leaf of length
39). Then χ = −1, L = 57, Vk = 57k − 1, and for every k ≥ 1,
ζGk (1) =

2669 2
29
49
k +0·k−
−
,
6
38 114(57k − 1)

proving that χ ̸= 0 alone does not guarantee a non-vanishing O(k) term.
Proof. For (i), in any tree Γ, every edge e ∈ E0 is a bridge whose removal splits Γ into two subtrees
P
+
−
+
Te− , Te+ of lengths L−
e , Le (Le +Le +ℓe = L). Since RΓ (u, v) = dΓ (u, v) =
e∈path(u,v) ℓe , summing
P
P
ℓe
−
−
−
over all u ∈ Te gives u∈Te− Lu = Le + 2 and u∈Te− wu = |V (Te )| − |E(Te− )| − 12 = 1 − 12 = 12
2

ℓe 1
ℓe 1
L
+
(and identically 12 on Te+ ). Therefore ILw = e∈E0 ℓe (L−
e + 2 ) 2 + (Le + 2 ) 2 = 2 and
P
Iww = e∈E0 ℓe ( 12 )( 12 ) = L4 universally, reducing (17) to (22) (Lean 4: universal_tree_laurent_
2
identity). To prove ζΓ (1) ≤ L6 with equality iff Γ ∼
= [0, L], suppress degree-2 vertices; if Γ is
not a path, it has at least 3 leaves and a branch vertex v of degree ≥ 3 incident to a pendant
edge P = [v, u] of length ℓ > 0 (take a longest path between leaves and examine the neighbor of
an endpoint leaf). Let B be one of the remaining branches at v and R = Γ \ (P ∪ B), both of
positive length. Re-attaching B from v to the leaf u reduces the leaf count by 1, preserves L and
all distances within B, P, R and between P and R, increases d(p, q) by +ℓ for all (p, q) ∈ B × R,
and replaces
d(p, q(t)) = dB (p, v) + t on P by dB (p, v) + (ℓ − t), whose net integral over t ∈ [0, ℓ]
Rℓ
vanishes ( 0 (ℓ − 2t) dt = 0). Hence L(ζΓ′ (1) − ζΓ (1)) = L(B) L(R) ℓ > 0 strictly. Induction on
2
2
the leaf count down to the interval [0, L] (where ζ[0,L] (1) = L6 ) gives ζΓ (1) ≤ L6 , and hence
c1 ≥ L3 > 0, c0 ≤ 0 (Lean 4: tree_c1_and_c0_sharp_bounds).
χ
d
Part (ii) follows directly from Lv = dℓ
2 , wv = 1 − 2 = L Lv , and (19) (regular_equilateral_
c1_strict_neg). Part (iii) substitutes the elementary RΓ values of each family into Theorem 4.3
(dipole_laurent_identity_all_d_k, star_laurent_identity_all_d_k, tadpole_chi0_all_
l_k_laurent). For (iv), on the two-loop-plus-tail graph with loops ℓ1 , ℓ2 (ℓ0 = ℓ1 +ℓ2 , s3 = ℓ31 +ℓ32 )
and tail b, Theorem 4.3 yields 12L2 c1 = 6ℓ20 b + 6ℓ0 b2 − 4b3 − s3 ; at (ℓ1 , ℓ2 , b) = (4, 14, 39) (ℓ0 = 18,
L = 57), 6 · 182 · 39 + 6 · 18 · 392 − 4 · 393 = 2808 = 43 + 143 , giving c1 = 0 and the exact Laurent
expansion certified for all k ∈ Z in Lean 4 (two_loop_tail_4_14_39_exact_c1_zero) and by
exact 56 × 56 Gauss–Jordan inversion at k = 1 (ζG1 (1) = 7105/16).


P

Proposition 4.5 (Discrete Kirchhoff Boundary Wavenumber Shift When dv ̸= 2). The dispersion
√
identity λj,k = 4 sin2 ( µj /(2k)) holds identically on the 2-regular cycle Ck (where µj = (2πj)2
2
1
1
1
and ζCk (1) = k12 − 12
isolates the pure dispersion constant − 12
= 12
ζS 1 (0)). Whenever Gk has
vertices of degree dv ̸= 2, however, the discrete Kirchhoff matching condition introduces an O(1/k)
wavenumber shift that prevents naive termwise dispersion expansions:
πj
(a) On the path Pk+1 (dv = 1), the positive eigenvalues are λj,k = 4 sin2 ( 2(k+1)
) (1 ≤ j ≤ k),
πj
whose wavenumber θj,k = k+1
=

√

µj
1
−2
k (1 − k + O(k )) differs from

√

µj
k

at order O(1/k).

(b) On the dipole Dd,k (d ≥ 3), besides (d − 1) Dirichlet branches at θ = πj
k (1 ≤ j ≤ k − 1) and
two bound-state modes near λ∗ (d) > 4, the hub-symmetric and hub-antisymmetric continuum
15


(a) Sign Reversal & Exact Vanishing of c1(Γ) at χ = −1

(b) O(1/k) Discrete Kirchhoff Boundary Shift (dv ≠ 2)
0.20

Γ(4, 14; b) (χ = −1)
Exact zero at b = 39 (L = 57)

0.15
kθ1, k
π −1

1.00
0.75
0.50

Wavenumber shift

Exact O(k) coefficient c1(Γ(4, 14; b))

1.25

0.25
0.00
−0.25
c1(Γ(4, 14; 39)) = 0
despite χ = −1

−0.50

0.10
0.05
0.00
−0.05
−0.10

Cycle Ck (dv ≡ 2, shift = 0)
Path Pk + 1 (− k +1 1 )

−0.15

−0.75

1)
Dipole D3, k ( ∼ + 3k
3
Dipole D5, k ( ∼ + 5k
)

−0.20
0

10

20

30

40

50

5

10

Tail length b

15

20

25

30

Subdivision parameter k

Figure 3: Left: Exact O(k) coefficient c1 (Γ(4,14;b) ) (χ = −1) as a function of tail length b, exhibiting
sign reversal and exact vanishing at b = 39 (L = 57, Theorem 4.4(iv)). Right: Exact O(1/k)
kθ
1
discrete Kirchhoff boundary wavenumber shift π1,k − 1 for Cycle Ck (zero), Path Pk+1 (− k+1
),
d−2
and Dipoles D3,k , D5,k (∼ + dk , Proposition 4.5).
Table 3: Exact universal Kirchhoff Laurent coefficients (Theorem 4.3) across representative
multigraph and non-equilateral topologies, each verified against exact Gauss–Jordan inversion of
∆+
Gk across multiple k in verify_metric_graph_zeta_v2.py.
Graph Γ (edge lengths)

χ

L

ζΓ (1)

c1 (Γ)

c0 (Γ)

c−1 (Γ)

Cycle Cℓ (ℓ = 3)
Path Pℓ (ℓ = 2)
Non-equil. Star (1, 2, 5)
Tadpole (2, 3)
Theta (1, 2, 3)
Barbell (2, 1, 3)
Non-equil. K4 (1, 2, 3, 2, 1, 4)
Lollipop D3 (1) + tail(2)
Counterexample Γ(4,14;39)

0
+1
+1
0
−1
−1
−2
−1
−1

3
2
8
5
6
6
13
5
57

3/4
2/3
113/12
97/30
139/66
25/8
165635/21684
21/10
2669/6

0
+2/3
+271/96
+3/5
−29/132
−49/144
−115243/140946
+29/75
0

−1/12
0
−5/256
−7/30
−19/72
−229/864
−531485/1221532
−57/125
−29/38

0
0
+5/256
0
+5/72
+59/864
+79281/610766
−46/375
−49/114

eigenfunctions with λ = 4 sin2 (θ/2) ∈ (0, 4) satisfy the exact secular equations
kθ
d−2
θ
tan
= +
tan
2
d
2
 
 
kθ
d−2
θ
cot
= −
tan
2
d
2


 

f (A) = f (B) ,


f (A) = −f (B) .


d−2
−2
Hence every low-lying non-Dirichlet mode satisfies θm,k = πm
k (1 + dk + O(k )) as k → ∞
(with positive O(1/k) shift for d ≥ 3, opposite to Pk+1 ).
s
2s−2 diverges for Re(s) ≤ 3
Moreover, even on Ck , expanding λ−s
j,k termwise to extract 12 ζΓ (s − 1)k
2
P 0
(including s = 1, where j µj diverges) and requires exact Euler–Maclaurin/Kirchhoff summation
as in Theorem 4.3.

Proof. Part (a) is the standard Neumann path spectrum. For (b), on Dd,k a hub-symmetric
mode has f (A) = f (B) = 1 and f (x) = cos((x − k/2)θ)/ cos(kθ/2) on each branch (0 ≤ x ≤ k);
substituting f (1) = cos θ + sin θ tan(kθ/2) into the hub equation d(1 − f (1)) = 2(1 − cos θ)
gives d sin θ tan(kθ/2) = (d − 2)(1 − cos θ), i.e. tan(kθ/2) = d−2
d tan(θ/2). Similarly, a hubantisymmetric mode f (x) = sin((k/2 − x)θ)/ sin(kθ/2) yields f (1) = cos θ − sin θ cot(kθ/2) and
kθm,k
πm
cot(kθ/2) = − d−2
=
d tan(θ/2). Expanding around kθ/2 = 2 for fixed m ∈ Z≥1 gives
2
πm
d−2 θm,k
πm
d−2
−3
−2
2 + d
2 + O(k ), hence θm,k = k (1 + dk + O(k )).
16


Table 4: Honest Trust Boundary separating machine-checked Lean 4.36.0 theorems, exact-Q
Python verification, and prose analytic proofs.

5

Layer

Verified Scope

Exact Boundary / Notes

Lean 4.36.0
(Init-only, 49 thms)

Bound-state algebra, rank-2 Krein det
factorization & cos θ cancellation,
Catalan master IDs (d = 1, 2, ≥ 3),
Qm (d)
positivity/monicity/slope/trichotomy,
cd (n) sign classification,
Faulhaber/trapezoidal/Green
quadrature, same-edge decomposition,
universal all-graph Laurent division, tree
& regular sign theorems, Dd,k , Sd,k ,
tadpole, Γ(4,14;39) .

0 sorryAx, 0 Classical.choice, 0
native_decide. Does not formalize
infinite-dimensional Hilbert spaces,
Krein trace-class theory, complex
meromorphic continuation, or
continuous graph Green’s functions.

Exact-Q Python
(AST=(0,0,0), 63/63
pytest)

Exact Z matrix powers tr(∆m
Gk ), exact
Q Gauss–Jordan pseudoinverse tr(∆+
Gk ),
Foster’s theorem, all 22 catalog graphs +
Dd,k , Sd,k , Γ(4,14;39) (V = 56), Catalan
series, cd (n) limits.

Pure stdlib fractions.Fraction;
verifies concrete finite (d, k, m, Γ)
instances with zero rounding error;
complements universal Lean 4
algebraic proofs.

Analytic Prose
Proofs

Lemma 2.1 (no embedded eigenvalues),
Lemma 2.2 (Krein trace formula),
Theorem 2.3 (Stirling uniform
convergence, L1 Poisson Dominated
Convergence), Lemma 4.1 (continuous
Green’s function, Foster’s theorem),
Theorem 4.4(i) (tree-grafting induction),
Prop. 4.5 (secular asymptotics).

Standard self-contained spectral
theory, complex analysis, and
electrical network proofs verified
line-by-line in Sections 2–4.

Machine Verification and Honest Trust Boundary

The algebraic, combinatorial, quadrature, and electrical-resistance pillars of Theorems 2.3–4.4 are
independently machine-checked in two companion artifacts, with an explicit separation between
machine-verified theorems and prose analytic spectral-theory proofs (Table 4):
(1) Standalone Init-only Lean 4.36.0 kernel (lean/MetricGraphVertexZetaV2.lean):
Compiles with exit code 0 under lean -DwarningAsError=true, with 49 audited public theorems recorded in data/lean_axioms_audit.txt: 0 warnings, 0 sorryAx, 0
Classical.choice, 0 Lean.ofReduceBool (no native_decide), and 0 custom axioms (only
standard propext, Quot.sound or 0 axioms on decidable certificates).
(2) AST-audited exact-Q Python verifier (src/verify_metric_graph_zeta_v2.py,
tests/test_metric_graph_zeta_v2.py): Machine-enforced AST_AUDIT = (0, 0, 0) (0
float literals, 0 float() calls, 0 ast.Div operators), passing 63/63 tests under pytest
-W error and generating data/verification_report.json (report_sha256: 999a5bf0
4f32c702...) and data/certificates/MANIFEST.json. It independently checks: 70 exact
rational Krein determinant evaluations and 40 spectral-shift cancellations; 80 exact cd (n) vs.
s → n hypergeometric limits; 110 three-way Catalan/Birman–Krein/Lagrange agreements;
40 exact integer matrix traces tr(∆m
Gk ) across 10 multigraph and simple-graph topologies;
20 corrected Faulhaber/trapezoidal/Green quadrature identities; 84 exact Gauss–Jordan
pseudoinverse checks of Theorem 4.3 across 22 diverse graphs (including non-equilateral K4 ,
trees, tadpoles, theta, barbell, figure-8, lollipop, and naphthalene C10 H8 ), 24 dipoles, 30
stars, and the exact 56 × 56 inversion of Γ(4,14;39) at k = 1 (ζ = 7105/16, c1 = 0).

17


6

Open Frontiers

Three sharp questions remain open beyond the results proved in this manuscript:
′ (0): Theorem 3.1 proves the zero(i) Non-integer Re(s) ≤ 0 and the full expansion of ζG
k
remainder expansion at negative integers s = −m, while Theorem 2.3(ii) shows that
P
P
′
v (−cdv (0)) equals
v log dv −|E0 | log 2, matching the vertex logarithm in [6, Theorem 2(5)].
Proving the full discrete-to-metric asymptotic expansion of ζGk (s) for general non-integer
′ (0) directly from
Re(s) ≤ 0 and rigorously establishing the full determinant expansion ζG
k
our rank-2 Krein operator comparison remain open.

(ii) Higher positive integers s = 2, 3, . . . and general Re(s) > 0: Theorem 4.3 resolves s = 1
for every connected integer-length multigraph Γ, revealing how c1 (Γ) and c0 (Γ) depend on
2
(RΓ , Lv , wv , β1 ). Extending this all-graph Laurent expansion to ζGk (2) = tr((∆+
Gk ) ) and
general s > 1—and separating the O(k 2s−1 ) Kirchhoff boundary shift (Proposition 4.5) from
the O(k 2s−2 ) dispersion correction—is a natural next step.
(iii) Non-commensurable real edge lengths: All theorems here assume ℓe ∈ Z≥1 (equivalently,
rational edge-length ratios). Extending the exact subdivision asymptotics to irrational length
ratios (requiring rounding me = ⌊kℓe ⌋ and Diophantine error control) remains open.

References
[1] Gregory Berkolaiko and Peter Kuchment. Introduction to Quantum Graphs, volume 186 of
Mathematical Surveys and Monographs. American Mathematical Society, Providence, RI, 2013.
[2] M. Sh. Birman and M. G. Krein. On the theory of wave operators and scattering operators.
Soviet Mathematics – Doklady, 3:740–744, 1962.
[3] Gautam Chinta, Jay Jorgenson, and Anders Karlsson. Zeta functions, heat kernels, and
spectral asymptotics on degenerating families of discrete tori. Nagoya Mathematical Journal,
198:121–172, 2010.
[4] Ronald M. Foster. The average impedance of an electrical network. In Contributions to Applied
Mechanics (Reissner Anniversary Volume), pages 333–340. J. W. Edwards, Ann Arbor, MI,
1949.
[5] Leonid Friedlander. Determinant of the Laplacian on a metric graph. Communications in
Mathematical Physics, 260(2):495–509, 2005.
[6] Jay Jorgenson, Anders Karlsson, and Lejla Smajlović. An evaluation of spectral zeta functions of
metric graphs at any integer argument. arXiv preprint arXiv:2611.37890v1, 2026. November
27, 2026.
[7] Douglas J. Klein and Milan Randić. Resistance distance. Journal of Mathematical Chemistry,
12(1):81–95, 1993.
[8] D. R. Yafaev. Mathematical Scattering Theory: General Theory, volume 105 of Translations
of Mathematical Monographs. American Mathematical Society, Providence, RI, 1992.

18
