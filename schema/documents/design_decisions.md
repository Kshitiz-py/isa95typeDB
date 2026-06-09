# TypeDB Implementation Design Decisions & Findings
## IEC 62264 / ISA-95 Ontology Architecture

This document captures key design decisions, implementation details, and architectural findings for the IEC 62264 (ISA-95) TypeDB ontology.

It serves as the definitive reference for application developers, API architects, and data engineers building upon the factory graph, and forms the basis for the final architectural report.

---

# 1. Property Modeling: Granularity and Abstraction

In this implementation, properties (e.g., `person-property`, `personnel-class-property`) are modeled as distinct entities rather than simple string or value attributes directly attached to a parent entity.

## Findings & Benefits

### Granular, Independent Mapping

A Personnel Class may define expected properties such as:

- Name
- Engineering Class

A physical Person may possess those same properties, plus additional independent properties such as:

- Working Experience
- Certifications
- Department Assignment

By modeling properties as standalone entities, we can explicitly map a specific Person Property back to its corresponding Personnel Class Property through the `property-mapping` relation.

### DRY Principle Through TypeQL 3.0 Abstraction

Property structures repeat throughout the ISA-95 resource models:

- Personnel
- Equipment
- Material
- Physical Assets

To eliminate redundancy, the ontology introduces an abstract supertype:

```typeql
entity isa95-property @abstract;
```

Concrete property types inherit from this blueprint.

---

# 2. Composition and Cascading Deletes

IEC 62264 defines strict composition relationships between parent entities and their owned sub-components.

## Design Decision

Cascading deletes are enforced at the Application/API Layer.

When deleting a parent entity:

1. Query all owned sub-entities.
2. Query all ownership relations.
3. Delete child entities first.
4. Delete the parent entity.

This prevents orphaned nodes and dangling relations from remaining in the graph.

---

# 3. Role-Based Resource Cardinality and Mixed Levels

Relations such as:

- `personnel-membership`
- `equipment-membership`
- `material-membership`

are intentionally modeled as many-to-many, aligning with IEC 62264 role-based resource principles.

---

# 4. Physical Asset Constraints and Mapping

Physical assets represent actual tangible items and are conceptually constrained to membership in a single physical asset class.

Equipment and physical assets are linked via:

`equipment-asset-mapping`

which owns temporal attributes such as:

- `start-time`
- `end-time`

to preserve historical utilization records.

---

# 5. Modular Ontologies & Global Meta-Ontology

The ontology is divided into multiple TypeQL schema files.

Example:

```text
00_global_vocabulary.tql
01_common_relations.tql
02_physical_asset.tql
03_personnel_information.tql
04_role_based_equipment.tql
05_material_information.tql
```

A global meta-ontology defines common attributes and abstract identifiers once and reuses them across all domains.

---

# 6. Naming Conventions & Polymorphic Consolidation

Relations are named after ontological concepts rather than CRUD-style verbs.

Examples:

- `property-composition`
- `personnel-membership`
- `property-mapping`
- `equipment-asset-mapping`

Lifecycle semantics are documented explicitly using:

- `[COMPOSITION]`
- `[AGGREGATION]`
- `[ASSOCIATION]`

---
## 7. Global Meta-Ontology & Polymorphic Architecture

To move beyond the limitations of flat UML-to-database translations, this ontology employs a **Global Meta-Ontology** strategy using TypeDB 3.0 abstraction. This architectural shift prioritizes inference capability, schema consistency, and code reusability.

### 7.1 Global Attributes vs. Localized Attributes
* **Design Decision:** Conceptually identical metrics (e.g., `description`, `property-value`, `unit-of-measure`, `quantity`) are defined globally rather than locally within individual files.
* **Architectural Benefit:** This prevents the creation of redundant, disconnected data nodes. By using a single global `property-value` node, TypeDB inference rules can automatically perform cross-domain logic (e.g., comparing a `material-lot` quantity against an `equipment-capability` requirement) without complex string-matching or data-casting.

