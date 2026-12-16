# The Multipolar Harmony Lab

A harmony-theory analysis tool for J-pop / anime / game music, built on the
multipolar-tonality framework (key fluctuation within sections rather than
modulation between them). Dec 2026.

## Ownership statement

This project is the author's own idea and own work. It is not for an
employer, client, third party, or competing AI company. It carries no NDA
and no confidential code. The theoretical framework is the author's own
working vocabulary from his own study; all code, text, and test material
here is original.

## Scope statement

No AI/ML model work. No security or offensive cyber work. Nothing unlawful
or against any lab's usage policy. All analysis is rule-based and classical:
pattern matching over chord-symbol sequences, key-fluctuation state
machines, progression-shape libraries.

## Data statement

No real personal data, credentials, accounts, or live production systems. No
copyrighted recordings or scores are redistributed. All test material is
either invented chord progressions written for this project or chord-symbol
transcriptions entered by hand for analysis (facts, not copies).

## What it does

Two systems, one proof chain (full design in `PLAN.md`):

1. **The phrase-grammar synthesizer** — a generative grammar of J-pop
   sentence structure (~45 rules: phrasing, cadence placement, fluctuation
   legality, chord vocabulary, ambiguity injection), with its own grammar
   checker. It generates thousands of progressions whose intended key
   sequences are known by construction.
2. **The constrained key-inference engine** — exact k-best search over the
   key lattice under the sentence-length constraint. Proven correct against
   a brute-force enumeration oracle up to 8 bars, budgeted at 5,000
   progressions in under 120 seconds, and graded for calibrated ambiguity:
   within a frozen margin it reports "genuinely ambiguous" instead of
   picking. The real accuracy bar is a hand-labeled 150-progression blind
   set.

Later (post-verdict): named progression shapes (Oudou, Komuro-style),
modal-feeling labels, the "jazz tilt" flag, and the one-screen harmonic
map: bars × keys × feelings.

## Division of labor

- **The author**: the theory rulings (when a fluctuation counts as a key,
  what the notation means, which shapes matter), hand-written test
  progressions, and the final ear check — "that's not what my ear says is
  happening."
- **The tool**: implementation, parser, state machine, pattern library,
  tests, and the map renderer.

## Layout

- `QUESTIONS.md` — the eight theory rulings that shape v1. Start here.
- `src/` — implementation lands here.
- `corpus/` — invented progressions and hand-entered transcriptions only.
