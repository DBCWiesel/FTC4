# FTC4-Analyzer

🇬🇧 [English](README.md) · 🇩🇪 Deutsch

Werkzeuge und Notizen zur **Mitsubishi-Ecodan-Steuerung FTC4**:

1. **SD-Karte dekodieren** — Konfiguration (`*.DAT`) und Betriebslogs
   (`*.LOG`), je 512 Byte. Das ist der Kern dieses Repositorys.
2. **CN105-Beobachtungen und Regelung über Home Assistant** — Notizen aus dem
   Betrieb mit der ESPHome-Firmware
   **[gekkekoe/esphome-ecodan-hp](https://github.com/gekkekoe/esphome-ecodan-hp)**.
   Protokoll und Dekodierung der CN105-Schnittstelle stammen von dort; dieses
   Repository entwickelt die Firmware **nicht** weiter.

Reines Python ab 3.9, ohne Abhängigkeiten (nur `rc_settings` braucht `xlrd`).

## Inhalt

```
src/decode_all.py                    ganzer Kartenabzug -> eine Textdatei
src/log_decoder.py                   LOG/*.LOG: Report, Diff, Zeitreihe
src/dat_decoder.py                   SETTING/*.DAT: Records, Zeitprogramme
src/rc_settings.py                   Einstellungen anhand der Herstellertabelle
src/ha_correlate.py                  Logfelder <-> Home-Assistant-Sensoren
src/temperature_decoder.py           Rechenschicht: Temperaturkodierungen
tools/ha_export.sh                   Sensorverlauf aus Home Assistant exportieren
tests/                               287 Tests

docs/LOG_FORMAT.md                   LOG-Format: Aufbau und Feldzuordnung
docs/DAT_FORMAT.md                   DAT-Format: Record-Struktur
docs/TEMPERATURE_DECODING.md         Temperaturkodierungen im Überblick
docs/SD_TOOL.md                      was das Hersteller-Werkzeug preisgibt
docs/HOME_ASSISTANT.md               Werte aus HA holen und Logfelder zuordnen
docs/CN105.md                        CN105-Beobachtungen (Firmware gekkekoe)
docs/REGELUNG.md                     Regelung über Home Assistant
esphome/rueckfall.yaml               Rückfall im ESP bei HA-Ausfall
```

Jedes Dokument gibt es auf Deutsch (`*.md`) und Englisch (`*.en.md`).

## Schnellstart

```bash
git clone https://github.com/DBCWiesel/FTC4.git
cd FTC4
python3 -m src.decode_all /pfad/zum/kartenabzug -o ftc4.txt --csv reihe.csv
```

Der Kartenabzug ist eine Kopie der SD-Karte aus der FTC4 mit den Ordnern
`SETTING/` und `LOG/`. Das Ergebnis ist ein zusammenhängender Klartext-Report:
Konfiguration Record für Record, Logs als Zeitreihe mit veränderlichen und
konstanten Feldern, dazu erstes und letztes Log im Detail.

## Logdateien lesen

```bash
python3 -m src.log_decoder data/logs                      # Klartext-Report
python3 -m src.log_decoder a.LOG b.LOG --diff             # nur die Änderungen
python3 -m src.log_decoder data/logs --csv reihe.csv      # Zeitreihe für Excel/HA
python3 -m src.log_decoder data/logs --json               # maschinenlesbar
python3 -m src.log_decoder a.LOG --names namen.json       # eigene Feldnamen
```

Ein Verzeichnis wird nur in seiner eigenen Ebene gelesen, nicht rekursiv —
Tagesordner also einzeln übergeben. Die 512-Byte-Logs enthalten Zeitstempel,
Prüfsumme und Temperaturen in zwei Kodierungen (`LE16/100` und `Byte/2−40`).
`TEST.LOG` ist nur der Schreibtest der SD-Karte und wird übersprungen.
Details: [`docs/LOG_FORMAT.md`](docs/LOG_FORMAT.md).

## Konfigurationsdateien lesen

```bash
python3 -m src.dat_decoder data                 # alle DAT-Dateien
python3 -m src.dat_decoder data/HT\&CL.DAT --alle
python3 -m src.dat_decoder data --json
```

Details: [`docs/DAT_FORMAT.md`](docs/DAT_FORMAT.md).

## Einstellungen benennen

Mit der Definitionstabelle aus dem Hersteller-Werkzeug SD_TOOL:

```bash
pip install xlrd
python3 -m src.rc_settings /pfad/SD_TOOL/Teigi/RCSetting_EN.xls data
```

Nennt je Eintrag Titel, Rohwert, erschlossenen Wert und dokumentierten Bereich.
Details: [`docs/SD_TOOL.md`](docs/SD_TOOL.md).

## Logfelder über Home Assistant zuordnen

Wer ein ESPHome-Modul an der Wärmepumpe hat, kann die Logfelder automatisch
gegen die HA-Sensoren abgleichen:

```bash
python3 -m src.ha_correlate ha.json data/logs --namen namen.json
python3 -m src.log_decoder data/logs --names namen.json
```

Der Zeitversatz zwischen HA (UTC) und FTC4 (Ortszeit) wird selbst bestimmt.
Export aus HA: [`docs/HOME_ASSISTANT.md`](docs/HOME_ASSISTANT.md).

## Temperaturen umrechnen (Python)

```python
from pathlib import Path
from src.temperature_decoder import TemperatureDecoder

TemperatureDecoder.decode_setpoint(0x4C)    # Sollwert LO/2 − 20  -> 18.0
TemperatureDecoder.decode_outdoor(90)       # Außen    LO/2 − 40  -> 5.0
TemperatureDecoder.encode_setpoint(18.0)    # -> 76

data = Path("data/HT&CL.DAT").read_bytes()
TemperatureDecoder.extract_setpoints(data)
# {'ht_cl_r02': 18.0, 'ht_cl_r03': 30.0, ...}  neutrale Schlüssel je Record
TemperatureDecoder.validate_setpoints(data)
# {'ok': True, 'issues': [], 'setpoints': {...}}
```

Kommandozeile: `python3 -m src.temperature_decoder data/HT\&CL.DAT` prüft
zuerst die Dekodierung gegen bekannte Gerätewerte und listet dann Sollwerte und
temperaturverdächtige Offsets. Details:
[`docs/TEMPERATURE_DECODING.md`](docs/TEMPERATURE_DECODING.md).

## CN105 und Regelung über Home Assistant

Neben der SD-Karte liefert die FTC4 Live-Daten über die serielle Schnittstelle
CN105. Dafür läuft hier die Firmware
[gekkekoe/esphome-ecodan-hp](https://github.com/gekkekoe/esphome-ecodan-hp) auf
einem ESP32-S3.

- [`docs/CN105.md`](docs/CN105.md) — was an einer FTC4 mit dieser Firmware
  beobachtet wurde: welche Panel-Werte übertragen werden, was schreibbar ist,
  Fallstricke beim Mitschnitt.
- [`docs/REGELUNG.md`](docs/REGELUNG.md) — Erfahrungsbericht: Fußbodenheizung
  ohne Taktstopps, Sperre über IN1, Warmwasser-Planung.
- [`esphome/rueckfall.yaml`](esphome/rueckfall.yaml) — Rückfallebene im ESP,
  wenn Home Assistant ausfällt.

## Tests

```bash
pip install -e ".[dev]"
pytest
```

Tests gegen echte Gerätedaten (`TestAgainstRealDeviceData`,
`TestAgainstRealLogs`) laufen automatisch mit, sobald die Dateien lokal unter
`data/` bzw. `data/logs/` liegen; sonst werden sie übersprungen. Die DAT- und
LOG-Dateien selbst sind über `.gitignore` vom Repository ausgeschlossen.

## Stand der Erkenntnisse

| Aussage | Status |
|---------|--------|
| Prüfsumme: Summe aller 512 Byte = 0 mod 256, in DAT **und** LOG | bestätigt an 484 Dateien |
| DAT: 3-Byte-Records `[TYP][HI][LO]` | bestätigt, 11/11 Dateien |
| DAT: Byte-Nummern der Herstellertabelle sind Vielfache von 3 | bestätigt |
| DAT: Typ `0f` mit HI=0 = Einzelwert | bestätigt gegen Gerätewerte |
| DAT: Sollwert-Temperatur = `LO/2 − 20`, außen `LO/2 − 40` | bestätigt gegen den Hersteller-Export |
| DAT: Typ `03`/`04` = BCD-Zahl bzw. BCD-Uhrzeit | bestätigt an 9 Werten |
| DAT: `ff ff` = nicht belegter Eintrag | bestätigt |
| DAT: 35 Zeitfenster je SCH-Datei = 7 Tage × 5 | bestätigt |
| LOG: Zeitstempel `YY MM DD HH MM`, Mitternacht als Stunde 24 | bestätigt an 473 Logs |
| LOG: `LE16/100` und `Byte/2−40` als Temperatur | bestätigt gegen HA-Sensoren |
| LOG: 13 Temperaturspalten + 7 Digitaleingänge benannt | Herstellertabelle, 11 davon gegengeprüft |
| LOG: 20 benannte Spalten gegen den Hersteller-Export | exakt gleich über 471 Zeitpunkte |
| DAT: `celsius = raw * 0.5` (frühere Annahme) | **widerlegt**, 20 K zu hoch |
| DAT: Sollwerte in HT&CL.DAT auf Offset `0x02`/`0x04` (frühere Annahme) | **widerlegt** |
| Bedeutung der übrigen Log-Felder und der meisten DAT-Records | **offen** |
| Kodierung der Typ-`06`-Zeitfenster und Typ-`02`-Heizkurvenpunkte | **offen** |

## Hinweis

Inoffizielles Hobby-Projekt, nicht mit Mitsubishi Electric verbunden. Nutzung
auf eigenes Risiko — insbesondere beim Zurückschreiben von Dateien auf die
SD-Karte und beim Eingriff in die Wärmepumpensteuerung.
