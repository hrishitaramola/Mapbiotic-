# Mapbiotic

A map of India showing antibiotic susceptibility by state, so doctors in different places can choose empirical therapy with local resistance in mind.

- Each state or UT on the map is coloured by pooled % susceptible for the chosen organism and antibiotic (≥80%, 60–79%, <60%).
- Hospital labs add their own cumulative antibiograms; state figures are weighted by isolate count.
- National reference figures are from the ICMR AMR Surveillance Network reports (2023–2024 data). Verify them against the [ICMR AMRSN 2024 report](https://www.icmr.gov.in/icmrobject/uploads/Report/1763981012_icmramrsnannualreport2024.pdf) before clinical use.

**Decision support only.** The hospital's own antibiogram, the patient's culture result and ICMR treatment guidelines come first.

## Running it

`index.html` is written for a claude.ai artifact page, whose shared database stores the lab entries. Opened elsewhere (for example on GitHub Pages) it shows the map and national figures, but cannot save or show lab entries.

## Map credit

State outlines are simplified, for orientation only, from the [DataMeet India community](https://github.com/datameet/maps) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
