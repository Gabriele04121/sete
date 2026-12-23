# Sete | Rome's drinking fountains

[Open the web app](https://gabriele04121.github.io/sete/) · [Italian documentation](LEGGIMI.md)

Sete is an installable web app for finding public drinking fountains in Rome and the surrounding area. It helps people find a nearby place to refill a bottle and get walking directions, without creating an account.

## Why it exists

The closest point on a map is not necessarily the easiest one to reach on foot. Sete uses pedestrian routes when available and labels straight-line distance when routing is unavailable. The map also distinguishes traditional Roman *nasoni*, other drinking-water points and fountains, based on OpenStreetMap tags.

## Data pipeline

1. A Node.js script retrieves public fountain records and named streets from OpenStreetMap via Overpass.
2. Records with restricted access or missing coordinates are filtered out. Each point can be enriched with a nearby street name within 60 metres and available accessibility or bottle-refill information.
3. GitHub Actions schedules this refresh every Monday. The script rejects suspicious responses containing fewer than 500 points; if street retrieval fails, it preserves previously known addresses for matching locations.
4. A compact JSON snapshot ships with the web app. Service-worker caching supports offline fountain lookup after the initial visit; map coverage depends on previously cached areas, and online routing may be unavailable.

## Dataset snapshot

The repository and deployed app served the same dataset when checked on 22 December 2026. Its embedded timestamp is 7 December 2026.

| Check | Result |
| --- | ---: |
| Mapped water points | 2,662 |
| Tagged as nasoni | 925 |
| Other drinking-water points | 1,692 |
| Fountains | 45 |
| Points with a street or place name | 2,527 (94.9%) |
| Duplicate coordinate pairs | 0 |
| Coordinates outside valid latitude/longitude bounds | 0 |

These figures describe the published OpenStreetMap-derived snapshot, not an official inventory or a guarantee that every fountain is working. Coverage can change as the underlying data is updated.

## Technical overview

- JavaScript, HTML and CSS; MapLibre GL JS for rendering the map.
- Node.js/Overpass for the data refresh; GitHub Actions for scheduled execution.
- Service worker and web app manifest for offline caching and installation.
- OSRM pedestrian routing when available, with a clearly labelled distance fallback.

## Try it

Open the web app on a phone. Allow location access if you want to find fountains near you, or move the map manually to explore another area. Add it to the home screen to use it as an installed web app.

## Implementation links

- [Data import and enrichment](strumenti/fontanelle.mjs)
- [Scheduled refresh](.github/workflows/fontanelle.yml)
- [Published data](fontanelle.json)
- [Service worker](sw.js)

## Data attribution and limitations

Fountain and street data: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL. See the [Italian documentation](LEGGIMI.md) for map, routing and other external-service attribution and licensing details. Sete depends on community-maintained data and does not guarantee completeness, real-time operating status or drinking-water safety at a specific point.
