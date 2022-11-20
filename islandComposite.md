
# Table of Contents

* easyEdit
	* [islandComposite](#easyEdit.islandComposite)
		* [add](#add)
		* [get](#get)

* islandComposite
	* [fields](#fields)
		* [_id](#_id)
		* [bossList](#bossList)
		* [ceo](#ceo)
		* [corporation](#corporation)
		* [enemyList](#enemyList)
		* [island](#island)
		* [missionList](#missionList)
		* [structureList](#structureList)
		* [tileset](#tileset)

&nbsp;

# `easyEdit.islandComposite`

&nbsp;
This module can be used to add new islandComposites to the game, or fetch existing ones.

An islandComposite is the composite of all the parts that makes up an island, its graphics, corporation, ceo, tileset, enemies, bosses, missions and structures.

&nbsp;

## `add`

- `table` &nbsp; `add(string islandComposite_id, string base_islandComposite_id)`

&nbsp;
To add a new islandComposite, start by calling this function. Use a unique `islandComposite_id` for your islandComposite to avoid potential collisions with islandComposites from other mods.

&nbsp;
You can create a blank islandComposite by leaving `base_islandComposite_id` empty, or you can use the id of an existing islandComposite to get a better base to start from. Anything you change after that, will only affect your own islandComposite.

&nbsp;

Example - blank islandComposite:
```lua
local islandComposite = easyEdit.islandComposite:add("islandComposite_example")
```

Example - islandComposite based on Archive island:
```lua
local islandComposite = easyEdit.islandComposite:add("islandComposite_example", "archive")
```

This will return a islandComposite object, which you can build on using table [fields](#fields) found on this page.

&nbsp;

## `get`

- `table` &nbsp; `get(string islandComposite_id)`

&nbsp;
Returns the islandComposite object for an existing islandComposite with this `islandComposite_id`.

| Vanilla IslandComposite id |
| - |
| `"archive"` |
| `"rst"` |
| `"pinnacle"` |
| `"detritus"` |

&nbsp;

# islandComposite

## fields

## `_id`

- `string`

&nbsp;
The unique id for this islandComposite.

&nbsp;

## `bossList`

- `string`

&nbsp;
The id for the bossList associated with this islandComposite.

See [[bossList]] for details on how to create a new bossList entry.

&nbsp;

## `ceo`

- `string`

&nbsp;
The id for the ceo associated with this islandComposite.

See [[ceo]] for details on how to create a new ceo entry.

&nbsp;

## `corporation`

- `string`

&nbsp;
The id for the corporation associated with this islandComposite.

See [[corporation]] for details on how to create a new corporation entry.

&nbsp;

## `enemyList`

- `string`

&nbsp;
The id for the enemyList associated with this islandComposite.

See [[enemyList]] for details on how to create a new enemyList entry.

&nbsp;

## `island`

- `string`

&nbsp;
The id for the island associated with this islandComposite.

See [[island]] for details on how to create a new island entry.

&nbsp;

## `missionList`

- `string`

&nbsp;
The id for the missionList associated with this islandComposite.

See [[missionList]] for details on how to create a new missionList entry.

&nbsp;

## `structureList`

- `string`

&nbsp;
The id for the structureList associated with this islandComposite.

See [[structureList]] for details on how to create a new structureList entry.

&nbsp;

## `tileset`

- `string`

&nbsp;
The id for the tileset associated with this islandComposite.

See [[tileset]] for details on how to create a new tileset entry.

&nbsp;
