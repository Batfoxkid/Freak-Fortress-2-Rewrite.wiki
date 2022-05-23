The weapons config modifies existing and custom weapons with added or changed attributes. This supports CWX {Link Here} and Custom Attributes {Link Here} plugins. Weapon changes aren't used at all outside the gamemode so is it safe to have the file while running the plugin outside VSH mode. `ff2_reloadweapons` command provides a quick way to test weapon changes by reloading the config, this also enables weapon changes if it was previously disabled. `ff2_refresh` reloads your loadout to be used in combination with reloading the config as Team Fortress 2 keeps existing weapon stats until a loadout or class change.

The default weapon config provided focuses on very few stat changes with the exception of damage modifiers and making effects such as "On Kill: X" work with boss hits. Pull requests to this default weapon config is subject to for delays in order to maintain a smooth balance and keep stats as vanilla as possible.

## Config Format
TBA

## Custom Attributes
FF2R provides custom attributes that's able to be used on weapons with a majority requiring Custom Attributes Framework {Link Here} to function.

### `damage vs bosses`
Damage multiplier that only effects bosses. Works without Custom Attributes Framework but damage multiplier will effect against non-bosses too.

### `primary damage vs bosses`
Damage multiplier that only effects bosses while using a primary weapon. Useful for other slot items buffing another.

### `secondary damage vs bosses`
Damage multiplier that only effects bosses while using a secondary weapon. Useful for other slot items buffing another.

### `melee damage vs bosses`
Damage multiplier that only effects bosses while using a melee weapon. Useful for other slot items buffing another.

### `charge outlines bosses`
Outlines the boss on hit for X seconds. If the weapon has a charge meter, it can provide up to a x3 duration multiplier on full charge.

### `mod crit type on bosses`
If set to 1, will always mini-crit bosses unless already crit boosted.  
If set to 2, will always critically hit bosses.

### TBA

## Weapon Changes Menu
TBA