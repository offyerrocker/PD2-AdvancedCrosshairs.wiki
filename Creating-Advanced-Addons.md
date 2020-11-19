# Advanced Addons

Because Advanced Addons are added through code, you are essentially writing a Lua mod.

Luckily, the mod itself is fairly simple, and you can copypaste a lot of it from the template mods:

[Crosshairs](https://modworkshop.net/mod/29819) (CrossDot)

[Hitmarkers](https://modworkshop.net/mod/29821) (Generic)

[Hitsounds](https://modworkshop.net/mod/29820) (Ducks)

The only significant differences between Crosshairs and Hitmarkers in ACH is that they are installed in different folders, and that bloom is passed to the bloom_func function of crosshairs, and duration is passed to the hit_func function of hitmarkers. Theoretically, you could make an addon that functions both as a crosshair and as a hitmarker, if you so desired.

# Anatomy

Advanced Addons are comprised of two main components inside of the main folder:
1. The `addon.lua` Lua file located directly inside your Addon Parent Folder. This contains information about how ACH should handle creating and animating (if applicable) your addon, as well as the path to the addon.
2. The assets/content- .texture files or .ogg files. These can be placed inside additional folders inside your Addon Parent Folder, or simple placed directly inside of your Addon Parent Folder- as long as the paths indicate this information in your Lua data file.


# The Addon Lua File

#### For single addons: 

The Addon file should return two values: the `id`, and the `data` table.

The `id` should be a unique string, which should not be the same as any other addon of that type. This value does not need to be pretty or "human-readable", and in fact I suggest that you avoid spaces in this id value for reasons of clarity and internal consistency. This string is the internal identifier that ACH uses to "remember" which crosshair/hitmarker/hitsound your addon is.

The `data` table should be a table. The data contained inside varies slightly according to what type of addon you are creating:

`name`: [string].  The display name of your addon, as it appears in the selection menu for ACH. This should be a human-readable name, like "Dot Crosshair". ACH will handle adding this localization for you.

`name_id`: [string]. The id of your addon's localization string. This determines the "display name" of your addon, as it appears in the selection menu for ACH. The display string is equivalent to `managers.localization:text(name_id)`. You should only need to use this if you intend to localize your addon for multiple different languages (through BeardLib's LocalizationModule, for example). You should not use this if you are using the `name` field instead.

Example addon.lua:
```lua
local addon_id = "my_addon_12345"
local addon_data = {
	name = "Single Crosshair Tick",
		parts = {
			{
				angle = 90,
				rotation = 90,
				texture = "guis/textures/hud_icons",
				texture_rect = {
					481,
					33,
					23,
					4
				}
			}
		}
	}
}
return addon_id,addon_data
```


#### For megapacks:

Follow the rules above, except return `true` as the first value, and a table containing each of your addons' data table in the second.
Example:
```lua
local addon_megapack = {
	my_addon_12345 = {
		name = "Single Crosshair Tick",
			parts = {
				{
					angle = 180,
					rotation = 180,
					texture = "guis/textures/hud_icons",
					texture_rect = {
						481,
						33,
						23,
						4
					}
				}
			}
		}
	},
	my_addon_2_electric_boogaloo = {
		name = "Two Crosshair Ticks",
			parts = {
				{
					rotation = 0,
					angle = 0,
					texture = "guis/textures/hud_icons",
					texture_rect = {
						481,
						33,
						23,
						4
					}
				},
				{
					rotation = 180,
					angle = 180,
					texture = "guis/textures/hud_icons",
					texture_rect = {
						481,
						33,
						23,
						4
					}
				}
			}
		}
	},
}
return true,addon_megapack
```

See https://modworkshop.net/mod/29903 for a complete example of a megapack.

## Crosshairs and Hitmarkers:


#### `update_func(t,dt,data)`: 
*Optional. Update function. Called every frame that the crosshair/hitmarker is active/visible. This should mainly be used for crosshairs with extra features that aren't related to bloom, eg. checking/showing player health or weapon ammo.*

`t`: Number. Application time. [0,infinity)

`dt`: Number. Delta time (time since last call). [0,infinity). Generally a very small decimal, sub-1.

##### `data`: Table. Various parameters. Contains number `panel_w` representing parent panel width, `panel_h` representing parent panel height, and `crosshair_data`, representing a reference to your addon data. Contains `bloom` (number) if crosshair.

For an example, refer to the CrossHEV crosshair in Crosshair Pack 1.

## Crosshairs or Hitmarkers only:
`parts`: Table. Contains various ordered subtables which contain data on positioning and creation of crosshair/hitmarker HUD elements.
#### parts table can contain:
`texture`: String. Represents the path to the texture file, if it is known to the game. **Only use this if you are using an existing asset in the game or from another mod!**
`texture_path`: String. Represents the path to the texture file in your addon. This should not include paths above or including the Addon Parent Folder- only paths below your Addon Parent Folder (ie. if you place your textures inside an additional folder inside your Addon Parent Folder). It is strongly recommended that you use this field instead of `texture`. This should not include the file extension.

*All of the below fields of `parts` are optional.*

`angle`: Number. Angle is used to position the crosshair/hitmarker bitmap, in conjunction with `distance`.

`rotation`: Number. Rotation is used to rotate the crosshair/hitmarker bitmap without moving its position.

`distance`: Number. Distance from the center of the screen, used in conjunction with `angle`.

`w`: Number. Width of this part bitmap. If not specified, will use the original image width.

`h`: Number. Height of this part bitmap. If not specified, will use the original image height.

`alpha`: Number. Opacity of this bitmap. Higher numbers are more visible, and lower numbers are more transparent.

`color`: Color object. The color of this part bitmap. If not specified will color with original image coloring.

`render_template`: String. The render template of this part bitmap. If not specified, will render as normal.

`blend_mode`: String. The blend mode of this part bitmap. If not specified, will render with normal blend_mode. 

## Crosshairs only:

#### bloom_func(index,bitmap,data)
*Optional. Bloom function. Called every frame that the crosshair is active/visible.*

`index`: Number. Integer representing which of the addon parts is currently being updated. You can use this to get the the data for your specific part.

`bitmap`: Bitmap object. The addon part currently being updated.

##### `data`: Table. Various parameters. Contains number `panel_w` representing parent panel width, `panel_h` representing parent panel height, and `crosshair_data`, representing a reference to your addon data. Contains `bloom` (number) if crosshair.

Example addon.lua for Crosshair addons: (See Crosshair Pack example)
```lua
local addon_data = {
	name = "CrossDot",
	bloom_func = function(index,bitmap,data)
		local bloom = data.bloom
		local crosshair_data = data.crosshair_data and data.crosshair_data.parts[index] or {}
		local distance = (crosshair_data.distance or 10) * (1 + bloom)
		local angle = crosshair_data.angle or 60
		local c_x = data.panel_w/2
		local c_y = data.panel_h/2
		if index == 1 then 
		else
			bitmap:set_center(c_x + (math.sin(angle) * distance),c_y - (math.cos(angle) * distance))
		end
	end,
	parts = {
		{
			texture_path = "crosshairassets/crosshair_dot_1",
			w = 2,
			h = 2
		},
		{
			texture_path = "crosshairassets/crosshair_dash_1",
			rotation = 90,
			angle = 0,
			distance = 10,
			w = 2,
			h = 8
		},
		{
			texture_path = "crosshairassets/crosshair_dash_1",
			rotation = 90,
			angle = 90,
			distance = 10,
			w = 2,
			h = 8
		},
		{
			texture_path = "crosshairassets/crosshair_dash_1",
			rotation = 180,
			angle = 180,
			distance = 10,
			w = 2,
			h = 8
		},
		{
			texture_path = "crosshairassets/crosshair_dash_1",
			rotation = 270,
			angle = 270,
			distance = 10,
			w = 2,
			h = 8
		}
	}
}

return "crossdot",addon_data
```

## Hitmarkers only:
### hit_func(index,bitmap,data,t,dt,start_t,duration)
*Optional. Called every frame that the hitmarker is active/visible.*

`index`: Number. Integer representing which of the addon parts is currently being updated. You can use this to get the the data for your specific part.

`bitmap`: Bitmap object. The addon part currently being updated.

##### `data`: Table. Various parameters. Contains number `panel_w` representing parent panel width, `panel_h` representing parent panel height, and `crosshair_data`, representing a reference to your addon data. Contains `bloom` (number) if crosshair.


`t`: Number. Application time. [0,infinity)

`dt`: Number. Delta time (time since last call). [0,infinity). Generally a very small decimal, sub-1.

`start_t`: Number. Application time at the time this hitmarker was activated.

`duration`: Number. The time in seconds that this hitmarker will last for.

Example addon.lua for Hitmarker addons: (See Hitmarker Pack example)



## Hitsounds only:
Only one of the following fields needs to be used.

For more information about variations, see ("Creating Simple Addons: Creating Simple Addons for Hitsounds.")[https://github.com/offyerrocker/PD2-AdvancedCrosshairs/wiki/Creating-Simple-Addons]

`path_local`: [string]. This is the path to your hitsound .ogg file. `path_local` uses your Addon Parent Folder as the root directory, so you do not need to include the Addon Parent Folder in this field- only anything after that (including the .ogg file and its file extension.)

`path`: [string]. (Not recommended) This is the full path to a hitsound .ogg file- this must include the name and full directory path of your Addon Parent Folder! It is strongly recommended that you use `path_local` instead, which will allow ACH to generate this `path` for you.

`variations_paths`: [table]. This contains path strings to your hitsound .ogg files. `variations_paths` uses your Addon Parent Folder as the root directory, so you do not need to include the Addon Parent Folder in these paths- only anything after that (including the .ogg file and its file extension.)

`variations`: [table]. (Not recommended) This contains full path strings to a hitsound .ogg file- these must include the name and full directory path of your Addon Parent Folder! It is strongly recommended that you use `variations_paths` instead, which will allow ACH to generate these paths for you. In the event that you want to mix hitsounds from various folders outside of your Addon Parent Folder, you can write those full paths inside this table- `variations_paths` will be written after them instead of overwriting them, effectively mixing them together.

Example addon.lua for Hitsound addons: (See Hitsound Pack example)
```local addon_id = "tf2_duck_quack"
local data = {
	name = "TF2 Ducks",
	variations_paths = {
		"hitsounds/Bumper_car_quack1.ogg",
		"hitsounds/Bumper_car_quack2.ogg",
		"hitsounds/Bumper_car_quack3.ogg",
		"hitsounds/Bumper_car_quack4.ogg",
		"hitsounds/Bumper_car_quack5.ogg",
		"hitsounds/Bumper_car_quack9.ogg",
		"hitsounds/Bumper_car_quack11.ogg",
		"hitsounds/Bumper_car_quack3001.ogg"
	}
}
return addon_id,data
```

