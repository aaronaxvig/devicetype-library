# Accelerators and Network Adapters

Status: **profiles and existing-module migration implemented.** This page records the design, completed migration and
remaining verification items. Part of the
[module type profiles design](README.md).

## Decisions

1. **Rename the `GPU` profile to `Accelerator`** and widen it to cover GPUs, NPUs and AI ASICs, including compute
   figures (`fp16_tflops`, `int8_tops`). Nothing is required.
2. **Add a `Network adapter` profile** for add-in NICs, HBAs, HCAs and DPUs.
3. **Do not fold everything into `Expansion card`.** The NetBox edit form shows every property of a profile, so one
   merged profile forces a NIC to display GPU memory, cooling and NVLink inputs (see [Why not one profile](#why-not-one-profile)).
4. **Keep or retire `Expansion card`.** Undecided (see [Open decisions](#open-decisions)).
5. **Add the missing accelerator bay types** (`SXM*`, `OAM`, `MXM`), manufacturer-less.

Renaming `GPU` follows the same departure from "reuse NetBox's names" as `Storage drive`: NetBox's shipped `GPU` profile
is no longer replaced, and can coexist or be deleted by the user.

## Where things stand today

| Item | State |
| --- | --- |
| Migrated former `Expansion card` modules | 35: 25 Lenovo NICs, 5 Lenovo HBAs, 2 Broadcom NICs, 3 RuggedCom line modules. |
| Migrated former `GPU` modules | 2 Nvidia Quadros (P400 and P2000), now using `Accelerator`. Their pre-existing attribute values were retained. |
| Unprofiled add-in NICs and HBAs | Roughly 150 (Dell, HPE, Intel, Cisco, Broadcom and others), counted with a keyword heuristic, so treat it as an estimate. Intel E810 and Nvidia ConnectX cards are typical: interfaces only. |
| Accelerator bay types | `PCIe x16`, `M.2 2280 M-key`, `M.2 2230 E-key` and SXM through SXM5 exist. SXM6, OAM and MXM still need verification. |

## Why not one profile

A merged `Expansion card` prototype (device class plus every NIC and GPU field) had 10 form fields. A typical NIC used
3 to 4 of them and a GPU 8 to 9, and it needed `if/then` rules to reject nonsense such as a NIC with GPU memory. Those
rules protect imports, but the form still renders every input. Separate profiles keep each form short and make the
rules unnecessary.

Splitting also follows the library's no-redundancy rule. A NIC's port count and speeds already live in its
`interfaces`, so the profile only needs what the interfaces cannot say.

## Proposed schemas

Both use only property keywords NetBox's form builder supports, and no required booleans (see
[NetBox constraints](profile-schemas.md#netbox-constraints-on-profiles)).

### Accelerator

```yaml
---
name: Accelerator
description: "Graphics, compute and AI accelerators (GPU, NPU, ASIC). Slot comes from the bay type. Compute figures are dense (no sparsity) so cards compare fairly."
schema:
  type: object
  additionalProperties: false
  properties:
    memory_size_gb:
      type: number
      title: On-board memory (GB)
      minimum: 0.001
    memory_type:
      type: string
      title: Memory type
      enum: [GDDR5, GDDR5X, GDDR6, GDDR6X, GDDR7, HBM2, HBM2e, HBM3, HBM3e, LPDDR5, LPDDR5X, SRAM]
    memory_bandwidth_gbs:
      type: integer
      title: Memory bandwidth (GB/s)
      minimum: 1
    fp16_tflops:
      type: number
      title: FP16/BF16 compute, dense (TFLOPS)
      description: Dense tensor/matrix throughput. Vendors often quote sparse figures, which are 2x; do not enter those.
      minimum: 0.001
    int8_tops:
      type: number
      title: INT8 compute, dense (TOPS)
      minimum: 0.001
    interconnect:
      type: array
      title: GPU-to-GPU interconnect
      items:
        type: string
        enum: [nvlink, nvlink-bridge, infinity-fabric, ethernet]
    pcie_generation:
      type: integer
      title: PCIe generation
      minimum: 1
    pcie_lanes:
      type: integer
      title: PCIe lane width
      enum: [1, 2, 4, 8, 16, 32]
    tdp_w:
      type: integer
      title: TDP (W)
      minimum: 0
    cooling:
      type: string
      title: Cooling design
      enum: [active, passive, liquid]
    slots_occupied:
      type: number
      title: Slots occupied
      minimum: 1
```

Notes on the choices:

- **Nothing is required.** `memory_size_gb` is required in today's `GPU` profile, but edge accelerators (Hailo-8, Coral
  M.2) have no on-board memory to report and would fail validation.
- **Compute figures are dense-only.** Vendors routinely headline sparse numbers, which are double the dense ones (from
  memory, H100 SXM FP16 is about 989 dense against about 1,979 sparse). The title and description say so, but this
  is a convention that depends on whoever enters the data. Compute figures are also easy to get wrong and go stale, so
  check them against a datasheet.
- **`slots_occupied`** is a number so 1.5 and 2.5 are possible. It is only meaningful for PCIe cards. SXM and OAM modules
  leave it out, along with the PCIe fields.
- **`interconnect`** is a multi-select. NetBox renders an array of enum values as a multi-select, which worked well for
  power supply input voltage.
- Accelerators with built-in Ethernet (for example Intel Gaudi) model those as module `interfaces`. That works but makes
  an accelerator resemble a NIC; no profile attribute is needed for it.

### Network adapter

```yaml
---
name: Network adapter
description: "Add-in network and fabric adapters (NIC, HBA, HCA, DPU). Ports and speeds come from the module's interfaces; the slot comes from the bay type."
schema:
  type: object
  additionalProperties: false
  properties:
    kind:
      type: string
      title: Adapter kind
      enum: [nic, fc-hba, hca, dpu]
    offloads:
      type: array
      title: Hardware offloads
      items:
        type: string
        enum: [rdma, roce, sr-iov, tcp-offload, iscsi-offload, fcoe, ipsec, tls, ptp]
    pcie_generation:
      type: integer
      title: PCIe generation
      minimum: 1
    pcie_lanes:
      type: integer
      title: PCIe lane width
      enum: [1, 2, 4, 8, 16, 32]
    tdp_w:
      type: integer
      title: TDP (W)
      minimum: 0
```

Notes on the choices:

- **`device_class` is dropped.** Wherever it is set today it is derivable from the interfaces. `kind` replaces it
  because NIC versus HBA versus DPU is not something interface types show.
- **No port count or speed fields.** Those come from `interfaces`. The earlier `bandwidth_gbps` was never used.
- **`converged` is not in `kind`.** A prototype used it for a card with both InfiniBand and Ethernet ports, but that
  was contrived. Add it back only for a real product.
- **`offloads` is the part most likely to be incomplete or wrong** when entered from memory. See
  [Open decisions](#open-decisions).

## Migration plan

All 35 former `Expansion card` modules move, but not to the same place. The three RuggedCom modules are switch line modules
for an RSG2488 chassis (their descriptions say "RSG2488 Slot 1 - 6"), not PCIe add-in cards, so they fit `Line card`.
An earlier summary said all 35 would become network adapters; that was too broad.

| Modules | From | To | Data changes |
| --- | --- | --- | --- |
| 25 Lenovo (Ethernet) | `Expansion card`, no attributes | `Network adapter`, `kind: nic` | migrated |
| 5 Lenovo (Fibre Channel, 32GFC) | `Expansion card`, no attributes | `Network adapter`, `kind: fc-hba` | migrated |
| 2 Broadcom (BCM57810S) | `Expansion card` with `device_class: network`, `pcie_generation`, `pcie_lanes` | `Network adapter`, `kind: nic` | migrated; dropped `device_class`, kept PCIe fields |
| 3 RuggedCom (RMM2464, RMM2472, RMM2473) | `Expansion card`, `device_class: network` | `Line card` | migrated; dropped `attribute_data` |
| 2 Nvidia Quadro (P400, P2000) | `GPU` | `Accelerator` | migrated; retained data |

Further optional work, not part of the migration:

- Backfill the roughly 150 unprofiled NICs and HBAs. This is large and needs datasheets for the offload fields, so it
  should be a separate effort.
- Set `module_bay_types` on the migrated modules. None of the 35 sets it, so they currently install anywhere.

## Bay types to add

The verified SXM bay names are now present. The remaining names stay out until verified.

| Bay type | For | Source of the name |
| --- | --- | --- |
| `SXM` | Pascal (P100) | Wikipedia, SXM (socket) |
| `SXM2`, `SXM3` | Volta (V100) | Wikipedia, SXM (socket) |
| `SXM4` | Ampere (A100) | Wikipedia, SXM (socket) |
| `SXM5` | Hopper (H100) | Wikipedia, SXM (socket) |
| `SXM6` | Blackwell (B200) | **Unverified.** The page read for this analysis does not name the Blackwell socket. Confirm before adding. |
| `OAM` | OCP Accelerator Module (AMD Instinct, Intel Gaudi) | From general knowledge, not checked in this analysis. Confirm. |
| `MXM` | Mobile PCI Express Module | Listed on the same Wikipedia navigation; check the form factor before adding. |

Decisions:

- **Manufacturer-less.** SXM is Nvidia's design, but system vendors (Supermicro, Dell and others) build servers around
  Nvidia HGX boards. Bay types resolve against the **device's own manufacturer or blank**, so a bay type scoped to
  Nvidia could not be referenced from those devices. OAM is an open standard.
- **Location:** the `module-bay-types/` root, since they have no manufacturer. Slugs have no prefix (`sxm5`,
  `oam`), and filenames equal the slug.
- **Be specific.** Each SXM generation is its own bay type, because the sockets are not interchangeable.

## Decisions

- **Power naming:** consumers (`Accelerator`, `Network adapter`) use `tdp_w`. `Power supply` keeps `power_w` for
  output power, so the same key never means opposite things.
- **Compute figures:** `fp16_tflops` and `int8_tops` stay on `Accelerator`, entered dense and only from datasheets.

## Open decisions

1. **Keep a minimal `Expansion card` or retire it.** After migration nothing uses it, and its fields (PCIe fields and
   power) duplicate `Network adapter`. Decision: keep both as they are. `Network adapter` stays a separate profile
   because the profile is the one first-class classifier NetBox lets you filter module types by, so it is how users
   find network cards. Filtering on an attribute is much weaker. `Expansion card` remains
   as a cheap generic fallback for other cards (capture cards, RAID controllers). Within it, `kind` separates NICs, HBAs, HCAs and
   DPUs, which matters in datacenters.
2. **Is `kind` the right axis, and are those four values right?** It was removed briefly, then restored because the
   distinction is useful in datacenters. The alternative is separate profiles for HBAs and DPUs.
3. **Is `offloads` complete?** It is the field most likely to be wrong when entered without a datasheet, so record it
   only when verified.
4. **Name collision with NetBox.** Renaming `GPU` leaves NetBox's shipped `GPU` profile untouched, so importing
   `Accelerator` as new creates a second profile. To replace `GPU` in place, import `accelerator.yaml` with an `id:`
   field set to the existing `GPU` profile's ID, which renames it and keeps modules attached. IDs are per-instance, so
   the library files carry no `id`. The importer tool should look up the shipped profile by name and add the `id`
   automatically (later implementation).

## Implementation checklist

1. **Done:** add `module-type-profiles/accelerator.yaml` and `network-adapter.yaml`; remove `gpu.yaml`. The
   `expansion-card.yaml` profile remains while the retirement decision is open.
2. **Done:** migrate the existing modules per the table. The two Quadros retain their data.
3. **Partial:** add verified SXM through SXM5 at the `module-bay-types/` root; verify SXM6, OAM and MXM before
   adding them.
4. **Done:** update profile documentation and options by hand; there is no generator for `docs/modules/type-profiles.md`.
5. **Done:** stage new files before running the targeted definition tests; they validate staged or committed changes.
6. **Done:** import tested against a NetBox 4.7.5 instance (see
   [NetBox import test](implementation.md#netbox-import-test)). All 11 profiles import, the schemas are accepted
   as written, and invalid data is rejected. A formal check of every keyword against NetBox's supported list is
   still worth doing before publishing, since the test only exercised the keywords these schemas use.

## How this was explored

The drafts, 11 example modules (an Intel E810, a ConnectX-7, a BlueField-3, an Emulex FC HBA, an OCP card and several
accelerators) and a merged-profile prototype were built under `.idea/profile-exploration/`. That folder is git-ignored,
so the schemas above are the durable copy. All 11 examples validated against the drafts, and the same exercise showed
that:

- The H100 SXM example referenced an `SXM5` bay that does not exist, which is how the missing bay types were found.
- The Hailo-8 and Coral M.2 examples failed while `memory_size_gb` was required.

Part numbers and specifications in those examples were written from memory and must be checked before any of them go
into the library.
