# Current Work Notes

This document records the current development direction for the library. It is
intended to provide context for contributors and reviewers who encounter the
related uncommitted work.

## Module profiles and bay types

The `module-profile-reorg` branch is developing a more structured model for
NetBox module types. The design is documented in
[`module-type-profiles-design.md`](module-type-profiles-design.md).

The main principles are:

- Module type profiles are library-curated definitions under
  `module-type-profiles/`.
- Module bay types are organized into profile-oriented directories such as
  `cpu/`, `memory/`, `expansion-card/`, `storage-drive/`, and `transceiver/`.
- The directory structure is a soft organizational taxonomy. It does not
  impose a one-to-one relationship between a bay type and a module profile.
- A bay type may be compatible with modules from multiple profiles. For
  example, an M.2 or PCIe bay can accommodate more than one class of module.

## Manufacturer handling for bay types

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

## Bay types are the compatibility contract

A module type lists the bay types it fits, and a device type lists the bay
types each bay accepts. Any overlap is a valid install, and NetBox enforces
that overlap when a module is installed. The library does not record which
modules belong in which devices. Its job is to keep the vocabulary consistent:
every `module_bay_types` reference must resolve to a defined bay type.

## Slug conventions for bay types

- Slugs are unique per manufacturer, matching NetBox's `(manufacturer, slug)`
  constraint. A blank manufacturer is its own namespace.
- Manufacturer-scoped slugs must begin with the slugified manufacturer name
  (e.g. `juniper-mx304-fan`). The test suite enforces this.
- Manufacturer-less slugs have no prefix (e.g. `sfp-plus`, `lga-1200`).
- Slugs cannot contain `+`; spell it out. The filename is the local slug.

## Profile adoption and attribute_data

Library users are encouraged to adopt the library's module type profiles in
place of NetBox's shipped examples. `attribute_data` is validated against the
profile schema when present, but is not yet required. Newly imported modules
omit `profile` and `attribute_data` until the attribute system is finalized.
As the profiles mature, `attribute_data` can become required for modules that
set `profile`.

## Filename conventions

The repository uses different filename rules for different definition types:

- Device types use the slugified model or part number. The device slug normally
  adds the manufacturer prefix separately.
- Module types use the slugified model or part number. Note that module types do not actually have
  a `slug` field.
- Rack types use the slugified model.
- Module type profiles use their slugified `name` (profiles have no `slug`
  field).
- Module bay types use the local portion of their slug. This is the same whether the bay type
  is manufacturer-specific or not.  Manufacturer-specific ones live in their manufacturer's folder, though.
  Same as device-types.

This keeps filenames readable and consistent with device and module definitions
while retaining manufacturer-qualified slugs for uniqueness.

## NetBox constraints on profiles (verified against NetBox source)

- **Import fields:** the profile import form accepts `name`, `description`,
  `schema`, `owner`, `comments`, `tags`. Profile files use `name`,
  `description`, and `schema`, so they import as-is.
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

## Memory profile and bay types

The Memory profile (`module-type-profiles/memory.yaml`) is considered done.

- Fields: `size_gb` (required), `speed_mts`, `rank`, `ecc`.
- `size_gb` is a `number` in GB, so sub-1 GB modules of older generations can
  be entered as decimals (e.g. `0.512`) instead of awkward MB counts.
- `ecc` is a plain boolean. On-die ECC (inherent to DDR5) is not modeled, and
  side-band ECC is what `ecc: true` means.
- Memory type and form factor are not attributes. The bay type carries them,
  and electrically incompatible variants get separate bay types: UDIMM,
  RDIMM and LRDIMM for DDR2 to DDR5, plus MRDIMM, CUDIMM, CSODIMM, CAMM2 and
  LPCAMM2 where they exist. Legacy formats (SIMM, RIMM, SDRAM SO-DIMM) are
  included too: rarity is not a reason to omit a real bay type.
- The old generic `DDR* DIMM` bay types were removed. Use the specific
  variant.
- Example modules (Samsung and Micron server RDIMMs and an LRDIMM) set
  `profile: Memory` and `attribute_data`. Part numbers and specs were written
  from memory and should be checked against datasheets.

## Transceiver profile and bay types

The Transceiver profile follows the same approach as Memory.

- `data_rate_gbps` has a minimum of 0.001 so 100 Mbps optics (`0.1`) are
  allowed. `reach_m` and `wavelength_nm` stay `number` on purpose: DAC lengths
  such as 0.5 m and DWDM wavelengths such as 1552.52 nm are fractional.
