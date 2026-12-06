# FTC4 log files (*.LOG)

🇬🇧 English · 🇩🇪 [Deutsch](LOG_FORMAT.md)

Verified on **473 real logs** from a complete SD card dump
(09.09.2026 22:36 to 10.09.2026 06:26, one log per minute) and on `TEST.LOG`.

In all 473 files the checksum is correct and the header timestamp matches the
file name to the minute. Of the 512 byte offsets, exactly 22 change over the
whole period, and **every one of them lies inside the field layout**; no used
byte is left unassigned.

## TEST.LOG

16 bytes containing `00 01 02 … 0f`. This is the **write test** the FTC4
puts on the SD card, not data. The decoder recognises and skips it.

## Layout of a log file

Fixed 512 bytes, like the DAT files.

| Offset        | Content | Status |
|---------------|---------|--------|
| `0x00`–`0x04` | timestamp, one binary byte each: `YY MM DD HH MM` | **confirmed** |
| `0x05`        | constant `0x12` in both files | meaning unknown |
| `0x06`–`0x4d` | configuration flags, mostly `0x00`, identical in both files | not interpreted |
| `0x4e`–`0x5f` | 9 values `LE16 / 100` → °C | encoding confirmed |
| `0x60`–`0x64` | single values, mixed encoding | encoding confirmed |
| `0x65`–`0x7f` | 9 records of 3 bytes: `LE16/100` + 1 status byte | encoding confirmed |
| `0x80`–`0x1fe`| single parameters, mostly `0x00` | not interpreted |
| `0x1ff`       | checksum | **confirmed** |

### Timestamp

Plain binary, not BCD: `1a 09 09 16 24` → `26, 9, 9, 22, 36` → 09.09.2026
22:36. Seconds are not in the header; they come from the file name:
`223619.LOG` = 22:36:19. So the header is accurate to the minute, the file
name to the second.

**The FTC4 writes midnight as hour 24 of the previous day.** `240003.LOG`
holds `1a 09 09 18 00` = 09.09.2026 24:00, meaning 10.09.2026 00:00. A naive
`datetime` call fails on this; the decoder normalises it.

### Checksum

```
sum(all 512 bytes) mod 256 == 0
```

So `byte[0x1ff] = (-sum(byte[0..0x1fe])) mod 256`. Verified on both files.
The decoder checks this on every read; a failure means a damaged or
incompletely copied file.

## Temperature encodings

The logs use **two encodings, both different from the DAT files**:

| Name | Formula | Resolution | Range |
|------|---------|------------|-------|
| `temp_centi`  | `LE16 / 100`   | 0.01 °C | 0 … 655.35 °C |
| `temp_half40` | `byte / 2 − 40`| 0.5 °C  | −40.0 … +87.5 °C |

`temp_half40` with a zero point of −40 is the classic heat-pump encoding,
because it fits sub-zero values (outdoor temperature) into one byte.

**Important:** a DAT-file formula does not apply here. Different file types,
different encodings.

### Evidence for `temp_half40`

In the records, every LE16 value is followed by one byte. Between the two
logs both move in exactly the ratio 1 count = 0.5 °C:

| Offset | LE16 before → after | Δ | byte before → after | Δ × 0.5 °C |
|--------|---------------------|---|---------------------|------------|
| `0x61` | 24.50 → 26.00 °C | +1.50 | 125 → 128 | +1.50 |
| `0x65` | 28.00 → 28.50 °C | +0.50 | 133 → 134 | +0.50 |
| `0x68` | 27.00 → 27.50 °C | +0.50 | 131 → 132 | +0.50 |
| `0x6b` | 44.00 → 43.50 °C | −0.50 | 168 → 167 | −0.50 |

At `0x6b`/`0x6d` even the absolute values agree: `167/2 − 40 = 43.5`, exactly
the LE16 value. It is the same sensor in two resolutions.

In the last six records the status byte is constantly `11` or `2`; read as a
temperature that would be −34.5 °C / −39.0 °C. So there it is **not** a
temperature byte but a mode or status code. The decoder therefore outputs the
raw byte and only offers the temperature reading where it is plausible.

## Mapped fields

The column names come from the vendor tool (see [`SD_TOOL.en.md`](SD_TOOL.en.md)).
Eleven of them were also checked against the ESPHome history of the same night
(473 logs, 50 sensors, time offset +2 h), with a median deviation of 0.00 K.

| Offset | Encoding | Column | Name | Cross-checked |
|--------|----------|--------|------|---------------|
| `0x05a` | LE16/100 | Data78 | Room temperature (TH1a) | yes |
| `0x05c` | LE16/100 | Data79 | Room temperature zone 2 (TH1b) | – |
| `0x061` | LE16/100 | Data82 | Refrigerant liquid (TH2) | yes |
| `0x064` | byte/2−40 | Data84 | Outdoor temperature (TH7) | yes |
| `0x065` | LE16/100 | Data85 | Flow temperature (THW1) | yes |
| `0x068` | LE16/100 | Data87 | Return temperature (THW2) | yes |
| `0x06b` | LE16/100 | Data89 | DHW tank (THW5) | yes |
| `0x06e` | LE16/100 | Data91 | Flow zone 1 (THW6) | – |
| `0x071` | LE16/100 | Data93 | Return zone 1 (THW7) | – |
| `0x074` | LE16/100 | Data95 | Flow zone 2 (THW8) | – |
| `0x077` | LE16/100 | Data97 | Return zone 2 (THW9) | – |
| `0x07a` | LE16/100 | Data99 | Boiler flow (THWB1) | – |
| `0x07d` | LE16/100 | Data101 | Boiler return (THWB2) | – |
| `0x080`–`0x086` | byte | Data103–109 | Digital inputs IN1–IN7 | – |

