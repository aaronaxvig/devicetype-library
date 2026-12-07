# Walkthrough: Dell PowerEdge R760

The R760 is a 2U, two-socket rack server. Dell sells it in dozens of configurations: different CPUs and memory, more
than a dozen PCIe riser combinations, and 28 front storage layouts. One device type covers all of them, because the
parts that vary are modeled as modules.

Result: [`device-types/Dell/PowerEdge-R760.yml`](../../device-types/Dell/PowerEdge-R760.yml)

## 1. Gather sources

- **Technical Guide.** Specifications, the supported CPU and memory list, the storage configurations and the riser
  combinations.
- **Installation and Service Manual.** The expansion slot table (which riser carries which slot, at what width and
  height) and component names such as DIMM slot labels.

## 2. Create the file

The file goes in `device-types/Dell/`, named after the model. The slug is the manufacturer and model, lowercase and
hyphenated.

```yaml
---
manufacturer: Dell
model: PowerEdge R760
slug: dell-poweredge-r760
u_height: 2
is_full_depth: true
weight: 25.1
weight_unit: kg
airflow: front-to-rear
front_image: true
rear_image: true
comments: |
  [Technical Guide](https://i.dell.com/sites/csdocuments/Product_Docs/en/poweredge-r760-technical-guide.pdf)
```

- `weight` is Dell's figure for the server without drives or power supplies (25.1 kg; fully populated is 36.1 kg).
  Drives and power supplies are modules, so the bare chassis weight is the right base.
- `airflow` is fixed for this chassis. Where airflow depends on which fans or power supplies are fitted, as on many
  switches, leave it off the device and set it on those modules.
- `comments` links the sources, so the next contributor can check the data.

## 3. Fixed components

These are built in and do not depend on modules:

```yaml
console-ports:
  - name: Rear Serial
    type: de-9
interfaces:
  - name: iDRAC9 1
    label: iDRAC
    type: 1000base-t
    mgmt_only: true
```

The iDRAC port is `mgmt_only`, so NetBox keeps it apart from the data interfaces. Network cards added later bring their
own interfaces as modules; only built-in ports belong on the device.

The two 1 GbE ports that look built in are on Dell's LAN on Motherboard (LOM) card, which is optional. They are not
fixed components; they come with the LOM module (step 4).

There are no `power-ports` here. The R760's power supplies are hot-swap, so they are module bays, and each power supply
module provides its own power port.

## 4. Module bays

Work through the replaceable parts from the inside out. Each bay lists the bay types it accepts; a module installs where
its own list shares an entry.

### CPU sockets and memory

Fixed slots with industry-standard bay types (no manufacturer):

```yaml
module-bays:
  - name: CPU1
    position: CPU1
    description: 4th Gen Xeon Scalable, Socket E (LGA 4677)
    module_bay_types:
      - LGA 4677
  - name: A1
    position: A1
    description: DDR5 RDIMM slot, CPU1
    module_bay_types:
      - DDR5 RDIMM 288-pin
```

There are 32 DIMM slots, `A1`–`A16` for CPU1 and `B1`–`B16` for CPU2, named as Dell labels them. The Technical Guide
says RDIMM only, so the slots list only `DDR5 RDIMM 288-pin`. CPU modules such as `module-types/Intel/Xeon-Gold-6430`
fit any `LGA 4677` bay.

### Network: the LOM and OCP slots

The OCP 3.0 slot takes any OCP NIC 3.0 card, so it uses the standard `OCP NIC 3.0` bay type. Its PCIe link (Gen4 x8)
goes in the description:

```yaml
  - name: NUMA 0 - OCP slot 1
    position: OCP-1
    description: OCP 3.0 SFF, PCIe 4.0 x8
    module_bay_types:
      - OCP NIC 3.0
```

The optional LOM card has a Dell-specific connector, so it gets a Dell bay type, and the card is a module that brings
the two ports. The same card (part 24N3N) fits the R660, R760, R6625 and R7625, so the bay type is named for the
slot family, `16G LOM`, not for this one server. When you create a proprietary bay type, name it for every device that
shares the slot. The card's interfaces keep Dell's port names; there is only one LOM, so they need no `{module}`:

```yaml
  - name: LOM
    position: LOM
    description: Optional 2 x 1 GbE LAN on Motherboard card
    module_bay_types:
      - 16G LOM
```

