# PLAN.md — the settled design and session roadmap

## Two systems, one proof

### System 1: the phrase-grammar synthesizer

A generative grammar of J-pop sentence structure, a standalone system with
its own correctness test.

- **Stated size:** ~45 rules in five families: phrasing (motif + answer
  sentences), cadence placement, fluctuation legality (RMT drift inside a
  sentence, DMT excursion at the boundary, PMT flip at the return), chord
  vocabulary per key, and ambiguity injection (relative-pair sentences,
  borrowed chords at reading forks).
- **Output scale:** progressions of 16–32 bars, 4–8 sentences.
- **Its own bar:** a grammar checker validates every generated progression
  before use; the checker passes on hand-written grammatical examples and
  fails on hand-written violations. Nothing ungrammatical enters the corpus.
- Intended key sequences are known by construction. All material invented.

### System 2: the constrained key-inference engine

Global k-best search over the key lattice. Hard part: **exact k-best under
the sentence-length constraint** ("a key must hold a full sentence"), which
makes this a constrained segmentation search, not a plain Viterbi pass.

- Emission scores: chord-to-key support. Transition costs: priced by
  fluctuation type (RMT cheap, DMT mid, PMT highest).
- Framework rulings as hard constraints. Weights hand-set from the
  framework, frozen, nothing learned (keeps the no-ML scope and kills
  tuning-on-the-test circularity).
- Within a frozen margin, the engine must report "genuinely ambiguous"
  rather than pick.

## The core proof: the brute-force oracle

**On every progression up to 8 bars, the engine's k-best list equals the
exhaustive oracle's list. 100% required, exact equality including scores.**

The oracle enumerates every segmentation of the bar sequence into sentences
crossed with every per-sentence key assignment. 8 bars keeps that tractable
(2^7 segmentations) while covering multi-sentence cases. This is the proof
that the constrained search never silently prunes the true optimum, the
classic failure mode of fast searchers under segmentation constraints.

Beyond 8 bars the oracle is intractable by design; the external checks take
over.

## The checked bars (frozen before scoring)

1. **Oracle equality:** 100% exact k-best match up to 8 bars, all scores.
2. **Decode budget:** 5,000 progressions decoded in under 120 seconds on
   laptop CPU (~24 ms each).
3. **Consistency gate:** per-section key accuracy ≥ 90% on the synthesized
   corpus. This tests engine-grammar agreement; it is a sanity gate, not
   the truth check.
4. **The real bar, human-labeled:** per-section key accuracy ≥ 85% on a
   150-progression hand-labeled blind set, Wilson CIs on every rate. Labels
   are ear rulings committed before the engine runs.
5. **Ambiguity coverage:** on ear-ambiguous passages the true reading
   appears in the engine's top-2 at least 80% of the time. Confident
   single answers on ambiguous passages count against precision.
6. **Byte-identical replay** from the same input file.

## Session roadmap (10 sessions, ~8 hours of real work each)

Hard part first.

- **S1** — the phrase-grammar synthesizer plus its grammar checker. A
  complete, testable generative system by hour 8.
- **S2** — the constrained k-best search core, running end to end on toy
  input.
- **S3** — corpus generation at scale (5,000) plus hand-labeling the
  150-progression blind set. Labels committed before the engine is scored.
- **S4** — ambiguity machinery: n-best lists, the tie margin,
  disambiguation evidence (cadence, first chord, melody note if present).
- **S5** — calibration on the synthesized dev split only, then weights
  frozen and committed.
- **S6** — scoring harness; the six metrics implemented exactly as
  committed above.
- **S7** — blind evaluation plus the disagreement ledger (bug /
  constraint-gap / genuine ambiguity). SPEC v2 only by dated amendment,
  committed before any fix is coded.
- **S8** — map renderer plus decode-path explanations: which reading won,
  what it cost, what the runner-up cost, which constraint tipped it.
- **S9** — robustness: adversarial suite against the grammar checker, the
  engine on rule-violating input, full replay verification.
- **S10** — polish, README as built.

## Division of labor

The human owns every ruling, every blind label, and the ambiguity
adjudications; the engine never decides what a key is. The machine owns the
grammar engine, the search, the oracle, the harness, and the renderer.
Costs, constraints, and metrics freeze before the blind set is scored, and
the score is whatever it is.
