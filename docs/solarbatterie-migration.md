# SolarBatterie-Migration: openHAB → Home Assistant

Quellen in openHAB: `rules/SolarBattery.rules` (16 aktive Rules; 3 weitere
bereits auskommentiert), `items/SolarBattery.items` (50 Items), 
`things/SolarBattery.things` (sonnen-Batterie, `192.168.2.69`).

## Datenquelle

Offizielle **sonnen**-Integration von Home Assistant (UI): *Einstellungen →
Geräte & Dienste → Integration hinzufügen → Sonnenbatterie*, Host
`192.168.2.69`. Je nach sonnen-Modell ist ein API-Token aus der
sonnenBatterie-Weboberfläche nötig. Die 7 Leistungs-/Stand-Items aus openHAB
kommen als Sensoren automatisch; Entity-IDs sind Platzhalter in
`packages/solarbatterie.yaml`.

## Regel-für-Regel-Mapping (in `packages/solarbatterie.yaml`)

Die openHAB-Rules rechnen mit 30-s-Updates: Energie = Σ Leistung/120000
(kWh), Peaks = max(kW). In HA übernehmen das Standard-Bausteine:

| openHAB | HA-Umsetzung |
|---|---|
| SB_PVenergyToday (Σ PV-Leistung → kWh/Tag) | `integration`-Sensor (Riemann-Summe, Quelle PV-Produktion) → `utility_meter.sb_pv_energie_heute` (daily) |
| SB_ConsumptionToday (Σ Verbrauchsleistung → kWh/Tag) | `integration`-Sensor → `utility_meter.sb_verbrauch_heute` (daily) |
| Set max PV energy per year/ever | Automation `sb_pv_energie_max_aktualisieren` + `input_number.sb_pv_energie_max_jahr/_ever` |
| Set max Consumption per year/ever | Automation `sb_verbrauch_energie_max_aktualisieren` + `input_number.sb_verbrauch_energie_max_jahr/_ever` |
| Set max PVpowerPeak per day/year/ever (3 Rules) | Automation `sb_pv_peak_aktualisieren` + `input_number.sb_pv_peak_heute/_jahr/_ever` |
| Set max ConsumptionPeak per day/year/ever (3 Rules) | Automation `sb_verbrauch_peak_aktualisieren` + `input_number.sb_verbrauch_peak_heute/_jahr/_ever` |
| Reset SolarBattery values per day at midnight | Automation `sb_reset_taeglich` (Tages-Peaks → 0; Tages-Energie macht die utility_meter selbst) |
| Reset yearly max SolarBattery | Automation `sb_reset_jaehrlich` (1.1., per Template-Bedingung) |
| „If SB_ChargingRaw changed", „Initialisierung SB-values" u. a. | in openHAB bereits auskommentiert → **nicht migriert** |

**Bewusste Vereinfachung:** openHAB aktualisiert „Jahr" und „jemals" als
Kaskade (nur wenn „heute" einen neuen Rekord hat). In HA vergleichen die
Peak-Automations direkt gegen alle drei Stufen im selben Lauf – mathematisch
identisch, ein Trigger weniger.

## Entfällt (in HA nicht nötig)

- **doppelte Item-Definitionen** in `SolarBattery.items` (jedes Leistungs-Item
  zweimal – einmal mit `Number:Energy`, einmal ohne; vermutlich Relikt) und
  die doppelten `Consumption`/`GridFeeding`/`BatteryLevel`-Items → in HA
  je ein Sensor der sonnen-Integration
- `SB_*Flow*`-Schalter (7 Stück, Kanal-Animation der Energieflüsse) → die
  sonnen-Karte in Lovelace (bzw. eine HACS-Karte) animiert die Flüsse selbst
- Chart-Gruppen (`gSBPowerchart` …) → Lovelace `statistics-graph`/`history-graph`

## Hinweise

- Die utility_meter starten bei 0 – die openHAB-Historie (rrd4j) wandert
  nicht mit. Wenn die Jahres-/Allzeit-Rekorde erhalten bleiben sollen:
  Startwerte der `input_number` einmalig manuell setzen.
- Die Riemann-Summe interpoliert zwischen Updates (Methode `left`) und ist
  genauer als die openHAB-30-s-Annäherung.
