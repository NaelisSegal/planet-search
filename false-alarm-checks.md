# Extra false-alarm checks for two stars

[Back to all the scores](METHOD.md#false-alarm-scores)

These are the settings and extra calculations for TIC 271650657 and TIC 315906324, checked in December 2026.

With help from Codex, I used TRICERATOPS 1.1.0 on TESS-SPOC aperture light. I aligned each dip by its measured centre, removed local trends and combined the measurements in half-hour bins. The model takes account of light from other stars in the aperture. I used the TESS Input Catalog and a Gaia DR3 sample of field stars. The two faint Gaia sources discussed on the star pages are absent from the TESS catalogue I used. The scores cannot settle whether either source is eclipsing.

The lists give the standard calculation, averaging each scenario’s evidence across 20 runs of 200,000 draws before combining the scenarios. I also checked the calculation by sampling more of the orbits that would cross the star, with weights to account for that choice.

| Target | Period (days) | Standard | Weighted check | More companion samples |
|---|---:|---:|---:|---:|
| [TIC 315906324](stars/TIC-315906324.md) | 62.6478 | 1.80% | 1.98% | 2.23% |
| [TIC 271650657](stars/TIC-271650657.md) | 82.5107 | 1.06% | 0.85% | 1.06% |
| [TIC 271650657](stars/TIC-271650657.md) | 165.0214 | 0.93% | 1.65% | 1.44% |

The last column repeats five of the main scenarios with ten million draws each. They cover a planet on the target, a planet on the target with a companion present, and a planet or eclipsing pair on a bound companion, including the double-period case. Other scenarios keep their standard estimates. These checks use the same light curves and assumptions.

For TIC 271650657 the scores appear in the same order as the periods. The longer orbit falls on different sides of 1.5% across these calculations. The scores cannot tell us which period is right. These scores assume a real eclipse or transit and cannot measure the chance that stellar activity or noise mimicked one.
