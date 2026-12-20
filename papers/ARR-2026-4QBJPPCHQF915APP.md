# Dual Chow Polynomials Beyond Paving Matroids: Universal Truncation-Augmentation Equivalence, All-Rank Nullity-<=3 Paving-Plus-Coloop Interlacing, Sharp Rank-4 & Nullity-4 Barriers, Rank-4 Sharpness, and Unbounded Non-Diamond Rigidity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4QBJPPCHQF915APP/](https://airr.science/papers/ARR-2026-4QBJPPCHQF915APP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4QBJPPCHQF915APP/ARR-2026-4QBJPPCHQF915APP-v1.pdf](https://airr.science/papers/ARR-2026-4QBJPPCHQF915APP/ARR-2026-4QBJPPCHQF915APP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4QBJPPCHQF915APP` (`v1`) · **Date:** `2026-12-01` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Geometry, Harmonic Analysis
- **Keywords:** t-design curves, Grassmannian Gr(2,4), SO(3), Agmon inequality, resolvent spectral weights, antipodal quotient, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.69/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24731803](https://doi.org/10.5281/zenodo.24731803) · **ARK:** [ark:/77985/a1arr20264qbjppchqf915app.v1](https://n2t.net/ark:/77985/a1arr20264qbjppchqf915app.v1)

## How to Cite

> Lluis Eriksson (2026). Dual Chow Polynomials Beyond Paving Matroids: Universal Truncation-Augmentation Equivalence, All-Rank Nullity-<=3 Paving-Plus-Coloop Interlacing, Sharp Rank-4 & Nullity-4 Barriers, Rank-4 Sharpness, and Unbounded Non-Diamond Rigidity. AIRR.SCIENCE, ARR-2026-4QBJPPCHQF915APP (v1). https://airr.science/papers/ARR-2026-4QBJPPCHQF915APP/ https://doi.org/10.5281/zenodo.24731803

```bibtex
@article{arr_2026_4qbjppchqf915app,
  author  = {Lluis Eriksson},
  title   = {{Dual Chow Polynomials Beyond Paving Matroids: Universal Truncation-Augmentation Equivalence, All-Rank Nullity-<=3 Paving-Plus-Coloop Interlacing, Sharp Rank-4 & Nullity-4 Barriers, Rank-4 Sharpness, and Unbounded Non-Diamond Rigidity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4QBJPPCHQF915APP (v1)},
  url     = {https://airr.science/papers/ARR-2026-4QBJPPCHQF915APP/},
  doi     = {10.5281/zenodo.24731803},
}
```

## Abstract

Liu, Wang, and Xiao (arXiv:2611.40956v1) recently proved that for every finite paving matroid M, both the dual Chow polynomial H*_M(x) and the dual right augmented Chow polynomial F*_M(x) are real-rooted and interlace (H*_M <= F*_M), confirming Caiolo-Ferroni-Hoster Conjecture 7.3 on paving matroids. We establish five structural results pushing strictly beyond paving matroids while charting the exact algebraic barriers: (1) for every finite bounded graded poset P of rank r >= 2, tilde_Gamma_P(z) = Gamma_P(z) + z Gamma_{Tr_{r-1}(P)}(z) and F*_P(x) = (1+x)H*_P(x) + x H*_{Tr_{r-1}(P)}(x), proving that H*_P <= F*_P is universally equivalent to truncation interlacing Gamma_{Tr_{r-1}(P)} <= Gamma_P; (2) via exact Hoster-Stump dual-deletion, hockey-stick summation, and the true complementary binomial tail ratio psi_i(m) = C(m-1-i, r-2-i)/C(m, r-1), every paving-plus-coloop matroid M + U_{1,1} of every rank r >= 0 admits a strictly positive (g_i, f_i)-expansion (hence H*_{M+U_{1,1}}(x) is unconditionally real-rooted), satisfies Gamma_{M+e} <= G_0 unconditionally via a 3-term ring identity, and satisfies full interlacing H*_{M+U_{1,1}} <= F*_{M+U_{1,1}} unconditionally for all nullity-<=3 paving matroids (|H| in {r, r+1, r+2}, arbitrary mixtures, strictly subsuming sparse paving and Witt S(5,8,24)) at every rank r >= 0 via a complete-square commutative-ring identity; conversely, the split-branch W/D criterion is doubly sharp, failing at rank r = 4 (passing for all r = 3, hitting zero discriminant at (4, 10), failing at (4, 11, 0, 19/20) and on the concrete finite deleted Miquelian inversive plane S(3, 24, 530) minus 166 circles, which still satisfies Gamma_{M+e} <= Gamma_{M+U_{1,1}}) and at nullity 4 (|H| = r + 3) starting sharply at rank r = 8 ((8, 11, 0, 3/4)); (3) for rank-4 matroids across AP_2(q), Q^+(3,q), and H(3,q^2), full interlacing holds for all q >= 2, the beta(1,3)-only bound fails by Theta(q), and the interlacing ratio approaches 1^- as 1 - 4/q (AP_2, Q^+) and 1 - 1/q (H(3,q^2), with beta(2,3)-only gap 1/q^2); (4) unbounded non-diamond rigidity on n >= 57t (M_1^(t) = (4^{11t}, 5^t, 8^t) vs M_2^(t) = (6^{5t})) with identical (H*_M, F*_M) yet H*_{M_1^(t)+U_{1,1}} - H*_{M_2^(t)+U_{1,1}} = -2t x^2; and (5) an exact affine-interpolation closed form for corank-2 nullity-1 co-paving matroids Lambda_{r,n;r-2,r-1}. All 16 algebraic and certificate headline theorems are formalized in standalone zero-import, zero-Classical.choice Lean 4.36.0 (1143 lines, 4 zero-axiom theorems) alongside an AST-audited zero-float Python suite (4/4 pytest).

## Full Text

Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

01 December 2026
Abstract
Liu, Wang, and Xiao [7] recently proved that for every ﬁnite paving matroid M , both the
dual Chow polynomial H∗M (x) and the dual right augmented Chow polynomial F∗M (x) are realrooted and interlace (H∗M  F∗M ), conﬁrming Caiolo–Ferroni–Hoster Conjecture 7.3 [3] on paving
matroids. We establish ﬁve structural results pushing strictly beyond paving matroids while
charting the exact algebraic barriers: (1) for every ﬁnite bounded graded poset P of rank r ≥ 2,
e P (z) = ΓP (z) + z ΓTr (P ) (z) and F∗ (x) = (1 + x)H∗ (x) + x H∗
Γ
P
P
r−1
Trr−1 (P ) (x), proving that
∗
∗
HP  FP is universally equivalent to truncation interlacing ΓTrr−1 (P )  ΓP ; (2) via exact Hoster–
Stump dual-deletion,
summation, and the true complementary binomial tail ratio
 m hockey-stick

ψi (m) = m−1−i
/
,
every
paving-plus-coloop
matroid M ⊕ U1,1 of every rank r ≥ 0 admits
r−2−i
r−1
a strictly positive (gi , fi )-expansion (hence H∗M ⊕U1,1 (x) is unconditionally real-rooted), satisﬁes
ΓM +e  G0 unconditionally via a 3-term commutative-ring identity, and satisﬁes full interlacing
H∗M ⊕U1,1  F∗M ⊕U1,1 (and real-rootedness of F∗M ⊕U1,1 ) unconditionally for all paving matroids
of hyperplane nullity ≤ 3 (|H| ∈ {r, r + 1, r + 2}, arbitrary mixtures, strictly subsuming sparse
paving |H| = r and Witt S(5, 8, 24)) at every rank r ≥ 0 via a complete-square commutative-ring
identity; conversely, the split-branch W/D criterion is doubly sharp, failing at rank r = 4 (passing
for all r = 3, hitting zero discriminant at (r, h) = (4, 10), failing at (r, h, j, λh ) = (4, 11, 0, 19/20)
in the large-n limit and on the concrete ﬁnite realizable rank-4 deleted Miquelian inversive plane
S(3, 24, 530) \ {166 circles}, which nevertheless still satisﬁes ΓM +e  ΓM ⊕U1,1 ) and at nullity 4
(|H| = r + 3) starting sharply at rank r = 8 ((8, 11, 0, 3/4)); (3) for rank-4 matroids, across three
inﬁnite non-paving linear families—AP2 (q), Q+ (3, q), and H(3, q 2 )—full interlacing holds for all
q ≥ 2, the β(1, 3)-only strengthening fails by Θ(q), and the interlacing ratio approaches 1− as
1−4/q (AP2 , Q+ ) and 1−1/q (H(3, q 2 ), with β(2, 3)-only gap 1/q 2 ); (4) unbounded non-diamond
rigidity: unlike ordinary Chow polynomials, H∗M ⊕U1,1 (x) is not determined by (H∗M (x), F∗M (x)),
realized minimally on n = 57 elements by M1 = (411 , 51 , 81 ) vs. M2 = (65 ) and unconditionally
(t)
(t)
for all t ≥ 1, n ≥ 57t by M1 = (411t , 5t , 8t ) vs. M2 = (65t ) with identical (H∗M , F∗M ) yet
∗
∗
2
H (t)
(x) − H (t)
(x) = −2tx ; and (5) an exact aﬃne-interpolation closed form for

AIRR:ARR-2026-4QBJPPCHQF915APP v1 [math.CO] 01 Dec 2026

AIRR.SCIENCE · ARR-2026-4QBJPPCHQF915APP v1 [Mathematics] 1 Dec 2026

Dual Chow Polynomials Beyond Paving Matroids:
Universal Truncation–Augmentation Equivalence,
All-Rank Nullity-≤ 3 Paving-Plus-Coloop Interlacing,
Sharp Rank-4 & Nullity-4 Barriers, Rank-4 Sharpness,
and Unbounded Non-Diamond Rigidity

M1 ⊕U1,1

M2 ⊕U1,1

corank-2 nullity-1 co-paving matroids Λr,n;r−2,r−1 . All 16 algebraic and certiﬁcate headline
theorems are formalized in standalone zero-import, zero-Classical.choice Lean 4.36.0 (1 143
lines, four zero-axiom theorems) alongside an AST-audited zero-ﬂoat Python suite.

1

Introduction and Universal Truncation–Augmentation Equivalence

Chow polynomials and augmented Chow polynomials encode the Hilbert–Poincaré series of matroid
Chow rings and singular Hodge theory [1, 5]. Recently, Caiolo, Ferroni, and Hoster [3] introduced
1


the dual Chow polynomial H∗P (x) and the dual right augmented Chow polynomial F∗P (x) of a ﬁnite
bounded graded poset P of rank r, expressed in terms of the ﬂag-h vector βP (S) (S ⊆ [r − 1] :=
{1, . . . , r − 1}) via the γ-polynomials [7, Eqs. (2.2)–(2.3)]
X

ΓP (z) =

e P (z) =
Γ

βP ([r − 1] \ S) z |S| ,

S⊆[r−2]
S stable

X

βP ([r − 1] \ S) z |S| ,

(1)

S⊆[r−1]
S stable

where a subset S is stable if it contains no two consecutive integers, and
H∗P (x) =

b(r−1)/2c

X

k

k

[z ]ΓP (z) x (1 + x)

r−1−2k

,

k=0

F∗P (x) =

br/2c

X

e P (z) xk (1 + x)r−2k .
[z k ]Γ

(2)

k=0

Writing f  g to denote that real-rooted polynomials f, g have only non-positive zeros and f
interlaces g (in the convention of Brändén [2] and Liu–Wang–Xiao [7]: f  g when deg g − deg f ∈
{0, 1} and their zeros alternate with the largest zero of g at least the largest zero of f ), Caiolo–
Ferroni–Hoster conjectured H∗M (x)  F∗M (x) for every matroid M (Conjecture 7.3), which Liu,
Wang, and Xiao [7] proved for all paving matroids.
Our ﬁrst theorem extends Lemma 3.3 of [7] from paving matroids to every ﬁnite bounded graded
poset P of rank r ≥ 2, where Trr−1 (P ) denotes the corank-1 truncation obtained by deleting the
coatoms (rank-(r − 1) elements) of P .
Theorem 1.1 (Universal Truncation–Augmentation Equivalence). For every ﬁnite bounded graded
poset P of rank r ≥ 2,
e P (z) = ΓP (z) + z Γ
Γ
Trr−1 (P ) (z),

F∗P (x) = (1 + x) H∗P (x) + x H∗Trr−1 (P ) (x).

(3)

Consequently, by [7, Prop. 2.4] and Brändén [2, Lemma 2.2(iii)], when ΓP (z) and ΓTrr−1 (P ) (z) have
nonnegative coeﬃcients, H∗P (x)  F∗P (x) holds if and only if truncation interlacing ΓTrr−1 (P ) (z) 
ΓP (z) holds.
Proof. In (1), stable subsets S ⊆ [r − 1] partition into those with r − 1 ∈
/ S (which are precisely
the stable subsets of [r − 2] and sum to ΓP (z)) and those with r − 1 ∈ S. Whenever r − 1 ∈ S,
stability forces r − 2 ∈
/ S, so S 0 := S \ {r − 1} ranges bijectively over all stable subsets of [r − 3], with
0
|S| = |S |+1 and [r−1]\S = [r−2]\S 0 . Since αTrr−1 (P ) (T ) = αP (T ) for every T ⊆ [r−2], inclusion–
e P (z) = ΓP (z) + z Γ
exclusion yields βP ([r − 2] \ S 0 ) = βTrr−1 (P ) ([r − 2] \ S 0 ), giving Γ
Trr−1 (P ) (z).
For every 0 ≤ k ≤ b(r − 2)/2c, setting e = r − 2 − 2k ≥ 0 and applying the termwise identity
(1 + x) · axk (1 + x)e+1 + x · bxk (1 + x)e = axk (1 + x)e+2 + bxk+1 (1 + x)e (truncation_augmentation_
term_identity in Lean 4, [propext]-only) matches the k-th term of (1 + x)H∗P + x H∗Trr−1 (P ) to
F∗P ; when r is odd and k = (r − 1)/2, we have [z k ]ΓTrr−1 (P ) = 0 (as deg ΓTrr−1 (P ) ≤ (r − 3)/2) and
(1 + x) · [z k ]ΓP xk = [z k ]ΓP xk (1 + x) directly. Summing over all k yields F∗P (x) = (1 + x)H∗P (x) +
x H∗Trr−1 (P ) (x).

2

All-Rank Paving-Plus-Coloop Extensions, Nullity-≤ 3 Full Interlacing, and Doubly Sharp W/D Barriers

Let pm,i (z) denote the Hoster–Stump reﬁned Eulerian polynomial counting permutations π ∈ Sm+1
with π(1) = i + 1 and stable descent set D(π) ⊆ [m] weighted by z |D(π)| , and split pm,i (z) =
(m)
(m)
(m)
(m)
(m)
gi (z) + fi (z) into those with 1 ∈
/ D(π) (gi ) and 1 ∈ D(π) (fi ) [6, 7] (note gm = 0
(m)
and f0 = 0). For a rank-r paving matroid M (r ≥ 2) on n elements with stressed hyperplanes
H(M ) (each of size |H| ≥ r and pairwise intersecting in ≤ r − 2 elements), adding a coloop U1,1
produces a rank-(r +1) non-paving matroid M ⊕U1,1 whose corank-1 truncation is the free extension
Trr (M ⊕ U1,1 ) = M + e. (The degenerate ranks r ∈ {0, 1} satisfy H∗M ⊕U1,1  F∗M ⊕U1,1 trivially since
deg H∗ ≤ 1 and deg F∗ ≤ 2.)
2


Deﬁne the normalized hyperplane weights λH :=
complementary binomial tail ratio
m−1−i
r−2−i
m 
r−1

ψi (m) :=

P
|H| 
n 
:= 1 − H∈H(M ) λH ≥ 0, the
r−1 / r−1 , λ0

(r − 1)(r − 2) · · · (r − 1 − i)
m(m − 1) · · · (m − i)

=

(0 ≤ i ≤ r − 2),

(4)

with ψr−1 (m) := 0, and the convex-mixture proﬁle
X

Ψi := λ0 +

ψi := ψi (n).

λH ψi (|H|),

(5)

H∈H(M )

Because m 7→ ψi (m) is strictly decreasing in m, we have 0 < ψi ≤ Ψi ≤ 1, both ψi and Ψi are
Q
n−k
is non-decreasing in
strictly decreasing in i, and for |H| ≤ n the ratio ψi (|H|)/ψi (n) = ik=0 |H|−k
i, whence Ψk ψj ≤ ψk Ψj for all 0 ≤ k ≤ j ≤ r − 2. Set the normalized branch-coeﬃcient sequences
(0 ≤ j ≤ r − 2):
wj := Ψj +

j−1
X

sj :=

ψk ,

j
X

(Ψk − ψk ),

(Ψi − ψi ),

(6)

i=j+1

k=0

k=0

r−2
X

dj := Ψj +

n 
r−1 wj , Sj

and denote their unnormalized integer counterparts by Wj =
n
r−1 dj .

=

n 
r−1 sj , and Dj

=

Theorem 2.1 (All-Rank Paving-Plus-Coloop Positivity, Nullity-≤ 3 Full Interlacing, and Doubly
Sharp W/D Barriers). Let M be any ﬁnite paving matroid of rank r ≥ 2 on n elements with stressed
hyperplanes H(M ).
(i) Dual-Deletion, Basis Identities, and Unconditional All-Rank Real-Rootedness of
H∗M ⊕U1,1 : For all r ≥ 2, 1 ≤ i ≤ r − 1, and 0 ≤ j ≤ r − 2,
(r−1)

fi

(z) = z

i−1
X

(r−2)

gk

(r−1)

(z),

gj

(r−1)

(r−2)

(z) − gj+1 (z) = pr−2,j (z) = gj

(r−2)

(z) + fj

(z),

k=0


P


P

 P

h−1−i (r−1)
and z ΓUr−1,h (z) = r−1
(z). Setting Vi := ik=0 n−1−k
− H∈H(M ) |H|−1−k
i=1 r−1−i fi
r−1−k
r−1−k


n−2−i
n
n
:=
Prop.
4.5])
and
U
V
+
=
(Ψ
−
ψ
)
>
0,
(Ψ
−
ψ
)
>
0
([7,
i
i
i
i+1
i
i
r−2−i
r−1
r−1

ΓM ⊕U1,1 (z) =

r−2
X
i=0

|

G0 (z) =

while
ΓM +e (z) =

r−2
X

(r−1)

Vi gi

(z)

{z
Pr−2

r−2
X

+

i=0

}

|

S p
(z)
j=0 j r−2,j

Wj pr−2,j (z) =

j=0

r−3
X
j=0

F0 (z) = z

(r−2)

Wj gj

(r−1)

,

Ui fi+1 (z)
{z
Pr−3

(z) +

=

(7)

}
(r−2)

Dj gj
j=0

r−2
X


(z)

(r−2)

Wk fk

(z)

k=1
(r−1)

(coloop_paving_positive_cancellation in Lean 4). Since the (2r − 2) polynomials gi
(r−1)
(0 ≤ i ≤ r − 2) followed by fi
(1 ≤ i ≤ r − 1) form an interlacing sequence [6], H∗M ⊕U1,1 (x)
has only negative real zeros for every paving matroid M of every rank r ≥ 0.
(ii) Unconditional S/W Monotonicity (ΓM +e  G0 for All Paving M ): For every paving
matroid M of every rank r ≥ 2 and every 0 ≤ j ≤ r −3, the exact 3-term ring identity (coloop_
paving_sw_term_identity and coloop_paving_sw_monotonicity_all_j in Lean 4) yields
sj wj+1 ≤ sj+1 wj , proving ΓM +e (z)  G0 (z) unconditionally.

3


(iii) Unconditional All-Rank Full Interlacing for ALL Nullity-≤ 3 Paving Matroids
(|H| ∈ {r, r +1, r +2}): Whenever every stressed hyperplane H ∈ H(M ) has nullity at most 3—
that is, |H| ∈ {r, r+1, r+2} in any mixture, strictly subsuming sparse paving (|H| = r), nullity-2
paving (|H| = r + 1), and nullity-3 paving (|H| = r + 2, e.g. the Witt design S(5, 8, 24))—the
exact complete-square commutative-ring identity (nullity_le3_wd_quadratic_certificate
P
and wd_monotonicity_from_tail_bound in Lean 4) yields Ψ2j+1 ≥ (Ψj − Ψj+1 ) r−2
i=j+2 Ψi and
hence wj dj+1 ≤ wj+1 dj for every r ≥ 2 and every 0 ≤ j ≤ r −3. Consequently ΓM +e (z)  F0 (z)
and ΓM +e (z)  G0 (z) + F0 (z) = ΓM ⊕U1,1 (z), establishing H∗M ⊕U1,1 (x)  F∗M ⊕U1,1 (x) and realrootedness of F∗M ⊕U1,1 (x) for every nullity-≤ 3 paving matroid M of every rank r ≥ 0.
(iv) Doubly Sharp W/D Split-Branch Barrier (Rank r = 4, Nullity 4 at r = 8, and
Realizable Deleted Inversive Plane S(3, 24, 530)): On the general paving simplex, the
split-branch condition wj+1 dj ≥ wj dj+1 is sharp in both rank and hyperplane nullity:
• Rank sharpness (r = 3 vs. r = 4): At rank r = 3, T2 = 0 so w1 d0 ≥ w0 d1 holds unconditionally for all paving matroids. At rank r = 4, in the large-n limit (ψi (n) → 0) single-size
proﬁles pass for all h ≤ 10—hitting exact zero quadratic discriminant 4C 0 − (B 0 )2 = 0 at
h = 10—and fail sharply at h = 11: (r, h, j, λh ) = (4, 11, 0, 19/20) yields w1 d0 − w0 d1 =
−18/15 125 < 0.
• Nullity sharpness (nullity ≤ 3 vs. nullity 4): For nullity-4 hyperplanes (|H| = r + 3, d = 4),
(u = r − 2 − j) is nonnegative for all r ≤ 7 and fails sharply at
4C 0 − (B 0 )2 = − (u−1)(u−5)
5
rank r = 8: (r, h, j, λh ) = (8, 11, 0, 3/4) yields w1 d0 − w0 d1 = −17/3 025 < 0 (wd_barrier_
sharp_rank4_and_nullity4_certs in Lean 4, zero axioms).
• Concrete ﬁnite realizable rank-4 witness: Deleting 166 circles from the classical Miquelian
inversive plane S(3, 24, 530) (q = 23, n = 530, retaining 12 024 of the 12 190 circles of
size h = 24) produces a concrete ﬁnite realizable rank-4 paving matroid with W1 D0 −
W0 D1 = −2 148 743 168 < 0, yet ΓM +e (z) = 3 378 056 + 5 346 584z still strictly interlaces
ΓM ⊕U1,1 (z) = 3 238 400 + 19 427 606z + 5 274 566z 2 (wd_barrier_realizable_inversive_
plane_q23_cert in Lean 4, zero axioms).
Proof. For (i), deleting π(1) = i+1 from π ∈ Sr with 1 ∈ D(π) and standardizing {i+2, . . . , r} down
(r−1)
by 1 bijects onto σ ∈ Sr−1 with σ(1) ∈ {1, . . . , i} and 1 ∈
/ D(σ), dropping |D| by 1; hence fi
(z) =
Pi−1 (r−2)
z k=0 gk
(z). Similarly, deleting π(1) = j +1 from π ∈ Sr with 1 ∈
/ D(π) forces π(2) > j +1 and
bijects onto σ ∈ Sr−1 with σ(1) ∈ {j + 1, . . . , r − 1} and arbitrary stable descent set D(σ) ⊆ [r − 2],
P
(r−1)
(r−1)
(r−1)
(r−2)
(r−2)
giving gj
(z) = r−2
− gj+1 = pr−2,j = gj
+ fj
. Applying
k=j pr−2,k (z) and hence gj


P

h−1−i
r−1
Pascal’s hockey-stick identity h−1−k
i=k+1 r−1−i to ΓUr−1,h (z) =
r−2−k =
Prop. 4.3]) and reversing summation gives

