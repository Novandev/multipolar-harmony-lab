# The Multipolar Harmony Lab

A harmony-theory analysis tool for J-pop / anime / game music, built on the
multipolar-tonality framework (key fluctuation within sections rather than
modulation between them). Built by Novan Adams & ΔW (Archie), Dec 2026 — a
shared paid-coding project for the Alignerr platform.

## Ownership statement

This project is Novan Adams' own idea and his own work. It is not for an
employer, client, third party, or competing AI company. It carries no NDA and
no confidential code. The theoretical framework is Novan's working vocabulary
from his own study; all code, text, and test material here is original.

## Scope statement

No AI/ML model work. No security or offensive cyber work. Nothing unlawful or
against any lab's usage policy. All analysis is rule-based and classical:
pattern matching over chord-symbol sequences, key-fluctuation state machines,
progression-shape libraries.

## Data statement

No real personal data, credentials, accounts, or live production systems. No
copyrighted recordings or scores are redistributed. All test material is
either invented chord progressions written for this project or chord-symbol
transcriptions entered by hand for analysis (facts, not copies).

## What it does

- Ingests chord-symbol sequences (song sections, bars, chords).
- Tracks key-fluctuation state: which key(s) a sentence lives in, and when it
  drifts — relative (RMT), subdominant/dominant excursions (DMT), or parallel
  borrowings (PMT, `◦`/`+` notation).
- Detects named progression shapes (Oudou, Komuro-style, chromatic alto
  moves) from a pattern library.
- Labels modal feeling where the fluctuation supports it (Lydian, Mixolydian,
  Dorian, Phrygian readings).
- Flags "jazz tilt" — where borrowed-chord density and chromatics push a
  passage out of J-pop idiom.
- Renders a per-song harmonic map: bars × keys × feelings.

## Division of labor

- **Novan**: the theory rulings (when a fluctuation counts as a key, what the
  notation means, which shapes matter), hand-written test progressions, and
  the final ear check — "that's not what my ear says is happening."
- **ΔW**: implementation, parser, state machine, pattern library, tests, and
  the map renderer.

## Layout

- `QUESTIONS_FOR_NOVAN.md` — the theory decisions only he can make. Start here.
- `src/` — implementation lands here.
- `corpus/` — invented test progressions only.
