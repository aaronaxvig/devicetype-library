# Accelerators and Network Adapters

Status: **decided in outline, not implemented.** Nothing in `module-type-profiles/`, `module-types/` or
`module-bay-types/` has changed for this yet. This page records the analysis, the agreed shape, draft schemas and a
migration plan so the work can be picked up cold. Part of the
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
|---|---|
| `Expansion card` modules | 35: 30 Lenovo, 3 RuggedCom, 2 Broadcom. **All** are network or Fibre Channel hardware. None is a general-purpose card. |
| `Expansion card` data | 30 have no `attribute_data`. The other 5 set `device_class: network`, which their interfaces already show. 2 also set PCIe fields. `bandwidth_gbps` is used by nothing. No module sets `module_bay_types`. |
| `GPU` modules | 2 (Nvidia Quadro P400 and P2000). |
| Unprofiled add-in NICs and HBAs | Roughly 150 (Dell, HPE, Intel, Cisco, Broadcom and others), counted with a keyword heuristic, so treat it as an estimate. Intel E810 and Nvidia ConnectX cards are typical: interfaces only. |
| Accelerator bay types | `PCIe x16`, `M.2 2280 M-key` and `M.2 2230 E-key` exist. **`SXM*`, `OAM` and `MXM` do not.** |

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
      type: number
      title: Memory bandwidth (GB/s)
      minimum: 0.001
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
        enum: [nvlink, nvlink-bridge, infinity-fabric]
    pcie_generation:
      type: integer
      title: PCIe generation
      minimum: 1
    pcie_lanes:
      type: integer
      title: PCIe lane width
      enum: [1, 2, 4, 8, 16, 32]
    tdp_w:
      type: number
      title: TDP (W)
      minimum: 0
    cooling:
      type: string
      title: Cooling design
      enum: [active, passive, liquid]
    slot_width:
      type: number
      title: Slot width
      minimum: 1
```

Notes on the choices:

- **Nothing is required.** `memory_size_gb` is required in today's `GPU` profile, but edge accelerators (Hailo-8, Coral
  M.2) have no on-board memory to report and would fail validation.
- **Compute figures are dense-only.** Vendors routinely headline sparse numbers, which are double the dense ones (from
  memory, H100 SXM FP16 is about 989 dense against about 1,979 sparse). The title and description say so, but this
  is a convention that depends on whoever enters the data. Compute figures are also easy to get wrong and go stale, so
  check them against a datasheet.
- **`slot_width`** is a number so 1.5 and 2.5 are possible. It is only meaningful for PCIe cards. SXM and OAM modules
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
      enum: [nic, hba, hca, dpu]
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
    power_w:
      type: number
      title: Typical power (W)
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

All 35 `Expansion card` modules move, but not to the same place. The three RuggedCom modules are switch line modules
for an RSG2488 chassis (their descriptions say "RSG2488 Slot 1 - 6"), not PCIe add-in cards, so they fit `Line card`.
An earlier summary said all 35 would become network adapters; that was too broad.

| Modules | From | To | Data changes |
|---|---|---|---|
| 25 Lenovo (Ethernet) | `Expansion card`, no attributes | `Network adapter`, `kind: nic` | add `kind` |
| 5 Lenovo (Fibre Channel, 32GFC) | `Expansion card`, no attributes | `Network adapter`, `kind: hba` | add `kind` |
| 2 Broadcom (BCM57810S) | `Expansion card` with `device_class: network`, `pcie_generation`, `pcie_lanes` | `Network adapter`, `kind: nic` | drop `device_class`, keep PCIe fields |
| 3 RuggedCom (RMM2464, RMM2472, RMM2473) | `Expansion card`, `device_class: network` | `Line card` | drop `attribute_data`; `Line card` has no required fields |
| 2 Nvidia Quadro (P400, P2000) | `GPU` | `Accelerator` | rename profile; `cooling` and `slot_width` can be added |

Further optional work, not part of the migration:

- Backfill the roughly 150 unprofiled NICs and HBAs. This is large and needs datasheets for the offload fields, so it
  should be a separate effort.
- Set `module_bay_types` on the migrated modules. None of the 35 sets it, so they currently install anywhere.

## Bay types to add

The three missing families all have the same problem: modules reference bays that are not defined, so they cannot
resolve.

| Bay type | For | Source of the name |
|---|---|---|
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
- **Folder:** a new `module-bay-types/accelerator/` (the folder taxonomy is soft). Slugs have no prefix (`sxm5`,
  `oam`), and filenames equal the slug.
- **Be specific.** Each SXM generation is its own bay type, because the sockets are not interchangeable.

## Open decisions

1. **Keep a minimal `Expansion card` or retire it.** After migration nothing uses it. A minimal version (PCIe fields and
   power) would only suit oddities such as capture cards, and duplicates fields from the other two profiles. Retiring it
   means such cards carry no profile. Default if undecided: retire.
2. **Is `kind` the right axis, and are those four values right?** The alternative is separate profiles for HBAs and DPUs.
3. **Should `offloads` exist?** It is the field most likely to be wrong when entered without a datasheet.
4. **Power field naming.** `Network adapter` uses `power_w` ("typical power"), `Accelerator` uses `tdp_w`, and `Power supply`
   uses `power_w` for *output* power, so the same key means opposite things across profiles. Consider `tdp_w` for both
   consumers.
5. **Whether to track compute figures at all.** They were kept for now. They go stale and are easy to mis-enter, whereas
   memory size, type, bandwidth and TDP are stable.
6. **Name collision with NetBox.** Renaming `GPU` leaves NetBox's shipped `GPU` profile untouched. Users will have both
   until they delete one.

## Implementation checklist

1. Add `module-type-profiles/accelerator.yaml` and `network-adapter.yaml` from the schemas above. Remove
   `gpu.yaml`. Keep or remove `expansion-card.yaml` per the open decision.
2. Migrate the modules per the table. The two Quadros keep their data; update `profile:` only.
3. Add the bay types under `module-bay-types/accelerator/` after confirming the names.
4. Update documentation:
   - `docs/modules/type-profiles.md` is generated from the profile YAML files. There is no generator script in the
     repository, so regenerate it by hand or write one.
   - The profile option list in `docs/modules/module-types.md`.
   - The per-profile sections in [profile-reference.md](profile-reference.md), and the open items in
     [implementation.md](implementation.md).
5. Run `git add` on new files before `pytest`, because the tests only check staged or committed changes.
6. Check every property against NetBox's supported keyword list before importing, and re-import the profiles. Existing
   modules keep their old `attribute_data` until re-imported.

## How this was explored

The drafts, 11 example modules (an Intel E810, a ConnectX-7, a BlueField-3, an Emulex FC HBA, an OCP card and several
accelerators) and a merged-profile prototype were built under `.idea/profile-exploration/`. That folder is git-ignored,
so the schemas above are the durable copy. All 11 examples validated against the drafts, and the same exercise showed
that:

- The H100 SXM example referenced an `SXM5` bay that does not exist, which is how the missing bay types were found.
- The Hailo-8 and Coral M.2 examples failed while `memory_size_gb` was required.

Part numbers and specifications in those examples were written from memory and must be checked before any of them go
into the library.
