# Getting values from Home Assistant and mapping log fields

🇬🇧 English · 🇩🇪 [Deutsch](HOME_ASSISTANT.md)

The FTC4 logs tell you which number sits on which byte, but not what it
means. An ESPHome module on the heat pump provides exactly the missing
reference: named sensors with timestamps. Overlaying both series gives the
mapping.

Important: **the same time period**. The dump used here covers 09.09.2026
22:36 to 10.09.2026 06:26. By default the HA recorder keeps 10 days, so use a
recent window.

## Step 1 — Which sensors do you have?

**Developer Tools → Template**, paste this:

```jinja
{% for s in states.sensor
   if s.entity_id is search('(?i)(ecodan|ftc|waermepumpe|warmepumpe|heatpump|wp_)')
   and s.state not in ['unknown', 'unavailable'] %}
{{ s.entity_id }} = {{ s.state }} {{ s.attributes.unit_of_measurement | default('') }}
{% endfor %}
```

Adjust the search pattern to your names. If you know the ESPHome device, it is
easier to list all entities of that device:

```jinja
{% for e in device_entities('YOUR_DEVICE_ID') %}
{{ e }} = {{ states(e) }}
{% endfor %}
```

The device ID is in the URL under **Settings → Devices → your ESPHome
device**. All temperature sensors are of interest: flow, return, outdoor,
tank/DHW, room, and the setpoints.

## Step 2 — Access token

Click your user name at the bottom left → tab **Security** → at the very
bottom **Long-lived access tokens** → *Create token*. The token is shown only
once.

## Step 3 — Fetch the history

From a computer on the same network. Times in **UTC**; German summer time is
UTC+2, so 22:36 local time = 20:36 UTC:

```bash
HA=http://homeassistant.local:8123
TOKEN=eyJ...

curl -sS -H "Authorization: Bearer $TOKEN" \
  "$HA/api/history/period/2026-09-09T20:36:00+00:00?end_time=2026-09-10T04:26:00+00:00&minimal_response&no_attributes" \
  -o ha.json
```

This fetches **all** entities. If that is too much, filter:

```bash
ENTITIES="sensor.wp_vorlauf,sensor.wp_ruecklauf,sensor.wp_aussentemperatur,sensor.wp_speicher"

curl -sS -H "Authorization: Bearer $TOKEN" \
  "$HA/api/history/period/2026-09-09T20:36:00+00:00?end_time=2026-09-10T04:26:00+00:00&filter_entity_id=$ENTITIES&minimal_response&no_attributes" \
  -o ha.json
```

`minimal_response` is supported; the parser fills in the `entity_id` that is
omitted there.

The script `tools/ha_export.sh` does the same for one device, also directly
on Home Assistant OS (comments in German).

### Alternative without a command line

**History** in the sidebar → choose period and entities → menu at the top
right → *Download data*. This gives one CSV per entity, which you then have to
convert into the JSON format yourself; the `curl` route is less work.

### Alternative directly on HAOS

Via the **Terminal & SSH** add-on, against the recorder database:

```bash
sqlite3 /config/home-assistant_v2.db <<'SQL'
.mode csv
.headers on
SELECT sm.entity_id,
       datetime(s.last_updated_ts, 'unixepoch') AS time_utc,
       s.state
FROM states s
JOIN states_meta sm ON sm.metadata_id = s.metadata_id
WHERE sm.entity_id LIKE 'sensor.wp_%'
  AND s.last_updated_ts BETWEEN strftime('%s','2026-09-09 20:36:00')
                            AND strftime('%s','2026-09-10 04:26:00')
ORDER BY sm.entity_id, s.last_updated_ts;
SQL
```

The schema with `states_meta` applies to newer HA versions; older ones have
`entity_id` directly in `states`.

## Step 4 — Let it map

```bash
python3 -m src.ha_correlate ha.json data/logs --namen names.json
```

The time offset between HA (UTC) and the FTC4 (local time) is detected
automatically: it tries every full hour and takes the one with the most
matches. If you know it: `--utc-offset 2`.

The output has three parts:

**Mapped** — sensor and log field run in step. Quality `hoch` (high) means
the field moves and the curve fits. `schwach (beide Reihen konstant)` (weak, both
series constant) means both stayed on the same value the whole time, which can be
coincidence.

**Parallel with offset** — same curve, constantly shifted. Typical for flow
against return, or a sensor against its setpoint. The offset shown tells you
which quantity you are looking at.

**All fields with the best candidates** — the complete ranking.

Feed the generated `names.json` straight into the log decoder:

```bash
python3 -m src.log_decoder data/logs --names names.json
```

From then on the report shows your sensor names instead of `rec03_wert`.

## If nothing matches

- **Time offset.** The most common cause. Let `--utc-offset auto` run and see
  which value it reports.
- **Period without operation.** A field that never moves cannot be mapped.
  Choose a window in which the system is working: DHW charging or heating.
- **Recorder exclusion.** If the sensor is in `recorder: exclude`, there is no
  history. Check `configuration.yaml`.
- **Tolerance.** If your ESPHome reports whole degrees while the log has
  0.01 °C resolution, `--toleranz 0.6` is more realistic.

## And the other way round

Once the mapping is done, the logs can serve as a data source: put the CSV
from `--csv` into a spreadsheet, or bring it back into Home Assistant via a
`command_line` sensor. The appeal is that the FTC4 logs values that do not
necessarily come out of the ESPHome interface.
