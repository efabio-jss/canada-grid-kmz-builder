
# Canada Grid KMZ Builder

This repository provides a simple Python script that:
1. **Downloads GeoJSON data** (projects and transmission lines) from ArcGIS REST services,
2. **Converts them into KML** (with enriched descriptions),
3. **Packages the result into a KMZ** file for easy use in mapping tools like Google Earth.

It’s designed for quick data export and visualization of grid-related features across Canada.

---

## Features

- Fetches **Projects** and **Transmission Lines** from ArcGIS REST endpoints.
- Saves raw GeoJSON for reference/reuse.
- Automatically detects the **voltage** field within the lines layer (if available).
- Builds a **KML** with Points, LineStrings, and Polygons including human-readable descriptions.
- Exports a **KMZ** file (compressed KML) ready to open in mapping tools.

---

## Data Sources

- **Projects**  
  `https://services5.arcgis.com/6czaFAhUmpKiwuMe/arcgis/rest/services/Projects_Upload/FeatureServer/0/query`

- **Transmission Lines**  
  `https://services5.arcgis.com/6czaFAhUmpKiwuMe/arcgis/rest/services/AIES_Transmission_Lines_View_Layer/FeatureServer/0/query`

Query parameters used: `where=1=1`, `outFields=*`, `f=geojson`.

> ⚠️ Availability and schema of these services may change. If endpoints or field names change, adjust the script accordingly.

---

## Requirements

- Python 3.9+
- Packages:
  - `requests`
  - `simplekml`
  - (built-in) `json`, `os`, `zipfile`

Install dependencies:

```bash
pip install requests simplekml
