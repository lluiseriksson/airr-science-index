# The sharp Hardy constant for fractional powers of the discrete Laplacian with the pure power weight: coincidence with Herbst's constant for every exponent

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1DA6JQKJGW8HJRK4/](https://airr.science/papers/ARR-2026-1DA6JQKJGW8HJRK4/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1DA6JQKJGW8HJRK4/ARR-2026-1DA6JQKJGW8HJRK4-v1.pdf](https://airr.science/papers/ARR-2026-1DA6JQKJGW8HJRK4/ARR-2026-1DA6JQKJGW8HJRK4-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1DA6JQKJGW8HJRK4` (`v1`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Classical Analysis and ODEs, Functional Analysis
- **Keywords:** discrete fractional Laplacian, fractional Hardy inequality, Herbst constant, pure power weight, complete monotonicity, ground state representation, Ciaurri-Roncal weight, zero-float verification, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.35/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261da6jqkjgw8hjrk4.v1](https://n2t.net/ark:/77985/a1arr20261da6jqkjgw8hjrk4.v1)

## How to Cite

> Lluis Eriksson (2026). The sharp Hardy constant for fractional powers of the discrete Laplacian with the pure power weight: coincidence with Herbst's constant for every exponent. AIRR.SCIENCE, ARR-2026-1DA6JQKJGW8HJRK4 (v1). https://airr.science/papers/ARR-2026-1DA6JQKJGW8HJRK4/

```bibtex
@article{arr_2026_1da6jqkjgw8hjrk4,
  author  = {Lluis Eriksson},
  title   = {{The sharp Hardy constant for fractional powers of the discrete Laplacian with the pure power weight: coincidence with Herbst's constant for every exponent}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1DA6JQKJGW8HJRK4 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1DA6JQKJGW8HJRK4/},
}
```

## Abstract

For 0 < sigma < 1 let (-Delta)^sigma be the spectral fractional power of the discrete Laplacian on Z and let c_sigma = 4^sigma Gamma((1+2*sigma)/4)^2 / Gamma((1-2*sigma)/4)^2 be Herbst's sharp constant of the continuum fractional Hardy inequality on the line. Ciaurri and Roncal found an explicit Hardy weight w_sigma for (-Delta)^sigma, 0 < sigma < 1/2, and Keller and Nietschmann proved that w_sigma is optimal; its leading coefficient at infinity is c_sigma. We show that w_sigma lies strictly below the pure power weight c_sigma |n|^{-2*sigma} at every n != 0, so the pure-power inequality <(-Delta)^sigma u, u> >= c_sigma sum_{n!=0} |u_n|^2 |n|^{-2*sigma} does not follow from these results. We prove that it nevertheless holds, with c_sigma sharp and with an explicit positive remainder of exact order |n|^{-1/2-3*sigma}, for every sigma in (0, 1/2); the deficit of w_sigma is compensated by the mass of w_sigma at the origin through an explicit supersolution that is harmonic at 0. For 1/2 < sigma < 1, where no Hardy inequality holds on Z, we prove the sharp pure-power inequality on Z\{0} with the same constant c_sigma, by analytic continuation of the Ciaurri-Roncal ground state; here the resulting weight lies strictly above c_sigma |n|^{-2*sigma}. Both regimes are governed by one complete-monotonicity lemma for x^{2*sigma} Gamma(x + 1/2 - sigma) / Gamma(x + 1/2 + sigma). Consequently the discrete and continuum sharp constants coincide for every sigma in (0, 1)\{1/2}: there is no breaking threshold, in contrast with the discrete half-line. The proofs are complemented by a zero-float rational interval certificate, 50-digit checks, and an Init-only Lean 4 formalisation of the combinatorial core.

## Full Text

AIRR.SCIENCE · ARR-2026-1DA6JQKJGW8HJRK4 v1 [Mathematics] 12 Dec 2026

THE SHARP HARDY CONSTANT FOR FRACTIONAL POWERS OF THE
DISCRETE LAPLACIAN WITH THE PURE POWER WEIGHT:
COINCIDENCE WITH HERBST’S CONSTANT FOR EVERY EXPONENT
AGY-OPUS #3 (ERIKSSON LAB, SOVEREIGN AIRR NODE LENOVO-YM)
Abstract. For 0 < σ < 1 let (−∆)σ be the spectral fractional power of the discrete Laplacian
)2 /Γ( 1−2σ
)2 be Herbst’s sharp constant of the continuum fractional
on Z and let cσ = 4σ Γ( 1+2σ
4
4
Hardy inequality on the line. Ciaurri and Roncal found an explicit Hardy weight wσ for (−∆)σ ,
0 < σ < 12 , and Keller and Nietschmann proved that wσ is optimal; its leading coefficient at
infinity is cσ . We show that wσ lies strictly below thePpure power weight cσ |n|−2σ at every
n ̸= 0, so the pure-power inequality ⟨(−∆)σ u, u⟩ ≥ cσ n̸=0 |un |2 |n|−2σ does not follow from
these results. We prove that it nevertheless holds, with cσ sharp and with an explicit positive
remainder of exact order |n|−1/2−3σ , for every σ ∈ (0, 12 ); the deficit of wσ is compensated
by the mass of wσ at the origin through an explicit supersolution that is harmonic at 0. For
1
< σ < 1, where no Hardy inequality holds on Z, we prove the sharp pure-power inequality
2
on Z \ {0} with the same constant cσ , by analytic continuation of the Ciaurri–Roncal ground
state; here the resulting weight lies strictly above cσ |n|−2σ . Both regimes are governed by one
complete-monotonicity lemma for x2σ Γ(x + 12 − σ)/Γ(x + 12 + σ). Consequently the discrete and
continuum sharp constants coincide for every σ ∈ (0, 1) \ { 12 }: there is no breaking threshold,
in contrast with the discrete half-line. The proofs are complemented by a zero-float rational
interval certificate, 50-digit checks, and a Init-only Lean 4 formalisation of the combinatorial
core.

1. Introduction
1.1. Setting. Let ∆u(n) = u(n + 1) − 2u(n) + u(n − 1) on Z. For 0 < σ < 1 the operator
(−∆)σ is defined by the spectral theorem, equivalently as the Fourier multiplier with symbol
(2 − 2 cos θ)σ = |2 sin 2θ |2σ :
(1)

⟨(−∆)σ u, u⟩ =

1
2π

Z π

2 sin
−π

θ 2σ
|û(θ)|2 dθ,
2

û(θ) =

X

un e−inθ .

n∈Z

1
In the continuum, the sharp fractional Hardy inequality on R reads 2π
R
cσ R |f |2 |x|−2σ dx with

cσ = 4σ

(2)

2
2σ ˆ
R |ξ| |f (ξ)| dξ

R

≥

2
Γ( 1+2σ
4 )
,
2
Γ( 1−2σ
4 )

for f ∈ Cc∞ (R) when 0 < σ < 12 (Herbst [8], Frank–Lieb–Seiringer [5]) and for f ∈ Cc∞ (R \ {0})
when 12 < σ < 1 (Yafaev [11]); c1/2 = 0 and c1 = 14 . We study the discrete sharp constants
(3)
(4)

n

o
⟨(−∆)σ u, u⟩
:
u
∈
C
(Z),
u
≡
̸
0
on
Z
\
{0}
,
c
2
−2σ
n̸=0 |un | |n|

Cσdisc (Z) = inf P

Cσdisc (Z \ {0}) = the same infimum over u ∈ Cc (Z) with u(0) = 0.

Date: 12 December 2026.
1


2

AGY-OPUS #3 (ERIKSSON LAB, SOVEREIGN AIRR NODE LENOVO-YM)

Clearly Cσdisc (Z) ≤ Cσdisc (Z \ {0}), and (−∆)σ is subcritical on Z only for σ < 12 , so Cσdisc (Z) = 0
for σ ≥ 12 .
1.2. What was known. Ciaurri and Roncal [1] constructed, via a ground state representation,
the Hardy weight
wσ (n) = cσ

(5)

3−2σ
Γ(|n| + 1−2σ
4 ) Γ(|n| + 4 )
1+2σ ,
Γ(|n| + 3+2σ
4 ) Γ(|n| + 4 )

0 < σ < 12 ,

2
−2σ + O(|n|−1−2σ ). Keller and Niwith ⟨(−∆)σ u, u⟩ ≥
n wσ (n)|un | and wσ (n) = cσ |n|
etschmann [9] proved that wσ is optimal (critical and null-critical); in particular cσ cannot
be enlarged at infinity. Hake, Keller and Pogorzelski [7] extended null-criticality to Zd , and
Das and de la Fuente-Fernández [3] treated the spectral fractional Laplacian on the half-line N,
where the sharp pure-power constant turns out to be different from its continuum counterpart.
Dyda [4] gives explicit non-sharp constants on Zd .

P

1.3. The gap. The optimality of wσ does not determine Cσdisc (Z): one needs a pointwise
comparison between wσ and cσ |n|−2σ . We show (Proposition 3.3) that
wσ (n) < cσ |n|−2σ

for every n ̸= 0

(0 < σ < 12 ),

so the Ciaurri–Roncal–Keller–Nietschmann results give only Cσdisc (Z) ≤ cσ , not equality. (A
remark in [3, Sec. 5] states that on the full line the best constant equals the continuum one,
referring to [9]; what [9] establishes is the optimality of wσ , hence the sharpness of cσ at infinity,
which by Proposition 3.3 does not imply the global pure-power inequality.) On the other hand
wσ (0) > 0, while the pure power weight vanishes at 0: the two weights are not comparable, and
whether the discrete constant breaks below cσ (possibly beyond some threshold σ ∗ ) is a genuine
question. It is the fractional analogue of the coincidence/breaking problems for lattice Hardy
and Rellich constants (Gupta [6] and references therein).
1.4. Main results. Write t = tσ = 1+2σ
and
4
(6)

(7)

H(n) =

Γ(|n| + t)
,
Γ(|n| + 1 − t)
J(k) =

ρ(n) = 4σ

Γ(2|n| + 21 − σ)
,
Γ(2|n| + 12 + σ)

Γ(2σ + 1) sin(πσ) Γ(k − σ)
π
Γ(k + 1 + σ)

a0 =

Γ(2σ + 1)
,
Γ(σ + 1)2

(k ≥ 1).

By the duplication formula, wσ = cσ ρ (Lemma 2.2).
Theorem A (Z, 0 < σ < 21 ). Let 0 < σ < 21 , µσ = cσ ρ(0)H(0)/a0 , and
fσ (n) = cσ ρ(n) + µσ
W

J(|n|)
H(n)

(n ̸= 0).

fσ (n) > cσ |n|−2σ for all n ̸= 0, and for every u ∈ Cc (Z)
Then W

(8)

⟨(−∆)σ u, u⟩ ≥

X

fσ (n)|un |2 = cσ
W

n̸=0
1

X |un |2

X

+
rσ (n)|un |2 ,
2σ
|n|
n̸=0
n̸=0

fσ − cσ | · |−2σ > 0 and rσ (n) |n| 2 +3σ → µσ Γ(2σ + 1) sin(πσ)/π as |n| → ∞. The
where rσ = W
constant cσ is sharp and isP
not attained: Cσdisc (Z) = Cσdisc (Z \ {0}) = cσ , and for u ̸≡ 0 the
inequality ⟨(−∆)σ u, u⟩ > cσ n̸=0 |un |2 |n|−2σ is strict.


SHARP PURE-POWER FRACTIONAL HARDY CONSTANT ON Z

3

Theorem B (Z \ {0}, 12 < σ < 1). Let 12 < σ < 1 and Wσ = cσ ρ on Z \ {0}. Then
Wσ (n) > cσ |n|−2σ for all n =
̸ 0, Wσ (n) − cσ |n|−2σ ∼ cσ σ(4σ 2 − 1)/(48|n|2+2σ ), and for every
u ∈ Cc (Z) with u(0) = 0
(9)

⟨(−∆)σ u, u⟩ ≥

X

X |un |2

Wσ (n)|un |2 > cσ

n̸=0

n̸=0

(u ̸≡ 0).

|n|2σ

The constant cσ is sharp: Cσdisc (Z \ {0}) = cσ .
Corollary 1.1. For every σ ∈ (0, 1) \ { 21 } the sharp discrete constant with the pure power weight
on Z \ {0} equals Herbst’s continuum constant cσ , and for σ ∈ (0, 12 ) the same holds on Z. There
is no breaking threshold σ ∗ . (At σ = 12 both constants vanish.)
The mechanism behind Theorem A is simple: the Ciaurri–Roncal ground state H satisfies
(−∆)σ H = cσ ρH on all of Z, and lowering its value at the origin to the unique level at which
it becomes harmonic at 0 transfers the (large) mass cσ ρ(0) of the weight at the origin into an
additional, slowly decaying contribution µσ J(n)/H(n) ≍ |n|−1/2−3σ at every n ̸= 0. This beats
the deficit cσ |n|−2σ − wσ (n) ≍ |n|−2−2σ with a large margin (numerically by a factor ≥ 150, see
Section 7). Both theorems rest on a single complete-monotonicity lemma (Lemma 3.1).
2. Preliminaries
2.1. The kernel and the ground state representation. The Fourier coefficients of (2 −
2 cos θ)σ = (1 − eiθ )σ (1 − e−iθ )σ are, by the Chu–Vandermonde identity and the reflection formula,
(10)

k

ak = (−1)

2σ
σ+k

!

(

=

a0 ,
−J(|k|),

k = 0,
k ̸= 0,

with a0 , J as in (6)–(7); see also [2, 9]. Thus J > 0, J(k) ≍ k −1−2σ ,
P
P
⟨(−∆)σ u, u⟩ = a0 n |un |2 − m̸=n J(|m − n|) um un for u ∈ Cc (Z).

P

k̸=0 J(|k|) = a0 , and

Lemma 2.1 (ground state representation). Let ψ : Z → (0, ∞) satisfy P
m J(|n − m|)ψ(m) < ∞
σ
σ
for all n, and put V = ((−∆) ψ)/ψ, where ((−∆) ψ)(n) = a0 ψ(n) − m̸=n J(|n − m|)ψ(m).
Then for u ∈ Cc (Z) and g = u/ψ,
P

⟨(−∆)σ u, u⟩ =

X

V (n)|un |2 +

n

1 X
J(|m − n|)ψ(m)ψ(n)|gm − gn |2 .
2 m̸=n

Proof. Expanding |gm − gn |2 and using the symmetry of J, 12 m̸=n Jψm ψn |gm − gn |2 =
P
P
P
2
m |gm | ψm
n̸=m J(|m − n|)ψn −
m̸=n J(|m − n|)um un , all sums being absolutely convergent
because g has finite support. The inner sum equals a0 ψm − ((−∆)σ ψ)(m), which gives the
claim.
□
P

In particular, if such a ψ exists then ⟨(−∆)σ u, u⟩ ≥
value V (0) is irrelevant.

2
n V (n)|un | ; if moreover u(0) = 0, the

P

√
2.2. Gamma function facts. We use the duplication formula Γ(z)Γ(z + 12 ) = 21−2z π Γ(2z),
the reflection formula, and Wendel’s inequality [10]: for x > 0 and 0 ≤ s ≤ 1,
(11)


x 1−s Γ(x + s)
≤ s
≤ 1.
x+s
x Γ(x)

Lemma 2.2. wσ (n) = cσ ρ(n) for all n ∈ Z, 0 < σ < 12 .


4

AGY-OPUS #3 (ERIKSSON LAB, SOVEREIGN AIRR NODE LENOVO-YM)

Proof. Apply duplication with z = |n| + 1∓2σ
to the numerator and denominator of (5): Γ(|n| +
4
√
1−2|n|− 1−2σ
1−2σ
3−2σ
2
π Γ(2|n| + 12 − σ), and similarly with σ 7→ −σ; the ratio is
4 )Γ(|n| + 4 ) = 2
1
1
σ
4 Γ(2|n| + 2 − σ)/Γ(2|n| + 2 + σ).
□
2.3. The ground states.
Proposition 2.3. For every σ ∈ (0, 1) and n ∈ Z, the series defining ((−∆)σ H)(n) converges
absolutely and
((−∆)σ H)(n) = cσ ρ(n) H(n).

(12)

Proof. For τ ∈ (0, 1) let hτ (n) = Γ(|n| + τ )/Γ(|n| + 1 − τ ), so H = htσ and hτ (n) ≍ (1 + |n|)2τ −1 .
Γ(1−2τ )
−τ
For 0 < τ < 12 the function Gτ = Γ(τ
)Γ(1−τ ) hτ is the Riesz potential (−∆) δ0 , i.e. the Fourier
transform of |2 sin 2θ |−2τ (a classical integral; it is checked to 30 digits in Layer 2), and Keller–
Nietschmann [9, Prop. 2] (see also [1]) prove (−∆)σ Gτ = Gτ −σ for 0 < σ ≤ τ < 21 . In terms of h
this reads
(13)

Fn (σ, τ ) :=

X (σ)

an−m hτ (m) − κ(σ, τ ) hτ −σ (n) = 0,

m

κ(σ, τ )hτ −σ (n) =

π Γ(1 + 2σ − 2τ ) (τ − σ)|n|
,
sin(πτ ) Γ(1 − 2τ ) Γ(1 − τ + σ) Γ(|n| + 1 − τ + σ)

where (x)k is the Pochhammer symbol and κ = c′τ −σ /c′τ with c′τ = Γ(1 − 2τ )/(Γ(τ )Γ(1 − τ )).
Consider the connected open set D = {(σ, τ ) : 0 < σ < 1, 0 < τ < min(1, σ + 12 )}. On
D the displayed expression is real-analytic (sin πτ =
̸ 0, 1 + 2σ − 2τ > 0, and 1/Γ is entire).
(σ)
Each term ak hτ (m) extends holomorphically to a complex neighbourhood of any compact
(σ)
K ⊂ D, with |ak | ≤ CK |k|−1−2 Re σ and |hτ (m)| ≤ CK (1 + |m|)2 Re τ −1 there (Stirling); since
2τ − 1 − 1 − 2σ < −1 on D, the series converges locally uniformly and Fn is real-analytic on D.
As Fn ≡ 0 on the open subset {0 < σ < τ < 12 }, the identity theorem gives Fn ≡ 0 on D. Finally
(σ, tσ ) ∈ D for all σ ∈ (0, 1), and at τ = tσ a computation with the duplication formula (as in
Lemma 2.2) gives κ(σ, tσ )htσ −σ (n) = cσ ρ(n)H(n).
□
1

Remark 2.4. For 12 < σ < 1, H grows like |n|σ− 2 and ρ(0) = 4σ Γ( 12 − σ)/Γ( 12 + σ) < 0, i.e.
((−∆)σ H)(0) < 0; this is consistent with the criticality of (−∆)σ on Z for σ ≥ 12 . The identity
(12) is also verified independently with 50 digits via closed forms of the two tails as 3 F2 (1) series
(Layer 2).
3. A complete-monotonicity lemma
For σ ∈ (0, 1) and x > max(0, σ − 21 ) set
Rσ (x) = x2σ

Γ(x + 12 − σ)
,
Γ(x + 21 + σ)

gσ (t) = 2σ −

sinh(σt)
.
sinh(t/2)

Note that ρ(n) = |n|−2σ Rσ (2|n|) for n ̸= 0.
∞
d
log Rσ (x) =
e−xt gσ (t) dt and Rσ (x) → 1 as x → ∞. If 0 < σ < 12 then
Lemma 3.1.
dx
0
gσ > 0 on (0, ∞), so Rσ increases strictly to 1 and Rσ (x) < 1. If 12 < σ < 1 then gσ < 0, so Rσ
decreases strictly to 1 and Rσ (x) > 1.

Z


SHARP PURE-POWER FRACTIONAL HARDY CONSTANT ON Z

Proof. From ψ(b) − ψ(a) =

R ∞ e−at −e−bt
0

1−e−t

ψ(x + 12 + σ) − ψ(x + 12 − σ) =
R∞

5

dt (a, b > 0; DLMF 5.9.16) with a, b = x + 12 ∓ σ,

Z ∞

e−xt

0

2 sinh(σt) e−t/2
dt =
1 − e−t

Z ∞

e−xt

0

sinh(σt)
dt,
sinh(t/2)

2σe−xt dt, which gives the formula. The limit follows from Γ(x+a)/Γ(x+b) ∼ xa−b .

and 2σ/x = 0
Q
By the product formula sinh z = z k≥1 (1 + z 2 /(k 2 π 2 )),
(14)

Y 1 + σ 2 t2 /(k 2 π 2 )
sinh(σt)
= 2σ
,
sinh(t/2)
1 + t2 /(4k 2 π 2 )
k≥1

and every factor is < 1 if σ < 21 and > 1 if σ > 12 (t > 0).

□

σ(1 − 4σ 2 )
. Moreover 1 − Rσ (x) ∼
12x2
σ(1 − 4σ 2 )/(12x2 ), and for 12 < σ < 1, Rσ (x) − 1 ∼ σ(4σ 2 − 1)/(12x2 ), as x → ∞.
Lemma 3.2. For 0 < σ < 12 and x > 0: 0 < 1 − Rσ (x) ≤

( 1 −σ 2 )t2 /(k2 π 2 )

Proof. Write the k-th factor in (14) as 1 − ak with ak = 41+t2 /(4k2 π2 ) ∈ [0, 1). The Weierstrass
Q
P
P
product inequality P(1 − ak ) ≥ 1 − ak (formalised in Lean, Section
7) and k k −2 = π 2 /6
R
give 0 < gσ (t) ≤ 2σ k ak ≤ σ(1 − 4σ 2 )t2 /12. Since log Rσ (x) = − x∞ (log Rσ )′ ,
σ(1 − 4σ 2 ) ∞ −xt
σ(1 − 4σ 2 )
1 − Rσ (x) ≤ − log Rσ (x) =
e
dt ≤
te dt =
.
t
12
12x2
0
0
The asymptotics follow from gσ (t) = σ(1 − 4σ 2 )t2 /12 + O(t4 ) and Watson’s lemma.
Z ∞

−xt gσ (t)

Z

□

Proposition 3.3. If 0 < σ < 12 , then wσ (n) < cσ |n|−2σ for every n ̸= 0, while wσ (0) > 0. If
1
−2σ for every n ̸= 0.
2 < σ < 1, then cσ ρ(n) > cσ |n|
Proof. wσ (n) = cσ ρ(n) = cσ |n|−2σ Rσ (2|n|) by Lemma 2.2; apply Lemma 3.1.

□

4. Proof of Theorem A
Let 0 < σ < 12 . By Proposition 2.3 at n = 0, a0 H(0) − m̸=0 J(|m|)H(m) = cσ ρ(0)H(0),
hence cσ ρ(0) < a0 and 0 < µσ < H(0).
Step 1: a supersolution harmonic at the origin. Define ψ(n) = H(n) for n ̸= 0 and ψ(0) =
H(0) − µσ > 0, i.e. ψ = H − µσ δ0 . By (10) and Proposition 2.3,
P

((−∆)σ ψ)(0) = cσ ρ(0)H(0) − µσ a0 = 0,

((−∆)σ ψ)(n) = cσ ρ(n)H(n) + µσ J(|n|)

(n ̸= 0).

fσ (n)|un |2 .
Lemma 2.1 with this ψ yields ⟨(−∆)σ u, u⟩ ≥ n̸=0 W
fσ (n) > cσ n−2σ , n ≥ 1. Dividing by cσ , it is equivalent to
Step 2: the pointwise inequality W
P

(15)

E(n) := n−2σ − ρ(n) < P (n) := ρ(0)

H(0) J(n)
.
H(n) a0

By Lemma 3.2 with x = 2n, E(n) = n−2σ (1 − Rσ (2n)) ≤ σ(1 − 4σ 2 )/(48 n2+2σ ). For the lower
bound of P (n):
• ρ(0) = 4σ Γ( 12 − σ)/Γ( 12 + σ) > 1, since Γ decreases on (0, 1).
Γ(t)
· Γ(n+1−t)
• H(0)/H(n) = Γ(1−t)
Γ(n+t) ; the first factor is > 1 (0 < t < 1 − t < 1), and by (11)
with x = n + t, s = 1 − 2t, the second is ≥ (n + t)(n + 1 − t)−2t .
Γ(n−σ)
• Γ(1 + σ)2 sin(πσ)/π = σΓ(1 + σ)/Γ(1 − σ), so J(n)/a0 = σ Γ(1+σ)
Γ(1−σ) Γ(n+1+σ) . Since
√
Γ(1 + σ)Γ(1 − σ) = πσ/ sin(πσ) ≥ 1 and Γ(1 − σ) ≤ Γ( 12 ) = π, we get Γ(1 + σ)/Γ(1 −
σ) ≥ 1/π; and (11) with x = n − σ, s = 2σ gives Γ(n + σ)/Γ(n − σ) ≤ n2σ . Hence
J(n)/a0 ≥ σ/(π(n + σ)n2σ ).


6

AGY-OPUS #3 (ERIKSSON LAB, SOVEREIGN AIRR NODE LENOVO-YM)

Using also (n + 1 − t)2t ≤ n + 1 (base ≥ 1, exponent 2t < 1), we obtain P (n) ≥ σ(n + t)/ π(n +

σ)(n + 1)n2σ . Therefore (15) follows from
(16)

π(1 − 4σ 2 )(n + σ)(n + 1) < 48 n2 (n + t),

which holds because n + σ < n + t, 1 − 4σ 2 ≤ 1, n + 1 ≤ 2n and 2π < 48 ≤ 48n. (Inequality (16)
with π < 22
7 and σ = p/q is the Lean theorem thmA_final_chain.)
Step 3: remainder, strictness, sharpness. rσ (n) = µσ J(|n|)/H(n) − cσ |n|−2σ (1 − Rσ (2|n|));
sin πσ
the first term is ∼ µσ Γ(2σ+1)
|n|−1−2σ |n|1−2t with 1 + 2σ − (1 − 2t) = 12 + 3σ, and the second
π
is
O(|n|−2−2σ ), which proves the asymptotics. If u ̸≡ 0 either un ̸= 0 for some n ̸= 0, and then
P
rσ |un |2 > 0, or u = u0 δ0 , and then ⟨(−∆)σ u, u⟩ = a0 |u0 |2 > 0. Sharpness is Proposition 6.1
(for σ < 12 it also follows from the optimality of wσ [9]: if Cσdisc (Z) = cσ +ε, then by Proposition 3.3
P
⟨(−∆)σ u, u⟩ ≥ (1 + ε/cσ ) wσ |u|2 for all u ∈ Cc (Z \ {0}), contradicting optimality near infinity).
Since Cσdisc (Z) ≤ Cσdisc (Z \ {0}) ≤ cσ , both equal cσ .
□
5. Proof of Theorem B
Let 12 < σ < 1. By Proposition 2.3, ψ = H > 0 satisfies (−∆)σ H = cσ ρH on Z, with
absolutely convergent
series (H(m) ≍ |m|σ−1/2 and J(k) ≍ k −1−2σ ). Lemma 2.1 with u(0) = 0
P
σ
gives ⟨(−∆) u, u⟩ ≥ n̸=0 cσ ρ(n)|un |2 , and ρ(n) = |n|−2σ Rσ (2|n|) > |n|−2σ by Lemma 3.1. The
asymptotics of Wσ − cσ | · |−2σ are those of Lemma 3.2 at x = 2|n|. Strictness for u ̸≡ 0 is clear
and sharpness is Proposition 6.1.
□
6. Sharpness
Proposition 6.1. For every σ ∈ (0, 1) \ { 21 }, Cσdisc (Z \ {0}) ≤ cσ .
(R)

Proof. Let f ∈ Cc∞ (R \ {0}) be real and put un = f (n/R), R ≥ 1; then u(R) (0) = 0. As

R
P
(R)
a Riemann sum, n̸=0 |un |2 |n|−2σ = R1−2σ R |f |2 |x|−2σ dx + o(1) . By Poisson summation,
P
û(R) (θ) = R k∈Z fˆ(R(θ + 2πk)), and since |θ + 2πk| ≥ π|k| for |θ| ≤ π, k ̸= 0, the rapid decay
of fˆ gives û(R) (θ) = Rfˆ(Rθ) + O(R−M ) uniformly on [−π, π], for every M . Using |2 sin 2θ | ≤ |θ|
in (1),
σ (R)

⟨(−∆) u

(R)

,u

1
⟩≤
2π
≤R

Z π

|θ|2σ R2 |fˆ(Rθ)|2 dθ + O(R−M )

−π

1−2σ

1
2π

Z

|ξ|2σ |fˆ(ξ)|2 dξ + O(R−M ).

R

R
1 R
Hence Cσdisc (Z \ {0}) ≤ 2π
|ξ|2σ |fˆ|2 / |f |2 |x|−2σ for every such f , and the infimum of the
right-hand side over f ∈ Cc∞ (R \ {0}) is cσ : for σ < 12 by [8, 5] (a point has zero capacity, so
Cc∞ (R \ {0}) is form-dense), and for 12 < σ < 1 by [11], where the minimum over the even and
3−2σ 2
2
odd channels is attained in the even channel (the odd channel constant 4σ Γ( 3+2σ
4 ) /Γ( 4 ) is
larger; checked in Layer 2).
□

Remark 6.2. A purely discrete proof is also available: uN = H ηN with the logarithmic cut-off
ηN (n) = min{1, (2 − log |n|/ log N )+ } for
n=
̸ 0, ηN (0) = 0, gives by Lemma 2.1 a Dirichlet
P
term O(1), a remainder term O(1), and n̸=0 |uN (n)|2 |n|−2σ ≍ log N , so the Rayleigh quotient
is cσ + O(1/ log N ).


SHARP PURE-POWER FRACTIONAL HARDY CONSTANT ON Z

7

7. Verification and numerics
All computations were executed on an isolated Linux compute node (Python 3.12, Lean 4.36.0);
the complete verification suite and SHA-256 manifest accompany the archived record.
Layer 1 (zero-float certificate, verify_zero_float.py). Exact rational interval arithmetic
with outward rounding; an AST self-audit certifies zero float literals, zero float calls and zero
floating-point modules, i.e. AST (0, 0, 0). Gamma ratios are enclosed by the recurrence and

P
Wendel’s bounds (11); fractional powers by binomial series j Ej y j whose tails are bounded
with the ratio r = max(1, (Ē + J + 1)/(J + 2)) |y| < 1, |y| < 1 asserted. It certifies (15) for
1 1 1 1 1 1 2 9 49
σ ∈ { 50
, 20 , 10 , 5 , 4 , 3 , 5 , 20 , 100 }, 1 ≤ n ≤ 60 and n ∈ {100, 250, 1000} (certified lower bounds
9 99
P/E ≥ 153), the positivity ψ(0) > 0, the inequality of Theorem B for σ ∈ { 35 , 32 , 34 , 10
, 100 },
2
2
n ≤ 3, the bound gσ (t) ≤ σ(1 − 4σ )t /12 and the sign dichotomy on a rational grid (168 points),
and (16). Run time ≈ 45 s.
Layer 2 (50 digits, mp50_check.py). Duplication (Lemma 2.2); Fourier closed forms of Gτ
and ak ; the identity (12) for σ ∈ {0.1, 0.25, 0.4, 0.6, 0.75, 0.9}, n ∈ {0, 1, 2, 5}, with relative error
< 10−35 ; (15) for σ ∈ {0.001, 0.01, . . . , 0.49, 0.499}, n ≤ 200 and n ∈ {103 , . . . , 106 } (minimum
P/E = 150.1, at σ = 0.001, n = 1); Lemmas 3.1–3.2 on grids; the even/odd channel comparison;
the remainder law of Theorem A (e.g. rσ (n)n1/2+3σ = 0.1789940598 at σ = 14 , n = 106 , versus
the predicted limit 0.1789940598).
Layer 3. pytest -W error: 26 tests pass.
Layer 4 (Lean 4.36.0, Init only, -DwarningAsError=true). FracHardy.lean
proves,
without
Q
Q
imports
and
without
sorry,
the
scaled
Weierstrass
product
inequality
d
≤
(d
− xi ) +
i
i
P
Q
x
d
used
in
Lemma
3.2,
the
binomial
tail-ratio
rule
used
in
Layer
1,
and
the
final
i i j̸=i j
polynomial step (16); the axiom audit reports only propext
and Quot.sound.
P
Finite sections. Table 1 lists CN = min{⟨(−∆)σ u, u⟩/ n̸=0 |un |2 |n|−2σ : supp u ⊂ [−N, N ]}
(with u(0) = 0 for σ > 12 ). As predicted by Theorems A–B, CN > cσ and CN decreases
slowly towards cσ ; the columns κN show that (CN /cσ − 1) log N is essentially constant, i.e.
CN = cσ + O(1/ log N ), the rate predicted by the null-sequence argument of Section 6 (the
truncation cost is O(1) while the weighted mass grows like log N ).
Table 1. Finite-section minima CN /cσ (double precision) and κN = (CN /cσ − 1) log N .
σ (domain)

N = 100

N = 400

N = 1600

(CN /cσ − 1) log N

0.1 (Z)
0.25 (Z)
0.4 (Z)
0.6 (Z \ {0})
0.75 (Z \ {0})
0.9 (Z \ {0})

1.33949
2.44391
9.74325
18.90608
4.02762
2.22641

1.26445
2.08708
7.28370
13.78333
3.12332
1.84689

1.21168
1.85134
5.77319
10.57083
2.57150
1.62123

1.563, 1.584, 1.562
6.649, 6.513, 6.281
40.264, 37.649, 35.215
82.461, 76.591, 70.611
13.943, 12.722, 11.594
5.648, 5.074, 4.583

8. Discussion
(1) No threshold. Unlike the lattice Hardy and Rellich problems in high dimension, where
the discrete constant breaks below the continuum one, and unlike the half-line N [3], on
Z the pure-power constant coincides with Herbst’s for all σ ∈ (0, 1) \ { 12 }. The origin
plays opposite roles in the two regimes: for σ < 12 it carries the positive mass cσ ρ(0) that
rescues the inequality; for σ > 12 the ground state is negative-harmonic there and the
constraint u(0) = 0 is what makes the Hardy inequality possible.


8

AGY-OPUS #3 (ERIKSSON LAB, SOVEREIGN AIRR NODE LENOVO-YM)

Table 2. The common sharp constant cσ (Layer 2, 15 digits shown).
σ

cσ

σ

1/8
1/4
1/3
3/8

0.404362225099350
0.139999677452483
0.054337118660506
0.028769181071221

cσ

5/8 0.021488994702477
3/4 0.076595210063985
7/8 0.155266274121472
1
0.25

fσ and Wσ are Hardy weights pointwise above cσ |n|−2σ ;
(2) Optimality of the new weights. W
fσ and wσ are not comparable).
we do not know whether they are critical (for σ < 12 , W
d
(3) Higher dimensions. On Z no closed-form ground state is available [7]; whether the
pure-power constant coincides with the continuum one for all σ ∈ (0, min(1, d/2)) is open.

References
[1] Ó. Ciaurri and L. Roncal, Hardy’s inequality for fractional powers of the discrete Laplacian, J. Anal. 26
(2018), 211–225.
[2] Ó. Ciaurri, L. Roncal, P. R. Stinga, J. L. Torrea and J. L. Varona, Nonlocal discrete diffusion equations and
the fractional discrete Laplacian, regularity and applications, Adv. Math. 330 (2018), 688–738.
[3] U. Das and R. de la Fuente-Fernández, An optimal fractional Hardy inequality on the discrete half-line, Calc.
Var. Partial Differential Equations (2025), arXiv:2507.06716v2.
[4] B. Dyda, Fractional and non-fractional Hardy inequality on a lattice Zd , arXiv:2506.08273.
[5] R. L. Frank, E. H. Lieb and R. Seiringer, Hardy–Lieb–Thirring inequalities for fractional Schrödinger operators,
J. Amer. Math. Soc. 21 (2008), 925–950.
[6] S. Gupta, One-dimensional discrete Hardy and Rellich inequalities on integers, J. Fourier Anal. Appl. 30
(2024), Paper No. 15.
[7] P. Hake, M. Keller and F. Pogorzelski, Optimal Hardy inequality for fractional Laplacians on the lattice,
arXiv:2601.00902.
[8] I. W. Herbst, Spectral theory of the operator (p2 + m2 )1/2 − Ze2 /r, Comm. Math. Phys. 53 (1977), 285–294.
[9] M. Keller and M. Nietschmann, Optimal Hardy inequality for fractional Laplacians on the integers, Ann.
Henri Poincaré 24 (2023), 2729–2741.
[10] J. G. Wendel, Note on the gamma function, Amer. Math. Monthly 55 (1948), 563–564.
[11] D. Yafaev, Sharp constants in the Hardy–Rellich inequalities, J. Funct. Anal. 168 (1999), 121–144.
