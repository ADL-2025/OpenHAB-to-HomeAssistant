# Wetter-Migration: openHAB → Home Assistant

Quellen in openHAB: `rules/Weather.rules` (17 Rules), `rules/WeatherStation.rules`
(2 Rules), `items/Weather.items` (51 Items), `items/Astronomy.items` +
`things/Astronomy.things`, `things/OpenWeatherMap.things`.

## Datenquellen – vorher/nachher

| openHAB | Home Assistant | Umsetzung |
|---|---|---|
| Homematic HM-WDS100-C6-O-2 (11 Items) | CCU-Integration: Temperatursensoren, Feuchte, Regen-Zähler, Raining, Wind, Helligkeit, Sonnenscheindauer, LowBat | automatisch; IDs = Platzhalter in `packages/wetter.yaml` |
| OpenWeatherMap-Binding (14 Items) | offizielle OWM-Integration (UI) | `weather.`-Entity mit Kondition + Forecast |
| astro-Binding (Sonne + Mond) | eingebaute `sun`- und `moon`-Integrationen | `sun.sun` (Auf-/Untergang, Azimut, Elevation), `sensor.moon` (Phase) |

Einrichtung: OWM-Integration im UI mit **neuem** API-Key (alter Key aus dem
openHAB-Dump rotieren!), Standort 48.850337, 8.937062 (aus `Astronomy.things`).

## Regel-für-Regel-Mapping (in `packages/wetter.yaml`)

| openHAB-Rule | HA-Umsetzung |
|---|---|
| Compute sunshine duration per day (1/min wenn hell) | Automation `wetter_sonnenschein_zaehlen` (Bedingung `binary_sensor.dunkel_hell`) + `input_number.wetter_sonnenminuten_heute` |
| Reset sunshine duration at midnight | Automation `wetter_sonnenschein_reset` |
| Compute rain per hour | `utility_meter.wetter_regen_pro_stunde` – **Abweichung**: Kalenderstunde statt rollierendem 1-h-Fenster |
| Compute Lux on Brightness changed | Template-Sensor `sensor.helligkeit_lux` (`10^(raw/52)`, Formel unverändert) |
| Update sun rise/set time | Template-Sensor `sensor.sonne_auf_und_untergang` (Format „HH:MM ~ HH:MM") |
| Reset/Set daily max+min temperature (3 Rules) | 2 Automations + `input_number.wetter_temp_min/max_heute`; Start-Initialisierung im Reset-Trigger (HA-Start) |
| Reset/Set yearly max+min temperature (2 Rules) | 2 Automations + `input_number`/`input_datetime` (Jahres-Reset am 1.1. per Template-Bedingung) |
| Set ever max/min temperature + Dates | Automation `wetter_temp_minmax_ever_aktualisieren` mit `input_datetime`-Stempeln |
| daily/yearly/ever min/max Strings (3 Rules) | **entfällt** – Dashboard-Template, climate-Karte o. ä. |
| Set WeatherRainPerYear + Reset yearly (2 Rules) | `utility_meter.wetter_regen_pro_jahr` (Reset automatisch) |
| Records last weather update time | **entfällt** – `last_updated`-Attribut des Sensors |
| create owm weather station | **entfällt** – Station existiert auf OWM (ID `5c2e8fd86c634e000131b1da`), nur Setzen von `WeatherChartPeriod` → Dashboard |
| owm post weather data (alle 5 Min) | `rest_command.owm_post_measurement` + Automation `wetter_owm_posten` – gleiche Felder (Temp, Wind in m/s, Windrichtung, Feuchte, Regen), Key aus `secrets.yaml` |

## Was sonst noch aus `Astronomy.items` wird

| openHAB-Item | HA |
|---|---|
| `Sunrise_Event` / `Sunset_Event` | kein Item nötig: Automations direkt mit `sun`-Trigger (`platform: sun, event: sunrise/sunset`) |
| `Azimuth` / `Elevation` | Attribute von `sun.sun` |
| `DateAndTime` | entfällt (Dashboard/`time`-Sensor) |
| `Moonrise/Moonset_Time` | HA `moon`-Integration liefert nur die Phase; Auf-/Untergangszeiten ggf. über HACS (z. B. Lunar/Sun-Integration) – erst bei Bedarf |

## Vorbereitung

1. `secrets.yaml.example` → `secrets.yaml`, neuen OWM-Key eintragen (ist via
   `.gitignore` vom Repo ausgeschlossen).
2. OWM- und CCU-Integration einrichten, dann alle `PLATZHALTER_`-IDs in
   `packages/wetter.yaml` ersetzen.
3. Charts (`gWeatherChartTemp*`, `WeatherChartPeriod`): in HA aus dem Recorder/
   der Langzeitstatistik mit Lovelace `history-graph`/`statistics-graph` bauen –
   rrd4j-Daten selbst wandern nicht mit.
