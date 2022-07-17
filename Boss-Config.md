The boss config have been updated to allow a new type of syntax which helps reduce hassle and provides a cleaner config. Old and new syntax are both supported and allows mix matching styles.

The internal system have been switched from KeyValues to SMC which allows code to run faster. This also means multi-line comments `/* */` are supported. With some subplugins using natives to retrieve KeyValues, it's recommended against some new syntax or features not supported in KeyValues if you wish to continue supporting these subplugins.

For releasing public configs using new syntax, it is recommended to use the key `"fversion" "2"` in the config to prevent previous versions of FF2 from loading a config that's not supported. (This is not required as a majority of older FF2 seize to function with new versions of TF2 and SourceMod.)

# Config Format
Presented is the new syntax for boss configs with ~~all~~ **TBA** trees and keys.

```
"character"
{
	"name"			"Saxton Hale" // Default boss name
	"name_en"		"Saxton Hale" // English boss name
	"name_ru"		"Сакстон Хейл" // Russian boss name
	"class"			"soldier" // Boss's class (Name or index)
	"model"			"models/player/saxton_hale_jungle_inferno/saxton_hale.mdl" // Boss's custom model
	"health_formula"	"(((760.8+n)*(n-1))^1.0341)+1089" // Boss's health with n being the number of enemy players plus one
	"ragedamage"		"(253.6+n)*((n-1)^0.6127)+1444" // Damage required for max RAGE with n being the number of enemy players plus one
	"maxspeed"		"340" // Boss's speed in hammer units at max health, increases by up to 70 as health drops
	"sound_block_vo"	"1" // Blocks normal voicelines
	"fversion"		"2" // Required special version (1 is Unofficial FF2, 2 is FF2 Rewrite)
	
	"description_en"	"Saxton Hale:\nThe Special Guest from VS Saxton Hale Mode!\nSuper Jump: alt-fire, look up and stand up.\nWeigh-down: in midair, look down and crouch.\nAnchor: crouch while on the ground.\nRage (stun): call for medic when the Rage Meter is full." // Boss description in English
	
	"tf_weapon_shovel" // Weapon classname
	{
		"index"		"5" // Weapon item definition
		"rank"		"20" // Strange level rank
		"quality"	"5" // Weapon quality
		"override"	"true" // If to remove default attributes provided by FF2 (2 ; 3.1 ; 275 ; 1)
		"show"		"true" // If the weapon is visible in third person
		"preserve"	"true" // If to keep existing attributes provided by the item definition
		"attributes"	"2 ; 3.2 ; 28 ; 0.2 ; 252 ; 0.5 ; 275 ; 1 ; 400 ; 1" // Weapon attribute listing
	}
	
	"rage_stun" // Ability name
	{
		"slot"		"0" // Ability slot which activates this ability
		"plugin_name"	"" // Plugin name to call for this ability (Can be left blank to call all)
	}
	
	"sound_ability" // Sound name (Must start with sound_ or catch_)
	{
		"saxton_hale/saxton_hale_responce_rage1.wav"	"" // Sound name with required key
	}
	
	"download" // File downloads
	{
		"models/player/saxton_hale_jungle_inferno/saxton_hale"			"mdl" // File (mdl to automatically embed all model file extensions, mat to automatically embed both .vmt and .vtf file extensions)
	}
}
```