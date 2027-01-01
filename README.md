<p align="center">
  <img src="assets/banner.svg" alt="Awesome Geospatial & Location Analytics — Spatial SQL, GIS & Mobility Data Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌍 Awesome Geospatial & Location Analytics

## 🧭 Top Geospatial & Location Analytics Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Spatial SQL, Location Intelligence & Self-Hosted Geospatial Platforms*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Geospatial & Location Analytics**. These tools turn location data—foot traffic, points of interest, satellite imagery, mobility patterns—into answers about where people go, what they do there, and how places change over time.



**Examples** include CARTO, Esri ArcGIS, Foursquare Studio, Placer.ai, SafeGraph, Orbital Insight, Mapbox, Felt, Unfolded, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has a **genuine open-source presence at the spatial SQL and visualization layers**, though **proprietary mobility data and satellite analytics remain commercial**. **Elastic ES|QL** provides spatial SQL with OGC Simple Feature Access compliance—`ST_INTERSECTS`, `ST_WITHIN`, and spatial joins via `ENRICH` . **GeoLibre** is a free, open-source cloud-native GIS platform running in browsers, desktop, mobile, and Jupyter—built on MapLibre GL JS, DuckDB-WASM Spatial, and deck.gl . **CitySense** is an open-source geospatial RAG and MCP server library for urban AI—semantic retrieval over OpenStreetMap, Sentinel-2, and street-level imagery . The gap versus SaaS is **proprietary foot-traffic panels and satellite-derived insights**—Placer.ai and SafeGraph sell mobility data that cannot be self-hosted.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)



## 📊 Sector Overview & Market Dynamics

