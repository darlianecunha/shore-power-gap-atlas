# Shore Power Gap Atlas

**Where ships emit at berth, and where shore power is missing: AFIR readiness of 31 EU ports set against at-berth CO₂ inventories for Dutch, Norwegian and Finnish ports, plus EU-wide at-berth CO₂ from EU MRV**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![Live page](https://img.shields.io/badge/Live-shore--power--gap--atlas.vercel.app-2ea44f)](https://shore-power-gap-atlas.vercel.app)

## What this is

A static map and tables that put two layers side by side:

1. **Supply (squares).** AFIR readiness of 31 EU ports, as DNV rated it from port interviews in 2024, updated in April and May 2025: whether each port has enough shore-power connection points installed or contracted for its container, cruise and passenger ships above 5,000 GT.
2. **Demand (circles).** At-berth CO₂, sized by tonnes per year and coloured by the share that the 2030 shore-power obligation would cover.

The Netherlands is the one country on the page where both layers meet: the Emissieregistratie publishes at-berth CO₂ by municipality and ship type, and DNV assessed four Dutch ports (Terneuzen is outside the AFIR maritime mandate). A separate section reports at-berth CO₂ for ships under the EU MRV regulation in EU and EEA ports, by ship type.

Live page: [shore-power-gap-atlas.vercel.app](https://shore-power-gap-atlas.vercel.app)

The snapshot in `data.json` is dated 23 December 2026 (`built`). From that file, as the page displays them:

- 93 of 448 required shore-power connection points are installed or contracted (DNV for T&E, May 2025)
- 21 of 28 ports in the AFIR mandate meet none of their segments; 7 meet some; none meet all; 3 ports (Ghent, Rouen, Terneuzen) are flagged as not concerned by the AFIR maritime mandate
- 0 ports have enough container-ship connections
- about 31% of Dutch at-berth CO₂ in the seven mapped port areas falls on ship types the 2030 obligation covers (211.3 of 677.2 kt; the percentage is rounded in the page)
- EU MRV 2025 at-berth CO₂ in the bundled table sums to 8.33 Mt from 17,481 ships across 17 ship types

## Method and sources

All figures are loaded in the browser from [`data.json`](data.json).

### Supply (31 EU ports)

DNV for Transport & Environment, report 2024-1792 (Table 4-1), updated with the ports in April and May 2025 and published in T&E's briefing [*European ports unplugged*](https://www.transportenvironment.org/articles/european-ports-unplugged) (July 2025, Annex II).

- Required points are estimated from 2023 AIS traffic.
- Only signed contracts count.
- The 2025 update leaves every port unchanged except Venice, whose passenger-ship requirement was revised from 216 to 2 points.
- A surplus in one segment is not counted against a shortfall in another.
- Installed points above a segment's requirement are capped at that requirement, as T&E does.

### At-berth CO₂, Netherlands (2024)

Emissieregistratie, dataset 1990–2024 (definitive), source "Zeescheepvaart stilliggend", compartment air, by municipality and ship type. Port areas group municipalities (for example Rotterdam with Schiedam, Vlaardingen and Maassluis). The national figures include auxiliary boilers and all ship sizes, and count every ship moving at less than 1 knot inside a port area, so ships at anchor within port areas are included. Portal: [data.emissieregistratie.nl](https://data.emissieregistratie.nl/).

The seven Dutch areas mapped in `data.json` are Port of Rotterdam, Amsterdam & Zaanstad, North Sea Port (NL), IJmuiden & Beverwijk, Groningen Seaports, Harlingen and Den Helder.

### At-berth CO₂, Norway and Finland (2019–2025 average)

Inventory by the author from open port-call registers (Kystverket Kystdatahuset; Fintraffic Digitraffic, CC BY 4.0), auxiliary engines only, following Cunha, D. R., Oliveira, C. B. M., Santos, V. R. P., & Pereira Pinheiro, R. E. (2026). At-berth CO₂ emissions at a Brazilian bulk-heavy multi-cargo port: Drivers, shore power potential and implications for port decarbonisation management. *Case Studies on Transport Policy*, 26, 102005. https://doi.org/10.1016/j.cstp.2026.102005. The 2030 share applies the obligation to container and passenger ships above 5,000 GT staying more than two hours, in ports above the AFIR call thresholds. Updated on 23 December 2026 with revised auxiliary-power classes for ro-ro cargo ships, vehicle carriers, oil tankers and gas carriers. `data.json` contains 34 ports (19 in Norway, 15 in Finland).

### At-berth CO₂, EU (MRV)

EMSA THETIS-MRV, 2025 publication (version 95, downloaded on 21 November 2026), full emission reports, field "CO₂ emissions which occurred within ports under a MS jurisdiction at berth" ([mrv.emsa.europa.eu](https://mrv.emsa.europa.eu/)).

- The carbon cost counts only ships with emissions to report under the EU ETS and applies the 2025 phase-in (70% of verified CO₂; all at-berth emissions are in scope) at a reference allowance price of €83.92 per tonne (EEX auction clearing price, 3 December 2026), not the 2025 average; allowances are surrendered later, at the price of the day.
- The 2026 figure applies 100% of CO₂-equivalent at the same price.
- Offshore ships enter the ETS in 2027 and are left out of both cost figures.
- Partial reports (ships that changed company during the year) are excluded, as they may overlap with full reports; full reports total 152 Mt of CO₂.
- Container/ro-ro ships are not counted as covered by the shore-power obligation, which applies to container ships and passenger ships.

### Context (EEA)

The EEA reports that 71 of 179 TEN-T core ports in the EU had shore-side electricity (461 berths) and 31 of 371 comprehensive ports (78 berths), without a downloadable dataset. [EEA (2025)](https://www.eea.europa.eu/en/analysis/publications/sustainability-of-europes-mobility-systems-2025/energy-infrastructure).

## How to run

There is no build step. The page is static HTML plus Leaflet (loaded from unpkg) and `data.json`.

```bash
python3 -m http.server
```

Open `http://localhost:8000`. Deployment is a static Vercel project (`vercel.json` sets `cleanUrls`). The page requests `data.json?v=2026-11-21` (cache-busting query string).

## Limitations

Taken from the page:

- The supply layer is a May 2025 snapshot of 31 ports, not every TEN-T port; planned or tendered projects are not counted.
- The two CO₂ sources use different methods and years; compare shapes, not decimals.
- Port positions are approximate centroids.
- Dutch and EU MRV inventories include items (for example auxiliary boilers, or a different ship-size cut-off) that the Norway/Finland inventory, which covers auxiliary engines only, does not.

This atlas is a presentation of published and author-estimated figures, not a regulatory assessment of AFIR compliance.

## How to cite

Metadata in [`CITATION.cff`](CITATION.cff).

Cunha, D. R. (2026). Shore Power Gap Atlas: AFIR readiness and at-berth CO₂ in European ports. https://shore-power-gap-atlas.vercel.app

The Norway and Finland inventory uses the method of Cunha, D. R., Oliveira, C. B. M., Santos, V. R. P., & Pereira Pinheiro, R. E. (2026). At-berth CO₂ emissions at a Brazilian bulk-heavy multi-cargo port: Drivers, shore power potential and implications for port decarbonisation management. *Case Studies on Transport Policy*, 26, 102005. https://doi.org/10.1016/j.cstp.2026.102005

## Licence

Analysis © 2026 Darliane Ribeiro Cunha, [CC BY 4.0](LICENSE). Supply data © DNV / Transport & Environment. Emissieregistratie data © Rijksoverheid. Map tiles © OpenStreetMap contributors. Finnish port-call data: Fintraffic Digitraffic, CC BY 4.0. Re-use of third-party data follows each source's terms.
