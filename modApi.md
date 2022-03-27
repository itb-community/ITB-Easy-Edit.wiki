# Table of Contents

* [modApi](#modApi)
	* [appendBotAssets](#appendBotAssets)
	* [appendBotUnitAssets](#appendBotUnitAssets)
	* [appendCombatAssets](#appendCombatAssets)
	* [appendEffectAssets](#appendEffectAssets)
	* [appendEnemyUnitAssets](#appendEnemyUnitAssets)
	* [appendMechAssets](#appendMechAssets)
	* [appendMissionUnitAssets](#appendMissionUnitAssets)
	* [appendPassiveWeaponAssets](#appendPassiveWeaponAssets)
	* [appendPlayerUnitAssets](#appendPlayerUnitAssets)
	* [appendVekAssets](#appendVekAssets)
	* [appendWeaponAssets](#appendWeaponAssets)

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
