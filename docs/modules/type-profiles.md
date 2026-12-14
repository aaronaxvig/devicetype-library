# Module Type Profiles

A profile classifies a module and defines the attributes it can carry. Set `profile` on a module type to a profile's
name, and put its data under `attribute_data`. The data is validated against the profile's schema, and unknown keys are
rejected.

The profiles live in `module-type-profiles/` as YAML files that import into NetBox directly. Profile names are unique in
NetBox, so importing one with the same name as a shipped profile (such as `CPU` or `Fan`) fails with "already exists".
To replace a shipped profile in place, add an `id:` field with the existing profile's NetBox ID to the YAML before
importing. NetBox then updates that profile instead of creating a new one. This also works for the renamed profiles:
import `Accelerator` with the `id` of the shipped `GPU` profile and it is renamed in place, keeping any modules that
already use it. `Storage drive` (NetBox: `Hard disk`) works the same way. Profile IDs differ between NetBox instances, so
the library files do not carry an `id`; add it only at import time. The importer tool should do this automatically,
matching the shipped names to the renamed ones (later implementation).

Conventions across all profiles:

- A key carries its unit when it has one (`_w`, `_v`, `_gb`, `_mhz`, `_mts`, `_gbps`, `_m`, `_nm`).
- An attribute is recorded only when nothing else in the definition already carries it. Memory type and drive form factor
  come from the bay type, and a transceiver's data rate and PHY come from its interface type.
- Only **required** attributes must be present. Leave out anything the datasheet does not state, and do not guess.

## CPU

Field-replaceable processor modules. Socket type is absent: the module bay type encodes it. Counts are totals; core flavors (such as performance and efficiency cores) are not modeled.

| Attribute | Type | Required | Notes |
| --- | --- | --- | --- |
| `architecture` | choice | yes | Instruction set architecture: `x86-64`, `ARM-64`, `IA-32`, `POWER`, `RISC-V` |
| `core_count` | integer | yes | Total cores |
| `thread_count` | integer |  | Threads |
| `clock_base_mhz` | integer |  | Base clock (MHz) |
| `clock_turbo_mhz` | integer |  | Maximum turbo clock (MHz) |
| `tdp_w` | integer |  | TDP (W) |

## Expansion card

General-purpose expansion and adapter cards (PCIe and similar). Deliberately minimal. Accelerators and network adapters have dedicated profiles; use this one for other cards.

| Attribute | Type | Required | Notes |
| --- | --- | --- | --- |
| `device_class` | choice |  | Device class: `storage-controller`, `audio`, `usb`, `serial`, `fpga`, `other`. storage-controller covers SATA and SAS controllers, SAS HBAs and RAID controllers. |
| `pcie_generation` | integer |  | PCIe generation |
| `pcie_lanes` | choice |  | PCIe lane width: `1`, `2`, `4`, `8`, `16`, `32` |

## Fan

Field-replaceable fan tray modules. Airflow direction is intentionally absent: it is a top-level module type field, not a profile attribute. airflow_cfm is volume, not direction.

| Attribute | Type | Required | Notes |
| --- | --- | --- | --- |
| `rpm` | integer |  | Maximum speed (RPM). Peak rated fan speed |
| `airflow_cfm` | number |  | Airflow (CFM). Rated airflow volume |
| `hot_swappable` | boolean |  | Hot-swappable |

## Accelerator

Graphics, compute and AI accelerators (GPU, NPU, ASIC). The slot type comes from the module bay type. Compute figures are dense (no sparsity) so cards compare fairly; do not enter vendor sparse figures.

| Attribute | Type | Required | Notes |
| --- | --- | --- | --- |
| `memory_size_gb` | number |  | On-board memory (GB) |
| `memory_type` | choice |  | Memory type: `GDDR5`, `GDDR5X`, `GDDR6`, `GDDR6X`, `GDDR7`, `HBM2`, `HBM2e`, `HBM3`, `HBM3e`, `LPDDR5`, `LPDDR5X`, `SRAM` |
| `memory_bandwidth_gbs` | integer |  | Memory bandwidth (GB/s) |
| `fp16_tflops` | number |  | Dense FP16/BF16 compute (TFLOPS); do not enter vendor sparse figures |
| `int8_tops` | number |  | Dense INT8 compute (TOPS) |
| `interconnect` | list of choices |  | GPU-to-GPU interconnect: `nvlink`, `nvlink-bridge`, `infinity-fabric` |
| `pcie_generation` | integer |  | PCIe generation |
| `pcie_lanes` | choice |  | PCIe lane width: `1`, `2`, `4`, `8`, `16`, `32` |
| `tdp_w` | integer |  | TDP (W) |
| `cooling` | choice |  | Cooling design: `active`, `passive`, `liquid` |
| `slots_occupied` | number |  | Expansion slots the card physically occupies (1 single-slot, 2 dual-slot); omit for SXM/OAM modules |

No attributes are required: some edge accelerators have no on-board memory.

## Network adapter

Add-in network and fabric adapters (NIC, HBA, HCA, DPU). Ports and speeds come from the module's interfaces; the slot comes from the module bay type.

| Attribute | Type | Required | Notes |
| --- | --- | --- | --- |
| `kind` | choice |  | Adapter kind: `nic`, `fc-hba`, `hca`, `dpu` |
| `offloads` | list of choices |  | Hardware offloads: `rdma`, `roce`, `sr-iov`, `tcp-offload`, `iscsi-offload`, `fcoe`, `ipsec`, `tls`, `ptp` |
| `pcie_generation` | integer |  | PCIe generation |
| `pcie_lanes` | choice |  | PCIe lane width: `1`, `2`, `4`, `8`, `16`, `32` |
| `tdp_w` | integer |  | Thermal design power (W) |

