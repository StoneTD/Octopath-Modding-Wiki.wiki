Field | Description
-- | --
ID | n/a
LevelKind | The map type.
AreaID | The region/biome.
TownLabel | The town id (only for town locations).
SubTownLabel | The id of the nearest town (should be set for subtown locations like Flamechurch’s cathedral, as well as dungeons and fields.
MapChangeType | Which icon is shown on the radar/minimap when approaching from another level.
TransportationType | n/a
EncountStepMin | n/a
RandomStepA | n/a
RandomStepB | n/a
FirstEncountStepRatio | n/a
BgmLabelDayTime | The default bgm track used on the map.
BgmLabelNight | n/a
BgmLabelDarkness | The bgm track that will play during the Eternal Night segment of the game.
Bgm2Label | An alternate BGM track that will play when the BitFlag associated with it is true.
Bgm2EnableFlag | Designates a BitFlag that, when true, switches the BGM track to BGM (2).
Bgm3Label | An alternate BGM track that will play when the BitFlag associated with it is true.
Bgm3EnableFlag | Designates a BitFlag that, when true, switches the BGM track to BGM (3).
Bgm4Label | An alternate BGM track that will play when the BitFlag associated with it is true.
Bgm4EnableFlag | Designates a BitFlag that, when true, switches the BGM track to BGM (4).
Bgm5Label | An alternate BGM track that will play when the BitFlag associated with it is true.
Bgm5EnableFlag | Designates a BitFlag that, when true, switches the BGM track to BGM (5).
TimeZoneChangeSeLabel | Determines the sound effect that plays when pressing the time change button.
TimeZoneChangeSe2Label | Assigns an alternative time change sound effect that is chosen when Alt SE BitFlag is true.
TimeZoneChangeSe2EnableFlag | Assigns a BitFlag controller to the Alternative SE.
ScreenFadeInTime | Disables the smooth fade screen transition type.
ScreenFadeOutTime | n/a
EncountOffset | n/a
BattleMapNameList (Array:5) | Determines the background map used in battles while on this level. Battle maps begin with the prefix `Btl_` and can be found inside the folders in `Octopath_Traveler2\Content\Level\Level`.
EncountVolumeNameList (Array:1) | Tells the engine which encounter volume entry to use for the current map. Encounter volumes can be found in `Octopath_Traveler2\Content\Battle\EncountVolumeData.uasset`.
DarkAreaEncountVolumeName | Assigns an alternate encounter volume definition during the Eternal Night segment of the game. Encounter volumes are defined in `Octopath_Traveler2/Content/Battle/Database/EncountVolumeData`.
Intencity | n/a
AttenuationRadius | n/a
LightColor (Array:4) | n/a
LightColor/R | n/a
LightColor/G | n/a
LightColor/B | n/a
LightColor/A | n/a
SourceRadius | n/a
TorchFlag | n/a
ImpossibleTimeZoneChangeFlag | Disables the time change button on the current map.
TimeZoneSeqChangeFlag | Designates a BitFlag to enable a special sequence (visual effect on the map, sometimes reactive to the time change command).
ReplaceTimeZoneSeqLabel | Enables a special sequence (visual map effect like rain, snow, fire, etc.) that is active when the Sequence BitFlag is true. Sequences are found in `Octopath_Traveler2/Content/Level/Sequencer`
ReverbFlag | Unknown, possibly interacts with another setting somewhere to produce a reverb effect.
ImpossibleFCFlag | n/a
BarPlacementChara (Array:8) | Selects player characters to be eligible to appear in the bar.
BarPCPos1 (Array:3) | Sets the X/Y/Z coordinates of the first player character spawn point for bar talk.
BarPCDir1 | Sets the facing direction of the first spawn point for bar talk.
BarPCPos2 (Array:3) | Sets the X/Y/Z coordinates of the second player character spawn point for bar talk.
BarPCDir2 | Sets the facing direction of the second spawn point for bar talk.
BarItemLabel1 | Defines an item the player can receive by talking to a party member in the bar.
BarItemCnt1 | n/a
BarItemLabel2 | Defines an item the player can receive by talking to a party member in the bar.
BarItemCnt2 | n/a
BarItemLabel3 | Defines an item the player can receive by talking to a party member in the bar.
BarItemCnt3 | n/a
BarEventLabel | Enables the event script `BarTalk_A`, which is what executes when talking to a player character spawned in this way.
BanLostWay | n/a
BanMainMenuPartyMemberChange | Prevents the player from changing the party composition while on this map.