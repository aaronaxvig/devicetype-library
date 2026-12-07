# Walkthrough: Dell PowerEdge R760

The R760 is a 2U, two-socket server with more than a dozen riser combinations and 28 front storage configurations. It
shows how far the bay type rules stretch: a single device type covers every configuration, because the parts that vary
are modules.

Files:

- Device: [`device-types/Dell/PowerEdge-R760.yml`](../../../device-types/Dell/PowerEdge-R760.yml)
- Dell bay types: [`module-bay-types/Dell/`](../../../module-bay-types/Dell/) (`r760-riser-1` to `r760-riser-4`,
  `r760-front-backplane`, `front-perc`)
- Risers and backplanes: `module-types/Dell/PowerEdge-R760-Riser-*.yaml` and
  `module-types/Dell/PowerEdge-R760-Backplane-*.yaml`

The finished install tree for one configuration:

```text
PowerEdge R760
├── CPU1, CPU2 ............ LGA 4677          ← Intel Xeon Gold 6430 (CPU profile)
├── A1–A16, B1–B16 ........ DDR5 RDIMM 288-pin ← memory modules
├── OCP slot .............. OCP NIC 3.0       ← OCP network adapter
├── Riser 1 ............... R760 Riser 1      ← Riser 1B
│   ├── PCIe slot 1 ....... PCIe x1…x16       ← NIC, HBA, GPU
│   └── PCIe slot 2 ....... PCIe x1…x16
├── Riser 2 ............... R760 Riser 2      ← Riser 2A
│   ├── PCIe slot 3 ....... PCIe x1…x16 LP
│   └── PCIe slot 6 ....... PCIe x1…x16 LP
├── Riser 3, Riser 4 ...... (same pattern)
├── Front backplane ....... R760 front backplane ← Backplane 24x2.5 SAS/SATA
│   └── Drive 0–23 ........ 2.5-inch SATA, 2.5-inch SAS ← drives
└── Front PERC ............ Front PERC
```

## 1. Sockets and memory: fixed bays, standard types

The two CPU sockets and 32 DIMM slots are on the system board and never change, so they are plain module bays on the
device. Their bay types are industry-standard, so they have no manufacturer:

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

Dell's guide states the R760 takes RDIMMs only, so the slots list only `DDR5 RDIMM 288-pin`. A board that also took
UDIMMs would list both types; memory variants that are not electrically interchangeable always get separate bay types.

Any CPU module with `module_bay_types: [LGA 4677]` now installs here, such as the 4th Gen Xeon Scalable modules in
`module-types/Intel/`.

## 2. The OCP slot: a standard form factor

The OCP 3.0 small-form-factor slot takes any OCP NIC 3.0 card, so it uses the standard `OCP NIC 3.0` bay type. Its
PCIe width (Gen4 x8) goes in the description; it does not affect what fits.

## 3. PCIe slots: risers are modules because they are a choice

On many servers, PCIe slots are fixed and go straight on the device. The R760 is different: its slots are on riser
cards, and Dell offers several risers for each of the four riser connectors. Riser 1 can be 1B (two x8 slots), 1P (one
x16 slot for a double-width GPU), 1Q or 1R. The riser decides how many slots there are and how wide they are, so each
riser is a module type.

The four riser connectors are Dell-specific, so they get bay types under `module-bay-types/Dell/`. Each connector takes
a different set of risers, so each has its own bay type:

```yaml
# module-bay-types/Dell/r760-riser-1.yaml
name: R760 Riser 1
slug: dell-r760-riser-1
manufacturer: Dell
```

The device has one bay per connector:

```yaml
  - name: Riser 1
    position: R1
    description: Slots 1-2 (risers 1B, 1P, 1Q, 1R)
    module_bay_types:
      - R760 Riser 1
```

Each riser module fits its connector and carries the PCIe slots as its own module bays. Those slots use the standard
PCIe bay types: the connector size and every smaller size, at the slot's bracket height. Riser 2A's slots are
low-profile, so they list the `LP` types:

```yaml
# module-types/Dell/PowerEdge-R760-Riser-2A.yaml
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

Slot numbers are unique across the chassis, so the slot bays are named `PCIe slot 3` rather than with `{module}`. A
card that ships with both brackets lists both heights (`[PCIe x8, PCIe x8 LP]`) and fits either kind of slot.

The electrical lane width, such as x8 wiring in a slot that takes x16 cards, is recorded in the slot's description,
not its bay type: it affects speed, not whether the card fits.

## 4. Front drives: the backplane is a module

The R760's front storage is chosen at order time: 12 × 3.5-inch, 8, 16 or 24 × 2.5-inch, SAS/SATA, NVMe or Universal.
Putting drive bays on the device would fix one configuration. Instead, the device has one backplane bay, and each
backplane is a module type that carries the drive bays:

```yaml
# device
  - name: Front backplane
    position: BP
    module_bay_types:
      - R760 front backplane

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

Drive bay types are named after the drive: `2.5-inch SATA`, `2.5-inch SAS`, `3.5-inch SAS`, `U.2` and so on, and each
drive lists exactly one. A bay lists every drive type its backplane connects. A SAS backplane also takes SATA drives,
so it lists both; an NVMe backplane lists `U.2`; a Universal backplane lists all three.

Drive carriers (sleds) are not modeled: they carry no signal, and Dell sells drives with the carrier as one part.

## 5. What stays out

- **Card length and GPU width.** The full-length riser variants (1P FL, 3A FL, 4P FL) differ from the half-length ones
  only in the card length they allow, which bay types do not encode. Card thickness is the Accelerator profile's
  `slots_occupied`.
- **Proprietary parts with no options to choose between.** A bay type is only worth adding when more than one module
  can go in it, or when the module is worth tracking. The front PERC bay has a bay type, so PERC module types can be
  added later.

## Still to add

- The other front backplane configurations, the rear 2 × and 4 × 2.5-inch drive cages, and the R1 and R4 paddle cards.
- BOSS-N1 boot storage, PERC modules, and Dell's 60 mm and 86 mm power supply bays.
