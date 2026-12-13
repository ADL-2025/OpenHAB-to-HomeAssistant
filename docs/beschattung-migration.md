# Beschattung-Migration: openHAB → Home Assistant

Quellen: `rules/Shadow.rules` (5 Rules), `scripts/SunprotectionRoofWindow.script`,
Item `SunProtection` (aus `House.items`).

## Schalter

- `SunProtection` → `input_boolean.sonnenenschutz` („Beschattung")
- `temphigh` (Rule-lokale Variable) → `input_boolean.sonnenschutz_hitze`
- `Sunset_Event` / `Elevation` / `Azimuth` (astro) → `sun.sun`-Trigger/-Attribute

## Regel-für-Regel-Mapping (in `packages/beschattung.yaml`)

| openHAB-Rule | HA-Umsetzung |
|---|---|
| If SunProtection is ON (cron alle 15 Min) | `beschattung_dachfenster_periodisch`: Dachfenster-GA DOWN (openHAB 100) |
| If SunProtection is switched to ON | `beschattung_dachfenster_aktivierung` → Script (Fenster UP → 30 s → Rollladen zu → Fenster DOWN) |
| If SunProtection is ON and sun elevation is high | `beschattung_dachfenster_sonne`: Trigger auf `sun.sun`-Attribute Elevation > 30 bzw. Azimuth > 180, Bedingung `above_horizon` → Script (Guard wie im Original: nur wenn Rollladen nicht schon zu) |
| If SunProtection is ON and sunset | `beschattung_dachfenster_sonnenuntergang`: Rollladen öffnen |
| rollershutterdown-if-hot 9:30–17:30 | `beschattung_hitze` (Trigger: `current_temperature` > 23 °C an WZ/EZ_O/EZ_S; 7 Rollläden auf openHAB-80 = HA-20) + `beschattung_hitze_ende` (17:30 öffnen) – ersetzt die openHAB-`createTimer`-Logik |

## ⚠️ Dachfenster: Widersprüchliche Kommentare im Original

`Window_DG_Galerie` (KNX-GA 4/0/0, Typ Up/Down) wird im Original mit
`sendCommand(0)`/`sendCommand(100)` gefahren. Die Kommentare behaupten
„0 = Fenster schließen" – das widerspricht der openHAB-Rollladen-Konvention
(0 = offen/UP). Möglich: der Dachfenster-Aktor ist genau so verdrahtet.

**Entscheidung der Migration:** Die **GA-Sequenz ist massgeblich** und wird
exakt übernommen (openHAB 0 → HA `open_cover` = GA UP; openHAB 100 → HA
`close_cover` = GA DOWN). HA sendet dieselben GA-Werte wie openHAB, das
physikalische Verhalten ist daher identisch – egal welche Interpretation
richtig ist. Trotzdem beim ersten Test beobachten (Punkt in README
Inbetriebnahme ergänzt).

## Vereinfachungen (dokumentiert)

- **Hitzesicherung einmal pro Tag:** openHAB setzte `temphigh` zurück, sobald
  alle drei Temperaturen ≤ 23 °C waren (mehrfaches Auslösen pro Tag möglich).
  In HA bleibt die Hitzesicherung bis 17:30 aktiv – verhindert Flattern,
  Ergebnis am Tag identisch.
- Der 17:30-Timer feuert in openHAB unabhängig von späteren
  SunProtection-Änderungen; in HA entsprechend nur an die Hitzesicherung
  gekoppelt, nicht an `sonnenenschutz`.
