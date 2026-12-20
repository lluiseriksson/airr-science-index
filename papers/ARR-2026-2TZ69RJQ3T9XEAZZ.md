# Shared relational geometry between human and machine quality spaces: label-free alignment, language-free controls, and cross-domain generalisation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2TZ69RJQ3T9XEAZZ/](https://airr.science/papers/ARR-2026-2TZ69RJQ3T9XEAZZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2TZ69RJQ3T9XEAZZ/ARR-2026-2TZ69RJQ3T9XEAZZ-v1.pdf](https://airr.science/papers/ARR-2026-2TZ69RJQ3T9XEAZZ/ARR-2026-2TZ69RJQ3T9XEAZZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2TZ69RJQ3T9XEAZZ` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Javier Celdrán
- **Subjects:** Mind Science
- **Keywords:** Gromov-Wasserstein optimal transport, representational similarity analysis, quality spaces, colour similarity, DINOv2, cross-domain generalisation
- **AIRR-RATING-1.4 Screening:** 5.15/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262tz69rjq3t9xeazz.v1](https://n2t.net/ark:/77985/a1arr20262tz69rjq3t9xeazz.v1)

## How to Cite

> Javier Celdrán (2026). Shared relational geometry between human and machine quality spaces: label-free alignment, language-free controls, and cross-domain generalisation. AIRR.SCIENCE, ARR-2026-2TZ69RJQ3T9XEAZZ (v1). https://airr.science/papers/ARR-2026-2TZ69RJQ3T9XEAZZ/

```bibtex
@article{arr_2026_2tz69rjq3t9xeazz,
  author  = {Javier Celdrán},
  title   = {{Shared relational geometry between human and machine quality spaces: label-free alignment, language-free controls, and cross-domain generalisation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2TZ69RJQ3T9XEAZZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-2TZ69RJQ3T9XEAZZ/},
}
```

## Abstract

Do systems built on different substrates organise qualities in the same way? We test this without labels, by aligning dissimilarity matrices with Gromov-Wasserstein (GW) optimal transport and by representational similarity analysis (RSA). Using human colour-similarity judgements for 93 colours (426 participants; Kawakita et al. 2024) and pairwise dissimilarities elicited from open language models (Qwen2.5, 0.5B-7B), we find that label-free one-to-one alignment exceeds permutation chance only from 3B parameters upward (top-1 15.1% at 3B instruct and 5.4% at 7B instruct, chance 1.1%, p = 0.001 and p = 0.002 with up to 1000 permutations), while RSA with humans grows monotonically with scale. Partial RSA controlling for CIELAB remains 0.33-0.34 for the language models, and a language-free vision model (DINOv2) shows partial RSA of 0.36-0.40 without above-chance one-to-one alignment. Across four further domains (objects, odours, Morse code, consonants), graded shared geometry appears in three, but one-to-one alignment generalises to only one (objects), so the preregistered generalisation criterion is not met. The results support a weak claim of partial common relational geometry beyond physical and lexical references and reject general item-level alignment at this scale.

## Full Text

Shared relational geometry between human
and machine quality spaces: label-free
alignment, language-free controls, and crossdomain generalisation
Javier Celdrán
Independent researcher
Preprint, 14 December 2026. Interpretation signed off by the human author on 14
December 2026 (project rule 13).
AI use disclosure: This work comes from an open, independent research project in
which

AI

systems

preregistered

carried

protocols.

The

out

computations,

human

author

analyses

and

drafting

reviewed

and

signed

under

off

the

interpretation, and is solely responsible for the claims made here. No AI system is
listed as an author.

Abstract
Do systems built on different substrates organise qualities in the same way? We test
this without labels, by aligning dissimilarity matrices with Gromov-Wasserstein (GW)
optimal transport and by representational similarity analysis (RSA). Using human
colour-similarity judgements for 93 colours (426 participants; Kawakita et al. 2024)
and pairwise dissimilarities elicited from open language models (Qwen2.5, 0.5B-7B),
we find that label-free one-to-one alignment exceeds permutation chance only from
3B parameters upward (top-1 15.1 % at 3B instruct and 5.4 % at 7B instruct, chance
1.1 %, p = 0.001 and p = 0.002 with up to 1000 permutations), while RSA with
humans grows monotonically with scale (approximately 0 at or below 1.5B, 0.60 at
3B instruct, 0.70 at 7B instruct). The shared structure is not explained by
colorimetry, pixel geometry, or colour-name co-occurrence: partial RSA controlling
for CIELAB remains 0.33-0.34 for the language models, and a language-free vision
model (DINOv2) shows partial RSA of 0.36-0.40, although its one-to-one alignment
does not exceed chance. Across four further domains (objects, odours, Morse code,
consonants), graded shared geometry (partial RSA) appears in three, but one-to-one
alignment generalises to only one (objects), so the preregistered generalisation
criterion is not met. The results support a weak claim, partial common relational
geometry beyond physical and lexical references, and reject the strong claim of
general item-level alignment at this scale. Shared structure is not shared experience,
and nothing here requires or supports a common field between minds.
Keywords:

representational

similarity

analysis;

Gromov-Wasserstein;

similarity; language models; DINOv2; quality space; preregistration

1

colour


1. Introduction
A long-standing question in the study of mind is whether the structure of experienced
qualities, which colours look alike, which sounds are confusable, which odours
resemble each other, is specific to human perception or reflects a geometry that
other systems, built differently, also recover. The question is usually asked with
labels: a model is shown to name, classify, or describe qualities as humans do. Labelbased tests confound structure with vocabulary. A system can inherit human words
for qualities without sharing the geometry those words describe, and can share the
geometry without the words.
Label-free alignment removes the confound. If two systems each produce a matrix of
pairwise dissimilarities over the same set of items, Gromov-Wasserstein optimal
transport can align the two matrices using only their internal structure, with no item
labels and no shared coordinate system. Alignment accuracy above permutation
chance then indicates shared relational structure, and representational similarity
analysis (RSA) quantifies graded agreement over all pairs.
That label-free alignment works in colour is already established. Kawakita et al.
(2024) showed that the colour-similarity structure of neurotypical humans aligns
remarkably well with GPT-4 (91.4 % top-1 matching) and, to a lesser extent, GPT-3.5,
using GW optimal transport on 93 colours. The present study does not claim that
result. Its contribution is what a single closed model at one scale cannot show: the
scale curve in open models (alignment at chance up to 1.5B, emerging from 3B),
controls discounting colorimetry, pixel geometry and colour-name co-occurrence, a
language-free vision comparison, and a preregistered generalisation test across four
further domains.
A neighbouring recent study asks a related but different question. Ahmed et al.
(2026, arXiv:2612.01703) extract layer-wise hidden states from instruction-tuned
Llama-3.1 and Qwen-2.5 models for compact colour lexicons (27-32 terms in British
English, Spanish and French) and show, by RSA against human-derived similarity
matrices, that lexical-neighbourhood geometry partially recovers human colournaming geometry. The two studies differ in readout (internal hidden states for colour
words versus elicited pairwise dissimilarities over 93 colours), in alignment method
(supervised RSA and Procrustes versus label-free GW matching), in controls, and in
scope (colour naming in three languages versus five quality domains). They converge
on graded shared structure; only the present design tests item-level identification
without labels and its generalisation beyond colour.
This study applies that logic to human and machine quality spaces, with three
preregistered stages. First, colour: human dissimilarities for 93 colours against
dissimilarities elicited from open language models across a scale range (0.5B-7B),
testing whether alignment exceeds chance and grows with scale. Second, controls:

2


whether any shared structure survives discounting colorimetry (CIELAB), pixel
geometry (RGB, random-weight networks), and colour-name co-occurrence (GloVe,
word2vec), and whether it appears in a vision model trained without language
(DINOv2), which separates common structure from inheritance through human text.
Third, generalisation: whether the pattern extends to objects, odours, Morse code,
and consonants, under a preregistered criterion requiring both graded geometry and
one-to-one alignment in at least two domains.
The framing hypothesis (H7 in the project registry) is that minds on different
substrates share the relational geometry of qualities, with unsupervised alignment
above chance growing with scale. The study was designed to be able to fail: every
stage has decision rules fixed before the relevant computation, null results are
reported, and the generalisation criterion was in fact not met.

2. Methods
2.1 Human data
Colour: mean 0-7 dissimilarity matrix over 93 colours from 426 neurotypical
participants (Kawakita et al. 2024, OSF 9xwr2), with a minimum of 8 judgements per
pair and no gaps in the mean matrix. A split-half control (even-numbered participants
as reference, odd-numbered as target; 4 pairs without judgements in one half filled
with the global mean) provides a human ceiling. Other domains (amendment 2):
THINGS objects (48 items), Dravnieks odours (40), Rothkopf Morse (36), and MillerNicely consonants (16), each with a domain reference matrix (GloVe/word2vec for
objects, Morgan fingerprints for odours, Levenshtein distance for Morse, articulatory
features for consonants). Objects: THINGS triplet dissimilarity matrix for 48 objects
(Hebart et al. 2020; THINGS database, Hebart et al. 2019; OSF z2784). Odours:
Dravnieks (1985) Atlas of Odor Character Profiles, via pyrfume dravnieks_1985,
dissimilarity as 1 - Pearson r over 146 descriptor applicability profiles, high
concentration, 40 odorants sampled with seed 0 from 98 with trivial names. Morse:
Rothkopf (1957) same-different confusions for 36 signals, 598 subjects, via CRAN
smacof::morse. Consonants: Miller and Nicely (1955) perceptual confusions for 16

consonants, six flat-noise conditions aggregated, via CRAN clue::Phonemes.

2.2 Models and elicitation
Language models: Qwen2.5 0.5B, 1.5B, 3B, and 7B, base and instruct, except 7B
base, which was not run (memory limit, declared). Pairwise dissimilarity on a 0-7
scale was read out as the expected value of the logits over the numeric tokens, in
bfloat16 on CPU. For 1.5B, 3B, and 7B only one presentation order (a, b) with a < b
was used; 0.5B averaged both orders. Amendment 2 added Llama-3.2-3B-Instruct
and Gemma-3-4B-it, loaded from the unsloth mirrors unsloth/Llama-3.2-3B-Instruct
and unsloth/gemma-3-4b-it (preregistration and code/E7/dominios/run_dominios.sh).

3


Control matrices (amendment 1, preregistered before any control was computed):
Euclidean CIELAB and RGB colour distances (Euclidean distance in CIELAB
coordinates, not the CIEDE2000 formula; see Section 3.1); colour-name embeddings,
each colour assigned its nearest XKCD name in CIELAB (87 distinct names for 93
colours), embedded with GloVe 300d and word2vec 300d; DINOv2-small and
DINOv2-base (self-supervised, images only) on uniform 224x224 colour patches, final
CLS vector, distance 1 - cosine; DINOv2-small with random weights as an
architecture control; ResNet-50 (ImageNet labels); CLIP ViT-B/32 (vision trained with
text).

2.3 Alignment and statistics
Label-free alignment used entropic Gromov-Wasserstein optimal transport (POT
library), regularisation epsilon on a log grid from 10^-4 to 10^-2 (8 values), 6 starts.
The primary metric is top-1 matching accuracy against a permutation null
(permuting the upper triangle of one matrix); top-5 accuracy is secondary. The initial
run used 50 permutations (minimum attainable p = 0.02); amendment 1 extended the
null to up to 1000 permutations with Besag-Clifford sequential stopping at 20
exceedances for the main matrices, and capped control matrices at 100 permutations
(declared deviation; minimum p = 0.0099, below the alpha = 0.05 decision
threshold). Amendment 2 used the sequential null up to 1000 permutations with
Holm correction across the five models within each domain.
RSA is Spearman correlation over the upper triangles. Partial RSA residualises ranks
on covariate matrices (CIELAB; additionally RGB, random-weight DINOv2, name
embeddings, or trained DINOv2 in exploratory analyses), with Mantel p-values from
10,000 joint row/column permutations and 95 % bootstrap confidence intervals over
colours. Decision rules R1-R4 (amendment 1) and D1-D4 (amendment 2) were
preregistered; the generalisation rule D3 required at least two domains with both
significant GW alignment (D1) and significant partial RSA (D2) in the same model.

2.4 Deviations from preregistration
Declared in the results files: a single deterministic logit readout instead of three
repetitions at temperature 0; single presentation order for models of 1.5B and above;
7B base not run; permutation count and epsilon grid fixed during the run, after
seeing RSA for 0.5B-1.5B and before seeing GW for any model; control GW capped at
100 permutations; emotions dropped from amendment 2 because no public similarity
matrix was accessible; a pipeline test on consonants with Qwen2.5-0.5B before the
amendment 2 preregistration was fixed (that model excluded from the domain
analysis).

4


3. Results
3.1 Colour: alignment emerges with scale
Chance top-1 accuracy is 1/93 = 1.1 %. The human split-half ceiling is 76.3 % top-1
(98.9 % top-5, RSA 0.77). CIELAB reaches 8.6 % top-1 (RSA 0.76) and RGB 3.2 %
(RSA 0.64, initial p = 0.10). Published reference values from Kawakita et al. 2024, as
recorded in the results file, are GPT-4 91.4 %, GPT-3.5 11.8 %, and CIELAB 4.3 %
top-1. The two CIELAB figures are not the same quantity. Kawakita et al.'s LAB
matrix used the CIEDE2000 colour-difference formula (Sharma et al. 2005),
implemented as delta_e_cie2000 in the Python package colormath, and had RSA 0.71
with humans; the matrix computed here is the Euclidean distance in CIELAB
coordinates (code/E7/colorspace.py, dist_matrix), with RSA 0.76. The GW search also
differed: Kawakita et al. used 500 epsilon values log-spaced from 10^-4 to 10^-1
with one random initialisation each, whereas this study used 8 values from 10^-4 to
10^-2 with 6 starts; both normalise each matrix by its maximum and select the plan
minimising the unregularised GW distance. The colour-difference metric is therefore
a documented difference between the two baselines and the most supported
candidate explanation for 4.3 % versus 8.6 %, but its contribution has not been
isolated by recomputing a CIEDE2000 matrix under the present pipeline, so the two
figures should not be read as a replication discrepancy. All CIELAB controls below
refer to the Euclidean variant computed here.
Models at or below 1.5B are at chance: Qwen2.5-0.5B base/instruct top-1 0 % / 2.2
%, RSA -0.03 / -0.02; 1.5B base/instruct 1.1 % / 0 %, RSA -0.01 / 0.15. Alignment
appears at 3B instruct (top-1 15.1 %, top-5 54.8 %, RSA 0.60) and 7B instruct (top-1
5.4 %, top-5 26.9 %, RSA 0.70), both p = 0.02 in the initial 50-permutation null and p
= 0.001 and p = 0.002 respectively in the extended null. The 3B base model does not
align (top-1 1.1 %, RSA 0.27, p = 0.63), so at equal size instruct tuning, not scale
alone, carries the effect in this range.
RSA with humans grows monotonically with scale (Spearman rho = 1.0 across sizes,
in both base and instruct lines; slope 0.68 per decade of parameters in the instruct
line). Top-1 accuracy does not: 3B instruct (15.1 %) exceeds 7B instruct (5.4 %)
despite lower RSA, indicating that global graded geometry and fine item-level
structure do not improve together at this scale.

3.2 Controls: not colorimetry, not pixels, not names
Partial RSA with humans controlling for CIELAB remains substantial for the language
models (3B instruct 0.33, 95 % CI [0.20, 0.45]; 7B instruct 0.34 [0.24, 0.43]) and for
language-free vision (DINOv2-small 0.40 [0.31, 0.47]; DINOv2-base 0.36 [0.27,
0.45]), with all Mantel p-values at or below 0.0001 unless stated in the source table.
Adding colour-name embeddings (GloVe or word2vec) to the covariates changes the

5


language models' partial RSA by less than 2 % (0.33 to 0.33), and name embeddings
alone barely resemble humans (RSA 0.07 for both GloVe and word2vec). In
exploratory analyses additionally controlling for RGB and random-weight DINOv2,
partial RSA remains 0.31-0.33 for Qwen instruct models and 0.28-0.35 for trained
DINOv2, and 0.27-0.29 for Qwen even when trained DINOv2 is also controlled,
indicating that the text and vision models capture partly different components of the
human structure.
The preregistered decisions were: R1, language-free route, supported by RSA
(DINOv2 partial RSA 0.36-0.40 beyond CIELAB; 0.28-0.35 beyond pixels and random
weights, exploratory), but not by one-to-one alignment, since DINOv2 top-1 is 3.2 %
for both sizes (p = 0.059 and p = 0.089 at 100 permutations), the same top-1 as its
random-weight version (p = 0.069) and RGB (p = 0.079). R2, inheritance from colour
names, rejected: names explain essentially none of the language models' extracolorimetric structure. R3, language helps vision, rejected by RSA and reversed by
GW: CLIP is less human than DINOv2 beyond CIELAB (partial RSA difference -0.17
[-0.25, -0.08] against small, -0.13 [-0.23, -0.03] against base), yet CLIP aligns one-toone (top-1 9.7 %, p = 0.0099), above CIELAB (8.6 %, p = 0.001) and Qwen 7B, below
only Qwen 3B. R4, the language model merely imitates colorimetry, rejected: Qwen
7B resembles CIELAB (RSA 0.72) about as much as humans (0.70) but retains 0.34
partial RSA with humans.
One-to-one alignment above chance in colour is thus found for CIELAB, Qwen 3B/7B
instruct, CLIP, and GloVe name embeddings (top-1 4.3 %, p = 0.030), and not for selfsupervised vision, ResNet-50 (top-1 1.1 %, p = 0.71), word2vec names (1.1 %, p =
0.54), or pixel space. Language-trained systems match human items better;
language-free vision shares graded structure without item identity.

3.3 Generalisation to other domains
Amendment 2 tested objects (48 items, chance top-1 2.1 %), odours (40, 2.5 %),
Morse (36, 2.8 %), and consonants (16, 6.3 %) in Qwen2.5 1.5B/3B/7B, Llama-3.2-3B,
and Gemma-3-4B. The human ceiling for objects (split-half) is top-1 100 %, RSA 0.90.
One-to-one GW alignment after Holm correction is significant only for objects with
Qwen 7B (top-1 12.5 %, p = 0.002, Holm p = 0.01). Morse with Qwen 7B reaches
11.1 % (p = 0.016, Holm p = 0.08) and does not survive correction. Odours align for
no language model (0 % top-1 for all Qwen sizes and Llama; Gemma 7.5 %, p = 0.13),
while the chemistry reference (Morgan fingerprints) aligns at 15 % (p = 0.002).
Consonants align for no model (Qwen 7B 12.5 %, p = 0.22; all others at or near 0 %).
Graded geometry is broader. Partial RSA controlling for each domain reference is
significant (Mantel p at or below 0.002, bold in the source table) for objects (Qwen
3B 0.32, Qwen 7B 0.28, Gemma 0.26), odours (Qwen 3B 0.23, Qwen 7B 0.39, Gemma
0.24; rising with Qwen scale from 0.19 at 1.5B, p < 0.05, to 0.39 at 7B), and Morse

6


(Qwen 3B and 7B both 0.36). Consonants show no shared geometry for any model
(RSA at or below 0; reference features alone reach 0.56). No non-Qwen model passes
the GW criterion in any domain; Gemma-3-4B passes the partial-RSA criterion in
objects and odours.
The preregistered generalisation rule D3, at least two domains with both GW and
partial-RSA criteria met in the same model, is not met: 1 of 4 domains (objects, Qwen
7B). Counting colour, graded common geometry beyond references appears in 4 of 5
domains; general one-to-one alignment does not.

4. Discussion
Three claims should be kept apart. The weak claim, that human and machine quality
spaces share graded relational structure beyond physical and lexical references, is
supported: partial RSA of roughly 0.3 in colour after discounting colorimetry, pixels,
random-network geometry, and names, replicated in objects, odours, and Morse after
discounting each domain's reference, and present in a vision model that never saw
language.

The

intermediate

claim,

that

this

structure

supports

label-free

identification of individual items, holds only in colour and objects, only in languagetrained systems, and non-monotonically in scale. The strong claim, general one-toone alignment across domains, is rejected by the preregistered criterion.
What this does not show matters as much. Shared relational geometry is not shared
experience: a dissimilarity matrix constrains structure, not phenomenology, and the
same geometry is compatible with many accounts of what, if anything, it is like to be
these systems. It is also not evidence for any common field or channel between
minds; every effect here has ordinary routes, training data, shared physical structure
of the stimulus domains, and convergent optimisation, and the controls were
designed to narrow those routes, not to eliminate them. In particular, the linguistic
control covers colour-name co-occurrence only. A text-only model may have learned
the mapping from hex codes and descriptions to appearance from human-written
text, a broad inheritance that text models cannot rule out; the language-free vision
result is the part of the design that separates common structure from that
inheritance, and it supports graded structure, not item identity.
Two patterns deserve emphasis. First, the dissociation between RSA and GW:
DINOv2 shares graded structure without matching items, CLIP matches items with
less graded agreement beyond colorimetry, and Qwen 3B matches items better than
the geometrically closer Qwen 7B. Item identity and graded geometry are different
achievements, and scale improves them on different schedules. Second, the domain
pattern: consonant confusion, a geometry rooted in articulation and acoustics, is
absent from text models at this scale (RSA at or below 0), while odour geometry,
which chemistry captures at item level better than any language model, is captured

7


by language models in graded form beyond chemistry. Where the shared geometry
comes from, in each domain, remains open.
For the framing hypothesis H7, the project registry records credence moving from
60-70 % to 65-75 %, then 70-80 %, then back to 65-75 % after amendment 2,
reflecting exactly this pattern: weak version supported in 4 of 5 domains, strong
version not confirmed.

5. Limitations
Models are small (at most 7B) and from few families; the published GPT-4 reference
(91.4 % top-1 in colour) suggests a different regime at larger scale that this study
does not probe. Elicitation is a single deterministic readout in one presentation order,
so order effects and readout noise are unmeasured. The 7B base model was not run,
so the base-versus-instruct contrast rests on 3B. Control GW nulls were capped at
100 permutations, so p-values near 0.05 for controls are imprecise. Colour patches
for vision models are uniform and context-free, with a single pooled vector per
colour, and hex-to-name assignment itself uses CIELAB with 87 names for 93 colours.
Human matrices are group means; individual differences in quality geometry are not
modelled. Domain datasets differ in size (16-93 items), so power for one-to-one
alignment differs across domains, most severely for consonants. Emotions, planned
for amendment 2, could not be tested for lack of an accessible public matrix.

6. Conclusion
Label-free alignment and partial RSA, under preregistered decision rules, support
partial common relational geometry between human and machine quality spaces,
emerging with scale, surviving colorimetric, pixel, and lexical controls, present
without language in graded form, and failing to generalise as item-level matching
beyond colour and objects. The honest summary is the weak claim, with the strong
claim tested and not met.

Author statement
Javier Celdrán is an independent researcher with no institutional affiliation. The
interpretation in this preprint was reviewed and signed off by the human author on
14 December 2026, under the project rule that AI-on-AI interpretations carry a
human sign-off (rule 13). AI systems carried out computations, analyses and drafting
under preregistered protocols; no AI system is listed as an author, and the human
author is solely responsible for the claims made here.

8


Data and code availability
All data, matrices, code, preregistrations, and deviations are in the project
repository,

github.com/kr0n7/common-field-consciousness:

preregistration

preregistro/E7-alineacion-cualidades.md (amendment 1 registered before any control

was computed; Spanish original in preregistro/es/) and preregistro/E7-enmienda2dominios.md; results results/E7/README.md, results/E7/enmienda1/README.md, results/E7/
enmienda2/README.md, with results.csv, scaling.txt, matrices, and full GW/RSA tables

(gw.csv, rsa.csv, gw_1000.csv); protocol and summary in docs/05-experimentos.md
(section E7); hypothesis and credence history in docs/07-registro-de-credencias.md
(H7). Human colour data: Kawakita et al. 2024, OSF 9xwr2. Repository citation:
concept DOI 10.5281/zenodo.25053163, which resolves to the latest archived
release;

the

archived

v0.1.0

(10.5281/zenodo.25053164)

predates

the

E7

amendments, and the version covering them is pending release v0.2.0 (repository
issue #71).

References
Ahmed, R., et al. (2026). From words to hues: How LLM representations align with
human colour-naming geometry. arXiv:2612.01703.
Dravnieks, A. (1985). Atlas of Odor Character Profiles (ASTM Data Series DS 61).
ASTM, Philadelphia. ISBN 9780803104563.
Flamary, R., Courty, N., Gramfort, A., et al. (2021). POT: Python Optimal Transport.
Journal of Machine Learning Research, 22(78), 1-8.
Gemma Team, Kamath, A., Ferret, J., Pathak, S., et al. (2025). Gemma 3 Technical
Report. arXiv:2503.19786.
Grattafiori, A., Dubey, A., Jauhri, A., et al. (2024). The Llama 3 Herd of Models. arXiv:
2407.21783. Model used: Llama-3.2-3B-Instruct (Meta Llama 3.2 model card).
He, K., Zhang, X., Ren, S., and Sun, J. (2016). Deep residual learning for image
recognition. Proceedings of the IEEE Conference on Computer Vision and Pattern
Recognition, 770-778. doi:10.1109/CVPR.2016.90
Hebart, M. N., Dickter, A. H., Kidder, A., Kwok, W. Y., Corriveau, A., Van Wicklin, C.,
and Baker, C. I. (2019). THINGS: A database of 1,854 object concepts and more than
26,000 naturalistic object images. PLOS ONE, 14(10), e0223792. doi:10.1371/
journal.pone.0223792
Hebart, M. N., Zheng, C. Y., Pereira, F., and Baker, C. I. (2020). Revealing the
multidimensional mental representations of natural objects underlying human

9


similarity judgements. Nature Human Behaviour, 4, 1173-1185. doi:10.1038/
s41562-020-00951-3
Kawakita, G., Zeleznikow-Johnston, A., Tsuchiya, N., and Oizumi, M. (2024). GromovWasserstein unsupervised alignment reveals structural correspondences between the
color similarity structures of humans and large language models. Scientific Reports,
14, 15917. doi:10.1038/s41598-024-65604-1. Human data: OSF 9xwr2.
Kriegeskorte, N., Mur, M., and Bandettini, P. A. (2008). Representational similarity
analysis: connecting the branches of systems neuroscience. Frontiers in Systems
Neuroscience, 2, 4. doi:10.3389/neuro.06.004.2008
Mikolov, T., Chen, K., Corrado, G., and Dean, J. (2013). Efficient estimation of word
representations in vector space. arXiv:1301.3781.
Miller, G. A., and Nicely, P. E. (1955). An analysis of perceptual confusions among
some English consonants. Journal of the Acoustical Society of America, 27(2),
338-352. doi:10.1121/1.1907526
Oquab, M., Darcet, T., Moutakanni, T., et al. (2024). DINOv2: Learning robust visual
features without supervision. Transactions on Machine Learning Research (01/2024).
arXiv:2304.07193.
Pennington, J., Socher, R., and Manning, C. D. (2014). GloVe: Global vectors for word
representation. Proceedings of the 2014 Conference on Empirical Methods in
Natural Language Processing (EMNLP), 1532-1543. doi:10.3115/v1/D14-1162
Radford, A., Kim, J. W., Hallacy, C., et al. (2021). Learning transferable visual models
from natural language supervision. Proceedings of the 38th International Conference
on Machine Learning, PMLR 139, 8748-8763. arXiv:2103.00020.
Rothkopf, E. Z. (1957). A measure of stimulus similarity and errors in some pairedassociate learning tasks. Journal of Experimental Psychology, 53(2), 94-101. doi:
10.1037/h0041867
Sharma, G., Wu, W., and Dalal, E. N. (2005). The CIEDE2000 color-difference
formula:

Implementation

notes,

supplementary

test

data,

and

mathematical

observations. Color Research and Application, 30(1), 21-30. doi:10.1002/col.20070
Yang, A., Yang, B., Zhang, B., et al. (2024). Qwen2.5 Technical Report. arXiv:
2412.15115.

10
