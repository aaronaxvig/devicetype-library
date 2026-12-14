# Profile Schemas — Design

The profile file format and the principles behind profile schemas. Part of the [module type profiles design](README.md).

## Profile file format

YAML wrapper with an embedded JSON Schema block. The keys (`name`,
`description`, `schema`, `comments`) are fields of NetBox's profile import
form, so a profile file can be imported into NetBox directly. The filename is
the slugified `name`.

Each field has one job:

- `description` is a one-line summary of what the profile classifies (200
  characters at most). NetBox shows it in lists next to the name, so it is a
  plain single-line string.
- `comments` holds guidance for people using the profile in NetBox, such as
  which attributes are left out and what carries that data instead. NetBox
  renders it as Markdown on the profile's page. Write it as a `>` block.
- Where a profile came from (library-authored, replaces a NetBox profile) and
  why it is shaped the way it is belong in these design docs, not in the file.

```yaml
# module-type-profiles/transceiver.yaml
name: Transceiver
description: Pluggable optical and copper transceivers.
comments: >
  Form factor and PHY are absent: the module bay type and the module's
  interface types encode them.
schema:
  type: object
  properties:
    medium: { type: string, enum: [fiber, copper, dac, aoc] }
    fiber_mode: { type: string, enum: [single-mode, multimode] }
    reach_m: { type: number, title: Maximum reach (meters) }
    wavelengths_nm: { type: array, items: { type: number } }
    connector_type: { type: string } # NetBox port-type slug (lc, lc-apc, mpo, 8p8c)
    data_rate_gbps: { type: number } # optional; nominal module capacity
    dmi: { type: boolean, title: DMI/DDM support }
  required: [medium]
  allOf:
    - if: { properties: { medium: { const: fiber } } }
      then: { required: [fiber_mode] }
```

## Design principles for profile schemas

### 1. No redundancy with the rest of the model

**A profile field exists only if the fact is not derivable elsewhere.**
Applied to Transceiver:

| Dropped field    | Reason — encoded in                                                                                                                                 |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `form_factor`    | The bay type _is_ the form factor (`QSFP28` bay type / folder)                                                                                      |
| `phy`            | Module type `interfaces[].type` — NetBox `InterfaceTypeChoices` are PHY standards (`100gbase-lr4`, `10gbase-sr`, `400gbase-zr`, ~140 BASE-\* slugs) |
| `duplex`         | Implied by the interface type                                                                                                                       |
| `data_rate_gbps` | Downgraded to **optional** — derivable from interface type slug; keep for multi-rate/breakout modules where nominal capacity isn't obvious          |

| Kept field              | Reason — not modeled anywhere else                                                                                                      |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `medium` / `fiber_mode` | Filterable module fact; NetBox JSON filtering can't parse interface slugs                                                               |
| `reach_m`               | Nominal PHY distance is only approximate ("LR" modules exist at 10 and 20 km)                                                           |
| `wavelengths_nm`        | Nothing else carries it                                                                                                                 |
| `connector_type`        | Optional: usually implied by the PHY (SR4 is MPO, LR is LC). Only recorded when the PHY allows several or the interface type is generic |
| `dmi`                   | Module capability, no other home                                                                                                        |

Same lens applied elsewhere: **Fan**'s `airflow` is dropped (module types
already have a top-level `airflow` field); **Power supply**'s `power_w` stays
(PSU output capacity isn't modeled — `power-ports.maximum_draw` is _input_
draw). In the NetBox test build, **Memory** bay types encode type + form
factor together (e.g. `DDR4-RDIMM`), and **Storage drive** form factor rides the
drive bay type the same way — so both are dropped from those profiles. What
survives in CPU/Memory/HDD schemas is only what no other object carries:
capacities, speeds, ranks, protocols, endurance.

### 2. Redfish-influenced conventions (DMTF)

- **Units in key names**: `data_rate_gbps`, `speed_mts`, `wavelengths_nm`,
  `size_gb`, `power_w` — numbers stay bare numbers; no parsing `"400G"`.
- **Enums over free text**: NetBox's examples are all free-text strings, which
  kills grouping. Use existing vocabularies first: NetBox port-type slugs,
  the library's `airflow` choices, IEEE/MSA standard names.
- **Split conflated axes**: e.g. drive `disk_type: HD/SSD/NVME` mixes medium
  and protocol → `type: [hdd, ssd]` + `protocol: [sata, sas, nvme]`;
  transceiver `media: "...DAC"` mixed fiber mode with construction.
- **`required` minimal but real** — enough that grouping is meaningful.

### 3. Clean break

The feature area is new enough that we do **not** accept the original NetBox
keys alongside revised ones. No migration affordances. The
library's existing ~67 `attribute_data` usages get rewritten in the same PR.
Profile files import into NetBox as-is; the improved schema _is_ the point
of #20070. Replacing NetBox's shipped profiles is done manually by the user,
or eventually by the Device-Type-Library-Import tool.

### 4. Be inspired by NetBox's profile names