### 7.2 Abstract Blueprinting (ISA-95 Property Super-type)
* **Design Decision:** Instead of defining independent property entities for every domain (Personnel, Equipment, Material, Physical Asset), we utilize an `@abstract` entity: `isa95-property`.
* **Architectural Benefit:** All domain-specific properties (e.g., `person-property`, `material-definition-property`) now `sub` inherit from this blueprint. This ensures that any factory-wide change to property behavior—such as adding a `tolerance-limit` or a `validation-timestamp`—propagates to all models instantly.

### 7.3 Polymorphic Relation Consolidation
* **Design Decision:** We have abandoned 1:1 relation mappings in favor of **Polymorphic Relations**.
* **Example:** Rather than having separate `material-assembly`, `equipment-assembly`, and `physical-asset-assembly` relations, we utilize consolidated concept-based relations (e.g., `material-assembly` for BOMs/Mixtures and `equipment-assembly` for physical hierarchies).
* **Architectural Benefit:** This drastically reduces the surface area of the schema. Queries can now navigate the "part-whole" hierarchy using standardized relation types across the entire enterprise, simplifying the API layer and making the graph topology predictable for developers.

### 7.4 Load Order & Dependency Governance
* **Policy:** To maintain the integrity of the Global Meta-Ontology, files must be committed to the database in a strictly ordered sequence:
    1. `00_global_vocabulary.tql` (Global attributes, abstract super-types)
    2. `01_personnel_information.tql`
    3. `02_role_based_equipment.tql`
    4. `03_physical_asset_information.tql`
    5. `04_material_information.tql`
* **Reasoning:** Because TypeDB schemas are evaluated incrementally, the engine requires that all abstract super-types and global attributes be registered in the graph's memory before concrete entities (like `person` or `material-lot`) can inherit from them or own them.

***


## 8. Material Model Lifecycle & Instantiation Rules

The Material model is the most complex component of IEC 62264-2 due to the tight coupling between logical master data and physical inventory states.

### 8.1 The Instantiation Mandate
* **Requirement:** Every physical `material-lot` or `material-sublot` MUST be linked to a `material-definition` via the `material-instantiation` relation. 
* **Rationale:** This prevents "Orphaned Inventory"—physical assets that lack documented specifications. The API layer must reject any `material-lot` creation that lacks a valid parent `material-definition`.

### 8.2 Mutable vs. Immutable State
* **Policy:** `material-class` and `material-definition` entities are considered **Master Data** and should be treated as immutable in the graph. `material-lot` and `material-sublot` are **Transactional Data**.
* **State Management:** Attributes like `status` and `storage-location` on physical lots are highly mutable. These are modeled as direct attributes to allow for real-time tracking efficiency, rather than via the complex property-entity model used for Master Data specifications.

### 8.3 Shared Property Polymorphism
* **Policy:** Sublots and Lots utilize the exact same `material-lot-property` entity type. 
* **Semantics:** If a property entity is owned by a Lot, it represents a batch-level property (e.g., Total Batch Weight). If the same entity type is owned by a Sublot, it represents a sub-unit property (e.g., Sampled Humidity %). Use the `material-property-composition` relation to determine the ownership scope.
---
# 9. The 3-Rule Ontology Metamodel Protocol

To ensure absolute uniformity across all modules, every architectural addition must be validated against a strict, deterministic systems-engineering protocol.
                         [ Data Element Evaluation ]
                                     │
                                     ▼
             Rule 1: Does it describe an Object or a Connection?
                    ├── Connection ──► [ RICH RELATION EDGE ]
                    └── Object ──────► Default to Node Layer
                                     │
                                     ▼
             Rule 2: Is it Multi-Variable, Extensible, or Matched to Master Data?
                    ├── No  ─────────► [ PRIMITIVE ATTRIBUTE ] (Directly on Node)
                    └── Yes ─────────► Elevate to Entity Node
                                     │
                                     ▼
             Rule 3: Does it fulfill a shared structural essence/vocabulary domain?
                    └── Yes ─────────► [ SUB-TYPED ENTITY ]
                                     (sub isa95-property / unit-of-measure)

