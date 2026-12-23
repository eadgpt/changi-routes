# Changi Routes

Live site: https://eadgpt.github.io/changi-routes/

An interactive map of direct flights from Singapore Changi to nine countries in Asia (China, Hong Kong, Japan,
Korea, Thailand, Malaysia, Indonesia, the Philippines and Vietnam), with one front page that sums it all up.

## What's in this repo

| File | What it is |
| --- | --- |
| `index.html` | The whole app: front page, map, city cards, country fact sheets and insights. Self-contained, works offline. |
| `dashboard.html` | A tiny page that sends old bookmarks to the front page. |
| `news.py` → `news.json` | Aviation headlines, collected every morning. |
| `iva.py` → `iva.json` | Visitor arrivals to Singapore (SingStat), checked every morning. |
| `.github/workflows/news.yml` | The daily robot that runs both scripts and commits the two JSON files. |

## Links

- `…/changi-routes/` opens the front page.
- `…/changi-routes/#japan` (or any country) opens that country; `#japan-HND` opens one city.
- `…/changi-routes/#insights` opens the insights; `#all` shows every route at once; `#map` skips the front page.

The flight timetables are rebuilt once a month from the source files kept offline; only the built pages live here.