- Bay types cover current and legacy form factors, including fixed-mount ones
  (SFF, 1x9, 300-pin MSA). `CPAK` is Cisco-specific, so it carries a
  manufacturer (`cisco-cpak`, under `module-bay-types/transceiver/Cisco/`).
- Every example module sets `module_bay_types`. The Cisco examples cover DAC,
  AOC, BiDi, single-mode, multimode and 100 Mbps optics. Part numbers and
  specs were written from memory and should be checked against datasheets.
- Attributes record only what the module's interface type does not imply. A
  `1000base-sx` or `10gbase-lr` interface already tells you the data rate,
  medium and fiber mode, so those are omitted from `attribute_data`. Nothing
  is required. `medium` and `data_rate_gbps` are still recorded for DAC, AOC
  and other modules with generic interface types (`10gbase-x-sfpp`,
  `100gbase-x-qsfp28`, `40gbase-x-qsfpp`). `connector_type` is also treated as
  implied (LC for SX/LR, MPO for SR4/DR4, 8P8C for BASE-T) and is recorded
  only where the PHY allows several (e.g. 100BASE-FX) or the interface type is
  generic. `reach_m` and `wavelength_nm` are kept because the interface type
  only implies them nominally.
- Known limitation: `wavelength_nm` is a single value, so BiDi and multi-lane
  optics record only one representative wavelength.

## Storage drive profile and bay types

The `Hard disk` profile is now `Storage drive` (`module-type-profiles/
storage-drive.yaml`, bay types under `module-bay-types/storage-drive/`).

- `type` (hdd/ssd/hybrid), `protocols` (multi-select of sata/sas/nvme/pata/scsi/fc) and
  `size_gb` are required. Protocol is only partly implied by the bay: a plain
  2.5-inch bay holds SATA or SAS drives (SAS backplanes take SATA too), while
  NVMe can go in M.2, U.2, etc. `U.3` bays are tri-mode and accept all three.
- `rpm` is rejected on SSDs and `endurance_dwpd` on HDDs.
  Endurance is DWPD because the library leans toward enterprise drives.
- `interface_speed_gbps` is the nominal host link rate, not throughput.
- New bay types: 1.8-inch drive bay, U.2, U.3, E1.S, E1.L, E3.S, E3.L. M.2
  and mSATA bays remain under `expansion-card/`.
- Example modules: two Seagate Exos HDDs, a Samsung PM1733 NVMe SSD and a
  Samsung PM883 SATA SSD. Part numbers and specs are from memory and need
  checking against datasheets. Existing imported SSD modules were left
  without `profile`.
- Renaming leaves NetBox's shipped `Hard disk` profile untouched, so users
  have both until they delete it.

## Unit suffixes in attribute keys

Quantities carry their unit in the key (`_w`, `_v`, `_gb`, `_mhz`, `_mts`,
`_gbps`, `_m`, `_nm`). Counts and dimensionless values (`rank`, `core_count`,
`pcie_lanes`) have none. Power supply keys were brought in line:
`wattage` is now `power_w`.

## Power supply input voltage

`input_voltage_range` is an optional array of enum values (e.g. `100-240 VAC`,
`-48 VDC`). It replaced `input_voltage_min_v`/`input_voltage_max_v`, whose
meaning differed between AC and DC and which was rarely filled in. Dual-input
modules list several values. The range was migrated only where a module's own
description or comments state it (34 modules); it was deleted from the other 20
rather than guessed. A new range means adding an enum value to the profile.
`input_current` was dropped: the range values already say VAC or VDC, so the
field was redundant.

## Testing notes

- `tests/definitions_test.py` only checks files that differ from upstream
  `master` (committed) or are staged. Untracked or unstaged edits are skipped,
  so `git add` new files before running `pytest`.
- Scraped reference data (e.g. Wikipedia CPU pages) is cached under the
  git-ignored `.idea/` folder.

## Open items

- Review other profiles for `number` fields that should be `integer`
  (`gpu.yaml` `tdp_w`, `transceiver.yaml` `wavelength_nm` and `reach_m`, and
  the `memory_gb`/`storage_gb` fields). Keep `number` for genuinely
  fractional fields. `memory.yaml` is done: `speed_mts` is an integer and
  `size_gb` stays `number` on purpose (see Memory profile below).
- Decide when `attribute_data` becomes required for modules that set
  `profile`.
- Open design question: split a `Network interface` profile from
  `Expansion card`.
- Supermicro `{module}` position uniqueness checks are deferred.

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

