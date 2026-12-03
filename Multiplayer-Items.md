# Multiplayer Items

Normal Unity objects and effects exist only on the computer that created them. Use `Cumrooms.Networking` for item actions that every player must see.

## 1. Prepare a network spawn prefab

Create a separate prefab for the object the item produces.

1. Put the visible model and collider under one root.
2. Add a `Rigidbody` to the root when physics must be synchronized.
3. Do not add Mirror components; the game handles synchronization.
4. Save the prefab inside the mod's asset folder.

## 2. Register the prefab

On the item's `ModItemData` asset, add an entry under **Multiplayer Spawnables**:

| Field | Purpose |
|---|---|
| **Spawn ID** | Unique ID used by the item script |
| **Prefab** | Object created for every player |
| **Synchronize Physics** | Lets the host control its transform and velocity |
| **Default Lifetime** | Seconds before despawning; `0` keeps it until manually removed |

Spawn IDs may use letters, numbers, `.`, `_`, and `-`. They must be unique inside the mod.

## 3. Spawn it from the item

```csharp
using Cumrooms.Networking;
using Mods;
using UnityEngine;

public sealed class ThrowableItem : ModItemBehaviour
{
    [SerializeField] private Transform releasePoint;

    private bool IsLocalOwner()
    {
        if (!Networking.IsMultiplayer) return true;
        return Players.Local?.Transform != null &&
               transform.IsChildOf(Players.Local.Transform);
    }

    private void Update()
    {
        if (!IsLocalOwner() || !Input.GetMouseButtonDown(0)) return;

        SpawnNetworkObject(
            "projectile",
            releasePoint.position,
            releasePoint.rotation,
            releasePoint.forward * 12f,
            10f);
    }
}
```

The ownership check prevents a remote player's item copy from reading local input.

## 4. Control the spawned object

`SpawnNetworkObject` returns a `NetworkSpawnHandle`.

```csharp
private NetworkSpawnHandle spawned;

spawned = SpawnNetworkObject("projectile", position, rotation);
spawned.SetTransform(newPosition, newRotation);
spawned.Despawn();
```

In multiplayer, spawning is asynchronous. `GameObject` and `IsValid` may not be available until the host confirms the spawn.

The host simulates synchronized physics and sends state to clients. Existing objects are sent to late joiners.

## 5. Access players

```csharp
NetworkPlayer local = Players.Local;
var all = Players.All;
NetworkPlayer closest = Players.GetClosest(transform.position);
```

Each `NetworkPlayer` exposes its ID, name, position, transform, host/local status, and alive/spectating state.

## 6. Send small events

Use `SendNetworkEvent` for small effects or state that does not require a spawned prefab:

```csharp
SendNetworkEvent("activated", "optional text payload");
```

Subscribe to `NetworkEvents.Received`, filter by `ModId`, `ItemName`, and `EventName`, and unsubscribe when the listener is destroyed. Keep payloads small; use registered spawnables for physical objects.

## 7. Test with two players

Verify:

- Only the owning player reads input.
- Both players see the object and effect.
- Physics is controlled by the host.
- Lifetime and manual despawning work.
- A late joiner receives existing objects.
- Leaving the level removes temporary objects.

Every player must have matching mod IDs and versions. The game rejects connections when the installed mod lists differ.
