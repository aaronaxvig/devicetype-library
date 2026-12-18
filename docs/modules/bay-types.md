# Module Bay Types

A module bay type is a name for a kind of slot. A device's module bay lists the bay types it accepts, and a module type
lists the bay types it fits. A module can be installed into a bay when the two lists share at least one bay type. NetBox
enforces this when a module is installed, so the library does not record which modules belong in which devices. It only
keeps the vocabulary consistent: every `module_bay_types` reference must resolve to a defined bay type.

## Where definitions live

```text
module-bay-types/<bay-type>.yaml                  # no manufacturer
module-bay-types/<Manufacturer>/<bay-type>.yaml   # proprietary bay
```

Bay types are not grouped by profile. A bay type may suit modules from several profiles: a PCIe bay accepts
accelerators, network adapters and other expansion cards alike. The tests check that a file at the root has no
`manufacturer` and that a file in a manufacturer folder names that manufacturer.

## Fields

- `name`: The name that devices and modules use to refer to the bay type.
  - Type: String
  - :test_tube: Example: `name: SFP+`
- `slug`: A URL-friendly identifier, unique per manufacturer.
  - Type: String
  - Pattern: `"^[-a-z0-9_]+$"`. It cannot contain `+`; spell it out (`sfp-plus`).
- `manufacturer`: Set this **only** for proprietary slot designations, such as a vendor-specific fan or line card bay.
  Leave it out for industry-standard form factors (CPU sockets, DIMM slots, PCIe and M.2, SFP and QSFP cages, standard
  drive bays). (**Default: None**)
  - Type: String
- `description`: What the bay accepts. (**Default: None**)
  - Type: String
- `comments`: Free-form notes. (**Default: None**)
  - Type: String

## Naming rules

- A bay type without a manufacturer has a slug with no prefix (`sfp-plus`, `lga-1200`).
- A bay type with a manufacturer has a slug that begins with the slugified manufacturer name (`juniper-mx304-fan`). The
  tests enforce this.
- A bay type without a manufacturer is named after its slug (`sfp-plus.yaml`).
- A bay type with a manufacturer lives in its manufacturer's folder and is named after its name with spaces as hyphens,
  the same way device type files are named after the model. Case is ignored, so `R760-Riser-1.yaml` for `R760 Riser 1`
  and `mx304-fan.yaml` for `MX304-FAN` both work.

## Referencing bay types

A device type or module type refers to bay types by `name`:

```yaml
module-bays:
  - name: Slot 1
    position: '1'
    module_bay_types: [SFP+, SFP]   # a combo cage accepts both
```

The name is looked up first under the device or module's own manufacturer, then among bay types with no manufacturer.
There is no fallback to a `Generic` manufacturer.

Be as specific as the hardware is. Electrically incompatible variants are separate bay types (for example `DDR4 RDIMM
288-pin` and `DDR4 UDIMM 288-pin`), and a bay should list only what it genuinely accepts.

Where a smaller part fits a larger slot, the bay lists every type it accepts:

- **PCIe**: bay types combine connector size and bracket height (`PCIe x8` is full-height, `PCIe x8 LP` low-profile). A
  slot lists every connector size up to its own, at its own height: a full-height x16 slot lists `[PCIe x1, PCIe x4,
  PCIe x8, PCIe x16]`. A card lists its own connector size at each bracket height it ships with: a low-profile x8 NIC
  with both brackets lists `[PCIe x8, PCIe x8 LP]`. A motherboard modeled as a child device lists both heights on its slots, since the
  chassis it goes into decides the bracket height.
- **Drives**: bay types name the drive (`2.5-inch SATA`, `2.5-inch SAS`, `3.5-inch SATA`, `3.5-inch SAS`, `U.2`, `U.3`),
  and a drive lists exactly one. A bay lists the drives that fit and that the device can connect: for a hot-swap bay,
  what the backplane accepts (a SAS backplane lists `[2.5-inch SATA, 2.5-inch SAS]`); for a cabled mount, what the
  onboard ports support. If unknown, list every drive type of that size.
- **Size adapters** are module types with their own module bays. A 2.5-inch to 3.5-inch converter or bracket lists the
  3.5-inch drive types it fits (`[3.5-inch SATA, 3.5-inch SAS]`), and its inner bay lists the 2.5-inch drive types it
  holds. Drive sleds and caddies that do not change the drive size are not modeled.
- **Risers and carrier cards** are module types when the system offers alternatives (for example a riser with one x16
  slot or two x8 slots). The board connector gets a manufacturer bay type and the riser carries standard PCIe or M.2
  bays. A fixed riser is not modeled; its slots go directly on the device.
- **Drive backplanes** are module types when a server offers several of them; the backplane module carries the drive
  bays. A fixed layout keeps its drive bays on the device.
- **Front bays**: `3.5-inch front bay` and `5.25-inch front bay` are front-accessible mounts for optical, tape and floppy
  drives, card readers, panels and adapters. `1.8-inch drive bay` and `5.25-inch drive bay` are internal mounts.

For the design reasoning, see the [bay type design notes](../design/modules/bay-types.md).
