# Motion-activated Light Blueprint for Home Assistant

This repository contains a Home Assistant automation blueprint that provides advanced motion-activated lighting control with multiple conditions and customization options.

https://github.com/iainsmacleod/Home-Assistant-Blueprints

If you like this blueprint and want to support me, feel free to leave a donation.

<a href="https://www.buymeacoffee.com/iainmacleod" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-blue.png" alt="Buy Me A Coffee" style="height: 60px !important;width: 217px !important;" ></a>

## Features

- Control lights based on motion detection from one or more sensors
- **Three operating modes**: Simple Turn On, RGB Color Control, or Color Temperature Control
- **RGB Color Picker**: Visual color wheel interface for selecting custom colors (improvements by [@smithad150](https://github.com/smithad150/))
- **Color Temperature Control**: Slider-based Kelvin temperature selection (improvements by [@smithad150](https://github.com/smithad150/))
- Configurable brightness levels (0-255)
- Conditional activation based on the state of another entity
- Sun position awareness with shared or separate sunrise/sunset offsets (day/night conditions)
- Blocking functionality to prevent activation in certain scenarios
- **Post-wait mode check**: optionally skip turn-off if house mode changed during the wait
- Configurable wait time after motion stops
- Support for both light and switch entities

## Requirements

- Home Assistant **2024.6** or newer (uses collapsible blueprint input sections)

## Installation

You can add this blueprint to your Home Assistant instance by:

1. Going to **Settings** > **Automations & Scenes** > **Blueprints**
2. Click the **Import Blueprint** button
3. Paste the URL of this repository and click **Preview**
4. Click **Import Blueprint**

## Configuration Options

The blueprint UI groups related settings into sections.

### Sensors & lights (required)

- **Motion Sensors**: One or more motion sensors that will trigger the lights
- **Lights**: One or more lights to be controlled by the automation

### Wait & turn-off

- **Wait Time**: Duration to keep lights on after motion stops (default: 120 seconds). Set to **0** to disable automatic turn-off — the automation will only turn lights on; you turn them off manually or with another automation.
- **Mode Entity**: The entity that holds your current house/scene mode (for example `input_select.mode`). Checked after the wait, immediately before turn-off. Leave empty to always turn off.
- **Only turn off if mode is still**: Comma-separated list of states that are still allowed when turn-off runs. If the Mode Entity is no longer one of these, the run ends quietly and the lights are left alone. Leave empty to always turn off.

These Mode fields are separate from Condition Entity. They run only after motion has cleared and the wait timer finishes.

#### Example: Goodnight motion lights vs morning scene

A common setup uses a Mode helper with states such as:

`Bedtime`, `Evening`, `Good Morning`, `Goodnight`, `Morning`, `Relaxing`

You might have a **Game Room Light (Goodnight)** automation that turns lights on for motion only in Goodnight, then turns them off after a wait. Without the post-wait check, this can go wrong:

1. House is in **Goodnight**; motion turns the game room light on.
2. Motion clears; the blueprint starts its wait (e.g. 2 minutes).
3. During that wait you switch Mode to **Good Morning**, which runs a morning scene and turns lights on.
4. The old Goodnight run finishes its wait and still fires **turn off** — wiping out the morning scene.

To prevent that, on the Goodnight automation set:

| Setting | Value |
|---|---|
| **Mode Entity** | `input_select.mode` (or whatever your Mode entity is called) |
| **Only turn off if mode is still** | `Goodnight` |

Then after the wait: if Mode is still `Goodnight`, lights turn off as usual; if Mode already changed to `Good Morning` (or anything else), turn-off is skipped and the morning lights stay on.

You can list more than one allowed state if needed, e.g. `Goodnight, Bedtime`.

### Light control

- **Light Control Mode**: Select how the light should be controlled:
  - **Turn On**: Simple on/off control with optional brightness
  - **RGB**: Full color control with visual color picker and brightness
  - **Temperature**: Color temperature control (Kelvin) with brightness
- **Use brightness percent**: Off by default. When off, legacy **Brightness (0–255)** is used (existing behaviour). When on, **Brightness %** is used instead — recommended for new setups. Both fields stay visible; only the selected scale is applied.
- **Brightness (0–255, legacy)**: Absolute brightness (default: 255). Used when Use brightness percent is off. Kept so existing automations keep working; may be retired in a future version in favour of percent.
- **Brightness %**: Preferred percentage 0–100 (default: 100). Used when Use brightness percent is on.
- **Transition**: Seconds to fade lights on or off (default: 0 = instant). Lights only; ignored for switches.
- **Color**: RGB color selection using visual color picker (only used in RGB mode, default: white [255, 255, 255])
- **Color Temperature**: Kelvin temperature selection via slider (only used in Temperature mode, default: 4000K, range: 2700-6500K)

### When motion may turn lights on (checked at trigger time)

- **Condition Entity**: Optional entity whose state will be checked before activating lights
- **Allowed States**: Comma-separated list of states for the condition entity
- **Blocking Entity**: Entity that can prevent the automation from running
- **Blocking States**: States of the blocking entity that will prevent activation

### Sun

- **Sun Condition**: Option to activate only during day, night, or regardless of sun position
- **Sun Offset (Shared)**: Offset applied to both sunrise and sunset when the specific offsets below are left blank. Use **HH:MM** (e.g. `00:30` = 30 minutes, `-01:00` = 1 hour before). **Note:** `30:00` means 30 *hours*, not 30 minutes.
- **Sunrise Offset / Sunset Offset**: Optional per-event overrides. Leave blank to use the shared Sun Offset. Example for night from 30 minutes before sunset until 30 minutes after sunrise: Sunset Offset `-00:30`, Sunrise Offset `00:30`.

## How It Works

1. When motion is detected, the blueprint checks all configured conditions (entity states, sun position, blocking entities)
2. If conditions are met, lights turn on based on the selected mode:
   - **Turn On mode**: Lights turn on with optional brightness setting
   - **RGB mode**: Lights turn on with selected color and brightness
   - **Temperature mode**: Lights turn on with selected color temperature and brightness
3. When motion stops, if **Wait Time** is greater than 0, the blueprint waits for the configured time period. If **Wait Time** is 0, the turn-off sequence is skipped and lights stay on until turned off by another automation or manually.
4. After the wait, if **Mode Entity** and **Only turn off if mode is still** are set, the blueprint checks that Mode Entity is still one of the listed states. If not, it stops without turning lights off.
5. Otherwise the lights turn off.

## Advanced Functionality

The blueprint includes several advanced features:

- **Mode: restart** - Ensures the automation restarts if triggered again during execution
- **Multiple Condition Checks** - Evaluates entity states, sun position, and blocking conditions at trigger time
- **Post-wait mode check** - Optional Mode Entity / allowed states so turn-off is skipped if mode changed during the wait (empty = previous behaviour)
- **Template Conditions** - Uses templating for flexible condition evaluation
- **Sun Position with Offset** - Shared or separate sunrise/sunset offsets for day/night windows
- **Multiple Operating Modes** - Choose between simple on/off, RGB color control, or color temperature control
- **Visual Color Selection** - RGB color picker with color wheel interface
- **Flexible Entity Support** - Works with both light and switch entities

## Example Use Cases

- **Hallway Lighting**: Turn on hallway lights when motion is detected, but only at night (using Temperature mode for warm white)
- **Bathroom Lights**: Activate with custom brightness and color temperature based on time of day
- **Kitchen Under-cabinet Lighting**: Turn on when motion is detected but only if the main kitchen light is off (using RGB mode for accent colors)
- **Outdoor Pathway Lights**: Activate only after sunset with a specific RGB color and brightness
- **Bedroom Night Light**: Use Temperature mode with warm color temperature (2700-3000K) for night-time motion activation
- **Workshop Lighting**: Use RGB mode to set bright white or specific colors for task lighting
- **Mode-aware night lighting**: Goodnight motion automation that turns lights off after a wait, but skips turn-off if Mode has already changed to Good Morning so a morning scene is not overridden

## Credits

Special thanks to [@smithad150](https://github.com/smithad150/) for improvements to the RGB color picker and color temperature selection functionality.

## Troubleshooting

If your automation isn't working as expected:

- **Wait Time 0**: A wait time of 0 means the automation never turns the lights off (on-only mode). If you want “turn off as soon as motion clears”, set wait time to 1 second or your sensor’s clear delay instead.
- Check that your motion sensors are correctly reporting motion
- Verify that any conditional entities have the expected states
- **Sun offset**: Use HH:MM (e.g. `00:30` for 30 min, `01:00` for 1 hr). Avoid `30:00` — that means 30 hours. Leave Sunrise/Sunset Offset blank to use the shared Sun Offset. If “after sunset + offset” behaves oddly (e.g. condition fails in the evening), this is a [known quirk](https://github.com/home-assistant/core/issues/134471) in some versions: the condition can reference the next day’s sunset; using a smaller offset or trying a different HA version may help.
- **Lights turn off after mode already changed**: Set **Mode Entity** and **Only turn off if mode is still** on that automation (state names must match exactly, e.g. `Goodnight` not `Good Night`). Leave both empty only if you always want turn-off after the wait.
- Check that blocking entities aren't preventing activation
- Verify that the selected mode (Turn On, RGB, or Temperature) matches your light's capabilities
- For RGB mode, ensure your lights support color changes
- For Temperature mode, ensure your lights support color temperature adjustments