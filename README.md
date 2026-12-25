# openHAB 4.3 → Home Assistant Migration

Arbeitsstand der Konvertierung. Quelle: `openhab-conf-gesamt.txt` (kompletter
`conf`-Ordner). Jede migrierte Domain hat ein eigenes Paket und ein eigenes
Dokument, damit nachvollziehbar ist, was wie umgesetzt wurde.

## Stand

| Domain | Status | Ergebnis |
|---|---|---|
| KNX | ✅ migriert | `packages/knx.yaml` – 46 Lichter, 17 Rollläden/Dachfenster, 30 Kontakte, 1 Sensor (Zisterne), Gruppenadressen unverändert |
| Homematic | ✅ migriert | `docs/homematic-migration.md` (43 Geräte, Zuordnungstabelle) + `packages/homematic.yaml` (Helfer-Vorlage) |
| Automations: Heizung | ✅ migriert | `packages/heizung.yaml` – 7 Scripts (Auto/Boost/Aus/Reduziert, OG/UG), 2 Automations (Büro-Nacht, Start); 20 Soll/Ist-Anzeige-Rules entfallen (climate-Entities); Fenster-auf-Reduktion folgt im Schritt Fenster |
| Automations: Fenster | ✅ migriert | `packages/fenster.yaml` – 17 Automations (1:1 zu den 17 Rules): Kontakt offen → 4,5 °C manuell, zu → 17 °C + Auto. Schließt die Heizungslogik ab |
| Automations: Wetter | ✅ migriert | `packages/wetter.yaml` + `docs/wetter-migration.md` – 8 Automations, Min/Max-Helfer, Lux-Template, utility_meter (Regen h/J), OWM-Station-Upload via rest_command; Astro → sun/moon-Integrationen |
| Automations: SolarBatterie | ✅ migriert | `packages/solarbatterie.yaml` + `docs/solarbatterie-migration.md` – sonnen-Integration, Riemann-Summe → utility_meter (Tagesenergie), Peak-/Rekord-Helfer + 6 Automations |
| Automations: Simulation | ✅ migriert | `packages/simulation.yaml` + `docs/simulation-migration.md` – Bewohnt-Simulation (input_boolean, 8 Automations, Zufallszeiten 1:1), ShutterOpen/Close als Scripts (Positionen gespiegelt), Gruppen Lichter/Steckdosen/Rollläden |
| Automations: Beschattung | ✅ migriert | `packages/beschattung.yaml` + `docs/beschattung-migration.md` – Sonnenschutz Dachfenster (Elevation/Azimuth/Sonnenuntergang), Hitzesicherung EG 9:30–17:30; GA-Sequenzen 1:1, verdrahtete Dachfenster-Kommentare dokumentiert |
| Automations: Shutter | ✅ migriert | `docs/shutter-migration.md` – ShuttersOpen/Close waren virtuelle Taster ohne Channel; Funktionen sind die bereits migrierten Scripts `shutter_open`/`shutter_close`, kein eigenes Paket nötig |
| Automations: Zisterne | ✅ migriert | `packages/zisterne.yaml` + `docs/zisterne-alarm-migration.md` – 3 Template-Sensoren (Prozent mit ±0,02-Ausreißerbegrenzung, Füllhöhe, Volumen), Kalibrierung als Input-Numbers; **Bugfix**: RawMax-Item statt fixer Variable |
| Automations: Alarm | ✅ migriert | `packages/einbruch.yaml` + `docs/zisterne-alarm-migration.md` – 3 Automations 1:1, Kontakt-Gruppe (16), SMTP-Benachrichtigung via `notify.einbruch` (`!secret smtp_password`) |
| Automations: House | ✅ migriert | `packages/house.yaml` + `docs/house-migration.md` – DarkBright als input_boolean, Dunstabzugshaube-Watchdog, Adventslicht, Garage-Impulse, Start-Mail; 2 Rules bereits in Beschattung, 1 Rule im Original deaktiviert, Mond-Auf/Untergang offen |
| Gruppen (Übersicht) | ✅ migriert | `packages/gruppen.yaml` – Alle KNX (94) / Alle Homematic (56), Beleuchtung (nur einzelne Lampen), Steckdosen, Rollläden & Markisen, Fenster & Türen, Heizung sowie Raumklima (Fenster + Heizung) |
| Wetter (OpenWeatherMap) | ✅ dokumentiert | `docs/owm-migration.md` – UI-Integration (kein YAML): Key rotieren, Standort 48.850337/8.937062, Modus Daily; die 14 OWM-Items werden nur angezeigt, keine Rule nutzt sie |
| sonnen-Batterie | ✅ umgesetzt | `packages/sonnen.yaml` – 7 Sensoren über lokale REST-API v2 (`http://192.168.2.69/api/v2/status`), IDs endgültig; `solarbatterie.yaml` verweist direkt darauf. Alternative UI-Integration + Token-Hinweis: `docs/sonnen-migration.md` (Pfad A/B) |
| Astro/Sonne | ⬜ offen | HA-`sun`-Integration (+ `ephemeris` für Tageszeiten) |
| Persistenz (rrd4j) | ⬜ offen | HA-Recorder + InfluxDB/LTS je nach Bedarf (Charts) |
| Sitemap/UI | ⬜ offen | HA-Dashboards neu aufbauen (nicht 1:1) |

