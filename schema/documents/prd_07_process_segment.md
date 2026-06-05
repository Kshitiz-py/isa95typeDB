# PRD-07: Process Segment Information Ontology (DIN 62264-2 Section 5.5)

**Status:** Ready for implementation
**Author:** Systems Architect (grill-me session)
**Date:** 2026-06-04
**Target file:** `schema/ontology/07_process_segment_information.tql`
**Source standard:** DIN EN 62264-2:2014-06, Section 5.5 (Tables 33–43, Figure 11)

---

## 1. Scope

This PRD specifies the TypeDB schema for **Section 5.5 Process Segment Information** of DIN 62264-2. The new file `07_process_segment_information.tql` extends the existing ontology (files 02–06) with:

- The `process-segment` entity and its hierarchy
- Four parallel resource segment specification families (personnel, equipment, material, physical asset), each with specification + property entities
- The `process-segment-parameter` entity (recursively nestable)
- The `process-segment-dependency` entity (reified, links two process segments)
- All composition, nesting, hierarchy, and cross-model correspondence relations required by the standard

**Out of scope:** Operations Request, Operations Definition, Job Order (Section 6.1+) — to be added in future files when those sections are modeled.

---

## 2. Architectural Decisions (from grill-me session)

| # | Decision | Rationale |
|---|----------|-----------|
| 1 | Four separate spec entity families (Option A) | Faithful to the standard; pattern consistent with files 03–06 |
| 2 | Single "corresponds to" relation per spec type, accepting both class and instance entities | Matches standard's Table 34 "Personnel Class or Person" pattern; mirrors `tested-by-qualification-test-specification` from file 03 |
| 3 | "Corresponds to" relations originate from **property** entities, not specifications | Consistent with the granular property mapping pattern (files 03, 05) |
| 4 | `specifies-X-class` / `specifies-X-instance` relations on spec entities (Option Y from Q1) | Cross-entity relations, not string IDs — consistent with our convention |
| 5 | Reified `process-segment-dependency` entity + two relations (Option A from Q2) | Standard gives dependency its own ID; matches Figure 11 |
| 6 | `process-segment-dependency-source` = depender, `target` = dependee | Consistent with file 05's `equipment-asset-mapping` source/target convention |
| 7 | Reuse file 06's `assembly-` pattern for material segment spec: `material-segment-spec-is-assembled-from` self-referential relation (Option B from Q3) | Table 38 places `Assembly Type` and `Assembly Relationship` on the spec, not the relation |
| 8 | `Assembly Type` and `Assembly Relationship` as plain `value string` | Consistent with file 06 |
| 9 | Composition + nesting are separate relations per spec type (Option X from Q4) | Convention consistency with files 03–05; `has-` prefix reserved for composition |
| 10 | Long relation names matching existing pattern (Option i from Q4) | Self-describing; matches files 03–05 |
| 11 | `made-up-of-process-segment` for process segment hierarchy (Option A from Q5) | Matches Figure 11 label exactly; mirrors `made-up-of-equipment` and `made-up-of-physical-asset` |
| 12 | Cascade-delete: cascade to specs/params/dependencies; do NOT cascade to child segments | Same policy as `made-up-of-equipment` in file 04 |
| 13 | `Dependency Type` and `Dependency Parameter` as plain `value string` (Option A from Q6) | Convention consistency; no time attributes (faithful to standard) |
| 14 | Source = depender, Target = dependee | Consistent with file 05 |
| 15 | Reuse `has-hierarchy-scope` from file 02 (Option A from Q7) | Designed for cross-cutting scope; only `process-segment` plays `scoped-object` in this file |
| 16 | `process-segment-parameter-id` is global `@key` (Option A from Q8) | Consistent with all other instance entities |
| 17 | No placeholder for `operations-definition` (defer to future file) | TypeDB can't forward-reference; matches established cross-file pattern |
| 18 | `specifies-element-of-<model>` verb for cross-model property correspondence (Option A from Q9) | Avoids role name collision with existing `corresponds-to-X-class-property` relations |
| 19 | Four separate `has-process-segment-X-segment-specification` relations (Option from Q10) | Type safety in queries; matches standard's four parallel arrows in Figure 11 |
| 20 | `@key` ID on composition relations | Consistent with files 03–05 |
| 21 | `process-segment-operations-type` as plain `value string` (Option A from Q11) | Convention consistency; application-layer validation |

