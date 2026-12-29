<p align="center"><img src="assets/banner.svg" width="100%" alt="Slovenia: 5,592 API endpoints for AI agents. agentpopulation.com."></p>

# Slovenia API endpoints

**5,592 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 15 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Slovenia_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 5,592.

Selection rule: rows where `country` is `SI` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Slovenia_API_Endpoints_AgentPopulation_part01.csv.gz` | 5,592 |
| `data/Slovenia_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Slovenia_API_Services_AgentPopulation.csv` | 15 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| pxweb.stat.si | pxweb.stat.si | 4,880 |
| Locus d.o.o. (ArcGIS Online) | services3.arcgis.com | 227 |
| Komunala Radgona d.o.o. (ArcGIS Online) | services-eu1.arcgis.com | 134 |
| Ministrstvo Republike Slovenije za digitalno preobrazbo (ArcGIS Online) | services-eu1.arcgis.com | 103 |
| GDi d.o.o., Ljubljana (ArcGIS Online) | services.arcgis.com | 57 |
| Mestna občina Ljubljana (ArcGIS Online) | services2.arcgis.com | 56 |
| px.bsi.si | px.bsi.si | 55 |
| pxweb.aris-rs.si | pxweb.aris-rs.si | 42 |
| Komunalno podjetje Ptuj d.d. (ArcGIS Online) | services-eu1.arcgis.com | 10 |
| Zavod Levstikova pot (ArcGIS Online) | services-eu1.arcgis.com | 8 |

## Examples

- [GDP by income structure (NACE Rev. 2), current prices, mio EUR, Slovenia, quarte](https://pxweb.stat.si/SiStatData/api/v1/en/Data/0300240S.px) · pxweb.stat.si · 2026-12-16
- [Match between educational attainment level and main job of employed young people](https://pxweb.stat.si/SiStatData/api/v1/en/Data/0780929S.px) · pxweb.stat.si · 2026-12-16
- [Share of adults by number of foreign languages they understand or use by sex and](https://pxweb.stat.si/SiStatData/api/v1/en/Data/0987302S.px) · pxweb.stat.si · 2026-12-16
- [Private trips in Slovenia by selected municipalities, Slovenia, annually](https://pxweb.stat.si/SiStatData/api/v1/en/Data/2170210S.px) · pxweb.stat.si · 2026-12-16
- [Limitation of electronic interaction of enterprises with public authorities, by](https://pxweb.stat.si/SiStatData/api/v1/en/Data/2966405S.px) · pxweb.stat.si · 2026-12-16

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 5,592.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
