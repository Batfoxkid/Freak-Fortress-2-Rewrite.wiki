Instead of several different natives to control boss stats, Rewrite now offers full control of a specific boss's data. This allows changing keys and it's values and as well as adding new ones. This also means it's possible to create a boss without using any of FF2's internal bosses.

Note that keys such as downloads are removed when a boss is loaded from FF2 (if you need these keys I'll likely change this). Getting bosses not from players but internal FF2 is still indeed possible and changing these values will effect the next time this boss is loaded in play.

This will allow you get this handle, note this makes uses of a custom ConfigMap handle which is different from the public ConfigMap [(see FF2R repo)](https://github.com/Batfoxkid/Freak-Fortress-2-Rewrite/blob/main/addons/sourcemod/scripting/include/ff2r.inc)  
`native BossData FF2R_GetBossData(int client);`

This will allows giving a custom handle (note this is not needed for just modifying an existing handle given to you).  
`native void FF2R_SetBossData(int client, ConfigMap cfg = null, bool forwards = false);`

This will give internal boss handle based on the special index.
`native BossData FF2R_GetSpecialData(int special);`

## Properties Used by FF2
The following are properties that are used or set by FF2, this can be used to change info about a boss that FF2 interrupts. The following marked with `*` means it's not recommended to set these values in a boss config as this can be overridden or having unintended side effects.

### `chargeX` *Slots 1-3 will easily get overridden
This is used by the RAGE meter and backward compatibility for charges. X will define what charge slot this is with 0 being RAGE. This is commonly among default subplugins as well, making use of custom charge meters that can be easily accessed by other subplugins if needed. This is commonly ranged from 0.0 to 100.0 but differs when needed such as different max rages, charges, subplugins, etc.

### `class`
The class of the boss, can use [number values](https://github.com/alliedmodders/sourcemod/blob/1fbe5e1daaee9ba44164078fe7f59d862786e612/extensions/tf2/extension.h#L127-L136) or [names](https://github.com/alliedmodders/sourcemod/blob/1fbe5e1daaee9ba44164078fe7f59d862786e612/extensions/tf2/extension.cpp#L471-L484). Note this is only applied once. Defaults to scout.

### `crits`
If the boss can randomly critical hit. Note this uses `TF2_CalcIsAttackCritical` so unexpected side effects by occur by setting this to false. Defaults to true for bosses marked as `"fversion" "2"`, otherwise depends on the value of `ff2_boss_crits` (set once on boss creation).

### `description_X`
The description of the boss, used in menus or info when becoming the boss, uses [language codes](https://wiki.alliedmods.net/Translations_(SourceMod_Scripting)) to display different descriptions depending on the user's language such as `description_en`.

### `fversion`
The fork version of FF2 this boss was built on. This helps differ forked versions of FF2. Using 1 will only support Unofficial FF2 and using 2 will only support FF2 Rewrite (which is recommended when using any new syntax).

### `group`, `group_X`
The display name for the boss's team, used when multiple bosses exist and uses the oldest boss's group name first if it exists. If none exists, it defaults to the team's name (RED, BLU, etc.). Can use [language codes](https://wiki.alliedmods.net/Translations_(SourceMod_Scripting)) to display different names depending on the user's language such as `group_en`.

### `health_formula`
The maximum health on the boss, applied to `maxhealth` on boss creation. This supports formulas and uses `n` for the amount of players on the enemy team plus 1. Note this is maximum health for one life. Setting this value below 1 will use health values based on the boss's TF2 class. Defaults to ((760.8+n)*(n-1))^1.0341)+2046.

### `killspree`*
Current killing spree amount.

### `knockback`
If the boss will be able to use self damage for knockback, setting this value to 2 will also self inflict damage. Defaults to false for bosses marked as `"fversion" "2"`, otherwise depends on the value of `ff2_boss_knockback` (set once on boss creation).

### `lastkilltime`*
The game time since the last kill by the boss.

### `laststabtime`*
The game time which the last backstab was dealt against the boss.

### `lasttriggerdamage`*
The amount of damage taken from the last trigger_hurt against the boss.

### `lasttriggertime`*
The game time which the last trigger_hurt was dealt against the boss.

### `livesleft`*
The amount of lives left on the boss, not to be confused with `lives` which is the maximum number of lives. Not recommended setting this to anything below 1. Defaults to 1.

### `lives`
The maximum amount of lives on the boss, not to be confused with `livesleft`. Not recommended setting this to anything below 1. Defaults to 1.

### `maxhealth`*
The maximum amount of health on the boss, this is set once when the boss is created and is based on `health_formula`. Note this is maximum health for one life. Setting this value below 1 will use health values based on the boss's TF2 class.

### `maxspeed`
The movement speed of the boss at maximum health and lives. This increases by up to 70 as the boss's lives/health decreases (note this doesn't change the value of the variable). Setting this value below 0.0 will default class movement speed. Defaults to 340.0.

### `model`
The model used for the boss, note this is only applied once. If left blank, it defaults to the boss's class.

### `name`, `name_X`
Default boss's name to display, can use [language codes](https://wiki.alliedmods.net/Translations_(SourceMod_Scripting)) to display different names depending on the user's language such as `name_en`.

### `passivetimeat` *This could be set an high value similar to FAR_FUTURE to disable charge slots
The game time for the next time a boss will activate charge slots (1-3).

### `pickups`
If the boss is able to pickup ammo and/or health packs. 0 will allow none, 1 will only allow health packs, 2 will only allow ammo packs, 3 will allow both.

### `ragedamage`
The amount of damage taken to each 100% RAGE, applied to `ragedamage` on boss creation. This supports formulas and uses `n` for the amount of players on the enemy team plus 1. Setting this value below 0.0 or above 99999.0 will remove the ability to gain or use RAGE. Defaults to 1900.0.

### `ragedebuff`*
RAGE gained multiplied by this amount from the next damage taken, afterwards sets back to 1.0.

### `ragedmg`*
The amount of damage taken to each 100% RAGE, this is set once when the boss is created and is based on `ragedamage` Setting this value below 0.0 or above 99999.0 will remove the ability to gain or use RAGE. Defaults to 1900.0.

### `ragemax`
The maximum amount of RAGE a boss can hold. Defaults to 100.0.

### `ragemin`
The minimum amount of RAGE needed to activate it. Defaults to 100.0.

### `ragemode`
Changes how RAGE is handled. 0 will cause RAGE on activation to remove all held RAGE. 1 will cause the RAGE to only consume the minimum required. 2 will prevent RAGE from being activated by normal means.

### `rpsdmg`*
Damage taken from the first time a boss lost a RPS taunt.

### `rpshit`*
Boss's current RPS taunt lose count.

### `speaking`*
If the boss is currently using a custom voiceline (used for SoundHook).

### `special`*
Defines what special index a boss was created from, this is set by FF2R when a boss is created on a player. This shouldn't be changed.

### `sound_block_vo`
If the boss will play normal class voicelines.

### `triple`
If the boss will use the backwards compatibility setting that will cause all damage dealt against players to be tripled if the initial damage was below or at 160 damage. Defaults to false for bosses marked as `"fversion" "2"`, otherwise depends on the value of `ff2_boss_triple` (set once on boss creation). Note this can have different results depending on whether the server uses [TFOnTakeDamage](https://github.com/nosoop/SM-TFOnTakeDamage), it's recommended against having triple on.

### `version`
The version of FF2 this boss was built on. This helps restrict loads on other versions of FF2. 1 means any Official/Unofficial build of FF2 which uses the classic config format. 2 means FF2 2.0 builds which uses a different config format not supported by FF2 Rewrite and such won't be loaded. 99 means Unofficial build of FF2, which FF2 Rewrite will allow to load.

### `version_minor`
The minor version of FF2 this boss was built on. This helped differ bosses from 1.10.14 and 1.11.0 Official builds which allowed more boss properties. FF2 Rewrite uses up to minor version 11 and will fail the config on anything higher.

### `version_stable`
The stable version of FF2 this boss was built on. FF2 Rewrite uses stable version 0 and will fail if the config uses the same minor version.

## Weapon Properties
TBA

## Ability Properties
TBA

## Sound Properties
TBA