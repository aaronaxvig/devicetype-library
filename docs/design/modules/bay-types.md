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

### Decision: PCIe bay types encode connector size and bracket height

PCIe fit has two physical dimensions: the connector (a card fits a slot of
its size or larger) and the bracket (full-height or low-profile). NetBox
matches a module to a bay when their bay type lists share any entry, which
cannot express "this size or smaller", so the lists carry it:

- Bay types are `PCIe x1`, `PCIe x4`, `PCIe x8` and `PCIe x16` (full-height
  bracket) plus `PCIe x1 LP` … `PCIe x16 LP` (low-profile bracket). There is
  no x32 type: the connector is in the spec but did not ship in practice.
- **The slot lists every connector size it accepts** at its own height. A
  full-height x16 slot lists `[PCIe x1, PCIe x4, PCIe x8, PCIe x16]`.
- **The card lists the heights it ships brackets for** at its own connector
  size. A low-profile x8 NIC shipped with both brackets lists
  `[PCIe x8, PCIe x8 LP]`; a full-height x16 GPU lists `[PCIe x16]`. A card
  without a given bracket cannot be secured in that slot, so it omits it.
- Bracket height belongs to the chassis. When the slots are on a child
  motherboard device shared by several chassis (Supermicro `MBD-H13SAE-MF`
  goes into a low-profile 2U, a 1U and a full-height tower), the board's
  slots list both the full-height and `LP` types.
- Electrical lane width (an x16 slot wired x8) does not affect fit and is not
  in the bay type; record it in the bay's name or description. Card length
  and thickness are also left out to avoid multiplying types; the
  Accelerator profile carries thickness as `slots_occupied`.

### Decision: drive bay types are named after the drive

Drive bay types name the drive's size and interface, and each drive lists
exactly one: `2.5-inch SATA`, `2.5-inch SAS`, `3.5-inch SATA`,
`3.5-inch SAS`, `U.2`, `U.3`, plus the EDSFF types (`E1.S`, `E3.S`, …).
All expansion happens on the bay: a drive has one connector and cannot know
which devices will connect it, while the device's backplane or ports are what
limit the choice.

**A drive bay lists the drive types that physically fit and that the device
can connect:**

- A **hot-swap bay** has its connector in the bay, so the backplane decides.
  A SATA-only backplane lists `[2.5-inch SATA]`; a SAS backplane lists
  `[2.5-inch SATA, 2.5-inch SAS]`; a tri-mode backplane adds `U.3` (and `U.2`
  where the platform supports it).
- A **cabled mount** has no connector; the cable can run to any port. It
  lists what the device's onboard ports and controllers connect: a board with
  only SATA ports lists `[2.5-inch SATA]`, one with a SAS controller adds
  `2.5-inch SAS`, one with SFF-8639 connectors adds `U.2`. Where storage
  controllers are build-to-order, list what the documented options support.
  If unknown, list every drive type of that size.
- Add-in HBAs are not anticipated. A user who fits one edits the bay in
  their own NetBox; the library describes the device as shipped.
- 2.5-inch drives in 3.5-inch bays need an adapter and are not listed on
  the bay; the adapter is modeled instead (below). The exception is a hot-swap bay whose
  vendor tray carries a 2.5-inch drive at the backplane connector (Supermicro
  `SYS-620BT-CHASSIS`): the tray is a sled, so the bay lists the 2.5-inch types
  it supports, such as `U.2` for NVMe, which has no 3.5-inch drive. Drive height (7, 9.5,
  15 mm) is not encoded.

The former mount-only `2.5-inch drive bay` and `3.5-inch drive bay` types
were removed: keeping them would have made every drive list both a mount type
and an interface type. `1.8-inch drive bay` and `5.25-inch drive bay` remain
mount-only, as they rarely carry a connector and hold few modeled modules.
`5.25-inch drive bay` is the internal mount for 5.25-inch hard drives
(such as the Quantum Bigfoot); front-facing 5.25-inch bays for optical and
tape drives, adapters and panels use `5.25-inch front bay`, alongside
`3.5-inch front bay` for floppy drives, card readers and panels.

**Drive sleds are not modeled as modules.** A sled carries no signal, OEM
drives are sold with their sled as one part, and nesting a sled module
between bay and drive would double every install and complicate `{module}`
naming.

**Size adapters are modeled as modules** with their own module bays, because
unlike a sled they change what fits:

- A **converter** that relocates the connector to the 3.5-inch position
  (StarTech `25SATSAS35HD`, Micro Connectors `L02-HD2535`) lists the 3.5-inch
  types its host connector carries, and its inner bay lists the 2.5-inch
  types it accepts.
- A **passive bracket** (Sabrent `BK-HDDH`) has no connector. It lists the
  3.5-inch drive types so it fits any 3.5-inch bay, and its inner bays list
  every 2.5-inch drive type, since the drive is cabled to whatever the host
  provides. NetBox will also accept a bracket in a hot-swap bay, where it
  cannot connect; that imprecision is accepted rather than adding mount-only
  types.
- A **front bay adapter** for peripherals (StarTech `BRACKETFDBK`, 3.5-inch
  to 5.25-inch) lists `5.25-inch front bay` and holds a `3.5-inch front bay`
  for floppy drives, card readers and panels.

### Decision: risers and carrier cards are modules only when they are a choice

A riser or carrier card is modeled as a module when the system offers
alternatives that change the slots, such as the Supermicro BigTwin right riser
(`RSC-P2R-6G4` with one x16 slot or `RSC-P2R-88G4` with two x8 slots) or
the `AOC-SMG3-2H8M2-B` M.2 carrier. The board connector gets a bay type
under the manufacturer (`BigTwin 2U right riser`, `BigTwin M.2 carrier`),
and the module carries the standard PCIe or M.2 bays.

A riser that is fixed, or whose part number is unknown, is not modeled: its
slots sit directly on the device (the BigTwin's cabled left riser). Board
connectors whose use is undocumented keep a description and no bay type.

### Decision: configurable drive backplanes are modules

When a server offers several front backplanes (the Dell PowerEdge R760 lists
28 storage configurations), the device has one backplane bay with a
manufacturer bay type (`R760 front backplane`), and each backplane is a module
type carrying the drive bays with the drive types it accepts. Drives install
into the backplane module. Servers with one fixed drive layout keep the drive
bays on the device.

## Compatibility and slug rules

- Bay types are the compatibility contract. A module installs into any bay
  whose `module_bay_types` overlap the module type's; NetBox enforces this on
  install, so the library does not track which modules belong in which devices.
- Bay type slugs are unique per `(manufacturer, slug)`. Manufacturer-scoped
  slugs start with the slugified manufacturer name; manufacturer-less slugs
  have no prefix. Slugs cannot contain `+` (use `sfp-plus`). A manufacturer-less
  bay type's filename is its slug; a manufacturer bay type's filename is its
  name with spaces as hyphens, like device type files.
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