## Struktur

```
configuration.yaml          Grundgerüst mit packages-Einbindung
packages/
  knx.yaml                  komplette KNX-Konfiguration (selbständig aktivierbar)
  homematic.yaml            Helfer-Vorlagen (nach CCU-Einrichtung IDs ersetzen)
docs/
  homematic-migration.md    Einrichtung CCU-Integration + Gerätetabelle (43 Geräte)
```

## Vorgehen bei Inbetriebnahme

1. `configuration.yaml` als Vorlage übernehmen bzw. packages-Abschnitt einfügen.
2. In `packages/knx.yaml` `local_ip` eintragen (IP des HA-Servers).
3. KNX-Integration testen: ein Licht schalten, Rückmeldung prüfen. Die
   state_address-Listen sind 1:1 aus openHAB übernommen – falls eine Lampe
   keinen Status liefert, die eigene GA aus `state_address` entfernen und in
   der ETS prüfen, ob der Aktor dort Status sendet.
4. Rollläden: einmal Position fahren und prüfen; falls Position invertiert
   erscheint (0 % = zu statt offen), bei der betreffenden Cover-Entity
   `invert_position: true` ergänzen.
5. HomeMatic-CCU-Integration im UI einrichten (docs/homematic-migration.md),
   dann `packages/homematic.yaml` mit echten Entity-IDs aktivieren.
6. Erst danach die Automations-Migration angehen.

## Workflow

- Konfiguration lokal in VS Code pflegen (Extension „Home Assistant Config
  Helper") und per Git in den HA-Config-Ordner syncen: siehe
  `docs/vscode-git-workflow.md` (Git-Pull-Add-on oder Samba-Kopie).

## Bemerkungen

- **KNX-Domains korrigiert** (Übersichts-Gruppen): Die Steckdosen/Szenen-
  Schalter (Plug\_*, Terrassenlicht ein/aus, Haustürschloss, Zisterne Error)
  standen fälschlich im `light`-Domain und landeten damit unter Beleuchtung;
  sie sind jetzt korrekt `switch.*`. Damit stimmen auch die bestehenden
  `switch.`-Referenzen in `simulation.yaml` und `house.yaml` wieder.
- **Entity-Slugs vereinheitlicht**: HA erzeugt aus „ü" ein `u` (nicht
  `ue`/`ae`); fälschliche IDs (`…tuer`, `alle_rolllaeden`) wurden auf
  `…tur`, `alle_rollladen` korrigiert (Fenster/Einbruch/House/Simulation +
  zugehörige Docs).
- openHAB-GA-Semantik: `<GA` = lesbar (Status-Anfangsabfrage), `GA1+GA2` =
  erste GA schalten, weitere nur zuhören. In HA umgesetzt als `address` +
  `state_address`-Liste.
- `Aussen_Terrasse_Aus/Ein` (0/0/7, 0/0/8) sind Einzel-Kommando-GAs (Szenen),
  in HA als schaltbare Switch-Entities ohne Status.
- Die 4 Außenlicht-Status-Rückmeldungen (1/4/9–1/4/12, „Return“) sind als
  eigene Binary-Sensoren umgesetzt; alternativ können sie als
  `state_address` der jeweiligen Lampe dienen. Label „Balkon Return“ (1/4/12)
  ist in openHAB vermutlich vertauscht mit „Nord“ – vor Aktivierung prüfen.
- Zisternen-Bug aus openHAB (`CisternLevelRawMax`-Variable vs.
  `Cistern_LevelRawMax`-Item, rules/Cistern.rules Zeile 38 nutzt den
  festen Wert 10.88): in HA sauber als Input-Number lösen, nicht wiederholen.
- **Sicherheit:** Der OpenWeatherMap-API-Key lag im Klartext in
  `things/OpenWeatherMap.things` und im hochgeladenen Dump → Key bei OWM
  rotieren. In HA gehört der Key ins Integration-UI, nie in YAML.
