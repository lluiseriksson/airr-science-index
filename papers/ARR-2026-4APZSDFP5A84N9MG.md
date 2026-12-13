# Gaussian–Poisson Local Asymptotic Equivalence at Quantum Rank-Changing Boundaries

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4APZSDFP5A84N9MG/](https://airr.science/papers/ARR-2026-4APZSDFP5A84N9MG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4APZSDFP5A84N9MG/ARR-2026-4APZSDFP5A84N9MG-v1.pdf](https://airr.science/papers/ARR-2026-4APZSDFP5A84N9MG/ARR-2026-4APZSDFP5A84N9MG-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4APZSDFP5A84N9MG` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Terence Fisher
- **Subjects:** Quantum information
- **Keywords:** quantum local asymptotic normality, Le Cam asymptotic equivalence, quantum Poisson information, noncommutative Lebesgue decomposition, quantum rank boundaries, Schur-Weyl duality, quantum statistics
- **AIRR-RATING-1.4 Screening:** 5.40/10 (5★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264apzsdfp5a84n9mg.v1](https://n2t.net/ark:/77985/a1arr20264apzsdfp5a84n9mg.v1)

## How to Cite

> Terence Fisher (2026). Gaussian–Poisson Local Asymptotic Equivalence at Quantum Rank-Changing Boundaries. AIRR.SCIENCE, ARR-2026-4APZSDFP5A84N9MG (v1). https://airr.science/papers/ARR-2026-4APZSDFP5A84N9MG/

```bibtex
@article{arr_2026_4apzsdfp5a84n9mg,
  author  = {Terence Fisher},
  title   = {{Gaussian–Poisson Local Asymptotic Equivalence at Quantum Rank-Changing Boundaries}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4APZSDFP5A84N9MG (v1)},
  url     = {https://airr.science/papers/ARR-2026-4APZSDFP5A84N9MG/},
}
```

## Abstract

We establish a two-way local asymptotic equivalence for finite-dimensional, twice continuously differentiable i.i.d. quantum state families at a known reference state of arbitrary rank. On compact local parameter sets at scale N^(-1/2), the limiting experiment is a product of a regular Gaussian shift and a quantum Poisson experiment whose operator intensity is the quadratic coefficient of the singular component of the noncommutative Lebesgue decomposition. The central construction uses a collective rank measurement to extract rare quantum marks without measuring the regular support of uncontaminated blocks. A reverse channel reinserts marks at randomized sites. A spectral perturbation argument extends the Gaussian component to repeated positive reference eigenvalues without requiring gap-uniform local asymptotic normality. The result transfers bounded-loss decision problems and gives a three-point fidelity obstruction to ordinary linear Gaussian shift equivalence whenever the quadratic singular intensity is nonzero. For pure references we also characterize exact statistical conversion between these hybrid experiments, showing that coherent information may be converted into rare-event information but not recovered from it. The assumptions exclude generic one-sided linear rank changes and reference spectra depending on sample size.

## Full Text

Gaussian–Poisson Local Asymptotic Equivalence at Quantum
                    Rank-Changing Boundaries
                                              Anonymous

                                           December 7, 2026


                                                Abstract
         We establish a two-way local asymptotic equivalence for finite-dimensional, twice continu-
     ously differentiable i.i.d. quantum state families at a known reference state of arbitrary rank.
     On compact local parameter sets at scale N −1/2 , the limiting experiment is a product of a regu-
     lar Gaussian shift and a quantum Poisson experiment whose operator intensity is the quadratic
     coefficient of the singular component of the noncommutative Lebesgue decomposition. The cen-
     tral construction uses a collective rank measurement to extract rare quantum marks without
     measuring the regular support of uncontaminated blocks. A reverse channel reinserts marks at
     randomized sites. A spectral perturbation argument extends the Gaussian component to re-
     peated positive reference eigenvalues without requiring gap-uniform local asymptotic normality.
     The result transfers bounded-loss decision problems and gives a three-point fidelity obstruc-
     tion to ordinary linear Gaussian shift equivalence whenever the quadratic singular intensity is
     nonzero. For pure references we also characterize exact statistical conversion between these
     hybrid experiments, showing that coherent information may be converted into rare-event in-
     formation but not recovered from it. The assumptions exclude generic one-sided linear rank
     changes and reference spectra depending on sample size.


1    Introduction: two ways to depart from a quantum state
Consider a two-level system initially in |0⟩. A small coherent rotation and a small incoherent
population transfer can both put probability sin2 x in |1⟩. They are nevertheless physically distinct:

                  ρrot (x) = |vx ⟩⟨vx |,                    |vx ⟩ = cos x |0⟩ + sin x |1⟩,
                                 2              2
                 ρleak (x) = cos x |0⟩⟨0| + sin x |1⟩⟨1|.
                                                                       √
The reference-basis count distributions are exactly equal. At x = u/ N both produce an expected
u2 + o(1) excitations if each copy is measured in the reference basis. Yet the rotation retains the
sign of u in a collective coherent amplitude, while the leakage retains only its squared magnitude
in a rare-event count. Measuring excitation number alone conceals this distinction. The former
has a coherent-state limit, the latter a Poisson count of mean u2 . A general perturbation can carry
both kinds of information simultaneously. Our central question is whether they can be separated
reversibly as statistical experiments, not merely identified in their marginal distributions.
    Strong quantum local asymptotic normality (LAN) relates local i.i.d. state experiments to classi-
cal and quantum Gaussian shifts [1, 2, 3]. The fixed-rank setting admits both thermal and coherent
modes. At a rank-changing boundary, a distinct mechanism is possible: a probability of order N −1
per copy can produce a finite number of rare outcomes in N copies. Such outcomes can carry
internal, noncommuting quantum information.

                                                    1


The noncommutative Lebesgue decomposition of Fujiwara and Yamagata [5] already identi-
fies the singular component and its role in contiguity for weak quantum LAN. Quantum Poisson
information and its intensity-operator representation were developed by Tsang [6]. Our question
is whether the singular component can be retained alongside the regular Gaussian experiment in
a two-way, parameter-independent operational approximation. A convex decomposition by itself
does not answer this question: its latent labels are not accessible measurements, and measuring the
reference support on every copy can destroy coherent information.
    We prove the equivalence by first separating the rank change from a regular fixed-rank ex-
periment. The rank measurement is established Schur–Weyl machinery [7, 8]; the construction
below uses it to extract quantum marks and preserve the local regular experiment. We then invoke
published fixed-rank LAN for distinct positive eigenvalues, with a separate two-limit argument for
degeneracies. Neither the Lebesgue decomposition nor the Gaussian or Poisson factors individually
are claimed as new.


2     Main theorem
Let H = Cn and let ρ(x) be a C 2 density-matrix family on an open neighborhood of 0 in Rd .
Put ρ0 = ρ(0), P = supp ρ0 , Q = I − P , r = rank ρ0 , and A = ρ0 |P H . Fix an eigenbasis with
p1 ≥ · · · ≥ pr > 0 and pj = 0 for j > r. Write

                      D(u) = Dρ(0)[u],       H(u) = P D(u)P,     B(u) = QD(u)P,
                      E(u) = 21 QD2 ρ(0)[u, u]Q − B(u)A−1 B(u)∗ .

Two-sided positivity implies QD(u)Q = 0 and E(u) ≥ 0, as proved below. Set λ(u) = Tr E(u).
For any positive F on QH, define the state
                                             ∞                   ∞
                                    − Tr F
                                             M F ⊗k              M
                            ΠF = e                      ,   M=         (QH)⊗k .
                                                   k!
                                             k=0                 k=0

The zero-particle space is C. The register uses ordered tensor powers, not symmetric powers; its
classical count is Poisson and conditional marks are independent states F/ Tr F when Tr F > 0;
otherwise the register is vacuum.
    For states set d1 (ρ, σ) = ∥ρ − σ∥1 /2. For experiments with common parameter set U , let δ(E, F)
be the infimum over channels T of supu∈U d1 (T (ρu ), σu ) and ∆ = max(δ(E, F), δ(F, E)). Classical
registers use the corresponding commutative algebra, with total variation as d1 . Classical–quantum
channels are the predual maps of normal unital completely positive maps on the corresponding von
Neumann algebras.
Theorem 1. For every compact U ⊂ Rd , the experiments
                          √
               EN = {ρ(u/ N )⊗N : u ∈ U },       L = {Gu ⊗ ΠE(u) : u ∈ U }

satisfy ∆(EN , L) → 0. In a fixed eigenbasis of ρ0 , Gu has independent factors:
    1. a real Gaussian on the trace-zero hyperplane, mean (Dii (u))ri=1 , covariance diag(p) − ppT ;
    2. for i < j ≤ r with pi = pj = p, a circular complex Gaussian of mean Dji (u) and variance p
       (each real quadrature has variance p/2);
                                                                                          √
    3. for i < j ≤ r with pi > pj , a displaced thermal oscillator with amplitude Dji (u)/ pi − pj and
       mean thermal occupation pj /(pi − pj );

                                                        2


√
    4. for i ≤ r < j, a coherent oscillator of amplitude Dji (u)/ pi .
Empty factors are omitted. In particular the Poisson register is trivial if r = n or E ≡ 0. Channels
may depend on the fixed reference and local experiment but not on the true parameter.
    The Gaussian displacement convention is W (z) = exp(za† − z̄a). The theorem is for a fixed
reference spectrum, not a uniform result as pr ↓ 0. We give a quantitative bound for the rank
separation; no overall polynomial rate at a degenerate positive spectrum is asserted.


3     Exact singular normal form
Write ρ(x) in P, Q blocks:

                                       Ax Bx∗
                                                                       
                                                                      I
                              ρ(x) =            ,       Lx =                .
                                       Bx Cx                       Bx A−1
                                                                        x

Near zero Ax is invertible and the Schur complement Fx = Cx − Bx A−1 ∗
                                                                  x Bx is positive. The exact
decomposition
                                    ρ(x) = Lx Ax L∗x + (0 ⊕ Fx )
is the finite-dimensional noncommutative Lebesgue decomposition [5]. Positivity of ⟨v, Cx v⟩ for
both signs of any direction and all v ∈ QH implies DC0 = 0. Taylor expansion yields

                                    Fu/√N = E(u)/N + oU (N −1 ).

Here and below oU is uniform on compact U , by continuity of the derivatives. For C 3 the remainder
is OU (N −3/2 ). Positivity of Fx implies E(u) ≥ 0. Trace normalization gives Tr H(u) = 0.
    Let√σx = Lx Ax L∗x /(1 − Tr Fx ). This is a rank-r state with reference ρ0 and tangent D. Put
x = u/ N , q = λ(u)/N , and
                                     θN,u = (1 − q)σx + E(u)/N.
For sufficiently large N this is a state, and telescoping tensor powers gives
                                    ⊗N
                      d1 (ρ(x)⊗N , θN,u ) ≤ N ∥Fx − E(u)/N ∥1 =: ϵN (u) = oU (1).                (1)

The two summands of θN,u are not necessarily orthogonal. The operator E(u) subtracts the kernel
population forced by motion of the original support from the actual kernel population. In particular,
the rotation in the introduction has E = 0, while the leakage model has E(u) = u2 |1⟩⟨1|. The
subtraction, not raw population in the kernel, defines the rare-event intensity.
    We use two purification estimates. For normalized Hilbert–Schmidt amplitudes V, W , with
states V V ∗ , W W ∗ , contraction of pure-state trace distance yields
                                                               √
                                d1 ((V V ∗ )⊗l , (W W ∗ )⊗l ) ≤ l ∥V − W ∥2 .
                                                                               1/2 √
Indeed 1 − |⟨V, W ⟩|2l ≤ l(1 − |⟨V, W ⟩|2 ) ≤ l ∥V − W ∥22 . The amplitude Lx Ax / 1 − Tr Fx is C 2 ,
and hence for a fixed local constant c,
                                                           √
                                       d1 (σx⊗l , ρ⊗l
                                                   0  ) ≤ c  l ∥x∥ .                            (2)

Define Z(x) = B(x)A−1 , extended by zero outside the support-to-kernel block, K(x) = Z(x) −
Z(x)∗ , and the canonical fixed-rank model

                                     sx = eK(x) (A + H(x))e−K(x) .

                                                    3


Here the bracket is extended by zero on Q. Its amplitude eK(x) (A + H(x))1/2 has the same value
and first derivative as that of σx : the off-support derivative is B(x)A−1/2 , the on-support derivative
is that of the positive square root of A + H(x). The difference is O(∥x∥2 ), so replacing σx⊗N by
s⊗N
 x   costs OU (N −1/2 ).

Realizability. Conversely, take any traceless Hermitian linear H, any linear support-to-kernel
B, and any positive homogeneous quadratic operator polynomial E on Q. The family

                                     ρ(x) = (1 − Tr E(x))sx + E(x)

is a density matrix on a sufficiently small two-sided neighborhood and has the prescribed tangent
and singular intensity. Indeed its regular summand has rank r and zero Schur complement, and
adding E(x) changes only the kernel block. The scalar prefactor is positive near zero. Thus
the positivity and tangent conditions used here are also sufficient; no Gram factorization of E is
required.


4    Mark-preserving rank detection
Assume r < n; the rank-splitting step is trivial for full rank. On m copies let Rm project onto Schur–
Weyl sectors indexed by partitions with more than r rows. This is a central orthogonal projector
in the permutation algebra. It annihilates σ ⊗m for every state of rank at most r, independently of
the support.

Lemma 2. Suppose a block contains one quantum mark on QH at a uniformly random position
and m − 1 copies of ρ0 on P H. The probability of outcome Rm equals
                                                                 r
                                           X
                                                       ν
                                                                 Y       νi + r − i
                           1 − δm =                   f sν (p)                        .
                                                                       νi + r − i + 1
                                      ν⊢m−1, ℓ(ν)≤r              i=1

Here f ν is the dimension of the symmetric-group irreducible representation and sν is the Schur
polynomial. The probability is independent of the internal mark state. Conditional on success of
nonzero probability, a fixed extraction channel recovers the mark
                                                              Pr exactly, including correlations with
                                             −1                     −1
an external reference. Moreover δm = O(m ) and mδm → i=1 pi .

Proof. The subspace with exactly one Q factor identifies with QH tensored with the direct sum of
m copies of (P H)⊗(m−1) . Under this identification permutations act as identity on the mark and
as an induced representation on position and regular factors. In the Schur decomposition of the
regular product state the Specht factor is maximally mixed, with sector weight f ν sν (p). Uniform
placement produces the maximally mixed induced Specht factor of dimension mf ν , with the regular
multiplicity-space state unaffected.
    The branching rule adds one box to ν. Only adding a new (r + 1)st row can produce outcome
Rm , and this is possible exactly when νr > 0. The fraction is f (ν,1) /(mf ν ). The dimension formula
                                         Q
                            ν              i<j (li − lj )
                           f = (m − 1)!      Q            , li = νi + r − i,
                                                i li !

gives the stated product: the new shifted row lengths are (l1 + 1, . . . , lr + 1, 1). If νr = 0 the product
is zero. By permutation invariance the success probability is the same at each fixed mark position.
Since the projector acts identically on the internal Q factor, measuring the position of the unique Q

                                                      4


factor after success and retaining its state preserves the mark and any external reference. For other
input sectors, define the extraction by measuring the P/Q pattern and preparing a fixed fallback
if there is not exactly one Q factor. This defines a channel on the whole success subspace.
    For the error bound use
                                    Y                      X
                               1−      (1 − (li + 1)−1 ) ≤   (li + 1)−1 .
                                    i                      i

Let a = m − 1 and p∗ = mini pi > 0. On νr /a ≥ p∗ /2 the right side is at most 2r/(ap∗ ). For
completeness the Schur weights obey

                           f ν sν (p) ≤ (a + r)r(r−1)/2 exp[−aDKL (ν/a∥p)].

The multinomial dimension bound gives f ν ≤ exp[aH(ν/a)].      The highest-weight bound on Schur
monomials, for nonincreasing pi , gives sν (p) ≤ dim Vν i pνi i , and the Weyl dimension formula
                                                          Q
bounds dim Vν by the displayed polynomial. These inequalities allow repeated positive pi . There
are at most (a + 1)r partitions; Pinsker’s inequality gives DKL ≥ p2∗ /8 on the bad event. Thus its
probability is exponentially small up to a polynomial. The same concentration argument yields
ν/a → p in probability.
               P        On the good event m times the conditional failure is bounded and tends in
probability to i 1/pi ; the bad-event contribution vanishes even after multiplication by m. This
proves both claims.


5    Two-way separation of the singular experiment
                                              √
Theorem 3. For compact U the experiments {ρ(u/ N )⊗N } and {σ ⊗N√ ⊗ ΠE(u) } have vanishing
                                                                       u/ N
two-way deficiency. Under C 3 regularity the forward error is OU (N −1/3 ) and the reverse error
OU (N −1/2 ).
                   ⊗N
Proof. The input θN,u   admits a latent Bernoulli mixture: each site is regular with probability 1 − q,
otherwise holds η = E(u)/λ(u), where the case λ = 0 has no marks. The labels are used only
in the analysis. Partition the sample into full blocks of size m and a remainder of size less than
m. Measure {I − Rm , Rm } on each full block by the Lüders instrument. Retain every good block
without further measurement. In a bad block extract a mark by Lemma 2, discard the remaining
block and refill with ρ⊗m0 . Retain the remainder. Output the N regular sites and the extracted
marks ordered by block index. The maps use the known reference, not the true parameter.
    The probability of a rare site in the remainder or at least two in a full block is at most (λ +
  2
λ /2)m/N by union bounds. Charge these branches distance one. For any other label pattern
with k defects, replace the m − 1 regular sites in each contaminated block by reference copies for
                                              √
analysis only. By (2) the error is at most kc m ∥x∥. Untouched clean blocks pass with certainty.
For the modified input, all k marks are recovered exactly except on an event of probability at most
                                                                                 √
kδm . The regular refill blocks can be compared with σx⊗m at additional cost kc m ∥x∥. Comparing
to the desired product output separately on every latent pattern and averaging, Ek = λ bounds
the total cost. This comparison does not condition the target experiment on the measured success
count.
    The ideal averaged mark state has binomial count and conditional marks η ⊗k . Denote it by
ΠN,E . Its distance from ΠE equals the count total variation and is at most λ2 /N : compare each
Bernoulli(q) to Poisson(q) at cost q(1 − e−q ) ≤ q 2 , tensor, and sum counts. The forward bound is


                                                  5


therefore

                                  ϵN (u) + (λ + λ2 /2)m/N + λδm
                                                   p
                                         + 2cλ ∥u∥ m/N + λ2 /N.                                     (3)

For m = ⌊N 1/3 ⌋ (and N sufficiently large), all terms other than ϵN are OU (N −1/3 ).
    The reverse channel reads the count k, chooses a uniform subset of k of the N sites, discards
the regular states at those sites, and places the ordered marks in increasing site order. If k > N ,
                                                                         ⊗N
prepare a fixed fallback state. On σx⊗N ⊗ ΠN,E this returns exactly θN,u     . Contractivity and (1)
                             2
give reverse error ϵN (u) + λ /N . All channels are trace preserving on their entire domains, and all
bounds are uniform since λ and ∥u∥ are bounded on U .


6    Regular Gaussian equivalence at positive degeneracies
It remains to approximate the canonical s⊗N  x . If the positive eigenvalues of A are distinct, use the
strong fixed-rank LAN theorem of Lahiry and Nussbaum [3, Theorem 3.3] (Theorem 3.2 for full
rank). It gives channels uniformly on growing local coordinate boxes, hence on fixed compacts.
The rank-one case is included (or follows from pure-state LAN [4]). For fixed distinct positive
eigenvalues, their eigenvalue and rotation coordinates represent a tangent D by diagonal shifts Dii
and complex rotation parameters Dji /(pi − pj ) in the anti-Hermitian generator. Their Gaussian
                        √
displacements are Dji / pi − pj . For clarity, use a common amplitude gauge for the two fixed-rank
                                                                                           1/2
families: for either family with blocks Ax , Bx , Cx , its exact rank-r factor is Wx = Lx Ax , since its
Schur complement vanishes. The blocks of both families agree through first order, so smoothness of
the inverse and positive square root gives an amplitude difference O(∥x∥2 ). Both amplitudes have
unit Hilbert–Schmidt norm. The purification estimate in Section 3 then gives a tensor distance
OU (N −1/2 ); the constants need only be finite at the chosen spectrum.
    For repeated positive eigenvalues put p∗ = mini≤r pi > 0. Use a fixed diagonal trace-zero
perturbation V on P with strictly decreasing entries inside each degenerate block, ∥V ∥op ≤ p∗ /4.
Set Aε = A+εV for sufficiently small ε > 0, so the positive spectrum is simple and rank unchanged.
Consider
                                    sεx = eK(x) (Aε + H(x))e−K(x) .
The two replacement channels

                             Fε (T ) = (1 − ε)T + ε Tr(T )(A + V ),
                             Rε (T ) = (1 − ε)T + ε Tr(T )(A − (1 − ε)V )

are CPTP, and map A to Aε and Aε to A, respectively, exactly. This prevents a baseline error
accumulating with N .                                       √
                       √ √
    Write f (ρ, σ) =      ρ σ 1 for root fidelity and b = 2 − 2f for Bures distance. Comparing
flagged purifications of the forward mixture with its replacement state also rotated by eK(x) costs at
      √
most ε eK(x) − I op in b. The rotated mixture has support matrix Aε + (1 − ε)H(x). Both it and
Aε + H(x) are at least (p∗√        √ sufficiently small ∥x∥ uniformly in ε. For positive X, Y ≥ aI,
                             /2)IP for
the Sylvester equation for X − Y gives
                                  √        √                          √
                                      X−       Y       ≤ ∥X − Y ∥2 /(2 a).
                                                   2


                                                         6


p
Thus the remaining Bures cost is at most ε ∥H(x)∥2 /(2 p∗ /2). The
                                                                 √ reverse comparison is identical
                                                      ⊗N  ⊗N
with the other replacement state. Since d1 ≤ b and b(ρ , σ ) ≤ N b(ρ, σ), the directional errors
for the product channels are bounded by
                                      √                      ε supU ∥H(u)∥2
                             β(ε) =       ε sup ∥K(u)∥op +        p         .
                                            U                    2 p∗ /2
In particular the error vanishes with ε independently of N .
    At fixed ε, the derivative of sεx is H + [K, Aε ]. The diagonal means and support off-diagonal
derivatives remain those of H; the support-to-kernel derivative is Zji pεi . Apply fixed-spectrum LAN
                                                                                                      √
to obtain Gε . For a closing positive gap γ = pεi − pεj , the associated oscillator is displaced by h/ γ,
h = Hji (u), with thermal occupation pεj /γ. Its positive coherent-state mixture representation is

                                         √       √
                                   Z
                                      |y/ γ⟩⟨y/ γ| dCN (h, pεj )(y).

The representation follows by expanding coherent vectors in the number basis and integrating the
                                                                        √
circular Gaussian. Heterodyne measurement followed by scaling by γ gives exactly CN (h, pεi ):
                                                                                    √
heterodyne adds one unit of circular amplitude variance. Conversely prepare |y/ γ⟩ from a classical
sample of CN (h, p), where p is the common limiting eigenvalue. The two errors are bounded by the
total variations of centered complex Gaussians of variances (pεi , p) and (p, pεj ) respectively. These
tend to zero independently of h, e.g. by the Gaussian relative entropy and Pinsker’s inequality.
This explicitly constructs both channels, rather than setting a zero gap in a divergent oscillator
expression.
    For nonclosing thermal modes, the coherent mixture representation and Gaussian total variation
give continuity in displacement and thermal occupation; for coherent modes use their pure-state
overlap. The diagonal covariance converges and is positive definite on the trace-zero hyperplane.
Finite tensor products of these comparisons give ∆(Gε , G) → 0 uniformly on compact U .
    Consequently
                           lim sup ∆({s⊗N√ }, {Gu }) ≤ β(ε) + ∆(Gε , G).
                             N →∞          u/ N

Send ε ↓ 0. Equivalently choose a sequence εj ↓ 0 and thresholds Nj so that fixed-εj LAN has
error at most 1/j for all N ≥ Nj , then use the corresponding channels on Nj ≤ N < Nj+1 . This
does not require any estimate uniform in the closing gap. Composing with Theorem 3, carrying
the marks by the identity channel, proves Theorem 1.


7     Operational consequences
7.1   Singular mass and Gaussian adequacy
The tensor property of the established Lebesgue decomposition [5] can be seen directly: every
term other than (Lx Ax L∗x )⊗N in the product expansion is positive and supported outside P ⊗N .
The regular term is the absolutely continuous part; its trace is (1 − Tr Fx )N . Hence the singular
mass tends to 1 − e−λ(u) , the probability of a nonempty limiting mark register. This is not the
probability obtained by simply measuring P ⊗N , since the regular support rotates. Conventional
weak LAN contiguity conditions exclude surviving singular mass [5, 9]; the present result retains
                                                                                           α
it. In particular, the spin-1/2 example in [9, Section 3.5], with mixing weight 1 − e−∥x∥ , already
establishes the weak-LAN threshold α > 2 (see also [5, Section 7.3]). At α = 2 its local limit here is
a coherent mode of amplitude (u1 + iu2 )/2 and a scalar Poisson count of mean ∥u∥2 . The threshold
itself is not a new result.

                                                     7


For a Hermitian tangent T with QT Q = 0 set
                                                       X            |Tij |2
                                       J(T ) = 2                            .
                                                                   pi + pj
                                                   i,j:pi +pj >0

The ordinary fixed-rank Bures metric (or the Gaussian factor formulas) gives

                                 f (Gu , Gv ) = exp[−J(D(u) − D(v))/8].

For the Poisson factors, tensor multiplicativity and the sum over count sectors give
                                                                                √ √
                          f (ΠE , ΠF ) = exp[−(Tr E + Tr F )/2 +                 E F       ],
                                                                                       1

as in [6]. Thus the limiting pairwise root fidelity is
                                                                 p    p                            
           f∞ (u, v) = exp − J(D(u) − D(v))/8 − (λ(u) + λ(v))/2 +  E(u) E(v)                            .
                                                                                                1

The formula also follows as a limit of original pair fidelities by the two channels, monotonicity, and
continuity.

Corollary 4. On a symmetric compact neighborhood of zero, the limiting experiment is equivalent
in both directions with zero deficiency to an ordinary fixed-covariance Gaussian shift with linear
displacement if and only if E vanishes identically.

Proof. Sufficiency is Theorem 1. For necessity write Ju = J(D(u)). Since E(−u) = E(u),

                          f∞ (0, u) = e−Ju /8−λ(u)/2 ,         f∞ (u, −u) = e−Ju /2 .

Every ordinary linear fixed-covariance Gaussian shift satisfies fg (u, −u) = fg (0, u)4 . Mutual statis-
tical simulation, even with errors tending to zero, preserves all pair fidelities by monotonicity and
continuity. Therefore any λ(u) > 0 contradicts equivalence. A quadratic homogeneous operator
polynomial vanishing on a neighborhood is identically zero.

    More quantitatively put g = e−Ju /2 (1 − e−2λ(u) ). If two directional errors to such a Gaus-
                                                                                            √
sian model are at most η, each corresponding pair fidelity differs by at most 2 2η: use channel
monotonicity and |f (a, b) − f (a′ , b′ )| ≤ b(a, a′ ) + b(b, b′ ), which follows by aligned purifications. As
                                           √
|s4 − t4 | ≤ 4|s − t| on [0, 1], g ≤ 10 2η. Thus the two-way deficiency is at least g 2 /200. This
is a conservative bound, not an optimum. The three-point data recover the scalar leakage and
the first-order metric separately; they do not determine the full operator intensity or classify all
quantum channels.

7.2    A noncommuting mark example
Take H = C4 with rank-two reference diag(p, 1 − p, 0, 0), 1/2 < p < 1, and kernel basis e1 , e2 . For
real (a, b, z) let F (a, b) = 2|ae1 + be2 ⟩⟨ae1 + be2 |. Choose a fixed anti-Hermitian generator K mixing
support and kernel and set Uz = ezK . The analytic family

                             ρ(a, b, z) = Uz [(1 − Tr F (a, b))ρ0 + F (a, b)]Uz∗

is positive for sufficiently small (a, b, z) and has E(a, b, z) = F (a, b), since the Schur comple-
ment subtracts precisely the quadratic support rotation. Compare local parameters (1, 0, z) and

                                                       8


√      √
(1/ 2, 1/ 2, z) with an unknown common bounded z. The Gaussian factors coincide; the count
distributions are both Poisson(2); the single marks have squared overlap 1/2. A count-only or
Gaussian-only decision cannot distinguish them. The full limiting experiment has half trace dis-
tance
                                    ∞
                                   X  2k p
                         d1 = e−2          1 − 2−k = 0.7339268358 . . . .
                                       k!
                                    k=0

The equal-prior success probability is 0.8669634179 . . ., uniformly in the shared nuisance, attained
by the count-conditioned Helstrom measurement on the marks. Theorem 1 transfers this perfor-
mance to the original experiment up to o(1); the reverse channel supplies the matching bound for
each common nuisance value. More generally pulling back measurements through both channels
transfers risks for all bounded losses, with error at most the loss range times the corresponding
uniform half trace error.


8    Conversion of coherent and rare-event information
For a pure reference, the regular factor in Theorem 1 is a coherent state. This allows a stronger
characterization than pairwise fidelity: an exact criterion for when one local experiment can sim-
ulate another. All channels below are parameter independent and may be arbitrary quantum
channels, not only Gaussian operations. General quantum state transformations have been studied
in [10]; Poisson-preserving intensity maps are established in [6, Section 5]. The issue here is the
joint necessary and sufficient conversion budget, not novelty of the individual channel operations.
    Let K, K′ be finite-dimensional coherent one-particle spaces. Let z : Rd → K be real linear,
and let E(u) ≥ 0 be a homogeneous quadratic operator polynomial on a finite-dimensional mark
space V. Define ωu = |z(u)⟩⟨z(u)| ⊗ ΠE(u) on bosonic Fock space times the ordered mark register.
                 2              √
Here |z⟩ = e−∥z∥ /2 k≥0 z ⊗k / k! is a normalized coherent vector. Use primes for a second such
                    L
model, allowing different coherent and mark dimensions. Suppose the parameter set contains a
neighborhood of zero.

Theorem 5. There exists a channel taking ωu to ωu′ for every u if and only if there exist a
complex-linear map L : K → K′ and completely positive maps Φ : B(V) → B(V ′ ), Ψ : B(K) → B(V ′ )
satisfying

                                     z ′ (u) = Lz(u),                                            (4)
                                      ′                               ∗
                                     E (u) = Φ(E(u)) + Ψ(z(u)z(u) ),                             (5)
                               ∗      ∗                  ∗
                             L L + Ψ (I) ≤ I,           Φ (I) ≤ I.                               (6)

Here the adjoint of a CP map is taken for the trace pairing. The same criterion characterizes zero
one-way deficiency, including when the infimum over channels is not attained a priori.

Proof. Write o for the joint vacuum, c(z) for a coherent one-particle vector with vacuum marks,
and m(v) for a one-mark vector with coherent vacuum. These last two subspaces are orthogonal
to one another and to o. With z = z(u), E = E(u), the trace-norm expansion is

                      ωtu = |o⟩⟨o| + t(|c(z)⟩⟨o| + |o⟩⟨c(z)|)
                             + t2 |c(z)⟩⟨c(z)| + mEm∗ − (∥z∥2 + Tr E)|o⟩⟨o|
                                 

                                         + |c2 (z)⟩⟨o| + |o⟩⟨c2 (z)| + O(|t|3 ),
                                                                    


                                                  9


√
where c2 (z) = z ⊗2 / 2 in the coherent two-particle sector. This follows from the exponential series
for the coherent vector and the Poisson weights; sectors with two or more marks have weight O(t4 ).
The embeddings c, m are isometric.
    For necessity, let V be a Stinespring isometry of the channel. Since the joint vacuum maps
to a pure vacuum, V o = o′ ⊗ e for some unit environment vector e. Project V c onto the output
coherent one-particle space tensored with e to obtain L. Project V c and V m onto the output
one-mark space tensored with the full environment to obtain operators B, C, respectively. Define
Ψ(X) = Trenv (BXB ∗ ) and Φ(Y ) = Trenv (CY C ∗ ). The first-order coherent-vacuum block gives
z ′ = Lz. The second-order one-mark diagonal block gives E ′ = Φ(E) + Ψ(zz ∗ ): terms with a
vacuum on either side vanish in this projection. The defining projections for L, B are orthogonal,
so L∗ L + B ∗ B ≤ I; also C ∗ C ≤ I. These are exactly the stated constraints.
    For zero deficiency, take a sequence of channels with vanishing uniform error on a ball around
zero. Compress the input to the vacuum, coherent one- and two-particle spaces, and the one-
mark space, mapping the discarded trace to vacuum. This changes ωtu by O(|t|3 ) in trace norm.
Compress the output to the vacuum, coherent one-particle and one-mark spaces with the same
rule. The resulting finite-dimensional channels have a convergent subsequence of Choi matrices,
with a channel as its limit. For each fixed small t, the limit reproduces the compressed target up
to O(|t|3 ); the vacuum is reproduced exactly. The relevant first- and second-order output blocks
are unaffected by compression. Taking their Taylor coefficients gives the same constraints by the
finite-dimensional Stinespring argument. The polynomial identities extend from the neighborhood
to every u.
    For sufficiency, choose finite Kraus dilations B, C of Ψ, Φ. Extend (L, B) to an isometry by
adding the loss operator (I − L∗ L − B ∗ B)1/2 . Its bosonic second quantization sends a coherent
input to a product of coherent vectors on the three output legs. Discard the loss leg. Measure
total particle number on the B leg, embed each symmetric tensor into its ordered tensor power,
and trace out each environment factor. The count is Poisson with mean ∥Bz∥2 and the conditional
marks are tensor powers of the normalized Ψ(zz ∗ ). This gives exactly ΠΨ(zz ∗ ) independently of
|Lz⟩.
    Apply the CP instrument with success map Φ and failure effect I − Φ∗ (I) to the original marks,
dropping failures. Conditional on a count, the trials are independent; Poisson thinning gives ΠΦ(E) .
Finally, for two independent marked Poisson registers with intensities F, G, uniformly interleave
their ordered mark lists conditional on their counts. In the total-k block, each word in F, G has
coefficient e− Tr(F +G) /k!. Summing all words gives (F +G)⊗k , without a commutativity assumption.
This constructs ωu′ exactly, including zero-intensity cases, by a single channel.

   In finite dimensions the criterion is a semidefinite feasibility problem: CP maps have positive
Choi matrices, the polynomial identities are linear in their coefficients, and the shared coherent
budget has the equivalent linear matrix inequality
                                         I − Ψ∗ (I) L∗
                                                      
                                                          ≥ 0.
                                             L       I
The identities need only be checked on coordinate directions and√pairwise sums, by polarization.
                                                                  √
In particular two scalar models with coherent amplitudes a u, a′ u and scalar intensities bu2 ,
b′ u2 (a, b, a′ , b′ ≥ 0) admit conversion from the first to the second exactly when

                                      a′ ≤ a,     a′ + b′ ≤ a + b.

Necessity follows from the contraction and trace budgets. Sufficiency follows by retaining coherent
strength a′ , thinning the original intensity to min(b, b′ ), and converting at most a−a′ of the coherent

                                                   10


strength to supply the remainder. This gives a strict operational order even at fixed total strength
a + b, for which the fidelity to the vacuum is identical. No rare-event contribution can generate a
linear coherent amplitude, because its first derivative at the vacuum is zero.
    More generally mutual conversion forces equality of ∥z(u)∥ and ∥z ′ (u)∥ for all u. The coherent
contraction is therefore isometric on the complex span of the amplitudes: the positive defect I −L∗ L
annihilates every amplitude. Hence Ψ(zz ∗ ) = 0 on the model, and both directions must preserve the
intensity trace. On the joint support of the intensities each CP mark conversion is trace preserving,
because a finite positive sum of model intensities has full support there. Its outputs lie in the
corresponding target support: every positive input on the joint support is dominated by a multiple
of that sum. Conversely such an isometry and two trace-preserving mark conversions suffice. Thus
the two sectors are not reversibly interchangeable. This comparison is specific to pure-reference
hybrid limits; no analogous classification of faithful thermal baselines is asserted.

Two operational witnesses of the scalar conversion order. At any fixed nonzero local
magnitude t, consider (i) equal-prior discrimination of +t from −t, and (ii) detection of t against
zero with zero false alarms. The optimal success probability in (i) and optimal power in (ii) are,
respectively,                          p
                                  1 + 1 − e−4at2                                 2
                         Sa (t) =                   ,     Pa+b (t) = 1 − e−(a+b)t .
                                           2
For (i) the mark register is identical at the two alternatives and the coherent-state squared overlap
        2
is e−4at . For (ii), a positive test effect with zero vacuum expectation annihilates the joint vacuum,
so the complement of the vacuum projector attains the maximum. Both functions are strictly in-
creasing in their indicated resource. Consequently these two decision problems witness every failure
of the scalar conversion criterion: domination in both is equivalent to exact channel convertibility
for the full scalar model, not just the three tested parameters.
    The witness is robust to approximate simulation. Suppose a channel simulates the primed
experiment with uniform half trace error at most ϵ at 0, ±t. Pulling back the optimal sign test
gives ϵ ≥ [Sa′ (t) − Sa (t)]+ , where [v]+ = max(v, 0). For the second test, its pulled-back effect has
                                             2             2
null probability at most ϵ. Put p = e−bt and c = e−at . At false-alarm probability at most α, the
source’s maximal detection power is
                                  (            √      p
                                    1 − p + p( cα + (1 − c)(1 − α))2 , α ≤ c,
                         R(α) =
                                    1,                                      α > c.

Indeed all nonempty mark sectors can be accepted freely; on the empty sector this is the two-
pure-state testing curve, obtained by a rank-one effect in the span of the vacuum and the coherent
alternative (or a scalar effect if they coincide). The bound follows also from fidelity monotonicity
for the binary test. Thus Pa′ +b′ (t) − ϵ ≤ R(ϵ) is necessary. Since R(0) = Pa+b (t) and R is contin-
uous, every strict total-resource violation entails a positive error floor. These are experimentally
interpretable, quantitative witnesses, rather than an assertion that every arbitrary multivariate
conversion is decided by two tests.
    For
      √ example at t = 1 and fixed total strength a + b = 1, pure coherence has sign success
(1 + 1 − e−4 )/2 ≃ 0.9954, whereas pure leakage has success 1/2. Both have zero-false-alarm
detection power 1 − e−1 ≃ 0.6321 and identical vacuum fidelity. The leakage-to-coherence uniform
conversion error is therefore at least 0.4954. The main equivalence theorem transfers these bounded-
loss tests asymptotically to the corresponding finite-dimensional local models (zero false alarms in
the limit need only give o(1) false alarms before the limit).


                                                  11


Metric information is not complete. In two real parameters, z(u) = u1 + iu2 and z ′ (u) =
u1 − iu2 with E = E ′ = 0 have identical pairwise fidelities. Yet a complex-linear L with L(1) = 1
and L(i) = −i cannot exist. The conversion theorem rules out even zero one-way deficiency on
a neighborhood of zero. This is a simple illustration of phase-sensitive information invisible to
pairwise fidelity, not a new claim about the impossibility of conjugation.


9    Scope
A rotating pure family may have quadratic reference-kernel population while E = 0; the raw kernel
population is not the singular intensity. Conversely
                                            √        the one-sided family diag(1 − x, x), x ≥ 0, has
a diverging expected rare count at x = u/ N for u > 0 and requires a different scale (x = u/N
for a finite Poisson count). Our assumptions are therefore essential. The argument does not cover
reference spectra approaching zero with N , infinite-dimensional reference states, correlated copies,
arbitrary quantum channel experiments, Fisher derivative convergence, or unbounded-loss transfer.
The channel construction is an existence and statistical-equivalence result, not a circuit complexity
result. The degenerate-spectrum step does not supply a global polynomial rate.


Research and reproducibility statement
All claims in this article are analytical; the proofs are contained here apart from explicitly cited
established results, in particular fixed-rank strong LAN. Component-level floating-point checks
covered Schur branching ratios, rare-mark preservation, singular decomposition, the spectral bridge,
and coherent/mark conversion identities. They are not interval-certified and do not establish the
asymptotic theorems. No experimental data are asserted. AI assistance (OpenAI ChatGPT) was
used for derivation, adversarial inspection, numerical verification and drafting. No independent
formal proof certificate or historical priority certification is claimed.


References
 [1] M. Guţă and A. Jenčová, Local asymptotic normality in quantum statistics, Commun. Math.
     Phys. 276, 341–379 (2007).

 [2] J. Kahn and M. Guţă, Local asymptotic normality for finite dimensional quantum systems,
     Commun. Math. Phys. 289, 597–652 (2009), arXiv:0804.3876.

 [3] S. Lahiry and M. Nussbaum, Minimax estimation of low-rank quantum states and their linear
     functionals, Bernoulli 30, 610–635 (2024), doi:10.3150/23-BEJ1610.

 [4] C. Butucea, M. Guţă and M. Nussbaum, Local asymptotic equivalence of pure states ensem-
     bles and quantum Gaussian white noise, Ann. Statist. 46, 3676–3706 (2018), doi:10.1214/17-
     AOS1672.

 [5] A. Fujiwara and K. Yamagata, Noncommutative Lebesgue decomposition and contiguity with
     applications in quantum statistics, Bernoulli 26, 2105–2142 (2020), doi:10.3150/19-BEJ1185.

 [6] M. Tsang, Poisson quantum information, Quantum 5, 527 (2021), doi:10.22331/q-2021-08-19-
     527.


                                                 12


[7] M. Keyl and R. F. Werner, Estimating the spectrum of a density operator, Phys. Rev. A 64,
     052311 (2001).

 [8] R. O’Donnell and J. Wright, Quantum spectrum testing, arXiv:1501.05028 (2015).

 [9] A. Fujiwara, Foundations of quantum local asymptotic normality via information geometry
     (2026), doi:10.1007/s41884-026-00207-5.

[10] A. Chefles, R. Jozsa and A. Winter, On the existence of physical transformations between sets
     of quantum states, Int. J. Quantum Inf. 2, 11–21 (2004), arXiv:quant-ph/0307227.


                                               13