---

## 3. Entity Specifications

### 3.1 `process-segment` (Table 33)

| Attribute | Type | Notes |
|-----------|------|-------|
| `process-segment-id` | string `@key` | Unique ID within exchange scope |
| `process-segment-description` | string | Additional info |
| `process-segment-operations-type` | string | Required by standard: "Production", "Maintenance", "Quality", "Inventory", "Mixed" |
| `process-segment-duration` | string | Optional, application can use numeric type if preferred |
| `process-segment-duration-unit-of-measure` | string | Optional |

**Plays:**
- `has-hierarchy-scope:scoped-object` (extends via cross-file from file 02)
- `made-up-of-process-segment:process-segment-parent`
- `made-up-of-process-segment:process-segment-child`
- `has-process-segment-dependency-source:process-segment-dependency-source-link` (the depender)
- `has-process-segment-dependency-target:process-segment-dependency-target` (the dependee, target of the dependency)
- `has-process-segment-personnel-segment-specification:process-segment-personnel-segment-spec-owner`
- `has-process-segment-equipment-segment-specification:process-segment-equipment-segment-spec-owner`
- `has-process-segment-material-segment-specification:process-segment-material-segment-spec-owner`
- `has-process-segment-physical-asset-segment-specification:process-segment-physical-asset-segment-spec-owner`
- `has-process-segment-parameter:process-segment-parameter-owner`

### 3.2 `personnel-segment-specification` (Table 34)

| Attribute | Type |
|-----------|------|
| `personnel-segment-specification-id` | string `@key` |
| `personnel-segment-specification-description` | string |
| `personnel-segment-specification-personnel-use` | string |
| `personnel-segment-specification-quantity` | string |
| `personnel-segment-specification-quantity-unit-of-measure` | string |

**Plays:**
- `has-process-segment-personnel-segment-specification:process-segment-personnel-segment-spec-owned`
- `has-personnel-segment-specification-property:personnel-segment-specification-owner`
- `specifies-personnel-class:personnel-class-instance`
- `specifies-person:person-instance`

### 3.3 `personnel-segment-specification-property` (Table 35)

| Attribute | Type |
|-----------|------|
| `personnel-segment-specification-property-id` | string `@key` |
| `personnel-segment-specification-property-description` | string |
| `personnel-segment-specification-property-value` | string |
| `personnel-segment-specification-property-value-unit-of-measure` | string |

**Plays:**
- `has-personnel-segment-specification-property:personnel-segment-specification-property-owned`
- `has-personnel-segment-specification-sub-property:personnel-segment-specification-property-parent`
- `has-personnel-segment-specification-sub-property:personnel-segment-specification-property-child`
- `specifies-element-of-personnel-model:personnel-segment-specification-property-element`

### 3.4 `equipment-segment-specification` (Table 36)

| Attribute | Type |
|-----------|------|
| `equipment-segment-specification-id` | string `@key` |
| `equipment-segment-specification-description` | string |
| `equipment-segment-specification-equipment-use` | string |
| `equipment-segment-specification-quantity` | string |
| `equipment-segment-specification-quantity-unit-of-measure` | string |

**Plays:**
- `has-process-segment-equipment-segment-specification:process-segment-equipment-segment-spec-owned`
- `has-equipment-segment-specification-property:equipment-segment-specification-owner`
- `specifies-equipment-class:equipment-class-instance`
- `specifies-equipment:equipment-instance`

