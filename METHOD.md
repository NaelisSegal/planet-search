# How the stars were checked

These are the questions asked of each star. See [how the ratings work](ASSESSMENTS.md). The stars found by their wobble are [explained below](#stars-found-by-their-wobble).

1. Has someone already reported it? ExoFOP, the NASA archive, arXiv, and lists of single dips were searched. A search can miss things.
2. Is the dip real? It was measured again in several versions of the TESS data, and often straight from the pixels.
3. Is it on this star? The lost light was located in the picture and compared with every known neighbour. One "planet" here turned out to be a faint pair of stars bound to the main star.
4. Which orbits still fit? Every orbit that would need a dip at a time when TESS saw nothing was crossed out.
5. How heavy is it? Gaia's new data (DR4) and public telescope speeds were checked for a swing of the star. This exposed three pairs of stars, which are not listed here.
6. What else could it be? Each page gives the main doubts.

The key results for some of the stars were then measured a second time with separate code. Those were still the same TESS data, so it is not an independent telescope.

## Stars found by their wobble

Gaia's new data (DR4) list orbits for many stars. I took the ones that would mean a companion under 13 Jupiters but are not on Gaia's own planet list, and asked two questions. HD 88976, HIP 72505 and TIC 422451821 came from a search of hot stars instead.

1. Is the wobble real? I fitted Gaia's separate visits again with my own code and compared the result with shuffled data. Of 33 known planets put through the same test, 28 passed. Of 95 leftover stars, 70 passed.
2. Is it a planet, or two stars? This is the main trap. Two nearly equal stars going round each other barely move their combined light, which looks just like a planet. But a pair is brighter than one star of the same colour. Most of the 70 failed on that. It isn't perfect: 14 of 200 likely pairs would still have got through.

Gaia’s visits can make a short orbit look much longer. This happened with [TIC 372082640](stars/TIC-372082640.md). Short orbits also fit the positions nearly as well for [HIP 72505](stars/TIC-349312336.md#another-possible-orbit) and, with a slow drift, for [TIC 350444413](stars/TIC-350444413.md) and [TIC 258975320](stars/TIC-258975320.md).

For a few stars there was a third test: two stars should show wide or split lines in Gaia's spectra, or shift the timing of the star's pulses.

These all rest on Gaia's data. Speeds from a telescope on the ground would confirm or sink them.

## The January 2027 search

In January 2027, with help from Claude, I searched the TESS light of 19,735 stars for repeating dips, and then another 10,000 small red stars. I used two programs written for this. One models the star's own changes and adds up all the dips a period predicts. The other uses a small neural network to judge each dip. It went through 17,782 of the first group of stars.

To see how often the search fools itself, the first program also ran on the same light upside down, and on copies with the sectors slid out of step. Real planets can't show up in either. At its loosest setting this was sobering: it listed 191 real stars, 219 upside down and 140 slid. Only the strongest signals stood out. At a score of 18.6 or more it listed 34 real stars, 3 upside down and none slid, and 23 of the 34 were already known or in somebody's automatic list.

About 80 leads then went through checks for shared glitches, shorter periods and neighbouring stars. Most failed or stayed unclear. I measured the remaining ones again with separate code, and dropped any that somebody else had already reported.

That search missed orbits under 10 days and dips deeper than 0.3%, which are just what small planets in the habitable zones of the tiniest stars can have. So I made a version for stars up to about a third as wide as the Sun and ran it on the 6,000 where it had the best chance. To test it, I hid made-up habitable-zone planets in the light of 75 other stars. It found about 1% of the Earth-sized ones, 47% of those 1.6 Earths wide and 71% of those 2 Earths wide. In the real search, most of the strongest signals were already known or came from a neighbouring star.

## Gaia planet scores

The [Gaia DR4 catalogue](https://arxiv.org/pdf/2612.15775#page=3) gives some stars a planet candidate score. It uses the star’s brightness and colour and the mass estimate to assess whether the star is on the main sequence with a dark companion below 20 Jupiter masses. The score uses a higher mass limit than the 13 Jupiters used here and leaves out follow-up observations such as pulse timings.

## False-alarm scores

[TRICERATOPS](https://github.com/stevengiacalone/triceratops) compares how well a planet, or a look-alike such as a pair of stars, explains a dip. It needs an orbit, so stars with many possible orbits have no score. A real planet around a hidden companion star also counts as a false alarm.

To see whether the scores mean anything here, 49 known planets and 25 known fakes were scored the same way:

| Score | Known planets | Known fakes |
|---|---|---|
| under 1.5% | 25 | 3 |
| 1.5% to 50% | 23 | 8 |
| over 50% | 1 | 14 |

So a low score is support, not proof, and a score over 50% is a strong warning. The tool can't tell a planet from a brown dwarf of the same size.

### All the scores

| Star | Rating | False-alarm chance |
|---|---|---|
| [TIC 271650657](stars/TIC-271650657.md) | Strong | 1.1% at 82.51 days, 0.9% at 165.02 days |
| [TIC 308211363](stars/TIC-308211363.md) | Very likely | 1.4%, but repeat runs varied a lot |
| [TIC 315906324](stars/TIC-315906324.md) | Strong | 1.8% |
| [TIC 119362383](stars/TIC-119362383.md) | Strong | 3% |
| [TIC 44024153](stars/TIC-44024153.md) | Strong | 4%, or 18% without a sharp image |
| [KIC 11229395 (TIC 48304182)](stars/TIC-48304182.md) | Strong | 4%, or 11% with a neighbour kept in |
| [TIC 140215502](stars/TIC-140215502.md) | Strong | 5-8%, depending on which orbit is right |
| [TIC 123763494](stars/TIC-123763494.md) | Weak | 93% |

Every other star has no score. Small differences between scores don't mean much, and all of them assume the dips are real.

<a id="two-repeat-signals-checked-in-december-2026"></a>

TIC 271650657 and TIC 315906324 were scored later than the others, with the same tool but in a separate run. The settings and extra calculations are in [their own file](false-alarm-checks.md).

## Where things come from

- TESS data: NASA's MAST archive. Star data: the TESS Input Catalog and ESA's Gaia DR3 and DR4.
- Speeds: public HARPS and CARMENES data, a few FEROS spectra, and Gaia. Star details also come from LAMOST and APOGEE spectra, and old brightness records from WASP.
- Hawthorn 2024: arXiv [2310.17268](https://arxiv.org/abs/2310.17268). Salinas 2025: arXiv [2502.07542](https://arxiv.org/abs/2502.07542).
- [Apurv Anand’s repeat search](https://github.com/apurvanand943/tess-period-rescue/blob/322c52219e684537751e7857caae6cf0ae6bc4f7/results/all_455_repeats.csv) lists possible periods from an automated search on 25 December 2026. A listed period can be one of many that fit. [David Jütte’s 28 December catalogue](https://doi.org/10.5281/zenodo.25717367) includes his earlier group note and additional stars.
- Jütte (Dec 2026): Zenodo [25631878](https://doi.org/10.5281/zenodo.25631878), further dips of 17 single-dip stars. coracle-us: [duo-transits](https://github.com/coracle-us/duo-transits), periods for stars with one or two dips. S. S. Lo: Zenodo [25450517](https://doi.org/10.5281/zenodo.25450517), new dips for published candidates. A second Salinas paper: arXiv [2610.24882](https://arxiv.org/abs/2610.24882).
- More lists from December 2026: [A. Claybrook](https://github.com/AClaybrook/tess-planet-candidates), [E. Roske](https://github.com/ERoske/planet-brown-dwarf-candidates), [M. Gümüş](https://github.com/SpaceEngineerSS/golge) and [theosteige](https://github.com/theosteige/astra-exoplanets).
- TSTPC (the TESS Single Transit Planet Candidate group), WINE, UAN, the UBC planet search and Planet Hunters TESS are teams that list candidates on [ExoFOP](https://exofop.ipac.caltech.edu/tess/). Names such as dragomir, skinner and essack are the people who posted them there.

## Words on the star pages

- Misfit: how badly a model misses the data. Lower is better. Astronomers call it chi-squared.
- Stretched: how far an orbit is from a circle. 0 is a circle. Astronomers call it eccentricity, or e.
- QLP, TESS-SPOC, TGLC: different teams' versions of the same TESS data.
- ppm: parts per million. 10,000 ppm is 1%.
- TJD: the TESS date count, days since 8 December 2014 at noon UT (BJD - 2457000).
- S45: TESS sector 45, about four weeks of watching one patch of sky.
- au: the distance from Earth to the Sun.
- RUWE: Gaia's measure of how well a star behaves as a single point. Around 1 is normal.
- Brown dwarf: something between a planet and a star, about 13 to 80 Jupiters heavy.

## Acknowledgements

This work includes data collected with the TESS mission, obtained from the MAST data archive at the Space Telescope Science Institute (STScI). Funding for the TESS mission is provided by the NASA Explorer Program. STScI is operated by the Association of Universities for Research in Astronomy, Inc., under NASA contract NAS 5-26555.

This research has made use of the Exoplanet Follow-up Observation Program (ExoFOP; DOI: 10.26134/ExoFOP5) website, which is operated by the California Institute of Technology, under contract with the National Aeronautics and Space Administration under the Exoplanet Exploration Program.

This work has made use of data from the European Space Agency (ESA) mission [Gaia](https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium ([DPAC](https://www.cosmos.esa.int/web/gaia/dpac/consortium)). Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the Gaia Multilateral Agreement.

It also uses public data from the ESO Science Archive Facility.
