
# Table of Contents

* easyEdit
	* [tileset](#easyEdit.tileset)
		* [add](#add)
		* [get](#get)

* tileset
	* [fields](#fields)
		* [_id](#_id)
		* [climate](#climate)
		* [environmentChance](#environmentChance)
		* [rainchance](#rainchance)
		* [tileLoc](#tileLoc)
		* [tilePath](#tilePath)
		* [tileTooltip](#tileTooltip)
	* [methods](#methods)
		* [appendAssets](#appendAssets)
		* [addTile](#addTile)
		* [addTiles](#addTiles)
		* [copy](#copy)
		* [copyAssets](#copyAssets)
		* [getEnvironemntChance](#getEnvironemntChance)
		* [getRainChance](#getRainChance)
		* [onDisabled](#onDisabled)
		* [onEnabled](#onEnabled)
		* [setClimate](#setClimate)
		* [setEmitters](#setEmitters)
		* [setEnvironmentChance](#setEnvironmentChance)
		* [setRainChance](#setRainChance)
		* [setTilesetIcon](#setTilesetIcon)
		* [setTileTooltip](#setTileTooltip)

&nbsp;

# `easyEdit.tileset`

&nbsp;
This module can be used to add new tilesets to the game, or fetch existing ones.

&nbsp;

## `add`

- `table` &nbsp; `add(string tileset_id, string base_tileset_id)`

&nbsp;
To add a new tileset, start by calling this function. Use a unique `tileset_id` for your tileset to avoid potential collisions with tilesets from other mods.

&nbsp;
You can create a completely blank tileset by leaving `base_tileset_id` empty, or you can use the id of an existing tileset to get a good base to start from. Anything you change after that, will only affect your own tileset.

&nbsp;

Example - Blank tileset:
```lua
local tileset = easyEdit.tileset:add("steppes")
```

Example - Tileset based on the grass tileset used on Archive Island:
```lua
local tileset = easyEdit.tileset:add("steppes", "grass")
```

This will return a tileset object, which you can build on using table [fields](#fields) and [methods](#methods) found on this page.

&nbsp;

## `get`

- `table` &nbsp; `get(string tileset_id)`

&nbsp;
Returns the tileset object for an existing tileset with this `tileset_id`.

| Vanilla Tileset id |
| - |
| `"grass"` |
| `"sand"` |
| `"snow"` |
| `"acid"` |
| `"lava"` |
| `"volcano"` |
| `"vine"` |
| `"hologram"` |

&nbsp;

# tileset

## fields

## `_id`

- `string`

&nbsp;
The unique id for this tileset.

&nbsp;

## `climate`

- `string`

&nbsp;
Display name for the tileset's climate.

Set by [setClimate](#setClimate), and fetched by [getClimate](#getClimate).

&nbsp;

## `environmentChance`

- `number` / `table`

&nbsp;
The chance to change a clear tile to forest, sand, ice or acid when creating a mission with this tileset.

Can be a flat number, or a table with separate percentages for the current difficulty, as well as the various tile types.

Set by [setEnvironmentChance](#setEnvironmentChance), and fetched by [getEnvironmentChance](#getEnvironmentChance).

Example:
```lua
-- Give forest, sand, ice and acid an equal 10% chance to occur on each clear tile.
tileset.environmentChance = 10

-- Give forest, sand, ice and acid separate percentage chance of occuring.
tileset.environmentChance = {
	[TERRAIN_FOREST] = 10,
	[TERRAIN_SAND] = 20,
	[TERRAIN_ICE] = 30,
	[TERRAIN_ACID] = 40,
}

-- Give forest, sand, ice and acid separate percentages, as well as separating them by difficulty.
tileset.environmentChance = {
	[DIFF_EASY] = {
		[TERRAIN_FOREST] = 10,
		[TERRAIN_SAND] = 0,
		[TERRAIN_ICE] = 0,
		[TERRAIN_ACID] = 0,
	},
	[DIFF_NORMAL] = {
		[TERRAIN_FOREST] = 10,
		[TERRAIN_SAND] = 0,
		[TERRAIN_ICE] = 0,
		[TERRAIN_ACID] = 0,
	},
	[DIFF_HARD] = {
		[TERRAIN_FOREST] = 16,
		[TERRAIN_SAND] = 0,
		[TERRAIN_ICE] = 0,
		[TERRAIN_ACID] = 0,
	},
}
```

&nbsp;

## `rainChance`

- `number`

&nbsp;
The chance of rain for this tileset.

Set by [setRainChance](#setRainChance), and fetched by [getRainChance](#getRainChance).

&nbsp;

## `tileLoc`

- `table`

&nbsp;
A table containing location offsets for each tile type in tileset. If the table is empty, default location offsets will be used.

&nbsp;

## `tilePath`

- `string`

&nbsp;
Path relative to your mod, used to look for tiles when adding tiles to the tileset. Usually set as a parameter when calling [appendAssets](#addpendAssets).

&nbsp;

## `tileTooltip`

- `table`

&nbsp;
A table containing objects describing tooltip changes for specific tile types for this tileset.

Set by [setTileTooltip](#setTileTooltip)

&nbsp;

## methods

&nbsp;

## `appendAssets`

- `void` &nbsp; `appendAssets(table self, string tilePath)`

&nbsp;
Appends assets from the specified `tilePath` relative to the mod's directory, and adds the tiles to this tileset.

Example:
```lua
tileset:appendAssets("img/tileset/")
```

&nbsp;

## `addTile`

- `void` &nbsp; `addTile(table self, string fileName, Point tileOffset)`

&nbsp;
Adds a single tile to the tileset; looking for the file in the location specified by [tilePath](#tilePath).

**NOTE:** It is easier to add tiles using [appendAssets](#appendAssets).

Example:
```lua
tileset:addTile("ground_0", Point(-28,1))
```

&nbsp;

## `addTiles`

- `void` &nbsp; `addTiles(table self, table tiles)`

&nbsp;
Adds a table of tiles, specified by `tiles`. The table `tiles` can be an array of strings, a key/value list of string/Point or a combination of both. The method will call [addTile](#addTile) internally for each entry; looking for the file in the location specified by [tilePath](#tilePath).

**NOTE:** It is easier to add tiles using [appendAssets](#appendAssets).

Example:
```lua
-- Adding tiles using an array. Default tile offsets for each terrain type will be used.
tileset:addTiles{
	"ground_0",
	"mountain_0",
}

-- Adding tiles using key/value pairs. Custom tile offsets can be specified.
tileset:addTiles{
	ground_0 = Point(-28,1),
	mountain_0 = Point(-28,-21),
}

-- Adding tiles using a combination of the above.
tileset:addTiles{
	"ground_0",
	mountain_0 = Point(-28,-21),
}
```

&nbsp;

## `copy`

- `void` &nbsp; `copy(table self, table baseTileset)`

&nbsp;
Copies add tileset data from `baseTileset` to this tileset.

&nbsp;

Example:
```lua
local baseTileset = easyEdit.tileset:get("grass")
tileset:copy(baseTileset)
```

&nbsp;

## `copyAssets`

- `void` &nbsp; `copyAssets(table self, table baseTileset, boolean overwrite)`

&nbsp;
Copies assets from the resource location managed by `baseTileset` to the resource location managed by this tileset.

**NOTE:** This method can only be used on game init.

Example:
```lua
local baseTileset = easyEdit.tileset:get("grass")
tileset:copyAssets(baseTileset, true)
```

&nbsp;

## `getEnvironemntChance`

- `number` &nbsp; `getEnvironemntChance(table self, number terrain, number difficutly)`

&nbsp;
Returns the chance of a clear tile changing to the specified `terrain` for the specified `difficulty`.

Example:
```lua
LOG(tileset:getEnvironmentChance(TERRAIN_FOREST, DIFF_EASY))
```

&nbsp;

## `getRainChance`

- `number` &nbsp; `getRainChance(table self)`

&nbsp;
Returns the chance of rain on a map with this tileset.

Example:
```lua
LOG(tileset:getRainChance())
```

&nbsp;

## `onDisabled`

- `void` &nbsp; `onDisabled(table self)`

&nbsp;
This function is called when this tileset is no longer in effect. By default this removes any terrain tooltip changes this tileset has specified in [tileTooltip](#tileTooltip).

&nbsp;

## `onEnabled`

- `void` &nbsp; `onEnabled(table self)`

&nbsp;
This function is called when this tileset takes effect. By default this adds any terrain tooltip changes this tileset has specified in [tileTooltip](#tileTooltip).

&nbsp;

## `setClimate`

- `void` &nbsp; `setClimate(table self, string climate)`

&nbsp;
Sets the display name for the climate of this tileset.

Example:
```lua
tileset:setClimate("Temperate")
```

&nbsp;

## `setEmitters`

- `void` &nbsp; `setEmitters(table dustEmitter, table burstEmitter)`

&nbsp;
Sets the "dust" and "burst" emitters used for this tileset. These emitters define which particles are created by for instance moving units from one tile to another. See vanilla file `[ITB-ROOT]/scripts/emitters.lua` for the makeup of an emitter.

Example:
```lua
local dustEmitter = Emitter_Dust:new{
	image = "combat/particle_repair.png",
}
local burstEmitter = Emitter_Burst:new{
	image = "combat/particle_repair.png",
}

tileset:setEmitters(dustEmitter, burstEmitter)
```

&nbsp;

## `setEnvironmentChance`

- `void` &nbsp; `setEnvironmentChance(table self, number environmentChance)`
- `void` &nbsp; `setEnvironmentChance(table self, table environmentChance)`

&nbsp;
Sets the environment chance for this tileset. See [environmentChance](#environmentChance) for more details on the makeup of the table `environmentChance`.

&nbsp;

Example:
```lua
local environmentChance = {
	[DIFF_EASY] = {
		[TERRAIN_FOREST] = 10,
		[TERRAIN_SAND] = 0,
		[TERRAIN_ICE] = 0,
		[TERRAIN_ACID] = 0,
	},
	[DIFF_NORMAL] = {
		[TERRAIN_FOREST] = 10,
		[TERRAIN_SAND] = 0,
		[TERRAIN_ICE] = 0,
		[TERRAIN_ACID] = 0,
	},
	[DIFF_HARD] = {
		[TERRAIN_FOREST] = 16,
		[TERRAIN_SAND] = 0,
		[TERRAIN_ICE] = 0,
		[TERRAIN_ACID] = 0,
	},
}

tileset:setEnvironmentChance(environmentChance)
```

&nbsp;

## `setRainChance`

- `void` &nbsp; `setRainChance(table self, number rainChance)`

&nbsp;
Sets the rain chance for maps on this tileset.

Example:
```lua
tileset:setRainChance(10)
```

&nbsp;

## `setTilesetIcon`

- `void` &nbsp; `setTilesetIcon(table self, string iconPath)`

&nbsp;
Sets the tileset icon for this tileset. The path specified by `iconPath` is relative to the mod's root directory.

**NOTE:** This icon can be automatically set if it is named "env.png" and placed in the same location as the rest of the tileset assets and calling [appendAssets](#appendAssets).

Example:
```lua
tileset:setTilesetIcon("img/tileset/env.png")
```

&nbsp;

## `setTileTooltip`

- `void` &nbsp; `setTileTooltip(table self, table tileTooltip)`

&nbsp;
Sets a custom tooltip for a terrain type for this tileset. `tileTooltip` is a table with the string fields `tile`, `title` and `text`. The field `tile` defines the tile type that should display the tooltip specified by `title` and `text`.

| Field name | Type | Description |
|---------------|------|-------------|
| `tile` | string | Tile type |
| `title` | string | Displayed tooltip title |
| `text` | string | Displayed tooltip text |

Example:
```lua
tileset:setTileTooltip{
	tile = "sand",
	title = "Custom Dunes",
	text = "Sand dunes with custom tooltip",
}
```
