# EasyHelp

A freely configurable help page for `/help`. Replace the built-in help with your own header, entries and footer.

EasyHelp replaces the built-in `/help` command with a help page you design entirely in the config. It was previously released as "CustomHelp".

## Features

- Custom `/help` page with header, entries and footer (MiniMessage)
- Old `&` color codes in existing configs keep working, line by line
- Sets the default permissions of the server software's `plugins`, `version` and `help` commands to OP-only
- Default config with entries for EasyTeams (`/team`, `/tc`) and ImageFrame
- Automatically migrates the config from the old `plugins/CustomHelp` folder

## Commands

| Command | Description | Permission |
|---|---|---|
| `/help` (alias `/h`) | Show the help page | `easysystems.help.use` |

## Permissions

| Permission | Default | Description |
|---|---|---|
| `easysystems.help.*` | op | All EasyHelp permissions |
| `easysystems.help.use` | true | View the help page |

## Configuration

`plugins/EasyHelp/config.yml` (shortened; the default config contains more entries). Texts use [MiniMessage](https://docs.advntr.dev/minimessage/format.html); lines containing old `&` codes are read as legacy format. A literal `<` must be written as `\<`.

```yaml
prefix: '<gold>EasyHelp</gold> <dark_gray>┃</dark_gray> '
header: '<dark_gray><st>        </st></dark_gray> <gold>Server Help</gold> <dark_gray><st>        </st></dark_gray>'
entries:
  - '<gold>Teams</gold>'
  - '<dark_gray>»</dark_gray> <yellow>/tc</yellow> <dark_gray>[</dark_gray><yellow>message</yellow><dark_gray>]</dark_gray> <dark_gray>-</dark_gray> <gray>Team chat: message only your team; without a message you toggle team chat mode'
footer: '<dark_gray><st>                              </st></dark_gray>'
```

`prefix` is used for error messages, an empty `header` or `footer` is skipped, and an empty `entries` list shows an error message.

## Requirements

- Paper 26.3 (`api-version: 26.3`); Spigot/Bukkit is not supported as the plugin uses the Paper API
- Java 25
- No required dependencies; a permission plugin such as [LuckPerms](https://luckperms.net/) is only recommended for assigning permissions

## Installation

1. Put `EasyHelp-1.0.jar` into your server's `plugins/` folder.
2. Restart the server.
3. If upgrading from "CustomHelp": if `plugins/CustomHelp/config.yml` exists and `plugins/EasyHelp/config.yml` does not, it is migrated on first start.

## Part of EasySystems

EasyHelp is part of the EasySystems plugin suite by Ivcx (EasyBans, EasyDeathCount, EasyLogs, EasyMaintenance, EasyStats, EasyTeams, EasyTweaks, EasyVanish).

## Support

Source and issues: https://github.com/GGIvcx/EasyHelp