### 3.5 `equipment-segment-specification-property` (Table 37)

| Attribute | Type |
|-----------|------|
| `equipment-segment-specification-property-id` | string `@key` |
| `equipment-segment-specification-property-description` | string |
| `equipment-segment-specification-property-value` | string |
| `equipment-segment-specification-property-value-unit-of-measure` | string |

**Plays:**
- `has-equipment-segment-specification-property:equipment-segment-specification-property-owned`
- `has-equipment-segment-specification-sub-property:equipment-segment-specification-property-parent`
- `has-equipment-segment-specification-sub-property:equipment-segment-specification-property-child`
- `specifies-element-of-equipment-model:equipment-segment-specification-property-element`

### 3.6 `material-segment-specification` (Table 38)

| Attribute | Type |
|-----------|------|
| `material-segment-specification-id` | string `@key` |
| `material-segment-specification-description` | string |
| `material-segment-specification-assembly-type` | string | "Physical" or "Logical" |
| `material-segment-specification-assembly-relationship` | string | "Permanent" or "Transient" |
| `material-segment-specification-material-use` | string |
| `material-segment-specification-quantity` | string |
| `material-segment-specification-quantity-unit-of-measure` | string |

**Plays:**
- `has-process-segment-material-segment-specification:process-segment-material-segment-spec-owned`
- `has-material-segment-specification-property:material-segment-specification-owner`
- `specifies-material-class:material-class-instance`
- `specifies-material-definition:material-definition-instance`
- `material-segment-spec-is-assembled-from:material-segment-spec-parent`
- `material-segment-spec-is-assembled-from:material-segment-spec-child`

### 3.7 `material-segment-specification-property` (Table 39)

| Attribute | Type |
|-----------|------|
| `material-segment-specification-property-id` | string `@key` |
| `material-segment-specification-property-description` | string |
| `material-segment-specification-property-value` | string |
| `material-segment-specification-property-value-unit-of-measure` | string |

**Plays:**
- `has-material-segment-specification-property:material-segment-specification-property-owned`
- `has-material-segment-specification-sub-property:material-segment-specification-property-parent`
- `has-material-segment-specification-sub-property:material-segment-specification-property-child`
- `specifies-element-of-material-model:material-segment-specification-property-element`

### 3.8 `physical-asset-segment-specification` (Table 40)

| Attribute | Type |
|-----------|------|
| `physical-asset-segment-specification-id` | string `@key` |
| `physical-asset-segment-specification-description` | string |
| `physical-asset-segment-specification-physical-asset-use` | string |
| `physical-asset-segment-specification-quantity` | string |
| `physical-asset-segment-specification-quantity-unit-of-measure` | string |

**Plays:**
- `has-process-segment-physical-asset-segment-specification:process-segment-physical-asset-segment-spec-owned`
- `has-physical-asset-segment-specification-property:physical-asset-segment-specification-owner`
- `specifies-physical-asset-class:physical-asset-class-instance`
- `specifies-physical-asset:physical-asset-instance`

### 3.9 `physical-asset-segment-specification-property` (Table 41)

| Attribute | Type |
|-----------|------|
| `physical-asset-segment-specification-property-id` | string `@key` |
| `physical-asset-segment-specification-property-description` | string |
| `physical-asset-segment-specification-property-value` | string |
| `physical-asset-segment-specification-property-value-unit-of-measure` | string |

**Plays:**
- `has-physical-asset-segment-specification-property:physical-asset-segment-specification-property-owned`
- `has-physical-asset-segment-specification-sub-property:physical-asset-segment-specification-property-parent`
- `has-physical-asset-segment-specification-sub-property:physical-asset-segment-specification-property-child`
- `specifies-element-of-physical-asset-model:physical-asset-segment-specification-property-element`

### 3.10 `process-segment-parameter` (Table 42)

