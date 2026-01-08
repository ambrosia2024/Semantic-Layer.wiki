## Overview

The AMBROSIA **domain vocabularies** provide controlled semantic identifiers for key biological concepts used across the project, such as **plants/crops** and **pathogens**.

Their purpose is to ensure that references to domain entities are **unambiguous, interoperable, and reusable** across data sources, models, observations, and reporting components within the AMBROSIA semantic layer.

These vocabularies are designed to be used in combination with the AMBROSIA Core Ontology, not as standalone data models.

---

## Scope and role in AMBROSIA

The domain vocabularies are used to:

- standardize references to biological entities used in dashboards, models, and observations,
- avoid free-text naming of crops, plant species, or pathogens,
- provide stable identifiers that can be reused across datasets and workflows,
- enable linking to external authoritative resources where available.

They do **not** describe biological processes, model behavior, or experimental methods.

---

## Modeling approach

The vocabularies are implemented as **SKOS concept schemes**.

Each domain entity is represented as a `skos:Concept` with:

- a stable URI,
- a preferred label (`skos:prefLabel`),
- optional alternative labels (`skos:altLabel`),
- optional definitions or scope notes,
- optional mappings to external vocabularies or databases.

This lightweight approach allows the concepts to be used consistently without imposing unnecessary ontological constraints.

---

## Integration with the semantic layer

Domain concepts from these vocabularies are typically referenced via properties such as:

- `ambdash:hasCrop`
- `ambdash:hasPathogen`
- `amobs:hasCropConcept`
- `amblink:expectsObservedProperty` or similar domain-specific links

They serve as **semantic anchors** that connect user requests, model parameters, and observation results to well-defined domain meanings.

---

## Interoperability considerations

Where possible, concepts may be aligned with or mapped to external resources, for example:

- FoodEx2
- NCBI Taxonomy
- other established plant or pathogen vocabularies

Such mappings are intended to support interoperability and data integration, not to duplicate external ontologies.

---

## Intended usage

These vocabularies are intended for:

- semantic annotation of inputs and outputs,
- consistent filtering and aggregation in dashboards,
- model input/output interpretation,
- harmonized reporting across scenarios and regions.

They are **not intended** to replace domain databases or serve as exhaustive biological taxonomies.

---

## Status

The vocabularies are **iteratively maintained** as part of the AMBROSIA semantic layer.

New concepts may be added as required by use cases, while existing identifiers are expected to remain stable to ensure long-term interoperability.