The global geospatial and location analytics market is estimated at **$20B+**, growing at **12–15% CAGR** as enterprises embed spatial intelligence into cloud data warehouses and AI workflows. The sector is **moderately fragmented**: Esri dominates traditional enterprise GIS, while specialized layers—cloud-native spatial SQL (CARTO), developer mapping SDKs (Mapbox), and proprietary mobility/POI data panels (Placer.ai, SafeGraph)—compete across distinct value chains.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Company Size (Revenue / Valuation) | Pricing | Free Tier Limit |
| :--- | :--- | :--- | :--- | :--- |
| **[Esri ArcGIS Online](https://www.esri.com/)** | Industry-standard enterprise GIS with comprehensive governance, spatial analysis, and regional hosting. | `~$1.8B+ ARR` (`~$15B valuation`) | `$100/yr` (Personal) / `$550/user/yr` (Creator) | `Free perpetual public account` (2 GB storage, non-commercial) or `21-day org trial` (5 users, 200 credits) |
| **[Mapbox](https://www.mapbox.com/)** | Developer-focused mapping platform with vector tiles, SDKs, geocoding, and pay-as-you-go billing. | `~$150M+ est. rev` (`$1B+ valuation`) | `$5 per 1,000 map loads` (after free tier) | `50,000 free map loads/mo` and `100,000 geocoding requests/mo` |
| **[Placer.ai](https://www.placer.ai/)** | Location intelligence and proprietary foot-traffic mobility analytics for retail, real estate, and economic development. | `~$100M+ ARR` (`$1B+ valuation`) | `~$18,522/yr+` (annual contract) | `Guided demo / POC trial` (no self-serve free tier) |
| **[Foursquare Studio](https://studio.foursquare.com/)** | Browser-based geospatial visualization and analytics built by the team behind kepler.gl, deck.gl, and H3. | `~$100M+ est. rev` (Foursquare) | `$99/mo` (Pro) | `Free forever plan` (unlimited public maps, up to 5 private maps) |
| **[CARTO](https://carto.com/)** | Cloud-native spatial analytics running directly on BigQuery, Snowflake, Databricks, and Redshift with AI Agents. | `~$50M+ est. rev` | `$199/mo` (Starter / Cloud Marketplace) | `14-day free trial` (full platform features, no CC required) |
| **[SafeGraph](https://www.safegraph.com/)** | Global Points-of-Interest (78M+ POIs) with monthly updates and Placekey unique identifiers. | `~$30M–$50M est. rev` | `$0.10/record` to `$30,000/yr` | `Free sample datasets` available for evaluation |
| **[Orbital Insight](https://www.orbitalinsight.com/)** | AI-powered geospatial analytics from satellite imagery, mobile location, connected cars, and IoT (acquired by Privateer). | `~$30M est. rev` | `~$25,000/yr+` (enterprise/gov contract) | `Guided enterprise demo / POC trial` only |
| **[Felt](https://felt.com/)** | Modern collaborative mapping platform with spatial analysis, GIS exports, and strict no-overage billing. | `~$10M–$20M est. rev` | `$199/mo` (Team) | `Free forever plan` (3 seats, 10K map views/mo) |
| **[Unfolded](https://www.unfolded.ai/)** | Geospatial visualization and analytics platform (now part of Foursquare Studio). | `~$10M est. rev` (acquired by Foursquare) | `$99/mo` (via Foursquare Studio Pro) | `Free forever plan` (via Foursquare Studio) |



## 🔓 Open-Source GitHub Projects

- **[Elastic ES|QL Geospatial](https://github.com/elastic/elasticsearch)** [![GitHub stars](https://img.shields.io/github/stars/elastic/elasticsearch?style=social&color=white)](https://github.com/elastic/elasticsearch/stargazers)  
  **Spatial SQL with OGC Simple Feature Access compliance**—`ST_INTERSECTS`, `ST_WITHIN`, `ST_CENTROID_AGG`, `ST_LENGTH` and other functions designed to match PostGIS conventions so GIS experts can migrate easily. **Spatial joins via ENRICH** work at query time. **Best for**: teams already on Elasticsearch wanting spatial SQL without a separate GIS platform (technical preview).

- **[deck.gl](https://github.com/visgl/deck.gl)** [![GitHub stars](https://img.shields.io/github/stars/visgl/deck.gl?style=social&color=white)](https://github.com/visgl/deck.gl/stargazers)  
  **WebGL2/WebGPU-powered framework for visual exploratory data analysis of large geospatial datasets**—powers Foursquare Studio and Kepler.gl with high-performance, GPU-accelerated map layers.

- **[QGIS](https://github.com/qgis/QGIS)** [![GitHub stars](https://img.shields.io/github/stars/qgis/QGIS?style=social&color=white)](https://github.com/qgis/QGIS/stargazers)  
  **Leading open-source desktop GIS** with a broad plugin ecosystem—the most widely used open-source GIS for full-featured desktop spatial analysis, cartography, and geoprocessing.

- **[Kepler.gl](https://github.com/keplergl/kepler.gl)** [![GitHub stars](https://img.shields.io/github/stars/keplergl/kepler.gl?style=social&color=white)](https://github.com/keplergl/kepler.gl/stargazers)  
  **Powerful open-source geospatial analysis tool** for large-scale datasets built on deck.gl—enables browser-based exploration of millions of location points.

- **[MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js)** [![GitHub stars](https://img.shields.io/github/stars/maplibre/maplibre-gl-js?style=social&color=white)](https://github.com/maplibre/maplibre-gl-js/stargazers)  
  **Open-source TypeScript library for publishing interactive vector tile maps** on the web—community-maintained fork of Mapbox GL JS.

- **[H3](https://github.com/uber/h3)** [![GitHub stars](https://img.shields.io/github/stars/uber/h3?style=social&color=white)](https://github.com/uber/h3/stargazers)  
  **Hexagonal hierarchical geospatial indexing system**—standardizes spatial aggregation, mobility indexing, and spatial joins at scale.

- **[PostGIS](https://github.com/postgis/postgis)** [![GitHub stars](https://img.shields.io/github/stars/postgis/postgis?style=social&color=white)](https://github.com/postgis/postgis/stargazers)  
  **Spatial database extender for PostgreSQL**—adds geometry/geography types, GiST spatial indexing, and hundreds of OGC-compliant spatial SQL functions.

- **[Martin](https://github.com/maplibre/martin)** [![GitHub stars](https://img.shields.io/github/stars/maplibre/martin?style=social&color=white)](https://github.com/maplibre/martin/stargazers)  
  **Blazing-fast, lightweight Rust vector tile server** generating Mapbox Vector Tiles (MVT) directly from PostGIS, MBTiles, and PMTiles.

- **[Tegola](https://github.com/go-spatial/tegola)** [![GitHub stars](https://img.shields.io/github/stars/go-spatial/tegola?style=social&color=white)](https://github.com/go-spatial/tegola/stargazers)  
  **Open-source vector tile server written in Go**—delivers Mapbox Vector Tiles from PostGIS and GeoPackage data sources.

- **[GeoLibre](https://github.com/opengeos/GeoLibre)** [![GitHub stars](https://img.shields.io/github/stars/opengeos/GeoLibre?style=social&color=white)](https://github.com/opengeos/GeoLibre/stargazers)  
  **Free, open-source, lightweight cloud-native GIS platform**—runs in web browsers, desktop, mobile, and Jupyter notebooks using MapLibre GL JS, DuckDB-WASM Spatial, and deck.gl.

- **[CitySense](https://pypi.org/project/citysense/)**  
  **Geospatial RAG and MCP server library for urban AI** (EUPL-1.2)—bridges OpenStreetMap, Sentinel-2, and street-level imagery with LLM toolchains (Cursor, Claude, VS Code).



**Frameworks for building custom systems**: For **spatial SQL on existing Elasticsearch data**, **ES|QL Geospatial** provides OGC-compliant functions and `ENRICH`-based spatial joins—accepting technical preview status . For **local-first cloud-native GIS**, **GeoLibre** runs across browser, desktop, mobile, and Jupyter with DuckDB-WASM and MapLibre . For **semantic geospatial retrieval with LLM integration**, **CitySense** provides a RAG framework and MCP server over OpenStreetMap and satellite imagery . **No open-source project matches Placer.ai's proprietary foot-traffic panels** or **SafeGraph's 78M+ refreshed POI dataset**—those are commercial data assets that cannot be self-hosted.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Spatial SQL vs. visualization vs. data providers are distinct layers**: **Elastic ES|QL** is a **spatial query language**—it runs spatial SQL over indexed data . **Foursquare Studio** and **CARTO** are **visualization/analytics platforms**—they build maps and dashboards on top of data . **Placer.ai** and **SafeGraph** are **data providers**—they sell proprietary mobility and POI datasets . These solve different problems and are often combined.

- **Esri regional hosting is locked at purchase**: Choose **US, Europe, or Asia-Pacific** at purchase—**cannot be changed after purchase**; location-based services run in the US regardless of regional hosting . Plan data residency requirements before committing.

- **Placer.ai requires annual contracts with no self-hosted option**: Pricing examples range from **$18,522/year** for a city to **$137,738 over three years** for a larger municipality . Budget for annual commitments and escalating renewals.

- **SafeGraph pricing is custom-scoped**: **Rows, columns, and delivery frequency** determine the annual fee—published range **$0.10 per purchase to $30,000/year** . **Free samples** are available for evaluation before committing .

- **CARTO's usage-based pricing is a deliberate break from per-seat GIS**: **Unlimited users** with usage allowance—AI agents perform work without occupying a seat . Procurement through cloud marketplaces draws down committed spend .

- **ES|QL geospatial is technical preview**: Spatial functions and `ENRICH`-based joins are **technical preview**—verify stability before relying on them for production analytics .

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Geospatial-Location-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Geospatial-Location-Analytics&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Geospatial & Location Analytics**! If you found this curated list helpful, please consider **starring**, **forking**, and **sharing** this repository with your team and community.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007)

