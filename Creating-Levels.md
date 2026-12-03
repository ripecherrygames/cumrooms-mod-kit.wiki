# Creating Levels

Workshop levels are currently intended for single-player. Multiplayer Workshop-level support depends on a later game update.

## 1. Create the scene

Create a new Unity scene inside the mod's asset folder. Build the floor, walls, rooms, lighting, and decoration using assets you are allowed to redistribute.

Add colliders to solid geometry. Keep doorways, corridors, spawn points, and the exit clear.

## 2. Add Level Setup

Create an empty GameObject and add **Cumrooms Mod Kit → Level Setup**.

Configure:

- Minimum and maximum completion reward.
- Optional ambient audio.
- Ambient volume.

Use only one `ModLevelSetup` in the scene.

## 3. Add required markers

Create empty GameObjects and add:

| Component | Purpose |
|---|---|
| `ModPlayerSpawn` | Player start position and facing direction |
| `ModExitSpawn` | Escape-hatch position and ladder requirement |
| `ModEnemySpawn` | Possible enemy spawn position |

Keep the player spawn on walkable ground and away from enemy spawn points. The blue exit marker should sit where the complete exit prefab can appear without intersecting walls or furniture.

## 4. Add navigation

Enemies require a valid NavMesh.

1. Add a NavMesh Surface to an empty GameObject.
2. Include the level's walkable geometry and obstacles.
3. Bake the NavMesh.
4. Confirm the player, enemy spawns, patrol areas, and exit surroundings are reachable.

Rebuild navigation whenever level geometry changes.

## 5. Add optional gameplay markers

The ModKit includes markers for hiding spots, lockers, notes, barricades, traps, puzzles, machines, teleport positions, lube dispensers, and other supported systems.

Place them on clear surfaces and leave enough space for the runtime prefab. Do not place interactable objects inside walls, door connectors, or outside the NavMesh.

## 6. Create the level data

Right-click in the level folder and select:

**Create → Cumrooms Mod Kit → Level**

Assign:

- Unique level name.
- Description.
- Preview image.
- Scene asset.

Leave **Procedural Rooms** empty for a normal authored level.

## 7. Validate the scene

Open the level scene, then select **Cumrooms Mod Kit → Level Validator → Check My Level**.

Fix every error. Review warnings for duplicate setup objects, missing markers, invalid rewards, incomplete puzzles, unreachable gameplay, and procedural-room problems.

## 8. Optional procedural rooms

For a procedural level:

1. Make each room a separate prefab.
2. Add `RoomTemplate` to its root.
3. Set Local Bounds to the room's occupied area.
4. Add at least one child `RoomSocket` at an opening.
5. Point each socket outward and use matching socket types for compatible openings.
6. Assign room prefabs to the level data's **Procedural Rooms** list.

Use cap prefabs for unused openings. Test several seeds and check for overlaps, disconnected rooms, blocked entrances, missing navigation, and unreachable exits.

## 9. Build and test

Enable **Levels** in the Mod Builder and build for the active game platform.

Run multiple complete rounds and verify spawning, navigation, interactions, ladder/exit progression, rewards, lighting, audio, pause UI, and returning to the office after the level ends.
