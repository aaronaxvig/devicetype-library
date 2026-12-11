# Module Type Definitions

Each definition **must** include at minimum the following fields:

- `manufacturer`: The name of the manufacturer which produces this module type.
  - Type: String
- `model`: The model number of the module type. This must be unique per manufacturer.
  - Type: String

**Note: We are asking that new modules also include the following optional fields where possible: `airflow`, `weight` and `weight_unit`.**

The following fields may **optionally** be declared:

- `profile`: The name of a [module profile](type-profiles.md) that classifies this module. Must match the `name` of a file in
  `module-type-profiles/`. (**Default: None**)
  - Type: String
  - Options: `Accelerator`, `CPU`, `Expansion card`, `Fan`, `Line card`, `Memory`, `Network adapter`, `Power supply`,
    `Route processor`, `Storage drive`, `Transceiver`
- `attribute_data`: The data associated with the module profile. Only allowed when `profile` is set, and validated
  against that profile's schema. See [Module profiles](type-profiles.md) for the attributes each profile accepts.
  - Type: Object
  - :test_tube: Example:

    ```yaml
    profile: Power supply
    attribute_data:
      power_w: 550
      hot_swappable: true
      input_voltage_range: [100-127 VAC, 200-240 VAC]
    ```

- `module_bay_types`: The [bay types](bay-types.md) this module fits into, by name. A module installs into any bay that
  shares at least one bay type with it. (**Default: None**)
  - Type: List of strings
  - :test_tube: Example: `module_bay_types: [SFP+]`
- `part_number`: An alternative representation of the model number (e.g. a SKU). (**Default: None**)
  - Type: String
  - :test_tube: Example: `part_number: D109-C3`
- `airflow`: A declaration of the airflow pattern for the module. (**Default: None**)
  - Type: String
  - Options:
    - `front-to-rear`
    - `rear-to-front`
    - `left-to-right`
    - `right-to-left`
    - `side-to-rear`
    - `rear-to-side`
    - `bottom-to-top`
    - `top-to-bottom`
    - `passive`
    - `mixed`
  - :test_tube: Example: `airflow: side-to-rear`
- `cooling_method`: A declaration of how the module is cooled, as introduced in NetBox 4.7. (**Default: None**)
  - Type: String
  - Options:
    - `air`
    - `liquid`
    - `hybrid`
    - `immersion`
  - :test_tube: Example: `cooling_method: liquid`
- `comments`: A string field which allows for comments to be added to the module. (**Default: None**)
  - Type: String
  - :test_tube: Example: `comments: This is a comment that will appear on all NetBox modules of this type`
- `weight`: A number representing the numeric weight value. Must be a multiple of 0.01 (2 decimal places). (**Default: None**)
  - Type: Number
  - Value: must be a multiple of 0.01
- `weight_unit`: A string defining the unit of measurement. It must be one of the supported values. (**Default: None**)
  - Type: String
  - Options:
    - `kg`
    - `g`
    - `lb`
    - `oz`

A module type can also declare the components it provides (`interfaces`, `power-ports`, and so on), using the
[component definitions](../../README.md#component-definitions). Use `{module}` in a component name to insert the
position of the bay the module is installed in.

## Interface types for transceivers and cables

Because SFP+ and similar jacks are modeled as [module bays](bay-types.md), the form-factor interface types
(`10gbase-x-sfpp`, `10gbase-x-xfp` and so on) describe a port on a device and are not used on module types. Give the
module's interface the type that matches its medium instead:

- Passive twinax direct attach copper (DAC) cables use the media-specific type, such as `10gbase-cu` (10GBASE-CU, 10GE
  DAC passive twinax) at 10G, or `25gbase-cr` and `40gbase-cr4` at higher speeds.
- Optical transceivers use the type for their optics, such as `10gbase-sr` or `10gbase-lr`.
- Copper RJ-45 transceivers use the BASE-T type, such as `10gbase-t`.

:test_tube: Example:

```yaml
module_bay_types: [SFP+]
profile: Transceiver
attribute_data:
  medium: dac
interfaces:
  - name: '{module}'
    type: 10gbase-cu
```

For further detail on these attributes, see the [schema definitions](../../schema/).
