## AbilityData.uasset

This file contains the effects for every active skill in the game. The entries in this file are not the ones that appear on the command menu (where you select Attack, Thief Skills etc. in battle), those are found in `AbilitySetData.uasset`, and entries there usually contain 4 entries from this file, one for each boost level. In order for skills in this file to work, they need a `CommandActor` value, which refers to an asset in `Octopath_Traveler2/Content/Battle/BP/BattleAction`. These assets tell the engine how to make use of the values in the other fields. For example, the CommandActor value `Octopath_Traveler2/Content/Battle/BP/BattleAction/RandomCountAttack/RandomCountAttackCommand.uasset` will calculate a random number of "procs" using the `BaseCount`, `RandomCountMin`, and `RandomCountMax` fields in this file, then apply the values set in `Ailments` that number of times, repeating the sequence file animation and proc that many times.

Sequence files are located in `Octopath_Traveler2/Content/Battle/Sequencer/ActionCommand` and are defined in the field `ActionCommandSequencer`. This value will tell the engine which animation to execute for the sprite and the effect, and how many `Ailment` entries should be checked and executed. Many `CommandActor` values have unique effects in their code, such as the ones used for Steal and Collect. There is no easy way to see how the effects are coded, since they are contained within complex blueprint files (BP) which are designed to be read by machines, not humans. While it is possible to decipher information in here, probably the best way to understand these files is to check which base game abilities use them, and go by intuition. Don't be afraid to experiment!

