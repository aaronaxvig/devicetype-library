# Walkthroughs

Worked examples that model a real device from start to finish. Each one walks through the decisions in order and shows
the YAML that results. They apply the rules in [Module bay types](../modules/bay-types.md); the reasoning behind those rules is in
the [bay type design notes](../design/modules/bay-types.md).

| Walkthrough | Shows |
| --- | --- |
| [Server: Dell PowerEdge R760](server-dell-poweredge-r760.md) | CPU sockets, DIMM slots, risers and drive backplanes as modules, nested installs |
| [Switch: Extreme Networks 7520-48Y-8C](switch-extreme-7520-48y-8c.md) | Proprietary PSU and fan bays, combo transceiver cages, interfaces that come from modules |

## The questions every walkthrough answers

1. **What are the bays?** Every place a field-replaceable part goes becomes a module bay.
2. **What does each bay accept?** A bay lists every bay type it accepts. A module lists the bay types it fits, usually
   one. A module installs where the two lists share an entry.
3. **Standard or proprietary?** Industry-standard connectors (sockets, DIMM slots, PCIe, M.2, drive and transceiver
   form factors) use bay types with no manufacturer. Vendor-specific connectors (PSU and fan bays, riser connectors,
   backplane positions) use bay types under the vendor's folder.
4. **Is it a module, or part of the device?** A part is a module when it is replaceable and the choice of part changes
   what fits. A riser with several options is a module; a fixed riser is not. A drive sled is not.
5. **Where do the components live?** Interfaces, power ports and other components that come with a module are defined
   on the module type, named with `{module}` so each installed copy gets the bay's position.
