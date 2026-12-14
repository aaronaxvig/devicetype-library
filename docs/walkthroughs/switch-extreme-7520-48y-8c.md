# Walkthrough: Extreme Networks 7520-48Y-8C

The 7520-48Y-8C is a 1U data center switch: 48 SFP28 ports, 8 QSFP28 ports, an RJ-45 console and management port, two
hot-swap power supplies and six hot-swap fans. Most of what makes a switch useful to model, its ports, depends on the
transceivers plugged into it.

Result: [`device-types/Extreme Networks/7520-48Y-8C.yaml`](../../device-types/Extreme%20Networks/7520-48Y-8C.yaml)

## 1. Gather sources

- **Data sheet.** Port counts and speeds, dimensions and weight.
- **Quick reference or hardware guide.** Power supply and fan part numbers, airflow options, port numbering and which
  ports support breakout.

## 2. Create the file

```yaml
---
manufacturer: Extreme Networks
model: 7520-48Y-8C
slug: extreme-networks-7520-48y-8c
part_number: 7520-48Y-8C
u_height: 1
weight: 7.58
weight_unit: kg
is_full_depth: true
comments: |
  [Extreme Networks 7520 Data Sheet](https://extr-p-001.sitecorecontenthub.cloud/api/public/content/b5da59835f5d4d10b740208284c8bc09?v=9df9bc2b)
  [Power supply and fan options](https://documentation.extremenetworks.com/hw_qrg/7520_QuickReference.pdf)
```

The manufacturer folder is `device-types/Extreme Networks/`, and the slug prefix is the manufacturer slugified
(`extreme-networks-`).

There is no `airflow` on the device. The 7520 ships front-to-rear or rear-to-front depending on which power supplies
and fans are fitted, so airflow is set on those modules instead.

## 3. Fixed components

Only the ports that are always there go on the device:

```yaml
console-ports:
  - name: Console
    type: rj-45
interfaces:
  - name: Management
    type: 1000base-t
    mgmt_only: true
```

The 56 data ports are not listed here. They are cages, and what each port is depends on the transceiver in it (step 4).

There are no `power-ports` either: the power supplies are hot-swap modules that bring their own.

## 4. Module bays

### Power supplies and fans

The PSU and fan slots are Extreme-specific, so their bay types live under `module-bay-types/Extreme Networks/`. Name a
proprietary bay type for the slot family, not one switch: the same 800 W supplies fit the 7520 and 7720, and the same
fan fits eight switch families, so each family shares one bay type.

```yaml
module-bays:
  - name: PSU1
    position: '1'
    module_bay_types: [XN-PWR-800W]
  - name: PSU2
    position: '2'
    module_bay_types: [XN-PWR-800W]
  - name: Fan bay 1
    position: '1'
    module_bay_types: [XN-FAN-001]
```

A power supply module carries the Power supply profile, its airflow, and its power port. `{module}` in a component name
becomes the bay's position, so the supply in PSU1 gets a power port named `1`:

```yaml
# module-types/Extreme Networks/XN-ACPWR-800W-F.yaml
manufacturer: Extreme Networks
model: XN-ACPWR-800W-F
module_bay_types: [XN-PWR-800W]
profile: Power supply
attribute_data:
  power_w: 800
  hot_swappable: true
  input_voltage_range: ["100-140 VAC", "200-240 VAC"]
airflow: front-to-rear
power-ports:
  - name: '{module}'
    type: iec-60320-c14
    maximum_draw: 800
```

The rear-to-front version (`XN-ACPWR-800W-R`) fits the same bay type; airflow is a property of the module, not the bay.

### Transceiver cages

SFP and QSFP cages are industry standards, so their bay types have no manufacturer. Each cage lists every form factor it
accepts, so an SFP28 cage also takes SFP+ and SFP optics:

```yaml
  - name: Transceiver bay 1
    position: '1'
    module_bay_types: [SFP, SFP+, SFP28]
  - name: Transceiver bay 49
    position: '49'
    module_bay_types: [QSFP+, QSFP28]
    description: Supports 4x10G or 4x25G breakout in Switch Engine; unpartitioned by default
```

Name the bays `Transceiver bay N`, not `SFP28 bay N`. The bay types already record the form factor, and a cage that
takes several form factors has no single right one to put in the name.

Choose `position` so that `{module}` produces the port name the operating system uses. Switch Engine numbers the ports
1 to 56, so the positions are `'1'` to `'56'`. Breakout support is a software setting, so it goes in the description.

The interface is defined on the transceiver:

```yaml
# module-types/Extreme Networks/25G-SR-SFP100M.yaml
manufacturer: Extreme Networks
model: 25G-SR-SFP100M
module_bay_types: [SFP28]
profile: Transceiver
attribute_data:
  reach_m: 100
  wavelengths_nm: [850]
interfaces:
  - name: '{module}'
    type: 25gbase-sr
```

Installing this optic in Transceiver bay 1 creates interface `1` with type `25gbase-sr`. The interface type records what the
port actually runs. The same cage might hold a 10GBASE-SR, 25GBASE-SR or 1000BASE-T module, and a fixed interface on
the device could not know which. The trade-off is that an empty cage has no interface until a transceiver is installed.

## 5. Images

None yet. Add `elevation-images/Extreme Networks/extreme-networks-7520-48y-8c.front.png` (and `.rear.png`) and set
`front_image: true` (and `rear_image: true`).

## 6. Validate

```shell
git add "device-types/Extreme Networks/7520-48Y-8C.yaml"
pre-commit run
```

Bay type references resolve under the device's own manufacturer first, then among bay types with no manufacturer. So
`XN-PWR-800W` must exist under `Extreme Networks`, and `SFP28` must exist with no manufacturer.

## The result

```text
7520-48Y-8C
├── Console, Management .... fixed
├── PSU1, PSU2 ............. XN-PWR-800W       ← XN-ACPWR-800W-F → power port 1, 2
├── Fan bay 1–6 ............ XN-FAN-001        ← XN-FAN-001-F
├── Transceiver bay 1–48 ... SFP, SFP+, SFP28  ← 25G-SR-SFP100M → interface 1 (25gbase-sr)
└── Transceiver bay 49–56 .. QSFP+, QSFP28     ← 100G-SR4-QSFP100M → interface 49 (100gbase-sr4)
```
