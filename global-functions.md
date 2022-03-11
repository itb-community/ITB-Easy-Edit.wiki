
# Table of Contents

* [CreateStructure](#CreateStructure)

&nbsp;

## `CreateStructure`

- `void` &nbsp; `CreateStructure(table structureDefinitions)`

Creates a structure with the specified `structureDefinitions`.

`structureDefinitions` is a table with the following fields:
| Field | Type | Description |
| - | - | - |
| `Id` | `string` | A unique id for the structure |
| `Name` | `string` | The display name of the structure |
| `Path` | `string` | Directory path relative to your mod's root directory |
| `Image` | `string` | Base name of the structure image files |
| `ImageOffset` | `Point` | An offset for the structure images |
| `Reward` | `number` | The reward type recieved when protecting this structure in a mission |

&nbsp;

- Make sure the `Id` you choose is unique, to avoid potential collisions with structures from other mods.
- `Path` is a directory path; not a full path to any image files.
- `Image` is not the full filename of any structure image. Structures can have an "on" state and a "broken" state. If for instance `Path` is "img/structures/" and `Image` is "bar", then the function will look for structure image files "img/structures/bar_on.png" and "img/structures/bar_broken.png"; add them to the game, and associate them with this structure.
- `ImageOffset` The offset describes where to start drawing the structure image files, measured from the top corner of a board tile the structure is located in.

Valid `Reward` types:
| `Reward` | Description |
| - | - |
| REWARD_REP | Rewards 1 reputation |
| REWARD_POWER | Rewards 1 power |
| REWARD_TECH | Rewards 1 core |

&nbsp;

Example:
```lua
CreateStructure{
	Id = "Str_Bar_Example",
	Name = "Old Earth Bar Example",
	Path = "img/structures/",
	Image = "bar",
	ImageOffset = Point(-28,-8),
	Reward = REWARD_REP
}
```