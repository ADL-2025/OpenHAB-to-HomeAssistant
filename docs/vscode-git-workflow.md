# Anleitung: Git-Weg – VS Code lokal + Sync in den HA-Config-Ordner

Arbeitsweise: Die Migrations-YAML wird im lokalen Git-Clone (VS Code) gepflegt
und in den Home-Assistant-Config-Ordner übertragen. VS Code schreibt nie
direkt in HA – der Sync geht immer über Git oder Dateikopie.

## 1. Einmalig: Lokal einrichten

1. Repo klonen und in VS Code öffnen:
   `git clone https://github.com/ADL-2025/OpenHAB-to-HomeAssistant.git`
2. Extension „Home Assistant Config Helper" installieren und verbinden
   (`home-assistant.hostUrl` = `http://<HA-IP>:8123`,
   `home-assistant.longLivedAccessToken` = Token aus dem HA-Profil).
   Die Verbindung ausschließlich in den **User-Settings** oder in
   `.vscode/settings.json` pflegen – nie committen (Token wie ein Passwort).

## 2. Einmalig: HA-Seite vorbereiten

Damit HA die Pakete lädt, muss `configuration.yaml` den Include enthalten:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

Die Dateien aus diesem Repo müssen dann im HA-Config-Ordner landen
(`/config/packages/*.yaml` bzw. `packages/` relativ zur `configuration.yaml`).

## 3. Der eigentliche Sync – zwei Varianten

### Variante A: Add-on „Home Assistant Git Pull" (empfohlen, automatisch)

Inoffizielles Add-on, das per Cron `git pull` im Config-Ordner ausführt.

1. Add-on-Store → Repositories →
   `https://github.com/thelast-wallrat/hassio-addons` hinzufügen →
   Add-on **„Home Assistant Git Pull"** installieren.
2. Konfiguration des Add-ons:
   - `repo_url`: `https://github.com/ADL-2025/OpenHAB-to-HomeAssistant`
   - `git_branch`: `main`
   - **Wichtig**: Das Repo enthält `docs/`, `README.md` etc. – der Sync-Ordner
     ist der Config-Ordner. Entweder das Repo **direkt** in `/config` klonen
     und HA-Konfig + Repo verheiraten, oder (sauberer) Variante B nutzen.
   - `deployment_keys` / Token für private Repos – hier nicht nötig (public).
3. Nach jedem `git push` zieht HA die Änderungen selbst; abschließend
   Entwicklerwerkzeuge → YAML → „Alle YAML-Konfigurationen neu laden".

### Variante B: Manuell per Samba (einfach, ohne Add-on)

1. HA-Add-on **„Samba Share"** installieren (falls nicht schon geschehen).
2. Auf dem Mac: Finder → „Mit Server verbinden" → `smb://<HA-IP>` → Share
   `config` mounten.
3. Nach dem Push im Repo die geänderten Dateien kopieren:

```bash
REPO=/pfad/zum/OpenHAB-to-HomeAssistant
CONFIG=/Volumes/config
cp -R "$REPO/packages" "$CONFIG/"
cp "$REPO/configuration.yaml" "$CONFIG/"   # falls abweichend
```

Oder als Alias/Script auf dem Mac, dann ist der Zyklus:
`git pull && ./sync.sh` → in HA YAML neu laden.

## 4. Empfohlener Arbeitszyklus

1. `git pull` (lokale Kopie aktuell halten)
2. In VS Code die Packages bearbeiten – die Config-Helper-Extension
   vervollständigt Entities **gegen die echte Instanz** (praktisch beim
   Ersetzen der `platzhalter_`-IDs nach dem CCU-Setup)
3. YAML lokal validieren (Extension: „Home Assistant: Validate All YAML")
4. `git commit && git push`
5. Sync in HA (Variante A automatisch / Variante B kopieren)
6. Entwicklerwerkzeuge → YAML → Konfiguration neu laden; Automationen
   testweise auslösen (Einzelschritte im Automations-Editor)

## 5. Fallstricke

- **Niemals** `home-assistant.longLivedAccessToken` oder Passwörter
  committen; secrets nur in `secrets.yaml` (liegt im `.gitignore`-Muster).
- `docs/` und `README.md` stören HA nicht – sie liegen einfach mit im Ordner.
- Zwei Orte, eine Wahrheit: Wenn HA und Repo auseinanderlaufen (direkt in HA
  geänderte Dateien), beim nächsten Pull-Konflikt das Repo als Wahrheit
  nehmen und die Änderung dort nachziehen.
- Nach Umbenennen von Entities (z. B. `platzhalter_`-Ersetzung): alte
  Entity-IDs können als „nicht mehr verfügbare Objekte" in HA übrig bleiben –
  dort bereinigen, sonst meldet die Config-Helper-Extension veraltete IDs.
