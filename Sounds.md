# Sounds

Armor movement and equip sounds, plus wet footsteps in rain, are adapted from Dynamic Surroundings. They work with AET on the client. Installing AET on the server improves step timing for other entities; the client still controls the audible effects.

[Configuration guide](Configuration) · [All categories](Home)

## Armor

Config category: `armor`.

Vanilla leather maps to `light`, chain to `medium`, iron and gold to `heavy`, and diamond to `crystal`. Item overrides take priority, with the fallback category covering unknown armor. In `priority` mode the order is heavy, crystal, medium, then light/elytra. `mixed` can play different chest and leg categories together. The `elytra` sound uses Et Futurum Requiem's Asset Director.

| Setting | Default | Range or format | Effect |
| --- | --- | --- | --- |
| `armorSoundsEnabled` | `true` | `true` / `false` | Enable armor accent sounds on footsteps. |
| `armorSoundMode` | `priority` | `priority`, `mixed` | How to handle mixed armor. "priority" picks the highest-priority category between chest and legs. "mixed" plays both chest and legs sounds if different. |
| `armorSoundVolume` | `0.3` | `0.0` to `1.0` | Base volume for armor accent sounds. |
| `armorDefaultCategory` | `heavy` | `light`, `medium`, `heavy`, `crystal`, `elytra` | Default armor sound category for unknown/modded armor items. Valid: light, medium, heavy, crystal, elytra. |
| `armorCategoryOverrides` | `etfuturum:elytra;elytra` | List of text entries | Per-item armor category overrides. Format: "registry_name;category". e.g. "minecraft:iron_chestplate;crystal". Valid categories: light, medium, heavy, crystal, elytra. The "elytra" category routes to the vanilla MC 1.20+ equip_elytra sound provided by Et Futurum Requiem's Asset Director. |
| `armorSoundEntityWhitelist` | [Default list](#default-armorsoundentitywhitelist) | List of text entries | Entity classes that play armor sounds. Only entities in this list will have armor accent sounds. |

### Default armorSoundEntityWhitelist

```text
S:armorSoundEntityWhitelist <
    Player
    Zombie
    Skeleton
    PigZombie
 >
```

## Rain footsteps

Config category: `rain_splash`.

These settings control footstep and landing accents while exposed to rain. Waterfall audio is configured under [Water effects](Water-effects), and breaking waves under [Coastal Waves](Coastal-Waves). An empty rain-entity blacklist allows all supported living entities.

| Setting | Default | Range or format | Effect |
| --- | --- | --- | --- |
| `rainSplashEnabled` | `true` | `true` / `false` | Enable rain splash accent sounds on footsteps when walking in rain. |
| `rainSplashVolume` | `0.15` | `0.0` to `1.0` | Base volume for rain splash sounds. Actual volume is scaled by rain intensity. |
| `rainSplashEntityClassList` | Empty list | List of text entries | List of mobs which either play rain splash sounds, or don't, depending on rainSplashEntityClassListIsBlacklist. |
| `rainSplashEntityClassListIsBlacklist` | `true` | `true` / `false` | Whether rainSplashEntityClassList is a blacklist (or a whitelist). |