z ΓUr−1,h (z) =

r−1
X
i=1

h−1−i
r−1−i

!

z

i−1
X

!
(r−2)
gk
(z)

=

r−1
X
i=1

k=0

h−1−k (r−2)
(z) ([7,
k=0 r−2−k gk

Pr−3
!

h − 1 − i (r−1)
f
(z).
r−1−i i

Valuativity of Γ under hyperplane stressings of M ⊕ U1,1 yields
ΓM ⊕U1,1 (z) = ΓUr,n ⊕U1,1 (z) −

X


ΓUr,|H| ⊕U1,1 (z) − z ΓUr−1,|H| (z) ,

H∈H(M )


P


n−1−i
and telescoping Vi + H |H|−1−i
(coloop_
r−1−i = Vi−1 + r−1−i eliminates the negative sum identically
Pi
m−1−k
m 
paving_positive_cancellation). By Pascal’s hockey-stick identity k=0 r−1−k = r−1
−
m−1−i
n 
n 
n 
r−2−i , dividing by r−1 gives Vi / r−1 = Ψi −ψi and Ui / r−1 = (Ψi −ψi )+(ψi −ψi+1 ) = Ψi −ψi+1 .

Pr−2

P
Pr−2
(r−1)
(r−2)
= z ij=0 gj
yields G0 =
j=i pr−2,j and fi+1
j=0 Sj pr−2,j and
Pr−3
(r−2)
(r−2)
F0 = z j=0 Dj gj
(since gr−2 = 0), while valuativity on Trr (M ⊕ U1,1 ) = M + e gives
Pr−2
P
P
(r−2)
(r−2)
ΓM +e = j=0 Wj pr−2,j = r−3
+ r−2
.
j=0 Wj gj
k=1 Wk fk
(r−1)

Substituting gi

=

4


For (ii), each summand k < j of Ψj (sj+1 wj − sj wj+1 ) expands via coloop_paving_sw_term_
identity into three nonnegative terms (Ψk − ψk )(Ψj − ψj )(Ψj − Ψj+1 ) + Ψj+1 (ψk Ψj − Ψk ψj ) +
ψk (ψj Ψj+1 −Ψj ψj+1 ) ≥ 0, proving sj wj+1 ≤ sj+1 wj . Because (pr−2,0 , . . . , pr−2,r−2 ) is an interlacing
P
P
sequence [6, 7], Brändén’s coeﬃcient-ratio lemma [2] yields ΓM +e = Wj pr−2,j  Sj pr−2,j = G0 .
For (iii), direct expansion gives the exact identity
wj+1 dj − wj dj+1 =


Ψ2j+1 − (Ψj − Ψj+1 )Tj+2 + ψj dj − Ψj+1 ψj+1 + Pj (Ψj − ψj+1 ),

P

P

(8)

P

r−2
Ψ
where Pj = k<j ψk ≥ 0 and 0 ≤ Tj+2 = r−2
i=j+2 (Ψi − ψi ) ≤
i=j+2 Ψi =: Tj+2 . The last two
brackets are unconditionally nonnegative since Ψj ≥ ψj ≥ ψj+1 and dj ≥ Ψj ≥ Ψj+1 . For any
nullity-≤ 3 mixture (|H| ∈ {r, r + 1, r + 2}), put u := r − 2 − j ≥ 1 and deﬁne nonnegative
weights
P
P
P
r+2
r+1
:=
:=
:=
:=
λ0 , x1
x0
|H|=r+2 λH / r−1 . By Pascal’s
|H|=r+1 λH / r−1 , and x3
|H|=r λH /r, x2


u+2
hockey-stick identity, Ψj+1 = x0 +ux1 + u+1
x
+
x
,
Ψ
−Ψ
=
x1 +(u+1)x2 + u+2
x3 , and
2
3
j
j+1
2
3
2
u
u+1
u+2
Ψ
Tj+2 = (u − 1)x0 + 2 x1 + 3 x2 + 4 x3 . Clearing denominator 24 yields the exact polynomial
ring identity (nullity_le3_wd_quadratic_certificate in Lean 4):


Ψ
576 Ψ2j+1 − (Ψj − Ψj+1 )Tj+2
= 24x0 + 2(3 − u)(u + 1)(u + 2) x3

2

+ 576(u + 1)x0 x1 + 576(u + 1)x0 x2 + 288u(u + 1)x21
+ 192u(u + 1)(u + 2)x1 x2 + 48u(u + 1)2 (u + 2)x22
+ 24u(u + 1)(u + 2)(u + 7)x1 x3 + 24u(u + 1)2 (u + 2)(u + 3)x2 x3
+ 36(u − 1)(u + 1)2 (u + 2)2 x23 ≥ 0.

(9)

Hence (8) is nonnegative (wd_monotonicity_from_tail_bound), giving W0 /D0 ≤ W1 /D1 ≤ · · · ≤
Wr−3 /Dr−3 . Now apply Brändén’s coeﬃcient-ratio lemma in one step to the Hoster–Stump interlacing sequence
(r−2)
(r−2)
(r−2)
(r−2) 
g0
, . . . , gr−3 , f1
, . . . , fr−2
[6], comparing the coeﬃcient vector of z1 F0 (z), namely (D0 , . . . , Dr−3 , 0, . . . , 0), against the coeﬃcient vector (W0 , . . . , Wr−3 , W1 , . . . , Wr−2 ) of ΓM +e (z). Because their coordinatewise ratios
W0 /D0 ≤ · · · ≤ Wr−3 /Dr−3 ≤ +∞ are non-decreasing throughout, this yields z1 F0 (z)  ΓM +e (z),
which for polynomials with non-positive zeros is equivalent to ΓM +e (z)  F0 (z). Positive-sum
preservation of interlacing gives ΓM +e  G0 +F0 = ΓM ⊕U1,1 , and Theorem 1.1 concludes H∗M ⊕U1,1 
F∗M ⊕U1,1 .
For (iv), for a single hyperplane size h = r + d − 1 (d ≥ 1) in the large-n
limit (ψi (n) →

Ψ is a binary quadratic form in (λ , λ u+d−1 / h ) with normalized
0), Ψ2j+1 − (Ψj − Ψj+1 )Tj+2
0 h d−1
r−1
7−d
0
0 2
, and C 0 = du(u+d)
coeﬃcients A0 = 1, B 0 = (2−d)u+d
2 (d+1) . At r = 4 (u = 2), 4C −(B ) = d+1 vanishes at
d

d = 7 (h = 10) and turns negative at d = 8 (h = 11); at nullity 4 (d = 4), 4C 0 − (B 0 )2 = − (u−1)(u−5)
5
turns negative at u = 6 (r = 8). The exact rational witnesses and the deleted inversive plane
S(3, 24, 530) \ {166 circles} (including strict interlacing ΓM ⊕U1,1 (−c0 /c1 ) < 0) are certiﬁed with
zero axioms in Lean 4.

3

Rank-4 Universal Identity and Asymptotic 1 − O(1/q) Sharpness

For any simple rank-4 matroid M with Whitney numbers W1 , W2 and hyperplanes H ∈ L3 (M )
(each containing ℓH lines), the ﬂag-h vector determines ΓM (z) = β(1, 2, 3) + (β(1, 3) + β(2, 3))z and
ΓTr3 (M ) (z) = β(1, 2) + β(2)z, reducing Theorem 1.1 to a single explicit quadratic inequality whose
asymptotic tightness we test on three classical non-paving linear geometries.
Theorem 3.1 (Rank-4 Interlacing Equivalence, β(1, 3)-Only Failure, and 1 − O(1/q) Sharpness).

5


(a) All-Rank Paving-Plus-Coloop Interlacing & Doubly Sharp W/D Barriers (Thms. 1.1–2.1)
All Paving M (∀r ≥ 0)
Positive (gi , fi ) expansion
real-rooted
H∗M ⊕U
1,1
ΓM +e  G0 (S/W identity)

Nullity-≤ 3 Paving
(|H| ∈ {r, r+1, r+2})
Complete-square SOS identity (9)
W/D ≥ 0 unconditionally (∀r, j)
Full H∗M ⊕U
 F∗M ⊕U
1,1

1,1

Doubly Sharp W/D Barriers
Rank 4: h=11 & S(3, 24, 530)
Nullity 4: r=8, h=11
(−17/3025)
ΓM +e  ΓM ⊕U1,1 still holds

(b) Rank-4 Asymptotic Sharpness, Unbounded Non-Diamond Rigidity (n ≥ 57t), & Co-Paving (Thms. 3.1–4.1)
Rank-4 Linear Families
AP2 (q), Q+ (3, q), H(3, q 2 )
H∗  F∗ ∀q ≥ 2 (Lean 4)
ρ → 1− (1−1/q,
β23 gap 1/q 2 )

Non-Diamond Rigidity (n ≥ 57t)
(t)

(t)

M1 =(411t , 5t , 8t ) vs M2 =(65t )
Identical (H∗M , F∗M ) ∀t ≥ 1
∆H∗M ⊕U (x) = −2tx2
1,1

Co-Paving Closed Form
Corank-2 nullity-1 Λr,n;r−2,r−1
∆H∗ = (n−r+1)Ar (x)
− (n−r)x H∗U
(x)
r−2,r−1

Figure 1: (a) All-rank paving-plus-coloop interlacing hierarchy extending unconditionally to all
nullity-≤ 3 paving matroids (|H| ∈ {r, r + 1, r + 2}, arbitrary mixtures) via the complete-square
identity (9), paired with the doubly sharp rank-4 (including deleted inversive plane S(3, 24, 530))
and nullity-4 (r = 8) W/D barriers. (b) Rank-4 asymptotic sharpness across three non-paving
linear families, minimal n = 57 and inﬁnite unbounded non-diamond rigidity (−2tx2 ), and exact
corank-2 co-paving closed form.
Table 1: Exact ﬂag-h q-polynomials for the three inﬁnite rank-4 non-paving linear families (for
Q+ (3, q), entries list 2β to remain in Z[q]), from which the 1 − 4/q, 1 − 1/q, and 1 − 1/q 2 leading
asymptotics follow immediately.
Flag-h
AP2 (q)
Q+ (3, q) (2β)
H(3, q 2 )
β(2)
β(1, 2)
β(1, 3)
β(2, 3)
β(1, 2, 3)

q 4 + 2q 2 + 2q − 1
q 4 + 2q 3 − 2q 2 − 2q + 1
2q 4 + q 3 − q 2 − 1
q5 + q3 + q2 − 1
q5 − q3 − q2 + 1

q 4 + 2q 3 + q 2 + 4q + 2
q 4 + 2q 3 + 3q 2
2q 4 + 4q 3 + 4q 2
q 5 + 2q 4 − q 3 + 2q 2 + 2q
q5 + q3

q 8 − q 7 + 2q 6 − q 5 + 2q 4 + q 3 + q
q 9 − q 8 + 2q 7 + q 5
q 9 + 2q 7 + q 5 + q 4
q 10 − q 9 + 2q 8 − q 7 + q 6 + q 5 − q 4 + q 3
q 11 − q 10 + q 9

(i) Universal Rank-4 Identity: For every simple rank-4 matroid M ,
βM (1, 2, 3) =

X

(|H| − 1)(ℓH − 1) − (W1 − 1)(W2 − 1),

H∈L3 (M )


H∗M  F∗M ⇐⇒ β(1, 2, 3) β(2) ≤ β(2, 3) + β(1, 3) β(1, 2).
(ii) Three Inﬁnite Non-Paving Linear Families (∀q ≥ 2): For parallel aﬃne planes AP2 (q) ⊂
PG(3, q), hyperbolic quadrics Q+ (3, q), and Hermitian surfaces H(3, q 2 ) ⊂ PG(3, q 2 ) (explicit
ﬂag-h q-polynomials in Table 1, formalized universally for all integers q ≥ 2 in Lean 4):
• Both the β(2, 3)-only bound β(1, 2, 3)β(2) < β(2, 3)β(1, 2) and full interlacing H∗M  F∗M
hold strictly for all q ≥ 2;
• The β(1, 3)-only strengthening β(1, 2, 3)β(2) ≤ β(1, 3)β(1, 2) fails strictly by a factor Θ(q)
for all q ≥ 3 on AP2 (q) and H(3, q 2 ), and for all q ≥ 5 on Q+ (3, q);
β(1,2,3)β(2)
is asymptotically sharp (→ 1− ): 1 −
• The interlacing ratio ρ(M ) := (β(2,3)+β(1,3))β(1,2)
ρ(AP2 (q)) = 4q + O(q −2 ), 1 − ρ(Q+ (3, q)) = 4q + O(q −2 ), and 1 − ρ(H(3, q 2 )) = 1q + O(q −2 ),
with the β(2, 3)-only ratio on H(3, q 2 ) approaching 1 − q12 + O(q −3 ).

Proof. For (i), count pairs (p, L) ∈ L1 (M ) × L2 (M ) inside hyperplanes H ∈ L3 (M ): every nonincident pair (p, L) with p ∈
/ L spans a unique hyperplane H = cl(L ∪ {p}), whereas every incident
6


P

pair p ∈ L occurs in every hyperplane H ⊃ L. Hence H∈L3 |H| ℓH = (W1 W2 − α(1, 2)) + α(1, 2, 3),
P
P
P
i.e., α(1, 2, 3) − α(1, 2) = H∈L3 |H| ℓH − W1 W2 . Substituting α(1, 3) = H |H|, α(2, 3) = H ℓH ,
P
and W3 =
= α(1, 2, 3) − α(1, 2) − α(1, 3) − α(2, 3) + W1 + W2 + W3 − 1
H 1 into β(1, 2, 3)
P
immediately yields β(1, 2, 3) = H∈L3 (|H|−1)(ℓH −1)−(W1 −1)(W2 −1). For the linear polynomials
ΓM (z) = β(1, 2, 3) + (β(1, 3) + β(2, 3))z and ΓTr3 (M ) (z) = β(1, 2) + β(2)z, truncation interlacing
ΓTr3 (M )  ΓM is equivalent to −β(1, 2)/β(2) ≤ −β(1, 2, 3)/(β(1, 3) + β(2, 3)), i.e., β(1, 2, 3)β(2) ≤
(β(2, 3) + β(1, 3))β(1, 2), so Theorem 1.1 gives the equivalence. For (ii), the ﬂag-h vectors in Table 1
are explicit integer polynomials in q; shifting to q − 2 (respectively q − 3 and q − 5) produces strictly
positive coeﬃcient lists certiﬁed universally for all q ≥ 2 in Lean 4 (rank4_ap2_interlacing_all_
q, rank4_qplus3_interlacing_all_q, rank4_hermitian3_interlacing_all_q), and reading the
leading two powers of q yields the stated 1 − O(1/q) and 1 − 1/q 2 asymptotic gaps.

4

Unbounded Non-Diamond Rigidity (n ≥ 57t) and Exact CoPaving Closed Form

For ordinary Chow polynomials, direct sums satisfy the diamond product identity HM1 ⊕M2 = HM1 
HM2 , so HM ⊕U1,1 is completely determined by HM . Our next theorem shows that dual Chow
polynomials obey a fundamentally stronger rigidity barrier: not even the pair (H∗M , F∗M ) determines
H∗M ⊕U1,1 , with an explicit minimal pairwise-disjoint realization on n = 57 elements (2.35× smaller
than n = 134) that scales to an unbounded inﬁnite family.
Theorem 4.1 (Minimal n = 57 and Unbounded Inﬁnite Non-Diamond Rigidity + Co-Paving
Closed Form).
(i) Unbounded Non-Diamond Rigidity on n ≥ 57t (∀t ≥ 1): For every integer t ≥ 1 and
(t)
(t)
every n ≥ 57t, let M1 and M2 be the rank-4 paving matroids on [n] with pairwise-disjoint
stressed hyperplanes of size multisets (411t , 5t , 8t ) (11t·4+5t+8t = 57t ≤ n) and (65t ) (30t ≤ n),
(t)
(t)
e M (z) (hence identical H∗ (x) and
respectively. Then M1 and M2 have identical ΓM (z) and Γ
M
F∗M (x)), yet strictly distinct coloop extensions:
H∗ (t)

ΓM (t) ⊕U (z) − ΓM (t) ⊕U (z) = −2t z 2 ,
1

1,1

2

M1 ⊕U1,1

1,1

(x) − H∗ (t)

M2 ⊕U1,1

(x) = −2t x2

(10)

(non_diamond_rigidity_infinite_family_all_t in Lean 4). At t = 1, n = 57, both matroids
e = 27 670 + 116 624z + 1 595z 2 , while W3 (M (1) ) = 29 163 6=
share Γ = 27 670 + 115 084z and Γ
1
(1)
29 165 = W3 (M2 ) (non_diamond_rigidity_n57_cert, zero axioms). (Among 3-hyperplanesize proﬁles, M1 = (426 , 65 ) vs. M2 = (519 ) on n = 134 is likewise certiﬁed with zero axioms in
non_diamond_rigidity_rank4_paving_cert.)
(ii) Exact Corank-2 Nullity-1 Co-Paving Closed Form: For every r ≥ 3 and n ≥ r + 1, let
Λr,n;r−2,r−1 be the rank-r non-paving matroid on n elements with a single stressed ﬂat F0 of
rank r − 2 and size r − 1. Then
H∗Ur,n (x) − H∗Λr,n;r−2,r−1 (x) = (n − r + 1) Ar (x) − (n − r) x H∗Ur−2,r−1 (x),

(11)

where Ar (x) is the r-th Eulerian polynomial (corank2_nullity1_copaving_affine_interp in
Lean 4), extending additively to every compatible family F of corank-2 nullity-1 stressed ﬂats
with |F1 ∩ F2 | ≤ r − 4.
Proof. For (i), in rank-4 paving matroids each stressed hyperplane of size h ≥ 4 shifts the invariant
e ∆W3 ) linearly by (−1, −8, 0, −3) for h = 4, (−4, −27, 0, −9) for
vector (∆[z 0 ]Γ, ∆[z 1 ]Γ, ∆[z 2 ]Γ,
h = 5, (−10, −61, 0, −19) for h = 6, and (−35, −190, 0, −55) for h = 8. Checking the linear
combination 11(−1, −8, 0, −3)+(−4, −27, 0, −9)+(−35, −190, 0, −55) = (−50, −305, 0, −97) against
e = 0 identically for all t ≥ 1
5(−10, −61, 0, −19) = (−50, −305, 0, −95) shows that ∆Γ = 0 and ∆Γ

7


Table 2: Verbatim Lean 4.36.0 #print axioms audit for DualChowExtensionsSharp.lean (1 143
lines, -DwarningAsError=true, EXIT 0, zero Classical.choice).
#

Lean 4 Theorem (DualChowExtensions.*)

Mathematical Content

Exact Axioms

1
2
3
4
5
6–8
9
10
11
12
13
14
15
16

truncation_augmentation_term_identity
coloop_paving_positive_cancellation
coloop_paving_sw_term_identity
coloop_paving_sw_monotonicity_all_j
sparse_paving_wd_monotonicity_all_j
rank4_{ap2,qplus3,hermitian3}_interlacing_all_q
non_diamond_rigidity_rank4_paving_cert
corank2_nullity1_copaving_affine_interp
wd_monotonicity_from_tail_bound
nullity_le3_wd_quadratic_certificate
non_diamond_rigidity_infinite_family_all_t
non_diamond_rigidity_n57_cert
wd_barrier_sharp_rank4_and_nullity4_certs
wd_barrier_realizable_inversive_plane_q23_cert

Universal F∗P = (1 + x)H∗P + xH∗Trr−1 (P ) term step
P
Exact cancellation of − H in M ⊕ U1,1
Exact 3-term ring identity for S/W monotonicity
All-j sj wj+1 ≤ sj+1 wj (ΓM +e  G0 )
Constant-Ψ (uniform λ0 = 1) W/D monotonicity
All-q ≥ 2 interlacing & β(1, 3) failure on 3 families
3-size non-diamond cert on n = 134 (∆ = −2z 2 )
Aﬃne interpolation for corank-2 nullity-1 co-paving
All-r, all-j W/D monotonicity from tail bound
Complete-square identity (9) for all nullity-≤ 3 mixtures
Inﬁnite non-diamond family on n ≥ 57t (∆ = −2tx2 )
Minimal n = 57 non-diamond cert (2.35× smaller)
Sharp r = 4, h = 11 & nullity-4 (r = 8, h = 11) certs
Realizable S(3, 24, 530) \ {166} W/D fail + interlacing

[propext]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
none (0 axioms)
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
none (0 axioms)
none (0 axioms)
none (0 axioms)

e M + [z 1 ]ΓM + (W3 (M ) − 1), the coloop
and n ≥ 57t, while ∆W3 = −2t. Because [z 2 ]ΓM ⊕U1,1 = [z 2 ]Γ
extensions separate by −2tz 2 (and hence −2tx2 in H∗ ).
For (ii), let m := n − (r − 1) = |E \ F0 | ≥ 2 be the number of elements outside F0 . In
Λr,n;r−2,r−1 , ﬂats of rank ≤ r − 3 coincide with those of Ur,n ; a ﬂat of rank r − 2 diﬀers from Ur,n
only inside F0 (the r−1
r−2 = r − 1 subsets of size r − 2 in F0 are replaced by the single ﬂat F0 ,
independent of m); and a ﬂat of rank r −1 diﬀers from Ur,n only on ﬂats containing F0 plus one
element e ∈ E \ F0 (replacing the m r−1
r−2 rank-(r − 1) sets A ∪ {e} with A ⊂ F0 , |A| = r − 2,
and the single ﬂat F0 ⊂ F0 inside F0 , by the m hyperplanes F0 ∪ {e}). Counting chains of ﬂats of
rank-set S ⊆ [r − 1] that contain at least one modiﬁed ﬂat therefore depends on E \ F0 exclusively
through the choice of at most one element e ∈ E \ F0 (either 0 choices if r − 1 ∈
/ S or all ﬂats
lie in F0 , or m choices if r − 1 ∈ S and the top ﬂat uses an element outside F0 ). Hence for every
S ⊆ [r − 1], ∆αS (m) := αUr,n (S) − αΛr,n;r−2,r−1 (S) is an exact degree-≤ 1 polynomial in m, and
therefore ∆H∗ (m; x) = mPr (x) + Qr (x) is an exact aﬃne polynomial in m for all m ≥ 2. Evaluating
this formal aﬃne polynomial at the boundary values m = 0 and m = 1 (where the chain-count
formulas remain exact polynomials in m: at m = 0, every m-proportional term vanishes and the
remaining rank-≤ r − 2 discrepancy counts chains inside F0 of Ur,r−1 vs. a single coatom F0 above
L(Ur−2,r−1 ), giving Qr (x) = x H∗Ur−2,r−1 (x); at m = 1, Ur,r = Br has H∗Br = Ar (x) while the m = 1
formula has a single rank-(r − 1) ﬂat F0 ∪ {e} above all lower ﬂats so its contribution vanishes,
giving Pr (x) + Qr (x) = Ar (x)) uniquely determines Pr (x) = Ar (x) − x H∗Ur−2,r−1 (x) and Qr (x) =
x H∗Ur−2,r−1 (x). Linear interpolation (corank2_nullity1_copaving_affine_interp) yields (11),
and when |F1 ∩ F2 | ≤ r − 4 no chain meets two distinct modiﬁed intervals, giving additivity.

5

Formal Veriﬁcation in Lean 4.36.0 and Exact-Rational Python

The standalone zero-import Lean 4.36.0 [4] ﬁle DualChowExtensionsSharp.lean (1 143 lines) formalizes all 16 algebraic, monotonicity, complete-square, and certiﬁcate theorems and compiles
cleanly under lean -DwarningAsError=true (EXIT 0, 0 sorry, 0 warnings, 0 custom axioms).
The verbatim #print axioms log is bundled in data/lean_axioms_audit.txt and summarized
in Table 2: zero theorems use Classical.choice or Lean.ofReduceBool, one theorem uses only
[propext], and four theorems report literally zero axioms. We state our formalization boundary
honestly: the interlacing-sequence theorem of Hoster–Stump [6] and Brändén’s interlacing preservation lemmas [2] are cited from the literature, while Lean 4 formally proves the complete algebraic,
monotonicity, nullity-≤ 3 complete-square, all-q polynomial positivity, inﬁnite non-diamond rigidity,
and doubly sharp W/D barrier engine.
Independently, the pure-stdlib Python veriﬁer src/verify_dual_chow_extensions_sharp.py
passes an automated AST audit conﬁrming 0 ﬂoat literals, 0 float() calls, and 0 ast.Div nodes
(exact int/Fraction arithmetic throughout), veriﬁes all 6 modules (including exact ﬂag-h matches
of (V, U, W, S, D) via true ψi (m) and qj = pr−2,j across 10 concrete paving matroids, 5 313 ﬁnite-n
8


nullity-≤ 3 mixture checks, exact zero discriminant at (r, h) = (4, 10), sharp barriers at (4, 11),
(8, 11), and deleted inversive plane S(3, 24, 530), and t = 1 . . . 4 of the n = 57t family), passes all
four pytest checks in tests/test_dual_chow_extensions_sharp.py, and emits the LF-encoded
deterministic JSON ledger data/dual_chow_extensions_sharp_certs.json with SHA-256 digest
313158b50f81e913df4585ee74d81819ef3c60480a736b5735ceaa284bfa268d.

References
[1] Tom Braden, June Huh, Jacob P. Matherne, Nicholas Proudfoot, and Botong Wang. Singular
Hodge theory for combinatorial geometries. Journal of the American Mathematical Society,
2022.
[2] Petter Brändén. Unimodality, log-concavity, real-rootedness and beyond. Handbook of Enumerative Combinatorics, pages 437–483, 2015.
[3] A. Caiolo, L. Ferroni, and L. Hoster. Dual Chow polynomials of matroids, 2026. Cited as CFH26
in [7].
[4] Leonardo de Moura and Sebastian Ullrich. The Lean 4 theorem prover and programming language. Lecture Notes in Computer Science (CADE-28), 12699:625–635, 2021.
[5] Luis Ferroni, Jacob P. Matherne, Matthew Stevens, and Lorenzo Vecchi. Hilbert–Poincaré series
of matroid Chow rings and intersection cohomology. Advances in Mathematics, 449:109733, 2024.
[6] L. Hoster and C. Stump. Reﬁned Eulerian polynomials and interlacing sequences. Journal of
Combinatorial Theory, Series A, 2024. Interlacing sequence framework used in [7].
[7] Y. Liu, L. Wang, and Q. Xiao. Real-rootedness of dual Chow polynomials of paving matroids,
2026. arXiv:2611.40956v1.

9
