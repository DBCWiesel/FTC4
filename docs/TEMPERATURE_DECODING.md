# Temperatur-Dekodierung FTC4

🇬🇧 [English](TEMPERATURE_DECODING.en.md) · 🇩🇪 Deutsch

Überblick, wie die FTC4 Temperaturen kodiert — in den DAT- und LOG-Dateien
der SD-Karte und, zum Vergleich, auf der CN105-Schnittstelle. Die
Rechenschicht dazu ist `src/temperature_decoder.py`.

## 1. Die Kodierungen

| Wo | Kodierung | Formel | Auflösung | Bereich | Status |
|----|-----------|--------|-----------|---------|--------|
| DAT, Typ `0f`, Sollwert (Raum, Vorlauf, Warmwasser) | 1 Byte | `LO / 2 − 20` | 0,5 °C | −20 … +107,5 °C | bestätigt gegen Hersteller-Export |
| DAT, Typ `0f`, Außentemperatur | 1 Byte | `LO / 2 − 40` | 0,5 °C | −40 … +87,5 °C | bestätigt gegen Hersteller-Export |
| DAT, Typ `0f`, Zähler/Minuten/Auswahl | 1 Byte | `LO` direkt | 1 | 0 … 255 | bestätigt |
| DAT, Typ `03` / `04` | BCD | 4 Ziffern, 1 Nachkommastelle / Uhrzeit | — | — | bestätigt an 9 Werten |
| LOG, Messwerte | LE16 | `wert / 100` | 0,01 °C | 0 … 655,35 °C | bestätigt gegen HA-Sensoren |
| LOG, Außentemperatur u. a. | 1 Byte | `byte / 2 − 40` | 0,5 °C | −40 … +87,5 °C | bestätigt gegen HA-Sensoren |
| CN105 (zum Vergleich) | 2 Byte BE bzw. 1 Byte | `wert / 100` bzw. `(byte − 40) / 2` | — | — | siehe [`CN105.md`](CN105.md) |

DAT- und LOG-Dateien verwenden also **verschiedene** Kodierungen. Details:
[`DAT_FORMAT.md`](DAT_FORMAT.md), [`LOG_FORMAT.md`](LOG_FORMAT.md).

Im Code:

```python
TemperatureDecoder.decode_setpoint(0x4C)        # 18.0  (LO/2 − 20)
TemperatureDecoder.decode_outdoor(90)           # 5.0   (LO/2 − 40)
TemperatureDecoder.encode_setpoint(18.0)        # 76
TemperatureDecoder.decode_0_5_degree_steps(76)  # 38.0  nur Skalierung, ohne Nullpunkt
```

`decode_0_5_degree_steps()` ist bewusst nur die Skalierung `raw × 0,5`. Wer
eine Temperatur will, nimmt `decode_setpoint()` oder `decode_outdoor()`.

## 2. Widerlegte frühere Annahmen

Die ursprünglichen Projektunterlagen gingen von anderen Werten aus. Beide
Annahmen sind an echten Daten widerlegt und hier nur noch der Nachvollziehbarkeit
halber aufgeführt:

| Frühere Annahme | Tatsächlich |
|-----------------|-------------|
| `celsius = raw × 0,5`, „belegt“ durch `0x4c` = 38 °C, `0x64` = 50 °C, `0x5a` = 45 °C | Nullpunkt fehlte: 18 / 30 / 25 °C, durchgängig 20 K zu hoch. Die drei Werte waren eine Annahme, keine Ablesung. |
| Sollwerte in `HT_CL.DAT` auf Offset `0x02` (Heizen) und `0x04` (Kühlen) | Datei heißt `HT&CL.DAT`; auf `0x02`/`0x04` stehen Nullbytes der Records 0 und 1. Werte liegen auf `3 × Recordnummer + 2`. |
| Prüfsumme der DAT-Dateien „nicht untersucht“ | Byte `0x1ff`, Summe aller 512 Byte = 0 mod 256, bestätigt an DAT und LOG. |

`TemperatureDecoder.KNOWN_VALUES` trägt heute die korrigierten Werte
(`0x4c` → 18,0, `0x64` → 30,0, `0x5a` → 25,0 °C); sie werden bei jedem Testlauf
und jedem CLI-Aufruf geprüft.

## 3. Sollwerte in HT&CL.DAT

`TemperatureDecoder.HT_CL_SETPOINTS` liest die Records 2, 3, 4, 5, 6, 10, 11
und 12 mit neutralen Schlüsseln (`ht_cl_r02` …). **Welcher Record welche
Einstellung ist** (Heizen, Kühlen, Warmwasser, Grenzen), ist nicht nachgewiesen.

```python
data = Path("data/HT&CL.DAT").read_bytes()
TemperatureDecoder.extract_setpoints(data)
TemperatureDecoder.extract_setpoints_detailed(data)  # mit Rohwert, Konfidenz, Plausibilität
TemperatureDecoder.validate_setpoints(data)
```

Jeder dekodierte Wert trägt ein `plausible`-Flag; `alternatives` zeigt
denselben Offset unter anderen Lesarten.

## 4. Einen Record am Gerät zuordnen

1. Am FTC4-Bedienteil einen **markanten** Sollwert einstellen, z. B. 41,5 °C
   (Rohwert `encode_setpoint(41.5)` = 123).
2. Konfiguration auf SD-Karte sichern, `HT&CL.DAT` nach `data/` kopieren.
3. Vorher/Nachher vergleichen:

   ```bash
   python3 -m src.dat_decoder data/HT\&CL.DAT --alle > vorher.txt
   # Wert am Gerät ändern (z. B. auf 42,0 °C), neu sichern
   python3 -m src.dat_decoder neu/HT\&CL.DAT --alle > nachher.txt
   diff vorher.txt nachher.txt
   ```

   Der Record, der sich **genau um einen Rohwert-Schritt** geändert hat, ist
   der gesuchte.
4. Optional: Offset im Layout eintragen, Schlüssel wie in `HT_CL_SETPOINTS`:

   ```python
   specs = TemperatureDecoder.with_offsets(ht_cl_r03=0x0B)
   TemperatureDecoder.extract_setpoints(data, specs)
   ```

**Achtung:** `find_temperature_candidates()` rechnet nur mit der Skalierung
(`raw × 0,5`, ohne Nullpunkt). Für Sollwerte deshalb den Suchbereich um 20 K
nach oben verschieben, z. B. `valid_range=(61.0, 62.0)` für 41–42 °C.

## 5. Zurückschreiben auf die SD-Karte

`encode_setpoint()` und `encode_to_bytes()` erzeugen die Rohbytes zu einer
Temperatur; `FTC4DatFile.expected_checksum()` (`src/dat_decoder.py`) liefert
das passende Prüfsummenbyte.

- Nur Records beschreiben, deren Bedeutung nach Abschnitt 4 **bestätigt** ist.
- Original der DAT-Datei sichern.
- Ob und wie die FTC4 eine geänderte Datei übernimmt, ist **nicht getestet**.
  Erst am Gerät verifizieren, dann automatisieren.

## 6. Offene Fragen

- Welcher Record in `HT&CL.DAT` und `DHW.DAT` welche Einstellung ist.
- Kodierung der Typ-`02`-Records (Heizkurven-Stützpunkte) und der
  Typ-`06`-Zeitfenster.
- Ob andere Firmware-Stände dieselben Kodierungen verwenden.
