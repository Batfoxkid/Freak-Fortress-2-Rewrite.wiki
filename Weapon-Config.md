The weapons config modifies existing and custom weapons with added or changed attributes. This supports [Custom Weapons X](https://github.com/nosoop/SM-TFCustomWeaponsX) and [Custom Attributes](https://github.com/nosoop/SM-TFCustAttr/wiki/Public-Custom-Attribute-Sets) plugins. Weapon changes aren't used at all outside the gamemode so is it safe to have the file while running the plugin outside VSH mode. `ff2_reloadweapons` command provides a quick way to test weapon changes by reloading the config, this also enables weapon changes if it was previously disabled. `ff2_refresh` reloads your loadout to be used in combination with reloading the config as Team Fortress 2 keeps existing weapon stats until a loadout or class change.

The default weapon config provided focuses on very few stat changes with the exception of damage modifiers and making effects such as "On Kill: X" work with boss hits. Pull requests to this default weapon config is subject to for delays in order to maintain a smooth balance and keep stats as vanilla as possible.

## Config Format
```
"CWX"	// Custom Weapons X
{
	"{e86f9513-1454-49dd-97b1-ce1faab2f89e}"	// Weapon ID
	{
		"strip"		"false"	// If to strip all attributes
		
		"attributes"	// Named attributes
		{
			"airblast cost scale hidden"	"0.5"	// Overrides attribute
			
			"custom"	// Custom attributes
			{
				"damage vs bosses"	"2.0"
				"mod airblast stale"	"0.2"
			}
		}
	}
}
"Indexes"	// Weapon Indexes
{
	"60"	// Weapon index
	{
		"attributes"	"48 ; R"	// Number attributes (R is 0.0 but displayed as removed in weapon change menu)
	}
}
"Classnames"	// Weapon Classnames
{
	"tf_weapon_pep_brawler_blaster"	// Weapon classname
	{
		"strip"		"true"	// If to strip all attributes
	}
}
```

## Stock Attributes
FF2R changes some existing attribute exists by applying new effects when interacting with a boss or changes while the gamemode is active.

### `fists have radial buff` #30
Gives 50 health and 10% increase in critical hit chance to all teammates within a 400 HU range that lasts until death that triggers upon hitting a boss.

### `critboost on kill` #31
Gives critical hits upon hitting a boss.

### `dmg taken from fire reduced` #60
Multiplies duration of `rage_stun` from bosses.

### `dmg taken from fire increased` #61
Multiplies duration of `rage_stun` from bosses.

### `dmg taken from blast reduced` #64
Multiplies duration of `rage_stun` from bosses.

### `dmg taken from blast increased` #65
Multiplies duration of `rage_stun` from bosses.

### `dmg taken from bullets reduced` #66
Multiplies duration of `rage_stun` from bosses.

### `dmg taken from bullets increased` #67
Multiplies duration of `rage_stun` from bosses.

### `mod sentry killed revenge` #136
Gain a revenge crit for every 450 damage dealt on a boss by the destroyed sentry.

### `silent killer` #156
Backstabbing a boss won't make the boss play their `sound_stabbed` sound.

### `add cloak on kill` #158
Gives cloak meter upon hitting a boss.

### `add cloak on hit` #166
If any weapon has this, backstabbing a boss will also prevent cloaking for the duration of the knife stun.

### `jarate duration` #175
Increases jarate damage cap on a boss based on the amount of damage dealt.

### `heal on kill` #180
Heal upon hitting a boss.

### `drop health pack on kill` #203
Drops a small health pack for every 270 damage dealt on a boss, increasing the attribute value will drop health more often. Eg. `270 / X`

### `dmg from ranged reduced` #205
Multiplies duration of `rage_stun` from bosses while active.

### `sanguisuge` #217
Backstabbing a boss will give 250% max health instead of it's usual 200%.

### `mark for death` #218
Marked-for-Death effect on bosses is capped at 500 damage taken while active.

### `decapitate type` #219
If applied on a `tf_weapon_sword`, grants a head upon hitting a boss and allows healing and overhealing up to 175% even when at head cap.

### `restore health on kill` #220
Heals and overheals up to 175% upon hitting a boss.

### `honorbound` #226
Feeds honor upon hitting a boss.

### `sapper kills collect crits` #296 (Currently nonfunctional)
Backstabbing a boss will grant a critical hit for the weapon but can increase the attribute value to give more.

### `rage on kill` #387
If on a primary weapon: Grants 34% rage meter charge for each hit on a boss.  
Otherwise: 360 damage dealt on a boss gives a full rage meter.  
Will also grant 12% rage meter charge upon jarating a boss.

### `armor piercing` #399
Multiplies backstab damage dealt on a boss.

### `kill forces attacker to laugh` #409
Forced to laugh upon hitting a boss.

### `damage bonus while disguised` #410
Deals mini-crits to bosses while disguised.

### `dmg taken increased` #412
Multiplies duration of `rage_stun` from bosses.

### `boost on damage` #418
In Gamemode: Damage dealt on a boss will give a permanent boost drain over time with 1% of damage dealt drained every 1 second. This can stack with itself and is removed on death.  
Outside Gamemode: 50% of boost gained when hitting a boss will be drained over 0.5 seconds.

### `SET BONUS: dmg taken from fire reduced set bonus` #492
Multiplies duration of `rage_stun` from bosses.

### `SET BONUS: dmg taken from bullets increased` #516
Multiplies duration of `rage_stun` from bosses.

### `minicritboost on kill` #613
Gives mini-crits upon hitting a boss.

### `rocketjump attackrate bonus` #621
Deals mini-crits to bosses from rockets affected by speed bonus.

### `clipsize increase on kill` #644
Grants a head for every 375 damage dealt on a boss.

### `speed_boost_on_kill` #736
Gives a speed boost upon hitting a boss.

### `spunup_damage_resistance` #738
Multiplies duration of `rage_stun` from bosses while below 50% health and spun up.

### `add_head_on_kill` #807
Grants a head upon hitting a boss.

### `mult_dmgtaken_active` #852
Multiplies duration of `rage_stun` from bosses while active.

### `CARD: dmg taken from bullets reduced` #1001
Multiplies duration of `rage_stun` from bosses.

### `killstreak tier` #2025
Increases killstreak for every 450 damage dealt on a boss.

### `tf_weapon_jar_milk`
Milk effect on bosses is reduced to 5 seconds.

### `tf_weapon_stickbomb`
Detonation hit deals crits to bosses.

### `tf_weapon_sniperrifle_decap`
Grants a head upon a headshot on a boss.

### `tf_weapon_jar`
Jarate effect on bosses is capped at 1500 damage taken while active.

## Custom Attributes
FF2R provides custom attributes that's able to be used on weapons with a majority requiring [Custom Attributes Framework](https://github.com/nosoop/SM-TFCustAttr) to function.

### `damage vs bosses`
Damage multiplier that only effects bosses. Works without [Custom Attributes Framework](https://github.com/nosoop/SM-TFCustAttr) but damage multiplier will effect against non-bosses too.

### `primary damage vs bosses`
Damage multiplier that only effects bosses while using a primary weapon. Useful for other slot items buffing another.

### `secondary damage vs bosses`
Damage multiplier that only effects bosses while using a secondary weapon. Useful for other slot items buffing another.

### `melee damage vs bosses`
Damage multiplier that only effects bosses while using a melee weapon. Useful for other slot items buffing another.

### `mod attribute hit stale`
Applies an attribute for every hit (excluding status effects) on a boss. It will default to 1.0 if a given attribute does not exist and will add the value given each time. The format is similar to an attribute string, eg. `96 ; 0.02`

### `mid-air damage vs bosses`
Damage multiplier that only effects bosses while the user is blast jumping. `sound_marketed` is played from the boss on a successful hit if the attribute `mod crit while airborne` (267) is also on the weapon.

### `charge outlines bosses`
Outlines the boss on hit for X seconds. If the weapon has a charge meter, it can provide up to a x3 duration multiplier on full charge.

### `backstab damage percent`
Overrides damage dealt by backstabbing a boss with a percentage based value based on the boss's max health.

### `backstab stale restore`
Overrides backstab stale time to this amount without scaling over time effects.

### `backstab stale multi`
Overrides backstab stale damage multiplier to this amount without scaling over time effects.

### `primary ammo from damage`
Damage dealt by any weapon to a boss will grant primary ammo, ignoring max ammo limit.

### `secondary ammo from damage`
Damage dealt by any weapon to a boss will grant secondary ammo, ignoring max ammo limit.

### `mod airblast stale`
Increases the delay between airblasts with every airblast on a boss.

### `mod crit type on bosses`
If set to 1, will always mini-crit bosses unless already crit boosted.  
If set to 2, will always critically hit bosses.

### `mod crit type glow`
This simulates previous FF2 logic by having the deployed weapon receive a crit boost.  
If set to 1, will always be mini-crit boosted while deployed.  
If set to 2, will always be crit boosted while deployed.  
If set to 3, both effects of 1 and 2 are applied.

### `multi boss rage`
Multiplies how much rage the boss gains from damage dealt by this weapon.

### `mod stun boss on hit`
Stuns boss on hit. No slowdown, but force thirdperson state.

### `mod rage loss on hit`
Reduces the boss's rage on hit.

### `jarate is rage loss`
Reduces the boss's rage instead of being jarated. 

## Weapon Changes Menu
Weapon changes that are done in the config are automatically reflected in the weapon changes menu. Custom attributes can also be shown if the translation exists in `ff2_rewrite.phrases.txt`. Custom attributes can also be for display only, such uses are the custom attribute `"custom DISPLAY ONLY"` if you wish to display your own changes or notes about a weapon change.