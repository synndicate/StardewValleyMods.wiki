In Stardew Valley there are several ways to earn money besides just shipping and selling items. This mod keeps track of each income stream separately.

As a simple mod there are no direct ways to track how money is made, instead everything is implemented by checking key contexts/windows where money can be made by monitoring which menus are opened and closed. This is unfortunately not robust and the code will need to be adjusted anytime there is a new way to earn money. For now the mod will chalk everything up to an "unaccounted" category

## Means of Income

These are all of the ways money contributes to a player's total money earned stat by my understanding of the codebase.

| Source | Description | Notes |
| --- | --- | --- |
| **Ship** | Put in the shipping bin overnight | |
| **Shop** | Sold directly to a shop | |
| **Quest** | Money earned as quest rewards | |
| **Mail** | Money received as a mail attachment | |
| **Animal** | Selling an animal (not its products) | |
| **Trash** | Reclaiming value from items trashed in an upgraded trash can | |
| Debug | Debug commands and cheat mods | These are purposely not tracked. See note below |
| Debris | Breaking "coin" debris | While in the game code, this doesn't seem to be implemented in game, not tracked |
| Dialogue | Money gained as a part of a dialogue sequence | This only seems to happen in the [deleted bus content](https://stardewvalleywiki.com/Bus_Stop#Deleted_Content), not tracked |

***
### Note

* Multiplayer and how it interacts with wallets is not supported at this time

* Debug commands and mods that use it (CJB Cheats) will also contribute to a player's total money earned, this should be fixed in the source code and not handled by a mod. See [#6](https://github.com/synndicate/sdv-earnings-tracker/issues/6)



