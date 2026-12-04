# Module Type Profiles — Design

Status: **pilot implemented** on branch `module-profile-reorg` (based on
`extreme-pr4578-pilot`). The directory reorg, profile files, and clean-break
data migration are committed and `pytest tests/definitions_test.py` passes.
See "Implementation status" at the end for what landed and what remains.

## Background

NetBox 4.3 introduced `ModuleTypeProfile`: a JSON-Schema-backed classification
attached to `ModuleType` via a `profile` foreign key plus a free-form
`attribute_data` object. NetBox ships eight *example* profiles as initial data
(`netbox/dcim/migrations/initial_data/module_type_profiles/`):

| Profile        | File               |
|----------------|--------------------|
| CPU            | `cpu.json`         |
| Expansion card | `expansion_card.json` |
| Fan            | `fan.json`         |
| GPU            | `gpu.json`         |
| Hard disk      | `hard_disk.json`   |
| Memory         | `memory.json`      |
| Power supply   | `power_supply.json` |
| Transceiver    | `transceiver.json` |

Upstream position (netbox-community/netbox#20070, Jeremy Stretch):

> The profiles we ship with NetBox are solely intended to provide examples;
> they are not meant to serve as a canonical reference in any respect. The
> device type library would be a more suitable home for these.

This document sketches the devicetype-library stepping into that role:

1. A new `module-type-profiles/` directory holding **canonical, library-curated
   profiles** as first-class objects.
2. Reorganizing `module-bay-types/` **by profile**, so bay compatibility and
   module classification share one vocabulary.
3. Replacing the hardcoded profile enum and duplicated `$defs` in
   `schema/moduletype.json` with **dynamic validation against the profile
   files themselves**.

## Relationship model

```mermaid
erDiagram
    DeviceType ||--o{ ModuleBayTemplate : "module-bays"
    ModuleBayTemplate }o--o{ ModuleBayType : "module_bay_types (by name)"
    ModuleType }o--o{ ModuleBayType : "module_bay_types (by name)"
    ModuleType }o--|| ModuleTypeProfile : "profile + attribute_data (NetBox)"
    ModuleBayType }o..o{ ModuleTypeProfile : "folder taxonomy only (not modeled)"
```

NetBox's `ModuleBayType` model (name/slug/manufacturer/color) has **no profile
link**, and the library deliberately does not invent a hard one either:
the bay-type ↔ profile relationship is **many-to-many**. A `PCIe x16` bay
type accepts `GPU` modules and `Expansion card` modules alike; an M.2 bay
type accepts storage or network modules. The NetBox UI does not group bay
types by any such taxonomy in the first place.

Therefore the profile directories under `module-bay-types/` are a **soft,
human-facing organizational taxonomy only** — they carry no schema field and
no validation rules:

- Each bay type file lives in the directory of its **dominant/obvious**
  profile (transceiver cages → `transceiver/`, PSU cages → `power-supply/`);
  genuinely multi-purpose bay types (`pcie-x16`, `m2-slot`) go wherever
  maintainers find most legible, or `other/`.
- Placement is never cross-checked against module-type `profile:`
  declarations. A `profile: GPU` module may reference bay types from any
  folder.
- Combo cages remain expressed as multiple bay types on one module bay
  (e.g. `module_bay_types: [SFP, SFP+]`), which works regardless of
  folder taxonomy.

## Compatibility and slug rules

- Bay types are the compatibility contract. A module installs into any bay
  whose `module_bay_types` overlap the module type's; NetBox enforces this on
  install, so the library does not track which modules belong in which devices.
- Bay type slugs are unique per `(manufacturer, slug)`. Manufacturer-scoped
  slugs start with the slugified manufacturer name; manufacturer-less slugs
  have no prefix. Slugs cannot contain `+` (use `sfp-plus`), and the filename
  is the local slug.
- Profile adoption by library users is intended. `attribute_data` stays
  optional for now and can become required as profiles mature.

## Directory layout

```text
devicetype-library/
├── module-type-profiles/            # NEW — canonical profiles
│   ├── cpu.yaml
│   ├── expansion-card.yaml
│   ├── fan.yaml
│   ├── gpu.yaml
│   ├── storage-drive.yaml
│   ├── memory.yaml
│   ├── power-supply.yaml
│   ├── transceiver.yaml
│   └── <new profiles as needed>.yaml
│
├── module-bay-types/                # REORG: <profile>/[<manufacturer>/]<bay-type>.yaml
│   │                                #   soft taxonomy, no schema field/validation
│   │                                #   YAML at a profile root = manufacturer unset
│   ├── transceiver/                 # industry-standard cages: all manufacturer-less
│   │   ├── sfp.yaml
│   │   ├── sfp-plus.yaml
│   │   ├── sfp28.yaml
│   │   ├── qsfp-plus.yaml
│   │   ├── qsfp28.yaml
│   │   └── qsfp-dd.yaml
│   ├── expansion-card/              # PCIe/M.2 serving GPU/expansion/etc.
│   │   ├── pcie-x16.yaml
│   │   └── m2-slot.yaml
│   ├── power-supply/                # vendor-proprietary: manufacturer subdirs
│   │   ├── Extreme Networks/xn-pwr-800w.yaml
│   │   └── Juniper/mx304-psu.yaml
│   ├── fan/
│   │   ├── Extreme Networks/xn-fan-001.yaml
│   │   └── Juniper/mx304-fan.yaml
│   ├── line-card/                   # library-authored profile (candidate)
│   │   └── Juniper/mx304-lmic.yaml
│   └── other/                       # no obvious dominant profile
│       └── Juniper/mx304-re.yaml    #   description notes the candidate profile
│
├── module-types/                    # profile: + attribute_data (already exist)
└── device-types/                    # module-bays[].module_bay_types: [names] (unchanged)
```

Each profile directory holds **both** manufacturer subdirectories and
manufacturer-less YAML files at its own root — there is no `Generic/`
subdirectory. Industry-standard form factors (transceiver cages, PCIe/M.2
slots, DIMM slots) are inherently vendor-neutral, so they belong at the
profile root rather than duplicated under a `Generic/` folder.

Device types reference bay types **by name**, not path, so the reorg is
non-breaking for existing consumers.

### Manufacturer convention (devicetype-library#5035)

Proprietary slot designations carry a `manufacturer`; industry-standard ones
leave it **unset**:

```yaml
# module-bay-types/transceiver/qsfp28.yaml   — no manufacturer
name: QSFP28
slug: qsfp28
description: QSFP28 pluggable transceiver form factor

# module-bay-types/power-supply/Extreme Networks/xn-pwr-800w.yaml
name: XN-PWR-800W
slug: xn-pwr-800w
manufacturer: Extreme Networks
description: Extreme 7520 800W PSU bay
```

Why blank rather than `Generic`, per #5035:

- NetBox documents the field as *"An optional manufacturer associated with
  this bay type. Useful when a vendor uses proprietary slot designations."*
- The **first-party UI importer** resolves `module_bay_types: [SFP, SFP+]` by
  searching the device type's manufacturer, then **blank** — it never falls
  back to a `Generic` manufacturer, so bay types filed under `Generic` are
  unresolvable when pasting YAML directly.
- `module_bay_types: [Generic SFP]` does **not** work as a way to force it.
- The third-party Device-Type-Library-Import tool currently rewrites
  unmatched bay types to a `Generic` manufacturer, which diverges from
  first-party behavior; blank is the convention tools should converge on.

Consequences to handle during implementation:

- `schema/modulebaytype.json`: `manufacturer` becomes **optional** (dropped
  from `required`).
- **Slugs lose the manufacturer prefix** when no manufacturer is set
  (`generic-qsfp28` → `qsfp28`), which also relaxes the CONTRIBUTING.md slug
  rule for this object type. Slug-uniqueness checks must account for
  NetBox's `(manufacturer, slug)` constraint being null-friendly.
- `tests/definitions_test.py`: bay-type resolution changes from
  "manufacturer **or Generic**" to "manufacturer **or blank**".

### The `other/` bucket

Bay types with no obvious dominant profile — genuinely multi-purpose cages,
or classes we haven't authored a profile for yet — go in
`module-bay-types/other/`. For the latter, each entry's `description` should
state what class of module the bay accepts, making `other/` a light work
queue for new profiles (e.g. `MX304-RE` → candidate `route-processor`
profile). We deliberately do **not** create "mixed"/"unknown" profiles.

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
  and protocol → `type: [hdd, ssd]` + `protocols: [sata, sas, nvme]`;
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

## Per-profile revision notes (from the redundancy + Redfish pass)

- **Transceiver** — see schema above.
- **Power supply** — `input_voltage` (int) → `input_voltage_range` (enum array)
  (nameplate ranges like 100–240 VAC are the norm); drop `input_current`
  enum, `power_w`, `hot_swappable`; optional `efficiency_rating` enum
  (80 PLUS levels).
- **Fan** — keep `rpm`, add `cfm`, `hot_swappable`. No
  `airflow` (redundant).
- **CPU** — `architecture` enum (`x86-64`, `ARM-64`, ...) and `core_count`
  are required; optional `thread_count`, `clock_base_mhz`,
  `clock_turbo_mhz`, `tdp_w`. No `slot_type` (the bay type encodes it) and no
  cache sizes.
- **Memory** — `memory_type` and `form_factor` dropped: the bay type
  encodes them (e.g. `DDR4-RDIMM`, `DDR5-SODIMM`); keep `speed_mts`,
  `size_gb`, `rank`, `ecc`.
- **Storage drive** (was Hard disk) — split `type` + `protocols`; `form_factor` dropped (encoded
  by the drive bay type, e.g. `2.5in`/`m.2`/`u.2` — pending confirmation
  against the NetBox test build), `size_gb`, `rpm` (hdd only),
  `transfer_rate_gbps`, `endurance_dwpd` (ssd only).
- **GPU** — PCIe interface split `pcie_generation` + `pcie_lanes` (pattern
  beats a small hardcoded enum), `memory_size_gb`, `memory_type`
  (HBM3/GDDR6...), `tdp_w`.
- **Expansion card** — weakest profile; a grab-bag. `bandwidth_gbps`,
  `device_class` enum, port count/speeds. Candidate follow-up: split a
  dedicated `Network interface` profile (this is what netbox#19571 actually
  wanted).

## Comparison with NetBox's in-box profiles

NetBox ships eight profiles (`netbox/dcim/migrations/initial_data/
module_type_profiles/`). The library replaces all eight and adds two
(`Line card`, `Route processor`). Because the library applies a clean break
(see principle 3), no key is shared as-is except where noted. "Implied" below
means the module bay type or the module's interface types already carry the
information (see principle 1).

Legend: **R** = required.

### CPU

| NetBox | Library | Note |
|---|---|---|
| `architecture` (free string) | `architecture` (enum, **R**) | Enum prevents `x86_64` / `x86-64` / `amd64` variants. |
| `cores` (integer) | `core_count` (integer, **R**) | Renamed; required because a CPU module without a core count is not useful. |
| `speed` (number, GHz) | `clock_base_mhz`, `clock_turbo_mhz` (integers) | The unit lives in the key. Integer MHz is exact and avoids floats. Base and turbo are distinct values. |
| none | `thread_count`, `tdp_w` | Hyperthreading and TDP are what capacity planning actually asks for. |
| none | no socket property | Implied by the bay type (`LGA 1200`, `SP5`, ...). |

### Memory

| NetBox | Library | Note |
|---|---|---|
| `class` (enum DDR3/4/5, **R**) | none | Implied by the bay type, which also covers older generations and form factors the enum could never list. |
| `size` (integer GB, **R**) | `size_gb` (number, **R**) | Number so sub-1 GB modules can be entered (`0.512`). |
| `data_rate` (integer, MT/s) | `speed_mts` (integer) | Same unit (DDR is rated in MT/s, not MHz); renamed so the key states it. |
| `ecc` (boolean) | `ecc` (boolean) | Unchanged. Means side-band ECC; on-die ECC is inherent to DDR5 and not recorded. |
| none | `rank` (integer) | Matters for population rules and capacity. |

### Storage drive (NetBox: Hard disk)

| NetBox | Library | Note |
|---|---|---|
| profile name `Hard disk` | `Storage drive` | Most drives in the library are SSDs, so "Hard disk" misleads. This is the one deliberate departure from principle 4: it means NetBox's `Hard disk` profile is not replaced and can coexist or be deleted by the user. |
| `type` (enum HD/SSD/NVME, default SSD) | `type` (enum hdd/ssd/hybrid, **R**) + `protocols` (array of enum sata/sas/nvme/pata/scsi/fc, **R**) | NetBox mixes the storage medium with the interface. NVMe is a protocol, not a medium. Protocol is required for every drive. The bay only partly implies it: a plain 2.5-inch bay holds SATA or SAS drives, NVMe can go in M.2, U.2, etc., and `U.3` accepts all three. |
| `size` (integer GB, **R**) | `size_gb` (number, **R**) | Number allows fractional capacities; decimal GB as marketed. |
| `speed` (integer, RPM) | `rpm` (integer) | Renamed for clarity. Schema rejects it on SSDs. |
| none | `interface_speed_gbps` | Nominal host link rate (6 for SATA III, 12 for SAS-3), not sustained throughput. |
| none | `endurance_dwpd` | Drive writes per day, the figure enterprise datasheets quote. TBW is not recorded: converting needs the warranty length. Schema rejects it on HDDs. |
| none | no form factor | Implied by the drive bay type (`2.5-inch drive bay`, `M.2 2280 M-key`, `U.2`, `E1.S`). |

### Power supply

| NetBox | Library | Note |
|---|---|---|
| `input_current` (enum AC/DC, default AC, **R**) | none | Implied by `input_voltage_range`, whose values say VAC or VDC. Modules with no stated range carry no AC/DC attribute. |
| `input_voltage` (integer, default 120, **R**) | `input_voltage_range` (array of enum values, optional) | Nameplates give ranges (100-240 VAC), often several for dual-voltage or AC/HVDC units. A single integer cannot express them, and the 120 default is wrong for most of the world. An enum keeps values consistent and filterable. Omitted when the datasheet does not state the range. |
| `wattage` (integer) | `power_w` (integer, **R**) | Renamed to `power_w` for the unit suffix. Required: a PSU without a rating is not useful. |
| `hot_swappable` (boolean, default false) | `hot_swappable` (boolean) | Optional. NetBox's form makes a required boolean a checkbox that must be ticked, so a non-hot-swappable module could not be saved. |
| none | `efficiency_rating` (enum, 80 PLUS levels) | Optional. |

### Fan

| NetBox | Library | Note |
|---|---|---|
| `rpm` (integer) | `rpm` (integer) | Same key as Storage drive. The title and description say it is the peak rated speed. |
| none | `airflow_cfm`, `hot_swappable` | The module type's own airflow direction field stays where NetBox puts it. This is volume, not direction. |

### GPU

| NetBox | Library | Note |
|---|---|---|
| `interface` (enum of four PCIe strings) | `pcie_generation` (integer) + `pcie_lanes` (enum 1-32) | A fixed list of strings cannot cover PCIe 3.0 x16 or 5.0 x8. Two independent fields can. |
| `gpu` (free string) | none | Redundant with the module's model and part number. |
| `memory` (integer GB, **R**) | `memory_size_gb` (number, **R**) | Unit in key. |
| none | `memory_type`, `tdp_w` | HBM3 vs GDDR6 matters more than size alone. |

### Expansion card

| NetBox | Library | Note |
|---|---|---|
| `connector_type` (free string, e.g. "PCIe x4") | `pcie_generation`, `pcie_lanes` | Split into filterable numbers. The physical slot is also carried by the bay type. |
| `bandwidth` (integer, unit unspecified) | `bandwidth_gbps` (number) | Unit stated in key. |
| none | `device_class` (enum) | Distinguishes NIC, HBA, FPGA, accelerator, etc. This profile remains the weakest. A separate Network interface profile is an open item. |

### Transceiver

| NetBox | Library | Note |
|---|---|---|
| `form_factor` (free string) | none | Implied by the bay type. |
| `phy` (free string) | none | Implied by the module's interface type. |
| `media` (free string) | `medium` (enum fiber/copper/dac/aoc) + `fiber_mode` (enum) | Enums replace free text. Both optional: usually implied by the interface type. Needed for DAC/AOC, whose interface types are generic. |
| `data_rate` (string, e.g. "10G") | `data_rate_gbps` (number) | Numeric with a unit. Optional: usually implied by the interface type. |
| `reach` (number, m) | `reach_m` (number) | Renamed to state the unit. Kept because the interface type implies only a nominal reach. |
| `connector_type` (free string, e.g. "LC/UPC") | `connector_type` (string, NetBox port-type slug) | Machine-readable and checkable against NetBox's port-type list. Optional: usually implied by the interface type. |
| none | `wavelength_nm`, `bidi`, `dmi` | Only the module carries these. |
| no required fields | no required fields | Same in both. The library dropped its former `medium` requirement because the interface type usually implies it. |

### Library-only profiles

| Profile | Fields | Note |
|---|---|---|
| Line card | `switching_capacity_gbps`, `packet_lossless`, `mac_table_size`, `buffer_mb` | NetBox has no profile for chassis line cards. |
| Route processor | `role`, `memory_gb`, `storage_gb`, `management_ports` | NetBox has no profile for control-plane modules. |

### Cross-cutting differences

- **Units in keys.** NetBox leaves units to the `description` text; the
  library puts them in the key (`_mhz`, `_gb`, `_w`, `_gbps`, `_m`, `_nm`).
- **Enums over free text** wherever the value set is small and closed.
- **No redundancy.** A property is dropped if the bay type, interface type,
  model or part number already carries it.
- **No defaults.** NetBox sets defaults (`SSD`, `AC`, `120`, `DDR5`); the
  library leaves data absent rather than guessed.
- **`additionalProperties: false`** on every library profile, so a typo
  in `attribute_data` fails validation. NetBox's shipped schemas do not
  restrict extra keys.
- **Replacement, not coexistence.** Profile names are unique in NetBox, so
  importing a library profile with the same name as a shipped one fails with
  "already exists". The shipped profile must be replaced.

## Tooling changes (implementation phase)

| Area | Change |
|---|---|
| `schema/modulebaytype.json` | no `profile` field (folders are taxonomy only, not modeled); `manufacturer` moved out of `required` (blank = industry-standard, per #5035); optionally add `color` to match NetBox's `ModuleBayType` |
| `schema/moduletypeprofile.json` | new; wired into `tests/test_configuration.py` mapping |
| `schema/moduletype.json` | delete hardcoded `profile` enum + duplicated `$defs`; profile names validated dynamically against `module-type-profiles/` |
| `tests/definitions_test.py` | glob `module-bay-types/**/*.y*ml` (profile root files + one subdir level); bay-type reference resolution changed from "manufacturer or Generic" to "manufacturer or blank"; `attribute_data` validated against the profile file's JSON Schema (`jsonschema` already in requirements) |
| `scripts/` | one-time move script (reorg + strip `manufacturer: Generic`, reslug); `fix-slugs.py` / `align-filenames-models.py` updated for the extra directory depth and optional manufacturer (no profile export script: NetBox imports the YAML directly) |
| `README.md` / `CONTRIBUTING.md` | document profiles as first-class library objects |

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

## Open questions

1. **`Network interface` profile**: still split from `Expansion card`? The
   35 remaining `Expansion card` modules are mostly Lenovo NICs/Raids with no
   `attribute_data`; a dedicated profile would give them somewhere to put
   structured data.
2. **DAC/AOC representation**: `medium` enum is `fiber, copper, dac, aoc`.
   Could go stricter (Redfish-style) with `medium: [fiber, copper]` + a
   separate construction field. Kept explicit for now because reach
   semantics differ (fixed assembly length).
3. **Storage drive / Memory form factor**: confirmed dropped from both profiles —
   the module bay type encodes them (drive bay = `2.5in`/`m.2`/`u.2`; memory
   bay = `DDR4-RDIMM` etc.). Revisit against the home NetBox test build notes
   if the bay-type modeling differs.

## Implementation status (pilot, committed)

Landed on `module-profile-reorg` as commit `b99b99798` (tests green:
96 passed, 2 skipped).

### `module-type-profiles/` — 10 files created

`cpu`, `expansion-card`, `fan`, `gpu`, `line-card`, `memory`,
`power-supply`, `route-processor`, `storage-drive`, `transceiver`. Seven keep
NetBox display names; `Line card`, `Route processor` and `Storage drive` are
library-authored or renamed. All
schemas set `additionalProperties: false` (enforces the clean break —
old keys like `media`, `phy`, `form_factor`, `connector_type` on
transceivers fail validation).

Decisions baked into the schemas (beyond the design above):

- **Fan**: `rpm` kept (peak rated; title and description say so). Briefly renamed `rpm_max`, then reverted to match Storage drive.
- **Power supply**: `input_voltage` → optional `input_voltage_range` (enum
  array). An earlier revision used `input_voltage_max_v` plus an optional
  `input_voltage_min_v`; it was dropped because the value meant different
  things for AC and DC and was rarely filled in.
- **CPU**: dropped `slot_type` (bay type encodes it) and `l3_cache_mb`;
  no per-core-flavor modeling (see "CPU core flavors" below).
- **Memory / Storage drive**: dropped `memory_type`/`form_factor` and
  `form_factor` respectively (both encoded by bay type, per test build).
- **GPU**: PCIe split into `pcie_generation` + `pcie_lanes`.

### `module-bay-types/` — reorganized by profile

```text
fan/Extreme Networks/xn-fan-001.yaml
fan/Juniper/mx304-fan.yaml
line-card/Juniper/mx304-lmic.yaml        (was Juniper/, → Line card profile)
power-supply/Extreme Networks/xn-pwr-800w.yaml
power-supply/Juniper/mx304-psu.yaml
route-processor/Juniper/mx304-re.yaml    (was Juniper/, → Route processor profile)
transceiver/{sfp,sfp+,sfp28,qsfp+,qsfp28,qsfp-dd}.yaml   (manufacturer-less, at root)
```

- The six transceiver cages lost `manufacturer: Generic` and their
  `generic-` slug prefix (now `sfp`, `sfp-plus`, …). Filenames equal the
  slug (`sfp-plus.yaml`), since NetBox slugs cannot contain `+`.
- No `other/` folder was needed — every current bay type had a home (LMIC and
  RE drove the two new profiles).

### Schemas

- `schema/modulebaytype.json`: `manufacturer` removed from `required`.
- `schema/moduletypeprofile.json`: new (validates the profile files).
- `schema/moduletype.json`: hardcoded `profile` enum, the duplicated `$defs`,
  and the `if/then` block all deleted; `profile` is now a plain string.

### Tests (`tests/definitions_test.py`, `tests/test_configuration.py`)

- `module-type-profiles` added to the `SCHEMAS` map.
- Definition globbing handles bay types at both depths and profiles flat.
- Bay-type registry now keys on `(manufacturer or None, name)`; reference
  resolution checks the device/module manufacturer **or blank** (not Generic).
- New module-side validation: `profile` must resolve to a profile file, and
  `attribute_data` validates against that profile's embedded JSON Schema;
  `attribute_data` without a `profile` fails.
- Fixed a latent substring-match bug in the upstream-diff collector: added
  `_in_schema_dir()` so `module-type-profiles` no longer matches
  `docs/module-type-profiles-design.md`, plus `os.path.exists` guards so
  rename/delete artifacts in the diff don't produce phantom files.

### Data migration (clean break)

- **52 PSU** files: `input_voltage` → `input_voltage_range` where the module
  itself states it (34 files); removed from the other 20; stale `input_voltage`
  comment sentences removed.
- **3 Fan** files: `rpm` unchanged.
- **5 Cisco transceivers**: `media/phy/data_rate/form_factor` →
  `medium/fiber_mode/reach_m/wavelength_nm/connector_type` (NetBox port-type
  slugs: `lc-upc`, `8p8c`, `mpo`).
- **4 Extreme transceivers**: added `attribute_data` (previously profile-only).
- **2 Nvidia Quadros**: `Expansion card` → `GPU` with structured fields.
- **2 Broadcom NICs** + **3 RuggedCom media modules**: `Expansion card`
  `connector_type` free-text → `device_class: network` (+ PCIe fields for
  Broadcom; RuggedCom dropped the port-count string, interfaces carry it).
- **1 orphan** (`Juniper/EX4500-PWR1-AC-FB.yml`): added the missing
  `profile: Power supply`.

### Not done (next session / home)

- `scripts/` tooling: the one-time move script (done by hand here),
  `fix-slugs.py` / `align-filenames-models.py` depth updates.
- `README.md` / `CONTRIBUTING.md` prose for profiles as first-class objects,
  the blank-manufacturer bay-type rule, and the relaxed slug rule for
  manufacturer-less bay types.
- Decide open questions 1–3.
- Consider whether the ~1,800 profile-less module types should be backfilled
  (large, separate effort; the pilot only touches files that already had
  profiles or the Extreme/Juniper test cases).
