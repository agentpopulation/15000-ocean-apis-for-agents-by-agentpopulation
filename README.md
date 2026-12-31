<p align="center"><img src="assets/banner.svg" width="100%" alt="Ocean and marine: 15,503 API endpoints for AI agents. agentpopulation.com."></p>

# Ocean and marine API endpoints

**15,503 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1,688 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Ocean_and_marine_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 15,503.

Selection rule: rows whose title contains one of these words: `ocean, marine, sea, seabed, bathymetry`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Ocean_and_marine_API_Endpoints_AgentPopulation_part01.csv.gz` | 15,503 |
| `data/Ocean_and_marine_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Ocean_and_marine_API_Services_AgentPopulation.csv` | 1,688 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| gis.sea.ee | gis.sea.ee | 1,514 |
| warehouse.ausseabed.gov.au | warehouse.ausseabed.gov.au | 803 |
| erddap.bco-dmo.org | erddap.bco-dmo.org | 513 |
| geodiscover.alberta.ca | geodiscover.alberta.ca | 338 |
| gis.ecology.wa.gov | gis.ecology.wa.gov | 273 |
| gis.daera-ni.gov.uk | gis.daera-ni.gov.uk | 268 |
| The Nature Conservancy (ArcGIS Online) | services.arcgis.com | 239 |
| ArcGIS organization 7vxqqNxnsIHE3EKt | services5.arcgis.com | 238 |
| NOAA GeoPlatform (ArcGIS Online) | services2.arcgis.com | 222 |
| ArcGIS organization 65nQ6lypeJh7OW1K | services5.arcgis.com | 210 |

## Examples

- [Marine Protected Areas (indicative data)](https://webgis.regione.sardegna.it/geoserver/ows?service=WFS&version=1.1.0&request=GetCapabilities) · webgis.regione.sardegna.it · 2026-12-16
- [SoE/SoE\_MarineProtectedAreas / NSW Marine park](https://mapprod2.environment.nsw.gov.au/arcgis/rest/services/SoE/SoE_MarineProtectedAreas/MapServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · mapprod2.environment.nsw.gov.au · 2026-12-16
- [Ocean Energy - Permitted (View Layer)](https://services8.arcgis.com/ag0PQXb0mBxAuSZw/arcgis/rest/services/Ocean_Energy_Permitted_View_Layer/FeatureServer/10/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization ag0PQXb0mBxAuSZw · 2026-12-19
- [Marine Transportation](https://services1.arcgis.com/k3vhq11XkBNeeOfM/arcgis/rest/services/Critical_Infrastructure_ALL/FeatureServer/45/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · City of Richmond, VA (ArcGIS Online) · 2026-12-20
- [sea star disease by date$](https://services7.arcgis.com/2hYXmwteFLemN5bW/arcgis/rest/services/htbmap_take2/FeatureServer/9/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · GIS Online at UCLA (ArcGIS Online) · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 13,372, geojson 1,000, xml 963, csv 168.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
