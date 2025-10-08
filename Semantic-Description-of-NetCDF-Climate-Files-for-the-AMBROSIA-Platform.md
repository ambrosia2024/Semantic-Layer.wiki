### Overview
The `ambrosia-netcdf-vocab.ttl` file defines the **semantic vocabulary** for representing NetCDF climate variables in a standardized way.

This vocabulary ensures that climate data variables can be interpreted, compared, and queried uniformly, independent of their source dataset or file naming conventions.

---

### Contents of the Vocabulary
The vocabulary provides semantic definitions for the key components found in typical CORDEX-style NetCDF climate files:

- **Variables as SKOS Concepts**  
  Each variable (e.g., `tas`, `pr`) is represented as a `skos:Concept` linked to CF Standard Names via `skos:exactMatch`.  
  It includes:
  - `nc:hasDataType` (e.g., `float`)
  - `nc:units` (linked to QUDT)
  - `nc:cell_methods` (e.g., `"time: mean"`)
  - `nc:coordinates` (e.g., `height lat lon`)

- **Dimensions & Coordinates**  
  Concepts for spatial and temporal axes:
  - `time`, `lat`, `lon`, `rlat`, `rlon`, and optionally `height`
  - Each annotated with `nc:axis`, `nc:standard_name`, and `nc:units`

- **Grid Mapping**  
  A dedicated concept for `rotated_latitude_longitude` defines pole positions and grid parameters.  
  This allows software to detect rotated coordinate systems and reproject them correctly.

- **Units and Conversions**  
  QUDT-aligned unit mappings (e.g.,  
  `"celsius"` → `unit:DEG_C`,  
  `"kg m-2 s-1"` ↔ `"mm/day"` with a multiplier of `86400`).  
  These mappings allow to normalize all variables to consistent units.

- **Vertical Context**  
  The height coordinate (e.g., 2 m above surface) is explicitly defined to distinguish near-surface variables from those on pressure levels.

---

### Usage

The `ambrosia-netcdf-vocab.ttl` is a reference vocabulary used at runtime to interpret, validate, and process NetCDF variables.

The semantic information in the vocabulary determines how the NetCDF data are read and processed:

| Semantic property | Effect in the demo |
|--------------------|-------------------|
| `nc:units` → QUDT mapping | Ensures temperature and precipitation units are interpreted and converted correctly (e.g., Kelvin → °C, kg m⁻² s⁻¹ → mm/day). |
| `nc:coordinates` | Tells which axes to read (e.g., height, lat, lon). |
| `nc:cell_methods` | Indicates how to interpret the temporal aggregation (`time: mean` → average over period). |
| `nc:grid_mapping` | If `rotated_latitude_longitude`, triggers reprojection to EPSG:4326 before spatial operations. |
| `nc:hasDataType` | Ensures correct data type handling (float precision). |

### Integration in Spatial Analysis
When used together with other vocabularies (e.g., NUTS regions, plant or hazard vocabularies):
- The semantic link between variables (from this vocabulary) and spatial regions allows to query or aggregate temperature and precipitation values by NUTS polygon or raster cell.
- The vocabulary guarantees that any variable, regardless of dataset source, carries the same meaning and can be processed consistently.

