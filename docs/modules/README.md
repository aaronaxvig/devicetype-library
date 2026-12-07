# Modules

How to define modules in the library. For the reasoning behind the design, see
the [module design notes](../design/modules/README.md).

| Document | Covers |
| --- | --- |
| [Module type definitions](module-types.md) | Fields of a module type file, including `profile` and `attribute_data` |
| [Module type profiles](type-profiles.md) | The attributes each profile accepts |
| [Module bay types](bay-types.md) | Declaring what a bay accepts and what a module fits |
| [Module type images](images.md) | Rules for module images |
| [Walkthroughs](../walkthroughs/README.md) | Worked examples: a server and a switch modeled end to end |

Related files and folders:

- `module-types/<manufacturer>/` holds module type definitions.
- `module-type-profiles/` holds the library's profiles, as YAML files that
  import into NetBox directly.
- `module-bay-types/` holds bay type definitions.
- `module-images/<manufacturer>/` holds module images.
