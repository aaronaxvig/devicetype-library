# Module Type Profiles — Design

Status: **draft / design phase** — no schema or directory changes yet.
Branch: `module-profile-reorg` (based on `extreme-pr4578-pilot`)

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

## Directory layout

```text
devicetype-library/
├── module-type-profiles/            # NEW — canonical profiles
│   ├── cpu.yaml
│   ├── expansion-card.yaml
│   ├── fan.yaml
│   ├── gpu.yaml
│   ├── hard-disk.yaml
│   ├── memory.yaml
│   ├── power-supply.yaml
│   ├── transceiver.yaml
│   └── <new profiles as needed>.yaml
│
├── module-bay-types/                # REORG: <profile>/<manufacturer>/<bay-type>.yaml
│   │                                #   folders = soft taxonomy, no schema field/validation
│   ├── transceiver/
│   │   └── Generic/{sfp,sfp-plus,sfp28,qsfp-plus,qsfp28,qsfp-dd}.yaml
│   ├── power-supply/
│   │   ├── Extreme Networks/xn-pwr-800w.yaml
│   │   └── Juniper/mx304-psu.yaml
│   ├── fan/
│   │   ├── Extreme Networks/xn-fan-001.yaml
│   │   └── Juniper/mx304-fan.yaml
│   ├── expansion-card/              # PCIe/M.2 cages serving GPU/expansion/etc.
│   │   └── Generic/{pcie-x16,m2-slot}.yaml
│   ├── line-card/                   # library-authored profile (candidate)
│   │   └── Juniper/mx304-lmic.yaml
│   └── other/                       # no obvious dominant profile
│       └── Juniper/mx304-re.yaml    #   description notes the candidate profile
│
├── module-types/                    # profile: + attribute_data (already exist)
└── device-types/                    # module-bays[].module_bay_types: [names] (unchanged)
```

Device types reference bay types **by name**, not path, so the reorg is
non-breaking for existing consumers.

### The `other/` bucket

Bay types with no obvious dominant profile — genuinely multi-purpose cages,
or classes we haven't authored a profile for yet — go in
`module-bay-types/other/`. For the latter, each entry's `description` should
state what class of module the bay accepts, making `other/` a light work
queue for new profiles (e.g. `MX304-RE` → candidate `route-processor`
profile). We deliberately do **not** create "mixed"/"unknown" profiles.

## Profile file format

YAML wrapper with an embedded JSON Schema block, mirroring NetBox's
initial-data shape so a future export script is trivial:

