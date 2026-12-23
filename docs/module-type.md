# Module Type Definitions

Each definition **must** include at minimum the following fields:

- `manufacturer`: The name of the manufacturer which produces this device type.
  - Type: String
- `model`: The model number of the device type. This must be unique per manufacturer.
  - Type: String

**Note: We are asking that new modules also include the following optional fields where possible: `airflow`, `weight` and `weight_unit`.**

The following fields may **optionally** be declared:

- `profile`: A declaration of the module profile for the device, only the default Netbox Module Profiles are supported. (**Default: None**)
  - Type: String
  - Options:
    - `CPU`
    - `Fan`
    - `GPU`
    - `Hard disk`
    - `Memory`
    - `Power supply`
    - `Expansion card`
    - `Transceiver`
- `attribute_data`: This is for the data associated with the module profile.
  - Type: Object
  - Options:
    - For: `profile: CPU`
      - `architecture` Type: string
      - `cores` Type: integer
      - `speed` Type: number
    - For: `profile: Fan`
      - `rpm` Type: integer
    - For: `profile: GPU`
      - `gpu` Type: string
      - `interface` Type: string (Options: `PCIe 4.0`, `PCIe 4.0 x8`, `PCIe 4.0 x16`, `PCIe 5.0 x16`)
      - `memory` Type: integer **Required**
    - For: `profile: Hard disk`
      - `size` Type: integer
      - `speed` Type: integer
      - `disk_type` Type: string (Options: `HD`, `SSD`, `NVME`) **Required**
    - For: `profile: Memory`
      - `class` Type: string (Options: `DDR3`, `DDR4`, `DDR5`) **Required**
      - `data_rate` Type: integer
      - `ecc` Type: boolean
      - `size` Type: integer **Required**
    - For: `profile: Power supply`
      - `wattage` Type: integer
      - `hot_swappable` Type: boolean **Required**
      - `input_current` Type: string (Options: `AC`, `DC`) **Required**
      - `input_voltage` Type: number **Required**
    - For: `profile: Expansion card`
      - `bandwidth` Type: integer
      - `connector_type` Type: string
    - For: `profile: Transceiver`
      - `form_factor` Type: string
      - `media` Type: string
      - `phy` Type: string
      - `data_rate` Type: string
      - `reach` Type: number
      - `connector_type` Type: string
  - :test_tube: Example:

    ```yaml
    profile: Power supply
    attribute_date:
      wattage: 550
      hot_swappable: true
      input_current: AC
      input_voltage: 240
    ```

- `part_number`: An alternative representation of the model number (e.g. a SKU). (**Default: None**)
  - Type: String
  - :test_tube: Example: `part_number: D109-C3`
- `airflow`: A declaration of the airflow pattern for the device. (**Default: None**)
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
- `comments`: A string field which allows for comments to be added to the device. (**Default: None**)
  - Type: String
  - :test_tube: Example: `comments: This is a comment that will appear on all NetBox devices of this type`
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
