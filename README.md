# ForeignHokkaido

**A free, bilingual (English/日本語), mobile-first web map for Assistant Language Teachers (ALTs) in the Oshima and Hiyama subprefectures of Hokkaido, Japan.**

**Live app:** https://harpisthope.github.io/GEOG_778/

## Abstract

Assistant Language Teachers (ALTs) moving to rural communities in Hokkaido to teach English frequently face unexpected logistical obstacles. In rural Japanese towns, essential administrative, recreational, and community network information is highly localized, disparate, and rarely available in English, challenging the successful integration of ALTs and increasing the potential for friction and isolation.

ForeignHokkaido is a mobile-first, bilingual (English-Japanese) web map application developed to mitigate these barriers for ALTs in the Oshima and Hiyama subprefectures of Hokkaido. Built with the ArcGIS Maps SDK for JavaScript, ArcGIS Online, and Esri Survey123, it centralizes municipal infrastructure, health services, garbage regulations, seasonal hazards, and crowdsourced community events into an interactive map with nearest-service lookups, attribute filtering, and seasonal modes. By bridging critical information gaps between local municipalities and foreign educators, ForeignHokkaido transforms spatial data into community connection.

Built by Hope McBride as the capstone for Geography 778 (M.S. in Cartography and GIS, University of Wisconsin–Madison, Fall 2026).

## Features

- **English/Japanese switch** for every label, popup, legend entry, tour step and the basemap labels.
- **Summer and winter modes.** Winter mode switches the basemap and brings forward snow zone classifications, avalanche risk areas, and winter recreation areas.
- **Find the Nearest.** Choose a type of place and a starting point (your location or a tapped point) to see the three closest results by straight-line distance, with links to Google Maps directions.
- **Municipality filter and summary.** Filter every layer to one town, outline the boundary, and see counts of the services inside it.
- **Garbage rules lookup** for all 18 towns, each with a verification status, check date and link to the town's official page.
- **About 20 toggleable layers**, including medical facilities that can be limited to those with foreign-language support.
- **Community layers.** Two Survey123 forms let users add events and local interests, which appear on the map without a reload. Past events are hidden by default.
- **Automatic pan and zoom** that keeps a selected feature clear of its popup. Reset Extent returns to the opening view.
- **Guided app tour**, an **About & Data Sources** card, and a **Report Issue** form for wrong data or translation errors.

## Built with

ArcGIS Maps SDK for JavaScript 4.30 with Arcade expressions for popups, ArcGIS Pro, and Python for data preparation, and HTML, CSS, and JavaScript on GitHub Pages, written in VS Code.

## Architecture

![ForeignHokkaido system architecture. Source data is cleaned in ArcGIS Pro and Python, published as ArcGIS Online (AGOL) hosted feature layers and static GeoJSON files, and read directly by the static web app on GitHub Pages. Survey123 submissions are saved as AGOL hosted feature layers.](images/architecture.png)

*Figure 1. ForeignHokkaido system architecture.*

The app has no server of its own. Source data is cleaned in ArcGIS Pro and Python, then published as AGOL hosted feature layers (most layers) or GeoJSON files in this repository. The browser draws the layers and queries them directly for filters, town summaries and nearest-service lookups. Esri Survey123 submissions are saved as AGOL hosted feature layers, which the map refreshes every minute.

## Data

Full layer names, years and credits are in the app under **About & Data Sources**.

| Data | Source |
|---|---|
| Boundaries, public facilities, schools, shelters, bus stops, railways, snow data, wildlife areas | MLIT [National Land Numerical Information](https://nlftp.mlit.go.jp/ksj/) (2010–2025) |
| Medical facilities | Hokkaido Open Data, [HARP dataset 1243](https://www.harp.lg.jp/opendata/dataset/1243.html), joined to the Hokkaido list of facilities with foreign-language support (February 2026) |
| Avalanche and landslide areas | Hokkaido Forestry Bureau, Mountain Disaster Hazard Areas (CC BY 4.0) |
| Garbage rules | Official town websites and the Kita-Hiyama Sanitation Center Union (checked November 2026) |
| Ski and winter recreation areas | Compiled from resort information with AI assistance, then corrected by hand |
| Community events and local interests | Esri Survey123 submissions |

Several MLIT datasets date from 2010 to 2015, so a facility may have closed or moved. Each popup shows its data year.

## Known limitations

- Find the Nearest uses straight-line distance, not travel time.
- Specific garbage collection days are left to each district's calendar and are not in the popups.
- Crowdsourced entries are not moderated or verified.
- Japanese translations are AI-assisted and manually reviewed, but not yet fully confirmed by a native speaker.

## Future work

Travel-time routing with bus and train timetables, district-level garbage rules, adding datasets that currently lack usable data (e.g., ATMs, snowplow routes, winter parking rules), filtering community entries by attribute, naming a maintainer such as a regional ALT association, and coverage beyond Oshima and Hiyama.

## Credits

- Contains data from MLIT National Land Numerical Information; processed layers are marked as edited, as the terms of use require.
- HARP data (CC BY) from the Hokkaido Open Data Portal. Hazard areas from the Hokkaido Forestry Bureau (CC BY 4.0).
- Favicon adapted from "Hokkaido" by Snow, from the [Noun Project](https://thenounproject.com/icon/2676113/) (CC BY 3.0).
- **AI assistance.** Claude and Google Gemini assisted with code, translation and data compilation. All output was manually reviewed.
- Thank you to the ALTs who took the survey, tested the beta prototype, and submitted local corrections.