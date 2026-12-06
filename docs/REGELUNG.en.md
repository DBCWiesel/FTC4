# Control via Home Assistant — field report

🇬🇧 English · 🇩🇪 [Deutsch](REGELUNG.md)

An example of how an FTC4 with underfloor heating can be run from Home
Assistant. The interface to the heat pump is the ESPHome firmware
**[gekkekoe/esphome-ecodan-hp](https://github.com/gekkekoe/esphome-ecodan-hp)**.
Its own control features (auto-adaptive, short-cycle mitigation) are **not**
used here. All logic lives in HA automations.

Not a ready-made package but a field report. Values and thresholds fit this
one unit (EHST20C-YM9EB / PUHZ-SHW112YHA) and house.

## Goal

Long heating runs **without a single short-cycle stop**, because this unit
already has a high number of starts over its lifetime. The heat pump should
only switch off at the end of a run. Stops that cannot be avoided, and are
fine, are defrosts (~1 min) and the switch-over between DHW and heating.

## Why via Home Assistant

Written from the perspective of a master heating installer (German
"SHK-Meister"). The heat pump came with the house I bought and, like many
installations, is oversized for the actual heat demand. Out of the box it
therefore cycled a lot.

For such a system, control via Home Assistant is in my view the best
approach:

- Changes to the logic are quick to make and test, without the service menu
  and without a service technician on site.
- It allows economical operation with far fewer starts (no short-cycling),
  without rebuilding the hydraulics or replacing the unit.

Many people probably have the same problem with an oversized heat pump. The
building blocks below can be transferred to other FTC-based systems;
thresholds and limits have to be adapted to your own installation.

## Building blocks

### 1. Flow temperature mode instead of the compensation curve

Zone 1 is set to "flow temperature" on the panel. In this mode the flow
setpoint can be written from HA (see [`CN105.en.md`](CN105.en.md)). With the
compensation curve this did not work.

### 2. Hard blocking via IN1

Instead of Server Control, which had no effect in compensation-curve mode, a
PC817 optocoupler on the room-thermostat input IN1 (terminal TBI.1, 1 = +,
2 = −) blocks heating. It is driven from GPIO4 of the same ESP as a plain
`gpio` switch:

```yaml
switch:
  - platform: gpio
    pin: GPIO4
    id: in1_sperre
    name: "Zone 1 Heizen sperren (IN1)"   # "zone 1 block heating"
    restore_mode: RESTORE_DEFAULT_OFF
```

The FTC4 reacts with a delay of about 2.5 min. With IN1 blocked, the heating
pump stops as well. A DHW charge still runs with IN1 blocked.

### 3. Planning the heating run

Once a day, HA calculates the heat demand (kWh) for the day from the weather
forecast and a learned heat-loss value, and picks the cheapest start time (PV
surplus, low tariff). The run then continues until the budget is reached or a
room hits the over-temperature limit. The average heating output is
re-learned after every run.

### 4. Flow setpoint tied to compressor frequency

The core of the anti-cycling. The FTC4 switches off when the compressor sits
at its lower modulation limit and the flow temperature still rises above the
setpoint. HA detects this situation beforehand:

- **Prevent (every minute):** compressor on for ≥ 10 min, pump in heating,
  no defrost for 10 min. If the frequency is on a plateau (over 5 min
  max − min ≤ 2 Hz, below a reserve of 46 Hz) and the flow temperature is
  ≥ 0.5 K above setpoint, the setpoint is raised by **+1 K** (at most 36 °C,
  no sooner than 10 min after the last change). The old setpoint is stored as
  the "cycling limit" for this run.
- **Learn the minimum:** the actual lower frequency limit is learned along
  the way, here 36 Hz.
- **Lower (every 15 min):** if the 30-min average frequency is ≥ 46 Hz, with
  no stop and no change for 60 min and no defrost for 40 min, the setpoint is
  lowered by **−1 K** (not below 30 °C, not onto the cycling limit).
- **End of run:** the base value for the next run is learned from setpoint
  and cycling limit, and the setpoint is set to this base value.

Result of the first runs: no short-cycle stop. The only compressor stops were
defrosts and the DHW/heating switch-over.

### 5. Domestic hot water

Because the DHW target cannot be written on the FTC4 (see
[`CN105.en.md`](CN105.en.md)), HA starts the charge with "Force DHW" and
switches it off again at the target value, which ends the charge.

- Time from the planning: the warmest hour or an hour with PV surplus, not in
  the high tariff, preferably before the heating run.
- Dynamic target, only as high as needed, learned from consumption.
- Safety: tank below 35 °C for 5 min → charge immediately.

This replaces the DHW time window on the panel; it is switched off once the
ESP fallback (section 6) has been tested.

### 6. Fallback in the ESP

If Home Assistant fails, the ESP takes over after 30 min: IN1 released with
an over-temperature limit on the room sensor, DHW below 35 °C up to 45 °C.
See [`../esphome/rueckfall.yaml`](../esphome/rueckfall.yaml) (comments in
German).