---

## Rule 1: The Structural Mapping Rule (Node vs. Edge)

Does this data point describe an independent physical/logical object, or does it express boundary conditions, temporal offsets, or behavioral rules between two discrete objects?

- If it qualifies an object → Map to an Entity Node or Attribute on an Entity Node  
- If it qualifies a connection/transition → Map to an Attribute on a Relation Edge (Rich Relation)

---

## Rule 2: The Multi-Variable Invariant Rule (Attribute vs. Entity Node)

Can this data point scale to hold multiple discrete values, independent metadata, or recursive child parameters over its lifecycle?

- NO → Model as Primitive Attribute on owner  
- YES → Elevate to standalone Property Entity Node  

---

## Rule 3: The Taxonomy Rule (When to use `sub`)

The `sub` keyword must only be used under strict inheritance conditions:

- Taxonomic Essence (Is-A): Entity matches a global blueprint  
  - e.g. `material-lot-property sub isa95-property`

- Domain Value Isolation: Vocabulary must be sandboxed or extend a measurement class  
  - e.g. `duration-unit-of-measure sub unit-of-measure`

---

# 10. Process Segment Information Model & Operational Constraints

The Process Segment model (`07_process_segment_information.tql`) serves as the operational routing engine of the ontology, formalizing step requirements and execution workflows.

---

## 10.1 Polymorphic Resource Specifications (Anchor Reduction)

A naive UML translation requires 4 separate composition relations for:

- Personnel Specifications  
- Equipment Specifications  
- Material Specifications  
- Physical Asset Specifications  

This ontology collapses them into:
segment-specification-composition

### Key Design Result

All specification types act as structural anchors using a single polymorphic relation.

Additionally:
resource-specification-mapping 
connects specification anchors to master data classes or instances.

### Impact

- Schema reduction: ~30 relations → ~7 relations
- Reduced cognitive load
- Unified traversal logic

---

## 10.2 Process Segment Operational Loops & Rich Dependency Edges

Process Segments implement two loops:

### 1. Hierarchy Loop (Assembly)

A Process Segment can be recursively assembled from smaller sub-segments. This is modeled using the segment-assembly relation.

---

### 2. Dependency Loop (Execution Constraints)

Segments follow execution ordering rules (e.g., Finish-to-Start).

Instead of reifying dependencies as entities, we model them as a **Rich Relation Edge**:

```text
relation segment-dependency
  owns relation-id @key,
  owns description,
  owns dependency-type,                   # e.g. "finish-to-start"
  owns dependency-factor,                 # primitive double
  owns dependency-factor-unit-of-measure, # sub unit-of-measure
  relates depender,
  relates dependee;

 --- 

## 10.2 Parameter Sub-parameter Recursion

A process-segment-parameter represents an operational instruction or setpoint. Because parameters frequently contain nested sub-parameters, process-segment-parameter is declared as a subtype of isa95-property. By doing so, it natively inherits the global property-nesting relation, resolving complex parameter recursion loops with zero redundant schema definitions.
---


# Summary of Key Architectural Decisions

| Area | Decision |
|--------|----------|
| Property Modeling | Properties are modeled as entities rather than direct attributes |
| Property Reuse | Implemented via abstract `isa95-property` |
| Cascading Deletes | Enforced at the application/API layer |
| Equipment Membership | Many-to-many cardinality |
| Physical Asset Membership | Single-class membership (0..1 or 1..1) |
| Equipment–Asset Link | Temporal `equipment-asset-mapping` relation |
| Ontology Organization | Modular multi-file schema architecture |
| Metadata Strategy | Global Meta-Ontology |
| Identifier Strategy | Abstract identifier hierarchy |
| Schema Loading | Foundation vocabulary must load first |
| Relation Naming | Concept-based ontology naming |
| Structural Simplification | Polymorphic relation consolidation |
| Lifecycle Control | Explicit lifecycle annotations |
