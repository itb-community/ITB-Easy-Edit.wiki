
# Table of Contents

* eadyEdit
	* [ceo](#eadyEdit.ceo)
		* [add](#add)
		* [get](#get)

* ceo
	* [fields](#fields)
		* [_id](#_id)
		* [CEO_Image](#CEO_Image)
		* [CEO_Name](#CEO_Name)
		* [CEO_Personality](#CEO_Personality)
	* [methods](#methods)
		* [setFinalMission](#setFinalMission)
		* [setOffice](#setOffice)
		* [setPersonality](#setPersonality)
		* [setPortrait](#setPortrait)

&nbsp;

# `eadyEdit.ceo`

&nbsp;
This module can be used to add new ceos to the game, or fetch existing ones.

&nbsp;

## `add`

- `table` &nbsp; `add(string ceo_id, string base_ceo_id)`

&nbsp;
To add a new ceo, start by calling this function. Use a unique `ceo_id` for your ceo to avoid potential collisions with ceos from other mods.

&nbsp;
You can create a ceo with a default base by leaving `base_ceo_id` empty, or you can use the id of an existing ceo to get a better base to start from. Anything you change after that, will only affect your own ceo.

&nbsp;

Example - ceo with a default base:
```lua
local ceo = eadyEdit.ceo:add("ceo_example")
```

Example - ceo based on Dewey Alms:
```lua
local ceo = eadyEdit.ceo:add("ceo_example", "dewey")
```

This will return a ceo object, which you can build on using table [fields](#fields) and [methods](#methods) found on this page.

&nbsp;

## `get`

- `table` &nbsp; `get(string ceo_id)`

&nbsp;
Returns the ceo object for an existing ceo with this `ceo_id`.

| Vanilla Ceo id |
| - |
| `"dewey"` |
| `"jessica"` |
| `"zenith"` |
| `"vikram"` |

&nbsp;

# ceo

## fields

## `_id`

- `string`

&nbsp;
The unique id for this ceo.

&nbsp;

## `CEO_Image`

- `string`

&nbsp;
Filename of the portrait for this ceo. Use [setPortrait](#setPortrait) instead of setting this field directly.

&nbsp;

## `CEO_Name`

- `string`

&nbsp;
Display name for this ceo. Use [setPersonality](#setPersonality) instead of setting this field directly.

&nbsp;

## `CEO_Personality`

- `string`

&nbsp;
The id of the personality used by this ceo. Use [setPersonality](#setPersonality) instead of setting this field directly.

&nbsp;

## methods

&nbsp;

## `setFinalMission`

- `void` &nbsp; `setFinalMission(string final_mission)`

&nbsp;
Specifies the mission for the final island, when this is the ceo of the island in the bottom left corner (RST by deafault).

Example:
```lua
ceo:setFinalMission("Mission_Train")
```

&nbsp;

## `setOffice`

- `void` &nbsp; `setOffice(string path_office_large, string path_office_small)`

&nbsp;
Sets the image files used for the office of this ceo. `path_office_large` and `path_office_small` can be entered as paths relative to your mod's root directory.

Example:
```lua
ceo:setOffice("img/ceo/office.png", "img/ceo/office_small.png")
```

&nbsp;

## `setPersonality`

- `void` &nbsp; `setPersonality(table personality)`

&nbsp;
Sets the personality used to produce dialog for this ceo. First a personality has to be created, then it must be tied to the ceo using this function.

Example:
```lua
-- First create a personality table.
local personality = CreatePilotPersonality("Example CEO Id", "Example CEO Name")

-- Add dialog events to the personality table manually,
-- or with personality:AddDialogTable(path_to_dialog_file).
-- This is not included in this example.
-- See example mods for more details on this.

-- Finally add the personality table to this ceo.
ceo:setPersonality(personality)
```

&nbsp;

## `setPortrait`

- `void` &nbsp; `setPortrait(string path_portrait)`

&nbsp;
Sets the portrait used for this ceo. `path_portrait` can be entered as a path relative to your mod's root directory.

Example:
```lua
ceo:setPortrait("img/ceo/portrait.png")
```

&nbsp;
