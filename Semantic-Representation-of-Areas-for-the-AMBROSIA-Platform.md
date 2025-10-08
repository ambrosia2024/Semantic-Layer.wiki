### Overview

The `nuts-skos-enriched-with-geometry.ttl` file is a semantic representation of European territorial areas down to the NUTS2 level for integration into the AMBROSIA platform.

---

### Data Sources

**26 June 2025:**
NUTS data were taken from the official EU vocabulary dataset:
[https://op.europa.eu/en/web/eu-vocabularies/dataset/-/resource?uri=http://publications.europa.eu/resource/dataset/nuts](https://op.europa.eu/en/web/eu-vocabularies/dataset/-/resource?uri=http://publications.europa.eu/resource/dataset/nuts)

A Python-based workflow was developed to fetch Wikidata URIs corresponding to NUTS identifiers.

---

**13 August 2025:**
Geographic polygons were added using Eurostat GISCO data:

File used: **NUTS_RG_10M_2024_4326.geojson**
Source: [https://ec.europa.eu/eurostat/web/gisco/geodata/statistical-units/territorial-units-statistics](https://ec.europa.eu/eurostat/web/gisco/geodata/statistical-units/territorial-units-statistics)

This dataset corresponds to **NUTS2024**, in **GeoJSON** format, using **EPSG:4326**, and includes regional boundaries at multiple levels (NUTS0–NUTS3).

---

### Integration and Enrichment

The NUTS SKOS file (latest version, downloaded in 2024) was enriched as follows:

1. **Semantic crosslinking:** Added `owl:sameAs` links to Wikidata entities where available.
2. **Geometric enrichment:** Added `geo:asWKT` literals representing the NUTS polygons from the Eurostat GeoJSON file.

The resulting file, `nuts-skos-enriched-with-geometry.ttl`, is available at:
[https://github.com/ambrosia2024/Semantic-Layer/blob/main/Vocabulary/nuts-skos-enriched-with-geometry.ttl](https://github.com/ambrosia2024/Semantic-Layer/blob/main/Vocabulary/nuts-skos-enriched-with-geometry.ttl)

---

### Usage

The `nuts-skos-enriched-with-geometry.ttl` file is central for linking spatial semantics with geospatial computation inside the AMBROSIA demo application.

#### How the file is used

* When the app initializes, the `.ttl` file is loaded into the RDF graph via `rdflib`. Each NUTS region is represented as a `skos:Concept` enriched with a `geo:hasGeometry` property that includes the `geo:asWKT` literal.
* When a user selects a region in the interface, the application queries the graph for that NUTS concept’s WKT polygon. The retrieved geometry defines the **spatial context** for the downstream climate data request.
* This geometry is then converted to a Shapely polygon and used to derive bounding boxes or masks for extracting temperature data from NetCDF climate datasets.

#### Two ways the geometry is used

1. **Polygon-based aggregation**
   The polygon is directly applied as a mask over the climate data grid. Using rioxarray, the corresponding raster data are clipped to the polygon boundary, reprojected if necessary, and averaged across all cells within the area.

   **Pros:**

   * Produces region-level temperature summaries consistent with administrative boundaries.
   * Ideal for regional analyses or policy-relevant metrics (e.g., NUTS2 mean annual temperature).
     **Cons:**
   * Loses subregional variability.
   * Sensitive to projection and clipping artifacts near borders.

2. **Raster-based sampling**
   Instead of aggregating, the NUTS polygon is used to identify the intersecting raster cells. Each cell’s value and centroid are retained, preserving the spatial granularity of the underlying dataset.

   **Pros:**

   * Keeps detailed spatial patterns and enables high-resolution visualization.
   * Better suited for local modeling or correlation analyses with heterogeneous environmental variables.
     **Cons:**
   * Requires more memory and computation for large areas.
   * Harder to interpret at an administrative level.


