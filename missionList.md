
# Table of Contents

* easyEdit
	* [missionList](#easyEdit.missionList)
		* [add](#add)
		* [get](#get)

* missionList
	* [fields](#fields)
		* [_id](#_id)
		* [Missions_High](#Missions_High)
		* [Missions_Low](#Missions_Low)
	* [methods](#methods)
		* [addMission](#addMission)
		* [copy](#copy)

&nbsp;

# `easyEdit.missionList`

&nbsp;
This module can be used to add new missionLists to the game, or fetch existing ones.

Each island has a missionList associated with it, that describes which missions can spawn on the island.

&nbsp;

## `add`

- `table` &nbsp; `add(string missionList_id, string base_missionList_id)`

&nbsp;
To add a new missionList, start by calling this function. Use a unique `missionList_id` for your missionList to avoid potential collisions with missionLists from other mods.

&nbsp;
You can create a missionList with a default base by leaving `base_missionList_id` empty, or you can use the id of an existing missionList to get a better base to start from. Anything you change after that, will only affect your own missionList.

&nbsp;

Example - missionList with a default base:
```lua
local missionList = easyEdit.missionList:add("missionList_example")
```

Example - missionList based on the archive island missionList:
```lua
local missionList = easyEdit.missionList:add("missionList_example", "archive")
```

This will return a missionList object, which you can build on using table [fields](#fields) and [methods](#methods) found on this page.

&nbsp;

## `get`

- `table` &nbsp; `get(string missionList_id)`

&nbsp;
Returns the missionList object for an existing missionList with this `missionList_id`.

| Vanilla MissionList id |
| - |
| `"archive"` |
| `"rst"` |
| `"pinnacle"` |
| `"detritus"` |

&nbsp;

# missionList

## fields

## `_id`

- `string`

&nbsp;
The unique id for this missionList.

&nbsp;

## `Missions_High`

- `table`

&nbsp;
A list of mission id's for high threat missions. Use [copy](#copy) or [addMission](#addMission) instead of setting this field directly.

&nbsp;

## `Missions_Low`

- `table`

&nbsp;
A list of mission id's for low threat missions. Use [copy](#copy) or [addMission](#addMission) instead of setting this field directly.

&nbsp;

## methods

&nbsp;

## `addMission`

- `void` &nbsp; `addMission(string mission_id, boolean is_high_threat)`

&nbsp;
Adds the mission associated with the specified `mission_id` to one of the mission tables ([Missions_High](#Missions_High)/[Missions_Low](#Missions_Low)) depending on whether `is_high_threat` is `true` or `false`.

Example:
```lua
missionList:addMission("Mission_Train", true)
```

&nbsp;

## `copy`

- `void` &nbsp; `copy(table other_missionList)`

&nbsp;
Copies missionList variables from another missionList to this missionList.

Example:
```lua
-- First you must create an missionList object.
local missionList = easyEdit.missionList:add("missionList_example")

-- Then you must fetch the missionList object of an existing missionList.
local other_missionList = easyEdit.missionList:get("pinnacle")

-- Finally you can copy the variables from the other missionList to yours.
missionList:copy(other_missionList)
```

&nbsp;
