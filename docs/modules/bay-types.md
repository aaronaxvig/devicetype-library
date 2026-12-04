# Module Bay Types

A module bay type is a name for a kind of slot. A device's module bay lists the bay types it accepts, and a module type
lists the bay types it fits. A module can be installed into a bay when the two lists share at least one bay type. NetBox
enforces this when a module is installed, so the library does not record which modules belong in which devices. It only
keeps the vocabulary consistent: every `module_bay_types` reference must resolve to a defined bay type.

## Where definitions live

```text
module-bay-types/<group>/<bay-type>.yaml                  # no manufacturer
module-bay-types/<group>/<Manufacturer>/<bay-type>.yaml   # proprietary bay
```

The `<group>` folders (`cpu`, `memory`, `transceiver`, and so on) are only a way of organizing files. They do not affect
validation, and a bay type may suit modules from several profiles. A PCIe bay accepts accelerators, network adapters and other expansion cards alike.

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
- The filename is the local part of the slug (`mx304-fan.yaml`), whether or not the bay type has a manufacturer.
  Manufacturer-specific bay types live in their manufacturer's folder.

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
288-pin` and `DDR4 UDIMM 288-pin`), and a bay should list only what it genuinely accepts. A plain `2.5-inch drive bay`
takes SATA or SAS drives, while NVMe drives need a bay such as `U.2` or `M.2 2280 M-key`.

For the design reasoning, see the [bay type design notes](../design/modules/bay-types.md).
