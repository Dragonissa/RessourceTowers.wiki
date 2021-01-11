### Add

Usage: /rt add <TowerType>

Parameter: 
 - TowerType: Iron, Coal, Redstone, Lapis, Diamond, Gold, Emerald, Quartz

Description: Marks the block the player is standing on as tower head that needs to be destroyed to be captured

***

### Spawn

Usage: /rt spawn <TowerType> (True/False)

Parameter:
 - TowerType: Iron, Coal, Redstone, Lapis, Diamond, Gold, Emerald, Quartz
 - Centered in Chunk? True/False

Description: Spawns a pre-defined tower at the location the player is standing or at the center of chunk

***

### Remove

Usage: /rt remove all(optional) 

Parameter:
 - (optional)
  - "all"
  - ""

Description: Removes the tower in the current chunk where the player is located or if the parameter "all" is supplied, every tower. Does not remove the actual block structure.

***

### List

Usage: /rt list

Parameter: []

Description: Lists all tower with the coordinates, towertype and faction.

***

### Reload

Usage: /rt reload

Parameter: []

Description: Reloads the config and restarts the ore-spawn timer.

***