```yaml
# module-type-profiles/transceiver.yaml
name: Transceiver          # must match NetBox display name for shipped-8
slug: transceiver
version: 1
netbox_compatible: false   # schema diverges from the NetBox example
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
| `connector_type` | Interface type describes the *cage*, not the optic's connector (LC vs MPO-12) |
| `bidi`, `dmi` | Module capabilities, no other home |

Same lens applied elsewhere: **Fan**'s `airflow` is dropped (module types
already have a top-level `airflow` field); **Power supply**'s `wattage` stays
(PSU output capacity isn't modeled — `power-ports.maximum_draw` is *input*
draw); CPU/Memory/HDD fields have no other home, so those profiles survive
with only the enum/unit fixes below.

### 2. Redfish-influenced conventions (DMTF)

- **Units in key names**: `data_rate_gbps`, `speed_mhz`, `wavelength_nm`,
  `size_gb`, `wattage` — numbers stay bare numbers; no parsing `"400G"`.
- **Enums over free text**: NetBox's examples are all free-text strings, which
  kills grouping. Use existing vocabularies first: NetBox port-type slugs,
  the library's `airflow` choices, IEEE/MSA standard names.
- **Split conflated axes**: e.g. drive `disk_type: HD/SSD/NVME` mixes medium
  and protocol → `medium: [hdd, ssd]` + `protocol: [sata, sas, nvme]`;
  transceiver `media: "...DAC"` mixed fiber mode with construction.
- **`required` minimal but real** — enough that grouping is meaningful.

### 3. Clean break

The feature area is new enough that we do **not** accept the original NetBox
keys alongside revised ones. No union schemas, no migration shims. The
library's existing ~67 `attribute_data` usages get rewritten in the same PR.
`netbox_compatible: false` marks profiles whose schema diverges from the
upstream example; an export script can emit NetBox-shaped JSON as-is (the
improved schema *is* the point of #20070).

### 4. Keep NetBox display names

For the shipped eight, `name:` stays exactly as upstream (`Transceiver`,
`Power supply`, `Hard disk`, ...) so imports map cleanly. New library-authored
profiles use the same style (`Line card`, `Route processor`).

## Per-profile revision notes (from the redundancy + Redfish pass)

- **Transceiver** — see schema above.
- **Power supply** — `input_voltage` (int) → `input_voltage_min`/`_max`
  (nameplate ranges like 100–240 VAC are the norm); keep `input_current`
  enum, `wattage`, `hot_swappable`; optional `efficiency_rating` enum
  (80 PLUS levels).
- **Fan** — keep `rpm` (→ `rpm_max`?), add `cfm`, `hot_swappable`. No
  `airflow` (redundant).
- **CPU** — `architecture` enum (`x86-64`, `ARM-64`, ...), `slot_type`,
  `core_count`, `thread_count`, `base_speed_mhz`, `max_turbo_speed_mhz`,
  cache sizes in `_mb`, `tdp_w`.
- **Memory** — rename vague keys: `memory_type` (DDR4/DDR5/...),
  `form_factor` (DIMM/SODIMM/RDIMM/LRDIMM), `speed_mhz`, `size_gb`,
  `rank`, keep `ecc`.
- **Hard disk** — split `medium` + `protocol` + `form_factor`
  (2.5"/3.5"/M.2/U.2/E1.S/E3.S), `size_gb`, `rpm` (hdd only),
  `transfer_rate_gbps`, `endurance_tbw` (ssd only).
- **GPU** — PCIe interface split `pcie_generation` + `pcie_lanes` (pattern
  beats a small hardcoded enum), `memory_size_gb`, `memory_type`
  (HBM3/GDDR6...), `tdp_w`.
- **Expansion card** — weakest profile; a grab-bag. `bandwidth_gbps`,
  `device_class` enum, port count/speeds. Candidate follow-up: split a
  dedicated `Network interface` profile (this is what netbox#19571 actually
  wanted).

## Tooling changes (implementation phase)

| Area | Change |
|---|---|
| `schema/modulebaytype.json` | no `profile` field (folders are taxonomy only, not modeled); optionally add `color` to match NetBox's `ModuleBayType` |
| `schema/moduletypeprofile.json` | new; wired into `tests/test_configuration.py` mapping |
| `schema/moduletype.json` | delete hardcoded `profile` enum + duplicated `$defs`; profile names validated dynamically against `module-type-profiles/` |
| `tests/definitions_test.py` | glob `module-bay-types/*/*/*.y*ml` (extra depth only); `attribute_data` validated against the profile file's JSON Schema (`jsonschema` already in requirements) |
| `scripts/` | one-time move script; `fix-slugs.py` / `align-filenames-models.py` updated for the extra directory depth; `export-profiles-to-netbox.py` (YAML → NetBox initial-data JSON or REST import) |
| `README.md` / `CONTRIBUTING.md` | document profiles as first-class library objects |

## Open questions

1. **New profiles to author now**: `Line card` and `Route processor` (the
   Juniper MX304 LMIC/RE bays are the test cases); `Network interface` split
   from `Expansion card`?
2. **DAC/AOC representation**: currently `medium` enum values `fiber, copper,
   dac, aoc` — could instead be `medium: [fiber, copper]` + a separate
   construction field (stricter Redfish-style separation). Kept explicit
   above because reach semantics differ (fixed assembly length).
3. **Fan `rpm` vs `rpm_max`**: NetBox example uses `rpm`; nominal vs max
   should be decided when the schema is finalized.