| Attribute | Type |
|-----------|------|
| `process-segment-parameter-id` | string `@key` |
| `process-segment-parameter-description` | string |
| `process-segment-parameter-value` | string |
| `process-segment-parameter-unit-of-measure` | string |

**Plays:**
- `has-process-segment-parameter:process-segment-parameter-owned`
- `has-process-segment-parameter-sub-parameter:process-segment-parameter-parent`
- `has-process-segment-parameter-sub-parameter:process-segment-parameter-child`

### 3.11 `process-segment-dependency` (Table 43)

| Attribute | Type |
|-----------|------|
| `process-segment-dependency-id` | string `@key` |
| `process-segment-dependency-description` | string |
| `process-segment-dependency-type` | string | Free-form: "start-after", "finish-before", etc. (application-validated) |
| `process-segment-dependency-parameter` | string | Free-form qualifier (application-validated) |

**Plays:**
- `has-process-segment-dependency-source:process-segment-dependency-source-link`
- `has-process-segment-dependency-target:process-segment-dependency-target-link`

---

## 4. Relation Specifications

### 4.1 Composition Relations (cascade-delete)

#### `has-process-segment-personnel-segment-specification`
- Roles:
  - `process-segment-personnel-segment-spec-owner` (played by `process-segment`)
  - `process-segment-personnel-segment-spec-owned` (played by `personnel-segment-specification`)
- Attributes: `has-process-segment-personnel-segment-specification-id @key`

#### `has-process-segment-equipment-segment-specification`
- Roles:
  - `process-segment-equipment-segment-spec-owner` (played by `process-segment`)
  - `process-segment-equipment-segment-spec-owned` (played by `equipment-segment-specification`)
- Attributes: `has-process-segment-equipment-segment-specification-id @key`

#### `has-process-segment-material-segment-specification`
- Roles:
  - `process-segment-material-segment-spec-owner` (played by `process-segment`)
  - `process-segment-material-segment-spec-owned` (played by `material-segment-specification`)
- Attributes: `has-process-segment-material-segment-specification-id @key`

#### `has-process-segment-physical-asset-segment-specification`
- Roles:
  - `process-segment-physical-asset-segment-spec-owner` (played by `process-segment`)
  - `process-segment-physical-asset-segment-spec-owned` (played by `physical-asset-segment-specification`)
- Attributes: `has-process-segment-physical-asset-segment-specification-id @key`

#### `has-personnel-segment-specification-property`
- Roles:
  - `personnel-segment-specification-owner` (played by `personnel-segment-specification`)
  - `personnel-segment-specification-property-owned` (played by `personnel-segment-specification-property`)
- Attributes: `has-personnel-segment-specification-property-id @key`

#### `has-equipment-segment-specification-property`
- Roles:
  - `equipment-segment-specification-owner` (played by `equipment-segment-specification`)
  - `equipment-segment-specification-property-owned` (played by `equipment-segment-specification-property`)
- Attributes: `has-equipment-segment-specification-property-id @key`

#### `has-material-segment-specification-property`
- Roles:
  - `material-segment-specification-owner` (played by `material-segment-specification`)
  - `material-segment-specification-property-owned` (played by `material-segment-specification-property`)
- Attributes: `has-material-segment-specification-property-id @key`

#### `has-physical-asset-segment-specification-property`
- Roles:
  - `physical-asset-segment-specification-owner` (played by `physical-asset-segment-specification`)
  - `physical-asset-segment-specification-property-owned` (played by `physical-asset-segment-specification-property`)
- Attributes: `has-physical-asset-segment-specification-property-id @key`

#### `has-process-segment-parameter`
- Roles:
  - `process-segment-parameter-owner` (played by `process-segment`)
  - `process-segment-parameter-owned` (played by `process-segment-parameter`)
- Attributes: `has-process-segment-parameter-id @key`

### 4.2 Nesting Relations (recursive)

