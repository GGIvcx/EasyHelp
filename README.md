# EasyHelp

> Freely configurable help page for `/help`.

![Paper](https://img.shields.io/badge/Paper-26.3-blue) ![Java](https://img.shields.io/badge/Java-25-orange)

Replaces the built-in `/help` command with its own help page, whose header, entries and footer are fully designed in the config.

## Features

- Custom `/help` page with header, entries and footer (MiniMessage)
- Old `&` color codes in existing configs keep working line by line
- Sets the default permissions for `plugins`, `version` and `help` of the server software to OP-only
- Default config with entries for EasyTeams (`/team`, `/tc`) and ImageFrame
- Automatically takes over the config from the old `plugins/CustomHelp` folder

## Commands

| Command | Description | Permission |
|--------|--------------|------------|
| `/help` (alias `/h`) | Shows the help | `easysystems.help.use` |

## Permissions

| Permission | Default | Description |
|------------|----------|--------------|
| `easysystems.help.*` | op | All EasyHelp permissions |
| `easysystems.help.use` | true | Show the help |

## Configuration

`plugins/EasyHelp/config.yml` (abridged, the default config contains more entries):

```yaml
prefix: '<gold>EasyHelp</gold> <dark_gray>┃</dark_gray> '
header: '<dark_gray><st>        </st></dark_gray> <gold>Server Help</gold> <dark_gray><st>        </st></dark_gray>'
entries:
  - '<gold>Teams</gold>'
  - '<dark_gray>»</dark_gray> <yellow>/team</yellow> <dark_gray>(</dark_gray><yellow>/status</yellow><dark_gray>)</dark_gray> <dark_gray>-</dark_gray> <gray>Open the team menu (everything else works by clicking)'
  - '<dark_gray>»</dark_gray> <yellow>/tc</yellow> <dark_gray>[</dark_gray><yellow>message</yellow><dark_gray>]</dark_gray> <dark_gray>-</dark_gray> <gray>Team chat: message only your team; without a message you toggle team chat mode'
footer: '<dark_gray><st>                              </st></dark_gray>'
```

| Key | Description |
|-----|--------------|
| `prefix` | Prefix for error messages in chat |
| `header` | Header line (empty = none) |
| `entries` | Help lines, one list entry per line. If the list is empty, an error message appears. |
| `footer` | Footer line (empty = none) |

All texts use the [MiniMessage format](https://docs.advntr.dev/minimessage/format.html). Lines with old `&` codes (e.g. `&a`) are still read in the legacy format. A `<` in the text must be written as `\<`.

## Installation

1. Put `EasyHelp-1.0.jar` into the `plugins/` folder.
2. Restart the server.

No other plugins required (LuckPerms or similar only recommended for assigning permissions). If `plugins/CustomHelp/config.yml` still exists and no `plugins/EasyHelp/config.yml` yet, it is taken over on the first start.

## Build

Requirements: JDK 25 and Maven.

```bash
JAVA_HOME=<JDK 25> mvn clean package
```

The result is in `target/EasyHelp-1.0.jar`.

---

Part of **EasySystems** (Ivcx). Other plugins: EasyBans, EasyDeathCount, EasyLogs, EasyMaintenance, EasyStats, EasyTeams, EasyTweaks, EasyVanish.
