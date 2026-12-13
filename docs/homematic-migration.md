# Homematic-Migration: openHAB → Home Assistant (CCU-Integration)

## Grundprinzip

In openHAB werden die Geräte über das `homematic`-Binding mit expliziten Things
und Channels adressiert (`Homematic.things`, `Homematic.items` – 357 Items).

In Home Assistant übernimmt die **HomeMatic-CCU-Integration** die Geräte direkt von der
CCU (bzw. RaspberryMatic/CCU3). Es gibt **kein Things-Äquivalent und keine YAML-Definition
der Geräte**: Nach der Einrichtung erscheinen alle Geräte automatisch als Entities.

Deshalb besteht die Migration hier aus:
1. Einrichtung der Integration (siehe unten) – einmalig, im HA-UI.
2. Prüfen der automatisch erzeugten Entities gegen der Tabelle unten.
3. Räume (Areas) zuweisen und Entity-Namen vereinheitlichen (optional, empfohlen).
4. Quer-Gruppen aus openHAB (`gBattery`, `gFire`, `gWindows` …) als Helfer nachbilden –
   Vorlage in `packages/homematic.yaml`.

## Einrichtung der Integration

1. Voraussetzung: die CCU ist erreichbar (openHAB-Bridge: `192.168.2.41`), XML-API-Addon
   auf der CCU ist für die Integration **nicht** nötig (nur für ältere Wege).
2. Home Assistant: *Einstellungen → Geräte & Dienste → Integration hinzufügen →
   HomeMatic-CCU*.
3. Host: `192.168.2.41` – Ports der CCU:
   - `2010` – Funkgeräte (HM-RF; alle deine HM-Geräte und HmIP-SWSD)
   - `2011` – HmIP-Funk (falls auf der CCU als eigener Dienst konfiguriert)
   - `2000` – Wired (nicht relevant bei dir)
4. Danach erscheinen alle 43 Things automatisch als Geräte mit Entities.

## Zuordnung pro Gerät

| Gerätetyp | Seriennummer | CCU-Name | Raum | HA-Domain | Erwartete Entities | openHAB-Items |
|---|---|---|---|---|---|---|
| HM-LC-Sw1-Pl-DN-R1 | `PEQ1449827` | Steckdose1 | EG | switch | unbekannt | Switch |
| HM-LC-Sw1-Pl-DN-R1 | `PEQ1449899` | Steckdose2 | EG | switch | unbekannt | Switch |
| HM-WDS100-C6-O-2 | `NEQ1648780` | Wetterstation | Aussen | weather/sensor | unbekannt | — |
| HM-SCI-3-FM | `OEQ0677591` | Garage Kontakt | Aussen | binary_sensor | unbekannt | Switch, Number, Contact, Contact |
| HM-LC-Sw4-DR | `OEQ0089821` | Garage Schalter | Aussen | switch | unbekannt | Switch, Number, Switch, Switch … (6) |
| HM-CC-RT-DN | `LEQ0847122` | DG NO Heizung | DG | climate | unbekannt | Number, Number, Number, Number … (10) |
| HM-Sec-SCo | `LEQ1177455` | DG NO Fenster Ost | UG | binary_sensor | unbekannt | Switch, Number, Contact, String |
| HM-CC-RT-DN | `LEQ0847218` | DG Gäste Heizung | DG | climate | unbekannt | Number, Number, Number, Number … (10) |
| HM-CC-RT-DN | `LEQ0846782` | DG SO Heizung | DG | climate | unbekannt | Number, Number, Number, Number … (10) |
| HM-CC-RT-DN | `LEQ0847110` | DG SW Heizung | DG | climate | unbekannt | Number, Number, Number, Number … (10) |
| HM-Sec-SD-2 | `SEQ1987456` | DG SW Rauchmelder | DG | binary_sensor | unbekannt | Switch, Switch, Number |
| HM-CC-RT-DN | `LEQ0847184` | DG Galerie Heizung | DG | climate | unbekannt | Number, Number, Number, Number … (10) |
| HM-CC-RT-DN | `PEQ2166771` | DG Bad Heizung | DG | climate | unbekannt | Number, Number, Number, Number … (10) |
| HM-Sec-SCo | `LEQ1177448` | DG Bad Fenster | UG | binary_sensor | unbekannt | Switch, Number, Contact, String |
| HM-CC-RT-DN | `LEQ0786117` | EG Flur Heizung | EG | climate | unbekannt | Number, Number, Number, Number … (10) |
| HM-CC-RT-DN | `LEQ0846688` | EG Büro Heizung | EG | climate | unbekannt | Number, Number, Number, Number … (9) |
| HM-CC-RT-DN | `LEQ0846628` | EG WC Heizung | EG | climate | unbekannt | Number, Number, Number, Number … (10) |
| HM-CC-RT-DN | `LEQ0783686` | EG Bad Heizung | EG | climate | unbekannt | Number, Number, Number, Number … (10) |
| HM-CC-RT-DN | `QEQ1461749` | EG SZ Heizung | EG | climate | unbekannt | Number, Number, Number, Number … (10) |
| HM-CC-RT-DN | `LEQ0847115` | EG EZ Heizung Ost | EG | climate | unbekannt | Number, Number, Number, Number … (10) |
| HM-CC-RT-DN | `LEQ0847185` | EG EZ Heizung Süd | EG | climate | unbekannt | Number, Number, Number, Number … (10) |
| HM-CC-RT-DN | `LEQ0846682` | EG WZ Heizung | EG | climate | unbekannt | Number, Number, Number, Number … (10) |
| HM-CC-RT-DN | `LEQ0846681` | UG Flur Heizung | UG | climate | unbekannt | Number, Number, Number, Number … (10) |
| HM-Sec-SCo | `LEQ1175183` | UG Flur Tür | UG | binary_sensor | unbekannt | Switch, Number, Contact, String |
| HmIP-SWSD | `000A5F2995DEF6` | UG Flur Rauchmelder | UG | binary_sensor | unbekannt | Switch, Switch, Number |
| HM-CC-RT-DN | `LEQ0784255` | UG SZ | UG | climate | unbekannt | Number, Number, Number, Number … (10) |
| HM-Sec-SCo | `LEQ1177493` | UG SZ Fenster links | UG | binary_sensor | unbekannt | Switch, Number, Contact, String |
| HM-Sec-SCo | `LEQ1175219` | UG SZ Fenster rechts | UG | binary_sensor | unbekannt | Switch, Number, Contact, String |
| HmIP-SWSD | `000A5F2995C469` | UG SZ Rauchmelder | UG | binary_sensor | unbekannt | Switch, Switch, Number |
| HM-CC-RT-DN | `LEQ0847188` | UG Bad Heizung | UG | climate | unbekannt | Number, Number, Number, Number … (10) |
| HM-Sec-SCo | `REQ0540735` | UG Bad Fenster | UG | binary_sensor | unbekannt | Switch, Number, Contact, String |
| HM-CC-RT-DN | `LEQ0847221` | UG Küche Heizung | UG | climate | unbekannt | Number, Number, Number, Number … (10) |
| HM-Sec-SC-2 | `OEQ2059183` | UG Küche Fenster | UG | binary_sensor | unbekannt | Switch, Number, Contact, String |
| HM-CC-RT-DN | `UEQ1322425` | UG WZ Heizung Ost | UG | climate | unbekannt | Number, Number, Number, Number … (10) |
| HM-Sec-SC-2 | `OEQ2058672` | UG WZ Fenster Ost links | UG | binary_sensor | unbekannt | Switch, Number, Contact, String |
| HM-Sec-SC-2 | `OEQ2058684` | UG WZ Fenster Ost rechts | UG | binary_sensor | unbekannt | Switch, Number, Contact, String |
| HM-CC-RT-DN | `LEQ0784622` | UG WZ Heizung Süd | UG | climate | unbekannt | Number, Number, Number, Number … (10) |
| HM-Sec-SC-2 | `OEQ2058626` | UG WZ Fenster Süd | UG | binary_sensor | unbekannt | Switch, Number, Contact, String |
| HmIP-SWSD | `000A5F2995DC6C` | UG WZ Rauchmelder | UG | binary_sensor | unbekannt | Switch, Switch, Number |
| HM-Sec-SD | `LEQ0388477` | Keller Hobby | Keller | binary_sensor | unbekannt | Switch, Switch, Number |
| HM-Sec-SD | `LEQ0388917` | Keller Brenner | Keller | binary_sensor | unbekannt | Switch, Switch, Number |
| HM-Sec-SD | `LEQ0388481` | Keller Rauch | Keller | binary_sensor | unbekannt | Switch, Switch, Number |
| HM-Sec-SD-Team | `T-LEQ0388477` | Keller Rauchmelder | Keller | ? | unbekannt | — |

