# FTC4 configuration files (*.DAT)

🇬🇧 English · 🇩🇪 [Deutsch](DAT_FORMAT.md)

Verified on a complete SD card dump: **11 of 11 files**
(`DHW`, `HOL`, `HT&CL`, `INIT`, `SCH_1`–`SCH_5`, `SER_1`, `SER_2`).

Note that the file name is `HT&CL.DAT`, not `HT_CL.DAT`. The original project
notes spell it wrong.

## Layout

Fixed 512 bytes, like the log files.

| Range | Content | Status |
|-------|---------|--------|
| `0x000` … | sequence of 3-byte records `[TYPE][HI][LO]` | **confirmed, 11/11** |
| rest | `0x00` padding | |
| `0x1ff` | checksum | **confirmed, 11/11** |

### Checksum

Same rule as for the logs:

```
sum(all 512 bytes) mod 256 == 0
```

### Record structure

In **every** one of the eleven files the used length is an exact multiple of
3. That is the evidence for the record structure:

| File | used | records | types |
|------|------|---------|-------|
| DHW.DAT | 33 B | 11 | `01`, `03`×7, `04`, `0f`×2 |
| HOL.DAT | 27 B | 9 | `01`, `03`×6, `05`×2 |
| HT&CL.DAT | 48 B | 16 | `0f`×10, `02`×6 |
| INIT.DAT | 63 B | 21 | `01`×11, `08`×10 |
| SCH_1/2.DAT | 189 B | 63 | `06`×35, `07`×28 |
| SCH_3/4.DAT | 105 B | 35 | `06`×35 |
| SCH_5.DAT | 108 B | 36 | `06`×35, `02` |
| SER_1.DAT | 228 B | 76 | `0f`×49, `09`×13, `02`×2 |
| SER_2.DAT | 339 B | 113 | `08`×105, `03`×7, `0f` |

This explains the "byte patterns" from the original notes: `06 00 38`,
`06 78 c0`, `06 ff ff`, `0f 00 xx`, `bb bb` are simply records or their data
bytes.

## Interpreted types

### `ff ff` as data = unused entry

Consistent across all files. The "error marker `bb bb`" from the notes is,
likewise, just the data field of a type `01` record in INIT.DAT.

### Type `0x0f` = single-value parameter

The payload is in the LO byte only. **How to read it depends on the
parameter.** Checked against the vendor tool's output on the same files:

| Kind of value | Formula | Evidence |
|---------------|---------|----------|
| Setpoint temperature (room, flow, DHW) | `LO / 2 − 20` | 6 matches |
| Outdoor temperature | `LO / 2 − 40` | 2 matches |
| Counter, minutes, selection | `LO` as is | 6 matches |

The lower zero point for outdoor temperatures covers sub-zero values
(−40 … +87.5 °C); the higher one for setpoints covers the usable range
(−20 … +107.5 °C).

### The disproved 0.5 °C hypothesis

The original notes used `celsius = byte * 0.5` with three "proven" examples.
The vendor tool says otherwise:

| Raw | Notes | Tool | Difference |
|-----|-------|------|------------|
| `0x4c` (76) | 38.0 °C | **18.0 °C** | −20 K |
| `0x64` (100) | 50.0 °C | **30.0 °C** | −20 K |
| `0x5a` (90) | 45.0 °C | **25.0 °C** | −20 K |

Consistently 20 K too high: the zero point was missing. The three values were
an assumption, not a reading. The scaling of 0.5 °C per step is right, the
zero point is not.

Cross-check on a value that used to fall outside its documented range:
`DHW max. temp.` is `0f 00 7e` (126). The old formula gives 63 °C, outside the
documented 40–60 °C. The correct formula gives 43.0 °C, exactly what the tool
shows.

### Type `0x03` = BCD number, type `0x04` = BCD time

A four-digit BCD number with one decimal place: `03 01 50` is the digits
0,1,5,0, i.e. 15.0. Type `04` is the same as a time of day: `04 13 00` is
13:00.

Checked against the factory defaults in the vendor table: **eight unchanged
values** in `DHW.DAT` and `HOL.DAT` come out exactly, twelve of thirteen are
within the documented range.

A nibble above 9 is not a valid BCD digit; that is how the decoder recognises
that a record does not use this encoding.

### Type `0x06` = time slot

Every SCH file contains exactly **35** records of this type = 7 days × 5 slots.
In `SCH_1.DAT` the pattern is identical for all seven days:

```
06 00 38    used
06 78 c0    used
06 ff ff    free
06 ff ff    free
06 ff ff    free
```

So two used slots per day, the same every day. How the two data bytes encode
time and setpoint is **not** known, nor which group index is Monday.

## Confirmation by the vendor

`Teigi/RCSetting_EN.xls` from the SD_TOOL lists, for every setting, the byte
number in the SD file. **Every one of these numbers is a multiple of three**,
which confirms the 3-byte record structure independently of our own analysis.
Details and usage: [`SD_TOOL.en.md`](SD_TOOL.en.md).

## Disproved assumption

The original notes placed the setpoints in HT&CL.DAT at **offsets `0x02` and
`0x04`**. The real data disproves this: those are the zero bytes of records 0
and 1.

```
Bytes 0x00-0x08:  0f 00 00 | 0f 00 02 | 0f 00 4c
                        ^^        ^^
                      0x02      0x05
```

The decoder's plausibility check flagged this itself (both values 0.0 °C,
outside the expected window). `TemperatureDecoder.HT_CL_SETPOINTS` now points
to the record positions `3 × record number + 2`.

## What is NOT proven

- **Which record is which setting.** That record 3 in HT&CL.DAT holds 30 °C
  (read as 50 °C with the old formula) is certain; whether that is the DHW setpoint or a flow
  limit is not.
- The meaning of types `01`, `02`, `03`, `04`, `05`, `07`, `08`, `09`.
- The encoding of the type `06` time slots.
- Whether other firmware versions write the same layout. The checksum and
  alignment checks will flag it if not.

## Mapping fields

As with the logs: change one value on the FTC4 on purpose, save the
configuration to the SD card again, compare both states.

```bash
python3 -m src.dat_decoder data/HT\&CL.DAT --alle > before.txt
# change the value on the unit, save again
python3 -m src.dat_decoder new/HT\&CL.DAT --alle > after.txt
diff before.txt after.txt
```

The record that changed is the one you are looking for.
