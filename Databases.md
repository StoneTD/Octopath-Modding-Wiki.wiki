Databases deal with various values and references to other databases, and are always in the `.uasset` format. The best program for modifying most of these is UAssetGUI, though UAssetAPP can be useful especially for GameText_EN due to it's much faster update speed and easy-to-use text box GUI, and EnemyDB again due to it's fast update speed and accessible GUI. <br/> Databases are probably the simplest type of file to mod, so it's recommended you start there for practice and gaining familiarity with OT2 modding in general. Below you will find a non-exhaustive list of the game's database files. Items in the left-side column will link you to pages that explain each of the fields used within that database. <br/>

| USSET FILE NAME | CONTENTS |
| --- | --- |
| **Parent Folder ->** | **Octopath_Traveler2 > Content > Ability > Database** |
| [AbilityData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/AbilityData) | Defines the effects of every skill in the game for players, summons, and enemies. |
| [AbilitySetData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/AbilitySetData) | Player skills reference the entries in this file. Each ability set links 4 skill effects (one for each boost level) defined in AbilityData. |
| [AilmentData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/AilmentData) | Defines Ailments, which apply Diseases with attributes defined here. |
| [DiseaseData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/DiseaseData) | Partially defines Diseases, which are the effects of status ailments, buffs, and debuffs. |
| [DismantlingData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/DismantlingData) | Defines the effects of Ochette's Cleaving Blow skill. These effects are called via the field "DismantlingLabel" in EnemyDB. |
| [InvadeData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/InvadeData) | Defines the attributes of Captured monsters, and Hired Help mercenaries. |
| [PreparationData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/PreparationData) | Defines the effects of Castti's Concoct items. |
| [ProcessItemNum](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/ProcessItemNum) | Defines the number of items received when Ochette prepares captured monsters. These values are called from the field "ProcessNumID" in InvadeData. |
| [SupportAbilityData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/SupportAbilityData) | Defines some aspects of support abillities. |
|   |   |
| **Parent Folder ->** | **Octopath_Traveler2 > Content > Battle > Database** |
| [BattleEncounterData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/BattleEncounterData) | Contains groups of enemies, with different chances to encounter each group. These groups are called via EncountVolumeData. |
| [BattlePlacementList](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/BattlePlacementList) | Defines positions for enemies in battle. Called via BattlePlacementType. |
| [BattlePlacementType](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/BattlePlacementType) | Defines enemy positions for groups of enemies. These are called via the "PlacementType" field in EnemyGroupData. |
| [EncountTriggerData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/EncountTriggerData) | Defines the chance of each EnemyVolumeData entry, based on location. |
| [EncountVolumeData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/EncountVolumeData) | Defines which BattleEncounterData entry is triggered, where, and how often. The entries here are called via EncountTriggerData. |
| [EnemyGroupData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/EnemyGroupData) | Defines various battle variables and which enemies appear in battle. These entries can be called via event scripts or via BattleEncounterData. |
| [EnemyGroupData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/EnemyGroupData) | Defines various battle variables and which enemies appear in battle. These entries can be called via event scripts or via BattleEncounterData. |
|   |   |
| **Parent Folder ->** | **Octopath_Traveler2 > Content > Character > Database** |
| [CharacterGrow](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/CharacterGrow) | Defines EXP requirements and attribute growth by level. |
| [CharacterResourceDB](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/CharacterResourceDB) | Contains sprite data/soundFX referencing for all players/NPCs/enemies/animals etc. |
| [CharactersAction](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/CharactersAction) | Defines sprite flipbook sequences (animations). |
| [EnemyDB](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/EnemyDB) | Contains the battle data for enemies. |
| [JobData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/JobData) | Defines several aspects of Jobs, including skills and JP costs. |
| [NPCBattleData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/NPCBattleData) | Defines parameters for battle-based path actions (challenge, provoke etc). Note that NPC attributes and rewards are defined in EnemyDB, not here. |
| [NPCData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/NPCData) | Contains data about specific NPCs, including path actions, sprites, and names. |
| [NPCHearData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/NPCHearData) | Contains NPC-specific data relating to the information-gathering path actions. |
| [NPCHearInfoData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/NPCHearInfoData) | Contains NPC-specific data on items/flags/rewards from info-gathering path actions. |
| [NPCLeadData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/NPCLeadData) | Contains NPC-specific data relating to Allure, Guide, Befriend, and Hire. |
| [NPCPurchaseData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/NPCPurchaseData) | Contains NPC-specific data relating to Purchase, Steal, Entreat, and Mug. |
| [PlayableCharacterDB](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/PlayableCharacterDB) | Contains the CharacterID and other information for main and guest characters. |
| [PotentialityActionDB](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/PotentialityActionDB) | Defines the effects of Latent Powers. |
| [SPAction<br/>MerchantDataDB](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/SPActionMerchantDataDB) | Defines the effects of NPC "Business Partners" skills. |
| [SPAction<br/>MerchantTypeDB](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/SPActionMerchantTypeDB) | Defines the conditions by which NPC "Business Partners" skills are triggered. |
| [SpecialAction](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/SpecialAction) | Defines some characteristics of Special Actions (talents) used by main characters. |
| [SupportCharacterDB](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/SupportCharacterDB) | Contains information about NPC followers, including Akala, and Mahina. |
|   |   |
| **Parent Folder ->** | **Octopath_Traveler2 > Content > Environment > Database** |
| [ObjectData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/ObjectData) | Defines the contents and state of treasure chests and hidden items. These resources are placed via PlacementData before they are referenced here. |
|   |   |
| **Parent Folder ->** | **Octopath_Traveler2 > Content > Event > Database** |
| [EventList](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/EventList) | Each event script requires a corresponding entry in this database in order to work. The entries here also define various extra instructions relating to the event scripts. |
| [EventSoundDB](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/EventSoundDB) | Defines which BGM will play during certain main story or extra events. Regular BGM plays according to the Level. |
|   |   |
| **Parent Folder ->** | **Octopath_Traveler2 > Content > ExtraJobEvent > InventorEvent** |
| [InventorInvention<br/>QuestDB](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/InventorInventionQuestDB) | Defines the requirements and rewards for Arkar's inventor quests. This is only a database, much of the coding for this is in Event Scripts. |
|   |   |
| **Parent Folder ->** | **Octopath_Traveler2 > Content > ExtraJobEvent > WeaponMasterEvent** |
| [WeaponMasterEventDB](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/WeaponMasterEventDB) | Defines Event Script triggers and TalkData entries for the Armsmaster quests. |
|   |   |
| **Parent Folder ->** | **Octopath_Traveler2 > Content > FieldCommand > Database** |
| [FieldCommandData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/FieldCommandData) | Defines the GameText entries used for field commands (path actions). Also defines the standard events that run before and after field commands. |
|   |   |
| **Parent Folder ->** | **Octopath_Traveler2 > Content > Flag > Database** |
| [FlagOverrideDB](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/FlagOverrideDB) | Defines the requirements and rewards for Arkar's inventor quests. This is only a database, much of the coding for this is in Event Scripts. |
| [FlagRandomControlDB](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/FlagRandomControlDB) | Defines Event Script triggers and TalkData entries for the Armsmaster quests. |
|   |   |
| **Parent Folder ->** | **Octopath_Traveler2 > Content > GameParam** |
| [BattleParamDefineTable](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/BattleParamDefineTable) | Contains numerous general battle-related values. |
| [GameParamDefineTable](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/GameParamDefineTable) | Contains numerous general game values. |
|   |   |
| **Parent Folder ->** | **Octopath_Traveler2 > Content > GameText > Database** |
| [GameTextEN](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/GameTextEN) | Contains the text strings that are called from other uasset files for English language. There are several files to cover each language that has been localised. |
|   |   |
| **Parent Folder ->** | **Octopath_Traveler2 > Content > Item > Database** |
| [EquipmentTexture](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/EquipmentTexture) | Defines the textures used for weapons. Weapons have different textures for main, guest, NPC, male, female, and large characters. If these don't match up, then the weapon sprites will glitch. The type-match depends on the character sprite. |
| [ItemDB](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/ItemDB) | Contains values and effects for items and equipment. |
| [SpecialItemDB](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/SpecialItemDB) | Contains extra data for specific items, like records. |
|   |   |
| **Parent Folder ->** | **Octopath_Traveler2 > Content > Level > Database** |
| [AreaInfoTable](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/AreaInfoTable) | Defines the GameText entries and emblems used for the nine main areas in-game. |
| [FieldPathData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/FieldPathData) | Defines movement paths used by NPCs. These are called from NPCData. |
| [LevelTable](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/LevelTable) | Contains several variables associated with levels (areas). |
| [LevelTriggerTable](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/LevelTriggerTable) | Defines where transition zones teleport the player to when they are breached. |
| [TownTable](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/TownTable) | Contains field command data relating to towns, such as reputation and discounts. |
| [WorldMapTable](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/WorldMapTable) | Contains numerous variables relating to world map icons. |
|   |   |
| **Parent Folder ->** | **Octopath_Traveler2 > Content > Placement > Database** |
| [PlacementData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/PlacementData) | Contains information about every resource in the game world (NPCs, objects, save points, event trigger zones, treasure chests, hidden items, etc.). Every resource placed in the world must be included in PlacementList as well. |
| [PlacementList](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/PlacementList) | Defines which areas each placeable resource belong to/appears in. |
|   |   |
| **Parent Folder ->** | **Octopath_Traveler2 > Content > Reminiscence > Database** |
| [ReminiscenceSetting](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/ReminiscenceSetting) | Determines items, money, and characters involved in chapter one/prologue stories. |
|   |   |
| **Parent Folder ->** | **Octopath_Traveler2 > Content > Shop > Database** |
| [GuildData](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/GuildData) | Defines values for the job guild masters and their associated quests. Note that some values are determined by event scripts, and there is more scope for modding these with event scripts. |
| [LinerShipRoute](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/LinerShipRoute) | Defines the routes of the ferry between Crackridge, New Delsta, Toto'haha, and Canalbrine. |
| [PurchaseItemTable](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/PurchaseItemTable) | Contains an entry for each item carried by an NPC or shop, to be called by ShopList. |
| [ShopInfo](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/ShopInfo) | Defines variables for shops, such as the type (weapon, armor, inn, item), and name. |
| [ShopList](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/ShopList) | A list of shop and NPC inventories, the item entries are called from PurchaseItemTable. |
|   |   |
| **Parent Folder ->** | **Octopath_Traveler2 > Content > Sound > Database** |
| [BGMTable](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/BGMTable) | Points the engine to the locations of other files which in turn define where on the BGM cuesheet each BGM track exists. |
| [CueSheetTable](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/CueSheetTable) | Points the engine to where each cuesheet is found within the file structure. |
| [SETable](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/SETable) | Points the engine to the locations of other files which in turn define where on the sound effect cuesheets each sound effect is. |
| [VoiceTable_en](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/VoiceTable_en) | Points the engine to the locations of other files which in turn define where on the English voice cuesheets each voice line is located. |
| [VoiceTable_ja](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/VoiceTable_ja) | Points the engine to the locations of other files which in turn define where on the Japanese voice cuesheets each voice line is located. |
|   |   |
| **Parent Folder ->** | **Octopath_Traveler2 > Content > Story > Database** |
| [MainStory](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/MainStory) | Contains information about main story chapters. |
| [MainStoryTask](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/MainStoryTask) | Contains information about the tasks within each main story chapter. |
| [MainStoryTaskList](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/MainStoryTaskList) | Contains lists of all main story tasks, and which characters they belong to/affect. |
| [SubStoryTask](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/SubStoryTask) | Contains information about sidequests, including rewards, quest-giver etc. |
| [SubStoryTaskList](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/SubStoryTaskList) | Contains a list of all sidequests, grouped by area (forest, mountain, etc.) |
|   |   |
| **Parent Folder ->** | **Octopath_Traveler2 > Content > Talk > Database** |
| [TalkData_EN](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/TalkData_EN) | Contains the text that appears in dialogue boxes (speech bubbles). |
| [TalkVoice_EN](https://github.com/StoneTD/Octopath-Modding-Wiki/wiki/TalkVoice_EN) | Contains voice line labels for each entry in TalkData_EN that is voiced in-game. |
		
## UAssetAPP
An alternative to UAssetGUI when editing `.uasset` files, is UAssetAPP by JeffVi. The number of files it can view and edit is limited, but it still has uses and specific advantages in certain situations. Be aware that when using this app you will need to "update" each page mnually before navigating away from it, as well as saving the file when you have finished making edits. Below, we will discuss the pros and cons of using UAssetAPP for each of the files it can edit. 
### AbilityData.uasset
While it looks really useful for editing this file, and it can be useful for purposes of familiarisation with the various fields and what can be entered into them, I would recommend using UAssetGUI as it is both faster and more versatile when making lots of edits. Most noticeably, the GUI for updating ailments can be quite clunky and laborious to use, where in UAssetGUI you can open multiple ailment sections and edit them in a more streamlined fashion.
### EnemyDB.uasset
For this file, it can be very useful to use UAssetAPP, as it updates quickly, and many of the most important fields are visually available at once, and can be edited without any extra navigation. However, there is a bug that will cut the end off of equipment item strings (eg. ITM_EQP_SWD_100) in the `Have Item ID` and `Steal Item ID` when the page is updated. You can tell if it is going to do this, because the numeric part of the string will be missing when you first open the entry in the GUI. No data loss will occur until you press `Update enemy` at the top of the GUI. If this does happen, the file can be opened with UAssetGUI to add the data back in, but you'll need to know which item ID was linked to the enemy in the first place. Don't be discouraged from using the app however, as it can still be a great time-saving tool for editing EnemyDB, and has a nice UI, but it's something to bear in mind as you edit entries with this type of equipment in the item drop field. The last consideration is that, as with all compatible `.uasset` files, UAssetAPP will not show or allow editing of all of the possible fields in the file, so if something that you want to edit is missing, you'll need to use UAssetGUI for that.
### JobData.uasset
For basic edits to this file, I would highly recommend using UAssetAPP. The GUI is perfect and presents the fields in a very accessible manner. It also speeds up the process of making multiple edits to JP costs and so on. The only consideration is that if you want to add a non-standard number of fields to things like skills, support skills, or JP costs, then you will need to switch to UAssetGUI, the same for adding new custom jobs, but for modding the existing fields, it is superior to UAssetGUI and has no known bugs.
### GameText_EN
Here is where UAssetAPP really shines. It provides a multi-line text box and easy mouse-scroll functionality to the entry menu, making it several times faster than UAssetGUI. The reason it is faster is because UAssetGUI makes numerous checks to the file to preserve the integrity of the NameMap each time you make an edit, so when the file has 20,000 entries this takes up time. UAssetAPP doesn't have the functionality to change all of the fields in GameText_EN, but the most important field (the text string displayed in game) is editable. In summary, if you want to create new entries, or modify the names of entries, use UAssetGUI, and if you want to edit numerous existing entries quickly and efficiently, use UAssetAPP.			
