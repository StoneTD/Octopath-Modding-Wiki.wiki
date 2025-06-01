## EnemyDB.uasset

| FIELD | DESCRIPTION |
| --- | --- |
| EnemyID | Unique identifier for the entry, it MUST be different to all other `EnemyID` values in this field. |
| DisplaynameID | This value is called from `GameTextEN.uasset` whenever the enemy's name is shown on screen. |
| ResourceLabel | Determines which spritesheet is used for the enemy. |
| DisplayRank | Unknown. Setting it to `1` is fine. |
| EnemyLevel | Unknown. Setting it to `1` is fine. |
| DamageRatio | Unknown. Setting it to `1` is fine. It may have been used to generate attributes quickly for each enemy based on a scaling formula. |
| Size | Matches the size of the sprite. Can be `eSMALL`, `eMEDIUM`, or `eLARGE`. |
| NPCFlag | Set to `true` if the entry relates to an NPC battle. |
| WeaponStance | Generally set to `NONE` for monsters, or `MALE` for NPCs. |
| WeaponItemLabel | Calls an entry from `ItemDB.uasset` that determines the attributes and appearance of NPC weapons. |
| DeadEffectSlow | Used for main bosses generally, causes a more dramatic slow-motion camera effect when they die. |
| MainEnemy | Unsure exactly what this does, but it is sometimes `true` to represent the main "part" in battles where the enemy has multiple parts (eg. body, left arm, right arm), but not always. |
| NonPartBattle | Unsure what this does, but it is TRUE for part of Galdera (dummy enemy). |
| UseCatDamageType | If `true`, damage will be drastically reduced as with Caits and Octopuffs. |
| DisableDeadKnockBack | Can be set to `true` to prevent the sprite from moving backwards when reduced to 0 HP. Used for parts of Vide and Galdera. |
| Param | Contains the values for the enemy's attributes. Note that `MP` refers to Spirit Points (SP in-game), and `SP` refers to Shield Points, the number of times an enemy's weak points must be struck to break it. |
| Exp | The number of experience points received on defeat. |
| JobPoint | The number of job points received on defeat. |
| Money | The number of leaves received on defeat. |
| StealMoney | The number of leaves received when using Collect. |
| TameEnable | If `true`, it means the enemy can be captured using Ochette's Capture skill. |
| DefaultTameRate | Multiplied by the value in the `TameRate` field of `CharacterGrow.uasset` to generate the success rate of Ochette's Capture skill. |
| InvadeMonsterID | Calls an entry from `InvadeData.uasset` when the enemy is captured, and adds that entry to Ochette's monster list. |
| FirstBP | Unknown. Setting it to `0` is fine. |
| DeadType | Determines what happens to the sprite when the enemy is defeated. Can be set to:<br/> `eNORMAL_S` (used for small non-story boss enemies)<br/> `eNORMAL_M` (used for some medium non-story boss enemies)<br/> `eNORMAL_L` (used for some large non-story boss enemies)<br/> `eNO_KNOCKBACK_M` (used for some bosses, prevents backward movement)<br/> `eBOSS_M` (also used for NPCs)<br/> `eBOSS_L` (used for large bosses)<br/> `eGALDERA_VANISH` (used for Galdera)<br/> `eDESTRUCTION` (used for Steam Tank Obsidian) |
| AttributeResist | Sets the elemental weak points. Each field can be set to `eNONE` or `eWEAK`. The values represent:<br/> `0` Unknown<br/> `1` FIRE<br/> `2` ICE<br/> `3` THUNDER<br/> `4` WIND<br/> `5` LIGHT<br/> `6` DARK |
| WeaponResist | Sets the physical weak points. Can be set to eNONE or eWEAK. The values represent:<br/> `0` SWORD<br/> `1` LANCE<br/> `2` DAGGER<br/> `3` AXE<br/> `4` BOW<br/> `5` ROD<br/> `6` Unknown |
| StealGuard | Prevents Steal. |
| HaveItemID | Calls an entry from `ItemDB.uasset` and adds it to the inventory when the enemy is defeated. |
| DropProbability | The chance for the item in `HaveItemID` to be received. |
| EnemyAI | Calls an entry from `Octopath_Traveler2 > Content > Character > BP > BattleAI` to determine when the skills in the `EnemyAbility` field are used. |
| EnemyAbility | Calls entries from `AbilityData.uasset` to be used by the chosen AI script. |
| DiseaseEffectOffset | Alters the default position of disease icons (buffs/debuffs etc.). |
| EnemyEffectOffset | Unknown, but may refer to enemy-specific icons. |
| StatusUIOffset | Alters the default position of status ailment SFX. |
| DamageUIOffset | Alters the default position of damage numbers. |
| IconL | Alters the position of an icon used to represent the enemy on the UI. |
| PixelScaleL | Alters the size of an icon used to represent the enemy on the UI. |
| IconS | Alters the position of an icon used to represent the enemy on the UI. |
| PixelScaleS | Alters the size of an icon used to represent the enemy on the UI. |
| SPDiseaseEffectOffset<br/> SPEnemyEffectOffset<br/> SPStatusEffectOffset<br/> SPDamageUIOffset | Unknown, but likely alters a different type of icon position to the regular version. |
| StealMoneyGuard | Prevents Collect. |
| StealItemID | Calls an entry from `ItemDB.uasset` to be the item received on a successful steal attempt. |
| AbilitySEDelay | Adds a delay timer to the execution of ability sound effects defined in `AbilityData.uasset`. |
| TextInfoLabel | Unknown |
| BribeGuard | Prevents Bribe (used for negotiate schedule). |
| BribeMoney | The money cost of using Bribe. |
| RevealShieldPoint | During Coerce battles, adds extra shield points to the enemy. |
| RevealEnemyAI | During Coerce battles, uses a different AI for the enemy. |
| DismantlingLabel | Calls an entry from `DismantingData.uasset` and grants it to the player when the effect on Cleaving Blow is used. |
| WarpOffset | Unknown. Setting to `0`, `-100`, `0` is fine. |
| LegendTameMonster | Set to `true` for Ochette's legendary beast enemies (eg. Tera, Glacis). |
| ActionModeResourceList | Unknown, possibly obsolete. Setting to `None`, `None` is fine. |
| WaitEnemyActionFrame | Unknown, possibly obsolete. Setting to `0` is fine. |
| DisableBreakSlow | Disables the slow-motion effect when breaking the enemy. |
| ID | The unique identifier for the enemy. This must be different to all other IDs in the same file. |
| NotInsertOrder WithCallEnemy | Unknown, if in doubt leave as FALSE. |
| BreakCameraType | Determines the camera movement when the enemy is broken. Can be set to:<br/> `eNORMAL`<br/> `eWIDE`<br/> `eWIDE_TILTUP`<br/> `eVIDE_SECOND` |
