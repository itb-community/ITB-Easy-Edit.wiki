
# Table of Contents

* easyEdit
	* [structureList](#easyEdit.structureList)
		* [add](#add)
		* [get](#get)

* structureList
	* [fields](#fields)
		* [_id](#_id)
		* [PowAssets](#PowAssets)
		* [RepAssets](#RepAssets)
		* [TechAssets](#TechAssets)
	* [methods](#methods)
		* [addAssets](#addAssets)
		* [copy](#copy)

&nbsp;

# `easyEdit.structureList`

&nbsp;
This module can be used to add new structureLists to the game, or fetch existing ones.

Each island has a structureList associated with it, that describes which structures can spawn on the island.

&nbsp;

## `add`

- `table` &nbsp; `add(string structureList_id, string base_structureList_id)`

&nbsp;
To add a new structureList, start by calling this function. Use a unique `structureList_id` for your structureList to avoid potential collisions with structureLists from other mods.

&nbsp;
You can create a structureList with a default base by leaving `base_structureList_id` empty, or you can use the id of an existing structureList to get a better base to start from. Anything you change after that, will only affect your own structureList.

&nbsp;

Example - structureList with a default base:
```lua
local structureList = easyEdit.structureList:add("structureList_example")
```

Example - structureList based on the vanilla structureList:
```lua
local structureList = easyEdit.structureList:add("structureList_example", "vanilla")
```

This will return a structureList object, which you can build on using table [fields](#fields) and [methods](#methods) found on this page.

&nbsp;

## `get`

- `table` &nbsp; `get(string structureList_id)`

&nbsp;
Returns the structureList object for an existing structureList with this `structureList_id`.

| Vanilla StructureList id |
| - |
| `"vanilla"` |

&nbsp;

# structureList

## fields

## `_id`

- `string`

&nbsp;
The unique id for this structureList.

&nbsp;

## `PowAssets`

- `table`

&nbsp;
A list of structure id's for structures rewarding power. Use [copy](#copy) or [addAssets](#addAssets) instead of setting this field directly.

&nbsp;

## `RepAssets`

- `table`

&nbsp;
A list of structure id's for structures rewarding reputation. Use [copy](#copy) or [addAssets](#addAssets) instead of setting this field directly.

&nbsp;

## `TechAssets`

- `table`

&nbsp;
A list of structure id's for structures rewarding cores. Use [copy](#copy) or [addAssets](#addAssets) instead of setting this field directly.

&nbsp;

## methods

&nbsp;

## `addAssets`

- `void` &nbsp; `addAssets(table structure_id_table)`

&nbsp;
Adds all the structures referred to in the provided `structure_id_table`. All structures will be entered into the correct tables ([PowAssets](#PowAssets)/[RepAssets](#RepAssets)/[TechAssets](#TechAssets)) according to their respective `Reward` types (see: [CreateStructure](global-functions#CreateStructure)).

Example:
```lua
structureList:addAssets{
	"Str_Power",
	"Str_Nimbus",
	"Str_Battery",
	"Str_Power",
	"Str_Robotics",
	"Str_Research",
	"Str_Bar",
	"Str_Clinic",
}
```

_This is the vanilla structure list._

&nbsp;

## `copy`

- `void` &nbsp; `copy(table other_structureList)`

&nbsp;
Copies structureList variables from another structureList to this structureList.

Example:
```lua
-- First you must create an structureList object.
local structureList = easyEdit.structureList:add("structureList_example")

-- Then you must fetch the structureList object of an existing structureList.
local other_structureList = easyEdit.structureList:get("vanilla")

-- Finally you can copy the variables from the other structureList to yours.
structureList:copy(other_structureList)
```

&nbsp;
