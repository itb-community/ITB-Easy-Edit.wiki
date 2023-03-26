
# Table of Contents

* easyEdit
	* [enemyList](#easyEdit.enemyList)
		* [add](#add)
		* [get](#get)

* enemyList
	* [fields](#fields)
		* [_id](#_id)
		* [categories](#categories)
	* [methods](#methods)
		* [addEnemy](#addEnemy)
		* [copy](#copy)

&nbsp;

# `easyEdit.enemyList`

&nbsp;
This module can be used to add new enemyLists to the game, or fetch existing ones.

Each island has an enemyList associated with it, that describes which enemies can spawn on the island.

&nbsp;

## `add`

- `table` &nbsp; `add(string enemyList_id, string base_enemyList_id)`

&nbsp;
To add a new enemyList, start by calling this function. Use a unique `enemyList_id` for your enemyList to avoid potential collisions with enemyLists from other mods.

&nbsp;
You can create a enemyList with a default base by leaving `base_enemyList_id` empty, or you can use the id of an existing enemyList to get a better base to start from. Anything you change after that, will only affect your own enemyList.

&nbsp;

Example - enemyList with a default base:
```lua
local enemyList = easyEdit.enemyList:add("enemyList_example")
```

Example - enemyList based on the vanilla enemyList:
```lua
local enemyList = easyEdit.enemyList:add("enemyList_example", "archive")
```

This will return a enemyList object, which you can build on using table [fields](#fields) and [methods](#methods) found on this page.

&nbsp;

## `get`

- `table` &nbsp; `get(string enemyList_id)`

&nbsp;
Returns the enemyList object for an existing enemyList with this `enemyList_id`.

| Vanilla EnemyList id |
| - |
| `"archive"` |
| `"rst"` |
| `"pinnacle"` |
| `"detritus"` |

&nbsp;

# enemyList

## fields

## `_id`

- `string`

&nbsp;
The unique id for this enemyList.

&nbsp;

## `categories`

- `table`

&nbsp;
A 6-length table describing which categories to pick from when picking enemies for an island.

| Valid categories |
| - |
| `Core` |
| `Elite` |
| `Leaders` |

Example of a valid category table:
```lua
enemyList.categories = {
	"Core",
	"Core",
	"Core",
	"Leaders",
	"Unique",
	"Unique"
}
```

This is the vanilla category table.

&nbsp;
It describes that the first, second and third enemies picked for the island will be picked from the "Core" enemy pool. These are the base enemies like Hornet and Scorpion.

The fourth enemy will be picked from the "Leaders" enemy pool. This is the pool where Psions are found.

Lastly, the fifth and sixth enemies will be picked from the "Unique" enemy pool. These are stronger enemies like Crab and Spider.

You can mix these 6 categories however you wish, but there must be 6, and they must be "Core", "Leaders" or "Unique". It is perfectly valid to leave some categories out. For instance if you want an enemyList without any Psions, you just leave out any "Leaders", and replace them with either "Core" or "Unique".

&nbsp;

## methods

&nbsp;

## `addEnemy`

- `void` &nbsp; `addEnemy(string enemyId, string categoryId)`

&nbsp;
Adds an enemy to the enemy list in for the category specified by `categoryId`.

If a `categoryId` other than "Core", "Unique" or "Leaders" is used, the enemy will be added to that category, and will essentially be left in limbo.

Example of a `Scorpion` added to the "Core" enemy pool:
```lua
enemyList:addEnemy("Scorpion", "Core")
```

&nbsp;

## `copy`

- `void` &nbsp; `copy(table other_enemyList)`

&nbsp;
Copies enemyList variables from another enemyList to this enemyList.

Example:
```lua
-- First you must create an enemyList object.
local enemyList = easyEdit.enemyList:add("enemyList_example")

-- Then you must fetch the enemyList object of an existing enemyList.
local other_enemyList = easyEdit.enemyList:get("archive")

-- Finally you can copy the variables from the other enemyList to yours.
enemyList:copy(other_enemyList)
```

&nbsp;
