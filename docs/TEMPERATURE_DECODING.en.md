# FTC4 temperature decoding

🇬🇧 English · 🇩🇪 [Deutsch](TEMPERATURE_DECODING.md)

Overview of how the FTC4 encodes temperatures — in the DAT and LOG files on
the SD card and, for comparison, on the CN105 interface. The arithmetic layer
for this is `src/temperature_decoder.py`.

## 1. The encodings

| Where | Encoding | Formula | Resolution | Range | Status |
|-------|----------|---------|------------|-------|--------|
| DAT, type `0f`, setpoint (room, flow, DHW) | 1 byte | `LO / 2 − 20` | 0.5 °C | −20 … +107.5 °C | confirmed against vendor export |
| DAT, type `0f`, outdoor temperature | 1 byte | `LO / 2 − 40` | 0.5 °C | −40 … +87.5 °C | confirmed against vendor export |
| DAT, type `0f`, counter/minutes/selection | 1 byte | `LO` as is | 1 | 0 … 255 | confirmed |
| DAT, type `03` / `04` | BCD | 4 digits, 1 decimal / time of day | — | — | confirmed on 9 values |
| LOG, measured values | LE16 | `value / 100` | 0.01 °C | 0 … 655.35 °C | confirmed against HA sensors |
| LOG, outdoor temperature etc. | 1 byte | `byte / 2 − 40` | 0.5 °C | −40 … +87.5 °C | confirmed against HA sensors |
| CN105 (for comparison) | 2 bytes BE or 1 byte | `value / 100` or `(byte − 40) / 2` | — | — | see [`CN105.en.md`](CN105.en.md) |

So DAT and LOG files use **different** encodings. Details:
[`DAT_FORMAT.en.md`](DAT_FORMAT.en.md), [`LOG_FORMAT.en.md`](LOG_FORMAT.en.md).

In code:

```python
TemperatureDecoder.decode_setpoint(0x4C)        # 18.0  (LO/2 − 20)
TemperatureDecoder.decode_outdoor(90)           # 5.0   (LO/2 − 40)
TemperatureDecoder.encode_setpoint(18.0)        # 76
TemperatureDecoder.decode_0_5_degree_steps(76)  # 38.0  scaling only, no zero point
```

`decode_0_5_degree_steps()` is deliberately just the scaling `raw × 0.5`. For
a temperature, use `decode_setpoint()` or `decode_outdoor()`.

## 2. Disproved earlier assumptions

The original project notes assumed different values. Both assumptions are
disproved by real data and are listed here only for traceability:

| Earlier assumption | Actually |
|--------------------|----------|
| `celsius = raw × 0.5`, "proven" by `0x4c` = 38 °C, `0x64` = 50 °C, `0x5a` = 45 °C | The zero point was missing: 18 / 30 / 25 °C, consistently 20 K too high. The three values were an assumption, not a reading. |
| Setpoints in `HT_CL.DAT` at offset `0x02` (heating) and `0x04` (cooling) | The file is called `HT&CL.DAT`; `0x02`/`0x04` hold the zero bytes of records 0 and 1. Values sit at `3 × record number + 2`. |
| DAT checksum "not investigated" | Byte `0x1ff`, sum of all 512 bytes = 0 mod 256, confirmed for DAT and LOG. |

`TemperatureDecoder.KNOWN_VALUES` now holds the corrected values
(`0x4c` → 18.0, `0x64` → 30.0, `0x5a` → 25.0 °C); they are checked on every
test run and every CLI call.

## 3. Setpoints in HT&CL.DAT

`TemperatureDecoder.HT_CL_SETPOINTS` reads records 2, 3, 4, 5, 6, 10, 11 and
12 with neutral keys (`ht_cl_r02` …). **Which record is which setting**
(heating, cooling, DHW, limits) is not proven.

```python
data = Path("data/HT&CL.DAT").read_bytes()
TemperatureDecoder.extract_setpoints(data)
TemperatureDecoder.extract_setpoints_detailed(data)  # with raw value, confidence, plausibility
TemperatureDecoder.validate_setpoints(data)
```

Every decoded value carries a `plausible` flag; `alternatives` shows the same
offset under other readings.

## 4. Mapping a record on the device

1. Set a **distinctive** setpoint on the FTC4 controller, e.g. 41.5 °C
   (raw value `encode_setpoint(41.5)` = 123).
2. Save the configuration to the SD card and copy `HT&CL.DAT` to `data/`.
3. Compare before and after:

   ```bash
   python3 -m src.dat_decoder data/HT\&CL.DAT --alle > before.txt
   # change the value on the unit (e.g. to 42.0 °C), save again
   python3 -m src.dat_decoder new/HT\&CL.DAT --alle > after.txt
   diff before.txt after.txt
   ```

   The record that changed by **exactly one raw step** is the one you are
   looking for.
4. Optionally put the offset into the layout, keys as in `HT_CL_SETPOINTS`:

   ```python
   specs = TemperatureDecoder.with_offsets(ht_cl_r03=0x0B)
   TemperatureDecoder.extract_setpoints(data, specs)
   ```

**Caution:** `find_temperature_candidates()` uses only the scaling
(`raw × 0.5`, no zero point). For setpoints, shift the search window up by
20 K, e.g. `valid_range=(61.0, 62.0)` for 41–42 °C.

## 5. Writing back to the SD card

`encode_setpoint()` and `encode_to_bytes()` produce the raw bytes for a
temperature; `FTC4DatFile.expected_checksum()` (`src/dat_decoder.py`) gives
the matching checksum byte.

- Only write records whose meaning is **confirmed** per section 4.
- Keep a copy of the original DAT file.
- Whether and how the FTC4 accepts a modified file is **not tested**. Verify
  on the device first, then automate.

## 6. Open questions

- Which record in `HT&CL.DAT` and `DHW.DAT` is which setting.
- Encoding of the type `02` records (heating-curve points) and the type `06`
  time slots.
- Whether other firmware versions use the same encodings.
