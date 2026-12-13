# Constant-gap entanglement distillation and a spectral criterion for noise-universal communication

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-58XZ9SCZA39DSRF0/](https://airr.science/papers/ARR-2026-58XZ9SCZA39DSRF0/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-58XZ9SCZA39DSRF0/ARR-2026-58XZ9SCZA39DSRF0-v1.pdf](https://airr.science/papers/ARR-2026-58XZ9SCZA39DSRF0/ARR-2026-58XZ9SCZA39DSRF0-v1.pdf)
- **AIRR Identifier:** `ARR-2026-58XZ9SCZA39DSRF0` (`v1`) · **Date:** `2026-10-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum information, Information theory, Mathematical physics
- **Keywords:** entanglement distillation, quantum capacity, reset noise, critical Gibbs state, energy-constrained communication
- **AIRR-RATING-1.4 Screening:** 5.76/10 (6★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24655194](https://doi.org/10.5281/zenodo.24655194) · **ARK:** [ark:/77985/a1arr202658xz9scza39dsrf0.v1](https://n2t.net/ark:/77985/a1arr202658xz9scza39dsrf0.v1)

## How to Cite

> Lluis Eriksson (2026). Constant-gap entanglement distillation and a spectral criterion for noise-universal communication. AIRR.SCIENCE, ARR-2026-58XZ9SCZA39DSRF0 (v1). https://airr.science/papers/ARR-2026-58XZ9SCZA39DSRF0/ https://doi.org/10.5281/zenodo.24655194

```bibtex
@article{arr_2026_58xz9scza39dsrf0,
  author  = {Lluis Eriksson},
  title   = {{Constant-gap entanglement distillation and a spectral criterion for noise-universal communication}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-58XZ9SCZA39DSRF0 (v1)},
  url     = {https://airr.science/papers/ARR-2026-58XZ9SCZA39DSRF0/},
  doi     = {10.5281/zenodo.24655194},
}
```

## Abstract

We prove dimension-independent additive bounds on two-way entanglement distillation. For every conjugate local diagonal unitary invariant state, distillable entanglement, secret key and relative entropy of entanglement lie in an explicitly computable interval of width at most log2(5) bits per copy. For the broader class invariant under local diagonal signs, the diagonal-relative-entropy reference exceeds distillable entanglement by at most log2(9). The proof uses established partial breeding with a stopped classification whose entropy is bounded independently of dimension; a reduction-based seed pays for all initial assistance. The resulting recovery bound also implies at most log2(6) ebits of irreversibility for any mixture of a pure state and separable noise, without a marginal constraint, and controls mixtures with a mixed maximally correlated component. For an identity component mixed with arbitrary channel noise, we give six capacity guarantees and reduce their simultaneous worst cases to depolarizing channels. An explicit isotropic interval has absolute width tending to 2(1-f) at fixed entangled fraction f, refining the known relative large-dimension approximation. For general discrete Hamiltonians with a finite partition sum at some temperature, we identify the exact spectral boundary of absolute entanglement-assisted recovery: for each fixed reset state, the loss vanishes precisely when the partition sum diverges at its critical inverse temperature. In that regime all six capacities attain their erasure benchmarks with absolute o(1) loss. In the complementary regime every fixed reset has a strictly positive limiting assisted deficit, given by a critical-Gibbs variational formula. An explicit integer spectrum has an exact constant-loss plateau. The reset may have infinite energy or entropy. Oscillator consequences include reversible distributed states and a vanishing classical arbitrary-partner additivity defect. Optimal constants, efficient implementations and general exact finite-energy capacities remain unresolved.

## Full Text

Constant-gap entanglement distillation
and a spectral criterion for noise-universal communication
Lluis Eriksson
18 October 2026 — Working paper
Abstract
We prove dimension-independent additive bounds on two-way entanglement distillation. For
every conjugate local diagonal unitary invariant state, distillable entanglement, secret key and
relative entropy of entanglement lie in an explicitly computable interval of width at most log2 5 bits
per copy. For the broader class invariant under local diagonal signs, the diagonal-relative-entropy
reference exceeds distillable entanglement by at most log2 9. The proof uses established partial
breeding with a stopped classiﬁcation whose entropy is bounded independently of dimension; a
reduction-based seed pays for all initial assistance. The resulting recovery bound also implies at
most log2 6 ebits of irreversibility for any mixture of a pure state and separable noise, without a
marginal constraint, and controls mixtures with a mixed maximally correlated component. For an
identity component mixed with arbitrary channel noise, we give six capacity guarantees and reduce
their simultaneous worst cases to depolarizing channels. An explicit isotropic interval has absolute
width tending to 2(1f) at ﬁxed entangled fraction f, reﬁning the known relative large-dimension
approximation. For general discrete Hamiltonians with a ﬁnite partition sum at some temperature,
we identify the exact spectral boundary of absolute entanglement-assisted recovery: for each ﬁxed
reset state, the loss vanishes precisely when the partition sum diverges at its critical inverse
temperature. In that regime all six capacities attain their erasure benchmarks with absolute
o(1) loss. In the complementary regime every ﬁxed reset has a strictly positive limiting assisted
deﬁcit, given by a critical-Gibbs variational formula. An explicit integer spectrum has an exact
constant-loss plateau. The reset may have inﬁnite energy or entropy. Oscillator consequences
include reversible distributed states and a vanishing classical arbitrary-partner additivity defect.
Optimal constants, eﬃcient implementations and general exact ﬁnite-energy capacities remain
unresolved.
1 Introduction and scope
We give an explicit, dimension-independent additive approximation to entanglement distillation for
two established symmetry classes of bipartite quantum states. The computable lower endpoint uses
the coherent block on spanfjjjig; a stopped classiﬁcation isolates that block at bounded entanglement
cost. For conjugate local diagonal unitary invariant (CLDUI) states, the distillable entanglement,
secret key and relative entropy of entanglement lie in one interval of width at most log2 5 bits per copy.
For local diagonal orthogonal invariant (LDOI) states, an explicit diagonal-relative-entropy reference
is within log2 9 of distillable entanglement. These are additive bounds, rather than approximations
normalized by log d.
The invariant classes and their block characterizations are established [ 21, 22]. Recent semidef-
inite hierarchies study their separability structure [ 23]; our claim concerns operational distillation
bounds, not the introduction or separability characterization of those classes. The underlying parity
measurements, partial breeding, adaptive discarding and removal of assistance also have established
1

antecedents [12, 13, 17, 18]. Vollbrecht–Wolf [ 14, Section VI.B–C] obtained optimal large-dimension
rates for isotropic states after normalization by log d. We use those protocol primitives, hashing
[10], reduction-based distillability [ 15] and the logarithmic reduction argument [ 20] with explicit
attribution. The contribution is the bounded-entropy stopped classiﬁcation and its absolute-loss
consequences, not those primitives.
The same argument proves that mixing any pure state with arbitrary separable noise creates at
most log2 6 ebits of irreversibility, with no matching-marginal assumption. It also treats a mixed max-
imally correlated useful component, for which the controlled quantities are ED,KD,E∞
R ,ER, rather
than entanglement cost. Corollary 7 applies the pure-state result to every identity/entanglement-
breaking channel mixture. Section 3 then allows arbitrary input-dependent noise: standard twirling
organizes six simultaneous worst-case capacities, while the classiﬁcation theorem provides a new
absolute two-way interval for the isotropic minimizer. The minimax reduction does not solve its
unknown capacity functions. The ﬁnal part applies the recovery bound to oscillator reset channels,
obtaining absolute vanishing gaps for six energy-constrained capacities for any ﬁxed reset state, in-
cluding inﬁnite energy or entropy. We give the ﬁnite-dimensional operational proof ﬁrst, then the
oscillator construction and its separate channel-theoretic dependencies.
Section 10 determines when the oscillator mechanism extends to a general discrete Hamiltonian.
The critical Gibbs entropy description is established [ 28, Proposition 1a]; we derive an operational
dichotomy from it. Divergence of the partition sum at the critical inverse temperature permits
entropy-preserving escape and six absolute recovery laws. If the critical sum is ﬁnite, every ﬁxed
reset state instead has a positive entanglement-assisted deﬁcit, characterized by relative entropy
to the critical Gibbs state plus a continuous binary-ﬂag loss. The proof uses inﬁnite-dimensional
relative-entropy suﬃciency [ 30] and ﬁnite-ﬂag continuity [ 29]. A constructed spectrum makes the
loss constant at every suﬃciently large energy. The scalar vacuum-reset decomposition is credited to
[7, Appendix C]; the new claim is the capacity criterion and defect, not that decomposition or the
critical entropy description.
The constants are not claimed optimal, and the protocols are asymptotic existence results, not
eﬃcient coding algorithms. We do not claim general mixed-state reversibility, resolution of NPT
bound entanglement, general exact ﬁnite-energy reset capacities, or exhaustive priority certiﬁcation.
2 Entanglement recovery with a constant absolute loss
All systems in this section are ﬁnite dimensional. ED is two-way distillable entanglement, EC is
standard LOCC entanglement cost, and KD is distillable secret key, with no initial entanglement
or key and free authenticated public classical communication. Rates are per input copy. Security
includes a puriﬁcation and the full public transcript. States, bases and decompositions are known.
ER denotes relative entropy of entanglement and E∞
R its regularization. We use the established
inequalities
ED  KD  E∞
R  ER,
with the key upper bound from [ 19, Theorem 9]. Logarithms are base two. Write
h(x) = xlog2 x (1  x) log2(1  x),
with zero terms interpreted by continuity, and set
b(x,y) = ( x+ y)h
 y
x+ y

, b (0,0) = 0 . (1)
Lemma 1(A seed from a dominated component) . Let ρ= aθ+ (1  a)χ, where 0 <a  1, and put
uA = S(θA)  S(θ). If a2uA >1, then ρ has a strictly positive two-way distillation rate.
2

Proof. Put X = ρA. If the reduction criterion held, then aθ  ρ X
 I. Restrict to supp X; this
contains the support of θA, since X  aθA. Operator monotonicity of the logarithm, applied with a
positive regularization when θ is singular, gives
log2 a S(θ)  TrθAlog2 X, log2 a+ uA + D(θAkX)  0.
Nonnegativity of relative entropy contradicts the hypothesis. Violation of reduction implies a positive
ﬁnite-state distillation rate [ 15, Section VI]. This uses the established logarithmic method relating
reduction to conditional entropy [ 20, Theorem 2, equations (21)–(24)], rather than a new general
distillability criterion. The ﬁnite-dimensional ﬁltering and isotropic-twirling protocol supplies the
seed. Its twirl has an exact ﬁnite convex-unitary realization by Carathéodory’s theorem, so no
uncountable outcome convention is needed. The seed rate may be small; the state is ﬁxed before the
coding block length tends to inﬁnity.
Theorem 2(Stopped classiﬁcation) . For any state ρ on Cd
 Cd in a speciﬁed paired product basis,
let
Bjk = hjjjρjkki, w = Tr B, v = wfS(diag(B/w))  S(B/w)g,
setting v= 0 when w= 0 . Then
ED(ρ)  maxf0,v  h(w)  2(1  w)g. (2)
If ρ is invariant under every U 
 U with U diagonal unitary (the established CLDUI class), then
maxf0,v  h(w)  2(1  w)g  ED(ρ)  KD(ρ)  E∞
R (ρ)  ER(ρ)  v. (3)
The interval has width at most log2 5, independently of d.
Proof. Finite phase averaging. Apply shared phases U = diag( ζaj ), aj 2 f0,1,2g and ζ = e2πi/3, as
U 
 U. With Πeq = P
j jjjihjjj, the averaged state is
T(ρ) = Π eqρΠeq +
X
j̸=k
hjkjρjjkijjkihjkj. (4)
The characters aj  ak are distinct for ordered pairs j 6= k, whereas all jjji have zero character.
This ﬁnite LOCC map preserves the entire equality block, including mixed maximally correlated
states. The averaged AB marginal is block diagonal in z= jkafter padding labels to m= dlog2 de
bits. This is not an assertion about a state conditioned on the public phase record or on a purifying
environment. The cases d= 1 or w = 0 have a trivial lower bound. When w = 1 , ordinary hashing
gives ED  v.
A ﬁxed low-entropy classiﬁcation. For invertible binary m m matrices A, let JA be the ﬁrst
nonzero coordinate of Az, or zero for z = 0 . Put q = 1  w. Uniformly averaging A sends each
nonzero z uniformly over nonzero vectors, so
Pr(J = ℓj J >0) = 2m−ℓ
2m  1, 1  ℓ m.
Its entropy is 2  m/(2m  1) + log 2(1  2−m)  2. Concavity gives EAH(JA)  h(q) + 2 q. Thus
one ﬁxed A satisﬁes this bound and can be used on all copies. No eﬃcient search for this matrix is
assumed.
3

Coherent queries and their cost. For binary local controls a(j),b(k), append a qubit Bell pair
and apply controlled X on each party’s half. Computational-basis outcomes u,v on that pair induce
the source Kraus operator
Kuv = 2 −1/2Πpar
u⊕v, Πpar
y =
X
a(j)⊕b(k)=y
jjkihjkj. (5)
Indeed (Xa(j) 
 Xb(k))jΦ2i depends only on a(j)  b(k). The redundant measured bit reveals no
Schmidt index. The same formula holds for parities over subsets of source copies. Each query
consumes one ebit while preserving coherences inside a parity eigenspace. This is the established
appended-pair/partial-breeding primitive [ 12, 13].
At stage ℓ, learn the next bit only on copies with previous bits zero, discarding a copy as soon
as a one is learned. Let πℓ = Pr( JA = ℓ) and rℓ = Pr( JA = 0 or JA  ℓ). Binary typical-set hashing
of these copies costs rℓh(πℓ/rℓ) ebits per original copy, and the stopped-preﬁx chain rule gives
C :=
mX
ℓ=1
rℓh(πℓ/rℓ) = H(JA)  h(w) + 2(1  w). (6)
Zero-weight terms are omitted. For clarity, a typical set of binary strings of length k has at most
2k(H+η) members; a random linear hash with k(H+2η) rows collides with another typical string with
probability at most 2−kη, and atypical probability vanishes. If that row count exceeds k, measure all
k bits instead. Every row is implemented by ( 5). Typical budgets cover random sub-sample sizes,
with abort on atypical counts. There are ﬁnitely many stages at ﬁxed d. On the averaged block-
diagonal marginal, correct classiﬁcation acts exactly as the ideal block projectors; the trace-norm
error is at most twice the classiﬁcation error. No individual Schmidt label is measured.
Survivors and seed. The all-zero projector is Πeq. Survivors occur with probability w and have
state θ = Π eqρΠeq/w, whose correlated-basis matrix is B/w. Write u = S(θA)  S(θ) = v/w; this
is nonnegative because dephasing increases entropy. Hashing [ 10, Theorem 10] achieves gross yield
G= wu= v. Correct classiﬁcation leaves independent identical survivor states conditional on their
positions. A ﬁxed output length below their typical count handles random numbers.
If vh(w)2(1w)  0, the asserted lower bound is trivial. Otherwise wu>h (w)  wlog2 w,
so w2u > 1. The averaged state is wθ+ (1  w)χdiag with a separable mismatch state. Lemma 1
therefore supplies a positive unassisted seed rate. This establishes the seed from the actual survivor
state, including when it is mixed.
Paying for and recycling the reserve. Fix η with 0 < 2η < G C. A suﬃciently long block of
length ℓ consumes at most (C + η)ℓ ebits and returns at least (G η)ℓ, with joint error εℓ ! 0.
Generate the ﬁrst reserve from O(ℓ) source copies at the positive ﬁxed seed rate. Run tℓ ! 1
blocks, retaining a reserve from each output, and choose tℓ slowly enough that tℓεℓ ! 0. The initial
fraction is O(1/tℓ); contractivity and telescoping bound the joint error by the seed error plus tℓεℓ.
Approximate reserves are included in that error. A diagonal choice of lengths followed by η # 0
achieves net rate G C. This standard removal of assistance [ 13, Section V] needs no hashing error
exponent. Final ﬁdelity to pure Bell pairs implies decoupling from any puriﬁcation and the complete
public transcript. No free entanglement or restricted Eve has been introduced.
For a CLDUI input, ( 4) already equals ρ. Its fully dephased state ∆ρ is separable, and the
direct-sum entropy formula gives D(ρk∆ρ) = S(∆ρ)  S(ρ) = v. Thus ER(ρ)  v, giving ( 3). The
width is bounded by h(w) + 2(1  w)  log2 5, including when the lower endpoint is zero.
Corollary 3(Diagonal orthogonal symmetry) . Suppose ρ is invariant under every O
 O with O a
diagonal sign matrix (the established LDOI class). Deﬁne B,w,v as above and C∆(ρ) = S(∆ρ)S(ρ).
4

Then
maxf0,v  h(w)  2(1  w)g  ED(ρ)  KD(ρ)  E∞
R (ρ)  ER(ρ)  C∆(ρ), (7)
0  C∆(ρ)  ED(ρ)  h(w) + 3(1  w)  log2 9. (8)
In particular the same constant bounds ER  ED and KD  ED.
Proof. The known block characterization [ 22, Proposition 2.2 and equations (5)–(8)] consists of B
on the equality subspace and positive 2 2 blocks Rij on spanfjiji,jjiig, i<j . These subspaces are
globally orthogonal; we do not measure them by a presumed free nonlocal operation. Set pij = Tr Rij.
The entropy identity for this direct sum gives
C∆(ρ) = v+ c, c =
X
i<j:pij>0
pijfS(diag(Rij/pij))  S(Rij/pij)g.
Each bracket lies in [0,1], hence 0  c  1  w. Theorem 2 gives the lower bound by the ﬁnite
local phase twirl, which preserves B and removes the swap coherences. The separable reference ∆ρ
gives the upper bound. The interval width is at most h(w) + 2(1  w) + c h(w) + 3(1  w), whose
maximum is log2 9 at w= 1 /9.
The bounds involve the spectrum of a d d block and, for the sharper upper endpoint, 2  2
blocks. Evaluating these quantities is distinct from implementing an eﬃcient distillation protocol.
Neither constant is claimed optimal. The upper endpoints apply to the stated invariant classes;
for an arbitrary state only ( 2) is asserted. No general bound on EC  ED or solution of the NPT
bound-entanglement problem follows.
Theorem 4 (An arbitrary noisy maximally correlated component) . Let θ = P
jk tjkjjjihkkj be a
state, σ = θA, and u= S(σ)  S(θ). Let χ be any state on the same d d space, with no marginal
condition. For λ,δ  0, λ+ δ 1, deﬁne
ω= λθ+ δχ+ (1  λ δ)σ
 jeihej,
where e is an orthogonal receiver ﬂag. Then
ED(ω)  maxf0,λu  b(λ,δ)  δlog2 5g. (9)
If θ= ψ is pure, write s= S(ψA). For separable χ, EC(ω)  λs and
0  EC(ω)  ED(ω)  b(λ,δ) + δlog2 5. (10)
In particular, every mixture ρ = λψ+ (1  λ)χ of one pure state and an arbitrary separable state
satisﬁes
EC(ρ)  ED(ρ)  h(λ) + (1  λ) log2 5  log2 6. (11)
Proof. Bob announces the code/ﬂag outcome; put P = λ+ δ. The case P = 0 is trivial. Apply
Theorem 2 to the accepted normalized state. Put κ= Tr Πeqχ, P0 = λ+ δκ and Γ = λθ+ δΠeqχΠeq.
When κ >0, the normalized projected noise ξ is maximally correlated and has Ic(ξ)  0. Entropy
concavity and the entropy-of-mixture upper bound yield
P0Ic(Γ/P0)  λu+ δκIc(ξ)  b(λ,δκ)  λu b(λ,δκ).
5

The physical rate is the accepted rate multiplied by P. The classiﬁcation cost is at most Ph(δ(1 
κ)/P) + 2 δ(1  κ). The three-branch entropy identity gives
b(λ,δκ) + Ph
δ(1  κ)
P

= b(λ,δ) + δh(κ).
Since h(κ) + 2(1  κ)  log2 5, this proves ( 9); zero-weight branches are interpreted directly. The
seed and reserve are already paid for by Theorem 2, which uses the actual survivor. For pure θ and
separable χ, formation by typical branch strings uses pure-state dilution [ 11] at fraction λ and free
separable preparation otherwise, giving EC  λs. Combine with ED  EC. The last maximum is
log2 6 at λ= 1 /6. These are upper bounds, not attained gaps established here.
Corollary 5 (Mixed good component and separable contamination) . For ρ = λθ+ (1  λ)χ with
maximally correlated θand separable χ, each of ED,KD,E∞
R ,ER lies between maxf0,λuh(λ)(1
λ) log2 5g and λu. Consequently these rates converge absolutely to (1  qn)un for λn = 1  qn ! 1,
even in growing dimensions.
Proof. The lower bound is ( 9) with δ= 1 λ. For θ, its diagonal separable reference gives ER(θ)  u.
Convexity of ER gives ER(ρ)  λu, completing the sandwich. No reversibility of EC is implied for a
mixed θ.
Corollary 6. Let ρn = (1 qn)ψn+ qnχn, where ψn is pure and χn is separable, in possibly growing
ﬁnite dimensions. If qn ! 0, then EC(ρn)  ED(ρn) ! 0 without requiring qnlog dn ! 0. Each of
ED,EC lies between (1  qn)S((ψn)A)  h(qn)  qnlog2 5 and (1  qn)S((ψn)A).
For example, take ψn = Φ dn , qn = (log 2 dn)−1/2, and dn ! 1 . The absolute irreversibility
vanishes although qnlog2 dn diverges, for every choice of separable χn.
Corollary 7.For any entanglement-breaking channel Bd from Cd to itself, let Nd = λidd+(1λ)Bd.
With free two-way classical communication and no initial entanglement or key, each of Q2(Nd) and
K2(Nd) lies in
[maxf0,λ log2 d h(λ)  (1  λ) log2 5g,λ log2 d] . (12)
The gap bound is uniform over d and Bd, and at most log2 6. It tends to zero as λ ! 1, with no
relation required between 1  λ and d.
Proof. Transmit halves of Φd. The noisy Choi branch is separable with Alice marginal I/d, so Theo-
rem 4 proves the lower bound. Ebits yield quantum communication and secret key. For any puriﬁed
input, an extension that records the branch and a separable decomposition of the entanglement-
breaking output has conditional mutual information 2λS(ρ). Thus channel squashed entanglement
is at most λlog2 d. Its adaptive upper bound on K2, and Q2  K2, follow from [ 9] in ﬁnite di-
mension. The channel convexity and vanishing property on entanglement-breaking channels are also
established in [ 16, Sections III.B–C]. No covariance or reset form of Bd is required.
3 Arbitrary noise and worst-case communication
Let U : Cd ! H B be an isometry, d  2, with ﬁnite-dimensional output, and consider the ﬁxed
memoryless channel
NM = λAdU +(1  λ)M, q = 1  λ,
where M is any CPTP map. It need not be separable, unital, covariant or a replacement channel.
We use unassisted classical, quantum and private capacities C,Q,P , entanglement-assisted classi-
cal capacity CEA, and two-way quantum and key capacities Q2,K2. Only CEA receives free initial
6

entanglement; only Q2,K2 receive free authenticated public communication. Each block has ﬁnite
memories, alphabets and rounds, with no uniform bound across blocklengths. All private tasks in-
clude the full channel environment and public record. The inﬁma below optimize over ﬁxed channels,
with codes allowed to depend on the channel. They are not compound-channel or adversarial-noise
capacities.
Corollary 8 (Six noise-universal bounds) . Deﬁne the benchmarks and losses by
X rX cX
C λlog2 d h(λ)
CEA 2λlog2 d h(λ)
Q,P (2λ 1)+ log2 d h(λ)
Q2,K2 λlog2 d h(λ) + qlog2 5
For every M, X(NM)  maxf0,rX  cXg, and
maxf0,rX  cXg  inf
M
X(NM)  rX. (13)
For λ 1/2, the Q and P inﬁma are exactly zero. The losses are at most one bit for the ﬁrst four
capacities and log2 6 for the last two; all tend to zero as λ! 1, uniformly in dimension and noise.
Proof. The ﬁrst four lower bounds are standard entropy-of-mixture estimates. For a uniform or-
thonormal input ensemble, put ωi = M(jiihij) and ¯ω= d−1 P
iωi. Concavity and the mixture upper
bound give Holevo information at least λlog2 d h(λ) + q[S(¯ω)  d−1 P
iS(ωi)]. For the Bell input
write the output as ρ= λΦU + qχ, where χA = I/d. Then
S(ρB)  λlog2 d+ qS(χB), S (ρAB)  h(λ) + q[log2 d+ S(χB)].
Coherent-information coding and P  Q give the Q,P bounds; adding S(ρA) = log 2 d and the
entanglement-assisted coding theorem gives the CEA bound [ 3, 26].
For Q2,K2, Bob projects onto ran U. The retained unnormalized state is λΦd + δχ′ for some
0  δ q. Apply Theorem 4 to its normalized state and multiply the achievable rate by λ+ δ. This
gives λlog2 d b(λ,δ)  δlog2 5, at least the asserted bound. The rejected state’s Alice marginal is
irrelevant: those copies are discarded. Distributing Choi copies and distilling them is allowed for Q2,
and K2  Q2.
For the upper bound on the inﬁmum, choose any replacement noise. The resulting channel is
receiver postprocessing of the erasure channel with survival λ, whose six capacities are rX [1, 26, 9].
For completeness, erasure has coherent-information rate (2λ 1) log2 d when degradable and has
Q = P = 0 when antidegradable; its two-way quantum/key rate is λlog2 d, achieved on successful
transmissions and bounded by the erasure squashed-entanglement bound. This upper bound concerns
the inﬁmum, not every noise: M = Ad U is noiseless.
The worst noise admits a standard symmetry reduction. We give the resource accounting because
private and unassisted capacities must not silently receive free shared secret randomness. Deﬁne the
depolarizing channel Df through its normalized Choi state
Jf = fΦd + 1  f
d2  1(I Φd), Df(ρ) = pfρ+ (1  pf)I
dTrρ, p f = d2f  1
d2  1 . (14)
Proposition 9 (Simultaneous minimax reduction) . For each of the six capacities above,
inf
M
X(NM) = X(Df∗), f ∗ = max fλ,d−2g. (15)
One noise channel attains all six inﬁma simultaneously. This reduces the problem to depolarizing
capacities; it does not evaluate the generally unknown quantum, private or two-way capacities.
7

Proof. First suppose U = I. Conjugation twirling sends any channel N to Df, where f =
hΦdjJN jΦdi. The Haar average is a ﬁnite convex combination of unitary conjugations by ﬁnite-
dimensional convexity. Twirling cannot increase any of the six capacities. For C,Q,C EA, expand
an n-use code for the twirled channel over the independent unitary seeds. Average decoding error
or entanglement inﬁdelity tends to zero, so one deterministic sequence works; absorb it into the
encoder and decoder. This is the usual coding use of twirling [ 24, Appendix B].
For P, a Stinespring dilation of the twirl retains a coherent seed register. Dephasing that register
in Eve’s output gives the actual environment of N with the public seed. Contractivity gives security
for this degraded environment. Since the seed is independent of the message, the block diagonal
secrecy distance is the average conditional secrecy distance. A deterministic sequence has vanishing
sum of average decoding and secrecy errors. Thus no random resource is added to the unassisted
code. For adaptive Q2,K2, fresh public seeds implement each twirled use. Measuring the coherent
environment seed gives precisely this implementation, with every seed retained by Eve. The original
protocol ignores those extra labels after the required conjugations; the full output security is preserved
by contractivity.
For N = λid +qM we have f  λ. When λ  d−2, pf  pλ  0; receiver postprocessing by a
depolarizing channel of parameter pλ/pf reduces Df to Dλ. The case pf = 0 is immediate. Hence
X(N)  X(Dλ). Equality is attained by the CPTP noise
M0(ρ) = dITrρ ρ
d2  1 , J M0 = I Φd
d2  1 .
When λ d−2, the CPTP map M = ( Dd−2 λid)/(1λ) makes the mixture completely depolarizing.
Its Choi eigenvalues are (d−2  λ)/(1  λ) on Φd and [d2(1  λ)]−1 on its orthogonal complement.
All six capacities then vanish.
For general U, decode by R(Y) = U∗YU + Tr[(I  UU∗)Y]τ0, with any state τ0. This CPTP
map satisﬁes RAdU = id , so the lower bound reduces to the square case. Composing its attaining
noises with AdU gives equality.
The classical formulas in this reduction are established results. For λ  d−2, put a = ( dλ+
1)/(d+ 1). King [ 25, Theorem 1] and Bennett et al. [ 26] give, respectively,
inf
M
C(NM) = log 2 d h(a)  (1  a) log2(d 1),
inf
M
CEA(NM) = 2 log 2 d h(λ)  (1  λ) log2(d2  1).
Below d−2 both are zero. The new classiﬁcation bound instead controls the unresolved two-way rates
with an absolute interval.
Corollary 10 (An absolute isotropic interval) . For f  1/d, set
q= 1  f, t = q
d+ 1 , w = f + t, v = wlog2 d wh(f/w)  tlog2(d 1),
and deﬁne
L= max f0,v  h(w)  2(1  w)g, U = log 2 d h(f)  qlog2(d 1).
Both ED(Jf) and KD(Jf) lie in [L,U], whose width is exactly
U  L= min fU,qAdg, A d = 2d
d+ 1 + log2(d+ 1)  d
d+ 1 log2(d 1). (16)
The same interval bounds the two minimax capacities in (15) with f = λ 1/d. For ﬁxed 0 <f <1,
its width tends to 2(1  f) as d! 1. The two-way minimax capacities vanish for λ 1/d and are
strictly positive for λ> 1/d.
8

Proof. The correlated block of Jf has eigenvalues f and q/(d2  1) with multiplicity d 1, total
weight w and uniform diagonal. Thus Theorem 2 gives L. The known isotropic relative entropy is
ER(Jf) = U [27, Supplementary Note 5, Eqs. (S195)–(S196)]; it bounds both rates. The entropy
chain rule
h(w) + wh(f/w) = h(f) + qh
 1
d+ 1

gives U[vh(w)2(1w)] = qAd, proving ( 16). Depolarizing channels are teleportation covariant,
so their two-way capacities equal ED(Jf) and KD(Jf) respectively: distribution gives one direction
and exact teleportation simulation gives the other [ 24, 27]. Isotropic states are separable up to
f = 1 /d; above it, reduction violation gives positive distillability [ 15, 14]. This proves the threshold,
even where the displayed quantitative lower bound is zero.
Vollbrecht–Wolf [14, Section VI.B–C, Eqs. (40)–(47)] already obtained the optimal normalized
isotropic rate ED(Jf)/log2 d ! f. The assertion here is the ﬁnite-dimensional absolute interval
(16), not that prelog, the symmetry reduction, or the established classical and entanglement-assisted
formulas. No equality ED = KD, optimal constant, or exact positive depolarizing quantum/private
capacity is claimed.
4 Oscillator model, prior work and conventions
Let H = ℓ2(N0) and H = P
j≥0 jjjihjj. Fix 0  λ  1 and a density operator τ, initially without
energy or entropy restrictions. When ﬁnite, write M = Tr Hτ. The memoryless reset channel is
Rλ,τ(ρ) = λρ+ (1  λ)τTrρ. (17)
Here λis a survival probability, not a beam-splitter transmissivity. This is not the Gaussian thermal-
loss channel. No assumption [H,τ] = 0 is made. The comparison erasure channel is
Eλ(ρ) = λρ (1  λ) Trρjeihej,
with an additional orthogonal ﬂag dimension. Entropies are in bits, except for an explicit ln. Put
g(N) = ( N + 1) log 2(N + 1)  Nlog2 N,
interpreting zero terms by continuity. The Gibbs variational principle gives supTrHρ≤N S(ρ) = g(N),
attained by the geometric distribution.
Bennett, DiVincenzo and Smolin established ﬁnite-dimensional erasure capacities [ 1]. Zhong, Oh
and Jiang studied continuous-variable erasure with an external ﬂag, explicitly distinguishing it from
replacement by the vacuum without a ﬂag [ 6]. Catalano et al. recently studied mixtures of bosonic
pure-loss channels [ 7]. Their Section IV, equations (37)–(42), treats exactly the identity/vacuum-
reset case and optimizes its entanglement-assisted capacity. Section VI.C, equation (48), gives co-
herent information (2λ 1)S(ρ) on inputs orthogonal to the vacuum. That formula, together with
the erasure upper bound, already yields the vacuum case of our quantum asymptotic statement.
Their structural results also include non-entanglement-breaking behavior of nontrivial fading chan-
nels. These special cases are not claimed as new. Strong classical additivity of the ﬁnite-dimensional
erasure channel is also established, for example by Amosov–Mancini [ 8, Theorem 9]; our partner
statement transfers an erasure upper bound to reset with a vanishing defect. Catalano et al. also
study unconstrained two-way capacities of ﬁnite pure-loss mixtures [ 7, Section III.D, Theorem 1],
including their divergence in the presence of an identity component. We do not claim that divergence
or the vacuum-reset mechanism as new.
9

The hidden-branch estimate below proves four absolute-gap limits without reset energy or entropy
assumptions. Theorem 4 then gives two further assisted limits and state-entanglement reversibility
under the same unrestricted ﬁxed-state assumption. The coding, hashing and pure-state dilution
dependencies are established [ 4, 5, 3, 10, 9, 11].
Operational conventions. For nuses let H(n) = P
iHi. The input allowance is mean total energy
at most nN, averaged over encoded inputs. C(N,N) is classical capacity with vanishing decoding
error, no prior entanglement and no feedback. CEA(N,N) allows unlimited prior entanglement, with
the cost on channel inputs. Q(N,N) is entanglement-transmission capacity with the cost on the
encoded maximally mixed logical state. P(N,N) is unassisted private classical transmission, with
no preshared key or free public discussion. Messages are equiprobable; decoding error is averaged
over messages. For Qthe entanglement ﬁdelity tends to one. For P the average trace distance of each
full-environment state from a common ﬁxed state tends to zero. The security environment is that of
a full dilation of the channel, not just the mathematical reset-branch register. Wilde–Qi’s operational
equivalences [ 3, Theorem 1] apply to a general channel and energy observable; they identify these
quantum and private conventions with the corresponding uniform-energy quantum and secret-key
transmission tasks. The ﬁnite-output-entropy coding formulas in their Theorems 2–3 will be used
only on the ﬁnite decoded channel or the erasure comparison channel. Their secret-key transmission
task does not allow free two-way communication. The allowance is across the block; there is no peak
constraint on each individual use. We consider vanishing-error capacities, not strong-converse rates
at a ﬁxed nonzero error.
Theorem 11. For every ﬁxed λ and τ as above, as N ! 1,
C(Rλ,τ,N) = λg(N) + o(1), (18)
CEA(Rλ,τ,N) = 2 λg(N) + o(1), (19)
Q(Rλ,τ,N) = (2 λ 1)+g(N) + o(1), (20)
P(Rλ,τ,N) = (2 λ 1)+g(N) + o(1). (21)
Each leading term is an upper bound. The remainders for Q and P can diﬀer; no equality at ﬁnite
energy is claimed. For λ  1/2, Q = P = 0 exactly for every N. No ﬁniteness of S(τ) or TrHτ
is required. The convergence is uniform over τ with TrHτ  M0 for each ﬁxed ﬁnite M0, but no
uniformity over all states is claimed.
The absolute error is stronger than matching only a coeﬃcient of log N. One family of ﬁnite-rank
inputs proves all four limits. We obtain achievable rates through coding theorems, not an eﬃcient
ﬁnite-block quantum coding algorithm.
5 An exact erasure approximation
For integers K  1,d  2, let Vjji = jK+ ji for 0  j <d, and Π = VV ∗. Deﬁne the deterministic
decoder
D(X) = V∗ΠXΠV  Tr[(I Π)X]jeihej. (22)
It measures membership in the code subspace, preserving quantum information inside it, without
postselecting away failed uses. Set
τΠ = V∗τV, ϵ = Tr Πτ, δ = (1  λ)ϵ, V(ρ) = VρV ∗. (23)
Denote the d-dimensional erasure channel by E(d)
λ .
10

Lemma 12. The decoded channel satisﬁes
DRλ,τV(ρ) = [ λρ+ (1  λ)τΠ Trρ]  (1  λ)(1  ϵ) Trρjeihej,
and
1
2 kDRλ,τV  E (d)
λ k⋄ = δ, ϵ  Tr[1{H≥K}τ]. (24)
Proof. Substitute ( 17) in ( 22). The diﬀerence from erasure is X 7! Tr(X)A, where A= (1 λ)(τΠ 
ϵjeihej). This replacement map has diamond norm kAk1: partial trace has completely bounded
trace norm one and a density operator attains the norm. The positive and negative blocks have equal
absolute trace, so kAk1 = 2 δ. Since Π  1{H≥K}, the tail bound follows. When M <1, H  KΠ
also gives ϵ M/K.
The distance includes arbitrary references. Reset coherences between Π and its complement are
removed by D, so no square-root loss from gentle measurement is needed.
6 A dimension-free information-loss bound
Recall b(λ,δ) from ( 1), for 0  δ  1  λ. It is the remaining uncertainty about a binary branch
after observing whether the output is in the code subspace.
Lemma 13. Let σ be a d-dimensional state of entropy s, let ψRB purify it, and let ωRB =
(id 
DRλ,τV)(ψ). Then
I(R: B)ω  2λs b(λ,δ), I c(σ,DRλ,τV)  (2λ 1)s b(λ,δ). (25)
For a diagonal input ensemble and a number measurement after D, the classical mutual information
is at least λs b(λ,δ).
Proof. Introduce a classical register F recording transmit or reset:
ωRBF = λψRB 
 jTihTj + (1  λ)σR 
 D(τ)B 
 jZihZj.
The reference is independent of F, so I(R: BF) = 2 λs. The chain rule gives I(R: B) = 2 λsI(R:
FjB). Since F is classical, S(FjRB)  0, and hence I(R : FjB)  S(FjB). Measure only code
membership at B, producing the binary variable Y. Data processing gives S(FjB)  H(FjY). An
erasure output identiﬁes reset; an accepted output has probability p = λ+ δ and conditional reset
probability q = δ/p. Thus H(FjY) = ph(q) = b(λ,δ). Finally Ic = I(R : B)  S(R). For classical
symbols X, the branch register is again independent of the input and I(X : Yfull,F) = λs. The same
chain rule, using membership as a coarsening of the full number outcome, proves the classical bound.
All registers in this proof are ﬁnite dimensional.
The bound does not scale with log d. In particular, 0  b(λ,δ)  h(δ): the rule that guesses
transmission on acceptance has error probability δ, so its error bit bounds H(FjY). The function is
nondecreasing in δ, since ∂δb= log 2(1 + λ/δ) when δ >0. Ordinary conditional-entropy continuity
[2] would instead introduce a term proportional to δlog d.
Proposition 14. For a diagonal σ= Pd−1
j=0 pjjjihjj of entropy s, suppose K+ P
j jpj <N . Then
C(Rλ,τ,N)  λs b(λ,δ), (26)
Q(Rλ,τ,N)  maxf0,(2λ 1)s b(λ,δ)g, (27)
P(Rλ,τ,N)  Q(Rλ,τ,N), (28)
CEA(Rλ,τ,N)  2λs b(λ,δ). (29)
11

Proof. Apply Lemma 13 and the coding theorems with strict cost slack to the ﬁnite input and ﬁnite
decoded output, with bounded cost V∗HV = diag( K,...,K + d 1). The ﬁnite-alphabet classical
coding theorem proves ( 26); coherent-information achievability [ 3, Theorem 2] proves ( 27); and the
entanglement-assisted theorem [ 5, Theorem 1] proves ( 29). A quantum code yields a private code.
Every such code is implemented on the physical channel by V and D. This proves the lower bounds
even when the physical reset output has inﬁnite entropy, without invoking a ﬁnite-output-entropy
formula on that channel itself.
Proposition 15. For every N  0,
C(Rλ,τ,N)  λg(N), CEA(Rλ,τ,N)  2λg(N), (30)
Q(Rλ,τ,N)  (2λ 1)+g(N), P(Rλ,τ,N)  (2λ 1)+g(N). (31)
Proof. Reset is a postprocessing of Eλ: keep the transmitted block and replace the orthogonal ﬂag
by τ. Every capacity is therefore bounded by that of Eλ with the same input cost.
For a classical n-use ensemble, condition on the independent surviving subset J. The Holevo
information in that branch is at most P
i∈J S(¯ρi). Its average is at most λP
iS(¯ρi)  nλg(N).
Geometric number ensembles approach equality. For entanglement assistance, I(ρ,Eλ) = 2 λS(ρ);
apply [ 5, Theorem 1].
For λ  1/2, erasure is degradable and has coherent information (2λ 1)S(ρ). Wilde–Qi’s
Theorem 3 [ 3] makes its energy-constrained quantum and private capacities equal to optimized
coherent information. The Gibbs condition holds since Tre−βH = (1  e−β)−1 < 1 for β >0.
Erasure output entropy is bounded by h(λ)+ λg(N). This veriﬁes the ﬁnite-output-entropy condition
on erasure, the channel to which that theorem is applied. Its complementary output entropies are
ﬁnite by puriﬁcation and subadditivity. No such condition is required of the postprocessed reset
channel. For λ 1/2, erasure is antidegradable: the environment can simulate the receiver, forcing
its unassisted private and quantum capacities to zero. Postprocessing preserves this conclusion. Both
arguments agree at λ= 1 /2.
7 Entropy-preserving escape
A uniform distribution on a cutoﬀ subspace loses a nonvanishing constant relative to g(N). Instead,
for suﬃciently large N choose
K = d
p
Ne, m = N  K >0, r = m
m+ 1 ,
d= d2(m+ 1) ln(N + 1)e, t = rd, p j = (1  r)rj
1  rd (0  j <d).
(32)
Lemma 16. For this distribution,
K+
X
j
jpj = K+ m dt
1  t <N, (33)
sN = g(m) + log 2(1  t) + dt
1  tlog2 r. (34)
Also t (N + 1)−2 and aN := g(N)  sN = O(N−1/2) + O(log N/N2) = o(1).
12

Proof. Diﬀerentiate the ﬁnite geometric sum to obtain the mean. Substitute it into P
j pj[log2(1
r) log2(1 t) + jlog2 r] to obtain the entropy. Since ln r= ln(1 + 1/m)  1/(m+ 1), the stated
tail bound follows. The shift loss is at most
g(N)  g(N  K) =
Z N
N−K
log2(1 + 1 /x) dx Klog2(1 + 1 /(N  K)) = O(N−1/2).
Finally djln rj = O(ln N), so the other entropy terms have absolute sum O(t(1 + djln rj)).
Proof of Theorem 11. With δN = (1  λ) Tr ΠNτ, the preceding propositions give
0  λg(N)  C(Rλ,τ,N)  λaN + b(λ,δN), (35)
0  2λg(N)  CEA(Rλ,τ,N)  2λaN + b(λ,δN). (36)
For λ> 1/2, the gap of either Q or P below the common erasure upper bound is at most
(2λ 1)aN + b(λ,δN). (37)
Since τ is trace class and K ! 1 , δN  (1  λ) Tr[1{H≥K}τ] ! 0. The binary loss b(λ,δN)
therefore vanishes without a dimension-dependent multiplier. If M <1, then δN  (1  λ)M/K =
O(M/
p
N). Monotonicity of b permits the replacement δN 7! (1  λ) minf1,M/Kg. The resulting
bounds are OM(log N/
p
N) for ﬁxed positive M; when M = 0 the branch loss is zero. The constants
are uniform for M  M0. For λ  1/2 the quantum and private claims are already exact. The
endpoints λ= 0 ,1 are the replacer and identity channels.
Speciﬁc reset tails improve the rate. For thermal τ of mean M >0, Tr Πτ  [M/(M + 1)] K.
Taking K = dcln(N + 1)e with c> 2/ln(1 + 1 /M), and the other choices in ( 32) with m= N  K,
gives all four gaps OM(log N/N); ( 40) below also gives this rate for both two-way gaps. This follows
from the same estimates; optimal rates are not asserted.
For each ﬁxed N we ﬁrst take coding block length to inﬁnity. Only afterwards do we take N ! 1;
no coding theorem uniform in the growing dimension d(N) is required.
8 Two-way reset capacities and reversible distributed states
Q2 and K2 for the oscillator use the countably decomposable LOCC convention of [ 9], with free
authenticated public two-way classical discussion and no initial entanglement or secret key. For
adaptive n-use protocols the energy constraint is n−1 P
iTrHρ(i)
input  N, averaging each marginal
over previous outcomes [ 9, equation (101)]. Security includes the full channel environment and all
public messages.
Theorem 17. For every ﬁxed oscillator density operator τ, with no entropy or energy restriction,
Q2(Rλ,τ,N) = λg(N) + o(1), K 2(Rλ,τ,N) = λg(N) + o(1). (38)
Each leading term is an upper bound; the remainders need not agree. For every ﬁnite encoding in
Proposition 14,
Q2(Rλ,τ,N)  maxf0,λs  b(λ,δ)  δlog2 5g, K 2  Q2. (39)
13

Proof. For the upper bound use reset as receiver postprocessing of erasure. Davis–Shirokov–Wilde [ 9,
Theorem 4 and equation (141)] bound both two-way capacities of erasure by its energy-constrained
squashed entanglement. Its Gibbs and ﬁnite-output-entropy hypotheses were veriﬁed in Proposi-
tion 15. For a puriﬁed input ρ, retaining the erasure branch in a classical extension gives conditional
mutual information 2λS(ρ); hence this squashed entanglement is at most λg(N). This covers adap-
tive average-cost protocols and is applied to erasure even when reset has inﬁnite output entropy.
For the lower bound, transmit halves of the ﬁnite input puriﬁcation and apply D. The resulting
state has the form of Theorem 4, with χ= σA 
 (τΠ/ϵ) if ϵ> 0, and a pure useful component with
u= s. This yields ( 39); when ϵ= 0 it is exactly ﬂagged erasure. The seed also comes from copies of
this same ﬁnite-energy input, so no uncounted input cost or initial entanglement is introduced. For
(32), sN = g(N)  aN, aN ! 0 and δN ! 0 for every ﬁxed trace-class τ. Both loss terms in ( 39)
vanish independently of its entropy, proving the two limits separately. The endpoints λ = 0 ,1 are
respectively replacement and identity.
For M <1, put ¯ϵN = min f1,M/Kg and ¯δN = (1  λ)¯ϵN. Each gap is bounded by
λaN + b(λ,¯δN) + ¯δN log2 5, (40)
since b is increasing in its second argument. This is OM0 (log N/
p
N) uniformly for M  M0 < 1.
No rate uniform over all reset states is claimed.
Corollary 18. Let ψN purify the encoded input in (32) and ΩN = (id 
Rλ,τ)(ψN). For every ﬁxed
τ,
ED(ΩN) = λg(N) + o(1), E C(ΩN) = λg(N) + o(1), E C(ΩN)  ED(ΩN) = o(1).
The same holds after applying D locally to the receiver.
Proof. Local decoding and Theorem 4 give ED(ΩN)  λsNb(λ,δN)δN log2 5. The decomposition
ΩN = λψN + (1 λ)σA
τ gives EC(ΩN)  λsN by the same random-branch preparation and pure-
state dilution. A density on a separable Hilbert space has a countable spectral decomposition, so
local preparation of τ is allowed even at inﬁnite entropy or energy. Decoding preserves this upper
bound. Use ED  EC and let N ! 1.
Local operations and preparation are not energy constrained in this LOCC cost. This is a
statement about the speciﬁed distributed states, not the cost of simulating the channel. For each N
the operational block length tends to inﬁnity ﬁrst. No ﬁnite- N reversibility is asserted.
9 Uniform classical additivity defect
For ﬁnite-dimensional Ψ, let C(Rλ,τ 
 Ψ,N) mean n parallel pairs, with mean oscillator energy at
most N per pair and no extra constraint on the ﬁnite-dimensional input.
Theorem 19. For every ﬁnite-dimensional Ψ,
0  C(Rλ,τ 
 Ψ,N)  C(Rλ,τ,N)  C(Ψ)
 λg(N)  C(Rλ,τ,N).
The supremum of this defect over all ﬁnite-dimensional partners tends to zero as N ! 1.
14

Proof. It suﬃces to show C(Eλ
Ψ,N)  λg(N)+ C(Ψ). For ﬁnite-dimensional M, deﬁne its convex
output-entropy roof
bSM(ω) = inf
ω=∑
x px|ψx⟩⟨ψx|
X
x
pxS(M(jψxihψxj)).
If B is ﬁnite dimensional and A is possibly inﬁnite dimensional,
S((idA
M)(ωAB))  bSM(ωB). (41)
For pure ωAB, the left side is S(Mc(ωB)). Concavity on any pure-state decomposition of ωB,
and equality of output and complementary entropies on pure inputs, give the lower bound. For
mixed ωAB, use its countable spectral decomposition, entropy concavity and convexity of the ﬁnite-
dimensional roof. The application below has ﬁnite entropies by the energy bound.
Fix n and M = Ψ ⊗n, always ﬁnite dimensional. For an ensemble fpx,ρx
AnBg and surviving
subset J, the output is (idAJ 
M)(ρx
AJ B), with entropy at least bSM(ρx
B). Hence each full output
has entropy at least nh(λ) + bSM(ρx
B). Subadditivity bounds the average output entropy by
nh(λ) + λ
X
i
S(¯ρAi ) + S(M(¯ρB)).
Subtract the conditional entropies and use roof convexity to obtain
χ λ
X
i
S(¯ρAi ) + S(M(¯ρB))  bSM(¯ρB)
 nλg(N) + χ(Ψ⊗n).
The constrained coding theorem and regularization [ 4] yield the desired upper bound. This direct
subset argument avoids iteration over inﬁnite-dimensional partner channels. Postprocessing gives
the reset upper bound, and independent product coding gives the lower bound C(Rλ,τ 
 Ψ,N) 
C(Rλ,τ,N) + C(Ψ). Subtract and use Theorem 11.
This is an asymptotic classical statement, not exact additivity at ﬁnite energy. No quantum or
private arbitrary-partner additivity is asserted.
10 A sharp spectral criterion for absolute recovery
The oscillator construction extends to a larger class of Hamiltonians, but not to every Hamiltonian
with ﬁnite entropy at ﬁnite energy. In this section H has a countably inﬁnite eigenbasis, eigenvalues
0 = e0  e1     ! 1 , ﬁnite multiplicities, and Z(β) := Tr 2 −βH < 1 for at least one β >0.
Deﬁne
βc = inf fβ  0 : Z(β) <1g, Z c = lim
β↓βc
Z(β), F H(E) = sup
TrHρ≤E
S(ρ).
Thus βc <1 and 1 <Zc  1. The base of the exponential ﬁxes the units of β; all entropies remain
in bits. The input, error and security conventions are those above, with H replacing the number
operator. In particular, the two-way convention is countably decomposable LOCC, with expected
block-average input cost. Fix 0 < λ <1 and any density operator τ; neither its energy nor its
entropy is required to be ﬁnite.
15

Theorem 20 (Critical-partition dichotomy) . If Zc = 1, then for every ﬁxed τ,
X(Rλ,τ,H,E ) = rXFH(E) + o(1), E ! 1, (42)
simultaneously for
(X,rX) = ( C,λ), (CEA,2λ), (Q,(2λ 1)+), (P,(2λ 1)+), (Q2,λ), (K2,λ).
Each benchmark is an upper bound. If Zc <1, put γc = 2 −βcH/Zc. Then, for every ﬁxed τ,
2λFH(E)  CEA(Rλ,τ,H,E )  !∆λ,τ(H) >0, (43)
∆λ,τ(H) = inf
ρ:TrHρ<∞
f2λD(ρkγc) + eλ,τ(ρ)g, (44)
0 <∆λ,τ(H)  eλ,τ(γc)  h(λ). (45)
Here eλ,τ is the ﬁnite binary-ﬂag loss deﬁned in Lemma 23. In particular, for each ﬁxed reset
state, absolute entanglement-assisted recovery holds if and only if Zc = 1. No ﬁnite- Zc formula for
Q,P,Q 2,K2 is asserted.
The critical Gibbs entropy description used below is established: Shirokov [ 28, Proposition 1a]
gives the variational formula, critical slope, linear regime and possible nonattainment. We use that
description to distinguish two operational capacity regimes. The general energy-capacity formulas
of [ 3, 9] with an all-temperature Gibbs hypothesis cannot simply be applied here, since βc may be
positive. We give the erasure converse directly.
10.1 Entropy escape and the erasure benchmark
Lemma 21. Under the stated spectral assumptions,
FH(E)
E  !βc, F H(E)  βcE % log2 Zc. (46)
If Zc = 1, there exist diagonal ﬁnite-rank states σE and their support projections PE such that
TrHσE <E, S (σE) = FH(E)  o(1), TrPEτ  !0 (47)
for every ﬁxed trace-class density τ.
Proof. For completeness, the relevant entropy argument can be expressed by the Gibbs duality
log2 Z(β) = sup
E≥0
fFH(E)  βEg.
The ﬁnite concave nondecreasing function FH has an asymptotic slope. Gibbs’ bound makes it at
most βc. A strictly smaller slope would make the displayed supremum ﬁnite for some β < βc, a
contradiction. All secant slopes dominate the asymptotic slope, so FH(E)  βcE is nondecreasing.
Its supremum is log2 Zc, proving ( 46). This reasoning does not assume that the entropy supremum
is attained.
Remove the ﬁrst menergy eigenvectors, and write Z>m and F>m for the partition sum and entropy
supremum on the remaining space. For ﬁxed m and suﬃciently large E, its Gibbs distribution has
mean E at an inverse temperature βm(E) > βc. Its mean tends to inﬁnity as β # βc: otherwise
integrating the bounded mean, the negative derivative of log Z>m, would contradict the divergence
of Z>m. Thus βm(E) # βc. Evaluating the full Gibbs bound at that temperature gives
0  FH(E)  F>m(E)  log2
Z(βm(E))
Z>m(βm(E))  !0.
16

The removed partition sum is bounded and the retained sum diverges. Choose m = m(E) ! 1
slowly by a diagonal argument. Upper truncation of each tail Gibbs distribution preserves its entropy
in the limit and lowers its mean energy. If necessary, ﬁrst decrease the chosen mean by a positive
amount tending suﬃciently quickly to zero; continuity of the ﬁnite concave entropy supremum sup-
plies strict energy slack with o(1) entropy loss. The resulting ﬁnite spectral window lies above its
ﬁrst m(E) vectors. Consequently TrPEτ  Tr1{j>m(E)}τ ! 0 for every ﬁxed τ. There is no uniform
rate over all density operators.
Lemma 22 (Erasure with a single ﬁnite partition sum) . For the six operational conventions of
Theorem 20,
X(Eλ,H,E ) = rXFH(E). (48)
Proof. For E > 0, ﬁnite-support entropy approximants with strict cost slack, followed by ﬁnite-
dimensional erasure coding, give achievability. The order is: ﬁx the ﬁnite approximation, take block
length to inﬁnity, then improve the approximation. For two-way transmission the receiver announces
the surviving copies and distills their pure entanglement. No entropy-maximizing inﬁnite-dimensional
code state is required. At E = 0 , use the ﬁnite ground eigenspace directly.
For the converse, any admissible n-use average input has S(ρAn )  P
iS(ρAi )  nFH(E) <1.
The erasure outputs and complementary outputs also have ﬁnite entropy, bounded by this sum plus
nh(λ). Conditioning on the independent erasure pattern bounds the output Holevo quantity by
λP
iS(ρAi ). Fano’s inequality on the ﬁnite message alphabet proves the C converse. For assistance,
I(ρ,Eλ) = 2 λS(ρ); mutual-information subadditivity gives the corresponding n-use bound. The
general constrained entanglement-assisted formula [ 5, Theorem 1] applies to the present positive
observable.
For λ 1/2 erasure is antidegradable, so Q= P = 0 . For λ> 1/2 let Bn and Wn be its output
and full environment. Product degradability and data processing of total correlation give
Ic(ρ,E⊗n
λ ) =
X
i
Ic(ρAi ,Eλ)  TC(Bn) + TC( Wn)
 (2λ 1)
X
i
S(ρAi ).
Here TC(Bn) = P
iS(Bi)  S(Bn), and similarly for Wn. All these entropy expressions are ﬁnite.
If a quantum encoder has an additional purifying system F, then S(F)  S(R) + S(An) < 1 for
its ﬁnite logical reference R. The complementary channel is antidegradable, so FWn has a two-
extension on Wn. Weak monotonicity gives S(FjWn)  0, and purity of the full dilation gives
I(RiBn) = Ic(ρ,E⊗n
λ )  S(FjWn). Coherent-information monotonicity under decoding and continu-
ity on the ﬁnite logical reference prove the quantum converse. For any ﬁnite private ensemble, its
private information is Ic(¯ρ)  P
xpxIc(ρx). Degradability makes each subtracted coherent informa-
tion nonnegative; classical Fano and secrecy continuity on the ﬁnite message register give the same
private converse. None of these arguments uses uniform entropy continuity on the whole energy ball.
For two-way protocols consider one input system A held by Alice, with her remaining memory
L and Bob’s memory B. Transferring A to Bob can increase squashed entanglement by at most
S(A). Indeed the extended conditional-mutual-information chain rule [ 29, equation (14)] gives, for
any extension W,
I(L; ABjW)  I(LA; BjW) + 2 S(A).
Choose an extension within any positive tolerance of the pre-use squashed entanglement. Starting
from zero, this quantity remains ﬁnite by induction, and S(A) is ﬁnite by the input cost, so there
is no subtraction of inﬁnite quantities. Failure is a local discard and cannot increase squashed
17

entanglement. Store the independent success ﬂag in the extension; the expected increment is at
most λS(A). Average over public histories and apply entropy concavity and Jensen’s inequality to
obtain
Esq(ﬁnal state )  λnFH(E).
We use squashed entanglement in inﬁnite dimensions [ 31, Proposition 2B] and the approximate-
private-state bound [ 32, Theorem 2]. Retain the local puriﬁers as shields when representing the key
protocol by an approximate private state; Eve includes the public transcript. The bound is applied
to that state, before measuring its key registers. Its error terms depend on the ﬁnite key size, not on
shield dimension. With vanishing error it bounds the secret-key rate, and therefore the entanglement
rate, by λFH(E). The operations retain the stated countably decomposable convention.
Proof of (42). Decode the ﬁnite spectral window of Lemma 21 by projection and an orthogonal
failure ﬂag. The accepted reset weight is δE = (1  λ) TrPEτ ! 0 and its binary ambiguity cost is
bE = ( λ+ δE)h(λ/(λ+ δE)) ! 0. The ﬁnite-channel results proved above give respectively the lower
bounds
λS(σE)  bE, 2λS(σE)  bE, [(2λ 1)S(σE)  bE]+,
for C,CEA,Q/P, and [λS(σE)  bE  δE log2 5]+ for Q2/K2. The paid seed uses copies of the same
strictly admissible input. Reset is postprocessing of erasure, so Lemma 22 supplies all upper bounds.
Substitution of S(σE) = FH(E)  o(1) proves the result. For λ  1/2, the quantum and private
capacities are identically zero.
10.2 A ﬁnite ﬂag and a positive variational defect
The necessity statement is stronger than a counterexample using a vacuum reset: every ﬁxed reset
state has a positive limiting entanglement-assisted deﬁcit when Zc is ﬁnite.
Lemma 23. For any density operators ρ,τ, choose a puriﬁcation ψρ with B marginal ρ, and let
ΩJRB = λj0ih0jJ 
 ψρ + (1  λ)j1ih1jJ 
 ρR 
 τB.
The quantity eλ,τ(ρ) := I(J; RjB)Ω is well deﬁned, continuous in trace norm in ρ and τ, and lies in
[0,h(λ)]. If S(ρ) <1, then
I(ρ,Rλ,τ) = 2 λS(ρ)  eλ,τ(ρ). (49)
For every faithful mixed state γ, eλ,τ(γ) >0, even if S(γ) = 1.
Proof. Equivalently,eis the diﬀerence of the Holevo quantities of the two binary ensembles fλ,ψρ; 1
λ,ρR 
 τg and fλ,ρ; 1  λ,τg. Deﬁne those quantities through relative entropy. Both are ﬁnite and
at most h(λ), regardless of the state entropies. Data processing gives the asserted bounds. Keeping
J in the channel output gives I(R; BJ) = 2 λS(ρ); the chain rule then proves ( 49) when S(ρ)
is ﬁnite. Canonical puriﬁcations vary continuously in trace norm, by the square-root continuity
of positive trace-class operators. Conditional mutual information is uniformly continuous when
one unconditioned system is the two-dimensional J [29, Corollary 1, equation (25)]. This proves
continuity of e without continuity of S(ρ).
Suppose eλ,τ(γ) = 0 . The binary Holevo data processing inequality under TrR is then an equality.
Each component has ﬁnite relative entropy to its ensemble average, because that average dominates
it by its positive prior weight. Equality in relative-entropy data processing therefore supplies one
normal recovery channel T : B ! RB with
T(γ) = ψγ, T (τ) = γR 
 τ.
18

Here we use the inﬁnite-dimensional suﬃciency theorem [ 30, Section 2.3, Theorem 2], restricted to
the support of the ensemble average; no bounded density inverse is assumed. A channel mapping
a faithful state to a pure state is constant: if Q = I  ψγ, then TrγT∗(Q) = 0 and positivity and
faithfulness imply T∗(Q) = 0 . Every output is consequently supported on that same one-dimensional
subspace. Thus T(τ) = ψγ, contrary to the mixed product state γR 
 τ.
Proof of (43)–(45). If Zc <1, then βc >0 and γc is faithful. For every ﬁnite-energy input, entropy
is ﬁnite and the Gibbs identity gives
D(ρkγc) = βcTrHρ+ log2 Zc  S(ρ) <1.
The constrained entanglement-assisted formula [ 5, Theorem 1] and Lemma 23 imply
2λFH(E)  h(λ)  CEA(Rλ,τ,H,E )  2λFH(E).
Write this ﬁnite concave nondecreasing capacity as CE. By ( 46), CE/E ! 2λβc. Concavity implies
that CE2λβcEis nondecreasing, so its limit equals its supremum. Optimizing the energy allowance
down to the mean cost of each input yields
sup
E
(CE  2λβcE) = sup
TrHρ<∞
[I(ρ,Rλ,τ)  2λβcTrHρ]
= 2 λlog2 Zc  ∆λ,τ(H).
This identity uses suprema, not existence of an optimizing state. Combining it with ( 46) gives the
limit.
If the inﬁmum in ( 44) were zero, both its nonnegative summands would vanish along a sequence.
Pinsker’s inequality would give ρn ! γc in trace norm. Continuity would then give eλ,τ(ρn) !
eλ,τ(γc) > 0, a contradiction. For the upper bound take normalized ﬁnite energy truncations γc,m.
Their relative entropy is log2 Tr(Pmγc) ! 0, and their ﬂag loss converges to that of γc. This
remains valid when the critical state has inﬁnite mean energy or inﬁnite entropy. Neither attainment
of the variational inﬁmum nor a positive lower bound uniform over all reset states is claimed.
10.3 An explicit permanent loss at arbitrarily large energy
For a unique ground state and the reset τ = j0ih0j, the defect is a scalar optimization. Put q= 1 λ
and deﬁne
a= λ+ qx, µ ± = 1
2

a
p
a2  4λqx(1  x)

,
fλ(x) = h(x) + h(λ(1  x))  H(µ+,µ−,q(1  x)), (50)
eλ(x) = 2 λh(x)  fλ(x).
For a diagonal input xj0ih0j + (1  x)σ, I(ρ,Rλ,τ) = 2 λ(1  x)S(σ) + fλ(x). These eigenvalues
and this decomposition are the established vacuum-reset calculation of Catalano et al. [ 7, Section
VI.B and Appendix C, equations (C1)–(C11)]. For E >0, applying it to the excited-space entropy
supremum FH,+ gives
CEA(Rλ,τ,H,E ) = sup
0≤x<1
f2λ(1  x)FH,+(E/(1  x)) + fλ(x)g, (51)
where x must meet the minimum excited-energy constraint; the actual x = 1 input gives
CEA(Rλ,τ,H, 0) = 0 at E = 0 . To justify diagonal restriction without uniform energy-ball entropy
continuity, average successively over phases on the ﬁrst ﬁnitely many energy vectors. Covariance and
19

concavity do not decrease mutual information. The pinched inputs converge to the diagonal input,
and their entropies increase to its ﬁnite diagonal entropy, by lower semicontinuity and the entropy
upper bound on that diagonal. The same pinching argument applies to output and complement; the
latter retains the displayed two-dimensional block and the remaining eigenvalues q(1  x) spec(σ).
Their limiting entropies are ﬁnite. Passing to the limit preserves the inequality.
If Zc < 1, let Z+ = Zc  1 and pc = 1 /Zc. The excited-space version of ( 46), substituted into
(51), gives
∆λ,|0⟩(H) = min
0≤x≤1
f2λDBern(xkpc) + eλ(x)g. (52)
The remainder is uniform because E/(1  x)  E; the x ! 1 endpoint is approached through
admissible x <1, and is not a claim that the vacuum carries energy. Strict positivity can also
be checked directly: dephase and coarsen the reference to its ground/excited label in the ﬂag-loss
expression. This gives
eλ(x)  (q+ λx)h
 q
q+ λx

 xh(λ) >0 (0 <x< 1).
The last expression is a classical conditional mutual information: at the vacuum output an excited
reference forces failure, whereas a ground reference allows either branch. Compactness and the
strictly interior pc prove positivity in ( 52).
Proposition 24 (An exact constant-loss plateau) . Take one ground vector and, for each integer
n 1, a shell of energy n2 + n with multiplicity 2n2
. Then βc = 1 , Zc = 2 , and, for the ground-state
reset and every E  8,
CEA(Rλ,τ,H,E ) = 2 λE+ max
0≤x≤1
fλ(x), (53)
2λFH(E)  CEA(Rλ,τ,H,E ) = 2 λ max
x
fλ(x) >0. (54)
The scalar maximum is unique and interior. At λ= 1 /2 the gap is numerically 0.409719932065909 ...
bits per use. The capacity equality is a supremum over operational codes; an entropy-maximizing
ﬁnite-energy input need not exist.
Proof. Here Z(β) = 1+ P
n≥1 2(1−β)n2−βn, which establishes the critical parameters. The normalized
excited critical Gibbs law has shell probabilities 2−n, mean energy P(n2 + n)2−n = 8 and entropy 8.
The full critical state has ground probability 1/2, mean energy 4 and entropy 5. The Gibbs entropy
suprema [ 28, Proposition 1a] are therefore
FH(E) = E+ 1 ( E  4), F H,+(E) = E (E  8).
One can see the nonattained linear part explicitly: truncate the critical Gibbs law, then mix in a
uniform state on a much higher shell m. Its weight is of order the extra energy divided by m2 + m,
while its entropy per added energy tends to m2/(m2 + m) ! 1. Let the upper shell tend to inﬁnity
and then improve the ﬁnite base truncation. The displayed upper bounds are approached. Above
the critical mean, equality in the Gibbs bound would force the critical Gibbs state itself, which has
the wrong energy; thus these are suprema rather than maxima. Substitution into ( 51) proves ( 53),
and ( 52) proves the positive gap.
Finally fλ(x) is the mutual information of a two-level diagonal input. For any nontrivial mixture
of two diﬀerent such inputs, its concavity gap is χinput + χoutput χenvironment  χoutput >0, by data
processing and λ> 0. Hence it is strictly concave. It vanishes at both endpoints and is positive in the
interior, as is already seen by measuring the reference in the binary basis. The reported numerical
root is a diagnostic evaluation of this unique maximum, not a proof by sampling.
20

For contrast, a shell of energy n and multiplicity 2n for each n 0 has βc = 1 but Zc = 1, and
FH(E) = E+g(E). Removing the ﬁrst mshells leaves the entropy supremum E+g(Em) for E  m;
its deﬁcit tends to zero. Thus a positive critical inverse temperature is not itself the obstruction.
Normalizability at that temperature is decisive. These deliberately constructed spectra establish the
mathematical boundary of the capacity law; no experimental Hamiltonian or thermodynamic phase
transition is claimed.
11 Consequences and quantitative checks
Corollary 25. For every N >0, Q(Rλ,τ,N) >0 and P(Rλ,τ,N) >0 if and only if λ> 1/2.
Proof. Only positivity needs proof. If λ >1/2, the main theorem gives a ﬁnite E0 and a positive
quantum rate. Use those codes on a ﬁxed fraction 0 < θ <minf1,N/E0g of block positions and
send vacuum on the rest. The rate remains positive and mean energy is below N. A quantum code
yields a private code.
This uses block-average energy and does not assert a peak-energy result.
Corollary 26.For every oscillator density operator τ, even without a ﬁnite mean energy assumption,
Rλ,τ is not entanglement breaking if λ> 0.
Proof. Fix d = 2 and let K ! 1 . Trace class implies ϵ ! 0. Apply the decoded channel to
half of a normalized Bell pair. In the transmitted block, the expectation of the partial transpose
on the normalized antisymmetric vector is λ/2 + δ/4, which is negative for large K. Thus the
decoded channel has an entangled Choi state, impossible if the original channel were entanglement
breaking.
The vacuum versions overlap [ 7]; these structural consequences are not presented as the main
contribution.
Numerical checks. The original accompanying script checks 200 random ﬁnite-matrix cases, in-
cluding reset coherences and entangled references. The largest discrepancies in the distance identity
and erasure coherent information were 4.45 10−16 and 2.34 10−15. No tested ﬁnite-energy, continuity
or classical lower bound failed. A separate new-seed script checks 500 ﬁnite-matrix cases for the
hidden-branch, forward/reverse hashing and pinching inequalities, including pure reset states, zero
overlap and survival endpoints. The largest negative residual in those lower-bound inequalities has
magnitude below 1.2 10−15, consistent with ﬂoating-point error. The partial-breeding diagnostics add
120 cases checking parity Kraus operators, the ﬁxed-matrix entropy bound and survivor hashing. A
further 240 cases test the full phase average and general-noise bounds, including 120 separable states
with matching marginals. Their algebraic errors are below 4.1 10−15 and no lower-bound violation
exceeds rounding error. A further 1000 cases check the dominated-component seed algebra with-
out matching marginals, including singular supports; 480 cases check mixed maximally correlated
components and survivor entropies. Another 264 cases check invariant-state block entropies and
ﬁnite phase averages, including explicit control families. These ﬁnite-matrix checks are not proofs
of asymptotic coding, security, capacity, or exhaustive counterexample searches. The minimax sup-
plement adds 65 exact rational checks and 45 numerical parameter cases, including an independent
nonidentity Weyl construction, correlated-block spectra and the interval-width identity; its largest
algebraic residual is below 2 10−14. It does not test coding or privacy by simulation.
Table 1 gives conservative analytic gap bounds from ( 32) for λ = 0 .7 and only the assumption
M  10. They bound absolute losses from the erasure benchmarks, not measured rates or optimized
capacity estimates.
21

N Classical Quantum/private EA classical Two-way Q2,K2
102 0.988103 0.942327 1.094915 1.684682
103 0.448692 0.434617 0.481535 0.666373
104 0.190675 0.186325 0.200824 0.260333
105 0.075710 0.074336 0.078917 0.097685
106 0.028947 0.028514 0.029957 0.035913
108 0.003891 0.003848 0.003992 0.004587
Table 1: Analytic upper bounds on gaps, rounded upward to six decimals. A loose bound can exceed
the benchmark itself, in which case a trivial zero-rate lower bound is stronger.
Limitations. The reset state is ﬁxed; no uniform convergence over all density operators is claimed.
The pure-component irreversibility theorem requires separable noise for its cost upper bound, but no
matching marginal. A mixed maximally correlated component can have intrinsic cost irreversibility.
The CLDUI/LDOI upper bounds apply to those invariant classes; only the distillation lower bound
applies before twirling an arbitrary state. The argument does not cover reset states changing arbi-
trarily with N, general inﬁnite-dimensional input-dependent noise, partial-loss fading components
or Gaussian thermal attenuation. The separate ﬁnite-dimensional arbitrary-noise result in Section 3
concerns ﬁxed memoryless channels and codes that can depend on them. It does not provide adver-
sarial noise protection or evaluate the unknown depolarizing capacity functions. The oscillator result
determines neither general ﬁnite- N capacities nor optimal error rates or second-order coding costs.
The growing code dimension is an asymptotic construction, not an eﬃcient experimental receiver.
Exact ﬁnite-energy classical additivity for arbitrary reset states would require a separate argument.
Spectral checks. The spectral checks independently evaluate the vacuum joint-state spectrum on
200 diagonal inputs, test phase pinching on 200 complex inputs, and check 2,807 scalar positivity
cases. Twenty-ﬁve parameter choices compare the two defect expressions; ﬁve plateau maxima are
evaluated with 80-digit arithmetic. Forty-two ﬁnite high-shell mixtures check the nonattained entropy
construction and ﬁfteen cases check the contrasting divergent-partition example. These are ﬁnite
numerical diagnostics, not proofs of the spectral dichotomy, capacity converses, inﬁnite-dimensional
recovery or priority. The analytic arguments above supply those mathematical claims, subject to
their cited dependencies.
Provenance and reproducibility. This working paper was developed with AI assistance in ex-
ploration, drafting and computational checking. A model review is not human peer review or formal
proof veriﬁcation. The supplement contains the veriﬁcation scripts and numerical records; external
source PDFs and private review records are excluded. Erasure coding, the energy-constrained coding
theorems, hashing and pure-state dilution are cited dependencies, distinct from the hidden-branch
estimate, stopped-classiﬁcation bound and their numerical checks. No model score is evidence of a
theorem.
References
[1] C. H. Bennett, D. P. DiVincenzo and J. A. Smolin, Capacities of quantum erasure channels,
Phys. Rev. Lett. 78, 3217–3220 (1997). arXiv:quant-ph/9701015.
22

[2] A. Winter, Tight uniform continuity bounds for quantum entropies: conditional entropy, rel-
ative entropy distance and energy constraints, Commun. Math. Phys. 347, 291–313 (2016).
arXiv:1507.07775.
[3] M. M. Wilde and H. Qi, Energy-constrained private and quantum capacities of quantum chan-
nels, IEEE Trans. Inf. Theory 64, 7802–7827 (2018). arXiv:1609.01997.
[4] A. S. Holevo, Entanglement-Assisted Capacities of Constrained Quantum Channels, The-
ory Probab. Appl. 48(2), 243–255 (2004), doi:10.1137/S0040585X97980415. arXiv:quant-
ph/0211170.
[5] A. S. Holevo and M. E. Shirokov, On classical capacities of inﬁnite-dimensional quantum chan-
nels, Problems of Information Transmission 49, 15–31 (2013). doi:10.1134/S003294601301002X.
Preprint title: On the entanglement-assisted classical capacity of inﬁnite-dimensional quantum
channels, arXiv:1210.6926.
[6] C. Zhong, C. Oh and L. Jiang, Information transmission with continuous variable quantum
erasure channels, arXiv:2205.09711 (2022).
[7] G. Catalano, M. Fanizza, F. A. Mele, G. De Palma and V. Giovannetti, Convex combinations
of bosonic pure-loss channels, arXiv:2604.26874v2 (30 September 2026).
[8] G. G. Amosov and S. Mancini, The decreasing property of relative entropy and the strong
superadditivity of quantum channels, arXiv:0803.0452 (2008).
[9] N. Davis, M. E. Shirokov and M. M. Wilde, Energy-constrained two-way assisted private and
quantum capacities of quantum channels, Phys. Rev. A 97, 062310 (2018). arXiv:1801.08102v3.
[10] I. Devetak and A. Winter, Distillation of secret key and entanglement from quantum states,
arXiv:quant-ph/0306078 (2003).
[11] C. H. Bennett, H. J. Bernstein, S. Popescu and B. Schumacher, Concentrating partial entangle-
ment by local operations, Phys. Rev. A 53, 2046–2052 (1996). arXiv:quant-ph/9511030.
[12] E. Hostens, J. Dehaene and B. De Moor, Asymptotic adaptive bipartite entanglement-distillation
protocol, Phys. Rev. A 73, 062337 (2006). arXiv:quant-ph/0602205v2.
[13] K. G. H. Vollbrecht and F. Verstraete, Interpolation of recurrence and hashing entanglement
distillation protocols, Phys. Rev. A 71, 062325 (2005). arXiv:quant-ph/0404111v2.
[14] K. G. H. Vollbrecht and M. M. Wolf, Eﬃcient distillation beyond qubits, Phys. Rev. A 67,
012303 (2003). arXiv:quant-ph/0208152.
[15] M. Horodecki and P. Horodecki, Reduction criterion of separability and limits for a class of
distillation protocols, Phys. Rev. A 59, 4206–4216 (1999). arXiv:quant-ph/9708015v3.
[16] K. Goodenough, D. Elkouss and S. Wehner, Assessing the performance of quantum re-
peaters for all phase-insensitive Gaussian bosonic channels, New J. Phys. 18, 063005 (2016).
arXiv:1511.08710v2.
[17] E. N. Maneva and J. A. Smolin, Improved two-party and multi-party puriﬁcation protocols,
arXiv:quant-ph/0003099 (2000).
23

[18] A. W. Leung and P. W. Shor, Adaptive Entanglement Puriﬁcation Protocols with Two-way
Classical Communication, arXiv:quant-ph/0702156v3 (2007).
[19] K. Horodecki, M. Horodecki, P. Horodecki and J. Oppenheim, General paradigm for distilling
classical key from quantum states, arXiv:quant-ph/0506189 (2005).
[20] K. G. H. Vollbrecht and M. M. Wolf, Conditional entropies and their relation to entanglement
criteria, arXiv:quant-ph/0202058 (2002).
[21] N. Johnston and O. MacLean, Pairwise completely positive matrices and conjugate local diago-
nal unitary invariant quantum states, Electronic Journal of Linear Algebra 35, 156–180 (2019).
arXiv:1807.06897.
[22] S. Singh and I. Nechita, Diagonal unitary and orthogonal symmetries in quantum theory, Quan-
tum 5, 519 (2021). doi:10.22331/q-2021-08-09-519.
[23] J. Britz and M. Laurent, Semideﬁnite hierarchies for diagonal unitary invariant bipartite quan-
tum states, arXiv:2512.06551v2 (2026).
[24] C. H. Bennett, D. P. DiVincenzo, J. A. Smolin and W. K. Wootters, Mixed-state entanglement
and quantum error correction, Phys. Rev. A 54, 3824–3851 (1996). arXiv:quant-ph/9604024.
[25] C. King, The capacity of the quantum depolarizing channel, IEEE Trans. Inf. Theory 49, 221–
229 (2003). arXiv:quant-ph/0204172.
[26] C. H. Bennett, P. W. Shor, J. A. Smolin and A. V. Thapliyal, Entanglement-Assisted Classical
Capacity of Noisy Quantum Channels, Phys. Rev. Lett. 83, 3081–3084 (1999). arXiv:quant-
ph/9904023.
[27] S. Pirandola, R. Laurenza, C. Ottaviani and L. Banchi, Fundamental limits of repeaterless
quantum communications, Nature Communications 8, 15043 (2017). arXiv:1510.08863.
[28] M. E. Shirokov, Entropic characteristics of subset of states, arXiv:quant-ph/0510073v2 (2005),
Proposition 1a.
[29] M. E. Shirokov, Tight continuity bounds for the quantum conditional mutual information, for
the Holevo quantity and for capacities of quantum channels, arXiv:1512.09047v7 (2017).
[30] A. Jenčová, Recoverability of quantum channels via hypothesis testing, Lett. Math. Phys. 114,
31 (2024), doi:10.1007/s11005-024-01775-2. arXiv:2303.11707.
[31] M. E. Shirokov, Squashed entanglement in inﬁnite dimensions, arXiv:1507.08964v5 (2015),
Proposition 2B.
[32] M. M. Wilde, Squashed entanglement and approximate private states, arXiv:1606.08028v3
(2018).
24
