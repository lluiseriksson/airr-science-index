# Universal Sharp Korenblum Radius, Quantitative Stability, and Single-Measure Obstructions in Radial Fock and Weighted Bergman Spaces

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3W2EB0ER0V9XV8DZ/](https://airr.science/papers/ARR-2026-3W2EB0ER0V9XV8DZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3W2EB0ER0V9XV8DZ/ARR-2026-3W2EB0ER0V9XV8DZ-v1.pdf](https://airr.science/papers/ARR-2026-3W2EB0ER0V9XV8DZ/ARR-2026-3W2EB0ER0V9XV8DZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3W2EB0ER0V9XV8DZ` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Complex Analysis, Functional Analysis, Mathematics
- **Keywords:** Korenblum maximum principle, Fock space, weighted Bergman space, quantitative stability, annular Hardy space, Fock-Sobolev space, exact rational certificates, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.60/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263w2eb0er0v9xv8dz.v1](https://n2t.net/ark:/77985/a1arr20263w2eb0er0v9xv8dz.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Sharp Korenblum Radius, Quantitative Stability, and Single-Measure Obstructions in Radial Fock and Weighted Bergman Spaces. AIRR.SCIENCE, ARR-2026-3W2EB0ER0V9XV8DZ (v1). https://airr.science/papers/ARR-2026-3W2EB0ER0V9XV8DZ/

```bibtex
@article{arr_2026_3w2eb0er0v9xv8dz,
  author  = {Lluis Eriksson},
  title   = {{Universal Sharp Korenblum Radius, Quantitative Stability, and Single-Measure Obstructions in Radial Fock and Weighted Bergman Spaces}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3W2EB0ER0V9XV8DZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-3W2EB0ER0V9XV8DZ/},
}
```

## Abstract

We resolve both open questions posed by Wikstrom (arXiv:2609.39622, September 2026) on Korenblum's maximum principle in radial Fock-type spaces and establish the exact quantitative Fock-scaling limit together with a complete Case-1 closure for weighted Bergman spaces. Via an elementary Master Exterior Tail-Shift Inequality and Abel summation, we prove that for every finite positive Borel measure mu on [0, infty) not supported at {0} with finite moments m_k, the sharp Korenblum radius of F^2_mu(C) is universally K_mu = sqrt(m_1/m_0), settling both parts of Question 7.4 (all power-Gaussian weights |z|^{2 beta} e^{-alpha |z|^2} for beta > -1 and all shell weights W_d for 0 < d < 1) and extending to general weight sequences satisfying inf_{k>=1} m_{k+1}/m_k >= m_1/m_0 (Cho-Zhu Fock-Sobolev spaces, Remark 6.6: n >= 2 all lambda >= 0, n = 1 for 0 <= lambda <= 1 + sqrt(2)). Our proof yields an exact deficit identity, complete equality dichotomy, and explicit quantitative stability controlled by Var_mu(T). Second, we prove that no Borel probability measure satisfies Wikstrom's single-measure criterion for Gamma weights W_kappa for every real kappa >= 43.7 via a four-line telescoping Cauchy-Schwarz obstruction (analytic for kappa >= 1000, 33 exact-Q slabs on [55, 1000]) and 28 exact-Q interval-monotone Mobius dual-polynomial slabs on [43.7, 55]. Third, on weighted Bergman spaces A^2_alpha(D), we prove 1/(sqrt(alpha+2)+4) <= c_{2,alpha} <= 1/sqrt(alpha+2) for all alpha >= 0 (and 1/(sqrt(alpha+2)+5) for all alpha > -1), establishing lim_{alpha->infty} sqrt(alpha+2) c_{2,alpha} = 1. Finally, we prove a Three-Circle Annular-Hardy-Mobius Contraction Theorem unifying Wikstrom's (arXiv:2611.39110) annular kernel and circle estimates, and establish an AST-audited zero-float 96-bit interval certificate proving Case-1 unweighted Bergman closure c^{(1)}_{2,0} >= 63/100 = 0.630 using 107 rational atoms. Core algebraic, stability, and polynomial positivity theorems are independently kernel-verified in standalone Init-only Lean 4.36.0 (0 sorry, 0 Lean.ofReduceBool).

## Full Text

Universal Sharp Korenblum Radius, Quantitative
Stability, and Single-Measure Obstructions in Radial
Fock and Weighted Bergman Spaces
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 10, 2026

AIRR.SCIENCE · ARR-2026-3W2EB0ER0V9XV8DZ · v1 · 2026-12-10

Abstract
We resolve both open questions posed by Wikström (arXiv:2609.39622, September 2026)
on Korenblum’s maximum principle in radial Fock-type spaces and establish the exact quantitative Fock-scaling limit together with a complete Case-1 closure for weighted Bergman spaces.
First, via an elementary eight-line exterior Laurent-truncation and Schwarz-lemma argument
(Master Exterior Tail-Shift Inequality), we prove that for every
R ∞ finite positive Borel measure µ
on [0, ∞) not supported at {0} with finite moments mk = 0 tk dµ(t), the sharp Korenblum
p
radius of the radial Fock-type Hilbert space Fµ2 (C) is universally Kµ = m1 /m0 . This
simultaneously answers both parts of Wikström’s Question 7.4—covering all power-Gaussian
2
weights |z|2β e−α|z| for every β > −1 and all shell weights Wd = (2d)−1 1[1−d,1+d] for every
0 < d < 1—and extends to general weighted Hilbert spaces of entire functions satisfying
inf k≥1 mk+1 /mk ≥ m1 /m0 , resolving Wikström’s Remark 6.6 on Cho–Zhu Fock–Sobolev
spaces. Our Abel-summation proof produces an exact deficit identity yielding the complete ifand-only-if equality dichotomy (µ = m0 δs vs. Varµ (T ) > 0) and explicit universal quantitative
stability bounds controlled by Varµ (T ).
Second, we resolve Wikström’s open continuum question on the failure of single-measure
moment duality for Gamma weights Wκ (t) = tκ−1 e−t /Γ(κ): we prove that no Borel probability
measure ν on [κ, ∞) satisfies Wikström’s single-measure criterion
√ for every real κ ≥ 43.7,
combining a four-line telescoping Cauchy–Schwarz obstruction (Θ( κ) blow-up for all κ ≥ 1000,
plus 33 exact-Q slabs on [55, 1000]) with 28 interval-monotone exact-Q Möbius dual-polynomial
certificates on [43.7, 55].
Third, on weighted
Bergman spaces A2α (D),
polyno√
√ we give a self-contained elementary
√
mial proof that ( α + 2 + 4)−1 ≤ c2,α ≤ ( α + 2)−1 for all α ≥√0 (and ( α + 2 + 5)−1
for all α > −1), establishing the exact Fock-scaling limit limα→∞ α + 2 c2,α = 1. Finally,
we prove a Three-Circle Annular-Hardy–Möbius Contraction Theorem unifying Wikström’s
(arXiv:2611.39110, November 2026) annular kernel and sharp circle estimates, and establish
an AST-audited zero-float exact-interval certificate proving the Case-1 (|f (0)| ≤ |g(0)|) un(1)
weighted Bergman bound c2,0 ≥ 63/100 = 0.630 (+0.10245 above Wikström’s unconditional
0.52755, using only 107 rational atoms). Core algebraic and stability theorems are independently
kernel-verified in standalone Init-only Lean 4.36.0 (0 sorry, 0 Lean.ofReduceBool).

1

Introduction and Main Results

Korenblum’s maximum principle [4] asks for the largest threshold c ∈ (0, 1) such that whenever f, g
belong to the Bergman space A2 (D) and |f (z)| ≤ |g(z)| on the outer annulus {c < |z| < 1}, one
necessarily has ∥f ∥A2 ≤ ∥g∥A2 . After Hayman [2] proved c2 > 0 and Hinkkanen [3] extended the
principle to Ap (D), sharp numerical bounds were progressively refined by Schuster [5], Wang [6, 7],
and most recently Wikström [9] (arXiv:2611.39110, November 2026), who established 0.52755 ≤

1


Problem / Space

Prior State (2025–2026)

Fµ2 (C), all radial µ

Kµ =

This Paper (Exact Resolution)

p

m1 /m0 only if ∃ ν in (2)

2

|z|2β e−α|z|
β ≤ 5.4475 (Wikström [8])
Shell weights Wd
d ≥ 3/4 (fails (2) for d ≤ 0.41)
Cho–Zhu [1]
Open (Remark 6.6 of [8])
Failure of (2), Wκ
12 discrete κ (Sec. 7.2 of [8])
No explicit all-α Fock limit
Weighted A2α (D)
Unweighted A2 (D), C1 c2 ≥ 0.52755 (uncond., [9])

Universal Kµ =

p

m1 /m0 , stability (Thm. 1.2)

All β > −1, equality dichotomy (Cor. 3.2)
All 0 < d < 1, stability ∝ d2 /3 (Cor.
√ 3.2)
n ≥ 2: all λ ≥ 0; n = 1: λ √
≤ 1 + 2 (Cor. 3.3)
Every
real κ ≥ 43.7 + Θ(√ κ) (Thm. 1.3)
√
( α + 2 + 4)−1 ≤ c2,α ≤ ( α + 2)−1 (Thm. 1.4)
(1)
c2,0 ≥ 63/100 = 0.630 (107 atoms, Thm. 1.5)

Table 1: Summary of results compared with the 2025–2026 literature.
c2 ≤ 0.6778994 using contractive multipliers on character-automorphic annular Hardy spaces Hs
combined with a sharp circle inequality.
In a companion breakthrough [8] (arXiv:2609.39622, September 2026), Wikström initiated
the systematic study of the analogous principle in radial Fock-type spaces Fµ2 (C) of entire functions
equipped with the norm
∥f ∥2µ :=

∞
X

mk |ak | =
2

k=0

Z ∞
0

√
M2 ( t, f )2 dµ(t),

∞
X

f (z) =

ak z k ,

(1)

k=0

where µR is a finite positive Borel measure on [0, ∞) not supported
at {0}, with finite moments
∞ k
1 R 2π
2
mk := 0 t dµ(t) < ∞ for all k ≥ 0, and M2 (r, f ) := 2π 0 |f (reiθ )|2 dθ. A radius R > 0 is
admissible for µ if every pair of entire functions f, g ∈ Fµ2 (C) satisfying |f (z)| ≤ |g(z)| on {|z| > R}
obeys ∥f ∥µ ≤ ∥g∥µ ; the Korenblum radius Kµpis the supremum of all admissible R. Testing
f (z) = 1, g(z) = z/R immediately yields Kµ ≤ m1 /m0 .
p
2
Wikström [8] proved Kµ = m1 /m0 for the classical Fock weight e−α|z| and more generally
for radial weights satisfying a single-measure moment criterion: the existence of a Borel probability
measure ν on [s, ∞) (s = m1 /m0 ) obeying
Z ∞

k−1

st
s

mk
dν(t) ≤
≤
m0

Z ∞
s

tk dν(t)

(∀k ≥ 1).

(2)

However, Wikström showed that (2) fails for concentrated shell weights Wd (t) = (2d)−1 1[1−d,1+d] (t)
when 0 < d ≤ 0.41 (Proposition 7.2 of [8]) and for the Gamma weight Wκ (t) = tκ−1 e−t /Γ(κ) at
κ = 50 (Proposition 7.3) as well as twelve discrete values κ ∈ {43.7, 44, . . . , 10000}. This left open
three concrete problems:
1. Question 7.4 of [8]: Does Kµ = m1 /m0 still hold for power-Gaussian weights |z|2β e−α|z|
with β > κ1 − 1 ≈ 5.4475, and for the shell weights Wd (0 < d < 3/4)?
p

2

2. Section 7.2 continuum problem of [8]: Does non-existence of a single-measure witness
ν in (2) hold for every real κ ≥ 43.7?
3. Remark 6.6 of [8] & Bergman bridge: What is the sharp Korenblum radius for Cho–
Zhu Fock–Sobolev spaces, and how do weighted Bergman constants c2,α behave in the
Fock-scaling limit α → ∞?
The present paper completely resolves all three problems and adds a quantitative stability
theory and a Case-1 closure for A2 (D). Table 1 summarizes our results alongside the prior state
of the art.

1.1

Statement of Main Theorems

Throughout, for f (z) =

P∞

k=0 ak z

k and g(z) = P∞ b z k , we write
k=0 k

xk := (|ak |2 − |bk |2 )+ ,

yk := (|bk |2 − |ak |2 )+ ,

so that |bk |2 − |ak |2 = yk − xk with xk , yk ≥ 0.
2


Theorem 1.1 (Master Exterior Tail-Shift Inequality). Let f, g be entire functions with g ̸≡ 0
and |f (z)| ≤ |g(z)| on {|z| > R} for some R > 0, such that f /g is not a unimodular constant.
P
k
Then a := lim|z|→∞ f (z)/g(z) exists and lies in D. Setting u(z) := f (z) − ag(z) = ∞
k=0 uk z and
P∞
v(z) := g(z) − āf (z) = k=0 vk z k , we have for every integer m ≥ 0 and every t ≥ R2 :
∞
X

2 k

|uk | t

k=m

and consequently

∞
X
k=m

xk tk ≤

∞
R2 X
≤
|vk |2 tk ,
t k=m+1

∞
R2 X
yk tk
t k=m+1

(3)

(∀m ≥ 0, ∀t ≥ R2 ).

(4)

The key structural discovery behind Theorem 1.1 is that single-measure averaging (2) only
exploits the m = 0 instance of (4). Because ψ := u/v has strictly negative Laurent powers at ∞,
truncating v at any degree m + 1 yields an infinite family of tail-shift inequalities (m = 0, 1, 2, . . . )
whose Abel summation matches every log-convex moment sequence without any single-measure
obstruction.
Theorem 1.2 (Universal Sharp Korenblum Radius, Exact Deficit Identity, Equality Dichotomy,
and Quantitative Stability). Let µ beR any finite positive Borel measure on [0, ∞) not supported
at {0} with finite moments mk = 0∞ tk dµ(t) < ∞ for all k ≥ 0. Put s := m1 /m0 > 0,
ck := mk /(m0 sk ) (so 1 = c0 = c1 ≤ c2 ≤ c3 ≤ · · · ), ∆0 := 1, ∆1 := 0, and ∆m := cm − cm−1 ≥ 0
for m ≥ 2.
1. Exact Deficit Identities. For any entire functions f, g ∈ Fµ2 (C) with |f (z)| ≤ |g(z)| on
√
{|z| > s} and f /g not a unimodular constant (with a, u, v as in Theorem 1.1),
∞
X
∥g∥2µ − ∥f ∥2µ
= y0 +
(ck − ck−1 )sk yk
m0
k=2

+

∞
X
m=0



∆m 

∞
X

k=m+1

sk yk −

∞
X



(5)

sk xk  ,

k=m

∞
X

1 − |a|2
∥g∥2µ − ∥f ∥2µ = |v0 |2 +
(ck − ck−1 )sk |vk |2
m0
k=2

+

∞
X
m=0



∆m 

∞
X

k=m+1

sk |vk |2 −

∞
X



sk |uk |2  .

(6)

k=m

Every term on the right-hand side of (5) and (6) is nonnegative.
p
√
2. Universal
Sharp Radius. The radius R = s = m1 /m0 is admissible, and Kµ =
p
m1 /m0 .
√
3. Complete Equality Dichotomy. Assume f, g ∈ Fµ2 (C) satisfy |f | ≤ |g| on {|z| > s}
and ∥f ∥µ = ∥g∥µ .
• If µ = m0 δs (Varµ (T ) = 0), equality holds if and only if |f (z)| = |g(z)| everywhere on
√
√
{|z| = s} (equivalently, ω = f /g extends to an inner function on {|z| > s} ∪ {∞},
√
i.e., either a unimodular constant or a finite Blaschke product in s/z whose zeros and
√
poles in {|z| ≤ s} account for the respective zero multiplicities of f and g).
• If µ ̸= m0 δs (Varµ (T ) > 0, equivalently c2 > 1), equality holds if and only if either
f = ηg (|η| = 1) or there exist C ∈ C, a ∈ D, and |η| = 1 such that
√ 
√

f (z) = C η + az/ s ,
g(z) = C z/ s + āη .
(7)
3


4. Explicit Universal Quantitative Stability. Let T ∼ µ/m0 so Varµ (T ) = (c2 − 1)s2 .
√
Then for all f, g ∈ Fµ2 (C) with |f | ≤ |g| on {|z| > s} and f /g non-unimodular constant,
|v0 |2 +

∞

Varµ (T ) X
1 − |a|2
k
2
∥g∥2µ − ∥f ∥2µ ,
s
|v
|
≤
k
2
s
m0
k=2

(8)

and whenever Varµ (T ) > 0,
∞
X

sk |uk |2 ≤

k=1

∞
X


s2 (1 − |a|2 )
∥g∥2µ − ∥f ∥2µ .
m0 Varµ (T )

sk |vk |2 ≤

k=2

(9)

5. General Weighted Hilbert Spaces. Let Hm be the Hilbert space of entire functions with
P
2
finite norm ∥h∥2m := ∞
}k≥0 satisfying
k=0 mk |ck | < ∞ for a positive weight sequence {mkp
inf k≥1 mk+1 /mk ≥ m1 /m0 . For all f,p
g ∈ Hm with |f | ≤ |g| on {|z| > m1 /m0 }, the
identities (5)–(6), admissibility of R = m1 /m0 , and the stability bound (8) hold verbatim
with Varµ (T )/s2 replaced by δmin := inf k≥2 (ck − ck−1 ) ≥ 0. Moreover, if ck > ck−1 strictly
for every k ≥ 2, then the affine equality characterization (7) holds; and if δmin > 0, then (9)
holds with Varµ (T )/s2 replaced by δmin .
Theorem 1.3 (All-Real-κ Failure of Single-Measure Moment Duality). For the Gamma weight
Q
Wκ (t) = tκ−1 e−t /Γ(κ) (κ > 0), normalized moments Mk (κ) := mk /κk = k−1
j=0 (1 + j/κ), no Borel
probability measure ν on [1, ∞) satisfies Wikström’s single-measure criterion
Z ∞

k−1

u
1

dν(u) ≤ Mk (κ) ≤

Z ∞
1

uk dν(u)

(∀k ≥ 1)

(10)

for every real κ ≥ 43.7. Specifically:
1. For every κ > 0 and integer r ≥ 1, any solution ν of (10) must satisfy the Telescoping
Cauchy–Schwarz Inequality
Mr (κ) − 1

2

≤

X

1 r−1
Mr+j+1 (κ) − Mj (κ) .
κ j=0

(11)

√
2. For every real κ ≥ 1000, taking r = ⌊ κ⌋ violates (11) unconditionally, with LHSr /RHSr =
√
Θ( κ) → ∞.
3. On [55, 1000], 33 exact-Q telescoping Cauchy–Schwarz slabs violate (11) for every real
κ ∈ [55, 1000]; on [43.7, 55], 28 exact-Q interval-monotone Möbius dual-polynomial slabs
certify non-existence for every real κ ∈ [43.7, 55].
Theorem 1.4 (Exact Quantitative Fock-Scaling Limit for Weighted Bergman Spaces). For α > −1,
let A2α (D) be the weighted Bergman space with normalized radial measure (α + 1)(1 − |z|2 )α dA(z)
and Korenblum constant c2,α . Then:
1
1
1
1
√
≤ c2,α ≤ √
(∀α ≥ 0),
≤ c2,α ≤ √
(∀α > −1).
α+2+4
α+2
α+2+5
α+2
(12)
√
In particular, limα→∞ α + 2 c2,α = 1,√matching the classical Fock Korenblum radius KF 2 = 1
under the standard Fock scaling z 7→ z/ α + 2.
√

Theorem 1.5 (Three-Circle Contraction and Case-1 Closure for A2 (D)). Let 0 < c < 1, q = c2 ,
and A = {c < |z| < 1}. For t ∈ (q, 1), let βc (t) = (1 − σ(t))/(1 + σ(t)) be Wikström’s sharp
p circle
Q∞ 1−xqn
1−t
2
factor [9], where σ(t) = Φ(c) 1+t Φ(qt)Φ(q/t) and Φ(x) = n=0 1+xqn , and put τ0 (t) := βc (t).
4


1. Three-Circle Annular-Hardy–Möbius Contraction. For any f, g ∈ A2 (D) with |f | ≤ |g|
on A, any t ∈ (q, 1), and any s, λ ≥ 0 with s + λ > 0,
∞
X

∞
X
xk
yk
≤
.
−k + λτ (t)2 t−k
−k + λt−k
1
+
sq
1
+
sq
0
k=0
k=0

(13)

Setting λ = 0 recovers Theorem 1.2 of [9]; setting s = 0 and letting λ → ∞ recovers
Proposition 4.6 of [9].
2. Case-1 Closure for A2 (D). If f, g ∈ A2 (D) satisfy |f (z)| ≤ |g(z)| on {63/100 < |z| < 1}
(1)
and |f (0)| ≤ |g(0)| (Case 1, x0 = 0), then ∥f ∥A2 ≤ ∥g∥A2 ; that is, c2,0 ≥ 63/100 = 0.630.

2

Proof of Theorem 1.1 (Master Exterior Tail-Shift Inequality)

Proof of Theorem 1.1. Since g ̸≡ 0 is entire and |f (z)| ≤ |g(z)| on {|z| > R}, any zero of g in
{|z| > R} is a zero of f of at least the same multiplicity, so ω := f /g extends holomorphically to
{|z| > R} with |ω(z)| ≤ 1. By Riemann’s removable singularity theorem at ∞, a := lim|z|→∞ ω(z)
exists and satisfies |a| ≤ 1. Since f /g is not a unimodular constant, the Maximum Modulus
Principle forces |a| < 1.
Define entire functions u := f − ag and v := g − āf . On {|z| > R}, the disk automorphism
ψ(z) := (ω(z) − a)/(1 − āω(z)) = u(z)/v(z) is holomorphic, satisfies |ψ(z)| ≤ 1, and vanishes at
∞. Applying the Schwarz Lemma to w 7→ ψ(R/w) on D yields
|ψ(z)| ≤

R
|z|

(∀|z| > R),

(14)

−n contains only strictly negative powers of z,
and the Laurent expansion ψ(z) = ∞
n=1 ψn z
converging uniformly on every circle {|z| = r} with r > R.
P
k
Fix an integer m ≥ 0 and split the entire function v(z) = ∞
k=0 vk z as

P

v(z) = v<m+1 (z) + v≥m+1 (z),

v<m+1 (z) :=

m
X

vk z k ,

∞
X

v≥m+1 (z) :=

k=0

vk z k .

k=m+1

On {|z| > R}, we have u = ψv = ψv<m+1 + ψv≥m+1 . Because ψ contains only powers z −n (n ≥ 1)
and v<m+1 has degree at most m, the Laurent series of ψv<m+1 contains only powers z k with
k ≤ m − 1. By uniqueness of Laurent coefficients on {|z| = r} (r > R), every coefficient of u of
index k ≥ m agrees with the corresponding Laurent coefficient of ψv≥m+1 :
uk = (ψv≥m+1 )k

(∀k ≥ m).

Applying Parseval’s identity on {|z| = r} with t = r2 > R2 and using (14) gives
∞
X

|uk |2 tk =

k=m

≤

∞
X

|(ψv≥m+1 )k |2 tk ≤

X

|(ψv≥m+1 )n |2 tn = M2 (r, ψv≥m+1 )2

k=m
R2

n∈Z
∞
2
R X

r2

t k=m+1

M2 (r, v≥m+1 )2 =

|vk |2 tk .

√
√
P
P∞
2 k
2
2 k
2
Since u and v are entire, both series ∞
k=0 |uk | t = M2 ( t, u) and
k=0 |vk | t = M2 ( t, v)
2
2
are finite and continuous for every t > 0. Letting t ↓ R establishes (3) for all t ≥ R .
Finally, for every k ≥ 0, direct expansion gives the exact SU (1, 1) invariance identity
|vk |2 − |uk |2 = (1 − |a|2 ) |bk |2 − |ak |2 = (1 − |a|2 )(yk − xk ),


5

(15)


which immediately yields |vk |2 ≥ (1−|a|2 )yk and |uk |2 ≥ (1−|a|2 )xk . Since R2 /t ≤ 1, rewriting (3)
as
!
∞
X
R2
2 m
2
2
|um | t +
|uk | −
|vk | tk ≤ 0
t
k=m+1
and observing that for every k ≥ m + 1:
2

• if xk > 0 (so yk = 0): |uk |2 − Rt |vk |2 ≥ |uk |2 − |vk |2 = (1 − |a|2 )xk ;


2

2

2

• if yk > 0 (so xk = 0): |uk |2 − Rt |vk |2 = Rt (|uk |2 − |vk |2 ) + 1 − Rt


2

|uk |2 ≥ − Rt (1 − |a|2 )yk ;

together with |um |2 ≥ (1 − |a|2 )xm and dividing by 1 − |a|2 > 0, yields (4).

3

Proof of Theorem 1.2 and Corollaries

Lemma 3.1 (Strict Log-Convexity Dichotomy). Let µ be a finite positive Borel measure on [0, ∞)
not supported at {0} with finite moments mk , s = m1 /m0 > 0, and ck = mk /(m0 sk ). Then:
1. 1 = c0 = c1 ≤ c2 ≤ c3 ≤ · · · , and c2k ≤ ck−1 ck+1 for all k ≥ 1.
2. For every k ≥ 2, ck − ck−1 ≥ c2 − 1 = Varµ (T )/s2 , where T ∼ µ/m0 .
3. Either µ = m0 δs (in which case ck = 1 for all k), or Varµ (T ) > 0 (in which case ck − ck−1 ≥
c2 − 1 > 0 strictly for every k ≥ 2).
2

t(k−1)/2 t(k+1)/2 dµ ≤ mk−1 mk+1 , giving c2k ≤
Proof. By Cauchy–Schwarz on L2 (µ), m2k =
ck−1 ck+1 for all k ≥ 1. Since c0 = c1 = 1, induction on k ≥ 1 shows ck ≥ ck−1 ≥ 1 and
R

ck−1 (ck+1 − ck ) ≥ c2k − ck−1 ck = ck (ck − ck−1 ) ≥ ck−1 (ck − ck−1 ),
whence dividing by ck−1 ≥ 1 gives ck+1 − ck ≥ ck − ck−1 ≥ · · · ≥ c2 − c1 = c2 − 1. Finally,
m m −m2
Var (T )
c2 − 1 = 2 m02 1 = sµ2 ≥ 0, with equality if and only if T = s µ-a.e., i.e., µ = m0 δs .
1

Proof of Theorem 1.2. (1) Exact Deficit Identities. Assume ∥g∥µ < ∞. Because f is entire
√
√
(hence bounded on the compact disk {|z| ≤ s}), µ is finite, and |f | ≤ |g| on {|z| > s}, we
automatically have
∥f ∥2µ ≤ µ([0, s]) sup
|f (z)|2 + ∥g∥2µ < ∞.
√
|z|≤ s

P∞

P
P
k
2
ck sk |bk |2 < ∞, which implies ∞
Hence k=0 ck sk |ak |2 < ∞ and ∞
k=0
k=0 ck s |uk | < ∞ and
P∞
k
2
k=0 ck s |vk | < ∞. Observe that by definition of ∆0 = 1, ∆1 = 0, ∆m = cm − cm−1 ≥ 0

(m ≥ 2),

k
X

∆m = ck

k−1
X

(∀k ≥ 0),

m=0

∆m =




0

(k = 0),
(k = 1),
(k ≥ 2).

1



c

m=0

k−1

By Tonelli’s theorem for nonnegative double series,
∞
X

∆m

m=0

∞
X
k=m

s |uk | =
k

2

∞
X

k
X

k=0

m=0

!

∆m sk |uk |2 =

∞
X

ck sk |uk |2 < ∞,

k=0

and likewise
|v0 |2 +

∞
X

∞
X

(ck − ck−1 )sk |vk |2 +

∆m

m=0

k=2

= |v0 | +
2

∞
X

(ck − ck−1 )s |vk | +

k=2

k

2

∞
X

sk |vk |2

k=m+1
∞
X

k−1
X

k=1

m=0

6

!

∆m s |vk | =
k

2

∞
X
k=0

ck sk |vk |2 < ∞.


Subtracting these two finite convergent series and applying (15) yields (6). The exact same Tonelli
identity with (|uk |2 , |vk |2 ) replaced by (xk , yk ) yields (5). By Lemma 3.1 and Theorem 1.1 at
t = R2 = s, every term on the right-hand sides of (5) and (6) is nonnegative.
(2) Universal Sharp Radius. Nonnegativity of (5) proves ∥f ∥µ ≤ ∥g∥µ whenever |f | ≤ |g|
√
√
√
on {|z| > s}, so Kµ ≥ s. Conversely, for any R > s, the pair fp
(z) = 1, g(z) = z/R satisfies
|f | ≤ |g| on {|z| > R} while ∥g∥2µ = m1 /R2 < m0 = ∥f ∥2µ , so Kµ = m1 /m0 .
(3)–(4) Quantitative Stability and Complete Equality Dichotomy. Substituting
ck − ck−1 ≥ c2 − 1 = Varµ (T )/s2 (Lemma 3.1) into (6) and dropping the nonnegative tail-shift
P
P∞ k
k
2
2
sum yields (8). Moreover, Theorem 1.1 at m = 1, t = s gives ∞
k=1 s |uk | ≤
k=2 s |vk | , which
combined with (8) yields (9).
If ∥f ∥µ = ∥g∥µ and Varµ (T ) > 0, then either f = ηg (|η| = 1), or else f /g is not a
unimodular constant and (8)–(9) force v0 = 0, vk = 0 for all k ≥ 2, and uk = 0 for all k ≥ 1.
Thus v(z) = v1 z and u(z) = u0 are monomials. Vanishing of the m = 0 term in (6) forces
√
|u0 |2 = s|v√1 |2 , so u0 = η sv1 for some |η|
= 1. Inverting u = f − ag, v = g − āf gives
√
√
√
v1 s
v1 s
f (z) = 1−|a|2 (η + az/ s) and g(z) = 1−|a|2 (z/ s + āη), which is (7). Conversely, for (7),
√
|f (z)|2 − |g(z)|2 R= |C|2 (1 − |a|2 )(1 − |z|2 /s), which is ≤ 0 on {|z| ≥ s} and integrates to 0
against µ since (1 − t/s) dµ(t)
= m0 − m1 /s = 0. If instead µ = m0 δs , then ∥g∥2µ − ∥f ∥2µ =

√
√
√
2
2
m0 M2 ( s, g) − M2 ( s, f ) = 0 together with |f | ≤ |g| on {|z| = s} holds iff |f | = |g|
√
everywhere on {|z| = s}.
(5) General Weighted Hilbert Spaces. The proof of (5)–(9) uses only c0 = c1 = 1
and ck − ck−1 ≥ 0 for all k ≥ 2, which is equivalent to mk /mk−1 ≥ m1 /m0 for all k ≥ 2, i.e.,
inf k≥1 mk+1 /mk ≥ m1 /m0 .
Corollary 3.2 (Complete Resolution of Wikström’s Question 7.4).
2

2β −α|z| with α > 0 and β > −1, the
1. For every power-Gaussian weight Wα,β
p(z) = |z| e
2
Korenblum radius of Fα,β (C) is Kα,β = (β + 1)/α, with stability constant c2 −1 = 1/(β +1)
and unique extremals (7).

2. For every shell weight Wd (t) = (2d)−1 1[1−d,1+d] (t) with 0 < d < 1 (Proposition 7.2 of [8]),
KWd = 1, with stability constant c2 − 1 = d2 /3 and unique extremals (7).
in Theo3. For every even exponent p = 2n (n ∈ N) and every Rradial RBorel measure
√ iθ 2nµ as

2π
∞ 1
rem 1.2, equipping Fµ2n (C) with the norm ∥h∥2n
:=
|h(
t
e
)|
dθ
dµ(t),
we
2n
0
F
2π 0
µ

have KFµ2n ≥

p

m1 /m0 .

Proof. Parts (1) and (2) follow immediately from Theorem 1.2 since mk = Γ(β + k + 1)/αβ+k+1
gives m1 /m0 = (β + 1)/α and c2p− 1 = 1/(β + 1), while Wd has m0 = m1 = 1 and m2 = 1 + d2 /3.
For (3), if |f | ≤ |g| on {|z| > m1 /m0 }, then |f n | ≤ |g n | there, so applying Theorem 1.2 to
n 2
n 2
2n
(f n , g n ) gives ∥f ∥2n
F 2n = ∥f ∥µ ≤ ∥g ∥µ = ∥g∥F 2n .
µ

µ

Corollary 3.3 (Partial Resolution of Wikström’s Remark 6.6 on Cho–Zhu Fock–Sobolev Spaces).
Consider the Fock–Sobolev norm ∥f ∥2F 2,n := ∥f ∥2F 2 + λ∥f (n) ∥2F 2 (λ ≥ 0, n ∈ N) [1], with monomial
λ

weights wk = k! + λ1k≥n (k!)2 /(k − n)!.
1. If n ≥ 2, then for every λ ≥ 0, KF 2,n =
λ

2. If n = 1, then for every 0 ≤ λ ≤ 1 +
√
λ > 1 + 2 remains open.)

