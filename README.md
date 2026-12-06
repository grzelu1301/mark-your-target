<p align="center"><img src="docs/assets/logo.png" alt="Mark Your Target logo" width="135"></p>

# Mark Your Target

Mark Your Target saves you from editing the same targeting macro every time you hunt a different mob in WoW: Forever. Type `/myt`, pick a name, and save it. If you’re working on a quest with several mobs, save their names as a list.

[CurseForge](https://www.curseforge.com/wow/addons/mark-your-target) · [GitHub releases](https://github.com/grzelu1301/mark-your-target/releases/latest) · [Wago](https://addons.wago.io/addons/mark-your-target) · [Project site](https://grzelu1301.github.io/mark-your-target/)

## Set up the macro

1. Type `/myt` or click the crosshair on the minimap or in MinimapButtonButton.
2. Enter a name, or pick a suggestion. Try `Ghostm` for **Ghostmaw** in Riverglades. Exact matches come first, then matches from your zone. Check **All zones** to search without the local preference, or click **Show more** to go past the first ten results.
3. Click **Save** out of combat. Drag **Mark Your Target** from WoW’s Macros window to your action bar. You can keep that slot whenever you change the name or list.

If you already know the name, enter `/myt Ghostmaw` in chat out of combat. Use `/macro` to find the saved macro. When you use it, it clears your current target, searches for the name you entered, and puts a skull and ping on a living match if WoW allows it.

## Save a list and cycle through it

Enter the first name in `/myt` and click **Add to list**. For additional names, click a suggestion or type a name and click **Add**. Use **Remove** to drop a name, then click **Save list**. The macro tries exact names in order and marks and pings the first living match in range. WoW’s 255-byte macro limit determines how many names fit.

To try one name at a time, save at least two names and open **Keybindings** in `/myt`. Bind **Cycle Targets**. Each press tries the next name with a different raid marker. If one mob is out of range, press again for the next name.

## Quick Target

For a one-off search, type `/mytgt Ghostmaw` out of combat and click **Quick Target** or press its key if you’ve set one. This takes no macro slot. The **Keybindings** panel in `/myt` shows which name is ready and lets you assign a key. The bindings also appear under **Options → Keybindings → Mark Your Target**.

Use `/mytgt [@target]` to prepare your current NPC or player target. To save that name to your macro, use `/myt [@target]`. If you want to send pings, check **Enable Pings** under **Options → Ping System**.

## Install

This release is for **WoW: Forever 1.60.1**. Extract the ZIP into `World of Warcraft/_forever_/Interface/AddOns/`. The file `MarkYourTarget.toc` should be inside the `MarkYourTarget` folder. Fully restart WoW after installing or updating to v1.5.0 so the new keybindings load. MinimapButtonButton is optional.

## Screenshots

| Build a target list | Set shortcuts in the picker | Save to the Macros window |
| --- | --- | --- |
| ![Target list containing Ghost Howl and Ghost Saber with Remove and Save list controls](docs/assets/target-list.png) | ![Keybindings panel with instructions for Quick Target and Cycle Targets](docs/assets/keybindings.png) | ![WoW’s Macros window showing the macro for Ghost Howl and Ghost Saber](docs/assets/macro-window.png) |

| Quick Target | Find a named mob | Minimap crosshair |
| --- | --- | --- |
| ![Quick Target panel beside a skull-marked and pinged Kargath Grunt](docs/assets/quick-target.png) | ![NPC picker showing suggestions for Ghost and a Show more button](docs/assets/search-all-zones.png) | ![Gold arrow pointing to the Mark Your Target icon in MinimapButtonButton](docs/assets/minimap-crosshair.png) |

| Open the picker | Ping reminder |
| --- | --- |
| ![Target picker with the search field, Keybindings and Add to list](docs/assets/choose-target.png) | ![Target picker showing the warning to enable pings](docs/assets/ping-warning.png) |

## NPC data

The picker includes 10,312 English NPC names from Forever spawn records and player sightings. Of those, 10,059 have zone data. You can type any name if it’s missing from the suggestions. See the [data sources, verification, and rebuild steps](DATA-CREDITS.md).

The add-on code is licensed under [GPLv3](LICENSE.md).

Project icon adapted from [Crosshair by Delapouite](https://game-icons.net/1x1/delapouite/crosshair.html), licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). The artwork was recolored and exported as PNG.
