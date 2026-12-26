# How the stars were checked

These are the questions asked of each star. The ones under "Other systems" came from separate searches and were checked later. TIC 356199125 also came from a separate search and had different checks.

1. **Has someone already reported it?** ExoFOP, the NASA archive, arXiv, and lists of single dips were searched. A search can miss things.
2. **Is the dip real?** It was measured again in several versions of the TESS data, and often straight from the pixels.
3. **Is it on this star?** The lost light was located in the picture and compared with every known neighbour. One "planet" here turned out to be a pair of stars next door, and another a faint pair bound to the star.
4. **Which orbits still fit?** Every orbit that would need a dip at a time when TESS saw nothing was crossed out.
5. **How heavy is it?** Gaia's new data (DR4) and public telescope speeds were checked for a swing of the star. This exposed three pairs of stars, which are not listed here.
6. **What else could it be?** Each page gives the main doubts.

The key results for six stars were then measured a second time with separate code. Those were still the same TESS data, so it is not an independent telescope.

## False-alarm scores

[TRICERATOPS](https://github.com/stevengiacalone/triceratops) compares how well a planet, or a look-alike such as a pair of stars, explains a dip. It needs an orbit, so stars with many possible orbits have no score. A real planet around a hidden companion star also counts as a false alarm.

To see whether the scores mean anything here, 49 known planets and 25 known fakes were scored the same way:

| Score | Known planets | Known fakes |
|---|---|---|
| under 1.5% | 25 | 3 |
| 1.5% to 50% | 23 | 8 |
| over 50% | 1 | 14 |

The lists show every score. A star's own page shows it only if it is under 1.5%.

So a low score is support, not proof, and a score over 50% is a strong warning. The tool can't tell a planet from a brown dwarf of the same size. A range means the score depends on which orbit is right. For TIC 44024153 the two numbers are with and without a sharp image. The scores marked unsteady come from an earlier run whose repeats disagreed a lot.

## Where things come from

- TESS data: NASA's MAST archive. Star data: the TESS Input Catalog and ESA's Gaia DR3 and DR4.
- Speeds: public HARPS and CARMENES data, a few FEROS spectra, and Gaia. Star details also come from LAMOST and APOGEE spectra, and old brightness records from WASP.
- Hawthorn 2024: arXiv [2310.17268](https://arxiv.org/abs/2310.17268). Salinas 2025: arXiv [2502.07542](https://arxiv.org/abs/2502.07542).
- Jütte (Dec 2026): Zenodo [25631878](https://doi.org/10.5281/zenodo.25631878), further dips of 17 single-dip stars. coracle-us: [duo-transits](https://github.com/coracle-us/duo-transits), periods for stars with one or two dips. S. S. Lo: Zenodo [25450517](https://doi.org/10.5281/zenodo.25450517), new dips for published candidates. A second Salinas paper: arXiv [2610.24882](https://arxiv.org/abs/2610.24882).
- More lists from December 2026: [A. Claybrook](https://github.com/AClaybrook/tess-planet-candidates), [A. Anand](https://github.com/apurvanand943/tess-period-rescue), [E. Roske](https://github.com/ERoske/planet-brown-dwarf-candidates), [M. Gümüş](https://github.com/SpaceEngineerSS/golge) and [theosteige](https://github.com/theosteige/astra-exoplanets).
- TSTPC (the TESS Single Transit Planet Candidate group), WINE, UAN, the UBC planet search and Planet Hunters TESS are teams that list candidates on [ExoFOP](https://exofop.ipac.caltech.edu/tess/). Names such as dragomir, skinner and essack are the people who posted them there.

## Words on the star pages

- **Misfit**: how badly a model misses the data. Lower is better. Astronomers call it chi-squared.
- **Stretched**: how far an orbit is from a circle. 0 is a circle. Astronomers call it eccentricity, or e.
- **QLP, TESS-SPOC, TGLC**: different teams' versions of the same TESS data.
- **ppm**: parts per million. 10,000 ppm is 1%.
- **TJD**: the TESS date count, days since 8 December 2014 at noon UT (BJD - 2457000).
- **S45**: TESS sector 45, about four weeks of watching one patch of sky.
- **au**: the distance from Earth to the Sun.
- **RUWE**: Gaia's measure of how well a star behaves as a single point. Around 1 is normal.
- **Brown dwarf**: something between a planet and a star, about 13 to 80 Jupiters heavy.

## Acknowledgements

This work includes data collected with the TESS mission, obtained from the MAST data archive at the Space Telescope Science Institute (STScI). Funding for the TESS mission is provided by the NASA Explorer Program. STScI is operated by the Association of Universities for Research in Astronomy, Inc., under NASA contract NAS 5-26555.

This research has made use of the Exoplanet Follow-up Observation Program (ExoFOP; DOI: 10.26134/ExoFOP5) website, which is operated by the California Institute of Technology, under contract with the National Aeronautics and Space Administration under the Exoplanet Exploration Program.

This work has made use of data from the European Space Agency (ESA) mission [Gaia](https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium ([DPAC](https://www.cosmos.esa.int/web/gaia/dpac/consortium)). Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the Gaia Multilateral Agreement.

It also uses public data from the ESO Science Archive Facility.
