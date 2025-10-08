## Purpose:
This page explains how the different RDF vocabularies, ontologies, and FSKX model descriptors interact within the AMBROSIA platform.
It also illustrates how user inputs on the web interface (crop, hazard, region, and time period) are translated into semantic queries and model executions that yield risk probability results.

## 1. System Architecture

The diagram below shows how the core RDF components — vocabularies, linking ontology, and model metadata — form a coherent semantic framework.
Each file defines a specific aspect of knowledge:

- Vocabularies: conceptual definitions for plants, hazards, climate variables, and spatial regions.
- Linking Ontology: describes how model parameters are fulfilled by semantic variables (e.g., temperature).
- Wiring and Models: connect theoretical definitions to executable predictive models.

```mermaid
flowchart TD
  %% Domain vocabularies
  PLANT["Plant/Product Vocabulary<br/>(ambrosia-plant-vocab.ttl)"]
  HAZ["Pathogen/Hazard Vocabulary<br/>(ambrosia-pathogen-vocab.ttl)"]
  NUTS["NUTS Regions + Geometry<br/>(nuts-skos-enriched-with-geometry.ttl)"]
  NETCDF["NetCDF Climate Variables<br/>(ambrosia-netcdf-vocab.ttl)"]
  LINK["Linking Ontology<br/>(ambrosia-linking.ttl)"]

  %% Models and wiring
  FSKX["FSKX Models<br/>(fskx-models.ttl)"]
  WIRE["Wiring Instances<br/>(wiring-instances.ttl)"]

  %% Core relationships
  FSKX -->|hasProduct| PLANT
  FSKX -->|hasHazard| HAZ
  FSKX -->|hasInputMapping| LINK
  LINK -->|isFulfilledBy| NETCDF
  LINK -->|usesAggregation| NUTS
  WIRE -->|connects| FSKX

  %% Output
  FSKX -->|produces| RISK["Risk Probability"]
```

This structure ensures that every model input (e.g., temperature, precipitation) and output (e.g., risk probability) is semantically traceable to standardized concepts — making results interoperable and explainable.

## 2. User Scenario: From Query to Prediction 

The following flow describes how a user — such as a farmer — interacts with the AMBROSIA web application.  
Based on the selected crop, hazard, region, and time, the system dynamically retrieves the relevant predictive model, gathers climate data via linked NetCDF semantics, and computes a risk probability.

```mermaid
sequenceDiagram
  autonumber
  participant User as Farmer (Web UI)
  participant App as AMBROSIA App
  participant KG as RDF Graph
  participant Climate as NetCDF Data
  participant Model as FSKX Model

  User->>App: Select crop, hazard, region (NUTS2), time
  App->>KG: Query models (hasProduct, hasHazard)
  KG-->>App: Return matching FSKX model + inputs
  App->>KG: Query input mapping (isFulfilledBy netcdf:tas)
  KG-->>App: Return variable semantics, units, grid mapping
  App->>KG: Get NUTS polygon (geo:asWKT)
  KG-->>App: Return polygon geometry
  App->>Climate: Request temperature field for region/time
  Climate-->>App: Return raster data
  App->>App: Aggregate by polygon (area-weighted mean)
  App->>Model: Execute model with temp input
  Model-->>App: Return risk probability
  App-->>User: Display risk probability and context
```

In this workflow, the semantic layer orchestrates the logic behind the scenes:  
- **User selections** are mapped to SKOS concepts in the vocabularies.  
- **SPARQL queries** identify compatible models and required inputs.  
- **Climate and spatial data** are extracted via the semantics in `ambrosia-netcdf-vocab.ttl` and `nuts-skos-enriched-with-geometry.ttl`.  
- **The predictive model (FSKX)** executes with harmonized inputs, returning interpretable risk probabilities.
