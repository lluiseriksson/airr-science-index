# De Bruijn-Newman Constants of Haar Trace Laws: A Center Obstruction, Positive Constants, and the Bessel Family

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-578FNXWJHD9F3S8N/](https://airr.science/papers/ARR-2026-578FNXWJHD9F3S8N/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-578FNXWJHD9F3S8N/ARR-2026-578FNXWJHD9F3S8N-v1.pdf](https://airr.science/papers/ARR-2026-578FNXWJHD9F3S8N/ARR-2026-578FNXWJHD9F3S8N-v1.pdf)
- **AIRR Identifier:** `ARR-2026-578FNXWJHD9F3S8N` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Classical Analysis and ODEs, Probability theory, Mathematical physics
- **Keywords:** de Bruijn-Newman constant, Lee-Yang property, Haar measure, compact Lie groups, random matrix trace laws, Laguerre inequality, Baik-Rains factorization, Bessel functions, Morse-Bott, exact rational certificates, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.14/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026578fnxwjhd9f3s8n.v1](https://n2t.net/ark:/77985/a1arr2026578fnxwjhd9f3s8n.v1)

## How to Cite

> Lluis Eriksson (2026). De Bruijn-Newman Constants of Haar Trace Laws: A Center Obstruction, Positive Constants, and the Bessel Family. AIRR.SCIENCE, ARR-2026-578FNXWJHD9F3S8N (v1). https://airr.science/papers/ARR-2026-578FNXWJHD9F3S8N/

```bibtex
@article{arr_2026_578fnxwjhd9f3s8n,
  author  = {Lluis Eriksson},
  title   = {{De Bruijn-Newman Constants of Haar Trace Laws: A Center Obstruction, Positive Constants, and the Bessel Family}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-578FNXWJHD9F3S8N (v1)},
  url     = {https://airr.science/papers/ARR-2026-578FNXWJHD9F3S8N/},
}
```

## Abstract

For a compactly supported law mu on R let F_t(z) = int exp(t x^2 + z x) dmu(x) and let Lambda(mu) be the infimum of the t for which every zero of F_t is purely imaginary (the Lee-Yang property). We study Lambda for the law of Re Tr U under Haar measure on the classical compact groups and for the Bessel family (1-x^2)^(nu-1/2), which contains the trace laws of U(1) and SU(2) and the coordinate laws of all spheres. We prove a center obstruction: Lee-Yang at t=0 forces -I in G, so it fails for SU(N) and SO(N) with N odd, and for SO(2n+1) it fails for every t. A factorization M_{U(2n)}(z) = M_{SO(2n+1)}(z/2) M_{SO(2n+1)}(-z/2), a special case of a Baik-Rains identity for which we give a self-contained proof by centrosymmetric block diagonalization, shows that it also fails for U(2n). Exact rational Laguerre certificates show failure for U(2), U(3), U(4), SU(4), Sp(2), SO(4), O(2), O(4) (for U(3) via M_{U(3)}(z) = M_{SO(4)}(z/2) 2 I_1(z)/z) and give the positive constants Lambda(U(2)) > 3/4 and Lambda(O(2)) > 1/5. For SU(2) we certify -0.576633425 < Lambda <= 0 and compute Lambda(SU(2)) = -0.57663340120894153368... to 50 digits. For the truncated Gaussian (nu = 1/2) every collision lies on pi Z, and Lambda(1/2) = -a* with Re erf(sqrt(a*) + i pi/sqrt(a*)) = 0. The function nu -> Lambda(nu) is not monotone, and we conjecture Lambda(nu) ~ -nu/8. An argument-principle count indicates that, among the groups tested, Lee-Yang at t=0 holds only in the Bessel cases U(1), SO(2), SU(2).

## Full Text

De Bruijn-Newman constants of Haar trace laws:
AIRR.SCIENCE · ARR-2026-578FNXWJHD9F3S8N v1 [Mathematics] 13 Dec 2026


                                                                            a center obstruction, positive constants, and the Bessel family
                                                                                 Lluis Eriksson (Independent Researcher, Östersund, Sweden; editor@airr.science)

                                                                                                                    December 13, 2026

                                                                                                                           Abstract
                                                                                                                                                 R tx2 +zx
                                                                                  For a compactly supported law µ on R let Ft (z) =               e        dµ(x) and let Λ(µ) be
                                                                              the infimum of the t for which every zero of Ft is purely imaginary (the Lee-Yang prop-
                                                                              erty). We study Λ for the law of Re Tr U under Haar measure on the classical compact
                                                                              groups and for the Bessel family (1 − x2 )ν−1/2 , which contains the trace laws of U (1)
                                                                              and SU (2) and the coordinate laws of all spheres. We prove a center obstruction: Lee-
                                                                              Yang at t = 0 forces −I ∈ G, so it fails for SU (N ) and SO(N ) with N odd, and for
                                                                              SO(2n + 1) it fails for every t. A factorization MU (2n) (z) = MSO(2n+1) (z/2)MSO(2n+1) (−z/2),
                                                                              a special case of a Baik-Rains identity for which we give a self-contained proof by cen-
                                                                              trosymmetric block diagonalization, shows that it also fails for U (2n). Exact rational La-
                                                                              guerre certificates show failure for U (2), U (3), U (4), SU (4), Sp(2), SO(4), O(2), O(4) (for U (3)
                                                                              via MU (3) (z) = MSO(4) (z/2) 2I1 (z)/z) and give the positive constants Λ(U (2)) > 3/4 and
                                                                              Λ(O(2)) > 1/5. For SU (2) we certify −0.576633425 < Λ ≤ 0 and compute Λ(SU (2)) =
                                                                              −0.57663340120894153368 . . . to 50 digits. For
                                                                                                                            √ the truncated
                                                                                                                                        √        Gaussian (ν = 1/2) every collision
                                                                              lies on πZ, and Λ(1/2) = −a∗ with Re erf( a∗ + iπ/ a∗ ) = 0. The function ν 7→ Λ(ν) is not
                                                                              monotone, and we conjecture Λ(ν) ∼ −ν/8. An argument-principle count indicates that, among
                                                                              the groups tested, Lee-Yang at t = 0 holds only in the Bessel cases U (1), SO(2), SU (2).


                                                                        1    Definitions
                                                                                                                                                                     2
                                                                        Let µ be a probability law on [−R, R] which is not a point mass, and set Ft (z) = etx +zx dµ(x).
                                                                                                                                                                R

                                                                        This is an entire function of exponential type. Its restriction Ft (iy) is the Fourier transform of the
                                                                                                      2
                                                                        tilted law, and Ft (iy) = e−t∂y F0 (iy).
                                                                        Definition 1. µ is Lee-Yang at t if all zeros of Ft lie on iR. The de Bruijn-Newman constant is
                                                                        Λ(µ) = inf{t : µ is Lee-Yang at t} ∈ [−∞, +∞]. For a compact group G ⊂ U (N ), Λ(G) is the
                                                                        constant of the law of Re Tr U , U Haar distributed.
                                                                            By de Bruijn’s theorem the Lee-Yang set is an interval [Λ, ∞). By Newman’s theorem Λ > −∞
                                                                        for symmetric non-degenerate µ with super-Gaussian decay. Scaling gives Λ(cX) = Λ(X)/c2 .
                                                                            The Bessel family is wν (x) ∝ (1 − x2 )ν−1/2 on [−1, 1], ν > −1/2, with moments m2n =
                                                                        (1/2)n /(ν + 1)n . Here F0 (iy) ∝ Jν (y)/y ν , so Λ(ν) ≤ 0. The value ν = (d − 2)/2 gives the
                                                                        coordinate law of the uniform measure on S d−1 . Moreover Λ(U (1)) = Λ(0), Λ(SO(2)) = Λ(0)/4 and
                                                                        Λ(SU (2)) = Λ(1)/4. The Vandermonde deformation (4 − Tr2 )m of SU (2) has constant Λ(m + 1)/4.


                                                                        2    The center obstruction
                                                                                                                                2
                                                                        Theorem 2. If µ is Lee-Yang at some t, then etx µ is symmetric about the midpoint of its support.
                                                                        For G ⊂ U (N ) without invariant vectors in CN , the Haar law of Re Tr U is Lee-Yang at t = 0 only

                                                                                                                               1


if −I ∈ G. In particular it is not Lee-Yang for SU (N ) and SO(N ) with N odd. For SO(2n + 1)
it is not Lee-Yang at any t, so Λ(SO(2n + 1)) = +∞.

Proof. Ft has order at most one and is real on R, so its imaginary zeros come in pairs ±iyk . In the
Hadamard product the factors pair to 1 + z 2 /yk2 , hence Ft (z) = ebz E(z) with
                                                                             R E even. Uniqueness
of the Laplace transform gives symmetry about b. At t = 0 the mean is Tr U dU = 0, so b = 0
and min Re Tr U = −N . That minimum forces all eigenvalues to equal −1, i.e. U = −I.
    For                                                                       ±iθ1 , . . . , e±iθn , so f =
      PSO(2n + 1) put f (U ) = Tr U = Re Tr U . The eigenvalues are 1, e
1 + 2 j cos θj ∈ [1 − 2n, 2n + 1]. The maximum 2n + 1 is attained only at U = I. The minimum
1 − 2n is attained exactly when θ1 = · · · = θn = π, that is, on M = {2vv T − I : |v| = 1} ∼        = RP2n .
                               1    2           4
Near I, f (exp X) = 2n + 1 − 2 ∥X∥F + O(|X| ) for X ∈ so(2n + 1), a nondegenerate maximum.
Lemma 3 below shows that M is a nondegenerate (Morse-Bott) critical manifold of codimension
dim G − 2n = n(2n − 1). By the Morse-Bott lemma there are coordinates (p, ξ) ∈ M × Rn(2n−1)
near M with f = 1 − 2n + 21 |ξ|2 , and Haar measure has a smooth positive density. Hence, with
dim G = n(2n + 1),

     µ [1 − 2n, 1 − 2n + ε] ≍ εn(2n−1)/2 ,     µ [2n + 1 − ε, 2n + 1] ≍ εn(2n+1)/2
                                                                      
                                                                                              (ε → 0).
            2
Suppose etx µ were symmetric about some point. The support is [1 − 2n, 2n + 1], so the point is
                                      2
the midpoint 1. On the support etx lies between two positive constants, so symmetry would force
εn(2n−1)/2 ≍ εn(2n+1)/2 , which fails as ε → 0 because n ≥ 1. This holds for every real t.

Lemma 3 (Transverse Hessian). Let U0 = diag(1, −1, . . . , −1) = 2e1 eT1 − I ∈ SO(2n + 1). Write
X ∈ so(2n + 1) as
                             0 −uT
                                    
                      X=               ,    u ∈ R2n , A ∈ so(2n).
                             u    A
Then Tr(U0 eX ) = (1 − 2n) + 21 ∥A∥2F + O(|X|3 ). The Hessian of f at U0 vanishes on the u-
directions, which form the tangent space TU0 M (dimension 2n). It is positive definite on the
transverse directions A ∈ so(2n) (dimension n(2n − 1)). The same holds at every point of M.

Proof. Expand Tr(U0 eX ) = Tr U0 + Tr(U0 X) + 21 Tr(U0 X 2 ) + O(|X|3 ) with Tr U0 = 1 − 2n. First,
          0 −uT
                
U0 X =             , so Tr(U0 X) = − Tr A = 0 and U0 is critical. Second,
         −u −A

                                         −|u|2     −uT A
                                                             
                                   2
                                 X =                            ,
                                          Au −uuT + A2

hence

  Tr(U0 X 2 ) = −|u|2 − Tr(−uuT + A2 ) = −|u|2 + |u|2 − Tr(A2 ) = − Tr(A2 ) = Tr(AAT ) = ∥A∥2F .

This is 0 when A = 0 and strictly positive when A ̸= 0. For the tangent space, let v(s) = e1 + sw
                    d
with w ⊥ e1 . Then ds  0
                         (2vv T − I) = 2(e1 wT + weT1 ) = U0 Xw , where Xw has u = −2w and A = 0.
Thus TU0 M = {A = 0} is exactly the null space of the Hessian. Finally, conjugation U 7→ gU g T
preserves f and acts transitively on M, which carries the statement to every point of M.

    The identities of Lemma 3 are checked in exact rational arithmetic for n ≤ 5 (items Z11a to Z11d
of the verifier) and are formalized in Lean (morse bott hessian, frob pos, morse bott tangent).
Exact nonzero odd moments confirm the asymmetry: Ex3 = 1/4 for SU (3), Ex5 = 1/16 for SU (5),
Ex3 = 1 for SO(3), Ex5 = 1 for SO(5), Ex7 = 1 for SO(7).

                                                     2


Proposition 4. MU (2n) (z) = MSO(2n+1) (z/2) MSO(2n+1) (−z/2) for all z ∈ C, where MG (z) =
            dU . Equivalently, Re Tr U2n has the law of (T − T ′ )/2 with T, T ′ independent copies of
R z Re Tr U
 Ge
Tr under Haar measure on SO(2n + 1). Consequently FU (2n) (iy) = |FSO(2n+1) (iy/2)|2 ≥ 0, and
U (2n) is not Lee-Yang at t = 0.
    The identity is a special case of Baik and Rains [1, Cor. 2.4, eq. (2.21)], combined with their
Bessel evaluations (2.34), (2.37), (2.38) (equation numbers as in arXiv:math/9905083v3). There it
is derived from orthogonal polynomials on the unit circle. We give an elementary proof
                                                                                    P by block di-
                                                                    (x/2)(w+w −1 )
agonalization. Throughout, Im is the modified Bessel function, so e                = m∈Z Im (x)wm ,
                                m
I−m = Im and Im (−x) = (−1) Im (x).
Lemma 5 (Centrosymmetric splitting). Let am (m ∈ Z) be elements of a commutative ring with
a−m = am , and let T = [aj−k ]0≤j,k<2n . Put P = [aj−k ]0≤j,k<n and H = [aj+k+1 ]0≤j,k<n . Then
     det T = det(P + H) det(P − H) = det[aj−k + aj+k+1 ]0≤j,k<n · det[aj−k − aj+k+1 ]0≤j,k<n .
Proof. Reorder the basis as fj+ = en+j , fj− = en−1−j (0 ≤ j < n), pairing the indices j ′ and
2n − 1 − j ′ . Then ⟨fj+ , T fk+ ⟩ = aj−k and ⟨fj− , T fk− ⟩ = ak−j = aj−k . Also ⟨fj+ , T fk− ⟩ = aj+k+1 and
⟨fj− , T fk+ ⟩ = a−(j+k+1) = aj+k+1 . So for the permutation matrix Π of this reordering,
                                                                
                                              T           P H
                                            Π TΠ=                  .
                                                          H P
                                      
                 I 0                 I 0
With L =                and R =            , both of determinant 1,
                 −I I                I I
                                                                     
                                        P H              P +H        H
                                    L           R=                        .
                                       H P                  0     P −H
Taking determinants
                 proves the claim. Over R the same splitting is the orthogonal similarity
            I  I
Q = 2−1/2          , with QT ΠT T ΠQ = diag(P + H, P − H). It splits R2n into vectors that are
            I −I
even and odd under the reflection j ′ 7→ 2n − 1 − j ′ .

Proof of Proposition  4.
                      Q Unitary side. By the Weyl integration formula and Andréief’s identity
(Heine-Szegő), U (N ) j g(eiϕj ) dU = det[ĝj−k ]0≤j,k<N for continuous g on the circle. Here ĝm =
               R
 1
   Rπ     iϕ −imϕ dϕ. Since ez Re Tr U =
                                         Q z cos ϕj
2π −π g(e )e                               je          and the Fourier coefficients of ez cos ϕ are Im (z),
                                MU (N ) (z) = det[Ij−k (z)]0≤j,k<N     (z ∈ C).
                                                            P
The normalization is z, not z/2, because Re Tr U = j cos ϕj .
     Orthogonal side. The eigenvalues of U ∈ SO(2n + 1)Qare 1, e±iθj , θj ∈ [0,             Qπ]. 2The Weyl
integration formula gives, for class functions, the density cn j<k (cos θj − cos θk )     2
                                                                                               j sin (θj /2) on
[0, π]n . Telescoping sin((k + 1 + 21 )θ) − sin((k + 21 )θ) = 2 sin(θ/2) cos((k + 1)θ) gives sin((k + 12 )θ) =
sin(θ/2) 1 + 2 km=1 cos mθ . The second factor is a polynomial of degree k in cos θ with leading
                  P              

coefficient 2k . Hence det[sin((k + 21 )θj )]j,k<n = ±2n(n−1)/2 j sin(θj /2) j<k (cos θk − cos θj ), and
                                                                    Q            Q

the density is c′n det[sin((k + 12 )θj )]2 . Let g be even and continuous. Andréief’s identity and
2 sin((j + 21 )θ) sin((k + 12 )θ) = cos((j − k)θ) − cos((j + k + 1)θ) give
                      n                   hZ π
                     Y
                                   ′′
                                                                                         dθ i
          ESO(2n+1)      g(θj ) = cn det       g(θ) cos((j − k)θ) − cos((j + k + 1)θ)
                                             0                                            π 0≤j,k<n
                    j=1

                              = c′′n det[ĝj−k − ĝj+k+1 ]0≤j,k<n .

                                                        3


For g ≡ 1 the matrix is the identity, because j +k+1 ≥ 1. So c′′n = 1. Now Re Tr U = 1+2
                                                                                                   P
                                                                                                   j cos θj .
Taking g(θ) = e2w cos θ , so that ĝm = Im (2w), gives

                MSO(2n+1) (w) = ew det[Ij−k (2w) − Ij+k+1 (2w)]0≤j,k<n           (w ∈ C),

which is [1, Thm. 2.2, eq. (2.7)] for this symbol. Replace w by −w and use Im (−x) = (−1)mIm (x)
together with (−1)j+k+1 = −(−1)j−k . The entries become (−1)j−k Ij−k (2w) + Ij+k+1 (2w) , and
conjugating by diag((−1)j ) removes the signs:

                     MSO(2n+1) (−w) = e−w det[Ij−k (2w) + Ij+k+1 (2w)]0≤j,k<n .

   Conclusion. Apply Lemma 5 to am = Im (z) and set w = z/2:

  MSO(2n+1) ( z2 ) MSO(2n+1) (− z2 ) = ez/2 e−z/2 det[Ij−k (z) − Ij+k+1 (z)]n det[Ij−k (z) + Ij+k+1 (z)]n
                                   = det[Ij−k (z)]0≤j,k<2n = MU (2n) (z).
                                                                                               ′
For the probabilistic form, note that MSO(2n+1) (−z/2) is the Laplace transform E e−zT /2 of −T ′ /2.
For real y, MSO(2n+1) (−iy/2) = MSO(2n+1) (iy/2), which gives FU (2n) (iy) = |FSO(2n+1) (iy/2)|2 .
Finally, if all zeros of MU (2n) were imaginary, then so would be all zeros of the factor MSO(2n+1) (z/2).
This would contradict Theorem 2 at t = 0.

    Lemma 5 is formalized in Lean for arbitrary commutative rings (det centrosymmetric blocks,
toeplitz det factor), as are the sign conjugation (det sign conj) and both trigonometric identi-
ties (weyl kernel SO odd, half sin step). The verifier checks Lemma 5 and the explicit similarity
exactly for n ≤ 6 (Z9a, Z9b). It checks the two Bessel determinant evaluations and the full factor-
ization as exact power series for n = 1, 2, 3 (degree 24) and n = 4 (degree 16) (Z9c, Z3). It checks
both Weyl-integration inputs against direct torus integration of the moments, with no determinant
formula, for U (2), U (3), U (4) and SO(3), SO(5), SO(7) (Z10a, Z10b).

Proposition 6. Let O− (m) = O(m) \ SO(m) carry its normalized Haar measure. Then
MU (2n+1) (z) = MSO(2n+2) (z/2) MO− (2n+2) (z/2). For n = 1, MO− (4) (w) = I0 (2w) − I2 (2w) =
I1 (2w)/w, so
                                                              2I1 (z)
                                 MU (3) (z) = MSO(4) ( z2 ) ·         .
                                                                z
                                                                                           √
Proof. For odd size,√ split about the central index. Use b0 = en and bj = (en+j + en−j )/ 2,
dj = (en+j − en−j )/ 2 for 1 ≤ j ≤ n. The computation of Lemma 5 gives, for a−m = am ,

             det[aj−k ]0≤j,k≤2n = det[(aj−k + aj+k )wk ]0≤j,k≤n · det[aj−k − aj+k ]1≤j,k≤n ,

with w0 = 21 and wk = 1 for k ≥ 1. With am = Im (z), the two factors are MSO(2n+2) (z/2)
and MO− (2n+2) (z/2) by [1, Thm. 2.2, eqs. (2.5), (2.6)] for the symbol ewλ . There the prefactor
g(1)g(−1) = ew e−w equals 1. This is also [1, Cor. 2.4] with l = 2n + 1. For n = 1 the second
determinant is 1 × 1, namely I0 (z) − I2 (z) = 2I1 (z)/z.

    Since 2I1 (iy)/(iy) = 2J1 (y)/y has only real zeros in y, the factor MSO(4) carries the failure, and
its Laguerre certificate below shows that U (3) is not Lee-Yang at t = 0. The verifier checks the
odd splitting exactly for n ≤ 5, and the identities for U (3) and U (5) as power series to degree 20
(Z12a, Z12b).


                                                    4


3    Exact Laguerre certificates
Every function in the Laguerre-Pólya class satisfies L = F ′2 − F F ′′ ≥ 0 on R. For real-rooted
polynomials this is formalized in Lean. Hence Lt0 (y0 ) < 0 at a single rational point shows that µ
is not Lee-Yang at t0 , and so Λ > t0 .
    We evaluate F, F ′ , F ′′ from the exact series
                                    X (−1)k y 2k                            X tj
                        Ft (iy) =                  µ2k (t),     µ2k (t) =             m2k+2j ,
                                         (2k)!                                   j!
                                     k                                       j

using rational moments. Truncation and tail errors are bounded via |m2n | ≤ R2n , so the computa-
tion is purely rational.
Theorem 7. The Haar law of Re Tr U is not Lee-Yang at t = 0 for U (2), U (4), SU (4), Sp(2),
SO(4), O(2), O(4), and, by Proposition 6, for U (3). Since the Lee-Yang set is the closed interval
[Λ, ∞) (closedness by Hurwitz’s theorem), each of these groups has Λ(G) > 0. Moreover Λ(U (2)) >
3/4, Λ(O(2)) > 1/5, and
            −0.576633425 < Λ(SU (2)) ≤ 0,                Λ(ν) > tν for ν ∈ {− 41 , 0, 12 , 1, 2, 3, 5},
with tν as listed in Table 1 (rounded down at the seventh decimal).


4    The Bessel family
                                         R1     2
Proposition 8. For ν = 1/2, Ht (y) = −1 etx cos(yx) dx satisfies 2tHy = yH − 2et sin y. Every
double real zero therefore lies on πZ. If t solves Ht (kπ) = 0, then kπ is automatically a double
zero.
    Numerically the first collision is k = 2, at y ∗ = 2π. Completing the square then gives
                               √        iπ 
    Λ(1/2) = −a∗ ,     Re erf     a∗ + √       = 0,     a∗ = 2.3212350955463725442993129544 . . .
                                          a∗

                    ν         Λ(ν) (50 digit run, first 28 digits shown)              y∗
                    −0.45     −3.976076388202118198045696586                          3.81946
                    −0.25     −2.825533638457547439179882215                          4.51201
                    0         −2.497684706088336935338525951                          5.16156
                    1/2       −2.321235095546372544299312954                          2π
                    0.75      −2.304032219547910593901025013                          6.80245
                    1         −2.306533604835766134732604736                          7.30485
                    2         −2.404608718633818948578570778                          9.20678
                    3         −2.556504987814180333575160579                          11.00305
                    5         −2.901151244789700557802240                             14.42163
                    8         −3.434845196004013449182882                             19.30668

Table 1: De Bruijn-Newman constants of the Bessel family. In particular Λ(SU (2)) = Λ(1)/4 =
−0.57663340120894153368315118401793 . . .
    The constant Λ(ν) tends to −∞ as ν → −1/2, has its maximum near ν ≈ 0.8, and decreases
for ν ≥ 1. So the Vandermonde ladder of SU (2) has Λm+1 < Λm on the computed range. Larger
values are Λ(12) ≈ −4.136, Λ(16) ≈ −4.820, Λ(20) ≈ −5.488, Λ(32) ≈ −7.427.

                                                         5


Conjecture 9. Λ(ν)/ν → −1/8. Heuristic: with t = −aν and y = νη, the phase log(1−x2 )−ax2 +
iηx has a coalescence of imaginary saddles if and only if a ≤ 1/8. Without such a coalescence, the
passage to the oscillatory regime is a Stokes crossover, and that crossover produces non-real zeros.


5    Lee-Yang at t = 0 outside the Bessel cases
An earlier draft conjectured a parity phenomenon from a real-axis scan in double precision, claiming
that Lee-Yang holds at t = 0 for U (3), U (5), SU (6), Sp(3), SO(6), O(3), O(5), O(7). That
conjecture is false, and we withdraw it. A real-axis scan only detects zeros close to iR. An
argument-principle count does not have this limitation. We counted the zeros of MG in the box
0.05 < Re z < 8, 0.3 < Im z < 30 in double precision, with 6000 points per edge and phase
increments below 0.1. The counts were:

     0 zeros for the Bessel cases U (1), SO(2) and SU (2) = Sp(1), which are Lee-Yang by Pólya;

     9, 16, 16, 17, 18, 9, 18, 27 zeros for U (3), U (5), SU (6), Sp(3), SO(6), O(3), O(5), O(7) respec-
      tively;

     9, 18, 18, 9 zeros for U (2), U (4), SO(4), O(2).

For example, MU (3) vanishes at z = 2.43173376546421 + 3.39167545641948 i. This was computed
to 40 digits with the Bessel determinant. Direct quadrature over the torus, with no determinant
formula, gives |MU (3) | < 10−15 there, against 0.6 at a nearby point. Off-axis zeros of MO(3) ,
for example at 1.45695033667374 + 2.08253246063189 i, are confirmed the same way by the one-
dimensional Weyl integral. These counts agree with the complex coupling zeros tabulated by
Damgaard and Heller [3] for U (N ). For U (3) the failure is rigorous (Proposition 6). For the other
groups in the second item it is numerical, because the simple Laguerre test F ′2 −F F ′′ stays positive
on the real axis there. The earlier double precision values Λ(SO(6)) ≈ −1.153, Λ(O(3)) ≈ −2.382
and Λ(Sp(3)) ≈ −2.898 only tracked real-axis collisions, so they are withdrawn. Numerically these
constants are positive. Among all groups we tested, Lee-Yang at t = 0 holds only in the Bessel cases.
The double precision estimate Λ(O(2)) ≈ 0.541 stands, with the certified bound Λ(O(2)) > 1/5.


6    Verification
The rational certificates and identities use only exact fractions. All 48 checks pass, and the abstract
syntax tree audit finds no floating point. Items Z9 to Z12 cover Lemma 5, Propositions 4 and 6, the
direct Weyl-integration cross-checks and Lemma 3. A 50 digit multiprecision run gives the tables
above; values are stable between 50 and 70 digits. A test suite of 15 tests passes with warnings
treated as errors. Lean 4.36.0 proves 22 statements with no sorry and only the standard axioms.
These are the Laguerre inequality for real-rooted polynomials, the certificate logic, the algebraic
core of Theorem 2, Proposition 8, the scaling law, Lemma 5 together with its 2n × 2n Toeplitz
form, and the identities of Lemma 3. The Weyl integration formula, the Morse-Bott lemma and
Bessel function facts are used as classical inputs and are not formalized.


7    Relation to prior work
                                 2
The Gaussian-tilt operator etx as a universal
                                         R1     factor preserving real zeros goes back to Pólya [8],
together with the reality of the zeros of −1 (1−x2 )ν−1/2 eiyx dx ∝ Jν (y)/y ν . The monotonicity in t is


                                                     6


de Bruijn’s [2], the finiteness of Λ is Newman’s [6], and Λ ≥ 0 for the Riemann Ξ Rfunction is due to
Rodgers and Tao [9]. For surveys see [5, 7]. The Bessel determinant formulas for ez Re Tr U dU over
the classical groups are classical; for SO(2n + 1) we use the form in [1, Thm. 2.2]. Proposition 4 is
a special case of [1, Cor. 2.4], and our contribution there is only the elementary proof. Damgaard
and Heller [3] computed the zeros of the Gross-Witten partition function det[Ij−k ] for N ≤ 10
in the complex coupling plane. Their tables already show zeros off the imaginary axis for U (N ),
N ≥ 2, which is the t = 0 failure of Lee-Yang for U (N ). Our certificates for U (2) and U (4)
make that failure rigorous, and Section 5 records our own independent count. As far as we could
determine, the following are new: de Bruijn-Newman constants of Haar trace laws as such; the
center obstruction (Theorem 2), including Λ(SO(2n + 1)) = +∞; the positive constants Λ(U (2)) >
3/4 and Λ(O(2)) > 1/5; the certified bounds on Λ(ν); and Proposition 8. Moment formulas for
traces are as in [4].


References
 [1] J. Baik and E. M. Rains, Algebraic aspects of increasing subsequences, Duke Math. J. 109
     (2001), no. 1, 1-65. doi:10.1215/S0012-7094-01-10911-3. arXiv:math/9905083.

 [2] N. G. de Bruijn, The roots of trigonometric integrals, Duke Math. J. 17 (1950), 197-226.
     doi:10.1215/S0012-7094-50-01720-0.

 [3] P. H. Damgaard and U. M. Heller, On spin and matrix models in the complex plane, Nucl.
     Phys. B 410 (1993), 494-520. doi:10.1016/0550-3213(93)90526-U. arXiv:hep-lat/9307016.

 [4] P. Diaconis and M. Shahshahani, On the eigenvalues of random matrices, J. Appl. Probab.
     31A (1994), 49-62. doi:10.1017/S0021900200106989.

 [5] D. K. Dimitrov and P. K. Rusev, Zeros of entire Fourier transforms, East J. Approx. 17 (2011),
     no. 1, 1-108.

 [6] C. M. Newman, Fourier transforms with only real zeros, Proc. Amer. Math. Soc. 61 (1976),
     245-251. doi:10.1090/S0002-9939-1976-0434982-5.

 [7] C. M. Newman and W. Wu, Constants of de Bruijn-Newman type in analytic number theory
     and statistical physics, Bull. Amer. Math. Soc. 57 (2020), 595-614. doi:10.1090/bull/1668.

 [8] G. Pólya, Über trigonometrische Integrale mit nur reellen Nullstellen, J. reine angew. Math.
     158 (1927), 6-18. doi:10.1515/crll.1927.158.6.

 [9] B. Rodgers and T. Tao, The de Bruijn-Newman constant is non-negative, Forum Math. Pi 8
     (2020), e6. doi:10.1017/fmp.2020.6.


                                                 7
