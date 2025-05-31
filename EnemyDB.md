FIELD | DESCRIPTION
--- | ---
EnemyID | Unique identifier for the entry, it MUST be different to all other EnemyID values in this field.
DisplaynameID | This value is called from GameText whenever the enemy's name is shown on screen.
ResourceLabel | This value is called from ???. It determines which spriteset it used for the enemy.
DisplayRank | Doesn't seem to affect anything. Setting it to 1 is fine.
EnemyLevel | Doesn't seem to affect anything. Setting it to 1 is fine.
DamageRatio | Doesn't seem to affect anything. Setting it to 1 is fine. It may have been used to generate attributes quickly for each enemy based on a scaling formula.
Size | Matches the size of the sprite. Can be eSMALL, eMEDIUM, or eLARGE.
NPCFlag | Set to TRUE if the entry is for an NPC battle.
WeaponStance | Generally set to NONE for monsters, and MALE for NPCs.
WeaponItemLabel | Calls an entry from ItemDB that determines the attributes and appearance of NPC weapons.
DeadEffectSlow | Used for main bosses generally, causes a more dramatic slow-motion camera effect when they die.
MainEnemy | Unsure exactly what this does, but it is sometimes TRUE to represent the main "part" in battles where the enemy has multiple parts (eg. body, left arm, right arm), but not always.
NonPartBattle | Unsure what this does, but it is TRUE for part of Galdera (dummy enemy).
UseCatDamageType | If TRUE, damage will be drastically reduced as with Caits and Octopuffs.
DisableDeadKnockBack | Set to TRUE presumably to prevent the sprite from moving backwards when reduced to 0HP. Used for parts of Vide and Galdera.
Param | Subsection: Contains the values for the enemy's attributes.
Exp | The number of experience points received on defeat.
JobPoint | The number of job points received on defeat.
Money | The number of leaves received on defeat.
StealMoney | The number of leaves received when using Collect.
TameEnable | If TRUE, damage will be drastically reduced as with Caits and Octopuffs.
DefaultTameRate | Multiplied by the value in the TameRate field of the CharacterGrow file to generate the success rate of Ochette's Capture skill.
InvadeMonsterID | Tells the engine which entry from InvadeData to add to Ochette's captured monsters list if the monster is captured.
FirstBP | Obsolete feature. Setting it to 0 is fine.
DeadType | Determines what happens to the sprite when the enemy is defeated. Can be set to:<br/> eNORMAL_S (used for small non-story boss enemies)<br/> eNORMAL_M (used for some medium non-story boss enemies)<br/> eNORMAL_L (used for some large non-story boss enemies)<br/> eNO_KNOCKBACK_M (used for some bosses, prevents backward movement)<br/> eBOSS_M (also used for NPCs)<br/> eBOSS_L (used for large bosses)<br/> eGALDERA_VANISH (used for Galdera)<br/> eDESTRUCTION (used for Steam Tank Obsidian)
AttributeResist | Sets the elemental weak points. Can be set to eNONE or eWEAK. The values represent:<br/> 0 – Unknown/Obsolete<br/> 1 – Fire<br/> 2 – Ice<br/> 3 – Lightning<br/> 4 – Wind<br/> 5 – Light<br/> 6 – Dark
WeaponResist | Sets the physical weak points. Can be set to eNONE or eWEAK. The values represent:<br/> 0 – Sword<br/> 1 – Lance<br/> 2 – Dagger<br/> 3 – Axe<br/> 4 – Bow<br/> 5 – Rod<br/> 6 – Unknown/Obsolete
StealGuard | Prevents the use of Steal.
HaveItemID | Calls an entry from ItemDB and adds it to the inventory when the enemy is defeated.
DropProbability | The chance for the item in HaveItemID to be received.
EnemyAI | Calls an entry from Character > BP > BattleAI to determine the way the skillset is used.
EnemyAbility | Calls entries from AbilityData to be used by the chosen AI script.
DiseaseEffectOffset | Alters the default position of disease icons (buffs/debuffs etc.).
EnemyEffectOffset | Unknown, but may refer to enemy-specific icons.
StatusUIOffset | Alters the default position of status ailment SFX.
DamageUIOffset | Alters the default position of damage numbers.
IconL | Alters the position of an icon used to represent the enemy on the UI.
PixelScaleL | Alters the size of an icon used to represent the enemy on the UI.
IconS | Alters the position of an icon used to represent the enemy on the UI.
PixelScaleS | Alters the size of an icon used to represent the enemy on the UI.
SPDiseaseEffectOffset | Unknown, but likely alters a different type of icon position to the regular version.
SPEnemyEffectOffest | Unknown, but likely alters a different type of icon position to the regular version.
SPStatusEffectOffset | Unknown, but likely alters a different type of icon position to the regular version.
SPDamageUIOffset | Unknown, but likely alters a different type of icon position to the regular version.
StealMoneyGuard | Prevents the use of Collect.
StealItemID | Calls an entry from ItemDB to be the item received on a successful steal attempt.
AbilitySEDelay | Adds a delay timer to the execution of ability sound effects defined in AbilityData.
TextInfoLabel | Unknown.
BribeGuard | Prevents the use of Bribe (aka. negotiate schedule).
BribeMoney | The money cost of using Bribe.
RevealShieldPoint | Shield point value for Coerce battles.
RevealEnemyAI |  The AI script used in Coerce battles.
DismantlingLabel | Grants the corresponding effect in DismantlingData to any unit that uses the DismantlingCommand (used in Cleaving Blow).
WarpOffset | Unknown. Setting to 0, -100, 0 is fine.
LegendTameMonster | Set to TRUE for Ochette's legendary beast enemies (eg. Tera, Glacis).
ActionModeResourceList | Unknown, possibly obsolete. Setting to None, None is fine.
WaitEnemyActionFrame | Unknown, possibly obsolete. Setting to 0 is fine.
DisableBreakSlow | Disables the slow-motion effect when breaking the enemy.
ID | The unique identifier for the enemy. This must be different to all other IDs in the same file.
NotInsertOrder WithCallEnemy | Unknown, if in doubt leave as FALSE.
BreakCameraType | Determines the camera movement when the enemy is broken. Can be set to:<br/> eNORMAL<br/> eWIDE<br/> eWIDE_TILTUP<br/> eVIDE_SECOND<br/>