# Independent Adversarial Refereeing Report — TIC 146909530 (`Gaia DR4 2947636987257718400`)

**Author:** David Jiménez Alba (`@noemascope` / `@Belzedar94`)  
**Date:** 2026-12-10  
**Offline verifier:** `python3 scripts/reproduce_all_numbers.py`

| Check | Hypothesis Tested | Result | Quantitative Proof |
|---|---|---|---|
| **T1** | Could a simple dust veil in front of a steady star explain this? | **REFUTED** | A fixed-opacity foreground screen (even with steady excess light) can ONLY populate same-sign quadrants. In NASA SPHEREx DR1 simultaneous exposures (`<0.002 s`), Pair A drops **`-45%` at `0.796 µm`** while rising **`+23%` at `2.607 µm`**, and Pair B reverses (**`+45%` at `1.815 µm`**, **`-25%` at `4.568 µm`**). |
| **T2** | Could detector zero-point drift or sky background cause it? | **PASS** | Same-image comparison star `2MASS J06555951-1630363` (`26.6"` away) stays flat across the 52 disjoint pairs (`0.025m / 0.033m` median) and changes only `2–5%` during Pairs A & B. |
| **T3** | Does the result depend on PSF fitting choices? | **PASS** | All 5 independent extractions (free PSF, fixed position, alt PSF, 1.8 px circular aperture, and division by comparison star) reproduce both sign reversals (`0.550–0.568` / `1.198–1.243` for Pair A; `1.370–1.533` / `0.711–0.762` for Pair B). |
| **T4** | Could a nearby neighbor or pointing shift contaminate the flux? | **PASS** | Free-centroid fits shift `< 0.05` pixels across all 6 frames, and TESS Sectors 108–109 independently confirm rapid hour-scale optical brightening during a later Oct 2026 SPHEREx scan. |
