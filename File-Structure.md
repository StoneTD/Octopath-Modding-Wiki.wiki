Ability > Database | Purpose
--- | ---
AbilityData | Defines the effects of every skill in the game for players, summons, and enemies.
[AbilitySetData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/Ability-Set-Data-Structure) | Player skills reference the entries in this file.<br/> Each ability set links 4 skill effects (one for each boost level) defined in AbilityData.
AilmentData | Defines Ailments, which apply Diseases with attributes defined here.
DiseaseData | Partially defines Diseases, which are the effects of status ailments, buffs, and debuffs.
DismantlingData | Defines the effects of Ochette's Cleaving Blow skill.<br/> These effects are called via the field "DismantlingLabel" in EnemyDB.
InvadeData | Defines the attributes of Captured monsters, and Hired Help mercenaries.
PreparationData | Defines the effects of Castti's Concoct items.
ProcessItemNum | Defines the number of items received when Ochette prepares captured monsters.<br/> These values are called from the field "ProcessNumID" in InvadeData.
SupportAbilityData | Defines some aspects of support abillities.
<br/> 

Battle > Database | Purpose
--- | ---
BattleEncounterData | Contains groups of enemies, with different chances to encounter each group.<br/> These groups are called via EncountVolumeData.
BattlePlacementList | Defines positions for enemies in battle. Called via BattlePlacementType.
BattlePlacementType | Defines enemy positions for groups of enemies.<br/> These are called via the "PlacementType" field in EnemyGroupData.
EncountTriggerData | Defines the chance of each EnemyVolumeData entry, based on location.
EncountVolumeData | Defines which BattleEncounterData entry is triggered, where, and how often.<br/> The entries here are called via EncountTriggerData.
EnemyGroupData | Defines various battle variables and which enemies appear in battle.<br/> These entries can be called via event scripts or via BattleEncounterData.
EnemyGroupData | Defines various battle variables and which enemies appear in battle.<br/> These entries can be called via event scripts or via BattleEncounterData.
<br/>
		
Character > Database | Purpose
--- | ---
CharacterGrow | Defines EXP requirements and attribute growth by level.
CharacterResourceDB | Contains sprite data/soundFX referencing for all players/NPCs/enemies/animals etc.
CharactersAction | Defines sprite flipbook sequences (animations).
[EnemyDB](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/Enemy-DB-Structure) | Contains the battle data for enemies.
JobData | Defines several aspects of Jobs, including skills and JP costs.
NPCBattleData | Defines parameters for battle-based path actions (challenge, provoke etc).<br/> Note that NPC attributes and rewards are defined in EnemyDB, not here.
NPCData | Contains data about specific NPCs, including path actions, sprites, and names.
NPCHearData | Contains NPC-specific data relating to the information-gathering path actions.
NPCHearInfoData | Contains NPC-specific data on items/flags/rewards from info-gathering path actions.
NPCLeadData | Contains NPC-specific data relating to Allure, Guide, Befriend, and Hire.
NPCPurchaseData | Contains NPC-specific data relating to Purchase, Steal, Entreat, and Mug.
PlayableCharacterDB | Contains the CharacterID and other information for main and guest characters.
PotentialityActionDB | Defines the effects of Latent Powers.
SPActionMerchantDataDB | Defines the effects of NPC "Business Partners" skills.
SPActionMerchantTypeDB | Defines the conditions by which NPC "Business Partners" skills are triggered.
SpecialAction | Defines some characteristics of Special Actions (talents) used by main characters.
SupportCharacterDB | Contains information about NPC followers, including Akala, and Mahina.
<br/>
		
Environment > Database | Purpose
--- | ---
ObjectData | Defines the contents and state of treasure chests and hidden items.<br/> These resources are placed via PlacementData before they are referenced here.
<br/>
		
Event > Database | Purpose
--- | ---
EventList | Each event script requires a corresponding entry in this database in order to work.<br/> The entries here also define various extra instructions relating to the event scripts.
EventSoundDB | Defines which BGM will play during certain main story or extra events.<br/> Regular BGM plays according to the Level.
<br/>
		
Extra Job Event | Purpose
--- | ---
InventorInventionQuestDB | Defines the requirements and rewards for Arkar's inventor quests.<br/> This is only a database, much of the coding for this is in Event Scripts.
WeaponMasterEventDB | Defines Event Script triggers and TalkData entries for the Armsmaster quests.
<br/>
		
FieldCommand > Database | Purpose
--- | ---
FieldCommandData | Defines the GameText entries used for field commands (path actions).<br/> Also defines the standard events that run before and after field commands.
<br/>
		
Flag > Database | Purpose
--- | ---
FlagOverrideDB | Defines the requirements and rewards for Arkar's inventor quests.<br/> This is only a database, much of the coding for this is in Event Scripts.
FlagRandomControlDB | Defines Event Script triggers and TalkData entries for the Armsmaster quests.
<br/>
		
GameParam | Purpose
--- | ---
BattleParamDefineTable | Contains numerous general battle-related values.
GameParamDefineTable | Contains numerous general game values.
<br/>
		
GameText > Database | Purpose
--- | ---
GameTextXX | Contains thousands of text strings that are called from other uasset files.<br/> There are several files to cover each language that has been localised.
<br/>
		
Item > Database | Purpose
--- | ---
EquipmentTexture | Defines the textures used for weapons. Weapons have different textures for main,<br/> guest, NPC, male, female, and large characters. If these don't match up, then the<br/> weapon sprites will glitch. The type-match depends on the character sprite.
ItemDB | Contains values and effects for items and equipment.
SpecialItemDB | Contains extra data for specific items, like records.
<br/>
		
Level > Database | Purpose
--- | ---
AreaInfoTable | Defines the GameText entries and emblems used for the nine main areas in-game.
FieldPathData | Defines movement paths used by NPCs. These are called from NPCData.
LevelTable | Contains several variables associated with levels (areas).
LevelTriggerTable | Defines where transition zones teleport the player to when they are breached.
TownTable | Contains field command data relating to towns, such as reputation and discounts.
WorldMapTable | Contains numerous variables relating to world map icons.
<br/>
		
Placement > Database | Purpose
--- | ---
PlacementData | Contains information about every resource in the game world (NPCs, objects, save<br/> points, event trigger zones, treasure chests, hidden items, etc.).<br/> Every resource placed in the world must be included in PlacementList as well.
PlacementList | Defines which areas each placeable resource belong to/appears in.
<br/>
		
Reminiscence > Database | Purpose
--- | ---
ReminiscenceSetting | Determines items, money, and characters involved in chapter one/prologue stories.
