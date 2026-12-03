# Procedural Rooms

Procedural levels assemble validated room prefabs at runtime. Start with a working authored level before converting it into rooms.

## 1. Create a room prefab

Each prefab should contain one complete room or hallway section:

- Floor, walls, and ceiling.
- Correct colliders.
- Lighting and room-local decoration.
- Clear openings where another room can connect.
- No scene-only references.

Place the prefab root at a predictable grid point and keep its scale at `1,1,1`.

## 2. Add `RoomTemplate`

Add `RoomTemplate` to the prefab root and configure:

| Field | Purpose |
|---|---|
| **Weight** | Relative chance of selecting the room |
| **Minimum Depth** | Earliest generation depth allowed |
| **Maximum Depth** | Latest depth; `0` means no maximum |
| **Local Bounds** | Full local-space area occupied by the room |
| **Socket Grid Size** | Grid used to align automatic sockets |

Local Bounds must contain the physical room without extending far into neighboring rooms. Use the orange Scene gizmo to inspect it.

Use **Explicit Floor Anchor** only when the bottom of Local Bounds is not the actual walkable floor.

## 3. Add room sockets

Create an empty child at every opening and add `RoomSocket`.

1. Place it at the connection point.
2. Point its forward direction outward from the room.
3. Give compatible openings the same **Socket Type**.
4. Set the preview width and height to match the opening.
5. Assign an optional cap prefab for unused openings.

Common types can include `Door`, `Normal`, and `Narrow`. Different types do not connect.

## 4. Choose socket alignment

Use **Automatic Grid** for modular rooms. The socket snaps to the room's configured local grid and a cardinal direction.

Use **Manual Jamb Guides** for irregular geometry:

1. Create left and right guide transforms at the opening edges.
2. Assign both guides to the socket.
3. Confirm the cyan preview matches the opening.

## 5. Configure connection rules

Leave the whitelist empty when the room may connect to any compatible room.

- **Connection Whitelist** allows only listed room templates.
- **Connection Blacklist** prevents listed templates and takes priority.

Use these rules sparingly. Over-restricting rooms can make generation fail before reaching the required size.

## 6. Prepare navigation

Enable **Use Physical Geometry For NavMesh** when runtime navigation should be built from the room colliders.

Advanced room kits can provide local walkable floor samples. Keep samples on reachable floor surfaces and never inside walls or furniture.

## 7. Assign rooms to the level

Open the `ModLevelData` asset and add every allowed room prefab under **Procedural Rooms**. A room not listed there is not exported for procedural use.

## 8. Validate and test seeds

Run **Cumrooms Mod Kit → Level Validator** and fix every procedural-room error.

Test multiple seeds and check:

- No overlapping rooms or clipping walls.
- Sockets meet at the same position, rotation, width, and floor height.
- Caps cover every unused opening.
- Doors and corridors remain clear.
- Player, enemy, exit, and decoration spawns stay inside the generated map.
- NavMesh reaches every connected room.
- Progression remains completable.

Never judge a room kit from one successful seed.
