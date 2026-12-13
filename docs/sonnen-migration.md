# Migration: sonnen-Batterie-Integration

Quelle: `things/SolarBattery.things` (openHAB-sonnen-Binding, Thing
`solarbat`, `hostIP="192.168.2.69"`) + `items/SolarBattery.items`.

## Stand der Migration

Die **Regel-Logik ist bereits migriert** — `packages/solarbatterie.yaml`
verwendet seit der SolarBatterie-Migration die Platzhalter-Sensoren:

```
sensor.PLATZHALTER_sonnen_batterie_ladestand   (batteryLevel, %)
sensor.PLATZHALTER_sonnen_pv_produktion        (solarProduction, W)
sensor.PLATZHALTER_sonnen_verbrauch            (consumption, W)
sensor.PLATZHALTER_sonnen_batterie_laden       (batteryCharging, W)
sensor.PLATZHALTER_sonnen_batterie_entladen    (batteryDischarging, W)
sensor.PLATZHALTER_sonnen_einspeisung          (gridFeedIn, W)
sensor.PLATZHALTER_sonnen_netzbezug            (gridConsumption, W)
```

Diese IDs entstehen, wenn die Entities in HA auf die deutschen Namen
(„Sonnen Batterie Ladestand“ …) umbenannt werden — siehe unten. Alternativ
die IDs in `packages/solarbatterie.yaml` an die echten Entities anpassen.

## Einrichtung (UI, kein YAML)

1. **Einstellungen → Geräte & Dienste → Integration hinzufügen →
   „sonnen“** (Suchfeld: „sonnen“).
2. Im Config-Flow:
   - **Host**: `192.168.2.69` (wie das openHAB-Thing)
   - **API-Token**: Je nach Firmware verlangt die sonnenBatterie die
     V2-API mit Token. Diesen erhältst du im sonnen-Portal
     ([my.sonnen.de](https://my.sonnen.de)) unter der Systemseite (Abschnitt
     „API“ bzw. bei älteren Installationen beim sonnen-Support). Ohne Token-
     Anforderung verbindet sich die Integration nur mit der Host-IP.
3. **Name** der Integration: z. B. `Sonnen` — daraus entstehen die
   Entity-IDs.
4. Test: Es müssen Sensoren für Ladezustand (SOC), Verbrauch, PV-Produktion,
   Laden/Entladen und Netzbezug/Einspeisung erscheinen.

## Mapping der openHAB-Channels

Aktive Items in `SolarBattery.items` (alle `read`-only):

| openHAB-Channel | HA-Ersatz |
|---|---|
| `batteryLevel` (`SB_SOC`, `BatteryLevel`) | SOC-Sensor (%) — wird `sensor.PLATZHALTER_sonnen_batterie_ladestand` |
| `solarProduction` (`SB_PVpower`) | PV-Leistung (W) — `..._pv_produktion` |
| `consumption` (`SB_PowerConsumption`, `Consumption`) | Hausverbrauch (W) — `..._verbrauch` |
| `batteryCharging` (`SB_Charging`) | Ladeleistung (W) — `..._batterie_laden` |
| `batteryDischarging` (`SB_UnCharging`) | Entladeleistung (W) — `..._batterie_entladen` |
| `gridFeedIn` (`SB_GridFeedIn`, `GridFeeding`) | Einspeisung (W) — `..._einspeisung` |
| `gridConsumption` (`SB_GridSupply`) | Netzbezug (W) — `..._netzbezug` |
| `flow*State` (8 `SB_Flow*`-Switches) | **entfällt** — dienten nur der Fluss-Visualisierung in der Sitemap; Ersatz in HA: Energie-Dashboard bzw. Power-Flow-Karte (z. B. Lovelace „Power Flow Card“) |
| `batteryChargingState` / `batteryDischargingState` | aus den W-Leistungen ableitbar: `states('sensor.PLATZHALTER_sonnen_batterie_laden') | float(0) > 0` — Template-Sensor nur, falls benötigt |

**Kein Item aus `SolarBattery.items` wird in Rules außerhalb von
`SolarBattery.rules` verwendet** — die Regel-Logik (Tages-/Jahres-/Rekord-
Zähler) ist vollständig in `packages/solarbatterie.yaml` und wartet nur auf
die echten Sensor-IDs.

## Historie, die in HA wegfällt

Die ersten beiden Rules von `SolarBattery.rules` („SB_Charging aus Raw“ und
„SB_GridSupply aus Raw“) berechneten Laden/Entladen bzw. Einspeisung/Bezug
aus rohen HTTP-JSON-Werten (`SB_ChargingRaw`, `SB_PVinjectionRaw` — im
Original auskommentiert, die Channels lieferten das schon). In HA
**entfällt** dieses Vorzeichen-Handling komplett: die sonnen-Integration
liefert `batteryCharging` / `batteryDischarging` und `gridFeedIn` /
`gridConsumption` direkt als getrennte Sensoren.

## Nach der Einrichtung

1. Die 7 neuen Sensoren auf die Namen „Sonnen Batterie Ladestand“,
   „Sonnen PV Produktion“, „Sonnen Verbrauch“, „Sonnen Batterie Laden“,
   „Sonnen Batterie Entladen“, „Sonnen Einspeisung“, „Sonnen Netzbezug“
   umbenennen (damit entstehen genau die erwarteten Entity-IDs) — oder die
   IDs in `packages/solarbatterie.yaml` ersetzen.
2. Prüfen: `packages/solarbatterie.yaml` neu laden (Entwicklerwerkzeuge →
   YAML), keine „unknown entity“-Warnungen.
3. Charts (Original: `gSBCchart`/`gSBPowerchart` als rrd4j-Graphen):
   Lovelace `history-graph` / `statistics-graph` über die 7 Sensoren —
   zusammen mit dem Thema Recorder (README, offener Punkt).
