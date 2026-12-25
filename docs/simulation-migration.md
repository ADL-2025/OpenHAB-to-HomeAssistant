# Simulation-Migration: openHAB → Home Assistant

Quellen: `rules/Simulation.rules` (8 Rules), `scripts/ShutterOpen.script` +
`scripts/ShutterClose.script`, Gruppen `gLights`/`gSockets`/`gShutters`,
Item `LifeSimulation` (aus `House.items`).

## Steuerung

`LifeSimulation` (Switch) → `input_boolean.lebenssimulation`
(„Bewohnt-Simulation", schaltbar im Dashboard, ideal für eine Automation
„Urlaub = an").

## Regel-für-Regel-Mapping (in `packages/simulation.yaml`)

| openHAB-Rule | HA-Umsetzung |
|---|---|
| Bewohnt Simulation ON/OFF | Automation `simulation_modus`: an → `script.heizung_auto`, aus → `script.heizung_reduziert_og`. **Wie im Original nur OG/EG** – UG-Heizung bleibt unberührt (openHAB-Hintereinandlung, dokumentiert) |
| morgens aufstehen (Woche), 6:00 | Script `simulation_morgens_woche`: Bad (Start 1–3 min, Dauer 5–10), Galerie (1–11 / 5–15), Küche Theke (2–7 / 5–50), **parallel** wie die openHAB-Timer |
| morgens aufstehen (Wochenende), 8:30 | Script `simulation_morgens_wochenende` (Zeitfenster wie Original) |
| Gute-Nacht Einschalten, 18:00 | Script `simulation_gutenacht_einschalten`: Bad an nach 60–65 min, Galerie/Küche nach 5–15 min (kein Ausschalten – wie im Original) |
| Gute-Nacht Ausschalten, 22:00 (+1–31 min) | Automation `simulation_gutenacht_ausschalten`: alle Lichter + Steckdosen aus |
| morgens Rollläden (Woche/Wochenende) | 2 Automations: Zufallsdelay 10–30 min → `script.shutter_open` |
| abends (22:00 **oder** Sonnenuntergang) | Automation `simulation_rollo_abends` mit `sun`-Trigger (ersetzt `Sunset_Event`) → `script.shutter_close` |

Zufallszeiten: openHAB `Math::random`-Intervalle wurden 1:1 in Sekundenbereiche
übernommen (`(range(a, b) | random)`).

## ShutterOpen / ShutterClose als Scripts

- `script.shutter_open`: 12× voll öffnen (openHAB `UP` – keine Positionen)
- `script.shutter_close`: individuelle Standard-Positionen, kein DOWN (openHAB
  sendete hier kein `DOWN` – übernommen)

**Positions-Skala gespiegelt:** openHAB-Rollladen 100 % = zu, HA-Cover
100 % = offen. Übernommen: openHAB 80 → HA 20, 77 → 23, 94 → 6, 85 → 15,
70 → 30. Gilt unter der Annahme, dass die KNX-Cover ohne `invert_position`
richtig stehen (einmalig prüfen, siehe README Inbetriebnahme Punkt 4).

## Neue Gruppen (Ersetzungen für gLights/gSockets/gShutters)

`group.alle_lichter` (33 Entities: alle KNX-Lichter + 2 Homematic-Garagelampen
als Platzhalter), `group.alle_steckdosen` (2 Homematic + 8 KNX; Dunstabzughaube ausgenommen),
`group.alle_rolllaeden` (17 KNX-Cover). Damit funktionieren auch spätere
Alles-aus-Automationen wie in openHAB.

## Offene Randnotizen

- openHAB setzte in „create owm weather station" `WeatherChartPeriod` – war
  dort reiner Zufalls-Nebeneffekt, nicht migriert.
- Die Simulation nutztKNX-Zentral-GAs (0/0/1/0/0/3 …) nicht, sondern schaltet
  individual – Verhalten identisch zum Original.
- Empfehlung: `input_boolean.lebenssimulation` im Dashboard sichtbar machen
  und zusätzlich eine kleine Automation „Urlaub-Kalender → Simulation an/aus"
  ergänzen (nicht Teil der 1:1-Migration).
