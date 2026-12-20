# Resolution of the Generalized Lp Khavinson Conjecture in All Dimensions and Weighted Poisson Extensions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3PJ6NWH37G9N1B7M/](https://airr.science/papers/ARR-2026-3PJ6NWH37G9N1B7M/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3PJ6NWH37G9N1B7M/ARR-2026-3PJ6NWH37G9N1B7M-v1.pdf](https://airr.science/papers/ARR-2026-3PJ6NWH37G9N1B7M/ARR-2026-3PJ6NWH37G9N1B7M-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3PJ6NWH37G9N1B7M` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical analysis, Harmonic analysis, Potential theory
- **Keywords:** Khavinson conjecture, Kresin-Maz'ya conjecture, harmonic functions, hyperbolic harmonic functions, sharp gradient estimates, Gegenbauer polynomials, Rodrigues formula, weighted Poisson kernel, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.25/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263pj6nwh37g9n1b7m.v1](https://n2t.net/ark:/77985/a1arr20263pj6nwh37g9n1b7m.v1)

## How to Cite

> Lluis Eriksson (2026). Resolution of the Generalized Lp Khavinson Conjecture in All Dimensions and Weighted Poisson Extensions. AIRR.SCIENCE, ARR-2026-3PJ6NWH37G9N1B7M (v1). https://airr.science/papers/ARR-2026-3PJ6NWH37G9N1B7M/

```bibtex
@article{arr_2026_3pj6nwh37g9n1b7m,
  author  = {Lluis Eriksson},
  title   = {{Resolution of the Generalized Lp Khavinson Conjecture in All Dimensions and Weighted Poisson Extensions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3PJ6NWH37G9N1B7M (v1)},
  url     = {https://airr.science/papers/ARR-2026-3PJ6NWH37G9N1B7M/},
}
```

## Abstract

We resolve the generalized Lp Khavinson conjecture formulated by Kresin and Maz'ya (2010) for Euclidean harmonic functions in the unit ball B^n and the upper half-space R^n_+ in every dimension n >= 3 and for every exponent p in [1, infinity]. Previously, the conjecture was open for all 1 < p < infinity with p != 2 in all dimensions n >= 3, while the endpoint p = infinity in B^n was settled sequentially by Kalaj (n = 4, 2017), Melentijevic (n = 3, 2019), and Liu (all n >= 3, 2021). Simultaneously, we completely resolve the hyperbolic-harmonic Lp Khavinson problem in B^n and H^n (n >= 3), closing all infinitely many alternating checkerboard intervals left open by Chen, Kalaj, and Melentijevic (2023). Both problems are unified within the one-parameter family of weighted gamma-Poisson kernels P_gamma(x, zeta) = c_{n,gamma} (1 - |x|^2)^gamma |x - zeta|^{-(n - 1 + gamma)} (gamma = 1 Euclidean harmonic; gamma = n - 1 hyperbolic harmonic). After an Ahlfors-Mobius reduction to a double spherical integral J_{n,q;gamma}(r, t) with t = cos(alpha) and q = p/(p - 1), we establish an exact three-term Gegenbauer-Rodrigues second-derivative identity expressing d^2 J / dt^2 as an integral against a k-independent quadratic form in P = 1 - 2 r z + r^2 and H = (1 - x^2) sin^2(psi). An elementary sum-of-two-squares identity gives 0 <= H <= P everywhere, reducing the sign analysis to a quadratic in tau = H/P in [0, 1]. For gamma = 1 and n >= 3, the quadratic form is strictly positive pointwise across all three regimes of q > 1, proving strict convexity of t -> C_{Omega,p}(x, l_alpha)^q, strict monotonicity in |cos(alpha)|, unique radial/normal maximization for every p in (1, infinity], uniqueness of extremal boundary data for 1 < p < infinity, non-strict dominance at p = 1 via q -> infinity, and recovery of Liu's L^infinity theorem as the q -> 1+ Dirac-delta limit. For gamma = n - 1, the form collapses to a single term of constant sign beta(beta - 1), yielding a sharp trichotomy at p = n. Finally, we determine the explicit pointwise-positivity threshold gamma_conv(n) in (1, n - 1) for universal radial dominance and prove analytically that global tangential reversal emerges strictly below gamma = n - 1.

## Full Text

AIRR.SCIENCE · ARR-2026-3PJ6NWH37G9N1B7M v1 [Mathematics] 13 Dec 2026

Resolution of the Generalized Lp Khavinson Conjecture in All
Dimensions and Weighted Poisson Extensions
Lluis Eriksson
December 2026

Abstract
We resolve the generalized Lp Khavinson conjecture formulated by Kresin and Maz’ya
(2010) for Euclidean harmonic functions in the unit ball Bn and the half-space Rn+ in every
dimension n ≥ 3 and for every exponent p ∈ [1, ∞]. Previously, the conjecture was open
for all 1 < p < ∞ with p ̸= 2 in all dimensions n ≥ 3, while the endpoint p = ∞ in Bn was
settled sequentially by Kalaj (n = 4, 2017), Melentijević (n = 3, 2019), and Liu (all n ≥ 3,
2021). Simultaneously, we completely resolve the hyperbolic-harmonic Lp Khavinson problem
in Bn and Hn (n ≥ 3), closing all infinitely many alternating checkerboard gaps left open by
Chen, Kalaj, and Melentijević (2023).
Both problems are unified within the one-parameter family of weighted γ-Poisson kernels
Pγ (x, ζ) = cn,γ (1 − |x|2 )γ |x − ζ|−(n−1+γ) (γ = 1 Euclidean harmonic; γ = n − 1 hyperbolic
harmonic). After an Ahlfors-Möbius reduction to a double spherical integral Jn,q;γ (r, t)
with t = cos α and q = p/(p − 1), we establish an exact three-term Gegenbauer-Rodrigues
second-derivative identity expressing ∂t2 Jn,q;γ (r, t) as a single integral against a quadratic
fn,q;γ in P = 1 − 2rz + r2 and H = (1 − x2 ) sin2 ψ. An elementary sum-of-two-squares
form M
identity yields 0 ≤ H ≤ P everywhere, reducing the sign analysis to a quadratic polynomial
fn,q;1 > 0 pointwise in all three regimes
in τ = H/P ∈ [0, 1]. For γ = 1 and n ≥ 3, M
of q > 1, proving strict convexity of t 7→ CΩ,p (x, lα )q , strict monotonicity in | cos α|, and
unique radial/normal maximization for every p ∈ (1, ∞], together with uniqueness of extremal
boundary data for 1 < p < ∞ and non-strict radial/normal dominance at the endpoint p = 1
via q → ∞. Passing to q → 1+ recovers Liu’s L∞ theorem as a Dirac-delta specialization. For
fn,q;n−1 factors into a single term of constant sign, yielding a sharp trichotomy
γ = n − 1, M
at p = n. Finally, we identify the explicit pointwise-positivity threshold γconv (n) ∈ (1, n − 1)
guaranteeing universal radial dominance across all p ∈ [1, ∞], prove analytically that global
tangential reversal emerges strictly below γ = n − 1, and discuss the classical dimension
barrier between n = 2 and n ≥ 3.

1

Introduction and Main Results

Let Ω ⊂ Rn (n ≥ 2) be either the Euclidean unit ball Bn = {x ∈ Rn : |x| < 1} or the upper
half-space Rn+ = {x = (x′ , xn ) ∈ Rn−1 × R : xn > 0}. For a harmonic function u in Ω represented
as the Poisson integral of boundary data f ∈ Lp (∂Ω) (1 ≤ p ≤ ∞), sharp pointwise estimates for
the gradient |∇u(x)| and directional derivatives ⟨∇u(x), l⟩ (l ∈ Sn−1 ) are governed by the sharp
directional and full gradient constants
CΩ,p (x, l) :=

sup

∥f ∥Lp (∂Ω) ≤1

|⟨∇u(x), l⟩|,

CΩ,p (x) :=

sup

∥f ∥Lp (∂Ω) ≤1

|∇u(x)| = sup CΩ,p (x, l).
l∈Sn−1

(1.1)
By duality of Lp (∂Ω) and Lq (∂Ω), where q = p/(p − 1) ∈ [1, ∞] is the Hölder conjugate exponent,
one has the exact representation
CΩ,p (x, l) = ⟨∇x PΩ (x, ·), l⟩ Lq (∂Ω) ,
1

(1.2)


where PΩ is the harmonic Poisson kernel of Ω. Let nx denote the unit radial vector x/|x| when
Ω = Bn (x ̸= 0) and the unit normal en = (0, . . . , 0, 1) when Ω = Rn+ .
In 1992, Khavinson [5] discovered that for bounded harmonic functions (p = ∞) in B3 , the
radial derivative constant CB3 ,∞ (x, nx ) admits an explicit expression and conjectured that it
coincides with the full gradient constant CB3 ,∞ (x) for all x ∈ B3 . Kresin and Maz’ya [6, 7, 8, 9]
established this coincidence for Rn+ at p = 1, 2, ∞ and for Bn at p = 1, 2, and formulated
the generalized Lp Khavinson conjecture: for every dimension n ≥ 3, every p ∈ [1, ∞], every
x ∈ Ω ∈ {Bn , Rn+ }, and every unit direction l ∈ Sn−1 ,
CΩ,p (x, l) ≤ CΩ,p (x, nx ),

so that

CΩ,p (x) = CΩ,p (x, nx ).

(1.3)