Names are not a strict rule, but where NetBox's shipped profiles make sense
the library reuses their names (`Transceiver`, `Power supply`, ...) so replacement is straightforward. Library-authored profiles use the same
style (`Network adapter`, `Storage drive`). Module types reference a profile by
`name`.

### 5. A profile exists only for attributes worth capturing

A profile is added only where modules have attributes worth capturing and
comparing across models. It is not a classification of every module, and
many modules leave `profile` unset. Bay types say what fits where, and they
also stop the wrong module from being installed.

- **Test:** would someone compare this attribute across models when making a
  decision (capacity, power budget, optic reach, spares)? If no attribute
  passes, there is no profile.
- **Why:** a profile is cheap to add later and expensive to remove, because
  modules and NetBox instances that use it break. A profile without
  attributes is only a label.
- **Trade-off:** NetBox module types have no role field, so the profile is
  the only built-in category. Filtering NetBox for "all line cards" therefore
  relies on model names, bay types or tags instead.
- **Example:** `Line card` and `Route processor` were drafted and removed
  under this rule. See [Open items](implementation.md#open-items).
- **Edge cases:** `Fan` (only `rpm`) is kept because the library replaces
  NetBox's shipped profile by name. `Expansion card` is for PC-style add-in
  cards with PCIe attributes. Do not use it to label other cards.

## NetBox constraints on profiles

Verified against the NetBox source.

- **Import fields:** the profile import form accepts `name`, `description`,
  `schema`, `owner`, `comments`, `tags`. Profile files use `name`,
  `description`, `comments` and `schema`, so they import as-is.
- **Description limit:** profile `description` is at most 200 characters
  (enforced by `schema/moduletypeprofile.json`).
- **Name collisions:** profile `name` is unique. Importing a profile named like
  one of NetBox's shipped profiles (CPU, Fan, GPU, ...) fails with "already
  exists". Replace those manually (update by `id`) or via
  Device-Type-Library-Import.
- **Form field order:** the module type edit form sorts attribute fields
  alphabetically by property key (YAML order is ignored). The detail page
  sorts by `title`. Pick key names with that in mind (e.g. `clock_base_mhz`
  and `clock_turbo_mhz` sit together).
- **Supported property keywords:** the module type edit form builds fields
  from a fixed set of per-property keywords: `type`, `title`, `description`,
  `default`, `enum`, `minLength`, `maxLength`, `pattern`, `format`, `minimum`,
  `maximum`, `multipleOf` and `items`. Any other keyword on a property (for
  example `uniqueItems` or `exclusiveMinimum`) crashes the form with a
  `TypeError`. Schema-level keywords (`required`, `allOf`,
  `additionalProperties`) are fine. An array of enum values renders as a
  multi-select.
- **Never require a boolean.** The form renders a required boolean as a
  checkbox that must be ticked, so `false` cannot be saved. An unticked box on
  an optional boolean is stored as `false`, so "unknown" and "no" are not
  distinguishable in the UI.
- **Property types:** use scalars, enums, or arrays of enum values. Arrays of
  objects cannot be edited in the UI. Use `integer` rather than `number` for
  whole-number quantities (clocks, power).
- **Re-importing after a schema change:** existing module types keep their old
  `attribute_data` until re-imported, and fail validation if a key was
  renamed.

## Unit suffixes in attribute keys

Quantities carry their unit in the key (`_w`, `_v`, `_gb`, `_mhz`, `_mts`,
`_gbps`, `_m`, `_nm`). Counts and dimensionless values (`rank`, `core_count`,
`pcie_lanes`) have none. Power supply keys were brought in line:
`wattage` is now `power_w`.

## Profile adoption and attribute_data

Library users are encouraged to adopt the library's module type profiles in
place of NetBox's shipped examples. `attribute_data` is validated against the
profile schema when present, but is not yet required. Newly imported modules
omit `profile` and `attribute_data` until the attribute system is finalized.
As the profiles mature, `attribute_data` can become required for modules that
set `profile`.

It is expected that the Device-Type-Library Import tool will be adapted to
intelligently install these library profiles.

## Decision: CPU core flavors are not modeled

An earlier draft had an optional `core_types` array (`{flavor, count}` plus
per-flavor clocks) for hybrid CPUs. It was removed:

- NetBox builds the `attribute_data` edit form from top-level schema
  properties. An array of objects renders as a comma-split text box that
  cannot hold objects, so the UI cannot edit it, and the module type page
  shows raw dicts.
- Filtering on values inside an array of objects is expected to be weak.
- Server CPUs are almost all one core type per SKU. Hybrid designs (Intel
  P/E cores, Meteor Lake's three flavors) are mainly desktop, mobile and
  edge parts, and capacity planning uses total cores and threads.
- Flattening to `performance_core_count`-style fields would be blank on
  nearly every server CPU and grow with each new flavor.

Guideline: **profile properties should be scalars, enums, or arrays of enum
values**, since those are the shapes NetBox's UI can edit and display.
Hybrid modules note their layout in `description` (e.g. "8P + 8E"), and
`clock_base_mhz` / `clock_turbo_mhz` are the highest figures.