#### `has-personnel-segment-specification-sub-property`
- Roles: `personnel-segment-specification-property-parent`, `personnel-segment-specification-property-child` (both played by `personnel-segment-specification-property`)
- Attributes: `has-personnel-segment-specification-sub-property-id @key`

#### `has-equipment-segment-specification-sub-property`
- Roles: `equipment-segment-specification-property-parent`, `equipment-segment-specification-property-child` (both played by `equipment-segment-specification-property`)
- Attributes: `has-equipment-segment-specification-sub-property-id @key`

#### `has-material-segment-specification-sub-property`
- Roles: `material-segment-specification-property-parent`, `material-segment-specification-property-child` (both played by `material-segment-specification-property`)
- Attributes: `has-material-segment-specification-sub-property-id @key`

#### `has-physical-asset-segment-specification-sub-property`
- Roles: `physical-asset-segment-specification-property-parent`, `physical-asset-segment-specification-property-child` (both played by `physical-asset-segment-specification-property`)
- Attributes: `has-physical-asset-segment-specification-sub-property-id @key`

#### `has-process-segment-parameter-sub-parameter`
- Roles: `process-segment-parameter-parent`, `process-segment-parameter-child` (both played by `process-segment-parameter`)
- Attributes: `has-process-segment-parameter-sub-parameter-id @key`

### 4.3 Hierarchy / Assembly Relations

#### `made-up-of-process-segment`
- Roles: `process-segment-parent`, `process-segment-child` (both played by `process-segment`)
- Attributes: `made-up-of-process-segment-id @key`
- Cascade-delete policy: **does NOT cascade to children** (children are re-parented or kept as roots)

#### `material-segment-spec-is-assembled-from`
- Roles: `material-segment-spec-parent`, `material-segment-spec-child` (both played by `material-segment-specification`)
- Attributes: `material-segment-spec-is-assembled-from-id @key`
- Note: Self-referential. `Assembly Type` and `Assembly Relationship` are on the spec entity, not this relation.

### 4.4 Process Segment Dependency Relations

#### `has-process-segment-dependency-source`
- Roles:
  - `process-segment-dependency-source` (played by `process-segment` — the depender)
  - `process-segment-dependency-source-link` (played by `process-segment-dependency`)
- Attributes: `has-process-segment-dependency-source-id @key`

#### `has-process-segment-dependency-target`
- Roles:
  - `process-segment-dependency-target` (played by `process-segment` — the dependee)
  - `process-segment-dependency-target-link` (played by `process-segment-dependency`)
- Attributes: `has-process-segment-dependency-target-id @key`

### 4.5 Cross-Model Property Correspondence Relations (spec property → resource model property)

#### `specifies-element-of-personnel-model`
- Roles:
  - `personnel-segment-specification-property-element` (played by `personnel-segment-specification-property`)
  - `personnel-model-property-element` (played by `personnel-class-property` OR `person-property` — extended in this file)
- Attributes: `specifies-element-of-personnel-model-id @key`

#### `specifies-element-of-equipment-model`
- Roles:
  - `equipment-segment-specification-property-element` (played by `equipment-segment-specification-property`)
  - `equipment-model-property-element` (played by `equipment-class-property` OR `equipment-property`)
- Attributes: `specifies-element-of-equipment-model-id @key`

#### `specifies-element-of-material-model`
- Roles:
  - `material-segment-specification-property-element` (played by `material-segment-specification-property`)
  - `material-model-property-element` (played by `material-class-property` OR `material-definition-property` OR `material-lot-property`)
- Attributes: `specifies-element-of-material-model-id @key`

#### `specifies-element-of-physical-asset-model`
- Roles:
  - `physical-asset-segment-specification-property-element` (played by `physical-asset-segment-specification-property`)
  - `physical-asset-model-property-element` (played by `physical-asset-class-property` OR `physical-asset-property`)
