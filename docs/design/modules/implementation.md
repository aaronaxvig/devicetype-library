# Implementation Notes

Tooling changes, open questions and what landed in the pilot. Part of the [module type profiles design](README.md).

## Tooling changes (implementation phase)

| Area | Change |
| --- | --- |
| `schema/modulebaytype.json` | no `profile` field (folders are taxonomy only, not modeled); `manufacturer` moved out of `required` (blank = industry-standard, per #5035); optionally add `color` to match NetBox's `ModuleBayType` |
| `schema/moduletypeprofile.json` | new; wired into `tests/test_configuration.py` mapping |
| `schema/moduletype.json` | delete hardcoded `profile` enum + duplicated `$defs`; profile names validated dynamically against `module-type-profiles/` |
| `tests/definitions_test.py` | glob `module-bay-types/*.y*ml` and `module-bay-types/*/*.y*ml` (root files + manufacturer folders); bay-type reference resolution changed from "manufacturer or Generic" to "manufacturer or blank"; `attribute_data` validated against the profile file's JSON Schema (`jsonschema` already in requirements) |
| `scripts/` | one-time move script (reorg + strip `manufacturer: Generic`, reslug); `fix-slugs.py` / `align-filenames-models.py` updated for the extra directory depth and optional manufacturer (no profile export script: NetBox imports the YAML directly) |
| `README.md` / `CONTRIBUTING.md` | document profiles as first-class library objects |

## Open questions

1. **`Network adapter` and `Accelerator` profiles**: implemented with the
   module migrations and verified SXM bay types. See
   [Accelerators and network adapters](accelerators-and-adapters.md) for
   remaining bay-name checks and open design decisions.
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

### `module-type-profiles/` — 9 files present

`accelerator`, `cpu`, `expansion-card`, `fan`, `memory`,
`network-adapter`, `power-supply`, `storage-drive`, `transceiver`. Six keep
NetBox display names; `Accelerator`, `Network adapter` and `Storage drive` are
library-authored or renamed. All
schemas set `additionalProperties: false` (enforces the clean break —
old keys like `media`, `phy`, `form_factor`, `connector_type` on
transceivers fail validation).

Decisions baked into the schemas (beyond the design in [Profile schemas](profile-schemas.md)):

- **Fan**: `rpm` kept (peak rated; title and description say so). Briefly renamed `rpm_max`, then reverted to match Storage drive.
- **Power supply**: `input_voltage` → optional `input_voltage_range` (enum
  array). An earlier revision used `input_voltage_max_v` plus an optional
  `input_voltage_min_v`; it was dropped because the value meant different
  things for AC and DC and was rarely filled in.
- **CPU**: dropped `slot_type` (bay type encodes it) and `l3_cache_mb`;
  no per-core-flavor modeling (see [Decision: CPU core flavors](profile-schemas.md#decision-cpu-core-flavors-are-not-modeled)).
- **Memory / Storage drive**: dropped `memory_type`/`form_factor` and
  `form_factor` respectively (both encoded by bay type, per test build).
- **Accelerator**: PCIe split into `pcie_generation` + `pcie_lanes`; expanded
  for memory, compute, interconnect and cooling properties.
- **`number` vs `integer`**: `tdp_w` and `memory_bandwidth_gbs` are
  `integer`. `wavelength_nm` became `wavelengths_nm`, a list of numbers, so
  fractional WDM wavelengths fit. `reach_m` stays `number` for short DACs,
  and `size_gb`, `slots_occupied`, compute figures, speeds and
  `endurance_dwpd` stay `number` because they are genuinely fractional.
  `airflow_cfm` (Fan) stays `number` too: fan datasheets often give
  fractional CFM.

### `module-bay-types/` — flat, manufacturer folders for proprietary bays

Industry-standard bay types sit at the root with no manufacturer; proprietary
ones (Cisco, Dell, Extreme Networks, Juniper, OpenSprinkler, Panduit) sit under
a manufacturer folder. The pilot first grouped them into profile folders; that
was dropped (see [the decision](bay-types.md#decision-no-profile-folders-under-module-bay-types)).
The tests check that a root file has no `manufacturer` and that a manufacturer
folder matches the file's `manufacturer`.

- The six transceiver cages lost `manufacturer: Generic` and their
  `generic-` slug prefix (now `sfp`, `sfp-plus`, …). Filenames equal the
  slug (`sfp-plus.yaml`), since NetBox slugs cannot contain `+`.
- `sTRX4.yaml` and `sWRX8.yaml` were renamed to `strx4.yaml` and `swrx8.yaml`
  to match their slugs.
- Manufacturer-less SXM through SXM5 accelerator bay types were added;
  SXM6, OAM and MXM remain unverified and are not included.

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
  `docs/design/modules/README.md`, plus `os.path.exists` guards so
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
- **2 Nvidia Quadros**: `GPU` → `Accelerator`, retaining their existing data.
- **30 Lenovo adapters** + **2 Broadcom NICs**: `Expansion card` →
  `Network adapter`; added `kind`, retained Broadcom PCIe fields.
- **3 RuggedCom line modules**: `Expansion card` removed; no profile set and
  `attribute_data` dropped.
- **1 orphan** (`Juniper/EX4500-PWR1-AC-FB.yml`): added the missing
  `profile: Power supply`.

### Not done (next session / home)

- `scripts/` tooling: the one-time move script (done by hand here),
  `fix-slugs.py` / `align-filenames-models.py` depth updates.
- `README.md` / `CONTRIBUTING.md` prose for profiles as first-class objects,
  the blank-manufacturer bay-type rule, and the relaxed slug rule for
  manufacturer-less bay types.
- Decide open question 2 (DAC/AOC representation). Questions 1 and 3 are settled.
- Consider whether the ~1,800 profile-less module types should be backfilled
  (large, separate effort; the pilot only touches files that already had
  profiles or the Extreme/Juniper test cases).

## Testing notes

- `tests/definitions_test.py` only checks files that differ from upstream
  `master` (committed) or are staged. Untracked or unstaged edits are skipped,
  so `git add` new files before running `pytest`.
- Scraped reference data (e.g. Wikipedia CPU pages) is cached under the
  git-ignored `.idea/` folder.

## NetBox import test

Tested against a NetBox 4.7.5 instance (the maintainer's home instance) through the REST API.

- **All 11 profiles import**, and the schemas match the library files exactly.
- **Rename in place works.** `PATCH` on the shipped `GPU` profile with the `Accelerator` name and schema renames it
  and keeps its ID. Likewise `Hard disk` became `Storage drive` and `SFP transceiver` became `Transceiver`. An
  importer should look up the shipped profile by its old name and send the update by ID.
- **Validation is enforced on module types.** An unknown key (`additionalProperties: false`), a bad enum value, a
  non-integer for an `integer` field (`tdp_w: 12.5`) and a bad array item are all rejected with a 400. The valid
  library examples (Quadro P400, H100 NVL and SXM, Lenovo 00MM860) are accepted.
- **API field name:** NetBox calls the module type data `attributes`. The library YAML uses `attribute_data`, so an
  importer must map one to the other.
- **Updating a profile does not revalidate existing module types.** Existing modules keep their old data and fail
  only when next edited. Check them against the new schema before updating a profile.
- **Replacing `attributes` merges, not replaces.** `PATCH` and `PUT` deep-merge into the stored data, and a `null`
  value does not remove a key, so stale keys remain and fail validation under `additionalProperties: false`. To
  replace the data, first `PATCH` `{profile: null, attributes: null}`, then set the new profile and attributes.
- **Migrated data:** four existing module types used keys from the old shipped schemas (`size`, `class`,
  `data_rate`, `wavelength: '1310nm'`) and were rewritten to the library keys. The old data is the reason an
  importer needs a migration step for existing instances.

## Open items

- Line card and route processor profiles: drafted and removed, because no
  fields of value were identified. Trying them on Cisco Catalyst 9400 and
  ASR 9000 modules found that centralized line cards carry no data of their
  own, that forwarding figures (buffer, MAC table, routes) describe the whole
  system and belong in a spec database, and that `role` and
  `management_ports` do not belong in a profile. Bay types are probably the
  better way to say what fits in these chassis slots; Cisco has none yet.
- Write the importer tool (profile rename by ID, `attribute_data` → `attributes`, module data replacement).
- Decide when `attribute_data` becomes required for modules that set
  `profile`.
- Confirm the Blackwell SXM socket name, and verify `OAM` and `MXM` before
  adding those bay types. See
  [Accelerators and network adapters](accelerators-and-adapters.md).
- Supermicro `{module}` position uniqueness checks are deferred.
