# Shutter-Migration: openHAB → Home Assistant

Quellen: `rules/Shutter.rules` (3 Rules), Items `ShuttersOpen`/`ShuttersClose`
(`items/KNX.items`, Zeile 91–92).

## Befund: kein eigenes Paket nötig

Die beiden Items sind **virtuelle Taster ohne Channel** – reine UI-Elemente:

- `ShuttersOpen` received command ON → `callScript("ShutterOpen")`, danach
  Item auf OFF zurücksetzen (Momentverhalten)
- `ShuttersClose` received command OFF → `callScript("ShutterClose")`,
  danach auf ON zurücksetzen (Momentverhalten)
- Rule „Initialisieren der Rollläden Schalter": setzt die beiden Items bei
  Systemstart nur auf ihren Ruhestand (OFF/ON)

In Home Assistant sind beide Funktionen bereits vorhanden:

| openHAB | Home Assistant |
|---|---|
| Switch `ShuttersOpen` (+ Rule) | `script.shutter_open` – **bereits migriert** in `packages/simulation.yaml` (12× voll öffnen) |
| Switch `ShuttersClose` (+ Rule) | `script.shutter_close` – **bereits migriert** in `packages/simulation.yaml` (Standard-Positionen, gespiegelte %-Werte) |
| Momentverhalten (postUpdate zurück) | Scripts sind in HA von Natur aus momentan – kein Rücksetzen nötig |
| Init-Rule | entfällt (HA-Skripte haben keinen Zustand) |

Die Skript-Entities können direkt als Buttons auf ein Dashboard gelegt
werden („Rollläden öffnen" / „Rollläden schließen") – funktional identisch
zu den beiden openHAB-Tastern.
