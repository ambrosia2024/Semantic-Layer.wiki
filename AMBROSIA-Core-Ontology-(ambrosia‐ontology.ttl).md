### Overview

The `ambrosia-ontology.ttl` file defines the **core AMBROSIA ontology** used to describe how users, places, observations, and predictive models are connected in a single, queryable semantic layer.

Its main purpose is to provide a **common semantic backbone** that allows you to:

- represent *dashboard requests* (who asked what, for which farm/region, time window, scenario),
- represent *observations* (climate, hazard, yield/impact) in a SOSA/SSN-compatible way,
- represent *predictive models* (typically FSKX/FSKXO-based) and **how their inputs/outputs map** to real variables and observed properties,
- capture supporting context like *risk level, statistics, transformations, temporal alignment, incidents,* and *mitigation measures*.

---

### Contents of the Ontology

The ontology is organized into a few practical “modules” (separate namespaces) that work together.

#### 1) Agents & Farm Entities (`ambag:`)

Defines the actors and managed entities relevant for AMBROSIA risk workflows:

- **Agents & roles**
  - `ambag:Agent` (aligned with `foaf:Agent`)
  - `ambag:Person`, `ambag:Organization`
  - domain-relevant roles like `ambag:Farmer`, `ambag:Advisor`, `ambag:PolicyMaker`, `ambag:FoodProcessor`

- **Managed spatial entities**
  - `ambag:Farm` (aligned with `sosa:FeatureOfInterest` and `geosparql:Feature`)
  - `ambag:Parcel`

- Example relations:
  - `ambag:ownsFarm`, `ambag:managesParcel`

This makes it possible to express “who is responsible for which spatial unit” in a way that is consistent with broader semantic-web standards.

---

#### 2) Dashboard Request Context (`ambdash:`)

Models what the user selects in a dashboard and how it becomes a machine-processable request:

- **Request representation**
  - `ambdash:UserRequest` (aligned with `prov:Activity`)
  - `ambdash:FarmProfile`
  - `ambdash:ScenarioSelection`
  - `ambdash:TimeSelection`

- **Key dashboard linkages**
  - `ambdash:hasFarmProfile`, `ambdash:hasScenarioSelection`, `ambdash:hasTimeSelection`
  - `ambdash:hasNUTSRegion` (links to NUTS URIs)
  - `ambdash:hasCrop`, `ambdash:hasHazardType`, `ambdash:hasPathogen`
  - `ambdash:usesClimateScenario`, `ambdash:usesModel`

- **User role vocabulary**
  - `ambdash:UserRoleScheme` with concepts like `ambdash:FarmerRole`, `ambdash:AdvisorRole`, etc.

---

#### 3) Observation Model (`amobs:`)

Uses SOSA/SSN patterns for observable results produced from data/model runs:

- **Base observation**
  - `amobs:AmbrosiaObservation` (subclass of `sosa:Observation`)

- **Observation types**
  - `amobs:ClimateObservation`
  - `amobs:HazardObservation`
  - `amobs:YieldObservation`
  - `amobs:CropInRegionContext` (context wrapper useful for regional crop-related interpretation)

- **Key relations**
  - `amobs:forRequest` (connect observation to the originating `ambdash:UserRequest`)
  - `amobs:hasFarmProfile`, `amobs:hasRegion`, `amobs:hasContext`
  - `amobs:hasCropConcept`
  - `amobs:hasQuantityResult` (links results to `qudt:QuantityValue`)

This lets you store outputs (e.g., “predicted concentration”, “illness risk”) as observations with proper provenance and numeric semantics.

---

#### 4) Model Linking & Glue Layer (`amblink:`)

This is the critical part that connects “data variables” ↔ “model parameters” ↔ “interpretable outputs”.

**Predictive models and chaining**

- `amblink:PredictiveModel`
  - described as a procedure/plan (aligned with `sosa:Procedure` and `prov:Plan`)
- `amblink:ModelLink`
  - expresses flow between models (outputs feeding inputs)

**Mappings**

- `amblink:InputMapping`
  - describes how a model *input parameter* is fulfilled by some variable/source
- `amblink:OutputMapping`
  - describes how a model *output parameter* corresponds to an observed property/unit

Key properties used in mappings include (selection):

- `amblink:hasInputMapping`, `amblink:hasOutputMapping`
- `amblink:mapsParameter` (points to a `vocab:ModelParameter`)
- `amblink:expectsUnit`, `amblink:expectsQuantityKind`, `amblink:hasOutputUnit`, `amblink:hasOutputQuantityKind`
- `amblink:preferredInputUnit`
- `amblink:requiresTransformation` (transformation concept reference)
- `amblink:temporalAlignment` and `amblink:aggregationMethod` (how to align/aggregate time steps)
- `amblink:representsStatistic` (mean, median, percentiles, etc.)
- `amblink:producesObservedProperty` / `amblink:expectsObservedProperty`

