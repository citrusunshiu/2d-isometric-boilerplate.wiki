# Contents
# Missing Features
* tile transparency for units behind
* special tiles (slopes)
* tilemap variance algorithm/tilemap variance brush
* animated tilemap tiles
* unit spawners (+ proper respawning)
* string formatting parsing
* aggro radius (attached to units; increase, decrease)
* screen tint (atmosphere)
* ground shadows, light rays?
* ground reflections
* unit progression points
* Playcutscene Default cutscene UI
* Cc resistance bar 
* Pathfinding w/ z axis consideration, tile priority
* Encounter default flow
* Interaction visual
* Unit status visual
* Skill cancelling (keeping track of active skill; if certain type/specific skill, can break the anim?)
* Timer ticks (encounter vs realtime)
* Hookfunc listening
* Hookfunc check locations
* Type2, type3 targeting implementation
* Non committal movement
* Automatic/manual movement
* (Manual double back)
* (Swapping to automatic wipes the manual movement path)
* Buttons of hold to keep canturn/isstationary on, rather than toggle
* Suction effect (perhaps requires redesign of position swapping? WILLC)
* Moving around sht for project config (provinces/areas/...)
* Animationscript sounds;
* Bgm;
* Flowing bgm changes (idle>battle sync)
* Dynamic UI rendering (?)
* unitsetups
* sprite mirroring for specific directions
* using proper front/back sprites for specific directions
* movement of units bigger than 1x1 (and not necessarily square)
* loading data from server packets (updating unit ais, unit locations, chat, ...)
* clean instance transition

## Interaction Functions

# Known Issues
* UtilityFunctions.SetSpriteDefaultPosition() not properly accounting for Z-axis height, causing visual desync
* Player-controlled unit's position becomes visually desynced upon instance swapping

# Test Cases
## UnitDetector.cs
### public void SpawnOverworldObject(OverworldObject overworldObject, Vector3Int position)
#### Spawn Unit Passes
Tests that Unit objects spawn correctly.

**Given:** ?

**Procedure:** ?

**Expected:** ?

... details ...

### public void RemoveOverworldObject(OverworldObject overworldObject)
#### Remove Unit Passes
Tests that Unit objects are removed properly.

### public void AddIndicatorTiles(List\<Vector3Int\> tilesToMark, TileIndicatorTypes indicatorType)
### public void RemoveIndicatorTiles(TileIndicatorTypes indicatorType)
### public void WipeIndicatorTiles()
### public void SetAutomaticAIActivity(bool automaticAIActivity)
### public void AssignAndExecuteUnitAIs()
### public void LoadNewInstance(Instance instance, Vector3Int spawnPosition, OverworldObject playerUnit)
### public void AddUnitSpawner(UnitSpawner unitSpawner)
### public bool Move(OverworldObject overworldObject, int x, int y, int z)
### public Directions PathfindTo(Unit unit, Vector3Int to)
### public bool BlinkTo(OverworldObject overworldObject, Vector3Int to, bool ignoreUnits)
### public List\<Vector3Int\> GetAllTilesAtPosition(Vector3Int position, int minZ, int maxZ)
### public bool IsTileOpen(Vector3Int position, bool ignoreUnits)
### public bool IsAirborne(OverworldObject overworldObject)
### public void PlaceHitbox(Hitbox hitbox)
### public List\<OverworldObject\> GetOverworldObjectsAtPosition(Vector3Int position)
### public void LoadUnitSetup(UnitSetup unitSetup, Vector3Int centerTile, Directions direction)
### public void RemoveUnitSetup()
### public void FlagDelegate(DelegateFlags flag, HookBundle hookBundle, List\<Unit\> unitsAlerted)
### public List\<Unit\> GetAllUnits()
## Encounter.cs