### Corrections compared to sensor matching alone

The vendor table disproved three mappings that had come only from correlation
with Home Assistant:

| Offset | claimed before | actually |
|--------|----------------|----------|
| `0x05c` | zone 1 room temperature | **zone 2** room temperature (TH1b) |
| `0x05e` | zone 1 room temperature | `Data80`, not named by the vendor |
| `0x052` | flow temperature | `Data74`, not named; flow is `0x065` |

The reason is the same in all three cases: **a correlation cannot tell apart
two series that carry the same value.** `0x05a`, `0x05c` and `0x05e` sat at
22.50 °C all night, and `0x052` ran in step with the actual flow temperature.
All fitted equally well.

Also withdrawn: `0x06a` and `0x06d` are `Data88` and `Data90` and not named by
the vendor. That `0x06d` always carries the same value as the tank sensor
remains an observation (the vendor's sample log shows it too), but not a name.

## Observed behaviour over the night

From 473 logs, purely descriptive — no field mapping, just what the numbers
do:

| Field | Offset | 22:36 | 06:26 | Behaviour |
|-------|--------|-------|-------|-----------|
| `rec03_wert` | `0x06b` | 44.00 °C | 36.50 °C | falls steadily over the night |
| `vor01` | `0x060` | 20.0 °C | 19.0 °C | falls slowly |
| `vor03` | `0x064` | 16.0 °C | 14.0 °C | varies between 14 and 16 |
| `soll07/08/09` | `0x05a/5c/5e` | 22.50 °C | 22.00 °C | all three jump together at 01:05 |
| `soll03` = `rec01_wert` | `0x052` / `0x065` | 28.00 °C | 27.00 °C | **always** carry the same value |

Constant over the whole period: `0x04e` = 18.00 °C, `0x050` = 20.00 °C,
`0x054` = 35.00 °C, `0x056` = 43.00 °C, `0x058` = 60.00 °C and the six records
from `0x06e` at 25.00 °C each.

Notable: `0x052` and `0x065` are identical across all 473 logs, the same
quantity in two places. And `0x06b`/`0x06d` carry the same value in two
resolutions (LE16/100 and byte/2−40).

## What is NOT proven

The sensors in the table "Mapped fields" are named via the vendor table.
**The meaning of all other fields is open.** The keys in the decoder
(`soll01`, `rec03_wert`) therefore stay neutral placeholders; named fields
carry their name as `label`.

Observations without interpretation (from the first two logs, 84 minutes
apart):

- `0x58` = 60.00 °C, unchanged in both files
- `0x54` = 35.00 °C, `0x56` = 43.00 °C, unchanged
- `0x5a`/`0x5c`/`0x5e` = 22.50 °C, the same value three times
- `0x52` and `0x65` always carry the **same** value (28.00 → 28.50 °C)
- records 04–09 are all at 25.00 °C
- `0xa4` = `0xff`: as `temp_half40` the maximum of 87.5 °C, looks like
  "sensor not fitted"

## Mapping fields — the procedure

1. **Collect logs.** Several saves across the day, ideally in clearly
   different operating states (DHW charging, heating, standby).

2. **Note display values.** At least twice, read the actual values on the
   FTC4 and write them down with the time. Without this reference it does not
   work: the decoder can read numbers but cannot guess what they mean.

3. **Build a time series:**

   ```bash
   python3 -m src.log_decoder data/logs --csv series.csv
   ```

   The table shows, per column, which field moves when and how. The column
   that follows the flow temperature you read is the flow temperature.

4. **Compare two logs directly:**

   ```bash
   python3 -m src.log_decoder data/logs/223619.LOG data/logs/000047.LOG --diff
   ```

   Shows only the changes, including bytes **not** covered by any field. If
   something changes there, the layout is missing a field.

5. **Assign names** once a field is certain, without changing code:

   ```json
   { "soll06": "DHW setpoint", "rec03_wert": "Flow actual" }
   ```

   ```bash
   python3 -m src.log_decoder data/logs --names names.json
   ```

6. Once a field is permanently confirmed, set its `label` in `LOG_LAYOUT`
   (`src/log_decoder.py`).

## Open points

- Byte `0x05` = `0x12` (18): format version? number of records? Unknown.
- The block `0x06`–`0x4d` is identical in both files: either settings that did
  not change within the 84 minutes, or structure without data.
- Whether logs from other firmware versions have the same layout is untested.
  The checksum and timestamp checks will flag it if not.
- The meaning of the fields the vendor itself only lists as `DataNN`,
  including the whole block `Data72`–`Data77` (`0x04e`–`0x058`). The values
  18.00 / 20.00 / 28.00 / 35.00 / 43.00 / 60.00 °C look like setpoints, and
  43 °C and 60 °C match the DHW setpoint and the legionella temperature in
  Home Assistant. Not proven.
- The trailing bytes of the records (`Data86`, `Data88`, `Data90`, `Data92` …).
