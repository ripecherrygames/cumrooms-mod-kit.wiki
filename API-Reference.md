# API Reference

Mod scripts compile against `CumroomsModAPI`. The ModKit methods are stubs; the main game provides their runtime implementation.

Add these namespaces where needed:

```csharp
using Mods;
using Cumrooms.Networking;
```

## Audio

```csharp
CumroomsAPI.PlaySound(AudioClip clip, float volume = 1f, float pitch = 1f);
CumroomsAPI.PlaySoundAt(AudioClip clip, Vector3 position, float volume = 1f, float pitch = 1f);
```

## Dialogue and notifications

```csharp
CumroomsAPI.ShowMessage(string message, float duration = 3f);
CumroomsAPI.ShowMessages(string[] messages, float[] durations);
bool active = CumroomsAPI.IsDialogueActive;

CumroomsAPI.ShowNotification(string header, string message, float duration = 4f);
CumroomsAPI.ShowNotification(Sprite icon, string header, string message, float duration = 4f);
```

## Economy and achievements

```csharp
int money = CumroomsAPI.GetMoney();
CumroomsAPI.AddMoney(int amount);
int tokens = CumroomsAPI.GetCumTokens();
CumroomsAPI.AddCumTokens(int amount);
CumroomsAPI.UnlockAchievement(string achievementName);
```

Negative money or token amounts subtract from the balance.

## Horny level and NPCs

```csharp
int level = CumroomsAPI.GetHornyLevel();
CumroomsAPI.IncreaseHornyLevel();
CumroomsAPI.ResetHornyLevel();

List<GameObject> npcs = CumroomsAPI.GetNPCs();
bool spotted = CumroomsAPI.IsPlayerSpotted();
bool stunned = CumroomsAPI.IsNPCStunned(npc);
CumroomsAPI.SetNPCDestination(npc, position);
CumroomsAPI.SetNPCSpeed(npc, speed);
CumroomsAPI.SprayNPC(npc);
GameObject closest = CumroomsAPI.GetClosestEnemyToPlayer();
GameObject nearPoint = CumroomsAPI.GetClosestEnemy(position);
CumroomsAPI.HighlightEnemy(npc, color);
CumroomsAPI.HighlightEnemy(npc, color, duration);
CumroomsAPI.StopHighlightEnemy(npc);
```

Always handle a missing or destroyed NPC reference.

## Camera, player, and quests

```csharp
CumroomsAPI.ShakeCamera(float duration = 0.3f, float intensity = 0.7f);
bool equipped = CumroomsAPI.IsItemEquipped(itemName);
CumroomsAPI.UseCurrentItem();
CumroomsAPI.UnequipCurrentItem();
CumroomsAPI.AddEndLevelBonus(amount);
CumroomsAPI.SetInteractionEnabled(enabled);
CumroomsAPI.ProgressQuest(amount);
bool questActive = CumroomsAPI.IsQuestActive();
string scene = CumroomsAPI.GetCurrentScene();
bool paused = CumroomsAPI.IsPaused();
```

## Multiplayer state and players

```csharp
bool multiplayer = Networking.IsMultiplayer;
bool host = Networking.IsHost;

NetworkPlayer local = Players.Local;
var players = Players.All;
NetworkPlayer player = Players.GetById(id);
NetworkPlayer closest = Players.GetClosest(position, includeLocal: false);
```

`NetworkPlayer` exposes `Id`, `Name`, `Position`, `Transform`, `IsLocal`, `IsHost`, `IsAlive`, and `IsSpectating`.

## Multiplayer item helpers

Classes derived from `ModItemBehaviour` or `ModItemScript` can call:

```csharp
NetworkSpawnHandle handle = SpawnNetworkObject(
    spawnId, position, rotation, velocity, lifetime);

SendNetworkEvent(eventName, payload);
```

The spawn ID must be registered under the item's Multiplayer Spawnables. Use the handle to inspect the local `GameObject`, move it with `SetTransform`, or remove it with `Despawn`.

Subscribe to `NetworkEvents.Received` for small events and always unsubscribe when the listener is destroyed.

## Rules

- Prefer this API over reflection or direct access to game singletons.
- Validate null references because scenes and players can change.
- Do not use `Application.OpenURL`; Workshop DLL validation rejects it.
- Keep network payloads small and use registered spawnables for physical objects.
