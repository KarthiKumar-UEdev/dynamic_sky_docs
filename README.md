# Dynamic Sky

A plugin for Unreal Engine 5.6 that gives any level a day and night cycle, weather, seasons and moon phases, with one simple
control panel in the editor and in the game.

This is the guide and support page. The plugin files are not in this repository.

![Sunset over a lake with volumetric clouds](images/sunset.jpg)

**Contents:** [Features](#features) · [Pictures](#pictures) · [Requirements](#requirements) · [Install](#install) ·
[First steps](#first-steps) · [Control panel](#the-control-panel) · [Settings](#settings) · [Weather presets](#weather-presets) ·
[Climates](#climates) · [Blueprints](#use-it-from-blueprints) · [Package your game](#package-your-game) ·
[Problems and fixes](#problems-and-fixes) · [Known limits](#known-limits) ·
[Support](#support)

## Features

- **Time of day:** drag a slider or let time pass by itself. Sun, moon and stars follow.
- **Weather:** clear, cloudy, rain, storm and snow, with smooth changes between them.
- **Rain:** wet ground, puddles with ripples, and lightning. Roofs keep the rain out. Your own materials do not need changes.
- **Snow:** builds up on the ground, melts later, and characters leave footprints.
- **Climate:** seasons, temperature, longer days in summer, and weather that changes by itself.
- **Moon phases:** from new to full moon, with matching moonlight.
- **Clouds:** volumetric clouds, lighter 2D clouds or none.
- **Control panel:** the same controls in the Unreal Editor and in the game.
- **Blueprint functions and events:** change the sky from your own game, and react to sunrise, lightning and more.

## Pictures

**One day**

![The same view at six times of day](images/one_day.jpg)

**Five weathers**

![The same view in clear, cloudy, rain, storm and snow weather](images/weathers.jpg)

| Storm | Snow | Moonlight |
| --- | --- | --- |
| ![Storm with lightning](images/storm.jpg) | ![Snow on the ground](images/snow.jpg) | ![Full moon at night](images/moonlight.jpg) |

The lake, cabin and trees were made for these pictures and are not part of the plugin.

## Requirements

| | |
| --- | --- |
| Unreal Engine | 5.6. Newer versions should work but are not tested, and need [a new build](#build-the-plugin). 5.5 and older cannot open the files |
| System | Windows 64-bit |
| Visual Studio | Not needed for 5.6. The plugin comes ready to use |
| Other plugins | None |

## Install

**From Fab**

1. Install the plugin for your Unreal version and open your project.
2. Choose **Edit > Plugins**, search for **Dynamic Sky** and tick it.
3. Restart Unreal. Do this once for each project.

**From a folder or zip**

1. Close Unreal and put the `DynamicSky` folder in your project's `Plugins` folder. Create `Plugins` if it is not there.
2. Open your project. The plugin is already on.

## First steps

1. Click **Dynamic Sky** in the toolbar, or choose **Tools > Dynamic Sky**.
2. Click **Add sky to level**. If the panel says the level already has a sun, delete the old sun, sky light, sky atmosphere,
   fog and clouds.
3. Pick a time and a weather. The viewport shows the result straight away.
4. Press Play. Press **P**, or click **Sky controls**, to change the sky while playing.

To see everything in a small level, open `L_DynamicSkyDemo` from the plugin's `Maps` folder. Turn on **Show Plugin Content** in
the Content Browser settings to see the folder.

## The control panel

![The control panel](images/panel.jpg)

| Part | What it does |
| --- | --- |
| Time of day | Drag the slider, or jump to sunrise, noon, sunset or midnight. Time can also move by itself |
| Weather | One click for clear, cloudy, rain, storm, snow or none |
| Climate and seasons | Pick a climate and a season, and let the weather change by itself |
| Moon | Choose the phase, or let it change each night |
| In the viewport (editor only) | Show or hide the weather without pressing Play |
| Show all settings (editor only) | Selects the sky, so you can change the settings below |

Changes made in the editor can be undone with Ctrl+Z and are saved with the level. Turn **Show weather here** off before you
edit the sun, sky light or fog by hand.

## Settings

Select the sky in your level to see these in the Details panel. Click a part to open it.

<details>
<summary><b>Time</b></summary>

| Setting | Default | What it does |
| --- | --- | --- |
| `TimeOfDay` | 0 | Hour, 0 to 24 |
| `DawnTime`, `DuskTime` | 6, 18 | Hours when the sun rises and sets. A climate moves them during play |
| `SunMoonYaw` | 0 | Turns the path of the sun and moon, in degrees |
| `AutoTime` | Off | Time moves by itself during play |
| `DayLengthMinutes` | 24 | Real minutes for a full day |
| `SkyUpdateInterval` | 0.05 | Seconds between sky updates while time runs. Higher is cheaper |
| `TwilightHours` | 0.75 | How long the night sky takes to fade in and out |
| `ShowTimeWidget` | On | Create the time slider when play starts |

</details>

<details>
<summary><b>Weather, rain and lightning</b></summary>

| Setting | Default | What it does |
| --- | --- | --- |
| `StartingWeather` | None | The weather when play starts. None keeps the level's own look |
| `WetSeconds`, `DrySeconds` | 15, 45 | How fast the ground gets wet and dries. Puddles take twice as long |
| `RainWind` | 150, 60, 0 | Sideways rain speed in cm per second. Set it before the rain starts |
| `WetGround` | On | Wet surfaces and puddles near the camera |
| `RainShelter` | On | Keeps rain and wetness out from under roofs, up to 50 m around the camera |
| `LightningBrightness` | 1 | Flash strength. 0 turns flashes off |

- To keep an object dry, turn off **Receives Decals** on its mesh.
- Shelter refreshes as the camera moves, so a roof that moves by itself is not tracked.
- There is no sound. Play thunder from the `OnLightning` event.

</details>

<details>
<summary><b>Snow</b></summary>

| Setting | Default | What it does |
| --- | --- | --- |
| `SnowSeconds`, `MeltSeconds` | 40, 60 | How fast the ground turns white and melts |
| `SnowWind` | 60, 25, 0 | Sideways drift in cm per second. Set it before the snow starts |
| `SnowCover` | On | Snow builds up on surfaces that face up |
| `AffectFoliage` | On | Snow and wetness also show on painted foliage during play |
| `PlayerFootprints` | On | The player's character leaves footprints |

To give other characters footprints, add the `BP_SnowFootprints` component to them:

| Setting | Default | What it does |
| --- | --- | --- |
| `LeftFootBone`, `RightFootBone` | `foot_l`, `foot_r` | Names of the foot bones |
| `FootprintSize` | 17 | Size of each print |
| `FootprintSeconds` | 60 | How long a print stays |

- Characters other than the player turn white in snow. Turn off **Receives Decals** on their mesh to stop that.
- Snow is a surface effect. It does not raise the ground.

</details>

<details>
<summary><b>Climate and seasons</b></summary>

| Setting | Default | What it does |
| --- | --- | --- |
| `UseClimate` | Off | Turns on seasons and temperature. Turn on `AutoTime` too |
| `Climate` | Temperate | The climate to use |
| `DayOfYear` | 1 | Starting day. Day 1 is the first day of spring |
| `DaysPerSeason` | 7 | Length of a season in days |
| `AutoWeather` | On | The climate chooses the weather |
| `WeatherChangeHours` | 8 | How often the weather can change, in game hours |
| `WeatherBlendSeconds` | 15 | Real seconds to blend between weathers |
| `SnowTemperature` | 1 | Rain falls as snow at or below this temperature, in C |
| `ClearWeather` to `SnowWeather` | The five presets | Which preset is used for each kind of weather |

- Days are longer in summer. The sky moves `DawnTime` and `DuskTime` during play.
- Snow does not melt at or below 0 C.
- A new day starts when time passes midnight by itself, not when the slider is dragged.

</details>

<details>
<summary><b>Night, moon and stars</b></summary>

| Setting | Default | What it does |
| --- | --- | --- |
| `ShowStars`, `ShowMoon` | On | Show the stars and the moon |
| `MoonIntensity` | 1.5 | Strength of the moonlight |
| `MoonLightColor`, `MoonLightTemperature` | White, 8000 | Colour of the moonlight |
| `MoonLightSourceAngle` | 0 | Higher makes moon shadows softer |
| `NightRayleighScattering`, `NightMultiScattering` | Blue, 0.5 | Colour and brightness of the night sky |
| `MoonScale`, `MoonRotation` | 1, 0 | Size and rotation of the moon |
| `MoonBrightness`, `MoonTint` | 1, White | How the moon itself looks |
| `UseMoonPhases` | Off | The moon changes each night. Works with or without climate |
| `MoonPhase` | 0.5 | Starting or fixed phase. 0 is new, 0.5 is full |
| `MoonCycleDays` | 8 | Days from one full moon to the next |

- Moonlight follows the phase, so nights with a new moon are very dark.

</details>

<details>
<summary><b>Clouds</b></summary>

| Setting | Default | What it does |
| --- | --- | --- |
| `CloudMode` | Volumetric Cloud | Volumetric clouds, 2D clouds or none |
| `VolumetricCloudMaterial` | `MI_VolumetricCloud` | The material for volumetric clouds |
| `VolumetricCloudBottomAltitude` | 7 | Height where the clouds start, in km |
| `VolumetricCloudLayerHeight` | 8 | Thickness of the clouds, in km |
| `VolumetricCloudPanningSpeed` | 1 | How fast the clouds move |
| `LivePreview` | Off | Show volumetric cloud changes in the editor |

</details>

<details>
<summary><b>Control panel in the game</b></summary>

| Setting | Default | What it does |
| --- | --- | --- |
| `ShowControlPanel` | On | Turn it off if players should not control the sky |
| `PanelKey` | P | The key that opens the panel |

</details>

## Weather presets

The presets are in the plugin's `Weather` folder. To make your own, duplicate one and change its values.

| Value | Clear | Cloudy | Rain | Storm | Snow |
| --- | --- | --- | --- | --- | --- |
| `CloudCoverage` | -0.4 | 0.33 | 0.6 | 0.8 | 0.42 |
| `CloudDensity` | 0.8 | 1 | 1 | 1.6 | 1 |
| `SunBrightness` | 1.05 | 0.7 | 0.45 | 0.25 | 0.55 |
| `MoonBrightness` | 1.1 | 0.6 | 0.35 | 0.2 | 0.6 |
| `SkyLightBrightness` | 1 | 1 | 0.8 | 0.6 | 1.1 |
| `FogAmount` | 0.7 | 1.2 | 1.8 | 2.2 | 2 |
| `RainAmount` | 0 | 0 | 0.55 | 1 | 0 |
| `SnowAmount` | 0 | 0 | 0 | 0 | 0.85 |
| `LightningPerMinute` | 0 | 0 | 0 | 5 | 0 |

The brightness and fog values multiply your level's own values, so 1 means no change. `CloudTint` and `SunTint` set the colours. `CloudCoverage` and `CloudDensity` only change volumetric clouds.

## Climates

The climates are in the plugin's `Climate` folder. Duplicate one to make your own.

| Value | Temperate | Tropical | Desert | Arctic |
| --- | --- | --- | --- | --- |
| `AverageTemperature` (C) | 10 | 27 | 26 | -12 |
| `SeasonTemperatureChange`, warmer in summer and colder in winter | 12 | 2 | 10 | 14 |
| `DayNightTemperatureChange`, warmer by day and colder by night | 5 | 4 | 12 | 3 |
| `DayLengthChange`, hours longer in summer and shorter in winter | 2.5 | 0.5 | 1.5 | 6 |

Each climate also has a chance for clear, cloudy, rain and storm weather in every season. A higher number is picked more often.

## Use it from Blueprints

Get the `BP_DynamicSky` actor in your level, then call these on it.

| Function | What it does |
| --- | --- |
| `SetTimeOfDay` | Go to an hour, 0 to 24 |
| `SetAutoTime` | Start or stop time |
| `SetWeather` | Change to a preset over a number of seconds. Leave the preset empty for the level's own look |
| `ChooseWeather` | Let the climate pick a weather now |
| `SetUseClimate`, `SetClimate` | Turn the climate on or off, or change it |
| `SetDay`, `SetSeason` | Go to a day of the year, or to the middle of a season |
| `SetMoonPhase` | Set the phase, 0 to 1 |
| `TriggerLightning` | Make a lightning strike during play |
| `GetSeason`, `GetYearProgress`, `GetNightBlend` | Read the season, how far the year is, and how dark the night sky is |
| `UpdateSky` | Refresh the sky after you change a setting yourself |

Events: `OnSunrise`, `OnSunset`, `OnWeatherChanged`, `OnLightning`, `OnDayChanged` and `OnSeasonChanged`.

Your own materials can read `Temperature` and `SeasonProgress` (0 to 4, spring to winter) from `MPC_Weather`, for example to
colour leaves.

## Package your game

The sky and the in-game panel work in packaged Windows games. Development and Shipping builds were both tested. Projects made only
with Blueprints do not need Visual Studio for it.

Before you release a game, turn off `ShowControlPanel` if players should not change the sky.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| There is no Dynamic Sky button | Open **Edit > Plugins**, search for **Dynamic Sky**, tick it and restart Unreal |
| The level is too bright or has two suns | Delete the level's old sun, sky light, sky atmosphere, fog and clouds |
| Clouds do not change with the weather | Set `CloudMode` to Volumetric Cloud |
| No lightning or footprints in the editor | They only show while playing |
| The weather does not change by itself | Turn on `AutoTime`, `UseClimate` and `AutoWeather` |
| Night is very dark | The moon may be new. Set `MoonPhase` to 0.5 or raise `MoonIntensity` |
| Something turns wet or white and should not | Turn off **Receives Decals** on its mesh |
| Unreal asks to rebuild the plugin | It is built for 5.6. [Build it](#build-the-plugin) for your version |

Still stuck? See [Support](#support).

## Known limits

- Only tested in Unreal Engine 5.6 on Windows.
- Use one sky in each level.
- The sky is for single player. It is not sent over a network.
- There are no sounds. Use the `OnLightning` event to play your own thunder.
- Snow is a surface effect and does not raise the ground.
- Wet ground, puddles and shelter work in the area around the camera. Roofs that move by themselves are not tracked.

## The C++ module

The sky, weather and panels are Blueprints and materials. One small C++ module, `DynamicSkyEditor`, adds the toolbar button, the
**Tools** menu entry and the console command `DynamicSky.OpenPanel`. It runs only in the editor and is never part of a packaged
game.

### Build the plugin

You only need this for a newer Unreal version or after changing the C++ code. Install Visual Studio with the C++ tools that Unreal
version asks for, then run this from its `Engine/Build/BatchFiles` folder:

```
RunUAT BuildPlugin -Plugin="C:\Path\DynamicSky\DynamicSky.uplugin" -Package="C:\Path\Built\DynamicSky" -TargetPlatforms=Win64
```

Put the `DynamicSky` folder from `Built` in your project's `Plugins` folder.

## Support

[Open an issue](https://github.com/KarthiKumar-UEdev/dynamic_sky_docs/issues) and include your Unreal version, what you did and what
you see. A picture helps. Issues are public, so do not post personal details or order numbers.

AI tools were used to make parts of this plugin, including Blueprints, materials, textures, code and pictures.

Made by Karthi Kumar S - [github.com/KarthiKumar-UEdev](https://github.com/KarthiKumar-UEdev)
