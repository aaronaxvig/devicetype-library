# NetBox Device Type Library

## About this Library

This library is intended to be used for populating device types in [NetBox](https://github.com/netbox-community/netbox).
It contains a set of device type definitions expressed in YAML and arranged by manufacturer. Each file represents a
discrete physical device type (e.g. make and model). These definitions can be loaded into NetBox instead of creating
new device type definitions manually.

If you would like to contribute to this library, please read through our [contributing guide](CONTRIBUTING.md) before
submitting content.

If you would like to automate the import of these devicetype template files, there is a NetBox Community python script
that will check for duplicates, allow you to selectively import vendors, etc. available here [netbox-community/Device-Type-Library-Import](https://github.com/netbox-community/Device-Type-Library-Import).

## Documentation

| Page | Covers |
| --- | --- |
| [Device types](docs/device-type.md) | Fields for files in `device-types/` |
| [Module types](docs/module-type.md) | Fields for files in `module-types/`, including module profiles |
| [Module bay types](docs/module-bay-type.md) | Generic and proprietary bay types, and how to name them |
| [Rack types](docs/rack-type.md) | Fields for files in `rack-types/` |
| [Components](docs/components.md) | Interfaces, power ports, module bays and other parts of a definition |
| [Module images](docs/module-images.md) | Images for files in `module-types/` |
| [Validation](docs/validation.md) | Pre-commit hooks and the checks that run on a PR |
