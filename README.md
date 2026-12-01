# Rent vs. Paycheck: Two Decades of California's Housing Affordability Gap

A free public site (CSE 194, UCSD) comparing two-bedroom rent with the minimum wage and pay for common jobs in every California county, 2006–2026.

**Live site:** https://hushaikh95.github.io/cse194/

**Guiding question:** How many hours would a minimum-wage worker need to work each week to afford a modest two-bedroom rental in each California county, and how has that changed since 2006?

## Contact person (course staff)
Humza Shaikh, hushaikh@ucsd.edu

## Run locally
You need Python 3 (any recent version) and git. No other installs are needed: the site is plain HTML/CSS/JS, and the data is already built into `data/site.json`.

```
git clone https://github.com/hushaikh95/cse194.git
cd cse194
python3 -m http.server 8000
```
Then open http://localhost:8000 in a browser. Press Ctrl+C in the terminal to stop the server. (On Windows, use `python` if `python3` isn't found.)

The page has to be served over HTTP like this. Opening `index.html` directly as a file won't load the data.

To rebuild the data from the raw source files (optional, Python standard library only):
```
python3 scripts/build_data.py
```
This rewrites `data/site.json` and prints checks against NLIHC's published figures.

## Deploy (GitHub Pages)
Push this folder to a public repo → Settings → Pages → "Deploy from a branch" → `main` / root.

## Features
- County map colored by hours/week at minimum wage, rent, or housing wage, with a year slider (2006–2026)
- Toggle between dollars as reported and inflation-adjusted 2025 dollars
- County history chart (wage needed vs. minimum wage) with a state policy timeline and a "timing is not cause" note
- Median pay for 8 common jobs (BLS) in 2016, 2020, 2023 and 2025, with pay growth compared to rent growth over the same years
- New homes permitted per year, renter cost burden, and rental vacancy
- Ranked chart, sortable table, competing-explanations section, and methods with 16 sources

## Data pipeline
`python3 scripts/build_data.py` turns `data/raw/*` into `data/site.json`.

| File | Source | Check |
|---|---|---|
| `raw/hud_fmr_2br_ca.csv` | HUD FMR History 1983–present (2BR), CA rows | 58 rows; column sum matched source |
| `raw/bls_oews_median_hourly_hist.csv` | BLS OEWS May 2016/2020/2023 area pages | 231 rows; sum matched |
| `raw/bls_oews_median_hourly_2025.csv` | BLS OEWS May 2025 (data.bls.gov) | 223 values; sum matched |
| `raw/census_bps_permits_ca.csv` | Census BPS annual county files 2006–2025 (`total/5+ units`) | 58 rows; sum matched |
| `raw/acs5_2024_renters_ca.csv` | ACS 5-yr 2020–2024 table-based summary files B25003, B25004, B25070 | 58 rows; sum matched |
| `raw/ca_min_wage.csv` | CA DIR minimum wage history (26+ employee rate) | |
| `raw/cpi_u_us_annual.csv` | BLS CPI-U annual average via FRED | |
| `raw/nlihc_oor_2026_areas.csv` | NLIHC Out of Reach 2026 (cross-check only) | all 2026 metro rents match HUD; the 21 rural county rents average to NLIHC's non-metro $1,535 (checked by `build_data.py`) |
| `county_to_oews.csv` | BLS county → OEWS area definitions (2025) | |
| `policy_events.json` | Hand-compiled from leginfo, DIR, CA courts, Secretary of State | |

## Team review checklist (before launch)
- [ ] Second member spot-checks 5 counties in each raw file against the source
- [ ] Policy timeline dates checked against bill texts
- [ ] Neutral-wording review of the explanations section by people with differing views
- [x] Launch on GitHub Pages (https://hushaikh95.github.io/cse194/)
- [ ] Manual screen-reader pass (VoiceOver on Mac: Cmd+F5)

## Accessibility
Checked with axe-core (WCAG 2.1 A/AA + best practices) at desktop and phone widths: 0 violations.
- Skip link, `main` landmark, labeled regions
- Map counties are keyboard buttons (Tab to move, Enter to select) with labels
- Every chart has a text description for screen readers; all values are also in the data table
- Sortable table headers are buttons; scroll areas are keyboard-focusable
- Color is never the only signal (labels, letters on policy markers, "covers rent" text)
- Respects reduced-motion settings

## Limitations: what this tool can't tell you
- **Rent is one estimate per area, not what any one person pays.** HUD Fair Market Rent is a ~40th-percentile two-bedroom rent with utilities. Actual rents vary a lot within a county, and counties in the same HUD metro area share one rent.
- **Minimum wage is the state rate only.** Many cities (e.g., Los Angeles, San Francisco, San Diego) set a higher local minimum wage, and some industries (fast food, health care) have their own minimums. So the hours-of-work figure overstates the gap for workers covered by those higher rates.
- **One full-time earner and a two-bedroom unit.** The housing wage assumes a single income and the 30%-of-income rule. It doesn't model two-earner households, roommates, smaller units, subsidies, or other costs like child care and transportation.
- **Job pay is by metro/rural area, not county,** and covers only May 2016, 2020, 2023 and 2025. Pay for two rural BLS regions (17 counties) is missing for 2016, so their pay changes start in 2020.
- **ACS figures are 5-year estimates (2020–2024)** with margins of error that are much larger in small counties. They describe that whole period, not a single year.
- **Inflation adjustment** uses the national CPI-U, not a California-specific index. 2026 is shown at 2025 prices because the 2026 annual CPI isn't out yet.
- **Correlation, not cause.** The policy timeline shows when laws and ballot measures happened. The site doesn't measure whether any policy raised or lowered rents or wages, and you shouldn't draw that conclusion from it.
- **Data freshness:** rents through FY2026, minimum wage through 2026, job pay through May 2025, permits through 2025, ACS through 2024. See "Data as of" on the site.
- `areas.csv`, `county_to_area.csv` and `counties.json` are left over from the first version (which gave rural counties the NLIHC non-metro average) and aren't used by the site.

## Maintenance
- **Last updated:** December 2026 (end of the Fall 2026 quarter).
- **Future updates:** The team doesn't plan to keep updating the data after the course ends. HUD, BLS and Census release new figures every year, so check the "data as of" dates before relying on a number.
- **Questions or issues:** Open an issue at https://github.com/hushaikh95/cse194/issues, or email Humza Shaikh (hushaikh@ucsd.edu).

## Team
Kareem Nabulsi, Humza Shaikh, Aman Dhillon, Christos Enotiadis (CSE 194, UC San Diego, Fall 2026).

## AI use disclosure
We used AI tools (Claude, by Anthropic) to help write and debug code and to edit the site's wording. All data comes from the official sources listed on the site. The team pulled and checked every figure against those sources, and reviewed all AI-assisted code and text before publishing.