## Was automatisch entfällt (muss nicht migriert werden)

Diese openHAB-Item-Kategorien brauchst du in HA nicht nachzubauen, sie sind in den
Entities enthalten:

- `*_GetTemp` / `*_SetTemp` → eine `climate`-Entity mit `current_temperature` und `temperature`
- `*_GetMode` / `*_SetModeAuto` / `*_SetModeManual` / `*_SetModeBoost` → HVAC-Modi der climate-Entity
  (`auto`, `heat` für Manuell, `boost` als Preset)
- `*_Battery` / `*_BatteryLow` → `binary_sensor.*_low_battery` (Attribut Batteriestand am Gerät)
- `*_Signal` → Attribut `rssi`/`signal_strength` am Gerät (kein eigenes Item nötig)
- `*_Error` / `FAULT_REPORTING` → Diagnose-Attribute am Gerät
- `*_Valve` → `valve_position`-Attribut bzw. eigener Sensor pro Thermostat
- `Window_*_Error` (Kontaktfehler) → Geräte-Diagnose

Das sind rund 250 der 357 Items, die in HA gratis mitkommen.

## Was als Helfer nachgebaut werden sollte

Die Gruppen aus `Homematic.items` (siehe `packages/homematic.yaml`):

| openHAB-Gruppe | Zweck | HA-Umsetzung |
|---|---|---|
| `gBatteryState` (MAX) | „Irgendein Gerät hat leere Batterie“ | Template-Binary-Sensor über alle `*_low_battery`-Entities |
| `gFire` / `Smoke_*_S` | Rauchalarm | Gruppe aller Rauchmelder → Trigger für Alarm-Automation |
| `gWindows` / `gDoors` | Offen/Zu-Übersicht | Gruppe aller Fenster-/Türkontakte |
| `gTempSet` (MAX) | Höchste Solltemperatur | Template-Sensor (optional) |
| `gSignal` (MIN) | Schwächstes Funksignal | Template-Sensor (optional, Diagnose) |

Die konkreten Entity-IDs (z. B. `binary_sensor.dg_bad_heizung_lowbat`) vergib die CCU
selbst – deshalb stehen sie in `packages/homematic.yaml` als Platzhalter und werden
nach der Ersteinrichtung angepasst.

## Heizungs-Scripts

Die 12 `scripts/Heating*.script` und die 22 Rules in `Heating.rules` (Modus umschalten,
Boost, Soll/Ist-Anzeige-Strings) werden separat in Schritt „Automations migrieren“ als
HA-Scripts/Automations umgesetzt – sie gehören nicht zur Geräte-Migration.