| FIELD | DESCRIPTION |
| --- | --- |
| ID | A number the engine uses to reference this entry, it MUST be different to all other entries in the current file. |
| AbilityID | Unknown, but it's often the unique ID number multiplied by 10. |
| DisplayName | A text name of the ability which is found in `GameTextEN.uasset`. |
| Detail | A text description of the ability which is found in `GameTextEN.uasset`. |
| CommandActor | References the asset which tells the engine how to make use of the data presented here. The assets referenced are found in `Octopath_Traveler2/Content/Battle/BP/BattleAction` |
| AbilityType | The type of ability, can be: `OTHER`, `PHYSICS`, `TAME_MONSTER`, `MAGIC`, `DEBUFF`, `BUFF`, `REVIVE`, `HP_RECOVERY`, `MP_RECOVERY`, `REVIVE_RECOVERY`, `STEAL_MONEY`, `BRIBE`, `SCATTER`, `STEAL_ITEM`, `SUMMON`. It's unknown if this actually has any effect. |
| AbilityUseType | Usually `BATTLE_ONLY`, but can be `ALWAYS` if it is castable from the main menu, like Heal Wounds for example. |
| AlwaysDisable | TRUE will make the ability unusable, as divine skills are when they are not boosted. |
| Attribute | For an element-based attack, this can be set to `FIRE`, `ICE`, `THUNDER`, `WIND`, `LIGHT`, or `DARK`. Doing so will produce an element icon in the skill menu, and cause `MAGIC_DAMAGE` to be of that type by default. It is still possible to override this with a specific type, eg. `MAGIC_DAMAGE_THUNDER`. |
| DependWeapon | When `true` the skill will use the stats of the weapon specified, rather than the highest value available. |
| RestrictWeapon | For a physical damage attack, this can be set to `SWORD`, `LANCE`, `DAGGER`, `AXE`, `BOW`, or `ROD`. Doing so will produce a weapon icon in the skill menu, and cause `PHYSICS_DAMAGE` to be of that type by default. |
| TargetType | Who the ability will target, can be: `ALL`, `SELF`, `ENEMY_SINGLE`, `ENEMY_ALL`, `PARTY_SINGLE`, or `PARTY_ALL`. |
| ExceptEnforcer | Makes the user untargetable. This will not be the case if ailments that override targeting are used, such as `BP_RECOVERY_SELF`. If an ailment is setup to override targeting, then it will have a value other than `EAILMENT_TARGET_TYPE_OLD::NewEnumerator0` in `AilmentData.uasset`. |
| CostType | The type of cost. Can be `MP`, `MONEY`, `MP_RATIO`, or `INVENTOR`. There seems to be other factors involved with inventor skills. |
| CostValue | The amount of `CostType` which is used up by the ability. When using `MP_RATIO`, this represents a percentage. |
| HitRatio | Adjusts the final percent chance to score a hit. Can be positive or negative. By default, the final chance is clamped between 20% and 100%. This is defined under the entry `HitRateClamp` in `BattleParamDefineTable.uasset`. |
| CriticalRatio | Adjusts the final percent chance to score a critical hit. Can be positive or negative. |
| CriticalPower | Determines the percentage final damage is multiplied by. By default, this is clamped between 100% and 150%. This is defined in the field `CriticalRatio` in `BattleParamDefineTable`. |
| AbilityRatio | The percentage by which the final output of the ability is multiplied. |
| BaseCount | Determines the base number of times the skill will proc, when using certain `CommandActor` assets. |
| MinimumCount | Unknown effect, seems to have been made obsolete by `RandomCountMin` and `RandomCountMax`. |
| RandomCountMin<br/> RandomCountMax | A value between `RandomCountMin` and `RandomCountMax` will be applied to the BaseCount to determine the number of times the skill procs when using randomising `CommandActor` values. |
| EstimateOrderType | For skills which can alter turn order for the target, this determines the way in which the skill will make that alteration. Can be: `NONE`, `FIRST`, `LAST`, `TOP`, `PARTY_FIRST`, `AGI_UP`, `AGI_DOWN`, `GUARD`, `COUNT_DOWN`, `COUNT_UP`, `COUNT_UP_SELF`, or `BUFF_COPY`. |
| EstimateOrderCount | The amount by which `EstimateOrderType` has effect. For `COUNT_UP/DOWN`, it will determine the number of jumps up or down the turn order the recipient will move. For `FIRST` and `LAST` it can be left at `0`. |
| AilmentName | Calls an entry from `AilmentData.uasset`. |
| InvocationValue | The "strength" of that ailment. For buffs/debuffs and attacks it will be a percentage. If buffs are left at `0`, they will use the default value (usually 150%). Sometimes it will be a lower number, like `3` depending on the ailment it is applied to. The easiest way to check what is expected here is to search for an instance of the ailment you want to use, and see how it is written there. |
| InvocationTurn | The number of turns or stacks applied by the ailment. |
| DiseaseRate | The percentage chance for the ailment to apply its effect. Usually `100` for buffs/debuffs. Can be left at `0` for most damage skills. |
| KeepBoostEffect | Unknown, possibly affects some enemy abilities. |
| EnableItemAll | If `true`, the skill will be affected by the `ITEM_ALL` disease (used for Dohter's Charity). |
| EnableSkillAll | If `true`, the skill will be affected by the `SKILL_ALL` disease (used for Sealticge's Seduction). |
| EnableConvergence | If `true`, the skill will be affected by `CONVERGENCE` (used for Osvald's latent power). |
| EnableDiffusion | If `true`, the skill will be affected by the `DIFFUSION` disease (used for Seal of Diffusion). |
| EnableReflection | If `true`, the skill will be affected by the `MAGIC_REFLECT` disease. |
| EnableCounter | If `true`, the skill will trigger counterattacks (usually physical damage skills). |
| EnableHideOut | If `true`, the skill will trigger the disease `HIDE_OUT` (used for Sidestep). |
| EnableRepeat | If `true`, the skill will trigger the `MAGIC_REPEAT` disease (unused in base game). |
| EnableCover | If `true`, the skill will trigger `COVER` (only applies to Crick in base game). |
| EnableProvoke | If `true`, the skill will trigger `PROVOKE` (used for Hikari's Incite skill). |
| EnableDisableMagic | If `true`, the skill will be disabled by the `SILENCE` disease. |
| EnableEnchant | If `true`, the skill will trigger elemental pursuits (usually physical damage skills). |
| EnableChaseAttack | If `true`, the skill will trigger `CHASE_ATTACK` (used for the Incidental Attack support skill) |
| EnableWeakCheckAll | Used for combination attack skills that use more than one weapon type. |
| EnableNormalAttackAll | If `true`, the skill will be affected by NORMAL_ATTACK_ALL (used in Ultimate Stance). |
| EnableSession | If `true`, the skill will trigger Agnea's NPC follower Dance Session. |
| EnableBusinessSupport | If `true`, the skill will be affected by Paritio's Business Partner talent. |
| EnableForceWeakness | If `true`, the skill will be affected by FORCE_WEAKNESS (Temenos' default latent power). |
| EnableNoUseMaterial | If `true`, the skill will be affected by NO_USE_MATERIAL (Castti's default latent power). |
| EnableSwitchWeapon | If `true`, enables the selection of different weapon types (used by the inventor's Changeable Catapault skill). |
| EnableCompensationMagic | If `true`, the skill will be affected by the Price of Power support skill effect. |
| EnableExcitement | If `true`, the skill will trigger the Invigorate and Inspire support skill effect. |
| SongAbilityFlag | Used for some of Dolcinaea's abilities. |
| DanceAbilityFlag | Used for Dolcinaea's skill "Swallowtail Strut". |
| EnableAutoTameMonster | If `true`, the skill can trigger Ochette's capture if it deals fatal damage. |
| UseAbilityCamera | If `true`, causes a pre-determined camera movement when the skill is used in battle. |
| ActionCommandSequencer | The sequence file executed from `Octopath_Traveler2/Content/Battle/Sequencer/ActionCommand`. Sequence files dictate the animations requested, as well as how many times the ability should proc, and the maximum number of ailments that can be triggered when the skill is used. |
| AbilitySE | Can trigger up to 4 sound effects related to the skill, not usually used for player characters. |
| SlideFrame | The amount by which the camera moves when the skill is executed. If in doubt, set to 0. |
