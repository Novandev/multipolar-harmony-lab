# Questions for Novan — the theory rulings

These are yours. You've had the framework since 2019 and the ear since age
ten; I'm building the machine that has to agree with both. Answer in any
form — chord shorthand, "obviously a DMT sentence, next question."

1. **Input format.** What do we analyze at minimum? Hand-written chord
   symbols per bar (`| C | Am7 | F G |`) — fine. Do you also want a MIDI
   path later, or is chord-symbol level the honest level for v1?

2. **The fluctuation threshold.** How long must an excursion last before it
   counts as a KEY SECTION rather than a passing chord? One bar? A sentence
   (motif + answer)? This is the single biggest ruling — everything
   downstream keys off it.

3. **Relative vs. dominant ambiguity.** In an RMT drift, Cmaj↔Amin share all
   seven notes — what makes a passage "in" A minor rather than C major with
   a VI problem? Melody note? Cadence? First chord of the sentence?

4. **Borrowed-chord notation.** `◦`/`+` prefixes for parallel borrowings —
   encode as-is, or do you want the tool to INFER borrowings from a plain
   chord string and flag them?

5. **The shape library.** Which named progressions must v1 recognize?
   Oudou (IV-I-IIIm7-VI) and Komuro (i-VI-VII7-III) are the obvious two.
   Others you actually hear in your rotation? And how strict is the match —
   exact degrees, or allow inversions/substitutions?

6. **Modal-feeling labels.** Lydian/Mixolydian/Dorian/Phrygian readings —
   should the tool assert them, or only suggest when the T/D or T/S
   combination supports it, and let your ear make the call?

7. **The jazz-tilt flag.** Where's the line? Borrowed-chord density?
   Tritone subs? Chromatic bass? Give me your "this stopped being J-pop"
   heuristic and I'll encode it.

8. **The one-screen map.** One song's harmonic map on one screen — what's on
   it? (Bars × keys lanes? Feeling labels? Shape callouts?)
