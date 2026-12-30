# Planet search

I looked for planets around other stars in public data, mostly from NASA's TESS space telescope. Many of these stars already had a transit reported by someone else: a small dip in the star's light when something passes in front of it. I looked for more dips, and tried to work out the orbit and what the object is. Others came from wobbles: the star itself moves a little as something goes round it. Most of those are in data from ESA's Gaia telescope. The analysis was done with AI (Claude).

Each star has its own page with the evidence, the doubts, and credit to anyone who spotted something about it before me.

## How likely is a planet?

[All 36 systems by strength of evidence](ASSESSMENTS.md) · [How the checks work](METHOD.md) · [Download the data](planets.csv)

| Assessment | Systems | Evidence |
|---|---:|---|
| [Very likely](ASSESSMENTS.md#very-likely) | 2 | Repeated transits and velocities agree on an orbit and a planetary mass. |
| [Strong](ASSESSMENTS.md#strong) | 16 | Several checks favour a planet, with important questions still open. |
| [Weak](ASSESSMENTS.md#weak) | 12 | A planet is possible, but the evidence is limited or ambiguous. |
| [Brown dwarf candidates](ASSESSMENTS.md#brown-dwarf-candidates) | 2 | The estimated mass favours a brown dwarf. |
| [Probably not planets](ASSESSMENTS.md#probably-not-planets) | 4 | A stellar explanation fits better. |

Each star counts once. Even the highest rating does not mean a confirmed planet.

## Possible second planets

A public listing for one signal does not automatically cover another on the same star.

| System | Main signal | Possible second planet |
|---|---|---|
| [TIC 140215502](stars/TIC-140215502.md) | **Strong** · Three dips follow one clock. | **Weak** · One previously reported dip in Sector 5 falls outside that pattern. |
| [TIC 97975310](stars/TIC-97975310.md) | **Strong** · Dip A and the velocities support a planet. | **Strong** · Dip B has a different shape and the velocities favour two planets. Each has only one observed transit. |
| [TIC 162031311](stars/TIC-162031311.md) | **Strong** · Four shallow dips with uneven timing. | **Weak** · Two deeper dips allow many orbits. A two-planet fit is possible but poorly constrained. |

## Which stars were already planet candidates?

- [Previously reported planet candidates](PREVIOUSLY-REPORTED.md) covers 20 stars. Each entry links to the public candidate record and explains what I found.
- [No earlier public planet proposal found](OTHER-SEARCHES.md) covers 16 stars. Some had known wobbles. I found no earlier public report proposing a planet for the signal I checked.

I counted a public candidate listing even for a single dip. Professional follow-up alone and Gaia orbits without a planet interpretation do not count as earlier planet proposals.

## Found a mistake?

Please open an issue, especially if I've missed someone who reported something first.

## Licence

[CC BY 4.0](LICENSE)
