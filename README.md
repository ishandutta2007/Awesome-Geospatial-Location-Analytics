# Awesome-Geospatial-Location-Analytics

# Top Geospatial & Location Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Spatial SQL, Location Intelligence & Self-Hosted Geospatial Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Geospatial & Location Analytics**. These tools turn location data—foot traffic, points of interest, satellite imagery, mobility patterns—into answers about where people go, what they do there, and how places change over time.

**Examples** include CARTO, Esri ArcGIS, Foursquare Studio, Placer.ai, SafeGraph, Orbital Insight, Mapbox, Felt, Unfolded, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the spatial SQL and visualization layers**, though **proprietary mobility data and satellite analytics remain commercial**. **Elastic ES|QL** provides spatial SQL with OGC Simple Feature Access compliance—`ST_INTERSECTS`, `ST_WITHIN`, and spatial joins via `ENRICH` . **GeoLibre** is a free, open-source cloud-native GIS platform running in browsers, desktop, mobile, and Jupyter—built on MapLibre GL JS, DuckDB-WASM Spatial, and deck.gl . **CitySense** is an open-source geospatial RAG and MCP server library for urban AI—semantic retrieval over OpenStreetMap, Sentinel-2, and street-level imagery . The gap versus SaaS is **proprietary foot-traffic panels and satellite-derived insights**—Placer.ai and SafeGraph sell mobility data that cannot be self-hosted.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[CARTO](https://carto.com/)**  
  **Cloud-native spatial analytics platform running directly on data warehouses**—spatial data stays in BigQuery, Snowflake, Databricks, or Redshift; **usage-based pricing with unlimited users** rather than per-seat licensing . **AI Agents** perform spatial work without occupying a seat; procurement available through **Google Cloud, Snowflake, Databricks, or AWS Marketplaces** drawing down committed spend . **Premium datasets** licensed per provider . **Best for**: enterprises wanting broad spatial access without per-seat traps—accepting that premium data is priced separately.

- **[Esri ArcGIS Online](https://www.esri.com/)**  
  **Industry-standard enterprise GIS**—**~$15B valuation, ~$1.8B+ annual revenue** . **Pricing**: **Personal Use $100/year**; **ArcGIS Online Creator seat $550/user/year**; **Viewer $110/user/year** . **Free tier**: **perpetual free public account** (2 GB cloud storage, non-commercial) or **21-day organization trial** (up to 5 named users, 200 service credits) . **Location Platform pay-as-you-go**: Places, Geocoding, and Spatial Analysis have **free tiers**; stored geocodes and enrichment attributes billed **$0** in some tiers . **Critical caveat**: **regional data hosting (US/Europe/Asia-Pacific) cannot be changed after purchase**; location-based services run in the US regardless of regional hosting . **Best for**: enterprises needing comprehensive GIS governance—accepting per-seat licensing and regional lock-in.

- **[Foursquare Studio](https://studio.foursquare.com/)**  
  **Browser-based geospatial visualization and analytics**—**free version available**, no free trial . **Capabilities**: join, enrich, and visualize large-scale datasets; create interactive maps; SDKs for workflow integration . **Origin**: **acquired Unfolded.ai in May 2021**—the team behind **kepler.gl, deck.gl, and H3** . **Best for**: analysts and data scientists wanting free geospatial visualization with open-source DNA—accepting that it is a visualization layer, not a data provider.

- **[Placer.ai](https://www.placer.ai/)**  
  **Location intelligence and foot-traffic analytics**—**proprietary mobility data** used for economic development, retail site selection, and workforce analysis . **Pricing examples**: **City of Muskegon $18,522/year** (list $22,750, discounted) ; **City of Rancho Cucamonga $137,738 over 3 years** ($44,840 Year 1, escalating to $47,192 Year 3) . **Best for**: organizations needing real visitation data—accepting annual contracts and no self-hosted option.

- **[SafeGraph](https://www.safegraph.com/)**  
  **Points-of-interest data with monthly updates**—**78M+ POIs globally** across US, UK, Canada; records updated **monthly by the 7th** . **Pricing**: **custom packages scoped by rows, columns, and delivery frequency**; published range **$0.10 per purchase to $30,000/year** . **Free samples** available for evaluation . **Delivery**: S3, Snowflake, BigQuery, Databricks, REST API . **Critical detail**: **Placekey** unique identifier enables pre-joined geometry and visit attribution . **Best for**: retailers, real estate, and analysts needing refreshed POI data—accepting annual custom pricing.

- **[Orbital Insight](https://www.orbitalinsight.com/)**  
  **AI-powered geospatial analytics from satellite and IoT data**—analyzes satellite imagery, mobile location, connected cars, and IoT to provide insights on supply chains, commodities, geopolitical events, and national security . **Acquired by Privateer in April 2024** . **GO platform**: queries the planet for insights delivered visually or via API . **Best for**: defense, intelligence, and supply-chain analysts needing satellite-derived insights—accepting enterprise/government contracting.

- **[Mapbox](https://www.mapbox.com/)**  
  **Mapping platform with pay-as-you-go pricing**—**Map loads include unlimited tile requests**; **Map Seats** bill by monthly active users . **Free version available** . **Best for**: developers wanting mature web mapping SDKs—accepting that geocoding and tileset processing are billed separately.

- **[Felt](https://felt.com/)**  
  **Collaborative mapping platform**—**Free tier** includes 3 seats, 10K map views/month; **Team $199/month** adds spatial analysis and GIS exports . **Critical policy**: **never charges overage automatically**—at limits, actions stop rather than billing . **Best for**: teams wanting modern collaborative mapping with predictable limits.

- **[Unfolded](https://www.unfolded.ai/)**  
  **Geospatial visualization and analytics platform**—**now part of Foursquare**; **Unfolded Studio** transforms geospatial data into maps; **free version available** . **Best for**: teams already in the Foursquare ecosystem—accepting that it is no longer an independent platform.

## Open-Source GitHub Projects

- **[Elastic ES|QL Geospatial](https://github.com/elastic/elasticsearch)**  
  **Spatial SQL with OGC Simple Feature Access compliance**—`ST_INTERSECTS`, `ST_WITHIN`, `ST_CENTROID_AGG`, `ST_LENGTH` and other functions designed to match PostGIS conventions so GIS experts can migrate easily . **Spatial joins via ENRICH**: `ENRICH city_boundaries ON city_location WITH airport, region, city_boundary` behaves like a SQL left join—enriching airport results with city boundary data using spatial intersection . **Query-time enrichment**: `ENRICH` works at query time, not ingest time—just prepare the enrichment index and policy . **Coordinate system requirement**: `geo_shape` and `cartesian_shape` cannot be mixed in the same function call—CRS must match . **Best for**: teams already on Elasticsearch wanting spatial SQL without a separate GIS platform—accepting that geospatial ES|QL is **technical preview** .

- **[GeoLibre](https://github.com/opengeos/GeoLibre)**  
  **Free, open-source, lightweight cloud-native GIS platform** (v3.7.0, active)—runs in **web browser, desktop, mobile, and Jupyter notebooks** while keeping data local and private . **Stack**: Tauri, React, TypeScript, **MapLibre GL JS**, **DuckDB-WASM Spatial**, **deck.gl** . **Same workspace across desktop and web**, responsive mobile adaptation, project files, styling, plugins . **Best for**: analysts and developers wanting a modern, local-first GIS platform—accepting that it is a newer project with a smaller ecosystem than QGIS.

- **[CitySense](https://pypi.org/project/citysense/)**  
  **Geospatial RAG and MCP server library for urban AI** (EUPL-1.2, v0.2.0)—bridges geospatial urban data with LLM toolchains . **Two components**: **geospatial RAG framework** (semantic indexing and retrieval for natural language queries) and **MCP server** (exposes city intelligence to Cursor, Claude, VS Code) . **Data sources**: OpenStreetMap, Sentinel-2, Mapillary, KartaView, Copernicus Data Space . **Spectral indices**: NDVI, NDWI, NDBI, EVI, MNDWI, BSI from Sentinel-2 L2A . **Hybrid retrieval**: Reciprocal Rank Fusion with configurable `k` . **Best for**: urban AI developers and smart-city researchers wanting semantic access to geospatial knowledge bases—accepting that it is a library, not a full GIS platform.

### Additional Strong Open-Source Options

- **QGIS** — Desktop GIS with broad plugin ecosystem—the most widely studied open-source GIS . **Best for**: full-featured desktop spatial analysis—accepting that it is not a hosted analytics platform.
- **PostGIS** — Spatial database extender for PostgreSQL—geometry/geography types, spatial indexing, and functions. **Best for**: teams wanting spatial capabilities in PostgreSQL.
- **Martin / Tegola** — Open-source vector tile servers generating MVT from PostGIS. **Best for**: self-hosted vector tile serving.

**Frameworks for building custom systems**: For **spatial SQL on existing Elasticsearch data**, **ES|QL Geospatial** provides OGC-compliant functions and `ENRICH`-based spatial joins—accepting technical preview status . For **local-first cloud-native GIS**, **GeoLibre** runs across browser, desktop, mobile, and Jupyter with DuckDB-WASM and MapLibre . For **semantic geospatial retrieval with LLM integration**, **CitySense** provides a RAG framework and MCP server over OpenStreetMap and satellite imagery . **No open-source project matches Placer.ai's proprietary foot-traffic panels** or **SafeGraph's 78M+ refreshed POI dataset**—those are commercial data assets that cannot be self-hosted.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Spatial SQL vs. visualization vs. data providers are distinct layers**: **Elastic ES|QL** is a **spatial query language**—it runs spatial SQL over indexed data . **Foursquare Studio** and **CARTO** are **visualization/analytics platforms**—they build maps and dashboards on top of data . **Placer.ai** and **SafeGraph** are **data providers**—they sell proprietary mobility and POI datasets . These solve different problems and are often combined.
- **Esri regional hosting is locked at purchase**: Choose **US, Europe, or Asia-Pacific** at purchase—**cannot be changed after purchase**; location-based services run in the US regardless of regional hosting . Plan data residency requirements before committing.
- **Placer.ai requires annual contracts with no self-hosted option**: Pricing examples range from **$18,522/year** for a city to **$137,738 over three years** for a larger municipality . Budget for annual commitments and escalating renewals.
- **SafeGraph pricing is custom-scoped**: **Rows, columns, and delivery frequency** determine the annual fee—published range **$0.10 per purchase to $30,000/year** . **Free samples** are available for evaluation before committing .
- **CARTO's usage-based pricing is a deliberate break from per-seat GIS**: **Unlimited users** with usage allowance—AI agents perform work without occupying a seat . Procurement through cloud marketplaces draws down committed spend .
- **ES|QL geospatial is technical preview**: Spatial functions and `ENRICH`-based joins are **technical preview**—verify stability before relying on them for production analytics .
