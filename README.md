# Changi Routes

Live site: https://eadgpt.github.io/changi-routes/

An interactive map of direct flights from Singapore Changi to nine countries in Asia (China, Hong Kong, Japan,
Korea, Thailand, Malaysia, Indonesia, the Philippines and Vietnam), with one front page that sums it all up.

## What's in this repo

| File | What it is |
| --- | --- |
| `index.html` | The app: the map, every country's routes, and the Insights page. Self-contained, works offline. |
| `dashboard.html` | The **Overview**: key numbers, the latest news, visitors to Singapore, route changes and travel rules. The map opens it first, as its front page. Opened on its own, it sends you to `index.html#overview`. |
| `news.py` → `news.json` | Aviation headlines, collected every morning. |
| `iva.py` → `iva.json` | Visitor arrivals to Singapore (SingStat), checked every morning. |
| `.github/workflows/news.yml` | The daily robot that runs both scripts and commits the two JSON files. |

## Links

- `…/changi-routes/` opens the Overview.
- `…/changi-routes/#japan` (or any country) opens that country on the map.
- `…/changi-routes/#insights` opens Insights; `#all` shows every route at once; `#map` skips the Overview.

The flight timetables are rebuilt once a month from the source files kept offline; only the built pages live here.
