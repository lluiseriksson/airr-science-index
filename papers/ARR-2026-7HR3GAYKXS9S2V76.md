# Sharp logarithmic uncertainty principles on the integer lattice: the exact Beckner constant on Z and strict separation on Z^d for d >= 9

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7HR3GAYKXS9S2V76/](https://airr.science/papers/ARR-2026-7HR3GAYKXS9S2V76/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7HR3GAYKXS9S2V76/ARR-2026-7HR3GAYKXS9S2V76-v1.pdf](https://airr.science/papers/ARR-2026-7HR3GAYKXS9S2V76/ARR-2026-7HR3GAYKXS9S2V76-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7HR3GAYKXS9S2V76` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Functional analysis, Mathematical physics
- **Keywords:** logarithmic uncertainty principle, Beckner inequality, discrete Laplacian, integer lattice, Hilbert inequality, endpoint Hardy-Littlewood-Sobolev, fractional Hardy inequality, spanning-tree entropy, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.05/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267hr3gaykxs9s2v76.v1](https://n2t.net/ark:/77985/a1arr20267hr3gaykxs9s2v76.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp logarithmic uncertainty principles on the integer lattice: the exact Beckner constant on Z and strict separation on Z^d for d >= 9. AIRR.SCIENCE, ARR-2026-7HR3GAYKXS9S2V76 (v1). https://airr.science/papers/ARR-2026-7HR3GAYKXS9S2V76/

```bibtex
@article{arr_2026_7hr3gaykxs9s2v76,
  author  = {Lluis Eriksson},
  title   = {{Sharp logarithmic uncertainty principles on the integer lattice: the exact Beckner constant on Z and strict separation on Z^d for d >= 9}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7HR3GAYKXS9S2V76 (v1)},
  url     = {https://airr.science/papers/ARR-2026-7HR3GAYKXS9S2V76/},
}
```

## Abstract

We determine the sharp constant B_d^lat for the lattice analogue of Beckner's logarithmic uncertainty principle on Z^d, comparing it with the continuum constant B_d = 2*psi(d/4) + 2*log(2). In dimension d = 1 we prove exact coincidence B_1^lat = B_1 = -2*gamma - pi - 4*log(2), with non-attainment and an explicit positive remainder G(n) ~ (Gamma(1/4)/Gamma(3/4)) |n|^{-1/2}, yielding the sharp logarithmically weighted endpoint Hardy-Littlewood-Sobolev / Hilbert inequality on Z with optimal constant 2*gamma + pi + 4*log(2). The proof constructs an exact discrete logarithmic ground state phi_n = Gamma(|n|+1/4)/Gamma(|n|+3/4), which also produces a critical logarithmic Hardy weight on all of l^2(Z). On Z^d for general d we prove dimensional collapse log(d) - 2*gamma - pi - 2*log(5) <= B_d^lat <= h_d < log(2d) (where h_d is the spanning-tree entropy of Z^d), so B_d - B_d^lat = log(d) + O(1) -> infinity, and establish strict separation B_d^lat < B_d for every d >= 9 (analytically for d >= 12, and via zero-float rational random-walk certificates for d = 9, 10, 11, with d = 10 and d = 11 additionally kernel-checked in standalone Init-only Lean 4.36.0 across 18/18 theorems using at most {propext, Quot.sound} and zero Classical.choice). As a corollary, for every sigma in (0, 1] and d >= 12, the sharp lattice fractional Hardy constant with classical weight |n|^{-2*sigma} lies strictly below Herbst's continuum constant. The intermediate window 2 <= d <= 8 remains open.

## Full Text

AIRR.SCIENCE · ARR-2026-7HR3GAYKXS9S2V76 v1 [Functional analysis] 13 Dec 2026

SHARP LOGARITHMIC UNCERTAINTY PRINCIPLES ON THE INTEGER
LATTICE:
THE EXACT BECKNER CONSTANT ON Z AND STRICT SEPARATION ON
Zd FOR d ≥ 9
LLUIS ERIKSSON
Abstract. Beckner’s logarithmic uncertainty principle states that

Z
⟨f, log(−∆)f ⟩ +

2 log |x| |f |2 dx ≥ Bd ∥f ∥22 ,

Rd

where the sharp constant is Bd = 2ψ(d/4) + 2 log 2. It is the s → 0 derivative of the sharp
fractional Hardy (Herbst) inequality. We study its lattice analogue for the logarithmic Laplacian
log(−∆) of Zd , acting on finitely supported u with u(0) = 0, and determine how the sharp lattice
constant Bdlat compares with Bd .
On Z the two constants coincide exactly. The lattice logarithmic Laplacian on Z has kernel
−1/|m − n| off the diagonal and 0 on it. The inequality therefore becomes the sharp weighted
endpoint Hardy–Littlewood–Sobolev (Hilbert-type) inequality
X
X am an

≤
2 log |n| + 2γ + π + 4 log 2 |an |2 ,
|m − n|
m̸=n

n̸=0

whose constant 2γ+π+4 log 2 = −B1 is optimal and not attained. The proof uses P
an exact discrete
logarithmic ground state φn = Γ(|n| + 14 )/Γ(|n| + 43 ), which satisfies the identity m̸=n φm /|m −
n| = (2γ + π + 2 log 2 + 2ψ(2|n| + 12 ))φn . The method also yields an explicit remainder term of
order |n|−1/2 , and a critical (non-improvable) logarithmic Hardy weight valid on all of ℓ2 (Z).
On Zd the two constants separate. We prove log d − 2γ − π − 2 log 5 ≤ Bdlat ≤ hd < log(2d),
where hd is the spanning-tree entropy of Zd . Since Bd = 2 log d + O(1), the lattice constant
grows only half as fast and Bd − Bdlat → ∞. Strict separation Bdlat < Bd holds for every d ≥ 9.
For d ≥ 12 this is analytic. For d = 9, 10, 11 it rests on exact rational certificates built from
random-walk return probabilities, and the cases d = 10, 11 are also re-checked entirely inside
the kernel of a standalone Lean 4 development. A byproduct is that, for every σ ∈ (0, 1] and
d ≥ 12, the sharp lattice fractional Hardy constant with the classical weight |n|−2σ lies strictly
below Herbst’s continuum constant, although the optimal Hardy weights are known to share the
continuum constant at infinity.

1. Introduction
1.1. The continuum benchmark. For 0 < s < d/2 the sharp fractional Hardy inequality of
Herbst [14], also due to Yafaev [21] and to Frank–Lieb–Seiringer [8], reads
(1)

s

⟨f, (−∆) f ⟩ ≥ Cs,d

|f (x)|2
dx,
2s
Rd |x|

Z

Cs,d = 4s

2
Γ( d+2s
4 )
2
Γ( d−2s
4 )

.

Independent Researcher, Östersund, Sweden
E-mail address: editor@airr.science.
Date: December 2026.
Code, zero-float rational certificates, and standalone Lean 4.36.0 proofs (MIT, v1.0.0): https://github.com/
lluiseriksson/discrete-logarithmic-uncertainty-lean4.
1


2

SHARP DISCRETE LOGARITHMIC UNCERTAINTY PRINCIPLES

Both sides equal ∥f ∥2 at s = 0. Differentiating at s = 0 yields Beckner’s logarithmic uncertainty
principle [1]:
Z
 
d
= 2ψ d4 + 2 log 2,
(2) ⟨f, log(−∆)f ⟩ +
2 log |x| |f (x)|2 dx ≥ Bd ∥f ∥22 ,
Bd = Cs,d
ds
s=0
Rd
and Bd is sharp. (The inequality goes back to Hirschman’s conjecture and was also proved by
Białynicki-Birula and Mycielski [2].) The operator log(−∆) has symbol log |ξ|2 . In the PDE
literature it is called the logarithmic Laplacian [4].
1.2. The lattice problem. On Zd let ω(θ) = dj=1 (2 − 2 cos θj ) be the symbol of −∆. Let
L = log(−∆) be the Fourier multiplier with symbol log ω:
Z
X
dθ
,
û(θ) =
un e−in·θ .
⟨u, Lu⟩ =
log ω(θ) |û(θ)|2
d
d
(2π)
T
n
P

This is the logarithmic Laplacian of Zd recently introduced on graphs by Chen and Xu [5]. Since
log ω ∈ L1 (Td ), the form is finite on Cc (Zd ). Because log |0| = −∞, the natural lattice analogue
of (2) is posed on functions vanishing at the origin.
Definition 1. For d ≥ 1 let
n

o

Bdlat := inf R(u) : 0 ̸= u ∈ Cc (Zd ), u(0) = 0 ,

R(u) =

⟨u, Lu⟩ +

n 2 log |n| |un |
∥u∥22

P

2

.

The problem is to compare Bdlat with Bd . This is the logarithmic endpoint of the question, studied intensively for discrete Hardy inequalities, of when lattice constants reproduce their continuum
values. On Z and N see [16, 11, 15, 3, 20]; on Zd see [12]. In particular, Keller–Nietschmann [15]
(on Z) and Hake–Keller–Pogorzelski [12] (on Zd ) constructed optimal Hardy weights wσ for (−∆)σ .
These weights behave like Cσ,d |x|−2σ at infinity, but they are not the classical weight. To our
knowledge, neither the logarithmic case σ → 0 nor the sharp constant for the classical weight on
Zd has been treated before; see §1.5.
1.3. Main results. Throughout, γ is Euler’s constant and ψ = Γ′ /Γ. We have
B1 = 2ψ( 41 ) + 2 log 2 = −2γ − π − 4 log 2 = −7.06861 . . .
Theorem 2 (Exact coincidence on Z). Let φn = Γ(|n| + 41 )/Γ(|n| + 34 ), n ∈ Z, and put


φ0
G(n) =
(n ̸= 0).
− 2 ψ 2|n| + 21 − log(2|n|)
|n| φn
Then 0 < G(n), and G(n) ∼ φ0 |n|−1/2 as |n| → ∞, where φ0 = Γ( 14 )/Γ( 34 ). For every finitely
supported u : Z → C with u(0) = 0,
(3)

⟨u, Lu⟩ +

X
n̸=0

2 log |n| |un |2 ≥ B1 ∥u∥2 +

X

G(n)|un |2 .

n̸=0

The constant B1 is sharp. Hence B1lat = B1 exactly, and the infimum is not attained.
On Z the off-diagonal kernel of L is exactly −1/|m − n|, and its diagonal vanishes (Lemma 8).
Theorem 2 is therefore equivalent to a sharp logarithmically weighted Hilbert inequality. This is
the endpoint λ = 1 of the Hardy–Littlewood–Sobolev inequality on Z, where the unweighted form
diverges.
Corollary 3 (Sharp logarithmic Hilbert inequality). For finitely supported a : Z \ {0} → C,
X am an
X

≤
2 log |n| + 2γ + π + 4 log 2 − G(n) |an |2 ,
|m − n|
m̸=n
n̸=0
m,n̸=0


SHARP DISCRETE LOGARITHMIC UNCERTAINTY PRINCIPLES

3

and the constant 2γ + π + 4 log 2 = 7.06861 . . . cannot be replaced by any smaller number.
Theorem 4 (Critical logarithmic Hardy weight on ℓ2 (Z)). Let W (n) = 2γ +π +2 log 2+2ψ(2|n|+
1
2 ). For all finitely supported u : Z → C (no condition at 0), with v = u/φ,
⟨u, Lu⟩ +

X

W (n)|un |2 =

n∈Z

For no ε > 0 does ⟨u, Lu⟩ +
2 log |n| − B1 + O(n−2 ).

P

1 X φm φn
|vm − vn |2 ≥ 0.
2 m̸=n |m − n|

W |u|2 ≥ ε∥u∥2 hold. Here W (0) = π − 2 log 2, and W (n) =

The weight −W is exactly the σ-derivative at σ = 0 of the Keller–Nietschmann optimal
weight [15] (Remark 12). Theorem 4 gives a self-contained proof of the logarithmic endpoint,
with an explicit ground state.
Theorem 5 (Separation on Zd ). Let hd =

R

dθ
d
Td log ω (2π)d be the spanning-tree entropy of Z [18].

(i) For every d ≥ 1,
log d − 2γ − π − 2 log 5 ≤ Bdlat ≤ hd < log(2d).
(ii) Bdlat < Bd for every d ≥ 9.
(iii) Bd − Bdlat ≥ log d8 − d4 − 3d82 → ∞. Thus Bdlat = log d + O(1), while Bd = 2 log d − 2 log 2 +
O(1/d).
For d ≥ 12, part (ii) is analytic: the single test function δe1 already suffices. For d = 9, 10, 11
we use explicit test functions supported on the ℓ1 -balls of radius 6, 2, 1, and certify their Rayleigh
quotients in exact rational arithmetic (§4).
Proposition 6 (Continuum upper bound). Bdlat ≤ Bd for every d ≥ 1.
Corollary 7 (Fractional Hardy with the classical weight). For 0 < σ ≤ 1 let Hσ,d be the best
P
constant in ⟨u, (−∆)σ u⟩ ≥ H n̸=0 |n|−2σ |un |2 on {u ∈ Cc (Zd ) : u(0) = 0}. For every d ≥ 12 and
every σ ∈ (0, 1],
Z
dθ
ωσ
≤ (2d)σ < Cσ,d .
Hσ,d ≤
(2π)d
Td
The middle inequality is strict for σ < 1 and is an equality for σ = 1; the last inequality is strict
for every σ ∈ (0, 1]. In particular Hσ,d < Cσ,d .
1.4. Discussion. Three features seem worth stressing.
(a) An exactly solvable logarithmic ground state. On Z both the operator (−1/|m − n|) and the
ground state (a Gamma ratio) are explicit. The Beckner constant then emerges from the reflection
and duplication formulas for ψ. The lattice inequality with the classical weight is strictly stronger
than its critical counterpart away from the origin, by the remainder G(n) ≍ |n|−1/2 . The extra
room comes from removing the single site 0.
(b) Dimensional collapse. By Theorem 5, Bdlat grows like log d whereas Bd grows like 2 log d.
The mechanism is simple. Localised functions are cheap on the lattice: the symbol ω is bounded
by 4d, and Jensen’s inequality gives ⟨δ, Lδ⟩ = hd < log 2d. In the continuum, by contrast, the
logarithmic kinetic energy of a function concentrated at scale ℓ costs −2 log ℓ without bound.
(c) Asymptotic versus global optimality. The optimal Hardy weights of [15, 12] have the continuum constant Cσ,d as their leading coefficient at infinity, in every dimension. Corollary 7 and
Theorem 5(ii) show that the best constant for the classical weight nevertheless falls strictly below
the continuum constant once d ≥ 12 (fractional case), respectively d ≥ 9 (logarithmic case). On
Z, by contrast, the classical-weight constant equals the continuum one (Theorem 2).


4

SHARP DISCRETE LOGARITHMIC UNCERTAINTY PRINCIPLES

Bd

hd

best local test value

status of Bdlat vs. Bd

1 −7.06861
2 −2.54073
3 −0.78543
4
0.23186
5
0.93139
6
1.45927
7
1.88124
8
2.23186
9
2.53139
10
2.79261
11
3.02410
12
3.23186
20
4.39853

0
1.16624
1.67339
1.99971
2.24249
2.43663
2.59868
2.73787
2.85991
2.96859
3.06657
3.15577
3.67588

—
−0.24234 (r = 3)
0.63366 (r = 3)
1.22933 (r = 3)
1.65245 (r = 3)
1.96716 (r = 3)
2.21235 (r = 3)
2.32484 (r = 6)
2.51920 (r = 6)
2.76947 (r = 2)
3.01751 (r = 1)
δ e1
δ e1

= (Theorem 2)
open; Bdlat ≤ Bd
open
open
open
open
open
open
< (certified)
< (certified, Lean)
< (certified, Lean)
< (analytic, all d ≥ 12)
<

d

Table 1. The phase diagram. “Best local test value” is the minimum of R(u) over
u supported in {0 < |n|1 ≤ r} (floating-point, for orientation). The bold entries
are the certified upper bounds of §4. Values of hd and Bd are rounded.

1.5. Literature check. We searched for discrete logarithmic uncertainty principles, Hardy inequalities for the discrete logarithmic Laplacian, and logarithmically weighted Hilbert inequalities
with kernel 1/|m − n|. The closest works are the following:
• the fractional discrete Hardy inequalities and optimal weights on Z, N and Zd [6, 15, 12,
3, 20];
• the definition and kernel bounds of the logarithmic Laplacian on graphs [5], which contain
no Hardy- or Beckner-type inequality;
• the classical Hilbert and Montgomery–Vaughan inequalities [13, 19].
We found no statement of Theorems 2–5.
2. The logarithmic Laplacian on Z
Lemma 8. For u ∈ Cc (Z), ⟨u, Lu⟩ = −

m̸=n um un /|m − n|.

P

Proof. We have log(2 − 2 cos θ) = log |1 − eiθ |2 = − k̸=0 eikθ /|k| in L2 (T). Its Fourier coefficients
are 0 at k = 0 and −1/|k| for k ̸= 0, and the claim follows from Parseval.
□
P

Lemma 9 (Lattice Riesz kernels). For − 21 < s < 0 and n ∈ Z,
Z

κs (n) :=
T

ω s einθ

Γ(1 + 2s) Γ(|n| − s)
dθ
=
> 0.
2π
Γ(−s)Γ(1 + s) Γ(|n| + 1 + s)

2π
1
s inθ dθ = (−1)n Γ(2s+1)/(Γ(s+n+1)Γ(s−n+
Proof. This is the classical integral 2π
0 (2−2 cos θ) e
1)) (see e.g. [10, §3.63] and [7]), rewritten with the reflection formula Γ(z)Γ(1−z) = π/ sin πz. □

R

At s = − 14 we get κ−1/4 (n) = c φn with c = Γ( 12 )/(Γ( 41 )Γ( 34 )) > 0. Note that φ ∈
/ ℓ2 (Z), since
φ2n ∼ 1/|n|.
Lemma 10 (Logarithmic ground state). For every n ∈ Z, with absolutely convergent left side,
X

φm
= W (n) φn ,
W (n) = 2γ + π + 2 log 2 + 2ψ 2|n| + 12 .
|m − n|
m̸=n


SHARP DISCRETE LOGARITHMIC UNCERTAINTY PRINCIPLES

5

Proof. Let − 14 < s < 0. Then ω s ∈ L2 (T) and log ω ∈ L2 (T). Hence ω s log ω ∈ L1 , and its Fourier
coefficients are the (absolutely convergent) convolution of those of log ω and ω s . Differentiating
under the integral sign (legitimate for s in compact subsets of (− 21 , 0)), these coefficients equal
∂s κs (n). By Lemma 8,
(4)

X κs (m)
m̸=n

|m − n|

= −∂s κs (n) = −κs (n) ∂s log κs (n).

By Gautschi’s inequality [9], 0 < κs (m) ≤ C(1 + |m|)−1−2s ≤ C(1 + |m|)−1/2 uniformly for
P
s ∈ [− 14 , − 18 ]. Since m (1 + |m|)−1/2 /|m − n| < ∞, dominated convergence lets us pass to s ↓ − 14
in (4). From Lemma 9,
∂s log κs (n) = 2ψ(1 + 2s) + ψ(−s) − ψ(1 + s) − ψ(|n| − s) − ψ(|n| + 1 + s).
At s = − 14 use ψ( 12 ) = −γ − 2 log 2 and ψ( 41 ) − ψ( 34 ) = −π (reflection). Use also the duplication
formula ψ(|n| + 14 ) + ψ(|n| + 34 ) = 2ψ(2|n| + 12 ) − 2 log 2. This gives ∂s log κs (n)|s=−1/4 = −W (n).
Dividing by c completes the proof.
□
Lemma 11P(Ground-state representation). Let J(m, n) ≥ 0 be symmetric, and let φ > 0 on a
set X with m J(m, n)φm = V (n)φn < ∞. Then for finitely supported u = φv on X,
X
X
1X
J(m, n)φm φn |vm − vn |2 .
V (n)|un |2 −
J(m, n)um un =
2
m,n
n
m,n
Proof. Expand |vm −vn |2 = |vm |2 +|vn |2 −2 Re vm vn , use the symmetry of J, and insert
V φn . All sums are finite.

P

m Jφm =

□

Lemma 11 is the discrete Picone/Frank–Lieb–Seiringer identity [8]. Its finite algebraic content (for arbitrary finite edge lists) is formalised in Lean as ground_state_representation and
schur_finite.
Proof of Theorem 4. Apply Lemma 11 on X = Z with J(m, n) = 1/|m − n| (m ̸= n) and V = W
(Lemma 10), and combine with Lemma 8. The value W (0) = 2γ + π + 2 log 2 + 2ψ( 21 ) = π − 2 log 2
is immediate. Writing W (n) = 2 log |n| − B1 + 2(ψ(2|n| + 12 ) − log 2|n|), the estimate (5) below
shows that the last term is O(n−2 ). Non-improvability follows from the test sequence of the proof
of Theorem 2, taken here with v = 1{|n|≤N } .
□
1
− 0∞ β(t)e−xt dt
Two elementary digamma bounds. Binet’s formula reads ψ(x) = log x − 2x
t
for t > 0. It gives, for x > 0,
with β(t) = et1−1 − 1t + 12 , and 0 < β(t) < 12

R

(5)

log x −

1
1
1
−
.
< ψ(x) < log x −
2x 12x2
2x

Proof of Theorem 2. Positivity of G. By (5) and log(1 + t) ≤ t,


1
1
2 ψ(2n + 12 ) − log 2n < 2 log 1 + 4n
− 4n+1
≤


1
.
2n(4n + 1)

1
Further, φn /φn+1 = (4n + 3)/(4n + 1) > 1, so φ0 /φn ≥ 1. Hence G(n) > n1 − 2n(4n+1)
> 0;
the rational core of this step is formalised in Lean (ratio_ge_one, d1_remainder_rational).
Gautschi’s inequality gives (n − 14 )−1/2 ≥ φn ≥ (n + 14 )−1/2 , whence G(n) ∼ φ0 n−1/2 .
The inequality. Apply Lemma 11 on X = Z \ {0} with J(m, n) = 1/|m − n|. Deleting the term
m = 0 from Lemma 10 gives

X

φm
φ0 
= W (n) −
φn = 2 log |n| − B1 − G(n) φn ,
|m − n|
|n|φn
m̸=n,0


6

SHARP DISCRETE LOGARITHMIC UNCERTAINTY PRINCIPLES

using W (n) − 2 log |n| + B1 = 2(ψ(2|n| + 12 ) − log 2|n|). So V (n) = 2 log |n| − B1 − G(n). With
Lemma 8 we obtain the identity
X
X
1 X φm φn
(6)
⟨u, Lu⟩ +
(2 log |n| − B1 )|un |2 =
G(n)|un |2 +
|vm − vn |2 ,
2
|m
−
n|
n̸=0
n̸=0
m̸=n
m,n̸=0

which implies (3). Since G > 0, equality forces u = 0, so the infimum is not attained.
Sharpness. Let v = 1{1≤|n|≤N } and u = φv. By (6), the excess EN = R(u)∥u∥2 − B1 ∥u∥2
equals
X
X
φm φn
.
EN =
G(n)φ2n +
|m − n|
1≤|n|≤N
1≤|m|≤N <|n|
The first sum is bounded uniformly in N , because G(n)φ2n ≤ φ0 φn /|n| = O(|n|−3/2 ). For the
second, use φn ≤ √23 |n|−1/2 and |m − n| ≥ |m| − |n| . This reduces it to 16
3 SN with SN =
PN

P
−1/2 (n − m)−1 . Put j = N + 1 − m.
m=1
n>N (mn)
N −1/2 when k ≤ N and by k −1/2 when k > N . Then
X n−1/2
n>N

n−m


≤ N −1/2 1 + log

For k = n − m, bound (m + k)−1/2 by

N
+ 2N −1/2 .
j

√
P
P
Summing against m−1/2 uses m≤N m−1/2 ≤ 2 N and j≤N log(N/j) ≤ N , splitting at j =
√
P
N/2. The result is SN ≤ 6 + 2 + 2 log 2 < 9. Thus EN = O(1), while ∥u∥2 = 1≤|n|≤N φ2n ≥
P
2 n≤N (n + 41 )−1 → ∞. Hence R(u) → B1 .
□
Remark 12 (Relation with the fractional optimal weight). Keller and Nietschmann [15] proved
Γ(|x|+ 1−2σ )Γ(|x|+ 3−2σ )

4
4
(−∆)σ ≥ wσ on ℓ2 (Z) for 0 < σ < 21 , with wσ (x) = Cσ,1 Γ(|x|+ 3+2σ
. Differentiating at
)Γ(|x|+ 1+2σ )
4

4

σ = 0, and using the duplication formula, gives ∂σ wσ |σ=0 = −W . So Theorem 4 is the logarithmic
endpoint of [15], with a direct proof. However, −W (n) < B1 − 2 log |n| for every n ̸= 0. The
critical weight is therefore weaker than the Beckner weight away from the origin, and Theorem 2
does not follow from [15]. The gain G(n) comes entirely from the constraint u(0) = 0, through
the deleted term φ0 /(|n|φn ).
Remark 13 (Two-sidedness). For u supported in N the inequality of Corollary 3 still holds.
There, however, the cross terms between N and −N in (6) are of order log N for the truncated
ground state, so the one-sided sharp constant is a different (open) problem.
3. The lattice Zd
3.1. Kernel expansions. Write ω = 2d(1 − Φ), where Φ(θ) = d1 j cos θj is the characteristic
function of one step of simple random walk (Sk ). Let pk (a) = P(Sk = a).
P

Lemma 14. With K(a) := ⟨δ0 , Lδa ⟩, we have hd = K(0) = log(2d) −
P
− k≥1 pk (a)/k for a ̸= 0. All terms are nonnegative.

P

k≥1 pk (0)/k, and K(a) =

Proof. For 0 < r < 1, log(1 − rΦ) = − k rk Φk /k uniformly, and the Fourier coefficients of Φk are
pk (·) ≥ 0. Let r ↑ 1. On the left, use dominated convergence (| log(1−rΦ)| ≤ log 2+| log(1−Φ)| ∈
L1 for r ≥ 12 ). On the right, use monotone convergence.
□
P

Truncating the series therefore gives rigorous rational upper bounds:
(7)

hd ≤ log(2d) −

M
X
k=1

pk (0)/k,

K(a) ≤ −

M
X
k=1

pk (a)/k.


SHARP DISCRETE LOGARITHMIC UNCERTAINTY PRINCIPLES

7

3.2. Proof of Theorem 5. Lower bound in (i). By AM–GM, ω ≥ d ( j ωj )1/d with ωj =
P
2 − 2 cos θj . Hence log ω ≥ log d + d1 j log ωj , an inequality between Fourier multipliers. Apply
Theorem 4 on each line parallel to ej :
Q

⟨u, Lu⟩ ≥ log d ∥u∥2 −

1 XX
W (nj )|un |2 .
d j n

Next, W (nj ) ≤ 2γ + π + 2 log 2 + 2 log(2|n| + 12 ) since ψ(x) < log x and |nj | ≤ |n|. Also log(2|n| +
1
5
2 ) ≤ log |n| + log 2 for |n| ≥ 1. Together these give R(u) ≥ log d − 2γ − π − 2 log 5.
R
Upper bound in (i). R(δe1 ) = K(0) + 2 log 1 = hd . Since log is strictly concave and ω = 2d,
Jensen gives hd < log(2d).
(ii) for d ≥ 12 and (iii). By (5) with x = d/4, Bd > 2 log d2 − d4 − 3d82 . Hence
Bd − Bdlat > 2 log d2 − d4 − 3d82 − log 2d = log d8 − d4 − 3d82 .
12d+8
2x
with x = d8 − 1, positivity follows from 2(d−8)
This gives (iii). Using log(1 + x) ≥ 2+x
d+8 > 3d2 .
3
2
That is equivalent to 6d > 60d + 104d + 64, which holds for all d ≥ 12 (and fails at d = 11).
Both facts are proved in Lean (poly_d_ge_12, cleared_log_bound, poly_fails_d_11).
(ii) for d = 9, 10, 11. See §4.
□

Proof of Corollary 7. Since
|e1 | = 1, the test function δe1 gives Hσ,d ≤ Rσ (δe1 ) =
R
t 7→ tσ is concave and ω = 2d, Jensen’s inequality gives
Z

ωσ ≤

Z

ω

σ

R

ω σ . Because

= (2d)σ ,

with strict inequality for σ < 1 (strict concavity, ω non-constant) and equality for σ = 1. The
d−2σ
1 ′ d+2σ
′′
function g(σ) = log Cσ,d = σ log 4 + 2 log Γ( d+2σ
4 ) − 2 log Γ( 4 ) satisfies g (σ) = 2 [ψ ( 4 ) −
d−2σ
′
σ
2
σ
ψ ( 4 )] < 0 and g(0) = 0. Concavity then gives Cσ,d ≥ C1,d = ((d − 2) /4) for σ ∈ (0, 1].
σ ≤C
Finally, (d − 2)2 /4 > 2d ⇐⇒ d2 − 12d + 4 > 0, which holds for d ≥ 12. Hence (2d)σ < C1,d
σ,d
strictly for every σ ∈ (0, 1], including σ = 1, where it reads 2d < C1,d = (d − 2)2 /4.
□
Proof of Proposition 6 (sketch). Take f ∈ Cc∞ (Rd \ {0}) and un = f (εn), so u(0) = 0. Riemann
sums give
εd ∥u∥2 → ∥f ∥2 ,

εd

X

2 log |n||un |2 =

Z

2 log |x||f |2 − 2 log ε ∥f ∥2 + o(1).

P
By Poisson summation, û(θ) = ε−d k fˆ((θ + 2πk)/ε), and the aliasing terms k ̸= 0 are O(ε∞ )
against log ω ∈ L1 . Substituting θ = εξ and using log ω(εξ) = 2 log ε + log |ξ|2 + log(ω(εξ)/|εξ|2 )
yields εd ⟨u, Lu⟩ = ⟨f, log(−∆)f ⟩ + 2 log ε∥f ∥2 + o(1). Here the last logarithm is bounded on
[−π, π]d , between log(4/π 2 ) and 0, and tends to 0 pointwise. The log ε terms cancel exactly (scale
invariance of (2)). Thus Bdlat ≤ the continuum Rayleigh quotient of f , and the infimum of the
latter over Cc∞ (Rd \ {0}) is Bd : annular cut-offs of the virtual ground state |x|−d/2 , which is the
s → 0 limit of the Herbst ground state |x|−(d−2s)/2 , are minimising.
□

4. Certificates for d = 9, 10, 11
All three test functions are nonnegative, vanish at 0, and are constant on orbits of the hyperoctahedral group. Because u ≥ 0 and every off-diagonal K(a) is negative, replacing each
K(a) and hd by the truncations (7) gives a rigorous upper bound on R(u). The randomQ
walk probabilities pk (a) are exact rationals. They are obtained as k![z k ] j Eaj (z)/(2d)k , with


8

SHARP DISCRETE LOGARITHMIC UNCERTAINTY PRINCIPLES

m
Ex (z) = m (m+x)/2
z m /m!. The only transcendental inputs are log 2, log 5, log 11, log(|n|2 ), π
and γ. They enter through the closed forms

P


B9 = −2γ − π − 4 log 2 + 48
5 ,

B10 = −2γ − 2 log 2 + 16
3 ,

B11 = −2γ + π − 4 log 2 + 80
21 ,

(in general Bd = 2ψ(d/4) + 2 log 2 is obtained from ψ( 41 ), ψ( 12 ), ψ( 34 ), ψ(1) via ψ(x + 1) = ψ(x) +
1/x). These constants are enclosed by rational series bounds: atanh series with a geometric
remainder for logarithms, Machin’s formula with alternating-series bounds for π, and Euler–
1
[22] (Lean) for γ.
Maclaurin (Python) or Young’s inequality γ < Hn − log n − 2(n+1)
• d = 11: u = 1{|n|=1} . Then R(u) = h11 + 20K(e1 − e2 ) + K(2e1 ), and with M = 20 we
certify R(u) ≤ 3.017507 . . . < 3.024096 . . . ≤ B11 .
1
• d = 10: u = 1 on {±ei }, 25
on {±2ei } and 17 on {±ei ± ej } (220 points, 11 difference
types). With M = 20, R(u) ≤ 2.769471 . . . < 2.792607 . . . ≤ B10 .
• d = 9: u is constant on each of the 29 orbits {n : sorted(|ni |) = λ}, |λ| ≤ 6 (75 516 points,
264 difference types), with explicit integer coefficients listed in the verifier. With M = 40,
R(u) ≤ 2.5192044 . . . < 2.5313872 . . . ≤ B9 .
The verifier verify_zero_float.py uses only fractions.Fraction; an AST test forbids float
literals, float() calls and numerical libraries. It runs under pytest -W error (10 tests). The d =
10 and d = 11 certificates are independently recomputed inside the Lean kernel. Lean evaluates the
random-walk counts by a binomial-convolution dynamic programme over Pascal rows, enumerates
the orbits and difference-type tables (checking that they are complete), assembles the Rayleigh
bound, and compares it with the rational lower bound for Bd (separation_d10, separation_d11,
tables_complete). The test vectors were found by floating-point eigen-solves. Only their rational
coefficients enter the certificates.
5. Formal verification
The file DiscreteLogUncertainty.lean is a standalone development in Lean 4.36.0 that imports nothing beyond the core prelude (no Mathlib, no Std). It contains no sorry, admit
or native_decide. Every theorem depends on at most the axioms propext and Quot.sound;
Classical.choice is not used. Kernel computations use decide +kernel. Its content:
(1) ground_state_representation and schur_finite: the finite ground-state representation over Z for arbitrary weighted edge lists;
(2) the polynomial inequalities of Theorem 5(ii) for all d ≥ 12;
(3) the rational facts behind G > 0;
(4) the full kernel-checked certificates for d = 10, 11, including sanity checks: closed walks of
P
length 4 on Zd number 12d2 − 6d, and on Z the partial sums of k pk (1)/k stay below 1,
consistent with K(±1) = −1.
The analytic inputs (Fourier analysis, Gamma and digamma identities, Binet’s formula, series
remainders) are not formalised; they are classical and stated above with proofs or references.
6. Open problems
Open problem 15. Determine Bdlat for 2 ≤ d ≤ 8. Is Bdlat = Bd for small d ≥ 2, and if so, where
exactly is the transition? Table 1 shows that compactly supported test functions approach Bd
only slowly, consistent with the logarithmic non-normalisability of |x|−d/2 . For d = 8 the local
test values decrease from 0.436 to 0.093 above B8 as r goes from 1 to 6, without crossing.
Open problem 16. Compute limd→∞ (Bdlat − log d); by Theorem 5 it lies in [−7.52, log 2] if it
exists.


SHARP DISCRETE LOGARITHMIC UNCERTAINTY PRINCIPLES

9

Open problem 17. Find the sharp one-sided constant on N, and the sharp classical-weight
fractional Hardy constants Hσ,d for 2 ≤ d ≤ 11.
References
[1] W. Beckner, Pitt’s inequality and the uncertainty principle, Proc. Amer. Math. Soc. 123 (1995), 1897–1905.
[2] I. Białynicki-Birula, J. Mycielski, Uncertainty relations for information entropy in wave mechanics, Comm.
Math. Phys. 44 (1975), 129–132.
[3] K. Bogdan et al., Critical discrete Hardy inequalities in Lp , arXiv:2608.30551.
[4] H. Chen, T. Weth, The Dirichlet problem for the logarithmic Laplacian, Comm. PDE 44 (2019), 1100–1139.
[5] R. Chen, W. Xu, The logarithmic Laplacian on general graphs, arXiv:2507.05936.
[6] Ó. Ciaurri, L. Roncal, Hardy’s inequality for fractional powers of the discrete Laplacian, J. Anal. 26 (2018),
211–225.
[7] Ó. Ciaurri, L. Roncal, P. R. Stinga, J. L. Torrea, J. L. Varona, Nonlocal discrete diffusion equations and the
fractional discrete Laplacian, regularity and applications, Adv. Math. 330 (2018), 688–738.
[8] R. L. Frank, E. H. Lieb, R. Seiringer, Hardy–Lieb–Thirring inequalities for fractional Schrödinger operators,
J. Amer. Math. Soc. 21 (2008), 925–950.
[9] W. Gautschi, Some elementary inequalities relating to the gamma and incomplete gamma function, J. Math.
Phys. 38 (1959), 77–81.
[10] I. S. Gradshteyn, I. M. Ryzhik, Table of Integrals, Series, and Products, 7th ed., Academic Press, 2007.
[11] S. Gupta, One-dimensional discrete Hardy and Rellich inequalities on integers, arXiv:2112.10923.
[12] F. Hake, M. Keller, F. Pogorzelski, Optimal Hardy inequality for fractional Laplacians on the lattice,
arXiv:2601.00902.
[13] G. H. Hardy, J. E. Littlewood, G. Pólya, Inequalities, Cambridge, 1934.
[14] I. W. Herbst, Spectral theory of the operator (p2 + m2 )1/2 − Ze2 /r, Comm. Math. Phys. 53 (1977), 285–294.
[15] M. Keller, M. Nietschmann, Optimal Hardy inequality for fractional Laplacians on the integers, Ann. Henri
Poincaré 24 (2023), 2729–2741.
[16] M. Keller, Y. Pinchover, F. Pogorzelski, An improved discrete Hardy inequality, Amer. Math. Monthly 125
(2018), 347–350; Optimal Hardy inequalities for Schrödinger operators on graphs, Comm. Math. Phys. 358
(2018), 767–790.
[17] E. H. Lieb, Sharp constants in the Hardy–Littlewood–Sobolev and related inequalities, Ann. of Math. 118
(1983), 349–374.
[18] R. Lyons, Asymptotic enumeration of spanning trees, Combin. Probab. Comput. 14 (2005), 491–522.
[19] H. L. Montgomery, R. C. Vaughan, Hilbert’s inequality, J. London Math. Soc. 8 (1974), 73–82.
[20] U. Das, R. de la Fuente-Fernández, An optimal fractional Hardy inequality on the discrete half-line, Calc. Var.
Partial Differential Equations 65 (2026), Paper No. 46; arXiv:2507.06716.
[21] D. Yafaev, Sharp constants in the Hardy–Rellich inequalities, J. Funct. Anal. 168 (1999), 121–144.
[22] R. M. Young, Euler’s constant, Math. Gaz. 75 (1991), 187–190.
