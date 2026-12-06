# FTC4-Analyzer

🇬🇧 English · 🇩🇪 [Deutsch](README.de.md)

Tools and notes for the **Mitsubishi Ecodan FTC4 controller**:

1. **Decode the SD card** — configuration (`*.DAT`) and operation logs
   (`*.LOG`), 512 bytes each. This is the core of the repository.
2. **CN105 observations and control via Home Assistant** — notes from
   running the ESPHome firmware
   **[gekkekoe/esphome-ecodan-hp](https://github.com/gekkekoe/esphome-ecodan-hp)**.
   The CN105 protocol and decoding come from that project; this repository
   does **not** develop the firmware.

Plain Python 3.9+, no dependencies (only `rc_settings` needs `xlrd`).
Code comments and command-line output are in German.

## Contents

```
src/decode_all.py                    whole card dump -> one text file
src/log_decoder.py                   LOG/*.LOG: report, diff, time series
src/dat_decoder.py                   SETTING/*.DAT: records, schedules
src/rc_settings.py                   settings named via the vendor table
src/ha_correlate.py                  log fields <-> Home Assistant sensors
src/temperature_decoder.py           arithmetic layer: temperature encodings
tools/ha_export.sh                   export sensor history from Home Assistant
tests/                               287 tests

docs/LOG_FORMAT.en.md                LOG format: layout and field mapping
docs/DAT_FORMAT.en.md                DAT format: record structure
docs/TEMPERATURE_DECODING.en.md      temperature encodings at a glance
docs/SD_TOOL.en.md                   what the vendor tool reveals
docs/HOME_ASSISTANT.en.md            get values from HA and map log fields
docs/CN105.en.md                     CN105 observations (gekkekoe firmware)
docs/REGELUNG.en.md                  control via Home Assistant
esphome/rueckfall.yaml               ESP fallback when HA is down
```

Every document exists in German (`*.md`) and English (`*.en.md`).

## Quick start

```bash
git clone https://github.com/DBCWiesel/FTC4.git
cd FTC4
python3 -m src.decode_all /path/to/card-dump -o ftc4.txt --csv series.csv
```

The card dump is a copy of the FTC4's SD card with the folders `SETTING/` and
`LOG/`. The result is one plain-text report: configuration record by record,
logs as a time series with changing and constant fields, plus the first and
last log in detail.

## Reading log files

```bash
python3 -m src.log_decoder data/logs                      # plain-text report
python3 -m src.log_decoder a.LOG b.LOG --diff             # changes only
python3 -m src.log_decoder data/logs --csv series.csv     # time series for Excel/HA
python3 -m src.log_decoder data/logs --json               # machine-readable
python3 -m src.log_decoder a.LOG --names names.json       # your own field names
```

A directory is read at its own level only, not recursively, so pass the day
folders one by one. The 512-byte logs contain a timestamp, a checksum and
temperatures in two encodings (`LE16/100` and `byte/2−40`). `TEST.LOG` is just
the SD card write test and is skipped.
Details: [`docs/LOG_FORMAT.en.md`](docs/LOG_FORMAT.en.md).

## Reading configuration files

```bash
python3 -m src.dat_decoder data                 # all DAT files
python3 -m src.dat_decoder data/HT\&CL.DAT --alle
python3 -m src.dat_decoder data --json
```

(`--alle` = all records.) Details: [`docs/DAT_FORMAT.en.md`](docs/DAT_FORMAT.en.md).

## Naming settings

With the definition table shipped with the vendor's SD_TOOL:

```bash
pip install xlrd
python3 -m src.rc_settings /path/SD_TOOL/Teigi/RCSetting_EN.xls data
```

Lists title, raw value, derived value and documented range for each entry.
Details: [`docs/SD_TOOL.en.md`](docs/SD_TOOL.en.md).

## Mapping log fields via Home Assistant

If you have an ESPHome module on the heat pump, the log fields can be matched
against the HA sensors automatically:

```bash
python3 -m src.ha_correlate ha.json data/logs --namen names.json
python3 -m src.log_decoder data/logs --names names.json
```

The time offset between HA (UTC) and the FTC4 (local time) is detected
automatically. Exporting from HA: [`docs/HOME_ASSISTANT.en.md`](docs/HOME_ASSISTANT.en.md).

## Converting temperatures (Python)

```python
from pathlib import Path
from src.temperature_decoder import TemperatureDecoder

TemperatureDecoder.decode_setpoint(0x4C)    # setpoint LO/2 − 20 -> 18.0
TemperatureDecoder.decode_outdoor(90)       # outdoor  LO/2 − 40 -> 5.0
TemperatureDecoder.encode_setpoint(18.0)    # -> 76

data = Path("data/HT&CL.DAT").read_bytes()
TemperatureDecoder.extract_setpoints(data)
# {'ht_cl_r02': 18.0, 'ht_cl_r03': 30.0, ...}  neutral keys per record
TemperatureDecoder.validate_setpoints(data)
# {'ok': True, 'issues': [], 'setpoints': {...}}
```

Command line: `python3 -m src.temperature_decoder data/HT\&CL.DAT` first checks
the decoding against known device values, then lists setpoints and offsets
that look like temperatures. Details:
[`docs/TEMPERATURE_DECODING.en.md`](docs/TEMPERATURE_DECODING.en.md).

## CN105 and control via Home Assistant

Besides the SD card, the FTC4 provides live data on its CN105 serial port.
Here the firmware
[gekkekoe/esphome-ecodan-hp](https://github.com/gekkekoe/esphome-ecodan-hp)
runs on an ESP32-S3 for that.

- [`docs/CN105.en.md`](docs/CN105.en.md) — what was observed on one FTC4 with
  this firmware: which panel values are transmitted, what can be written,
  pitfalls when capturing.
- [`docs/REGELUNG.en.md`](docs/REGELUNG.en.md) — field report: underfloor
  heating without short-cycle stops, blocking via IN1, DHW planning.
- [`esphome/rueckfall.yaml`](esphome/rueckfall.yaml) — fallback in the ESP
  when Home Assistant is down (comments in German).

## Tests

```bash
pip install -e ".[dev]"
pytest
```

Tests against real device data (`TestAgainstRealDeviceData`,
`TestAgainstRealLogs`) run automatically once the files are present locally in
`data/` or `data/logs/`; otherwise they are skipped. The DAT and LOG files
themselves are excluded from the repository via `.gitignore`.

## What is known

| Statement | Status |
|-----------|--------|
| Checksum: sum of all 512 bytes = 0 mod 256, in DAT **and** LOG | confirmed on 484 files |
| DAT: 3-byte records `[TYPE][HI][LO]` | confirmed, 11/11 files |
| DAT: byte numbers in the vendor table are multiples of 3 | confirmed |
| DAT: type `0f` with HI=0 = single value | confirmed against device values |
| DAT: setpoint temperature = `LO/2 − 20`, outdoor `LO/2 − 40` | confirmed against the vendor export |
| DAT: type `03`/`04` = BCD number / BCD time | confirmed on 9 values |
| DAT: `ff ff` = unused entry | confirmed |
| DAT: 35 time slots per SCH file = 7 days × 5 | confirmed |
| LOG: timestamp `YY MM DD HH MM`, midnight as hour 24 | confirmed on 473 logs |
| LOG: `LE16/100` and `byte/2−40` as temperature | confirmed against HA sensors |
| LOG: 13 temperature columns + 7 digital inputs named | vendor table, 11 of them cross-checked |
| LOG: 20 named columns against the vendor export | identical over 471 timestamps |
| DAT: `celsius = raw * 0.5` (earlier assumption) | **disproved**, 20 K too high |
| DAT: setpoints in HT&CL.DAT at offset `0x02`/`0x04` (earlier assumption) | **disproved** |
| Meaning of the remaining log fields and most DAT records | **open** |
| Encoding of type `06` time slots and type `02` heating-curve points | **open** |

## Disclaimer

Unofficial hobby project, not affiliated with Mitsubishi Electric. Use at your
own risk — especially when writing files back to the SD card or interfering
with the heat pump controller.