- Attributes: `specifies-element-of-physical-asset-model-id @key`

### 4.6 Cross-Entity Specification Relations (segment spec → resource entity)

#### `specifies-personnel-class`
- Roles:
  - `personnel-class-owner` (played by `personnel-segment-specification` — the specifier)
  - `personnel-class-instance` (played by `personnel-class` — extended in this file)
- Attributes: `specifies-personnel-class-id @key`

#### `specifies-person`
- Roles:
  - `person-owner` (played by `personnel-segment-specification` — the specifier)
  - `person-instance` (played by `person` — extended in this file)
- Attributes: `specifies-person-id @key`

#### `specifies-equipment-class`
- Roles:
  - `equipment-class-owner` (played by `equipment-segment-specification`)
  - `equipment-class-instance` (played by `equipment-class` — extended in this file)
- Attributes: `specifies-equipment-class-id @key`

#### `specifies-equipment`
- Roles:
  - `equipment-owner` (played by `equipment-segment-specification`)
  - `equipment-instance` (played by `equipment` — extended in this file)
- Attributes: `specifies-equipment-id @key`

#### `specifies-material-class`
- Roles:
  - `material-class-owner` (played by `material-segment-specification`)
  - `material-class-instance` (played by `material-class` — extended in this file)
- Attributes: `specifies-material-class-id @key`

#### `specifies-material-definition`
- Roles:
  - `material-definition-owner` (played by `material-segment-specification`)
  - `material-definition-instance` (played by `material-definition` — extended in this file)
- Attributes: `specifies-material-definition-id @key`

#### `specifies-physical-asset-class`
- Roles:
  - `physical-asset-class-owner` (played by `physical-asset-segment-specification`)
  - `physical-asset-class-instance` (played by `physical-asset-class` — extended in this file)
- Attributes: `specifies-physical-asset-class-id @key`

#### `specifies-physical-asset`
- Roles:
  - `physical-asset-owner` (played by `physical-asset-segment-specification`)
  - `physical-asset-instance` (played by `physical-asset` — extended in this file)
- Attributes: `specifies-physical-asset-id @key`

---

## 5. Cross-File Entity Extensions (9 `plays` declarations)

The new file extends the following existing entities (from files 03, 04, 05, 06) to play new roles:

```typeql
# From file 03
entity personnel-class-property,
  plays specifies-element-of-personnel-model:personnel-model-property-element;

entity person-property,
  plays specifies-element-of-personnel-model:personnel-model-property-element;

entity personnel-class,
  plays specifies-personnel-class:personnel-class-instance;

entity person,
  plays specifies-person:person-instance;

# From file 04
entity equipment-class-property,
  plays specifies-element-of-equipment-model:equipment-model-property-element;

entity equipment-property,
  plays specifies-element-of-equipment-model:equipment-model-property-element;

entity equipment-class,
  plays specifies-equipment-class:equipment-class-instance;

entity equipment,
  plays specifies-equipment:equipment-instance;

# From file 05
entity physical-asset-class-property,
  plays specifies-element-of-physical-asset-model:physical-asset-model-property-element;

entity physical-asset-property,
  plays specifies-element-of-physical-asset-model:physical-asset-model-property-element;

entity physical-asset-class,
  plays specifies-physical-asset-class:physical-asset-class-instance;

entity physical-asset,
  plays specifies-physical-asset:physical-asset-instance;

# From file 06
entity material-class-property,
  plays specifies-element-of-material-model:material-model-property-element;

entity material-definition-property,
  plays specifies-element-of-material-model:material-model-property-element;

entity material-lot-property,
  plays specifies-element-of-material-model:material-model-property-element;

entity material-class,
  plays specifies-material-class:material-class-instance;

entity material-definition,
  plays specifies-material-definition:material-definition-instance;
```

**Plus the hierarchy-scope extension on `process-segment`:**

