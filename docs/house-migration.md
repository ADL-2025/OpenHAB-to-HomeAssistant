# Migration: House.rules

Quelle: `rules/House.rules` (24 Rules, davon 1 im Original auskommentiert).
Umsetzung: `packages/house.yaml`. **Damit sind alle 11 Rule-Dateien migriert.**

## Übersicht

| openHAB-Rule | HA-Umsetzung |
|---|---|
| If SunProtection is ON (15-Min-Cron) | bereits in `packages/beschattung.yaml` (`beschattung_dachfenster_periodisch`) |
| If SunProtection is switched to ON | bereits in `packages/beschattung.yaml` (`beschattung_dachfenster_aktivierung` + `script.sonnenschutz_dachfenster`) |
| Haustür Schloss abgeschlossen | `house_haustuer_abgeschlossen` — abgeschlossen → Lichter/Steckdosen aus, Lebenssimulation an; entriegelt → Simulation aus. Die IntrusionDetection-Zeilen waren im Original auskommentiert (bewusst nicht nachgezogen) |
| EG_HaustuerSchloss to OPEN | `house_haustuerschloss_impuls` — 5 s Impuls |
| initialize Dunstabzughaube to ON | `house_dunstabzughaube_init` |
| Dunstabzughaube to OFF | `house_dunstabzughaube_wieder_an` |
| Dunstabzughaube to ON (8 Kontakte) | `house_dunstabzughaube_kontakte` |
| set Luminosity_Aussen_Haustuer to OPEN (Start) | entfällt — HA-Sensoren liefern echte Werte, kein Workaround nötig |
| set DarkBright object ON/OFF (4 Luminosity) | `house_darkbright_luminosity` |
| reset DarkBright (Sonnenaufgang) | `house_darkbright_reset_sonnenaufgang` |
| set DarkBright (Sonnenuntergang, Brightness < 50) | `house_darkbright_sonnenuntergang` |
| initialize DarkBright (06–18 Uhr) | `house_darkbright_initialisieren` |
| Licht an Haustür EG | `house_licht_haustuer_eg` |
| Licht an Haustür UG | `house_licht_haustuer_ug` |
| Update time every minute | Template-Sensor `sensor.datum_und_zeit` (aktualisiert selbst, keine Automation nötig) |
| send email on system started | `house_mail_beim_start` via `notify.einbruch` |
| Update moon rise and moon set time | ⚠️ offen — HA-`moon`-Integration liefert keine Auf-/Untergangszeiten; Ersatz z. B. über HACS „sun2“, dann Template-Sensor ergänzen |
| Adventlight on in the morning (05:30) | `house_advent_licht_morgens` |
| Adventlight on (dunkel) | `house_advent_licht_an` |
| Adventlight off (hell) | `house_advent_licht_aus` |
| Adventlight off at midnight | `house_advent_licht_mitternacht` |
| Garage Links Taster (2-s-Impuls) | `house_garage_taster_links` |
| Garage Rechts Taster (2-s-Impuls) | `house_garage_taster_rechts` |
| *(auskommentiert) set DarkBright via WeatherBrightness* | nicht migriert (war im Original deaktiviert) |

## Zentrales Konstrukt: DarkBright

openHAB nutzte das Item `DarkBright` als Pseudo-Zustand (Empfang GA 7/1/0,
per `sendCommand` von Rules gesetzt, von Licht-Rules gelesen). In HA:

- `input_boolean.darkbright_hell` — **ON = hell**, gepflegt von den
  DarkBright-Automations oben, gelesen von `house_licht_haustuer_eg/ug` und
  den Adventslicht-Automations.
- Der KNX-Binary-Sensor `binary_sensor.dunkel_hell` (GA 7/1/0) bleibt als
  reine Bus-Rückmeldung erhalten; die OH-Regeln triggerten aber nie direkt
  auf ihn, daher keine Automation.

Schwelle: `HellDunkelThresshold = 50` (Wetterstations-Rohwert
`sensor.platzhalter_wetterstation_helligkeit`).

## PLATZHALTER-Entities (nach CCU-Setup ersetzen)

- `binary_sensor.platzhalter_ug_flur_tuer` — HM-Sec-SCo `LEQ1175183`
  („UG Flur Tür“, Original-Item `Door_UG_Flur_State`)
- `light.platzhalter_garage_advent_light` — HM-LC-Sw4-DR `OEQ0089821`, Kanal 4
  (`GarageAdventLight`)
- `switch.platzhalter_garage_schalter_kanal1/kanal2` — HM-LC-Sw4-DR
  `OEQ0089821`, Kanäle 1/2 (`GarageLinks/RechtsTaster`)
- `switch.platzhalter_funk_steckdose_1/2` — HM-LC-Sw1-Pl-DN-R1
  `PEQ1449827` / `PEQ1449899` (`Steckdose1/2`)
- `sensor.platzhalter_wetterstation_helligkeit` — HM-WDS100-C6-O-2
  `NEQ1648780`, Brightness

Hinweis: `simulation.yaml` (Gruppe `alle_lichter`) verwendet für die Garage
ebenfalls PLATZHALTER-IDs — beim CCU-Setup bitte die IDs dort und hier
einheitlich anpassen.

## Sonstige Hinweise

- **Mail beim Start**: Betreff im Original „!!! openHAB system started !!!“ —
  hier bewusst auf Home Assistant umbenannt; Empfänger wie Alarm
  (axel.kaske@nexgo.de) über `notify.einbruch`.
- **Dunstabzugshaube**: Die OFF-Erkennung ist ein „watchdog“ (dauerhaft AN
  außer 5-Min-Fenster). Die Automations verhalten sich 1:1; beachte, dass
  `house_dunstabzughaube_init` beim HA-Start delayed in einer Automation
  wartet (kein Neustart-Problem, HA setzt Automations nach Neustart fort).
- **Datum/Zeit-Sensor**: `device_class: timestamp`, für Anzeige in
  Dashboards konfigurierbar; Original-Format
  `%1$tA, %1$td. %1$tB %1$tY -- %1$tR` („Montag, 01. Januar 2024 -- 12:00“)
  kann im Dashboard über Lokalisierung erreicht werden.
