# TravelPortal seed data — README

Index for the seed data files in this folder. The planner page (`index.html` in the repo root) loads these files at runtime and builds trips from them. Each JSON entry also carries its own `sources` field (being added), so the source travels with the data.

> **Pending:** PR #7 (branch `simplify-weather-tab`, not yet merged) adds to these files: a Bali `whatToExpect` block and source URLs in `destinations.json`, and a `sources` field on every hotel entry in `hotels.json` and every alert entry in `alerts.json`. The entries below describe the files as they will stand once PR #7 merges.

## `destinations.json`

**Description.** The 5 destinations the planner offers: Tokyo & Kyoto (20 places), Bangkok (10), Bali (10), Seoul (10), Taipei (10). For each destination: name, country, cities, latitude/longitude, airport name(s), a list of places (name, description, duration, how to get there, time of day, tags), transport details (airport transfer, city transport, intercity), `transportPerDaySGD` and `airportTransferSGD`, a per-person return flight estimate (`flightEstimateSGD` with a `flightEstimateBasis` note), and `typicalWeatherByMonth` (temperature range and rain note for all 12 months). The page uses it to build the itinerary, the Flights and Transport tabs, and the Weather tab summary.

**Referenced sources.**
- Tokyo & Kyoto flight estimate: "Scoot nonstop SIN–Haneda return, live-checked on Google Flights 1 Dec 2026 at S$2,055 for 2 adults" (stated in the file; `flightEstimateSGD` 1028 per person). No Google Flights URL is stored in the file.
- Bangkok (S$340), Bali (S$380), Seoul (S$520), Taipei (S$380) flight estimates: "based on commonly listed [route] return fares. Check the live link for today's price" (stated in the file). No fare source URL is stored in the file.
- Bali weather (added in PR #7, pending merge — not yet on `main`): BMKG (<https://www.bmkg.go.id/berita/utama/bmkg-paparkan-informasi-musim-hujan-2026-2027-untuk-dukung-kesiapsiagaan-daerah>), The Bali Guideline (<https://thebaliguideline.com/weather/december> and <https://thebaliguideline.com/blog/bali-in-december>), MakeMyTrip (<https://www.makemytrip.com/tripideas/bali/bali-weather-in-december>), The Forge Bali (<https://www.forgebali.com/bali-weather/december/>), Bali.com (<https://bali.com/weather/weather-by-month/weather-december/>), via Google AI Overview. These are stored in the file in the Bali `whatToExpect` block's `sources` list, and each claim's citation chip points at them.
- No source is stated in the file for the places, transport descriptions, transport prices, or `typicalWeatherByMonth` figures.

**Assumptions made.**
- Flight figures are estimates, not live prices; the page links out to live fares instead.
- Transport prices (`transportPerDaySGD`, `airportTransferSGD`): basis not stated in the file.
- `typicalWeatherByMonth` figures: source not stated in the file.
- Places and transport descriptions: written as planner content; no external source stated in the file.

**Last updated:** 1 Dec 2026 (PR #2, commit `6963f185`); Bali `whatToExpect` block and sources added in PR #7 (pending merge).

## `hotels.json`

**Description.** Hotels per destination, used by the Hotels tab and the trip total: Bali 4, Bangkok 3, Seoul 3, Taipei 3, Tokyo & Kyoto 4 — 17 hotels in total. Each hotel has a name, city, area, location note, nearest station, and room types with a nightly price in S$ (`pricePerNightSGD`). The planner's default stay picks the first hotel listed per city. Each hotel entry also carries a `sources` field (added in PR #7) noting that its prices are sample rates.

**Referenced sources.** None stated in the file — no hotel source or booking link is recorded.

**Assumptions made.**
- All nightly prices are sample rates, not live prices (project record). The page must not present them as checked or bookable prices.
- Hotel selection and room types are planner content; no external source is stated in the file.

**Last updated:** 1 Dec 2026 (PR #2, commit `6963f185`); `sources` fields added in PR #7 (pending merge).

## `alerts.json`

**Description.** Travel alerts per destination, shown on the Alerts tab. Only official sources are used. Bali and Tokyo & Kyoto each have one alert; Bangkok, Seoul and Taipei have empty lists (no alert recorded). Each alert entry carries its source name and URL in the file, and a `sources` field (added in PR #7) repeating them in list form.

**Referenced sources.**
- Bali tourist levy (IDR 150,000 per international visitor, effective 14 Feb 2024): Bali Provincial Government — Love Bali, <https://lovebali.baliprov.go.id/>
- Japan tax-free shopping now refund-at-the-airport (from 1 Nov 2026): Japan Tourism Agency / National Tax Agency, <https://www.japan.travel/en/>

**Assumptions made.**
- An empty list means no alert is recorded for that destination in this file, not that no travel advisory exists.
- Alert text is a summary of the source, not a quote.

**Last updated:** 1 Dec 2026 (PR #2, commit `6963f185`); `sources` fields added in PR #7 (pending merge).

## General notes

- Trip totals cover flights, hotels and transport only. Food is excluded (project decision: food preferences are too vast to price).
- Last-updated dates are from the files' git history on `main`. The per-file history check for `hotels.json` and `alerts.json` was blocked by GitHub's API rate limit on 2 Dec 2026, so their dates rest on the PR #2 record — all three files were submitted together in commit `6963f185`.
- Anything marked "not stated in the file" above is a gap to fill, not a fact. Do not guess a source or a date.
