# The Hollenbeck and Verbitsky conjecture on analytic and co-analytic projections fails for every 4/3 < p < 2

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7FGQDZ6MHR9EYVZA/](https://airr.science/papers/ARR-2026-7FGQDZ6MHR9EYVZA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7FGQDZ6MHR9EYVZA/ARR-2026-7FGQDZ6MHR9EYVZA-v1.pdf](https://airr.science/papers/ARR-2026-7FGQDZ6MHR9EYVZA/ARR-2026-7FGQDZ6MHR9EYVZA-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7FGQDZ6MHR9EYVZA` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical analysis, Harmonic analysis, Complex analysis
- **Keywords:** Riesz projection, Hollenbeck-Verbitsky conjecture, plurisubharmonic minorants, Poletsky disc envelope, trigonometrically convex functions, sharp constants, harmonic analysis, interval arithmetic, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.63/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267fgqdz6mhr9eyvza.v1](https://n2t.net/ark:/77985/a1arr20267fgqdz6mhr9eyvza.v1)

## How to Cite

> Lluis Eriksson (2026). The Hollenbeck and Verbitsky conjecture on analytic and co-analytic projections fails for every 4/3 < p < 2. AIRR.SCIENCE, ARR-2026-7FGQDZ6MHR9EYVZA (v1). https://airr.science/papers/ARR-2026-7FGQDZ6MHR9EYVZA/

```bibtex
@article{arr_2026_7fgqdz6mhr9eyvza,
  author  = {Lluis Eriksson},
  title   = {{The Hollenbeck and Verbitsky conjecture on analytic and co-analytic projections fails for every 4/3 < p < 2}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7FGQDZ6MHR9EYVZA (v1)},
  url     = {https://airr.science/papers/ARR-2026-7FGQDZ6MHR9EYVZA/},
}
```

## Abstract

Let P_+ be the Riesz projection on L^p(T) and P_- = I - P_+. In 2010 Hollenbeck and Verbitsky conjectured that for 1 < p < 2 and 0 < s < sec^2(pi/(2p)) the best constant in ||(|P_+ f|^s + |P_- f|^s)^(1/s)||_p <= A_{p,s} ||f||_p is 2^(1/s)/(2 cos(pi/(2p))). This was proved by Melentijevic for 1 < p <= 4/3 and by Jaguzovic for 4/3 < p < 2 and s <= p/(p-1). We show that the conjecture is false for every p in (4/3, 2). More precisely, for 1 < p <= 2 we prove that the conjectured inequality holds if and only if a single explicit inequality Phi_{p,s}(r, t) >= 0 in two real variables holds; the proof combines Poletsky's disc envelope theorem, the symmetries of the problem, and a Sturm comparison argument for trigonometrically convex functions. We then compute the quartic Taylor coefficient of Phi_{p,s} at its touching point for s = sec^2(pi/(2p)) in closed form, and show that it vanishes exactly at p = 4/3 and is negative on (4/3, 2). Consequently, for each p in (4/3, 2) there is a threshold s*(p) with p/(p-1) <= s*(p) < sec^2(pi/(2p)) such that the conjectured constant is correct if and only if s <= s*(p). This explains why p = 4/3 appeared as a barrier in the literature. All numerical claims are certified with Arb ball arithmetic, the exact algebra is checked in Lean 4, and the code is public.

## Full Text

AIRR.SCIENCE · ARR-2026-7FGQDZ6MHR9EYVZA v1 [Mathematics] 13 Dec 2026

THE HOLLENBECK AND VERBITSKY CONJECTURE ON ANALYTIC
AND CO-ANALYTIC PROJECTIONS FAILS FOR EVERY 4/3 < p < 2
LLUIS ERIKSSON
Abstract. Let P+ be the Riesz projection on Lp (T) and P− = I − P+ . In 2010 Hollenbeck
π
and Verbitsky conjectured that for 1 < p < 2 and 0 < s < sec2 2p
the best constant in
π
). This was proved by Melentijević for
∥(|P+ f |s + |P− f |s )1/s ∥p ≤ Ap,s ∥f ∥p is 21/s /(2 cos 2p
1 < p ≤ 4/3 and by Jaguzović for 4/3 < p < 2 and s ≤ p/(p − 1). We show that the conjecture
is false for every p ∈ (4/3, 2). More precisely, for 1 < p ≤ 2 we prove that the conjectured
inequality holds if and only if a single explicit inequality Φp,s (r, t) ≥ 0 in two real variables
holds; the proof combines Poletsky’s disc envelope theorem, the symmetries of the problem
and a Sturm comparison argument for trigonometrically convex functions. We then compute
π
the quartic Taylor coefficient of Φp,s at its touching point for s = sec2 2p
in closed form, and
show that it vanishes exactly at p = 4/3 and is negative on (4/3, 2). Consequently, for each
π
p ∈ (4/3, 2) there is a threshold s∗ (p) with p/(p − 1) ≤ s∗ (p) < sec2 2p
such that the conjectured
∗
constant is correct if and only if s ≤ s (p). This explains why p = 4/3 appeared as a barrier in
the literature. All numerical claims are certified with Arb ball arithmetic, the exact algebra is
checked in Lean 4, and the code is public.

1. Introduction
P
For f ∈ Lp (T) with Fourier series n∈Z fˆ(n)ζ n let P+ f = n≥0 fˆ(n)ζ n and P− f = f −P+ f =
P
π
n
p
ˆ
n<0 f (n)ζ . The norm of P+ on L (T) is 1/ sin p ; this was conjectured by Gohberg and Krupnik [2] and proved by Hollenbeck and Verbitsky [3], who in fact showed ∥ max(|P+ f |, |P− f |)∥p ≤
∥f ∥p / sin πp for 1 < p ≤ 2 by the method of plurisubharmonic minorants; the case p > 2 of this
stronger inequality is in [4]. In [4] they considered the whole scale
P

(1)

(|P+ f |s + |P− f |s )1/s Lp (T) ≤ Ap,s ∥f ∥Lp (T) ,

1 < p < ∞, 0 < s < ∞,

and formulated the following conjecture (see [9, (5), (6)] and [5]).
Conjecture 1.1 (Hollenbeck and Verbitsky, 2010). The best constant in (1) is
Ap,s =

21/s
π
2 cos 2p

π
(1 < p < 2, 0 < s < sec2 2p
),

Ap,s =

21/s
π
2 sin 2p

π
(2 < p < ∞, 0 < s < csc2 2p
).

The constant comes from real valued f , for which the best constant is known for all s by
Verbitsky’s theorem [12]. The conjecture was proved for s = 2 by Kalaj [6], in several ranges by
π
Melentijević and Marković [10], for all p ≥ 2 and for 1 < p ≤ 4/3, s ≤ sec2 2p
by Melentijević [9],
π
2
who also showed that sec 2p is the sharp cutoff in that range, and for 4/3 < p < 2, s ≤ p/(p − 1)
by Jaguzović [5]. Jaguzović writes that the range s ≤ p/(p − 1) is the best possible for his
method of proving the underlying elementary inequality, and that he believes the conjecture to
π
be true. The only open case was therefore 4/3 < p < 2 and p/(p − 1) < s < sec2 2p
. We settle it:
Date: December 13, 2026.
1


2

LLUIS ERIKSSON

the conjecture fails there for every p, and we determine exactly where the conjectured constant
is correct.
1.1. Notation. Throughout, 1 < p ≤ 2, s > 0, ρ = p/2 and


cp = 2 cos

π −p
,
2p

τp = tan

π
,
2p

σ(p) = sec2

π
.
2p

For r ≥ 0 and |t| ≤ π put
 1 + r s p/s

pt
.
2
2
This is the function of [5, (2)] and [9, (17)]. We write HVp,s for the statement that (1) holds
π
with Ap,s = 21/s /(2 cos 2p
) for all f ∈ Lp (T).

(2)

Φp,s (r, t) = cp (1 + r2 + 2r cos t)p/2 −

− τp rp/2 cos

1.2. Main results.
Theorem 1.2 (characterization). Let 1 < p ≤ 2 and s > 0. Then HVp,s holds if and only if
Φp,s (r, t) ≥ 0 for all 0 ≤ r ≤ 1 and 0 ≤ t ≤ π.
The implication from Φp,s ≥ 0 to HVp,s is the minorant method of [9, 5]. The new part is the
converse: no other plurisubharmonic minorant, however complicated, can do better than the
minorant τp Re (zw)p/2 . In fact the proof shows that HVp,s , the existence of a plurisubharmonic
minorant of the function G in (3) that is not identically −∞, and Φp,s ≥ 0 are all equivalent;
HVp,s enters only to guarantee that the largest minorant is not identically −∞.
Theorem 1.3 (failure of the conjecture). For every p ∈ (4/3, 2) there is ε > 0 such that HVp,s
fails for all s > σ(p) − ε. In particular Conjecture 1.1 is false for every p ∈ (4/3, 2).
Theorem 1.4 (the exact range). For 1 < p < 2 let s∗ (p) = sup{s > 0 : Φp,s ≥ 0 on [0, 1]×[0, π]}.
Then HVp,s holds if and only if s ≤ s∗ (p). Moreover s∗ (p) = σ(p) for 1 < p ≤ 4/3, while
p
≤ s∗ (p) < σ(p)
p−1

for

4
< p < 2.
3

Numerically s∗ (p) lies strictly inside the open interval; for instance s∗ (3/2) = 3.95735 . . .
while p/(p − 1) = 3 and σ(3/2) = 4. Table 1 lists values together with rigorously certified upper
bounds.
Remark 1.5. Theorem 1.3 is driven by a single number. At s = σ(p) the second order Taylor
term of Φp,s at its touching point (r, t) = (1, π/p) degenerates, and the sign of the next term is
the sign of
!
π
ρ sin2 2p
cos πp
(ρ − 1)2
Q(p) = −
.
π
π +
π
16 cos4 2p
6 cos2 2p
2(ρ − 1) sin2 2p
− cos πp
We show Q(4/3) = 0, Q < 0 on (4/3, 2) and Q > 0 on [4/3 − 1/25, 4/3); for example Q(3/2) =
−3/32. Thus the barrier p = 4/3 in [9] is not an artefact of the method: it is exactly where the
conjecture stops being true. The coefficient Q only governs the local mechanism near (1, π/p)
at s = σ(p); for s < σ(p) the first negativity of Φp,s can occur far from the touching point (for
p ≥ 1.7 it occurs at t = 0), so s∗ (p) is not determined by Q alone.
π
Remark 1.6. For real valued f the constant 21/s /(2 cos 2p
) is correct for every s [12], so the
extremal functions behind Theorem 1.3 are genuinely complex. For s∗ (p) < s < σ(p) the true
value of Ap,s is strictly larger than the conjectured one; we do not determine it.


THE HOLLENBECK AND VERBITSKY CONJECTURE FAILS FOR 4/3 < p < 2

3

2. Preliminaries
2.1. The function G and its symmetries. Put
(3)

G(z, w) = cp |z + w̄|p −

 |z|s + |w|s p/s

2

(z, w) ∈ C2 .

,

Since App,s = 2p/s cp , the inequality HVp,s for a function f is equivalent to T G(P+ f, P− f ) dm ≥ 0,
where m is normalized Lebesgue measure. G is continuous and has the following symmetries:
R

(S1) G(eiα z, e−iα w) = G(z, w) for α ∈ R, because eiα z + e−iα w = eiα (z + w̄);
(S2) G(λz, λw) = λp G(z, w) for λ > 0;
(S3) G(w, z) = G(z, w), because |w + z̄| = |z + w̄|.
The maps in (S1), (S2), (S3) are complex linear automorphisms of C2 . A direct computation
gives, for r > 0 and |t| ≤ π,
(4)

G(1, reit ) − τp rρ cos(ρt) = Φp,s (r, t),

and Φp,s (1/r, t) = r−p Φp,s (r, t), so that Φp,s ≥ 0 on [0, 1] × [0, π] is equivalent to Φp,s ≥ 0 on
[0, ∞) × [−π, π] (the function is even in t). On the circle |w| = 1, z = 1,
(5)

m0 (θ) := G(1, eiθ ) =

 cos(θ/2) p
π
cos 2p

− 1,

|θ| ≤ π,

so that m0 (±π/p) = 0 and m′0 (π/p) = −ρτp .
2.2. Poletsky’s theorem. Let Ax be the set of holomorphic maps φ from a neighbourhood of
D into C2 with φ(0) = x. For an upper semicontinuous u : C2 → [−∞, ∞) define
Z 2π

Eu (x) = inf

φ∈Ax 0

u(φ(eiθ ))

dθ
.
2π

Theorem 2.1 (Poletsky [11], Bu and Schachermayer [1]; see also [7]). Eu is either plurisubharmonic or identically −∞, and it is the largest plurisubharmonic function on C2 that is ≤ u.
(Here u is upper semicontinuous on the connected domain C2 .)
2.3. Trigonometrically convex functions. For 0 < ρ ≤ 1 we use the following facts. They
are classical (see [8, Lecture 8]); we include short proofs in the form needed.
Lemma 2.2. Let 0 < ρ ≤ 1 and let h be a 2π periodic function such that U (reiθ ) = rρ h(θ)
is subharmonic and not identically −∞ on C \ {0}. Then h is real valued and continuous, it
has one sided derivatives h′± everywhere with h′+ ≥ h′− , and the distribution µ = h′′ + ρ2 h is a
positive measure. Moreover:
(a) h(θ) + h(θ + π/ρ) ≥ 0 for every θ; if equality holds then µ vanishes on (θ, θ + π/ρ), so
h′′ + ρ2 h = 0 there.
(b) For every θ0 and θ0 ≤ θ < θ0 + π/ρ, h(θ) ≥ h(θ0 ) cos ρ(θ − θ0 ) + ρ−1 h′+ (θ0 ) sin ρ(θ − θ0 ).
(b′ ) For every θ0 and θ0 − π/ρ < θ ≤ θ0 , h(θ) ≥ h(θ0 ) cos ρ(θ0 − θ) − ρ−1 h′− (θ0 ) sin ρ(θ0 − θ).
Proof. Since U ∈ L1loc , h ∈ L1 (T). In polar coordinates ∆U = rρ−2 (h′′ + ρ2 h) in the sense
of distributions on C \ {0} (test against ψ(r)χ(θ)), hence µ = h′′ + ρ2 h ≥ 0 is a positive
Radon measure on the circle. Then h′′ = µ − ρ2 h is a measure, h′ has bounded variation, and
h agrees almost everywhere with a continuous function h̃ having one sided derivatives,
with
R
′
′
−1
h̃+ − h̃− = µ({θ}) ≥ 0. A subharmonic function satisfies U (x) = limδ→0 |B(x, δ)|
B(x,δ) U ,
ρ
and these averages converge to r h̃(θ) by continuity; hence h = h̃ everywhere.


4

LLUIS ERIKSSON

For φ ∈ C 2 and a < b we have the Lagrange identity
Z

(6)
(a,b)


′

′

b−

φ dµ = φ h − φ h a+ +

Z b

(φ′′ + ρ2 φ) h dθ,

a

where h′ (a+) = h′+ (a) and h′ (b−) = h′− (b). For (a) take a = θ, b = θ + π/ρ and φ(x) =
sin ρ(x − θ), which is positive
on (a, b), vanishes at a, b and satisfies φ′′ + ρ2 φ = 0, φ′ (a) = ρ,
R
′
φ (b) = −ρ; (6) gives (a,b) φ dµ = ρ (h(a) + h(b)). For (b) let g be h minus the sinusoid on
′ (θ ) = 0. Apply (6) to
the right hand side; then g ′′ + ρ2 g = µ on (θ0 , θ), g(θ0 ) = 0 and g+
0
g with
a
=
θ
,
b
=
θ
and
φ(x)
=
sin
ρ(θ
−
x)
≥
0:
since
φ(b)
=
0
and
φ′ (b) = −ρ, we get
0
R
′
□
0 ≤ φ dµ = ρ g(θ). Part (b ) follows from (b) applied to θ 7→ h(−θ).
3. Proof of Theorem 1.2
3.1. Sufficiency. This is the argument of [9, 5]; we recall it. Let
E(z, w) = τp |zw|ρ cos(ρ arg(zw)),

arg ∈ (−π, π].

The function V (ζ) = |ζ|ρ cos(ρ arg ζ) is harmonic off the negative axis; near the negative axis
it is the maximum of the two harmonic branches of Re ζ ρ (because 0 < ρ ≤ 1), and its circle
means about 0 are rρ sin(ρπ)/(ρπ) ≥ 0. Hence V is subharmonic on C and E = τp V (zw) is
plurisubharmonic. By (S1), (S2) and (4), Φp,s ≥ 0 is equivalent to G ≥ E on {zw ̸= 0}, and
G(z, 0) = G(0, z) = Φp,s (0, 0) |z|p ≥ 0 = E(z, 0). Let f be a trigonometric polynomial, F1 = P+ f
and F2 = P− f , both extended holomorphically to D, with F2 (0) = 0. Then ξ 7→ E(F1 (ξ), F2 (ξ))
is subharmonic and
Z
T

G(P+ f, P− f ) dm ≥

Z

E(F1 , F2 ) dm ≥ E(F1 (0), 0) = 0.

T

For general f ∈ Lp choose trigonometric polynomials fn → f in Lp . Since P± are bounded
on Lp , a subsequence of (P+ fn , P− fn ) converges almost everywhere to (P+ f, P− f ), and Fatou’s
lemma applied to the nonnegative functions (|P+ fn |s + |P− fn |s )p/s gives
∥(|P+ f |s + |P− f |s )1/s ∥p ≤ lim inf Ap,s ∥fn ∥p = Ap,s ∥f ∥p .
n→∞

3.2. Necessity. Assume HVp,s . Let E ∗ = EG be the disc envelope of Theorem 2.1.
Step 1: E ∗ (a, 0) ≥ 0 for all a ∈ C. Let φ = (F1 , F2 ) ∈ A(a,0) and f = F1 + F2 on T.

Since
= 0, P+ f = F1 and P− f = F2 on T, so HVp,s gives
F
R 1 , F2 are holomorphic near D and F2 (0)
G ◦ φ dm ≥ 0. Taking the infimum, E ∗ (a, 0) ≥ 0. In particular E ∗ ̸≡ −∞, so by Theorem 2.1
E ∗ is plurisubharmonic, E ∗ ≤ G, it is locally integrable, and it is not identically −∞ on any
nonempty open set.
Step 2: symmetries. If T is one of the automorphisms in (S1) or (S3), then E ∗ ◦ T is
plurisubharmonic and ≤ G ◦ T = G, so E ∗ ◦ T ≤ E ∗ ; applying this to T −1 gives E ∗ ◦ T = E ∗ .
Similarly (S2) gives E ∗ (λz, λw) = λp E ∗ (z, w) for λ > 0.
Step 3: convexity across the fibres of zw. Fix θ and consider the entire map λ 7→ (eλ , e−λ eiθ ).
The function λ 7→ E ∗ (eλ , e−λ eiθ ) is subharmonic or ≡ −∞, and by (S1) it depends only on Re λ.
A subharmonic function of Re λ alone is convex; if it took the value −∞ at one point it would
be −∞ on a whole line, which is not polar, so it would be ≡ −∞. Thus vθ (x) = E ∗ (ex , e−x eiθ )
is either ≡ −∞ or a finite convex function of x ∈ R. By (S3) and then (S1) with α = −θ,
vθ (−x) = E ∗ (e−x , ex eiθ ) = E ∗ (ex eiθ , e−x ) = E ∗ (ex , e−x eiθ ) = vθ (x),
so vθ is even and therefore vθ (x) ≥ vθ (0) =: h(θ) for all x.
Step 4: the trace on |z| = |w| is trigonometrically convex. Let U (ζ) = E ∗ (ζ 1/2 , ζ 1/2 ) for ζ ̸= 0.
The two square roots differ by the map (z, w) 7→ (−z, −w), which is (S1) with α = π, so U


THE HOLLENBECK AND VERBITSKY CONJECTURE FAILS FOR 4/3 < p < 2

5

is well defined; on every disc in C \ {0} it is the composition of E ∗ with a holomorphic map,
so U is subharmonic or ≡ −∞ on the connected set C \ {0}. By (S2) and (S1), U (reiθ ) =
rρ E ∗ (eiθ/2 , eiθ/2 ) = rρ E ∗ (1, eiθ ) = rρ h(θ). If U ≡ −∞ then h ≡ −∞, so every vθ ≡ −∞ by Step
3, and by (S1), (S2) E ∗ = −∞ on the dense open set {zw ̸= 0}, contradicting Step 1. Hence
Lemma 2.2 applies to h with ρ = p/2 ∈ (1/2, 1].
Step 5: pinning. Since E ∗ ≤ G, (5) gives h ≤ m0 on [−π, π], in particular h(±π/p) ≤ 0. Since
π/ρ = 2π/p, Lemma 2.2(a) with θ = −π/p gives h(−π/p) + h(π/p) ≥ 0; hence h(±π/p) = 0,
equality holds in (a), and h′′ + ρ2 h = 0 on (−π/p, π/p). As cos(ρπ/p) = 0 and sin(±ρπ/p) = ±1,
we get h(θ) = A cos ρθ on [−π/p, π/p] for some A ∈ R. Next, A sin(ρε) = h(π/p − ε) ≤
m0 (π/p − ε) = ρτp ε + o(ε), so A ≤ τp . On the other side, h′− (π/p) = −Aρ, so h′+ (π/p) ≥ −Aρ,
and Lemma 2.2(b) with θ0 = π/p gives
−A sin(ρε) ≤ h(π/p + ε) ≤ m0 (π/p + ε) = −ρτp ε + o(ε),
so A ≥ τp . Therefore A = τp and h′+ (π/p) ≥ −ρτp . Since p ≤ 2 < 3 we have π − π/p < 2π/p =
π/ρ, and Lemma 2.2(b) with θ0 = π/p yields, for π/p ≤ θ ≤ π,
h(θ) ≥ ρ−1 h′+ (π/p) sin ρ(θ − π/p) ≥ −τp sin ρ(θ − π/p) = τp cos ρθ.
In the same way Lemma 2.2(b′ ) with θ0 = −π/p, where h′− (−π/p) ≤ h′+ (−π/p) = ρτp , gives
h(θ) ≥ τp cos ρθ for −π ≤ θ ≤ −π/p. Altogether
h(θ) ≥ τp cos ρθ

(7)

(|θ| ≤ π).

Step 6: conclusion. Let r > 0, |θ| ≤ π and x = − 12 log r. By (S2), Step 3 and (7),
G(1, reiθ ) ≥ E ∗ (1, reiθ ) = rρ E ∗ (r−1/2 , r1/2 eiθ ) = rρ vθ (x) ≥ rρ h(θ) ≥ τp rρ cos ρθ.
By (4) this is Φp,s (r, θ) ≥ 0; the case r = 0 follows by continuity.

□

4. The quartic coefficient and the proof of Theorem 1.3
Write r = e−y and Ψ(y, t) = r−ρ Φp,s (r, t), that is
pt
.
2
π
Ψ is even in y and real analytic near (0, π/p), where 2 cosh y + 2 cos t = 4 cos2 2p
> 0. Let
π
π
π
π
2
2
ρ
C = cos 2p , S = sin 2p , so cos p = 2C − 1, sin p = 2SC and cp (4C ) = 1.
Ψ(y, t) = cp (2 cosh y + 2 cos t)p/2 − cosh sy
2

p/s

− τp cos

Lemma 4.1. Let 1 < p < 2 and t = π/p + δ. Then Ψ(0, π/p) = 0, ∂δ Ψ(0, π/p) = 0, the
coefficient of y 2 is p8 (σ(p) − s), and for s = σ(p)
Ψ(y, π/p + δ) = A δ 2 + a y 2 δ + b y 4 + O |δ|3 + y 2 δ 2 + y 4 |δ| + y 6 ,


with D = 2(ρ − 1)S 2 − cos πp and
A=

ρD
,
4C 2

a=−

ρ(ρ − 1)S
,
4C 3

b=−

ρ S 2 cos πp
96 C 6

.
4

Proof. Put u0 = 4C 2 and ∆ = 2 cosh y + 2 cos(π/p + δ) − u0 = y 2 + y12 − 4SC δ − (2C 2 −
p/s =
1)δ 2 + O(δ 3 + y 6 ). Expanding cp (u0 + ∆)ρ = 1 + uρ0 ∆ + ρ(ρ−1)
∆2 + O(∆3 ), (cosh sy
2 )
2u2
2 2

3

0

p s
ps
pπ
2
4
6
3
1 + ps
8 y + 128 − 192 y + O(y ) and −τp cos( 2p + ρδ) = τp sin ρδ = τp ρδ + O(δ ), and collecting
terms gives: coefficient of δ: −4SCρ/u0 + τp ρ = 0; of y 2 : ρ/u0 − ps/8 = p8 (σ − s); of δ 2 :
−(2C 2 − 1)ρ/u0 + 8S 2 C 2 ρ(ρ − 1)/u20 = A; of y 2 δ: −4SCρ(ρ − 1)/u20 = a; of y 4 at s = 1/C 2 :
ρ(ρ−1)
ρ
p 2 s2
ps3
ρ
4
2
4
2
2
2
12u0 + 2u2 − 128 + 192 = 96C 6 (2C −3C +1) = b, using 2C −3C +1 = (2C −1)(C −1). □
0


6

LLUIS ERIKSSON

The expansion was checked independently in three ways (Section 6): symbolically for general
p, by Arb power series at rational p, and by 50 digit numerical differentiation.
Lemma 4.2. Let Q = b − a2 /(4A). For p ∈ (4/3, 2) we have D > 0, A > 0 and Q < 0.
Moreover Q(4/3) = 0 and Q > 0 on [4/3 − 1/25, 4/3).
Proof. Put u = 1 − ρ, c = cos πp and v = −c/u, so that p ∈ (4/3, 2) corresponds to u ∈ (0, 1/3)
πu
and c = − sin 2(1−u)
; v extends analytically to u = 0 with v(0) = π/2. Since 2S 2 = 1 − c and
6C 2 = 3(1 + c), one finds D = u(v − 1 − uv) and
ρS 2  c
u2 
,
cD + 6C 2 u2 = F := 3(1 + c)u2 − c(1 − c)u − c2 = u2 g(u),
+
16C 4 6C 2
D
2
with g(u) = 3(1 − uv) +
√v(1 + uv) − v . Hence, when D >
√ 0, Q < 0 is equivalent to g(u) >√0. At
u = 1/3 we have v = 3 2/2, and exact arithmetic in Q( 2) gives g(1/3) = 0 and D/u = 2 − 1.
With Arb ball arithmetic we certify v − 1 − uv > 0 on [0, 1/3], g > 0 on [0, 1/3 − 1/50] and
g ′ < 0 on [1/3 − 1/50, 1/3]; the last two facts and g(1/3) = 0 give g > 0 on (0, 1/3). Similarly
v − 1 − uv > 0 and g ′ < 0 on [1/3, 1/3 + 1/50], so g < 0 and Q > 0 for p ∈ [4/3 − 1/25, 4/3); this
is not needed below. For p = 3/2 all quantities are rational: D = 1/8, A = 3/32, a2 = 27/256,
b = 3/16, Q = −3/32.
□
Q=−

a 2
y . By Lemma 4.1,
Proof of Theorem 1.3. Fix p ∈ (4/3, 2), let s = σ(p) and δ(y) = − 2A

a2
a2
4 + O(y 6 ) = Q y 4 + O(y 6 ), which is negative for small
Ψ(y, π/p + δ(y)) = A 4A
−
+
b
y
2
2A
y ̸= 0 by Lemma 4.2. Fix such a y0 > 0; then r0 = e−y0 ∈ (0, 1), t0 = π/p + δ(y0 ) ∈ (0, π) and
Φp,σ(p) (r0 , t0 ) < 0. As s 7→ Φp,s (r0 , t0 ) is continuous, Φp,s (r0 , t0 ) < 0 for s ∈ (σ(p) − ε, σ(p)]. The
power mean ((1 + rs )/2)1/s is nondecreasing in s, so Φp,s is nonincreasing in s and the inequality
persists for s > σ(p). Theorem 1.2 shows that HVp,s fails.
□

5. The threshold s∗ (p)
Proof of Theorem 1.4. By monotonicity in s, the set of s with Φp,s ≥ 0 is an interval starting
at 0, and it is closed at its right end because a pointwise limit of nonnegative functions is
nonnegative. Theorem 1.2 identifies it with the set of s for which HVp,s holds. For 4/3 < p < 2,
[5] gives s∗ (p) ≥ p/(p − 1) and Theorem 1.3 gives s∗ (p) < σ(p). For 1 < p ≤ 4/3, [9] gives
s∗ (p) ≥ σ(p), and for s > σ(p) the y 2 coefficient of Ψ(y, π/p) is p8 (σ − s) < 0, so Φp,s takes
negative values near (1, π/p) and s∗ (p) = σ(p).
□
Table 1 lists s∗ (p) computed numerically (bisection in s of the minimum of Φp,s over a 1000 ×
1001 grid followed by local refinement), and for each p a rational scert with p/(p−1) < scert < σ(p)
together with a rational point (r, t) at which Φp,scert (r, t) < 0 is certified by Arb. By Theorem 1.2
each row is a rigorous counterexample to Conjecture 1.1: HVp,s fails for every s ≥ scert . For
p ≥ 1.7 the first negativity appears at t = 0, far from the touching point, and for p close to 4/3
it appears near (1, π/p), in agreement with Lemma 4.2.
For p = 3/2 the bracket 3.9570 < s∗ (3/2) < 3.9575 holds in the following sense: at (r, t) =
(0.61191, 1.76932) the value Φ3/2,s (r, t) is certified negative for s = 3.9575 (an upper bound for
s∗ ) and positive for s = 3.9570 (this second fact is only a consistency check, not a lower bound
for s∗ ). We also confirm the observation of [5] that Φ3/2,4 (1/2, π/2) < 0.
Remark 5.1. Theorem 1.2 is a statement about the largest plurisubharmonic minorant of G. Its
proof shows more: the restriction of that minorant to {|z| = |w|} is exactly τp cos(ρθ) on the arc
|θ| ≤ π/p whenever HVp,s holds. The obstruction behind Theorem 1.3 is that the convexity of
E ∗ in log(|z|/|w|) (Step 3) forces E ∗ (1, reiθ ) ≥ rρ h(θ) for all r, so no minorant can bend below
τp Re (zw)p/2 off the diagonal |z| = |w|.


THE HOLLENBECK AND VERBITSKY CONJECTURE FAILS FOR 4/3 < p < 2

p
27/20
11/8
7/5
29/20
3/2
31/20
8/5
33/20
17/10
7/4
9/5
37/20
19/10
39/20

p/(p − 1) s∗ (p) (numerical)
3.857143
3.666667
3.500000
3.222222
3.000000
2.818182
2.666667
2.538462
2.428571
2.333333
2.250000
2.176471
2.111111
2.052632

6.373136
5.788584
5.298748
4.529008
3.957350
3.520803
3.180069
2.909516
2.692304
2.518371
2.376502
2.258564
2.158968
2.073747

7

scert

(r, t) witness

σ(p)

57899/9084
37281/6437
39111/7372
44984/9901
13993/3517
29241/8243
21359/6654
7202/2449
23733/8716
19037/7479
13997/5836
8560/3763
14694/6773
923/444

(5417/5981, 10874/4725)
(7134/8489, 1937/874)
(6797/8664, 14009/6586)
(1835/2696, 19316/9991)
(3360/5779, 14449/8449)
(88/181, 5999/4173)
(2818/7119, 1184/1111)
(2657/8530, 1597/5411)
(302/1017, 0)
(813/2810, 0)
(2084/7367, 0)
(1481/5338, 0)
(2447/8968, 0)
(1897/7052, 0)

6.374332
5.794762
5.311941
4.557751
4.000000
3.573944
3.239829
2.972068
2.753543
2.572417
2.420277
2.290998
2.180025
2.083911

Table 1. The threshold s∗ (p) and certified counterexamples. The third column
is numerical; the fourth and fifth columns are rigorous (Φp,scert (r, t) < 0 by Arb,
and scert < σ(p)).

6. Verification
The repository
https://github.com/lluiseriksson/hollenbeck-verbitsky-four-thirds
(MIT license) contains five verification layers, all run by run_all.sh and by continuous integration.
√
(a) verify/verify_zero_float.py: exact rational and Q( 2) arithmetic and Arb balls
(python-flint, 256 bits), with an abstract syntax tree audit showing zero float literals,
zero float() calls and no other imports. It checks the exact values at p = 3/2 and
p = 4/3, the algebraic identities of Lemmas 4.1 and 4.2 at many rational points, the
Taylor coefficients by Arb power series along the curves δ = λy 2 for nine values of p, the
sign of g and of D on [0, 1/3], and the fourteen witnesses of Table 1.
(b) verify/hp_check.py: an independent 50 digit mpmath computation (numerical differentiation of Ψ, Q(4/3) = 0 to 45 digits, the witnesses and the bracket for s∗ (3/2)).
(c) pytest -W error: tests including a symbolic (SymPy) derivation of Lemma 4.1 for
general p, and negative controls (the sign of Q must flip below 4/3, a one percent error
in b must be detected, the witnesses must not be negative at s = p/(p − 1)).
(d) Lean 4.36.0 with no imports: 29 kernel checked theorems; the audit admits only propext
and Quot.sound, and in fact all
√ 29 depend on no axioms at all, covering the exact
values Q(3/2) = −3/32, the Q( 2) identities at p = 4/3, the polynomial identities of
Lemma 4.1, and the rational arithmetic of the fourteen witness certificates.
(e) This paper, which compiles with no LaTeX, pdfTeX or hyperref warnings and no overfull
or underfull boxes.
The analytic parts (Theorem 1.2, Lemma 2.2 and the Taylor remainder argument) are proved
in the text; Lean is used only for exact arithmetic. The disproof is not constructive: it passes
through the Poletsky envelope, and we do not exhibit an explicit function f violating the conjectured inequality. Constructing such near extremal functions (necessarily complex valued and
singular) is a natural complement.


8

LLUIS ERIKSSON

References
[1] S. Q. Bu and W. Schachermayer, Approximation of Jensen measures by image measures under holomorphic
functions and applications, Trans. Amer. Math. Soc. 331 (1992), 585-608.
[2] I. Gohberg and N. Krupnik, Norm of the Hilbert transformation in the Lp space, Funktsional. Anal. i
Prilozhen. 2 (1968), no. 2, 91-92.
[3] B. Hollenbeck and I. E. Verbitsky, Best constants for the Riesz projection, J. Funct. Anal. 175 (2000), 370-392.
[4] B. Hollenbeck and I. E. Verbitsky, Best constant inequalities involving the analytic and co-analytic projections,
in: Topics in Operator Theory, Vol. 1, Oper. Theory Adv. Appl. 202, Birkhäuser, Basel, 2010, 285-295.
[5] V. Jaguzović, On Hollenbeck-Verbitsky conjecture for 4/3 < p < 2 and reverse Riesz-type inequalities for
2 < p < 4, arXiv:2408.17093v2 (2025).
[6] D. Kalaj, On Riesz type inequalities for harmonic mappings on the unit disk, Trans. Amer. Math. Soc. 372
(2019), 4031-4051.
[7] F. Lárusson and R. Sigurdsson, Plurisubharmonic functions and analytic discs on manifolds, J. Reine Angew.
Math. 501 (1998), 1-39.
[8] B. Ya. Levin, Lectures on Entire Functions, Transl. Math. Monogr. 150, Amer. Math. Soc., Providence, RI,
1996.
[9] P. Melentijević, Hollenbeck-Verbitsky conjecture on best constant inequalities for analytic and co-analytic
projections, Math. Ann. 388 (2024), 4405-4448; arXiv:2203.14364.
[10] P. Melentijević and M. Marković, Best constants in inequalities involving analytic and co-analytic projections
and Riesz’s theorem in various function spaces, Potential Anal. 59 (2023), 1599-1620.
[11] E. A. Poletsky, Holomorphic currents, Indiana Univ. Math. J. 42 (1993), 85-144.
[12] I. E. Verbitsky, An estimate of the norm of a function in a Hardy space in terms of the norms of its real and
imaginary parts, Amer. Math. Soc. Transl. (2) 124 (1984), 11-15.
