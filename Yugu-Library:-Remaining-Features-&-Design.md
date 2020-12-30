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
* unit progression points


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
