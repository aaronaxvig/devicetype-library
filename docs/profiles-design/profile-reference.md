# Profile Reference

Per-profile notes and the comparison with NetBox's in-box profiles. Part of the [module type profiles design](../module-type-profiles-design.md).

## Per-profile revision notes (from the redundancy + Redfish pass)

- **Transceiver** — see the schema in [Profile schemas](profile-schemas.md#profile-file-format).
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
- **Storage drive** (was Hard disk) — split `type` + `protocol`; `form_factor` dropped (encoded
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
| `type` (enum HD/SSD/NVME, default SSD) | `type` (enum hdd/ssd/hybrid, **R**) + `protocol` (enum sata/sas/nvme/pata/scsi/fc, **R**) | NetBox mixes the storage medium with the interface. NVMe is a protocol, not a medium. Protocol is required for every drive. The bay only partly implies it: a plain 2.5-inch bay holds SATA or SAS drives, NVMe can go in M.2, U.2, etc., and `U.3` accepts all three. |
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
