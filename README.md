# EasyHelp

> Frei konfigurierbare Hilfe-Seite für `/help`.

![Paper](https://img.shields.io/badge/Paper-26.3-blue) ![Java](https://img.shields.io/badge/Java-25-orange)

Ersetzt den eingebauten `/help`-Befehl durch eine eigene Hilfe, deren Kopfzeile, Einträge und Fußzeile vollständig in der Config gestaltet werden.

## Features

- Eigene `/help`-Seite mit Kopfzeile, Einträgen und Fußzeile (MiniMessage)
- Alte `&`-Farbcodes in bestehenden Configs funktionieren zeilenweise weiter
- Setzt die Standard-Berechtigungen für `plugins`, `version` und `help` der Server-Software auf OP-only
- Standard-Config mit Einträgen zu EasyTeams (`/team`, `/tc`) und ImageFrame
- Übernimmt die Config automatisch aus dem alten Ordner `plugins/CustomHelp`

## Befehle

| Befehl | Beschreibung | Permission |
|--------|--------------|------------|
| `/help` (Alias `/h`) | Zeigt die Hilfe an | `easysystems.help.use` |

## Berechtigungen

| Permission | Standard | Beschreibung |
|------------|----------|--------------|
| `easysystems.help.*` | op | Alle EasyHelp-Berechtigungen |
| `easysystems.help.use` | true | Hilfe anzeigen |

## Konfiguration

`plugins/EasyHelp/config.yml` (gekürzt, die Standard-Config enthält mehr Einträge):

```yaml
prefix: '<gold>EasyHelp</gold> <dark_gray>┃</dark_gray> '
header: '<dark_gray><st>        </st></dark_gray> <gold>Server Help</gold> <dark_gray><st>        </st></dark_gray>'
entries:
  - '<gold>Teams</gold>'
  - '<dark_gray>»</dark_gray> <yellow>/team</yellow> <dark_gray>(</dark_gray><yellow>/status</yellow><dark_gray>)</dark_gray> <dark_gray>-</dark_gray> <gray>Open the team menu (everything else works by clicking)'
  - '<dark_gray>»</dark_gray> <yellow>/tc</yellow> <dark_gray>[</dark_gray><yellow>message</yellow><dark_gray>]</dark_gray> <dark_gray>-</dark_gray> <gray>Team chat: message only your team; without a message you toggle team chat mode'
footer: '<dark_gray><st>                              </st></dark_gray>'
```

| Key | Beschreibung |
|-----|--------------|
| `prefix` | Präfix für Fehlermeldungen im Chat |
| `header` | Kopfzeile (leer = keine) |
| `entries` | Hilfezeilen, ein Listeneintrag pro Zeile. Ist die Liste leer, erscheint eine Fehlermeldung. |
| `footer` | Fußzeile (leer = keine) |

Alle Texte nutzen das [MiniMessage-Format](https://docs.advntr.dev/minimessage/format.html). Zeilen mit alten `&`-Codes (z. B. `&a`) werden weiterhin im Legacy-Format gelesen. Ein `<` im Text muss als `\<` geschrieben werden.

## Installation

1. `EasyHelp-1.0.jar` in den Ordner `plugins/` legen.
2. Server neu starten.

Keine weiteren Plugins nötig (LuckPerms o. Ä. nur zur Rechtevergabe empfohlen). Existiert noch `plugins/CustomHelp/config.yml` und noch keine `plugins/EasyHelp/config.yml`, wird sie beim ersten Start übernommen.

## Build

Voraussetzung: JDK 25 und Maven.

```bash
JAVA_HOME=<JDK 25> mvn clean package
```

Das Ergebnis liegt in `target/EasyHelp-1.0.jar`.

---

Teil von **EasySystems** (Ivcx). Weitere Plugins: EasyBans, EasyDeathCount, EasyLogs, EasyMaintenance, EasyStats, EasyTeams, EasyTweaks, EasyVanish.
