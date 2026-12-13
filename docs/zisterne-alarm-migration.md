# Migration: Zisterne + Einbruch/Alarm

Quellen in openHAB: `rules/Cistern.rules`, `rules/IntrusionDetection.rules`,
Items `Cistern_*` (KNX.items) und die Kontakt-Items; Mail-Versand über
`mail.things` (MailAction). HA-Umsetzung: `packages/zisterne.yaml` und
`packages/einbruch.yaml`.

## Zisterne (packages/zisterne.yaml)

### Berechnung

- Rohwert: `sensor.zisterne_niveau` (KNX 9/0/0, mA, aus `packages/knx.yaml`).
  Skala 0–20 mA ↔ 0–5 m Füllhöhe.
- **Füllstand Prozent**: wie openHAB „Zisternen Level gemittelt“ — Normierung
  auf RawMin/RawMax, 0–100 % geklemmt, Ausreißer auf ±0,02 % pro Update
  begrenzt (Original: `maxDiff = 0.02`).
- **Füllhöhe**: `2 · R · Prozent/100` (R = 1,1 m).
- **Füllvolumen**: Kreissegment-Formel aus openHAB „Zisternen Level in m3
  berechnen“ (`L·(R²·acos((R−H)/R) − (R−H)·√(2RH−H²))`, L = 2,05 m).

### Kalibrierung

- `input_number.zisterne_raw_min` (Initial 5,0) und
  `input_number.zisterne_raw_max` (Initial 10,88) ersetzen die openHAB-Items
  `Cistern_LevelRawMin/RawMax`.
- Automations „Rohwert-Minimum nachführen“ (Min sinkt nur, wie im Original)
  und „Kalibrierung initialisieren“ (Startwerte bei HA-Start, falls unbekannt).

### ✅ Bugfix gegenüber openHAB

`rules/Cistern.rules` Zeile 38 rechnete mit der **verdrahteten Variable**
`CisternLevelRawMax = 10.88` statt mit dem Item `Cistern_LevelRawMax` — das
regenlose Nachführen des Max-Werts war wirkungslos. In HA geht der
Input-Number-Wert direkt in die Formel ein; das Max-Tracking kann bei Bedarf
per Automation ergänzt werden (vorher im openHAB-System die echten
Min/Max-Werte ablesen und manuell eintragen).

## Einbruch/Alarm (packages/einbruch.yaml)

### Bausteine

- `input_boolean.einbruchdetektion` ersetzt das String-Item
  `KNX_Einbruch_Detection` (`on` = scharf).
- `group.alle_kontakte`: die 16 KNX-Kontakte aus `packages/knx.yaml`
  (Haustür, EG-Fenster/Türen, Kellerfenster/Türen, Hobbyraumtür …).
- `notify.einbruch`: SMTP wie `mail.things` — smtp.vodafonemail.de:587,
  Sender openhab.kaske@vodafonemail.de, Empfänger axel.kaske@nexgo.de.
  Passwort über `!secret smtp_password` (in `secrets.yaml.example` ergänzt).

### Automations (3, 1:1 zu den 3 Rules)

1. **Statuswechsel per Mail** — bei jedem Wechsel von „scharf/unscharf“ eine
   Mail mit dem neuen Zustand.
2. **Alarm bei offenem Kontakt** — Kontakt öffnet sich, während scharf:
   Mail „Einbruchalarm“ mit Liste aller offenen Kontakte. openHAB setzte den
   String bei jedem Kontaktwechsel neu; hier reicht der Gruppen-Trigger
   `to: "on"`, die Mail listet per `expand()` alle offenen Kontakte.
3. **Aktivierungswarnung** — beim Scharfstellen mit offenen Kontakten eine
   Warn-Mail.

### Abweichungen / Hinweise

- **Mailtexte**: openHAB nutzte eigene Kontakt-Namen (z. B. „Kellertreppen-
  fenster“ statt Item-Label „Kellerfenster“). In HA erscheinen die
  Friendly-Names der Binary-Sensoren.
- **SMTP-TLS**: openHAB-Kommentar sagte „security=SSL“ bei Port 587 — das ist
  ungewöhnlich (587 = STARTTLS). Konfiguration: `starttls: true`; falls der
  Server kein STARTTLS bietet, auf Port 465 (implizites SSL) wechseln und
  `starttls` entfernen.
- **Passwort**: Das Original-Dump enthielt nur einen Platzhalter
  („myPassword“) — nichts zu rotieren, aber in `secrets.yaml` eintragen.