In dimension n = 2, the situation is markedly different: Kalaj and Marković [4] (and Kresin and
Maz’ya [7]) showed that for 1 ≤ p < 2 the radial direction maximizes CB2 ,p (x, l), for 2 < p < ∞
the tangential direction maximizes CB2 ,p (x, l), and for p ∈ {2, ∞} the constant CB2 ,p (x, l) is
independent of l.
For n ≥ 3, the L∞ case (p = ∞, q = 1) in the unit ball Bn remained open for more than two
decades before being solved by Kalaj [3] for n = 4, Melentijević [11] for n = 3, and Congwen
Liu [10] for all n ≥ 3. However, for every non-Hilbertian finite exponent 1 < p < ∞ with p ̸= 2,
the generalized Lp Khavinson conjecture (1.3) has remained open in all dimensions n ≥ 3 for
both Bn and Rn+ (see also [12, 9]).
A parallel problem arises for hyperbolic-harmonic functions in the Poincaré ball Bn and
hyperbolic half-space Hn , namely solutions of ∆h u = 0, where ∆h = (1 − |x|2 )2 ∆ + 2(n − 2)(1 −
P
|x|2 ) nj=1 xj ∂j on Bn [13]. The corresponding Poisson-Szegő kernel is
Ph (x, ζ) =

1 (1 − |x|2 )n−1
,
ωn |x − ζ|2(n−1)

2π n/2
,
Γ(n/2)

ωn =

(1.4)

where ωn is the surface measure of Sn−1 . Chen, Kalaj, and Melentijević [2] investigated the
hyperbolic-harmonic Lp Khavinson problem for n ≥ 3, establishing tangential maximization for
n
p > n (1 < q < n−1
), exact isotropy at p = n and p = ∞, and radial maximization only on the
alternating sequence of checkerboard intervals


q∈

2K0 − 1
2K0
+ 1,
+1 ,
n−1
n−1


(1.5)

K0 ∈ N.

2K0
0 +1
This left open every complementary interval q ∈ n−1
+ 1, 2K
n−1 + 1 (K0 ∈ N), representing
n
half of the entire range q > n−1
(1 < p < n).
To treat Euclidean harmonicity, hyperbolic harmonicity, and intermediate weighted αharmonic kernels simultaneously, we introduce for γ > 0 the one-parameter family of γ-Poisson
kernels on Bn and Rn+ :


PBn ,γ (x, ζ) = cn,γ

(1 − |x|2 )γ
,
|x − ζ|n−1+γ

PRn+ ,γ (x, y ′ ) = c̃n,γ

xγn
(|x′ − y ′ |2 + x2n )

n−1+γ
2

,

(1.6)

where cn,γ > 0 and c̃n,γ = 2γ cn,γ are normalization constants (for γ = 1, cn,1 = ωn−1 and
c̃n,1 = 2ωn−1 ; for γ = n − 1, cn,n−1 = ωn−1 ). For any p ∈ [1, ∞] with conjugate q = p/(p − 1) and
any l ∈ Sn−1 , we define
CΩ,p;γ (x, l) := ⟨∇x PΩ,γ (x, ·), l⟩ Lq (∂Ω) ,

Ω ∈ {Bn , Rn+ }.

(1.7)

Note that CΩ,p;1 (x, l) = CΩ,p (x, l) is the Euclidean harmonic constant and CΩ,p;n−1 (x, l) =
CΩ,p;h (x, l) is the hyperbolic-harmonic constant. For fixed x ∈ Ω (with x ̸= 0 if Ω = Bn ),
rotational invariance about nx implies that CΩ,p;γ (x, l) depends only on the angle α ∈ [0, π]
satisfying cos α = ⟨l, nx ⟩. Writing lα for any unit vector with ⟨lα , nx ⟩ = cos α, we state our four
main theorems.
2


Theorem 1.1 (Resolution of the Generalized Lp Khavinson Conjecture). Let n ≥ 3, p ∈ [1, ∞],
q = p/(p − 1), and Ω ∈ {Bn , Rn+ }. Fix x ∈ Ω (with x ̸= 0 if Ω = Bn ).
(i) For every p ∈ (1, ∞], the even function t 7→ CΩ,p (x, larccos t )q is strictly convex on [−1, 1].
Consequently, α 7→ CΩ,p (x, lα ) is strictly decreasing on [0, π/2] and strictly increasing on
[π/2, π], attaining its unique maximum at l = ±nx and its minimum on the tangential
hyperplane l ⊥ nx .
(ii) For every p ∈ [1, ∞] and every l ∈ Sn−1 ,
CΩ,p (x, l) ≤ CΩ,p (x, nx ) = CΩ,p (x).
(iii) For 1 < p < ∞, equality |∇u(x)| = CΩ,p (x)∥f ∥Lp (∂Ω) holds for a nonzero harmonic function
u = PΩ [f ] if and only if
f (ζ) = c ⟨∇x PΩ (x, ζ), nx ⟩

q−1

sgn ⟨∇x PΩ (x, ζ), nx ⟩


a.e. on ∂Ω

for some constant c ∈ R \ {0}, in which case ∇u(x) is parallel to nx .
Theorem 1.2 (Complete Resolution of the Hyperbolic-Harmonic Lp Khavinson Problem). Let
n ≥ 3, p ∈ [1, ∞], q = p/(p − 1), and Ω ∈ {Bn , Hn }. Fix x ∈ Ω (x ̸= 0 if Ω = Bn ).
n
(i) If 1 < p < n (equivalently q > n−1
), then t 7→ CΩ,p;h (x, larccos t )q is strictly convex on
[−1, 1]; hence CΩ,p;h (x, l) is strictly maximized uniquely in the radial/normal direction
l = ±nx . In particular, strict radial/normal maximization holds across all intervals
2K0
0 +1
q ∈ n−1
+ 1, 2K
n−1 + 1 (K0 ∈ N) left open in [2]. At the endpoint p = 1, non-strict
radial/normal dominance CΩ,1;h (x, l) ≤ CΩ,1;h (x, nx ) follows by letting q → ∞.
n
(ii) If n < p < ∞ (equivalently 1 < q < n−1
), then t 7→ CΩ,p;h (x, larccos t )q is strictly concave
on [−1, 1]; hence CΩ,p;h (x, l) is strictly maximized on the tangential hyperplane l ⊥ nx .

(iii) If p = n or p = ∞, then CΩ,p;h (x, l) is independent of l ∈ Sn−1 (exact isotropy).
Both theorems follow from a single exact second-derivative identity for the reduced spherical
integral
Jn,q;γ (r, t) :=

Z 1
−1

2 λ− 12

|x − δt| (1 − x )
q

Z π
0

1 − 2rz(x, t, ψ) + r

2 β

(sin ψ)

2λ−1

dψ


dx,

(1.8)

where for n ≥ 3, q ≥ 1, γ > 0, and r ∈ (0, 1], we set
λ :=

1
n−2
≥ ,
2
2

and

β :=

n−1+γ
q − (n − 1),
2

z(x, t, ψ) := xt +

p

δ :=

n−1−γ
r,
n−1+γ

(1.9)

p

1 − x2 1 − t2 cos ψ.

(1.10)

Theorem 1.3 (Master Three-Term Gegenbauer-Rodrigues Identity). Let n ≥ 3, q > 1, γ ≥ 1,
and r ∈ (0, 1). Then t 7→ Jn,q;γ (r, t) belongs to C 2 ([−1, 1]), and for every t ∈ (−1, 1),
1
1
∂2
J
(r,
t)
=
q(q−1)
|x−δt|q−2 (1−x2 )λ− 2
n,q;γ
2
∂t
−1

Z

Z π
0

fn,q;γ (x, t, ψ)(sin ψ)2λ−1 dψ
M


dx, (1.11)

where, with P := 1 − 2rz(x, t, ψ) + r2 > 0 and H := (1 − x2 ) sin2 ψ ≥ 0,
"
fn,q;γ (x, t, ψ) := P
M

β−2

2rδβ
r2 β(β − 1) 2
δ P +
PH +
H .
λ
λ(λ + 1)
#

2

2

3

(1.12)


The structural simplicity of (1.12) is striking: every dependence on Gegenbauer degrees k
cancels identically, leaving a homogeneous quadratic form in (P, H) whose ratio τ = H/P is
universally constrained to [0, 1] by an exact sum-of-two-squares identity (Lemma 4.1). This yields
a sharp phase portrait across the entire γ-Poisson family.
Theorem 1.4 (Weighted γ-Poisson Pointwise-Positivity Threshold and Phase Transition). Let
n ≥ 3, Ω ∈ {Bn , Rn+ }, and define
(n − 1) 2n − 1 + 2 n(n − 2)
γconv (n) :=
∈ (1, n − 1).
4n + 1
p


(1.13)

