# Walkthroughs

Worked examples that model a real device from its datasheet to a finished, validated definition. Each one follows the
same steps and explains the decisions along the way. Field-by-field reference is in the [main README](../../README.md);
module rules are in [Module bay types](../modules/bay-types.md).

| Walkthrough | Device | Highlights |
| --- | --- | --- |
| [Server: Dell PowerEdge R760](server-dell-poweredge-r760.md) | 2U rack server | Sockets and memory, risers and drive backplanes that vary by configuration |
| [Switch: Extreme Networks 7520-48Y-8C](switch-extreme-7520-48y-8c.md) | 1U data center switch | Hot-swap PSUs and fans, transceiver cages, port names that match the OS |

## The steps

1. **Gather sources.** The manufacturer's datasheet or spec sheet, and the installation or service manual. The manual
   usually has the part names, slot numbering and port labels that the datasheet leaves out.
2. **Create the file.** `device-types/<Manufacturer>/<model or part number>.yaml`, with the required fields and the
   recommended `airflow`, `weight` and `weight_unit`.
3. **Add the fixed components.** Console and management ports, built-in network ports, and any power inputs that are not
   on a removable power supply. Name them the way the device labels them or the operating system reports them.
4. **Add module bays for the replaceable parts.** Power supplies, fans, CPUs, memory, expansion slots, drive bays and
   transceiver cages. Each bay lists the bay types it accepts.
5. **Add images** if you have them: `elevation-images/<Manufacturer>/<slug>.front.png` and `.rear.png`, then set
   `front_image` and `rear_image`.
6. **Validate.** Run `pre-commit run` on your staged files. It checks YAML formatting, the schema, slugs and filenames,
   and that every bay type reference resolves.

## Fixed component or module bay?

A part becomes a module bay when it can be removed and replaced in the field, and either it is worth tracking (a power
supply, a CPU, a drive) or the choice of part changes what the device can do (a riser, a backplane, a transceiver).
Everything soldered to the board, or never replaced, is a fixed component on the device. When in doubt, look at the
spare parts list: anything with its own part number there is a module candidate.
