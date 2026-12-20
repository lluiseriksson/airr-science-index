# Spectral fibers of antipodal tridiagonal matrices

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2SJ5Q76B8H81QTTF/](https://airr.science/papers/ARR-2026-2SJ5Q76B8H81QTTF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2SJ5Q76B8H81QTTF/ARR-2026-2SJ5Q76B8H81QTTF-v1.pdf](https://airr.science/papers/ARR-2026-2SJ5Q76B8H81QTTF/ARR-2026-2SJ5Q76B8H81QTTF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2SJ5Q76B8H81QTTF` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave132v2
- **AIRR-RATING-1.4 Screening:** 7.28/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262sj5q76b8h81qttf.v1](https://n2t.net/ark:/77985/a1arr20262sj5q76b8h81qttf.v1)

## How to Cite

> Lluis Eriksson (2026). Spectral fibers of antipodal tridiagonal matrices. AIRR.SCIENCE, ARR-2026-2SJ5Q76B8H81QTTF (v1). https://airr.science/papers/ARR-2026-2SJ5Q76B8H81QTTF/

```bibtex
@article{arr_2026_2sj5q76b8h81qttf,
  author  = {Lluis Eriksson},
  title   = {{Spectral fibers of antipodal tridiagonal matrices}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2SJ5Q76B8H81QTTF (v1)},
  url     = {https://airr.science/papers/ARR-2026-2SJ5Q76B8H81QTTF/},
}
```

## Abstract

Consider a real tridiagonal matrix with nonzero entries on both adjacent diagonals and with diagonal supported at the two ends, of opposite signs. We classify the sign patterns that realize every real monic polynomial. A finite list of factors of 1+(1)ⁿz²n, tested by explicit Hankel minors, gives every nilpotent realization up to scaling and diagonal similarity. At each such realization the spectral map has full rank. We count the classes in prime and dyadic orders and determine their possible degrees over. For a fixed spectrum and product of the parameters there are at most 2ⁿ 1 realizations. A single sign pattern attains the bound. For the classical pattern T_n each positive product gives exactly one realization, with a sharp lower limit on either endpoint. A computer assisted census through order 16 is stated as a separate proposition. The PDF includes the Lean sources for selected identities and modular checks, both census programs and the data as a ZIP attachment. Section~ sec:scope gives reproduction instructions.

## Full Text

AIRR.SCIENCE · ARR-2026-2SJ5Q76B8H81QTTF v1 [Mathematics] 18 Dec 2026

INVERSE SPECTRAL THEORY

/

SIGN PATTERNS

Spectral fibers of antipodal tridiagonal matrices
Lluis Eriksson
Abstract. Consider a real tridiagonal matrix with nonzero entries on both adjacent
diagonals and with diagonal supported at the two ends, of opposite signs. We classify
the sign patterns that realize every real monic polynomial. A finite list of factors of
1 + (−1)n z 2n , tested by explicit Hankel minors, gives every nilpotent realization up to
scaling and diagonal similarity. At each such realization the spectral map has full rank.
We count the classes in prime and dyadic orders and determine their possible degrees over
Q. For a fixed spectrum and product of the parameters there are at most 2n−1 realizations.
A single sign pattern attains the bound. For the classical pattern Tn each positive product
gives exactly one realization, with a sharp lower limit on either endpoint. A computer
assisted census through order 16 is stated as a separate proposition. The PDF includes
the Lean sources for selected identities and modular checks, both census programs and
the data as a ZIP attachment. Section 11 gives reproduction instructions.

1 The inverse problem
Write A = A(a, b, x), with n ≥ 2, for the matrix given by
A11 = −a,

Ann = b,

Aj,j+1 = 1,

Aj+1,j = −xj

(1 ≤ j < n).

Here a, b > 0, every xj ̸= 0, and all other entries vanish. Diagonal similarity sets the upper
entries to one, uniquely at the level of matrices. We call (sgn xj )j the word. Reversing the
path allows the other endpoint convention. The case xj > 0 throughout is Tn .
A sign pattern is spectrally arbitrary if it realizes every monic real characteristic
polynomial of its order. Drew, Johnson, Olesky and van den Driessche [6, Conjecture 2
and Theorem 9] conjectured minimal spectral arbitrariness for Tn and proved spectral
arbitrariness for 2 ≤ n ≤ 7. Their Section 6 also identifies the patterns H and F , here
the words (−, +, −) and (+, −, −, +) of orders four and five. For order four see also [2, 8].
Elsner, Olesky and van den Driessche [7, Theorem 3.1] extended the range for Tn through
16 by computer algebra. Garnett and Shader [9] proved spectral arbitrariness for all
n, with an explicit nilpotent construction in [3]. This settles the existence question in
Tyaglov’s AIM Problem 2.4 [1] after changing the determinant convention and reversing
and transposing.
We solve the inverse problem for the entire antipodal class. The central observation is
that changing the sign at just one end gives a second polynomial whose reflected product
differs from the first by a constant. For the zero spectrum this turns the classification
into a choice of roots of unity and a test for missing pivots. For other spectra the same
identity explains the change from uniqueness to exponential multiplicity when a single
edge changes sign.
1


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

2 Two polynomials determine the path
For a monic polynomial of degree n we index coefficients from the leading term. Put
P (z) = det(zI − A),

Q(z) = det(zI − A(a, −b, x)),

c = 4ab

n−1
Y

xj .

j=1

Thus P1 = a − b and Q1 = a + b. Fix the real monic P and real c ̸= 0. Define F(P, c) to
consist of the real monic Q of degree n with
Q(z)Q(−z) = P (z)P (−z) + c,

Q1 > |P1 |.

(1)

For each such factor start with
b = (Q1 − P1 )/2,

a = (Q1 + P1 )/2,

Wn = (Q + P )/2,

Wn−1 = (Q − P )/(2b).

For k = n, n − 1, . . . , 2, take U = Wk − zWk−1 . Require degree exactly k − 2, set xk−1 to its
leading coefficient and set Wk−2 = U/xk−1 . Reject a factor at the first failed requirement.
Theorem 1. The surviving factors give exactly the matrices with data P, c, once each. If
Q(z) and Q(−z) are coprime, the coefficient map (a, b, x) 7→ (P, c) has invertible differential
at the corresponding realization (a, b, x). In this map we omit the leading coefficient of P ,
so that source and target both have dimension n + 1.
Proof. For a matrix, let Wk be the leading characteristic polynomial of size k after setting
the final diagonal entry of the full matrix to zero. Expansion along the last row, as in
[6, Theorem 13], gives W0 = 1, W1 = z + a and Wk = zWk−1 + xk−1 Wk−2 for 2 ≤ k ≤ n.
Thus P, Q = Wn ∓ bWn−1 , respectively. Write
[F, G] = F (z)G(−z) + F (−z)G(z).
The recurrence gives [Wk , Wk−1 ] = xk−1 [Wk−1 , Wk−2 ]. Its first value is 2a. Multiplying the
last value by 2b proves (1).
Conversely the initial bracket is c/(2b). Every successful division preserves constancy
and nonvanishing of the bracket. Indeed the degree of U is at most k − 2, since a term
in degree k − 1 would make [U, Wk−1 ] nonconstant. At the end W0 = 1 and W1 = z + a,
since the second coefficient passes unchanged down each step from Wn to W1 . This proves
the claimed inverse, including the prescribed constant by the forward identity.
In a tangent direction fixing P, c, differentiation gives [Q, Q̇] = 0. Coprimality implies
Q | Q̇, hence Q̇ = 0. The inverse just given is rational in P, Q with denominators nonzero
at the point, so all parameter derivatives vanish. The dimensions agree.

3 The exact range for the classical pattern
For a real monic P let L(P ) = P (λ)=0 | Re λ|, counting multiplicity. We first give a
criterion that will also control the sign change in Section 4.
P

2


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

Lemma 2. Suppose Q ∈ F(P, c) and Q − P has all its zeros in Re z < 0. Then the
inverse succeeds, xn−1 has sign c, and all earlier xj are positive.
Proof. Set R = Wn /Wn−1 = b(Q + P )/(Q − P ). On the imaginary axis,
Re R(it) =

bc
.
|Q(it) − P (it)|2

By the bracket calculation, R − z = O(1/z). The function H = sgn(c)(R − z) is analytic
on the closed right half plane and has strictly positive real part on its boundary. Applying
the harmonic minimum principle on increasing half disks and then the strong minimum
principle gives Re H > 0 inside. Its first term at infinity must be d/z with d > 0. Indeed
a real leading term of order z −j with j ≥ 2 would have negative real part on some interior
ray.
Thus the first division succeeds with xn−1 = sgn(c)d, and Wn−1 /Wn−2 = d/H has
strictly positive real part, also on the boundary. All zeros of Wn−2 lie on the left since
H = dWn−2 /Wn−1 . Repeat the argument with sign positive while the numerator degree is
at least two, using the constant bracket at each step.
Theorem 3. For Tn the map to P, c is a real analytic diffeomorphism onto all monic real
polynomials of degree n times c > 0. At fixed P the possible values of a + b form exactly
(L(P ), ∞), each attained once. In particular a ranges strictly above the sum of the absolute
real parts of the left half plane roots and b strictly above the analogous sum on the right.
Proof. Diagonal similarity puts the off diagonal part into real skew symmetric form. For
the flipped matrix both endpoint diagonal entries are negative. Taking the real part of
an eigenvector inner product forces every eigenvalue strictly to the left, since a zero first
coordinate would propagate. Hence Q must be the unique monic factor of the right side
of (1) with all roots on the left. This factor always exists by reflection, conjugation and
strict positivity on the imaginary axis. In detail the 2n roots split into two halves with
multiplicities. Each half is closed under conjugation. The monic polynomial on the left
half thus has real coefficients, and multiplying it by its reflection restores both the roots
and the leading term.
The left factor depends real analytically on the data. The derivative of the map
Q 7→ Q(z)Q(−z) into the even polynomials with fixed leading term has zero kernel by the
same divisibility argument as in Theorem 1. Write D = (∂c Q)/Q. Differentiating on the
axis gives 2 Re D(it) = 1/(|P (it)|2 + c). Integrating around a right half disk gives
∂c Q1 =

1 Z
dt
> 0.
2π R |P (it)|2 + c

Indeed D has no poles there, and the clockwise arc from iT to −iT contributes −iπ∂c Q1 +
o(1) by its expansion at infinity. As c ↓ 0, Q1 tends to L(P ), since it is half the sum of
absolute real parts over the 2n roots of the product. This argument includes axis roots.
As c → ∞, rescaling z = c1/(2n) w gives the limiting product (−1)n w2n + 1 after division
by c. Its roots avoid the axis, so Q1 → ∞.
3


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

Now Q1 > L(P ) ≥ |P1 |. The function P/Q has modulus strictly below one on the
imaginary axis and tends to one at infinity. The maximum principle on half disks and
strictness give |P/Q| < 1 in the right half plane. Lemma 2 applies. The inverse is analytic
by Theorem 1. The endpoint statements follow from a − b = P1 .

4 A sharp multiplicity after one sign change
Call the word with xn−1 < 0 and all preceding xj > 0 the last sign change. We first
construct the largest possible fiber. We then characterize the spectra for this word.
Theorem 4. For fixed P and c ̸= 0 there are at most 2n−1 normalized real matrices, even
over all words together. For every n ≥ 2 there is an open set of data with c < 0 attaining
this bound within the single word xj > 0 for j < n − 1, xn−1 < 0.
Proof. In the product in (1), each nonzero pair of opposite roots of multiplicity d at each
root gives d + 1 ≤ 2d ways to split its multiplicities. Zero has a forced split. There are at
most 2n monic factors, paired by Q(z) 7→ (−1)n Q(−z). This negates Q1 , so at most half
qualify.
For sharpness take 0 < r1 < · · · < rn−1 , M >
P (z) = (z − M )

Y

(z + rj ),

P

rj , and set

h(y) = (M 2 − y)

j<n

Y

(rj2 − y).

j<n

Choose M, r2 , . . . , rn−1 fixed with the strict sum condition at r1 = 0. We will take r1 small
and then c = −D with D > 0 small.
Let sj (D) be the ordered positive square roots of the roots of h(y) = D. These are
analytic near zero, since the roots at D = 0 are simple and positive. The function
P
B(D) = sn (D) − j<n sj (D) has B(0) = |P1 | and
B ′ (0) =

X
1
1
.
−
′
2
2M h (M ) j<n 2rj h′ (rj2 )

Only the term indexed by one diverges as r1 ↓ 0, and it tends to positive infinity. Fix r1
so the derivative is positive. For small D > 0, every factor
Q(z) = (z + sn )

Y

(z ± sj )

j<n

has Q1 ≥ B(D) > |P1 |.
We use the following observation for arbitrary data satisfying (1) with c < 0 and P
having exactly one root in the open right half plane. On the imaginary axis |Q| < |P |.
For 0 < t < 1, P − tQ has exactly one right half plane root by Rouché’s theorem on a
sufficiently large half disk, since Q/P → 1. As t ↑ 1 exactly one root escapes to infinity
since the limiting degree is n − 1. This follows also by reversing the polynomial, where
zero is a simple limiting root. The escaping root is real and tends to positive infinity by
the root sum (tQ1 − P1 )/(1 − t). No finite limit is on the axis. Lemma 2 thus gives exactly
the desired signs. In our construction the product roots are simple, so all these inverses
persist on a common neighborhood by Theorem 1.
4


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

Which spectra occur. The last sign change realizes precisely the monic P with one
right half plane root and all others strictly on the left. Indeed c < 0 excludes axis roots by
(1). As xn−1 tends to zero the matrix splits into a block triangular matrix with diagonal
blocks of sizes n − 1 and one. The first is strictly stable by the same eigenvector argument
as for Theorem 3, using the left endpoint alone. The second is b > 0. Continuity therefore
fixes the count. Conversely, given such P , for small D > 0 the product P (z)P (−z) − D
remains positive on the axis. Choose its monic left factor. Then Q1 → L(P ) > |P1 |, so
the observation above and Lemma 2 apply.
An integral example. Take P = (z + 10)(z + 19)(z − 27) = z 3 + 2z 2 − 593z − 5130 and
Q
c = −14414400. In the table Q = 3j=1 (z + uj ). All four inverses have integral entries.
u1

u2

u3

a

b

x1

x2

−6

23

25

22

20

42

−195

6 −23

25

5

3

280

−858

6

23 −25

3

1

840

−1430

6

23

28

26

165

−30

25

For example, the middle coefficients of P are a − b and x1 + x2 − ab, and its constant is
ax2 − bx1 . The flip replaces b by −b, giving a direct check of all four rows.

5 Which words realize every spectrum?
Positive scaling by s followed by normalization sends (a, b, x) to (sa, sb, s2 x). We call the
resulting class a ray. For P = z n , c = Q(0)2 > 0, so exactly one point on each ray has
c = 1. Write qj = Qj , padding by zeros for j > n, and define
∆0 = 1,

∆k = det(q1+i+j )0≤i,j<k

(1 ≤ k ≤ n).

Theorem 5. Form the real monic factors satisfying
Q(z)Q(−z) = 1 + (−1)n z 2n .

(2)

Use one representative modulo Q(z) 7→ (−1)n Q(−z). Discard it if any ∆k vanishes. Orient
each survivor by q1 > 0. Each nilpotent ray occurs once in the list given by
a = b = q1 /2,

xn−k = −

∆k+1 ∆k−1
∆2k

(1 ≤ k < n).

A word is spectrally arbitrary exactly when it occurs here. Each such pattern is minimal
and every superpattern is spectrally arbitrary, including those with entries away from the
three diagonals.
Proof of the spectral assertions, assuming the formulas. We use the nilpotent Jacobian
method of Drew et al. [6, Observations 10 and 15], stated also in [4, Lemma 2.1]. Here
5


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

the extra coordinate c gives the required rank at every nilpotent point. The product in (2)
has simple roots, so Theorem 1 gives a local inverse near (z n , 1) at every survivor. Thus a
neighborhood of the zero coefficient vector is attained without changing the word. For
any prescribed P and large s, first realize s−n P (sz), then scale by s. Conversely spectral
arbitrariness includes nilpotence.
For a superpattern, use the same local inverse argument with the additional entries
as external variables. Keep c defined by the old entries. The derivative in the original
n + 1 variables is unchanged at zero additional entries. The implicit function theorem
permits small additional entries of any prescribed signs simultaneously with small target
coefficients. Positive scaling gives the assertion.
Deleting either loop restricts the trace to one weak sign. Deleting any directed edge
splits the characteristic polynomial into factors from diagonal blocks supported on intervals,
each with at most one loop. A remaining loop prevents nilpotence in its block by trace,
and if none remain the full trace is zero. This proves minimality.
□
Size of the test. The initial list has 2⌈n/2⌉−1 representatives. There is one binary decision
for each conjugate pair on the left and one for the real root when n is odd. Simultaneous
reversal of all decisions is reflection. None of the product roots lies on the imaginary axis.

6 Why the Hankel test is exact
We give the determinant argument to include possible failures of division. For a Laurent
P
series f (z) = j≥0 fj z −1−j with f0 = 1, put Hk (f ) = det(fi+j )0≤i,j<k , with H0 = 1. If
1/f = z − d − g(z) where g = O(1/z), then
Hk+1 (f ) = Hk (g).

(3)

Here the determinant on the right uses the same definition without any normalization. To
P
P
see this, write f (1/t) = tF (t) and g(1/t) = tG(t), so that F (t) = j fj tj , G(t) = j gj tj
P
and F (0) = 1. Since (tk+1 − uk+1 )/(t − u) = i+j=k ti uj ,
K(t, u) :=

X
tF (t) − uF (u)
=
fi+j ti uj .
t−u
i,j≥0

Thus the coefficient matrix of K is the infinite Hankel matrix of f . Let 1/F (t) = j ℓj tj ,
with ℓ0 = 1. The coefficient matrix of K(t, u)/(F (t)F (u)) is ΛHΛT , where H is the
Hankel matrix and Λ = (ℓi−j )i≥j is lower triangular with unit diagonal. Leading blocks of
ΛHΛT are the corresponding products of leading blocks, so all leading principal minors are
unchanged. Substituting z = 1/t in 1/f = z − d − g gives 1/F (t) = 1 − dt − t2 G(t). Hence
P

K(t, u)
t/F (u) − u/F (t)
t(1 − du − u2 G(u)) − u(1 − dt − t2 G(t))
=
=
F (t)F (u)
t−u
t−u
tG(t) − uG(u)
= 1 + tu
.
t−u
The two terms with d cancel. By the first display applied to G, the coefficient matrix on
the right is the direct sum of the scalar 1 and the Hankel matrix of g. Its leading block of
order k + 1 has determinant Hk (g), which proves (3).
6


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

If q1 = 0 the first minor already vanishes and no orientation gives positive endpoints.
Otherwise choose q1 > 0. Start with f = Wn−1 /P = (Q/P − 1)/q1 , so Hk (f ) = ∆k /q1k .
Then 1/f = z − b + U/Wn−1 , with U = Wn − zWn−1 . Hence H2 (f ) is exactly the
negative of the proposed first pivot, including zero on a degree drop. When it is nonzero,
g = −xn−1 Wn−2 /Wn−1 . Continue with Wn−2 /Wn−1 , now with d = 0, using the bracket at
each step. Induction gives
Hk (f ) =

k−1
Y

(−xn−j )k−j

j=1

through the first failed pivot, counted there as zero. Thus nonvanishing is necessary and
sufficient. Indeed Hk+1 Hk−1 /Hk2 = −xn−k at a successful step, and the powers of q1 cancel
in this ratio. Reflection changes qj to (−1)j qj , so it preserves the pivot ratios. This
completes the proof.
Complementary minors. Only k ≤ ⌊n/2⌋ need be checked. In fact
∆n−k = ∆n (−1)(n−1)k ∆k ,

∆n = (−1)n(n−1)/2 qnn .

(4)

Reversing the columns of the full Hankel matrix gives an upper triangular Toeplitz matrix
with first row qn , qn−1 , . . . , q1 . By (2) its inverse uses the alternating signs of that row,
starting with qn . Thus the trailing block of order k of the inverse Hankel matrix, reversing
both indices, has entries (−1)n−1−i−j q1+i+j . Jacobi’s complementary minor identity gives
(4). In particular the word and the edge magnitudes of every nilpotent realization are
symmetric under reversal of the path, by (4) and the formula in Theorem 5. This symmetry
is known. Drew et al. prove it for Tn in [6, Theorem 11] and note after Example 12 that
the proof works for arbitrary nonzero parameters. For Tn , [7, Theorem 2.1] characterizes
symmetry by the parity of the characteristic polynomial.

7 Odd orders and the prime count
Let Nn count the nilpotent rays over all words. If n = 2m + 1, put ω = exp(2πi/n). Each
real factor in (2) has
q(t) := tn Q(1/t) =

Y

(1 + εj ω j t),

εj = ε−j ∈ {1, −1}.

j∈Z/nZ

Indeed each factor chooses one root from each opposite pair, with conjugate choices paired.
Put S = {j : εj = −1}, r = |S|. Use reflection to take r ≤ m.
Theorem 6. One has N2m+1 ≤
the choices with r = m survive.

(

m
⌊m/2⌋

)

. If n is an odd prime, equality holds and precisely

Proof. Modulo tn we have
q(t) ≡

Y 1 − ωj t
j
j∈S 1 + ω t

,

since the product with all signs positive is 1 + tn . By partial fractions the positive degree
coefficients up to n − 1 are sums of r geometric sequences, so ∆m = 0 if r < m. A
7


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

symmetric set of size m uses ⌊m/2⌋ of the m pairs and includes zero exactly for odd m.
This proves the bound.
Suppose n = p is prime and r = m. Reduce in Z[ω] by sending ω to 1 in Fp , using
1 + · · · + 1 = p in the cyclotomic relation. Up to degree p − 1 the resulting series is
((1 − t)/(1 + t))m . Substituting t = u/(1 − u) turns this into (1 − 2u)m . The substitution
preserves the leading Hankel determinants starting at index one. Indeed the new entry at
i, j is
)
i+j (
j ( )( )
i X
X
X
i+j
i j
qℓ+1 =
qa+b+1 ,
ℓ
b
a=0 b=0 a
ℓ=0
a triangular congruence with diagonal one. For k ≤ m, factor out the powers of −2 and
reverse the rows. This gives
k
∆k ≡ (−2) (−1)(2) det

k2

((

m
k−i+j

))

(mod 1 − ω).
0≤i,j<k

Here is a direct check of invertibility. Multiply row y = k − i by (y + k − 1)!(m − y)!/m!,
a unit. The columns now evaluate the polynomials
k−1
Y

(y + ℓ)

ℓ=j+1

j−1
Y

(m − y − ℓ),

0 ≤ j < k.

ℓ=0

At y = −s, 0 ≤ s < k, entries with j < s vanish and those with j = s are units since
m + s < p. Thus the columns form a basis in degrees below k. Evaluation at the distinct
points 1, . . . , k is invertible. Apply (4).

8 Dyadic orders have no missing pivots
Theorem 7. Every real factor of (2) passes the minor test if and only if n is a power of
two. In those orders Nn = 2n/2−1 .
Proof. First suppose n = 2h , h ≥ 1. Choose a primitive 4nth root ζ, put η = ζ 2 , and set
w(j) = 2ν2 (j) for j > 0. All factors, even complex ones, are obtained from
q ∗ (t) =

n−1
Y

(1 + ζη j t)

j=0

by changing signs inside the linear factors. Use a valuation over 2 on the cyclotomic field,
scaled to v(2) = n. Then v(1 − η j ) = w(j) for 1 ≤ j < 2n. Indeed η j has order 2n/w(j),
and 1 minus each primitive root of that order has the same valuation. Odd geometric
sums are units since roots of order a power of two reduce to one. The product at one of
the corresponding linear factors is 2, proving the claim.
The identity (1 + ζt)q ∗ (ηt) = (1 + ζη n t)q ∗ (t) gives
∗
v(qj∗ ) − v(qj−1
) = w(n + 1 − j) − w(j).

8


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

Since w(n − i) = w(i) for 0 < i < n, summation gives v(qj∗ ) = n − w(j) for 1 ≤ j ≤ n.
Every sign change leaves the coefficients unchanged modulo 2, so the same formula holds
for every choice.
Consider ∆k for k ≤ n/2. The valuation of the term indexed by a permutation σ of
0, . . . , k − 1 is
kn −

k−1
X

w(1 + i + σ(i)),

i=0

since 1 ≤ 1 + i + σ(i) ≤ 2k − 1 < n. We show that the sum has a unique maximizer. Since
P
1 + he=1 2e−1 = 2h , every positive integer N satisfies
w(N ) = 1 +

Xd
d|N

2

,

where d runs through the powers of two with d ≥ 2. For such d, let Md (σ) count the
indices i with d | 1 + i + σ(i). Then
k−1
X

w(1 + i + σ(i)) = k +

i=0

Xd
d≥2 2

Md (σ).

(5)

Let ρd (r) be the number of elements of {0, . . . , k − 1} congruent to r modulo d. A pair
counted by Md joins a row in a class r to a column in the class d − 1 − r, so
Md (σ) ≤ Bd (k) :=

X

(

)

min ρd (r), ρd (d − 1 − r) .

(6)

r mod d

Claim. For every k ≥ 0 exactly one permutation σk of {0, . . . , k − 1} attains equality
in (6) for all d simultaneously.
The cases k = 0 and k = 1 are immediate. For k = 1 the only sum is 1, and Bd (1) = 0
because the class d − 1 contains no index. Let k ≥ 2 and let D be the largest power of
two with D ≤ 2k − 1. Then k ≤ D, and all sums 1 + i + j lie in [1, 2k − 1] ⊂ [1, 2D − 1].
Hence Md = 0 = Bd (k) for d > D. The second equality holds because d ≥ 2D ≥ 2k and
the class d − 1 − r of a row r < k then has least representative at least k. For d = D each
class contains at most one index, and D − 1 − r < k exactly when r ≥ D − k. Therefore
BD (k) = 2k − D > 0, and equality for d = D holds exactly when
σ(i) = D − 1 − i

for all i ∈ I := {D − k, . . . , k − 1}.

These 2k − D forced pairs have 1 + i + σ(i) = D. They use the rows in I and the columns
in I, because I is invariant under i 7→ D − 1 − i. The remaining rows and columns form
the square on {0, . . . , D − k − 1}, of size k ′ = D − k < k.
Now let d be a power of two with 2 ≤ d ≤ D, so that d | D. Every forced pair is
counted by Md . Thus, for σ containing the forced pairs and with restriction σ ′ to the
smaller square,
Md (σ) = (2k − D) + Md (σ ′ ).

9


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

The bounds obey the same rule. Let ιd (r) be the number of elements of I in the class r.
The invariance of I and d | D give ιd (d − 1 − r) = ιd (r). Removing I therefore lowers both
arguments of each minimum in (6) by the same amount ιd (r), and
Bd (k) =

X

ιd (r) + Bd (k ′ ) = (2k − D) + Bd (k ′ ).

r

Consequently a permutation attains all the bounds for k if and only if it consists of the
forced pairs together with a permutation of the smaller square attaining all the bounds
Bd (k ′ ) with d ≤ D. For d > D the bounds Bd (k ′ ) vanish, as d ≥ 2k ′ . By induction σk′ is
the only such permutation. This proves the claim.
By (5) and (6) every permutation has score at most k + d (d/2)Bd (k). The permutation
σk attains this value. Since every weight d/2 is positive, a permutation with the maximal
score attains equality in (6) for each d, so it equals σk . Thus exactly one term of the
determinant has the least valuation, and a sum with a unique term of least valuation is
nonzero.
P

There are n/2 conjugate pairs of choices, each with two options, and reflection identifies
pairs of factors. This proves the count. Finally, if n = ud with d > 1 odd, take any real
monic solution Qu of (2) in order u and use Qu (z d ). Such a factor exists even for u = 1,
by taking all the roots on the left. Its first coefficient vanishes, proving the converse.

9 Fields forced by the signs of the roots
The field of a ray means the field generated over Q by its normalized entries with a = b = 1.
This is the least possible field of a representative. The normalization is rational in the
original entries, and any unnormalized superdiagonal can be eliminated using products of
opposite entries.
Theorem 8. For n a power of two, every ray has degree n/2. For an odd prime p = 2m+1,
if p ≡ 3 (mod 4) every ray has degree m. If p ≡ 1 (mod 4), the degrees are exactly the
even divisors of m.
Proof. Start at c = 1. All coefficients of Q are real cyclotomic numbers. By the inverse
and the forward recurrence the field of the ray is generated by qj /q1j , since the normalizing
scale is 2/q1 . An automorphism fixes the field pointwise precisely if it takes qj to sj qj for
all j, where s is its ratio on q1 . Since qn = ±1, sn = 1. Thus a real automorphism can
only fix the choice or reflect it, and reflection is impossible in odd order.
In dyadic order the real subfield of Q(ζ) has cyclic group of order n, the units modulo
j
4n modulo sign. Indeed 5 has order n there by ν2 (52 − 1) = j + 2, immediate by successive
squaring, and no power of 5 is −1 modulo four. Its unique involution is induced by ζ 7→ −ζ
on the ambient field via exponent 1 + 2n. This reflects every choice. The subgroup fixing
the choice itself is trivial, as any nontrivial subgroup contains the involution and q1 ̸= 0.
The stabilizer of the normalized data therefore has order two.
For a prime p, take the representative with r = m in Section 7. The group F×
p acts
by multiplication on S. Its stabilizer contains {±1}, and its order divides both 2m and
10


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

the size of S \ {0}, since the action on nonzero residues is free. If m is odd and m ≥ 3
this size is m − 1 > 0, and gcd(2m, m − 1) = 2 gives stabilizer order two. For p = 3 the
set S \ {0} is empty and the divisibility says nothing, but then F×
3 = {±1} is itself the
stabilizer, again of order two. In both cases the degree is 2m/2 = m. If m is even the size
is m, so the index is even and divides m. For any such index d, take the inverse image of
d/2 consecutive elements in the cyclic quotient of order d. This subset is invariant under
negation since the kernel has even order. Its stabilizer in the quotient is trivial, by the
unique start of the selected interval. Theorem 6 realizes it.
Example. Order thirteen allows degrees two and six. In order eleven every normalized
ray generates a field of degree five. For the positive word the uniqueness in Theorem 3
concerns real realizations at fixed product and imposes no rationality.

10 A census through order sixteen
Two different root choices can give the same word. Table 1 counts rays, distinct words,
and the maximum number of rays in a single word, in that order. The word uses signs of
xj , opposite to the actual subdiagonal signs.
n Rays

Words

Max

n Rays

Words

Max

2

1

1

1

10

15

11

2

3

1

1

1

11

10

7

2

4

2

2

1

12

30

16

3

5

2

2

1

13

20

12

4

6

3

3

1

14

56

25

4

7

3

3

1

15

32

16

5

8

8

6

2

16

128

56

6

9

6

5

2

Table 1: Nilpotent rays, spectrally arbitrary words, and the largest number of rays in one
word.
Proposition 9 (computer assisted). For 2 ≤ n ≤ 16 the number Nn of nilpotent rays, the
number of spectrally arbitrary words, and the largest number of rays in a single word are
the entries of Table 1. The rays themselves, each with its root choice and its word, are
those listed in Appendix B. For n = 15 exactly three of the 35 choices with r = m = 7 of
Section 7 fail the minor test, namely
S = {0, ±1, ±4, ±5},

S = {0, ±2, ±5, ±7},

S = {0, ±3, ±5, ±6}

modulo 15. Their first vanishing minors are ∆2 , ∆2 and ∆4 , respectively.
11


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

Proof. Theorems 6 and 7 already give the Rays column for odd primes and powers of two.
We give short certificates for the six other orders, then verify every assignment of a word
or a first zero to a factor. No earlier result uses the table.
Representatives. Put θ = π/(2n), ζ = exp(iθ) and α = ζ + ζ −1 . Pairing conjugate
roots in (2) gives the following factors of q(t) = tn Q(1/t), one for each 0 ≤ j < ⌊n/2⌋.
1 + ej (ζ hj + ζ −hj )t + t2 ,

hj = n − 2j − 1,

ej ∈ {1, −1}.

In odd order include 1 + e⌊n/2⌋ t as well. Indeed the numbers ±ζ ±hj account for all nonreal
roots, leaving just ±1 in odd order. Reflection reverses every sign, so we take e0 = 1. This
gives 2⌈n/2⌉−1 strings per order and 509 in total. We orient the factors only after the minor
test.
In odd order n = 2m + 1, write l = m − j. Then ζ 2l = (−1)l ω k with 2k ≡ l mod n.
Thus the pair ±k belongs to S of Section 7 exactly when ej (−1)l = −1. The last sign is
the sign at zero. Complement S if necessary to have |S| ≤ m.
Six modular lower bounds. A primitive root of unity of order d can be sent to any
d
element g of the same order in F×
p . Indeed p ∤ d and X − 1 has simple roots, so g is a
root of the reduced cyclotomic polynomial Φd . This defines a ring map on the cyclotomic
integers. A nonzero image certifies nonvanishing.
In even order take d = 4n, send ζ to g and use the strings above.
( In)odd order use
m
Section 7 directly with d = n, sending ω to g. It suffices to take the ⌊m/2⌋
balanced sets.
For example, the input [1, 4, 5] at n = 15 selects 0 and the three pairs ±1, ±4, ±5.
For each input form the Hankel matrix of order ⌊n/2⌋ modulo p. If its top left entry u
is zero, stop. Otherwise record a pass at this step and replace the matrix by the smaller
matrix
(
)
u r
7−→ uB − vr.
v B
For j ≥ 1 the new leading minor of size j is uj−1 times the old one of size j + 1, by
elimination. Thus passing all steps certifies every required minor by (4). Here are the
complete parameters and pass counts. The primes are small enough for trial division, and
the orders follow by checking g d = 1 and g d/ℓ ̸= 1 for each prime ℓ | d.
g

Inputs

Passes

6 24 73 52
9 9 19 4
10 40 41 6
12 48 97 25
14 56 113 9
15 15 61 12

4
6
16
32
64
35

3
6
15
30
56
32

n

d

p

Lean declaration
sixTenResidues
nineResidues
sixTenResidues
twelveResidues
fourteenResidues
fifteenResidues

The declarations evaluate the indicated finite lists by kernel reduction. In Appendix A,
extendQ multiplies by a quadratic, choosePairs branches on inclusion of the next pair,
and passes iterates the displayed operation. These counts give lower bounds only.
12


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

Matching upper bounds. For n = 9 Theorem 6 suffices. For 6, 10, 12, 14, respectively,
the choices
Q2 (z 3 ), Q2 (z 5 ), Q4 (z 3 ), Q2 (z 7 )
have q1 = 0, as in Theorem 7. They account for 1, 1, 2, 1 failures modulo reflection. For 14,
start from the last choice and reverse any one of the seven quadratic signs. The seven new
choices are distinct even modulo reflection, since two single changes agree at five positions.
The original reversed polynomial is one modulo t7 . For a changed quadratic 1 + ut + t2 ,
u ̸= 0, the new reversed polynomial satisfies
q(t) ≡

1 − ut + t2
1 + ut + t2

(mod t7 ).

Thus q1 = −2u, ∆2 = −4u2 , and ∆3 = 0 since qi+3 + uqi+2 + qi+1 = 0 for 0 ≤ i ≤ 2. This
accounts for all eight exclusions and gives N14 = 56.
For 15, consider the first set in the proposition. Write vj = ω j + ω −j , A = j∈S ω j and
P
B = j∈S ω 3j . Then A = −v6 ̸= 0, since adjoining ±6 gives three complete residue classes
modulo five. Also B = 3 + 2v3 . Since 1 + v3 + v6 = 0 and v63 = v3 + 3v6 , we have B = A3 .
The formal logarithm of the product in Section 7 gives
P

log q(t) ≡ −2At − 23 Bt3

(mod t4 ),

q1 = −2A,

∆2 = 43 A(B − A3 ) = 0.

Multiplication by two modulo 15 carries this set to the second, so the same first zero
follows by conjugacy under ω 7→ ω 2 .
The third set consists of the residues divisible by three or five. Cancelling the common
index zero once gives
q(t) = (1 + t15 )

(1 − t3 )(1 − t5 )(1 + t)
.
(1 + t3 )(1 + t5 )(1 − t)

It begins with 1, 2, 2, 0, −2, −4, −4, −2, giving leading minors 2, −4, 8, 0. The first and
fourth rows of the Hankel matrix of order four sum to the third. Thus N15 ≤ 35 − 3 = 32
by hand. Together with the modular bounds this completes the Rays column and identifies
all three balanced failures.
Words and multiplicities. For a survivor, compute sgn xn−k = − sgn(∆k+1 ∆k−1 ) for
k = n − 1, . . . , 1. Group the surviving strings by this word. If bw is the size of the group
for w, the entries in the three columns are
X
w

bw ,

#{w : bw > 0},

max bw .
w

For instance, in order eight the strings (+, −, −, −) and (+, +, −, +) both give
(+, +, −, +, −, +, +). The group sizes can also be checked by frequency. In order 12, the
numbers of words of multiplicity one, two and three are 8, 2, 6, giving 8 + 2 + 6 = 16
words and 8 + 4 + 18 = 30 rays. In orders 14 and 15 the corresponding lists in increasing
multiplicity are (9, 4, 9, 3) and (9, 3, 1, 1, 2). Appendix B gives every group and each
rejected string with its first zero. Two computations certify this partition.
13


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

Exact computation in a power basis. The program exact.py in Appendix C uses
C0 = 2, C1 = X, Cj+1 = XCj − Cj−1 , so Cj (α) = 2 cos(jθ). The minimal polynomial Fn
of α follows recursively from
Cn (X) =

Fd (X).

Y
d|n
n/d odd

Indeed the roots of Cn are the sums of a root of unity and its inverse, of orders 4d as
indicated, each inverse pair occurring once. The primitive pairs of each order form one
Galois orbit. All coefficients and minors lie in Z[α]. The program checks (2), expands the
minors over column subsets and reduces modulo Fn . A zero remainder is equivalent to
exact vanishing.
For the sign of a nonzero remainder f (X) = aj X j , isolate α initially in (2 − 4/n2 , 2).
The inequalities 4u2 /π 2 ≤ 2(1 − cos u) ≤ u2 on [0, π] show that this interval contains α
and no other root of Cn , since π 2 /4 < 4 < 9. Bisect using the sign of Cn . On [L, R] accept
the sign of f (L) only if
X
|f (L)| > (R − L)
j|aj |2j−1 .
P

j≥1

The sum bounds |f | on this interval, so the sign is certified.
′

For each of the 317 survivors, forward in verify.py also takes s = ±2∆1 · · · ∆n−1 ,
with sign chosen so sq1 > 0. The endpoints sq1 /2 and edges s2 xj are integral over Z and
belong to Z[α] by cancellation. A negative s incorporates reflection followed by positive
scaling. The program checks the edge signs directly and verifies by the recurrence of
Section 2 that the two polynomials are z n and sn Q(z/s), coefficient by coefficient. This
checks every listed realization independently of the minor test used to construct it.
Independent check by residues and intervals. The program second.py uses neither
the power basis nor (4). It checks the entire partition as follows.
1. For each of the two pairs p, g per order in Appendix B, take d = 4n and use the
same ring map as above. Eliminate without row exchanges on the full Hankel matrix
until the first zero pivot or the end. For each survivor all n pivots are nonzero. For
each failure both runs certify all minors before the indicated first zero.
2. To prove a putative zero ∆ of order k, write ∆ = D(ζ) with D ∈ Z[X] of degree below
φ(d). For each prime used, evaluate this minor by elimination with row exchanges
at every g a with a a unit modulo d. If all images vanish, D has φ(d) distinct roots
modulo p, so all its coefficients are divisible by p. For distinct such primes of product
M , a nonzero ∆ would therefore have absolute norm at least M φ(d) . Every conjugate
of qj is an elementary symmetric function of n numbers of modulus one. Thus each
conjugate of ∆ has modulus at most k! 2nk . Taking M > k! 2nk forces ∆ = 0. The
program does this for all 192 failures using successive primes congruent to 1 modulo
d above 106 .
3. For each survivor run the division in Section 2 with outward rounded intervals of
512 fractional bits. Consecutive partial sums of the arctangent series in Machin’s
14


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

formula enclose π. Taylor sums through indices 80 and 81 at the enclosed angle’s
endpoints bound cosine by monotonicity and the alternating remainder. The bracket
identity forces the leading cancellation at each division. The intervals for q1 and
every pivot exclude zero. If q1 < 0, reflection replaces each Wj (z) by (−1)j Wj (−z),
leaving all pivots unchanged. Thus their signs give the word. An interval containing
zero never certifies vanishing.
The two methods agree on each of the 509 strings. In total 317 rays occur in 166 distinct
words. Table 1 is generated by counting the members of the groups in Appendix B.

11 Verification and scope
Reproducing the calculation. The PDF attachment Wave132Proofs.zip contains
the complete proof sources, Python programs, input data and manuscript sources. Save
it from the attachments panel, or use Poppler’s pdfdetach with its save option and
attachment number 1. In an empty directory unpack the archive and run bash check.sh.
The same command works from the separate review package. The file CERTIFICATE.md
lists prerequisites and individual commands. The following SHA256 digests identify the
principal files.
Antipodal.lean
Audit.lean
exact.py
second.py
verify.py
test_antipodal.py
certificate.json

453 lines
37 lines
252 lines
376 lines
457 lines
362 lines
1402 lines

5fc366e663c8ee013fc5b4f3369007d533082989afac19aae0b08b8fad07b1e3
6e9d1822cb0dc3ef91d90b525c83798ea9625dd50923ac81ffb39f9116fc53fa
39b64e5fea30624c8dbae04428029d3e8d3582d48772ec7ae815e28fda595be4
eb7e8573170f923022665f7d3cf83fa8b14200957dfda3a0445d18b1eeed5856
9f5808400e56d02f4f71dcc728ad6ee54d5a46cb73fbee21843c76ed74194a17
63168b77248c313500c068051afc94ce3f8fe93c0678c41b12fe1768df437f24
545f0a0794099c9df89be1bc3856784b98d43a361d55785e5773ba7618f60ea3

For the census alone, python3 verify.py uses only the Python 3.12 standard library. It
reconstructs the partition before comparing it with certificate.json. The arithmetic
uses integers and rational fractions, including integer bounds for the intervals. A syntax
check rejects floating point literals, true division and a list of inexact operations. The
28 tests in test_antipodal.py also check rejection of corrupted data. Appendix B gives
the partition and Appendix C the full source of the first census algorithm. For example,
census(14) returns the word groups and rejected strings as well as 56, 25, 4.
Formal scope. The general results of Sections 2 to 9 have proofs on paper. Proposition 9
is computer assisted. The file Antipodal.lean checks integer identities and the finite
modular calculations in Section 10. It imports only Init and has no Lake dependencies.
The pinned toolchain is leanprover/lean4:v4.36.0. The script builds with warnings
fatal, runs Audit.lean to print all axiom dependencies and replays the proofs. The
35 theorems use only propext and Quot.sound among the standard axioms, with no
admissions or native evaluation. Appendix A prints their statements and definitions. The
names in namespace Antipodal are
crossStep, reflectedContinuants, flipStep, reflectedProduct, edgeProduct,
noCommonZero, nilScalePositive, leading, firstCoeff, peelCoeff, lastEdge,
rowsUnique, inverseUnique, valueUp, rowsTail, rowsValue, endValue,
coefficientProduct, cubicRows, fourWitnesses, cubicProducts, kernelSplit,
15


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

pathExpansion, cubicDet, cubicLevel, fifteenQuotient, fifteenUnit,
fifteenMinors, fifteenRows, minor4Dependent, sixTenResidues, twelveResidues,
fourteenResidues, nineResidues, fifteenResidues.
• reflectedProduct proves the product identity in (1) for the integer recurrence at
integer arguments. coefficientProduct proves the identity for evaluations of the
coefficient streams. With nonzero parameters, noCommonZero excludes a shared
integer zero and nilScalePositive gives c > 0 when P (0) = 0.
• inverseUnique proves uniqueness for two integer parameter lists of equal length
with identical P, Q coefficient streams and nonzero b and edges in the first list. It
does not assert uniqueness from P, c.
• kernelSplit proves the cleared numerator identity used in (3). The cubic
declarations check the four integral witnesses, including the expansion of a
determinant of order three at arbitrary integer arguments.
• fifteenQuotient, fifteenUnit, fifteenMinors, fifteenRows and
minor4Dependent check the rational example by coefficient lists and explicit minor
formulas.
• The five declarations ending in Residues check the six pass counts. In particular
fifteenResidues computes the three excluded triples modulo 61. The
specialization argument, elimination criterion and exact vanishing proofs are in
Section 10.
The formalization does not include the general matrix, analytic, Hankel or field
arguments, the full classification, or the real sign computations for Words and Max.
Further finite checks. As additional checks the verifier reconstructs 762 integer paths
from their two polynomials and compares 948 determinants with the permutation formula.
It compares the congruence for ∆k in the proof of Theorem 6 with direct elimination for all
odd primes up to 43. It confirms by exhaustive search that the maximizer in the proof of
Theorem 7 is unique for k ≤ 16. It evaluates the derivative B ′ (0) of Section 4 for explicit
rational data in orders 2 to 21. It computes the field degree of every ray in Appendix B
from the Galois action and compares with Theorem 8.
Related methods. The factorization and extraction in Section 3 are related to classical
insertion loss synthesis [5]. The triangular series argument is a form of the continued
fraction method for Hankel determinants. The passage from a regular nilpotent point
to all spectra and to superpatterns is the nilpotent Jacobian method [6, 4], as stated in
Section 5. The low rank analysis of [7] concerns inertia and eigenvalue multiplicities. Its
Theorem 3.1 asserts existence for Tn without fixing c or counting the realizations. In [10,
formula (5.12), Theorems 5.4 and 5.5] (preprint numbering), Kozhan and Tyaglov change
entries (1, 1) and (2, 1) of a Jacobi matrix. Their inverse statements use that model and
additional real data. Theorem 3 fixes the spectrum and c for the path with two endpoint
loops. The classification in Theorem 5 concerns arbitrary nonzero edge products on this
path. It leaves the general tree question of [6] open.
16


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

References
[1] M. Tyaglov. Problem 2.4, Matrix theory. AIM workshop on stability, hyperbolicity, and zero
localization of functions, December 2011.
[2] M. Arav, F. Hall, Z. Li, K. Kaphle and N. Manzagol. Spectrally arbitrary tree sign patterns of order
4. Electron. J. Linear Algebra 20 (2010), 180 to 197.
[3] A. Behn, K. R. Driessel, I. R. Hentzel, K. A. Vander Velden and J. Wilson. Some nilpotent, tridiagonal
matrices with a special sign pattern. Linear Algebra Appl. 436 (2012), 4446 to 4450.
[4] T. Britz, J. J. McDonald, D. D. Olesky and P. van den Driessche. Minimal spectrally arbitrary sign
patterns. SIAM J. Matrix Anal. Appl. 26 (2004), 257 to 271.
[5] S. Darlington. Synthesis of reactance 4 poles which produce prescribed insertion loss characteristics.
J. Math. Phys. 18 (1939), 257 to 353.
[6] J. H. Drew, C. R. Johnson, D. D. Olesky and P. van den Driessche. Spectrally arbitrary patterns.
Linear Algebra Appl. 308 (2000), 121 to 137.
[7] L. Elsner, D. D. Olesky and P. van den Driessche. Low rank perturbations and the spectrum of a
tridiagonal sign pattern. Linear Algebra Appl. 374 (2003), 219 to 230.
[8] Y. Gao and Y. Shao. Potentially nilpotent tridiagonal sign patterns of order 4. Electron. J. Linear
Algebra 31 (2016), 706 to 720.
[9] C. Garnett and B. L. Shader. A proof of the Tn conjecture. Centralizers, Jacobians and spectrally
arbitrary sign patterns. Linear Algebra Appl. 436 (2012), 4451 to 4458.
[10] R. Kozhan and M. Tyaglov. A generalized Hermite Biehler theorem and non Hermitian perturbations
of Jacobi matrices. J. Math. Anal. Appl. 536 (2024), 128241. Preprint arXiv:2302.07018.

17


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

A Lean definitions and theorem statements
These declarations are generated from Antipodal.lean. Definitions are printed in full.
Each theorem is printed up to the beginning of its proof. The ASCII hyphen of the source
is printed as a minus sign in all listings of this paper. Lists of edges are read from right to
left, so the head of the list is xn−1 .
import Init
namespace Antipodal
/− Read the edge list from right to left. The two entries of a state
for a path of size k are W_k and W_(k−1). −/
def chain (a z : Int) : List Int → Int × Int
| [] => (z + a, 1)
| x :: xs =>
let w := chain a z xs
(z * w.1 + x * w.2, w.1)
def cross (u v : Int × Int) := u.1 * v.2 + v.1 * u.2
def P (a b z : Int) (xs : List Int) :=
(chain a z xs).1 − b * (chain a z xs).2
def Q (a b z : Int) (xs : List Int) :=
(chain a z xs).1 + b * (chain a z xs).2
theorem crossStep (z x u v s t : Int) :
cross (z * u + x * v, u) (−z * s + x * t, s) =
x * cross (u,v) (s,t)
theorem reflectedContinuants (a z : Int) (xs : List Int) :
cross (chain a z xs) (chain a (−z) xs) = 2 * a * xs.prod
theorem flipStep (b u v s t : Int) :
(u + b * v) * (s + b * t) − (u − b * v) * (s − b * t) =
2 * (b * cross (u,v) (s,t))
theorem reflectedProduct (a b z : Int) (xs : List Int) :
Q a b z xs * Q a b (−z) xs − P a b z xs * P a b (−z) xs =
4 * a * b * xs.prod
theorem edgeProduct (xs : List Int) (h : ∀ x ∈ xs, x ̸= 0) : xs.prod ̸= 0
theorem noCommonZero (a b z : Int) (xs : List Int) (ha : a ̸= 0) (hb : b ̸= 0)
(hx : ∀ x ∈ xs, x ̸= 0) (hp : P a b z xs = 0) : Q a b z xs ̸= 0
theorem nilScalePositive (a b : Int) (xs : List Int) (ha : a ̸= 0) (hb : b ̸= 0)
(hx : ∀ x ∈ xs, x ̸= 0) (hp : P a b 0 xs = 0) : 0 < 4 * a * b * xs.prod
/− Descending coefficient streams with zero padding. −/
abbrev Coeff := Nat → Int
def low (a : Int) : Coeff
| 0 => 1
| 1 => a
| _ => 0
def up (x : Int) (u v : Coeff) : Coeff
| 0 => u 0
| 1 => u 1
| j+2 => u (j+2) + x * v j

18


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

def rows (a : Int) : List Int → Coeff × Coeff
| [] => (low a, low 0)
| x :: xs =>
let w := rows a xs
(up x w.1 w.2, w.1)
def endRow (a b : Int) (xs : List Int) : Coeff
| 0 => 1
| j+1 => (rows a xs).1 (j+1) + b * (rows a xs).2 j
theorem leading (a : Int) (xs : List Int) :
(rows a xs).1 0 = 1 ∧ (rows a xs).2 0 = 1 ∧ (rows a xs).1 1 = a
theorem firstCoeff (a b : Int) (xs : List Int) :
endRow a b xs 1 = a + b
theorem peelCoeff (a x : Int) (xs : List Int) (j : Nat) :
(rows a (x :: xs)).1 (j+2) − (rows a (x :: xs)).2 (j+2)
= x * (rows a xs).2 j
theorem lastEdge (a x : Int) (xs : List Int) :
(rows a (x :: xs)).1 2 − (rows a (x :: xs)).2 2 = x
theorem rowsUnique (a : Int) (xs ys : List Int)
(hx : ∀ x ∈ xs, x ̸= 0) (hl : xs.length = ys.length)
(hu : ∀ j, (rows a xs).1 j = (rows a ys).1 j)
(hv : ∀ j, (rows a xs).2 j = (rows a ys).2 j) : xs = ys
theorem inverseUnique (a b c d : Int) (xs ys : List Int)
(hb : b ̸= 0) (hx : ∀ x ∈ xs, x ̸= 0) (hl : xs.length = ys.length)
(hp : ∀ j, endRow a (−b) xs j = endRow c (−d) ys j)
(hq : ∀ j, endRow a b xs j = endRow c d ys j) :
a = c ∧ b = d ∧ xs = ys
def value (f : Coeff) (z : Int) : Nat → Int
| 0 => f 0
| j+1 => z * value f z j + f (j+1)
theorem valueUp (u v : Coeff) (x z : Int) (k : Nat) :
value (up x u v) z (k+2) = value u z (k+2) + x * value v z k
theorem rowsTail (a : Int) (xs : List Int) (i : Nat) :
(rows a xs).1 (xs.length+i+2) = 0 ∧ (rows a xs).2 (xs.length+i+1) = 0
theorem rowsValue (a z : Int) (xs : List Int) :
value (rows a xs).1 z (xs.length+1) = (chain a z xs).1 ∧
value (rows a xs).2 z xs.length = (chain a z xs).2
theorem endValue (a b z : Int) (xs : List Int) (k : Nat) :
value (endRow a b xs) z (k+1) =
value (rows a xs).1 z (k+1) + b * value (rows a xs).2 z k
theorem coefficientProduct (a b z : Int) (xs : List Int) :
let k := xs.length + 1
let p := endRow a (−b) xs
let q := endRow a b xs
value q z k * value q (−z) k − value p z k * value p (−z) k =
4 * a * b * xs.prod
/− A common spectrum and common product on one mixed sign pattern. −/
def cubic (a b x y : Int) : Prop :=
a > 0 ∧ b > 0 ∧ x > 0 ∧ y < 0 ∧
a − b = 2 ∧ x + y − a * b = −593 ∧
a * y − b * x = −5130 ∧ 4 * a * b * (y * x) = −14414400

19


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

theorem cubicRows (a b x y : Int) (h : cubic a b x y) :
endRow a (−b) [y,x] 0 = 1 ∧ endRow a (−b) [y,x] 1 = 2 ∧
endRow a (−b) [y,x] 2 = −593 ∧ endRow a (−b) [y,x] 3 = −5130 ∧
4 * a * b * [y,x].prod = −14414400
theorem fourWitnesses :
cubic 22 20 42 (−195) ∧ cubic 5 3 280 (−858) ∧
cubic 3 1 840 (−1430) ∧ cubic 28 26 165 (−30) ∧
([22,5,3,28] : List Int).Nodup
theorem cubicProducts :
10^2 + 19^2 + 27^2 = (6^2 + 23^2 + 25^2 : Int) ∧
(10*19)^2 + (10*27)^2 + (19*27)^2 =
((6*23)^2 + (6*25)^2 + (23*25)^2 : Int) ∧
(6*23*25)^2 − (10*19*27)^2 = (−14414400 : Int)
/− The step at a nonzero pivot in the generating function proof. −/
theorem kernelSplit (t u d g h : Int) :
t * (1 − d*u − u*u*h) − u * (1 − d*t − t*t*g) =
t − u + t*u*(t*g − u*h)
/− A direct determinant check independent of the path recurrence. −/
def det3 (a b c d e f g h i : Int) : Int :=
a*e*i + b*f*g + c*d*h − c*e*g − b*d*i − a*f*h
def pathDet (a b x y z : Int) :=
det3 (z+a) (−1) 0 x z (−1) 0 y (z−b)
theorem pathExpansion (a b x y z : Int) :
pathDet a b x y z = z*z*z + (a−b)*(z*z) + (x+y−a*b)*z + (a*y−b*x)
theorem cubicDet (a b x y z : Int) (h : cubic a b x y) :
pathDet a b x y z = z*z*z + 2*(z*z) + (−593)*z + (−5130)
theorem cubicLevel (z : Int) :
let target := z*z*z + 2*(z*z) + (−593)*z + (−5130)
pathDet 22 20 42 (−195) z = target ∧
pathDet 5 3 280 (−858) z = target ∧
pathDet 3 1 840 (−1430) z = target ∧
pathDet 28 26 165 (−30) z = target
/− Section 10. Polynomials in t as coefficient lists, constant term first. −/
def addL : List Int → List Int → List Int
| [], ys => ys
| xs, [] => xs
| x :: xs, y :: ys => (x + y) :: addL xs ys
def mulL : List Int → List Int → List Int
| [], _ => []
| x :: xs, ys => addL (ys.map (x * · )) (0 :: mulL xs ys)
/− Substitute the negative of t. −/
def altL : List Int → List Int
| [] => []
| [x] => [x]
| x :: y :: xs => x :: (−y) :: altL xs
/− The polynomial 1 + s t^k. −/
def binom (k : Nat) (s : Int) : List Int := 1 :: (List.replicate (k−1) 0 ++ [s])
/− The rational factor of order fifteen. Entry j is q_j. −/
def q15 : List Int := [1, 2, 2, 0, −2, −4, −4, −2, 2, 4, 4, 2, 0, −2, −2, −1]

20


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

/− It is the quotient displayed in Section 10, after clearing denominators. −/
theorem fifteenQuotient :
mulL q15 (mulL (mulL (binom 3 1) (binom 5 1)) (binom 1 (−1))) =
mulL (mulL (mulL (binom 15 1) (binom 3 (−1))) (binom 5 (−1))) (binom 1 1)
/− It solves q(t) q(−t) = 1 − t^30, the unit equation in order fifteen. −/
theorem fifteenUnit : mulL q15 (altL q15) = binom 30 (−1)
/− Hankel entry q_(1+i+j), with zero padding beyond the degree. −/
def hank (q : List Int) (i j : Nat) : Int := q.getD (1+i+j) 0
def minor2 (q : List Int) : Int :=
hank q 0 0 * hank q 1 1 − hank q 0 1 * hank q 1 0
def minor3 (q : List Int) : Int :=
det3 (hank q 0 0) (hank q 0 1) (hank q 0 2)
(hank q 1 0) (hank q 1 1) (hank q 1 2)
(hank q 2 0) (hank q 2 1) (hank q 2 2)
/− Expansion of the leading minor of order four along its last row. −/
def minor4 (q : List Int) : Int :=
hank q 3 1 * det3 (hank q 0 0) (hank q 0 2) (hank q 0 3)
(hank q 1 0) (hank q 1 2) (hank q 1 3)
(hank q 2 0) (hank q 2 2) (hank q 2 3)
− hank q 3 0 * det3 (hank q 0 1) (hank q 0 2) (hank q 0 3)
(hank q 1 1) (hank q 1 2) (hank q 1 3)
(hank q 2 1) (hank q 2 2) (hank q 2 3)
+ hank q 3 3 * det3 (hank q 0 0) (hank q 0 1) (hank q 0 2)
(hank q 1 0) (hank q 1 1) (hank q 1 2)
(hank q 2 0) (hank q 2 1) (hank q 2 2)
− hank q 3 2 * det3 (hank q 0 0) (hank q 0 1) (hank q 0 3)
(hank q 1 0) (hank q 1 1) (hank q 1 3)
(hank q 2 0) (hank q 2 1) (hank q 2 3)
/− The first four leading minors are 2, −4, 8, 0. −/
theorem fifteenMinors :
hank q15 0 0 = 2 ∧ minor2 q15 = −4 ∧ minor3 q15 = 8 ∧ minor4 q15 = 0
/− The reason for the vanishing: rows one and four add up to row three. −/
theorem fifteenRows (j : Nat) (hj : j < 4) :
hank q15 0 j + hank q15 3 j = hank q15 2 j
/− A determinant of order four with a row relation of that kind vanishes. −/
theorem minor4Dependent (q : List Int)
(h : ∀ j, j < 4 → hank q 0 j + hank q 3 j = hank q 2 j) : minor4 q = 0
/− Fraction free elimination of the first row and column modulo p. −/
def condense (p : Nat) (a : List (List Nat)) : List (List Nat) :=
let r := a.headD []
a.tail.map fun v =>
List.zipWith (fun y z => (r.headD 0 * y + (p−1) * v.headD 0 * z) % p) v.tail r.tail
def passes (p : Nat) (a : List (List Nat)) : Nat → Bool
| 0 => true
| k+1 => (a.headD []).headD 0 != 0 && passes p (condense p a) k
def testLeading (p k : Nat) (q : List Nat) : Bool :=
let a := (List.range k).map fun i => (List.range k).map fun j => q.getD (1+i+j) 0
passes p a k
/− Build products of 1 + x t + t^2, allowing both signs after the first. −/
def extendQ (p x : Nat) (q : List Nat) : List Nat :=
let r := List.zipWith (fun a b => a + x*b) (q ++ [0,0]) (0 :: q ++ [0])
List.zipWith (fun a b => (a+b) % p) r (0 :: 0 :: q)

21


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

def evenTests (n p g : Nat) : Nat :=
let c := fun j => (g^(n−1−2*j) + g^(3*n+1+2*j)) % p
let k := n/2
let qs := (List.range (k−1)).foldl (fun u j =>
u.flatMap fun q => [extendQ p (c (j+1)) q, extendQ p (p−c (j+1)) q])
[extendQ p (c 0) [1]]
(qs.filter (testLeading p k)).length
theorem sixTenResidues : evenTests 6 73 52 = 3 ∧ evenTests 10 41 6 = 15
theorem twelveResidues : evenTests 12 97 25 = 30
theorem fourteenResidues : evenTests 14 113 9 = 56
/− Take r pairs from a list of representatives. −/
def choosePairs : Nat → List Nat → List (List Nat)
| 0, _ => [[]]
| _+1, [] => []
| r+1, j :: js => (choosePairs r js).map (j :: · ) ++ choosePairs (r+1) js
def oddTest (n p g : Nat) (s : List Nat) : Bool :=
let m := n/2
let q := (List.range n).foldl (fun u j =>
let neg := (j == 0 && m%2 == 1) || s.contains (min j (n−j))
let x := ((if neg then p−1 else 1) * g^j) % p
List.zipWith (fun a b => (a + x*b) % p) (u ++ [0]) (0 :: u)) [1]
testLeading p m q
def oddTests (n p g : Nat) : Nat × List (List Nat) :=
let m := n/2
let ss := choosePairs (m/2) ((List.range m).map Nat.succ)
((ss.filter (oddTest n p g)).length, ss.filter (fun s => !(oddTest n p g s)))
theorem nineResidues : oddTests 9 19 4 = (6, [])
theorem fifteenResidues :
oddTests 15 61 12 = (32, [[1,4,5], [2,5,7], [3,5,6]])
end Antipodal

22


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

B Census data
Rays and words. Each line gives a word, written as the signs of x1 , . . . , xn−1 , followed
by the strings e0 e1 · · · of all root choices that realize it. This is the complete list behind
Table 1.
n = 2: 1 ray, 1 word, maximum 1
+ : +
n = 3: 1 ray, 1 word, maximum 1
++ : ++
n = 4: 2 rays, 2 words, maximum 1
−+− : +−
+++ : ++
n = 5: 2 rays, 2 words, maximum 1
+−−+ : ++−
++++ : +++
n = 6: 3 rays, 3 words, maximum 1
−−+−− : +−+
+−+−+ : +−−
+++++ : +++
n = 7: 3 rays, 3 words, maximum 1
−+−−+− : ++−−
+−++−+ : +−−+
++++++ : ++++
n = 8: 8 rays, 6 words, maximum 2
−−−+−−− : +−+−
−+−+−+− : ++−−
+−−+−−+ : +−++ +++−
+−+++−+ : +−−+
++−+−++ : +−−− ++−+
+++++++ : ++++
n = 9: 6 rays, 5 words, maximum 2
−+−−−−+− : ++−−+
−+−++−+− : +−−++
+−+−−+−+ : +−−+− ++−−−
+++−−+++ : ++++−
++++++++ : +++++
n = 10: 15 rays, 11 words, maximum 2
−−−−+−−−− : +−+−+
−+−−+−−+− : +++−−
−+−+++−+− : +−−++
−++−+−++− : ++−+−
+−−−+−−−+ : +−−−+ +−+−−
+−−+++−−+ : ++++−
+−+−+−+−+ : +−++− ++−−−
++−−+−−++ : +−+++ +++−+
++−+++−++ : +−−+−
+++−+−+++ : +−−−− ++−++
+++++++++ : +++++
n = 11: 10 rays, 7 words, maximum 2
−−+−−−−+−− : ++−−++
−+−−++−−+− : +++−−+
+−−+−−+−−+ : ++++−−
+−+−++−+−+ : +−−+++ +−++−+
++−+−−+−++ : +−−+−− ++−−−−
+++−++−+++ : +−−−−+ ++−++−
++++++++++ : ++++++

23


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

n = 12: 30 rays, 16 words, maximum 3
−−−−−+−−−−− : +−+−+−
−−+−−+−−+−− : ++−−++
−+−−−+−−−+− : +−−−++ ++−+−−
−+−+−+−+−+− : +−++−−
+−−−−+−−−−+ : +−+−++ +−+++− +++−+−
+−−+−+−+−−+ : ++−++−
+−+−−+−−+−+ : +−+−−+ ++−−+− +++−−−
+−+−+++−+−+ : +−−+++
+−++−+−++−+ : ++−−−+
++−−−+−−−++ : +−−−+− +−+−−− ++−+−+
++−+−+−+−++ : +−++−+ ++−−−− +++−−+
++−+++++−++ : +−−++−
+++−−+−−+++ : +−++++ +++−++ +++++−
+++−+++−+++ : +−−−−+ +−−+−−
++++−+−++++ : +−−−−− ++−+++ ++++−+
+++++++++++ : ++++++
n = 13: 20 rays, 12 words, maximum 4
−−+−−−−−−+−− : ++−−++−
−+−−+−−+−−+− : +++−−+− ++++−−−
+−−+−−−−+−−+ : ++++−−+
+−−+−++−+−−+ : +−−−−++ ++−++−−
+−+−+−−+−+−+ : +−−+++− +−++−+−
+−+−++++−+−+ : +−−++++
++−+−−−−+−++ : ++−−−−+
++−+−++−+−++ : +−++−++ ++−−−−− +++−−++
+++−+−−+−+++ : +−−−−+− +−−+−−− ++−−+++ ++−++−+
+++−++++−+++ : +−−+−−+
+++++−−+++++ : ++++++−
++++++++++++ : +++++++
n = 14: 56 rays, 25 words, maximum 4
−−−−−−+−−−−−− : +−+−+−+
−+−−−−+−−−−+− : +−+++−− +++−−−+ +++−+−−
−+−−+−+−+−−+− : ++−+−−+ ++−++−− ++++−−−
−+−+−−+−−+−+− : +−−−+++ +−−++−+ +−+−−++ ++−−+−+
−+−+−+++−+−+− : +++−−+−
−+−++−+−++−+− : +−−+−++ ++−−−++
−++−−−+−−−++− : ++−+−+−
+−−−−−+−−−−−+ : +−−−+−+ +−+−−−+ +−+−+−−
+−−+−−+−−+−−+ : +++++−−
+−−+−+++−+−−+ : +−−−−++ +−−+−−+
+−−++−+−++−−+ : ++++−+−
+−+−−−+−−−+−+ : +−+−++− ++−+−−−
+−+−+−+−+−+−+ : +−+−−+− +−++−−− +++−−−−
+−++−+++−++−+ : +−−+++− +−++−+− ++−−−−+
++−−−−+−−−−++ : +−+−+++ +−+++−+ +++−+−+
++−+−−+−−+−++ : +−−++−−
++−+−+++−+−++ : +−−++++ +−++−++ +++−−++ ++++−−+
++−++−+−++−++ : +−−+−+−
+++−−−+−−−+++ : +−−−−−+ +−−−+−− +−+−−−− ++−+−++
+++−−+++−−+++ : ++++++−
+++−+−+−+−+++ : +−++++− ++−−−−−
++++−−+−−++++ : +−+++++ +++−+++ +++++−+
++++−+++−++++ : +−−−−+− +−−+−−− ++−++−+
+++++−+−+++++ : +−−−−−− ++−++++ ++++−++
+++++++++++++ : +++++++
n = 15: 32 rays, 16 words, maximum 5
−−−+−−−−−−+−−− : ++−−++−−
−+−−−+−−+−−−+− : +−−+−++−
−+−−+−++−+−−+− : +−−−−+++ ++−+−−+− ++−++−−−
−+−+−+−−+−+−+− : +−++−+−− +++−−+−−
+−−+−−++−−+−−+ : +++++−−+
+−−+−++++−+−−+ : +−−+−−++
+−+−+−++−+−+−+ : +−−−++−+ +−+−−+−+ +−++−−−+ ++−−+−−+ +++−−−−+
+−++−+−−+−++−+ : +−−+++−−
+−+++−++−+++−+ : ++−−−++−
++−−+−−−−+−−++ : ++++−−++
++−+−++++−+−++ : +−−+++++
+++−−+−−+−−+++ : ++++−++− ++++++−−
+++−+−++−+−+++ : +−++−+++ +−++++−+ ++−−−−−− +++−−+++ +++−++−+
++++−+−−+−++++ : +−−−−+−− +−−+−−−− ++−−++++ ++−++−++
+++++−++−+++++ : +−−−−−−+ ++−++++−
++++++++++++++ : ++++++++

24


Lluis Eriksson

n = 16: 128 rays, 56 words, maximum 6
−−−−−−−+−−−−−−− : +−+−+−+−
−−−+−−−+−−−+−−− : ++−−++−−
−−+−−−−+−−−−+−− : +++−−−++
−−+−−−+++−−−+−− : +−−+++−−
−−+−−+−+−+−−+−− : ++−+−−++
−−+−+−−+−−+−+−− : +−−++−+−
−+−−−−−+−−−−−+− : +−−−+−++ +−−−+++−
−+−−−+−+−+−−−+− : +−−+−++− +−++−−−+
−+−−+−−+−−+−−+− : ++++−−+− +++++−−−
−+−−+−+++−+−−+− : +−−−−+++
−+−−++−+−++−−+− : ++++−−−+ ++++−+−−
−+−+−−−+−−−+−+− : +−+−++−− +−++−−+−
−+−+−+−+−+−+−+− : +−−−++−+
−+−++−−+−−++−+− : ++−−+−++
−+−++−+++−++−+− : +−++−+−−
−+−+++−+−+++−+− : ++−−−+++
−++−++−+−++−++− : +−−+−+−+
−+++−+−+−+−+++− : +++−++−−
−+++−+++++−+++− : +−−+−−++
+−−−−−−+−−−−−−+ : +−+−+−++ +−+−+++−
+−−−+−+++−+−−−+ : +−++−++−
+−−+−−−+−−−+−−+ : +−−−−−++ ++−−++−+
+−−+−−+++−−+−−+ : ++++++−−
+−−+−+−+−+−+−−+ : +−++++−− ++−−+++−
+−−++−−+−−++−−+ : +++++−+−
+−−++−+++−++−−+ : +−−−−+−+ ++−++−+−
+−+−−−−+−−−−+−+ : +−+−−−++ +−+−−++−
+−+−−−+++−−−+−+ : +−−+++−+
+−+−−+−+−+−−+−+ : ++−−−++− ++−+−−+−
+−+−+−−+−−+−+−+ : +−−−++++ +−−++−++
+−+−+−+++−+−+−+ : +++−−+−−
+−+−++−+−++−+−+ : +−−+−+++ ++−++−−+
+−++−−−+−−−++−+ : ++−−−+−+ ++−+−−−+
+−++−+−+−+−++−+ : +−+−−+−+ ++−−+−−+
+−++−+++++−++−+ : +−−++++−
+−+++−+++−+++−+ : ++−−−−++ ++−++−−−
++−−−−−+−−−−−++ : +−−−+−+− +−+−−−+−
++−−+−+++−+−−++ : +−−−−++−
++−−++−+−++−−++ : ++++−+−+
++−+−−−+−−−+−++ : +−++−−++ ++−−−+−−
++−+−+−+−+−+−++ : +−−−++−− +−+−−+−−
++−+−+++++−+−++ : ++++−−++
++−++−+++−++−++ : +−++−+−+ +++−−+−+
+++−−−−+−−−−+++ : +−+−++++ +−+++−++
+++−−+−+−+−−+++ : +−−−−−−+ ++−++++−
+++−+−−+−−+−+++ : +−−−+−−+ +−−++−−−
+++−+−+++−+−+++ : +−−+++++ +−++−+++
+++−++−+−++−+++ : +−−+−−−+ +−−+−+−−
+++−+++++++−+++ : +−−++−−+
++++−−−+−−−++++ : +−−−−−+− +−−−+−−−
++++−+−+−+−++++ : +−−+−−−− +−++++−+
++++−+++++−++++ : +−−+−−+−
+++++−−+−−+++++ : +−++++++ +++−++++
+++++−+++−+++++ : +−−−−+−− ++−++−++
++++++−+−++++++ : +−−−−−−− ++−+++++
+++++++++++++++ : ++++++++

Spectral fibers of antipodal tridiagonal matrices

+−+++−−−

+−+++−+− +++−+−+−
++−+−++− ++−+++−−

+−+−+−−+ ++−−+−+− +++−−−+− +++−+−−−
++++−−−−
+−+−−+++ +−+−++−+ +−+++−−+ +++−+−−+

++−+−+−−
+++−−−−+

+−+−+−−− ++−+−+−+

++−+−−−−
+−++−−−− ++−−−−+− ++−−+−−− +++−−−−−

+−+++++− +++−+−++ +++−+++−
++++−++−
+−+−−−−+
+++−−+++
++−−−−−+ +++−−++−
+−+−−−−− ++−+−+++ ++−+++−+
++−−−−−− ++−−++++ +++−++−+ +++++−−+
+++++−++ +++++++−
++++−+++ ++++++−+

25


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

Failures. For each order, the strings that fail, grouped by the index k of the first
vanishing minor ∆k . Orders 2, 4, 8, 16 have none.
n = 3
1 : +−
n = 5
1 : +−+
2 : +−−
n = 6
1 : ++−
n = 7
1 : +−+−
2 : +−++
3 : +−−− ++−+ +++−
n = 9
1 : +−+−+ +++−−
2 : +−+−−
3 : +−−−+ +−+++ ++−+− +++−+
4 : +−−−− +−++− ++−++
n = 10
1 : ++−−+
n = 11
1 : +−+−+−
2 : +−+−++
3 : +−−−+− +−+−−− +−+++− ++−+−+ +++−+−
4 : +−−−++ +−+−−+ +−++++ ++−+−− +++−++
5 : +−−−−− +−−+−+ +−−++− +−++−− ++−−−+ ++−−+− ++−+++ +++−−− ++++−+ +++++−
n = 12
1 : +−−+−+ ++++−−
n = 13
1 : +−+−+−+
2 : +−+−+−−
3 : +−−−+−+ +−+−−−+ +−+−+++ +−+++−+ ++−+−+− +++−+−+
4 : +−−−+−− +−+−−−− +−+−++− +−+++−− ++−+−++ +++−+−−
5 : +−−−−−+ +−−−+++ +−−+−+− +−−++−+ +−+−−++ +−++−−+ +−+++++ ++−−−+− ++−−+−+ ++−+−−− ++−+++− +++−−−+
+++−+++ ++++−+− +++++−+
6 : +−−−−−− +−−−++− +−−+−++ +−−++−− +−+−−+− +−++−−− +−++++− ++−−−++ ++−−+−− ++−+−−+ ++−++++ +++−−−−
+++−++− ++++−++ +++++−−
n = 14
1 : ++−−++−
3 : +−−−++− +−++−−+ ++−−−+− ++−−+−− ++−−+++ ++−+++− +++−++−
n = 15
1 : +−−−+−++ +−+−+−+− ++−++−−+ +++−−−++ +++++−−−
2 : +−−++−−+ +−+−+−++ +++−−−+− ++++−−−−
3 : +−−−−−++ +−−−+−+− +−+−−−+− +−+−+−−− +−+−+++− +−+++−+− ++−−+−++ ++−+−+−+ +++−+−+−
4 : +−+−−−++ +−+−+−−+ +−+−++++ +−+++−++ ++−−−−++ ++−+−+−− +++−+−++
5 : +−−−−−+− +−−−+−−− +−−−+++− +−−+−+−+ +−−++−+− +−+−−−−− +−+−−++− +−+−++−− +−++−−+− +−+++−−−
+−+++++− ++−−−+−+ ++−−+−+− ++−+−−−+ ++−+−+++ ++−+++−+ +++−+−−− +++−+++− ++++−+−+ +++++−+−
6 : +−−−+−−+ +−−−++++ +−−+−+−− +−−++−++ +−+−−−−+ +−+−−+++ +−+−++−+ +−++−−++ +−+++−−+ +−++++++
++−−−+−− ++−+−−−− ++−+−++− ++−+++−− +++−+−−+ +++−++++ ++++−+−− +++++−++
7 : +−−−−−−− +−−−−+−+ +−−−−++− +−−−++−− +−−+−−−+ +−−+−−+− +−−+−+++ +−−++−−− +−−+++−+ +−−++++−
+−+−−+−− +−++−−−− +−++−+−+ +−++−++− +−++++−− ++−−−−−+ ++−−−−+− ++−−−+++ ++−−+−−− ++−−++−+
++−−+++− ++−+−−++ ++−++−+− ++−+++++ +++−−−−− +++−−+−+ +++−−++− +++−++−− ++++−−−+ ++++−−+−
++++−+++ ++++++−+ +++++++−

Primes. The two primes p and the elements g of order 4n used for the independent
nonvanishing check in Section 10.
n = 2: p = 1000033, g = 842472, p = 1000081, g = 854500
n = 3: p = 1000033, g = 385966, p = 1000081, g = 573301
n = 4: p = 1000033, g = 971018, p = 1000081, g = 339656
n = 5: p = 1000081, g = 605181, p = 1000121, g = 135617
n = 6: p = 1000033, g = 879518, p = 1000081, g = 519324
n = 7: p = 1000133, g = 317239, p = 1000273, g = 994106
n = 8: p = 1000033, g = 62186, p = 1000193, g = 465001
n = 9: p = 1000081, g = 953873, p = 1000117, g = 170783
n = 10: p = 1000081, g = 666498, p = 1000121, g = 215696
n = 11: p = 1000033, g = 348510, p = 1000121, g = 8567
n = 12: p = 1000033, g = 363328, p = 1000081, g = 765812
n = 13: p = 1000117, g = 43996, p = 1000273, g = 425587
n = 14: p = 1000273, g = 83384, p = 1000609, g = 533252
n = 15: p = 1000081, g = 860013, p = 1000381, g = 875462
n = 16: p = 1000193, g = 896301, p = 1000577, g = 420552

26


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

C The census program
Here is the complete file exact.py. The function census produces the data of Appendix B.
The functions continuants and invert implement Section 2 for rational data.
"""Exact operations for the antipodal inverse problem. Coefficients in
the power basis are stored in increasing order. Spectral polynomials
use descending order, so multiplication is the same convolution.
"""
from fractions import Fraction as Q
from functools import cache
from itertools import product
from math import prod

def require(test, reason="identity"):
if not test:
raise ArithmeticError(reason)

def mul(a, b):
v = [0] * (len(a) + len(b) − 1)
for i, x in enumerate(a):
if x:
for j, y in enumerate(b):
v[i + j] += x * y
return tuple(v)

def trim(a):
t = list(a)
while t and not t[−1]:
t.pop()
return tuple(t)

def divide(a, b):
"""Integral long division by a monic polynomial."""
require(b[−1] == 1, "nonmonic divisor")
v = list(a)
q = [0] * max(0, len(v) − len(b) + 1)
for j in reversed(range(len(q))):
x = v.pop()
q[j] = x
if x:
for i, y in enumerate(b[:−1]):
v[i + j] −= x * y
return tuple(q), trim(v)

@cache
def cosine(k):
if k == 0:
return (2,)
if k == 1:
return (0, 1)
a = [0, *cosine(k − 1)]
for i, y in enumerate(cosine(k − 2)):
a[i] −= y
return tuple(a)

27


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

@cache
def modulus(n):
v = cosine(n)
for d in range(1, n):
if n % d == 0 and (n // d) % 2:
v, r = divide(v, modulus(d))
require(not r, "cosine factor")
return v

def scaled_value(a, x, d):
"""d^degree times a(x over d)."""
t = 0
z = 1
for v in reversed(a):
t = t * x + z * v
z *= d
return t

class Field:
one = (1,)
zero = ()
def __init__(self, n):
require(n >= 2, "order")
self.n = n
self.f = modulus(n)
self.top = cosine(n)
self.l = 2 * n * n − 4
self.d = n * n
self.r = 2 * self.d
require(scaled_value(self.top, self.l, self.d) < 0 < scaled_value(self.top, self.r, self.d))
self.modterms = [(i, x) for i, x in enumerate(self.f[:−1]) if x]
def sign(self, a):
if not a:
return 0
if len(a) == 1:
return 1 if a[0] > 0 else −1
require(len(a) < len(self.f), "unreduced")
bound = sum(abs(x) * i * 2 ** (i − 1) for i, x in enumerate(a) if i)
for _ in range(2048):
v = scaled_value(a, self.l, self.d)
if abs(v) > bound * (self.r − self.l) * self.d ** (len(a) − 2):
return 1 if v > 0 else −1
mid = self.r + self.l
self.d *= 2
if scaled_value(self.top, mid, self.d) > 0:
self.l *= 2
self.r = mid
else:
self.r *= 2
self.l = mid
raise ArithmeticError("isolation precision")
def add(self, a, b, s=1):
v = list(a) + [0] * max(0, len(b) − len(a))
for i, x in enumerate(b):
v[i] += s * x
return trim(v)

28


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

def times(self, a, b):
if not a or not b:
return ()
if a == self.one:
return b
if b == self.one:
return a
v = list(mul(a, b))
while len(v) >= len(self.f):
j = len(v) − len(self.f)
x = v.pop()
if x:
for i, y in self.modterms:
v[i + j] −= x * y
return trim(v)
def factor(self, bits):
require(len(bits) == (self.n + 1) // 2 and all(abs(x) == 1 for x in bits))
q = [self.one]
for j, s in enumerate(bits):
k = self.n − 2 * j − 1
u = divide(cosine(k), self.f)[1] if k else self.one
v = q + [()] * (2 if k else 1)
for i, x in enumerate(q):
v[i + 1] = self.add(v[i + 1], self.times(x, u), s)
if k:
v[i + 2] = self.add(v[i + 2], x)
q = v
return q
def norm_check(self, q):
n = self.n
for i in range(0, 2 * n + 1, 2):
c = ()
for j in range(max(0, i − n), min(n, i) + 1):
c = self.add(c, self.times(q[j], q[i − j]), (−1) ** (n − j))
expect = () if 0 < i < 2 * n else ((−1) ** n,) if i == 0 else (1,)
require(c == expect, "reflected product")
def hankel(self, q, k):
# Laplace expansion over subsets. Each stored key is the
# set of columns assigned to the first i rows.
table = {0: (1,)}
for i in range(k):
nxt = {}
for mask, c in table.items():
free = ((1 << k) − 1) ^ mask
while free:
bit = free & −free
free −= bit
j = bit.bit_length() − 1
if q[1 + i + j] and c:
v = self.times(c, q[1 + i + j])
target = mask | bit
sign = −1 if (mask >> (j + 1)).bit_count() % 2 else 1
nxt[target] = self.add(nxt.get(target, ()), v, sign)
table = nxt
return table.get((1 << k) − 1, ())

29


Lluis Eriksson

Spectral fibers of antipodal tridiagonal matrices

def classify(self, bits):
q = self.factor(bits)
self.norm_check(q)
s = [1]
for j in range(1, self.n // 2 + 1):
v = self.sign(self.hankel(q, j))
if not v:
return j
s.append(v)
full = (−1) ** (self.n * (self.n − 1) // 2) * q[−1][0] ** self.n
for j in range(len(s), self.n + 1):
i = self.n − j
s.append(full * (−1) ** ((self.n − 1) * i) * s[i])
# These signs are for x, the negative of a subdiagonal.
return "".join("+" if s[i − 1] != s[i + 1] else "−" for i in reversed(range(1, self.n)))

def encode(bits):
return "".join("+" if b == 1 else "−" for b in bits)

def census(n):
f = Field(n)
words = {}
rejects = {}
for tail in product((−1, 1), repeat=(n − 1) // 2):
bits = (1,) + tail
result = f.classify(bits)
if isinstance(result, int):
rejects.setdefault(str(result), []).append(encode(bits))
else:
require(result == result[::−1], "symmetry")
words.setdefault(result, []).append(encode(bits))
require(len(words["+" * (n − 1)]) == 1, "positive branch")
return {
"order": n,
"words": words,
"failed_at": rejects,
"valid": sum(map(len, words.values())),
"patterns": len(words),
"maximum": max(map(len, words.values())),
}

def continuants(a, b, edges):
"""Characteristic polynomials before and after the endpoint flip."""
u, v = (1, a), (1,)
for x in edges:
u, v = tuple(i + x * j for i, j in zip(u + (0,), (0, 0) + v, strict=True)), u
return tuple(tuple(i + s * b * j for i, j in zip(u, (0,) + v, strict=True)) for s in (−1, 1))

def reflected(p):
return mul(p, tuple(v * (−1) ** (len(p) − 1 − i) for i, v in enumerate(p)))

def invert(p, q):
require(len(p) == len(q) >= 3 and p[0] == q[0] == 1, "monic input")
pp, qq = reflected(p), reflected(q)
require(pp[:−1] == qq[:−1] and pp[−1] != qq[−1], "norm")
a, b = Q(q[1] + p[1], 2), Q(q[1] − p[1], 2)
require(min(a, b) > 0, "endpoints")
u = tuple(Q(i + j, 2) for i, j in zip(q, p, strict=True))
v = tuple(Q(i − j, 2 * b) for i, j in zip(q[1:], p[1:], strict=True))
edges = []
while len(v) > 1:
r = tuple(i − j for i, j in zip(u, v + (0,), strict=True))
require(r[0] == r[1] == 0 and r[2] != 0, "breakdown")
edges.append(r[2])
u, v = v, tuple(Q(x, r[2]) for x in r[2:])
require(u == (1, a) and v == (1,), "end")
require(qq[−1] − pp[−1] == 4 * a * b * prod(edges), "constant")
return a, b, tuple(reversed(edges))

30
