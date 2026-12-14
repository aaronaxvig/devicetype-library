# Profile Reference

Per-profile notes and the comparison with NetBox's in-box profiles. Part of the [module type profiles design](README.md).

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
- **Accelerator** — renamed and widened from GPU. PCIe interface is split
  into `pcie_generation` + `pcie_lanes`; optional properties cover memory,
  dense compute, interconnect, cooling and slots occupied.
- **Network adapter** — add-in NIC, HBA, HCA and DPU profile. `kind`
  distinguishes adapter classes; ports and speeds remain in interfaces.
  `Expansion card` remains available for other cards. See
  [Accelerators and network adapters](accelerators-and-adapters.md).

## Per-profile decisions

Decisions made while polishing individual profiles, with the bay types and
example modules that came with them. Part numbers and specs in the example
modules were written from memory and should be checked against datasheets.

### Memory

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
- Intel Optane persistent memory uses the DDR4 288-pin slot but its own DDR-T
  protocol and works only with specific Xeon generations, so it gets its own
  bay type (`Optane PMem 200`). Slots reserved for PMem list only that type.
  It is manufacturer-less like the CPU sockets, so that any board vendor's
  device can reference it.
- The old generic `DDR* DIMM` bay types were removed. Use the specific
  variant.
- Example modules (Samsung and Micron server RDIMMs and an LRDIMM) set
  `profile: Memory` and `attribute_data`. Part numbers and specs were written
  from memory and should be checked against datasheets.

### Transceiver

- `data_rate_gbps` has a minimum of 0.001 so 100 Mbps optics (`0.1`) are
  allowed. `reach_m` and the items of `wavelengths_nm` stay `number` on purpose:
  DAC lengths such as 0.5 m and LAN-WDM or DWDM wavelengths such as
  1295.56 nm and 1552.52 nm are fractional.
- Bay types cover current and legacy form factors, including fixed-mount ones
  (SFF, 1x9, 300-pin MSA). `CPAK` is Cisco-specific, so it carries a
  manufacturer (`cisco-cpak`, under `module-bay-types/Cisco/`).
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
  generic. `reach_m` and `wavelengths_nm` are kept because the interface type
  only implies them nominally.
- `wavelengths_nm` is a list, so BiDi and WDM optics record every wavelength
  they use: `[1310]` for LR or DR4 (parallel lanes share one wavelength),
  four values for LR4 or CWDM4. BiDi optics list transmit first, then
  receive, so the two halves of a pair are told apart. It is a list of
  numbers rather than an enum: CWDM, LAN-WDM and DWDM grids plus tunable
  optics make the value set too large and fractional to enumerate. NetBox
  renders a non-enum array as a comma-separated field.

### Storage drive

The profile was renamed from `Hard disk` (`module-type-profiles/storage-drive.yaml`).

