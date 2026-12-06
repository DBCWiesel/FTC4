# Regelung über Home Assistant — Erfahrungsbericht

🇬🇧 [English](REGELUNG.en.md) · 🇩🇪 Deutsch

Ein Beispiel, wie eine FTC4 mit Fußbodenheizung aus Home Assistant geführt
werden kann. Schnittstelle zur Wärmepumpe ist die ESPHome-Firmware
**[gekkekoe/esphome-ecodan-hp](https://github.com/gekkekoe/esphome-ecodan-hp)**.
Deren eigene Regelfunktionen (Auto-Adaptive, Short-Cycle-Mitigation) sind hier
**nicht** im Einsatz. Die Logik liegt vollständig in HA-Automationen.

Kein fertiges Paket, sondern ein Erfahrungsbericht. Werte und Schwellen
passen zu diesem einen Gerät (EHST20C-YM9EB / PUHZ-SHW112YHA) und Haus.

## Ziel

Lange Heizläufe **ohne einen einzigen Taktstopp**, weil die Startzahl dieser
Anlage über die Laufzeit schon hoch ist. Die WP soll nur am Ende eines Laufs
ausgehen. Nicht vermeidbar und gewollt bleiben Stopps beim Abtauen (~1 min)
und beim Umschalten zwischen Warmwasser und Heizen.

## Warum über Home Assistant

Geschrieben aus Sicht eines SHK-Meisters. Die Wärmepumpe war beim Kauf des
Hauses schon eingebaut und ist, wie viele Anlagen, für den tatsächlichen
Wärmebedarf zu groß ausgelegt. Ab Werk taktete sie deshalb häufig.

Für eine solche Anlage ist die Regelung über Home Assistant aus meiner Sicht
der beste Weg:

- Änderungen an der Logik sind schnell gemacht und getestet, ohne Servicemenü
  und ohne Fachbetrieb vor Ort.
- Sie erlaubt einen wirtschaftlichen Betrieb mit deutlich weniger Starts
  (kein Takten), ohne die Hydraulik umzubauen oder das Gerät zu tauschen.

Das Problem einer zu groß ausgelegten Wärmepumpe dürften viele haben. Die
Bausteine unten lassen sich auf andere Anlagen mit FTC übertragen; Schwellen
und Grenzwerte müssen an die eigene Anlage angepasst werden.

## Bausteine

### 1. Betriebsart Vorlauftemperatur statt Heizkurve

Zone 1 steht am Panel auf „Vorlauftemperatur“. In dieser Betriebsart lässt
sich der Vorlauf-Soll aus HA schreiben (siehe [`CN105.md`](CN105.md)). In der
Heizkurve ging das nicht.

### 2. Hartes Sperren über IN1

Statt Server Control, das im Heizkurvenbetrieb wirkungslos war, sperrt ein
Optokoppler PC817 am Raumthermostat-Eingang IN1 (Klemme TBI.1, 1 = +,
2 = −) den Heizbetrieb. Angesteuert über GPIO4 desselben ESP als einfacher
`gpio`-Schalter:

```yaml
switch:
  - platform: gpio
    pin: GPIO4
    id: in1_sperre
    name: "Zone 1 Heizen sperren (IN1)"
    restore_mode: RESTORE_DEFAULT_OFF
```

Die FTC4 reagiert mit rund 2,5 min Verzögerung. Bei gesperrtem IN1 steht auch
die Heizungspumpe. Eine Warmwasserladung läuft bei gesperrtem IN1 trotzdem.

### 3. Planung des Heizlaufs

Einmal täglich rechnet HA aus der Wettervorhersage und einem gelernten
Wärmeverlust-Wert den Wärmebedarf (kWh) für den Tag und sucht die günstigste
Startzeit (PV-Überschuss, Niedertarif). Der Lauf geht dann durch, bis das
Budget erreicht ist oder ein Raum die Überhitzungsgrenze erreicht. Die
mittlere Heizleistung wird nach jedem Lauf nachgelernt.

### 4. Vorlauf-Soll an die Kompressorfrequenz gebunden

Kern gegen das Takten. Die FTC4 schaltet ab, wenn der Kompressor an seiner
unteren Modulationsgrenze steht und der Vorlauf trotzdem über Soll steigt.
HA erkennt diese Lage vorher:

- **Vorbeugen (jede Minute):** Kompressor ≥ 10 min an, Pumpe im Heizbetrieb,
  10 min kein Abtauen. Steht die Frequenz auf einem Plateau (über 5 min
  max. − min. ≤ 2 Hz, unterhalb einer Reserve von 46 Hz) und liegt der
  Vorlauf ≥ 0,5 K über Soll, wird der Soll um **+1 K** angehoben (höchstens
  36 °C, frühestens 10 min nach der letzten Änderung). Der alte Soll wird als
  „Taktgrenze“ für diesen Lauf gemerkt.
- **Minimum lernen:** Die tatsächliche Untergrenze der Frequenz wird
  mitgelernt, hier 36 Hz.
- **Absenken (alle 15 min):** Liegt das 30-min-Mittel der Frequenz ≥ 46 Hz,
  seit 60 min kein Stopp und keine Änderung, und 40 min kein Abtauen, geht der
  Soll um **−1 K** herunter (nicht unter 30 °C, nicht auf die Taktgrenze).
- **Laufende:** Aus Soll und Taktgrenze wird der Grundwert für den nächsten
  Lauf gelernt, und der Soll wird auf diesen Grundwert gesetzt.

Ergebnis der ersten Läufe: kein Taktstopp. Die einzigen Kompressorstopps
waren Abtauungen und der Wechsel Warmwasser/Heizen.

### 5. Warmwasser

Weil das TWW-Ziel auf der FTC4 nicht schreibbar ist (siehe
[`CN105.md`](CN105.md)), startet HA die Ladung mit „TWW erzwingen“ und
schaltet den Schalter beim Zielwert wieder aus. Das bricht die Ladung ab.

- Zeitpunkt aus der Planung: die wärmste Stunde bzw. eine Stunde mit
  PV-Überschuss, nicht im Hochtarif, möglichst vor dem Heizlauf.
- Ziel dynamisch, nur so hoch wie nötig, aus dem Verbrauch gelernt.
- Sicherung: Speicher 5 min unter 35 °C → sofort laden.

Das Warmwasser-Zeitfenster am Panel entfällt damit; es wird abgeschaltet,
sobald der Rückfall im ESP (Abschnitt 6) getestet ist.

### 6. Rückfall im ESP

Fällt Home Assistant aus, übernimmt nach 30 min der ESP selbst: IN1 frei mit
Überhitzungsschutz am Raumfühler, Warmwasser unter 35 °C bis 45 °C.
Siehe [`../esphome/rueckfall.yaml`](../esphome/rueckfall.yaml).
