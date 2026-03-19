List of VScript functions for scripts to use.  
When the list of bosses are loaded, if a boss that uses `script_name` in an ability entry, the name of that script is executed for use.  
All entries generated in the config data are either `string` or `table` types. When sent back to SourcePawn layer, it is converted if possible back to string types.

### Globals
| Function | Signature | Description |
| - | - | - |
| `FF2_GetBossConfig` | `table? FF2_GetBossConfig(handle player)` | Gets the table of a player's boss info, returns null if a player is not a boss |
| `FF2_PullBossKey` | `string FF2_PullBossKey(handle player, string key)` | Updates a value in the player's boss config FROM the SourcePawn layer. Only needed if you need to get a key that may have been updated on the SourcePawn layer such as internal FF2 keys or SourcePawn subplugins. For key trees, use "." for each tree eg. `rage_weapon.attributes` |
| `FF2_PushBossKey` | `void FF2_PushBossKey(handle player, string key, string? value)` | Updates a value in the player's boss config TO the SourcePawn layer. Only needed if you need to have a key on the SourcePawn layer updated such as internal FF2 keys or SourcePawn subplugins. For key trees, use "." for each tree eg. `rage_weapon.attributes`. If value is `null`, will delete the key instead. |
| `FF2_PullBossConfig` | `table? FF2_PullBossConfig(handle player)` | Updates the player's boss config FROM SourcePawn layer. Not recommended for use, players that become a boss automatically fetch their config anyways. |
| `FF2_PushBossConfig` |  `void FF2_PushBossConfig(handle player)` | Updates the player's boss config TO SourcePawn layer. Only needed if you have to do a full update to the SourcePawn layer. |
| `FF2_EmitBossSound` | `void FF2_EmitBossSound(handle player, table params)` | Plays a sound from the player's boss config. `sound_name` is the entry and `required` is the key for slotted sounds such as `sound_ability`. See [EmitSoundEx](https://developer.valvesoftware.com/wiki/Team_Fortress_2/Scripting/Script_Functions/EmitSoundEx) for a full list of parameters.
| `FF2_DoBossSlot` |  `void FF2_DoBossSlot(handle player, int low, int? high)` | Activates the player's boss ability slot through low and high slots. `high` is optional and low value can be used to trigger only one slot. |
| `FF2_SetClientMinion` |  `void FF2_SetClientMinion(handle player, int type)` | Sets if the player is a minion which disables some features like weapon changes, lastman, etc. for the player. Minion status is reset when a player dies. 0 = Player, 1 = Minion, 2 = Dead Support |
### `OnScriptHook_FF2_OnAbility`
Called when a boss uses an ability.  
Note this will call any ability with `script_name`, even if the does not match the script being called.
| Name | Type | Description |
| - | - | - |
| `client` | `handle` | The boss player. |
| `boss` | `table` | Config data of the boss. |
| `name` | `string` | The name of the ability. |
| `ability` | `table` | Config data of the ability. |
### `OnScriptHook_FF2_OnBossCreated`
Called when a boss is created.  
| Name | Type | Description |
| - | - | - |
| `client` | `handle` | The boss player. |
| `boss` | `table` | Config data of the boss. |
### `OnScriptHook_FF2_OnBossEquipped`
Called when a boss has their weapons equipped.
| Name | Type | Description |
| - | - | - |
| `client` | `handle` | The boss player. |
| `boss` | `table` | Config data of the boss. |
### `OnScriptHook_FF2_OnBossRemoved`
Called when a boss is removed.  
After this call, the boss table is deleted.
| Name | Type | Description |
| - | - | - |
| `client` | `handle` | The boss player. |
| `boss` | `table` | Config data of the boss. |
### `OnScriptHook_FF2_OnWeaponChanged`
Called when a weapon has been modified by FF2 (bosses and non-bosses).
| Name | Type | Description |
| - | - | - |
| `client` | `handle` | The boss player. |
| `weapon` | `handle` | The weapon entity. |