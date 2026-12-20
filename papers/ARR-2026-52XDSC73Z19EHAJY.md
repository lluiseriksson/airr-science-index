# A Direct Proof of the Bourgain-Brezis Dual Divergence Estimate on the Torus for d > 2

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-52XDSC73Z19EHAJY/](https://airr.science/papers/ARR-2026-52XDSC73Z19EHAJY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-52XDSC73Z19EHAJY/ARR-2026-52XDSC73Z19EHAJY-v1.pdf](https://airr.science/papers/ARR-2026-52XDSC73Z19EHAJY/ARR-2026-52XDSC73Z19EHAJY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-52XDSC73Z19EHAJY` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Partial Differential Equations and Harmonic Analysis, Formal verification
- **Keywords:** Jean Bourgain open problems, P161, Partial Differential Equations and Harmonic Analysis, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202652xdsc73z19ehajy.v1](https://n2t.net/ark:/77985/a1arr202652xdsc73z19ehajy.v1)

## How to Cite

> Lluis Eriksson (2026). A Direct Proof of the Bourgain-Brezis Dual Divergence Estimate on the Torus for d > 2. AIRR.SCIENCE, ARR-2026-52XDSC73Z19EHAJY (v1). https://airr.science/papers/ARR-2026-52XDSC73Z19EHAJY/

```bibtex
@article{arr_2026_52xdsc73z19ehajy,
  author  = {Lluis Eriksson},
  title   = {{A Direct Proof of the Bourgain-Brezis Dual Divergence Estimate on the Torus for d > 2}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-52XDSC73Z19EHAJY (v1)},
  url     = {https://airr.science/papers/ARR-2026-52XDSC73Z19EHAJY/},
}
```

## Abstract

We prove the gradient estimate in equation (8) of Bourgain and Brezis by localizing on a cube with one small subcube removed. We choose the subcube carrying the most mass of the integrable part of the gradient. The mass left over has summable critical powers across the dyadic grid. A harmonic remainder controls oscillation away from the removed cube, and a distribution estimate recovers the full norm. The proof uses no bounded solution of the divergence equation.

## Full Text

AIRR.SCIENCE · ARR-2026-52XDSC73Z19EHAJY v1 [Mathematics] 15 Dec 2026

A direct proof of the Bourgain–Brezis dual
divergence estimate on the torus
in dimensions d > 2
Lluis Eriksson
Abstract
We prove the gradient estimate in equation (8) of Bourgain and Brezis by localizing on a
cube with one small subcube removed. We choose the subcube carrying the most mass of the
integrable part of the gradient. The mass left over has summable critical powers across the dyadic
grid. A harmonic remainder controls oscillation away from the removed cube, and a distribution
estimate recovers the full norm. The proof uses no bounded solution of the divergence equation.

1. The question and the reduction
Let Td = Rd /Zd have volume one. Write p = d/(d−1) and W −1,p = (W 1,d )∗ , with the inhomogeneous
norm. For vector distributions the sum norm is


∥F ∥L1 +W −1,p = inf

F =g+h

∥g∥1 + ∥h∥W −1,p .

Theorem 1. Let d > 2 be an integer. Every scalar distribution v on Td with ∇v ∈ L1 + W −1,p
satisfies
∥v − ⟨v, 1⟩∥Lp (Td ) ≤ Cd ∥∇v∥L1 +W −1,p .
(1)
In particular the distribution on the left has an Lp representative.
Bourgain and Brezis obtained this inequality by duality from their bounded solvability theorem.
Immediately after (8) in [1, p. 975] they report having no direct proof for d > 2. See also [2, eq. (2)].
Changing the period to 2π only changes the dimensional constant.
It suffices first to work with smooth real periodic data satisfying
∇v = g + div H,

(div H)i =

d
X

∂j Hij .

(2)

j=1

We will bound the left side of (1) by Cd (∥g∥1 + ∥H∥p ). Neither summand in (2) has to be a gradient.
To pass to the sum norm, extend the functional h on the graph ϕ 7→ (ϕ, ∇ϕ) in the product of two
Ld spaces by Hahn–Banach. Product duality gives h = b + div H with ∥b∥p + ∥H∥p ≤ Cd ∥h∥W −1,p .
Absorb b into g using ∥b∥1 ≤ ∥b∥p . We justify smoothing and passage to the limit at the end.

1


Lluis Eriksson

The dual divergence estimate

2. Removing mass at every scale
Let Q0 = [0, 1)d and let D be its half-open dyadic subcubes, including Q0 . Put m(Q) =
each Q, let RQ be one of its descendants of side ℓ(Q)/16 with largest mass. Write
B = 2d ,

DQ = m(Q) − m(RQ ),

λ=

R

Q |g|. For

1
.
64B

The volume removed is small enough to disregard in a local oscillation estimate. The choice of
which cube to remove matters when summing those estimates.
Lemma 2. For every finite nonnegative measure m on Q0 ,
X

p
DQ
≤ 4(d − 1)m(Q0 )p .

(3)

Q∈D

Proof. Put n = d − 1. At a single split into descendants four levels down, denote the masses by
xni , their sum by xn , the largest by z n , and the remainder by wn , with all roots nonnegative. Then
P n+1
≤ zxn , and
i xi
wn+1 ≤ x(xn − z n ) = x(x − z)

n−1
X

xn−1−j z j ≤ nxn (x − z).

j=0

Consequently, writing P for descendants four levels down,


p
DQ
≤ n m(Q)p −

X


m(P )p .

(4)

P

Sum first over a finite number of generations in one residue class modulo four. The right side
telescopes and the initial masses have sum m(Q0 ), so their p-powers sum to at most m(Q0 )p . Sum
the four bounds and take the increasing limit.

3. Geometry outside the selected cube
Rescale Q to the unit cube U = (0, 1)d . Let R = i [li , ri ] be the closure of the rescaled RQ , put
A = U \ R and e = λ/(16d). Keep the compact set
Q

K = {x ∈ [e, 1 − e]d : some i has xi ≤ li − e or xi ≥ ri + e}.
Every point of K has distance at least e from Ac . The discarded set lies in the union of R, the 2d
outer boundary strips and the 2d strips just outside the faces of R, all of width e. Thus
|U \ K| ≤ 16−d + 4de ≤ λ/8 + λ/4 < λ/2.

(5)

Here d ≥ 3 gives 512 · 2d ≤ 16d .
Choose ai ∈ {e, 1 − e} outside (li − e, ri + e) for every i. This is possible since 1/16 + 2e < 1 − 2e.
For x ∈ K fix a witnessing coordinate i. Move all other coordinates linearly to those of a, then
move coordinate i to ai . A different
coordinate now keeps the second segment in K. This gives a
√
path to a of length at most 2 d in K, also when R meets the boundary.

2


Lluis Eriksson

The dual divergence estimate

4. Local oscillation from the gradient identity
Fix s = 2d/(2d − 1), so 1 < s < p. The strict upper inequality will allow the use of an ordinary
dyadic maximal bound.
Lemma 3. For smooth data as in (2) there are real cQ and a dimensional constant C∗ such that,
with

1/s !
Z
DQ
1
s
LQ = C∗
+
|H|
,
(6)
|Q| Q
|Q|1/p
one has |{x ∈ Q : |v(x) − cQ | > LQ }| ≤ λ|Q| for every Q.
Proof. Write Q = b + ℓQ0 and use unit coordinates y. For u(y) = v(b + ℓy), G(y) = ℓg(b + ℓy) and
F (y) = H(b + ℓy) we have ∇u = G + div F in U . On the open set A of Section 3 put
J = ∥G∥L1 (A) + ∥F ∥Ls (A) .
The first term equals ℓ1−d DQ = DQ /|Q|1/p , since boundaries are null. The second is bounded by
the second term inside parentheses in (6).
Let E(x) = cd |x|2−d be normalized by ∆E = δ0 in Rd . With the indicated restrictions extended
by zero, define on Rd
W =

X

(∂i E) ∗ (1A Gi ) +

i

X

(∂i ∂j E) ∗ (1A Fij ).

i,j

We claim ∥W ∥L1 (U ) ≤ Cd J. Indeed |∇E(x)| ≤ Cd |x|1−d is integrable on U − U , so Fubini bounds
the first term. The distributional second derivatives act by the multipliers ξi ξj /|ξ|2 , bounded on
Ls (Rd ) by the classical Riesz transform theorem [3, Ch. III]. Hölder on U gives the claim. Using
the full distributional derivative includes the diagonal local term.
P

On A, ∆W = div G + i,j ∂i ∂j Fij = ∆u. This follows by testing inside A, so derivatives of the
cutoff create no interior error. By Weyl’s lemma h = u − W has a smooth harmonic representative
on A. For x ∈ K let ρx be the translate to x of a fixed smooth radial probability bump supported
in the ball of radius e/2. Harmonic averaging gives
Z

∂i h(x) =
A

Gi ρx −

XZ
A

j

Z

Fij ∂j ρx +

W ∂i ρx .
A

The bump and its first derivatives are bounded in Rterms of d. Thus supK |∇h| ≤ Cd J. The paths of
Section 3 give supK |h − h(a)| ≤ Cd J, and hence K |u − h(a)| ≤ Cd′ J.
Take cQ = h(a) and C∗ = 2Cd′ /λ. Chebyshev on K costs at most λ/2 in measure, and (5) covers
the rest. When J = 0 the difference vanishes almost everywhere on K. Scaling back proves the
assertion.

3


Lluis Eriksson

The dual divergence estimate

5. From local centers to a single center
Set S(x) = supQ∈D, Q∋x LQ and f = v − cQ0 . We first recover the global distribution from the local
estimates. This step uses just the exceptional fraction in Lemma 3 and the continuity of v.
Lemma 4. With Et = {x ∈ Q0 : |f (x)| > t}, for every t > 0 one has
|E3t | ≤ |{S > t}| +

1
|Et |.
32

(7)

Consequently 23∥f ∥pp ≤ 288∥S∥pp .
Proof. If LQ0 > t the set {S > t} covers Q0 . Otherwise the density of Et at the root is at most λ.
Set α = 1/(2B) = 32λ and select the first cubes P down each branch where the density exceeds
α. Stop the grid at a depth where the oscillation of f on each final cube is at most 2t, possible
by uniform continuity. Any final cube meeting E3t lies entirely in Et . Thus the selected cubes are
disjoint and cover E3t . The density in each selected cube satisfies
α|P | < |P ∩ Et | ≤ Bα|P | = |P |/2,

(8)

by the parent bound and the parent to child volume ratio B.
If LP > t then P ⊂ {S > t}. Otherwise the set where |v − cP | ≤ t has measure at least (1 − λ)|P |
in P . It intersects P \ Et , whose measure is at least |P |/2. At a point in the intersection the triangle
inequality gives |cP − cQ0 | ≤ 2t. Hence
|E3t ∩ P | ≤ |{x ∈ P : |v(x) − cP | > t}| ≤ λ|P | ≤

1
|P ∩ Et |.
32

Summing proves (7). Integration against ptp−1 dt gives 3−p ∥f ∥pp ≤ ∥S∥pp + ∥f ∥pp /32. Here f is
bounded, and 3p ≤ 9 gives the stated absorption.

6. Summing the radii
The term in (6) arising from g has a strong Lp bound. Indeed, the supremum to the p-th power is
bounded by the sum of the p-th powers, and Lemma 2 gives
Z
Q0

DQ
sup
1/p
Q∋x |Q|

!p
X

dx ≤

p
DQ
≤ 4(d − 1)∥g∥p1 .

(9)

Q∈D

Replacing DQ by the whole mass at this step would charge a concentration of mass at every scale
above its support.

4


Lluis Eriksson

The dual divergence estimate

For the matrix term in (6), let M be the dyadic maximal operator on Q0 and put q = p/s > 1.
For completeness, if b ≥ 0, maximal dyadic cubes with average above t give
2
|{M b > t}| ≤
t

Z

b.
{b>t/2}

Indeed, on each such cube the part with b ≤ t/2 contributes at most half the threshold integral.
Integrating in t and exchanging the order of integration yields
∥M b∥qq ≤ 2q

Z 2b(x)

Z

b(x)
0

tq−2 dt dx =

2q q
∥b∥qq .
q−1

Taking b = |H|s proves ∥(M (|H|s ))1/s ∥p ≤ Cd ∥H∥p . Together with (6) and (9) this bounds ∥S∥p
by Cd (∥g∥1 + ∥H∥p ).
Conclusion of the proof of Theorem 1. By Lemma 4 and Hölder on the probability space Q0 ,
∥v − ⟨v, 1⟩∥p ≤ 2∥v − cQ0 ∥p ≤ Cd (∥g∥1 + ∥H∥p )
for smooth data. Given a distributional decomposition ∇v = g + h, apply the reduction of Section
1 to obtain ∇v = g + b + div H. Convolve this identity on the torus with smooth nonnegative
approximate identities of integral one. Means are preserved and the L1 and Lp norms of the data do
not increase. Thus the mean-subtracted regularizations are bounded in Lp by Cd (∥g∥1 + ∥h∥W −1,p ).
A weakly convergent subsequence exists since 1 < p < ∞. Its distributional limit identifies the weak
limit with v − ⟨v, 1⟩. Weak lower semicontinuity and the infimum over decompositions give (1).
Real and imaginary parts give the complex case.

Verification scope
The companion Lean file verifies the finite inequalities behind (4) and (3), the two-segment construction, the volume and exception estimates, and the finite stopping argument for (7) with its
absorption constant. It uses ordered rings and finitely additive contents. The analytic arguments,
including the potential estimate, integration and the weak limit, are given in this paper.

References
[1] J. Bourgain and H. Brezis, Sur l’équation div u = f , C. R. Acad. Sci. Paris, Ser. I 334 (2002), 973–976.
[2] P. Mironescu, On some inequalities of Bourgain, Brezis, Maz’ya, and Shaposhnikova related to L1 vector
fields, C. R. Acad. Sci. Paris, Ser. I 348 (2010), 513–515.
[3] E. M. Stein, Singular Integrals and Differentiability Properties of Functions, Princeton Mathematical
Series 30, Princeton University Press, 1970.

5