(i) The threshold γconv (n) is the exact largest value of γ ∈ [1, n − 1) for which the pointwise
quadratic form Qn,q;γ (r; τ ) in (4.2) remains nonnegative for all q > 1 and all τ ∈ [0, 1].
Consequently, for every γ ∈ [1, γconv (n)] and every p ∈ (1, ∞], t 7→ CΩ,p;γ (x, larccos t )q is
strictly convex on [−1, 1] and strictly maximized uniquely at l = ±nx ; at p = 1, non-strict
radial/normal dominance CΩ,1;γ (x, l) ≤ CΩ,1;γ (x, nx ) holds.
(ii) For every γ ∈ (γconv (n), n − 1), strict convexity and unique radial/normal maximization
2(n−1)
2n
hold whenever β ≥ 1 (that is, q ≥ n−1+γ
) or β ≤ 0 (that is, 1 ≤ q ≤ n−1+γ
), with non-strict
radial/normal dominance at p = 1.
(iii) For every γ ∈ (γconv (n), n − 1), the endpoint value Qn,q;γ (r; 1) turns strictly negative on a
n
nonempty subinterval of 0 < β < 1. Moreover, for every n ≥ 3, r ∈ (0, 1), and q ∈ (1, n−1
),
there exists ε = ε(n, q, r) > 0 such that global tangential reversal CBn ,p;γ (ren , lπ/2 ) >
CBn ,p;γ (ren , en ) holds for all γ ∈ (n − 1 − ε, n − 1] (concretely, at n = 3, γ = 7/4, q = 4/3,
r = 7/10).
Remark 1.5 (Geometric coincidence and heuristic dimension barrier at n = 2). The contrast
between n = 2 and n ≥ 3 has a clean geometric origin together with a formal algebraic echo in
our formulas. Geometrically, n = 2 is the unique dimension in which the hyperbolic Laplacian
∆h = 14 (1 − |x|2 )2 ∆ is conformal to the Euclidean Laplacian, so Euclidean harmonicity (γ = 1)
coincides with hyperbolic harmonicity (γ = n − 1), the radial drift δ = n−2
n r vanishes, and the
Kalaj-Marković reversal on 2 < p < ∞ (1 < q < 2) matches the hyperbolic critical exponent
p = n = 2. Formally, although Theorem 1.3 itself degenerates as λ = (n − 2)/2 → 0+ (since
(sin ψ)2λ−1 ceases to be integrable and (1.12) divides by λ), the Regime III endpoint (4.6) for
γ = 1,
h
i
r2
3
Q(1) =
λ
+
(λ
+
1)β
(n
−
3
+
β)
,
λ(λ + 1)2
exhibits the factor n − 3, which is nonnegative precisely for n ≥ 3 and serves as a heuristic
indicator of the n = 2 breakdown.
Organization of the paper. Section 2 establishes the unified Ahlfors-Möbius reduction on
Bn and the stereographic reduction to r = 1 on Rn+ and Hn . Section 3 proves Theorem 1.3 with
complete analytical rigor for all q > 1 and derives the q → 1+ Dirac-delta limit recovering Liu’s
L∞ formula. Section 4 proves Lemma 4.1 and establishes Theorems 1.1, 1.2, and 1.4 by exact
algebraic positivity analysis in all regimes, together with the r → 1− Fatou argument for strict
convexity in the half-space. Section 5 records explicit constants, numerical tables, and a summary
of the accompanying formal verification artifacts (Lean 4.36.0, exact rational arithmetic, and
55-digit transcendental verification).

2

Unified Ahlfors-Möbius and Stereographic Reduction

We begin by transforming the boundary integral (1.7) into the reduced spherical integral (1.8).
4


Lemma 2.1 (Ahlfors-Möbius Involution and Gradient Identity). Let n ≥ 3, γ > 0, and
x = ren ∈ Bn with r ∈ (0, 1). Consider the Möbius automorphism of Bn restricted to Sn−1 :
(1 − 2⟨x, η⟩ + |η|2 ) x − (1 − |x|2 ) η
=
ϕx (η) :=
1 − 2⟨x, η⟩ + |x|2 |η|2

−(1 − r2 )η ′ 2r − (1 + r2 )ηn
,
D(η)
D(η)

!

,

(2.1)

where η = (η ′ , ηn ) ∈ Sn−1 and D(η) := 1 − 2rηn + r2 . Then ϕx : Sn−1 → Sn−1 is a conformal
involution satisfying:
(i) |x − ϕx (η)|2 =

(1 − r2 )2
;
D(η)
1 − r2
D(η)

(ii) the surface Jacobian on Sn−1 is Jϕx (η) =

!n−1

;

(iii) the logarithmic gradient of PBn ,γ (x, ζ) at ζ = ϕx (η) obeys the exact identity
∇x ln PBn ,γ x, ϕx (η) = −


n−1+γ
η − δen ,
2
1−r

δ=

n−1−γ
r.
n−1+γ

(2.2)

Proof. Using |η ′ |2 = 1 − ηn2 , direct expansion gives
(1 − r2 )2 |η ′ |2 + 2r − (1 + r2 )ηn

2

= (1 − 2r2 + r4 )(1 − ηn2 ) + 4r2 − 4r(1 + r2 )ηn + (1 + 2r2 + r4 )ηn2
= 1 + 2r2 + r4 − 4r(1 + r2 )ηn + 4r2 ηn2 = D(η)2 ,
2

