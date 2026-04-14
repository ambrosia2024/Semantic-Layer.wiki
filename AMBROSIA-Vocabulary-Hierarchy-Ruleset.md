## Purpose

This page documents the rules used to build and maintain the AMBROSIA plant and hazard vocabularies as user-oriented SKOS hierarchies. The hierarchies are designed for platform dropdown navigation, not as deep academic or purely taxonomic classifications.

The goal is to keep the vocabularies intuitive for users while ensuring that newly added concepts can later be integrated in a consistent and reproducible way by following the same ruleset.

The structural SKOS basis for this approach is the use of:
- `skos:ConceptScheme`
- `skos:hasTopConcept` / `skos:topConceptOf`
- direct `skos:broader` / `skos:narrower` relations

## General modeling principles

The hierarchy is intentionally **user-oriented**. This means concepts are grouped in a way that supports practical browsing in a dropdown, rather than reproducing a full scientific classification.

For plants, the hierarchy starts from practical crop groups such as:
- cereals
- fruits
- vegetables
- nuts
- seed crops

For hazards, it starts from:
- biological hazards
- mycotoxins

This follows general grouping logic found in crop classification and food safety contexts, while adapting it to the AMBROSIA platform use case.

The hierarchy follows a **predefined ruleset**. New concepts should not be inserted ad hoc. Instead, they should be assigned according to the same rules that were used to build the current structure. This is important so that later extensions remain consistent with the existing vocabulary and do not drift into mixed or arbitrary classification patterns.

The rules below were derived from:
- SKOS modeling constraints
- crop and food grouping approaches
- food safety and mycotoxin grouping logic
- taxonomic references where organism nesting was useful

## Core SKOS rules

### 1. Use direct hierarchy only

`skos:broader` and `skos:narrower` must always represent **immediate** parent-child relations only.

Do not skip levels.

If `Sweet Cherry` is under `Cherry`, and `Cherry` is under `Stone Fruits`, then `Sweet Cherry` must **not** also point directly to `Stone Fruits`.

### 2. Prefer one parent

Each concept should normally have exactly **one direct parent**.

Polyhierarchy should be avoided unless there is a very strong reason. This keeps the hierarchy easier to maintain and more predictable for dropdown use.

### 3. Distinguish grouping nodes from user-selectable nodes

Some concepts exist mainly to structure the hierarchy, while others are meant to be selected by users in the UI. This is captured with `amb:isSelectable`.

A concept may be:
- a grouping node only
- a selectable concept only
- both

For example, a generic concept like `Cherry` may still be useful as a selectable user-facing concept while also acting as the parent of `Sweet Cherry` and `Sour Cherry`.

### 4. Do not mix incompatible grouping logics on the same level

Sibling concepts under one parent should follow the same logic.

Do not mix taxonomy, commodity type, symptoms, regulations, and user convenience arbitrarily on the same level. A grouping level should have one clear principle.

### 5. Keep extension predictable

When adding new concepts, do not create new intermediate groups unless they are stable, reusable, and clearly improve navigation.

A new grouping node should be introduced only if it is likely to be useful for more than one concept or for future extensions.

---

## Plant vocabulary rules

### High-level grouping logic

Plant concepts are grouped first into practical crop-oriented schemes:
- `cereal`
- `fruit`
- `vegetable`
- `nuts`
- `seed-crops`

### Principle for plant grouping

The plant hierarchy should reflect how a user would most naturally search for a crop in the platform.

It should therefore not start with very high biological abstractions such as angiosperms or botanical families. Instead, it should start with practical crop groups and then narrow into subgroups and specific crops.

### Example

- `Fruit`
  - `Stone Fruits`
    - `Cherry`
      - `Sweet Cherry`
      - `Sour Cherry`

- `Cereal`
  - `Wheat`
    - `Soft Wheat`
    - `Durum Wheat`
    - `Spelt`

### Rules for new plant concepts

#### If the new concept is a cereal

Place it under `cereal`.

If it belongs to an already established subgroup such as `Wheat`, place it under that subgroup. If not, add it directly under `Cereal` unless a new reusable subgroup is clearly justified.

#### If the new concept is a fruit

Check whether it belongs to an existing practical subgroup such as:
- `Stone Fruits`
- `Pome Fruits`
- `Citrus Fruits`
- `Berry and Small Fruits`
- `Melons`
- `Tropical and Subtropical Fruits`

Use these user-oriented groupings instead of deeper botanical structure where possible.

#### If the new concept is a vegetable

Try to place it under an existing practical vegetable subgroup such as:
- `Root Vegetables`
- `Leafy Vegetables`
- `Bulb Vegetables`
- `Brassica Head/Stem/Flower Vegetables`
- `Cucurbit Vegetables`
- `Fruiting Vegetables`
- `Legume Vegetables and Pulses`

#### If the new concept is a nut

Place it under `nuts`, directly or under an existing nut grouping if such a grouping already exists.

