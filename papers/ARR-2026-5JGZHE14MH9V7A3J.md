# From learned rotations to exact state tables on S_3 and A_5

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5JGZHE14MH9V7A3J/](https://airr.science/papers/ARR-2026-5JGZHE14MH9V7A3J/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5JGZHE14MH9V7A3J/ARR-2026-5JGZHE14MH9V7A3J-v1.pdf](https://airr.science/papers/ARR-2026-5JGZHE14MH9V7A3J/ARR-2026-5JGZHE14MH9V7A3J-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5JGZHE14MH9V7A3J` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Matthew Scott Gibson
- **Subjects:** Machine learning, AI evaluation and auditing
- **Keywords:** state tracking, finite groups, S3, A5, automata extraction, learned rotations, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.25/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265jgzhe14mh9v7a3j.v1](https://n2t.net/ark:/77985/a1arr20265jgzhe14mh9v7a3j.v1)

## How to Cite

> Matthew Scott Gibson (2026). From learned rotations to exact state tables on S_3 and A_5. AIRR.SCIENCE, ARR-2026-5JGZHE14MH9V7A3J (v1). https://airr.science/papers/ARR-2026-5JGZHE14MH9V7A3J/

```bibtex
@article{arr_2026_5jgzhe14mh9v7a3j,
  author  = {Matthew Scott Gibson},
  title   = {{From learned rotations to exact state tables on S_3 and A_5}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5JGZHE14MH9V7A3J (v1)},
  url     = {https://airr.science/papers/ARR-2026-5JGZHE14MH9V7A3J/},
}
```

## Abstract

Can a sequence model that performs near chance still yield an exact state machine? We revisit fully supervised state tracking on S_3 and A_5. Closing learned rotations and querying short predictions both recover the entire transition table on six rotation checkpoints. Ordinary attention models scored 1.22% to 2.20% over the final 32 positions of 64-symbol A_5 inputs. None of six yielded an exact table under plain queries. Prepending the identity operation to each of 305 queries yielded all 300 correct transitions in all six, including three additional seeds. On S_3 the same change produced exact tables in two of six runs. The identity is known, and all prefixed A_5 queries occurred as training prefixes. Exhaustive checks and Lean proofs establish exact execution for every finite valid word on the decoded tables. Short predictions can therefore expose a complete transition rule even when the network fails to execute it over longer inputs.

## Full Text

MATTHEW SCOTT GIBSON

STATE TRACKING

/

15 DEC 2026

From learned rotations to exact state
tables on S₃ and A₅
Matthew Scott Gibson · Independent Researcher · ORCID 0009-0001-4167-201X

Abstract
Can a sequence model that performs near chance still yield an exact state machine? We revisit fully
supervised state tracking on S₃ and A₅. Closing learned rotations and querying short predictions both
recover the entire transition table on six rotation checkpoints. Ordinary attention models scored 1.22% to
2.20% over the final 32 positions of 64-symbol A₅ inputs. None of six yielded an exact table under plain
queries. Prepending the identity operation to each of 305 queries yielded all 300 correct transitions in all
six, including three additional seeds. On S₃ the same change produced exact tables in two of six runs. The
identity is known, and all prefixed A₅ queries occurred as training prefixes. Exhaustive checks and Lean
proofs establish exact execution for every finite valid word on the decoded tables. Short predictions can
therefore expose a complete transition rule even when the network fails to execute it over longer inputs.

What survives a long sequence?
On a 60-state permutation task, the rotation models trained on sequences of at most 64 symbols scored
100% at that length and 10.32% at length 1,024 in the original study [1]. Tables extracted from the learned
rotations remained exact through 64,000 operations, or 1,000 times the maximum training length. That
difference raises a more specific question. How much information does one need from the network to
recover the table?
Compiled table

Rotation network

S₃

Sequence length (log scale)

Attention baseline

A₅

100%

100%

75%

75%

50%

50%

26.20%

25%

Sequence length (log scale)

25%

0%

v1 means

10.32%

0%

64

256

1,024

6,400

64k

64

256

1,024

6,400

64k

Figure 1. Mean accuracy over the last 32 positions across the three original training seeds [1]. Neural evaluation ends at
1,024. The geometric table and the rotation network overlap at or near 100% at length 64. At length 64,000 only table
execution was evaluated. Lines connect measurements.

This revision compares two ways to extract a machine from the same frozen rotation model, then tests how
query format affects a conventional Transformer. The proofs connect the decoded tables to the intended
permutation action.

Revised manuscript / Based on Zenodo 10.5281/zenodo.24850413

1 / 8


MATTHEW SCOTT GIBSON

STATE TRACKING

/

15 DEC 2026

1 What the networks learn
Each symbol acts on the current permutation. Order matters. A swap followed by a three-cycle in S₃ can
yield a different permutation when reversed. Counting how often each token occurs loses that distinction.

1.1 Task and supervision
Let p be the current permutation, initially the identity. Token a selects a generator g. The update sends
each index i to g(p(i)). Labels are zero-based ranks of permutations in lexicographic order. S₃ uses all
permutations of three objects as both states and symbols. A₅ uses the even permutations of five objects as
states. Its five symbols, in order, are the following permutations in one-line notation.

0 [0,1,2,3,4] · 1 [1,2,3,4,0] · 2 [4,0,1,2,3] · 3 [1,0,3,2,4] · 4 [1,2,0,3,4]
The inputs are independent, uniformly sampled symbol IDs. Cross-entropy supervision names the correct
state at every position. Labels enter the loss only. The output vocabulary has one class per state. Each
correct prediction uniquely identifies a state.

1.2 Matched sequence models
Both models use four causal Transformer blocks, width 192, six attention heads, RMS normalization,
rotary position encoding on queries and keys, and a SiLU feed-forward network. The baseline has
feed-forward width 768. The rotation model reduces it to 624 and adds eight gated rotation frames per
block alongside attention. Both models have approximately 1.77 million parameters for S₃ and 1.78 million
for A₅. Neither receives a beginning-of-sequence token.
Each frame maps the current normalized hidden vector to three coordinates ω. Write A for the skew matrix
with Av = ω × v. The rotation is R = I + 2(A + A²)/(1 + ω · ω) in real arithmetic. A doubling scan multiplies
later rotations on the left of earlier ones. The projected products enter the residual stream through a
learned sigmoid gate. At layer zero the rotation depends only on the input token, which permits direct
inspection of each generator. At deeper layers it can depend on context.

1.3 Training protocol
We reran the v1 training code [1] for seeds 1337, 2026 and 73. Batch size is 48. S₃ uses 1,800 updates at
length 64. A₅ uses 480, 640, 800 and 1,280 updates at lengths 8, 16, 32 and 64. The arms share the token
schedule for a given seed. AdamW uses weight decay 0.01 and gradient norm clipping at 1. The learning
rate rises to 0.0015 over 100 steps, then follows cosine decay toward 0.0001. Training uses CUDA bfloat16
autocast. Finite precision and imperfect learned rotations can both affect the scan. This experiment does
not isolate their contributions.

1.4 A control with access to the training labels
A direct learner can record each adjacent pair of target labels with the intervening symbol. Using only
within-sequence pairs, all 36 S₃ transitions appear in the first batch for each original seed. All 300 A₅
transitions appear by batches 12, 19 and 13, respectively. This control has access to supervision that both
post-training extractors lack. It shows how early the training data identify the table.

Revised manuscript / Based on Zenodo 10.5281/zenodo.24850413

2 / 8


MATTHEW SCOTT GIBSON

STATE TRACKING

/

15 DEC 2026

2 Two ways to extract a machine
Both methods use the same frozen rotation model. The first reads its learned matrices and predictions. The
second sees only the final label for each query. Neither receives training examples or the target table. The
evaluator uses the reference action after extraction.

2.1 Closing the learned rotations
For each layer-zero frame, obtain the rotation for every input symbol. Keep frames whose maximum
pairwise Frobenius distance exceeds 0.25, defaulting to frame zero if necessary. Try each retained frame
separately and the first two together when available. Project the generators to proper rotations by singular
value decomposition with determinant correction.
Start with the identity tuple. In breadth-first order, left-multiply each tuple by each generator and project
again. Reuse the nearest stored tuple when its distance is strictly below τ times the square root of the
number of frames. Otherwise append a new tuple. Try τ in {0.65, 0.50, 0.35, 0.25, 0.15}. Discard searches
that exceed 6,328 states or yield fewer than two. Closure here means that the approximate matching rule
has produced a finite table.
Label each state using the network’s prediction for a shortest representative. For the root, use a nonempty
return word. Compare the table and network on all positions of 48 length-32 calibration sequences drawn
with seed 4242. Among candidates with agreement of at least 0.999 after rounding to five decimal places,
select the smallest, breaking ties by agreement. If none reaches the threshold, v1 prefers highest agreement
and then smallest size. This is a size heuristic. Self-agreement alone cannot certify correctness.

2.2 Querying predicted labels
Let f(w) be the network’s final class on word w. Query every single symbol and record the first word
reaching each distinct class. For a newly reached class y, extend its representative w by each symbol a.
Record f(wa) as the destination of edge (y, a). Enqueue any previously unseen output with wa as its
representative. Continue until every discovered class has a row. This uses k(n + 1) words for k symbols and
n discovered classes, including the first k start predictions.

An A₅ example. On seed 1337, the word [1,1,3,1] predicts class 57. Appending 0, 1, 2, 3 or 4 produces
57, 9, 44, 55 or 58. Those five answers supply row 57 without reading a rotation.
Any two histories assigned the same label are merged. This is justified when labels identify exact states and
the queried predictions are correct. An inaccurate answer or two hidden states sharing one label can
invalidate the table. The procedure uses no counterexample search. It aims to reproduce the target action,
even when the network disagrees with that action on longer inputs.

2.3 How short can the queries be?
Let D be the largest shortest nonempty path length from the start to any target state. If every prediction
through length D + 1 is correct, breadth-first discovery reaches every state by length D. Each stored word
then has length at most D, so all one-symbol extensions have correct answers. This sufficient condition is
stronger than accuracy on the selected queries. Here D is 1 for S₃ and 4 for A₅, including a length-one
identity word for both.

Revised manuscript / Based on Zenodo 10.5281/zenodo.24850413

3 / 8


MATTHEW SCOTT GIBSON

STATE TRACKING

/

15 DEC 2026

3 What makes an extracted table exact?
3.1 Finite checks and an arbitrary-length consequence
Let h decode each table state to its permutation. The geometric table starts in row zero. Check that h(0) is
the identity, that every active row is reachable, that h is a bijection, and that every destination is in range.
For each row s and valid token a, compare the decoded next state with the explicit left action of the
corresponding generator.

Edge condition · h(step(s, a)) = act(h(s), a), where act(p, a)(i) = g(a)(p(i)).
For the prediction method the first symbol has a separate output. The evaluator verifies all of these starts
and checks that they match the identity row. Then both methods admit the same representation. The
verifier constructs its oracle from tuples of integers and permutation parity. It never imports the training
code.
Proposition. If the start and edge conditions hold, running the table from its start agrees with the
reference permutation after every prefix of every finite valid word.
Proof. The start check gives the empty word. Assume equality after a prefix w. Given the next symbol a,
the edge condition converts the table’s next output to the action of a on the current output. Substituting the
induction hypothesis gives exactly the reference state after wa. This proves the result by induction.
Reachability and bijection impose additional checks on the representation beyond what this argument
needs.

3.2 The machine-checked statement
The archive includes two tables and their label arrays [1, 2]. A decoder reorders rows and destinations by
output label, emits literal transition functions for 6 and 60 states, and compares the fresh results with
those functions. The Lean 4.36 file defines each permutation and generator explicitly. A finite case split
checks all 36 and 300 equations by reduction. A list induction then proves S3.allWords and A5.allWords
for the canonical tables. Lean reports only propext in the axiom dependencies.
The formal boundary begins at those literal definitions. Python handles the binary decoding and
comparisons with the fresh runs. The proof assumes the stated interpretation of tokens and labels. It gives
no guarantee about training convergence, the extraction algorithm on other weights, a compiled CPU loop,
file integrity at deployment or the interpretation of language.

3.3 A falsifiable criterion
One wrong legal edge fails exact recovery, even when nearly all test positions match. The evaluator records
the first such edge with its expected and observed destination. It also changes one cell in a copy of every
passing primary machine and requires the check to reject that copy. The unchanged tables can be checked
with NumPy and Lean without a GPU.
For S₃, corrupting the identity loop changes a one-symbol answer. Reaching a distant bad row could
require a particular input prefix. A full graph check detects either error even when rounded accuracy is
1.0000.

Revised manuscript / Based on Zenodo 10.5281/zenodo.24850413

4 / 8


MATTHEW SCOTT GIBSON

STATE TRACKING

/

15 DEC 2026

4 Results on the rotation models
The original archive lacks checkpoints. We reran its training functions, froze the rotation weights before
extraction and kept every planned seed. All 96 rounded accuracy values for the two neural arms and
compiled tables matched the v1 records.

4.1 Neural accuracy and transition recovery
Task

Seed

L = 64

L = 256

L = 1,024

Geometric

Queries only

Search words

S₃

1337

100.00

79.88

21.19

36

36

36,067

S₃

2026

99.90

76.71

22.85

36

36

32,456

S₃

73

100.00

75.54

34.57

36

36

26,596

A₅

1337

100.00

85.45

6.35

300

300

25,265

A₅

2026

100.00

90.77

9.96

300

300

22,439

A₅

73

100.00

79.20

14.65

300

300

28,048

Table 1. The three length columns give rotation network accuracy in percent over the final 32 positions. The next two
columns count correct legal edges out of 36 for S₃ and 300 for A₅. Search words count sequences processed in network
forward passes by the full geometric search.

Both methods recovered all starts and edges on all six checkpoints. Each geometric run selected one frame
at τ = 0.65. All six raw tables and label arrays matched their group’s v1 files byte for byte. The prediction
method used 42 words of at most two symbols on S₃ and 305 of at most five on A₅. Geometric counts
include labeling across candidates and 48 calibration words. Evaluating a single selected candidate would
require fewer labels. These counts measure different kinds of work.

4.2 Length and reuse of evidence
Neural evaluation uses 64, 64 and 32 sequences at the three lengths above. Table replay uses 64, 64, 64, 16
and 4 sequences at lengths 64, 256, 1,024, 6,400 and 64,000. Each evaluation resets the generator to seed
20261204. Both methods matched all 256,000 prefix positions in the longest streams per group and seed.
The same four long streams per group recur across seeds.
In a further check, every rotation checkpoint correctly classified every nonempty word through the depth
bound in Section 2.3. This covers 42 words per S₃ run and 3,905 per A₅ run. Every one appeared as a
training prefix. Length extrapolation here tests repeated composition of familiar transitions.

4.3 Execution cost
The padded 6,328 × 6 array uses 75,936 bytes of 16-bit entries. Only 72 bytes for S₃ or 600 bytes for A₅
encode legal transitions, excluding output labels and row padding. The fresh runs took 2.233–2.560 ns per
dependent CPU lookup across per-run medians of seven trials of ten million operations. The timed loop
includes a checksum. Cache residency was not measured.

Revised manuscript / Based on Zenodo 10.5281/zenodo.24850413

5 / 8


MATTHEW SCOTT GIBSON

STATE TRACKING

/

15 DEC 2026

5 A neutral prefix changes the result
The geometric channel improves direct sequence accuracy under this training protocol. Could an ordinary
attention model still supply the answers required to reconstruct a table? We repeated the v1 baseline
training to save checkpoints and applied the same prediction procedure. The error pattern on the first A₅
checkpoint motivated the following exploratory intervention.

5.1 Why a repeated symbol can fail
For seed 1337 on A₅ the standard model predicted class 16 for both [1] and [1,1]. The second answer should
be 32. Four of the five wrong edges arose from repeating a nonidentity symbol. The architecture offers a
reason. With identical tokens and no start token, each value vector within a head is the same. Rotating only
queries and keys can change attention weights, but a normalized weighted sum still returns that common
value [8]. Residual connections and positionwise layers preserve equality. In exact arithmetic this holds by
induction through every block.
For a nonidentity group element g, cancellation gives g² ≠ g. Thus a model with that symmetry cannot
answer both words correctly. We prepended token 0, the known identity, to every query, including start
queries. This preserves the target permutation while breaking token equality for a nonidentity input. It
supplies one piece of task knowledge. The weights, search order and scoring rule stay fixed. A different first
representative can also change later queries.

5.2 Original and additional seeds
Cohort

Seed

A₅ at 64

A₅ plain

A₅ prefixed

S₃ at 64

S₃ plain

S₃ prefixed

Original

1337

1.42

295

300

16.70

31

35

Original

2026

1.95

296

300

16.94

31

33

Original

73

2.20

296

300

17.29

31

35

Follow-up

101

1.71

296

300

16.26

31

34

Follow-up

202

1.51

296

300

17.87

31

36

Follow-up

303

1.22

296

300

17.14

31

36

Table 2. Standard attention only. “At 64” is accuracy over the final 32 positions in percent on the original unprefixed
sequences. Other entries count exact transitions out of 300 for A₅ and 36 for S₃. Exact recovery also requires correct start
predictions.

After observing the three original seeds, we recorded a local follow-up plan for seeds 101, 202 and 303
before training them. A₅ replicated in all three. S₃ succeeded in two of the three. Across both cohorts,
repeated nonidentity symbols account for 54 of the 55 incorrect plain-query edges. The plan was not
externally preregistered. These are small, paired comparisons on two fixed tasks. They estimate neither
population rates nor transfer to other groups.
All 305 prefixed A₅ queries per seed were six tokens or shorter. Every one occurred as a training prefix.
The result demonstrates access to local information. It leaves the underlying model’s long-sequence
accuracy unchanged.

Revised manuscript / Based on Zenodo 10.5281/zenodo.24850413

6 / 8


MATTHEW SCOTT GIBSON

STATE TRACKING

/

15 DEC 2026

6 Interpretation and limits
6.1 Relation to previous work
Weiss, Goldberg and Yahav [3] extract automata from recurrent networks using queries and
counterexamples. Adriaensen and Maene [4] study Moore machine extraction from Transformers. Such
methods must often distinguish hidden states that share an observable output. Here, every correct class
already names one state. That strong assumption replaces a difficult state identification problem with a
traversal. There is no claim of a general advance in automata learning.
The closest comparison is Brandoit et al. [5]. Their neural finite-state machine learns algebraic transition
tables and supports a length-independent correctness argument. Here the source network can fail at
modest horizons, and an external extraction step changes its long-input behavior. The distinctive question
is whether reading layer-zero rotations improves recovery over querying the same trained network. Exact
execution of an already correct table is a shared consequence of finite-state structure.
Siems et al. [6] investigate products of Householder transformations for neural state tracking. Zhang and
Li [7] study partial solutions through cosets. Both motivate looking beyond aggregate accuracy. Our
measurements concern accessible short-word outputs and discrete transitions. They leave open how the
full network represents its internal state and which training biases support learning that representation.

6.2 What the benchmark cannot establish
These two small groups expose every state, include the identity as an input, and admit short
representatives. A system with hidden state, partial observations or a large action space could require
expensive distinguishing queries. A decisive extension would hide some output labels, supply both
methods with the same observation budget, and score recovered behavior on held-out distinguishing
suffixes. Comparing the methods would then test a benefit that full-state supervision may conceal.
The original frozen-metric controls [1] also warrant a narrower reading. In the 18-model study the mean
prose cross-entropy increase from length 256 to 512 was 0.093 for the baseline, 0.259 with a frozen metric
and 0.296 with the additional reset. The separate pretrained 3B intervention gave no clear gain. Those
archival measurements concern specific implementations. They establish no general impossibility for
continuous models.

6.3 The language boundary
The v1 language experiment reused 400 rendered sentences for a 10,000-step stream. It recorded 25
operation errors and 416 correct state positions in total. The receipt gives no first-error index. The final 32
state positions were correct at lengths 64 and 256 and all wrong at length 1,024. A table can be exact on the
symbols it receives while tracking the wrong intended process. Neither the language experiment nor the
frozen-metric runs were repeated for this revision.

6.4 Conclusion
An ordinary Transformer can expose an exact A₅ machine even when its direct accuracy is near chance.
The identity prefix changed exact recovery from zero to six runs out of six on A₅, yet left four S₃ machines
with errors. The practical question is when short queries expose all the transitions.

Revised manuscript / Based on Zenodo 10.5281/zenodo.24850413

7 / 8


MATTHEW SCOTT GIBSON

STATE TRACKING

/

15 DEC 2026

7 Reproducibility and provenance
Evidence available for inspection
The original archive [1] contains code, results and one exported table and label array per group. All four
files match the checksums in the pinned dataset [2]. The local revision supplement adds checkpoints,
prediction transcripts, calibration counts, transition tables, verification scripts and the generated Lean
source. Its contents have no separate public identifier. The original DOI refers only to v1.
The original paper described its extraction stage as “zero-prior.” This revision specifies the supervision,
model access and identity assumption separately. Its Lean results concern the permutation tasks. The
separate workflow-policy artifact in the dataset is outside the claim.
The revision used an NVIDIA GeForce RTX 5060, Python 3.12.10, PyTorch 2.11.0 with CUDA 12.8, NumPy
2.5.5 and Numba 0.68.1. A CPU-only audit can replay transcripts, verify legal edges and compare all
decoded tables with the Lean literals. Recomputing predictions from checkpoints requires a compatible
GPU in the supplied scripts. Timing results are machine-specific.

Author and tool contributions
Matthew Scott Gibson is the author of the original study [1]. OpenAI Codex (GPT-6) assisted this revision
by inspecting the release, searching the literature, writing and running experimental controls, generating
and checking Lean proofs, and drafting the manuscript and figure. The reruns are a computational check
in the author’s environment. Independent human replication and peer review remain outstanding.

References
[1] Gibson, M. S. (2026). Continuous Geometric Discovery, Discrete L2 Execution: Zero-Prior Block-SO(3)
Compilation to Cache-Resident State Tables for 1,000× Non-Abelian Extrapolation. Zenodo, v1.
10.5281/zenodo.24850413
[2] UltranetCommand. Crimson OS Zero Drift L2 Gate. Hugging Face dataset. Artifact checksums at revision
e1118f72
[3] Weiss, G., Goldberg, Y. & Yahav, E. (2018). Extracting Automata from Recurrent Neural Networks Using
Queries and Counterexamples. ICML, PMLR 80. Proceedings
[4] Adriaensen, R. & Maene, J. (2025). Extracting Moore Machines from Transformers using Queries and
Counterexamples. arXiv:2410.06045v2
[5] Brandoit, J., Fyon, A., Braipson, T., Clara, T., De Geeter, F., Sacré, P., Ernst, D. & Drion, G. (2026).
Length-Independent State Tracking Under a Parallel Scan. arXiv:2609.32447
[6] Siems, J., Carstensen, T., Zela, A., Hutter, F., Pontil, M. & Grazzi, R. (2025). DeltaProduct: Improving
State-Tracking in Linear RNNs via Householder Products. arXiv:2502.10297
[7] Zhang, Z. & Li, Y. (2026). Tracking States or Tracking Cosets? An Algebraic Account of Learned State Tracking.
arXiv:2609.29951
[8] Yin, Q., He, X., Zhuang, X., Zhao, Y., Yao, J., Shen, X. & Zhang, Q. (2024). StableMask: Refining Causal Masking
in Decoder-only Transformer. Section 3, arXiv:2402.04779

Revised manuscript / Based on Zenodo 10.5281/zenodo.24850413

8 / 8
