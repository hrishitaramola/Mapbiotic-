# Mapbiotic

A map of India showing antibiotic susceptibility by state, so doctors in different places can choose empirical therapy with local resistance in mind.

- Each state or UT on the map is coloured by pooled % susceptible for the chosen organism and antibiotic (≥80%, 60–79%, <60%).
- Hospital labs add their own cumulative antibiograms; state figures are weighted by isolate count.
- National reference figures are from the ICMR AMR Surveillance Network reports (2023–2024 data). Verify them against the [ICMR AMRSN 2024 report](https://www.icmr.gov.in/icmrobject/uploads/Report/1763981012_icmramrsnannualreport2024.pdf) before clinical use.

**Decision support only.** The hospital's own antibiogram, the patient's culture result and ICMR treatment guidelines come first.

## Prototype data

This is a prototype. Each coloured state shows **one published hospital study**, not the whole state. The studies differ in year, setting and specimen, so states should not be compared with each other. Figures were extracted from the papers and still need checking against the original tables.

| State | Source | Period |
| --- | --- | --- |
| Maharashtra | [IGGMC, Nagpur](https://pmc.ncbi.nlm.nih.gov/articles/PMC12874179/) (reports % resistant; shown as 100 minus that) | May 2024 to Apr 2025 |
| Rajasthan | [ICU study](https://pmc.ncbi.nlm.nih.gov/articles/PMC12534106/) (state taken from the authors' institution in Jaipur) | Jan to Dec 2024 |
| Gujarat | [Rural tertiary hospital, Vadodara](https://ijmmtd.org/archive/volume/12/issue/3/article/27611) (pus samples) | Jul to Dec 2025 |
| Delhi | [Lady Hardinge Medical College](https://pmc.ncbi.nlm.nih.gov/articles/PMC10787651/) (ICU; E. coli reported as % resistant) | Jan 2020 to May 2022 |
| Odisha | [KIMS, Bhubaneswar](https://pmc.ncbi.nlm.nih.gov/articles/PMC12590189/) (Klebsiella only) | Oct 2022 to Sep 2024 |
| Uttarakhand | [Tertiary care hospital](https://pmc.ncbi.nlm.nih.gov/articles/PMC12964320/) (E. coli, 50 isolates) | Jan 2018 to Oct 2020 |

## Running it

`index.html` is written for a claude.ai artifact page, whose shared database stores the lab entries. Opened elsewhere (for example on GitHub Pages) it shows the map, the published studies above and the national figures, but cannot save or show lab entries.

## Map credit

State outlines are simplified, for orientation only, from the [DataMeet India community](https://github.com/datameet/maps) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
