* [Integration](#integration)
    * [PlaceholderAPI](#placeholderapi)
* [Messages and Commands](#messages-and-commands)
    * [Internal Placeholders](#internal-placeholders)


***


# Integration
Supported: `v1.0.3+`  
These are placeholders that this plugin registers with other placeholder plugins.  
[If you need a certain placeholder that isn't implemented, open a feature request.](https://github.com/masterdoctor/SquidHQ-Reef/issues)

## PlaceholderAPI
* `%squidhq_players_using_launcher%` - Gets the number of players using the launcher. (`int`)
* `%squidhq_players_using_launcher_percentage%` - Gets the percentage of players using the launcher out of the players online. (`int`)
* `%squidhq_is_player_{player}_using_launcher%` - Determines if a certain player is using the launcher. Where `{player}` is the player. (`boolean`)
<!-- To distinguish between player-specific and non-player-specific placeholders --><br>

* `%squidhq_is_using_launcher%` - Determines if the player is using the launcher (for scoreboard, etc.) (`boolean`)

***


# Messages and Commands
Supported: `v1.0.0+`  
The messages and commands in this plugin support these placeholders.

## Internal Placeholders

* `{player}` - The name of the player that triggered the event.
* `{displayname}` - The displayname of the player that triggered the event.
* `{uuid}` - The UUID of the player that triggered the event.