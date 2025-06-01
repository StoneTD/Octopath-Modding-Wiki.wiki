## AbilitySetData.uasset

| FIELD | DESCRIPTION |
| --- | --- |
| ID | The unique identifier of this entry. It MUST be different from every other ID in the same file. |
| AbilitySetID | Unknown usage, but make sure it is not a duplicate of an existing one to be safe. |
| NoBoost<br/> BoostLv1<br/> BoostLv2<br/> BoostLv3 | Calls entries from `AbilityData.uasset` when the skill is used at various boost levels. |
| MenuType | What happens when you click on this ability. <br/> `eCOMMAND` will execute the ability as a command. <br/> `eSUB_MENU` will open the submenu defined in the SubMenuType field below. <br/> `eINVENTOR_ITEM` will open the Inventor skill menu. <br/> `eESCAPE` is used for the FLEE command. <br/> `eDEFENSE` is used for the GUARD command. |
| SubMenuType | References the type of submenu that is presented to the player when the ability is clicked on. These are set in the `UserInterface` files and will be complex to mod, but the existing ones are: <br/> `eNONE` used when the field `MenuType` is set to `eCOMMAND`. <br/> `eITEM` used for the Item command. <br/> `eMONSTER` used for Ochette's Provoke ability. <br/> `eSUPPORTER` used to summon an NPC follower (who is available is tied to the character ID of the owner). <br/> `eMATERIAL_A` used for Concoct. <br/> `eUNIQUE` used to open the Learned Skills menu, this is tied to Character ID 1 (Hikari by default). <br/> `eMERCENARY` used to open the Hired Help menu, which will contain the abilities from `ABI_MER_070_A_1` to `ABI_MFR_070_G_1`. <br/> `eMULTI_MONSTER` opens the Provoke Beasts menu, which is tied to Ochette's Character ID. <br/> `eWEAPON` opens a menu where a weapon can be selected (for the Chimaera Learned Skill by default. |
| MenuIconType | Determines the type of icon that will appear to the left of the skill in the main menu. It can be set to: <br/> `PHYSICS` used for physical damage skills. <br/> `MAGIC` used for elemental damage skills. <br/> `HEAL` used for healing and reviving skills. <br/> `BUFF` used for any positive ailments. <br/> `DEBUFF` used for any negative ailments. |
| MenuInfoLv | Defines which ability description to display in the main menu. The number corresponds to the boost level `0`, `1`, `2`, or `3`. The description will be whatever GameText value is referenced in the `Detail` field of the ability in `AbilityData.uasset`. |
| SuperMagicLabel | The ability set that will replace this one if the unit has the `SUPER_MAGIC` disease (inflicted by Advanced Magic in base game). |
| HyperMagicLabel | The ability set that will replace this one if the unit has the `HYPER_MAGIC` disease (inflicted by Alephan's Wisdom in base game). |
| RestrictWeaponLabel | Sets an entry from `ItemDB` to act as a requirement for using this ability. In base game, this is used for the Armsmaster skills that require specific weapons to be usable. |
| IsDivineAbility | Unknown usage, but it is set to `true` for divine skills in base game. |
| InventorTurn | Determines the number of turns required to "repair" an invention after using it. Setting this to a number alone will not make a skill into an inventor-type skill, as there are other requirements for that. |
| CommandSealingSwitch | Unknown usage, but sounds like it could prevent the use of certain types of skill while the current skill is active. These booleans refer to things like `ATTACK`, `ITEM`, `MAGIC`, and `GUARD` etc. |
