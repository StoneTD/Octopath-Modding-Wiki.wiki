## JobData.uasset

| FIELD | DESCRIPTION |
| --- | --- |
| ID | The unique identifier of the entry, must be different to all the others in this file. |
| JobID | The unique identifier of the job. |
| DisplayName | String called from `GameTextEN.uasset` whenever the job's name is displayed in-game. |
| Detail | Unused. Set to `None`. |
| DisplayOrder | Where this job will appear in the rotating "Select Subjob" ring menu.<br/> > [!WARNING] > You must assign 12 of these (0 to 11) with no duplicates or it will mess up the GUI in-game. It's fine if not all of the jobs are acquirable (they will appear as empty space), but there must be exactly 12 jobs in this file with one of the values from 0 to 11 if you want to use the subjob ring menu. |
| MenuJobIcon | Determines which job icon is associated with the job (appears next to support skills and other UI items). |
| PermissionFlag | The Flag which is assigned to unlock this job in the subjob menu. |
| EquipJobItem | The entry in `ItemDB.uasset` which is assigned to enable equipping this job as a subjob. By default, these are the "Job License" items. |
| ProperEquipment | Subsection which defines the weapons and armour that is equippable by characters with this job. The booleans represent the following:<br/> `SWORD`<br/> `LANCE`<br/> `DAGGER`<br/> `AXE`<br/> `BOW`<br/> `ROD`<br/> `SHIELD`<br/> `UNKNOWN` (set to `true`)<br/> `UNKNOWN` (set to `true`)<br/> `HELM`<br/> `ARMOR`<br/> `UNKNOWN` (set to `true`)<br/> `UNKNOWN` (set to `true`)<br/> `ACCESSORIES` |
| ParameterRevision | Percentage multiplier of attributes when this job is equipped as a subjob. Does not affect base jobs (initial stat multipliers can be found in `PlayableCharacterDB`.<br/> `HP` Hit Points<br/> `MP` Spirit Points<br/> `BP` Boost Points (5 by default)<br/> `SP` Shield Points (unused)<br/> `POT` Potentiality (latent power, unused<br/> `ATK` Physical Attack<br/> `DEF` Physical Defense<br/> `MATK` Elemental Attack<br/> `MDEF` Elemental Defense<br/> `ACC` Accuracy<br/> `EVA` Evasion<br/> `CON` Critical<br/> `AGI` Speed |
| JobCommandName | Entry from `GameTextEN.uasset` that appears on the command menu (battle menu). |
| JobCommandDetail | Entry from `GameTextEN.uasset` that appears on the command menu (battle menu) help text. |
| JobCommandAbility | Defines the command abilities (skills) available to the job. EX-Skills are assigned in `PlayableCharacterDB.uasset`. The UI will only accept 8 of these for `MAIN` characters, but more may be possible for `GUEST` characters. The fields in this subsection are:<br/> `AbilityName` Calls an entry from `AbilitySetData.uasset`. `GetParam` A numeric value that can be set to `0` to make the ability require JP as defined in the next section; `1` to make the ability available by default; `2` to make the ability require JP, but only be visible and learnable after 7 other command skills are learned. This is used in base game for Divine Skills. |
| JobSupportAbility | Defines the support abilities that are learnable via this job. The GUI only has space for 4 of these, but it's actually possible to set as many as you want. Remember to add a JP value for each of them in the next section though, whether or not they actually require JP. The two fields in this subsection are:<br/> `AbilityName` Calls an entry from `SupportAbilityData.uasset`.<br/> `GetParam` Defines the number of command skills that must be unlocked in order for this support skill to become available for use. This should always be a minimum of 3, but has no upper limit. It's also possible to assign several support abilities with the same `GetParam` value, and they will unlock simultaneously. |
| JPCost | The number of JP required for each of the support skills defined in the previous fields. |
