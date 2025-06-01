## PotentialityActionDB.uasset

| FIELD | DESCRIPTION |
| --- | --- |
| ID | Unique identifier that must be different for every entry in the file. |
| ReleaseFlag | The event flag responsible for unlocking / making this latent power available. It's uncertain whether this, or the one set in PlayableCharacterDB is responsible (or both), as this hasn't been tested – to be safe, just make sure they are both set to the flag you want to use. |
| NameTextInMenu | Calls an entry from `GameTextEN.uasset` that displays the name of the latent power in UI elements, such as the status menu. |
| DetailTextInMenu | Calls an entry from `GameTextEN.uasset` that displays a description of the latent power in UI elements. |
| NameTextinBattle | Calls an entry from `GameTextEN.uasset` that displays the name of the latent power when it is activated in battle. |
| DetailTextInBattle | Calls an entry from `GameTextEN.uasset` that displays a descriptive help text about the latent power when it is activated in battle. |
| DetailTextIn<br/> PlayerSelect | Calls an entry from `GameTextEN.uasset` that displays the name and description of the latent power in the character selection map when starting a new game. |
| ActionType | Defines the effect of the latent power. Can be any of the following:<br/> `eADD_ABILITY` Opens a sub-menu displaying abilities called by the next field.<br/> `eNO_USE_MATERIAL` Activates a concoct menu that doesn't use up materials.<br/> `eBP_MAX` Grants 5 BP and the ability to act immediately.<br/> `eFORCE_WEAKNESS` Causes any abilities with `EnableForceWeakness` set to `true` to ignore weak point types and break shields on every hit.<br/> `eCONVERGENCE` Causes any abilities with `EnableConvergence` set to `true` to become single-target and deal double damage.<br/> `eDOUBLE_ACTION` Enables 2 actions to be taken one after the other.<br/> `eSKILL_ALL` Enables any skill with `EnableSkillAll` set to `true` to target all. |
| ActionPointInit | Defines the starting number of potentiality points when the latent power is first unlocked. |
| ActionPointMax | Defines the required number of potentiality points to max out the gauge and activate latent power. |
| AddAbilityList | Calls entries from `AbilityData.uasset` when `ActionType` is set to `eADD_ABILITY`. These will appear in a sub-menu when the latent power is activated and selected. These abilities should always have a cost factor of 0. |
| EffectColor | Unknown, possibly obsolete |
| GageIconLabel | Defines the colour of the latent power gauge. |
| GageEffectTexLabel | Unknown |
| AuraEffectLabel | Defines the visual effect used on the character when latent power is being activated. |