- `type` (hdd/ssd/hybrid), `protocol` (sata/sas/nvme/pata/scsi/fc) and
  `size_gb` are required. Protocol is also carried by the drive's bay type for
  2.5- and 3.5-inch drives (`2.5-inch SATA`, `3.5-inch SAS`, `U.2`, …), but not
  for M.2 or EDSFF, so the attribute stays. See the
  [drive bay decision](bay-types.md#decision-drive-bay-types-are-named-after-the-drive).
- `rpm` is rejected on SSDs and `endurance_dwpd` on HDDs.
  Endurance is DWPD because the library leans toward enterprise drives.
- `interface_speed_gbps` is the nominal host link rate, not throughput.
- New bay types: 2.5-inch SATA/SAS, 3.5-inch SATA/SAS, 1.8-inch drive bay, U.2, U.3, E1.S, E1.L, E3.S, E3.L. M.2
  and mSATA bays remain under `expansion-card/`.
- Example modules: two Seagate Exos HDDs, a Samsung PM1733 NVMe SSD and a
  Samsung PM883 SATA SSD. Part numbers and specs are from memory and need
  checking against datasheets. Existing imported SSD modules were left
  without `profile`.
- Renaming leaves NetBox's shipped `Hard disk` profile untouched, so users
  have both until they delete it.

### Power supply

`input_voltage_range` is an optional array of enum values (e.g. `100-240 VAC`,
`-48 VDC`). It replaced `input_voltage_min_v`/`input_voltage_max_v`, whose
meaning differed between AC and DC and which was rarely filled in. Dual-input
modules list several values. The range was migrated only where a module's own
description or comments state it (34 modules); it was deleted from the other 20
rather than guessed. A new range means adding an enum value to the profile.
`input_current` was dropped: the range values already say VAC or VDC, so the
field was redundant.

## Comparison with NetBox's in-box profiles

NetBox ships eight profiles (`netbox/dcim/migrations/initial_data/
module_type_profiles/`). The library replaces six by name and adds five
(`Accelerator`, `Network adapter`, `Line card`, `Route processor`, and
`Storage drive`). `Accelerator` is the library's spiritual successor to NetBox's
`GPU`, and `Storage drive` to NetBox's `Hard disk`; those renamed profiles can
coexist with the shipped profiles. Because the library applies a clean break
(see [principle 3](profile-schemas.md#3-clean-break)), no key is shared as-is except where noted. "Implied" below
means the module bay type or the module's interface types already carry the
information (see principle 1).

Legend: **R** = required.

### CPU

| NetBox | Library | Note |
| --- | --- | --- |
| `architecture` (free string) | `architecture` (enum, **R**) | Enum prevents `x86_64` / `x86-64` / `amd64` variants. |
| `cores` (integer) | `core_count` (integer, **R**) | Renamed; required because a CPU module without a core count is not useful. |
| `speed` (number, GHz) | `clock_base_mhz`, `clock_turbo_mhz` (integers) | The unit lives in the key. Integer MHz is exact and avoids floats. Base and turbo are distinct values. |
| none | `thread_count`, `tdp_w` | Hyperthreading and TDP are what capacity planning actually asks for. |
| none | no socket property | Implied by the bay type (`LGA 1200`, `SP5`, ...). |

The AMD EPYC 4004 and 4005 series (all 14 AM5 models, from Wikipedia's *List of AMD Epyc processors*) are a
complete CPU family; they fit the AM5 socket on Supermicro `MBD-H13SAE-MF`.
The 4th Gen Xeon Scalable (Sapphire Rapids) family on `LGA 4677` is also complete, from Wikipedia's *Sapphire
Rapids* article, except the hyperscaler-only `C`-suffix models.

### Memory (NetBox comparison)

| NetBox | Library | Note |
| --- | --- | --- |
| `class` (enum DDR3/4/5, **R**) | none | Implied by the bay type, which also covers older generations and form factors the enum could never list. |
| `size` (integer GB, **R**) | `size_gb` (number, **R**) | Number so sub-1 GB modules can be entered (`0.512`). |
| `data_rate` (integer, MT/s) | `speed_mts` (integer) | Same unit (DDR is rated in MT/s, not MHz); renamed so the key states it. |
| `ecc` (boolean) | `ecc` (boolean) | Unchanged. Means side-band ECC; on-die ECC is inherent to DDR5 and not recorded. |
| none | `rank` (integer) | Matters for population rules and capacity. |

### Storage drive (NetBox: Hard disk)

| NetBox | Library | Note |
| --- | --- | --- |
| profile name `Hard disk` | `Storage drive` | Most drives in the library are SSDs, so "Hard disk" misleads. This is the one deliberate departure from principle 4: it means NetBox's `Hard disk` profile is not replaced and can coexist or be deleted by the user. |
| `type` (enum HD/SSD/NVME, default SSD) | `type` (enum hdd/ssd/hybrid, **R**) + `protocol` (enum sata/sas/nvme/pata/scsi/fc, **R**) | NetBox mixes the storage medium with the interface. NVMe is a protocol, not a medium. Protocol is required for every drive. The bay type implies it for 2.5- and 3.5-inch drives (`2.5-inch SATA`, `U.2`, …) but not for M.2 or EDSFF. |
| `size` (integer GB, **R**) | `size_gb` (number, **R**) | Number allows fractional capacities; decimal GB as marketed. |
| `speed` (integer, RPM) | `rpm` (integer) | Renamed for clarity. Schema rejects it on SSDs. |
| none | `interface_speed_gbps` | Nominal host link rate (6 for SATA III, 12 for SAS-3), not sustained throughput. |
| none | `endurance_dwpd` | Drive writes per day, the figure enterprise datasheets quote. TBW is not recorded: converting needs the warranty length. Schema rejects it on HDDs. |
| none | no form factor | Implied by the drive bay type (`2.5-inch SATA`, `M.2 2280 M-key`, `U.2`, `E1.S`). |

### Power supply (NetBox comparison)

| NetBox | Library | Note |
| --- | --- | --- |
| `input_current` (enum AC/DC, default AC, **R**) | none | Implied by `input_voltage_range`, whose values say VAC or VDC. Modules with no stated range carry no AC/DC attribute. |
| `input_voltage` (integer, default 120, **R**) | `input_voltage_range` (array of enum values, optional) | Nameplates give ranges (100-240 VAC), often several for dual-voltage or AC/HVDC units. A single integer cannot express them, and the 120 default is wrong for most of the world. An enum keeps values consistent and filterable. Omitted when the datasheet does not state the range. |
| `wattage` (integer) | `power_w` (integer, **R**) | Renamed to `power_w` for the unit suffix. Required: a PSU without a rating is not useful. |
| `hot_swappable` (boolean, default false) | `hot_swappable` (boolean) | Optional. NetBox's form makes a required boolean a checkbox that must be ticked, so a non-hot-swappable module could not be saved. |
| none | `efficiency_rating` (enum, 80 PLUS levels) | Optional. |

### Fan

| NetBox | Library | Note |
| --- | --- | --- |
| `rpm` (integer) | `rpm` (integer) | Same key as Storage drive. The title and description say it is the peak rated speed. |
| none | `airflow_cfm`, `hot_swappable` | The module type's own airflow direction field stays where NetBox puts it. This is volume, not direction. |

### Accelerator (NetBox: GPU)

| NetBox | Library | Note |
| --- | --- | --- |
| `interface` (enum of four PCIe strings) | `pcie_generation` (integer) + `pcie_lanes` (enum 1-32) | A fixed list of strings cannot cover PCIe 3.0 x16 or 5.0 x8. Two independent fields can. |
| `gpu` (free string) | none | Redundant with the module's model and part number. |
| `memory` (integer GB, **R**) | `memory_size_gb` (number) | Unit in key; optional to support edge accelerators without on-board memory. |
| none | `memory_type`, `memory_bandwidth_gbs`, `fp16_tflops`, `int8_tops`, `interconnect`, `tdp_w`, `cooling`, `slots_occupied` | All optional; compute figures are dense-only. |

Examples include NVIDIA H100 SXM and H100 NVL GPUs, plus Intel's Gaudi 3 PCIe
AI accelerator. Product-specific values are linked to manufacturer pages in
each module definition.

### Expansion card

| NetBox | Library | Note |
| --- | --- | --- |
| `connector_type` (free string, e.g. "PCIe x4") | `pcie_generation`, `pcie_lanes` | Split into filterable numbers. The physical slot is also carried by the bay type. |
| `bandwidth` (integer, unit unspecified) | none | Dropped: vague (bandwidth of what?) and mostly follows from PCIe generation and lanes. |
| none | `device_class` (enum: storage-controller/audio/usb/serial/fpga/other) | Classes with a dedicated profile (`network`, `hba`, `accelerator`) were removed under the clean break; nothing used them. SAS HBAs and RAID controllers are `storage-controller`. |

The profile is deliberately minimal. Specialized card classes get a dedicated
profile as they are authored (Accelerator and Network adapter so far; a
Storage controller profile is a likely next one).

Examples: Creative Sound Blaster Audigy FX (`audio`) and Syba SI-PEX40064, a
4-port SATA card (`storage-controller`).

### Network adapter

| NetBox | Library | Note |
| --- | --- | --- |
| none | `kind` (enum: nic/fc-hba/hca/dpu) | Adapter class is not reliably derivable from interface types. `fc-hba` is named so it cannot be read as a SAS HBA, which uses Expansion card (`storage-controller`). |
| none | `offloads` (enum array) | Optional; record only when verified from product documentation. |
| none | `pcie_generation`, `pcie_lanes`, `tdp_w` | Optional PCIe and power details. Port counts and speeds remain on interfaces. |

### Transceiver (NetBox comparison)

| NetBox | Library | Note |
| --- | --- | --- |
| `form_factor` (free string) | none | Implied by the bay type. |
| `phy` (free string) | none | Implied by the module's interface type. |
| `media` (free string) | `medium` (enum fiber/copper/dac/aoc) + `fiber_mode` (enum) | Enums replace free text. Both optional: usually implied by the interface type. Needed for DAC/AOC, whose interface types are generic. |
| `data_rate` (string, e.g. "10G") | `data_rate_gbps` (number) | Numeric with a unit. Optional: usually implied by the interface type. |
| `reach` (number, m) | `reach_m` (number) | Renamed to state the unit. Kept because the interface type implies only a nominal reach. |
| `connector_type` (free string, e.g. "LC/UPC") | `connector_type` (string, NetBox port-type slug) | Machine-readable and checkable against NetBox's port-type list. Optional: usually implied by the interface type. |
| none | `wavelengths_nm`, `dmi` | Only the module carries these. A `bidi` flag was dropped: BiDi interface types (`1000base-bx10-d`, `10gbase-br-u`, `40gbase-sr4-bd`, ...) already imply it. |
| no required fields | no required fields | Same in both. The library dropped its former `medium` requirement because the interface type usually implies it. |

### Library-only profiles

| Profile | Fields | Note |
| --- | --- | --- |
| Line card (**not yet reviewed**) | `switching_capacity_gbps`, `packet_lossless`, `mac_table_size`, `buffer_mb` | NetBox has no profile for chassis line cards. |
| Route processor (**not yet reviewed**) | `role`, `memory_gb`, `storage_gb`, `management_ports` | NetBox has no profile for control-plane modules. |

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
- **Name collision or coexistence.** Importing a library profile with the same
  name as a shipped profile fails with "already exists", so replace those
  profiles. Renamed profiles (`Accelerator` and `Storage drive`) can coexist
  with NetBox's `GPU` and `Hard disk` profiles.
