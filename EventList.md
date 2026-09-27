Field | Description
-- | --
EventIndex | n/a
ExecCode | n/a
CueSheetName | Assigns an entry from `Sound\Database\CueSheetTable.uasset` to the current event. Cue sheets handle groups of voiceover lines.
RadarMapExitCode | n/a
MapID | Assigns the event to a particular `Level\Database\LevelTable.uasset` entry.
Kind | Assigns an event type to the current event.
EventSoundLabel | Points to an `Event\Database\EventSoundDB.uasset` entry.
MissionLabel | Points to a `Story\Database\MainStoryTask.uasset` entry.
EventSkip | Lets the player use the skip button.
LevelTriggerID | n/a
LanthanumFlag | n/a
EncountTrigger | Sets an encounter trigger to determine enemy volume from `Battle\Database\EncountTriggerVolume.uasset` in the case of a scripted map change. Usually enemy volumes are triggered from `Level\Database\LevelTable.uasset` entries (EncountVolumeNameList).
CameraLockTrigger1 | n/a
CameraLockTrigger2 | n/a
CameraLockTrigger3 | n/a
StartFadeOutFlag | Causes a fade to black, a fade to white, or no fade when the event is first triggered.
ChengeTimeSequencer | Applies a unique graphical overlay when the event is triggered that changes sequentially every time the day/night change is triggered. This effect will end when the event script terminates.
ChengeFinishTimeSequencer | Applies a unique graphical overlay when the event terminates that changes sequentially every time the day/night change is triggered. This change will persist until it is removed or replaced by another, or when the player transitions to a different map.
TargetChara | Assigns the event to a specific player character.
EncountReset | When the event is triggered, it will reset step progress toward the next random encounter.
Args (Array:15) | n/a