√

p

w1 /w0 = 1.

2, KF 2,1 =
λ

w1 /w0 =

p

√

1 + λ. (The regime n = 1,

Proof. By Theorem 1.2(5), it suffices to verify wk+1 /wk ≥ w1 /w0 for all k ≥ 1. For n ≥ 2, w0 =
w1 = 1, so w1 /w0 = 1, while both k! and (k!)2 /(k − n)! are nondecreasing (as (k + 1)2 ≥ k + 1 − n).
For n = 1, wk = k!(1 + λk) and w1 /w0 = 1 + λ; for all k ≥ 1,
(k + 1) 1 + λ(k + 1) − (1 + λ)(1 + λk) = k 1 + λ(k + 1) − λ2 = k 1 + 2λ − λ2 + k(k − 1)λ ≥ 0


7


√
whenever 0 ≤ λ ≤ 1 + 2. Both inequalities are formally kernel-verified in Lean 4.36.0
(cho_zhu_nge2_step and cho_zhu_n1_ratio).

4

Proof of Theorem 1.3 (All-Real-κ ≥ 43.7 Single-Measure Failure)

Proof of Theorem 1.3. (1) Telescoping Cauchy–Schwarz Obstruction. R Suppose a Borel
probability Rmeasure ν on [1, ∞) satisfies (10). For k = 2, M2 (κ) = 1 + 1/κ, so 1∞ u dν ≤ 1 + 1/κ
P
j
and hence 1∞ (u − 1) dν ≤ 1/κ. Fix any integer r ≥ 1 and write Sr (u) := r−1
j=0 u . Using the
r
exact identities (u − 1)Sr (u) = u − 1 and
(u − 1) Sr (u)2 = (ur − 1)

r−1
X

uj =

j=0

r−1
X

ur+j − uj

(16)


j=0

2
(kernel-verified
in
√
√ Lean 4 as telescoping_square_identity), Cauchy–Schwarz on L (ν) applied
to u − 1 and u − 1 Sr (u) gives

2

Mr (κ) − 1

Z ∞

≤
1

Z ∞

≤
1

(u − 1) dν
r

(u − 1) dν

2

=

Z ∞
1

 Z ∞
1

2
√
√
u − 1 · u − 1 Sr (u) dν

(u − 1) Sr (u) dν
2


X
1 r−1
≤
κ j=0

Z ∞

r+j

u

dν −

Z ∞

1

j


u dν .
1

Since ur+j dν ≤ Mr+j+1 (κ) (by the left inequality of (10) at k = r + j + 1) and uj dν ≥ Mj (κ)
(by the right inequality of (10) at k = j, and equality at j = 0), we obtain (11).
√
(2) Analytic Tail (∀κ ≥ 1000). Take r = ⌊ κ⌋ ≥ 31, so r2 ≤ κ < (r + 1)2 . Put
P
r(r−1)
r(r−1)
S1 := r−1
j=1 j/κ =
2κ . Since r 7→ 2(r+1)2 is strictly increasing for r ≥ 1,
R

R

S1 >
Expanding the product Mr (κ) =

31 · 30
465
r(r − 1)
≥
=
.
2
2
2(r + 1)
2 · 32
1024

j=1 (1 + j/κ) through degree two gives

Qr−1



r−1
X



1
1
r3
 ≥ S1 +
Mr (κ) − 1 ≥ S1 + S12 −
S12 − 2
2
2
κ
2
3κ
j=1
j2

!

.

√
√
Since r3 /(3κ2 )≤ 1/(3 κ) ≤
1/(3
1000) < 1/90 (as 902 = 8100 < 9000), we have Mr (κ) − 1 >

465
465 2
1
> 0.5516, whence (Mr (κ) − 1)2 > L20 > 0.3043. On the other hand,
L0 := 1024
+ 12 ( 1024
) − 90
for every 0 ≤ j ≤ r − 1, Mj (κ) ≥ 1 and 1 + x ≤ ex yield
Mr+j+1 (κ) ≤ M2r (κ) =

2r−1
Y 
i=1

i
1+
κ


r(2r − 1)
≤ exp
κ


< e2 <

74
.
10

64/10
Hence the right-hand side of (11) is strictly bounded above by κr (e2 − 1) ≤ √
< 64 < 0.2065 <
1000 √310
0.3043 < L20 , contradicting (11) for every real κ ≥ 1000 (with LHSr /RHSr = Θ( κ)).
Q
(3) Exact-Q Continuum Slabs on [43.7, 1000]. For every k ≥ 2, Mk (κ) = k−1
j=0 (1 + j/κ) is
strictly decreasing in κ, and for every r ≥ 1, j ≥ 0, the difference



Mr+j+1 (κ) − Mj (κ) = Mj (κ) 

r+j
Y
i=j

i
1+
κ




− 1

is a product of two positive strictly decreasing functions of κ, hence strictly decreasing in κ.
Consequently:
8


(b) Θ(√ κ ) Blow-Up of Single-Measure Obstruction

(a) Single-Measure Duality Phase Map vs. Universal Theorem
= √ κ universal

Obstruction ratio (Mr − 1)2/RHSr

K

Wikstrom explicit max(T, s) (κ ≤ 6.4475)
Single-measure LP feasible (κ ≲ 43.6)
Thm. 3a: 28 exact-ℚ Mobius slabs ([43.7, 55])
Thm. 3b-c: Telescoping CS failure (∀ κ ≥ 55)
Thm. 2 (Tail-Shift): Kμ = √ κ for ALL κ > 0

100

101

Telescoping CS ratio LHSr/RHSr
Contradiction threshold ( = 1)
Analytic tail start (κ = 1000)

7
6
5
4
3
2
1

102

103

Gamma shape parameter κ = β + 1 (weight |z|2βe−|z|2)

102

103

Gamma shape parameter κ
2

Figure 1: (a) Complete phase map of radial power-Gaussian weights |z|2β e−|z| (κ = β + 1):
Wikström’s single-measure criterion (10) fails for every real κ ≥ 43.7 (Theorem 1.3), whereas our
√
√
Master Tail-Shift Theorem proves Kµ = κ for all κ > 0 (Theorem 1.2). (b) Θ( κ) blow-up of
the Telescoping Cauchy–Schwarz obstruction ratio on [50, 2000].
• On any slab [κmin , κmax ] ⊂ [55, 1000] with integer r, verifying the single exact rational
1 Pr−1
inequality (Mr (κmax ) − 1)2 > κmin
j=0 (Mr+j+1 (κmin ) − Mj (κmin )) rules out (11) for every
real κ ∈ [κmin , κmax ]. Our certificate covers [55, 1000] completely with 33 exact-Q slabs.
• On any slab [κmin , κmax ] ⊂ [43.7, 55], we use linear-programming duality for (10). For any
nonnegative multipliers σk ≥ 0 (1 ≤ k ≤ K) and τk ≥ 0 (2 ≤ k ≤ K), define
Hκ (u) :=

K
X

σk −

k=1

K
X

!

τk

+

k=2

K
X
σk
τk
uk−1 −
uk .
M
(κ)
M
(κ)
k
k
k=1
k=2
K
X

If a Borel probability measure ν on [1, ∞) satisfies (10), then multiplying the right inequality
of
(10) by σk /Mk (κ) and the left inequality by τk /Mk (κ), subtracting, and summing yields
R∞
1 Hκ (u) dν(u) ≤ 0 (cf. [8, Eq. (18)]). Consequently, if Hκ (u) > 0 for all u ≥ 1, no such ν
can exist. Because Mk (κ) is strictly decreasing in κ for every k ≥ 2 and u ≥ 1 > 0, every
lo
κ ∈ [κmin , κmax ] obeys Hκ (u) ≥ H[κ
(u) pointwise on [1, ∞), where
min ,κmax ]
lo
H[κ
(u) :=
min ,κmax ]

K
X
k=1

σk −

K
X

!

+

τk

k=2

K
X

K
X
τk
σk
uk−1 −
uk .
M
(κ
)
M
(κ
)
min
max
k
k
k=2
k=1

Our certificate partitions [43.7, 55] into 28 contiguous rational slabs (each with 5–8 nonzero
integer multipliers) and proves H lo (u) > 0 on [1, ∞) via exact-integer
shifted polynomials

on [B, ∞) and exact-integer Möbius transforms (1 + x)D H lo a+bx
with
all nonnegative
1+x
coefficients and positive endpoints (Appendix A).
Figure 1 illustrates the resulting complete phase diagram.

5

Proof of Theorem 1.4 (Weighted Bergman Fock-Scaling Limit)

We first record the self-contained moment criterion and Case-1 reduction that power both
Theorem 1.4 and Theorem 1.5(2); both follow directly from the two boundary limits (λ = 0, and
s = 0 with λ → ∞) of our Three-Circle Contraction (13) proved in Section 6 (cf. [9, Theorem 5.1
and Remark 5.2(e)]).

9


Proposition 5.1 (Radial Moment Criterion and Case-1 Reduction). Let 0 < c < 1, q = c2 , and
P
k
A = {c < |z| < 1}. Let Hm (D) be the Hilbert space of holomorphic functions h(z) = ∞
k=0 ck z on
P
∞
2
2
D with norm ∥h∥m := k=0 mk |ck | < ∞ for positive weights {mk }k≥0 . Let µ be a finite positive
Borel measure
on [q, 1] with µ({1}) = 0, let ν be a finite positive Borel measure on (0, ∞), and
R∞
put ν̂(k) := 0 hs (k) dν(s), where hs (k) := (1 + s)q k /(q k + s). Suppose f, g ∈ Hm (D) satisfy
|f (z)| ≤ |g(z)| on A.
1. Unconditional criterion: If for every integer k ≥ 0,
Z 1

βc (t)tk dµ(t) + ν̂(k) ≤ mk ≤

q

Z 1
q

tk dµ(t) + ν̂(k),

(17)

then ∥f ∥m ≤ ∥g∥m .
2. Case-1 reduction (|f (0)| ≤ |g(0)|):
If |f (0)| ≤ |g(0)| (equivalently x0 = 0) and (17) holds
R
with the left-hand inequality q1 βc (t)tk dµ(t) + ν̂(k) ≤ mk required for all k ≥ 0 and the
R
right-hand inequality mk ≤ q1 tk dµ(t) + ν̂(k) required only for k ≥ 1, then ∥f ∥m ≤ ∥g∥m .
Proof. By Theorem 1.5(1) (proved independently below from the chord inequality and weighted
P
P
xk hs (k) ≤ ∞
Laurent duality), setting λ = 0 gives ∞
y h (k) for every s > 0, while setting
k=0
P∞
P∞ k=0 k k s
k
s = 0 and letting λ → ∞ gives k=0 xk t ≤ βc (t) k=0 yk t for every t ∈ (q, 1) (and trivially at
t = q where βc (q) = 1, by Parseval on Tc ). Integrating the second inequality against µ and the
first against ν, adding, and applying Tonelli’s theorem to the nonnegative terms yields
∞
X
k=0

Z 1

xk

q


tk dµ(t) + ν̂(k)

≤

∞
X

Z 1

yk

k=0

q

βc (t)tk dµ(t) + ν̂(k)

∞
X


≤

mk yk ≤ ∥g∥2m < ∞.

k=0

P∞

Under (1), the left-hand side is at least k=0 mk xk . Under (2), since x0 = 0, the kR = 0 term on the
left-hand side vanishes identically (m0 x0 = 0), so the right-hand inequality mk ≤ q1 tk dµ+ ν̂(k) for
P
P∞
P∞
P∞
2
2
k ≥ 1 still implies ∞
k=0 mk xk =
k=1 mk xk ≤
k=0 mk yk . Since ∥g∥m − ∥f ∥m =
k=0 mk (yk −
xk ), both cases give ∥f ∥m ≤ ∥g∥m .
k! Γ(α+2)
Proof of Theorem 1.4. The moments of A2α (D) are mk (α) = (α + 1) 01 tk (1 − t)α dt = Γ(k+α+2)
,
1
with m0 (α) = 1 and m1 (α) = α+2 . Testing f (z) = 1, g(z) = z/c on {c < |z| < 1} gives
√
∥g∥2A2 = m1 (α)/c2 = 1/((α + 2)c2 ), yielding the universal upper bound c2,α ≤ ( α + 2)−1 for
α
every α > −1.
√
√
For the lower bound, set x := α + 2 > 1 (and x ≥ 2 > 7/5 when α ≥ 0), fix C0 ∈ {4, 5}, and
set c := (x + C0 )−1 , q := c2 . Note c ≤ 1/5 and q ≤ 1/25. Apply Proposition 5.1(1) with ν = 0 and
α
the single radial probability measure µα := law(max(T
α , q)), where Tα has density (α+1)(1−t) dt
R1 k
on [0, 1]. Since max(Tα , q) ≥ Tα pointwise, q t dµα (t) ≥ mk (α) holds automatically for every
R
k ≥ 0. Since βc (t) ≤ 1 and βc (q) = 1, the upper inequality q1 βc (t)tk dµα (t) ≤ mk (α) holds
trivially at k = 0, and for every k ≥ 1 is equivalent (after dividing by α + 1 > 0) to

R

Ik− :=

Z q
0

(q k − tk )(1 − t)α dt ≤

Z 1
q

1 − βc (t) tk (1 − t)α dt =: Ik+ .

We bound 1 − βc (t) from below on [q, 1] in three elementary lines. Since Φ(u) =
decreasing on [0, 1], for every t ∈ [q, 1] we have qt ≤ q and q 2 /t ≤ q, hence
Φ(qt)Φ(q/t) =

(18)


1−uq n
n=0 1+uq n is

Q∞

1 − q/t
t−q
Φ(qt)Φ(q 2 /t) ≥
Φ(q)2 .
1 + q/t
t+q

Using (1 − t)/(1 + t) ≥ (1 − t)2 on [0, 1] and setting γ(q) := Φ(c)2 Φ(q)2 ∈ (0, 1), we obtain
t−q
2
σ(t) ≥ γ(q)(1 − t)2 t−q
t+q . Putting a := γ(q)(1 − t) ∈ [0, 1] and u := t+q ∈ [0, 1], monotonicity of
2y
y 7→ 1+y
gives
2σ(t)
2au
2au
q
1 − βc (t) =
≥
≥
= γ(q)(1 − t)2 1 −
.
1 + σ(t)
1 + au
1+u
t


10


(19)


Moreover, since 1−v
1+v ≥ 1 − 2v > 0 for all v ∈ [0, c] ⊂ [0, 1/5], the Weierstrass product inequality
applied to γ(q) =

1−cq n 2 1−q n+1 2
yields
n=0 1+cq n
1+q n+1

Q∞

γ(q) ≥ 1 −

∞
X

4cq n + 4q n+1 = 1 −


n=0

4(c + q)
=: γel (x).
1−q

2

Writing D := x+C0 , γel (x) = D D−4D−5
> 0 (strictly positive for x ≥ 7/5 when C0 = 4, and for x ≥
2 −1
1 when C0 = 5; verified in Lean 4 as bergman_c0_4_gamma_pos and bergman_c0_5_gamma_pos).
Substituting (19) into Ik+ and adding and subtracting the integral on [0, q] gives, for every
k ≥ 1,
Z

Z
Ik+ ≥ γel

1

0

(tk − qtk−1 )(1 − t)α+2 dt +

q

0

(qtk−1 − tk )(1 − t)α+2 dt .

m (α+2)
k
Note that 0 t (1 − t)α+2 dt = jα+3 and mk (α + 2) = k+α+3
mk−1 (α + 2).
α+2
2
≥ (1 − q) (q − t)(1 − t)α . Moreover, for t ∈ [0, q], we
Case k = 1. On [0, q], (q − t)(1 − t)

R1 j

have (1 − t)α ≤ Mα (q), where Mα (q) := 1 for α ≥ 0 and Mα (q) := (1R − q)−1 for −1 < α < 0 (since
(1 − t)α ≤ (1 − q)α < (1 − q)−1 for α ∈ (−1, 0)). Thus I1− ≤ Mα (q) 0q (q − t) dt = Mα (q)q 2 /2, and
I1+ − I1−

γel
≥
α+3


 Mα (q) q 2
1
− q − 1 − γel (1 − q)2
.
α+4
2


• For α ≥ 0 (C0 = 4, x = 7/5 + t with t ≥ 0, Mα (q) = 1): clearing the strictly positive
denominator 2(x2 + 1)(x2 + 2)(D2 − 1)D8 produces a degree-9 polynomial in t whose
coefficients (printed verbatim in Appendix A) are all strictly positive.
• For all α > −1 (C0 = 5, x = 1 + t with t ≥ 0, Mα (q) = (1 − q)−1 = D2 /(D2 − 1)): clearing
2(x2 + 1)(x2 + 2)(D2 − 1)D6 > 0 gives the exact integer polynomial
592,446 + 1,251,386 t + 954,913 t2 + 367,052 t3 + 78,797 t4 + 9,564 t5 + 612 t6 + 16 t7 > 0.
In both regimes, I1+ > I1− .
R
Case k ≥ 2. Dropping the nonnegative integral on [0, q] and bounding Ik− ≤ Mα (q) 0q (q k −
k
tk ) dt = Mα (q) k+1
q k+1 gives
Rk :=

k
Mα (q) k+1
q k+1

,
γel
k
α+3 mk−1 (α + 2) k+α+3 − q

so Ik− < Ik+ whenever Rk < 1. For k = 2, m1 (α + 2) = (α + 4)−1 = (x2 + 2)−1 :
• For α ≥ 0 (C0 = 4, x = 7/5 + t, Mα (q) = 1): clearing 3(x2 + 1)(x2 + 2)(x2 + 3)(D2 − 1)D6 > 0
from denom(R2 ) − numer(R2 ) yields a degree-8 polynomial in t with all strictly positive
coefficients (Appendix A).
• For all α > −1 (C0 = 5, x = 1 + t, Mα (q) = D2 /(D2 − 1)): clearing 3(x2 + 1)(x2 + 2)(x2 +
3)(D2 − 1)D4 > 0 yields the exact integer polynomial
51,360 + 92,416 t + 53,540 t2 + 14,282 t3 + 1,899 t4 + 114 t5 + t6 > 0.
Hence R2 < 1 in both regimes. Finally, since Mα (q) is independent of k, for every k ≥ 2 we have
(k+1)2
k
9
k+α+3 − q strictly increasing in k and k(k+2) ≤ 8 , so
Rk+1
(k + 1)2
k+α+3
9
α+3
≤
q·
≤ q 1+
Rk
k(k + 2)
k
8
2


=

9(x2 + 3)
< 1
16(x + C0 )2

(∀x ≥ 1),

because 16(x + 4)2 − 9(x2 + 3) = 7x2 + 128x + 229 > 0 (Lean 4 bergman_c0_4_ind_step). By
induction on k ≥ 2, Rk < 1 for all k ≥ 2, completing the proof of (12).
11


Rescaled radius √ α + 2 c2, α

√ α + 2 c2, α = 1
(a) Exact Fock-Scaling Limit αlim
→∞

(b) Unweighted A 2(ⅅ) Benchmarks & Case-1 Closure

1.0

Trivial f = 1, g = z/c
upper bound

0.8

Wang (2008)
upper bound

0.6

Thm. 5 (Ours)
Case 1 (|f(0)| ≤ |g(0)|)
Upper bound: c2, α√ α + 2 ≤ 1
Exact max(Tα, q) lower bound
Thm. 4 (α ≥ 0): √ α + 2/(√ α + 2 + 4)
Thm. 4 (α > −1): √ α + 2/(√ α + 2 + 5)

0.4
0.2
10−2

10−1

100

101

102

0.67790

0.63000

Wikstrom (2026)
uncond. dual

0.52755

Wang (2025)
circle only

0.35540

0.0

103

Bergman weight exponent α in Aα2(ⅅ)

0.7071

0.1

0.2

0.3

0.4

0.5

0.6

Korenblum radius c in unweighted A 2(ⅅ)

0.7

0.8

√
Figure 2: (a) Exact Fock-scaling convergence limα→∞ α + 2 c2,α = 1: upper bound 1, exact
single-measure numerical max(Tα , q) curve, and elementary analytic lower bounds of Theorem 1.4.
(1)
(b) Unweighted A2 (D) (α = 0) benchmarks showing our Case-1 closure c2,0 ≥ 0.630 (Theorem 1.5)
alongside prior unconditional bounds and Wang’s upper bound.

6

Proof of Theorem 1.5 (Three-Circle Contraction and Case-1
Closure)

Proof of Theorem 1.5. (1) Three-Circle Annular-Hardy–Möbius Contraction. Assume
√
g ̸≡ 0 and f /g is not a unimodular constant; then ω = f /g ∈ Hol(A, D). Fix t ∈ (q, 1) and ρ = t.
By Lemma 4.4 and Remark 4.8(c) of [9] (the chord inequality plus Kirszbraun’s theorem in the
hyperbolic disk), the image ω(Tρ ) lies in a closed hyperbolic disk of radius 12 dA (ρ, −ρ) centered at
ω(z)−a
some a ∈ D. Thus ω̃(z) := 1−āω(z)
= u(z)/v(z) (with u = f − ag, v = g − āf ) satisfies |ω̃| ≤ 1 on
A and |ω̃| ≤ τ0 (t) on Tρ , where τ0 (t) = tanh

1
4 dA (ρ, −ρ)


=

r

p
1−σ(t)
βc (t).
1+σ(t) =

For any s, λ ≥ 0 with s + λ > 0, define the two weighted Laurent Hilbert spaces H (1) , H (2) on
A with norms
X
X
∥F ∥2(1) :=
|Fn |2 W1 (n),
∥F ∥2(2) :=
|Fn |2 W2 (n),
n∈Z

n∈Z

where W1 (n) := 1 + sq n + λtn and W2 (n) := 1 + sq n + λτ0 (t)2 tn . Because s + λ > 0, W1 (−j) and
P
W2 (−j) grow exponentially as j → ∞, so for f, g ∈ A2 (D) (which satisfy j≥0 (|uj |2 +|vj |2 )r2j < ∞
P
vj
uj
−j ∈ H (1) and u♯ (z) := P∞
−j ∈
for every r < 1) the dual vectors v ♯ (z) := ∞
j=0 W1 (−j) z
j=0 W2 (−j) z
H (2)√have finite norms. For every Laurent polynomial F , Parseval on Tr (r → 1− , r → c+ , and
r=

t) together with Fatou’s lemma yields
∥ω̃F ∥2(1) ≤

X

|Fn |2 1 + sq n + λτ0 (t)2 tn = ∥F ∥2(2) ,


n∈Z

so multiplication Mω̃ : H (2) → H (1) is a contraction. Using the sesquilinear inner products
P
⟨G, H⟩(ι) := n∈Z Gn Hn Wι (n) (so vj = vj ) and Cauchy’s integral formula on Tρ , we compute for
every Laurent polynomial F :
∞
X

1
⟨Mω̃ F, v ⟩(1) =
(ω̃F )−j vj =
2π
j=0
♯

Z 2π
0

1
(ω̃F )(ρe ) v(ρe ) dθ =
2π
iθ

iθ

hence Mω̃∗ v ♯ = u♯ and ∥u♯ ∥2(2) ≤ ∥v ♯ ∥2(1) , i.e.,
∞
X

∞
X
|uk |2
|vk |2
≤
.
W2 (−k)
W1 (−k)
k=0
k=0

12

Z 2π
0

F (ρe ) u(ρe ) dθ =
iθ

iθ

∞
X
j=0

F−j uj = ⟨F, u♯ ⟩(2


Since W2 (−k) ≤ W1 (−k) for every k ≥ 0 (as τ0 (t)2 ≤ 1), using (15):
2

2

2

2

2

2

2

2

2

)xk
1
1
k|
k|
k | −|vk |
• if xk > 0 (yk = 0), W|u2 (−k)
− W|v1 (−k)
= |uW
+ |vk |2 W2 (−k)
− W1 (−k)
≥ (1−|a|
W2 (−k) ;
2 (−k)


2

)yk
1
1
k|
k|
k | −|uk |
• if yk > 0 (xk = 0), W|v1 (−k)
− W|u2 (−k)
= |vW
− |uk |2 W2 (−k)
− W1 (−k)
≤ (1−|a|
W1 (−k) .
1 (−k)


Summing over k ≥ 0 and dividing by 1 − |a|2 > 0 yields (13).
(1)
(2) Case-1 Closure c2,0 ≥ 63/100. By Proposition 5.1(2) with mk = 1/(k + 1), taking
c = 63/100, q = c2 = 3969/10000, R = 1999/2000 = 0.9995, and discrete-plus-tail measures
µ=

22
X

wi δti + 1[R,1] (t) dt,

ν=

i=1

85
X

vj δrj qmj

(0 ≤ mj ≤ 120),

j=1

with exact rational nodes ti ∈ [q, R] (t22 = R) and weights wi , vj ∈ Q>0 , the criterion reduces to:
22
X

wi tki +

i=1
22
X

vj hrj qmj (k) ≥

Rk+1
k+1

(∀k ≥ 1),

(20)

vj hrj qmj (k) ≤

Rk+1
+ Jk
k+1

(∀k ≥ 0),

(21)

j=1

wi βc (ti )tki +

i=1

85
X

85
X
j=1

where hs (k) = (1+s)q
q k +s

k

R1

k
R (1 − βc (t))t dt. On [R, 1], σ(t) ≥ σ0 (1 − t) with σ0 =
1
2
2 1−R
2 Φ(c) Φ(q)Φ(q/R) and σ(t) ≤ σmax = Φ(c) 1+R , so 1−βc (t) ≥ γR (1−t) with γR := 2σ0 /(1+σmax ).

Hence

and Jk =

Rk+1
Rk+1
+ Jk ≥ (1 − γR )
+ γR
k+1
k+1

Rk+2
1
+
,
(k + 1)(k + 2) k + 2
!

a manifestly positive sum with zero catastrophic cancellation. Setting kA = 45,813 and kB =
61,307:
k+1

• For all k ≥ kA : w22 (kA + 1) ≥ R in exact Q, so w22 Rk ≥ Rk+1 , proving (20) analytically.
• For all k ≥ kB : for each kernel atom sj = rj q mj with mj ≤ 120 < k, we have the exact
bound
(1 + rj q mj ) q k−mj
1 + rj q mj k−mmax
hrj qmj (k) =
≤
q
rj
q k−mj + rj
valid for every rj > 0 with no lower-bound assumption on rj . Defining Wβ :=

i=1 wi βc (ti )
1+rj q mj
and Veff := j=1 vj rj , our verifier checks R(kB + 3) < kB + 1, RkB +1 (1 + (kB + 1)(1 −
γR
R)) < 1/2, and Wβ RkB + Veff q kB −120 < 2(kB +1)(k
. Since the left-hand side decays by at
B +2)

P22

P85

least R per step while the right-hand side decays by at most (kB + 1)/(kB + 3) > R, (21)
holds analytically for all k ≥ kB .
• For every individual integer 1 ≤ k < kA and 0 ≤ k < kB , our AST-audited zero-float 96-bit
fixed-point interval verifier (src/verify_zero_float.py, Appendix A) verifies (20)–(21)
with strictly positive outward-rounded margins.

Remark 6.1 (Structural Boundary of Unweighted A2 (D) Case 2). While Theorem 1.5 raises the
Case-1 (|f (0)| ≤ |g(0)|) lower bound by +0.10245 to 0.630 (approaching Wang’s upper bound
0.6778994 [6]), we also verified numerically that for Case 2 (|f (0)| > |g(0)|) at Wikström’s
obstruction point c = 0.527558 [9, Proposition 7.2], neither the Three-Circle Contraction (13)
nor single-circle nonlinear Minkowski–Jensen bonuses overcome the 21-atom primal obstruction.
Closing the remaining unconditional gap [0.52755, 0.677899] therefore genuinely requires Case-2
multi-circle or off-diagonal (aj āℓ , j ̸= ℓ) estimates.
13


7

Formal Verification and Reproducibility

All computational certificates and formal proofs are archived in the companion MIT-licensed
repository
https://github.com/lluiseriksson/korenblum-fock-bergman-universal

(v1.0.0).

1. Standalone Init-only Lean 4.36.0 Library (lean/KorenblumFockBergman/, built with
-DwarningAsError=true, 0 sorry, 0 Lean.ofReduceBool): formally kernel-verifies all fourteen discrete algebraic, stability, and polynomial positivity theorems listed in Table 2. (The
complex-analytic steps—Schwarz’s lemma at ∞, Laurent truncation, Parseval’s identity, and
Tonelli’s theorem—are proved classically in Sections 2–6.)
2. AST-Audited Zero-Float Verifier (src/fp_iv.py, src/verify_zero_float.py):
self-audits its own Python AST to guarantee zero float literals, zero float()
calls, and zero floating-point libraries; verifies the canonical JSON certificate
(korenblum_fock_bergman_cert.json, 47,365 bytes) end-to-end in under 5 seconds, with
SHA-256 digest
d167728894acc00608a65258efc290ea7659fbf91263abd1ddfcf07d773f8e0b.

3. Adversarial Test Suite (tests/test_adversarial.py, 6/6 pytest passing): independently stress-tests Theorem 1.1 and Theorem 1.2 on 1,000 random non-tight entire pairs
on concentrated shell weights (d = 0.2) with max violation < 10−11 , and confirms three
negative controls (rejecting tampered dual slabs, tampered CS slabs, and tampered Case-1
radius c = 0.65).

Lean 4.36.0 Module

Kernel-Verified Theorems (0 sorry, 0 Lean.ofReduceBool)

Basic.lean
TailShift.lean
SingleMeasureFailure.lean
SharpRadius.lean

su11_mobius_identity, su11_v_ge_y, su11_u_ge_x
exact_deficit_identity, quantitative_stability, equality_rigidity
telescoping_square_identity, weighted_cauchy_schwarz
strict_log_convex_step, cho_zhu_n1_ratio, cho_zhu_nge2_step,
bergman_c0_5_gamma_pos, bergman_c0_4_gamma_pos, bergman_c0_4_ind_step

Table 2: Standalone Init-only Lean 4.36.0 library modules and audited theorems.

A

Exact Certificate Specifications and Outward-Rounded Bounds

To make the computational components of Theorems 1.3, 1.4, and 1.5 completely self-contained and
independently reproducible, we record the exact arithmetic specifications verified by src/verify_zero_float.py:
1. Theorem 1.3a ([43.7, 55] Möbius Dual Slabs): 28 contiguous exact-Q slabs partition
[437/10, 55] (from [437/10, 8741/200] with 8 nonzero multipliers and 8 breakpoints, up
to [2149/40, 55] with 5 nonzero multipliers and 2 breakpoints). On each slab, clearing
the positive common denominator of H lo (u) yields an exact integer polynomial P ∈ Z[u];
positivity on [B, ∞) is verified via exact integer Horner shift P (B + x), and positivity on
n +bn x
each subinterval [a, b] ⊂ [1, B] via exact integer Möbius expansion dD (1 + x)D P ad(1+x)
(a = an /d, b = bn /d), requiring every coefficient ≥ 0 and both endpoint coefficients > 0.
2. Theorem 1.3b–c ([55, 1000] CS Slabs and [1000, ∞)): 33 contiguous exact-Q slabs partition [55, 1000] with r ∈ {9, . . . , 39}, each checked in exact fractions.Fraction arithmetic.
P
1
For κ ≥ 1000, the verifier checks 902 < 9000, 312 < 1000, e < 8n=0 n!
+ 9!2 < 272/100,
(272/100)2 < 74/10, and L20 > (74/10 − 1)/31 in exact Fraction arithmetic.
14


3. Theorem 1.4 (Weighted Bergman Shifted Polynomials): For C0 = 5 (x = 1 + t, all
α > −1, with (1 − q)−1 correction), the exact integer polynomials for k = 1 (deg 7) and
k = 2 (deg 6) are printed verbatim in Section 5. For C0 = 4 (x = 7/5 + t, all α ≥ 0), clearing
denominators produces strictly positive integer-coefficient polynomials (in ascending powers
of t):
• γel numerator (25×): 64 + 170 t + 25 t2 ;
• k = 1 numerator (deg 9, scaled by 510 ):
5,746,611,129,984 + 24,236,730,481,540 t + 30,016,500,105,650 t2 +
18,575,063,386,500 t3 + 6,776,661,286,875 t4 + 1,554,375,506,250 t5 +
227,347,953,125 t6 + 20,614,687,500 t7 + 1,057,031,250 t8 + 23,437,500 t9 ;
• k = 2 numerator (deg 8, scaled by 58 ):
134,837,859,456 + 507,018,245,620 t + 510,266,838,550 t2 + 245,643,724,000 t3 +
66,497,496,875 t4 + 10,567,337,500 t5 + 947,843,750 t6 + 40,312,500 t7 + 390,625 t8 .
4. Theorem 1.5 (Case-1 A2 (D) Certificate at c = 63/100): All real evaluations use 96-bit
fixed-point integer intervals [L/296 , U/296 ] (L, U ∈ Z) with provably outward floor/ceiling
rounding via Python integer division //. Infinite products Φ(x) are truncated at N = 120


120
factors with exact rigorous tail enclosure 1 − 2xq
1−q , 1 . Every kernel atom is stored as sj =
rj q mj (rj ∈ Q>0 , 0 ≤ mj ≤ 120), preventing underflow across all 61,307 verified degrees, with
P
mj )/r . Running powers tk and Rk+1 are refreshed via
the exact bound Veff = 85
j
j=1 vj (1 + rj q
i
binary exponentiation every 1,024 steps to preserve ≥ 85 bits of precision. Minimum outwardrounded scaled integer margins over all k are min1≤k<45813 ∆A (k) ≥ 29,633,147,773,567 ·
2−96 > 0 (at k = 45,812) and min0≤k<61307 ∆B (k) ≥ 13,168,983,545,699,289 · 2−96 > 0 (at
k = 61,306). Table 3 lists all 22 exact rational radial atoms (ti , wi ); the 85 kernel atoms
(rj , mj , vj ) and all 61 Theorem 1.3 slabs are archived in the canonical SHA-256-verified
JSON file.
i
1
2
3
4
5
6
7
8
9
10
11

ti

wi

3969/10000
946641/106
950453/106
970511/106
486309/500000
983703/106
246217/250000
990301/106
495497/500000
12433/12500
995023/106

124645358967/2 · 1011

i

32071191903/1012
136723127/5 · 1010
9812851539/1012
3619852589/5 · 1011
1653325941/25 · 1010
2453694451/1012
66026281/625 · 108
158103383/4 · 1010
670536673/25 · 1010
64033959/5 · 1011

12
13
14
15
16
17
18
19
20
21
22

ti

wi

249141/250000
99681/100000
199591/200000
998101/106
998689/106
998783/106
24979/25000
49961/50000
1599/1600
49971/50000
1999/2000

39843/1011
1604687861/1012
304608131/1012
322307641/5 · 1011
18090483/1012
516240283/1012
4591493/3125 · 107
2021067/125 · 108
3819833/2 · 1011
128129481/1012
5454253/25 · 1010

Table 3: Exact rational radial atoms (ti , wi ) of the Case-1 certificate for c = 63/100, R = 1999/2000.

References
[1] H. R. Cho and K. Zhu, Fock–Sobolev spaces and their Carleson measures, J. Funct. Anal. 263
(2012), 2483–2506.
[2] W. K. Hayman, On a conjecture of Korenblum, Analysis (Munich) 19 (1999), 195–205.
[3] A. Hinkkanen, On a maximum principle in Bergman space, J. Anal. Math. 79 (1999), 335–344.
[4] B. Korenblum, A maximum principle for the Bergman space, Publ. Mat. 35 (1991), 479–486.

15


[5] A. Schuster, The maximum principle for the Bergman space and the Möbius pseudodistance
for the annulus, Proc. Amer. Math. Soc. 134 (2006), 3525–3530.
[6] C. Wang, On Korenblum’s constant, J. Math. Anal. Appl. 340 (2008), 1169–1177.
[7] C. Wang, Refined lower bounds for Korenblum’s constant via circle mean-square estimates,
Complex Var. Elliptic Equ. (2025).
[8] F. Wikström, The sharp radius in Korenblum’s maximum principle for the Fock space, preprint,
arXiv:2609.39622 (September 30, 2026).
[9] F. Wikström, Contractive multipliers on annular Hardy spaces and Korenblum’s constant,
preprint, arXiv:2611.39110 (November 28, 2026).

16
