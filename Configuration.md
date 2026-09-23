# Configuration

AET stores its settings in `config/anextratouch.cfg`. On the client, open **Mods > An Extra Touch > Config** to edit them. The category pages document all settings, including defaults, units, accepted values and list formats.

## Where to configure features

The config screen groups settings into feature menus and submenus matching the wiki sections, such as **Camera Overhaul > General camera behavior**, **Turning roll**, and **Idle sway**. Standalone toggles, such as boat controls and cake particles, sit directly in their feature menu. The file keeps the existing categories and keys for retained features.

Visual effects, local sounds, camera behavior and GUI animations are client settings. Trampling and Blizz snow placement run on the server, including the integrated server in single player. Boat controls should use matching client and server settings. Settings are not automatically synchronized between client and server.

Starting with AET 0.0.13, footprints, armor movement sounds, and rain footstep audio are configured in Past Footsteps. AET retains armor equip and unequip sounds. See [Moving to Past Footsteps](Footprints); old footprint and rain-footstep settings in `anextratouch.cfg` no longer control those effects, and settings are not imported automatically.

## Saving and reloading

Finish with **Done** on the main AET config screen to save and reload changes made in its submenus. To edit the file directly, close the game or server first so a later save does not overwrite your edits.

`/aet_reload` reloads the running server's config and requires permission level 2, normally an operator. It does not reload a remote player's local file. Use the GUI or restart the client for local visual changes. Restart the game or server after changing trampling filters, which are cached. `printMobNames` also requires a restart because it runs during startup.

AET uses its own config file. It does not import AnExtraDrop settings.

## Reading the tables and editing lists

Defaults describe a fresh configuration. Numeric ranges are inclusive. Boolean settings accept `true` or `false`; integer settings take whole numbers and float settings allow decimals. Times use the units stated on each row: Minecraft ticks normally run at 20 per second, GUI animations use milliseconds, and trampling expiry uses minutes.

Forge string lists contain one entry per line, without commas or quotes. For example, these armor settings enable equip and unequip sounds for players and zombies:

```text
armor {
    S:armorSoundEntityWhitelist <
        Player
        Zombie
     >
}
```

Keep semicolons inside individual override entries. For example, `minecraft:iron_chestplate;crystal` is one armor equip sound category override. Most entity lists use registered names such as `Cow` or `Player`; the splash blacklist instead uses Java simple class names such as `EntityXPOrb`. Block and item lists use registry names such as `minecraft:stone`. Fluid and biome lists have their own documented formats.

An empty blacklist allows all supported entries, while an empty whitelist allows none. Lists with separate whitelist and blacklist options explain which takes priority on their feature page.

## Category index

| Config category | Feature article |
| --- | --- |
| breath, wetness | [Entity effects](Entity-effects) |
| armor, dynamic_surroundings, thunder, item_sounds | [Sounds](Sounds) |
| water_splash, fluid_interactions | [Water effects](Water-effects) |
| waves | [Coastal Waves](Coastal-Waves) |
| camera | [Camera Overhaul](Camera-Overhaul) and [Shoulder Surfing additions](Shoulder-Surfing) |
| smooth_gui | [Smooth GUI](Smooth-GUI) |
| general, trampling | [Gameplay](Gameplay) |
| misc | [Cake effects](Entity-effects#cake), [loading bar](Smooth-GUI#world-loading), [Blizz snow](Gameplay#blizz-snow-trails) |
| debug | Debugging, below |

The wiki groups related features for readability. The config file keeps its existing category names; both camera articles use `camera`.

## Debugging

Config category: `debug`.

Enable `printMobNames` and restart to find registered entity names in the log for your installed mods. Disable it again when finished. `debugMode` enables diagnostic logging.

| Setting | Default | Range or format | Effect |
| --- | --- | --- | --- |
| `debugMode` | `false` | `true` / `false` | Enable debug logging |
| `printMobNames` | `false` | `true` / `false` | Print all registered mob class names to the log during postInit. Useful for configuring entity filters such as `armorSoundEntityWhitelist`. |
