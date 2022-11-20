
# Table of Contents

* easyEdit
	* [bossList](#easyEdit.bossList)
		* [add](#add)
		* [get](#get)

* bossList
	* [fields](#fields)
		* [_id](#_id)
		* [Bosses](#Bosses)
	* [methods](#methods)
		* [addBoss](#addBoss)
		* [copy](#copy)

&nbsp;

# `easyEdit.bossList`

&nbsp;
This module can be used to add new bossLists to the game, or fetch existing ones.

Each island has a bossList associated with it, that describes which bosses can spawn on the island.

&nbsp;

## `add`

- `table` &nbsp; `add(string bossList_id, string base_bossList_id)`

&nbsp;
To add a new bossList, start by calling this function. Use a unique `bossList_id` for your bossList to avoid potential collisions with bossLists from other mods.

&nbsp;
You can create a bossList with a default base by leaving `base_bossList_id` empty, or you can use the id of an existing bossList to get a better base to start from. Anything you change after that, will only affect your own bossList.

&nbsp;

Example - bossList with a default base:
```lua
local bossList = easyEdit.bossList:add("bossList_example")
```

Example - bossList based on bossList from Archive island:
```lua
local bossList = easyEdit.bossList:add("bossList_example", "archive")
```

This will return a bossList object, which you can build on using table [fields](#fields) and [methods](#methods) found on this page.

&nbsp;

## `get`

- `table` &nbsp; `get(string bossList_id)`

&nbsp;
Returns the bossList object for an existing bossList with this `bossList_id`.

| Vanilla BossList id |
| - |
| `"archive"` |
| `"rst"` |
| `"pinnacle"` |
| `"detritus"` |

&nbsp;

# bossList

## fields

## `_id`

- `string`

&nbsp;
The unique id for this bossList.

&nbsp;

## `Bosses`

- `table`

&nbsp;
A list of boss mission id's associated with this island. Use [copy](#copy) or [addBoss](#addBoss) instead of setting this field directly.

&nbsp;

## methods

&nbsp;

## `addBoss`

- `void` &nbsp; `addBoss(table boss_mission_id)`

&nbsp;
Adds the boss mission associated with the specified `boss_mission_id` to the boss mission table ([Bosses](#Bosses)).

Example:
```lua
bossList:addBoss("Mission_ScorpionBoss")
```

&nbsp;

## `copy`

- `void` &nbsp; `copy(table other_bossList)`

&nbsp;
Copies bossList variables from another bossList to this bossList.

Example:
```lua
-- First you must create an bossList object.
local bossList = easyEdit.bossList:add("bossList_example")

-- Then you must fetch the bossList object of an existing bossList.
local other_bossList = easyEdit.bossList:get("pinnacle")

-- Finally you can copy the variables from the other bossList to yours.
bossList:copy(other_bossList)
```

&nbsp;
