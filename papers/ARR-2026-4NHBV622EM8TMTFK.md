# Universal Improvements to the Individual Berezin-Li-Yau Constant for Restricted Fractional Dirichlet Laplacians Across All Orders s in (0, infinity) and All Dimensions n >= 1

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4NHBV622EM8TMTFK/](https://airr.science/papers/ARR-2026-4NHBV622EM8TMTFK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4NHBV622EM8TMTFK/ARR-2026-4NHBV622EM8TMTFK-v1.pdf](https://airr.science/papers/ARR-2026-4NHBV622EM8TMTFK/ARR-2026-4NHBV622EM8TMTFK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4NHBV622EM8TMTFK` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Spectral Theory (math.SP), Analysis of PDEs (math.AP), Functional Analysis (math.FA)
- **Keywords:** fractional Laplacian, Berezin-Li-Yau inequality, Yolcu-Yolcu inequality, Polya conjecture, relativistic square-root Laplacian, Hilbert contraction inequality, convolution duality, Holder interpolation, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.10/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264nhbv622em8tmtfk.v1](https://n2t.net/ark:/77985/a1arr20264nhbv622em8tmtfk.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Improvements to the Individual Berezin-Li-Yau Constant for Restricted Fractional Dirichlet Laplacians Across All Orders s in (0, infinity) and All Dimensions n >= 1. AIRR.SCIENCE, ARR-2026-4NHBV622EM8TMTFK (v1). https://airr.science/papers/ARR-2026-4NHBV622EM8TMTFK/

```bibtex
@article{arr_2026_4nhbv622em8tmtfk,
  author  = {Lluis Eriksson},
  title   = {{Universal Improvements to the Individual Berezin-Li-Yau Constant for Restricted Fractional Dirichlet Laplacians Across All Orders s in (0, infinity) and All Dimensions n >= 1}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4NHBV622EM8TMTFK (v1)},
  url     = {https://airr.science/papers/ARR-2026-4NHBV622EM8TMTFK/},
}
```

## Abstract

For any open set Omega subset R^n (n >= 1) of finite positive Lebesgue measure and any real order s in (0, infinity), the restricted fractional Dirichlet Laplacian (-Delta)^s_Omega has discrete spectrum obeying the classical Berezin-Li-Yau / Yolcu-Yolcu individual lower bound lambda_k^{(s)}(Omega) >= (n/(n+2s)) W_k^{(s)}(Omega). While local integration-by-parts methods improve the prefactor for integer orders s in N, they fail for non-integer s because (-Delta)^{s/2} u is nonlocal and leaks outside Omega; moreover, for s in (0, 1), Jensen's inequality reverses to lambda_k^{(s)} <= (lambda_k^{(1)})^s, precluding min-max lifting from s = 1. We resolve this problem across the entire positive half-line s in (0, infinity) and all dimensions n >= 1, with no boundary regularity, convexity, or connectedness hypotheses, through four self-contained theorems. First, we prove a sharp two-vector Hilbert-space contraction inequality <Ke,e> >= Phi(f,delta) = (sqrt(f-delta) - sqrt(((1-f)/f)*delta))_+^2 (whose diagonal section f -> Phi(f, theta*f) is globally C^1 and convex) and apply it to the Riesz-mean Fourier multiplier K_theta(eta) = (1 - theta|eta|^{2s})_+ on L^2(R^n), yielding the nonlocal convolution-duality inequality Phi(f, theta*tau) <= K_theta * mu_Omega and the universal spherical frequency-decay envelope f_bar(u^{1/(2s)}) <= E_{n,s}(u) = O(u^{-(n-1)/(n-1+2s)}) for n >= 2 (and -> 1/2 for n = 1). Second, we prove that for every (n, s) in N x (0, infinity) there exists a universal constant c_{n,s}^{NL} > n/(n+2s) strictly surpassing the classical prefactor, via an elementary antipodal argument for s >= 1/2, subharmonicity of |y|^{2s} for n >= 2 and s in (0, 1/2), and global-in-mu_Omega convolution duality for n = 1 and s in (0, 1/2). For the relativistic square-root Laplacian sqrt(-Delta)_Omega (s = 1/2), we obtain explicit closed-form bounds: 12/(18*sqrt(3)-1-2*pi) = 0.5022238... > 1/2 in 1D (opt 0.5022815), sqrt(40/(74+9*sqrt(3))) = 0.6681961... > 2/3 in 2D (since 256 > 243; opt 0.6682361), and 0.7510766 > 3/4 in 3D via an exact cubic sum-of-squares proof for K_{3,1/2}(17/20) = 3/20 (multi-scale 0.7511555), alongside certified improvements at s = 1/4 (n=1,2,3) and s = 3/4 (n=1..4). Third, for every real s > 1, local integration by parts of order m = floor(s) with Fourier Holder interpolation yields F_k(xi) <= M_Omega min(1, u^{-m/s}), giving large closed-form gains (+2.8% to +136.5% across n <= 4, s <= 7/2) and the exact non-vanishing limit lim_{s->inf} = e^{-1}, alongside the fractional min-max power-lifting dichotomy. Fourth, for all 2s + n > 2, we prove exact nonlocal fractional commutator sum rules and the scale-free s = 1/2 unit Bessel bound sum (lambda_l - lambda_j)^2 |a_{jl}|^2 <= 1. Certified by an AST-audited zero-float mpmath.iv + Fraction suite (C01-C05, AST_AUDIT=(0,0,0)), 8/8 pytest -v -W error checks, and 58/58 standalone Init-only Lean 4.36.0 theorems.

## Full Text

AIRR.SCIENCE · ARR-2026-4NHBV622EM8TMTFK v1 [Spectral Theory (ma...] 11 Dec 2026

Universal Improvements to the Individual
Berezin–Li–Yau Constant for Restricted Fractional
Dirichlet Laplacians Across All Orders s ∈ (0, ∞) and
All Dimensions n ≥ 1
Lluı́s Eriksson
December 11, 2026

Abstract
For any open set Ω ⊂ Rn (n ≥ 1) of finite positive Lebesgue measure and any real
order s ∈ (0, ∞), the restricted fractional Dirichlet Laplacian (−∆)sΩ has discrete spectrum
(s)
(s)
0 < λ1 (Ω) ≤ λ2 (Ω) ≤ · · · → ∞ obeying the classical Berezin–Li–Yau / Yolcu–Yolcu
(s)
(s)
−2s/n
(s)
n
individual lower bound λk (Ω) ≥ n+2s
|Ω|−2s/n k 2s/n
Wk (Ω), where Wk (Ω) = (2π)2s ωn
is the Weyl benchmark. While recent local integration-by-parts methods improve the prefactor
for integer orders s ∈ N, they fail for non-integer s because (−∆)s/2 u is nonlocal and leaks
(s)
(1)
outside Ω; moreover, for s ∈ (0, 1), Jensen’s inequality reverses to λk ≤ (λk )s , precluding
min–max lifting from s = 1.
We resolve this problem across the entire positive half-line s ∈ (0, ∞) and all dimensions
n ≥ 1, with no boundary regularity, convexity, or connectedness hypotheses, through four
self-contained theorems. First, weqprove a sharp two-vector Hilbert-space contraction inequality
√
2
⟨Ke, e⟩ ≥ Φ(f, δ) := ( f − δ − 1−f
f δ)+ (whose diagonal section f 7→ Φ(f, θf ) is globally
C 1 and convex on [0, 1]) and apply it to the Riesz-mean Fourier multiplier Kθ (η) = (1 −
θ|η|2s )+ on L2 (Rn ), yielding the nonlocal convolution-duality inequality Φ(f (ξ), θτ (ξ)) ≤
2
(Kθ ∗ µΩ )(ξ) against the domain probability density µΩ (ζ) = |1c
Ω (ζ)| /|Ω|. Spherical averaging
(s)
produces the universal nonlocal frequency-decay envelope f¯(u1/(2s) ) ≤ En,s (u) (u = |ξ|2s /λk ),
giving the first regularity-free decay law En,s (u) = O(u−(n−1)/(n−1+2s) ) for n ≥ 2 and
E1,s (u) → 1/2 < 1 for n = 1. Second, we prove that for every (n, s) ∈ N × (0, ∞) there
n
exists a universal constant cNL
n,s > n+2s strictly surpassing the classical prefactor, via an
elementary antipodal argument for s ≥ 1/2, spherical curvature for n ≥ 2, s ∈ (0, 1/2), and
global-in-µΩ convolution duality for n = 1, s ∈ (0, 1/2). For the relativistic square-root
√
(1/2)
Laplacian −∆Ω (s = 1/2), we obtain explicit closed-form bounds: in 1D, λk (Ω) ≥
(1/2)
(1/2)
(1/2)
√ 12
Wk
(Ω) = 0.5022238 . . . Wk
(Ω) > 12 Wk
(Ω) (optimized 0.5022815); in 2D,
18 3−1−2π q
(1/2)
(1/2)
(1/2)
(1/2)
40√
λk (Ω) ≥ 74+9 3 Wk
(Ω) = 0.6681961 . . . Wk
(Ω) > 32 Wk
(Ω) (since 256 > 243;
(1/2)

optimized 0.6682361); and in 3D, an exact cubic sum-of-squares proof gives λk (Ω) ≥
(1/2)
(1/2)
0.7510766 Wk
(Ω) > 34 Wk
(Ω) (multi-scale 0.7511555). Certified strict improvements are
also proved at s = 1/4 (n = 1, 2, 3) and s = 3/4 (n = 1, 2, 3, 4). Third, for every real s > 1,
local integration by parts of order m = ⌊s⌋ coupled with Fourier Hölder interpolation yields
the exact envelope Fk (ξ) ≤ MΩ min(1, u−m/s ), producing large closed-form gains (+2.8% to
+136.5% across n ≤ 4, s ≤ 7/2, diverging linearly in s) and the exact non-vanishing highorder limit lims→∞ cHöl (n/(2s), ⌊s⌋/s) = e−1 , alongside the fractional min–max power-lifting
dichotomy. Fourth, for all 2s + n > 2, we establish the exact nonlocal fractional commutator
P (1/2)
(1/2) 2
sum rules and the sharp scale-free s = 1/2 unit Bessel bound ℓ (λℓ
− λj
) |ajℓ |2 ≤ 1.
All numerical bounds are certified by an AST-audited zero-float mpmath.iv + Fraction suite
(AST AUDIT=(0,0,0)), 8/8 adversarial pytest checks, and 58 standalone Init-only Lean 4.36.0
theorems.

1


MSC 2020: Primary 35P15, 35R11; Secondary 47A63, 47B47, 42B10.
Keywords: fractional Laplacian, Berezin–Li–Yau inequality, Yolcu–Yolcu inequality, Pólya’s
conjecture, relativistic square-root Laplacian, Hilbert contraction inequality, convolution duality,
Hölder interpolation.

1

Introduction and Statement of Main Results

Let Ω ⊂ Rn (n ≥ 1) be an open set of finite positive Lebesgue measure V = |Ω| ∈ (0, ∞), let
ωn = |B1 (0)| = π n/2 /Γ(n/2 + 1) denote the volume of the Euclidean unit ball in Rn , and let
s ∈ (0, ∞) be any positive real number. The restricted fractional Dirichlet Laplacian (−∆)sΩ is
the positive self-adjoint operator on L2 (Ω) associated with the closed symmetric quadratic form
Z
s
n
e s (Ω) := Cc∞ (Ω) H (R ) ,
Qs (u, v) :=
|ξ|2s u
b(ξ) vb(ξ) dξ,
u, v ∈ H
(1)
Rn

R
where functions in Cc∞ (Ω) are extended by zero outside Ω and u
b(ξ) := (2π)−n/2 Ω e−ix·ξ u(x) dx
√
1/2
is the unitary Fourier transform on L2 (Rn ). When s = 1/2, (−∆)Ω = −∆Ω is the massless
relativistic (Cauchy-process) Dirichlet Laplacian; when s ∈ (0, 1), (−∆)sΩ is the generator of the
symmetric 2s-stable Lévy process killed upon exiting Ω; when s = m ∈ N, (−∆)m
Ω is the classical
m
e
Dirichlet polyharmonic operator on H0 (Ω). Because |Ω| < ∞, the embedding H s (Ω) ,→ L2 (Ω) is
compact for every s > 0 and every n ≥ 1, so (−∆)sΩ has purely discrete spectrum
(s)

(s)

0 < λ1 (Ω) ≤ λ2 (Ω) ≤ · · · → ∞,
repeated according to multiplicity, with Weyl asymptotic benchmark
n
(s)
Wk (Ω) := (2π)2s ωn−2s/n V −2s/n k 2s/n ,
q :=
> 0.
2s

(2)

(1/2)

πk
In dimension n = 1 (ω1 = 2) with s = 1/2, Wk
(Ω) = |Ω|
.
By classical Fourier–Plancherel analysis—introduced by Berezin [3] and Li–Yau [13] for s = 1,
extended by Levine–Protter [11] to integer s = m ∈ N, and proved for arbitrary fractional orders
s ∈ (0, 1] (and in fact all s > 0) by Chen–Song [4], Frank–Geisinger [8], and Yolcu–Yolcu [14]—the
eigenvalue averages satisfy the semiclassically sharp bound
k

(s)

mk (Ω) :=

1 X (s)
n
q
(s)
(s)
λj (Ω) ≥
Wk (Ω) =
W (Ω)
k
n + 2s
q+1 k

(∀ k ≥ 1).

(3)

j=1

(s)

(s)

Since mk ≤ λk , (3) immediately implies the universal individual lower bound
(s)

λk (Ω) ≥

n
(s)
W (Ω)
n + 2s k

(∀ k ≥ 1, ∀ s > 0, ∀ n ≥ 1).

(4)

For s = 1 (and integer s = m ∈ N), individual bounds strictly
critically on
P improving (4) rely
the locality of ∇ or (−∆)m/2 : integrating by parts on qξ = kj=1 u
bj (ξ)uj ∈ H0m (Ω) yields zero
boundary terms and forces the pointwise frequency cap Fk (ξ) ≤ MΩ Λ/|ξ|2m . For non-integer
fractional orders s ∈ (0, 1), however, (−∆)s/2 qξ is nonlocal and does not vanish outside Ω, so the
local integration-by-parts mechanism fails completely. Moreover, while Melas-type and boundarycorrected refinements of (3) [4, 8, 14] add lower-order geometric terms (depending on the moment
(s)
of inertia or boundary regularity) that vanish relative to Wk (Ω) as k → ∞, they leave the
n
universal leading coefficient n+2s unchanged. Furthermore, while for s > 1 Jensen’s inequality
(s)

(1)

(s)

(1)

gives λk (Ω) ≥ (λk (Ω))s , for s ∈ (0, 1) Jensen’s inequality reverses to λk (Ω) ≤ (λk (Ω))s
(Proposition 4.1), preventing any transfer of s = 1 lower bounds into the nonlocal regime s ∈ (0, 1).
n
Establishing a universal improvement to the leading coefficient n+2s
valid for all finite-measure
n
open sets Ω ⊂ R and all k ≥ 1 in the nonlocal regime s ∈ (0, 1) has remained open.
2


1.1

Statement of Main Results

e s (Ω) be an L2 (Ω)-orthonormal eigenbasis of (−∆)s ,
Throughout this paper, let {uj }j≥1 ⊂ H
Ω
(s)
fix k ≥ 1, set Λ := λk (Ω) and MΩ := |Ω|/(2π)n , and define the normalized Fourier mass and
spectral-energy densities in rescaled frequency η := ξ/Λ1/(2s) (r := |η|, u := |η|2s = |ξ|2s /Λ):
k

1 X
f (η) :=
|b
uj (Λ1/(2s) η)|2 ∈ [0, 1],
MΩ
j=1

k

1 X (s)
τ (η) :=
λj |b
uj (Λ1/(2s) η)|2 ∈ [0, f (η)], (5)
ΛMΩ
j=1

1
f (rω) dσ(ω) (interpreted as 12 (f (r) +
together with the spherical average f¯(r) := |S n−1
| S n−1
f (−r)) = f (r) when n = 1, since uj may be chosen real-valued).

R

Theorem 1.1 (Nonlocal Convolution-Duality Inequality and Universal Frequency-Decay Envelope). Let n ≥ 1, s ∈ (0, ∞), and let Ω ⊂ Rn be any open set of finite positive measure. For any
2s ) and the domain Fourier probability
θ > 0, define the Riesz-mean kernel Kθ (η) := (1 − θ|η|
+
R
n/(2s)
1/(2s)
2
density µΩ (ζ) := Λ
|1c
(Λ
ζ)|
/|Ω|
(µ
≥
0,
µ
Ω
Ω
Rn Ω = 1, µΩ (−ζ) = µΩ (ζ)).
(a) (Pointwise nonlocal convolution duality) For every η ∈ Rn and every θ > 0,

Φ f (η), θτ (η) ≤ (Kθ ∗ µΩ )(η),

q

 √f − δ − 1−f δ 2 , 0 < f ≤ 1, 0 ≤ δ ≤ f,
f
+
Φ(f, δ) :=
0,
otherwise.

(6)

Moreover, Φ is nondecreasing in f and nonincreasing in δ, and for every fixed θ ∈ (0, 1) the
section f 7→ Φ(f, θf ) is globally C 1 and convex on [0, 1].
(b) (Universal nonlocal spherical envelope) Define the universal dimensionless spherical kernel
Z

1
Kn,s (ρ) := sup K n,s (ρ, t),
K n,s (ρ, t) := n−1
1 − |ρω − te1 |2s + dσ(ω). (7)
|S
| S n−1
t≥0
Then for every u = r2s > 0, the spherical average f¯(r) obeys the universal cap
 2s


ρ
1/(2s)
¯
, Kn,s (ρ) ≤ 1,
f u
≤ En,s (u) :=
inf
B
ρ>0
u
ρ2s /u+K

where B(θ, κ) :=

(8)

n,s (ρ)<1

p
p
2
θ(1 − κ) + (1 − θ)κ for θ + κ < 1 (and 1 otherwise).

(c) (Sub-unit threshold and universal high-frequency decay) Whenever 2s+n > 2 (all n ≥ 2, s >
0, and n = 1, s > 1/2), En,s (u) < 1 strictly for every u > 1. For every n ≥ 2 and s > 0,
n−1

En,s (u) ≤ Cn,s u− n−1+2s → 0 as u → ∞; for n = 1 and every s > 0, limu→∞ E1,s (u) = 1/2.
Theorem 1.2 (Universal Breaking of n/(n + 2s) and Relativistic Bounds). (a) (All n ≥ 1 and
s > 0) For every n ≥ 1 and every real s ∈ (0, ∞), there exists a universal constant
n
n
cNL
n,s > n+2s , depending only on (n, s), such that for every open set Ω ⊂ R of finite positive
measure and every k ≥ 1,
(s)

(s)

λk (Ω) ≥ cNL
n,s Wk (Ω) >

n
(s)
W (Ω).
n + 2s k

(9)

For every n ≥ 1 and s ≥ 1/2, the elementary antipodal bound Kn,s (1/2) ≤ 1 − 2−2s
yields the completely computer-free explicit cap En,s (u) ≤ B(2−2s /u, 1 − 2−2s ) < 1 for all
u > 1 (already yielding computer-free strict improvements in every dimension n ≥ 1, e.g.,
anti
canti
2,1/2 ≥ 0.667258 > 2/3 and c3,1/2 ≥ 0.750222 > 3/4).
3


(b) (Closed-form relativistic s = 1/2 bounds in n = 1, 2, 3) For every finite-measure open set
Ω ⊂ Rn and every k ≥ 1:
n=1:
n=2:
n=3:

12
(1/2)
(1/2)
√
Wk
(Ω) = 0.50222382 . . . Wk
(Ω),
18 3 − 1 − 2π
s
40
(1/2)
√ Wk(1/2) (Ω) = 0.66819614 . . . Wk(1/2) (Ω),
λk (Ω) ≥
74 + 9 3
3 (1/2)
(1/2)
(1/2)
λk (Ω) ≥ 0.75107664 Wk
(Ω) > Wk
(Ω),
4
(1/2)

λk

(Ω) ≥

(10)
(11)
(12)

with optimized bounds 0.50228154 (n = 1), 0.66823614 (n = 2), and 0.75115551 (n = 3,
multi-scale). Bounds (10) and (12) are completely computer-free (the 3D bound follows from
the exact cubic sum-of-squares identity establishing K3,1/2 (17/20) = 3/20); (11) exceeds 2/3
by 162 = 256 > 243 = 92 · 3 using K2,1/2 (3/4) = 1/4.
(c) (Sub-critical s = 1/4 and s = 3/4 certified bounds) Certified strict improvements over
n
n+2s hold across s ∈ {1/4, 1/2, 3/4} and n ∈ {1, 2, 3, 4} (Table 1), including the sub-critical
2s + n = 3/2 < 2 case n = 1, s = 1/4 (cNL
1,1/4 ≥ 0.66666711 > 2/3 via the exact identity
√
K1,1/4 (1/2) = 1/2 and 2 < 3/2), n = 2, s = 1/4 (≥ 0.800295 > 4/5), and n = 3, s = 1/4
(≥ 0.857474 > 6/7).
Theorem 1.3 (All Real s > 1: Local Hölder-Interpolation Envelope and Non-Vanishing Limit
e−1 ). Let n ≥ 1 and let s ∈ (1, ∞) be any real order, with integer part m := ⌊s⌋ ≥ 1, interpolation
exponent β := m/s ∈ (1/2, 1], and q := n/(2s). For every open set Ω ⊂ Rn of finite positive
measure and every k ≥ 1:

(a) (Pointwise Hölder-interpolation envelope) 0 ≤ Fk (ξ) ≤ MΩ min 1, (Λ/|ξ|2s )β for all ξ ∈ Rn .
(b) (Closed-form individual lower bound) Writing T (p, a) := ln a if p = 0 and (ap − 1)/p if
p ̸= 0,
q
(s)
(s)
(s)
Wk (Ω),
(13)
λk (Ω) ≥ cHöl (q, β) Wk (Ω) >
q+1
1/q
where cHöl (q, β) := maxa>1 (a − 1)/Jq,β (a)
and
Jq,β (a) := a −


q
+ q a T (q − β, a) − T (q − β + 1, a) .
q+1

(c) (Non-vanishing high-order limit) For every fixed dimension n ≥ 1, whereas the classical
n
Yolcu–Yolcu prefactor n+2s
→ 0,
Höl


lim c

s→∞

n ⌊s⌋
,
2s s


= e−1 = 0.36787944 . . . > 0.

(14)

Theorem 1.4 (All-Real-s Nonlocal Fractional Commutator Sum Rules and Relativistic Unit
Bessel Bound). Let Ω ⊂ Rn be any bounded open set and let s ∈ (0, ∞) satisfy 2s + n > 2 (all
(α)
e s (Ω) for every
n ≥ 2, s > 0, and n = 1, s > 1/2). Set ajℓ := ⟨xα uj , uℓ ⟩L2 (Ω) . Then xα uj ∈ H
j ≥ 1 and 1 ≤ α ≤ n, and:
(a) (Exact first sum rule) For every j ≥ 1,
∞
X
ℓ=1

(s)

(s) 

λℓ − λj

n
X

(α)

|ajℓ |2 = s(2s + n − 2)

α=1

4

Z
Rn

|ξ|2s−2 |b
uj (ξ)|2 dξ.

(15)


(b) (Bessel second sum rule and relativistic unit bound) For every j ≥ 1 with |ξ|2s−1 u
bj ∈ L2 (Rn )
(automatic whenever 0 < s ≤ 1 and 4s + n > 2),
∞
X

(s)
(s) 2
λℓ − λj

ℓ=1

n
X

(α)
|ajℓ |2

2

Z

|ξ|4s−2 |b
uj (ξ)|2 dξ.

≤ 4s

(16)

Rn

α=1

At s = 1/2 in every dimension n ≥ 2, the exponent 4s − 2 vanishes identically, yielding the
scale-free unit Bessel bound
∞
X

(1/2)
(1/2) 2
λℓ
− λj

ℓ=1

n
X

(α)

|ajℓ |2 ≤ 1

(∀ j ≥ 1).

(17)

α=1

P
P
(s)
(s)
(s)
(α)
(c) (Fractional commutator energy bound) Defining Ik := 14 nα=1 ki,j=1 (λi − λj )2 |aij |2 ,
Z

(s)
(s)
2Ik ≤ s(2s + n − 2)
ΛFk (ξ) − Tk (ξ) |ξ|2s−2 dξ.
(18)
Rn

2

Two-Vector Contraction Inequality and Nonlocal Spherical
Envelope

The cornerstone of our nonlocal analysis is a sharp five-line operator inequality in an arbitrary
Hilbert space.
Lemma 2.1 (Sharp Two-Vector Hilbert Contraction Inequality). Let H be a Hilbert space, let
e = q + r ∈ H be a unit vector decomposed orthogonally (q ⊥ r) with ∥q∥2 = f ∈ (0, 1] and
∥r∥2 = 1 − f , and let K : H → H be a bounded self-adjoint operator with 0 ≤ K ≤ I. If
⟨(I − K)q, q⟩ ≤ δ for some δ ∈ [0, f ], then
s
⟨Ke, e⟩ ≥ Φ(f, δ) :=

p
f −δ−

1−f
δ
f

!2
.

(19)

+

Equality is attained in C2 whenever ⟨(I − K)q, q⟩ = δ ≤ f 2 . Moreover, Φ(f, δ) is nondecreasing in
f and nonincreasing in δ, and for every fixed θ ∈ (0, 1) the map f 7→ Φ(f, θf ) is globally C 1 and
convex on [0, 1].
≥ 1 − δ = Φ(1, δ). Assume
f√∈ (0, 1),
Proof. If f = 1, then r = 0 and ⟨Ke, e⟩ = 1 −
√ ⟨(I − K)q, q⟩ √
√
and set the orthonormal unit vectors u := q/ f and v := r/ 1 − f , so that e = f u + 1 − f v.
Put x := ⟨Ku, u⟩ ∈ [0, 1] and y := ⟨Kv, v⟩ ∈ [0, 1]. By hypothesis, x = 1 − ⟨(I − K)q, q⟩/f ≥
1 − δ/f =: x0 ∈ [0, 1]. Expanding ⟨Ke, e⟩ gives
p
⟨Ke, e⟩ = f x + (1 − f )y + 2 f (1 − f ) Re⟨Ku, v⟩.
p
√
Because K ≥ 0, Cauchy–Schwarz yields |⟨Ku, v⟩| ≤ ⟨Ku, u⟩⟨Kv, v⟩ = xy. Simultaneously,
because I − K ≥ 0pand ⟨u, v⟩ = 0, we have ⟨Ku, v⟩ = −⟨(I − K)u, v⟩, so Cauchy–Schwarz also
yields |⟨Ku, v⟩| ≤ (1 − x)(1 − y). Therefore
p
p

√
⟨Ke, e⟩ ≥ ψx (y) := f x + (1 − f )y − 2 f (1 − f ) min xy, (1 − x)(1 − y) .
p
√
Notice that xy = (1 − x)(1 − y) occurs at y = 1 − x (Lean: contraction cross symmetry).
Assume f + x > 1 (equivalently f x > (1 − f )(1 − x); Lean: contraction threshold
q equiv).
p
√
fx
′
For y ∈ [0, 1 − x], min = xy, and ψx (y) = (1 − f ) − f (1 − f )x/y < 0 because (1−f
)y ≥
q
fx
(1−f )(1−x) > 1; hence ψx is strictly decreasing on [0, 1 − x]. For y ∈ [1 − x, 1], min =
5


q
p
)(1−x)
(1 − x)(1 − y), and ψx′ (y) = (1 − f ) + f (1−f
> 0; hence ψx is strictly increasing on
1−y
[1 − x, 1]. Thus ψx (y) attains its unique global minimum on [0, 1] at y = 1 − x, giving
p
p
p
2
⟨Ke, e⟩ ≥ f x + (1 − f )(1 − x) − 2 f (1 − f )x(1 − x) =
f x − (1 − f )(1 − x) .
p
p
√
√
When f + x ≤ 1, ⟨Ke, e⟩ ≥ 0 = ( f x − (1 − f )(1 − x))2+ . Since x 7→ ( f x − (1 − f )(1 − x))+
2
is nondecreasing on [0, 1] and x ≥ x0 = 1 − δ/f , substituting
√ x0 yields (19). Sharpness in C
√
holds for the rank-one orthogonal projection K onto x0 u − 1 − x0 v. Monotonicity
in f and δ
q
√
1−f
follows immediately from f − δ increasing in f and decreasing in δ, while
f δ decreases in f
and increases in δ.
Finally, fix θ ∈ (0, 1). On [0, 1],
p
p
2
Φ(f, θf ) =
f (1 − θ) − (1 − f )θ +
(
0,
0 ≤ f ≤ θ,
p
p
=
(1 − θ)f + θ(1 − f ) − 2 θ(1 − θ) f (1 − f ), θ ≤ f ≤ 1.
p
On (θ, 1), the first two terms are
affine inpf , while f 7→
f (1 − f ) has second derivative
p
− 41 (f (1 − f ))−3/2 < 0; hence −2 θ(1 − θ) f (1 − f ) is strictly convex on (θ, 1). At f = θ+ ,
p
the derivative (1 − 2θ) − θ(1 − θ) √1−2θ = 0 matches the zero derivative on [0, θ). Therefore
θ(1−θ)

f 7→ Φ(f, θf ) is globally C 1 and convex on [0, 1].
Remark 2.2 (Strict Dominance Over Triangle Inequality). Applying the triangle
p inequality
1/2
1/2
1/2
directly to ∥(I−K) e∥ ≤ ∥(I−K) q∥+∥(I−K) r∥ gives only ⟨Ke, e⟩ ≥ (f −δ−2 δ(1 − f ))+ ,
4θ
which vanishes unless f > (1+θ)
2 at δ = θf . Lemma 2.1 exploits the exact orthogonality q ⊥ r to
stay strictly positive all the way down to f > θ, yielding a strict improvement across the entire range
θ < f < 1 (checked algebraically in Lean 4.36.0 as contraction linear dominates triangle
and adversarially across 200 random contractions in test 03).
Proof of Theorem 1.1. Part (a). Fix ξ ∈ Rn with η = ξ/Λ1/(2s) , and set Eξ (x) := (2π)−n/2 e−ix·ξ
P
e s (Ω) (extended by zero outside Ω). Define the unit vector e :=
and qξ := kj=1 u
bj (ξ)uj ∈ H
−1/2

−1/2

MΩ 1Ω Eξ ∈ L2 (Rn ), its orthogonal projection q := MΩ qξ onto span{u1 , . . . , uk } ⊂ L2 (Ω) ⊂
L2 (Rn ), and r := e − q ⊥ q. Then ∥q∥22 = MΩ−1 ∥qξ ∥22 = f (η) and ∥r∥22 = 1 − f (η). Let K :
L2 (Rn ) → L2 (Rn ) be the Fourier multiplier with symbol Kθ (ζ/Λ1/(2s) ) = 1 − θ|ζ|2s /Λ + ∈ [0, 1],
so 0 ≤ K ≤ I and 1 − Kθ (ζ/Λ1/(2s) ) = min(1, θ|ζ|2s /Λ) ≤ θ|ζ|2s /Λ. By Plancherel’s theorem,
Z
θ
θ
⟨(I − K)q, q⟩L2 (Rn ) ≤
|ζ|2s |b
qξ (ζ)|2 dζ =
Qs (qξ , qξ ) = θτ (η).
ΛMΩ Rn
ΛMΩ
−n/2 1
\
c
On the other hand, since 1
Ω Eξ (ζ) = (2π)
Ω (ζ − ξ), Plancherel’s theorem evaluates

⟨Ke, e⟩L2 (Rn ) =

1
MΩ


Z
Kθ
Rn

ζ
Λ1/(2s)


2
|1c
Ω (ζ − ξ)|
dζ =
n
(2π)

Z
Kθ (η − ζ̃) µΩ (ζ̃) dζ̃ = (Kθ ∗ µΩ )(η),
Rn

using µΩ (−ζ̃) = µΩ (ζ̃) because 1Ω is real-valued. Applying Lemma 2.1 with δ = min(f (η), θτ (η))
proves (6).
Part (b). Fix r > 0 (u = r2s ) and any ρ > 0 with θ := ρ2s /u ∈ (0, 1). Since τ (η) ≤ f (η)
and Φ is nonincreasing in its second argument, (6) implies Φ(f (rω), θf (rω)) ≤ (Kθ ∗ µΩ )(rω) for
every ω ∈ S n−1 . Averaging over ω ∈ S n−1 and applying Jensen’s inequality to the convex map
f 7→ Φ(f, θf ) gives

Z 
Z


1
2s
¯
¯
Φ f (r), θf (r) ≤
1 − θ|rω − ζ| + dσ(ω) µΩ (ζ) dζ.
|S n−1 | S n−1
Rn
6


By rotational invariance of S n−1 , the inner spherical average
depends only on t := θ1/(2s) |ζ| ≥ 0
R
and equals K n,s (θ1/(2s) r, t) = K n,s (ρ, t) ≤ Kn,s (ρ). Since Rn µΩ = 1, we obtain Φ(f¯(r), θf¯(r)) ≤
Kn,s (ρ) =: κ. Writing f¯(r) = sin2 γ, θ = sin2 ψ, and κ = sin2 α (γ, ψ, α ∈ [0, π/2]), we have
Φ(f¯(r), θf¯(r)) = sin2 (γ − ψ)+ ≤ sin2 α, which whenever ψ + α < π/2 (equivalently θ + κ < 1)
implies γ ≤ ψ + α and hence
p
p
2
f¯(r) = sin2 γ ≤ sin2 (ψ + α) =
θ(1 − κ) + (1 − θ)κ = B(θ, κ)
(algebraic core formalized in Lean 4.36.0 as brahmagupta angle inversion). Taking the infimum
over all ρ > 0 with ρ2s /u + Kn,s (ρ) < 1 proves (8).
Part (c). We treat s ≥ 1/2 and s ∈ (0, 1/2) separately.
 If s ≥ 1/2 (and any n ≥ 1), set ρ := 1/2. For every ω ∈ S n−1 and t ≥ 0, pairing ω with
−ω gives | 12 ω − te1 | + | − 12 ω − te1 | ≥ |ω| = 1 by the triangle inequality.
 If at most one of
| ± 12 ω − te1 | is < 1, then 12 (1 − | 12 ω − te1 |2s )+ + (1 − | − 12 ω − te1 |2s )+ ≤ 12 ≤ 1 − 2−2s (as
2s ≥ 1). If both are < 1, convexity of x 7→ x2s (2s ≥ 1) yields


1 1
| 2 ω − te1 |2s + | − 21 ω − te1 |2s ≥
2

| 12 ω − te1 | + | − 21 ω − te1 |
2

!2s
≥ 2−2s ,

so the pair average is again ≤ 1 − 2−2s . Averaging over S n−1 proves Kn,s (1/2) ≤ 1 − 2−2s
−2s
(with equality at t = 0). Hence 2 u + Kn,s (1/2) ≤ 1 − 2−2s (1 − 1/u) < 1 for every u > 1
(Lean: antipodal threshold strict), yielding En,s (u) ≤ B(2−2s /u, 1 − 2−2s ) < 1.
 If s ∈ (0, 1/2) and n ≥ 2 (so 2s + n > 2), then for ρ ∈ (0, 1) and t ∈ [0, 1 − ρ], |ρω − te1 | ≤
ρ + t ≤ 1 on S n−1 , so K n,s (ρ, t) = 1 − ρ2s M (t/ρ), where M (x) := avgω∈S n−1 |xω − e1 |2s is
the spherical mean of y 7→ |y|2s over ∂Bx (e1 ). Because ∆y (|y|2s ) = 2s(2s + n − 2)|y|2s−2 > 0
on Rn \ {0} and |y|2s−2 ∈ L1loc (Rn ) for 2s + n > 2, y 7→ |y|R2s is strictly subharmonic on
d
M (x) = |S n−11|xn−1 Bx (e1 ) ∆(|y|2s ) dy > 0 implies
Rn , so Green’s spherical-mean formula dx
M (x) ≥ M (0) = 1 for all x ≥ 0, and hence

K n,s (ρ, t) = 1 − ρ2s M (t/ρ) ≤ 1 − ρ2s

(∀ 2s + n > 2, ∀ ρ ∈ (0, 1), ∀ t ∈ [0, 1 − ρ]). (20)

(Note that (20) also holds for all s ≥ 1/2 and n ≥ 2.) On the remaining strip t ∈ [1 − ρ, 1 + ρ],
every ω ∈ S n−1 satisfies |ρω − te1 | ≥ 1 − 2ρ, so K n,s (ρ, t) ≤ 1 − (1 − 2ρ)2s whenever
ρ < 1/2 (and 0 for t ≥ 1 + ρ). Because 0 < 2s < 1, we have (1 − 2ρ)2s > 1 − 2ρ

1
for every ρ ∈ (0, 1/2); choosing any ρ ∈ 0, min( 12 , 2− 1−2s ) gives ρ2s ≥ 2ρ and thus
ρ2s + (1 − 2ρ)2s > 1 + ρ2s − 2ρ ≥ 1, i.e., 1 − (1 − 2ρ)2s < 1 − ρ2s . Therefore Kn,s (ρ) = 1 − ρ2s
identically, and ρ2s /u + Kn,s (ρ) < 1 yields En,s (u) ≤ B(ρ2s /u, 1 − ρ2s ) < 1 for every u > 1.
Finally, for n ≥ 2 and ρ ≥ 2, the integrand (1 − |ρω − te1 |2s )+ ≤ 1{|ρω−te1 |≤1} vanishes unless
π
. Hence
the polar angle ϕ between ω and e1 satisfies ρ sin ϕ ≤ 1, i.e., ϕ ≤ arcsin(1/ρ) ≤ 2ρ
R π/(2ρ) n−2
sin
ϕ dϕ
Kn,s (ρ) ≤ 0R π n−2
≤ cn ρ−(n−1)
ϕ dϕ
0 sin

(∀ ρ ≥ 2).

n−1
Choosing ρ := u1/(n−1+2s) (so ρ2s /u = ρ−(n−1) = u−γ with γ := n−1+2s
) for large u yields
−γ
−γ
−γ
En,s (u) ≤ B(u , cn u ) ≤ Cn,s u → 0. In n = 1, for all ρ ≥ 1, the intervals [ρ − 1, ρ + 1]
and [−ρ − 1, −ρ + 1] overlap at most at 0, so K1,s (ρ) = 12 for all ρ ≥ 1; letting u → ∞ at ρ = 1
p
gives E1,s (u) ≤ B(1/u, 1/2) = 12 + (1/u)(1 − 1/u) → 1/2, while 12 ≤ K1,s (ρ) for all ρ ≥ 1 shows
E1,s (u) → 1/2.

7


3

n
Universal Breaking of n+2s
and Closed-Form Relativistic Bounds

For any pointwise spherical upper envelope 0 ≤ f¯(u1/(2s) ) ≤ E(u) ≤ 1 (u = |ξ|2s /Λ), setting
(s)
R∞
R∞
m
(s)
S := (W /Λ)q = q
f¯(u1/(2s) )uq−1 du and noting q
u f¯(u1/(2s) )uq−1 du = k S ≤ S, we
k

0

Λ

0

have for every a > 1:
Z ∞
(a − 1)S ≤ q

(a − u)f¯(u1/(2s) ) uq−1 du ≤ q

0

Z a

(a − u)E(u) uq−1 du =: J(a),

(21)

0

1/q (s)
(s)
whence λk (Ω) ≥ (a − 1)/J(a)
Wk (Ω). At the classical choice E(u) ≡ 1 and acl := (q + 1)/q,
q+1
q
n
Jcl (acl ) = acl /(q + 1) recovers q+1 = n+2s
. Consequently, any envelope E(u) that is strictly less
than 1 on a set of positive measure inside (1, acl ) immediately yields J(acl ) < Jcl (acl ) and hence
n
strictly beats n+2s
.
Proof of Theorem 1.2. Part (a). We divide (n, s) ∈ N × (0, ∞) into three exhaustive cases:
 Case 1 (n ≥ 1 and s ≥ 1/2) and Case 2 (n ≥ 2 and s ∈ (0, 1/2)): By Theorem 1.1(c) (using
the antipodal bound Kn,s (1/2) ≤ 1 − 2−2s for s ≥ 1/2, and subharmonicity plus 2s < 1
for n ≥ 2, s ∈ (0, 1/2)), En,s (u) < 1 strictly for every u > 1. Inserting this into (21) at
n
a = acl = (q + 1)/q > 1 yields J(acl ) < Jcl (acl ) and hence strictly surpasses n+2s
.
 Case 3 (n = 1 and s ∈ (0, 1/2) — global-in-µΩ convolution duality): Put q = 1/(2s) > 1,
1/(2s)
acl = (q + 1)/q = 1 + 2s, R := acl
> 1, and θ := 1/acl = q/(q + 1) ∈ (1/2, 1), so
RR
Kθ (η) = (1 − θ|η|2s )+ is supported on [−R, R] with −R Kθ = 2R/(q + 1) = (1 − θ)|BR |. Fix
r1 := R/2 and define the nonnegative radial test weight φε (η) := 1[−R,R] (η) + ε 1r1 ≤|η|≤R (η)
for ε > 0. By Theorem 1.1(a) and Fubini’s theorem, for every λ > 0,
Z
Z

λ φε (η) Φ f (η), θf (η) dη ≤ λ sup Kθ (η − ζ) φε (η) dη = λM (ε).
(22)
ζ∈R

R

R

R
We claim that for sufficiently small ε > 0, M (ε) < (1 − θ) R φε (η) dη strictly! Indeed, define
RR
R
Ψ0 (ζ) := −R Kθ (η − ζ) dη and Ψ1 (ζ) := r1 ≤|η|≤R Kθ (η − ζ) dη, so M (ε) = supζ≥0 (Ψ0 (ζ) +
εΨ1 (ζ)). At ζ = 0, Ψ0 (0) = (1 − θ)(2R), while since Kθ is strictly decreasing on [0, R],
its average on [r1 , R] is strictly smaller than its average 1 − θ on [0, R], giving δ0 :=
(1 − θ)(2R − 2r1 ) − Ψ1 (0) > 0. By continuity of Ψ1 , there exists η0 > 0 such that
Ψ1 (ζ) ≤ (1 − θ)(2R − 2r1R) − δ0 /2 for all |ζ| ≤ η0 ; since Ψ0 (ζ) ≤ Ψ0 (0) everywhere, we obtain
Ψ0 (ζ) + εΨ1 (ζ) ≤ (1 − θ) φε − εδ0 /2 on |ζ| ≤ η0 . On the compact complement |ζ| ∈ [η0 , 2R],
Ψ0 (ζ) < Ψ0 (0) strictly (because supp(Kθ (· − ζ)) = [ζ − R, ζ + R] shifts outside [−R, R]),
∆0
so ∆0 := Ψ0 (0) − sup|ζ|≥η0 Ψ0 (ζ) > 0. Choosing ε ∈ (0, 2(2R)
) ensures that on |ζ| ≥ η0 ,
R
R
Ψ0 (ζ)+εΨ1 (ζ) ≤ Ψ0 (0)−∆0 +ε(2R) < Ψ0 (0) < (1−θ) φε . Hence M (ε) ≤ (1−θ) φε −γ0
with γ0 > 0 depending only on s.

γ0
Finally, set σ := min R4 , 4(1−θ)(1+ε)
> 0 and replace φε by its interior truncation φ̃(η) :=
R
φε (η)1|η|≤R−σ . RBecause 0 ≤ φ̃ ≤ φε andRKθ ≥ 0, we have M̃ := supζ R Kθ (η − ζ)φ̃(η) dη ≤
M (ε) ≤ (1 − θ) R φε − γ0 , while (1 − θ) R (φε − φ̃) = (1 − θ)(1 + ε)(2σ) ≤ γ0 /2; subtracting
R
yields (1−θ) R φ̃−M̃ ≥ γ0 /2 explicitly. On |η| ≤ R−σ, A(η) := acl −|η|2s ≥ acl −(R−σ)2s =:
R
(s)
Amin > 0. Recall that in dimension n = 1 (ω1 = 2), S = (Wk /Λ)q = 12 R f (η) dη, so
R
RR
(acl − 1)S ≤ 21 R (acl − |η|2s )f (η) dη with Jcl (acl ) = 12 −R A(η) dη. Adding 12 times (22)
(with φ̃ in place of φε ) gives
(acl − 1)S ≤

1
2

Z R


λ
max A(η)f − λφ̃(η)Φ(f, θf ) dη + M̃ .
2
f
∈[0,1]
−R

8


Writing f = sin2 γ and θ = sin2 ψ (γ ∈ [ψ, π/2]) gives Af − ϕΦ(f, θf
) = A sin2 γ − ϕ sin2 (γ −
p
A−ϕ
A−ϕ
ψ) = 2 + 12 [(ϕ cos 2ψ − A) cos 2γ + (ϕ sin 2ψ) sin 2γ] ≤ 2 + 12 A2 − 2Aϕ(1 − 2θ) + ϕ2 .
For 0 ≤ ϕ = λφ̃(η) ≤ Amin /2 (noting also that on [0, θ], Af ≤ Aθ < A − (1 − θ)ϕ),
p
2θ(1−θ)ϕ2
the elementary bound (A − ϕ(1 − 2θ))2 + 4θ(1 − θ)ϕ2 ≤ A − ϕ(1 − 2θ) + A−ϕ(1−2θ)
≤
2
A − ϕ(1 − 2θ) + 4θ(1−θ)
Amin ϕ yields


2θ(1 − θ) 2
ϕ .
max Af − ϕΦ(f, θf ) ≤ A − (1 − θ)ϕ +
Amin
f ∈[0,1]
Integrating over [−R, R] and multiplying by 21 gives
1
(acl − 1)S ≤
2

Z R

λ
A(η) dη −
2
−R


Z
γ0
(1 − θ) φ̃ − M̃ + Cλ2 ≤ Jcl (acl ) −
λ + Cλ2 .
4
R

γ0 
Amin
> 0 strictly lowers the right-hand side below Jcl (acl ), proving
Choosing λ := min 2(1+ε)
, 8C
1
NL
c1,s > 1+2s for every s ∈ (0, 1/2).

Part (b) (Closed-form relativistic s = 1/2 proofs in n = 1, 2, 3).
 Dimension n = 1, s = 1/2 (q = 1): By Case 1 above at ρ = 1/2, K1,1/2 (1/2) = 1/2 exactly,
giving for all u ≥ 1 the explicit envelope
√


1
1 1
2u − 1
¯
,
= +
.
f (u) ≤ B
2u 2
2
2u
√
√
Substituting w = 2u − 1 (u = (w2 + 1)/2, du = w dw, W := 2a − 1) into (21) and
applying the partial-fraction identity (W 2 − w2 )w2 = ((W 2 + 1) − w2 )(w2 + 1) − (W 2 + 1)
(Lean: integral 1d half partial fraction) integrates in closed form:


1
(a − 1)2
J(a) = a −
+
2
4


1
W3 − 1
π
2
2
.
+
(W + 1)(W − 1) −
− (W + 1) arctan W −
2
3
4

Evaluating at a = 2 (W =

√
√
√
3, arctan 3 − π/4 = π/12) yields J(2) = 74 + 9 3−11−π
=
6

√
18 3−1−2π
, proving (10) (c = 0.50222382 . . . > 1/2).
12

Evaluating at the rational point

a = 20227/10000 in C01 gives c ≥ 0.50228154.
 Dimension n = 2, s = 1/2 (q = 2): Set ρ = 3/4. On t ∈ [0, 1/4], g(t) := K 2,1/2 (3/4, t) =
p
R
1 π
ρ2 + t2 − 2ρt cos ϕ) dϕ is strictly subharmonic-opposite: by (20) (or directly
π 0 (1 −
Rπ
2 sin2 ϕ
g ′′ (t) = − π1 0 (ρ2 +t2ρ−2ρt
dϕ < 0 and g ′ (0) = 0), g(t) ≤ g(0) = 1/4 on [0, 1/4].
cos ϕ)3/2 p
On t ∈ [1/4, 7/4], since ϕ 7→ (1 − ρ2 + t2 − 2ρt cos ϕ)+ is nonincreasing on [0, π], certificate C02 rigorously encloses K 2,1/2 (3/4, t) ≤ 0.249875 < 1/4 across [1/4, 7/4], confirming
K2,1/2 (3/4) = 1/4. Therefore, for all u ≥ 1,

r

3
1
1
3
3
3
f¯(u) ≤ B
,
= +
+
u− .
4u 4
4 8u 4u
4
p
Ra
Inserting this into J(a) = a − 23 + 2 1 (a − u)u f¯(u) du and substituting w = u − 3/4
(u = w2 + 3/4, du = 2w dw) gives a pure polynomial antiderivative. At a = 3/2 (w runs from
√
R 3/2
1/2 to 3/2), the rational part evaluates to (3/2 − 2/3) + 2 1 (3/2 − u)(u/4 + 3/8) du =


9


5
1
6 + 6

√
√
 3
5  3/2
3−6
= 1 exactly, and the radical part evaluates to 3 w4 − w5 1/2 = 9 80
, yielding
√

3
and hence (11):
J(3/2) = 74+9
80
s
s
(1/2)
λk (Ω)
1/2
40
2
√
√ = 0.66819614 . . . > ,
≥
=
(1/2)
3
(74 + 9 3)/80
74 + 9 3
Wk
(Ω)
√
40√
4
>
where 74+9
is
equivalent
to
16
>
9
3, i.e., 256 > 243 (Lean: closed form 2d half
9
3
reduction). At a = 151/100, C02 gives 0.66823614.
p
 Dimension n = 3, s = 1/2 (q = 3): On S 2 , substituting d = ρ2 + t2 − 2ρt cos ϕ (d dd =
−ρt d(cos ϕ)) yields the exact polynomial formula

K 3,1/2 (ρ, t) =

1
2ρt

Z min(1,ρ+t)
(1 − d) d dd =
min(1,|ρ−t|)


min(1,ρ+t)
1 d2 d3
−
.
2ρt 2
3 min(1,|ρ−t|)

(23)

For ρ ∈ (1/2, 1):
2

t
≤ 1 − ρ (Lean:
1. On t ∈ [0, 1 − ρ], (23) simplifies identically to K 3,1/2 (ρ, t) = 1 − ρ − 3ρ
kernel 3d small t identity, kernel 3d small t bound).
2

(1+2a)
1
2. On t ∈ [ρ, 1 + ρ], setting a = t − ρ ∈ [0, 1] gives K 3,1/2 (ρ, t) = (1−a)
≤ 12ρ
2 . At
12ρ(ρ+a)
3
1
400
ρ = 17/20, 12(17/20)2 = 3468 < 20 (Lean: kernel 3d rho 17 20 large t).
2

(1+2a)
3. On t ∈ [1 − ρ, ρ], setting a = ρ − t ∈ [0, 2ρ − 1] gives K 3,1/2 (ρ, t) = (1−a)
12ρ(ρ−a) . At
ρ = 17/20 (0 ≤ a ≤ 7/10), the exact cubic sum-of-squares identity (formalized in
Lean 4.36.0 as kernel 3d rho 17 20 exact sos) reads

612(17 − 20a) − 8000(1 − a)2 (1 + 2a) = 108 + 8(7 − 10a) 2(10a − 4)2 + 9 ≥ 108 > 0,

proving K 3,1/2 (17/20, t) < 3/20 on [3/20, 17/20] completely without computers!
17 3
3
119
Thus K3,1/2 (17/20) = 3/20 identically. Plugging f¯(u) ≤ B( 20u
+ 200u
+
, 20 ) = 20
√ q
p
R
a
17 15
17
u − 20
into J(a) = a− 34 +3 1 (a−u)u2 f¯(u) du via w = u − 17/20 yields a pure alge100u
braic antiderivative; evaluating at a = 67/50 (C02) proves (12) (c ≥ 0.75107664 > 3/4; at a =
d (1−a)2 (1+2a)
4/3, c ≥ 0.75105287). Similarly, for every ρ ≥ 1 (and indeed all ρ > 5/6), da
=
ρ−a
1−a
2
∗
(4a − (6ρ − 1)a + 1) (Lean: kernel 3d deriv numerator) has unique root a (ρ) =
(ρ−a)2 √
6ρ−1− (6ρ−1)2 −16
(giving exact rational K3,1/2 (1) = 3/32 at a∗ (1) = 1/4, Lean: kernel 3d
8
at 1 exact 3 32 universal); combining ρ ∈ {17/20, 87/100, 9/10, 19/20, 1, 11/10} in C02
yields cNL
3,1/2 ≥ 0.75115551.

Part (c) (Sub-critical s = 1/4 and s = 3/4). At n = 1, s = 1/4 (q = 2, 2s + n = 3/2 < 2),
we evaluate K1,1/4 (1/2) = 1/2 in two lines: for t ≥ 1/2, |1/2 + t| ≥ 1 so the second term vanishes
p
p
and the
average
is
≤
1/2
(attained
at
t
=
1/2);
for
t
∈
[0,
1/2],
(
1/2
−
t
+
1/2 + t)2 =
p
p
p
1 + 2 1/4 − t2 ≥ 1 (Lean: kernel 1d s14 product nonneg), so 1 − 21 ( 1/2 − t + 1/2 + t) ≤
√
√
1/2. Since ρ2s = 1/ 2, we obtain E1,1/4 (u) ≤ B( √12u , 12 ) < 1 for all u > 2 < 3/2 = acl
(Lean: s14 1d threshold below classical), and C03 certifies cNL
1,1/4 ≥ 0.66666711 > 2/3. For


2
1 d
2 5/2 min(1,ρ+t)
n = 3, s = 1/4, exact S 2 integration gives K 3,1/4 (ρ, t) = 2ρt
−
d
; on [0, 1 − ρ],
2
5
min(1,|ρ−t|)
(20) gives K 3,1/4 (ρ, t) ≤ 1 − ρ1/2 (indeed directly by convexity of x 7→ x3/2 ), and enclosing
NL
t ∈ [1 − ρ, 1 + ρ] in C03 certifies cNL
3,1/4 ≥ 0.85747447 > 6/7 (and c2,1/4 ≥ 0.80029523 > 4/5 in 2D).
The s = 3/4 bounds across n = 1, 2, 3, 4 are certified directly from the antipodal bound of Part (a)
in C01.

10


(s)

(s)

Table 1: Certified universal individual Weyl prefactors λk (Ω)/Wk (Ω) in the genuinely nonlocal
regime s ∈ (0, 1) (Theorem 1.2, certificates C01–C03), strictly surpassing the classical Berezin–Li–
n
Yau / Yolcu–Yolcu constant n+2s
across all finite-measure open sets Ω ⊂ Rn .
(n, s)

n
q = 2s

n
Classical n+2s

Certified cNL
n,s

Method / Closed Form
√
Exact K1,1/4 (1/2) = 1/2, 2 < 3/2
Spherical envelope (ρ ∈ {3/5, 4/5})
Exact S 2 kernel (ρ ∈ {13/20, 17/20})

Gain ∆c
−7

Cert.

+4.49 × 10
+2.95 × 10−4
+3.32 × 10−4

C03
C03
C03

(1, 1/4)
(2, 1/4)
(3, 1/4)

2
4
6

0.66666667 (2/3)
0.80000000 (4/5)
0.85714286 (6/7)

0.66666711
0.80029523
0.85747447

(1, 1/2)

1

0.50000000 (1/2)

Exact computer-free K1,1/2 (1/2) = 1/2

+2.28 × 10−3

C01

(2, 1/2)

2

0.66666667 (2/3)

12
0.50228154 ( 18√3−1−2π
= 0.50222382)
q
40√
0.66823614 ( 74+9
= 0.66819614)
3

Exact K2,1/2 (3/4) = 1/4, 256 > 243

+1.57 × 10−3

C02

(3, 1/2)
(4, 1/2)

3
4

0.75000000 (3/4)
0.80000000 (4/5)

0.75115551 (alg. 0.75107664)
0.80012221

Exact SOS K3,1/2 (17/20) = 3/20 + multi-ρ
Elementary antipodal K4,1/2 (1/2) ≤ 1/2

+1.16 × 10−3
+1.22 × 10−4

C02
C01

(1, 3/4)
(2, 3/4)
(3, 3/4)
(4, 3/4)

2/3
4/3
2
8/3

0.40000000 (2/5)
0.57142857 (4/7)
0.66666667 (2/3)
0.72727273 (8/11)

0.40243134
0.57221110
0.66698717
0.72744446

Elementary antipodal K1,3/4 (1/2) ≤ 1 − 2−3/2
Elementary antipodal K2,3/4 (1/2) ≤ 1 − 2−3/2
Elementary antipodal K3,3/4 (1/2) ≤ 1 − 2−3/2
Elementary antipodal K4,3/4 (1/2) ≤ 1 − 2−3/2

+2.43 × 10−3
+7.83 × 10−4
+3.21 × 10−4
+1.72 × 10−4

C01
C01
C01
C01

4

All Real s > 1: Hölder-Interpolation Envelope and PowerLifting Dichotomy

e s (Ω) embeds continuously into the local Sobolev space
For real orders s > 1, the function space H
H0m (Ω) with m := ⌊s⌋ ≥ 1, enabling a clean synthesis of local integration by parts and Fourier
Hölder interpolation.
P
e s (Ω) ⊂ H m (Ω)
Proof of Theorem 1.3. Part (a). Fix ξ ∈ Rn \ {0} and let qξ = kj=1 u
bj (ξ)uj ∈ H
0
2
2
(m = ⌊s⌋ ≥ 1). Bessel’s inequality gives Fk (ξ) = ∥qξ ∥2 ≤ ∥Eξ ∥L2 (Ω) = MΩ . Define the local m-th
order differential operator Dm := (−∆)m/2 if m is even and Dm := ∇(−∆)(m−1)/2 if m is odd,
with unit-modulus plane-wave field Φξ := Eξ (even m) or Φξ := −i(ξ/|ξ|)Eξ (odd m). Because
qξ ∈ H0m (Ω) (the closure of Cc∞ (Ω) in H m (Rn )), integrating by parts m times produces zero
boundary terms and Cauchy–Schwarz gives
p
|ξ|m Fk (ξ) = ⟨Dm qξ , Φξ ⟩L2 (Ω) ≤ ∥Dm qξ ∥L2 (Ω) MΩ .
Applying Plancherel and Hölder with exponents (s/m, s/(s − m)) (β := m/s ∈ (1/2, 1], Lean:
holder beta range),
Z
2
|η|2m |b
qξ (η)|2 dη
∥Dm qξ ∥L2 (Ω) =
Rn

Z

2s

≤

2

β Z

|η| |b
qξ (η)| dη
Rn

2

|b
qξ (η)| dη

1−β

≤ Λβ Fk (ξ).

Rn

Substituting this into |ξ|2m Fk (ξ)2 ≤ ∥Dm qξ ∥22 MΩ and dividing by Fk (ξ) gives Fk (ξ) ≤ MΩ Λβ /|ξ|2m =
MΩ u−β , proving part (a).
Part (b). Inserting E(u) = min(1, u−β ) into (21) splits (0, a) at u = 1:
Z 1
Jq,β (a) = q
0

(a−u)uq−1 du+q

Z a

(a−u)uq−β−1 du = a−

1


q
+q a T (q−β, a)−T (q−β +1, a) .
q+1

Since u−β < 1 strictly on (1, a), Jq,β (acl ) < Jcl (acl ), proving (13).
Part (c). Fix n ≥ 1 and let s → ∞, so q = n/(2s) → 0+ and β = ⌊s⌋/s = 1 − O(q) → 1− .
Note that for every s > 1, β ≤ 1, so u−β ≥ u−1 on u ≥ 1, whence Jq,β (a) ≥ Jq,1 (a) and cHöl (q, β) ≤
cHöl (q, 1); it is shown directly (for q < 1/3, setting y = aq > 1) that lim supq→0+ cHöl (q, 1) ≤ e−1 .
For the matching lower bound, take s > max(n, 4) so that q < 1/2 and 1 − β < 1/s = 2q/n, hence
p1 := β − q > 0 and p2 := 1 + q − β > 0 with p2 ≤ q + 2q/n = (1 + 2/n)q. Choose as := e1/q (so

11


aqs = e and aps 2 ≤ e1+2/n ). Direct calculation gives


q
q
q
a1+q−β
−1
Jq,β (as ) = as −
+
as 1 − a−(β−q)
−
s
s
q+1 β−q
1+q−β


β
= as
.
+ O a−(β−q)
s
β−q
Since aβ−q
= e(β−q)/q = eΩ(1/q) grows faster than every power of 1/q, we obtain
s


as − 1
q
1 + O(e−1/(2q) ) ,
= 1−
Jq,β (as )
β
and raising to the (1/q)-th power yields (as − 1)/Jq,β (as )
because β → 1 as s → ∞. This proves (14).

1/q

= (1 − q/β)1/q (1 + o(1)) → e−1

Proposition 4.1 (Fractional Min–Max Power-Lifting Dichotomy). Let Ω ⊂ Rn (n ≥ 1) be any
open set of finite positive measure and let k ≥ 1.
(s)

(i) (Upward lifting for s ≥ m ∈ N) For every integer m ≥ 1 and every real s ≥ m, λk (Ω) ≥
s/m
(m)
λk (Ω)
.
s
(s)
(1)
(ii) (Reversal for nonlocal s ∈ (0, 1)) For every real s ∈ (0, 1), λk (Ω) ≤ λk (Ω) .
e max(s,m) (Ω) with ∥u∥2 = 1, |b
Proof. For any u ∈ H
u(ξ)|2 dξ is a probability measure on Rn . For
s/m
s ≥ m, t 7→ t
is convex on [0, ∞), so Jensen’s inequality gives Qs (u, u) ≥ Qm (u, u)s/m ; since
e s (Ω) ⊂ H
e m (Ω) = H m (Ω), the Courant–Fischer min–max principle immediately yields λ(s) (Ω) ≥
H
0
k
(m)
(λk (Ω))s/m . Conversely, for s ∈ (0, 1), t 7→ ts is concave on [0, ∞), so Qs (u, u) ≤ Q1 (u, u)s for
e s (Ω) to the smaller space H 1 (Ω)
e s (Ω), and restricting the min–max over H
all u ∈ H01 (Ω) ⊂ H
0
(s)
(1)
gives λk (Ω) ≤ (λk (Ω))s .
Remark 4.2 (Interaction with Integer-Order Bounds for s > 1). Theorem 1.3 provides a
completely self-contained universal lower bound for every n ≥ 1 and every real s > 1 without
invoking any external integer-order estimates. Whenever an improved integer-order bound
(m)
(m)
λk (Ω) ≥ Cn,m Wk (Ω) is available for m = ⌊s⌋ (for instance, the planar bounds of [6]),
(s)
s/m
(s)
Proposition 4.1(i) permits upward lifting to λk (Ω) ≥ Cn,m Wk (Ω) (illustrated in Figure 1(c)
for comparison). By Proposition 4.1(ii), no such lifting exists for s ∈ (0, 1), highlighting why
Theorem 1.2 is structurally essential in the nonlocal regime.

5

All-Real-s Nonlocal Fractional Commutator Sum Rules

We now prove Theorem 1.4, extending the classical coordinate commutator sum rules [1, 9, 12] to
arbitrary real fractional orders s > 0 with 2s + n > 2 and establishing the scale-free s = 1/2 unit
Bessel bound.
e s (Ω)). Because Ω is bounded, choose a
Proof of Theorem 1.4. Domain invariance (xα uj ∈ H
∞
n
smooth cutoff χ ∈ Cc (R ) with χ ≡ 1 on a neighborhood of Ω, and set ψα (x) := χ(x)xα ∈ S(Rn ).
−n/2 ψ
d
cα ∗ vb. By Peetre’s inequality
For every v ∈ Cc∞ (Ω), xα v = ψα v ∈ Cc∞ (Ω) and ψ
α v = (2π)
s
s
s
s
⟨ξ⟩ ≤ 2 (⟨ξ − η⟩ + ⟨η⟩ ) and Young’s convolution inequality,


cα ∥L1 ∥v∥L2 + ∥ψ
cα ∥L1 ∥v∥H s (Rn ) ≤ CΩ,s ∥v∥H s (Rn ) .
∥ψα v∥H s (Rn ) ≤ 2s (2π)−n/2 ∥⟨·⟩s ψ
e s (Ω), multiplication by xα is a bounded operator on H
e s (Ω); in particular
By density of Cc∞ (Ω) in H
e s (Ω) for every eigenfunction uj .
xα uj , x2α uj ∈ H
12


Table 2: Certified universal individual Weyl prefactors for real fractional orders s > 1 via the
Local Hölder-Interpolation Envelope (Theorem 1.3, certificate C04), illustrating large closed-form
n
gains over n+2s
and convergence to e−1 = 0.367879 . . . as s → ∞.
(n, s)

m = ⌊s⌋, β = m/s

n
q = 2s

n
Classical n+2s

Rational a

Cert. cHöl (q, β) (C04)

Rel. Gain

(1, 5/4)
(1, 3/2)
(1, 7/4)
(1, 5/2)
(1, 7/2)

1, 4/5
1, 2/3
1, 4/7
2, 4/5
3, 6/7

2/5
1/3
2/7
1/5
1/7

0.285714 (2/7)
0.250000 (1/4)
0.222222 (2/9)
0.166667 (1/6)
0.125000 (1/8)

113/20
183/25
179/20
321/10
121

0.363494
0.320508
0.285057
0.291483
0.295633

+27.22%
+28.20%
+28.28%
+74.89%
+136.51%

(2, 5/4)
(2, 3/2)
(2, 7/4)
(2, 5/2)
(2, 7/2)
(2, 201/2)

1, 4/5
1, 2/3
1, 4/7
2, 4/5
3, 6/7
100, 200/201

4/5
2/3
4/7
2/5
2/7
2/201

0.444444 (4/9)
0.400000 (2/5)
0.363636 (4/11)
0.285714 (2/7)
0.222222 (2/9)
0.009852

14/5
327/100
94/25
113/20
25/2
1043

0.483003
0.437396
0.399142
0.363494
0.332589
0.364197 → e−1

+8.68%
+9.35%
+9.76%
+27.22%
+49.67%
+3596.6%

(3, 3/2)
(3, 5/2)
(3, 7/2)
(4, 3/2)
(4, 5/2)

1, 2/3
2, 4/5
3, 6/7
1, 2/3
2, 4/5

1
3/5
3/7
4/3
4/5

0.500000 (1/2)
0.375000 (3/8)
0.300000 (3/10)
0.571429 (4/7)
0.444444 (4/9)

233/100
373/100
119/20
97/50
14/5

0.523603
0.427570
0.379097
0.587641
0.483003

+4.72%
+14.02%
+26.37%
+2.84%
+8.68%

e s (Ω) in the eigenbasis {uℓ } gives
Part (a). Expanding xα uj ∈ H
∞
X

(s)

(s) 

λℓ − λj

(α)

(s)

|ajℓ |2 = Qs (xα uj , xα uj ) − λj ∥xα uj ∥2L2 = Qs (xα uj , xα uj ) − Qs (uj , x2α uj ),

ℓ=1

e s (Ω) and uj is an eigenfunction of (−∆)s . Because uj is compactly supported,
since x2α uj ∈ H
Ω
∞
n
2
[
2
u
bj ∈ C (R ) with x[
bj and x uj = −∂ u
bj . By Plancherel and the pointwise identity
α uj = i∂ξ u
α

α

ξα

|∂ξα ϕ|2 + Re(ϕ ∂ξ2α ϕ) = 12 ∂ξ2α (|ϕ|2 ),
n
X

Qs (xα uj , xα uj ) − Qs (uj , x2α uj )

α=1


1
=
2

Z


|ξ|2s ∆ξ |b
uj (ξ)|2 dξ.

Rn

Integrating by parts twice with smooth cutoffs ηε,R (ξ) := (1 − χ(ξ/ε))χ(ξ/R) (ε → 0+ , R → ∞) is
justified because |ξ|2s−2 ∈ L1loc (Rn ) whenever 2s + n > 2 (Lean: fractional radial laplacian
coeff pos, fractional radial laplacian coeff 1d pos) and |ξ|2s (|b
uj |2 + |∇ξ u
bj |2 ) ∈ L1 (Rn )
e s (Ω)). Using ∆ξ (|ξ|2s ) = 2s(2s + n − 2)|ξ|2s−2 yields (15).
(since uj , xα uj ∈ H
Part (b). For any v ∈ Cc∞ (Ω), the global pseudodifferential commutator [(−∆)sRn , xα ]v has
Fourier transform


|ξ|2s (i∂ξα vb) − i∂ξα |ξ|2s vb = −i ∂ξα (|ξ|2s ) vb(ξ) = −2is|ξ|2s−2 ξα vb(ξ).
e s (Ω) (extended by zero outside Ω), integrating in Fourier space
For every eigenfunction uℓ ∈ H
gives
(s)

(s)  (α)
ajℓ = Qs (xα uj , uℓ ) − Qs (uj , xα uℓ )

λℓ − λj

Z
=
n

ZR
=

Rn


|ξ|2s (i∂ξα u
bj )b
uℓ − u
bj i∂ξα u
bℓ dξ

−2is|ξ|2s−2 ξα u
bj (ξ) u
bℓ (ξ) dξ,

13


Figure 1: Overview of main results. (a) Universal nonlocal spherical frequency-decay envelopes
En,1/2 (u) for the relativistic square-root Laplacian (s = 1/2, Theorem 1.1). (b) Exact 3D
relativistic kernel K 3,1/2 (ρ, t) showing the transition from the origin maximum K = 1 − ρ
(ρ = 17/20, proved by cubic SOS) to the exact rational shell peak (t, K) = (3/4, 3/32) at ρ = 1.
(c) Complete all-order s ∈ (0, ∞) Weyl-prefactor phase diagram in R2 , combining Theorem 1.2
−1
(s ∈ (0, 1)), Theorem 1.3 (s ≥ 1, limit e−1 ), and 2D m-lifting (limit ee −1 ). (d) Certified relative
n
percentage gains over classical n+2s
(log scale) in both the nonlocal s < 1 and Hölder s > 1
regimes.
by a single integration by parts in ξα (valid as |ξ|2s−1 u
bj ∈ L2 (Rn )). Because {uℓ }ℓ≥1 is an
2
2
n
orthonormal basis of L (Ω) ⊂ L (R ), Bessel’s inequality yields
∞
X
ℓ=1

(s)
(s) 2
λℓ − λj

n
X
α=1

(α)
|ajℓ |2

≤

n Z
X
α=1

2

Rn

4s |ξ|4s−4 ξα2 |b
uj (ξ)|2 dξ

2

Z

= 4s

|ξ|4s−2 |b
uj (ξ)|2 dξ,

Rn

proving
(16). Setting s = 1/2 gives 4(1/2)2 = 1 and 4(1/2) − 2 = 0, so the right-hand side equals
R
2
uj | dξ = 1 (Lean: s half unit symbol identity), proving (17).
Rn |b
(s)

Part (c). Multiplying (15) by Λ − λj ≥ 0, summing over 1 ≤ j ≤ k, splitting ℓ at k, noting
(s)

(s)

(s)

that cross terms j ≤ k < ℓ satisfy (Λ − λj )(λℓ − λj ) ≥ 0 (Lean: cross term nonneg), and
applying the symmetrization identity (Λ − λj )(λi − λj ) + (Λ − λi )(λj − λi ) = (λi − λj )2 (Lean:
commutator symmetrization) to 1 ≤ i, j ≤ k directly yields (18).

6

Verification, Scope, Benchmarks, and Open Problems

All certificates, tests, and formal proofs are archived in the public MIT companion repository and
reproduced deterministically across three independent layers:
14


1. AST-Audited Zero-Float Interval Certificate (verify zero float.py): Passes an
AST zero-float audit (0, 0, 0) (zero float literals, zero float() calls, zero floating-point
library imports) using exclusively fractions.Fraction and 35-digit mpmath.iv interval
arithmetic across pillars C01–C05, producing certificate manifest.json with SHA-256
digest
6fb2155eeb894733d7eb2e5aa6baf9ae37877a3893c2754db67bde52ffca232e.
2. Adversarial Test Suite (test adversarial.py): 8/8 tests pass under pytest -v -W
error, independently testing the AST audit, manifest SHA-256, Lemma 2.1 on 200 random
Hermitian contractions in C6 , joint convexity of Φ(f, δ) on 250 random interior pairs, the
exact 3D polynomial formulas for K 3,1/2 and K 3,1/4 against 4000-point quadrature on S 2 ,
√
numerical quadrature of J(2) = (18 3 − 1 − 2π)/12, a direct 16-mode trigonometric Galerkin
1/2
(1/2)
(1/2)
discretization of (−∆)(−1,1) confirming λk /Wk
> 0.502282 (matching Kwaśnicki [10]
(1/2)

λ1
≈ 1.15777, ratio ≈ 0.7371, and Bañuelos–Kulczycki / Dyda [2, 5] on the 3D ball, ratio
≥ 0.8271), and the radial Laplacian and s = 1/2 unit-symbol identities.
3. Standalone Init-Only Lean 4.36.0 Formalization (FractionalBerezinLiYau.lean):
58 standalone theorems compiled via lean under -DwarningAsError=true with zero external libraries, zero sorryAx, and zero Lean.ofReduceBool. To state the formal scope
transparently, the Lean file machine-checks the algebraic and rational engines—two-vector
contraction algebra and Brahmagupta angle inversion, exact 3D relativistic kernel polynomial identities including the exact cubic sum-of-squares proofs for K3,1/2 (4/5) = 1/5,
√
K3,1/2 (17/20) = 3/20, and K3,1/2 (1) = 3/32, the 2D Q( 3) reduction 256 > 243, the 1D
√
s = 1/2 partial fraction and s = 1/4 threshold 2 < 3/2, commutator symmetrization and
radial Laplacian positivity, and all certified rational headline inequalities—while the analytic
Fourier, subharmonicity, and operator-theoretic arguments are proved in Sections 2–5.
Sharpness and Open Problems. Our constants strictly surpass the classical Berezin–Li–Yau
n
/ Yolcu–Yolcu barrier n+2s
across every (n, s) ∈ N × (0, ∞) without boundary regularity, while
remaining below Pólya’s conjectured constant 1 (known for Euclidean balls for s = 1 [7]). Three
natural open problems emerge:
1. Coupling Theorem 1.4 with nonlocal convolution duality: Our commutator energy
bound (18) and unit Bessel bound (17) were not yet coupled with (6); exploiting the global
(s)
projection Ik for s ∈ (0, 1) could substantially amplify the nonlocal constants in Table 1.
2. Retaining
R
Rτ (η) in global-in-µΩ duality: Exploiting the joint convexity of Φ(f, δ) together
with τ = |η|2s f yields further certified improvements (numerical 2-density LP probes
indicate ≈ 0.50275 in 1D, 0.66881 in 2D, and 0.75147 in 3D at s = 1/2).
3. Nonlocal Pólya conjecture for balls and intervals (s ∈ (0, 1)): Determining whether
(s)
(s)
λk (B1 ) ≥ Wk (B1 ) holds for all k ≥ 1 and s ∈ (0, 1) (note that on the 1D interval (−1, 1),
(1/2)
(1/2)
π
kπ
Kwaśnicki’s asymptotics λk
= kπ
show that the exact
2 − 8 + O(1/k) < 2 = Wk
Weyl constant 1 actually fails for the 1D restricted square-root Laplacian, placing the sharp
universal 1D constant strictly inside [0.5022815, 0.73706]!).
Acknowledgments and AI-Assistance Disclosure. Computational certification, intervalarithmetic engineering, Lean 4.36.0 formalization, and manuscript preparation were carried out
with AI-assisted research tooling; every mathematical proof, hypothesis boundary, certificate
audit, and formal statement was independently verified by the author, who takes full responsibility
for this manuscript.
15


References
[1] M. S. Ashbaugh, The universal eigenvalue bounds of Payne–Pólya–Weinberger, Hile–Protter,
and H. C. Yang, Proc. Indian Acad. Sci. Math. Sci. 112 (2002), no. 1, 3–30.
[2] R. Bañuelos and T. Kulczycki, The Cauchy process and the Steklov problem, J. Funct. Anal.
211 (2004), no. 2, 355–423.
[3] F. A. Berezin, Covariant and contravariant symbols of operators, Izv. Akad. Nauk SSSR Ser.
Mat. 36 (1972), 1134–1167.
[4] Z.-Q. Chen and R. Song, Two-sided eigenvalue estimates for subordinate processes in domains,
J. Funct. Anal. 226 (2005), no. 1, 90–113.
[5] B. Dyda, Fractional calculus for power functions and eigenvalues of the fractional Laplacian,
Fract. Calc. Appl. Anal. 15 (2012), no. 4, 536–555.
[6] L. Eriksson, Polyanalytic Berger–Shaw traces, all-dimension complex-structure hyponormality,
and improved individual Berezin–Li–Yau constants for polyharmonic and Dirichlet Laplacians,
AIRR record ARR-2026-53N9ZC7X1E9MNS8T (2026).
[7] N. Filonov, M. Levitin, I. Polterovich, and D. A. Sher, Pólya’s conjecture for Euclidean balls,
Invent. Math. 234 (2023), no. 1, 129–169.
[8] R. L. Frank and L. Geisinger, Refined semiclassical asymptotics for fractional powers of the
Laplace operator, J. Reine Angew. Math. 712 (2016), 1–37.
[9] E. M. Harrell II and J. Stubbe, On trace identities and universal eigenvalue estimates for
some partial differential operators, Trans. Amer. Math. Soc. 349 (1997), no. 5, 1797–1809.
[10] M. Kwaśnicki, Eigenvalues of the fractional Laplace operator in the interval, J. Funct. Anal.
262 (2012), no. 5, 2379–2402.
[11] H. A. Levine and M. H. Protter, Unrestricted lower bounds for eigenvalues for classes of
elliptic equations and systems of equations with applications to problems in elasticity, Math.
Methods Appl. Sci. 7 (1985), no. 2, 210–222.
[12] M. Levitin and L. Parnovski, Commutators, spectral trace identities, and universal estimates
for eigenvalues, J. Funct. Anal. 192 (2002), no. 2, 425–445.
[13] P. Li and S.-T. Yau, On the Schrödinger equation and the eigenvalue problem, Comm. Math.
Phys. 88 (1983), no. 3, 309–318.
[14] S. Y. Yolcu and T. Yolcu, Estimates for the sums of eigenvalues of the fractional Laplacian
on a bounded domain, Commun. Contemp. Math. 15 (2013), no. 3, 1250048.

16
