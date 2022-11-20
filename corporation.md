
# Table of Contents

* easyEdit
	* [corporation](#easyEdit.corporation)
		* [add](#add)
		* [get](#get)

* corporation
	* [fields](#fields)
		* [_id](#_id)
		* [Bark_Name](#Bark_Name)
		* [Color](#Color)
		* [Description](#Description)
		* [Map](#Map)
		* [Music](#Music)
		* [Name](#Name)
		* [Pilot](#Pilot)

&nbsp;

# `easyEdit.corporation`

&nbsp;
This module can be used to add new corporations to the game, or fetch existing ones.

&nbsp;

## `add`

- `table` &nbsp; `add(string corporation_id, string base_corporation_id)`

&nbsp;
To add a new corporation, start by calling this function. Use a unique `corporation_id` for your corporation to avoid potential collisions with corporations from other mods.

&nbsp;
You can create a corporation with a default base by leaving `base_corporation_id` empty, or you can use the id of an existing corporation to get a better base to start from. Anything you change after that, will only affect your own corporation.

&nbsp;

Example - corporation with a default base:
```lua
local corporation = easyEdit.corporation:add("Corp_Example")
```

Example - corporation based on Archive corporation:
```lua
local corporation = easyEdit.corporation:add("Corp_Example", "Corp_Grass")
```

This will return a corporation object, which you can build on using table [fields](#fields) found on this page.

&nbsp;

## `get`

- `table` &nbsp; `get(string corporation_id)`

&nbsp;
Returns the corporation object for an existing corporation with this `corporation_id`.

| Vanilla Corporation id |
| - |
| `"Corp_Default"` |
| `"Corp_Grass"` |
| `"Corp_Desert"` |
| `"Corp_Snow"` |
| `"Corp_Factory"` |

&nbsp;

# corporation

## fields

## `_id`

- `string`

&nbsp;
The unique id for this corporation.

&nbsp;

## `Bark_Name`

- `string`

&nbsp;
Name of the corporation when referred to in dialogs.

&nbsp;

## `Color`

- `GL_Color`

&nbsp;
Color used by this corporation for some purpose.

&nbsp;

## `Description`

- `string`

&nbsp;
Display description for this corporation.

&nbsp;

## `Map`

- `table`

&nbsp;
A table of paths to music files used for this corporation.

&nbsp;

## `Music`

- `table`

&nbsp;
A table of paths to music files used for this corporation.

&nbsp;

## `Name`

- `string`

&nbsp;
Display name for this corporation.

&nbsp;

## `Pilot`

- `string`

&nbsp;
Id of the pilot used for mission units used by this corporation.

&nbsp;
