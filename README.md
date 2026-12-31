# Planet search

With help from Claude, I searched public telescope data for planets around other stars. I looked for the dips in brightness and small wobbles in a star’s motion that orbiting planets can cause.

This repository documents 40 systems from that search. For [6 strong and 8 weak candidates](OTHER-SEARCHES.md), I found no earlier public report proposing a planet to explain the signal.

I also came across candidates that others had already reported. I included only the [23 systems](PREVIOUSLY-REPORTED.md) where I could add something new, such as another transit, a narrower range of possible orbits or a limit on the companion’s mass.

## How strong is the evidence?

[All 40 systems by strength of evidence](ASSESSMENTS.md) · [How the checks work](METHOD.md) · [Download the data](planets.csv)

| Assessment | Systems | Evidence |
|---|---:|---|
| [Very likely](ASSESSMENTS.md#very-likely) | 2 | Repeated transits and velocities agree on an orbit and a planetary mass. |
| [Strong](ASSESSMENTS.md#strong) | 20 | Several checks favour a planet, with important questions still open. |
| [Weak](ASSESSMENTS.md#weak) | 12 | A planet is possible, but the evidence is limited or ambiguous. |
| [Brown dwarf candidates](ASSESSMENTS.md#brown-dwarf-candidates) | 2 | The estimated mass favours a brown dwarf. |
| [Probably not planets](ASSESSMENTS.md#probably-not-planets) | 4 | A stellar explanation fits better. |

Each star counts once. Even the highest rating does not mean a confirmed planet.

## Which planet candidates were reported earlier?

- [Previously reported planet candidates](PREVIOUSLY-REPORTED.md) covers 23 stars. These include 22 catalogue candidates and one earlier planet forecast.
- [No earlier public planet proposal found](OTHER-SEARCHES.md) covers 17 stars. Alongside the 14 candidates above, I found one likely brown dwarf and two systems where a planet looks unlikely. Some stars had proposals for different orbits, as in [LP 816-60](stars/LP-816-60.md#an-earlier-candidate-farther-out).

I counted single-dip candidates and explicit public planet forecasts even when the period was unknown. Professional follow-up alone and Gaia orbits without a planet interpretation do not count as earlier planet proposals.

## Possible second planets

Four of the 23 previously reported systems show hints of a second planet. The ratings below apply only to that additional signal.

| Star | Evidence for a second planet | What I found |
|---|---|---|
| [TIC 97975310](stars/TIC-97975310.md) | Strong | The two dips have different shapes. Two planets fit the star’s measured velocities better than one, but each dip appeared only once. |
| [TIC 140215502](stars/TIC-140215502.md) | Weak | Three dips follow a regular pattern. The earliest dip falls 9.4 days off that pattern. I found no repeat of it. |
| [TIC 162031311](stars/TIC-162031311.md) | Weak | Four dips are shallow and two are deeper. The timing leaves 29 possible periods for the deeper pair. |
| [TOI-6530](stars/TIC-49066806.md) | Strong | Three extra dips fit a 27.65-day orbit. Twice they came while the first planet was also crossing. |

## Found a mistake?

Please open an issue, especially if I've missed someone who reported something first.

## Licence

[CC BY 4.0](LICENSE)