**Risk/incident concepts**

- `amblink:FoodSafetyIncident` (historical/observed events; aligned with time/provenance/feature patterns)
- `amblink:MitigationMeasure` (mitigation actions; linked via `amblink:mitigatesHazard`, etc.)
- `amblink:Endpoint`, `amblink:ExposureRoute`, `amblink:Population` (risk characterization structure)

This module is what allows you to say, precisely and machine-readably:

- which variable satisfies which model input,
- what transformation/unit handling is needed,
- and what the model output *means* (observed property, statistic, risk level).

---

#### 5) Model Parameter Vocabulary (`vocab:`)

Provides a minimal abstraction for model I/O:

- `vocab:ModelParameter`  
  “Input or output parameter of a predictive model (e.g., as defined in FSKX or other model formats).”

This is the anchor point that `amblink:mapsParameter` targets.

---

### Controlled Vocabularies Included

The ontology contains SKOS concept schemes to standardize common choices used in processing and reporting, e.g.:

- `amblink:ObservedPropertyScheme` (examples: “Predicted concentration”, “Risk of illness”, “Dose”, “Toxin concentration”, “Simulation timeline”)
- `amblink:Statistic` (Mean, Median/P50, P05, P95)
- `amblink:RiskLevel` (Low, Moderate, High, Very high)
- `amblink:AggregationMethod` (e.g., time mean, area-weighted mean)
- `amblink:EndpointScheme` (Illness, Infection)
- `amblink:ExposureRouteScheme` (e.g., Oral)
- `amblink:PopulationScheme` (e.g., General population)
- `amblink:TemporalAlignment` (e.g., daily → monthly mean)
- `ambdash:UserRoleScheme` (Farmer, Advisor, Food processor, Policy maker)

These schemes prevent “free-text drift” and make cross-dataset/model comparison possible.

---

### Usage

The `ambrosia-ontology.ttl` is intended as a **runtime reference ontology** to interpret and connect:

- dashboard selections (`ambdash:`),
- agents and spatial features (`ambag:`),
- observations/results (`amobs:`),
- models and their mappings (`amblink:`),
- and standardized reporting semantics (SKOS schemes).

At runtime, the ontology supports tasks like:

- selecting the correct predictive model(s) for a user request,
- matching available data variables to required model inputs via `InputMapping`,
- enforcing unit/quantity-kind expectations and transformation hints,
- normalizing results into `SOSA` observations with `QUDT`-typed numeric values,
- attaching standardized observed-property/statistic/risk-level semantics for reporting and querying.

---

### “Property → Effect” Cheatsheet

| Semantic property                                                  | Effect in a pipeline / demo                                                                            |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ambdash:UserRequest` (as `prov:Activity`)                         | Provides a provenance anchor for “what was requested” and links all derived results to the request.    |
| `ambdash:hasNUTSRegion`                                            | Enables spatial aggregation/joining with NUTS polygons and region-based reporting.                     |
| `ambdash:usesModel`                                                | Declares which predictive model(s) are applied for the request.                                        |
| `amblink:hasInputMapping` + `amblink:mapsParameter`                | Defines which data variable/source fulfills a given model input parameter.                             |
| `amblink:expectsUnit` / `amblink:preferredInputUnit`               | Drives unit checking and normalization (aligned with QUDT units).                                      |
| `amblink:requiresTransformation`                                   | Triggers derived-input creation (e.g., convert or compute proxy variables) in a standardized way.      |
| `amblink:temporalAlignment` + `amblink:aggregationMethod`          | Ensures time-step compatibility between input data and model expectations.                             |
| `amobs:hasQuantityResult` (`qudt:QuantityValue`)                   | Stores numeric outputs with explicit units and quantity semantics.                                     |
| `amblink:producesObservedProperty` + `amblink:representsStatistic` | Standardizes what an output means (property + statistic), enabling comparable reporting across models. |
| `amblink:RiskLevel` concepts                                       | Supports consistent risk communication and threshold-based dashboards.                                 |

---

### Integration with External Standards and Vocabularies

The ontology is designed to interoperate with common standards used in the AMBROSIA stack:

- **SOSA/SSN** for observation and procedure patterns
- **PROV-O** for provenance (requests as activities, models as plans)
- **GeoSPARQL** for spatial features
- **QUDT** for quantity values, units, and quantity kinds
- **NUTS** URIs for administrative regions
- Domain vocabularies referenced via prefixes (e.g., plant/pathogen vocabularies, NCBI Taxonomy, AGROVOC), to keep domain identifiers stable and reusable