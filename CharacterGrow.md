## CharacterGrow.uasset

| FIELD | DESCRIPTION |
| --- | --- |
| ID | The unique identifier of the entry, must be different to all the others in this file. |
| NextExp | The amount of EXP required to progress to the next level. |
| TotalExp | The sum total of all previous entries' `NextEXP` values. |
| Parameter | Defines character attributes (stats).<br/> **HP**: Hit Points<br/> **MP**: Spirit Points<br/> **BP**: Boost Points (default is 5)<br/> **SP**: Shield Points (default is 0)<br/> **POT**: Potentiality Points (obsolete, these are defined in PotentialityActionDB)<br/> **ATK**: Physical Attack<br/> **DEF**: Defense<br/> **MATK**: Elemental Attack<br/> **MDEF**: Elemental Defense<br/> **ACC**: Accuracy<br/> **EVA**: Evasion<br/> **CON**: Critical<br/> **AGI**: Speed |
| FCParameter | Defines various field command (path action) values and modifiers.<br/> **RefundSuccess**: Possibly obsolete, the chance for Partitio's Purchase discount to take effect.<br/> **RefundRate**: The amount of discount applied by Partitio's Purchase path action.<br/> **TameRate**: A multiplier for the chance of success when using Ochette's Capture.<br/> **TameCount**: The number of captured monsters Ochette can have at once.<br/> **TameMonsterRank**: Relates to the rank of Ochette's monsters, possibly affects monsters that scale in rank (maximum is 10).<br/> **TameMonsterParamRatio**: Relates to Ochette's monsters' attributes (stats), possibly affects monsters that scale in rank.<br/> **LureRate**: Multiplier for Agnea's "Allure" field command.<br/> **SearchRate**: Multiplier for Osvald's "Search" field command (called Scrutinize in-game). |
