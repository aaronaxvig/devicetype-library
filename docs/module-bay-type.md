# Module Bay Types

A module bay type provides a way of specifying compatibility between module bays and module types.  There are two varieties:

- **Industry-standard slots ("generic")** Transceiver cages, CPU sockets, DIMM slots, drive bays, M.2, and PCIe slots have no `manufacturer`. Put them in the `module-bay-types/Generic` folder.  Examples:
  - QSFP28
  - M.2 2280 M-key
  - LGA 4677
  - AM5
- **Proprietary slots** that only one manufacturer's modules fit, such as a vendor's power supply or line card slot, set `manufacturer`. Put them in `module-bay-types/<Manufacturer>/`.

The slug and the file name are both made from the bay type's name: lowercase it, spell out `+` as `plus` and `&` as `and`, and replace each run of other characters that aren't letters or digits with one hyphen. A bay type with a manufacturer puts the manufacturer, slugified the same way, in front of its slug. Case in the file name should match common usage--not necessarily lower case like the slug.

| Name | Manufacturer | Slug | File |
| --- | --- | --- | --- |
| `SFP+` | | `sfp-plus` | `Generic/sfp-plus.yaml` |
| `M.2 2280 M-key` | | `m-2-2280-m-key` | `Generic/m-2-2280-m-key.yaml` |
| `MX304-PSU` | Juniper | `juniper-mx304-psu` | `Juniper/mx304-psu.yaml` |
| `R760 Riser 1` | Dell | `dell-r760-riser-1` | `Dell/R760-Riser-1.yaml` |

A bay type is matched by name, either among the device's or module's own manufacturer's bay types or among those with no manufacturer. Compatibility with more than one bay type should be designated with multiple bay types **on the module bay**: `module_bay_types: [SFP, SFP+]` or `module_bay_types: [PCIe x8, PCIe x4, PCIe x1]`.  Transceivers, SSDs, and PCIe cards should mostly only have one module bay type.
