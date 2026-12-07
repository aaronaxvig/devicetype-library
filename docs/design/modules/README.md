# Module Type Profiles — Design

Status: **pilot implemented** on branch `module-profile-reorg` (based on
`extreme-pr4578-pilot`). The directory reorg, profile files, and clean-break
data migration are committed and `pytest tests/definitions_test.py` passes.
See [Implementation notes](implementation.md) for what landed and what remains.

## Background

NetBox 4.3 introduced `ModuleTypeProfile`: a JSON-Schema-backed classification
attached to `ModuleType` via a `profile` foreign key plus a free-form
`attribute_data` object. NetBox ships eight *example* profiles as initial data
(`netbox/dcim/migrations/initial_data/module_type_profiles/`):

| Profile        | File               |
| ---------------- | -------------------- |
| CPU            | `cpu.json`         |
| Expansion card | `expansion_card.json` |
| Fan            | `fan.json`         |
| GPU            | `gpu.json`         |
| Hard disk      | `hard_disk.json`   |
| Memory         | `memory.json`      |
| Power supply   | `power_supply.json` |
| Transceiver    | `transceiver.json` |

Upstream position (netbox-community/netbox#20070, Jeremy Stretch):

> The profiles we ship with NetBox are solely intended to provide examples;
> they are not meant to serve as a canonical reference in any respect. The
> device type library would be a more suitable home for these.

This document sketches the devicetype-library stepping into that role:

1. A new `module-type-profiles/` directory holding **canonical, library-curated
   profiles** as first-class objects.
2. Dropping the `Generic` manufacturer from `module-bay-types/`:
   industry-standard bay types have no manufacturer and sit at the root.
3. Replacing the hardcoded profile enum and duplicated `$defs` in
   `schema/moduletype.json` with **dynamic validation against the profile
   files themselves**.

## Contents

| Document | Covers |
| --- | --- |
| [Module bay types](bay-types.md) | Relationship model, compatibility and slug rules, directory layout, manufacturer convention, the Supermicro example |
| [Profile schemas](profile-schemas.md) | Profile file format, design principles, NetBox form constraints, unit suffixes, profile adoption, the CPU core-flavor decision |
| [Profile reference](profile-reference.md) | Per-profile notes and decisions, and the comparison with NetBox's in-box profiles |
| [Accelerators and network adapters](accelerators-and-adapters.md) | `Accelerator` and `Network adapter` profiles, module migration and accelerator bay types |
| [Implementation notes](implementation.md) | Tooling changes, open questions, pilot status, testing notes, open items |
