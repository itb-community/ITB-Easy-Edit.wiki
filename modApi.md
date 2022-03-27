# Table of Contents

* [modApi](#modApi)
	* [appendBotAssets](#appendBotAssets)
	* [appendBotUnitAssets](#appendBotUnitAssets)
	* [appendCombatAssets](#appendCombatAssets)
	* [appendCombatIconAssets](#appendCombatIconAssets)
	* [appendEffectAssets](#appendEffectAssets)
	* [appendEnemyUnitAssets](#appendEnemyUnitAssets)
	* [appendMechAssets](#appendMechAssets)
	* [appendMissionUnitAssets](#appendMissionUnitAssets)
	* [appendPassiveWeaponAssets](#appendPassiveWeaponAssets)
	* [appendPlayerUnitAssets](#appendPlayerUnitAssets)
	* [appendVekAssets](#appendVekAssets)
	* [appendWeaponAssets](#appendWeaponAssets)
	* [createAnimations](#createAnimations)
	* [createMechAnimations](#createMechAnimations)

&nbsp;

# `modApi`

This page describes additional functions added to the Into the Breach `modApi` table.

&nbsp;

## `appendBotAssets`

Short form of function [appendBotUnitAssets](#appendBotUnitAssets)

&nbsp;

## `appendBotUnitAssets`

- `void` &nbsp; `modApi:appendBotUnitAssets(string path, string prefix)`

Adds all image files in the directory specified by `path`. The `path` is relative to the mod folder of the mod calling this function.

The images will be placed inside `resource.dat` at the location `"img/units/snowbots/"`, in order for the game to be able to access the images.

An optional argument `prefix` can be specified to prefix all files added with this string, in order to make them more unique, avoiding collisions with other mods.

Example:
```lua
modApi:appendBotUnitAssets("img/units/snowbots", "example_")
```

&nbsp;

## `appendCombatAssets`

- `void` &nbsp; `modApi:appendCombatAssets(string path, string prefix)`

Adds all image files in the directory specified by `path`. The `path` is relative to the mod folder of the mod calling this function.

The images will be placed inside `resource.dat` at the location `"img/combat/"`, in order for the game to be able to access the images.

An optional argument `prefix` can be specified to prefix all files added with this string, in order to make them more unique, avoiding collisions with other mods.

Example:
```lua
modApi:appendCombatAssets("img/combat", "example_")
```

&nbsp;

## `appendCombatIconAssets`

- `void` &nbsp; `modApi:appendCombatIconAssets(string path, string prefix)`

Adds all image files in the directory specified by `path`. The `path` is relative to the mod folder of the mod calling this function.

The images will be placed inside `resource.dat` at the location `"img/combat/icons/"`, in order for the game to be able to access the images.

An optional argument `prefix` can be specified to prefix all files added with this string, in order to make them more unique, avoiding collisions with other mods.

Example:
```lua
modApi:appendCombatIconAssets("img/combat/icons", "example_")
```

&nbsp;

## `appendEffectAssets`

- `void` &nbsp; `modApi:appendEffectAssets(string path, string prefix)`

Adds all image files in the directory specified by `path`. The `path` is relative to the mod folder of the mod calling this function.

The images will be placed inside `resource.dat` at the location `"img/effects/"`, in order for the game to be able to access the images.

An optional argument `prefix` can be specified to prefix all files added with this string, in order to make them more unique, avoiding collisions with other mods.

Example:
```lua
modApi:appendEffectAssets("img/effects", "example_")
```

&nbsp;

## `appendEnemyUnitAssets`

- `void` &nbsp; `modApi:appendEnemyUnitAssets(string path, string prefix)`

Adds all image files in the directory specified by `path`. The `path` is relative to the mod folder of the mod calling this function.

The images will be placed inside `resource.dat` at the location `"img/units/aliens/"`, in order for the game to be able to access the images.

An optional argument `prefix` can be specified to prefix all files added with this string, in order to make them more unique, avoiding collisions with other mods.

Example:
```lua
modApi:appendEnemyUnitAssets("img/units/aliens", "example_")
```

&nbsp;

## `appendMechAssets`

Short form of function [appendPlayerUnitAssets](#appendPlayerUnitAssets)

&nbsp;

## `appendMissionUnitAssets`

- `void` &nbsp; `modApi:appendMissionUnitAssets(string path, string prefix)`

Adds all image files in the directory specified by `path`. The `path` is relative to the mod folder of the mod calling this function.

The images will be placed inside `resource.dat` at the location `"img/units/mission/"`, in order for the game to be able to access the images.

An optional argument `prefix` can be specified to prefix all files added with this string, in order to make them more unique, avoiding collisions with other mods.

Example:
```lua
modApi:appendMissionUnitAssets("img/units/mission", "example_")
```

&nbsp;

## `appendPassiveWeaponAssets`

- `void` &nbsp; `modApi:appendPassiveWeaponAssets(string path, string prefix)`

Adds all image files in the directory specified by `path`. The `path` is relative to the mod folder of the mod calling this function.

The images will be placed inside `resource.dat` at the location `"img/weapons/passives/"`, in order for the game to be able to access the images.

An optional argument `prefix` can be specified to prefix all files added with this string, in order to make them more unique, avoiding collisions with other mods.

Example:
```lua
modApi:appendPassiveWeaponAssets("img/weapons/passives", "example_")
```

&nbsp;

## `appendPlayerUnitAssets`

- `void` &nbsp; `modApi:appendPlayerUnitAssets(string path, string prefix)`

Adds all image files in the directory specified by `path`. The `path` is relative to the mod folder of the mod calling this function.

The images will be placed inside `resource.dat` at the location `"img/units/player/"`, in order for the game to be able to access the images.

An optional argument `prefix` can be specified to prefix all files added with this string, in order to make them more unique, avoiding collisions with other mods.

Example:
```lua
modApi:appendPlayerUnitAssets("img/units/player", "example_")
```

&nbsp;

## `appendVekAssets`

Short form of function [appendEnemyUnitAssets](#appendEnemyUnitAssets)

&nbsp;

## `appendWeaponAssets`

- `void` &nbsp; `modApi:appendWeaponAssets(string path, string prefix)`

Adds all image files in the directory specified by `path`. The `path` is relative to the mod folder of the mod calling this function.

The images will be placed inside `resource.dat` at the location `"img/weapons/"`, in order for the game to be able to access the images.

An optional argument `prefix` can be specified to prefix all files added with this string, in order to make them more unique, avoiding collisions with other mods.

Example:
```lua
modApi:appendWeaponAssets("img/weapons", "example_")
```

&nbsp;

## `createAnimations`

- `void` &nbsp; `modApi:createAnimations(table animDefs)`

The `animDefs` object, passed as first argument, is a list of table object we will refer to as `animDef` objects. All `animDef` objects in the `animDefs` object must have a named table key. This key will become the name of the animation.

The `animDef` objects must have the following fields:

| Field | Type | Description |
| --- | --- | --- |
| `Image` | string | Path to the image file, with `"img/"` omitted |

&nbsp;

The `animDef` objects may have the following additional fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `Base` | string | "Animation" | Alternate base animation |
| `PosX` | number | 0 | X Offset from the top corner of a tile |
| `PosY` | number | 0 | Y Offset from the top corner of a tile |
| `NumFrames` | number | 1 | Number of frames to divide the image into in horizontal direction |
| `Height` | number | nil | Number of color variations to divide the image into |
| `Loop` | boolean | false | Whether the animation loops |
| `Time` | number | 1.0 | Time in seconds to display each frame |
| `Layer` | number | LAYER_SKY | Defined animation layer - LAYER_BACK, LAYER_FRONT, LAYER_SKY or LAYER_FLOOR |
| `Sound` | string | "" | Path to sound played when creating the animation |
| `Frames` | number table | nil | Table of frame to display in order |
| `Lengths` | number table | nil | Table of duration to display each frame |
| `center_x` | number | nil | Alternate way to set PosX. Which pixel x should align to the center of a tile |
| `center_y` | number | nil | Alternate way to set PosY. Which pixel y should align to the center of a tile |

&nbsp;

Adds animations for all defined `animDef` objects.

Example:
```lua
modApi:createAnimations{
	example_deployment_arrow = {
		Image = "combat/deployment_arrow.png",
	},
	example_deployment_swap = {
		Image = "combat/deployment_swap.png",
	},
}
```

&nbsp;

## `createMechAnimations`

- `void` &nbsp; `modApi:createMechAnimations(table animDefs)`

The `animDefs` object, passed as first argument, is a list of table object we will refer to as `animDef` objects. All `animDef` objects in the `animDefs` object must have a named table key. This key will become the name of the animation.

The `animDef` objects have no mandatory fields. An animation's `Image` will be automatically set, based on the table key for the `animDef` object (see Example further down). `Height` will also be automatically set for mech animations.

The `animDef` objects may have the following additional fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `PosX` | number | -19 | X Offset from the top corner of a tile |
| `PosY` | number | -4 | Y Offset from the top corner of a tile |
| `NumFrames` | number | 1 | Number of frames to divide the image into in horizontal direction |
| `Loop` | boolean | true | Whether the animation loops |
| `Time` | number | 0.3 | Time in seconds to display each frame |
| `Layer` | number | LAYER_SKY | Defined animation layer - LAYER_BACK, LAYER_FRONT, LAYER_SKY or LAYER_FLOOR |
| `Sound` | string | "" | Path to sound played when creating the animation |
| `Frames` | number table | nil | Table of frame to display in order |
| `Lengths` | number table | nil | Table of duration to display each frame |
| `center_x` | number | nil | Alternate way to set PosX. Which pixel x should align to the center of a tile |
| `center_y` | number | nil | Alternate way to set PosY. Which pixel y should align to the center of a tile |

&nbsp;

Adds mech animations for all defined `animDef` objects.

Example:
```lua
modApi:createMechAnimations{
	example_mech = {
		-- Image will automatically be set to "units/player/example_mech.png"
		PosX = 0,
		PosY = 0,
	},
	example_mecha = {
		-- Image will automatically be set to "units/player/example_mecha.png"
		PosX = 0,
		PosY = 0,
	},
}
```

&nbsp;