```typeql
# From file 02 — process-segment becomes the first entity to play 'scoped-object'
entity process-segment,
  plays has-hierarchy-scope:scoped-object,
  ...;
```

---

## 6. Cascade-Delete Policy (Documented in Header)

The following entities and relations require **application-layer cascade-delete** logic:

### Cascading Deletes (from `process-segment` deletion):
1. All 4 spec types via the 4 `has-process-segment-X-segment-specification` relations
2. Spec properties (and their sub-properties recursively) via the 4 `has-X-segment-specification-property` and 4 `has-X-segment-specification-sub-property` relations
3. Process-segment-parameter entities (and their sub-parameters recursively) via `has-process-segment-parameter` and `has-process-segment-parameter-sub-parameter`
4. Process-segment-dependency entities where this segment is source OR target (via `has-process-segment-dependency-source` and `has-process-segment-dependency-target`)

### Non-Cascading Deletes (preserve children):
1. **Child process segments** (via `made-up-of-process-segment`): children are independently meaningful definitions and must be re-parented or kept as roots
2. **Material segment spec assemblies** (via `material-segment-spec-is-assembled-from`): the standard treats assemblies as a "may be made up of" relationship, not a lifecycle ownership
3. **Cross-model property correspondences** (the 4 `specifies-element-of-X-model` relations): these are associations; deleting a spec property does NOT cascade to the resource model property
4. **Cross-entity specifications** (the 8 `specifies-X-class` and `specifies-X-instance` relations): these are associations; deleting a spec does NOT cascade to the class or instance

---

## 7. Naming Convention Compliance

Per `design_decisions.md` Rule 6:
- ✅ `has-` prefix is used **exclusively** for composition (lifecycle ownership) relations
- ✅ `made-up-of-` and `is-assembled-from` are used for hierarchical/assembly relationships (no lifecycle ownership)
- ✅ `specifies-` and `specifies-element-of-` are used for cross-entity associations
- ✅ `plays has-…-dependency-source` / `target` are used for the reified dependency

---

## 8. File Load Order

This file must be loaded **after** files 02–06, in this order:

1. `02_hierarchical_scope.tql`
2. `03_personnel_information.tql`
3. `04_role_based_equipment_information.tql`
4. `05_physical_asset_information.tql`
5. `06_material_information.tql`
6. `07_process_segment_information.tql` ← **NEW**

The numeric prefix enforces this order. Loading `07_` before any of `02_`–`06_` will fail because of cross-file entity extensions.

---

## 9. Open Items / Future Work

1. **Operations Definition cross-link:** When Section 6.1 is modeled, add a relation from `process-segment-parameter` to the future `parameter-specification` entity in `operations-definition`. This is a planned future extension point.

2. **Checklist update:** The current `checklist.md` lists section 5.4 as "Process Segment Information" and section 5.5 as "Operations Definition Information." The actual standard has Material in 5.4 and Process Segment in 5.5. The checklist should be updated to align with the standard's section numbers.

3. **Equipment Level vs. Equipment Element Level documentation:** Add documentation comments to file 02 and file 04 explaining the distinction (see grill-me session Question — "Hierarchy Scope on Process Segment"). Add a new section to `design_decisions.md` documenting the difference.

4. **Visualization:** Create `schema/visualizations/06_process_segment_information.drawio` to visualize the model.

---

## 10. Validation Checklist (before commit)

- [ ] All 11 entities defined with correct attributes
- [ ] All 30 relations defined with correct roles
- [ ] All 9 cross-file `plays` extensions added
- [ ] `process-segment` plays `scoped-object` (extending file 02)
- [ ] File loads successfully in TypeDB after files 02–06
- [ ] Header comment documents cascade-delete policy
- [ ] Header comment documents file load order dependency
- [ ] No role name collisions with existing relations in files 02–06
- [ ] All attributes follow local-definition pattern (defined immediately before owning entity/relation)

---

**End of PRD-07**
