## SupportAbilityData.uasset				
				
| FIELD |DESCRIPTION |
| --- | --- |
| ID | The unique identifier of the entry, must be different from all the others in this file. |
| SupportAbilityID | The unique identifier of the support ability, must be different from all the others. |
| DisplayName | Calls an entry from `GameTextEN.uasset` whenever the support ability name is displayed. |
| Detail | Calls an entry from `GameTextEN.uasset` whenever the support ability description is displayed. |
| SupportAilmentType | Tells the engine what the support ability's effect is. As yet, unlocated in the files. |
| InvocationValue | The amount (often percentage) of the support ailment effect applied / chance to proc. |
| AdditionalInvocationValue00 | A second invocation value used for support ailments that have multiple values. |
| AdditionalInvocationValue01 | A third invocation value used for support ailments that have multiple values. |
| AdditionalInvocationValue02 | A fourth invocation value used for support ailments that have multiple values. |
| ExecAbilityLabel | Sometimes obsolete, the entry in `AbilityData.uasset` or elsewhere that is called when the support ability procs. |
				
<br/>				
Support Ailments are coded in an unknown place within the files, possibly in several different places depending on when it is designed to have an effect. For the time being, support abilities are very restricted in how much they can be modded. Changing the percentage chance to proc, or the strength of various skills is possible here, but in terms of defining new effects, it would involve finding out where the SupportAilmentType fields are defined within the game files.				
