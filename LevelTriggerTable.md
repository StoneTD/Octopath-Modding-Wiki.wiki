Field | Description
-- | --
ID | n/a
NextMapName | The destination map of the current map transition trigger.
NextLevelTriggerID | The zone on the destination map where the player will appear (usually the same one that takes the player to this trigger zone). Note that the zone number is the final number in the entry names in this file.
MapInCharaDir | The direction the player will be facing when they arrive in the destination map.
MapInCharaMoveMode | The mode of movement between maps. Ladders use `Walk`. The difference between `Walk` and `Default` is unknown.
NextMapNoticeText | The message text that appears when close to the transition zone. References GameText.
EnableAutoSave | Tells the game whether to execute an autosave just before the transition.
ConditionalTransitionData (Array:7) | n/a
ConditionalTransitionData/EnableFlag | Enables a conditional alternative transition when this BitFlag is true.
ConditionalTransitionData/NextMapName | The destination map of the current map transition trigger.
ConditionalTransitionData/NextLevelTriggerID | The zone on the destination map where the player will appear (usually the same one that takes the player to this trigger zone). Note that the zone number is the final number in the entry names in this file.
ConditionalTransitionData/MapInCharaDir | The direction the player will be facing when they arrive in the destination map.
ConditionalTransitionData/MapInCharaMoveMode | The mode of movement between maps. Ladders use `Walk`. The difference between `Walk` and `Default` is unknown.
ConditionalTransitionData/NextMapNoticeText | The message text that appears when close to the transition zone. References GameText.
ConditionalTransitionData/EnableAutoSave | Tells the game whether to execute an autosave just before the transition.
FlagList (Array:10x3) | n/a
FlagList/1 | Part of a 3 BitFlag set which conditionally deactivates the transition. This first one likely selects a character/story. -1 means no character/story condition.
FlagList/2 | BitFlag that controls the deactivation of the zone. `0` means no deactivation requirement.
FlagList/3 | BitFlag that triggers the zone to be reactivated.