No attributes are required. Port count and speed are represented by module interfaces, not duplicated here.

## Line card

Chassis switch and router line-card modules. Interface counts and speeds live on the module type's interfaces, not here.


> **Not yet reviewed.** This profile has not been thought through yet. Its attributes and types may change.

| Attribute | Type | Required | Notes |
| --- | --- | --- | --- |
| `switching_capacity_gbps` | number |  | Switching capacity (Gbps). Nominal fabric throughput of the card |
| `packet_lossless` | boolean |  | Lossless operation |
| `mac_table_size` | integer |  | MAC address table size |
| `buffer_mb` | number |  | Shared buffer (MB) |

## Memory

Field-replaceable memory modules. Memory type and form factor are absent: the module bay type encodes them (for example DDR4-RDIMM).

| Attribute | Type | Required | Notes |
| --- | --- | --- | --- |
| `size_gb` | number | yes | Capacity (GB) |
| `speed_mts` | integer |  | Data rate (MT/s) |
| `rank` | integer |  | Ranks |
| `ecc` | boolean |  | ECC. Side-band ECC (an ECC DIMM with extra data bits). DDR5's on-die ECC is present on every DDR5 module and does not count. |

## Power supply

Field-replaceable power supply modules.

| Attribute | Type | Required | Notes |
| --- | --- | --- | --- |
| `input_voltage_range` | list of choices |  | Input voltage range: `12 VDC`, `-48 VDC`, `-48 to -60 VDC`, `36-72 VDC`, `40-72 VDC`, `88-300 VDC`, `190-410 VDC`, `100-127 VAC`, `100-140 VAC`, `100-240 VAC`, `200-240 VAC`, `85-264 VAC`, `90-264 VAC`, `180-305 VAC`. Nameplate input range(s). List every range the module accepts (e.g. 100-127 VAC plus 200-240 VAC). Optional: omit if the datasheet does not state it. |
| `power_w` | integer | yes | Output power (W). Available output power in watts |
| `hot_swappable` | boolean |  | Hot-swappable |
| `efficiency_rating` | choice |  | Efficiency rating: `80plus-white`, `80plus-bronze`, `80plus-silver`, `80plus-gold`, `80plus-platinum`, `80plus-titanium` |

## Route processor

Chassis control-plane modules, such as Juniper routing engines and Cisco supervisor engines.


> **Not yet reviewed.** This profile has not been thought through yet. Its attributes and types may change.

| Attribute | Type | Required | Notes |
| --- | --- | --- | --- |
| `role` | choice |  | Redundancy role: `primary`, `secondary` |
| `memory_gb` | number |  | System memory (GB) |
| `storage_gb` | number |  | Internal storage (GB) |
| `management_ports` | integer |  | Out-of-band management port count |

## Storage drive

Field-replaceable storage drives (HDD, SSD, hybrid). Form factor is absent: the module bay type encodes it. Medium (type) and host protocol are separate attributes.

| Attribute | Type | Required | Notes |
| --- | --- | --- | --- |
| `type` | choice | yes | Drive type: `hdd`, `ssd`, `hybrid` |
| `protocol` | choice | yes | Host protocol: `sata`, `sas`, `nvme`, `pata`, `scsi`, `fc` |
| `size_gb` | number | yes | Capacity (GB). Decimal gigabytes as marketed (1 TB = 1000 GB) |
| `rpm` | integer |  | Spindle speed (RPM). Rotational speed; only for hdd and hybrid |
| `interface_speed_gbps` | number |  | Interface speed (Gbps). Nominal host link rate (e.g. 6 for SATA III, 12 for SAS-3, 32 for PCIe 4.0 x2), not sustained throughput. |
| `endurance_dwpd` | number |  | Endurance (DWPD). Drive writes per day over the warranty period, as stated by the manufacturer; only for ssd |

The schema also enforces: `rpm` is rejected when `type` is `ssd`; `endurance_dwpd` is rejected when `type` is `hdd`.

## Transceiver

Pluggable optical and copper transceivers. Form factor and PHY are absent: the module bay type and the module's interface types encode them.

| Attribute | Type | Required | Notes |
| --- | --- | --- | --- |
| `medium` | choice |  | Medium: `fiber`, `copper`, `dac`, `aoc`. Optional: usually implied by the module interface type. Record for DAC and AOC assemblies, whose interface types are generic. |
| `fiber_mode` | choice |  | Fiber mode: `single-mode`, `multimode`. Optional: usually implied by the module interface type (SR vs LR). |
| `reach_m` | number |  | Maximum reach (m). Maximum supported distance in meters, or fixed assembly length for DAC and AOC cables. |
| `wavelengths_nm` | list of numbers |  | Wavelengths (nm). Optical wavelengths the module uses, each listed once (e.g. 1310 for LR or DR4; four values for CWDM4 or LR4). For BiDi optics, list the transmit wavelength first, then the receive wavelength. |
| `connector_type` | string |  | Connector type. NetBox front/rear port type slug (e.g. lc, lc-apc, mpo, 8p8c). Optional: usually implied by the module interface type. Record when the PHY allows several connectors (e.g. 100BASE-FX) or the polish matters. |
| `data_rate_gbps` | number |  | Data rate (Gbps). Nominal module capacity. Optional: usually derivable from the module interface types; record only when not obvious (multi-rate/breakout). |
| `bidi` | boolean |  | Bi-directional |
| `dmi` | boolean |  | DMI/DDM support |

For the reasoning behind each profile, see the [profile reference](../design/modules/profile-reference.md).
