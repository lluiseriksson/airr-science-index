# A sharp circle-root residual barrier and its collapse with one interior zero

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6TQRG7PY6C8JZR2D/](https://airr.science/papers/ARR-2026-6TQRG7PY6C8JZR2D/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6TQRG7PY6C8JZR2D/ARR-2026-6TQRG7PY6C8JZR2D-v2.pdf](https://airr.science/papers/ARR-2026-6TQRG7PY6C8JZR2D/ARR-2026-6TQRG7PY6C8JZR2D-v2.pdf)
- **AIRR Identifier:** `ARR-2026-6TQRG7PY6C8JZR2D` (`v2`) · **Date:** `2026-10-22` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical analysis, Complex analysis, Approximation theory
- **Keywords:** circle-root polynomial residual, Mathieu ground state, residual barrier, interior zero, Schur-type residuals
- **AIRR-RATING-1.4 Screening:** 4.63/10 (5★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24659542](https://doi.org/10.5281/zenodo.24659542) · **ARK:** [ark:/77985/a1arr20266tqrg7py6c8jzr2d.v2](https://n2t.net/ark:/77985/a1arr20266tqrg7py6c8jzr2d.v2)

## How to Cite

> Lluis Eriksson (2026). A sharp circle-root residual barrier and its collapse with one interior zero. AIRR.SCIENCE, ARR-2026-6TQRG7PY6C8JZR2D (v2). https://airr.science/papers/ARR-2026-6TQRG7PY6C8JZR2D/ https://doi.org/10.5281/zenodo.24659542

```bibtex
@article{arr_2026_6tqrg7py6c8jzr2d,
  author  = {Lluis Eriksson},
  title   = {{A sharp circle-root residual barrier and its collapse with one interior zero}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6TQRG7PY6C8JZR2D (v2)},
  url     = {https://airr.science/papers/ARR-2026-6TQRG7PY6C8JZR2D/},
  doi     = {10.5281/zenodo.24659542},
}
```

## Abstract

For degree-n polynomials with all zeros on the unit circle, the least normalized residual ‖P'-λ P‖_H²/‖P‖_H² tends to 1/√8, both for arbitrary complex λ and for the restricted slope λ=P'(0), P(0)=1. We prove the sharp lower limit through the classical Mathieu ground state and give an explicit circle-root family attaining it in every large degree. In contrast, exactly one zero strictly inside the disk, with all remaining zeros on the circle, permits restricted residual O(n^(-1/6)), giving the exact zero-count threshold for collapse. More generally, for each fixed A>0, a fixed number M_A of interior zeros permits O(n^(-A)). Their distance and radial gap from 1 have order n^(-1/3); explicit algebraic parameters in the one-root case, and an implicit-function construction in general, correct both degree rounding and the exact slope. For all disk-root polynomials and arbitrary slope, we also prove a uniform lower bound exp(-C√n) for every C>√((8/3)log17), explicitly exp(-3√n) for n ≥ 10⁴. This refines the known residual method for exterior power sums; the negative answer to Erdos Problem 973 was already known. The optimal disk and one-root decay rates, and small exterior power-sum constructions, remain unresolved.

## Full Text

A sharp circle-root residual barrier
and its collapse with one interior zero
Lluis Eriksson
18 October 2026; revised (version 2) 21 October 2026
Abstract
F or degree-n polynomials with all zeros on the unit circle, the least normalized residual
kP′  λPkH2 /kPkH2 tends to 1/
p
8, both for arbitrary complex λ and for the restricted
slope λ = P′(0), P(0) = 1 . W e prove the sharp lower limit through the classical Mathieu
ground state and give an explicit circle-root family attaining it in every large degree. In
contrast, exactly one zero strictly inside the disk, with all remaining zeros on the circle,
permits restricted residual O(n−1/6), giving the exact zero-count threshold for collapse. More
generally , for each fixed A > 0, a fixed number MA of interior zeros permits O(n−A). Their
distance and radial gap from 1 have ordern−1/3; explicit algebraic parameters in the one-root
case, and an implicit-function construction in general, correct both degree rounding and the
exact slope. F or all disk-root polynomials and arbitrary slope, we also prove a uniform lower
bound exp(Cpn) for every C >
p
(8/3) log 17, explicitly exp(3pn) for n  104. This
refines the known residual method for exterior power sums; the negative answer to Erdős
Problem 973 was already known. The optimal disk and one-root decay rates, and small
exterior power-sum constructions, remain unresolved.
1 Statement and relation to previous work
All logarithms are natural. The measure on the unit circle is normalized to have mass one. Thus
for P(z) = Pn
j=0 ajzj,
kPk2
2 = 1
2π
Z 2π
0
jP(eit)j2 dt =
nX
j=0
jajj2, kPk∞ = max
|z|=1
jP(z)j.
W riteSn for the nonzero polynomials of exact degree n whose zeros are in D, including multi-
plicity and boundary zeros. Define
sn = inf
P ∈Sn
λ∈C
kP′  λPk2
kPk2
.
There is no normalization at the origin in this definition.
Theorem 1. Put C0 =
p
(8/3) log 17. F or every C > C 0 there is NC such that
sn  e−C√n (n  NC). (1)
The fol lowing explicit bound also holds:
sn  e−3√n (n  104). (2)
1

F or comparison, T an, W ang, Huang and Chen [1, Theorem 1.1] considered the restricted
infimum
rn = inf
P ∈Sn
P (0)=1
kP′  P′(0)Pk2
kPk2
and proved rn  exp((1 + o(1))pn log n). F or an individual normalized polynomial we write
ρ(P) = kP′  P′(0)Pk2/kPk2. Theorem 3 identifies the positive limiting residual when every
root lies on the circle. Theorem 11 shows that one interior root suﬀices to make it vanish,
establishing the minimal zero-count threshold. These statements concern the global weighted
boundary norm, including the exact restricted slope.
Convention on squares. Every residual in a theorem statement, including the limit 1/
p
8, is
the unsquared ratio kP′  λPk2/kPk2. The proofs below mostly bound its square, which is a
ratio of two integrals. The passage back is the square root: a limit 1/8 for the squared ratio
gives 1/
p
8, and ρ2 = O(n−1/3) is the same statement as ρ = O(n−1/6).
Since sn  rn, Theorem 1 strengthens that quantitative estimate and allows an arbitrary
scalar slope. Their maximum-point normalization, segment integration and projected Newton
identity are retained here, with attribution. The two changes are a local analytic bound for the
logarithmic derivative and a bounded test polynomial. These remove the logarithmic factor in
the exponent.
Luo, Y ang and Zhu [2, Theorem 1.1] had already proved that exterior power sums cannot
be exponentially small in the degree, answering Erdős Problem 973 negatively . The application
in Section 5 is a quantitative refinement of that established conclusion. No new solution of the
original yes-or-no problem is asserted.
Theorem 2 (Superalgebraic decay). F or every A > 0, there are constants CA, NA such that
rn  CAn−A for every integer n  NA.
The polynomials can be chosen with real coeﬀicients, exactlyMA zeros strictly inside the unit disk,
where MA is independent of n, and al l other zeros on its boundary. The interior zeros approach
1 with distance and radial gap Θ(n−1/3). T ogether with Theorem 1, this implies superalgebraic
decay of both sn, rn, while s1/n
n , r1/n
n ! 1.
The proof in Section 6 fixes the cancellation order and finite integer multiplicities first, then
lets the reciprocal root scale grow as n1/3. It provides no effective bounds on MA, CA, NA
or uniform control as A grows. Section 7 explains why a fixed strict root radius precludes
superalgebraic decay of a single sequence.
Approximation by logarithmic derivatives and finite moment realization have substantial
prior history . Komarov [3] obtains geometric approximation on each fixed subdisk by logarith-
mic derivatives of circle-root polynomials; [ 4] also realizes prescribed initial moments with unit
weights. Those interior estimates do not supply the global weighted boundary norm used here,
with a target slope growing with degree. F or example, 1 + zn approximates zero logarithmi-
cally on subdisks but has restricted residual n/
p
2. The present contribution is the combination
of exact slope, global concentration and correction at every large degree, rather than moment
realization alone.
2 The sharp barrier when every zero is on the circle
Let s◦
n and r◦
n denote the same infima as sn, rn, with every zero required to lie on jzj = 1 .
Theorem 3. The unrestricted and restricted circle-root residuals satisfy
lim
n→∞
s◦
n = lim
n→∞
r◦
n = 1p
8.
2

The lower asymptotic bound also holds in the larger class of self-inversive polynomials. No
finite-degree extremizer is asserted.
Proof. W e first prove the lower bound, allowing an arbitrary complex slope. Rotating the
variable makes this slope real and nonnegative, denoted λ. Self-inversivity permits a constant
phase choice such that
P(eit) = e int/2p(t), p (t) 2 R, p (t + 2π) = ( 1)np(t).
These operations preserve the unrestricted normalized residual. The familiar phase derivative
n/2 for circle-root polynomials appears explicitly in [5, (1.3)–(1.4)]; here we retain the additional
scalar subtraction. Direct differentiation gives
P′  λP = e i(n/2−1)t
(n/2  λ cos t)p  i(p′ + λ sin t p)

.
Integration of the cross term by parts is legitimate because p2 is periodic. Consequently the
squared residual is exactly
R2π
0 [p′2 + (n2/4 + λ2  (n + 1)λ cos t)p2] dt
R2π
0 p2 dt
. (3)
W riteE(L) for the lowest periodic eigenvalue of d2/dt2  L cos t, for L  0. In odd degree, jpj
is periodic in H1 and has the same quadratic-form values as p. Thus in both parities ( 3) is at
least
gn(λ) = n2/4 + λ2 + E((n + 1)λ).
This is a variational lower bound, not an identification of the periodic and antiperiodic spectra.
The change of variables t = 2 x + π gives E(L) = a0(2L)/4, in the standard Mathieu con-
vention d2/dx2 + 2q cos(2x); see [ 7, §28.2]. The use of this ground state in circular variational
problems is classical; compare [6, §VI.A.2]. The fixed-index expansion [ 7, (28.8.1), m = 0 , s = 1 ]
is
a0(q) = 2q + 2pq  1
4 + O(q−1/2), E (L) = L +
p
L/2  1
16 + O(L−1/2).
W e must minimize uniformly over λ, rather than applying this expansion only at a fixed shift.
The variational principle gives E(L)   L and Lipschitz continuity , so gn is continuous and
coercive, with
gn(λ)  (λ  (n + 1)/2)2  (2n + 1)/4.
The trial value λ = n/2 + 1 /4 gives gn = 1 /8 + O(n−1). Every minimizer therefore has the
form n/2 + cn, where cn = O(pn). On this window (n + 1)λ  n2/4 for large n. The displayed
expansion is a statement about the single variable L: there are L0 and C′ with jE(L)  (L +p
L/2  1
16 )j  C′L−1/2 for all L  L0. No further uniformity in λ is therefore needed, and on
the window the remainder is O(n−1). Expanding its square root uniformly on the same window
yields
gn(n/2 + c) = ( c  1/4)2 + 1
8 + O((c2 + 1)/n).
The upper bound on the minimum and absorption of the c2
n/n term imply cn = O(1). Applying
the expansion again proves infλ≥0 gn(λ) = 1 /8 + O(n−1). This supplies the required lower
limit, also for the restricted slope. Since ( 3) is the squared residual, it gives s◦
n, r◦
n  (1/8 
O(n−1))1/2 ! 1/
p
8.
F or the upper bound, write n = 6 m + k, 0  k  5, and for m  3 choose
cm,k = cos tm,k = 1
2 + 2k  1
8m ,
Bt(z) = (1 + z)4(1  2 cos t z + z2),
Pm,k(z) = Btm,k (z)m(1 + z)k.
3

All zeros lie on the circle, Pm,k(0) = 1 , and
P′
m,k(0) = n/2 + 1 /4, P ′
m,k(1)/Pm,k(1) = n/2.
The limiting factor is B∗ = (1 + z)4(1  z + z2). With s = sin 2(θ/2), its squared normalized
modulus is cos6(θ/2) cos2(3θ/2), with a unique maximum at θ = 0 , and its logarithm is 3θ2 +
O(θ4). More explicitly , for the perturbed factor this modulus is
Hc(s) = (1  s)4

1  2s
1  c
2
.
Lemma A.1 in Appendix A derives the position s∗ = (2 c)/3 and the value (1+ c)6/[729(1c)2]
of its secondary maximum, shows that this value is < 1 (indeed < 0.631) for 0  c  3/4, and
gives Hc(s)  e−2s on [0, 1], uniformly for jc  1/2j  1/10. All six parameter sequences
eventually lie in that interval. Hence jPm,k(eiθ)/Pm,k(1)j2  e−2ms on the whole circle. This
supplies the Gaussian domination near zero (where s is comparable to θ2) and an exponentially
small outer tail, uniformly in the six classes.
F orFm,k = P′
m,k/Pm,k  P′
m,k(0), the identity
B′
∗/B∗  3 = 3z(z  1)2
z3 + 1
shows, on putting θ = u/pm, that
Fm,k(eiθ)  ! 1
4 + 3
2 u2, jPm,k(eiθ)/Pm,k(1)j2  !e−3u2
.
Indeed the constant term of Fm,k at 1 is exactly 1/4, its linear term is O(1), and its quadratic
term is 3m/2 + O(1). A fixed zero-free neighborhood gives the local bound C(1 + jθj + mθ2);
after rescaling, a polynomial times a Gaussian dominates. On the outer interval, differentiate
the polynomial product, removing one factor. Uniformly bounded normalized factor derivatives
give an outer squared numerator O(m2q2m−2), for some q < 1. Thus no estimate at a pole of
the logarithmic derivative is required. The ratio of the complete integrals tends to
R
R(1/4 + 3 u2/2)2e−3u2
duR
R e−3u2
du = 1
16  3
4  1
6 + 9
4  1
12 = 1
8 .
This is the limit of the squared residual, so ρ(Pm,k) ! 1/
p
8. Uniformity over the six values
of k covers every suﬀiciently large degree. This proves the upper bound for r◦
n, and s◦
n  r◦
n
completes both limits.
3 A finite residual certificate
W e first give conditions that can be checked at a fixed degree. The asymptotic and explicit
choices will then be elementary .
Lemma 4 (Normalization and separation) . Suppose P 2 Sn, λ 2 C, y > 0, and
kP′  λPk2
kPk2
 e−y,
p
n + 1 e−y  1.
Set
γn = 2 + log(2
p
n + 1), η = y  γn
n . (4)
4

If η > 0, there are numbers v1, . . . , vn and moments mk = n−1 P
j vk
j such that
m1 2 R, m 1  1
2 , Re vj  1
2 , jvjj2  Re vj
η . (5)
They are the reciprocals vj = (1  βj)−1 of the complex displacements from the zeros to a
normalized maximum point.
Proof. This is the normalization and separation argument of [1, Sections 2.1–2.2], with the scalar
slope left arbitrary . Choose jτj = 1 at a maximum of jPj, and put
G(w) = P(τw)
P(τ) , µ = τλ, E = G′  µG.
The denominator is nonzero because P is nonzero. W e have G(1) = kGk∞ = 1 , kGk2  1, and
kEk2  e−y. Differentiating jG(eit)j2 at its maximum shows that d = G′(1) is real. Bernstein’s
polynomial inequality gives jdj  n. The coeﬀicient bound kEk∞  pn + 1kEk2 therefore yields
jµ  dj = jE(1)j  1, jµj  n + 1. (6)
Let β be any zero of G, and set δ = 1  Re β. Integrating the exact ODE along the segment
from β to 1 gives
1 =
Z 1
β
eµ(1−w)E(w) dw.
That segment lies in D. On it, Re(µ(1  w))  nδ + 2, using d 2 R, jdj  n, jµ  dj  1, and
j1  βj  2. Consequently
1  2
p
n + 1 enδ+2−y, δ  η.
No zero equals 1, since G(1) = 1 . Now let v = (1 β)−1 for a zero β of G; the zeros of G are the
zeros of P multiplied by ¯τ, hence lie in D. Since jβj  1, j1βj2 = 1 2 Re β +jβj2  2(1Re β),
and so
Re v = 1  Re β
j1  βj2  1
2 , jvj2
Re v = 1
1  Re β = 1
δ  1
η .
Finally ,G has exact degree n and G(1) = 1 , so with its zeros β1, . . . , βn we have nm1 = P
j vj =
G′(1)/G(1) = d. The individual numbers vj are complex, but their sum d is real. Hence
m1 = d/n = Re m1 = n−1 P
j Re vj, the average of n real numbers each at least 1/2; this gives
m1 2 R and m1  1/2.
Lemma 5 (Local analytic estimate) . With the normalization above, let r > 0 and suppose
q = r
p
n + 1 exp

y + (2n + 1)r

 1
2 . (7)
Then G has no zero in jw  1j  r, and, for every integer k  2,
jmkj  2pn + 1
n exp

y + (2n + 1)r

r1−k. (8)
Proof. The disk centered at 1 can extend beyond D; the needed control there comes from the
coeﬀicients. F or juj  r,
jE(1 + u)j 
p
n + 1(1 + r)nkEk2 
p
n + 1 e−y+nr.
Solving the ODE from G(1) = 1 gives
G(1 + u) = e µu(1 + h(u)), h (u) =
Z u
0
e−µsE(1 + s) ds.
5

Using the straight segment and ( 6), we obtain jh(u)j  q  1/2. Thus G is nonzero on that
closed disk and on a neighborhood of it. The analytic function F = G′/G  µ = E/G satisfies
jF(1 + u)j  2
p
n + 1 e−y+(2n+1)r (juj  r).
Cauchy’s derivative estimate and logarithmic differentiation give
jF(k−1)(1)j
(k  1)!  2
p
n + 1 e−y+(2n+1)rr1−k, F (k−1)(1) = ( 1)k−1(k  1)! nmk.
This proves ( 8). There is no restriction k  n + 1 : F is an analytic rational function on the
specified disk.
Proposition 6 (Finite certificate). Fix n  1, y, r > 0, and an integer K  2. Define η by (4)
and set a = 2 η. Suppose 0 < η  2, pn + 1e−y  1, and (7) holds. Put
B = 2pn + 1 r
Kan exp

y + (2n + 1)r + K log

1 + a
r

. (9)
If
1
Kη + B < 1
2, (10)
then sn  e−y.
Proof. Suppose an admissible P, λ had residual at most e−y. F or the numbers in Lemma 4,
j1  avjj2 = 1  2a Re vj + a2jvjj2  1.
Use the bounded Cesàro test
Ψ(v) = 1  (1  av)K
Ka = v +
KX
k=2
(1)k+1
K
K
k

ak−1vk. (11)
It has zero constant coeﬀicient, linear coeﬀicient one, and jΨ(vj)j  2/(Ka) = 1 /(Kη). By
Lemma 5, its remaining averaged terms have modulus at most
2pn + 1 r
Kan e−y+(2n+1)r

1 + a
r
K
 1  Ka
r

 B.
The triangle inequality and m1  1/2 now imply
1
2  m1 


1
n
X
j
Ψ(vj)


+ B  1
Kη + B,
contrary to (10). Each individual residual is therefore larger than e−y; taking its infimum gives
the asserted non-strict bound.
4 Choice of parameters
Proof of (1). Fix C > C 0, and choose t > 0 so small that
C2 > 4
3(2 + t) log 17.
Set
y = Cpn, r = y
8n, η = y  γn
n , K =
2 + t
η

.
6

F or all suﬀiciently large n, the preliminary conditions of Proposition 6 hold: η  C/pn, q ! 0,
and pn + 1e−y ! 0. Also Kη  2 + t, leaving a fixed positive margin in ( 10). W e have
K  2 + t
C
pn, a
r ! 16,
and hence
y + (2n + 1)r + K log(1 + a/r)pn  ! 3C
4 + 2 + t
C log 17 < 0.
The prefactor in ( 9) is O(n−1). Thus B ! 0, and the finite certificate applies.
Proof of (2). T aken  104 and choose
y = 3 pn, r = 3
8pn, K =
21
10η

.
First,
γn  3
20
pn, 19
20
y
n  η  y
n. (12)
Indeed γn/pn decreases for n  104, since the sign of its derivative is that of n/(n+ 1) γn < 0.
At n = 10 4, γn < 10 < 15: e8 > 28 = 256 > 2
p
10001 suﬀices for the first inequality . In
particular 0 < η < 2. The condition pn + 1e−y < 1 is immediate, and
q = 3
8
r
1 + 1
n exp

9
4
pn + 3
8pn

< 1
2.
Moreover Kη  21/10, so
1
2  1
Kη  1
42.
F rom (12) we obtain a/r  16 and K  (14/19)pn + 1. Using log 17 < 3,
y + (2n + 1)r + K log(1 + a/r) 

9
4 + 14
19 log 17
pn + log 17 + 3
8pn
<  3
76
pn + 3 + 3
8pn < 0.
The last expression decreases withn and is negative at104. F or an elementary check oflog 17 < 3,
the exponential series through degree five gives e3 > 18 > 17. Finally Ka  21/5, and therefore
2pn + 1 r
Kan  5
28n
r
1 + 1
n < 1
5n.
It follows that B < 1/(5n)  1/50000 < 1/42. All conditions of Proposition 6 are satisfied.
Remark 7. The constants 3 and 104 are convenient explicit choices. The same proof with
r = sy/n, 0 < s < 1/2, gives the suﬀicient asymptotic condition
C2 > 2 log(1 + 2 /s)
1  2s .
W e uses = 1 /8 to state a simple constant. Neither this expression nor C0 is asserted to be the
optimal residual constant.
7

5 Exterior power sums and Hardy norms
Corollary 8. Let jzjj  1, 1  j  n, and write Mn = max 2≤k≤n+1 jP
j zk
j j. Then
Mn  1
ne−3√n (n  104).
F or every C > C 0, uniformly over al l such configurations, Mn  n−1e−C√n for al l suﬀiciently
large n. No distinguished point z1 = 1 is needed.
Proof. W e use the projected Newton identity of [1, Proposition 3.1]. Put P(t) = Qn
j=1(1  zjt)
and pk = P
j zk
j . Then P 2 S n, P(0) = 1 , and P′(0) = p1. Logarithmic differentiation near
zero, followed by coeﬀicient projection onto degrees at most n, gives exactly
P′  P′(0)P = Π≤n
" n+1X
k=2
pktk−1
!
P
#
.
Projection is contractive in H2, and multiplication by a polynomial S has H2 norm at most
kSk∞. Thus
sn  kP′  P′(0)Pk2
kPk2

n+1X
k=2
jpkj  nMn.
Apply Theorem 1.
The factor 1/n is retained in these finite statements. It can be absorbed in a leading square-
root exponent with any strictly larger constant. This corollary strengthens the scale in [ 1]; the
earlier qualitative conclusion of [ 2] remains fully credited.
Corollary 9. Uniformly for 1  p  1, P 2 Sn, and λ 2 C,
kP′  λPkHp
kPkHp
 e−3√n
pn + 1 (n  104).
F or every C > C 0, the lower bound e−C√n holds for al l suﬀiciently large n, uniformly over the
same parameters.
Proof. W riteR = P′ λP, of degree at most n. F or1  p  2, bounding each F ourier coeﬀicient
by kRk1 gives
kRk2 
p
n + 1kRk1 
p
n + 1kRkp, kPk2  kPkp.
F orp  2, use
kRk2  kRkp, kPkp  kPk∞ 
p
n + 1kPk2.
In both cases kRkp/kPkp  (kRk2/kPk2)/pn + 1. F or the asymptotic statement, first apply
Theorem 1 with a constant strictly between C0 and C, and absorb 1
2 log(n + 1) = o(pn).
6 Superalgebraic upper bounds
W e prove the upper statement by cancelling a prescribed finite number of logarithmic-derivative
terms at a strict global maximum. All constants in this section may depend on the prescribed
cancellation order K. They are not asserted to be uniform as K ! 1.
8

Lemma 10 (A finite positive moment cone). Fix K  3. F or a rational point ζ = x+ iy, x > 0,
y  0, define the real column
V (ζ) =
(
(ζ2, . . . , ζ K)T , y = 0 ,
(2 Re ζ2, . . . , 2 Re ζK)T , y > 0.
There is a finite col lection of these columns whose cone is RK−1. The col lection can contain
any prescribed K distinct positive rational real points. Its column matrix A∞ admits a strictly
positive rational vector α0 satisfying
A∞α0 = (0 , 3/2, 0, . . . , 0)T .
Proof. All columns are real vectors in RK−1, and a rational point has rational columns. Consider
a real linear functional a = ( a2, . . . , aK), aj 2 R (a vector of the dual space, so its coordinates
are real by construction), that is nonnegative on every column. Put h(z) = Re PK
j=2 ajzj =P
j aj Re zj. F or y > 0, a  V (ζ) = 2 h(ζ), and for y = 0 , a  V (ζ) = h(ζ); so h  0 at every
rational point of the open right half-plane. Since h is continuous and h(¯z) = h(z), it follows that
h  0 on Re z > 0. Suppose a 6= 0 and let l  2 be the largest index with al 6= 0 . Because l  2,
the numbers cos(lθ), θ 2 (π/2, π/2), take both signs, so we may choose θ in this interval with
al cos(lθ) < 0. Then h(teiθ) = altl cos(lθ) + O(tl−1) < 0 for large t > 0, a contradiction. Hence
the dual cone is f0g, and the closure of the cone generated by all columns is RK−1.
F or each coordinate vector ei choose a finite conical combination p±
i of columns within
distance δ of it. F or small δ the 2(K 1) vectors p±
i positively span RK−1 (a small perturbation
of the positive spanning set feig keeps 0 in the interior of the convex hull). The finitely many
columns used already generate the whole space; append the prescribed real points if necessary .
Call the resulting collection s1, . . . , sN ; the matrix A∞ = ( s1j    jsN ) is rational with full row
rank.
F or eachi the vector si is a nonnegative combination of the columns, and the set of such
coeﬀicient vectors is a nonempty rational polyhedron, so it contains a rational point. Adding
the relations si + P
j cijsj = 0 over all i gives a rational kernel vector κ  1 (every coordinate is
at least 1). Finally , since the cone is the whole space, the target (0, 3/2, 0, . . . , 0)T equals A∞α′
for a rational α′  0; the same polyhedron argument gives rationality . Then α0 = α′ + Θκ, for
a large rational Θ, is strictly positive and rational, and A∞α0 = (0 , 3/2, 0, . . . , 0)T .
6.1 A fixed number of interior zeros
F or a real reciprocal variable v > 1, put β = 1  1/v and fv(z) = 1  z/β. F or v = x + iy,
y > 0, use the conjugate-pair factor fv(z) = (1  z/β)(1  z/β). W rite νv = 1 , 2, respectively ,
and define
Mj(v) =
(
vj, v real,
2 Re vj, =v > 0, d(v) =
(
v2/(v  1), v real,
2 Re[v2/(v  1)], =v > 0.
Thus d(v) = f′
v(0)  f′
v(1)/fv(1), and Re v > 1/2 is equivalent to jβj < 1. Use the circle-root
baseline
B(z) = (1 + z)4(1  z + z2), b j =
X
β: B(β)=0
(1  β)−j.
It has degree six, constant coeﬀicient one, B′(0) = B′(1)/B(1) = 3 , b2 = 0 , and b3 = 3/2.
Proof of Theorem 2. Fix K  3. Apply Lemma 10, with K designated distinct positive real
nodes among the ζi. Clear the denominators of its strictly positive weights by an integer Q, and
put mi = Qα0
i . These are positive integer group multiplicities, fixed independently of n. Set
M =
X
i
νimi, S =
X
i
miM1(ζi) > 0.
9

The moments of orders 2, . . . , K are now (0, 3Q/2, 0, . . . , 0). F or every large integer n, define
R = ( n/(6Q))1/3, ϵ = R−1, c n  nM (mod 6) , jcn2SRj  3, b n = ( nMcn)/6.
Choose a nearest integer in the specified congruence class; both bn, cn are positive eventually .
Then tn = cn/R = 2 S + O(ϵ) and un = bn/R3 = Q + O(ϵ2).
Let ξi vary near ζi, varying only the K designated real nodes. Define dϵ(ξ) = ξ2/(ξ  ϵ)
for a real node, and twice its real part for a pair. Consider the K equations
0 = t/2 +
X
i
midϵ(ξi), (13)
0 = tϵ/4 +
X
i
miM2(ξi), (14)
0 = bjuϵj−3 + t2−jϵj−1 +
X
i
miMj(ξi), 3  j  K. (15)
They vanish at (ϵ, t, u, ξ) = (0 , 2S, Q, ζ). The Jacobian in the designated real positions has
columns
mi(1, 2ζi, 3ζ2
i , . . . , Kζ K−1
i )T .
It equals diag(1, 2, 3, . . . , K ) [ξ j−1
i ]j,i diag(mi), a V andermonde matrix of distinct nodes with
positive scalings, hence nonsingular. The left sides of ( 13)–(15) are polynomial in (ϵ, t, u, ξ)
except for the terms dϵ, which are real-analytic for ξi > 0 and jϵj small; so they are C1 near
the base point. The real implicit-function theorem there gives a C1 solution ξ(ϵ, t, u) with
ξ(0, 2S, Q) = ζ. Since jtn  2Sj  3ϵ and un  Q = Q(M + cn)/n = O(ϵ2), we obtain
ξi,n = ξ(ϵ, tn, un)i = ζi + O(ϵ). The size of the neighborhood is not quantified; this is the only
non-effective step apart from Lemma 10. Put vi,n = Rξi,n and
Pn(z) = B(z)bn (1 + z)cn
Y
i
fvi,n (z)mi .
F or large n, its degree is exactly n, its constant coeﬀicient is one, and its coeﬀicients are real.
Exactly M zeros, counted with multiplicity , lie strictly inside the disk; the other n  M lie on
the circle. The interior zeros satisfy j1  βi,nj  1  jβi,nj  R−1. Multiplying ( 13)–(15) by
R, R2, . . . , RK, respectively , gives the exact identities
λn := P′
n(0) = P′
n(1)/Pn(1),
X
β: Pn(β)=0
(1  β)−j = 0 (2  j  K).
In particular integer rounding has been corrected, and λn = 3 bn + cn/2 + R P
i miM1(ξi,n) =
O(n).
W e now verify the hypotheses of the master estimate, Proposition A.5 of Appendix A, with
this K and P = Pn. Below C, c > 0 depend only on K and on the fixed data (ζi, mi, Q), never
on n. W rite vj = (1  βj)−1 for the reciprocals of the zeros of Pn.
(a) Slope and moment identities. These are the exact identities displayed above: P′
n(0) =P
j vj = λn and P
j vk
j = 0 for 2  k  K. The polynomial has real coeﬀicients, exact degree n,
Pn(0) = 1 , and no zero at 1.
(b) Sizes of the reciprocals. The n  M circle zeros have Re v = 1
2 ; for the baseline and for
1 one finds jvj  1 (the values are 1/2 and e±iπ/3). The interior reciprocals are vi,n = Rξi,n
with ξi,n ! ζi, so c1R  j vi,nj  c2R. Consequently V := max j jvjj  c2R, Σ2 := P
j jvjj2 
n + Mc2
2R2  2n, and ΣK+1 := P
j jvjjK+1  n + McK+1
2 RK+1  CRK+1, because K  3 gives
RK+1 ≳ n.
(c) Group bounds. T ake the groupsB (multiplicity bn), 1+z (multiplicity cn) and the interior
groups of Lemma A.2 (multiplicities mi). By Lemma A.1(c), ρ2
B  e−3s; and ρ2
1+z = 1 s  e−s.
10

F orB one has LB  3, because the coeﬀicients ak of B satisfy P
k kjakj = 48 and B(1) = 16 ;
for 1 + z, L = 1 /2. By Lemma A.2 the interior groups have τi  20jvi,nj2  CR2 and Li 
6jvi,nj2  CR2. Hence
T = 3bn  cn +
X
i
τiµi   1
2 (n  M) + CR2   n
3 , Λ  3bne3/2 + cn + CR2  Cn,
for large n. Here 6bn+cn = nM by the definition of bn, so 3bn+cn = 1
2 (nM +cn)  1
2 (nM);
and R2  n2/3. Also λn = O(n).
(d) Conclusion. Here τ0 = 1 /(2V )  c/R, which is much larger than Σ−1/2
2  (2n)−1/2; so
τ1 = Σ −1/2
2  (2n)−1/2 for large n. Proposition A.5 gives
ρ(Pn)2  Cpn
h
R2K+2n−K−1/2 + n2e−cn/R2
i
 CKR2K+2n−K  CKn(2−K)/3,
since n/R2  n1/3 makes the second term smaller than any power of n. Hence ρ(Pn) 
CKn(2−K)/6, and rn  ρ(Pn) because Pn(0) = 1 .
Choose K  6A + 2. Then MA = M is independent of n, as required. The proof does not
give effective bounds on MA, CA, or the starting degree as functions of A.
Theorem 11 (One interior zero suﬀices) . F or every suﬀiciently large integer n, there is a real
degree-n polynomial Pn, with Pn(0) = 1 , exactly one zero strictly inside the unit disk and al l
remaining zeros on the circle, such that ρ(Pn) = O(n−1/6). The interior zero is real and positive,
with distance and radial gap from 1 of ordern−1/3. In conjunction with Theorem 3, the minimum
number of interior zeros permitting a sequence with vanishing residual is exactly one. No optimal
rate for one interior zero is asserted.
Proof. W e use two adjustable circle angles in the degree-34 baseline
Ba,c(z) = (1  2az + z2)15(1  2cz + z2)2, 1 < a, c < 1.
Its slope difference and second reciprocal moment are, respectively ,
D(a, c) = 30a  4c  17, T (a, c) =  15a
1  a  2c
1  c.
Both vanish at (a∗, c∗) = ( 2/3, 3/4). W rite n  1 = 34 m + k, 0  k  33, and let v = vn > 3/2
be the unique solution of
v3  3
2 v2 = ( n  1)/4. (16)
The left side is strictly increasing on this interval, and v  (n/4)1/3. Set β = 1  1/v 2 (0, 1).
F or largen, m > 0. Define the real targets
dn = v2/(v  1)  k/2
m = O(n−2/3), t n = v2  k/4
m = O(n−1/3).
The following explicit formulas select circle parameters solving D(an, cn) = dn, T(an, cn) = tn:
L = (51 + dn)/2, U = 17  tn,
X = UL + 221 +
p
(UL  289)(UL  169)
30U ,
Y = ( L  15X)/2, a n = 1  X, c n = 1  Y.
Indeed these equations are equivalent to 15X + 2Y = L, 15/X + 2/Y = U; elimination gives
15UX 2 (UL +221)X +15L = 0 . The positive-square-root branch above tends to X = 5 /3, Y =
1/4, since UL ! 867/2 and the square root tends to 391/2. Uniformity over the 34 classes. The
11

map (d, t) 7! (X, Y ) is real-analytic near (0, 0): at that point U = 17 , L = 51 /2, UL = 867 /2,
and (UL  289)(UL  169) = 289
2  529
2 > 0 (the square root is 391/2), while U > 0. Hence there
are δ0, C1 with jX 5/3j+ jY 1/4j  C1(jdj+ jtj) whenever jdj+ jtj  δ0; δ0, C1 do not involve
k. Since 0  k  33, m  (n  34)/34 and v2/(v  1)  2v for v  2, we get jdnj  C(v + 1)/n
and jtnj  C(v2 + 1)/n, uniformly in k; with v  n1/3 both are O(n−1/3), indeed O(n−2/3) and
O(n−1/3). So for n beyond a threshold independent of k the discriminant and denominators
are positive, an, cn 2 (1, 1), and jan + 2 /3j + jcn  3/4j  Cn−1/3. The “34 residue classes”
are therefore a finite family of sequences governed by one analytic map, and every “eventually”
below is uniform over them.
Put
Pn(z) = Ban,cn (z)m(1 + z)k(1  z/β).
It has exactly the claimed degree, constant term and zero locations. The two target equations
give the exact identities
P′
n(0) = P′
n(1)/Pn(1) =: λn,
nX
j=1
v2
j = 0 , v j = (1  βj)−1.
Here the extra roots at 1 contribute k/2 to the slope difference and k/4 to the second moment;
the interior root contributes v2/(v  1) and v2, respectively . F or a conjugation-symmetric
multiset of N circle roots avoiding 1, its reciprocal moments satisfy
M◦
3 = 3
2 M◦
2  N/4. (17)
This follows for each pair 1/2  iy, and also for the real reciprocal 1/2. Conjugation symmetry
is essential and holds here. T aking N = n  1 and M◦
2 = v2, ( 16) gives P
j v3
j = 0 exactly .
Moreover λn = ( n  1)/2 + v = O(n).
W e now verify the hypotheses of Proposition A.5 of Appendix A with K = 3 and P = Pn.
All constants below are absolute. Let vj = (1  βj)−1 denote the reciprocals of the zeros of Pn.
(a) Identities. Pn has real coeﬀicients, exact degree n, Pn(0) = 1 , no zero at 1, and (shown
above) P′
n(0) = P
j vj = λn, P
j v2
j = 0 = P
j v3
j .
(b) Sizes. A circle zero e±iφ 6= 1 has v = 1
2  i
2 cot(φ/2). F or the baseline,cos φ = an ! 2/3
and cos φ = cn ! 3/4, so jvj  2 eventually; the zeros at 1 have v = 1
2 , and the interior zero
has vn = v > 3/2 real. Hence V = v eventually ,Σ2  4n+ v2  5n, and Σ4  16n+ v4  Cn4/3,
since v3  3
2 v2 = ( n  1)/4 gives v  n1/3.
(c) Group bounds. The groups are Ban,cn (multiplicity m), 1 + z (multiplicity k) and f =
1  z/β (multiplicity 1). By Lemma A.1(e), for large n the baseline has ρ2  e−6s, i.e. τ = 6;
for 1+ z, τ = 1 and L = 1 /2; for f Lemma A.2 gives τ = 4 v(v1) and L = v. F or the baseline,
writing ga = 1 2az +z2, gc = 1 2cz +z2, B′ = 15 g′
ag14
a g2
c +2g′
cg15
a gc, and on the circle jg′
aj  4,
jg′
cj  4, ga(1) = 2(1  a)  3, gc(1) = 2(1  c)  0.4, jga/ga(1)j = j1  αsj  1, jgc/gc(1)j =
j1 γsj  9 (with α = 2 /(1 a)  2, γ = 2 /(1 c)  9). Hence LB  15  4
3 81 + 2 10 9 < 2000.
Therefore
T = 6m  k + 4v(v  1)   6
34 (n  34) + 4 v2   n
7 , Λ  2000 e3m + k + v  Cn,
for large n, and λn = ( n  1)/2 + v = O(n).
(d) Conclusion. Here τ0 = 1 /(2v)  Σ−1/2
2 and τ1 = Σ −1/2
2  (5n)−1/2. Proposition A.5
with K = 3 gives
ρ(Pn)2  Cpn
h
n8/3n−7/2 + n2e−nτ2
0 /(7π2)
i
,
and nτ2
0 = n/(4v2)  n1/3. The second term is smaller than every power of n, and the first is
O(n−1/3). Hence ρ(Pn)2 = O(n−1/3), as required.
Finally , Theorem 3 excludes vanishing residuals with zero interior roots; this construction
permits them with one. This proves the zero-count threshold, not a sharp rate or the superalge-
braic conclusion with one root. No numerical starting degree or norm constant is claimed.
12

7 A fixed radial gap forces a polynomial barrier
The upper construction uses the full closed disk. A fixed strict root radius gives a complementary
obstruction, by the same local estimate and bounded test as the lower-bound proof.
Proposition 12. F or0  q < 1, let sn(q) denote the infimum defining sn with al l zeros restricted
to jzj  q. Set
a = 1  q2, K = d4/ae, ∆ = 1
1 + q  1 + qK
Ka > 0, c q = min
 1p
2, ∆Ka
2
p
2e3(1 + a)K

.
Then sn(q)  cqn3/2−K for every n  41.
Proof. W riteρ for an admissible residual. If ρ > 1/pn + 1, the conclusion is immediate. Oth-
erwise the maximum normalization gives jµj  n + 1. T ake r = 1 /n. The smallness parameter
in the proof of Lemma 5 is at most e3/n < 1/2. That local proof does not need the separate
zero-separation parameter η, and gives
jmjj  2pn + 1
n ρe3r1−j (j  2).
The exact image of jβj  q under v = (1  β)−1 is jv  1/aj  q/a. Thus j1  avj  q and
Re v  1/(1 + q). Use Ψ(v) = [1  (1  av)K]/(Ka), whose modulus is at most (1 + qK)/(Ka).
Estimating its higher averaged terms gives
∆  2e3pn + 1ρ
Kan2 [(1 + an)K  1  Kan]  2e3pn + 1ρ
Kan2 (1 + an)K.
Now pn + 1 
p
2n and 1 + an  (1 + a)n. The resulting lower bound is the stated one. Finally
Ka  4, qK < 1, and 1/(1 + q) > 1/2 ensure ∆ > 0.
In particular, any single sequence of admissible degree- n polynomials with residual o(n−A)
for every fixed A > 0 must have its maximum root modulus tending to one. Otherwise an
infinite subsequence would satisfy a fixed polynomial lower bound. No sharp radial exponent is
asserted.
8 Scope and verification
The uniform slope formulation bounds approximate eigenvectors of polynomial differentiation
under a zero-location constraint. It does not describe the full unconstrained pseudospectrum.
F or example, for u = n/4 and Tn(z) = Pn
k=0(uz)k/k!,
T′
n  uTn = un+1
n! zn, kT′
n  uTnk2
kTnk2
 n
4
e
4
n
,
using kTnk2  1 and n!  (n/e)n. Thus a root constraint is essential for a bound of our form.
The lower and upper disk bounds do not match in order. Whether the restricted exterior
power-sum minima stay bounded away from zero remains unresolved here, as does the optimal
order of sn and rn. The superalgebraic upper bound is not a stretched-exponential upper bound,
and its constants are not optimized. The minimal interior-root count permitting collapse is one,
but the optimal rate with one such root is not established. W e do not prove superalgebraic
decay with one interior root. The elementary radial barrier is a consequence of the same local
method. W e do not assert a theorem for arbitrary starting exponents, weighted power sums, or
Hp with p < 1. The elementary norm comparison in Corollary 9 is a consequence of the main
estimate.
13

The analytic proof of the explicit threshold uses only the displayed elementary inequalities. It
does not rely on optimization or sampling. The supplementary diagnostics check exact projected
Newton identities over Gaussian rationals, the bounded test on admissible reciprocal zeros,
binomial identities, and numerical instances of the finite certificate. Rational checks of constants
and high-precision evaluations are included for reproducibility . The circle-root family is checked
with complete exact coeﬀicient Parseval ratios. The one-interior-root family has symbolic and
high-precision checks of the cubic, slope, moments and circle parameters, without quadrature.
The independent audit covers all 34 degree classes at two scales. These finite checks do not
certify the full norm asymptotics. Symbolic identities support the constructions. Finite moment
searches motivated the general construction but are not premises of its arbitrary-order proof.
These checks do not establish historical priority or replace the proof.
V ersion 2. Appendix A writes out the uniform estimates that version 1 stated without
proof: the secondary maximum and the Gaussian gaps of the baseline factors, the interior-factor
inequality , the local series bound, the lower bound for the denominator, the outer-arc bound by
the polynomial product rule, and the resulting master estimate (Proposition A.5) with explicit
constants. Lemma 10 now makes explicit that its linear functionals are real. What remains
non-effective or unproved: the implicit-function neighborhood in Theorem 2 and the number
ε0 in Lemma A.1(e) are existence statements; MA, CA and NA are still not computed; the
constants of Proposition A.5 are far from optimal and are non-trivial (a bound below 1 for the
one-interior-zero family) only for n ≳ 1021; the odd-degree comparison in Section 2 and the
external Mathieu expansion are used as before. The additional numerical checks of version 2
(exact identities in 50-digit arithmetic, and quadrature of the residual for the one-interior-zero
family up to n = 10 12, where ρ2n1/3 stays between 0.37 and 0.46; and, for Theorem 2 with
K = 3 , an explicit rational cone solution with M = 114 interior zeros, for which ρ2n1/3  771
for 109  n  1021) illustrate the statements; they are not part of any proof.
The comparison uses the exact primary-source versions listed below. A targeted search did
not identify the bounds in this exact setting; exhaustive priority certification is not claimed. The
accessible Komarov versions listed below were used for the stated comparison. A related 2020
journal text was not available in full in this review; no exclusion of every possible bibliographic
overlap is claimed. AI tools assisted exploration, drafting and computational checking. Model
review is distinct from independent human peer review and formal proof verification.
A Uniform estimates behind Theorems 2 and 11
This appendix is new in version 2. V ersion 1 stated the estimates below in a line or two; here
each is derived. Throughout, z = e iθ, jθj  π, s = sin 2(θ/2), so that jz  1j2 = 4 s, jz  1j  j θj,
and s  θ2/π2. F or a polynomial g with g(1) 6= 0 put
ρg(θ) =


g(eiθ)
g(1)


, L g = sup
θ
jg′(eiθ)j
jg(1)j .
F or a zero β 6= 1 put v = (1  β)−1; then z  β = (1 + v(z  1))/v and, for g(z) = 1  z/β,
ρg(θ) = j1 + v(z  1)j.
Lemma A.1 (Baseline moduli) . F or0  c < 1 let Hc(s) = (1  s)4
1  2s
1−c
2, 0  s  1.
(a) Hc(s) = ρg(θ)2 for g = (1 + z)4(1  2cz + z2). It decreases on [0, (1  c)/2], vanishes at
(1  c)/2 and at 1, and has exactly one critical point s∗ = (2  c)/3 in ((1  c)/2, 1), a
maximum, with value (1 + c)6/[729(1  c)2].
(b) F or0  c  3/4 this value is at most 117649/186624 < 0.631.
(c) H1/2(s)  e−3s on [0, 1]. In particular ρ2
B  e−3s for B = (1 + z)4(1  z + z2).
14

(d) If jc  1/2j  1/10, then Hc(s)  e−2s on [0, 1].
(e) There is ε0 > 0 such that, for ja + 2 /3j  ε0, jc  3/4j  ε0, the polynomial Ba,c =
(12az+z2)15(12cz+z2)2 satisfies ρ2
Ba,c = (1 αs)30(1γs)4  e−6s, where α = 2 /(1a),
γ = 2 /(1  c).
Proof. (a) On the circle j1+zj2 = 4(1 s), and since cos θ = 1 2s, j12cz+z2j = jz+z−1 2cj =
2j1  c  2sj. Dividing by the values at z = 1 gives Hc. Put w = 2 /(1  c); then (log Hc)′ =
4/(1s)2w/(1ws). On [0, 1/w) both terms are negative, so Hc decreases from 1 to its zero
at 1/w = (1  c)/2. On (1/w, 1) the equation (log Hc)′ = 0 reads 4(1  ws)  2w(1  s) = 0 ,
i.e. 6ws = 4 + 2 w, whose only solution is s∗ = (2 + w)/(3w) = (2  c)/3, which lies in (1/w, 1).
As Hc is positive there and vanishes at both ends, s∗ is its maximum. There 1  s∗ = (1 + c)/3
and 1  ws∗ = (1 + c)/(3(1  c)), so Hc(s∗) = ((1 + c)/3)4(1 + c)2/(9(1  c)2), as claimed.
(b) (1 + c)6/(1  c)2 increases on [0, 1); at c = 3 /4 it equals (7/4)6  16, so the value is
76  16/(46  729) = 117649 /186624.
(c) Here s∗ = 1 /2 and the secondary maximum is 1/16. On [0, 1/4]: 0  1  4s  1, so
H1/2  e−4se−8s  e−3s. On [1/4, 7/10]: H1/2  1/16 < e−21/10  e−3s, since e2.1 < 8.2 < 16.
On [7/10, 1], H1/2 is decreasing (as s > s ∗), so H1/2  H1/2(7/10) = (3 /10)4(9/5)2 < 0.0263 <
e−3  e−3s.
(d) Now w 2 [10/3, 5]. On [0, 1/w], 0  1  ws  e−ws and 1  s  e−s, so Hc  e−(4+2w)s 
e−2s. On [1/w, 7/10], by (a) and the monotonicity in (b), Hc  (1.6)6/(729  0.42) < 0.144 <
e−7/5  e−2s. On [7/10, 1] we have s > s ∗ (as s∗  0.54), hence Hc  Hc(7/10) = (0 .3)4(0.7w 
1)2  0.0081  6.25 < 0.0507 < e−2.
(e) Let ε0  1/50. Then α 2 [1.18, 1.22] and γ 2 [7.4, 8.7]. On [0, 1/10] both 1  αs and
1  γs are positive (note 1/γ > 0.11), and log H is a sum of concave functions, hence lies below
its tangent at 0: log H  (30α + 4γ)s  65s. On [1/10, 1], for the center (a, c) = ( 2/3, 3/4)
we have H∗(s) = (1  6s/5)30(1  8s)4. It decreases on [1/10, 1/8], has the single critical point
5/24 on (1/8, 5/6) (from 36/(1  6s/5) = 32 /(1  8s)), and increases on [5/6, 1]. Hence
sup
[1/10,1]
H∗ = max fH∗( 1
10 ), H∗( 5
24 ), H∗(1)g = max f3.46  10−5, 3.53  10−5, 2.6  10−18g < 4  10−5.
Since (a, c, s) 7! Ha,c(s) is continuous on a compact set, there is ε0 2 (0, 1/50] with Ha,c 
10−3 < e−6  e−6s on [1/10, 1] for the nearby parameters. T ogether with the bounde−65s  e−6s
on [0, 1/10] this proves (e). (A grid evaluation givessup Ha,c < 1.110−4 on [1/10, 1] for ε0 = 1 /50;
only the existence of ε0 is used.)
Lemma A.2 (Interior factors). Let v = x + iy with x > 1/2, β = 1  1/v (so jβj < 1).
(i) If y = 0 and g = 1 z/β, then ρ2
g = 1 + 4 x(x 1)s  eτs with τ = 4 x(x 1), and Lg = jvj.
(ii) If y > 0 and g = (1  z/β)(1  z/ ¯β), put Y = y2, U = jvj2, V ′ = jv  1j2. Then
ρ2
g = 1 + 8( x2  x  Y )s + 16UV ′s2  eτs , τ = 4( U + V ′),
and for jvj  1: τ  20jvj2 and Lg  6jvj2.
Proof. W e have ρ = j1 + v(z  1)j for each factor. Since Re(z  1) = 2s and jz  1j2 = 4 s,
j1 + v(z  1)j2 = 1 + 2 Re( v(z  1)) + jvj2jz  1j2 = 1  4xs  2y sin θ + 4jvj2s. F or y = 0 this is
1 + 4 x(x  1)s; and 1 + u  eu gives (i). Also g′ = 1/β and g(1) = 1/(vβ), so Lg = jvj.
F or (ii), the conjugate factor gives the same expression withsin θ replaced by sin θ, so with
sin2 θ = 4 s(1  s),
ρ2
g = (1 + 4( U  x)s)2  4Y sin2 θ = 1 + 8( U  x  2Y )s + 16[(U  x)2 + Y ]s2.
15

Here U  x  2Y = x2  x  Y , and (U  x)2 + Y = UV ′ because V ′ = U  2x + 1. Moreover
UV ′  (x2  x  Y )2 = (2 x  1)2Y  0: with A = x2  x one has UV ′ = ( A + Y )2 + Y , and
(A+Y )2 (AY )2 = 4 AY , so the difference is Y +4AY = (2 x1)2Y . Thus x2 xY 
p
UV ′
and ρ2
g  (1 + 4
p
UV ′s)2  e8
√
UV ′s  e4(U+V ′)s, using
p
UV ′  (U + V ′)/2. If jvj  1 then
V ′  (jvj + 1)2  4jvj2, so τ  20jvj2. Finally g′ = f′
vf¯v + fvf′
¯v for the two factors, each factor
has jf′j/jf(1)j = jvj and ρf  1 + jvjjz  1j  1 + 2 jvj  3jvj; hence Lg  2jvj  3jvj = 6 jvj2.
Lemma A.3 (Window estimates). Let P be a polynomial of exact degree n with real coeﬀicients,
P(1) 6= 0 , and zeros βj 2 D n f1g, with vj = (1  βj)−1. Put λ = P
j vj = P′(1)/P(1),
V = max j jvjj, Σm = P
j jvjjm, τ0 = 1 /(2V ).
(i) If P
j vk
j = 0 for 2  k  K, then P has no zero in jz1j  τ0 and there jP′(z)/P(z)λj 
2jz  1jKΣK+1.
(ii) F orjθj  τ0, ρP (θ)2  exp(4Σ2θ2). Consequently, with τ1 = min fτ0, Σ−1/2
2 g,
Rπ
−π ρ2
P dθ 
2e−4τ1.
Proof. (i) Let w = z  1, jwj  τ0; then jvjwj  1/2, so z  βj = (1 + vjw)/vj 6= 0 and
P′/P = P
j 1/(z  βj) = P
j vj/(1 + vjw). The identity
v
1 + vw =
K−1X
k=0
(1)kvk+1wk + (1)KvK+1wK
1 + vw
(multiply by 1 + vw and telescope) summed over j gives P′/P = λ + PK−1
k=1 (1)kwk P
j vk+1
j +
(1)KwK P
j vK+1
j /(1 + vjw). The middle sums vanish by hypothesis, and j1 + vjwj  1/2.
(ii) Let f(θ) = log ρ2
P = P
j[log jz  βjj2  log j1  βjj2]. Then f(0) = 0 , and f′(0) = 0
because the coeﬀicients are real, so ρP (θ) = ρP (θ). A direct computation gives d2
dθ2 log jzβj2 =
2 Re[zβ/(zβ)2], whose modulus is at most 2jβj/jzβj2. F orjθj  τ0, jzβjj  j 1βjjjz1j 
1/jvjj  1/(2V )  1/(2jvjj), so f′′   8Σ2, and T aylor’s formula gives f(θ)   4Σ2θ2. On
jθj  τ1 this is at least 4, and the integral bound follows.
Lemma A.4 (Outer arc) . Let P = Qr
i=1 gµi
i with integers µi  1, gi(1) 6= 0 , ρ2
gi  eτis for al l
θ (with real τi, of either sign) and Li = Lgi < 1. Put T = P
i µiτi, τ−
i = max f0, τig and
Λ = P
i µiLieτ−
i /2. Then for al l θ
ρP  esT/2, jP′(eiθ)j
jP(1)j  Λ esT/2.
Proof. The first bound is the product of the factor bounds. F or the second,
P′ =
X
i
µig′
igµi−1
i
Y
h̸=i
gµh
h
is a sum of products of polynomials, so no quotient by a zero of P occurs. Dividing the i-th
term by jP(1)j, it is at most
µiLi
Y
h
ρµh−δih
gh  µiLies(T −τi)/2  µiLieτ−
i /2esT/2,
using 0  s  1.
Proposition A.5 (Master estimate). Let K  2, and let P be as in Lemma A.3 with P(0) = 1 .
Assume
16

(H1) P′(0) = λ = P
j vj and P
j vk
j = 0 for 2  k  K;
(H2) P = Q
i gµi
i as in Lemma A.4, with T < 0.
With the notation of Lemmas A.3 and A.4,
ρ(P)2 = kP′  P′(0)Pk2
2
kPk2
2
 e4
τ1

2Σ2
K+1 Γ(K + 1
2 )
π2
jTj
K+1/2
+ π(Λ + jλj)2e−|T |τ2
0 /π2

.
Proof. Both norms carry the factor 1/2π, which cancels; we integrate over [π, π] and divide
by jP(1)j2. On jθj  τ0, Lemma A.3(i) gives jP′  λPj = jP′/P  λjjPj  2jθjKΣK+1jPj, and
jPj2/jP(1)j2  esT  e−|T |θ2/π2
. Hence the local part is at most 4Σ2
K+1
R
R θ2Ke−|T |θ2/π2
dθ =
4Σ2
K+1Γ(K + 1
2 )(π2/jTj)K+1/2. On τ0  j θj  π, Lemma A.4 gives jP′  λPj/jP(1)j  (Λ +
jλj)esT/2 and sT  jTjτ2
0 /π2, so this part is at most 2π(Λ+ jλj)2e−|T |τ2
0 /π2
. Divide by the lower
bound 2e−4τ1 of Lemma A.3(ii).
References
[1] X. T an, Q. W ang, W. Huang and K. Chen, Residual bounds for Schur-stable polynomials ,
arXiv:2608.02043v3, 8 August 2026. https://arxiv.org/abs/2608.02043v3.
[2] Y. Luo, R. Y ang and K. Zhu,Exterior power sums, arXiv:2607.22017v1, 24 July 2026. https:
//arxiv.org/abs/2607.22017v1.
[3] M. A. Komarov, Rate of approximation by logarithmic derivatives of polynomials whose zeros
lie on a circle , arXiv:1804.08918v1, 24 April 2018. https://arxiv.org/abs/1804.08918v1.
[4] M. A. Komarov, Caratheodory type representation with unit weights and related approxima-
tion problems, arXiv:1807.06499v1, 17 July 2018 (Russian). https://arxiv.org/abs/1807.
06499v1.
[5] T. Erdélyi, D. P . Hardin and E. B. Saff, Inverse Bernstein inequalities and min-max-min
problems on the unit circle, arXiv:1307.4056v1, 15 July 2013. https://arxiv.org/abs/1307.
4056v1.
[6] P . Busch, J. Kiukas and R. F. W erner, Sharp uncertainty relations for number and angle ,
arXiv:1604.00566v2, §VI.A.2. https://arxiv.org/abs/1604.00566v2.
[7] NIST Digital Library of Mathematical F unctions, §§28.2 and 28.8, especially Eq. (28.8.1).
https://dlmf.nist.gov/28.2; https://dlmf.nist.gov/28.8. Accessed 18 October 2026.
17