```yaml
# module-types/Dell/24N3N.yaml
manufacturer: Dell
model: Broadcom 5720 Dual Port 1GbE LOM
part_number: 24N3N
module_bay_types: [16G LOM]
profile: Network adapter
attribute_data:
  kind: nic
interfaces:
  - name: Gig-E 1
    type: 1000base-t
  - name: Gig-E 2
    type: 1000base-t
```

### PCIe slots: risers

On many servers the PCIe slots are fixed and go straight on the device with PCIe bay types. On the R760 they sit on
riser cards, and each of the four riser connectors takes several risers. Riser 1 can be 1B (two x8 slots), 1P (one x16
slot for a double-width GPU), 1Q or 1R. Because the riser decides which slots exist, the device has a bay per riser
connector, and each riser is a module type carrying its slots.

The riser connectors are Dell-specific, so their bay types live in `module-bay-types/Dell/` (`R760 Riser 1` to
`R760 Riser 4`):

```yaml
  - name: Riser 2
    position: R2
    description: Slots 3 and 6, low-profile (riser 2A)
    module_bay_types:
      - R760 Riser 2
```

```yaml
# module-types/Dell/PowerEdge-R760-Riser-2A.yaml
manufacturer: Dell
model: PowerEdge R760 Riser 2A
module_bay_types: [R760 Riser 2]
module-bays:
  - name: PCIe slot 3
    position: '3'
    description: PCIe 4.0 x16, low-profile
    module_bay_types:
      - PCIe x1 LP
      - PCIe x4 LP
      - PCIe x8 LP
      - PCIe x16 LP
```

A PCIe slot lists its connector size and every smaller one, at its bracket height. The electrical width goes in the
description: it affects speed, not whether a card fits.

### Front drives: backplanes

Front storage is chosen at order time: 12 × 3.5-inch, 8, 16 or 24 × 2.5-inch, SAS/SATA, NVMe or Universal. The device
has one backplane bay, and each backplane is a module type carrying the drive bays:

```yaml
  - name: Front backplane
    position: BP
    module_bay_types:
      - R760 front backplane
```

```yaml
# module-types/Dell/PowerEdge-R760-Backplane-24x2.5-SAS-SATA.yaml
model: PowerEdge R760 Backplane 24x2.5-SAS-SATA
module_bay_types: [R760 front backplane]
module-bays:
  - name: Drive 0
    position: '0'
    module_bay_types:
      - 2.5-inch SATA
      - 2.5-inch SAS
```

Drive bays list every drive type the backplane connects: a SAS backplane takes SATA drives too, an NVMe backplane
takes `U.2`. Drive carriers are not modeled; Dell sells the drive and carrier as one part.

### Power supplies and the rest

The PSU bays (`PSU-1`, `PSU-2`) and the front PERC bay are present. Power supply modules, BOSS-N1 boot storage and the
rear drive cages are still to be added.

## 5. Images

`elevation-images/Dell/dell-poweredge-r760.front.png` and `.rear.png` exist, so `front_image` and `rear_image` are
`true`. The filenames must start with the device's slug.

## 6. Validate

```shell
git add device-types/Dell/PowerEdge-R760.yml module-types/Dell/ module-bay-types/Dell/
pre-commit run
```

The checks catch a filename that does not match the model, a slug without the manufacturer prefix, and a
`module_bay_types` entry that does not resolve to a defined bay type.

## The result

One configuration, installed in NetBox:

```text
PowerEdge R760
├── CPU1, CPU2 ............ LGA 4677             ← Xeon Gold 6430
├── A1–A16, B1–B16 ........ DDR5 RDIMM 288-pin   ← memory
├── LOM ................... 16G LOM              ← 24N3N (BCM5720) → Gig-E 1, Gig-E 2
├── OCP slot .............. OCP NIC 3.0          ← OCP network adapter
├── Riser 1 ............... R760 Riser 1         ← Riser 1B
│   ├── PCIe slot 1 ....... PCIe x1…x16          ← NIC, HBA, GPU
│   └── PCIe slot 2 ....... PCIe x1…x16
├── Riser 2 ............... R760 Riser 2         ← Riser 2A
│   ├── PCIe slot 3 ....... PCIe x1…x16 LP
│   └── PCIe slot 6 ....... PCIe x1…x16 LP
├── Riser 3, Riser 4 ...... (same pattern)
└── Front backplane ....... R760 front backplane ← Backplane 24x2.5 SAS/SATA
    └── Drive 0–23 ........ 2.5-inch SATA/SAS    ← drives
```