#### If the new concept is a seed-related crop

Place it under `seed-crops` if it is currently modeled as part of the seed-oriented branch.

Do not arbitrarily move such concepts into other crop branches unless the ruleset is intentionally revised.

### What to avoid in the plant vocabulary

- Do not classify primarily by deep taxonomy.
- Do not mix edible products and whole crops arbitrarily.
- Do not create one-off grouping nodes for only a single concept unless there is a strong extension rationale.
- Do not place a concept under a group just because the names look similar.

---

## Hazard vocabulary rules

### High-level grouping logic

Hazards are first split into:
- `biological-hazards`
- `mycotoxins`

This reflects a deliberate distinction between organism-based hazards and toxin molecules.

### Biological hazards

Biological hazards are grouped into practical hazard classes such as:
- `Bacterial Hazards`
- `Viral Hazards`
- `Parasitic Hazards`
- `Toxigenic Fungi`

Within these groups, organism nesting can follow useful taxonomic structure where that helps users.

For example, `Salmonella` may act as a generic selectable concept, with `Salmonella enterica` under it, and then more specific concepts such as `Salmonella Enteritidis` beneath that.

### Mycotoxins

Mycotoxins are grouped by **toxin family**, not by the fungus that produces them.

Typical family nodes include:
- `Aflatoxins`
- `Ochratoxins`
- `Trichothecenes`
- `Fumonisins`
- `Zearalenones`
- `Alternaria Toxins`
- `Ergot Alkaloids`
- `Other Mycotoxins`

### Example

- `Biological Hazards`
  - `Bacterial Hazards`
    - `Salmonella`
      - `Salmonella enterica`
        - `Salmonella Enteritidis`
        - `Salmonella Typhimurium`

- `Mycotoxins`
  - `Aflatoxins`
    - `Aflatoxin B1`
    - `Aflatoxin B2`

### Rules for new hazard concepts

#### If the new concept is a bacterium, virus, parasite, or fungus

Place it under `biological-hazards`, then under the appropriate hazard class.

Use genus-level or species-level grouping only where it improves navigation and is likely to be reused.

#### If the new concept is a toxigenic fungus

Place it under `toxigenic-fungi`, not under `mycotoxins`.

#### If the new concept is a mycotoxin

Place it under `mycotoxins`, then under the appropriate toxin family.

Do not place it under the producing organism.

#### If the concept could be represented either as a generic group or as a specific subtype

Prefer the level that is most useful for users in the dropdown.

Generic concepts such as `Salmonella` or `Fusarium` may remain selectable if they are meaningful for users.

### What to avoid in the hazard vocabulary

- Do not mix fungi and mycotoxins in one hierarchy branch.
- Do not use one undifferentiated bucket such as `Pathogen` for all biological hazards.
- Do not over-deepen the taxonomy where it does not help dropdown navigation.
- Do not create family-level nodes unless they are stable and useful for future extension.

---

## Data entry workflow for new concepts

When adding a new concept to the CSV:

1. Determine whether it belongs to the plant vocabulary or the hazard vocabulary.
2. Determine the correct top-level scheme.
3. Identify the most specific existing parent that fits the ruleset.
4. Add the concept with:
   - a stable local `id`
   - a `prefLabel`
   - optional `altLabels`
   - the correct `scheme`
   - the correct `broader_id`
   - `is_selectable` set appropriately
5. Preserve external mapping columns and URIs if they are available.
6. Do not add additional helper columns or transformation metadata to the master CSV.

---

## Validation checklist

Before accepting a new concept:

- Does it have exactly one direct parent?
- Does the parent belong to the right scheme?
- Does the grouping level follow the same logic as its siblings?
- Is the concept user-oriented enough for dropdown navigation?
- Is `amb:isSelectable` set intentionally?
- If a new intermediate group was introduced, is it reusable and justified?
- Does the concept avoid mixing incompatible semantics, such as organism vs toxin?

---

## Reference basis

The ruleset and hierarchy ideas were derived from the following sources and adapted to the AMBROSIA use case:

- [W3C SKOS Reference](https://www.w3.org/TR/skos-reference/)
- [FAO crop classification guidance](https://www.fao.org/4/x9892e/X9892e06.htm)
- [FAO International Classification of Crops (PDF)](https://www.fao.org/fileadmin/templates/ess/documents/world_census_of_agriculture/appendix3_r7.pdf)
- [NCBI Taxonomy: Salmonella enterica](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=28901&mode=info)
- [NCBI Taxonomy: Salmonella (genus)](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=590&mode=Info)

---

## Maintenance note

This ruleset is intended to make future vocabulary extension reproducible.

If a new concept does not fit the current structure cleanly, the first step should be to check whether it can be placed under an existing parent according to these rules.

Only if that fails should the hierarchy itself be revised.

Any revision to the ruleset should be documented explicitly so that later additions remain consistent.