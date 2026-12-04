# Profile Schemas — Design

The profile file format and the principles behind profile schemas. Part of the [module type profiles design](../module-type-profiles-design.md).

## Profile file format

YAML wrapper with an embedded JSON Schema block. The keys (`name`,
`description`, `schema`, `comments`) are fields of NetBox's profile import
form, so a profile file can be imported into NetBox directly. The filename is
the slugified `name`.

```yaml
# module-type-profiles/transceiver.yaml
name: Transceiver
description: >
  Pluggable optical/copper transceiver modules. Library-curated schema
  (Redfish-influenced); supersedes the NetBox example profile.
schema:
  type: object
  properties:
    medium:      { type: string, enum: [fiber, copper, dac, aoc] }
    fiber_mode:  { type: string, enum: [single-mode, multimode] }
    reach_m:     { type: number, title: Maximum reach (meters) }
    wavelength_nm: { type: number }
    connector_type: { type: string }   # NetBox port-type slug (lc, mpo-12, rj-45)
    data_rate_gbps: { type: number }   # optional; nominal module capacity
    bidi: { type: boolean }
    dmi:  { type: boolean, title: DMI/DDM support }
  required: [medium]
  allOf:
    - if: { properties: { medium: { const: fiber } } }
      then: { required: [fiber_mode] }
```

## Design principles for profile schemas

### 1. No redundancy with the rest of the model

**A profile field exists only if the fact is not derivable elsewhere.**
Applied to Transceiver:

| Dropped field | Reason — encoded in |
|---|---|
| `form_factor` | The bay type *is* the form factor (`QSFP28` bay type / folder) |
| `phy` | Module type `interfaces[].type` — NetBox `InterfaceTypeChoices` are PHY standards (`100gbase-lr4`, `10gbase-sr`, `400gbase-zr`, ~140 BASE-* slugs) |
| `duplex` | Implied by the interface type |
| `data_rate_gbps` | Downgraded to **optional** — derivable from interface type slug; keep for multi-rate/breakout modules where nominal capacity isn't obvious |

| Kept field | Reason — not modeled anywhere else |
|---|---|
| `medium` / `fiber_mode` | Filterable module fact; NetBox JSON filtering can't parse interface slugs |
| `reach_m` | Nominal PHY distance is only approximate ("LR" modules exist at 10 and 20 km) |
| `wavelength_nm` | Nothing else carries it |
| `connector_type` | Optional: usually implied by the PHY (SR4 is MPO, LR is LC). Only recorded when the PHY allows several or the interface type is generic |
| `bidi`, `dmi` | Module capabilities, no other home |

Same lens applied elsewhere: **Fan**'s `airflow` is dropped (module types
already have a top-level `airflow` field); **Power supply**'s `power_w` stays
(PSU output capacity isn't modeled — `power-ports.maximum_draw` is *input*
draw). In the NetBox test build, **Memory** bay types encode type + form
factor together (e.g. `DDR4-RDIMM`), and **Storage drive** form factor rides the
drive bay type the same way — so both are dropped from those profiles. What
survives in CPU/Memory/HDD schemas is only what no other object carries:
capacities, speeds, ranks, protocols, endurance.

### 2. Redfish-influenced conventions (DMTF)

- **Units in key names**: `data_rate_gbps`, `speed_mts`, `wavelength_nm`,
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
keys alongside revised ones. No union schemas, no migration shims. The
library's existing ~67 `attribute_data` usages get rewritten in the same PR.
Profile files import into NetBox as-is; the improved schema *is* the point
of #20070. Replacing NetBox's shipped profiles is done manually by the user,
or eventually by the Device-Type-Library-Import tool.

### 4. Be inspired by NetBox's profile names

Names are not a strict rule, but where NetBox's shipped profiles make sense
the library reuses their names (`Transceiver`, `Power supply`, ...) so replacement is straightforward. Library-authored profiles use the same
style (`Line card`, `Route processor`). Module types reference a profile by
`name`.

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
