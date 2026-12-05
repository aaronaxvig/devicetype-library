# Module Bay Types — Design

How bay types relate to profiles, slug rules, and the directory layout. Part of the [module type profiles design](README.md).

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
type accepts `Accelerator` modules, `Network adapter` modules and other
expansion cards alike; an M.2 bay
type accepts storage or network modules. The NetBox UI does not group bay
types by any such taxonomy in the first place.

### Decision: no profile folders under `module-bay-types/`

`module-bay-types/` is flat: manufacturer-less bay types at the root and
proprietary ones under a manufacturer folder, matching `module-types/`.

An earlier revision grouped bay types into folders named after profiles
(`cpu/`, `transceiver/`, `power-supply/`, …) as a soft taxonomy. It was
dropped because:

- The folders read as a relationship to `module-type-profiles/` that does not
  exist, which is exactly the confusion the many-to-many model avoids.
- One folder per file cannot express many-to-many. M.2 keys sat under
  `expansion-card/` though M.2 M-key bays mostly hold drives; U.2 sat under
  `drives/` though U.2 slots also take NVMe accelerators.
- A manufacturer's bay types were scattered across profile folders (Juniper's
  four lived under `fan/`, `power-supply/`, `line-card/` and
  `route-processor/`).
- Names already group themselves when sorted (`lga-*`, `ddr4-*`, `m2-*`,
  `pcie-*`, `sxm*`, `sfp*`).

Combo cages remain expressed as multiple bay types on one module bay
(e.g. `module_bay_types: [SFP, SFP+]`).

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
│   ├── accelerator.yaml
│   ├── network-adapter.yaml
│   ├── storage-drive.yaml
│   ├── memory.yaml
│   ├── power-supply.yaml
│   ├── transceiver.yaml
│   └── <new profiles as needed>.yaml
│
├── module-bay-types/                # [<manufacturer>/]<bay-type>.yaml
│   ├── sfp.yaml                     # industry-standard: manufacturer unset, at root
│   ├── sfp-plus.yaml
│   ├── qsfp28.yaml
│   ├── pcie-x16.yaml
│   ├── sxm5.yaml
│   ├── …
│   ├── Extreme Networks/            # proprietary: manufacturer folder
│   │   ├── xn-fan-001.yaml
│   │   └── xn-pwr-800w.yaml
│   └── Juniper/
│       ├── mx304-fan.yaml
│       ├── mx304-lmic.yaml
│       ├── mx304-psu.yaml
│       └── mx304-re.yaml
│
├── module-types/                    # profile: + attribute_data (already exist)
└── device-types/                    # module-bays[].module_bay_types: [names] (unchanged)
```

There is no `Generic/` folder. Industry-standard form factors (transceiver
cages, PCIe/M.2 slots, DIMM slots) are inherently vendor-neutral, so they sit
at the root with no manufacturer.

Device types reference bay types **by name**, not path, so the reorg is
non-breaking for existing consumers.

### Manufacturer convention (devicetype-library#5035)

Proprietary slot designations carry a `manufacturer`; industry-standard ones
leave it **unset**:

```yaml
# module-bay-types/qsfp28.yaml   — no manufacturer
name: QSFP28
slug: qsfp28
description: QSFP28 pluggable transceiver form factor

# module-bay-types/Extreme Networks/xn-pwr-800w.yaml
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

### Who the manufacturer describes

A bay type's `manufacturer` describes ownership of a proprietary bay
designation; it does not describe the manufacturer of a device containing the
bay or the manufacturer of a module installed into it.

Industry-standard form factors should normally be manufacturer-less. Examples
include:

- CPU sockets and packages such as `LGA 1200`, `AM4`, `SP5`, and `BGA 1310`
- Memory slots such as DDR4 RDIMM, UDIMM, LRDIMM and SO-DIMM variants
- M.2 and PCIe slots
- Standard SFP and QSFP cages
- Standard drive bays

A Supermicro device can therefore reference a manufacturer-less `LGA 1200`
or `BGA 1310` bay type while accepting an Intel CPU module. The manufacturer
of the device, the module, and a proprietary bay designation are separate
concepts.

Proprietary bay types should carry a manufacturer, such as a vendor-specific
fan, power-supply, line-card, or route-processor bay.

## Supermicro SYS-5019A-FN5T example

`device-types/Supermicro/SYS-5019A-FN5T.yaml` is a future-oriented example
that uses detailed, reusable bay compatibility. Its module-bay `position`
values matter because NetBox substitutes `{module}` in installed module
component names with the bay position.

The current position choices include:

- CPU and DIMM board designators: `CPU1`, `DIMMA1`, `DIMMA2`, `DIMMB1`, and
  `DIMMB2`
- M.2 positions: `1` and `2`
- PCIe positions: `6` and `7`
- SATA positions: `1` and `2`

The descriptive `name` and substitution-oriented `position` may intentionally
differ.
