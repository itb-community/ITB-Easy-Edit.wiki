
# Table of Contents

* [Editors](#Easy-Edit-Editors)
    * [List Editors](#List-Editors)
        * [Boss List Editor](#Boss-List-Editor)
        * [Enemy List Editor](#Enemy-List-Editor)
        * [Mission List Editor](#Mission-List-Editor)
        * [Structure List Editor](#Structure-List-Editor)
	* [Island Editor](#Island-Editor)
	* [World Editor](#World-Editor)

&nbsp;

## Easy Edit Editors:
Easy Edit will enable several editors, added to the same menu where you change all other mod loader features, accessed from the `[Mod Content]` button on the Into the Breach main menu screen.

In the [List Editors](#List-Editors) you can change the lists the game has available to pick from when starting a new run. After exiting an editor, all the changes you have made will be saved and applied immediately. No restart is required (unless the world editor has warning symbols on it).

In the [Island Editor](#Island-Editor) you can change the lists that will be used to spawn items on each island.

In the [World Editor](#World-Editor) you can change which island will spawn in which location.

Mods can add items to these lists. The player can also manually adjust these lists through the UI in the various list editors. Lists that are in their **default state** will have a grayed-out button next to them; lists that have been **modified from their default state** by the player or by mods adding items to them will have a red button next to them, which will return the list to its default state if clicked twice. The master "default" button will also reset all lists, and become active if any lists have been edited.

Lists that are in their default state will automatically update if mods that add items to those lists are added or removed. Lists that have been modified from their default state will not automatically update.

Note that the vanilla lists are locked and only items flagged as "default" can be added to them. Lists created by mods can be added to by other mods, or add items from other mods, as long as the second mod has `requirements = {first mod}` in its definition.

To add a "default" item to a list, see the corresponding entry for that list type, but alter the syntax to include `._default` when using the `add` method:

```lua
local missionList = easyEdit.missionList:get("archive")
missionList.addMission(missionList._default , "missionId", LOW_THREAT)
```

*Note: If there are any missing items in any lists (from disabled mods for instance), the lists will not be applied in an attempt to prevent crashes*

&nbsp;

## List Editors
| Functionality | Description |
|-|-|
| Create New List | Click the button -> type a name -> hit enter to create a new empty list |
| Drag-Drop | Drag items from the right area to an item list, or between lists to build your lists. Drop items anywhere else to remove them |
| Ctrl | Holding ctrl when clicking an item will copy it, making it possible to copy items more easily between lists |
| Reset | Clicking a list's reset button will reset lists that have been created with code, or delete lists that have been created with the `Create New List` button |
| Default | This button will reset everything the current editor back to default without any prompt |

*Note: The titled lists don't determine what can spawn on that island. They are just the names of the lists. See the [Island Editor](#Island-Editor) to edit which lists each island will use, and the [World Editor](#World-Editor) to edit which island will spawn in which location*

## Enemy List Editor
Has all the functionality of a [List Editor](#List-Editors), but for enemies, with the following additions:

- Core: The basic 3 Vek that spawn on each island Ex: Firefly, Scorpion
- Unique: The Vek that get added on islands 2-4 Ex: Beetle, Crab
- Bots: The robots that will be used on Pinnacle
- Leaders: The Vek that show up in the final island slot, usually Psions, not to be confused by Vek Bosses

&nbsp;

## Boss List Editor
Same as [Enemy List Editor](#Enemy-List-Editor), but for bosses, with the following additional information:

- Finale I: A unique list, with possible bosses that can spawn in phase one of the final mission
- Finale II: A unique list, with possible bossses that can spawn in phase two of the final mission

*Note: The Finale I and Finale II lists are special lists that cannot be selected in the [Island Editor](#Island-Editor)*

&nbsp;

## Structure List Editor
Same as [Enemy List Editor](#Enemy-List-Editor), but for structures, with the following additional information:

&nbsp;

## Mission List Editor
Same as [Enemy List Editor](#Enemy-List-Editor), but for missions, with the following additional information:

- High Threat: The missions selected that are considered a high threat
- Low Threat: THe missions selected that are considered a low threat

&nbsp;

## Structure List Editor
- Core: Determines which structures will spawn for a core reward
- Rep: Determines which structures will spawn for a reputation reward
- Power: Determines which structures will spawn for a grid/power reward

&nbsp;

## Island Editor
In this editor you can change the lists that will be used to spawn items on each island.

| Item | Description |
|-|-|
| New Island | Click the button -> type a name -> hit enter to create a new empty island |
| Reset | Each island has a reset button, which if clicked will reset islands that have been created with code, or delete islands that have been created with the `New Island` button |
| Default | This button will reset everything the current editor back to default without any prompt |
| Ceo | Change the Ceo for the island |
| Corporation | Change the corporate pilot for the island |
| Island | Change the island graphics for the island |
| Tileset | Change the tileset for missions for the island |
| Enemy List | Change the [Enemy List](#Enemy-List-Editor) for the island |
| Boss List | Change the [Boss List](#Boss-List-Editor) for the island |
| Mission List | Change the [Mission List](#Mission-List-Editor) for the island |
| Structure List | Change the [Structure List](#Structure-List-Editor) for the island |

*Note: A restart is required for island art to change. Enter the [World Editor](#World-Editor) and make sure none of the islands have any warning indicator on them after changing island art*

&nbsp;

## World Editor
Determines which 4 islands the game will have on the island select screen. Drag and drop islands from the right scroll bar to change them.

*Note: A restart is required for island art to change. If any of the islands have a warning indicator, you must restart the game for the art changes to take effect*

&nbsp;
