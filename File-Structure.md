WIP

FIELD | DESCRIPTION
--- | ---
ID | The unique identifier of this entry. It MUST be different from every other ID in the file.
AbilitySetID | Unknown usage, but make sure it is not a duplicate of an existing one to be safe.
NoBoost | The entry in AbilityData.uasset that is triggered when this skill is used unboosted.
BoostLv1 | The entry in AbilityData.uasset that is triggered when this skill is used at boost level 1.
BoostLv2 | The entry in AbilityData.uasset that is triggered when this skill is used at boost level 2.
BoostLv3 | The entry in AbilityData.uasset that is triggered when this skill is used at boost level 3.
MenuType | What happens when you click on this ability. <br/> eCOMMAND will execute the ability as a command. <br/> eSUB_MENU will open the submenu defined in the SubMenuType field below. <br/> eINVENTOR_ITEM will open the Inventor skill menu. <br/> eESCAPE is used for the FLEE command. <br/> eDEFENSE is used for the GUARD command.
SubMenuType | References the type of submenu that is presented to the player when the ability is clicked on. <br/> These are set in the UserInterface files and will be complex to mod, but the existing ones are: <br/> eNONE: used when eCOMMAND is set as the MenuType. <br/> eITEM: used for the Item command. <br/> eMONSTER: used for Ochette's Provoke ability. <br/> eSUPPORTER: used to summon an NPC follower (who is available is tied to the character ID of the owner). <br/> eMATERIAL_A: used for the SpecialAction (Talent) Concoct. <br/> eUNIQUE: used to open the Learned Skills menu, this is tied to Character ID 1 (Hikari by default). <br/> eMERCENARY: used to open the Hired Help menu, which will contain the abilities ABI_MER_070_1_A and so on. <br/> eMULTI_MONSTER: opens the Provoke Beasts menu, which is tied to Ochette's Character ID. <br/> eWEAPON: opens a menu where a weapon can be selected (for the Chimaera Learned Skill by default.
MenuIconType | Determines the type of icon that will appear to the left of the skill in the main menu. It can be set to: <br/> PHYSICS: used for physical damage skills. <br/> MAGIC: used for elemental damage skills. <br/> HEAL: used for healing and reviving skills. <br/> BUFF: used for any positive ailments. <br/> DEBUFF: used for any negative ailments.
MenuInfoLv | Tells the game which text description to display in the main menu. <br/> The number corresponds to the boost level. <br/> The description will be whatever GameText value is referenced in the "Detail" field of the ability in AbilityData.uasset
SuperMagicLabel | The ability set that will replace this one if the unit has SUPER_MAGIC active (inflicted by Advanced Magic by default).
HyperMagicLabel | The ability set that will replace this one if the unit has HYPER_MAGIC active (inflicted by Alephan's Wisdom by default).
RestrictWeaponLabel | If an item code from ItemDB is entered here, then the ability will only be usable when the unit has that item equipped. <br/> By default, this is used for the Armsmaster skills that require specific weapons to be usable.
IsDivineAbility | Unknown usage, but it is set to TRUE for divine skills.
InventorTurn | This determines the number of turns required to "repair" an invention after using it. <br/> Setting this to a number alone will not make a skill into an inventor-type skill, as there are other requirements for that.
CommandSealingSwitch | Unknown usage, but sounds like it could prevent the use of certain types of skill while the current skill is active. <br/> These booleans refer to things like "Attack", "Item", and "Flee" etc.
