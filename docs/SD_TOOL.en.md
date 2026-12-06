# What the vendor tool reveals

🇬🇧 English · 🇩🇪 [Deutsch](SD_TOOL.md)

The official **SD_TOOL** (Ecodan SD tool, ver. 8.02) ships its own definition
tables under `Teigi/`. They answer two questions that could not be settled
from the binary files alone.

The files are **not** in this repository; they belong to the tool. The
modules read them at runtime from your own installation.

## 1. Column layout of the log files

`Teigi/ItemSetting_EN.xls` names the columns of the CSV export,
`Graph_Info1.txt` assigns the same column numbers to the temperature curves,
and `OPELOG_sample.csv` shows a fully decoded day.

The anchoring to byte offsets comes from three sensors that were already
established via the Home Assistant matching (outdoor, flow, return). After
that the whole block fits without gaps:

| Offset | Column | Name |
|--------|--------|------|
| `0x05a` | Data78 | Room temperature (TH1a) |
| `0x05c` | Data79 | Room temperature zone 2 (TH1b) |
| `0x061` | Data82 | Refrigerant liquid (TH2) |
| `0x064` | Data84 | Outdoor temperature (TH7) |
| `0x065` | Data85 | Flow temperature (THW1) |
| `0x068` | Data87 | Return temperature (THW2) |
| `0x06b` | Data89 | DHW tank (THW5) |
| `0x06e` | Data91 | Flow zone 1 (THW6) |
| `0x071` | Data93 | Return zone 1 (THW7) |
| `0x074` | Data95 | Flow zone 2 (THW8) |
| `0x077` | Data97 | Return zone 2 (THW9) |
| `0x07a` | Data99 | Boiler flow (THWB1) |
| `0x07d` | Data101 | Boiler return (THWB2) |
| `0x080`–`0x086` | Data103–109 | Digital inputs IN1, IN6, IN2, IN3, IN7, IN4, IN5 |

A strong indication for the anchoring: in the vendor's sample log the six
records zone 1 / zone 2 / boiler read `25, 11, 25, 11, 25, 11, 25, 11,
25, 2, 25, 2`, exactly the same pattern as in our dump.

**Important:** the vendor does not name all columns by far. `Data72`–`Data77`,
`Data80`, `Data81`, `Data83`, `Data86`, `Data88`, `Data90` and the trailing
bytes of the records appear only as `DataNN` in the vendor's own table. These
fields therefore have no name here either.

## 2. Byte numbers of the settings files

`Teigi/RCSetting_EN.xls` (and the language variants) describe every setting
with title, unit, value range, factory default and, in the last column
`SD設定ﾌｧｲﾙBYTENo`, the **byte number in the SD settings file**.

**Every one of these byte numbers is a multiple of three.** That confirms the
3-byte record structure independently of our own analysis. A test records
this (`TestAgainstRealTable`).

The tabs correspond to the files:

| Tab | File |
|-----|------|
| 1 DHW | `DHW.DAT` |
| 2 Heating / Cooling | `HT&CL.DAT` |
| 3 Holiday | `HOL.DAT` |
| 4 Schedule timer | `SCH_*.DAT` |
| 5 Initial settings | `INIT.DAT` |
| 6 Service menu | `SER_1.DAT`, `SER_2.DAT` |

### What the table does not say

The **encoding** of the values is missing. It can be inferred from the
documented value range, though: of the possible readings, keep those that land
inside the allowed range. That is exactly what `src/rc_settings.py` does.

This is how the BCD encoding was found: type `03` records are four-digit BCD
numbers with one decimal place. `03 01 50` is the digits 0,1,5,0, i.e. 15.0.
Checked against the factory defaults: eight unchanged values in `DHW.DAT` and
`HOL.DAT` come out exactly. Type `04` is the same as a time of day: `04 13 00`
is 13:00.

## Usage

```bash
python3 -m src.rc_settings /path/SD_TOOL/Teigi/RCSetting_EN.xls data
```

Needs `xlrd` (`pip install xlrd`). The output lists raw value, derived value
and documented range for each entry. Where several readings fit, it lists all
of them instead of claiming one.

## Cross-check with the real export

Running the same card dump through the SD_TOOL gives two files that serve as
a reference:

**`OPELOG_*.csv`** — the decoded operation log, 226 columns. Over 471 common
timestamps, **all 20 named columns match** our own decoder exactly. The tool
outputs the five remaining columns (`Daten81`, `83`, `86`, `88`, `90`) as
**raw** values; the decoder now does the same and gives the temperature
reading only as a note. `tests/test_vendor_reference.py` checks this
automatically once the CSV is at `data/reference/opelog.csv`.

Careful when reading it in: the export uses German decimal commas **and** a
comma as separator. Every decimal number is split into two fields: `22,5`
becomes `22` and `5`, and so does the firmware version `12,01`.
`repair_row()` puts them back together.

**`AtwOutput_*.xls`** — the settings with factory value *and* installation
value. This is the source the encodings above were established against.

## Open points

- The encoding of the type `02` records (heating-curve points) is not known.
  A record there holds outdoor and flow temperature at once, but none of the
  readings tried matches the values the tool outputs.
- Several entries from tab 6 point to offsets beyond `SER_1.DAT`; the service
  settings are probably spread across `SER_1` and `SER_2`.
- Several `SER_1` entries do not give the tool's value under any reading. The
  byte numbers for tab 6 seem to have shifted between firmware versions.
