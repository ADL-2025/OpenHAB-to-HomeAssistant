# Migration: OpenWeatherMap-Integration

Quelle: `things/OpenWeatherMap.things` + 14 Items in `items/Weather.items`
(Gruppe `gOpenWeatherMap`).

## Wichtigster Befund der Migration

**Kein OWM-Item wird in irgendeiner openHAB-Rule gelesen** (geprüft über alle
11 Rule-Dateien und alle Scripts). Die Rules arbeiten ausschließlich mit den
Homematic-Wetterstations-Werten (`WeatherTemperature`, `WeatherRainCounter`,
`WeatherBrightness` …). OWM lieferte in openHAB nur **Anzeigedaten** für die
Sitemap (aktuelle Kondition, Icons, Prognose heute/morgen).

Deshalb: In HA genügt die offizielle OWM-Integration als `weather.`-Entity —
**kein** `packages/owm.yaml`, keine Template-Sensoren, keine Automations.
Fehlende Einzel-Items (Icons, Condition-IDs) entfallen bewusst.

## Einrichtung (UI, kein YAML)

1. **API-Key rotieren**: Der alte Key lag im Klartext im openHAB-Dump
   (`things/OpenWeatherMap.things`) → kostenlosen neuen Key auf
   [openweathermap.org](https://home.openweathermap.org/api_keys) erzeugen
   (Free-Tier reicht: One Call 3.0 erlaubt 1.000 Calls/Tag).
2. **Einstellungen → Geräte & Dienste → Integration hinzufügen →
   OpenWeatherMap** (Suchfeld: „OpenWeatherMap“).
3. Im Config-Flow eintragen:
   - **API-Key**: der neue Key
   - **Name/Anzeigename**: z. B. `OpenWeatherMap` (liefert
     `weather.openweathermap`)
   - **Breitengrad**: `48.850337`, **Längengrad**: `8.937062`
     (aus `Astronomy.things`, exakt wie der openHAB-Bridge-Standort)
   - **Modus**: `Daily` — entspricht dem Original
     (`forecastHours=0, forecastDays=2`)
   - **Sprache**: `de`
4. Test: `weather.openweathermap` öffnen — Temperatur, Kondition und
   2-Tage-Forecast müssen erscheinen.

Der **Key gehört nur ins Integration-UI** (oder ggf. `secrets.yaml` für den
bestehenden `rest_command.owm_post_measurement` in `packages/wetter.yaml`).
Niemals ins Repo — der alte Key war der Grund für die Rotation.

## Mapping der 14 openHAB-Items

| openHAB-Item | HA-Ersatz |
|---|---|
| `WeatherCondition` (Kondition, de) | `weather.openweathermap` → Attribut `condition` (englische Normalwerte wie `rainy`, `cloudy`) |
| `WeatherConditionID` (OWM-Code) | entfällt — HA normalisiert die Kondition; OWM-Rohcodes nicht verfügbar |
| `WeatherIcon` (Image) | entfällt — Lovelace-Wetterkarten rendern Icons aus `condition` |
| `WeatherPressure` | Attribut `pressure` |
| `WeatherClouds` | Attribut `cloud_coverage` |
| `WeatherTempMin` / `WeatherTempMax` (heute) | Forecast-Attribute des weather-Entity (`forecast[0].templlow` / `forecast[0].temperature`) |
| `WeatherConditionToday` + ID | Forecast-Attribut `condition` des Tages 0 |
| `WeatherConditionForscast` + ID (morgen) | Forecast-Attribut `condition` des Tages 1 |
| `WeatherIconForscast` | entfällt (s. o.) |
| `WeatherTempMinForscast` / `WeatherTempMaxForscast` | Forecast-Tag 1: `templow` / `temperature` |

Zugriff auf Forecast-Werte in Dashboards/Templates: `state_attr('weather.openweathermap',
'forecast')` — eine Liste von Tagesobjekten (`datetime`, `condition`,
`temperature`, `templow`, `precipitation`, `wind_speed` …).

## Verwandtes (bereits migriert in `packages/wetter.yaml`)

- **Station-Upload** („owm post weather data“, alle 5 Min):
  `rest_command.owm_post_measurement` + Automation `wetter_owm_posten` —
  Key per `{{ owm_api_key }}` aus `secrets.yaml`. Die Station existiert auf
  OWM bereits (ID `5c2e8fd86c634e000131b1da`), ein Anlegen entfällt wie im
  Original.
- **Wetterstation (Homematic)**: bleibt die Regeldatenquelle — nach dem
  CCU-Setup die `platzhalter_wetterstation_*`-IDs in `packages/wetter.yaml`
  ersetzen.
