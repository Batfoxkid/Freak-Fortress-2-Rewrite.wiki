The weapons config modifies existing and custom weapons with added or changed attributes. This supports CWX {Link Here} and Custom Attributes {Link Here} plugins. Weapon changes aren't used at all outside the gamemode so is it safe to have the file while running the plugin outside VSH mode. `ff2_reloadweapons` command provides a quick way to test weapon changes by reloading the config, this also enables weapon changes if it was previously disabled. `ff2_refresh` reloads your loadout to be used in combination with reloading the config as Team Fortress 2 keeps existing weapon stats until a loadout or class change.

The default weapon config provided focuses on very few stat changes with the exception of damage modifiers and making effects such as "On Kill: X" work with boss hits. Pull requests to this default weapon config is subject to for delays in order to maintain a smooth balance and keep stats as vanilla as possible.

## Config Format
TBA

## Stock Attributes
FF2R changes some existing attribute exists by applying new effects when interacting with a boss or changes while the gamemode is active.

### `silent killer` #156
Backstabbing a boss won't make the boss play their `sound_stabbed` sound.

### `add cloak on hit` #166
If any weapon has this, backstabbing a boss will also prevent cloaking for the duration of the knife stun.

### `sanguisuge` #217
Backstabbing a boss will give 250% max health instead of it's usual 200%.

### `sapper kills collect crits` #296
Backstabbing a boss will grant a critical hit for the weapon but can increase the attribute value to give more.

### `armor piercing` #399
Multiplies backstab damage dealt on a boss.

### `damage bonus while disguised` #410
Deals mini-crits to bosses while disguised.

### `rocketjump attackrate bonus` #621
Deals mini-crits to bosses from rockets affected by speed bonus.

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

## Weapon Changes Menu
Weapon changes that are done in the config are automatically reflected in the weapon changes menu. Custom attributes can also be shown if the translation exists in `ff2_rewrite.phrases.txt`. Custom attributes can also be for display only, such uses are the custom attribute `"custom DISPLAY ONLY"` if you wish to display your own changes or notes about a weapon change.

TBA