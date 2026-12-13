# A four-qubit criterion for entropy minimax duality: Minimality, sharp Renyi threshold and a W-state counterexample

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-68GTBBQT1T83QATJ/](https://airr.science/papers/ARR-2026-68GTBBQT1T83QATJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-68GTBBQT1T83QATJ/ARR-2026-68GTBBQT1T83QATJ-v1.pdf](https://airr.science/papers/ARR-2026-68GTBBQT1T83QATJ/ARR-2026-68GTBBQT1T83QATJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-68GTBBQT1T83QATJ` (`v1`) · **Date:** `2026-10-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum information, Convex geometry, Mathematical physics
- **Keywords:** entropy minimax duality, Renyi entropy, W state, entanglement polytopes, four-qubit minimality
- **AIRR-RATING-1.4 Screening:** 4.58/10 (5★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24655224](https://doi.org/10.5281/zenodo.24655224) · **ARK:** [ark:/77985/a1arr202668gtbbqt1t83qatj.v1](https://n2t.net/ark:/77985/a1arr202668gtbbqt1t83qatj.v1)

## How to Cite

> Lluis Eriksson (2026). A four-qubit criterion for entropy minimax duality: Minimality, sharp Renyi threshold and a W-state counterexample. AIRR.SCIENCE, ARR-2026-68GTBBQT1T83QATJ (v1). https://airr.science/papers/ARR-2026-68GTBBQT1T83QATJ/ https://doi.org/10.5281/zenodo.24655224

```bibtex
@article{arr_2026_68gtbbqt1t83qatj,
  author  = {Lluis Eriksson},
  title   = {{A four-qubit criterion for entropy minimax duality: Minimality, sharp Renyi threshold and a W-state counterexample}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-68GTBBQT1T83QATJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-68GTBBQT1T83QATJ/},
  doi     = {10.5281/zenodo.24655224},
}
```

## Abstract

We characterize continuous strictly increasing scalar qubit entropies for which support-radial minimax duality holds on every multiqubit orbit closure: universal validity is equivalent to concavity, and the four-qubit W state is a complete test. Four qubits are minimal even within the Renyi family: order three satisfies the identity for every two- and three-qubit tensor but fails on W4, whereas order four already fails on W3. The sharp universal binary Renyi range is 0<alpha<=2. At min-entropy, W3 contradicts the first identity of Theorem 60 in the specified arXiv and journal versions of Christandl-Lysikov-Zuiddam. We give weighted W-state formulas, a convexification repair that retains the reverse identity, and a typical-projector explanation of regularization. Known scalar curvature, polytope, minimax and unweighted asymptotic facts are credited. Priority remains open.

## Full Text

A four-qubit criterion for entropy minimax duality
Minimality , sharp Rényi threshold and a W-state counterexample
Lluis Eriksson
Independent researcher
17 October 2026
Research working paper
Abstract
W e characterize entropy functions for which support–radial minimax duality holds
on every multiqubit orbit closure. F or a continuous, strictly increasing function of the
smaller marginal eigenvalue, vanishing at zero, universal validity is equivalent to concavity .
It suﬀices to test a single tensor, the four-qubit W state, over all positive weights. F our
qubits are minimal even within the Rényi family: order three satisfies the identity for every
tensor on at most three qubits, but fails for the four-qubit W state. Order four already fails
with three qubits. F or binary Rényi entropy this gives the sharp range 0 < α 2; every
order above two admits a four-qubit obstruction. The scalar curvature facts are established
properties; the proposed contribution is their universal W-state test. At min-entropy , the
three-qubit W tensor already contradicts the first identity of Theorem 60 in Christandl–
Lysikov–Zuiddam, both in arXiv:2012.14412v3 and in the 2023 journal version: its two
sides are 3/2 and 22/3. W e compute the weighted min-entropy functionals of all W tensors,
repair the identity by convexifying entropy vectors, and retain the reverse identity . A
typical-projector argument explains tensor regularization in terms of established Shannon
functionals; the unweighted identification was already known from G-stable rank. The
proofs include exact finite-order witnesses. Priority and human validation remain open.
1 Definitions and the exact scope of the obstruction
Let T 6= 0 be a complex tensor in Nk
i=1 Cdi . W rite Π(T) for the tuples of ordered reduced-
density-matrix spectra of normalized representatives of its projective local general-linear orbit
closure. This is a compact set. Logarithms are base two. F or a probability vector p, let
H∞(p) =  log max
j
pj, H (p) = 
X
j
pj log pj.
Set
Θk = fθ2 Rk
≥0 : P
i θi = 1 g, Ξk = fξ2 Rk
≥0 : max i ξi = 1 g,
Θk(ξ) = fθ2 Θk : supp θ supp ξg.
The natural k-party versions of the min-entropy quantities are
Fθ,∞(T) = max
p∈Π(T )
2
P
i θiH∞(pi), (1)
Gξ,∞(T) = max
p∈Π(T )
min
i:ξi>0
2H∞(pi)/ξi . (2)
F ork = 3 , these are the definitions in [ 1, Section 5.3]. The first identity of its Theorem 60,
also stated in its introductory Theorem 14, asserts
Gξ,∞(T) claimed= min
θ∈Θ3(ξ)
Fθ,∞(T)1/⟨θ,ξ⟩. (3)
1

W e assessed arXiv:2012.14412v3, dated 19 April 2023 , with Theorem 60 on printed
page 26, and the final journal version, J. Math. Pures Appl. 172 (2023), with that theorem
on page 327. The journal text was checked in the University of Amsterdam repository copy
linked in [ 1]; it contains the same first identity and the same preceding concavity assertion.
This comparison does not establish the absence of a later correction elsewhere.
The general concave minimax theorem in [ 1, Theorem 50] is not contradicted. The issue
is its use for min-entropy: H∞ is not concave. F or p= (1 ,0), q= (1 /2,1/2),
H∞((p+ q)/2) = log(4 /3) < 1
2 = 1
2 H∞(p) + 1
2 H∞(q).
Quasiconcavity does not give the concavity required for that application. The established
Shannon-entropy identities are unaffected.
2 Exact W-state formulas
Let
Wk =
kX
j=1
j0    0 1j 0    0i, k  2,
and write θ(1)  θ(2)     for sorted weights.
Lemma 1. F or every marginal tuple in Π(Wk), its largest eigenvalues λi satisfy
1
2  λi  1,
X
i
λi  k 1. (4)
Conversely, every tuple with λi 2 [1/2,1] and P
i λi = k 1 is attained in the orbit closure.
Proof. F or a tensor in the orbit, apply local unitaries that take each gij0i to a multiple of j0i.
Expanding each gij1i then gives the normalized form
ψ= a0j0    0i +
kX
j=1
ajj0    1j    0i,
kX
j=0
jajj2 = 1 .
With rj = jajj2, the j-th marginal has diagonal entries 1  rj,rj. Its smaller eigenvalue µj
is at most rj, by the Rayleigh principle. Hence P
j µj  P
j rj  1, giving ( 4); continuity
extends this bound to the closure.
F or the converse, put rj = 1  λj, so that 0  rj  1/2 and P
j rj = 1 . The stateP
j
prjj0    1j    0i has diagonal marginals (1  rj,rj). Positive coeﬀicients are obtained by
invertible diagonal local maps on Wk, and zero coeﬀicients by limits.
Theorem 2. F or every θ2 Θk,
Fθ,∞(Wk) = 2 θ(1)+θ(2) . (5)
F orξ 2 Ξk, write I = supp ξ and s= jIj. If s= 1 , then Gξ,∞(Wk) = 2 . If s 2, let t∗ >1
be the unique solution of X
i∈I
t−ξi
∗ = s 1.
Then
Gξ,∞(Wk) = min f2,t∗g. (6)
In particular,
G1,∞(Wk) = k
k 1, min
θ∈Θk
Fθ,∞(Wk) = 2 2/k. (7)
2

Proof. Put µi = 1  λi. Lemma 1 places this tuple in Q = fµ : 0  µi  1/2, P
i µi  1g.
The function  P
i θi log(1  µi) is convex on Q. Its maximum is attained at a vertex. The
vertices of Q are the zero vector, the vectors with one entry 1/2, and those with two entries
1/2. Indeed, after scaling by two, a fractional vertex would admit a coordinate perturbation,
or a two-coordinate perturbation when the sum constraint is tight. The largest objective
value is θ(1) + θ(2). It is attained by projecting all but the corresponding two parties onto j0i,
leaving an entangled pair and pure spectators. This proves ( 5).
F or Gξ,∞  t, active largest marginal eigenvalues must satisfy λi  t−ξi ; for inactive
coordinates this is the automatic bound λi  1 = t0. Since some ξi = 1 , the necessary
conditions are
1  t 2,
X
i
t−ξi  k 1. (8)
They are suﬀicient: choose λi 2 [1/2,t−ξi ] with sum k 1. Such a choice exists because the
lower endpoints sum to k/2  k 1, whereas the upper endpoints sum to at least k 1. Use
the converse in Lemma 1. The sum in ( 8) is equivalently P
i∈I t−ξi  s 1. F or s = 1 it
imposes no additional restriction and the value is two. F or s  2, the active sum decreases
strictly and continuously from sto zero, proving ( 6). In particular s= 2 also gives value two,
since each 2−ξi  1/2.
The unweighted case follows by symmetry . The sum of the two largest entries of a probabil-
ity vector is at least 2/k, with equality at the uniform vector, proving the second formula.
Proposition 3 (Counterexample to (3)). F orW = W3 = j100i+j010i+j001i and ξ= (1 ,1,1),
Gξ,∞(W) = 3
2 <22/3 = min
θ∈Θ3
Fθ,∞(W)1/⟨θ,ξ⟩.
Proof. Here hθ,ξi = 1 . Apply Theorem 2; the strict inequality is exactly 27/8 < 4 after
cubing.
The value 3/2 is already known from Derksen’s computation of the G-stable rank [ 2]; the
W-polytope geometry is likewise established [ 4]. W e use a self-contained orbit argument to
make the contradiction independently checkable. F or every k >2, the analogous gap is also
strict: (1  1/k)k > 1/4, since xlog(1  1/x) increases for x >1 and has value log(1/4) at
x= 2 .
3 What the minimax expression actually computes
The distinction is between an entropy image and its convex hull. The following statement
does not assume that the original parameter space is convex.
Theorem 4 (Convexified radial duality). Let E  Rk
≥0 be nonempty and compact. Define
fθ = max
e∈E
hθ,ei, g ξ = max
e∈E
min
i:ξi>0
ei
ξi
, bgξ = max
z∈conv E
min
i:ξi>0
zi
ξi
.
Then
bgξ = min
θ∈Θk(ξ)
fθ
hθ,ξi, g ξ  bgξ. (9)
An optimizer for the active coordinates of bgξ can be obtained from a convex combination of at
most j supp ξj points of E. Moreover, without convexifying,
fθ = max
ξ∈Ξk
gξhθ,ξi. (10)
3

Proof. Let I = supp ξ and Λ = fu 0 : supp u I, hu,ξi = 1 g. This is compact and convex,
and minu∈Λhu,zi = min i∈I zi/ξi. The bilinear minimax theorem gives
max
z∈conv E
min
u∈Λ
hu,zi = min
u∈Λ
max
e∈E
hu,ei.
Parameterize u = θ/hθ,ξi to obtain ( 9). This is an application of classical convex minimax,
not a new minimax principle.
F or the support bound, project onto the coordinates in I. Let z∗ and u∗ be primal and
dual optimizers, with common value v. The saddle-point equalities follow from
v= min
u∈Λ
hu,z∗i  h u∗,z∗i  max
z∈conv E
hu∗,zi = v.
Thus z∗ lies in the supporting face exposed by u∗. That face has aﬀine dimension at most
jIj  1, since u∗ 6= 0 . Carathéodory’s theorem on that face gives at most jIj points. Those
points may be taken from the projected E: a convex combination can attain the supporting
value only through points attaining that value.
F or (10), an optimizer eof gξ satisfies ei  gξξi for all i, including the inactive coordinates.
Thus gξhθ,ξi  fθ. Conversely , choose e attaining fθ. If e6= 0 , set a= max i ei and ξ = e/a.
Then gξ  a, giving the opposite inequality . If fθ = 0 , nonnegativity and the first inequality
already prove equality .
Apply Theorem 4 to
E∞(T) = f(H∞(p1),...,H ∞(pk)) : p2 Π(T)g.
The right-hand side of (3) is 2bgξ , whereas its left-hand side is 2gξ . Thus convexification repairs
precisely the failed identity . The second identity in [1, Theorem 60], namely the multiplicative
form of ( 10), remains valid.
F orWk, the downward closure of conv E∞(Wk) in the nonnegative orthant is
fz2 [0,1]k : P
i zi  2g.
Indeed, the upper bounds follow from ( 5), and the pair indicator vectors are attained by
entangled pairs with pure spectators. Their convex hull is the face P
i zi = 2 ; its downward
closure is the displayed set. Consequently ,
bgξ = min f1, 2/P
i ξig, ξ 2 Ξk. (11)
F orW3, averaging the three entropy vectors(0,1,1),(1,0,1),(1,1,0) gives the balanced vector
(2/3,2/3,2/3) responsible for the incorrect one-copy prediction.
Other basic properties do not depend on the failed identity . Orbit-closure monotonicity
is immediate from inclusion; on the diagonal tensor of size r, Gξ,∞ = r. F or tensor products,
local maximum eigenvalues multiply . T aking optimizing states and using mini(ai + bi) 
mini ai + mini bi gives
Gξ,∞(S
 T)  Gξ,∞(S) Gξ,∞(T).
Thus the monotonicity , normalization and supermultiplicativity assertions of [1, Corollary 61]
have direct proofs.
4 A universal four-qubit test
The obstruction extends beyond min-entropy . Let h : [0 ,1/2] ! R≥0 be continuous and
strictly increasing, with h(0) = 0 . F or a nonzero multiqubit tensor T, let P(T) denote its
4

orbit-closure marginal tuples in smaller-eigenvalue coordinates µ = ( µ1,...,µ k). This is an
aﬀine image of the entanglement polytope and hence is compact and convex [4, Supplementary
Information, Corollary 2]. Define logarithmic quantities
fh
θ (T) = max
µ∈P (T )
X
i
θih(µi), g h
ξ (T) = max
µ∈P (T )
min
i:ξi>0
h(µi)
ξi
.
Theorem 5 (F our-qubit criterion). Under the stated assumptions on h, the fol lowing are
equivalent:
1. h is concave on [0,1/2].
2. F or every k 2, every nonzero k-qubit tensor T, and every ξ2 Ξk,
gh
ξ (T) = min
θ∈Θk(ξ)
fh
θ (T)
hθ,ξi . (12)
3. Equation (12) holds for T = W4 and every ξ2 Ξ4 with strictly positive coordinates.
If concavity fails, a witness to failure on W4 can be obtained by mixing just two entropy vectors
of weighted W states.
Proof. Suppose h is concave. On the compact convex set P(T), the function P
i uih(µi) is
concave in µ for every u  0, and is linear in u. Apply the concave minimax theorem with
the compact weight set Λ from the proof of Theorem 4. This proves ( 12), including weights
with inactive coordinates. The second assertion plainly implies the third.
F or the converse, continuity implies that failure of concavity has a midpoint witness: there
are 0  x<y  1/2 such that, writing a= ( x+ y)/2 and b= 1 /2  a,
c= h(x) + h(y)
2 >h(a).
Both a and b lie strictly between zero and 1/2. Lemma 1 shows that r+ = ( x,y,b,b ) and
r− = ( y,x,b,b ) belong to P(W4): their coordinates lie in [0,1/2] and sum to one. Their
entropy vectors have average z = ( c,c,h (b),h(b)). Set d = max i zi > 0 and ξ = z/d. These
weights are strictly positive. The convexified radial value is at least d, since z lies in the
convex hull.
The original radial value is strictly less than d. Otherwise, compactness would give µ 2
P(W4) with h(µi)  zi for every i. Strict monotonicity would imply µ1 >a, µ2 >a, µ3  b,
µ4  b, and thus P
i µi >2a+ 2b= 1 , contradicting Lemma 1. By Theorem 4, the right-hand
side of ( 12) equals the convexified radial value, so ( 12) fails for these weights.
The theorem concerns universal validity over all weights and all multiqubit orbit closures.
It does not say that every choice of weights fails when h is nonconcave. The suﬀiciency
direction is the usual concave minimax argument. The converse identifies W4 as a single test
tensor for this whole class of scalar functions.
4.1 Minimality within the Rényi family
F our qubits are necessary even if the test functions are restricted to binary Rényi entropies.
This is stronger than minimality witnessed by an arbitrary increasing scalar function.
5

Theorem 6 (Minimal number of qubits) . The binary order-three Rényi entropy
h3(p) = 1
2 log(1  3p+ 3p2), 0  p 1
2,
satisfies (12) for every nonzero tensor on two or three qubits and every admissible weight
vector. It fails on W4 with the positive weights specified in Section 4.3. Consequently four is
the minimal universal testing size in Theorem 5, including within the Rényi family.
Proof. W riteh = h3, ϕ = h−1. The function h is continuous and strictly increasing, with
h(0) = 0 and h(1/2) = 1 . By Lemma 1, the downward closure of its entropy image on W3 is
exactly
D= fz2 [0,1]3 : ϕ(z1) + ϕ(z2) + ϕ(z3)  1g.
F or suﬀiciency , increase any inverse-coordinate tuple of sum at most one, keeping each coordi-
nate at most 1/2, until its sum is one. The remaining total capacity is 3/2P
i pi  1P
i pi.
The resulting tuple is realized by a weighted W state and dominates the original entropy vector.
Necessity is the marginal sum bound.
W e show that D is convex, although h is not concave. F or 0 < pi < 1/2, P
i pi = 1 , set
xi = 1  2pi >0, so P
i xi = 1 . Direct differentiation gives
A(pi) := h′′(pi)
h′(pi) = 2(1  3x2
i )
xi(1 + 3 x2
i ).
F or every real tuple v with P
i vi = 0 , we claim
3X
i=1
A(pi)v2
i  0. (13)
If all xi  1/
p
3, each coeﬀicient is nonnegative. Otherwise exactly one, say x= x1, exceeds
1/
p
3, so A(p1) <0 <A(p2),A(p3). Define
B(x) = x(1 + 3 x2)
1  3x2 .
On [0,1/
p
3), the ratio B(x)/x, extended at zero, is increasing: its derivative is 12x/(13x2)2.
Thus B(x2) + B(x3)  B(x2 + x3) = B(1  x). With s= x(1  x)  1/4, expansion yields
B(x) + B(1  x) = 4  12s 9s2
(1  3x2)(1  3(1  x)2) <0.
The numerator is at least 7/16; the denominator is negative. Since B(xi) = 2 /A(pi), it follows
that
A(p1) + A(p2)A(p3)
A(p2) + A(p3) >0.
F or fixed v1 and v2 + v3 = v1, the minimum of A(p2)v2
2 + A(p3)v2
3 is the second coeﬀicient
in this display times v2
1. This proves ( 13).
F or global convexity , writeD as 0  z3  g(z1,z2), where
g(z1,z2) =
(
1, ϕ(z1) + ϕ(z2)  1/2,
h(1  ϕ(z1)  ϕ(z2)), ϕ (z1) + ϕ(z2) >1/2.
First take a line segment in the open square (0,1)2, where ϕis analytic with finite derivatives.
On curved pieces put pi = ϕ(zi), i = 1 ,2, and p3 = 1  p1  p2. Then p′′
i = A(pi)(p′
i)2 for
i= 1 ,2, so
g′′ = h′(p3)
3X
i=1
A(pi)(p′
i)2  0.
6

Flat pieces have zero curvature. At the interface p3 = 1 /2, both one-sided derivatives of g
are zero because h′(1/2) = 0 . Analyticity gives finitely many interface contacts on a compact
segment unless its interface equation is identically satisfied; in that casegis constant. Each line
restriction is therefore concave. Continuity extends concavity to the closed square, without
requiring a finite derivative of ϕ at its upper endpoint. Hence D is convex. Nonnegative
support and radial maxima do not change under downward closure, and Theorem 4 proves
the identity for the W class.
The established pure-state SLOCC classification [ 5] covers all remaining three-qubit ten-
sors: every nonzero tensor can be normalized as a pure state, and local invertible equivalence
preserves its projective orbit closure. The GHZ class contains a state with all smaller marginal
eigenvalues equal to 1/2. Biseparable classes contain a Bell pair and a pure spectator, and
the product class gives a point. Their entropy downsets are a box, a box face or a point, so
they are convex. F or two qubits the product and Schmidt-rank-two classes likewise give a
point or a box. The explicit four-qubit failure is proved in Section 4.3 by an exact rational
midpoint gap.
This is minimality for universal testing, not a statement that every nonconcave entropy
needs four qubits. Indeed, order four already fails on W3. T o see this, take the weighted W
states with marginal coordinates (1/5,3/10,1/2) and (3/10,1/5,1/2). F orf4(p) = p4+(1p)4,
the rational identity
f4(1/4)2  f4(1/5)f4(3/10) = 3457649
6400000000 >0
implies c= ( h4(1/5) + h4(3/10))/2 >h4(1/4). Their entropy average is (c,c, 1). No original
W-state entropy vector dominates it: its third inverse coordinate would be at least 1/2, and
its first two would each exceed 1/4. Thus ξ = ( c,c, 1) gives a strict gap. W e do not classify
the complete three-qubit transition as the Rényi order varies.
4.2 The sharp Rényi range
W rite
hα(p) = log

pα + (1  p)α
1  α , 0 <α< 1, α 6= 1 ,
with the continuous Shannon limit at α= 1 , and h∞(p) =  log(1 p) for 0  p 1/2. These
functions are continuous, strictly increasing on this interval, and vanish at zero. W e include
the scalar curvature argument so that the threshold does not depend on a numerical plot.
The loss of concavity for orders above two is already recorded, for example, in [6, Lemma 4.3];
that scalar observation is not new.
Lemma 7 (Binary Rényi curvature) . The function hα is concave on [0,1/2] exactly when
0 <α  2. F or every finite α> 2,
lim
p↓0
h′′
α(p) = α
(α 1) ln 2 >0.
The min-entropy limit is strictly convex on this interval.
Proof. F or0 <α <1, the sum pα + (1  p)α is concave and positive. Composition with the
increasing concave logarithm, and division by 1α> 0, preserve concavity . Shannon’s binary
entropy is concave as well.
F or1 <α  2, set F = pα + (1 p)α, r= α1 2 (0,1], and t= p/(1 p) >0. Expansion
gives
FF′′  (F′)2
α[p(1  p)]α−1 = r(t+ t−1) + 2 α (tr + t−r).
7

Convexity of s7! ts + t−s on [0,1] gives tr + t−r  r(t+ t−1) + 2(1  r). Thus the displayed
quantity is at least 4r> 0, and
h′′
α(p) =  FF′′  (F′)2
(α 1)(ln 2)F2 <0.
Continuity extends concavity to the endpoints. F or α >2, as p # 0, F ! 1, F′ !  α, and
F′′ ! α(α 1), giving the asserted positive limit. Finally , h′′
∞(p) = 1 /((1  p)2 ln 2) >0.
Corollary 8 (Sharp multiqubit threshold). The support–radial minimax identity formed from
Rényi marginal entropies is valid on every multiqubit orbit closure, for every weight vector,
if and only if 0 < α 2. F or every 2 < α 1 , it already fails for W4 with some strictly
positive weights.
Proof. Apply Theorem 5 and Lemma 7.
This is a statement about the marginal support and radial quantities defined here. It
is not a statement about conditional Rényi entropy , LOCC spectral functionals, or general
entropic inequalities. In particular, no claim about the Shepp–Olkin conjectures for sums of
Bernoulli variables is implied.
4.3 An exact witness at order three
T akeh = h3, x = 1 /20, y = 3 /20, a = 1 /10, and b = 2 /5. Since h3(p) = 1
2 log f(p) for
f(p) = 1  3p+ 3p2, the required strict midpoint gap follows from the rational identity
f(a)2  f(x)f(y) = 543
160000 >0, f (x)f(y) = 84721
160000.
The two normalized states have squared single-excitation amplitudes (1,3,8,8)/20 and
(3,1,8,8)/20, so their reduced spectra and membership in the W orbit are explicit. With
c= ( h3(x) + h3(y))/2, choose
ξ= ( c/h3(b),c/h3(b),1,1).
Theorem 5 gives a strict duality gap with these exactly specified weights.
F or numerical orientation, the first weight is approximately 0.2497358423. The original
logarithmic radial value is approximately 0.9169557149, whereas the convexified value is at
least h3(2/5)  0.9182506339. The first value can be computed from
4X
i=1
h−1
3 (tξi) = 1 , h −1
3 (u) = 3 
p
12 2−2u  3
6 .
Indeed, feasibility requires µi  h−1
3 (tξi) and P
i µi  1; it is suﬀicient by filling the co-
ordinates to sum to one, each at most 1/2, and using Lemma 1. The decimal values are
high-precision diagnostics, not interval certificates. Strictness of the gap rests on the rational
identity and the theorem’s proof.
5 T ensor regularization and simultaneous spectral flattening
Here we restrict the stated identification to tripartite tensors, so that all external inputs agree
directly with [ 1, 3]. Let
Fθ(T) = max
p∈Π(T )
2
P
i θiH(pi), G H
ξ (T) = max
p∈Π(T )
min
i:ξi>0
2H(pi)/ξi .
8

W e use two established facts: the Shannon quantum functional Fθ is multiplicative [3, Theo-
rem 3.30 and Corollary 3.31], and the Shannon minimax identity is valid [1]. These are inputs,
not conclusions claimed as new in this note.
Lemma 9 (Simultaneous local typical projection) . F or a normalized multipartite pure state
ψ, let Hi be the entropy of its i-th marginal. F or every δ >0 there are local projectors on
ψ⊗m, with success probability qm ! 1, whose normalized output σ(m) satisfies, for every party,
H∞(σ(m)
i )  m(Hi  δ) + log qm.
Proof. Let P(m)
i be the spectral projector of ρ⊗m
i onto eigenvalues at most 2−m(Hi−δ). The law
of large numbers for the random variable log p, sampled according to the positive eigenvalues
of ρi, gives Tr(P(m)
i ρ⊗m
i ) ! 1. The local projectors commute, so for P = N
i P(m)
i ,
qm = kPψ⊗mk2  1 
X
i

1  Tr(P(m)
i ρ⊗m
i )

! 1.
F or suﬀiciently large m, normalize Pψ⊗m. Projection on the other parties decreases the
unnormalized reduced operator in positive-semidefinite order. More explicitly , partial trace is
cyclic with respect to operators on the traced subsystem, and 0  P̸=i  I. Therefore
qmσ(m)
i  P(m)
i ρ⊗m
i P(m)
i  2−m(Hi−δ)P(m)
i .
T aking operator norms proves the assertion. This is a standard typical-subspace construction,
written out to make the simultaneous marginal bound explicit.
Theorem 10 (Regularization identities). F or every nonzero complex tripartite tensor T,
lim
m→∞
Fθ,∞(T⊗m)1/m = Fθ(T), (14)
lim
m→∞
Gξ,∞(T⊗m)1/m = GH
ξ (T). (15)
Proof. Choose any normalized representative ψ in the projective orbit closure of T. The
outputs in Lemma 9 belong to the orbit closure of T⊗m, since singular local maps are limits
of invertible ones. Applying the lemma, then taking m ! 1 , δ # 0, and optimizing over ψ,
gives the lower limits in both identities. F or ( 15), division by active ξi causes no problem:
their minimum is positive for the fixed vector ξ.
F or the first upper limit, use H∞  H and multiplicativity:
Fθ,∞(T⊗m)  Fθ(T⊗m) = Fθ(T)m.
F or everyθ2 Θ3(ξ), a weighted average dominates the minimum of the active ratios, hence
Gξ,∞(T⊗m)  Fθ,∞(T⊗m)1/⟨θ,ξ⟩  Fθ(T)m/⟨θ,ξ⟩.
Minimize over θ and use the valid Shannon minimax identity . The lower and upper limits
agree.
The unweighted identity ( 15) already follows from Derksen’s constant-factor comparison
of G-stable rank with slice rank [2, Proposition 4.9 and Theorem 5.2], together with the known
asymptotic slice-rank formula [ 1]. The proof above also treats nonuniform weights and ( 14);
whether these formulations have appeared elsewhere requires further priority checking.
A concrete three-copy restriction illustrates why the single-copy value cannot be treated
as multiplicative. In copy j of W3, project party j onto j0i, for j = 1 ,2,3. The result is a
9

triangle of three entangled pairs. Each grouped party has two maximally mixed qubits and
one pure qubit, so
G1,∞(W⊗3
3 )  4 >(3/2)3.
This familiar entangled-pair construction is an illustration, not a claimed new protocol. The
three relevant scales are
Operation on W3 V alue
One-copy min-entropy radial value 3/2
Convexified one-copy entropy image 22/3
T ensor-regularized radial value 2H(1/3, 2/3) = 3 /22/3
F or completeness, the last value follows from Lemma 1: some smaller marginal eigenvalue is
at most 1/3, and binary entropy increases on [0,1/2]. The symmetric W state attains the
resulting upper bound. This is the established W asymptotic slice-rank value, recovered here
for comparison.
6 V erification and limits of the claim
The proofs above are mathematical arguments; finite computation is supplementary . The
accompanying deterministic script, with random seed 2026101707, checks:
• the rational contradiction 27/8 < 4 and the exact three-copy restriction, whose unnor-
malized marginal matrices have four diagonal entries equal to two and four equal to
zero;
• the orbit inequality and weighted functional bound on 200 random local transforms for
3  k 7;
• the weighted scalar-root formula against independent linear feasibility calculations and
explicit attaining states in 32 cases for 3  k 6;
• 24 finite instances of the positive-semidefinite domination in Lemma 9.
All checks passed. The largest root-versus-feasibility discrepancy was 1.83  10−9 or less.
Random tests do not prove a universal statement, and these are author-context diagnostics,
not independent peer review or formal proof-assistant verification.
The additional Rényi verifier checks the order-three polynomial gap and eight marginal
matrices exactly , four symbolic curvature identities, 48 concavity instances, and nine midpoint
violations above order two. The case α= 2 .01 uses a= 10 −400 and 890 decimal digits, making
explicit the precision needed near the threshold. These finite checks supplement the proof of
Theorem 5; they do not establish its universal quantifiers by sampling.
The minimality verifier checks six symbolic or rational identities, including the order-three
curvature formula and the order-four three-qubit witness. With seed 2026101710, it checks
100000 boundary curvature cases and 50000 Jensen inequalities for the complete boundary
graph. The smallest numerical Jensen gap is zero. The global convexity argument in The-
orem 6, including its endpoint treatment, is the proof; finite tests are supplementary diag-
nostics. The source archive accompanying this exact version on its AIRR record contains all
three current verifiers, recorded outputs, dependency versions, file hashes and the preserved
earlier-version assessments.
The arXiv PDF’s definitions and Theorem 60 were visually checked against the source.
A separate model review also downloaded the journal repository PDF and visually checked
printed page 327, confirming the identity and its preceding concavity premise. The correction
10

claim concerns these two specified versions; a separate corrigendum has not been ruled out.
Neither the known value of the W G-stable rank, the W-polytope geometry , classical convex
duality , nor the unweighted asymptotic identification is claimed as new. The classical cur-
vature of binary Rényi entropy is also credited; the proposed new structural statements are
the four-qubit criterion, its minimality even within the Rényi family , and its sharp minimax
consequence. Their priority remains unchecked beyond the targeted sources and searches de-
scribed in the audit. No result here concerns the general validity of the main Shannon theory .
An independent mathematical assessment and a broader priority search are required before
assigning significance or asserting that this obstruction has not been noticed before.
AI assistance and review status. The drafting, literature inspection, calculations and
computational diagnostics were developed with substantial OpenAI Codex assistance. Earlier
nine- and eleven-page versions received model reviews requested from GPT-6 Astra at xhigh
effort. Those reports are preserved with their exact PDF hashes. The order-three minimal-
ity argument was subsequently examined as a separate supplement. Any assessment of the
final manuscript is identified by its exact PDF hash in the accompanying record. Reviewer
context is reused; the model family has participated in the wider programme, and statistical
independence, certified context isolation and independently observed runtime identity are not
claimed. No human peer review, formal proof-assistant verification or editorial acceptance is
implied.
References
[1] M. Christandl, V. Lysikov and J. Zuiddam, W eighted slice rank and a minimax correspon-
dence to Strassen ’s spectra, J. Math. Pures Appl. 172 (2023), 299–329. V ersions assessed:
arXiv:2012.14412v3 (19 April 2023), Theorem 60 on p. 26; and the final journal version ,
Theorem 60 on p. 327. doi:10.1016/j.matpur.2023.02.006.
[2] H. Derksen, The G-stable rank for tensors and the cap set problem , Algebra Number
Theory 16 (2022), 1071–1097. arXiv:2002.08435. doi:10.2140/ant.2022.16.1071.
[3] M. Christandl, P . V rana and J. Zuiddam,Universal points in the asymptotic spectrum of
tensors, J. Amer. Math. Soc. 36 (2023), 31–79. arXiv:1709.07851. doi:10.1090/jams/996.
[4] M. W alter, B. Doran, D. Gross and M. Christandl, Entanglement polytopes: Multi-
particle entanglement from single-particle information , Science 340 (2013), 1205–1208.
arXiv:1208.0365. doi:10.1126/science.1232957.
[5] W. Dür, G. Vidal and J. I. Cirac, Three qubits can be entangled in two inequiva-
lent ways , Phys. Rev. A 62 (2000), 062314, Sections II–III. arXiv:quant-ph/0005115v2.
doi:10.1103/PhysRevA.62.062314.
[6] E. Hillion and O. Johnson, A proof of the Shepp–Olkin entropy concavity conjecture ,
Bernoulli 23 (2017), 3638–3649. arXiv:1503.01570. doi:10.3150/16-BEJ860.
11
