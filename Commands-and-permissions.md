## Commands

| Command | What it does | Permission |
|---|---|---|
| `/afk [reason]` | Goes AFK, or comes back when already AFK | `moafks.afk` |
| `/moafks language [code\|auto]` | Sets the language Mo’Afks speaks to you. `auto` lets the plugin pick it again. Without an argument, lists the languages: click one to pick it | none |
| `/moafks reload` | Reloads `config.yml` and the language files. AFK players stay AFK | `moafks.admin` |
| `/moafks list` | Shows who is AFK and for how long | `moafks.admin` |
| `/moafks locale [player]` | Shows a player’s language, country, and game language | `moafks.admin` |

A player without `moafks.admin` who types `/moafks` gets the language list. The language a player picks stays in their player data across restarts.

## Permissions

| Permission | Default | Gives |
|---|---|---|
| `moafks.afk` | everyone | `/afk` |
| `moafks.admin` | operators | `/moafks reload`, `/moafks list`, `/moafks locale` |
| `moafks.reload` | operators | The 1.x name for `moafks.admin`, still works |

Next: [Configuration](Configuration)
