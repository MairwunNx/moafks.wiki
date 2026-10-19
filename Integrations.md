Mo’Afks works alone. Each plugin on this page adds something when it’s installed, and nothing breaks without it.

## PlaceholderAPI

With [PlaceholderAPI](https://modrinth.com/plugin/placeholderapi) installed, Mo’Afks adds:

| Placeholder | Shows |
|---|---|
| `%moafks_afk%` | Whether the player is AFK, as PlaceholderAPI’s true or false |
| `%moafks_afk_time%` | Seconds in the current AFK spell, 0 when not AFK |
| `%moafks_afk_total%` | Seconds AFK across all sessions, so you can leave it out of play time |
| `%moafks_reason%` | The reason given to `/afk`, or nothing |
| `%moafks_tag%` | The `effects.nickname.mark` while AFK, otherwise nothing |

The other way round, write `<papi:name>` in any message to show `%name%` for the player it’s about: `<papi:luckperms_prefix><player>`. Mo’Afks doesn’t look for `%…%` in your text, so a percent sign stays a percent sign. Without PlaceholderAPI the tags show nothing.

## TAB

[TAB](https://modrinth.com/plugin/tab-was-taken) formats the player list and overwrites Mo’Afks’ [AFK] mark. To show the mark through TAB:

1. Install PlaceholderAPI.
2. Set `effects.nickname.enabled: false` in Mo’Afks’ `config.yml`.
3. Put `%moafks_tag%` into TAB’s prefix, in `groups.yml`:

   ```yaml
   _DEFAULT_:
     tabprefix: "%moafks_tag%"
   ```

4. Run `/moafks reload` and `/tab reload`.

TAB also runs the players’ teams. Mo’Afks turns collision off for AFK players through TAB’s API, so other players walk through them.

## MiniPlaceholders

[MiniPlaceholders](https://modrinth.com/plugin/miniplaceholders) does for MiniMessage what PlaceholderAPI does for `%…%` text. With it installed, Mo’Afks adds `<moafks_afk>`, `<moafks_afk_time>`, `<moafks_afk_total>`, `<moafks_reason>`, and `<moafks_tag>`: the same values as the PlaceholderAPI ones, for the player they’re shown for.

The other way round, any MiniPlaceholders tag works in Mo’Afks’ messages and fills in for the player the message is about, like `<player_name>`.

## Plan

With [Plan](https://modrinth.com/plugin/plan) installed, Mo’Afks shows up on its pages:

- **Plugins Overview** on the server page: how many players are AFK now, and a table of them with how long and why.
- A player’s **Plugins** tab: AFK now and why, the time AFK across all sessions, and how many times they went AFK.
- The **players table**: two columns, AFK now and time AFK.

Plan counts AFK time as play time; subtract Mo’Afks’ number to see time really played. Plan reads these values when a player joins or leaves, every few minutes, and whenever someone goes AFK or comes back. The count of times AFK starts with 2.1.0; the time AFK goes back as far as Mo’Afks has counted it.

## Vanish plugins

SuperVanish, PremiumVanish, Essentials, and any vanish plugin that marks hidden players the usual way work without setup. [How AFK works](How-AFK-works#vanished-players) explains what stays hidden.

Next: [FAQ](FAQ)
