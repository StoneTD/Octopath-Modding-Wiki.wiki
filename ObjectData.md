Field | Description
-- | --
ID | n/a
ObjectType | Defines the appearance of the object.
ObjResLabel | Defines a resource that gives the object a non-standard appearance.
IsCollision | Prevents characters from moving through the object.
IsPutOnGround | Defines the object as existing on the ground.
IsMoney | Defines the object to contain money or an item.
HaveItemLabel | The entry in `ItemDB.uasset` that defines the item received on interaction with the object.
HaveItemCnt | Defines the item quantity received on interaction with the object.
HideDialog | Hides the text that informs the player they have received something following interaction with the object.
IsRevivalByLevelChange | Causes the object to respawn when the player transitions to a different map.
RandomItemCandidates (Array:3x3) | n/a
RandomItemCandidates/ItemLabel | The entry in `ItemDB.uasset` that defines the item received on interaction with the object.
RandomItemCandidates/ItemNum | Defines the item quantity received on interaction with the object.
RandomItemCandidates/Rate | The percentage chance of getting this item. The combined active iterations of this field should sum 100.