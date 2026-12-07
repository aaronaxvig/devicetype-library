# Walkthrough: Extreme Networks 7520-48Y-8C

The 7520-48Y-8C is a 1U switch with 48 SFP28 ports, 8 QSFP28 ports, two hot-swap power supplies and six fan modules.
It shows proprietary bays shared across a product family, combo transceiver cages, and ports whose interfaces come from
the transceiver installed in them.

Files:

- Device: [`device-types/Extreme Networks/7520-48Y-8C.yaml`](../../../device-types/Extreme%20Networks/7520-48Y-8C.yaml)
- Extreme bay types: [`module-bay-types/Extreme Networks/`](../../../module-bay-types/Extreme%20Networks/)
  (`xn-pwr-800w`, `xn-fan-001`)
- Modules: `module-types/Extreme Networks/` (power supplies, fans, transceivers)

The finished install tree:

```text
7520-48Y-8C
├── PSU1, PSU2 ............ XN-PWR-800W       ← XN-ACPWR-800W-F (Power supply profile)
├── Fan bay 1–6 ........... XN-FAN-001        ← XN-FAN-001-F
├── SFP28 bay 1–48 ........ SFP, SFP+, SFP28  ← 25G-SR-SFP100M, 10301, … (Transceiver profile)
└── QSFP28 bay 49–56 ...... QSFP+, QSFP28     ← 100G-SR4-QSFP100M, …
```

## 1. Power supplies and fans: proprietary bay types shared across a family

Extreme's PSU and fan slots are vendor-specific, so their bay types live under `module-bay-types/Extreme Networks/` and
carry the manufacturer. Name a proprietary bay type for the slot, not for one switch: the same 800 W supplies fit the
7520 and 7720, and the same fan module fits eight switch families. Every device with that slot references one bay type:

```yaml
# module-bay-types/Extreme Networks/xn-pwr-800w.yaml
name: XN-PWR-800W
slug: extreme-networks-xn-pwr-800w
manufacturer: Extreme Networks
description: Extreme XN 800W AC or DC power supply slot compatibility
```

```yaml
# device
module-bays:
  - name: PSU1
    position: '1'
    module_bay_types: [XN-PWR-800W]
```

Each power supply lists the bay type, carries the Power supply profile, and defines its own power port. `{module}`
becomes the bay's position, so the supply in PSU1 has a power port named `1`:

```yaml
# module-types/Extreme Networks/XN-ACPWR-800W-F.yaml
model: XN-ACPWR-800W-F
profile: Power supply
attribute_data:
  power_w: 800
  hot_swappable: true
  input_voltage_range: ["100-140 VAC", "200-240 VAC"]
module_bay_types: [XN-PWR-800W]
airflow: front-to-rear
power-ports:
  - name: '{module}'
    type: iec-60320-c14
    maximum_draw: 800
```

Airflow direction is a property of the module (`-F` front-to-rear, `-R` rear-to-front), not of the bay, so both
variants fit the same bay type. The bay type name needs no airflow suffix.

The bay type's manufacturer only describes who owns the slot design. Bay type references are looked up under the
device's own manufacturer first, then among bay types with no manufacturer, so an Extreme device finds Extreme bay
types by name.

## 2. Transceiver cages: standard types, combo lists

SFP and QSFP cages are industry standards, so their bay types have no manufacturer. A cage lists every form factor it
accepts. The SFP28 cages also take SFP+ and SFP optics; the QSFP28 cages also take QSFP+:

```yaml
  - name: SFP28 bay 1
    position: '1'
    module_bay_types: [SFP, SFP+, SFP28]
  - name: QSFP28 bay 49
    position: '49'
    module_bay_types: [QSFP+, QSFP28]
```

Each transceiver lists only its own form factor, so a 10GBASE-SR SFP+ optic (`[SFP+]`) fits the SFP28 cages but not the
QSFP28 ones.

Breakout support (4 × 25G on some QSFP28 ports) goes in the bay's description. It is a software setting, not a
different cage.

## 3. Interfaces come from the transceiver

The switch device defines only its management port. Each data port's interface is defined on the transceiver module,
named `{module}`:

```yaml
# module-types/Extreme Networks/25G-SR-SFP100M.yaml
model: 25G-SR-SFP100M
profile: Transceiver
attribute_data:
  reach_m: 100
  wavelength_nm: 850
module_bay_types: [SFP28]
interfaces:
  - name: '{module}'
    type: 25gbase-sr
```

Installing this optic in SFP28 bay 1 creates interface `1` with type `25gbase-sr`. The interface type then records what
the port actually runs, which a fixed interface on the device could not know: the same cage might hold a 10GBASE-SR,
25GBASE-SR or 1000BASE-T module. This is also why the Transceiver profile records only what the interface type does not
imply (reach, wavelength, and the medium for DAC and AOC cables).

The trade-off is that an empty cage has no interface in NetBox until a transceiver is installed.

## 4. The checklist for a new switch

1. List every replaceable part: power supplies, fans, line cards or expansion modules, transceiver cages.
2. For proprietary slots, find or create a bay type under the manufacturer, named for the slot family, not the switch.
3. For cages, list every form factor the cage accepts.
4. Define port interfaces on the transceiver modules with `{module}`, and only fixed ports (management, built-in
   copper) on the device.
5. Check that each module's `module_bay_types` resolves: under the device's manufacturer or with no manufacturer.