2 2

)ηn
)
so |ϕx (η)| = 1. Next, D(ϕx (η)) = 1 + r2 − 2r 2r−(1+r
= (1−r
D(η)
D(η) , from which ϕx (ϕx (η)) = η
2

′

)η
follows immediately. For (i), the first n − 1 components of x − ϕx (η) equal (1−r
D(η) , while the
n-th component is

r−

r(1 − 2rηn + r2 ) − 2r + (1 + r2 )ηn
(1 − r2 )(ηn − r)
2r − (1 + r2 )ηn
=
=
.
D(η)
D(η)
D(η)

Hence
|x − ϕx (η)|2 =

(1 − r2 )2 ′ 2
(1 − r2 )2
(1 − r2 )2
2
2
=
|η
|
+
(η
−
r)
(1
−
2rη
+
r
)
=
.
n
n
D(η)2
D(η)2
D(η)

Since ϕx is a Möbius transformation preserving Sn−1 with conformal factor |ϕ′x (η)| = (1−r2 )/D(η)
(verified by differentiating (2.1) along any meridian η = (sin θ e1 , cos θ)), its (n − 1)-dimensional
Jacobian is Jϕx (η) = ((1 − r2 )/D(η))n−1 , proving (ii).
For (iii), differentiating ln PBn ,γ (x, ζ) = ln cn,γ + γ ln(1 − |x|2 ) − n−1+γ
ln |x − ζ|2 at x = ren
2
and substituting ζ = ϕx (η) yields
∇x ln PBn ,γ x, ϕx (η) = −


2γr
n−1+γ
1 − r2 ′
e
−
·
η + (ηn − r)en .
n
2
2
2
1−r
(1 − r ) /D(η) D(η)

Canceling D(η) and collecting the en component gives
−


n − 1 + γ ′ (n − 1 + γ)ηn − (n − 1 − γ)r
n−1+γ
η −
en = −
η − δen ,
2
2
2
1−r
1−r
1−r

which is (2.2).

5


Proposition 2.2 (Ball Reduction). Let n ≥ 3, 1 < p ≤ ∞ with q = p/(p − 1) ∈ [1, ∞), γ > 0,
x = ren ∈ Bn (0 < r < 1), and l ∈ Sn−1 with t = ⟨l, en ⟩ = cos α ∈ [−1, 1]. Then
CBn ,p;γ (ren , l)q =

cqn,γ (n − 1 + γ)q ωn−2
Jn,q;γ (r, t),
(1 − r2 )nq−n+1

(2.3)

where ωn−2 = 2π (n−2)/2 /Γ((n − 2)/2) (with ω1 = 2) and Jn,q;γ (r, t) is given by (1.8).
Proof. By (1.7) and the substitution ζ = ϕx (η) from Lemma 2.1,
CBn ,p;γ (ren , l) =
q

Z

q

Sn−1

PBn ,γ (x, ζ)q ⟨∇x ln PBn ,γ (x, ζ), l⟩ dσ(ζ)
n−1+γ

= cqn,γ (n − 1 + γ)q

(1 − r2 )γq D(η) 2
(1 − r2 )(n−1+γ)q
Sn−1

Z

q

|⟨η, l⟩ − δt|q (1 − r2 )n−1
dσ(η).
(1 − r2 )q
D(η)n−1

The net exponent of (1 − r2 ) simplifies identically to γq − (n − 1 + γ)q − q + n − 1 = −(nq − n + 1),
independent of γ, while the net exponent of D(η) = 1 − 2rηn + r2 is β = n−1+γ
q − (n − 1).
2
√
2
Choose an orthogonal transformation O ∈ O(n) sending l 7→ en and en 7→
te
n + 1 − t e1 .
√
Writing η̃ = Oη ∈ Sn−1 in bispherical coordinates as η̃n = x ∈ [−1, 1] and η̃ ′ = 1 − x2 (cos ψ e1 +
sin ψ ξ) with ψ ∈ [0, π] and ξ ∈ Sn−3 (for
3, ξ ∈ S0 = {−1, +1} with counting measure
√ n=√
ω1 = 2), we obtain ⟨η, l⟩ = x, ηn = xt + 1 − x2 1 − t2 cos ψ = z(x, t, ψ), and
n−3

dσ(η) = ωn−2 (1 − x2 ) 2 (sin ψ)n−3 dψ dx.
Since λ = (n − 2)/2, we have (n − 3)/2 = λ − 21 and n − 3 = 2λ − 1, yielding (2.3).
Proposition 2.3 (Stereographic Half-Space Reduction and r → 1− Limit). Let n ≥ 3, 1 < p ≤ ∞
with q = p/(p − 1) ∈ [1, ∞), γ ≥ 1, x = (x′ , xn ) ∈ Rn+ , and l ∈ Sn−1 with t = ⟨l, en ⟩ = cos α.
Then
cqn,γ (n − 1 + γ)q 2n−1−nq ωn−2
Jn,q;γ (1, t).
(2.4)
CRn+ ,p;γ (x, l)q =
xnq−n+1
n
Moreover, for every t ∈ [−1, 1],
Jn,q;γ (1, t) = lim Jn,q;γ (r, t).

(2.5)

r→1−

Proof. By translation and dilation invariance on Rn+ , we may assume x = en (multiplying
−(nq−n+1)
by xn
restores general xn > 0). Differentiating PRn+ ,γ (x, y ′ ) = c̃n,γ xγn (|x′ − y ′ |2 +
x2n )−(n−1+γ)/2 at x = en yields
′

∇x PRn+ ,γ (en , y ) = c̃n,γ

(n − 1 + γ) y ′ + γ|y ′ |2 − (n − 1) en


(1 + |y ′ |2 )

n+1+γ
2

.

Apply the inverse stereographic projection y ′ = η ′ /(1 − ηn ) from Sn−1 \ {en } onto Rn−1 . Writing
D1 (η) := 2(1 − ηn ) = 1 − 2ηn + 1, one verifies directly that
4
1 + |y | =
,
D1 (η)
′ 2

′

dy =


2
D1 (η)

n−1

dσ(η),

and
γ(1 + ηn ) − (n − 1)(1 − ηn )
2(n − 1 + γ)
n−1−γ
γ|y | − (n − 1) =
=
ηn −
1 − ηn
D1 (η)
n−1+γ


′ 2


.

′
γ
′
q
′
n
Since (n−1+γ)y ′ = 2(n−1+γ)
D1 (η) η and c̃n,γ = 2 cn,γ , substituting into Rn−1 |⟨∇x PR+ ,γ (en , y ), l⟩| dy

R

collects the power of 2 as 2γq+q−q(n+1+γ)+n−1 = 2n−1−nq and the power of D1 (η) as n−1+γ
q−
2
(n − 1) = β, yielding (2.4) after the same orthogonal coordinate rotation as in Proposition 2.2.
6


To justify (2.5), let r ∈ [1/2, 1]. For every z ∈ [−1, 1], we have 1 − z ≤ (1 − r)2 + 2r(1 −
z) = 1 − 2rz + r2 ≤ 4 and |x − δt|q ≤ 2q . If β ≥ 0, the integrand in (1.8) is bounded by
1
2q 4β (1 − x2 )λ− 2 (sin ψ)2λ−1 , which is integrable. If β < 0, then (1 − 2rz + r2 )β ≤ (1 − z)β .
Rotating back to Sn−1 ,
Z 1
−1

1

(1 − x2 )λ− 2

Z π
0

(1 − z)β (sin ψ)2λ−1 dψ dx =

Near u = 1, the integrand behaves as (1 − u)
β+

β+ n−3
2

ωn−1
ωn−2

Z 1

n−3

−1

(1 − u)β (1 − u2 ) 2 du.

. Since q ≥ 1 and γ ≥ 1,

n−3
n−1+γ
n−3
γ−2
1
=
q − (n − 1) +
≥
≥ − > −1,
2
2
2
2
2

so (1−z)β provides an r-independent integrable dominating function on [−1, 1]×[0, π]. Dominated
convergence therefore establishes (2.5).

3

Gegenbauer-Rodrigues Expansion and Proof of Theorem 1.3

Throughout this section we fix n ≥ 3 (λ = (n − 2)/2 ≥ 1/2), q > 1, γ ≥ 1, and r ∈ (0, 1), and set
W (z) := (1 − 2rz + r2 )β ,

z ∈ [−1, 1].

(λ)

Let Ck (z) (k ≥ 0) denote the classical Gegenbauer (ultraspherical) polynomials defined by
P
(λ)
k
(1 − 2ρz + ρ2 )−λ = ∞
k=0 Ck (z)ρ [14, 1]. Recall that they are orthogonal on [−1, 1] with respect
1
to wλ (x) := (1 − x2 )λ− 2 :
Z 1
−1

(λ)

(λ)

(λ)

(λ)

Cj (x)Ck (x)wλ (x) dx = hk δjk ,

hk =

π21−2λ Γ(k + 2λ)
,
k!(k + λ)Γ(λ)2

(3.1)

(λ)

k
with normalization Ck (1) = (2λ)
= Γ(k+2λ)
k!
k! Γ(2λ) , where (a)k = a(a + 1) · · · (a + k − 1) is the
Pochhammer symbol. We also record Gegenbauer’s product formula [1, Theorem 6.8.5]: for every
µ > 0, k ≥ 0, and x, t ∈ [−1, 1],
√
Z π
Z π
(µ)
(µ)

Ck (x)Ck (t)
π Γ(µ)
(µ)
2µ−1
2µ−1
Ck z(x, t, ψ) (sin ψ)
dψ = cµ
(sin ψ)
dψ =
.
,
cµ :=
(µ)
Γ(µ + 21 )
0
0
Ck (1)
(3.2)
We collect three self-contained lemmas that justify every step of the proof of Theorem 1.3
without gaps.

Lemma 3.1 (Exponential Decay of Gegenbauer Coefficients). Let r ∈ (0, 1), λ ≥ 1/2, and
β ∈ R. Choose any ρ ∈ (1, 1/r). Then W (z) = (1 − 2rz + r2 )β admits the Gegenbauer expansion
W (z) =

∞
X

(λ)

ωk Ck (z),

ωk :=

k=0

1

Z 1

(λ)
hk

−1

(λ)

W (x)Ck (x)wλ (x) dx,

(3.3)

and there exists a constant Cρ > 0 depending only on (r, β, λ, ρ) such that
|ωk | ≤ Cρ (k + 1)1−λ ρ−k
(µ)

for all k ≥ 0.

(3.4)

(µ)

Furthermore, |Ck (x)| ≤ Ck (1) = O(k 2µ−1 ) for all µ > 0, k ≥ 0, and x ∈ [−1, 1], so (3.3) and
its first two term-by-term derivatives
W ′ (z) = 2λ

∞
X

(λ+1)

ωk Ck−1 (z),

W ′′ (z) = 4λ(λ + 1)

k=1

∞
X
k=2

converge absolutely and uniformly on [−1, 1].
7

(λ+2)

ωk Ck−2 (z)

(3.5)


Proof. Because 1 − 2r cos θ + r2 = (1 − reiθ )(1 − re−iθ ) vanishes only at | Im θ| = ln(1/r), the
even 2π-periodic function θ 7→ W (cos θ) extends holomorphically to the closed horizontal strip
{θ ∈ C : | Im θ| ≤ ln ρ} where 1 < ρ < 1/r. Letting Mρ := sup| Im θ|≤ln ρ |W (cos θ)| < ∞,
R 2π
−imθ dθ (m ≥ 0) satisfy |a | ≤
m0
the Fourier-Chebyshev coefficients am := 2−δ
m
0 W (cos θ)e
2π
P
−m
2Mρ ρ
by shifting the integration contour to θ = ϕ − i ln ρ. Thus W (x) = ∞
a
T
m
m (x)
m=0
uniformly on [−1, 1], where Tm (cos θ) = cos(mθ) satisfies |Tm (x)| ≤ 1.
(λ)
Since Ck is orthogonal to all polynomials of degree less than k,
(λ)

hk ωk =

∞
X

Z 1

am

m=k

−1

(λ)

Tm (x)Ck (x)wλ (x) dx.

By Cauchy-Schwarz and |Tm (x)| ≤ 1, each integral is bounded in absolute value by
Hence
q
v
u (λ) ∞
(λ)
X
uh
2Mρ h0 ρ−k
0
t
q
|ωk | ≤
.
|am | ≤
(λ)
(λ)
1 − ρ−1
h m=k
h
k

q

(λ) (λ)

h0 hk .

k

(λ)
By Stirling’s formula on (3.1), hk ≍ (k + 1)2λ−2 , which yields (3.4).
Finally, expanding (1 − 2ρ cos θ + ρ2 )−µ = (1 − ρeiθ )−µ (1 − ρe−iθ )−µ gives
(µ)

Ck (cos θ) =

k
X
(µ)j (µ)k−j
j=0

j! (k − j)!

cos (k − 2j)θ ,

(µ)


(µ)

2µ−1 ).
k
all of whose coefficients are positive for µ > 0; thus |Ck (x)| ≤ Ck (1) = (2µ)
k! = O((k + 1)
(µ)

(µ+1)

d
Since dz
Ck (z) = 2µCk−1 (z) (obtained by differentiating the generating function in z) and ρ−k
dominates every polynomial in k, the series (3.3) and (3.5) converge absolutely and uniformly on
[−1, 1].

Lemma 3.2 (Sturm-Liouville / Rodrigues Identities of Orders 1 and 2). For every λ > 0 and
x ∈ (−1, 1):
(i) For every k ≥ 1,
i
1
1
dh
k(k + 2λ)
(λ+1)
(λ)
(1 − x2 )λ+ 2 Ck−1 (x) = −
(1 − x2 )λ− 2 Ck (x).
dx
2λ

(3.6)

(ii) For every k ≥ 2,
i
1
d2 h
k(k − 1)(k + 2λ)(k + 2λ + 1)
(λ)
2 λ+ 23 (λ+2)
(1
−
x
)
C
(x)
=
(1 − x2 )λ− 2 Ck (x). (3.7)
k−2
2
dx
4λ(λ + 1)

Proof. The Gegenbauer differential equation in Sturm-Liouville form reads [14, Section 4.7]
i
1 d
1
dh
(λ)
(λ)
(1 − x2 )λ+ 2
Ck (x) = −k(k + 2λ) (1 − x2 )λ− 2 Ck (x).
dx
dx
(λ)

(λ+1)

d
Substituting dx
Ck (x) = 2λCk−1 (x) and dividing by 2λ immediately gives (3.6). Applying (3.6)
first with (k − 1, λ + 1) in place of (k, λ) and then applying (3.6) again to the resulting right-hand
side yields (3.7).

Lemma 3.3 (Regularity and Boundary-Free Integration by Parts for All q > 1). Let n ≥ 3
1
(λ)
(λ = (n − 2)/2 ≥ 1/2), q > 1, and |δ| < 1. For each k ≥ 0, define gk (x) := (1 − x2 )λ− 2 Ck (x)
and
Z
Fk (t) :=

1

−1

|x − δt|q gk (x) dx,
8

t ∈ [−1, 1].


Then Fk ∈ C 2 ([−1, 1]), and for every t ∈ [−1, 1]:
Fk′ (t) = −δq

Z 1
−1

|x − δt|q−1 sgn(x − δt) gk (x) dx,

Fk′′ (t) = δ 2 q(q − 1)

Z 1
−1

(3.8)

|x − δt|q−2 gk (x) dx.

(3.9)

Moreover, for every k ≥ 1,
Fk′ (t) = −

2λ δq(q − 1)
k(k + 2λ)

Z 1
−1

1

(λ+1)

|x − δt|q−2 (1 − x2 )λ+ 2 Ck−1 (x) dx,

(3.10)

and for every k ≥ 2,
Fk (t) =

4λ(λ + 1) q(q − 1)
k(k − 1)(k + 2λ)(k + 2λ + 1)

Z 1
−1

3

(λ+2)

|x − δt|q−2 (1 − x2 )λ+ 2 Ck−2 (x) dx.

(3.11)

Proof. Since n ≥ 3, we have λ − 12 = n−3
2 ≥ 0, so gk is continuous and bounded on [−1, 1]. For
q
1
q > 1, the map t 7→ |x − δt| is C with derivative −δq|x − δt|q−1 sgn(x − δt) bounded uniformly
by |δ|q2q−1 on [−1, 1]2 ; dominated convergence immediately gives Fk ∈ C 1 ([−1, 1]) and (3.8).
For the second derivative, let s(u) := |u|q−1 sgn(u). Because q > 1, s is locally absolutely
continuous on R with s′ (u) = (q − 1)|u|q−2 ∈ L1loc (R). Hence for any t ∈ [−1, 1] and small h ̸= 0
with t + h ∈ [−1, 1],
s(x − δ(t + h)) − s(x − δt) = −δ(q − 1)

Z t+h
t

|x − δτ |q−2 dτ.

Multiplying by −δqgk (x) and applying Fubini’s theorem (valid since gk is bounded and
2
2q−1 uniformly in τ ), we obtain
δτ |q−2 dx ≤ q−1
Fk′ (t + h) − Fk′ (t)
δ 2 q(q − 1)
=
h
h

Z t+h Z 1
t

|x − δτ |

q−2

−1

gk (x) dx


R1

−1 |x −

dτ.

Because gk ∈ L∞ ([−1, 1]) and translations are continuous in L1 (R) for the compactly supported
integrable kernel |u|q−2 1|u|≤2 , the inner integral depends continuously on τ ∈ [−1, 1]. Letting
h → 0 by the fundamental theorem of calculus proves Fk ∈ C 2 ([−1, 1]) and (3.9).
For (3.10), substitute (3.6) into (3.8). Since s(x − δt) is absolutely continuous on [−1, 1]
1
(λ+1)
with integrable derivative (q − 1)|x − δt|q−2 and (1 − x2 )λ+ 2 Ck−1 (x) vanishes at x = ±1 (as
λ + 12 = n−1
2 ≥ 1), integration by parts holds with zero boundary terms:
i
1
1
2λ δq
dh
(λ+1)
(1 − x2 )λ+ 2 Ck−1 (x) dx
s(x − δt)
k(k + 2λ) −1
dx
Z 1
1
2λ δq(q − 1)
(λ+1)
=−
|x − δt|q−2 (1 − x2 )λ+ 2 Ck−1 (x) dx.
k(k + 2λ) −1

Fk′ (t) =

Z

For (3.11), substitute (3.7) into Fk (t) and integrate by parts twice. At the first step, |x−δt|q is C 1
3
1
(λ+2)
(λ+1)
d
and dx
[(1 − x2 )λ+ 2 Ck−2 (x)] = − (k−1)(k+2λ+1)
(1 − x2 )λ+ 2 Ck−1 (x) vanishes at x = ±1. At the
2(λ+1)
second step, qs(x − δt) is absolutely continuous with derivative q(q − 1)|x − δt|q−2 ∈ L1 ([−1, 1])
3
(λ+2)
and (1 − x2 )λ+ 2 Ck−2 (x) vanishes at x = ±1 (since λ + 32 = n+1
2 ≥ 2). Both boundary terms
vanish identically, yielding (3.11).
Proof of Theorem 1.3. Since r ∈ (0, 1) and γ ≥ 1, we have |δ| = |n−1−γ|
n−1+γ r < r < 1. Substituting the uniformly convergent expansion (3.3) into (1.8) and applying Gegenbauer’s product
formula (3.2) with µ = λ yields
Jn,q;γ (r, t) =

∞
X

(λ)

ωk Φk (t),

Φk (t) := cλ

k=0

9

Ck (t)
(λ)

Ck (1)

Fk (t).

(3.12)


By Lemma 3.3, each Φk belongs to C 2 ([−1, 1]), and the Leibniz rule gives Φ′′k (t) = Φk,1 (t) +
Φk,2 (t) + Φk,3 (t), where
(λ)

Φk,1 (t) := cλ

Ck (t)
(λ)

Ck (1)

Fk′′ (t),
(λ+1)

d (λ)
C
(t) ′
Ck (t) ′
Fk (t) = 4λcλ k−1
Fk (t)
Φk,2 (t) := 2cλ dt (λ)
(λ)
Ck (1)
Ck (1)

(k ≥ 1),

(λ+2)
d2 (λ)
Ck−2 (t)
C (t)
dt2 k
Φk,3 (t) := cλ
Fk (t) = 4λ(λ + 1)cλ (λ)
Fk (t)
(λ)
Ck (1)
Ck (1)

with Φ0,2 = Φ0,3 = Φ1,3 = 0.
R1
Using the uniform integral bound −1
|x − δt|q−2 dx ≤

2q
q−1

(k ≥ 2),

together with Lemma 3.1

(µ)
(µ)
(|Ck (x)| ≤ Ck (1) = O((k + 1)2µ−1 )) and Lemma 3.3, each of |Φk,1 (t)|, |Φk,2 (t)|, and |Φk,3 (t)|
grows at most polynomially in k, uniformly in t ∈ [−1, 1]. Because |ωk | ≤ Cρ (k + 1)1−λ ρ−k with
P
P∞
′
′′
ρ > 1 (Lemma 3.1), the differentiated series ∞
k=0 ωk Φk (t) and
k=0 ωk Φk (t) converge absolutely
and uniformly on [−1, 1]. Therefore Jn,q;γ (r, ·) ∈ C 2 ([−1, 1]) and
∞
∞
∞
X
X
X
∂2
ωk Φk,1 (t) +
ωk Φk,2 (t) +
ωk Φk,3 (t).
Jn,q;γ (r, t) =
∂t2
k=0
k=1
k=2

We now evaluate each of the three sums by substituting (3.9), (3.10), and (3.11), applying
Gegenbauer’s product formula (3.2) with µ = λ, λ + 1, λ + 2, and exchanging sum and integral
via Fubini’s theorem (justified by the absolute integrability of |x − δt|q−2 wλ (x)(sin ψ)2λ−1 and
(µ)
the exponential decay of |ωk |Ck (1)).
Term 1 (k ≥ 0). By (3.9) and (3.2) (µ = λ),
∞
X

ωk Φk,1 (t) = δ q(q − 1)
2

Z 1
−1

k=0

= q(q − 1)

|x − δt|

q−2

Z 1
−1

wλ (x)

|x − δt|q−2 wλ (x)

Z π

∞
X

0

k=0

Z π

!
(λ)
ωk Ck (z)

(sin ψ)2λ−1 dψ dx

δ 2 W (z)(sin ψ)2λ−1 dψ dx.

0

Term 2 (k ≥ 1). Note the exact ratios
(λ+1)

Ck−1 (1)

λ + 12
2λ + 1
=
=
.
cλ+1
λ
2λ

k(k + 2λ)
=
,
(λ)
2λ(2λ
+ 1)
Ck (1)

cλ

Combining (3.10) with (3.2) (µ = λ + 1), all factors of k(k + 2λ) and (2λ + 1) cancel identically:
(λ+1)

Φk,2 (t) = −4λcλ

2λ δq(q − 1) Ck−1 (1) 1
k(k + 2λ) C (λ) (1) cλ+1

Z 1
−1

k

×

Z π

(λ+1)
Ck−1 (z)(sin ψ)2 (sin ψ)2λ−1 dψ dx

0

= −2δq(q − 1)

|x − δt|q−2 (1 − x2 )wλ (x)

Z 1
−1

|x − δt|q−2 wλ (x)

Z π
0

(λ+1)

Ck−1 (z)H(sin ψ)2λ−1 dψ dx,

where H = (1 − x2 ) sin2 ψ. Summing against ωk and using (3.5) gives
rβ β−1
1
′
, so
2λ W (z) = − λ P
∞
X
k=1

ωk Φk,2 (t) = q(q − 1)

Z 1
−1

|x − δt|q−2 wλ (x)
10

Z π
0

(λ+1)
k=1 ωk Ck−1 (z) =

P∞

2rδβ β−1
P
H(sin ψ)2λ−1 dψ dx.
λ


Term 3 (k ≥ 2). Using the exact ratios
(λ+2)

Ck−2 (1)
(λ)
Ck (1)

k(k − 1)(k + 2λ)(k + 2λ + 1)
,
4λ(λ + 1)(2λ + 1)(2λ + 3)

=

cλ
cλ+2

=

(2λ + 1)(2λ + 3)
,
4λ(λ + 1)

combining (3.11) with (3.2) (µ = λ + 2) cancels every factor of k as well as (2λ + 1)(2λ + 3):
Φk,3 (t) = q(q − 1)

Z 1
−1

|x − δt|q−2 wλ (x)

Z π
0

(λ+2)

Ck−2 (z)H 2 (sin ψ)2λ−1 dψ dx.

Summing against ωk and applying (3.5) gives
∞
X

(λ+2)

ωk Ck−2 (z) =

k=2

1
r2 β(β − 1) β−2
W ′′ (z) =
P
.
4λ(λ + 1)
λ(λ + 1)

Adding Terms 1, 2, and 3 yields (1.11) and (1.12).
Before proving positivity, we record how the q → 1+ limit of Theorem 1.3 immediately
recovers Congwen Liu’s L∞ theorem [10] as an exact Dirac-delta specialization.
Proposition 3.4 (The q → 1+ Dirac-Delta Limit and Recovery of Liu’s Theorem). Let n ≥ 3,
γ ∈ [1, n − 1], and r ∈ (0, 1). Then t 7→ Jn,1;γ (r, t) belongs to C 2 ([−1, 1]), and for every
t ∈ (−1, 1),
1
∂2
Jn,1;γ (r, t) = 2(1 − δ 2 t2 )λ− 2
2
∂t

Z π
0

fn,1;γ (δt, t, ψ)(sin ψ)2λ−1 dψ.
M

(3.13)

λ
In particular, for Euclidean harmonic functions (γ = 1, where β = −λ and δ = λ+1
r), the
quadratic form becomes a perfect square:
1
∂2
Jn,1;1 (r, t) = 2(1 − δ 2 t2 )λ− 2
2
∂t

Z π
0

2

P −λ−2 δP − rH (sin ψ)2λ−1 dψ
1

x=δt

> 0.

(3.14)

fn,q;γ (x, t, ψ)(sin ψ)2λ−1 dψ. Because
Proof. For q ∈ [1, 2], define Ψq (x, t) := (1 − x2 )λ− 2 0π M
2
2
r ∈ (0, 1), we have 0 < (1−r) ≤ P (x, t, ψ) ≤ (1+r) uniformly on [−1, 1]2 ×[0, π]. Consequently,
fn,q;γ (x, t, ψ) is continuous on the compact product [−1, 1]2 ×[0, π]×[1, 2] and there(x, t, ψ, q) 7→ M
fore uniformly continuous there. Integrating against the finite positive measure (sin ψ)2λ−1 dψ
1
and multiplying by the continuous factor (1 − x2 )λ− 2 shows that the family {Ψq : q ∈ [1, 2]} is
uniformly equicontinuous on [−1, 1]2 and converges uniformly to Ψ1 (x, t) as q → 1+ . Because
q−2
|δt| ≤ |δ| < r < 1, for every fixed t ∈ (−1, 1) the probability-normalized kernel q−1
2 |x − δt|
forms an approximate identity at x = δt as q → 1+ : specifically, for any η ∈ (0, 1 − |δ|),
R

q(q − 1)
|x − δt|q−2 dx = 0,
2
q→1+
|x−δt|>η
Z
q(q − 1)
lim
|x − δt|q−2 dx = lim qη q−1 = 1.
2
q→1+
q→1+
|x−δt|≤η
lim

Z

Hence ∂t2 Jn,q;γ (r, t) converges uniformly on compact subsets of (−1, 1) to 2Ψ1 (δt, t) as q → 1+ ,
while Jn,q;γ (r, t) → Jn,1;γ (r, t) uniformly on [−1, 1]. Passing
to the limit in the integral identity
R t2
Jn,q;γ (r, t2 ) − Jn,q;γ (r, t1 ) − (t2 − t1 )∂t Jn,q;γ (r, t1 ) = t1 (t2 − s)∂s2 Jn,q;γ (r, s) ds establishes C 2
regularity and (3.13).
λ
When γ = 1 and q = 1, we have β = −λ and δ = λ+1
r, so
δ2P 2 +

2rδ(−λ)
r2 (−λ)(−λ − 1) 2
PH +
H = δ 2 P 2 − 2rδP H + r2 H 2 = (δP − rH)2 .
λ
λ(λ + 1)

Since δP − rH does not vanish identically in ψ ∈ (0, π) (at ψ = 0, H = 0 and δP > 0), the
integral in (3.14) is strictly positive.
11


4

Algebraic Positivity Analysis and Proofs of the Main Theorems

fn,q;γ hinges on a single elementary geometric identity showing that
The entire sign structure of M
the ratio τ := H/P always lies in [0, 1].

Lemma 4.1 (Sum-of-Two-Squares
√
√ Geometric Bound). For every x, t ∈ [−1, 1], ψ ∈ [0, π], and
r ∈ (0, 1], with z = xt + 1 − x2 1 − t2 cos ψ, P = 1 − 2rz + r2 , and H = (1 − x2 ) sin2 ψ,
 p

p

P − H = (z − r)2 + x 1 − t2 − t 1 − x2 cos ψ

2

≥ 0.

(4.1)

Consequently, whenever P > 0, the dimensionless ratio τ := H/P satisfies 0 ≤ τ ≤ 1.
√
√
Proof. Expanding the right-hand side of (4.1), the cross terms ±2xt 1 − x2 1 − t2 cos ψ cancel
identically:
 p

p

z 2 + x 1 − t2 − t 1 − x2 cos ψ

2

= x2 t2 + (1 − t2 ) + (1 − x2 ) cos2 ψ (1 − t2 ) + t2


= x2 + (1 − x2 )(1 − sin2 ψ) = 1 − (1 − x2 ) sin2 ψ = 1 − H.
√
√
Adding −2rz + r2 to both sides yields P − H = (z − r)2 + (x 1 − t2 − t 1 − x2 cos ψ)2 ≥ 0.
Define the normalized quadratic polynomial in τ = H/P ∈ [0, 1]:
Qn,q;γ (r; τ ) := δ 2 +

2rδβ
r2 β(β − 1) 2
τ+
τ ,
λ
λ(λ + 1)

(4.2)

fn,q;γ (x, t, ψ) = P β Qn,q;γ (r; H/P ).
so that M

Proposition 4.2 (Three-Regime Pointwise Positivity for Euclidean Harmonic Kernels). Let
n ≥ 3, q > 1, γ = 1, and r ∈ (0, 1]. Then
Qn,q;1 (r; τ ) > 0

for every τ ∈ [0, 1].

(4.3)

1
n−2
λ
n
Proof. For γ = 1, we have λ = n−2
2 ≥ 2 , δ = n r = λ+1 r > 0, and β = 2 (q − 2) + 1 > −λ.
2

r β(β−1)
Write Q(τ ) = A + Bτ + Cτ 2 with A = δ 2 > 0, B = 2rδβ
λ , and C = λ(λ+1) . We partition
q ∈ (1, ∞) into three exhaustive regimes according to the value of β.
r2 β(β−1)
Regime I: q ≥ 2 (β ≥ 1). Here A = δ 2 > 0, B = 2rδβ
λ > 0, and C = λ(λ+1) ≥ 0. Thus
Q(τ ) ≥ A > 0 for all τ ≥ 0.
Regime II: 1 < q ≤ 2 − n2 (−λ < β ≤ 0). Computing the exact discriminant of Q(τ ) gives


4r2 δ 2 β 2 4r2 δ 2 β(β − 1)
4r2 δ 2 β 
−
=
(λ
+
1)β
−
λ(β
−
1)
λ2
λ(λ + 1)
λ2 (λ + 1)
2
2
4r δ β(β + λ)
=
.
λ2 (λ + 1)

∆ := B 2 − 4AC =

(4.4)

Since β ≤ 0 and β + λ = n2 (q − 1) > 0, we have ∆ ≤ 0 (and ∆ < 0 whenever β < 0). Because

B 2
A > 0, completing the square yields Q(τ ) = A τ + 2A
+ −∆
4A > 0 for every τ ∈ R (when β = 0,
Q(τ ) = A > 0).
Regime III: 2 − n2 < q < 2 (0 < β < 1). Here C < 0, so Q is strictly concave on [0, 1]. For
any quadratic Q(τ ) = A + Bτ + Cτ 2 , the exact Bernstein identity
Q(τ ) = (1 − τ ) Q(0) + τ Q(1) + (−C) τ (1 − τ )

12

(4.5)


holds identically. We have Q(0) = δ 2 > 0 and −C > 0. Evaluating the endpoint Q(1) using
λ
δ = λ+1
r and 2λ = n − 2 gives
λ2 r2
2r2 β
r2 β(β − 1)
+
+
(λ + 1)2 λ + 1
λ(λ + 1)
2
h
i
r
3
λ
+
2λ(λ
+
1)β
+
(λ
+
1)β(β
−
1)
=
λ(λ + 1)2
h
i
r2
3
=
λ
+
(λ
+
1)β
(2λ
−
1
+
β)
λ(λ + 1)2
h
i
r2
3
λ
+
(λ
+
1)β
(n
−
3
+
β)
.
=
λ(λ + 1)2

Q(1) =

(4.6)

Since n ≥ 3 implies n − 3 ≥ 0, and λ > 0, β > 0, we obtain Q(1) > 0. By (4.5), Q(τ ) ≥
min{Q(0), Q(1)} > 0 for every τ ∈ [0, 1].
Proof of Theorem 1.1. Case 1: Unit ball Ω = Bn , 1 < p < ∞ (1 < q < ∞). By Proposition 2.2,
t 7→ CBn ,p (ren , larccos t )q is a positive constant multiple of t 7→ Jn,q;1 (r, t). By Theorem 1.3,
fn,q;1 (x, t, ψ) = P β Qn,q;1 (r; H/P ) > 0 at every point (x, ψ) ∈
Lemma 4.1, and Proposition 4.2, M
2
(−1, 1) × (0, π), so ∂t Jn,q;1 (r, t) > 0 for all t ∈ (−1, 1). Since Jn,q;1 (r, t) is continuous on [−1, 1]
and even in t (replacing x 7→ −x and ψ 7→ π − ψ sends z(x, −t, ψ) 7→ z(−x, −t, π − ψ) = z(x, t, ψ)
and |x + δt| 7→ | − x + δt| = |x − δt|), it is strictly convex on [−1, 1]. An even strictly convex
function on [−1, 1] is strictly increasing in |t|, attaining its unique maximum at t = ±1 (l = ±nx )
and its unique minimum at t = 0 (l ⊥ nx ).
Case 2: Unit ball Ω = Bn , p = ∞ (q = 1). By Proposition 3.4, ∂t2 Jn,1;1 (r, t) > 0 for all
t ∈ (−1, 1), giving strict convexity and unique radial maximization on Bn .
Case 3: Half-space Ω = Rn+ , 1 < p ≤ ∞ (1 ≤ q < ∞). By Proposition 2.3,
CRn+ ,p (x, larccos t )q is a positive multiple of Jn,q;1 (1, t) = limr→1− Jn,q;1 (r, t). To prove strict
convexity of t 7→ Jn,q;1 (1, t) on [−1, 1], fix any −1 ≤ t1 < t2 ≤ 1 and θ ∈ (0, 1), and set
tθ := (1 − θ)t1 + θt2 . For any f ∈ C 2 ([−1, 1]), the integral Taylor identity reads
(1 − θ)f (t1 ) + θf (t2 ) − f (tθ ) =

Z t2
t1

Gθ (t1 , t2 ; s) f ′′ (s) ds,

(4.7)

where the Green’s kernel
(

Gθ (t1 , t2 ; s) :=

(1 − θ)(s − t1 ),
θ(t2 − s),

t1 ≤ s ≤ tθ ,
tθ ≤ s ≤ t2 ,

is strictly positive on (t1 , t2 ). Apply (4.7) to f (s) = Jn,q;1 (r, s) for r ∈ [1/2, 1).
If q > 1, choose the compact set E ′ := [−1/2, 0] × [π/2, 3π/4] and restrict the nonnegative
(x, ψ)-integrand of (1.11) to E ′ . For every (s, x, ψ) ∈ [−1, 1] × E ′ we have cos ψ ≤ 0 and |xs| ≤ 21 ,
so
p
p
1
z(x, s, ψ) = xs + 1 − x2 1 − s2 cos ψ ≤ ,
2
and therefore P = 1 − 2rz + r2 ≥ (1 − r)2 + r ≥ 12 for all r ∈ [1/2, 1]. Thus on E ′ , the integrand
1
fn,q;1 (x, s, ψ)(sin ψ)2λ−1 is strictly positive and converges
Gθ (t1 , t2 ; s) |x − δs|q−2 (1 − x2 )λ− 2 M
−
pointwise as r → 1 to its value at r = 1, which is strictly positive on E ′ by Proposition 4.2.
Passing to lim inf r→1− in (4.7) via Fatou’s lemma yields
(1 − θ)Jn,q;1 (1, t1 ) + θJn,q;1 (1, t2 ) − Jn,q;1 (1, tθ ) > 0.
If q = 1, apply the identical Fatou argument to (3.14) over s ∈ [t1 , t2 ] ∩ [−1/2, 1/2] (or any
subinterval of (t1 , t2 ) where |s| ≤ 1 − ε and hence |x| = |δs| ≤ n−2
n < 1) and ψ ∈ [π/2, 3π/4],
13


n−2
2
2
where z(δs, s, ψ) ≤ δs2 ≤ n−2
n < 1, so P = (1 − r) + 2r(1 − z) ≥ 2r(1 − n ) ≥ n > 0 uniformly
2
for all r ∈ [1/2, 1], and (δP − rH) > 0 on a set of positive
measure
(since H = (1 − δ 2 s2 ) sin2 ψ
√
√
varies nonconstantly with ψ while P = 1 − 2rδs2 − 2r 1 − δ 2 s2 1 − s2 cos ψ + r2 is affine in
cos ψ). Hence t 7→ Jn,1;1 (1, t) is strictly convex on [−1, 1] as well.
Case 4: Endpoint p = 1 (q = ∞). For fixed x ∈ Ω and l ∈ Sn−1 , the continuous function
ζ 7→ ⟨∇x PΩ (x, ζ), l⟩ belongs to L1 (∂Ω) ∩ L∞ (∂Ω) (on Bn the boundary Sn−1 is compact; on Rn+ ,
|∇x PRn+ (x, y ′ )| = O(|y ′ |−n ) as |y ′ | → ∞). Consequently,

CΩ,1 (x, l) = ⟨∇x PΩ (x, ·), l⟩ L∞ (∂Ω) = lim CΩ, q (x, l) ≤ lim CΩ, q (x, nx ) = CΩ,1 (x, nx ).
q→∞

q−1

q→∞

q−1

Case 5: Uniqueness of extremal boundary data for 1 < p < ∞. For any nonzero
f ∈ Lp (∂Ω) and u = PΩ [f ], choose l ∈ Sn−1 with |∇u(x)| = ⟨∇u(x), l⟩. By Hölder’s inequality
and part (i),
|∇u(x)| =

Z
∂Ω

f (ζ)⟨∇x PΩ (x, ζ), l⟩ dσ(ζ) ≤ CΩ,p (x, l)∥f ∥Lp (∂Ω) ≤ CΩ,p (x, nx )∥f ∥Lp (∂Ω) .

Equality in the second inequality forces l = ±nx by strict monotonicity in part (i). Equality in
Hölder’s inequality for 1 < p < ∞ then holds if and only if
f (ζ) = c ⟨∇x PΩ (x, ζ), nx ⟩

q−1

sgn ⟨∇x PΩ (x, ζ), nx ⟩


a.e. on ∂Ω

for some c ∈ R \ {0}.
Proof of Theorem 1.2. For hyperbolic-harmonic functions, γ = n − 1, so (1.9) gives δ = 0 and
β = (n − 1)(q − 1). Substituting δ = 0 into Theorem 1.3 collapses the quadratic form (1.12) to a
single term:
2
fn,q;n−1 (x, t, ψ) = r β(β − 1) P β−2 H 2 .
M
(4.8)
λ(λ + 1)
For q > 1 and r ∈ (0, 1), P > 0 everywhere and H > 0 on (−1, 1) × (0, π), so the sign of
∂t2 Jn,q;n−1 (r, t) is identically the sign of β(β − 1):
n
• If 1 < p < n, then q > n−1
, so β = (n − 1)(q − 1) > 1 and β(β − 1) > 0. Thus
2
∂t Jn,q;n−1 (r, t) > 0 on (−1, 1), proving strict convexity and unique radial maximization on
Bn . Passing to r → 1− via the exact Fatou argument of Theorem 1.1 (Case 3, on the same
set E ′ = [−1/2, 0] × [π/2, 3π/4] where H ≥ 83 and P ≥ 12 ) establishes strict convexity on
Hn . Letting q → ∞ gives radial dominance at p = 1.
n
• If n < p < ∞, then 1 < q < n−1
, so 0 < β < 1 and β(β − 1) < 0. Thus ∂t2 Jn,q;n−1 (r, t) < 0
on (−1, 1), proving strict concavity on Bn and (via Fatou applied to −Jn,q;n−1 ) strict
concavity on Hn ; since J is even in t, the maximum is attained uniquely at t = 0 (l ⊥ nx ).
n
• If p = n (q = n−1
, β = 1), then ∂t2 Jn,q;n−1 (r, t) ≡ 0; by evenness and C 2 regularity,
Jn,q;n−1 (r, t) is constant in t ∈ [−1, 1] for all r ∈ (0, 1] (including r = 1 by (2.5)). If p = ∞
(q = 1, β = 0, δ = 0), Proposition 3.4 gives ∂t2 Jn,1;n−1 (r, t) ≡ 0, so CΩ,∞;h (x, l) is again
independent of l.

This completes the proof of Theorem 1.2.
Proof of Theorem 1.4. Fix n ≥ 3 and γ ∈ [1, n − 1). Set κ := n−1−γ
n−1+γ ∈ (0, 1), so δ = κr > 0.
2
Recall Qn,q;γ (r; τ ) = A + Bτ + Cτ from (4.2).
2n
Regime I (β ≥ 1, i.e., q ≥ n−1+γ
). Since δ > 0 and β ≥ 1, we have A > 0, B > 0, C ≥ 0,
so Qn,q;γ (r; τ ) > 0 on [0, 1].

14


2(n−1)
Regime II (β ≤ 0, i.e., 1 ≤ q ≤ n−1+γ
). Observe that the discriminant calculation (4.4)
used no specific formula for δ: for every γ ∈ [1, n − 1),

∆ = B 2 − 4AC =

4r2 δ 2 β(β + λ)
.
λ2 (λ + 1)

Furthermore, since q ≥ 1 and γ ≥ 1,
β+λ=

(n − 1 + γ)q − n
(n − 1 + γ)(q − 1) + (γ − 1)
=
≥ 0,
2
2

with strict inequality whenever q > 1 or γ > 1. Hence ∆ ≤ 0, proving Qn,q;γ (r; τ ) > 0 for all
τ ∈ [0, 1] when q > 1 (and ≥ 0 with strict integral positivity in (3.13) at q = 1). This proves
part (ii).
2(n−1)
2n
Regime III (0 < β < 1, i.e., n−1+γ
< q < n−1+γ
). Here C < 0 and Q(0) = κ2 r2 > 0. To
analyze the endpoint Q(1) as a function of β, clear denominators by setting K := n − 1 − γ,
S := n − 1 + γ (so κ = K/S) and multiplying Q(1)/r2 by n(n − 2)S 2 = 4λ(λ + 1)S 2 > 0:
4λ(λ + 1)S 2

Q(1)
= n(n − 2)K 2 + 4nKSβ + 4S 2 β(β − 1)
r2
= 4S 2 β 2 + 4S(nK − S)β + n(n − 2)K 2
= 2Sβ + nK − S

2

h

i

+ n(n − 2)K 2 − (nK − S)2 .

Expanding the bracketed discriminant term in (n, γ) yields the exact identity
Dγ (n) := n(n − 2)K 2 − (nK − S)2 = −(4n + 1)γ 2 + (4n2 − 6n + 2)γ − (n − 1)2 .

(4.9)

The quadratic Dγ (n) has discriminant 16n(n − 2)(n − 1)2 > 0 and roots
(n − 1) 2n − 1 ± 2 n(n − 2)
γ± (n) =
.
4n + 1
p


Note that γ− (n) < 1 (since D1 (n) = n(3n − 8) > 0 for all n ≥ 3) and γ+ (n) = γconv (n) ∈ (1, n− 1)
(since Dn−1 (n) = −4(n − 1)2 < 0). Therefore Dγ (n) ≥ 0 for every γ ∈ [1, γconv (n)], which implies
Q(1) ≥ 0 for every β ∈ (0, 1). By the Bernstein identity (4.5),
Q(τ ) = (1 − τ ) κ2 r2 + τ Q(1) + (−C) τ (1 − τ ) > 0
for every τ ∈ [0, 1), and Q(1) ≥ 0 at τ = 1. Since
everywhere on [−1, 1] × [0, π]
√ H < P almost
√
2
(by Lemma 4.1, H = P requires z = r and x 1 − t = t 1 − x2 cos ψ, a measure-zero set),
fn,q;γ > 0 almost everywhere and strictly on the compact set E ′ of Theorem 1.1 (where z ≤ 1/2
M
and H < P ). Thus strict convexity and radial/normal dominance hold on both Bn and Rn+ for
all p ∈ (1, ∞] (and radial dominance at p = 1 via q → ∞), proving part (i).
For part (iii), when γ ∈ (γconv (n), n − 1) we have Dγ (n) < 0, and the unique minimizer
2
2
β∗ := S−nK
= (n+1)γ−(n−1)
satisfies 0 < β∗ < 1: indeed, β∗ > 0 holds whenever γ > (n−1)
2S
n+1 ,
2(n−1+γ)
2

2

(n−1)
and γconv (n) > (n−1)
n+1 for all n ≥ 3 (the lower bound n+1 equals 1 at n = 3, whereas
√
2(5+2 3)
13

2

γconv (3) =
≈ 1.3022 > 1, and D(n−1)2 /(n+1) (n) = 4n(n−2)(n−1)
> 0 for all n ≥ 3).
(n+1)2
Hence Q(1) < 0 at β = β∗ . To prove global tangential reversal strictly below γ = n − 1,
n
fix any n ≥ 3, r ∈ (0, 1), and q ∈ (1, n−1
). By Theorem 1.2(ii), at γ = n − 1 we have the
strict inequality Jn,q;n−1 (r, 1) < Jn,q;n−1 (r, 0). Since (1 − r)2 ≤ P ≤ (1 + r)2 uniformly on
[−1, 1] × [0, π], dominated convergence implies that γ 7→ Jn,q;γ (r, t) is continuous on [1, n − 1] for
every t ∈ [−1, 1]. Consequently, there exists ε = ε(n, q, r) > 0 such that Jn,q;γ (r, 1) < Jn,q;γ (r, 0)
for every γ ∈ (n − 1 − ε, n − 1]. As a concrete numerical illustration, at n = 3, γ = 7/4, q = 4/3
(β = 1/2), and r = 7/10, 55-digit evaluation yields J3,4/3;7/4 (7/10, 1)/J3,4/3;7/4 (7/10, 0) =
0.98624519 · · · < 1.
15


5

Explicit Sharp Constants and Formal Verification

Theorem 1.1 provides explicit integral formulas for the sharp gradient constant CΩ,p (x) in all
dimensions n ≥ 3 and all p ∈ [1, ∞]. In the half-space Rn+ , taking l = en yields
1/q

2 ωn−1
CRn+ ,p (x) =
ωn 1+ n−1
xn p

ρ2 − (n − 1)

0

(1 + ρ2 )q( 2 +1)

n

!1/q

q

Z ∞

n−2

ρ

dρ

,

1 < p ≤ ∞,

(5.1)

and at p = 1, CRn+ ,1 (x) = 2(n−1)
. At p = 2 (q = 2), Parseval’s identity (or direct Beta integration)
ωn xn
n
gives the classical ratio CRn+ ,2 (x, en )2 /CRn+ ,2 (x, e1 )2 = n − 1. Table 1 reports high-precision values
of the half-space radial-to-tangential ratio Rn,p := CRn+ ,p (x, en )/CRn+ ,p (x, e1 ) and the convexity
threshold γconv (n) across dimensions n = 3, 4, 5.
Table 1: Half-space radial-to-tangential ratios Rn,p = CRn+ ,p (x, en )/CRn+ ,p (x, e1 ) > 1 for Euclidean
harmonic functions (γ = 1) and the exact convexity threshold γconv (n) from Theorem 1.4.
n

γconv (n)

Rn,∞ (q = 1)

Rn,3 (q = 3/2)

3
4
5

1.30216948
2.23356252
3.18970794

1.20919958
1.29903811
1.34876443

1.19227113
1.39401051
1.57357035

Rn,2 (q = 2)
√
√2 ≈ 1.41421356
3 ≈ 1.73205081
2.00000000

Rn,3/2 (q = 3)
1.69977749
2.10611468
2.44044814

Scope of Independent Formal and Computational Verification. To support independent auditing, an accompanying open-source verification suite (MIT license, available
at https://github.com/lluiseriksson/lp-khavinson-conjecture-all-dimensions) separates the machine-checked algebraic core from the high-precision numerical checks of the analytic
reductions. Specifically, the analytic steps of Sections 2 to 4 (Gegenbauer series convergence,
Gegenbauer product formula, integration by parts, Fubini, dominated convergence, and Fatou’s
lemma) are proved in prose in this manuscript, while four independent verification layers certify
the algebraic core and cross-check the analytic identities:
(a) Lean 4.36.0 machine-checked algebraic core (lean/KhavinsonLp.lean): 20 universally
quantified integer/rational theorems proved in Init-only Lean 4.36.0 with zero Mathlib imports, zero sorry, admit, or native_decide, compiled with -DwarningAsError=true, and
audited to depend only on the axioms {propext, Quot.sound} (zero Classical.choice).
This layer formally certifies the algebraic identities and positivity bounds: Lemma 4.1, the
exact completing-the-square identities, the Bernstein decomposition, Proposition 4.2 across
all three regimes, the hyperbolic sign trichotomy of Theorem 1.2, the exact identity (4.9)
and Regime I, II, III positivity for Theorem 1.4, the Rodrigues Pochhammer cancellations,
and the n = 2 algebraic barrier witness. It does not formalize the measure-theoretic or
analytic limit steps.
(b) Zero-float exact rational verification (verify/verify_zero_float.py): 11,573 exact Qarithmetic checks passing a strict AST audit of (0, 0, 0) (zero floating-point literals, zero
float() calls, zero floating-point module imports), verifying Lemma 2.1, Lemma 4.1,
symbolic Q[x] Rodrigues identities (Lemma 3.2), all three Euclidean regimes, all ChenKalaj-Melentijević open checkerboard gaps, 30-digit certified rational brackets for γconv (n),
and geometric tail bounds for Lemma 3.1.
(c) 55-digit transcendental verification (verify/hp_check.py): mpmath verification matching
the exact three-term master identity (1.11), the q → 1+ Dirac-delta limit (3.14), and the
stereographic half-space identity (2.4) against independent high-order finite differences and
direct Rn−1 quadrature to more than 25 decimal digits.
16


(d) Unit and adversarial regression suite (tests/test_verify.py): executed under pytest -W
error, including adversarial negative controls verifying that the n = 2 barrier, hyperbolic
tangential regime, γ > γconv (n) violation, tampered Rodrigues eigenvalues, and floatingpoint injections are reliably detected.

References
[1] G. E. Andrews, R. Askey, and R. Roy, Special Functions, Encyclopedia of Mathematics and
its Applications, Vol. 71, Cambridge University Press, Cambridge, 1999.
[2] S. Chen, D. Kalaj, and P. Melentijević, Khavinson problem for hyperbolic harmonic mappings
in Hardy space, Potential Anal. 59 (2023), 1205-1234.
[3] D. Kalaj, A proof of Khavinson’s conjecture in R4 , Bull. Lond. Math. Soc. 49 (2017), 561-570.
[4] D. Kalaj and M. Marković, Optimal estimates for the gradient of harmonic functions in the
unit disk, Complex Anal. Oper. Theory 7 (2013), 1167-1183.
[5] D. Khavinson, An extremal problem for harmonic functions in the ball, Canad. Math. Bull.
35 (1992), 218-220.
[6] G. Kresin and V. Maz’ya, Sharp pointwise estimates for directional derivatives of harmonic
functions in a multidimensional ball, J. Math. Sci. (N.Y.) 169 (2010), 167-187.
[7] G. Kresin and V. Maz’ya, Optimal estimates for the gradient of harmonic functions in the
multidimensional half-space, Discrete Contin. Dyn. Syst. 28 (2010), 425-440.
[8] G. Kresin and V. Maz’ya, Sharp real-part theorems in the upper half-plane and similar
estimates for harmonic functions, J. Math. Sci. (N.Y.) 179 (2011), 144-163.
[9] G. Kresin and V. Maz’ya, Maximum Principles and Sharp Constants for Solutions of
Elliptic and Parabolic Systems, Mathematical Surveys and Monographs, Vol. 183, American
Mathematical Society, Providence, RI, 2012.
[10] C. Liu, A proof of the Khavinson conjecture, Math. Ann. 380 (2021), 719-732.
[11] P. Melentijević, A proof of the Khavinson conjecture in R3 , Adv. Math. 352 (2019), 10441065.
[12] P. Melentijević, Holomorphic and harmonic functions in Khavinson-type extremal problems,
in Recent Progress in Function Theory and Operator Theory, Contemp. Math., Amer. Math.
Soc., 2024.
[13] M. Stoll, Harmonic and Subharmonic Function Theory on the Hyperbolic Ball, London
Mathematical Society Lecture Note Series, Vol. 431, Cambridge University Press, Cambridge,
2016.
[14] G. Szegő, Orthogonal Polynomials, 4th ed., American Mathematical Society Colloquium
Publications, Vol. 23, American Mathematical Society, Providence, RI, 1975.

17
